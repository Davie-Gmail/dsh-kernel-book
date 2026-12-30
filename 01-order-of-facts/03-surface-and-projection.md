# Surface 投影：真相与视角分离

日志只追加、永不改写——上一篇把真相安顿好了。模型每次请求要的，却仍是一份干净、线性、符合协议的 `Message[]`。

这两件事不能再挤回同一个可变数组里。于是在不可变日志之上，必须另有一层：**从日志投影出来的、专门对模型负责的有序视图**。DSH 把它叫做 Surface。

源码开篇那句话写得很干脆（`packages/core/session/src/surface.ts`）：

> Surface layer on top of the session event log: an ordered view of events that produce LLM messages. The append-only log remains the source of truth.

该模块刻意保持无 `node:` 导入——`types.ts` 再导出它，Web 客户端会导入同一入口。

---

## 一、表面是什么，不是什么

Surface 在运行时就是一串有序的事件 `seq`（`nodes`）。每一个仍「露在表面上」的节点，对应一条将来会进入模型消息列表的日志事件。

读接口 `SessionSurface` 还暴露：

| 字段 | 含义 |
|---|---|
| `nodes` | 当前表面节点 seq 列表 |
| `systemNodes` | 系统节点（**含内容为空的系统节点**） |
| `replaceGeneration` | 已提交的位置替换计数 |
| `contentGeneration` | 替换 + 插件消息投影变更计数（也是 `deriveMessages` 缓存键） |

它不是第二份真相。真相仍在整条日志里——包括 `turn/start`、`assistant/attempt`、`tool/call`、`request/header` 这些**从不进入表面**的事件。Surface 只回答一个窄问题：**此刻若要调用模型，该按什么顺序、取哪些事件来生成消息？**

五种类型有资格进入表面（运行时 `SURFACE_EVENT_TYPES` 与类型层 `SurfaceEventType` 一致）：

- `system/message`
- `developer/message`
- `user/message`
- `assistant/message`
- `tool/result`

资格不等于「一定在表面上」。判定函数分两层：`isSurfaceEligibleType` 只看类型；`isSurfaceEvent` 要求类型合格 **且** `surfaceOp !== undefined`。一条合格事件必须带着合法的 `surfaceOp` 才能被接纳；即便接纳过，也可能被后来的 **replace** 阴影遮蔽——日志里它还在，表面上它不再占位。

`assistant/attempt` 故意不在这五者之中：失败与重试的原始流留在日志里供审计，却不进模型历史。上一篇现场里那次网络抖动，落成的正是 attempt；成功的那次才是带 `surfaceOp: 'append'` 的 `assistant/message`。

---

## 二、`surfaceOp`：append 与 replace

表面意图只有两种形状（`types.ts`）：

```ts
type SurfaceOp =
  | 'append'
  | { op: 'replace'; startSeq: SessionSeq; endSeq: SessionSeq }
```

**`append`**：加到表面尾部。用户消息、定稿的助手消息、工具结果，日常都走这条路。

**`replace`**：用**本条新事件**替换当前表面上从 `startSeq` 到 `endSeq`（**闭区间**）的那一段节点。两端都必须是当前表面节点；`startSeq === endSeq` 时替换单个节点。被替换的节点并没有从日志删除——它们只是被阴影盖住，不再参与模型视野。运行时判定 `isReplaceOp` 要求对象恰有三键 `op/startSeq/endSeq`，`op === 'replace'`，两端均为非负安全整数。

压缩正是靠 replace 活下来的：摘要事件入日志，表面把大段旧节点换成新节点；审计仍可沿 `seq` 走回被遮蔽的原文。具体阈值与事务顺序是卷四的事——这里只需看清机制：**不删真相，却能重塑视角**。

### `sourceEventSeqs`

`SurfaceIntent` 要求：`assistant/message` **禁止**携带 `sourceEventSeqs`；其余表面类型可选，语义为「完整的、非空的已知更早来源事件 seq 集合」。

`assertSourceEventReferences` 的约束很严：

1. `assistant/message` 若携带 → 抛错（embeds its source stream）。
2. 存在时必须是非空数组、元素为非负安全整数、不得重复。
3. 必须引用**更早**事件（`source >= event.seq` 非法）。
4. replace 时，每个被遮蔽的表面节点都必须出现在该集合里，否则 `surface replace: sourceEventSeqs must include every shadowed surface node`。

存储态编码（`seq-ranges.ts`）：若列表严格递增，长度 ≥ 3 的连续段可编码为 `[start, end]` 闭区间对；解码要求 `start <= end`，含区间时结果须严格递增。

局部采纳（`validateSurfaceMetadata` / `adoptSessionEvent`）只检查元数据自身（replace 端点须更早、source 引用规则），**不**检查日志成员关系或表面位置——那是折叠阶段的事。

---

## 三、折叠：从日志到表面

实现上，`foldSurface`（完整一遍）与 `SurfaceManager`（增量，支撑 `session.surface`）共享 `planSurfaceEvent` → `applySurfacePlan`。

折叠不是「看见表面类型就塞进列表」。它要先确认序号还能接上，再确认元数据合法，再确认开发者消息没有引用一个还不存在的请求头——**顺序本身就是契约**，前面的失败必须让后面的计划根本不会发生。`planSurfaceEvent` 大致按这个次序走：

1. **`seq` 连续性**：`event.seq !== expectedSeq` → `session event seq … is not contiguous`。
2. **`validateSurfaceMetadata`**。
3. **`assertDeveloperHeader`**：`developer/message.headerSeq` 必须引用更早的 `request/header`；每个 `tool-addition` 必须在该头部 `tools` 中恰有一个同名定义，且定义含字符串 `description` 与对象 `parameters`；`deferLoading` 若存在必须为 `true`。
4. 若存在注册的消息投影且类型匹配 → `{ kind: 'project' }`。
5. 否则若类型在 `MESSAGE_PROJECTION_EVENT_TYPES`（如 `image/offload`）中却无解释器 → 抛「requires a message projection; load its owning plugin…」。
6. 无表面操作 → 无计划（纯日志事件）。
7. `'append'` → 追加计划。
8. replace → 在当前 `nodes` 中定位区间，取出 `shadowedSeqs`，再跑 `assertSourceEventReferences`、`assertToolResultRewrite`、`assertSystemHeadRewrite`。

`applySurfacePlan`：

- append：`nodes.push(seq)`
- replace：`nodes.splice(…, seq)`；`replaceGeneration++`；`contentGeneration++`
- project：写入 `projectedMessages`；`contentGeneration++`

**替换的附加结构约束**：

- **`assertToolResultRewrite`**：`tool/result` 的表面替换必须恰重写**一个**当前节点，且该节点也是 `tool/result`；除 `message.content` 外，其余 data 必须深度相等（只允许改内容）。
- **`assertSystemHeadRewrite`**：若替换从表面索引 0 开始且节点 0 是 `system/message`，则替换者必须是 `system/message` 且**只覆盖该节点**；之后的系统节点不受此保护，压缩区间可以遮蔽它们。

批接纳 `prepareBatch`：若所有成员都是无表面操作或纯 `append` 且无消息投影，直接在当前状态上规划；否则**复制折叠状态**，在副本上依次规划并应用，全部成功后才返回「待入日志后采纳」的回调——与上一篇批 append 的原子性咬合。

未知类型且 `ignorable: true`：保留不透明表面元数据，**不影响表面**。

人类转录（transcript）与模型表面是刻意分开的两条线：UI 可以渲染更多过程细节；模型只看见 Surface 折叠之后的那条链。卷一开篇那个「人要看的过程和模型要看的历史拧成一股」的缝隙，在这里被结构性地拆开了。

---

## 四、从 Surface 到 `Message[]`：`deriveMessages`

表面节点仍是日志事件。发给模型之前，还要确定性转换成协议消息列表。`Session.deriveMessages()` 的文档说得很直：

> The surface is the single source of derived history: every message-producing append records its `surfaceOp`, so a raw event with no marker (a chunk, a turn boundary) is correctly absent, and a compaction `replace` deletes the shadowed nodes from the derivation.

实现按 `contentGeneration` 缓存：纯尾部增长只投影新增节点；替换或消息投影使代际变化则整体重建。每次返回**新数组快照**；其中的 Message 对象共享且深冻结。

投影规则必须是确定性的：同一条表面节点序列，永远得到同一份 `Message[]`，不能偷偷读取表面之外的可变状态。单事件投影 `deriveEventMessage` 的取舍如下——

| 事件 | 结果 |
|---|---|
| `projectedMessages` 中有该 seq | 返回投影消息 |
| `user/message` | `event.data`（本身即消息） |
| `system/message` / `developer/message` / `assistant/message` | `message.content.length === 0` → `null`（不产生模型消息），否则 `event.data.message` |
| `tool/result` | `event.data.message` |
| 其他 | `null` |

因此：空的系统节点可以留在表面上占位（尤其是节点 0），却不必向模型发出空字节；turn/step 边界、chunk、attempt、`tool/call`、`request/header` 自然缺席于派生历史。

**消息投影（Message projection）**是另一条不改节点、只改内容的通道：插件注册 `SessionMessageProjection`，声明其解释的事件类型（`@messageProjection`），`project(event, context)` 返回按原始 seq 键控的已变更消息副本。同一类型重复注册抛错；折叠遇到未注册解释器的投影类型则拒绝。已知实例是 `image/offload`——把大图从消息里卸走、留下句柄，而不把表面节点结构拆掉。卷四会回到卸载阈值与 `IMAGE_OFFLOAD_REQUIRED`。

历史重建辅助（`buildHistory` 一类）还会做工具配对修复等规范化，但**发往模型的主路径以 Surface + `deriveMessages` 为准**。

---

## 五、系统提示词为什么也必须进日志

读到这里，一个尖锐的问题通常会冒出来：

> 用户消息、助手消息、工具结果进日志我懂。系统提示词不是启动时配好的静态字符串吗？为什么要写成 `system/message` 事件？`request/header` 又是什么？

因为模型**看得见**它们，而 DSH 认一条铁律：

**Model-visible ⟺ logged**

凡是进入某次模型请求、能影响模型输出的东西，必须先在日志里留有可回放的痕迹；任何一次历史请求，都应该能**仅凭日志**精确重建。若系统提示词只活在进程内存的配置对象里，压缩之后谁改过指令、何时改过、模型当时到底看见哪一版，全都会变成不可核对的口头传统。

### 5.1 `system/message` 与分段装配

系统提示词被切成若干 **sections**（各有 name / 文本 / 可选 order / 可选自定义 replacement 措辞）。`SystemPrompt` 维护已提交状态，并在每步模型尝试前通过 `systemUpdates` 算出要写入的事件：

- **日常增量（`append`）**：段新增、文本变化、order 变化、退役。文本变化的段会前置取代提示语（默认 `The following replaces the earlier instructions from <name>.`；变空则为 `The earlier instructions from <name> no longer apply.`）。若消息为空且表面尚无节点，会先写一条**空内容**系统消息，以预留头节点。
- **重建（`rebuild`）**：由 `needsRebuild` 触发——典型来源是 `compaction/summary`，或遇到无 `source.sections` 的系统消息。重建步骤：
  1. 对 `systemNodes` 中除头节点外的每个后续非空系统节点，追加一条空内容系统消息，`replace` 掉该节点（清空）；
  2. **最后**写头节点：存在则 `replace` 头节点，否则 `append`。注释写明：头重置放在最后，好让中断的清理保持 pending——中途崩溃后 `needsRebuild` 仍为真，下次尝试会再重建。

`replaceSystemPrompt` 在已有提交段时还会先写整段取代提示语（无有效指令 / complete 模式 / 部分 sections 三种措辞）。**complete 模式切换**产生的是带 `reset: true` 的**追加**消息（在尾部）；**压缩后重建**则改写头节点——两者都让投影从空集开始重建已提交段，但表面操作不同。

同一步内重试：`systemUpdates(!firstAttempt)`——若 `retry && !needsRebuild`，返回空数组，不重复追加普通增量；若重试之间发生了压缩（`needsRebuild`），则提交重建。

每个贡献占一个 trim 后的文本块；块之间的分隔由适配器负责。

### 5.2 `request/header` 与 `request/context`

**`request/header`** 在步内、派发模型之前写入日志。它是完整的请求头快照（`EpochHeader`：`config`、`adapterDefaults?`、`tools?`；**`system?: never`**——系统提示已迁走）。`reason` 为 `initial | resume | change | series`；可选 `startsSeries: true`。它**不进表面**，但进日志——因为重建「当时到底用什么头把请求打出去」需要它。最新快照用于重建请求头。

**`request/context`** 只在 provider / model / contextWindow / systemPromptUpdate 等字段相对上次变化时记录，不参与请求头相等判断，也不进表面。

把系统提示词和请求头逐出「日志外的特权配置」，代价是多写几类事件；换来的是：回放、分叉、压缩后重建、审计「模型当时看见什么」，全部回到同一条河上。

---

## 六、提交点上的表面校验（与上一篇咬合）

上一篇写过：`append` 在真正 `log.push` 之前，会先走 `surfaceManager.validateNext`（单条）或 `prepareBatch`（批）。表面合法性与日志连续性绑在同一原子提交上——不会出现「事件已入日志但表面已坏」的中间态。

类型不合格却带 `surfaceOp` → 抛错；合格却缺 `surfaceOp` → 拒绝接纳为表面事件。replace 区间不在当前表面、`sourceEventSeqs` 未盖全、tool/result 改了不该改的字段、系统头被非系统消息从索引 0 替换——全都在入日志前被挡下。

---

## 七、卷一收束：两根承重柱

回到「修登录超时」那场运行，现在可以同时用两种眼睛看它：

**日志的眼睛**：每一条 `turn/start`、`assistant/attempt`、`tool/call`、`request/header`、成功的 `assistant/message`、`tool/result`、用户插话、日后的压缩事件，都按 `seq` 躺在 v4 JSONL 里，经检查点刷过，不可篡改。

**表面的眼睛**：模型每次只看见 `nodes` 折叠后的那条链——失败的 attempt 不在上面；空系统头可以占节点 0 却不产生空消息；压缩用 replace 换掉大段历史后，头节点上的系统指令经 rebuild 仍在；`contentGeneration` 变了则 `deriveMessages` 整段重投影；人类 UI 仍可另绘过程，不必把噪声塞进模型窗口。

两根柱子立住了：**只追加的事实源**，以及 **从它投影出的模型视角**。下一卷要问的是：这些事件按什么节拍被写出来？轮与步如何嵌套？用户在中途插话时，输入在哪个边界被认领？流式输出与重试如何既留下 attempt、又只让成功的消息上表面？

时间，该出场了。
