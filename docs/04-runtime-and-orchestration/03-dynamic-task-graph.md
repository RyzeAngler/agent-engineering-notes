# 第三章 动态任务图：主智能体驱动的任务规划与执行

## 3.1 从动态任务拆解到任务图

简单的 Orchestrator–Worker 并不一定需要 Graph。主智能体可以根据当前请求临时拆出几个子任务，依次或并行调用 Worker，再把结果汇总。如果所有子任务都能在一次 Orchestrator 执行中生成并完成，这种结构已经足够。

任务规模继续扩大以后，问题会发生变化。主智能体可能一开始并不知道需要多少子任务；某个 Worker 的结果会产生新的任务；部分任务存在前后依赖；不同任务由不同 Agent 执行；整个过程还可能跨越多次模型调用甚至较长时间。此时，计划如果只存在于主智能体当前 Context 中，就很难稳定回答“已经完成了什么、哪些任务现在可以执行、哪个节点失败以后影响谁”。

当子任务数量、依赖关系和执行状态开始跨越单次模型上下文时，任务计划就需要被结构化。动态 Graph 不是为了把一切画成图，而是把**模型内部的计划意图转成系统可以持久化、校验和推进的任务状态**。从这一刻开始，计划不再只是 Prompt 中的一段文字，而成为真正的执行对象。

## 3.2 从 Plan 到可执行任务模型

自然语言 Plan 通常只表达“准备做什么”，例如“先分析仓库，再设计方案，然后完成开发和验证”。这种 Plan 可以帮助模型思考，但不能直接支持调度，因为系统不知道每一步的唯一标识、依赖、执行者、状态和产物在哪里。

一个最小的可执行 Task 可以这样表示：

```python
from dataclasses import dataclass, field
from enum import Enum


class TaskStatus(str, Enum):
    PENDING = "pending"
    RUNNING = "running"
    PAUSED = "paused"
    SUCCEEDED = "succeeded"
    FAILED = "failed"
    BLOCKED = "blocked"
    CANCELLED = "cancelled"


class GraphStatus(str, Enum):
    RUNNING = "running"
    PAUSED = "paused"
    COMPLETED = "completed"
    ABORTED = "aborted"


@dataclass
class Task:
    id: str
    goal: str
    dependencies: list[str] = field(default_factory=list)
    assignee: str | None = None
    status: TaskStatus = TaskStatus.PENDING
    input_refs: list[str] = field(default_factory=list)
    output_refs: list[str] = field(default_factory=list)
    execution_id: str | None = None
    error: ExecutionErrorInfo | None = None


@dataclass
class TaskGraphState:
    graph_id: str
    tasks: dict[str, Task]
    allowed_agent_ids: list[str] = field(default_factory=list)
    status: GraphStatus = GraphStatus.RUNNING
    revision: int = 1
    error: ExecutionErrorInfo | None = None


class GraphExecutionError(RuntimeError):
    code = "graph_execution_error"

    def __init__(self, message: str, **detail):
        super().__init__(message)
        self.detail = detail

    def to_info(self) -> ExecutionErrorInfo:
        return ExecutionErrorInfo(
            code=self.code,
            message=str(self),
            detail=self.detail,
        )


class GraphStalled(GraphExecutionError):
    code = "graph_stalled"


class GraphRevisionConflict(RuntimeError):
    """基于旧 Graph revision 生成的修改不能直接提交。"""


class GraphMutationRejected(ValueError):
    """Mutation 本身或应用后的候选 Graph 不可接受。"""
```

这里每个字段都承担具体执行语义。`goal` 描述 Worker 真正需要完成什么；`dependencies` 决定它能否开始；`assignee` 决定由哪个 Agent 或执行单元负责；`status` 保存节点当前状态；`input_refs / output_refs` 把任务与上下文和 Artifact 联系起来。新增的 `execution_id` 用来关联真正执行这个 Task 的 `AgentExecutionState`，`error` 则保留子执行失败后的具体原因。这样 Graph 不需要复制第一章的 Agent 执行循环 状态，而只保存“这个 Task 对应哪一次 Agent 执行，以及那次执行最终发生了什么”。

`TaskGraphState` 则是整个任务图的持久状态。它保存节点集合、当前允许调度的 Agent 范围、Graph 当前状态和 `revision`。`allowed_agent_ids` 是这次任务图创建时经过权限过滤后的执行边界，后续 Replan 只能在这个范围内选择执行者；如果权限策略发生变化，系统需要显式重新授权或收窄范围，而不是默认退回全量 Agent Registry。这里的 `revision` 表示任务图每次成功提交后的修订号，后面的动态修改会用它处理并发修改和旧计划覆盖新状态的问题。它和第一章用于兼容性检查的 `AgentExecutionState.version` 不是同一种版本语义。

三层关系因此可以明确成：`TaskGraphState → Task → AgentExecutionState → Tool Execution`。Graph 负责依赖和调度，Task 负责一个可执行工作单元，AgentExecutionState 负责一个 Agent 的具体 ReAct 执行，Tool 再负责最底层动作。每一层都只处理自己新增的控制问题。

真实系统当然可以增加重试、执行时限、优先级、验证策略等字段，但这些字段应该由实际调度问题推导出来，而不是为了让 Schema 看起来“生产级”而机械堆叠。

如果任务图需要跨进程、跨机器或持续运行数小时以上，内存中的调度循环还不够。生产实现通常需要持久化队列或外部调度器、任务租约、心跳、超时回收和幂等提交，使调度器重启后能够根据 Graph 和 Task 状态恢复，而不是依赖某个进程一直存活。

Plan 和 Task Graph 因此不是同一个概念。Plan 可以是模型用于表达整体思路的结果；Task Graph 则要求每个节点具有明确执行语义，并且依赖关系能够被程序理解。**Plan 负责表达意图，Task Graph 负责承载执行。**

## 3.3 主智能体如何生成任务图

在这个模式里，Graph 的节点不是开发者提前全部写死，而是主智能体根据用户目标、可用 Agent 和当前上下文生成。最稳妥的做法不是让模型输出一段 Mermaid 或任意 JSON，而是使用受约束的 Structured Output，让模型只能生成系统允许的数据结构。

模型输出的结构最好只包含“规划事实”，不要直接复用完整 `Task`。例如先定义一个只允许模型填写的 Proposal Schema：

```python
from pydantic import BaseModel, Field


class PlannedTask(BaseModel):
    id: str
    goal: str
    dependencies: list[str] = Field(default_factory=list)
    assignee: str | None = None
    input_refs: list[str] = Field(default_factory=list)


class TaskGraphProposal(BaseModel):
    tasks: list[PlannedTask]
```

模型适配层只负责把不同模型服务的 Structured Output 能力统一成这个 Schema；拿到 `TaskGraphProposal` 后，系统再把它转换成真正的执行对象：

```python
class GraphValidationError(ValueError):
    pass


def build_candidate_tasks(
    proposal: TaskGraphProposal,
) -> dict[str, Task]:
    tasks: dict[str, Task] = {}

    for item in proposal.tasks:
        if item.id in tasks:
            raise GraphValidationError(
                f"Task ID 重复：{item.id}"
            )

        tasks[item.id] = Task(
            id=item.id,
            goal=item.goal,
            dependencies=item.dependencies,
            assignee=item.assignee,
            status=TaskStatus.PENDING,
            input_refs=item.input_refs,
        )

    return tasks
```

因此模型可以提出任务结构，但它没有机会直接写入 `RUNNING / SUCCEEDED / FAILED`、`execution_id`、`output_refs` 或 `error`。这些字段只有系统在真实执行发生以后才能修改。

如果直接看结构化输出，它可以类似下面这样：

```json
{
  "tasks": [
    {
      "id": "transport",
      "goal": "比较东京到京都的可行交通方案",
      "dependencies": [],
      "assignee": "transport_agent"
    },
    {
      "id": "kyoto_plan",
      "goal": "基于交通到达时间生成京都行程",
      "dependencies": ["transport"],
      "assignee": "planning_agent"
    }
  ]
}
```

这里模型负责做它擅长的不确定判断：理解用户目标、拆解任务、判断依赖和选择合适 Agent。系统提供的 Agent 列表、每个 Agent 的能力描述和允许输出的 Task Schema 则构成规划约束。

但模型不应该拥有 `status`、`execution_id`、`output_refs` 和真实错误状态这些字段的写权限。规划阶段只允许它提出任务 ID、目标、依赖、执行者和必要输入；`PENDING → RUNNING → SUCCEEDED / FAILED / PAUSED` 这些状态必须由 Scheduler 根据真实执行结果更新。否则模型完全可以在计划 JSON 中直接把一个从未运行过的 Task 写成 `SUCCEEDED`，Task Graph 就失去了作为系统真相的意义。

即使要求主智能体使用 JSON 输出计划，模型仍然可能产生字段错误、状态不一致或无法执行的结构。因此，路由和结构判断不能只依赖模型自由生成，而应通过程序化路由、Schema 校验和状态校验收回确定性约束：**结构化输出能够降低自由度，但不能把模型输出直接等同于系统真相。**

LangGraph 当前的 Orchestrator–Worker 示例也使用 Structured Output 先生成动态 section，再通过 `Send` 在运行时创建对应 Worker；它说明节点数量可以由模型在运行时决定，但具体执行仍然由 Graph Runtime 接管。[1](#ref-1)

## 3.4 Graph Validation：模型生成的计划必须被校验

模型生成 Task Graph 之后，不能立即执行。系统首先要验证这份 Graph 是否满足当前运行规则。最基础的校验包括：Task ID 是否唯一、依赖节点是否存在、是否形成 Cycle、指定 Agent 是否真实存在，以及当前用户和任务是否允许调用这个 Agent。

下面的代码只演示最核心的依赖校验：

```python
def validate_graph(tasks: list[Task], agents: set[str]) -> None:
    task_map = {task.id: task for task in tasks}

    if len(task_map) != len(tasks):
        raise GraphValidationError("Task ID 重复")

    for task in tasks:
        if task.assignee is None:
            raise GraphValidationError(
                f"Task 缺少执行 Agent：{task.id}"
            )

        if task.assignee not in agents:
            raise GraphValidationError(
                f"执行 Agent 不存在：{task.assignee}"
            )

        for dep in task.dependencies:
            if dep not in task_map:
                raise ValueError(f"unknown dependency: {dep}")

    indegree = {task.id: 0 for task in tasks}
    children: dict[str, list[str]] = {
        task.id: [] for task in tasks
    }

    for task in tasks:
        for dep_id in task.dependencies:
            indegree[task.id] += 1
            children[dep_id].append(task.id)

    queue = [
        task_id
        for task_id, degree in indegree.items()
        if degree == 0
    ]
    visited = 0

    while queue:
        task_id = queue.pop()
        visited += 1

        for child_id in children[task_id]:
            indegree[child_id] -= 1
            if indegree[child_id] == 0:
                queue.append(child_id)

    if visited != len(tasks):
        raise GraphValidationError(
            "Task Graph 存在循环依赖"
        )
```

Cycle 不能依赖模型自己保证。上面的代码使用入度和拓扑遍历检查整张 Task Graph；只要最终访问的节点数少于 Task 数量，就说明依赖中存在环，这属于确定性数据错误，必须在任何 Worker 启动之前拒绝。

同样，`validate_graph()` 接收的 `agents` 不应该简单等于系统全量 Agent Registry，而应该是**当前用户、当前任务在权限过滤后实际允许调用的 Agent 集合**。这样“Agent 是否存在”和“当前任务是否允许使用它”可以在同一次 Graph Acceptance 中完成，而不是等 Worker 真正启动以后再发现越权。

这里形成一个非常重要的职责边界：**主智能体负责提出任务结构，系统负责判断这个结构是否能够成为真实执行状态。** 这不是降低主智能体能力，而是把确定性约束放回最适合执行它的位置。

只有完整校验通过以后，Proposal 才能被提交成真正的 `TaskGraphState`：

```python
def accept_graph_proposal(
    proposal: TaskGraphProposal,
    agents: set[str],
) -> TaskGraphState:
    tasks = build_candidate_tasks(proposal)
    validate_graph(list(tasks.values()), agents)

    graph = TaskGraphState(
        graph_id=create_graph_id(),
        tasks=tasks,
        allowed_agent_ids=sorted(agents),
    )
    graph_store.save(graph)
    return graph
```

因此数据库中的 Graph 不应该保存一份“尚未校验的模型答案”然后直接等待 Scheduler 执行。模型输出属于 Proposal；通过 Schema、依赖、Cycle、Agent 和权限校验以后，才升级成系统认可的执行状态。

## 3.5 任务图如何驱动多个 Agent 执行

Graph 验证通过以后，系统不需要每一轮再问模型“现在应该运行哪个节点”。只要 dependency 和 status 已经是结构化数据，当前可执行任务就可以确定性计算。

```python
def get_ready_tasks(tasks: list[Task]) -> list[Task]:
    task_map = {task.id: task for task in tasks}
    ready = []

    for task in tasks:
        if task.status != TaskStatus.PENDING:
            continue

        if all(
            task_map[dep].status == TaskStatus.SUCCEEDED
            for dep in task.dependencies
        ):
            ready.append(task)

    return ready
```

执行链路因此变成：计算 Ready Tasks → 根据 `assignee` 构造对应 Agent 的 Task Request → 启动对应 Agent 的执行 → 保存结果或 Artifact → 更新 Task Status → 再次计算 Ready Tasks。不同 Ready Task 如果没有共享写资源，可以并行执行；存在依赖的节点自然等待上游完成。

这种设计和让主智能体不停在 Context 里记住“下一步该谁做”相比，最大的变化是**任务推进从模型记忆变成了系统状态**。主智能体仍然负责需要语义判断的部分，但“某个 dependency 已经成功，因此这个节点现在 Ready”不再需要模型参与。

真正的 Graph Executor 还需要把一个 Ready Task 连接到第一章的 Agent 执行。一个最小实现可以这样写：

```python
@dataclass
class TaskExecutionResult:
    task_id: str
    status: TaskStatus
    execution_id: str
    output_refs: list[str] = field(default_factory=list)
    error: ExecutionErrorInfo | None = None


def execute_task(
    graph: TaskGraphState,
    task: Task,
) -> TaskExecutionResult:
    if task.assignee is None:
        raise GraphStalled(
            "Ready Task 没有可执行的 assignee",
            task_id=task.id,
        )

    if task.assignee not in graph.allowed_agent_ids:
        raise GraphStalled(
            "Task assignee 已不在当前 Graph 允许的 Agent 范围内",
            task_id=task.id,
            assignee=task.assignee,
        )

    agent_state = AgentExecutionState(
        execution_id=create_execution_id(),
        messages=build_task_messages(task),
        agent_id=task.assignee,
    )

    task.status = TaskStatus.RUNNING
    task.execution_id = agent_state.execution_id

    # 必须先持久化 Task → Agent Execution 的关联，再真正开始执行。
    state_store.save(agent_state)
    graph.revision += 1
    graph_store.save(graph)

    agent_state = run_agent(agent_state)

    if agent_state.status is ExecutionStatus.COMPLETED:
        output_refs = persist_task_output(
            task.id,
            agent_state.final_output,
        )
        return TaskExecutionResult(
            task_id=task.id,
            status=TaskStatus.SUCCEEDED,
            execution_id=agent_state.execution_id,
            output_refs=output_refs,
        )

    if agent_state.status is ExecutionStatus.PAUSED:
        return TaskExecutionResult(
            task_id=task.id,
            status=TaskStatus.PAUSED,
            execution_id=agent_state.execution_id,
        )

    return TaskExecutionResult(
        task_id=task.id,
        status=TaskStatus.FAILED,
        execution_id=agent_state.execution_id,
        error=agent_state.error,
    )


def apply_task_result(
    graph: TaskGraphState,
    result: TaskExecutionResult,
) -> None:
    task = graph.tasks[result.task_id]
    task.status = result.status
    task.execution_id = result.execution_id
    task.output_refs = result.output_refs
    task.error = result.error
    graph.revision += 1
    graph_store.save(graph)
```

这里 `Task` 只记录任务级状态，真正的模型消息、暂停审批和 Tool 执行仍然保存在对应的 `AgentExecutionState` 中。一个 Task 进入 `PAUSED` 时，Graph 不需要复制那份执行状态，只需要保留 `execution_id`；恢复时再沿这个 ID 找到第一章定义的检查点。

在这个基础上，Scheduler Loop 才能真正闭环：

```python
def _execute_graph_loop(graph: TaskGraphState) -> TaskGraphState:
    if graph.status is not GraphStatus.RUNNING:
        graph.status = GraphStatus.RUNNING
        graph.revision += 1
        graph_store.save(graph)

    while graph.status is GraphStatus.RUNNING:
        ready_tasks = get_ready_tasks(list(graph.tasks.values()))

        if not ready_tasks:
            if all(
                task.status in {
                    TaskStatus.SUCCEEDED,
                    TaskStatus.CANCELLED,
                }
                for task in graph.tasks.values()
            ):
                graph.status = GraphStatus.COMPLETED
                graph.revision += 1
                graph_store.save(graph)
                return graph

            if any(
                task.status is TaskStatus.PAUSED
                for task in graph.tasks.values()
            ):
                graph.status = GraphStatus.PAUSED
                graph.revision += 1
                graph_store.save(graph)
                return graph

            if any(
                task.status is TaskStatus.FAILED
                for task in graph.tasks.values()
            ):
                try:
                    graph = replan_graph(graph)
                except GraphRevisionConflict:
                    latest = graph_store.load(graph.graph_id)
                    if latest is None:
                        raise
                    graph = latest
                continue

            raise GraphStalled(
                "任务图没有可执行节点，但也没有进入合法终态",
                graph_id=graph.graph_id,
            )

        for task in ready_tasks:
            result = execute_task(graph, task)
            apply_task_result(graph, result)

    return graph
```

外层入口还需要把 Graph 自己的终止性异常收敛到 `TaskGraphState`，不能让调度器直接崩掉却留下一个仍然显示 `RUNNING` 的 Graph：

```python
def execute_graph(graph: TaskGraphState) -> TaskGraphState:
    try:
        return _execute_graph_loop(graph)
    except GraphExecutionError as exc:
        graph.status = GraphStatus.ABORTED
        graph.error = exc.to_info()
        graph.revision += 1
        graph_store.save(graph)
        return graph
```

这样层次才完整：Agent 子执行失败写进 `Task.error`；只有 Graph 调度本身已经无法继续时，才写进 `TaskGraphState.error`。两者不能共享一个模糊的“execution failed”。

这个最小版本按顺序执行 Ready Tasks，是为了把调度语义看清楚；如果多个 Ready Task 没有共享写资源，可以把这一批交给并发执行器，再逐个 `apply_task_result()`。无论串行还是并行，Scheduler 的确定性职责不变：**只计算谁能运行、记录运行状态、接收结果并推进 Graph，不重新让 LLM 判断一个已经由 dependency 明确决定的问题。**

`GraphStatus.COMPLETED` 只表示当前被接受的任务图已经没有未完成的活动节点，不应该默认把“最后一个完成的 Worker 输出”当成最终交付。如果任务最终需要把多个 Artifact 汇总成报告、方案或代码结果，最清楚的做法是把“最终汇总 / 验证”本身建成一个显式 Task，并让它依赖真正需要的上游节点。这样最终输出也处在同一套 dependency、status 和 failure 语义里，而不是在 Scheduler 结束以后偷偷执行一段额外逻辑。

如果业务还有确定性的完成条件，例如测试必须通过、预算不得超过限制或必须产生某类 Artifact，可以在 Graph 进入 `COMPLETED` 前执行最终验证。和第一章一样，**系统状态上的完成不自动证明业务目标成功**；需要哪些验证由具体任务定义。

上面的最小 Scheduler 还隐含了一个前提：**同一时刻只有一个调度器实例负责推进这张 Graph。** 如果多个进程都可能读取同一个 `PENDING` Task，仅仅先 `get_ready_tasks()` 再改成 `RUNNING` 会产生竞争，两个进程可能同时启动两个 Agent Execution。生产环境需要把“认领 Task”变成存储层的原子操作，例如使用 Graph `revision` 做 Compare-And-Swap：

```python
from copy import deepcopy


def claim_task(
    graph_id: str,
    task_id: str,
    expected_revision: int,
    execution_id: str,
) -> TaskGraphState:
    current = graph_store.load(graph_id)
    if current is None:
        raise GraphMutationRejected("Task Graph 不存在")

    if current.revision != expected_revision:
        raise GraphRevisionConflict(
            "Task Graph 已被其他调度器更新"
        )

    task = current.tasks[task_id]
    if task.status is not TaskStatus.PENDING:
        raise GraphRevisionConflict(
            "Task 已被其他调度器认领"
        )

    ready_ids = {
        item.id
        for item in get_ready_tasks(
            list(current.tasks.values())
        )
    }
    if task_id not in ready_ids:
        raise GraphMutationRejected(
            "Task 当前不满足执行依赖"
        )

    candidate = deepcopy(current)
    claimed = candidate.tasks[task_id]
    claimed.status = TaskStatus.RUNNING
    claimed.execution_id = execution_id
    candidate.revision += 1

    if not graph_store.compare_and_swap(
        graph_id=graph_id,
        expected_revision=expected_revision,
        new_state=candidate,
    ):
        raise GraphRevisionConflict(
            "Task Claim 与其他调度器发生竞争"
        )

    return candidate
```

这里真正不可省略的是 `compare_and_swap` 的原子性，它必须由数据库事务、条件更新或等价的存储机制保证，而不是先 `load()`、再普通 `save()` 模拟。

Task 执行结束后的结果提交也必须遵守同样原则，而且要验证结果确实来自当前认领的 `execution_id`：

```python
def commit_task_result(
    graph_id: str,
    result: TaskExecutionResult,
) -> TaskGraphState:
    while True:
        current = graph_store.load(graph_id)
        if current is None:
            raise GraphMutationRejected("Task Graph 不存在")

        task = current.tasks[result.task_id]
        if task.execution_id != result.execution_id:
            raise GraphMutationRejected(
                "Task Result 不属于当前正在记录的 Agent Execution"
            )

        candidate = deepcopy(current)
        target = candidate.tasks[result.task_id]
        target.status = result.status
        target.output_refs = result.output_refs
        target.error = result.error
        candidate.revision = current.revision + 1

        if graph_store.compare_and_swap(
            graph_id=graph_id,
            expected_revision=current.revision,
            new_state=candidate,
        ):
            return candidate

        # 其他 Task 可能刚刚完成，重新加载后再提交自己的局部结果。
```

如果重试后发现 `execution_id` 已变化，说明这个 Task 已被重新认领或恢复逻辑已经切换了执行所有权，旧 Worker 的迟到结果必须拒绝，不能覆盖新执行结果。这类 **stale result** 是分布式 Agent Scheduler 很常见的竞态。

单调度器可以使用前面的 `apply_task_result()` 简化实现；一旦允许水平扩容，Task Claim、Result Commit、执行租约和恢复所有权就必须成为 Scheduler 的基础能力。

例如一个“分析 → 设计 → 实现”的任务链路也可以用同样方式表达：分析结果成为设计阶段的输入；设计节点只有在需要的上游信息已经存在时才能开始；实现节点使用设计结果和真实代码完成修改。对于多个互不依赖的实现子任务，则可以由 Graph 同时调度多个 Worker。

Task Failure 也不能直接等价成 Graph Failure。某个节点失败后，第一步是阻止依赖它的节点被错误调度，然后决定是重试、重新规划还是确认整张 Graph 已经无法继续。只有在确定不再 Replan 时，才需要把受失败依赖影响的下游节点显式标记为 `BLOCKED`，用于观测和恢复：

```python
def mark_blocked_tasks(graph: TaskGraphState) -> None:
    changed = True

    while changed:
        changed = False

        for task in graph.tasks.values():
            if task.status is not TaskStatus.PENDING:
                continue

            dependencies = [
                graph.tasks[dep_id]
                for dep_id in task.dependencies
            ]

            if any(
                dep.status in {
                    TaskStatus.FAILED,
                    TaskStatus.BLOCKED,
                    TaskStatus.CANCELLED,
                }
                for dep in dependencies
            ):
                task.status = TaskStatus.BLOCKED
                changed = True

```

这里 `BLOCKED` 表达的是“当前依赖关系已经使这个节点无法执行”，不是节点自身执行失败。如果重新规划增加了替代节点并重写依赖，原来被阻塞的 Task 仍然可以经过校验后重新回到 `PENDING`。因此 Failure Propagation 的正确方向是：**Agent Execution Failure → Task FAILED → Replan 或阻塞下游 → 最终才可能升级为 Graph ABORTED。**

## 3.6 动态修改与重新规划

真正复杂的任务不会永远按照初始 Graph 顺利执行。某个 Worker 可能发现原计划缺少必要前置任务，用户可能改变目标，或者某个 工具结果 证明原来的假设不成立。此时需要 Replan，但 Replan 不应该等价于“把整个 Graph 重新交给模型重写”。

更可控的方式，是让主智能体针对当前 Graph 提出有限的 mutation，例如 `add_task`、`add_dependency`、`replace_assignee`、`cancel_task`。系统先验证 mutation 是否允许，再应用到真实 Graph。这样模型仍然可以根据新信息动态调整任务结构，但已经完成节点、权限和依赖规则不会被一段新的自由文本轻易破坏。

例如：

```json
{
  "operations": [
    {
      "op": "add_task",
      "task": {
        "id": "check_weather",
        "goal": "确认富士山目标日期天气是否适合安排户外活动",
        "dependencies": [],
        "assignee": "research_agent"
      }
    },
    {
      "op": "add_dependency",
      "task_id": "fuji_plan",
      "depends_on": "check_weather"
    }
  ]
}
```

什么时候允许 Replan 也需要明确触发条件。比较合理的触发包括：现有节点返回了会改变任务结构的新事实；任务验证失败并证明原计划假设错误；当前节点无法继续执行；用户目标发生变化。反过来，如果只是一个普通 Worker 正常完成，不需要每完成一步都重新调用主智能体进行规划，否则 Graph 会不断抖动，模型成本和不稳定性都会被放大。

动态修改真正需要解决的是**模型基于哪一版 Graph 做出的判断，以及修改怎样安全提交**。如果 Planner 读取的是 revision=7，但在它生成新任务期间另一个 Worker 已经把 Graph 更新到 revision=8，系统就不能把基于旧状态生成的修改直接覆盖到最新 Graph 上。

因此 mutation 应该先作用到 Candidate Graph，完整校验后再一次提交：

```python
from copy import deepcopy
from dataclasses import dataclass


@dataclass
class GraphMutation:
    op: str
    task_id: str | None = None
    task: Task | None = None
    dependency_id: str | None = None
    assignee: str | None = None


def apply_graph_mutations(
    graph: TaskGraphState,
    mutations: list[GraphMutation],
    expected_revision: int,
    agents: set[str],
) -> TaskGraphState:
    if graph.revision != expected_revision:
        raise GraphRevisionConflict(
            f"Graph 已从 revision={expected_revision} 更新到 {graph.revision}"
        )

    candidate = deepcopy(graph)

    for mutation in mutations:
        if mutation.op == "add_task":
            if mutation.task is None:
                raise GraphMutationRejected("add_task 缺少 task")
            if mutation.task.id in candidate.tasks:
                raise GraphMutationRejected(
                    f"Task 已存在：{mutation.task.id}"
                )
            candidate.tasks[mutation.task.id] = mutation.task

        elif mutation.op == "add_dependency":
            if mutation.task_id not in candidate.tasks:
                raise GraphMutationRejected(
                    f"Task 不存在：{mutation.task_id}"
                )
            if mutation.dependency_id not in candidate.tasks:
                raise GraphMutationRejected(
                    f"Dependency 不存在：{mutation.dependency_id}"
                )

            task = candidate.tasks[mutation.task_id]
            if task.status not in {
                TaskStatus.PENDING,
                TaskStatus.BLOCKED,
            }:
                raise GraphMutationRejected(
                    "只能修改尚未开始执行的 Task 依赖"
                )

            if mutation.dependency_id not in task.dependencies:
                task.dependencies.append(mutation.dependency_id)

        elif mutation.op == "replace_assignee":
            task = candidate.tasks[mutation.task_id]
            if task.status is not TaskStatus.PENDING:
                raise GraphMutationRejected(
                    "只能替换尚未开始执行的 Task 执行者"
                )
            task.assignee = mutation.assignee

        elif mutation.op == "cancel_task":
            task = candidate.tasks[mutation.task_id]
            if task.status not in {
                TaskStatus.PENDING,
                TaskStatus.BLOCKED,
            }:
                raise GraphMutationRejected(
                    "正在执行、暂停或已经结束的 Task 不能通过 Graph mutation 直接取消"
                )
            task.status = TaskStatus.CANCELLED

        else:
            raise GraphMutationRejected(
                f"unsupported mutation: {mutation.op}"
            )

    validate_graph(list(candidate.tasks.values()), agents)
    candidate.revision = expected_revision + 1

    if not graph_store.compare_and_swap(
        graph_id=graph.graph_id,
        expected_revision=expected_revision,
        new_state=candidate,
    ):
        raise GraphRevisionConflict(
            "Graph mutation 提交时 revision 已变化"
        )

    return candidate
```

这里不能只校验 mutation 自己是否合法，还必须校验**应用之后的整张 Candidate Graph**：新增依赖可能制造 Cycle，替换执行者可能越过权限边界，取消节点以后可能让下游任务失去必要输入。只有整张候选图仍满足执行约束时，修改才可以成为新的真实状态。

这里还刻意禁止 mutation 直接改一个 `RUNNING` 或 `PAUSED` Task。因为这类节点已经关联真实的 `AgentExecutionState`，改变执行者或取消任务不能只改 Graph 里的一个字段；系统必须先通过执行控制器取消或终止对应的子执行，再根据结果更新 Task 状态。**Graph mutation 负责改任务结构，执行控制负责改正在发生的真实执行。** 两条路径不能混成一次普通 JSON 修改。

`replan_graph()` 因此不是“让模型重新写一份完整计划”，而是读取当前 Graph 快照和失败事实，让模型只提出受约束的 mutation，再经过上面的提交过程：

```python
def replan_graph(graph: TaskGraphState) -> TaskGraphState:
    failed_tasks = [
        task
        for task in graph.tasks.values()
        if task.status is TaskStatus.FAILED
    ]

    validation_errors: list[str] = []
    max_attempts = 2

    for _ in range(max_attempts):
        expected_revision = graph.revision
        mutations = planner.generate_mutations(
            graph=graph,
            failed_tasks=failed_tasks,
            validation_errors=validation_errors,
            allowed_operations={
                "add_task",
                "add_dependency",
                "replace_assignee",
                "cancel_task",
            },
        )

        if not mutations:
            break

        try:
            return apply_graph_mutations(
                graph=graph,
                mutations=mutations,
                expected_revision=expected_revision,
                agents=set(graph.allowed_agent_ids),
            )
        except GraphRevisionConflict:
            # Graph 已被其他执行者修改，旧 Proposal 失效；由上层重新读取最新状态。
            raise
        except (
            GraphValidationError,
            GraphMutationRejected,
        ) as exc:
            validation_errors.append(str(exc))

    mark_blocked_tasks(graph)
    graph.status = GraphStatus.ABORTED
    graph.error = ExecutionErrorInfo(
        code="graph_unrecoverable",
        message="任务失败后没有得到可执行的重新规划方案",
        detail={"validation_errors": validation_errors},
    )
    graph.revision += 1
    graph_store.save(graph)
    return graph
```

`planner.generate_mutations()` 对应模型规划边界：模型看到当前 Graph、失败节点、上一轮校验错误和允许的操作 Schema，返回结构化修改建议；真正改变系统状态的仍然是后面的 `apply_graph_mutations()`。示例中的两次规划只是说明“非法 Proposal 可以带着确定性校验错误再修正一次”，不是行业固定重试次数；生产系统可以按成本、任务重要性和总执行时限决定是否继续尝试。

如果提交期间发生 `GraphRevisionConflict`，则不能把它当成普通 Schema 错误继续修补旧 Proposal。此时说明 Planner 依据的 Graph 已经过期，应该重新读取最新 Graph 再规划，不能偷偷把 `expected_revision` 改成当前值后继续提交旧 mutation。

## 3.7 长任务中的 State、Artifact 与恢复

任务图一旦跨越多个 Agent 和较长时间，Conversation 就不能代表整个任务状态。第三部分已经区分了模型消息、状态和上下文；在这里继续沿用同样边界：Graph 保存任务结构，Task Status 保存推进位置，Artifact 保存可复用结果，模型消息只服务某个 Agent 的一次具体执行。

例如任务计划、设计方案、代码修改或测试报告，都应该有独立的 Artifact 引用。下游 Agent 通过 `input_refs` 读取这些产物，而不是依赖上游 Agent 的完整模型消息历史。这样不仅减少 Context 复制，也使任务在进程重启后仍然能够恢复依赖关系。

恢复时系统真正需要回答的是：当前 Graph 是什么；哪些 Task 已经成功；哪些 Task 仍然 Pending；是否存在上次进程退出时处于 Running 的任务；对应 Artifact 是否已经产生；某个有副作用的动作是否已经真实执行。恢复完成后重新计算 Ready Tasks，就可以继续推进，而不需要把所有历史消息重新塞进一个主模型并要求它“回忆我们做到哪里”。

长任务因此需要持久状态和检查点，但这些能力不是为了无限保存一切。持久化的对象应该服务恢复：**如果一个数据在进程丢失以后会让系统无法判断任务是否已经做过、结果在哪里或下一步能否执行，它才属于需要可靠保存的执行状态。** LangGraph 的 Persistence 机制同样通过 Checkpoint 保存图状态，并利用已持久化的节点结果进行故障恢复。[4](#ref-4)

Graph 恢复不能只看 Task 自己的 `status`，还要沿 `execution_id` 向下核对真实的 Agent 执行状态。一个最小恢复过程可以这样写：

```python
def recover_graph(graph_id: str) -> TaskGraphState:
    graph = graph_store.load(graph_id)
    if graph is None:
        raise ValueError(f"找不到 Task Graph: {graph_id}")

    for task in graph.tasks.values():
        if task.execution_id is None:
            continue

        if task.status not in {
            TaskStatus.RUNNING,
            TaskStatus.PAUSED,
        }:
            continue

        execution = state_store.load(task.execution_id)

        if execution is None:
            task.status = TaskStatus.FAILED
            task.error = ExecutionErrorInfo(
                code="missing_execution_state",
                message="找不到 Task 对应的 Agent 执行状态",
            )
            continue

        if execution.status is ExecutionStatus.COMPLETED:
            task.status = TaskStatus.SUCCEEDED
            task.output_refs = persist_task_output(
                task.id,
                execution.final_output,
            )
            task.error = None

        elif execution.status is ExecutionStatus.PAUSED:
            task.status = TaskStatus.PAUSED

        elif execution.status is ExecutionStatus.ABORTED:
            task.status = TaskStatus.FAILED
            task.error = execution.error

        elif execution.status is ExecutionStatus.RUNNING:
            if execution_lease.is_alive(execution.execution_id):
                task.status = TaskStatus.RUNNING
            else:
                # 原执行进程已失效，从持久化检查点继续。
                recovered = run_agent(execution)

                if recovered.status is ExecutionStatus.COMPLETED:
                    task.status = TaskStatus.SUCCEEDED
                    task.output_refs = persist_task_output(
                        task.id,
                        recovered.final_output,
                    )
                elif recovered.status is ExecutionStatus.PAUSED:
                    task.status = TaskStatus.PAUSED
                else:
                    task.status = TaskStatus.FAILED
                    task.error = recovered.error

    ready_tasks = get_ready_tasks(list(graph.tasks.values()))

    if ready_tasks:
        graph.status = GraphStatus.RUNNING
    elif any(
        task.status is TaskStatus.PAUSED
        for task in graph.tasks.values()
    ):
        graph.status = GraphStatus.PAUSED
    elif all(
        task.status in {
            TaskStatus.SUCCEEDED,
            TaskStatus.CANCELLED,
        }
        for task in graph.tasks.values()
    ):
        graph.status = GraphStatus.COMPLETED
    else:
        graph.status = GraphStatus.RUNNING

    graph.revision += 1
    graph_store.save(graph)
    return graph
```

这里的 `execution_lease` 用来区分“数据库里写着 RUNNING”与“真的还有一个 Worker 正在执行”。在分布式执行环境里，仅凭状态字段不能判断进程是否存活；通常需要租约、心跳或任务队列自身的执行所有权机制，避免恢复进程和原 Worker 同时继续同一个 Task。

如果租约已经失效，Graph Recovery 可以继续调用第一章的 `run_agent(execution)` 从检查点恢复。这个动作是否安全，继续依赖第一章已经建立的 Tool 幂等与执行日志：Graph 层不重新解决“外部 Tool 到底执行过没有”，而是把这个问题交给下层 Agent Execution Recovery 处理。

因此恢复链路最终是：`Task Graph Recovery → Task Recovery → Agent Execution Recovery → Tool Execution Recovery`。上层只根据下层恢复结果更新自己的状态，而不是把全部历史重新交给主智能体，让模型猜测系统做到哪里。

如果暂停来自某个 Task 内部的人工审批，恢复入口应该先恢复那次 Agent 执行，再把结果映射回 Task，最后重新交给 Scheduler：

```python
def resume_graph_task(
    graph_id: str,
    task_id: str,
    decisions: list[ApprovalDecision],
) -> TaskGraphState:
    graph = graph_store.load(graph_id)
    if graph is None:
        raise ValueError(f"找不到 Task Graph: {graph_id}")

    if graph.status in {
        GraphStatus.COMPLETED,
        GraphStatus.ABORTED,
    }:
        raise ValueError("已经结束的 Task Graph 不能直接恢复")

    task = graph.tasks[task_id]
    if (
        task.status is not TaskStatus.PAUSED
        or task.execution_id is None
    ):
        raise ValueError("目标 Task 当前不是可恢复的暂停状态")

    execution = resume_agent(
        task.execution_id,
        decisions,
    )

    if execution.status is ExecutionStatus.COMPLETED:
        task.status = TaskStatus.SUCCEEDED
        task.output_refs = persist_task_output(
            task.id,
            execution.final_output,
        )
        task.error = None

    elif execution.status is ExecutionStatus.PAUSED:
        task.status = TaskStatus.PAUSED

    else:
        task.status = TaskStatus.FAILED
        task.error = execution.error

    graph.status = GraphStatus.RUNNING
    graph.revision += 1
    graph_store.save(graph)
    return execute_graph(graph)
```

这里 Graph 自己不处理审批明细。审批数据仍然属于第一章的 `AgentExecutionState.pending_actions`；Graph 只知道“这个 Task 正在等待”和“恢复以后它变成成功、继续暂停还是失败”。这正是分层状态设计的价值。

从状态迁移看，Task Graph 的主路径可以收敛为：

| 当前状态 | 事件 | 下一状态 |
| --- | --- | --- |
| `RUNNING` | 仍存在 Ready Task | `RUNNING`，继续调度 |
| `RUNNING` | 没有 Ready Task，但至少一个 Task 为 `PAUSED` | `PAUSED`，等待外部输入 |
| `PAUSED` | 暂停 Task 恢复后出现新的 Ready Task | `RUNNING` |
| `RUNNING` | 全部 Task 成功或被合法取消 | `COMPLETED` |
| `RUNNING` | Task 失败且没有可行 Replan，或调度器进入非法停滞 | `ABORTED` |
| `COMPLETED` / `ABORTED` | 恢复请求 | 拒绝；终态不能原地重新激活 |

## 3.8 动态任务图的职责边界

动态 Task Graph 是从 Orchestrator–Worker 继续演进出来的工程结构，但不应该被描述成一种已经统一标准化的“第三种经典 多智能体 范式”。Anthropic 的 Orchestrator–Worker 已经允许 Orchestrator 动态产生子任务，LangGraph 的 `Send` 也支持在执行过程中产生数量事先未知的 Worker；这里进一步增加的，是把这些动态子任务显式保存成具有依赖、状态和执行者的长期任务图。[1](#ref-1) [2](#ref-2)。

这里还必须区分本章的 **Task Graph** 和 LangGraph、工作流引擎里的 **Execution Graph**。本章 Task Graph 是运行过程中产生的一份任务数据：节点表示任务，边表示任务依赖，系统可以新增任务、修改依赖并长期持久化。LangGraph 的 Graph API 则主要由开发者定义节点、边和状态转换规则；`Send` 可以在既有执行图中动态产生 Worker 输入，但这不等于模型正在任意重写框架本身的拓扑。[1](#ref-1) [3](#ref-3)

因此，本章方法可以运行在 LangGraph、自研 Scheduler 或其他持久化执行系统之上。框架提供执行、持久化和恢复能力，Task Graph 则是业务层真正需要推进的数据对象。不要把“动态生成 Task Graph”误解成“让模型动态修改框架代码或任意重写执行引擎拓扑”。

这类系统最容易走向两个极端。一个极端是所有事情都让主智能体决定，连 Ready Task、依赖是否满足和重试次数都交给模型；另一个极端则是把整个任务提前写成固定 Workflow，失去主智能体根据运行时信息动态拆解的价值。更合理的边界是：模型负责目标理解、任务拆解、Agent 选择和必要的重新规划；程序负责 Schema、Dependency、Status、Validation、Scheduling、Permission 和 Recovery。

最终，整部分的三个层次可以用控制权来理解。ReAct 中，一个 Agent 在自己的执行范围内持续决定下一步；Orchestrator–Worker 中，主智能体保留整体控制并调用多个局部 Worker；Handoff 中，控制权可以从当前 Agent 转移给另一个 Agent；动态任务图中，主智能体进一步生成任务结构，但 Graph 的合法性和推进由系统保持确定性。

因此可以得到一个稳定的工程原则：**模型负责需要判断的不确定部分，系统负责已经能够明确表达的确定部分。多智能体设计的重点不是增加 Agent 数量，而是把控制权、上下文、任务状态和产物放到正确的所有者手里。**

### 参考资料

1. <a id="ref-1"></a>[LangGraph, Workflows and agents — Orchestrator-worker](https://docs.langchain.com/oss/python/langgraph/workflows-agents)
2. <a id="ref-2"></a>[Anthropic, Building Effective Agents — Orchestrator-workers](https://www.anthropic.com/engineering/building-effective-agents)
3. <a id="ref-3"></a>[LangGraph, Graph API — Send](https://docs.langchain.com/oss/python/langgraph/graph-api)
4. <a id="ref-4"></a>[LangGraph, Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
5. <a id="ref-5"></a>[LangGraph, Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
