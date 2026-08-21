# 第二章模型：选型与工程接入

最简单的LLM应用只要能发出请求并拿到文本，模型接入就算完成；进入Agent以后，这个标准远远不够。模型不仅要生成内容，还要在多轮执行中稳定完成判断、结构化输出和工具调用，延迟、上下文长度与错误也会沿着执行循环继续放大。因此模型这一章需要解决两个工程问题：**怎样为真实任务选择合适的模型，以及怎样把一次模型调用变成Agent可以稳定消费的接口。**

模型厂商之间的协议兼容、请求参数归一、提示词缓存、模型路由与容灾属于大模型网关和 AI 基础设施的职责。这里我只讨论 Agent 开发直接面对的两个问题：模型选型，以及请求与响应处理。

## 2.1 模型选型：选择适合任务的LLM

### 2.1.1 模型榜单只能用于初筛

Agent对模型的要求与普通对话不同。一次任务往往包含多轮 `LLM → Tool → LLM` 循环，模型的一次误判可能继续放大为错误工具调用、无效探索和额外Token消耗。因此，模型选型不应只比较通用基准测试分数，而应同时评估**任务质量、Agent能力支持和线上服务性能**。

真正的选型基准应来自目标场景的数据集。例如代码Agent应评估代码理解、仓库检索后的决策、工具调用和任务完成率；轻量意图判断更关注分类准确率、结构化输出稳定性与延迟；长上下文任务则需要在接近真实输入长度的条件下测试，而不是只读取模型声明的最大上下文窗口。

一个适用于Agent的选型框架可以分为三层：

| 维度 | 核心问题 | 典型指标或能力 |
| --- | --- | --- |
| 任务质量 | 模型能否正确完成目标任务 | 任务成功率、结果质量、Tool选择与参数生成、重复运行稳定性 |
| Agent能力 | 模型是否具备系统需要的交互能力 | 工具调用、结构化输出、推理/思考、上下文窗口、多模态等 |
| 服务性能 | 模型能否在目标负载下稳定提供服务 | TTFT、TTFO、ITL、请求延迟、吞吐量、成功率/错误率、Token成本 |

### 2.1.2 任务质量应使用真实任务评测

模型能力最终需要通过业务任务验证。对于Agent，单独评估最终答案通常不够，因为模型还承担路由、计划、工具选择和状态推进等中间决策。

因此，模型评测至少要区分：

- **结果质量**：任务最终是否完成，答案或产物是否满足要求；
- **决策质量**：是否选择了正确的下一步动作；
- **工具质量**：Tool是否选对，参数是否有效；
- **稳定性**：同一用例重复运行时，成功率是否稳定；
- **成本效率**：完成一个成功任务需要多少轮模型调用和 Token。

对于Agent，**单次 Token 单价并不等于任务成本**。一个单价更低但需要更多轮重试和工具探索的模型，最终每个成功任务的成本可能更高。模型选型应尽量比较**每个成功任务的实际成本**，而不是只比较单个 Token 的价格。

### 2.1.3 Agent能力必须在接入前确认

Agent依赖的不只是文本生成能力。实际工程中通常需要重点确认以下能力：

- **工具调用**：模型是否能够根据上下文选择 Tool，并生成可解析的参数；
- **结构化输出**：是否支持 JSON 模式 / `json_object`、JSON Schema / `json_schema` 或其他结构化输出约束；
- **推理/思考**：是否存在独立的推理通道，以及推理内容如何参与多轮调用；
- **上下文窗口**：能够接收多长输入，以及在长上下文中的实际信息利用能力；
- **流式输出**：是否支持增量返回 `content`、推理内容和工具调用；
- **输出长度限制**：能否满足长计划、长代码和长文档场景。

需要特别注意：**接口兼容不等于能力兼容。** 即使多个模型都提供 OpenAI 兼容 API，也可能在 `response_format`、思考模式、工具调用和流式输出行为上存在差异。这些差异在单模型接入时需要被识别，在多厂商场景下则应由大模型网关统一处理。

### 2.1.4 延迟不能只看一个"响应时间"

生成式模型的响应过程分为输入处理和持续生成两个阶段。NVIDIA AIPerf 将常用性能指标进一步拆分为 TTFT、TTFO、ITL、请求延迟、输出 Token 吞吐量、请求吞吐量等。[1](#ref-1)

| 指标 | 含义 | 在Agent中的意义 |
| --- | --- | --- |
| TTFT<br>首 Token 延迟 | 从请求发出到收到第一个 Token 或数据块 | 反映队列、网络、提示词预填充与首次生成的综合等待时间 |
| TTFO<br>首个可见输出 Token 延迟 | 从请求发出到第一个非推理输出 Token | 在推理模型中更接近用户真正看到回复的时间 |
| ITL<br>相邻 Token 延迟 | 稳定生成阶段相邻 Token 的平均间隔 | 影响流式输出是否连续、生成速度是否可接受 |
| 请求延迟 | 请求开始到最终响应完成 | 影响一次模型调用步骤的总耗时 |
| 请求吞吐量 | 单位时间完成的请求数 | 影响并发 Agent的服务容量 |
| 成功率/错误率 | 目标负载下请求成功与失败比例 | 用于判断模型服务在真实并发下是否稳定 |

对于带有推理输出的模型，TTFT 和 TTFO 必须区分。TTFT 时可能已经收到 `reasoning_content`，但用户真正可见的 `content` 尚未开始输出。AIPerf 已将 TTFO 单独定义为首个非推理输出的时间。[1](#ref-1)

**工程实测案例**：在一次约 100k Token 输入的 `deepseek-v4-flash` 调用压测中，同一类请求在一个环境中的 LLM 首 Token 延迟约为 49s，而另一环境连续 10 次请求的平均值约为 20s。这个结果不能直接用于评价模型优劣，但说明模型名称相同并不意味着实际延迟相同：部署规格、排队、网络、网关和推理服务都会进入最终观测值。长上下文场景必须在真实调用链路上压测。

同时需要区分 **LLM TTFT** 与 **Agent首响应延迟**。Agent 在真正调用模型之前还可能执行上下文构建、记忆检索、RAG、Tool / Skill 加载等操作，因此：

```mermaid
flowchart TD
    P["调用模型前的处理"] --> A["Agent首响应延迟"]
    L["LLM 等待 / 生成"] --> A
    R["Agent侧处理"] --> A
    T["LLM TTFT"] -. "模型侧指标，不等同于 Agent首响应" .-> A
```

模型选型阶段应尽可能单独测量LLM指标，Agent系统评估阶段再测量完整的端到端指标，否则很容易把上下文构建、网关或Agent执行流程的延迟错误归因给模型。

### 2.1.5 不同任务对指标的权重不同

不存在对所有Agent都最优的模型。不同任务需要调整指标权重：

- **轻量识别与路由**：准确率、结构化输出稳定性和 TTFT 通常比复杂推理能力更重要；
- **规划、编码等复杂任务**：任务成功率、推理能力、工具调用和长上下文能力更重要；
- **长上下文任务**：需要重点观察输入长度增加后的 TTFT、任务质量与成本变化；
- **高并发Agent服务**：除单请求延迟外，还需要关注吞吐、尾延迟和错误率。

因此，模型选型更接近一个多目标约束问题：先确定任务的最低能力要求，再在质量、延迟、吞吐和成本之间选择合适的平衡点。

### 2.1.6 一个可复用的模型选型测试框架

模型选型需要把"主观体验"转成可重复执行的测试。一个实用的做法，是围绕Agent最常用的能力组合建立固定测试矩阵，并让不同模型在**相同 Prompt、相同 Tool Schema、相同重复次数**下执行。

下面的测试矩阵覆盖基础响应、工具调用、思考模式、JSON 输出及其组合：

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class TestCase:
    test_id: str
    name: str
    tools: bool
    thinking: bool
    json_output: bool


TEST_CASES = [
    TestCase("T01", "基准请求", tools=False, thinking=False, json_output=False),
    TestCase("T02", "工具调用", tools=True, thinking=False, json_output=False),
    TestCase("T03", "思考过程", tools=False, thinking=True, json_output=False),
    TestCase("T04", "JSON格式输出", tools=False, thinking=False, json_output=True),
    TestCase("T05", "工具+思考", tools=True, thinking=True, json_output=False),
    TestCase("T06", "工具+JSON", tools=True, thinking=False, json_output=True),
    TestCase("T07", "思考+JSON", tools=False, thinking=True, json_output=True),
    TestCase("T08", "全功能组合", tools=True, thinking=True, json_output=True),
]
```

这种矩阵的价值在于：**能力支持不能只靠文档声明，需要实际调用验证。** 某个模型可能支持 工具调用，也支持 Thinking，但不一定支持二者与 JSON 模式 的任意组合。测试运行器应把"不支持的能力组合"记录为结果，而不是把它当成脚本异常吞掉。

#### 统一记录结果字段

不同模型必须落到同一组观测字段，否则后续无法直接比较。一次测试至少可以保留：

```python
RESULT_FIELDS = [
    "test_id",
    "tools_enabled",
    "thinking_enabled",
    "json_output_enabled",
    "request_body",
    "response_raw",
    "response_content",
    "response_thinking",
    "tool_calls",
    "status_code",
    "success",
    "error_message",
    "latency_ms",
    "model_version",
    "token_input",
    "token_output",
    "token_total",
    "finish_reason",
]
```

这里同时保留 `request_body` 和 `response_raw` 很重要。最终评分只能告诉"好不好"，原始请求与响应才能用于解释**为什么这个模型失败**。对于模型选型测试，结果数据应具备可回溯性，而不是只留下一个平均分。

#### 重复测试，而不是单次调用下结论

模型输出具有随机性，同一个测试场景需要重复执行：

```python
results = []

for test_case in test_cases:
    for repeat_index in range(repeat_count):
        api_result = client.call(test_case)
        results.append(build_record(test_case, api_result))
```

重复执行的目的不是简单计算平均值，而是观察成功率、输出一致性以及延迟分布。对于样本量很小的测试，只能作为现象观察，不应据此声称某个模型"性能稳定"。

#### 确定性检查优先于 LLM Judge

能够由程序直接判断的结果，不需要再交给另一个 LLM 猜。例如 JSON 是否可解析、Tool名称是否正确、必填参数是否齐全、关闭 Thinking 后是否仍返回思考内容，都可以直接校验：

```python
def deterministic_checks(record: dict) -> dict:
    checks = {}

    if record["json_output_enabled"]:
        try:
            json.loads(record["response_content"])
            checks["json_valid"] = True
        except json.JSONDecodeError:
            checks["json_valid"] = False

    if record["tools_enabled"]:
        tool_calls = json.loads(record["tool_calls"] or "[]")
        checks["tool_name_valid"] = all(
            call.get("function", {}).get("name") == EXPECTED_TOOL_NAME
            for call in tool_calls
        )
        checks["tool_arguments_valid"] = all(
            REQUIRED_ARGUMENTS.issubset(
                json.loads(call["function"]["arguments"])
                if isinstance(call["function"]["arguments"], str)
                else call["function"]["arguments"]
            )
            for call in tool_calls
        )

    checks["thinking_content_present"] = bool(
        record["response_thinking"].strip()
    )
    return checks
```

这类检查比 LLM-as-a-Judge 更稳定，也更容易定位问题。LLM Judge 更适合评估程序无法直接判断的语义质量，例如任务是否真正完成、Tool选择是否合理、Thinking 与最终结论是否一致等。

因此，一个更可靠的评估顺序是：

```mermaid
flowchart TD
    A["Raw Result"] --> B["Deterministic Checks"]
    B --> B1["JSON Valid"]
    B --> B2["Tool Name / Arguments"]
    B --> B3["Thinking Presence"]
    B --> B4["Request Success"]
    B --> C["LLM-as-a-Judge"]
    C --> D["Scenario Score / Summary"]
```

#### 使用成对场景比较 Thinking 带来的性能变化

只比较不同测试 Case 的绝对延迟容易受到 Tool、JSON Output 等变量影响。可以为 Thinking 开关建立成对场景，在其他配置相同的情况下比较延迟：

```python
import statistics


def latency_summary(values: list[int]) -> dict:
    if not values:
        return {"values_ms": [], "p50_ms": None}
    return {
        "values_ms": values,
        "p50_ms": statistics.median(values),
    }


def compare_thinking(disabled_ms: list[int], enabled_ms: list[int]) -> dict:
    disabled = latency_summary(disabled_ms)
    enabled = latency_summary(enabled_ms)
    return {
        "thinking_disabled": disabled,
        "thinking_enabled": enabled,
        "expectation_met": (
            disabled["p50_ms"] < enabled["p50_ms"]
            if disabled["p50_ms"] is not None and enabled["p50_ms"] is not None
            else None
        ),
    }
```

这里使用 P50 而不是只看单次结果，可以减少偶发网络抖动或排队造成的误判。测试脚本同时保留原始延迟数组，便于在出现异常时重新检查样本，而不是只保存聚合值。

**模型选型测试的核心不是跑更多基准测试，而是控制变量。** 同一个场景应固定 Prompt、Tool Schema、开关组合和重复次数；能够由程序校验的指标先做确定性检查，语义质量再交给评估器；性能数据既保留原始值，也保留 P50 等汇总结果。这样得到的测试结果才适合用于模型之间的工程比较。

---

## 2.2 模型接入：处理请求与响应

模型接入的核心不是完成一次 HTTP 请求，而是建立稳定的**请求契约**与**响应契约**。Agent执行引擎应能够清楚地表达"本轮需要模型完成什么"，并能够区分模型返回的文本、推理内容、工具调用、结束原因和 Token 使用信息。

```mermaid
flowchart LR
    C["上下文"] --> R["模型请求"]
    R --> M["LLM"]
    M --> P["Response Parser"]
    P --> T["Thinking / Reasoning"]
    P --> O["Content"]
    P --> TC["Tool Calls"]
    P --> F["Finish Reason"]
    P --> U["Usage"]
    T --> RT["Agent执行引擎"]
    O --> RT
    TC --> RT
    F --> RT
    U --> OBS["可观测性 / 成本"]
```

### 2.2.1 请求：让模型明确知道本轮任务和可用能力

一次Agent模型请求通常由以下信息组成：

| 请求内容 | 作用 |
| --- | --- |
| 模型 | 指定本轮使用的模型 |
| 消息 | 承载 System Prompt、用户输入和本轮上下文 |
| Tool | 声明本轮允许模型选择的外部能力及其 Schema |
| Tool选择 | 控制模型是否、如何选择 Tool |
| 响应格式 | 约束文本或结构化输出格式 |
| 推理/思考 | 启用或控制模型的推理模式 |
| Max Completion Tokens | 限制本轮最大生成长度 |
| 是否流式返回 | 决定一次性返回还是增量返回 |

这些参数并不是孤立配置。它们通常由Agent的不同层共同决定：上下文构建器负责生成消息列表，Agent 定义决定可用 Tool，业务协议决定响应格式，Agent执行引擎决定本轮是否使用流式返回以及执行预算。

### 2.2.2 结构化输出应优先使用模型原生能力

Agent 内部存在大量不是给人直接阅读的模型输出，例如意图识别、路由决策、计划、评估结果和状态更新。这类结果最终会进入程序分支，因此只在 Prompt中写"请严格输出 JSON"并不足够。

结构化输出的约束强度可以理解为：

```mermaid
flowchart TD
    A["仅靠 Prompt 约束 JSON"] --> B["JSON 模式 / json_object"]
    B --> C["JSON Schema / 结构化输出"]
    C --> D["应用层结构校验"]
```

当模型接口提供结构化输出能力时，应优先使用接口能力，再由应用层进行最终结构校验。Prompt的职责是解释字段语义和判断规则，不应单独承担 JSON 语法正确性的责任。

不同厂商的原生能力并不完全一致。例如，OpenAI 当前支持 `json_schema` 结构化输出，并推荐在支持的模型上优先于旧的 `json_object` JSON 模式；DeepSeek 当前 JSON 输出文档使用 `response_format={"type":"json_object"}`，同时要求 Prompt中包含 `json` 并提供期望格式示例；Qwen 的 JSON 模式 同样要求 Prompt中明确出现 `JSON`。[2](#ref-2) [3](#ref-3) [4](#ref-4)

这些差异说明模型接入需要识别底层能力，但多厂商协议归一不应由业务Agent 自行处理，而应放到 LLM Gateway中。

无论厂商是否宣称支持结构化输出，最终进入业务逻辑前仍应执行应用层结构校验：

```python
from typing import Literal
from pydantic import BaseModel, ValidationError


class RouteDecision(BaseModel):
    route: Literal["chat", "work"]
    reason: str


def parse_decision(raw_json: str) -> RouteDecision:
    try:
        return RouteDecision.model_validate_json(raw_json)
    except ValidationError as exc:
        raise ValueError("invalid model response") from exc
```

结构化输出解决的是"模型如何生成机器可消费的数据"，应用层结构校验解决的是"业务是否接受这份数据"，两者不能互相替代。

### 2.2.3 响应：模型返回的不只是 `content`

在最简单的问答代码中，模型响应经常被简化为：

```python
text = response.choices[0].message.content
```

这种写法无法支撑完整 Agent。对于具备推理和 工具调用 能力的模型，一次响应至少需要关注：

| 字段 | 语义 | 典型消费方 |
| --- | --- | --- |
| content | 模型最终文本或当前可见输出 | 用户、下游节点、上下文 |
| reasoning_content / thinking | 独立的推理内容或思考通道 | 协议续传、链路追踪、调试；具体使用方式依模型而异 |
| tool_calls | 模型请求执行的 Tool 及其参数 | Agent执行引擎 / Tool Executor |
| finish_reason | 本轮停止原因 | 任务状态判断 |
| usage | 输入、输出及可能的缓存 Token 等计量信息 | Observability、成本与评估 |

Qwen 的 OpenAI-compatible Chat API 同时定义了 `content`、`reasoning_content`、`tool_calls`、`finish_reason` 和 `usage`，并明确指出 Tool参数虽然以 JSON 字符串返回，但仍可能不符合函数签名，实际执行前必须校验。[5](#ref-5)

因此，Tool Call 不能被理解为"模型已经执行了工具"。它只是模型产生的一个**动作请求**：

```mermaid
flowchart LR
    L["LLM"] --> TC["Tool Call"]
    TC --> V["参数结构校验"]
    V --> P["Permission / Policy"]
    P --> E["Tool执行"]
    E --> TR["Tool结果"]
    TR --> C["下一轮上下文"]
    C --> L
```

### 2.2.4 模型显式返回推理内容时，应作为独立数据通道处理

推理模型使响应解析进一步复杂，但这里不能假设所有模型都会向应用暴露同一种推理字段。只有当具体模型协议显式返回`reasoning_content`、thinking或其他独立推理通道时，Agent接入层才需要把它与最终`content`分开解析、保存和续传；如果接口只返回最终内容，就不应该人为制造一条并不存在的推理通道。

DeepSeek 当前思考模式把推理内容放在与 `content` 同级的 `reasoning_content` 中。更重要的是：当思考模式下发生 Tool Call 时，官方协议要求后续请求完整回传该轮的 `reasoning_content`；未正确回传会导致请求失败。[6](#ref-6)

Qwen 的思考模型在流式模式下也会先返回 `reasoning_content`，随后再返回 `content`；二者应分别聚合，不能混成同一个字符串。[7](#ref-7)

因此，一个通用的模型响应数据结构至少应能够区分不同输出通道：

```python
from dataclasses import dataclass, field
from typing import Any


@dataclass
class ToolCall:
    id: str
    name: str
    arguments: str


@dataclass
class ModelResponse:
    content: str | None = None
    reasoning_content: str | None = None
    tool_calls: list[ToolCall] = field(default_factory=list)
    finish_reason: str | None = None
    usage: dict[str, Any] | None = None
```

这里的结构是 Agent侧的参考抽象，不代表具体厂商的原始协议。厂商字段差异应在大模型网关层进一步归一。

### 2.2.5 非流式响应：一次解析完整结果

非流式调用在响应完成后一次性返回完整对象，处理路径相对简单：

```mermaid
flowchart TD
    A["请求"] --> B["完整响应"]
    B --> C["解析 content / reasoning / tool_calls / finish_reason / usage"]
    C --> D["执行流程决策"]
```

即便如此，也不能只检查 `content`。Agent执行引擎需要根据 `finish_reason` 和 `tool_calls` 判断本轮究竟是完成回复、请求工具、因长度截断，还是进入其他状态。

### 2.2.6 流式响应：处理的是事件序列，不是字符串分片

流式调用返回的是一组按时间到达的增量事件。对于普通文本，只需要拼接 `content` 增量；进入Agent后，还要分别处理推理内容、Tool Call、用量信息和结束信号。

```mermaid
flowchart TB
    S["流式响应"] --> P["流式解析器"]
    P --> R["推理增量"]
    P --> C["Content Delta"]
    P --> T["Tool Call Delta"]
    P --> U["Usage"]
    P --> F["Finish Reason"]
    R --> RB["Reasoning Buffer"]
    C --> CB["Content Buffer"]
    T --> TB["Tool Call Buffer by index / id"]
    RB --> DONE["Completed ModelResponse"]
    CB --> DONE
    TB --> DONE
    U --> DONE
    F --> DONE
```

Tool Call 的流式处理尤其需要注意。Qwen 的 OpenAI-compatible 文档明确说明，流式返回的 `tool_calls[].function.arguments` 是增量内容，需要按 Tool Call 的 `index` 等信息把多个数据块拼接后才能得到完整参数。[5](#ref-5)

因此，下面这种处理方式只适用于纯文本场景：

```python
for chunk in stream:
    print(chunk.choices[0].delta.content or "", end="")
```

Agent 更适合把流式数据建模为事件：

```python
ModelStreamEvent = (
    ReasoningDelta
    | ContentDelta
    | ToolCallDelta
    | UsageEvent
    | Completed
)
```

不同事件可以被多个上层组件同时消费。界面层可以消费`ContentDelta`实时展示最终回答；如果具体模型协议明确提供了允许应用使用的推理输出或推理摘要，再根据产品策略决定是否消费对应的`ReasoningDelta`。链路追踪也应遵循同一边界：记录接口实际返回且允许保存的数据，而不是假设所有模型都存在可展示的完整思考过程。Agent执行引擎则在Tool Call参数完整后进行校验与执行。

**一次性响应与流式响应最终应归一为一致的语义模型。两者的差异只是数据一次完整到达还是按事件增量到达，不应因此形成两套Agent执行逻辑。**

### 2.2.7 模型接入层与大模型网关的边界

模型接入层负责定义 Agent如何发起请求、如何理解模型响应，以及 Agent执行引擎需要消费哪些统一语义；它不应该承担所有厂商适配和基础设施治理。

| 模型/Agent接入层 | 大模型网关/AI基础设施 |
| --- | --- |
| 构造 Messages、Tools 与结构化输出需求 | 不同厂商参数与协议转换 |
| 定义 `content`、`reasoning_content`、`tool_calls` 等统一语义 | 厂商响应字段归一，包括结束原因、用量等 |
| 消费流式事件 | 厂商流式数据块解析与标准化 |
| 业务结构校验 | 厂商能力适配 |
| Agent执行引擎根据响应推进任务 | 提示词缓存、模型路由、限流、容灾、计量治理 |

这条边界使Agent代码只需要关心本轮模型调用所需的能力及返回结果，而不需要在业务代码中散落 `if provider == ...` 之类的厂商适配逻辑。这里的 `provider` 是代码变量示例，因此保留英文。

在工程实践中，可以将 **OpenAI与Anthropic 两类主流协议形态作为对内统一接口**。大模型网关对上提供相对稳定的 OpenAI-compatible/Anthropic-compatible调用方式，对下则根据不同模型厂商的实际API能力与参数差异完成请求转换和响应适配。这样既能减少Agent对具体厂商的依赖，也不需要为了追求形式上的"完全统一"而抹平两类协议本身存在的结构差异。

### 参考资料

1. <a id="ref-1"></a>[NVIDIA AIPerf Metrics Reference](https://docs.nvidia.com/aiperf/reference/ai-perf-metrics-reference)
2. <a id="ref-2"></a>[OpenAI Structured Outputs / Response Format](https://platform.openai.com/docs/api-reference/responses-streaming/response/refusal/delta?lang=curl)
3. <a id="ref-3"></a>[DeepSeek JSON Output](https://api-docs.deepseek.com/zh-cn/guides/json_mode/)
4. <a id="ref-4"></a>[Qwen 结构化输出](https://help.aliyun.com/zh/model-studio/qwen-structured-output)
5. <a id="ref-5"></a>[Qwen OpenAI-compatible Chat API](https://help.aliyun.com/zh/model-studio/qwen-api-via-openai-chat-completions)
6. <a id="ref-6"></a>[DeepSeek Thinking Mode](https://api-docs.deepseek.com/zh-cn/guides/thinking_mode)
7. <a id="ref-7"></a>[Qwen 流式输出](https://help.aliyun.com/zh/model-studio/stream)

---
