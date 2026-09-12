# 第一部分｜Agent基础：定义、边界与工程化

## 本部分要解决的问题

很多Agent教程从框架API、Prompt技巧或Tool Calling开始。这样确实能很快搭出一个Demo，却也容易把模型调用、Agent定义、执行机制和完整应用混在一起。随着Memory、RAG、Skill、Sandbox和Trace等能力加入，缺少工程地图时，读者很难看清它们为何出现、由谁使用、处在执行链路的哪一层。

本部分从最小Agent出发，把主要组件放回同一张工程地图。第一章解释Agent怎样从模型调用中产生；第二章再进入真实开发，说明它会遇到哪些工程组件。这里先厘清定义、作用和关系，具体实现留到后续部分。

## 本部分的阅读方式

阅读时先抓住两条边界：Agent长期复用的配置与单次Run中的数据不同，模型提出行动与程序执行行动也不同。后续各部分会沿着这两条边界，分别展开Model、Prompt、Tool、MCP、Skill、Context、Memory、Runtime、应用工程、观测和评估。

## 章节导航

- [第一章｜从模型调用到最小Agent](01-minimal-agent.md)
- [第二章｜Agent工程体系由什么组成](02-agent-engineering-system.md)

---

# 本部分小结

一个最小Agent可以从Model、Prompt和Tools开始，但只有Runtime把模型判断、Tool执行和执行反馈组织成循环，这些组件才真正形成能够持续推进任务的Agent。Model负责判断，Runtime负责执行和约束；Tool提供能力，MCP负责标准化接入；Skill提供程序性知识，RAG、Memory和文件为Context提供不同来源的信息。

当Agent进入更长、更复杂的真实任务后，State、Checkpoint、Sandbox、Policy、Event、Trace和Evaluation会逐步补齐运行、恢复、安全和验证能力；当Agent数量、调用方和模型提供商继续增加，LLM Gateway、Agent Gateway、Prompt Cache和Agent Cache才会形成共享基础设施。

第一部分建立了整本书的知识地图。下一部分从最小Agent配置出发，依次进入Model、Prompt、Tools、MCP、Skills，以及LLM Gateway接入边界和Prompt Cache机制。
