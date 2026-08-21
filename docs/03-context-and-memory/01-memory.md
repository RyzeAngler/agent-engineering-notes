# 第一章 记忆：从模型消息到长期记忆系统

## 1. 记忆问题先从一条模型消息流开始

大语言模型（LLM）本身不会因为“刚刚调用过一次”就自动记住前一次请求，最简单的 `用户输入 → 大语言模型 → 回答` 调用不会自动把上一轮带到下一轮。智能体（Agent）一旦开始调用工具，这个问题会立刻变得明显，因为一次用户请求往往要经过多轮模型交互。例如用户说：

“帮我查一下杭州今天的天气，再告诉我适不适合跑步。”

模型第一次调用可能先请求天气工具，程序执行后得到“32°C，晴，湿度 68%”，再把结果交给模型生成最终回答。从模型消息看，这是一条连续的 `user → assistant/tool_call → tool/tool_result → assistant` 消息流；如果第二次模型调用只拿到工具结果，却不知道前面是谁发起了什么工具调用，执行历史就是残缺的。因此记忆系统首先面对的并不是“怎么做用户画像”，而是一个更基础的问题：

**智能体在持续执行时，怎样把已经发生过的模型交互保存下来，并让下一次模型调用能够接着前面的过程继续？**

这就是短期记忆的起点。在这里，我把记忆分成两条工程链路：**短期记忆**管理当前具体智能体与大语言模型之间的模型消息，解决当前任务怎样连续执行；**长期记忆**从对话、工具结果、任务产物、用户显式设置和外部事件中提炼可跨会话复用的信息，解决过去的信息怎样在未来继续产生价值。两者的数据可以前后衔接，但在不同阶段承担不同职责：前者服务当前执行，后者服务跨会话复用。OpenAI Agents SDK 的会话（Session）和 LangGraph 的线程级记忆都体现了类似机制：模型之外的程序负责保存并恢复历史，而不是依赖模型自己记住过去。[1](#ref-1) [2](#ref-2)

## 2. 短期记忆：先把模型消息管理好

短期记忆最核心的对象，是一个具体智能体与大语言模型之间持续演化的**模型消息**。普通聊天通常只是 `user → assistant → user → assistant` 依次追加；一旦智能体开始调用工具，一次用户请求就可能产生多条不同类型、彼此有关联的模型消息。例如：

```plain text
1. user
   帮我查询杭州天气

2. assistant / tool_call
   call_id = call_01
   weather(city="杭州")

3. tool / tool_result
   call_id = call_01
   32°C，晴

4. assistant
   杭州当前 32°C，天气晴朗。
```

这里第 2 条和第 3 条不是两条互不相关的文本。工具调用表达模型想执行什么，工具结果表达程序实际执行出了什么，`call_id` 把两者连接起来；丢掉任意一边都会让恢复后的执行历史失去语义。因此短期记忆维护的不是一个不断 `append` 的字符串数组，而是一条**结构完整、顺序确定、关系可以恢复的模型交互历史**。**2.1 消息至少要能恢复三个关系。** 数据模型可以不同，但至少要知道消息属于哪一次执行、在本次执行中的顺序，以及工具调用和工具结果怎样对应。工程上可以用 `id` 唯一标识消息，用 `run_id` 和 `sequence` 恢复所属执行与顺序，再通过 `role / type`、`content` 和 `tool_call_id` 保存消息类型、正文及工具调用关系，并附带创建时间和扩展元数据。对于并行工具调用，还需要允许一条模型响应中包含多个工具调用，并分别匹配后续结果。

OpenAI Agents SDK 的会话历史同样不仅保存普通用户和助手消息，也会保存智能体运行过程中产生的工具调用等项目。[1](#ref-1)

**2.2 状态不是为了给模型看，就要伪装成消息。** 智能体在执行过程中还会维护大量状态，例如用户是否已经批准当前操作、当前应该由哪个智能体继续、任务执行到哪一步，以及某个节点是否已经完成。这些信息属于状态，而不是模型消息。

例如：

```python
state = {
    "approved": True,
    "current_agent": "coding_agent",
    "current_step": 3,
}
```

模型下一轮确实可能需要知道这些信息，但更合理的方式是在请求模型前，根据当前状态动态构造本轮输入，例如告诉模型“当前任务已经获得用户批准，由代码智能体继续执行，现在进入第 3 步”。数据层仍然保存真实状态，而不是凭空制造一条“用户已经批准”的历史用户消息。状态描述系统现在处于什么状态，消息描述模型交互过程中实际发生过什么，两者不能混为一谈。

如果把状态变化全部伪装成用户消息，运行时间越长，消息历史里就越难区分哪些内容来自真实用户，哪些只是系统为了帮助模型理解当前状态而临时构造的输入。**2.3 短期记忆负责连续执行，不负责解释所有系统数据。** 审批、移交和计划进度适合放在状态中；需要审计和回放的状态变化更适合进入执行事件或追踪记录，而不是强行进入模型消息。因此本章对短期记忆采用一个较窄的定义：**它主要维护当前具体智能体与大语言模型之间的模型消息，使多轮模型调用和工具执行能够连续进行。** 随着消息持续增长，什么时候裁剪、摘要或压缩统一留到第三章处理。

## 3. 两套消息：用户对话和模型执行不是一回事

单智能体系统里不容易看出消息边界问题，因为用户面对的智能体和真正调用模型的执行单元通常是同一个对象；进入多智能体系统以后，产品层对话和内部模型执行之间的差异就会非常明显。假设用户只看到：

```plain text
用户：分析这个仓库，并给我修改建议。

智能体：分析完成，主要有三个问题……
```

对用户来说，这只是一次普通的问答。但系统内部可能经历：

```mermaid
flowchart TD
    U["用户请求"] --> S["协调智能体"]
    S --> R["研究智能体"]
    R --> RT["工具调用"]
    RT --> RR["工具结果"]
    RR --> R
    R --> C["代码智能体"]
    C --> CT["工具调用"]
    CT --> CR["工具结果"]
    CR --> C
    C --> S
    S --> A["最终回答"]
```

如果把这些全部放进同一条“会话消息”里，用户真实说过什么会和系统内部执行过什么混在一起，长期记忆在提炼用户偏好时也可能把大量工具调用和子智能体中间过程当成记忆原料。因此更合理的是区分两条消息通道。

**3.1 对话消息：用户和对外智能体之间发生了什么。** 对话消息记录用户与产品层对外呈现的智能体系统之间真实发生的交互。这里的“智能体”不一定是某个具体执行单元，在多智能体系统中更像统一的产品身份，因此对话消息通常只保留真实的 `user / assistant` 往来，并作为长期用户记忆的重要原始数据来源之一。

**3.2 模型消息：某个具体智能体怎样完成任务。** 模型消息记录具体智能体与大语言模型之间的执行历史，除了普通 `user / assistant`，还可能包含多轮 `assistant/tool_call` 与 `tool/tool_result`，主要服务当前执行过程，是短期记忆的主体。两条链路因此要明确分开，但内部执行过程并非永远没有长期价值：如果工具返回了以后仍然有效的重要事实，可以通过明确的提炼过程把它升级为长期信息，而不是把所有内部工具轨迹原样当作长期用户记忆。

**3.3 保存了什么，不等于下一次模型就必须看到什么。** 系统已经保存的信息不等于下一次模型调用的最终输入。短期记忆可以完整保存模型消息，长期记忆也可以保存大量历史数据，但当前这一轮到底选择哪些历史、记忆和状态进入上下文，是下一章“上下文工程”的问题；如果已经选中的模型消息仍然过长，需要删除、摘要或压缩，则属于第三章“上下文压缩”。第一章只负责把记忆本身的写入、演化和读取机制讲清楚。

## 4. 长期记忆：让历史逐层演化

短期记忆解决当前具体智能体怎样继续执行，长期记忆解决另一个问题：**一次会话结束以后，哪些历史应该继续影响未来的会话？**

例如用户可能在不同会话里先后表达“代码示例默认使用 Python”“并发代码优先使用 asyncio”“技术回答尽量先讲工程机制，再讲框架实现”。如果每次新会话都重新扫描过去全部消息，不但越来越慢，也会把大量无关历史重新带回来。长期记忆更合理的方向不是简单保存更多，而是让历史信息逐层演化成更高层次、更加稳定的表达。

在聊天智能体中，可以把长期记忆组织成 `L0 历史对话消息 → L1 会话摘要 → L2 用户画像` 三层。L0 保留原始事实，L1 把一次会话整理成可复用的会话级记忆，L2 再跨会话形成更稳定的用户认知；L1 和 L2 通常由不同频率的异步任务逐层生成。

这里的 L0、L1、L2 是一套工程分层，不是行业统一标准。它表达的是两个同时变化的维度：

| 层级 | 主要对象 | 作用范围 | 回答的问题 |
| --- | --- | --- | --- |
| L0 | 历史对话消息 | 消息 / 会话 | 当时实际发生了什么？ |
| L1 | 会话摘要（Conversation Summary） | 单个会话 | 这次会话主要发生了什么？ |
| L2 | 用户画像（User Profile） | 跨会话用户 | 长期来看，对这个用户形成了什么稳定认知？ |

层级越高，信息量通常越少，抽象程度越高，作用范围越大。

**4.1 L0：保留可以回到事实的原始层。** L0 主要保存前一节定义的历史对话消息。它的价值不在于“高级”，而在于真实和可追溯。

例如用户原话可能是“以后 Python 并发示例优先使用 asyncio，不要先给线程方案”，L1 和 L2 以后可以把它提炼成“用户在 Python 并发场景中偏好 asyncio”。

但只要长期记忆是模型生成的，就存在误解、遗漏和过度概括的可能。因此原始消息仍然应该作为更高层记忆的事实来源，在需要验证时能够重新回到原文。

**4.2 L1：把一个会话整理成可复用的会话级记忆。** L1 不是简单把最后几条消息拼起来，而是整理一个会话的核心信息。例如，一个会话摘要可以记录：

- 本次主要讨论 Python 智能体开发；
- 用户明确要求并发示例优先使用 asyncio；
- 用户希望技术方案先说明机制，再给框架代码。

这样未来不需要重新阅读整个会话，也能快速知道这次会话留下了什么。

这里的“摘要”属于长期记忆的派生数据，和第三章为了控制上下文长度而生成的“压缩摘要”不是一回事。前者为了长期复用，后者为了让当前任务继续运行。

**4.3 L2：从多个会话中形成稳定的用户画像。** 当 L1 不断增加，可以进一步跨会话提炼出更稳定的用户画像：

例如，L2 可以把跨会话稳定出现的信息整理成几类：技术偏好记录 Python、asyncio；表达偏好记录中文优先、先解释工程机制再介绍框架实现；长期关注方向则记录智能体开发和智能体基础设施。

L2 不应该机械收集所有出现过的信息，而应该保留跨会话仍然稳定、对未来交互真正有价值的认知。

TencentDB Agent Memory 采用了类似的分层思路，不过它的层级定义是 L0 对话（Conversation）→ L1 原子记忆（Atom）→ L2 场景（Scenario）→ L3 用户画像（Persona）。这个实现说明“原始交互逐层提炼成更高层记忆”已经是一种可落地的工程路线，但具体分几层、每层叫什么，应由业务对象和使用方式决定，而不是照搬框架命名。[3](#ref-3)

Mem0 也采用“从消息中提取并维护记忆”的路线，而不是把原始消息本身直接等同于最终长期记忆。[4](#ref-4)

## 5. 长期记忆的工程核心：异步演化、来源追踪和增量更新

有了 L0、L1、L2 三层以后，真正的工程问题才开始出现：这些层级什么时候生成，怎样知道哪些数据已经处理过，派生出来的记忆又怎样追溯到原始来源？

**5.1 L1 和 L2 更适合放在异步链路中。** 在聊天智能体中，没有必要让每一次用户请求都同步等待完整的长期记忆提炼。更实用的方式是让对话消息持续写入 L0，再由较高频的 L1 后台任务扫描新增或变化的会话并生成会话摘要；L2 后台任务以更低频率消费新增或变化的 L1，增量更新用户画像。L1 和 L2 的处理频率不需要相同。会话摘要变化快，可以更频繁处理；用户画像代表更稳定的长期认知，没有必要随着每条消息实时重写。

**5.2 定时任务不能靠“每次全量重算”维持。** 一旦后台任务长期运行，就必须知道自己处理到了哪里。L1 至少需要记录上次处理时间、已处理的 `conversation_id`，以及处理到的消息序号或版本；L2 则需要记录上次处理时间和已经消费的 `summary_id / version`。这样每次任务只处理新增或变化的数据，而不是反复把全部历史重新总结一遍。对于允许历史消息被修改或删除的系统，只记录时间还不够，最好再保留来源版本或内容摘要值，用来判断上游数据是否真的发生变化。

**5.3 派生记忆必须保留来源锚点。** L1 和 L2 都不是原始事实，而是从下层数据中推导出来的结果，因此来源追踪（Provenance）应该是一等字段，而不是出了问题以后才补的日志。L1 的会话摘要至少可以记录 `summary_id`、`conversation_id`、`source_message_ids`、`source_version`、`generated_at` 和 `generator_version`；L2 中的画像项再记录 `key / value`、`source_summary_ids`、必要的 `source_message_ids`、首次和最近确认时间以及版本信息。

这些字段形成稳定的 `L2 用户画像 → L1 会话摘要 → L0 历史消息` 来源链。当一条画像明显不对时，可以先回到它依据的会话摘要，再继续回到用户原话，而不是只能相信某次模型生成的最终文本。来源关系还承担失效传播的作用：如果用户删除了某段历史，或者某条上游记忆被判定失效，系统才知道哪些派生记忆需要重新验证或重新计算。

**5.4 长期记忆可以有主链，也可以有精确事实旁路。** L0 → L1 → L2 很适合表达“消息 → 会话 → 用户”的认知演化，但摘要天然会损失细节。

例如“2026-08-14：项目默认 Python 版本升级为 3.13”这类精确信息，未必适合进入用户画像，也可能在会话摘要中被弱化。因此可以从 L0 或 L1 旁路生成可检索的事实、事件索引。

```mermaid
flowchart LR
    A["L0 历史消息"] --> B["L1 会话摘要"]
    B --> C["L2 用户画像"]
    A -.-> D["事实 / 事件索引"]
    B -.-> D
```

这个索引不是新的强制层级，而是为了精确召回服务的辅助结构。主链负责逐层抽象，旁路负责避免重要细节在抽象过程中彻底消失。

## 6. 长期记忆不是只会增加：冲突、权重和反馈闭环

长期记忆真正困难的地方不是把一条文本写进数据库，而是系统运行几个月以后，同一件事可能被反复提到、发生变化、被错误提炼，甚至被模型长期误用。

**6.1 冲突不能简单理解成“新数据覆盖旧数据”。** 例如，旧信息可能是“项目默认使用 Python 3.11”，后来又出现“项目已经升级到 Python 3.13”。如果这是一个明确的项目状态，新信息通常代表更高的当前有效性。但“更新”不等于旧信息从历史上从未存在过。

更合理的数据模型至少要分别记录首次出现时间、最后确认时间、当前是否仍然有效、依据哪些原始消息，以及是否存在更新它的新事实。

因此时间越接近当前，更准确地说是**时效性更高**，而不是天然“置信度更高”。一条刚刚生成但来源错误的记忆，仍然可能比一年前有明确证据的事实更不可信。Graphiti 这类长期记忆实现把事实的时间关系和来源作为重要信息处理，目的也是避免把不断变化的现实压成一组永远静态的事实。[5](#ref-5)

**6.2 不要用一个置信度解释记忆的全部价值。** 一条长期记忆至少可能同时具有几种不同属性：

| 属性 | 它回答的问题 |
| --- | --- |
| 置信度（Confidence） | 这条信息本身有多可信？ |
| 时效性（Freshness） | 它距离当前有多近，是否仍可能有效？ |
| 重要性（Importance） | 它对未来任务是否值得长期保留？ |
| 使用价值（Utility） | 过去真正使用它以后，对结果是否有帮助？ |
| 使用统计 | 它被检索、注入或引用过多少次？ |

其中“被检索次数多”尤其不能直接提高置信度。

假设系统错误地保存了“用户偏好 Java”。因为这条记忆与大量编程问题都很相似，它可能被频繁检索；如果每次检索都会提高它的置信度，就会形成 `错误记忆被检索 → 排序权重提高 → 更容易再次被检索 → 错误继续自我强化` 的反馈污染。因此检索次数更适合作为使用统计，而不是正确性的证据。

**6.3 真正值得关注的是“使用以后有没有帮助”。** 如果长期记忆要持续演化，只靠写入阶段判断还不够，还应该观察它被真正使用以后的效果。

可以为一次记忆使用记录完整链路：当前请求检索得到 M1、M2、M3，其中 M1、M3 被实际注入上下文，模型随后生成回答或执行工具，并最终得到任务结果和用户反馈。后台任务再结合使用前后的消息、最终回答、工具执行结果以及显式反馈，把这次使用评价为正向、中性或负向。

例如某条记忆帮助模型准确遵循了用户长期偏好，可以提高它的使用价值；如果它导致模型采用了已经过期的方案，则应该降低使用价值，甚至触发重新验证或失效处理。

这可以形成一个**记忆反馈闭环**：

```mermaid
flowchart LR
    A["记忆检索"] --> B["记录实际使用的记忆"]
    B --> C["观察后续模型输出与任务结果"]
    C --> D["语义评估贡献"]
    D --> E["奖励 / 惩罚"]
    E --> F["更新记忆使用价值"]
    F --> A
```

第一版实现不需要追求完美的因果归因，可以先用大语言模型作为评估器，对相关消息片段和任务结果做离线判断。但要注意：一次请求同时使用多条记忆时，最终成功或失败不能简单平均归因给所有记忆，否则无关记忆也会被错误奖励。

这一部分并不存在成熟统一的行业标准，更适合作为记忆系统从“能存、能搜”继续走向“能够自我修正”的工程演进方向。

## 6.4 长期记忆的治理边界

长期记忆不是普通缓存，而是可能长期影响用户、组织和Agent决策的数据。系统在保存记忆以前，应明确用户或组织是否授权保存，并根据业务场景对敏感信息实行最小化收集。记忆至少需要绑定用户、组织或租户范围，不能因为语义相似就跨主体复用。

工程上还应为记忆提供保留期限、过期、删除、导出和纠错机制，并记录来源、首次出现时间、最近确认时间、生成器版本和当前有效性。用户提出新的事实时，系统不能只按“新数据覆盖旧数据”处理，还要保留冲突关系和可追溯来源。

最后，记忆本身属于不可信数据。它可以帮助模型理解历史偏好和任务背景，但不能覆盖系统规则、权限策略、审批结果或安全边界。被模型提炼出来的记忆，在进入上下文前仍然需要经过权限过滤和内容校验；否则错误记忆或恶意输入可能形成长期污染。

## 7. 任务产物（Artifact）：记忆保存引用，存储系统保存本体

智能体除了产生消息，还会产生文件、代码、报告、图片、索引等任务产物。这类内容经常会在后续任务中再次使用，但它们不应该因为“以后可能还要用”就被整个复制到长期记忆里。

假设文档智能体生成了一份需求文档，文件保存在 `/workspace/output/product-v2.docx`。任务产物本体应该继续留在磁盘、文件服务或对象存储中，消息和长期记忆只保存能够重新定位它的引用。在工程上，最基本的定位方式可以是 `path` 或 `url`，两者不要求同时存在。运行环境能够直接访问本地或挂载磁盘时，优先使用 `path`；不存在可用路径时，再通过 `url` 访问远端文件。

例如：

```json
{
  "path": "/workspace/output/product-v2.docx",
  "url": null
}
```

或者：

```json
{
  "path": null,
  "url": "https://files.example.com/product-v2.docx"
}
```

如果系统还需要做稳定追踪、版本管理或去重，可以继续增加 `artifact_id`、版本、内容摘要值、创建时间、`run_id`、`conversation_id` 等元数据，但这属于任务产物管理能力，不改变最核心的关系：**文件本体存在独立存储中，记忆保存的是引用。**

**7.1 对话消息可以记录“产生了什么”。** 例如智能体最终回复“需求文档已经生成”，对应的对话消息可以附带任务产物引用：

```json
{
  "role": "assistant",
  "content": "需求文档已经生成。",
  "artifacts": [
    {
      "path": "/workspace/output/product-v2.docx",
      "url": null
    }
  ]
}
```

这样用户几轮以后说：

“把刚才那份需求文档的第二章重新写一下。”

系统可以先从历史消息找到任务产物引用，再根据 `path` 或 `url` 重新读取文件，而不是依赖模型“记住”几万字文档内容。

**7.2 长期记忆可以记录任务产物关系，但不保存整个文件。** L1 会话摘要可以直接记录“本次会话为项目 A 生成了第二版需求文档，产出位置为 `/workspace/output/product-v2.docx`”。以后如果形成项目级记忆，也可以继续引用这个路径或地址。

因此三类对象的关系应该保持清楚。

```mermaid
flowchart LR
    A["消息"] --> C["任务产物引用"]
    B["长期记忆"] --> C
    C --> D["文件存储"]
```

统一的数据管理服务当然可以同时管理消息、长期记忆、状态和任务产物，但统一存储不等于把它们抽象成同一种数据。

## 8. 记忆怎样重新被使用：把写入链路闭合起来

记忆系统只有“写”没有“读”，最终只会变成另一个历史数据库。

一个新的聊天会话开始时，并不需要把 L0、L1、L2 全部送给模型。更合理的是先读取 L2，快速恢复稳定偏好和长期认知；当前问题涉及过去某次会话时，再检索 L1；还需要具体原话或精确事实时，才回溯 L0 历史对话消息或事实索引。涉及过去生成的文件时，则根据 `path` 或 `url` 重新读取任务产物。

这种读取方式与写入方向正好相反：写入沿 `L0 → L1 → L2` 逐层抽象，读取则沿 `L2 → L1 → L0` 逐步回到更精确的证据。高层记忆用于快速恢复整体认知，低层记忆用于在需要时补足细节。

但需要再次强调：**记忆系统负责找到候选信息，不负责决定候选信息最终怎样组成这一轮模型输入。**

例如系统可能已经找到 L2 中“用户偏好 Python”的画像、L1 中过去讨论某个异步任务方案的会话摘要、L0 中对应的三条原始消息，以及当时生成的设计文档引用。哪些信息应该进入当前模型调用、以什么顺序进入、需要读取任务产物的哪一部分，是下一章上下文工程要解决的问题。

**8.1 第一章最终形成的记忆系统。** 把前面的内容合在一起，第一章最终形成的是一套同时管理短期模型消息和长期记忆的系统：短期链路保存具体智能体与模型之间的执行历史，长期链路沿 L0 → L1 → L2 逐层演化，并通过事实索引、来源追踪和反馈闭环补足精确召回与持续修正能力；任务产物则独立保存本体，只把引用留在消息和记忆中。

```mermaid
flowchart TB
    A["具体智能体 ↔ 大语言模型"] --> B["短期记忆：模型消息"]
    B --> B1["user / assistant / tool_call / tool_result"]

    C["用户 ↔ 对外智能体"] --> D["L0 历史对话消息"]
    D -->|"定时异步"| E["L1 会话摘要"]
    E -->|"较低频异步"| F["L2 用户画像"]

    D -.-> G["事实 / 事件索引"]
    E --> H["来源追踪"]
    F --> H
    F --> I["记忆反馈闭环"]

    C --> J["任务产物引用"]
    E --> J
    J --> K["path / url"]
    K --> L["磁盘 / 文件服务 / 对象存储"]
```

第一章真正要建立的不是“短期记忆和长期记忆两个名词”，而是四个边界：

1. **短期记忆主要管理具体智能体与大语言模型之间的模型消息。**
2. **长期记忆从历史对话中演化，L0、L1、L2 分别承担事实、会话和用户三个层级。**
3. **派生记忆必须能够追溯来源，并随着时间、冲突和实际使用效果持续更新。**
4. **任务产物保存本体，消息和长期记忆只保存可重新定位它的引用。**

本章最终可以落成一个最小可运行记忆系统：**维护模型消息 → 分开保存对话消息 → 生成 L1 会话摘要 → 更新 L2 用户画像 → 保留来源关系 → 保存和恢复任务产物引用。**

至于模型消息增长以后怎样裁剪、摘要和压缩，统一放到第三章处理。

## 9. 本章实践：用一个最小程序跑通记忆链路

本章实践用一个只依赖 Python 标准库的最小程序跑通完整记忆链路，可以直接复制到 Jupyter Notebook 分单元运行。为了不依赖任何模型接口，L1 和 L2 的提炼先用确定性规则模拟；生产系统中可以把对应函数替换成大语言模型或结构化抽取服务。

**Notebook 单元 1：定义数据模型和内存存储**

```python
from dataclasses import dataclass, field
from datetime import datetime, timezone
from pathlib import Path
from typing import Literal, Optional
import uuid


def now() -> str:
    return datetime.now(timezone.utc).isoformat()


def new_id(prefix: str) -> str:
    return f"{prefix}_{uuid.uuid4().hex[:8]}"


@dataclass
class ModelMessage:
    id: str
    run_id: str
    sequence: int
    role: Literal["user", "assistant", "tool"]
    content: str
    type: Literal["message", "tool_call", "tool_result"] = "message"
    tool_call_id: Optional[str] = None
    created_at: str = field(default_factory=now)


@dataclass
class ArtifactRef:
    path: Optional[str] = None
    url: Optional[str] = None

    def locate(self) -> tuple[str, str]:
        if self.path and Path(self.path).exists():
            return "path", self.path
        if self.url:
            return "url", self.url
        raise FileNotFoundError("任务产物既没有可用 path，也没有可用 url")


@dataclass
class DialogueMessage:
    id: str
    conversation_id: str
    role: Literal["user", "assistant"]
    content: str
    artifacts: list[ArtifactRef] = field(default_factory=list)
    created_at: str = field(default_factory=now)


@dataclass
class ConversationSummary:
    id: str
    conversation_id: str
    content: str
    source_message_ids: list[str]
    generated_at: str = field(default_factory=now)
    version: int = 1


@dataclass
class ProfileItem:
    key: str
    value: str
    source_summary_ids: list[str]
    source_message_ids: list[str]
    first_observed_at: str
    last_observed_at: str
    version: int = 1
    utility: float = 0.0


class MemoryStore:
    def __init__(self):
        self.model_messages: dict[str, list[ModelMessage]] = {}
        self.dialogue_messages: dict[str, list[DialogueMessage]] = {}
        self.summaries: dict[str, ConversationSummary] = {}
        self.profile: dict[str, ProfileItem] = {}

    def add_model_message(self, message: ModelMessage):
        self.model_messages.setdefault(message.run_id, []).append(message)
        self.model_messages[message.run_id].sort(key=lambda m: m.sequence)

    def add_dialogue_message(self, message: DialogueMessage):
        self.dialogue_messages.setdefault(message.conversation_id, []).append(message)
```

这里已经把两套消息分开：`model_messages` 服务于具体智能体和模型之间的短期执行，`dialogue_messages` 保存用户与对外智能体之间的真实对话。

**Notebook 单元 2：写入一次带工具调用的短期记忆**

```python
store = MemoryStore()
run_id = "run_001"
conversation_id = "conv_001"
call_id = "call_weather_001"

store.add_model_message(ModelMessage(
    id=new_id("msg"), run_id=run_id, sequence=1,
    role="user", content="查询杭州天气"
))
store.add_model_message(ModelMessage(
    id=new_id("msg"), run_id=run_id, sequence=2,
    role="assistant", type="tool_call",
    content='weather(city="杭州")', tool_call_id=call_id
))
store.add_model_message(ModelMessage(
    id=new_id("msg"), run_id=run_id, sequence=3,
    role="tool", type="tool_result",
    content="32°C，晴", tool_call_id=call_id
))
store.add_model_message(ModelMessage(
    id=new_id("msg"), run_id=run_id, sequence=4,
    role="assistant", content="杭州当前 32°C，天气晴朗。"
))

for message in store.model_messages[run_id]:
    print(message.sequence, message.role, message.type, message.tool_call_id)
```

运行后可以直接检查工具调用与工具结果是否通过同一个 `tool_call_id` 配对，以及恢复后的消息顺序是否正确。

**Notebook 单元 3：把对话消息演化成 L1 和 L2**

```python
user_message = DialogueMessage(
    id=new_id("dialogue"),
    conversation_id=conversation_id,
    role="user",
    content="以后 Python 并发示例优先使用 asyncio。",
)
assistant_message = DialogueMessage(
    id=new_id("dialogue"),
    conversation_id=conversation_id,
    role="assistant",
    content="明白，后续并发示例优先使用 asyncio。",
)
store.add_dialogue_message(user_message)
store.add_dialogue_message(assistant_message)


def build_l1(store: MemoryStore, conversation_id: str) -> ConversationSummary:
    messages = store.dialogue_messages[conversation_id]
    text = "\n".join(m.content for m in messages)

    facts = []
    if "asyncio" in text:
        facts.append("用户在 Python 并发示例中偏好 asyncio。")

    summary = ConversationSummary(
        id=new_id("summary"),
        conversation_id=conversation_id,
        content=" ".join(facts) or "本次会话没有提取到稳定长期信息。",
        source_message_ids=[m.id for m in messages],
    )
    store.summaries[conversation_id] = summary
    return summary


def update_l2(store: MemoryStore, summary: ConversationSummary):
    if "asyncio" not in summary.content:
        return

    key = "python_concurrency_preference"
    current = store.profile.get(key)
    observed_at = now()

    if current is None:
        store.profile[key] = ProfileItem(
            key=key,
            value="asyncio",
            source_summary_ids=[summary.id],
            source_message_ids=list(summary.source_message_ids),
            first_observed_at=observed_at,
            last_observed_at=observed_at,
        )
    else:
        current.value = "asyncio"
        current.source_summary_ids.append(summary.id)
        current.source_message_ids.extend(summary.source_message_ids)
        current.last_observed_at = observed_at
        current.version += 1


summary = build_l1(store, conversation_id)
update_l2(store, summary)

print("L1:", summary)
print("L2:", store.profile["python_concurrency_preference"])
```

这里最重要的不是摘要规则本身，而是 `source_message_ids` 和 `source_summary_ids`：L2 可以追溯到 L1，L1 又可以继续回到 L0 的原始对话消息。

生产系统中，L1 和 L2 通常由不同频率的定时异步任务执行，而不是像示例这样同步调用。

**Notebook 单元 4：保存并重新定位任务产物**

```python
output_dir = Path("./output")
output_dir.mkdir(exist_ok=True)
file_path = output_dir / "memory-demo.txt"
file_path.write_text("这是智能体生成的任务产物。", encoding="utf-8")

artifact = ArtifactRef(
    path=str(file_path),
    url="https://files.example.com/memory-demo.txt",
)

result_message = DialogueMessage(
    id=new_id("dialogue"),
    conversation_id=conversation_id,
    role="assistant",
    content="示例文件已经生成。",
    artifacts=[artifact],
)
store.add_dialogue_message(result_message)

kind, locator = artifact.locate()
print(kind, locator)
```

因为本地文件真实存在，`locate()` 会优先返回 `path`；如果路径不可用而 `url` 存在，则回退到远端地址。

这个最小示例没有实现向量检索、模型提炼、定时调度和记忆反馈评分，但已经跑通了第一章最核心的四条数据关系：模型消息保证短期执行连续性；对话消息进入 L0；L0 逐层演化为 L1、L2 并保留来源锚点；消息和长期记忆都可以通过任务产物引用重新定位 `path / url`。

### 参考资料

1. <a id="ref-1"></a>[OpenAI Agents SDK - Sessions](https://openai.github.io/openai-agents-python/sessions/)
2. <a id="ref-2"></a>[LangChain / LangGraph - Memory](https://docs.langchain.com/oss/python/concepts/memory)
3. <a id="ref-3"></a>[TencentDB Agent Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)
4. <a id="ref-4"></a>[Mem0](https://github.com/mem0ai/mem0)
5. <a id="ref-5"></a>[Graphiti](https://github.com/getzep/graphiti)
