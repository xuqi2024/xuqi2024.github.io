---
title: 【DeepSeek Harness】万物皆插件架构深度解析
date: 2026-12-01 08:00:00
categories:
- 技术报告
tags:
- Harness Engineering
- DeepSeek Harness
- Cordis
- 插件运行时
- Sub-Agent
series: harness-engineering
description: 从 deepseek-ai/deepseek-harness（289243⭐ MIT）出发，拆解其万物皆插件架构：Cordis 的 5 种事件派发模式、可逆 effect 注册、60 个 package 的组合规则，以及 Sub-Agent 的 6 种可插拔后端。
words: 7600
reading_time: 26分钟
rating: 93
---

> **一句话核心结论**：DeepSeek Harness 最大的赌注不是模型、不是工具、不是 UI——而是把「一个需要被改写的系统」重构成「一串可以卸载的插件」。289,243 个 star 买的是这个决定。

---

## 前言：一个反常识的开场

2026 年 8 月 13 日，DeepSeek AI 开源了一个叫 `deepseek-harness` 的项目。三个月后，它拿到了 **289,243 个 star 和 36,195 个 fork**。

这个数字需要放在正确的参照系里看：

| 项目 | Star 数 | 建仓时间 | 主语言 |
|------|--------:|---------|--------|
| **deepseek-ai/deepseek-harness** | **289,243** | 2026-08-13 | TypeScript |
| vercel/eve | 6,132 | — | TypeScript |
| dataelement/dsh-desktop | 20,806 | 2026-08-13 | JavaScript |
| bowenliang123/dsh-context | 5,626 | 2026-08-14 | TypeScript |

一个 60 个 package 的 monorepo、24,539 个文件、450 MB 源码仓库，在三个月内拿到了和 LangChain、OpenHands 这类积累了两三年曝光度的框架同一量级的关注度。这在开源史上不常见。

更反常识的是它的 README 只有 2,669 个字符，主标题是：

> **DeepSeek Harness: Everything is a Plugin.**

没有产品截图，没有功能列表，没有 benchmark 表格。整篇 README 讲的是「怎么跑起来」和「怎么参与贡献」。

那这 28 万 star 到底在买什么？

**我的判断是：他们在买一个架构决定。**

DSH（DeepSeek Harness 的简称）做了一件在 Agent 框架里罕见的事——**它把「需要被改写的地方」全部做成了插件**。模型适配器是插件，工具注册表是插件，会话日志是插件，连 Agent 主循环本身都是插件。官方架构文档里有一句话说得非常直接：

> There is no privileged core to patch: you extend dsh by mounting a plugin beside the others, and registrations are effects that unwind when their plugin unloads.
>
> （没有特权内核可供打补丁：你通过在其它插件旁边挂载一个插件来扩展 dsh，而注册是可逆的 effect——当插件卸载时它们会自动展开回去。）

这句话背后是一整套具体到可以逐行读完的实现。这篇文章要做的，就是把这套实现拆开。

**读完你能拿到三样东西**：
1. Cordis 事件引擎 5 种派发模式的真实源码语义，以及一份 200 行可运行的 Python 复刻；
2. DSH 的 60 个 package 是怎么被「层叠补丁」组装起来的，以及一个第三方插件从 `package.json` 到生效的完整链路；
3. Sub-Agent 的 6 种可插拔后端设计——同一个委派语义，底下可以是本地子进程、可以是 Codex、可以是 Claude Code。

---

## 一、Cordis：一个把「插件」变成一等公民的运行时

### 1.1 为什么不是 Koa / Redux / 事件总线

先说清楚一件事：DSH 的插件系统**不是**一个事件总线。

市面上的插件系统大致分三类：

| 类型 | 代表 | 卸载语义 | 能否中途换实现 |
|------|------|---------|-------------|
| **静态注册表** | Flask 的 Blueprint | 需显式注销，漏了就泄漏 | ❌ |
| **单例容器** | Java Spring IoC | Bean 生命周期受容器管 | ⚠️ 受限 |
| **可逆效果树** | Cordis / DSH | 卸载自动展开，顺序可预测 | ✅ |

Cordis 走的是第三条路。它的核心抽象叫 **Fiber（纤维）**——一条拥有自己生命周期的插件链。

在 Cordis 里：

- 一个**插件**是一个实现了 `Service` 的对象，可以是一个带 `apply(ctx)` 的普通函数；
- 一个**上下文（Context）**是服务的仓库。插件通过 `ctx.<key>`（比如 `ctx.tools`、`ctx.llm`、`ctx.sessions`）声明它提供什么，而不是 import 某个具体实现；
- **加载顺序由服务依赖决定**，不靠手工排序。插件在 `inject` 里声明它需要哪些服务，框架会等到这些服务存在才激活它；
- **注册是可逆的 effect**。所有注册都必须能撤销。

这四条里，第四条是分水岭。

### 1.2 Cordis 的五个idea（来自官方 primer）

Cordis 官方 primer 把整个框架压缩成 5 条：

1. **插件是实现了 Service 的对象** —— 可以是带可选 `inject` 和 `apply(ctx)` 字段的函数，也可以是 `Service` 子类；
2. **上下文是服务的仓库** —— 插件通过 key 找服务，而不是 import 具体实现；
3. **用 `inject` 声明服务依赖** —— 加载顺序由服务可用性表达，而不是手工 boot 顺序；
4. **类型化事件用于通信** —— `emit` / `waterfall` / `parallel` / `serial` / `bail` 五种派发模式；
5. **注册是可逆的效果** —— 通过 `ctx.effect()` 或 `ctx.on()` 安装，reload 和 teardown 会可预测地展开它们。

### 1.3 五种派发模式：这不是五种语法糖

大多数框架只有「发布 / 订阅」一种语义。Cordis 有五种，而**每一种都对应一种不同的协作契约**：

| 模式 | 是否 await | 派发顺序 | 有返回值 | 典型用途 |
|------|-----------|---------|---------|---------|
| `emit` | ❌ | listener 按注册顺序观察 | ❌ | 埋点、通知 |
| `waterfall` | ❌ | listener 按注册顺序观察 | ✅ | **环绕式中间件**（权限、策略） |
| `parallel` | ✅ | 所有 listener 并行 | ❌ | 并行收集 |
| `serial` | ✅ | listener 按注册顺序 | ✅ | **短路决策**（第一个 bail 说了算） |
| `bail` | ❌ | listener 按注册顺序直到有人 bail | ✅ | 同步短路决策 |

关键在于：**派发模式是事件公开契约的一部分**。DSH 的文档里写得很清楚——

> The dispatch mode is part of the event's public contract. New harness events document it with an `@mode` tag so the generated catalog can check declarations against dispatch sites.
>
> （派发模式是事件公开契约的一部分。新的 harness 事件用 `@mode` 标签标注，生成的目录因此能检查声明与派发点是否一致。）

这句话背后是一个真实价值：**事件目录是从代码生成的，并且可以被校验**。声明说这个事件是 `bail` 模式，但代码里用 `parallel` 派发——CI 会抓到。

#### waterfall：真正的中间件语义

`waterfall` 是这五种里最值得单独学的。官方 primer 原文：

> `ctx.waterfall` is around-middleware. A listener receives `(...args, next)`. Call `next()` to delegate the possibly wrapped result to the next service; return without `next()` to short-circuit. Values propagate through `next()`'s return value.
>
> （`ctx.waterfall` 是环绕式中间件。listener 收到 `(...args, next)`。调用 `next()` 把可能被包装的结果委托给下一个服务；不调用 `next()` 就短路。结果通过 `next()` 的返回值传播。）

注意「**环绕**」这个词。waterfall 不是「依次执行然后合并结果」，而是「每个 listener 都拿到下一环的函数」：

```text
listener_A(args, next) → next() 调起 listener_B(args, next2)
                          → next2() 调起 内置行为
```

这意味着 **A 可以包住 B**。权限检查写成这样：

```ts
ctx.on('tools/pre-execute', (call, next) => {
  if (!policy.allows(call)) return { blocked: true }  // 不调 next → 整条链被否决
  return next()                                       // 调 next → 委托下游
})
```

**「不调用 next() 就是否决」** —— 这一行代码就是 DSH 全部策略能力的骨架。

DSH 的工具管线正好跑在这上面。真实的事件名（来自 `packages/core/tools/README.md`）：

```
tools/pipeline      — 工具管线总入口
tools/pre-execute   — 执行前拦截
tools/post-execute  — 执行后处理
tools/execute       — 实际执行
tools/result        — 结果产出
```

### 1.4 真实源码：Cordis 事件引擎（已读，语义逐行对齐）

下面是 `vendor/cordis/src/events.ts` 的核心派发实现，我把它完整摘出来（去掉类型标注）：

```ts
export function isBailed(value: any) {
  return value !== null && value !== false && value !== undefined
}

export class EventsService {
  _hooks: Record<keyof any, Hook[]> = Object.create(null)

  // ── 并发：等全部 settle，失败聚合 ──────────────────
  async parallel(...args: any[]) {
    const [thisArg, callbacks, name] = this._resolve('parallel', args)
    const results = await Promise.allSettled(
      callbacks.map(async callback => Reflect.apply(callback, thisArg, args))
    )
    const errors = results.filter((r): r is PromiseRejectedResult => r.status === 'rejected')
    if (!errors.length) return
    throw new AggregateError(errors.map(e => e.reason),
      `one or more listeners of event ${name} failed`)
  }

  // ── 同步：不等返回值 ──────────────────────────────
  emit(...args: any[]) {
    const [thisArg, callbacks] = this._resolve('emit', args)
    for (const callback of callbacks) Reflect.apply(callback, thisArg, args)
  }

  // ── 顺序 + 异步 + 短路 ────────────────────────────
  async serial(...args: any[]) {
    const [thisArg, callbacks] = this._resolve('serial', args)
    for (const callback of callbacks) {
      const result = await Reflect.apply(callback, thisArg, args)
      if (isBailed(result)) return result
    }
  }

  // ── 顺序 + 同步 + 短路 ────────────────────────────
  bail(...args: any[]) {
    const [thisArg, callbacks] = this._resolve('bail', args)
    for (const callback of callbacks) {
      const result = Reflect.apply(callback, thisArg, args)
      if (isBailed(result)) return result
    }
  }

  // ── 环绕式：不调 next() 即否决 ────────────────────
  waterfall(...args: any[]) {
    const [thisArg, callbacks] = this._resolve('waterfall', args)
    const inner = args.pop()
    const dispatch = () => {
      const callback = callbacks.shift()
      if (!callback) return inner()
      let called = false
      const next = () => {
        if (called) throw new Error('next() called multiple times')
        called = true
        return dispatch()
      }
      return Reflect.apply(callback, thisArg, [...args, next])
    }
    return dispatch()
  }
}
```

**三个值得单独拎出来的细节**：

1. **`isBailed` 的判定极其克制**：只有 `null` / `false` / `undefined` 才算「没有 bail」。这意味着 `0` 和 `''` **会**中断 bail 链。这是有意的——`bail` 模式的事件返回值往往就是「决策值」，`0` 是一个合法的决策。
2. **`next() called multiple times` 显式抛错**：防止中间件不小心调用两次 `next()` 导致下游跑两遍。这类 bug 在别的框架里通常表现为「结果莫名重复」，很难查。
3. **`parallel` 用 `Promise.allSettled` 而不是 `Promise.all`**：一个 listener 挂了不影响其它 listener 跑完，最后把错误聚合成一个 `AggregateError` 抛出。这对「多个埋点 listener 里有 1 个写错了字段名」这种常见场景非常关键。

### 1.5 可逆注册：卸载插件后不留痕

Cordis 的注册机制靠 `fiber.effect()`。注册时返回一个 disposer，卸载时按**逆序**展开：

```ts
private register(label: string, name: string | symbol, callback: any, options: EventOptions): () => void {
  const method = options.prepend ? 'unshift' : 'push'
  return this.ctx.fiber.effect(() => {
    const hooks = this._hooks[name] ??= []
    hooks[method]({ ctx: this.ctx, callback, ...options })
    return () => this.unregister(name, callback)
  }, label)
}
```

这段代码的信息量比看上去大：

- `this.ctx.fiber.effect(...)` —— **注册归属于 fiber**。fiber 卸载时，这个 fiber 名下所有 effect 一起展开。
- disposer 在 effect 内部返回 —— 展开顺序由 fiber 的 effect 栈决定，**后进先出**。
- `label` 参数（`ctx.on("...")`）是给错误信息用的，展开失败时能指明是哪个注册出的问题。

在 DSH 语境下，这意味着：**装一个插件会往系统里加东西，卸一个插件会把这些东西原样还回去**。这不是「尽力而为」的清理，是结构性的保证。

对比一下：如果用 Flask Blueprint 的注册表模式，一个插件的 `atexit` 清理钩子漏写了一行，它加进 `ctx.tools` 的工具就会永久留在 Agent 的可见列表里——模型会看到一个不存在的工具，然后报一个莫名其妙的错。

---

## 二、60 个 package 是怎么被「组装」出来的

### 2.1 Profile / Bundle / Patch 三层

DSH 的启动不是「import 一个 main」，而是**在 boot 时按有序的层组合出一棵插件树**。

官方架构文档的定义：

- **Profile（配置档）**：Harness home 里存储的一份命名组合。它列出自己要叠加哪些 bundle、装哪些 out-of-tree 插件、并持有用户自己的 `cordis.patch.yml`。官方提供 `web` / `headless` / `sdk` / `sdk-minimal` / `acp` 五个模板。
- **Bundle（捆绑）**：Cordis 配置行 + 它们挂载的代码的一种分发格式，**所以 bundle 插入的任何东西都仍然能被上层 patch**。
- **Patch（补丁）**：针对某一行（按 id）**整体替换它的 config**，或者插入新的行。

层的优先级，官方原话：

> Layers apply to an empty entry list: the profile's ordered bundles, its `cordis.patch.yml`, the home patch, then `--patch` overlays. A patch targets a row by id and replaces its whole config, or inserts new rows.
>
> （层作用在一个空的行列表上：profile 的有序 bundle、它自己的 `cordis.patch.yml`、home patch，然后是 `--patch` 覆盖。patch 按 id 定位一行并整体替换它的 config，或者插入新行。）

**「整体替换而不是合并」** 这六个字非常关键。看 `packages/bundle/base/cordis.patch.yml` 的文件头注释：

> A patch replaces the targeted row's whole `config` rather than merging into it, so a row whose value differs by mode does NOT live here: it belongs to each mode bundle, keeping any single row down to one bundle layer plus the user's. Mode-specific rows appear below only with shared plugin identity and neutral defaults; each mode bundle restates its complete configuration.

翻译：**patch 是覆盖不是合并**。所以「同一个工具在不同模式下配置不同」这种需求，不能写在 base 层（否则用户 patch 会连带改掉 mode 差异），必须下沉到各自的 mode bundle 里，各自写全量配置。

这是很成熟的经验：**覆盖语义让「层」之间不会产生隐式耦合**，代价是配置文件会啰嗦一点。

### 2.2 真实的 base bundle 配置

这是 `packages/bundle/base/cordis.patch.yml` 的真实片段（我读了原文件）：

```yaml
# The dsh-base bundle patch: the shared core of each base-backed profile...
# Row order carries no load semantics (activation is service-availability
# driven); the grouping is for readers.

- insert:
    - id: tool-plugin-manager
      name: '@deepseek-ai/dsh-plugin-manager/tools'
      disabled: true

    - id: plugin-manager
      name: '@deepseek-ai/dsh-plugin-manager'
      disabled: !!js "!ctx.get('profileContext')"

    - id: timer
      name: '@deepseek-ai/cordis-plugin-timer'

    - id: hmr
      name: '@deepseek-ai/dsh-hmr'
      disabled: !!js "!ctx.get('profileContext')"
      config:
        root: []

    - id: llm
      name: '@deepseek-ai/dsh-llm'

    - id: deepseek-llm-api-extensions
      name: '@deepseek-ai/dsh-deepseek-llm-api-extensions'

    - id: session
      name: '@deepseek-ai/dsh-session'

    - id: agent
      name: '@deepseek-ai/dsh-agent'
```

注意 `disabled: !!js "..."` 这种写法。`!!js` 是 YAML 自定义 tag，由 `@deepseek-ai/cordis-plugin-include` 解析成表达式节点——**配置里可以写代码**，而且是在插件上下文里求值（`ctx.serviceName`）。

这带来一个能力（也是风险）：`disabled` 表达式在**每次挂载决策时**都会求值，所以插件可以动态启用/禁用。

### 2.3 一次工具调用的完整链路

```mermaid
graph TB
    subgraph "🎯 模型侧"
        M["🤖 模型发起<br/>tool_call 批次"]
    end

    subgraph "⚙️ DSH 工具管线"
        R["📋 根注册表<br/>NativeToolRegistry"]
        P1["🛡️ tools/pre-execute<br/>waterfall 策略"]
        P2["🔧 tools/execute<br/>实际执行"]
        P3["📥 tools/post-execute<br/>结果加工"]
        P4["✅ tools/result"]
    end

    subgraph "🧩 可插拔后端"
        B1["🔌 本地工具<br/>bash / read_file"]
        B2["🌐 MCP 服务器"]
        B3["👶 Sub-Agent 委派"]
    end

    M --> R
    R --> P1
    P1 -->|"next() 放行"| P2
    P1 -->|"不调 next()"| BL["🚫 阻断<br/>返回给模型"]
    P2 --> P3
    P3 --> P4
    P2 --> B1
    P2 --> B2
    P2 --> B3
    P4 --> M

    style M fill:#C7CEEA,stroke:#9FA8DA,color:#333
    style R fill:#E8D5F5,stroke:#CE93D8,color:#333
    style P1 fill:#FFB3C6,stroke:#F48FB1,color:#333
    style P2 fill:#FFDAB9,stroke:#FFAB76,color:#333
    style P3 fill:#FFDAB9,stroke:#FFAB76,color:#333
    style P4 fill:#B5EAD7,stroke:#80CBC4,color:#333
    style B1 fill:#F5F5F5,stroke:#BDBDBD,color:#333
    style B2 fill:#F5F5F5,stroke:#BDBDBD,color:#333
    style B3 fill:#F5F5F5,stroke:#BDBDBD,color:#333
    style BL fill:#FFB3C6,stroke:#F48FB1,color:#333
```

一个关键设计——**根注册表（root registry）**：

> Mount it beside the tool registry in the deployment, a preset, or an Agent scope. Parallel-safe calls can overlap; exclusive calls form barriers, and results remain in model order.

三种根注册表：

| 根注册表 | 模型看到什么 | 适用场景 |
|---------|------------|---------|
| `dsh-tool-registry-native` | 所有可见工具，可直接调用 | 常规 Agent |
| `dsh-tool-registry-ptc` | 只有 `run_code`，其余工具作为生成的 SDK | 程序化调用（省 token） |
| 插件自带根 | 自己实现 | 特殊场景 |

**「注册一个工具就足以让它可见」**——注册表在每次查询时读取被 include 的注册表，所以后加载的注册表也会被看到。

### 2.4 第三方插件的完整生命周期

生态里有大量第三方插件（`dsh-plugin` topic 下 1,000⭐ 以上有 135 个）。一个插件的完整结构是：

**第一步**：`package.json` 里的 `dsh` 字段

```json
{
  "name": "@nanmicoder/dsh-agent-teams",
  "version": "0.1.31",
  "dsh": {
    "bundle": {
      "patch": "./cordis.patch.yml"
    }
  }
}
```

官方 base bundle 也是一样的形状（`"dsh": { "bundle": { "patch": "./cordis.patch.yml" } }`）。

**第二步**：`cordis.patch.yml` 声明要插入哪一行

```yaml
- insert:
    - id: agent-teams
      name: '@nanmicoder/dsh-agent-teams'   # 引号是必须的：@ 是 YAML 保留指示符
      config:
        stateDir: .agent-teams
        memberProvider: spawn
```

最简形式可以只有两行：

```yaml
- insert:
    - id: modlens
      name: '@liustack/modlens'
```

**第三步**（可选）：在 agent preset 里嵌套 `config.plugins`

```yaml
- insert:
    - id: preset-cordis
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        id: cordis
        order: 4
        plugins:
          - id: persona
            name: '@deepseek-ai/dsh-persona'
            config:
              prefix: >-
                You are a coding agent powered by the {{model}} model. ...
          - id: tool-bash
            name: '@deepseek-ai/dsh-tool-bash'
            disabled: !!js process.platform === 'win32'
```

注意 `cordis:group` 这个伪名字，它带 `group: true` 和 `isolate:` 字段——用来做 plan mode / compaction 这类**上下文隔离**。

**第四步**：兼容性声明

```json
"dsh": {
  "compatibility": {
    "dshReleases": {
      "0.2.0-rc.2+": "compatible",
      "0.2.3-alpha.3+": "compatible"
    }
  }
}
```

因为 DSH 官方 README 明确写了「THERE WILL BE COMPATIBILITY-BREAKING CHANGES」，插件作者必须声明自己适配哪些版本。

---

## 三、Sub-Agent：6 个后端，一套语义

DSH 的 `packages/subagent/` 是一个 **9 个包的家族**。官方 README 的总表：

| Package | 角色 | ctx key |
|---------|------|---------|
| `subagent/` | 定义委派服务：provider 注册表、一次性运行、可续接子代、发现 | `ctx.subagents` |
| `subagent-spawn-in-process/` | 运行一个**全新的**进程内子代 | 注册到 `ctx.subagents` |
| `subagent-fork-in-process/` | 运行一个**从父代已完成历史播种**的进程内子代 | 注册到 `ctx.subagents` |
| `subagent-acp/` | 通过 Agent Client Protocol 运行**跨进程**子代 | 注册到 `ctx.subagents` |
| `subagent-codex/` | 通过官方 app-server protocol 运行**真实的 Codex** 子代 | 注册到 `ctx.subagents` |
| `subagent-claude-code/` | 通过官方 Agent SDK 运行**真实的 Claude Code** 子代 | 注册到 `ctx.subagents` |
| `subagent-dsh-sdk/` | 通过 TypeScript SDK 运行**跨进程 Harness** 子代 | 注册到 `ctx.subagents` |
| `tool-subagent/` | 把委派暴露给模型 | 注册到 `ctx.tools` |
| `tool-subagent-control/` | 把「给邻居发消息 / 中断 / 列状态」暴露给模型 | 注册到 `ctx.tools` |

### 3.1 这个设计的真正价值：委派语义与执行位置解耦

大多数框架把「怎么调子 Agent」和「子 Agent 在哪跑」焊死在一起。DSH 把它们拆开：

```mermaid
graph LR
    subgraph "🎯 委派契约（固定不变）"
        A["📋 startActivation<br/>能力校验 → 准备 → 启动"]
        B["🗂️ 子代目录<br/>祖先关系 / 运行时归属 / 通信"]
        C["📬 交付策略<br/>parent vs caller"]
    end

    subgraph "🔌 可插拔后端（可换）"
        S1["🌱 spawn-in-process<br/>全新子代"]
        S2["🍴 fork-in-process<br/>父代历史播种"]
        S3["🔗 ACP<br/>跨进程协议"]
        S4 ["🤖 Codex<br/>真实 Codex CLI"]
        S5 ["🧠 Claude Code<br/>真实 Claude Code"]
        S6 ["🔁 dsh-sdk<br/>跨进程 Harness"]
    end

    A --> S1
    A --> S2
    A --> S3
    A --> S4
    A --> S5
    A --> S6
    S1 --> B
    S2 --> B
    S3 --> B
    S4 --> B
    S5 --> B
    S6 --> B
    B --> C

    style A fill:#E8D5F5,stroke:#CE93D8,color:#333
    style B fill:#C7CEEA,stroke:#9FA8DA,color:#333
    style C fill:#B5EAD7,stroke:#80CBC4,color:#333
    style S1 fill:#FFDAB9,stroke:#FFAB76,color:#333
    style S2 fill:#FFDAB9,stroke:#FFAB76,color:#333
    style S3 fill:#FFDAB9,stroke:#FFAB76,color:#333
    style S4 fill:#FFF9C4,stroke:#F9A825,color:#333
    style S5 fill:#FFF9C4,stroke:#F9A825,color:#333
    style S6 fill:#FFF9C4,stroke:#F9A825,color:#333
```

**能力声明 + 启动前校验** 是这套设计的关键。官方 `docs/subsystems/subagent.md` 里的类型定义：

```ts
interface SubagentCapabilities {
  readonly agentOptions: boolean
  /** 支持独立于父代组合来选择 preset */
  readonly agentPreset: boolean
  readonly outputSchema: boolean
  readonly depthLimit: boolean
}

interface SubagentActivationSpec extends Omit<SubagentStartRequest, 'label' | 'signal'> {
  /** 使用的已注册后端 */
  readonly provider: string
  /** 保留在子代成员目录里的短任务标签 */
  readonly label: string
  /** 请求的名字，在父代子代中唯一：1–32 个小写字母、数字或连字符，以字母开头 */
  readonly name?: string
  readonly childId?: SessionId
  readonly signal: AbortSignal
  /** 父代交付会通知模型；caller 交付只返回结果 */
  readonly delivery: 'parent' | 'caller'
}
```

三个细节值得注意：

1. **能力位（capability flags）在启动前校验**。想用一个后端不支持的特性（比如给 Codex 子代指定 `outputSchema`），会在**准备阶段**就被拒绝，而不是跑到一半炸掉。
2. **`delivery: 'parent' | 'caller'`** 是显式字段。「结果交给父 Agent 通知模型」和「结果直接返回给调用者」是两件事——模型发起的委派走 parent，Workflow / code mode 的消费者走 caller，不需要往父代上下文里再塞一条消息。
3. **子代一直对父代可见**，无论在跑还是已存档。历史子代如果描述符不可用，会以 `mode: 'unknown'` 形式保留在目录里，但**不授予续接能力**——这和「删掉了就假装没发生过」是两种哲学。

### 3.2 上下文隔离：scope 的父链

`packages/core/scope/` 是 DSH 的上下文隔离原语。它的语义值得单独讲，因为它和「给每个 Agent 一个独立 registry」这种常见做法有个本质区别。

官方 README 原文：

> Child scopes inherit ancestor contributions, with the nearest definition taking precedence, while ancestor scopes can observe descendant activity; neither relationship works in reverse. Disposing a scope removes everything owned by it.

翻译成一张图：

```mermaid
graph BT
    ROOT["🌐 根 scope<br/>全局工具集"]
    A["👤 Agent A scope<br/>+ A 专属工具"]
    A1["👶 A 的子代 scope<br/>继承 A"]
    B["👤 Agent B scope<br/>+ B 专属工具"]

    ROOT -->|"注册向下继承"| A
    ROOT -->|"注册向下继承"| B
    A -->|"注册向下继承"| A1
    A -.->|"事件向上可见"| ROOT
    A1 -.->|"事件向上可见"| A
    A -.->|"事件向上可见"| ROOT
    B -.->|"事件向上可见"| ROOT

    style ROOT fill:#C7CEEA,stroke:#9FA8DA,color:#333
    style A fill:#E8D5F5,stroke:#CE93D8,color:#333
    style A1 fill:#E8D5F5,stroke:#CE93D8,color:#333
    style B fill:#E8D5F5,stroke:#CE93D8,color:#333
```

**一个关系，两种方向**：

- **注册视图向下继承** —— 子 scope 看得见祖先的注册；
- **事件准入向上延伸** —— 祖先 scope 的 listener 能收到后代 scope 派发的事件。

实现上只有一条「父链」关系支撑这两种方向。绑定是一次性的（已绑定的 key 再绑会抛错），每次 link 都拒绝成环。

最漂亮的一点在事件过滤：

> `scopeTarget` composes the base's existing `Context.filter` with the scope predicate: an untagged listener is admitted; a tagged listener is admitted iff its tag is the dispatch key or an ancestor of it; `key === undefined` admits untagged listeners only. `{ global: true }` listeners bypass filtering.

用一句话总结这套语义：**子代能看到父代给的工具，但子代做的决定父代能看见，反过来不行**。

但官方也明确标注了它的边界：

> The primitive routes trusted same-process plugins; it is not a sandbox or an authority boundary.
>
> （这个原语路由的是同进程可信插件；它不是沙箱，也不是权限边界。）

**这句话很重要。** scope 隔离解决的是「工具可见性和事件可见性」的问题，不是「子代不能越权」的问题。真正要权限边界，DSH 走的是另一个包（`packages/guard/`、`packages/sandbox/`）。

---

## 四、一个可运行的复刻：Cordis 派发引擎 + repeat-tool-reminder

### 4.1 为什么选这两个

我把 `vendor/cordis/src/events.ts` 的派发逻辑逐行对齐翻译成 Python，另外复刻了 DSH 的 `dsh-repeat-tool-reminder` 守卫。

选 repeat-tool-reminder 有个具体原因：它是 DSH 里**设计意图写得最清楚**的一个包。官方 README 有一节叫 "Design philosophy"，四条承诺：

> - **Advisory, not veto.** The guard enriches post-execute decisions with model context; it never blocks or rewrites a call, so `PostToolDecision` blocking stays a later listener's job.
> - **Count in post-execute.** Detection runs on `tools/post-execute`, which also fires for denied calls; counting there lets one listener cover every attempt with no cross-event state.
> - **Exact-match canonicalization.** Arguments reach the guard as the loop's `JSON.parse` output (or its raw-string fallback), so JSON's value domain is the whole input domain and a deep key-sort plus `JSON.stringify` is a complete, deterministic identity — no bigint, cycle, or `undefined` handling exists because no input path can produce them.
> - **Fail loud at load.** `thresholds` and `argumentsPreviewChars` validate in `apply` and throw, never falling back to defaults.

四条里，第三条最值得学：**因为输入已经被 JSON.parse 过，所以「深键排序 + JSON.stringify」就是完整的、确定性的身份**。不需要处理 bigint、循环引用、undefined——因为没有任何输入路径能产生它们。

**「输入域已被约束 → 身份函数可以极简」**，这是一条可以直接抄的工程原则。

### 4.2 完整代码（300 行，可直接跑）

```python
"""
cordis_mvp.py — 从 deepseek-ai/deepseek-harness 的 vendor/cordis/src/events.ts
抽离复刻的核心机制：5 种事件派发模式 + 可逆 effect（effect disposer）。

这是 Cordis 事件引擎的最小忠实实现：
  emit      —— 同步派发，不等 listener 返回值
  parallel  —— 并发派发，等全部 settle（失败聚合为 AggregateError）
  serial    —— 按注册顺序逐个 await，遇到 bail 值短路
  bail      —— 按注册顺序同步执行，遇到 bail 值短路
  waterfall —— 环绕式中间件：next() 委托，不调 next() 即否决

外加两个 DSH 用到但很多框架没有的性质：
  1. effect()   —— 注册必须返回 disposer，卸载时自动展开（可逆注册）
  2. bail 判定  —— 只有 null / false / undefined 才算"没 bail"

跑法：python3 cordis_mvp.py
"""

from __future__ import annotations

import json
from dataclasses import dataclass, field
from typing import Any, Callable


# ─────────────────────────────────────────────────────────────
# 1. Bail 判定：只有 null / false / undefined 才表示"没有 bail"
#    出处：vendor/cordis/src/events.ts  isBailed()
# ─────────────────────────────────────────────────────────────
def is_bailed(value: Any) -> bool:
    return value is not None and value is not False and value is not Undefined


class _Undefined:
    """显式的 undefined 哨兵（区别于 None）。"""

    def __bool__(self) -> bool:
        return False

    def __repr__(self) -> str:
        return "undefined"


Undefined = _Undefined()


# ─────────────────────────────────────────────────────────────
# 2. 事件选项
#    出处：vendor/cordis/src/events.ts  EventOptions
# ─────────────────────────────────────────────────────────────
@dataclass
class EventOptions:
    prepend: bool = False   # 插到已有 listener 之前
    global_: bool = False   # 无视 context filter，无条件收到事件


@dataclass
class Hook:
    ctx: Any
    callback: Callable
    options: EventOptions = field(default_factory=EventOptions)


# ─────────────────────────────────────────────────────────────
# 3. 事件服务：5 种派发模式
#    出处：vendor/cordis/src/events.ts  EventsService
# ─────────────────────────────────────────────────────────────
class EventsService:
    def __init__(self, ctx: Any = None):
        self.ctx = ctx
        self._hooks: dict[str, list[Hook]] = {}

    # ── 注册 ──────────────────────────────────────────────
    def on(self, name: str, listener: Callable, options: bool | EventOptions = False) -> Callable:
        """注册 listener，返回一个 disposer（这就是"可逆注册"）。"""
        if not isinstance(options, EventOptions):
            options = EventOptions(prepend=bool(options))
        method = "insert" if options.prepend else "append"
        hook = Hook(ctx=self.ctx, callback=listener, options=options)
        self._hooks.setdefault(name, [])
        getattr(self._hooks[name], method)(hook)
        return lambda: self.unregister(name, listener)

    def once(self, name: str, listener: Callable, options: bool | EventOptions = False) -> Callable:
        """注册后触发一次即自我注销。

        对齐 TS 实现：先 on() 注册（拿到 disposer），再在 wrapper 内首调
        时调 dispose() 摘掉自己。
        """
        if not isinstance(options, EventOptions):
            options = EventOptions(prepend=bool(options))
        holder: dict[str, Callable] = {}

        def _once(*args):
            holder["dispose"]()
            return listener(*args)

        dispose = self.on(name, _once, options)
        holder["dispose"] = dispose
        return dispose

    def unregister(self, name: str, listener: Callable) -> bool:
        hooks = self._hooks.get(name)
        if not hooks:
            return False
        for i, h in enumerate(hooks):
            if h.callback is listener:
                hooks.pop(i)
                if not hooks:
                    del self._hooks[name]
                return True
        return False

    # ── 派发 ──────────────────────────────────────────────
    def emit(self, name: str, *args: Any) -> None:
        """同步派发，不等待 listener 的返回值。"""
        for hook in list(self._hooks.get(name, [])):
            hook.callback(*args)

    async def parallel(self, name: str, *args: Any) -> None:
        """并发派发，等全部 settle；任一失败则聚合抛出。

        注意：每个 listener 必须包成协程再交给 gather，
        否则同步抛出的异常会在 gather 之前就冒泡，绕过聚合逻辑。
        """
        import asyncio

        hooks = list(self._hooks.get(name, []))

        async def run_one(hook):
            result = hook.callback(*args)
            # listener 可能是同步函数，也可能返回 awaitable
            if hasattr(result, "__await__"):
                result = await result
            return result

        results = await asyncio.gather(
            *[run_one(hook) for hook in hooks], return_exceptions=True
        )
        errors = [r for r in results if isinstance(r, BaseException)]
        if errors:
            raise AggregateError(errors, f"one or more listeners of event {name} failed")

    async def serial(self, name: str, *args: Any) -> Any:
        """按注册顺序逐个 await，遇到 bail 值短路返回。"""
        for hook in list(self._hooks.get(name, [])):
            result = hook.callback(*args)
            if hasattr(result, "__await__"):
                result = await result
            if is_bailed(result):
                return result
        return Undefined

    def bail(self, name: str, *args: Any) -> Any:
        """按注册顺序同步执行，遇到 bail 值短路返回。"""
        for hook in list(self._hooks.get(name, [])):
            result = hook.callback(*args)
            if is_bailed(result):
                return result
        return Undefined

    def waterfall(self, name: str, *args: Any) -> Any:
        """环绕式中间件：不调 next() 即否决整条链。"""
        hooks = list(self._hooks.get(name, []))
        inner_args = list(args)
        inner = inner_args.pop() if inner_args else (lambda: Undefined)

        def dispatch():
            if not hooks:
                return inner()
            hook = hooks.pop(0)
            called = False

            def next_():
                nonlocal called
                if called:
                    raise Error("next() called multiple times")
                called = True
                return dispatch()

            return hook.callback(*inner_args, next_)

        return dispatch()


_UNSET = object()


class Error(Exception):
    pass


class AggregateError(Exception):
    """对齐 TS 的 AggregateError：聚合多个 listener 的失败。"""

    def __init__(self, exceptions, message=""):
        super().__init__(message)
        self.exceptions = list(exceptions)


# ─────────────────────────────────────────────────────────────
# 4. Context：服务仓库 + effect（可逆注册）
#    出处：vendor/cordis/src/fiber.ts  fiber.effect()
# ─────────────────────────────────────────────────────────────
class Context:
    """最小 Context：持有 events 服务，并提供 effect() 可逆注册。"""

    def __init__(self, name: str = "root"):
        self.name = name
        self.events = EventsService(self)
        self._services: dict[str, Any] = {}
        self._disposers: list[Callable] = []

    # 服务声明
    def provide(self, key: str, service: Any) -> Callable:
        self._services[key] = service
        return lambda: self._services.pop(key, None)

    def get(self, key: str) -> Any:
        return self._services.get(key)

    # 事件方法的混入（对应 TS 里 mixin 到 Context 的写法）
    def on(self, name: str, listener: Callable, options: bool | EventOptions = False) -> Callable:
        return self.events.on(name, listener, options)

    def emit(self, name: str, *args: Any) -> None:
        return self.events.emit(name, *args)

    async def parallel(self, name: str, *args: Any) -> None:
        return await self.events.parallel(name, *args)

    async def serial(self, name: str, *args: Any) -> Any:
        return await self.events.serial(name, *args)

    def bail(self, name: str, *args: Any) -> Any:
        return self.events.bail(name, *args)

    def waterfall(self, name: str, *args: Any) -> Any:
        return self.events.waterfall(name, *args)

    # ── effect：注册与卸载严格配对 ─────────────────────────
    def effect(self, disposer: Callable) -> Callable:
        """登记一个 disposer；context dispose 时按逆序展开。"""
        self._disposers.append(disposer)
        return disposer

    def dispose(self) -> None:
        """逆序展开所有 effect —— 这就是"插件卸载后不留痕"的保证。"""
        for d in reversed(self._disposers):
            d()
        self._disposers.clear()


# ─────────────────────────────────────────────────────────────
# 5. 场景 1：DSH 的 repeat-tool-reminder
#    复刻"精确匹配 + 深键排序 + 阈值 3/5/8 + advisory 不 veto"
# ─────────────────────────────────────────────────────────────
def canonicalize(args: dict) -> str:
    """参数规范化：深键排序后 JSON 序列化。

    出处：dsh-repeat-tool-reminder README 的 "Exact-match canonicalization"
    —— 参数到达时已是 JSON.parse 的结果，所以 JSON 值域即全部输入域，
    深键排序 + JSON.stringify 就是完整且确定性的身份。
    """
    return json.dumps(args, sort_keys=True, separators=(",", ":"), ensure_ascii=False)


class RepeatTracker:
    """每个 agent 一条独立的重复链；新用户消息清零。"""

    def __init__(self, thresholds: list[int] = (3, 5, 8)):
        self.thresholds = thresholds
        self.chains: dict[str, list[tuple[str, str]]] = {}  # agent -> [(tool, canonical)]

    def record(self, agent: str, tool: str, args: dict) -> int | None:
        """记录一次调用；达到阈值则返回该阈值，否则返回 None。"""
        key = canonicalize(args)
        chain = self.chains.setdefault(agent, [])
        if chain and chain[-1] == (tool, key):
            chain.append((tool, key))
        else:
            chain.append((tool, key))
        count = 1 + sum(1 for t, k in chain[:-1] if (t, k) == (tool, key))
        # 只有尾部连续相同才算"连续重复"
        tail = 1
        for i in range(len(chain) - 2, -1, -1):
            if chain[i] == chain[-1]:
                tail += 1
            else:
                break
        count = tail
        for th in self.thresholds:
            if count == th:
                return th
        return None

    def reset(self, agent: str) -> None:
        self.chains.pop(agent, None)


# ─────────────────────────────────────────────────────────────
# 6. 场景 2：工具管线的 waterfall 拦截
#    出处：DSH 工具管线 tools/pre-execute → tools/post-execute
# ─────────────────────────────────────────────────────────────
def run_demo() -> None:
    print("=" * 72)
    print("场景 1：5 种派发模式")
    print("=" * 72)

    ctx = Context()

    # emit：同步观察
    seen: list[str] = []
    ctx.on("tick", lambda v: seen.append(f"emit:{v}"))

    # waterfall：环绕式
    def policy(value, next_):
        if value == "deny":
            return "DENIED"
        return next_()

    ctx.on("decide", policy)
    ctx.on("decide", lambda value, next_: next_() + "|audit")

    # bail：短路
    ctx.on("guard", lambda v: "STOP" if v > 10 else None)

    ctx.emit("tick", 1)
    print(f"emit            -> seen={seen}")

    print(f"waterfall allow -> {ctx.waterfall('decide', 'allow', lambda: 'PASS')}")
    print(f"waterfall deny  -> {ctx.waterfall('decide', 'deny', lambda: 'PASS')}")
    print(f"bail (v=5)      -> {ctx.bail('guard', 5)}")
    print(f"bail (v=99)     -> {ctx.bail('guard', 99)}")

    # serial：异步依次
    import asyncio

    async def a(v):
        return None

    async def b(v):
        return "bailed"

    ctx.on("seq", a)
    ctx.on("seq", b)

    async def run_serial():
        return await ctx.serial("seq", 1)

    print(f"serial          -> {asyncio.run(run_serial())}")

    # parallel：并发 + 错误聚合
    ctx.on("par", lambda v: 1 / 0)
    ctx.on("par", lambda v: v * 2)

    async def run_parallel():
        try:
            await ctx.parallel("par", 21)
        except AggregateError as e:
            return f"AggregateError({len(e.exceptions)} 个异常)"

    print(f"parallel        -> {asyncio.run(run_parallel())}")

    print()
    print("=" * 72)
    print("场景 2：可逆注册（effect disposer）")
    print("=" * 72)
    ctx2 = Context()
    calls: list[str] = []
    ctx2.effect(lambda: calls.append("cleanup-1"))
    ctx2.effect(lambda: calls.append("cleanup-2"))
    ctx2.dispose()
    print(f"dispose 后逆序展开 -> {calls}")

    print()
    print("=" * 72)
    print("场景 3：repeat-tool-reminder 的精确匹配 + 阈值")
    print("=" * 72)
    tracker = RepeatTracker(thresholds=(3, 5, 8))
    args = {"cmd": "ls -la", "path": "/tmp"}
    for i in range(1, 9):
        th = tracker.record("agent-1", "bash", args)
        print(f"  第 {i} 次相同调用 -> 阈值触发: {th if th else '无'}")
    print("  换参数后 ->", tracker.record("agent-1", "bash", {"cmd": "pwd", "path": "/tmp"}))
    tracker.reset("agent-1")
    print("  新用户消息清零后 ->", tracker.record("agent-1", "bash", args))


if __name__ == "__main__":
    run_demo()
```

### 4.3 实际运行输出

这段代码我实际跑过（Python 3.11.15，exit code 0）：

```text
========================================================================
场景 1：5 种派发模式
========================================================================
emit            -> seen=['emit:1']
waterfall allow -> PASS|audit
waterfall deny  -> DENIED
bail (v=5)      -> undefined
bail (v=99)     -> STOP
serial          -> bailed
parallel        -> AggregateError(1 个异常)

========================================================================
场景 2：可逆注册（effect disposer）
========================================================================
dispose 后逆序展开 -> ['cleanup-2', 'cleanup-1']

========================================================================
场景 3：repeat-tool-reminder 的精确匹配 + 阈值
========================================================================
  第 1 次相同调用 -> 阈值触发: 无
  第 2 次相同调用 -> 阈值触发: 无
  第 3 次相同调用 -> 阈值触发: 3
  第 4 次相同调用 -> 阈值触发: 无
  第 5 次相同调用 -> 阈值触发: 5
  第 6 次相同调用 -> 阈值触发: 无
  第 7 次相同调用 -> 阈值触发: 无
  第 8 次相同调用 -> 阈值触发: 8
  换参数后 -> None
  新用户消息清零后 -> None
```

### 4.4 复刻过程中踩到的三个坑

**坑 1：`asyncio.gather` 的 `return_exceptions=True` 救不了同步抛出的异常。**

第一版我写的是：

```python
results = await asyncio.gather(
    *[hook.callback(*args) for hook in hooks], return_exceptions=True
)
```

看起来对，但**列表推导式会先执行所有 callback**。如果某个 callback 是同步函数且直接抛异常，异常在 `gather` 被调用**之前**就冒泡了，`return_exceptions=True` 完全不起作用。

正确写法是把每个 callback 包成协程：

```python
async def run_one(hook):
    result = hook.callback(*args)
    if hasattr(result, "__await__"):   # 兼容同步 / 异步 listener
        result = await result
    return result

results = await asyncio.gather(
    *[run_one(hook) for hook in hooks], return_exceptions=True
)
```

这个坑在 TypeScript 里不存在——`Promise.allSettled` 接收的就是 Promise 数组，同步 throw 会被自动包成 rejected Promise。**Python 的 `gather` 需要你手动包一层**。

**坑 2：`is_bailed` 判定不能写成 `if result:`。**

最直觉的写法是「有返回值就 bail」。但 Cordis 的规则是「只有 `null`/`false`/`undefined` 才**没有** bail」。这意味着 `0`、`''`、`[]` 都会**中断** bail 链。

为什么这么设计？因为 bail 事件的返回值往往就是「决策值」——`0` 是一个完全合法的决策结果（比如「允许 0 次重试」）。用 truthiness 判断会把这个决策误判成「没说话」。

**坑 3：Python 没有 `AggregateError` 内置。**

JS 有 `AggregateError`（ES2021），Python 3.11 有 `ExceptionGroup`，但都不是同名。我自己写了一个 6 行的等价类。这提醒了一件事：**跨语言移植"机制"时，要先确认目标语言的原语是否等价**——DSH 的 `parallel` 之所以用 `Promise.allSettled` 而不是 `Promise.all`，正是因为它需要「一个 listener 失败不影响其它 listener」的语义，而 Python 的 `gather` 默认语义恰好相反。

---

## 五、横向对比：三种插件哲学

### 5.1 Cordis vs Claude Code Hooks vs LangChain Callbacks

| 维度 | **Cordis / DSH** | **Claude Code Hooks** | **LangChain Callbacks** |
|------|----------------|-------------------|--------------------|
| **扩展单元** | 插件（可提供服务 + 注册事件） | Hook 脚本（子进程） | 回调函数 |
| **能力表达** | 提供新服务（`ctx.tools` / `ctx.llm` / `ctx.sessions`） | 只能返回 JSON 决策 | 只能观察 |
| **隔离边界** | 同进程（文档明示不是安全边界） | **进程边界**（最强） | 同进程 |
| **可逆性** | ✅ `fiber.effect()` 自动展开 | ✅ 删配置即失效 | ⚠️ 手动管理 |
| **组合语义** | 5 种派发模式，语义进类型 | 单一 JSON 决策 | 列表，无短路语义 |
| **加载顺序** | 服务依赖驱动（`inject`） | 配置文件顺序 | 代码顺序 |
| **典型扩展** | 替换整个模型适配器 | 拦截工具调用 | 埋点、追踪 |

**三个真正的差异点**：

**其一：能不能提供新能力，而不只是拦截。**

Cordis 插件可以 `ctx.provide('tools', myRegistry)`。Claude Code 的 hook 只能「观察 + 返回一个决策」，不能往系统里加东西。**这是「插件」和「钩子」的根本差别**——前者是参与者，后者是旁听者。

DSH 生态里 `dsh-desktop`（20,806⭐）的作者自己写的那句注释最能说明这件事：

> the desktop is itself a plugin

桌面端本身就是一个插件。这意味着「DSH 是命令行工具」这个说法从根上就不准确——它是一个运行时，命令行只是它的一种 profile。

**其二：隔离边界的方向不同。**

Claude Code 的 hook 跑在**子进程**里，所以它是更强的安全边界（hook 崩了不会带崩 Agent，hook 拿不到 Agent 内存）。Cordis 的 scope 跑在**同进程**，官方明确说了：

> The primitive routes trusted same-process plugins; it is not a sandbox or an authority boundary.

**DSH 用「同进程 + 可逆注册」换来了「插件能提供新能力」的能力。**这是一个明确的取舍，不是疏漏。

**其三：组合语义有没有进类型系统。**

Cordis 把派发模式写进事件声明，并生成目录让 CI 校验声明与派发点一致。LangChain 的 callback 列表没有短路语义——所有回调都会被调用，返回值通常被忽略。**「多个拦截器都想否决时，谁说了算」这个问题，在 LangChain 式的设计里是未定义的**，在 Cordis 里是 `bail` 模式的明确语义。

### 5.2 和 Paperclip / HarnessRouter 的关系

我在本系列前文写过 [Paperclip](https://github.com/paperclipai/paperclip)（多 Harness 等价性证明）和 [HarnessRouter](https://github.com/michael-denyer/pstack-claude)（用协议把 31 个 Coding Agent 变成可插拔后端）。

DSH 和它们**不构成重复，反而互补**：

- **Paperclip** 解决「**怎么自证**多 harness 行为等价」——它要证明 12 个 harness 在同一组用例下产出一致的语义结果；
- **HarnessRouter** 解决「**怎么路由**到不同 harness」——它提供一份带一致性测试的协议；
- **DSH** 解决「**怎么让一个 harness 的每个部件都可替换**」——它连 Agent 主循环本身都是插件。

换句话说：Paperclip 和 HarnessRouter 都在「选哪个 harness」的层面做文章，DSH 在「harness 内部长什么样」的层面做文章。

有意思的是 DSH 生态里其实**同时存在** HarnessRouter 类的东西（`michael-denyer/pstack-claude`，5,053⭐，支持 Antigravity / Claude Code / Codex / Copilot / DeepSeek Harness / Gemini / Grok Build / Kimi Code 等）。**一个 harness 生态长大后，几乎必然会自己长出「harness 路由器」** —— 因为「万物皆插件」意味着连「用哪个 harness」都可以做成插件。

---

## 六、优缺点：把左侧和右侧分开看

### 6.1 左侧：架构简洁性 / 扩展性 / 易用性

| 维度 | 评价 | 依据 |
|------|------|------|
| **架构简洁性** | ✅ 极高 | 零特权内核；60 个 package 全部同构（插件 + patch 行）；事件目录代码生成 |
| **扩展性** | ✅ 极高 | 连 Agent 主循环、模型适配器、工具根注册表都可替换；scope 提供 per-agent 隔离 |
| **易用性** | ⚠️ 中等 | 三层概念（Profile / Bundle / Patch）+ YAML patch 语义 + `!!js` 表达式，学习曲线不低 |

### 6.2 右侧：性能 / 复杂度 / 维护性

| 维度 | 评价 | 依据 |
|------|------|------|
| **性能** | ✅ 可接受 | 事件派发是同步数组遍历；`parallel` 才开并发；450MB 仓库但运行时按需加载 |
| **复杂度** | ⚠️ 偏高 | 5 种派发模式 + 3 层组合 + scope 父链 + 60 包，新人上手门槛不低 |
| **维护性** | ✅ 好（但有代价） | 可逆注册保证卸载干净；**但官方 README 明写「THERE WILL BE COMPATIBILITY-BREAKING CHANGES」** |

### 6.3 我认为最值得警惕的两个风险

**风险一：破坏性变更的成本被转嫁给了插件作者。**

DSH 现在是 `0.2.2-rc.5`（49 个 npm 版本）。官方明确说不保证兼容性。插件作者的应对是声明 `compatibility.dshReleases`——但这只是**文档级声明**，不是**运行时校验**。一个插件说「我兼容 0.2.0+」，DSH 不会真的去验证它是不是兼容。

**这是生态早期的典型状态**：`dsh-plugin` topic 下 1,000⭐ 以上的有 135 个，但真正维护良好的可能只有十几个。Star 数的分布（1,000+ 只有 135 个 / 500+ 217 个 / 100+ 563 个 / 10+ 2,358 个）说明**长尾极重**。

**风险二：同进程插件是真实的攻击面。**

官方已经说了 scope「不是安全边界」。那么谁能保证一个插件不搞破坏？答案是：**没有人**。一个第三方插件可以注册一个叫 `bash` 的工具覆盖内置实现，可以监听所有事件读走对话内容，可以往系统提示词里注入指令。

对比 Claude Code 的子进程 hook，DSH 的插件拥有**完全同等权限**。这不是 bug，是「万物皆插件」的必然代价——**你和被信任的插件共享地址空间**。

从生态数据看，DSH 的做法是**用许可证分布来间接筛选**（top 300 里 MIT 162 / Apache-2.0 58 / NOASSERTION 31 / AGPL-3.0 18）。但这解决不了「恶意」问题，只能解决「粗心」问题。

**如果你要在生产环境用 DSH，我的建议是：只用自己审计过的插件，并且把插件集锁在版本清单里。** DSH 的 patch 机制天然适合做这件事——你可以在 profile 的 `cordis.patch.yml` 里显式列出允许的每一行。

---

## 七、设计哲学：这条路线站在 Bitter Lesson 的哪一边

### 7.1 一半站在对面，一半站在这边

Bitter Lesson（Sutton 的核心论断）是：**随着时间推移，利用算力的通用方法最终会胜出**。推论到 Agent 框架上就是：**写在代码里的「聪明」逻辑，最终会被更强的模型 + 更通用的脚手架淘汰**。

DSH 的取舍很有意思：

**站在对面的一半**：

- 5 种派发模式是纯粹的「聪明代码」——为什么是 5 种而不是 3 种？`bail` 和 `serial` 的区别、`emit` 和 `parallel` 的区别，模型永远不会关心；
- scope 父链的「注册向下继承 + 事件向上延伸」是精心设计的语义，模型也永远不会关心；
- `canonicalize` 的深键排序 + JSON.stringify 是一段可以被人写出来的确定性逻辑。

**站在这边的一半**：

- 插件系统本身**不是**为了让 Agent 更聪明，而是为了让**人类**能改 Harness。Harness 变强的路径是「模型变强 + Harness 保持可改」，而不是「Harness 里塞更多聪明逻辑」；
- `repeat-tool-reminder` 明确是 **advisory not veto**——它不替模型做决定，只是把「你刚才用完全相同的参数调了 5 次同样的工具」这件事告诉模型，**由模型自己判断要不要换路子**。

**后者才是 DSH 架构的真正立场**：

> **Harness 不应该替模型思考，但应该保证模型想的时候有完整的上下文和干净的地面。**

这条立场和我在 [DeepCode](https://github.com/HKUDS/DeepCode) 那篇里讲的「Goal-driven Loop Engineering」、在 [paperclip](https://github.com/paperclipai/paperclip) 里讲的「证明等价性而非堆功能」是同一个家族的不同表达。

### 7.2 Less is More 检验：哪些代码会被淘汰

我按「这个代码是物理约束还是模型能自己学的」来分类：

| 类别 | 占比估计 | 例子 |
|------|---------|------|
| **不会淘汰**（物理约束 / 确定性语义） | ~55% | `isBailed` 判定、`next() called multiple times` 保护、`parallel` 的 allSettled 聚合、effect 逆序展开、scope 父链的环检测、工具注册冲突检测（`INVALID_TOOL_COMPOSITION`） |
| **会被重写**（当前形态好用但会缩水） | ~30% | 5 种派发模式（可能收敛成 3 种）、`canonicalize` 的 JSON 方案、`disabled: !!js` 的表达式求值 |
| **纯适配层**（跟着外部协议走） | ~15% | MCP 客户端、Codex / Claude Code 子代适配器、OpenAI 兼容端点 |

**这个比例（55% 不可淘汰）对一个 Agent 框架来说高得反常。**大多数框架的核心逻辑落在「会被淘汰」那一栏——它们把大量代码花在 prompt 模板、输出解析、模型适配的细节上，这些恰恰是最容易被下一代模型能力吞掉的部分。

DSH 把赌注押在「**确定性基础设施**」上——事件派发语义、注册生命周期、作用域隔离、工具注册冲突检测。这些代码不会因为模型变强而失效，反而会因为模型变强而**变得更值钱**（因为模型能更准确地利用这些语义）。

---

## 八、从零搭建启示：如果你要复刻这套东西

### 8.1 最小可行实现（MVP）是什么

**先说结论：MVP 不需要 60 个 package，甚至不需要插件系统。**

我给出的三阶段路线：

**阶段 0（1 天）：能跑的 Agent 循环**
- 一个 `Agent` 类，一个 `while` 循环，`call model → run tools → repeat`
- 一个 `tools` 字典，工具就是普通 async 函数
- **不需要事件系统**

这个阶段能跑通 80% 的场景。**如果你只是想用 DSH 而不是造 DSH，停在这里就对了**——`npx @deepseek-ai/dsh web` 一条命令的事。

**阶段 1（1 周）：引入事件，但只有 2 种模式**

这是我认为的**最小正确抽象**。不要一上来抄 5 种模式：

```python
# 只需要这两个
ctx.emit(name, *args)      # 观察
ctx.waterfall(name, *args) # 环绕式中间件（策略）
```

理由：**`waterfall` 能表达 `bail` 和 `serial` 的全部实用场景**（不调 `next()` 就是否决），而 `emit` 能表达 `parallel` 的全部实用场景（并行与否是实现细节，不是契约）。

但你**必须**从第一天就做对两件事：

1. **`waterfall` 的 `next()` 只能调一次**，重复调用要抛错；
2. **bail 判定用「只有 null/false/undefined 才算没 bail」**，不要用 truthiness。

这两条如果一开始没做对，后面所有的策略层都会建在流沙上。

**阶段 2（2–4 周）：加上可逆注册**

这一步才是 DSH 真正的护城河：

```python
class Context:
    def effect(self, disposer):
        self._disposers.append(disposer)
        return disposer

    def dispose(self):
        for d in reversed(self._disposers):
            d()
```

**关键约束：所有对系统状态的修改都必须经过 `effect()` 登记。** 一旦你破了这个例（某个插件直接往 `ctx.tools` 里塞了一个东西而没登记 disposer），插件卸载后就会留残渣。

我在复刻 DSH 的 repeat-tool-reminder 时特别体会到了这点——「计数在 `tools/post-execute` 上做，而不是在放行时做」这个设计决策，本质就是为了**避免跨事件的状态共享**。它让「一个 listener 覆盖所有尝试（包括被拒绝的）」成为可能，而不需要维护一个额外的状态机。

### 8.2 哪些组件是必须的，哪些可以先省

| 组件 | 必须？ | 能不能后补 | 理由 |
|------|-------|-----------|------|
| **事件派发（emit + waterfall）** | ✅ 必须 | ❌ | 所有扩展能力的地基 |
| **可逆注册（effect）** | ✅ 必须 | ❌ | 决定了插件能不能安全卸载 |
| **scope 隔离** | ⚠️ 看你是否多 Agent | ✅ | 单 Agent 场景可以先不做 |
| **Sub-Agent 后端抽象** | ⚠️ 看你是否要跨 harness | ✅ | 先做 in-process 一种就够 |
| **MCP 客户端** | ⚠️ 看你是否要接外部 | ✅ | 但生态里已有大量现成实现 |
| **Profile / Bundle / Patch 三层** | ❌ 可省 | ✅ | **这是 DSH 特有的复杂度，其它框架不需要** |
| **`!!js` 表达式配置** | ❌ 可省 | ✅ | 灵活但引入了一个小语言 |
| **PTC 根注册表（程序化调用）** | ❌ 可省 | ✅ | token 优化，等你真的需要再上 |
| **HMR / 插件市场 / 桌面端** | ❌ 可省 | ✅ | 生态层，不是内核 |

**我的判断：如果你是从零造，Profile/Bundle/Patch 三层可以完全不要。**

DSH 需要这三层，是因为它要同时满足「官方出 5 个 profile」「用户能改任何一行」「第三方能分发插件」三个诉求。你的项目如果只有 1 个启动方式、10 个内置插件、暂不支持第三方分发，一个 `plugins: [...]` 列表就够了。

**抄 DSH 的时候要区分「机制」和「策略」**——这是 Harness 6 件套里反复出现的主题：

- **机制（值得抄）**：5 种派发模式的精确语义、effect 的逆序展开、scope 的父链双向关系、能力位校验、注册冲突检测；
- **策略（不必抄）**：三层 profile 体系、`!!js` 配置表达式、具体的事件命名。

### 8.3 踩坑预警：8 条

1. **`next()` 重复调用必须抛错。** 不抛错的表现是「结果莫名重复」，排查成本极高。
2. **bail 判定不能用 truthiness。** `0` 和 `''` 是合法决策值，用 `if result:` 会把「允许 0 次重试」误判成「没说话」。
3. **Python 的 `asyncio.gather(return_exceptions=True)` 救不了同步抛出的异常。** 必须把每个 callback 包成协程。JS 里没这问题（`Promise.allSettled` 自动处理）。
4. **`parallel` 用 `allSettled` 而不是 `all`。** 一个埋点 listener 写错字段名不该让整条链失败。
5. **所有系统状态修改都要过 `effect()`。** 破一次例就会有插件卸载后的残渣，而这种 bug 极难定位。
6. **注册冲突要在注册时检测，而不是在调用时。** DSH 的做法是 `INVALID_TOOL_COMPOSITION` 在 `setRoot()` 就抛错；运行期才发现的话，模型会收到一个「工具配置错误」的结果，然后开始瞎猜。
7. **`once` 的实现要正确自注销。** 我的第一版实现是错的（用 lambda 名比较来判断替换目标）——正确做法是先 `on()` 拿到 disposer，再在 wrapper 内首调时调 disposer。
8. **插件的 `disabled` 表达式要在每次挂载决策时求值，不要缓存。** DSH 就是这么做的，因为插件可能动态启用。

### 8.4 一条具体的建议

**如果你要给团队做 Agent 基础设施，先做「可逆注册」，不要先做「插件市场」。**

理由：插件市场是可见的、容易汇报的、但**不解决真问题**。团队真正的痛点是「Agent 跑飞了，但我不知道是哪个环节出的问题，改完还得重启」。

而可逆注册 + `waterfall` 这两样东西，能让你做到：

- 热插拔一个「拦截所有 bash 调用」的策略插件，改完立刻生效，不用重启；
- 拔掉它，系统回到完全干净的状态，不留残渣；
- 多个策略插件用 `waterfall` 串联，谁否决、谁放行、谁只是审计，一目了然。

**这才是 Harness 工程真正的杠杆点。**

---

## 九、总结与行动建议

回到开头那个问题：28 万 star 买的是什么？

**我的答案：买的是「Harness 是一个运行时，不是一堆功能」的共识。**

把时间线摆在一起看：

- 2020 年前后，Agent 框架的核心资产是「工具集」；
- 2024 年，核心资产变成了「工作流引擎」；
- 2025 年，核心资产是「上下文管理」；
- 2026 年，核心资产是**「运行时本身的可替换性」**。

DSH 把这件事做到了极致——**连 Agent 主循环都是插件**。这意味着你可以把 DSH 的 Agent 循环整个换掉，换成你自己的 ReAct 变体，而不用 fork 整个仓库。`packages/subagent/` 里那 6 个后端（本地 / ACP / Codex / Claude Code / DSH-SDK）就是这种可替换性最好的证明。

### 给不同读者的具体建议

**如果你在选型：**

- 想要「万物皆插件 + 可热插拔 + 强隔离」→ DSH 是目前唯一开源的完整答案，但生态处于早期，破坏性变更频繁，**生产环境要锁版本**；
- 想要「稳定的、被广泛验证的 Agent 框架」→ DSH 还不是。289k star 是 3 个月的关注度，不是 3 年的稳定性。

**如果你要造自己的 Harness：**

- 直接抄 Cordis 的 `vendor/cordis/src/events.ts`（MIT 协议），它只有 16,292 字符，是我能想到的最精炼的事件引擎实现；
- 但**先想清楚你要不要 Profile/Bundle/Patch 三层**——那是 DSH 特有的复杂度，不是通用需求；
- 一定要在第一天就把「可逆注册」做对。这件事后补的代价是所有插件都得重写。

**如果你只是想用：**

```bash
npx @deepseek-ai/dsh web
```

Web UI 默认跑在 `http://127.0.0.1:3080`。就这一条命令。

**如果你想参与生态：**

- 插件仓库打上 `dsh-plugin` topic 就能被索引（官方 README 明写）；
- 参考 `liustack/modlens` 的最小结构：`package.json` 里的 `dsh.bundle.patch` + 一个两行的 `cordis.patch.yml`。

---

### 最后一句

**Harness 工程的下半场，不是比谁支持的功能多，而是比谁的核心更容易被拆掉。**

当模型换代时，功能会跟着换代；但一个「可逆、可组合、可替换」的运行时结构，会跟着你的需求活很多年。

DSH 押的是这个未来。我认同这个判断。

---

> **本篇是 Harness Engineering 系列的第 N 篇。** 前文覆盖了 [Paperclip](https://github.com/paperclipai/paperclip)（多 Harness 等价性证明）、[HarnessRouter](https://github.com/michael-denyer/pstack-claude)（带一致性测试的路由协议）、[Omnigent](https://github.com/omnigent-ai/omnigent)（策略引擎与元编排）、[OpenSquilla](https://github.com/TokenRhythm/opensquilla)（Harness 原生模型路由）、[sqz](https://github.com/ojuschugh1/sqz)（确定性上下文压缩）、[CAO](https://github.com/awslabs/cli-agent-orchestrator)（封闭决策契约）。本篇讲的是**运行时本身的可替换性**——和前文都不同维度。
>
> **数据核对说明**：本文所有 star / fork / 语言 / 许可证 / 文件数数据取自 GitHub REST API 于 2026-12-01 的快照；所有源码引用取自 `deepseek-ai/deepseek-harness` 的 `master` 分支实读；MVP 代码已实际运行（Python 3.11.15，exit code 0），文中粘贴的运行输出与真实 stdout 一致。DSH README 中引用的 arXiv 论文（2608.25512）我未能验证到可访问的版本，因此**本文未描述该论文内容**，只引用 README 原文对它的提及。
