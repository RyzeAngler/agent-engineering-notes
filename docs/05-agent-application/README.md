# 第五部分｜从 Agent 能力到可运行应用

前四部分已经分别拆解了 Agent 的基本构成、模型与能力接入、上下文与记忆，以及执行循环与多智能体编排。真正进入独立工程后，问题转变为系统组装：**Agent 定义、Runtime、上下文、Tool、记忆、状态、文件和交互入口必须形成稳定的工程结构，才能成为一个可以长期开发和持续演进的 Agent 应用。**

这一部分我讨论的不是 SDK，也不是 Agent 平台，而是一个具体 Agent 怎样真正成为独立的软件单元：它拥有明确的 Agent 定义和业务能力，由 Runtime 驱动执行，由应用服务统一接收外部请求，并通过会话、执行实例、文件、产物和运行时事件连接 TUI 与 HTTP API。

整个工程直接按真实能力组织目录：模型接入放在 `models/`，状态持久化放在 `storage/`，文件处理放在 `files/`，Tool 放在 `tools/`，记忆放在 `memory/`，终端交互放在 `tui/`，HTTP 服务放在 `api/`。这里刻意让目录本身表达职责，不再用额外的架构模式名称包装这些能力。

```mermaid
flowchart TB
    U["用户 / 外部系统"] --> TUI["TUI"]
    U --> API["HTTP API"]

    TUI --> SVC["应用服务"]
    API --> SVC

    SVC --> RT["Agent 执行引擎"]
    SVC --> CONV["会话服务"]
    SVC --> FILES["文件与产物服务"]

    RT --> DEF["Agent 定义"]
    RT --> CTX["上下文构建"]
    RT --> TOOL["Tool 注册与执行"]
    RT --> MODEL["模型客户端"]
    RT --> MEM["记忆服务"]
    RT --> EXEC["执行实例 / 检查点"]

    MODEL --> LLM["模型服务"]
    MEM --> STORE["状态存储"]
    CONV --> STORE
    EXEC --> STORE
    FILES --> FSTORE["本地文件系统"]

    RT --> EVENT["运行时事件流"]
    EVENT --> SVC
```

在这套架构里，我只坚持四条核心约束：**入口不拥有 Agent；Agent 定义不保存一次运行产生的状态；Runtime 不处理 TUI 和 HTTP 协议；模型、数据库和文件系统的具体实现不能渗透进执行逻辑。**

## 内容索引

- [第一章 Agent 应用的边界与总体架构](01-application-boundaries.md)
- [第二章 工程目录与核心模块边界](02-project-structure.md)
- [第三章 运行生命周期、状态与数据流](03-lifecycle-state-dataflow.md)
- [第四章 TUI 与 HTTP API](04-tui-and-http-api.md)
