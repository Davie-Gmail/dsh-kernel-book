# 附录 C · 源码核对地图

基线：`deepseek-harness@5cbf6b8d`。路径相对仓库根目录；行号对应这一基线，后续提交可能偏移，以符号为准。

这张地图按本书的卷与篇组织，方便你在读完一篇之后回到源码亲手核对。每一行给出的是那一篇说法的一手落点，而不是源码目录的完整清单。

## 卷一 · 事实的秩序

| 篇 | 源码 | 核对什么 |
|---|---|---|
| [01-01 一场真实运行](../01-order-of-facts/01-a-real-run-and-why-lists-break.md) | `docs/architecture.zh.md`（轮次流程 :77-130） | 轮次流程中各类事件的出现位置；:130 “Model-visible means logged.” |
| [01-02 只追加的日志与统一信封](../01-order-of-facts/02-append-only-log-and-envelope.md) | `packages/core/session/src/types.ts` | `SESSION_FORMAT_VERSION`（:92）、`SessionEventMap`（:282 起，14 种）、`SessionEvent` 信封（:498 起）、`ignorable` 注释（:505-516） |
| | `packages/core/session/src/known-event-types.ts` | `KNOWN_SESSION_EVENT_TYPES`（:22 起，65 种） |
| | `packages/core/session/src/session.ts` | `Session` 接口与 `append` 合同 |
| | `packages/core/session-store/src/index.ts` | `append` 的**实现**（单条/批）；`session/end-seed` 构造规则（:271-281）；`plugin:` 记录 |
| | `packages/core/session/src/validation.ts` | 信封只允许七个键（:108,121） |
| | `packages/session/session-persistence-jsonl/`、`packages/session/session-format/src/filename.ts` | 磁盘布局与代际文件名 |
| [01-03 Surface 投影](../01-order-of-facts/03-surface-and-projection.md) | `packages/core/session/src/surface.ts` | `SURFACE_EVENT_TYPES`（:50-56）、append/replace、`deriveEventMessage`（:120 起） |
| | `packages/core/system-prompt/` | 系统提示词段与上下文的组装 |

## 卷二 · 时间的秩序

| 篇 | 源码 | 核对什么 |
|---|---|---|
| [02-01 轮与步](../02-order-of-time/01-turns-and-steps.md) | `packages/core/agent-loop/src/agent.ts` | `turn`（:315）、`step`（:423）；`turn/start`、`step/start`、`step/end`、`turn/end` 的写入点 |
| | `packages/core/session/src/types.ts` | `TurnEndReasonMap`（:198-233） |
| [02-02 收件箱与步前闸门](../02-order-of-time/02-inbox-and-pre-step-gate.md) | `packages/core/agent-loop/src/inbox.ts` | 认领 `claim`（:201）、放回（:159-179）、splice（:295-312） |
| | `packages/core/agent-loop/src/agent.ts` | `preStep`（:286-312）、准入（:433-460）、请求头序列（:654-672） |
| | `packages/core/agent/src/runtime-types.ts` | `PreStepDecision`、`agent/pre-step` 声明（:351） |
| [02-03 流式、重试与中止](../02-order-of-time/03-streaming-retry-and-abort.md) | `packages/core/agent-loop/src/assistant-stream.ts` | 结算；chunk 不入日志 |
| | `packages/llm/llm-retry/src/`、`packages/llm/llm/src/retry-policy.ts` | 重试策略、退避、错误分类 |
| | `packages/core/agent-loop/src/agent.ts` | 取消链上的各复查点（:296-309、:473-480 等） |

## 卷三 · 行动的秩序

| 篇 | 源码 | 核对什么 |
|---|---|---|
| [03-01 工具契约与批次](../03-order-of-action/01-tool-contracts-and-batch.md) | `packages/core/tools/src/contracts.ts` | `ToolDefinition`、pre/post 决策 |
| | `packages/core/tools/src/step.ts` | `ToolStep.capture`（:15-33） |
| | `packages/core/tools/src/batch.ts` | 并行上限默认 10（:24）；`tool/call`（:247）与 `tool/result`（:256）写入 |
| | `packages/core/tools/src/pipeline.ts` | prepare / dispatch / complete |
| [03-02 权限、中断与错误](../03-order-of-action/02-permissions-interrupt-and-errors.md) | `packages/core/tools/src/events.ts` | 进程内 `tools/*` |
| | `packages/core/tools/src/error-codes.ts` | 审批与 host 错误码 |
| | `packages/interaction/user-approval/src/` | 审批结果、审计对、`decide` 顺序 |
| | `packages/core/tool-registry-ptc/` | PTC 子调用事件 |

## 卷四 · 韧性的秩序

| 篇 | 源码 | 核对什么 |
|---|---|---|
| [04-01 压缩与图片卸载](../04-order-of-resilience/01-compaction-and-image-offload.md) | `packages/compaction/compaction-basic/` | `thresholdRatio` 默认 0.8、`retain` 0.16；事务追加顺序（`region.ts`） |
| | `packages/compaction/compaction/src/` | `CompactionEngine`、`compaction/*` 事件类型 |
| | `packages/compaction/compaction-tool-result-pruner/` | 剪枝与 `compaction/prune` |
| | `packages/compaction/compaction-image-offload/` | `image/offload` 与消息投影解释器 |
| [04-02 崩溃补写与分叉](../04-order-of-resilience/02-crash-repair-and-forking.md) | `packages/core/session/src/repair.ts` | `TOOL_NOT_STARTED` / `TOOL_OUTCOME_UNKNOWN`（:15-29）、`interrupted` 闭合 |
| | `packages/core/session/src/fork.ts` | `buildForkSeed`（:21-30）、`forked` 闭合 |

## 卷五 · 生长的秩序

| 篇 | 源码 | 核对什么 |
|---|---|---|
| [05-01 Cordis、三域事件与作用域](../05-order-of-growth/01-cordis-events-and-scope.md) | `docs/cordis-primer.zh.md`、`docs/cordis-api/events.zh.md` | 五种模式；「Awaited?」列 |
| | `vendor/cordis/src/events.ts` | `_resolve`（:184-194）、parallel（:224-231）、emit（:242-257）、serial（:265-272）、bail（:280-287）、`waterfall`（:299-316）、注册（:318-364） |
| | `docs/architecture.zh.md` | 无特权核心（:9-11）、事件三域（:65-69） |
| | `packages/core/scope/src/index.ts` | `createScope`（:137-147）、`scopeOf`（:154-156）、父链（:39-102）、`scopeTarget`（:170-185） |
| | `packages/core/scope/src/store.ts` | `ScopedLayers` |
| | `packages/core/agent/src/dispatch.ts` | `agentCarrier`、`agentEvents` |
| | `packages/preset/agent-preset-registry/src/index.ts` | preset 代际的父链绑定 |
| [05-02 运行时上下文、外围注入与 agent 约定](../05-order-of-growth/02-runtime-context-and-seams.md) | `packages/core/agent-loop/src/runtime-context.ts` | `RuntimeContextProjection` |
| | `packages/core/system-prompt/src/index.ts` | `PromptContext`、`CONTEXT_ORDERS`、`refreshContext`、`renderContextSections` |
| | `packages/context/*/src/` | 九个上下文包的挂载方式与来源 |
| | `packages/context/time-context/src/index.ts` | `agent/pre-step` 注入样例（:183-225） |
| | `packages/core/README.zh.md` | 扩展依赖 `agent`，不依赖 `agent-loop` |
| | `packages/core/agent-loop/src/index.ts` | `setFactory`（:220） |
| | `packages/core/agent-loop/src/agent.ts` | 运行时上下文占位与准入（:296-299、:433-460） |
| | `packages/core/agent/src/index.ts` | `AgentFactory`（:204-250）、`setFactory`（:421-430） |
| [05-03 边界地图与回到开篇现场](../05-order-of-growth/03-boundaries-and-full-walkthrough.md) | `packages/core/agent/src/runtime-types.ts` | `Agent` 实时面、输入入口、取消 |
| | `packages/session/session-persistence/src/index.ts` | `SessionPersistence` 合同 |
| | `packages/compaction/compaction/src/index.ts` | `CompactionEngine` 三个抽象方法（:119-190） |
| | `packages/core/agent/src/index.ts` | `AgentFactory`（:204-250）、`setFactory`（:421-430） |

## 附录

| 附录 | 源码 | 核对什么 |
|---|---|---|
| [A 事件速查](./A-events-reference.md) | `known-event-types.ts`、各包的声明合并处、`runtime-types.ts`、`tools/src/events.ts` | 65 种会话事件与进程内事件 |
| [B 状态与错误速查](./B-states-and-errors.md) | `session/src/types.ts`、`tools/src/error-codes.ts`、`tools/src/contracts.ts`、`session/src/repair.ts`、`llm/src/retry-policy.ts` | 结束原因、审批与错误码 |

## 完整文件清单

以下关键文件按内核内在秩序排列，所列路径与符号均已在基线仓库确认存在：

| # | 路径 | 看什么 | 对应篇 |
|---|---|---|---|
| 1 | `docs/architecture.md` / `docs/architecture.zh.md` | 开头的 Cordis 一节；轮次流程（:77-130）；:130 “Model-visible means logged.” | 01-01、05-01 |
| 2 | `packages/core/session/src/types.ts` | `SessionEventMap`（:282 起）、`TurnEndReasonMap`（:198-233）、`SurfaceEventType`（:439）、`SurfaceOp`（:462）、`SessionEvent`（:498 起） | 01-02、02-01 |
| 3 | `packages/core/session/src/session.ts` | `Session` 接口与 `append` 注释（实现在 `packages/core/session-store/src/index.ts`） | 01-02 |
| 4 | `packages/core/session/src/surface.ts` | 表面维护；替换时 `assertSourceEventReferences` 检查 `sourceEventSeqs` | 01-03 |
| 5 | `packages/core/agent-loop/src/agent.ts` | `preStep`（:286）、`turn`（:315）、`step`（:423）、`buildRequest`（:638）；按出现顺序读全部 `session.append(` | 02-01、02-02、02-03 |
| 6 | `packages/core/agent-loop/src/inbox.ts`、`packages/core/agent/src/runtime-types.ts` | 认领（`claim` :201）与 splice（:295-312）；`send` 与 `agent/*` 事件声明 | 02-02 |
| 7 | `packages/core/tools/src/contracts.ts`、`batch.ts`、`pipeline.ts`、`events.ts` | 工具定义、并发调度、执行前后关口 | 03-01、03-02 |
| 8 | `packages/core/session/src/repair.ts`、`fork.ts` | 崩溃恢复与分叉的补写 | 04-02 |
| 9 | `packages/core/agent-loop/src/runtime-context.ts` | 驱动自己写入的运行时上下文快照 | 05-02 |
| 10 | `docs/cordis-primer.md`、`vendor/cordis/src/events.ts`（`waterfall` :299 起）、`docs/subsystems/scope.md` | Cordis 概念、分发模式、作用域 | 05-01 |
| 11 | `packages/context/time-context/src/index.ts` | 不到 250 行的外围组件：接入 `agent/pre-step`、声明自有来源 | 05-02 |
| 12 | `packages/client/ui-trajectory/src/client/` | 轨迹界面：`TrajectoryTable.tsx` 的用量与计时计算，`TrajectoryView.tsx` 的请求编号计算 | 05-03（产品层） |

补充入口：`AGENTS.md:80` “Model-visible ⟺ logged”；`docs/subsystems/llm-streaming.md` 的 “The request envelope”（模型接口以消息列表为输入）。

## 搜索习惯

回到源码核对时，有三件事能省下不少来回。先读类型与注释，再读实现。其次，全仓搜 `session.append(`，找出所有持久事实的写入点。写入形式不止 `append('type', …)`，还有 `appendLifecycle`、`live.append(event.type, event.data)` 等间接形式；repair、fork、迁移、导入属于构造型写入。

最后，区分会话事件与 `agent/*` / `tools/*` 进程内事件。需要事后可见的，只能是前者。
