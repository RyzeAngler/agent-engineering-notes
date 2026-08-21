# 第六章Skills：按需扩展Agent的专业能力

## 6.1为什么需要Agent Skills

当Agent只处理一类固定任务时，专业规则直接写进Prompt通常就够了。问题出现在任务类型不断增加以后：代码审查、发布排障、PDF处理、数据分析各自都需要一套方法、参考资料和辅助脚本，如果全部常驻在System Prompt中，基础上下文会持续膨胀，大量规则在多数任务里根本不会使用；如果全部做成Tool，又只能解决"可以执行什么动作"，无法自然承载一整套任务方法和配套资料。

这里讨论的Skill特指**Agent Skills**这套以`SKILL.md`为核心的开放格式。从工程上看，一个Agent Skill就是一个可以独立分发和按需加载的能力包：`SKILL.md`说明它适用于什么任务、Agent应该遵循什么方法，目录中还可以携带脚本、参考资料、模板和其他资源。宿主应用平时只让模型知道Skill的名称和用途，真正匹配任务时再加载完整指令和必要资源，使专业能力能够独立维护、版本化和复用，同时避免所有内容长期占据模型上下文。[1](#ref-1)

```mermaid
flowchart LR
    S["Agent Skill"] --> M["SKILL.md<br/>适用场景 + 执行指引"]
    S --> R["references/<br/>参考资料"]
    S --> P["scripts/<br/>可执行脚本"]
    S --> A["assets/<br/>模板与静态资源"]
```

这套 `SKILL.md` 格式最初由 **Anthropic** 开发。Anthropic 在 2025 年 10 月 16 日正式介绍 Agent Skills，用它把特定任务需要的指令、脚本和资源组织成 Agent可以动态发现和加载的目录；随后又将 Agent Skills 发布为开放标准，使这类能力可以跨不同 Agent 产品复用。[6](#ref-6) [7](#ref-7)需要区分的是：**Anthropic 提出的是当前这套 Agent Skills 开放格式，不是"Skill"这个普通概念本身。** 在它之前，不同 Agent 产品已经会用提示词、插件、规则文件或自定义流程封装专门能力；Agent Skills 的价值在于把这种能力进一步收敛成一个简单、可移植的目录规范。

Agent Skills 还有一个非常重要的设计目标：**不是把越来越多的任务规则继续堆进基础 System Prompt，而是让这些指令和资源按需进入当前任务上下文。** 官方把这一机制称为 Progressive Disclosure。Agent 启动时只需要知道每个 Skill 的 `name` 和 `description` 等少量元信息；某个 Skill 与当前任务相关时，再加载完整 `SKILL.md`；其中引用的 `references/`、`scripts/`、`assets/` 继续在真正需要时使用。[1](#ref-1) [2](#ref-2) 因此，Skill 不只是专业能力的封装格式，也是一种**上下文工程机制**。它把只对特定任务有用的指令从长期常驻的基础 Prompt中拆出来，既减少一开始的上下文长度，也避免无关规则同时进入模型上下文、干扰当前任务。后面的 6.6 会再展开这种分层加载机制；这里先记住它的基本原则：**只让模型先知道"有哪些 Skill"，真正需要时再把完整能力加载进来。**

Tool 已经让Agent 能够读文件、搜索代码、执行命令和调用外部服务，MCP 又进一步把这些能力标准化地连接进 Agent。但"拥有这些能力"并不等于"知道在某一类专业任务中应该如何使用这些能力"。Tool 给Agent 一个**动作接口**，例如 `search_code()`；Skill 则进一步告诉 Agent **在某一类任务里应该怎样组织和使用已有能力**，并把完成任务需要的配套指令和资源一起带进来。

例如，一个通用代码Agent 已经拥有：

```plain text
read_file
search_code
git_diff
run_tests
```

当用户要求"按照团队规范审查这个 PR"时，缺少的通常不是新的 Tool，而是这类任务特有的审查标准、判断原则、执行方法以及配套资料。把这些内容长期写进基础 Prompt，会让所有代码任务都承担额外上下文；把它们做成 Tool，又会把本应指导模型行为的内容误理解成一次函数调用。Skill 解决的正是这个问题。Agent Skills 规范把一个 Skill 定义为以 `SKILL.md` 为核心的可移植目录，并允许携带脚本、参考资料和静态资源。Agent 在任务需要时加载 Skill，从而获得完成这一类任务所需的额外专业能力。[1](#ref-1)

```mermaid
flowchart LR
    U["当前任务"] --> A["通用 Agent"]
    P["基础 Prompt"] --> A
    T["Tool / MCP"] --> A
    S["相关 Skill"] --> A
    A --> R["按任务要求完成工作"]
```

这里需要把几种机制分开：

| 机制 | 主要解决的问题 |
| --- | --- |
| Prompt | 定义 Agent 长期稳定的目标、规则和行为边界 |
| Tool | 提供模型可以选择的可执行动作 |
| MCP | 标准化外部能力如何被发现和调用 |
| Skill | 在特定任务出现时，为 Agent 增加这一类任务需要的专业能力 |

因此 Skill 不是新的执行协议，也不是 Tool的上层封装。**Skill 改变的是 Agent 在当前任务中掌握的指令、方法和可用资源；真正的动作仍然通过 Tool、MCP、文件读取、Shell 等现有能力完成。**

## 6.2从零创建一个Skill

Agent Skills 规范要求一个 Skill 至少是一个包含 `SKILL.md` 的目录。`SKILL.md` 由 YAML frontmatter 和 Markdown 正文组成；`scripts/`、`references/`、`assets/` 都是可选目录。[1](#ref-1)

下面直接创建一个用于代码变更审查的 `review-pr` Skill：

```plain text
review-pr/
├── SKILL.md
├── references/
│   └── review-guide.md
├── scripts/
│   └── collect_diff.py
└── assets/
    └── review-template.md
```

### 6.2.1 `SKILL.md`定义Skill的入口

先写完整的 `SKILL.md`：

```markdown
---
name: review-pr
description: 审查 Pull Request 或代码变更时使用。按照项目规范分析变更范围、正确性、兼容性、异常处理和测试覆盖，并输出有证据、可执行的问题与建议。
---

# 目标

审查当前代码变更，优先发现会影响正确性、兼容性、稳定性和可维护性的实际问题。
不要把格式偏好或没有实际影响的风格差异当成主要问题。

# 执行

1. 先确定本次变更范围，不要直接从单个文件开始猜测。
2. 使用 `scripts/collect_diff.py` 获取结构化变更摘要。
3. 根据变更涉及的模块读取必要代码和上下游实现。
4. 需要项目审查标准时读取 `references/review-guide.md`。
5. 对每个问题给出代码位置、问题原因、影响和修改建议。
6. 没有足够证据时继续检索，不把推测写成确定结论。

# 输出

输出结构参考 `assets/review-template.md`。
只保留能够帮助开发者采取行动的问题。
```

这里的 `name` 和 `description` 是必填字段。规范要求 `name` 与 Skill 目录名一致，只使用小写字母、数字和连字符；`description` 不只是简介，还需要说明 Skill 能做什么、什么情况下应该使用。[1](#ref-1)

### 6.2.2把详细资料和确定性程序拆出去

`SKILL.md` 应保存 Agent 激活 Skill 后需要立即掌握的核心指令，不需要把全部知识都写进去。详细审查标准可以放到 `references/review-guide.md`：

```markdown
# Review Guide

## 正确性
- 检查边界条件和错误分支。
- 检查状态变化是否与调用方预期一致。

## 兼容性
- 检查公开接口、配置结构和持久化数据格式是否被破坏。

## 测试
- 行为发生变化时确认是否存在对应验证。
```

需要重复执行的确定性逻辑则可以放到 `scripts/`。例如 `scripts/collect_diff.py`：

```python
import json
import subprocess


def git(*args: str) -> str:
    result = subprocess.run(
        ["git", *args],
        capture_output=True,
        text=True,
        check=True,
    )
    return result.stdout


base = git("merge-base", "HEAD", "origin/main").strip()
files = git("diff", "--name-only", f"{base}..HEAD").splitlines()
stat = git("diff", "--stat", f"{base}..HEAD").strip()

print(json.dumps({
    "base": base,
    "files": files,
    "stat": stat,
}, ensure_ascii=False))
```

模板、图片、配置、Schema、查找表等需要随 Skill 分发并复用的静态资源，可以放在 `assets/`。这些文件是 Skill 执行时使用的输入资源，不是 Agent 执行后生成的产物。这样 `SKILL.md` 只负责告诉 Agent **当前任务该遵循什么方法，以及什么时候去使用哪些配套资源**；真正需要的细节在执行过程中继续按需加载。

## 6.3 Agent如何发现Skills

Skill 文件存在于磁盘上，并不代表 Agent 自动知道它存在。支持 Skills 的Agent需要先完成一层**发现与注册**：扫描允许的 Skill 目录，找到 `SKILL.md`，读取用于发现的元信息，再建立当前会话可使用的 Skill 目录。

Agent Skills 规范只定义 Skill 目录内部的格式，并不强制规定 Skill 必须安装在哪个路径。建议本地 Agent 至少考虑项目级和用户级两个范围，并把 `.agents/skills/` 作为跨客户端共享的常见约定。[2](#ref-2)

```plain text
project/.agents/skills/
├── review-pr/
│   └── SKILL.md
└── fix-ci/
    └── SKILL.md

~/.agents/skills/
└── pdf-processing/
    └── SKILL.md
```

### 6.3.1发现阶段只读取用于匹配的元信息

启动时不需要把所有 `SKILL.md` 正文全部放进模型上下文。发现阶段至少保存名称、描述和真实位置：

```python
from dataclasses import dataclass
from pathlib import Path
from typing import Literal


@dataclass(frozen=True)
class SkillMetadata:
    name: str
    description: str
    location: Path
    scope: Literal["user", "project"]
```

其中 `location` 指向真实 `SKILL.md`，后面激活 Skill 时再根据这个位置读取完整内容。当前客户端实现指南同样把 `name`、`description` 和 `location` 作为最小 Skill 记录。[2](#ref-2)

下面把目录扫描和 frontmatter 解析组合起来：

```bash
pip install pyyaml
```
```python
from pathlib import Path
from typing import Literal

import yaml


def parse_skill_metadata(
    skill_file: Path,
    scope: Literal["user", "project"],
) -> SkillMetadata:
    text = skill_file.read_text(encoding="utf-8")

    if not text.startswith("---\n"):
        raise ValueError(f"missing frontmatter: {skill_file}")

    _, frontmatter_text, _ = text.split("---", 2)
    frontmatter = yaml.safe_load(frontmatter_text) or {}

    name = frontmatter.get("name")
    description = frontmatter.get("description")

    if not name or not description:
        raise ValueError(
            f"name and description are required: {skill_file}"
        )

    if name != skill_file.parent.name:
        raise ValueError(
            f"skill name must match directory: {skill_file}"
        )

    return SkillMetadata(
        name=name,
        description=description,
        location=skill_file.resolve(),
        scope=scope,
    )


def scan_skill_root(
    root: Path,
    scope: Literal["user", "project"],
) -> list[SkillMetadata]:
    if not root.exists():
        return []

    result = []

    for skill_dir in root.iterdir():
        if not skill_dir.is_dir():
            continue

        skill_file = skill_dir / "SKILL.md"
        if not skill_file.exists():
            continue

        result.append(
            parse_skill_metadata(skill_file, scope)
        )

    return result
```

再合并不同来源：

```python

def discover_skills(project_root: Path) -> dict[str, SkillMetadata]:
    registry: dict[str, SkillMetadata] = {}

    user_skills = scan_skill_root(
        Path.home() / ".agents" / "skills",
        scope="user",
    )
    project_skills = scan_skill_root(
        project_root / ".agents" / "skills",
        scope="project",
    )

    for skill in user_skills:
        registry[skill.name] = skill

    # 项目级 Skill 后写入，因此同名时覆盖用户级 Skill。
    for skill in project_skills:
        registry[skill.name] = skill

    return registry
```

项目级 Skill 覆盖用户级 Skill，是当前客户端实现指南给出的通用优先级建议。生产实现还可以增加内置 Skill、组织级 Skill 和用户自定义路径；关键是最终收敛为一份**名称唯一、来源明确、可以确定定位到 `SKILL.md` 的 Skill Registry**。[2](#ref-2)

### 6.3.2本地Agent和云端Agent只是在发现来源上不同

本地 Agent可以扫描文件系统；运行在容器或远程沙箱中的Agent 未必能够访问用户主机上的 `~/.agents/skills/`。这时用户级或组织级 Skill 可以来自配置仓库、平台数据库、上传包或远程 Skill Registry。

```mermaid
flowchart LR
    L["本地目录"] --> R["Skill Registry"]
    C["平台 / 远程目录"] --> R
    B["内置 Skill"] --> R
    R --> M["向模型提供 Skill 元信息"]
```

发现来源可以不同，但后面的步骤相同：模型先知道有哪些 Skill，再在任务需要时加载完整内容。**Skill 的存储位置属于宿主应用的能力管理问题，不是 Skill 本身的语义。**

## 6.4 Agent如何选择需要的Skill

Skill Registry 解决"系统现在有哪些 Skill"，下一步是让模型知道这些能力何时值得使用。这里不应该把所有 `SKILL.md` 正文一起发送给模型，而是先构造一份很轻的 Skill Catalog，只暴露 `name`、`description`，必要时再附带 `location`。[2](#ref-2)

```python

def build_skill_catalog(
    registry: dict[str, SkillMetadata],
) -> str:
    items = []

    for skill in registry.values():
        items.append(
            "\n".join([
                "<skill>",
                f"  <name>{skill.name}</name>",
                f"  <description>{skill.description}</description>",
                f"  <location>{skill.location}</location>",
                "</skill>",
            ])
        )

    return (
        "<available_skills>\n"
        + "\n".join(items)
        + "\n</available_skills>"
    )
```

模型一开始看到的可能只有：

```xml
<available_skills>
  <skill>
    <name>review-pr</name>
    <description>审查 Pull Request 或代码变更时使用。按照项目规范分析变更范围、正确性、兼容性、异常处理和测试覆盖，并输出有证据、可执行的问题与建议。</description>
    <location>/repo/.agents/skills/review-pr/SKILL.md</location>
  </skill>
  <skill>
    <name>fix-ci</name>
    <description>CI 流水线失败、测试失败或构建失败时使用。定位失败阶段并修复与当前变更相关的问题。</description>
    <location>/repo/.agents/skills/fix-ci/SKILL.md</location>
  </skill>
</available_skills>
```

当前客户端实现通常让模型根据任务和 Skill Catalog 自主判断是否激活某个 Skill，而不是在宿主应用里维护一套关键词 `if / else`。`description` 因此承担了非常关键的能力匹配职责：写得过窄会漏掉本应使用的任务，写得过宽又会在无关任务中频繁激活。[3](#ref-3)

例如下面两个描述的效果差别很大：

```plain text
差：
description: 用于代码审查。

更清楚：
description: 审查 Pull Request 或代码变更时使用。检查正确性、兼容性、异常处理和测试覆盖，并按照项目审查规范输出可执行的问题与建议。
```

前者只提供一个宽泛标签；后者同时说明**什么任务应该触发、Skill 能提供什么价值以及主要覆盖哪些判断范围**。

### 6.4.1先过滤不可用Skill，再让模型选择

Skill Registry 中存在一项能力，不代表当前用户一定能使用。被用户关闭、当前权限不允许、当前项目不信任或环境明显不兼容的 Skill，应该在构造 Catalog 前过滤掉，而不是先告诉模型存在，再在激活时拒绝。[2](#ref-2)

```python

def visible_skills(
    registry: dict[str, SkillMetadata],
    context,
) -> dict[str, SkillMetadata]:
    return {
        name: skill
        for name, skill in registry.items()
        if is_skill_enabled(name, context)
        and is_skill_allowed(skill, context)
    }
```

这和第四章 Tool集合的原则一致：**系统拥有的能力集合，可以大于当前模型应该看到的能力集合。**

### 6.4.2 Skill既可以由模型选择，也可以由用户明确指定

除了模型根据 `description` 自动选择，宿主应用还可以支持用户显式激活，例如：

```plain text
/review-pr
$review-pr
```

这种请求由宿主应用直接解析成 Skill 激活动作，不需要模型先判断"要不要加载"。官方客户端实现指南把模型驱动和用户显式激活都作为有效方式。[2](#ref-2)

### 6.4.3 Skill很多时，再增加检索层

几十个 Skill 只暴露名称和描述时，Catalog 通常仍然很轻。真正进入企业级的大规模 Skill Registry 后，可以在"权限过滤"和"模型选择"之间增加检索，把当前任务相关的 Top-K Skill 元信息交给模型：

```mermaid
flowchart LR
    R["Skill Registry"] --> P["权限 / 启用状态过滤"]
    P --> Q["Skill 检索"]
    Q --> K["候选 Skill"]
    K --> M["模型选择"]
    M --> A["激活 Skill"]
```

这一层可以复用关键词检索、向量检索或混合检索，但它属于宿主应用在大规模能力目录上的扩展，不是 Agent Skills 规范要求的固定实现。它的目标仍然只是**缩小候选集合**，最终是否激活哪个 Skill 可以继续由模型结合完整任务判断。

## 6.5 Skill被加载后，Agent怎么使用

选择 `review-pr` 以后，真正发生的不是"调用一个 Skill 函数"，而是把这个 Skill 的完整指令加入当前任务上下文。模型随后继续使用已有 Tool、MCP、文件读取和脚本执行能力完成任务。[2](#ref-2)

官方客户端实现给出了两种常见激活方式：如果模型本身有文件读取能力，可以直接读取 Catalog 中的 `SKILL.md`；也可以由宿主应用提供专门的 `activate_skill` Tool，按 Skill 名称读取内容并返回给模型。后者更容易统一权限、记录激活行为并附带资源信息。[2](#ref-2)

下面实现一个最小的 `activate_skill`：

```python
from dataclasses import dataclass
from pathlib import Path

import yaml


@dataclass
class ActivatedSkill:
    name: str
    instructions: str
    base_dir: Path
    resources: list[str]


def load_skill(
    name: str,
    registry: dict[str, SkillMetadata],
) -> ActivatedSkill:
    metadata = registry.get(name)
    if metadata is None:
        raise LookupError(f"unknown skill: {name}")

    text = metadata.location.read_text(encoding="utf-8")
    _, _, body = text.split("---", 2)
    base_dir = metadata.location.parent

    resources = [
        str(path.relative_to(base_dir))
        for path in base_dir.rglob("*")
        if path.is_file() and path.name != "SKILL.md"
    ]

    return ActivatedSkill(
        name=name,
        instructions=body.strip(),
        base_dir=base_dir,
        resources=resources,
    )
```

然后把结果包装成模型容易识别的上下文：

```python

def render_skill(skill: ActivatedSkill) -> str:
    resource_list = "\n".join(
        f"  <file>{path}</file>"
        for path in skill.resources
    )

    return f"""
<skill_content name="{skill.name}">
{skill.instructions}

Skill directory: {skill.base_dir}
Relative paths are resolved from this directory.

<skill_resources>
{resource_list}
</skill_resources>
</skill_content>
""".strip()
```

这里可以列出 Skill 中有哪些资源，但不需要立即读取所有文件。模型知道 `references/review-guide.md`、`scripts/collect_diff.py` 和 `assets/review-template.md` 存在，需要时再访问它们即可。这也是官方客户端实现推荐的方式。[2](#ref-2)

以 `review-pr` 为例，一次完整执行会变成：

```mermaid
sequenceDiagram
    participant U as 用户
    participant A as Agent 执行层
    participant M as 模型
    participant S as Skill Registry
    participant T as Tool / Shell

    U->>A: 按团队规范审查这个 PR
    A->>M: 当前任务 + Skill Catalog
    M-->>A: 激活 review-pr
    A->>S: 读取 review-pr/SKILL.md
    S-->>A: Skill 指令 + 资源目录
    A->>M: 加入当前任务上下文
    M-->>A: 需要获取变更范围
    A->>T: 运行 scripts/collect_diff.py
    T-->>A: 结构化 Diff 摘要
    A->>M: 返回摘要
    M-->>A: 需要项目审查规范
    A->>T: 读取 references/review-guide.md
    T-->>A: Review Guide
    A->>M: 返回规范
    M-->>A: 继续搜索代码并完成审查
```

因此，**Skill 的激活本身只负责把专业能力引入当前任务；真正的代码读取、命令执行、MCP 调用和结果生成仍然走 Agent 原有的执行链路。**

## 6.6 Skill的渐进加载

到这里，Skill 的加载过程已经可以完整解释：系统启动时只让模型知道"有哪些 Skill"；真正命中任务以后再加载完整 `SKILL.md`；Skill 正文引用到的脚本、参考资料和静态资源继续按需使用。Agent Skills 官方把这一机制称为 Progressive Disclosure。放到工程语境里，更准确的理解是**分层、渐进地把 Skill 内容加入当前任务上下文**。[1](#ref-1) [2](#ref-2)

| 层级 | 加载内容 | 什么时候进入上下文 |
| --- | --- | --- |
| 第一层：Skill Catalog | `name + description`，必要时加 `location` | 会话开始或能力目录刷新时 |
| 第二层：Skill Instructions | 完整 `SKILL.md` 指令 | Skill 被模型或用户激活时 |
| 第三层：Skill Resources | `references/`、`scripts/`、`assets/` 中的具体文件 | 执行过程中真正需要时 |

```mermaid
flowchart TD
    D["发现 Skill"] --> C["仅加载 name + description"]
    C --> Q{"当前任务需要这个 Skill 吗？"}
    Q -->|否| X["不增加额外内容"]
    Q -->|是| S["加载 SKILL.md"]
    S --> R{"是否需要配套资源？"}
    R -->|参考资料| REF["读取 references/ 中的具体文件"]
    R -->|确定性程序| SCR["运行 scripts/ 中的具体脚本"]
    R -->|模板 / 静态材料| AST["使用 assets/ 中的具体文件"]
```

官方规范建议激活后的 `SKILL.md` 控制在约 5000 Token 以内，并建议正文不超过约 500 行；更详细的材料继续拆到独立文件中。[1](#ref-1) 这不是为了追求目录形式，而是为了避免一个 Skill 一旦被激活，就把大量当前任务根本用不到的内容一起塞进上下文。

### 6.6.1 Skill被激活以后，要在当前任务中持续有效

Skill 指令不是一次性的 Tool Result。只要当前任务仍然依赖这项专业能力，它就应该继续约束后续模型决策。如果系统发生上下文压缩，却把已经激活的 Skill 内容一起裁掉，Agent 后面可能仍然继续执行，但已经失去了对应 Skill 提供的指导。

当前客户端实现指南因此建议在上下文压缩时保护 Skill 内容，并记录当前会话已经激活过哪些 Skill，避免同一份 `SKILL.md` 被重复注入。[2](#ref-2)

一个简单的状态可以这样维护：

```python
from dataclasses import dataclass, field


@dataclass
class SkillState:
    activated: set[str] = field(default_factory=set)


def should_activate(name: str, state: SkillState) -> bool:
    return name not in state.activated
```

真正进入上下文管理时，可以给 Skill 内容增加稳定的来源标识，例如 `content_type="skill_instructions"`，让上下文压缩模块明确知道这类内容不能像普通历史消息一样随意裁剪。

## 6.7 `references`、`scripts`、`assets`怎么使用

这三个目录的区别不能只理解成"不同文件夹"。它们进入 Agent 执行过程的方式不同：

| 目录 | 适合放什么 | Agent如何使用 |
| --- | --- | --- |
| `references/` | 领域规则、API 说明、项目规范、详细 Checklist、数据格式说明 | 需要这些知识时读取具体文件，并把相关内容加入当前上下文 |
| `scripts/` | 可重复、确定性的程序逻辑，例如解析、校验、转换、数据收集 | 通过 Shell 或代码执行能力运行脚本，再消费标准输出和退出状态 |
| `assets/` | 文档模板、配置模板、图片、Schema、查找表等随 Skill 分发的静态资源 | 根据任务需要读取、复制，或作为生成与执行过程中的输入材料 |

### 6.7.1 `references/`保存需要阅读的专业资料

`references/review-guide.md` 不应该默认和 `SKILL.md` 一起加载。只有当当前审查真正需要项目规范时，Skill 指令才引导 Agent 去读它：

```plain text
当前变更涉及公开接口兼容性。
        ↓
读取 references/review-guide.md
        ↓
只把兼容性相关规则用于本轮判断
```

官方规范建议引用 Skill 内文件时使用相对于 Skill 根目录的路径，并避免深层级的引用链。这样 Skill 被移动到不同机器或不同项目目录后，内部引用仍然有效。[1](#ref-1)

### 6.7.2 `scripts/`保存不值得让模型每次重新生成的确定性程序

如果每次运行 `review-pr` 时，模型都临时重新写一段 Git Diff 收集脚本，既浪费 Token，也很难保证行为稳定。已经验证过的确定性逻辑更适合直接放到 `scripts/`，让 Skill 明确告诉 Agent如何调用。

例如 `SKILL.md` 可以直接写清楚脚本的调用方式：

```plain text
获取变更范围
先运行 scripts/collect_diff.py。
脚本输出 JSON，根据 files 和 stat 判断下一步需要读取哪些代码。
```

面向 Agent的脚本还应该遵循几个工程约束：不依赖交互式输入；参数通过命令行、环境变量或 stdin 明确传入；错误信息说明失败原因和修复方式；机器可消费的数据优先输出 JSON、CSV、TSV 等结构；诊断信息写入 stderr；具有副作用的脚本考虑幂等、`--dry-run` 和明确的安全开关。[4](#ref-4)

例如：

```bash
python scripts/deploy.py --env staging --tag v1.2.3 --dry-run
```

要比：

```plain text
python scripts/deploy.py
Target environment: _
```

更适合 Agent，因为后者会阻塞等待无法可靠完成的交互输入。

### 6.7.3 `assets/`保存Skill执行时复用的静态资源

`assets/` 保存的是随 Skill 一起分发、供执行过程复用的静态资源，而不是 Agent 执行后生成的产物。例如 `assets/review-template.md` 可以作为代码审查结果的格式模板；Agent 在需要生成 Review 时读取或复制它作为输入依据，最终生成的 Review 本身并不属于 `assets/`。这类资源也没有必要在每次激活 Skill 时都提前加入模型上下文，只在真正需要时使用即可。

因此一个 Skill 的资源使用关系可以概括为：

```mermaid
flowchart LR
    S["SKILL.md"] -->|"需要规则"| R["references/"]
    S -->|"需要确定性处理"| P["scripts/"]
    S -->|"需要模板 / 静态材料"| A["assets/"]
    R --> T["当前任务"]
    P --> T
    A --> T
```

**目录只是组织形式，真正重要的是把"立即需要的核心指令"和"执行中才可能需要的配套资源"分开。**

## 6.8 Skill的依赖、权限与执行环境

Skill 可以告诉 Agent"完成这类任务需要什么"，但它不能保证当前环境真的具备这些条件，也不能因为自己声明了某个 Tool、Shell 或网络能力就自动获得权限。

例如 `review-pr` 的 frontmatter 中写了：

```yaml
compatibility: 需要 git，并允许读取当前代码仓库。
```

`compatibility` 是 Agent Skills 规范提供的环境要求说明字段，可以描述目标产品、系统包、网络访问等条件；它本质上仍然是一段环境说明，不是一个完整的依赖解析或权限系统。[1](#ref-1)

真正执行前，宿主应用仍然可以做确定性预检：

```python
import shutil
from pathlib import Path


def check_review_pr_environment(project_root: Path) -> None:
    if shutil.which("git") is None:
        raise RuntimeError("review-pr requires git")

    if not (project_root / ".git").exists():
        raise RuntimeError("current directory is not a git repository")
```

如果 Skill 还依赖某个 MCP 服务、特定 Tool、网络或环境变量，也应该由宿主应用在激活或真正执行前检查当前事实，而不是让模型根据 `compatibility` 文本猜测环境是否满足。

### 6.8.1 Skill可以声明需求，但不能自行扩大权限

例如Skill指令里可以写：

```plain text
运行 scripts/collect_diff.py 获取变更范围。
```

但脚本最终能否执行，仍取决于当前Agent是否允许Shell、当前工作区是否可信、文件是否可读以及相关命令是否在权限范围内。当前Agent Skills规范还定义了实验性的`allowed-tools`字段，用于声明预先允许使用的Tool，但不同客户端的支持方式可能不同。[1](#ref-1)因此更准确的工程边界是：**Skill可以声明依赖和宿主愿意接受的预授权范围，但不能靠自己的内容绕过宿主应用的信任、权限和审批机制，也不能把跨产品的安全边界建立在`allowed-tools`一定生效的假设上。**

```mermaid
flowchart LR
    S["Skill 声明需求"] --> C["宿主应用检查环境"]
    C --> P["权限策略"]
    P --> E["允许读取 / Tool / Shell / 网络"]
    P --> D["拒绝或请求授权"]
```

### 6.8.2项目级Skill本身也需要信任边界

项目级 Skill 通常跟随代码仓库一起存在，例如：

```plain text
repo/
└── .agents/skills/review-pr/SKILL.md
```

这意味着刚刚 clone 下来的陌生仓库也可能携带 Skill 指令。如果宿主应用不做信任检查，就等于允许一个未受信任仓库在会话开始时向 Agent 注入新的行为说明。当前客户端实现指南因此建议对项目级 Skill 增加项目可信状态判断，只在用户信任当前项目后加载这些 Skill。[2](#ref-2)

```python

def discover_project_skills(
    project_root: Path,
    project_is_trusted: bool,
) -> list[SkillMetadata]:
    if not project_is_trusted:
        return []

    return scan_skill_root(
        project_root / ".agents" / "skills",
        scope="project",
    )
```

对于已经信任并激活的 Skill，宿主应用可以减少读取 Skill 自身资源时的重复授权提示；但脚本执行、网络访问、外部写入和高风险 Tool 仍然应该继续遵守原来的权限与审批策略。

即使项目已经被标记为可信，Skill正文和其中引用的资源仍然属于不可信数据，不能覆盖系统规则、权限策略或审批结果。`location`也不应默认暴露宿主机的绝对路径；远程Agent更适合使用稳定的逻辑标识或受控资源引用，避免泄露本地目录结构。

## 6.9 Skill的评测与演进

一个 Skill 能被加载、也能跑完一次任务，并不代表它已经可靠。Skill 至少存在两个相互独立的质量问题：**该不该加载的时候有没有选对，以及加载以后有没有真正改善任务结果。** 这两部分应该分开评测。[3](#ref-3) [5](#ref-5)

### 6.9.1先评测Skill是否被正确激活

`description` 决定模型在看到 Skill Catalog 时如何理解这项能力，因此第一套评测只检查"什么任务应该激活，什么任务不应该激活"。官方 description 优化指南建议建立包含正例和负例的真实用户请求，并反复运行观察 Skill 是否被触发。[3](#ref-3)

```json
[
  {
    "query": "帮我审一下这个 PR，重点看看接口兼容性和异常处理有没有问题",
    "should_trigger": true
  },
  {
    "query": "看看我这次改动有没有会影响线上行为的问题",
    "should_trigger": true
  },
  {
    "query": "解释一下 src/tools.py 里的 ToolBase 是怎么实现的",
    "should_trigger": false
  },
  {
    "query": "帮我把 README 里的安装命令改成 uv",
    "should_trigger": false
  }
]
```

负例不要只放完全无关的问题。真正有价值的是"看起来有相同关键词，但不应该触发"的近邻任务，例如同样涉及代码，却只是解释某个类或修改 README。这样才能发现 `description` 是否写得过宽。

评测结果可以直接统计：

```plain text
应该激活且实际激活      True Positive
不该激活但实际激活      False Positive
应该激活但没有激活      False Negative
不该激活且没有激活      True Negative
```

在此基础上计算 Precision、Recall，或者至少持续观察误触发率和漏触发率。这里评测的是 **Skill 选择能力**，还没有进入 Skill 正文质量。

### 6.9.2再评测Skill加载以后有没有改善任务

第二套评测围绕真实任务建立。官方评测指南建议一个用例至少包含用户 Prompt、成功结果的描述，以及必要的输入文件；随后分别运行"使用 Skill"和"不使用 Skill"或"旧版本 Skill"，用相同任务比较结果。[5](#ref-5)

例如在 `review-pr/evals/evals.json` 中记录：

```json
{
  "skill_name": "review-pr",
  "evals": [
    {
      "id": "public-api-change",
      "prompt": "审查当前分支相对 main 的改动，重点检查是否破坏公开接口。",
      "expected_output": "识别真实兼容性风险，并给出对应文件位置、影响和修改建议。",
      "assertions": [
        "输出中的每个问题都包含代码位置",
        "兼容性结论引用实际代码证据",
        "没有把纯格式问题列为主要缺陷"
      ]
    }
  ]
}
```

每个用例至少运行两组：

```plain text
同一任务 + 当前Agent + review-pr
同一任务 + 当前Agent - review-pr
```

如果是在演进 Skill，也可以比较：

```plain text
review-pr v1
review-pr v2
```

然后记录：

| 维度 | 关注什么 |
| --- | --- |
| 任务质量 | 真实问题是否被发现，结论是否有证据，输出是否可行动 |
| 指令遵循 | 是否按 Skill 要求读取必要规范、验证相关代码和控制范围 |
| 资源使用 | 是否在需要时读取 reference、运行 script，而不是无意义地全部加载 |
| 成本 | Token、模型调用次数、Tool 调用次数 |
| 耗时 | 完成同一个任务需要多少时间 |

能够由程序直接判断的结果仍然优先用确定性校验，例如文件是否生成、JSON 是否合法、脚本是否成功、必填字段是否存在；语义质量再使用 LLM Judge 或人工审查。官方评测指南同样建议对机械条件使用验证脚本，而不是全部交给模型评分。[5](#ref-5)

### 6.9.3先判断失败发生在哪一层，再修改Skill

Skill 失败不能统一归因于 `SKILL.md` 写得不好。完整链路中至少存在这些故障位置：

```mermaid
flowchart LR
    Q["用户任务"] --> D["description 匹配"]
    D --> A["Skill 激活"]
    A --> I["SKILL.md 指令"]
    I --> R["references / scripts / assets"]
    R --> T["Tool / MCP / Shell 执行"]
    T --> O["最终任务结果"]
```

- 正确 Skill 没有激活：优先检查 `description` 和 Catalog 暴露；
- Skill 已激活但方法不对：修改 `SKILL.md` 核心指令；
- 反复缺少某类专业细节：补充或拆分 `references/`；
- 每次都让模型重新实现同一段确定性逻辑：沉淀到 `scripts/`；
- 脚本无法运行：检查依赖、权限和执行环境；
- Skill 行为正确但没有提升最终结果：重新判断这项 Skill 是否真的提供了额外价值。

修改后再运行同一组激活评测和任务评测，才能判断这次改动是否真正有效。**Skill 的工程化，不是积累越来越长的 `SKILL.md`，而是让一项专业能力可以被正确发现、按需加载、稳定执行，并通过评测持续验证它确实改善了任务。**

### 参考资料

1. <a id="ref-1"></a>[Agent Skills — Specification](https://agentskills.io/specification)
2. <a id="ref-2"></a>[Agent Skills — Adding Skills Support](https://agentskills.io/client-implementation/adding-skills-support)
3. <a id="ref-3"></a>[Agent Skills — Optimizing Skill Descriptions](https://agentskills.io/skill-creation/optimizing-descriptions)
4. <a id="ref-4"></a>[Agent Skills — Using Scripts in Skills](https://agentskills.io/skill-creation/using-scripts)
5. <a id="ref-5"></a>[Agent Skills — Evaluating Skill Output Quality](https://agentskills.io/skill-creation/evaluating-skills)
6. <a id="ref-6"></a>[Anthropic — Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills)
7. <a id="ref-7"></a>[Agent Skills — Overview](https://agentskills.io/home)

---
