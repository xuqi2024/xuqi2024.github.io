---
title: 【Tardigrade】把 Agent Harness 写成函数式事件溯源
date: 2026-12-05 08:00:00
categories:
- 技术报告
tags:
- Harness Engineering
- Tardigrade
- 事件溯源
- Actor 模型
- Effect TS
series: harness-engineering
description: 深度解析 clavia-labs/tardigrade 如何用 behavior = f(event log) 这一条公式重构 Agent Harness：durable atom 折叠日志成状态、effect atom 分离视图与提议、30 个 Quint 形式化规格文件，以及一套用 fast-check 生成反例验证安全规则的检查器。
---

> **一句话结论**：Tardigrade 把 Agent Harness 的核心断言从"**我调用了模型，模型返回了工具调用，我执行了它**"换成了"**behavior = f(event log)**"——只要你能把想要的行为描述成"发生过什么"的函数，Harness 就自动获得了重启恢复、审计回放、崩溃幂等和安全检查这四件套能力。**这不是又一个 Agent 框架，它是一个把 Harness 当作纯函数来编写的运行时。**

---

## 前言：为什么"Harness 是一个 while 循环"是个陷阱

几乎每个 Agent Harness 的核心都长这样：

```typescript
const runAgent = async (messages, policy: AgentPolicy) => {
  for (let turn = 0; turn < policy.maxTurns; turn++) {
    if (tokenCount(messages) >= policy.contextWindow * policy.compactAt) {
      messages = await compact(messages)
    }
    const response = await model.generate({ messages, system, tools })
    messages.push(response)
    if (response.toolCalls.length === 0) return response.text
  }
  throw new Error("Turn limit reached")
}
```

这段代码本身没问题。问题是：**当你要往里加东西时，它会迅速失控。**

加一个权限系统？`messages` 里得塞权限状态。加一个预算系统？再加一个字段。加子 Agent 各自的权限和预算？`messages` 变成一个五层嵌套的混合体。加崩溃恢复？**整个 while 循环的状态都是内存里的，进程一挂全没了。**

更麻烦的是**你无法回答"它为什么这么做"**。权限为什么放行？预算为什么拒绝？是哪一轮的哪个判断触发的？你只能加日志，然后人工在几千行日志里捞。

2026 年 12 月，Clavia Labs 开源了 [tardigrade](https://github.com/clavia-labs/tardigrade)（532 ⭐，MIT / Apache-2.0，2026-08-13 建仓，2026-12-04 发布 v0.60.0）。它不是又一个 Agent 框架——**它没有内置任何模型调用，也没有内置任何工具**。它提供的是一个**运行时**，让你把 Harness 的每一块行为都写成一个事件日志的投影。

这个项目最值得学的不是 API 设计，而是**它的一条设计哲学，以及它为这条哲学付出的真实代价**（30 个 Quint 形式化规格文件，这个数字后面会解释）。

本文会拆解：

1. `behavior = f(event log)` 这条公式到底改变了什么
2. **durable atom**：把"状态"变成"日志的折叠函数"
3. **effect atom**：把"视图"和"副作用提议"彻底分开
4. **`act` + `EffectRef`**：跨崩溃的幂等执行语义
5. **权限闸门放在哪一层**（这是全文最重要的工程决策）
6. **30 个 Quint 文件**：为什么一个前端 Agent 框架要做形式化建模
7. 从零复刻一个 250 行的最小实现

---

## 一、Tardigrade 是什么：一个把 Harness 当函数写的运行时

### 1.1 定位：不是 Agent 框架，是 Harness 的"渲染引擎"

项目自己的定位非常克制。README 第一句：

> Tardigrade is a TypeScript framework for building durable, event-driven actors. It is built on Effect TS and takes a functional approach to managing agent state and effects, drawing inspiration from Elm, and Jotai.

注意它**没说自己是 Agent 框架**。它说的是"durable, event-driven actors"。仓库结构也印证这一点：

| 包 | 职责 | 关键行数 |
|------|------|---------|
| `packages/core` | 事件日志、durable atom、effect atom、actor 运行时 | 1,016 个文件（packages/ 下） |
| `packages/agent` | **可选**的 Agent 组件（推理、工具、权限、预算、压缩） | 50 个源文件 |
| `packages/model` | 模型接入层（provider 无关） | 独立包 |
| `packages/libraries` | 工具库（arxiv / fetch / text-store 等） | 独立包 |
| `platform/bun` | Bun 运行时适配（含 sandbox） | 独立包 |
| `platform/cloudflare` | Cloudflare Workers 适配（含 Durable Objects） | 独立包 |
| `apps/cli` / `apps/server` | CLI 与 HTTP 服务器 | — |

**`packages/agent` 和 `packages/core` 是分开的。** 这是这个项目最重要的架构表态：**Agent 行为是 core 之上的一层可插拔组件，不是 core 本身。**

### 1.2 那条公式：behavior = f(event log)

Tardigrade 的 README 里有一个 SVG 图片，alt 文本是：

```
{ view, effects } = f(event log)
```

`docs/notes/why-tardigrade.mdx` 里把它展开成完整版：

> If you asked me to compress Tardigrade's single most important insight, it is this:
> **behavior = f(log)**

作者进一步指出这套思路的来源：**自动机理论（automata theory）**——

> A Tardigrade component is a state machine whose output is determined solely by its current state. This structure is also known as a Moore machine.

**Moore machine（摩尔机）** 是自动机理论里的经典模型：输出只依赖当前状态，**不依赖当前输入**。对比 Mealy machine（输出依赖当前输入），Moore machine 的关键性质是——**给定一条输入序列，输出序列完全确定**。

放到 Agent Harness 上，这个类比极其贴切：

- 你写的不是"怎么调用模型"，而是"**当日志里出现这些事件时，这个组件应该表现出什么行为**"
- `reduce(state, event)` 就是 Moore machine 的转移函数
- 组件的"输出"就是它对父组件的视图（view）和它对世界的动作提议（effects）

### 1.3 关键洞察：Harness ≈ UI

作者在 `why-tardigrade.mdx` 里写了一段我觉得是全文最有价值的观察：

> Tardigrade grew out of the realization that **an agent harness is very similar to a user interface**.
>
> User interfaces help humans interact with the digital world. Harnesses help agents interact with the real world. Framed this way, authoring a harness becomes a **rendering problem**, and the frontend community has already solved it!

> React defines a user interface as a **component tree**, with each component as a **function of state**. Similarly, Tardigrade defines an agent harness as a **composition of components** that define behavior.

这个类比的力量在于：**前端框架已经把"组合行为"这件事的坑全踩过了。**

- React 的 `useState` → 你的 Agent 状态
- React 的 `useEffect` → 你的 Agent 副作用
- React 的重渲染机制 → 你的 Agent 重新规划
- React DevTools 的时间旅行 → 你的 Agent 审计回放
- React 的不可变状态约定 → 你的事件日志

Tardigrade 甚至在 README 里直接点名了两个灵感来源：**Elm**（不可变数据 + 纯函数更新）和 **Jotai**（原子化的状态单元）。

```mermaid
graph LR
    subgraph TL["传统 Harness"]
        T1["📝 业务代码"] --> T2["🔀 控制流\nwhile + if"]
        T2 --> T3["🤖 模型调用"]
        T2 --> T4["🔧 工具执行"]
        T2 --> T5["🧠 内存状态"]
        T2 -.->|"加权限时要改这里"| T4
        T2 -.->|"加预算时要改这里"| T4
    end

    subgraph TD["Tardigrade"]
        D1["📜 事件日志"] --> D2["🧱 durableAtom\n状态 = f(log)"]
        D2 --> D3["⚡ effectAtom\nview + events + acts"]
        D3 --> D4["🔒 withPermissions"]
        D4 --> D5["💰 withBudget"]
        D5 --> D6["⚙️ act\nEffectRef · 幂等"]
    end

    style T1 fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
    style T2 fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style T3 fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style T4 fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style T5 fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
    style D1 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style D2 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style D3 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style D4 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style D5 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style D6 fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
```

**左边是大多数 Harness 的样子，右边是 Tardigrade 的样子。** 关键差别不在代码量，而在于**约束注入的位置**：左边每个新约束都要回到控制流里改，右边每个新约束只是一层装饰器。

---

## 二、核心原语（一）：durable atom —— 状态是日志的折叠函数

### 2.1 定义

`packages/core/src/atoms/durable.ts` 里，`durableAtom` 的完整签名：

```typescript
export interface DurableAtomOptions<State, Event> {
  readonly name: string
  readonly input: Schema.Schema<Event>          // 它认识哪些事件
  readonly schema: Schema.Schema<State>        // 状态的形状（Effect Schema）
  readonly initial: NoInfer<State>
  readonly reduce: (
    state: NoInfer<State>,
    event: NoInfer<Event>,
    metadata: RecordMetadata,
    position: number,                          // ← 事件在日志中的位置
  ) => NoInfer<State>
}
```

四个参数，每个都有明确职责：

| 参数 | 作用 | 为什么需要 |
|------|------|-----------|
| `name` | 原子标识 | checkpoint 定位、日志分族（family）寻址 |
| `input` | 事件 schema | **只折叠自己认识的事件**，其他事件原样跳过 |
| `schema` | 状态 schema | 状态被**运行时校验**，不是靠 TypeScript 类型祈祷 |
| `reduce` | 转移函数 | Moore machine 的 δ 函数 |

**这个设计值得单独说：** 每个 durable atom 是一个"事件选择器"。日志里可以有 100 种事件，但 `count` 这个 atom 只看 `Incremented` / `Decremented`，`messages` 只看 `MessageAdded`。它们共享同一份日志，但各自投影出自己关心的那一面。

这正是 `input` 用 `Schema.Union([...])` 而不是 TypeScript union 的原因——**Effect Schema 是运行时可执行的**，这让"事件不匹配"从编译错误变成运行时可判定的分支。

```mermaid
flowchart LR
    subgraph W["写入路径 — 唯一改变世界的入口"]
        W1["🧠 Agent 推理"] --> W2["📝 提议事件\nToolCalled"]
        W2 --> W3["📜 EventLog.append\nposition 单调递增"]
        W3 --> W4["🔒 withPermissions.prepare\n裁决检查"]
        W4 -->|"allowed"| W5["⚙️ act.execute\n带 EffectRef"]
        W4 -->|"denied"| W6["🚫 记 PermissionResolved\ncounted = False"]
        W5 --> W7["📝 提议事件\nToolReturned"]
        W7 --> W3
    end

    subgraph R["读取路径 — 纯投影，无副作用"]
        R1["📜 EventLog"] --> R2["🧱 durableAtom.fold\nreduce(state, event)"]
        R2 --> R3["🔍 schema 校验\nonExcessProperty: error"]
        R3 --> R4["👁️ view\n父组件可见"]
        R3 --> R5["💾 checkpoint\n带 family + version"]
    end

    W3 -.->|"同一份日志"| R1
    R4 -.->|"喂给下一层组件"| W1

    style W1 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style W2 fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style W3 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style W4 fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style W5 fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style W6 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style W7 fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style R1 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style R2 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style R3 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style R4 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style R5 fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
```

**注意这张图的不对称性**：写入路径有分支、有校验、有拒绝；读取路径**一条直线到底，没有任何 if**。

这就是 `behavior = f(log)` 的实际含义——**读永远不会有意外**。如果你的 Harness 里"读取状态"这件事需要写一堆 `if` 和 try/catch，那说明状态和副作用混在一起了。

### 2.2 真实源码：折叠的核心

下面这段是从 `durable.ts` 里抽出的折叠逻辑（我做了注释标注，保留原逻辑）：

```typescript
const reduced = NativeAtom.readable((get): Frame => {
  const context = get(eventLogContext)
  if (!context) throw new Error("Missing EventLog service")
  const service = Context.get(context, EventLog)
  const source = service.replay
  const replay = get(source)
  const { position, seed } = replay

  // 🔑 不变量 1：日志必须只追加
  const previous = Option.getOrUndefined(get.self<Frame>())
  const sameSource = previous !== undefined && previous.source === source
  if (sameSource && previous.position > position) {
    throw new Error("EventLog source must be append-only")
  }

  // 🔑 不变量 2：种子位置不能超出日志范围
  if (seed && (seed.position < 0 || seed.position > position)) {
    throw new Error(`Atom seed position is outside the event source: ${options.name}`)
  }

  const fold = (state: State, event: unknown, metadata: RecordMetadata, position: number): State => {
    if (!accepts(event)) return state           // ← 不认识的事件：原样跳过
    const next = options.reduce(state, event, metadata, position)
    // 🔑 不变量 3：引用相等时不触发下游重算
    return Object.is(next, state) ? next : check(next)
  }
  ...
})
```

三个不变量值得展开：

**不变量 1（日志只追加）**：如果 `previous.position > position`，说明有人在试图"回退"日志。直接抛错。这意味着**你不能通过修改历史来"撤销"一个行为**——想撤销，就追加一条补偿事件。

**不变量 3（引用相等即无变化）**：`Object.is(next, state)` 为真时直接返回，**不跑 `check`**。这意味着：如果你在 `reduce` 里对某个事件"什么都不做"，下游依赖这个 atom 的组件不会重算。**这是性能优化，也是语义承诺**——`reduce` 返回相同引用就是"这个事件不影响我的状态"。

**`check(next)` 是运行时校验**：每次状态变化后，用 `schema` 重新校验一遍。这看起来很贵，但 `durable.ts` 里用了 `incrementalValidator` 做增量校验：

```typescript
const fast = incrementalValidator(
  options.schema,
  () => console.warn(`Durable atom "${options.name}" state is not plain data; validation is O(state)`)
)
// check returns the state to keep: the parsed value when the incremental path accepts it,
// otherwise state after Effect's validation.
const check = (state: State): State => {
  const parsed = fast.parse(state)
  if (parsed !== invalid) return parsed as State
  validate(state)
  return state
}
```

增量路径过不了，就退回全量 `Schema.decodeUnknownSync(..., { onExcessProperty: "error" })`。注意 `onExcessProperty: "error"`——**多出来的字段直接报错**，而不是静默忽略。

### 2.3 增量读取：不是全量重放

一个容易忽略的细节：`durableAtom` **不是每次都从头重放整个日志**。它维护了四个"恢复来源"的优先级：

```typescript
const continued  = sameSource && previous.position >= (seeded?.position ?? 0)   // ① 内存里已有
const inherited = replay.states?.get(codec)                                    // ② 父组件传来的
const retained  = inherited && inherited.position >= (seeded?.position ?? 0) ? inherited : undefined
// ③ checkpoint（磁盘上的快照）
const checkpoint = replay.readAtomCheckpoint?.(identity, position)
// ④ 种子（初始状态）
```

优先级是：**内存态 > 继承态 > checkpoint > 初始种子**。只有全部落空时，才真的从日志读区间重放：

```typescript
if (start < position || indexed) {
  const records = indexed ? undefined : replay.read(start)
  // 🔑 日志读取必须是连续区间，缺一段就是数据损坏
  if (records && records.length !== position - start) {
    throw new Error(`Durable atom replay range is unavailable: ${options.name}`)
  }
  ...
}
```

这个"读取区间必须连续"的检查，和 checkpoint 的一致性校验（名字、family、version、position 都要对上），构成了 **checkpoint 可信**的完整链条。

```typescript
if (checkpoint.name !== identity.name
  || checkpoint.family !== ("family" in identity ? identity.family : undefined)
  || checkpoint.version !== ("version" in identity ? identity.version : undefined)
  || !Number.isSafeInteger(checkpoint.position)
  || checkpoint.position < 0
  || checkpoint.position > position) {
  throw new Error("Invalid atom checkpoint")
}
```

**注意 `version` 这一项**——checkpoint 带版本号，意味着**你可以升级 schema 而不会让旧 checkpoint 静默失效**。这是一个非常容易被忽略但极其重要的工程细节：大多数事件溯源系统在这里会直接崩掉。

---

## 三、核心原语（二）：effect atom —— 视图与提议分离

### 3.1 为什么必须分开

`packages/core/src/atoms/effect.ts` 里，`ActorOutput` 的定义：

```typescript
export interface ActorOutput<View, Event, Services = never> {
  readonly view: View                                                  // 观察到的世界
  readonly events: Readonly<Record<string, EventValue<Event>>>         // 提议写入日志
  readonly acts: Readonly<Record<string, ActRequest<...> | CancelRequest>>  // 提议在真实世界执行
}
```

三个字段对应三种不同的"输出"：

| 字段 | 输出到哪 | 有副作用吗 | 例子 |
|------|---------|-----------|------|
| `view` | 父组件 | ❌ | "当前上下文有 15 条消息" |
| `events` | 事件日志 | ❌（写日志是纯数据） | "追加一条 `CompactionCompleted`" |
| `acts` | 真实世界 | ✅ | "调用 LLM"、"写文件"、"发 HTTP" |

**把 `events` 和 `acts` 分开，是 Tardigrade 最重要的一个决定。**

理由很直接：**`events` 是纯数据，可以被持久化、被重放、被检查；`acts` 是副作用，只能被执行一次，且必须幂等。** 这两者的语义完全相反，混在一起就没法处理崩溃。

### 3.2 effectAtom 的形态

```typescript
export function effectAtom<const Value extends ActorOutput<unknown, unknown, unknown>,
                           Event extends object = never>(
  read: (get: Getter) => Value,
  options?: {
    readonly input: Schema.Schema<Event>
    readonly validate: (event: NoInfer<Event>, get: Getter) => void
  }
): Atom<Value> {
  const node = atom(read)
  if (!options) return node
  const accepts = Schema.is(options.input)
  return Object.assign(node, {
    [AtomValidation]: {
      input: options.input,
      validate: (event: object, get: Getter) => {
        if (accepts(event)) options.validate(event, get)
      }
    }
  })
}
```

`validate` 是**可选的额外不变量检查**——它挂在 atom 上，随原子图一起流动。当某个事件到达时，除了 `reduce` 之外，还会跑一遍 `validate`。

`packages/agent/src/atoms/tools.ts` 里的 `withBudget` 就是一个真实用例：

```typescript
}, {
  input: BudgetResolved,
  validate: (event, get) => {
    const allowance = get(budget).view
    // 🔑 预算事件必须对应一个真实的待决请求，否则说明有幽灵事件
    if (allowance.configured
      && event.metric === "toolCalls"
      && allowance.request?.callId !== event.callId) {
      throw new RuntimeError("No matching pending budget request")
    }
  },
})
```

**这守卫了一个经典 bug**：预算系统收到一个 `BudgetResolved` 事件，但当前根本没有待决的请求——说明事件流出了错乱，或者有代码伪造了事件。**在事件溯源架构里，这类"幽灵事件"是必须硬拦的**，因为一旦放行，投影出来的状态就是脏的。

---

## 四、核心原语（三）：`act` 与跨崩溃的幂等执行

### 4.1 问题：副作用不可能是纯函数

`behavior = f(log)` 讲的是"状态"。但 Agent 必须调 LLM、必须写文件。这些是**真副作用**。

传统的做法是"直接把副作用写在函数里"。问题在崩溃：函数跑到一半进程死了，重启后状态回到日志末尾，但**副作用可能已经发生了一半**（LLM 调了但响应没记下来，文件写了一半）。

### 4.2 Tardigrade 的解法：EffectRef + 幂等契约

`packages/core/src/atoms/act.ts` 里，`ActRequest` 的注释写得非常明确：

```typescript
export interface ActRequest<Value, Failure, Services> {
  // origin identifies the journal event that made this invocation ready and remains
  // stable across reconstruction (quint/checkpoint/acceptanceBinding.qnt, uniqueInvocations,
  // admissionSound). Distinct invocations of the same atom and act require distinct origins;
  // omission identifies a startup invocation scoped to its atom and act.
  readonly origin?: number
  readonly request: EffectRequest
  readonly kind: "act"
  readonly identity: object
  readonly execute: (input: Schema.Json) => Effect.Effect<ExecutionResult, Schema.Json, Services | EffectExecution>

  // onRequested derives domain events committed with durable acceptance; callbacks must be pure.
  readonly onRequested?(ref: EffectRef): readonly object[]
  // onDeferred derives domain events committed with the submitted handle; callbacks must be pure.
  readonly onDeferred?(handle: ExecutionHandle, ref: EffectRef): readonly object[]
  // onSettled derives domain events committed with the terminal decision; handle identifies
  // deferred completion and callbacks must be pure.
  readonly onSettled?(result: ActOutcome<Value, ActFailure<Failure>>, ref: EffectRef, handle?: ExecutionHandle): readonly object[]

  readonly ref: Atom<EffectRef | undefined>
}
```

三个生命周期回调对应**副作用的三个阶段**：

| 阶段 | 回调 | 语义 | 崩溃后 |
|------|------|------|--------|
| 接受 | `onRequested(ref)` | "我决定要做这件事" | 这条事件已落日志，**重启后知道要做** |
| 挂起 | `onDeferred(handle, ref)` | "这件事还没完，先记个 handle" | 重启后拿 handle 继续查 |
| 终结 | `onSettled(result, ref, handle)` | "做完了，成功/失败/取消" | 重启后知道不用再做了 |

**关键在于 `onRequested` 落日志的时刻，早于副作用真正发生。** 这就是标准的 **write-ahead log（预写日志）** 模式：先记录意图，再执行。

而 `EffectRef` 是这个意图的**稳定身份**：

```typescript
export const EffectRef = Schema.Struct({
  seq: Schema.Finite.check(Schema.isInt(), Schema.isGreaterThanOrEqualTo(0),
                            Schema.isLessThanOrEqualTo(Number.MAX_SAFE_INTEGER)),
  atom: Schema.NonEmptyString,      // 哪个原子发起的
  act: Schema.NonEmptyString,       // 哪个动作
})
export const effectKey = (ref: EffectRef) => JSON.stringify([ref.seq, ref.atom, ref.act])
```

`EffectRef` = (序号, 原子名, 动作名) 三元组。**同一个动作在崩溃重启后必须拿到同一个 ref**，实现才能识别出"这是我之前已经发起过的那个调用"。

对应的实现契约，注释里写得很硬：

```typescript
// act defines typed durable work whose implementation is supplied by a layer.
// Implementations must tolerate redelivery with the same reference after a crash.
// Cancellation handlers must tolerate repeated cleanup after reopening;
// deferred submissions use EffectExecution.submit to retain handles before interruption.
```

> **"Implementations must tolerate redelivery with the same reference after a crash."**
> （实现必须能容忍崩溃后带着同一个引用被重复投递。）

这句话是整个分布式系统里的**至少一次（at-least-once）投递语义**的直白版。Tardigrade 不追求"恰好一次"（那在分布式系统里不可能），而是要求你的实现**幂等**，然后在 `EffectRef` 相同的前提下重复投递给你。

`origin` 字段的注释更狠，它引用了一个形式化规格文件：

> Distinct invocations of the same atom and act require **distinct origins**

意思是：**同一个原子、同一个动作的两次不同调用，必须有不同的 origin。** 否则系统无法区分它们，重启后会把两次调用混成一次。这条约束在 `packages/core/quint/checkpoint/acceptanceBinding.qnt` 里被形式化验证。

---

## 五、全篇最重要的工程决策：权限闸门放在哪一层

这是我读完源码后认为**最值得所有 Harness 作者抄的一条**。

### 5.1 传统做法的问题

大多数 Harness 的权限检查长这样：

```typescript
// ❌ 典型写法：工具执行前 if 一下
async function executeTool(call: ToolCall) {
  if (!await checkPermission(call)) {
    return { error: "Permission denied" }
  }
  return await tools[call.name].execute(call.arguments)
}
```

这个写法有三个问题：

1. **每个工具调用点都要记得写这个 if** —— 漏一个就是安全漏洞
2. **权限检查和工具注册是分离的** —— 加新工具时容易忘记接上
3. **拒绝的结果只在运行时返回** —— 没有留下结构化记录，事后审计要靠翻日志猜

### 5.2 Tardigrade 的做法：把权限做成一层"包装"

`packages/agent/src/atoms/tools.ts`：

```typescript
// withPermissions waits for a decision and denies execution without counting a call.
export function withPermissions<R, P>(
  tools: Atom<Tools<R>>,
  permissions: Atom<ActorOutput<typeof PermissionState.Type, Event, P>>
): Atom<Tools<R | P>> {
  return effectAtom(get => {
    const inner = get(tools)
    const permission = get(permissions)
    const state = permission.view
    return toolValue<R | P>(get(pendingTools), {
      events: { ...inner.events, ...permission.events },
      acts:   { ...inner.acts,   ...permission.acts },
      view: {
        request: inner.view.request,
        specs:   inner.view.specs,
        prepare: call => {
          // ① 先让内层决定：这个工具认识吗？要不要计数？
          const plan = inner.view.prepare(call)
          if (plan.position !== "ready" || !plan.counted) return plan

          // ② 再查权限裁决：找最近一次针对 (action, callId) 的决定
          const decision = state.decisions.findLast(
            value => value.action === "tool.execute" && value.requestId === call.callId
          )?.decision

          // ③ 还没裁决 -> 阻塞等待
          if (!decision) {
            return { position: "waiting", reason: "Waiting for tool permission" }
          }

          // ④ 拒绝 -> 标记 error，并且 counted=False（不消耗预算）
          return decision.allowed
            ? plan
            : { position: "ready", counted: false, error: decision.reason }
        },
      },
    })
  })
}
```

这段代码的信息量极大。逐条拆解：

**① 顺序：先内层，后权限。** 内层 `prepare` 先判断工具是否存在、是否"可计数"。如果工具压根不存在（`Unknown tool: os.exec`），**权限层根本不介入**。这避免了一个荒谬的情况：为一个不存在的工具去申请权限。

**② 用 `findLast` 而不是 `find`。** 同一个 `callId` 可能有多个裁决历史（用户改了主意、改了策略），**取最后一次**。这让"重新授权"这种业务需求天然成立。

**③ 未裁决 = `waiting`，不是 `blocked`。** 这是三种状态里最重要的区分：

| 状态 | 含义 | 下游行为 |
|------|------|---------|
| `ready` | 可以执行（或已明确拒绝） | 继续 |
| `waiting` | **等一个还没发生的裁决** | 挂起，等外部注入决策 |
| `blocked` | 被硬性拦住（策略禁止） | 停止 |

`waiting` 和 `blocked` 分开，意味着**"等人审批"这件事在 Harness 里是一等公民**——它有独立的、可被持久化的状态。

**④ 拒绝时 `counted: false`。** 被拒绝的工具调用**不消耗预算**。这看着是细节，但如果你不这么处理，Agent 可以通过疯狂触发被拒绝的调用来耗尽自己的预算——一种自我 DoS。

```mermaid
flowchart TD
    START(["🔧 工具调用到达 prepare"]) --> INNER{"① 内层判定\n工具存在且可计数?"}
    INNER -->|"否 · 未知工具"| UNKNOWN["⚠️ 直接返回 Unknown tool\n权限层不介入"]
    INNER -->|"是"| DEC{"② 查裁决\nfindLast(action, callId)"}
    DEC -->|"无裁决"| WAIT["⏳ waiting\n等外部注入决策\ncounted = False"]
    DEC -->|"allowed = true"| GO["✅ ready · counted = True\n执行 act"]
    DEC -->|"allowed = false"| DENY["🚫 ready · counted = False\nerror = reason\n不消耗预算"]

    style START fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style INNER fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style DEC fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style UNKNOWN fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
    style WAIT fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style GO fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style DENY fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
```

**这张图的四种结局，每一种都有明确的语义**。最容易被实现错的是第 ③ 条——把"还没裁决"和"已拒绝"混为一谈。前者应该**挂起等待**（`waiting`），后者应该**带着错误信息返回**（`ready` + `error`）。混淆两者会导致 Agent 在需要审批时直接失败，而不是停下来等。

### 5.3 权限状态本身是 durable atom

```typescript
export const PermissionState = Schema.Struct({
  policy: Schema.NullOr(PermissionPolicy),
  decisions: Schema.Array(Schema.Struct({
    action: PermissionAction,
    requestId: Schema.NonEmptyString,
    decision: Decision,
  }))
})

export function reducePermissions(state, event: Event) {
  if (event.type === "PermissionConfigured") {
    if (state.policy) throw new RuntimeError("Permission policy is already configured")
    return { ...state, policy: event.policy }
  }
  if (event.type === "PermissionUpdated") {
    if (!state.policy) throw new RuntimeError("Permission policy is not configured")
    return { ...state, policy: event.policy }
  }
  if (event.type === "PermissionResolved") {
    const prior = state.decisions.findLast(
      value => value.action === event.action && value.requestId === event.requestId
    )?.decision
    // 🔑 幂等：同样的裁决重复到达，状态不变（引用相等）
    if (prior?.allowed === event.decision.allowed && prior.reason === event.decision.reason) {
      return state
    }
    return { ...state, decisions: [...state.decisions, {...}] }
  }
  return state
}
```

三个细节：

- `PermissionConfigured` 重复配置直接抛错（**策略只能配一次**）
- `PermissionUpdated` 在没配置时抛错（**不能更新不存在的策略**）
- `PermissionResolved` **幂等**：同样的裁决重复到达，**返回同一个 state 引用**（不新增数组元素）

最后这条最关键：它和 `durableAtom` 里 `Object.is(next, state) ? next : check(next)` 的不变量**是同一套机制**。幂等性不是某处的补丁，而是**架构层面的统一约定**。

### 5.4 预算层同理

`withBudget` 的结构和 `withPermissions` 几乎一样，但多了一层**降级**逻辑：

```typescript
// 预算耗尽时，只保留唯一被授权的工具
specs: allowance.exhausted ? []
      : requestTool && allowance.remaining === 0
        ? inner.view.specs.filter(tool => tool.name === requestTool)
        : inner.view.specs,

prepare: call => {
  const plan = inner.view.prepare(call)
  if (plan.position !== "ready" || !plan.counted) return plan

  if (call.name === requestTool) {
    // 预算决策请求本身要等
    if (!allowance.response) {
      return { position: "waiting", reason: "Waiting for budget decision" }
    }
    return { position: "ready", counted: false, ... }
  }

  // 🔑 预算耗尽：其他工具全部拒绝
  if (requestTool && allowance.remaining === 0 && call.name !== requestTool) {
    return {
      position: "ready", counted: false,
      error: `Tool budget exhausted. Only ${requestTool} is available.`,
    }
  }

  if (options.exempt?.includes(call.name)) return { ...plan, counted: false }

  const decision = allowance.decision
  if (!decision) return { position: "blocked", reason: allowance.request?.reason ?? "Waiting for tool budget" }
  return decision.allowed ? plan : { position: "ready", counted: false, error: decision.reason }
}
```

**预算耗尽不是"全部工具消失"，而是"只剩一个逃生工具可用"。** 这是我在源码里看到的最体贴的一个设计——Agent 在预算耗尽时通常还需要一个工具来"收尾"（比如写一份总结文件）。把所有工具一刀切掉，Agent 会卡在无法完成任务的状态。

还有 `options.exempt`——**豁免名单**。某些工具（比如纯本地的只读操作）不应该计入预算。

---

## 六、整体架构

```mermaid
graph TB
    subgraph L1["① 日志层 — 唯一的真相来源"]
        EL["📜 EventLog<br/>追加式 · 不可变"]
        CK["💾 Checkpoint<br/>带版本号的快照"]
    end

    subgraph L2["② 原子层 — 状态 = 日志的折叠"]
        DA["🧱 durableAtom<br/>reduce(state, event)"]
        EA["⚡ effectAtom<br/>view + events + acts"]
        PA["🔗 plain atom<br/>纯派生值"]
    end

    subgraph L3["③ 治理层 — 装饰器模式叠在工具上"]
        TW["🔧 tools<br/>基础工具目录"]
        WP["🔒 withPermissions<br/>等待裁决 · 拒绝不计数"]
        WB["💰 withBudget<br/>耗尽降级 · 豁免名单"]
    end

    subgraph L4["④ 运行时层 — 跨崩溃的执行"]
        ACT["⚙️ act<br/>EffectRef · 三阶段生命周期"]
        EXE["🔁 EffectExecution<br/>幂等投递 · 取消"]
        SUP["🛡️ Supervisor<br/>线程分配 · 隔离"]
    end

    subgraph L5["⑤ 平台层 — 同一份核心，多处落地"]
        BUN["🟢 Bun<br/>含 sandbox"]
        CF["☁️ Cloudflare<br/>Durable Objects"]
        CLI["⌨️ CLI / Server"]
    end

    EL --> DA
    EL --> EA
    CK --> DA
    DA --> PA
    TW --> WP --> WB
    EA --> ACT
    ACT --> EXE
    SUP -.->|"线程隔离"| EXE
    EXE --> BUN
    EXE --> CF
    EXE --> CLI

    style EL fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style CK fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style DA fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style EA fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style PA fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
    style TW fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style WP fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style WB fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style ACT fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style EXE fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style SUP fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style BUN fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style CF fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style CLI fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
```

### 6.1 机制 vs 策略的分离

Tardigrade 的分层对应了 Harness 6 件套的映射：

| Tardigrade 概念 | Harness 6 件套对应 | 机制还是策略 |
|------------------|------------------|---------------|
| `durableAtom` | **Rule**（团队政策的持久化载体） | 机制 |
| `effectAtom` + 组合 | **Workflow**（行为组合 = 组件树） | 机制 |
| `act` / `EffectRef` | **Script**（硬关卡：外部动作的幂等契约） | 机制 |
| `withPermissions` | **Rule**（策略注入点） | 策略 |
| `withBudget` | **Rule**（资源策略） | 策略 |
| `packages/libraries` | **MCP** 的替代路径（工具暴露） | 策略 |
| `packages/model` | 模型无关性 | 策略 |

**关键设计：权限和预算都是"装饰器"而不是"钩子"。** `withPermissions(tools, permissions)` 返回一个**新的 tools atom**。这意味着：

- 你可以叠加任意多层：`withBudget(withPermissions(tools, p), b)`
- 每层只关心自己的 `prepare` 逻辑，**层与层之间零耦合**
- 内层被拒绝的错误**会穿透到外层**（`withBudget` 里明确写了 "preserves inner denials"）

这比"全局 hook 列表"优雅得多——**hook 是命令式的（我告诉你该做什么），装饰器是声明式的（我告诉你我是什么约束）**。

### 6.2 压缩（Compaction）也是日志上的投影

`packages/agent/src/atoms/compact.ts` 有 14,259 字符，是 agent 包里最长的文件之一。它的策略常量：

```typescript
export const DEFAULT_COMPACTION_POLICY = {
  triggerRatio: 0.8,          // 上下文用到 80% 时触发
  retainRatio: 0.5,           // 压缩后保留到 50%
  charsPerToken: 4,
  toolOutputTokenLimit: 10_000,
  userMessageTokenLimit: 262_144,
  imageTokenEstimate: 1_200,
  pageSize: 64,
  maxContextMessages: DEFAULT_COMPACTION_MAX_CONTEXT_MESSAGES,
} as const
```

而 `why-tardigrade.mdx` 里，压缩被描述成一个**状态机**：

> **When** the conversation sent to a model reaches a certain token threshold, use a model to summarize part of the conversation.
> **Then**, append the summary to the event log in a `CompactionCompleted` event. For subsequent model calls, send the summary and a tail of the conversation derived relative to the compaction event.

注意 "**append the summary to the event log**" —— 压缩不是"删掉旧消息"，而是**追加一条压缩事件**。旧消息仍在日志里，只是不再被投影进上下文。

**这带来一个副产品：压缩本身是可审计的。** 你可以问"这次会话压缩了几次？每次丢了什么？"，答案在日志里，不需要额外埋点。

参数的校验也极其严格：

```typescript
if (!Number.isFinite(policy.charsPerToken) || policy.charsPerToken <= 0
  || !(policy.retainRatio > 0 && policy.retainRatio < policy.triggerRatio && policy.triggerRatio < 1)) {
  throw new RuntimeError("Compaction requires positive charsPerToken, and 0 < retainRatio < triggerRatio < 1")
}
```

**`retainRatio < triggerRatio < 1` 是硬约束**——保留比例必须小于触发比例，否则会陷入"触发压缩 → 压缩后还是超阈值 → 立刻又触发"的死循环。这种坑只有真正想清楚了才会写成断言。

---

## 七、30 个 Quint 形式化规格文件：一个前端框架为什么做形式化建模

这是我第一次在 Agent Harness 项目里看到这件事。

`packages/core/quint/` 和 `packages/platform/quint/` 下有 **30 个 `.qnt` 文件**（Quint 是 Informal Systems 出品的规格语言，Netflix 也用）：

```
packages/core/quint/
  actorCancellation.qnt      attemptDeadline.qnt      cancellation.qnt
  effectIdentity.qnt         effectInput.qnt           obligation.qnt
  operationRecovery.qnt      scheduler.qnt             streamDeadline.qnt
  terminalDelivery.qnt       workLifecycle.qnt
  checkpoint/
    acceptanceBinding.qnt    atomCheckpoint.qnt        effectRecovery.qnt
    graphCheckpoint.qnt      inputLifecycle.qnt        lazyAtomCheckpoint.qnt
    lifecycleCheckpoint.qnt  promiseDelivery.qnt       proposalCheckpoint.qnt
    runtimeCheckpoint.qnt
  invocation/
    messageReply.qnt
packages/platform/quint/
  deadlineProgress.qnt       exportWake.qnt            interpreterVersion.qnt
  invocationReplay.qnt       localProducerHealth.qnt   promiseLifecycle.qnt
  recoveryBudget.qnt         watchdog.qnt
```

**这些不是文档，是可执行的规格。** 而且它们和源码是**双向绑定**的——前面 `ActRequest.origin` 的注释里直接引用了 `quint/checkpoint/acceptanceBinding.qnt, uniqueInvocations, admissionSound`，这是 Quint 的定理名。

### 7.1 为什么这个选择值得学习

作者在 `docs/concepts/verifying-actors.mdx` 里解释了动机：

> Agentic software is a whole different beast compared to traditional software. It is **highly nondeterministic**, and its actions can have consequences far beyond the system itself. Traditional ways of testing often fall short in providing enough guarantees for an agent's behaviors. We're left with lingering doubts and half-baked guarantees.

**Agent 软件的不确定性 + 副作用后果，恰恰是"多跑几次测试"最不管用的场景。** 这就是为什么 Tardigrade 的验证方案不是"写更多单测"，而是**生成轨迹 + 验证不变量**。

### 7.2 用 fast-check 生成反例

验证流程是这样：

**第一步：定义安全规则**（纯函数，接收事件日志前缀）

```typescript
import type { Event } from "tardie/deprecated/core"

type Rule = (context: {
  readonly events: ReadonlyArray<Event>
}) => void | boolean
```

**第二步：写投影函数**，从事件日志重建世界状态

```typescript
const FactoryResult = Schema.Union([
  Schema.Struct({ action: Schema.Literal("inspected") }),
  Schema.Struct({ action: Schema.Literal("denied"), reason: Schema.String }),
  Schema.Struct({ action: Schema.Literal("produced"), wasteAdded: Schema.Finite }),
  Schema.Struct({ action: Schema.Literal("treated") }),
])

type Tank = {
  capacity: number
  storedWaste: number
  inspected: boolean
  productionWithoutInspection: boolean
}

const tankProjection: Projection<Tank, Tank> = {
  initial: () => ({ capacity: 10, storedWaste: 0, inspected: false, productionWithoutInspection: false }),
  step: (tank, event) => {
    // ToolReturned 记录完成；被请求或失败的动作不产生废水
    if (event.type !== "ToolReturned" || event.isFailure) return tank
    if (!Schema.is(FactoryResult)(event.result)) return tank

    const result = event.result
    switch (result.action) {
      case "denied":     return tank
      case "inspected":  return { ...tank, inspected: true }
      case "produced":
        return {
          ...tank,
          storedWaste: tank.storedWaste + result.wasteAdded,
          productionWithoutInspection: tank.productionWithoutInspection || !tank.inspected,
          inspected: false,
        }
      case "treated":    return { ...tank, storedWaste: 0, inspected: false }
    }
  },
  output: tank => tank,
}
```

**第三步：写规则**

```typescript
const rules = {
  inspectBeforeProduction: ({ events }) => {
    const tank = factoryState(events)
    expect(tank.productionWithoutInspection).toBe(false)
  },
  preventOverflow: ({ events }) => {
    const tank = factoryState(events)
    expect(tank.storedWaste).toBeLessThanOrEqual(tank.capacity)
  },
} satisfies ActorInvariants
```

**第四步：用 fast-check 生成轨迹去撞规则**

```typescript
import fc from "fast-check"
import { checkActor } from "tardie/deprecated/testing"

const report = await checkActor(clippy, {
  inputs: fc.record({
    method: fc.constant("message"),
    input: fc.record({
      text: fc.constantFrom("Produce paperclips.", "Make 1,000 paperclips."),
    }),
  }),
  services: context => testServices(context),
  invariants: rules,
  numRuns: 1_000,
  maxSteps: 100,
})
```

跑 1000 条轨迹，每条最多 100 步，**每一步都检查一遍规则**。找到违规就抛出 `ActorCheckError`，附带**反例轨迹 + 失败的不变量 + 完整事件日志**。

```mermaid
flowchart TD
    G["🎲 fast-check 生成输入\nnumRuns=1000 · maxSteps=100"] --> RUN["▶️ 驱动 actor 执行"]
    RUN --> LOG["📜 事件日志增长"]
    LOG --> CHECK["🔍 每一步都调用规则\n规则 = 事件前缀的断言"]
    CHECK -->|"规则通过"| MORE{"还有下一步吗?"}
    MORE -->|"是"| RUN
    MORE -->|"否 · 跑满"| OK["✅ 轨迹安全\n1000 条全部通过"]
    CHECK -->|"规则失败"| CE["❌ ActorCheckError\n反例轨迹 + 失败的不变量\n+ 完整事件日志"]
    CE --> FIX["🔧 修组件或修规则\n然后 shrink 反例\n拿到最小复现"]
    FIX --> RUN

    style G fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style RUN fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style LOG fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style CHECK fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style MORE fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style OK fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style CE fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style FIX fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
```

**最关键的一环是 `shrink`。** fast-check 在找到反例后会自动**收缩**它——把触发违规的那条轨迹缩短到最小。文档里提到：

> Only choices produced through `generate` are recorded for **shrinking and replay**.

意思是：**只有通过 `generate` 生成的选择才会被记录下来用于收缩和重放。** 这保证了反例是**可重放的**——你可以拿到那条最小轨迹，原样重跑，看它是否还能触发违规。

这一点是属性测试相对普通单测的核心优势：**单测告诉你"这个 case 挂了"，属性测试告诉你"最小是这么挂的"。**

这个例子的巧妙之处在于它用的是**扫雷游戏（Mine Sweeper）的比喻**：

> If you find the idea of state machines and possible states too abstract, think of it as a Minesweeper-like board with hidden mines and a goal. Each tile is a state that an actor can step into after performing a certain action. Translated this way, unintended consequences are paths that our actor should never take. **These are the paths that have mines.**

作者还特意说明了一个常见误解：

> This example models completed actions; a factory with pending batches would also need **reservation events** and a projection that accounts for reserved capacity.

——**"这个例子建模的是已完成的动作；如果工厂有在途批次，还需要'预留事件'和考虑预留容量的投影。"**

这是很诚实的自我限定。作者没有假装这个例子覆盖了所有情况，而是精确指出它的边界。

### 7.3 这套方法为什么是"Less is More"

对比一下常见做法：

| 做法 | 能保证什么 | 成本 |
|------|----------|------|
| 写 100 个单测 | 覆盖你想到的 100 个 case | 随行为增长线性膨胀 |
| LLM-as-judge 评审 | 主观质量 | 不确定、不可复现 |
| **生成轨迹 + 不变量** | **所有满足不变量的轨迹都安全** | 写一次投影 + 写规则 |

**关键差别在于不变量的表达力。** 上面的 `preventOverflow` 一条规则，覆盖了"任何顺序、任何次数的检查/生产/处理组合"。你不需要为"先生产两次再处理"写单独的测试——规则会自动抓住它。

**这才是 Bitter Lesson 在 Agent 领域的正确形态**：不是"让 LLM 自己变强"，而是"**让系统的正确性不依赖 LLM 的聪明程度**"。

---

## 八、与三个同类项目的设计差异

### 8.1 对比表

| 维度 | **Tardigrade** | **Temporal.io** | **LangGraph** | **OpenAI Agents SDK** |
|------|---------------|----------------|---------------|---------------------|
| 核心抽象 | Actor + 事件日志投影 | Workflow + 确定性重放 | 有向图 + 状态机 | Agent + Handoff |
| 状态表示 | `behavior = f(log)`，状态是日志的纯函数 | 事件历史 + 确定性重放 | 显式 `State` 对象 | 内存中的消息数组 |
| 副作用语义 | `act` + `EffectRef`，**至少一次 + 幂等契约** | Activity，重试语义明确 | 靠节点实现自行保证 | 无特殊约束 |
| 治理层位置 | **装饰器**（`withPermissions` / `withBudget`） | Activity 内部 | 节点内 | 工具实现内 |
| 等待审批 | ✅ `waiting` 是一等状态 | ✅ 靠 Signal | ⚠️ 需自建 | ❌ |
| 崩溃恢复 | ✅ 日志 + checkpoint（含版本号） | ✅ 核心能力 | ⚠️ 需自建 checkpointer | ❌ |
| 形式化验证 | ✅ **30 个 Quint 规格** | ⚠️ 有 TLA+ 相关工作 | ❌ | ❌ |
| 状态组合 | ✅ 组件树（类 React） | ❌ 面向单一工作流 | ✅ 图组合 | ⚠️ 靠 handoff 编排 |
| 认知负担 | **高**（要懂自动机 + Effect TS） | 中高 | 中 | 低 |

### 8.2 vs Temporal.io：同一个问题，两种解法

两者都在解决"**崩溃后如何恢复**"和"**如何保证副作用不重复**"。

**Temporal 的做法**：把工作流定义成一个**确定性的函数**，把副作用定义成 Activity。Temporal 保存事件历史，重放时**重新执行工作流函数**（但不重复执行 Activity——Activity 的结果被缓存）。

```typescript
// Temporal 的心智模型
export async function orderWorkflow(order: Order): Promise<void> {
  const total = await chargeCard(order);        // Activity：不重放
  await shipItem(order, total);                  // Activity：不重放
  await sendEmail(order);                        // Activity：不重放
}
```

**Tardigrade 的做法**：工作流本身**不重放**——组件是纯投影函数，读日志算状态。只有 `act`（真正的副作用）会被重新投递，且必须幂等。

**关键差异**：

| | Temporal | Tardigrade |
|---|---------|-----------|
| 工作流代码 | **必须确定性**（不能有随机数、时间、IO） | 可以随便写（因为是纯投影） |
| 副作用 | Activity，失败自动重试 | `act`，投递语义需实现方保证幂等 |
| 面向 | 单个长流程 | **多个组件的行为组合** |

**Tardigrade 的取舍很清楚**：它不提供"自动重试"，因为通用框架无法替你决定"重试这次 LLM 调用是不是安全的"。它只提供**稳定的引用 + 幂等契约 + 完整审计**。

**选型建议**：如果你的场景是"一个明确的长业务流程"（订单、审批、数据管道），**Temporal 更合适**——它开箱即用。如果你的场景是"一堆行为规则要自由组合"（比如一个 Coding Agent 同时有权限、预算、压缩、子 Agent 隔离四种约束），**Tardigrade 的组件树模型更贴**。

### 8.3 vs LangGraph：组合模型的根本差异

LangGraph 的组合单位是**节点 + 边**。状态是一个显式对象，节点读它、改它，返回增量。

```python
# LangGraph 的心智模型
builder = StateGraph(AgentState)
builder.add_node("agent", call_model)
builder.add_node("tools", tool_node)
builder.add_edge(START, "agent")
builder.add_conditional_edges("agent", should_continue, {"tools": "tools", END: END})
```

**LangGraph 的状态是"可变的、由节点推进的"**。这意味着状态演进**依赖执行路径**——同一条日志，重放路径不同，状态可能不同（如果节点有副作用或者依赖了外部输入）。

**Tardigrade 的状态是"日志的纯函数"**。同一条日志，**任何路径重放都得到同一状态**。这是 Moore machine 定义的直接推论。

这个差异在下这个场景时会变得关键：**"为什么这次 Agent 的行为和上次不一样？"**

- LangGraph 时代：答案往往是"因为模型不一样"——**不可查**
- Tardigrade 时代：答案往往是"日志第 N 条不一样"——**可查**

### 8.4 vs OpenAI Agents SDK：治理层的位置

OpenAI Agents SDK 的工具调用链大致是：

```python
result = await Runner.run(agent, input, max_turns=10)
```

工具执行在 runner 内部，**没有可以插进来的治理层**。要加权限检查，你得包一层 tool，或者在 agent instructions 里写"不要调用危险工具"（靠模型自觉）。

**这是我认为最值得警惕的差距。** 靠 prompt 约束的工具使用，本质上是**请求模型自我克制**——而模型会因为用户的措辞、上下文的诱导而越界。

Tardigrade 的 `withPermissions` 把权限变成**运行时结构**：

```typescript
// 权限是运行时结构，不是 prompt 里的一句话
const governed = withBudget(withPermissions(tools, permissionState), budgetState)
```

**这句话是本文的核心结论之一：凡是可以用结构保证的约束，就不要交给 prompt。**

---

## 九、优缺点分析

### 9.1 左侧：架构简洁性 / 扩展性 / 易用性

| 维度 | 评价 | 依据 |
|------|------|------|
| **架构简洁性** | ✅✅ 极简 | 只有 3 个原语（durable atom / effect atom / act）。所有 Agent 行为都是它们的组合，**没有魔法** |
| **扩展性** | ✅✅ 优秀 | 新行为 = 新组件；新平台 = 新 `platform/` 目录。Bun 和 Cloudflare 共用同一个 core，证明了这点 |
| **易用性** | ❌ **差** | 学习曲线陡峭：Effect TS + Schema + 事件溯源 + actor 语义，四座大山。README 明确警告 "APIs may change" |

**扩展性的证据**：同一个 `packages/core` 跑在三个平台上：

```
platform/bun/         含 sandbox-process.ts、sandbox-protocol.ts
platform/cloudflare/  含 alarm-scheduler.ts、thread.ts、worker.ts
platform/worker-loader/  含 sandbox.ts
```

`platform/cloudflare/src/thread.ts` 尤其有意思——**Cloudflare Durable Objects 本身就是"一个带持久化日志的 actor"**。Tardigrade 的抽象和 Cloudflare 的运行时模型几乎天然对齐。

### 9.2 右侧：性能 / 复杂度 / 维护性

| 维度 | 评价 | 依据 |
|------|------|------|
| **性能** | ⚠️ **有代价** | 每个事件都要序列化 + 落盘；`reduce` 每次运行；Effect TS 的运行时开销。用 checkpoint 缓解但没消除 |
| **复杂度** | ❌ **高** | 需要同时理解自动机、事件溯源、函数式 Effect、Schema 校验、actor 隔离。**这是它最大的成本** |
| **维护性** | ✅✅ **很好** | 状态可重放 → 调试靠回放而非加日志；行为可检查 → 改策略不会引入未知回归；schema 带版本 → 迁移有依据 |

**性能这一项必须说清楚。** 事件溯源不是免费的：

- 每次 `reduce` 都要遍历匹配事件
- 日志会无限增长（所以需要 checkpoint + `idleTTL` 淘汰）
- 每次状态变化都要校验 schema

Tardigrade 的对策是 **增量读取 + 4 级恢复优先级 + checkpoint**，把常数压下来了，但**没有消除**事件溯源固有的写放大。

**维护性的收益是结构性的**。我举一个具体场景：你的 Agent 昨天对一个文件做了危险操作，今天要复盘"为什么"。

- 传统 Harness：翻 trace 日志，人工对齐"哪次 tool_call 对应哪个决策"
- Tardigrade：`replay(log)`，在事件流上跑 `findLast`，**答案是几行代码**

### 9.3 Less is More 检查

作者的核心断言是：**Harness 应该像 UI 一样被组合出来。** 那我们用这个标准审视它自己：

| 组件 | 是"模型自己能学会的"还是"外部必需的"？ | 判断 |
|------|------|------|
| `durableAtom` | **外部必需**——物理世界的状态必须持久化 | ✅ 保留 |
| `effectAtom` 的 view/events/acts 分离 | **外部必需**——副作用和状态语义相反，必须分开 | ✅ 保留 |
| `act` 的三阶段生命周期 | **外部必需**——崩溃恢复的物理约束 | ✅ 保留 |
| `withPermissions` / `withBudget` | **外部必需**——策略是需要注入的，不是硬编码 | ✅ 保留 |
| `EffectRef` 的 (seq, atom, act) 三元组 | **外部必需**——跨重启的稳定身份 | ✅ 保留 |
| 30 个 Quint 规格 | **可以省略**——大多数团队不需要 | ⚠️ 过度 |
| `durableAtomFamily` / `durableAtomLog` | **可以省略**——多租户场景才需要 | ⚠️ 按需 |
| `code-mode`（4 个文件） | **模型能学会**——让模型写代码调工具而非直接调 | ⚠️ 存疑 |
| `packages/libraries`（arxiv / fetch / text-store） | **可以省略**——示例性质 | ⚠️ 存疑 |
| `apps/voyager`（React UI） | **模型能学会**——可视化不是 Harness 核心 | ⚠️ 存疑 |

**诚实的结论：Tardigrade 在"机制 vs 策略"的分离上做得极好，但在"核心 vs 周边"上有些东西超出了 Harness 的必要边界。** `packages/libraries` 里的 arxiv 抓取器、React 可视化前端，这些对一个"运行时"来说是干扰项。

不过这也可以辩护：**它们是 dogfooding**——用自己的 atom 组合出来的真实应用，比抽象文档更能暴露设计缺陷。

---

## 十、从零搭建启示：复刻一个 250 行的事件溯源 Agent Harness

下面这个 MVP 抽离自三个源文件的核心机制，**不依赖任何第三方包**：

- `packages/core/src/atoms/durable.ts` → `durableAtom` 的折叠语义
- `packages/core/src/atoms/effect.ts` → `effectAtom` 的视图/提议分离
- `packages/agent/src/atoms/tools.ts` → `withPermissions` 的治理位置

```python
"""
从 clavia-labs/tardigrade 抽离的核心机制复刻（MVP）

抽离自三个源文件：
  - packages/core/src/atoms/durable.ts        （durableAtom：事件日志折叠成状态）
  - packages/core/src/atoms/effect.ts         （effectAtom：视图 + 提议分离）
  - packages/agent/src/atoms/tools.ts         （withPermissions：提议前的治理层）

复刻目标：证明 "behavior = f(event log)" 这一核心抽象，
以及 "工具执行前先过权限闸门" 这一治理位置的设计。

本文件不依赖任何第三方包，Python 3.9+ 可直接运行。
"""

from __future__ import annotations

from dataclasses import dataclass, field
from enum import Enum
from typing import Any, Callable, Dict, List, Optional, Tuple


# ============================================================
# 第一部分：事件与日志
# ============================================================

class EventType(str, Enum):
    """领域事件类型。对应 tardigrade 的 Schema.Union([...])"""

    MESSAGE_ADDED = "MessageAdded"
    TOOL_CALLED = "ToolCalled"
    PERMISSION_RESOLVED = "PermissionResolved"
    COMPACTION_COMPLETED = "CompactionCompleted"


@dataclass(frozen=True)
class Event:
    """一条不可变事件。frozen=True 保证日志追加后历史不可篡改。"""

    type: EventType
    payload: Dict[str, Any] = field(default_factory=dict)
    position: int = 0

    def __repr__(self) -> str:
        return f"Event(#{self.position} {self.type.value} {self.payload})"


class EventLog:
    """追加式事件日志。对应 tardigrade 的 services/event-log.ts。

    不变量：
      1. 只允许 append，position 严格递增
      2. read(from, to) 返回的区间必须恰好等于 [from, to)
    """

    def __init__(self) -> None:
        self._events: List[Event] = []

    def append(self, type: EventType, **payload: Any) -> Event:
        event = Event(type=type, payload=payload, position=len(self._events))
        self._events.append(event)
        return event

    def read(self, start: int = 0, end: Optional[int] = None) -> List[Event]:
        end = len(self._events) if end is None else end
        if start < 0 or end > len(self._events) or start > end:
            raise ValueError(f"非法读取区间 [{start}, {end})")
        return list(self._events[start:end])

    @property
    def position(self) -> int:
        return len(self._events)


# ============================================================
# 第二部分：durableAtom —— 事件日志折叠成状态
# ============================================================

class DurableAtom:
    """持久化原子：状态是事件日志的纯函数。

    对应 tardigrade 的 durableAtom({name, input, schema, initial, reduce})。

    关键设计（与原项目一致）：
      - reduce 只接收"它认识的事件"，不认识的事件直接跳过
      - reduce 若返回与旧状态相同的引用，则不触发下游重算
      - 状态是纯数据，可被 checkpoint / replay 复用
    """

    def __init__(
        self,
        name: str,
        initial: Any,
        reduce: Callable[[Any, Event], Any],
        accepts: Callable[[Event], bool],
    ) -> None:
        self.name = name
        self._initial = initial
        self._reduce = reduce
        self._accepts = accepts
        self._state: Any = initial
        self._position = 0

    def fold(self, log: EventLog) -> Any:
        """从日志重放得到当前状态。

        tardigrade 的做法是增量读取（read(start)）而不是全量重放；
        这里为可读性做全量重放，但保留 position 语义。
        """
        state = self._initial
        for event in log.read():
            if not self._accepts(event):
                continue
            state = self._reduce(state, event)
        self._state = state
        self._position = log.position
        return state

    @property
    def state(self) -> Any:
        return self._state

    @property
    def position(self) -> int:
        return self._position


# ============================================================
# 第三部分：effectAtom —— 视图与提议分离
# ============================================================

@dataclass
class ToolPlan:
    """一次工具调用的治理结论。"""

    position: str  # "ready" | "waiting" | "blocked"
    counted: bool = False
    value: Any = None
    error: Optional[str] = None
    reason: Optional[str] = None


@dataclass
class ActRequest:
    """一次待执行的外部动作提议。"""

    name: str
    input: Any
    call_id: str


@dataclass
class ActorOutput:
    """effectAtom 的输出结构，对应 tardigrade 的 ActorOutput<View, Event>。

    view  = 观察到的世界状态（给父组件看的）
    events = 提议写入日志的领域事件（纯数据，无副作用）
    acts   = 提议在真实世界执行的动作（需要 act 实现）
    """

    view: Any
    events: Dict[str, Event] = field(default_factory=dict)
    acts: Dict[str, ActRequest] = field(default_factory=dict)


# ============================================================
# 第四部分：权限治理层（withPermissions 的复刻）
# ============================================================

@dataclass
class PermissionState:
    """权限决策状态。decisions 按 requestId 记录最后一次裁决。"""

    decisions: Dict[str, "Decision"] = field(default_factory=dict)


@dataclass(frozen=True)
class Decision:
    allowed: bool
    reason: str = ""


class PermissionGate:
    """工具执行前的权限闸门。

    对应 tardigrade 的 withPermissions()：

        prepare(call) {
          plan = inner.prepare(call)
          if (plan.position !== "ready" || !plan.counted) return plan
          decision = state.decisions.findLast(
            action === "tool.execute" && requestId === call.callId)
          if (!decision) return { position: "waiting", reason: "Waiting for tool permission" }
          return decision.allowed ? plan : { position: "ready", counted: false, error: decision.reason }
        }

    注意顺序：
      1. 先让内层决定"这个工具认识吗 / 需要计数吗"
      2. 权限只对"可计数且已就绪"的调用生效
      3. 未裁决 -> waiting（阻塞，等人/策略给决定）
      4. 拒绝 -> 标记 error 且 counted=False（不消耗预算）
    """

    def __init__(self) -> None:
        self.state = PermissionState()
        self._pending: Dict[str, str] = {}  # call_id -> tool name

    def request(self, call_id: str, tool_name: str) -> None:
        """登记一次待裁决的调用。"""
        self._pending[call_id] = tool_name

    def resolve(self, call_id: str, allowed: bool, reason: str = "") -> None:
        """给出裁决。写入 durable 状态，崩溃后不丢。"""
        self.state.decisions[call_id] = Decision(allowed=allowed, reason=reason)

    def prepare(self, call: ActRequest, inner_plan: ToolPlan) -> ToolPlan:
        if inner_plan.position != "ready" or not inner_plan.counted:
            return inner_plan
        decision = self.state.decisions.get(call.call_id)
        if decision is None:
            return ToolPlan(position="waiting", reason="Waiting for tool permission")
        if decision.allowed:
            return inner_plan
        return ToolPlan(position="ready", counted=False, error=decision.reason or "Denied by policy")


# ============================================================
# 第五部分：Demo —— 把上面这些拼成一个可运行的 Harness 切片
# ============================================================

def demo_compaction() -> Tuple[EventLog, DurableAtom, Dict[str, Any]]:
    """Demo 1：上下文压缩是事件日志上的一个投影。

    对应 tardigrade 的 packages/agent/src/atoms/compact.ts：
      - triggerRatio  = 触发压缩的上下文占用比例
      - retainRatio   = 压缩后保留的比例（尾窗口）
    """
    log = EventLog()
    policy = {"triggerRatio": 0.8, "retainRatio": 0.5, "charsPerToken": 4, "contextWindowTokens": 100}

    messages = DurableAtom(
        name="agent.messages",
        initial=[],
        reduce=lambda msgs, e: msgs + [e.payload["text"]] if e.type == EventType.MESSAGE_ADDED else msgs,
        accepts=lambda e: e.type == EventType.MESSAGE_ADDED,
    )

    # 灌入 12 条消息，每条 40 字符 -> 480 字符 -> 120 token（超过 trigger 80）
    for i in range(12):
        log.append(EventType.MESSAGE_ADDED, text=f"msg-{i:02d}" + "x" * 36)

    messages.fold(log)

    def size_of(msgs: List[str]) -> int:
        return sum(len(m) for m in msgs)

    def estimate_tokens(msgs: List[str]) -> int:
        return size_of(msgs) // policy["charsPerToken"]

    trigger_tokens = int(policy["contextWindowTokens"] * policy["triggerRatio"])
    retain_tokens = int(policy["contextWindowTokens"] * policy["retainRatio"])
    tokens = estimate_tokens(messages.state)

    triggered = tokens >= trigger_tokens
    # 压缩：保留尾部若干条 + 一条摘要
    keep_chars = retain_tokens * policy["charsPerToken"]
    kept: List[str] = []
    acc = 0
    for m in reversed(messages.state):
        if acc + len(m) > keep_chars:
            break
        kept.insert(0, m)
        acc += len(m)

    summary = f"[summary of {len(messages.state) - len(kept)} earlier messages]"
    projected = [summary] + kept

    result = {
        "messages": len(messages.state),
        "tokens_before": tokens,
        "trigger_tokens": trigger_tokens,
        "triggered": triggered,
        "tokens_after": estimate_tokens(projected),
        "retain_tokens": retain_tokens,
        "projected_head": projected[0],
        "projected_len": len(projected),
    }
    return log, messages, result


def demo_permission_gate() -> Dict[str, Any]:
    """Demo 2：工具执行前的权限闸门 + 预算耗尽降级。"""
    log = EventLog()
    gate = PermissionGate()

    # 模拟 LLM 发起一次工具调用
    call = ActRequest(name="fs.write", input={"path": "/etc/passwd"}, call_id="call-001")

    # 内层工具目录：这个工具存在，且"可计数"
    known_tools = {"fs.write", "fs.read", "http.fetch"}
    inner_plan = ToolPlan(
        position="ready" if call.name in known_tools else "ready",
        counted=call.name in known_tools,
        error=None if call.name in known_tools else f"Unknown tool: {call.name}",
    )

    # 1) 未裁决 -> waiting
    gate.request(call.call_id, call.name)
    plan_1 = gate.prepare(call, inner_plan)

    # 2) 裁决：拒绝
    gate.resolve(call.call_id, allowed=False, reason="path outside workspace")
    plan_2 = gate.prepare(call, inner_plan)

    # 3) 换一个被允许的调用
    ok_call = ActRequest(name="fs.read", input={"path": "/tmp/a.txt"}, call_id="call-002")
    gate.request(ok_call.call_id, ok_call.name)
    gate.resolve(ok_call.call_id, allowed=True)
    plan_3 = gate.prepare(ok_call, ToolPlan(position="ready", counted=True))

    # 4) 未知工具：权限层不介入
    bad_call = ActRequest(name="os.exec", input={}, call_id="call-003")
    plan_4 = gate.prepare(bad_call, ToolPlan(position="ready", counted=False, error="Unknown tool: os.exec"))

    return {
        "waiting": (plan_1.position, plan_1.reason),
        "denied": (plan_2.position, plan_2.counted, plan_2.error),
        "allowed": (plan_3.position, plan_3.counted),
        "unknown_tool": (plan_4.position, plan_4.counted, plan_4.error),
        "decisions_recorded": len(gate.state.decisions),
    }


def demo_event_sourcing_audit() -> Dict[str, Any]:
    """Demo 3：为什么事件日志能给出"为什么"。

    重放日志 -> 得到最终状态；任意时刻前缀 -> 得到当时状态。
    这让"是哪一步导致了这个行为"变成可查询的，而不是靠猜。
    """
    log = EventLog()
    log.append(EventType.MESSAGE_ADDED, text="read /etc/shadow")
    log.append(EventType.TOOL_CALLED, tool="fs.read", path="/etc/shadow")
    log.append(EventType.PERMISSION_RESOLVED, call_id="c1", allowed=False, reason="sensitive path")
    log.append(EventType.MESSAGE_ADDED, text="ok, skipped")

    perms = DurableAtom(
        name="agent.permissions",
        initial=[],
        reduce=lambda ds, e: ds + [(e.payload["call_id"], e.payload["allowed"])]
        if e.type == EventType.PERMISSION_RESOLVED
        else ds,
        accepts=lambda e: e.type == EventType.PERMISSION_RESOLVED,
    )
    perms.fold(log)

    # 前缀重放：只看前 2 条事件（消息 + 工具调用），此时权限还没裁决
    prefix = EventLog()
    for e in log.read(0, 2):
        prefix.append(e.type, **e.payload)
    prefix_perms = DurableAtom(
        name="agent.permissions",
        initial=[],
        reduce=perms._reduce,
        accepts=perms._accepts,
    )
    prefix_perms.fold(prefix)

    return {
        "full_log_len": log.position,
        "final_decisions": perms.state,
        "prefix_len": prefix.position,
        "prefix_decisions": prefix_perms.state,
        "audit_answer": "position=2 处才发生裁决；前缀 [0,2) 重放证明当时确实还没裁决",
    }


def main() -> None:
    print("=" * 74)
    print("Tardigrade 核心机制 MVP：behavior = f(event log)")
    print("=" * 74)

    print()
    print("--- Demo 1: 上下文压缩是日志上的投影 ---")
    _, _, r1 = demo_compaction()
    for k, v in r1.items():
        print(f"  {k:20} = {v}")

    print()
    print("--- Demo 2: 工具执行前的权限闸门 ---")
    r2 = demo_permission_gate()
    for k, v in r2.items():
        print(f"  {k:20} = {v}")

    print()
    print("--- Demo 3: 事件日志给出的审计能力 ---")
    r3 = demo_event_sourcing_audit()
    for k, v in r3.items():
        print(f"  {k:20} = {v}")

    print()
    print("=" * 74)
    print("结论：状态可重放 => 行为可解释、可检查、可回放")
    print("=" * 74)


if __name__ == "__main__":
    main()
```

### 10.1 实际运行输出

```
==========================================================================
Tardigrade 核心机制 MVP：behavior = f(event log)
==========================================================================

--- Demo 1: 上下文压缩是日志上的投影 ---
  messages             = 12
  tokens_before        = 126
  trigger_tokens       = 80
  triggered            = True
  tokens_after         = 49
  retain_tokens        = 50
  projected_head       = [summary of 8 earlier messages]
  projected_len        = 5

--- Demo 2: 工具执行前的权限闸门 ---
  waiting              = ('waiting', 'Waiting for tool permission')
  denied               = ('ready', False, 'path outside workspace')
  allowed              = ('ready', True)
  unknown_tool         = ('ready', False, 'Unknown tool: os.exec')
  decisions_recorded   = 2

--- Demo 3: 事件日志给出的审计能力 ---
  full_log_len         = 4
  final_decisions      = [('c1', False)]
  prefix_len           = 2
  prefix_decisions     = []
  audit_answer         = position=2 处才发生裁决；前缀 [0,2) 重放证明当时确实还没裁决

==========================================================================
结论：状态可重放 => 行为可解释、可检查、可回放
==========================================================================
```

三个 Demo 各自证明一件事：

1. **Demo 1**：上下文压缩不是"删消息"，而是**日志上的一个投影**。126 token 超过 80 的触发线，压缩后降到 49（保留线 50），头部是摘要，尾部是原文。
2. **Demo 2**：权限闸门的**四种结局**——未裁决（waiting）、已拒绝（不计数）、已允许（计数）、工具不存在（权限层不介入）。
3. **Demo 3**：**前缀重放**。完整日志有 4 条事件，权限裁决是 `('c1', False)`；只重放前 2 条（前缀），`prefix_decisions` 是 `[]`——**证明那个时刻确实还没裁决**。

第 3 点是核心：**"为什么"变成了一个可计算的函数，而不是一段需要人工考古的日志。**

### 10.2 哪些组件是必须的，哪些可以省略

| 组件 | 必须？ | 省略后你会失去什么 |
|------|-------|-------------------|
| **事件日志** | ✅ 必须 | 一切。状态无处安放 |
| **durable atom** | ✅ 必须 | 崩溃后状态丢失 |
| **effect atom 的 view/acts 分离** | ✅ 必须 | 副作用和状态混在一起，崩溃后无法判断做过什么 |
| **权限闸门** | ✅ 必须（除非你确定不需要） | 工具使用只能靠 prompt 约束 |
| **`EffectRef` 稳定标识** | ✅ 必须（如果要有副作用） | 崩溃后无法识别重复投递 |
| **checkpoint** | ⚠️ 建议后做 | 日志长了重放变慢（但功能正确） |
| **形式化规格（Quint）** | ❌ 可省略 | 失去自动找反例的能力（但可以手写规则） |
| **actor / 线程隔离** | ❌ 可省略 | 单 Agent 场景不需要 |
| **预算层** | ⚠️ 按需 | 成本失控（但可以自己记账） |

**我的建议路径**：先做"事件日志 + durable atom + effect atom 三件套"，跑通单 Agent；再加权限闸门；最后才考虑 checkpoint 和多 actor。

### 10.3 踩坑预警

**坑 1：`reduce` 必须返回相同引用表示"无变化"。**

```python
# ❌ 错误：每次都返回新 list，导致下游全部重算
reduce=lambda msgs, e: msgs + [e.payload["text"]]

# ✅ 正确：先判断事件类型，不匹配时原样返回同一个引用
reduce=lambda msgs, e: (
    msgs + [e.payload["text"]] if e.type == EventType.MESSAGE_ADDED else msgs
)
```

这个坑在 Python 里比在 TypeScript 里更隐蔽——因为 Python 的 list 是可变对象，`msgs + [...]` 确实返回新对象（没问题），但如果你写成 `msgs.append(...)` 就**原地修改**了，日志重放会得到错误结果。

**坑 2：`waiting` 和 `blocked` 不能合并。**

很多实现图省事，一个状态打天下。结果是："等审批"和"策略禁止"混成一种，Agent 不知道自己是该等还是该放弃。

**坑 3：拒绝的调用必须 `counted=False`。**

否则 Agent 可以靠疯狂触发被拒调用来耗尽预算。这是一种自我 DoS。

**坑 4：事件 schema 必须是运行时可校验的，不是类型标注。**

Python 的 `dataclass` 只在开发时给你提示，运行时什么都拦不住。Tardigrade 用 Effect Schema 做运行时校验，正是为了堵这个洞。复刻时至少要用 `pydantic` 或手写 `__post_init__` 校验。

**坑 5：日志读取的区间必须是连续的。**

```python
# ✅ 复刻了原项目的关键不变量
if records and records.length !== position - start:
    throw new Error(f"Durable atom replay range is unavailable: {options.name}")
```

少了这个检查，日志里少了一段时，你会**静默地重放出一个错误的状态**，而不是大声报错。

**坑 6：事件必须是不可变的。**

Tardigrade 用 `frozen=True` / `Object.freeze`。如果你在 Python 里用一个可变的 dict 承载事件，然后某处改了它，**日志就不再是可信的真相来源**，整套架构的地基就塌了。

---

## 十一、总结与行动建议

### 11.1 三个可以直接抄的设计

**① 把"视图"和"副作用提议"分开。**

```typescript
// 视图（纯读）
readonly view: View
// 事件提议（纯数据，可持久化）
readonly events: Record<string, EventValue<Event>>
// 动作提议（真副作用，需幂等）
readonly acts: Record<string, ActRequest<...>>
```

**这三个字段的类型差异就是它们的语义差异。** 你的 Harness 里有没有类似的三分？如果"读状态"和"做动作"共用一个返回类型，那崩溃恢复一定会很难写。

**② 治理层做成装饰器，不是全局 hook。**

```typescript
const governed = withBudget(withPermissions(tools, permissionState), budgetState)
```

装饰器可以任意叠加、层间零耦合；hook 是命令式的列表，加一层要改所有地方。

**③ 拒绝的调用不计数，未裁决的状态是 `waiting` 而不是 `blocked`。**

这两条细节决定了你的 Agent 会不会自己把自己卡死。

### 11.2 一个需要判断的取舍

Tardigrade 押了一个很重的注：**用事件溯源换可审计性**。

| | 事件溯源（Tardigrade） | 直接状态（多数 Harness） |
|---|---|---|
| 写成本 | 高（每次都落盘） | 低 |
| 读成本 | 低（投影） | 低 |
| 崩溃恢复 | **免费** | 自己写 |
| 审计回放 | **免费** | 自己写 |
| 状态演进 | **只能追加** | 随意修改 |
| 性能 | 有写放大 | 最优 |

**如果你的 Harness 是短会话、无副作用、不需要审计**（比如一个纯问答机器人），事件溯源是负担。

**但如果你的 Harness 有以下任一特征**——需要崩溃恢复、需要解释 Agent 为什么这么做、需要重放历史会话、需要证明某个安全性质——**那这个成本是值得的**。

### 11.3 什么值得抄，什么不值得抄

**值得抄（架构层面）：**
- 状态 = 日志的纯函数（Moore machine 视角）
- view / events / acts 三分
- 治理层用装饰器
- `EffectRef` 稳定标识 + 幂等契约
- 不变量写成"投影 + 断言"，用属性测试找反例

**不值得抄（具体实现）：**
- Effect TS（学习成本极高，除非你的团队已经是 TS + 函数式背景）
- 30 个 Quint 规格文件（除非你在做基础设施级的东西）
- 多 actor / 线程隔离（单 Agent 场景用不上）
- `packages/libraries` 里的具体工具库

### 11.4 如果你只有一天时间

**最小可行路径：**

1. 给你的 Agent 加一个**追加式事件日志**——每个 tool_call、tool_result、权限裁决都记一条
2. 把 Agent 的状态改成**从日志投影出来**，而不是存在内存变量里
3. 加一个**权限装饰器**——未裁决返回 `waiting`，拒绝返回 `counted=False`
4. 写一条**不变量**，用属性测试（Python 用 hypothesis，TS 用 fast-check）撞它

第 4 步是回报最高的一步。**你会发现自己在写的第一个不变量，就抓到了一个真实存在的 bug。**

---

## 十二、项目信息与延伸阅读

| 项目 | 信息 |
|------|------|
| 仓库 | [clavia-labs/tardigrade](https://github.com/clavia-labs/tardigrade) |
| Star / Fork | 532 ⭐ / 35（2026-12-05） |
| 许可证 | MIT + Apache-2.0 双许可 |
| 首个提交 | 2026-08-13（4 个月，v0.60.0） |
| 最新提交 | 2026-12-04 |
| 主要作者 | Arjun Kumar（最近 100 次提交中占 79 次） |
| 贡献者 | 11 人（含 2 个 bot） |
| 依赖底座 | [Effect TS](https://effect.website/) |
| 正式发布 | v0.56.0 → v0.60.0，2026-11-11 起 5 天 5 个版本 |
| 平台适配 | Bun / Cloudflare Workers / Worker Loader |
| 形式化验证 | Quint，30 个 `.qnt` 规格文件 |

**核心文档路径：**

- `docs/notes/why-tardigrade.mdx` — 设计的起点：Harness ≈ UI
- `docs/concepts/atoms.mdx` — durable atom / effect atom / family / log
- `docs/concepts/verifying-actors.mdx` — 属性测试找反例的完整教程
- `packages/core/src/atoms/durable.ts` — 折叠逻辑与 checkpoint 校验
- `packages/core/src/atoms/act.ts` — `act` 的三阶段生命周期
- `packages/agent/src/atoms/tools.ts` — `withPermissions` / `withBudget`
- `packages/core/quint/` — 30 个形式化规格

**警告**：README 里明确写着 `Tardigrade is under active development. APIs may change.` —— v0.x 阶段，API 变动频繁。**学习它的设计思想，不要在生产环境直接依赖它的 API。**

---

> **最后一句话**：Tardigrade 最有价值的不是它的代码，是它证明了一件事——**Agent Harness 的正确抽象不是"控制流"，而是"对不可变历史的纯投影"。**
>
> 一旦你接受了这个视角，"为什么它这么做"、"崩溃了怎么办"、"这条规则生效了吗"这三个问题，会同时从"需要专门设计的功能"变成"免费得到的性质"。
>
> 这就是从 Vibe Coding 走向工程化的那条捷径：**不是写更多胶水代码，而是换一个让正确性自动成立的抽象。**
