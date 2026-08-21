# 📜 Dobby 的成道书

## Agent Engineering Notes

一套从真实工程实践中整理出来的 Agent 开发与系统设计笔记。

怎样把一个会调用模型的程序，做成能够长期运行、可靠交付并持续演进的智能体系统？

**当前版本：`20260821.v1` · 持续更新中**

![Feature image｜Dobby 的成道书](assets/images/dobby-daoshu-cover.png)

## 这是什么

这不是某个 Agent 框架的 API 手册，也不是一套固定不变的架构答案。内容从模型、Prompt、Tool 和外部能力接入开始，逐步讨论上下文、记忆、Runtime、执行编排、生产化、可观测性与评估。

很多章节来自真实工程中的问题、踩坑和重新理解。这里更关注系统边界、状态流转、可靠性和工程取舍，而不是单纯增加 Prompt 或 Agent 数量。

## 知识体系

整本内容不会按照某个框架的 API 顺序展开，而是按照一个 Agent 系统从能力到运行、从运行到生产化的演进过程组织：

![Agent Engineering 知识体系架构](assets/images/agent-engineering-architecture.png)

| 部分 | 主题 |
| --- | --- |
| 第一部分 | [理解 Agent：概念、边界与执行闭环](docs/01-understand-agent/README.md) |
| 第二部分 | [构建 Agent](docs/02-build-agent/README.md) |
| 第三部分 | [管理 Agent 的上下文与记忆](docs/03-context-and-memory/README.md) |
| 第四部分 | [Agent 的执行与多智能体编排](docs/04-runtime-and-orchestration/README.md) |
| 第五部分 | [从 Agent 能力到可运行应用](docs/05-agent-application/README.md) |
| 第六部分 | [观察、评估与优化](docs/06-observability-and-evaluation/README.md) |
| 第七部分 | [从 Agent 工程到 Agent 应用](docs/07-agent-platform/README.md) |

## 核心关注点

- Agent 与一次 LLM 调用、Chat 和 Workflow 的边界；
- 模型、Prompt、Tool、MCP 和 Skill 的职责划分；
- Context、Memory、RAG、Compaction 与状态之间的关系；
- Runtime、执行状态、Checkpoint、恢复、取消和审批；
- 多智能体协作、任务编排和动态执行图；
- 从 Agent 能力到 TUI、HTTP API 和可运行应用；
- 生产环境中的可靠性、安全性、可观测性和评估。

## 阅读建议

建议按目录顺序阅读。第一部分先建立 Agent 的工程视角，第二至第六部分逐步进入构建、上下文、运行时、应用架构、观测与评估。第七部分属于后续计划。

这份内容会持续修订。文中的设计原则、代码和架构示例应结合具体业务、风险和技术环境判断，不应直接替代生产系统中的安全审查与工程验证。

出版审核修改记录见[本地审核清单](PUBLICATION_REVIEW.md)。

## 参与讨论

欢迎通过 GitHub Issue、Discussion 或 Pull Request 反馈问题、补充案例和提出不同观点。

## 许可证

本仓库中的文档内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可证：允许分享和改编，但不得用于商业目的，且改编作品必须以相同许可证发布。
