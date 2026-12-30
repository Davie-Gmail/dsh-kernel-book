# 只追加的日志与统一信封

上一篇把伤口摊开了：一份可变的 `messages[]` 无法同时承载「发生过什么」和「此刻该看见什么」。

那么，先把「发生过什么」安顿下来。

---

## 一、只增长的那条河

设想把整场「修登录超时」的运行，不再推进一个可变数组，而是**逐条追加到一条永不改写的序列**里：

用户开口——记一条。模型开始一轮——记一条。某一步开始——记一条。一次失败的流式尝试——记一条。成功的助手消息——记一条。一次工具调用意图——记一条。工具结果回来——记一条。轮结束——记一条。压缩发生——也记一条。连「某次尝试失败了」都留下痕迹，而不是从某个数组里抠掉。

这条序列有几条立刻能感到的性质：

1. **只追加**：过去的条目不被修改、不被删除。压缩若要改变「模型看见什么」，不能靠擦掉旧条目，必须另想办法（下一篇会遇到它）。
2. **每条有一个单调序号**：第 N 条发生之后，才有第 N+1 条。崩溃后回放，缺号就是缺号；分叉时，切在某个序号上复制前缀即可。
3. **每条有统一的外壳、分型的内容**：搬运、持久化、遥测可以不理解载荷地走过整条河；真正的语义差压在类型各自的 `data` 里。

这就是 DSH 会话日志的根基。源码里，对外契约在 `packages/core/session`（`@deepseek-ai/dsh-session` 只声明接口），真正的 `append` 实现在 `packages/core/session-store`。调用方看到的是「往会话上追加事件」；落盘、校验、表面投影的协作都在提交路径上完成。`Session` 同时持有私有的 `log: SessionEvent[]` 与数据层数组——每次提交把**同一份**冻结事件对象推入两者。

---

## 二、统一信封长什么样

每一条日志事件共享同一只信封（`SessionEvent`，`packages/core/session/src/types.ts`）：

| 字段 | 含义与约束 |
|---|---|
| `type` | 事件类型字符串；按它判别 `data` 的形状 |
| `seq` | 会话内序号；**合同是 `seq = 当时 log.length`**，从 0 起连续，禁止跳号；类型为品牌化的 `SessionSeq`（非负安全整数，拒绝 `-0`） |
| `time` | Unix 纪元毫秒（校验要求安全整数，**未要求非负**） |
| `data` | 该类型的载荷；必须 JSON 可序列化，不得为 `undefined` |
| `surfaceOp?` | 仅「表面类型」可带：`append` 或 `{ op:'replace', startSeq, endSeq }`（下一篇展开） |
| `sourceEventSeqs?` | 表面替换/派生时指向更早事件序号的集合 |
| `ignorable?` | 若为 `true`，表示未知类型时可读方可跳过；**缺省即必需**；若出现必须是字面量 `true`（`ignorable: false` 会被拒） |

信封校验（seed/恢复路径上的 `assertSessionEventEnvelope`）**只允许**上述这些键，其余键一律拒绝。这保证了跨版本搬运时不会混进来路不明的旁路字段。

类型层还有几个容易混的身份：

- `SessionId`：品牌字符串；构造本身不做格式校验，路径使用前由持久化层编码。
- `SessionSeq`：必指向已存在事件。
- `SessionLogOffset`：可等于事件总数（指向末尾之后的间隙），用于前缀长度或读偏移。
- `SessionSeqCursor = SessionSeq | -1`：含端水位，`-1` 表示尚无事件。

`SessionHeader` 是**日志之外**的存储元数据（全部 `readonly`）：`version` 恒为 `SESSION_FORMAT_VERSION`（4）、`id`、`createdAt`、可选 `cwd`（必须绝对路径）、`parentSession`、`isSeeded`、`origin?: 'subagent' | 'side' | 'rewind'`、`delegationDepth?`、`agentPreset?`。校验会拒绝旧字段 `seedLength`。注意：仅凭 `parentSession` 存在不能判定子代理，须看 `origin`。

---

## 三、核心十四种：词汇表的最小闭包

若只有一种含糊的「消息」类型，失败的流、成功的答复、工具意图、工具结果又会重新挤回同一条可变槽位里——卷一开头的伤口会从词汇表内部裂开。核心 `SessionEventMap` 在源码里声明了**恰好十四种**（`types.ts`）。仓内个别文档曾写 “thirteen”，漏计了 `developer/message`——以源码为准，是十四。

| # | `type` | 是否进入模型表面 | `data` 要点 |
|---|---|---|---|
| 1 | `turn/start` | 否 | `{ turn }`；在认领输入或跑 pre-step **之前**打开；可能无 step 即关闭 |
| 2 | `turn/end` | 否 | `{ turn; reason: TurnEndReason }`；循环在 turn 边界**不等待** flush |
| 3 | `step/start` | 否 | `{ turn; step }`；一步 = 一次模型调用 + 其请求的工具执行 |
| 4 | `step/end` | 否 | `{ turn; step }` |
| 5 | `user/message` | **是** | `data` 本身即 `UserMessage`；直接人类提示、`inject` 合成上下文、或目标续轮——`content` 原样投影，靠 `source` 区分 |
| 6 | `developer/message` | **是** | `{ turn; step; message; headerSeq? }`；增量会话变更；含工具添加时 `headerSeq` 必填 |
| 7 | `system/message` | **是** | `{ turn; step; message: SystemMessage }`；首次接纳占用表面节点 0（即使内容为空）；`source.reset` 用于压缩后重建头节点；空系统节点留在表面但不产生模型消息 |
| 8 | `assistant/message` | **是** | `{ turn; step; message; stream; usage?; interrupted?: true }`；usage 与输出同行；流中被取消时可定稿已交付前缀并标 `interrupted: true` |
| 9 | `assistant/attempt` | 否 | `{ turn; step; stream }`；未提交表面的尝试（失败/重试/取消/流错误） |
| 10 | `tool/call` | 否 | `{ turn; step; callId; name; arguments: string }`；`arguments` 是模型给出的**原始 JSON 字符串**（未解析） |
| 11 | `tool/result` | **是** | `{ turn; step; message; error?; meta? }`；`error` 仅当 `message.isError === true` 时允许；`meta` 对核心不透明但必须 JSON 可序列化 |
| 12 | `request/header` | 否 | `{ header: EpochHeader; reason: RequestHeaderReason; startsSeries?: true }`；步内、派发前的完整头快照；`EpochHeader.system` 类型为 `never`——系统提示已迁至 `system/message` |
| 13 | `request/context` | 否 | 仅在路由、容量或系统提示更新模式变化时记录；**不参与**请求重建与头部相等判断 |
| 14 | `session/end-seed` | 否 | `{ inherited?: true }`；分隔继承前缀与之后的生命周期；带 `inherited: true` 的最后一个标记是当前会话的继承切点 |

`RequestHeaderReason = 'initial' | 'resume' | 'change' | 'series'`。退役的 `reason === 'fallback'` 在存储校验中会被拒绝。

五种表面合格类型是：`system/message`、`developer/message`、`user/message`、`assistant/message`、`tool/result`。只有它们在类型上被允许携带 `surfaceOp` / `sourceEventSeqs`；`assistant/message` 还**禁止** `sourceEventSeqs`（它内嵌自己的 provider 流）。`tool/call` 的写入方不是驱动循环直接写的，而是工具批在 `BatchSettlement.start` 里写入；对应 `tool/result` 在 `commit` 时带 `surfaceOp: 'append'` 与 `sourceEventSeqs: [callSeq]`。

把「修登录超时」按进这十四种里，对得上：失败的流式调用是 `assistant/attempt`，成功的是 `assistant/message`；工具意图与结果成对；用户插话仍是 `user/message`。每一种该留下的痕迹在词汇表里都有自己的类型。

---

## 四、生长与安全：65、声明合并、与 `ignorable`

十四种是核心闭包，不是全世界的尽头。插件通过 TypeScript 的 `declare module` 合并进 `SessionEventMap`，即可类型化地 `append` 新类型。本仓库生成的 `KNOWN_SESSION_EVENT_TYPES`（`known-event-types.ts`，由 `scripts/gen-persistence-catalog.ts` 生成、`pnpm run verify-persistence-catalog` 校验新鲜度）共 **65** 种（14 核心 + 51 仓内扩展）——压缩、重试、收件箱 splice、团队协作等都会以扩展事件留下痕迹。完整枚举见 [附录 A](../appendix/A-events-reference.md)。

这里要紧的是范式本身：

- **扩展靠声明合并**，不是运行时「注册一个字符串」。
- **读取安全不靠「我是否加载了某插件」**，而靠每条记录上的 `ignorable`：遇到未知类型且未标 `ignorable: true`，`validateStoredEvents` **必须拒绝重建**（`SessionFormatUnsupportedError`，文案含 “it was likely written by a newer harness”）——因为那条未知事件可能改变其余日志的解释方式。缺省为必需，意味着忘了标记只会过度拒绝（不便），而不会静默恢复一个被掏空的会话。
- `ignorable` 只管**未知事件类型**，不管任意嵌套载荷变化。
- 实时 `Session.append` 的参数里没有 `ignorable` 选项；`createAppendEvent` 只组装 `type/seq/time/data` 与表面元数据。写入 `ignorable: true` 的实时途径是 `appendPluginRecord`（实验通道）。seed/恢复路径可携带已标记的事件。

实验性 `plugin:${string}` 记录：语法受正则约束；写入强制 `ignorable: true`；不进入已发布的持久化模式；生产调用方被门禁限制在 `packages/experimental/`。V3→V4 迁移会把未知可忽略的旧事件重命名进 `plugin:` 命名空间。

另有 `MESSAGE_PROJECTION_EVENT_TYPES = { 'image/offload' }`：模型可见效果需要显式解释器的事件类型——它们不一定是表面事件，却能改写表面节点投影出的消息内容（卷四会回到图片卸载）。

曾有人考虑过「事件名注册表」。它被否决了：注册表既不能回答「省略是否安全」，又让离线读取依赖组合是否凑齐。把「必需 / 可忽略」印在记录自己身上，读取器才能在不理解载荷的情况下仍做出正确的拒绝或跳过。

---

## 五、`append` 提交路径上真正发生的事

### 5.1 两种调用形态

| 形态 | 签名 | 返回 |
|---|---|---|
| 单条 | `append(type, data, …opts)`，表面类型必传 `SurfaceIntent` | 已记录事件（含分配的 `seq`/`time` 与进入日志的 `data` 快照） |
| 批 | `append(inputs: readonly SessionEventInput[])`，每项 `[type, data, …opts]` | 同序的不可变已提交事件；**空数组不记事件**但仍检查写入资格 |

### 5.2 单条路径

一次单条 `append` 在 `session-store` 里并不是「推进数组再通知大家」。它要先保证：就算中途任何一环说不，日志也必须纹丝不动——不能留下半条事件、也不能先惊动观察者再发现表面不合法。关口按下面的顺序走过（**任一失败则日志不变**）：

1. **`publicationEntry()`**：会话是否仍允许发布（写入资格）。
2. **`snapshotAppend`**：`data` 与表面元数据经 `snapshotJsonValue`——不可序列化直接抛错（`session event "<type>" carries non-JSON-serializable data`）。只读取 `opts.surfaceOp` 与 `opts.sourceEventSeqs`，其余选项字段被忽略。快照期间调用方 getter 可能改变归属，故资格会**再查一次**。
3. **`createAppendEvent`**：`seq = SessionSeq(this.log.length)`，`time = Date.now()`，`deepFreeze` 整条事件，再跑该类型载荷的局部规范校验（`validateSessionEventData`）。
4. **`surfaceManager.validateNext`**：连续性、表面元数据、替换合法性、消息投影约束——下一篇的 Surface 在这里就已经挡在提交点前。
5. **在入日志之前**以 `emit` 模式解析 `session/event` 观察者快照；此处抛错（例如内部 dispatch 校验）则事件不入日志。
6. **提交点**：`this.log.push(event)` 与 `this.data.append([event])`。
7. 通知观察者；`finally` 清理 `appending`；若发布期间请求了 detach 且不在 dispatching，则执行 detach。

### 5.3 批路径的原子性

批 `append`（`#appendEvents`）更进一步：

1. 整批先逐成员快照；稀疏空洞或非 JSON 在成员下标处报错。
2. `startSeq = this.log.length`，成员 seq = `startSeq + index`（若快照期间 getter 已追加过，批接在其后）。
3. `surfaceManager.prepareBatch` 在**隔离折叠**上验证全部成员（允许批内前序成员互相引用，例如同批内后一条 replace 前一条）；任一非法 → 整批拒绝，日志与表面保持原样。
4. **先为所有成员收集监听器快照**；任一收集抛出 → 整组拒绝，无观察者被通知。
5. 再逐个 push 入日志与数据层——内存中的提交。

这就是「连续性合同与原子性绑在一起」的具体形状：不会出现「事件已入日志但表面已坏」或「批的前半截进了、后半截没进」。

只读数据实例上的 append 会抛 `SESSION_DATA_READONLY`。

---

## 六、持久化：格式 4、代际文件、flush 与检查点

内存提交和磁盘持久是分开的。若每次追加都同步卡在磁盘上，模型流式输出会被 I/O 拖成幻灯片；若完全不管刷盘，崩溃后修复又分不清「调用还没发出」还是「结果没写回来」。DSH 的折中是：实时路径不阻塞在磁盘 I/O 上，持久性由语义检查点在副作用边界上保证。

### 6.1 版本与文件名

`SESSION_FORMAT_VERSION = 4`（`types.ts`）。当前 Session 与持久化代码**只接受**该值；头部校验在版本不符时抛 `session header version must be 4, got …`。仓内个别 README 仍写 v3 / current——那是过时描述，以源码常量与文件名世代为准。

磁盘上当前代际文件形如：

- `session.v4.jsonl`
- 或 `session.v4.jsonl.zstd`（Zstandard 压缩）

路径落在 `<root>/<projectKey(cwd)|_no-cwd>/<encodeSegment(id)>/`。`encodeSegment` 把 id 单射编码为安全路径段（`.` → `~002E` 等）。规范文件名由 `CANONICAL_LOG_FILENAME` 匹配；临时名、大写、前导零、`\.v0`、单独的压缩后缀解析为非规范。

**代际文件不可变**：格式升级是发布新的 `session.vN`，不原地改写旧文件；旧读取器仍可读自己那一代，运行时选择最高代际。物理头部版本与文件名版本冗余一致，使发现阶段只看文件名即可分类。

同版本读取器保留早期表示：存储版本与当前版本相同时不跑相邻迁移链。仅当现有判别字段无法阻止不安全解释时才提升版本号。

相关包分工：`session-persistence`（后端无关句柄与 `validateStoredEvents`）、`session-persistence-jsonl`、`session-persistence-sqlite`（本文不展开）、`session-format` / `session-format-catalog` / `v0-to-v1`…`v3-to-v4` 迁移链、`session-data-persisted`、`session-checkpoint-policy`。

### 6.2 写路径与撕裂恢复

- `appendLines`：部分写入或同步失败时**恢复先前文件大小再抛出**——因为游标未变会重试该批次，残留部分字节会造成重复序号。
- 每批 `fsync`：文件要么是完整批次序列，要么尾部可被识别为撕裂。
- 崩溃后：不完整的末尾原始行被丢弃；撕裂的末尾 Zstd 帧只贡献其完整解码的 JSONL 记录；写句柄在首次新批次前截断撕裂字节并持久重写恢复记录。
- 实时路由：`session/event` → 后台 enqueue（失败仅告警、缓冲保留）；`session/flush` → drain + flush；`session/disposed` → close。

### 6.3 flush 与语义检查点

`SessionHandle.append` 解析只表示批次已接受、有序、对本实例可读；**只有解析的 `flush` 承诺崩溃后仍在**。`SessionStore.flush` 是唯一 flush 入口，分发被等待的 `session/flush`。

`session-checkpoint-policy` 在副作用边界上强制前置持久化：

| 钩子 | 行为 |
|---|---|
| `llm/stream` | 带 `sessionId` 且会话存活时，先 flush 再产出首个块；检查点拒绝则阻止适配器派发 |
| `tools/execute` | 仅顶层调用（无 parent）在工具体之前 flush；若此后已中止，返回 `TOOL_ABORTED_BEFORE_DISPATCH` |
| `agent/pre-step` | 每个请求前 flush 上一步已提交内容 |

失败关闭：模型与工具副作用边界上检查点失败时不调用下游。这正是崩溃修复能区分「未开始」与「结果未知」的前提——`tool/call` 若已持久，重启后才知道调用可能已执行。

`turn/end` 本身不等待 flush；在 `whenIdle()` 之后读存储的消费者自行 flush。

### 6.4 单写者与未知类型

写句柄认领在所属后端实例内排除第二个写入方；内核锁（`session.lock` 上非阻塞 `flock(2)`，Windows 为命名信号量）排除其他实例。崩溃持有者的锁随进程消失。

读取时：未知且未 `ignorable` 的类型拒绝；退役的必需形态（如 `request/header.header.system`、旧 PTC 标签）即使出现在较早畸形行之后也会拒绝文件。

---

## 七、回到那场运行

现在可以用日志的语言重述「修登录超时」的开场，而不再借用可变数组：

- 初始 `system/message` 入日志（并将在表面上占据节点 0）。
- 用户第一条 `user/message`。
- `turn/start` → `step/start` → 派发前的 `request/header`（`reason: 'initial'`）→ 流式结果定稿为 `assistant/message` → 两条 `tool/call` → 两条 `tool/result` → `step/end` → …
- 中段那次失败的流：`assistant/attempt`；成功的那次：`assistant/message`。
- 整场运行结束时，磁盘上是一条可按 `seq` 回放的 v4 JSONL——在副作用边界上被检查点刷过——不是一份被 splice 过无数次的 `messages[]`。

真相有了安放之处。但模型下一次请求要的，仍然是一份线性的 `Message[]`。日志只追加、不改写——那份线性视角从哪里来？若压缩、若系统提示词变更，视角要变，却又不能擦掉真相——替换如何发生？

下一篇：Surface。
