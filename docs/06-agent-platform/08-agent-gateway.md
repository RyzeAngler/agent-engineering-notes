# 第八章｜Agent网关：搭建统一Agent服务入口

Agent网关面对的是已经独立部署的多个Agent服务。它负责服务注册、发现、版本路由和结果交付，并在需要时映射A2A协议，但不复制Application Service和Agent Runtime的职责。

## 8.1 Agent服务中心由服务注册表和在线网关组成

Agent应用已经有Application Service、运行时和Execution状态。多个Agent应用开始独立部署以后，平台新增的不是另一套Agent Runtime，而是一层统一服务入口：服务注册表保存哪些Agent可以被调用、当前有哪些部署版本、每个版本的访问地址和协议能力；Agent网关加载已经发布的服务快照，对外完成认证、服务发现、版本路由、协议转发和长连接管理。

Prompt、Tool、Memory、模型Session和内部执行状态都不复制到服务注册表。注册表只描述“这个Agent服务在哪里、以什么协议调用、哪些版本已经发布”。真正的Conversation、Execution和Artifact仍然由Agent应用维护。这样网关可以独立扩容和发布，却不会变成第二个Application Service。

```mermaid
flowchart TB
    ADMIN["Agent开发者 / 发布系统"] --> API["Agent管理API"]
    API --> REG["Agent服务注册表"]
    REG --> SNAP["已发布服务快照"]
    SNAP --> GW["Agent网关"]

    USER["用户 / 外部系统"] --> GW
    OTHER["其他Agent"] --> GW

    GW --> V1["Agent App v1"]
    GW --> V2["Agent App v2"]
    V1 --> STORE["Execution / Conversation / Artifact"]
    V2 --> STORE
```

最小实现可以用PostgreSQL保存`agent_id`、版本、服务地址、支持协议、可见范围和发布状态。健康状态更适合放在运行期缓存或服务发现层，不要把每秒变化的探活结果和发布配置写成同一种权威数据。网关通过配置推送或版本检查加载只读快照，每次在线请求不回查管理API。

一个部署版本进入服务中心也应该经过注册、校验和发布。发布系统提交服务地址和版本信息后，管理面先检查健康端点、协议握手和必要的Agent Card，再把该版本标记为可发布；发布动作只切换在线路由状态。旧版本继续保留到没有活跃Execution依赖它，或者回滚窗口结束。这样新版本出错时可以直接撤流或回滚，不需要临时修改每个调用方配置。

管理接口可以先保持很小：

```plain text
POST   /agents
POST   /agents/{agent_id}/versions
POST   /agents/{agent_id}/versions/{version}/validate
POST   /agents/{agent_id}/versions/{version}/publish
POST   /agents/{agent_id}/versions/{version}/disable
GET    /agents/{agent_id}/versions
```

这些接口是平台管理面，不属于A2A协议。管理面短暂不可用时，已经发布的Agent服务仍然通过最后一份有效快照处理流量。

## 8.2 服务发现和版本路由共用一份已发布服务视图

组织内部调用方可以直接查询服务注册表生成的可见Agent列表；跨平台或Agent-to-Agent互操作则优先使用A2A已有的Agent Card，不再创造第二套外部能力描述。Agent Card声明Agent身份、服务地址、认证要求、支持的交互方式和Skills，固定地址发现时可以通过`/.well-known/agent-card.json`提供；企业内部也可以由网关统一生成和返回。

服务注册表和Agent Card不是同一个对象。注册表面向平台发布，可能同时保存v1、v2、灰度版本、区域实例和内部健康信息；Agent Card面向调用方，只描述当前允许看到的稳定能力和入口。网关可以根据已发布配置生成Agent Card，并把其中的服务URL改写成统一网关地址，让调用方始终从同一个入口进入。

真正路由请求时，网关先根据调用身份过滤可见Agent，再选择允许的发布版本。新Execution可以进入灰度版本，已经存在的Execution则需要保持版本亲和：恢复、继续输入或重新订阅同一个长任务时，必须回到能够理解原执行状态的版本，不能因为灰度权重变化中途切换实现。这个映射可以由Agent应用返回的执行标识、网关路由记录或共享执行元数据完成，但网关不读取Checkpoint内容来做业务判断。

## 8.3 同步、流式和异步交付共用同一份Execution状态

简单请求可以在一次HTTP调用中等待Agent完成并直接返回；需要边运行边展示结果时，网关转发SSE等流式事件；耗时较长的任务则尽快返回任务或执行标识，调用方之后查询状态、重新订阅流或接收异步通知。三种交付方式只是客户端等待结果的方式不同，底层都应该指向Agent应用里同一份Execution状态。

流式连接尤其不能和Execution生命周期绑死。浏览器断网、负载均衡超时或客户端切后台都会让SSE断开，但Agent任务可能仍在运行。网关需要支持调用方带着任务/执行标识重新订阅，并从应用侧继续获取后续事件；如果应用支持事件序号，还可以从最后确认位置续传。网关断线不能自动取消任务，除非协议和调用方明确要求取消。

异步通知则要处理Webhook地址校验、签名、重试和重复投递。网关只负责把“状态发生变化”可靠交出去，最终权威状态仍由Agent应用保存。通知失败后，调用方应始终能够通过查询接口重新获取当前任务状态，而不是把Webhook本身当成唯一状态源。A2A的流式和Push Notification能力可以直接承载这些交付方式。

## 8.4 A2A对象只做协议映射，不替换内部对象

A2A定义Agent Card、Message、Task、Artifact和上下文标识，用来让不同实现的Agent互相调用。Agent网关可以在边界上完成这些对象与现有应用对象的映射，但不应该为了兼容A2A重新设计内部数据模型。

A2A Task对应远程调用看到的工作单元，内部仍由`execution_id`和Execution状态驱动；A2A Artifact可以引用已有任务产物，实际文件继续由任务资源与产物存储管理；A2A上下文标识用于协议侧关联多次交互，也不等于模型Session。网关需要保存的是映射关系，例如`a2a_task_id → execution_id`和`artifact_id → resource_id`，而不是复制完整的Execution或Artifact内容。

映射关系还要考虑生命周期。A2A客户端查询一个Task时，网关根据映射读取Agent应用当前状态再生成协议响应；Task完成后映射可以按保留策略继续存在一段时间，便于客户端查询历史。Agent应用删除Execution或Artifact时，网关不能继续返回一个看似正常但已经失去内部来源的外部对象。

## 8.5 一次Agent调用在网关里只处理服务层问题

一次请求进入Agent网关后，处理顺序可以固定为：验证调用身份，确定目标Agent和可访问版本，选择健康后端，把外部协议转换成Agent应用接受的请求格式，再转发同步、流式或异步结果。调用完成后记录实际版本、路由后端、外部Task与内部Execution的关联、总耗时和失败阶段。这些都是服务基础设施事实。

失败也按服务层分开。Agent未发布或版本不存在属于路由问题；调用方无权访问属于权限问题；没有健康实例属于服务可用性问题；SSE中断属于交付问题；Agent应用返回业务错误则保留应用原有语义。对已经创建Execution的请求，网关不能因为客户端重试就无条件创建第二个任务，需要利用协议中的任务标识或平台调用标识判断这是继续已有任务还是发起新任务。

网关可以集中处理认证、访问控制、限流、连接超时和外部审计，但不读取模型Session决定任务步骤，也不推进Tool Call循环。它只解决请求交给哪个Agent、哪一个版本，以及结果怎样交付；Agent下一步做什么始终由应用和运行时控制。

### 本章参考资料

1. [A2A：Core Concepts](https://a2a-protocol.org/latest/topics/key-concepts/)
2. [A2A：Streaming and Asynchronous Operations](https://a2a-protocol.org/latest/topics/streaming-and-async/)
3. [A2A：Agent Discovery](https://a2a-protocol.org/latest/topics/agent-discovery/)
