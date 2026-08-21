# 第一部分｜理解 Agent：概念、边界与执行闭环

这一部分不从某个框架的 API 开始，而是先建立理解 Agent 的工程视角：Agent 到底是什么，它与 LLM 应用、Copilot 和 Workflow 的边界在哪里，以及一个 Agent 如何通过执行闭环持续推进任务。

后续部分会分别讨论如何构建 Agent、如何管理上下文与记忆、如何运行和编排任务，以及如何把 Agent 能力组织成可交付的应用。本部分只负责建立这些内容共同依赖的概念地基。

## 本部分要建立的判断

- Agent 不是一次模型生成，而是围绕目标持续运行的任务执行系统；
- 判断一个系统是否具有 Agent 特征，关键是观察控制流和执行状态由谁决定；
- Agent 的自主性必须建立在权限、Schema、预算、审批和沙箱等工程约束之内；
- Agent Loop 的核心对象是目标、上下文、决策、行动、执行结果和状态；
- 可靠的 Agent 系统通常是确定性 Workflow 与模型动态决策的组合；
- 模型当前看到的上下文，不等于系统保存的全部真实状态。

## 内容索引

- [第一章｜Agent 的工程本质](01-agent-essence.md)
- [第二章｜Agent 的边界：LLM 应用、Copilot、Workflow 与 Agent](02-agent-boundaries.md)
- [第三章｜Agent 的执行闭环](03-execution-loop.md)
- [第四章｜能力、状态与上下文](04-capability-state-context.md)
- [第五章｜从 Demo Agent 到生产 Agent](05-demo-to-production.md)
