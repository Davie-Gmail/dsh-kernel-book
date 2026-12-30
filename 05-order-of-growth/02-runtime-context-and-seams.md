# 运行时上下文、外围注入与 `agent` 约定

模型要干活，就得知道自己在什么环境里：当前工作目录是哪里，沙箱和审批策略是什么，现在几点，工作区里有没有一份指令文件。这些信息有一个共同点——**它们会变**。

先想想最省事的放法。

放进系统提示词？系统提示词适合稳定的内容，供应商的前缀缓存也指望它稳定。把进程相关的路径、端点、时间塞进去，环境一变，系统头就得跟着变。`CONTEXT_ORDERS` 的注释写得很直接：「Process-specific paths and endpoints stay out of the cached system prompt.」

那就在每次请求前，悄悄往请求数组末尾加一条？这样模型确实能看到，可日志里没有。卷一的铁律是 **Model-visible ⟺ logged**：任何一次模型请求，都必须能仅凭日志精确重建。一条只存在于内存请求数组里的环境消息，回放时就凭空消失了。

还有第三个麻烦：如果每一步都把同样的环境信息再写一遍，历史会被重复的快照塞满。

所以内核需要的是这样一种注入方式：环境信息作为**日志里的事件**进入模型历史；只在内容变化时写；而且内核自己不需要知道时间、目录、指令文件是什么。

DSH 给了两条路。一条由内核提供骨架、外围只填内容；一条让外围自己挂到步前闸门上。

---

## 一、第一条路：运行时上下文快照

### 贡献者：`PromptContext`

第一条路的分工是：内核定下「怎样合成、何时写入、怎样取代旧快照」，外围只回答「我要告诉模型哪一句环境事实」。外围要做的，就是登记一个贡献者，通过 `ctx.systemPrompt.context({ name, order, text, required?, interpolate? })` 注册一个运行时上下文贡献者：

| 字段 | 语义 |
|---|---|
| `name` | 唯一名；同一作用域内重复注册抛错 |
| `order` | 按升序连接 |
| `text` | 静态文本或 provider，在组装与准入刷新时求值；空文本不贡献 |
| `interpolate?` | 默认 `true`；`false` 保留字面文本 |
| `required?` | 可选的运行时上下文被禁用时，仍然保留这一项 |

排序位置有一组命名常量 `CONTEXT_ORDERS`：`WORKING_DIRECTORY: 100`、`SANDBOX_POLICY: 110`、`APPROVAL_POLICY: 115`、`SUBAGENT_DELEGATION: 120`、`HARNESS_SOURCE: 200`、`WEB_SURFACE: 210`、`PLUGIN_CLIS: 220`。

配置项 `includeRuntimeContext` 的说明是：「Include optional runtime-context snapshots in model history (default true); required context remains.」

`renderContextSections(assembly)` 对每个上下文做插值（除非 `interpolate === false`），过滤掉空文本，得到一组 `{ name, text }` 的 section。

举两个例子。`working-directory-context` 注册的条目叫 `working-directory:current`，`required: true`、`interpolate: false`，文本形如 `Current working directory: <JSON 字符串路径>.`；当执行主机不可切换且会话选择了某个执行主机时，它改用那个主机的目录。它还在最外层挂了一个 `system-prompt/assemble` 监听器：组装前调用 `workingDirectory.ensure(agent, signal)`，组装后若条目被移除就补回，否则恢复文本。「修登录超时」那场运行的工作目录 `./auth-service`，如果组合里装了这个插件，就会以这样一条贡献进入模型视野。`harness-dev-context` 则贡献 `harness:source` 与 `app:web-surface` 两项，分别输出 `Current DeepSeek Harness implementation checkout: <JSON 路径>.` 与 `Current DeepSeek Harness Web GUI URL: <JSON URL>.`；当执行主机不可切换、且会话在非本地主机上时，它们输出空串，空文本不贡献。

### 合成者：`RuntimeContextProjection`

这些 section 不会各自变成一条消息。它们由 `RuntimeContextProjection` 合成**一条** `user/message`，来源是 `{ kind: 'runtime-context', form: 'snapshot', sections }`。模块注释给它的定位是：「Durable admission state for the dynamic runtime-context snapshot.」

它内部保留一个状态 `retained`：`undefined` 表示从未有过快照；`null` 表示当前没有保留的快照；否则是 `{ seq, sections }`。

**恢复时**，它从最新事件向前扫描：遇到来源为 `runtime-context` 的 `user/message`，先把状态定为「当前没有」；如果那条消息的 seq 仍在当前表面上，就记为保留快照并停止。只有 `source.form === 'snapshot'` 的消息才提供结构化 sections。由此可以推出：如果曾经有过运行时上下文消息，但它的表面节点都已被替换（比如被压缩盖住），`retained` 就是 `null`【推断】。

**运行中**，它监听 `session/event`，只处理本会话：
- 自己来源的 `user/message`：`retained = { seq, sections }`。
- 否则，若已有保留快照，而这条事件是表面替换，并且它的 `sourceEventSeqs` 包含保留快照的 seq：`retained = null`。

**提案** `project(sections)` 的规则：
- 从未有过快照，且当前 sections 为空：不写。
- 当前 sections 与保留的 sections 深度相等：不写。
- 否则生成一条未提交的 `user/message`，内容包在 `<system-reminder>` 里。首次的引导语是 `The following information describes your current session:`；之后是 `The following information describes your current session. It replaces earlier versions of this context, including any retained in conversation summaries.` 后一句专门照顾压缩：摘要里可能还留着旧的环境事实，新快照要声明取代它们。
- 正文是各 section 以 `\n\n` 连接；其中的 `</system-reminder>`（不分大小写）会被转义成 `<\/system-reminder>`，防止贡献文本提前闭合外框。
- sections 为空时，写一段清空文本：

```text
<system-reminder>
Current runtime context: none. Earlier runtime-context snapshots no longer apply.
</system-reminder>
```

源码注释说：「Proposals do not advance committed state.」提案不推进状态，状态只由已经提交的事件推进。这一点让同一步内的重试变得安全：如果首次尝试已经写入快照，`retained` 已经更新，重试时重新投影得到的就是「不写」或相同内容，不会重复。

把 sections 结构化地存在 `source` 里，还有一个好处：比较是按贡献者级别的内容做的，而不是按渲染后的文本，引导语的变化不会被误判成内容变化【推断】。

### 落点：默认决策里占位，准入时换成最新投影

在步前闸门里，循环的**默认决策**会先算出运行时上下文提案，返回 `{ kind: 'enter', messages: claimed }` 或 `{ kind: 'enter', messages: [...claimed, context] }`。也就是说，快照候选被追加在认领消息之后，作为决策消息的一部分，外围监听器能看到它。

真正准入时，每次模型尝试都会：

1. 先用 `refreshContext` 刷新，再重新 `project(sections)`。`refreshContext` 保留已接受组装里的 sections、tools 与插值变量，不重跑它们的 provider 和 waterfall；对每个已接受的上下文，若 provider 仍在就重新求值；若运行时上下文被抑制且该项不是 `required`，就移除；缺失的 `required` 注册按 order 插回。
2. 写入系统段更新。
3. 首次尝试时遍历决策消息：来源为 `runtime-context` 的，如果有新投影且尚未准入，就追加**重新投影的**那一条；否则这个占位被丢弃。其他消息原样追加为 `user/message`。
4. 如果有新投影但没有在占位处准入，就追加在决策消息之后。

所以占位消息本身不直接落盘，落盘的是准入时刻的最新投影，位置保持在占位处。即使外围监听器移除了占位，最新快照仍会追加在决策消息之后。

---

## 二、第二条路：从门外走进步前闸门

第二条路不经过 `PromptContext`。外围插件直接监听 `agent/pre-step`，改写这一步的决策消息。

卷二把这道闸门讲成内核的收口契约：认领输入，决定拒绝还是放行，放行时给出进入本步的消息。现在从门外看它，它的形状是上一篇讲过的 **waterfall**。循环的 `preStep` 大致是：

1. `inbox.claim(target, turn)` 认领输入；读取模型选择；捕获 `ToolStep`；组装系统提示词；检查取消。
2. 发起 `agent/pre-step` waterfall，载荷为 `{ messages: claimed, ...position, signal, modelSelection }`。
3. 最内层是默认决策：计算运行时上下文提案，返回 `enter`。
4. 再次检查取消；决策为 `reject` 时，这一步被阻塞，轮以 `blocked` 结束。被认领的消息就此结束：既不丢弃，也不作为 `user/message` 重发，轮不带步关闭。

外围监听器通常写成 `const decision = await next()`，然后再改写 `decision.messages`。因为 waterfall 的返回值由内向外传递，外层监听器看到的是内层（包括默认决策）的结果。注册顺序决定嵌套顺序：以 `{ prepend: true }` 注册的监听器在最外层，它最后追加的内容会排在更靠后的位置。

落盘发生在循环准入决策消息的时候：首次尝试准入时，来源不是 `runtime-context` 的消息逐条追加为 `user/message`。所以 pre-step 追加的消息，都成为持久的、普通的用户角色消息，靠 `source.kind` 区分来源。**重试不会再次准入这一批消息。**

### 外围怎样不侵入：`packages/context` 下的九个包

两条路摆在这里之后，可以拿仓库里真实的外围插件来对一对：它们有没有守住开头那三条要求——作为日志里的事件进入模型历史，不把内核改成认识时间、目录和指令文件，也不让重复的快照塞满历史？

`packages/context` 下共有九个包。它们要送进模型视野的东西各不相同，挂载方式也分成三类：五个包站到 `agent/pre-step` 上，自己改写决策消息；两个包走第一条路，把内容登记成运行时上下文或提示段，交给内核合成；还有一对包根本不碰这一步，只为宿主提供 `@` 文件引用的发现能力。三类都没有去改循环，也都没有绕开日志直接碰请求数组。

| 包 | 挂载方式 | 写入的来源 / 上下文名 |
|---|---|---|
| `time-context` | `agent/pre-step`（prepend） | `{ kind: 'time-context', form: 'snapshot', sections }` |
| `latest-reminder` | `agent/pre-step`（prepend） | `{ kind: 'latest-reminder', form: 'snapshot', sections }` |
| `tmux-context` | `agent/pre-step`（prepend） | `{ kind: 'tmux-context', form: 'snapshot', sections }` |
| `agent-instructions` | `agent/pre-step`（普通注册）；另监听 `tools/result`、`session/event` | `{ kind: 'agent-instructions', form: 'instructions', changes, baseline?, baselineIdentity? }` |
| `session-reference` | `agent/pre-step`（prepend） | `{ kind: 'session-reference', form: 'recall', version: 1, references }` |
| `working-directory-context` | `systemPrompt.context()` + `system-prompt/assemble`（prepend） | 运行时上下文条目 `working-directory:current` |
| `harness-dev-context` | `systemPrompt.section()` + `systemPrompt.context()` | 段与上下文 `harness:source`、`app:web-surface` |
| `file-reference` / `file-reference-local` | 面向宿主的 `@` 文件引用发现 seam 与提示段 `context:file-reference`；不挂 `agent/pre-step` | — |

先看挂在步前闸门上的五个包。**time-context** 是其中最典型的样例，模块注释是：「Opt-in request clock context. Eligible steps add durable, source-attributed time readings to the request history.」

它的配置不多。`timeZone` 省略时用进程时区，必须是可解析的 IANA 时区，否则加载失败；`refreshIntervalMs` 默认 `600_000`（10 分钟），必须是非负安全整数，`0` 表示每个合格步都注入；`inject = ['agents', 'sessionProjections']`。

时间要告诉模型的不只是「现在几点」，还有「距上一次过去了多久」。这就需要记住上次注入的时间，而这份记忆如果只放在插件内存里，恢复或分叉之后就对不上了。所以它维护一个会话投影 `timeContext`（`stateVersion` 3），从日志里折叠出来，字段有 `lastMessageTime`、`lastInjectionTime`、`lastTurnInjectionTime`、`browserTurn`、`browserTimeZones`。`turn/start` 清空本轮注入时间并重置浏览器时区；`user/message` 更新最近模型可见消息时间，若来源是 `time-context` 则同时更新两个注入时间；`assistant/message` 与 `tool/result` 更新最近模型可见消息时间。

监听器本身的动作很克制。它先 `await next()`；决策为 `reject` 或已取消就原样返回；若刷新间隔未到也原样返回，但时钟回拨不抑制注入；否则在**末尾**追加一条时间消息。

经过时间从哪里算起，取决于这一步在轮里的位置：`step === 1` 时用最近模型可见消息时间，否则用本轮最近注入时间；没有基线时显示 `unavailable`。

消息文本形如：

```text
<system-reminder>
Time sampled while preparing turn <turn>, step <step>: <timestamp>
<browser time zone context>
Elapsed since the preceding <model-visible message | step context>: <elapsed>.
</system-reminder>
```

时间戳格式为 `YYYY-MM-DDTHH:MM:SS±HH:MM[IANA 时区]`，24 小时制，偏移取 `longOffset`，`GMT` 归一为 `+00:00`；例如 `2026-12-17T10:00:00+08:00[Asia/Shanghai]`。
经过时间的负值钳为 0，输出 `Xd Yh Zm Ws` 的紧凑形式，为零的天、时、分省略，秒总是输出。基线标签在 `step === 1` 时是 `model-visible message`，否则是 `step context`。
刷新间隔的判断还有一个细节：只有 `refreshIntervalMs > 0`、存在上次注入、`now >= lastInjection` 且间隔未到时才跳过；时钟回拨时 `now < lastInjection`，不抑制注入。

投影的折叠比上面列出的多两条规则。`turn/end` 清空本轮注入时间。`user/message` 若来自带字符串 `clientTimeZone` 的 `kind: 'user'`，且本轮已经进入，就去重后记下浏览器时区。浏览器时区只从 `source.kind === 'user'` 且 `clientTimeZone` 为字符串的消息读取，把本轮已提交消息与本步提议消息报告的时区合并，逐个规范化校验、去重、排序；非规范或无效的时区抛 `TypeError`。推导结果决定消息里那一行浏览器时区上下文，也决定时间戳用哪个时区：

| 结果 | 渲染文本 | 选用时区 |
|---|---|---|
| `resolved`（恰一个） | `Browser time zone for this request: <zone>. Interpret otherwise-unqualified dates and times in this zone.` | 该浏览器时区 |
| `mixed`（多个） | `Browser time zone for this request: mixed <JSON 数组>. Ask the user to clarify otherwise-unqualified dates and times.` | 回退时区 |
| `missing` | `Browser time zone for this request: unavailable. Ask the user to clarify otherwise-unqualified dates and times.` | 回退时区 |

回退时区就是配置的 `timeZone`，省略时为进程时区。

时间之外，用户侧还有一些元信息也希望随请求送达。**latest-reminder** 的定位是：「Opt-in user metadata in the DeepSeek chat application's reminder format. Each step that admits user input adds one durable, source-attributed line with the date, weekday, platform, and language.」它可配置 `language?`（`zh | en | ja | es | fr | de | ru | pt`）与 `timeZone?`；`language` 省略时取宿主进程 locale 的语言子标签，没有对应项则用 `en`；`timeZone` 省略时取进程时区，无效时区抛 `HarnessError` `LATEST_REMINDER_INVALID_CONFIG`。监听器以 prepend 注册，`await next()` 之后，若决策被拒绝或已取消就原样返回；它取决策消息里**最后一条**来源为 `user` 的消息（`findLast`），不存在就原样返回——工具结果步、没有用户消息的步不注入；否则在末尾追加一行提醒，日期按该用户消息报告的 `clientTimeZone` 或回退时区计算。提醒行格式是 `<YYYY-MM-DD>,<星期>,,<platform>,<语言名>`，地点段为空，`platform` 固定 `Web`，外层包 `<system-reminder>`，例如 `2026-12-17,星期四,,Web,中文`。

前两个包都把消息追加在决策消息末尾。**tmux-context** 关心的是进程所处的终端位置，它只在每轮首步（`step === 1`）考虑注入，并且要求决策未被拒绝、未取消。它可配置 `refreshIntervalMs?`，省略或为 0 表示每次合格的变化都注入，取值须是非负安全整数；它的投影 `tmuxContext`（`stateVersion` 1）只在来源为 `tmux-context` 的 `user/message` 上更新，记下状态与时间，状态取文本首个换行之后的稳定部分。监听器依次检查：`ctx.get('shell')` 不存在、刷新间隔未到、查询失败或进程不在真实的 tmux pane 中、状态与上次相同，任何一项成立就原样返回；否则插到决策消息的**开头**。所谓「真实的 pane」，是要求 `$TMUX_PANE` 存在，且该 pane 的 `#{pane_tty}` 等于本进程的控制终端（`ps -o tty=`），以此排除继承了 tmux 环境变量却不在 pane 里的终端。查询经 `ctx.shell` 取回会话名、窗口序号与名称、pane 序号与 id、窗口与 pane 是否活动、窗口布局等字段。渲染出的文本形如 `tmux location (turn <turn>):` 之后接会话、窗口、pane 与布局信息，**不**包 `<system-reminder>`。查询失败只记警告，不让轮失败。

接下来两个包注入的不是一小段环境读数，而是成段的材料，所以它们对插入位置更讲究。**agent-instructions** 负责加载 `AGENTS.md` 兼容的指令文件。默认项目根标记是 `['.git']`，候选文件是 `AGENTS.md`、`CLAUDE.md`，本地候选是 `AGENTS.local.md`、`CLAUDE.local.md`，单文件上限 `maxSourceBytes = 1_048_576`，超出的文件被忽略；另有必填的 `maxBytes`，是每条指令链（用户全局、项目）的 UTF-8 字节上限，非正或非有限时禁用加载。它在 pre-step 里把上下文插到**认领批次之后**，注释说明了理由：「Fold the context right after the claimed batch, so the direct prompt precedes it and the driver-appended runtime context follows it.」具体地说，它先 `await next()`，等该 agent 的投影队列完成，再算出期望的上下文。决策为 `reject`，或者 `step === 1` 且决策消息为空（空的首步意味着这一轮不开步），它就同步收件箱里待处理的上下文并原样返回，「keep context pending instead of turning it into a standalone request」。继续的步里，它先移除收件箱中属于自己的待处理消息；期望为空，或决策消息里已有相同的上下文载荷，就原样返回。工具成功触达文件后，嵌套、变更或删除的指令会被投影出来：`tools/result` 收集成功且未取消的文件触达，嵌套调用把触达上交给父执行；步仍开放时先暂存，`step/end` 之后再排队投影。投影结果进入收件箱的 next-step，由后续步认领【推断：依据「project … into the inbox」的注释】。

**session-reference** 处理的是用户消息里对其他会话的引用。它只处理来源为 `user` 的消息，把每个准备好的引用快照放在**引用它的消息之后**。它的来源记录被引用会话的 id、label、捕获时的格式版本、`capturedThroughSeq`、是否经过压缩、原始消息数等。默认值：`MAX_REFERENCES = 3`，即一条消息最多引用的不同源会话数；`candidateLimit = 50`；`referenceContextFraction = 0.2`；`maxReferenceBytes` 未设时取 `max(65_536, floor(contextWindow × 4 × referenceContextFraction))`。超出预算的快照保留头尾，并附一段「Reference omissions」说明。它自己的错误码有 `SESSION_REFERENCE_INVALID_CONFIG`、`SESSION_REFERENCE_INVALID_REFERENCE`、`SESSION_REFERENCE_SELF_REFERENCE`、`SESSION_REFERENCE_TOO_MANY`、`SESSION_REFERENCE_READ_FAILED`、`SESSION_REFERENCE_BUDGET_EXCEEDED`、`SESSION_REFERENCE_CANCELLED`。

插入位置归纳如下：

| 插件 | 相对决策消息的位置 |
|---|---|
| tmux-context | 开头 |
| agent-instructions | 认领批次之后 |
| session-reference | 引用消息之后 |
| time-context、latest-reminder、plan-mode、action-cards、PTC | 末尾 |

一处 skill 注入的注释透露了排序意图：「background first (workspace rules, runtime policy, the catalog), the material the model must act on last, closest to its answer」。多个 prepend 监听器之间的最终顺序取决于组合中的注册顺序，默认组合下的实际顺序没有逐一核对。

走第一条路的 `working-directory-context` 与 `harness-dev-context`，前面已经作为贡献者的例子看过；`file-reference` / `file-reference-local` 则不进入任何一步，只把 `@` 引用的发现交给宿主。九个包就这样各从自己的位置进去，内核这边始终只看见带来源的消息、贡献者注册和提示段。

### 不止上下文插件挂在这里

生产源码里监听 `agent/pre-step` 的外围包远不止 `context` 一组：`api/session-controller`、`boot/plugin-manager`、`compaction/compaction-basic`、`computer-use/cua*`、`context/agent-instructions`、`context/latest-reminder`、`context/session-reference`、`context/time-context`、`context/tmux-context`、若干 `experimental/*`、`goal/goal-round-driver`、`guard/repeat-tool-reminder`、`interaction/action-cards`、`plan/plan-mode`、`session/session-checkpoint-policy`、`skill/tool-skill`、`subagent/subagent`、`todo/tool-todo`。

它们各自写入的来源与行为如下：

| 包 | 在步前闸门上做什么 | 写入的来源 |
|---|---|---|
| `compaction/compaction-basic` | 压力压缩与模型切换压缩 | `compaction/*` 与替换用的 `user/message` |
| `session/session-checkpoint-policy` | 在调用 `next()` 之前 `sessions.flush` | 无 |
| `guard/repeat-tool-reminder` | 认领消息中含 `kind: 'user'` 时重置重复链 | 无（提醒经其他通道） |
| `todo/tool-todo`（提醒） | 位于最外层；todo 工具可见、有未完成 todo、且距锚点的 assistant 消息数达到间隔时追加快照 | 具体来源 kind 未核实 |
| `plan/plan-mode` | 在步边界追加计划模式叙述；失败只警告 | 具体来源 kind 未核实 |
| `skill/tool-skill` | 扫描 `kind: 'user'` 消息中的技能调用手势，注入技能内容 | `{ kind: 'skill-invocation', name, form: 'instructions' }` |
| `interaction/action-cards` | 追加待处理动作卡状态 | `{ kind: 'action-cards', … form: 'notice' }` |
| `core/tool-registry-ptc` | 保留的程序状态丢失时追加重置提示 | 具体来源 kind 未核实 |
| `boot/plugin-manager`（plugin-reference） | 展开插件引用消息 | 未核实 |
| `subagent/subagent`、`api/session-controller` 归档门 | 会话或其祖先已归档时返回 `{ kind: 'reject' }` | 无 |
| `goal/goal-round-driver`、`experimental/liveshare` | 在特定条件下 `reject` | 无 |
| `experimental/hooks-claude-code`、`hooks-codex` | 钩子可以 `reject`，否则把钩子上下文追加到末尾 | 未核实 |
| `computer-use/*` | 活动记录注入 | 未核实 |

卷二说过，步前闸门可以拒绝提议的步，或者替换进入该步的消息——这些外围包正是在用这两种权力。

步前闸门管的是请求发出之前。请求失败之后，外围还有一个挂点：`agent/request-error`，它的外围监听者是 `compaction/compaction-basic`、`compaction/compaction-image-offload` 和 `llm/llm-retry`。失败之后是重试、压缩后重试，还是卸掉图片后重试，全部由外围决定；循环只在失败尝试结算之后派发这个 waterfall，默认返回 `undefined`，失败即为终态。**内核不内置重试策略。**

---

## 三、两条路的共同点

| 维度 | 运行时上下文快照 | pre-step 注入（以 time-context 为例） |
|---|---|---|
| 贡献方式 | `ctx.systemPrompt.context(...)` | `ctx.on('agent/pre-step', ...)` 改写决策 `messages` |
| 合成者 | 循环默认决策 + 准入时重新投影 | 插件自身 |
| 去重 | `RuntimeContextProjection` 比较 sections | 插件自己的投影状态（time-context 用 `refreshIntervalMs`） |
| `source.kind` | `'runtime-context'` | `'time-context'` 等插件自己的来源 |
| 写入位置 | 决策消息中占位，准入时替换 | 决策消息序列中的位置，按序写入 |

把几个外围插件放在一起看，能看到一些反复出现的做法【推断】：

1. 在插件生命周期内注册监听或贡献者，随上下文销毁而移除——上一篇讲的可逆副作用。
2. 用 `sessionProjections` 从日志折叠出「上次注入了什么、何时注入」，而不是在内存里维护一份不可恢复的状态，这样恢复和分叉之后行为一致。
3. 只在决策为 `enter` 且未取消时注入。
4. 以带来源标记的 `user/message` 写入，常用 `<system-reminder>` 与普通输入区分。
5. 环境查询失败按「不注入」处理，不让轮失败。

注入的消息以 user 角色进入日志和模型历史。要区分「人说的」和「系统注入的」，只能看来源字段，不能看角色。来源词汇本身也可以声明合并扩展，`MessageSourceMap` 里已经有 `runtime-context`、`session-reference`，以及子代理的 `agent-message`、`subagent-settled` 等。

边界大致在这里【推断】：内核（agent-loop、system-prompt）拥有 pre-step waterfall、决策消息的准入与落盘、运行时上下文快照的合成与去重、`PromptContext` 注册表；外围拥有具体环境信息的采集、注入频率、文本格式和自己的来源类型。一项改动如果只影响「告诉模型什么环境事实」，属于外围；如果影响「决策消息怎样进入日志、快照怎样取代旧版本」，就属于内核。

---

## 四、依赖 `agent`，而不是 `agent-loop`

外围插件要拿到 agent、监听 `agent/*` 事件、往收件箱里放消息，它们依赖的是谁？

仓库的 core README 写着：「`agent` 负责公开的 `Agent` 约定，而 `agent-loop` 是其默认实现，因此扩展插件依赖 `agent`，驱动器保持可替换。」

依赖图上的数字很说明问题：

- 依赖 `@deepseek-ai/dsh-agent` 的包有 **96** 个。
- 依赖 `@deepseek-ai/dsh-agent-loop` 的包只有 **4** 个：`bundle/base`、`bundle/sdk-minimal`（两个组合包，负责选择并挂载默认驱动器）、`computer-use/cua-mcp`、`test-support/agent-loop-testkit`。
- 除 `agent-loop` 自身外，生产源码里没有文件从它导入；只在若干测试文件里出现。
- `dsh-agent` 自己不依赖 `agent-loop`；`agent-loop` 依赖 `agent`。方向是单向的。

`cua-mcp` 在包声明里依赖 `agent-loop`，但它的源码并不导入这个包，推测是用于组合【推断】。

驱动器是怎么接上去的？默认 loop 在构造时以 `ctx.effect(() => ctx.agents.setFactory(this.factory), 'agentLoop.setFactory()')` 注册工厂。`setFactory` 只允许一个工厂，已有工厂时抛 `an agent factory is already registered`；没有工厂时，创建或恢复会抛 `no agent factory registered (load an agent-loop plugin)`。注册同样是可逆副作用：loop 插件卸载，工厂也随之撤下。

工厂接口 `AgentFactory` 有三个方法：`createAgent` / `resume` / `createFromData`。创建出来的是 `AgentHandle { agent, dispose() }`，只有持有者能拆除它；`dispose()` 停下 loop、等待退出、注销 agent、移除 session、展开作用域。`createAgent` 的注释规定了创建的时序：进入并公告 Session，等待 setup 及其可选的同步提交，插入 Agent，等待 serial 的 `agent/created` 监听器结束后才释放排队的工作；失败回滚时，已经开始的创建公告由 `agent/disposed` / `session/disposed` 配对。事务与生命周期挂在 `ownerCtx`（调用者的 fiber 与作用域）上，不从工厂对象的注册上下文推断所有权。`resume` 打开持久会话的写句柄、读取并修复日志，而且必须在 `ctx.sessionPersistence` 存在之后调用。

这就是「无特权核心」在依赖图上的样子。把「Agent 句柄与事件词汇」和「驱动实现」拆成两个包，扩展通过 `ctx.agents` 取得 Agent、监听 `agent/*` 事件、调用 `agent.inject()`，于是换掉 loop 不需要改扩展。组合包是唯一应当点名具体 loop 的地方。反过来也成立：一项改造如果让外围插件去导入 `agent-loop` 的具体类型，就同时失去了替换驱动器的能力【推断】。

### `Agent` 约定里有什么

外围与驱动器之间的约定，落在 `Agent` 的实时面上：`options`、`session`、`model`、`inbox`、`status`、`ctx`，以及取消、等待、维护和四个输入入口。

四个输入入口的语义，卷二讲收件箱时已经见过，这里按约定重新列一遍：

| 方法 | 目标收件箱 | 是否唤醒 | 语义要点 |
|---|---|---|---|
| `followup(msg)` | `next-turn` | 是 | 成为自己那一轮的唯一普通消息 |
| `steer(msg)` | `next-step` | 是 | 空闲时开一轮；运行中在下一个 step 边界消费；步被拒绝则停在收件箱直到下次唤醒 |
| `inject(msg)` | `next-step` | 否 | 面向模型的上下文；空闲时挂起，直到 followup/steer 唤醒；可能错过已经认领过批次的请求 |
| `send(msg, target, wakeup)` | 指定 | 指定 | 上述三者的底层 |

「修登录超时」里用户中途插的那句「顺便把重试次数也改成 3」，就是经这类入口进入收件箱的。收件箱的每次变更都以 `agent/inbox/spliced` 落日志，可以从日志重建，所以外部送进来的输入天然可回放、可恢复。

`cancel(cause, options?)` 的约定：清空排队与 steering 工作（除非 `keepInbox`），并中止当前轮或轮间维护任务；同一次活动里**第一个 cause 胜出**；没有活动时取消只清队列，不中止任何东西，也不会为后续工作预先布防。实现上先清队列再中止活动；清队列若因持久化失败抛错，`finally` 仍会中止活动，错误再抛给调用方。不带 `keepInbox` 时，已闩锁的唤醒也一并清掉。`keepInbox` 保留排队与 steering 输入：活动轮仍被中止，但未开始与待处理的工作留给之后的轮，也不写带 `canceled` 结果的收件箱 splice。生命周期销毁本身就是一次 `disposed` 原因的取消，随后等待静止。cause 的取值是 `user` / `parent` / `hook{reason}` / `disposed`。在活动已被中止之后提交的唤醒输入，会被改投 `next-turn`，不会并入被中止的那一轮。

`runMaintenance(task)` 只在真正空闲的阶段运行，之后到来的唤醒输入留在收件箱直到任务结束；已有轮驱动或维护任务在运行时调用，会同步抛错。任务结束后回到空闲，若取消原因不是 `disposed`、有闩锁的唤醒且有待处理输入，就重放这次唤醒。`whenIdle()` 等到整个 agent 活动静止。状态在 `idle` 与 `running` 之间迁移，维护期间对外仍显示 `idle`。

一个自定义驱动器要能替换默认 loop，就必须把这些约定原样兑现，并且继续发出外围依赖的那些事件：`agent/pre-step`、`agent/request-error`、`agent/turn-stopping`、`agent/assistant-stream`。不发这些事件的驱动器，会让挂在上面的压缩、重试、上下文注入等外围失效。它还必须守住日志边界：`turn/*`、`step/*` 配对，失败步骤补写缺失的工具结果，`request/header` 的序列规则，收件箱变更落日志。还有几条约定不那么显眼，却同样决定外围看到的行为：

- **创建时序**：按上面的工厂时序公告、设置、插入、串行把关，失败时配对发出处置事件。
- **取消后的分类**：轮以 `aborted` 还是 `error` 收口，只看信号是否已中止，不看抛出的是什么错误。
- **认领的归还**：已认领但尚未开步的输入，在不带 `keepInbox` 的取消中被丢弃；带 `keepInbox` 或非取消失败时放回 `next-turn` 头部；崩溃遗留的认领在恢复附着时归还。
- **处置顺序**：`agent/disposed` 在驱动静止、作用域注册回卷之后、会话分离之前发出。

这些约定是从接口注释与默认实现推出来的【推断】，仓库里没有找到一份独立的驱动器一致性测试套件逐条覆盖。

---

## 五、门外的人，与门里的规矩

到这里，外围怎样长出来已经清楚了：通过服务 key 拿到能力，通过事件观察或拦截进行中的工作，通过日志追加自己的持久事实，通过 `Agent` 约定与驱动器打交道，并通过作用域把自己的注册限定在该在的地方。

但「能挂上去」不等于「怎么挂都行」。外围把时间写进决策消息，是因为它最终会作为 `user/message` 落进日志；如果有人想绕过日志直接塞进请求，省下一次写入，会发生什么？外围想换一种存储后端，能不能顺手放宽「seq 连续」？

下一篇把这些问题收拢成一张边界地图，然后回到开篇那场运行。
