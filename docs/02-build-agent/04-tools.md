# 第四章Tools：从Function Calling到Agent能力体系

Tool的开发不是单纯的"让模型输出 JSON"，也不是 Function Calling、Tool、MCP 三个概念之间的替代关系。一个真实程序能力最初可能只是 Python 函数、HTTP API 或数据库操作；要让模型参与调用，需要先把它组织成模型能够理解的 Tool Schema和参数Schema，再通过模型提供的 Function Calling 接口表达"我要调用哪个能力以及参数是什么"。模型只负责提出动作，真正的参数校验、权限判断、函数执行、失败恢复和结果回传仍由Agent执行引擎完成。

从工程层次看，**Function Calling 负责让模型表达动作，Tool 是 Agent 内部对可调用能力的工程抽象，MCP 则进一步解决这些能力如何跨进程、跨应用被标准化发现和调用。** 本章先把应用内部的 Tool 生命周期讲清楚：一个程序能力如何成为 Tool，Tool 多了以后如何收敛模型看到的工具集合，一次 Tool Call 如何被可靠执行，以及执行结果如何重新成为下一轮模型决策的观察结果。

```mermaid
flowchart LR
    F["程序能力"] --> T["Tool<br>Agent能力抽象"]
    T --> S["Tool Schema<br>模型可理解的能力描述"]
    S --> L["Function Calling<br>模型提出动作"]
    L --> C["Tool Call"]
    C --> R["Tool处理"]
    R --> F
    F --> O["Tool结果"]
    O --> B["观察结果"]
    B --> L
```

这条链路中，模型只负责语义判断和动作选择；函数定义、参数约束、权限、执行可靠性和结果回传都属于工程系统的责任。

## 4.1 Function Calling：模型如何从生成文本变成提出动作

Function Calling 是理解 Tool 使用机制的起点，但它不能被简单理解成"让 LLM 输出一段 JSON"。在模型接口原生支持 Function Calling 之前，工程上常通过 Prompt 约定某种 JSON 结构，再由应用从普通文本输出中解析 `action` 和参数；这种方式本质上仍是文本生成，只是人为约定了一个可解析格式。原生 Function Calling 的关键变化，是模型接口开始把"调用能力"作为一种专门的输出类型：应用提供可调用能力的定义，模型返回结构化的 Tool Call，应用执行后再把结果送回模型继续判断。OpenAI 当前 Function Calling 指南仍沿用这一循环，并在 Responses API 中通过 `function_call`、`call_id` 与 `function_call_output` 关联一次调用和它的执行结果。[1](#ref-1)

### 4.1.1 从Prompt约定JSON到原生Function Calling

普通文本、结构化输出与 Function Calling 都可能出现 JSON，但三者承担的语义不同。普通文本面向自然语言生成；结构化输出约束"这一轮模型结果应该是什么结构"；Function Calling 则表达"模型下一步准备调用什么能力，以及调用参数是什么"。因此，Function Calling 的工程价值不是单纯提高 JSON 合法率，而是为 **决策 → 动作 → 观察结果** 建立模型接口原生支持的动作协议。

```mermaid
flowchart LR
    U["任务与上下文"] --> M["模型"]
    M --> C["Tool Call<br/>name + arguments + call_id"]
    C --> R["Tool处理"]
    R --> V["参数校验与权限检查"]
    V --> E["执行真实函数"]
    E --> S["外部系统"]
    S --> T["Tool结果"]
    T --> M
```

**Function Calling 不等于直接执行函数。模型只提出动作，程序负责判断这个动作是否允许、如何执行，以及结果如何返回。**

模型不会因为应用代码里存在一个 Python 函数就自动知道它。一次 Function Calling 请求至少包含两类输入：**当前任务**和 **Tool Schema**。当前任务告诉模型"现在要解决什么问题"，Tool Schema 则告诉模型"有哪些能力可以调用、每个能力接受什么参数"。

| 输入 | 作用 |
| --- | --- |
| Prompt 与消息 | 表达当前用户目标、任务约束和已有上下文 |
| Tool Schema | 声明模型可以选择的 Tool名称、用途说明和参数结构 |

继续沿用Coding Agent场景。假设用户要求定位某个类的真实实现，而代码仓库内容并不在模型参数中：

```plain text
在当前代码仓库中找到ToolBase的实现位置。
不要根据文件名猜测，必须先检索实际代码。
```

如果同时向模型提供`search_code(query)`，模型就可以把自然语言任务转换成一次结构化检索请求，再依据真实返回结果继续判断，而不是凭训练数据猜测代码位置。

### 4.1.2 一次完整Function Calling如何发生

下面使用OpenAI Responses API展示一次完整的Function Calling。示例中的`search_code()`仍然只是本地Python函数，因此可以清楚看到：**模型只生成函数名称和参数，真正执行发生在应用代码中。** OpenAI 当前 Function Calling 文档将这套机制拆成一个明确循环：先在 `tools` 中提供 Tool Schema，再让模型返回 `function_call`，应用执行本地函数后使用 `function_call_output` 和相同的 `call_id` 把结果送回模型。Tool Schema 中包含 `name`、`description` 和基于 JSON Schema 的 `parameters` 等字段；官方同时建议在可用时启用 `strict: true`，让模型生成的参数可靠遵循给定 Schema。[1](#ref-1)

```python
import json
from openai import OpenAI

client = OpenAI()

# 模拟当前代码仓库中已经建立好的检索索引
CODE_INDEX = {
    "ToolBase": ["src/tools/base.py:12 class ToolBase:"],
    "AgentRuntime": ["src/runtime/agent_runtime.py:18 class AgentRuntime:"],
}


def search_code(query: str) -> dict:
    """应用侧真正执行的代码检索函数。"""
    matches = CODE_INDEX.get(query, [])
    return {
        "ok": True,
        "query": query,
        "matches": matches,
    }


tools = [
    {
        "type": "function",
        "name": "search_code",
        "description": (
            "在当前代码仓库中检索真实代码位置。"
            "当需要定位类、函数、配置或实现时使用。"
        ),
        "parameters": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "要检索的类名、函数名或代码关键词",
                }
            },
            "required": ["query"],
            "additionalProperties": False,
        },
        "strict": True,
    }
]

prompt = """
在当前代码仓库中找到ToolBase的实现位置。
不要根据文件名猜测，必须先检索实际代码。
"""

input_items = [
    {
        "role": "user",
        "content": prompt,
    }
]

# 第一次调用：模型判断是否需要调用函数
response = client.responses.create(
    model="gpt-5.6",
    input=input_items,
    tools=tools,
)

print("=== Raw first response ===")
# 直接打印本次 API 请求真实返回的完整 SDK Response。
# 不在文档中预写 call_id / id 等调用时动态值。
print(response.model_dump_json(indent=2))

print("=== Parsed output items ===")
for item in response.output:
    print("type:", item.type)
    if item.type == "function_call":
        print("name:", item.name)
        print("arguments(raw):", item.arguments)
        print("call_id:", item.call_id)

# 把本轮模型输出保留下来。
# 对 reasoning 模型尤其重要：后续调用需要保留相关 response items。
input_items += response.output

# 应用执行模型提出的 Function Call
for item in response.output:
    if item.type != "function_call":
        continue

    arguments = json.loads(item.arguments)

    if item.name == "search_code":
        result = search_code(**arguments)
    else:
        result = {
            "ok": False,
            "error": {
                "code": "UNKNOWN_TOOL",
                "message": f"Unknown tool: {item.name}",
            },
        }

    print("=== Local function result ===")
    print(json.dumps(result, ensure_ascii=False, indent=2))

    # 把执行结果与原来的 call_id 关联，并重新送回模型
    input_items.append(
        {
            "type": "function_call_output",
            "call_id": item.call_id,
            "output": json.dumps(result, ensure_ascii=False),
        }
    )

# 第二次调用：模型读取工具执行结果后继续完成任务
final_response = client.responses.create(
    model="gpt-5.6",
    input=input_items,
    tools=tools,
)

print("=== Final answer ===")
print(final_response.output_text)
```

这个示例刻意没有使用 Agent Framework，因为只有把框架抽象拿掉，才能看清 Function Calling 最基本的协议往返。

第一次请求返回的是一个 Responses API Response 对象。上面的脚本通过 `response.model_dump_json(indent=2)` 直接打印本次调用的完整 SDK Response，便于观察模型这一轮实际返回了什么。OpenAI 当前 Function Calling 文档说明，`response.output` 是一个 Output Item 数组。当模型判断需要调用 Function 时，其中会出现 `type == "function_call"` 的结构化 Output Item。应用不需要从 `response.output_text` 或自然语言文本中提取 Function Call，而是直接读取这个对象的 `name`、`arguments`、`call_id` 等字段；其中 `arguments` 是 JSON 字符串，需要进一步解析成应用可以使用的数据结构。[1](#ref-1)

```python
for item in response.output:
    if item.type != "function_call":
        continue

    print("tool name:", item.name)
    print("arguments raw:", item.arguments)
    print("call id:", item.call_id)

    arguments = json.loads(item.arguments)
    print("arguments parsed:", arguments)
```

这里真正需要再次解析的是 `item.arguments`。OpenAI 当前协议把 Function Call 的 `arguments` 表示为 **JSON 编码的字符串**；Python SDK 已经把外层 HTTP Response 解析成 `response` / `response.output` 对象，但函数参数仍需要通过 `json.loads(item.arguments)` 转换成 Python 对象，再传给本地函数。

因此解析链路是：**HTTP JSON Response → OpenAI SDK Response 对象 → `response.output` 中的 `function_call` → `json.loads(item.arguments)` → Python 参数对象。** 这里不存在"从模型自由文本里用正则提取 Function Call"这一步。

应用解析参数后真正执行：

```python
result = search_code(query="ToolBase")
```

本地函数得到：

```json
{
  "ok": true,
  "query": "ToolBase",
  "matches": ["src/tools/base.py:12 class ToolBase:"]
}
```

然后应用需要把这个结果重新包装成 `function_call_output`：

```json
{
  "type": "function_call_output",
  "call_id": "call_xxx",
  "output": "{\"ok\":true,\"query\":\"ToolBase\",\"matches\":[\"src/tools/base.py:12 class ToolBase:\"]}"
}
```

`call_id` 的作用是把"这次执行结果"与"模型刚才提出的那次调用"对应起来。OpenAI Responses API 在 `function_call` 中返回 `call_id`，应用执行函数后，再用同一个 `call_id` 构造 `function_call_output`。这使一次模型提出的调用和应用返回的执行结果能够被可靠关联。[1](#ref-1)

第二次模型调用看到真实检索结果后，最终回答可能是：

```plain text
ToolBase定义在src/tools/base.py，第12行附近。
```

完整链路因此不是"Prompt → Function → Answer"，而是：

```mermaid
flowchart LR
    P["Prompt"] --> M1["模型"]
    T["Tool Schema"] --> M1
    M1 --> C["Function Call"]
    C --> A["应用程序"]
    A --> F["Python 函数"]
    F --> R["函数执行结果"]
    R --> O["function_call_output"]
    O --> M2["模型"]
    M2 --> X["最终回答或下一次 Tool Call"]
```

### 4.1.3 Function Calling的控制边界

上面的Prompt中写了"不要根据文件名猜测，必须先检索实际代码"，这是对模型的行为指令；`tools`则告诉模型有哪些函数可以选择。这两个机制不能混为一谈。

OpenAI 当前接口还提供 `tool_choice` 控制本轮 Function Calling 行为：`auto` 允许模型调用零个、一个或多个 Function；`required` 要求至少调用一个 Function；也可以强制指定某个 Function，或使用 Allowed Tools 把本轮可调用范围限制在给定子集内。如果业务协议要求"这一轮必须产生 Tool Call"，应优先使用这些接口级约束，而不是只在 Prompt中写一句"必须调用工具"。[1](#ref-1)

| 机制 | 解决的问题 |
| --- | --- |
| Prompt | 告诉模型为什么、什么时候应该调用能力，是行为层软约束 |
| Tool Schema | 告诉模型有哪些函数以及参数结构 |
| `tool_choice` | 从模型请求层限制这一次允许或必须如何选择 Tool |

因此，如果业务协议要求"这一轮必须产生 Tool Call"，不应该只依赖 Prompt中一句"必须调用工具"，而应该优先使用模型接口提供的 Tool Choice 约束。

跑通上面的脚本之后，Function Calling 的边界就比较清楚了。它解决的是：**模型如何把自然语言决策表达成程序可以识别的调用请求。** 它并不会自动保证：

- 模型一定选对 Tool；
- 参数一定符合真实业务条件；
- 当前用户有权限执行；
- 函数执行一定成功；
- 失败之后应该由程序、模型还是用户来恢复；
- 返回结果一定适合直接放回上下文。

这些问题会沿着后面的工程链路继续展开：先把一个真实函数定义成模型可理解的 Tool，再管理模型当前看到的 Tool集合，随后由程序校验并执行 Tool Call，最后把执行结果返回模型继续判断。

**Function Calling 的本质不是让模型执行函数，而是让模型生成一个结构化、可被程序接管的调用意图。**

## 4.2 Tool Schema：把工具能力描述给模型

Function Calling 要工作，模型必须先知道"有哪些能力可以调用"。在最小实现中，开发者完全可以手写一份 Tool Schema，再用 `if / elif` 或显式映射找到真实函数执行；协议并不要求一定存在一个名为 `Tool` 的 Python 类。真正进入工程化以后，问题才开始出现：函数签名改了，Tool Schema 是否同步？同一能力如何同时保存名称、用途、参数约束和真实函数？不同模型服务商要求的 Tool 格式又如何适配？因此 Agent框架通常会把这些信息组织成一个稳定的 Tool 对象，再由模型接口适配层转换成当前模型需要的 Tool Schema。

这里需要把四个对象分开理解：函数是真正执行工作的程序能力；Tool 对象是 Agent 内部常见的能力抽象；Tool Schema是发送给模型的能力描述；Tool Call 则是模型针对这项能力提出的一次具体调用请求。**四者分别对应能力实现、工程抽象、模型可见描述和本轮调用实例，共同构成 Tool 从定义到执行的完整链路。**

**Tool 不是 Function Calling 的替代品。Tool 对象最终仍要被转换成模型能够理解的 Tool Schema，模型再通过 Function Calling 表达具体动作。**

| 对象 | 职责 | 典型内容 |
| --- | --- | --- |
| Function | 真正执行工作 | Python Function、HTTP API、数据库操作、Shell 命令封装 |
| Tool Object | Agent 内部常见的能力抽象 | name、description、input contract、handler、runtime metadata |
| Tool Schema | 让模型理解和选择能力 | 名称、用途、参数 JSON Schema 等模型可见描述 |
| Tool Call | 表达模型当前提出的具体动作 | tool name、arguments、call id |

在 Python 项目中，可以直接读取函数的参数、类型注解、默认值和说明文档，再结合 Pydantic 自动生成参数模型和 JSON Schema，同时保留原函数供程序实际调用。例如通过 `inspect.signature()` 获取参数、类型和默认值，通过 `inspect.getdoc()` 获取函数说明。这里的关键不是 Pydantic 本身，而是让 Tool Schema 尽量从真实函数定义生成，避免模型侧描述和实际函数签名长期漂移。

```mermaid
flowchart LR
    F["Python Function"] --> T["Tool Object"]
    T --> I["读取函数签名 / 类型注解"]
    I --> P["Pydantic 参数模型"]
    P --> J["JSON Schema"]
    J --> M["模型可见的 Tool Schema"]
    T --> E["原始 Python 函数"]
```

### 4.2.1 从普通函数生成Tool Schema

继续把4.1中跑通Function Calling的`search_code()`往工程实现推进。最小示例只有一个`query`参数，现在把真实代码检索需要的范围和数量约束补进函数签名：

```python
from typing import Annotated
from pydantic import Field


def search_code(
    query: Annotated[
        str,
        Field(description="要检索的代码、符号或语义描述"),
    ],
    path: Annotated[
        str | None,
        Field(description="可选的目录范围，例如 src/service"),
    ] = None,
    limit: Annotated[
        int,
        Field(ge=1, le=100, description="最大返回结果数"),
    ] = 20,
) -> list[str]:
    """在当前代码仓库中搜索相关代码。"""
    ...
```

这已经是一个可以直接执行的 Python 函数，但模型不会因为函数存在于代码里就自动知道它。为了让模型能够选择这个能力，还需要把函数名称、用途和参数结构转换成模型能够理解的 Tool Schema；程序真正执行 Tool Call 时，则需要保留原函数，并在调用前验证模型生成的参数。

这里可以直接复用 Python 本身已经提供的信息。`inspect.signature()` 能读取函数签名和参数信息，`inspect.getdoc()` 能读取 Docstring；类型注解则可以继续交给 Pydantic 生成参数模型。[15](#ref-15)

Pydantic 的价值不只是"把 JSON 转成 Python 对象"。它可以根据类型、默认值和 `Field` 约束生成 JSON Schema，也可以在真正执行函数之前使用同一份参数模型验证输入。[14](#ref-14)

对于动态注册的函数，不需要为每个 Tool 手写一个 `BaseModel`。Pydantic 提供 `create_model()` 动态创建模型，因此可以直接从函数签名生成参数模型。[13](#ref-13)

下面是一份精简实现：

```python
import inspect
from typing import Any, Callable, get_type_hints

from pydantic import BaseModel, ConfigDict, create_model


def build_input_model(func: Callable[..., Any]) -> type[BaseModel]:
    signature = inspect.signature(func)
    type_hints = get_type_hints(func, include_extras=True)
    fields: dict[str, tuple[Any, Any]] = {}

    for parameter_name, parameter in signature.parameters.items():
        if parameter.kind in (
            inspect.Parameter.VAR_POSITIONAL,
            inspect.Parameter.VAR_KEYWORD,
        ):
            raise TypeError("Tool 不支持 *args 或 **kwargs")

        annotation = type_hints.get(parameter_name, Any)
        default = (
            ...
            if parameter.default is inspect.Parameter.empty
            else parameter.default
        )
        fields[parameter_name] = (annotation, default)

    return create_model(
        f"{func.__name__}_Input",
        __config__=ConfigDict(extra="forbid"),
        **fields,
    )
```

这样，Python 函数签名不再只是实现细节，而成为 Tool参数约束的单一来源。参数类型、默认值以及通过 `Annotated + Field` 声明的描述和范围约束，会进入 Pydantic 参数模型，再由 `model_json_schema()` 转换成 JSON Schema。正文里不需要再重复维护一套同名变量或字段说明。

### 4.2.2 统一Tool抽象：Schema、构造与注册

仅生成 Schema 还不够。如果系统里的 Tool 仍然有的是普通函数、有的是字典、有的是单独的参数模型，后续做注册、检索、暴露和执行时就需要不断判断不同形态。更稳定的做法是建立一个统一的内部 Tool 抽象，例如 `ToolBase`：它保存稳定的名称和描述，绑定参数模型与真实执行函数，并提供统一的 Schema 导出和调用入口。这样，上层系统面对的始终是一种 Tool 对象，而不是一组彼此无关的数据结构。

```python
import inspect
import json
from typing import Any, Callable

from pydantic import BaseModel


class ToolBase:
    def __init__(self, func: Callable[..., Any]):
        self.func = func
        self.name = func.__name__
        self.description = (inspect.getdoc(func) or self.name).splitlines()[0]
        self.input_model = build_input_model(func)

    def to_function_tool(self) -> dict[str, Any]:
        parameters = self.input_model.model_json_schema()
        parameters.pop("title", None)

        return {
            "type": "function",
            "name": self.name,
            "description": self.description,
            "parameters": parameters,
        }

    def validate_arguments(self, raw_arguments: str) -> BaseModel:
        return self.input_model.model_validate_json(raw_arguments)

    def invoke(self, arguments: BaseModel) -> Any:
        return self.func(**arguments.model_dump())


search_code_tool = ToolBase(search_code)

print(json.dumps(search_code_tool.to_function_tool(), indent=2, ensure_ascii=False))
```

这套抽象的核心不是"为了面向对象而继承"，而是把不同来源的能力收敛成统一类型。框架内部可以通过 `ToolBase` 定义稳定协议；业务侧则不必要求每个 Tool 都手写子类，普通函数可以通过工厂函数或装饰器直接包装成 `ToolBase`。只有需要特殊生命周期、状态或执行逻辑的 Tool，才有必要进一步继承扩展。

统一类型之后，后续机制会简单很多。例如 Tool Registry 只需要接收 `ToolBase`，就可以统一做名称唯一性校验、Schema 获取、元数据索引和能力查找；Tool 预检索或 Tool Search 也可以直接围绕同一种对象建立索引，而不需要分别处理函数、Schema 字典和参数模型。**因此，抽象、工厂构造和注册机制不是三个孤立设计，而是一条连续链路：普通函数 → Tool 对象 → Registry / Discovery → 模型暴露与程序执行。**

这里仍然不应该把不同模型服务商的协议细节塞进 `ToolBase`。OpenAI、Anthropic 等接口对 Tool Schema 的外层字段和严格模式支持可能不同，更合理的边界是让 `ToolBase` 保持内部能力定义稳定，再由模型接口适配层转换成具体模型 API 所需格式。

统一为 Tool 对象之后，模型侧与程序侧只是同一个能力对象的两个视图：模型读取名称、描述和参数Schema 来完成选择与参数生成；程序保留参数模型和真实函数，用于校验与执行。下面的表格只用于概括两侧关注点，不再作为独立小节。

| 层面 | 核心内容 | 主要作用 |
| --- | --- | --- |
| 模型侧 | `name`、`description`、参数Schema、参数语义 | 让模型判断什么时候调用、调用哪个 Tool、参数如何填写 |
| 程序执行侧 | 真实函数、业务校验、权限与审批、副作用、超时、重试、幂等、结果与错误处理、调用记录 | 保证模型提出的动作能够安全、确定地执行 |

主流模型 API 对 Tool Schema 的核心结构比较接近：通常都需要名称、功能描述和基于 JSON Schema 的输入参数定义。以 OpenAI Function Tool 为例，核心字段包括 `name / description / parameters`；当前文档也建议在适用时使用 `strict: true`，让模型生成的参数严格遵循给定 Schema。[1](#ref-1)但 **Schema 只能约束结构，不能替代业务规则**。结构校验之后，程序仍需要根据当前状态、权限和业务规则做二次校验。

例如，一个 Coding Agent需要在当前仓库中检索代码。4.2 中的 ToolBase 生成参数Schema，再经过模型协议适配后，模型侧最终看到的 Tool Schema 可以呈现为下面这种结构：

```python
search_code_tool = {
    "type": "function",
    "name": "search_code",
    "description": (
        "在当前代码仓库中检索与查询相关的代码。"
        "当需要定位函数、类、配置或某段实现时使用。"
    ),
    "parameters": {
        "type": "object",
        "properties": {
            "query": {
                "type": "string",
                "description": "需要检索的代码语义、符号名或关键词",
            },
            "scope": {
                "type": "string",
                "enum": ["repository", "directory"],
                "description": "检索整个仓库或指定目录",
            },
            "path": {
                "type": ["string", "null"],
                "description": "scope=directory 时指定相对仓库根目录的路径",
            },
        },
        "required": ["query", "scope", "path"],
        "additionalProperties": False,
    },
    "strict": True,
}
```

这个定义解决的是**模型如何认识这个能力**：`name` 提供稳定标识，`description` 说明什么时候应该调用，`parameters` 约束参数结构，`enum` 收窄模型可以生成的取值。

到这里，Tool Schema 只负责把能力准确描述给模型，并与真实执行函数建立稳定对应关系。至于模型生成的调用是否满足业务条件、当前用户是否有权限、路径是否越界以及执行失败后如何恢复，都不属于定义阶段。因此，一个 Tool 虽然同时保存模型需要的信息和程序执行需要的信息，但两类责任不能混淆：**定义阶段回答"模型如何认识和选择这个能力"，执行阶段回答"这一次调用能不能可靠发生"。**

Tool也不一定必须对应外部API或文件操作，但这里需要和Structured Output划清边界。**如果模型只需要返回一份供程序读取的数据结果，例如分类、抽取或固定Schema的路由判断，优先使用结构化输出；只有当系统希望把某个结果明确建模为"下一步动作"，并让它进入与其他Tool Call一致的动作处理链路时，才有理由用Function Calling表达。**例如Coding Agent的Planner如果把`route(...)`设计成一种动作协议，Route Tool可以让模型提出结构化路由动作，再由程序校验并推进状态；如果只是返回`route = chat | work`这类数据，则没有必要为了结构化而额外包装成Tool。Tool的价值不在于替代JSON Schema，而在于表达一次可被执行流程接管的动作意图。

## 4.3 Tool集合：当Tool变多，模型应该看到哪些Tool

Tool Schema 解决"一个能力怎么定义"，Tool集合解决"系统拥有很多能力以后，这一轮模型应该看到什么"。职责稳定、Tool数量较少时，固定暴露一组核心 Tool 就是最简单的基线方案；只有当Tool数量、Schema 体积和任务跨度开始扩大时，才需要引入额外的收敛机制。

在本文中，Manager Tool、Tool 预检索和 Tool Search 都放在 Tool集合这一问题域下讨论，因为它们共同解决"模型不应该每一轮都面对完整Tool Registry"的工程问题，只是手段不同：**Manager Tool 通过能力聚合结构性缩小候选集合；Tool 预检索在主模型调用前召回 Top-K 相关能力；Tool Search 则允许模型在运行过程中按需发现并加载长尾能力。** Tool Registry负责保存 Tool Schema、搜索信息和暴露状态，为 Tool 预检索与 Tool Search 提供统一的数据来源；它本身不是另一种 Tool集合收敛方案。

```mermaid
flowchart TB
    C["Tool Registry"] --> F["常驻 Tool"]
    C --> M["Manager Tool<br>结构性收敛"]
    C --> R["Tool 预检索<br>调用前召回 Top-K"]
    C --> D["Tool Search<br>运行中按需发现"]
    F --> A["本轮允许的 Tool"]
    M --> A
    R --> A
    D --> A
    A --> S["模型可见的 Tool集合"]
    S --> L["模型选择 Tool"]
```

### 4.3.1 Manager Tool：通过能力聚合结构性收敛Tool集合

Manager Tool 在这里解决的是 **Tool集合过大** 的问题：当模型同时面对大量同一资源域、差异主要来自机械实现的细粒度 Tool 时，可以把这些低层操作聚合到更少的 Manager Tool 后面，让模型只判断更高层的语义动作，再把确定性的机械选择交回代码。它会直接减少模型需要理解和选择的 Tool数量，因此是一种**结构性收敛 Tool集合**的方案；它与 Tool 预检索、Tool Search 的实现方式不同，但解决的是同一个"当前模型应该面对多少能力"的问题。

Tool的粒度决定模型面对的是一组清晰可辨的能力，还是一堆难以区分的实现细节。过细和过粗都会降低稳定性。

| 设计 | 典型问题 | 结果 |
| --- | --- | --- |
| 过细 | 把大量底层函数全部暴露给模型，例如文件读取、分页读取、不同搜索实现、不同 Git 子命令分别成为 Tool | 候选数量膨胀、Schema 占用上下文、模型反复探索和误选 |
| 过粗 | 一个 Tool 同时承担检索、修改、删除、发布等语义和风险完全不同的动作 | 用途说明难以写清楚、参数复杂、权限与副作用边界模糊 |

一个更稳定的判断标准是：**Tool是否对应模型需要做出的一个有意义的语义决策。** 例如 Coding Agent中的 `read_file`、`search_code`、`git_diff`、`run_tests` 分别代表不同的决策意图；而"读取文件第 1～200 行"和"读取文件第 201～400 行"通常只是执行层的机械差异，不值得让模型选择不同 Tool。

设计 Tool 边界时，可以依次检查：

- **语义是否不同**：模型是否需要理解不同意图才能做出选择；
- **参数是否只是机械变化**：如果只是在同一动作内部切换实现，应优先留在执行层；
- **风险是否不同**：只读、写入、删除、外部发布不应因为实现方便而混成一个无边界动作；
- **权限是否不同**：需要不同授权或审批的动作，应具有可区分的执行边界；
- **结果是否不同**：返回信息完全不同的能力通常需要清晰分离。

例如在 Coding Agent中，同一个"文件能力"可以有完全不同的 Tool 划分方式：

| 方案 | 暴露给模型的能力 | 问题 |
| --- | --- | --- |
| 过细 | `read_file`、`read_file_page`、`read_file_lines`、`search_file_text`、`search_file_regex` | 模型需要判断大量机械差异，容易误选，也会增加 Tool Schema 的上下文占用 |
| 更合理 | `file_manager`、`git_manager`、`shell_manager`，每个 Tool 只管理一个清晰资源域 | 把分页、检索实现等机械选择收回代码，同时保留资源域之间的语义边界 |
| 过粗 | 一个 `workspace_manager` 同时负责读文件、改代码、删文件、执行 Shell、Git Push | 语义、权限和风险混在一起，用途说明和 Schema 都会迅速复杂化 |

在实际 Coding Agent中，可以把文件域收敛成一个 Manager Tool，但 Manager 内部仍然需要明确动作边界。例如：

```python
file_manager_tool = {
    "type": "function",
    "name": "file_manager",
    "description": "读取、检索或修改当前 workspace 中的文件。",
    "parameters": {
        "type": "object",
        "properties": {
            "action": {
                "type": "string",
                "enum": ["read", "search", "write"],
            },
            "path": {"type": "string"},
            "query": {"type": ["string", "null"]},
            "content": {"type": ["string", "null"]},
        },
        "required": ["action", "path", "query", "content"],
        "additionalProperties": False,
    },
    "strict": True,
}
```

这里没有把 `read_file_page_1`、`read_file_page_2` 继续做成独立 Tool，因为分页属于程序可以确定处理的机械问题；但也没有把 `git push`、Shell 执行或不可恢复删除塞进同一个 `file_manager`，因为这些动作具有不同的语义、权限和风险边界。

这个例子对应一个很实用的判断方法：**模型需要判断的差异，才值得成为 Tool 边界；代码能够确定的机械差异，应尽量留给程序处理；风险明显不同的动作，即使操作同一资源，也不能为了减少 Tool数量而强行合并。**

**Tool的边界应尽量对齐"语义决策边界 + 风险边界"，而不是直接照搬代码中的函数边界。**

#### 工程案例：从约 50 个 Tool 收敛到 Manager Tool

Manager Tool 解决的是**Tool集合过大**的问题：当很多底层能力只是同一资源域中的机械差异时，可以把这些选择收回代码，让模型只判断更高层的语义动作，从结构上减少模型需要面对的 Tool数量。它是 Tool集合的一种收敛方案；如果原子 Tool 本身语义清晰，也可以保留它们，再通过 Tool 预检索或 Tool Search 控制本轮暴露范围。

在一套由 Planner、Architect、Delivery 组成的 Coding Agent工程中，早期直接向 Planner 暴露了约 50 个文件、Git、Shell、检索和路由相关 Tool。随着能力增加，问题逐渐从"缺少工具"变成了"模型很难稳定选择工具"：Planner 会花额外步骤探索能力、在相似 Tool 之间反复尝试，Tool Schema 本身也持续占用上下文。

后续把大量底层能力按资源域收敛为少量 Manager Tool，例如：

```mermaid
flowchart LR
    L["Planner / LLM"] --> F["file_manager"]
    L --> G["git_manager"]
    L --> S["shell_manager"]
    L --> R["route_manager"]
    F --> F1["read / write / list / search"]
    G --> G1["status / diff / branch / commit"]
    S --> S1["exec / python / process"]
    R --> R1["route validation / transition"]
```

这里真正被收敛的不是"能力"，而是**模型不需要承担的低层选择**。模型只判断当前动作属于哪个资源域，以及需要完成什么语义操作；Manager 再根据结构化参数和内部规则调用具体实现。

`route_manager` 解决的是另一类同源问题：当 Planner 需要直接输出自由JSON 作为路由决策时，协议错误会直接破坏后续流程。把路由表达改成 Tool Call 后，路由名称、参数和允许的状态迁移可以通过 Schema 和程序校验，而不再依赖从自由文本中恢复一个确定性协议。

Manager Tool 是这一工程中的具体解决方案，不是行业协议或统一标准。它解决的问题与主流 Tool 工程的方向一致：减少模型不需要承担的低层选择，把结构化参数、执行和校验交回工程系统。Anthropic 的 Tool Use 文档明确把 Tool Call 描述为模型输出的结构化请求，由应用或服务端真正执行。[3](#ref-3)

Manager Tool 适合以下情况：

- 同一资源域中存在大量细粒度能力；
- 能力差异主要是机械实现，而不是不同业务语义；
- 希望统一权限、日志、异常和结果处理；
- 需要减少模型每轮看到的 Tool数量和 Schema 体积。

但 Manager Tool 不是"把所有函数塞进一个入口"。如果两个动作在语义、权限或风险上明显不同，例如只读查询和不可恢复删除，即使它们操作同一种资源，也应保留清晰的风险边界，或者在 Manager 内部建立明确的动作类型、权限与审批机制。

### 4.3.2 Tool预检索：先召回候选能力，再调用模型

如果 Tool 本身已经具有清晰的语义边界，另一条路线是不改变 Tool 粒度，而是在调用主模型之前先做一次预检索。系统仍然保留完整Tool Registry，但 Agent 在模型调用前根据当前任务或当前子任务构造检索条件，只把 Top-K 相关 Tool的完整 Schema 放入这一轮模型请求。

这种方案和 Manager Tool的区别很明确：Manager Tool 是**改造能力接口**，把多个底层动作重新包装成更粗的能力；工具预检索则是**保持接口不变，只动态改变暴露集合**。前者适合大量机械性细粒度操作，后者适合 Tool 之间语义本来就不同，只是数量太多的场景。

```mermaid
flowchart LR
    Q["当前任务或子任务"] --> R["Tool 检索器"]
    T["Tool Registry"] --> R
    R --> K["Top-K Tool"]
    K --> S["加载 Tool Schema"]
    S --> L["模型请求"]
    L --> C["Tool Call"]
```

真正做检索时，不建议把一整份原始 JSON Schema 不加处理地当作唯一索引文本。一个 Tool的检索文档应该突出**模型或用户会用什么语言描述这个能力**。通常可以组合 `name`、`description`、参数名、参数说明、namespace / domain、aliases 和少量检索关键词；权限、风险等级等元数据也可以保留，但它们更适合作为召回后的过滤条件，而不是主要语义文本。

例如 `get_refund_status` 可以构造成下面的检索文档：

```json
{
  "name": "get_refund_status",
  "description": "查询指定订单退款申请的当前处理状态",
  "parameters": [
    "order_id: 订单编号",
    "refund_id: 可选退款单编号"
  ],
  "domain": "order/refund",
  "aliases": ["退款状态", "退款进度", "refund status"]
}
```

检索算法至少有三种常见选择。**BM25** 对 Tool Name、API 字段、缩写和工程术语这类精确词非常有效，而且可以完全离线运行；**Embedding Retrieval** 更擅长处理"用户说法"和 Tool Description 不使用同一组词的语义改写；**Hybrid Retrieval** 则把关键词匹配和向量语义结合起来，适合同时存在中文自然语言、英文函数名、缩写和内部术语的企业 Tool Catalog。

| 检索方式 | 优势 | 主要风险 |
| --- | --- | --- |
| BM25 | 实现简单、离线可用，对函数名、字段名、缩写和关键词稳定 | 同义表达差异大时可能漏召回 |
| 向量检索 | 擅长语义改写和自然语言近义表达 | 依赖向量模型，精确标识符匹配未必稳定 |
| 混合检索 | 同时利用关键词精确匹配与语义召回 | 需要做分数融合、Top-K 与回归评测，系统复杂度更高 |

下面是一个可以直接运行的 BM25 Tool 预检索示例。为了让中文检索条件具备基本分词能力，示例使用 `jieba` 和 `rank-bm25`：

```bash
pip install rank-bm25 jieba
```
```python
import jieba
from rank_bm25 import BM25Okapi

TOOLS = [
    {
        "name": "get_order",
        "description": "查询订单基本信息、金额、用户和订单状态",
        "parameters": ["order_id: 订单编号"],
    },
    {
        "name": "get_refund_status",
        "description": "查询指定订单退款申请的当前处理状态和退款进度",
        "parameters": ["order_id: 订单编号", "refund_id: 可选退款单编号"],
    },
    {
        "name": "search_customer_orders",
        "description": "根据用户信息检索历史订单",
        "parameters": ["customer_id: 用户编号"],
    },
    {
        "name": "create_refund",
        "description": "为指定订单创建新的退款申请",
        "parameters": ["order_id: 订单编号", "amount: 退款金额"],
    },
]


def tokenize(text: str) -> list[str]:
    return [token.strip().lower() for token in jieba.cut(text) if token.strip()]


def build_search_text(tool: dict) -> str:
    return " ".join([
        tool["name"],
        tool["description"],
        *tool["parameters"],
    ])


corpus = [tokenize(build_search_text(tool)) for tool in TOOLS]
index = BM25Okapi(corpus)


def retrieve_tools(query: str, top_k: int = 3) -> list[dict]:
    scores = index.get_scores(tokenize(query))
    ranked = sorted(
        range(len(TOOLS)),
        key=lambda i: scores[i],
        reverse=True,
    )[:top_k]
    return [TOOLS[i] for i in ranked]


query = "查询订单 12345 的退款状态"
for tool in retrieve_tools(query):
    print(tool["name"])
```

这里的关键并不是 BM25 本身，而是预检索的责任边界：**预检索只负责缩小候选集合，最终是否调用哪个 Tool 仍由模型根据完整任务上下文判断。** 如果检索器直接替模型决定动作，就已经从"Tool 检索"跨到了确定性路由或分类问题。

同时要特别警惕**漏召回**。模型选错 Tool 还有可能在下一轮修正，但检索器如果没有把正确 Tool 召回，模型根本看不到这个能力。因此 Tool 预检索的第一优先级不是 Top-1 准确率，而是候选集合的 **Recall@K**：正确 Tool 必须尽量进入 Top-K，之后才讨论如何把 K 压小以节省上下文。

### 4.3.3 Tool Search：运行过程中按需发现能力

Tool 预检索有一个天然限制：检索发生在主模型调用之前，因此检索条件通常来自用户原始任务或程序当前已经知道的子任务。但 Agent的任务会在执行过程中不断变化。开始时用户只说"排查线上接口为什么超时"，模型读完日志后可能发现问题来自数据库，再往后又发现需要查看 Kubernetes 配置。此时最初的查询已经无法代表当前决策真正需要的能力。

Tool Search 的共同思路是只保留少量常驻能力，其余 Tool 延迟加载。模型在任务执行过程中发现现有能力不足时发起搜索，相关 Tool Schema 被加载进后续上下文，再由模型继续决策。**这个机制既可以由Agent框架自己实现，也可以由模型服务商原生提供；两者解决的是同一个问题，区别主要在于搜索协议由谁定义、检索由谁执行。**

```mermaid
flowchart LR
    M1["模型<br/>当前推理"] --> N{"已有 Tool 足够吗"}
    N -->|是| C["调用当前可见 Tool"]
    N -->|否| S["tool_search(query)"]
    D["延迟加载的Tool Registry"] --> S
    S --> T["相关 Tool Schema"]
    T --> M2["模型<br/>继续决策"]
    M2 --> C
```

这种模式比"启动前做一次 Top-K"多了一次发现步骤，但它允许模型可见的 Tool集合随当前子任务动态变化，因此更适合长任务、大型 MCP 生态和能力目录持续增长的系统。

**自建 Tool Search。** Agent框架可以把 `tool_search` 本身实现成一个普通 Tool：模型在需要新能力时生成搜索条件，程序访问自己的Tool Registry，再使用 BM25、向量检索或混合检索召回候选 Tool。这样可以完全控制租户隔离、权限过滤、检索算法和排序策略。它与前面的预检索只有一个关键区别：预检索发生在主模型调用之前，而 Tool Search 是模型在任务推进过程中主动触发的能力发现。

**OpenAI 原生 Tool Search。** OpenAI 当前 Responses API 已把 `tool_search` 作为原生能力提供。使用时需要显式加入 `tool_search`，并把希望延迟加载的函数或 MCP 服务标记为 `defer_loading: true`。官方提供两种执行方式：**服务端托管搜索**由 OpenAI 在已声明的延迟 Tool中完成检索；**客户端执行搜索**由模型产生 `tool_search_call`，应用自行检索后返回 `tool_search_output`。后一种模式与自建 Tool Search 的运行机制非常接近，只是调用协议已经由模型服务商标准化。[16](#ref-16)

OpenAI 还支持用 **Namespace（能力分组）**组织一组 Tool。请求开始时模型先看到分组或 MCP 服务的名称和描述，真正需要其中某项能力时再通过 Tool Search 加载具体定义。这个设计本质上仍然是"延迟暴露 Tool Schema"，不要与 Manager Tool 混淆：Manager Tool 会真正改变模型调用的能力接口，而 Namespace 主要改变能力的组织与加载方式。[16](#ref-16)

**Codex 案例：BM25 检索与延迟暴露。**

OpenAI 当前 Codex 主仓库已经实现了这一模式。Codex 的 `tool_search` 会对应用与连接器的 Tool 搜索元数据执行 BM25 检索，再把匹配能力暴露给下一次模型调用。[9](#ref-9) 在实现层，`ToolSearchHandler` 只从工具注册表中收集标记为 `Deferred` 的 Tool，把每个 Tool的 `search_text` 构造成 BM25 检索文档，再执行 `search(query, limit)` 返回可加载的 Tool。[10](#ref-10)

把源码抽象成等价流程，可以理解为：

```python
# 等价伪代码，用于解释 Codex 的实现结构

deferred_tools = registry.find(exposure="deferred")
search_docs = [tool.search_text for tool in deferred_tools]
index = BM25(search_docs)


def tool_search(query: str, limit: int):
    matches = index.search(query, limit)
    return [deferred_tools[i].loadable_spec for i in matches]
```

Codex 对 MCP Tool的暴露也不是简单的"是否注册"二值状态。当前实现会根据 Tool Search 是否启用，把 MCP Tool 标记为 `Deferred`（延迟暴露）或 `Direct`（直接暴露）；超出特定暴露预算的能力还可以进入 `Hidden`（隐藏）状态。[11](#ref-11) 这里值得学习的不是某个 Rust 类型名，而是一个更一般的设计：**Tool 可以已经注册在工具注册表中，但不必立刻进入模型上下文。注册、可搜索、可见、可执行是四个可以分别控制的状态。**

**Claude Code 案例：常驻能力、延迟加载与 Tool Search。**

Claude Code 当前也把 Tool Search 作为大量 MCP Tool的默认扩展方式。官方文档说明，Tool Search 默认启用，MCP Tool Schema会延迟加载，模型在任务真正需要时通过 `ToolSearch` 发现相关能力；还可以使用 `ENABLE_TOOL_SEARCH=auto`，当 Tool Schema 占用的上下文较小时直接加载，否则延迟加载；对于少量必须长期可见的核心 MCP 服务或 Tool，可以使用 `alwaysLoad`。[12](#ref-12)

Anthropic 平台在协议层进一步提供了正则匹配和 BM25 两种 Tool Search。BM25 使用自然语言查询，搜索范围包括 Tool名称、描述、参数名和参数描述；匹配结果以 Tool 引用形式返回并展开成完整 Tool Schema。[4](#ref-4) 这说明 Tool Search 已经不只是"减少 Token"的优化，而是在成为大型Tool Registry的一种通用能力发现模式。

Codex 和 Claude Code 的实现细节不同，但共同模式非常清晰：

```mermaid
flowchart TD
    A["大型Tool Registry"] --> B["常驻 Tool"]
    A --> C["延迟加载 Tool"]
    B --> M["模型上下文"]
    C --> S["Tool Search"]
    S --> R["相关 Tool Schema"]
    R --> M
```

### 4.3.4 限制本轮模型可选择的 Tool

完成 Tool 预检索或 Tool Search 之后，模型请求仍然可以通过 `tool_choice`、Allowed Tools 等接口能力进一步限制本轮选择范围，例如禁止调用 Tool、要求至少调用一个 Tool，或者只允许在某个候选集合中选择。[2](#ref-2)

这类机制属于**模型请求侧的暴露控制**：它决定模型这一轮能够提出哪些调用，但不应被当作真正的安全授权。即使某个 Tool 已经出现在模型可见集合中，程序在真正执行时仍然必须重新检查身份、权限、资源范围和审批状态。权限问题统一放到 4.4 的 Tool执行中处理。

### 4.3.5 生产系统通常不是四选一，而是组合这些策略

成熟系统更常见的形态，是把不同机制叠在一起：少量高频核心 Tool 常驻；同一资源域里存在大量机械差异时使用 Manager Tool；对中等规模且任务差异明显的Tool Registry，在主模型调用前做 Tool 预检索；大量长尾 MCP Tool 和连接器 Tool 则通过 Tool Search 按需发现。最终进入模型请求的只是一组当前任务真正需要理解的 Tool Schema。

```mermaid
flowchart LR
    R["Tool Registry"] --> CORE["常驻 Tool"]
    R --> PRE["Tool 预检索<br>BM25、向量检索、混合检索"]
    R --> LONG["长尾 Tool"]
    CORE --> SET["候选 Tool集合"]
    PRE --> SET
    LONG --> TS["tool_search"]
    TS --> SET
    SET --> L["模型可见的 Tool集合"]
    L --> M["模型"]
```

例如一个 Coding Agent可以让 `read_file`、`search_code`、`git_diff` 这类高频只读能力常驻；把文件域大量分页、编码和底层操作收敛进 `file_manager`；把数据库、云资源、Jira、Slack 等长尾能力放入Tool Registry，通过 BM25、混合检索预召回或 `tool_search` 按需发现；生产发布、删除等高风险能力即使命中检索，也必须经过权限校验和人工确认才能进入可执行路径。

策略选择不应该只看 Tool数量。更重要的是看 **使用频率、任务跨度、Tool 之间的语义相似度、Schema 体积、风险边界和任务是否会在执行过程中改变方向**。少量且高频的 Tool 固定暴露最简单；大量机械性同域能力优先考虑 Manager Tool；大量语义不同但可通过当前任务预测的能力适合 Tool 预检索；长任务和长尾能力更适合 Tool Search。

**Tool Registry可以很大，但模型不应该每一轮都面对全部 Tool。Manager Tool 用来压缩不必要的能力差异；Tool 预检索用来提前召回候选能力；Tool Search 用来在任务执行过程中发现长尾能力。它们可以组合使用，而真正的权限与执行安全由下一节程序执行层负责。**

## 4.4 Tool执行：从 Tool Call 到可靠执行

Tool集合解决"这一轮模型能够看到哪些能力"，Tool执行则负责把模型提出的一次 Tool Call 变成真实、受控、可观测的程序动作。Tool Call 来自不确定的模型输出，而函数执行会进入确定性的业务系统，因此程序不能把模型生成的 `name` 和 `arguments` 直接转发给底层函数，而必须建立明确的执行边界：定位 Tool、解析和校验参数、检查业务前置条件、权限与审批状态，再处理超时、重试、并发、幂等、沙箱和审计等执行问题。

```mermaid
flowchart LR
    C["Tool Call"] --> L["定位 Tool"]
    L --> P["解析参数"]
    P --> S["Schema 校验"]
    S --> B["业务校验"]
    B --> A["权限与审批"]
    A --> E["执行函数"]
    E --> R["Tool结果"]
```

执行阶段的核心不是"调用函数"，而是判断**模型提出的这次调用是否合法、当前是否允许执行，以及如何让执行过程具备可恢复性和可观测性**。

### 4.4.1 从 Tool Call 定位真实 Tool

模型返回的 Tool Call 至少包含 Tool名称和参数。程序首先根据 Tool名称在当前已注册能力中找到对应 Tool 对象，再把模型生成的参数交给这个 Tool 自己的参数模型处理。4.2 中的 ToolBase 因此不仅负责生成 Schema，也承担了模型协议与真实 Python 函数之间的绑定关系。

```python

def resolve_tool(tool_call, tool_registry):
    tool = tool_registry.get(tool_call.name)
    if tool is None:
        raise LookupError(f"unknown tool: {tool_call.name}")

    arguments = tool.validate_arguments(tool_call.arguments)
    return tool, arguments
```

这里不应该再从自然语言中推断函数名，也不应该根据字符串动态 `eval` 或执行任意未注册函数。模型只能调用已经进入当前 Tool集合的能力，程序再通过显式映射找到真实函数。

### 4.4.2 参数校验：模型生成的参数不能直接执行

找到 Tool 之后，第一层校验是参数结构。即使模型接口支持严格的 Tool参数约束，程序仍然应该把模型返回的参数当成外部输入处理，而不是默认它一定符合函数签名。4.2 已经为每个 Tool 建立了 Pydantic 参数模型，因此定义阶段生成 Schema、执行阶段验证参数可以使用同一份契约。这样能避免"给模型看的 Schema"和"真正执行时的参数规则"逐渐漂移。参数校验至少要覆盖 JSON 解析、字段是否缺失、类型是否正确、枚举和范围约束，以及是否出现未声明字段。能够通过 Pydantic 确定的问题，应在进入业务函数前直接拦截，而不是把错误参数送到底层函数后再依赖异常兜底。

例如，模型生成了下面的调用参数：

```json
{
  "query": 123,
  "scope": "workspace"
}
```

如果 Tool 要求 `query` 必须是字符串，程序可以在执行前直接使用参数模型校验：

```python
from pydantic import ValidationError

try:
    arguments = tool.validate_arguments(raw_arguments)
except ValidationError as exc:
    return {
        "ok": False,
        "error": {
            "code": "INVALID_ARGUMENTS",
            "message": str(exc),
        },
    }
```

这一层仍然依赖 Tool Schema 中已经生成的参数Schema，而不是另外维护一份执行规则。以代码检索 Tool 为例，模型侧看到的定义可以保持为：

```json
{
  "name": "search_code",
  "description": "Search the current repository when the relevant file or symbol location is unknown. Use this for code discovery; do not use it to read a file whose path is already known.",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "Symbol name, code fragment, or semantic code query."
      },
      "scope": {
        "type": "string",
        "enum": ["repository", "directory"]
      }
    },
    "required": ["query", "scope"],
    "additionalProperties": false
  }
}
```

不同模型服务商支持的字段和 JSON Schema 子集存在差异，但方法一致：**能够用类型、`enum`、`required` 等结构表达的约束，不要只写在自然语言描述中。** 如果模型接口支持严格的 Tool参数约束，可以进一步提高参数结构的稳定性；程序仍然需要继续校验业务语义和权限。[6](#ref-6)

### 4.4.3 执行策略：参数校验之后还要结合运行上下文

参数通过 Schema 校验，只能说明它在结构上满足 Tool的参数约束，并不代表这次调用在当前业务上下文中允许执行。路径是否位于工作区、资源是否属于当前租户、仓库是否允许写入、用户是否具备权限、是否已经获得审批，这些都需要程序根据当前任务状态和执行环境继续判断。即使模型服务商提供严格的 Tool参数约束，也不能替代业务校验、授权和副作用控制。[6](#ref-6)

这里需要明确区分 **Tool参数** 和 **运行上下文**。Tool参数描述模型希望执行什么动作，例如 `delete_file(path="/repo/a.py")`；运行上下文描述这次调用发生在什么身份和资源环境中，例如当前用户、租户、工作区、当前任务的运行标识以及审批状态。Tool参数由模型生成，运行上下文由程序在执行时补充，不应该要求模型自己填写。

```python
from dataclasses import dataclass


@dataclass
class RuntimeContext:
    user_id: str
    tenant_id: str
    workspace_id: str
    run_id: str


def execute_tool(tool, arguments, context: RuntimeContext):
    tool.validate_arguments(arguments)
    check_business_rules(tool, arguments, context)
    authorize(tool, arguments, context)
    check_approval(tool, arguments, context)
    return tool.invoke(**arguments)
```

代码中的 `RuntimeContext` 只是示例类名，不代表统一标准。关键是把"模型生成的动作参数"和"程序掌握的执行环境"分开：**Tool 定义负责描述能力，执行策略负责判断这一次能力调用是否允许发生。**

一个生产级 Tool Call 至少需要经过下面这条链路：

```mermaid
flowchart LR
    C["Tool Call"] --> S["Schema 校验"]
    S --> B["业务校验"]
    B --> P["权限与审批"]
    P --> E["执行函数"]
    E --> T["超时 / 重试 / 幂等"]
    T --> N["整理执行结果"]
    N --> O["调用记录与审计"]
    O --> R["Tool结果"]
```

其中每一层解决的问题不同：

| 阶段 | 需要解决的问题 |
| --- | --- |
| Schema 校验 | 参数类型、必填字段、枚举和基本结构是否合法 |
| 业务校验 | 路径、资源 ID、状态转换、业务前置条件是否合法 |
| 权限与审批 | 当前用户、会话和任务是否有权执行；高风险动作是否需要确认 |
| 函数执行 | 真正调用 API、数据库、文件系统、Shell 或其他系统 |
| 超时、重试与幂等 | 失败后是否可以安全重试，重复调用是否会产生额外副作用 |
| 调用记录与审计 | 记录谁在什么上下文中调用了什么 Tool、参数、耗时和结果 |

权限不应只存在于 Prompt。模型可以被告知"删除前必须确认"，但真正执行删除时，程序仍必须校验审批状态。相同原则也适用于工作区路径、数据库租户、资源范围和外部写入。

### 4.4.4 执行失败：先判断谁能够恢复

Tool Call 参数不合法或执行失败后，首先应该判断**谁有能力恢复这个错误**，而不是统一抛成系统异常。错误处理的关键不是先给异常分类，而是先确定下一步决策权属于 Agent执行引擎、模型、用户还是系统。

```mermaid
flowchart TD
    E["Tool执行失败"] --> Q{"谁能够在不引入新风险的情况下恢复"}
    Q -->|参数不变即可恢复| R["程序自动重试"]
    Q -->|需要改参数 / 换 Tool / 改步骤| L["错误结果返回 LLM"]
    Q -->|缺少授权 / 信息| U["请求用户介入"]
    Q -->|内部故障 / 安全拒绝| S["终止或降级"]
```

例如上游服务一次超时，如果参数和调用目的都不需要改变，可以由程序按照既定的重试策略再次调用；如果 `read_file` 返回路径不存在，真正的恢复动作可能是让模型搜索正确路径；如果删除操作缺少审批，则不应该自动重试或让模型绕过限制，而应等待授权。

| 错误类型 | 优先处理者 | 典型处理 |
| --- | --- | --- |
| Schema 或参数不合法 | 模型 | 把结构化错误返回模型，允许模型修正参数后重新调用 |
| 资源不存在、前置条件不满足、业务冲突 | 模型 | 让模型更换参数、先调用其他 Tool，或重新规划 |
| 超时、限流、临时网络或上游故障 | 程序 | 在满足幂等和重试策略时先自动重试并逐步延长等待时间；多次失败后再反馈模型 |
| 缺少授权、审批或用户输入 | 用户 | 把状态反馈给模型，由模型向用户请求授权或补充信息 |
| Tool 实现缺陷、执行状态损坏、安全策略拒绝 | 系统 | 记录调用信息，停止、降级或返回经过清洗的不可用状态；不让模型无限重试 |

Anthropic 的客户端 Tool 协议明确允许通过 `tool_result` 的 `is_error: true` 把 Tool执行错误返回模型，这说明"Tool Call 失败"本身可以成为下一轮推理的观察结果，而不是必然终止整个 Agent。[7](#ref-7)

**程序自动重试和模型重新决策不是一回事。** 参数不变即可恢复的瞬时故障优先由程序自动处理；需要修改参数、更换 Tool 或调整步骤的失败，应把错误反馈给模型重新决策。

### 4.4.5 并行 Tool Call：模型能并行提出，不代表程序应无条件并发执行

OpenAI Responses API 提供 `parallel_tool_calls`，Gemini 也支持一轮产生多个并行 Function Call。[2](#ref-2) [8](#ref-8)

但并行能力只是调用协议能力，程序仍需要判断这些动作是否真的可以并发。**模型一次生成多个工具调用，只是在表达这一轮希望执行多个动作，并不等于程序应该直接把它们全部并发提交。**

首先要判断依赖关系。多个独立只读查询通常可以并行；如果后一个调用需要前一个结果才能构造参数，就必须串行。其次要判断副作用：修改同一文件、同一数据库记录或同一外部资源的多个写操作，需要顺序、锁或冲突检测；不具备幂等性的副作用操作也不能仅因为模型一次返回多个调用就直接并发执行。

工具执行器还需要控制实际并发度。模型一次返回 20 个独立查询，并不意味着下游服务能够同时承受 20 个请求；实际并发数量仍应受连接池、限流和资源配额约束。

最后还要处理 **部分失败**。例如一轮并行执行 5 个 Tool，其中 4 个成功、1 个失败，通常不应丢弃已经得到的 4 个结果。更合理的做法是保留每次工具调用与结果的对应关系，把成功结果和失败信息一起返回模型，让下一轮判断失败项是否需要重试、修改参数或放弃。

因此，并发策略属于程序执行逻辑，而不是模型工具调用能力的直接映射：**模型决定希望做哪些动作，程序决定这些动作以什么顺序、并发度和失败语义真正执行。**

## 4.5 Tool结果：把执行结果变成下一轮观察信息

Tool执行得到原始结果后，程序还需要把它整理成下一轮模型能够正确理解和继续使用的观察信息。4.4.4 已经解决了"执行失败后由谁负责恢复"，本节只讨论**结果本身应该如何组织、裁剪和回传**。这里关注的是数据如何进入下一轮模型上下文，而不是错误发生后由谁处理。

```mermaid
flowchart LR
    A["原始执行结果"] --> F["过滤无关与敏感信息"]
    F --> S["结构化整理"]
    S --> C["裁剪 / 分页 / 引用"]
    C --> O["Tool结果"]
    O --> M["进入下一轮模型上下文"]
```

一个对人类调试方便但充满日志、堆栈和无关字段的返回值，可能会直接降低后续决策质量并消耗大量上下文。

因此 Tool结果应优先保留：

- 当前动作是否成功；
- 下一步决策真正需要的数据；
- 如果执行失败，保留模型继续判断所需的简洁错误信息；
- 必要的资源标识或任务产物引用；
- 少量用于追踪的信息。

应用内部可以定义统一结果协议。对于需要模型重新决策的错误，结果里最重要的不只是 `retryable`，还要表达**错误是什么，以及期望由谁恢复**。例如参数在业务校验阶段失败：

```json
{
  "ok": false,
  "data": null,
  "error": {
    "code": "INVALID_ARGUMENTS",
    "message": "branch 'feat/foo' does not exist",
    "hint": "Choose an existing branch or list branches first."
  },
  "meta": {
    "tool": "git_diff",
    "call_id": "call_123"
  }
}
```

这不是模型厂商要求的统一格式，而是一种程序侧的工程约定。其价值在于把"异常字符串"转换成模型和程序都能理解的观察信息。不同模型服务商的回传协议不同：Anthropic 的客户端工具调用协议使用 `tool_result`，并可设置 `is_error: true`；Gemini 使用 `function_result`，并通过 `call_id` 与原始函数调用关联。协议形式不同，但共同点都是把执行结果重新送回模型继续推理。[7](#ref-7) [8](#ref-8)

如果执行失败并需要把错误结果交回模型，4.4.4 已经决定由谁负责恢复；这里更重要的是**怎样表达这份失败结果**。返回给模型的错误信息应尽量包含简洁原因、必要的错误标识、相关资源信息，以及是否还有可继续获取的信息，避免直接透传异常堆栈或大量内部诊断内容。

对于很大的结果，不应该默认把完整内容返回模型。代码检索、命令行输出、数据库查询等结果都可以先做过滤、裁剪、分页，或者持久化为任务产物，再把当前决策需要的信息和引用返回模型。**Tool结果本身也是下一轮模型输入的一部分**：程序不只负责"把结果返回去"，还要控制结果的结构、大小、敏感信息和可继续探索的方式。

这里仍然遵循前面的同一个原则：**系统能够访问的数据，不等于模型当前应该看到的数据。**Tool Registry可以注册很多Tool，但一轮模型调用只暴露相关能力；同样，代码索引可以命中成百上千处内容，一次`search_code()`也只应该返回当前判断真正需要的那部分证据。

### 4.5.1 继续扩展`search_code()`：让大结果可以分页和继续探索

4.1中的最小`search_code(query)`直接返回全部命中，只适合结果很少的教学场景。一旦代码仓库变大，同一个类名、配置名或关键词可能命中几十甚至上百个文件。如果Tool把全部结果一次性塞回模型，上下文会迅速膨胀，而且模型无法知道自己看到的是完整结果，还是某一层已经悄悄截断后的局部结果。

更稳定的做法，是让Tool输入本身就支持限制检索范围和分页：

```python
def search_code(
    query: str,
    path: str | None = None,
    limit: int = 20,
    cursor: str | None = None,
    context_lines: int = 3,
) -> dict:
    ...
```

这里的`path`、`limit`和`cursor`不是为了增加参数复杂度，而是让Agent能够逐步缩小证据范围：先定位相关文件，再在需要时继续读取下一页，而不是要求一次Tool Call返回整个代码索引。

返回结果也不应该只是一段拼接后的长字符串，而应该显式表达"一共命中了多少、当前返回多少、结果是否完整，以及怎样继续读取"：

```json
{
  "ok": true,
  "query": "ToolBase",
  "matched": 37,
  "returned": 10,
  "truncated": true,
  "matches": [
    {
      "path": "src/tools/base.py",
      "line_start": 12,
      "line_end": 28,
      "snippet": "class ToolBase: ..."
    }
  ],
  "next_cursor": "eyJvZmZzZXQiOjEwfQ=="
}
```

其中`matched`、`returned`和`truncated`很重要。裁剪本身没有问题，**无声截断才有问题**。如果程序只做`matches[:10]`却不告诉模型还有27条结果，模型很可能把局部证据误认为完整检索结果。`next_cursor`则把"大结果"变成一个可以继续探索的对象：当前证据不足时，模型可以读取下一页，而不是从头重新搜索或一次性加载全部内容。

代码检索还应该返回命中位置附近的有限上下文。只返回`ToolBase`这个符号所在的一行，往往不足以理解它的父类、方法和关键字段；但直接把整个文件返回模型又会重新造成上下文膨胀。`context_lines`或等价机制可以返回命中点前后的少量代码，让模型先完成定位，再通过`read_file`等Tool读取真正需要的完整片段。

如果原始结果仍然很大，例如一个宽泛查询命中数千处代码，可以把完整结果持久化为任务产物，只把当前窗口和引用返回模型：

```json
{
  "matched": 2841,
  "returned": 20,
  "truncated": true,
  "artifact_ref": "code-search://run-123/tool-query-001",
  "next_cursor": "...",
  "matches": ["..."]
}
```

这样完整证据仍然存在，但不会默认占据模型上下文；模型后续可以通过`artifact_ref`继续过滤、分页或读取具体片段。这个做法也可以迁移到命令行输出、日志和数据库查询：**保留可验证的完整证据，同时只把当前决策需要的信息组织成有限、结构化、可继续读取的Tool结果。**

## 4.6 Tool 评测：验证整条能力链路

Tool 工程不能只靠"看起来能调用"来判断质量。一次最终任务失败，可能来自 Tool Schema 描述不清、正确 Tool 没有进入本轮候选集合、模型选错 Tool、参数无效、程序执行失败，或者 Tool结果没有提供足够信息让模型恢复。因此评测必须沿着整条链路拆解，而不是只统计最终答案是否正确。

```mermaid
flowchart LR
    D["Tool Schema"] --> S["Tool 召回"]
    S --> C["Tool选择"]
    C --> A["参数生成"]
    A --> E["程序执行"]
    E --> R["Tool结果"]
    R --> V["错误恢复"]
    V --> T["Task Success"]
```

| 评测层 | 核心问题 | 典型指标 |
| --- | --- | --- |
| Tool Schema | 模型是否能正确理解能力及参数 | Schema 遵循率、参数有效率、歧义用例错误率 |
| Tool 召回 | 正确 Tool是否进入候选集合 | Recall@K、Tool Schema 占用的 Token、候选 Tool数量 |
| Tool选择 | 正确 Tool 已可见时模型是否选对 | Tool选择准确率、错误 Tool选择率、重复探索次数 |
| Tool执行 | 调用是否可靠、安全地执行 | 执行成功率、耗时、重试率、未授权执行率 |
| 错误恢复 | Tool 出错后能否继续完成任务 | 错误恢复率、平均额外 Tool 调用次数 |
| 端到端任务 | 整条链路是否真正完成任务 | 任务成功率、成功任务平均 Tool 调用次数、成功任务成本 |

这些指标之间有明确的因果关系。尤其在动态 Tool 召回场景中，必须先看 **Recall@K**：如果正确 Tool 根本没有被召回，后续 Tool选择准确率再高也没有意义。只有在正确 Tool 已经进入模型可见集合的前提下，才能把"选错 Tool"归因到模型选择本身。

评测集也应该保存中间期望，而不只保存最终答案。例如一条 Tool 评测用例可以包含 `task`、`current_subtask`、`expected_tools`、`forbidden_tools`、`expected_argument_constraints`、`expected_result_type` 和 `expected_recovery`。这样才能定位失败到底发生在 Tool 召回、Tool选择、参数生成、程序执行还是错误恢复。

到这里，应用内部的 Tool 生命周期已经闭环：程序能力被组织成 Tool，通过 Function Calling 进入模型决策，再由程序可靠执行，并把执行结果返回模型继续判断。下一章 MCP 解决的不是替代这套机制，而是当这些能力来自外部进程、应用或组织时，如何标准化地发现、描述和调用它们。

### 参考资料

1. <a id="ref-1"></a>[OpenAI — Function Calling](https://developers.openai.com/api/docs/guides/function-calling)
2. <a id="ref-2"></a>[OpenAI — Responses API / Tools](https://platform.openai.com/docs/api-reference/responses-streaming/response/web_search_call?lang=curl)
3. <a id="ref-3"></a>[Anthropic — How tool use works](https://platform.claude.com/docs/en/agents-and-tools/tool-use/how-tool-use-works)
4. <a id="ref-4"></a>[Anthropic — Tool search tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)
5. <a id="ref-5"></a>[Anthropic — Define tools](https://platform.claude.com/docs/en/agents-and-tools/tool-use/define-tools)
6. <a id="ref-6"></a>[Anthropic — Strict tool use](https://platform.claude.com/docs/en/agents-and-tools/tool-use/strict-tool-use)
7. <a id="ref-7"></a>[Anthropic — Handle tool calls](https://platform.claude.com/docs/en/agents-and-tools/tool-use/handle-tool-calls)
8. <a id="ref-8"></a>[Google — Gemini Function Calling](https://ai.google.dev/gemini-api/docs/function-calling)
9. <a id="ref-9"></a>[OpenAI Codex — tool_search Description](https://github.com/openai/codex/blob/main/codex-rs/core/templates/search_tool/tool_description.md)
10. <a id="ref-10"></a>[OpenAI Codex — ToolSearchHandler](https://github.com/openai/codex/blob/main/codex-rs/core/src/tools/handlers/tool_search.rs)
11. <a id="ref-11"></a>[OpenAI Codex — MCP Tool Exposure](https://github.com/openai/codex/blob/main/codex-rs/core/src/mcp_tool_exposure.rs)
12. <a id="ref-12"></a>[Claude Code — MCP Tool Search](https://code.claude.com/docs/en/mcp)
13. <a id="ref-13"></a>[Pydantic — Models / Dynamic model creation](https://pydantic.dev/docs/validation/latest/concepts/models/)
14. <a id="ref-14"></a>[Pydantic — JSON Schema](https://pydantic.dev/docs/validation/latest/concepts/json_schema/)
15. <a id="ref-15"></a>[Python — inspect](https://docs.python.org/3/library/inspect.html)
16. <a id="ref-16"></a>[OpenAI — Tool Search](https://developers.openai.com/api/docs/guides/tools-tool-search)

---
