# 第二章｜上下文工程（Context Engineering）：一次模型调用到底应该看到什么

## 2.1 从系统拥有的信息到模型上下文

系统已经保存的信息并不会自动进入模型上下文。大语言模型（LLM）不能直接读取智能体系统里的数据库、状态对象、文件目录或知识库。例如用户说：

> 根据我刚上传的设计文档，再结合这个项目过去的约束，给我一个修改方案。

系统内部此时可能同时拥有当前用户输入、当前智能体的模型消息、任务状态、长期记忆、项目知识库、刚上传的 `design.pdf`、当前可用工具，以及之前生成的任务产物。但这些信息只是“系统拥有”，并不意味着模型已经看到。在真正请求模型之前，系统还要完成一次信息构造：决定哪些内容需要取回和过滤、哪些结构化数据需要转换、哪些能力应该作为工具定义发送，以及这些内容最终放在模型请求的什么位置。

```mermaid
flowchart LR
    A["系统当前拥有的信息"] --> B["上下文构建器"]
    B --> C["选择 / 取回 / 组织"]
    C --> D["结构化动态上下文"]
    D --> E["输入渲染器"]
    E --> F["当前模型输入"]
    F --> G["大语言模型（LLM）"]
```

因此，上下文工程（Context Engineering）并不只是“把提示词写好”。它真正处理的是：**一次模型调用发生之前，系统应该让模型看到什么，以及这些信息最终以什么形式进入模型请求。**

### 2.1.1 先区分“候选上下文”和“模型上下文”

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

这些信息都可能与当前任务有关，但**候选上下文不等于模型上下文**。历史Tool Call和Tool Result已经属于模型历史，不应该在构建下一次请求时再作为独立数据源重复加载；表里的“工具”只指本次请求通过`tools[]`声明给模型的可用能力。例如用户问的是Python并发问题，长期记忆里的语言偏好虽然真实，却没有必要进入这次模型请求；一个刚上传的80页PDF即使相关，也不意味着要把全文直接发送给模型。上下文构建要做的，就是把“系统拥有很多信息”收敛成“当前这次模型调用真正需要看到的信息”。

### 2.1.2 上下文构建器：选择、取回和组织动态信息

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

程序虽然能运行，但很快会失去边界：哪些内容来自用户，哪些来自状态，哪些是长期记忆，哪些是文件检索结果，最终都变成一大段文本。更稳定的做法是在每次模型调用之前进入**上下文构建**：根据当前输入、状态、作用域和预算形成这一轮的动态上下文；如果预取策略判断某个数据源现在就需要使用，再调用对应的记忆、知识或资源服务取得候选结果。

上下文构建器本身不负责创建最终模型请求，也不把历史消息、工具定义和系统规则重新混成一段文本。它输出的是当前模型调用需要的动态上下文；后续由输入渲染器根据模型接口映射到合适的位置，再与历史消息、当前用户请求、指令和工具定义共同组成最终请求。模型如果通过工具取得了新信息，工具结果进入当前模型历史，下一次模型调用再重新经过同一条上下文构建链路。

因此调用关系更接近：

```python
dynamic_context = await context_builder.build(
    user_input=current_input,
    state=state,
    scopes={
        "user_id": user_id,
        "project_id": project_id,
    },
    budget=context_budget,
)
```

记忆、知识和任务资源各自负责内部的检索、过滤、排序和来源追踪；上下文构建器只消费这些能力，并处理跨来源组合与空间分配。模型是否还需要继续查询，则由后续执行过程中是否发起工具调用决定。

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

## 2.2 长期信息怎样进入执行过程

长期记忆和长期知识都位于模型消息之外。长期记忆来自过去的交互，例如会话摘要、稳定偏好和历史决定；长期知识来自独立维护的外部资料，例如企业Wiki、产品手册、技术规范、业务文档和代码知识。两者的来源和作用域不同，但进入一次智能体执行时都面临同一个问题：**哪些信息应该在模型调用前主动取回，哪些信息应该等模型真正需要时再查询？**

这对应两条可以同时存在的取回路径。第一条发生在模型调用之前：系统根据当前任务、状态、作用域和预算，提前取得少量高概率需要的信息，交给上下文构建器形成当前视图。第二条发生在执行过程中：把同一套记忆和知识查询能力封装成工具，模型发现信息不足时主动发起查询，工具结果进入当前模型历史，再继续下一次模型调用。两条路径可以共用同一套底层数据服务，不需要分别维护两套记忆或知识系统。

```mermaid
flowchart TD
    U["当前用户输入 / 当前任务"] --> R["准备下一次模型调用"]
    R --> P{"是否需要主动预取"}
    P -->|"是"| S["记忆 / 知识 / 资源服务"]
    P -->|"否"| C["上下文构建器"]
    S --> C
    C --> M["模型调用"]
    M --> D{"还需要更多信息吗"}
    D -->|"否"| A["继续推理或返回结果"]
    D -->|"是"| T["工具调用"]
    T --> E["执行工具"]
    E --> S2["记忆 / 知识 / 资源服务"]
    S2 --> TR["工具结果"]
    TR --> R
```

### 2.2.1 模型调用前的主动预取

准备一次模型调用时，可以根据当前用户输入、任务状态、作用域和上下文预算，提前取得少量高概率会被使用的信息。例如用户要求“按我以前的Python代码习惯改这个实现”，稳定的编码偏好很可能第一次判断就需要；用户要求“根据项目接口规范检查这次修改”，当前项目的关键兼容约束也可以直接取回。这样模型不需要为了明显缺失的基础材料先额外执行一次工具查询。

主动预取在每次模型调用前重新判断。系统要基于最新的Tool Result、任务状态和当前问题决定是否需要预取以及应该查询什么。已经作为Tool Result写入历史的内容会随Session历史进入后续模型请求，不需要再次伪装成新的预取内容。

`memory.search()`和`knowledge.retrieve()`本身只是数据服务接口，不会自行决定什么时候执行。请求构建过程根据预取策略调用相应服务，再把返回结果与状态、任务资源等信息一起组织成动态上下文：

```python
prefetched = await context_builder.build(
    user_input=current_input,
    state=state,
    scopes={
        "user_id": user_id,
        "project_id": project_id,
    },
)
```

记忆服务内部可以处理作用域、时效性、冲突和排序；知识服务内部可以完成元数据过滤、Dense / BM25 / Hybrid召回、可选重排、阈值过滤和去重。上下文构建器消费这些已经整理好的结果，并负责跨来源组合和预算分配。初次召回多少条、是否重排、最终返回多少条，属于知识检索内部策略，不需要在上下文构建阶段重新实现。

### 2.2.2 模型通过工具按需继续取回

主动预取只能覆盖模型判断之前已经能够预见的信息需求。真实任务经常要先看到一部分结果，才知道下一步还缺什么。例如模型先查询“A公司2026年Q2财报”，发现利润下降主要来自原材料成本，随后才知道还需要继续查询采购价格、供应商变化或上一年度同期数据。这样的查询路径无法仅靠最初的用户输入一次性确定。

因此，记忆和知识查询能力还可以作为工具提供给模型。工具只负责把模型给出的查询条件转换成底层服务调用，例如：

```python
async def search_memory(query: str):
    return await memory.search(
        user_id=user_id,
        query=query,
        limit=5,
    )


async def search_knowledge(query: str):
    return await knowledge.retrieve(
        query=query,
        filters={"project_id": project_id},
        top_n=6,
    )
```

这些函数只是能力包装示例，不是固定协议。模型拿到`search_memory`或`search_knowledge`的工具定义后，可以在一次模型调用中发起查询；Runtime执行工具并记录Tool Result。如果还需要模型继续判断，就重新构造下一次模型请求。模型可以继续修改查询、扩大或缩小范围、沿来源读取更精确的证据，直到信息足够或者决定停止查询。

两类数据源在语义上仍然不同：记忆查询通常带用户、会话、项目等历史作用域，用来回答“过去发生过什么、以前形成过什么认知”；知识查询通常带知识域、项目、文档集合等作用域，用来回答“外部资料里有什么相关事实”。但它们都可以同时提供主动预取和工具查询两个入口：

| 取回方式 | 谁决定发起 | 适合的信息需求 |
| --- | --- | --- |
| 模型调用前主动预取 | 请求构建过程根据预取策略调用数据服务 | 高概率立即需要、查询范围明确、体积较小的背景信息 |
| 工具按需取回 | 模型发起工具调用，系统执行 | 多跳探索、查询词需要迭代、只有推理过程中才能确定的信息 |

实际系统通常会组合两种方式：第一次模型调用前只预取少量必要背景，让模型获得足够的起始条件；更深的历史和知识查询继续通过工具完成。这样既不会把所有记忆和知识塞进每一次请求，也不会让模型为了显而易见的基础信息浪费一次工具循环。

## 2.3 任务资源：文件、状态与任务产物

除了历史信息和长期知识，当前任务还会不断产生或获得新的资源，包括用户临时上传的文件、运行时状态以及智能体生成的任务产物。它们都属于系统事实，但进入模型之前仍然需要按当前任务选择、定位和读取。

### 2.3.1 任务文件：按当前任务读取必要内容

临时上传的文件和长期知识库不是同一种数据源。例如用户在当前任务中上传一份 `design.pdf`，它首先是一份与当前任务关联的资源，不需要因为后续可能使用检索就被重新定义成知识库。

上下文工程只关心这份资源在当前模型调用中怎样被消费：先根据当前任务确定是否需要读取，再通过稳定的资源引用定位文件，并只取得完成当前判断所需的范围。PDF可以按页或结构化片段读取，代码可以按文件、符号或行号读取；如果资源系统已经提供检索能力，也可以先检索相关片段，但检索只是读取手段，不改变任务文件本身的语义。

文件怎样上传、解析、切片、建立索引以及怎样维护处理状态，属于任务资源自身的生命周期。上下文构建器只消费资源系统已经提供的引用、可用状态和内容读取能力，并把真正需要的片段转换成当前模型视图。

任务文件进入上下文时，通常只需要两步：先判断当前任务是否真的需要这份资源，再根据资源系统返回的定位信息读取必要范围。资源系统如果已经提供检索能力，可以直接返回相关片段；如果支持按页、标题、符号或行号读取，也可以按当前问题进一步缩小范围。无论采用哪种方式，返回给上下文构建器的内容都应保留来源位置，使后续回答、继续读取和重新构建上下文能够回到同一份资源。

任务文件与长期知识的区别主要在作用域和生命周期：长期知识面向跨任务复用，任务文件服务当前会话或任务。两者底层都可能使用解析、切片和检索，但**检索是一种技术手段，不应该把所有使用检索的数据源都统称为知识库RAG。**

状态（State）和任务产物（Artifact）都属于系统真实保存的数据，但它们和模型消息不是同一层对象。状态描述任务现在进行到哪里、已经发生了什么、还有哪些约束没有解除；任务产物则保存智能体已经生成的文件、代码、报告等结果。上下文工程真正要做的不是把这些对象整体序列化给模型，而是基于当前任务生成一份**模型当前视图**：这一轮真正需要哪些状态事实、需要读取哪个产物的哪个版本和哪一部分，再把这些内容组织进模型请求。

状态存储和产物存储负责保存系统事实，上下文构建器只消费这些事实，并为当前模型调用选择必要部分。程序内部能够访问某份数据，不等于这份数据会自动进入模型输入。

### 2.3.2 状态信息

智能体执行过程中可以维护结构化状态，例如：

```python
state = {
    "goal": "读取工作区中的资料并生成摘要",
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

### 2.3.3 状态一致性

长任务里，状态可能同时被工具执行、人工审批、异步处理或其他智能体更新。一次模型请求如果分别读取了不同时间点的 `current_step`、审批结果和资源信息，就可能拼出一份彼此矛盾的当前视图。因此上下文构建应基于同一个确定的状态快照或状态版本完成筛选和资源定位。状态怎样持久化、怎样生成检查点以及怎样恢复执行由执行系统负责；对上下文构建而言，关键约束只有一个：**一次模型调用看到的状态事实必须来自同一个一致视图。**

### 2.3.4 任务产物：读取当前任务需要的结果

任务产物是智能体执行已经生成的结果，例如代码、报告、图片或结构化数据。上下文工程不负责定义这些产物怎样创建、版本化和持久化，只消费任务系统已经能够稳定定位的结果。当用户说“继续修改刚才生成的报告”时，上下文构建器需要根据当前任务关系取得对应产物，再读取完成这一轮判断真正需要的部分，而不是把整个产物重新塞进模型。

任务文件和任务产物的业务语义不同：前者通常是当前任务获得的输入材料，后者是执行过程中产生的结果；但在进入上下文以后，它们都可以抽象成“可定位、可按范围读取、可追溯来源”的任务资源。上下文片段应尽量保留资源身份、当前读取范围以及资源系统提供的版本或来源信息，用来判断模型看到的是哪一份事实。产物本身的生命周期和写入冲突由任务交付系统处理。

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

这里真正需要建立的边界是：**状态和任务资源保存系统事实，上下文构建器只生成当前模型视图。** 模型执行以后产生的新状态和新产物重新写回各自的数据系统，下一轮再从新的状态快照和资源信息重新构建上下文，而不是让模型上一轮看到的文本反过来成为系统唯一的事实来源。

> 工程上，上下文构建器不应该拥有或修改状态、任务文件和任务产物。它更像一个只读的组装层：拿到确定的状态快照和资源定位信息，选择本轮需要的事实，读取必要内容，并形成模型当前视图。真正的状态变更和产物写入应通过各自的数据管理能力完成，再进入下一轮上下文构建。

## 2.4 多智能体中的上下文传递

进入多智能体系统以后，上下文不再只是在“系统和一个模型之间”流动，而会跨越不同智能体的执行边界。同一条用户请求可能由协调智能体拆成多个子任务，再分别交给研究、编码或文档智能体处理。这里真正需要解决的不是“怎样把父智能体的上下文复制过去”，而是：**当前子任务究竟需要知道什么，以及子智能体完成以后应该把什么带回来。**

### 2.4.1 进入子智能体前

一个子智能体通常不需要继承父智能体看到的全部内容。父智能体可能已经积累了几十轮模型消息、多个文件、长期记忆、其他分支结果和大量工具历史，而当前子任务真正需要的往往只是目标、不能违反的约束、已经确认的事实、所需资源以及预期结果。因此任务交接仍然是一轮上下文选择：围绕子任务重新构造最小充分信息，同时隔离父智能体的无关历史和其他执行分支。交接数据可以结构化保存，Task和Handoff契约由编排层维护。

### 2.4.2 子智能体独立执行

子智能体收到交接信息以后，应当基于自己的能力配置独立构建上下文。它自己的系统提示词、模型配置、工具、技能和权限属于这个智能体本身，不需要由父智能体在每次交接时复制；父智能体传递的是这一次要做什么，以及完成任务所需的事实、约束和资源。子智能体再围绕这些信息形成自己的第一轮模型输入。

执行开始以后，子智能体应当拥有自己的模型消息和执行状态。协调智能体、研究智能体和编码智能体可以共享同一份任务事实或资源引用，但不应该默认共享同一条不断增长的 `messages[]`。否则不同智能体的工具调用、中间过程和错误恢复会混进一条历史中，既增加上下文体积，也很难恢复“哪段模型交互属于哪个执行单元”。因此更稳妥的边界是：**任务事实和资源可以共享，具体智能体的模型消息分别维护。**

### 2.4.3 返回父智能体时

上下文传递是双向的。子智能体执行了十几轮，并不意味着这些模型消息都应该原样返回父智能体；父智能体真正需要的是这次子任务得到的结论、关键证据、产生的任务产物，以及是否还有未完成事项。详细模型消息、工具调用和中间过程继续留在子智能体自己的执行记录中，需要追查时再按任务或证据来源读取。

因此返回父智能体的应该是一份经过选择的任务结果，而不是完整执行历史。结果契约、状态更新和共享State的写权限由编排层维护；上下文构建只选择父智能体下一次模型调用真正需要的结果内容。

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

## 2.5 上下文怎样进入模型请求

至此，上下文构建器已经解决了“这一轮需要什么信息”：历史模型消息从短期记忆恢复，状态、长期记忆、知识、任务文件、任务产物和子智能体交接结果也已经按当前任务完成选择和取回。剩下的最后一步，是把这些程序侧数据真正变成模型这一轮能够看到的输入。这里最重要的边界是：**用户真正说过什么，和程序最终发送给模型的本轮输入，不一定是同一个对象。** 动态上下文可以在调用模型前临时加入，但不应该因此改写用户原始消息，也不应该在调用结束后整体写回消息历史。

### 2.5.1 原始用户消息与本轮模型输入

假设用户只说了一句“根据上传的PRD修改刚才生成的架构文档”。这句话是用户真实产生的消息，应当原样进入消息存储。但模型真正执行这一轮任务时，还可能需要当前任务状态、相关长期记忆、PRD片段以及 `architecture.md` 的当前版本。程序因此可以在请求模型之前，把这些信息和原始用户请求一起组织成本轮模型输入，例如：

```plain text
<context>
当前任务状态：
- 已获得用户确认
- 当前产物：architecture.md v3

相关用户偏好：
- 技术文档倾向简洁表达

相关PRD：
...

当前任务产物：
...
</context>

<request>
根据上传的PRD修改刚才生成的架构文档。
</request>
```

这里的 `<context>` 和 `<request>` 只是便于区分内容边界的一种写法，并不是固定协议。真正重要的是数据生命周期：**原始用户消息负责记录用户实际说过什么，本轮模型输入负责让模型在当前时刻看到完成任务所需的信息。** OpenAI Agents SDK也区分程序侧持有的上下文与真正进入模型的上下文；程序拥有某份数据，并不意味着模型会自动看到它。

### 2.5.2 动态上下文按照语义进入模型请求

状态、长期记忆、知识、任务文件、任务产物和子智能体结果都可能成为本轮动态上下文，但它们不需要被强制塞进同一种消息结构。稳定原则是：**先判断这段信息在当前请求中的语义身份，再映射到模型接口能够表达这种身份的位置。** 任务参考事实可以与当前用户请求一起组织成当前任务输入；工具结果继续使用工具结果结构；文件、图片等内容在模型接口支持时使用原生内容类型；真正要求模型遵守的规则则进入系统或开发者指令。

因此，一次模型调用可以抽象成：`系统 / 开发者规则 + 历史模型消息 + 当前任务输入及原生内容 + 当前工具定义 → 大语言模型`。状态、记忆、知识和资源不应该被伪造成新的历史消息，也不应该因为都是动态产生的就失去各自语义。下一轮任务发生变化时，上下文构建器重新选择，输入渲染器再按照当前模型接口重新映射。

### 2.5.3 不同语义应该放在不同输入位置

模型请求中的内容不能只按“静态还是动态”分类，更重要的是它在当前调用中承担什么语义。真正要求模型遵守的程序规则，例如“当前环境只读，禁止创建、修改或删除文件”“只有用户明确确认后才能执行支付”，应进入当前模型接口提供的系统或开发者指令位置。判断标准是：**它是给模型参考的数据，还是模型必须遵守的规则。**

另一类情况是模型接口已经提供专门结构的数据。工具结果应该继续保持工具调用与工具结果的关联；文件、图片等内容如果当前模型接口支持原生输入，也不必为了统一格式先全部转换成普通文本。这样既能保留原始语义，也避免把所有模型输入都压缩成一条超长的用户消息。

| 信息 | 默认进入方式 | 原因 |
| --- | --- | --- |
| 智能体身份、长期规则 | 系统 / 开发者指令 | 属于模型需要遵守的规则 |
| 权限、安全、运行约束 | 系统 / 开发者指令 | 属于程序控制的执行边界 |
| 状态事实、长期记忆 | 当前任务输入中的参考数据 | 帮助理解当前任务 |
| 知识、任务文件、任务产物、交接结果 | 当前任务输入，或接口原生内容类型 | 属于任务参考数据 |
| 当前用户请求 | `user` | 保留用户真实意图 |
| 工具结果 | 接口原生工具结果结构 | 保持工具调用关联 |

这个边界同时也是安全边界。知识库、网页、PDF、代码注释和任务文件里都可能出现看起来像系统命令的文字，但它们的身份仍然是外部或任务数据。**一段内容是否属于高优先级指令，由它的可信来源和系统职责决定，而不是由这段文字看起来多像一条指令决定。**

### 2.5.4 上下文构建器与输入渲染

每次模型调用之前，系统都会重新进入请求构建链路。上下文构建器根据当前输入、状态、作用域和预算形成这一轮需要的动态上下文；主动预取到的记忆、知识和任务资源片段在这里参与组合，上一轮已经产生的工具结果则继续留在模型历史中。输入渲染器再把动态上下文映射成当前模型接口能够消费的输入，同时保持系统规则、历史消息、当前用户请求和工具结果各自原有的位置。

一个最小调用关系可以写成：

```python
context = await context_builder.build(
    user_input=user_input,
    state=state,
    scopes=scopes,
    budget=context_budget,
)

current_input = renderer.render(
    user_input=user_input,
    context=context,
)

request = ModelRequest(
    instructions=instructions,
    messages=[*history_messages, UserMessage(current_input)],
    tools=tools,
)

response = await llm.chat(request)
```

如果模型返回工具调用，Runtime执行相应工具，并把Tool Result按`tool_call_id`写回模型历史。需要继续判断时，再由上下文构建器基于最新Session历史形成新的动态视图，输入渲染器映射到模型接口，随后发起下一次模型调用。Agent Loop就这样反复推进，直到模型给出最终结果。

### 2.5.5 发送与保存的边界

本轮发给模型的内容不能直接等同于下一轮要恢复的历史。上面的 `UserMessage(current_input)` 里可能包含几千个Token的状态、记忆、知识和文件片段；如果模型调用结束后把整条增强消息写回短期记忆，下一轮恢复历史时就会再次带上旧状态和旧检索结果，然后上下文构建器又注入一份新的动态上下文，内容会快速重复和膨胀。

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

上下文构建器不是最终Prompt本身，而是模型调用之前的信息选择层；选择完成以后，还要经过输入渲染才能形成当前模型请求。请求执行结束后，真实消息进入短期记忆，动态上下文和完整请求进入追踪或评测体系，下一轮再从新的系统事实重新构建上下文。

## 2.6 把模型请求构建放回执行循环

每次模型调用前都重新构造模型请求。系统先取得已有模型历史和当前任务状态，再根据预取策略选择记忆、知识、任务文件和任务产物等动态来源，由上下文构建器形成当前视图；输入渲染器完成输入映射，工具路由提供本次调用可用的`tools[]`，最后对完整请求做Token检查。模型响应如果包含Tool Call，Runtime完成工具执行并记录Tool Result；需要继续判断时，再重新执行同一套请求构建过程。

### 上下文构建

```mermaid
flowchart LR
    H["当前模型历史"] --> R["准备下一次模型调用"]
    S["当前任务状态"] --> R
    U["当前用户输入 / 当前任务"] --> R
    R --> P["预取策略"]
    P --> D["记忆 / 知识 / 任务资源"]
    D --> C["上下文构建器"]
    R --> C
    C --> V["动态上下文"]
    V --> E["输入渲染器"]
    T["本轮tools[]"] --> Q["模型请求"]
    I["系统 / 开发者规则"] --> Q
    H --> Q
    E --> Q
```

### 模型调用与执行循环

```mermaid
flowchart TD
    Q["模型请求"] --> B{"Token预算是否安全"}
    B -->|"否"| X["上下文压缩"]
    X --> C2["更新后的上下文"]
    C2 --> Q
    B -->|"是"| L["大语言模型"]
    L --> O{"输出类型"}
    O -->|"最终结果"| F["执行收尾"]
    O -->|"工具调用"| RT["执行工具"]
    RT --> TR["记录Tool Result"]
    TR --> NEXT["准备下一次模型调用"]
    NEXT --> H2["更新模型历史"]
    H2 --> Q
```

因此，一次智能体执行中可能会多次构建模型请求。主动预取解决“模型第一次判断前就应该拥有的基础信息”，工具查询解决“模型在推理过程中才发现缺失的信息”。两者产生的数据都会影响后续模型调用，但生命周期不同：预取结果只属于当前动态上下文，工具结果则是已经真实发生的模型交互记录。

**常见错误**

- 系统里有什么就全部发给模型；
- 把长期记忆检索结果全部注入；
- 把长期知识库和当前临时上传文件都叫成同一个RAG；
- 用户上传文件以后把全文永久塞进消息历史；
- 状态对象直接序列化给模型，不做任务相关转换；
- 所有工具永久暴露给模型；
- 多智能体之间复制完整父上下文；
- 不区分程序规则和任务数据，把所有内容都塞进同一条 `user` 输入；
- 工具结果、文件或图片已经有模型接口原生输入结构时，仍然强制转换成普通文本；
- 只考虑相关性，不考虑作用域、时效性和模型窗口限制。

### 2.6.1 最小参考实现

下面用一个只依赖Python标准库的最小实现，把“多种上下文来源 → `ContextBuilder`形成动态上下文 → `ContextRenderer`生成本轮输入 → `ModelRequest`组装完整请求”串起来。各数据源使用内存实现模拟，代码只表达组件关系，不代表固定框架接口。

**定义上下文对象**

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

**模拟长期知识和任务文件读取**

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
        # 这里用关键词得分模拟RAG内部的召回 / 排序。
        # 实际实现可按需要替换为Dense / BM25 / Hybrid + Reranker。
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

这里故意把长期知识和任务文件分成两个接口。它们都可以使用检索，但一个面向跨任务复用的知识，另一个只在当前任务关联的资源范围内读取内容。上下文构建器只消费各数据源返回的结果，不承担文件解析、索引建立或资源生命周期管理。

**实现上下文构建器和输入渲染器**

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
        file_ids = [file.file_id for file in files]
        file_context = self.task_files.search(user_input, file_ids)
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

**构造一次完整请求**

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
        "design.pdf第 3 页：当前模块计划拆分为parser、indexer、retriever。",
        "design.pdf第 8 页：UI使用深色主题。",
    ]
})
memory_service = MemoryService([
    MemoryItem("用户偏好Python。", tags=["Python", "代码"]),
    MemoryItem("用户喜欢长距离徒步。", tags=["徒步", "旅行"]),
])
tool_pool = [
    ToolSpec("read_code", "读取项目代码", ["项目", "代码", "修改"]),
    ToolSpec("weather", "查询天气", ["天气"]),
]
# 假设前文的工具路由 / 工具检索已经决定本轮只暴露read_code。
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
    instructions="你是代码分析Agent。只依据当前任务提供的信息完成分析。",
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

# 消息存储保存用户真正说过的话，而不是增强后的current_input。
persisted_user_message = {
    "role": "user",
    "content": user_input,
}

print(json.dumps(asdict(request), ensure_ascii=False, indent=2))
print("持久化user:", persisted_user_message)
```

运行结果应该能够看到：

- MemoryService根据当前问题返回相关记忆，与当前问题无关的旅行记忆不会交给ContextBuilder；
- KnowledgeStore在自己的检索逻辑内部完成候选排序，最终只把相关知识片段交给ContextBuilder；
- TaskFileService只从 `file_design_pdf` 指向的当前文件范围内取回相关片段；
- `weather` 在进入ContextBuilder之前就已经被工具路由排除，本轮 `tools[]` 只有 `read_code`；
- `ContextBuilder` 不再重新执行Memory / RAG / Tool的筛选算法，只负责调用数据源并形成 `ContextBundle`；
- `ContextRenderer` 把 `ContextBundle` 和当前原始用户请求组织成临时的 `current_input`；
- `ModelRequest` 再把历史 `messages`、当前模型输入、系统指令和本轮 `tools[]` 组装起来；
- 历史 `messages` 仍然保持独立，其中如果已有 `tool_call / tool_result`，会和普通消息一起恢复；
- 持久化的 `user` 消息仍然是原始 `user_input`，而不是已经注入动态上下文的 `current_input`。

这就是上下文工程最核心的闭环：**系统拥有很多信息，但每一次模型调用都重新决定这一轮究竟让模型看到什么。**

## 本章参考来源

\[1\] [OpenAI Agents SDK - Context Management](https://openai.github.io/openai-agents-python/context/)

\[2\] [LangGraph - Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)

\[3\] [OpenAI Agents SDK - Usage](https://openai.github.io/openai-agents-python/usage/)

\[4\] [Pinecone - Rerank results](https://docs.pinecone.io/guides/search/rerank-results)
