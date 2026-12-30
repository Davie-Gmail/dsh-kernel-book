# Cordis、三域事件与作用域

前四卷里，你见过很多名字：`session`、`agent-loop`、`tools`、`system-prompt`，还有压缩、重试、持久化。它们各自守着一段秩序。现在把镜头拉远，问一个此前一直没问的问题：这些东西是怎么被装到一起的？换掉其中一个，别的要不要跟着改？

仓库的架构文档开头有一句话，读起来像一句口号（`docs/architecture.zh.md`）：

> 产品的每一部分都是插件，包括模型适配器、工具注册表、会话日志，以及 agent loop 本身……不存在需要打补丁的特权内核。

这话说得很满。要让它成立，底下必须有一个能把「每一部分」都当插件来装、拆、换的底座。这个底座就是 **Cordis**，以 vendor 方式引入（`vendor/cordis`，`@deepseek-ai/cordis@4.2.0`）。

为什么拖到这一卷才讲它？因为它解决的问题，要等前四卷的秩序都立住之后才会真正出现。在你还不知道要组合什么、拦截什么、替换什么的时候，服务容器、事件分发、可逆注册只是一串框架术语。现在它们有了对象。

---

## 一、服务：按名字找，按依赖排

先看最朴素的组合方式：在代码里直接 `import` 另一个模块，拿到它的实现。

这样写，调用方和实现就绑死了。想把 JSONL 持久化换成 SQLite，所有 import 过它的地方都要动；想在测试里换成内存实现，同样如此。而且谁先初始化、谁依赖谁，都藏在模块加载顺序里，出了问题很难看清。

Cordis 换了一种接法：调用方不再点名实现，而是点名一个名字。**服务占据稳定的 `ctx.<key>`，插件用 `inject` 声明自己需要哪些服务，加载顺序由依赖表达，而不是由文件顺序决定。** 插件声明了所需的服务之后，会等待这些服务就绪才启动（`docs/cordis-primer.zh.md:11`），于是谁先谁后不再需要人手编排。

于是 `ctx.sessions`、`ctx.agents`、`ctx.tools`、`ctx.llm`、`ctx.systemPrompt`、`ctx.sessionPersistence`、`ctx.compaction`、`ctx.sessionProjections` 这些名字，成了各部分之间的接头。调用方对着 key 说话，key 背后站着哪个实现，由组合决定。仓库里就有现成的替换先例：SQLite 持久化提供者通过在 profile 中禁用 `session-persistence-jsonl`、插入 `session-persistence-sqlite` 来挂载，而内置 profile 仍用 JSONL。

有些能力并不是一个服务就能换掉的，它们分成三角：**定义**（一个稳定的接口）、**提供方**（某一种实现）、**消费方**（使用它的工具或插件）。文件系统、shell、沙箱都是这种能力 seam。换实现时，定义和消费方都不动。

---

## 二、注册是副作用，而且必须能撤销

装得上，还得拆得掉。

一个插件在加载时注册了一个工具、挂了一个监听器、往提示词里加了一段。如果卸载时这些东西还留着，下一次加载就会看到上一次的残影；热替换、按会话装卸、子代理结束时回收，全都会出问题。

Cordis 的做法是把**每一项注册都当作副作用（effect）**：监听器和注册归注册它的 fiber 所有——fiber 是 Cordis 为一个插件实例维护的运行时单元，插件的加载与卸载都落在它身上——fiber 卸载时，挂在它上面的副作用自动撤销。监听器的注册（`register`）正是通过 `ctx.fiber.effect` 挂到 fiber 上的。`ctx.on(...)` 注册监听器时会检查 `fiber.assertActive()`，在已释放的 fiber 上注册会抛 `INACTIVE_EFFECT`。`once` 则在首次调用前先注销自身。`on` 的选项里，传入一个布尔值是 `prepend: true` 的简写。注册前还会先以 `bail` 询问 `internal/listener`，若有非空返回值，就由那个返回值直接替换这次注册——这是 Cordis 留给框架内部的注册期拦截。

这条性质看起来只是生命周期管理，其实是「可替换」的前提。一个实现能被换掉，意味着它能被完整地拆走，不留下任何悬挂的钩子。

---

## 三、事件的三个域

前四卷里，你已经反复见过两类「事件」，只是当时没有必要给它们分域。

一类是日志里的 `turn/start`、`user/message`、`tool/result`、`compaction/summary`。它们落盘，重启之后还在，回放靠它们。

另一类是 `agent/pre-step`、`agent/assistant-stream`、`tools/pre-execute` 这样的名字。卷二讲步前闸门时说过，这道门对外开放了拦截与注入的口子；卷二讲流式时也说过，`agent/assistant-stream` 的帧只在进程内流动。它们不落盘。

架构文档把事件分成三个域（`docs/architecture.zh.md:65-69`）：

| 域 | 性质 | 用途 |
|---|---|---|
| 会话事件 | 持久，追加到日志，并经 `session/event` 广播 | 重新加载后仍需成立的事实 |
| Agent 事件 `agent/*` | 实时，携带活跃的 `Agent` | 观察或拦截进行中的工作 |
| 能力事件 | 实时，如 `fs/*`、`tools/*`、`llm/*`、`telemetry/*` | 不导入循环，就能附加策略和适配器 |

三个域的分界线只有一条：**事后仍然需要成立的事实，只能是会话事件。** 进程内协调事件只在当前进程、当前监听器集合里有效，不持久化，也不参与回放。一个扩展如果只在某个 `agent/*` 监听器里记住了某件事，却没有写进日志，恢复之后这件事就消失了。这是卷一「日志是唯一事实源」在事件层面的直接推论。

有几组名字长得很像，载体却不同，查日志时容易看错：

- `agent/inbox/spliced` 是**会话事件**，记录收件箱待处理列表的一次 splice，进日志；`agent/inbox/inserted`、`agent/inbox/claimed`、`agent/inbox/discarded` 是**进程内**通知。命名空间相同，载体不同。
- `agent/assistant-stream` 的 chunk 帧不入日志；它的持久对应物，是定稿的 `assistant/message` 或 `assistant/attempt` 里内嵌的 `stream`。
- `session/event` 本身不入日志，但它通知的是**已经提交**的会话事件，携带的是日志事实。
- `workflow/agent-start` / `workflow/agent-end` 是进程内事件，由 tool-workflow 的记录器转写成 `tool-workflow/*` 会话事件。

外围要持久化自己的状态，唯一的路就是往日志里追加一种新的会话事件。词汇的扩展靠声明合并：包在 `declare module '@deepseek-ai/dsh-session/types' { interface SessionEventMap { … } }` 里合并自己的事件，核心不必知道它们。本仓库里做这种合并的生产文件有 38 个，分布在 `core/agent`、`core/tool-registry-ptc`、`compaction`、`llm-retry`、`goal`、`interaction`、`subagent`、`team`、`session-title`、`experimental` 等处，合起来构成 51 种扩展事件，加上核心的 14 种，就是已知类型集合 `KNOWN_SESSION_EVENT_TYPES` 的 65 种。这个集合由 `pnpm run gen-persistence-catalog` 生成，`verify-persistence-catalog` 会拒绝陈旧的生成文件。

读取方靠这个集合判断「认识 / 不认识」。信封上的 `ignorable` 管的正是未知类型：缺省即必需，读取方遇到不认识、又没有 `ignorable: true` 的类型，必须拒绝重建会话；`ignorable` 若存在只能是 `true`。未知且可忽略的记录保留为不透明元数据，不进入表面，也不影响历史。`ignorable` 只管未知事件类型，不管已知事件内部的载荷变化。漏标只会让旧读取方拒绝打开，误标则会让读取方静默丢掉可能改变解释方式的事实，所以默认取拒绝这一侧。

声明合并解决的是「本构建要认识的新词汇」。实验中的插件有时只想给自己记一点状态，并不打算让读取方理解它，也不想为此扩充所有读取方都必须认识的词汇表。这类需求走另一条旁路：`plugin:` 记录。它的类型符合 `/^plugin:[a-z0-9][a-z0-9._-]*(?:\/[a-z0-9][a-z0-9._-]*)*$/u`，声明在单独的 `PluginRecordMap` 里，**永远不是 `SessionEventMap` 成员**，也不在已知集合中。写入经 `appendPluginRecord(session, type, data)`，提交的信封固定带 `ignorable: true`，与普通事件走同一条提交路径；读取用 `pluginRecordOf(event)`，要求 `ignorable === true` 且类型符合语法。只有 `packages/experimental/` 下的生产源码可以调用写入函数，由 `verify-plugin-record-callers` 门禁保证，发布包必须改为声明正式事件。这类记录永不进入模型表面，fork 与 resume 会随日志带走它们，但格式迁移只尽力保留，所以只适合所有者丢失了也不改变其余日志解释方式的插件自有状态。需要改变模型可见历史或回放语义的扩展，不能走 `plugin:`，必须声明 `SessionEventMap` 成员。全量清单见[附录 A](../appendix/A-events-reference.md)。

---

## 四、五种分发模式：协作关系决定模式

同一个事件总线，为什么要有好几种分发方式？

因为「通知」这件事里，藏着几种完全不同的协作关系。有的只是告诉别人发生了什么；有的要等所有人都做完；有的要挨个问，谁先给出答案就停；有的要把别人的处理过程整个包起来，在里面或外面动手脚。

Cordis 为此提供五种模式（`vendor/cordis/src/events.ts`）。模式是事件契约的一部分：每个事件只属于一种模式，并且只能用对应的方法分发。生成的事件目录会用 `@mode` 标签把声明和分发调用点交叉校验。所以模式选错，不是风格问题，是契约被破坏。

| 模式 | 分发函数形态 | 等待监听器？ | 返回值 | 出错时 |
|---|---|---|---|---|
| `emit` | 同步遍历 | 否 | 无 | 同步抛错全部收集，遍历结束后抛一个 `AggregateError`；监听器返回的 rejected promise 只记入该监听器自己的 logger |
| `parallel` | `async` | 是，并发 | `Promise<void>` | `Promise.allSettled` 后把所有 rejected 合成 `AggregateError` |
| `serial` | `async` | 是，按序 | 第一个 bail 值，否则 `undefined` | 监听器抛错或 reject 直接向外传播，并中止后续监听器 |
| `bail` | 同步遍历 | 否 | 第一个 bail 值，否则 `undefined` | 同步抛错向外传播；监听器若返回 promise，不会被等待，promise 本身也不算 bail 值【推断】 |
| `waterfall` | 同步函数 | 自身不等待 | 最外层监听器的返回值 | 抛错沿链向外传播 |

**bail 值**的判定是 `value !== null && value !== false && value !== undefined`。注意 `0`、`''`、`NaN` 都算 bail 值。

五种模式各自对应的协作关系，以及它们在内核里的落点：

- **emit：事后通知。** 监听器改变不了结果，也不能让调用方等它。`session/event`、`agent/assistant-stream`、`tools/result`、`agent/status` 都是 emit。`session/created` 的注释把这件事说得很直白：「A returned-promise rejection is logged but cannot retroactively veto this synchronous boundary.」
- **parallel：多个独立工作者都要完成，调用方等齐。** `session/flush` 是 parallel，持久化落盘要等所有参与者刷完。
- **serial：按序征询，任一方给出非空答复即停止。** `agent/created`（创建期的串行把关）和 `agent/turn-stopping` 是 serial。
- **bail：serial 的同步版本。** 全仓 `@mode bail` 共 5 处，都在 `packages/core` 之外（`host/webserver` 与客户端输入契约）。
- **waterfall：环绕中间件。** 既能在下游之前否决，也能在下游结果回来之后继续加工。`agent/pre-step`、`agent/request`（已弃用）、`agent/request-error`、三个 `tools/*-execute`、`system-prompt/assemble`、`llm/stream`、`compaction/summary-error` 都是 waterfall。

全仓 `@mode` 的计数是：emit 86、waterfall 27、parallel 11、bail 5、serial 2。

### waterfall 的几条硬性质

waterfall 是外围介入内核最常用的形态，它的实现值得逐行看（`events.ts:299-316`）：

```ts
waterfall(...args: any[]) {
  const [thisArg, hooks] = this._resolve('waterfall', args)
  const inner = args.pop()                       // 最后一个参数 = 最内层 next（默认行为）
  let index = 0
  const dispatch = () => {
    while (hooks[index]?.removed) index++          // 跳过本次分发开始后被注销的监听器
    const hook = hooks[index++]
    if (!hook) return inner()                     // 链尾：调用内置默认行为
    let called = false
    const next = () => {
      if (called) throw new Error('next() called multiple times')
      called = true
      return dispatch()
    }
    return Reflect.apply(hook.callback, thisArg, [...args, next])
  }
  return dispatch()
}
```

从这段代码里能直接读出几条性质。

**顺序就是嵌套。** 监听器按注册顺序排列，`prepend: true` 用 `unshift` 插到开头。waterfall 从下标 0 开始取，所以**先注册的在最外层**，`prepend` 的监听器也处在最外层。

每个监听器手里都有一个 `next`。**不调用 `next()` 就是否决。** 下游监听器和最内层的默认行为都不会执行。

而一旦调用，**`next()` 只能调用一次。** 同一个 `next` 第二次调用抛 `next() called multiple times`。

调用之后，**返回值先向内、再向外。** 外层监听器拿到的是 `next()` 的返回值，可以加工之后再向外返回。这正是「在下游结果上继续加工」的来源。

至于异步，**异步只存在于返回值里。** waterfall 本身不 await。监听器若是 `async`，它返回 Promise；`next()` 返回下游的返回值，监听器自己决定要不要 `await next()`。

最后，**最内层必须是函数。** 没有监听器，或链走到尽头时，直接调用 `inner()`；调用方没有传入它时会抛 TypeError【推断】。

分发器对同步与异步监听器一视同仁，返回值类型完全由事件声明决定，等待交给监听器和调用方，它自己就不需要知道链上有没有异步环节【推断】。代价落在监听器作者身上：同步的 waterfall 监听器如果调用了返回 Promise 的 `next()` 却不 await，拿到的就是 Promise 对象本身。

把 waterfall 换成 serial，外层监听器就看不到、也改不了内层的结果；换成 emit，就无法否决。卷二里那道步前闸门，之所以既能被拒绝、又能被改写进入的消息，靠的正是 waterfall 这种形态。下一篇会从门外走进去，看外围怎样用它。

### 「Awaited?」到底在问谁

Cordis primer 的分发表里有一列叫「是否 await？」，waterfall 那一行写的是「否」。可是你翻内核代码，经常会看到 `await ctx.waterfall('agent/pre-step', ...)`。两者看起来打架。

不打架。**这一列的主语是分发函数本身**：它问的是分发函数自身是否 await 监听器返回的 promise，也就是分发函数是不是 `async`、是不是返回一个需要等待的 Promise。按这个意思，emit、waterfall、bail 是「否」，parallel、serial 是「是」，与源码和 events API 文档完全一致。

「分发函数是否 await 监听器」和「返回值是不是 Promise」是两个问题。waterfall 的返回值类型就是最外层监听器的返回类型；内核里的 waterfall 事件普遍声明为返回 `Promise<...>`（例如 `system-prompt/assemble` 的 `next: () => Promise<PromptPresentation>`），所以调用方 await 的，是监听器链产出的那个 Promise，而不是分发器替它做的等待。反过来，serial 的监听器即使全是同步的，serial 本身仍是 `async` 函数，仍返回 Promise。

这个区别落到工程上有一个直接后果：**waterfall 或 serial 监听器花掉的时间，直接计入它所在的阶段。** 步前闸门在认领之后、`step/start` 之前运行，挂在 `agent/pre-step` 上的监听器每 await 一步，模型请求就被推迟一步。emit 监听器则相反：在里面做异步工作，没有任何人会等它。

### 分发看到的是快照

五种模式共用 `_resolve`。它先看第一个参数：若是对象或函数，就把它当作 `thisArg` 弹出，所以每个分发方法都有一个带显式 `this` 的重载；再弹出事件名。若事件名不是 `internal/` 开头，且存在 `internal/dispatch` 监听器，就先以 `emit` 发出 `internal/dispatch(mode, name, args, thisArg)`，供诊断使用。之后它用 `thisArg` 上的过滤函数筛监听器，取出的监听器是一个**快照数组**，所以分发过程中注册或注销监听器，不会改变本次遍历的集合。已注销的监听器带 `removed = true`，轮到它时被跳过；在 waterfall 里，被跳过的监听器等价于直接透传 `next`。

---

## 五、作用域：同一个进程里的多个 agent

一个进程里往往不止一个 agent：主会话之外，还有子代理，还有用不同 preset 组合出来的会话。如果工具、提示词片段、监听器的注册都是全局的，给某个 agent 定制的人设、工具变体、权限，就会漏到别的 agent 身上。

Cordis 本身提供的是按 fiber 归属的可逆注册。在它之上，DSH 加了一个库原语：**作用域（scope）**，位于 `packages/core/scope`。它是库，不是 Cordis 服务，没有 ctx key。

它的核心设计只有一句话：**同一个注册上下文，同时决定可见性和生命周期所有权。** 如果两者分开，就会出现「agent 已经销毁，它的工具仍然可见」，或者「注册跟着别的 fiber 一起消失」。

### 身份与铸造

要让注册分得清「这是谁的」，先得有一个能代表「谁」的东西。作用域用的是一个键：`ScopeKey = object`，不透明，按对象身份比较。默认 agent loop 以活跃的 `Agent` 对象自身为键（`this.scope = createScope(loopCtx, this)`），但原语从不检视这个对象。用对象身份，是因为 agent 对象本身就是天然唯一、生命周期一致的身份，不需要另建 id 映射；原语也不依赖 Agent 类型，因此可以被 preset 等其他地方复用。

有了键，还要有一个带着这个键的上下文，注册才有地方落脚。`createScope(ctx, key, options?)` 以一个**空插件 fiber** 为底座，再用 `extend` 把作用域标签写进上下文；作用域上下文因此继承创建插件的依赖。若 `options.parent` 给出，就在铸造时绑定父级。它还暴露 `rawDispose`，就是 `fiber.dispose` 本身，保持 Cordis disposer 的身份，便于嵌进有序的复合 effect。

注册表拿到一个上下文时，要知道它属于哪个作用域。`scopeOf(ctx)` 读取上下文上最近的作用域标签；没有标签就返回 `undefined`，表示全局。注册表用它决定把注册放进全局层还是某个作用域层。

拆除也要可靠。`dispose()` 是记忆化的：并发或重复调用共享同一个 Promise；它先等 fiber 释放，再循环等待异步拆除彻底停稳。默认 loop 在驱动机器结束后 `await machine?.scope.dispose()`，并把作用域的释放纳入复合拆除。agent 消失时，挂在它作用域上的注册随之消失。

### 父链：注册向下，事件向上

作用域之间可以有父关系，记在键级的父链里。父链的注释说得很清楚：**注册视图沿链向下继承**（子作用域看得见祖先的层），**事件放行沿链向上扩展**（标签为祖先的监听器，收得到发给后代的事件）。

这是同一个包含关系的两个视角。外层组合的贡献，应该对其中每个 agent 可见；外层组合也应该能观察其中每个 agent 的活动。两个方向都不反过来，内层的私有贡献就不会外泄。

父关系只能绑定一次，成环会被拒绝（`scope parent link would form a cycle`）；只有原绑定者持有的句柄才能重新链接。重新链接的注释限定了它的适用条件：仅在旧父级下产生的东西都不再被保留时才有效，也就是「空白会话重新组合」契约；这个关系本身看不到会话记录了什么。

产品里实际使用父链的地方，是 **preset 代际**，而不是父子 agent。preset 的每个代际铸造自己的作用域；agent 绑定时挂到所属代际之下，换代际时用原绑定句柄重新链接。于是 agent 作用域继承它的 preset 代际作用域里的注册，preset 作用域上的监听器也能观察到挂在该代际下各个 agent 的事件。

仓内 glossary 有一处说作用域「只有两层，采用扁平结构」。其中一半仍然成立：**subagent 不从父 agent 继承作用域注册**，默认 loop 铸造 agent 作用域时不传父级，父子关系记录为 `parentSession` 等 lineage 数据。但「扁平、只有两层」的说法已经不准确：原语支持任意深度的父链，产品也用它把 agent 挂在 preset 代际之下。准确的说法是：**全局 → 祖先作用域链（preset 代际等）→ 本作用域**，而父子 agent 之间没有作用域继承。

### 事件载体

注册解决了「谁看得见谁的贡献」，事件还有对称的一面：发给某个 agent 的事件，不该被别的 agent 的监听器收到。关于某个 agent 的事件，不是拿 agent 对象直接分发，而是经过一个**载体**：`scopeTarget(base, key)`。载体上挂着一个过滤函数，放行规则是：

1. 先保留 `base` 原有的 Cordis 过滤器（若有）。
2. 监听器的注册上下文没有作用域标签：全局监听器，放行。
3. 有标签：沿分发键的父链查找，标签等于分发键或它的任一祖先，放行；标签在分发键之下的，不放行。事件只向上流动。
4. 载体没有主体键时，只放行没有标签的监听器。
5. 以 `{ global: true }` 注册的监听器绕过过滤。

Cordis 的 `_resolve` 正是读取 `thisArg` 上的过滤函数来筛监听器，所以载体必须作为 `thisArg` 传入。载体只携带路由状态，真正的主体通过事件参数传递。

落到代码上：`agentCarrier(agent) = scopeTarget(agent, agent)`；`agentEvents` 返回把主体与载体绑在一起的分发器，并自动注入 `payload.agent`，loop 在构造时建一次并复用。工具流水线以 `scopeTarget(this.tools, exec.agent)` 分发，系统提示词组装以 `scopeTarget(this, scope)` 分发 `system-prompt/assemble`。

### 作用域注册表层

需要按作用域隔离的注册表，复用 `ScopedLayers`：一个立即构造的全局层，加上按需创建的精确作用域层。

读取分两种。`peek(scope)` 只看精确作用域，**有意不看父链**，用于读取某个作用域自己的限制、守卫等；读取从不创建层。`chainLayers(scope)` 则沿父链收集已存在的层，最远的祖先在前，精确作用域在后。把两者合成一份视图的是 `merge(scope, pick)`：它先放全局的具名条目，再按 `chainLayers` 的顺序覆盖，所以**最近作用域的同名条目胜出**。

写入走 `effect(ctx, action, options)`：它以 `scopeOf(ctx)` 决定放进哪一层，以 `ctx.effect` 决定所有权；`action` 同步返回 undo；撤销时若作用域层整体为空就回收；`notify` 默认开启；`action` 抛错时回收刚创建的空层；返回的是 `ctx.effect()` 的确切 disposer。

层里放条目的表有两种，区别在于条目有没有名字。`NamedEntries` 是插入有序的具名表，重名时抛调用方提供的 `duplicateError`，`insert` 返回幂等、只撤销本次插入的 undo；`AnonymousEntries` 每次追加分配唯一的 Symbol，值相等的条目彼此独立。

### 作用域不是什么

作用域不是沙箱，也不是权限边界，它只用于路由受信任的同进程插件。而且只有感知作用域的 API 才隔离状态：注册表要按 `scopeOf()` 归档，事件要经 `scopeTarget()` 分发；通过作用域上下文调用一个普通的 Cordis 服务，并不会改变那个服务的全局性。一个上下文只携带一个最近的作用域键，层级在键级父关系中，而不在上下文标签里。另外，把 `Scope.ctx` 交给别人，也就交出了创建者插件的服务解析范围。

---

## 六、底座给了什么

回头看架构文档那句口号。它能成立，靠的是这一篇里的三样东西：服务按稳定的 key 组合、依赖靠声明表达；注册是可逆的副作用，随所有者卸载；事件有三种域、五种分发模式，并且能按作用域路由。

但底座只回答了「怎么装、怎么拆、怎么隔离」。还有一个更具体的问题没有回答：外围插件想把当前时间、工作目录、环境状态送进模型视野，它从哪里进去？进去之后，卷一立下的「模型可见即已记录」还守得住吗？

下一篇从卷二留下的那道步前闸门的门外走进去。
