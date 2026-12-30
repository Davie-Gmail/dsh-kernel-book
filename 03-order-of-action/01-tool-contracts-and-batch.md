# 工具契约与步内批调度

模型在「修登录超时」的第一步同时要了两个工具：`bash` 列目录，`read_file` 读登录路由。第二步它又 `grep` 了超时配置。前两卷已经把这条助手消息怎样产生、怎样落成 `assistant/message` 交代清楚了。现在要看的是：这条消息里那些 `tool-call` 块，怎样变成日志里的 `tool/call` 和表面上的 `tool/result`。

这件事看起来简单——找到工具，调用，把返回值写回去。把它放到真实运行里，简单会在几处同时裂开。

---

## 一、驱动器把这批调用交出去时，带着什么、要回什么

站在驱动器这一侧看。步结束流式调用、`assistant/message` 落盘之后，如果消息内容里有工具调用块，驱动器手里就多了一串还没有执行的意图。它自己不跑工具，而是把这批块原样交给工具系统；交出去之后，它只关心三件事：每个调用最后有没有结果，结果按什么顺序回来，以及这批调用在哪个轮、哪一步写进日志。交出去的东西在源码里叫 `ToolBatchInput`（`packages/core/tools/src/registry.ts`）：

| 字段 | 含义 |
|---|---|
| `calls` | 模型原始调用块，`arguments` 是**字符串** |
| `signal` | 调用方取消信号；agent-loop 传入的是本轮的 abort 信号 |
| `maxParallelToolCalls?` | 正整数；未给时用 `DEFAULT_MAX_PARALLEL_TOOL_CALLS = 10` |
| `agent?` | 提供作用域工具与执行上下文 |
| `toolStep?` | 本模型步声明过的工具集合（下一节） |
| `log?: { turn, step }` | 接收根 `tool/call` / `tool/result` 的已提交模型步，要求有 `agent`；省略则不写根调用/结果事件 |

回来的是 `ToolBatchResult = { results, additionalContexts, concluded }`。`results` 与输入调用一一对应、顺序相同；`additionalContexts` 是工具想在结果之后补给模型的上下文，驱动器把它们 splice 进 `next-step` 队列，留给下一步的步前闸门认领；`concluded` 表示某个成功结果声明了「本轮到此为止」。

服务入口 `ctx.tools.execute()` 的注释写得很直白：「One outcome is returned per input call in input order, including skipped calls on abort」，紧接着还有一句：「the batch never settles while started work is still running」。前一句是本卷的轴心：每个输入调用恰好一个结果，顺序即输入顺序，取消时被跳过的调用也不例外。后一句是它的时间条件：批次返回时，已经开始的工作必须都已结束，不能有一个调用还在后台跑着、结果却已经交回给驱动器。这两句是本篇的准绳：后面的调度、写入时序与失败补写，都是在回答怎样才能守住它们。

同一段注释还规定了根注册表的归属：「An accepted batch settles through the root it started with even if that root unloads.」批次一开始选定了哪个根，就由哪个根跑完；中途根被卸载，已经接受的批次仍能结算。若 Agent 选定的根缺失或已卸载，`execute()` 在开始之前就以 `ToolRegistryUnavailableError`（`TOOL_REGISTRY_UNAVAILABLE`）拒绝，不会换一个根来接手。

进入工具系统之前，还有一个分工要看清：**注册表本身不执行批次**。`ToolRegistry` 接口只有 `register` / `include` / `get` / `getAll`，源码注释说「a registry owns no batch execution of its entries」。注册表回答「有哪些工具、这个 Agent 能看见哪些」；批次由 `ctx.tools.execute()` 统一跑。把「集合」与「执行」分开，后面换一种模型调用工具的方式时，工具实现本身不必跟着变。

---

## 二、一个工具到底承诺了什么

在谈调度之前，得先知道一个「工具」在内核眼里是什么。

面向模型的部分很少：`ToolSchema` 只给 `name`、`description`、`parameters`。模型侧 schema 由 `projectToolSchema()` 按显式允许列表生成，`output`、`execute`、`projectContent`、`finalizeContent`、`timeoutMs`、`guidance`、`isConcurrencySafe`、`presentCall`、`presentResult` 都不进模型请求。模型只需要知道怎么叫它；至于它能不能并发、超时多久、结果怎样展示，是宿主与调度器的事。

宿主侧的 `ToolDefinition` 要回答的，是模型不必知道、宿主却必须知道的那几件事：它怎样被执行，返回的东西怎样才算合格，能不能和别的调用重叠，会不会超时，在哪台主机上跑，结果怎样展示。

先看执行本身。两项是必需的：`output: ToolOutputDefinition` 是规范输出声明；`execute(args, exec): Promise<unknown>` 只返回规范的、无损的 JSON 值。契约要求异步工作观察或转发 `exec.signal`，并在自己的工作静止之后才结算。执行器不会放弃这个 promise——它**也不能硬杀同进程代码**。这一点在下一篇讲中断时会再次碰到。`execute` 拿到的 `args` 是「losslessly snapshotted, frozen model arguments」。工具拿到的是冻结的快照，不是一块可以被谁改写的共享对象。

再看调度要问的两件事。能不能和别的调用重叠，由 `isConcurrencySafe?(args): boolean` 声明，只有精确返回 `true` 才允许并行；这一条后面讲分组时会成为关键。会不会超时，由 `timeoutMs?` 给出：它是协作式超时预算，由外围的超时策略执行，从不发给模型；声明它就等于断言这个工具会转发 `exec.signal`。另有 `guidance?: ToolGuidance`，一段旧有的系统提示词贡献，只在观察它的作用域能解析到这个定义时才渲染；新工具不鼓励使用。

工具在哪台主机上跑，由 `host?` 说明，取值 `'bound' | 'explicit' | 'independent'`。省略表示只在本地主机运行，指向其他主机的调用在进入策略之前就以 `HOST_UNSUPPORTED` 失败。`bound` 表示在调用指向的主机上运行，并从 `exec.host` 读取目标；`explicit` 与 `independent` 表示调用不指向主机。与之配合的 `origin?` 与 `resolveHost?` 由主机注册表使用：前者是主机注册表派生这个条目时所依据的定义；后者由主机注册表设置，根调用在参数快照之后、`tools/pre-execute` 之前调用一次，程序内的调用则继承父调用的目标。

最后是结果怎样变成给人、给模型看的东西。`projectContent?` 在 `tools/post-execute` 之前装上执行期准备好的内容；`finalizeContent?` 是模型可见内容的同步最后变换，对**每个**规范化结果（包括绕过 post-execute 的管线失败）恰好调用一次，返回 `undefined` 保留原内容，且必须是不抛错的全函数。`presentCall?` / `presentResult?` 则是 UI 展示意图，必须是纯函数，直播与回放都可能调用。

### 值与内容分开

`ToolOutputDefinition` 有三项：`schema` 对每个成功的规范值强制校验；`render(args, value)` 把已校验的参数与值纯投影成模型内容；可选的 `presentationMeta(args, value)` 生成可回放的展示投影，持久化在 `tool/result.meta`。

成功结果在管线里的落地顺序是：无损快照 → 按 `output.schema` 校验（违规则 `ToolOutputError` / `INVALID_TOOL_OUTPUT`；值不是无损 JSON 也归此）→ 深冻结 → `output.render` → 可选 `presentationMeta` → 读取是否声明了结束本轮。

为什么要把「值」和「内容」拆开？【推断】结构化的规范值留给需要它的调用方，模型上下文只接收渲染后的内容；规范值 `value` 刻意不写进持久事件，`ToolExecutionSuccess.value` 的注释写明「deliberately omitted from durable events」。对日志来说，留下来的是模型看见的那份内容，以及可选的展示元数据。

### 一次调用在管线里的身份

批次交给管线的每个调用，先是一份 `ToolExecutionInput`：`callId`、可选的 `rootCallId`、`name`、`arguments`、可选的 `agent` 与 `toolStep`、可选的 `parent`（存在即表示这是程序内的调用）、以及必填的 `signal`。准备阶段把它扩展成 `ToolExecution`：补上 `rootCallId`（默认等于 `callId`）、执行器分配的 `token`（一个 symbol，用来标识这一次执行）、策略之前捕获的 `definition`，以及在 `tools/pre-execute` 之前就固定下来的 `host`。工具本体拿到的 `ToolRunContext` 再多两个方法：`deferContext(context)` 把一条上下文推迟到本结果之后，由循环在 `tool/result` 之后处理；`concludeTurn()` 标记成功结果结束当前轮。

这些字段里，`definition` 连着下一节的问题：它是在策略之前捕获的，若缺失，或与模型步声明的不是同一个对象，调用就以 `UNKNOWN_TOOL` 失败。捕获的到底是哪一份定义，正是下面要回答的。

---

## 三、这一步声明过的工具，才是这一步能执行的工具

设想一个朴素的做法：模型返回调用时，按名字去注册表里找当前的定义，找到就执行。

短会话里它没问题。但注册表不是静止的。一个 Agent 看到的工具集合可以随作用域变化；插件可以在运行中装卸工具；同一个名字可以在不同时刻指向不同实现。模型发出请求之后、返回调用之前，中间隔着一整段流式输出的时间。如果这段时间里 `read_file` 被换成了另一个实现，朴素做法会拿一个**模型从未见过的定义**去执行模型的调用。回放时更糟：`request/header` 里记着当时发给模型的工具表，执行的却是另一个东西，日志重建不出当时的语义。

DSH 的回答是 `ToolStep`。`ToolStep.capture(tools, agent)` 在步前捕获注册表此刻提供给这个 Agent 的根条目。源码注释：

> Calls from that step execute only the exact declared entries……Additions and replacements made while the model responds take effect in the next step; a declared tool that is removed or withdrawn for the Agent fails the step's unstarted calls as UNKNOWN_TOOL.

`declares(definition)` 用对象同一性比较。

捕获发生在卷二讲过的步前装配里：agent-loop 在 `preStep` 中执行 `ToolStep.capture(this.loopCtx.tools, this)`，并把 `toolStep` 放进组装上下文，使提示词与请求里列出的工具和该步可执行的工具一致；执行批次时再把同一个 `toolStep` 传给 `tools.execute`。批次省略 `toolStep` 时，解析的是根注册表此刻的条目；agent-loop 从不省略它。

执行时的判定在 `ctx.tools.execute()` 选定根之后：解析函数先从根取出这个 Agent 可见的条目，再要求 `toolStep` 声明过它（`toolStep?.declares(entry) ?? true`），否则视为没有定义。

于是有一条很硬的规则：**模型这一步看见了什么，这一步就只能执行什么。** 模型响应期间新增或替换的工具，要到下一步才生效；这一步声明过、却在执行前被移除或对该 Agent 撤回的工具，其尚未开始的调用以 `UNKNOWN_TOOL` 失败。这和卷一那条「模型可见 ⟺ 已记录」是同一条思路在工具一侧的延伸：请求可重建，执行也必须能对上那次请求。【推断】

要看清 `ToolStep` 捕获到的是什么，还得知道注册表怎样把条目组合起来、一个 Agent 怎样看见或看不见某个工具。这里只交代到理解快照所需的程度。`ctx.tools` 把各作用域的工具贡献路由到该作用域选定的根注册表，并施加作用域限制与守卫。`register(tool)` 在调用方所在的作用域注册，到达该作用域及其后代作用域选定的根；`include(registry)` 让一个注册表在每次查询时读取另一个注册表的条目，被包含的一方仍保留所有权。`restrict(filter)` 只能在作用域上下文里调用，空过滤会抛错，不能点名保留的 `run_code`，`allow` 里出现未知的继承工具也会抛错；限制对继承工具取交集，不影响限制作用域自己的贡献。`get` / `getAll` 从作用域选定的根解析：根缺失或已卸载抛 `ToolRegistryUnavailableError`（`TOOL_REGISTRY_UNAVAILABLE`）；同一作用域内一个名字解析到多个定义，或注册表的包含形成环，抛 `ToolCompositionError`（`INVALID_TOOL_COMPOSITION`）。每个作用域只允许一个存活的根；根卸载后，这个选择保留为「不可用」，调用不会悄悄落到另一个根上，而是以 `TOOL_REGISTRY_UNAVAILABLE` 失败。根有两种：Native 根把作用域可见的全部注册交给模型直接调用；PTC 根只把 `run_code` 交给模型，其余工具作为程序内绑定。所谓「被源拒绝」，就是这种情形：根里登记过、但根不直接提供给模型的名字，由 `execute()` 构造的拒绝函数识别出来，在 `tools/pre-execute`、审批、守卫与执行包装器之前就以 `UNKNOWN_TOOL` 失败，错误消息列出这个 Agent 能直接调用的条目。两种根共享同一条执行管线。

两者还有几处差别，理解批次行为时用得上。PTC 根下，程序内的嵌套调用另记为只写日志的 `tool/ptc-dispatch-start` / `tool/ptc-dispatch`，`deriveMessages()` 忽略它们，子调用 id 形如 `<parent>:ptc:<n>`；根 `run_code` 独占串行，程序内并发由 `maxParallelSubCalls` 控制（默认 10，1 表示串行），调用总额度按 `floor(最终 timeoutMs / 60000 × maxSubCallsPerMinute)` 计算（`maxSubCallsPerMinute` 默认 1024）；运行时提供方必须报告 `language: 'typescript'`，否则组装与执行都拒绝，不回落到 Native。卸载时，Native 根保留已收到的注册，已接受的批次可以结算；PTC 运行时卸载后根保持不可用，新批次与提示词组装以 `TOOL_REGISTRY_UNAVAILABLE` 失败。另有 `AgentToolRegistry extends NativeToolRegistry`：只有提供方为某个 Agent 调用 `set(agent, names)` 之后，该 Agent 才能看到对应工具；不带作用域的视图列出全部已注册工具。

这几处背后是同一件事：根注册表决定「模型怎样调用工具」，直接调用或写程序，而工具实现本身不变。所以注册表接口只描述条目集合，执行管线共享。【推断】

---

## 四、串行太慢，按完成顺序写又会乱

「修登录超时」的第一步有两个调用，都是只读的。串行执行它们，墙钟时间是两者之和；并发执行，是两者中较慢的那个。调用一多，差别就明显。

但并发带来一个顺序问题。假设某一步模型按顺序要了 `grep`、`read_file`、`bash` 三个调用，`read_file` 最先回来，`bash` 其次，`grep` 最后。如果谁先完成就先写 `tool/result`，日志里结果的顺序就成了 `read_file`、`bash`、`grep`。而模型历史里的调用块顺序来自 `assistant/message`，是 `grep`、`read_file`、`bash`。

这还不是唯一的问题。同一份日志，若每次运行的完成顺序不同，回放出来的历史就不一样；结果之后的策略处理若能改写结果、附加上下文，那么策略看到结果的先后也会随运行而变。并发本来只该影响速度，不该影响语义。

DSH 的切分是：**派发可以重叠，提交严格按模型序。**【推断】策略与日志是可观察的顺序语义，工具本体是可重叠的执行，两者分开处理。

### 谁能并行：fail-closed

并不是所有调用都能重叠。两个只读调用重叠没有问题；一个写文件的调用和另一个读同一文件的调用重叠，结果就取决于谁先跑完。

并发安全性由工具自己声明 `isConcurrencySafe(args)`。调度分类 `executionMode` 的规则是 fail-closed：定义为空、没有 `isConcurrencySafe`、返回值不是精确 `true`、分类器抛错、解析本身抛错——一律按独占（`exclusive`）处理。只有明确说「我可以并行」的调用才并行。

`ToolExecutionMode` 只有两种：`{ kind: 'parallel' }` 与 `{ kind: 'exclusive' }`。独占调用单独运行，并构成排序屏障。

### 分组：独占是屏障

`executeToolBatch` 先校验 `maxParallelToolCalls`（显式给出但不是正整数时抛 `RangeError('maxParallelToolCalls must be a positive integer')`），再把每个调用块变成计划项。`arguments` 的解析：空串当作 `{}`；JSON 解析失败则保留原始字符串，交给工具自己的参数诊断。每个计划项持有独立的 `exec` 对象。

然后外层循环按模型序往前走，对下一个调用分类：

- 若是 `parallel`，组从它开始，一直延伸到**其后的全部调用**；
- 若是 `exclusive`，组只包含它自己。

组跑完返回消耗了几个调用，外层据此前进。并行组里若遇到一个重新分类后不再是并行的调用，就停在它前面，把它留给外层循环作为下一个独占屏障。

为什么并行组要「一直延伸到末尾」，而不是一次性切好所有组？因为组内每开始一个调用之前都会**重新分类**，而且重新分类发生在按序提交之后。源码注释：「Re-read later modes after ordered commits so registry changes can create a barrier.」外层循环同样在分类之前先提交：「Commit before classifying again so registry changes affect unstarted calls.」注册表可能在批次执行期间变化；前面调用的提交与它们的结果处理已经落定之后，再看未开始的调用此刻属于哪一类，它才可能成为一个新的独占屏障。【推断】

例如模型序为 `c0`（并行）、`c1`（并行）、`c2`（独占）、`c3`（并行），分组就是：

```text
[ c0, c1 ]   并行组
[ c2 ]       独占屏障
[ c3 ]       并行组
```

### 组内：有界滚动池

组内维护一个滚动池。只要没有被取消、还有未开始的调用、在飞的派发数小于 `maxParallelToolCalls`，就启动下一个。默认上限 10，限制的是**同时在飞的派发数**。agent-loop 的 `maxParallelToolCalls` 配置是正整数，默认即此值，且是可在运行中调整的配置项（`volatile()`），每批开始时读取一次。

启动一个调用的顺序是：先写 `tool/call`，再进入准备阶段（prepare）。

准备阶段是逐个 `await` 的。源码注释：「Ordered pre-execute may await; only dispatch/body overlaps.」策略阶段可能要等待——比如等一次审批——但它不会并发；真正重叠的只有派发与工具本体。所以准备阶段得到的结论（允许派发、被拒、被取消、参数非法……）天然按模型序产生。

准备阶段若已经得到结果，就把结果直接放进该调用的槽位，不进入派发；若可以派发，就启动派发，派发结算后把结果放进槽位。

### 提交：只跨连续的模型序槽

`commitReady` 从「下一个待提交的位置」开始，只要那个槽位已经有结果，就完成它（complete）、提交它（commit），然后前进一格。后面的调用即使先完成，也要等前面的提交。

于是「修登录超时」第一步的日志形状是：

```text
assistant/message   （内容里依次有 bash、read_file 两个 tool-call 块）
tool/call           bash
tool/call           read_file
...                 两者派发可以重叠；read_file 可能先回来
tool/result         bash         ← 仍先提交
tool/result         read_file
```

哪个先回来不影响日志顺序。若 `read_file` 先回来，它的结果先在槽位里等着，直到 `bash` 的结果提交之后才轮到它。

---

## 五、`tool/call` 是谁写的

卷一提过一句：`tool/call` 不是 agent-loop 直接写的，而是工具批调度写的。现在可以看得更细。

写日志的是批内的 `BatchSettlement`，而且只有 `input.log` 存在时才写。

调用**开始**时，`start(block)` 追加：

```ts
agent.session.append('tool/call', { turn, step, callId: block.id, name: block.name, arguments: block.arguments })
```

返回它的 `seq`。`arguments` 是模型产生的原始字符串。写入发生在准备阶段之前。

调用**提交**时，`commit(block, result, callSeq)` 追加：

```ts
agent.session.append('tool/result', {
  turn, step,
  message: createToolResultMessage({ callId: block.id, content: result.content, isError: result.isError }),
  ...result.error?.info ? { error: result.error.info } : {},
  ...result.meta !== undefined ? { meta: result.meta } : {},
}, { surfaceOp: 'append', sourceEventSeqs: [callSeq!] })
```

然后把结果与它附带的上下文收进批次结果。

两条事件的地位不同。`tool/call` **不是**表面事件；模型历史里的调用块来自 `assistant/message` 的内容。`tool/result` 是表面事件，以 `surfaceOp: 'append'` 进入表面，并用 `sourceEventSeqs: [callSeq]` 指回它对应的 `tool/call`。`tool/result.error` 只允许在 `message.isError === true` 时出现。

那么，为什么要在开始时就写一条不进表面的 `tool/call`？调用意图不是已经在 `assistant/message` 里了吗？

因为两者说的不是同一件事。`assistant/message` 说的是「模型要求了这个调用」；`tool/call` 说的是「这个调用已经开始被处理」。一个调用可能因为前面的独占调用还没跑完而排在后面，也可能因为取消而根本没轮到开始。有了 `tool/call`，事后才能区分「已经开始、结果却没留下」和「从未开始」。【推断】这个区分在卷四的崩溃补写里会成为关键；这里只需要看到，开始即记录，是为了让「开始」这件事本身成为可核对的事实。

---

## 六、一个调用经过的三段

调度把「谁先写」定了下来，但一个调用从开始到提交，中间还要穿过策略、本体和结果处理。这些环节里，有的可能要等人（审批），有的可以和其他调用重叠（本体），有的会改写结果、附加上下文，因而必须按模型序进行。若把它们混在一起，要么并发被等待拖住，要么结果处理的先后随完成顺序漂移。调度器因此把单个调用的执行拆成三段，源码注释：「Schedulers order prepare and complete calls while dispatch may overlap」。

**prepare（准备）**：在任何策略之前，先构造执行对象：快照 `callId`、`rootCallId`、`name`、`agent`、`parent` 与 `signal`，分配执行 token；按 `toolStep` 解析可见定义，并询问源是否拒绝这个调用；捕获定义的 `finalizeContent` 与 `projectContent`，所以内容投影用的是调用开始时的那一份；把参数快照为无损 JSON 并冻结（不是无损 JSON 就直接得到错误结果，`arguments` 置为 undefined，不运行策略）；解析执行主机目标；把原始调用方信号与 `bodyInvoked = false` 一起保存在执行对象之外。查找抛错（例如步内出现歧义）只让本调用失败，且发生在策略之前。被源拒绝的调用，若此时已取消则得到 `ABORTED_BEFORE_DISPATCH`——取消优先于拒绝——否则得到拒绝错误，都不再经过任何策略。

之后才进入策略：`tools/pre-execute`，必要时审批，再是守卫。策略的细节是下一篇的事。

**dispatch（派发）**：`tools/execute` 环绕工具体。派发开始时定义必须仍由源提供，否则 `UNKNOWN_TOOL`。工具体返回的若不是本派发标记的规范结果，就按所属输出契约重新校验与渲染。工具通过 `deferContext(context)` 推迟的上下文，被合并进结果的附加上下文，而且排在结果原有的 `additionalContexts` **之前**。调用方已取消且结果成功时，按本体是否已被调用，替换为 `ABORTED` 或 `ABORTED_BEFORE_DISPATCH`；包装器抛错则得到绕过 post-execute 的最终错误结果。

**complete（完成）**：按模型序进行。若准备阶段已经给出最终结果，直接收尾；否则先做定义自有的内容投影，再运行 `tools/post-execute`。收尾时无损物化，应用 `finalizeContent`，再次物化，然后发出 `tools/result` 通知；观察者失败只记警告。

`tools/post-execute` 的决策有两种主要形状。`accept` 可以替换 `content` 或 `value`（二者不能同时给，否则抛 `TypeError('tools/post-execute accept decision cannot replace both value and content')`；失败结果不能替换 `value`，否则抛 `TypeError('tools/post-execute cannot replace the value of a failed result')`），替换 `value` 会重新走一遍成功结果的校验与渲染。`block` 把结果变成 `isError`，内容为纠正性的 `feedback`，并可带上自己的 `info`；工具本体推迟的上下文在 block 时被丢弃，只保留 block 决策显式提供的上下文。决策附带的附加上下文追加在结果已有上下文之后。

这三段的名字，对应着常说的 `tools/pre-execute → tools/execute → tools/post-execute` 管线：执行前的策略、环绕本体的执行、执行后的结果处理。把它们放回调度里看，pre-execute 属于有序的准备，execute 属于可重叠的派发，post-execute 属于按模型序的完成。

---

## 七、批内的结果可以结束本轮

工具可以通过 `concludeTurn()` 把一个**成功的**最终结果标记为当前轮的终点。这个标记只存在于成功结果上（`concludesTurn` 只在 `ToolExecutionSuccess` 上），失败结果不可能带它。复合工具会转发嵌套结果的标记，「so only an authoritative nested success can conclude the enclosing run」。

批次提交时 `concluded ||= result.concludesTurn === true`，最后随批次结果返回。agent-loop 据此 `return result.concluded ? { kind: 'completed' } : null`。【推断】只让成功结果结束轮，是因为失败或被拒绝之后，模型通常需要看到错误并继续。

卷二还提过轮末的收尾询问；工具声明的结束同样不越过已经排进 `next-step` 的工作。

---

## 八、一步失败时，结果也要闭合

到这里，正常路径上每个调用都有了结果。可是批次也可能不是正常结束的。

一种是取消：批次因为取消而结束时**正常返回**，不为跳过的调用留下悬空记录。这是下一篇的主题。

另一种是调度器内部失败。此时批次先排空在飞的派发，再以 `ToolBatchExecutionError` 拒绝，`partial` 里只保留已经提交的结果与上下文。`execute()` 的注释对调用方提出了要求：「callers must stop dependent work and repair missing log results.」agent-loop 正是这样做的：捕获它，保留 `partial.additionalContexts`，再抛出原始原因；步失败的 catch 随后补写缺失的 `tool/result`。

为什么非补不可？因为模型下一次请求看到的历史，必须满足协议：助手消息里的每个工具调用，后面都要有对应的结果。留下一个没有结果的调用，下一次请求就可能被供应商拒收；即便不被拒收，模型也会面对一段自己无法解释的历史。

### 谁在记哪些调用还没有结果

设想步在批次中途抛了错：有的 `tool/call` 已经写了，有的调用可能连开始都还没记录，已经提交的结果只在 `partial` 里。这时要补写，先得知道哪些调用还欠着结果。等到失败之后再回头翻日志，并非不行，但更稳的办法是从步一开始就把这笔账记在手边。DSH 选的是后者：补写不是在失败之后回头翻日志，而是在步一开始就准备好了。`step/start` 写入之后，驱动器新建一个 `ToolCallRecovery`，并订阅本会话的事件，把每条事件交给它观察。它维护一个待回答调用的集合，保持插入顺序：

| 事件 | 动作 |
|---|---|
| `turn/start` / `turn/end` / `step/end` | 清空待回答集合 |
| `assistant/message` | 内容中每个 `tool-call` 块，以其 id 登记 `{ turn, step }` |
| `tool/call` | 若已登记该 `callId`，记录 `callSeq = event.seq` |
| `tool/result` | 仅当 `surfaceOp === 'append'`、已登记、且 turn/step 相同，才删除该待答项 |
| 其他 | 保留待答项 |

登记从 `assistant/message` 开始，而不是从 `tool/call` 开始，所以模型已经请求、批次却还没来得及写 `tool/call` 的调用也在其中。只有以 `append` 进入表面的结果才算回答；替换型的 `tool/result` 是同一结果的另一份副本，不算新的回答。

### 步抛错时写什么

`step()` 抛错时，catch 把 `toolRecovery.results()` 逐条追加为 `tool/result`，以 `surfaceOp: 'append'`，已开始的调用附上它的 `sourceEventSeqs`；补写本身若失败，抛出 `AggregateError([error, recoveryError], 'Step failed and its pending tool results could not be recorded', { cause: error })`。原错误继续向上抛，步最终仍由 `step/end` 关闭。

能确定的只有日志里有没有 `tool/call`。于是补写的结果分成两种，都是 `isError: true`：

| 日志里的记录 | `error` | 含义 |
|---|---|---|
| 没有对应的 `tool/call` | `{ name: 'ToolNotStartedError', code: 'TOOL_NOT_STARTED' }` | 助手请求了这个调用，但没有记录到它开始 |
| 有 `tool/call`，没有 `tool/result` | `{ name: 'ToolOutcomeUnknownError', code: 'TOOL_OUTCOME_UNKNOWN' }` | 已记录开始，但完成结果没有被持久记录 |

活动步失败时，`ToolCallRecovery` 使用默认原因 `interrupted`。合成消息的 id 为 `interrupted-tool-result-<callId>-<seq>`，模型可见文本按是否开始分为两种：

- 未开始：`The tool call was interrupted before the Harness recorded it as started. Retry it if it is still needed.`
- 已开始：`The tool call was interrupted after it was recorded, but no result was durably recorded. Its outcome is unknown. Decide whether to retry from the tool semantics: retry only if the operation is read-only or idempotent; if it may have side effects, first verify external state or ask the user. Do not retry blindly.`

这两个身份和取消时的合成结果不是一回事。取消时进程还在运行，知道调用有没有开始，所以能给出确定的 `ABORTED_BEFORE_DISPATCH` 或 `ABORTED`；步内部失败时，进程虽然也在运行，却已经不知道在飞的调用走到了哪一步，只能像事后回看日志那样，按有没有 `tool/call` 给出保守的结论。若取消与步内抛错同时发生，轮仍按信号状态归为 `aborted`，但补写的工具结果仍是这套保守结果。【推断】

`ToolCallRecovery` 还有别的使用者：进程崩溃之后重新打开的日志，以及从中间切出的分叉种子。它们面对的处境与活动步失败相似，却不完全相同，卷四会把这三种情形放在一起对照。这里只需记住本卷的底线：**每个输入调用恰好一个结果，按模型序提交；正常路径如此，取消时如此，失败的步也必须如此。**

---

## 九、回到第一步

用这一篇的眼睛再看「修登录超时」的第一步：

- 步前装配时捕获了 `ToolStep`，模型这一步看到的工具表与执行时用的定义是同一份。
- `assistant/message` 落盘，内容里依次是 `bash` 与 `read_file` 的调用块。
- 两个调用都声明可并行，进入同一个并行组。
- 每个调用开始时由批次写入 `tool/call`，然后进入有序的准备，再重叠派发。
- 结果按模型序完成并提交：先 `bash` 的 `tool/result`，再 `read_file` 的，各自以 `sourceEventSeqs` 指回自己的 `tool/call`。
- 两个结果都上了表面，下一步的请求从表面派生出历史，模型据此继续判断。

并发没有留下任何顺序上的痕迹；留下来的只有模型给出的顺序。

但这一步里的工具都是只读的。中段那次 `edit_file` 不一样：它要改用户的代码，执行之前弹了一次审批。用户也可能拒绝；用户还可能在工具跑着的时候按下停止。并发、有序、闭合，在有权限与中断介入时，还能不能守住？

下一篇。
