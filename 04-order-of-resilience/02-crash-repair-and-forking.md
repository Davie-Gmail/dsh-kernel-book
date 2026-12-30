# 崩溃补写与分叉

上一篇处理的是进程还活着、只是历史太长的处境。现在看两个进程不再能按原计划走下去的处境。

第一个是卷一末尾的假想：进程恰好死在「两个 `tool/call` 已经写入、其中一个 `tool/result` 尚未写入」的瞬间。重启之后，日志尾部停在那里。

第二个也是卷一末尾的假想：用户想从「第一次测试失败」之后另开一条线，试一种不同的改法。

两个处境看起来一个是事故，一个是主动选择。但把它们放到日志上看，会发现尾部的形状可能很像：都停在某个轮还没结束、某个步还没结束、某个调用还没有结果的地方。

---

## 一、尾部为什么必须闭合

先把崩溃后的日志尾部想具体一点。卷三说过，`tool/call` 在调用开始时由批次写入，`tool/result` 在按模型序提交时写入。所以崩溃可能落在几个不同的位置：

- 轮已经打开，但还没有任何步；
- 步已经打开，模型的流还没结算；
- 助手消息已经请求了工具，但某个 `tool/call` 还没记录；
- `tool/call` 已经记录，但 `tool/result` 还没记录。

如果用可变列表，最自然的修法是把半截的尾巴截掉。卷一已经指出这样的问题：截掉之后，外部世界可能已经发生了副作用，而记录里像是什么都没发生过。DSH 的日志只追加，截掉也不是一个选项。

那就只能**追加**。追加什么？追加能让尾部重新变成一段合法历史的事件：缺失的工具结果，缺失的 `step/end`，缺失的 `turn/end`。

源码 `repair.ts` 开头的注释：

> Pending tool-result recovery shared by failed live steps, interrupted logs, and fork seeds. Tail repair preserves closed steps and supplies only missing tool results and lifecycle boundaries, with cause-specific retry guidance.

注释里列了三个使用者：失败的活动步、被中断的日志、分叉种子。也就是说，卷三末尾那次「一步失败后补写缺失的工具结果」，和崩溃恢复、分叉，用的是同一套补写逻辑。卷三已经交代了活动步失败时补写的两种身份与文本；这里关心的是另外两种：进程已经死过，或者一条线从中间被切出来。

---

## 二、哪些调用还没有结果

补写的第一步是找出还没有结果的调用。`ToolCallRecovery` 沿日志观察事件，维护一个待回答调用的集合，保持插入顺序，并记下最近观察到的事件的 `seq` 与 `time`。它的构造参数是原因，默认为 `{ kind: 'interrupted' }`，分叉种子构造时传入自己的原因：

| 事件 | 动作 |
|---|---|
| `turn/start` / `turn/end` / `step/end` | 清空待回答集合 |
| `assistant/message` | 内容中每个 `tool-call` 块，以其 id 登记 `{ turn, step }` |
| `tool/call` | 若已登记该 `callId`，记录 `callSeq = event.seq` |
| `tool/result` | 仅当 `surfaceOp === 'append'`、已登记、且 turn/step 相同，才删除该待答项 |
| 其他 | 保留待答项 |

这张表里有两行决定了补写能看见什么。

登记从 `assistant/message` 开始，而不是从 `tool/call` 开始。这样，模型已经请求、但批次还没来得及写 `tool/call` 的调用，也能被找出来。

只有以 `append` 进入表面的 `tool/result` 才算回答。上一篇讲过，剪枝会追加一条替换的 `tool/result`；那是同一结果的剪短副本，不是一次新的回答。

`step/end` 会清空待回答集合。这意味着：所属步已经关闭、却仍没有结果的调用，**不会**被补写。测试里固化了这一点。补写只处理仍开放的尾部，不去改写已经关闭的步。

---

## 三、不知道结果时，写什么

找到了没有结果的调用，接下来要给它一个结果。可是进程已经死过一次，没有人知道那个调用到底执行了没有、执行到了哪一步。

能确定的只有日志里有没有 `tool/call`。于是补写的结果分成两种，都是 `isError: true`：

| 日志里的记录 | `error` | 含义 |
|---|---|---|
| 没有对应的 `tool/call` | `{ name: 'ToolNotStartedError', code: 'TOOL_NOT_STARTED' }` | 助手请求了这个调用，但没有记录到它开始 |
| 有 `tool/call`，没有 `tool/result` | `{ name: 'ToolOutcomeUnknownError', code: 'TOOL_OUTCOME_UNKNOWN' }` | 已记录开始，但完成结果没有被持久记录 |

`results()` 生成的每条 `tool/result`：

- seq 从最后一个真实事件的 `seq + 1` 起连续分配；time 复用最后一个真实事件的 time；
- 按助手消息中的顺序，为每个待答调用生成一条；
- 消息 id 为 `<cause>-tool-result-<callId>-<seq>`，`cause` 为 `interrupted` 或 `forked`；
- `surfaceOp: 'append'`；已开始时附 `sourceEventSeqs: [callSeq]`，未开始时不带来源。

seq 连续、time 复用、id 由原因、调用与 seq 组成，使同一份日志多次修复得到相同的事件，冷读拼出的闭合事件与写回的闭合事件一致。`results()` 本身不修改跟踪状态；调用方须先提交这些结果、并让它们也被观察到，之后才能再次恢复。

### 给模型的话

合成结果的模型可见文本，按原因与是否开始分为四种，测试逐字固化了它们：

| 原因 | 状态 | 文本 |
|---|---|---|
| interrupted | 未开始 | The tool call was interrupted before the Harness recorded it as started. Retry it if it is still needed. |
| interrupted | 已开始 | The tool call was interrupted after it was recorded, but no result was durably recorded. Its outcome is unknown. Decide whether to retry from the tool semantics: retry only if the operation is read-only or idempotent; if it may have side effects, first verify external state or ask the user. Do not retry blindly. |
| forked | 未开始 | The history inherited by this branch has no record of this tool call starting. The parent session may have executed it after the fork point. Decide whether to retry from the tool semantics: retry only if the operation is read-only or idempotent; if it may have side effects, first verify external state or ask the user. Do not retry blindly. |
| forked | 已开始 | The history inherited by this branch records this tool call starting but does not include its result. The parent session may have completed it after the fork point. Decide whether to retry from the tool semantics: retry only if the operation is read-only or idempotent; if it may have side effects, first verify external state or ask the user. Do not retry blindly. |

四种文本里有一处不对称：interrupted 且未开始时，允许「仍需要就重试」；forked 且未开始时，仍要求按工具语义判断。因为分叉出来的分支只继承了父会话到切点为止的历史，父会话可能在切点之后执行了这个调用。

【推断】补写不伪造一个成功或失败的结果，而是诚实地声明「结果未知」，把是否重试交给模型依据工具语义判断，避免盲目重试造成重复的副作用。

### 与取消时的合成结果对照

卷三讲过，取消时批次会为跳过的调用合成 `ABORTED_BEFORE_DISPATCH`，为已经开始又被取消的调用合成 `ABORTED`。它们和这里的两个码容易混在一起，但来源不同：

| 维度 | `ABORTED_BEFORE_DISPATCH` / `ABORTED` | `TOOL_NOT_STARTED` / `TOOL_OUTCOME_UNKNOWN` |
|---|---|---|
| 写入者 | 工具管线与批次调度器，活动执行中 | `ToolCallRecovery.results()`：活动步抛错时由 agent-loop 补写；崩溃恢复；分叉种子 |
| 前提 | 进程仍在运行，知道取消发生在派发前还是派发后 | 只能依据日志中是否存在 `tool/call` 推断 |
| 确定性 | `ABORTED_BEFORE_DISPATCH` 确定未执行；`ABORTED` 表示本体已开始并已静止，结果被取消覆盖 | `TOOL_NOT_STARTED` 表示未记录开始；`TOOL_OUTCOME_UNKNOWN` 表示结果未知 |
| `tool/call` | 跳过的调用也补写 `tool/call` | `TOOL_OUTCOME_UNKNOWN` 的结果引用已有 `tool/call`；`TOOL_NOT_STARTED` 不引用 |

「有没有 `tool/call`」能当作判断依据，还依赖日志之前的一次刷盘。【推断】检查点策略在顶层工具派发前刷盘已记录的 `tool/call`，使「有 `tool/call` 记录」成为「可能已执行」的可靠信号；如果没有这个保证，崩溃可能丢失已派发调用的记录，让 `TOOL_NOT_STARTED` 误导模型以为它没有执行过。

---

## 四、闭合尾部：`openTurnClosers`

工具结果补齐之后，还要把打开着的步和轮关上。`openTurnClosers(events, cause)` 的步骤：

1. 顺序扫描：交给 `ToolCallRecovery` 观察；`turn/start` 记下开放轮并清开放步；`turn/end` 两者清空；`step/start` 记下开放步；`step/end` 清开放步。
2. 没有开放轮，或日志为空 → 返回空，日志已经平衡。
3. 先取未回答调用的错误结果。
4. 若有开放步 → 追加 `step/end { turn, step }`。
5. 追加 `turn/end { turn, reason: { kind: cause.kind } }`。
6. 合成事件的 time 一律复用最后一个真实事件的 time，保持确定性，也不虚构「未来」的时间。

输出顺序恒为：`tool/result*` → 可选 `step/end` → `turn/end`。

测试固化的边界行为：

- 开放轮里没有开放步 → 只有 `turn/end`；
- 有开放步 → `step/end` 再 `turn/end`；
- 已有结果的调用不再合成；
- 所属步已关闭但仍未回答的调用，不合成结果；
- 只为仍开放的轮合成，不为更早已经提交的轮合成；
- 多个未回答调用按日志顺序各自合成；
- 没有对应 `assistant/message` 登记的孤立 `tool/call` 不产生结果，只闭合步与轮。

原因只有两种：`OpenTurnCloseCause = { kind: 'interrupted' } | { kind: 'forked' }`。原因决定合成 `turn/end` 的 reason、合成错误结果的模型可见措辞，以及合成消息 id 的前缀；两个错误码在两种原因间共享，因为它们陈述的是调用记录生命周期的同一事实。

---

## 五、未决的流

前面列过的崩溃位置里，还有一种没有处理：崩溃时如果模型正在流式输出，日志里会留下什么？

卷二讲过，流式 chunk 不单独入日志，直到结算时才把完整的流提交为 `assistant/message` 或 `assistant/attempt`；若进程在结算前硬中断，则不留下持久的 attempt 流。仓内个别旧文档的说法与此不符，以源码为准。

所以崩溃后的日志里，不会有一条「写了一半的流」。那次尝试就像没有发生过一样，没有进入日志。补写要处理的未决之处，不是半截流，而是打开着的步与轮，以及没有结果的工具调用。恢复时补上 `step/end` 与 `turn/end`，这个步就被关上了。

---

## 六、谁来执行崩溃补写

`interruptedTurnClosers(events)` 就是以 `interrupted` 原因调用 `openTurnClosers`。它有三个调用方：

| 调用方 | 做法 | 是否写盘 |
|---|---|---|
| 写打开恢复 | 读存储日志 → 计算闭合事件 → 连同闭合事件一起校验 → 若有闭合事件则追加 | **写回** |
| 只读打开 | 返回存储日志加上闭合事件；闭合事件留在内存，「a reader must not write to the stored log」 | 否 |
| 冷读 | 同样在内存中拼接，并返回持久化事件数以区分存储部分 | 否 |

写打开的注释说：「Semantic crash repair belongs above storage: persistence returns the physically valid log」。存储层只保证读出的日志在物理上有效；语义上的闭合，由上层根据日志内容判断。物理层自己也会处理一种损坏：不完整的末尾原始行被丢弃，撕裂的末尾压缩帧只贡献其中完整解码的记录，卷一讲持久化时已经交代。语义补写接在这之后，面对的是一条物理上有效、尾部却可能没有闭合的日志。写打开时，闭合事件先与存储日志合在一起校验，再写回；这一切发生在 Session 对象存在之前。

【推断】写回闭合事件之后，再次读取时日志已经平衡，`interruptedTurnClosers` 返回空，因此修复是幂等的。

随后以恢复模式构造 Session 时，若日志末尾不是 `session/end-seed`，会按恢复规则追加一条普通的 `session/end-seed {}`，作为恢复后新生命周期的起点标记；恢复也会给空的存储日志追加这个标记。所以一次需要补写的恢复，尾部的顺序是：合成的 `tool/result*`、可选的 `step/end`、`turn/end { interrupted }`，最后是普通的 `session/end-seed {}`。这个标记不带 `inherited`，它标记的不是继承，而是上一段生命周期的结束。

卷二在 `TurnEndReason` 表里已经标出：`interrupted` 由恢复或冷读写出，用于事后闭合崩溃遗留的未结束轮，**循环从不实时发出**；崩溃前记录的事件保持完整。现在可以看到为什么：实时运行中的轮若被取消，会以 `aborted` 结束；只有进程死掉、没人写 `turn/end` 时，才需要事后补一个 `interrupted`。

---

## 七、分叉：复制前缀，划出继承边界

现在看第二个假想。用户想从「第一次测试失败」之后另开一条线。

日志只追加、按 seq 连续编号，这让「切」变得简单：选定一个边界 seq，复制从开头到这个 seq 的前缀。卷一说可变列表给不出切点，正是因为列表的下标会被重试、压缩、插话改写；而日志里的 seq 一旦写下就不再变。

落到代码上，`buildForkSeed` 做的事：

```ts
export function buildForkSeed(events: readonly SessionEvent[], boundary: SessionSeqType): SessionEvent[] {
  const prefix = events.slice(0, boundary + 1)
  prefix.push({
    type: 'session/end-seed', seq: SessionSeq(boundary + 1),
    time: events[boundary]!.time,
    data: { inherited: true },
  })
  return prefix.concat(openTurnClosers(prefix, { kind: 'forked' }))
}
```

三步：

1. 复制含端点的前缀 `[0..boundary]`；调用方负责校验 boundary 是已存在的连续事件 seq。
2. 在 `boundary + 1` 追加 `session/end-seed { inherited: true }`，time 取边界事件的 time。
3. 在这个前缀（含标记）上以 `forked` 原因运行 `openTurnClosers`。扫描包含刚追加的标记，但标记不移动轮与步的游标。

返回的数组保留源事件对象；合成的闭合事件位于继承前缀之外。`inheritedEventCount = boundary + 1`。

### `session/end-seed` 划的是什么

卷一的十四种核心事件里有 `session/end-seed`：分隔继承前缀与之后的生命周期，是分叉与恢复的切点。子会话继承了一段父会话的事件，之后写下的才是子会话自己的工作。标记把这两段分开，让读取者知道从哪里开始是「自己的」。

闭合事件位于继承计数之外，属于子会话自己的工作。【推断】这样遥测可以按父会话 id 与种子长度，从父会话的流里拼接前缀。

构造会话时，若以创建模式载入带种子的头部，且继承切点处还不是这个标记，会补上 `session/end-seed { inherited: true }`；新建的带种子子会话总会在继承切点拥有一条带标记的记录，即使复制来的前缀本身已经以祖先的标记结尾。数据层也可以在 Session 存在之前，为存储准备同样的标记。继承切点的校验要求：带种子的头部必须有显式构造的种子与继承计数；不带种子时继承计数必须为 0；计数不得超过日志长度；若切点处是继承标记，其后不得再有继承标记，也就是说计数必须指向最后一个继承标记；在 `snapshot` 模式下，带种子且计数不等于日志长度时，切点处必须是继承标记。

卷二还提过，子会话可以继承父会话的队列，但不恢复父轮未开启的认领；带 `inherited: true` 的 `session/end-seed` 会清空认领。

### 分叉边界落在开放轮里

如果切点落在父会话某个轮还开着的地方，子会话继承到的前缀就和崩溃后的日志尾部一样，停在未闭合的地方。所以 `buildForkSeed` 用同一个 `openTurnClosers`，只是原因换成 `forked`。

测试固化的情形：

- 空的开放轮 → 合成 `turn/end { kind: 'forked' }`，位于继承计数之外；
- 切点落在已关闭的步边界 → 只补 `turn/end`；
- 在 `tool/call` 之前截断助手调用 → forked 的未开始错误结果，进入子会话的派生历史；
- 已派发的调用在结果之前被截断 → `TOOL_OUTCOME_UNKNOWN`，`sourceEventSeqs` 引用该 `tool/call`；
- 失败的 `assistant/attempt` 不进入派生历史；
- 已关闭步中未回答的调用不被补结果；
- 切点处仍开放的插件自有括号（log-only）不被触碰，归其所有者；未匹配的括号位于子会话的 end-seed 标记之前，由所有者依据该边界判断是否陈旧；
- 围绕表面替换的切点：在替换之前截断，得到原始消息；在替换之后截断，得到压缩后的表面。

最后一条把上一篇与这一篇连了起来：分叉复制的是日志前缀，表面由前缀重新投影出来，所以切在压缩之前还是之后，决定了子会话一开始看到的是原始历史还是压缩后的历史。

分叉被拒绝时有四种码：`SESSION_NOT_FOUND`、`SESSION_NOT_LIVE`、`SESSION_ALREADY_EXISTS`、`INVALID_BOUNDARY`。

`forked` 与 `interrupted` 一样，卷二已经标出：**只有 fork 种子携带它，循环从不发出**；边界之前的源事件在子会话中保持完整。

---

## 八、两种闭合放在一起

| 维度 | interrupted | forked |
|---|---|---|
| 触发 | 持久日志尾部的轮因崩溃未结束 | 分叉边界落在源会话开放的轮内 |
| 入口 | `interruptedTurnClosers` | `buildForkSeed` → `openTurnClosers(prefix, { kind: 'forked' })` |
| `turn/end.reason` | `{ kind: 'interrupted' }` | `{ kind: 'forked' }` |
| 合成消息 id 前缀 | `interrupted-tool-result-…` | `forked-tool-result-…` |
| 错误码 | `TOOL_NOT_STARTED` / `TOOL_OUTCOME_UNKNOWN` | 同左 |
| 前置标记 | 恢复构造按规则追加普通 `session/end-seed {}`（若末尾不是 end-seed） | 切点处 `session/end-seed { inherited: true }`，位于闭合事件之前 |
| 事实含义 | 调用可能已执行，结果未持久 | 父会话可能在分叉点之后执行或完成了调用 |

还有两点。修复只处理轮、步与工具结果，不去闭合插件自有的开闭括号。若修复改写尾部而不是追加，就违反了只追加的不变量，也会丢失崩溃前的事实。

---

## 九、回到两个断点

卷一设想半路断电时问过：重启之后系统怎么知道缺了哪一份结果？怎么避免模型下次看见一份残缺的对话？设想回到过去时又问过：系统怎么切？现在这两个问题都有了答案。

假想一：两个 `tool/call` 已写入，其中一个 `tool/result` 尚未写入时进程崩溃。重启后以写方式打开日志，`interruptedTurnClosers` 扫描尾部，发现开放的轮与步，`ToolCallRecovery` 找到那个已登记、有 `callSeq`、却没有 `append` 结果的调用。于是追加一条 `isError: true` 的 `tool/result`，`error` 为 `ToolOutcomeUnknownError` / `TOOL_OUTCOME_UNKNOWN`，`sourceEventSeqs` 指向那条 `tool/call`，内容告诉模型结果未知、不要盲目重试。然后追加 `step/end`，再追加 `turn/end { kind: 'interrupted' }`。另一个已经有结果的调用不再合成。表面重新合法，模型下一次请求不会因为悬空的调用被拒收。

假想二：用户从第一次测试失败之后另开一条线。`buildForkSeed` 复制到边界为止的前缀，追加 `session/end-seed { inherited: true }`。若边界处那一轮已经结束，就不需要闭合；若边界落在开放的轮里，就以 `forked` 原因补齐缺失的结果与边界。父会话的日志一个字都没有改，新会话从继承的前缀之后开始自己的工作。

---

## 十、卷四之后

回头看这一卷的三件事。压缩用表面替换改变模型视野，不删日志；崩溃补写向尾部追加缺失的结果与边界，不改尾部；分叉复制前缀并追加标记与闭合，不动父会话。它们都没有越过卷一立下的那条线：日志只追加。

到这里，发动机已经能记录、能推进、能安全行动，也能扛住长程、崩溃与分叉。可是这一卷里出现了不少不在内核主干上的东西：压缩挂在步前与请求错误处理上，剪枝与图片卸载各自独立，审批服务在卷三里也是被机会式地取用。它们各自在循环之外工作，却都能在确定的时刻接进运行，并且落进同一条日志。

如果以后要加时间上下文、加一种新的权限策略、甚至换掉整个驱动循环，这些新东西从哪里长出来，而内核又不被写死？
