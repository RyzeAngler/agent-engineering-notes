# 第三章｜运行生命周期、状态与数据流

## 3.1 启动和关闭属于同一个生命周期

应用启动时先创建长期资源，再开放入口。推荐顺序是：读取配置并完成校验，建立数据库连接并执行必要的结构检查，准备资源目录，创建模型客户端和其他网络客户端，加载Agent定义，建立工具注册表和记忆服务，创建运行时与应用服务，最后启动命令行交互或HTTP服务。只有这些步骤全部完成，应用才进入可以接收请求的状态。

### 请求接入与首次模型调用

```mermaid
sequenceDiagram
    participant U as 用户
    participant I as 外部入口
    participant A as 应用服务
    participant D as 状态存储
    participant R as 运行时
    participant C as 上下文构建
    participant M as 模型

    U->>I: 提交文本和资源引用
    I->>A: 结构化请求
    A->>D: 读取或创建产品对话
    A->>D: 定位模型会话
    A->>D: 创建执行记录和初始状态
    A->>R: 启动执行
    R->>C: 构建本次模型上下文
    C->>D: 读取模型历史、记忆和执行状态
    C-->>R: 返回模型输入
    R->>M: 调用模型
    M-->>R: 文本或工具调用
```

### 工具继续与执行完成

```mermaid
sequenceDiagram
    participant A as 应用服务
    participant D as 状态存储
    participant R as 运行时
    participant C as 上下文构建
    participant M as 模型
    participant T as 工具执行

    alt 模型请求工具
        R->>T: 校验并执行工具
        T-->>R: 返回工具结果
        R->>D: 追加模型消息并更新执行状态
        R->>C: 重新构建上下文
        R->>M: 继续调用模型
    end
    M-->>R: 最终结果
    R->>D: 保存模型消息并标记执行完成
    R-->>A: 返回结果和产物引用
```

关闭过程按相反方向收尾。入口先停止接收新请求，应用再处理仍处于运行中的执行。能够在关闭窗口内安全完成的可以等待；已经进入可恢复状态的执行应确认最新状态已经持久化；正在等待审批的执行不需要假装完成；无法继续的本地任务按取消规则结束。随后关闭模型HTTP客户端、MCP连接、数据库连接和文件句柄，最后退出进程。

这里需要区分“用户取消一次执行”和“应用进程正在关闭”。用户取消只影响指定执行；进程关闭则影响这个进程持有的所有并发任务。FastAPI可以使用`lifespan`统一管理初始化和清理，命令行入口也应该调用同一套启动与关闭函数，而不是另外维护一份资源创建逻辑。

异步任务必须有明确所有者。模型流式请求、并行工具和事件推送可以由`asyncio`承载，但不能随手`create_task()`以后丢失引用。属于某次执行的子任务由这次执行持有，属于整个服务的任务由应用生命周期持有。需要成组启动和取消的子任务可以通过`TaskGroup`管理，使异常和取消能够沿着明确的父子关系传播。

## 3.2 持久化数据如何组织

单节点实现可以把结构化数据放在SQLite，把二进制文件和较大的任务产物放在资源目录。数据库中的表是持久化映射，不代表新增领域对象。下面是一种教程参考组织方式：

| 数据 | 建议保存的主要字段 | 作用 |
| --- | --- | --- |
| 产品对话 | `conversation_id`、创建时间、更新时间、可选标题 | 维持用户侧连续交互身份 |
| 模型会话 | `session_id`、`conversation_id`、状态、创建时间、更新时间 | 标识跨多次执行持续使用的模型会话状态；同一Conversation任一时刻只有一个`active` Session |
| 模型消息 | `session_id`、顺序号、角色、内容、工具调用标识、时间 | 保存真实发生的模型协议历史 |
| 执行记录 | `execution_id`、`conversation_id`、`session_id`、状态、开始时间、结束时间、错误摘要 | 描述一次执行的总体生命周期 |
| 执行状态 | `execution_id`、`active_agent_id`、当前轮次、等待条件、取消状态、恢复引用、错误信息 | 保存继续执行需要的控制信息 |
| 任务资源 | `resource_id`、所属范围、类型、存储位置、大小、校验信息、创建时间、保留策略 | 管理上传文件和任务产物 |
| 运行事件 | `event_id`、`execution_id`、顺序号、事件类型、事件数据、时间 | 支持状态变化通知和必要的事件重放 |

执行记录和执行状态需要分开理解。执行记录回答“这次执行现在是运行中、等待中、完成、失败还是取消”；执行状态回答“如果现在恢复，需要从哪里继续”。简单应用可以把它们存进同一张表，但概念上仍应保持区别，避免把大量模型消息、工具结果和任务产物直接塞进一个巨大的状态字段。

模型消息按照模型会话自己的顺序追加。运行时每次准备调用模型时，从模型会话读取需要的历史，再结合记忆、任务资源和当前执行状态构造动态上下文。哪些内容最终进入模型窗口由上下文构建决定，数据库只是保存事实。持久化完整不等于每次请求都把所有数据重新发送给模型。

## 3.3 一次请求如何完成

一次文本请求进入应用以后，应用服务先确定产品对话和模型会话。如果调用方提供了资源标识，还要确认这些资源属于当前用户或当前对话允许访问的范围。随后创建新的`execution_id`和初始执行状态，再把输入交给运行时。

### 一轮执行中的上下文与工具

```mermaid
flowchart LR
    E["一次执行"] --> L["Agent Loop"]
    L --> I["一轮循环"]
    I --> C["上下文准备"]
    C --> H["读取模型历史"]
    C --> M1["查询记忆"]
    C --> S["发现与加载技能"]
    C --> R1["准备任务资源"]
    C --> CP["必要时压缩上下文"]
    I --> M["模型调用"]
    M --> TXT["文本增量"]
    M --> TC["工具调用意图"]
    TC --> T["工具执行"]
    T --> MCP["MCP接入的工具"]
    T --> SCRIPT["技能脚本"]
    T --> R2["资源读写"]
    T --> I
```

### 执行控制与产物

```mermaid
flowchart TD
    E["一次执行"] --> A["审批 / 暂停 / 恢复 / 取消"]
    E --> MA["多Agent委派 / Handoff"]
    E --> ART["任务产物 / 最终结果"]
    I["一轮循环"] --> DONE["下一轮或结束"]
```

运行时完成一次会影响恢复结果的状态变化后，先提交权威数据，再通知外部订阅者。例如工具已经执行成功，工具结果需要先进入模型会话，执行状态也要推进到对应位置；数据库提交成功以后再发出“工具完成”事件。这样即使进程在事件发送以后立刻崩溃，恢复逻辑仍然能够从数据库读到与事件一致的状态。

反过来，如果事件先发出去、数据库还没写入，客户端可能已经看到“工具完成”，进程却在持久化之前退出；下一次恢复只能看到旧状态。单节点SQLite实现可以把同一阶段需要写入的执行状态、模型消息和需要持久化的事件放在同一个数据库事务里，事务提交以后再把事件推给实时订阅者。

## 3.4 失败、恢复和并发

模型请求失败并不等于整次执行一定失败。网络超时、限流和服务端错误可以按运行时策略决定是否重试；参数无效、权限不足或用户取消通常不应该重复调用。重试次数、等待时间和最终错误需要写入执行状态，避免进程重启以后重新从零计算。

工具失败更复杂，因为一些工具只读取数据，另一些工具会发送消息、创建工单、修改文件或调用外部业务系统。进程可能在外部操作已经成功以后、写入本地工具结果以前退出。恢复时不能简单地把上一条工具调用重新执行一遍，否则可能重复产生外部副作用。对于这类工具，执行层应保存稳定的工具调用标识和已知结果；恢复逻辑先查询或确认上一次操作的实际状态，无法安全判断时应进入人工处理或明确失败，而不是盲目重放。

并发也需要明确边界。同一次执行只能有一个执行者推进状态，否则审批、取消、工具结果和模型消息顺序会相互覆盖。单进程可以通过执行级锁或任务所有权控制；多副本部署则需要把这种所有权迁移到共享存储或任务调度层。产品对话是否允许同时存在多次活动执行属于应用策略：简单聊天应用通常限制同一对话同时只有一个活动执行；批处理或多任务应用可以允许并行，但必须依靠不同的`execution_id`保持消息和资源边界。

取消不是直接杀死所有协程。应用服务先把取消意图写入执行状态，运行时在可取消点停止新的模型调用和工具调用，并把取消向正在等待的子任务传播。已经完成的外部副作用不能因为本地取消自动回滚。最终状态只有在清理完成并保存以后才变为“已取消”。

## 3.5 任务资源和任务产物

文件不应作为一段本地路径直接穿过整个系统。用户上传文件后，资源服务负责保存实际内容，数据库记录资源标识、类型、大小、来源、所属范围和底层位置。上层只传递稳定的`resource_id`。模型看到的是经过选择的资源元数据或由工具读取出的内容，不需要知道文件位于`/tmp`还是对象存储。

```mermaid
sequenceDiagram
    participant U as 用户
    participant I as 外部入口
    participant F as 资源服务
    participant A as 应用服务
    participant R as 运行时
    participant T as 文件工具

    U->>I: 上传文件
    I->>F: 保存内容和元数据
    F-->>I: resource_id
    U->>I: 提交文本和resource_id
    I->>A: 提交任务
    A->>R: 启动执行
    R->>T: 按resource_id读取
    T->>F: 校验作用域并读取内容
    F-->>T: 返回受控内容
    T-->>R: 工具结果
    R->>T: 生成任务产物
    T->>F: 保存产物
    F-->>T: 新resource_id
    R-->>A: 返回最终文本和产物引用
```

资源作用域必须在资源服务里统一检查，不能只依靠提示词告诉模型“不要读取其他用户文件”。临时上传可以跟随产品对话或一次执行设置过期时间；最终报告、生成文件等产物可以使用不同保留策略。清理任务删除底层文件以前，先确认没有仍然有效的资源记录引用它；文件不存在但数据库记录仍存在的情况也应被检测出来并报告为资源损坏。

## 3.6 运行事件和实时输出

Agent应用不是一次请求、一次计算、一次返回就结束的软件。一次执行内部会连续发生上下文准备、模型调用、工具调用、MCP交互、技能加载、上下文压缩、审批等待、资源读写、多Agent协作和最终结果整理。只保存最终状态虽然能够回答“任务现在完成了吗”，却不能让终端、Web界面或其他调用方知道Agent正在做什么，也无法自然支撑实时进度、审批交互和长任务订阅。运行事件就是这些执行事实在应用内部的统一表达。

运行事件不是新的权威状态，也不是日志或Tracing的另一种写法。执行是否完成、当前是否等待审批、最后一次工具结果是什么，仍然从执行记录、执行状态、模型会话和任务资源读取。事件只描述某个事实已经发生，例如“工具开始执行”“审批已经提交”“上下文压缩完成”。应用中的其他部分可以据此刷新界面、推送进度、触发后续处理或记录审计信息，但不能依靠消费事件再维护一份独立执行状态。

### 3.6.1 事件从一次执行和Agent Loop展开

事件体系应该从Agent真实的执行结构往下拆，而不是从终端页面想显示什么反推事件。最外层是一整次执行，一次执行内部由Agent Loop持续推进；每一轮循环又会准备上下文、调用模型，根据模型结果执行工具或者结束本轮。审批、暂停、恢复、资源管理和多Agent协作则围绕这条主循环发生。

```mermaid
flowchart TB
    E["一次执行"] --> L["Agent Loop"]
    L --> I["一轮循环"]
    I --> C["上下文准备"]
    C --> H["读取模型历史"]
    C --> M1["查询记忆"]
    C --> S["发现与加载技能"]
    C --> R1["准备任务资源"]
    C --> CP["必要时压缩上下文"]
    I --> M["模型调用"]
    M --> TXT["文本增量"]
    M --> TC["工具调用意图"]
    TC --> T["工具执行"]
    T --> MCP["MCP接入的工具"]
    T --> SCRIPT["技能脚本"]
    T --> R2["资源读写"]
    T --> I
    I --> DONE["下一轮或结束"]
    E --> A["审批 / 暂停 / 恢复 / 取消"]
    E --> MA["多Agent委派 / Handoff"]
    E --> ART["任务产物 / 最终结果"]
```

这里的层级不能简单理解成“工具、MCP、技能、上下文压缩都是同一层组件”。工具执行是Agent Loop里的直接动作；MCP是工具、资源和提示等能力的一种标准接入方式，真正调用MCP工具时仍然属于工具执行；技能有发现、激活、说明加载、参考资料读取和脚本执行自己的生命周期；上下文压缩则属于上下文准备和模型历史维护的一部分。事件名称可以很多，但同一个事实必须有明确归属，不能因为接入了新框架就再建立一套平行事件。

### 3.6.2 事件域固定，具体事件按生命周期扩展

教程参考实现把事件划分为十四个一级事件域。事件名称是本书用于说明工程实现的参考设计，不属于某个行业标准。后续新增浏览器、代码执行、数据库访问等具体能力时，优先扩展已有事件域或者在事件数据中增加字段，不为每一种工具重新创建一级事件类型。

| 事件域 | 参考事件 | 表达的事实 |
| --- | --- | --- |
| `execution.*` | `execution.created`、`execution.started`、`execution.running`、`execution.waiting`、`execution.pausing`、`execution.paused`、`execution.resume_requested`、`execution.resuming`、`execution.resumed`、`execution.cancelling`、`execution.cancelled`、`execution.degraded`、`execution.completed`、`execution.failed` | 一次执行从创建到结束的整体生命周期。等待原因放在事件数据中区分审批、用户输入、外部资源或子Agent，不为每种等待原因复制一套生命周期。 |
| `loop.*` | `loop.started`、`loop.iteration.started`、`loop.iteration.completed`、`loop.iteration.failed`、`loop.completed` | Agent Loop以及其中每一轮循环的开始、结束和失败，用于把模型调用和工具执行归属到明确轮次。 |
| `context.*` | `context.build.started`、`context.build.completed`、`context.build.failed`、`context.compaction.required`、`context.compaction.started`、`context.compaction.completed`、`context.compaction.failed`、`context.compaction.skipped` | 当前模型请求的上下文构建和压缩过程。完成事件可以携带消息数、资源数和压缩前后Token估算等统计，但不复制完整上下文。 |
| `memory.*` | `memory.search.started`、`memory.search.completed`、`memory.search.failed`、`memory.write.started`、`memory.write.completed`、`memory.write.failed` | 长期记忆的查询和写入。事件记录匹配数量、选择数量和耗时等运行事实，不把完整记忆正文作为事件数据传播。 |
| `skill.*` | `skill.discovered`、`skill.activated`、`skill.instructions.loaded`、`skill.reference.loaded`、`skill.script.started`、`skill.script.completed`、`skill.script.failed`、`skill.completed`、`skill.failed` | 技能从发现到按需加载和执行的生命周期。发现只表示当前环境知道这个技能存在，激活才表示本次任务实际选择使用它。 |
| `model.*` | `model.request.started`、`model.request.retrying`、`model.request.failed`、`model.response.started`、`model.response.completed`、`model.text.started`、`model.text.delta`、`model.text.completed` | 一次模型请求和流式文本输出。只有模型接口明确提供可展示的推理摘要时，才额外增加类似`model.reasoning_summary.delta`的事件，不能把模型私有推理过程当作普通运行事件暴露。 |
| `tool.*` | `tool.call.created`、`tool.call.arguments.delta`、`tool.call.arguments.completed`、`tool.call.validating`、`tool.call.rejected`、`tool.execution.started`、`tool.execution.progress`、`tool.execution.completed`、`tool.execution.failed`、`tool.execution.cancelled`、`tool.result.recorded`、`tool.side_effect.started`、`tool.side_effect.committed`、`tool.side_effect.unknown` | 模型提出工具调用以后，从参数生成、校验、真实执行到结果写回模型会话的完整链路。带外部副作用的操作单独记录是否已经真正发生，避免恢复时盲目重复执行。 |
| `mcp.*` | `mcp.server.connecting`、`mcp.server.connected`、`mcp.server.disconnected`、`mcp.server.failed`、`mcp.tools.listing`、`mcp.tools.updated`、`mcp.resources.listing`、`mcp.resources.updated`、`mcp.prompts.listing`、`mcp.prompts.updated`、`mcp.progress` | MCP自身的连接、能力发现和协议级进度。通过MCP调用某个工具以后，真实执行仍然进入`tool.execution.*`；需要审批时也统一进入`approval.*`，不复制第二套工具或审批事件。 |
| `approval.*` | `approval.required`、`approval.submitted`、`approval.approved`、`approval.rejected`、`approval.expired` | 需要人工确认的执行点。`approval.required`必须携带用户真正需要判断的操作摘要、风险说明和关联调用标识，而不是只发送“需要审批”四个字。 |
| `resource.*` | `resource.upload.started`、`resource.upload.completed`、`resource.upload.failed`、`resource.read.started`、`resource.read.completed`、`resource.read.failed`、`resource.created`、`resource.updated`、`resource.deleted` | 输入资源和中间资源的生命周期。PDF、网页、代码文件等都通过资源类型和元数据区分，不创建`pdf.*`、`web.*`这类新的一级事件域。 |
| `artifact.*` | `artifact.created`、`artifact.finalized`、`artifact.failed` | 执行过程中形成的可交付任务产物。普通临时资源属于`resource.*`，真正准备交给用户的报告、图片、代码包等才进入任务产物事件。 |
| `agent.*` | `agent.delegation.started`、`agent.delegation.completed`、`agent.delegation.failed`、`agent.worker.started`、`agent.worker.progress`、`agent.worker.completed`、`agent.worker.failed`、`agent.handoff.requested`、`agent.handoff.started`、`agent.handoff.completed`、`agent.handoff.failed` | 多Agent委派和控制权交接。Worker本身仍然有独立执行标识，事件只负责说明父执行和子执行之间发生了什么关系。 |
| `checkpoint.*` | `checkpoint.created`、`checkpoint.restored`、`checkpoint.recovery.started`、`checkpoint.recovery.completed`、`checkpoint.recovery.failed` | 关键执行状态已经形成可恢复检查点，以及进程重启后从检查点恢复的过程。检查点保存恢复所需状态，不复制模型历史。 |
| `result.*` | `result.started`、`result.completed`、`result.failed` | 最终结果整理和交付准备。模型停止输出不等于整次执行已经完成，资源保存、任务产物整理和最终状态提交完成以后，才能产生`execution.completed`。 |

这套命名遵循一个简单原则：事件类型表达稳定的运行事实，具体差异尽量放在事件数据里。例如浏览器搜索和数据库查询都是工具执行，可以分别使用`tool_name`、`tool_kind`等字段区分；MCP工具也不需要再发一套`mcp.tool.started`。事件体系可以很细，但不能因为实现细节增加而失去主边界。

### 3.6.3 统一事件结构只保存公共信息

不同事件需要不同的事件数据，但事件外壳应该稳定。一个单节点参考实现可以使用下面的结构：

```json
{
  "event_id": "evt_xxx",
  "execution_id": "exec_xxx",
  "sequence": 42,
  "type": "tool.execution.progress",
  "event_version": 1,
  "timestamp": "2026-09-07T14:00:00Z",
  "data": {
    "tool_call_id": "call_xxx",
    "tool_name": "read_document",
    "current": 17,
    "total": 50,
    "message": "正在处理第17页"
  },
  "metadata": {
    "agent_id": "agent_xxx",
    "iteration": 3,
    "trace_id": "optional",
    "span_id": "optional"
  }
}
```

`event_id`用于识别单个事件，`execution_id`把事件归属到一次执行，`sequence`表示同一次执行中的递增顺序，`type`决定事件语义，`event_version`为事件数据结构的后续演进留出兼容空间。`data`只保存这个事件真正需要的数据，不把执行状态、完整模型消息或文件内容整个复制进事件。`metadata`用于放可选的关联信息，例如当前Agent、循环轮次、工具调用标识以及可观测系统的追踪标识；没有对应关系时就不必出现。

同一个事件类型以后增加非必需字段通常不会破坏旧消费者，但删除字段、改变字段含义或者改变数据类型就可能影响终端、HTTP客户端和事件持久化。事件数量多并不会天然造成维护困难，真正需要稳定的是事件域、生命周期词汇和每个事件的语义边界。

### 3.6.4 状态事件、实时增量和持久化策略分开

不是所有运行事件都值得永久保存。执行开始、暂停、审批、工具完成或失败、外部副作用已经提交、资源和任务产物创建、检查点形成、最终结果和执行结束等事件，会影响客户端恢复、审计或后续处理，通常应该持久化。单节点SQLite实现可以把权威状态更新和对应的持久化事件写入同一个数据库事务，事务提交以后再通知实时订阅者，使数据库事实和对外事件保持一致。

`model.text.delta`、`tool.call.arguments.delta`和高频`tool.execution.progress`则主要用于实时体验。一段长模型回答可能产生数百甚至数千个文本增量，如果全部长期保存，不仅会快速放大数据库写入量，也很少具有恢复价值。这些事件可以只经过内存中的事件分发层发送给当前订阅者；客户端断线以后重新连接时，读取已经保存的完整文本、当前执行状态和最近的持久化事件，再继续接收新的增量，不必重放每一个已经丢失的Token片段。

上下文构建、记忆查询、技能发现这类内部事件是否持久化取决于产品需要。它们对调试和高级界面有价值，但一般不会改变执行权威状态。实现时可以按事件类型配置“仅实时”“需要持久化”“仅调试”等策略，而不是把持久化规则硬编码进每一个业务模块。

### 3.6.5 用户实时进度是运行事件的对外视图

完整事件体系服务的不只有用户界面。终端实时输出、HTTP事件流、审批交互、调试工具、审计记录和后续可观测系统都可能消费同一套运行事实，但它们需要的粒度不同。运行时不应该直接生成“正在搜索资料……”这种界面文案，而是产生结构化运行事件；应用服务或入口根据事件类型和事件数据，把其中适合用户理解的一部分转换成实时进度。

| 运行事件 | 用户可能看到的反馈 |
| --- | --- |
| `loop.iteration.started`、`context.build.started` | 正在分析当前任务 |
| `context.compaction.started` | 正在整理较长的对话上下文 |
| `skill.activated` | 正在加载当前任务需要的专业能力 |
| `tool.execution.started`，工具类型为搜索 | 正在搜索资料 |
| `tool.execution.started`，工具类型为文件读取 | 正在读取文件 |
| `tool.execution.progress`，`current=17`、`total=50` | 已处理17 / 50页 |
| `mcp.progress` | 显示MCP服务提供的长任务进度 |
| `approval.required` | 展示需要用户确认的操作、风险和批准/拒绝入口 |
| `execution.waiting`，原因为用户输入 | 等待你补充信息 |
| `agent.delegation.started` | 正在交给其他Agent处理子任务 |
| `artifact.finalized` | 任务产物已经生成，可以查看或下载 |
| `execution.completed` | 任务已完成 |

默认用户界面没有必要显示“记忆查询命中4条”“检查点已写入”“模型请求开始”这类内部细节，开发模式或高级界面可以选择展示更多。这样既保留完整运行事实，又不会让用户被几十种内部事件淹没。运行事件是稳定的应用协议，展示文案和界面形态可以独立迭代。

### 3.6.6 并发、事件顺序和断线重连

同一次执行里的多个工具可能并行，因此事件天然可能交错。例如工具A已经开始执行以后，工具B也开始执行，随后工具B先完成，不能假设事件总是按照“一个工具完成以后另一个才开始”的串行顺序出现。每个工具调用使用自己的`tool_call_id`关联开始、进度、完成和结果事件；多Agent执行则通过父子`execution_id`建立关系。

事件分发层负责为同一次执行分配递增`sequence`，客户端可以用它发现自己是否漏掉了需要持久化的事件。网络重连以后，客户端携带最后成功处理的位置，服务端先返回仍然保留的后续状态事件，再继续推送新事件。网络传输可能造成同一个事件被再次收到，因此消费者还需要根据`event_id`识别已经处理过的事件，不能假定一次连接就一定恰好收到一次。

实时订阅不能反过来拖慢Agent执行。每个SSE连接或终端订阅者可以维护独立的有限缓冲队列，运行时把事件交给事件分发层以后继续推进。某个客户端长期读取过慢时，应丢弃允许丢失的高频增量、要求客户端重新同步，或者直接断开这个订阅者，而不是无限扩大队列最终拖垮执行进程。状态事件一旦出现缺口，则应通过重新查询权威状态和重放持久化事件恢复一致视图。

### 3.6.7 运行事件和Tracing互有关联，但不能互相替代

运行事件和Tracing会记录一些相同事实，例如一次模型请求、一个工具调用、一次失败或整次执行的开始结束，但二者解决的问题不同。运行事件回答“执行过程中发生了什么，应用现在应该如何响应”，因此直接支撑用户实时进度、审批、长任务订阅、状态通知和事件重放。Tracing更关注“这件事经过了哪些调用，每一步耗时多少，父子调用关系是什么，性能瓶颈和错误发生在哪里”。

运行事件不能由某个Tracing SDK支持哪些Span反向决定。Agent应用先按照自己的运行语义定义事件，再根据可观测需要为模型、工具、MCP和其他操作建立Trace和Span。两边可以通过`execution_id`、`event_id`、`trace_id`和`span_id`建立关联，使一次用户看到的“正在执行工具”能够定位到对应调用链，但事件仍然保持自己的应用职责。日志同样独立存在：日志主要记录便于开发和运维排查的文字与上下文，也不能承担稳定的事件协议。

> **工程判断：** 运行事件可以很多，事件边界必须稳定。事件描述执行事实，权威状态仍由执行状态、模型会话和任务资源维护；用户实时反馈只是完整事件流的一种消费方式；Tracing用于调用链和性能分析，不能替代Agent应用自己的运行事件。

### 本章参考资料

1. [Python：asyncio TaskGroup](https://docs.python.org/3/library/asyncio-task.html#task-groups)
2. [FastAPI：Lifespan Events](https://fastapi.tiangolo.com/advanced/events/)
3. [OpenAI Agents SDK：Running Agents / Streaming](https://github.com/openai/openai-agents-python/blob/main/docs/running_agents.md)
4. [LangGraph：StreamMode与任务、检查点、消息等流式事件](https://github.com/langchain-ai/langgraph/blob/main/libs/langgraph/langgraph/types.py)
5. [Pydantic AI：Capability与事件流](https://github.com/pydantic/pydantic-ai/blob/main/docs/capabilities/custom.md)
6. [MCP Python SDK：Progress Notifications](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/handlers/progress.md)
7. [MCP规范：Progress Notification](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/schema/2026-07-28/schema.ts)

---
