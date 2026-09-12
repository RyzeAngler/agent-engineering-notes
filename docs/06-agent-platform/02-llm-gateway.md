# 第二章｜LLM网关：建立统一模型服务

多个Agent共享模型能力后，供应商协议、模型版本、配额和成本不能继续分散在各应用中。LLM网关把这些能力收拢成独立模型服务，运行时只面对稳定的模型调用接口。

## 2.1 模型网关首先统一调用协议，不只是做路由

单个Agent应用直接连接模型供应商时，本地适配器就能完成协议转换。多个Agent应用同时接入OpenAI、Anthropic、Gemini、云厂商模型和自托管模型以后，如果每个应用都理解各家请求格式、流式事件、错误码和凭据，模型层就会迅速侵入所有业务代码。

LLM网关首先解决协议稳定性。Agent应用只面对一组长期稳定的模型调用接口，网关再把请求转换成具体供应商协议，并把响应、流式事件和错误恢复成统一结果。实践中可以采用OpenAI兼容协议作为公共入口，也可以建立组织内部模型协议；关键不在协议名字，而在调用方不需要随着供应商变化反复改代码。

统一协议不能假装所有模型完全相同。这里先统一最常见、最稳定的调用语义：文本与多模态输入、工具调用、结构化输出、Embedding和流式事件。实时音视频、文件、批处理以及供应商独有参数则按能力单独暴露，无法可靠转换时直接保留原生入口或显式扩展，不做静默降级。

> **协议选择：** 模型网关对外优先提供OpenAI兼容协议，以`/v1/responses`作为新能力的主入口，同时保留`/v1/chat/completions`兼容已有客户端。Anthropic Messages、Gemini原生接口等作为可选原生透传入口。这里选择OpenAI兼容协议是因为多供应商网关已经广泛采用这一公共接口，不代表OpenAI协议能够完整覆盖所有供应商能力。

### 2.1.1 一次统一模型请求长什么样

下面是直接采用OpenAI Responses形态的请求示例。`model`可以不是供应商真实模型名，而是网关管理的逻辑模型；请求结构则保持OpenAI兼容，使普通OpenAI客户端只需要修改`base_url`就能访问网关。

```json
{
  "model": "reasoning-large",
  "input": [
    {
      "role": "user",
      "content": [
        {
          "type": "input_text",
          "text": "检查仓库中的认证逻辑，并指出可能的权限问题"
        }
      ]
    }
  ],
  "tools": [
    {
      "type": "function",
      "name": "search_code",
      "description": "搜索仓库代码",
      "parameters": {
        "type": "object",
        "properties": {
          "query": {"type": "string"}
        },
        "required": ["query"],
        "additionalProperties": false
      },
      "strict": true
    }
  ],
  "tool_choice": "auto",
  "stream": true
}
```

这个请求进入网关后不会直接原样发给所有供应商。网关先读取逻辑模型和能力要求，再选择后端并转换协议：

```mermaid
flowchart LR
    RT["Agent运行时"] --> API["OpenAI兼容接口<br>/v1/responses"]
    API --> N["统一请求解析<br>能力检查"]
    N --> R["模型路由与实例调度"]
    R --> OA["OpenAI适配器"]
    R --> AN["Anthropic适配器"]
    R --> GE["Gemini适配器"]
    R --> VL["vLLM / 自托管模型"]
    OA --> OUT["统一响应与流式事件"]
    AN --> OUT
    GE --> OUT
    VL --> OUT
    OUT --> RT
```

例如，同一个`input + tools`请求路由到Anthropic后，适配器会把输入拆成Messages API需要的`system`、`messages`和内容块，把函数工具转换成Anthropic工具定义，再把Anthropic的流式事件还原成统一Responses事件。整个过程可以看成一条协议转换链：

```mermaid
flowchart LR
    R["OpenAI Responses请求"] --> A["Anthropic适配器"]
    A --> M["system / messages / content blocks"]
    A --> T["Anthropic工具定义"]
    M --> C["Claude Messages API"]
    T --> C
    C --> S["Anthropic流式事件"]
    S --> U["统一Responses事件"]
```

这条转换链只处理语义能够对应的部分。像`cache_control`、部分推理控制以及供应商独有能力，如果没有可靠等价关系，就继续保留在原生接口或明确的扩展区中。

| 统一协议中的内容 | Anthropic后端的对应处理 |
| --- | --- |
| `input`中的用户、开发者和历史消息 | 转换成`system`与`messages`内容块 |
| 函数`tools` | 转换成Anthropic工具定义 |
| 文本、工具调用等输出项 | 从Anthropic内容块转换回统一输出项 |
| 流式事件 | 把Anthropic SSE事件转换成统一Responses事件 |
| 无法等价的供应商能力 | 显式标记不支持，或通过原生接口/扩展区提供 |

## 2.2 模型注册表保存后端映射和能力元数据

模型注册表属于LLM网关的管理面。平台在模型接入或发布时登记逻辑模型、真实后端、供应商、区域、版本和能力元数据，网关把已经生效的注册信息加载到在线调用路径中。Agent定义只引用稳定的逻辑模型名，供应商地址、密钥和具体部署实例不进入Agent配置。

一个逻辑模型可以按下面的结构登记：

```yaml
models:
  reasoning-large:
    capabilities:
      tools: true
      structured_output: true
      vision: true
      streaming: true
      prompt_cache: true
      max_context_tokens: 200000
    backends:
      - provider: openai
        model: gpt-x
        region: us
      - provider: anthropic
        model: claude-x
        region: us
```

`capabilities`描述这个逻辑模型能够向Agent稳定承诺的能力，`backends`保存经过兼容性验证的真实后端。只有同时满足工具调用、结构化输出、多模态、上下文窗口等约束的后端，才能参与该逻辑模型的路由。模型升级如果可能改变任务行为，仍然需要经过评测后再更新注册信息。

在线推理路径不需要额外的模型发现请求。运行时直接在统一模型请求中携带逻辑模型名，网关使用已经加载的注册信息完成能力校验、候选后端过滤和后续路由：

```mermaid
flowchart LR
    CFG["平台配置 / 模型发布"] --> REG["模型注册表"]
    REG --> LOAD["网关加载生效配置"]

    RT["Agent运行时<br/>model = reasoning-large"] --> GW["LLM网关"]
    LOAD --> GW
    GW --> CHECK["能力校验"]
    CHECK --> FILTER["过滤兼容后端"]
    FILTER --> ROUTE["路由与实例调度"]
    ROUTE --> P1["OpenAI"]
    ROUTE --> P2["Anthropic"]
    ROUTE --> P3["自托管模型"]
```

如果控制台、SDK或开发工具需要展示当前可用模型，可以从同一注册表提供查询接口，例如`GET /v1/models`或平台自己的模型详情接口。这个查询接口用于展示和管理，在线模型调用仍直接进入统一推理接口。

## 2.3 模型路由、回退与实例调度

一次模型请求到达网关以后，路由不是在所有后端中随便选择一个，而是先从模型注册表得到逻辑模型对应的候选后端，再根据本次请求需要的能力和调用约束逐层过滤。工具调用、结构化输出、多模态、上下文窗口等能力决定后端是否具备执行条件；调用权限、区域与数据驻留、健康状态、成本和延迟策略继续缩小候选范围。只有通过这些约束的后端，才进入最终路由。

```mermaid
flowchart LR
    R["模型请求"] --> M["逻辑模型"]
    M --> C["能力约束"]
    C --> P["权限 / 区域 / 数据策略"]
    P --> H["健康状态"]
    H --> B["候选后端"]
    B --> R1["模型级路由"]
    R1 --> O["OpenAI / Anthropic / Gemini"]
    R1 --> S["自托管模型集群"]
    S --> I["实例级调度"]
    I --> G1["GPU实例 A"]
    I --> G2["GPU实例 B"]
    I --> G3["GPU实例 C"]
```

下面的伪代码只表达路由输入和处理顺序，不规定具体实现：

```python
required = infer_required_capabilities(request)

candidates = registry.backends_for(request.model)

candidates = [
    backend
    for backend in candidates
    if backend.supports(required)
    and backend.is_allowed(identity)
    and backend.matches_data_policy(request)
    and backend.is_healthy
]

backend = router.select(candidates, request)
```

自托管模型还需要继续选择具体推理实例。同一个模型可能运行在多台GPU上，每个实例都有自己的负载和KV缓存。简单轮询会把具有相同长前缀的请求分散到不同实例，导致重复执行Prefill。vLLM Production Stack提供的KV缓存感知和负载感知路由就是针对这一层：调度器既考虑某个实例是否已经拥有可复用的前缀缓存，也考虑它当前是否过载。缓存命中因此可以成为实例调度的输入。

路由、回退和重试需要分别处理。路由发生在请求开始前；回退是在目标后端不可用时切换到另一个已经验证兼容的后端；重试则重新提交同一次调用。模型已经产生部分流式输出以后，通常无法无感切换后端继续生成，网关只执行自己能够确认安全的重试和回退，是否继续当前Agent执行仍由运行时判断。

## 2.4 模型缓存

模型网关需要同时区分三类缓存，它们缓存的对象、是否仍然调用模型以及适用范围不同。

```mermaid
flowchart TB
    C["模型缓存"] --> P["提示 / KV缓存"]
    C --> E["精确响应缓存"]
    C --> S["语义响应缓存"]
    P --> P1["复用公共前缀计算<br>仍然调用模型"]
    E --> E1["完整请求命中<br>直接返回历史结果"]
    S --> S1["相似请求命中<br>直接返回历史结果"]
```

### 2.4.1 提示缓存复用模型前缀计算

Agent请求通常包含较大的稳定前缀，例如系统提示词、工具定义、已加载的Skill和连续模型历史。提示缓存的目标是让模型服务或推理引擎复用这些前缀的计算结果，降低首个Token延迟和重复输入成本。真正的KV缓存仍保存在模型供应商或自托管推理引擎中，LLM网关负责统一表达缓存意图、把它转换成后端支持的缓存参数，并记录缓存创建、读取和命中情况。

```mermaid
flowchart LR
    RT["运行时"] --> G["LLM网关"]
    G --> C["缓存策略转换"]
    C --> O["OpenAI"]
    C --> A["Anthropic"]
    C --> GM["Gemini"]
    C --> V["vLLM"]
    O --> K["供应商 / 推理引擎中的前缀缓存"]
    A --> K
    GM --> K
    V --> K
```

提示缓存依赖稳定前缀。系统提示词、工具定义和Skill内容如果每轮都发生无意义的顺序变化，即使语义相同，也会降低命中率。上下文构建仍以任务语义为准，网关不能为了提高缓存命中而自行改写Agent上下文。

### 2.4.2 响应缓存直接复用模型结果

精确响应缓存把完整请求映射到已有模型结果，命中以后不再调用模型。语义缓存进一步允许相似请求复用历史结果。这两类缓存可以直接降低请求成本，但对Agent请求的约束明显更严格：长期记忆、实时知识、用户身份、工具定义、权限和任务资源都会改变正确答案，包含工具调用或其他副作用的结果更不能因为文本相似就直接重放。

响应缓存应该由策略显式开启，例如：

```yaml
response_cache:
  enabled: true
  mode: exact
  ttl_seconds: 300
  bypass_when:
    - tools_present
    - personalized_context
    - realtime_data
    - side_effect_possible
```

精确缓存键至少需要覆盖真实模型与版本、完整请求内容和调用作用域；如果请求依赖知识、Skill或其他会变化的外部数据，还要把对应版本纳入缓存有效性判断。语义缓存除了这些约束，还需要限制可缓存任务类型和相似度阈值，不能作为Agent模型请求的默认优化。

## 2.5 权限、流量与成本治理

模型网关位于所有模型调用的统一入口，因此身份、模型访问权限、供应商凭据、限流和成本预算应该在同一条在线链路中完成，而不是分散到每个Agent应用。Agent应用只携带访问网关所需的调用身份，供应商密钥或凭据引用保留在网关侧；网关根据调用身份判断允许访问的逻辑模型，再为最终选中的真实后端加载对应凭据。

```mermaid
flowchart LR
    I["调用身份"] --> A["模型访问权限"]
    A --> Q["并发 / 请求量 / Token配额"]
    Q --> B["成本预算"]
    B --> R["模型路由"]
    R --> S["供应商凭据"]
    S --> P["真实模型服务"]
    P --> U["用量与成本归属"]
```

流量限制不能只看HTTP请求数。一次十万Token上下文调用与一次短请求对模型资源和费用的消耗完全不同，因此至少需要同时考虑并发数、请求量、输入Token、输出Token和成本预算。这些限制通常绑定到调用身份或团队作用域：

```yaml
principal: team-agent
allowed_models:
  - reasoning-large
  - general-fast
limits:
  rpm: 100
  tpm: 2000000
  concurrency: 20
budget:
  monthly_usd: 500
```

一次调用完成以后，网关需要记录实际供应商、真实模型、路由结果、输入输出Token、缓存命中、重试与回退以及最终成本，并把这些事实归属到用户、Agent、应用或团队。这里记录的是基础设施事实，任务是否完成、回答是否正确仍由后续观测与评估体系判断。

模型供应商密钥不应下发到每个Agent应用。网关保存供应商凭据或凭据引用，Agent应用只持有访问网关所需的身份。模型访问权限可以按租户、团队、应用或逻辑模型配置，防止任意Agent直接调用成本更高或数据策略不允许的模型。

模型网关至少要能够按并发、输入输出Token、请求量和成本预算限制调用，并记录实际供应商、真实模型、路由结果、缓存命中、重试和回退。后续观测体系使用这些事实计算成本、延迟和稳定性，网关本身不负责评价Agent答案质量。

## 2.6 一次模型请求怎样经过网关

前面的协议、模型注册表、路由、缓存和治理最终都会进入同一条在线调用链。运行时只发起一次模型请求，网关在请求路径中完成身份检查、模型约束校验、缓存判断、后端选择和协议适配，再把统一流式事件返回给运行时。

```mermaid
sequenceDiagram
    participant R as Agent运行时
    participant G as LLM网关
    participant M as 模型注册表
    participant P as 模型服务

    R->>G: POST /v1/responses
    G->>G: 身份、权限与配额检查
    G->>M: 读取逻辑模型配置
    M-->>G: 后端与能力元数据
    G->>G: 能力约束过滤
    G->>G: 检查响应缓存
    G->>G: 模型路由与实例调度
    G->>P: 转换后的供应商请求
    P-->>G: 流式响应
    G-->>R: 统一Responses事件
```

调用结果不能只返回一个笼统的“模型失败”。运行时需要知道失败发生在哪一层，才能决定是换模型、重试、等待额度恢复还是直接结束执行。网关需要保留失败发生的层级，例如：

```json
{
  "error": {
    "type": "backend_unavailable",
    "message": "no healthy backend is available for reasoning-large",
    "retryable": true,
    "request_id": "req_01..."
  }
}
```

常见失败至少需要区分能力不支持、权限拒绝、配额耗尽、无可用后端、后端超时和供应商协议错误。对于已经产生部分流式输出的请求，还要标记当前响应是否已经开始交付，避免运行时把一次部分成功的调用当成完全未执行重新提交。

一次请求结束以后，网关留下的实际供应商、真实模型、路由、缓存、Token、成本、重试和回退记录会成为后续观测数据；运行时则继续根据模型输出或错误结果推进当前Agent执行。

一次模型调用的数据路径

```mermaid
flowchart LR
    RT["运行时"] --> PROTO["统一模型协议"]
    PROTO --> AUTH["身份 / 权限 / 配额"]
    AUTH --> MODEL["解析逻辑模型与能力"]
    MODEL --> CACHE["缓存策略"]
    CACHE --> ROUTE["模型路由与实例调度"]
    ROUTE --> ADAPT["供应商协议适配"]
    ADAPT --> UP["模型服务"]
    UP --> STREAM["统一响应 / 流式事件"]
    STREAM --> RT
    STREAM --> USAGE["用量 / 成本 / 缓存 / 路由事实"]
```

### 本章参考资料

1. [Kong AI Gateway：AI Models](https://developer.konghq.com/ai-gateway/entities/ai-model/)
2. [Kong AI Gateway：AI Providers](https://developer.konghq.com/ai-gateway/ai-providers/)
3. [OpenAI API：Responses Prompt Cache](https://developers.openai.com/api/reference/cli/resources/responses/methods/create)
4. [Anthropic：Prompt Caching](https://platform.claude.com/docs/zh-CN/build-with-claude/prompt-caching)
5. [Google Gemini：Context Caching](https://ai.google.dev/gemini-api/docs/caching/)
6. [vLLM：KV Cache Aware Routing](https://docs.vllm.ai/projects/production-stack/en/latest/use_cases/kv-cache-aware-routing.html)
7. [Cloudflare AI Gateway：Caching](https://developers.cloudflare.com/ai-gateway/features/caching/)
8. [Kong AI Gateway：Semantic Cache](https://developer.konghq.com/ai-gateway/policies/ai-semantic-cache/)
