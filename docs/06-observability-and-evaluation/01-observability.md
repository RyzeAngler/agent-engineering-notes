# 第一章 观测：还原 Agent 到底发生了什么

## 1.1 为什么普通日志不足以理解 Agent

传统服务的执行路径通常由代码提前确定。一次请求进入系统后，会按照相对稳定的控制流依次调用数据库、缓存或下游服务；发生错误时，错误码、异常栈和关键日志往往已经足以帮助开发者定位问题。

Agent 不一样。它的执行路径会被模型在运行时不断改变。同一个任务在不同模型、不同上下文甚至不同运行中，都可能选择不同的工具、调用顺序和结束时机。最终结果相同的两次执行，也可能分别经历了“直接找到正确路径”和“反复搜索、错误调用、重试后偶然成功”。

因此，Agent 观测不能只回答“最后成功还是失败”，还需要还原执行过程中发生了什么：模型进行了哪些调用，工具为什么被触发，检索返回了什么，上下文是否被压缩，控制权是否发生转移，每一步消耗了多少时间和 Token，最终又因为什么结束。

日志仍然负责记录局部事实，指标负责反映整体趋势，而 Trace 的作用是把一次执行中的事实重新组织成可理解的过程。OpenTelemetry、OpenAI Agents SDK 和 Langfuse 的实现方式虽然不同，但都建立在同一个基础上：将一次完整执行拆成若干可以关联的记录，再恢复它们的执行范围、顺序和因果关系。[1](#ref-1) [2](#ref-2) [3](#ref-3)

## 1.2 先建立最小观测数据模型

与其先列几十个字段，我更倾向先把 Agent 观测收敛成四个稳定概念：**Trace、Span、Event 和 Link**。Trace 表示一次可以独立理解的执行；Span 表示其中一个有开始和结束的操作；Event 表示某个时刻发生的控制事实；Link 则补充父子层级无法表达的因果或跨执行关联。

| 对象 | 回答的问题 | 典型例子 |
| --- | --- | --- |
| Trace | 这是哪一次完整执行 | 处理一轮用户请求、执行一个后台任务 |
| Span | 这次执行里具体做了什么 | Agent、Loop、模型、工具、检索、压缩 |
| Event | 哪个时刻发生了路径变化 | 路由、Handoff、审批、状态转换、终止 |
| Link | 两个记录为什么相关 | 模型输出触发工具、Handoff 触发子 Agent、恢复关联旧执行 |

下面是一份足够支撑本章讨论的最小 Python 数据模型。它不是要求所有平台照搬的 Schema，而是把后面会反复出现的边界先固定下来：

```python
from dataclasses import dataclass, field
from datetime import datetime
from typing import Any, Literal

Status = Literal["running", "success", "error", "cancelled", "timeout"]
SpanKind = Literal[
    "agent",
    "loop",
    "node",
    "model",
    "tool",
    "retrieval",
    "compaction",
    "evaluator",
    "guardrail",
]
EventKind = Literal[
    "route",
    "handoff",
    "approval",
    "pause",
    "resume",
    "state_transition",
    "termination",
]
LinkKind = Literal["caused_by", "handoff", "resume", "external_call"]


@dataclass
class Trace:
    trace_id: str
    name: str
    started_at: datetime
    ended_at: datetime | None = None
    status: Status = "running"
    input: Any = None
    output: Any = None
    session_id: str | None = None
    execution_id: str | None = None
    version: str | None = None
    attributes: dict[str, Any] = field(default_factory=dict)


@dataclass
class Span:
    span_id: str
    trace_id: str
    parent_span_id: str | None
    kind: SpanKind
    name: str
    started_at: datetime
    ended_at: datetime | None = None
    status: Status = "running"
    input: Any = None
    output: Any = None
    error_type: str | None = None
    error_message: str | None = None
    version: str | None = None
    attributes: dict[str, Any] = field(default_factory=dict)


@dataclass
class Event:
    event_id: str
    trace_id: str
    span_id: str | None
    kind: EventKind
    timestamp: datetime
    attributes: dict[str, Any] = field(default_factory=dict)


@dataclass
class Link:
    source_span_id: str
    target_span_id: str
    kind: LinkKind
    correlation_id: str | None = None
```

这里最重要的不是类名，而是职责。`parent_span_id` 只表达执行层级；`Link` 表达“由谁触发谁”这类因果关系；`session_id` 和 `execution_id` 则负责把多个独立 Trace 组织成一次持续会话或长期任务。错误也不需要成为独立记录类型，它是 Trace 或 Span 的执行结果。

这里的 Trace 还是一个**逻辑执行容器**。落到 OpenTelemetry 时，底层完全可以用 `trace_id + root span` 承载，不要求观测后端一定存在一个独立的 Trace 数据类。这样数据模型表达的是 Agent 语义，而不是绑定某个 SDK 的对象结构。[1](#ref-1) [3](#ref-3)

## 1.3 在统一 Span 上增加 Agent 语义

真正需要区分的不是几十种顶层记录结构，而是同一个 Span 在 Agent 运行时承担了什么语义。所有 Span 共享名称、时间、状态、输入输出和错误等字段，再根据 `kind` 增加自己的专有事实。

| Span kind | 表示什么 | 额外需要记录的关键事实 |
| --- | --- | --- |
| `agent` | 一个 Agent 接收任务并返回结果 | Agent 名称与版本、任务、终止原因、预算 |
| `loop` / `node` | 一轮决策循环或工作流节点 | 轮次、节点类型、路由结果、重试、检查点 |
| `model` | 一次模型请求与生成 | 供应商、模型、参数、Prompt 版本、Token、成本、结束原因、首个输出时间 |
| `tool` | 一次工具执行 | 工具名称与版本、调用参数、`tool_call_id`、重试、超时、结果 |
| `retrieval` | 一次检索或知识读取 | 检索器、数据源、查询、过滤条件、文档标识、排名与分数 |
| `compaction` | 一次上下文裁剪、摘要或重组 | 触发原因、策略版本、压缩范围、压缩前后 Token、结果引用 |
| `evaluator` / `guardrail` | 一次质量判断或安全检查 | 规则或评估器版本、评价对象、分数/标签、动作与原因 |

路由、Handoff、审批、暂停、恢复、状态转换和终止更适合作为 Event，因为它们描述的是**某个时刻发生了什么变化**，而不是一个持续执行的能力。只有当某件事本身存在可观测的持续过程，例如真正执行一个子 Agent，才为这个过程创建新的 Span。

`attributes` 也不应该成为一个无限扩张的垃圾桶。工程实现里可以进一步把不同 `kind` 的专有字段做成 Pydantic discriminated union 或独立 payload；公共字段只保留所有 Span 都真的共有的事实。记录名称则保持稳定，例如 `retrieve_knowledge_base`、`generate_final_answer`，动态用户 ID、请求 ID 和轮次放到对应字段中，避免同一种操作被拆成大量不可聚合的名称。[4](#ref-4)

## 1.4 四种关系把记录组织成一条 Trace

数据模型定义清楚以后，真正决定一条 Trace 能不能被还原的，是记录之间的关系。这里不需要再发明更多对象，四种关系已经覆盖绝大多数 Agent 执行。

**包含关系**回答“这个操作发生在哪个执行范围内”。它由 `parent_span_id` 表达。例如模型调用和工具调用都属于第 1 轮 Loop，检索属于“准备上下文”节点，子 Agent 执行属于当前主 Agent 的任务范围。

**因果关系**回答“是什么触发了后续操作”。这一层不能用父子关系代替。模型生成 Tool Call 后，模型 Span 通常已经结束，工具才开始执行，因此模型和工具更合理的结构是同一个 Loop 下的兄弟 Span，再通过 `tool_call_id` 或 Link 关联：

```plain text
Loop span
├── Model span   output.tool_call_id = call-001
└── Tool span    tool_call_id        = call-001

Model span --caused_by/call-001--> Tool span
```

同样，Handoff 可以先形成一个 Event，再通过 Link 将来源 Agent 与目标 Agent 的 Span 关联；外部请求、异步任务和恢复执行也可以使用各自的 correlation id 建立因果关系。

**顺序关系**回答“先发生了什么、后发生了什么”。它主要由 `started_at`、`ended_at` 和 Loop 轮次恢复，不应该依赖记录到达观测平台的先后顺序，因为异步上报、批量发送和网络重试都会改变写入顺序。

**会话与业务执行关系**回答“哪些独立 Trace 属于同一段持续交互或同一个长期任务”。一轮对话、一次人工审批后的恢复、一个异步子任务都可以各自形成 Trace，再通过 `session_id` 或 `execution_id` 聚合。这样每条 Trace 保持清晰，同时又能查看完整的长期过程。[4](#ref-4) [5](#ref-5)

这四种关系可以概括成一句话：**parent 负责层级，link/correlation 负责因果，时间负责顺序，session/execution 负责跨 Trace 聚合。** 只要这四层不混用，后端存储方式可以自由选择。

## 1.5 用一棵执行树还原真实 Agent Run

有了前面的模型以后，再看一次真实执行就会简单很多。假设主 Agent 先准备上下文，在第 1 轮模型调用后触发工具，再进入第 2 轮生成最终回答。图里只表达两种关系：**实线是 parent/child，虚线是因果关联。**

```mermaid
flowchart TB
    T["Trace<br>process_user_request"] --> A["Span · agent<br>main_agent"]

    A --> N1["Span · node<br>prepare_context"]
    N1 --> R1["Span · retrieval<br>knowledge_base"]

    A --> L1["Span · loop<br>iteration = 1"]
    L1 --> M1["Span · model<br>decide_next_action"]
    L1 --> TOOL1["Span · tool<br>query_business_system"]
    M1 -. "tool_call_id = call-001" .-> TOOL1

    A --> L2["Span · loop<br>iteration = 2"]
    L2 --> M2["Span · model<br>generate_final_answer"]
```

这棵树已经能回答大部分排查问题：工具调用发生在第几轮、它由哪个模型输出触发、检索发生在哪个节点、最终回答属于哪一轮。路由、Handoff、状态转换等瞬时事实不需要继续塞进树里，可以作为 Event 挂在对应 Span 上；上下文压缩如果真实发生，则增加一个 `compaction` Span，内部如果调用模型，再挂一个 `model` 子 Span。

这一点很重要：**观测树不应该把所有 Agent 概念都画成节点。** 只有存在持续时间、输入输出和执行结果的过程才适合成为 Span；纯粹的控制事实用 Event；跨层级或跨 Trace 的触发关系用 Link。图因此才能保持可读，而不是变成执行引擎中所有对象的总览图。

## 1.6 让执行引擎自动产生观测事件

观测代码不应该散落在 Agent 的业务逻辑中。如果每次模型调用、工具执行和检索都要求开发者显式创建和结束 Span，真正的执行逻辑很快就会被大量埋点代码淹没。更合理的工程目标是：**标准执行边界由执行引擎统一观测，Agent 开发者正常调用模型和工具即可。**

执行引擎本来就掌握 Agent 开始与结束、模型请求、工具执行、检索、Handoff、重试和异常这些生命周期，因此可以在这些边界产生统一事件。例如一次工具执行只需要保留正常的业务代码：

```python
async def execute_tool(call: ToolCall):
    tool = registry.get(call.name)
    return await tool.invoke(call.arguments)
```

执行引擎在调用这个入口时产生 `ToolStarted`、`ToolFinished` 或 `ToolFailed`；模型、Agent 和检索使用同样的方式。观测模块不参与业务决策，只订阅这些生命周期事件，并负责把它们转换成前面定义的 Trace、Span、Event 和 Link：

```python
class TracingProcessor:
    def on_event(self, event):
        if isinstance(event, ModelStarted):
            self.start_span(
                operation_id=event.operation_id,
                kind="model",
                name=event.model,
            )
        elif isinstance(event, ModelFinished):
            self.finish_span(event.operation_id, output=event.output)
        elif isinstance(event, ToolStarted):
            self.start_span(
                operation_id=event.operation_id,
                kind="tool",
                name=event.tool_name,
                correlation_id=event.tool_call_id,
            )
        elif isinstance(event, ToolFinished):
            self.finish_span(event.operation_id, output=event.output)
```

这样业务代码与观测实现形成了清晰边界：执行引擎负责产生真实生命周期事件，`TracingProcessor` 负责建立观测记录，Exporter 再决定把记录发送到 OpenTelemetry、Langfuse 或其他后端。Metrics、Audit、Eval 也可以订阅同一批事件，不需要为了每一种基础设施能力再次修改 Agent 代码。

```mermaid
flowchart LR
    A["Agent 业务代码"] --> B["执行引擎"]
    B --> C["生命周期事件"]
    C --> D["Tracing Processor"]
    C --> E["Metrics / Audit / Eval"]
    D --> F["Trace / Span / Event / Link"]
    F --> G["OTel / Langfuse / 其他后端"]
```

**父子关系仍然需要被自动维护。** `TracingProcessor` 可以在内部使用 Python 的 `ContextVar` 保存当前 Span。开始新的 Agent、Loop、模型或工具操作时，读取当前 Span 作为 `parent_span_id`，再把新 Span 设置为当前 Span；结束后恢复之前的值。`ContextVar` 只承担创建记录时寻找父级的职责，最终的层级仍然显式写入 `parent_span_id`，因此数据落库后不依赖 Python 调用栈。

这里还需要区分父子关系和因果关系。模型在某一轮生成 Tool Call 后，模型 Span 通常已经结束，工具才开始执行，所以二者应该继续保持为同一个 Loop 下的兄弟 Span；`tool_call_id` 或 Link 负责表达“这次工具执行由哪个模型输出触发”。生命周期事件本身可以携带稳定的 `operation_id`，用于把 `Started / Finished / Failed` 配对，避免异步和并发执行时依赖事件到达顺序。

因此，标准能力不需要装饰器。装饰器和 `with` 更适合作为补充入口：当业务代码存在一个执行引擎无法识别、但确实需要单独观测的自定义步骤时，可以使用 `@observe` 或显式 Span。最终理想状态不是“让埋点写起来更短”，而是**让大多数 Agent 代码根本不需要主动写埋点。**

## 1.7 生产环境应该收集到什么程度

生产环境并不等于把所有可见数据全部发送到观测平台。合理的做法是按数据风险和排查价值分级。

| 级别 | 数据 | 策略 |
| --- | --- | --- |
| 默认全量 | 类型、名称、层级、时间、状态、错误类型、版本、模型、Token、成本、轮次、调用标识 | 所有生产执行记录 |
| 脱敏和截断 | 任务输入、模型消息、工具参数与结果、检索查询、压缩结果、错误信息 | 经过统一采集策略后记录 |
| 采样或受限 | 完整 Prompt、完整对话、完整检索文档、完整工具输出、完整状态、异常栈、用户信息 | 仅在授权的问题排查或高价值样本中记录 |
| 不直接写入 | 模型调用总数、工具调用总数、平均耗时、成功率、P95 延迟等聚合指标 | 从原始记录查询和计算 |

采集策略至少需要支持敏感字段掩码、内容截断、采样率、保留期限和按环境开关。尤其是模型输入输出、工具参数、检索内容和用户上下文，不应该因为“以后可能有用”就默认完整保存。OpenAI Agents SDK 和 Langfuse 都提供了关闭或处理敏感追踪数据的机制。[6](#ref-6)

观测还需要遵循一个重要原则：**优先记录真实发生的事实，而不是提前填充理想化字段。** 供应商没有返回 Token 就留空，系统没有计算压缩前后数量就不记录；错误次数、平均延迟和成功率则由后续查询聚合得到。这样数据模型可以随着真实能力扩展，而不会被大量始终为空或含义不确定的字段拖累。

## 1.8 用通用 Trace 结构记录 Agent 行为

OpenTelemetry 已经提供了 Trace、Span、时间、状态和上下文传播这些通用追踪能力，因此没有必要为 Agent 重新发明一套底层追踪结构。真正需要补充的是：**每个 Span 在 Agent 执行中到底代表什么行为。** 例如它可能是一次模型调用、一次工具执行、一次检索，也可能是一轮 Agent Loop。Langfuse 等 Agent 观测平台本质上也在通用追踪结构之上进一步区分这些行为类型，从而方便展示、筛选和分析。[3](#ref-3) [7](#ref-7) [8](#ref-8) 本书把 Agent、Loop、模型、工具、检索和压缩映射为不同 Span 类型，是一种便于分析的工程约定，不是 OpenTelemetry 强制规定的完整语义模型；相关GenAI语义约定仍应随版本更新重新核对。

因此，前面定义的 `model`、`tool`、`retrieval`、`agent` 等类型，主要用于说明一个 Span 记录的具体行为，而不意味着底层必须为每一种行为设计完全不同的数据结构。落到不同平台时，“模型调用”可以映射为 generation，“工具调用”可以映射为 tool，“检索”可以映射为 retriever；Agent Loop、上下文压缩和普通执行节点则可以继续使用通用 Span，再通过稳定的类型和名称区分。

执行树的层级仍然由 Trace 标识和父 Span 标识恢复；模型触发工具这样的因果关系由工具调用标识或 Link 关联；多轮会话则由会话标识聚合。平台字段可以不同，但要表达的关系没有变化。

最终，一套合理的 Agent 观测数据应该能够回答四个问题：**发生了什么、发生在哪里、由什么触发、结果和代价是什么。** 只要每种记录都围绕这四个问题保存事实，就不需要为所有未来场景预先设计一套庞大且难以维护的数据结构。

## 参考资料

1. <a id="ref-1"></a>[OpenTelemetry：Signals](https://opentelemetry.io/docs/concepts/signals/)
2. <a id="ref-2"></a>[OpenAI Agents SDK：Tracing](https://openai.github.io/openai-agents-python/tracing/)
3. <a id="ref-3"></a>[Langfuse：Observation Types](https://langfuse.com/docs/observability/features/observation-types)
4. <a id="ref-4"></a>[Langfuse：Observability Best Practices](https://langfuse.com/docs/observability/best-practices)
5. <a id="ref-5"></a>[Langfuse：Sessions](https://langfuse.com/docs/observability/features/sessions)
6. <a id="ref-6"></a>[OpenAI Agents SDK：Sensitive Data](https://openai.github.io/openai-agents-python/tracing/#sensitive-data)
7. <a id="ref-7"></a>[OpenTelemetry：Semantic Conventions](https://opentelemetry.io/docs/specs/semconv/)
8. <a id="ref-8"></a>[Langfuse：Python SDK / Observability SDK](https://langfuse.com/docs/observability/sdk/overview)

---
