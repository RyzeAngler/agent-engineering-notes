# 第二部分｜构建 Agent

在这本教程里，我把 Agent 的“构建”理解为先把一份可复用的 Agent 定义清楚，而不是一开始就讨论任务恢复、长任务调度或部署：**它使用什么模型、遵循什么行为规则、能够调用哪些外部能力，以及在什么任务下可以按需获得额外方法和资源。**如果这些边界没有拆清楚，系统很容易不断把新问题塞进 Prompt，或者把平台拥有的所有能力都直接暴露给模型，最终得到一个能运行但难以维护的 Agent。

## 内容索引

- [第一章 Agent的构成与定义](01-agent-definition.md)
- [第二章模型：选型与工程接入](02-model.md)
- [第三章Prompt：定义模型如何判断与行动](03-prompt.md)
- [第四章Tools：从Function Calling到Agent能力体系](04-tools.md)
- [第五章MCP：标准化Agent与外部能力的连接](05-mcp.md)
- [第六章Skills：按需扩展Agent的专业能力](06-skills.md)
- [构建Agent时，各能力如何配合](07-capability-combination.md)
