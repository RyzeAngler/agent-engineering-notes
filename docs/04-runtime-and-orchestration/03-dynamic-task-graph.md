# 第三章｜动态任务图：从复杂任务拆分到确定性执行

## 3.1 为什么需要动态任务图

Orchestrator–Worker适合处理少量、边界清楚的委派。主智能体知道下一步要交给谁，也能在Worker返回以后继续判断。比如先让一个Worker分析代码，再让另一个Worker运行测试，这几步的先后关系由主智能体自己维护就够了。

任务继续变大以后，执行关系会先变得难以管理。几项工作可以同时开始，另一些必须等待多个上游结果；某一步失败，只应该影响依赖它的部分；执行过程中还可能发现原计划漏了一步。此时出现了两类不同的问题：哪些工作应该存在、它们之间是什么关系，需要模型理解任务后做判断；哪些工作此刻已经满足依赖、可以开始执行，则可以由程序直接计算。

```mermaid
flowchart LR
    A["分析后端"] --> C["生成修改方案"]
    B["分析前端"] --> C
    C --> D["修改代码"]
    D --> E["单元测试"]
    D --> F["静态检查"]
    E --> G["汇总结果"]
    F --> G
```

把这组关系显式保存下来，就得到任务图。它的作用不是把每一步都包装成智能体，而是把工作单元和依赖关系从主智能体的临时判断中拿出来，交给运行时持续维护。任务图建立以后，编排智能体负责调整语义结构，运行时根据依赖推进执行，两者不必挤在同一个Agent Loop里。

固定工作流和动态任务图处理的是两层不同的问题。固定工作流的节点和流转路径在开发时已经确定，运行时按既定结构执行；动态任务图围绕当前目标临时生成，节点数量、使用的执行能力和依赖关系都可能变化，必要时还会根据执行结果调整。LangGraph这类框架也不等同于本章的任务图：它首先是一种应用执行模型，开发者定义共享状态（State）、节点（Node）和边（Edge），节点执行函数逻辑并更新状态，边决定后续路径；同时还支持条件分支、`Command`、`Send`等运行时路由，因此两者的区别并不是“静态图”和“动态图”。

本章的任务图是一份运行时任务数据，保存这次目标需要哪些工作、每项工作使用什么能力，以及它们之间的依赖。模型修改的是这份任务数据，运行时负责校验、补全和调度，并不改写执行引擎本身的程序拓扑。两种图可以同时存在：应用可以用LangGraph组织“编排 → 校验 → 调度 → 结果处理”的控制流程，而调度节点内部维护当前任务生成的动态任务图；前者规定程序怎样运行，后者记录这次任务要做什么。

这里的动态任务图、自动重规划和能力自动选择，都是本文采用的工程模式，不是行业统一标准。实现时也可以使用固定工作流、普通队列或其他调度方式，只要节点依赖、权限和恢复状态仍能被程序验证。

```mermaid
flowchart TB
    subgraph APP["执行框架图"]
        P["编排"] --> V["校验"] --> S["任务图调度"] --> R["结果处理"]
        R --> P
    end

    subgraph TASK["当前任务的动态任务图"]
        A["分析前端"] --> C["生成方案"]
        B["分析后端"] --> C
        C --> D["修改代码"]
        D --> E["单元测试"]
        D --> F["静态检查"]
    end

    S -.维护.-> TASK
```

## 3.2 任务图由什么组成

一张最小的任务图由节点和边组成。节点表示当前任务里一项可以独立开始、结束并产出结果的工作，边表示节点之间的依赖关系。相同的执行能力可以在一张图里被使用多次，因此节点不是能力定义本身，而是这项能力在当前任务中的一次使用。

```mermaid
flowchart LR
    A["node_a<br>读取并解析北区订单"] --> C["node_c<br>汇总并审计订单"]
    B["node_b<br>读取并解析南区订单"] --> C
```

节点也不等同于智能体。它只描述一项工作，以及完成这项工作所需的执行能力。需要围绕局部目标持续判断、调用Tool并根据结果继续行动时，可以把节点交给Worker智能体；动作和输入已经明确时，直接交给Tool或服务执行；一组步骤已经固化成稳定流程时，则交给工作流。Skill只提供知识、方法和执行规范，可以在构造Worker或工作流执行环境时按需加载。任务图本身只保存当前工作、能力引用和依赖关系，节点内部是否启动Agent Loop、调用哪些Tool、加载哪些Skill，都由对应能力处理。

为了让运行时在执行节点时找到对应实现，每个节点都需要稳定的能力引用；为了让编排智能体能够理解和选择这些引用，又不能把完整实现塞进任务图，可以为每项可执行能力提供一层轻量的能力描述。下面给出本书建议的最小实现：

```python
class CapabilityDescriptor(BaseModel):
    code: str
    name: str
    description: str
```

`code`是运行时能够解析的稳定标识，`name`和`description`用于模型理解和检索。执行入口、权限、超时、依赖服务和内部配置仍留在资源层。节点只引用能力标识，不复制能力实现。

## 3.3 可执行能力从哪里来

任务图里的能力不能由模型临时编一个名字出来，它必须能被运行时解析到当前环境中实际存在的执行对象。工程上可以把这些对象组织成一个逻辑资源池，底层仍由各自的注册层管理：专业智能体定义放在智能体注册表，Tool或服务由工具注册层管理，已经固化的子流程由工作流系统提供。智能体能力既可以注册成完整定义，在节点执行时直接启动，也可以注册成模板或工厂，由运行时结合节点任务和资源构造临时Worker，并装配允许使用的Tool和Skill。编排智能体只负责选择能力，不生成模型配置、提示词、凭据或权限。

资源很少时，可以把少量能力描述直接放入编排智能体的上下文；规模扩大后，这种方式会迅速占用上下文并干扰选择，更适合保留一个稳定的搜索Tool，让模型围绕当前局部目标按需查找能力。搜索只作用在能力描述这一层，返回少量候选，不提前加载完整Tool结构、Skill正文、智能体提示词或工作流内部定义。

```mermaid
flowchart LR
    O["编排智能体"] -->|"search_capabilities('订单数据抽取')"| I["资源索引"]
    I --> R["Top-K 能力描述<br>code · name · description"]
    R --> O
```

搜索Tool先在程序侧限定可见范围。用户权限、当前环境、租户隔离、资源是否已经部署等条件，都应在检索前或返回结果前完成过滤，模型只能从当前执行有资格使用的能力中选择。检索可以使用BM25、向量搜索或混合召回，返回结果只保留完成选择所需的能力描述和稳定`code`。能力搜索可以发生多次：编排智能体先围绕当前目标得到一组候选并形成初步拆分，规划到某个节点时如果缺少合适能力，再针对这个局部目标继续搜索。资源池即使很大，进入一次模型上下文的仍然只是当前相关的少量能力描述；能力被选中以后，运行时再根据`code`解析完整定义和执行入口。

## 3.4 编排智能体应该生成什么

拿到能力搜索结果以后，模型只需要给出它真正负责的语义决策：当前有哪些节点、每个节点要完成什么工作、引用哪项已经发现的能力，以及节点之间的依赖关系。能力完整定义来自资源池，执行ID、状态、权限、超时和资源绑定则由运行时掌握；如果把这些内容也塞进同一份结构化输出，只会增加JSON负担和字段约束错误。下面的数据结构是本书建议的最小任务图提案：

```python
from pydantic import BaseModel


class PlannedNode(BaseModel):
    key: str
    task: str
    capability_code: str


class PlannedEdge(BaseModel):
    source: str
    target: str


class GraphProposal(BaseModel):
    nodes: list[PlannedNode]
    edges: list[PlannedEdge]
```

`key`只是这次任务图提案内部引用节点的局部名称，便于依赖关系指向它；正式的`node_id`由运行时生成。`task`描述当前节点要完成的工作，`capability_code`必须来自资源搜索结果或当前已知的可见能力，边只表达依赖：`source`成功以后，`target`才具备继续执行的条件。状态、重试次数、超时、并发上限、权限、执行ID、资源绑定和输入输出结构定义都由程序维护，不需要模型生成；任务图提案只保存模型做出的语义决策，运行时再把它转换成可执行状态。

边默认也不要求模型描述字段级映射。如果下游节点需要上游产生的数据，上游应把它作为`AgentData`写入`artifacts`，运行时再沿依赖关系把这些产物加入下游资源。`WorkerOutput.result`用于说明完成情况，不承担任务图里的结构化数据传输；真正需要被下游消费的数据应进入`artifacts`。只有业务确实要求字段级映射时，才在执行层增加专门规则，不把这类复杂度放进基础任务图提案。

## 3.5 运行时如何把计划变成可执行任务图

模型返回的`GraphProposal`还不能直接执行。里面只有局部节点引用、任务、能力代码和依赖关系。运行时要把这些语义信息和系统已经掌握的资源、策略、状态合在一起，形成调度器能够使用的任务图。这个过程可以看成一次任务图物化：

```mermaid
flowchart TD
    P["GraphProposal<br>nodes + edges"] --> V
    subgraph R["运行时"]
        V["校验节点与边"] --> C["解析能力"]
        C --> I["生成正式 node_id"]
        I --> B["绑定当前任务资源"]
        B --> A["应用权限与执行策略"]
        A --> S["初始化运行状态"]
        S --> D["持久化任务图"]
    end
    D --> E["可执行任务图"]
```

不同数据应由真正掌握它的一层产生：

| 数据 | 来源 |
| --- | --- |
| Node任务 | 编排智能体 |
| 能力选择 | 编排智能体从搜索结果中选择 |
| Edges | 编排智能体 |
| 能力完整定义 | 资源池 |
| 正式`node_id`与任务图标识 | 运行时 |
| 任务资源 | 当前执行资源与上游产物 |
| 权限、超时、重试与并发策略 | 运行时与能力执行策略 |
| 状态、错误和执行引用 | 实际执行过程 |

对于没有入边的节点，运行时从当前执行已有的任务资源构造输入；存在入边的节点除了继承这些资源，还会在上游完成后获得对应的`artifacts`。能力如果由Worker实现，可以直接构造`AgentTaskInput(task=node.task, resources=...)`；其他能力则由自己的执行适配层把同一组资源转换成它需要的输入，任务图不需要知道能力内部怎样调用Tool或怎样组织提示词。物化之前还要做确定性校验：节点局部`key`不能重复，边引用必须存在，整张图不能成环，`capability_code`必须仍然可用，节点和边的数量也应受预算限制。校验失败时返回具体诊断给编排智能体修正任务图提案；只有通过校验并完成能力解析以后，任务图才成为可调度事实。

## 3.6 任务图如何执行和传递结果

任务图物化完成后，哪些节点可以运行就不再需要模型判断。没有未完成前置依赖的节点进入可执行集合，多个彼此独立的节点可以并行；一个节点成功以后，运行时更新它的状态和输出，再检查直接下游是否已经满足全部依赖。规模较小时扫描整张图即可，节点较多时可以维护反向依赖或未完成依赖计数，把刚刚变为可执行的节点推入就绪队列。

```python
def on_node_succeeded(node_id):
    for target in downstream_of(node_id):
        remaining_dependencies[target] -= 1
        if remaining_dependencies[target] == 0:
            ready_queue.put(target)
```

节点进入可执行状态以后，运行时根据能力类型选择对应的执行适配器：`agent`能力会创建或恢复Worker智能体，并使用`AgentTaskInput`组织任务和资源；`tool`能力直接进入Tool执行层，由确定性代码校验参数并执行动作；`workflow`能力交给既有工作流执行器。根节点读取当前任务资源，下游节点再叠加入边对应的上游`artifacts`，上游结果成功持久化以后才向下游传播，避免后续节点读到半成品。Worker能力继续复用已经定义好的业务输入输出：

```mermaid
flowchart TD
    I["AgentTaskInput<br>task + resources"] --> N["节点执行"]
    N --> O["WorkerOutput<br>result + artifacts"]
    O --> P["运行时持久化结果"]
    P --> D["沿依赖关系将产物加入下游 resources"]
```

如果下游依赖某项结构化结果，上游就应该把它放进`artifacts`，例如`type="json"`的数据或文件资源，`result`只负责描述完成情况和主要结论。这样任务图的数据流不依赖解析自然语言总结，文件、表单、表格和普通JSON也继续使用同一套`AgentData`承载。长时间节点可以异步运行，完成、失败或暂停时，执行层先写入节点状态和产物，再通过事件唤醒任务图调度；事件只推进确定性的任务图状态，不直接触发模型调用。只有某个结果要求编排智能体重新理解目标或调整结构时，才把这项事实写入主执行的待处理事件，等下一次模型调用边界由上下文构建器消费。并行执行还要服从共享资源约束：多个节点会修改同一文件、仓库或业务对象时，应通过显式依赖、隔离工作区或资源锁确定写入顺序。

### 运行中如何调整任务图

动态任务图允许根据新事实调整结构，但不需要在每个节点结束以后都重新调用编排智能体。只有现有结构已经无法继续表达下一步时才重新规划，例如某项能力执行后发现缺少新的前置工作、原能力不可用、用户改变目标，或者失败使现有路径失效。编排智能体重新介入时，只读取压缩后的语义图、已完成节点的结果摘要和触发调整的新事实，完整运行记录、重试细节和内部消息仍留在运行时。需要新增能力时仍然先调用资源搜索Tool，再用新的搜索结果增加节点、替换能力或改变尚未执行部分的依赖关系；已经运行中的节点不能仅靠修改任务图字段直接替换，必须先由运行时取消或等待其结束。修改后的任务图提案重新经过能力解析、权限检查和无环校验，新的可执行图成功持久化以后才替换当前版本。

任务图版本可以用一个单调递增的`revision`避免旧规划覆盖新状态，但这属于运行时并发控制，不需要出现在模型生成的任务图提案里。多进程调度还会涉及节点认领、租约、迟到结果和进程恢复，这些问题同样属于持久执行实现；恢复时直接从已经持久化的任务图和节点状态继续，不让编排智能体重新阅读全部历史来猜任务做到哪里。

## 3.7 一次完整的动态任务图执行

把这些机制放进一次完整任务里，运行边界会更清楚。假设用户提出“给订单系统增加批量退款能力，前后端一起修改并补齐测试”。运行时先创建这次执行，上下文构建器为编排智能体准备需求和当前可见资源。编排智能体第一次模型调用发现还需要代码分析、代码修改和测试能力，于是调用能力搜索Tool；搜索结果作为执行反馈进入下一次模型调用，编排智能体再生成只包含节点、能力引用和依赖关系的任务图提案。运行时随后解析能力、绑定资源、检查权限和依赖、生成正式节点标识并持久化任务图，调度器从没有未完成前置依赖的节点开始推进。

### 计划生成与落图

```mermaid
flowchart LR
    U["User Request"] --> R["Runtime<br>Create Execution"]
    R --> C["Context Builder"]
    C --> O["Orchestrator Agent"]
    O -->|"search_capabilities"| S["Capability Search"]
    S -->|"candidate descriptors"| O
    O --> P["GraphProposal<br>nodes + edges"]
    P --> M["Runtime Materialization<br>resolve · validate · persist"]
```

### 请求与能力发现

```mermaid
sequenceDiagram
    participant U as User
    participant R as Runtime
    participant C as Context Builder
    participant O as Orchestrator
    participant S as Capability Search

    U->>R: Submit request
    R->>C: Build orchestration context
    C->>O: Turn 1
    O->>R: Tool Call: search_capabilities
    R->>S: Search visible capabilities
    S-->>R: Candidate descriptors
    R->>C: Add Tool Result
    C->>O: Turn 2
    O-->>R: GraphProposal
```

### 图落地与等待

```mermaid
sequenceDiagram
    participant U as User
    participant R as Runtime
    participant G as Graph Store / Scheduler
    participant W as Design Worker

    R->>G: Materialize, validate, persist
    G->>G: Run ready nodes in parallel
    G->>W: Start design node with upstream artifacts
    W-->>R: Input required
    R->>G: Persist node and graph state
    R-->>U: Ask for API compatibility rule
    Note over U,R: Execution may wait without keeping the original request alive
```

### 恢复与产物

```mermaid
sequenceDiagram
    participant U as User
    participant R as Runtime
    participant C as Context Builder
    participant G as Graph Store / Scheduler
    participant W as Design Worker

    U->>R: v1 must remain compatible
    R->>G: Record input and resume execution
    R->>C: Build resumed worker context
    C->>W: New Turn
    W-->>R: Design artifact + new constraint fact
    R->>G: Persist result
```

### 重规划与收尾

```mermaid
sequenceDiagram
    participant R as Runtime
    participant C as Context Builder
    participant O as Orchestrator
    participant S as Capability Search
    participant G as Graph Store / Scheduler
    participant U as User

    R->>C: Build replan context
    C->>O: New Turn
    O->>R: Tool Call: search compatibility capability
    R->>S: Search capability
    S-->>R: Candidate descriptors
    R->>C: Add Tool Result
    C->>O: Next Turn
    O-->>R: Updated GraphProposal
    R->>G: Validate new revision, keep completed nodes
    G->>G: Continue remaining nodes
    G-->>R: All nodes completed
    R->>C: Build final context
    C->>O: Final Turn
    O-->>R: Final summary
    R-->>U: Return result
```

### 暂停与恢复

```mermaid
flowchart LR
    D{"Next State"} -->|"input required"| I["Persist State<br>Wait for User"]
    I --> U2["User Supplemental Input"]
    U2 --> RR["Resume Same Execution"]
    RR --> C2["Context Builder"]
    C2 --> RA["Resumed Agent Turn"]
    RA --> E["Node Result / Event"]
```

### 重规划与完成

```mermaid
flowchart TD
    D{"Next State"} -->|"replan"| C3["Context Builder"]
    C3 --> O2["Orchestrator Agent"]
    O2 --> P2["Updated GraphProposal"]
    P2 --> M["Runtime Materialization"]
    D -->|"complete"| F["Final Context"]
    F --> O3["Final Turn"]
    O3 --> Z["Final Response"]
```

任务图开始执行后，前端分析和后端分析可以并行，结果持久化后再进入方案设计节点。假设方案设计Worker读完代码后发现一个无法从现有资料确定的约束：新接口是否允许改变已有v1字段的语义。这个问题不能靠模型猜测，Worker应把缺少的信息交给执行层，运行时保存当前节点、已有产物和整张任务图的状态，并让这次执行进入等待输入状态。此时等待可以持续几分钟或几小时，也可以跨越进程重启；用户随后补充“v1必须保持兼容，只允许新增字段，已有字段含义不能改变”，这条新信息仍然进入原来的执行，而不是重新创建一张图。

恢复也不会延长暂停前的那个Turn。用户补充发生以后，运行时记录新的输入事实，让等待中的执行重新获得运行资格；上下文构建器读取已经持久化的节点结果、当前任务资源和新增约束，为需要继续判断的智能体构造新的模型请求，因此恢复后发生的是新的Turn。方案设计Worker可以据此完成原节点；如果这个新约束还改变了任务结构，例如需要增加一项API兼容性检查，运行时把这项事实写入主执行的待处理事件，在下一次模型调用边界重新唤起编排智能体。编排智能体可以再次搜索兼容性测试能力，并在后续Turn里提交修改后的节点和依赖关系。运行时重新校验新版本，只补充尚未执行的部分，已经完成的前端分析、后端分析和其他有效产物继续复用。

这条时序里同时存在三种循环。编排智能体的Agent Loop只在需要理解目标、搜索能力、生成或修改任务结构时运行；调度器循环负责判断哪些节点已经满足依赖、提交执行、接收节点状态并推进下游；某个节点如果由Worker智能体执行，它还有自己的Agent Loop，只围绕这个局部任务持续判断。三个循环可以共享同一次顶层执行，但不能合成一套状态：编排消息属于编排智能体，Worker消息属于Worker执行，任务图保存节点和依赖，运行时再用事件和持久状态把它们连接起来。

当所有叶子节点完成后，调度器已经能够确定任务图没有未完成工作。如果最终结果还需要语义汇总，上下文构建器把任务图状态、关键产物和必要的执行事实组织成最后一次模型请求，由编排智能体完成最终Turn并生成面向用户的结果。这样一次任务即使经历并行执行、长时间等待、用户补充输入、重新规划或进程恢复，也不需要让模型重新阅读全部历史来猜测执行进度；模型只处理需要语义判断的部分，已经发生的执行事实始终由运行时和任务图状态保存。

**参考来源**

- [Anthropic：Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [Anthropic：Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)
- [LangGraph：Graph API overview](https://docs.langchain.com/oss/python/langgraph/graph-api)
- [LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- [LangGraph Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [LangGraph Durable execution](https://docs.langchain.com/oss/python/langgraph/durable-execution)
- [A2A Protocol：Life of a Task](https://a2a-protocol.org/latest/topics/life-of-a-task/)
- [RyzeAngler/Pleiad：Architecture Overview](https://github.com/RyzeAngler/Pleiad/blob/main/docs/architecture-overview.md)
- [RyzeAngler/Pleiad：Capability Search](https://github.com/RyzeAngler/Pleiad/blob/main/src/pleiad/capabilities/search.py)
- [RyzeAngler/Pleiad：Node Runner](https://github.com/RyzeAngler/Pleiad/blob/main/src/pleiad/runtime/node_runner.py)
