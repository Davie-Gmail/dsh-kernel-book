# 压缩与图片卸载

「修登录超时」的后半段，模型在读、改、测之间来回走了很多轮。每一轮都往日志里追加事件，其中进入表面的那些，会在下一次请求时被派生成模型历史。历史越长，离模型窗口的边缘越近。

卷一在讲可变 `messages[]` 时已经见过这个处境的朴素解法：把列表前半段删掉，或者换成一段摘要。删掉是不可逆的，摘要之前用户原话是什么、工具到底返回了什么，从此没人能回答。而 DSH 的日志只追加，根本不允许删。

卷一也在讲表面时留下了一个伏笔：`surfaceOp` 除了 `append`，还有 `replace`——用本条新事件替换当前表面上的一段节点，被替换的节点没有从日志删除，只是被阴影盖住，不再参与模型视野。当时只说了一句：不删真相，却能重塑视角。现在，这个伏笔要真正派上用场。

---

## 一、压缩不是循环主干的一部分

在动手解决窗口不够之前，先交代一个位置问题：压缩是谁做的？仓库文档把压缩描述为一项可选能力，不属于 agent loop 主干。它由几个包分工：

| 包 | 职责 |
|---|---|
| `compaction` | `CompactionEngine` 抽象服务、`compaction/*` 事件声明、检查点来源、工具配对平衡 |
| `compaction-basic` | 阈值与保留策略、范围选择、事务顺序、摘要调用、自动触发 |
| `compaction-tool-result-pruner` | 无模型的工具结果剪枝（`ctx.toolResultPruner`） |
| `compaction-image-offload` | `image/offload` 投影与最旧图片省略 |
| `command-compact` | 手动 `/compact`，调用 `ctx.compaction.compactNow` |

`CompactionEngine` 有三个动词：`compactIfNeeded(agent, trigger, signal)`，`trigger` 为 `'pressure' | 'context-overflow'`；`compactNow(agent, signal)`，在空闲会话上强制一次有效缩减；`compactRegion(...)`，压缩显式指定、两端平衡、不含开头系统消息的范围。

这件事放在内核之外，并不意味着它可以随意改日志。恰恰相反：它能做的一切，都必须经由卷一立下的 `append` 与表面替换规则。外围能力再自由，落进日志的方式仍受内核约束。

---

## 二、什么时候该压缩：窗口满了再压就晚了

假设「修登录超时」后半段，某一步的步前，表面派生出的历史已经占了窗口的大半。再往下走几步，下一次请求就会被供应商以超出上下文拒绝。压缩要在这一刻之前发生，可「之前」是多早？

最直觉的触发条件是「用量超过窗口的某个比例」。`compaction-basic` 确实有这样一个比例，默认 `thresholdRatio = 0.8`，取值范围 (0, 1]。但真正的阈值不是窗口乘 0.8 这么简单。

原因有两个。第一，输出 token 与提示词共用同一个窗口，要给模型的回复留出位置。第二，压缩本身要调用一次模型生成摘要，摘要也要占地方；如果等到窗口几乎满了才压缩，摘要请求自己就可能装不下。

所以阈值的计算是（`resolveCompactSpec(policy, contextWindow, reservedCompletionTokens)`）：

```text
messageBudgetTokens  = contextWindow - reservedCompletionTokens
pressureBudgetTokens = messageBudgetTokens - headroomTokens
thresholdTokens      = floor(min(contextWindow * thresholdRatio, pressureBudgetTokens))
retainTokens         = policy.retainTokens ?? floor(messageBudgetTokens * retainRatio)
要求 retainTokens < thresholdTokens，否则 TargetPressureConfigError
```

其中 `reservedCompletionTokens = header.config.maxTokens ?? info.defaultMaxTokens ?? 0`。相关默认值：

| 配置 | 默认 | 约束 |
|---|---|---|
| `thresholdRatio` | `0.8` | (0, 1] |
| `retainRatio` | `0.16` | (0, 1]；必须小于解析后的 `thresholdRatio` |
| `retainTokens` | 无（用比例） | 非负整数；与 `retainRatio` 互斥 |
| `headroomTokens` | `65_536` | 非负整数 |
| `maxTokens`（摘要输出上限） | 等于 `headroomTokens` | 正整数 |
| `compactionRetries` | `1` | 非负整数 |
| `maxOverflowRetries` | `1` | 非负整数 |
| `auto` | `true` | 布尔 |
| `summarizationProvider` / `summarizationModel` | `''` | 必须同为空或同为非空 |

`modelPolicies` 可以按精确的 `provider` / `model` 覆盖上述策略字段，同一路由重复出现时报错；未知配置键在加载时报错。`messageBudgetTokens <= 0` 或 `pressureBudgetTokens <= 0` 抛 `TargetPressureConfigError`；路由模型没有上下文容量信息时同样抛出，提示为该适配器模型配置 `contextWindow`。

【推断】举一个例子：窗口 128 000、保留输出 8 000、默认 headroom 65 536 时，`messageBudget = 120 000`，`pressureBudget = 54 464`，`threshold = min(102 400, 54 464) = 54 464`，`retain = floor(120 000 × 0.16) = 19 200`。在这样大的 headroom 下，实际阈值由 headroom 决定，而不是 0.8 这个比例。所以说「阈值约 0.8」时，要记得它是上限之一，真正生效的是几个上限中最小的那个。

`retainRatio` 默认 0.16，回答的是另一个问题：压缩之后，尾部保留多少最近的历史不进摘要。压得太狠，模型会丢掉刚刚发生的细节；留得太多，压缩腾不出多少空间。

---

## 三、在哪里检查：步前，以及请求失败时

压缩要发生在两次模型请求之间，而且不能撕开正在飞的请求。卷二讲过，每一步发请求之前都要经过步前闸门。自动压缩（仅当 `auto` 为真时启用）正是挂在步前：

1. 信号已 abort → 不做压缩，直接放行。
2. 若所选的 provider/model 与最近持久化的路由不同，以**目标路由**的请求头做压力压缩。失败时，若信号已取消则抛出取消；否则抛 `LlmError(..., 'MODEL_SWITCH_COMPACTION_FAILED')`：「Cannot switch to …: context compaction failed … The previous request model is preserved; retry or select a model with a larger context window.」此时已认领的输入仍可恢复，「a failure returns it to the queue instead of losing it behind `step/start`」。切换时，之前的 reasoning effort 不沿用；之前的输出上限仅在调用方显式设置时沿用。
3. 否则执行 `compactIfNeeded(agent, 'pressure', signal)`。失败时，`TargetPressureConfigError` 对同一目标只警告一次；其他失败记录 `step compaction failed: …; continuing the turn`，该轮继续。

仓内文档说压力压缩「也在 `agent/request` 按已改变的目标执行」，但源码里 `compaction-basic` 没有注册 `agent/request` 监听，模型切换检查位于步前。以源码为准。

还有一种情况是请求已经发出去，被供应商以 `CONTEXT_WINDOW_EXCEEDED` 拒绝。这时自动压缩挂在请求错误的处理上：

1. 失败码不是 `CONTEXT_WINDOW_EXCEEDED`，或信号已 abort → 交给后续处理。
2. 没有路由目标，或溢出重试次数已达 `maxOverflowRetries` → 交给后续处理。
3. 记下当前的 `surface.replaceGeneration`，调用 `compactIfNeeded(agent, 'context-overflow', signal)`。
4. 之后若表面的替换代际**增加了**（说明确实有替换落地，哪怕压缩过程抛了错、但剪枝已经生效），且未取消，则计数加一并要求重试；否则保留原错误。

溢出重试计数在 Agent 状态变为 `idle` 时清除，也在本会话出现 `assistant/message` 时清除。

`replaceGeneration` 是卷一表面的一个计数：每提交一次位置替换就加一。溢出之后判断「值不值得重试」，看的不是压缩函数有没有报错，而是表面有没有真的变小。这个判据很朴素，也很可靠。

---

## 四、压力路径：先剪枝，再摘要

步前的压力检查发现用量越过阈值之后，并不会立刻去调模型写摘要。压力路径 `compactPressure` 先测量、再尝试一种更便宜的减负，只有仍然超标时才进入摘要，而且摘要之后还会重新测量，不够就再来一次。完整流程如下：

```text
measurement = tokenMeter.measure(session, header)
解析目标模型信息；assertNoActiveCompaction
spec = resolveCompactSpec(...)
measurement.totalTokens < spec.thresholdTokens → null
可选 pruneSession；重新测量；仍低于阈值 → null
for attempt in 0..spec.compactionRetries:          # 默认最多 2 次摘要
    range = selectCompactableRange(session, measurement, spec.retainTokens)
    range === null:
        尚无结果且不要求低于阈值 → null
        否则抛 "no safe compaction range can reduce context below threshold …"
    result = compactRegion(range.start, range.end)
    重新测量；低于阈值 → 返回 result
抛 "compaction still above threshold after N compaction attempts …"
```

模型切换时要求切换后必须低于目标路由的阈值，否则失败。

流程里，测量之后、选范围之前，夹着一次可选的剪枝。为什么先剪它？一次长会话里，最占地方的往往不是对话本身，而是某几次工具返回的大段输出。「修登录超时」里反复跑测试、读日志，测试输出和日志片段可能一次就是几千上万字符。把这些结果的中间部分剪掉，不需要调用模型，成本低，而且可能单独就把压力降到阈值以下。

### 剪枝规则

工具结果剪枝的默认配置：`thresholdChars: 8192`、`headChars: 4096`、`tailChars: 1024`，并要求 `headChars + len(PRUNE_MARKER) + tailChars <= thresholdChars`。标记为：

```text
PRUNE_MARKER = '\n\n[... tool result middle pruned ...]\n\n'
```

长度按 Unicode 码点计量，非文本块计 0；`totalChars <= thresholdChars` 不剪。剪枝保留头部 `headChars` 与尾部 `tailChars` 个码点，中间替换为标记，只插入一次；富媒体块保持顺序。按码点切分不拆开代理对，但可能拆开字素簇。剪枝后必须更小且不超过阈值，否则抛错。

对每个被剪枝的表面节点，依次追加两条事件：

```ts
session.append('compaction/prune', { shadowedRange: { start: seq, end: seq }, shadowedSeqs: [seq], shadowedTokenCount: tokenMeter.estimateMessage(original) })
session.append('tool/result', { ...event.data, message }, { surfaceOp: { op: 'replace', startSeq: seq, endSeq: seq }, sourceEventSeqs: [seq] })
```

替换消息是 `{ ...original, content }` 并冻结，保留 `event.data` 其余字段；也就是说，`tool/result` 的替换只能改内容。替换若被拒绝则抛出，此前已提交的替换保持持久。原来那条完整的工具结果仍在日志里。

剪枝判断的对象，是当前表面快照里每个 `tool/result` 经 `deriveEventMessage` 得到的消息内容。`pruneSession` 返回 `{ pruned: [{ originalSeq, replacementSeq, callId, charsBefore, charsAfter }], charsRemoved }`，调用方据此知道剪了哪些结果、省下多少字符。

这里也能看到 `compaction/prune` 的一条硬规则：「The replacement MUST be appended synchronously right after this event.」它记录的是被遮蔽内容的「影子价格」，紧跟着的替换事件执行效果。

### 溢出路径不同

供应商已经以 `CONTEXT_WINDOW_EXCEEDED` 拒绝了请求时，处境不同：这时不是预防，而是已经装不下了。`trigger` 为 `'context-overflow'` 时，先调用可选的剪枝，测量，然后以保留量为 0 选择范围（**不保留尾部**），范围为空则返回 `null`，否则压缩该范围。注释：「overflow bypasses the normal threshold and retained-tail policy so it can force one useful balanced reduction.」请求已经被拒绝，此时首要的是腾出空间。

---

## 五、切在哪里：不能拆开工具调用与结果

要压缩一段历史，就得选一个起点和一个终点。起点好办：表面节点 0 若是 `system/message`，从下标 1 开始，否则从 0 开始——开头的系统头受保护，不能被压缩替换。

终点要同时满足两件事：尾部保留足够的最近历史，而且切口不能把一对工具调用和它的结果分开。卷三已经说明，模型历史里的调用块来自 `assistant/message`，结果是后面的 `tool/result`。如果摘要把助手消息吞进了摘要，却把它的结果留在外面，模型看到的就是一个没有对应调用的结果；反过来也一样。

`selectCompactableRange(session, measurement, retainTokens)`：

1. 计量节点必须与当前表面逐一相同，否则抛错。
2. 确定起点，跳过受保护的开头系统消息。
3. 从尾部向前累加 token，直到累计达到 `retainTokens`，得到保留尾部的起点。
4. 若保留起点不在可压缩范围之后 → `null`。
5. 向前移动保留起点，直到它前面的切口处工具配对平衡。
6. 返回 `{ start, end }`，即从可压缩起点到保留起点前一个节点。

配对平衡的判定：按当前表面顺序折叠「进行中的工具调用数」，`assistant/message` 加上其中 `tool-call` 块数，`tool/result` 减 1，其他事件不变。表面有 N 个节点就有 N+1 个切口；某个切口处计数为 0 即平衡。这个缓存按 `surface.replaceGeneration` 失效并重建；表面只增长时增量扩展。

`compactRegion` 在开始前还会校验范围：两端必须是当前表面节点且顺序正确；范围含受保护的开头系统消息则抛错；起点之前的切口不平衡，报「not a balanced boundary (would split a step's tool-call/result pair)」；终点之后的切口不平衡，报「not a balanced boundary (would split a step, or the step is still open)」。

边界保持的是工具调用与结果的配对，而不是整个轮次。一个过大的轮次里，较早已经关闭的步骤可以被压缩。【文档】

---

## 六、一次摘要压缩在日志里的顺序

压缩本身也要留下可审计的痕迹：什么时候开始、摘要是什么、替换了哪些节点、成功还是失败。这些痕迹是四个 log-only 事件，它们都不进表面；真正改变表面的，是一条单独的替换 `user/message`。

| 事件 | 载荷 | 语义 |
|---|---|---|
| `compaction/start` | `compactionId`、`sourceCommandId?`、`turn: number \| null` | 开始并持锁直到 `compaction/end`；编号 turn 表示严格包含于该开放轮；`null` 表示轮之间的独立手动事务 |
| `compaction/summary` | `compactionId`、`sourceCommandId?`、`summary`、`shadowedRange`、`shadowedSeqs`、`shadowedTokenCount`、`provider`、`model`、`maxTokens?`、`usage?`、`rawOutput?`、`llmStreamCall?` | 完成的摘要及其输入；紧随其后的 `user/message` 执行表面替换，「That adjacency is contractual」 |
| `compaction/end` | 同 start 的所有者，`error?` | 释放锁；`error` 记录失败尝试 |
| `compaction/prune` | `shadowedRange`、`shadowedSeqs`、`shadowedTokenCount` | 无模型剪枝替换的影子价格 |

仓内文档说压缩「扩展三种事件类型」，源码声明了四种（含 `compaction/prune`），以源码为准。

事务 `compactSurfaceRegion` 的顺序：

```text
手动事务先检查取消
校验范围（两端、系统头、配对平衡）
检查是否已有未匹配的 compaction/start 且其后没有更新的 session/end-seed → busy
手动事务：有开放轮 → ManualCompactionError('busy')
自动事务：无开放轮 → 抛 "no open turn — automatic compaction events must be enclosed in a turn"

── 追加 1 ── compaction/start
try:
  准备：快照计量与所选节点；不一致 → SurfaceChangedError
  摘要：
     循环：检查取消；生成摘要
           失败且未取消 → 检查稳定；交给摘要失败的恢复处理，未恢复则抛出
           恢复成功 → 重新校验范围并重新准备后重试摘要
     生成检查点 user 消息
     若检查点不小于被遮蔽内容的路由 token 价格（`>=`）
        → 抛 "summary is not smaller than the shadowed content (…)"
  手动事务检查取消
  提交前检查稳定
  ── 追加 2 ── compaction/summary { …, shadowedRange, shadowedSeqs, shadowedTokenCount, … }
  ── 追加 3 ── user/message（检查点）, {
                  surfaceOp: { op: 'replace', startSeq: start, endSeq: end },
                  sourceEventSeqs: [startEvent.seq, summaryEvent.seq, ...shadowedSeqs] }
       （追加 2 与 3 之间不让步）
  ── 追加 4 ── compaction/end
catch:
  尚未闭合 → 追加 compaction/end { …, error }
  闭合本身失败 → 不再追加，留下可检测的未匹配 start
已闭合且需要 flush → flush
手动事务再次检查取消
失败 → 手动路径按所处阶段分类为 ManualCompactionError（commit / changed / summary）
```

于是一次成功的摘要压缩，在日志里的序列固定为：

```text
compaction/start → [剪枝对，若压力路径先剪枝] → compaction/summary → user/message(replace) → compaction/end
```

剪枝若发生，位于 `compaction/start` 之前，因为它在选择范围之前执行。【推断：依据调用顺序】

把这个顺序逐条对着日志读，会看到几条约束。

**start 与 end 是一把锁。** 文档说，操作中途崩溃会表现为可检测的遗留锁：有 `compaction/start` 而无匹配的 `compaction/end`。这些标记表示锁的时间点，而不是排他的容器；摘要等待期间，不相关的空闲注入可以出现在独立的手动 start 与 end 之间。检查遗留锁时，若其后有更新的 `session/end-seed`，就不算 busy——这个事件下一篇会讲到。

**summary 与替换紧邻，且中间不让步。** 摘要事件记录了决策与计价，紧随其后的 `user/message` 执行替换。两者之间若允许插入别的事件，读者就无法确定这条替换对应哪次摘要。

**替换事件的 `sourceEventSeqs` 引用 start、summary 与全部被遮蔽节点。** 卷一说过，替换时每个被遮蔽节点都必须出现在 `sourceEventSeqs` 里，否则提交前的表面校验直接拒绝。「我替掉了谁」因此可以逐条核对。

**摘要必须更小。** 判定用的是「不小于」：检查点消息的估价大于或等于被遮蔽内容的路由 token 价格，就拒绝。如果摘要不比被遮蔽的内容小，压缩就失去意义，甚至可能让上下文更大、陷入反复压缩。

**失败也要闭合。** 尚未闭合时失败，写一条带 `error` 的 `compaction/end`；否则留下一个锁。

`shadowedRange` 是表面**位置**的跨度，不是数值上的 seq 区间。先前的替换可能把高 seq 的摘要节点放到旧范围的位置，所以 `start` 可能大于 `end`；权威集合是按表面顺序排列的 `shadowedSeqs`。`shadowedTokenCount` 是 token 计量的固定启发式价格；保留、范围选择与「摘要是否更小」的比较，读的是按路由计价的 token 数。

稳定性检查分两种：自动压缩要求整个表面与准备时一致，任何变化都是 `SurfaceChangedError`；手动压缩只要求所选范围仍是有效替换目标、seq 列表相同、所选节点计量相同，范围外新增节点不使其失效。

### 摘要怎么生成

摘要请求的路由：配置了 `summarizationProvider/Model` 就用它；否则依次取最近一条 assistant 消息记录的路由、最近的 request header、agent 选项。「The route that last answered already accepted this history; the latest header may name a route whose only request overflowed.」

输入包括表面节点 0 的系统提示词、请求头里的工具 schema、被遮蔽区域按表面顺序派生的消息，末尾追加一条指令，要求产出交接摘要、只输出检查点文本、不调用工具、合并早先的 `<compacted-summary>` 内容。请求带 `purpose: 'compaction'`。请求还带上 `maxTokens`（摘要输出上限）与会话的工具历史 `toolHistory`。终止原因为 error/aborted 则抛出对应错误；因 token 上限截断则视为不完整的检查点而失败，抛「summarization truncated at the token cap (incomplete checkpoint)」，code 为 `MAX_TOKENS`；含图片输出则以 `UNSUPPORTED_CONTENT` 失败；没有非空文本则抛「summarization produced no text summary content」。

摘要失败时，事务并不立刻放弃。它先检查表面是否稳定，再询问 `compaction/summary-error`：这是一个返回布尔值的恢复询问，返回 `false` 表示没有恢复，原错误照常抛出；恢复成功，就重新校验范围、重新准备，再试一次摘要。图片卸载正是挂在这里的恢复者之一，下一节会看到。

摘要被包装成检查点消息：前言 + `<compacted-summary>` + 摘要 + `</compacted-summary>`。前言是：

> This is an automatically generated checkpoint condensing an earlier span of the conversation to free up context. Treat the captured context as established background and build on it without restating it. Continue the task directly from the messages that follow, without acknowledging this checkpoint.

检查点来源为 `{ kind: 'compact-checkpoint', compactionId, sourceCommandId? }`，由 `isCompactCheckpointSource` 识别。一次成功的摘要压缩返回 `CompactionResult`：`compactionId`、`sourceCommandId?`、`startSeq`、`summarySeq`、`endSeq`、`summary`、`shadowedRange`、`shadowedSeqs`、`shadowedTokenCount`。【文档】

【推断】把被摘要的历史按原样作为对话前缀、只在末尾追加指令，有利于复用供应商的前缀缓存；实际命中率没有实测。

### 手动压缩

`compactNow` 通过 `agent.runMaintenance` 运行，操作信号是 `AbortSignal.any([agentSignal, signal])`；Agent 非空闲时同步失败，包装为 `ManualCompactionError('busy', 'manual compaction requires an idle agent with no waking queued work')`。它以保留量为 0 选择范围，没有范围则返回 `null` 且不写入。闭合后刷盘，刷盘失败为 `ManualCompactionError('persistence')`；Agent 一侧的信号取消则为 `ManualCompactionError('cancelled')`。`ManualCompactionErrorCode = 'busy' | 'cancelled' | 'changed' | 'summary' | 'commit' | 'persistence'`。【文档】其中 `changed` 与 `summary` 会闭合失败尝试并持久化，不写摘要替换；`commit` 可能发生在部分变更之后；`persistence` 表示内存中的标记对已闭合，但刷盘失败。

---

## 七、压缩之后，系统提示词去哪了

表面上的系统头在节点 0，受保护，压缩范围从它之后开始。看起来系统提示词不会丢。

但卷一讲过，系统提示词的日常增量是以 `append` 写在表面**尾部**的。如果被压缩的范围里包含了这样的增量，摘要替换掉这段范围时，那些增量也就被阴影盖住了。模型下一次请求看到的系统指令，可能停留在旧的状态。

所以系统段投影遇到 `compaction/summary` 就置 `needsRebuild = true`。下一次模型尝试装配系统段时，因此产出一次重建：以 replace 改写头节点，把当前仍然有效的系统指令重新放回表面前端，退役的段跳过，也不输出取代提示语；重建的来源带 `reset: true`。待重建期间，只有这次重建的 reset 能清除 `needsRebuild`；重建最后才写头节点，所以中途崩溃后 `needsRebuild` 仍为真，下一次尝试会再次重建。卷二讲过，同一步内的重试之间若发生了压缩，也会只补这一次重建。

重建之后，表面变了：模型下一次请求从表面派生出的历史，不再是压缩前那串消息的原样延续，前面一大段被换成了摘要。卷二讲 `request/header` 时提到过四种原因，其中开启新请求序列的判定是：

```text
surfaceGeneration = session.surface.contentGeneration
startsSeries = startsRequestSeries || requestSurfaceGeneration !== surfaceGeneration
```

左边的局部变量名叫 `surfaceGeneration`，它取的值是 `session.surface.contentGeneration`，即「已提交的替换与插件自有的消息变更」的单调计数。表面上另有一个名字相近的计数 `surface.replaceGeneration`，就是前面溢出重试时看的那个；两者不是同一个数：`replaceGeneration` 只在提交位置替换时加一；`contentGeneration` 在替换时加一，在 `image/offload` 这类消息投影写入时也加一。所以压缩摘要的替换、剪枝的替换，以及图片卸载，都会让内容代际变化。内容代际变化时，即使请求头配置没变，也会开启新的请求序列；请求头未变但开启新序列时，原因记为 `series`。这是模型消息序列的边界，服务于前缀稳定；序列标记本身不向供应商发送任何缓存指令，供应商侧是否命中缓存属于边界之外。

---

## 八、图片太多：另一种减负

上下文压力不只来自文字。一次请求里的图片也有数量与字节上限，而且不同路由的上限不同。

这里的朴素做法同样是删：把旧图片从历史里去掉。但图片是用户或工具给过的事实，删掉就无法回放当时模型看到了什么。

DSH 用的是 `image/offload`。它的声明是：

> Permanently omit selected input-image occurrences from subsequent model requests. Targets name unique current user/message or tool/result nodes. Nonempty, strictly increasing indexes count all images in depth-first order, including nested tool results and already omitted images. Message nodes and identities remain unchanged.

它是一个消息投影事件：不替换表面节点，只在表面事件派生成模型消息时改变部分内容。卷一提过，`image/offload` 这类扩展事件通过显式解释器影响投影，不属于五类表面事件本身。

投影时的校验很严：`data` 只含非空 `targets`；每个 target 只含 `seq` 与非空 `imageIndexes`；seq 不重复且是当前表面节点；事件类型为 `user/message` 或 `tool/result`；索引严格递增；已省略的图片再次被选中则抛错。被选中的图片块被复制为 `{ ...block, offloaded: true }`，消息身份不变。之后的请求里，这些出现位置发送占位文本，开头是 `image omitted to fit request image limits; …`，并附上图片身份；若有本地可用路径则给出，否则提示必要时请用户重新附上。

触发来自适配器。适配器用共享函数 `requestImageBudgetFailure` 计算仍需省略的最旧图片数 `offloadImages`，超预算时以 `IMAGE_OFFLOAD_REQUIRED` 失败并携带该数。各路由的默认预算：

| 路由 | 默认预算 |
|---|---|
| `llm-deepseek` | Files 引用表示按 `maxRequestFilesBytes`（默认 128 MiB）；base64 内联按 `maxInlineRequestImageBytes`（默认 20 MiB）；`maxImagesPerRequest` 默认 600；省略步长 64 MiB（raw）/ 10 MiB（内联），数量步长 20；单张图片上限 32 MiB |
| `llm-pi-ai` | `maxRequestImageBytes` 默认 20 MiB，`maxRequestImages` 默认 50；数量溢出时一次省略的最旧出现数默认 10 |

省略数量按整数量与整字节步长计算，只取决于各图片的表示长度，所以每条路由对「要省略几张」的算法一致。

处理方 `compaction-image-offload` 在请求错误处理中，若失败码为 `IMAGE_OFFLOAD_REQUIRED`、带 `offloadImages`、且信号未取消，就按失败请求的顺序遍历，只看 `user/message` 与 `tool/result`，跳过已省略图片，选取最旧的若干未省略出现，追加一条 `image/offload`，然后要求重试；若一张也没能省略，就把错误交给后续处理。注释：「A durable surface repair, not a provider retry: it spends no retry budget and logs no retry event.」摘要请求同样带着历史里的图片，同样可能超出预算。所以 `compaction-image-offload` 也监听上一节提到的 `compaction/summary-error`：摘要失败的原因若是 `IMAGE_OFFLOAD_REQUIRED`，它记录同样的 `image/offload`，并返回已恢复，让摘要事务重新准备后重试。这也是为什么手动压缩以 `changed` 或 `summary` 失败时，恢复过程中记录的图片省略仍然有效。

图片卸载与压缩都只追加日志，都不删原图；区别在于压缩替换的是一段节点，图片卸载保留节点与身份，只改变图片在请求里的传输形式。【推断】

---

## 九、回到那次压缩

「修登录超时」后半段那次压缩，用这一篇的眼睛看：

- 某一步的步前，计量发现用量越过了阈值（0.8 与 headroom 共同决定的那个数）。
- 若装了剪枝，先把过长的工具结果剪成头尾加标记，每个剪枝是一对 `compaction/prune` 与替换的 `tool/result`；重新测量后若已低于阈值，就到此为止。
- 否则选出一段范围：从系统头之后开始，到保留尾部之前结束，两端都落在工具配对平衡的切口上。
- 日志依次追加 `compaction/start`、`compaction/summary`、带 `surfaceOp: replace` 的检查点 `user/message`、`compaction/end`。
- 被遮蔽的旧节点仍完整留在日志里，人类回看的记录不受影响；表面换成了摘要加保留的尾部。
- 系统段投影看到 `compaction/summary`，置 `needsRebuild`；下一次尝试重建头节点。表面代际变化，请求开启新序列。
- 之后继续工作，直到修复完成，最后一轮以 `completed` 结束。

那场运行具体在第几轮越过阈值、摘要写了什么，源码之外无从得知，这里不补。

长程的压力，靠 `replace` 在不删日志的前提下解决了。剩下两个断点：进程死在半路，日志尾部停在一个没有闭合的地方；用户想从中间另开一条线。它们面对的是同一个问题吗？

下一篇。
