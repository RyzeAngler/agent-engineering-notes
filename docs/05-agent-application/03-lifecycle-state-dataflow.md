# 第三章 运行生命周期、状态与数据流

## 3.1 应用启动先完成依赖组装

进程启动严格按照依赖顺序完成组装：读取配置 → 初始化 SQLite → 初始化文件目录 → 创建模型客户端 → 加载 Agent 定义 → 注册 Tool 和 Skill → 创建 Runtime → 创建应用服务 → 启动 TUI 或 HTTP API。入口启动之前，所有核心依赖必须已经可用。

```mermaid
sequenceDiagram
    participant P as 进程
    participant C as 配置
    participant S as 状态存储
    participant F as 文件系统
    participant M as 模型客户端
    participant D as Agent定义
    participant R as Runtime
    participant A as 应用服务
    participant I as TUI或API

    P->>C: 读取配置
    P->>S: 初始化 SQLite
    P->>F: 初始化文件目录
    P->>M: 创建模型客户端
    P->>D: 加载 Prompt / Tool / Skill
    P->>R: 创建 Runtime
    P->>A: 创建应用服务
    P->>I: 启动入口
    I-->>P: Ready
```

Runtime 执行期间不再创建数据库连接、文件服务和模型客户端。所有长期依赖都在进程启动阶段完成组装；一次执行只创建执行实例、上下文和本轮临时状态。

## 3.2 会话、响应、执行实例、检查点和产物必须分开

| 对象 | 定义 | 主要字段 | 生命周期 |
| --- | --- | --- | --- |
| 会话 | 用户与 Agent 连续交互的稳定身份 | `conversation_id` | 跨多轮请求持续存在 |
| 响应 | 一次用户请求对应的对外交付对象 | `response_id`、状态、最终文本、产物列表 | 从请求创建到完成或失败 |
| 执行实例 | Runtime 为完成一次响应产生的真实执行 | `execution_id`、步骤、状态、当前检查点 | 从 Runtime 启动到结束 |
| 检查点 | 恢复 Runtime 所需的持久化状态 | 消息、上下文引用、Tool 状态、审批状态 | 随执行实例持续写入 |
| 文件 | 用户或外部系统输入的真实资源 | `file_id`、文件名、类型、大小、路径 | 独立于单次模型调用存在 |
| 产物 | Agent 执行后形成的真实交付物 | `artifact_id`、文件引用、类型、来源执行实例 | 执行结束后继续存在 |

在本教程的参考实现中，每次用户请求创建一个响应和一个执行实例，两者一一对应但职责不同：响应面向外部调用者，执行实例面向 Runtime。生产系统中的重试、恢复和并行子任务可能让一个响应关联多个执行记录，因此一对一是本实现的领域模型选择，不是通用规则。会话不等于模型消息；模型消息只是构建本轮上下文时使用的数据。检查点也不等于会话历史，它只保存恢复当前执行所需的状态。

## 3.3 一次文本请求的完整时序

```mermaid
sequenceDiagram
    participant U as 用户
    participant UI as TUI / API
    participant S as 应用服务
    participant ST as 状态存储
    participant R as Runtime
    participant C as 上下文构建
    participant M as 模型
    participant T as Tool执行

    U->>UI: 输入文本
    UI->>S: 创建响应
    S->>ST: 创建或读取会话
    S->>ST: 创建响应与执行实例
    S->>R: 启动执行
    R->>C: 构建本轮上下文
    C->>ST: 读取会话、检查点与记忆
    C-->>R: 模型输入
    R->>M: 调用模型
    M-->>R: 文本或 Tool Call
    alt Tool Call
        R->>T: 校验并执行 Tool
        T-->>R: Tool Result
        R->>ST: 写入状态和检查点
        R->>C: 重建上下文
        R->>M: 继续调用模型
    end
    M-->>R: 最终结果
    R->>ST: 完成执行实例
    R-->>S: 最终文本 + 产物
    S->>ST: 完成响应
    S-->>UI: 返回结果
```

Runtime 每完成一个有状态的执行步骤都写入检查点。Tool 调用成功、审批结果、产物创建和最终完成都必须先落盘，再向外发送完成事件。这样进程异常退出后，磁盘状态始终领先于客户端看到的完成信号。

## 3.4 文件输入和产物输出使用独立生命周期

文件不能通过“把本地路径写进 Prompt”进入 Agent。入口先把文件保存到 `files/` 管理的目录，生成稳定 `file_id`，随后只把文件元数据和 `file_id` 写入请求。模型需要内容时，通过 Tool 读取文件；Runtime 不主动把所有附件全文塞进上下文。

```mermaid
sequenceDiagram
    participant U as 用户
    participant UI as TUI / API
    participant F as 文件服务
    participant S as 应用服务
    participant R as Runtime
    participant T as 文件Tool
    participant M as 模型

    U->>UI: 上传文件
    UI->>F: 保存文件
    F-->>UI: file_id
    U->>UI: 文本 + file_id
    UI->>S: 创建请求
    S->>R: 启动执行
    R->>M: 文本 + 文件元数据
    M-->>R: read_file(file_id)
    R->>T: 执行读取
    T->>F: 读取真实文件
    F-->>T: 文件内容
    T-->>R: Tool Result
    R->>M: 继续推理
    M-->>R: write_file(...)
    R->>T: 执行写入
    T->>F: 保存产物
    F-->>T: artifact_id
    T-->>R: Tool Result
    R-->>S: 最终结果 + artifact_id
    S-->>UI: 返回文本和产物
```

模型永远不接触真实磁盘路径。外部调用者也只通过 `file_id` 和 `artifact_id` 获取资源。文件系统路径属于 `files/` 内部实现。

## 3.5 运行时事件是 TUI 与 API 共用的执行协议

Runtime 不直接打印终端文本，也不直接产生 SSE。它只输出本教程定义的统一运行时事件：

```plain text
response.created
response.output_text.delta
tool.started
tool.completed
approval.required
approval.resolved
artifact.created
execution.completed
execution.failed
execution.cancelled
response.completed
response.failed
```

每个事件都应带有稳定的 `event_id`、执行实例标识和递增序号，以支持断线重连、事件重放和重复消费去重。TUI 把这些事件渲染成终端状态和交互；HTTP API 把同一批事件编码成 SSE。新增任何交互入口都必须消费同一套应用事件协议，不能重新定义另一套 Agent 执行状态。
