# 第三章｜Agent 的执行闭环

## 3.1 六个基本对象

Agent 的核心不是某个框架，而是一个持续迭代的执行循环：

```mermaid
flowchart LR
    G["目标"] --> C["上下文"]
    C --> M["模型"]
    M --> D{"决策"}
    D -->|完成| R["最终结果"]
    D -->|行动| P["策略与校验"]
    P --> A["Tool / 外部环境"]
    A --> O["执行结果"]
    O --> S["状态更新"]
    S --> K["检查点"]
    K --> C
```

这个循环包含六个基本对象：

1. **Goal**：任务最终要达到什么结果；
2. **Context**：当前这一轮决策时模型能够看到哪些信息；
3. **Decision**：模型决定回答、调用工具、继续执行、结束任务或请求外部介入；
4. **Action**：Runtime 真正执行模型选择的动作；
5. **Observation**：Tool、环境或其他执行单元返回的信息；
6. **State Update**：把结果写回状态和事件，为下一轮决策提供依据。

Prompt、Skill、Tool、MCP、Context、Memory、RAG、Compaction 和 Runtime 等能力，本质上都在解决这个循环中的不同问题。

## 3.2 一次执行的完整过程

一次 Agent 执行通常经历以下步骤：

1. 接收用户目标并创建一次执行；
2. 读取 Agent 定义、权限和当前任务状态；
3. 根据任务状态构建本轮上下文；
4. 调用模型获得文本、结构化决策或 Tool Call；
5. 校验决策是否符合 Schema、权限、预算和当前状态；
6. 执行 Tool 或请求人工审批；
7. 保存执行结果、事件和检查点；
8. 根据新的状态重新构建上下文；
9. 继续执行，或者返回最终结果。

模型输出不应该直接跳过校验进入外部环境。至少要经过：

```plain text
模型决策 → 结构校验 → 策略校验 → 权限/审批 → Tool 执行
```

## 3.3 执行结果不是最终结果

Tool 返回的结果通常只是下一轮决策的 Observation，不等于用户最终得到的答案。

例如：

```plain text
模型：调用 search_code
Tool：返回 12 个匹配文件
模型：筛选其中 3 个文件并读取
Tool：返回文件内容
模型：提出修改方案
Runtime：执行审批和写入
模型：汇总修改结果
```

在这个过程中，Tool Result 是事实输入，模型输出是决策或解释，最终结果则是经过多轮执行后形成的交付物。三者不能混为一谈。

## 3.4 终止条件必须显式定义

Agent 不能只依靠模型自己说“完成了”。Runtime 至少需要识别以下终止状态：

| 状态 | 含义 | 是否可以继续 |
| --- | --- | --- |
| succeeded | 达到成功条件并形成结果 | 否 |
| failed | 发生不可恢复错误 | 否，等待重试或人工处理 |
| waiting_approval | 等待外部授权 | 是，等待审批结果 |
| cancelled | 用户或系统取消执行 | 否 |
| budget_exceeded | 超出步数、时间或成本预算 | 否或转人工 |
| blocked | 缺少输入、权限或外部资源 | 是，补齐条件后继续 |

上表中的状态名称属于本文的执行模型。`waiting_approval`和`blocked`表示当前不能继续，但仍保留恢复路径；`budget_exceeded`通常表示本次执行已经终止，只有在系统显式增加预算或创建新的执行版本后才可以继续。进入多智能体和应用层以后，Task、Execution和Response可以拥有不同的状态集合，不能仅凭名称假设它们语义完全相同。

成功条件、最大步数、超时时间、Token 预算和人工介入条件都应成为 Runtime 的硬约束。

## 3.5 失败、重试和审批属于执行闭环

不同失败不能使用同一种处理方式：

| 情况 | 可能处理 |
| --- | --- |
| 参数格式错误 | 修正参数或要求模型重新生成 |
| 临时网络错误 | 有上限的重试和退避 |
| Tool 业务失败 | 换策略、换 Tool 或终止 |
| 权限不足 | 请求授权或转人工 |
| 高风险操作 | 进入审批，不允许模型自行绕过 |
| 状态冲突 | 重新读取状态并重建上下文 |
| 超出预算 | 终止、降级或转人工 |

重试也必须考虑幂等性。读取操作通常可以安全重试，写入、扣款、发消息和删除操作则需要幂等键、状态检查或人工确认。

## 3.6 一个最小 Agent Loop

下面的代码不依赖任何 Agent 框架，只保留最核心的执行结构。decide() 使用确定性逻辑模拟模型决策，因此它可以直接运行；在真实系统中，这一步可以替换成支持结构化输出或 Tool Calling 的 LLM 调用。

```python
from dataclasses import dataclass
from typing import Any


@dataclass
class State:
    goal: str
    tool_result: str | None = None
    step: int = 0


def add(a: int, b: int) -> str:
    return str(a + b)


def decide(state: State) -> dict[str, Any]:
    if state.tool_result is None:
        return {
            "type": "tool",
            "name": "add",
            "arguments": {"a": 12, "b": 8},
        }

    return {
        "type": "finish",
        "content": f"目标是：{state.goal}；结果是：{state.tool_result}",
    }


def execute_tool(name: str, arguments: dict[str, Any]) -> str:
    if name == "add":
        return add(**arguments)
    raise ValueError(f"unknown tool: {name}")


def run_agent(goal: str, max_steps: int = 8) -> str:
    state = State(goal=goal)

    while state.step < max_steps:
        state.step += 1
        decision = decide(state)

        if decision["type"] == "finish":
            return decision["content"]

        if decision["type"] == "tool":
            state.tool_result = execute_tool(
                decision["name"],
                decision["arguments"],
            )
            continue

        raise RuntimeError(f"unsupported decision: {decision}")

    raise TimeoutError("agent exceeded max steps")


if __name__ == "__main__":
    print(run_agent("计算 12 + 8"))
```

这段代码仍然非常简单，但已经体现了：

```plain text
状态 → 决策 → 行动 → 执行结果 → 状态更新
```

真实 Agent 的复杂度，主要来自这个循环逐渐需要处理更多上下文、更复杂的工具、更长的任务、更严格的权限，以及失败后的恢复。
