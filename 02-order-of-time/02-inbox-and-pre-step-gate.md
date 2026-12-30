# 收件箱与步前闸门

上一篇把驱动器的节拍立了起来：轮在领取首条输入之前打开，一步是一次或多次模型尝试加上它请求的工具，一轮在不再欠下任何工作时关闭。但骨架里有两处一直是黑箱——`preStep(target, ...)` 从哪里拿到输入，又凭什么决定这一步能不能开始。

先把真实处境摆出来。「修登录超时」的 Turn 2 里，Agent 正在处理第三次工具调用，用户插进来一句：「顺便把重试次数也改成 3。」

这句话如果直接追加到正在发往模型的历史里，就会破坏当前这一步的快照：请求已经按某一份历史冻结好了，半路多出一条消息，意味着模型看到的东西和日志里记下的对不上。如果等整轮结束再说，用户的纠正要晚一整轮才生效，而这一轮可能还要跑好几步。

还有别的来路。用户可能在 Agent 空闲时发来下一条任务；某个外围组件可能想悄悄塞一段上下文，却不想因此叫醒一个空闲的 Agent；工具执行完，也可能带回一段需要模型在下一步看到的补充说明。这些输入到达的时刻各不相同，期望被消费的位置也各不相同。

于是需要一个地方，先把它们接住、排队，再在确定的边界上交出去。这个地方就是收件箱。

---

## 一、两道队列：`next-turn` 与 `next-step`

收件箱不是一个简单的先进先出队列。开头那几种来路已经暗示了原因：一条「下一条任务」要等自己的一轮，一条中途插话只想等到下一个步骤边界。若把它们塞进同一个先进先出队列，先到的插话就会挡在后面的任务前面，或者反过来，排队的任务会混进步骤边界上该交付的那一批。所以收件箱在逻辑上分开两条目标队列。除此之外，它还记着「已经领走、但步骤尚未开启」的批次——领走不等于交付完成，中间这段悬空也得有地方记：

```ts
type InboxProjectionState = {
  queues: { 'next-turn': UserMessage[]; 'next-step': UserMessage[] }
  claim:  { pending: UserMessage[]; interrupted: UserMessage[] }
}
```

`next-turn` 放着等待各自轮次的提示词；`next-step` 放着等待下一个步骤边界的输入。`claim.pending` 是为**尚未开启的步骤**领取的当前批次；`claim.interrupted` 则收着被中断的轮次留下的认领批次，它为什么要单独存在，到第三节讲认领命运时会清楚。

这份状态是从日志投影出来的，投影键为 `'inbox'`，`stateVersion: 3`。宿主保存的检查点里有队列，也有为尚未开启的步骤领取的消息；对外的客户端视图只提供队列。投影在服务生命周期内注册，冷读时同样可用。

注意这里的措辞：收件箱是**投影状态**，不是另一份独立存储。它的每一次变化，都是日志里的一条事件。

### 队列变更的事件：`agent/inbox/spliced`

```ts
'agent/inbox/spliced': {
  target: InboxTarget          // 'next-turn' | 'next-step'
  start: number
  removedCount?: number
  inserted: UserMessage[]
  outcome?: 'canceled'
}
```

同一条事件形状，靠 `outcome` 与是否删除，区分出三种语义：

| 写入者 | `removedCount` | `outcome` | 折叠效果 |
|---|---|---|---|
| 插入（发送、放回认领、工具附带上下文） | 省略 | 省略 | 只改队列 |
| 普通删除、替换、清空 | 大于 0 | `'canceled'` | 改队列；并把被删且未被重新插入的消息，从 `claim.pending` 与 `claim.interrupted` 中剔除 |
| 认领 | 大于 0 | 省略 | 改队列；被删的消息追加到 `claim.pending` |

关键在第三行：**一次没有 `outcome` 的删除，记录的就是一次认领。** 认领没有自己的持久事件类型，它借用了 splice 的形状，靠「删了但没说取消」来表达。这减少了事件种类，代价是折叠规则必须精确区分「认领式删除」与「取消式删除」（这是设计解读）。`outcome` 只在确实要丢弃被删消息、且实际删除数大于 0 时才写入。

认领批次是一段悬空，悬空总得有个头。投影的折叠用时间边界事件来给它收尾。遇到 `step/start`，清空 `claim.pending`——步骤一旦开启，认领即落定。遇到 `turn/end`，若 `reason.kind === 'interrupted'`，把 `claim.pending` 移入 `claim.interrupted`；否则两者都清空。遇到 `session/end-seed` 且 `inherited === true`，清空两个认领桶：分叉出的子会话可以继承父会话的队列，但不继承父轮次里尚未开启步骤的认领。

投影注册表在 `Session.append()` 返回之前就应用了已提交事件；收件箱的实时通知在这次提交之后才发出。所以观察者收到通知时，投影已经是新状态。

### splice 坐标的规范化

所有队列操作最终都归结为一次 splice：队尾追加、队首前置、按 id 替换或移除（按 id 的操作会跨两条队列定位，找不到返回 `false`）。调用方给出的坐标不一定规矩——可能是小数，可能是 `NaN`，可能是从末尾往前数的负数，也可能超出队列长度。若把原样的坐标写进日志，日后折叠时就得重新猜调用方当时的意思。实现因此先规范化：`start` 截断取整；`NaN` 视为 0；负数从末尾往前数，并夹到 0；正数夹到队列长度。删除数同样截断取整，`NaN` 视为 0，并夹到 `[0, length - actualStart]`。若实际删除为 0 且没有插入，这次操作什么也没改，就不写事件，返回空列表。事件里记录的是**规范化之后**的坐标。

折叠持久化事件时也会校验坐标：`start`、`removedCount` 必须是非负安全整数且不越界，否则抛出 `invalid persisted inbox splice at session seq N`。

`MessageId` 在两条队列之间**全局唯一**。重复插入同一 id，会抛出 `message "X" is already pending`。

提交之后，若这次 splice 是丢弃式的，每条被删消息会触发一次 `agent/inbox/discarded`；事件中每条插入的消息会触发一次 `agent/inbox/inserted`。

---

## 二、四个入口：目标不同，唤醒不同

| API | 目标队列 | 是否唤醒 | 语义 |
|---|---|---|---|
| `followup` | `next-turn` | 是 | 排队一个普通的后续轮次 |
| `steer` | `next-step` | 是 | 空闲时开一轮；运行中在下一个步骤边界被消费 |
| `inject` | `next-step` | **否** | 只暂存，不唤醒；空闲时等待某次 `followup` 或 `steer` |
| `send` | 参数指定 | 参数指定 | 通用入口 |

几个细节值得对照。「修登录超时」开场，用户的第一条任务让空闲的 Agent 同步进入运行并开启 Turn 1；若紧接着再来一条引导，它会在下一步进入。空闲时调用 `inject()`，日志里只多一条 `agent/inbox/spliced { target: 'next-step' }`，不会出现 `turn/start`——上下文被放好了，但没有人去取。步骤之间注入的引导，其 `user/message` 出现在第二个 `step/start` 之后、该步请求派生之前。工具结果附带的 `additionalContexts`，以 splice 追加到 `next-step` 队尾。

上一篇讲过的 abort 窗口改投也在这里生效：活动已 abort 但尚未回到空闲时到达的唤醒型输入，目标被改为 `next-turn`，并被闩锁，等收敛后重放。

「修登录超时」里那句中途插话，正是一条引导：它在 Turn 2 某个步骤仍在运行时进入 `next-step`，不打断当前请求；当前步骤结束后，下一步的步前决策才把它认领出来。

---

## 三、认领：从队列到「这一步的输入」

每次步前决策的第一步，是认领：

```ts
claim(target, turn) {
  claimDiscarded = false
  claimed = mutate('next-step', 0, nextStep.length, [], false)          // 取走全部 next-step
  if (target === 'next-turn')
    claimed.push(...mutate('next-turn', 0, 1, [], false))               // 再取一条 next-turn
  for (const m of claimed) emit 'agent/inbox/claimed' { message, turn }
  return claimed
}
```

`target` 由轮循环传入，上一篇的骨架里已经见过它：一轮开头是 `target = 'next-turn'`，之后每一步都改成 `target = 'next-step'`。于是一轮的**首个**步前决策取走全部 `next-step`，再取 `next-turn` 队首的一条——这一轮总得有一条属于自己的提示词；步骤之间的步前决策只取走全部 `next-step`，不会顺手把排给下一轮的任务提前拿来。顺序固定：`next-step` 的输入在前，排队的轮次提示词在后。放在「修登录超时」里想：Turn 2 是由用户那句「那你直接改吧」开启的，它排在 `next-turn`；假如此时 `next-step` 里还躺着上一段留下的引导或注入上下文，开启 Turn 2 的那次认领会先把它们一并取走，而且排在「那你直接改吧」之前。中途那句「顺便把重试次数也改成 3」则不同，它到达时 Turn 2 已经在跑，接住它的是步骤之间的认领，那次只看 `next-step`。

认领在实现上是两次独立的 splice，分别写下各自的 `agent/inbox/spliced`，并不是一条原子的日志事件。所说的「原子领取」，指的是驱动器层面不会被其他步骤穿插认领。两次追加之间若有观察者插入，是否可能改变结果，我没有看到源码里的锁，这里不作断言。

### 认领之后的命运

认领不是准入。被认领的消息还没有成为表面上的 `user/message`，它的去向取决于接下来发生了什么。分界线是 `step/start`。

| 情形 | 认领的去向 |
|---|---|
| 步前决策期间被取消，且保留队列（`keepInbox`） | 整批放回 `next-turn` 队首 |
| 步前决策期间被取消，且清空了队列 | 认领被丢弃 |
| 步前决策抛错（即使决策过程过滤过消息） | **整批原始认领**放回，而不只是过滤后的子集 |
| `step/start` **之后**，请求准备失败 | 认领已落定，不放回；此时也可能还没有 `user/message` |
| 决策为 `reject`（轮以 `blocked` 关闭） | 不放回；认领止于 `agent/inbox/claimed`，不产生 `user/message` |
| 崩溃遗留，`turn/end` 的理由为 `interrupted` | 认领转入 `claim.interrupted`，恢复附着时由 `restoreInterrupted` 放回 |
| 每次唤醒都在步骤开始前失败 | 留在队首，直到失败原因被修复 |

第三行与第四行之间的那条线，是整张表最要紧的地方。`step/start` 一写入，`claim.pending` 就被清空——输入已经被「这一步拥有」。哪怕随后准入还没发生、`user/message` 还没写上表面，失败也不再把它们退回收件箱。测试里固化的正是这个组合：`step/start` 存在，`user/message` 不存在，`next-turn` 为空。

放回由 `returnClaims()` 完成：只要这次认领之后没有发生过 `clear()`，就把 `claim.pending` 按原顺序**前置**到 `next-turn` 队首，跳过已经在任一队列中的同 id 消息。它在一轮的 `catch` 中、`turn/end` 之前被调用。放回写入若失败，会经 `throwError` 上报，但 `finally` 仍然写出 `turn/end`，其理由保留原始失败。`claimDiscarded` 记录的正是「最近一次认领取走的批次是否被 `clear()` 丢弃」。

放回的输入不会自己唤醒驱动器：放回的输入等待一次正常的唤醒。这保证了输入「至多一次进入步骤、失败可以重试」，代价是持续失败的环境会让同一条消息反复停在队首（这是设计解读）。

### 取消与收件箱

`cancel(cause, options?)` 默认先 `inbox.clear()`，再 abort 当前活动，并清除已闩锁的 `wakeRequested`。`clear()` 会置 `claimDiscarded = true`，先以带 `'canceled'` 的 splice 清空 `next-step`，再清空 `next-turn`。`keepInbox: true` 时跳过清空，也保留闩锁。清空若因队列持久化失败而抛错，`finally` 仍然会 abort 当前活动——队列写不进去，不能阻止已经接纳的工作被取消。默认取消会清掉这一轮的引导输入，它们不会被重新排成一个新的轮次。

---

## 四、步前闸门：`preStep` 作为内核契约

认领之后、真正向模型派发之前，驱动器要走过一道收口：决定这一步是否继续，若继续，就把这一步要用的模型、工具、系统段一次捕获下来。我把这道收口叫做**步前闸门**。它对外开放了拦截与改写的口子；门外的人怎样挂进来，是后面生长秩序那一卷的事。这里只看内核这一侧的契约。

为什么要把模型、工具和系统段都在这一刻捕获，而不是等到真正发请求时再去问？因为这一步可能不止发一次请求。上一篇讲过，一步里可以有多次尝试；如果每次尝试都重新去看当前的工具集和系统段，那么两次尝试之间只要有人注册了一个新工具，同一步的前后两次请求就会带着不同的工具清单，而它们在日志里共享同一对 `step/*` 边界，事后很难解释。把它们在步前一次定下来，这一步对外就只有一个面貌。

闸门内部的顺序是：

```text
claimed   = inbox.claim(target, turn)
selection = model.current()                               # 没有选择 → 抛错
toolStep  = ToolStep.capture(tools, this)                 # 捕获本步的工具集
assembly  = systemPrompt.assemble({ ...上下文, modelSelection, toolStep, signal })
signal.throwIfAborted()
decision  = 步前决策 agent/pre-step
              输入：{ messages: claimed, turn, step, signal, modelSelection }
              缺省：{ kind: 'enter', messages: context ? [...claimed, context] : claimed }
                    其中 context = 运行时上下文投影(assembly 中的上下文段)
signal.throwIfAborted()
reject → 返回 reject
enter  → { ...decision, assembly, selection, toolStep }
```

几个时机值得盯住。

**模型选择、`ToolStep` 与系统段装配都在步前捕获**，同一步里的重试直接复用它们：重试复用已提交的历史，不再次捕获工具，也不重复组装、不再经过步前决策、不重复用户消息准入。这正是上一篇说「一步内的多次尝试共享同一对步边界」在请求侧的体现——同一步的每次尝试，看到的是同一套工具和同一份装配。

**运行时上下文候选由缺省决策追加在认领消息之后。** 因此步前决策看到的 `messages` 是原始认领，上下文候选是在决策链的末端才被接上的。

### 决策的形状

```ts
type PreStepDecision =
  | { kind: 'reject' }
  | { kind: 'enter'; messages: UserMessage[]; startsRequestSeries?: true }
```

`reject` 表示这一步不许开始，这一轮以 `blocked` 关闭。`enter` 表示放行，并给出进入这一步的消息列表；决策过程可以替换这份列表，也可以原样保留。`enter` 上还可以带一个 `startsRequestSeries`，声明这次请求开启一个新的请求序列——它只可能出现在 `enter` 上，至于「请求序列」指什么、这个声明最后落在哪条日志事件上，要等第六节讲请求头时才看得全。

若有人在改写消息时重新构造决策，应当用 `{ ...decision, messages }` 的方式保留 `startsRequestSeries`，否则这个声明会在改写中丢失。决策过程中若抛错，这一轮以 `error` 结束，认领按上一节的规则整批放回。

闸门给出 `enter` 之后，轮循环才写 `step/start`。接下来的一切，都发生在步骤已经开启之后。

---

## 五、步骤之内：准备请求与准入

步骤开启之后，还有一段容易被忽略的路：请求要先绑定到一个具体的适配器，才谈得上发出去，而绑定本身可能失败，也可能被取消。那么，已经放行的那些输入，应当在绑定之前就写上表面，还是等绑定成功之后？先看这段路的顺序，答案藏在准入的位置里：

```text
firstAttempt = true
loop attempt:
  { config, preparedCall } = prepareRequest(turn, step, decision.selection, signal)
  currentContext = 刷新运行时上下文(assembly, ...)
  context = 运行时上下文投影(currentContext 的上下文段)
  signal.throwIfAborted()
  startsRequestSeries = firstAttempt && decision.startsRequestSeries === true
  for { message, intent } of assembly.systemUpdates(!firstAttempt):
      append system/message { turn, step, message }，带 intent
  if firstAttempt:
      for message of decision.messages:
          运行时上下文来源 → 若 context 存在且尚未准入：在此位置 append user/message context
          否则             → append user/message message
  if context 存在且尚未准入: append user/message context
  firstAttempt = false
  request = buildRequest(...)
```

### 零提交边界

请注意准入的位置：**它在 `prepareRequest` 之后。** 请求准备要经过 `agent/request` 与 `prepareCall()` 绑定适配器；如果在这期间被取消或失败，系统段候选与已放行的用户消息都还没有提交。取消发生在闸门与适配器绑定之间，日志里不会留下半套已上表面的输入。

但别忘了上一节的分界线：此时 `step/start` 已经写下，认领已经落定。所以这条路径上的失败，输入不会回到收件箱——日志里有 `step/start`，没有 `user/message`，队列里也没有这条消息。零提交守住的是「表面不被半成品污染」，而不是「输入一定还能再来一次」。

重试时 `firstAttempt` 已经为 `false`，用户批次不会被再次准入；但运行时上下文会重新刷新，若重试期间上下文变化或被移除，仍可能补写。

### 系统段与运行时上下文

`system/message` 写在用户消息之前。`systemUpdates(retry)` 在重试时只返回压缩所要求的重建；这与卷一讲过的规则一致：同一步内的普通重试不重复追加系统增量，只有两次尝试之间发生了压缩，才补一次头节点重建。

刷新运行时上下文时，只刷新已注册的运行时上下文提供者的文本；段、工具与插值变量保持已接纳的装配不变。

运行时上下文投影维护一份保留快照 `retained`：`undefined` 表示从未有过快照，`null` 表示当前没有保留快照，否则是 `{ seq, sections }`。构造时它从新到旧扫描表面上自有的 `user/message` 来恢复；之后跟随会话事件：自有的上下文消息提交则更新，若某条替换型表面事件的 `sourceEventSeqs` 包含 `retained.seq`，则置为 `null`。

`project(sections)` 的规则是：从未有过快照且 `sections` 为空，不生成；`sections` 与上一份深度相等，不生成；否则生成一条以 `<system-reminder>` 包裹的 user 消息，来源为 `{ kind: 'runtime-context', form: 'snapshot', sections }`。首份快照的引导语不声明取代，后续快照声明取代压缩摘要中保留的版本。`sections` 为空时生成表示已清除的文本。文本里出现的 `</system-reminder>` 结束标签会被转义。候选若没有提交，投影状态不会推进。

准入时，决策消息中来源为 `runtime-context` 的候选不会被原样写入，而是在**它原来的位置**写入本次尝试重新投影出的 `context`，并且每次尝试至多写一次。若决策里没有这个候选（例如它被删掉了），而 `context` 仍然存在，就在批次末尾补写。

### `prepareRequest`

`prepareRequest` 要回答的是：这一次尝试，到底用哪一套调用配置。它分五步走。

第一步取种子：若本循环实例已经写过自己的请求头，就从已记录的请求头中取出提议，并删去由适配器填充的 `reasoningEffort` / `maxTokens`；否则只用 `options.maxTokens`（若有）。把适配器默认值剥掉，是为了让路由重新解析默认值，避免把某一次适配器填充固化成调用方的意图（这是设计解读）。

第二步去掉种子里的 `provider` / `model` / `reasoningEffort`，与本步捕获的 `selection` 合并并冻结——模型是谁，以步前捕获的那份选择为准。第三步，`agent/request`（已弃用）可以替换控制参数。第四步是一道防线：若提议改变了 `provider`、`model` 或 `reasoningEffort`，抛错，并提示改用模型选择接口；否则一个已弃用的口子就能在步前捕获之后偷偷换掉模型，前面定下的「一步一个面貌」就破了。第五步用 `llm.prepareCall(proposedConfig, signal)` 绑定适配器。若失败原因是 `NO_ADAPTER`，允许在没有 `preparedCall` 的情况下继续，使用提议的配置——中间环节可能服务于一个未注册的路由。

---

## 六、`buildRequest`：记录请求头，派生并冻结请求

### 请求头与四种理由

请求发出之前，日志里要留下这次请求的外壳：用的是哪个 provider、哪个模型、哪些调用参数、带了哪些工具。卷一讲过，模型看到的一切都必须能从日志重建，请求的外壳也在其中。可如果每一次请求都把整份外壳重写一遍，日志里会堆满一模一样的记录；如果只在变化时写，事后又得回答另一个问题：这一次请求的外壳，是接着上一次的，还是另起了一个序列？

`request/header` 用一个 `reason` 字段同时回答这两件事，而判定它之前，先要算出三样东西：

```ts
header = canonicalHeader({ config, adapterDefaults?, tools? })   // tools 仅在非空时包含
baseline = session.requestHeader()
startsSeries = startsRequestSeries || requestSurfaceGeneration !== surface.contentGeneration
```

`header` 是本次请求规范化之后的外壳；`baseline` 是日志里最近一条请求头，也就是上一次请求留下的外壳。第三行的 `startsSeries` 判断这次是不是一个新序列的起点：要么步前决策显式声明了 `startsRequestSeries`，要么表面的内容代际和上一次记录请求时不一样了。`requestSurfaceGeneration` 记的是这个循环实例上一次走到这里时看到的表面内容代际，若此后还没走到过，就是会话附着那一刻的代际；`surface.contentGeneration` 是一个单调计数，记录已提交的替换与插件自有的消息变更。架构文档说「surface 替换和图片省略决定开启新请求序列」；图片省略是否经由 `contentGeneration` 体现，我没有逐行核实，这里只作为待核的说法保留。

是否写 `request/header`、以什么理由写，按下面的顺序判定：

| 条件 | 写入 |
|---|---|
| 本实例尚未写过请求头 | `reason` = 基线不存在 ? `'initial'` : `'resume'`；若 `startsSeries` 则附 `startsSeries: true`；随后标记已写过 |
| 基线不存在，或 `!headerEquals(baseline, header)` | `reason: 'change'`；若 `startsSeries` 则附标记 |
| 以上都不成立，但 `startsSeries` | `reason: 'series'`（不带 `startsSeries` 字段） |
| 以上都不成立 | 不写，继承最新的请求头 |

`startsSeries` 与 `reason` 是正交的：「配置变了」与「这是一个新序列的起点」可以同时成立，也可以各自单独成立。测试里固化了三种情形：未变化的连续轮次只有 `['initial']`；显式声明新序列且请求头不变，得到 `['initial', 'series']`；显式声明新序列且请求头变化，得到 `change` 加 `startsSeries: true`。

`startsRequestSeries` 只在一步的首次尝试生效，重试不会重复声明。还有一条注释值得留意：首次恢复时，若步前决策期间发生了压缩，仍须标记新序列。

把请求头记成完整快照而不是差量，使任何一次请求的外壳都能从最近一条请求头重建；只在变化时才写，控制日志体积（这是设计解读）。

### `developer/message`：工具名的增减

只有当基线存在、且本次写入的请求头带有 `seq` 时（`initial` / `resume` 以外、且 `series` 写入不捕获 `seq`），才比较基线与当前工具的**名称集合**：新增记为 `tool-addition`，移除记为 `tool-removal`。有任一变化，就追加一条 `developer/message`，来源为 `{ kind: 'tool-registry' }`；有新增时附上 `headerSeq`。

### `request/context`

写完请求头之后，记下 `requestSurfaceGeneration = surfaceGeneration`，再构造 `{ provider, model, contextWindow?, systemPromptUpdate? }`（来自 `preparedCall`）。它与 `session.requestContext()` 在这四个字段上任一不同，就追加一条。`request/context` 不参与请求重建、请求头相等判断或系统段准入。

### 派生与冻结

```text
signal.throwIfAborted()
deepFreeze(header)                              # canonicalHeader 只是浅拷贝
boundaryMessages = session.deriveMessages()
逐条：未冻结过的消息 deepFreeze，并记入已冻结集合（WeakSet）
Object.freeze(boundaryMessages)
request = 标记为循环请求(Object.freeze({
  ...header.config, messages, toolHistory: session.toolHistory(), tools?, sessionId, signal }))
```

请求**没有** `system` 字段：系统提示词是派生历史的一部分，这正是卷一所说「系统提示词也必须进日志」的落点。`signal` 保持可变——冻结的是请求的内容，不是取消通道。已冻结的消息按对象身份缓存，避免每次请求都把整段历史重新深冻结一遍。

---

## 七、闸门之后，才是模型

到这里，这一步已经拥有了一份冻结的请求：模型与工具在步前被捕获，系统段与用户消息按顺序准入，请求头按规则记录，历史从表面派生并冻结。接下来就是把这份请求交给模型，等待它的流。

把「修登录超时」的中段再看一眼。用户批准写文件、模型准备改代码，这些都发生在某个步骤的闸门放行、请求冻结之后；用户那句中途插话，则一直在闸门外的 `next-step` 里等着下一个步骤边界。时间秩序把随时变化的外部输入，收束到边界上才放进来，日志与表面因此始终可以相互核对。

可模型不是本地函数。它的回答是一段一段流过来的，可能中途断开，可能以错误收尾；等待的过程中，用户随时可能按下停止。一次尝试结束时，哪些东西落进日志，哪些只在进程里闪过？失败的尝试怎样留下痕迹而不进入模型历史？重试由谁决定、等多久、最多几次？取消又如何穿透到每一个等待点？

下一篇：流式、重试与中止。
