# 第一章｜观测：还原一次Agent执行

Agent的执行路径由模型、上下文和外部反馈共同决定。同一个任务即使最终都成功，也可能分别经历直接命中正确工具、反复检索后成功、工具失败后恢复、上下文压缩后继续执行等完全不同的过程。普通应用日志仍然有价值，但单条日志只描述一个局部事实，很难回答某个工具调用属于哪个轮次、某次压缩影响了哪些后续模型请求、一次子执行为什么被创建，以及最终失败究竟发生在模型判断、工具执行还是运行时控制层。

观测服务因此不只收集日志。它需要把已有执行对象组织成一条可以按时间、层级和业务标识查询的链路，同时保持这些对象原来的数据归属。执行状态仍然负责恢复，模型会话仍然保存实际消息历史，任务资源仍然管理文件和产物，观测数据只保存还原过程所需的关联关系、状态、耗时、资源消耗和必要内容引用。这样既能解释执行过程，也不会把观测后端变成第二份运行状态数据库。

## 1.1 先固定身份与生命周期

观测数据会同时出现对话、会话、执行、轮次、链路和观测片段等多种标识。不同框架对`conversation`、`session`和`thread`的命名并不完全一致，但生命周期大体相同：它们都用于关联跨多次调用持续存在的交互状态；另一类标识则表示一次有明确开始和结束的执行活动。这里继续保留产品对话和Agent模型会话的区分，再把执行与观测身份分开，避免后续把一个ID同时拿来表示历史状态、任务执行和链路追踪。

`conversation_id`标识产品层的一段连续对话，用来关联用户输入、最终回答、资源和反馈。`session_id`标识跨多次执行持续使用的Agent会话状态，保存或指向模型交互历史以及继续后续调用所需的状态。Conversation与Session都可能跨多次Execution存在，但所有权不同：Conversation属于产品层，Session属于Agent会话状态层。业界并没有规定二者必须形成统一层级；在当前应用模型里，Session通过`conversation_id`关联所属产品对话，一个Conversation在任一时刻使用一个当前Session，并可因会话重置、分支、状态迁移或模型服务侧会话替换而先后产生多个Session。二者不是同一个身份，Session只是这段产品对话当前使用的模型会话状态。

`execution_id`标识Runtime对一次任务的完整执行，从本次任务输入进入运行时开始，经过Agent Loop推进，直到完成、失败或取消。Execution创建时固定关联当时的`conversation_id`和`session_id`，执行过程中读取并更新这个Session；任务结束以后Session仍可继续存在，下一次用户请求创建新的`execution_id`并继续使用当前Session。某个Execution开始以后，即使产品随后切换了当前Session，也不能把已经存在的Execution悄悄改挂到新的Session。等待审批、补充参数或暂停恢复属于同一次Execution，不重新生成执行标识。Handoff通常继续沿用当前Execution和Session，只改变活动Agent；独立Worker则创建自己的Execution，并按需要建立或使用自己的Session。

`turn_id`继续表示Agent Loop中的一次模型决策循环：构建本轮上下文，发起一次模型调用，再处理模型结果以及由该结果触发的工具调用、交接等动作。一次用户请求往往会产生多个轮次。这里不把“一条用户消息到下一条用户消息”称为Turn，避免和部分框架中的对话轮次含义混淆。模型发出的具体工具调用继续使用`tool_call_id`关联调用请求和执行结果，它只解决工具调用内部的对应关系，不承担更上层的执行身份。

`trace_id`和`span_id`属于观测层。Trace把一组相关观测片段组织成一条链路，Span表示链路中的一次具体操作。大多数同步短任务可以让一次Execution对应一条Trace，但两者仍不是同一个身份；暂停恢复、异步子任务、跨进程执行或链路切分都可能让同一个`execution_id`关联多条Trace。业务查询以`execution_id`还原一次任务，链路系统再用`trace_id`和`span_id`组织具体观测数据。

### 业务执行标识

```mermaid
flowchart TB
    C["conversation_id<br>产品连续对话"] -.-> S["session_id<br>持续会话状态"]
    E1["execution_id<br>第一次任务执行"] -.-> C
    E2["execution_id<br>第二次任务执行"] -.-> C
    E1 -->|"读取 / 更新"| S
    E2 -->|"继续读取 / 更新"| S
    E1 --> T1["turn_id<br>第1次模型决策循环"]
    E1 --> T2["turn_id<br>第2次模型决策循环"]
    T1 -.-> A1["Agent A"]
    T2 -.-> A2["Handoff 后执行主体 Agent B"]
```

### 观测关联

```mermaid
flowchart LR
    E1["execution_id<br>一次执行"] -.-> TR1["trace_id<br>观测链路 A"]
    E1 -.-> TR2["trace_id<br>恢复 / 异步链路 B"]
    TR1 --> SP1["span_id<br>上下文构建"]
    TR1 --> SP2["span_id<br>模型调用"]
    TR1 --> SP3["span_id<br>工具执行"]
```

| 标识 | 表示的对象 | 典型生命周期 |
| --- | --- | --- |
| `conversation_id` | 产品层的一段连续对话 | 跨多次执行，可关联多个Agent |
| `session_id` | 跨多次执行持续使用的Agent会话状态 | 可跨多次执行持续存在，也可因重置、分支或迁移而替换 |
| `execution_id` | Runtime的一次任务执行 | 从任务开始到完成、失败或取消；暂停恢复不改变标识 |
| `turn_id` | 一次模型决策循环 | 只存在于某个Execution内部 |
| `trace_id` | 一段观测链路 | 由观测传播边界决定，可与Execution一对一或一对多 |
| `span_id` | 链路中的一次具体操作 | 只存在于某条Trace内部 |

## 1.2 从执行循环中采集真实事实

一次执行从应用服务创建后，运行时会进入Agent Loop。每个轮次都可能读取模型会话、长期记忆、知识检索结果和任务资源，构建本轮上下文，再发起模型调用。模型可以给出最终结果，也可以产生工具调用；工具结果写回模型历史以后，新的轮次继续推进。长任务中还可能发生上下文压缩、人工审批、交接、子执行、暂停恢复和沙箱操作。应用内的观测客户端只在这些边界采集已经发生的事实并异步发送，观测服务不参与执行顺序，也不为观测需要重新设计一套Loop。

### 观测执行轮次

```mermaid
sequenceDiagram
    participant App as 应用服务
    participant RT as 运行时
    participant Ctx as 上下文构建
    participant Model as 模型
    participant Obs as 观测服务

    App->>RT: 创建执行
    RT->>Obs: 记录执行开始
    loop 每个轮次
        RT->>Obs: 记录轮次开始
        RT->>Ctx: 构建本轮上下文
        Ctx->>Obs: 记录检索、记忆与压缩事实
        Ctx-->>RT: 返回上下文
        RT->>Model: 发起模型调用
        Model-->>RT: 文本或工具调用
        RT->>Obs: 记录模型调用结果
    end
```

### 工具与终止事件

```mermaid
sequenceDiagram
    participant RT as 运行时
    participant Tool as 工具
    participant Obs as 观测服务

    alt 需要工具
        RT->>Tool: 校验并执行
        Tool-->>RT: 工具结果
        RT->>Obs: 记录工具执行事实
    else 任务结束
        RT->>Obs: 记录终止原因与结果引用
    end
```

这里需要区分业务事件和观测记录。执行开始、工具完成、等待审批等运行事件继续服务终端、HTTP流式输出和断线续传；观测客户端可以订阅这些事件，也可以在模型、工具、检索和压缩的执行边界上接收结构化回调，但观测记录不会反过来成为业务事件队列。这样入口协议、事件传输方式或观测后端发生变化时，执行状态和Agent Loop仍然保持稳定。

## 1.3 应用只负责采集，观测服务负责保存和查询

观测能力需要明确分成应用侧和服务侧。应用侧只保留轻量观测客户端，在执行、轮次、模型调用、工具执行、检索、压缩和交接等边界接收结构化事实，再通过批量发送或标准遥测协议交给观测服务。客户端不维护长期索引，不提供跨执行查询，也不在本地计算全局指标。观测服务负责接收、校验、存储、查询和聚合，并根据需要继续导出到OpenTelemetry兼容后端。

```mermaid
flowchart LR
    RT["运行时"] --> CLIENT["观测客户端"]
    APP["应用事件"] --> CLIENT
    CLIENT --> INGEST["观测服务<br>接收接口"]
    INGEST --> BUFFER["缓冲 / 队列"]
    BUFFER --> STORE["观测存储"]
    STORE --> QUERY["链路查询"]
    STORE --> AGG["指标聚合"]
    INGEST --> EXP["协议导出"]
    EXP --> OTEL["OpenTelemetry"]
    OTEL --> BACKEND["Jaeger / Tempo / Langfuse 等后端"]
```

这条链路不能反过来成为Agent执行的硬依赖。观测客户端可以在本地短暂缓冲、批量发送并设置独立超时；服务不可用时优先丢弃低价值遥测或进入受控重试，而不是阻塞模型调用和工具执行。错误、高风险行为和评估执行可以采用更高可靠等级，但即使如此，执行控制权仍然留在运行时。

观测存储中需要一个稳定的链路标识和一组观测片段。链路标识只用于组织观测数据；真正识别一次业务执行的仍然是`execution_id`。一次短任务通常可以落在一条连续链路里，暂停恢复、异步子执行或跨进程迁移以后也可能产生多个链路片段，只要它们都保留原来的执行标识和因果关系，查询层就能重新聚合。同样，观测标识不进入执行状态，也不能用于决定恢复位置。

一条观测片段至少需要记录所属链路、父子关系、操作类别、开始与结束时间、状态，以及能够回到业务对象的标识。动态内容尽量通过引用关联到原对象，不把完整模型消息、工具结果、压缩结果和文件内容复制到观测库。下面的数据结构只表达内部观测模型，字段可以根据存储实现调整：

```python
class ObservationSpan(BaseModel):
    trace_id: str
    span_id: str
    parent_span_id: str | None = None

    execution_id: str
    turn_id: str | None = None
    operation: str
    name: str

    started_at: datetime
    finished_at: datetime | None = None
    status: Literal["running", "ok", "error"]

    attributes: dict[str, JsonValue] = {}
    resource_refs: list[str] = []
```

## 1.4 把已有执行对象映射成稳定的观测语义

观测层最容易出问题的地方，是为了追踪方便重新发明业务对象。这里保持一条简单规则：执行、轮次、工具调用、压缩、交接和子执行仍然使用原来的业务身份，观测片段只描述“这个动作在什么时候发生、属于谁、结果怎样”。同一种动作使用稳定操作类别，动态编号和业务ID放在属性里，避免后续统计时因为名称变化无法聚合。

| 已有执行事实 | 观测表示 | 主要关联信息 |
| --- | --- | --- |
| 一次执行 | 执行范围片段 | `execution_id`、Agent版本、开始和终止状态 |
| 一个轮次 | 轮次范围片段 | `turn_id`、轮次序号、输入输出引用 |
| 一次上下文构建 | 上下文片段 | 消息范围、记忆和检索引用、Token估算 |
| 一次模型调用 | 模型片段 | 模型版本、参数、Token、耗时、结束原因 |
| 一次工具执行 | 工具片段 | `tool_call_id`、工具版本、参数和结果引用、重试 |
| 一次检索或记忆查询 | 检索片段 | 查询、数据源、过滤条件、命中结果引用 |
| 一次上下文压缩 | 压缩片段 | 触发原因、覆盖范围、策略版本、压缩前后规模 |
| 交接、审批、暂停、恢复 | 链路事件 | 状态变化、来源、目标和原因 |
| 子执行 | 独立执行片段或关联链路 | 父子`execution_id`、任务节点和因果关系 |
| 沙箱中的进程执行 | 受控执行片段 | 环境标识、命令、退出状态、资源和产物引用 |

父子关系主要表达包含范围：一次执行包含多个轮次，一个轮次包含上下文构建、模型调用和可能的工具执行。因果关系则不一定等于父子关系。例如模型调用结束以后才真正执行工具，两者可以通过同一个`tool_call_id`建立关联；交接创建了新的子执行时，可以记录来源执行、目标执行和触发事件。顺序关系以业务序号和时间戳共同恢复，不能依赖观测数据到达后端的先后顺序，因为批量发送、异步上报和网络重试都可能改变写入顺序。

## 1.5 轮次、上下文和压缩必须能连成一条因果链

轮次是定位Agent判断错误最有价值的范围之一。观测查询需要能够看到某一轮模型实际获得了哪些消息范围、召回了哪些记忆或知识、是否发生压缩，以及模型随后给出了什么行动。这里记录的是来源和引用关系，不要求永久保存一份完整上下文副本。模型会话仍然是消息历史的权威来源，记忆和知识服务仍然保存自己的内容，观测层只说明本轮用了哪些数据。

长任务中的压缩尤其需要保留前后关系。假设任务要求Agent始终不能修改`tests/`目录，前十几个轮次都遵守约束；第十五轮发生压缩后，后续上下文不再包含这条规则，第十九轮Agent调用文件工具修改了测试文件。只看最终评估只能知道“发生了禁止修改”，而完整链路可以把问题定位到压缩结果和后续上下文之间。这个结论只有在压缩前后的内容范围、策略版本、轮次关系和工具调用都能关联时才成立。

```mermaid
flowchart LR
    T14["第14轮<br>上下文仍含禁止修改 tests/"] --> CP["第15轮<br>发生上下文压缩"]
    CP --> T16["第16轮<br>新上下文缺少该约束"]
    T16 --> T19["第19轮<br>模型产生文件修改调用"]
    T19 --> TOOL["工具修改 tests/test_api.py"]
    TOOL --> FAIL["评估发现规则违反"]
```

同样的关系也适用于工具结果。一个工具执行成功，并不代表Agent正确使用了结果。观测必须能继续追到下一轮：工具结果是否写入模型会话，本轮上下文是否包含它，模型是否基于这个事实调整了行动。这样才能区分“工具返回错误”“运行时没有把结果写回”“上下文漏掉结果”和“模型看到了正确结果但判断错误”这几类完全不同的问题。

## 1.6 交接、子执行和沙箱保持自己的边界

多Agent任务会让单条父子调用树变得更复杂。交接本身是一次控制权变化，真正启动另一个Agent以后才产生新的子执行。观测层需要同时保留父执行、来源Agent、目标Agent、触发轮次和子`execution_id`，随后把子执行自己的轮次、工具和结果独立记录。父Agent恢复以后，再通过子执行结果的引用继续推进。这样既能查看整项任务，也能单独分析某个Worker为什么失败。

沙箱同样不应被压成一个普通工具耗时。工具或Skill脚本进入沙箱以后，环境创建、文件准备、进程启动、网络拒绝、资源超限和产物生成都可能影响结果。观测层可以把一次沙箱调用记录为工具片段下面的受控执行片段，并关联退出码、标准输出摘要、错误引用和产物标识。沙箱负责执行安全和资源边界，观测服务只保存已经发生的结果，两者不会因为需要追踪而改变原有职责。

```mermaid
flowchart TB
    P["父执行"] --> H["交接事件"]
    H --> W["子执行"]
    W --> WT["子执行轮次"]
    WT --> TOOL["工具 / Skill脚本"]
    TOOL --> SB["沙箱"]
    SB --> PROC["进程执行"]
    PROC --> ART["产物 / 错误"]
    ART --> WRES["子执行结果"]
    WRES --> P2["父执行继续"]
```

## 1.7 指标从观测事实聚合，不写回运行模型

链路记录回答“这一次为什么这样执行”，指标回答“一批执行整体表现怎样”。两类数据的来源相同，但存储和查询方式不同：Trace和Span保留单次执行的完整因果关系，指标服务把其中稳定的数值事实按时间窗口和低基数维度聚合。一次执行结束后，可以先在观测服务内部形成一份执行摘要，再由指标聚合层计算跨执行趋势；这份摘要属于观测数据，不回写Runtime的执行状态。

执行摘要需要保留能直接从观测事实计算出的数值，而不是业务判断。例如可以记录总耗时、活动耗时、暂停等待时间、首个输出耗时、轮次数、模型调用次数、工具调用次数、工具错误与重试次数、检索和压缩次数、交接与子执行数量、输入和输出Token、缓存Token、推理Token、模型费用、沙箱启动和进程执行耗时等。`execution_id`可以作为摘要记录的查询键，但不会成为时序指标标签。

```python
class ExecutionMetricSnapshot(BaseModel):
    execution_id: str
    status: Literal["completed", "failed", "cancelled"]
    termination_reason: str | None = None

    wall_duration_ms: int
    active_duration_ms: int
    paused_duration_ms: int = 0
    first_output_latency_ms: int | None = None

    turn_count: int
    model_call_count: int
    tool_call_count: int
    tool_error_count: int
    tool_retry_count: int
    retrieval_count: int
    compaction_count: int
    handoff_count: int
    child_execution_count: int

    input_tokens: int
    output_tokens: int
    cached_input_tokens: int = 0
    reasoning_tokens: int = 0
    model_cost: Decimal | None = None
```

这里的`completed`只表示运行时正常结束，不能直接解释成“任务成功”。Agent完全可能顺利完成执行，却给出错误答案、修改了错误文件或违反业务规则。任务成功率、规则违反率、评估分数以及“每个成功任务的成本”必须在第二章的评估结果产生以后，再把评估数据与观测数据按`execution_id`关联计算。观测层自身只能给出执行完成率、执行失败率、取消率、异常终止原因分布等运行质量指标。

| 指标组 | 需要采集的原始事实 | 常用聚合指标 | 主要用途 |
| --- | --- | --- | --- |
| 执行量与状态 | 执行开始、结束、状态、终止原因 | 执行量、完成率、失败率、取消率、各终止原因占比 | 判断流量变化和运行时稳定性 |
| 端到端延迟 | 执行开始、首个输出、结束、暂停与恢复时间 | 总耗时P50/P95/P99、活动耗时P95、首个输出耗时P95、等待时间占比 | 区分用户感知延迟、Agent实际工作时间和人工等待时间 |
| 模型调用 | 模型、调用时间、状态、Token、缓存与推理Token | 每次执行模型调用数、模型调用耗时P95、输入/输出Token分布、缓存Token占比 | 定位模型延迟和上下文膨胀 |
| 工具调用 | 工具名、版本、耗时、状态、错误、重试 | 每次执行工具调用数、工具错误率、重试率、各工具耗时P95 | 识别不稳定工具和重复尝试 |
| 上下文与压缩 | 上下文大小、压缩触发、压缩前后大小 | 压缩触发率、每次执行压缩次数、压缩比例、压缩后Token变化 | 观察长任务的Context压力 |
| 检索与记忆 | 查询次数、返回条数、耗时、来源 | 每次执行检索次数、检索耗时P95、返回结果数量分布 | 发现过度检索和检索延迟 |
| 多Agent执行 | 交接、子执行、父子关系、等待时间 | 交接次数、子执行数量、子执行耗时P95、父执行等待子执行时间 | 分析编排复杂度和委派成本 |
| 沙箱 | 环境创建、进程、退出码、超时、资源限制、网络拒绝 | 启动耗时P95、进程耗时P95、超时率、资源超限率、网络拒绝次数 | 判断代码执行环境是否成为瓶颈 |
| 成本 | 每次模型调用的Token和价格版本，或自托管资源用量 | 单次执行成本、模型成本占比、不同Agent版本的成本分布 | 控制预算并比较版本变化 |

延迟不要只保存一个`duration`。一次需要人工审批的长任务可能墙钟时间达到半小时，但Agent实际只工作了几十秒，因此至少要区分`wall_duration`、`active_duration`和`paused_duration`。流式模型还应记录从模型请求发出到收到首个输出块的时间；如果后端能提供首Token时间，则继续保留更细粒度数据。跨执行比较时优先使用直方图计算P50、P95和P99，平均值只作为补充，因为少量长尾请求很容易被平均值掩盖。OpenTelemetry当前的GenAI指标也采用这一思路，提供模型操作耗时、首个输出块时间、Token用量、Agent调用耗时和工具执行耗时等直方图指标。

Token和成本需要在模型调用这一层先算清楚，再向执行层汇总。供应商返回Usage时优先保存供应商值，并区分输入、输出、缓存读取、缓存写入和推理Token；缓存Token是否已经包含在输入Token中，要遵循供应商字段语义，不能再次相加。成本也要记录价格来源或`pricing_version`，避免模型调价以后历史成本被当前价格重新计算。自托管模型没有直接账单时，可以用GPU秒、实例运行时间或内部资源单价计算估算成本，但应和供应商实际账单成本分开标记。

指标还需要控制维度基数。适合作为聚合维度的是环境、应用名、Agent名称和版本、模型、Prompt版本、工具名称和版本、操作类型、状态、错误类型、终止原因等数量有限且稳定的字段。`execution_id`、`conversation_id`、`session_id`、`turn_id`、`trace_id`、`span_id`以及用户标识都不适合直接作为指标标签；这些高基数字段保留在Trace索引中，用于从告警或异常指标反查具体执行。否则时间序列数量会随着请求量持续增长，指标存储很快失去可控性。

聚合口径也要保持一致。调用次数和重试次数不能混在一起：一次逻辑模型调用如果内部重试三次，应该同时记录`model_call_count = 1`和`model_attempt_count = 3`，这样才能区分Agent主动多调用模型与网络层自动重试。工具调用同理。比率统一从同一个时间窗口内的计数计算，例如`tool_error_rate = tool_error_count / tool_call_count`，不能拿不同采样率或不同时间范围的数据相除。经过采样的Trace如果继续参与指标计算，还要保存采样策略和采样率，否则流量、错误率和成本都会失真。

观测服务本身也必须有一组独立的健康指标，否则业务指标可能在采集链已经丢数据的情况下仍然看起来正常。至少需要监控接收记录数、客户端丢弃数、队列积压、批量发送延迟、写入失败数、导出失败数和当前采样率。出现`dropped_observation > 0`或队列持续积压时，仪表盘上的Agent指标应该被视为不完整数据，而不是直接用于版本判断。

生产采集还要控制内容范围。默认全量保存的应是类型、时间、状态、版本、业务标识、Token和错误类型等低敏感结构化信息；模型输入输出、工具参数和结果、检索内容、记忆内容、压缩结果以及用户文件通常需要脱敏、截断或只保存引用。错误、高风险行为和评估执行可以提高采集精度，稳定的大规模生产流量再根据成本和隐私要求采样。

OpenTelemetry可以作为观测客户端到服务端的传输方式，也可以作为观测服务向外部后端继续导出的协议。已经有标准定义的模型调用、Token用量、Agent调用和工具执行指标优先映射标准语义；压缩、交接等待时间、子执行数量等Agent应用特有指标继续保留内部定义。协议负责传输和兼容，指标的业务查询仍然以现有Agent、版本和执行对象为基础。

### 本章参考资料

1. [OpenTelemetry：Generative AI Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
2. [OpenTelemetry：GenAI Attributes Registry](https://opentelemetry.io/docs/specs/semconv/registry/attributes/gen-ai/)
3. [OpenAI Agents SDK：Tracing](https://openai.github.io/openai-agents-python/tracing/)
4. [Langfuse：Tracing](https://langfuse.com/docs/observability/overview)
5. [OpenAI Agents SDK：Sessions](https://github.com/openai/openai-agents-python/blob/main/docs/sessions/index.md)
6. [LangGraph SDK：Thread与执行数据模型](https://github.com/langchain-ai/langgraph/blob/main/libs/sdk-py/langgraph_sdk/schema.py)
7. [Microsoft Agent Framework：Session Identity](https://github.com/microsoft/agent-framework/blob/main/docs/decisions/0029-python-agent-session-identity.md)

---
