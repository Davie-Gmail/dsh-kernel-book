# 附录 A · 事件速查

基线：`deepseek-harness@5cbf6b8d`。

翻到这里，多半是在日志里看到了一个不熟悉的类型名，或者想确认某个名字到底会不会落盘、会不会进模型视野。所以这份速查先把词汇分成几层，再逐层列出每一种事件的载荷、写入方和它在表面上的身份。

## 0. 三层词汇与一条边界

| 层 | 载体 | 是否入会话日志 | 声明位置 |
|---|---|---|---|
| 核心会话事件 | `SessionEventMap`（核心包声明的 14 个键） | 是 | `packages/core/session/src/types.ts:282-428` |
| 仓库内扩展会话事件 | 各包 `declare module '@deepseek-ai/dsh-session/types' { interface SessionEventMap { … } }` | 是 | 见 §2 |
| 已知类型集合 | `KNOWN_SESSION_EVENT_TYPES`（生成物，65 = 14 + 51） | — | `packages/core/session/src/known-event-types.ts:22-88` |
| 实验性 `plugin:` 记录 | `PluginRecordMap` | 是（恒 `ignorable: true`，但不属于 `SessionEventMap`） | `types.ts:529-554`；见 §5 |
| 进程内协调事件 | Cordis `Events`（`agent/*`、`tools/*`、`session/*` 等） | **否** | 见 §3 |

边界：事后（恢复、冷读、分叉、导出、遥测）仍需成立的事实，只能是会话事件。进程内协调事件只在当前进程、当前监听器集合内有效。

计数核对：`known-event-types.ts` 第 23–87 行共 65 个字符串，去重后仍为 65；65 个键各有唯一的生产声明处。生成目录 `docs/persistence-catalog.md` 把五种表面事件标为 “surface”，其余 60 种标为 “log-only”。

### 判定「是否进入模型表面」的三个机制

1. **表面合格类型**：`SURFACE_EVENT_TYPES = { system/message, developer/message, user/message, assistant/message, tool/result }`（`packages/core/session/src/surface.ts:50-56`）。只有这五种可以带 `surfaceOp` 成为表面节点。
2. **单事件消息推导** `deriveEventMessage`：`user/message` 返回 `event.data`；`system/message`、`developer/message`、`assistant/message` 在内容为空时返回 `null`；`tool/result` 返回 `data.message`；其余类型返回 `null`。若该 seq 已有投影消息（如 `image/offload` 改写过），优先返回投影后的消息。
3. **消息投影事件**：`MESSAGE_PROJECTION_EVENT_TYPES = { 'image/offload' }`。它本身不是表面节点，但折叠时改变既有节点的投影消息。找不到已注册的解释器时抛出 `session event "image/offload" requires a message projection; load its owning plugin or supply its projection definition`。

下表「表面/投影」列取三值：**表面**（可成节点）、**消息投影**（非节点，改写既有节点内容）、**仅日志**（不进入模型历史；可能被某个会话投影单元折叠为 UI/宿主状态）。

注意区分两种「投影」：**模型消息投影**是表面折叠、`deriveEventMessage` 与消息投影解释器，决定模型看到什么；**会话投影单元**（`SessionProjectionMap`）是各包声明的宿主/UI 状态折叠，如 `inbox`、`modelSelection`、`title`、`todos`、`goal`、`plan`、`permissions`、`agentPreset`、`workingDirectory`、`actionCards`、`agentTeam`、`subagentCatalog`，以及 `sandboxMode`、`approvalState`、`messageFeedback`。仅日志事件通常在这一层被消费。

---

## 1. 核心 14 种

「写入方」中的 repair、fork、格式迁移、导入属于构造事件（直接生成带 seq 的事件对象作为 seed 或尾部闭合），不经 `Session.append`。导入 seed（`packages/account/deepseek-chat-import/src/conversation.ts`）直接构造 `turn/*`、`step/*`、`system/message`、`user/message`、`assistant/message`、`tool/call`、`tool/result`。

| # | 事件 | 载荷关键字段 | 表面/投影 | 主要写入方 | 含义 |
|---|---|---|---|---|---|
| 1 | `turn/start` | `{ turn }` | 仅日志 | 驱动 `agent-loop/src/agent.ts:324`；导入 seed `deepseek-chat-import/src/conversation.ts:207` | 打开轮；轮号 = 上一轮 + 1。在认领排队输入、运行 pre-step 之前写入，所以被拒绝或空输入的轮也有 `turn/start` |
| 2 | `turn/end` | `{ turn; reason: TurnEndReason }` | 仅日志 | 驱动 `agent.ts:410`（`finally` 中写入，保证每条退出路径都闭合）；repair 合成 `session/src/repair.ts:96`；迁移 `session-format-v1-to-v2/src/migration.ts:405`、`v3-to-v4/src/migration.ts:69`；导入 seed `conversation.ts:254` | 轮结局；`reason` 见[附录 B](./B-states-and-errors.md)。驱动在轮边界不等待 flush |
| 3 | `step/start` | `{ turn; step }` | 仅日志 | 驱动 `agent.ts:348`；导入 seed | 一步 = 一次模型调用 + 它请求的工具执行；pre-step 之后才写入 |
| 4 | `step/end` | `{ turn; step }` | 仅日志 | 驱动 `agent.ts:375`（步的 `finally`）；repair `repair.ts:94`（开放步先于开放轮闭合） | 关闭步；步抛错时也写 |
| 5 | `user/message` | `data` 本身即 `UserMessage`（`id`、`content`、`source`，role 固定 `user`） | **表面** | 驱动 `agent.ts:449`（运行时上下文投影占位处）、`:453`（pre-step 接纳的消息）、`:458`（上下文未在占位处接纳时补写），均 `surfaceOp: 'append'`；压缩摘要替换 `compaction-basic/src/region.ts:512`（`surfaceOp: { op: 'replace', startSeq, endSeq }`，`sourceEventSeqs: [startEvent.seq, summaryEvent.seq, ...shadowedSeqs]`） | `content` 原样投影；人类提示、`agent.inject()` 合成的上下文、运行时上下文、外围 pre-step 注入、目标续轮、压缩摘要，都靠 `source.kind` 区分 |
| 6 | `developer/message` | `{ turn; step; message: DeveloperMessage; headerSeq? }` | **表面** | 驱动 `agent.ts:682`，条件为相对基线头部存在工具增删；`headerSeq` 仅在有新增工具时附带 | 会话中途的增量变更（当前为工具添加/移除，`content` 含 `tool-addition` / `tool-removal` 块）；空内容不产生模型消息 |
| 7 | `system/message` | `{ turn; step; message: SystemMessage }`，`message.source` 可带 `complete`、`reset`、`sections` | **表面** | 驱动 `agent.ts:442-444`，逐条写入 `assembly.systemUpdates(!firstAttempt)` 返回的 `{ message, intent }`；重试只写其间压缩所要求的重建 | 首次被接纳的装配占据表面节点 0；`source.reset` 替换已提交的系统状态；空系统节点留在表面但不产生模型消息 |
| 8 | `assistant/message` | `{ turn; step; message: AssistantMessage; stream: AssistantStreamRecord[]; usage?; interrupted?: true }` | **表面** | 驱动 `agent.ts:487`、`:558`（`surfaceOp: 'append'`；类型上禁止 `sourceEventSeqs`） | 派生历史使用此事件；流中取消时定稿已交付前缀并标 `interrupted: true`；空内容不注入模型转录 |
| 9 | `assistant/attempt` | `{ turn; step; stream }` | 仅日志 | 驱动 `agent.ts:505,511,528` | 未提交表面消息的一次尝试（失败、重试、取消、流错误）的原始流留痕 |
| 10 | `tool/call` | `{ turn; step; callId; name; arguments: string }` | 仅日志 | 工具批调度 `tools/src/batch.ts:247`（`BatchSettlement.start`，仅当 `input.log !== undefined`） | 模型请求的调用；`arguments` 为模型产出的原始 JSON 字符串。调用本身不在表面；模型在历史中看到的调用是同一步 `assistant/message` 里的 `tool-call` 块【推断】 |
| 11 | `tool/result` | `{ turn; step; message; error?: { name; code; reason? }; meta? }` | **表面** | 批调度 `batch.ts:256`（`commit`，`surfaceOp: 'append'`，`sourceEventSeqs: [callSeq]`）；驱动步失败恢复 `agent.ts:363-368`；repair `repair.ts:179-193`；剪枝替换 `compaction-tool-result-pruner/src/index.ts:165`（`surfaceOp: replace` 单节点，`sourceEventSeqs: [seq]`） | 模型可见的工具结果；`error` 只在 `message.isError === true` 时允许；`meta` 对核心不透明 |
| 12 | `request/header` | `{ header: EpochHeader; reason: 'initial' \| 'resume' \| 'change' \| 'series'; startsSeries?: true }`；`EpochHeader = { config; adapterDefaults?; tools?; system?: never }` | 仅日志 | 驱动 `agent.ts:659`（首次：基线为空则 `initial`，否则 `resume`）、`:666`（`change`）、`:672`（`series`） | 最新完整快照重建请求头（`Session.requestHeader()`）；也是 `developer/message.headerSeq` 的引用目标 |
| 13 | `request/context` | `{ provider; model; contextWindow?; systemPromptUpdate?: 'in-history' }` | 仅日志 | 驱动 `agent.ts:704`，仅当任一字段与上一条不同 | 路由元数据；不参与请求重建与头部相等判断 |
| 14 | `session/end-seed` | `{ inherited?: true }` | 仅日志 | 仅 `Session` 构造器 `session-store/src/index.ts:278,280` 与 `buildForkSeed`（`session/src/fork.ts:23-28`，带 `inherited: true`） | 分隔继承/恢复历史与其后的生命周期工作；最后一个带 `inherited: true` 的标记是当前会话的继承切点。类型注释明言 `Session.append` 不拒绝其他写入方，插件若写入会把其前的实时括号误判为 seed 历史，**不得由插件写入** |

核心事件恰为 14 种，含 `developer/message`；仓内个别文档写「十三种」，以源码为准。

`session/end-seed` 的构造器规则（`session-store/src/index.ts:271-281`）：新建且带 fork 继承前缀的子会话，在继承切点写一条带 `inherited: true` 的记录；restore，或无 fork 谱系且数据非空的新建，在末尾不是 `session/end-seed` 时追加普通标记 `{}`；空数据保持为空。

---

## 2. 全仓 65 种：按声明包分组

核心的 14 种在上一节已经列全。其余 51 种由各个包经声明合并加入，下面按声明它们的包分组；同一个包声明的事件往往由同一处代码写入，按包查比按名字查更快找到写入方。

### 2.1 `packages/core/agent`（2）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `agent/inbox/spliced` | `{ target: 'next-turn' \| 'next-step'; start; removedCount?; inserted: UserMessage[]; outcome?: 'canceled' }` | `agent-loop/src/inbox.ts:309` | 仅日志；投影单元 `inbox` | 收件箱持久待处理列表的一次规范化 splice。声明注释说明，投影注册表在 `Session.append()` 返回前应用已提交事件，收件箱实时通知在提交之后发出。被移除且按丢弃处理时，随后发出进程内 `agent/inbox/discarded` |
| `model/selection` | `{ provider; model; reasoningEffort? }` | `agent/src/model-selection.ts:115`；子代理建立时 `subagent/src/manager.ts:1030` | 仅日志；投影单元 `modelSelection` | 从下一次模型步起生效的完整模型选择，直到更晚的选择；不进入派生历史 |

### 2.2 `packages/core/tool-registry-ptc`（2）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `tool/ptc-dispatch-start` | `{ rootCallId; parentCallId; subCallId; name; arguments }` | `ptc.ts:637` | 仅日志 | `run_code` 程序内一个子调度**开始执行**（调度器真正启动时写）；排队中被放弃的调用不留记录；`subCallId` 形如 `<parent>:ptc:<n>` |
| `tool/ptc-dispatch` | 上者 + `{ isError; content; meta?; error? }` | `ptc.ts:610` | 仅日志 | 子调度**结算**，每个已开始的子调用恰有一条（含中止，中止为 `isError` 结果）；`deriveMessages()` 忽略它。写入前可由进程内 waterfall `tools/ptc-dispatch-log` 替换日志副本的 content |

### 2.3 `packages/compaction`（5）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `compaction/start` | `{ compactionId; sourceCommandId?; turn: number \| null }` | `compaction-basic/src/region.ts:211` | 仅日志 | 压缩开始并持锁直到 `compaction/end`；有编号的 `turn` 表示包含于该开放轮，`null` 表示轮间手动事务 |
| `compaction/summary` | `{ compactionId; sourceCommandId?; summary: ContentBlock[]; shadowedRange: { start; end }; shadowedSeqs; shadowedTokenCount; provider; model; maxTokens?; usage?; rawOutput?; llmStreamCall?: true }` | `region.ts:497` | 仅日志 | 摘要及其输入、模型调用事实；**紧随其后**的 `user/message`（replace）才执行表面替换，这一相邻关系是契约 |
| `compaction/prune` | `{ shadowedRange; shadowedSeqs; shadowedTokenCount }` | `compaction-tool-result-pruner/src/index.ts:160` | 仅日志 | 无模型剪枝替换的「影子价格」记录；替换必须在其后同步紧邻追加（一条 `tool/result` replace） |
| `compaction/end` | `{ compactionId; sourceCommandId?; turn; error? }` | `region.ts:238,246` | 仅日志 | 压缩结束、释放锁；`error` 记录不成功的尝试，失败时为 `errorChain(error)` |
| `image/offload` | `{ targets: { seq; imageIndexes: number[] }[] }` | `compaction-image-offload/src/image-offload.ts:44` | **消息投影** | 见 §6 |

### 2.4 `packages/llm/llm-retry`（2）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `llm/retry` | 联合：`mode: 'normal'` 含 `maxRetries`，`mode: 'always'` 无；公共字段 `retryId; turn; step; provider; policyKey; retry; delayMs; failure: LlmFailure` | `llm-retry/src/index.ts:185` | 仅日志 | 一次失败请求尝试之后排定的重试，写在等待之前；不产生模型消息 |
| `llm/retry-started` | `{ retryId; turn; step; retry }` | `index.ts:187` | 仅日志 | 重试等待成功结束、下一次请求尝试开始之前写入 |

### 2.5 交互与权限 `packages/interaction`（7）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `approval/asked` | `{ id; toolName; callId?; reason? }` | `user-approval/src/index.ts:253` | 仅日志 | 审批问题；与随后必有的 `approval/decided` 以 `id` 配对 |
| `approval/decided` | `{ id; outcome: 'allowed-once' \| 'rejected' \| 'cancelled' \| 'unavailable' }` | `index.ts:260` | 仅日志 | 每次提问恰有一条；结果为决定、取消，或失败闭合的 `'unavailable'` |
| `approval/policy` | `{ policy: 'ask' \| 'never'; source?: 'delegation' }` | `index.ts:122`；子代理委派种子 | 仅日志；投影单元 `approvalState` | 会话审批策略切换；最后一条为会话覆盖；`source: 'delegation'` 表示委派时种入子会话的覆盖 |
| `permission/preset` | `{ preset: string }` | `permission-presets/src/index.ts:509,534,542`；子代理 | 仅日志；投影单元 `permissions` | 所选权限预设这一持久用户意图（仅 `current !== name` 时写入）；具体旋钮事件（`sandbox/mode`、`approval/policy`）在同一轮随后写入并控制执行 |
| `command/run` | `{ commandId; name; args?; source: CommandSource }` | `commands/src/index.ts:373`（经 `appendLifecycle`） | 仅日志 | 已解析的斜杠命令进入处理器；`args` 在定义设置 `recordInput: false` 时缺省；不开轮、不强制 flush |
| `command/done` | `{ commandId; kind: 'success' \| 'error'; text?; sourceEventSeq? }` | `index.ts:380,436` | 仅日志 | 配对命令结算（处理器抛出或附件接纳失败时经 `settleThrown` 写入 error）；成功命令可用 `sourceEventSeq` 指向更早的权威领域事件 |
| `action-cards/decision` | `{ cardId; action; phase; data? }` | `action-cards/src/index.ts:354` | 仅日志；投影单元 `actionCards` | 卡片关闭或记录进度；同一卡片以最新事件为准 |

### 2.6 沙箱、计划、预设、工作目录（5）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `sandbox/mode` | `{ mode: 'read-only' \| 'workspace-write' \| 'danger-full-access'; source?: 'delegation' }` | `sandbox-policy/src/session-mode.ts:54`；子代理 | 仅日志；投影单元 `sandboxMode` | 会话沙箱模式切换；最后一条为覆盖 |
| `plan/mode` | `{ active: boolean }` | `plan-mode/src/index.ts:497,513`；sidechat 分叉写 `{ active: false }` | 仅日志；投影单元 `plan` | 整值替换，最后一条胜出 |
| `agent-preset/selected` | `{ agentPreset: string }` | `agent-preset-registry`、`api/session-controller`、子代理 | 仅日志；投影单元 `agentPreset` | 恢复或分叉据此重建同一组合 |
| `workspace-root/change` | `{ cwd; host?: { id; cwd } }` | `working-directory/src/index.ts:196,254`；`tool-exec-host` | 仅日志；投影单元 `workingDirectory` / `workingDirectoryHost` | 宿主移动会话目录，或选择后续工具调用的执行宿主；无 `host` 表示本地宿主；不可变头部保留原始项目 |
| `working-directory/change` | `{ cwd }` | **无当前写入方**（`@deprecated`） | 仅日志 | 旧版本中模型可移动目录时的记录（声明标 `@deprecated No writer records this event`）；读取方忽略，含此事件的会话在原项目或最后一条 `workspace-root/change` 的目录中恢复 |

### 2.7 会话标题与日志投递（3）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `session/title` | `{ title; messageSeqs: SessionSeq[]; source }`，`source` 为 `{ kind: 'fallback' }`、`{ kind: 'provider'; provider; model? }` 或用户重命名 | `session-title/src/index.ts` 多处；sidechat | 仅日志；投影单元 `title` | 最新胜出的标题快照；用户显式重命名会钉住标题 |
| `session/title-llm-request` | `{ titleProvider; messageSeqs; route; system; messages; maxTokens; reasoningEffort? }` | `session-title-llm/src/index.ts:273` | 仅日志 | 标题模型请求的派发前记录，使辅助请求可从日志重建 |
| `session-log-deepseek/delivery-accepted` | `{ sessionId; sessionFormatVersion?; throughSeq }` | `session-log-deepseek/src/index.ts:300` | 仅日志 | 配置的端点已接受一次截至 `throughSeq` 的投递；继承的 fork 标记保留父会话 id |

### 2.8 反馈（3）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `feedback/record` | `{ text?; category? }` | `command-feedback/src/index.ts:61` | 仅日志 | 一条关于本会话的人类评语，与触发方式无关，不进入模型上下文 |
| `feedback/message-put` | `{ sessionId; item }` | `message-feedback/src/index.ts:169`，随后等待 flush | 仅日志；投影单元 `messageFeedback` | 对某条消息的评分/备注（新建或更新）；经 `live.append(event.type, event.data)` 写入，随后等待 `ctx.sessions.flush`；内容不变的空操作不写 |
| `feedback/message-delete` | `{ sessionId; messageId }` | `index.ts:188` | 仅日志 | 删除一条当前反馈；目标不存在时不写事件；日志中更早的评分仍保留 |

### 2.9 目标、待办、作业、交付物（6）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `goal/change` | `GoalChangeMeta`：快照 `{ kind: 'goal/change'; version: 1; operation; goal; roundsStarted; createdAt; updatedAt }`，或清除墓碑 `{ …; operation: 'clear'; cleared; clearedAt }` | `goal/src/index.ts:613`；sidechat | 仅日志；投影单元 `goal` | 变更后的完整状态或墓碑 |
| `todo/write` | `{ todos: { content; status: 'pending' \| 'in_progress' \| 'completed' }[] }` | `tool-todo/src/index.ts:238`；sidechat 写空列表 | 仅日志；投影单元 `todos` | 整表快照，回放时最后写入胜出；仅 UI 状态 |
| `job/registered` | `{ jobId; owner; kind; label; startedAt; toolCall? }` | `jobs-local/src/index.ts:473` | 仅日志 | 后台作业登记 |
| `job/settled` | 上者 + `{ finishedAt; status; cause; producerReported; detail? }` | `index.ts:474` | 仅日志 | 以同一 `jobId` 配对的终态记录；`producerReported` 不证明资源已释放 |
| `deliverables/presented` | `{ turn; callId; files }` | `tool-present/src/index.ts:106` | 仅日志 | 成功的最终 present 结果声明的文件（含子调用） |
| `workspace/changes` | `{ turn }` | `workspace-changes/src/recorder.ts:373` | 仅日志 | 已完成顶层轮的变更文件已被汇总；汇总本身留在宿主，由 `workspaceChanges.summary` 按事件 seq 提供；同一轮以最新事件为准 |

### 2.10 钩子、子代理、团队、工作流、搜索、调度（16）

| 事件 | 载荷 | 写入方 | 表面/投影 | 用途 |
|---|---|---|---|---|
| `hook/invoked` | `{ turn; point; dialect; matcher?; handlerId }` | `hook-protocol/src/events.ts:76` | 仅日志 | 在某钩子点调用了一个钩子命令；`dialect` 为 `claude`/`codex` 桥 |
| `hook/result` | `{ turn; point; handlerId; decision; exitCode?; stderrSummary?; durationMs }` | `events.ts:95` | 仅日志 | 以 `handlerId` 配对的结果；`decision` 为解析出的权限结果、`continue:false` 对应的 `stop`，或 `pass` |
| `subagent/catalog` | `SubagentCatalogEvent`：版本化联合（version 0–3），公共 `childId; childCreatedAt`，含 `mode`（`continuable` / `external` / `unknown`）等 | `subagent/src/catalog.ts:155,173`（写入**父**会话） | 仅日志；投影单元 `subagentCatalog` | 父会话拥有的直接子代理目录条目 |
| `subagent/descriptor` | `SubagentDescriptorData`：one-shot 或 continuable | `manager.ts:1029`（子会话） | 仅日志 | 子会话建立时、首次请求前写一次；压缩后仍保留 |
| `subagent/model-selection-policy` | `{ allowedModels }` | **无当前写入方**（声明称当前版本既不追加也不读取） | 仅日志 | 旧版本记录的子代理可选路由；现委派在每次调用时读取宿主设置 |
| `team/mode` | `{ enabled: boolean }` | `agent-team/src/index.ts:116`（仅状态变化时，写根会话） | 仅日志；投影单元 `agentTeam` | 用户选择的 Team 模式；子代理沿用运行时根的选择 |
| `team/task` | `{ version: 2; teamId; task }` | `journal.ts:64` | 仅日志 | 共享任务整体值，只存于 Team Lead 会话 |
| `team/member` | `{ version: 2; teamId; member }` | **无生产写入方** | 仅日志 | 历史队友生命周期值；新队友是 Lead 子代理目录中的 continuable 条目 |
| `team/message/queued` | `{ version: 2; teamId; message }` | **无生产写入方** | 仅日志 | 历史邮箱入队；新发送走目标代理收件箱 |
| `team/message/delivered` | `{ version: 2; teamId; messageId; targetId }` | **无生产写入方** | 仅日志 | 历史确认：目标会话已记录某条排队消息 |
| `tool-workflow/run-start` | `{ runId; name }` | `tool-workflow/src/index.ts:142` | 仅日志 | 打开一条顶层工作流记录 |
| `tool-workflow/agent-start` | `{ runId; seq; label; phase?; childId }` | `index.ts:127` | 仅日志 | 记录一个工作流成员及其子会话 |
| `tool-workflow/agent-end` | `{ runId; seq; outcome }` | `index.ts:137` | 仅日志 | 记录一个成员的结算 |
| `tool-workflow/run-end` | `{ runId; stopReason }` | `index.ts:148` | 仅日志 | 关闭工作流记录 |
| `web/deepseek-search-llm-request` | `{ endpoint; apiVersion; body: { model; max_tokens; messages; tools; thinking? } }` | `web-search-deepseek/src/index.ts:151-154` | 仅日志 | 派发前记录的、不含密钥的辅助搜索请求（`recordRequest` 写入当前发起者会话） |
| `schedule/change` | 创建/删除/派发变更联合 | **无生产写入方** | 仅日志 | 历史 v1 会话本地提醒变更；新任务存于宿主存储，这些事件保持惰性 |

工作流四条记录的写入失败被吞掉：`append` 捕获异常、记 warn 并返回 false，成员记录失败时从 `active` 中移除该运行。记录器注释称其「不让记录失败影响工具执行」，即这四条记录是尽力而为的可观察性，不是工作流正确性的前提【推断】。

### 2.11 分组计数

| 组 | 条数 |
|---|---|
| 核心 session | 14 |
| agent | 2 |
| ptc | 2 |
| compaction | 5 |
| llm-retry | 2 |
| interaction | 7 |
| 沙箱/计划/预设/工作目录 | 5 |
| 标题/投递 | 3 |
| 反馈 | 3 |
| 目标/待办/作业/交付物 | 6 |
| 钩子/子代理/团队/工作流/搜索/调度 | 16 |
| **合计** | **65** |

6 条在当前版本没有生产写入方，只为读取历史日志而保留声明：`working-directory/change`、`subagent/model-selection-policy`、`schedule/change`、`team/member`、`team/message/queued`、`team/message/delivered`。它们仍在已知集合中，历史日志里的这些记录按已知类型接纳，无需 `ignorable`。写入形式也不止 `append('type', …)`：命令经泛型包装 `appendLifecycle`，消息反馈经 `live.append(event.type, event.data)`，工作流经本地泛型 `append(session, type, data)`，搜索经换行调用。定位写入方时须覆盖这些间接形式。

---

## 3. 进程内协调事件（不入日志）

以上 65 种都是会话事件。日志之外，还有一批只在进程内流动的协调事件，它们的名字有时和会话事件只差一个后缀，卷五讲三域时已经分过。这里按命名空间列出它们的分发模式与用途，查的时候先看「模式」一列，它决定监听器能不能拦截、调用方会不会等。

### 3.1 `agent/*`（`packages/core/agent/src/runtime-types.ts:276-431`，12 个）

| 事件 | 模式 | 载荷 | 用途 |
|---|---|---|---|
| `agent/created` | serial | `{ agent; source: 'startup' \| 'resume' \| 'clear' \| 'compact'; signal? }` | 已进入的代理完成工厂设置后供逐代理初始化；抛错使创建失败；监听器结束前扣住排队输入 |
| `agent/disposed` | emit | `{ agent }` | 代理离开注册表；在驱动静止、作用域注册回卷之后、会话分离之前发出 |
| `agent/status` | emit | `{ agent; status }` | `idle ⇄ running` 状态变化 |
| `agent/inbox/inserted` | emit | `{ agent; message }` | 一条消息进入实时收件箱 |
| `agent/inbox/claimed` | emit | `{ agent; message; turn }` | 一条消息在开放轮内离开收件箱；若提议的步被拒绝，被认领消息就此结束——既不丢弃，也不作为 `user/message` 重发，轮无步关闭 |
| `agent/inbox/discarded` | emit | `{ agent; message }` | 一条消息从实时收件箱被丢弃 |
| `agent/pre-step` | waterfall | `{ agent; messages; turn; step; signal; modelSelection }` | 拒绝提议的步，或替换进入该步的消息；`next()` 保留当前消息 |
| `agent/request` | waterfall | `{ agent; turn; step; signal }` | 替换冻结的调用配置；可调整控制项，但必须保留 provider/model/reasoning effort；**已弃用**，不新增监听器 |
| `agent/request-error` | waterfall | `{ agent; turn; step; provider; failure; retryPolicy; signal }` | 在循环重试或关闭步之前处理一次失败的请求尝试；返回 `{ kind: 'retry' }` 表示接管恢复；默认 `undefined` 使失败成为终态 |
| `agent/assistant-stream` | emit | `{ agent; frame }`（start/chunk/end） | 进程本地的助手流发布；chunk 帧是瞬态的；循环在提交的 end 帧之前追加一条最终 `assistant/message` 或 `assistant/attempt`（内嵌同一流） |
| `agent/turn-stopping` | serial | `{ agent; turn; signal }` | 轮即将关闭；监听器若要继续（反对关闭），以 `agent.steer(...)` 转向，机器重读收件箱；由数据决定，监听器顺序不改变结果 |
| `agent/error` | emit | `{ agent; turn; step; error }` | 步或轮出错；即使错误在轮内没有可落盘的位置也在此报告 |

### 3.2 `tools/*`（`packages/core/tools/src/events.ts` 5 个，另 1 个在 ptc 包）

| 事件 | 模式 | 用途 |
|---|---|---|
| `tools/pre-execute` | waterfall | 派发前允许、拒绝、取消或请求审批；`next()` 委托为允许；`cancel` 选择规范的派发前取消结果；缺少审批支持时 `ask` 变为拒绝；异步门必须观察 `exec.signal` |
| `tools/execute` | waterfall | 围绕派发的包装（超时、重试、度量）；包装只能改 `exec.signal`，调用身份不可变；注册表在进入工具体前重新并入原调用方信号 |
| `tools/post-execute` | waterfall | 接受、替换、丰富或阻止规范化的派发结果；抛错的工具也以错误形式到达这里；监听器结算后，调用方取消只会把成功结果替换为取消结果 |
| `tools/result` | emit | 观察冻结的、无损 JSON 的最终结果；监听器失败被隔离 |
| `tools/change` | emit | 工具注册/注销、注册表包含变化、作用域限制变化、根注册表选择或卸载；不过滤作用域；监听器失败以 `AggregateError` 汇总并使该贡献失败并回滚 |
| `tools/ptc-dispatch-log` | waterfall | 在写入 `tool/ptc-dispatch` 之前替换其持久日志副本的 content；监听器抛错时回退记录原始结算内容；程序已收到完整值，模型两者都看不到 |

### 3.3 其他核心进程内事件

| 事件 | 模式 | 位置 |
|---|---|---|
| `session/created` | emit | `packages/core/session/src/index.ts:52` |
| `session/disposed` | emit | `:61` |
| `session/event` | emit | `:75`（已提交会话事件的通知） |
| `session/flush` | parallel | `:83` |
| `system-prompt/assemble` | waterfall | `packages/core/system-prompt/src/index.ts:42` |
| `system-prompt/change` | emit | `:48` |

全仓 `@mode` 计数：emit 86、waterfall 27、parallel 11、bail 5、serial 2。bail 的 5 处都不在 `packages/core` 内。

### 3.4 与日志的对应关系

- `agent/inbox/inserted|claimed|discarded` 是实时通知；持久对应物是会话事件 `agent/inbox/spliced`。
- `agent/assistant-stream` 的 chunk 不入日志；持久对应物是定稿的 `assistant/message` / `assistant/attempt` 内嵌 `stream`。
- `workflow/agent-start` / `workflow/agent-end` 是进程内事件，由 tool-workflow 记录器转写为 `tool-workflow/*` 会话事件。
- `session/event` 本身不入日志，但携带的是已提交的日志事实。

---

## 4. 生命周期括号

会话事件里有不少是成对出现的，恢复和审计时要靠配对判断一段工作有没有收尾。

若干事件成对出现，依赖配对 id 与 `session/end-seed` 区分 seed 历史与实时工作：`compaction/start`…`end`、`command/run`…`done`、`approval/asked`…`decided`、`hook/invoked`…`result`、`tool/call`…`tool/result`、`job/registered`…`settled`、`tool-workflow/run-start`…`run-end`。

---

## 5. `plugin:` 记录

还有一类写入日志、却不属于这 65 种的记录，就是卷五提到的 `plugin:` 旁路。

- 类型语法：`/^plugin:[a-z0-9][a-z0-9._-]*(?:\/[a-z0-9][a-z0-9._-]*)*$/u`（`session-store/src/index.ts:101`）。记录类型永远不是 `SessionEventMap` 成员。
- `PluginRecordMap {}`（`types.ts:537`）由实验包扩充。
- 写入：`appendPluginRecord(session, type, data)`，提交 `{ type, seq, time, data, ignorable: true }`。只有 `packages/experimental/` 下的生产源码可调用，由 `verify-plugin-record-callers` 门禁保证。
- 读取：`pluginRecordOf(event)` 要求 `ignorable === true` 且类型符合语法。
- 记录永不进入模型表面；fork 与 resume 随日志携带；格式迁移尽力保留。V3→V4 迁移会把未知且可忽略的 V3 事件改名进 `plugin:` 命名空间，所以所有者应以自己的包名命名并自行校验 `data`。`SessionEventMap` 扩展是本构建理解并按类型解释的词汇；`plugin:` 是本构建不解释、可丢失而不改变其余日志解释的插件自有状态。需要改变模型可见历史或回放语义的扩展不能走 `plugin:`【推断】。
- 当前实验目录共 19 条：`plugin:client-ui-sidechat/forked`、`plugin:client-ui-forge/worktree`、`plugin:forge-session/binding`、`plugin:translator/request`、`plugin:translator/result`、`plugin:worktree/created`、`plugin:worktree/entered`，以及 `plugin:timeline/` 下的 12 条（`annotation`、`delivery`、`failure`、`import`、`import-ready`、`priority`、`remove`、`reply`、`report`、`request`、`select`、`tree`）。
- `plugin:action-cards/decision` 由 `interaction/action-cards` 经 `pluginRecordOf` 读取；它由谁写入未追踪。

---

## 6. `image/offload`

`image/offload` 在 §2.3 只占一行，但它是 65 种里唯一的消息投影事件，既不是表面节点，又会改变模型看见的内容，值得单独列清。

- 载荷 `{ targets: { seq; imageIndexes: number[] }[] }`，带 `@messageProjection` 标签。目标指向唯一的当前 `user/message` 或 `tool/result` 节点；非空、严格递增的索引按深度优先统计全部图片，包括嵌套工具结果与已省略的图片；消息节点与身份保持不变，选中的 image 块被标记 `offloaded: true`。它的含义是永久地从后续模型请求中省略选定的输入图片出现。
- 触发：`agent/request-error` 上，仅当 `failure.code === 'IMAGE_OFFLOAD_REQUIRED'`、`failure.offloadImages !== undefined` 且未中止时处理；成功则返回 `{ kind: 'retry' }`。这是持久的表面修复，不消耗重试预算，也不记录重试事件。`compaction/summary-error` 上同样处理。
- 表面节点序列不变，节点内容的投影改变；`contentGeneration` 递增，其变化会令下一请求标记新消息系列。
- 读取含 `image/offload` 的日志而没有加载解释器会直接失败，因此它不能被当作可忽略记录。

| 手段 | 表面节点序列 | 节点内容 | 事件本身 |
|---|---|---|---|
| `surfaceOp: 'append'` | 尾部新增 | — | 表面节点 |
| `surfaceOp: replace`（压缩摘要、剪枝） | 区间被新节点替换，被遮蔽节点仍在日志 | 替换节点自身内容 | 表面节点 |
| `image/offload` | 不变 | 目标节点的投影消息中选中图片被标记 `offloaded` | 仅日志 + 消息投影 |

持久化目录把 `image/offload` 标为 “log-only”，这只说明它不是表面节点，不代表它不影响模型历史；其模型可见效果由消息投影承担。
