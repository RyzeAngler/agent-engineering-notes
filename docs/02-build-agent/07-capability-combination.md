# 构建Agent时，各能力如何配合

```mermaid
flowchart TB
    P["Prompt<br/>定义目标、规则与行为边界"] --> M["模型"]

    SR["Skill Registry"] --> SS["当前任务需要的Skill"]
    SS --> SI["Skill指令与按需资源"]
    SI --> M

    MCP["MCP外部能力"] --> TR["Tool Registry"]
    LT["本地Tool"] --> TR
    TR --> RT["本轮相关Tool"]
    RT --> M

    M --> O["文本/结构化结果"]
    M --> TC["Tool Call"]
    TC --> EX["程序校验并执行"]
    EX --> RES["Tool结果"]
    RES --> M
```

构建一个Agent的关键，不是把模型、Prompt、Tool、MCP和Skill堆在一起，而是让它们形成清晰的协作关系：

- **模型**负责语义理解、判断和生成，但它只基于当前真正获得的信息与能力做决策；
- **Prompt**定义长期稳定的目标、判断规则、行为边界和输出语义；
- **Tool**把程序能力组织成模型可以认识、选择，并由程序可靠执行的动作接口；
- **MCP**解决外部能力怎样被标准化发现和连接，接入后的工具仍进入Agent自己的Tool体系；
- **Skill**让一类任务的方法、指令和配套资源能够独立维护，并在任务需要时再加载。

这几类能力还共享两个贯穿本部分的工程原则。第一，**模型提出判断和动作，程序负责不可妥协的结构校验、权限和真实执行**；第二，**系统拥有的信息和能力，可以大于本轮模型真正需要看到的集合**。前者保证不把确定性责任错误交给模型，后者避免Agent随着能力增长而把全部Prompt、Tool和Skill无差别塞进每一次模型调用。

## 附录 A｜术语速查

| 术语 | 全称 / 中文 | 说明 |
| --- | --- | --- |
| TTFT | Time to First Token / 首 Token 延迟 | 从请求发出到收到第一个 Token 或有效响应 Chunk 的时间。Reasoning 模型中，第一个 Token 可能属于思考内容。 |
| TTFO | Time to First Output Token / 首个正式输出延迟 | 从请求发出到收到第一个非 Reasoning 输出 Token 的时间，更接近用户真正看到答案的等待时间。 |
| ITL | Inter Token Latency / Token 间延迟 | 稳定生成阶段相邻 Token 的平均时间间隔。更常用于推理服务性能分析。 |
| 请求延迟 | 单次请求总延迟 | 从请求发出到完整响应结束的总耗时；不等同于 Agent 端到端耗时。 |
| 请求吞吐量 | 请求吞吐量 | 单位时间完成的请求数，主要用于 LLM Serving、容量规划和高并发压测。 |
| Token Throughput | Token 吞吐量 | 单位时间内推理服务整体处理或生成的 Token 数，更偏 AI Infra / Serving 指标。 |
| 工具调用 | 工具调用 | 模型选择Tool并生成调用参数的能力；真实执行、参数校验和权限控制仍由Agent执行引擎负责。 |
| Structured Output | 结构化输出 | 要求模型按程序可消费的结构返回结果，例如JSON对象或指定JSON Schema。 |
| JSON 模式 | `json_object` | 通常保证输出是合法JSON，但不必然保证字段和类型符合业务 Schema。 |
| JSON Schema | `json_schema` | 通过Schema约束字段、类型、必填项和枚举；具体支持程度取决于模型厂商、接口和模型。 |
| 上下文窗口 | 上下文窗口 | 模型一次调用允许处理的 Token 总量上限；最大长度不代表长上下文中的实际利用质量。 |
| Reasoning/Thinking | 推理/思考 | 模型可能具有独立推理过程。具体接口可能返回推理内容、推理摘要，也可能完全不向应用暴露；接入时必须以实际协议为准。 |
| Content | 正式输出内容 | 模型面向用户或下游节点产生的正式输出；如果接口同时返回独立推理数据，两者应分开处理。 |
| Tool Call | 工具调用请求 | 模型请求执行 Tool的结构化动作，通常包含 ID、名称与 Arguments，本身不是执行结果。 |
| Finish Reason | 结束原因 | 描述本轮生成为何结束，例如正常完成、Tool Call、达到长度上限等。 |
| Usage | 调用计量信息 | 通常包含输入、输出及可能的缓存或 Reasoning Token，用于成本、Tracing 与评估。 |
| Streaming | 流式响应 | 模型持续返回增量事件，而非等待完整结果后一次返回。 |
| Chunk | 流式响应片段 | 服务端一次发送的数据片段；一个 Chunk 不一定等于一个 Token，也不一定包含可见文本。 |
| Delta | 增量数据 | 相对于已接收结果新增的内容，可属于 Content、Reasoning 或 Tool Call Arguments。 |
| Tool Call Delta | 工具调用增量 | 流式 Tool Call 的分片，需要按 ID、Index 等信息组装完整后再校验和执行。 |
