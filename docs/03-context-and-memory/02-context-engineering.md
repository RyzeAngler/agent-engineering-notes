# 第二章 上下文工程（Context Engineering）：一次模型调用到底应该看到什么

## 1. 上下文工程发生在模型调用之前

第一章解决了“信息怎样留下来”，第二章要处理的是“这些信息怎样进入一次真实模型调用”。大语言模型（LLM）并不能直接读取智能体系统里的数据库、状态对象、文件目录或知识库。例如用户说：

“根据我刚上传的设计文档，再结合这个项目过去的约束，给我一个修改方案。”

系统内部此时可能同时拥有当前用户输入、当前智能体的模型消息、任务状态、长期记忆、项目知识库、刚上传的 `design.pdf`、当前可用工具，以及之前生成的任务产物。但这些信息只是“系统拥有”，并不意味着模型已经看到。在真正请求模型之前，系统还要完成一次信息构造：决定哪些内容需要取回和过滤、哪些结构化数据需要转换、哪些能力应该作为工具定义发送，以及这些内容最终放在模型请求的什么位置。

```mermaid
flowchart LR
    A["系统当前拥有的信息"] --> B["上下文构建器"]
    B --> C["选择"]
    B --> D["取回"]
    B --> E["转换"]
    B --> F["放置"]
    C --> G["模型输入"]
    D --> G
    E --> G
    F --> G
    G --> H["大语言模型（LLM）"]
```

因此，上下文工程（Context Engineering）并不只是“把提示词写好”。它真正处理的是：**一次模型调用发生之前，系统应该让模型看到什么，以及这些信息最终以什么形式进入模型请求。**

## 2. 先区分“候选上下文”和“模型上下文”

一次模型调用前，系统当前能够使用的信息通常比模型真正需要的信息多得多。为了避免把不同来源混成一团，可以先把它们视为**候选上下文**，再根据当前任务收敛成真正进入模型的内容。常见来源可以分成几类：

| 来源 | 典型内容 | 解决的问题 |
| --- | --- | --- |
| 指令 | 系统提示词、智能体规则、技能 | 模型应该怎样行动 |
| 当前输入 | 用户这一轮真正提出的问题 | 这一次要解决什么 |
| 历史模型消息 | 当前智能体与模型之间的历史 `messages`，其中已经包含历史 `user / assistant / tool_call / tool_result` | 前面的模型交互已经发生过什么 |
| 任务状态 | 当前步骤、审批状态、执行进度 | 系统现在处于什么状态 |
| 长期记忆 | 用户偏好、历史摘要、稳定事实 | 过去有哪些信息值得复用 |
| 长期知识 | 企业知识库、产品文档、代码知识 | 外部世界有哪些相关知识 |
| 任务文件 | 当前会话或任务临时上传的文件 | 当前任务突然出现了哪些材料 |
| 工具 | 工具名称、说明和参数结构 | 模型现在能够执行什么动作 |
| 任务产物 | 已生成的文件、代码、报告 | 过去已经交付了什么结果 |

这些信息都可能与当前任务有关，但**候选上下文不等于模型上下文**。这里要先澄清一个边界：历史工具调用和工具结果已经属于历史模型消息，不应该在构建下一次请求时再作为一份独立数据加载处理；表里的“工具”只指本次请求通过 `tools[]` 声明给模型的可用能力。例如用户现在问的是一个 Python 并发问题，长期记忆里关于语言偏好的内容虽然真实，却没有必要进入这一轮模型请求；一个刚上传的 80 页 PDF 虽然与任务相关，也不意味着要把全文直接发送给模型。

所以第二章真正要解决的是把“系统拥有很多信息”逐步收敛成“当前这一次模型调用真正需要看到的信息”，而不是把“系统有什么”直接等同于“模型看到什么”。

## 3. 上下文构建器：选择、取回、转换和放置

如果把候选信息直接做字符串拼接：

```python
context = (
    system_prompt
    + history
    + memories
    + rag_results
    + file_context
    + tool_results
)
```

程序虽然能运行，但很快会失去边界：哪些内容来自用户，哪些来自状态，哪些是长期记忆，哪些是文件检索结果，最终都变成一大段文本。更合理的是在模型调用链路中建立一个独立的**上下文构建器**。它负责选择当前需要哪些来源、调用这些来源取得结果、把结构化信息转换成模型可理解的表达，并决定这些内容最终进入指令、当前输入、历史消息还是工具定义。

最终形成的不是一段模糊的 `context` 字符串，而是一份准备发送给模型的请求：其中包含指令、历史消息、本轮动态输入和工具定义。这个边界非常重要：**上下文工程的产物不是“更多信息”，而是一份经过选择和组织的模型输入。**

这里的“取回”也要注意职责边界。上下文构建器可以决定这一轮是否需要调用记忆、知识库或任务文件服务，并把当前问题、用户、会话、任务等作用域传给它们；但具体的向量检索、关键词召回、重排、时效性判断和冲突处理，应该由对应的数据源自己完成。上下文构建器接收的是这些系统已经整理好的结果，再负责跨来源组合、格式转换和空间分配。

在代码里，这个关系更接近：

```python
messages = message_store.load(agent_id=agent_id, run_id=run_id)
state_context = state_renderer.render(state)
memory_context = memory.search(user_id=user_id, query=current_input)
knowledge_context = knowledge.retrieve(query=current_input, filters=knowledge_scope)
file_context = task_files.search(
    query=current_input,
    file_ids=[file["file_id"] for file in files if file["status"] == "ready"],
)
```

不同数据源不一定要共用完全相同的存储结构，但进入上下文构建器以后，最好能适配成一类简单的上下文项，例如：

```python
@dataclass
class ContextBlock:
    source_type: str
    source_id: str
    content: str
    score: float | None = None
    metadata: dict = field(default_factory=dict)
```

`score` 只是数据源返回的辅助信息，不要求所有来源都有。真正重要的是保留 `source_type / source_id / metadata`，这样模型输入中的某段内容以后还能追溯回长期记忆、知识片段、任务文件或任务产物。

## 4. 长期记忆怎样进入上下文

第一章已经解决了长期记忆怎样保存和演化，但“系统记住了”并不意味着“每轮都要告诉模型”。

例如长期记忆系统可能已经保存“用户偏好 Python”“并发示例优先使用 asyncio”“喜欢长距离徒步”“当前正在求职智能体开发岗位”等信息。当用户问：

“帮我写一个 Python 异步任务队列。”

与当前任务直接相关的可能只有前两条。因此从记忆到模型输入之间还需要一层选择：

```mermaid
flowchart LR
    A["当前用户输入"] --> B["记忆服务"]
    B --> C["检索候选记忆"]
    C --> D["相关性 / 时效性 / 冲突处理 / 排序"]
    D --> E["返回本轮可用记忆"]
    E --> F["上下文构建器"]
```

这里要保持第一章和第二章的职责边界。记忆系统负责保存、演化、检索、排序，并处理记忆自身的时效性和冲突；上下文工程负责决定这一轮是否需要调用记忆，以及记忆服务返回的结果怎样与其他信息一起组成模型输入。

实际调用可以抽象成：

```python
memory_items = memory.search(
    user_id=user_id,
    query=current_input,
    limit=5,
)
```

记忆服务返回的结果不应该只有一段字符串，至少还要保留来源和用于判断的元数据：

```python
[
    {
        "memory_id": "mem_1024",
        "content": "并发代码示例优先使用 asyncio。",
        "score": 0.91,
        "updated_at": "2026-08-10T09:30:00Z",
        "source_summary_ids": ["summary_18"],
    }
]
```

这里的 `score`、时效性和冲突结果由记忆系统产生。上下文构建器通常不会再对这些记忆重新做一次向量检索，而是把已经返回的记忆按当前请求的表达方式组织进去。例如最终可以渲染成：

```plain text
<user_memory>
- 并发代码示例优先使用 asyncio。
</user_memory>
```

如果当前任务完全不依赖历史个性化信息，例如纯数学计算，也可以根本不调用长期记忆。**是否调用某个上下文来源，是上下文工程的决策；这个来源内部怎样检索和排序，是数据源自己的职责。**

## 5. 长期知识怎样进入上下文：知识库检索

长期知识和长期记忆不是一回事。记忆主要来自智能体过去的运行和交互；知识库通常保存的是在当前会话之前就已经存在、能够被很多任务复用的外部知识，例如企业 Wiki、产品手册、技术规范、业务文档和代码知识。

这类信息通常通过知识检索增强（RAG）进入模型。完整检索链往往不只有一次向量相似度查询，更常见的是 `当前问题 + 知识作用域 → 元数据过滤 → Dense / BM25 / Hybrid 初次召回 → 可选重排 → 阈值过滤和去重 → 最终知识片段`，然后才把最终结果交给上下文构建器。

这里要区分“召回数量”和“最终返回数量”。例如第一阶段为了降低漏召回，可以先取 50 个候选，再通过重排模型得到最终 5～10 个片段。Pinecone 官方文档也把这种“先检索、再重排”的方式作为两阶段向量检索的一种典型做法。[4](#ref-4)

但 **Reranker 不是 RAG 的强制步骤**。如果知识库规模小、向量检索质量已经足够，或者延迟要求很高，也可以直接使用向量 / BM25 / Hybrid 的最终结果。关键是：这些相关性判断都应该封装在知识检索服务内部，而不是交给上下文构建器重新实现。

从上下文构建器看，调用更接近：

```python
knowledge_chunks = knowledge.retrieve(
    query=current_input,
    filters={"project_id": project_id},
    recall_k=50,
    top_n=6,
)
```

返回的数据可以保留：

```python
[
    {
        "chunk_id": "chunk_382",
        "document_id": "doc_api_spec",
        "content": "所有公共接口必须保持向后兼容。",
        "score": 0.94,
        "title": "接口兼容规范",
        "section": "2.3 公共接口",
    }
]
```

这里的 `score` 和顺序已经由知识检索链确定。上下文构建器不再判断“这个片段语义上到底相关不相关”，它主要处理跨来源组合：例如知识检索结果、长期记忆、任务文件和任务状态同时存在时，各自怎样进入当前模型输入，以及在上下文预算有限时给每一类信息分配多少空间。

如果模型输入空间只允许放 4 个知识片段，更理想的方式是把 `top_n` 或可用预算传给知识检索服务，让它直接返回最合适的结果；也可以按检索服务已经给出的顺序截取前几项。**这属于上下文预算控制，不是再做一次 RAG。**

## 6. 任务文件上下文：临时上传的文件不是知识库

还有一类信息经常被简单归到 RAG，但它和长期知识库的语义并不一样。例如用户在当前任务里临时上传一份 `design.pdf`：

“根据这份设计文档检查当前实现。”

这份文件属于当前会话或当前任务，之前并不存在于企业知识库，也不一定需要长期沉淀；智能体只是需要在当前执行过程中访问它。因此更准确的定位是**任务文件上下文**，而不是“又建了一个知识库”。

**第一条链路是文件准备：先把用户上传的原始文件变成 Agent 可以持续使用的文件资源。** 用户上传 `design.pdf` 后，系统先把文件交给文件解析服务。这个服务的职责不是把整份文件立即塞进模型，而是接收并保存文件，创建稳定的文件标识，同时启动异步解析任务。对 PDF、Word、代码压缩包等文件，后台可以继续完成格式解析、正文提取、结构识别、切片和索引建立。原文件、文件记录、解析结果和索引都通过同一个文件标识关联起来。

这里最重要的是**异步**。用户上传成功以后，Agent 流程不应该为了等待整份文件解析完成而阻塞。文件服务应尽快返回文件元信息，其中至少包含 `file_id`、文件名、文件类型和处理状态；还可以根据需要携带大小、页数、所属会话、创建时间等信息。处理状态至少要能够区分 `processing`、`ready` 和 `failed`：`processing` 表示文件已经进入系统但内容尚未完全可检索，`ready` 表示解析和索引已经完成，`failed` 表示处理失败。后台任务完成以后更新同一条文件记录的状态，而不是重新创建另一份文件。

这样，“用户已经上传了什么文件”和“这些文件现在能不能被内容检索”就成为两个独立事实。前者在上传成功后马上成立，后者可能晚几秒甚至更久才成立。Agent 首先消费的是**文件元信息**，而不是等待文件解析结果。

```mermaid
flowchart LR
    U["用户上传文件"] --> A["文件上传入口"]
    A --> F["文件解析服务"]
    F --> M["创建文件记录<br>status = processing"]
    M --> R["返回文件元信息"]
    R --> G["用户请求 + 文件元信息<br>进入 Agent 流程"]

    F --> P["后台异步处理"]
    P --> P1["解析正文 / 结构"]
    P1 --> P2["切片"]
    P2 --> P3["建立索引"]
    P3 --> D["更新文件记录<br>status = ready"]
```

文件解析服务可以是应用内部的一组异步任务，也可以独立成服务。独立服务不应该只提供一个“检索接口”，而应完整管理文件生命周期，包括保存文件、解析、切片、建立索引、查询状态、读取内容和失败恢复。**Loom 是这一类文件服务的参考工程**：它把文件上传与内容处理解耦，文件进入系统后先返回文件元信息，后台继续完成解析、切片和索引；如果作为独立服务部署，还可以通过 MCP Server 把文件能力统一暴露给 Agent，而不要求每个 Agent 自己实现文件处理逻辑。

**第二条链路关注 Agent 怎样消费这些文件。** 用户请求和文件元信息进入 Agent 后，上下文构建阶段先判断当前请求是否涉及这些文件，再结合处理状态决定是否预加载正文。文件元信息始终可以进入本轮动态输入，让模型知道用户上传了哪些文件以及当前处理状态；只有相关文件已经是 `ready` 时，上下文构建器才根据当前请求和 `file_id` 机会性地预取少量高相关片段，降低第一次模型调用为了基础材料再次发起工具调用的成本。如果文件仍是 `processing`，则跳过预加载并继续调用模型；如果已经 `failed`，也把失败状态明确交给模型，而不是静默丢弃文件。

预加载不是文件能力的终点。文件服务应通过 **MCP Server** 向 Agent 暴露查询文件状态、检索文件片段、读取指定范围和重新触发解析等能力，模型可以在推理过程中继续按需使用：第一次预加载不够就继续检索，文件仍在处理中就稍后查询状态，文件解析失败则读取失败原因，并在服务标记为可重试时重新触发解析。为了避免模型无意义地反复重试，文件元信息最好同时返回 `error` 和 `retryable`，重试接口也应具备幂等、次数限制或任务去重能力。

因此这里形成的是两层互补机制：**上下文构建器负责第一次模型调用前的机会性预加载，文件服务 MCP Server 负责模型后续的按需读取、状态查询和失败恢复。** 文件是否已经处理完成只影响能否预加载正文，不应该决定 Agent 能否开始执行。

```mermaid
flowchart TD
    A["用户请求 + 文件元信息"] --> B["Agent 预处理"]
    B --> C["上下文构建器"]
    C --> D{"相关文件状态"}

    D -->|"ready"| E["可选：按当前请求预检索相关片段"]
    D -->|"processing"| F["跳过预检索"]
    D -->|"failed"| G["记录失败状态，不读取内容"]

    E --> H["文件元信息 + 预检索片段"]
    F --> I["文件元信息 + processing 状态"]
    G --> J["文件元信息 + failed 状态"]

    H --> K["构造本轮模型输入"]
    I --> K
    J --> K
    K --> L["LLM"]

    L --> M{"还需要操作文件吗"}
    M -->|"不需要"| N["继续推理 / 输出 / 调用其他能力"]
    M -->|"需要"| O["调用文件服务 MCP Tool"]
    O --> P{"模型需要什么能力"}
    P -->|"补充内容"| P1["检索 / 读取文件"]
    P -->|"确认状态"| P2["查询处理状态"]
    P -->|"解析失败且可重试"| P3["重新触发解析"]
    P1 --> Q["MCP 工具结果"]
    P2 --> Q
    P3 --> Q
    Q --> L
```

这条链路最终形成的是一种**主动预加载 + MCP 按需操作**的双层机制。上下文构建器可以利用当前用户请求做一次低成本的前置准备，但不能假设第一次检索一定足够；模型仍然可以通过文件服务 MCP Server 继续读取文件、查询处理状态，或者在解析失败且允许重试时重新触发解析。同时，文件是否已经处理完成只影响“这一轮能不能主动取正文”，不应该决定 Agent 能不能开始执行。

在数据上，上下文构建器拿到的首先应该是文件元信息，而不是某种固定协议的“引用对象”。例如当前请求携带：

```python
files = [
    {
        "file_id": "file_123",
        "name": "design.pdf",
        "type": "application/pdf",
        "status": "ready",
    }
]
```

只有当相关文件已经处于 `ready` 状态，并且当前请求确实需要文件内容时，才进行预加载：

```python
ready_file_ids = [
    file["file_id"]
    for file in files
    if file["status"] == "ready"
]

file_chunks = task_files.search(
    query=current_input,
    file_ids=ready_file_ids,
)
```

如果 `ready_file_ids` 为空，就直接跳过这一步。文件元信息仍然进入本轮模型输入，后续由模型根据需要调用文件服务通过 MCP Server 暴露的能力：文件仍在处理中可以查询状态；文件已经可用可以继续检索或读取；文件解析失败且允许重试时可以重新触发解析。

当文件服务返回预加载片段或 MCP Tool 查询结果时，不应该只返回纯文本，还要同时保留片段来自哪份文件以及它在原文件中的位置：

```json
[
  {
    "file_id": "file_123",
    "chunk_id": "chunk_18",
    "content": "当前模块应拆分为 parser、indexer、retriever。",
    "page": 3,
    "title_path": ["架构设计", "模块拆分"],
    "block_type": "paragraph",
    "score": 0.92
  }
]
```

这些定位字段有两个用途：一是模型回答需要引用或解释来源时，可以回到原文件；二是后续任务如果需要更大范围的内容，可以继续沿着页码、标题路径或相邻块读取，而不是每次都重新把整份文件塞进模型。

因此任务文件服务自己负责**文件保存、解析、切分、索引、状态管理、作用域过滤、片段检索和失败重试**；同时通过 MCP Server 向 Agent 暴露这些能力。上下文构建器只负责在模型调用前根据文件状态做机会性预加载，并把文件元信息、预加载片段和记忆、知识、状态一起组织成本轮输入；后续是否继续读取、查询状态或重试解析，则交给模型通过 MCP 工具自主决定。

**为什么它和知识库 RAG 要分开。** 两者底层都可能使用解析、切分、向量检索，但产品语义不同：

|  | 长期知识库 | 任务文件上下文 |
| --- | --- | --- |
| 数据来源 | 预先维护的知识 | 当前任务临时上传 |
| 生命周期 | 长期 | 会话 / 单次执行 / 任务 |
| 主要作用域 | 跨任务复用 | 当前执行范围 |
| 入口 | 查询知识库 | 文件元信息 + 当前问题 |
| 目标 | 获得长期外部知识 | 访问当前任务材料 |

所以更准确的原则是：**检索是一种技术手段，不应该把所有使用检索的数据源都统称为知识库 RAG。**

## 7. 状态与任务产物

状态（State）和任务产物（Artifact）都属于系统真实保存的数据，但它们和模型消息不是同一层对象。状态描述任务现在进行到哪里、已经发生了什么、还有哪些约束没有解除；任务产物则保存智能体已经生成的文件、代码、报告等结果。上下文工程真正要做的不是把这些对象整体序列化给模型，而是基于当前任务生成一份**模型当前视图**：这一轮真正需要哪些状态事实、需要读取哪个产物的哪个版本和哪一部分，再把这些内容组织进模型请求。

这个边界与第一章的存储职责是一致的：状态存储和产物存储负责保存事实，上下文构建器只负责消费这些事实。OpenAI Agents SDK 也明确区分程序侧可用的上下文和真正发送给模型的上下文；前者可以包含依赖、对象和执行数据，后者只包含本轮模型实际能够看到的信息。[1](#ref-1)

**7.1 状态信息**

智能体执行过程中可以维护结构化状态，例如：

```python
state = {
    "goal": "完成代码审查",
    "approved": True,
    "current_step": "review",
    "completed": ["search", "analysis"],
    "pending": ["report"],
    "constraints": ["不得修改数据库结构"],
    "artifact_ids": ["report"],
}
```

这些字段的用途并不相同。当前目标、执行步骤和关键约束通常直接影响模型判断；审批状态、重试次数和阶段进度只在相关决策发生时需要暴露；`artifact_id`、`file_id` 这类标识主要用于后续定位资源；数据库连接、日志器、客户端对象、锁和内部缓存等程序依赖则根本不应该进入模型输入。因此状态进入上下文之前，需要先根据当前智能体、任务阶段和用户请求做一次筛选和整理，只保留这一轮真正需要的字段，再转换成模型容易理解的表达。

这一步和状态摘要不是一回事。摘要强调缩短文本，这里的重点则是**选择正确的事实**。即使状态对象很小，也不能因为“放得下”就全部发送给模型；反过来，一条关键约束即使只占几个词，也不能因为压缩而被省略。上下文构建器应该依赖结构化状态中的事实字段来构造当前视图，而不是从历史自然语言里重新猜测“任务现在进行到哪一步”。

**7.2 状态一致性**

长任务里，状态可能同时被工具执行、人工审批、异步文件处理或其他智能体更新。如果上下文构建器先读取 `current_step`，过一会儿再读取 `approved` 和产物版本，就可能把不同时间点的数据拼成一份相互矛盾的上下文。更稳妥的方式是在构建本轮模型请求之前先取得同一版本的状态，再基于这份状态完成信息筛选、资源定位和上下文组装。

这里不要求每个系统都实现复杂的事务机制，最小实现可以只是为状态维护版本号或检查点标识，并保证一次上下文构建过程中始终使用同一版本。LangGraph 的持久化机制会在执行过程中保存图状态检查点，并允许后续从确定的状态快照恢复执行，这类机制说明了为什么系统保存的状态事实和这一轮模型看到的内容需要分开管理。[2](#ref-2)

**7.3 任务产物的定位**

第一章已经说明任务产物本体应该独立保存，但如果长期只用 `path` 或 `url` 表示一份产物，后续很容易遇到覆盖和版本混乱。更稳定的做法是用 `artifact_id` 稳定标识一份任务产物，再用版本号（`version`）区分它在不同时间产生的具体结果；`path`、`url`、对象存储地址等只负责说明这个版本实际存放在哪里。

例如一份报告可以保存为：

```json
{
  "artifact_id": "report",
  "version": 3,
  "media_type": "text/markdown",
  "path": "/workspace/report-v3.md",
  "url": null,
  "hash": "sha256:...",
  "created_by": "document_agent"
}
```

这样 `artifact_id + version` 回答“这是哪一份结果”，而 `path / url` 回答“现在到哪里读取它”。工程上仍然可以采用“`path` 优先、`url` 回退”的读取策略，但它更适合作为产物定位器内部的实现细节，而不是产物本身的身份定义。这样即使文件位置变化，消息、记忆和状态里保存的产物关系仍然不会失效。

**7.4 任务产物的读取**

用户说“把刚才生成的报告第二章改一下”时，系统首先要根据会话和任务关系确定“刚才那份报告”对应哪个 `artifact_id` 和版本，然后选择合适的读取方式，再只取得当前请求需要的范围。Markdown 可以按标题读取，代码可以按文件、行号或符号读取，PDF 可以按页码读取，DOCX 可以按章节读取，JSON 可以按字段路径读取。完整链路可以概括为 `产物引用 → 定位具体版本 → 选择读取器 → 选取需要的范围 → 形成上下文片段`。

返回给上下文构建器的内容也不应该只有正文，而应保留来源位置。例如：

```json
{
  "artifact_id": "report",
  "version": 3,
  "content": "## 第二章 ...",
  "location": {"heading": "第二章"}
}
```

这些来源字段有三个作用：模型回答时可以说明自己依据了哪份产物；后续需要扩大阅读范围时可以沿原位置继续读取；如果模型最终要修改产物，程序也知道这次修改基于哪个版本、哪个范围，而不是只拿到一段失去来源的文本。

**7.5 任务产物的版本**

多智能体、重试和异步执行都会让“模型刚刚读到的版本”和“准备写回时的最新版本”不再相同。例如智能体 A 基于报告 v3 生成修改方案，但智能体 B 已经把报告更新成 v4；如果 A 仍然直接覆盖原文件，B 的结果可能被静默丢失。第一版不需要实现类似 Git 的完整版本系统，但至少应该在写回时携带本次读取的基础版本，例如 `base_version=3`，并在当前版本已经变化时返回版本冲突，让执行方重新读取最新内容后再决定怎样处理。

因此上下文里的任务产物片段最好始终带上版本信息，而不是只保留路径。版本不仅是存储问题，它直接决定模型当前看到的证据是否仍然有效，也决定后续修改能不能安全落盘。

**7.6 任务文件与任务产物**

第 6 节的任务文件来自用户或外部系统，是当前任务突然获得的输入材料；任务产物则是智能体执行过程中生成的结果。两者语义不同、生命周期不同，但底层都需要解决定位、读取、检索、范围选择、来源追踪和版本管理，因此完全可以复用同一套资源读取能力，而没有必要为每种文件重新实现一套解析器和读取器。

这种复用不意味着把“用户上传的 PDF”和“智能体生成的报告”都塞进同一张业务表。更合理的是保持上层语义清晰，同时让底层读取接口统一：上层知道这是任务文件还是任务产物，底层只负责把指定资源的指定范围可靠地取出来。

```mermaid
flowchart LR
    S["状态存储"] --> SS["取得状态快照"]
    SS --> SP["状态投影"]
    A["任务产物存储"] --> AR["定位产物版本"]
    AR --> AC["按需读取内容"]
    F["任务文件服务"] --> FC["相关文件片段"]
    SP --> C["上下文构建器"]
    AC --> C
    FC --> C
    C --> V["当前模型视图"]
    V --> L["大语言模型"]
    L --> R["执行结果"]
    R --> S
    R --> A
```

这张图表达的是第 7 节真正需要建立的边界：**状态和任务资源保存系统事实，上下文构建器只生成当前模型视图。** 模型执行以后产生的新状态和新产物重新写回各自的数据系统，下一轮再从新的状态快照和资源版本重新构建上下文，而不是让模型上一轮看到的文本反过来成为系统唯一的事实来源。

**工程判断：** 上下文构建器不应该拥有或修改状态、任务文件和任务产物。它更像一个只读的组装层：拿到确定的状态快照和资源定位信息，选择本轮需要的事实，读取必要内容，并形成模型当前视图。真正的状态变更和产物写入应通过各自的数据管理能力完成，再进入下一轮上下文构建。

## 8. 多智能体中的上下文传递

进入多智能体系统以后，上下文不再只是在“系统和一个模型之间”流动，而会跨越不同智能体的执行边界。同一条用户请求可能由协调智能体拆成多个子任务，再分别交给研究、代码或文档智能体处理。这里真正需要解决的不是“怎样把父智能体的上下文复制过去”，而是：**当前子任务究竟需要知道什么，以及子智能体完成以后应该把什么带回来。**

**8.1 进入子智能体前**

一个子智能体通常不需要继承父智能体看到的全部内容。父智能体可能已经积累了几十轮模型消息、多个文件、长期记忆、其他子任务的结果和大量工具执行历史，但代码智能体真正需要的可能只有当前目标、不能违反的约束、需要处理的资源、已经确认的事实以及预期交付结果。因此这里应该围绕子任务重新构造一次输入，而不是简单截取父智能体最近几条消息。任务交接本质上仍然是一次上下文选择：保留完成子任务所必需的信息，同时隔离无关历史和其他执行分支。

工程上最好把这份交接信息定义成明确的数据模型，而不是临时拼成一段自然语言。一个通用的子任务输入可以包含任务标识、目标、约束、已确认事实、资源引用以及结果要求：

```python
from dataclasses import dataclass, field
from typing import Any, Literal

@dataclass
class ResourceRef:
    resource_id: str
    kind: Literal["task_file", "artifact"]
    version: str | int | None = None
    selector: dict[str, Any] | None = None

@dataclass
class SubtaskInput:
    task_id: str
    objective: str
    parent_task_id: str | None = None
    constraints: list[str] = field(default_factory=list)
    facts: list[str] = field(default_factory=list)
    resources: list[ResourceRef] = field(default_factory=list)
    result_requirements: list[str] = field(default_factory=list)
    result_schema: dict[str, Any] | None = None
```

这里 `task_id` 和 `parent_task_id` 主要用于程序侧恢复任务层级和执行关系，不一定需要原样进入模型输入；`objective`、`constraints` 和 `facts` 才是子智能体理解当前任务的核心信息。`resources` 只传稳定引用和必要的范围信息，文件或任务产物的正文仍然按前文机制按需读取；`result_requirements` 描述上层真正需要什么结果，如果任务适合结构化返回，还可以用 `result_schema` 进一步约束结果字段。这样父智能体传递的是一个清楚的任务契约，而不是自己整条上下文历史的缩小版。

**8.2 子智能体独立执行**

子智能体拿到 `SubtaskInput` 以后，应当基于自己的定义独立开始执行。它自己的系统提示词、模型配置、工具、技能和权限属于这个智能体本身的能力配置，不应该由父智能体在每次交接时重新传递；父智能体负责传的是“这一次要做什么，以及完成任务所需的事实和资源”。子智能体的上下文构建器再根据 `objective`、`constraints`、`facts` 和资源引用形成自己的第一轮模型输入。

执行开始以后，子智能体应当拥有自己的模型消息和执行状态。协调智能体、研究智能体和代码智能体可以共享同一份任务事实或资源引用，但不应该默认共享同一条不断增长的 `messages[]`。否则不同智能体的工具调用、中间过程和错误恢复会混进一条历史中，既增加上下文体积，也很难恢复“哪段模型交互属于哪个执行单元”。因此更稳妥的边界是：**任务事实和资源可以共享，具体智能体的模型消息分别维护。**

**8.3 返回父智能体时**

上下文传递是双向的。子智能体执行了十几轮，并不意味着这些模型消息都应该原样返回父智能体；父智能体真正需要的是这次子任务执行到了什么状态、得出了什么结果、依据了哪些关键证据、产生了哪些任务产物，以及下一步是否还有必须处理的问题。因此返回值同样应该有稳定的数据模型，而不是把最后一条助手消息当成全部结果。

一个通用的子任务结果可以这样定义：

```python
@dataclass
class EvidenceRef:
    resource_id: str
    location: dict[str, Any] = field(default_factory=dict)
    note: str = ""

@dataclass
class SubtaskResult:
    task_id: str
    status: Literal["completed", "partial", "blocked", "failed"]
    summary: str
    data: dict[str, Any] = field(default_factory=dict)
    evidence: list[EvidenceRef] = field(default_factory=list)
    artifacts: list[ResourceRef] = field(default_factory=list)
    next_actions: list[str] = field(default_factory=list)
    error: str | None = None
```

`status` 先告诉上层这次执行是已经完成、只完成了一部分、被外部条件阻塞，还是执行失败；`summary` 用自然语言概括结果，便于上层直接理解；`data` 保存当前子任务真正需要向上游交付的结构化结果，并在存在 `result_schema` 时按约定校验；`evidence` 保留关键结论对应的来源位置；`artifacts` 只返回任务产物引用，不把大文件本体塞回父智能体；`next_actions` 用于表达仍需继续处理的事情。详细模型消息、工具调用和中间过程继续留在子智能体自己的执行记录中，需要追查时再沿任务标识、证据或任务产物读取。

这里不建议让子智能体直接返回一个任意的 `state_changes` 字典并由父智能体无条件合并，因为父子智能体对状态字段的所有权可能不同。更稳妥的方式是让父智能体或编排层根据 `status`、`data`、`artifacts` 和 `next_actions` 更新自己负责的任务状态；如果确实允许子智能体修改共享状态，也应该提前约定它能够写哪些字段，而不是把整个父状态开放给它。

```mermaid
flowchart LR
    A["父智能体上下文"] --> B["根据子任务整理交接信息"]
    B --> C["子智能体独立上下文"]
    C --> D["子智能体独立执行"]
    D --> E["整理任务结果"]
    E --> F["状态 / 结构化结果 / 证据 / 任务产物"]
    F --> G["父智能体下一轮上下文"]
```

因此，多智能体之间传递的不是一份可以不断复制的“全局上下文”，而是一份围绕任务边界整理过的交接信息。进入子智能体时要控制它需要知道什么，返回父智能体时也要控制哪些结果值得继续传播；两端都属于上下文工程，而不是单纯的消息转发。

## 9. 上下文怎样进入模型请求

到这里，上下文构建器已经解决了“这一轮需要什么信息”：历史模型消息从短期记忆恢复，状态、长期记忆、知识、任务文件、任务产物和子智能体交接结果也已经按当前任务完成选择和取回。剩下的最后一步，是把这些程序侧数据真正变成模型这一轮能够看到的输入。这里最重要的边界是：**用户真正说过什么，和程序最终发送给模型的本轮输入，不一定是同一个对象。** 动态上下文可以在调用模型前临时加入，但不应该因此改写用户原始消息，也不应该在调用结束后整体写回消息历史。

**9.1 原始用户消息与本轮模型输入**

假设用户只说了一句“根据上传的 PRD 修改刚才生成的架构文档”。这句话是用户真实产生的消息，应当原样进入消息存储。但模型真正执行这一轮任务时，还可能需要当前任务状态、相关长期记忆、PRD 片段以及 `architecture.md` 的当前版本。程序因此可以在请求模型之前，把这些信息和原始用户请求一起组织成本轮模型输入，例如：

```plain text
<context>
当前任务状态：
- 已获得用户确认
- 当前产物：architecture.md v3

相关用户偏好：
- 技术文档倾向简洁表达

相关 PRD：
...

当前任务产物：
...
</context>

<request>
根据上传的 PRD 修改刚才生成的架构文档。
</request>
```

这里的 `<context>` 和 `<request>` 只是便于区分内容边界的一种写法，并不是固定协议。真正重要的是数据生命周期：**原始用户消息负责记录用户实际说过什么，本轮模型输入负责让模型在当前时刻看到完成任务所需的信息。** OpenAI Agents SDK 也区分程序侧持有的上下文与真正进入模型的上下文；程序拥有某份数据，并不意味着模型会自动看到它。[1](#ref-1)

**9.2 动态上下文进入当前任务输入**

对于大多数上下文工程产生的数据，可以采用一个简单的默认规则：**如果它只是帮助模型理解当前任务的事实或参考材料，就把它作为本轮动态任务上下文，与当前用户请求一起进入 `user` 侧输入。** 任务状态告诉模型现在进行到哪里，长期记忆补充与当前任务有关的历史信息，知识检索和任务文件提供事实依据，任务产物提供当前工作对象，子智能体结果补充已经完成的中间工作。它们的来源不同，但共同点是“给模型参考”，而不是“要求模型必须遵守”。

因此，一次常见的模型调用可以理解为：`系统规则 + 历史模型消息 + 本轮动态上下文与当前用户请求 + 当前工具定义 → 大语言模型`。这里没有必要把状态、记忆、知识、文件分别伪造成新的历史消息；它们只需要在当前这一轮被整理出来，并作为当前任务输入的一部分交给模型。下一轮任务发生变化时，上下文构建器重新选择和取回，得到的动态上下文也可以完全不同。

**9.3 哪些内容不应该放进动态 user 上下文**

并不是程序运行过程中产生的所有信息都应该塞进本轮 `user` 输入。第一类例外是真正要求模型遵守的程序规则，例如“当前环境只读，禁止创建、修改或删除文件”“只有用户明确确认后才能执行支付”。这些内容表达的是权限、行为或安全约束，更适合进入当前模型接口提供的系统或开发者指令位置。判断标准不是“这条信息是不是动态生成的”，而是：**它是给模型参考的数据，还是模型必须遵守的规则。**

第二类例外是模型接口已经提供专门结构的数据。工具结果应该继续保持工具调用与工具结果的关联；文件、图片等内容如果当前模型接口支持原生输入，也不必为了统一格式先全部转换成普通文本。这样既能保留原始语义，也避免把所有模型输入都压缩成一条超长的用户消息。

| 信息 | 默认进入方式 | 原因 |
| --- | --- | --- |
| 智能体身份、长期规则 | 系统 / 开发者指令 | 属于模型需要遵守的规则 |
| 权限、安全、运行约束 | 系统 / 开发者指令 | 属于程序控制的执行边界 |
| 状态事实、长期记忆 | `user` 侧动态上下文 | 帮助理解当前任务 |
| 知识、任务文件、任务产物、交接结果 | `user` 侧动态上下文，或接口原生内容类型 | 属于任务参考数据 |
| 当前用户请求 | `user` | 保留用户真实意图 |
| 工具结果 | 接口原生工具结果结构 | 保持工具调用关联 |

这个边界同时也是安全边界。知识库、网页、PDF、代码注释和任务文件里都可能出现看起来像系统命令的文字，但它们的身份仍然是外部或任务数据。**一段内容是否属于高优先级指令，由它的可信来源和系统职责决定，而不是由这段文字看起来多像一条指令决定。**

**9.4 上下文构建器与输入渲染**

完成前面的职责划分后，上下文构建器（上下文构建器）和输入渲染器（Renderer）的边界就比较清楚了。上下文构建器负责决定这一轮需要哪些信息：调用哪些数据源、传什么查询条件、取回哪些状态事实和资源片段，并在预算范围内形成一组结构化的动态上下文。输入渲染器负责下一步：把这些已经选好的信息组织成当前模型接口真正能够消费的输入，同时保留系统规则、历史消息、当前用户请求和工具结果各自原有的位置。

一个最小实现可以写成：

```python
context = context_builder.build(
    user_input=user_input,
    state=state,
    memory=long_term_memory,
    knowledge=knowledge,
    files=files,
    artifacts=artifacts,
)

current_input = renderer.render(
    user_input=user_input,
    context=context,
)

messages = [
    system_message,
    *history_messages,
    UserMessage(current_input),
]

response = llm.chat(
    messages=messages,
    tools=tools,
)
```

这个例子采用最常见的消息式接口，所以动态上下文最终和当前用户请求一起形成一条临时的 `user` 输入。如果当前模型接口支持文件、图片或工具结果等原生输入类型，渲染器或模型客户端可以把相应内容映射到这些结构，而不是强行文本化。这里的职责仍然不变：**上下文构建器负责选，输入渲染负责排，模型客户端负责发。**

**9.5 发送与保存的边界**

本轮发给模型的内容不能直接等同于下一轮要恢复的历史。上面的 `UserMessage(current_input)` 里可能包含几千个令牌的状态、记忆、知识和文件片段；如果模型调用结束后把整条增强消息写回短期记忆，下一轮恢复历史时就会再次带上旧状态和旧检索结果，然后上下文构建器又注入一份新的动态上下文，内容会快速重复和膨胀。

因此消息存储应该继续保存真实发生过的模型交互：原始用户消息、模型回答，以及需要恢复执行关系的真实工具调用和工具结果。动态上下文则按当前任务重新构建。为了调试、评测和回放，可以在追踪系统中额外记录这一轮选择了哪些记忆、知识片段、文件范围和任务产物版本，以及最终实际发送给模型的完整请求；**可观测记录可以保存模型真正看到了什么，但它不等于消息历史。**

```mermaid
flowchart LR
    M["消息存储"] --> H["历史模型消息"]
    S["状态 / 记忆 / 知识<br>文件 / 产物 / 交接结果"] --> C["上下文构建器"]
    C --> D["本轮动态上下文"]
    U["当前原始用户消息"] --> R["输入渲染"]
    D --> R
    H --> Q["模型请求"]
    R --> Q
    P["系统 / 开发者规则"] --> Q
    T["当前工具定义"] --> Q
    Q --> L["大语言模型"]
    L --> A["模型结果"]
    U --> M
    A --> M
    Q --> O["追踪 / 评测 / 回放"]
```

上下文构建器不是最终 Prompt 本身，而是模型调用之前的信息选择层；选择完成以后，还要经过输入渲染才能形成当前模型请求。请求执行结束后，真实消息进入短期记忆，动态上下文和完整请求进入追踪或评测体系，下一轮再从新的系统事实重新构建上下文。

## 10. 上下文预算

上下文工程并不是在无限空间里选择信息。即使前面取回的内容都与任务相关，一次模型请求仍然可能同时包含系统或开发者指令、历史 `messages[]`、当前用户输入、工具定义、状态、长期记忆、知识结果和任务文件片段。模型窗口是有限的，因此上下文构建器在决定“取什么”时就需要知道“这一轮还能放多少”，而不能等所有数据源都返回以后再发现请求已经超出窗口。

**10.1 先确定真正可用的空间**

模型标称的上下文窗口不能全部拿来放当前输入。系统至少还要为模型输出预留空间，并考虑下一轮可能快速增长的工具结果、文件读取结果和一定的安全余量。因此一次请求真正可使用的输入空间，可以近似理解为 `模型总窗口 - 预留输出 - 预计增长 - 安全余量`。在这部分空间里，系统和开发者指令、当前用户输入、必须恢复的历史消息以及本轮工具定义通常已经占掉一部分，剩下的空间才由状态、记忆、知识和任务文件等动态来源共同使用。

**10.2 预算应该在取回内容之前生效**

更合理的做法不是先让每个数据源返回尽可能多的内容，再由上下文构建器统一截断，而是在调用数据源时就把可用空间转成数量或长度约束。例如知识检索可以根据预算控制 `top_n` 和片段长度，任务文件服务可以限制预加载范围，记忆服务可以控制返回条数。这样数据源自己可以在有限空间内选择更完整、更有代表性的结果，上下文构建器也不需要面对几倍于模型窗口的候选文本。

预算可以用一个简单结构表达，但其中的数字更适合作为当前请求的分配结果，而不是全系统固定不变的配置：

```python
context_budget = {
    "state": 1200,
    "memory": 2000,
    "knowledge": 6000,
    "task_files": 6000,
}
```

实际分配应该跟随任务变化。一个代码审查任务可能把更多空间给代码和项目知识，一个针对上传合同的问题则可能把大部分空间留给任务文件；如果某一类数据源没有相关内容，它没有使用掉的空间也可以重新让给其他来源。上下文预算因此更像一次请求内部的空间协调，而不是每种上下文永远拥有固定配额。

**10.3 先保证必要信息，再分配辅助信息**

预算有限时，需要区分哪些内容直接决定任务是否能够正确执行。系统规则、当前用户请求和不可违反的任务约束通常不能因为空间紧张而随意丢弃；直接回答当前问题所需的文件或知识证据也应优先保证。长期记忆、辅助历史和补充材料的优先级则可以根据任务动态调整。这里解决的是**选择和分配**：在还没有进入压缩之前，尽量不要取回无关内容，也不要让低优先级信息挤占完成任务所必需的空间。

**10.4 与上下文压缩的边界**

预算控制并不等于上下文压缩。第二章解决的是：在有限窗口内，这一轮应该选择哪些内容、每个来源大致可以使用多少空间；如果完成这些选择以后，必须保留的历史、状态和证据仍然超过安全范围，才进入第三章处理“已有内容怎样变短”。裁剪历史、生成摘要、压缩大型工具结果、递归整理旧摘要等策略都属于上下文压缩，不在这里提前展开。

预算控制实际有两个检查点。第一次发生在上下文取回之前：先根据模型窗口、预留输出、预计增长和固定输入估算动态上下文还能使用多少空间，再把预算传给记忆、知识和任务文件等数据源，用来限制返回数量和内容长度。第二次发生在输入渲染之后：历史消息、本轮动态上下文、当前用户输入、系统或开发者指令以及工具定义已经共同形成最终模型请求，此时再统计一次完整请求的令牌数量，确认它是否仍处于安全范围。前一次检查解决“这一轮最多取多少”，后一次检查解决“实际准备发送的请求是否真的装得下”。

令牌统计因此应尽量针对最终准备发送给模型的完整请求，而不是只统计 `message.content`，因为指令、工具定义和不同协议的序列化同样会占用窗口。OpenAI Agents SDK 的使用统计也以实际模型请求和响应为观察对象。[3](#ref-3)

**工程判断：** 上下文预算应该留在第二章，因为它约束的是“这一轮怎么选、怎么取、怎么分空间”；具体压缩策略留到第三章，因为它解决的是“已经必须保留的内容仍然装不下以后怎么办”。

## 11. 把一次完整的模型请求构建跑起来

到这里，一次模型调用前的信息链路已经完整：模型消息存储先恢复当前智能体的历史 `messages[]`；当前用户输入驱动状态、长期记忆、知识库、任务文件、任务产物和子智能体交接结果等动态来源；上下文构建器选择并组织本轮需要的动态上下文，再由输入渲染器把这些内容与当前原始用户请求组合成本轮模型输入。本轮 `tools[]` 仍由智能体配置、工具路由或 MCP 能力发现单独确定，系统或开发者规则也保持自己的指令位置。历史消息、本轮模型输入、指令和工具定义共同形成最终模型请求，最后再做一次完整的令牌检查，确认请求可以安全发送。

```mermaid
flowchart LR
    A["模型消息存储"] --> B["加载历史 messages[]"]
    C["当前用户输入"] --> D["上下文构建器"]
    E["任务状态"] --> D
    F["长期记忆"] --> D
    G["知识库"] --> D
    H["任务文件"] --> D
    I["任务产物"] --> D
    O["子智能体交接结果"] --> D
    D --> J["动态上下文"]
    C --> R["输入渲染器"]
    J --> R
    R --> Q["本轮模型输入"]
    K["Agent 工具配置 / 工具路由"] --> L["本轮 tools[]"]
    B --> M["最终模型请求"]
    Q --> M
    L --> M
    P["系统 / 开发者规则"] --> M
    M --> N{"最终令牌检查"}
    N -->|"安全"| X["大语言模型（LLM）"]
    N -->|"超出"| Y["进入第三章：上下文压缩"]
```

这个模型也给出了第二章和第三章最清楚的边界：**第二章负责把系统里的信息构造成一次模型请求；第三章负责当这份模型请求已经装不下时，怎样压缩后继续运行。**

	**常见错误**

- 系统里有什么就全部发给模型；
- 把长期记忆检索结果全部注入；
- 把长期知识库和当前临时上传文件都叫成同一个 RAG；
- 用户上传文件以后把全文永久塞进消息历史；
- 状态对象直接序列化给模型，不做任务相关转换；
- 所有工具永久暴露给模型；
- 多智能体之间复制完整父上下文；
- 不区分程序规则和任务数据，把所有内容都塞进同一条 `user` 输入；
- 工具结果、文件或图片已经有模型接口原生输入结构时，仍然强制转换成普通文本；
- 只考虑相关性，不考虑作用域、时效性和上下文预算。

## 12. 本章实践：实现一个最小上下文构建器

本章实践使用一个只依赖 Python 标准库的最小程序，集中跑通“多种上下文来源 → 数据源内部检索与整理 → `ContextBuilder` 形成动态上下文 → `ContextRenderer` 生成本轮模型输入 → `ModelRequest` 组装完整请求”这条链路。它不会真正调用模型，也不会连接真实文件服务或向量数据库，因此各数据源用最小内存实现模拟，但职责边界与正文保持一致。

**Notebook 单元 1：定义上下文对象**

```python
from dataclasses import dataclass, field, asdict
from typing import Any
import json
@dataclass
class MemoryItem:
    content: str
    tags: list[str] = field(default_factory=list)


@dataclass
class KnowledgeChunk:
    source: str
    content: str
    tags: list[str] = field(default_factory=list)


@dataclass
class FileMetadata:
    file_id: str
    name: str
    file_type: str
    status: str


@dataclass
class ToolSpec:
    name: str
    description: str
    keywords: list[str] = field(default_factory=list)


@dataclass
class ContextBundle:
    state: dict[str, Any]
    memories: list[str]
    knowledge: list[str]
    task_files: list[str]
    files: list[FileMetadata] = field(default_factory=list)


@dataclass
class ModelRequest:
    instructions: str
    messages: list[dict[str, Any]]
    tools: list[dict[str, Any]]
    metadata: dict[str, Any] = field(default_factory=dict)
```

**Notebook 单元 2：模拟长期知识和任务文件检索**

```python
def score_by_keywords(text: str, keywords: list[str]) -> int:
    lowered = text.lower()
    return sum(1 for keyword in keywords if keyword.lower() in lowered)


def match(text: str, keywords: list[str]) -> bool:
    return score_by_keywords(text, keywords) > 0
class MemoryService:
    def __init__(self, items: list[MemoryItem]):
        self.items = items

    def search(self, query: str, limit: int = 5) -> list[MemoryItem]:
        # 这里只用关键词模拟“记忆服务已经完成检索与排序”。
        # 生产环境可替换为向量检索、时间权重、冲突处理等实现。
        ranked = sorted(
            self.items,
            key=lambda item: score_by_keywords(query, item.tags),
            reverse=True,
        )
        return [item for item in ranked if match(query, item.tags)][:limit]
class KnowledgeStore:
    def __init__(self, chunks: list[KnowledgeChunk]):
        self.chunks = chunks

    def retrieve(self, query: str, top_n: int = 5) -> list[KnowledgeChunk]:
        # 这里用关键词得分模拟 RAG 内部的召回 / 排序。
        # 真实系统可替换为 Dense / BM25 / Hybrid + Reranker。
        ranked = sorted(
            self.chunks,
            key=lambda chunk: score_by_keywords(query, chunk.tags),
            reverse=True,
        )
        return [chunk for chunk in ranked if match(query, chunk.tags)][:top_n]
class TaskFileService:
    def __init__(self, files: dict[str, list[str]]):
        self.files = files

    def search(self, query: str, file_ids: list[str]) -> list[str]:
        result = []
        for file_id in file_ids:
            for chunk in self.files.get(file_id, []):
                if any(word in chunk for word in query.split() if len(word) > 1):
                    result.append(chunk)
        return result
```

这里故意把长期知识库和任务文件服务分成两个接口。它们都可以执行“检索”，但一个面向长期知识，另一个只根据本轮文件元信息中的 `file_id` 访问当前任务关联的文件。这里的直接调用只模拟上下文构建阶段的预加载接口；模型后续的按需读取和失败恢复仍由前文定义的文件服务 MCP Server 提供。

**Notebook 单元 3：实现上下文构建器和输入渲染器**

```python
class ContextBuilder:
    def __init__(
        self,
        memory_service: MemoryService,
        knowledge_store: KnowledgeStore,
        task_files: TaskFileService,
    ):
        self.memory_service = memory_service
        self.knowledge_store = knowledge_store
        self.task_files = task_files
    def build(
        self,
        *,
        user_input: str,
        state: dict[str, Any],
        files: list[FileMetadata],
    ) -> ContextBundle:
        selected_memories = self.memory_service.search(user_input, limit=3)
        knowledge = self.knowledge_store.retrieve(user_input, top_n=5)
        ready_file_ids = [
            file.file_id
            for file in files
            if file.status == "ready"
        ]
        file_context = self.task_files.search(user_input, ready_file_ids)
        return ContextBundle(
            state={
                "current_step": state.get("current_step"),
                "constraints": state.get("constraints", []),
            },
            memories=[item.content for item in selected_memories],
            knowledge=[chunk.content for chunk in knowledge],
            task_files=file_context,
            files=files,
        )


class ContextRenderer:
    def render(self, *, user_input: str, context: ContextBundle) -> str:
        dynamic_context = {
            "task_state": context.state,
            "memories": context.memories,
            "knowledge": context.knowledge,
            "task_files": context.task_files,
            "files": [asdict(file) for file in context.files],
        }
        return (
            "<context>\n"
            + json.dumps(dynamic_context, ensure_ascii=False, indent=2)
            + "\n</context>\n\n"
            + "<request>\n"
            + user_input
            + "\n</request>"
        )



```

这里把两个职责明确拆开：`ContextBuilder` 只负责调用数据源、选择状态事实和资源片段，并返回结构化的 `ContextBundle`；它不再接收历史消息、工具定义，也不负责创建 `ModelRequest`。`ContextRenderer` 只负责把已经选好的动态上下文和当前原始用户请求组织成本轮模型输入。工具仍然在进入这条链路之前由智能体配置、权限规则或工具路由确定。

**Notebook 单元 4：构造一次真实请求**

```python
knowledge_store = KnowledgeStore([
    KnowledgeChunk(
        source="project-guideline",
        content="项目要求所有公共接口保持向后兼容。",
        tags=["项目", "接口", "修改"],
    ),
    KnowledgeChunk(
        source="travel-wiki",
        content="尼泊尔秋季适合徒步。",
        tags=["旅行", "徒步"],
    ),
])
task_files = TaskFileService({
    "file_design_pdf": [
        "design.pdf 第 3 页：当前模块计划拆分为 parser、indexer、retriever。",
        "design.pdf 第 8 页：UI 使用深色主题。",
    ]
})
memory_service = MemoryService([
    MemoryItem("用户偏好 Python。", tags=["Python", "代码"]),
    MemoryItem("用户喜欢长距离徒步。", tags=["徒步", "旅行"]),
])
tool_pool = [
    ToolSpec("read_code", "读取项目代码", ["项目", "代码", "修改"]),
    ToolSpec("weather", "查询天气", ["天气"]),
]
# 假设前文的工具路由 / 工具检索已经决定本轮只暴露 read_code。
current_tools = [tool for tool in tool_pool if tool.name == "read_code"]
user_input = "根据上传的设计文档检查项目修改方案，接口必须兼容。"
history = [
    {"role": "user", "content": "先分析现有项目。"},
    {"role": "assistant", "content": "已经完成初步分析。"},
]
state = {
    "current_step": "review_plan",
    "constraints": ["不要破坏现有公共接口"],
}
files = [
    FileMetadata(
        file_id="file_123",
        name="design.pdf",
        file_type="application/pdf",
        status="ready",
    )
]

builder = ContextBuilder(memory_service, knowledge_store, task_files)
renderer = ContextRenderer()

context = builder.build(
    user_input=user_input,
    state=state,
    files=files,
)
current_input = renderer.render(
    user_input=user_input,
    context=context,
)

request = ModelRequest(
    instructions="你是代码审查智能体。只依据当前任务提供的信息完成分析。",
    messages=[
        *history,
        {"role": "user", "content": current_input},
    ],
    tools=[
        {"name": tool.name, "description": tool.description}
        for tool in current_tools
    ],
    metadata={
        "files": [asdict(file) for file in files],
    },
)

# 消息存储保存用户真正说过的话，而不是增强后的 current_input。
persisted_user_message = {
    "role": "user",
    "content": user_input,
}

print(json.dumps(asdict(request), ensure_ascii=False, indent=2))
print("持久化 user:", persisted_user_message)
```

运行结果应该能够看到：

- MemoryService 根据当前问题返回相关记忆，与当前问题无关的旅行记忆不会交给 ContextBuilder；
- KnowledgeStore 在自己的检索逻辑内部完成候选排序，最终只把相关知识片段交给 ContextBuilder；
- TaskFileService 只从 `file_design_pdf` 指向的当前文件范围内取回相关片段；
- `weather` 在进入 ContextBuilder 之前就已经被工具路由排除，本轮 `tools[]` 只有 `read_code`；
- `ContextBuilder` 不再重新执行 Memory / RAG / Tool 的筛选算法，只负责调用数据源并形成 `ContextBundle`；
- `ContextRenderer` 把 `ContextBundle` 和当前原始用户请求组织成临时的 `current_input`；
- `ModelRequest` 再把历史 `messages`、当前模型输入、系统指令和本轮 `tools[]` 组装起来；
- 历史 `messages` 仍然保持独立，其中如果已有 `tool_call / tool_result`，会和普通消息一起恢复；
- 持久化的 `user` 消息仍然是原始 `user_input`，而不是已经注入动态上下文的 `current_input`。

这就是上下文工程最核心的闭环：**系统拥有很多信息，但每一次模型调用都重新决定这一轮究竟让模型看到什么。**

### 参考资料

1. <a id="ref-1"></a>[OpenAI Agents SDK - Context Management](https://openai.github.io/openai-agents-python/context/)
2. <a id="ref-2"></a>[LangGraph - Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
3. <a id="ref-3"></a>[OpenAI Agents SDK - Usage](https://openai.github.io/openai-agents-python/usage/)
4. <a id="ref-4"></a>[Pinecone - Rerank results](https://docs.pinecone.io/guides/search/rerank-results)
