# 第三章｜MCP网关：搭建MCP Server中心

MCP Server中心把散落在各Agent应用里的服务端接入、能力目录、授权和调用路径集中起来。运行时只面对统一MCP入口，服务接入、发布、托管和故障恢复都在中心内部完成。

## 3.1 MCP Server中心的最小架构

把MCP能力从单个Agent应用里抽出来以后，中心首先要解决的不是“怎么把请求转发出去”，而是怎样让一个MCP Server安全地进入公共服务池，并且在配置修改、凭据失效或者某个服务端故障时，不影响其他Agent继续使用已经稳定发布的能力。这里把服务接入和在线调用拆成两条链路。

接入链路由管理API负责。开发者提交MCP Server的连接方式、凭据引用和可见范围后，配置先进入服务端注册表，经过连接校验、协议探测和能力检查，再形成一份可以发布的修订。PostgreSQL适合保存这些权威数据：服务端的稳定标识、历次修订、当前发布版本以及启停状态都落在这里。OAuth客户端密钥、访问Token和其他敏感值不直接写入注册表，只保存Secret引用；真正的凭据由统一的Secret管理系统托管。

在线链路则尽量保持简单。MCP网关只读取已经发布的修订，把它加载成只读运行配置，并维护`tools/list`、`resources/list`等能力结果的短期缓存。Agent运行时的请求进入网关以后，不需要访问管理API，也不会碰到仍在编辑的草稿配置。Redis可以承担能力缓存和少量运行期数据，但它不是权威来源；缓存丢失时可以重新向上游MCP Server获取能力，不应该因此丢掉服务端的发布状态。

平台如果还要托管stdio或容器形式的MCP Server，再增加服务端控制器负责启动、停止、健康检查和实例回收。这个组件与网关分开很重要：网关面对的是在线请求流量，控制器面对的是进程和计算资源，两者的扩容方式完全不同。中心最小部署可以保留管理API、在线网关和服务端控制器三个独立职责，它们使用各自的进程和扩缩容策略；调用量和托管规模上升后，再按资源曲线拆成独立部署单元。

```mermaid
flowchart TB
    ADMIN["开发者 / 平台管理员"] --> API["MCP Server管理API"]
    API --> REG["服务端注册表"]
    API --> SEC["Secret / OAuth"]
    API --> CTRL["服务端控制器"]

    REG --> SNAP["已发布配置快照"]
    SNAP --> GW["MCP网关"]
    GW <--> CACHE["能力缓存"]

    RT["Agent运行时"] --> GW
    GW --> REMOTE["远程MCP Server"]
    GW --> LOCAL["平台托管MCP Server"]
    CTRL --> LOCAL
    SEC --> GW
    SEC --> CTRL
```

服务端注册表保存平台自己的管理数据，不取代MCP协议里的任何对象。`server_id`、修订版本、连接方式、凭据引用、可见范围和发布状态可以先落在PostgreSQL；Redis只承担`tools/list`等短期能力缓存和必要的运行期状态。真实密钥始终留在Secret管理系统，注册表只保存引用。平台托管的本地服务由服务端控制器调用容器或沙箱基础设施运行，MCP网关最终只拿到一个可连接实例，不再承担镜像构建、进程隔离和资源限制。

最小部署时，管理API和MCP网关完全可以来自同一份代码，但最好用两个进程启动。管理API需要读写草稿修订、执行校验并切换发布版本；网关只应该拿到已发布配置和运行期缓存。这样即使管理侧正在做迁移、发布或故障恢复，线上请求也不会因为一次配置编辑被一起拖住。服务端控制器可以先作为后台任务进程存在，只有本地托管的MCP Server数量和启动频率明显上升后，再单独扩容。

这里还要保留一份“最后可用”的发布快照。管理数据库短暂不可用时，已经运行的网关实例继续使用内存中的发布配置；新实例启动时可以从持久化快照或配置分发层恢复，而不是把管理数据库直接放到每次`tools/call`的关键路径上。能力缓存失效则是另一类问题，它只影响是否需要重新向上游读取列表，不应该改变哪个服务已经发布、谁有权使用它。

## 3.2 服务接入要经过注册、校验和发布

MCP Server接入中心以后，需要先形成一个稳定身份，再围绕这个身份维护一组不可变修订。稳定身份解决“这个服务是谁”，修订解决“这一版到底用哪个地址、哪套凭据、暴露哪些能力”。如果直接覆盖线上记录，配置改坏以后既难回滚，也很难解释某次调用究竟使用了哪一版服务。

一次接入通常从草稿开始。管理API先保存连接方式和凭据引用，然后真正建立MCP连接做校验。校验不只是探测HTTP端口是否存活，还要确认传输方式可用、协议版本能够协商、授权链路有效，并至少读取一次服务端能力。对会聚合到公共目录的工具，还应在这里检查名称冲突和平台权限策略。只有这些检查都通过，修订才进入可发布状态。

发布动作本身应该很轻：把某个已经校验通过的修订原子切换为当前生效版本，并通知在线网关刷新只读快照。旧修订继续保留，用于审计和快速回滚。这样管理员可以在不影响线上流量的情况下准备下一版配置，失败时也只需要把发布指针切回旧修订，而不是重新手工拼装一套连接参数。

MCP Server中心的接入配置至少要保存这些信息：

```yaml
server_id: github
revision: 12
deployment:
  type: remote
connection:
  transport: streamable_http
  endpoint: https://mcp.example.com/github
credential_ref: secret://mcp/github
visibility:
  - team:agent-platform
status: published
```

远程MCP Server和平台托管的本地服务，接入数据并不完全一样。远程服务主要保存传输方式、接入地址、授权方式和超时等连接信息，中心只负责连接和转发；stdio或容器形式的服务还需要记录镜像、启动命令、环境变量模板和资源限制，这些配置交给服务端控制器使用。两种形态进入在线链路以后应当收敛成同一种结果：网关拿到一个可连接的MCP服务实例，而Agent运行时不需要知道它背后究竟是远程HTTP服务还是本地进程。

管理API可以先只提供四类动作：`POST /mcp-servers`创建或修改草稿，`POST /mcp-servers/{id}/validate`执行连接和协议校验，`POST /mcp-servers/{id}/publish`切换当前发布修订，以及禁用服务。它们属于平台管理API，不属于MCP标准。一个最小接口可以这样组织：

```plain text
POST   /mcp-servers
GET    /mcp-servers/{server_id}
POST   /mcp-servers/{server_id}/validate
POST   /mcp-servers/{server_id}/publish
POST   /mcp-servers/{server_id}/disable
GET    /mcp-servers/{server_id}/revisions
```

这些接口只服务平台管理，不进入Agent运行时的在线调用路径。`validate`需要返回足够具体的结果，例如连接失败、OAuth授权失败、协议不兼容、能力读取失败或者工具名称冲突，而不是统一给出一个“校验失败”。只有把失败阶段保留下来，接入人员才知道应该改服务地址、凭据还是服务实现。

发布后，在线网关读取的是一份只读配置。可以通过消息通知主动刷新，也可以给配置加版本号让网关定期检查；无论采用哪种方式，请求处理都不应该在每次调用时回查管理API。服务地址、凭据、镜像或工具集合发生变化时继续创建新修订，校验通过后再切换当前发布版本。旧修订保留一段时间，既方便回滚，也能让调用日志准确记录“当时究竟使用了哪一版配置”。

## 3.3 在线网关直接暴露标准MCP协议

服务发布以后，Agent运行时只面对统一的MCP地址。请求背后的服务究竟运行在远程HTTP、容器还是本地stdio，对调用方都不再重要；这些差异已经在接入和托管阶段被中心消化。在线网关也不需要再发明一层平台私有的“工具调用协议”，它接收和返回的仍然是标准MCP消息。

一条请求进入网关后，处理顺序应该稳定下来：先识别调用方身份，再根据已发布配置判断请求允许访问哪些MCP Server和能力，然后确定目标服务端，取得对应的上游授权，最后转发请求。网关只处理这条基础设施链路，不读取Agent的Conversation、模型Session或执行状态，也不替运行时决定下一步应该调用哪个工具。

MCP 2026-07-28把核心请求改成可以独立处理的无状态形式，并提供`Mcp-Method`、`Mcp-Name`等路由信息。对中心化网关来说，这一点很重要：请求不必黏在某个网关实例上，普通负载均衡就可以把不同请求分发到不同实例。网关依据请求中的协议字段做路由和授权，如果请求头与JSON-RPC正文表达的信息冲突，应直接按协议错误处理，不能猜测哪一边“更可信”。下面是一条真实的`tools/call`请求：

```javascript
POST /mcp HTTP/1.1
Content-Type: application/json
MCP-Protocol-Version: 2026-07-28
Mcp-Method: tools/call
Mcp-Name: search_code

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "search_code",
    "arguments": {
      "query": "authentication middleware"
    },
    "_meta": {
      "io.modelcontextprotocol/clientInfo": {
        "name": "coding-agent",
        "version": "1.0"
      }
    }
  }
}
```

能力发现需要单独设计缓存，但缓存保存的仍然应该是上游MCP返回的能力结果，而不是中心自己复制出一套长期维护的工具定义。`tools/list`、`prompts/list`、`resources/list`等结果可以按照协议提供的缓存提示保存，缓存键至少包含`server_id`和当前发布修订，避免服务端升级后继续命中旧能力。

能力缓存保存服务端返回的原始列表，当前调用方能看到哪些内容，则在响应时再做权限过滤。否则同一份缓存如果提前按某个用户裁剪，很容易被其他用户错误复用。对于短暂的上游抖动，平台可以在明确的容忍窗口内继续使用最近一次成功结果，同时把刷新失败记录为运行状态；一旦服务被禁用、发布修订切换或者权限发生变化，则应主动使相关缓存失效，而不是等待TTL自然过期。

多个MCP Server挂在同一个入口后，`tools/list`的实现就变成“并行读取多个服务端能力、合并、过滤、返回”。这个过程适合异步并发，单个服务端读取失败时也不应该拖死整个目录查询。是否允许返回部分结果需要由平台策略决定，但必须把缺失服务和失败原因记录下来，避免调用方看到一个残缺目录却误以为这就是完整能力集合。

### 能力发现与缓存

```mermaid
sequenceDiagram
    participant R as Agent运行时
    participant G as MCP网关
    participant C as 能力缓存
    participant A as MCP Server A
    participant B as MCP Server B

    R->>G: tools/list
    G->>G: 身份与可见范围
    G->>C: 读取仍有效的列表
    alt 缓存缺失或过期
        G->>A: tools/list
        G->>B: tools/list
        A-->>G: tools + ttlMs/cacheScope
        B-->>G: tools + ttlMs/cacheScope
        G->>C: 更新缓存
    end
    G-->>R: 聚合并过滤后的工具列表
```

### 工具调用与路由

```mermaid
sequenceDiagram
    participant R as Agent运行时
    participant G as MCP网关
    participant A as MCP Server A

    R->>G: tools/call
    G->>G: 根据server来源与tool name路由
    G->>A: tools/call
    A-->>G: Tool Result
    G-->>R: Tool Result
```

多个服务端聚合到同一个入口后，还要处理工具重名。中心内部可以用`server_id + capability_name`作为稳定定位键；对外名称发生冲突时，可以在发布阶段拒绝冲突，也可以按平台规则增加命名空间。无论选哪一种，目录规则都只负责区分工具来源，不改动MCP工具本身的参数Schema。

## 3.4 身份、上游凭据和服务托管分开实现

一个MCP请求穿过中心时，往往会遇到不止一种身份。Agent运行时先向网关证明“谁在调用”；网关读取某个服务的能力列表时，可能使用平台自己的服务凭据；真正执行`tools/call`时，如果目标系统要求用户授权，又必须切换到当前用户对应的OAuth身份。把这些凭据混在一起，常见结果就是目录可以正常展示，真实调用却失败，或者不同用户错误共享了同一份上游授权。

因此，调用方身份、服务端发现凭据和实际调用凭据需要分别保存和解析。服务端注册表里只记录`credential_ref`一类引用，Secret、OAuth刷新Token和短期访问Token由专门的凭据系统管理。网关拿到请求后，根据当前调用方和目标服务决定应该解析哪一个凭据引用；凭据只进入连接上游所需的HTTP请求头、环境变量或进程环境，不进入模型上下文，也不应该作为普通工具参数暴露给模型。

OAuth还需要处理刷新并发。多个网关实例同时发现访问Token过期时，不能一起刷新并互相覆盖；可以用短锁或单飞机制让一个实例完成刷新，其他请求等待或复用新Token。刷新失败要区分“用户授权已经撤销”和“上游授权服务暂时不可用”，前者应阻止后续调用并要求重新授权，后者才有重试价值。

服务怎么运行是另一条链。远程Streamable HTTP服务通常只需要连接池、超时、健康状态和OAuth处理，网关可以直接代理；stdio或容器形式的服务则要由服务端控制器维护进程生命周期。控制器根据已发布修订判断当前是否有可用实例，没有时再启动，并把可连接的实例交给网关。镜像拉取、CPU/内存限制、网络策略和Secret注入应复用容器或沙箱基础设施，MCP中心只编排这些能力，不再自己造一套隔离机制。

```mermaid
flowchart LR
    CLIENT["Agent运行时"] -->|调用身份| GW["MCP网关"]
    GW -->|能力列表身份| LIST["tools/list / resources/list"]
    GW -->|上游调用身份| CALL["tools/call"]
    LIST --> REMOTE["远程MCP Server"]
    CALL --> REMOTE

    CTRL["服务端控制器"] --> LOCAL["容器 / stdio MCP Server"]
    GW --> LOCAL
    SECRET["Secret / OAuth"] --> GW
    SECRET --> CTRL
```

这套拆分也让扩容方式变得清楚。MCP网关本身可以保持无状态，前面放普通负载均衡后横向扩容；服务端控制器需要维护本地实例的运行状态，扩容时要避免两个控制器同时为同一个服务重复拉起进程。规模较小时可以靠数据库租约或分布式锁协调，服务数量再大以后再引入专门的调度器。

本地服务启动失败也应该被限制在自己的故障域里。控制器把该服务标记为不可用，并让能力聚合结果反映当前状态；其他远程服务和已经运行的本地服务继续工作。只有真正依赖这个服务的调用返回明确失败，统一入口本身不应该因为一个容器起不来而整体不可用。

## 3.5 一次MCP调用如何穿过整个中心

在线调用链应该在管理面不可用时仍能独立运行，失败时也能指出问题发生在哪一层。运行时发出标准MCP请求后，网关先从内存中的发布快照确定目标服务和当前修订，再校验调用方身份与能力权限。检查通过后才解析上游凭据并准备连接。远程服务直接复用连接池转发；平台托管的服务先向服务端控制器确认是否有可用实例，没有时再按已发布配置启动。启动成本较高的服务还可以由后台提前预热，不必等第一次`tools/call`到达才创建进程。

请求真正到达上游以后，网关应尽量保持MCP原有语义。合法的Tool Result、MCP协议错误、Tasks状态以及后续输入要求都原样沿协议返回，平台只在网络、路由、权限、凭据和托管运行这些基础设施层补充诊断信息。这样Agent运行时处理的是一套稳定协议，而不是每接入一种MCP Server就多理解一种平台包装。

```mermaid
sequenceDiagram
    participant R as Agent运行时
    participant G as MCP网关
    participant C as 配置 / 能力缓存
    participant S as Secret / OAuth
    participant U as MCP Server

    R->>G: tools/call
    G->>G: 调用身份、ACL、流量限制
    G->>C: 定位已发布服务与能力
    C-->>G: server_id / endpoint / credential_ref
    G->>S: 获取或刷新上游凭据
    S-->>G: 可用凭据
    G->>U: 标准MCP tools/call
    U-->>G: Tool Result / MCP Error
    G-->>R: 返回协议结果
```

失败处理要按发生阶段区分。服务未发布或能力不存在属于路由问题；调用方无权访问属于权限问题；OAuth失效属于凭据问题；目标端点不可达、连接断开和超时属于上游连接问题；容器启动失败或资源不足则属于托管运行问题。中心返回这些错误时可以附带`server_id`、当前修订、失败阶段以及是否建议重试，帮助运行时和运维系统做判断。上游已经返回合法MCP错误时则保留原始语义，不再压成统一的“工具执行失败”。

重试尤其要克制。`tools/list`这类只读请求通常可以在网络错误后安全重试，但`tools/call`可能触发写数据库、发消息、创建工单等副作用。网关不能因为连接超时就默认再次执行同一个工具，否则第一次请求其实已经在上游成功时，会产生重复动作。只有服务明确提供可安全重试的语义，或者平台能够依赖稳定的幂等标识判断重复请求时，才适合自动重试；其他情况把不确定结果返回运行时，由上层决定是否再次调用。

长时间调用和需要继续输入的请求仍沿用同一入口。Tasks扩展返回的任务句柄继续由网关转发查询和取消请求；Multi Round-Trip Requests返回输入要求时，网关负责传递`requestState`和后续输入，不自行替用户回答。它们描述的是MCP调用本身的协议状态，不会接管Agent执行。运行时拿到Tool Result、任务状态、输入要求或结构化失败后，再决定继续模型调用、等待用户、切换工具还是结束当前执行。

生产环境还要给这条链路留下足够的观测信息。一次调用至少记录请求标识、调用方、`server_id`、发布修订、能力名称、路由结果、上游耗时、总耗时和失败阶段；敏感凭据绝不能进入日志，工具参数和结果是否记录则要按数据分级处理，默认不应完整落盘。这样当某个MCP Server变慢时，可以判断问题出在网关排队、凭据刷新、服务启动还是上游执行，而不是只看到Agent侧的一次“工具超时”。

从部署角度看，网关、管理API和服务端控制器也要分别看待故障。管理API不可用时，已发布服务继续工作；Redis不可用时，能力列表可以退回上游读取，只是延迟上升；服务端控制器不可用时，远程MCP Server和已经存在的本地实例仍可继续服务，但新的本地实例无法启动。把这些降级路径提前设计清楚，MCP Server中心才真正具备共享基础设施应有的故障隔离能力。

### 本章参考资料

1. [Model Context Protocol：2026-07-28 Specification](https://blog.modelcontextprotocol.io/posts/2026-07-28/)
2. [Model Context Protocol：Authorization](https://modelcontextprotocol.io/specification/draft/basic/authorization)
3. [Kong AI Gateway：AI MCP Servers](https://developer.konghq.com/ai-gateway/entities/ai-mcp-server/)
4. [Docker MCP Gateway](https://docs.docker.com/ai/mcp-catalog-and-toolkit/mcp-gateway/)
5. [Docker MCP Catalog](https://docs.docker.com/ai/mcp-catalog-and-toolkit/catalog/)
