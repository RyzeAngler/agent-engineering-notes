# 第一章｜从模型调用到最小Agent

一个Agent往往从一次普通的模型调用开始。程序把用户输入和Prompt发送给模型，模型完成理解、推理和生成，再把结果返回给用户。模型在这条链路中只能处理请求已经提供的信息，不能主动查询数据库、读取文件或修改外部系统。

## 1.1 从Model、Prompt和Tools开始

Tools改变了模型与外部世界之间的边界。天气查询、代码搜索、文件读写、数据库操作和命令执行，都可以被描述成模型能够选择的Tool。模型不再只能直接回答问题，还可以根据当前任务提出工具调用请求，通过外部能力获得新的事实或者执行具体动作。先用一个简化关系表示Agent最初由什么配置出来：

```plain text
最小Agent配置
≈ Model + Prompt + Tools
```

在这个关系里，Model提供理解、判断和生成能力；Prompt定义任务目标、行为规则和输出要求；Tools提供Agent接触外部世界的能力。这组关系说明Agent长期使用什么模型、遵循什么规则、拥有哪些能力，但还不是完整的Agent运行过程。它只是便于理解的简化表达，并不是业界唯一的Agent定义。OpenAI把Model、Tools和Instructions作为Agent设计的基础组件，同时强调由模型管理任务推进并动态选择工具；Anthropic则把具有Retrieval、Tools和Memory的模型称为增强型LLM，并用“模型动态决定过程和工具使用”区分Agent与固定Workflow。不同框架的术语并不完全一致，但共同边界相对稳定：组件说明Agent拥有什么，执行循环决定这些组件是否真正形成Agent。

本章所说的Prompt，专指能够随Agent定义复用的行为指令。当前用户输入、历史消息、RAG结果和Memory召回内容也会进入模型请求，但它们属于本次运行的Context，不应全部混进Prompt。把这两层分开，才能分别管理Agent定义和每一次任务运行。

## 1.2 Tool Call不等于Tool执行

模型能够生成Tool Call，但它并不直接执行工具。模型输出的只是一个候选行动，其中通常包含Tool名称和参数；参数是否符合Schema、当前身份是否有权限、操作是否需要审批、执行是否超时以及失败后能否重试，都必须由模型之外的程序处理。Prompt可以告诉模型“不要删除文件”，却不能形成真正的文件权限；模型可以生成结构正确的调用参数，却无法证明外部操作已经成功。只有程序完成校验和执行，并从真实外部系统获得Tool Result，这次行动才真正发生。

Tool Result也不是答案本身，而是模型下一次判断所需的新事实。例如代码搜索Tool返回一组文件位置以后，模型还要判断应该读取哪个文件；文件修改Tool执行成功以后，模型还要继续检查Diff和测试结果。Agent处理的不是一次孤立的工具调用，而是一串由反馈推动的连续决策。

## 1.3 Runtime让组件形成Agent Loop

Model、Prompt和Tools要持续协作，还需要一个负责推进任务的Runtime。它接收任务、构建本轮Context、调用Model获得回答或Tool Call、校验并执行工具，再把Tool Result写回Context和运行状态。这个循环持续到模型给出最终结果、任务达到成功条件、运行失败、超出限制或需要人工介入。

```mermaid
flowchart TB
    A["接收任务"] --> B["构建本轮Context"]
    B --> C["调用Model"]
    C --> D{"模型输出"}
    D -->|"最终回答"| H["完成或终止"]
    D -->|"Tool Call"| E["Runtime执行Tool"]
    E --> F["获得Tool Result"]
    F --> B
```

换句话说，Model、Prompt和Tools描述最小Agent配置；Runtime负责把这些组件组织成能够持续推进任务的执行过程。模型根据当前信息提出下一步判断，Runtime负责校验、执行、记录状态和控制终止。模型不能绕过Runtime取得系统权限，Runtime也不应替模型完成本应依赖语义理解的动态判断。

同一份Agent配置可以被多个任务反复使用，每次运行却拥有不同的输入、Context、State和Result。Agent定义回答“它长期使用什么模型、遵循什么规则、拥有哪些能力”，一次Run回答“当前任务正在发生什么、已经执行到哪里”。Execution Loop属于Runtime提供的运行机制，不是某一次Run携带的数据。

## 1.4 模型调用、Workflow与Agent

区分模型调用、Workflow和Agent，要看谁决定下一步，而不是看系统有没有聊天界面，或统计它调用了多少次模型。

| 系统形态 | 执行路径由谁决定 | 典型任务 |
| --- | --- | --- |
| 模型调用 | 程序发出一次请求，模型返回结果后结束。 | 总结、分类、抽取和改写。 |
| Workflow | 程序预先定义步骤、分支和执行顺序。 | 规则明确、流程稳定、可以提前写出路径的任务。 |
| Agent | 模型根据目标、Context和执行反馈参与选择下一步行动。 | 需要动态检索、比较证据、选择Tools和调整路径的任务。 |

三者并不是互斥的产品类别。一个真实应用可以在外层使用Workflow控制身份、审批、状态迁移和业务事务，只在需要理解非结构化信息或动态选择行动的节点中运行Agent。Agent也可以把确定性计算交给普通函数，而不是让模型处理所有步骤。

是否引入Agent，取决于任务中是否存在无法提前写死的动态决策。如果一次模型调用已经能够完成任务，就没有必要增加执行循环；如果路径可以通过规则稳定描述，Workflow通常更可靠；只有当下一步会随语义、外部事实或执行结果变化时，Agent带来的灵活性才可能抵消额外的成本、延迟和不确定性。

### 本章参考资料

1. [Pleiad：AgentDefinition、AgentContext与AgentResult](https://github.com/RyzeAngler/Pleiad/blob/main/src/pleiad/agent/contracts.py)
2. [Pleiad：AgentLoop](https://github.com/RyzeAngler/Pleiad/blob/main/src/pleiad/agent/loop.py)
3. [OpenAI：A practical guide to building agents](https://openai.com/business/guides-and-resources/a-practical-guide-to-building-ai-agents/)
4. [Anthropic：Building Effective AI Agents](https://www.anthropic.com/engineering/building-effective-agents)

---
