# 第二章｜多智能体：Orchestrator–Worker与Handoff协作范式

## 2.1 多智能体首先是控制权问题

当一项子工作已经需要独立目标、独立决策和自己的执行周期时，才真正出现第二个智能体。进入多智能体以后，首先要确定的不是智能体之间怎样“聊天”，而是谁持有整体目标、谁负责下一轮决策，以及局部执行完成后控制权回到哪里。只要这三件事没有定义清楚，角色再多也只是把一个Agent Loop拆成了更多难以追踪的状态。

工程上最常见的两种关系可以直接按控制权区分。Orchestrator–Worker中，主智能体保留整体目标和最终决策权，只把有边界的子任务交给Worker；Worker完成后把结果交回主智能体。Handoff则不同，当前智能体判断另一个智能体更适合继续处理后，把后续决策权交给目标智能体，之后的模型调用由目标智能体驱动，不存在“做完这个子任务以后自动返回原智能体”的默认关系。

```plain text
Orchestrator–Worker
主智能体 ──委派子任务──> Worker
主智能体 <──局部结果──── Worker
   │
   └──继续判断整体任务

Handoff
智能体 A ──转移控制权──> 智能体 B
                         │
                         └──继续判断后续任务
```

这里仍然要守住智能体和能力服务的边界。独立部署、独立存储或通过MCP暴露，并不会让一个服务自动变成Worker；只有它接到局部目标以后，还需要自己多轮判断、调用能力并决定何时完成，才属于这里讨论的Worker。代码检索、RAG、Memory和确定性的业务接口即使部署成独立服务，通常仍然只是智能体使用的能力。

## 2.2 Orchestrator–Worker：主智能体保留整体控制权

Orchestrator–Worker适合主智能体仍然需要对完整目标负责，但某些局部工作已经值得交给独立智能体完成的场景。子任务可以在运行时根据当前信息动态产生，也可以一次生成多个；Worker拿到的是一个受边界约束的局部目标，完成后只返回主智能体继续决策所需的结果。主智能体负责决定是否接受结果、是否补充新的Worker、是否重试失败分支，以及什么时候已经满足整体目标。

```mermaid
flowchart TD
    U["用户目标"] --> O["主智能体"]
    O -->|"局部目标A"| W1["Worker A"]
    O -->|"局部目标B"| W2["Worker B"]
    W1 -->|"结果 / 任务产物"| O
    W2 -->|"结果 / 任务产物"| O
    O --> R["继续规划、验证或形成最终结果"]
```

真正需要新增的是主执行与Worker执行之间的委派关系。主智能体继续推进自己的执行；每次委派都会为Worker启动一条独立执行，由它自己的Agent Loop处理模型调用、Tool执行、暂停和恢复。主执行只需要知道这次委派为什么创建、对应哪一次Worker执行、目前是否完成，以及结果和任务产物在哪里，不应该把Worker内部的模型消息、审批状态和Tool执行细节复制回来。这样Worker即使暂停或失败，也只是它自己的执行状态发生变化，主智能体仍然可以继续处理其他不依赖它的工作。

```python
child_execution_id = start_worker(
    agent=worker,
    task=worker_task,
)

link_child_execution(
    parent_execution_id=execution_id,
    child_execution_id=child_execution_id,
)

result = wait_or_observe(child_execution_id)

if result.completed:
    use_worker_result(result)
elif result.paused:
    remember_resume_point(child_execution_id)
elif result.failed:
    decide_retry_reassign_or_continue(result)
```

这段伪代码表达的是控制关系，不是一套固定SDK。实践中最容易犯的错误，是让Worker只拿到主智能体总结的一小段文本，却不给它完成任务真正需要的资源。例如让架构Worker设计代码改动时，如果它需要理解仓库结构、已有接口和约束，就应该把仓库、相关文件、需求和已有分析结果作为可读取的资源交给它，而不是要求它根据一段二手摘要凭空设计。上下文隔离的目标是减少无关信息，不是切断完成任务所需的事实。

主智能体还要负责Worker执行的生命周期传播。用户取消整体任务时，仍在运行的Worker应收到取消；总预算可以给每个Worker分配子预算，避免多个Worker并行后把总成本放大；主执行结束前如果仍有活跃的Worker执行，也要明确是等待、取消还是转为后台任务，不能让它们失去所有者继续运行。

## 2.3 长时间Worker的异步执行

Worker以Tool形式被主智能体委派时，异步执行不能只理解成`async/await`。`await`只解决当前线程是否被占住，不能让一个可能运行几分钟甚至更久的子任务具备断线继续、跨进程恢复和独立生命周期。短任务仍然可以在当前Tool调用内执行完再返回；长时间Worker则应该把这次Tool调用定义成“提交子任务”，为Worker创建独立执行后立即返回受理结果。

这里最重要的是先闭合当前模型调用里的Tool协议。模型已经产生了一次Tool Call，Runtime为Worker创建并提交独立执行以后，就应该立刻为这次调用写回对应的Tool Result，其中只需要说明任务已经受理，并返回`child_execution_id`。这份即时结果是委派动作的确认，不是Worker的最终业务输出。`tool_call_id`继续只负责这次Tool Call与即时Tool Result的关联，`child_execution_id`用于定位这次Worker执行并关联后续生命周期；Worker最终完成以后产生`WorkerOutput`，不能再把它当成原Tool Call的第二个Tool Result。

```python
child_execution_id = create_child_execution(
    parent_execution_id=execution_id,
    worker=worker,
    task=worker_task,
)
persist_child_execution(child_execution_id)
submit_child_execution(child_execution_id)

return_tool_result(
    tool_call_id=tool_call_id,
    result={
        "status": "accepted",
        "child_execution_id": child_execution_id,
    },
)
```

子智能体随后在后台独立推进。成功、失败或暂停都会形成执行事件，Runtime收到事件后只把它持久化到主执行的待处理事件中，不修改正在进行的模型消息，也不打断当前Agent Loop。父智能体此时可能正在处理同一个模型响应中的其他Tool，也可能已经进入后续工作；无论事件何时到达，都先记录事实，等执行自然走到下一次模型调用边界再处理。

```python
def on_child_event(event):
    event_inbox.append(
        target_execution_id=event.parent_execution_id,
        source_execution_id=event.child_execution_id,
        event=event,
    )


def prepare_next_model_call(execution_id):
    events = event_inbox.load_unconsumed(execution_id)

    context = build_context(
        conversation=load_conversation(execution_id),
        execution_state=load_execution_state(execution_id),
        resources=load_task_resources(execution_id),
        events=events,
    )

    response = call_model(context)
    mark_events_consumed(events)
    return response
```

事件箱是上下文构建器的数据来源之一，不属于模型历史。会话历史保存已经发生的模型交互，执行状态保存任务推进位置，事件箱保存执行过程中异步到达、尚未被模型感知的事实。下一次模型调用开始前，上下文构建器再决定哪些事件需要进入本次上下文，以及应该直接引用结果、读取任务产物还是先压缩。多个Worker在同一段执行期间陆续完成时，可以在同一个模型调用边界批量消费，不需要每来一个事件就额外触发一次Turn。这样也不会改变Turn的定义：原来的Tool Call与即时Tool Result仍属于产生它们的那次模型调用，异步完成结果是在后续模型调用构造上下文时才被模型看到。

如果主执行因为等待Worker结果而暂停，完成事件只让这次执行重新具备运行条件。恢复后仍然要先加载检查点和待处理事件，再构造下一次模型上下文；事件本身不会直接调用模型。整体任务取消时，取消请求沿委派关系传播到仍在运行的Worker；Worker执行内部的审批、暂停和恢复状态仍由它自己维护。

| 执行方式 | Tool Result | 后续结果处理 |
| --- | --- | --- |
| 短任务同步执行 | 直接返回最终结果 | 按普通Tool调用进入下一次模型调用 |
| 长任务异步执行 | 立即返回`accepted + child_execution_id` | 最终状态进入事件箱，在下一次模型调用边界由上下文构建器消费 |

## 2.4 Worker任务契约与上下文隔离

智能体接手一项工作时，可以复用同一套最小输入结构：`task`保存完整任务描述，`resources`保存完成任务需要读取的数据。`resources`中的每一项只区分`file`和`json`两种基础承载形式：文件复用系统统一的文件对象，表单、表格、记录或其他结构化数据统一使用`json`，具体业务语义留在`data`内部。Worker在此基础上增加`WorkerOutput`，用`result`描述完成情况，用`artifacts`返回需要交给上层继续消费的数据。权限、预算、执行状态、`child_execution_id`和失败原因仍然属于Runtime，不进入这些业务输入输出。下面的数据结构是本书建议的最小实现，不是外部协议：

```python
from typing import Any, Literal

from pydantic import BaseModel, Field


class AgentData(BaseModel):
    type: Literal["file", "json"]
    data: dict[str, Any]


class AgentTaskInput(BaseModel):
    task: str
    resources: list[AgentData] = Field(default_factory=list)


class WorkerOutput(BaseModel):
    result: str
    artifacts: list[AgentData] = Field(default_factory=list)


worker_input = AgentTaskInput(
    task="根据附件中的人员信息校验并补全申请表，返回处理结果和更新后的表单数据。",
    resources=[
        AgentData(type="file", data=employee_file),
        AgentData(
            type="json",
            data={
                "schema": form_schema,
                "values": form_values,
            },
        ),
    ],
)

child_execution_id = start_worker_execution(
    agent_id="review_agent",
    task=worker_input,
)

record_child_execution(
    parent_execution_id=execution_id,
    child_execution_id=child_execution_id,
)
```

`task`负责把局部目标、限制条件和验收要求写成一段完整任务描述，避免把语义拆成多个彼此耦合的字段。`resources`只保存Worker真正需要读取的数据，其中`type="file"`的`data`复用统一文件对象，`type="json"`的`data`保存可序列化的结构化数据。表单和表格不再扩展成新的顶层类型：表单可以在`data`中保存`schema`与`values`，表格可以保存`columns`与`rows`，它们对Worker交换层来说都只是JSON数据。Worker启动以后，再由自己的上下文构建过程读取这些资源并组织模型输入。

上下文隔离也不要求所有实现都必须创建一套新的产品会话。需要隔离的是Worker的模型工作上下文和执行状态；产品层会话是否共享、底层消息存储是否使用独立会话，是应用的数据模型选择。只要能够保证Worker的中间模型调用不会无条件污染主智能体后续上下文，并且Worker执行能够独立暂停、恢复和追踪，就已经满足这里的工程边界。

Worker正常完成以后，业务结果统一落到`WorkerOutput`。`result`说明做了什么、得到什么结论以及仍需注意的问题，`artifacts`返回需要交给上层继续消费的数据；它可以是文件，也可以是更新后的表单、表格或其他JSON结构。搜索过程、Tool轨迹和内部模型消息继续留在Worker执行里，主智能体只消费稳定的结果描述和任务产物。

```python
output = WorkerOutput(
    result="申请表已完成校验和补全，缺失的部门字段已根据附件补齐。",
    artifacts=[
        AgentData(
            type="json",
            data={
                "schema": form_schema,
                "values": updated_form_values,
            },
        ),
    ],
)
```

`WorkerOutput`只表示正常完成后的业务结果。Worker执行失败时，失败状态和错误信息由Runtime记录并作为执行事件返回；Worker执行暂停时，Runtime保存恢复入口，也不为了满足输出Schema伪造一个`result`。主执行只保存能够重新定位这次Worker执行的标识和委派关系，审批细节与待处理Tool仍然属于Worker执行。如果两边的状态不能一次原子提交，更稳妥的顺序是先持久化Worker执行，再让主执行记录委派关系；这样即使中间进程异常，最多留下一个可以清理的孤立Worker执行，不会留下指向不存在执行的主状态。

## 2.5 串行、并行与结果汇总

Orchestrator–Worker并不天然等于并行。是否并发首先由数据依赖决定：后一个Worker需要前一个Worker的结论或任务产物时必须等待；多个子任务只共享同一上游目标、彼此没有输入依赖时，才具备并发条件。第二个判断是副作用是否冲突。两个只读分析Worker可以同时工作，两个都要修改同一仓库、同一文档或同一业务对象时，即使逻辑上互不依赖，也可能因为共享写状态而不能直接并行。

编码场景尤其容易踩到这个问题。多个Worker如果共享同一个工作目录，一边修改文件、一边运行格式化或测试，很快就无法判断某个结果对应哪一版代码。并行实现通常要给每个Worker独立工作区，例如Git worktree、隔离容器或独立Sandbox，最后再由明确的合并步骤处理冲突。资源隔离不是多智能体特有的问题，但一旦Worker可以并发，它就会从“优化项”变成正确性条件。

```python
results = await run_in_parallel([
    start_worker(task_a, workspace="workspace-a"),
    start_worker(task_b, workspace="workspace-b"),
])

for result in results:
    if result.completed:
        collect_output(result)
    elif result.paused:
        keep_child_resume_point(result.execution_id)
    else:
        decide_retry_reassign_or_drop(result)

next_action = orchestrator_decide(collected_results)
```

并发完成以后不能把若干局部结果简单拼接成最终回答。主智能体需要重新获得全局视角，检查是否有任务遗漏、不同Worker结论是否冲突、某个失败分支是否影响整体目标，以及是否还需要补充新的子任务。一个Worker失败只说明这次委派没有得到预期结果；只有主智能体确认已经没有其他可行路径时，局部失败才会上升为整体执行失败。

状态写入也要避免多个Worker同时修改主执行状态。一种更稳的实现是让每个Worker只写自己的执行状态和任务产物，完成后把结果交给主智能体，由主智能体或单独的协调器串行更新主执行的协调状态。这样并发发生在各个Worker执行之间，主执行仍然只有一个状态写入者，能够明显减少结果覆盖和状态竞争。

取消和预算需要沿委派关系传播。整体任务被取消时，仍在运行的Worker不能继续消耗资源；多个Worker并行时，总Token、时间和外部调用预算也要先分配或动态回收，而不是让每个Worker都按照顶层预算独立消费。某个Worker暂停并不必然让整个任务暂停，只要后续还有不依赖它的工作，主智能体仍然可以继续推进。

## 2.6 Handoff：把后续决策权交给另一个智能体

Handoff解决的不是“请另一个智能体帮我做一件事”，而是“后面由谁继续处理”。当前智能体判断目标智能体更适合接手以后，执行系统改变当前决策者，下一次模型调用使用目标智能体的指令、能力和上下文。原智能体不会像调用Worker那样等待一个局部结果自动返回；如果以后还要回到原智能体，也应该通过另一条明确的控制权转移完成。

```mermaid
flowchart LR
    U["用户"] --> A["智能体 A"]
    A -->|"Handoff"| B["智能体 B"]
    B -->|"继续处理"| U
    B -->|"可选：再次转交"| C["智能体 C"]
```

Handoff通常继续沿用同一次执行，只改变“下一次模型调用由哪个智能体负责”。它可以作为模型可见的Tool暴露，但这个Tool表达的是控制权转移，不是普通业务动作。每个允许的目标智能体可以注册成一个独立Handoff Tool，目标由Runtime的注册关系确定，模型只需要选择对应Tool并生成交接任务，不再通过参数填写目标智能体。Worker委派会启动独立的Worker执行并在完成后返回结果；Handoff没有这种天然返回关系。

模型产生Handoff Tool Call以后，Runtime先校验目标关系和权限，再闭合这次Tool Call，然后提交控制权变化并结束当前智能体的Agent Loop。Tool Result只表示Handoff动作已经接受，不会再交给源智能体触发一次新的模型判断；下一次模型调用直接由目标智能体发起。整个过程中`execution_id`和当前`session_id`保持不变，变化的是当前活动智能体以及目标智能体接手时使用的任务输入。目标智能体不会因为Handoff自动获得一条新的Session；它仍从当前Session的历史事实出发，再按自己的Prompt、Tool、Skill和权限重新构建下一次模型上下文。

```python
class HandoffRequest(BaseModel):
    task: str


handoff = extract_handoff(model_response)

if handoff:
    target_agent = resolve_handoff_target(handoff.tool_name)
    check_handoff_allowed(current_agent, target_agent)

    request = HandoffRequest.model_validate(handoff.arguments)
    task_input = AgentTaskInput(
        task=request.task,
        resources=get_visible_resources(
            execution_id=execution_id,
            agent=target_agent,
        ),
    )

    record_tool_result(handoff, "handoff accepted")
    commit_handoff(
        execution_id=execution_id,
        active_agent=target_agent,
        task_input=task_input,
    )
    return HANDOFF
```

这段伪代码表示的是Runtime的控制顺序。`HandoffRequest`只允许模型生成`task`；`resources`由Runtime从当前执行已有的任务资源中继承，并按目标智能体的权限重新校验。Handoff还应被视为独占控制动作：如果同一个模型响应同时出现Handoff和其他客户端Tool调用，不要默认并行执行。更稳妥的做法是在执行任何副作用之前把这组动作判为冲突，让模型重新选择；多个Handoff同时出现也按无效控制决策处理。这样控制权变化不会和源智能体尚未完成的动作交叉发生。

## 2.7 Handoff中的上下文与消息边界

Handoff以后，用户看到的业务过程可以保持连续，但目标智能体下一次模型调用看到什么，仍然由上下文构建过程决定。Handoff Tool Call和对应的Tool Result需要按模型协议正常记录，控制权变化也要进入执行状态；这些事实是否全部暴露给目标模型，则由上下文策略决定。目标智能体不应该因为接管同一次执行，就自动收到源智能体所有内部探索、Tool轨迹和过期判断。

模型通过`HandoffRequest.task`说明目标智能体接下来要处理什么；Runtime把当前执行已有的任务资源写入`AgentTaskInput.resources`，并在切换前重新检查目标智能体的资源权限。文件、表单、表格和其他结构化数据继续使用`AgentData`表示。已有资源由执行层传递，不需要模型重新枚举文件ID或拼装资源对象。

```python
task_input = AgentTaskInput(
    task=handoff_request.task,
    resources=get_visible_resources(
        execution_id=execution_id,
        agent=target_agent,
    ),
)

next_context = build_context(
    agent=target_agent,
    conversation=conversation,
    execution_state=execution_state,
    task_input=task_input,
)
```

会话历史可以完整复用，也可以在目标智能体下一次模型调用前过滤或摘要；无论底层消息怎样存储，上下文都要重新构造。目标智能体使用自己的系统指令、Tool和Skill集合，同一段历史在新的能力边界下未必需要全部进入模型输入。资源和Tool权限也要重新校验，源智能体能够访问的能力不会因为Handoff自动授权给目标智能体。

Handoff提交前，Runtime还要确认当前执行没有需要继续归属于源智能体的未决副作用动作。已经完成的动作作为事实保留；尚未批准或尚未执行的动作不能随着控制权变化自动迁移给目标智能体，除非执行层明确支持迁移并重新做权限检查。否则可能出现源智能体提出删除文件，目标智能体接手后却在另一套指令和权限上下文中执行了旧动作。

Handoff关系还要定义返回路径和循环限制。某些专业智能体接管以后一直负责到任务结束；另一些系统允许它完成一段交互后再转回入口智能体。两种方式都可以，但允许关系应由程序配置，并记录最近的转交路径。如果A → B → A → B反复发生，而任务状态、用户输入和已确认事实都没有变化，系统应该把它识别为无进展循环，停止继续路由或交给上层处理，而不是让智能体无限互相转交。

## 2.8 Orchestrator–Worker与Handoff如何选择

选择时只需要追问两个问题：整体目标还由谁负责，专业智能体完成当前工作以后控制权应该回到哪里。如果主智能体必须继续综合多个局部结果、检查整体完成度并给出最终结果，就使用Orchestrator–Worker；如果当前职责已经完整转移，希望另一个智能体直接负责后续判断和交互，就使用Handoff。

| 维度 | Orchestrator–Worker | Handoff |
| --- | --- | --- |
| 整体目标 | 仍由主智能体持有 | 由当前接管的Agent继续推进 |
| 控制权 | Worker完成后回到主智能体 | 转移到目标智能体 |
| 执行关系 | 通常为Worker创建独立执行 | 通常继续同一次顶层执行并切换当前智能体 |
| 上下文策略 | 子任务只拿完成局部目标所需的信息和资源 | 为目标智能体重新构造继续任务所需的上下文 |
| 结果流向 | 局部结果和任务产物回到主智能体 | 没有自动返回原智能体的要求 |
| 主要风险 | 子任务过细、结果汇总困难、并发状态冲突 | 职责不清、上下文泄漏、无进展循环转交 |

两种关系可以组合，但不要混成一个模糊的“路由”。一个主智能体可以把代码分析、安全审计等局部工作交给Worker，等用户真正进入某个需要专门智能体持续处理的流程时，再发生Handoff。每次智能体之间发生关系变化，都应该能够回答：这是一次返回结果的委派，还是一次后续决策权的转移。

**参考来源**

- [Anthropic：Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)
- [OpenAI Agents SDK：Agent orchestration](https://openai.github.io/openai-agents-python/multi_agent/)
- [OpenAI Agents SDK：Handoffs](https://openai.github.io/openai-agents-python/handoffs/)
- [LangChain Multi-agent](https://docs.langchain.com/oss/python/langchain/multi-agent)
- [LangChain Subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents)
- [A2A Protocol：Streaming & Asynchronous Operations](https://a2a-protocol.org/v0.3.0/topics/streaming-and-async/)

---
