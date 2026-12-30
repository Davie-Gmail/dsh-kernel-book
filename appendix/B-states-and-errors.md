# 附录 B · 状态与错误速查

基线：`deepseek-harness@5cbf6b8d`。

正文里遇到的结束原因、决策和错误码，分散在卷二到卷四各自的推演中。这里把它们收在一处，按「轮怎样结束、步前怎样决定、工具怎样被拦下或失败、失败的模型请求怎样恢复、崩溃后怎样补写」的顺序排列，每一项都给出形状、产生者和触发条件。

## 1. `TurnEndReason` 七种原因

`TurnEndReasonMap`（`packages/core/session/src/types.ts:198-233`）是可合并扩展的和类型，注释为 “Why a turn ended.”。轮结束写入在 `finally` 中，每条退出路径都会赋一个轮结局。

| `kind` | 形状 | 产生者 | 语义 |
|---|---|---|---|
| `completed` | `{ kind: 'completed' }` | 驱动：首步前消息为空；步无工具调用；工具批 `concluded` | 正常完成 |
| `aborted` | `{ kind: 'aborted'; reason: TurnEndCancelCause }` | 驱动 catch：信号已中止时 | 取消请求打断了活动轮 |
| `blocked` | `{ kind: 'blocked' }` | 驱动：pre-step 决定为 `reject` | 提议的步被拒绝 |
| `error` | `{ kind: 'error'; error: LlmFailure }` | 驱动 catch：信号未中止时 | `LlmError` 保留其 `failure` 原样；其他错误压平为 `{ message: errorChain(error), code: 'UNKNOWN' }`。已发布日志还可能带 `TOOL_ACTIVATION_FAILED` |
| `max-tokens` | `{ kind: 'max-tokens' }` | 驱动：`finish.kind === 'max-tokens'` | 至少一步达到输出 token 上限；**粘性**：之后正常完成的步不会降级该结局 |
| `interrupted` | `{ kind: 'interrupted' }` | repair `interruptedTurnClosers`，由持久化恢复与冷读使用；迁移 | 崩溃遗留的开放轮被事后闭合；**驱动从不实时发出** |
| `forked` | `{ kind: 'forked' }` | `buildForkSeed` | 分叉边界处源会话仍开放的轮在子会话 seed 中被闭合；**只有 fork seed 携带，驱动从不发出** |

- `TurnEndCancelCause = AgentCancelCause \| { kind: 'legacy' }`；`AgentCancelCause` = `user` / `parent` / `hook{reason}` / `disposed`；`legacy` 用于导入的无原因旧记录。
- 无 step 的轮合法：`turn/start` 注释写明 “Rejection, empty input, cancellation, or failure may close it with no step”。
- 步结果类型 `StepEndReason = Extract<TurnEndReason, { kind: 'completed' \| 'max-tokens' }>`；步可返回 `null` 表示继续下一步。

## 2. 驱动状态

| Phase | 对外 `status` | 含义 |
|---|---|---|
| `idle` | `idle` | 没有驱动被调度或在运行 |
| `maintenance` | `idle` | 恢复/维护工作；对外仍显示空闲 |
| `running` | `running` | 正在跑某个 turn/step |

每次 `idle ⇄ running` 迁移发出进程内 `agent/status`。

## 3. 输入入口与取消

| 方法 | 目标收件箱 | 是否唤醒 | 要点 |
|---|---|---|---|
| `followup(msg)` | `next-turn` | 是 | 成为自己那一轮的唯一普通消息 |
| `steer(msg)` | `next-step` | 是 | 空闲时开一轮；运行中在下一个 step 边界消费；步被拒绝则停在收件箱直到下次唤醒 |
| `inject(msg)` | `next-step` | 否 | 空闲时挂起，直到 followup/steer 唤醒 |
| `send(msg, target, wakeup)` | 指定 | 指定 | 底层入口；活动已被中止之后提交的唤醒输入被改投 `next-turn`，`disposed` 取消则让它停放 |

`cancel(cause, options?)`：除非 `keepInbox`，清空排队与 steering 工作；同一次活动第一个 cause 胜出；没有活动时只清队列，不中止任何东西，不会预先布防。实现先清队列再中止；清队列因持久化失败抛错时，`finally` 仍中止活动，错误再抛给调用方。不带 `keepInbox` 时同时清掉已闩锁的唤醒。`keepInbox` 保留排队与 steering 输入，活动轮仍被中止，未开始与待处理的工作留给之后的轮，且不写 `outcome: 'canceled'` 的收件箱 splice。生命周期销毁本身就是一次 `disposed` 原因的取消，随后等待静止。

信号：每次进入 `running` 新建 `phase.abort`；一个驱动内连续多个轮共享同一信号，直到某个轮正常结束且收件箱仍有待处理输入时才换新。创建时的 `lifetimeSignal` 只在 `wakeDriver` 开头检查，不是轮信号。传播有两种方式：循环在边界调用 `signal.throwIfAborted()`（abort 不会打断正在 await 的 Promise，到达检查点才生效）；模型请求、pre-step 组装、工具批拿到同一个 signal 对象，由对方自行响应。写入 `turn/end` 的取消原因经 `abortedCancelCause` 复制成只含 `kind`（hook 时含 `reason`）的对象，因为原始 reason 可能被 fetch 附上 `stack`，不是可无损序列化的 JSON。

轮的 catch 分类**只看信号是否已中止**，不看抛出的错误：取消引发的任何异常都记为 `aborted`；信号已中止时发生的无关错误也记为 `aborted`。取消路径原样重新抛出，不经 `agent/error`；非取消失败经 `throwError` 发出 `agent/error`。

| 取消到达时的位置 | 日志结果 |
|---|---|
| `turn/start` 之后、首次 `step/start` 之前（pre-step 期间） | 没有 `step/start`；已认领输入按下方规则归还；`turn/end { kind: 'aborted' }` |
| `step/start` 之后、模型分派之前 | 空步骤，`step/end` 由 `finally` 写出；`turn/end { kind: 'aborted' }` |
| 流式中，已有可见 text/reasoning 前缀 | `assistant/message { interrupted: true, usage?, stream }`，内容为 `interruptedBlocks()`（按流顺序保留非空白的 text/reasoning 块，省略 tool-call 与未闭合的未知块）；随后 `step/end`、`turn/end` |
| 流式中，只有半截 tool-call 或空白内容 | `assistant/attempt`（不进表面） |
| `agent/request-error` 恢复期间（如 llm-retry 退避等待） | 失败流已结算为 `assistant/attempt`；取消后不把失败流前缀写成 message |
| `assistant/message` 已写入且含 tool-call，工具尚未开始 | 批次为每个调用写 `tool/call` + 合成 `tool/result`，`error: { name: 'AbortError', code: 'ABORTED_BEFORE_DISPATCH' }` |
| 工具本体运行中 | 等待已开始的本体静止；成功结果改写为 `ABORTED`；未开始的调用补 `ABORTED_BEFORE_DISPATCH` |
| `agent/turn-stopping` 期间 | 不运行后续步骤；`turn/end { kind: 'aborted' }` |

已认领但未开步的输入：

| 情形 | 去向 |
|---|---|
| `cancel()` 不带 `keepInbox` | `clear` 已丢弃排队项并标记认领已丢弃，不归还（有意丢弃） |
| `cancel({ keepInbox: true })` | 放回 `next-turn` 头部，不唤醒 |
| 非取消失败（pre-step 监听器抛错等） | 归还到 `next-turn` 头部 |
| 进程崩溃 | 日志中 `turn/end { kind: 'interrupted' }` 把认领转入中断集合，恢复附着时 `restoreInterrupted` 归还 |

`clear()` 先清 `next-step` 再清 `next-turn`，被删消息带 `outcome: 'canceled'`，并对每条发出 `agent/inbox/discarded`。`cancel()` 默认清掉转向输入，不会把它重新排成新的一轮。

`agent/turn-stopping` 只在本步已给出轮结束理由（`completed` 或 `max-tokens`）且 next-step 队列为空时询问；监听器只能通过 `steer` 写入 next-step 表达异议，返回值不参与决策。

## 4. 步前决策

`agent/pre-step` 的决策为 `reject`，或 `enter(messages, startsRequestSeries?)`。

| 决策 | 后果 |
|---|---|
| `reject` | 该步被阻塞；轮以 `blocked` 结束；被认领消息就此结束，既不丢弃也不作为 `user/message` 重发，不产生 `user/message` |
| `enter` | 进入该步；`startsRequestSeries` 可要求开启新的请求序列 |

`request/header` 的 `startsSeries` 判定：`startsSeries = startsRequestSeries || requestSurfaceGeneration !== surfaceGeneration`，其中 `surfaceGeneration = session.surface.contentGeneration`，即已提交的替换与插件消息投影变更的计数，不同于只数位置替换的 `replaceGeneration`。首次记录 header 时原因为 `initial` 或 `resume`；header 变化记 `change`；header 未变但开启新序列记 `series`。

## 5. 工具决策

`tools/pre-execute` 的 `PreToolDecision`：

| 决策 | 之后的处理 | 是否调用工具体 |
|---|---|---|
| `allow` | 运行单调 guard；guard 拒绝则为 `Error: <reason>`；否则再查取消 | 仅未被拒绝且未取消时 |
| `deny{reason, info?}` | 直接作为拒绝，不运行 guard | 否 |
| `cancel` | 规范 `ABORTED_BEFORE_DISPATCH`，不呈现为策略拒绝 | 否 |
| `ask{reason?, displayReason?}` | 交给审批服务；仅 `allowed-once` 后运行 | 视审批结果 |

pre-execute 不支持改写输入参数，「because arguments are already logged and presented」。

`tools/post-execute` 的 `PostToolDecision`：`accept{content|value, additionalContexts?}` 或 `block{feedback, info?}`。

## 6. 审批

`ApprovalOutcome = 'allowed-once' | 'rejected' | 'cancelled' | 'unavailable'`。

审批服务 `decide` 的顺序：

| 顺序 | 条件 | 结果 |
|---|---|---|
| 1 | 请求 signal 已 abort | `cancelled` |
| 2 | 会话有效策略为 `'never'` | `rejected` |
| 3 | 派发 `approval/request` waterfall；默认 `unavailable` | answerer 的结果 |
| 3a | answerer 抛错 | `unavailable` |
| 3b | 返回非词汇值 | `unavailable` |
| 4 | 等待期间 signal abort | `cancelled`，迟到的回答被丢弃 |

`ApprovalPolicy = 'ask' | 'never'`；有效策略 = 会话投影中的覆盖，否则配置默认，否则 `'ask'`。审批要求在开放轮内，否则抛错。每次询问写成 `approval/asked` + `approval/decided` 审计对。

审批结果到工具结果的落点：

| 情况 | 模型可见文案 | `name` / `code` |
|---|---|---|
| `allowed-once` | — | 放行 |
| 无审批服务 | `ask.reason ?? 'tool "<name>" requires approval (not yet supported)'` | `ApprovalError` / `APPROVAL_UNAVAILABLE` |
| 无 `agent` | `tool "<name>" requires approval, but the call has no agent to route it through` | `ApprovalError` / `APPROVAL_UNAVAILABLE` |
| `rejected` | `the user rejected tool "<name>"` | `ApprovalError` / `APPROVAL_REJECTED` |
| `cancelled` | `approval for tool "<name>" was cancelled` | `ApprovalError` / `APPROVAL_CANCELLED` |
| `unavailable` | `tool "<name>" requires approval, but no approval channel is available` | `ApprovalError` / `APPROVAL_UNAVAILABLE` |

## 7. 重试策略

分层：循环只提供 `agent/request-error` 扩展点；策略 `retryPolicy` 归各 provider 适配器；执行归可选插件 `llm-retry`。

| 项 | 默认 | 约束 |
|---|---|---|
| `mode` | `'normal'` | `'normal' \| 'always'` |
| `maxRetries` | 5 | 非负安全整数 |
| `initialDelayMs` | 500 | 正有限数，≤ 2 147 483 647 |
| `maxDelayMs` | 10 000 | 同上；且 `initialDelayMs ≤ maxDelayMs` |
| `jitterRatio` | 0.1 | [0, 1] |
| `retryableCodes` | `EMPTY_RESPONSE`、`INVALID_TOOL_ARGUMENTS`、`RATE_LIMIT`、`SERVER`、`TIMEOUT`、`TRANSPORT` | 非空、不重复 |

`STREAM_CLOSED`、`MALFORMED_RESPONSE`、`QUOTA` 可被配置为可重试，但不在默认集合。设置表单可选的重试码候选为 `EMPTY_RESPONSE`、`INVALID_TOOL_ARGUMENTS`、`MALFORMED_RESPONSE`、`QUOTA`、`RATE_LIMIT`、`SERVER`、`STREAM_CLOSED`、`TIMEOUT`、`TRANSPORT`。

决策要点：
- 没有策略：委托 `next()`。
- `normal` 模式遇到不可重试码：委托 `next()`，压缩溢出恢复、图片卸载等监听器仍有机会处理。
- `normal` 模式已达 `maxRetries`：委托 `next()`。
- `always` 模式先让下游专门恢复运行；下游抛错只记警告。

只有以终止 finish 形式出现的失败才可能被 llm-retry 重试：适配器把选择、分派与迭代失败转成终止 `finish` chunk，`llm/stream` 中间件与结果处理的失败保持抛出。

本地退避：

```text
exponent    = min(retry - 1, 1024)
exponential = min(initialDelayMs * 2 ** exponent, maxDelayMs)
jitter      = 1 - jitterRatio + 2 * jitterRatio * random()
delay       = min(exponential * jitter, maxDelayMs)
```

默认参数下第 1 次重试的本地延迟在 [450, 550] ms，第 2 次在 [900, 1100] ms，之后指数增长直到 10 000 ms 封顶【推断】。

provider 建议的 `providerRetryAfterMs`：

| 条件 | normal | always |
|---|---|---|
| 有限且 > 0，且 ≤ `maxDelayMs` | 原样采用 | 同左 |
| 有限且 > 0，但 > `maxDelayMs` | 放弃，委托 `next()` | 改用本地退避 |
| 缺失、非有限或 ≤ 0 | 本地退避 | 本地退避 |

同一 provider + `policyKey` 的一串重试共享 `retryId`；排定的重试在可取消的等待之前持久化为 `llm/retry`。

计数：投影单元 `llmRetry`（`stateVersion` 1）的状态按 `JSON.stringify([provider, policyKey])` 分桶；`policyKey` 是策略内容的规范化 JSON，normal 为 `JSON.stringify([mode, maxRetries, sorted(retryableCodes), initialDelayMs, maxDelayMs, jitterRatio])`，always 为 `JSON.stringify([mode, initialDelayMs, maxDelayMs, jitterRatio])`，策略内容变化即换桶。`step/start` 或 `turn/end` 把状态清空为 `{}`，所以重试预算按步计算，同一步内的多次失败共享计数【推断】。

等待与取消：等待信号是 `AbortSignal.any([signal, lifetime.signal])`，融合轮信号与插件生命周期信号。等待完成才写 `llm/retry-started` 并返回 `{ kind: 'retry' }`；等待被取消则返回 `undefined`，不写 `llm/retry-started`，循环随后把失败视为终止，且因信号已中止，轮以 `aborted` 收口。日志中有 `llm/retry` 而无配对的 `llm/retry-started`，表示这次重试在等待期间被取消、插件卸载或进程中断【推断】。插件卸载时移除监听器，以 `llm-retry plugin disposed` 中止生命周期信号，并排空进行中的恢复。插件自身没有配置，`retryPolicy` 属于各 provider 配置。

失败路径的落盘：

| 情形 | 持久事件 | 是否询问 `agent/request-error` |
|---|---|---|
| 流正常结束，`finish.kind` 为 `stop` / `tool-calls` 等 | `assistant/message`（表面） | 否 |
| 流正常结束，`finish.kind === 'max-tokens'` | `assistant/message`，步返回 `max-tokens` | 否 |
| 流正常结束，`finish.kind` 为 `error` 或 `aborted` | `assistant/attempt` | 是 |
| 流迭代抛出，已取消，有可见 text/reasoning 前缀 | `assistant/message { interrupted: true }` | 否，直接抛出 |
| 流迭代抛出，已取消，无可见前缀 | `assistant/attempt` | 否 |
| 流迭代抛出，未取消 | `assistant/attempt` | 否 |
| 分派在 `start` 之前抛出 | 无 assistant 事件 | 否 |
| 取消发生在恢复 waterfall 期间 | 失败尝试已是 `assistant/attempt`，不改写 | 已询问 |

重试回到同一步的尝试循环，重新准备请求、刷新运行时上下文；不再准入用户批次，系统段只写压缩导致的重建。

`agent/request-error` 的其他监听者：`compaction-basic` 处理 `CONTEXT_WINDOW_EXCEEDED`，压缩或剪枝使表面替换代际增加且未超过 `maxOverflowRetries`（默认 1）时接管；`compaction-image-offload` 处理 `IMAGE_OFFLOAD_REQUIRED`。

## 8. 工具错误码

`tool/result` 的失败结果可携带 `error: { name, code, reason? }`。`code` 是稳定的机器路由码，属于持久化契约；`reason` 是可选的原始用户向细节，持久投影保留它，但模型可见内容不包含它。抛出值是 `HarnessError` 时取其 `{ name, code }`。模型可见文本统一带 `Error: ` 前缀。

### 8.1 `tools/src/error-codes.ts`

| 值 | 记录的 `name` | 触发条件 |
|---|---|---|
| `APPROVAL_REJECTED` | `ApprovalError` | 用户拒绝 |
| `APPROVAL_CANCELLED` | `ApprovalError` | 审批请求被取消，而调用方未取消 |
| `APPROVAL_UNAVAILABLE` | `ApprovalError` | 需要审批但没有审批服务、Agent 或通道可以作答 |
| `TOOL_CONTEXT_UNAVAILABLE` | `ToolContextUnavailableError` | 工具本体缺少所需上下文（调用 Agent、注入服务、开放轮） |
| `HOST_UNSUPPORTED` | `HostUnsupportedError` | 调用指向非本地执行主机，而工具只支持本地主机 |
| `HOST_UNAVAILABLE` | `HostUnavailableError` | 调用指向非本地主机，但没有加载执行主机注册表 |

### 8.2 `tools/src/contracts.ts` 等

| 值 | `name` | 触发条件 |
|---|---|---|
| `ABORTED` | `AbortError` | 工具体已被调用之后取消 |
| `ABORTED_BEFORE_DISPATCH` | `AbortError` | 工具体被调用之前取消 |
| `UNKNOWN_TOOL` | `ToolNotFoundError` | 名称解析不到可执行定义；被遮蔽、被限制、与 `ToolStep` 声明不一致的工具同样归此 |
| `INVALID_TOOL_OUTPUT` | `ToolOutputError` | 输出违反声明；值不是无损 JSON 也归此 |
| `INVALID_TOOL_COMPOSITION` | `ToolCompositionError` | 同一作用域内一个名称解析到多个候选，或注册表包含形成环 |
| `TOOL_REGISTRY_UNAVAILABLE` | `ToolRegistryUnavailableError` | 选定的根注册表缺失或已卸载 |
| `INVALID_ARGS` | `ToolArgsError` | 参数不符合工具 schema |
| `UNSUPPORTED_SCHEMA` | `JsonSchemaError` | schema 本身不受支持 |

`ToolBatchExecutionError` 没有 code，是调度器内部失败的包装，让所属步转入 `ToolCallRecovery`，不作为写入 `tool/result` 的身份。

### 8.3 外围插件写入的工具结果身份

| 插件 | `name` | `code` | 条件 |
|---|---|---|---|
| `guard/timeout-policy` | `ToolTimeoutError` | `TOOL_TIMEOUT` | 工具声明 `timeoutMs` 且截止时间到期 |
| `session/session-checkpoint-policy` | `AbortError` | `ABORTED_BEFORE_DISPATCH` | 顶层调用在持久化 checkpoint 之后发现信号已 abort |
| `core/tool-registry-ptc` | `AbortError` | `ABORTED` | `run_code` 程序因取消而失败 |
| `core/tool-registry-ptc` | `CodeRunFailedError` 等 | `CODE_RUN_FAILED`、`CODE_RUN_UNAVAILABLE` | 程序运行失败或运行时不可用 |

实验性钩子（`experimental/hooks-claude-code`、`hooks-codex` 的 `HOOK_DENIED` / `HOOK_BLOCKED`，以及 `auto-review`、`liveshare`、`timeline`、`claude-code-mods`）也通过 `deny.info` 写入自定义身份；它们属于外围，不在内核契约内，逐项语义此处不展开。

## 9. 取消身份的判定

未分类取消：抛出值不是 `HarnessError`，且等于 `signal.reason`，或是名为 `AbortError` 的 `Error`。此时按工具体是否已被调用赋予 `ABORTED` 或 `ABORTED_BEFORE_DISPATCH`：抛出值是没有字符串 `message` 的非 Error 对象（例如 `AgentCancelCause` 信号原因）时使用规范文案；否则保留抛出的 message。

| 身份 | 规范文案 |
|---|---|
| `ABORTED` | `Error: tool call aborted` |
| `ABORTED_BEFORE_DISPATCH` | `Error: tool call aborted before dispatch` |

`ABORTED_BEFORE_DISPATCH` 的产生位置包括：源拒绝该调用且调用方已取消（取消优先于拒绝）；prepare 开始时调用方已取消；pre-execute 返回 `cancel`；审批返回 `cancelled` 且调用方已取消；策略与 guard 之后、派发之前取消；融合信号在本体开始前已中止；批次中因 abort 未开始的调用（同时补写 `tool/call`）；checkpoint 之后信号已中止。

`ABORTED` 的产生位置包括：本体返回成功但融合信号已中止（等待本体静止后替换结果）；本体或 `tools/execute` 包装器抛出未分类取消且本体已被调用；派发后或 post-execute 后调用方取消且结果成功、本体已被调用。

工具体已抛出 `HarnessError` 或其他错误时保持原错误，即使此时已取消。

## 10. 恢复类错误码

`packages/core/session/src/repair.ts`：

| 值 | `name` | 条件 |
|---|---|---|
| `TOOL_NOT_STARTED` | `ToolNotStartedError` | assistant 请求了工具调用，但没有记录到对应的 `tool/call` |
| `TOOL_OUTCOME_UNKNOWN` | `ToolOutcomeUnknownError` | 已记录 `tool/call`，但完成结果没有持久化 |

| 维度 | `ABORTED_BEFORE_DISPATCH` / `ABORTED` | `TOOL_NOT_STARTED` / `TOOL_OUTCOME_UNKNOWN` |
|---|---|---|
| 写入者 | 工具管线与批次调度器（活动执行中） | `ToolCallRecovery.results()`：活动步抛错时由 agent-loop 补写；崩溃恢复；分叉种子 |
| 前提 | 进程仍在运行，知道取消发生在派发前还是派发后 | 只能依据日志中是否存在 `tool/call` 推断 |
| `tool/call` | 跳过的调用也补写 `tool/call` | `TOOL_OUTCOME_UNKNOWN` 的结果以 `sourceEventSeqs: [callSeq]` 引用已有 `tool/call`；`TOOL_NOT_STARTED` 不引用 |
| 消息 id | 由结果消息构造器生成 | `<cause>-tool-result-<callId>-<seq>`，`cause` 为 `interrupted` 或 `forked` |

给模型的指引：`interrupted` 的 started 文案要求结果未知时不要盲目重试，只在操作只读或幂等时重试，否则先核实外部状态或询问用户；notStarted 文案说明调用在被记录为开始之前被中断，仍需要时可以重试。

与取消的分界：协作式取消不是步失败，工具批在 abort 时自行排空已开始的调用、为跳过的调用补写 `tool/call` + `ABORTED_BEFORE_DISPATCH`，并正常返回，因此取消后的步通常不抛错，`ToolCallRecovery` 不介入。调度器内部失败不同：排空后以 `ToolBatchExecutionError` 拒绝，循环取出其 `cause`，随后由 `ToolCallRecovery` 补写。若取消与步内抛错同时发生，轮仍按信号状态分类为 `aborted`，但补写的工具结果仍是 repair 的保守结果【推断】。

`ToolCallRecovery` 观察规则：`turn/start`、`turn/end`、`step/end` 清空待配对集合；`assistant/message` 中的每个 `tool-call` 块登记；`tool/call` 记录 `callSeq`；`tool/result` 只有在 `surfaceOp === 'append'` 且 turn/step 相同时才消除登记（剪枝替换不算结果）。

判断副作用是否可能已发生：`ABORTED_BEFORE_DISPATCH`、`TOOL_NOT_STARTED` 表示未执行；`ABORTED` 表示已开始但结果被取消覆盖；`TOOL_OUTCOME_UNKNOWN` 表示未知【推断】。

## 11. 压缩相关

| 项 | 值 |
|---|---|
| 手动压缩失败分类 `ManualCompactionErrorCode` | `'busy' \| 'cancelled' \| 'changed' \| 'summary' \| 'commit' \| 'persistence'` |
| 摘要失败恢复 | `compaction/summary-error` waterfall |
| 默认阈值 | `thresholdRatio` 0.8；保留比例 `retain` 0.16 |

## 12. 其他

| 错误 | 含义 |
|---|---|
| `SessionAlreadyOwnedError` | 会话写句柄已被占用 |
| `SESSION_NOT_FOUND` / `SESSION_NOT_LIVE` / `SESSION_ALREADY_EXISTS` / `INVALID_BOUNDARY` | 分叉被拒绝的四种码 |
| `SESSION_REFERENCE_INVALID_CONFIG` / `SESSION_REFERENCE_INVALID_REFERENCE` / `SESSION_REFERENCE_SELF_REFERENCE` / `SESSION_REFERENCE_TOO_MANY` / `SESSION_REFERENCE_READ_FAILED` / `SESSION_REFERENCE_BUDGET_EXCEEDED` / `SESSION_REFERENCE_CANCELLED` | session-reference 的错误码 |
| `LATEST_REMINDER_INVALID_CONFIG` | latest-reminder 的时区配置无效 |
| `scope parent link would form a cycle` | 作用域父链成环 |
| `an agent factory is already registered` | `setFactory` 时已有工厂 |
| `no agent factory registered (load an agent-loop plugin)` | 没有工厂时创建或恢复 |
| `next() called multiple times` | waterfall 监听器重复调用同一个 `next` |
| `INACTIVE_EFFECT` | 在已释放的 fiber 上注册 |
| `session event "image/offload" requires a message projection; …` | 含消息投影事件但未加载解释器 |
