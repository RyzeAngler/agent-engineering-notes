# 第七章｜沙箱服务：搭建受控执行平台

沙箱服务提供独立于Agent宿主进程的受控计算环境。Skill脚本、生成代码和其他环境不确定的程序都在这里准备依赖、执行进程、读写文件和产生结果，同时受到网络、Secret和资源限制。

## 7.1 沙箱平台把环境生命周期和进程执行分开

Agent运行时需要的不是宿主机上的一个远程Shell，而是一块有明确生命周期和安全边界的临时计算环境。一次任务里可能连续执行多个Skill脚本、生成中间文件、安装依赖，再运行测试或转换程序。如果每条命令都新建环境，前一步产生的文件和依赖无法复用；如果所有任务共享同一个环境，又会把文件、进程和凭据混在一起。因此更合理的基本单位是“任务拥有一个Sandbox，任务中的多次执行复用它”。

平台内部可以拆成沙箱接口、调度器、环境管理器和实际执行后端。调度器选择有足够CPU、内存和磁盘的节点，环境管理器负责创建、暂停、恢复和销毁Sandbox，执行后端可以是容器、MicroVM或其他隔离技术。Snapshot/Image、网络策略和Secret系统为环境准备提供输入，但这些能力不改变Sandbox本身的生命周期。

```mermaid
flowchart TB
    RT["Agent运行时"] --> API["沙箱接口"]
    API --> SCHED["调度器"]
    SCHED --> MGR["环境管理器"]
    MGR --> C["容器执行后端"]
    MGR --> VM["MicroVM执行后端"]

    IMG["Image / Snapshot存储"] --> MGR
    NET["网络策略"] --> MGR
    SEC["Secret / 出站代理"] --> MGR
    RES["任务资源 / 产物存储"] <--> MGR
```

Sandbox元数据可以先放在关系数据库，记录`sandbox_id`、所属任务、状态、资源规格、基础Snapshot、所在节点、创建时间和回收策略；工作目录、运行中的进程和临时端口则属于实际执行环境。平台规模较小时，接口、调度器和环境管理器完全可以放在同一个服务进程里，执行节点通过内部协议接受创建和进程操作。Sandbox数量和调度压力上来以后，再把调度和节点管理独立拆出。

这里要区分任务状态和Sandbox状态。Agent的Execution仍由运行时管理，Sandbox只记录计算环境是否`creating`、`ready`、`running`、`stopped`或`deleted`。运行时可以保存`sandbox_id`作为执行资源引用，但沙箱服务不能因为某个环境还活着，就推断Agent任务也还在继续。

    对外接口最好把“环境”和“进程”分成两个资源。

沙箱创建接口需要直接表达基础环境、资源、网络和凭据约束。

```json
POST /v1/sandboxes
{
  "snapshot": "python-3.12-agent",
  "resources": {
    "cpu": 2,
    "memory_mb": 4096
  },
  "network": {
    "mode": "allowlist",
    "domains": ["pypi.org", "files.pythonhosted.org"]
  },
  "mounts": [
    {
      "resource_id": "res_123",
      "target": "/workspace/input",
      "mode": "read_only"
    }
  ],
  "ttl_seconds": 1800
}
```

环境创建后，真正执行动作时再提交进程请求：

```json
POST /v1/sandboxes/sb_42/processes
{
  "argv": ["python", "scripts/analyze.py", "--input", "/workspace/input"],
  "cwd": "/workspace",
  "timeout_seconds": 120,
  "credential_refs": ["repo_read_token"]
}
```

接口里优先使用`argv`数组、工作目录和环境变量引用，而不是把模型生成的一整段Shell字符串直接交给宿主机。运行时先判断这次动作是否允许执行，沙箱只负责在已经批准的范围里运行。两层职责不能互相替代：Sandbox很安全，不代表模型可以执行任何命令；运行时批准了命令，也不代表可以绕过Sandbox回到宿主机。

## 7.2 创建环境时固定资源、生命周期和基础环境

创建Sandbox时就把CPU、内存、磁盘、区域、最长存活时间、网络策略和需要挂载的任务资源固定下来。不同任务可以选择不同基础环境，例如代码任务预装Git、Python、Node和编译工具，数据任务预装常用数据处理库。资源限制是环境属性，不应该等某条命令执行到一半才临时决定“最多能用多少内存”。

环境准备往往比单条脚本本身更耗时间。稳定的系统依赖和语言Runtime适合固化到Image或Snapshot，项目依赖和Skill依赖则跟随当前固定版本安装。依赖安装完成后可以形成新的可复用Snapshot，但不能把某个具体任务生成的数据一起带进公共基础环境。

高频场景还可以增加预热池（Warm Pool），提前准备一批已经启动、但尚未分配给任务的环境。任务领取以后，这个Sandbox就只属于当前任务，不能再被其他Agent并发复用工作目录。预热池解决的是启动延迟，不是共享状态。

```plain text
基础Image / Snapshot
        ↓
   可选Warm Pool
        ↓
创建任务Sandbox
        ↓
挂载当前任务资源
        ↓
安装或恢复项目级依赖
        ↓
进入ready状态
```

生命周期策略需要和成本一起设计。短任务可以在Execution结束后立即销毁；需要多轮交互的代码任务可以保留到一段空闲时间后自动停止；暂停后是否允许恢复，取决于底层执行后端是否能保存工作目录和必要进程状态。无论采用哪种策略，最终都要有硬性的最长保留时间，避免Agent异常退出后留下长期占用CPU、磁盘或公网端口的孤儿环境。

## 7.3 文件、进程、网络和Secret都受同一环境策略约束

沙箱接口至少要覆盖文件上传/下载、目录操作、进程启动、进程状态、终止和环境销毁。运行命令时传`argv`、工作目录、环境变量引用、timeout和输出上限等结构化字段。需要连续状态的Python解释器或Notebook也可以运行在Sandbox内部，但它们仍然受同一文件系统、网络和资源边界约束，不因为“是交互式解释器”就获得额外权限。

最小接口可以围绕一个`sandbox_id`组织：

```plain text
POST   /sandboxes
GET    /sandboxes/{sandbox_id}
PUT    /sandboxes/{sandbox_id}/files/{path}
GET    /sandboxes/{sandbox_id}/files/{path}
POST   /sandboxes/{sandbox_id}/processes
GET    /sandboxes/{sandbox_id}/processes/{process_id}
POST   /sandboxes/{sandbox_id}/processes/{process_id}/terminate
POST   /sandboxes/{sandbox_id}/snapshots
DELETE /sandboxes/{sandbox_id}
```

环境资源和进程资源保持分离；stdout/stderr可以通过流式响应、WebSocket或其他进程协议交付。

网络默认收紧。创建Sandbox时可以完全禁止出站，也可以配置域名或CIDR白名单，再通过受控代理访问必要服务。Daytona提供的`domainAllowList`、`networkAllowList`、`networkBlockAll`和`outboundProxyUrl`就是这类能力。网络规则在环境创建时生效，不能靠Prompt提醒模型“不要访问某个域名”。

Secret也不能当成普通环境变量随手注入。长期密钥不写入工作目录、命令行和日志；更安全的做法是按任务和目标服务生成短期凭据，或者让出站代理在请求真正发往允许目标时再完成Secret替换。Sandbox里的未知代码拿到的是一次受限访问能力，而不是平台长期密钥本身。

CPU、内存、磁盘、执行时间、进程数和输出量都需要硬限制。超时后终止进程，OOM、磁盘不足、网络被拒绝分别返回可判断的错误。最重要的一条是不允许“沙箱失败后自动在宿主机重试”，否则整个隔离层会在最需要它的时候被绕开。

## 7.4 一次Skill脚本或代码工具执行要贯穿Sandbox生命周期

运行时决定执行Skill脚本、Shell命令或生成代码以后，先检查当前Execution是否已经有可复用Sandbox。没有时才根据任务类型选择基础Snapshot和资源规格创建环境，把必要任务资源复制或挂载到工作目录；有现成环境时直接继续使用，保留前面步骤安装的依赖和产生的中间文件。

执行请求提交后，Sandbox返回stdout、stderr、exit code、执行时间和资源使用事实。脚本需要的Python、Node、Shell或其他运行方式由执行适配层根据固定Skill版本准备，模型不必每次自己猜完整启动命令。真正需要长期交付的文件从工作目录复制到任务资源/产物存储，并登记成已有Resource或Artifact；Sandbox目录只是一块临时工作区，环境被销毁后不承担长期保存责任。

```mermaid
sequenceDiagram
    participant R as Agent运行时
    participant S as 沙箱接口
    participant M as 环境管理器
    participant B as 执行后端
    participant A as 任务资源 / 产物存储

    R->>S: create(snapshot, limits, network, secrets)
    S->>M: 调度并创建Sandbox
    M->>B: 启动隔离环境
    B-->>S: sandbox_id / ready
    R->>S: upload/mount任务资源
    R->>S: exec(argv, cwd, timeout)
    S->>B: 执行进程
    B-->>S: stdout / stderr / exit_code / metrics
    opt 产生需要长期保存的文件
        R->>S: export artifacts
        S->>A: 写入任务资源 / Artifact
        A-->>R: resource_id / artifact metadata
    end
    R->>S: stop / delete
    S->>M: 回收环境
```

执行失败必须保留层级。`exit_code != 0`表示进程自己失败，运行时通常可以把stderr交给模型继续修正；依赖安装失败、timeout、OOM、network_denied、disk_full、sandbox_unavailable则是不同的环境或基础设施状态。沙箱接口把这些事实结构化返回，运行时再决定重试、修改命令、扩大资源、换方法或终止任务。

连续多轮任务可以保留同一个Sandbox以复用工作目录和进程状态，也可以暂停后恢复；但恢复必须绑定原来的Execution或明确授权的新执行。Sandbox最终被销毁后，真正需要保留的代码、报告、日志和其他产物已经进入任务资源存储，因此结果生命周期不依赖Sandbox是否继续存在。

### 本章参考资料

1. [Daytona：Sandboxes](https://www.daytona.io/docs/en/sandboxes/)
2. [Daytona：Process and Code Execution](https://www.daytona.io/docs/process-code-execution)
3. [Daytona：File System Operations](https://www.daytona.io/docs/file-system-operations/)
4. [Daytona：Network Limits](https://www.daytona.io/docs/en/network-limits/)
5. [Daytona：Snapshots](https://www.daytona.io/docs/snapshots/)
