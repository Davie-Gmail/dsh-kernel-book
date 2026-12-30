# 附录 D · 核实边界

## 1. 源码基线

本书一切硬核事实以 `deepseek-harness@5cbf6b8d` 为准（`dsh-0.3.0-rc.2` 合入 master）。核实所用的仓库是浅克隆，只有一个提交，因此文档措辞的修改历史无法追溯。

事实按可信程度分为四级：

| 级别 | 含义 |
|---|---|
| 已源码核实 | 直接读到实现、类型定义、常量或测试 |
| 文档记载 | 只见于仓库文档或 README，未回到实现逐行核对 |
| 基于源码的合理推断 | 由源码逻辑推出，但源码没有明文陈述，或未运行验证 |
| 源码边界之外 | 取决于部署、UI 呈现、具体会话日志、供应商行为或外部网站，源码无法判定 |

正文中标为「推断」的判断属于第三级。

## 2. 仓内文档与源码的冲突

以下各处以源码为准：

| 文档 | 说法 | 源码真相 |
|---|---|---|
| `docs/subsystems/core.md:411` / `core.zh.md:419` | thirteen / 十三种核心事件 | 14 种，漏 `developer/message` |
| `packages/session/session-persistence-jsonl/README.md:68,72` | v3 / current | 当前版本 `SESSION_FORMAT_VERSION = 4` |
| `docs/glossary.zh.md:13` | 作用域「只有两层，采用扁平结构」 | 支持键级父链；preset 代际是父作用域；subagent 不继承父 agent 作用域仍然成立 |
| agent-loop README 关于 chunk frame 的说法 | chunk frame「仅在匹配持久结算后发出」 | chunk 立即发出 frame；无持久结算的终态为 `abandoned` |

另有一处容易误读但不构成矛盾：Cordis primer 分发表的「Awaited?」列，主语是分发函数本身是否 await 监听器，而不是调用方是否应当 await 返回值。waterfall 标「否」，但调用方经常写 `await ctx.waterfall(...)`，因为 waterfall 的返回值就是最外层监听器返回的 Promise。

「核心包」也有两种口径：`packages/core` 目录含 12 个包；架构文档的核心包表把 `llm/llm` 也列入，指的是每个组合都会用到的主干。

## 3. 推断

以下判断是从源码推出的，源码没有明文陈述：

- 当前运行写入 `session.v4.jsonl[.zstd]`，由格式版本常量与文件名规则推出，未实际运行。
- bail 的监听器若返回 promise，不会被等待，promise 本身也不算 bail 值。
- waterfall 未传最内层函数时，链尾调用会抛 TypeError。
- 「无特权」指实现可替换，不指核心规则可被外围改写。
- 内核内改造与外围生长的判据：是否改变日志如何被解释，或轮步如何推进。
- 自定义驱动器需要复现的约定，由接口注释与默认实现推出；没有找到一份独立的驱动器一致性测试套件逐条覆盖，`packages/test-support/agent-loop-testkit` 是否承担该角色未核实。
- `cua-mcp` 在包声明中依赖 `agent-loop`，但其源码不导入该包，推测用于组合。
- 默认组合中各 `agent/request-error` 监听器、以及多个 prepend 的 pre-step 监听器之间的实际注册顺序，未逐一核对。
- 运行时上下文恢复时，若旧快照的表面节点都已被替换，保留状态为 `null`。

## 4. 源码边界之外

以下事项无法由源码判定，本书不做断言：

- 某一次真实会话在某个时刻是否触发了压缩，以及压缩请求是否计入用量统计。这取决于具体会话日志。
- 某次会话实际使用的提供方与模型。这取决于部署与会话的 `request/context`。
- 供应商前缀缓存的实际命中率。这是供应商行为，需要真实用量数据。
- 官网文档与仓库 docs 是否一致。未对照官网。
- 界面上具体某一处显示异常的原因。需要该会话的数据。

本书开篇的「修登录超时」是按 DSH 真实机制构造的典型现场，不是从某份磁盘日志中导出的记录；文中的逻辑顺序不对应任何真实日志的 `seq`。

## 5. 未展开或未核实

- Cordis 自身的 fiber 状态机、reflect/服务解析、loader 与 HMR 属于框架内部，本书只在与内核事件、作用域相关处引用，未逐行展开。这是有意不展开，不是空白。
- `plugin:action-cards/decision` 由谁写入，未追踪。
- 6 条历史保留事件类型在更早版本中的原始写入代码，未追溯。
- 仓库外下游插件声明的 `SessionEventMap` 成员，按构造不在 65 之列。
- `ContextFormed` / `ContextSnapshotSection` 的完整类型定义位于 llm 包，未逐行核对；`includeRuntimeContext` 与运行时上下文抑制器的具体注册者未定位。
- todo 提醒、计划模式、PTC 重置提示、钩子上下文等部分 pre-step 注入写入的具体来源 kind 未核实。
- 各 provider 适配器如何把 HTTP 状态或传输错误映射为 `LlmFailure.code` 与 `providerRetryAfterMs`，未逐一精读。
- 信息基座中按改造场景整理的挂载点分析，没有运行任何改造原型；其中「外围组合可以达成」的判断均为静态推断。本书卷五只讲关节与红线，不替读者给出具体改造方案。
