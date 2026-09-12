# 第四章｜Skill中心：搭建Skill注册与分发服务

Skill中心解决共享Skill的发布和分发问题。一个本地目录进入中心后，要形成可校验、可发布、可固定版本获取的资产；脚本是否执行以及怎样执行，仍由运行时和Sandbox控制。

## 4.1 Skill中心先把“可编辑目录”变成“可治理资产”

一个Skill留在单个项目里时，本地目录已经足够；一旦多个Agent应用开始共享同一批Skill，问题就不再只是“从哪里读取`SKILL.md`”。平台需要知道这个Skill是谁维护的、当前哪一版可以使用、完整包放在哪里、哪些调用方能发现它，以及一次执行最终固定到了哪个版本。Skill中心解决的正是这组问题。

最小实现可以由管理API、Skill注册表、Skill包存储和发现/分发接口组成。注册表只保存Skill的稳定身份、版本索引、来源、权限和发布状态；完整目录按不可变版本写入对象存储，`scripts/`、`references/`、`assets/`不会重复塞进关系数据库。运行时先通过发现接口拿到轻量元数据，真正选中某个Skill以后，再按固定版本读取`SKILL.md`和其他文件。Agent Skills定义包内部结构，Skill中心只管理包的生命周期，不另造一套Skill格式。

Skill中心作为独立服务部署，内部区分管理面和分发面：PostgreSQL保存元数据，对象存储保存版本包，分发链路再配合执行侧缓存降低读取延迟。Skill数量、下载量或权限治理压力上升后，管理面和分发面可以分别扩容，但它们始终位于Agent应用之外。

```mermaid
flowchart TB
    AUTHOR["Skill作者 / 管理员"] --> API["Skill管理API"]
    API --> VALIDATE["格式校验 / 安全扫描"]
    VALIDATE --> REG["Skill注册表"]
    VALIDATE --> STORE["Skill包存储"]

    REG --> DISC["发现接口"]
    STORE --> DIST["分发接口"]

    RT["Agent运行时"] --> DISC
    RT --> DIST
    DIST --> CACHE["执行侧版本缓存"]
    CACHE --> RT
```

Skill中心本身不执行任何脚本。它保存的是“哪一版Skill包含什么”，而不是“这段代码现在该不该运行”。脚本最终是否执行、以什么资源限制执行，仍由Agent运行时和沙箱服务决定。这个边界很重要：否则Skill中心会同时承担包管理、权限判断和代码执行，很快变成另一个运行时。

这里要保持管理链路和读取链路的职责分开：管理API可以修改草稿和发布状态，发现/分发链路只读取已经发布的版本。管理面临时不可用时，运行时仍然应该能够从缓存或对象存储读取已经固定的版本。

## 4.2 发布链路要经过校验、固化和发布

共享Skill不能靠“覆盖原目录”更新。平台需要先给Skill一个稳定身份，再把每次上传固化成不可变版本。稳定身份解决“这是什么Skill”，具体版本解决“这次执行到底用了哪一份内容”。版本一旦生成，文件内容和内容摘要就不再修改；下一次更新重新生成版本。这样才能回滚，也能在故障排查时准确还原某次执行使用的包。

一次发布从上传目录开始。管理API先接收完整Skill包，检查顶层`SKILL.md`是否存在、元数据是否满足Agent Skills规范，再检查路径穿越、异常符号链接、超大文件和不允许的文件类型。`scripts/`可以做静态扫描和依赖声明检查，但校验阶段不执行脚本。校验通过以后，对完整目录计算内容摘要，写入对象存储，再创建版本记录。只有显式发布的版本才进入发现结果。

Skill版本至少需要保存这些元数据：

```yaml
skill_id: code-review
owner: team:agent-platform
visibility:
  - team:backend
latest_version: sv_20260908_01
versions:
  sv_20260908_01:
    digest: sha256:...
    package_uri: s3://skills/code-review/sv_20260908_01.zip
    status: published
```

管理面不需要很多接口，先把创建、上传版本、校验、发布、撤回和查询历史做完整即可：

```plain text
POST   /skills
POST   /skills/{skill_id}/versions
POST   /skills/{skill_id}/versions/{version}/validate
POST   /skills/{skill_id}/versions/{version}/publish
POST   /skills/{skill_id}/versions/{version}/revoke
GET    /skills/{skill_id}/versions
```

这些接口属于Skill中心自己的管理API，不属于Agent Skills规范。发布动作只切换治理状态，不覆盖历史包。撤回也是一样：它阻止新的执行继续选择该版本，但已经固定到该版本的执行记录仍然保留。如果撤回原因涉及严重安全问题，平台还需要把版本加入阻断列表，让运行时在恢复旧执行时也拒绝继续加载，而不是只把它从“最新版本”里隐藏。

发布和分发之间最好隔一层只读索引。管理API完成发布后更新当前可见版本，发现接口读取这份索引；索引刷新失败时继续使用上一份有效结果。对象存储里的包用`skill_id + version + digest`定位，缓存也使用同一组稳定键，避免`latest`在执行过程中悄悄指向新内容。

```mermaid
flowchart LR
    UP["上传Skill目录"] --> SPEC["Agent Skills格式校验"]
    SPEC --> SCAN["脚本 / 文件安全扫描"]
    SCAN --> HASH["计算内容摘要"]
    HASH --> STORE["写入Skill包存储"]
    STORE --> VER["创建Skill版本"]
    VER --> PUB["发布"]
    PUB --> INDEX["进入可发现索引"]
```

`latest`只适合管理面展示和新执行第一次解析。Agent运行时真正选择Skill后，应马上把它解析成固定版本，并把版本ID写入当前执行状态。后续无论新版本是否发布，都继续读取原版本；下载缓存也以版本ID和内容摘要作为键。这样一次长任务不会在中途换Skill内容，Skill中心短暂不可用时，已经校验并缓存的固定版本仍能继续使用。

## 4.3 运行时按固定版本渐进加载，脚本交给沙箱

Skill中心在线链路要配合Agent Skills的渐进式加载，而不是把整个Skill仓库一次塞给运行时。发现接口先根据调用身份过滤可见范围，只返回`name`、`description`、Skill ID和可选择版本等轻量元数据。运行时判断某个Skill与当前任务相关后，先固定具体版本，再读取该版本的`SKILL.md`。只有正文明确引用参考资料、资源或脚本时，才继续按需读取对应文件。

组织里的Skill数量变多后，发现接口可以加入关键词、标签或语义检索，但检索只是缩小候选集合，不能绕过权限。权限过滤要在元数据返回前完成；否则调用方即使拿不到包，也可能从`name`、`description`里看到本不该知道的能力。发现结果还应带版本和摘要，让运行时能够判断本地缓存是否仍然对应同一份内容。

```mermaid
sequenceDiagram
    participant R as Agent运行时
    participant D as 发现接口
    participant P as Skill包存储
    participant S as 沙箱服务

    R->>D: 查询当前可见Skill
    D-->>R: name / description / skill_id / version
    R->>P: 获取固定版本SKILL.md
    P-->>R: SKILL.md
    opt 需要参考资料或资源
        R->>P: 读取references / assets
        P-->>R: 指定文件
    end
    opt 需要执行scripts
        R->>P: 获取script文件
        P-->>R: script + 固定版本信息
        R->>S: 创建受控环境并执行
        S-->>R: stdout / stderr / exit code / artifacts
    end
```

`allowed-tools`可以作为Skill声明的一部分被运行时读取，但Skill中心不能据此直接授予工具权限。真正执行脚本时，运行时先完成动作授权，再从Skill中心取得固定版本的脚本文件和必要资源，把它们交给沙箱。脚本可能是Python、Shell、JavaScript，也可能需要安装依赖；这些运行时差异由沙箱和Skill执行适配层处理，Skill中心不负责猜解释器，也不在自己的服务进程里执行未知代码。

分发链路还需要处理几个生产问题。对象存储暂时不可用时，本地已校验缓存可以继续服务；缓存缺失则明确返回版本不可获取，不能退回`latest`碰运气。版本被撤回以后，新的发现结果立即停止返回；缓存是否强制失效取决于撤回级别。中心可以记录“哪个Agent在哪次执行里加载了哪个版本”，这些事实用于追踪影响范围和排查分发问题，但它不评价Skill执行效果，也不介入Agent Loop。

### 本章参考资料

1. [Agent Skills：Specification](https://agentskills.io/specification)
2. [Agent Skills：Adding Skills Support](https://agentskills.io/client-implementation/adding-skills-support)
3. [Anthropic API：Skills](https://platform.claude.com/docs/en/api/http/skills)
4. [OpenAI：Skills in ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt/)
