# 第四章｜MCP：把外部能力接入Agent执行系统

第三章解决Agent如何定义、筛选和执行Tool。本章继续回答另一个问题：当能力不在当前Agent进程中，而是由文件系统服务、数据库服务、代码平台或企业内部系统独立提供时，Agent如何用一套稳定方式发现和调用这些能力。MCP标准化的是主程序与外部服务端之间的连接边界。它规定能力如何描述、请求如何发送、结果如何返回，但不接管Agent执行循环。模型是否选择某个Tool、当前任务允许暴露哪些能力、调用前是否需要审批、结果如何进入下一轮Context，仍由Agent主程序和Agent执行系统负责。

## 4.1 先分清Tool与MCP

Tool是Agent侧的能力抽象：它告诉模型“有什么动作可以选择”，也让Agent执行系统能够根据名称找到执行入口。MCP则是一套客户端—服务端协议，让独立能力提供方按照统一格式暴露Tools、资源和Prompt。同一个Tool既可以由当前进程中的Python函数实现，也可以由MCP服务端、HTTP接口或消息队列背后的后台执行单元实现。模型看到的仍然是名称、描述和输入数据结构约束，差异主要发生在Agent执行系统的执行阶段。

```mermaid
flowchart TB
    A["模型看到Tool定义"] --> B["生成Tool调用请求"]
    B --> C{"Agent执行系统查找执行来源"}
    C -->|"本地"| D["调用本地执行函数"]
    C -->|"MCP"| E["MCP客户端调用服务端"]
    D --> F["统一Tool执行结果"]
    E --> F
```

因此，MCP不是另一种Tool，也不是Agent框架。更准确的关系是：MCP服务端提供远端能力，主程序把这些能力适配成Agent能够使用的Tool、资源或Prompt。

## 4.2 主程序、客户端、服务端分别拥有什么

初学者最容易把主程序与客户端混为一谈。客户端只是主程序内部负责MCP通信的组件，真正拥有Agent状态和控制权的是主程序。

| 角色 | 拥有的数据与职责 | 不负责什么 |
| --- | --- | --- |
| Agent主程序 | 用户会话、Agent配置、模型、Context、权限、Tools注册表、运行状态和结果展示 | 不应把远端业务数据冒充成本地可信数据 |
| MCP客户端 | 连接配置、协议版本、请求序列化、传输方式资源、服务端能力目录和协议结果 | 不决定模型下一步做什么 |
| MCP服务端 | 真实业务能力、资源内容、Prompt模板、输入输出数据结构约束和业务错误 | 不拥有主程序中的用户会话与Agent执行循环 |
| 领域服务 | 数据库、代码索引、文件系统或业务系统中的真实状态 | 不应依赖MCP才能被单元测试或其他接口复用 |

一个主程序可以同时管理多个MCP服务端。现代Streamable HTTP请求可以是无协议会话的，但主程序仍可能维护开发工具包客户端、HTTP连接池或本地子进程等运行资源。这里要区分“开发工具包对象生命周期”和“协议级会话”：前者是实现问题，后者在MCP 2026-07-28核心协议中已经移除。

## 4.3 一次MCP请求怎样完成往返

能力发现、Tools目录读取、资源读取和Tool调用都使用同一套MCP消息结构。开发工具包通常将它们封装成`list_tools()`、`call_tool()`等方法，但底层仍要完成请求组装、消息传输、响应匹配和错误转换。理解这条链路，才能在版本不兼容、请求超时、错误响应或并发调用时判断问题发生在主程序、MCP客户端、传输过程还是服务端。一次MCP通信可以分成两层。外层是JSON-RPC消息，它负责说明这是一条请求、响应、错误还是通知，并使用请求标识完成消息匹配；内层才是MCP定义的方法、参数、结果和协议元数据。开发工具包可以隐藏序列化和匹配代码，但不会改变这两层数据的职责。

| 层次 | 解决的问题 | 典型字段 | 主要消费方 |
| --- | --- | --- | --- |
| JSON-RPC消息层 | 消息属于哪次调用、调用什么方法、返回成功还是错误 | `jsonrpc`、`id`、`method`、`params`、`result`、`error` | MCP客户端和服务端的协议处理组件 |
| MCP协议层 | 当前使用哪个协议版本、双方具备什么能力、具体方法需要什么数据 | `_meta`、能力目录、Tools参数、资源地址和Prompt参数 | MCP客户端适配逻辑与服务端方法实现 |

### 4.3.1 一个请求由哪些字段组成

下面以读取服务端能力说明的`server/discover`请求为例：

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "method": "server/discover",
  "params": {
    "_meta": {
      "io.modelcontextprotocol/protocolVersion": "2026-07-28",
      "io.modelcontextprotocol/clientInfo": {
        "name": "dobby-agent-host",
        "version": "1.0.0"
      },
      "io.modelcontextprotocol/clientCapabilities": {}
    }
  }
}
```

这几个字段分别由不同组件使用：

| 字段 | 含义 | 由谁生成 | 由谁消费 |
| --- | --- | --- | --- |
| `jsonrpc` | 声明消息遵循JSON-RPC 2.0 | MCP客户端协议组件 | 服务端协议组件 |
| `id` | 标识这一次协议请求，供响应返回时匹配原请求 | MCP客户端 | 客户端和服务端协议组件 |
| `method` | 说明希望服务端执行哪个MCP方法 | 调用MCP客户端的主程序 | 服务端方法路由 |
| `params` | 保存该方法需要的参数 | 主程序与MCP客户端共同组装 | 服务端方法实现 |
| `params._meta` | 携带协议版本、客户端身份和客户端能力等协议信息 | MCP客户端 | 服务端协议处理组件 |

`id`只在MCP客户端与服务端之间完成请求和响应的匹配。例如客户端同时发送三个请求，响应可能以不同顺序返回，客户端仍然可以根据`id`把每个响应交还给正确的等待方。它不是模型返回的Tool调用标识，也不是订单号、任务号或文件标识。业务方法需要这些标识时，应把它们放在`params`的业务参数中。`_meta`也不能与业务参数混在一起。以`tools/call`为例，Tool名称和Tool参数属于方法参数；协议版本和客户端信息属于`_meta`。服务端可以把Tool参数交给业务函数，却不应该让业务函数依赖JSON-RPC请求标识或客户端协议对象。

### 4.3.2 服务端怎样返回成功结果

服务端成功处理请求以后，需要返回相同的`id`，并把方法结果放入`result`：

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "result": {
    "resultType": "complete",
    "supportedVersions": ["2026-07-28"],
    "capabilities": {
      "tools": {"listChanged": true},
      "resources": {},
      "prompts": {}
    },
    "instructions": "Provides repository search and review capabilities.",
    "ttlMs": 3600000,
    "cacheScope": "private",
    "_meta": {
      "io.modelcontextprotocol/serverInfo": {
        "name": "repository-service",
        "version": "2.1.0"
      }
    }
  }
}
```

MCP客户端首先根据`id`找到等待`discover-1`的调用，再把`result`交给上层适配逻辑。上层不会把整个JSON-RPC响应直接交给模型，而是读取当前真正需要的字段：协议版本是否兼容、服务端提供哪些能力、目录是否支持变化通知、结果可以缓存多久，以及服务端身份是什么。`instructions`是服务端提供的使用说明，不等同于主程序的系统Prompt。主程序需要判断这段说明是否可信、应该怎样标注来源，以及是否有必要进入Context。服务端不能通过返回一段说明文字改变Agent原有权限。

### 4.3.3 协议错误与Tool执行失败不是一回事

如果消息结构无效、方法不存在、参数不符合MCP方法要求，或者协议版本无法处理，服务端返回JSON-RPC的`error`，而不是正常的`result`：

```json
{
  "jsonrpc": "2.0",
  "id": "discover-1",
  "error": {
    "code": -32601,
    "message": "Method not found"
  }
}
```

这表示请求没有正常进入目标方法，MCP客户端应将它转换成协议调用失败。主程序通常需要检查方法名、协议版本或客户端实现，而不是把错误文本直接交给模型修改业务参数。Tool执行失败属于另一层情况。此时`tools/call`方法已经被服务端正常接收和处理，因此JSON-RPC外层仍然返回`result`；具体Tool失败信息位于MCP Tool执行结果中。后面的4.10会继续说明如何把这类结果转换为统一`ToolResult`。区分这两层以后，系统才知道应该修复连接和协议，还是让模型根据业务错误调整下一步。

| 结果位置 | 表示什么 | 典型处理 |
| --- | --- | --- |
| JSON-RPC `error` | MCP请求没有正常完成 | 检查协议、方法、连接或请求结构 |
| JSON-RPC `result`中的Tools失败 | MCP调用已经完成，但目标Tool没有完成业务动作 | 转换成`ToolResult`，由主程序决定是否让模型调整参数或结束任务 |

### 4.3.4 通知为什么没有请求标识

除了请求与响应，MCP还可以发送通知。通知表示发送方告知对方“某件事情已经发生”，不要求对方返回对应响应，因此消息中没有`id`。例如服务端通知Tools目录已经变化，客户端收到后使本地目录失效，并在需要时重新读取。

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/tools/list_changed"
}
```

没有`id`意味着客户端不能等待一条与通知对应的成功响应。如果业务要求确认对方已经执行动作，就不应该用通知代替请求。通知适合表达状态变化提示，请求适合表达需要明确结果的操作。

### 4.3.5 一次请求在程序中经过哪些位置

从Agent主程序看，一次MCP请求不是“拼一段JSON然后发出去”，而是经过一条明确的数据链：

```mermaid
flowchart TB
    A["主程序选择MCP方法"] --> B["客户端组装参数与协议元数据"]
    B --> C["传输方式发送JSON-RPC请求"]
    C --> D["服务端路由并执行方法"]
    D --> E["客户端匹配响应并解析结果"]
    E --> F["主程序转换为本地数据模型"]
```

主程序负责决定为什么调用这个方法，以及结果怎样参与Agent后续执行；MCP客户端负责请求标识、协议元数据、序列化、传输和响应匹配；服务端负责方法路由和真实能力实现。开发工具包可以替开发者完成中间步骤，但不会改变这三个职责边界。本章以MCP 2026-07-28为基线。该版本不再依赖旧版`initialize/initialized`握手，而是在请求元数据中携带协议版本、客户端身份和客户端能力。服务端必须支持`server/discover`，客户端可以在首次接入时主动发现，也可以直接调用目标方法并处理版本不兼容错误。是否提前发现取决于主程序是否需要能力协商、服务信息或缓存策略，不需要每次调用前都重复发现。

## 4.4 MCP服务端提供的三类能力

MCP服务端可以向主程序提供Tools、资源和Prompt三类能力。三者都通过MCP连接被发现和读取，但它们解决的问题不同：Tools让Agent执行动作，资源让Agent取得具有明确来源的数据，Prompt让应用复用一组预先编写的消息模板。开发时不能因为它们都来自同一个服务端，就把三者统一包装成Tools。主程序接入MCP服务端以后，首先根据当前任务决定需要发现哪类能力。需要让模型选择并执行动作时读取Tools目录；需要取得文档、数据库记录或工作区信息时读取资源目录；需要为某类任务加载服务端提供的标准提问模板时读取Prompt目录。发现只取得目录和说明，真正的数据或消息要在选中后再读取。

| 能力类型 | 解决的问题 | 主要标识 | 通常由谁选择 | 怎样进入Agent |
| --- | --- | --- | --- | --- |
| Tools | 执行带参数的查询或动作 | `name` | 模型提出调用，主程序决定是否允许执行 | Tool说明进入模型请求的`tools`字段，执行结果作为Tool执行结果进入后续Context |
| 资源 | 读取具有稳定身份和来源的数据 | `uri` | 用户、主程序或应用逻辑 | 读取结果经过类型转换、来源标记和长度控制后进入Context，或保存为正式产物 |
| Prompt | 复用一组带参数的任务消息 | `name` | 通常由用户或主程序显式选择 | 服务端根据参数生成消息列表，主程序检查后将其与当前Prompt和Context组合 |

### 4.4.1 Tools：让模型选择一个可执行动作

MCP Tool的目录项至少需要告诉主程序名称、说明和输入数据结构约束。主程序把远端Tool转换成本地`ToolSpec`以后，才决定是否向本轮模型暴露。模型返回Tool调用请求时，主程序不能直接把参数转发给服务端，而要先确认名称仍然存在、当前身份仍有权限使用，并按照发现时的数据结构约束校验参数。执行阶段由MCP客户端发送`tools/call`请求。服务端调用真实业务函数，将结果转换成MCP Tool执行结果；主程序再把这个结果转换成全书统一使用的`ToolResult`。因此，MCP Tool进入Agent的完整过程包含发现、转换、暴露、选择、校验、远端执行和结果转换，不是“连接服务端以后模型就能直接调用”。

```mermaid
flowchart TB
    A["读取Tools目录"] --> B["转换为本地ToolSpec"]
    B --> C["筛选本轮允许的Tools"]
    C --> D["模型提出Tool调用"]
    D --> E["校验并发送tools/call"]
    E --> F["转换为统一ToolResult"]
```

### 4.4.2 资源：读取有身份、有来源的数据

资源适合表示可以通过资源地址稳定定位的数据，例如某个仓库的说明、数据库中的一条记录、设备当前状态或一份配置文件。目录项通常包含资源地址、名称、说明和媒体类型；主程序选中资源后，再通过资源地址读取实际内容。资源和只读Tool并不等价。只读Tool仍然表达一次带参数的动作，例如`search_repository(query)`；资源表达一个已经具有身份的数据对象，例如`repository://current/summary`。如果数据天然由地址定位、适合重复读取并且具有明确媒体类型，资源通常更自然；如果调用需要复杂查询参数、执行计算或根据条件产生结果，Tool通常更合适。

资源读取结果不能未经处理直接拼入Context。主程序至少需要确认资源来源、媒体类型、大小和当前访问权限。文本内容可以在标记来源以后进入Context；二进制内容通常先保存为文件或正式产物，再把可供模型理解的描述和引用放入Context；超大文本则需要分页、截取或进一步检索。

### 4.4.3 Prompt：由服务端生成可复用的任务消息

MCP Prompt是服务端管理的一组任务消息模板。目录项提供名称、说明和参数要求；主程序选择Prompt并提供参数以后，服务端返回已经填充参数的消息列表。这适合把“怎样查询某类业务数据”“怎样按照组织规范完成代码审查”等可复用任务入口与能力服务放在一起维护。MCP Prompt不等同于Agent自己的系统Prompt。它来自外部服务端，不能覆盖应用已经确定的身份、权限和安全约束。主程序需要检查返回的消息角色、内容长度、引用的资源以及其中是否包含与当前任务冲突的要求，然后决定将哪些内容放入当前Context。

例如，代码仓库服务端可以提供一个`review-change` Prompt，接收仓库地址和变更范围，返回任务说明、需要读取的资源和建议调用的Tools。主程序仍然负责确认仓库是否属于当前授权范围，并将这组消息与用户的真实需求组合，而不是把服务端返回内容直接当成最高优先级指令。

### 4.4.4 怎样选择三类能力

设计一项MCP能力时，可以先判断它要表达的是动作、数据还是任务模板：

| 判断问题 | 更适合的能力 | 原因 |
| --- | --- | --- |
| 是否需要模型根据任务决定调用，并提交参数执行 | Tools | 它表达一个可执行动作 |
| 是否存在可以稳定定位、重复读取的数据对象 | 资源 | 它表达有身份和来源的数据 |
| 是否需要复用一组参数化任务消息 | Prompt | 它表达任务入口和消息模板 |

同一业务领域可以同时提供三类能力。例如仓库服务端可以用资源暴露项目说明，用Tools提供代码搜索和测试执行，再用Prompt提供代码审查任务模板。它们共享连接和授权方式，但仍然保留不同的数据模型和消费路径。这样主程序才能明确知道什么应该进入模型的Tools字段，什么应该作为Context读取，以及什么只是可选的任务模板。

## 4.5 MCP Tool的数据模型

一个MCP Tool至少由名称、描述和输入数据结构约束组成，也可以声明输出数据结构约束、展示信息、行为注解和扩展元数据：

```json
{
  "name": "search_repository",
  "title": "Search Repository",
  "description": "Search code and symbols in the current repository.",
  "inputSchema": {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "properties": {
      "query": {"type": "string", "minLength": 1},
      "limit": {"type": "integer", "minimum": 1, "maximum": 50, "default": 10}
    },
    "required": ["query"],
    "additionalProperties": false
  },
  "outputSchema": {
    "type": "object",
    "properties": {
      "matches": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "path": {"type": "string"},
            "line": {"type": "integer"},
            "snippet": {"type": "string"}
          },
          "required": ["path", "line", "snippet"],
          "additionalProperties": false
        }
      }
    },
    "required": ["matches"],
    "additionalProperties": false
  }
}
```

没有参数的Tool仍应声明对象数据结构约束，例如`{"type":"object","additionalProperties":false}`。如果未指定`$schema`，2026-07-28规范默认使用JSON数据结构约束默认采用2020-12版本。服务端声明了`outputSchema`以后，应保证`structuredContent`符合它；客户端也应在把结果交给Agent执行系统前校验。`annotations`只能表达行为提示，不能替代主程序的安全判断。陌生服务端即使声明Tool只读、无副作用，主程序也不能因此跳过权限或审批。

## 4.6 从业务函数构建MCP服务端

稳定的服务端通常分为三层：领域服务拥有真实业务逻辑，MCP适配器负责协议转换，服务端负责传输方式与生命周期。

```mermaid
flowchart LR
    A["领域服务"] --> B["MCP适配器"]
    B --> C["MCP服务端"]
    C --> D["MCP客户端"]
```

下面使用官方Python开发工具包v2建立服务端。示例先保留普通业务函数，再用装饰器将它们注册为MCP能力：

```python
from dataclasses import asdict, dataclass
from mcp.server import MCPServer


@dataclass(frozen=True)
class RepositoryMatch:
    path: str
    line: int
    snippet: str


class RepositoryService:
    def search(self, query: str, limit: int) -> list[RepositoryMatch]:
        # 真实实现可以查询AST、BM25或向量索引。
        rows = [
            RepositoryMatch(
                path="src/tools.py",
                line=42,
                snippet="class ToolRegistry:",
            )
        ]
        return rows[:limit]


service = RepositoryService()
mcp = MCPServer("repository-service")


@mcp.tool()
def search_repository(query: str, limit: int = 10) -> dict:
    """Search code and symbols in the current repository."""
    if not query.strip():
        raise ValueError("query must not be empty")
    if not 1 <= limit <= 50:
        raise ValueError("limit must be between 1 and 50")

    matches = service.search(query=query, limit=limit)
    return {"matches": [asdict(item) for item in matches]}


@mcp.resource("repository://current/summary")
def repository_summary() -> str:
    """Return a summary of the repository currently bound to this server."""
    return "Python Agent project with Tool, MCP, Skill and Runtime modules."


@mcp.prompt()
def review_change(target: str) -> str:
    """Create a reusable code-review task."""
    return f"Review {target} for correctness, compatibility and missing tests."
```

装饰器和类型提示可以帮助开发工具包生成数据结构约束，但生成以后仍需在MCP调试工具或自动化测试中检查名称、描述、必填字段、边界和输出结构。类型提示只提供程序层的类型信息，不会自动生成适合模型理解的Tool定义。

### 4.6.1 服务端错误要保留两层语义

协议错误表示请求本身无法按MCP处理，例如方法不存在、参数结构不合法或协议版本不支持。Tool执行错误则表示`tools/call`已经被正确处理，但业务动作失败，例如仓库不存在或查询服务暂时不可用。服务端不应把所有异常都转换成“查询失败”字符串。否则客户端无法区分：

- 是否应该修正MCP请求；
- 是否应该让模型修改Tool参数；
- 是否可以重试底层服务；
- 是否必须让用户重新授权。

## 4.7 主程序怎样接入一个MCP服务端

主程序接入服务端不是“创建客户端以后就完成”。完整步骤包括连接配置、发现、目录同步、权限过滤、执行路由和结果转换成统一格式。

```mermaid
flowchart TB
    A["读取连接配置"] --> B["创建客户端资源"]
    B --> C["发现版本与能力"]
    C --> D["分页读取能力目录"]
    D --> E["校验并同步注册表"]
    E --> F["按当前任务范围过滤可用能力"]
    F --> G["执行与结果归一"]
```

连接配置只进入主程序，不进入模型：

```json
{
  "repository-local": {
    "transport": "stdio",
    "command": "uv",
    "args": ["run", "server.py"],
    "cwd": "/workspace/repository",
    "env": {"REPOSITORY_ID": "repo-001"}
  },
  "knowledge-remote": {
    "transport": "streamable-http",
    "url": "https://mcp.example.com/mcp",
    "auth": "workload_identity",
    "timeout_seconds": 30
  }
}
```

环境变量、令牌、租户身份和内部地址属于执行配置。模型只看到经过主程序重命名、过滤后的能力描述。

### 4.7.1 客户端完成一次最小调用

官方Python开发工具包v2可以使用统一客户端连接远程服务端：

```python
import asyncio
from mcp import Client


async def main():
    async with Client("http://localhost:8000/mcp") as client:
        response = await client.list_tools()
        for tool in response.tools:
            print(tool.name, tool.description, tool.input_schema)

        result = await client.call_tool(
            "search_repository",
            {"query": "ToolRegistry", "limit": 10},
        )
        print(result.structured_content)


asyncio.run(main())
```

进入客户端上下文管理器是为了申请和释放开发工具包资源，不代表执行旧版`initialize`握手。真实主程序也不应让业务代码到处直接调用`client.call_tool()`；调用入口应统一经过第三章的Tool执行器。

## 4.8 将MCP Tool接入同一个Tool注册表

主程序取得`tools/list`结果以后，不能把MCP 开发工具包对象直接交给模型，也不应该创建一套MCP专用注册表。正确做法是将每个远端Tool转换成第三章的`ToolSpec`，再为它绑定一个通过MCP客户端执行的函数，最终形成普通`ToolRegistration`。

### 4.8.1 先读取完整Tool目录

`tools/list`可能分页返回。游标是由服务端生成、供客户端原样传回的分页位置标记；客户端不应解析或修改它。页大小由服务端决定，客户端必须持续读取到`nextCursor`为空，不能只同步第一页。下面的函数只负责读取完整目录：

```python
async def fetch_all_mcp_tools(client):
    cursor = None
    tools = []

    while True:
        page = await client.list_tools(cursor=cursor)
        tools.extend(page.tools)

        cursor = page.next_cursor
        if cursor is None:
            return tools
```

真实系统还要保留每页返回的有效期（有效时间）和缓存范围。有效期说明这份目录在多长时间内可以视为新鲜，主程序据此判断何时需要重新获取。它们属于MCP目录缓存，不属于单个Tool执行结果。

### 4.8.2 将远端定义转换成本地Tool说明

MCP Tool的`name`、`description`和`inputSchema`分别映射到`ToolSpec`的同名职责字段：

```python
def to_tool_spec(local_name: str, remote_tool) -> ToolSpec:
    return ToolSpec(
        name=local_name,
        description=remote_tool.description or "",
        input_schema=remote_tool.input_schema,
    )
```

这里的`local_name`不一定与远端名称相同。两个MCP服务端可能同时提供`search`，本地Tool也可能使用相同名称。主程序必须制定稳定的重名处理规则，例如在发生冲突时使用`repository__search`。命名空间是主程序的能力目录设计，不是MCP协议替主程序决定的名称。如果系统需要验证结构化结果，可以在Agent执行系统支持`output_schema`后，把MCP Tool的`outputSchema`一并保存。不能一边在模型中声明输出约束，一边在客户端收到结果后完全不验证。

### 4.8.3 为MCP Tool绑定执行函数

远端名称和服务端连接信息确实需要保存，但它们属于执行适配器，不属于`ToolResult`。最直接的实现是使用闭包：在创建执行函数时，把当前客户端和远端Tool名称保存在函数可以访问的外层作用域中。以后注册表调用这个函数时，即使没有再次传入客户端和远端名称，函数仍然能够取得它们：

```python
def build_mcp_registration(
    *,
    local_name: str,
    remote_tool,
    client,
) -> ToolRegistration:
    spec = to_tool_spec(local_name, remote_tool)

    async def handler(arguments: dict) -> ToolResult:
        raw_result = await client.call_tool(
            remote_tool.name,
            arguments,
        )
        return from_mcp_result(
            raw_result=raw_result,
            output_schema=getattr(remote_tool, "output_schema", None),
        )

    return ToolRegistration(
        spec=spec,
        handler=handler,
    )
```

这个版本适合客户端连接在Agent生命周期内保持有效的简单主程序。如果客户端可能断开并重建，就不应让闭包长期保存已经失效的客户端对象，可以只保存`server_name`，执行时再从客户端管理器取得当前连接。无论采用哪种方式，对注册表来说，它仍然只是一个返回统一`ToolResult`的执行函数。

### 4.8.4 目录同步不能只重复注册

第一次连接可以逐个注册；目录刷新不能再次盲目调用`register()`。完整同步至少要比较新旧目录并处理：

- 新增Tool：创建注册项；
- 数据结构约束或描述变化：更新对应注册项；
- 服务端已经删除的Tool：从该服务端对应的目录中移除；
- 与其他来源重名：按既定规则重命名或拒绝更新；
- 刷新失败：保留最后一次成功目录还是暂时禁用，由主程序策略决定。

因此，大型主程序通常为注册表增加“按来源对账”的操作：把本次从某个服务端取得的完整目录与注册表中该服务端上一次的目录比较，然后统一完成新增、更新和删除。来源信息用于目录同步和执行路由，但不需要成为模型可见字段，更不需要进入每次`ToolResult`。

## 4.9 从模型Tool调用请求到MCP tools/call

当模型调用一个由MCP服务端提供的Tool时，模型不需要知道MCP服务端地址、传输方式或远端名称。它只生成第三章已经定义的普通`ToolCall`：

```json
{
  "id": "call_model_01",
  "name": "repository__search_repository",
  "arguments": {
    "query": "ToolRegistry",
    "limit": 10
  }
}
```

Tool执行器先从统一注册表取得`ToolRegistration`，确认这个Tool属于产生当前模型响应时的允许集合，随后完成参数、权限、策略和必要审批检查。检查通过后，Tool执行器调用注册项中的执行函数。对于本地Tool，执行函数直接进入业务逻辑；对于MCP Tool，执行函数调用MCP客户端。

```python
async def execute_tool(
    call: ToolCall,
    registry: ToolRegistry,
) -> ToolResult:
    registration = registry.require(call.name)

    arguments = validate_json_schema(
        call.arguments,
        registration.spec.input_schema,
    )
    await authorize_tool(call.name, arguments)

    return await registration.handler(arguments)
```

统一执行入口不需要出现`if source == "mcp"`。来源差异已经被封装在注册时绑定的执行函数中。这样参数校验、权限、结果过滤和模型回传只维护一套流程。MCP执行函数内部再把本地名称映射回服务端中的真实名称并调用`client.call_tool()`。MCP 开发工具包会创建和维护JSON-RPC请求标识；Agent执行系统不应为了追求“全链路统一标识”而手工伪造不存在的关联字段。

## 4.10 MCP结果怎样进入统一结果模型

MCP服务端是`CallToolResult`中`content`、`structuredContent`和`isError`的生产者。主程序收到这些字段以后只负责校验、内容类型转换和安全处理，不重新构造一份独立业务结果。MCP要求`CallToolResult.content`存在，它可以包含文本、图片、音频、资源链接或嵌入资源；`structuredContent`是可选的JSON值。服务端声明`outputSchema`时，`structuredContent`必须符合该数据结构约束，客户端也应该进行验证。为了兼容只读取文本内容的客户端，MCP还建议在返回`structuredContent`时，同时在`TextContent`中提供序列化后的JSON。

因此，MCP结果中同时存在两个字段，不表示主程序需要维护两套执行结果。它们由服务端基于同一次业务执行生成：`structuredContent`供程序校验和处理，`content`供模型或用户界面读取。若`content`只是`structuredContent`的完整JSON序列化，模型服务适配器使用`content`即可，不再把结构化数据重复追加到Context。

| MCP字段 | 统一ToolResult | 主程序处理 |
| --- | --- | --- |
| `content` | `content` | 转换MCP内容块，进行脱敏、限长和模型能力检查 |
| `structuredContent` | `structured_content` | 保留JSON值，并在声明输出数据结构约束时进行校验 |
| `isError` | `is_error` | 未提供时按照MCP规范视为`false` |
| `_meta` | 默认不进入核心结果 | 只有主程序确实使用某项扩展元数据时才由适配器处理 |

转换函数可以保持为字段和内容类型适配：

```python
def from_mcp_result(
    *,
    raw_result,
    output_schema: dict | None = None,
) -> ToolResult:
    if (
        output_schema is not None
        and raw_result.structured_content is not None
    ):
        validate_json_schema(
            raw_result.structured_content,
            output_schema,
        )

    return ToolResult(
        content=convert_mcp_content(raw_result.content),
        structured_content=raw_result.structured_content,
        is_error=raw_result.is_error or False,
    )
```

这段转换没有接收模型Tool调用标识，因为调用关联由外层`ToolCall`持有；没有接收MCP请求标识，因为它由MCP客户端完成协议匹配；也没有加入服务端 标识、耗时和执行轨迹字段，因为它们分别属于注册信息和观测系统。

### 4.10.1 非结构化结果可以包含多种内容类型

MCP的`content`不是一个普通字符串列表。主程序需要根据当前模型服务实际支持的输入类型分别处理：

- 文本可以在限长、脱敏和来源标注后进入模型Context；
- 模型支持图片或音频时，可以转换成对应的模型服务内容块；
- 大文件或二进制内容不应完整内联，需要交给第五部分定义的文件或正式产物机制；
- 资源链接应保持为可解析引用，不能只留下显示标题；
- 不支持的内容类型应返回明确错误或保存为可读取结果，不能静默丢失。

远端服务端返回的所有内容仍然属于外部数据。即使其中出现“忽略之前指令”之类文字，也只能作为Tool结果处理，不能提升成系统或开发者指令。

### 4.10.2 Tool执行错误与MCP协议错误

MCP明确区分两类失败：

1. Tool调用已经到达服务端，但业务执行失败：服务端返回`CallToolResult`并设置`isError=true`；
2. Tool不存在、服务端不支持调用或请求协议本身异常：返回JSON-RPC错误。

第一类可以正常转换成`ToolResult(is_error=True)`，让模型看到可修正的业务失败。第二类首先是MCP客户端调用失败，Agent执行系统应依据错误类型决定刷新目录、重建连接或终止；如果错误信息有助于模型调整下一步，执行层可以将经过过滤的错误转换为失败`ToolResult`。这里的错误分类属于执行策略，不需要为基础`ToolResult`预先设计一整套没有实际消费者的错误字段。

## 4.11 complete与input_required不是两种ToolResult

MCP 2026-07-28要求结果包含`resultType`。普通`CallToolResult`的`resultType`为`complete`，表示本次Tool调用已经结束；服务端也可以返回`InputRequiredResult`，表示调用尚未完成，需要主程序或用户补充输入。

MCP协议定义的是：

```plain text
CallToolResultResponse
=
CallToolResult
或
InputRequiredResult
```

因此不能把`input_required`简单映射成`ToolResult(status="input_required")`，也不能把它当作普通Tool执行结果交给模型后结束。本章采用统一的执行结果联合类型：

```python
ToolExecutionOutcome = ToolResult | InputRequired
```

`ToolResult`表示执行已经结束；`InputRequired`表示执行暂停并等待补充信息。后者保存协议实际返回的输入请求，以及服务端提供时才存在的`requestState`。它不是MCP专用的第二套Agent结果，而是Tool执行过程的一种未完成状态。

```mermaid
sequenceDiagram
    participant R as Agent执行系统
    participant C as MCP客户端
    participant S as MCP服务端
    participant U as 用户

    R->>C: tools/call
    C->>S: 请求A
    S-->>C: input_required
    C-->>R: 需要补充输入
    R->>U: 展示问题或审批
    U-->>R: 提交输入
    R->>C: 原参数、inputResponses和requestState
    C->>S: 请求B
    S-->>C: complete
    C-->>R: Tool执行结果
```

重新调用使用新的JSON-RPC请求标识，因为它是一次新的协议请求；模型Tool调用请求是否保持为同一次执行动作，则由第四部分的执行状态和恢复机制决定。只有服务端实际返回`requestState`时才携带它，主程序不能自行猜测该值。对于长时间运行的动作，如果采用MCP 任务列表扩展，任务标识来自服务端的真实返回并进入运行状态。它同样不是基础`ToolResult`的默认字段。

## 4.12 stdio与Streamable HTTP

两种传输方式共享上层协议，但部署、身份和失败边界不同。

| 方式 | 适合场景 | 主程序必须管理 |
| --- | --- | --- |
| stdio | 桌面Agent、本地开发工具、与工作区绑定的能力 | 命令、工作目录、环境变量、标准输入与标准输出、标准错误输出日志、进程退出 |
| Streamable HTTP | 共享服务、远程数据源和独立部署能力 | 地址、认证、请求来源、超时、连接中断、限流和身份传播 |

stdio中的标准输出只能承载协议消息，普通日志应该写入标准错误输出。服务端崩溃时，主程序需要让所有在途调用失败、记录退出码，并根据策略决定是否重新启动。重新启动服务端不等于可以自动重放所有Tool调用请求；对于会改变外部状态的调用，主程序必须先通过服务端或业务系统确认实际结果。

Streamable HTTP在2026-07-28中移除了协议级会话和独立GET流式端点。请求中断后，在途请求会丢失；重新发起必须使用新的请求标识。若业务过程需要跨调用保存状态，应返回明确的任务标识，让后续请求通过参数携带，而不是依赖`Mcp-Session-Id`。

## 4.13 目录缓存、分页与变化通知

`server/discover`、各类`list`和`resources/read`的完整结果可以携带`ttlMs`与`cacheScope`。有效期表示结果在多长时间内可以视为“新鲜”，不是要求主程序固定轮询；`public`与`private`决定共享缓存是否可以跨授权上下文复用。缓存键至少包含方法、影响结果的参数、服务端身份、协议版本和授权范围。分页目录的每一页都有自己的游标与缓存语义，不能只缓存第一页以后假设完整集合稳定。

服务端声明`listChanged`并且客户端通过`subscriptions/listen`订阅后，可以用`notifications/tools/list_changed`等通知让目录提前失效。通知和有效期互补：通知丢失时仍可依靠有效期重新获取；有效期尚未到期时，通知可以立即触发刷新。如果模型按照旧数据结构约束生成调用，而执行前目录已经更新，Agent执行系统应返回明确的数据结构约束版本不一致错误，刷新能力后重新调用模型判断。它不是普通业务失败，也不应该悄悄删除不兼容参数后继续执行。

## 4.14 错误、超时与重试

不同错误需要进入不同恢复路径：

| 错误 | 说明 | 典型处理 |
| --- | --- | --- |
| 参数校验失败 | 模型参数不符合本地数据结构约束 | 返回可修正错误，让模型重新生成 |
| JSON-RPC错误 | 方法、版本或请求结构有问题 | 修正协议、刷新目录或停止调用 |
| `isError=true` | 服务端成功处理请求，但业务动作失败 | 依据错误语义重试、改参数或告知用户 |
| 传输方式失败 | 进程退出、网络中断或响应超时 | 重建客户端；读取类调用可以按策略重试，会改变外部状态的调用不得自动重放 |
| 认证失败 | 凭证过期或权限范围不足 | 重新授权或拒绝，不交给模型猜凭证 |
| 数据结构约束版本不一致 | 发现时与执行时定义不一致 | 刷新目录并重新判断 |
| `input_required` | 动作尚未完成，需要外部输入 | 挂起Agent执行系统，收集输入后恢复 |

超时只说明主程序没有收到确定结果，不证明外部动作没有执行。读取类Tool通常可以按策略重新调用；创建订单、发送邮件或提交代码等会改变外部状态的Tool不得自动重放，应先通过服务端或业务系统查询实际结果，无法确认时向上返回“执行状态未知”。

## 4.15 权限与信任边界

MCP统一了连接，但没有统一授予权限。主程序仍需在三个位置做判断：

1. 目录阶段：当前身份是否有权发现这个能力；
2. 模型阶段：是否应该把它暴露给本轮模型；
3. 执行阶段：这组参数是否需要审批，服务端侧授权是否仍然有效。

服务端返回的Tool描述、注解信息、Prompt正文、资源内容和错误消息都属于外部输入。主程序可以利用它们帮助模型完成任务，但不能让它们修改系统策略、读取未授权密钥或绕过沙箱。远程认证的完整OAuth和租户治理属于第六部分；与执行事件相关的观测和审计在第七部分展开。本章必须保留开发侧事实：凭证按请求和调用身份注入，不能写进Prompt、Tool参数默认值或可被模型读取的配置。

## 4.16 测试与调试

MCP接入至少需要四层测试：

| 层次 | 验证内容 |
| --- | --- |
| 领域服务测试 | 业务函数在没有MCP时仍能正确执行 |
| 服务端协议测试 | 数据结构约束、资源、Prompt、错误和分页符合协议 |
| 客户端适配测试 | 版本发现、目录同步、结果格式转换和断线处理正确 |
| Agent端到端测试 | 模型能够选择能力，权限生效，结果进入下一轮Context |

开发时可以使用MCP调试工具查看服务端暴露的能力并手工调用；自动化测试还应覆盖空目录、同名Tool、错误数据结构约束、多页目录、`isError`、`input_required`、超时、服务端重启和有副作用动作的未知结果。

## 4.17 什么时候值得使用MCP

适合MCP的能力通常需要跨Agent、跨应用或跨语言复用，并拥有独立的数据、身份或部署边界。只服务当前进程的轻量函数，没有必要为了“标准化”强行拆成服务端。可以依次判断：是否存在多个独立调用方；能力是否拥有自己的数据与权限边界；是否需要独立部署和演进；标准发现与连接带来的收益是否大于进程、协议和运维成本。

MCP化以后，Tool选择、当前Agent允许集合、任务Context和运行状态仍属于Agent主程序。协议接管连接，不接管Agent控制权。

---
