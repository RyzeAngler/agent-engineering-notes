# 第二章｜Python工程结构与应用组装

## 2.1 项目先按照普通Python应用组织

一个长期维护的Agent应用首先应该是一个正常的Python项目。项目元数据、依赖和命令入口集中放在`pyproject.toml`；源码放在`src/`目录下，避免项目根目录意外进入导入路径；测试独立放在`tests/`中。启动应用时安装的是Python包，而不是依赖“当前工作目录恰好能找到这些文件”。

目录结构只用来表达代码归属，不承担新的理论定义。Agent定义、运行时、模型接入、工具、记忆、状态存储和任务资源分别放在对应模块；应用服务负责把它们组成具体用例；`bootstrap.py`集中创建长期依赖；`entrypoints/`放命令行和HTTP等外部入口。参考结构可以保持克制：

```plain text
agent-app/
├── pyproject.toml
├── uv.lock
├── README.md
├── .env.example
├── Dockerfile
├── src/
│   └── agent_app/
│       ├── bootstrap.py
│       ├── config.py
│       ├── errors.py
│       ├── agent/
│       │   └── definition.py
│       ├── runtime/
│       │   ├── runner.py
│       │   ├── execution.py
│       │   └── events.py
│       ├── models/
│       │   ├── client.py
│       │   └── openai_compatible.py
│       ├── tools/
│       │   ├── registry.py
│       │   └── executor.py
│       ├── memory/
│       │   ├── service.py
│       │   └── retriever.py
│       ├── storage/
│       │   ├── database.py
│       │   ├── conversations.py
│       │   ├── sessions.py
│       │   ├── executions.py
│       │   └── events.py
│       ├── resources/
│       │   ├── service.py
│       │   └── local.py
│       ├── application/
│       │   ├── service.py
│       │   └── models.py
│       └── entrypoints/
│           ├── cli.py
│           └── api.py
└── tests/
    ├── unit/
    ├── integration/
    └── e2e/
```

目录不需要提前为每一种未来能力预留层级。例如暂时只有一个模型实现时，`models/`可以很小；工具数量不多时，也没有必要先拆出十几个注册、发现、策略子包。代码结构应跟随已经存在的职责增长。反过来，如果某个文件开始同时处理HTTP、数据库、模型调用和资源清理，说明它承担了多个生命周期不同的职责，这时才值得拆分。

## 2.2 模块边界和依赖方向

`entrypoints/`只能依赖应用服务。HTTP路由完成请求解析以后，把结构化输入交给`application/`；命令行也是一样。应用服务可以访问产品对话存储、任务资源服务和运行时，但不能直接拼装模型协议，也不能自行执行工具。运行时依赖Agent定义、模型客户端、工具、记忆、模型会话存储和执行状态存储；底层实现不能反向调用应用服务或HTTP入口。

```mermaid
flowchart TB
    ENTRY["entrypoints"] --> APP["application"]
    APP --> RT["runtime"]
    APP --> STORE["storage"]
    APP --> RES["resources"]

    RT --> AGENT["agent"]
    RT --> MODEL["models"]
    RT --> TOOLS["tools"]
    RT --> MEM["memory"]
    RT --> STORE
    RT --> RES

    MEM --> STORE
    TOOLS --> RES

    CFG["config.py"] --> BOOT["bootstrap.py"]
    BOOT --> APP
    BOOT --> RT
    BOOT --> ENTRY
```

这种依赖关系避免两类常见问题。第一类是“框架侵入”：运行时函数开始接收FastAPI的`Request`对象，或者模型模块开始读取HTTP请求头，导致核心代码只能在Web服务里运行。第二类是“实现侵入”：业务代码直接创建SQLite连接、拼接文件路径或者实例化某个模型SDK，测试时无法替换依赖，也很难迁移存储方案。

需要替换的边界可以用Python的`Protocol`定义很小的接口。例如运行时真正需要的通常只是“发送一次模型请求并返回流式结果”，没有必要让所有模型实现继承一套庞大的抽象基类。存储接口同样只暴露当前用例需要的方法。接口越接近实际调用，测试和替换越容易；为了形式统一而给每个类增加一层接口，反而会让项目充满没有行为差异的包装代码。

## 2.3 应用服务负责组织用例

应用服务是外部入口真正调用的对象。它处理的是“提交一次任务”“查询一次执行”“批准一个等待中的操作”“登记一个任务资源”这类应用行为，而不是模型推理细节。以提交文本任务为例，应用服务需要完成的步骤通常包括：校验产品对话是否存在，确认资源引用是否属于当前作用域，找到或创建当前Session，再创建关联`conversation_id`和`session_id`的执行记录，然后把初始Agent和任务输入交给运行时。

下面的代码只是教程参考实现，用来说明依赖方向，不代表固定接口：

```python
class ApplicationService:
    def __init__(self, runtime, conversations, sessions, executions, resources):
        self.runtime = runtime
        self.conversations = conversations
        self.sessions = sessions
        self.executions = executions
        self.resources = resources

    async def submit(self, request):
        conversation = await self.conversations.get_or_create(
            request.conversation_id
        )
        await self.resources.validate_scope(
            request.resource_ids,
            conversation_id=conversation.id,
        )

        session = await self.sessions.get_current_or_create(
            conversation_id=conversation.id,
        )

        execution = await self.executions.create(
            conversation_id=conversation.id,
            session_id=session.id,
        )

        await self.runtime.start(
            execution_id=execution.id,
            agent_id=request.agent_id,
            input=request.input,
            resource_ids=request.resource_ids,
        )
        return execution.id
```

这个服务没有创建模型客户端，也没有实现工具循环。它只把一次外部请求变成运行时能够执行的对象关系。查询状态、取消、审批和资源上传也遵循同一原则。这样测试应用服务时可以传入临时存储和假的运行时，不需要先启动HTTP服务器，也不需要真实请求模型。

## 2.4 配置、依赖创建和进程入口

长期依赖应集中在一个组装位置创建。配置加载完成以后，启动代码依次创建数据库连接、资源存储、模型客户端、工具注册表、记忆服务、运行时和应用服务，最后才启动外部入口。其他模块只接收自己需要的依赖，不在函数内部偷偷读取全局配置或重新实例化客户端。

`config.py`负责把部署环境转换成经过校验的配置对象。模型地址、数据库路径、资源目录、日志级别和超时等值可以来自环境变量或`.env`。真实密钥不写进源码，`.env.example`只保留字段名和示例。配置错误应在进程启动阶段直接失败，而不是等到第一条用户请求到来以后才发现模型地址为空或目录不可写。

`bootstrap.py`是具体实现彼此相遇的地方。这里知道使用SQLite、本地文件和某个模型客户端是合理的，因为它的职责就是组装；运行时和应用服务内部则不应该知道“数据库文件叫agent.db”之类的部署细节。命令行入口和FastAPI应用最终拿到的是同一套已经创建好的应用服务。

项目还应该通过`pyproject.toml`暴露正式命令入口，而不是长期依赖`python main.py`。例如：

```toml
[project.scripts]
agent-app = "agent_app.entrypoints.cli:main"
```

安装项目以后即可直接执行`agent-app`。HTTP服务同样可以从包内的工厂函数创建FastAPI应用，开发、测试和容器启动都复用同一套组装逻辑。

## 2.5 测试按边界覆盖

单元测试主要覆盖不依赖真实外部系统的行为，例如应用服务如何创建执行、运行时如何处理状态转换、资源作用域如何校验。集成测试使用真实SQLite临时数据库和临时资源目录，验证数据结构、事务和文件读写。端到端测试再从命令行或HTTP入口提交完整请求，确认外部输入能够经过应用服务和运行时得到最终结果。

失败路径必须和成功路径一样进入测试。至少应覆盖模型请求超时、工具抛出异常、用户取消、审批等待期间进程退出、资源不存在、数据库写入失败和客户端断开连接。只测试“一次请求顺利得到文本”无法证明这个应用能够长期运行。

### 本章参考资料

1. [Python Packaging User Guide：Writing your pyproject.toml](https://packaging.python.org/en/latest/guides/writing-pyproject-toml/)
2. [Python Packaging User Guide：src layout vs flat layout](https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/)
3. [Python Packaging User Guide：Creating and packaging command-line tools](https://packaging.python.org/en/latest/guides/creating-command-line-tools/)
4. [pytest：Good Integration Practices](https://docs.pytest.org/en/stable/explanation/goodpractices.html)
5. [Pydantic：Settings Management](https://docs.pydantic.dev/latest/concepts/pydantic_settings/)

---
