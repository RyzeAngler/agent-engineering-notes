# 第二章 多智能体：Orchestrator–Worker 与 Handoff 协作范式

## 2.1 从单体智能体到多智能体：为什么要拆分

多智能体 的价值不在于把一个大 Prompt 拆成几个角色名称，而在于建立新的执行边界。增加一个 Agent 会同时增加一次独立的模型上下文、Tool 集合、生命周期和失败面，因此默认选择应该仍然是单体；只有拆分后能够获得明确收益时，多智能体 才值得存在。

实际判断可以从五个维度开始：**Context、Tool、Instruction、Output、Lifecycle**。如果某个职责需要明显不同的上下文，需要独立 Tool 或权限，需要一套不同的决策规则，会产生能够独立消费的结果，或者拥有自己的执行周期，那么把它做成独立 Agent 有合理依据。相反，如果两个“Agent”使用相同 Context、相同 Tool、相同模型和相同输出，只是 Prompt 里分别写“你是研究专家”和“你是分析专家”，这种拆分通常只是角色化提示词，不是有效的系统边界。这个判断也能解释为什么某些能力更适合留在一个 Agent 内部。在编码场景中，代码实现、测试和文档生成可以只是同一智能体内部的不同能力或步骤，并不一定都要升级为平级 Agent。只有当其中某项职责需要独立上下文、独立执行环境、独立结果所有权，或者希望真正并行时，拆成独立 Agent 才具有额外价值。

业界当前常见的多智能体结构可以从控制权角度归纳成两类。第一类是 Orchestrator–Worker：主智能体（Orchestrator）持有整体目标，把局部任务交给 Worker，并在结果返回后继续负责全局决策。第二类是 Handoff：当前 Agent 把后续控制权交给另一个 Agent，由新的 Active Agent 继续处理。

这两种结构都可以由 LLM 决定何时发生，但控制权流向完全不同。OpenAI Agents SDK 当前也把 manager-style agents-as-tools 与 handoffs 作为两个主要多智能体协作模式。[1](#ref-1)

## 2.2 Orchestrator–Worker：中心化任务协调

Anthropic 将 Orchestrator–Workers 描述为一种由主智能体（Orchestrator）根据当前任务动态拆解子任务、委派给 Worker，并在结果返回后统一综合的模式。它与提前固定并行分支的区别在于，具体需要哪些子任务可以由 Orchestrator 根据当前输入决定。[2](#ref-2) Anthropic 自己的 Research 系统也采用这种结构：Lead Agent 制定研究策略，创建多个 Subagent 并行探索不同问题，最后由 Lead Agent 汇总。[3](#ref-3)

```mermaid
flowchart TD
    U["用户目标"] --> O["Orchestrator"]
    O --> W1["Worker A"]
    O --> W2["Worker B"]
    O --> W3["Worker C"]
    W1 --> O
    W2 --> O
    W3 --> O
    O --> R["最终结果 / 下一轮决策"]
```

**Orchestrator–Worker** 是当前多智能体系统中最典型的中心化协作模式之一。这里的关键并不只是“一个 Agent 调用另一个 Agent”，而是系统中始终存在一个负责整体任务的 **Orchestrator**：它根据当前目标动态判断需要拆出哪些子任务，把这些子任务委派给一个或多个 **Worker**，接收 Worker 的执行结果，再决定下一步，并最终负责整合整个任务的输出。Anthropic 将这一模式概括为中心 LLM 动态拆分任务、委派 Worker，并综合它们的结果；OpenAI Agents SDK 中的 manager / agents-as-tools 虽然 API 形态不同，但在控制关系上属于同一种结构——专业 Agent 被作为能力调用，而 manager 仍然持有用户会话与最终结果的控制权。

因此，**Worker 不是接管任务的下一个 Agent，而是受 Orchestrator 委派完成有边界子任务的执行者**。Worker 可以拥有独立的 指令、Tools 和 Context，子任务也可以在运行时动态产生、串行或并行执行；但 Worker 完成以后，结果会回到 Orchestrator，由 Orchestrator 判断是否继续拆分、重新委派、补充验证或形成最终答案。判断一个系统是不是 Orchestrator–Worker，最可靠的问题不是“有没有多个 Agent”，而是：**谁负责拆分任务，Worker 的结果回到谁，谁决定下一步，以及谁拥有最终输出。**

这个范式最重要的特征是：**Orchestrator 始终保留整个任务的控制权。** Worker 可以内部运行自己的 ReAct Loop，也可以调用 Tool，但它接收到的是一个局部目标；完成以后返回结果，是否继续、是否启动新的 Worker、以及最终怎样回应用户，都仍然由 Orchestrator 决定。

OpenAI Agents SDK 的 `Agent.as_tool()` 是这一控制关系的一种直接实现：主智能体可以把专业 Agent 暴露成 Tool；专业 Agent 内部会启动自己的一次执行，但从主智能体看，它仍然只是一次可以获得结果的子任务调用。[4](#ref-4) 这和 Handoff 的根本差异不是 API 名称，而是子 Agent 完成以后控制权是否自然回到主智能体。

旅行规划场景可以用来理解这种关系。主智能体需要最终给用户形成完整旅行方案，但它可以把“比较东京到京都的交通方式”交给交通 Worker，把“筛选符合预算的住宿区域”交给住宿 Worker。两个 Worker 分别完成局部任务后返回结构化结果，主智能体再综合用户偏好和全部结果做最终规划。用户面对的仍然是主智能体。

这里真正新增的工程对象不是另一个 Agent 执行循环，而是**父执行与子执行之间的关系**。Worker 仍然使用第一章定义的 `AgentExecutionState` 独立运行；Orchestrator 额外记录“为什么调用这个 Worker、它对应哪次子执行、当前处于什么状态，以及结果应该回到哪里”。OpenAI Agents SDK 的 agents-as-tools 也是这个控制关系：主智能体保留会话控制权，专业 Agent 在一次嵌套执行中完成局部任务，再把结果返回主智能体。[4](#ref-4)

```mermaid
flowchart TD
    O["Orchestrator 执行"] --> I["创建 Worker Invocation"]
    I --> W["创建子 AgentExecutionState"]
    W --> R["Worker 运行自己的 ReAct Loop"]
    R -->|"COMPLETED"| S["Worker Result"]
    R -->|"PAUSED"| P["记录暂停的子执行"]
    R -->|"ABORTED"| F["记录 Worker Failure"]
    S --> O
    P --> O
    F --> O
```

这个图里有一个关键边界：**Worker 的一次执行结束或暂停，不会自动改变 Orchestrator 的控制权。** Orchestrator 是否等待、重试、换 Worker、继续其他分支，或者让整个任务失败，是上层协调逻辑自己的决定。

## 2.3 Orchestrator–Worker 的任务拆分与上下文传递

Orchestrator–Worker 真正困难的地方不是“调用另一个 Agent”，而是把一个足够明确的子任务交给 Worker。Anthropic 在实际 Research 系统中发现，如果 Lead Agent 只给 Subagent 一句非常模糊的任务描述，不同 Subagent 很容易重复搜索、遗漏重点或理解成不同时间范围。实际有效的委派需要给出目标、边界、期望输出以及必要来源。[3](#ref-3)

因此，Orchestrator 交给 Worker 的应该是一个明确的任务请求，而不是默认复制主 Agent 的全部 Conversation。这个请求还需要和 Worker 的执行结果形成稳定契约，否则 Orchestrator 只能得到一段难以判断是否完成的自由文本。一个最小对象可以是：

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import Any


@dataclass
class TaskRequest:
    task_id: str
    goal: str
    constraints: list[str] = field(default_factory=list)
    context_refs: list[str] = field(default_factory=list)
    expected_output: str = ""


class WorkerStatus(str, Enum):
    RUNNING = "running"
    PAUSED = "paused"
    SUCCEEDED = "succeeded"
    FAILED = "failed"


@dataclass
class WorkerResult:
    task_id: str
    status: WorkerStatus
    content: Any | None = None
    output_refs: list[str] = field(default_factory=list)
    error: ExecutionErrorInfo | None = None


@dataclass
class WorkerInvocation:
    invocation_id: str
    agent_id: str
    request: TaskRequest
    execution_id: str
    status: WorkerStatus = WorkerStatus.RUNNING
    result: WorkerResult | None = None


@dataclass
class OrchestrationState:
    parent_execution_id: str
    worker_invocations: dict[str, WorkerInvocation] = field(default_factory=dict)
```

`TaskRequest` 定义 Worker 应该完成什么，`WorkerInvocation` 记录这次委派对应哪一个 Agent 和哪一次子执行，`WorkerResult` 则把子执行最终归一成上层可以处理的结果。`OrchestrationState.parent_execution_id` 指向 Orchestrator 自己的 `AgentExecutionState`，而每个 `WorkerInvocation.execution_id` 指向对应 Worker 的 `AgentExecutionState`。因此协调状态只保存父子关系，不重复保存模型消息、审批和 Tool 状态。

Worker 进入 `PAUSED` 时，上层保存的也不是一句“Worker 等待审批”，而是一个可以继续恢复的真实子执行标识。如果父级协调状态和子执行状态落在同一个事务数据库里，可以一次事务提交；如果做不到原子提交，宁可先保存子执行再让父级引用它。这样最坏只会产生可以清理的孤儿子执行，而不会出现父级指向一个根本不存在的 `execution_id`。

一个最小的 Worker 调用可以这样实现：

```python
def worker_result_from_state(
    request: TaskRequest,
    worker_state: AgentExecutionState,
) -> WorkerResult:
    if worker_state.status is ExecutionStatus.COMPLETED:
        return WorkerResult(
            task_id=request.task_id,
            status=WorkerStatus.SUCCEEDED,
            content=worker_state.final_output,
        )

    if worker_state.status is ExecutionStatus.PAUSED:
        return WorkerResult(
            task_id=request.task_id,
            status=WorkerStatus.PAUSED,
        )

    return WorkerResult(
        task_id=request.task_id,
        status=WorkerStatus.FAILED,
        error=worker_state.error,
    )


def invoke_worker(
    orchestration: OrchestrationState,
    agent_id: str,
    request: TaskRequest,
) -> WorkerResult:
    worker_state = AgentExecutionState(
        execution_id=create_execution_id(),
        messages=build_worker_messages(request),
        agent_id=agent_id,
    )

    invocation = WorkerInvocation(
        invocation_id=create_invocation_id(),
        agent_id=agent_id,
        request=request,
        execution_id=worker_state.execution_id,
    )
    # 先保存子执行，再让父级引用它，避免父状态指向不存在的执行。
    state_store.save(worker_state)
    orchestration.worker_invocations[invocation.invocation_id] = invocation
    orchestration_store.save(orchestration)

    worker_state = run_agent(worker_state)
    result = worker_result_from_state(request, worker_state)

    invocation.status = result.status
    invocation.result = result
    orchestration_store.save(orchestration)
    return result
```

Worker 如果进入 `PAUSED`，父级保存的 `WorkerInvocation.execution_id` 就是恢复入口。恢复以后仍然要把新的子执行状态重新归一成 `WorkerResult`，再更新父级协调状态：

```python
def resume_worker(
    orchestration: OrchestrationState,
    invocation_id: str,
    decisions: list[ApprovalDecision],
) -> WorkerResult:
    invocation = orchestration.worker_invocations[invocation_id]

    if invocation.status is not WorkerStatus.PAUSED:
        raise ValueError("只有暂停的 Worker 才能恢复")

    worker_state = resume_agent(
        invocation.execution_id,
        decisions,
    )
    result = worker_result_from_state(
        invocation.request,
        worker_state,
    )

    invocation.status = result.status
    invocation.result = result
    orchestration_store.save(orchestration)
    return result
```

这样暂停和恢复仍然发生在第一章定义的 `AgentExecutionState` 内，第二章只负责维护父子关系，不复制审批数据和 Tool 状态。这段代码也刻意没有在 Worker 失败后直接抛出整个 Orchestrator 的异常。原因和第一章处理 Tool Failure 一样：**局部失败首先应该成为上层决策输入，而不是自动升级成整个系统失败。** Worker 失败以后，Orchestrator 仍然可以换 Agent、调整任务、忽略非关键分支，或者确认整体目标已经无法完成后再结束顶层执行。

这里的 `context_refs` 表示当前子任务真正依赖的上下文引用，而不是把主智能体所有消息直接拷贝给 Worker。Orchestrator 可以只传递仓库、文件、计划或产物引用，再由 Worker 在自己的上下文范围内按需读取。这样既保留信息来源，也避免把不相关的内部执行历史复制到每个子 Agent。

例如交通 Worker 需要知道出发地、目的地、日期、人数和时间偏好，并不需要看到用户此前讨论过哪些餐厅；代码设计 Worker 需要看到任务目标、真实代码和相关约束，也不应该只拿到上游的一段摘要后脱离仓库进行架空设计。**上下文隔离的目标不是让 Worker 看得越少越好，而是让它看到完成当前职责所需要的完整信息。**

Worker 的输出也应该对应 Task Request 中的 `expected_output`。如果主 Agent 后面还需要程序化消费结果，优先返回结构化数据或 Artifact，而不是一段难以验证的自由文本。这样 Orchestrator 才能判断这个子任务是否完成、结果是否满足预期，以及下一步应继续哪个分支。

## 2.4 Orchestrator–Worker 的串行、并行与结果汇总

Orchestrator–Worker 不等于并行。多个 Worker 是否同时执行，取决于子任务之间有没有输入依赖。如果 Worker B 的目标必须使用 Worker A 的结果，那么它们天然应该串行；如果两个任务只共享同一个上游目标、彼此不依赖，就可以并行执行。

例如旅行规划中，“查询东京住宿”和“比较东京到京都的交通”可以在已知日期后并行进行；但“制定京都每日行程”可能需要先知道酒店区域，否则每天的交通成本和路线安排缺少基础。判断是否并行的依据应该是数据依赖，而不是为了体现 多智能体 而盲目启动更多 Worker。

当 Worker 并行时，真正需要处理的是任务和资源隔离。不同 Worker 如果同时修改同一份可写状态，就可能发生覆盖或竞争；编码智能体中两个编码 Worker 同时修改同一个工作目录，更容易直接产生文件冲突。因此并行能力往往需要独立工作区、独立任务状态或明确的写入边界。Git worktree、独立容器和独立 sandbox 都是解决这一问题的实现方式，但原则始终是：**可以并行的不是 Agent 名称，而是彼此没有冲突的数据和副作用。**

Worker 完成后，Orchestrator 还需要重新获得全局视角。多个局部结果并不会自动组成一个正确答案；主智能体要检查任务是否有遗漏、不同结果是否冲突、是否需要补充新的 Worker，以及是否已经满足用户目标。Anthropic 的 Orchestrator–Worker 模式把最后一步明确称为 synthesis，本质就是把局部探索重新收敛回整体任务。[2](#ref-2)

并行真正困难的地方因此不是“同时启动几个协程”，而是 **fan-out 之后怎样 fan-in**。假设三个 Worker 同时返回 `SUCCEEDED / FAILED / PAUSED`，Orchestrator 必须先把结果归类，再决定整体任务下一步，而不能假设并发调用全部成功。

```python
from dataclasses import dataclass, field


@dataclass
class WorkerBatchResult:
    succeeded: list[WorkerResult] = field(default_factory=list)
    failed: list[WorkerResult] = field(default_factory=list)
    paused: list[WorkerResult] = field(default_factory=list)


def collect_worker_results(
    results: list[WorkerResult],
) -> WorkerBatchResult:
    batch = WorkerBatchResult()

    for result in results:
        if result.status is WorkerStatus.SUCCEEDED:
            batch.succeeded.append(result)
        elif result.status is WorkerStatus.PAUSED:
            batch.paused.append(result)
        else:
            batch.failed.append(result)

    return batch
```

真正执行并行 Worker 时可以使用 `asyncio.gather`、任务队列或其他并发设施，但这些只是执行手段。上层真正需要处理的是三类结果：成功结果可以进入汇总；失败结果需要决定重试、重新委派还是降级；暂停结果仍然关联一份可恢复的子 `AgentExecutionState`，因此不能当成失败，也不能提前当成成功。

如果某个 Worker 暂停，而其他 Worker 已经完成，Orchestrator 通常有两种合法选择：**保存已完成结果并等待暂停 Worker 恢复，或者在业务允许时继续处理不依赖该 Worker 的其他工作。** 是否让顶层任务也进入暂停，取决于剩余决策是否必须依赖这个子结果。这里不应该建立“任一 Worker 暂停 → 整个系统暂停”的硬编码规则。

并行 Worker 还应尽量保持**子状态多写、父状态单写**：每个 Worker 只更新自己的 `AgentExecutionState`，完成后把 `WorkerResult` 交回 Orchestrator，由 Orchestrator 的 fan-in 阶段统一更新 `OrchestrationState`。如果多个 Worker 线程直接并发修改同一份父状态，就还需要额外的事务或乐观锁；这通常没有必要，也会让控制权边界重新变模糊。

同样，Worker Failure 不等于 Orchestration Failure。一个局部 Worker 因模型不可用、权限不足或自身任务无法完成而失败，只说明这次委派没有得到预期结果；只有 Orchestrator 判断整体目标已经没有其他可行路径时，才应该把失败升级成顶层执行的异常终止。这和第一章的“Tool 执行失败不天然等于 Agent 执行失败”是同一层级原则在多智能体中的延伸。

## 2.5 Handoff：智能体之间的控制权转移

**Handoff** 是另一种常见的多智能体协作模式，它解决的是**当前执行控制权应该由谁继续持有**。当正在工作的 Agent 判断另一个专业 Agent 更适合继续处理当前请求时，它可以触发一次 Handoff；运行时随后把新的 Agent 设为当前 active agent，并让它基于被传递的任务与上下文继续执行。

OpenAI Agents SDK 对这一模式的定义非常直接：Handoff 允许一个 Agent 将任务委派给另一个 Agent，而发生转移后，新的专业 Agent 会接管当前对话或任务执行。相对于 manager 持续居中的 Orchestrator–Worker，这是一种更去中心化的控制结构。

因此，Handoff 的共同认知也不是“调用另一个 Agent”，而是**控制权发生转移**。原 Agent 不需要等待一个 Worker Result 再继续，也不存在“专业 Agent 执行完以后自动返回主 Agent”的默认语义；新的 Agent 会继续成为当前执行者，之后如果需要再次切换，可以由它继续 Handoff 给其他 Agent，甚至显式转回原来的 Agent。判断一个动作是不是 Handoff，可以问三个问题：**active agent 是否发生变化，后续模型循环由谁继续驱动，以及新的 Agent 是返回一个子任务结果，还是直接继续承担当前任务。**

Handoff 解决的不是“把一个子任务交出去再拿回结果”，而是**让另一个 Agent 成为后续执行的主体**。OpenAI Agents SDK 当前的 Handoff 机制会把可转交的 Agent 暴露给模型；一旦发生转交，被选择的 Agent 成为当前 Active Agent，并在同一次顶层执行 中接管后续模型调用。[1](#ref-1) [5](#ref-5)

```mermaid
flowchart LR
    U["用户"] --> A["Agent A"]
    A -->|"Handoff"| B["Agent B"]
    B --> U
    B -->|"可选：再次 Handoff"| C["Agent C"]
```

这和 Orchestrator–Worker 的差别可以用一次调用过程看清。Orchestrator 调用 Worker 时，Worker 完成后 Result 返回 Orchestrator，外层智能体继续；Handoff 发生以后，后续模型调用直接使用新的 Agent 定义，包括它自己的 指令、Tools 和 Handoffs。这里没有一个“Worker Result 自动回到原 Agent”的必要过程，因为控制权已经发生转移。

Handoff 适合专业职责需要真正接管后续交互的场景。例如一个统一客服智能体识别出用户正在处理退款问题后，可以把会话交给退款智能体；后续退款规则解释、信息确认和 Tool 调用都由退款智能体完成。如果主智能体仍然必须综合多个专家结果再给用户最终答案，那么这种场景更适合 Orchestrator–Worker，而不是 Handoff。

按照执行状态来看，Handoff 与 Worker 调用有一个根本区别：**Handoff 不创建一个“做完再返回”的子任务关系，而是在同一次顶层执行中改变当前 Active Agent。** OpenAI Agents SDK 当前也是这个语义：Handoff 后新的 Agent 接管同一顶层执行的后续 turn，而 `Agent.as_tool()` 才会启动嵌套的子 Agent 执行。[1](#ref-1) [5](#ref-5)

因此，Handoff 至少需要保存当前由谁持有下一轮决策权：

```python
from dataclasses import dataclass, field


@dataclass
class HandoffRecord:
    from_agent_id: str
    to_agent_id: str
    reason: str


@dataclass
class HandoffExecutionState:
    execution: AgentExecutionState
    handoff_history: list[HandoffRecord] = field(default_factory=list)


def load_handoff_state(
    execution_id: str,
) -> HandoffExecutionState:
    execution = state_store.load(execution_id)
    if execution is None:
        raise ValueError("找不到对应的 Agent 执行状态")

    history = handoff_history_store.load(execution_id) or []
    return HandoffExecutionState(
        execution=execution,
        handoff_history=history,
    )


class HandoffError(RuntimeError):
    """Handoff 请求无法应用，但不天然意味着整个执行必须终止。"""


class HandoffTargetNotFound(HandoffError):
    code = "handoff_target_not_found"


class HandoffNotAllowed(HandoffError):
    code = "handoff_not_allowed"


def apply_handoff(
    state: HandoffExecutionState,
    target_agent_id: str,
    reason: str,
) -> None:
    if target_agent_id not in agent_registry:
        raise HandoffTargetNotFound(
            "目标 Agent 不存在",
            target_agent_id=target_agent_id,
        )

    current_agent_id = state.execution.agent_id
    if not handoff_policy.is_allowed(
        current_agent_id,
        target_agent_id,
    ):
        raise HandoffNotAllowed(
            "当前 Agent 不允许转交给目标 Agent",
            from_agent_id=current_agent_id,
            to_agent_id=target_agent_id,
        )

    # 先构造目标 Agent 的输入；转换失败时不修改控制权。
    next_messages = prepare_handoff_context(
        state,
        target_agent_id,
    )

    state.handoff_history.append(
        HandoffRecord(
            from_agent_id=current_agent_id,
            to_agent_id=target_agent_id,
            reason=reason,
        )
    )
    state.execution.messages = next_messages
    state.execution.agent_id = target_agent_id

    # AgentExecutionState 与 Handoff 历史分别持久化，但使用同一个 execution_id 关联。
    state_store.save(state.execution)
    handoff_history_store.save(
        state.execution.execution_id,
        state.handoff_history,
    )
```

下一轮模型调用读取的是 `state.execution.agent_id`，因此会使用目标 Agent 自己的 指令、Tools 和 Handoff 配置；原来的 `execution_id`、会话状态和已经发生的消息仍然属于同一次顶层执行。换句话说，Handoff 改变的是**同一次执行现在由谁继续处理**，不是把当前任务包装成一个 Worker Call 再等待 Result。

在模型侧，Handoff 通常会以一个可选择的工具式动作暴露出来，但执行引擎必须把它识别成**控制事件**，而不是普通业务 Tool。可以在处理模型响应时先做一次分类：

```python
def try_apply_handoff(
    state: HandoffExecutionState,
    tool_calls: list[ToolCall],
) -> bool:
    handoff_calls = []

    for call in tool_calls:
        target_agent_id = handoff_registry.resolve(
            state.execution.agent_id,
            call.name,
        )
        if target_agent_id is not None:
            handoff_calls.append((call, target_agent_id))

    if not handoff_calls:
        return False

    if len(handoff_calls) != 1 or len(tool_calls) != 1:
        raise HandoffError(
            "一次模型响应不能同时执行 Handoff 和其他 工具调用"
        )

    call, target_agent_id = handoff_calls[0]
    apply_handoff(
        state=state,
        target_agent_id=target_agent_id,
        reason=call.arguments.get("reason", "model_handoff"),
    )
    return True
```

然后 Agent 执行循环 的控制顺序是：模型返回 → 先判断是否为 Handoff 控制事件 → 如果发生 Handoff，立即进入下一轮，并按新的 `agent_id` 构造模型输入；只有没有发生 Handoff 时，才进入普通 Tool Execution。这里规定“Handoff 与普通 工具调用 不在同一响应混合执行”是一种明确的运行策略，目的是避免控制权已经改变后还继续执行旧 Agent 同轮产生的副作用动作；其他框架可以采用不同协议，但必须定义清楚同一轮的控制优先级。

OpenAI Agents SDK 当前也把 Handoff 作为模型可调用的 transfer tool 暴露，但运行时语义是目标 Agent 成为新的 Active Agent，而不是把它当作 agents-as-tools 那样的普通嵌套调用。[1](#ref-1) [5](#ref-5)

## 2.6 Handoff 中的 Context 与 Ownership

Handoff 一旦发生，最容易出错的不是 Tool，而是谁继续拥有当前任务。至少需要明确三种所有权：**会话所有权、任务所有权和状态所有权**。会话所有权决定下一条用户消息由谁处理；任务所有权决定谁负责把当前问题推进到结束；状态所有权决定哪些状态属于整个执行过程，哪些只属于某个 Agent。Handoff 真正改变的是前两者的当前持有者，而顶层执行状态通常仍然属于同一个执行过程。

OpenAI Agents SDK 默认会把已有 conversation history 交给新的 Agent，同时允许通过 input filter 对传递内容进行过滤。[5](#ref-5) 这说明 Handoff 的 Context 不是一个无条件复制全部历史的固定规则，而是系统设计的一部分。系统设计首先应该回答：新 Agent 完成当前职责到底需要哪些已确认事实、用户约束、状态和 Artifact，再决定是否保留某些内部工具轨迹。

Handoff Context 可以只保留已经确认的任务事实和必要引用。例如主智能体把“执行预订”交给预订智能体时，需要传递已经确认的日期、人数、用户选择的方案和 approval 状态，不需要把前面所有搜索过程重新塞给新 Agent。这样做不是为了最小化 Token，而是为了避免把已经结束的探索过程错误地变成新 Agent 的决策负担。

还需要明确 Handoff 是否允许返回。某些业务一旦专业 Agent 接管，就应该一直处理到结束；另一些系统则需要专业 Agent 完成局部交互后再转回主智能体。两者都可以实现，但必须在 Agent 关系里明确，否则多个 Agent 可能相互转交，形成没有最终负责者的循环路由。

上下文转移也应该成为一个可执行步骤，而不是一句“把历史交过去”。目标 Agent 真正收到的输入可以在 Handoff 时重新构造：

```python
def prepare_handoff_context(
    state: HandoffExecutionState,
    target_agent_id: str,
) -> list[dict]:
    target = agent_registry[target_agent_id]

    messages = list(state.execution.messages)

    if target.input_filter is not None:
        messages = target.input_filter(messages)

    return messages
```

这里的 `input_filter` 不是为了随意删消息，而是显式决定哪些内容属于目标 Agent 的有效上下文。用户已经确认的事实、必要的 工具结果 和仍然有效的任务状态应该保留；只服务于上一个 Agent 内部探索的噪声、无关工具轨迹或不应该跨权限边界传播的内容可以过滤。

过滤还必须保持模型协议完整性。例如一组 `工具调用 → 工具结果` 是有关联关系的，不能删掉 工具调用 却单独保留依赖它的 工具结果；多模态输入、服务端 Tool item 或模型服务自己的 response item 也要按照各自协议成组处理。因此生产实现更适合在模型适配层的标准消息 / item 结构上做过滤，再由适配层重新序列化，而不是对原始 JSON 数组做任意切片。OpenAI Agents SDK 的 Handoff 也提供 input filter 来控制交给目标 Agent 的输入。[5](#ref-5)

Handoff 的失败路径同样需要程序处理。目标 Agent 不存在、当前 Agent 无权转交、上下文转换失败，都应该在 `active_agent_id` 真正修改之前拒绝这次状态变更，不能出现“控制权已经切过去，但新 Agent 又拿不到合法上下文”的半完成状态。这里的 `HandoffError` 默认只是**转交动作失败**：如果当前 Agent 仍然可以选择其他目标，可以把失败原因作为模型可见结果继续决策；只有安全策略、状态损坏等已经使整个执行无法继续的情况，才应该升级成第一章定义的终止性异常。

对于允许双向转交的系统，还需要基于 `handoff_history` 检测无进展的循环，例如 A → B → A → B 持续重复但任务状态没有变化；这类循环是否直接异常终止，仍然属于系统策略，而不是交给两个 Agent 自己无限互相转交。

## 2.7 Orchestrator–Worker 与 Handoff 如何选择

两种范式的选择首先看**整体目标的所有权是否应该变化**。如果主智能体仍然需要持有完整目标、调用多个专业 Agent 并汇总最终结果，优先考虑 Orchestrator–Worker；如果后续问题已经明确属于另一个专业 Agent，并且希望它直接接管后续决策和用户交互，再考虑 Handoff。

| 维度 | Orchestrator–Worker | Handoff |
| --- | --- | --- |
| 控制权 | Orchestrator 始终保留 | 转移到新的 Active Agent |
| 子 Agent 角色 | 完成一个受限子任务并返回结果 | 接管后续任务处理 |
| 最终结果 | 通常由 Orchestrator 汇总 | 通常由当前 Active Agent 直接产生 |
| 适用场景 | 拆解、并行、专家调用、汇总 | 路由、专业接管、职责转移 |
| 主要风险 | 主智能体负担过重、重复委派、结果难汇总 | Ownership 不清、循环 Handoff、上下文转移失控 |

从执行状态看，两种模式的差异更加直接：

| 状态问题 | Orchestrator–Worker | Handoff |
| --- | --- | --- |
| 顶层执行标识 | 保持不变 | 保持不变 |
| 是否创建新的子 `AgentExecutionState` | 是，每次 Worker Invocation 对应一次子执行 | 否，继续使用同一次顶层执行 |
| 当前 Active Agent 是否变化 | 否，Orchestrator 仍持有下一轮决策权 | 是，切换为目标 Agent |
| 专业 Agent 完成后的结果流向 | 形成 `WorkerResult` 返回 Orchestrator | 没有必然的“返回原 Agent”；当前 Agent 继续执行 |
| 专业 Agent 需要审批时 | 子执行进入 `PAUSED`，父级保存对应 `execution_id` | 同一顶层执行进入暂停，恢复后仍由当前 Active Agent 继续 |

两者也可以组合。一个主智能体可以把研究和规划 Agent 作为 Worker 调用，同时在用户真正决定进入某个专业流程后 Handoff 给对应 Agent。关键不是追求一种统一架构，而是让每一次“调用子 Agent”或“转交控制权”都能够解释清楚：**谁拥有整体目标，谁拥有下一轮决策权，以及结果最终回到哪里。**

如果主智能体持续持有整体目标，只把研究、分析、设计或执行等局部任务交给不同 Worker，再统一汇总结果，这类结构更接近 Orchestrator–Worker。相反，如果当前 Agent 将后续决策权和用户交互直接交给另一个专业 Agent，就属于 Handoff。两种控制关系不应该混成同一种路由动作。

### 参考资料

1. <a id="ref-1"></a>[OpenAI Agents SDK, Agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/)
2. <a id="ref-2"></a>[Anthropic, Building Effective Agents — Orchestrator-workers](https://www.anthropic.com/engineering/building-effective-agents)
3. <a id="ref-3"></a>[Anthropic, How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
4. <a id="ref-4"></a>[OpenAI Agents SDK, Agents as tools](https://openai.github.io/openai-agents-python/tools/)
5. <a id="ref-5"></a>[OpenAI Agents SDK, Handoffs](https://openai.github.io/openai-agents-python/handoffs/)

---
