# 第二章｜Agent工程体系由什么组成

最小Agent配置加上一条执行循环，已经足以完成简单任务。但随着输入变长、工具增多、任务持续时间拉长，系统会遇到一组新的问题：外部能力如何统一接入，模型每一轮应该看到什么，运行中断后如何恢复，代码和文件在哪里执行，问题发生后如何还原过程，以及不同模型和Agent如何被业务系统统一调用。

这些问题会把Agent从一个Demo推向完整的工程体系。下面列出的组件不是需要一次安装齐全的功能清单，也不处在同一个抽象层。它们分别处理能力、信息、运行、环境、安全、观测和基础设施问题，并在Runtime组织的一次Run中协同工作。

## 2.1 Agent定义：Model与Prompt

Model决定Agent能够完成怎样的理解、推理、工具调用和内容生成。模型能力、上下文窗口、输出协议、延迟和成本都会影响Agent的每一步判断，所以Model应作为独立组件选择、配置和版本化，而不应隐藏在某个固定框架内部。Prompt定义Agent长期遵循的任务说明、行为边界、工具使用原则和输出要求。它解决的是模型“应该怎样判断和表达”，不是系统“是否允许执行”。权限、审批、预算和数据访问必须由程序控制；写进Prompt，并不等于形成可靠约束。

## 2.2 能力系统：Tools、MCP、Skills与RAG

Agent需要通过外部能力获得事实和执行动作，但Tool、MCP、Skill和RAG解决的并不是同一个问题。

| 组件 | 主要作用 | 为什么需要 |
| --- | --- | --- |
| Tools | 向模型提供可以选择和调用的能力接口。 | 让Agent能够查询真实信息、执行计算或者改变外部系统。 |
| MCP | 标准化连接外部Tools、Resources和Prompts。 | 减少Agent与不同能力提供方之间的专用集成。 |
| Skills | 按需提供完成特定任务所需的步骤、脚本、模板和参考资料。 | 避免把所有专业方法长期塞进Prompt，也让一类任务的经验可以复用。 |
| RAG | 从外部知识源检索当前任务需要的信息，并将结果提供给模型。 | 解决模型参数知识无法覆盖私有、实时或大规模业务知识的问题。 |

Tool是Agent侧能够直接调用的能力抽象；MCP是这些能力和资源的一种标准接入方式。Tool不依赖MCP才能存在，通过MCP接入的工具最终也需要进入Agent的Tool体系，才能被模型选择和执行。

Skill更接近一组程序性知识。它告诉Agent完成某类任务时应该采用什么步骤、读取哪些资料、运行哪些脚本，也可能组织多个Tools共同完成任务。RAG则负责从知识源中找到与当前问题相关的内容。Skill回答“这类任务应该怎样做”，RAG回答“这次任务需要哪些知识”，两者都可能影响Context，但不等于Context本身。

## 2.3 信息与工作状态：Context、Memory、State和Files

Agent运行过程中会产生多种信息。它们可能最终都被模型读取，却不能因此归为同一种数据。Context、Memory、State和文件的区别，主要来自它们服务的对象和生命周期不同。

| 组件 | 主要作用 | 为什么需要 |
| --- | --- | --- |
| Context Management | 构建某一次模型调用实际可见的输入。 | 模型上下文窗口有限，系统必须选择、组织和压缩当前最相关的信息。 |
| Memory | 保存需要跨轮次、Session或Run继续复用的信息。 | 模型本身不会自动长期保留用户偏好、历史结论和任务经验。 |
| State | 记录当前Run已经完成什么、正在等待什么以及下一步可以怎样继续。 | 任务进度和业务状态不能只存在于模型对话中。 |
| Session | 组织属于同一段连续交互的消息、运行和用户身份。 | 多轮请求需要明确的归属和连续性边界。 |
| Checkpoint | 保存某个时刻可以恢复的State快照。 | 长任务需要在中断、审批或失败以后继续执行。 |
| 临时文件与Artifacts | 保存中间材料、外部数据和需要交付的正式产物。 | 大段内容和结构化成果不适合始终停留在模型Context中。 |

Context不是一个永久存储系统，而是系统在某一时刻为模型构建的可见信息。Prompt、历史消息、Tool Schema、Tool Result、RAG结果、Memory召回内容、Skill说明和文件摘要，都可能成为Context的来源。Context Management负责决定哪些内容进入本轮请求、以什么顺序出现，以及上下文过长时应该保留、删除或压缩什么。Memory保存的是未来任务仍可能需要的信息，但Memory只有经过检索和筛选并进入Context，模型才能在当前调用中使用。State记录的是当前任务的执行事实，例如已完成步骤、审批状态和重试次数；Session确定多轮交互和运行的归属范围；Checkpoint则保存可以恢复的State快照。它们都与“保留过去”有关，却不能与用户长期偏好混在同一个Memory概念里。

临时文件服务于一次运行中的中间计算，例如下载的资料、待分析的代码片段和尚未完成的草稿；Artifact则是需要交付、保存或继续使用的正式产物，例如报告、代码补丁和结构化数据。二者都可以帮助Agent把大块内容从Context中卸载出来，但保存周期和业务价值不同。这些信息最终需要进入不同的数据存储。Memory Store、State Store、Artifact Store和Trace Store可以共享数据库、对象存储或文件系统，但分别服务于长期信息、运行状态、正式产物和执行证据。底层存储介质可以相同，数据所有权、生命周期、权限和失效规则不能因此混在一起。

## 2.4 运行与执行环境：Runtime、Sandbox和控制策略

Runtime或者Execution Engine是Agent真正运行的控制中心。它维护Agent Loop，构建Context，调用Model，解析模型输出，执行Tools，更新State，并根据成功条件、错误、预算和终止规则决定任务是否继续。模型负责判断下一步，Runtime负责让这一步在程序边界内真正发生。Sandbox为代码、命令和文件操作提供隔离的执行环境。它限制Agent能够访问的目录、网络、进程、凭证和系统资源，避免模型提出的错误行动直接影响宿主系统。Sandbox不是Agent的思考组件，而是Tools、Skills和Runtime执行高风险动作时共同依赖的环境边界。

权限、策略、审批和Guardrail进一步限制Runtime可以接受哪些行动。权限回答当前身份能否执行，Policy定义预算、超时和行为规则，Approval在高风险动作前把控制权交给人，Guardrail则对输入、输出或中间行动进行检查。这些机制可以相互配合，但都不能由Prompt完全替代。当一个Agent无法合理承担全部任务时，Runtime还可能进入多Agent编排。Orchestrator–Worker由中心Agent保留控制权并委派子任务，Handoff则把当前任务的控制权转移给另一个Agent。它们解决的是任务和控制权怎样在多个Agent之间分配，不是让Agent数量越多越好。

## 2.5 运行证据：Event、Log、Trace、Metric与Evaluation

Agent运行具有多轮、动态和非确定性的特点，只保存最终回答，通常解释不了任务为什么成功或失败。运行过程中必须留下能够还原事实、定位问题和比较版本的证据。

| 组件 | 主要作用 | 为什么需要 |
| --- | --- | --- |
| Event | 表示模型调用、Tool执行、审批、文件生成和Run结束等运行事实 | 为状态推进、流式交互、持久化和外部系统集成提供统一信号 |
| Log | 记录调试信息、错误和运行说明 | 帮助开发者查看局部问题和系统行为 |
| Trace | 关联一次Run中的模型调用、Tool调用、错误、状态变化和耗时 | 还原Agent的完整执行路径及因果关系 |
| Metric | 聚合成功率、延迟、Token、成本、错误率和资源消耗 | 观察Agent在大量运行中的整体性能和稳定性 |
| Evaluation | 使用任务集、规则、评估器和版本实验判断Agent质量 | 证明修改是否有效，并发现能力退化和新的失败模式 |

Event描述运行过程中已经发生的事实，Trace把相关操作组织成一条可以分析的执行轨迹，Metric再从大量运行中汇总趋势。Evaluation读取最终结果和必要的过程证据，判断Agent是否完成任务、是否违反约束，以及新版本相对旧版本究竟发生了什么变化。这几类数据的用途不同。Trace不是格式更复杂的Log，Evaluation也不是在Trace页面上附加一个分数。只有分别保留运行事实、执行结构、聚合指标和质量判断，Agent修改后的效果才可能被可靠验证。

## 2.6 基础设施：LLM Gateway、Agent Gateway与Cache

当多个Agent、模型和业务系统共同运行时，模型接入和Agent接入会逐渐形成两条不同的基础设施链路。LLM Gateway位于Runtime与模型提供商之间，Agent Gateway位于业务应用与Agent Runtime之间。

| 组件 | 主要作用 | 为什么需要 |
| --- | --- | --- |
| LLM Gateway | 统一模型协议、认证、路由、限流、重试、调用记录和费用统计。 | 避免每个Agent分别适配和治理不同的模型服务。 |
| Agent Gateway | 统一Agent发现、路由、身份、Session、运行提交、流式输出、查询和取消。 | 让不同业务应用通过稳定接口使用Agent，而不直接依赖内部Runtime实现。 |
| Prompt Cache | 复用相同模型请求前缀的计算。 | 降低重复Prompt和长上下文带来的模型延迟与成本。 |
| Agent Cache | 在条件允许时复用完整Agent结果或部分执行结果。 | 避免相同或高度相似的任务重复进入整个Agent Loop。 |

Prompt Cache仍然会产生一次新的模型生成，也不会跳过Agent Loop；它通常由模型提供商或LLM Gateway附近的模型访问层处理。Agent Cache则位于Agent入口或具体执行节点之前，命中以后可能直接返回历史结果，或者跳过某个昂贵步骤。两者复用的对象不同，不能因为都叫Cache就混成同一种机制。

Agent Gateway和Agent Cache目前也没有像MCP一样统一的行业规范。本书使用这两个名称描述明确的工程位置：Agent Gateway负责统一接入和运行治理；Agent Cache负责完整任务结果或执行节点的复用。后续进入具体实现时，还需要继续定义缓存键、上下文和权限隔离、数据时效、失效条件以及哪些任务绝不能缓存。LLM Gateway、Agent Gateway、Prompt Cache和Agent Cache不是单个Agent形成最小闭环的必要组件。只有当模型提供商、Agent数量、调用方和运行规模增加以后，它们才逐渐表现出独立建设的价值。把它们放在整张知识地图的外围，可以避免把基础设施误解为Agent本身的组成。

## 2.7 一次完整运行中的组件关系

这些组件最终会在一次真实Agent Run中汇合成下面的关系：

### 控制路径

```mermaid
flowchart LR
    U["用户或业务应用"] --> AG["Agent Gateway"]
    AG --> AC["Agent Cache"]
    AC -->|"未命中"| R["Runtime / Execution Engine"]
    R --> C["Context Management"]
    R --> L["LLM Gateway"]
    R --> T["Tool体系"]
    R --> S["State / Checkpoint"]
```

### 上下文与模型

```mermaid
flowchart LR
    C["Context Management"] --> I["Prompt · Skill · RAG · Memory · Files"]
    L["LLM Gateway"] --> PC["Prompt Cache"]
    PC --> M["Model"]
```

### 工具副作用与观测

```mermaid
flowchart LR
    T["Tool体系"] --> N["本地Tool / MCP连接"]
    N --> X["Policy / Approval / Sandbox"]
    X --> F["Temporary Files / Artifacts"]
    R["Runtime / Execution Engine"] --> O["Event / Trace"]
    O --> E["Evaluation"]
```

这张图表达的是职责和依赖，不是唯一部署拓扑。小型Agent可以把Runtime、Context、Tools和文件管理放在同一个进程中；大型系统也可以把Gateway、Memory、Sandbox和观测服务分别部署。无论具体形态怎样变化，组件边界仍然应该清楚：谁负责判断，谁负责执行，哪些信息进入模型，哪些数据需要持久化，动作在哪里发生，运行证据由谁记录。

## 2.8 后续章节怎样展开

第一部分先确定组件的定义、作用和位置。后续各部分沿着这张地图，分别进入具体机制和工程实现。

| 组件范围 | 正式展开位置 |
| --- | --- |
| Model、Prompt、Tools、MCP、Skills，以及LLM Gateway接入边界与Prompt Cache机制 | 第二部分｜Agent构建：模型、Prompt与能力系统 |
| RAG、Context Management、Memory和Context Compaction | 第三部分｜Agent上下文：记忆、构建与压缩 |
| Runtime、State、Checkpoint、Sandbox、控制策略与多Agent编排 | 第四部分｜Agent运行：Runtime、状态与多智能体编排 |
| Session、Temporary Files、Artifacts与应用接口 | 第五部分｜Agent应用：从能力组装到可运行服务 |
| Event、Log、Trace、Metric与Evaluation | 第七部分｜Agent质量：观测、评估与持续优化 |
| LLM、MCP与Agent Gateway的平台实现，共享Sandbox、Registry、Agent Cache及平台治理 | 第六部分｜Agent平台：基础设施与共享服务 |

### 本章参考资料

1. [Model Context Protocol：Architecture](https://modelcontextprotocol.io/docs/learn/architecture)
2. [Agent Skills：Specification](https://agentskills.io/specification)
3. [OpenAI Agents SDK：Tracing](https://openai.github.io/openai-agents-python/tracing/)
4. [OpenAI API：Prompt Caching](https://developers.openai.com/api/docs/guides/prompt-caching)
