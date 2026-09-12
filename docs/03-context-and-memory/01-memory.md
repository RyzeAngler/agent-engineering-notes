# 第一章｜记忆：从模型消息到长期记忆系统

## 1.1 记忆问题先从一条模型消息流开始

大语言模型（LLM）本身不会因为“刚刚调用过一次”就自动记住前一次请求，最简单的 `用户输入 → 大语言模型 → 回答` 调用不会自动把上一轮带到下一轮。智能体（Agent）一旦开始调用工具，这个问题会立刻变得明显，因为一次用户请求往往要经过多轮模型交互。例如用户说：

> 帮我查一下杭州今天的天气，再告诉我适不适合跑步。

模型第一次调用可能先请求天气工具，程序执行后得到“32°C，晴，湿度 68%”，再把结果交给模型生成最终回答。从模型消息看，这是一条连续的 `user → assistant/tool_call → tool/tool_result → assistant` 消息流；如果第二次模型调用只拿到工具结果，却不知道前面是谁发起了什么工具调用，执行历史就是残缺的。因此记忆系统首先面对的并不是“怎么做用户画像”，而是一个更基础的问题：

> **智能体在持续执行时，怎样把已经发生过的模型交互保存下来，并让下一次模型调用能够接着前面的过程继续？**

这就是短期记忆的起点。在这里，记忆分成两条工程链路：**短期记忆**管理当前Session中真实发生的模型消息，解决同一次执行和后续执行怎样沿着既有会话状态继续；**长期记忆**把用户与Agent过去真实发生的交互整理成以后仍可复用的信息，解决跨会话以后系统还能记住什么。两者都由模型之外的程序保存和恢复，但保存对象、生命周期和使用方式不同。

## 1.2 短期记忆：保存一条可以继续执行的模型历史

短期记忆解决的不是“系统最近保存了哪些数据”，而是：**后续模型调用怎样恢复此前真实发生的交互，让判断、工具调用和执行反馈能够继续。** 它的主体是模型消息，但要先把消息所属范围划清楚。

这条历史首先是一组有序的Model Message。Session为跨多次模型调用和Execution持续使用的会话状态提供历史范围，Message保存真正参与模型协议的User、Assistant、Tool Call和Tool Result。Session可以在Handoff前后保持连续；活动Agent变化只更新当前执行关联，不自动重写既有历史。下一次模型调用由新的活动Agent重新构建上下文，并继续使用当前Session中需要保留的历史。为了给每次模型调用建立稳定边界，这里引入`Turn`：一次LLM调用及其随后产生的Tool Result归入同一个Turn，下一次LLM调用再进入新的Turn。这个术语主要用于标识历史边界，正文其他地方仍直接描述“模型调用”或“模型交互”。

| 对象 | 表示什么 | 是否属于短期记忆 |
| --- | --- | --- |
| 对话消息 | 用户与产品层智能体之间真实发生的user / assistant往来 | 独立保存，可作为长期记忆的原始来源 |
| 模型消息 | 具体智能体与模型之间的输入、回答、工具调用和工具结果 | 是，构成短期记忆的主体 |
| 运行时状态 | 审批、计划进度、当前节点、重试次数和任务状态 | 否，由State或Checkpoint保存 |
| 动态上下文 | 本轮检索出的记忆、知识、文件片段和任务产物内容 | 否，每次模型调用前重新构建 |
| 任务产物 | 文件、代码、报告、图片和其他执行结果 | 否，短期记忆只保存必要引用 |

这里还要区分两条消息通道。**对话消息**服务用户和产品层的连续交互，用来回答“用户说了什么、系统最终回复了什么”；**模型消息**服务Agent内部执行，用来回答“模型做过什么判断、请求过什么工具、程序返回了什么结果”。每个Turn再通过`agent_id`记录当时真正负责模型决策的活动Agent，因此Handoff不需要为目标Agent另建一套产品对话或强制切换Session。单智能体系统里两者看起来接近，多智能体系统里却可能完全不同。用户只看到一次问答，内部可能已经经过协调智能体、研究智能体、编码智能体和多轮工具调用。如果把两条通道混在一起，用户原话、最终回答和内部执行轨迹就无法分别用于审计、恢复和长期记忆提炼。

### 1.2.1 短期记忆保存哪些模型消息

一条可恢复的模型历史至少要保存需要进入历史的模型输入消息、模型响应中的Assistant内容和Tool Call，以及Runtime返回的Tool Result。顶层Agent的首个输入可能来自产品用户消息，Worker的首个输入也可能由TaskRequest渲染得到；它们在模型协议里都可以表现为`user`角色，但不因此属于同一条产品对话。Tool Call和Tool Result必须通过稳定的`tool_call_id`关联；并行调用多个工具时，一次模型响应还可能对应多个后续结果。

数据模型可以不同，但恢复以后至少要重新得到四个关系：这段历史属于哪个Session、其中发生过哪些按顺序排列的模型调用、每次调用产生了哪些模型协议消息和工具执行反馈，以及Tool Call与Tool Result怎样配对。`turn_id`只用于标识一次模型调用的历史边界；`tool_call_id`负责关联模型产生的工具调用与Runtime返回的工具结果。一次调用只执行一次LLM，随后可以继续记录这次响应触发的Tool Result，直到相关工具处理结束。

模型需要知道某个状态，不等于状态也要伪装成历史消息。例如审批结果、当前执行节点和任务进度由结构化State维护；模型调用前，Runtime可以选择当前判断需要的字段，把它们作为动态上下文加入本次请求。消息存储只保存实际发生的模型协议交互，不把“任务已经批准”“当前进入第3步”之类运行状态改写成用户历史。需要审计的状态变化进入执行事件或Trace，需要恢复的状态进入Checkpoint。

内部执行信息也不是永远没有长期价值。工具如果发现一条以后仍然有效的项目约束，可以通过明确的提炼过程把事实和来源提升为长期记忆；原始工具日志、推理中间过程和子智能体轨迹仍留在运行记录中，不会直接变成用户画像。

### 1.2.2 Turn是一次Agent与LLM交互

`Turn`表示一次Agent与LLM交互，核心边界是一轮模型调用。Agent构造输入并调用LLM一次；模型响应如果是最终结果，这次交互直接完成；如果响应包含Tool Call，Runtime继续执行对应工具并记录Tool Result。无论触发多少个工具，本次交互都不会再次调用LLM；需要模型继续判断时，会产生下一次模型调用。

最简单的情况只有本次新增的模型输入和一次模型响应：

```plain text
Turn 1
├── Input: User Message
└── LLM Response: Assistant Response
```

模型需要工具时，Tool Call属于这一次模型响应，Runtime随后执行工具并把Tool Result归入同一次交互记录。工具处理完成以后，如果还需要模型继续判断，才会发起下一次LLM调用：

```plain text
Turn 1
├── Model Input: User Message
├── LLM Call #1
├── LLM Response: Tool Call
└── Runtime: Tool Result

Turn 2
├── Model Input: Session历史（包含Turn 1）
├── LLM Call #2
└── LLM Response: Assistant Response / Tool Call
```

Tool Result由Runtime执行工具产生，不是LLM输出，但仍属于触发它的这次模型交互。它通过`tool_call_id`与对应的Tool Call关联，并在下一次构造模型请求时随历史一起进入模型输入。并行Tool Call也是同样的关系：一次模型响应可以产生多个Tool Call，Runtime收齐或处理完这些结果以后，才继续下一次模型调用。

因此`Turn`和Agent Loop的边界很清楚：前者只标记一次模型调用及其工具反馈，后者负责反复进行模型调用、工具执行、审批和状态更新。用户与产品层Agent的一次问答可能只调用一次模型，也可能在内部调用多次。

工程上不一定要单独建立一张Turn表：可以保存独立的调用记录，也可以让模型消息和工具结果携带稳定的`turn_id`，只要系统能够恢复出一次模型调用对应的输入增量、模型响应与Tool Result即可。后续裁剪和摘要以这个调用边界为单位，不从一次模型调用及其工具结果中间切开。`turn_id`负责历史边界，`tool_call_id`负责Tool Call与Tool Result的协议关联。

### 1.2.3 短期记忆怎样保存和恢复

Session保存跨多次模型调用形成的模型交互历史；它可以在一次或多次Execution之间持续存在，也可以在Handoff前后保持连续。`turn_id`标记单次调用边界，Model Message记录实际发生的模型协议消息。因此短期记忆不是一份没有边界的`messages[]`，而是一组能够按调用顺序恢复的模型交互记录。

一个Session会随着Agent Loop不断追加新的模型交互记录。每次只调用一次LLM：本轮新增输入、模型返回的Assistant消息和Tool Call，以及随后由Runtime产生的Tool Result归在同一个调用边界下；下一次LLM调用使用新的`turn_id`。这样`LLM → Tool → LLM`会自然展开成两次独立的模型调用：

```plain text
Session
├── Turn 1
│   ├── Model Input: User Message
│   ├── LLM Response: Tool Call A
│   └── Tool Result A
├── Turn 2
│   ├── LLM Response: Tool Call B
│   └── Tool Result B
└── Turn 3
    └── LLM Response: Assistant Response
```

这层结构也决定恢复边界。只有一次模型调用及其工具处理全部结束，对应记录才成为稳定历史并进入普通的选择或压缩。模型已经产生Tool Call但工具尚未完成时，这次交互仍处于未完成状态；工具是否已经执行、能否重试、什么时候可以继续下一次模型调用，要结合执行状态和Tool执行记录判断。短期记忆恢复已经发生的模型消息与工具反馈，执行状态恢复动作推进到哪里。

底层存储可以根据部署形态变化。单进程运行可以直接使用内存，本地应用或单机服务可以使用SQLite等持久化数据库，多Worker或多实例服务则需要Redis、关系数据库或其他共享存储。不同Backend解决的是持久化、并发和共享访问问题，不应该改变`Session → Turn → Message`这套逻辑结构。

| 存储方式 | 适用场景 | 主要约束 |
| --- | --- | --- |
| 进程内内存 | 本地测试、一次性运行 | 进程退出后历史丢失，不能跨实例共享 |
| SQLite等本地数据库 | 桌面应用、单机服务、需要重启恢复的本地Agent | 适合单机持久化，不适合作为多实例共享写入中心 |
| Redis或共享数据库 | 多Worker、多实例、共享Session | 需要同时考虑并发写入、持久化、过期与数据治理 |

真正需要由存储层保证的是两个顺序：Session中的模型调用顺序，以及单次调用内部模型输入增量、模型响应和Tool Result的顺序。并发调用不能取得同一个`turn_id`，也不能把一次调用产生的消息和工具结果写进另一条调用记录。Tool Call与Tool Result继续通过`tool_call_id`保持协议关联，历史选择则以完整调用边界为基本单位。

随着Session不断增长，存储层可以继续保留完整模型交互历史，上下文构建器根据当前任务选择需要重新进入模型的历史范围和其他上下文；历史过长时，再由压缩机制缩小模型实际读取的历史视图。

下面的数据模型只用来表达这三层关系。字段属于**建议实现**，不是任何模型厂商或Agent协议的标准。`SessionRecord.conversation_id`记录这份持续会话状态所属的产品对话。一个Conversation可以因为重置、分支或迁移先后产生多个Session，但一次Execution启动时只关联其中一个确定的`session_id`；`TurnRecord.execution_id`标识这次模型调用发生在哪一次执行中，`agent_id`则记录当时真正负责模型决策的活动Agent。Handoff时Session和Execution可以保持不变，而后续Turn的`agent_id`发生变化。实际存储既可以分别保存Session、调用记录和Message，也可以采用追加日志，只要能够恢复相同的逻辑结构。`TurnRecord.status`只用于判断一次模型调用及其工具处理是否已经闭合：开始调用时为`active`，最终回答返回后直接转为`completed`；模型产生Tool Call时，则要等对应Tool处理结束后再完成。审批、重试、取消等更细的执行状态由Runtime State维护。

```python
from dataclasses import dataclass
from typing import Any, Literal


@dataclass(frozen=True)
class SessionRecord:
    session_id: str
    conversation_id: str
    status: Literal["active", "closed"]


@dataclass(frozen=True)
class TurnRecord:
    turn_id: str
    session_id: str
    execution_id: str
    agent_id: str
    turn_sequence: int
    status: Literal["active", "completed"]


@dataclass(frozen=True)
class ModelItem:
    item_id: str
    turn_id: str
    message_sequence: int
    kind: Literal["user", "assistant", "tool_call", "tool_result"]
    payload: dict[str, Any]
    tool_call_id: str | None = None



```

## 1.3 长期记忆：把历史提炼为可复用信息

短期记忆解决当前具体智能体怎样继续执行，长期记忆解决另一个问题：**一次会话结束以后，哪些历史应该继续影响未来的会话？**

例如用户可能在不同会话里先后表达“代码示例默认使用Python”“并发代码优先使用asyncio”“技术回答尽量先讲工程机制，再讲框架实现”。如果每次新会话都重新扫描过去全部消息，不但越来越慢，也会把大量无关历史重新带回来。长期记忆不应只是简单保存更多，而应让历史信息逐层演化成更高层次、更加稳定的表达。

在聊天智能体中，可以把长期记忆组织成 `L0 历史对话消息 → L1 会话摘要 → L2 用户画像` 三层。L0 保留原始事实，L1 把一次会话整理成可复用的会话级记忆，L2 再跨会话形成更稳定的用户认知。这里先把三层分别表达什么讲清楚；L1、L2具体怎样生成、更新和治理，放到第六部分的Memory Service统一处理。

这里的L0、L1、L2 是一套工程分层，不是行业统一标准。它表达的是两个同时变化的维度：

| 层级 | 主要对象 | 作用范围 | 回答的问题 |
| --- | --- | --- | --- |
| L0 | 历史对话消息 | 消息 / 会话 | 当时实际发生了什么？ |
| L1 | 会话摘要（Conversation Summary） | 单个会话 | 这次会话主要发生了什么？ |
| L2 | 用户画像（User Profile） | 跨会话用户 | 长期来看，对这个用户形成了什么稳定认知？ |

这三个层级不是三种彼此独立的数据库，而是同一段历史在不同粒度下的表达。L0保存用户与产品层Agent真实发生的对话，是可以回到原文核验的事实底座；L1把一次Conversation整理成会话级记忆，保留这次讨论的主题、明确事实、决定和偏好；L2再跨多个Conversation保留更稳定、以后仍可能影响交互的长期认知。层级越高，数据量越小、抽象程度越高、适用范围越大，同时也会丢失更多原始细节。

例如用户在L0中说：“以后Python并发示例优先使用asyncio，不要先给线程方案。”这条原话进入L1后，可以成为“本次会话讨论Python并发，用户明确要求示例优先使用asyncio”；如果同样的偏好在后续会话中持续成立，L2最终只需要保留“Python并发示例偏好asyncio”。同一条信息在三层中不断脱离具体措辞和会话背景，换取更低的读取成本和更大的复用范围。

```mermaid
flowchart LR
    A["L0 原始对话<br>用户真实说过什么"] --> B["L1 会话记忆<br>这次会话留下什么"]
    B --> C["L2 稳定认知<br>跨会话长期知道什么"]
```

L1和L2都是从下层信息派生出来的，因此不能取代L0成为新的“绝对事实”。高层记忆如果与当前用户输入、Runtime真实状态或权限规则冲突，应回到更低层证据核验。这里的L1会话记忆也和第三章的Context Compaction不同：前者为了跨会话复用而长期保存，后者只是为了让当前长任务在上下文窗口受限时继续执行。L0、L1、L2是一套用于描述长期记忆粒度变化的工程分层，不是行业统一协议。具体怎样从L0生成L1、怎样跨会话维护L2，以及如何处理版本、冲突、删除和来源关系，统一放在第六部分Memory Service。

写入时，信息沿 `L0 → L1 → L2` 逐层抽象；使用时通常反过来。新会话可以先读取少量L2，快速恢复长期偏好和稳定认知；当前问题涉及过去某次讨论时，再检索相关L1；只有需要核对原话、具体时间或精确参数时，才继续沿来源回到L0。高层用于低成本恢复背景，低层用于补足证据，因此并不是每次模型调用都需要同时读取三层。

Memory Service负责根据当前用户、业务作用域和查询返回候选记忆，上下文构建器再决定哪些候选真正进入这一轮模型输入。长期记忆是候选Context，不是永久附加在System Prompt后的固定文本。它也必须和长期知识保持来源边界：Memory描述这个用户、项目或组织过去发生过什么，Knowledge描述外部资料中存在什么事实。

Agent侧因此只需要一个很小的消费接口：

```python
memories = await memory.search(
    user_id=user_id,
    query=current_input,
    levels={"L1", "L2"},
    limit=10,
)
```

如果结果不足以支撑当前判断，再根据返回的来源引用继续读取L0或关联任务产物。L0采集、L1和L2生成、增量更新、冲突合并、来源追踪、删除传播和离线反馈都属于长期记忆生产端，由Memory Service负责。

Agent执行产生的文件、图片、结构化结果等任务产物不因为以后可能再次使用就自动成为Memory。它们拥有独立生命周期；只有产物中形成的事实、决定或关系以后仍值得复用时，Memory才保存相应记忆。产物本身的建模、版本和持久化由任务交付层负责。

## 1.4 本章总结

短期记忆保存Agent执行与模型之间真实发生的交互：Session维持连续历史，`turn_id`标记单次模型调用边界，Model Message保存协议记录。长期记忆则把跨会话历史组织成L0、L1、L2三个粒度，Agent通常先使用高层记忆恢复背景，需要更精确的信息时再逐步回到低层证据。Runtime State、动态Context和任务产物都不是Memory本身，它们各自拥有独立生命周期。

Memory解决的是“过去的信息怎样被保存并再次找到”。短期历史负责恢复模型交互，长期记忆负责跨会话保存可复用信息；这些信息是否进入某次模型调用，则由上下文构建过程根据当前任务决定。

## 本章参考来源

\[1\] [OpenAI Agents SDK - Sessions](https://openai.github.io/openai-agents-python/sessions/)

\[2\] [LangChain - Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory)

\[3\] [TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)

\[4\] [Mem0](https://github.com/mem0ai/mem0)

\[5\] [Graphiti](https://github.com/getzep/graphiti)

\[7\] [OpenAI Agents SDK - Agent工具结果处理方式](https://openai.github.io/openai-agents-python/agents/)

\[8\] [Anthropic - Tool Call与Tool Result消息约束](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)

\[9\] [LangGraph - Trim messages与合法消息边界](https://docs.langchain.com/oss/python/langgraph/add-memory)
