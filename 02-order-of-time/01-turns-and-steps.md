# 轮与步：驱动节拍

日志是河床，事件是河水——谁决定何时开闸、何时截流？

卷一已经把事实安顿好了：每一件发生过的事，都以统一信封追加进只增长的日志；模型该看见的那一份，从日志投影到表面上。可日志里那些 `turn/start`、`step/start` 不是自己冒出来的。它们背后有一个一直在转的驱动器，它决定什么时候该开一轮，什么时候该再发一次请求，什么时候可以收工。

先从一个朴素的想象开始。假设 Agent 就是「收到用户一句话，调一次模型，把回答交回去」。这对聊天够用，对「修登录超时」不够用。用户的第一条任务进来以后，模型先要求用 `bash` 看目录、用 `read_file` 读路由；这两个结果回来，模型还要接着看，再 `grep` 一次，才给出判断。一次请求引发工具，工具的结果又要求下一次请求，下一次请求可能再引发工具——一条用户消息，可以在模型与工具之间来回好几趟。更麻烦的是，来回的途中用户还可能插话，远程模型还可能中途断线。

「一问一答」这个单位，装不下这种来回。需要两层嵌套的时间单位。

---

## 一、两个嵌套的时间单位

DSH 把驱动时间切成两层，架构文档的说法和 `types.ts` 的注释口径一致：

> 一个**步骤**是一次模型请求加上它调用的工具。一个**轮次**包含零个或多个步骤：它在领取首条输入之前打开，并在不再欠下任何工作时关闭。

内层是**一步（step）**：一次模型调用，加上它请求的工具执行。它的开合落在日志里，是 `step/start { turn, step }` 与 `step/end`。外层是**一轮（turn）**：包含零个或多个 step，开合落在 `turn/start { turn }` 与 `turn/end { turn, reason }`。步管「这一次请求及其后果」，轮管「这一条来回直到没有下文」。

两处措辞值得逐字看。

第一处是「在领取首条输入之前打开」。`turn/start` 写在认领排队输入、运行步前决策之前。这意味着即使这一轮后来什么都没做成——输入被拒绝、输入被清空、取消或失败发生在任何一步开始之前——日志里仍然留下了一个打开过的轮，以及一个带着理由的 `turn/end`。失败不会在日志中无迹可寻（这是从源码顺序推出的设计解读）。

第二处是「零个或多个」。一轮可以没有任何 step。此时日志里有 `turn/start` 与 `turn/end`，没有 `step/start` / `step/end`。

还有一处需要把文档的话再精确一点。文档说步骤是「一次模型请求」，但从 `step()` 的实现看，一步内部有一个 `while (true)` 的尝试环（`agent-loop/src/agent.ts`）：一次模型尝试失败后，如果恢复决定重试，循环回到环顶再发一次，而 `step/start` 与 `step/end` 仍然只有一对。所以「一次模型请求」更准确的读法是：**同一步内的一次或多次尝试，直到产生可接受的结果，或确定失败**。这也是我在这一卷里反复使用「尝试」一词的原因——尝试是环里的一圈，步是环的外框。

回到「修登录超时」。用户第一条任务打开 Turn 1：Step 1 里模型并发调了两个读工具，结果回来后 Step 2 再 grep 并给出判断，然后 Turn 1 关闭。用户说「直接改吧」打开 Turn 2；Turn 2 的某一步里，第一次流式尝试因网络抖动失败，第二次成功——这两次尝试共享同一个 `step/*` 边界，日志里因此先有一条 `assistant/attempt`，再有一条 `assistant/message`。

---

## 二、驱动器在进程里的三种相位

轮与步是落进日志的时间刻度，事后翻日志就能看见。可驱动器在运行当中还得随时回答另一些问题：现在有没有人在驱动？能不能接一个维护任务？刚到的一条输入该立刻开跑，还是等手上的活收敛？这些问题的答案不必写进日志——进程一停，它们也就没有意义了。驱动器为此在进程里存了一份**不持久**的状态，源码叫 `Phase`，它只有三种取值：

```ts
type Phase =
  | { kind: 'idle'; lastTurn: number }
  | { kind: 'maintenance'; abort; lastTurn: number; wakeRequested: boolean }
  | { kind: 'running'; abort; turn: number; step: number; wakeRequested: boolean }
```

`idle` 是没有活动；`running` 握着一个 `abort` 控制器，记着当前的 `turn` 与 `step`；`maintenance` 是两轮之间插入的一段维护工作，它也握着自己的 `abort`，却没有轮号和步号。两者都带一个 `wakeRequested`，它是干什么的，稍后讲唤醒时就会碰到。

三种相位，对外却只暴露两种状态。`status` 把 `idle` 与 `maintenance` 都映射成 `'idle'`，只有 `running` 是 `'running'`。相位切换时，只有对外状态真的变了，才发出 `agent/status`；从 `idle` 进入 `maintenance`，外面看到的仍然是空闲。生命周期销毁也不是第三种可观察状态。

| 转移 | 触发 |
|---|---|
| `idle → running` | 唤醒在空闲时到达，启动驱动器 |
| `running → idle` | 驱动器主循环 `kick` 的 `finally` |
| `idle → maintenance` | `runMaintenance`：轮与轮之间的维护任务 |
| `maintenance → idle` | 维护任务结束的 `finally` |
| 非 `idle` 时中止当前活动 | `cancel` |

`runMaintenance` 只在空闲时可用；一个 Agent 同一时刻至多有一个驱动器或维护活动。维护任务拿到的是 maintenance 相位自己的 `abort` 信号。

轮号从哪里来？`running` 相位里的 `turn` 从 `lastTurn` 起算，而构造时的 `lastTurn` 来自会话日志里的轮边界。所以一个恢复后重新附着的会话，轮号会接着日志往下数，不会从 1 重新开始。步号则在每轮开始时归零。

### 唤醒：谁把空闲的驱动器叫醒

输入到达不等于驱动器立刻开跑。唤醒入口 `wakeDriver` 先看生命周期信号 `lifetimeSignal`：它若已经 abort，说明这个 Agent 正在被拆除，直接返回，不再启动任何驱动器。

若当前空闲，事情最简单：建立一个新的 `AbortController`，令 `turn = lastTurn`、`step = 0`，启动驱动器。

麻烦的是当前不空闲的时候。一个正在正常运行的驱动器，每一步开场都会去收件箱认领排队的工作，所以普通的唤醒用不着额外记一笔，驱动器迟早会自己看到它。但有两种处境，手上的活动不会自己去看：一是正处于 `maintenance`，维护任务根本不跑模型轮次；二是当前活动已经被 abort，它正在收尾，也不会再去认领新输入。这两种处境下，唤醒不能当场兑现，又不能丢掉，于是被记成一个闩锁：若当前活动的取消原因不是 `disposed`，并且（正处于 `maintenance`，或者这次唤醒来自「abort 之后到达的唤醒输入」），就置 `wakeRequested = true`，等当前活动收敛后再重放。原因是 `disposed` 时从不闩锁——拆除过程不等待任何模型轮次。

收敛时的重放发生在两个 `finally` 里。`kick` 的 `finally` 回到空闲后，若 `wakeRequested && inbox.hasPending`，就再调一次 `wakeDriver()`。维护任务的 `finally` 同理，只是多一个条件：取消原因不是 `disposed`。重放为什么还要看队列里有没有待处理输入，下面这句话给出了答案的另一面。

源码注释里有一句值得记住：**空闲时收到的唤醒总会打开它的 turn 边界，即使那条消息已经被清除**；只有被闩锁的重放，才会在队列不再持有那次唤醒时被抑制。换句话说，「叫醒」与「有活可干」在空闲路径上被有意分开了：唤醒负责打开边界，边界打开以后有没有输入，由后面的步前决策去判断。

### 中止窗口里到达的输入

`send` 在把消息插入队列之前，先捕获一个判定：

```ts
const wakingAfterAbort = wakeup && this.phase.kind !== 'idle' && this.phase.abort.signal.aborted
const resolvedTarget = wakingAfterAbort ? 'next-turn' : target
```

活动已经被 abort、但驱动器还没有回到空闲的这段窗口里，一条**唤醒型**输入会被改投到 `next-turn`。道理不难看出：当前这一轮已经注定要以取消收口，把它塞进「下一步」只会跟着这一轮一起被收尾；改投到「下一轮」，它才能在收敛之后拥有自己的一轮。判定必须在插入之前捕获，是为了防止插入过程中的观察者重入 `cancel`，改变这次分类。不唤醒的注入不受这个改投影响。

---

## 三、驱动器主循环

驱动器启动后进入 `kick`：`while (await this.turn()) {}`。`turn()` 返回 `true` 表示还有下一轮要接着跑，返回 `false` 表示驱动器可以停下。任何异常都被驱动器边界吞掉——已经上报过的失败与取消，在这里被收容，不再向外扩散。失败在向上走之前，会先经过 `throwError`：先发出 `agent/error { turn, step, error }`，再抛出。

---

## 四、一轮的控制流

一轮要面对的处境比「开、跑几步、关」多得多。输入可能在第一步之前就被拒绝；唤醒之后那条消息可能已经被清掉，轮开了却无事可做；一步可能正常说完，也可能因为输出太长被截断，还可能在中途抛错；一步明明说完了，收件箱里却可能刚躺进一条用户的引导；就在准备关门的那一刻，外面还可能有人想再塞一步进去。下面这份 `turn()` 的骨架按源码顺序排列，每一个分支都在接住其中一种处境。先顺着它走一遍，再逐个分支回到它对应的处境：

```text
signal.throwIfAborted()
turn = phase.turn + 1
append turn/start { turn }                       # 认领输入与步前决策之前
phase.turn = turn
turnEnds = null; target = 'next-turn'
loop:
  decision = preStep(target, { turn, step: phase.step + 1 })
  decision 为 reject            → turnEnds = blocked;   return false
  turnEnds 已有值 且 messages 为空 → break
  phase.step === 0 且 messages 为空 → turnEnds = completed; return false
  append step/start { turn, step }
  phase.step = step
  订阅 session/event，观察本步的工具调用
  try    stepEnd = step(decision)
         若 turnEnds 不是 max-tokens：turnEnds = stepEnd
  catch  为本步尚无结果的工具调用补写 tool/result
  finally 取消订阅；append step/end
  signal.throwIfAborted()
  若 turnEnds 已有值 且 next-step 队列为空：
      询问 agent/turn-stopping { turn, signal }
      signal.throwIfAborted()
  若 turnEnds 已有值 且 next-step 队列为空：break
  target = 'next-step'
catch:
  按信号是否已 abort 判定 aborted 或 error
  放回尚未落定的认领
  取消 → 原样重新抛出；否则 throwError
finally:
  append turn/end { turn, reason: turnEnds }
若收件箱没有待处理输入：return false
换新的 AbortController；wakeRequested = false；step = 0；return true
```

骨架里每一个分支，都对应一种真实处境。

### 拒绝

步前决策为 `reject` 时，这一轮以 `blocked` 关闭，没有任何 step，也没有 `user/message`。`turn()` 返回 `false`，驱动器随之停止，不会继续处理后面排队的轮次。被拒绝的步骤留下的引导输入停在收件箱里，直到下一次唤醒。

### 空的放行

第一道步前决策放行了，但消息列表是空的——唤醒它的那条消息已被移除，或者决策被改写成了空列表。这一轮以 `completed` 关闭，没有 step，也不消耗模型调用。它仍然「拥有」初始的轮边界：`turn/start` 与 `turn/end` 都在。

如果这一轮已经跑过步骤、已经有了结束理由，而之后某次步前决策放行的消息为空，就不再开步，直接跳出循环。

### 什么叫「欠下工作」

一步结束以后，这一轮是否还欠着下一步？步的返回值回答了前一半：

| 步内情形 | 步的返回 |
|---|---|
| 模型结束原因是 `max-tokens` | `{ kind: 'max-tokens' }` |
| 助手消息里没有 tool-call 块 | `{ kind: 'completed' }` |
| 工具批声明本轮到此结束（`concluded`） | `{ kind: 'completed' }` |
| 工具批没有声明结束 | `null`——还欠着一次请求 |
| 结束原因为 error/aborted，恢复动作是重试 | 回到同一步的下一次尝试 |
| 结束原因为 error/aborted，不重试 | 抛出对应的 `LlmError` |

`null` 就是「欠下工作」最直接的形态：工具执行完了，模型还得看结果。另一半来自收件箱：即使这一步说「完成了」，只要 `next-step` 队列里还有东西——用户的引导、注入的上下文、工具结果附带的额外上下文——这一轮仍然不能关。

### 关闭前的最后一次询问：`agent/turn-stopping`

只有当本步已经给出了轮的结束理由（`completed` 或 `max-tokens`），并且 `next-step` 队列为空时，循环才会询问 `agent/turn-stopping { turn, signal }`。这是一次按顺序逐个等待的询问，在轮边界提交之前完成。

它的设计有一个很克制的地方：询问方的异议只能通过**写入数据**来表达——往 `next-step` 里引导一条新输入。询问结束后，循环重新读取收件箱：有新的引导就再跑一步，没有就关闭这一轮。因为决定权在数据手里，询问方的先后顺序改变不了结果。工具批声明的「本轮结束」也同样不能跳过已经提交到 `next-step` 的工作。

如果在这次询问期间发生取消，询问之后的 `throwIfAborted` 会抛出，这一轮以 `aborted` 收口，不再开步。

### 步号的提交时机

提议的步号是 `phase.step + 1`，但只有 `step/start` 真正写入之后，它才被提交到 `phase.step`。因此，如果失败发生在步前决策阶段，`agent/error` 里报出的 `step` 是上一个已经开始的步号，而不是那个没能开始的步号。

### `max-tokens` 的粘性

一旦某一步因为输出触达上限而结束，之后即使有步骤正常完成，这一轮的结束理由也不会被降级回 `completed`。

### 结束事件写在 `finally` 里

`step/end` 与 `turn/end` 都写在 `finally` 中，无论成功、失败还是取消。这样「每个已开的步都有 `step/end`、每个已开的轮都有 `turn/end`」就不再依赖每个分支各自记得收尾，而是结构上的保证。代价是 `turnEnds` 必须在所有出口上都有值。

循环在轮边界**不等待**磁盘 flush；按请求安排的持久化检查点另有归属。所以「这一轮已结束」是逻辑上的闭合，不等于「字节已经 fsync」。

### 下一轮

一轮正常结束后，若收件箱仍有待处理输入，驱动器换一个新的 `AbortController`，清空 `wakeRequested`，把 `step` 归零，接着开下一轮。换新的控制器还有一个效果：旧控制器上闩锁的唤醒随之失效，不会被带进下一轮。

还有一件事要心里有数：内核**没有内置的轮次预算**。只要工具调用或引导不断带来新的工作，一轮可以一直延续下去；限流策略需要从 `agent/turn-stopping` 这样的位置施加取消。

---

## 五、一轮以什么理由收口：`TurnEndReason`

`turn/end` 带着 `reason: TurnEndReason`。它是一个可合并扩展的和类型，核心有七种：

| `kind` | 谁写出 | 何时出现 |
|---|---|---|
| `completed` | 驱动循环 | 助手消息没有工具调用，或工具批声明结束；或首个放行为空 |
| `max-tokens` | 驱动循环 | 至少一步因输出上限结束；具有粘性 |
| `blocked` | 驱动循环 | 步前决策拒绝 |
| `error` | 驱动循环 | 非取消的异常；若是 `LlmError` 则保留其 `failure`，否则记 `errorChain` 与 `code: 'UNKNOWN'` |
| `aborted` | 驱动循环 | 出错时信号已经 abort；`reason` 为取消原因 |
| `interrupted` | **不是循环** | 恢复时为未结束的末轮补写；冷读时合成 |
| `forked` | **不是循环** | 分叉种子构造 |

后两种尤其要分清：你在正常跑着的驱动循环日志里，永远看不到它们被实时写下。它们是事后为「崩溃前 / 分叉前留下的开口」补上的闭合。卷四讲崩溃修复与分叉时会回到它们。

### `aborted` 与 `error` 怎么分

一轮出错时，循环的 `catch` 做的判断只有一个：**看信号是否已经 abort，不看抛出来的错误是什么。**

```ts
const cause = abortedCancelCause(signal)
turnEnds = cause === undefined
  ? { kind: 'error', error: error instanceof LlmError ? error.failure : { message: errorChain(error), code: 'UNKNOWN' } }
  : { kind: 'aborted', reason: cause }
```

由此得到两个方向的结论。取消引发的任何异常——无论是中止异常、适配器的 abort 错误，还是步前决策中抛出的错误——都记为 `aborted`。反过来，信号已经 abort 时发生的一个与取消无关的错误，也同样记为 `aborted`。取消路径原样重新抛出，不发 `agent/error`；非取消的失败先发 `agent/error` 再抛出。

### 取消原因 `AgentCancelCause`

`cancel` 接受的原因有四种：

```ts
type AgentCancelCause =
  | { readonly kind: 'user' }
  | { readonly kind: 'parent' }
  | { readonly kind: 'hook'; readonly reason: string }
  | { readonly kind: 'disposed' }
```

写进 `turn/end` 的是 `TurnEndCancelCause = AgentCancelCause | { kind: 'legacy' }`，其中 `legacy` 只用于导入的旧日志。`parent` 与 `hook` 分别由哪类宿主或钩子发起，我在这里不作断言。

`abortedCancelCause` 不直接把 `signal.reason` 写进日志，而是复制成一个只含 `kind`（`hook` 时再含 `reason`）的新对象。原因写在源码注释里：实时的 reason 仍是调用方的对象，而 Node 的 fetch 可能往上面挂一个 `stack`，`Session.append` 要么把它记下来，要么因为不是 JSON 能承载的数据而拒绝。复制之后，落盘的取消原因一定是干净、可序列化的。

---

## 六、一步失败时，悬空的工具调用怎么办

「修登录超时」开篇设想过一个断点：两个工具调用已经发出，其中一份结果还没写回来，进程就死了。其实不必等到进程死，一步在运行中抛错，也会留下同样形状的悬空。

要在抛错的那一刻知道哪些调用悬空，就得在这一步进行当中一路记账。循环为此在每一步 `step/start` 之后订阅本会话的 `session/event`，交给一个 `ToolCallRecovery` 观察：`assistant/message` 里的 tool-call 块登记为待配对；`tool/call` 记录其 `seq`；同一 turn/step 的追加型 `tool/result` 清除对应的待配对项；而 `turn/start`、`turn/end`、`step/end` 一旦出现，就清空观察状态，免得上一段的账带到下一段。

若 `step()` 抛错，`catch` 把 `results()` 生成的保守错误结果逐条以 `surfaceOp: 'append'` 追加为 `tool/result`，然后由 `finally` 写 `step/end`。补写本身若失败，则抛出同时包含原错误与补写错误的 `AggregateError`。

补写的结果分两种：

| 是否记录过 `tool/call` | 补写结果的 `error` | 含义 |
|---|---|---|
| 否 | `{ name: 'ToolNotStartedError', code: 'TOOL_NOT_STARTED' }` | 调用在被记录开始之前就中断了 |
| 是 | `{ name: 'ToolOutcomeUnknownError', code: 'TOOL_OUTCOME_UNKNOWN' }` | 已记录开始，但结果没有持久化，结果未知 |

两者对模型的含义不同：前者确定没有执行；后者可能已经产生了副作用，需要先核实外部状态再决定是否重试。同一个补写器也在崩溃恢复与分叉种子里使用，那时它补的是整段遗留的开口——那是卷四的事。

有一点先记在这里：协作式取消**不算**步失败。工具批在被中止时会自己排空已经开始的调用，为跳过的调用补上合成结果，然后正常返回，所以取消之后的步通常不会抛错，`ToolCallRecovery` 也就不介入。卷三会展开工具批如何做到这一点。

---

## 七、一步的边界，也是外部输入的边界

「修登录超时」里用户中途那句「顺便把重试次数也改成 3」，不会撕开正在飞的那次模型请求。它先进收件箱，等到**下一个 step 边界**才被认领。这正是 step 作为时间量子的意义之一：外部世界随时可能变化，但变化只能在量子的边界上进入表面。

一步从 `step/start` 开始，到 `step/end` 结束。夹在中间的，是步前决策放行之后的整段工作：准备请求、接纳输入、装配并冻结请求、一次或多次模型尝试、必要时执行工具。

一条简单轮次在日志里的边界顺序，测试里固化为 `turn/start, step/start, step/end, turn/end`；而整份日志的第一条，往往是一条 `agent/inbox/spliced`——用户的输入先被排进队列，轮才被打开。这些边界事件只通过 `session/event` 广播，没有另设一份 `agent/*` 镜像。

---

## 八、驱动在转，真相仍只追加

无论相位如何在 `idle`、`maintenance`、`running` 之间切换，落进日志的只有事件。`turn/start` 与 `step/start` 本身不进表面——它们是时间的刻度，不是模型的台词。模型看见的，依旧是卷一那条表面链。

但到这里，有一个问题一直被我一笔带过：驱动器每开一步之前，都要先「认领输入」、再做「步前决策」。输入到底从哪里排队？同一时刻到达的几种输入，按什么顺序被领走？领走之后如果这一步没能开始，它们又去了哪里？

下一篇就从收件箱讲起，再走到那道步前闸门。此刻只把它当作**内核在发出请求前的收口契约**来看，门外的人如何挂进来，留到后面。
