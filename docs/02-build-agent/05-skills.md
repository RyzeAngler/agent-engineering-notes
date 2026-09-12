# 第五章｜Skill：按需加载专业方法与资源

Prompt规定Agent长期遵循的目标、规则和行为边界，Tool提供可执行动作，Skill保存完成一类任务所需的方法、参考资料、确定性程序和输出要求。Skill本身不增加权限，只有任务需要时，宿主才会加载相应内容。

本章先解释Skill的通用职责，再用一种本地Skill包实现贯穿导入、发现、加载和执行过程。`catalog.json`、目录布局、对象名称和运行时Tool都属于这套参考实现，不是Agent Skills规范强制规定的结构。

## 5.1 Skill解决的是“怎样完成一类任务”

一个Agent可能已经能读文件、搜代码、调用服务和执行命令，但这些Tool只说明“能做什么”，没有说明一类任务应该怎样安排动作。Skill补充的是任务方法，不重复声明已有能力。

| 组件 | 主要回答的问题 | 典型内容 |
| --- | --- | --- |
| Prompt | 这个Agent长期遵循什么规则 | 角色、边界、稳定约束、通用输出契约 |
| Tool | Agent能够执行什么动作 | 名称、参数约束、执行入口、权限要求 |
| MCP | 外部能力怎样以标准协议连接 | 服务发现、调用协议、传输和错误约定 |
| Skill | 某类任务怎样组合知识与动作 | 步骤、判断原则、参考资料、脚本、模板和验收条件 |

例如，代码审查Skill可以规定：先确定变更范围，读取受影响的实现和测试，只报告有证据支持的问题，并在必要时运行确定性检查。最后按约定的结构输出。文件读取和命令执行仍由Agent已有的Tool、MCP或宿主执行器负责。

Skill不是Tool的别名，也不是包在Tool调用外面的另一层。它只影响模型在当前任务中的判断和动作顺序，不能通过一段文本取得新的权限。

## 5.2 Skill包导入到本地

下面采用一种范围明确的本地实现：宿主接收本地压缩包或指向压缩包的URL，导入完成后只使用本地副本，不在运行时依赖原始地址。示例默认支持`.tar.gz`和`.zip`；增加其他格式时，只需扩展格式识别、校验和解包过程，不必改变后续的本地目录、catalog和运行时接口。导入流程如下：

```mermaid
flowchart TB
    A["本地压缩包或URL"] --> B["下载到临时文件"]
    B --> C["识别并校验.tar.gz或.zip"]
    C --> D["安全解包与定位SKILL.md"]
    D --> E["校验元数据和目录边界"]
    E --> F["发布到本地skills目录"]
    F --> G["更新catalog.json与索引"]
```

下载、解包和发布都发生在安装阶段，不是模型调用时的能力。URL和压缩包属于不可信输入：限制下载大小和超时，校验扩展名与实际格式，拒绝路径穿越和危险符号链接，解包前检查文件数量与展开后大小，必要时要求内容摘要或人工确认。`.tar.gz`和`.zip`只是默认格式，不能因此直接解包。安装完成后，Agent不必知道Skill来自哪个地址。需要审计时可以另记导入日志，但这份日志不参与发现、加载或授权。

建议把本地目录作为运行时唯一的事实来源：

```plain text
skills/
├── catalog.json
├── code-review/
│   ├── SKILL.md
│   ├── references/
│   ├── scripts/
│   └── assets/
└── data-analysis/
    └── SKILL.md
```

## 5.3 Skill包格式与入口文档

Skill包最小的可运行单元是一个目录，根目录必须包含`SKILL.md`。包内还可以包含`references/`、`scripts/`和`assets/`：`SKILL.md`保存方法说明，references存放按需读取的资料，scripts保存可重复执行的程序，assets保存模板和其他输入资源。

`scripts/`里的文件只是Skill随包携带的可执行资源，不会因为放进这个目录就自动获得宿主进程的执行权限。Skill被选中后，模型可以按照`SKILL.md`给出的命令请求运行脚本，真正的执行仍然进入Agent已有的Tool与Runtime执行链路。宿主不应直接在Agent服务进程或开发机环境中运行这些脚本，尤其是来源不受完全信任的第三方Skill。

Agent Skills规范只定义`scripts/`可以包含可执行代码，并没有规定统一的脚本语言、解释器或依赖环境。实际Skill可能使用Python、Shell、JavaScript或其他运行时，也可能依赖额外的CLI、系统库和第三方包。工程上更稳妥的做法是把脚本放进沙箱执行：先根据`SKILL.md`中的运行命令和脚本自身声明确认解释器与依赖，再创建隔离环境，在隔离环境中准备依赖并执行。依赖安装也应留在这个环境里，不要自动修改宿主机的全局Python、Node或系统包。缺少解释器、依赖无法安装，或者Skill没有给出明确执行方式时，应返回可诊断的失败，而不是猜测命令继续运行。

沙箱只开放这次脚本真正需要的能力。读取时挂载Skill目录和必要的工作目录，写入范围限定到明确的输出目录；网络默认关闭，确实需要联网时再按策略放行；环境变量和凭据按需注入，同时限制执行时长、CPU、内存、子进程和输出大小。脚本通过stdout、stderr、退出码以及约定的输出文件把结果交回Runtime，Runtime再把它转换成Agent可以继续处理的执行反馈。需要宿主级文件、特权命令或未授权网络访问的脚本，不应因为Skill提出了请求就自动扩大权限。

按Agent Skills规范，`SKILL.md`可以使用YAML frontmatter和Markdown正文；`name`与`description`是用于识别和发现的必需元数据。`description`应说明Skill解决什么任务、何时触发，以及它和相近任务的边界。正文只保留选中后真正需要读取的步骤和约束，详细资料放在references中，不要全部塞进正文。

```markdown
---
name: code-review
description: Review code changes against repository behavior, tests, and security boundaries. Use when the task asks for evidence-based code review.
---

# Code review
1. Identify the change boundary.
2. Read the affected implementation and tests.
3. Report only findings supported by evidence.
4. Run deterministic checks when they can validate a finding.
```

宿主需要规定目录名、Skill稳定标识和`name`之间的一致关系，并在导入时校验。不要等到模型调用时才发现两个Skill无法区分。兼容性字段、关键词或标签可以作为扩展元数据，但不能替代`description`表达任务语义。

## 5.4 本地skills目录与catalog.json

`catalog.json`是宿主维护的管理文件。它记录本地副本是否可用，也保存启动、发现和缓存所需的派生信息。它不描述外部来源的生命周期，运行时也不需要回连原始URL。名称和描述仍以`SKILL.md`为准；如果catalog为了检索而缓存这些字段，就要用内容摘要校验，并允许重新生成。

下面是一个足够小的catalog示例：

```json
{
  "schema_version": 1,
  "skills": {
    "code-review": {
      "path": "code-review",
      "status": "enabled",
      "content_hash": "sha256:...",
      "name": "code-review",
      "description": "Review code changes against repository behavior and tests.",
      "installed_at": "2026-08-31T10:00:00Z",
      "updated_at": "2026-08-31T10:00:00Z"
    }
  }
}
```

`path`必须是skills目录内的相对路径；`status`至少支持`enabled`和`disabled`。`content_hash`用于发现目录变更和让缓存失效。导入时间、格式和审计信息都可以扩展，但catalog不应变成来源管理模型。

导入、更新和禁用都要让catalog与目录保持一致。导入时可按这个顺序处理：写入临时下载文件，解包到临时目录，定位并校验根目录，计算内容摘要，原子发布Skill目录，最后用临时文件原子替换catalog。任何一步失败，正式目录里都不能出现半成品，catalog也不能指向不存在的目录。更新时先保留旧副本，等新目录和catalog都成功后再清理；禁用只修改catalog状态，并把Skill移出发现索引。

## 5.5 Skill模块的运行时对象

运行时不用把“来源”做成核心对象。四类对象足够：静态元数据、catalog状态、检索摘要和本轮加载结果。

```python
from dataclasses import dataclass
from pathlib import Path
from typing import Literal

@dataclass(frozen=True)
class SkillManifest:
    skill_id: str
    name: str
    description: str
    root: Path

@dataclass(frozen=True)
class SkillRecord:
    skill_id: str
    relative_path: str
    status: Literal["enabled", "disabled"]
    content_hash: str

@dataclass(frozen=True)
class SkillBrief:
    skill_id: str
    name: str
    description: str
    score: float

@dataclass(frozen=True)
class LoadedSkill:
    manifest: SkillManifest
    record: SkillRecord
    instructions: str
```

`SkillManifest`从本地副本的`SKILL.md`解析，`SkillRecord`来自catalog，`SkillBrief`表示搜索结果，`LoadedSkill`表示本轮已经把正文加入Context的结果。四者分开后，catalog只管理本地状态，搜索不必读取完整正文，加载也不必重新解释导入流程。

## 5.6 发现策略：少量Skill与多量Skill

Skill发现可以有两种模式，取决于Skill数量和Context预算。Skill较少时，Agent启动或实例化时把启用Skill的`skill_id`、`name`和`description`放进system prompt，让模型直接在候选集合中判断是否使用。这里的“少量”由宿主根据模型Context预算和描述长度设定，不是规范中的固定数字。

```plain text
# Available skills
When a task matches one of the following skills, use the skill tools to read its instructions and resources.
- code-review: Review code changes against repository behavior and tests.
- data-analysis: Analyze tabular data with reproducible calculations.
```

Skill较多时，不要把所有描述放进system prompt。system prompt只需给出一条规则，例如“当任务需要专业方法时，先调用`search_skills`查找相关Skill；不要猜测未加载的Skill内容”。`search_skills`读取本地catalog和轻量索引，返回Top-K的`SkillBrief`，模型再选择一个Skill，或者明确不使用。

```python
def search_skills(query: str, limit: int = 5) -> list[SkillBrief]:
    candidates = catalog.enabled_records()
    hits = index.search(
        query=query,
        skill_ids=[item.skill_id for item in candidates],
        limit=limit,
    )
    return [
        SkillBrief(
            skill_id=hit.skill_id,
            name=hit.name,
            description=hit.description,
            score=hit.score,
        )
        for hit in hits
    ]
```

检索可以使用name、description和关键词做精确匹配或BM25，不需要引入向量数据库。先过滤`disabled`和不适用环境的记录，再排序并限制结果数量。搜索结果不包含完整`SKILL.md`；否则多量模式只是把大量Context换了个入口。

两种模式可以同时存在。宿主根据当前Agent实例的Skill数量、描述总长度和Context预算选择模式。显式指定Skill时可以跳过搜索，但仍要检查enabled状态并加载正文。没有命中就返回空结果，让Agent继续使用普通Prompt和Tools；不要为了使用Skill强行选择相近项。

## 5.7 给Skill配套运行时Tools

Skill不会自动带来一组有权限的函数。宿主仍应提供稳定的运行时Tools，让模型发现、读取和使用包内内容。最小集合如下：

| Tool | 作用 | 关键约束 |
| --- | --- | --- |
| `search_skills` | 根据任务描述检索本地catalog中的候选 | 只返回Top-K摘要，不读取完整正文 |
| `read_skill_md` | 读取选中Skill的完整方法说明 | 只允许enabled Skill；结果带skill_id和content_hash |
| `read_skill_resource` | 按相对路径读取references或assets中的资源 | 路径必须保持在Skill根目录内 |
| `invoke_skill_script` | 执行Skill包中已声明的脚本 | 使用宿主执行器、参数数组、超时和输出上限 |

工具接口可以抽象成：

```python
class SkillTools:
    def search_skills(self, query: str, limit: int = 5) -> list[SkillBrief]: ...
    def read_skill_md(self, skill_id: str) -> LoadedSkill: ...
    def read_skill_resource(self, skill_id: str, relative_path: str) -> bytes: ...
    def invoke_skill_script(
        self,
        skill_id: str,
        script: str,
        argv: list[str],
        timeout_seconds: int = 30,
    ) -> "ScriptResult": ...
```

典型调用链如下：

```mermaid
sequenceDiagram
    participant A as Agent
    participant S as SkillTools
    participant C as Catalog/Index
    participant X as Host Executor
    A->>S: search_skills(task)
    S->>C: query enabled briefs
    C-->>S: Top-K SkillBrief
    S-->>A: candidates
    A->>S: read_skill_md(skill_id)
    S-->>A: SKILL.md正文
    A->>S: read_skill_resource或invoke_skill_script
    S->>X: 读取资源或执行脚本
    X-->>A: 受控结果
```

这三个工具分别回答三个问题：`read_skill_md`让模型知道Skill的完整方法，`read_skill_resource`让正文引用的资料按需进入Context，`invoke_skill_script`让确定性或复杂步骤能够复用包内程序。它们仍是既有Agent执行权限的受控入口；Skill携带脚本不能绕过权限、审批或沙箱。

资源路径只能是相对路径。解析后还要确认它位于Skill根目录内，并拒绝绝对路径、`..`越界、符号链接逃逸和超过大小限制的文件。脚本调用接受脚本名和argv数组，不能把模型生成的整段命令直接交给shell；宿主执行器负责规定可用运行时、工作目录、环境变量、超时、stdout/stderr上限和退出码。

## 5.8 验收标准

验收至少要看四类结果。导入方面，无效frontmatter不能进入catalog，压缩包根目录不规范时能够定位或拒绝，下载、解包或catalog写入中断时不能留下半成品。发现与加载方面，disabled Skill不出现在搜索结果，少量模式只注入name和description，多量模式只通过`search_skills`返回Top-K，选中前不读取完整正文。执行方面，资源路径不能越界，脚本不能绕过宿主执行器。更新方面，content_hash、索引和缓存保持一致。

无论输入来自网络还是本地，都应记录可回溯的`skill_id`、`content_hash`、catalog版本和调用轨迹，但不必把外部来源做成运行时依赖。评测时区分四个结果：Skill是否进入Top-K，模型是否选对，加载后任务质量是否改善，资源和脚本调用是否遵守宿主限制。没有合适Skill时，保持空选择也应算正确结果。
