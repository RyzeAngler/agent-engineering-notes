# 第一章 ReAct：单智能体的自主执行范式

## 1.1 从模型调用到自主执行

一个普通的大语言模型调用只有一次输入和一次输出。即使加入工具调用，如果程序只是让模型调用一次 Tool，再立即根据结果生成最终回答，本质上仍然是一段固定的调用流程。当系统允许模型根据刚刚得到的工具结果再次判断下一步，并持续重复这个过程时，单次模型调用才开始演化成能够自主推进任务的执行循环。

判断一个任务是否需要这种自主执行，关键不是“任务有几步”，而是**下一步是否能够在任务开始前被完整确定**。如果下一步依赖刚刚查询到的事实，那么执行过程天然需要形成循环。例如旅行规划智能体原本准备安排“东京 → 富士山 → 京都”，查询交通后发现目标日期没有合适班次，模型就需要重新判断是调整日期、改变路线，还是放弃这个目的地。故障排查、代码分析和资料研究也是同一种结构：新的结果会改变下一步行动。

因此，单体智能体的核心不是“拥有很多 Tool”，而是拥有一个能够持续推进的执行循环。模型在每一轮根据当前输入决定下一步；如果需要行动，就产生工具调用；程序执行以后得到工具结果，再把结果交给模型进行下一轮判断。只有当模型不再需要继续行动，或者系统触发终止条件，本次执行才结束。

## 1.2 ReAct 的基本执行范式

ReAct 在 2022 年提出的核心思想，是把推理（reasoning）与行动（acting）放在同一条交替执行轨迹中：模型根据当前信息形成判断，采取行动，获得行动结果，再利用新结果调整后续判断。[1](#ref-1) 对 Agent 工程来说，我更关注的不是论文里的固定文本格式，而是这条循环关系：`推理 → 行动 → 观察结果 → 再推理 → ...`。

这里需要区分概念层和现代工程实现。ReAct 中的行动（Action）与观察结果（Observation）描述的是执行过程；在今天基于工具调用的智能体里，代码实际处理的通常是模型发出的工具调用、程序执行动作以及返回的工具结果。因此更接近真实系统的链路是：`LLM → 工具调用 → 工具执行 → 工具结果 → LLM`。工具结果在 ReAct 语义中承担 Observation 的作用，但系统并不需要为了对应这个概念，再额外设计一个名为 `Observation` 的工程对象。

ReAct 也不等于要求模型把完整思维链以 `Thought:` 的形式输出。当前模型可以在内部完成推理，真正需要被程序稳定消费的是模型请求了什么动作、程序执行得到了什么结果，以及下一轮模型调用需要延续哪些消息。ReAct 的价值在于**行动结果能够进入下一轮判断并改变后续行为**，而不是暴露推理文本。

这种 ReAct 风格的 Agent 执行循环，也经常成为多智能体系统中的基本执行单元。无论 Orchestrator 还是 Worker，都可以拥有自己的模型、指令和 Tool，并在各自的执行范围内根据工具结果持续推进任务。不同 SDK 不一定都把这种机制命名为 ReAct，但“模型判断 → 调用能力 → 获得结果 → 再判断”的循环已经成为使用 Tool 的 Agent 的常见执行结构。多智能体增加的是智能体之间的控制关系，而不是替代单个智能体内部的执行循环。[2](#ref-2) [3](#ref-3)

## 1.3 ReAct 执行循环的工程实现

把 ReAct 映射到现代工具调用后，一个最小执行循环并不复杂。下面只保留本章真正需要的对象；Tool 的定义、参数结构、工具结果的数据设计和上下文裁剪沿用前两部分已有设计，不在这里重复展开。代码中的 `runtime` 表示 **Agent 执行引擎（Runtime）**：它负责驱动执行循环、调度客户端 Tool，并落实本次执行过程中的系统约束。`AgentExecutionState.agent_id` 用来从 `agent_registry` 中重新加载本次执行对应的 Agent 定义；单体场景可以一直使用默认 Agent，但进入后续 Worker 和 Handoff 后，这个字段会成为恢复正确模型、指令和 Tool 集合的必要状态。`response.is_final` 和 `response.stop_reason` 则是模型适配层提供的统一语义，用来屏蔽不同模型服务对结束原因和响应结构的差异。

```python
from dataclasses import dataclass, field
from enum import Enum
from typing import Any


class ExecutionStatus(str, Enum):
    RUNNING = "running"
    PAUSED = "paused"
    COMPLETED = "completed"   # 正常终止
    ABORTED = "aborted"       # 异常终止


@dataclass
class ToolCall:
    id: str
    name: str
    arguments: dict[str, Any]


@dataclass
class ToolResult:
    tool_call_id: str
    content: Any
    ok: bool = True
    error_code: str | None = None


@dataclass
class PendingAction:
    tool_call_id: str
    tool_name: str
    arguments: dict[str, Any]
    reason: str
    prompt: str


@dataclass
class ExecutionErrorInfo:
    code: str
    message: str
    detail: dict[str, Any] = field(default_factory=dict)


@dataclass
class AgentExecutionState:
    execution_id: str
    messages: list[dict]
    agent_id: str = "default"
    status: ExecutionStatus = ExecutionStatus.RUNNING
    pending_actions: list[PendingAction] = field(default_factory=list)
    final_output: str | None = None
    error: ExecutionErrorInfo | None = None
    version: int = 1


class AgentExecutionError(RuntimeError):
    code = "agent_execution_error"

    def __init__(self, message: str, **detail: Any):
        super().__init__(message)
        self.detail = detail

    def to_info(self) -> ExecutionErrorInfo:
        return ExecutionErrorInfo(
            code=self.code,
            message=str(self),
            detail=self.detail,
        )


class ExecutionCancelled(AgentExecutionError):
    code = "execution_cancelled"


class ExecutionDeadlineExceeded(AgentExecutionError):
    code = "execution_deadline_exceeded"


class BudgetExceeded(AgentExecutionError):
    code = "budget_exceeded"


class ModelProtocolError(AgentExecutionError):
    code = "model_protocol_error"


class SafetyPolicyViolation(AgentExecutionError):
    code = "safety_policy_violation"


class StateCorrupted(AgentExecutionError):
    code = "state_corrupted"


class ModelUnavailable(AgentExecutionError):
    code = "model_unavailable"


class AgentDefinitionNotFound(AgentExecutionError):
    code = "agent_definition_not_found"


class NoProgressDetected(AgentExecutionError):
    code = "no_progress_detected"


class ModelTemporaryError(RuntimeError):
    """模型服务的短暂网络、限流或 5xx 错误。"""


class ToolExecutionError(RuntimeError):
    """Tool 调用失败，但不代表整个 Agent 必须终止。"""


class ToolTemporaryError(ToolExecutionError):
    pass


class ToolTimeout(ToolExecutionError):
    pass


class ToolInputError(ToolExecutionError):
    pass


class ToolPermissionDenied(ToolExecutionError):
    pass


def run_agent(state: AgentExecutionState) -> AgentExecutionState:
    state.status = ExecutionStatus.RUNNING
    state_store.save(state)

    try:
        while True:
            ensure_execution_can_continue(state, runtime.control)

            response = call_model_with_policy(
                state.agent_id,
                state.messages,
            )
            state.messages.append(response.to_message())

            if response.is_final:
                state.status = ExecutionStatus.COMPLETED
                state.final_output = response.content
                state_store.save(state)
                return state

            if not response.tool_calls:
                raise ModelProtocolError(
                    "模型既没有产生最终输出，也没有产生可执行的工具调用",
                    stop_reason=response.stop_reason,
                )

            for call in response.tool_calls:
                permission = runtime.check_action(
                    state.agent_id,
                    call,
                )

                if permission.requires_approval:
                    state.pending_actions.append(
                        PendingAction(
                            tool_call_id=call.id,
                            tool_name=call.name,
                            arguments=call.arguments,
                            reason="approval_required",
                            prompt=permission.prompt,
                        )
                    )
                    continue

                if permission.denied:
                    result = ToolResult(
                        tool_call_id=call.id,
                        ok=False,
                        error_code="permission_denied",
                        content=permission.reason,
                    )
                else:
                    result = execute_tool_with_policy(call)

                state.messages.append({
                    "role": "tool",
                    "tool_call_id": call.id,
                    "content": result.content,
                })

            if state.pending_actions:
                state.status = ExecutionStatus.PAUSED
                state_store.save(state)
                return state

            state_store.save(state)

    except AgentExecutionError as exc:
        state.status = ExecutionStatus.ABORTED
        state.error = exc.to_info()
        state_store.save(state)
        return state
```

这里第一次显式引入了 `AgentExecutionState`。它不是长期记忆，也不是业务产物，而是**恢复本次智能体执行所需要的检查点状态**。`messages` 保存已经发生的模型与 Tool 协议历史；`agent_id` 标识当前这次执行使用哪一个 Agent 定义，使恢复后仍能重新加载同一套模型、指令和 Tool 集合；`status` 表示当前执行是在运行、暂停，还是已经正常 / 异常终止；`pending_actions` 保存已经由模型提出、但因为等待审批等外部条件还没有执行的工具调用；`final_output` 和 `error` 分别记录两种终止结果；`version` 用于状态长期保存后校验代码、Prompt 或 Tool 定义是否仍然兼容。OpenAI Agents SDK 当前的 `RunState` 同样会序列化模型响应、生成项、审批状态和上下文，以便暂停后恢复；LangGraph 则通过检查点保存执行状态，并从同一个执行标识恢复。[8](#ref-8) [9](#ref-9) [10](#ref-10)

生产实现通常还会在执行状态中保存 Token / 费用使用量、当前模型或 Agent、模型服务侧的会话标识、链路追踪信息以及 Agent 定义版本。这里没有把它们全部塞进最小对象，是因为它们不改变暂停与恢复的核心机制：**只要某个数据在进程退出后丢失，就会导致系统不知道已经执行到哪里、哪些 Tool 已经执行、还有什么动作在等待，那么它就属于需要持久化的执行状态。**

模型调用本身也有可恢复失败和终止性失败。短暂限流、网络抖动或服务端 5xx 更适合在模型适配层做有限重试；重试耗尽后，才把它升级为本次智能体执行无法继续的 `ModelUnavailable`。这样 Agent 执行循环 不需要理解每一种 HTTP 错误，但也不会把底层故障悄悄吞掉。

```python
def call_model_with_policy(
    agent_id: str,
    messages: list[dict],
):
    agent = agent_registry.get(agent_id)
    if agent is None:
        raise AgentDefinitionNotFound(
            "找不到当前执行对应的 Agent 定义",
            agent_id=agent_id,
        )

    max_attempts = 3

    for attempt in range(1, max_attempts + 1):
        try:
            return model_adapter.chat(
                model=agent.model,
                instructions=agent.instructions,
                tools=agent.tools,
                messages=messages,
            )
        except ModelTemporaryError as exc:
            if attempt < max_attempts:
                continue

            raise ModelUnavailable(
                "模型服务连续重试后仍不可用",
                attempts=max_attempts,
                exception_type=type(exc).__name__,
            ) from exc
```

这里的重试次数同样只是示例。真正的重试策略应该根据模型服务的错误类型、幂等性、退避时间和整体执行时限决定；关键边界是：**可恢复的底层故障先在对应执行层处理，只有恢复失败后才升级成整个 Agent 的终止性异常。**

Tool 层的失败策略也不能只藏在 `execute_tool_with_policy()` 这个函数名里。一个可以落地的最小实现如下：

```python
def execute_tool_with_policy(call: ToolCall) -> ToolResult:
    max_attempts = 3

    for attempt in range(1, max_attempts + 1):
        try:
            return runtime.invoke_tool(call)

        except (ToolTemporaryError, ToolTimeout) as exc:
            if attempt < max_attempts:
                continue

            error_code = (
                "tool_timeout"
                if isinstance(exc, ToolTimeout)
                else "tool_temporarily_unavailable"
            )
            return ToolResult(
                tool_call_id=call.id,
                ok=False,
                error_code=error_code,
                content=f"{call.name} 暂时无法完成调用：{exc}",
            )

        except ToolInputError as exc:
            return ToolResult(
                tool_call_id=call.id,
                ok=False,
                error_code="invalid_tool_input",
                content=f"Tool 参数无法执行：{exc}",
            )

        except ToolPermissionDenied as exc:
            return ToolResult(
                tool_call_id=call.id,
                ok=False,
                error_code="permission_denied",
                content=f"当前动作没有执行权限：{exc}",
            )

        except Exception as exc:
            # 未知程序异常不直接暴露给模型，也不假装成可恢复的业务失败。
            raise AgentExecutionError(
                "Tool 执行出现未分类的程序异常",
                tool_name=call.name,
                exception_type=type(exc).__name__,
            ) from exc
```

这里的重点不是规定所有 Tool 都必须重试三次，而是建立稳定的处理边界。短暂网络错误和超时可以由执行层按照 Tool 自身策略做有限重试；参数错误、没有权限或业务查询失败如果仍然能帮助模型调整下一步，就转成带 `error_code` 的 工具结果；没有被系统识别和分类的程序异常则不应该伪装成普通 工具结果，而应升级到执行层，由上层记录、告警并决定是否异常终止。OpenAI Agents SDK 当前也明确区分“超时作为模型可见结果”和“超时直接抛异常导致执行失败”两种策略。[6](#ref-6)

这里的 `response.is_final` 是统一抽象，不是要求所有模型服务都提供同名字段。不同模型服务对“最终输出、工具调用、输出截断、协议错误”等状态有自己的表达方式，模型适配层需要先把这些差异归一，再交给 Agent 执行循环 判断。这样正常终止判断就不再是简单的“没有 工具调用”，而是“当前响应已经被确认是最终输出”；如果既没有可执行动作，也不是合法的最终输出，就应该进入异常处理。OpenAI Agents SDK 的 Runner 同样先判断模型输出是否可以被分类为 Final Output，再决定结束还是继续循环。[2](#ref-2)

Tool 执行失败也不应该默认升级为 `AgentExecutionError`。执行引擎首先判断失败属于哪一类：短暂的网络或服务错误可以在执行层重试；“没有查询到结果”“目标资源不存在”或重试后仍可调整方案的失败，可以表示成带错误状态的 工具结果 返回模型；只有失败已经使本次执行无法继续时，才进入异常终止。OpenAI Agents SDK 和 Claude 的工具调用机制都提供了把 Tool 错误作为模型可见结果返回的处理方式。[4](#ref-4) [6](#ref-6)

一次模型响应还可能产生多个 工具调用，但“模型一次产生多个调用”不等于“程序应该无条件并行执行”。是否并行属于执行策略：彼此没有数据依赖、写冲突和副作用竞争的调用可以并行；会修改同一状态、文件或外部资源的调用更适合串行执行，或者先建立明确的隔离边界。无论采用哪种策略，返回时都必须保持 `tool_call_id → tool_result` 的对应关系。Claude Agent SDK 也会根据 Tool 是否只读来区分并行与顺序执行。[5](#ref-5)

还需要区分 **客户端 Tool** 和 **模型服务托管的 Tool**。客户端 Tool 由 Agent 执行引擎在本地或业务服务中校验和执行；搜索、代码执行等托管能力也可能直接由模型服务端完成。执行位置可以不同，但对 ReAct 来说关系没有变化：Action 产生新的执行结果，这个结果进入后续判断。[4](#ref-4)

这里不需要再为 Observation 设计额外的工程对象。对于客户端 Tool，执行引擎把 工具结果 按模型协议写回下一轮输入；对于服务端 Tool，模型适配层读取模型服务返回的工具结果并纳入后续上下文。从 ReAct 的概念层看，这些执行反馈都处在 Observation 的位置。

工具结果 同时也是外部信息进入模型上下文的重要入口。来自网页、邮件、用户文件或第三方 API 的内容即使已经成为 工具结果，也仍然是**不可信外部数据**，不能因为进入了上下文就被当作系统指令。工程上应该保留结果的来源和 Tool 边界，并由更高优先级的系统指令、权限和安全策略约束模型如何使用这些内容。[4](#ref-4)

## 1.4 ReAct Loop 中的职责划分

单体智能体能自主决定下一步，但这不意味着模型应该拥有整个运行系统的控制权。

一个重要的工程边界，是把开放语义判断留给模型，把能够确定执行的约束留在程序中。模型负责判断当前应该做什么，例如下一步查询哪个信息、是否需要继续验证、现有结果是否足以形成结论。Tool 负责提供一个具体能力。**Agent 执行引擎**负责驱动模型和 Tool 之间的循环，对客户端 Tool 进行校验、调度和执行，并处理调用超时、取消、预算和安全约束。对于模型服务托管的 Tool，具体动作可能发生在模型服务侧，但执行引擎仍然需要正确处理返回状态和整个 Agent 的生命周期。

| 对象 | 主要职责 | 不应承担的职责 |
| --- | --- | --- |
| LLM | 理解目标、判断下一步、选择动作 | 绕过权限、修改系统预算、直接执行真实 Tool |
| Tool | 提供明确能力并返回执行结果 | 决定整个任务下一步如何推进 |
| Agent 执行引擎（Runtime） | 驱动 Loop、调度客户端 Tool、处理生命周期和系统约束 | 替代模型处理开放语义判断 |
| Context Builder | 按当前运行状态构造本轮模型输入 | 负责多智能体调度 |

无论采用 LangGraph 还是其他 Agent 框架，真正需要稳定下来的都是模型调用、Tool Execution、同步 / 异步执行、取消、异常和追踪这些跨业务都会出现的执行语义。框架可以更换，但模型决策与程序执行之间的职责边界不能混在一起。

例如 Tool 是否允许执行，不应该靠 Prompt 中一句“请不要执行危险操作”来保证。模型可以表达调用意图，执行引擎仍然需要基于 Tool Registry、权限和当前任务状态做真实校验。但权限校验并不只有“允许”和“终止”两种结果：某个动作可以被直接允许，也可以被拒绝并把拒绝原因作为 工具结果 返回模型，还可以因为需要人工审批而暂停执行；只有安全策略明确要求整个任务停止时，才进入异常终止。Claude Agent SDK 会把被拒绝的 Tool 结果返回模型继续处理，OpenAI Agents SDK 则提供了暂停、审批和恢复的人工审批流程。[5](#ref-5) [7](#ref-7)

## 1.5 ReAct 的结束、失败与边界

ReAct Loop 已经结束时，终止语义仍然可以收敛为两类：**正常终止**和**异常终止**。正常终止发生在模型响应被确认是 Final Output，当前执行已经没有新的 Action 需要继续；异常终止则发生在执行引擎确认本次执行已经无法继续。这里判断的是“执行是否已经结束”，而不是简单检查模型有没有产生 工具调用。OpenAI Agents SDK 的 Runner 也会先分类模型输出是否属于 Final Output，再决定结束或继续循环。[2](#ref-2)

但模型产生 Final Output，只代表模型认为当前任务已经可以结束，并不自动等于业务目标一定成功。比如旅行规划智能体已经生成行程，但业务层仍可能发现总预算超过限制；编码智能体已经给出“修改完成”，自动测试却仍然失败。是否需要这类确定性验证，取决于具体业务，而不是 ReAct 本身能够保证。

除了“继续”和“结束”，生产系统还需要处理一种容易被混淆的状态：**暂停**。例如某个 Tool 具有外部副作用，需要人工确认以后才能执行，系统不能一边等待用户一边让进程永久占住执行线程，更不能把当前 Context 只留在内存里。正确的做法是把 `AgentExecutionState.status` 改成 `PAUSED`，把尚未执行的 工具调用 写入 `pending_actions`，持久化整份执行状态，然后结束当前这次函数调用。此时 Agent 没有终止；它只是从“正在运行”变成了“有状态地等待外部输入”。OpenAI Agents SDK 当前把 `RunState` 作为可持久化的暂停 / 恢复边界，LangGraph 的 `interrupt()` 也会先写检查点（Checkpoint），再等待使用同一个执行标识恢复。[7](#ref-7) [8](#ref-8) [9](#ref-9) [10](#ref-10)

因此，`execution_id` 不是普通日志 ID，而是恢复入口。恢复请求到来时，系统必须先按这个 ID 取回原来的状态，确认它确实处于 `PAUSED`，再把用户对待执行动作的决定补回去。一个最小恢复实现可以这样写：

```python
from dataclasses import dataclass


class InvalidResumeRequest(RuntimeError):
    """恢复请求本身不合法，但不意味着已暂停的 Agent 应被异常终止。"""


@dataclass
class ApprovalDecision:
    tool_call_id: str
    approved: bool
    reason: str | None = None


def resume_agent(
    execution_id: str,
    decisions: list[ApprovalDecision],
) -> AgentExecutionState:
    state = state_store.load(execution_id)

    if state is None:
        raise InvalidResumeRequest("找不到对应的执行状态")

    if state.status is not ExecutionStatus.PAUSED:
        raise InvalidResumeRequest(
            f"当前状态为 {state.status}，不能执行恢复操作"
        )

    # 必须在重新执行任何待处理动作之前验证检查点版本。
    if state.version != CURRENT_STATE_VERSION:
        error = StateCorrupted(
            "执行状态版本与当前代码不兼容",
            state_version=state.version,
            current_version=CURRENT_STATE_VERSION,
        )
        state.status = ExecutionStatus.ABORTED
        state.error = error.to_info()
        state_store.save(state)
        return state

    decision_map = {
        decision.tool_call_id: decision
        for decision in decisions
    }
    pending_ids = {
        pending.tool_call_id
        for pending in state.pending_actions
    }
    unknown_ids = set(decision_map) - pending_ids
    if unknown_ids:
        raise InvalidResumeRequest(
            f"恢复请求包含未知的 工具调用：{sorted(unknown_ids)}"
        )

    unresolved: list[PendingAction] = []

    try:
        for pending in state.pending_actions:
            decision = decision_map.get(pending.tool_call_id)
            if decision is None:
                unresolved.append(pending)
                continue

            call = ToolCall(
                id=pending.tool_call_id,
                name=pending.tool_name,
                arguments=pending.arguments,
            )

            if decision.approved:
                # 人工批准不等于绕过系统权限；执行层仍要重新校验。
                permission = runtime.check_action(
                    state.agent_id,
                    call,
                )
                if permission.denied:
                    result = ToolResult(
                        tool_call_id=call.id,
                        ok=False,
                        error_code="permission_denied",
                        content=permission.reason,
                    )
                else:
                    result = execute_tool_with_policy(call)
            else:
                result = ToolResult(
                    tool_call_id=call.id,
                    ok=False,
                    error_code="approval_rejected",
                    content=decision.reason or "用户拒绝执行该动作",
                )

            state.messages.append({
                "role": "tool",
                "tool_call_id": call.id,
                "content": result.content,
            })

    except AgentExecutionError as exc:
        state.status = ExecutionStatus.ABORTED
        state.error = exc.to_info()
        state_store.save(state)
        return state

    state.pending_actions = unresolved

    if state.pending_actions:
        # 仍有待处理动作时继续保持暂停，不重新调用模型。
        state_store.save(state)
        return state

    state.status = ExecutionStatus.RUNNING
    state_store.save(state)
    return run_agent(state)
```

这段代码里有两个容易被忽略的细节。第一，**恢复不是重新开始任务**。已完成的模型响应和 工具结果 已经保存在 `messages` 中，待审批动作也有稳定的 `tool_call_id`，恢复只处理尚未完成的动作，然后从新的上下文状态继续 Loop。第二，拒绝审批通常也需要形成一个 工具结果 返回模型，因为“这个动作被用户拒绝了”本身就是新的 Observation，模型仍然可能选择一个不需要该权限的替代方案。Claude Agent SDK 当前同样会把拒绝原因返回给模型，使其有机会调整后续动作。[11](#ref-11)

这里还必须区分**暂停恢复**和**崩溃恢复**。上面的 `AgentExecutionState` 足以说明“等待审批后从哪里继续”，但它本身并不能保证有副作用的 Tool 在进程崩溃后只执行一次。考虑下面这个时间窗口：程序调用“创建订单”，外部系统已经成功创建订单，但本地进程在 `state_store.save()` 之前崩溃。恢复以后，如果系统只看旧检查点，就无法知道订单到底有没有创建成功，盲目重试可能生成第二张订单。

因此，对支付、创建资源、发送消息、写文件等有副作用的动作，需要额外考虑**幂等性和 Tool 执行日志**。常见做法是以 `execution_id + tool_call_id` 形成稳定的幂等键；目标系统支持幂等键时，把它随请求一起提交。执行侧同时持久化 Tool 的执行状态，使恢复逻辑先查询旧记录，而不是直接再次调用外部系统。例如：

```python
from dataclasses import dataclass
from enum import Enum


class ToolExecutionStatus(str, Enum):
    STARTED = "started"
    SUCCEEDED = "succeeded"


@dataclass
class ToolExecutionRecord:
    key: str
    status: ToolExecutionStatus
    result: ToolResult | None = None


def invoke_side_effect_tool(
    state: AgentExecutionState,
    call: ToolCall,
) -> ToolResult:
    key = f"{state.execution_id}:{call.id}"
    record = tool_execution_store.load(key)

    if record and record.status is ToolExecutionStatus.SUCCEEDED:
        return record.result

    if record and record.status is ToolExecutionStatus.STARTED:
        # 上一次调用可能已经在外部系统成功，不能盲目再执行。
        raise AgentExecutionError(
            "Tool 上一次执行结果不确定，需要先核对外部状态",
            tool_name=call.name,
            tool_call_id=call.id,
        )

    tool_execution_store.save(
        ToolExecutionRecord(
            key=key,
            status=ToolExecutionStatus.STARTED,
        )
    )

    result = runtime.invoke_tool(
        call,
        idempotency_key=key,
    )

    tool_execution_store.save(
        ToolExecutionRecord(
            key=key,
            status=ToolExecutionStatus.SUCCEEDED,
            result=result,
        )
    )
    return result
```

因此，前面的 `execute_tool_with_policy()` 主要用于说明错误分层；对于有副作用的 Tool，真正的执行入口还需要叠加这类幂等控制或执行日志。这段代码仍然不能凭空制造“严格只执行一次”。如果外部系统不支持幂等键，进程又恰好在外部操作成功、本地记录成功之前崩溃，系统仍然可能处于结果未知状态。此时安全做法是先查询外部系统确认结果，或者使用业务事务、补偿动作和人工核对，而不是自动重复执行。LangGraph 的中断与持久执行文档也明确要求有副作用的操作具备幂等性，或者把副作用放进能够可靠检查点化的任务单元中。[9](#ref-9)

如果暂停可能持续几小时甚至几天，状态还必须考虑版本兼容。模型、Prompt、Tool Schema 或 Agent 定义都可能在暂停期间发生变化，因此生产系统通常需要和检查点一起保存版本号；恢复时如果当前代码已经无法解释旧状态，应该显式拒绝恢复或走迁移逻辑，而不是拿一份旧 工具调用 直接在新代码上执行。OpenAI Agents SDK 的长期审批文档也建议为待处理状态保存 Agent / SDK 版本标记。[7](#ref-7)

暂停以后还有一个容易漏掉的生命周期问题：此时 `run_agent()` 已经返回，后台并不存在一个 `while True` 在等待下一轮检查。因此，如果用户在等待审批期间取消任务，不能指望 `ensure_execution_can_continue()` 以后再发现取消；执行控制器必须能够直接终止持久化的暂停状态。例如：

```python
def abort_execution(
    execution_id: str,
    error: AgentExecutionError,
) -> AgentExecutionState:
    state = state_store.load(execution_id)

    if state is None:
        raise InvalidResumeRequest("找不到对应的执行状态")

    if state.status in {
        ExecutionStatus.COMPLETED,
        ExecutionStatus.ABORTED,
    }:
        return state

    state.status = ExecutionStatus.ABORTED
    state.error = error.to_info()
    # pending_actions 保留下来用于审计，不再允许执行。
    state_store.save(state)
    return state


def cancel_execution(execution_id: str) -> AgentExecutionState:
    return abort_execution(
        execution_id,
        ExecutionCancelled("用户取消了本次执行"),
    )
```

这样 `RUNNING` 状态可以在 Loop 内通过执行检查发现取消，`PAUSED` 状态则可以由外部控制接口直接进入 `ABORTED`。两条路径最终落到同一种终止状态，但触发位置不同。

异常终止也必须在代码中有明确入口。前面的 `run_agent()` 每一轮都会调用 `ensure_execution_can_continue()`；这个检查负责把取消、整体执行时限、预算、安全策略和状态损坏等确定性约束转换成具体的终止性异常。一个最小实现如下：

```python
import time
from dataclasses import dataclass


CURRENT_STATE_VERSION = 1


@dataclass
class ExecutionControl:
    cancelled: bool = False
    deadline_at: float | None = None
    max_budget_usd: float | None = None
    spent_usd: float = 0.0
    safety_block_reason: str | None = None
    no_progress_detected: bool = False


def ensure_execution_can_continue(
    state: AgentExecutionState,
    control: ExecutionControl,
) -> None:
    if state.version != CURRENT_STATE_VERSION:
        raise StateCorrupted(
            "执行状态版本与当前代码不兼容",
            state_version=state.version,
            current_version=CURRENT_STATE_VERSION,
        )

    if control.cancelled:
        raise ExecutionCancelled("用户或上层系统已取消本次执行")

    if (
        control.deadline_at is not None
        and time.time() >= control.deadline_at
    ):
        raise ExecutionDeadlineExceeded(
            "本次执行已超过整体执行时限",
            deadline_at=control.deadline_at,
        )

    if (
        control.max_budget_usd is not None
        and control.spent_usd >= control.max_budget_usd
    ):
        raise BudgetExceeded(
            "本次执行已耗尽预算",
            spent_usd=control.spent_usd,
            max_budget_usd=control.max_budget_usd,
        )

    if control.safety_block_reason:
        raise SafetyPolicyViolation(
            "安全策略要求终止本次执行",
            reason=control.safety_block_reason,
        )

    if control.no_progress_detected:
        raise NoProgressDetected(
            "连续动作没有产生有效进展"
        )
```

这些异常类的价值不是让代码看起来更“工程化”，而是让上层能够稳定区分终止原因。`ExecutionCancelled`、`ExecutionDeadlineExceeded`、`BudgetExceeded` 属于执行生命周期约束；`ModelProtocolError` 表示模型响应无法被当前协议解释；`ModelUnavailable` 表示模型层重试耗尽；`AgentDefinitionNotFound` 表示恢复或执行时已经找不到状态中记录的 Agent 定义；`SafetyPolicyViolation` 表示系统策略明确要求停止；`StateCorrupted` 表示已经无法安全恢复当前检查点；`NoProgressDetected` 则表示系统判定继续调用模型已经没有意义。它们最终都会被 `run_agent()` 的 `except AgentExecutionError` 捕获，统一写成 `ABORTED + error`，但 `error.code` 和 `detail` 仍然保留具体原因，供 API、监控、告警和恢复逻辑使用。OpenAI Agents SDK 当前也分别定义模型行为错误、Tool 超时、Guardrail 触发等异常，而不是只抛一个无语义的通用异常。[12](#ref-12)

从状态迁移看，`AgentExecutionState` 只有下面几条合法主路径：

| 当前状态 | 事件 | 下一状态 |
| --- | --- | --- |
| `RUNNING` | 模型产生合法 Final Output | `COMPLETED`，写入 `final_output`，正常终止 |
| `RUNNING` | 出现待审批 / 待外部输入动作 | `PAUSED`，保存 `pending_actions` 和检查点 |
| `PAUSED` | 全部待处理动作得到决定 | `RUNNING`，补齐 工具结果 后继续 ReAct Loop |
| `RUNNING` / `PAUSED` | 取消、整体执行时限、预算、安全策略或不可恢复错误 | `ABORTED`，写入 `error`，异常终止 |
| `COMPLETED` / `ABORTED` | 再次调用恢复接口 | 拒绝恢复；终态不能直接重新进入 Loop |

这里最重要的是最后一条：恢复只针对 `PAUSED`，不是把已经结束的执行重新激活。如果业务要重新尝试一个已经 `ABORTED` 的任务，应该创建新的执行，或者显式从某个可靠检查点创建新的恢复分支，而不是原地把终态改回 `RUNNING`。

前面的 `while True` 示例和这些生产语义可以用下面这条执行链统一起来。

```mermaid
flowchart TD
    A["进入 ReAct Loop"] --> B["执行引擎检查本次执行"]
    B -->|"可继续"| C["调用 LLM"]
    B -->|"已经无法继续"| X["state = ABORTED<br/>保存 error"]

    C --> D{"归一化模型响应"}
    D -->|"Final Output"| N["state = COMPLETED<br/>保存 Final Output"]
    D -->|"工具调用"| E{"动作处理"}
    D -->|"不可恢复异常"| X

    E -->|"可以执行"| F["执行 Tool"]
    E -->|"需要审批或外部输入"| P["state = PAUSED<br/>保存检查点"]
    E -->|"安全策略要求终止"| X

    P --> H["等待审批 / 外部输入"]
    H -->|"允许继续"| L["按 execution_id<br/>加载检查点"]
    L --> F
    H -->|"拒绝但任务仍可调整"| L2["加载检查点"]
    L2 --> R["工具结果<br/>拒绝或错误信息"]
    H -->|"要求终止"| X

    F --> Q{"Tool 执行结果"}
    Q -->|"成功"| R
    Q -->|"可恢复失败"| T["执行层重试"]
    Q -->|"不可恢复失败"| X
    T -->|"成功"| R
    T -->|"仍可由模型调整"| R
    T -->|"无法继续"| X

    R --> B
```

异常类和实际处理层级可以对应起来看：

| 异常 | 典型触发条件 | 默认处理 |
| --- | --- | --- |
| `ExecutionCancelled` | 用户、上层服务或任务控制器主动取消 | 异常终止，状态写为 `ABORTED` |
| `ExecutionDeadlineExceeded` | 整体执行时间超过允许时限 | 异常终止，不再继续调用模型或 Tool |
| `BudgetExceeded` | Token / 费用等执行预算耗尽 | 异常终止，并保留已消耗预算信息 |
| `ModelUnavailable` | 模型服务的临时故障经过重试仍无法恢复 | 异常终止；底层重试细节留在模型适配层 |
| `AgentDefinitionNotFound` | 持久状态中的 `agent_id` 已无法解析到当前 Agent 定义 | 拒绝继续执行；需要恢复旧版本定义、迁移状态或重新创建执行 |
| `ModelProtocolError` | 模型响应既不是合法最终输出，也无法解释成可执行 工具调用 | 异常终止，并记录原始停止原因 |
| `SafetyPolicyViolation` | 确定性安全策略要求整个任务停止 | 异常终止 |
| `StateCorrupted` | 检查点版本不兼容、关键恢复字段缺失或状态无法安全解释 | 拒绝继续执行，防止在错误状态上恢复 |
| `NoProgressDetected` | 连续动作重复、状态没有有效变化，并且系统策略判定继续循环已无意义 | 异常终止；是否启用由具体系统策略决定 |
| `ToolTimeout` / `ToolTemporaryError` | 单次 Tool 超时、网络波动、依赖服务暂时不可用 | 优先在 Tool 层重试；仍失败时通常转成 工具结果 |
| `ToolInputError` / `ToolPermissionDenied` | 参数不可执行，或当前动作没有权限 | 通常转成模型可见的 工具结果；只有策略要求整个任务停止时才升级 |

真正需要设计清楚的不是异常类型有多少，而是**失败由谁处理，以及处理以后执行往哪里走**。一个实用的失败策略可以先按下面四类划分：

| 情况 | 默认处理 | 下一步 |
| --- | --- | --- |
| 临时网络、限流或服务波动 | 由执行层按策略重试 | 成功后继续；耗尽重试后再判断是否可反馈给模型 |
| 业务失败或模型仍能处理的 Tool 错误 | 表示为带错误状态的 工具结果 | 返回模型，让模型修改参数、换 Tool 或调整方案 |
| 需要人工审批或额外外部输入 | 保存当前状态并暂停 | 收到外部结果后恢复原来的执行循环 |
| 用户取消、执行时限耗尽、不可恢复程序错误或安全策略要求终止 | 抛出 AgentExecutionError | 异常终止本次执行 |

权限问题也应该落入同一套处理逻辑。明确禁止但任务仍可以换方案时，可以把拒绝原因作为 工具结果 返回模型；需要用户确认时进入暂停；只有权限或安全策略明确要求整个任务停止时，才属于异常终止。Tool 超时也不天然意味着整个 Agent 失败：OpenAI Agents SDK 的 Function Tool 默认可以把超时作为模型可见错误返回，同时也允许配置为直接抛出异常。[6](#ref-6)

因此，一个可靠的 ReAct Loop 最终仍然只有两种**终止**语义：**模型产生经过确认的 Final Output，属于正常终止；执行引擎确认本次执行已经无法继续并抛出终止性异常，属于异常终止。** 暂停不属于终止，Tool 执行失败也不天然属于异常终止。执行时限、预算、取消、权限、安全策略和重复行为检测等，是执行引擎用来决定“继续、暂停还是终止”的约束条件，而不是 ReAct 自身必须逐一理解的状态。

生产实现可以继续为具体错误保留 `reason`、错误码和可观测信息，但这些细节服务于重试、诊断和上层处理，不需要让 ReAct Loop 依赖一套庞大的异常类型体系。ReAct 赋予模型根据 Observation 调整动作的自主性，而执行引擎负责保证这种自主性始终发生在系统允许的范围内。

## 1.6 单体智能体的能力边界

一个 ReAct 智能体可以完成非常复杂的任务，不能因为任务“步骤多”就立即拆成 多智能体。真正需要拆分的信号，是一个 Agent 开始同时承担多个明显不同的上下文、工具权限、决策规则或独立执行周期，导致单体结构越来越难控制。

例如旅行规划完全可以先由一个智能体完成：同一个 Agent 查询交通、住宿和地点信息，再综合形成方案。如果只是 Tool 数量增加，优先解决 Tool 组织和按需暴露，而不是增加 Agent。如果只是 Context 变长，优先使用前面已经讨论过的上下文工程和压缩。只有当“交通规划”和“住宿研究”开始

需要独立的目标、独立上下文、不同 Tool，甚至可以并行执行时，拆成不同 Worker 才开始产生真实价值。例如，在一个“分析 → 设计 → 实现”的复杂任务中，三个阶段是否应该拆成独立 Agent，仍然取决于它们是否具有不同的输入、工具、决策规则和输出。如果三个阶段共享完全相同的 Context、Tools 和输出，只是在 Prompt 中换一个角色名称，那么这种拆分不会自动带来更好的系统。

这一边界把问题带到下一章：**当一个 Agent 不再适合独自持有全部执行职责时，多个 Agent 之间应该怎样协作和分配控制权。**

### 参考资料

1. <a id="ref-1"></a>[Yao et al., ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
2. <a id="ref-2"></a>[OpenAI Agents SDK, Running agents](https://openai.github.io/openai-agents-python/running_agents/)
3. <a id="ref-3"></a>[LangChain, Agents](https://docs.langchain.com/oss/python/langchain/agents)
4. <a id="ref-4"></a>[Anthropic, Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)
5. <a id="ref-5"></a>[Claude Agent SDK, How the agent loop works](https://code.claude.com/docs/en/agent-sdk/agent-loop)
6. <a id="ref-6"></a>[OpenAI Agents SDK, Tools](https://openai.github.io/openai-agents-python/tools/)
7. <a id="ref-7"></a>[OpenAI Agents SDK, Human-in-the-loop](https://openai.github.io/openai-agents-python/human_in_the_loop/)
8. <a id="ref-8"></a>[OpenAI Agents SDK, Run state](https://openai.github.io/openai-agents-python/ref/run_state/)
9. <a id="ref-9"></a>[LangGraph, Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
10. <a id="ref-10"></a>[LangGraph, Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
11. <a id="ref-11"></a>[Claude Agent SDK, Handle approvals and user input](https://code.claude.com/docs/en/agent-sdk/user-input)
12. <a id="ref-12"></a>[OpenAI Agents SDK, Exceptions](https://openai.github.io/openai-agents-python/ref/exceptions/)

---
