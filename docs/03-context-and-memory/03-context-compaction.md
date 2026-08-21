# 第三章 上下文压缩（Context Compaction）：长任务如何持续运行

第二章已经解决了“这一轮模型应该看到什么”：系统在模型调用前选择历史消息、状态、记忆、知识、任务文件和任务产物，并在真正发送之前检查完整请求是否仍处于安全预算内。但只要智能体足够长时间地执行，哪怕每一轮选择都合理，上下文还是会继续增长。代码智能体会不断读取新文件、执行搜索和测试、修改代码、观察结果，再基于新的事实继续下一步；这些历史并不是简单的无关噪音，却不可能永远原样留在同一个上下文窗口中。

长任务最终会遇到一个无法绕开的边界：当前模型上下文已经装不下继续执行所需的信息。此时不能简单丢掉最早的消息，也不能只追求减少令牌（Token）；系统需要在缩短历史的同时保留足够的任务语义和执行状态，让智能体从正确的位置继续。上下文压缩解决的就是这次跨上下文的任务交接。

OpenAI Codex 的官方压缩提示把这类操作称为“上下文检查点压缩（Context Checkpoint Compaction）”，要求生成一份能够交给另一个大语言模型继续工作的任务交接，其中保留当前进度、关键决策、约束、剩余工作和继续执行所需的数据。Codex 在触发压缩后，会用更小的历史表示替换较老输入，再继续后续执行。Claude Code 的实现路线略有不同，但遵循相同原则：接近窗口上限时先清理较旧的工具输出（Tool Output），仍然不足时再总结对话；持久规则则放在 `CLAUDE.md` 等独立事实源中，在压缩以后重新加载，而不是完全依赖摘要保真。[1](#ref-1) [2](#ref-2) [3](#ref-3)

## 1. 业界常见的五类长上下文处理方法

上下文变长以后，并不存在一种统一的压缩算法。不同方案处理的对象、损失程度和恢复能力都不同。LangChain 把常见处理方式分为消息裁剪（Trim Messages）、消息删除（Delete Messages）和消息摘要（Summarize Messages）；Anthropic 提供上下文编辑（Context Editing）来清理旧工具结果，也提供上下文压缩（Compaction）用摘要替换较老历史；Codex 的检查点压缩则直接面向长任务续接。LLMLingua / LongLLMLingua 属于提示词压缩（Prompt Compression）路线，主要压缩输入文本本身，目标是减少令牌占用和推理成本。[6](#ref-6) [7](#ref-7) [8](#ref-8)

| 方法 | 核心操作 | 适合场景 | 主要风险 |
| --- | --- | --- | --- |
| 截断与滑动窗口（Truncation / Sliding Window） | 按消息数或令牌（Token）保留最近历史，删除更早内容 | 简单对话、历史价值快速衰减 | 早期约束和关键事实会直接丢失 |
| 上下文编辑（Context Editing） | 选择性清除旧工具结果、思考块等低价值内容 | 工具密集型智能体 | 只能回收可删除部分，不能无限延长任务 |
| 滚动摘要与递归摘要（Rolling / Recursive Summarization） | 用摘要替换旧历史，并随新历史持续更新摘要 | 长对话、长期线程 | 多次摘要后可能发生语义漂移 |
| 上下文检查点压缩（Context Checkpoint Compaction） | 把旧执行历史整理成面向下一阶段的任务交接 | Coding Agent、长任务 Agent | 需要额外的状态和恢复设计 |
| 提示词压缩 | 按句子、令牌或信息密度压缩输入文本 | 超长 RAG、静态提示词（Prompt）、推理成本优化 | 压缩了文本，不等于恢复了智能体执行状态 |

这些方法解决的问题不同。截断和上下文编辑成本低、结果确定；摘要和检查点压缩会损失部分原始历史，但能保留更长时间的任务语义；提示词压缩主要优化输入文本。长任务通常需要组合使用：只保留最近消息会丢掉早期约束，只做摘要会让运行状态过度依赖自然语言，只清理工具结果仍会碰到窗口上限，而令牌级提示词压缩也不能决定任务应该从哪一步继续。

LangChain 的 `SummarizationMiddleware` 会在摘要旧消息时保留近期消息；Anthropic 的 `clear_tool_uses_20250919` 从较老的工具结果开始清理，并允许配置保留范围和最小释放量；Codex 的检查点压缩提示词则要求任务交接保留进度、决策、约束、剩余工作和关键数据。我们采用的方案沿用这三类机制，再补上运行时状态和恢复校验。[6](#ref-6) [7](#ref-7) [2](#ref-2)

继续使用一个贯穿本章的编码智能体（Coding Agent）案例。用户要求智能体修改一个真实仓库中的重试机制，并明确两个约束：不能修改数据库结构，必须保持向后兼容。智能体先搜索代码，再阅读核心文件，随后修改解析器、运行测试、定位失败日志、继续修复验证逻辑。执行几十轮以后，当前请求里可能已经同时包含系统和开发者指令、工具定义、历史模型消息、旧的代码片段、测试输出、当前任务状态以及刚刚读取的新文件。

这时最容易产生一个错误理解：既然上下文窗口快满了，就把最早的消息删除，或者让模型把历史总结一下。问题在于长任务不是普通聊天。历史中混合了至少四类完全不同的信息：有些只是已经失去价值的过程噪音；有些仍然需要模型理解；有些是决定任务正确性的系统事实；还有一些内容虽然很大，却已经保存在文件、数据库或任务产物系统中，可以在需要时重新读取。把它们全部当成“聊天历史”进行同一种摘要，本身就是错误的数据抽象。

一次模型调用看到的是当前任务的**工作上下文**，不是系统拥有的全部事实。上下文压缩会用一份更小的工作上下文替换当前历史，两者不需要逐字等价，但新上下文必须保留继续执行所需的最小充分信息。

例如前 40 轮里，智能体已经完成 `parser` 和 `validation` 修改，目前正在处理兼容性测试。压缩后不需要再次携带几十次 `grep`、完整测试日志和所有旧文件正文，但必须保留当前目标、已完成修改、仍然失败的测试、用户约束、工作区变更和下一步动作。令牌数量从 120K 降到 20K，如果这些信息丢了，压缩仍然失败。

**工程判断：** 压缩是否成功，主要看恢复后能否从正确状态继续执行，而不是只看令牌减少了多少。压缩率是资源指标，连续执行正确性才是任务指标。

## 2. 我们采用分层上下文压缩：先清理，再交接，最后恢复

单一方法很难同时解决空间回收、历史语义保留和任务恢复三个问题。我们采用一套**分层上下文压缩**：先清理能够安全移除的低价值内容；空间仍然不足时，把较老历史整理成任务交接；最后从当前真实状态重新构造模型上下文。这是对 Codex、Claude 和 LangChain 等实现的工程归纳，不是行业统一方法。

**第一阶段是清理低价值内容。** 旧工具结果、重复文件读取、已经被后续结果覆盖的搜索片段和大型日志，只要能够确定不会影响后续执行，就优先删除、缩短或外置。这一阶段对应 Anthropic 的上下文编辑（Context Editing）一类做法。核心原则是：**能直接清理的内容，不要先交给模型摘要。**

**第二阶段是生成任务交接。** 如果清理之后上下文仍然过长，就保留近期历史不动，把更早的执行历史压缩成一份面向后续模型的任务交接。它不是普通的“聊天摘要”，而要明确当前目标、已经完成什么、剩余什么、做过哪些关键决策、有哪些不能违反的约束、哪些尝试失败过，以及下一步从哪里继续。这一阶段最接近 Codex 的检查点压缩（Checkpoint Compaction）。

**第三阶段是恢复任务上下文。** 任务交接生成以后，再从真实数据源重新加载任务状态、计划、工作区、任务产物、智能体规则、记忆和工具等信息，重新构造下一轮模型需要的上下文。最终送给模型的是 `任务交接 + 近期历史 + 当前状态 + 当前资源 + 当前规则`，而不是单独一段摘要。这个过程对应上下文恢复（Rehydration）。

这套方法可以归纳成三个工程原则：**能直接清理的先清理；需要保留的历史整理成任务交接；关键事实始终从真实数据源恢复。** 最终验收目标也不是压缩率，而是**连续执行正确性**：压缩以后智能体能不能从正确状态继续，而不需要重新探索整个任务，也不会重复执行已经成功的副作用操作。

```mermaid
flowchart LR
    A["完整工作上下文"] --> B{"超过高水位？"}
    B -->|"否"| C["直接调用模型"]
    B -->|"是"| D["清理低价值内容<br>上下文编辑"]
    D --> E{"回到低水位？"}
    E -->|"是"| C
    E -->|"否"| F["生成任务交接<br>压缩旧历史"]
    F --> G["恢复任务上下文<br>重新加载真实状态"]
    G --> H["验证并重新计数"]
    H --> I{"请求安全?"}
    I -->|"是"| C
    I -->|"否"| D
```

水位控制负责决定何时启动压缩；上下文编辑负责先释放低风险空间；任务交接承接无法直接重建的历史语义；恢复阶段再从事实源加载当前状态。要让任务跨越上下文窗口继续运行，模型当前看到的文本必须和系统真实状态分开。模型上下文是一份临时视图，任务目标、执行进度、工作区文件、任务产物、审批状态和持久规则则应该有自己的事实来源。只要某类信息在压缩后还能从确定的数据源重新获得，就没有必要强迫自然语言摘要永久承担它。

在前面的编码智能体案例里，“不能修改数据库结构”如果只是用户 30 轮以前的一句话，那么它可能在多次摘要后逐渐弱化；更稳妥的方式是把已经确认的硬约束同时投影到任务状态或任务契约中。“parser 已经修改完成”不应该只依赖摘要记忆，而应该由 计划 / 步骤状态（Step State） 或可验证的工作区结果提供事实锚点；代码本体继续存在工作区中，完整测试日志可以进入运行记录或任务产物存储。压缩摘要负责解释“发生了什么以及下一步怎么接”，而不是成为这些对象唯一的数据库。

| 信息类型 | 压缩时默认处理 | 压缩后的事实来源 |
| --- | --- | --- |
| 系统 / 开发者规则 | 不总结，重新注入 | Agent 配置、项目规则、Policy |
| 任务目标、硬约束、审批状态 | 结构化保留并重新投影 | 任务状态 / Plan / 运行时状态 |
| 较旧的模型交互历史 | 摘要或裁剪 | 完整 Message / Trace Store |
| 最近几轮关键交互 | 尽量原样保留 | 消息存储 |
| 大型 工具结果 | 保留结论、错误定位和稳定引用 | Tool Execution Record / Artifact |
| 代码、文件、报告等任务资源 | 正文退出常驻上下文，保留路径、版本和必要摘要 | Workspace / File Store / 任务产物存储 |
| 长期记忆与知识 | 不固化进永久摘要，下一轮按任务重新检索 | Memory / Knowledge Service |
| 工具 / 技能定义 | 按当前任务重新路由和加载 | 智能体定义 / Tool Registry |

原则很简单：**能从事实源重新取得的信息就重新取得，只有无法直接重建、但后续仍然需要的历史语义才进入摘要。** Claude Code 在压缩后仍会加载 `CLAUDE.md` 和自动记忆（Auto Memory），不会把持久规则永久折叠进某一次对话摘要。[3](#ref-3)

工具调用和工具结果必须按完整交互处理，不能因为裁剪边界落在两者之间而只保留一侧。如果模型协议要求调用和结果成对出现，压缩器就以完整交互单元为裁剪边界。带有外部副作用的工具还需要把真实执行状态写入运行时记录，恢复后的模型不负责猜测操作是否已经执行。

**边界 / 注意：** 压缩摘要是派生信息，不是事实来源。关键约束、已完成步骤、审批结果、文件版本和有副作用的执行结果如果只能从摘要中恢复，说明系统把运行状态错误地塞进了模型上下文。

## 3. 调用前预算检查（Preflight Budget）：用高、低水位决定什么时候进入压缩

分层上下文压缩不按“消息达到 20 条”这类固定数量触发，而是判断下一轮完整模型请求是否已经接近安全预算。第二章已经解释了上下文预算（Context Budget），这里直接把它落到触发条件上。假设模型总窗口为 `W`，需要为模型输出预留 `R_out`，为下一步可能突然增长的工具结果或文件读取预留 `R_growth`，再保留安全余量 `R_safe`，那么本轮可安全使用的最大输入预算可以写成：

```plain text
B_input = W - R_out - R_growth - R_safe
```

实际请求大小也不能只统计 `message.content`。应尽量对最终准备发送的请求计数，把指令、工具定义结构（Tool Schema）、消息、当前输入和动态上下文都算进去：

```plain text
T_request = T_instructions + T_tools + T_messages + T_dynamic + T_current
```

触发策略不只设置一个阈值，而是采用**高低水位（High / Low Watermark）**：高水位决定什么时候进入上下文压缩，低水位决定一次压缩至少要释放到什么程度。例如 `B_input = 100K`，可以在 85K 触发，但要求压缩后至少回到 55K～60K。这样可以避免刚从 85K 压到 82K，下一次测试日志一进来马上再次触发的 压缩抖动（compaction thrashing）。

策略对象可以写成：

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class CompactionPolicy:
    context_window: int
    reserved_output: int
    expected_growth: int
    safety_margin: int
    high_ratio: float = 0.85
    low_ratio: float = 0.55
    recent_tail_tokens: int = 20_000

    @property
    def input_budget(self) -> int:
        return (
            self.context_window
            - self.reserved_output
            - self.expected_growth
            - self.safety_margin
        )

    @property
    def high_watermark(self) -> int:
        return int(self.input_budget * self.high_ratio)

    @property
    def low_watermark(self) -> int:
        return int(self.input_budget * self.low_ratio)

    def should_compact(self, request_tokens: int) -> bool:
        return request_tokens >= self.high_watermark
```

`0.85 / 0.55` 只是示例值，不是行业统一常量。生产配置应根据模型窗口、典型工具结果的 P95 大小、最大输出和任务类型校准。编码智能体如果一次测试经常返回 20K Token，就需要给 `expected_growth` 留出更大空间；普通对话的增长幅度更小，可以把高水位设得更靠近窗口上限。水位机制解决的是“何时触发”和“至少压到多小”，具体比例应由运行数据确定。

触发点应该放在模型调用之前、完整请求已经被上下文构建器构建出来之后：

```python
request = context_builder.build(run_id, user_input)
request_tokens = token_counter.count_request(request)

if policy.should_compact(request_tokens):
    request = await compaction_manager.compact(request, run_id)

response = await llm.chat(request)
```

这样运行时（Runtime）看到的是真正准备发给模型服务商（Provider）的请求，也就不会出现 记忆模块只知道历史消息长度，却不知道工具结构、动态文件片段和当前输入已经把窗口占满的问题。

有了事实边界以后，上下文压缩才能进入智能体循环。触发点应该位于下一次模型调用之前，因为只有这个位置能够看到最终准备发送的请求：历史消息已经恢复，动态上下文已经选择，当前工具定义和指令也已经确定。这里沿用第二章已经建立的预算机制，不再重新发明 令牌计算；运行时只需要判断“当前完整请求 + 预留模型输出 + 预计下一步增长 + 安全余量”是否仍然处于有效窗口内。

单纯使用固定比例阈值并不可靠。`if current_tokens > context_window * 0.8` 只考虑当前占用，没有考虑不同任务下一步可能增加的工具结果、文件内容，也没有把模型输出预留和安全余量纳入判断。一次普通对话后面可能只增加几百 Token，而一次代码搜索、测试或文件读取可能瞬间返回几万 Token。更重要的是，上下文压缩本身也需要可用空间才能完成；如果一直拖到请求接近填满窗口才开始总结，压缩动作本身就可能失败。Claude Code 官方错误文档就记录了 `Conversation too long`：自动压缩触发时剩余空间已经不足，导致摘要无法生成。[4](#ref-4)

执行顺序如下：

```mermaid
flowchart LR
    A["准备下一轮模型调用"] --> B["构建完整工作上下文"]
    B --> C{"仍在安全预算内？"}
    C -->|"是"| H["调用模型"]
    C -->|"否"| D["清理低价值内容<br>裁剪 / 缩短 / 外置"]
    D --> E["生成任务交接<br>压缩旧执行历史"]
    E --> F["恢复任务上下文<br>重新加载规则、状态、资源引用"]
    F --> G["验证并重新计数<br>检查不变量与请求大小"]
    G --> C
    H --> I["执行工具 / 更新状态"]
    I --> A
```

**检查点记录压缩发生在哪个执行边界。** 它不复制全部历史，只记录恢复时需要校准的版本和范围，例如 `compaction_id`、`run_id`、任务状态版本、工作区版本或 Git HEAD、任务产物引用，以及这次压缩覆盖到哪个消息序号。这样即使摘要有误，也能追溯它基于哪一段执行历史生成。

**压缩阶段负责减少常驻上下文。** 已经失去后续价值的寒暄、重复确认和旧探索可以直接裁剪（Trim）；仍有价值但不需要逐字保留的历史进入任务交接；大型工具结果只保留错误原因、关键证据和定位信息，完整原文留在运行记录或任务产物中；大文件和代码正文只保留稳定引用，需要时再读取。

任务交接需要保留**目标、进度、关键决策、约束、已知事实、失败记录、任务产物和下一步动作**。Codex 的官方压缩提示词要求的也是当前进度、关键决策、约束、剩余工作和继续执行需要的数据。[2](#ref-2)

**恢复阶段重新读取当前事实。** 新的模型输入不只有摘要。运行时还要从智能体定义加载系统规则和当前工具、技能，从任务状态取得目标、约束和进度，从工作区和任务产物存储恢复资源引用，并根据当前任务重新检索必要的长期记忆和知识。这些内容继续由第二章的上下文构建器统一组织。

恢复完成后重新校验任务目标、硬约束、待办步骤、任务产物引用和工具调用关系，再计算完整请求大小。请求仍然超出安全预算时继续收缩可压缩部分；只有校验通过并回到安全区，才进入下一次模型调用。

**工程判断：** 运行时（Runtime）负责判断下一次模型调用是否仍然安全，上下文管理器和压缩器负责执行压缩；消息存储、任务状态、工作区和任务产物存储继续保存原始事实。压缩逻辑不放进记忆模块，也不让通用 `llm.chat()` 承担任务状态管理。

## 4. 清理低价值上下文：先处理可以安全移除的内容

达到高水位后，第一阶段不是立刻调用另一个模型总结整段历史，而是先做**确定性上下文编辑（Context Editing）**。这一阶段只处理可以明确判断为低风险、可重新获取或已经失去继续执行价值的内容，目标是尽量在不引入新的语义损失前提下回到低水位。

Anthropic 的 `clear_tool_uses_20250919` 是很典型的实现：当输入令牌超过阈值后，从最旧的工具结果开始清理，保留最近若干次工具调用；还可以通过 `clear_at_least` 要求一次至少释放一定数量的令牌，并用 `exclude_tools` 排除绝不能自动清理的工具。这个设计比简单 `messages = messages[-N:]` 更适合智能体，因为真正快速膨胀的往往不是普通用户消息，而是文件读取、搜索、Shell、测试和数据库查询的结果。[6](#ref-6)

实现时先把历史转换成能够按交互单元处理的数据。**工具调用和工具结果属于同一次完整交互**，裁剪边界不能把两者拆开：

```python
from dataclasses import dataclass
from typing import Literal

@dataclass
class HistoryItem:
    id: str
    kind: Literal["user", "assistant", "tool_call", "tool_result", "summary"]
    content: str
    tool_name: str | None = None
    tool_call_id: str | None = None
    tokens: int = 0
    artifact_ref: str | None = None
```

这里不能把“最近 K 次”“关键工具”写成没有来源的规则。是否允许清理一条工具结果，至少要同时看**工具本身的执行语义**和**这一次调用的真实状态**。工具注册时声明它是否会产生外部副作用、是否可以安全重放、是否必须保留执行凭据；运行时记录这次调用是否已经结束、是否有稳定的操作编号、结果摘要和任务产物引用。这样判断依据来自程序状态，而不是在压缩时临时猜测。

| 判断项 | 实际依据 | 默认处理 |
| --- | --- | --- |
| 近期交互 | 从最新消息向前累计，直到达到 `recent_tail_tokens` 预算 | 保留原文，并保持工具调用与工具结果完整配对 |
| 未决操作 | 运行时状态为 `pending / running / unknown` | 不清理，先确认真实执行结果 |
| 有副作用的工具 | 工具注册信息 `side_effect=True` | 只有操作编号、状态和结果摘要已经持久化后，才把长结果替换成执行凭据 |
| 可重放的只读工具 | `replayable=True` 且操作已经结束 | 旧结果可以清理；需要原文时重新调用或读取任务产物 |
| 大型结果已经外置 | 存在稳定的 `artifact_ref` | 原文替换为任务产物引用 |
| 必须保留的结果 | 工具策略 `always_keep=True` | 不自动清理 |

“关键工具”因此不应该写成 `payment`、`deploy_production` 这样的名字列表。更稳妥的方式是在工具注册阶段声明保留策略：

```python
from dataclasses import dataclass
from enum import Enum

@dataclass(frozen=True)
class ToolRetentionPolicy:
    side_effect: bool
    replayable: bool
    require_receipt: bool = False
    always_keep: bool = False

class OperationStatus(str, Enum):
    PENDING = "pending"
    RUNNING = "running"
    SUCCEEDED = "succeeded"
    FAILED = "failed"
    UNKNOWN = "unknown"

@dataclass
class OperationRecord:
    tool_call_id: str
    tool_name: str
    status: OperationStatus
    operation_id: str | None = None
    idempotency_key: str | None = None
    result_digest: str | None = None
    artifact_ref: str | None = None

TOOL_POLICIES = {
    "read_file": ToolRetentionPolicy(
        side_effect=False,
        replayable=True,
    ),
    "run_tests": ToolRetentionPolicy(
        side_effect=False,
        replayable=True,
    ),
    "deploy": ToolRetentionPolicy(
        side_effect=True,
        replayable=False,
        require_receipt=True,
    ),
}
```

近期历史也不再机械保留“最近 3 次工具调用”。更合理的是给近期历史单独分配令牌预算，从最新交互向前累计；某个工具调用一旦进入近期区域，它对应的工具结果也必须一起保留。

```python
def select_recent_tool_call_ids(
    items: list[HistoryItem],
    recent_tail_tokens: int,
) -> set[str]:
    used = 0
    protected: set[str] = set()

    for item in reversed(items):
        if used >= recent_tail_tokens:
            break
        used += item.tokens
        if item.tool_call_id:
            protected.add(item.tool_call_id)

    return protected


def decide_tool_result_action(
    *,
    item: HistoryItem,
    policy: ToolRetentionPolicy,
    operation: OperationRecord | None,
    protected_ids: set[str],
) -> str:
    if item.tool_call_id in protected_ids:
        return "keep"
    if policy.always_keep:
        return "keep"

    # 没有运行时记录，无法证明真实执行状态。
    if operation is None:
        return "keep"

    # 未决操作不能清理，避免恢复后重复执行。
    if operation.status in {
        OperationStatus.PENDING,
        OperationStatus.RUNNING,
        OperationStatus.UNKNOWN,
    }:
        return "keep"

    # 有副作用的操作只在执行凭据已经持久化后缩短。
    if policy.side_effect:
        if not operation.operation_id or not operation.result_digest:
            return "keep"
        return "receipt"

    # 大结果已经外置时，用稳定引用替换原文。
    if operation.artifact_ref or item.artifact_ref:
        return "artifact_ref"

    # 已结束且可重放的只读调用，可以清掉旧结果正文。
    if policy.replayable:
        return "clear"

    return "keep"


async def reclaim_context(
    items: list[HistoryItem],
    *,
    current_tokens: int,
    target_tokens: int,
    recent_tail_tokens: int,
    tool_policies: dict[str, ToolRetentionPolicy],
    operations: dict[str, OperationRecord],
) -> tuple[list[HistoryItem], int]:
    reclaimed = 0
    protected_ids = select_recent_tool_call_ids(
        items,
        recent_tail_tokens,
    )

    for item in items:
        if current_tokens - reclaimed <= target_tokens:
            break
        if item.kind != "tool_result":
            continue
        if not item.tool_name or not item.tool_call_id:
            continue

        policy = tool_policies.get(item.tool_name)
        if policy is None:
            # 未声明策略的工具默认保守处理。
            continue

        operation = operations.get(item.tool_call_id)
        action = decide_tool_result_action(
            item=item,
            policy=policy,
            operation=operation,
            protected_ids=protected_ids,
        )
        if action == "keep":
            continue

        original_tokens = item.tokens
        if action == "artifact_ref":
            ref = operation.artifact_ref or item.artifact_ref
            item.content = f"[旧工具结果已外置：{ref}]"
        elif action == "receipt":
            item.content = (
                f"[操作已执行：tool={operation.tool_name}, "
                f"operation_id={operation.operation_id}, "
                f"status={operation.status.value}, "
                f"result_digest={operation.result_digest}]"
            )
        else:
            # 保留工具结果这个结构节点，只清掉大正文，避免破坏协议关系。
            item.content = "[旧工具结果已清理，需要时可重新获取]"

        item.tokens = max(8, len(item.content) // 4)
        reclaimed += max(0, original_tokens - item.tokens)

    return items, reclaimed
```

这段代码把判断依据固定到了两个地方：`ToolRetentionPolicy` 描述工具的长期语义，`OperationRecord` 描述这一次执行的真实状态。比如 `read_file` 和 `run_tests` 都是只读、可重放操作，旧结果在退出近期区域后可以清理或替换成任务产物引用；`deploy` 会改变外部环境，即使调用已经很早，只要状态仍是 `running` 或 `unknown` 就必须保留。只有运行时已经保存 `operation_id`、终态和 `result_digest`，长结果才可以缩成一条执行凭据。

清理完成后立即重新计数。已经回到低水位就直接继续执行；仍然超预算时才进入任务交接压缩。控制流如下：

```python
items, reclaimed = await reclaim_context(
    items,
    current_tokens=request_tokens,
    target_tokens=policy.low_watermark,
    recent_tail_tokens=policy.recent_tail_tokens,
    tool_policies=TOOL_POLICIES,
    operations=operations,
)

request = context_builder.rebuild_with_history(items)
request_tokens = token_counter.count_request(request)

if request_tokens <= policy.low_watermark:
    return request

# 仍然过长，才做语义压缩
return await checkpoint_compaction(...)
```

这个顺序的原则是**先清理，再摘要**。工具密集型编码智能体往往可以先通过工具结果清理和任务产物外置（Artifact Externalization）释放大量空间，只有确定性处理仍然不够时才需要额外调用模型。

裁剪（Trim）、摘要（Summary）和外置（Externalize）处理的是不同类型的信息，并不是三个互斥方案。体积大、可以重新获取的旧工具输出优先清理或外置；仍有推理价值但不需要逐字保留的历史再进入摘要。Claude Code 采用的也是先清理较旧工具输出、必要时再总结对话的顺序；Codex 则用压缩后的表示替换较老历史后继续执行。[1](#ref-1) [3](#ref-3)

**裁剪（Trim）适合已经完成使命的信息。** 例如早期的“好的”“继续”、已经被后续结论完全覆盖的探索分支、重复读取的相同片段。这类信息删除以后不会改变当前任务事实，也不会影响下一步推理。裁剪的依据不是“够不够旧”，而是“是否已经失去继续执行价值”。一条很早的用户硬约束可能比最近一条寒暄更重要，因此不能简单按时间截取最近 N 条消息。

**摘要（Summary）适合仍有语义价值、但不需要逐字保留的历史。** 任务摘要要描述已经确认的事实和执行状态，而不是模糊地写“前面讨论了很多重试相关问题”。对于编码智能体，更有用的表达是“`retry.py` 已改为指数退避；`test_retry_timeout` 仍失败，失败发生在兼容层；用户要求保持旧配置字段可用；下一步先检查 `compat.py`，不要重新设计数据库模型”。这样的摘要才具有可执行性。

**外置（Externalize）适合必须完整保存、但没有必要常驻窗口的内容。** 一次 20K 的测试日志可以保存成任务产物，工作上下文只留下失败用例、关键堆栈和 `artifact://test-run-42`；一份 80 页设计文档继续由文件服务持有，模型只看到当前相关片段和版本号。以后如果需要精确细节，再通过文件或任务产物工具重新读取。这样是在减少“模型现在必须携带多少信息”，而不是删除系统事实。

**重新加载（Reload）适合本来就有稳定来源的内容。** 项目规则、当前任务状态、工具定义、用户长期记忆和知识检索结果，不应该因为做过一次上下文压缩就永久冻结成摘要。每次恢复都以当前事实重新读取或重新检索，避免长任务持续携带旧版本状态。

长任务可能经历多次压缩。第一次把第 1～30 轮整理成摘要 A，执行到第 60 轮时，不应继续追加成 `摘要 A + 摘要 B + 摘要 C`。旧摘要应和本轮新增的旧历史一起重新归约，同时用结构化任务状态和原始存储校准关键事实。**自然语言摘要可以反复归约，事实锚点不能随摘要一起漂移。**

## 5. 生成任务交接：压缩旧历史，保留近期交互

清理后仍高于低水位时，剩余历史就不能再靠确定性删除处理，需要进入**检查点压缩（Checkpoint Compaction）**。历史先分成两部分：较老的内容进入任务交接，近期交互继续保留原文。

LangChain 的 `SummarizationMiddleware` 会总结旧消息并保留近期消息；Codex 的上下文压缩会生成面向后续模型的任务交接。近期区域按令牌预算确定，不按消息条数固定截取，因为单个工具结果可能比十条普通对话更大。[7](#ref-7) [2](#ref-2)

**第一步是历史切分（History Split）。** 从最新消息向前累计完整交互单元，累计到 `recent_tail_tokens` 后停止。工具调用和对应工具结果必须落在同一侧，不能被切开：

```python
def split_history(
    items: list[HistoryItem],
    *,
    recent_tail_tokens: int,
) -> tuple[list[HistoryItem], list[HistoryItem]]:
    used = 0
    cut = len(items)

    for i in range(len(items) - 1, -1, -1):
        item = items[i]
        if used + item.tokens > recent_tail_tokens:
            break
        used += item.tokens
        cut = i

    old_history = items[:cut]
    recent_tail = items[cut:]
    return old_history, recent_tail
```

生产实现应先把消息规整成**交互组（Interaction Group）**。例如一次 `assistant(tool_call)` 和对应的 `tool(tool_result)` 组成同一个交互组，再按组切分，避免工具调用和结果落到压缩边界的两侧。

**第二步是滚动检查点（Rolling Checkpoint）。** 如果这个任务以前已经压缩过，不要简单形成 `摘要 A + 摘要 B + 摘要 C` 的无限追加。更合理的是把旧检查点与这次新增的旧历史一起重新归约：

```plain text
C_n = Compact(C_(n-1), H_old_n, RuntimeFacts_n)
```

这里 `C_n` 是新的检查点，`H_old_n` 是本轮移出近期区域的旧历史，`RuntimeFacts_n` 用来校准不能只依赖自然语言摘要的事实。这个过程可以看作一个有状态归约器（Reducer）。LangGraph 的滚动摘要（Running Summary）采用类似思路：已有摘要时，结合旧摘要和新增消息生成新的摘要，而不是每次从头处理全部历史。[7](#ref-7)

**第三步是让检查点有明确结构（Schema）。** Codex 官方 prompt 要求至少保留 progress、key decisions、constraints / preferences、remaining work 和 critical data。对于可执行智能体，还需要补充失败记录、产物引用和未决操作，使恢复后不仅“知道聊过什么”，还知道“任务现在在哪”：

```python
from dataclasses import dataclass, field

@dataclass
class TaskState:
    objective: str
    completed_steps: list[str] = field(default_factory=list)
    pending_steps: list[str] = field(default_factory=list)
    constraints: list[str] = field(default_factory=list)
    pending_operations: list[dict] = field(default_factory=list)

@dataclass
class SemanticHandoff:
    decisions: list[dict] = field(default_factory=list)
    known_failures: list[dict] = field(default_factory=list)
    discoveries: list[dict] = field(default_factory=list)
    open_questions: list[str] = field(default_factory=list)
    next_action: str = ""
    narrative: str = ""

@dataclass
class CompactionCheckpoint:
    objective: str
    completed_steps: list[str] = field(default_factory=list)
    pending_steps: list[str] = field(default_factory=list)
    constraints: list[str] = field(default_factory=list)
    decisions: list[dict] = field(default_factory=list)
    known_failures: list[dict] = field(default_factory=list)
    discoveries: list[dict] = field(default_factory=list)
    open_questions: list[str] = field(default_factory=list)
    artifact_refs: list[str] = field(default_factory=list)
    pending_operations: list[str] = field(default_factory=list)
    next_action: str = ""
    narrative: str = ""
```

检查点字段按来源分开。`objective / completed_steps / pending_steps / constraints / pending_operations` 来自任务状态、计划和运行时日志（Runtime Log）等结构化事实；`artifact_refs` 来自任务产物存储；`decisions / known_failures / discoveries / narrative` 才由模型从旧历史中提炼。模型生成的摘要不能反过来覆盖任务事实。

压缩模型的输入也分成两部分：只读的权威事实，以及允许归纳的旧历史。Codex 的默认压缩提示要求保留当前进度、关键决策、约束、剩余工作和继续任务需要的数据；Anthropic 同样把任务连续性作为压缩目标，并允许用自定义 `instructions` 完全替换默认提示。[2](#ref-2) [9](#ref-9)

在这两个目标上再增加运行时约束：**目标、硬约束、步骤状态和未决操作由系统提供，模型只能读取；决策原因、失败经验、关键发现和下一步由模型从旧历史中提炼。** 压缩提示可以写成：

```python
COMPACTION_PROMPT = """
你正在为一个持续执行的智能体任务生成“任务交接”。

压缩完成后，<需要压缩的旧历史>会被移出模型上下文。
下一轮模型需要依靠你的输出继续工作，但系统仍会从任务状态、
工作区和任务产物中重新加载真实事实。

<权威事实>
__AUTHORITATIVE_FACTS__
</权威事实>

<上一次任务交接>
__PREVIOUS_HANDOFF__
</上一次任务交接>

<需要压缩的旧历史>
__OLD_HISTORY__
</需要压缩的旧历史>

只输出 JSON，不要输出解释文字：
{
  "decisions": [
    {
      "decision": "已经形成的关键决定",
      "reason": "为什么这样决定",
      "evidence_refs": ["消息、文件或任务产物引用"]
    }
  ],
  "known_failures": [
    {
      "attempt": "已经尝试过的方法",
      "result": "失败或无效的结果",
      "evidence_refs": ["证据引用"]
    }
  ],
  "discoveries": [
    {
      "fact": "后续执行仍需要知道的发现",
      "evidence_refs": ["证据引用"]
    }
  ],
  "open_questions": ["仍未解决、不能自行假设的问题"],
  "next_action": "恢复后可以立即执行的一个具体步骤",
  "narrative": "只保留后续推理仍需要的背景"
}

规则：
1. <权威事实>只读，不得改变目标、约束、步骤状态或未决操作状态。
2. 不得因为历史里出现过某个动作，就推断它已经成功；操作状态以<权威事实>为准。
3. 已经失败的方法要保留失败原因，避免恢复后重复探索。
4. 关键决定同时保留结论和原因，不只保留最终结论。
5. 不确定的信息写入 open_questions，不要补全或猜测。
6. next_action 只写一个恢复后可以立即执行的动作。
7. 删除寒暄、重复确认、已被后续结果覆盖的旧描述和大段原始日志。
"""
```

例如当前任务是“修改重试机制”，结构化任务状态已经确认“不能修改数据库结构”“必须保持旧配置兼容”“parser 和 validation 已完成”，而旧测试日志显示 `test_retry_timeout` 仍在兼容层失败，那么模型输出应该接近：

```json
{
  "decisions": [
    {
      "decision": "保留旧配置字段兼容",
      "reason": "这是用户明确约束",
      "evidence_refs": ["msg:user:constraint-01"]
    }
  ],
  "known_failures": [
    {
      "attempt": "只修改 retry.py",
      "result": "兼容性测试仍失败，问题位于 compat.py",
      "evidence_refs": ["artifact://test-run-42"]
    }
  ],
  "discoveries": [
    {
      "fact": "parser 和 validation 已修改完成",
      "evidence_refs": ["git://workspace#current"]
    }
  ],
  "open_questions": [],
  "next_action": "读取 compat.py，定位 test_retry_timeout 的失败分支",
  "narrative": "重试机制主体已完成，剩余问题集中在兼容层。"
}
```

压缩器随后把这些语义字段和运行时事实合并成最终检查点。

```python
async def build_checkpoint(
    *,
    previous: CompactionCheckpoint | None,
    old_history: list[HistoryItem],
    task_state: TaskState,
    artifacts: list[str],
    summarizer: Summarizer,
) -> CompactionCheckpoint:
    authoritative_facts = {
        "objective": task_state.objective,
        "constraints": task_state.constraints,
        "completed_steps": task_state.completed_steps,
        "pending_steps": task_state.pending_steps,
        "pending_operations": task_state.pending_operations,
        "artifact_refs": artifacts,
    }

    prompt = (
        COMPACTION_PROMPT
        .replace(
            "__AUTHORITATIVE_FACTS__",
            json.dumps(authoritative_facts, ensure_ascii=False, indent=2),
        )
        .replace(
            "__PREVIOUS_HANDOFF__",
            json.dumps(previous, ensure_ascii=False, default=str)
            if previous else "无",
        )
        .replace(
            "__OLD_HISTORY__",
            render_history(old_history),
        )
    )

    # 生产环境应使用 JSON Schema / Structured Output 约束返回结构。
    semantic = await summarizer.generate_json(
        prompt=prompt,
        schema=SemanticHandoff,
    )

    checkpoint = CompactionCheckpoint(
        # 这些字段直接来自运行时事实，模型无权改写。
        objective=task_state.objective,
        completed_steps=list(task_state.completed_steps),
        pending_steps=list(task_state.pending_steps),
        constraints=list(task_state.constraints),
        artifact_refs=list(artifacts),
        pending_operations=list(task_state.pending_operations),
        # 这些字段来自模型对旧历史的语义归纳。
        decisions=semantic.decisions,
        known_failures=semantic.known_failures,
        discoveries=semantic.discoveries,
        open_questions=semantic.open_questions,
        next_action=semantic.next_action,
        narrative=semantic.narrative,
    )

    validate_checkpoint(checkpoint, task_state)
    return checkpoint


def validate_checkpoint(
    checkpoint: CompactionCheckpoint,
    task_state: TaskState,
) -> None:
    if checkpoint.objective != task_state.objective:
        raise ValueError("objective changed during compaction")
    if checkpoint.constraints != task_state.constraints:
        raise ValueError("constraints changed during compaction")
    if checkpoint.completed_steps != task_state.completed_steps:
        raise ValueError("completed steps changed during compaction")
    if checkpoint.pending_steps != task_state.pending_steps:
        raise ValueError("pending steps changed during compaction")
    if not checkpoint.next_action.strip():
        raise ValueError("next_action is empty")
```

生成检查点后，新的历史不是只有这一条摘要，而是：

```plain text
[压缩检查点] + [近期历史]
```

近期历史保留当前局部推理和最新工具交互，检查点承接较早历史中的任务语义，结构化系统继续保存真实状态。三者分开以后，摘要不需要承担任务数据库的职责。

上下文压缩本身是有损的。除了遗漏约束、代码细节和历史事实，执行型智能体还要防止**重复执行有副作用的操作**。例如旧上下文里已经创建数据库记录、发送消息、提交代码或发起部署，但任务交接只写成“正在处理发布步骤”，恢复后的模型就可能再次执行同一个动作。

因此，长任务同时保存模型视角的进展和运行时实际发生的操作。任务步骤使用 `pending / running / succeeded / failed / blocked` 等明确状态；有副作用的工具调用保存稳定的 `operation_id`、幂等键、输入摘要和执行结果。模型恢复后即使再次提出同一动作，运行时也能判断它已经完成、应该返回既有结果，还是允许重新执行。

检查点同时定义恢复边界。压缩前如果某个工具调用仍是 `running`，系统先确认它最终是成功、失败还是状态未知；状态不确定时进入专门的状态核对流程，而不是把半条执行链交给下一轮模型自行判断。

常见故障还包括：**摘要漂移（Summary Drift）**，多次归约后约束逐渐弱化；**交互结构破坏（Broken Interaction）**，工具调用和工具结果被拆开；**引用过期（Stale Reference）**，摘要仍指向旧文件或旧任务产物；**跨智能体污染（Cross-Agent Pollution）**，不同子任务共享了不该共享的交接信息；以及**反复触发压缩（Compaction Thrashing）**，压缩后仍有单个巨大结果占满上下文，下一轮立即再次触发。Claude Code 对反复自动压缩也设置了停止条件，避免无限循环。[3](#ref-3)

压缩后要检查一组**连续执行不变量（Continuation Invariants）**，而不是只看令牌是否减少。至少检查：任务目标没有变化；硬约束仍然完整；已完成和待完成步骤没有冲突；工作区和任务产物引用仍指向正确版本；未决工具操作有明确状态；恢复后的第一步与压缩前的任务进度一致。测试环境还可以同时记录压缩前计划的下一步和恢复后模型实际选择的第一步，用来评估压缩是否改变了执行方向。

**Dobby 挨打记录：** 早期实现只关心“消息有没有变短”，任务计划、工具结果、任务产物和运行时状态仍然混在消息里。压缩后经常出现重复探索、重复调用和状态倒退。后来把压缩放到模型调用前的上下文处理链路里，同时让任务状态和产物由各自的数据层保存，恢复过程才有稳定的事实依据。

## 6. 恢复任务上下文：从当前真实状态继续执行

任务交接生成后，不能直接把它作为唯一输入执行 `llm(summary)`。恢复阶段要重新调用第二章的上下文构建器，把当前规则、任务状态、工作区、任务产物、相关记忆和仍需保留的近期历史重新组装起来。这个过程称为**上下文恢复（Rehydration）**。任务交接只承接无法简单重建的历史语义，当前事实仍从各自的数据源读取。

下一轮模型输入可以表示为：

```plain text
下一轮模型输入 =
    当前指令
  + 当前工具定义
  + 任务交接
  + 近期历史
  + 当前任务状态
  + 当前工作区和任务产物引用
  + 相关记忆与知识
  + 当前用户输入
```

Codex 当前的 `compact.rs` 会在压缩后重新注入初始上下文；具体注入位置取决于压缩发生在普通轮次之前还是执行过程中。[5](#ref-5) 这说明压缩后的历史只是下一轮请求的一部分，系统规则、工具定义和其他当前状态仍要重新进入请求。

因此压缩管理器不负责重新拼装完整提示词。它负责判断是否需要压缩、清理旧结果、生成任务交接并校验恢复条件；最终模型请求仍由第二章的上下文构建器统一生成。一个完整的控制器可以这样组织：

```python
class CompactionManager:
    def __init__(
        self,
        *,
        policy: CompactionPolicy,
        token_counter,
        context_builder,
        task_store,
        artifact_store,
        operation_store,
        tool_policies: dict[str, ToolRetentionPolicy],
        summarizer,
    ):
        self.policy = policy
        self.token_counter = token_counter
        self.context_builder = context_builder
        self.task_store = task_store
        self.artifact_store = artifact_store
        self.operation_store = operation_store
        self.tool_policies = tool_policies
        self.summarizer = summarizer

    async def prepare(self, run_id: str, user_input: str):
        request = await self.context_builder.build(run_id, user_input)
        tokens = self.token_counter.count_request(request)

        if not self.policy.should_compact(tokens):
            return request

        items = request.history

        # 先清理可以由程序确定处理的旧工具结果。
        operations = await self.operation_store.list_by_run(run_id)
        items, _ = await reclaim_context(
            items,
            current_tokens=tokens,
            target_tokens=self.policy.low_watermark,
            recent_tail_tokens=self.policy.recent_tail_tokens,
            tool_policies=self.tool_policies,
            operations={op.tool_call_id: op for op in operations},
        )

        request = await self.context_builder.rebuild(
            run_id=run_id,
            user_input=user_input,
            history=items,
        )
        tokens = self.token_counter.count_request(request)
        if tokens <= self.policy.low_watermark:
            return request

        # 清理后仍然过长，再把较老历史压缩成任务交接。
        old_history, recent_tail = split_history(
            items,
            recent_tail_tokens=self.policy.recent_tail_tokens,
        )

        task_state = await self.task_store.get(run_id)
        artifacts = await self.artifact_store.list_refs(run_id)
        previous = await self.task_store.get_compaction_checkpoint(run_id)

        checkpoint = await build_checkpoint(
            previous=previous,
            old_history=old_history,
            task_state=task_state,
            artifacts=artifacts,
            summarizer=self.summarizer,
        )
        await self.task_store.save_compaction_checkpoint(run_id, checkpoint)

        compacted_history = [
            HistoryItem(
                id=f"checkpoint:{run_id}",
                kind="summary",
                content=render_checkpoint(checkpoint),
                tokens=0,
            ),
            *recent_tail,
        ]

        # Phase 3: rehydrate from current facts
        request = await self.context_builder.rebuild(
            run_id=run_id,
            user_input=user_input,
            history=compacted_history,
        )

        self.validate_resume(task_state, checkpoint, request)

        final_tokens = self.token_counter.count_request(request)
        if final_tokens > self.policy.high_watermark:
            raise ContextCompactionError(
                f"request still too large after compaction: {final_tokens}"
            )

        return request
```

压缩流程把确定性清理和语义压缩分开处理，并且在压缩后重新经过上下文构建器。这样记忆、知识检索、工具路由、任务文件和状态仍然复用第二章的同一套构建逻辑，不会出现另一条独立的上下文拼装链路。

**压缩后验证。** 至少检查任务目标和硬约束没有变化，已完成和待完成步骤没有冲突，近期历史中的工具调用 / 工具结果结构仍然合法，任务产物引用能够解析到正确版本，所有 `running / unknown` 的副作用操作都有明确恢复路径。随后重新计算完整请求大小。如果请求仍高于高水位，不要无限重复压缩；限制重试次数，并进入更激进的清理策略或返回可诊断错误。

接入智能体循环后，压缩发生在模型调用之前：

```python
while not state.done:
    request = await compaction_manager.prepare(
        run_id=state.run_id,
        user_input=state.current_input,
    )

    response = await llm.chat(request)
    state = await runtime.apply_response(state, response)
```

压缩管理器位于上下文构建器和模型调用之间。运行时先构建本轮完整请求并计算预算；请求过大时由压缩管理器处理历史，再交回上下文构建器重新生成模型请求。服务商提供原生压缩能力时，可以把它作为压缩器的一种实现；没有原生能力时，则调用自己的摘要模型。Codex 当前也把压缩作为独立的会话任务处理，而不是普通文本函数。[5](#ref-5)

生产环境还要记录每次压缩的触发条件、处理范围和恢复结果。建议至少保存 `compaction_id`、触发原因、压缩前后的输入令牌数、覆盖的消息范围、清理了多少条工具结果、对应的任务状态版本与任务产物版本、压缩耗时、是否发生再次压缩，以及恢复后的第一次模型调用是否成功。长期评估时，比“平均压缩率”更有价值的是压缩后是否增加了重复探索、约束违反、重复工具调用和任务失败。

## 7. 完整示例：一次压缩如何从旧历史走到下一轮请求

继续使用前面的重试机制任务。当前结构化状态已经确认两条硬约束：不能修改数据库结构，必须保持旧配置字段兼容；`parser` 和 `validation` 已经修改完成，接下来要修复兼容层。历史里还存在三次典型工具调用：读取 `retry.py`、执行兼容性测试、部署到测试环境。其中前两次已经结束并保存了任务产物，部署操作仍处于 `running`。

这三类结果的处理方式不同：读取源码和测试日志退出近期区域后，可以缩成任务产物引用；仍在运行的部署操作不能因为“比较旧”就被压掉。下面的代码把前面各节的组件连起来：

```python
run_id = "run-42"

operations = {
    "call-read-1": OperationRecord(
        tool_call_id="call-read-1",
        tool_name="read_file",
        status=OperationStatus.SUCCEEDED,
        artifact_ref="artifact://read-retry-py",
    ),
    "call-test-1": OperationRecord(
        tool_call_id="call-test-1",
        tool_name="run_tests",
        status=OperationStatus.SUCCEEDED,
        artifact_ref="artifact://test-run-42",
    ),
    "call-deploy-1": OperationRecord(
        tool_call_id="call-deploy-1",
        tool_name="deploy",
        status=OperationStatus.RUNNING,
        operation_id="deploy-8842",
        idempotency_key="deploy:staging:8842",
    ),
}

task_state = TaskState(
    objective="修复仓库中的重试机制",
    constraints=[
        "不能修改数据库结构",
        "必须保持旧配置字段兼容",
    ],
    completed_steps=[
        "修改 parser",
        "修改 validation",
    ],
    pending_steps=[
        "修复兼容层",
        "重新执行 test_retry_timeout",
    ],
    pending_operations=[
        {
            "tool_call_id": "call-deploy-1",
            "status": "running",
            "operation_id": "deploy-8842",
        }
    ],
)

request = await context_builder.build(
    run_id=run_id,
    user_input="继续修复兼容层",
)
request_tokens = token_counter.count_request(request)

if policy.should_compact(request_tokens):
    history, _ = await reclaim_context(
        request.history,
        current_tokens=request_tokens,
        target_tokens=policy.low_watermark,
        recent_tail_tokens=policy.recent_tail_tokens,
        tool_policies=TOOL_POLICIES,
        operations=operations,
    )

    # 确定性清理后仍然过长，再生成任务交接。
    rebuilt = await context_builder.rebuild(
        run_id=run_id,
        user_input="继续修复兼容层",
        history=history,
    )

    if token_counter.count_request(rebuilt) > policy.low_watermark:
        old_history, recent_history = split_history(
            history,
            recent_tail_tokens=policy.recent_tail_tokens,
        )

        checkpoint = await build_checkpoint(
            previous=await checkpoint_store.latest(run_id),
            old_history=old_history,
            task_state=task_state,
            artifacts=[
                "artifact://read-retry-py",
                "artifact://test-run-42",
            ],
            summarizer=summarizer,
        )
        await checkpoint_store.save(run_id, checkpoint)

        # 下一轮请求重新从当前事实构建，而不是只发送摘要。
        request = await context_builder.rebuild(
            run_id=run_id,
            user_input="继续修复兼容层",
            history=[checkpoint, *recent_history],
        )
    else:
        request = rebuilt

# 恢复后必须满足这些条件。
assert "不能修改数据库结构" in task_state.constraints
assert "修改 parser" in task_state.completed_steps
assert operations["call-deploy-1"].status == OperationStatus.RUNNING
assert token_counter.count_request(request) <= policy.high_watermark
```

这个例子里，`call-read-1` 和 `call-test-1` 已经结束，而且原始结果有稳定的任务产物引用，因此可以退出常驻上下文；`call-deploy-1` 仍是 `running`，即使它很早也不会被清理。压缩模型只负责把旧历史中的关键决定、失败经验和下一步整理成任务交接，硬约束和执行状态仍以 `TaskState` 与 `OperationRecord` 为准。

最后四个断言分别检查硬约束、已完成步骤、未决副作用操作和压缩后的请求大小。任何一项失败，都说明这次压缩不能直接进入下一轮模型调用。

整条链路可以收敛为：**预算检查 → 清理低价值内容 → 生成任务交接 → 恢复任务上下文 → 校验后继续执行。** 运行时决定什么时候进入压缩；工具策略和操作记录决定哪些旧结果可以安全清理；摘要模型只负责归纳历史中的决策、失败经验和关键发现；任务状态、工作区和任务产物保存真实事实；上下文构建器负责生成下一轮模型请求。

### 参考资料

1. <a id="ref-1"></a>[OpenAI - Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/)
2. <a id="ref-2"></a>[OpenAI Codex - Context checkpoint compaction prompt](https://github.com/openai/codex/blob/main/codex-rs/prompts/templates/compact/prompt.md)
3. <a id="ref-3"></a>[Anthropic - How Claude Code works / Context window](https://code.claude.com/docs/en/how-claude-code-works)
4. <a id="ref-4"></a>[Anthropic - Claude Code Error reference](https://code.claude.com/docs/en/errors)
5. <a id="ref-5"></a>[OpenAI Codex - compact.rs](https://github.com/openai/codex/blob/main/codex-rs/core/src/compact.rs)
6. <a id="ref-6"></a>[Anthropic - Context editing](https://platform.claude.com/docs/en/build-with-claude/context-editing)
7. <a id="ref-7"></a>[LangChain - Short-term memory / Trim and Summarize messages](https://docs.langchain.com/oss/python/langchain/short-term-memory)
8. <a id="ref-8"></a>[LLMLingua - Compressing Prompts for Accelerated Inference of Large Language Models](https://arxiv.org/abs/2310.05736)
9. <a id="ref-9"></a>[Anthropic - Server-side compaction](https://platform.claude.com/docs/en/build-with-claude/compaction)
