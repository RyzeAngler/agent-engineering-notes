# 第六章｜知识与检索服务：搭建中心化RAG系统

中心化RAG系统负责长期维护知识源和检索索引，并向多个Agent提供统一查询入口。知识同步、解析、分块和索引构建在后台持续运行，在线查询则稳定返回带权限、来源和引用的检索结果。

## 6.1 中心化RAG系统先拆开知识摄取和在线查询

多个Agent开始共享同一批产品文档、代码资料、制度文件和业务数据以后，RAG就不能继续作为每个应用里的一个`retrieve()`函数存在。平台需要长期维护知识源、原始文档、分块、权限和索引，还要处理数据变化、解析失败、索引重建以及高并发查询。真正需要搭建的是一套中心化知识系统，其中知识摄取和在线查询是两条资源模型完全不同的链路。

摄取链负责把外部知识变成可查询数据：注册知识源、同步变化、保存原始内容、解析Document、生成Chunk、计算Embedding并写入全文和向量索引。查询链只处理低延迟请求，根据调用身份和知识范围先做权限过滤，再执行BM25与向量召回、结果融合、Rerank和引用封装。两条链共享知识源、Document、Chunk及其版本关系，但不要求运行在同一进程。

```mermaid
flowchart TB
    ADMIN["知识管理员 / 外部数据源"] --> SOURCE["知识源管理接口"]
    SOURCE --> RAW["原始内容存储"]
    SOURCE --> JOB["摄取队列"]
    JOB --> WORKER["摄取任务进程"]
    WORKER --> PARSER["解析 / 规范化"]
    PARSER --> CHUNK["分块"]
    CHUNK --> EMB["Embedding"]
    CHUNK --> TEXT["全文索引"]
    EMB --> VECTOR["向量索引"]

    RT["Agent运行时"] --> RET["检索接口"]
    RET --> ACL["作用域 / 权限 / 过滤"]
    ACL --> TEXT
    ACL --> VECTOR
    TEXT --> FUSE["Fusion"]
    VECTOR --> FUSE
    FUSE --> RR["Rerank"]
    RR --> CITE["Chunk + Citation"]
    CITE --> RT
```

最小部署可以很朴素：对象存储保存原始文件，PostgreSQL保存知识源、Document、Chunk元数据、权限和加工状态，再选择一个支持全文和向量检索的后端。全文索引和向量索引可以落在同一产品，也可以分开。需要守住的是数据层次：原始内容和元数据是权威数据，搜索索引是可重建的派生结构。只要这条边界清楚，后面更换向量数据库或重建索引都不会要求调用方重新上传全部知识。

摄取任务与查询请求最好从一开始就使用不同进程。解析PDF、克隆代码仓库、运行OCR或批量Embedding会占用CPU、内存和模型额度；在线查询更在意毫秒到秒级延迟。早期可以共享数据库集群和基础设施，但任务队列、摄取任务进程和查询服务要保持独立职责，后续才能分别扩容。

## 6.2 摄取链把知识源稳定转换成Document、Chunk和索引

知识源可能是文件目录、网页、代码仓库、对象存储、数据库或内部文档系统。平台接入一个知识源时，先给它建立稳定身份并保存连接方式、同步范围、权限和解析策略。真正的数据同步通过后台任务完成：连接器先枚举当前内容，与上一版同步状态比较，找出新增、修改和删除的Document，再把变化项送入后续加工链。

一份Document进入加工链后，先保存原始内容或可稳定重新读取它的引用，然后解析正文与结构信息，再按当前分块策略生成Chunk。Chunk形成以后并行写入全文索引和Embedding链，最后提交这一版Document的加工状态。RAGFlow把Parser、Transformer、分块和Indexer拆成独立步骤，这种分层很适合中心化服务，因为任何一步升级都可以从稳定上游重新生成，而不必修改Agent应用。

管理面提供知识源注册、触发同步和查询任务状态等接口：

```plain text
POST   /knowledge-sources
GET    /knowledge-sources/{source_id}
POST   /knowledge-sources/{source_id}/sync
GET    /knowledge-sources/{source_id}/documents
GET    /ingestion-jobs/{job_id}
DELETE /knowledge-sources/{source_id}
```

一次同步任务至少区分排队、处理中、部分失败、完成和失败。单个Document解析失败时记录失败项并继续其他文档，不要让一个损坏的PDF把整个知识源卡死。任务状态还要保存已发现、已处理、失败和待删除的数量，这样管理端才能判断一次同步到底完成到了什么程度。

```mermaid
sequenceDiagram
    participant A as 知识源管理接口
    participant Q as 摄取队列
    participant W as 摄取任务进程
    participant O as 原始内容存储
    participant M as 元数据存储
    participant T as 全文索引
    participant V as 向量索引

    A->>M: 创建Source / 同步版本
    A->>Q: 创建摄取任务
    Q->>W: 分发Document任务
    W->>O: 获取原始内容
    W->>W: 解析 / 规范化 / 分块
    W->>M: 写入Document / Chunk / ACL / lineage
    W->>W: Embedding
    W->>T: 写入全文索引
    W->>V: 写入向量索引
    W->>M: 提交处理状态与版本
```

知识源 → Document → Chunk的派生关系必须稳定保存。每个Document记录源侧标识、内容摘要和源版本，每个Chunk记录所属Document、位置、分块策略和内容摘要；Parser版本、分块策略、Embedding模型和索引版本也进入元数据。这样同一任务被重复投递时，可以判断这份Document是否已经按当前版本处理过；组件升级时，也能准确找到哪些下游数据需要重建。

写索引时不要先删除旧版本再慢慢生成新版本。对于单文档更新，可以先生成完整的新Chunk和索引记录，确认成功后再切换当前版本并回收旧数据；对于全库重建，则使用独立索引版本。这样解析或Embedding中途失败时，线上查询还能继续使用上一份完整数据。

## 6.3 查询链先限数据范围，再做混合召回和Rerank

查询请求进入知识服务后，第一步不是Embedding，而是确定“这次允许查哪些知识”。调用身份、知识源作用域以及Document/Chunk上的ACL先转成检索过滤条件，后面的BM25和向量查询都只在允许范围里执行。不能先在所有租户数据上召回，再在最终答案阶段删除越权结果；即使正文最后没有泄露，召回日志、Rerank输入和缓存都可能已经接触了不该访问的数据。

在允许范围里，BM25和向量搜索可以并行召回。关键词检索更擅长精确术语、代码标识和专有名词，向量搜索更适合语义相近但措辞不同的内容。两路结果先通过RRF或其他融合方法得到候选集合，再把较小候选集交给Rerank模型做精排。Weaviate和OpenSearch都提供类似的混合检索与融合能力。这里不需要把某个产品的查询DSL暴露给Agent运行时，知识服务只对外提供稳定的检索语义。

    查询接口还要让调用方明确表达数据范围和检索约束。

检索接口要同时表达数据范围、召回方式和结果数量，不能只传一句`query`给“向量数据库”。

```json
{
  "query": "Agent运行时如何恢复一次中断执行？",
  "scope": {
    "knowledge_base_ids": ["agent-book"],
    "project_id": "dobby"
  },
  "filters": {
    "status": "active",
    "source_type": ["document", "repository"]
  },
  "retrieval": {
    "keyword_top_k": 50,
    "vector_top_k": 50,
    "fusion": "rrf",
    "rerank_top_n": 10
  }
}
```

服务内部再把它展开成一条可观测的查询链：

```mermaid
flowchart LR
    Q["查询"] --> F["作用域与权限过滤"]
    F --> K["关键词召回"]
    F --> V["向量召回"]
    K --> M["结果融合"]
    V --> M
    M --> R["重排"]
    R --> C["来源与引用封装"]
    C --> RT["返回Agent运行时"]
```

最终结果至少保留`chunk_id`、`document_id`、`source_id`、正文、召回分数、重排分数和来源位置。来源位置不要在最后临时拼字符串，而应该在摄取阶段就保存页码、章节、URL、代码路径或其他可回溯位置。运行时拿到Chunk以后既可以直接构建上下文，也可以继续读取Document原文并生成用户可核对的引用。

查询链还需要明确超时和降级顺序。Rerank服务超时，可以在策略允许时退回融合后的候选；向量索引不可用时，是否只用BM25要由知识库和任务类型决定；权限服务或作用域解析失败则不能降级成“查全部”。不同阶段的失败语义要保留下来，运行时才能判断这是“没有找到知识”还是“检索链少了一层能力”。

## 6.4 更新、删除和索引重建沿派生关系传播

同步任务发现新增、修改或删除后，根据知识源 → Document → Chunk关系定位受影响范围。Document内容变化时只重新处理对应Document，不需要全库重建；知识源删除时则先把它从可查询范围中摘除，再异步清理Document、Chunk、全文索引和向量索引。查询层不能因为清理任务还没跑完，就继续命中已经删除的知识。

Parser、分块策略、Embedding模型或索引结构升级时，不直接覆盖生产索引。后台先构建新版本，检查Document数量、Chunk数量、失败率和一组固定检索样例，确认基本完整性和检索质量后再切换查询版本。旧版本保留到回滚窗口结束。中心化RAG真正有价值的地方之一，就是这些升级只发生在知识系统内部，Agent应用继续调用同一个查询接口。

任务临时上传的合同、CSV或代码压缩包也可以复用同一套解析、分块和检索实现，但它们仍然属于任务资源。临时知识源和Chunk继承Conversation、Execution或Resource作用域，并随任务资源的保留策略删除，不能因为经过中心化RAG就自动进入组织长期知识库。共享的是处理能力，不是数据所有权。

### 本章参考资料

1. [RAGFlow：Core Ingestion Pipeline Components](https://github.com/infiniflow/ragflow/blob/main/docs/guides/agent/ingestion_pipeline/understand_core_ingestion_pipeline_components.md)
2. [Weaviate：Hybrid Search](https://docs.weaviate.io/weaviate/concepts/search/hybrid-search)
3. [Weaviate：Reranking](https://docs.weaviate.io/weaviate/concepts/reranking)
4. [OpenSearch：Hybrid Search](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/index/)
5. [OpenSearch：Reciprocal Rank Fusion](https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/rrf/)
