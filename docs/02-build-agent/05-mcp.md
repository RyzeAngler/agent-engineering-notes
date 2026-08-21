# 第五章MCP：标准化Agent与外部能力的连接

## 5.1 为什么需要MCP

### 5.1.1 问题不是模型不会调用函数，而是外部能力接入开始碎片化

在只有少量本地Tool时，应用自己维护函数注册和调用逻辑并不困难。问题出现在能力开始来自代码仓库、文件系统、数据库、开发工具和企业服务以后：每个Agent应用都需要理解不同系统的连接方式、能力定义和调用协议，同一套外部能力还会被不同应用重复接入。**Function Calling解决了模型怎样表达一次动作，却没有解决外部能力怎样以统一方式被不同AI应用发现和连接。**MCP（Model Context Protocol）正是为这个连接问题提出的开放协议，由Anthropic在**2024年11月25日**首次公开并开源。[1](#ref-1)

```mermaid
flowchart LR
    A["Agent A"] --> G1["Git 适配"]
    A --> D1["数据库适配"]
    B["Agent B"] --> G2["Git 适配"]
    B --> D2["数据库适配"]
```

如果两个Agent都需要访问同一个代码检索系统，在没有统一协议时，它们仍可能分别维护服务地址、请求结构、鉴权、错误处理和能力描述。问题不在于这些代码能不能写出来，而在于**连接关系本身无法复用**。

MCP 将这种关系改成标准协议连接：

```mermaid
flowchart LR
    A["Agent A"] --> C1["MCP 客户端"]
    B["Agent B"] --> C2["MCP 客户端"]
    C1 --> S["代码检索 MCP 服务端"]
    C2 --> S
```

代码检索服务内部可以继续使用 AST、BM25、向量检索或其他实现；Agent只需要理解 MCP 暴露出来的能力契约。**能力实现与能力消费不再通过某个项目里的私有连接代码耦合，而是通过协议耦合。**

### 5.1.2 从本地工具到外部能力

第四章已经解决了 Agent应用内部的工具生命周期：普通程序能力如何形成工具定义，模型如何通过函数调用机制提出动作，Agent执行引擎又如何完成参数校验、权限判断和真实执行。MCP 并不是替代这套机制，而是把能力边界继续向外推进。进程内工具很简单：定义一个 Python 函数，然后注册给Agent。问题出现在工具开始跨语言、跨进程、跨团队甚至跨环境之后。如果每个Agent都自行适配文件系统、数据库、Git、内部服务和第三方 API，就会产生大量重复连接代码。MCP 的价值在于把**能力提供方**和**Agent应用**之间的连接协议标准化。[8](#ref-8)

```mermaid
flowchart LR
    A["Agent / 宿主应用"] --> C["MCP 客户端"]
    C --> S1["Git MCP 服务端"]
    C --> S2["数据库 MCP 服务端"]
    C --> S3["内部服务 MCP 服务端"]
```

MCP 服务端可以提供三类核心能力：**工具、资源和提示词模板**。工具用于执行动作，资源用于提供可读取的上下文，提示词模板用于提供可复用的任务入口。三者解决的问题不同，因此不能把 MCP 简单理解成"远程工具调用"。

### 5.1.3 一次MCP调用经过哪些组件

一次 MCP 调用通常涉及**宿主应用、客户端和服务端**三类角色。宿主应用负责运行Agent，客户端负责按照 MCP 协议与外部能力通信，服务端负责真正提供能力。理解这三者的分工后，再看后面的服务端和客户端代码会更容易。

```mermaid
flowchart LR
    U["用户"] --> H["Agent / AI 应用"]
    H --> C1["MCP 客户端"]
    H --> C2["MCP 客户端"]
    C1 --> S1["代码检索 MCP 服务端"]
    C2 --> S2["知识库 MCP 服务端"]
```

#### 宿主应用负责运行Agent

宿主应用是用户真正运行和交互的 AI 应用，可以是代码Agent、IDE、桌面客户端，也可以是企业Agent平台。提示词、模型、执行循环、状态、记忆、权限策略和用户交互仍然属于宿主应用或Agent，MCP 不接管这些职责。

一个Agent可以同时拥有本地Tool和MCP Tool：

```mermaid
flowchart TB
    A["Agent"] --> B["本地工具"]
    A --> C["MCP 工具"]
    A --> D["提示词"]
    A --> E["模型"]
    A --> F["状态"]
    A --> G["执行循环"]
```

因此，接入一个 MCP 服务端并不会自动得到一个 Agent。MCP 只是宿主应用获取外部能力的一种标准方式。

#### 客户端负责连接外部能力

MCP 客户端通常存在于宿主应用内部，负责与目标服务端通信、发现服务能力、读取资源、获取提示词模板，并发起工具调用。模型通常不会直接拼接 MCP 的 JSON-RPC 请求，也不会直接维护 HTTP 连接。

这里实际上存在两层不同协议：

```mermaid
flowchart LR
    M["模型"] <-->|"函数调用 / 工具调用"| R["Agent执行引擎"]
    R <-->|"MCP"| S["MCP 服务端"]
```

模型产生的工具调用不会自动发送给 MCP 服务端。Agent执行引擎仍需要知道这项能力来自本地还是 MCP；如果来自 MCP，再把调用交给对应的 MCP 客户端。

#### 服务端负责提供能力

MCP 服务端的职责不是重新实现业务逻辑，而是把已有系统能力按照 MCP 协议暴露出去。例如代码检索系统本身可能已经存在：

```mermaid
flowchart TB
    A["代码仓库"] --> B["AST 解析"]
    B --> C["代码索引"]
    C --> D["BM25 / 向量检索"]
    D --> E["search_code()"]
```

MCP 服务端 最合理的位置是在最外层增加协议适配：

```mermaid
flowchart LR
    C["MCP 客户端"] --> M["MCP 服务端"] --> S["search_code()"] --> I["Code Index"]
```

这样业务函数仍然可以被普通 Python 代码、HTTP 服务或其他接口复用。**MCP 服务端 应该包装业务能力，而不是让业务能力反过来依赖 MCP。**

#### 宿主应用、客户端和服务端如何配合

**MCP 服务端**负责把某个系统的能力按照 MCP 协议提供出去；**MCP 客户端**负责连接服务端、协商能力、发现可用能力并发起调用。Agent本身不需要知道目标能力是 Python 函数、Java 服务还是远程 SaaS。宿主应用和客户端会把这些外部能力整理成 Agent可以统一使用的工具、资源或提示词模板。这种解耦使能力可以独立开发、升级和复用。

## 5.2 服务端：把已有能力接入MCP

下面沿用代码检索场景完整实现一个 MCP 服务端。示例不会伪造生产环境中的 AST、BM25 或向量索引，而是先用一个可以独立运行的最小检索函数代表真实业务能力。生产系统只需要替换底层检索实现，MCP 的封装关系不会因此改变。本节按照 MCP 2026-07-28 规范和 Python SDK 2.x 整理，资料访问时间为 2026 年 8 月；协议规范与 SDK 实现不是同一层，代码只对指定 SDK 版本负责。高层服务端类和装饰器的具体名称也可能随 SDK 版本变化，应以对应版本文档为准。[2](#ref-2)

### 5.2.1 先保留原有业务函数

首先完全不考虑 MCP：

```python
from pathlib import Path


REPOSITORY = Path("./demo-repo").resolve()


def search_code(query: str, limit: int = 5) -> list[dict]:
    results = []

    for file_path in REPOSITORY.rglob("*.py"):
        text = file_path.read_text(
            encoding="utf-8",
            errors="ignore",
        )

        for line_number, line in enumerate(text.splitlines(), start=1):
            if query.lower() not in line.lower():
                continue

            results.append(
                {
                    "path": str(file_path.relative_to(REPOSITORY)),
                    "line": line_number,
                    "content": line.strip(),
                }
            )

            if len(results) >= limit:
                return results

    return results
```

它仍然只是第四章定义的"程序能力"。直接调用 `search_code("ToolBase")` 就可以工作，不需要模型，也不需要 MCP。

### 5.2.2 再把函数注册为MCP工具

安装官方 SDK：

```bash
pip install "mcp[cli]"
```

然后增加 MCP 协议层：

```python
from pathlib import Path
from typing import Annotated

from mcp.server import MCPServer
from pydantic import Field


REPOSITORY = Path("./demo-repo").resolve()
mcp = MCPServer("code-search")


def search_code(query: str, limit: int = 5) -> list[dict]:
    results = []

    for file_path in REPOSITORY.rglob("*.py"):
        text = file_path.read_text(
            encoding="utf-8",
            errors="ignore",
        )

        for line_number, line in enumerate(text.splitlines(), start=1):
            if query.lower() not in line.lower():
                continue

            results.append(
                {
                    "path": str(file_path.relative_to(REPOSITORY)),
                    "line": line_number,
                    "content": line.strip(),
                }
            )

            if len(results) >= limit:
                return results

    return results


@mcp.tool()
def search_repository(
    query: Annotated[
        str,
        Field(min_length=2, description="需要在代码仓库中检索的内容"),
    ],
    limit: Annotated[
        int,
        Field(ge=1, le=20, description="最多返回多少条结果"),
    ] = 5,
) -> list[dict]:
    """在当前代码仓库中检索相关代码。"""
    return search_code(query=query, limit=limit)


if __name__ == "__main__":
    mcp.run(
        transport="streamable-http",
        json_response=True,
    )
```

`@mcp.tool()` 并没有改变真正执行检索的业务函数，它只是把 `search_repository` 注册为 MCP Tool。SDK 会根据函数名称、说明、类型标注和参数约束生成 Tool的输入 Schema。客户端随后通过 `tools/list` 发现它，通过 `tools/call` 调用它。2026-07-28 规范仍要求 Tool 使用 JSON Schema 描述输入，并明确区分能力发现与具体调用。[3](#ref-3)

这时第四章的链路变成：

```mermaid
flowchart LR
    A["业务能力"] --> S["MCP 服务端"]
    S --> T["MCP 工具定义"]
    T --> C["MCP 客户端"]
    C --> R["Agent工具"]
    R --> M["模型可用的工具定义"]
```

MCP 工具最终仍然需要由宿主应用转换成当前模型接口能够理解的工具定义。MCP 解决的是能力来源与连接方式，不会取代模型侧的函数调用机制。

### 5.2.3 工具、资源和提示词模板分别解决什么问题

MCP 服务端不只可以暴露工具。当前规范的三种核心服务能力分别是工具、资源和提示词模板，而且官方明确区分了它们的控制权：工具主要由模型控制，资源由应用控制，提示词模板由用户控制。[4](#ref-4)

| 能力 | 主要用途 | 主要控制方 |
| --- | --- | --- |
| 工具 | 执行动作或动态查询 | 模型 |
| 资源 | 提供可以装入上下文的数据 | 应用 |
| 提示词模板 | 提供可复用的任务模板 | 用户 |

这三种能力底层都可能由 Python 函数实现，但**协议语义不同**。不能因为实现形式相似，就把资源和提示词模板也理解成工具。

## 5.3 客户端：把MCP能力接进Agent

有了服务端以后，再看宿主应用内部的客户端。Python SDK 2.x 提供了高层 `Client` 类，可以直接连接 HTTP 地址，也可以连接进程内的 `MCPServer`。[5](#ref-5)

### 5.3.1 发现并调用服务端工具

```python
import asyncio

from mcp import Client


async def main():
    async with Client("http://127.0.0.1:8000/mcp") as client:
        result = await client.list_tools()

        for tool in result.tools:
            print(tool.name)
            print(tool.description)
            print(tool.input_schema)

        search_result = await client.call_tool(
            "search_repository",
            {
                "query": "ToolBase",
                "limit": 3,
            },
        )

        print(search_result.content)


if __name__ == "__main__":
    asyncio.run(main())
```

`list_tools()` 得到的不是服务端的 Python 函数对象，而是名称、描述、输入 Schema 等协议数据。真正调用时，Client 通过 MCP 的 `tools/call` 把 Tool名称和参数发送到 Server，Server 再定位已经注册的 Tool 并执行真实函数。

因此一次完整 Tool 链路是：

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as Agent执行引擎
    participant M as 模型
    participant C as MCP 客户端
    participant S as MCP 服务端

    U->>A: 分析 ToolBase 的实现
    A->>C: list_tools
    C->>S: tools/list
    S-->>C: search_repository Schema
    C-->>A: MCP Tool
    A->>M: Prompt + Tool Schema
    M-->>A: 调用 search_repository
    A->>C: call_tool
    C->>S: tools/call
    S-->>C: 检索结果
    C-->>A: Tool Result
    A->>M: 检索结果
    M-->>A: 继续分析
```

模型生成工具调用后，Agent执行引擎还需要根据工具来源选择执行路径：本地工具走本地执行器，MCP 工具交给对应的客户端。这个映射关系通常应该保存在工具注册表或工具对象的来源信息中，而不是让模型自己判断某个工具属于哪个服务端。

### 5.3.2 客户端连接服务端时发生了什么

在本文采用的 Python SDK 2.x 版本中，连接和版本协商由高层封装。开发者通常不需要手动调用 `initialize()`：进入 `async with` 时，客户端会按当前协议与兼容策略建立连接；连接完成后，可以读取协议版本和服务端能力，再继续发现和调用工具。旧客户端或旧服务端可能仍然使用早期握手流程，因此这不是所有 MCP 实现都适用的固定调用顺序。[7](#ref-7)

```python
import asyncio

from mcp import Client


async def main():
    async with Client("http://127.0.0.1:8000/mcp") as client:
        print("协议版本：", client.protocol_version)
        # 协议版本： 2026-07-28

        print("服务端能力：", client.server_capabilities)
        # 服务端能力： ServerCapabilities(...)

        tools = await client.list_tools()

        for tool in tools.tools:
            print(tool.name)
            # search_repository


asyncio.run(main())
```

`ServerCapabilities(...)` 表示当前服务端实际声明的能力集合。不同服务端可能只提供工具，也可能同时提供资源和提示词模板，因此具体内容会随服务端实现而变化。

截至 2026-08-20，MCP 2026-07-28 规范的现代请求路径不再要求先完成 `initialize / initialized` 握手，也不再依赖 `Mcp-Session-Id` 维持协议级会话。每个请求会携带协议版本和客户端能力；客户端如果需要提前了解服务端支持什么，可以调用 `server/discover`。这段描述针对该版本规范，不应反推为旧客户端和所有 SDK 都采用相同流程。[6](#ref-6)

```mermaid
sequenceDiagram
    participant C as MCP 客户端
    participant S as MCP 服务端

    C->>S: server/discover（可选）
    S-->>C: 支持的版本与能力
    C->>S: tools/list + 请求元数据
    S-->>C: Tool 列表
    C->>S: tools/call + 请求元数据
    S-->>C: Tool Result
```

截至本文资料访问日期，Python SDK 2.x同时处理现代协议和旧版本兼容：高层 `Client` 会优先探测现代服务端，并可以按兼容策略回退到旧版握手机制。具体回退行为属于 SDK 实现，不是 MCP 协议本身的要求。[7](#ref-7)

## 5.4 资源与提示词模板：除了工具，MCP还能提供什么

工具是 Agent工程中最常见的 MCP 能力，但资源和提示词模板不是为了"把协议凑完整"才存在。它们解决的是工具不适合承担的另外两类问题：**应用如何获得可管理的外部上下文，以及用户如何选择外部系统提供的标准任务入口。**

### 5.4.1 资源：把外部数据放进Agent上下文

假设代码审查Agent 每次开始工作前都需要了解当前仓库的 README。这份信息已经由应用明确知道需要使用，没有必要让模型先猜测"要不要调用 `read_readme`"。更自然的做法是把它作为资源暴露：

```python
@mcp.resource("repo://project-guide")
def read_project_guide() -> str:
    """读取当前仓库的项目说明。"""
    path = REPOSITORY / "README.md"

    if not path.exists():
        return "当前仓库没有 README.md"

    return path.read_text(
        encoding="utf-8",
        errors="ignore",
    )
```

`repo://project-guide` 是对外稳定的资源标识，客户端不需要知道服务端机器上的真实文件路径。底层数据也不一定来自文件，同一个资源完全可以读取数据库、对象存储或内部 API。

资源还支持带参数的模板。例如把 Git 提交信息作为一类动态资源：

```python
import subprocess


@mcp.resource("repo://commit/{revision}")
def read_commit(revision: str) -> str:
    """读取指定 Git 提交的变更摘要。"""
    result = subprocess.run(
        [
            "git",
            "show",
            "--stat",
            "--format=fuller",
            revision,
        ],
        cwd=REPOSITORY,
        capture_output=True,
        text=True,
        check=True,
        timeout=5,
    )

    return result.stdout
```

客户端可以通过 `resources/list` 获取固定资源，通过 `resources/templates/list` 发现资源模板，再通过 `resources/read` 读取具体内容。资源可以由应用直接选择、检索、裁剪后再放入模型上下文；它不会自动进入模型上下文。[4](#ref-4)

```python
async def load_project_context(client: Client) -> str:
    resources = await client.list_resources()

    for resource in resources.resources:
        print(resource.name, resource.uri)

    result = await client.read_resource(
        "repo://project-guide"
    )

    texts = []
    for content in result.contents:
        if hasattr(content, "text"):
            texts.append(content.text)

    return "\n".join(texts)
```

宿主应用再决定如何使用这份内容：

```python
project_context = await load_project_context(client)

messages = [
    {
        "role": "system",
        "content": "你负责审查当前代码仓库中的代码变更。",
    },
    {
        "role": "user",
        "content": f"当前项目开发说明：\n\n{project_context}",
    },
    {
        "role": "user",
        "content": user_request,
    },
]
```

完整关系是：

```mermaid
flowchart LR
    A["宿主应用"] --> C["MCP 客户端"]
    C -->|"resources/read"| S["MCP 服务端"]
    S --> R["项目资源"]
    R --> C
    C --> A
    A --> X["组装模型上下文"]
    X --> M["模型"]
```

这里最重要的判断不是"资源是否只读"。很多只读查询依然非常适合做工具。真正的区别是：**谁应该决定什么时候获取这份信息。** 如果宿主应用已经知道当前任务必须加载项目规范，使用资源更自然；如果模型分析到一半才发现需要搜索某个类的实现，使用工具更自然。

**MCP 资源不是 RAG，也不是记忆。** MCP 只标准化"这份上下文数据如何被寻址、发现和读取"。至于固定加载、用户选择、关键词检索、向量召回还是裁剪后再进入上下文，仍由宿主应用的上下文管理逻辑决定。

### 5.4.2 提示词模板：把常用任务入口交给用户

提示词模板解决的是另一类问题：外部能力提供方除了告诉 Agent"我有哪些数据和工具"，还可以告诉用户"这些能力通常应该怎样组合使用"。例如代码服务可以提供一个代码变更审查模板：

```python
@mcp.prompt()
def review_change(target: str) -> str:
    """生成代码变更审查任务模板。"""
    return f"""
请审查 {target} 的代码变更。

重点检查：
1. 是否存在明显逻辑错误；
2. 边界条件是否完整；
3. 异常是否被正确处理；
4. 是否破坏已有接口行为；
5. 是否存在不必要的复杂设计；
6. 是否符合当前项目开发规范。

不要只做代码风格检查。
发现问题时说明具体位置、原因和修改建议。
""".strip()
```

这个函数不会执行代码审查。它只是注册了一份可以被 `prompts/list` 发现、通过 `prompts/get` 获取的标准任务模板。官方规范把提示词模板定义为由用户主动选择的能力，典型交互形式包括斜杠命令、命令面板、菜单项和按钮，而不是由模型在Agent 执行循环中自动选择。[4](#ref-4)

客户端可以这样获取：

```python
async def load_review_prompt(
    client: Client,
    target: str,
):
    prompts = await client.list_prompts()

    for prompt in prompts.prompts:
        print(prompt.name, prompt.description)

    return await client.get_prompt(
        "review_change",
        {"target": target},
    )
```

`prompts/get` 返回的是一组按角色组织的模型输入内容，每一项都包含角色和具体内容。宿主应用将这些内容并入当前任务的模型上下文，再交给模型继续处理。

因此，提示词模板的作用更接近：

```mermaid
flowchart TB
    U["用户选择代码变更审查"] --> H["宿主应用调用 prompts/get"]
    H --> P["获得代码审查任务内容"]
    P --> A["并入当前任务的模型上下文"]
```

而不是：

```mermaid
flowchart TB
    M["模型自己搜索提示词模板"] --> S["自动切换系统提示词"]
```

**MCP 提示词模板也不是 Agent系统提示词仓库。** 它更接近由服务能力提供方维护、由用户显式选择的标准任务入口。宿主应用可以把它与自己的系统提示词、当前上下文和工具集合继续组合。

### 5.4.3 一个Agent如何组合使用三种能力

把上面的代码审查场景组合起来，Server 现在提供：

```mermaid
flowchart LR
    S["代码检索 MCP 服务"] --> P["提示词模板<br/>review_change"]
    S --> R["资源<br/>repo://project-guide"]
    S --> T["工具<br/>search_repository"]
```

Agent的完整执行顺序是：

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as 宿主应用
    participant C as MCP 客户端
    participant S as MCP 服务端
    participant M as 模型

    U->>A: 选择"代码变更审查"
    A->>C: get_prompt(review_change)
    C->>S: prompts/get
    S-->>C: 审查任务模板
    C-->>A: 按角色组织的任务内容

    A->>C: read_resource(repo://project-guide)
    C->>S: resources/read
    S-->>C: 项目开发说明
    C-->>A: 资源内容

    A->>A: 组装任务指令、项目上下文和可用工具
    A->>M: 本轮模型输入

    M-->>A: 调用 search_repository
    A->>C: call_tool(search_repository)
    C->>S: tools/call
    S-->>C: 代码搜索结果
    C-->>A: Tool Result

    A->>M: 返回搜索结果
    M-->>A: 继续审查
```

三种能力在同一个 Agent中分别解决不同问题：

| 能力 | 在代码审查中的作用 | 什么时候使用 |
| --- | --- | --- |
| 提示词模板 | 定义"这次审查应该怎么做" | 用户选择任务入口时 |
| 资源 | 提供"应该依据哪些项目规范" | 宿主应用构造模型上下文时 |
| 工具 | 提供"为了完成审查还能执行什么动作" | 模型推理过程中按需调用 |

这也是 MCP 为什么没有把所有能力都统一设计成工具：**它们进入 Agent运行流程的时机和控制权不同。**

## 5.5 本地运行还是远程部署：MCP 的两种连接方式

MCP 把工具、资源、提示词模板等上层语义与底层传输方式分开。同一个 MCP 服务端既可以作为宿主应用启动的本地子进程运行，也可以作为独立 HTTP 服务部署。下面分别给出两套可以直接运行的完整示例，两套示例都提供同一个 `search_repository` 工具，区别只在连接方式。

先安装官方 Python SDK：

```bash
pip install mcp
```

### 5.5.1 本地进程：通过标准输入输出连接

标准输入输出模式中，宿主应用通过 MCP 客户端启动一个本地服务端子进程，双方直接通过标准输入和标准输出交换协议数据，不需要监听网络端口。[2](#ref-2)

```mermaid
flowchart LR
    A["宿主应用"] --> C["MCP 客户端"]
    C -->|"启动 server.py"| S["MCP 服务端进程"]
    C <-->|"stdin / stdout"| S
```

完整项目只有两个文件：

```plain text
mcp-stdio-demo/
├── server.py
└── client.py
```

`server.py` 定义一个可以实际调用的 `search_repository` 工具，并使用标准输入输出运行 MCP 服务端：

```python
from mcp.server import MCPServer


mcp = MCPServer("code-search")

CODE_INDEX = [
    {
        "path": "src/tools.py",
        "content": "class ToolBase: pass",
    },
    {
        "path": "src/runtime.py",
        "content": "class AgentRuntime: pass",
    },
    {
        "path": "src/memory.py",
        "content": "class MemoryStore: pass",
    },
]


@mcp.tool()
def search_repository(
    query: str,
    limit: int = 5,
) -> dict[str, list[str]]:
    """根据关键词在代码索引中检索文件。"""
    keyword = query.lower()

    matches = [
        item["path"]
        for item in CODE_INDEX
        if keyword in item["path"].lower()
        or keyword in item["content"].lower()
    ]

    return {
        "matches": matches[:limit],
    }


if __name__ == "__main__":
    mcp.run(transport="stdio")
```

`client.py` 不需要提前启动服务端。客户端通过 `StdioServerParameters` 指定要启动的 Python 文件，建立连接后先发现工具，再实际调用 `search_repository`：

```python
import asyncio
import sys
from pathlib import Path

from mcp import Client, StdioServerParameters
from mcp.client.stdio import stdio_client


SERVER_FILE = Path(__file__).with_name("server.py")


async def main():
    server = StdioServerParameters(
        command=sys.executable,
        args=[str(SERVER_FILE)],
    )

    async with Client(stdio_client(server)) as client:
        tools = await client.list_tools()
        print([tool.name for tool in tools.tools])
        # ['search_repository']

        result = await client.call_tool(
            "search_repository",
            {
                "query": "ToolBase",
                "limit": 3,
            },
        )

        print(result.structured_content)
        # {'matches': ['src/tools.py']}


if __name__ == "__main__":
    asyncio.run(main())
```

进入项目目录后只需要运行客户端：

```bash
python client.py
```

执行 `client.py` 时，`stdio_client(...)` 会创建 `server.py` 子进程，并通过它的标准输入和标准输出完成 MCP 通信。客户端退出后，这条连接随之关闭，服务端子进程也结束。因此这种方式的核心不是"本机地址访问"，而是**客户端直接管理一个本地能力进程的生命周期**。它很适合文件系统、Git、命令行工具、本地数据库和 IDE 本地能力。

### 5.5.2远程服务：通过Streamable HTTP连接

当 MCP 能力需要被多个应用共享，或者服务端本身需要独立部署、独立扩缩容时，更适合通过 Streamable HTTP 提供网络接口。高层 `Client` 接收 URL 时，会使用 Streamable HTTP 连接该服务。[2](#ref-2)

```mermaid
flowchart LR
    A1["Agent A"] --> H["HTTP 地址"]
    A2["Agent B"] --> H
    A3["Agent C"] --> H
    H --> S["MCP 服务端"]
```

为了让这个例子可以独立复制运行，仍然从完整的两个文件开始：

```plain text
mcp-http-demo/
├── server.py
└── client.py
```

`server.py` 提供与前一个例子完全相同的 `search_repository` 工具，只把服务端的运行方式改为 Streamable HTTP：

```python
from mcp.server import MCPServer


mcp = MCPServer("code-search")

CODE_INDEX = [
    {
        "path": "src/tools.py",
        "content": "class ToolBase: pass",
    },
    {
        "path": "src/runtime.py",
        "content": "class AgentRuntime: pass",
    },
    {
        "path": "src/memory.py",
        "content": "class MemoryStore: pass",
    },
]


@mcp.tool()
def search_repository(
    query: str,
    limit: int = 5,
) -> dict[str, list[str]]:
    """根据关键词在代码索引中检索文件。"""
    keyword = query.lower()

    matches = [
        item["path"]
        for item in CODE_INDEX
        if keyword in item["path"].lower()
        or keyword in item["content"].lower()
    ]

    return {
        "matches": matches[:limit],
    }


if __name__ == "__main__":
    mcp.run(
        transport="streamable-http",
        host="127.0.0.1",
        port=8000,
        stateless_http=True,
        json_response=True,
    )
```

这里的服务端拥有独立生命周期。启动以后，默认 MCP 接口位于 `http://127.0.0.1:8000/mcp`。

`client.py` 只需要知道服务地址，不负责启动服务端进程：

```python
import asyncio

from mcp import Client


async def main():
    async with Client("http://127.0.0.1:8000/mcp") as client:
        tools = await client.list_tools()
        print([tool.name for tool in tools.tools])
        # ['search_repository']

        result = await client.call_tool(
            "search_repository",
            {
                "query": "ToolBase",
                "limit": 3,
            },
        )

        print(result.structured_content)
        # {'matches': ['src/tools.py']}


if __name__ == "__main__":
    asyncio.run(main())
```

这一次需要先独立启动服务端：

```bash
python server.py
```

再在另一个终端运行客户端：

```bash
python client.py
```

两种连接方式中，工具定义、`list_tools()`、`call_tool()` 和工具返回结果都没有变化。真正变化的是**谁负责服务端生命周期，以及协议数据通过什么通道传输**：标准输入输出模式由客户端创建并管理本地子进程；Streamable HTTP 模式中服务端独立运行，客户端只通过网络地址访问它。

截至 2026-08-20，MCP 2026-07-28 规范把现代 HTTP MCP 定义为更偏向无状态的请求/响应协议：每个请求自身携带协议信息，可以落到任意服务副本；旧版 HTTP+SSE 传输已经进入弃用周期。部署时仍需根据客户端和 SDK 版本保留兼容路径。[6](#ref-6)

```mermaid
flowchart LR
    C["MCP 客户端"] --> L["负载均衡器"]
    L --> S1["MCP 服务端 1"]
    L --> S2["MCP 服务端 2"]
    L --> S3["MCP 服务端 3"]
```

协议无状态不代表业务不能有状态。长任务或多步骤业务仍然可以显式返回 `task_id`、`run_id`、`cursor` 等句柄，让后续工具调用继续携带。变化只是：这些状态属于业务协议，而不是隐藏在 MCP 传输会话里。

## 5.6企业里的MCP服务多了以后怎么办

当企业内部出现大量 MCP 服务端，Client 直接连接所有 Server 会再次产生治理问题：

- Server 地址和版本如何管理
- 谁可以发现哪些能力
- 身份如何透传
- 是否允许跨租户访问
- 工具调用如何限流
- 敏感参数如何审计
- 服务端升级后如何兼容旧 Agent

因此可以在客户端和服务端之间增加 MCP 网关：

```mermaid
flowchart LR
    A["Agent"] --> C["MCP 客户端"]
    C --> G["MCP 网关"]
    G --> S1["MCP 服务端 A"]
    G --> S2["MCP 服务端 B"]
    G --> S3["MCP 服务端 C"]
    G --- P["认证 / 策略 / 路由 / 审计 / 限流"]
```

网关可以统一认证、路由、审计、策略和服务治理，但这些是企业基础设施能力，**不能反过来定义成 MCP 协议的一部分**。

### 5.6.1为什么会需要统一网关

单个Agent直接连接一个代码检索 MCP 服务端时，没有必要引入网关。真正出现治理需求，是企业内部逐渐出现代码检索、知识库、文件、数据库、记忆系统和内部业务服务等大量 MCP 服务端以后。

```mermaid
flowchart LR
    A["Agent / 宿主应用"] --> C["MCP 客户端"]
    C --> G["MCP 网关"]
    G --> S1["代码检索 MCP 服务端"]
    G --> S2["知识库 MCP 服务端"]
    G --> S3["记忆 MCP 服务端"]
    G --> S4["其他 MCP 服务端"]
    G --- P["鉴权 / 路由 / 限流 / 审计 / 监控"]
```

这时网关更适合集中处理：

- 服务注册与地址管理
- 身份认证与权限策略
- 多租户隔离
- 版本与流量路由
- 限流、熔断与超时
- 调用日志和审计
- 统一指标与链路观测

这些能力和 MCP 服务端自己提供工具、资源、提示词模板是两个层次。服务端关心"我提供什么能力以及如何执行"，网关关心"企业中的这些服务如何被安全、稳定地访问"。

### 5.6.2新版协议给网关治理带来了什么

2026-07-28 的 Streamable HTTP 请求要求在 HTTP 请求头中暴露当前 MCP 方法，并在适用时暴露能力名称，例如：

```plain text
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: search_repository
```

因此网关、限流器或 WAF 不必先解析完整的 JSON-RPC 请求体，就能够基于协议版本、方法和工具名称完成路由、鉴权、计量或指标聚合。官方 2026-07-28 发布说明明确把这种基于请求头的路由作为新版本的核心工程改进之一。[6](#ref-6)

例如：

```mermaid
flowchart LR
    C["MCP 客户端"] --> G["MCP 网关"]
    G -->|"search_repository"| S1["Code Search"]
    G -->|"query_memory"| S2["Memory"]
    G -->|"query_docs"| S3["Knowledge"]
    G --- A["Auth"]
    G --- R["Rate Limit"]
    G --- O["Observability"]
    G --- P["Policy"]
```

### 5.6.3网关应该怎么设计：统一治理，不改变模型看到的能力

企业里真正需要的 MCP 网关，不只是把多个服务端放到一个地址后面。它通常需要同时承担两类职责：一类是**能力目录**，知道平台里有哪些工具、它们来自哪个 MCP 服务端；另一类是**请求治理**，在一次真实调用发生时完成服务定位、权限判断、限流、审计和转发。

从客户端看，网关本身仍然表现为一个 MCP 服务端；从网关内部看，它又需要连接多个上游 MCP 服务端。因此更准确的结构是：

```mermaid
flowchart LR
    A["Agent / 宿主应用"] --> C["MCP 客户端"]
    C --> G["MCP 网关"]
    G --> R["能力目录"]
    G --> P["权限 / 限流 / 审计"]
    G --> S1["代码检索 MCP 服务端"]
    G --> S2["知识库 MCP 服务端"]
    G --> S3["记忆 MCP 服务端"]
```

#### 先建立能力目录

网关首先需要保存"**对外暴露的能力名称**"与"**真实上游服务**"之间的映射。最小结构可以是：

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class ToolRoute:
    public_name: str
    upstream_url: str
    upstream_name: str


TOOL_ROUTES = {
    "search_repository": ToolRoute(
        public_name="search_repository",
        upstream_url="http://code-mcp:8000/mcp",
        upstream_name="search_repository",
    ),
    "query_memory": ToolRoute(
        public_name="query_memory",
        upstream_url="http://memory-mcp:8000/mcp",
        upstream_name="query_memory",
    ),
}
```

这里最重要的是把两个概念分开：`public_name` 是 Agent 和模型看到的稳定能力名称；`upstream_url` 和 `upstream_name` 是基础设施路由信息，只由网关维护。模型不需要知道 `search_repository` 实际部署在哪个服务、哪个 Pod 或哪台机器上。

实际系统里，这份目录通常不是手写字典，而是由服务注册、配置中心或平台数据库维护。网关可以定期连接各个上游 MCP 服务端，通过 `tools/list` 获取工具定义，再把工具名称、描述、输入 Schema、来源服务和权限元数据写入统一目录。

```mermaid
flowchart LR
    S1["代码检索服务"] -->|"tools/list"| G["MCP 网关"]
    S2["知识库服务"] -->|"tools/list"| G
    S3["记忆服务"] -->|"tools/list"| G
    G --> R["统一能力目录"]
    R --> C["返回给 MCP 客户端"]
```

#### `tools/list` 返回的是聚合后的能力

客户端连接网关后调用 `tools/list`，网关不应该只返回一个 `call_mcp`。它应该根据当前用户、租户和权限，从能力目录中筛选出真正允许使用的工具，再把这些工具原本的名称、描述和参数Schema 返回给客户端。

例如代码Agent 最终仍然可以看到：

```plain text
search_repository
read_file
query_memory
```

模型继续按照第四章的方法理解这些工具并产生工具调用。至于 `search_repository` 来自代码检索服务，`query_memory` 来自记忆服务，这些信息不进入模型决策。

#### `tools/call` 到达网关后再做路由

真正调用发生时，网关根据工具名称查能力目录，然后完成权限检查并转发到目标 MCP 服务端。核心逻辑可以抽象成：

```python
async def route_tool_call(
    tool_name: str,
    arguments: dict,
    identity,
):
    route = TOOL_ROUTES.get(tool_name)
    if route is None:
        raise LookupError(f"unknown tool: {tool_name}")

    authorize(
        identity=identity,
        tool_name=tool_name,
        arguments=arguments,
    )

    async with Client(route.upstream_url) as upstream:
        return await upstream.call_tool(
            route.upstream_name,
            arguments,
        )
```

这段代码只展示核心职责，真实网关还会在转发前后增加租户隔离、限流、超时、熔断、审计记录和链路追踪。关键边界不变：**模型负责选择语义工具，网关负责把这个工具调用送到正确的服务端。**

2026-07-28 规范进一步让这件事更容易实现。Streamable HTTP 请求会携带 `Mcp-Method` 和 `Mcp-Name`，因此网关在处理 `tools/call` 时，可以直接从 HTTP 请求头知道当前方法和工具名称，不需要先解析完整 JSON-RPC 请求体才能做路由、限流或鉴权。[6](#ref-6)

```plain text
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: search_repository
```

于是一次调用可以按下面的顺序执行：

```mermaid
sequenceDiagram
    participant A as Agent
    participant C as MCP 客户端
    participant G as MCP 网关
    participant R as 能力目录
    participant S as 代码检索 MCP 服务端

    A->>C: 调用 search_repository
    C->>G: tools/call<br/>Mcp-Name: search_repository
    G->>R: 查询能力来源
    R-->>G: code-mcp / search_repository
    G->>G: 权限、限流、审计
    G->>S: tools/call(search_repository)
    S-->>G: Tool Result
    G-->>C: Tool Result
    C-->>A: 返回执行结果
```

#### 同名工具需要在目录层消歧

多个 MCP 服务端可能出现同名工具。例如代码服务和知识库服务都暴露一个 `search`。网关不能等到模型调用以后才猜它应该去哪个服务端，而应该在能力目录建立时就处理冲突。

一种简单做法是在发生冲突时生成稳定的对外名称：

```python
TOOL_ROUTES = {
    "code_search": ToolRoute(
        public_name="code_search",
        upstream_url="http://code-mcp:8000/mcp",
        upstream_name="search",
    ),
    "knowledge_search": ToolRoute(
        public_name="knowledge_search",
        upstream_url="http://knowledge-mcp:8000/mcp",
        upstream_name="search",
    ),
}
```

这里改的是**网关对外的能力名称**，不是让模型额外传一个 `server` 参数。工具名称一旦确定，后续仍然按照普通 Tool 使用；网关负责把 `code_search` 还原成代码服务里的 `search`，再发送给真实上游。

#### 不要把基础设施路由重新交给模型

下面这种设计的问题不只是"工具太大"：

```plain text
call_mcp(server, tool, arguments)
```

它把本来已经可以由程序确定的三件事重新交给了模型：服务端选择、工具定位和底层路由。这样不仅增加模型决策复杂度，也让权限、审计和工具 Schema 都失去清晰边界。

网关更合理的职责是：**聚合能力目录、维护工具到上游服务的映射，并在调用发生时完成确定性的服务定位和治理。模型始终只面对业务语义明确的工具。**

## 5.7 MCP工具如何进入工具注册表并按需暴露给模型

接入一个 MCP 服务端之后，真正进入 Agent工程的第一步不是立刻把它的全部工具发送给模型，而是先把这些外部能力接入自己的**工具注册表**。工具注册表保存"平台现在有哪些能力、模型应该看到什么名字、能力来自哪个 MCP 服务端，以及真正调用时应该路由到哪里"。当前 MCP 规范中，客户端通过 `tools/list` 获取服务端当前可用工具，每个工具包含名称、说明和输入 Schema 等完整定义。工具名称只要求在**单个服务端内部唯一**；当客户端或代理聚合多个服务端时，如果出现同名工具，需要自行建立消歧策略。[3](#ref-3)因此，MCP 工具进入 Agent的完整过程应该是：**发现外部工具 → 写入工具注册表 → 权限过滤 → 按当前任务召回候选工具 → 把候选工具定义交给模型 → 模型提出调用 → 根据注册表里的来源信息路由回对应 MCP 服务端。**

假设企业平台已经连接 100 个 MCP 服务端，总共暴露 2000 个工具，不应该把 2000 份完整 Schema 每轮全部发送给模型。第四章已经介绍了工具预检索和工具搜索，这一节只解决它们如何与 MCP 来源信息真正接起来：

```mermaid
flowchart LR
    S1["MCP 服务端 A"] --> G["MCP 网关"]
    S2["MCP 服务端 B"] --> G
    S3["MCP 服务端 C"] --> G
    G --> R["Tool Registry"]
    R --> P["权限过滤"]
    P --> Q["Tool Retriever / Tool Search"]
    Q --> K["当前候选 Tool"]
    K --> M["模型"]
```

几个组件解决的问题应该明确分开：

| 机制 | 主要解决的问题 |
| --- | --- |
| MCP | 能力如何标准化连接 |
| MCP 网关 | 大量 MCP 服务如何统一治理 |
| Tool Registry | 平台有哪些 Tool、Schema 和来源 |
| Tool Retriever | 根据当前任务预先召回哪些候选 Tool |
| Tool Search | Agent运行过程中如何按需发现长尾 Tool |
| Function Calling | 模型最终如何表达一次具体调用 |

因此 MCP 越成功，平台能够连接的能力越多，工具注册表和工具路由反而越重要。**MCP 标准化的是能力来源，不负责决定每一轮模型应该看到完整能力集合中的哪一部分。**

### 5.7.1第一步：把MCP服务端的工具同步到工具注册表

工具注册表至少需要保存两类信息：一类是模型理解能力所需的名称、说明和参数Schema；另一类是程序执行调用所需的服务端地址和原始工具名称。后者不能交给模型生成。

一个最小的数据结构可以这样设计：

```python
from dataclasses import dataclass
from typing import Any


@dataclass(frozen=True)
class MCPToolSource:
    server_id: str
    endpoint: str
    upstream_name: str


@dataclass
class RegisteredTool:
    name: str
    description: str
    input_schema: dict[str, Any]
    source: MCPToolSource


TOOL_REGISTRY: dict[str, RegisteredTool] = {}
```

其中 `name` 是平台最终暴露给模型的工具名，`upstream_name` 是目标 MCP 服务端真正注册的工具名。两者允许不同，因为聚合多个服务端以后必须处理命名冲突。

下面把一个 MCP 服务端的工具同步进注册表：

```python
from mcp import Client


async def sync_mcp_server(
    server_id: str,
    endpoint: str,
) -> None:
    async with Client(endpoint) as client:
        cursor = None

        while True:
            result = await client.list_tools(cursor=cursor)

            for tool in result.tools:
                # 示例使用 server_id 前缀保证聚合后的名称唯一。
                # 生产系统也可以在配置中心维护更自然的业务别名。
                public_name = f"{server_id}.{tool.name}"

                TOOL_REGISTRY[public_name] = RegisteredTool(
                    name=public_name,
                    description=tool.description or "",
                    input_schema=tool.input_schema,
                    source=MCPToolSource(
                        server_id=server_id,
                        endpoint=endpoint,
                        upstream_name=tool.name,
                    ),
                )

            if result.next_cursor is None:
                break

            cursor = result.next_cursor
```

例如：

```python
await sync_mcp_server(
    server_id="code",
    endpoint="http://code-mcp:8000/mcp",
)

await sync_mcp_server(
    server_id="knowledge",
    endpoint="http://knowledge-mcp:8000/mcp",
)
```

如果两个服务端都存在一个名为 `search` 的工具，注册表里可以得到：

```plain text
code.search
knowledge.search
```

MCP 规范明确指出，工具名称的唯一性只限定在单个服务端范围内，聚合多个服务端的客户端或代理需要自行处理命名冲突，因此这种来源映射是聚合层必须解决的问题。[3](#ref-3)

### 5.7.2第二步：先做权限过滤，再做工具检索

注册表表示"平台知道哪些工具"，不代表这些工具都应该进入当前模型上下文。一次模型调用之前，先根据当前用户、租户、Agent 类型和环境做确定性过滤，再把剩余工具交给第四章介绍的 BM25、向量检索或混合检索机制召回 Top-K。

```python
def get_candidate_tools(
    user_id: str,
    tenant_id: str,
    task: str,
    top_k: int = 8,
) -> list[RegisteredTool]:
    allowed = [
        tool
        for tool in TOOL_REGISTRY.values()
        if authorize_tool(
            user_id=user_id,
            tenant_id=tenant_id,
            tool=tool,
        )
    ]

    return tool_retriever.search(
        query=task,
        candidates=allowed,
        top_k=top_k,
    )
```

这里顺序不能反过来。工具检索解决的是**哪些能力与当前任务相关**，权限过滤解决的是**当前调用方是否有权看到和使用这项能力**。没有权限的工具不应该因为检索命中而进入模型候选集合。召回结果再转换成当前模型接口所需的工具定义：

```python
def to_model_tools(
    tools: list[RegisteredTool],
) -> list[dict]:
    return [
        {
            "type": "function",
            "name": tool.name,
            "description": tool.description,
            "parameters": tool.input_schema,
        }
        for tool in tools
    ]
```

这样，工具注册表里可以有 2000 个能力，而某一轮模型可能只看到 5～10 个当前真正相关的工具。

### 5.7.3第三步：模型调用后，根据来源信息路由回MCP服务端

模型最终只返回工具名称和参数，例如：

```json
{
  "name": "code.search",
  "arguments": {
    "query": "ToolBase"
  }
}
```

Agent执行引擎不需要再让模型告诉系统"这个工具在哪个 MCP 服务端"。注册表已经保存了确定的来源信息：

```python
from mcp import Client


async def execute_registered_tool(
    tool_name: str,
    arguments: dict,
):
    tool = TOOL_REGISTRY.get(tool_name)
    if tool is None:
        raise LookupError(f"unknown tool: {tool_name}")

    source = tool.source

    async with Client(source.endpoint) as client:
        return await client.call_tool(
            source.upstream_name,
            arguments,
        )
```

因此模型调用 `code.search` 时，程序会从注册表确定：

```plain text
模型看到的名称     code.search
真实服务端         http://code-mcp:8000/mcp
真实工具名称       search
```

随后由 MCP 客户端向目标服务端发起 `tools/call`。当前 Python SDK 的 `list_tools()` 会返回完整工具定义，`call_tool(name, arguments)` 则负责真正调用目标工具。[5](#ref-5)

### 5.7.4完整运行链路

```mermaid
flowchart LR
    S1["代码 MCP 服务端"] --> D["tools/list"]
    S2["知识库 MCP 服务端"] --> D
    S3["其他 MCP 服务端"] --> D
    D --> R["工具注册表<br/>Schema + 来源信息"]
    R --> A["权限过滤"]
    A --> Q["工具检索 / 工具搜索"]
    Q --> K["本轮候选工具"]
    K --> M["模型"]
    M --> C["工具调用"]
    C --> R
    R --> E["确定目标 MCP 服务端"]
    E --> X["MCP 客户端 call_tool"]
    X --> S1
    X --> S2
    X --> S3
```

这里需要分清三个不同集合：

| 集合 | 含义 |
| --- | --- |
| 已连接能力 | 所有 MCP 服务端当前能够提供的工具 |
| 已授权能力 | 当前用户、租户或 Agent 实际允许使用的工具 |
| 本轮模型可见能力 | 经过任务相关性检索后真正发送给模型的候选工具 |

工具注册表把 MCP 的"外部能力发现"接到了Agent的"工具集合管理"；工具检索再从注册表中缩小本轮候选集合；真正执行时，来源信息又把模型的工具调用路由回原来的 MCP 服务端。到这里，MCP、工具注册表和工具检索才形成一个完整闭环。

## 5.8 一个能力是否应该接成 MCP：工程决策

前面已经讲清楚 MCP 怎么接入。最后真正需要回答的是：**手里已经有一个函数、服务或数据源时，到底要不要把它做成 MCP 能力？**

判断可以拆成两个问题。第一个问题是：**这项能力是否需要脱离当前Agent，成为可以被独立消费和治理的能力？** 多个 Agent 或应用复用、跨进程或跨语言调用、独立部署与升级、独立鉴权与审计，都是它开始形成独立能力边界的信号。

```mermaid
%%{init: {"flowchart": {"curve": "linear"}}}%%
flowchart TB
    A["已有函数 / API / 数据源"] --> B{"是否需要脱离当前Agent<br/>作为独立能力提供？"}
    B -->|否| L["保留为本地函数 / 本地工具"]
    B -->|是| M["建立 MCP 能力边界"]
```

确定需要 MCP 化以后，再回答第二个问题：**外部使用方应该以什么方式使用这项能力？** 这里不是继续判断部署方式，而是根据控制权选择 MCP 的能力类型。

```mermaid
%%{init: {"flowchart": {"curve": "linear"}}}%%
flowchart TB
    M["MCP 能力"] --> E{"谁决定何时使用？"}
    E -->|模型| T["执行动作或动态查询<br/>MCP 工具"]
    E -->|应用| R["主动读取上下文<br/>MCP 资源"]
    E -->|用户| P["选择标准任务入口<br/>MCP 提示词模板"]
```

### 5.8.1 适合保留在Agent 内部的能力

如果能力与当前Agent的运行状态强绑定，而且没有独立消费者，通常没有必要 MCP 化。例如：

| 能力 | 更合适的位置 | 原因 |
| --- | --- | --- |
| 消息格式归一化 | Agent 内部函数 | 只是当前应用的实现细节，没有跨应用复用价值 |
| 执行循环状态推进 | Agent执行引擎 | 依赖当前任务状态，不是一个独立外部能力 |
| 上下文裁剪与压缩 | 上下文管理模块 | 决定当前模型输入如何构造，属于 Agent 自身运行逻辑 |
| 失败后的重试与恢复 | Agent执行引擎 / 工具执行器 | 需要结合当前调用状态、预算和幂等条件判断 |

这些能力即使能够包装成 MCP 工具，也没有因此获得更清晰的系统边界，反而增加一次进程间连接和协议维护成本。

### 5.8.2 适合通过 MCP 对外提供的能力

当能力已经明显脱离某一个 Agent，本身可以作为独立服务存在时，MCP 才真正有价值。常见信号包括：

- 多个 Agent 或 AI 应用都需要使用
- 能力由独立团队维护
- 底层实现可能是另一种语言或独立进程
- 需要独立版本、部署和扩缩容
- 需要独立认证、权限或审计
- 希望 IDE、桌面客户端、Agent 平台等不同宿主应用使用同一份能力契约

例如：

| 能力 | 建议 | 原因 |
| --- | --- | --- |
| 企业代码检索服务 | MCP 工具 | 多个代码Agent可以复用，服务可以独立升级和扩缩容 |
| 浏览器执行服务 | MCP 工具 | 执行环境独立，通常需要权限、安全隔离和资源治理 |
| 企业知识库查询 | MCP 工具或资源 | 模型动态检索时使用工具；应用明确知道要加载哪份上下文时使用资源 |
| 仓库开发规范 | MCP 资源 | 宿主应用可以在任务开始时主动读取并放入模型上下文 |
| 代码审查任务模板 | MCP 提示词模板 | 由用户主动选择一个标准任务入口 |

### 5.8.3 MCP 化以后，哪些职责仍然留在Agent 内部

一个外部能力接成 MCP 后，改变的是**能力如何被发现和调用**，不是把整个 Agent的运行职责一起迁过去。

例如代码检索接成 MCP 后：

```mermaid
flowchart LR
    U["用户任务"] --> A["Agent执行引擎"]
    A --> M["模型决策"]
    M --> C["调用代码检索工具"]
    C --> MC["MCP 客户端"]
    MC --> S["代码检索 MCP 服务端"]
    S --> R["检索结果"]
    R --> A
```

其中：

- "什么时候需要搜索代码"由模型结合当前任务判断；
- "当前模型能看到哪些工具"由Agent的工具集合管理决定；
- "这次调用是否有权限执行"由应用和网关的权限策略决定；
- "检索函数具体怎么执行"由 MCP 服务端负责；
- "结果回来以后继续调用工具、回答用户还是结束任务"仍由Agent执行引擎决定。

这就是 MCP 的实际边界。它把一个**可复用的外部能力接口**标准化，但不接管 Agent 自身的任务生命周期。

### 参考资料

1. <a id="ref-1"></a>[Anthropic — Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol)
2. <a id="ref-2"></a>[MCP Python SDK](https://github.com/modelcontextprotocol/python-sdk)
3. <a id="ref-3"></a>[MCP Specification 2026-07-28 — Tools](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/server/tools.mdx)
4. <a id="ref-4"></a>[MCP — Understanding MCP servers](https://modelcontextprotocol.io/docs/2026-07-28/learn/server-concepts)
5. <a id="ref-5"></a>[MCP Python SDK — Client](https://github.com/modelcontextprotocol/python-sdk/blob/main/src/mcp/client/client.py)
6. <a id="ref-6"></a>[MCP — The 2026-07-28 Specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
7. <a id="ref-7"></a>[MCP Python SDK — What's new in v2](https://github.com/modelcontextprotocol/python-sdk/blob/main/docs/whats-new.md)
8. <a id="ref-8"></a>[MCP Specification 2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25)

---
