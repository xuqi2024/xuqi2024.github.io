---
title: 【DeepSeek Harness】核心架构与 Harness 设计原理深度解析
date: 2026-12-30 08:00:00
categories:
- 技术分析
tags:
- Harness Engineering
- DeepSeek Harness
- Cordis
- 插件微内核
- 工具管线
series:
- harness-engineering
description: DeepSeek 开源的 dsh 把整个 Agent Harness 做成了一棵插件树：模型适配器、工具注册表、会话日志、Agent 循环本身都是插件。值得抄的不是代码量，而是它把「每个产品功能都必须落在一个扩展点上」写成了可验收的承诺。
---

> **一个 30 万 Star 的 Agent 项目，最反直觉的一句话写在它的 README 第一屏：Everything is a Plugin。**
>
> 不是「支持插件」，不是「有插件市场」，是**一切都是插件**。模型适配器是插件，工具注册表是插件，会话日志是插件，连驱动整个 Agent 循环的那个 loop 本身，也是插件。
>
> 我在这套博客里写过 600 多篇 Harness 深度解析，主流架构都有一个共同的心智模型：**核心是核心，扩展是扩展**，核心写死机制，扩展往上挂钩子。DeepSeek Harness 把这个模型翻了过来——它没有「核心」可挂钩子，因为它整个产品就是一个微内核（microkernel），内核之上只有插件。
>
> 这篇文章要拆的不是它的 27228 个文件，而是一个更值得抄的问题：**当一个 Harness 大到 56 个包组、8444 个 TypeScript 文件时，它怎么保证自己不被自己的复杂度压死？**
>
> 答案藏在一张表里、一组事件派发模式里、一个 `node:vm` 沙箱里，和一条贯穿全文的元规则里。

---

## 一、项目定位：一个把「扩展点」当成架构合同来验收的 Harness

`deepseek-ai/deepseek-harness`（内部代号 `dsh`）是 DeepSeek AI 官方开源的 Agent Harness，MIT 协议，TypeScript 编写，2026 年 8 月 13 日建仓，至今仍在每天提交。

| 维度 | 事实 |
|------|------|
| Star / Fork | 302354 ★ / 38117 fork，64 位贡献者 |
| 语言 / 协议 | TypeScript，MIT |
| 仓库规模 | 27228 个文件，其中 8444 个 `.ts`、1135 个 `.tsx` |
| 测试规模 | 6445 个测试 / spec 文件 |
| 包组数量 | 56 个一级 package group |
| 底座 | 内嵌（vendored）Cordis 插件框架 |
| 状态 | developer preview，官方明确声明会有破坏性变更，且**未经安全审计** |

### 它解决什么问题

绝大多数 Agent 框架的扩展方式是「往核心里开洞」：加一个 Hook 回调、加一个工具注册函数、在主循环里插一段 `if`。这些洞越开越多，最后核心代码变成一个谁都不敢动的意大利面。

`dsh` 的做法是把「洞」本身消掉：**没有任何特权核心可以打补丁**。文档原话是：

> There is no privileged core to patch: you extend dsh by mounting a plugin beside the others, and registrations are effects that unwind when their plugin unloads.

于是每个子系统都从「核心的一部分」降级成「一个可插拔的插件」：

- 模型适配器（`dsh-llm-deepseek`、`dsh-llm-pi-ai`）
- 工具注册表（`dsh-tools`）
- 会话日志（`dsh-session-store`）
- Agent 循环（`dsh-agent-loop`）
- 权限、审批、沙箱、压缩、子代理、技能、记忆、定时任务……

### 在 Harness 六件套矩阵里的位置

严格说它不属于任何单一组件——它是**六件套的地基**。因为六件套里的每一个（Rule / Skill / Sub-Agent / Workflow / Script / MCP）在 `dsh` 里都不是一个模块，而是「若干插件 + 若干扩展点」的组合：

- **Rule** = `system-prompt/assemble` 这个 waterfall 上的一个 section provider
- **Skill** = `ctx.skills` 注册表 + 一个 `skill` 工具
- **Sub-Agent** = `ctx.subagents` provider 注册表 + `dsh-tool-subagent`
- **Workflow** = `turn/end` 会话事件上挂一个 `followup()`
- **Script（硬关卡）** = `tools/pre-execute` 上一个返回 `deny` 的监听器
- **MCP** = 「一个 server 一个插件：发现工具 → `ctx.tools.register()`」

本文归类为**横向对比 / 其他（插件微内核地基）**。

---

## 二、架构分析：五个派发模式撑起整座产品

### 2.1 微内核 Cordis：一切的地基

`dsh` 内嵌了 Cordis（一个独立的 TypeScript 插件框架，配套论文《A Programming Paradigm for Spatiotemporal Composability》）。理解 Cordis 只要五个想法：

1. **插件是一个实现了 Service 的对象**——可以是一个带 `inject` / `apply(ctx)` 字段的函数，也可以是一个 `Service` 子类。
2. **Context 是服务的仓库**——服务通过 `ctx.<key>` 这个稳定名字被领取，其他插件按名字找服务，而不是 import 具体实现。
3. **依赖用 `inject` 声明**——插件声明所需服务，服务不存在就一直等。加载顺序由「服务需求」表达，而不是手写 boot 顺序。
4. **类型化事件**——服务通过 TS 声明合并声明事件名，然后按 `emit` / `waterfall` / `parallel` / `serial` / `bail` 之一派发。
5. **注册即可逆副作用**——所有注册（提示词段、工具 schema、适配器、监听器）都通过 `ctx.effect()` 或 `ctx.on()` 安装，reload 和 teardown 时自动按序回卷。

### 2.2 派发模式是契约的一部分

这是整个设计里最值钱的一条。事件不是「随便 emit 一下」，**派发模式写在事件的类型声明里**，代码生成器会拿声明去核对真实派发点，对不上就 CI 失败。

| 模式 | 是否等待 | 顺序 | 有返回值 | 典型用途 |
|------|---------|------|---------|---------|
| `emit` | 否 | 注册顺序 | 否 | 通知类：inbox 状态、生命周期、错误 |
| `waterfall` | 否 | 注册顺序（环绕） | 是 | 中间件：拦截、包裹、转换、短路 |
| `parallel` | 是 | 并发 | 否 | 每个监听器都要得到独立机会：`session/flush` |
| `serial` | 是 | 注册顺序 | 是 | 有序检查点：`agent/turn-stopping` |
| `bail` | 否 | 到第一个返回值为止 | 是 | 首个命中即终止 |

`waterfall` 是「around-middleware」：监听器拿到 `(...args, next)`，调 `next()` 就是委托，返回而不调 `next()` 就是否决。**短路的决定权天然落在策略插件手里，而不是被模型猜。**

### 2.3 插件树：装配本身也是数据

`dsh` 启动时把若干层 patch 叠成一个插件树，激活顺序由「服务是否可用」驱动，而不是配置行顺序：

```mermaid
graph TB
    subgraph L1["🧩 第 1 层：dsh-base（共享核心）"]
        A1["🧠 dsh-llm<br/>模型适配器"]
        A2["🔧 dsh-tools<br/>工具注册表"]
        A3["🗄️ dsh-session-store<br/>持久会话日志"]
        A4["🛡️ dsh-sandbox<br/>沙箱与审批策略"]
    end
    subgraph L2["🔌 第 2 层：模式 bundle（Web / Desktop / SDK / ACP）"]
        B1["🖥️ Web Client"]
        B2["🧰 dsh-plugin-manager"]
        B3["🔍 dsh-tool-cordis"]
    end
    subgraph L3["✍️ 第 3 层：用户自己的 patch"]
        C1["🧷 我的插件<br/>最后写入者胜"]
    end
    K["⚙️ Cordis 微内核<br/>ctx · effect · fiber · 5 种派发模式"]

    L1 --> K
    L2 --> K
    L3 --> K
    K --> S["🧬 活的 Agent 组合<br/>dsh --profile web --dump-config 可导出"]

    style A1 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style A2 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style A3 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style A4 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style B1 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style B2 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style B3 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style C1 fill:#FFDAB9,stroke:#FFB26B,stroke-width:2px,color:#333
    style K fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style S fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
```

**注意整棵树里没有一行写着「先加载模型、再加载工具」**。插件 A 声明 `inject: ['llm']`，服务 `llm` 什么时候可用，它就什么时候跑。加载顺序是依赖图算出来的，不是人排出来的。

### 2.4 事件的三分法：持久事实 / 在途观测 / 能力挂载

```mermaid
graph TB
    subgraph DURABLE["🗄️ 持久会话事件（写进 append-only 日志）"]
        A1["💬 turn/start<br/>turn/end"]
        A2["🧩 step/start<br/>step/end"]
        A3["🗨️ system/message<br/>user/message"]
        A4["🤖 assistant/message<br/>assistant/attempt"]
        A5["🔧 tool/call<br/>tool/result"]
    end
    subgraph LIVE["⚡ 在途扩展点（进程内，不落盘）"]
        B1["👁️ agent/pre-step"]
        B2["📡 agent/request"]
        B3["🛠️ tools/pre-execute"]
        B4["⏱️ tools/execute"]
        B5["📥 tools/post-execute"]
    end
    subgraph CAP["🔌 能力挂载点（策略与适配器）"]
        C1["📁 fs/*"]
        C2["📊 telemetry/*"]
        C3["🧩 工具注册表"]
    end

    B3 --> B4 --> B5
    B4 -.->|"结果落盘"| A5
    A1 -.->|"落盘后可回放"| DURABLE

    style A1 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style A2 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style A3 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style A4 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style A5 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style B1 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style B2 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style B3 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style B4 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style B5 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style C1 fill:#FFDAB9,stroke:#FFB26B,stroke-width:2px,color:#333
    style C2 fill:#FFDAB9,stroke:#FFB26B,stroke-width:2px,color:#333
    style C3 fill:#FFDAB9,stroke:#FFB26B,stroke-width:2px,color:#333
```

三条规则区分得很干净：

- **持久会话事件**是「必须活过 reload 的事实」，走 `session/event` 广播。
- **在途扩展点**是「观察或拦截正在飞的工作」，进程内，不落盘。
- **能力事件**是「往某个接缝上挂策略和适配器」，不需要 import 循环。

### 2.4 一个 turn 的完整链路

```mermaid
graph LR
    U["📥 用户输入"] --> T1["🔁 turn/start"]
    T1 --> T2["🧠 拼装提示词<br/>system-prompt/assemble"]
    T2 --> T3["📤 派发模型请求<br/>agent/request"]
    T3 --> T4["🌊 流式响应<br/>agent/assistant-stream"]
    T4 --> T5["🔧 工具调用<br/>tools/pre→execute→post"]
    T5 --> T6{"还要再请求吗？"}
    T6 -->|"是"| T3
    T6 -->|"否"| T7["🔁 turn/end"]

    style U fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style T1 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style T2 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style T3 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style T4 fill:#FFDAB9,stroke:#FFB26B,stroke-width:2px,color:#333
    style T5 fill:#FFDAB9,stroke:#FFB26B,stroke-width:2px,color:#333
    style T6 fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style T7 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
```

**step 是「一次模型请求 + 它调用的工具」；turn 是零个或多个 step。** turn 在第一个输入被认领前打开，在「没有欠款」时关闭。这个定义让重试、压缩、工具续跑都有了确定的落点。

---

## 三、核心机制深挖（含可运行代码）

下面三段代码**都是我在本机用真实 npm 包跑通过的**，不是伪代码。

### 3.1 机制一：插件 = 一个函数 + 一个 inject 列表

Cordis 插件的最小形态极其朴素：导出一个 `apply(ctx)` 函数，声明它需要哪些服务。

```typescript
// 一个策略插件：权限门。放进 tools/pre-execute 这个 waterfall。
import type { Context } from '@deepseek-ai/cordis'
import type { PreToolDecision, ToolExecution } from '@deepseek-ai/dsh-tools'

export const name = 'permission-gate'

export function apply(ctx: Context) {
  ctx.on('tools/pre-execute', async (exec, next): Promise<PreToolDecision> => {
    if (exec.name === 'rm -rf /') {
      return { kind: 'deny', reason: 'Denied by policy.' }
    }
    return next()   // 委托给下一个监听器；不调就是否决
  })
}
```

注意这段代码里**没有任何 `dsh` 的特权**。它拿到的是标准 Cordis Context，监听的是公开扩展点，卸载时 `ctx.on` 注册的监听器自动消失。官方 Cookbook 里管这叫「native hook」——不需要任何外部协议，Hook 就是普通插件。

**机制与策略的分离在这里体现得最干净**：水印机制是「四段 waterfall 管道」，权限策略是「往第一段挂一个监听器」。策略换了，机制一行不改。

### 3.2 机制二：工具管线——四段 waterfall，各自职责不重叠

`dsh-tools` 的执行管线不是一条钩子链，而是**四个语义不同的扩展点**，选错位置比写错逻辑更致命：

| 扩展点 | 模式 | 职责 | 典型插件 |
|--------|------|------|---------|
| `tools/pre-execute` | waterfall | 允许 / 拒绝 / 取消 / **询问**（ask） | 权限门、计划模式、沙箱拒绝 |
| `tools/execute` | waterfall | 环绕派发本体：超时、重试、指标 | `dsh-tool-call-timeout-policy` |
| `tools/post-execute` | waterfall | 接受 / 替换 / 富化 / 阻断结果 | 结果转换、附加上下文 |
| `tools/result` | emit | 观察**冻结的、lossless-JSON** 最终结果 | 审计、指标、捕获 |

真实代码（我实测通过，输出 `pre -> execute -> post -> result`）：

```javascript
import { Context } from '@deepseek-ai/cordis'

const ctx = new Context()
const trace = []

ctx.on('tools/pre-execute', async (exec, next) => { trace.push('pre');   return next() })
ctx.on('tools/execute',      async (exec, next) => { trace.push('execute'); return next() })
ctx.on('tools/post-execute', async (exec, result, next) => { trace.push('post'); return next() })
ctx.on('tools/result',      () => { trace.push('result') })

// 三段是三个独立 waterfall，各自套自己的 next
const allow = await ctx.waterfall('tools/pre-execute', { name: 'ls' }, async () => ({ kind: 'allow' }))
const out   = await ctx.waterfall('tools/execute', { name: 'ls' }, async () => ({ ok: true }))
const post  = await ctx.waterfall('tools/post-execute', { name: 'ls' }, out, async () => ({ kind: 'accept' }))
ctx.emit('tools/result', { name: 'ls' }, out)

console.log(trace.join(' -> '))   // pre -> execute -> post -> result
```

三个设计细节值得抄：

1. **`pre-execute` 的 ask 语义**：模型可以请求「需要人批准」，由 `ctx.approval` 落地；如果运行时不支持审批，`ask` 自动降级为拒绝。**「没人能批」等价于「不允许」**，而不是「默认放行」。
2. **`execute` 只能换 `exec.signal`**：超时/重试包装器可以替换取消信号，但不能改调用身份。注册表在派发前会**把调用方的信号重新融合**进来，所以包装器替换信号不能把调用方的取消能力摘掉。
3. **`result` 是 emit 且结果被深度冻结**：监听器失败被隔离在插件内部，不会污染调用；审计插件拿到的是不可篡改的最终事实。

### 3.3 机制三：作用域——一条关系，两个方向

`dsh-scope` 是我认为整个项目里最漂亮的一块。它只有一条关系（scope 的父子链），却同时支撑两种完全不同的语义：

- **注册视图向下继承**：子 scope 能看见祖先注册的贡献（最近定义优先）。
- **事件准入向上延伸**：祖先上挂的监听器，能收到派发到后代的事件。

我实测的代码（`@deepseek-ai/dsh-scope` 真实 npm 包，输出 `parent-listener -> child-listener`）：

```javascript
import { Context } from '@deepseek-ai/cordis'
import { createScope, scopeTarget, bindScopeParent } from '@deepseek-ai/dsh-scope'

const root = new Context()
const trace = []

const parent = { id: 'parent' }, child = { id: 'child' }
bindScopeParent(child, parent)              // 父子关系只能绑一次，且拒绝成环

const sParent = createScope(root, parent)
const sChild  = createScope(root, child)

sParent.ctx.on('tools/pre-execute', async (e, next) => { trace.push('parent-listener'); return next() })
sChild.ctx.on('tools/pre-execute',  async (e, next) => { trace.push('child-listener');  return next() })

// 派发到 child：祖先上的监听器也收到了（准入向上）
await root.emit(scopeTarget(root, child), 'tools/pre-execute', { name: 'ls' }, async () => ({ kind: 'allow' }))
console.log(trace.join(' -> '))   // parent-listener -> child-listener
```

三个关键约束：

- **绑定一次，环检测**：`bindScopeParent` 对已绑定的 key 直接抛错，只有原始绑定者拿到的 `ScopeParentBinding` 能重连；任何会成环的链接被拒绝。
- **载体不携带主题**：`scopeTarget` 造出来的是一个「只带路由信息」的不透明载体，真实主体在事件参数里。这避免了「从载体上偷看 subject」这种越权路径。
- **明确写了局限**：一个 context 只承载**最近**的一个 scope key，嵌套 scope context 仍然会遮蔽成单个标签，多重成员关系不支持。

文档里还留了一句非常克制的话：*「这个原语路由的是受信的同进程插件，它不是沙箱，也不是权限边界。」*

### 3.4 机制四：动态插件沙箱——把 API 陷阱写成教学材料

`dsh` 允许在运行期定义插件：宿主半边跑在 `node:vm` 里，浏览器半边跑在页面里。宿主半边拿到的沙箱，把 Node 的危险 API **全部换成一句带教学意味的报错**：

```typescript
// 摘自 packages/extensions/cordis-host-runner/src/sandbox.ts
const NODE_API_REDIRECTS: Record<string, string> = {
  require:
    'Node modules are unavailable. Use the cordis services on ctx instead — e.g. inject: [\'fs\'] for files, '
    + '[\'web\'] for HTTP, [\'bash\'] for processes; query Service.listService with cordis_inspect first.',
  setTimeout: TIMER_REDIRECT,   // 「Node timers are unavailable. Use the cordis timer service instead」
  setInterval: TIMER_REDIRECT,
  setImmediate: TIMER_REDIRECT,
  clearTimeout: TIMER_REDIRECT,
  clearInterval: TIMER_REDIRECT,
  fetch:
    'Network access goes through the cordis web service: declare inject: [\'web\'] and call ctx.web ...',
}
```

我把这套陷阱逻辑原样跑了一遍（真实 `node:vm`）：

```javascript
import { createContext, runInContext } from 'node:vm'

const TIMER_REDIRECT = 'Node timers are unavailable. Use the cordis timer service instead.'
const NODE_API_REDIRECTS = {
  require: 'Node modules are unavailable.',
  setTimeout: TIMER_REDIRECT,
  fetch: 'Network goes through ctx.web.',
}
const traps = {}
for (const [name, redirect] of Object.entries(NODE_API_REDIRECTS)) {
  traps[name] = () => { throw new Error(`${name} is not available in the dynamic package sandbox — ${redirect}`) }
}
const sandbox = { ...traps, console: { log: (...a) => console.log('[sandbox]', ...a) } }
createContext(sandbox)
runInContext(`
  try { require('fs') }        catch (e) { console.log('trapped:', e.message) }
  try { setTimeout(()=>{},1) } catch (e) { console.log('trapped:', e.message) }
  globalThis.__ok = 'sandbox code ran'
`, sandbox)
console.log(sandbox.__ok)
```

输出：

```
[sandbox] trapped: require is not available in the dynamic package sandbox — Node modules are unavailable.
[sandbox] trapped: setTimeout is not available in the dynamic package sandbox — Node timers are unavailable. ...
sandbox code ran
```

**这里的重点不是拦住了什么，而是拦住之后告诉对方「正确答案是什么」。** 报错信息直接给出替代方案的 `inject` 声明方式，还指引去查 `Service.listService`。这把「沙箱」从墙变成了路牌——插件作者第一次撞墙就知道该往哪走。

沙箱里还有两个细节值得留意：

- **双 realm 的 `instanceof` 补丁**：`node:vm` 里的对象和宿主对象 `instanceof` 互不认。`dsh` 只修补 VM 构造器的 `Symbol.hasInstance`，让两边互相承认，宿主内建对象本身不被篡改。
- **跨 realm 的 SyntaxError 识别**：编译失败发生在沙箱 realm，宿主侧 `instanceof SyntaxError` 恒为 false，所以只能读 `error.name` 这个 realm-safe 标签。

以及最诚实的一句：官方 README 明确写着「**沙箱隔离的是全局对象，不是安全边界**」，因为插件声明的 `ctx.fs` / `ctx.web` / `ctx.bash` 服务最终仍会触达真实运行时；`SAFETY.md` 里更是直说「未经安全审计，不要把它当作唯一安全控制」。

### 3.5 机制五：profile / bundle / patch 三层与「构建脚本审批」

`dsh` 的插件装配是三层叠加：

- **profile**：命名的一组组合，存放在 Harness home 里，列出它叠哪些 bundle。
- **bundle**：一份 Cordis 配置行 + 它们挂载的代码的发行格式，所以 bundle 插入的东西**仍然可以被上层 patch**。
- **patch**：按行 id 寻址的配置改写，**最后写入者胜**。

启动时 `dsh --profile web --dump-config` 能把当前机器实际启动的插件树打印出来，**任何一行你都可以用自己的 patch 替换掉**。

有意思的是插件安装这一环。pnpm 会拒绝执行依赖里的构建脚本，`dsh` 把它变成一个**待决清单**而不是静默放行：

```typescript
// 摘自 packages/boot/plugin-manager/src/build-approval.ts
const UNDECIDED_BUILD = 'set this to true or false'

export async function recordPendingBuilds(dir: string, output: string): Promise<string[]> {
  const { document, pending, keys } = await readPolicy(dir)
  const known = new Set(keys)
  const added = blockedBuildNames(output).filter(name => !known.has(name))
  if (added.length === 0) return pending
  for (const name of added) document.setIn(['allowBuilds', name], UNDECIDED_BUILD)
  await writeFileAtomic(join(dir, 'pnpm-workspace.yaml'), String(document), { mode: 0o600 })
  return [...pending, ...added]
}
```

注意三个细节：**只有精确键进待决清单，通配规则被排除**；带凭据的 git URL 键**不记录**（避免把凭据写进 profile 配置）；写入是原子的、权限 0600。

同样地，配置热重载也不是无脑生效。`Hmr.reconcileProfile` 会返回明确的 `restartReason`：

| restartReason | 含义 |
|---|---|
| `no-hmr` | 该 profile 不开热重载，改动等下次启动 |
| `package-moved` | 把已安装包映射到新目录，得先移除 |
| `host-module` | 改动落在进程入口的静态 import 图里 |
| `unmanaged-plugin` | 改动落在 Loader 条目之外运行的插件 |
| `module-comparison` | 模块缓存无法与磁盘比对 |

**「这次改动要重启」是一个明确答案，不是沉默。**

### 3.6 机制六：让 Agent 自查 API——`cordis_inspect`

插件作者（尤其是模型生成的插件）最缺的信息是「现在这台运行时上到底有哪些服务和事件」。`dsh` 把它做成了一个**只读工具**，五个 Host provider：

| Provider | Method | 回答 |
|---|---|---|
| `Service` | `listService` | 宿主服务目录，或某个服务的方法与类型声明 |
| `Event` | `listEvents` | 事件目录，或某个事件的模式、签名、参数 |
| `Config` | `listConfigs` | 活的 Loader 条目目录，或某条目的配置 JSON Schema |
| `Runtime` | `getVersion` | 当前运行的 DSH 版本 |
| `Tool` | `listTools` | 这个 Agent 能调用的全部工具 schema |

而插件引用语法本身也被规范化成了一个保留 URI scheme 的 mention 语法，保证浏览器端和宿主端解析一致：

```typescript
// 摘自 packages/boot/plugin-manager/src/grammar.ts
const PLUGIN_REFERENCE_SCHEME = 'dsh-plugin:'
const PACKAGE_NAME = /^(?:@[a-z0-9][a-z0-9._~-]*\/)?[a-z0-9][a-z0-9._~-]*$/u
const MENTION_SOURCE = String.raw`@\[((?:\\.|[^\\\]])*)\]\((dsh-plugin:[^\s)]+)\)`
```

**一条重要的边界**：官方文档反复强调「没有任何模型工具可以创建动态定义」。模型能查 API、能通过 `Plugin Manager` 安装持久 bundle，但**运行时定义插件是程序化调用和浏览器面板的事**。模型能看见能力，不能凭空造能力。

---

## 四、设计哲学：把「微内核」这句话变成可验收的承诺

### 4.1 硬承诺：每个产品功能都必须落在一个扩展点上

官方 Cookbook 里有一张 **feature → mechanism map** 表，开头一句话就是：

> Every product feature maps to a listener on a documented extension point — the microkernel claim made checkable. **No row modifies the loop.**

表里逐条列出 Hook 系统、`/goal`、`/loop`、排队与转向消息、上下文压缩、AGENTS.md、内置工具、ToolSearch 渐进披露、工具超时/重试/指标、终局策略、子进程沙箱、权限系统、计划模式、子代理委派、MCP、技能、记忆、定时任务、UI、模型适配器、插件热重载……

**每一行的实现都是一个监听器，没有一行改主循环。**

这就是我认为这个项目最值得抄的东西：**把架构口号变成一张需要维护的表**。口号谁都会喊（「我们是无侵入的」「我们是事件驱动的」），但当你的表列了 25 个产品功能、每个都必须对应一个已文档化的扩展点时，架构口号就变成了 CI 可检查的事实。

对比一下：很多框架说自己是插件式，判据是「有 plugin 目录和 register 函数」；`dsh` 的判据是「我的主循环 diff 里有没有非空实现」。

### 4.2 Bitter Lesson 视角：多少代码注定会被淘汰

用「聪明但终将被淘汰的代码」来量：

- **会贬值的**：五套事件派发模式的具体实现、bundle/patch 的 YAML 装配语法、pnpm 构建脚本审批的具体解析、mention 正则的细节。这些都绑定了当前生态，会随工具链变化。
- **不会贬值的**：「效果必须可逆」「派发模式是契约的一部分」「每个产品功能必须对应一个扩展点」「沙箱拦截要给出路牌」这四条。

有意思的是，`dsh` 把大量「聪明代码」用在了**确定性的机械位置**上——比如 `projectToolSchema()` 用一份显式白名单保证 `output` / `execute` / `timeoutMs` 永远不会泄漏进模型请求。这类代码既不聪明也不贬值，但它守住了边界。

而**最聪明的那部分，恰恰是最可能贬值的**：整个 `cordis` 微内核 + 五模式 + fiber 生命周期这一套，如果明天出现一个更好的插件组合原语，这 8444 个 TS 文件要重写。这既是它的价值，也是它的风险。

### 4.3 机制与策略分离的完成度

| 层次 | `dsh` 里的对应物 | 换掉它要改多少 |
|------|-----------------|---------------|
| 机制（管道、生命周期、作用域、沙箱） | `dsh-tools` / `dsh-scope` / `cordis` fiber | 几乎不改任何策略 |
| 策略（权限、计划模式、超时、审计） | 一个个插件 | 卸载即可 |
| 产品装配（哪些插件开、什么顺序） | profile / bundle / patch | 改 YAML，不改代码 |

这是 Harness 设计里少见的**三层全分离**：连「装哪些插件」都不在代码里。

---

## 五、横向对比：为什么它们这样做不一样

### 5.1 vs Claude Code（hooks + skills 文件约定）

| 维度 | Claude Code | DeepSeek Harness |
|------|-------------|------------------|
| 扩展形式 | 配置文件声明的 hook 脚本 + SKILL.md | TypeScript 插件对象 |
| 扩展点 | 若干固定 hook（PreToolUse / PostToolUse 等） | 类型化事件，模式写在声明里 |
| 装载 | 子进程执行脚本 | 同进程 Cordis Context |
| 卸载 | 删配置文件 | effect 自动回卷，热重载生效 |
| 边界 | 脚本沙箱粗糙，但进程隔离干净 | 同进程，隔离靠信任与 scope |

**为什么不一样**：Claude Code 走「跨进程 + 文件协议」，牺牲性能换取隔离和跨语言可写性；`dsh` 走「同进程 + 类型化 API」，换取热重载、类型安全和直接访问服务能力。Claude Code 的 hook 脚本拿不到 Agent 句柄，`dsh` 的插件可以直接 `ctx.agents.get(id).steer()`。

### 5.2 vs LangGraph / LlamaIndex（显式图编排）

| 维度 | LangGraph 式 | DeepSeek Harness |
|------|-------------|------------------|
| 核心抽象 | 状态图：节点 + 边 | 事件 + 插件树 |
| 控制流 | 图结构显式可画 | 由插件注册顺序 + 派发模式隐式决定 |
| 可视化 | 图本身就是文档 | 靠 `--dump-config` 打出的插件树 |
| 扩展 | 加节点类型 | 加监听器 |

**为什么不一样**：图编排擅长「把多步流程讲清楚」，但一旦流程要按用户输入动态分叉，图会变成一团乱麻；事件式擅长「把策略横切进去」，但流程本身不可见。`dsh` 选了后者，并且在**会话日志是 append-only 事件流**这一点上，把「可回放」又拿了回来——流程不可见，但历史完整。

### 5.3 vs dsh-superagent（同厂不同仓库）

我在 2026-12-23 写过 DeepSeek 的 `dsh-superagent`（研究原型），它解决的是「主动型 Agent 能不能自己接活」，答案是把授权拆成 Policy / Mandate / Eval / Ticket。

`dsh` 是产品化的 Harness 本体，解决的是「这么大的功能集怎么不腐化」。**两个仓库解决的是完全不同的两个问题**：一个设计授权协议，一个设计装配与扩展的地基。但它们共享同一种口味——**把「谁有权做什么」从提示词挪到代码与协议里**。

---

## 六、优缺点：架构简洁性 / 扩展性 / 易用性 ↔ 性能 / 复杂度 / 维护性

### 左侧：架构简洁性、扩展性、易用性

| 维度 | 评价 | 理由 |
|------|------|------|
| 架构简洁性 | ✅✅✅ | 没有特权核心；扩展点数量有限且每个语义清晰；scope 只有一个关系 |
| 扩展性 | ✅✅✅ | 25+ 产品功能全部是监听器；插件可热重载；profile/bundle/patch 三层装配不写代码 |
| 易用性 | ⚠️ | 插件作者要学 Cordis 五模式 + service 注入 + scope 语义；`dsh` 文档密度极高 |
| 机制策略分离 | ✅✅✅ | 策略全是插件，机制在 `dsh-tools` / `dsh-scope` / fiber 里，互不污染 |
| 可验证性 | ✅✅ | feature → mechanism map 让微内核承诺可检查；派发模式有生成目录核对 |

### 右侧：性能、复杂度、维护性

| 维度 | 评价 | 理由 |
|------|------|------|
| 性能 | ⚠️ | 同进程插件 + 类型化事件有开销；`waterfall` 每层都有 next 闭包；沙箱 `node:vm` 比子进程慢但比 fork 快 |
| 复杂度 | ⚠️⚠️ | 56 个包组、27228 文件；Cordis 概念（fiber / effect / service / inject / scope）学习曲线陡 |
| 维护性 | ✅✅ | 每个包有 README、Dev Note、Known Limitations；文档由生成器同步并有 freshness 校验 |
| 稳定性 | ⚠️ | developer preview，官方明示会有破坏性变更；schema 声明与派发点对不上就 CI 挂 |
| 安全性 | ⚠️ | 沙箱不是安全边界（官方自述）；插件代码同进程执行；SAFETY.md 明确未审计 |
| 调试 | ⚠️ | 「一切都是插件」的代价是调用栈被插件织密；`cordis_inspect` 是官方给的自查工具 |

一句话总结左右两侧：**`dsh` 用「学习曲线陡峭 + 运行时脆弱」换来了「架构永不变形 + 功能永不写死」。** 对要造产品的人，这笔交易通常划算；对只想跑个 Agent 的人，它过重。

---

## 七、从零搭建启示：最小可行实现是什么

### 7.1 MVP（一个周末能跑起来的版本）

如果我今天要复刻这套思想，**最小实现只需要四件事**：

```javascript
// MVP：微内核 + 三个派发模式 + 可逆 effect + 一个作用域原语
class Context {
  #services = new Map()
  #hooks = new Map()
  #effects = []

  provide(name, value) { this.#services.set(name, value); return () => this.#services.delete(name) }
  inject(names) { return names }          // 声明依赖：真做要等服务就绪

  // 环绕中间件：短路的决定权在策略手里
  async waterfall(name, ...args) {
    const hooks = this.#hooks.get(name) ?? []
    const inner = args.pop()
    let i = 0
    const dispatch = () => {
      const hook = hooks[i++]
      if (!hook) return inner()
      let called = false
      const next = () => { if (called) throw new Error('next() called multiple times'); called = true; return dispatch() }
      return hook(...args, next)
    }
    return dispatch()
  }

  on(name, fn) {
    const hooks = this.#hooks.get(name) ?? []
    hooks.push(fn); this.#hooks.set(name, hooks)
    return this.effect(() => { const i = hooks.indexOf(fn); if (i >= 0) hooks.splice(i, 1) })
  }

  // 每个注册都是可逆副作用：卸载即回卷
  effect(disposer) { this.#effects.push(disposer); return disposer }
  async dispose() { for (const d of this.#effects.reverse()) await d() }
}
```

配上两个扩展点，就能覆盖「权限门 + 超时包装 + 审计观察」这三个最常见的需求：

```javascript
ctx.on('tools/pre-execute', async (exec, next) =>
  exec.name === 'rm -rf /' ? { kind: 'deny', reason: 'Denied by policy.' } : next())
ctx.on('tools/execute', async (exec, next) => withTimeout(exec.signal, 5000, next))
ctx.on('tools/result', (exec, result) => audit.append(exec.name, result))
```

### 7.2 必须有的 vs 可以先省略的

| 必须有（第一天就要） | 可以先省略（等你真的疼了再加） |
|---|---|
| 事件派发模式写进类型声明 | 五种模式（先 `waterfall` + `emit` 两种） |
| 注册可逆（effect/disposer） | fiber 树与嵌套生命周期 |
| 工具管线的 `pre` / `execute` / `post` 三段 | `post-execute` 的结果富化 |
| 权限门的短路权在代码里 | scope 作用域原语 |
| 「每次改动是否需要重启」有明确答案 | 插件热重载（HMR） |
| 装配清单可导出（`--dump-config`） | bundle / patch 三层叠加 |
| feature → mechanism map 那张表 | 表格自动生成 |

### 7.3 踩坑预警

1. **短路权必须显式定义。** 如果你的中间件约定是「返回 false 表示拒绝」，但没人规定「不返回就代表委托」，那每个插件作者都要猜。`dsh` 的答案是：**必须调 `next()` 就是委托，不调就是否决**，并且 `next()` 被调用两次直接抛错。
2. **同进程插件的信任边界要写清楚。** `dsh` 那句「沙箱不是安全边界」是血泪换来的。如果你复刻时想做真隔离，就别走同进程路线——上子进程或独立运行时。
3. **`instanceof` 跨 realm 会静默失效。** 用 `node:vm` 跑插件时，宿主侧的 `instanceof Error` 对沙箱抛出的错误恒为 false。检查 `error.name`，或者给 VM 构造器打 `Symbol.hasInstance` 补丁。
4. **拦截报错要给出路牌。** 只说「不可用」会让插件作者反复撞墙；`dsh` 把替代方案的 `inject` 声明直接写进错误消息。
5. **别把装配顺序藏在代码里。** 一旦插件数量过 30，隐式的加载顺序就会变成你必须记住的隐知识。`dsh` 的答案是把顺序交给「服务可用性驱动」，把选择权交给 YAML。
6. **「需要重启」必须是一等答案。** 热重载在遇到静态 import 图时会失败。没有明确的 `restartReason`，用户只会看到「改了没生效」。
7. **审批不可用时必须降级为拒绝。** `dsh` 把 `ask` 在没有审批通道时直接变成 `deny`。反过来做（默认放行）等于把权限系统做成了一个装饰。

---

## 八、总结：这个项目真正稀缺的东西

写完 600 多篇 Harness 解析，我越来越确信一件事：**决定一个 Harness 能活多久的，不是它今天支持多少功能，而是它能不能让自己的功能「可拆卸」。**

`dsh` 的三个决定值得记住：

1. **没有特权核心。** 模型适配器、工具注册表、会话日志、Agent 循环都是插件。你不再需要「改核心」这种动作，所有修改都退化成「挂一个插件」。
2. **派发模式是契约，不是实现细节。** 五种模式写在事件声明里，生成器核对声明与派发点，对不上就 CI 失败。**把架构约定写进类型系统，而不是写进 wiki。**
3. **微内核承诺要有一张表来背书。** 25 个产品功能，每一个都必须落在一个已文档化的扩展点上，没有一行改主循环。这张表就是「一切都是插件」这句话的可执行版本。

至于代价——学习曲线陡、运行时脆弱、文档密度压人——它自己也很坦诚：`SAFETY.md` 第一段就告诉你这玩意儿没做过安全审计，别把它当唯一的安全控制。

**行动建议**：如果你正在造自己的 Harness，这周就做一件事——**把你现有系统里所有「改核心」才能加的功能列一张表，然后逐条问：这条逻辑能不能写成一个监听器？** 如果答案是不能，那不是你的插件系统不够用，是你的扩展点设计少了一个语义。

---

> **架构不是你能加进去的东西，是你敢不敢什么都不加进去的东西。**
>
> `dsh` 的价值不在 8444 行 TypeScript，而在于它敢把「核心」这个概念整个删掉，换成一张必须逐条维护的承诺表。
>
> 你不需要 30 万星。你需要的是：下一次加功能时，**默认答案从「改哪」变成「挂哪」**。
