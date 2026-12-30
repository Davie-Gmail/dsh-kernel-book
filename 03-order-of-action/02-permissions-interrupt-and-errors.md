# 审批、中断与错误码

上一篇把一批工具调用安排成了有序的日志：开始即写 `tool/call`，派发可以重叠，结果按模型序提交，每个输入调用恰好一个结果。那一批调用都是只读的，所以还没有碰到两个更麻烦的问题。

第一个：中段那次 `edit_file` 要改用户的代码。它旁边也许还排着别的调用。谁来决定它能不能执行？用户如果说不呢？

第二个：工具正在跑的时候，用户按下停止。已经开始的调用怎么办？还没轮到的调用怎么办？停止之后，日志还是不是那条每个调用都有结果的日志？

这两个问题有一个共同点：它们都可能让某个调用**没有真正的结果**。而上一篇的底线恰恰是每个调用都要有结果。

---

## 一、「能不能执行」不在一个地方

先看权限。一个很自然的想法是把检查写进工具本身：`edit_file` 的实现开头先问一句「要不要审批」。

这样做有几处别扭。权限是部署与用户的策略，同一个 `edit_file` 在一个环境里需要审批，在另一个环境里可能完全禁止，在第三个环境里允许自动执行。把策略写进工具，工具就和某一种部署绑死了。更要紧的是，多个策略同时存在时，谁先谁后会影响结果：一个策略拒绝了，后面的策略能不能把它改回允许？如果能，那么一条安全约束的效力就取决于监听器的注册顺序。

DSH 把「能不能执行」分在四层，性质各不相同：

| 层 | 机制 | 时机 | 能否被放宽 |
|---|---|---|---|
| 可见性 | 作用域遮蔽、`restrict({ allow?, deny? })` | 注册表解析 | 不适用：不可见即 `UNKNOWN_TOOL` 或被源拒绝 |
| 声明一致性 | `ToolStep` 声明 | 解析时 | 否：当前定义与声明不同 → `UNKNOWN_TOOL` |
| 可扩展策略 | `tools/pre-execute` | 准备阶段 | 是：可以给出 allow / deny / cancel / ask |
| 单调守卫 | `tools.guard()` | pre-execute 与审批之后、本体之前 | 否：guard 没有 allow 返回值 |

前两层上一篇已经见过：看不见的工具、与本步声明不一致的工具，根本走不到策略。后两层是这一篇的重点。它们一个可以灵活决策，一个只负责兜底拒绝；源码注释说守卫「evaluated after every `tools/pre-execute` listener and before the tool body」，并且「Because guards have no allow result, listener ordering cannot turn a denial back into permission.」守卫的签名是 `ToolGuard = (execution) => string | ToolGuardDenial | undefined`：返回一段理由字符串，或一个 `ToolGuardDenial { reason, info? }`，都表示拒绝，并可带上结构化身份；返回 `undefined` 表示不改变这个调用。`checkGuards` 按全局守卫、再按该 Agent 的作用域链逐层检查，返回第一个拒绝。

---

## 二、pre-execute 的四种决定

回到中段那次 `edit_file`。它进入准备阶段后，策略被问到的是「这个调用能不能执行」。如果策略只能回答「能」或「不能」，那次审批就没有地方发生：需要人来点头，既不是放行，也不是拒绝，而是第三种状态——先问，再按回答决定。还有一种情形也不该被写成拒绝：调用方已经按下了停止，策略看出这一点，想让调用以取消收场，而不是给模型留下一条「被策略禁止」的记录。

所以 `tools/pre-execute` 的回答不止两种。它按调用所属的 Agent 过滤，逐个询问策略，`PreToolDecision` 有四种：

- `{ kind: 'allow' }`：放行，交给后面的守卫。
- `{ kind: 'deny'; reason: string; info?: ToolErrorInfo }`：拒绝。
- `{ kind: 'cancel' }`：选择规范的派发前取消结果，**不呈现为策略拒绝**。
- `{ kind: 'ask'; reason?; displayReason?: { en, [locale] } }`：只有审批返回 `allowed-once` 之后才运行，否则拒绝。`reason` 是被审计的审批理由，`displayReason` 是本地化的提示文本。

没有人接手时，默认委托为 allow。异步的策略必须观察 `exec.signal`，注册表在其结算后复查取消，但从不放弃它的 promise。

策略能决定放不放行，却有一件事做不了：pre-execute **不支持改写参数**，「because arguments are already logged and presented」。调用开始时 `tool/call` 已经把模型给出的原始参数写进日志，界面也已经展示过；策略若在此后改参数，日志里记的就不再是实际执行的东西。

准备阶段里的顺序是：

1. 已取消 → 最终错误结果 `ABORTED_BEFORE_DISPATCH`。
2. `tools/pre-execute`。
3. 若为 `ask` → 走审批。
4. 调用方已取消且审批通道报告 cancelled → `ABORTED_BEFORE_DISPATCH`。
5. 决策为 `cancel` → `ABORTED_BEFORE_DISPATCH`。
6. 决策为 allow 时运行守卫；否则决策本身即拒绝。拒绝的结果内容为 `Error: <reason>`，带可选的 `info`。
7. 再次检查取消 → `ABORTED_BEFORE_DISPATCH`。
8. 否则进入派发。
9. 任一步抛错 → 最终错误结果。

四种决策之后各走哪条路：

| 决策 | 之后的处理 | 是否经过 post-execute | 是否调用本体 |
|---|---|---|---|
| `allow` | 运行守卫；守卫拒绝或已取消 → 得到结果；否则派发 | 是 | 仅派发时 |
| `deny` | 直接作为拒绝，**不**运行守卫 | 是 | 否 |
| `cancel` | 规范 `ABORTED_BEFORE_DISPATCH` | 是 | 否 |
| `ask` | 审批解析为 allow 或 deny；审批 cancelled 且调用方已取消 → `ABORTED_BEFORE_DISPATCH` | 是 | 视解析结果 |

`deny` 跳过守卫并不改变结果：deny 本身已经是拒绝，守卫只会再拒绝。策略拒绝与取消得到的结果仍会经过 `tools/post-execute`；而被源拒绝或参数非法的结果绕过 post-execute。pre-execute 监听器、审批或守卫抛错时，得到的是绕过 post-execute 的最终错误结果。

---

## 三、审批：四类结果与降级

「修登录超时」中段，Agent 准备 `edit_file` 改连接池配置。假设策略对写文件返回 `ask`，接下来发生什么，取决于审批这一侧。

工具管线用 `ctx.get('approval')` **机会式**地获取审批服务。审批服务给出的结果只有四种（`ApprovalOutcome = 'allowed-once' | 'rejected' | 'cancelled' | 'unavailable'`）。管线把它们落成：

| 情况 | 结果 | 模型可见文案 | 错误身份 |
|---|---|---|---|
| 无审批服务 | 拒绝 | `ask.reason ?? 'tool "<name>" requires approval (not yet supported)'` | `ApprovalError` / `APPROVAL_UNAVAILABLE` |
| 无 `agent` | 拒绝 | `tool "<name>" requires approval, but the call has no agent to route it through` | `ApprovalError` / `APPROVAL_UNAVAILABLE` |
| `allowed-once` | 放行 | — | — |
| `rejected` | 拒绝 | `the user rejected tool "<name>"` | `ApprovalError` / `APPROVAL_REJECTED` |
| `cancelled` | 拒绝 | `approval for tool "<name>" was cancelled` | `ApprovalError` / `APPROVAL_CANCELLED`，并记下 `approvalCancelled: true` |
| `unavailable` | 拒绝 | `tool "<name>" requires approval, but no approval channel is available` | `ApprovalError` / `APPROVAL_UNAVAILABLE` |

那场运行里，用户点了批准，结果是 `allowed-once`，调用继续走向守卫与派发。

### 缺少审批方时为什么是拒绝

表里前两行最容易让人意外：没有审批服务，或者调用没有 Agent，都落成拒绝。源码注释说得很清楚：

> The seam is consumed opportunistically with ctx.get('approval') — a deployment that composes no ApprovalService keeps the historical degrade to deny, and an unmount mid-session degrades the same way on the next ask. An agent-less execution also degrades: without an agent there is no session to audit to and no UI to route to.

所以：组合里没有审批服务时，`ask` 等价于带 `APPROVAL_UNAVAILABLE` 的拒绝，也不写审批审计事件（没有服务可写）；会话中途卸载审批服务，下一次 `ask` 同样降级；没有 Agent 的执行，没有可审计的会话，也没有可路由的界面，同样 `APPROVAL_UNAVAILABLE`。

这是 fail-closed：需要人来决定的事，在没有人能决定时，不替人答应。`ask` 的 `reason` 在没有审批服务时被用作拒绝文案，所以策略作者可以用 `reason` 同时承担审计理由与降级提示。

### 审批服务内部怎样得出那四种结果

审批请求必须发生在开放的轮内，否则直接抛错：「approval.request() outside an open turn: the approval/asked + approval/decided audit pair must be turn-enclosed …」。这个异常会向上传播，被准备阶段的 catch 变成最终错误结果。

在开放轮内，服务生成一个 UUID 作为 `id`，追加 log-only 的 `approval/asked { id, toolName, callId?, reason? }`，得出结果后追加 `approval/decided { id, outcome }`。审计追加失败会让请求拒绝：「returning an unlogged decision would violate the pair」。

决定的顺序是：

| 顺序 | 条件 | 结果 |
|---|---|---|
| 1 | 请求信号已 abort | `cancelled` |
| 2 | 会话有效策略为 `'never'` | `rejected` |
| 3 | 询问审批应答方；默认 `unavailable` | 应答方的结果 |
| 3a | 应答方抛错 | `unavailable` |
| 3b | 返回非词汇值 | `unavailable` |
| 4 | 等待期间信号 abort | `cancelled`，迟到的回答被丢弃 |

`ApprovalPolicy = 'ask' | 'never'`。有效策略取会话中的覆盖，否则取配置默认，否则为 `'ask'`。`'never'` 在服务自身路径中、任何询问之前决定，源码给出的理由是：一个监听器形状的闸门无法保证「never」不受注册顺序影响地确定拒绝。审批请求使用的信号是 `exec.signal`；在准备阶段它仍是调用方信号。审批返回 `cancelled` 本身只是一次未授予的审批，结果先落成 `APPROVAL_CANCELLED` 的拒绝；只有当调用方此时也已取消，准备阶段才把它换成 `ABORTED_BEFORE_DISPATCH`，依据的正是上面那个 `approvalCancelled` 标记。

默认组合里审批应答方（界面等）如何呈现 `displayReason`，属于产品层，这里不展开。

【推断】三种非授予结果用不同的 code 区分，是为了让模型分清「人拒绝了」「审批被取消」「没有审批通道」，不把通道缺失误读成用户否定。

---

## 四、中断：同一个信号，落在不同位置

卷二讲过 `Agent.cancel(cause)` 怎样把取消送进本轮的信号，以及模型流被取消时怎样结算。现在这条信号进入了工具批：agent-loop 调用 `tools.execute` 时传入的 `signal` 就是本轮的 abort 信号。

### 两种取消身份

取消在工具一侧留下的身份只有两种，`info.name` 都是 `'AbortError'`：

| 身份 | 含义 | 模型可见内容 |
|---|---|---|
| `ABORTED_BEFORE_DISPATCH` | 工具体被调用之前取消 | `Error: tool call aborted before dispatch` |
| `ABORTED` | 工具体被调用之后取消 | `Error: tool call aborted` |

为什么要分两种？因为两者对「外部世界是否可能已被改变」的回答不同。前者确定没有执行；后者本体已经开始过，结果被取消覆盖。【推断】模型据此决定是直接重试，还是先看看文件有没有被改过。

### 调用方的信号不能被拿走

派发阶段，环绕工具体的 `tools/execute` 可以在委托期间替换 `exec.signal`，但不能移除它。外围的超时策略就是这样的包装器：它把带截止时间的派生信号换上，委托后恢复上游信号。如果只看替换后的信号，用户的停止就到不了工具体。

所以本体执行前，`fuseToolSignals(callerSignal, wrapperSignal)` 把原始调用方信号融合回去：两者相同就直接使用；否则新建 controller，任一方 abort 即以那一方的 reason abort，结算后移除监听器，避免层层嵌套 `AbortSignal.any`。两者同时已 abort 时，包装器优先。原始调用方信号从构造执行对象起就保存在执行对象之外，包装器无法抹去。

本体这一段的规则：

- 融合后若已 abort，直接返回 `ABORTED_BEFORE_DISPATCH`，不调用本体。
- 否则置 `bodyInvoked = true`，执行 `tool.execute`。
- 本体返回后若信号已 abort，成功结果变为 `ABORTED`。取消**不会放弃**已经开始的本体：「a started promise reaches quiescence before its outcome becomes ABORTED」。上一篇说过，执行器不能硬杀同进程代码；取消能做的是通知，然后等它静止。
- 本体抛出的若是未分类的取消（不是 `HarnessError`，且等于信号的 reason，或是名为 `AbortError` 的 `Error`），按 `bodyInvoked` 赋予 `ABORTED` 或 `ABORTED_BEFORE_DISPATCH`。此时若抛出值是一个没有字符串 `message` 的非 Error 对象（例如作为信号原因的取消原因对象），结果使用规范文案 `tool call aborted` / `tool call aborted before dispatch`；否则保留抛出值的 message，只补上 `{ name: 'AbortError', code }`。`tools/execute` 包装器抛出未分类取消时，同样按 `bodyInvoked` 赋予身份，得到绕过 post-execute 的最终结果。
- 本体已经抛出 `HarnessError` 或其他错误时，保持原错误，即使此时已经取消。
- 派发后或 post-execute 后调用方已取消且结果成功，按 `bodyInvoked` 选择身份，保留先前的附加上下文；取消后结果本来就是错误，工具自有的错误保持不变。

另有一处外围检查点策略也环绕 `tools/execute`：顶层工具调用先把会话刷盘，之后若发现信号已 abort，就返回 `ABORTED_BEFORE_DISPATCH`，不调用本体。

### 批次级取消：排空已开始的，补齐未开始的

单个调用的取消身份解决了「这个调用」的问题。一批调用里，取消到达时各个调用处在不同阶段：有的正在跑，有的在等审批，有的还没轮到开始，后面的独占组也许一个都没开始。

批次的处理顺序是：

1. 组开始时记下信号是否已 abort。
2. 补充新调用只在未取消时进行；每次启动与提交之后都复查信号。「Abort may arrive while pre-execute awaits.」
3. 等待在飞调用时，每有一个结算就按模型序提交，再复查取消，然后继续补充。
4. 组结束时若已取消：先让已开始的调用与它们的上下文结算，再对组内**未开始**的调用逐个 `skip`。
5. 外层循环在组因取消结束后，对**后续所有**调用逐个 `skip`，然后返回。

`skip` 做的事很关键：它先为这个调用写一条 `tool/call`，再提交一个合成的失败结果——内容 `Error: tool call aborted before dispatch`，`error: { message: 'tool call aborted before dispatch', info: { name: 'AbortError', code: 'ABORTED_BEFORE_DISPATCH' } }`，结果以 `sourceEventSeqs` 引用刚写下的那条 `tool/call`。所以被跳过的调用在日志里同样是成对的 `tool/call` + `tool/result`。

批次因为取消而结束时**正常返回**，不抛错。驱动器拿到正常返回后，把附加上下文追加到 `next-step` 队列尾部；随后轮循环里的 `signal.throwIfAborted()` 才让取消生效，轮以 `aborted` 结束。【推断：依据调用顺序】因此取消之后的工具结果，在 `turn/end { aborted }` 之前已经落盘。

把几种位置放在一起：

| 取消到达时调用的位置 | 日志里的结果 |
|---|---|
| 助手消息已写入、工具尚未开始 | 每个调用 `tool/call` + 合成 `ABORTED_BEFORE_DISPATCH` 的 `tool/result` |
| 准备阶段或审批等待中 | 已开始的调用结算为取消结果；未开始的 `skip` 补齐 |
| 工具体运行中 | 等本体静止；成功结果改为 `ABORTED`；未开始的补 `ABORTED_BEFORE_DISPATCH` |

### 取消与失败不是一回事

调度器内部失败走另一条路：排空在飞派发后以 `ToolBatchExecutionError` 拒绝，由所属步补写保守结果。协作式取消不是步失败，批次自己把每个调用收成了结果，补写不介入。两套合成身份的区别，卷四会完整摆出来。

---

## 五、错误为什么要作为结果回到模型

把中段那次 `edit_file` 的几种可能结局摆在一起：用户拒绝，审批被取消，部署里没有审批服务，写入时工具自己失败，用户在写入前后按下停止。结局各不相同，却都没有让循环崩掉，日志里留下的形状也一样：一条 `isError: true` 的 `tool/result`，按模型序写回表面。

如果工具失败直接抛异常炸出循环，模型就没有机会看到失败、换一种做法；日志里也会留下没有结果的调用。把错误结构化为结果，模型能读到失败原因并调整，回放也能重建同一段历史。【推断】

失败结果可以携带 `error: { name, code, reason? }`：`name` 是错误类名或规范名；`code` 是稳定的机器路由码，**持久化契约**；`reason` 是原始的面向用户细节，持久投影保留它，但模型可见内容不含它。`error-codes.ts` 的注释：「The values are persisted contract; the entry does not re-export them, and consumers compare the recorded strings.」结构化身份的来源规则是：抛出值是 `HarnessError` 时取 `{ name, code }`，否则没有 `info`。模型可见文本统一带 `Error: ` 前缀。

形状相同，身份却必须分得开。模型下一步读到这条错误结果时，要能判断该怎么办：是用户不想改，就不要换个名字再试；是没有审批通道，就该报告环境问题；是参数不对，就该改参数重来；是工具不存在，就不该继续猜名字。如果所有失败都只剩一句 `Error: ...`，模型只能从文字里猜。`code` 作为持久化契约，正是给这种判断一个稳定的依据。按来源看，工具系统自己定义的身份如下：

| 值 | 记录的 `name` | 触发条件 |
|---|---|---|
| `APPROVAL_REJECTED` | `ApprovalError` | 用户拒绝 |
| `APPROVAL_CANCELLED` | `ApprovalError` | 审批请求被取消，而调用方未取消 |
| `APPROVAL_UNAVAILABLE` | `ApprovalError` | 需要审批但没有审批服务、Agent 或通道可以作答 |
| `TOOL_CONTEXT_UNAVAILABLE` | `ToolContextUnavailableError` | 工具本体缺少所需上下文（调用 Agent、注入服务、开放轮） |
| `HOST_UNSUPPORTED` | `HostUnsupportedError` | 调用指向非本地执行主机，而工具只支持本地主机；发生在策略之前 |
| `HOST_UNAVAILABLE` | `HostUnavailableError` | 调用指向非本地主机，但没有加载执行主机注册表 |
| `ABORTED` | `AbortError` | 工具体已被调用之后取消 |
| `ABORTED_BEFORE_DISPATCH` | `AbortError` | 工具体被调用之前取消 |
| `UNKNOWN_TOOL` | `ToolNotFoundError` | 名称解析不到调用者可执行的定义；被遮蔽、被限制、与 `ToolStep` 声明不一致的工具同样归此 |
| `INVALID_TOOL_OUTPUT` | `ToolOutputError` | 工具本体或 post 策略的值违反声明的输出；值不是无损 JSON 也归此 |
| `INVALID_TOOL_COMPOSITION` | `ToolCompositionError` | 同一作用域内一个名称解析到多个候选，或注册表包含成环 |
| `TOOL_REGISTRY_UNAVAILABLE` | — | 选定的根注册表缺失或已卸载；其他注册表不得接管其调用 |
| `INVALID_ARGS` | `ToolArgsError` | 参数不符合工具 schema |
| `UNSUPPORTED_SCHEMA` | `JsonSchemaError` | schema 本身不受支持 |

`ToolBatchExecutionError` 没有 code，它是包装错误，携带已提交的部分结果与上下文；它不是写入 `tool/result` 的身份，而是让所属步转入补写的信号。

取消身份出现在哪些位置，可以按调用走过的路排一遍：

| 位置 | 结果 |
|---|---|
| 源拒绝该调用且调用方已取消 | `ABORTED_BEFORE_DISPATCH`，绕过 post-execute |
| 准备阶段开始时调用方已取消 | `ABORTED_BEFORE_DISPATCH`，绕过 post-execute |
| pre-execute 返回 `cancel` | `ABORTED_BEFORE_DISPATCH`，仍经过 post-execute |
| 审批返回 `cancelled` 且调用方已取消 | `ABORTED_BEFORE_DISPATCH`，仍经过 post-execute |
| 策略与守卫之后、派发之前取消 | `ABORTED_BEFORE_DISPATCH`，仍经过 post-execute |
| 融合信号在本体开始前已 abort | `ABORTED_BEFORE_DISPATCH` |
| 本体返回成功但融合信号已 abort | 等本体静止后改为 `ABORTED` |
| 本体或包装器抛出未分类取消 | 按 `bodyInvoked` 赋予身份 |
| 派发后或 post-execute 后调用方已取消且结果成功 | 按 `bodyInvoked` 选择，保留先前的附加上下文 |
| 批次因取消而未开始的调用 | 补写 `tool/call` + `ABORTED_BEFORE_DISPATCH` |
| 外围检查点之后信号已 abort | `ABORTED_BEFORE_DISPATCH` |

本体已经抛出 `HarnessError` 或其他错误时，保持原来的错误，即使这时已经取消。

外围插件也会往工具结果里写身份：超时策略在工具声明了 `timeoutMs` 且截止时间到期时写入 `ToolTimeoutError` / `TOOL_TIMEOUT`，替换工具体自己返回的结果；检查点策略写入 `AbortError` / `ABORTED_BEFORE_DISPATCH`；PTC 根在 `run_code` 程序因取消失败时写入 `ABORTED`，程序运行失败或运行时不可用时写入 `CODE_RUN_FAILED`、`CODE_RUN_UNAVAILABLE`。实验性钩子也可能通过 `deny.info` 写入自定义身份，它们属于外围，不在内核契约内。

还有两个身份此刻只能先报名字：`TOOL_NOT_STARTED` 与 `TOOL_OUTCOME_UNKNOWN`。它们不是活动执行中的管线写的，而是在进程已经无法知道调用结局时补写的。它们和 `ABORTED_BEFORE_DISPATCH` / `ABORTED` 的分界，卷四讲崩溃补写时再对照。

---

## 六、回到那次写文件

「修登录超时」中段那次 `edit_file`，用这一篇的眼睛看：

- 调用开始，批次先写入它的 `tool/call`，原始参数已经在日志里。
- 准备阶段按本步的 `ToolStep` 解析定义，进入 `tools/pre-execute`，策略给出 `ask`。
- 审批服务在开放轮内写下 `approval/asked`，等待应答；用户批准，`approval/decided` 记下 `allowed-once`。
- 守卫没有拒绝，取消也没有到达，调用进入派发，写入成功。
- 结果经过 post-execute，按模型序提交为 `tool/result`，上表面。

如果用户当时拒绝，日志里会多一条 `isError: true` 的 `tool/result`，`error` 为 `ApprovalError` / `APPROVAL_REJECTED`，内容是 `Error: the user rejected tool "edit_file"`，模型下一步会看见它。如果当时部署里根本没有审批服务，结果同样是拒绝，只是身份换成 `APPROVAL_UNAVAILABLE`。无论哪一种，调用都有结果，批次都能闭合。

到这里，一台发动机已经能记录、能推进、能安全地动手。可是「修登录超时」还没有结束。对话继续了好几轮，读、改、测反复进行，表面上的历史越来越长，直到某一次步前，系统意识到下一轮请求可能装不下。卷一设想过的两个断点也还没有回答：如果进程恰好死在两个 `tool/call` 已经写入、其中一个 `tool/result` 还没写入的瞬间；如果用户想从第一次测试失败之后另开一条线。

日志只追加，不能删。这三件事要怎样在不破坏前面秩序的前提下解决？
