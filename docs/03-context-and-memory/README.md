# 第三部分｜管理 Agent 的上下文与记忆

智能体（Agent）的每一次模型调用都依赖上下文（Context），但上下文并不等于“把系统拥有的全部信息都塞进模型”。真实系统里同时存在模型消息（其中已经包含历史工具调用和工具结果）、任务状态、长期记忆、技能、知识检索结果、任务文件、任务产物和运行环境信息。这些信息的生命周期不同，也不应该以同一种方式交给模型。

这一部分只解决三个工程问题：**信息怎样留下来、这一轮模型应该看到什么、上下文持续增长以后怎样继续运行。**

```mermaid
flowchart LR
    A["智能体执行产生信息"] --> B["记忆（Memory）<br>哪些信息需要留下"]
    B --> C["上下文工程（Context Engineering）<br>这一轮模型应该看到什么"]
    C --> D{"上下文是否还有空间"}
    D -->|"足够"| E["大语言模型（LLM）"]
    D -->|"不足"| F["上下文压缩（Context Compaction）"]
    F --> C
    E --> A
```

这里我先确定一个边界：**记忆（Memory）、上下文工程（Context Engineering）和上下文压缩（Context Compaction）目前并没有一份统一行业协议规定它们必须怎样实现。** 不同模型厂商和智能体框架使用了不同名称和数据结构，但已经形成一些较稳定的工程做法。后面先讲清机制，再用 OpenAI Agents SDK、LangGraph / LangChain、Anthropic 等官方实现做验证，最后结合实际智能体 SDK、ASAS、工具路由和长任务执行经验给出工程判断。

## 内容索引

- [第一章 记忆：从模型消息到长期记忆系统](01-memory.md)
- [第二章 上下文工程（Context Engineering）：一次模型调用到底应该看到什么](02-context-engineering.md)
- [第三章 上下文压缩（Context Compaction）：长任务如何持续运行](03-context-compaction.md)
