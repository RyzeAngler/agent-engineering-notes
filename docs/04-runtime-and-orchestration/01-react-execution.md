# 第一章｜Agent Loop：单智能体的持续执行

## 1.1 ReAct：单智能体执行的基本范式

单智能体能够连续完成多步任务，核心不是一次模型调用变得更复杂，而是模型可以根据外部执行结果不断重新判断。ReAct把这个过程组织成推理、行动和环境反馈交替出现的轨迹：模型根据当前信息形成判断并采取行动，环境返回新的结果，模型再据此修正后续决策。原论文使用`Thought / Action / Observation`记录这条轨迹，其中Reasoning trace本身属于方法设计的一部分；工程实现不必照搬这种文本格式，也不需要保存或暴露完整思维链，但行动、环境反馈以及后续模型判断所需的信息必须保留下来。

```plain text
当前执行
   ↓
恢复会话历史并构造模型请求
   ↓
LLM调用
   ├── 最终回答 → 结束判断
   └── 行动请求
          ↓
       执行动作
          ↓
       记录执行结果
          ↓
       构造下一次模型请求
```

ReAct本身没有规定Function Calling机制、Agent Loop接口或Runtime数据结构。后来一些框架把“模型选择Tool、程序执行、模型读取结果后继续判断”的循环也称为ReAct或ReAct-style，这种用法比原论文更宽。框架可以借用ReAct这个名称，但ReAct描述的是推理与行动怎样利用环境反馈持续调整，Function Calling、Agent Loop和Runtime分别解决调用接口、循环推进和执行控制问题。

## 1.2 Function Calling与ReAct的关系

Function Calling让模型按照预先声明的函数Schema生成函数名和参数，由应用执行对应函数，再把结果提供给后续模型调用。在ReAct式执行中，Function Call可以承载一种Action，函数执行结果可以作为后续判断使用的Observation；Function Calling只负责把自定义函数调用结构化，并不等于ReAct。MCP Tool、模型服务托管的搜索或代码执行、Computer Use等能力还有各自的调用方式，描述这些更广义的能力时直接写“调用Tool”。

```plain text
模型调用 1
├── Model Input: User Message
├── LLM Response: Function Call A
└── Function Result A

模型调用 2
├── LLM Response: Tool Call B
└── Tool Result B

模型调用 3
└── LLM Response: Assistant Response
```

一次模型调用只发生一次LLM推理，但可以提出一个或多个函数或Tool调用。动作执行完成后，如果结果还需要模型继续判断，再发起下一次模型调用；同一个Turn里不会再次调用LLM。一个用户任务可能只需要一次模型调用，也可能在同一次执行中经历多轮“模型判断 → 动作执行 → 结果反馈”。多个调用同时出现时，执行结果必须与原调用保持准确关联，串行还是并行则取决于数据依赖、副作用和资源约束。

客户端执行的Tool和模型服务托管的Tool可以位于不同位置。前者由智能体侧完成校验和执行，后者由模型服务执行；无论能力跑在哪里，后续模型判断都需要拿到对应结果。执行位置会改变调用链和故障边界，不会改变“行动产生反馈，反馈影响后续判断”这条关系。

## 1.3 Agent Loop：连续推进模型调用与动作执行

Agent Loop只负责把一次执行继续往前推进，不重新拥有模型历史。会话保存已经发生的模型交互，上下文构建过程生成下一次模型请求，Tool层负责能力定义、参数校验和实际执行；循环本身判断下一步是继续调用模型、执行动作、暂停还是结束。不同框架的API并不相同，下面的伪代码只表示控制顺序：

```python
while task_not_finished:
    context = build_context(session, execution_state)
    response = call_model(context)
    record_model_response(response)

    if response_is_final(response):
        break

    actions = extract_actions(response)
    results = execute_actions(actions)
    record_execution_feedback(results)

    if should_pause_or_stop(execution_state):
        persist_checkpoint()
        break
```

一次`call_model()`对应一次模型调用，也就是一个Turn；如果执行结果还需要模型继续判断，循环才进入下一个Turn。会话历史和模型消息保存已经发生的模型交互，执行状态与检查点只保存继续执行或恢复所需的信息。下一次模型调用开始前，再从历史、长期记忆、知识、任务资源和执行状态中选出当前真正需要的内容组成上下文。这样模型历史只有一份，执行状态也不需要再维护一套`messages`。

模型调用和Tool执行都有自己的失败处理。限流、短暂网络抖动或服务端临时错误，可以先在模型适配层有限重试；Tool超时、依赖暂时不可用，也可以在Tool执行层按自身策略处理。参数错误、查询为空、Tool不存在或权限不足时，如果模型仍有机会改参数、换Tool或调整方案，就把失败结果作为执行反馈交给下一次模型调用。只有状态已经无法可信地继续、关键依赖无法恢复，或确定性策略要求停止时，才结束整次执行。这里不要试图设计一套覆盖所有模型和Tool的统一异常类，真正需要统一的是失败后的去向：原地重试、返回模型重新判断、暂停等待外部条件，或者结束执行。

模型响应进入循环前还要经过适配。不同模型服务对最终输出、函数调用、Tool调用、截断和错误有不同的返回格式，执行循环只需要面对归一化后的几类结果：可以结束的最终输出、需要执行的动作，或者无法继续解释的错误。一次模型响应也可能同时提出多个动作；只读且互不依赖的调用可以并行，有数据依赖或会修改同一资源的调用应按顺序执行。无论串行还是并行，执行结果都要与原调用保持准确关联。客户端Tool、MCP Tool和模型服务托管的Tool只是执行位置不同；网页、邮件、文件和第三方API返回的数据即使进入下一次上下文，也仍然保持原有的来源和信任边界。

## 1.4 Runtime：控制一次执行的边界

ReAct和Agent Loop都允许模型不断提出下一步动作，但真正的执行权仍在程序一侧。模型可以判断接下来查什么、是否继续验证、现有证据是否足够；Runtime负责权限、超时、取消、预算、人工审批、资源限制和带副作用动作的执行顺序。模型提出调用Tool，只表示它希望采取这个动作，并不意味着它已经获得访问文件、外部服务或业务资源的权限。

工程上更适合把Runtime理解为执行控制层，而不是一个固定类。它不重新定义会话、上下文、记忆或Tool，而是把这些已经存在的对象接到同一条执行链上，并负责生命周期和确定性约束。本地Tool、MCP提供的Tool、模型服务托管的能力以及通过Skill按需获得的能力可以从不同入口接入；能力发现和调用协议可以不同，但一旦进入当前执行，就必须服从同一套取消、权限、预算、审批和状态管理规则。MCP或网关可以负责能力发现、鉴权、路由和流量治理，却不应该接管Agent Loop、检查点或长任务恢复，否则执行状态会被拆散到多个层里，很难判断究竟由谁负责继续推进。

真正落到执行路径上，Runtime至少要在几个位置介入。模型调用前先检查取消状态、剩余调用次数、时间和Token预算，避免已经没有执行资格的任务继续消耗模型；模型返回动作后先把不同模型服务的调用格式归一化，再解析具体Tool和参数；Tool真正执行前检查能力当前是否可用、调用者是否有权限、参数是否满足约束、动作是否需要人工确认，以及它能否和同一轮的其他动作并行。执行结束后还要记录结果和资源消耗，再决定这些结果进入下一次模型调用、触发暂停，还是直接结束执行。也就是说，Runtime不是只包住Agent Loop最外层，而是控制模型调用与动作执行之间的每一道确定性边界。

```python
for action in normalize_actions(model_response):
    if execution_is_cancelled(execution_id):
        stop_execution()

    if not budget_allows_next_action(execution_id):
        stop_execution()

    tool = resolve_tool(action)
    if tool is None:
        record_feedback(action, "Tool不存在或当前不可用")
        continue

    if not permission_allows(tool, action):
        record_feedback(action, "当前调用者无权执行此动作")
        continue

    if requires_human_approval(tool, action):
        save_checkpoint(execution_id, pending_action=action)
        pause_execution()
        return

    result = execute_with_limits(tool, action)
    record_tool_result(action, result)
```

这段伪代码只表达控制顺序。权限检查和人工审批不能提前塞进Prompt后就算完成，因为模型只能表达“想做什么”，最终是否允许执行仍由程序判断。预算检查也不应只放在循环末尾：一个已经接近超时或Token上限的执行，如果先发起昂贵的模型调用或长时间Tool调用，再在结束后发现超限，限制就失去了作用。取消同样需要在模型调用、批量Tool执行和长时间外部调用之间传播，而不能只等下一轮Agent Loop开始时再检查。

不同Tool的控制点也不完全一样。本地函数和由智能体侧调用的MCP Tool通常可以在真正执行前完成完整的权限、审批、超时和并发检查；模型服务托管的搜索、代码执行等能力则可能由模型服务直接执行，程序未必拥有同样的调用前钩子。这时控制要前移到“是否向本次模型调用暴露这个Tool”、允许哪些参数和服务端策略配置。如果某个高风险动作必须经过本地审批后才能执行，就不应该把它设计成一个程序无法拦截的托管能力。

并发也属于Runtime的控制范围，但不能简单理解成“模型一次返回多个Tool就全部并行”。两个只读查询且互不依赖时可以并行；后一个动作依赖前一个结果时必须串行；多个动作会修改同一文件、同一订单或同一数据库记录时，还要保证执行顺序和冲突处理。模型负责提出动作，Runtime负责把这些动作转换成一个可以安全执行的顺序。

| 对象 | 主要职责 | 不负责什么 |
| --- | --- | --- |
| LLM | 理解目标、判断下一步、选择动作 | 直接绕过权限和执行约束操作外部资源 |
| Tool | 提供明确能力并返回执行结果 | 决定整个任务接下来怎样推进 |
| Runtime | 驱动Agent Loop，执行或调度动作，处理权限和生命周期约束 | 替代模型完成开放语义判断 |
| 上下文构建 | 根据当前历史、状态和可用信息生成模型输入 | 承担执行调度或多智能体控制 |

会话继续保存模型交互，上下文只组织下一次模型调用可见的信息，长期记忆保存可复用内容，执行状态与检查点记录暂停、恢复和继续执行所需的信息，`execution_id`用于持久化标识这次执行。权限校验也不只有“允许”和“终止”两种结果：动作可以直接执行，也可以拒绝并把原因返回模型，还可以因为需要人工确认而暂停。只有安全策略明确要求停止，或者当前状态已经无法安全继续时，才结束整次执行。

## 1.5 暂停、恢复与终止

Agent Loop需要区分继续、暂停和结束。模型返回最终输出后可以进入结束判断，但Tool失败本身不代表整次执行失败；参数错误、查询为空、权限不足或其他模型仍能处理的失败，可以作为执行结果进入下一次判断。用户取消、整体执行时限或调用次数达到上限、安全策略要求停止、关键状态已经无法解释时，程序才直接结束执行。模型给出最终答案也只表示它认为可以结束判断，并不能证明业务目标已经完成：编码智能体仍要运行测试，写入型任务可以重新读取目标资源，其他场景也应使用能够客观检查的验收条件。

暂停用于等待当前缺少的外部条件，例如人工审批、用户补充信息或外部事件。程序在停下前保存恢复所需的执行状态和检查点，然后释放当前执行资源；外部结果到达后，再通过同一个`execution_id`定位这次执行。暂停期间没有一个模型调用挂在后台等待。恢复时先加载原状态和新的外部输入，再检查等待中的动作在当前权限、Tool配置和业务条件下是否仍然允许执行，处理完这些结果以后才进入下一次模型调用。拒绝执行某个动作也可以成为模型需要知道的反馈，模型随后可以选择不需要该权限的方案。

检查点的目标不是复制整份会话历史，而是让程序知道“执行停在哪里，以及继续之前还缺什么”。会话历史仍然由会话对象保存；检查点保存执行层才能解释的信息，例如当前循环推进到什么位置、因为什么暂停、是否存在尚未处理的动作、已经消耗了多少预算、恢复时要检查哪个版本的智能体定义和Tool参数结构，以及外部输入到达后应从哪一步继续。这样恢复所依赖的状态和模型历史仍然分开，不会因为支持暂停又产生第二套消息存储。

暂停动作还有一个很实际的持久化顺序：必须先把可恢复状态写稳，再向调用方报告“已经暂停”。如果先返回暂停结果，检查点随后才异步落库，中间进程崩溃就会出现一种尴尬状态——外部系统认为任务正在等待审批，本地却没有足够状态恢复。恢复入口也不能只接收一个“继续”信号，它要重新加载持久状态、检查这次执行是否已经取消或结束、判断当前代码和Tool定义能否解释旧状态，再把新的审批结果、用户输入或外部事件合并进去。

```python
def pause_for_external_input(execution_id, reason, action=None):
    checkpoint = capture_execution_state(
        execution_id=execution_id,
        wait_reason=reason,
        waiting_action=action,
    )
    persist_checkpoint(checkpoint)   # 先持久化，再对外返回暂停
    release_execution_resources()
    return


def resume_execution(execution_id, external_input):
    checkpoint = load_checkpoint(execution_id)

    if execution_already_finished(checkpoint):
        reject_resume()

    if execution_was_cancelled(checkpoint):
        reject_resume()

    if not checkpoint_is_compatible(checkpoint):
        require_state_migration()

    apply_external_input(checkpoint, external_input)

    if has_waiting_action(checkpoint):
        recheck_permission_and_policy(checkpoint)

    continue_agent_loop(checkpoint)
```

恢复不能简单理解成“从暂停前那一行代码继续往下跑”。执行引擎可能以节点、步骤或检查点为恢复单位，恢复时也可能重新经过暂停点之前的一部分控制逻辑。只要这段逻辑里包含写文件、发消息、创建订单、调用部署接口之类外部副作用，就存在重复执行的风险。工程上必须先确定自己的恢复粒度，再安排副作用与状态写入的顺序：能够查询结果的动作，恢复时先查外部状态；不能安全重放的动作，把执行结果持久化后再推进检查点；仍然无法确定是否成功的动作，宁可进入人工核对或补偿流程，也不要默认重试。

暂停恢复和进程异常退出后的恢复不是一回事。前者发生在程序主动选择的安全停点，系统知道为什么停、下一步缺什么；后者可能发生在模型调用、Tool执行或状态写入之间，最后一个动作是否成功有时并不确定。尤其是修改外部资源的Tool，如果外部系统已经完成操作而本地状态尚未记录，恢复后不能只凭旧检查点再次执行，应先查询外部状态，或者依赖业务系统自己的事务、去重、补偿或人工核对机制。检查点负责把执行带回一个可信位置，无法消除外部系统已经发生但本地尚未确认的结果不确定性。

执行语义还要单独写清楚：

| 语义 | 工程约束 |
| --- | --- |
| 至少一次执行 | 重试或恢复可能再次提交动作，外部副作用必须使用幂等键、状态查询或去重机制。 |
| 至多一次执行 | 只有执行层能够明确保证不重试，且允许丢失结果时才可以声明；外部副作用默认不能假设这一点。 |
| 结果未知 | 先查询外部状态；仍然无法确认时进入人工核对或补偿流程，不直接重放。 |

这张表描述的是执行层的约束，不代表所有后端都提供同样的保证。协议、网关、Runtime和业务Tool需要分别声明自己的语义。

长时间暂停还会遇到版本变化。智能体定义、Prompt、Tool的参数结构或执行代码可能在几小时或几天后已经不同，当前版本无法安全解释旧检查点时，应先迁移状态或拒绝恢复。取消也不能只依赖正在运行的Loop检查：执行已经暂停并释放资源后，外部取消请求仍要能通过`execution_id`找到持久状态，并阻止它再次恢复。

长任务还要和调用它的HTTP连接解耦。一次执行可能持续几分钟、几小时，甚至中途等待人工输入，如果生命周期依赖最初那条同步请求一直存活，网关超时、进程重启或客户端断线都会把“连接断了”和“任务结束了”混在一起。更稳妥的方式是把执行状态持久化，创建请求只负责启动或恢复任务，进度和结果通过事件流、轮询或回调交给上层应用。这样浏览器断开、服务实例迁移或者执行进入暂停，都不会改变任务本身的状态。

| 当前情况 | 触发事件 | 处理结果 |
| --- | --- | --- |
| 执行中 | 模型给出合法最终输出，并通过必要验收 | 结束执行并保存结果 |
| 执行中 | 等待审批、用户输入或外部事件 | 保存检查点并暂停 |
| 暂停中 | 等待条件已经满足 | 加载原状态，补入外部结果后继续Agent Loop |
| 执行中或暂停中 | 用户取消、达到强制限制、安全策略阻止或状态无法恢复 | 结束执行并记录原因 |
| 已经结束 | 再次收到恢复请求 | 拒绝直接恢复；需要重新发起执行 |

失败后的处理也可以按去向区分。短暂网络、限流和依赖波动先在对应适配层重试；模型还能理解并调整的业务失败或Tool错误作为执行反馈返回模型；需要人工审批或额外输入时保存状态并暂停；取消、强制限制、无法恢复的程序错误或安全策略阻止则结束执行。这里关心的是失败发生以后任务往哪里走，不需要为这些情况再造一套统一的智能体异常类。

## 1.6 单体智能体的能力边界

单智能体可以在一次执行中经历很多次模型调用和Tool执行，步骤多、上下文变长或Tool数量增加，都不足以单独成为拆分多智能体的理由。先要判断问题到底出在哪一层。Tool太多导致模型选错能力，可以先做分组、命名空间和按需暴露；上下文膨胀时，先处理信息筛选、历史压缩、任务资源引用和按需加载；某些步骤只是固定的测试、格式化、静态检查或数据转换，则更适合交给普通程序或固定工作流。把这些问题直接改造成多个智能体，会额外增加上下文交接、Worker执行管理、失败传播和结果汇总，却没有解决原来的根因。

单智能体结构的优势在于控制权只有一份。模型历史沿着同一条会话推进，执行状态只有一个主要持有者，Tool结果不需要跨智能体重新解释，取消、预算和权限也可以沿同一条Agent Loop处理。任务复杂以后，这些优势仍然很重要。例如一个编码智能体读取仓库、搜索代码、修改文件、运行测试，再根据测试结果继续修改，虽然可能经历几十次模型调用和大量Tool执行，目标、权限、工作目录和最终验收条件仍然一致，这种任务没有必要仅因为步骤多就拆成多个智能体。

服务拆分也不能当成Agent拆分。代码检索、RAG、Memory、文件服务或业务查询完全可以独立部署，再通过Tool或MCP提供给智能体；它们可以有自己的存储、扩缩容、鉴权和监控，但只要它们接收明确请求、返回结果，不自己理解整体目标，也不持续决定下一步，就仍然是能力服务。把每个独立服务都包装成智能体，只会把一次普通RPC变成一次新的模型决策和状态交接，增加延迟、Token消耗和故障点。是否成为Worker，判断依据应该是“是否需要独立决策和执行生命周期”，而不是“是否独立部署”。

拆分有价值时，通常会出现新的工程边界。第一类是上下文隔离：某项子任务会产生大量中间搜索、文件读取或推理结果，主智能体只需要最后的结论，把它放进独立上下文可以避免主上下文被中间过程淹没。第二类是能力和权限隔离：子任务需要另一套系统指令、模型、Tool、Skill或资源权限，例如主智能体只能读代码，而安全审计Worker可以进入隔离环境运行扫描器。第三类是执行生命周期独立：子任务需要长时间运行，可以并行、单独暂停、失败或重试，主智能体不应该为了等它一直占着自己的执行循环。再往前一步，如果这项工作已经有明确输入、完成条件和可以独立消费的输出，它就更像一个真正的Worker任务，而不是主智能体内部的一段思考过程。

| 出现的问题 | 优先处理方式 | 什么时候再考虑拆Agent |
| --- | --- | --- |
| Tool很多，模型经常选错 | 整理Tool边界、描述和按需暴露 | 不同Tool集合已经对应独立职责和权限 |
| 上下文过长 | 筛选、压缩、按需读取和资源引用 | 某类工作需要长期占用独立上下文，主智能体只消费结果 |
| 步骤很多 | 继续使用Agent Loop；固定步骤交给普通工作流 | 子任务无法提前写死，并且需要独立判断与多步执行 |
| 希望并行提速 | 先判断子任务是否固定且互相独立；能固定就直接并行工作流 | 子任务由模型动态产生，并且每个子任务本身还需要Agent Loop |
| 不同角色名称 | 先检查是否只是不同Prompt片段 | 角色已经对应不同目标、上下文、权限和完成条件 |

这里还要区分多智能体和普通工作流。假设编码任务完成后必须同时运行单元测试、静态检查和依赖漏洞扫描，如果这三个步骤的输入、命令和验收条件都已经确定，直接由程序并行执行即可，没有必要创建三个智能体。相反，如果“安全审计”需要自己阅读变更、决定要检查哪些模块、调用多种安全工具、根据结果继续追查，最后形成独立报告，那么它已经拥有自己的目标、上下文和执行循环，交给Worker才有意义。Worker处理的应该是运行时根据当前任务动态形成、并且本身需要判断和多步执行的子任务，而不是把预先确定的并行步骤换一个智能体名称。可以用下面的判断顺序约束拆分，伪代码表达的是设计决策，不是一套框架API：

```python
def choose_execution_structure(task):
    if task_has_fixed_steps(task):
        return use_normal_workflow(task)

    if problem_is_tool_selection(task):
        return improve_tool_exposure(task)

    if problem_is_context_growth(task):
        return improve_context_management(task)

    if not needs_independent_goal(task):
        return keep_single_agent(task)

    if needs_isolated_context(task):
        return delegate_to_worker(task)

    if needs_separate_permissions(task):
        return delegate_to_worker(task)

    if needs_independent_lifecycle(task):
        return delegate_to_worker(task)

    return keep_single_agent(task)
```

这段判断里，`独立目标`是第一道门槛。只有上下文很长，却仍然围绕同一个目标连续推进时，可以先通过上下文工程解决；只有Tool很多，却由同一权限主体使用时，也可以先优化能力暴露。Worker一旦出现，系统就必须多处理一套执行关系：主智能体要决定交给谁、给它什么输入、等待还是并行推进、Worker失败后是否重试，以及它返回的内容能否直接进入主智能体上下文。多智能体带来的收益必须覆盖这些新增成本，否则单智能体通常更容易调试，也更容易保证状态一致。

从这一边界出发，下一章的Orchestrator–Worker和Handoff才有明确对象：前者增加的是一个可以独立执行并返回结果的Worker，主智能体仍然持有整体控制权；后者处理的是控制权转移。两种协作关系都不应该因为“任务看起来复杂”就默认启用。

**参考来源**

- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [ReAct原始实现](https://github.com/ysymyth/ReAct)
- [LangChain Agents](https://docs.langchain.com/oss/python/langchain/agents)
- [LangChain v1：create_agent取代create_react_agent](https://docs.langchain.com/oss/python/releases/langchain-v1)
- [LangChain Runtime](https://docs.langchain.com/oss/python/langchain/runtime)
- [LangChain Human-in-the-loop](https://docs.langchain.com/oss/python/langchain/human-in-the-loop)
- [LangGraph Persistence](https://docs.langchain.com/oss/python/langgraph/persistence)
- [LangGraph Interrupts](https://docs.langchain.com/oss/python/langgraph/interrupts)
- [LangChain Multi-agent](https://docs.langchain.com/oss/python/langchain/multi-agent)
- [LangChain Subagents](https://docs.langchain.com/oss/python/langchain/multi-agent/subagents)
- [OpenAI Agents SDK：Running agents](https://openai.github.io/openai-agents-python/running_agents/)
- [OpenAI Agents SDK：Run state](https://openai.github.io/openai-agents-python/ref/run_state/)
- [Anthropic：Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

---
