# 第一章｜模型：选择并接入负责判断的模型

模型在Agent系统中负责判断下一步。它根据目标、当前Context和执行反馈决定直接回答、调用Tool、继续获取证据或者结束任务。这样的判断会在一次Run中反复发生，模型能力、延迟和协议差异也会随之累积。因此，模型接口能够返回结果，只能说明连接成功，不能说明接入已经完成。

模型工程包含选择和接入两条链路。选择链路从真实任务中提取能力要求，通过测试比较质量、延迟和成本，最后确定逻辑模型。接入链路负责协议转换：把Agent内部请求转换成模型服务能够接受的格式，再将响应和流式事件还原成Agent执行系统可以稳定处理的数据。

```mermaid
flowchart TB
    A["真实任务与能力要求"] --> B["模型测试与选择"]
    B --> C["统一模型请求"]
    C --> D["模型服务适配器"]
    D --> E["实际模型接口"]
    E --> F["统一响应与流式事件"]
    F --> G["Agent继续判断或结束"]
```

任务开发者先从真实任务中整理能力要求和测试用例。模型测试程序执行这些用例并保存证据。正式运行时，Agent执行系统生成统一请求，模型服务适配器负责协议转换，再把统一响应交回Agent执行系统。

## 1.1 模型选型不是比较一张排行榜

通用基准测试适合排除明显不合适的模型，却不能代替真实任务测试。一个模型在知识问答或代码补全榜单上得分很高，不代表它能在多轮Agent运行中稳定选择正确Tool、生成有效参数，并根据Tool执行结果调整下一步。Agent选型至少需要同时观察三类指标：

| 维度 | 需要回答的问题 | 典型观察项 |
| --- | --- | --- |
| 任务质量 | 模型能否完成真实目标 | 任务成功率、结果质量、决策正确率、重复运行稳定性 |
| Agent能力 | 模型能否参与所需的执行协议 | Tool调用、结构化输出、长Context、流式事件、多模态 |
| 服务表现 | 模型能否在目标负载下稳定工作 | 首个词元延迟、首个输出延迟、相邻词元生成间隔、尾延迟、吞吐、错误率和成本 |

模型价格也不能只看单个词元的单价。一个单价较低的模型，如果更容易选错Tool、反复重试或产生无效探索，完成一次成功任务的总成本可能更高。对Agent更有意义的指标是“每个成功任务的模型成本”，其中包含调用轮数、输入输出词元和失败重试。

## 1.2 Agent需要确认的模型能力

接口兼容不等于能力兼容。两个模型即使都暴露OpenAI兼容接口，也可能在Tool调用、结构化输出、推理模式和流式事件上采用不同字段或限制。

| 能力 | 为什么需要确认 |
| --- | --- |
| Tool调用 | 模型能否选择Tool并生成满足数据结构约束的参数，是否支持并行Tool调用请求 |
| 结构化输出 | 是否支持JSON数据结构约束等原生约束，失败时怎样返回 |
| 长Context | 声明的窗口有多大，在接近上限时是否仍能利用关键证据 |
| 推理通道 | 推理内容是否独立返回，多轮调用时需要保留哪些响应项 |
| 流式输出 | 文本、Tool参数、结束原因和用量以什么事件增量到达 |
| 输出预算 | 最大输出是否能覆盖计划、代码和文档等目标产物 |

能力组合也需要实际验证。支持Tool调用的模型，不一定能同时稳定使用Tool调用、推理模式和严格JSON数据结构约束。Agent依赖哪种组合，就应在接入前按同一请求结构重复测试哪种组合。

## 1.3 用真实任务建立模型测试集

模型测试集应来自Agent即将承担的任务，不要临时编写几条看起来困难的Prompt。编码Agent可以使用真实仓库问题，研究Agent可以使用需要多来源核验的任务，路由Agent则应覆盖容易混淆的意图和边界输入。每条用例至少记录目标、输入、允许使用的Tools、成功条件和不可违反的约束。评测时先使用程序可以确定的检查，例如JSON是否可解析、Tool名称是否存在、参数是否满足数据结构约束、仓库测试是否通过；只有语义质量无法直接计算时，才使用人工或LLM评估器。完整的数据集、评估器与实验体系归第七部分，这里只保留模型选型所必需的验证。

同一用例还要重复运行。模型输出具有随机性，单次成功只能证明它“这一次做到了”，不能说明工程稳定性。测试结果应保留原始请求、原始响应、模型版本、延迟、词元、Tool调用请求和错误，不要只保存一个平均分。

### 1.3.1 用能力组合建立测试矩阵

只分别测试“支持Tool调用”“支持推理模式”“支持JSON输出”仍然不够。Agent真实请求往往同时启用多项能力，而模型在单项能力可用时，不一定能稳定处理它们的组合。可以先建立固定的能力矩阵：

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
    TestCase("T01", "基准请求", False, False, False),
    TestCase("T02", "工具调用", True, False, False),
    TestCase("T03", "思考过程", False, True, False),
    TestCase("T04", "JSON输出", False, False, True),
    TestCase("T05", "工具+思考", True, True, False),
    TestCase("T06", "工具+JSON", True, False, True),
    TestCase("T07", "思考+JSON", False, True, True),
    TestCase("T08", "全功能组合", True, True, True),
]
```

每个模型使用相同Prompt、Tools数据结构约束、输出数据结构约束和重复次数执行。模型明确不支持某个组合时，应将结果记录为`unsupported`，而不是让测试程序抛出异常后丢失。这样才能区分“模型没有这项能力”“模型服务没有实现对应协议”和“模型执行失败”。测试矩阵还需要贴近任务。工具测试不能只让模型机械调用指定函数，而要同时包含“应该调用”“不应该调用”和“多个Tools中选择正确一个”的场景；结构化输出需要覆盖枚举、嵌套对象、可选字段和拒答；长Context测试则应把关键证据放在不同位置，观察模型是否真正使用。

### 1.3.2 保存可以回溯的测试证据

不同模型最终要落到同一组结果字段，否则只能依赖人工翻看输出。这里保存的不是未经处理的模型服务对象，而是经过脱敏、限长和访问控制的请求与响应记录，以及用于比较的统一字段：

```python
RESULT_FIELDS = [
    "test_id",
    "repeat_index",
    "provider",
    "model",
    "model_version",
    "request_snapshot",
    "response_snapshot",
    "response_content",
    "response_reasoning",
    "tool_calls",
    "provider_finish_reason",
    "termination_reason",
    "request_succeeded",
    "error_type",
    "error_message",
    "latency_ms",
    "ttft_ms",
    "ttfo_ms",
    "token_input",
    "token_output",
    "token_cached",
    "token_total",
]
```

`request_succeeded`表示调用是否成功完成；只有底层调用能够取得HTTP状态时，快照里才可能额外记录状态码。`provider_finish_reason`保留供应商原值，`termination_reason`则由模型适配器转换成Agent自己的统一枚举，例如`completed`、`tool_calls`、`max_output`、`content_filter`、`cancelled`或`error`。这样通用检查不会直接依赖某一家模型服务的字段和值。请求与响应快照用于解释失败来源：网关是否删除了参数、模型服务是否改变了字段、模型是否生成错误Tool名称，或者输出是否在预算上限处结束。快照不应默认保存完整敏感内容；真实系统通常需要字段级脱敏、大小限制、保留期限和访问控制。

模型版本同样需要保存。只记录逻辑名称，例如`reasoning-model`，无法在模型服务更新模型版本以后复现结果。网关发生路由或降级时，还要记录最终使用的模型服务和真实模型。

### 1.3.3 确定性检查优先

能够由程序判断的问题，不需要再交给另一个模型猜。调用是否完成、JSON是否可解析、字段是否满足数据结构约束、Tool名称是否存在，都可以在协议转换成统一格式以后确定性验证：

```python
import json
from jsonschema import validate
from jsonschema.exceptions import ValidationError


INVALID_TERMINATIONS = {"max_output", "content_filter", "cancelled", "error"}


def deterministic_checks(
    record: dict,
    output_schema: dict,
    tool_names: set[str],
) -> dict[str, bool]:
    checks = {
        "request_succeeded": bool(record["request_succeeded"]),
        "termination_valid": (
            record["termination_reason"] not in INVALID_TERMINATIONS
        ),
    }

    content = record.get("response_content")
    if content:
        try:
            data = json.loads(content)
            validate(instance=data, schema=output_schema)
            checks["structured_output_valid"] = True
        except (json.JSONDecodeError, ValidationError):
            checks["structured_output_valid"] = False

    calls = record.get("tool_calls") or []
    checks["tool_names_valid"] = all(
        call["name"] in tool_names for call in calls
    )
    return checks
```

`termination_reason`必须先由模型适配器转换成统一枚举，不能直接把某家接口的`finish_reason`枚举写进通用评测函数。程序检查通过以后，再评估Tool选择是否合理、结论是否正确等语义问题。这样既更稳定，也能把传输失败、协议失败和任务判断失败分开。

### 1.3.4 用成对实验判断推理模式是否值得

推理模式通常会增加延迟和词元，但它是否改善任务质量取决于任务。比较时应保持模型、Prompt、Tools和输出数据结构约束不变，只切换推理模式配置：

```python
from statistics import median


def paired_summary(disabled: list[dict], enabled: list[dict]) -> dict:
    return {
        "thinking_disabled": {
            "success_rate": sum(x["success"] for x in disabled) / len(disabled),
            "p50_latency_ms": median(x["latency_ms"] for x in disabled),
            "p50_tokens": median(x["token_total"] for x in disabled),
        },
        "thinking_enabled": {
            "success_rate": sum(x["success"] for x in enabled) / len(enabled),
            "p50_latency_ms": median(x["latency_ms"] for x in enabled),
            "p50_tokens": median(x["token_total"] for x in enabled),
        },
    }
```

真正需要判断的不是“开启推理模式后模型更聪明”，而是成功率提升是否足以覆盖额外延迟和成本。轻量路由可能完全不值得开启；规划、复杂代码修改和冲突证据分析则可能明显受益。

## 1.4 延迟需要拆开观察

一次生成包含请求排队、输入预填充、首次生成和持续解码等阶段。只记录“总响应时间”，看不出用户究竟在等待什么。NVIDIA AIPerf将常见指标区分为首个词元延迟、首个输出延迟、相邻词元生成间隔、请求延迟和吞吐量。

| 指标 | 含义 | 在Agent中的作用 |
| --- | --- | --- |
| 首个词元延迟 | 从请求发出到收到首个词元或数据块 | 反映排队、网络和Prompt预填充后的首次响应 |
| 首个输出延迟 | 从请求发出到首个用户可见输出 | 推理模型可能先返回推理过程，因此首个输出延迟更接近真实等待 |
| 相邻词元生成间隔 | 稳定生成阶段相邻词元的间隔 | 影响流式输出是否连续 |
| 请求延迟 | 一次模型调用从开始到结束的总时间 | 决定Agent单个判断步骤的耗时 |
| 吞吐与尾延迟 | 并发负载下的容量和慢请求分布 | 决定多个Agent同时运行期间是否稳定 |

LLM 首个词元延迟也不等于Agent首响应延迟。Agent在调用模型前还可能检索Memory、运行RAG、选择Tools并构建Context；模型返回后，Agent执行系统还需要解析事件、执行Tool或者渲染输出。

```mermaid
flowchart TB
    A["接收请求"] --> B["构建Context与能力集合"]
    B --> C["调用模型"]
    C --> D["解析流式事件"]
    D --> E["形成首个应用输出"]
```

所以，模型压测测量的是模型调用链路，Agent评测测量的是端到端链路。两者共享执行轨迹标识，但不能把Context构建器、网关或Tool选择造成的延迟全部归因给模型。

## 1.5 建立稳定的模型请求契约

Agent执行系统不宜把供应商开发工具包对象直接传遍整个系统。更稳定的做法是先建立Agent侧的模型请求对象，再由模型适配器转换为具体接口。一个模型请求通常包含：

- 目标模型和模型参数；
- 本轮消息；
- 当前允许使用的Tools数据结构约束；
- Tool选择策略；
- 结构化输出要求；
- 最大输出预算；
- 流式或非流式模式；
- 用于执行轨迹、成本统计和请求关联的元数据。

这里的消息不是Context的全部来源，而是Context构建器完成选择和渲染后的模型输入之一。Memory、RAG和文件怎样进入Context，属于第三部分；本章只关心最终请求怎样被稳定表达。结构化结果如果会进入程序分支，应优先使用模型原生的JSON数据结构约束，而不是只在Prompt中要求“严格输出JSON”。Prompt负责说明字段语义，模型接口负责限制结构，应用代码负责最终校验。三层共同存在，才能避免把自然语言约定误当成可靠协议。[\[1\]](https://developers.openai.com/api/docs/guides/structured-outputs)

## 1.6 响应不只是一个内容字符串

模型响应可能同时包含可见文本、Tool调用请求、推理信息、结束原因、词元用量和模型服务元数据。Agent执行系统要根据这些字段判断下一步，不能假设每次调用都会直接得到最终文本。

```mermaid
flowchart TB
    A["模型响应"] --> B{"响应类型"}
    B -->|"最终内容"| C["形成回答或产物"]
    B -->|"Tool调用请求"| D["交给Agent执行系统校验与执行"]
    B -->|"长度或内容过滤"| E["按策略重试或终止"]
    B -->|"协议错误"| F["记录错误并进入恢复流程"]
```

Tool调用请求只表示模型提出了一项行动请求；推理过程或推理模式则是独立的推理通道。二者都不能和最终回答混在一个`content`字段中处理。前者需要Agent执行系统继续执行，后者需要按照模型服务协议保存，但不应默认原样展示给用户。

### 1.6.1 将不同模型服务的响应转换成Agent统一响应

不同模型服务会把相同含义放在不同字段中。下面以OpenAI兼容的聊天补全接口响应对象为例，说明模型适配器怎样把特定协议转换为Agent执行系统使用的统一对象；它不是适用于所有接口的通用解析器：

```python
from dataclasses import dataclass, field
from typing import Any


@dataclass
class ModelResponse:
    response_id: str | None
    model: str
    content: str = ""
    reasoning: str = ""
    tool_calls: list[dict[str, Any]] = field(default_factory=list)
    provider_finish_reason: str | None = None
    termination_reason: str | None = None
    usage: dict[str, int] = field(default_factory=dict)
    response_snapshot: dict[str, Any] | None = None


def normalize_finish_reason(value: str | None) -> str | None:
    return {
        "stop": "completed",
        "tool_calls": "tool_calls",
        "length": "max_output",
        "content_filter": "content_filter",
    }.get(value, value)


def parse_chat_completions_response(response) -> ModelResponse:
    choice = response.choices[0]
    message = choice.message
    usage = getattr(response, "usage", None)

    return ModelResponse(
        response_id=getattr(response, "id", None),
        model=response.model,
        content=message.content or "",
        tool_calls=[
            {
                "id": call.id,
                "name": call.function.name,
                "arguments": call.function.arguments,
            }
            for call in (message.tool_calls or [])
        ],
        provider_finish_reason=choice.finish_reason,
        termination_reason=normalize_finish_reason(choice.finish_reason),
        usage={
            "input_tokens": getattr(usage, "prompt_tokens", 0),
            "output_tokens": getattr(usage, "completion_tokens", 0),
            "total_tokens": getattr(usage, "total_tokens", 0),
        },
        response_snapshot=None,
    )
```

示例故意没有读取`reasoning_content`，因为它只是部分兼容接口使用的扩展字段，不是统一协议。真正的模型适配器需要按照目标模型服务的正式事件和字段处理推理内容。若要保留响应记录，也应在模型适配器边界完成脱敏和限长，再交给执行轨迹或测试系统，而不是把原始开发工具包对象长期写入记录。

## 1.7 流式响应是一组事件

非流式调用可以在响应完成后一次转换成统一格式；流式调用则要边接收、边转换、边累积。返回内容不是“被切碎的一段字符串”，而是一组语义不同的事件：文本增量可以立即展示，Tool参数要在对应调用完成后解析，响应完成事件才表示本次生成正式结束。OpenAI响应接口与Anthropic消息接口都以类型化事件表达流式过程，但具体事件名称和字段不同。[\[1\]](https://developers.openai.com/api/docs/guides/streaming-responses)[\[2\]](https://platform.claude.com/docs/en/build-with-claude/streaming)

```python
from dataclasses import dataclass
from typing import Literal


@dataclass
class ModelEvent:
    kind: Literal[
        "content_delta",
        "reasoning_delta",
        "tool_call_started",
        "tool_call_arguments_delta",
        "tool_call_completed",
        "response_completed",
        "error",
    ]
    data: dict
```

模型适配器把特定开发工具包事件转换成统一`ModelEvent`，Agent执行系统和应用接口才能复用同一套处理逻辑。多数开发工具包已经提供解码后的文本或参数增量；如果底层传输方式直接暴露字节分片，UTF-8边界应在传输层或适配器中处理，不应扩散到通用Agent执行系统。

### 1.7.1 流式Tool调用请求需要按调用累积

并行Tool调用请求可能交错到达，因此不能只累积参数字符串。解析器至少要同时保留调用标识、名称、顺序索引、参数片段和完成状态：

```python
import json
from dataclasses import dataclass, field


@dataclass
class PendingToolCall:
    call_id: str
    index: int
    name: str = ""
    argument_parts: list[str] = field(default_factory=list)
    completed: bool = False


class StreamAccumulator:
    def __init__(self):
        self.content: list[str] = []
        self.reasoning: list[str] = []
        self.tool_calls: dict[str, PendingToolCall] = {}
        self.response_completed = False

    def apply(self, event: ModelEvent) -> None:
        data = event.data

        if event.kind == "content_delta":
            self.content.append(data["text"])
        elif event.kind == "reasoning_delta":
            self.reasoning.append(data["text"])
        elif event.kind == "tool_call_started":
            self.tool_calls[data["call_id"]] = PendingToolCall(
                call_id=data["call_id"],
                index=data["index"],
                name=data["name"],
            )
        elif event.kind == "tool_call_arguments_delta":
            self.tool_calls[data["call_id"]].argument_parts.append(
                data["arguments_delta"]
            )
        elif event.kind == "tool_call_completed":
            self.tool_calls[data["call_id"]].completed = True
        elif event.kind == "response_completed":
            self.response_completed = True

    def completed_tool_calls(self) -> list[dict]:
        if not self.response_completed:
            raise RuntimeError("Model response is not complete")

        calls = []
        for pending in sorted(
            self.tool_calls.values(),
            key=lambda item: item.index,
        ):
            if not pending.completed:
                raise RuntimeError(f"Incomplete tool call: {pending.call_id}")
            calls.append({
                "call_id": pending.call_id,
                "name": pending.name,
                "arguments": json.loads("".join(pending.argument_parts)),
            })
        return calls
```

这仍然是Agent侧事件模型的示例，不是任何模型服务的原始事件定义。真实的模型适配器还需要处理拒答、输出预算耗尽、连接中断、取消、用量事件和模型服务错误。只有对应Tool调用请求已经完成、参数能够解析并通过数据结构约束与业务校验后，Agent执行系统才能执行有副作用的动作；中间增量只是传输过程，不是完整业务输入。

## 1.8 模型适配器与LLM Gateway的边界

模型适配器解决的是“Agent侧模型协议如何映射到具体访问协议”。Agent直接调用模型服务时，需要处理该服务的请求、响应和流式事件；Agent调用统一LLM Gateway时，只需实现网关客户端适配器，不应再次解析模型服务的私有字段。网关内部由模型服务连接器把网关的统一请求格式转换为各供应商协议，再把返回结果转换回网关统一响应格式。职责链如下：

```mermaid
flowchart TB
    A["Agent执行系统"] --> B["网关客户端适配器"]
    B --> C["LLM Gateway统一协议"]
    C --> D["模型服务连接器"]
    D --> E["模型服务提供方"]
```

小型项目可以省略网关，由进程内模型适配器直接连接模型；多个Agent共享认证、路由、限流和成本治理时，再引入网关。两种部署都要求Agent执行系统只依赖稳定的Agent侧`ModelRequest/ModelResponse`，区别在于模型服务差异由进程内适配器处理，还是由网关内部的模型服务连接器处理。

---
