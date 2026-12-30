# 流式、重试与中止

上一篇停在请求被冻结的那一刻。这一步已经有了模型、工具、系统段和一份从表面派生出来的历史，全部冻结，只等发出去。

从这里开始，驱动器面对的不再是自己进程里的确定性逻辑，而是一次远程调用。模型的回答不是一次性返回的，而是一段一段流过来的；网络会抖，供应商会限流，输出会在中途断开。用户也可能在任何一个时刻按下停止。「修登录超时」的中段就遇到了前者：某一步的流式调用因为网络抖动失败，随后重试成功。

朴素的做法有两种，各有各的坏处。

一种是每收到一个 chunk 就往日志里写一条。一次长回答可能有成百上千个 chunk，日志会迅速膨胀；而且一次半路失败的流，会在日志里留下一串没有结论的碎片，事后既难判断它算不算模型说过的话，也难判断它有没有进入过模型历史。

另一种是只在成功时落盘，失败就当没发生。这样日志是干净了，但排障时没人能回答「那次失败到底收到了什么」「重试之前等了多久」「用户看到的那半截文字去哪了」。

卷一已经立下了一条分界：失败的中间态要进日志，但不能污染表面。这一篇看驱动器怎样在流式、重试与取消三种压力下守住这条分界。

---

## 一、一次尝试在进程里的样子

开头那两种朴素做法，一个把每个 chunk 都写进日志，一个把失败的流整个丢掉。要同时避开这两种坏处，就得在尝试进行当中把流留在进程里，等到结束时再决定它以什么身份落盘。一次模型尝试在进程内由 `AssistantStreamAttempt` 承载，它就是这个「先留在进程里」的地方。它同时维护两样东西，对应结束时的两种需要：一个 `AssistantStreamAccumulator`，把流压成紧凑的持久 stream，供事后审计；一个 `BlockAssembler`，把流组装成内容块，供模型历史使用。

每次尝试有一个 `attemptId = "<sessionId>:<attempt>"`，其中 `attempt` 是附着会话本地的计数。

界面不能等到尝试结束才显示文字，所以尝试进行当中，它还通过 `agent/assistant-stream` 向外发布活帧，三种：`start | chunk | end`。`start()` 发出 `start` 帧，带上 turn 与 step。每收到一个 chunk，`push(chunk)` 先以 `{ time: Date.now(), chunk }` 推进累加器，生成带时间的快照，把同一份交给组装器，然后发出 `chunk` 帧，`index` 在本次尝试内从 0 递增。尝试结束时，发出 `end` 帧。

活帧上的 `revision` 在一个附着 Agent 的生命周期内单调递增，替换之后从 1 重新开始。`chunk.time` 是安全整数时间戳，持久化的内嵌 stream 复用的就是它。`end.outcome` 只有两种：`{ kind: 'committed', eventType: 'assistant/message' | 'assistant/attempt', seq }`，或者 `{ kind: 'abandoned' }`。

这里要纠正一处容易误导的说法。仓库里的 README 写过「仅在匹配的持久 assistant-frame 结算之后发出各个 chunk」，又写过最终组装或消息追加失败时「以 aborted 结算」。源码不是这样：`push` 在收到 chunk 时**立即**发出 `chunk` 帧，并不等到结算；而没有持久结算时的终态是 `abandoned`，不存在 `aborted` 这种终态。以源码与测试为准。

尝试对象还提供 `blocks()`、`interruptedBlocks()`、`usage`、`finish`、`replayState`。流本身若没有给出终止原因，`finish` 默认为 stop。

### chunk 不单独写日志

驱动器与流尝试的实现里，没有任何逐 chunk 的 `session.append`。chunk 只进入累加器、组装器和活帧。测试断言日志中不存在 `assistant/chunk` 这种类型；同时断言，把最终消息内嵌的 `stream` 展开之后，得到的 chunk 与当时的活 `chunk` 帧严格相等。

于是活帧与日志各司其职：活帧承担低延迟的界面展示，日志只在尝试结束时收下整段紧凑的 stream（这是设计解读）。

---

## 二、结算：先落盘，再宣告

尝试结束时有两个出口：`settle` 与 `abandon`。

```ts
settle(eventType, append) {
  try { seq = append() }
  catch (e) { abandon(); throw e }
  terminal = true
  emit end { outcome: { kind: 'committed', eventType, seq } }
}
abandon() {
  terminal = true
  emit end { outcome: { kind: 'abandoned' } }
}
```

顺序是硬的：**committed 的 `end` 帧只在持久事件追加成功之后发出。** 追加被拒绝，就发出 `abandoned`。测试分别固化了这两种情形：committed 的 `end` 到达时，日志最后一条正是 `assistant/message`；追加被拒时，结局是 `abandoned`，日志里没有 `assistant/message`。这样，观察者可以把 committed 的 `end` 当作一个持久锚点，而不会看到「流已提交、日志里却没有」的错觉。

每次已经发出 `start` 的尝试，恰好有一个终态活帧：committed 或 abandoned。

### 两种落盘结果

| 事件 | 载荷 | 是否进表面 | 用途 |
|---|---|---|---|
| `assistant/message` | `{ turn, step, message, stream, usage?, interrupted? }` | 是（`append`） | 派生历史使用；`usage` 与输出同行；中断前缀带 `interrupted: true` |
| `assistant/attempt` | `{ turn, step, stream }` | 否 | 保留到达结算的失败、重试、取消、流错误尝试，不添加模型历史 |

`stream` 是「精确的带时间模型 stream，压缩时不合并 delta 边界」。还有一条边界要记住：如果进程在结算之前硬中断，就不会留下持久的 attempt stream。

---

## 三、一次尝试的生命周期

把 `step()` 里一次尝试的路径按源码顺序写下来：

```text
live = new AssistantStreamAttempt(...)
stream = preparedCall?.stream(request) ?? llm.stream(request)
throwIfAborted
live.start(); started = true
for await chunk of stream: throwIfAborted; live.push(chunk)
throwIfAborted

流抛出:
  !started → 直接抛出（没有任何帧）
  signal.aborted:
     interruptedBlocks 非空 → settle assistant/message { interrupted: true, usage?, stream }
     否则                   → settle assistant/attempt { turn, step, stream }
  未取消                     → settle assistant/attempt
  结算本身抛错 → AggregateError([error, settlementError])
  重新抛出原错误

流正常结束:
  finish 为 error 或 aborted:
     settle assistant/attempt
     action = 询问 agent/request-error { turn, step, provider, failure, retryPolicy, signal }
              缺省为 undefined
     throwIfAborted
     action 不是 retry → 抛出 LlmError.fromFailure(failure)
     否则 continue（同一步的下一次尝试）
  否则:
     settle assistant/message { message(blocks), usage?, stream }
     max-tokens → 返回 max-tokens；没有 tool-call → 返回 completed；否则执行工具
  catch: 若 live 尚未结束 → live.abandon()
```

这份路径走完，还有几处边界要补上。经 `preparedCall` 发出的流，同样经过 `llm/stream` 这一层，所以两条发出路径在中间环节面前没有区别。若分派在 `start` 之前就抛出，这次尝试还没有对外露面，就不发出任何帧，日志里也没有 assistant 事件。若最终块组装失败，已经 `start` 的尝试以 `abandoned` 结束，日志里没有 assistant 事件，这一轮以 `error` 结束。取消能多快被流看到，取决于检查点的密度：流的消费循环在每个 chunk 之前检查信号，流结束之后再检查一次。

### 中断时保留什么：`interruptedBlocks()`

组装器对它的说明是：组装一段被中断的流可以安全定稿的前缀——已闭合和未闭合的 text / reasoning 块中内容非空白的部分，按流中顺序排列。工具调用被省略，因为中断发生在派发之前，保留一个工具调用就需要凭空造一个结果。未闭合的未知块也省略。

所以取消发生在流式中途时，有两种落法：若前缀里还有可见的 text / reasoning，就写成带 `interrupted: true` 的 `assistant/message`，让下一轮模型看到的内容与用户已经看到的一致；若只剩下半截工具调用或空白内容，就写成不进表面的 `assistant/attempt`。事件顺序由测试固化：`assistant/message` 在 `step/end` 之前，`step/end` 在 `turn/end` 之前。

### 两类失败的分流

失败不一定都走重试。同样是一次没成功的调用，它抵达循环的方式不同，后面能走的路也不同。

一类是**以终止 finish 出现的失败**：适配器在选择、分派与迭代中遇到的失败，会被 `llm.stream` 转成终止的 `finish` chunk（`kind: 'error' | 'aborted'`）。流是「正常结束」的，只是结束原因说失败了，循环因此还能从容地结算、再去问要不要重试。只有这类失败会进入 `agent/request-error`，也只有这类失败可能被重试。

另一类是**抛出的失败**：`llm/stream` 中间环节、结果处理等失败保持抛出，走上面的 catch 分支，结算为 `assistant/attempt`（若是取消且有可见前缀，则为 interrupted 的 message），然后直接让这一轮结束，**不**询问 `agent/request-error`。`agent/request` 中间环节抛错同样不触发恢复。

---

## 四、重试：循环只开口子，策略在别处

驱动循环本身**不实现**退避，也不记重试次数。它只在失败尝试结算为 `assistant/attempt` 之后，询问一次 `agent/request-error`，缺省结果是 `undefined`，即终止。返回值只有 `{ kind: 'retry' }` 或 `undefined`。

这是一个有意的分层：

| 层 | 拥有者 | 职责 |
|---|---|---|
| 扩展点 `agent/request-error` | 驱动循环 | 结算失败尝试后询问；缺省终止 |
| 策略 `retryPolicy` | 各 provider 适配器的注册 | 随失败请求的适配器注册一起被捕获 |
| 执行者 `llm-retry` | 可选插件 | 按策略决定是否退避，并返回 `{ kind: 'retry' }` |

询问的载荷是 `{ agent, turn, step, provider, failure, retryPolicy, signal }`。`retryPolicy` 是「服务于这次失败请求的适配器注册的策略」；若没有最终适配器服务该请求，它为 `undefined`，`llm-retry` 直接把决定交给后面的处理者。

`llm-retry` 自身没有任何配置：「策略执行者没有配置；provider 拥有 `retryPolicy`。」若在它的配置里写了 `retryPolicy`，会直接报错，提示策略属于各 provider 的配置；其他未知键也报错。

若询问返回了 `retry`，循环 `continue` 回到同一步的尝试环顶：重新 `prepareRequest`，重新刷新运行时上下文，按需写系统段重建，但不再准入用户批次，并新建一个 `AssistantStreamAttempt`（新的 `attemptId`）。重试保留同一个 turn 与 step，请求头理由也不会因此多出新的记录。

还有三处容易被忽略的细节。恢复处理者返回 `retry` 之后，循环仍然执行 `signal.throwIfAborted()`：**取消优先于重试**。恢复处理者自身抛错：不重试，这一轮以 `error` 结束。重试成功后，最终消息只内嵌它自己的 stream；失败尝试的 stream 留在它自己的 `assistant/attempt` 里。失败尝试的部分输出不会进入任何一次重试的模型上下文。

「修登录超时」中段的那次抖动，日志里因此是这样的：第一次尝试结算为 `assistant/attempt`；若策略决定重试，在等待之前写下一条 `llm/retry`，等待结束后写下 `llm/retry-started`；第二次尝试成功，结算为 `assistant/message` 并进入表面。两次尝试的 `end` 帧依次指向 `assistant/attempt` 与 `assistant/message`，`revision` 跨尝试连续。事后审计能看到抖动发生过，模型下一次请求只看到成功的那一份。

---

## 五、`llm-retry` 的策略与退避

### 两个事件

重试要等一段时间，而等待期间进程可能崩、用户可能取消。若只在重试真正开始时记一笔，等待中途断掉的那次重试就什么痕迹也没有。`llm-retry` 因此把一次重试拆成两个时刻来记，写入两个事件，都不进表面，也不产生模型消息：`llm/retry` 记录一次已调度的、按 provider 路由的重试，写在等待**之前**；`llm/retry-started` 在等待成功之后、下一次请求尝试开始之前写入。两者为什么要分开，到本节末尾讲等待与取消时会看得更清楚。

`llm/retry` 的载荷：

| 字段 | `normal` | `always` | 含义 |
|---|---|---|---|
| `retryId` | ✓ | ✓ | 同一 provider 与 `policyKey` 的一串重试共享的 id |
| `turn`, `step` | ✓ | ✓ | 失败尝试所在的轮与步 |
| `provider` | ✓ | ✓ | 失败请求的 provider |
| `mode` | `'normal'` | `'always'` | 策略模式 |
| `policyKey` | ✓ | ✓ | 策略内容的规范化 JSON，用于计数分桶 |
| `retry` | ✓ | ✓ | 本次是第几次重试（从 1 起） |
| `maxRetries` | ✓ | — | `normal` 模式的上限 |
| `delayMs` | ✓ | ✓ | 实际等待的毫秒数 |
| `failure` | ✓ | ✓ | `LlmFailure` 原样 |

`llm/retry-started` 的载荷是 `{ retryId, turn, step, retry }`。

`LlmFailure` 本身包含 `message`、`code`、可选的 `status`、`providerRetryAfterMs`、`requestId`，以及在 `IMAGE_OFFLOAD_REQUIRED` 时的 `offloadImages`。

### 默认策略

| 项 | 默认 | 约束 |
|---|---|---|
| `mode` | 省略配置时为 `'normal'` | `'normal'` 或 `'always'` |
| `maxRetries` | 5 | 非负安全整数 |
| `initialDelayMs` | 500 | 正有限数，不超过 `MAX_TIMER_DELAY_MS`（2 147 483 647） |
| `maxDelayMs` | 10 000 | 同上；且 `initialDelayMs ≤ maxDelayMs` |
| `jitterRatio` | 0.1 | 在 [0, 1] 之间 |
| `retryableCodes` | `EMPTY_RESPONSE`、`INVALID_TOOL_ARGUMENTS`、`RATE_LIMIT`、`SERVER`、`TIMEOUT`、`TRANSPORT` | 非空、元素为非空字符串、不重复 |

设置界面上可供选择的重试码候选还包括 `MALFORMED_RESPONSE`、`QUOTA`、`STREAM_CLOSED`。这三个可以配置为可重试，但**不在默认集合里**；一次干净的部分 EOF 会被归为默认不可重试的 `STREAM_CLOSED`。

`always` 模式的含义是：对每一次模型请求失败都重试，直到成功、取消或销毁。它忽略 `maxRetries` 与 `retryableCodes`，但仍然拒绝未知键。

### 决策流程

失败抵达 `llm-retry` 时，它要依次回答几个问题：这次失败归我管吗？现在还允许重试吗？有没有别的恢复处理者更该接手？预算还剩吗？下面的流程按这个顺序排：

```text
policy 为 undefined                          → 交给后续处理者
等待投影注册
信号已 abort，或插件已卸载，或生命周期已 abort → 返回 undefined
mode 为 always:
    先询问后续处理者
    融合信号已 abort                           → 返回 undefined
    后续处理者抛错                             → 记警告，继续
    后续处理者返回 retry                       → 采用它
    否则继续本地的 always 重试
mode 为 normal 且 code 不在 retryableCodes    → 交给后续处理者
previousRetry = 投影中 [provider, policyKey] 的 retry（没有则为 0）
normal 且 previousRetry ≥ maxRetries          → 交给后续处理者
retry = previousRetry + 1
retryId = 上一次的 retryId ?? 新 UUID
计算延迟
进入退避等待
```

`always` 模式先让后续的专门恢复处理者运行，只有它们不接手时才自己兜底重试；后续处理者抛错不会让 `always` 放弃。`normal` 模式遇到不可重试的码时直接交出决定，因此其他挂在同一个扩展点上的恢复处理者仍有机会接手。策略按失败请求的 provider 选取；下一步换了 provider，就使用新的计数桶。

### 退避公式

本地退避 `localDelay(config, retry, random)`：

```ts
exponent    = min(retry - 1, 1024)
exponential = min(initialDelayMs * 2 ** exponent, maxDelayMs)
jitter      = 1 - jitterRatio + 2 * jitterRatio * random()     // random ∈ [0, 1]
delay       = min(exponential * jitter, maxDelayMs)
```

抖动是一个围绕 1 的对称乘子，范围是 `[1 - jitterRatio, 1 + jitterRatio]`，结果再以 `maxDelayMs` 封顶。`random = 0` 且 `jitterRatio = 1` 时，延迟为 0。代入默认值，第一次重试的本地延迟落在 [450, 550] ms，第二次落在 [900, 1100] ms，之后指数增长直到 10 000 ms 封顶（这是由公式代入得出的）。

若供应商给出了建议等待时间 `providerRetryAfterMs`：

| 条件 | `normal` | `always` |
|---|---|---|
| 有限且大于 0，且不超过 `maxDelayMs` | 原样采用 | 原样采用 |
| 有限且大于 0，但超过 `maxDelayMs` | **放弃**，交给后续处理者 | 改用本地退避 |
| 缺失、非有限或不大于 0 | 本地退避 | 本地退避 |

采用供应商建议时不加抖动（从代码路径直接赋值推出）。各 provider 适配器如何把 HTTP 状态或传输错误映射成 `LlmFailure.code` 与 `providerRetryAfterMs`，我没有逐一核对，不作断言。

### 计数从日志投影而来

重试计数不放在内存里，而是一个投影 `llmRetry`（`stateVersion: 1`），状态为 `Record<string, { retry: number; retryId: string }>`。键是 `JSON.stringify([provider, policyKey])`。`policyKey` 在 `normal` 下是 `JSON.stringify([mode, maxRetries, sorted(retryableCodes), initialDelayMs, maxDelayMs, jitterRatio])`，在 `always` 下是 `JSON.stringify([mode, initialDelayMs, maxDelayMs, jitterRatio])`——策略内容一变，就换一个桶。

折叠规则：遇到 `step/start` 或 `turn/end` 清空；非 `llm/retry` 事件不变；同一 `retry` 与 `retryId` 重复应用保持不变。

由此可以推出：重试预算按**步**计算，同一步内的多次失败共享计数，新的一步开始即重置；恢复或分叉之后重放日志，会重建出同一个计数，因为计数完全由 `llm/retry` 事件折叠而来。

### 等待、取消与卸载

等待这段时间里，有两个来源都可能要求停下：用户取消了这一轮，或者 `llm-retry` 插件自己被卸载了。所以等待一开始，就用 `AbortSignal.any([signal, lifetime.signal])` 把轮信号与插件生命周期信号融合，任何一个 abort 都能叫醒它。

接着是前面埋下的那两个事件的先后：**先**写入 `llm/retry`，再等待。每一次已调度的重试，都在它可取消的等待之前持久化。

然后进入可取消等待：信号已 abort 则立即返回失败；否则设定时器，abort 时清掉定时器并返回失败。

等待若完成，写入 `llm/retry-started`，返回 `{ kind: 'retry' }`。等待若被取消，返回 `undefined`，**不写** `llm/retry-started`；循环随后把这次失败视为终止，又因为信号已经 abort，这一轮以 `aborted` 收口。

所以，日志里若出现一条 `llm/retry` 而没有配对的 `llm/retry-started`，意味着这次重试在等待期间被取消、插件被卸载，或进程被中断（这是推断）。先持久化调度再等待的好处是：崩溃若发生在退避期间，日志仍能说明「曾经计划过一次重试」，而不是留下一段无法解释的空窗。

插件卸载时，移除询问处理，abort 自己的生命周期信号，并等待所有进行中的恢复结束。

### 同一个扩展点上的其他恢复

`agent/request-error` 上不只 `llm-retry` 一个处理者：

| 处理者 | 处理的失败 | 重试条件 | 是否写 `llm/retry` |
|---|---|---|---|
| `compaction-basic` | `CONTEXT_WINDOW_EXCEEDED` | 压缩或剪枝使表面替换代数增加，且未超过 `maxOverflowRetries`（默认 1） | 否 |
| `compaction-image-offload` | `IMAGE_OFFLOAD_REQUIRED` 且带 `offloadImages` | 记录 `image/offload` 后返回 retry | 否 |

后者的注释说得很直白：这是一次持久的表面修复，不是供应商重试；它不消耗重试预算，也不写重试事件。这两个码都不在 `llm-retry` 默认的可重试集合里，`normal` 模式下 `llm-retry` 会把它们交给后续处理者。谁先看到失败取决于处理者的先后；默认组合里的实际注册顺序，我没有核实。这些恢复怎样压缩、怎样卸载图片，是卷四的事；这里只需要知道，它们和普通重试一样，回到的是同一步的尝试环。

---

## 六、失败路径一览：写 attempt 还是写 message

| 情形 | 持久事件 | 是否询问 `agent/request-error` |
|---|---|---|
| 流正常结束，结束原因为 stop、tool-calls 等 | `assistant/message`（进表面） | 否 |
| 流正常结束，结束原因为 `max-tokens` | `assistant/message`，步返回 `max-tokens` | 否 |
| 流正常结束，结束原因为 `error` 或 `aborted` | `assistant/attempt`，然后询问恢复 | 是 |
| 流迭代抛出，信号已 abort，有可见 text/reasoning 前缀 | `assistant/message { interrupted: true }` | 否，直接抛出 |
| 流迭代抛出，信号已 abort，无可见前缀 | `assistant/attempt` | 否 |
| 流迭代抛出，未取消 | `assistant/attempt` | 否 |
| 分派在 `start` 之前抛出 | 无 assistant 事件 | 否 |
| 取消发生在恢复询问期间 | 失败尝试已经是 `assistant/attempt`，不改写 | 已询问 |

---

## 七、中止：一条信号，多处检查

取消不是一个没有出处的异常，而是沿一条信号传播的请求。

### 唯一入口

公开入口只有 `Agent.cancel(cause, options?)`。它的契约是：清除排队与引导中的工作——除非 `keepInbox`——并中止活动中的轮或轮间任务。对同一次活动，**第一个原因获胜**。没有活动时，取消是空操作，也不会为之后的工作预置取消。队列写入失败时，仍然中止活动，并把错误抛给调用方。

```ts
cancel(cause, options = {}) {
  try {
    if (!options.keepInbox) this.inbox.clear()
  } finally {
    // 队列持久化不能阻止已接纳工作被取消
    if (this.phase.kind !== 'idle') {
      if (!options.keepInbox) this.phase.wakeRequested = false
      this.phase.abort.abort(cause)
    }
  }
}
```

从这段代码能读出三件事。空闲时只清队列，不 abort，也不为后续工作预置取消。`AbortController.abort` 对已经 abort 的信号是空操作，所以后来的取消，包括销毁，都不会改写原因——这正是「第一个原因获胜」。`keepInbox` 保留排队与引导输入：活动的轮仍被中止，但未开始与待处理的工作留给之后的轮，也不写带 `'canceled'` 的收件箱 splice。

生命周期销毁本身就是一次原因为 `disposed` 的取消，随后等待静止。`lifetimeSignal` 是创建时的生命周期信号，由调用方信号与工厂关闭共同 abort；它只在 `wakeDriver` 开头被检查，已 abort 就不再启动驱动器。**驱动一轮所用的信号不是它**，而是每次进入 `running` 时新建的 `phase.abort`。

### 信号的持有与更换

| 相位 | 持有的信号 |
|---|---|
| `idle` | 无 |
| `maintenance` | 维护任务自己的 `abort` |
| `running` | 驱动器的 `abort` |

进入 `running` 时新建控制器。同一个驱动器里连续的多个轮共享同一个信号，直到某个轮正常结束、且收件箱仍有待处理输入：这时轮末尾换上新的 `AbortController`，并清空 `wakeRequested`、把 `step` 归零。所以一个已经 abort 的信号不会跨到下一轮。内核也没有步级的取消信号：任何 abort 都会让轮循环退出到轮级的 catch，并以 `aborted` 结束整个轮。

### 传播链

```text
Agent.cancel(cause)
  └─ phase.abort.abort(cause)
       └─ signal = phase.abort.signal              （本驱动器的轮信号）
            ├─ turn()：各边界 throwIfAborted
            ├─ 步前闸门：系统段装配携带 signal；前后复查；决策输入带 signal
            ├─ step()：入口复查；prepareRequest 携带 signal；刷新上下文携带 signal
            ├─ buildRequest：request.signal = signal
            ├─ 流式循环：每个 chunk 之前 throwIfAborted
            ├─ agent/request-error：询问输入带 signal，返回后再 throwIfAborted
            ├─ 工具批：批次 signal → 每个调用的 signal
            └─ agent/turn-stopping：询问输入带 signal，返回后再 throwIfAborted
```

这棵树上的分支，其实只有两种传播方式，语义不同。一种是**协作式检查点**：循环自己在边界上调用 `throwIfAborted()`。abort 不会打断一个正在 `await` 的 Promise，只有到达检查点才生效。另一种是**向下传递信号对象**：模型请求、步前装配、工具批都拿到同一个信号，由适配器、系统提示词提供者或工具自行响应。适配器在信号 abort 后是抛出，还是产出 `finish { kind: 'aborted' }`，取决于具体适配器，我没有逐一核对；两条路径在循环里的结算，前面的表已经列出。

轮出错时以 `aborted` 还是 `error` 收口，上一篇已经讲过：只看信号是否已 abort，不看抛出的错误是什么。

---

## 八、取消到达的位置，决定日志留下什么

| 取消到达时的位置 | 日志结果 |
|---|---|
| `turn/start` 之后、首次 `step/start` 之前（步前决策期间） | 没有 `step/start`；已认领输入按收件箱规则处理；`turn/end { aborted }` |
| `step/start` 之后、模型分派之前 | 空步骤：`step/end` 由 `finally` 写出；`turn/end { aborted }` |
| 流式中，已有可见 text/reasoning 前缀 | `assistant/message { interrupted: true, usage?, stream }`，内容为 `interruptedBlocks()`；随后 `step/end`、`turn/end` |
| 流式中，只有半截 tool-call 或空白内容 | `assistant/attempt { turn, step, stream }`（不进表面） |
| `agent/request-error` 恢复期间（例如退避等待中） | 失败的流已结算为 `assistant/attempt`；取消后不会把失败流的前缀改写成 message |
| `assistant/message` 已写入且含 tool-call，工具尚未开始 | 工具批为每个调用写 `tool/call` 与合成的 `tool/result`，`error: { name: 'AbortError', code: 'ABORTED_BEFORE_DISPATCH' }` |
| 工具本体运行中 | 等待已开始的本体静止；成功结果改写为 `ABORTED`；未开始的调用补 `ABORTED_BEFORE_DISPATCH` |
| `agent/turn-stopping` 期间 | 不再运行后续步骤；`turn/end { aborted }` |

工具批里的细节属于卷三，这里只需要看到：取消不会留下有调用、没结果的悬空记录。

### 收件箱在取消时的去向

已认领但步骤尚未开启的输入：

| 情形 | 去向 |
|---|---|
| `cancel()` 不带 `keepInbox` | `clear()` 已丢弃排队项并置 `claimDiscarded`，`returnClaims` 不归还——有意丢弃 |
| `cancel({ keepInbox: true })` | 未清空，归还到 `next-turn` 头部，不唤醒 |
| 非取消的失败（如步前决策抛错） | 未清空，归还到 `next-turn` 头部 |
| 进程崩溃 | 日志中 `turn/end { interrupted }` 把认领转入 `interrupted`，恢复时 `restoreInterrupted` 归还 |

abort 窗口内到达的唤醒型输入，如上一篇所说，被改投 `next-turn` 并闩锁，收敛后重放；原因是 `disposed` 时不闩锁。

### 取消与失败补写的分界

协作式取消不是步失败。工具批在 abort 时自行排空已开始的调用，为跳过的调用补写 `tool/call` 与 `ABORTED_BEFORE_DISPATCH` 结果，并正常返回，所以取消后的步通常不抛错，上一篇讲的 `ToolCallRecovery` 不介入。调度器内部失败则不同：排空之后以批次执行错误拒绝，循环取出其 `cause`，再由 `ToolCallRecovery` 补写 `TOOL_NOT_STARTED` 或 `TOOL_OUTCOME_UNKNOWN`。

若取消与步内抛错同时发生，这一轮仍按信号状态分类为 `aborted`，但补写的工具结果仍是恢复补写器的保守结果（这是由「分类只看信号」与 catch 中无条件补写共同推出的）。两种结果对模型的含义不同：`ABORTED_BEFORE_DISPATCH` 表示确定没有执行；`TOOL_OUTCOME_UNKNOWN` 表示可能已经产生了副作用。

---

## 九、卷二收束

把三篇放在一起，驱动器的时间骨架是：

1. 唤醒——可能先经过维护相位——然后 `turn/start`，写在认领之前。
2. 步前闸门：认领收件箱，捕获模型、工具与系统段装配，作出 `reject` 或 `enter` 决策。
3. 放行后写 `step/start`，认领落定；准备请求，越过零提交边界后准入系统段与用户消息，按规则记录请求头，派生并冻结请求。
4. 一次或多次流式尝试：失败结算为 `assistant/attempt` 并可能重试；成功结算为 `assistant/message`。
5. 若助手消息请求了工具，进入工具批；结果回来后，若仍欠下工作或 `next-step` 有输入，再走一次步前闸门。
6. 不再欠下工作时询问 `agent/turn-stopping`，然后 `turn/end` 带上理由；收件箱若还有待处理输入，换新信号开下一轮，否则回到空闲。

日志仍然只追加，表面仍然只投影。到这里，模型做的还主要是「说话」。可「修登录超时」的第一步就不止于说话：它在同一条消息里要求了两个工具，后来还要写文件，而写文件要先等用户点头。

下一卷，行动的秩序：模型动手时，并发的调用怎样排队与回写，权限与中断怎样收束，错误怎样留下可以核对的形状。
