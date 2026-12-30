# 边界地图，与回到开篇现场

上一篇末尾留了几个问题：绕过日志直接把内容塞进请求，行不行？换存储后端时顺手放宽 seq 连续，行不行？

这些问题的答案，取决于一件事：**一项改动，改变的是「日志如何被解释、轮步如何推进」，还是只是在观察、拦截、追加、注册？** 前者动的是内核的规矩，后者用的是内核给出的接口。这是从依赖方向与日志契约推出来的判据【推断】，但它能帮你在动手之前先判断自己站在哪一侧。

这一篇先把边界画出来，再回到开篇那场运行。

---

## 一、三类接入面

外围能碰到内核的地方，大致归为三类：

| 接入面 | 载体 | 是否持久 | 用来做什么 |
|---|---|---|---|
| 会话事件 | 声明合并 `SessionEventMap`；`Session.append` | 是，日志事实源 | 新增持久状态，改变模型可见历史 |
| Agent 实时事件 | `agent/*`，以 agent 载体分发 | 否 | 观察或拦截进行中的工作 |
| 能力 / 服务 seam | `ctx.sessions`、`ctx.agents`、`ctx.tools`、`ctx.sessionPersistence`、`ctx.compaction`、`ctx.sessionProjections`、`ctx.systemPrompt`、`ctx.llm` | 视服务而定 | 替换实现，注册能力 |

选哪一种事件模式接入，决定了你能不能拦截、会不会让别人等你。`emit` 只能观察；`waterfall` 能包裹或短路；`serial` 能按序征询。上一篇已经讲过这些差别，这里只提醒一句：挂在 waterfall 或 serial 上的监听器，它的耗时就是那个阶段的耗时。

---

## 二、不能破的红线

下面这些合同，不管改造从哪个接入面进来，都不能破。一旦破坏，日志解释、回放、恢复或者替换驱动器的能力就会出问题。

**日志只追加，`seq` 连续。** `seq` 从 0 开始，等于当时的 `log.length`，不跳号。事件数据必须能无损 JSON 序列化，提交后深冻结。信封只允许 `type`、`seq`、`time`、`data`、`surfaceOp`、`sourceEventSeqs`、`ignorable` 七个键。

**模型可见即已记录（Model-visible ⟺ logged）。** 每一个模型请求都必须能从日志重建。新增的模型可见输入，必须对应一条会话事件。外围想让模型看到的任何东西，最终都要以日志里的事件出现，而不是只活在内存里的请求数组中。

**未知事件默认必需。** 读取方遇到不认识、又没有 `ignorable: true` 的类型，必须拒绝重建会话。新增持久状态只能通过声明合并 `SessionEventMap` 追加新类型；实验性插件可以用 `plugin:` 记录，写入时固定带 `ignorable: true`，永不进入模型表面，但格式迁移只尽力保留它们，所以只适合所有者丢失了也不改变其余日志解释方式的状态。

**表面的合法遮蔽。** 表面事件必须带 `surfaceOp`，取 `append` 或 `replace`。replace 必须合法覆盖被遮蔽的节点，并在 `sourceEventSeqs` 里引用它们。被替换的历史仍留在日志里；压缩改变的是表面，不是日志。只改派生内容、不改节点的路径是消息投影，`image/offload` 走的就是这条路：它不产生表面节点，却改变已有节点投影出来的消息内容。

**持久化后端的合同。** 事件从 seq 0 连续且永不改写；撕裂的物理尾部永不返回给读取方，并由写路径在首次 append 前截断。读取只校验当前格式的记录，遇到未知词汇就 fail-closed。`append` 是尽力持久化，`flush` 才是持久性屏障。`write` 打开时原子地取得单写者所有权，已被占用时抛 `SessionAlreadyOwnedError`。

**零提交与认领落定。** 在 `prepareCall()` 绑定适配器之前，任何阶段被取消，都不提交系统段候选，也不提交用户消息。被拒绝的提议步，或者首次 `enter` 之后决策消息被改写为空的首步，轮不带步关闭。`step/start` 之后，认领的输入已归这一步所有；在那之前失败或被停，认领的去向取决于原因：不带 `keepInbox` 的取消已经清空队列，认领不再归还；带 `keepInbox` 的取消，或非取消的失败，把认领放回 `next-turn` 头部；进程崩溃时，恢复逻辑在日志里把遗留的认领记为中断，恢复附着时再放回队列。

**工具结果闭合与按序回写。** `tool/call` 与 `tool/result` 由工具批写入日志；即使并发执行，结果也按模型发出的顺序提交。失败的步骤要补齐缺失的工具结果，让表面合法闭合。并发分类 fail-closed：无法判定并行安全的调用按串行处理。

**取消语义。** `cancel(cause, options?)` 先清队列再中止活动，除非 `keepInbox`；同一次活动里第一个原因胜出，后来的取消（包括销毁）不改写它；没有活动时只清队列，不为后续工作预先布防。轮以 `aborted` 还是 `error` 收口，只看信号是否已中止。协作式取消不是步失败：工具批在中止时自行排空已开始的调用，为跳过的调用补写 `tool/call` 与 `ABORTED_BEFORE_DISPATCH` 结果，回放因此保持合法。

**收件箱是持久状态。** 收件箱的每次变更都以 `agent/inbox/spliced` 落日志，可以从日志重建。往 agent 送输入，天然可回放、可恢复；另起一条旁路队列，就没有这个性质。

**作用域隔离。** 关于某个 agent 的事件以该 agent 的载体分发，只放行全局监听器、该 agent 的监听器及其祖先作用域的监听器。按 agent 定制的注册，不应漏到别的 agent 身上。

**驱动器替换不改变约定。** 换掉默认 loop，`Agent` 的输入入口、取消语义、状态迁移，以及外围依赖的 `agent/*` 事件，都必须原样保留。约定属于 `agent`，不属于某一个驱动实现。

---

## 三、可以替换的关节

红线之外，内核留出了一批关节（seam）。它们的共同点是：从外面接进去，不需要改内核代码，但接进去之后仍然要守住上面的红线。

**步前闸门 `agent/pre-step`。** waterfall。外围可以在这里拒绝提议的步，或者替换进入该步的消息；`enter` 决策还可以带 `startsRequestSeries`。上一篇看到的上下文注入、压缩触发、归档门、checkpoint 策略，都挂在这里。它位于认领之后、`step/start` 之前。

**收件箱入口。** `followup`、`steer`、`inject`、`send` 是向 agent 送输入的统一入口；来源的区分不靠入口，而靠消息的 `source` 字段，来源词汇可由声明合并 `MessageSourceMap` 扩展。尚未消费的信号可以用 `inbox.replace(messageId, newMessage)` / `remove(messageId)` 编辑，返回该消息是否仍在等待。公开的 `splice` / `remove` / `replace` / `clear` 移除消息时，splice 带 `outcome: 'canceled'`，并对每条被移除的消息发出 `agent/inbox/discarded`；认领的移除不带这个结果，投影据此把它们记为认领。`inject` 不唤醒，这一点在设计外部输入时很容易被忽略。

**失败恢复 `agent/request-error`。** waterfall，载荷为 `{ agent, turn, step, provider, failure, retryPolicy, signal }`，其中 `retryPolicy` 是服务这次失败请求的适配器注册所带的策略，没有最终适配器服务该请求时为 `undefined`。返回 `{ kind: 'retry' }` 表示接管恢复。重试、压缩后重试、图片卸载后重试，都在这里由外围决定。只有以终止 finish 形式出现的失败才会走到这个 waterfall；流迭代中抛出的失败不询问恢复。循环在 waterfall 返回后再次检查信号，所以即使监听器返回了 retry，取消仍然优先。

**轮末征询 `agent/turn-stopping`。** serial。轮即将关闭时征询监听器；监听器若要继续，就用 `agent.steer(...)` 转向，机器会重读收件箱。

**工具管线 `tools/pre-execute` / `tools/execute` / `tools/post-execute`。** 三个 waterfall。执行前的决策是 `allow`、`deny{reason}`、`cancel` 或 `ask{reason?}`；执行后的决策是 `accept{content|value, additionalContexts?}` 或 `block{feedback, info?}`。注册工具用 `ctx.tools.register(tool)`；按 agent 限制继承的工具用 `ctx.tools.restrict(filter)`，它必须在作用域上下文里调用，限制之间取交集，且不影响限制者自己作用域的贡献。`restrict` 在全局上下文里调用会抛错，空过滤器抛错，不能点名保留的 PTC 入口 `run_code`，点名未知的继承工具也抛错。一步能执行哪些工具，由步前捕获的 `ToolStep` 决定；并发上限 `maxParallelToolCalls` 默认 10。工具结果可以带 `concludesTurn` 提前结束轮，但它不会跳过已提交的 next-step 工作：同步追加的 `additionalContexts` 或竞争中的 steering 仍会运行，直到 next-step 排空，轮才关闭。

**提示词组装 `system-prompt/assemble` 与 `PromptContext`。** 段、工具 schema、上下文贡献者都在这里汇合，外围可以注册，也可以在组装的 waterfall 上加工。

**存储后端 `SessionPersistence`。** 实现 `create` / `open` / `flush` / `stat` / `list`，返回 `SessionHandle`。返回的 `SessionHandle` 提供 `read` / `append` / `flush`。带 `parentSource` 创建时，在返回之前存好完整的分叉历史；共享型后端可以引用父前缀。SQLite 提供者就是这样挂上的。若新后端需要改写或删除已提交事件、允许 seq 不连续，或放宽对未知必需事件的拒绝，就越过了日志合同本身，后端不能单方面放宽【推断】。

**投影。** 不改节点、只改派生给模型的内容：注册纯消息投影 `ctx.sessions.registerMessageProjection(projection)`。为客户端或宿主维护派生读模型：`ctx.sessionProjections.register(definition)`，定义为 `init` 加纯 `apply` 折叠；带 `stateVersion` 的注册可以由投影缓存持久化。同一消息投影类型重复注册会抛 `already registered`。改变哪些事件算表面事件、替换合法性或信封字段，则必须改 `session` / `session-store`。用新节点替换一段表面：追加带 `surfaceOp: replace` 的表面事件，遵守替换合法性。会话投影有一条「整值事件规则」：携带状态的日志事件必须携带变更后的完整状态，而不是裸增量。

**压缩 `ctx.compaction`。** 抽象类 `CompactionEngine`，三个抽象方法：`compactIfNeeded(agent, trigger, signal)`（`trigger` 为 `'pressure' | 'context-overflow'`）、`compactNow(agent, signal, sourceCommandId?)`、`compactRegion(start, end, agent, signal?)`（按**表面位置**指定闭区间）。成功的运行把选中的表面区间替换为一个摘要节点，并阻止同一会话并发压缩；区间两端必须工具配对平衡，可用 `toolPairingBalancedBefore` / `toolPairingBalancedAfter` 检查；初始系统节点在区间之外。替换用的 user 消息必须用 `compactCheckpointSource` 携带事务的 `CompactionId`。手动压缩在任何异步工作之前同步启动空闲任务。手动压缩的失败分类是 `ManualCompactionErrorCode = 'busy' | 'cancelled' | 'changed' | 'summary' | 'commit' | 'persistence'`；摘要失败的恢复走 `compaction/summary-error` waterfall。压缩若要删除日志里的旧事件，或在表面之外改变模型历史的派生方式，就越过了红线【推断】。

**子会话与子代理。** 子代理的身份写入子日志（`subagent/descriptor`，在子建立时、首次请求前追加一次，仅日志）；父子关系写入父日志（`subagent/catalog`）。子的完整过程留在子自己的日志里，父只收到结算通知或 agent 间消息。父子之间不通过作用域继承注册。

**驱动器 `AgentFactory`。** 实现 `createAgent` / `resume` / `createFromData`，经 `ctx.agents.setFactory` 注册，由组合包选择挂载。创建返回的 `AgentHandle` 只有持有者能拆除。替换默认 loop 本身是一种「内核内替换」：写一个新的工厂实现，在组合里换掉 `agent-loop`，不必修改 `agent`、`session`、`tools`——前提是兑现上一篇列出的 `Agent` 约定，并继续发出外围依赖的事件。

关节在哪里、红线在哪里，到这里都摆出来了。至于面对一个书里没有写过的底层需求，该在哪个关节下刀、要不要动到红线以内，那是你自己要从这张地图上推出来的事。

---

## 四、外围的产品与部署层

还有一层在内核语义之外。

运行中的 `dsh` 是一棵插件树，由 profile 列出的组合包与 patch 按序叠加。组合包决定实际挂载哪些插件，包括选择哪个驱动器。桌面与 SDK 的启动方式、客户端界面怎样渲染轨迹，都属于部署与产品层。

客户端包（82 个）是日志与投影的消费方，它们从 `session/event` 和各类投影里读取状态来渲染，不参与内核决策。界面上的「上下文」一类归类，会把 `developer/message` 与来源不是 `user` 的 `user/message` 放在一起显示；这是呈现上的选择，不改变这些事件在日志与表面里的身份。

---

## 五、回到「修登录超时」

卷一开篇，我们把这场运行当成一段人类可读的剧本，然后看着一份可变的 `messages[]` 在五个缝隙里裂开：人要看的过程和模型要看的历史拧在一起；重试记了就污染、不记就丢现场；压缩等于销毁历史；崩在工具半路时列表说不出缺了什么；分叉给不出切点。当时它们看起来像五个各自独立的难题。现在，带着五卷的秩序，把同一条时间线从头走一遍，每走到一处，都回头看看当初那个缝隙如今落在了哪里。

下面按逻辑顺序重放。序号是为了叙述方便，不代表某份真实日志里的 `seq`；这场运行是按 DSH 的真实机制构造的，并不是从某份磁盘日志里抄出来的。

### 开场

**会话创建。** 初始 `system/message` 入日志，在表面上占据节点 0。它是表面事件，所以系统提示词从一开始就在日志里有迹可循。这一条已经把第一个缝隙的一半接住了：系统提示词不再是内存数组里的第一项，而是日志里的事实，表面只是把它投影出来。

**用户第一条消息。** 「帮我看看这个 express 服务为什么登录接口偶尔超时」，以 `user/message` 进入收件箱，收件箱变更落为 `agent/inbox/spliced`。

**Turn 1 打开。** `turn/start` 在认领之前写入，所以即使这一轮最后没有开步，它也在日志里。

**Step 1 的步前。** 认领输入；读取模型选择；捕获这一步的 `ToolStep`，这一步的工具批只会执行这些条目；组装系统提示词。然后是 `agent/pre-step` waterfall：默认决策把运行时上下文提案放在认领消息之后，外围监听器在链上各自加工。若组合里装了工作目录上下文，`./auth-service` 会作为运行时上下文的一项进入那条 `runtime-context` 快照；若装了时间上下文，它会按自己的刷新间隔决定是否在末尾追加时间。决策为 `enter`。

**准入。** `step/start` 写入；系统段更新提交；决策消息逐条追加为 `user/message`，运行时上下文占位换成准入时刻的最新投影；`request/header` 以 `initial` 写入，不进表面，但为重建请求头留下完整快照。然后从表面 `deriveMessages`，冻结本次模型历史。模型请求带着本次活动的 `AbortSignal`，取消可以经它传到适配器。

**模型流式输出。** 进程内的 `agent/assistant-stream` 发出 start、chunk、end 帧，chunk 不单独入日志。模型决定并发调用 `bash` 看目录结构、`read_file` 读登录路由。结算时，完整的紧凑流作为 `assistant/message` 提交，进入表面，内容里带着两个 `tool-call` 块。

**工具批。** 两条 `tool/call` 由工具批写入，它们不在表面上。每次调用经过 `tools/pre-execute`、`tools/execute`、`tools/post-execute`，这些 waterfall 以该 agent 的载体分发。两个调用并发执行；结果即使完成顺序不同，也按模型发出的顺序写成两条 `tool/result`，各自带 `surfaceOp: 'append'` 与 `sourceEventSeqs: [callSeq]`，进入表面。`step/end`。回看第一个缝隙：`tool/call` 留在日志里，供人事后核对「打算调用了什么」；模型看到的调用意图，则来自表面上 `assistant/message` 里的那两个 `tool-call` 块。过程与视角各有归处，却都从同一条日志来。

**Step 2。** 再次经过步前闸门，模型看到两条工具结果，再调 `grep` 找超时相关配置，返回后给出初步判断：连接池空闲超时偏短。这一步没有再请求工具，Turn 1 以 `turn/end`、`reason: { kind: 'completed' }` 关闭。

### 中段的波折

**用户要求修改。** 「那你直接改吧，把连接池超时调合理一点。」这条消息进入收件箱，打开 Turn 2。

**审批。** 模型准备用 `edit_file` 写文件。`tools/pre-execute` 的决策是 `ask`，审批服务追加 `approval/asked`，用户批准后追加 `approval/decided { outcome: 'allowed-once' }`，两者以 `id` 配对，都只在日志里，不进表面。若用户拒绝，结果会是 `ApprovalError` / `APPROVAL_REJECTED`，作为一条错误的 `tool/result` 回到模型视野；没有审批通道时是 `APPROVAL_UNAVAILABLE`，降级为拒绝。批准之后，写入执行，`tool/result` 上表面。审批弹过什么、用户点了什么，人类审计在日志里一清二楚，模型视野里却只有最终那条结果。

**一次网络抖动。** 在 Turn 2 的某一步里，第一次流式尝试因为网络抖动失败。这次尝试结算为 `assistant/attempt`，留在日志里供审计，不进表面。随后派发 `agent/request-error` waterfall；若失败码在该 provider 的可重试集合里，`llm-retry` 先把 `llm/retry` 写入日志，再等待退避，等待结束后写 `llm/retry-started`，返回 `{ kind: 'retry' }`。第二次尝试成功，`assistant/message` 上表面。同一个 `step/start` / `step/end` 之间，两条痕迹并存：失败的那次在日志里，成功的那次在表面上。卷一那个「记了就污染，不记就丢现场」的缝隙，在这里被分开的两种事件接住了。

**测试失败，再改。** 模型跑测试，失败，再读日志，再改。每一次都是一步或几步，日志按 `seq` 继续增长。

**用户中途插话。** 在 Agent 处理第三次工具调用的当口——按这场运行的步序，这是 Turn 2 的 Step 3——用户发来「顺便把重试次数也改成 3」。它经 `steer` 一类入口进入收件箱的 `next-step`，变更落为 `agent/inbox/spliced`，进程内发出 `agent/inbox/inserted`。正在飞的那次模型请求不受影响。Step 3 结束后，下一步的步前认领取走 `next-step` 里的全部消息，这条插话随决策消息在准入时写成 `user/message`，进入表面。外围若在这一步的闸门上追加了自己的上下文，也在同一个准入点按决策消息的顺序落盘。

### 长程压力

**上下文增长。** 读、改、测来回好几轮，表面上的消息越来越长。

**压缩。** 某次步前，外围的压缩监听器在 `agent/pre-step` 上发现用量越过阈值（默认 `thresholdRatio` 0.8）。压缩开始时追加 `compaction/start`，它是直到 `compaction/end` 为止的持久锁；摘要生成后追加 `compaction/summary`，紧随其后的一条 `user/message` 以 `surfaceOp: { op: 'replace', startSeq, endSeq }` 替换表面上的一段旧节点，`sourceEventSeqs` 覆盖每一个被遮蔽的节点；最后 `compaction/end`。原始事件仍完整留在日志里，只是被阴影盖住，不再进入模型视野。

表面上的系统头在节点 0，受保护，压缩范围从它之后开始。但系统提示词的日常增量是以 `append` 写在表面尾部的；如果被压缩的范围里包含了这样的增量，摘要替换掉这段范围时，那些增量也就被阴影盖住了。所以系统段投影遇到 `compaction/summary` 就置 `needsRebuild = true`，下一次模型尝试装配系统段时产出一次重建：以 replace 改写头节点，把当前有效的系统指令重新放回表面前端。替换使表面的内容代际变化。卷二和卷四都讲过，开启新请求序列的判定里，那个名叫 `surfaceGeneration` 的局部变量取的是 `session.surface.contentGeneration`，也就是「已提交的替换与插件消息投影变更」的计数，而不是只数位置替换的 `replaceGeneration`。于是 `startsSeries = startsRequestSeries || requestSurfaceGeneration !== surfaceGeneration` 成立，下一次请求的 `request/header` 开启新的请求序列；请求头未变而开启新序列时，原因记为 `series`。若运行时上下文的旧快照也被这次替换盖住，`RuntimeContextProjection` 会把保留状态置空，之后的新快照用「取代旧版本，包括摘要中保留的版本」的措辞重新声明。

卷一那个「压缩就等于销毁历史」的缝隙，在这里由只追加加 replace 化解。

**收尾。** 继续工作直到修复完成，测试通过。最后一轮以 `turn/end`、`completed` 关闭。

### 两个假想的断点

**半路断电。** 设想进程恰好死在 Step 1 的两个 `tool/call` 已经写入、其中一份 `tool/result` 还没写回来的瞬间。卷二讲过，流式 chunk 不单独入日志，直到结算时才把完整的流提交为 `assistant/message` 或 `assistant/attempt`；进程在结算前硬中断，就不会留下持久的 attempt 流。所以崩溃后的日志里不会有写了一半的流，恢复要处理的是打开着的步与轮，以及没有结果的工具调用。重启加载日志后，恢复逻辑识别出未闭合的轮与未配对的调用，补写合成的失败结果：已经记录了 `tool/call` 但结果没有持久化的，补 `TOOL_OUTCOME_UNKNOWN`，并在 `sourceEventSeqs` 里引用那条 `tool/call`；模型请求了调用但没有记录到 `tool/call` 的，补 `TOOL_NOT_STARTED`。开放的步先闭合，开放的轮再以 `turn/end`、`reason: { kind: 'interrupted' }` 闭合。这个 `interrupted` 不是循环实时写的，循环从不实时发出它。补写之后，表面重新合法闭合，模型下一次看到的是一份完整的对话，并且知道那次调用的结果未知。

卷一那个「崩在工具半路，列表无法告诉你缺了什么」的缝隙，靠的是日志里有完整的事件序列，而恢复只需要依据日志判断缺了什么。

**回到过去。** 设想用户想从「第一次测试失败之后」另开一条线。分叉以那一点为边界取出日志前缀，构造分叉种子，追加 `session/end-seed { inherited: true }`。如果边界处那一轮已经结束，就不需要闭合；如果源会话在分叉边界处还有未闭合的轮，种子用与崩溃恢复相同的闭合逻辑，以 `reason: { kind: 'forked' }` 补齐缺失的工具结果与边界，闭合事件位于继承计数之外，属于子会话自己的工作。分叉复制的是日志前缀，表面由前缀重新投影出来，所以切在压缩之前还是之后，决定了子会话一开始看到的是原始历史还是压缩后的历史。分叉被拒绝时有四种码：`SESSION_NOT_FOUND`、`SESSION_NOT_LIVE`、`SESSION_ALREADY_EXISTS`、`INVALID_BOUNDARY`。`forked` 只有分叉种子携带，循环从不发出。原会话的日志不被改动，新会话从继承的前缀继续。

卷一那个「分叉没有切点」的缝隙，靠的是日志只增长、可以按序号切开。

### 外围挂在哪里

同一场运行里，外围的身影其实一直都在，只是它们都站在关节上：

- 步前闸门上：上下文注入、压缩的压力检查、checkpoint 策略的 flush、可能的归档或目标驱动的拒绝。
- `agent/request-error` 上：重试策略、压缩后的溢出恢复、图片卸载后的重试。
- 工具管线上：审批、超时策略、执行后的改写。
- 服务 seam 上：模型适配器、持久化后端、压缩引擎。
- 作用域上：这个会话所属 preset 代际的注册，以及只对这个 agent 可见的定制。

它们都没有改写日志，也没有改写轮步的推进方式。它们观察、拦截、追加，或者注册一个实现。

---

## 六、最后

从卷一到这里，我们一直在做同一件事：把「发生过什么」和「此刻该看见什么」分开，再用一条只追加的日志把它们拴在一起；让时间在轮与步的边界上推进；让模型的每一次动手都被收束成可核对的结果；让长程、崩溃与分叉都回到同一条日志上；最后，让新的能力从关节上长出来，而不去碰那些让这一切成立的红线。

现在再翻回卷一开篇那段现场。当初那五个缝隙，如今各自落在了明确的位置上：过程留在日志里，视角由表面投影出来；失败的流式尝试是 `assistant/attempt`，成功的回答是 `assistant/message`；压缩用 replace 遮蔽而不删除；崩溃之后，恢复依据日志里的事件序列补齐缺失的工具结果；分叉按序号切开只增长的前缀。你应该能对其中每一条记录说出：它是日志里的事实，还是表面上的视角；是循环写下的，还是外围在某个关节上追加的；它在进程里一闪而过，还是重启之后仍然成立。

接下来，书末的附录把事件、状态、错误码、源码位置和核实边界收在一起，供你随时核对。
