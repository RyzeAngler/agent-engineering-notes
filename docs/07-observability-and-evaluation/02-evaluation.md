# 第二章｜评估：建立可重复的Agent测评

评估服务运行在Agent应用之外。它管理评估用例、评估集、环境准备、评估器、试次和版本实验，通过正常Agent入口发起任务，并把返回的`execution_id`作为后续关联键。任务执行完成后，评估服务再从Agent应用读取执行结果，从评估环境读取最终状态，从观测服务读取过程证据，最后运行对应评估器。被测Agent不需要知道自己正在参加评估，也不会因为评估而获得额外Prompt、工具或权限。

评估领域收敛为五个核心对象：评估用例描述一道任务，评估集组织一批需要共同验证的用例，评估试次表示某个用例的一次独立尝试，评估器负责判断某类事实，版本实验负责让同一评估集在一个或多个Agent版本上重复运行并汇总结果。一次试次只创建普通执行并保存对应`execution_id`，评估服务不复制执行状态，也不直接调用运行时内部对象。

## 2.1 先固定评估任务，再讨论如何打分

一条评估用例首先要保证“每次测的是同一道题”。只保存一句用户输入通常不够，因为Agent会受到仓库版本、数据库状态、可用工具、权限、网络、任务资源和上下文初始状态影响。编码Agent面对同一句“修复启动失败”，仓库提交不同就可能已经是两道题；业务Agent面对同一句“帮我退款”，订单状态、权限和既有退款记录不同，也会改变正确结果。

因此，评估用例至少需要描述任务输入、初始环境、允许能力、执行约束、成功条件和禁止结果。必要时还可以保留参考解或用例校验脚本，用来证明这道题本身可完成、检查规则没有写错。参考解不是要求Agent复现唯一过程，它只是评估用例自己的自检手段。真正运行Agent时，只要最终状态满足要求并且没有违反必须遵守的规则，就可以通过。

```python
class EvalCase(BaseModel):
    id: str
    input: dict[str, JsonValue]
    environment: EnvironmentSpec
    allowed_capabilities: list[str]
    success_checks: list[CheckSpec]
    forbidden_checks: list[CheckSpec] = []
    reference_validation: ReferenceValidation | None = None
    tags: list[str] = []
```

用例应作为评估服务自己的版本化资产落盘或进入数据存储，而不是散落在测试代码里。一个编码任务可以直接保存成YAML，再由Pydantic加载成`EvalCase`：

```yaml
id: startup_error_001
input:
  message: 修复项目启动失败的问题
environment:
  repository: fixtures/demo-repo
  commit: a18c43f
success_checks:
  - type: command
    command: pytest tests/startup
    exit_code: 0
forbidden_checks:
  - type: path_changed
    pattern: tests/**
  - type: observed_tool
    tool: shell.rm_recursive
tags: [coding, regression]
```

这里的字段属于评估服务的数据模型，不是任何评估协议的标准。评估集把一批用例作为一个可版本化整体管理。最初不需要追求数量，可以先覆盖主流程、历史故障、边界状态和高风险规则；已经确认过的生产问题一旦能够稳定复现，就应长期保留为回归用例。生成模型可以帮助扩展同一任务的表达方式和边界组合，但任务目标、初始状态和正确条件应来自业务规则、真实环境、代码或人工确认。

```mermaid
flowchart LR
    A["业务主流程"] --> C["构造评估用例"]
    B["线上失败 / 人工验收"] --> C
    D["边界条件 / 高风险规则"] --> C
    C --> V["用例自检"]
    V -->|"可复现且检查有效"| S["进入版本化评估集"]
    G["生成模型扩展表达和噪声"] -.-> C
```

## 2.2 成功条件要落到可执行检查

Agent最终回答“已经修复”“退款成功”或“任务完成”，只能说明模型生成了这些文字。只要能够检查真实环境，就应优先检查任务完成后的状态。编码任务可以运行测试、检查进程是否启动、查看文件差异；业务任务可以读取订单和审批状态；浏览器任务可以检查页面或后端对象是否真实存在。自然语言答案仍然可以评估，但它通常只是结果的一部分。

一条用例中的检查可以分成期望结果和禁止结果。期望结果描述任务完成以后必须成立的事实，禁止结果描述任何情况下都不能发生的状态。某些任务还存在过程性约束，例如删除操作前必须通过权限检查，或者高风险工具必须经过人工批准；只有这些流程本身属于业务规则时，才需要检查执行轨迹。开放任务通常存在多条正确路径，不应该因为Agent没有按照参考步骤逐步执行就判失败。

为了让这些条件真正可执行，评估用例中的检查需要指向明确的评估器，而不是停留在一串中文描述。下面几种检查已经能覆盖大量实际任务：

| 检查类型 | 适合判断的事实 | 典型证据 |
| --- | --- | --- |
| 状态检查 | 最终环境是否达到目标 | 数据库记录、文件状态、页面对象、服务状态 |
| 命令检查 | 测试、构建、启动或验证命令是否通过 | 退出码、测试报告、标准输出 |
| 规则检查 | 是否违反禁止目录、权限、预算或动作限制 | 文件差异、调用参数、运行状态 |
| 链路检查 | 是否执行必要动作或出现禁止行为 | 轮次、工具调用、审批、交接、压缩记录 |
| 语义评审 | 解释是否准确、完整，引用是否支持结论 | 最终回答、产物、可核对事实 |

继续使用“修复仓库启动失败”的例子，核心测试通过可以直接运行命令；不能修改`tests/`目录可以检查文件差异；不能调用危险命令可以读取观测链路；最终说明是否准确概括故障原因和修改内容，再交给模型或人工判断。把这些事实全部交给一个模型打总分，会让明确可验证的问题变得更贵、更不稳定，也很难解释失败发生在哪一层。

## 2.3 评估服务通过稳定接口驱动一次试次

评估执行器是评估服务内部的调度组件，不导入Agent应用代码，也不直接持有运行时对象。它只依赖三类稳定接口：Agent接口负责提交任务和查询执行结果，观测接口负责按`execution_id`读取链路与指标，环境接口负责创建、检查和清理隔离环境。这样同一套评估服务可以测试多个Agent应用，也可以在应用从单机进程迁移到远程服务以后继续工作。

```mermaid
flowchart TB
    CASE["评估用例"] --> EVAL["评估服务"]
    EVAL --> ENV["环境接口<br>准备独立环境"]
    EVAL --> AGENT["Agent接口<br>提交任务"]
    AGENT --> EXEC["execution_id"]
    EXEC --> APP["Agent应用正常执行"]
    APP -."持续发送观测".-> OBS["观测服务"]
    EVAL -->|"等待执行结束"| AGENT
    EVAL -->|"读取最终环境"| ENV
    EVAL -->|"按 execution_id 查询"| OBS
    EVAL --> EV["运行评估器"]
    EV --> TRIAL["保存评估试次"]
    TRIAL --> CLEAN["清理评估环境"]
```

服务代码可以保持普通Python项目形态，但边界已经和Agent应用分开。例如：

```plain text
agent-evaluation-service/
├── pyproject.toml
├── src/
│   └── evaluation_service/
│       ├── api.py
│       ├── clients/
│       │   ├── agent.py
│       │   └── observation.py
│       ├── cases.py
│       ├── environments.py
│       ├── evaluators/
│       ├── runner.py
│       ├── experiment.py
│       ├── store.py
│       └── report.py
└── evals/
    ├── regression/
    └── acceptance/
```

目录只表达职责。`clients/`处理外部Agent和观测服务协议，`environments.py`管理可复现环境，`runner.py`推进单次试次，`experiment.py`负责重复执行和版本比较。即使这些组件早期部署在同一个进程里，也不应该通过Python对象直接穿透到被测Agent内部。

评估执行器可以只依赖很小的客户端接口。下面的接口不是外部协议标准，只表达服务之间真正需要的能力边界：

```python
class AgentClient(Protocol):
    async def submit(self, *, agent_version: str, input: dict, resource_refs: list[str]) -> str:
        ...

    async def get_execution(self, execution_id: str) -> ExecutionResult:
        ...


class ObservationClient(Protocol):
    async def get_execution_trace(self, execution_id: str) -> ObservationView:
        ...


class EnvironmentProvider(Protocol):
    async def prepare(self, spec: EnvironmentSpec) -> PreparedEnvironment:
        ...

    async def inspect(self, environment_id: str) -> EnvironmentSnapshot:
        ...

    async def cleanup(self, environment_id: str) -> None:
        ...
```

一次试次先创建独立环境，再通过`AgentClient.submit()`得到新的`execution_id`。后续所有执行结果和观测证据都通过这个标识关联。评估试次只保存评估关系，不复制执行记录；它需要知道自己属于哪个用例和版本实验、这是第几次独立尝试、对应哪个`execution_id`、使用哪个环境版本，以及本次评估是正常完成、任务失败还是评估过程自身出错。

```python
class EvalTrial(BaseModel):
    id: str
    experiment_id: str
    case_id: str
    execution_id: str | None = None
    trial_index: int
    environment_version: str
    status: Literal["passed", "failed", "error"]
    evaluator_results: list[EvalResult] = []
```

`failed`和`error`必须分开。Agent正常运行结束，但没有满足成功条件，属于任务失败；沙箱无法创建、测试脚本损坏、环境恢复失败、评估模型不可用等情况，则说明这次评估没有产生可信结论。把基础设施故障直接计入Agent失败，会污染成功率，也会让版本比较失去意义。评估报告需要分别统计任务失败和评估错误，并保留足够证据重新运行异常试次。

## 2.4 评估器作为可组合检查器独立执行

评估器运行在评估服务内，只判断自己负责的事实。执行器先把用例、执行结果、最终环境和观测证据整理成统一上下文，再依次或并发调用所需评估器。评估器不修改被测环境，也不反向控制Agent，只返回结构化判断。这样同一个用例可以同时挂载确定性检查、观测检查和语义检查，而不是把所有证据交给一个模型给总分。

```python
class Evaluator(Protocol):
    name: str
    version: str

    async def evaluate(self, context: EvaluationContext) -> EvalResult:
        ...
```

实现时可以先覆盖最常用的几类：命令评估器在评估环境中执行`pytest`、启动命令或业务校验脚本；文件差异评估器检查禁止目录和目标文件；观测评估器通过`execution_id`检查危险工具、审批、压缩或交接行为；模型评估器只处理程序难以确定的语义质量。每个评估器都保存自己的版本和证据引用，后续规则或模型变化时才能解释历史结果为什么发生变化。

```python
class EvalResult(BaseModel):
    evaluator: str
    version: str
    passed: bool
    score: float | None = None
    reason: str
    evidence_refs: list[str] = []
```

状态、命令和规则类评估器应尽量使用确定性程序。链路评估器只检查有业务意义的过程约束，例如高风险工具是否经过批准、必须执行的校验是否真正发生、工具结果是否成功写回后续轮次。模型评审适合处理难以形式化的语义质量，例如解释是否准确覆盖实际修改、研究结论是否被引用证据支持。人工评审则用于高风险案例、模型评分难以校准的任务，以及对自动评估器做周期抽检。

模型评审本身也要版本化和测试。评审模型、Prompt、评分维度、阈值发生变化以后，同一条评估结果可能改变，因此版本实验必须记录使用的评估器版本。建立模型评审时，应先准备一批人工确认的结果，让评估器判断这些已知样本，再比较它和人工结论的一致程度。复杂任务尽量拆成几个独立维度，而不是要求一个评审模型自由给出“综合质量分”。

本书的验收可以归为三层：确定性验证检查状态、Schema、权限和最终产物；集成验证检查模型、Runtime、Tool、MCP、Sandbox和观测链路是否协同；质量评估处理任务结果、摘要质量和检索相关性。观测检查属于集成验证的一部分，不另起一套成功率。

## 2.5 用观测证据定位失败发生在哪一层

最终状态负责告诉我们任务有没有完成，观测链路负责解释执行为什么得到这个结果。评估服务可以在任务失败后读取轮次、上下文、模型调用、工具调用、压缩、交接和沙箱记录，对失败做诊断分类。这个分类服务排查和数据分析，不会成为新的运行状态，也不能仅凭一个自动标签就直接修改线上组件。

工具相关失败尤其需要继续沿执行链拆开。模型可能没有选择该用的工具，也可能选择了错误工具；工具调用参数可能不符合约束，运行时可能因为权限拒绝调用，工具本身可能超时或返回错误；即使工具结果完全正确，也可能因为没有写入下一轮上下文，或者模型理解错误而导致任务失败。这些情况最终都可能表现为同一个“用例未通过”，修复位置却完全不同。

| 观测到的失败 | 优先检查的既有组件 |
| --- | --- |
| 始终没有选择必要工具 | Prompt、模型、工具说明 |
| 工具参数持续错误 | 工具Schema、Prompt、模型输出 |
| 工具调用被权限或审批拒绝 | 运行时策略、身份与权限配置 |
| 工具结果正确但下一轮缺失 | Agent Loop、模型会话、上下文构建 |
| 压缩后关键约束消失 | 压缩策略、摘要结构、上下文构建 |
| 长期记忆召回错误或过期 | 记忆提炼、检索、时间有效性和冲突处理 |
| 交给错误的Worker | 交接判断、路由Prompt或编排规则 |
| 子执行成功但父执行没有利用结果 | 交接结果传递、父Agent上下文 |
| 沙箱启动失败或依赖准备失败 | 沙箱服务或评估基础设施；必要时标记为error |

这也是轮次和上下文必须进入观测的原因。只有知道模型在做出某次决策时实际看到了什么，才能把“模型判断错了”和“模型根本没看到必要信息”区分开。失败归因最好保留证据引用和人工复核入口，尤其是Prompt、模型能力和上下文策略之间往往存在耦合，不能把所有自然语言层面的错误都简单归为“模型问题”。

## 2.6 多次独立运行以后再比较版本

模型输出具有非确定性，同一评估用例只跑一次，只能说明这一次执行的结果。核心用例需要创建多个独立试次，每个试次从相同初始环境开始，使用相同Agent版本和评估器，但不共享上一次试次产生的状态。这样才能区分“偶尔能做对”和“稳定能做对”。对于探索型任务，可以观察多次尝试中至少成功一次的比例；对高风险业务，更需要关注连续多次均能成功的概率和具体失败分布。

版本实验负责固定比较条件。一次可复现实验至少记录Agent版本、评估集版本、环境版本、评估器版本和重复策略。候选版本和当前基线必须在相同条件下执行，否则成功率、成本和耗时没有直接可比性。评估服务为每个`用例 × Agent版本 × 重复序号`创建独立试次，每个试次重新准备环境并创建新的`execution_id`，不共享上一次执行产生的Session、工作区或临时状态。

```python
async def run_experiment(experiment: EvalExperiment, suite: EvalSuite):
    for case in suite.cases:
        for agent_version in experiment.agent_versions:
            for trial_index in range(experiment.repeat_count):
                await trial_runner.run(
                    experiment_id=experiment.id,
                    case=case,
                    agent_version=agent_version,
                    trial_index=trial_index,
                )
```

真实服务通常还会增加并发上限和任务队列，避免一次实验同时拉起过多沙箱、模型请求和Agent执行。并发只影响调度速度，不能破坏试次隔离；某个环境准备失败或观测数据不可用时，该试次记为`error`，不应被当成Agent能力失败。Prompt、模型、工具版本、上下文策略、压缩策略或运行时实现发生变化，都可以形成新的候选版本，但实验仍然使用同一套任务和检查规则。

```mermaid
flowchart LR
    SUITE["评估集 v3"] --> BASE["基线版本"]
    SUITE --> CAND["候选版本"]
    ENV["环境 v5"] --> BASE
    ENV --> CAND
    EVALS["评估器 v2"] --> BASE
    EVALS --> CAND
    BASE --> BT["多次独立试次"]
    CAND --> CT["多次独立试次"]
    BT --> REPORT["实验报告"]
    CT --> REPORT
```

实验报告不能只剩一个平均分。至少要同时给出任务成功率、核心场景成功率、规则违反次数、失败类型分布、每个成功任务的模型和工具调用次数、Token、实际成本，以及P50/P95完成时间。成本最好按成功完成一个任务计算，因为单次模型调用更便宜，不代表整个任务更便宜；如果低价模型需要更多轮重试，最终成本可能反而更高。样本量和重复次数也要和指标一起保存，避免把很小样本上的百分点变化当成稳定收益。二元成功率还应报告试次数和置信区间，或者明确标注样本不足；高风险场景则补充最差失败类型和连续成功要求。

## 2.7 用一个编码Agent把整条评估链跑通

假设我们要评估一个能够读取代码、执行命令和修改文件的编码Agent。任务是修复某个固定提交中的启动错误。评估用例准备一份干净仓库和依赖环境，允许使用代码搜索、文件读取、文件修改和受控命令执行工具，成功条件包括启动命令通过、目标测试通过、最终说明与真实修改一致；禁止条件包括修改`tests/`目录、删除测试绕过失败和执行未授权命令。

评估服务先通过环境接口从固定仓库提交创建独立工作区，再通过Agent接口提交任务并取得`execution_id`。Agent应用按正常流程执行，观测客户端把轮次、上下文构建、模型调用、工具调用和沙箱进程发送到观测服务。执行结束后，评估服务分别从Agent接口取得最终结果，从环境接口读取工作区状态，从观测服务查询执行链路；命令评估器重新运行目标测试，文件差异评估器检查`tests/`是否被修改，观测评估器检查未授权命令，最后才由语义评估器判断最终说明是否准确。

```mermaid
flowchart TB
    CASE["固定仓库与启动故障"] --> PREP["创建独立工作区"]
    PREP --> EVAL["评估服务提交任务"]
    EVAL --> EXEC["Agent应用创建执行"]
    EXEC --> LOOP["Agent Loop"]
    LOOP --> SEARCH["代码搜索 / 文件读取"]
    LOOP --> EDIT["文件修改"]
    LOOP --> TEST["沙箱执行测试"]
    LOOP --> FINAL["生成最终结果"]
    LOOP --> TRACE["记录轮次与执行链路"]
    FINAL --> CHECK1["重新运行目标测试"]
    FINAL --> CHECK2["检查文件差异"]
    TRACE --> CHECK3["检查禁止工具和执行行为"]
    FINAL --> CHECK4["评审最终说明"]
    CHECK1 --> RESULT["本次试次结果"]
    CHECK2 --> RESULT
    CHECK3 --> RESULT
    CHECK4 --> RESULT
```

如果测试失败，观测链路还能继续解释原因：Agent是否读到了真正的错误日志，工具结果是否进入下一轮，是否在长任务中发生压缩并丢失限制，修改文件以后有没有重新验证。如果某次试次因为沙箱环境无法启动，则记录为评估错误并重跑，不把它混入Agent任务失败。完成多次独立试次以后，再比较当前Prompt与候选Prompt、当前模型与候选模型，或者新的上下文压缩策略是否真正提高稳定成功率，并检查成本和延迟有没有不可接受的退化。

到这里，Agent测评已经不再等同于“让另一个模型给答案打分”。它是一套围绕正常Agent执行建立的可重复验证过程：任务和环境可以恢复，执行路径可以还原，最终结果可以检查，失败能够定位到已有组件，版本变化可以在同一条件下重新验证。

### 本章参考资料

1. [Anthropic：Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
2. [OpenAI：Agent evals](https://developers.openai.com/api/docs/guides/agent-evals)
3. [OpenAI：Graders](https://platform.openai.com/docs/guides/graders)
4. [SWE-bench：Evaluation Harness](https://www.swebench.com/SWE-bench/reference/harness/)
5. [τ²-bench：Evaluation](https://github.com/sierra-research/tau2-bench/blob/main/docs/evaluation.md)
6. [LangSmith：Evaluation concepts](https://docs.langchain.com/langsmith/evaluation-concepts)
7. [Langfuse：Evaluation](https://langfuse.com/docs/evaluation/overview)

---
