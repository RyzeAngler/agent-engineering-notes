# 第二章 工程目录与核心模块边界

## 2.1 目录按真实能力组织

成熟项目的一级目录首先表达真实职责。Codex 明确拆分 `core`、`tui` 和 `app-server`；Goose 直接拆分 Agent、命令行、服务端、MCP 和模型接入；Aider 直接使用 `coders`、`commands`、`models` 等业务模块。它们的共同点不是目录名称一致，而是**目录直接回答“这里放什么能力”**。[Codex Core](https://github.com/openai/codex/blob/main/codex-rs/core/README.md) · [Codex App Server](https://github.com/openai/codex/blob/main/codex-rs/app-server/README.md) · [Goose](https://github.com/aaif-goose/goose) · [Aider](https://github.com/Aider-AI/aider)

 参考使用下面这套目录结构：

```plain text
agent-app/
├── pyproject.toml
├── uv.lock
├── README.md
├── .env.example
├── Dockerfile
├── configs/
│   └── logging.yaml
├── src/
│   └── demo_agent/
│       ├── app.py
│       ├── config/
│       │   └── settings.py
│       ├── agent/
│       │   ├── definition.py
│       │   ├── prompts/
│       │   └── skills/
│       ├── runtime/
│       │   ├── runner.py
│       │   ├── execution.py
│       │   ├── context.py
│       │   ├── events.py
│       │   └── policy.py
│       ├── models/
│       │   ├── client.py
│       │   └── openai_compatible.py
│       ├── tools/
│       │   ├── registry.py
│       │   ├── executor.py
│       │   └── builtin/
│       ├── memory/
│       │   ├── service.py
│       │   ├── extractor.py
│       │   └── retriever.py
│       ├── storage/
│       │   ├── database.py
│       │   ├── conversations.py
│       │   ├── responses.py
│       │   ├── executions.py
│       │   ├── checkpoints.py
│       │   └── memories.py
│       ├── files/
│       │   ├── service.py
│       │   └── local.py
│       ├── services/
│       │   ├── agent.py
│       │   ├── conversations.py
│       │   └── files.py
│       ├── tui/
│       │   ├── app.py
│       │   ├── commands.py
│       │   └── renderer.py
│       ├── api/
│       │   ├── app.py
│       │   ├── schemas.py
│       │   └── routes/
│       └── shared/
│           ├── ids.py
│           ├── exceptions.py
│           └── types.py
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
├── evals/
│   ├── cases/
│   └── datasets/
└── scripts/
```

这份目录不是占位目录，而是 DemoAgent 的正式工程结构。前四部分已经确定的 Agent 定义、Tool、Skill、记忆、上下文和执行状态都在这里拥有明确归属。后续增加具体能力时，只在对应模块内部继续细分，不再向项目根目录追加新的架构层。

## 2.2 核心模块分别负责什么

| 模块 | 主要职责 | 禁止承担 |
| --- | --- | --- |
| `app.py` | 进程组装入口，创建配置、存储、模型、Runtime、服务和交互入口 | 不写 Agent Loop，不处理业务请求 |
| `agent/` | 定义 Agent 的模型配置、Prompt、Tool 集合、Skill 和行为约束 | 不保存会话和执行状态 |
| `runtime/` | 驱动 Agent Loop、构建上下文、推进状态、处理审批、取消、检查点和事件 | 不处理 TUI 或 HTTP 协议 |
| `models/` | 把 Runtime 的统一请求转换成 OpenAI 兼容模型协议，并统一流式结果和 Tool Call | 不持有会话，不决定业务流程 |
| `tools/` | 注册 Tool、校验参数、执行真实函数、统一 Tool Result | 不替模型决定调用哪个 Tool |
| `memory/` | 长期记忆的提取、查询、排序和使用 | 不保存当前执行状态，不代替上下文构建 |
| `storage/` | 管理 SQLite 连接以及会话、响应、执行实例、检查点和记忆的持久化 | 不决定哪些数据进入模型上下文 |
| `files/` | 保存上传文件与 Agent 产物，维护文件 ID、元数据和真实路径 | 不把真实路径暴露给模型和外部调用者 |
| `services/` | 把 TUI / API 请求转换成应用操作，创建会话、启动执行、查询结果和处理文件 | 不实现 Agent Loop，不直接操作模型协议 |
| `tui/` | 终端输入、命令、审批交互和运行时事件渲染 | 不直接访问模型、Tool Registry 和数据库 |
| `api/` | HTTP 路由、请求 Schema、SSE 和错误映射 | 不复制 Runtime 和 Service 逻辑 |
| `shared/` | 稳定 ID、公共异常和少量跨模块基础类型 | 不存放业务服务和通用杂项 |

`models/`、`storage/`、`files/` 内部都通过明确接口隔离实现，但接口与实现放在同一能力目录内。Runtime 只依赖 `models/client.py` 暴露的统一模型调用接口，OpenAI 兼容协议的具体实现放在 `models/openai_compatible.py`；会话服务只通过 `storage/conversations.py` 读写会话数据。**抽象跟随能力，而不是反过来用抽象定义目录。**

## 2.3 依赖方向固定为入口 → 服务 → Runtime → 基础能力

```mermaid
flowchart TB
    TUI["tui"] --> SVC["services"]
    API["api"] --> SVC
    SVC --> RT["runtime"]
    SVC --> FILES["files"]
    SVC --> STORE["storage"]

    RT --> AGENT["agent"]
    RT --> MODEL["models"]
    RT --> TOOLS["tools"]
    RT --> MEM["memory"]
    RT --> STORE
    RT --> FILES

    MEM --> STORE
    TOOLS --> FILES
    CFG["config"] --> APP["app.py"]
    APP --> TUI
    APP --> API
    APP --> SVC
    APP --> RT
```

TUI 和 API 只能调用 `services/`。`services/` 负责应用级操作，Runtime 负责 Agent 执行。模型、存储、文件和记忆只向需要它们的模块提供能力，不反向调用入口和应用服务。`app.py` 是唯一同时认识具体实现和上层组件的组装点。
