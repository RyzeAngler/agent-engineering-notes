# 第三章｜Tool：从调用机制到能力系统

模型能够判断下一步，并不意味着它能直接读取文件、查询数据库或修改外部系统。Tool把程序能力描述成模型可以选择的接口，Agent执行系统再把模型提出的Tool调用转换成经过校验的真实执行。一项能力进入Agent以后，会经过定义、注册、筛选、暴露、调用、校验、执行和结果返回。能力开发者生产Tool说明，模型服务适配器把说明放入本轮模型请求；模型生成Tool调用，Tool执行器消费名称和参数；业务函数生产执行结果；结果转换器把它变成统一`ToolResult`，再由模型服务适配器放回下一轮Context。

```mermaid
flowchart TB
    A["定义并注册Tool"] --> B["筛选本轮允许集合"]
    B --> C["转换为模型可见说明"]
    C --> D["模型提出Tool调用"]
    D --> E["校验并执行"]
    E --> F["生成统一ToolResult"]
    F --> G["进入下一轮模型请求"]
```

Tool数量增加以后，还需要解决模型应该看到哪些能力、如何检索能力、同名能力怎样处理，以及本地函数和MCP Tool怎样进入同一执行链。本章沿这条真实链路展开，不把Tool调用机制、能力目录和执行策略混成一个对象。

## 3.1 Tool调用机制只是行动协议

没有原生Tool调用机制时，应用常要求模型输出一段JSON，再自行解析函数名和参数。原生Tool调用机制把Tool定义、Tool调用请求和Tool执行结果纳入模型协议，减少了对文本格式的猜测。一次完整调用包含两轮或更多模型交互：

```mermaid
sequenceDiagram
    participant R as Agent执行系统
    participant M as 模型
    participant T as Tool
    R->>M: 消息与Tools数据结构约束
    M-->>R: Tool调用请求
    R->>R: 校验权限、数据结构约束与策略
    R->>T: 执行Tool
    T-->>R: Tool执行结果
    R->>M: 原消息与Tool执行结果
    M-->>R: 继续判断或最终回答
```

模型拥有的是“提出调用请求”的能力，不是Tool本身的执行权限。Tool调用请求中的名称和参数仍然是不可信输入。Tool执行器只有在完成允许集合检查、参数校验、权限判断和必要审批后，才能调用真实实现。

### 3.1.1 一次完整Tool调用机制

下面用`search_code`展示完整链路。示例基于OpenAI兼容聊天补全接口协议，Agent执行系统需要安装对应开发工具包并配置接口地址和密钥；重点是消息协议，不是绑定某个模型服务。

```python
import json
from openai import OpenAI

client = OpenAI()

TOOLS = [{
    "type": "function",
    "function": {
        "name": "search_code",
        "description": (
            "Search the current repository index. "
            "Use it when the answer depends on code not already in context."
        ),
        "parameters": {
            "type": "object",
            "properties": {
                "query": {
                    "type": "string",
                    "description": "Symbol, behavior, error, or code pattern to search",
                },
                "limit": {
                    "type": "integer",
                    "minimum": 1,
                    "maximum": 20,
                    "default": 10,
                },
            },
            "required": ["query", "limit"],
            "additionalProperties": False,
        },
        "strict": True,
    },
}]


def search_code(query: str, limit: int) -> dict:
    # 真实实现应查询当前repo_url和branch对应的代码索引。
    return {
        "matches": [
            {"path": "src/tools.py", "line": 42, "snippet": "class ToolRegistry:"},
        ][:limit],
        "query": query,
    }


messages = [{
    "role": "user",
    "content": "Tool注册表在哪里实现？请根据仓库代码回答。",
}]

first = client.chat.completions.create(
    model="gpt-5.6",
    messages=messages,
    tools=TOOLS,
)

assistant_message = first.choices[0].message
messages.append(assistant_message)

for call in assistant_message.tool_calls or []:
    if call.function.name != "search_code":
        raise ValueError(f"Unexpected tool: {call.function.name}")

    arguments = json.loads(call.function.arguments)
    result = search_code(**arguments)

    messages.append({
        "role": "tool",
        "tool_call_id": call.id,
        "content": json.dumps(result, ensure_ascii=False),
    })

second = client.chat.completions.create(
    model="gpt-5.6",
    messages=messages,
    tools=TOOLS,
)

print(second.choices[0].message.content)
```

这里有三个不能省略的协议细节。第一，第一次模型返回的完整消息需要进入后续消息，不能只保留Tool名称；第二，Tool执行结果必须通过`tool_call_id`与原调用关联；第三，第二次响应仍可能继续返回Tool调用请求，因此真实Agent执行系统需要循环，而不是固定只调用两次。如果使用带独立推理信息项的协议，还要按目标模型服务的要求保留这些响应项。把第一次响应压成“模型调用了search_code”可能破坏下一轮协议连续性。

## 3.2 从普通函数到模型可以调用的Tool

先从一个普通函数开始。下面的函数可以查询代码索引，但它还不是模型可以调用的Tool：

```python
async def search_code(query: str, limit: int = 10) -> dict:
    return await code_index.search(query=query, limit=limit)
```

问题不在于函数不能执行，而在于模型看不到Python函数对象。模型不知道系统中存在`search_code`，不知道它适用于什么任务，也不知道参数名称、类型和取值范围。要让模型能够提出调用请求，应用必须先提供一份模型可读的能力说明；要让Agent执行系统能够执行这个请求，程序还必须保存名称与真实函数之间的绑定。因此，这里需要区分两个对象，而不是把模型说明、执行函数和所有运行策略塞进一个大而全的数据类。

| 对象 | 包含内容 | 由谁使用 |
| --- | --- | --- |
| Tool说明 | 名称、用途说明和输入数据结构约束 | 发送给模型，帮助模型选择Tool并生成参数 |
| Tool注册项 | Tool说明和真实执行函数 | 保存在Agent执行系统中，用于定位并执行函数 |

这种拆分不是协议规定，而是本文采用的Agent执行系统实现。它解决的真实问题是：模型可见信息与程序执行信息具有不同的安全边界。执行函数、连接对象、凭证、超时配置和权限策略都不应进入模型请求。

### 3.2.1 定义模型可见的Tool说明

先定义最小的Tool说明：

```python
from dataclasses import dataclass
from typing import Any


@dataclass(frozen=True)
class ToolSpec:
    name: str
    description: str
    input_schema: dict[str, Any]
```

模型生成Tool调用请求时需要稳定的`name`；模型判断什么时候使用它时需要`description`；模型生成参数时需要`input_schema`。如果Agent执行系统确实会校验结构化输出，可以再增加`output_schema`；如果系统没有这项机制，就不应为了让数据类显得完整而提前加入。`description`不是给Python开发者看的函数注释，而是模型选择能力时使用的判断依据。它应该说明Tool解决什么问题、何时使用以及关键限制。参数的具体类型、枚举、范围和必填关系放在JSON数据结构约束中，不要全部重复堆进描述。

### 3.2.2 将Tool说明与执行函数绑定

Agent执行系统还需要保存真实执行入口：

```python
from typing import Awaitable, Callable


ToolHandler = Callable[[dict[str, Any]], Awaitable["ToolResult"]]


@dataclass(frozen=True)
class ToolRegistration:
    spec: ToolSpec
    handler: ToolHandler
```

这里没有默认加入`source`、`required_permissions`、`timeout_seconds`或`side_effect`。这些信息可能对某些Agent执行系统有用，但不是每个Tool注册项都必然需要。权限应由权限系统判断，超时可以由执行器统一配置，Tool来源也可以由不同注册表或执行适配器维护。只有后续实现真的需要某个字段，并能说清楚由谁生成、由谁读取和缺少它会导致什么问题时，才应扩展注册模型。模型只接收`ToolSpec`转换出的协议字段，Agent执行系统保存完整`ToolRegistration`。本地Tool的执行函数直接调用业务函数；MCP Tool的执行函数通过MCP客户端调用远端服务端。两者从这一层开始使用相同的注册和执行接口。

### 3.2.3 Tool注册表连接能力目录与执行入口

当Agent只有一两个Tools时，代码可以直接持有函数引用；能力增加以后，模型请求、权限过滤、能力检索和实际执行都需要用同一个稳定标识指向同一项能力。Tool注册表因此不是简单的函数字典，而是Agent内部的能力目录：它保存`ToolRegistration`，再分别取得模型可见的`ToolSpec`、能力检索使用的轻量说明，以及Agent执行系统调用的执行函数。

| 职责 | 注册表需要保证什么 | 不应由注册表决定什么 |
| --- | --- | --- |
| 注册与重名处理 | Tool名称在当前命名空间内唯一，来源能够追溯 | 不能因为注册成功就自动获得调用权限 |
| 生成模型数据结构约束 | 只为本轮允许集合生成名称、描述和输入数据结构约束 | 不把执行函数、凭证或内部策略暴露给模型 |
| 执行定位 | 把模型返回的名称解析到同一份定义和真实执行函数 | 不替代参数校验、权限、审批与沙箱 |
| 目录演进 | 能够比较同一来源的新旧目录，识别新增、变化和删除的Tool | 不静默覆盖同名但语义不同的能力 |

最小注册表先完成三个可以验证的职责：注册时拒绝同名覆盖、执行时按名称取得注册项、构建模型请求时导出允许使用的Tool说明。它不需要在第一版同时承担版本、权限和缓存管理。下面的`openai_tools()`只负责演示如何把内部`ToolSpec`转换成OpenAI兼容的Tools定义格式。Anthropic或其他模型服务应由各自的模型服务适配器转换，不能把OpenAI请求结构当成Agent执行系统内部标准：

```python
class ToolRegistry:
    def __init__(self):
        self._tools: dict[str, ToolRegistration] = {}

    def register(self, registration: ToolRegistration) -> None:
        name = registration.spec.name
        if name in self._tools:
            raise ValueError(f"Tool名称重复：{name}")
        self._tools[name] = registration

    def require(self, name: str) -> ToolRegistration:
        try:
            return self._tools[name]
        except KeyError as exc:
            raise ToolNotFoundError(f"未知Tool：{name}") from exc

    def specs(self, allowed_names: set[str]) -> list[ToolSpec]:
        unknown = allowed_names - self._tools.keys()
        if unknown:
            raise ToolNotFoundError(
                f"允许集合中存在尚未注册的Tool：{sorted(unknown)}"
            )

        return [
            registration.spec
            for name, registration in self._tools.items()
            if name in allowed_names
        ]

    def openai_tools(self, allowed_names: set[str]) -> list[dict]:
        return [
            {
                "type": "function",
                "function": {
                    "name": spec.name,
                    "description": spec.description,
                    "parameters": spec.input_schema,
                    "strict": True,
                },
            }
            for spec in self.specs(allowed_names)
        ]
```

构建模型请求时，Agent执行系统先根据Agent配置、当前身份和任务场景确定本轮允许使用的Tool名称，再从注册表取得对应的`ToolSpec`，交给模型服务适配器转换成模型服务要求的Tool定义。模型返回Tool调用请求后，Tool执行器使用同一名称通过`require()`取得对应的`ToolRegistration`，完成参数校验、权限与策略检查，最后调用其中的执行函数。这样，模型看到的Tool名称始终与程序实际执行的函数保持一致。这条往返链路也为后面的Tool检索、MCP来源路由和数据结构约束更新提供了统一落点。Tool注册表只负责保存注册项、检查名称冲突并完成查找，不负责本轮授权，也不直接执行Tool；授权系统和Tool执行器会在后续阶段完成各自职责。

### 3.2.4 Tool描述要支持选择，而不只是介绍功能

Tool描述不是普通接口文档。它首先要帮助模型判断“什么时候应该选择”，其次才是“参数应该怎样生成”。名称需要稳定且可区分，用途说明适用条件和边界，输入数据结构约束使用明确类型、枚举和含义清楚的字段。如果两个Tools的描述几乎相同，模型误选往往不是推理能力不足，而是模型看到的Tool定义没有拉开差异。此时应该重新拆分、合并或参数化Tool，而不是只在Prompt中增加一句“请谨慎选择”。这也自然引出下一节的问题：Agent可以注册许多Tools，但没有必要在每一轮把它们全部交给模型。

## 3.3 怎样逐步缩小本轮可用的Tool集合

Tool注册表保存Agent系统能够定位的能力，但其中的全部Tools不能直接等同于一次模型请求中的`tools`字段。两者之间还隔着Agent配置、当前身份、运行环境、任务阶段和本轮选择。要把“系统存在这项能力”“当前任务有权使用”和“本轮模型能够调用”分开，需要区分四个逻辑集合。

| 集合 | 主要负责方 | 回答的问题 | 典型内容 |
| --- | --- | --- | --- |
| 已注册Tool集合 | 平台或Tool注册表 | 系统能够发现和定位哪些能力 | 本地函数、内置Tools、MCP Tools及其来源和数据结构约束 |
| Agent配置的Tool集合 | Agent定义与配置 | 这个Agent长期被允许使用哪些能力 | 代码Agent使用文件、Git和Shell，研究Agent使用搜索与文档读取 |
| 当前运行可用的Tool集合 | Agent执行系统、身份与策略 | 当前任务执行实际具备哪些能力 | 通过当前用户权限、环境依赖、连接状态和任务策略检查的Tools |
| 本轮向模型提供的Tool集合 | Agent执行系统或Tools选择器 | 本次模型调用真正看到哪些Tools数据结构约束 | 与当前目标、阶段和Context相关的候选Tools |

这里的四层是职责上的区分，不要求每个系统都创建四张表或四个持久化对象。小型Agent可以在内存中连续完成过滤，大型平台可以分别维护目录、Agent配置和租户授权；无论实现怎样变化，都应保住下面的包含关系：

```mermaid
flowchart TB
    A["已注册Tool集合<br>系统能够定位"] --> B["Agent配置的Tool集合<br>Agent长期配置"]
    B --> C["当前运行可用的Tool集合<br>本次运行可用"]
    C --> D["本轮向模型提供的Tool集合<br>本轮发送给模型"]
```

已注册Tool集合只表示能力已经进入目录，不代表任何Agent都可以调用。Agent配置的Tool集合描述Agent的长期能力边界，但当前用户可能没有其中某项权限，MCP服务端也可能处于不可用状态，因此Agent执行系统还要在任务开始执行或能力状态变化时，重新计算当前可用的Tool集合。本轮模型调用通常只需要其中一个更小的子集，Agent执行系统再根据当前目标、执行阶段和能力检索结果生成本轮向模型提供的Tool集合。

### 3.3.1 本轮能力集合可以变化，但授权边界不能被绕过

本轮向模型提供的Tool集合不是在整个任务执行期间固定不变的列表。编码Agent在分析阶段可能只看到读取和搜索能力，确认修改方案后再暴露写入与测试能力；模型也可能通过Tools检索发现新的候选能力。此时系统需要先确认新Tool仍属于Agent配置的Tool集合，并重新执行当前身份、策略和环境检查，之后才能把它加入下一次模型请求。Tools检索负责发现，不能自行扩大授权范围。已经调用过的Tool即使出现在历史消息中，也不代表它在当前轮仍然可用。权限被撤销、审批状态变化、服务端断开或任务进入新的阶段时，本轮向模型提供的Tool集合都可能缩小。历史Tool调用请求和Tool执行结果继续作为执行事实保留，但新的调用必须服从当前能力快照。

### 3.3.2 模型选择以后，Tool执行器仍需再次校验

正常情况下，模型只能从本次请求提供的Tools数据结构约束中选择；真实系统仍不能因此跳过执行校验。模型可能生成不存在的名称，流式事件可能来自过期请求，并行执行期间权限或连接状态也可能变化。Tool执行器收到Tool调用请求后至少需要确认：

- Tool名称存在于产生该响应时的本轮向模型提供的Tool集合；
- Tool仍然属于当前运行可用的Tool集合；
- Tool注册表能够把名称解析到明确的`ToolRegistration`；
- 参数、权限、策略、审批和执行环境仍然满足要求。

因此，本轮向模型提供的Tool集合既是本轮模型可以调用的Tool集合，也记录了这次模型调用开始时的授权状态；真正执行仍由Agent执行系统根据最新状态作最终判断。后面的管理型Tools和Tool检索正是在这条边界内解决两个不同问题：3.4调整模型直接看到的Tool粒度，3.5决定当前任务应该从可用集合中选择哪些Tools。

## 3.4 管理型Tools：减少模型直接看到的Tools

在实际Agent开发工具包中，文件、Git、Shell和路由能力很容易拆成几十个细粒度Tools。全部暴露虽然忠实反映底层函数，却会让模型面对大量相似名称。管理型Tools把同一类能力中的多个操作合并到一个入口，例如：

```plain text
file_manager(action, path, query, content)
git_manager(action, repository, ref)
shell_manager(action, command, timeout)
```

模型先选择能力域，再通过`action`选择具体操作。这样可以显著减少Tools数据结构约束数量，但代价是单个数据结构约束更复杂，参数之间可能存在条件依赖。管理型Tools内部必须继续使用确定性路由，也就是由普通程序根据`action`等明确字段映射到唯一执行函数，不能再调用一个模型决定真实函数，否则只是把Tool选择问题隐藏到下一层。是否采用管理型Tools取决于操作之间是否共享清楚的领域语义。如果几个动作权限、失败模式和参数完全不同，强行合并会得到一个难以理解的万能Tool。合并的目标是降低模型选择复杂度，不是追求Tool数量越少越好。

### 3.4.1 工程案例：把约50个Tools合并为管理型Tools

在早期开发编码Agent中，文件、Git、Shell和路由操作曾经分别暴露为几十个Tools，例如`read_file`、`write_file`、`search_files`、`git_diff`、`git_status`、`run_command`和`route_to_worker`。功能上没有问题，模型却需要反复在名称相近的Tools之间选择，Prompt和Tools数据结构约束也持续增长。后来将它们按能力类别合并为：

```plain text
file_manager
git_manager
shell_manager
route_manager
```

例如`file_manager`的数据结构约束不直接暴露底层函数，而是先暴露稳定动作：

```json
{
  "name": "file_manager",
  "description": "Read, search, create, or update files in the current workspace.",
  "parameters": {
    "type": "object",
    "properties": {
      "action": {
        "type": "string",
        "enum": ["read", "search", "write", "patch"]
      },
      "path": {"type": ["string", "null"]},
      "query": {"type": ["string", "null"]},
      "content": {"type": ["string", "null"]}
    },
    "required": ["action", "path", "query", "content"],
    "additionalProperties": false
  }
}
```

管理型Tools内部使用普通字典完成确定性分派，相同`action`始终进入同一个执行函数：

```python
async def file_manager(action: str, **kwargs):
    handlers = {
        "read": read_file,
        "search": search_files,
        "write": write_file,
        "patch": apply_patch,
    }
    try:
        handler = handlers[action]
    except KeyError as exc:
        raise ValueError(f"Unsupported file action: {action}") from exc
    return await handler(**kwargs)
```

这次调整减少了模型直接面对的能力数量，但没有让一个管理入口包办所有事情。文件、Git和Shell仍然分开，因为它们的参数语义、权限和失败恢复不同。管理型Tools适合合并同一领域中的密集操作，不适合制造一个`execute_anything`。还需要注意条件参数。简单的平铺字段定义无法准确表达“`action=read`时`path`必填、`action=search`时`query`必填”，但JSON数据结构约束本身可以通过`oneOf`、`if/then/else`等结构描述这些分支。模型接口或服务提供方未完整支持复杂数据结构约束时，Agent执行系统仍需进行第二层业务校验；不能因为顶层字段类型合法，就假设参数组合有效。

## 3.5 Tool检索以后，怎样让能力真正可调用

Tool检索不止是“找到相关能力”。检索Tool的名称、描述等轻量信息只能得到候选能力；模型要产生标准Tool调用请求，还需要完整的Tools数据结构约束进入当前可调用集合。检索发生在模型调用前还是Agent执行循环内部，以及模型服务是否支持原生动态Tool加载，会直接改变后续请求结构。

### 3.5.1 调用前预检索直接构建本轮Tools

如果Agent执行系统在调用模型以前已经能根据用户请求、任务类型或当前状态判断需要哪些能力，可以先检索Tool的名称和描述，再从注册表加载完整定义，最后生成本轮`tools`字段：

```mermaid
flowchart LR
    A["当前任务与状态"] --> B["检索Tool名称与描述"]
    B --> C["权限与策略过滤"]
    C --> D["注册表加载完整数据结构约束"]
    D --> E["组装本轮tools字段"]
    E --> F["调用模型"]
```

这条路径中没有`tool_search_call`和Tools检索结果，因为搜索发生在模型调用之前。它只是Context构建器或Tools选择器构建本轮向模型提供的Tool集合的内部步骤。适合路由信息已经足够清楚、希望只进行一次模型调用的任务。

### 3.5.2 Agent执行循环内搜索需要同时处理反馈与能力加载

另一类任务只有在模型完成若干轮判断后，才知道还缺少哪种能力。Agent执行系统可以把`tool_search`作为一个可调用Tool：模型先生成Tools检索调用，程序完成检索与授权检查，再继续下一轮模型调用。对于只支持普通Tool调用机制的接口，下一轮通常需要同时完成两件事：

1. 在消息历史中保留Tools检索调用及其执行结果，说明刚才搜索了什么、选中了哪些Tools；
2. 把选中Tool的完整数据结构约束加入下一轮请求的`tools`字段，使它真正成为可调用能力。

```mermaid
sequenceDiagram
    participant M as 模型
    participant R as Agent执行系统
    participant G as Tool注册表
    R->>M: 第一次请求<br>tools包含tool_search
    M-->>R: tool_search_call
    R->>G: 检索、授权并加载数据结构约束
    G-->>R: Tool摘要与完整定义
    R->>M: 第二次请求<br>检索结果 + 新tools集合
    M-->>R: 目标Tool调用请求
```

Tools检索结果与`tools`字段承担不同职责。执行结果是上一项动作的反馈，可以只包含查询、命中的Tool名称和加载状态；`tools`字段中的数据结构约束才定义下一轮模型能够产生哪些标准Tool调用请求。若只把数据结构约束序列化成普通文本结果，模型虽然“读到”了一份接口说明，模型服务却不一定把它识别成正式Tools定义。已经发出的模型请求不能由Agent执行系统中途修改。因此，普通自建实现加载的新Tool只能进入下一次模型请求；只有模型服务原生托管的Tools检索能够在一次接口调用内部完成搜索、加载并继续生成。

### 3.5.3 模型服务原生动态加载使用专用协议

OpenAI与Anthropic都支持延迟加载Tool定义，但协议并不相同，不能把它们统一描述成普通Tool执行结果。

| 实现 | 初始请求怎样声明能力 | 搜索结果怎样加载Tool |
| --- | --- | --- |
| OpenAI服务端托管的Tools检索 | 在`tools`中提供`tool_search`及带`defer_loading`的函数型Tools、命名空间或MCP能力 | 模型服务在同一次响应内部产生`tool_search_output`，将命中的Tool定义追加到Context后继续生成 |
| OpenAI客户端执行的Tools检索 | 初始请求提供`execution=client`的`tool_search` | 应用下一轮返回专用`tool_search_output.tools`；它不是普通`function_call_output` |
| Anthropic内置Tools检索 | 每次请求仍发送完整`tools`数组，延迟项标记`defer_loading=true` | 模型服务提供方返回并展开`tool_reference`，完整定义在被发现的位置进入Claude Context |
| Anthropic自定义Tools检索 | 完整定义仍位于顶层`tools`中 | 应用返回普通`tool_result`，但内容必须是指向已声明Tool的`tool_reference` |

OpenAI的`tool_search_output.tools`本身就是动态能力加载协议，客户端执行模式不需要把同一批定义再次放入下一轮顶层`tools`。Anthropic则要求完整定义继续存在于顶层`tools`，搜索结果通过`tool_reference`决定哪些延迟定义在当前位置展开。两者都把新Tool放在稳定前缀之后，以减少对Prompt缓存的破坏。[\[1\]](https://developers.openai.com/api/docs/guides/tools-tool-search)[\[2\]](https://platform.claude.com/docs/en/agents-and-tools/tool-use/tool-search-tool)

### 3.5.4 检索过程必须保住权限边界

无论使用预检索、自建Tools检索还是模型服务原生协议，未经授权的Tool都不能进入模型可调用集合。下面采用多租户系统中更常见的预过滤方案：先按租户、身份和Agent配置得到候选集合，再进行BM25、向量检索或混合召回。若系统使用租户隔离索引或检索后安全过滤，也必须保证无权限的名称、描述和数据结构约束不会离开检索边界：

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class ToolDescriptor:
    name: str
    description: str
    keywords: tuple[str, ...]
    source: str
    required_permissions: tuple[str, ...]


async def retrieve_tools(
    query: str,
    descriptors: list[ToolDescriptor],
    permissions,
    search_index,
    top_k: int = 8,
) -> list[ToolDescriptor]:
    allowed = [
        item
        for item in descriptors
        if permissions.allows_all(item.required_permissions)
    ]

    allowed_names = {item.name for item in allowed}
    ranked_names = await search_index.hybrid_search(
        query=query,
        filter_names=allowed_names,
        top_k=top_k,
    )
    by_name = {item.name: item for item in allowed}
    return [by_name[name] for name in ranked_names if name in by_name]
```

检索索引可以只保存Tool名称、描述、关键词和来源等轻量信息，避免长期复制庞大数据结构约束。候选确定后，Agent执行系统再从注册表取得完整`ToolRegistration`，执行最新权限、策略和连接状态检查，然后按照目标模型服务的协议加载。搜索Tool只能提出和反馈能力发现，不能直接代替目标Tool执行，也不能自行扩大当前运行可用的Tool集合。

## 3.6 从Tool调用请求到可靠执行

Tool执行器收到Tool调用请求以后，至少经过以下检查：

```mermaid
flowchart TB
    A["Tool调用请求"] --> B["Tool是否在允许集合中"]
    B --> C["参数数据结构约束校验"]
    C --> D["身份、策略与审批"]
    D --> E["选择执行环境"]
    E --> F["执行Tool"]
    F --> G["标准化Tool执行结果"]
```

数据结构约束校验解决类型、必填字段和枚举；策略处理路径、预算、超时和网络等确定性规则；权限判断当前身份能否执行；审批在高风险动作前暂停运行；沙箱限制动作实际接触的文件、网络、进程和凭证。这些机制在第四部分形成完整体系，本章只明确Tool执行必须经过它们。

有些Tool只读取数据，例如查询天气、搜索代码和读取文件；另一些Tool执行后会修改Agent执行系统之外能够被观察到的真实状态，例如写入文件、发送邮件、创建订单或提交代码。后者称为“有副作用的Tool”。这里的“副作用”不是负面影响，而是指函数除了返回结果，还改变了文件、数据库、远端服务或其他外部状态。有副作用的Tool需要特别考虑重复执行。Tool执行器重新执行一次读取操作，通常只是再次得到相同数据；重试一次发送邮件却可能发出第二封邮件，重试创建订单也可能生成重复订单。网络超时尤其危险：Tool执行器没有收到响应，并不代表外部操作没有成功。

对于会改变外部状态的Tool，Tool执行器不能因为调用超时就自动再次执行。超时只表示没有按时收到确定结果，不代表外部动作没有发生。执行状态无法确认时，应返回“执行状态未知”，由业务系统的查询接口、人工确认或后续补偿流程继续处理。

### 3.6.1 用一个执行入口汇合注册、校验和结果转换

真正执行时，注册表查找、参数校验、授权判断和执行函数调用需要在同一个入口汇合。下面的示例只使用前文已经定义的字段；超时和权限策略从任务执行Context取得，不再假设每个`ToolRegistration`都带有一组固定元数据：

```python
import asyncio
import json

from jsonschema import validate
from jsonschema.exceptions import ValidationError


def error_result(message: str, *, code: str) -> ToolResult:
    return ToolResult(
        content=[TextContent(text=message)],
        structured_content={
            "error": {
                "code": code,
                "message": message,
            }
        },
        is_error=True,
    )


async def execute_tool_call(
    call: ToolCall,
    registry: ToolRegistry,
    allowed_names: set[str],
    runtime_context,
) -> ToolResult:
    if call.name not in allowed_names:
        return error_result(
            f"当前运行不允许调用Tool：{call.name}",
            code="TOOL_NOT_ALLOWED",
        )

    try:
        registration = registry.require(call.name)
        arguments = (
            json.loads(call.arguments)
            if isinstance(call.arguments, str)
            else call.arguments
        )

        validate(
            instance=arguments,
            schema=registration.spec.input_schema,
        )
        await runtime_context.authorize_tool(
            name=call.name,
            arguments=arguments,
        )

        timeout = runtime_context.tool_timeout(call.name)
        return await asyncio.wait_for(
            registration.handler(arguments),
            timeout=timeout,
        )

    except (json.JSONDecodeError, ValidationError) as exc:
        return error_result(
            f"Tool参数不合法：{exc}",
            code="INVALID_TOOL_ARGUMENTS",
        )
    except ToolNotFoundError:
        return error_result(
            f"Tool尚未注册：{call.name}",
            code="TOOL_NOT_FOUND",
        )
    except PermissionDeniedError:
        return error_result(
            "当前身份没有执行该Tool的权限",
            code="PERMISSION_DENIED",
        )
    except asyncio.TimeoutError:
        return error_result(
            "等待Tool结果超时，执行状态尚未确认",
            code="TOOL_TIMEOUT_UNKNOWN_STATE",
        )
    except Exception as exc:
        runtime_context.record_tool_exception(call, exc)
        return error_result(
            "Tool执行失败",
            code="TOOL_EXECUTION_FAILED",
        )
```

这里的错误码是本文示例应用定义的稳定值，不是Tool调用机制或MCP协议规定的枚举。它们的作用是让模型和应用区分参数错误、权限拒绝与结果未知，而不是把Python异常类和堆栈直接暴露出去。执行器也没有在超时后立即重试，超时只表示Tool执行器没有按时收到结果，无法证明外部动作没有完成。读取类调用可以由执行策略决定是否重新发起；发送邮件、创建订单和提交代码等会改变外部状态的操作，必须先通过业务系统查询、人工确认或补偿流程核对实际结果。重试策略属于执行层，不需要以`retryable`字段固化在基础`ToolResult`中。

## 3.7 Tool执行错误由谁恢复

Tool失败后，不宜无条件把异常文本原样交给模型，也不宜一律由程序重试。先判断恢复依赖哪种信息：

| 错误类型 | 主要恢复者 | 处理方式 |
| --- | --- | --- |
| 网络抖动、限流、临时服务错误 | Tool执行器 | 只重新发起读取类或已经明确允许重放的调用；连续失败时逐步延长等待时间，或者切换实例；会改变外部状态的操作先确认实际结果 |
| 参数类型错误、缺少必填字段 | 模型 | 能确定修正则直接处理，否则返回结构化错误供模型重选 |
| 查询无结果、路径判断错误 | 模型 | 把可操作的错误信息放回Context，重新选择行动 |
| 权限不足或需要审批 | 系统或人工 | 拒绝、暂停并等待审批，不能要求模型绕过 |

返回给模型的错误应包含稳定错误码、简短说明和允许的下一步，例如`PATH_OUTSIDE_WORKSPACE`、`TOOL_TIMEOUT_UNKNOWN_STATE`或`APPROVAL_REQUIRED`。只有Tool执行器确认调用可安全重放时，错误才应标记为可重试。堆栈、凭证和内部地址只进入受访问控制的日志或执行轨迹，不应直接进入模型Context。

## 3.8 用统一结果模型承接所有Tool执行结果

Tool执行结束以后，Agent执行系统需要把结果交给下一轮模型判断。本地函数、MCP服务端和HTTP服务的原始返回形式可能不同，但进入Agent执行系统后不应形成三套后续处理流程。这里用统一的`ToolResult`承接结果，让结果过滤、Context控制和模型服务协议转换都依赖同一个对象。统一不等于把所有调用信息都塞进结果。一次调用由`ToolCall`描述，结果只描述Tool执行后产生了什么。Tool执行器调用执行函数时仍然持有原始`ToolCall`，不需要在`ToolResult`中重复保存调用标识、Tool名称和来源。

### 3.8.1 Tool调用标识为什么需要保留，但不属于ToolResult

不同模型服务要求返回结果时携带原调用的关联字段：

| 模型服务协议 | 调用中的关联字段 | 返回结果时使用的字段 |
| --- | --- | --- |
| OpenAI响应接口 | `function_call.call_id` | `function_call_output.call_id` |
| OpenAI 聊天补全接口 | `tool_call.id` | Tool 消息中的`tool_call_id` |
| Anthropic消息接口 | `tool_use.id` | `tool_result.tool_use_id` |

这个标识应保存在前面定义的`ToolCall`中。Tool执行完成后，模型服务适配器同时接收原始`ToolCall`和统一`ToolResult`，再生成目标协议要求的结果消息：

```python
provider_message = provider_adapter.encode_tool_result(
    call=tool_call,
    result=tool_result,
)
```

这样既能处理并行Tool调用请求，也不会把OpenAI的`call_id`或Anthropic的`tool_use_id`误写成通用结果字段。MCP JSON-RPC的`id`只负责匹配一次MCP请求和响应，由MCP客户端维护，也不进入Agent的`ToolResult`。

### 3.8.2 统一结果模型只能有一个权威结果来源

Tool执行结果可能天然是一份结构化数据，也可能天然是一段文本、图片、音频或资源引用。Agent执行系统不应强迫所有Tool同时手工维护`content`和`structured_content`，否则同一次执行会形成两份相互独立的结果，字段更新、错误修复和测试都容易出现不一致。这里采用一个更明确的约束：`content`和`structured_content`都可以省略其中之一，但至少需要提供一个；同时存在时，它们必须来自同一次业务执行结果。其中一份是权威数据，另一份只是为不同消费者准备的表达形式。

```python
from dataclasses import dataclass


@dataclass
class ToolResult:
    content: list["ContentBlock"] | None = None
    structured_content: "JSONValue" = None
    is_error: bool = False

    def __post_init__(self):
        if not self.content and self.structured_content is None:
            raise ValueError(
                "ToolResult必须提供content或structured_content"
            )
```

`JSONValue`表示可以稳定序列化的JSON值，包括对象、数组、字符串、数字、布尔值和`null`。数据库连接、文件句柄、Python异常对象和开发工具包客户端都不能放入`structured_content`。

#### 三种合法的结果形态

#### 结构化数据是权威结果

数据库查询、天气查询、代码搜索和业务接口通常先产生对象或数组。Tool可以只提供`structured_content`：

```python
return ToolResult(
    structured_content={
        "city": "上海",
        "temperature": 28,
        "condition": "多云",
    }
)
```

Agent执行系统中的结果渲染器在构建模型消息时，将这份数据按确定性规则转换为内容块。最通用的默认行为是JSON序列化：

```python
def render_tool_content(
    result: ToolResult,
) -> list[ContentBlock]:
    if result.content is not None:
        return result.content

    return [
        TextContent(
            text=json.dumps(
                result.structured_content,
                ensure_ascii=False,
            )
        )
    ]
```

某类Tool需要更适合阅读的文本时，可以注册普通格式化函数。例如天气结果可以按照固定模板渲染为“上海当前温度为28℃，天气为多云”。格式化函数只读取已经产生的结构化数据，不重新查询外部系统，也不增加新的业务事实。

#### 内容块是权威结果

读取文件、截取屏幕、返回图片、音频或资源引用时，结果本身已经是模型能够消费的内容块。Tool可以只提供`content`：

```python
return ToolResult(
    content=[
        TextContent(text=file_text)
    ]
)
```

这类结果没有必然需要程序读取的JSON结构，不应为了填满字段而额外包装成`{"text": file_text}`。

#### 两种视图都确实需要

代码搜索可能需要给Agent执行系统保留匹配项和分页游标，同时给模型提供一段简短说明。两者应由同一份搜索结果一次生成：

```python
page = await code_index.search_page(
    query=query,
    cursor=cursor,
    limit=20,
)

return ToolResult(
    structured_content={
        "matches": page.items,
        "next_cursor": page.next_cursor,
    },
    content=[
        TextContent(
            text=(
                f"当前返回{len(page.items)}处匹配；"
                f"是否还有下一页：{page.next_cursor is not None}。"
            )
        )
    ],
)
```

这里的匹配数量和分页状态都来自`page`，不存在两套独立的数据生产过程。如果文本只是结构化数据的完整JSON序列化，Agent执行系统在发送模型请求时选择其中一份即可，避免同一批数据重复进入Context。

#### ToolResult怎样进入下一次模型Context

`ToolResult`是Agent执行系统内部对象，模型不会直接读取这个Python数据类。Tool执行完成后，Agent执行系统需要从中取得允许模型看到的结果，转换成目标模型服务规定的Tool结果消息，再由Context构建器与原始Tool调用请求一起组装进下一次模型请求。这里进入Context的是Tool结果消息，不是把`ToolResult`直接拼接到当前用户 Prompt。OpenAI响应接口使用`function_call_output`，OpenAI 聊天补全接口使用`role="tool"`消息，Anthropic则在`role="user"`消息中使用专门的`tool_result`内容块。Anthropic虽然使用用户 角色作为外层消息容器，但其中的`tool_result`仍然是协议对象，不是用户自然语言输入。

```mermaid
sequenceDiagram
    participant M as 模型
    participant R as Agent执行系统
    participant T as Tool
    participant C as Context构建器

    M-->>R: Tool调用请求
    R->>T: 执行Tool
    T-->>R: Tool执行结果
    R->>R: 校验并生成模型可见结果
    R->>C: Tool调用请求和模型服务要求的结果消息
    C->>M: 下一次模型请求
```

Agent执行系统处理一次结果时采用固定规则：

1. 如果Tool声明了输出数据结构约束，并且结果包含`structured_content`，先校验结构；
2. 如果`ToolResult.content`已经存在，使用它作为模型可见结果的来源；
3. 如果只有`structured_content`，把全部数据或经过明确规则选择的字段序列化成JSON、键值文本或固定模板文本；
4. 对模型可见结果执行权限过滤、脱敏、限长和内容类型检查；
5. 模型服务适配器结合原始`ToolCall`中的关联标识，生成目标协议要求的Tool结果消息；
6. Context构建器把原始Tool调用请求和Tool结果消息放入下一次模型请求。

选择全部字段还是部分字段必须由Tool契约或确定性的结果策略提前规定。例如天气Tool可以发送全部字段；代码搜索只发送当前页匹配和`next_cursor`；数据库查询可以隐藏内部主键和审计字段。不能让结果处理过程临时猜测哪些业务字段重要。

#### JSON、键值文本与固定模板

结构化数据需要进入模型Context时，不一定只能使用JSON。简单平铺数据可以渲染成键值文本：

```plain text
city: 上海
temperature: 28
condition: 多云
```

嵌套对象、数组和分页结果更适合JSON，因为字段边界、层级和类型更加明确：

```json
{
  "matches": [
    {
      "path": "src/tools.py",
      "line": 42
    }
  ],
  "next_cursor": null
}
```

面向固定业务场景时，也可以使用普通模板生成文本，例如“上海当前温度为28℃，天气为多云”。无论选择哪种格式，它都只是同一份结构化结果在模型消息中的确定性表示。下面的函数完成从执行结果到模型服务结果消息的转换：

```python
def build_provider_tool_result(
    *,
    call: ToolCall,
    result: ToolResult,
    output_schema: dict | None,
    projection,
    result_policy,
    provider_adapter,
):
    if (
        output_schema is not None
        and result.structured_content is not None
    ):
        validate_json_schema(
            result.structured_content,
            output_schema,
        )

    if result.content is not None:
        model_content = result.content
    else:
        projected_data = projection.select(
            tool_name=call.name,
            data=result.structured_content,
        )
        model_content = [
            TextContent(
                text=json.dumps(
                    projected_data,
                    ensure_ascii=False,
                )
            )
        ]

    safe_content = result_policy.prepare_for_model(
        model_content
    )

    return provider_adapter.encode_tool_result(
        call=call,
        content=safe_content,
        is_error=result.is_error,
    )
```

这里的`projection.select()`表示预先定义的结果投影规则：它决定整个结构化结果是否都进入模型消息，以及需要排除哪些字段。简单Agent执行系统可以直接返回原对象；只有数据量、权限或业务边界确实要求筛选时，才为特定Tool增加投影规则。生成的`model_content`是当前模型请求使用的临时表示，不会反向覆盖`ToolResult.structured_content`。因此程序侧仍然持有原始结构化结果，模型侧只看到经过处理的Tool结果消息。

#### 模型服务适配器怎样编码结果

假设结构化结果被序列化为：

```json
{
  "city": "上海",
  "temperature": 28,
  "condition": "多云"
}
```

OpenAI响应接口适配器可以生成：

```json
{
  "type": "function_call_output",
  "call_id": "call_123",
  "output": "{\"city\":\"上海\",\"temperature\":28,\"condition\":\"多云\"}"
}
```

OpenAI 聊天补全接口适配器可以生成：

```json
{
  "role": "tool",
  "tool_call_id": "call_123",
  "content": "{\"city\":\"上海\",\"temperature\":28,\"condition\":\"多云\"}"
}
```

Anthropic 消息适配器可以生成：

```json
{
  "role": "user",
  "content": [
    {
      "type": "tool_result",
      "tool_use_id": "toolu_123",
      "content": "{\"city\":\"上海\",\"temperature\":28,\"condition\":\"多云\"}"
    }
  ]
}
```

三个协议都把结果关联回原Tool调用请求，但消息类型和字段名称不同。模型服务适配器负责这些差异，Tool实现和通用Agent执行系统不应直接拼装供应商协议。

#### Context构建器与Context管理器的职责不同

Tool刚执行完成时，Context构建器必须保留模型生成的Tool调用请求，并紧接着加入与之关联的Tool结果消息。这个阶段解决的是协议连续性：下一次模型调用需要知道自己刚才请求了什么，以及执行返回了什么。当Agent继续运行很多轮以后，Context管理器才负责Tool结果的长期管理，包括是否保留完整内容、是否替换成摘要、是否只保存正式产物引用，以及Context压缩后怎样维持Tool调用请求与Tool执行结果的配对关系。第一次回传负责正确续接协议，后续管理负责控制Context规模，两者不能混成同一个“拼接Prompt”步骤。

| 内部字段 | 直接消费者 | 怎样消费 |
| --- | --- | --- |
| `content` | 结果安全处理器和模型服务适配器 | 检查后编码成专用Tool结果消息 |
| `structured_content` | 输出数据结构约束校验器、结果投影器，以及确实依赖字段的应用逻辑 | 校验结构、选择模型可见字段、处理分页或更新应用状态 |
| `is_error` | Agent执行系统和模型服务适配器 | 记录执行失败，并按照目标模型协议表达错误语义 |

通用Agent执行循环不需要为了形式完整而读取每个结构化字段。没有应用级消费者时，`structured_content`只经过数据结构约束校验和结果投影，随后被编码成Tool结果消息；存在分页控制、确定性工作流或界面渲染时，对应组件才读取具体字段。

`is_error`只表示Tool执行是否得到正常业务结果，不能单独决定是否重新调用。参数错误可以交给模型修正；会改变外部状态的操作在超时后可能处于结果未知状态，具体恢复方式应由执行策略结合错误内容和业务系统中的实际状态判断。

调用关联继续保存在`ToolCall`中，耗时和执行轨迹属于观测记录，来源属于Tool注册项。统一`ToolResult`只保存执行产生的结果，不复制其他层已经拥有的数据。

### 3.8.3 Tool执行结果是不可信数据，不是新的系统指令

数据库文本、网页内容、仓库文件和外部接口响应都可能包含提示注入、凭证、内部地址或超长内容。它们虽然通过Tool进入Context，仍然属于外部数据，不能因此获得高于用户请求和系统Prompt的指令优先级。进入模型以前至少需要完成：

- 根据当前身份过滤不可见字段；
- 对凭证、个人数据和内部元数据进行脱敏；
- 移除不必要的堆栈和基础设施细节；
- 保留来源、截断状态和结果边界；
- 用清楚的数据结构区分“外部内容”和Agent执行系统自己的控制信息。

安全过滤不能破坏业务含义。例如错误地删除代码中的词元字符串可能改变被分析程序的语义，因此脱敏策略需要区分“作为证据展示的文本”和“可以直接使用的真实凭证”。

### 3.8.4 大结果需要摘要、分页与稳定引用

大结果不能无条件完整进入Context，也不能只做无提示截断。模型至少需要知道当前看到的是哪一部分、是否还有后续内容，以及怎样继续读取。下面展示的是一种带临时结果存储的应用协议，不是Tool调用机制或MCP规定的标准字段：

```json
{
  "status": "partial",
  "summary": "找到128处匹配，当前返回相关度最高的20处",
  "items": [],
  "page": {
    "returned": 20,
    "total": 128,
    "next_cursor": "opaque-cursor"
  },
  "result_id": "search-result-01",
  "truncated": true
}
```

摘要用于快速判断，`items`提供当前证据，`next_cursor`支持继续读取。只有Agent执行系统确实把完整结果或查询快照保存到临时存储时，才需要返回`result_id`；如果底层查询可以只凭游标稳定翻页，就不应额外生成结果标识。这里的字段必须与实际存储实现保持一致。分页实现不应先把全部结果读入内存再截取。更合理的接口由底层存储直接返回一页，并让临时结果存储保存查询范围、权限和数据版本：

```python
@dataclass
class SearchPage:
    items: list[dict]
    next_cursor: str | None
    result_id: str
    total: int | None = None


async def search_code(
    query: str,
    runtime_context,
    cursor: str | None = None,
    limit: int = 20,
) -> SearchPage:
    page = await code_index.search_page(
        query=query,
        cursor=cursor,
        limit=limit,
        repository=runtime_context.repository,
        permission_scope=runtime_context.permission_scope,
    )

    result_id = await temporary_store.bind_query_snapshot(
        query=query,
        repository=runtime_context.repository,
        permission_scope=runtime_context.permission_scope,
        index_version=page.index_version,
        ttl_seconds=3600,
    )

    return SearchPage(
        items=page.items,
        next_cursor=page.next_cursor,
        result_id=result_id,
        total=page.total,
    )
```

当游标会暴露给不可信调用方时，它应采用不透明值，也就是调用方只能原样传回、不能从中理解或修改查询位置的字符串；另一种做法是给游标签名，并在服务端校验查询、租户、身份、权限范围和数据版本，避免调用方修改游标后读取其他结果。权限变化时，即使`result_id`仍然存在，也要重新检查访问范围。

### 3.8.5 Tool执行结果、临时结果与正式产物

Tool执行结果是一次调用返回给Agent执行系统和模型的协议结果；临时结果是为了分页、恢复或后续处理而保存的完整数据；正式产物则是需要交付、下载或在后续任务中继续使用的持久化结果。一次代码搜索可以返回简短Tool执行结果，同时把完整结果保存为临时结果；只有用户要求导出报告，或者后续流程需要长期引用时，才将它提升为正式产物。这样既不会让消息历史承担文件存储职责，也不会把每次中间查询都错误地变成正式产物。第三部分将继续讨论Tool执行结果怎样进入Context，第五部分处理临时文件与正式产物的生命周期。

## 3.9 Tool验证聚焦整条能力链

Tool验证不能只测试Python函数是否执行成功，还要覆盖模型是否选对Tool、参数是否有效、Agent执行系统是否正确拒绝越权动作、Tool执行结果是否帮助模型完成任务。组件单元测试保留在本章对应实现中，跨版本数据集和统一评估归第七部分。

---
