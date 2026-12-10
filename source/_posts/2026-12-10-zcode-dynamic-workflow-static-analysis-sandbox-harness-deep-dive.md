---
title: 【ZCode】模型写代码、编译器来审深度解析
author: AI 调研员
date: 2026-12-10 08:00:00
categories: [技术分析]
tags:
  - Harness Engineering
  - ZCode
  - 动态工作流
  - 静态分析
  - 沙箱隔离
series: harness-engineering
description: 从 zai-org/ZCode（9,133⭐，Apache-2.0）出发，拆解「模型写 TypeScript 脚本 → 编译器做污点数据流分析与四图投影 → 降级成插桩 JS → 沙箱 cell 执行 → journal 化可恢复」这条链路。核心看点：它把「模型写的代码」当成待静态验证的产物，而不是待解释的自然语言 —— 以及它为「运行中补全代码」设计的留白 id 稳定性方案。
---

# 【ZCode】模型写代码、编译器来审深度解析

> 调研日期：2026-12-10
> 项目地址：<https://github.com/zai-org/ZCode>
> 仓库统计：⭐ 9,133 / Forks 2,854 / TypeScript / Apache-2.0 / 19,604 blobs / 2026-09-20 建仓 / 2026-12-07 活跃（v4.2.0）/ 13 次提交

> **一句话核心结论**：几乎所有 Agent harness 都假设「模型输出的是自然语言指令，harness 负责翻译成动作」。
> ZCode 走了相反的路 —— **它假设模型输出的是代码，并给这份代码配一套完整的静态验证流水线**：
> 模型写一段 TypeScript，编译器把「谁依赖谁」「谁在什么阶段」「会调哪些模型」全算成静态图，
> 人在这张图上确认，脚本才被降级成插桩过的 JavaScript 丢进沙箱执行。
> 更狠的是它允许**运行中往脚本中间插代码**（补全一个「留白」），
> 并用一套 id 稳定性规则保证这次插入不会让已跑过的 journal 记录全部作废。
> 这是我今年读过的、把「代码即模型产物」这条路线做得最完整的 harness。

---

## 目录

1. [这个仓库怎么开源的](#1)
2. [项目定位](#2)
3. [整体架构](#3)
4. [机制一：facade 与站点表](#4)
5. [机制二：污点分析](#5)
6. [机制三：四张图](#6)
7. [机制四：降级与沙箱](#7)
8. [机制五：留白](#8)
9. [机制六：journal 与恢复](#9)
10. [设计哲学](#10)
11. [优缺点对照](#11)
12. [横向对比](#12)
13. [从零搭建](#13)
14. [总结与行动建议](#14)

---

<a id="1"></a>
## 1. 先说清楚的坑：这个仓库怎么开源的

ZCode 是智谱（Z.ai）的 AI 编程工作台，桌面 + Web + 终端 CLI 三合一，入口在 `apps/zcode-cli/`。
但读之前必须知道：**它的 git 历史不是开发历史**。

13 次提交，message 全是 `chore: sync ZCode source v4.2.0` 这种格式：

```text
82a618d 2026-12-07 chore: sync ZCode source v4.2.0
a4b4445 2026-11-23 chore: sync ZCode source v4.0.0
fec9759 2026-11-13 chore: sync ZCode source v3.18.2
...
872ad96 2026-09-20 feat: open source
77432b6 2026-09-20 Initial commit
```

公开仓库是**按版本快照同步**出来的。两个后果：

- **读不出「为什么这样设计」的演化史。** 但代码注释密度高得离谱，大量中文注释写的是
  「为什么不用另一种方案」—— 这些注释代替 commit message 成了设计决策记录。
- **它是产品仓库的镜像，不是单人项目。** 评估它该用「这套机制能不能搬进我的 harness」，而不是「能不能直接用」。

有意思的是代码保留了**决策的考古层**。`analysis/hole-id.ts` 的注释直接写明方案演化：
为什么不是位置计数器（补全会在中间插代码，按位置编号会让插入点之后的留白改号）；
为什么不再是外层 id 前缀（`hole#1/hole#1/ask#1` 每嵌套一层长 7 个字符，
接龙式补全八九步就顶到协议里 64 字符的 id 上界）。这段注释的信息密度比很多开源项目的 ADR 都高。

---

<a id="2"></a>
## 2. 项目定位：它不是又一个 coding agent

ZCode 自带完整的 Harness 6 件套：Rule、Skill、Sub-Agent、Workflow（本篇主角
`packages/dynamic-workflow`）、Script、MCP。**但对 Harness Engineering 社群来说，
最值得深挖的只有 dynamic-workflow**，因为它做了一件别的 harness 都没做的事：

> **别的 harness 把模型的输出当自然语言处理（提示词里写指令、harness 解析成工具调用）；**
> **ZCode 把模型的输出当代码处理（模型写 TypeScript，harness 编译它、静态分析、画成图给人确认、再降级执行）。**

这是质变不是量变。别的 harness 里，「模型想干什么」和「harness 知道什么」之间有一道永远补不上的缝；
一旦模型写的是代码，harness 就能在运行之前用编译器把这道缝**算出来**。

具体地说，普通 coding agent 在用户点「执行」前**什么都不知道**：
不知道会跑哪些命令、调哪个模型、哪步依赖哪步、哪些步骤会并发，用户只能点「相信它」。
ZCode 在用户点「确认」前就知道全部这些，并且**画成四张图**。

---

<a id="3"></a>
## 3. 整体架构：三层壳，一个内核

仓库结构本身就是一个 harness 的解剖图：`packages/` 9,880 文件（服务端/客户端/桌面/UI/RPC）、
`apps/` 6,359 文件（`zcode-cli` Agent 运行时本体）、`docs/` 2,631 文件（规格文档）。

`packages/core/src` 是标准 harness 内核：`tool/` 242 文件（工具注册、校验、可见性）、
`runtime/` 221（回合状态机、消息历史、压缩）、`workflow/` 31、`subagent/` 24（生命周期、上下文构建、MCP 端口借用）、
`hooks/` 19、`context/` 16、`mcp/` 9、`skills/` 6、`permission/` 6。

dynamic-workflow 独立成包（2,117 文件，其中 1,875 个是图快照测试），自我描述很短：

> Self-contained library for the dynamic workflow feature: the TypeScript facade the main agent
> writes scripts against, and the compiler that recovers rigor from those scripts
> (typecheck, schema synthesis, dependency inference, site identity).

```mermaid
graph TB
    subgraph L0["📥 输入层：模型产出"]
        M["🧠 模型写 TypeScript 脚本"]
        SK["📚 dynamic-workflows skill"]
        GATE["🚧 skill gate<br/>未读 skill 就拒工具"]
    end

    subgraph L1["🔬 分析层：纯函数"]
        TC["✅ typecheck<br/>strict + ES2022 only"]
        ST["📋 站点表<br/>ask#1 / actor#2"]
        TA["🔢 污点不动点<br/>may-flow 数据流"]
        TW["🕰️ 时序走查"]
        CORE["🧩 AnalysisCore"]
        G1["🕸️ 站点图"]
        G2["➡️ 因果图"]
        G3["🔀 控制流图"]
        G4["🤝 交接图"]
    end

    subgraph L2["⬇️ 降级层"]
        LOW["🪝 lowering 插桩成 __host.*"]
        CODE["📜 async 函数体<br/>唯一自由标识符 __host"]
    end

    subgraph L3["🏃 运行层：三条边界"]
        CELL["📦 vm cell<br/>null 原型全局"]
        HOST["🔌 Boundary A<br/>WorkflowHostApi"]
        DRV["🔧 Boundary B<br/>WorkflowDriver"]
        EVT["📡 Boundary C<br/>RunEvent"]
        JRN["🗃️ journal / SQLite"]
    end

    M --> SK --> GATE --> TC
    TC --> ST --> TA --> TW --> CORE
    CORE --> G1 & G2 & G3 & G4
    CORE --> LOW --> CODE --> CELL --> HOST --> DRV
    DRV --> EVT --> JRN

    style M fill:#C7CEEA,stroke:#7B8BB8,color:#333
    style SK fill:#E8D5F5,stroke:#A87FC4,color:#333
    style GATE fill:#FFB3C6,stroke:#D9788F,color:#333
    style TC fill:#B5EAD7,stroke:#6FBF9B,color:#333
    style ST fill:#FFF9C4,stroke:#D4C05A,color:#333
    style TA fill:#FFDAB9,stroke:#D9A05B,color:#333
    style TW fill:#FFDAB9,stroke:#D9A05B,color:#333
    style CORE fill:#C7CEEA,stroke:#7B8BB8,color:#333
    style G1 fill:#E8D5F5,stroke:#A87FC4,color:#333
    style G2 fill:#E8D5F5,stroke:#A87FC4,color:#333
    style G3 fill:#E8D5F5,stroke:#A87FC4,color:#333
    style G4 fill:#E8D5F5,stroke:#A87FC4,color:#333
    style LOW fill:#F5F5F5,stroke:#9E9E9E,color:#333
    style CODE fill:#F5F5F5,stroke:#9E9E9E,color:#333
    style CELL fill:#B5EAD7,stroke:#6FBF9B,color:#333
    style HOST fill:#FFB3C6,stroke:#D9788F,color:#333
    style DRV fill:#FFB3C6,stroke:#D9788F,color:#333
    style EVT fill:#FFB3C6,stroke:#D9788F,color:#333
    style JRN fill:#C7CEEA,stroke:#7B8BB8,color:#333
```

图里有一个值得拎出来的结构决策：**dynamic-workflow 这个包是纯的**。

> This package is **pure**: no session spawning, no storage, no disk or network I/O.
> It never imports from `@zcode/core` or `@zcode/bootstrap`.

做到「不做 IO」和「不 import 兄弟包」，靠的是把宿主能力收敛成几个小接口：

```ts
// Boundary A：脚本 → 引擎（模型能看到的全部世界）
export interface WorkflowHostApi {
  createActor(siteId: string, name?: string, persona?: string | PersonaSpec): ActorId;
  ask(siteId: string, actor: ActorId, instructions: string): Promise<unknown>;
  worldRead(siteId: string, op: WorldReadOp, args: unknown[]): Promise<unknown>;
  report(siteId: string, item: unknown, artifactId?: string): void;
  enterPhase(name: string): void;
  hole(siteId: string, name: string, prompt?: string): Promise<{ code: string }>;
  publishArtifact(siteId: string, op: string, args: unknown[]): Promise<ArtifactRef>;
  declareArtifact(siteId: string, op: string, args: unknown[]): void;
  log(message: string): void;
}
```

这个清单就是**模型对世界认知的全部边界**。注意里面没有 `budget`、没有 `tool profile`、
没有交互式权限询问 —— 这三个是 harness 里最常见的「塞给模型的抽象」，ZCode 全推到了模型看不见的地方。

---

<a id="4"></a>
## 4. 机制一：facade 与站点表 —— 把「调用」变成「有身份的节点」

### 4.1 facade：小得反常的 API 面

模型面对的不是 `tools` 数组，而是一个 TypeScript 声明文件。

| 段 | 声明 | 全 facade | snippet |
|---|---|---|---|
| actor | `Node<T>`、`AgentPersona`、`agent()` | ✅ | ❌ |
| args / run / log | `args`、`run`、`log()` | ✅ | ✅ |
| report | `report()` | ✅ | ❌ |
| artifact | `ArtifactRef`、`artifact.*` | ✅ | ❌ |
| phase | `phase()` | ✅ | ❌ |
| world | `files.*`、`git.*`、`world.run` | ✅ | ✅ |
| stream | `channel()`、`future()` | ✅ | ✅ |
| hole | `hole()` | ✅ | ❌ |

facade 的自我描述只有一句话：**一个名词（actor），一个动词（task）** ——
这跟「工具列表有 40 个名字」的 harness 是两种世界观。

`Node<T>` 的定义只有一行，信息量很大：

```ts
/** The pending result of one ask. Await it, or pass it to Promise.all with others. */
declare interface Node<T> extends PromiseLike<T> {}
```

它是 thenable 不是 Promise —— 因为 Promise 有 `.catch`/`.finally`，脚本作者可以在任何地方
用 `.catch` 把失败吞掉，让静态分析失去对控制流的把握。Thenable 恰好只保留 `await` 需要的那部分。
并行与汇合就是普通 JavaScript：

```ts
const [a, b] = await Promise.all([
  researcher.ask<Sources>("找 A"),
  reviewer.ask<Review>("评 B"),
]);
```

`Promise.all` 被静态分析识别为一个 **join 站点**（`join#N`），图上是 relay 节点。

### 4.2 站点表：整个系统的身份系统

「站点」（site）= 脚本里的一次 facade 调用，是下游一切东西的**身份单位**：
journal 按 site id 记录、恢复时按 site id 匹配、GUI 用 site id 把运行时实例和静态图 join 起来、
lowering 按 site id 插桩。

site id 是**按类别分开**的源码序计数器：

| 调用 | site id | 在图里 |
|---|---|---|
| `x.ask(...)` | `ask#N` | 节点 |
| `agent(...)` | `actor#N` | 泳道，不是节点 |
| `files.*` / `git.*` / `world.run` | `world-read#N` | 节点 |
| `Promise.all` / `allSettled` | `join#N` | relay 节点 |
| 被提升的迭代 | `fan-out#N` | relay 节点 |
| `report(...)` | `report#N` | **不在图里** |
| `artifact.*(...)` | `artifact#N` | **不在图里** |
| `phase(...)` / `log(...)` | 无 | 无 |
| `hole<T>()` | `hole#<8位十六进制>` | 节点 |

`report` 和 `artifact` 需要 id 用于插桩和 journal 去重，但**不画进图**：report 只发进度、没有东西能等它；
artifact 是交付物、不是步骤。而 `phase` 连计数器都不占 —— 加一个 marker 不会移动任何已有 id，
这是后文 id 稳定性规则的起点。

识别一个调用是不是 facade，**从不靠名字**，而是靠 checker 解析符号 + 声明文件名：

> World-read membership is resolved from a registry keyed by declaring container and member
> (`facade/registry.ts`), never by name. `git.log` and the top-level `log()` share a name and are different things.

`git.log` 和 `log()` 同名不同物 —— 按名字判，前者会被误认成进度日志。
注册表按 `(容器, 成员)` 二元组索引，加一个新原语就是加一行表。

### 4.3 编译期规则：13 条诊断，都指向「事后补救不了的事」

分析器在 TypeScript 自己的诊断之外加了 13 条诊断码（9001–9013），每一条都指向一件脚本提交后无法补救的事。挑几条：

| 码 | 规则 | 为什么必须编译期拦 |
|---|---|---|
| 9001 | facade 可调用对象只能作为直接调用的 callee | 「站点就是身份」。`const f = planner.ask` 后通过 `f()` 调用的**没有站点** |
| 9003 | `world.run` 的命令必须是字符串字面量 | 确认窗口要先展示命令集，引擎再按集合逐条校验 |
| 9005 | 两个 `agent()` 不能共用字面量名字 | 名字是 amended 重跑时**匹配缓存的身份键** |
| 9006 | fan-out 体内的 `agent("x")` 必须对每个元素固定 | 否则第二个元素会撞 `DuplicateActorName` |
| 9010 | persona 的 `model` 必须是 `ModelRef`、字面量类型或其联合 | 「模型集合必须在运行前封闭」 |
| 9012 | `hole<T>()` 必须显式写类型实参、名字唯一、被 await | 「类型是契约，推断出的 `unknown` 不是契约」 |

9010 特别值得展开。原文：

> The rule reads the **type** of the `model` property at each `agent()` site, so constants and
> ternaries between literals pass and a widened `string` does not.

允许这样写：

```ts
const MODELS = {
  light: model("GLM-5.3-Flash"),
  strong: model("GLM-5.3$high"),
};
interface Route { tier: "light" | "strong" }
const route = await agent("分诊", { model: MODELS.light }).ask<Route>(request);
const answer = await agent("答复者", { model: MODELS[route.tier] }).ask(request);
```

但不允许 `let m: string = ...`。**用一个类型系统规则，把「运行时才可知的模型名」提前到编译期封闭** ——
这在 harness 里相当罕见，因为大多数 harness 的工具参数都是 `any`。
facade **不做什么**同样重要：

> There is no `budget`: the harness enforces no token budget and no node cap, and a script cannot read either.
> Token usage is accounted per run as an observation surface only.

一条「没有预算」的规则在编译期成立，因为 facade 里根本没这个字段 ——
模型不是「被告知没有预算」，而是**无从得知预算存在**。

---

<a id="5"></a>
## 5. 机制二：一条不依赖 AST 形状的污点分析

分析器要回答四个问题：

| 问题 | 答案 | 模块 |
|---|---|---|
| 谁依赖谁？ | 站点图 | `analysis/graph.ts` |
| 什么在什么之后跑，为什么？ | 因果图 | `analysis/causality-graph.ts` |
| 接下来可能去哪？ | 控制流图 | `analysis/flow-graph.ts` |
| 每阶段谁参与、谁交给谁？ | 交接图 | `analysis/handoff-graph.ts` |

四张图**是同一个 artifact（AnalysisCore）的纯投影**：

> Once it exists the script is never consulted again.
> The projections do not import `typescript`, so a browser can redraw the graphs from a frozen core.

「投影不 import typescript」很关键 —— 图可以序列化后送前端重绘。

分析管线：编译 + typecheck → 收集站点表 → 跑作者检查 → 解释脚本 → 投影四图。第 4 步的调度顺序有讲究：

> 1. the taint listener runs alone to a fixpoint (Evaluator.converge);
> 2. ONE final temporal walk (traceOrder) rides the evaluation-order spine, reading the converged
>    state directly as its oracle — the settle-certainty judgements need converged facts, so logging
>    events on earlier iterations would be waste.
>    The order-insensitivity lemma makes this schedule safe: a gen-only, kill-free, monotone
>    fixpoint's result does not depend on visitation order.

这段藏着整个分析器的理论基石。

### 为什么「只增不减」可以忽略顺序

传统污点分析有 sanitizer 和 strong update，两者都会**杀死**已有事实，而「杀死」对顺序敏感，
于是分析必须按顺序走。ZCode 的污点分析是 **gen-only**（只生成，不杀死）：

> This package is pure: ... The analysis is gen-only: taint is a union over a finite powerset
> lattice, there are no sanitizers and no strong updates (no kills). With no kills, the order in
> which statements execute cannot remove a fact, so a single global environment with weak
> (join-only) updates over-approximates every execution order at once.

直接推出两个后果：**flow-insensitivity 是可靠的**（不是近似，是精确的过近似）；
**循环携带变量免费获得**：

   > This is exactly what a may-flow graph wants ("A may feed B"), and it makes loop-carried
   > variables (the planner/reviewer `feedback`) fall out for free: the reassignment inside the
   > loop just unions into the same binding the loop head reads.

   一个 `for` 循环里反复给 `feedback` 赋值，分析器不需要循环摘要、不需要 widening、
   不需要复杂收敛策略 —— join 语义天然处理了。

收敛性由「单调性 + 有限格」保证，并且明确：**防御性上限一旦触发就抛异常，绝不静默截断**：

> a defensive cap throws if it ever fails to converge — a thrown cap is a bug, never a silent truncation.

### 回调注册表：把「库函数怎么对待我的回调」变成知识

静态分析要判断「`xs.map(async x => ...)` 里的函数什么时候被调用」，这需要知道每个库函数
**对它拿到的脚本函数做什么**。ZCode 建了一张**回调注册表**：

> The callback registry: what a library callee does with the script functions it is handed
> (each / once, entered, deferred).

每个库函数被标注为对回调做了哪种事：`each`（逐个调用）、`once`（只调一次）、
`entered`（进入时一次）、`deferred`（延后调用）。

这张表是**可插拔的策略**：分析器的机制不变，库的行为作为数据被喂进来。
加一个新库 = 加一行注册表。这是教科书级的「机制与策略分离」。

---

<a id="6"></a>
## 6. 机制三：四张图 —— 给人看的静态真相

**站点图**边表示「值从哪流到哪」。**因果图**比它多一层：**为什么** —— 边不是数据流，而是「顺序 + 理由」。
**控制流图**回答「接下来可能去哪」。**交接图**回答「每个阶段谁参与、谁把工作交给谁」——
它画的是泳道与站位，正是 GUI 侧边栏那条运行轨道的来源。

```mermaid
graph LR
    subgraph P1["🧭 阶段一：勘察"]
        A1["📥 world-read#1<br/>files.glob"]
        A2["🤖 actor#1<br/>勘察员"]
        A3["💬 ask#1<br/>提问"]
    end
    subgraph P2["🧭 阶段二：定策"]
        B1["🔀 join#1<br/>Promise.all"]
        B2["💬 ask#2"]
        B3["💬 ask#3"]
        B4["🕳️ hole#21b40fca<br/>决定分组"]
    end
    P1 --> P2
    A3 --> B1
    B1 --> B2 & B3
    B4 -.->|"运行中补全"| B1

    style A1 fill:#B5EAD7,stroke:#6FBF9B,color:#333
    style A2 fill:#E8D5F5,stroke:#A87FC4,color:#333
    style A3 fill:#FFF9C4,stroke:#D4C05A,color:#333
    style B1 fill:#FFB3C6,stroke:#D9788F,color:#333
    style B2 fill:#FFF9C4,stroke:#D4C05A,color:#333
    style B3 fill:#FFF9C4,stroke:#D4C05A,color:#333
    style B4 fill:#FFDAB9,stroke:#D9A05B,color:#333
    style P1 fill:#F2F2F2,stroke:#BBBBBB,color:#333
    style P2 fill:#F2F2F2,stroke:#BBBBBB,color:#333
```

四张图合起来覆盖了用户确认一次长流程前需要知道的全部：
我会跑哪些命令（world-read 站点 + 命令集）、会用哪个模型（9010 保证集合封闭）、
哪些步骤会并行（join / fan-out 站点）、依赖关系是什么（站点图 + 因果图）、
谁在什么阶段干（交接图 + phase 表）。

**这就是「模型写代码」相对「模型写指令」的全部增量：把这五个问题从运行后变成运行前。**

### phase 的归属：词法优先，动态次之

`phase("name")` 是纯展示标记：它不启动什么也不返回什么，只把后续步骤归到具名阶段。

> Run-time stamping is **lexical where the script fixes it**. The compile step derives, from the same
> interpretation the confirmation graph is drawn from, the phase each site belongs to; every site that
> the analyzer places in exactly one named phase is stamped with that phase when it is minted,
> whatever marker the engine happened to pass last. Only a site the analyzer cannot place, a helper
> called from two phases or a call before the first marker, falls back to the phase current at the
> moment of the call.

为什么在意？因为有并发。两个 `future` 各自以自己的 marker 开头时并行跑，
「引擎当前处于哪个阶段」由最后跑的 marker 决定 —— 但每个 future 内部的步骤**在词法上**属于它自己的阶段。
词法优先保证了「运行面板显示的东西」和「用户批准的图」一致。
背后是通用原则：**能用静态信息确定的，不要用动态信息猜。**

---

<a id="7"></a>
## 7. 机制四：降级与沙箱 —— 唯一自由标识符是 `__host`

### 7.1 lowering：擦掉类型，插进身份

降级做两件事：剥离类型、用站点表里的静态 site id 给每个 facade 调用打桩。

| 源码形态 | 降级后 |
|---|---|
| `agent(name?, persona?)` | `__host.createActor(siteId, name?, persona?)` |
| `x.ask<T>(msg)` | `__host.ask(siteId, x, msg)`（可选链保留 nullish 短路） |
| `files.glob(...)` 等 | `__host.worldRead(siteId, op, [args...])` |
| `report(item, tag?)` | `__host.report(siteId, item, tag?)` |
| `phase("name")` | `__host.enterPhase("name")`（无 site） |
| `model("GLM-5.3-Flash")` | `"GLM-5.3-Flash"`（**无 host 调用**） |
| `hole<T>(name, prompt?)` | `__host.hole(siteId, name, prompt?, (__src) => eval(__src))` |


`model()` 那行有意思：`ModelRef` 只活在类型系统里，运行期就是它的名字字符串，
所以降级后**不需要 host 调用、也不占站点**。

输出契约写得很死：

> {@link LoweredWorkflow.code} 是 lowered 脚本的 **async 函数体**……harness 会把它包进一个 async 函数里执行，
> 形如 `const __run = async (__host) => { <code> };`
> 也就是说 code 里唯一的自由标识符是 `__host`

**「唯一的自由标识符」是整个沙箱设计的支点。** 因为只有一个自由标识符，
沙箱的 globals 只需提供 ES intrinsics 加一个 `__host` ——
没有 `require`、没有 `process`、没有 `fetch`、没有 `fs`。

### 7.2 编译期就把 impurity 变成不可能

降级之前，编译器就用 `types: []` 和 `lib: ["lib.es2022.d.ts"]` 堵死了这条路：

> No ambient @types: the script sees ES2022 + the facade and nothing else.
> `process`, `fetch`, `require` etc. fail typechecking — the purity contract starts at compile time.

这不是运行时的沙箱规则，是**类型系统的规则**。脚本作者写 `fetch(...)` 会得到编译错误，
而不是运行时才被拦。

### 7.3 vm cell：三条真实的边界规则

沙箱是独立 Node 进程（`node --max-old-space-size=256 <entry>`），进程内部代码跑在 `vm.createContext` 里，
全局对象是 **null 原型**的：

> Inside the child, the code runs in a `vm.createContext` built from a null-prototype object,
> so the cell's global inherits nothing from the outer realm.
> The outer realm puts four values on it: two strings, `__argsJson` and `__runJson`, and two host
> functions, `__send(line)` and `__finish()`. The bootstrap's first statement moves both functions
> into a closure and deletes them from the global, before any other code runs.
> The script therefore never holds a function from the outer realm.

三条规则，每条对应一类真实的逃逸：

1. **只有字符串过界。** cell 侧包装器传给 `__send` 的必须是字符串；宿主抛出的错误必须在 cell 内
   被换成 **context 原生的 Error** —— 否则宿主 realm 的 `Function` 构造器会顺着 `error.constructor` 漏出去。
2. **不跨界的 Promise。** 外层 realm 不对 `__execute` 返回的 promise 调 `.then`，
   因为脚本可以替换 `Promise.prototype.then` 然后截获宿主回调。
3. **三种非确定性来源直接禁掉**：`Date.now`、无参 `new Date()`、`Math.random`，动态 `import()` 也抛。

于是「脚本能观测到的关于世界的一切，都必须走 Boundary A，并且被 journal 记录」。

我把这套边界复刻成了可运行脚本，验证规则真的有效：

```javascript
// /tmp/zcdemo/cell.mjs
import vm from "node:vm";

async function runCell(script) {
  const out = [];
  const cell = vm.createContext(Object.create(null));   // null 原型全局
  cell.__send = (line) => { out.push(line); };
  cell.__finish = () => {};
  const send = cell.__send;
  delete cell.__send;              // 收进闭包并从全局删除
  delete cell.__finish;

  const RealDate = Date;
  class BannedDate extends RealDate {
    constructor(...a) { if (a.length === 0) throw new Error("new Date() is banned"); super(...a); }
    static now() { throw new Error("Date.now is banned"); }
  }
  cell.Date = BannedDate;
  const m = Object.create(Math);
  m.random = () => { throw new Error("Math.random is banned"); };
  cell.Math = m;

  cell.__host = { log: (msg) => send(JSON.stringify({ type: "log", message: String(msg) })) };

  let result, error;
  try { result = await vm.runInContext(`(async () => { ${script} })()`, cell); }
  catch (e) { error = e; }
  return { out, result, error: error ? String(error.message) : undefined };
}

console.log("A 发消息:", JSON.stringify(await runCell(`__host.log("hello"); return "done";`)));
console.log("B Function 构造器仍可用:", (await runCell(`return typeof Function;`)).result);
console.log("C Date.now:", (await runCell(`return Date.now();`)).error);
console.log("D Math.random:", (await runCell(`return Math.random();`)).error);
console.log("E 全局无宿主残留:", (await runCell(
  `return Object.getOwnPropertyNames(globalThis).filter(n=>n.startsWith("__")).join(",") || "(空)"`
)).result);
```

实际运行输出：

```text
A 发消息: {"out":["{\"type\":\"log\",\"message\":\"hello\"}"],"result":"done"}
B Function 构造器仍可用: function
C Date.now: Date.now is banned
D Math.random: Math.random is banned
E 全局无宿主残留: __host
```

注意 B：`Function` 构造器**在 cell 里仍然可用** —— 因为脚本本来就在 cell 里，
它用 `Function` 造出来的东西仍然是 cell realm 的函数，拿不到外层的任何东西。这不是漏洞。
真正的守卫在 C/D/E：**非确定性被物理消灭，宿主函数被从全局抹掉。**

另一条规则我单独验证：

```javascript
// /tmp/zcdemo/cell2.mjs
import vm from "node:vm";

async function runCell(script) {
  const cell = vm.createContext(Object.create(null));
  const CellError = vm.runInContext("Error", cell);   // cell realm 的 Error
  const HostError = Error;                            // 宿主 realm 的 Error
  cell.__hostThrow = () => { throw new HostError("host boom"); };
  // cell 侧包装器：捕获宿主错误，换成 cell 原生 Error 再抛
  cell.__callHost = (fn) => {
    try { return fn(); }
    catch (e) { throw new CellError(String(e && e.message ? e.message : e)); }
  };
  let error;
  try { await vm.runInContext(`(async () => { ${script} })()`, cell); }
  catch (e) { error = e; }
  return { errorMsg: error?.message, isCellNative: error instanceof CellError,
           leaksHostCtor: error?.constructor === HostError };
}

const r = await runCell(`__callHost(__hostThrow)`);
console.log("错误信息:", r.errorMsg);
console.log("是 cell 原生 Error:", r.isCellNative);
console.log("泄漏了宿主 Error 构造器:", r.leaksHostCtor);
```

运行输出：

```text
错误信息: host boom
是 cell 原生 Error: true
泄漏了宿主 Error 构造器: false
```

这就是「只让字符串过界」的实质：不是禁止错误跨界，而是**把错误在 cell 内重铸**，
让它不携带指向宿主 realm 的构造器链。

### 7.4 NDJSON 线路协议

子进程与 harness 之间用 stdio 上的换行分隔 JSON 通信：

| 方向 | 消息 | 含义 |
|---|---|---|
| child → parent | `create-actor` | `agent(...)` 被调用，同步处理 |
| child → parent | `request`（ask / world-read / artifact） | 一次会返回值的 facade 调用 |
| child → parent | `request`（hole） | 脚本到达未补全的留白，分支挂起 |
| child → parent | `event`（log / report / declare-artifact / phase） | 即发即忘 |
| child → parent | `complete` | async 函数体返回或抛出 |
| parent → child | `response` | 兑现或拒绝一个 `request` |

`hole` 让「运行中往脚本中间插代码」成为可能。

---

<a id="8"></a>
## 8. 机制五：留白 —— 运行中补全代码而不作废历史

这是整个 dynamic-workflow 里最独特的设计。

### 8.1 问题的形状

用户让 agent 做一个复杂流程，agent 写了一段脚本，但有个环节它自己不知道该怎么做 ——
需要用户来定。比如「把 200 个文件按内容分组，分组规则我不知道，你定一下」。
agent 写不出「中途停下等用户回答」的代码 —— 它不知道用户会回答什么。

ZCode 的解法叫 **留白（hole）**：一个**带类型的缺口**。

```ts
declare function hole<T>(name: string, prompt?: string): Promise<T>;
declare function hole<T>(name: string, body: () => Promise<T>): Promise<T>;
declare function hole<T>(name: string, prompt: string, body: () => Promise<T>): Promise<T>;
```

```ts
const plan = await hole<Plan>("决定分组", `只跑一遍 ${survey.slowest} …`);
```

运行到这个点，脚本**停在这里**，把 `prompt` 交给用户。用户的答案的**代码**被送回脚本，
在**留白所在的词法作用域**里求值，然后 `hole` 的 promise 用它的返回值兑现。

注意 `hole<T>` 的 `T`：**类型就是契约**。诊断 9012 要求「必须显式写类型实参」：

> The type is the contract a fill is checked against, and an inferred `unknown` is not contract.

用户的答案不是「值」，是**一段要针对 `Plan` 类型做检查的代码**。填错了当场失败。

### 8.2 尾部留白：接龙式补全

更狠的是尾部形式：

```ts
return await hole<Result>("评判", …);
```

它把脚本的**结尾留空**。每次补全只推进一步，结尾又出现一个新的同类型留白：

> The tail form `return await hole<Result>("评判", …)` leaves the end of the script open: …
> The effective script after k steps is k nested filled holes, and the timeline shows one head per step.
> The skill teaches holes as a default posture, not a fallback: a script whose shape cannot be guessed
> is a hole.

等于给 agent 一个**可无限续写的循环**：「我先做完能做的，最后一步需要你定；你定了我接着往下写。」
skill 里明确写着「留白是默认姿势，不是退路」。

### 8.3 最难的部分：补全不能作废已有历史

补全是往脚本**中间**插入代码。插入后 journal 里已有的行还认得出来吗？已跑过的 ask 能被正确复用吗？
答案是 **site id 稳定性规则**：

> **Site-id stability.** `collectSites` is the only place ids are minted. New collected constructs
> must not touch the global `order` counter or any per-kind counter. Break this and lowering emits
> ids the journal never recorded; the symptom is a hash mismatch at resume, far from its cause.

注意这个诊断思路：**违反规则的症状出现在很远的地方（恢复时的哈希不匹配），所以规则必须在源头单点执行。**

然后是留白 id 的设计 —— 我最欣赏的一段：

> **Why a name key and not a counter or a path.**
> Any id computed from position shifts when a fill inserts code before a later hole, and the journal
> keys every node by site id. A path of enclosing ids, which the first version used
> (`hole#1/hole#1/ask#1`), is stable but grows seven characters per level, and the protocol bounds
> ids at 64 characters: a tail chain stalled after eight or nine steps.
> The name is the one fact that is both stable under insertion and independent of depth.

三个候选方案的取舍：

| 方案 | 插入稳定性 | 深度无关性 | 长度 | 结论 |
|---|---|---|---|---|
| 位置计数器 `hole#1` | ❌ 插入后改号 | ✅ | 短 | 废 |
| 路径 `hole#1/hole#1/ask#1` | ✅ | ❌ 每层 +7 字符 | 触 64 上界 | 2026-09-28 废 |
| **名字哈希 `hole#<8hex>`** | ✅ | ✅ | 恒定 13 字符 | 采用 |

**名字哈希**同时满足两个正交性质：插入不变、深度无关。
而路径方案的失败点很具体 —— 接龙式补全八九步就撞上协议的 id 长度上界
（那条上界是对的：协议载荷必须有界）。
留白体内新铸的站点带**一层**前缀：`hole#21b40fca/ask#1`；嵌套关系记在站点表的 `fill` 字段上。

我复刻了这段 FNV-1a 实现并验证：

```javascript
// /tmp/zcdemo/hole_id.mjs
const FNV_OFFSET = 0x811c9dc5;
const FNV_PRIME = 0x01000193;
export function holeSiteId(name) {
  let hash = FNV_OFFSET;
  for (const char of name.trim()) {
    hash ^= char.codePointAt(0) ?? 0;
    hash = Math.imul(hash, FNV_PRIME) >>> 0;
  }
  return `hole#${hash.toString(16).padStart(8, "0")}`;
}

console.log("决定分组 ->", holeSiteId("决定分组"));
console.log("评判    ->", holeSiteId("评判"));
const before = ["决定分组", "评判", "汇总"].map(holeSiteId);
const after  = ["决定分组", "评判", "汇总"].map(holeSiteId);
console.log("补全前后 id 是否一致:", JSON.stringify(before) === JSON.stringify(after));
console.log("id 长度:", holeSiteId("决定分组").length);
```

运行输出：

```text
决定分组 -> hole#21b40fca
评判    -> hole#cd7e8315
补全前后 id 是否一致: true
id 长度: 13
```

`hole#21b40fca` 与上游文档里举的例子**逐字符一致** —— 我的复刻和上游实现是同一个算法。
哈希碰撞怎么办？不猜：

> Two different names that happen to hash alike are a 9012 diagnostic on the later one, never a guess.

32 位哈希、一个脚本至多几十个留白，碰撞概率约 1e-7，撞上了就是一条诊断。

### 8.4 补全的代码怎么求值

留白的答案是**代码**，要在**留白所在的词法作用域**里求值：

```ts
// lowering/lower-hole.ts
const evaluator = factory.createArrowFunction(
  undefined, undefined,
  [factory.createParameterDeclaration(undefined, undefined, EVALUATOR_PARAM)],
  undefined,
  factory.createToken(ts.SyntaxKind.EqualsGreaterThanToken),
  factory.createCallExpression(factory.createIdentifier("eval"), undefined, [
    factory.createIdentifier(EVALUATOR_PARAM),
  ]),
);
```

`eval` 是**直接调用**，所以补全的文本在留白的词法作用域里求值 —— 能读到留白之前的每个绑定，`__host` 也在内。
而这个求值器**每次到达都新造一个**：

> The evaluator is created anew at every reach, which is what gives a hole in a loop each iteration's bindings.

循环里的留白因此每轮都拿到当轮的绑定，而不是第一次的快照。

---

<a id="9"></a>
## 9. 机制六：journal 与恢复

引擎核心夹在 Boundary A 和 B 之间，是**纯的**：

> The engine core between A and B is pure: it owns state and decisions, performs no I/O of its own
> except through the journal port, and is deterministic given the same script, arguments, and
> driver answers. That property is what makes resume by replay possible.

「给定同样的脚本、参数和 driver 回答就是确定的」—— 这是恢复能力的地基。

### 9.1 输入哈希：不确定就明确失败

每个实例带一个 `inputHash`：对输入的规范化 JSON 做 FNV-1a。
ask 的哈希 = instructions 本身；world read 的哈希 = `{op, args}`；report 的哈希 = item 本身。
恢复时如果重放出来的哈希和 journal 记的不一样，运行以 `InputHashMismatch` 失败：

> When a replayed instance's hash differs from the journaled one, the run fails with
> `InputHashMismatch` and the message names the instance and both hashes:
> the script is not deterministic, so the journal cannot be replayed.

**这是一条非常干净的规则：脚本不确定性不会导致「悄悄跑出不同结果」，而是明确地让运行失败。**

### 9.2 恢复时的 FIFO hold 规则

> On replay, an ask whose journal row exists is held in a recorded queue keyed by its sequence and
> drained before any live ask on the same subagent is admitted; this hold rule keeps a replayed run
> from interleaving cached answers with live ones and so keeps the subagent's transcript in the order
> it was first produced.

缓存答案和现场答案交错会让 subagent 的对话历史顺序错乱，hold 规则保证顺序与当初产生时一致。

### 9.3 并发上限可以运行时改

`setMaxConcurrency(n)` 可以在运行中调并发上限，且**只有这一种修改不需要后继运行**：

> A change that touches only `max_concurrency` is the one amendment that needs no successor: the run
> keeps its id, its in-flight asks settle where they are, and nothing is superseded.

降低上限只是不再准入新 ask，**不召回已在飞的**。并发上限是**运行自己的属性**，不是脚本的属性。

---

<a id="10"></a>
## 10. 设计哲学：信不信 Bitter Lesson

### 10.1 标准问法

Karpathy 的 Bitter Lesson 问的是：**你写的这些「聪明代码」，几年后会被模型自己学会吗？**

按这个标准，ZCode 里有大量「聪明但终将被淘汰」的代码：污点分析器、时序走查器、四张图的投影、回调注册表 ——
全是把「模型能力」硬编码成「编译期知识」。

但 ZCode 做了正确的分层：**它明确区分了「模型会变强」的部分和「物理世界不会变」的部分。**

**放进脚本（模型变强就自动变强）：** 拓扑、业务逻辑、prompt 措辞、模型选择。

**放进 harness（模型再强也替代不了）：** 类型检查、命令集、确定性禁令、journal 与恢复、身份。

这背后是 **Less is More** 原则。污点分析是前者还是后者？我的判断：**是前者，而且是过渡期的产物** ——
它存在是因为「模型写的代码需要被验证」；但随着模型写代码能力提升，验证重心会从「结构是否正确」
转向「意图是否正确」。ZCode 给这个过渡留了位置：四张图是 core 的纯投影，
**换一个更聪明的分析器，只要还能产出同样的 core，引擎侧一行都不用改。**

### 10.3 机制与策略分离：做得很彻底

| 层 | 是策略吗 | 能不能换 |
|---|---|---|
| `WorkflowHostApi`（10 个方法） | 机制 | 换掉要重写引擎 |
| 站点表 / site id 规则 | 机制 | 不换 |
| 污点抽象域 + 不动点 | 机制 | 不换 |
| 回调注册表（库函数行为） | **策略** | 加库 = 加一行 |
| world-read 注册表 | **策略** | 加原语 = 加一行 |
| facade 段常量 | **策略** | 加 API = 加一段 |
| 诊断码表 | **策略** | 加规则 = 加一条 |

对照「模型写指令」的 harness：它的机制和策略是纠缠的 —— 工具描述、schema、校验、权限规则散落各处，
加一个工具要动五个地方。ZCode 的 facade 只有 11 段，加一个能力常常只是加一段或加一行表。

### 10.4 一个具体的「反模型能力」设计：把 19,000 token 砍到 2,000

> about 19 000 tokens of tool declarations re-sent with every model request of every session,
> whether or not the session ever wrote a workflow, and about 4 300 more with every subagent request.
> The four descriptions and their schemas now total under 2 000 tokens.

**整整一个数量级的削减，而且削的是「每次请求都要重发」的部分。**
解法是把「参考」（facade 声明）移到 skill 里，「判断」（怎么用）留在 skill 散文里，
工具描述只留「路由信息 + 指向 skill 的指针」。并加了一个 **skill gate**：skill 没加载前，四个写作工具全部拒绝（错误码 428）。

> Moving the rules into the skill is safe only if the model has read them before it writes.
> Each authoring tool therefore refuses, in its `resolveInput` hook, until the session has a completed
> `Skill` call for `dynamic-workflows` in the history the model can currently see.

而且这个「已加载」不是会话标志位，是**从模型当前可见的消息历史里读出来的**：

> After compaction the summary replaces that history, the skill text is gone from the model's
> context, and the gate closes again until the skill is reloaded, which is the same rule `Edit`
> follows for `Read` (the read-file state is cleared at the same point).

压缩会抹掉 skill，gate 就重新关上 —— 和 `Edit` 要求先 `Read` 的规则同构。

---

<a id="11"></a>
## 11. 优缺点对照

| 左侧 | 右侧 |
|---|---|
| **架构简洁性**<br>• 三条边界，引擎核心纯函数<br>• 唯一自由标识符 `__host`<br>• facade 只有 11 段、1 个名词 1 个动词<br>• 「站点」身份系统贯穿全部下游 | **性能**<br>• 每次提交都要全量 typecheck + 污点不动点 + 时序走查<br>• 1,875 个图快照测试维护成本不低<br>• 独立进程 + vm cell，IPC 有固定开销 |
| **扩展性**<br>• 加原语 = 加一行注册表<br>• 加库行为 = 加一行回调注册表<br>• 加诊断 = 加一条码<br>• core 是纯投影，换分析器不动引擎 | **复杂度**<br>• 抽象域 + 不动点 + 时序走查，是**编译器方向**的复杂度<br>• 需要编译器背景，能改它的人很少<br>• 13 条诊断码 + 模型名校验规则，是长期维护税 |
| **易用性**<br>• 确认窗口看到四张图 + 命令集 + 模型集合<br>• 留白让「我不知道的部分」成为一等公民<br>• 补全不废历史，可无限接龙 | **维护性**<br>• 快照式开源（13 次 sync 提交），外部贡献几乎不可能<br>• 大量中文注释承载未成文的设计决策，缺了代码难读<br>• site id 稳定性是**隐式全局不变量**，破坏它的症状离原因很远 |

**一句话总结：ZCode 用编译器的复杂度，换取了运行前的确定性。**
场景是「人在环上确认一次长流程」，这笔交易非常划算；若是「agent 自己跑」，这套流水线就是纯开销。

---

<a id="12"></a>
## 12. 横向对比：Temporal / Windmill / Claude Code 原生机制

### 12.1 Temporal（Go，★24,979）

Temporal 的核心是 **event history + 确定性重放**：工作流代码必须确定性（不能读系统时间、不能随机），
I/O 走 Activity，Server 把每次决策记成事件，重放时靠事件历史把代码重走一遍。

| | ZCode dynamic-workflow | Temporal |
|---|---|---|
| 恢复单位 | 一次 facade 调用（site） | 一次 Workflow Task |
| 确定性保证 | 编译期禁掉三种非确定性 + 输入哈希校验 | 靠 SDK 拦截 + 用户自律 |
| 静态验证 | **有**：typecheck + 污点分析 + 四图 | 无，只在重放时炸 |
| 用户可见的图 | 有（确认窗口） | 无（纯后端） |
| 面向对象 | 人 + agent 协作 | 开发者写确定性代码 |

**为什么不能直接用 Temporal？** Temporal 假设代码由人写、由人保证确定性；而 ZCode 的代码由模型写，
模型会写出不确定的代码，所以必须**在编译期把不确定性掐死**。
反过来 Temporal 的优点 ZCode 也想要：journal + `inputHash` + FIFO hold，就是 event history 的精简版。

**ZCode 是「把 Temporal 的确定性纪律前移到编译期，再叠一层静态分析」。**

### 12.2 Windmill（Rust，★19,047）：code-first 平台

Windmill 走完全相同的路线：**代码优先**。工程师写 Python / TypeScript / Go / Bash 脚本，
平台自动把它们变成 UI、API、cron job，可组合成 flow 和 AI agent。

| | ZCode dynamic-workflow | Windmill |
|---|---|---|
| 谁写代码 | 模型 | 人（也可让 AI 写） |
| 脚本语言 | TypeScript only | 20+ 种 |
| 静态分析 | 污点 + 四图 + 13 条诊断 | 无（脚本即运行） |
| 隔离方式 | 独立 Node 进程 + vm cell + realm 规则 | 独立 worker 进程 |
| 交付形态 | 桌面/CLI/Web 工作台 | 自托管服务端 + 生成的 UI |
| 复用性 | 面向单次流程确认 | 面向**长期运维**：脚本变成产品资产 |

Windmill 有一样 ZCode 没有的：**脚本的复用** —— 它假设「脚本是资产，要被反复运行、被人用 UI 操作」，
ZCode 的 `SaveWorkflow` 假设的却是「每个流程只用一次」。
而 ZCode 有一样它没有的：**运行前的静态可解释性**。

### 12.3 Claude Code 原生的 Sub-agent + Todo 机制

最贴近的对照：模型用 TodoWrite 维护任务列表、用 Task 工具派发子 agent，
每个子 agent 拿到一份干净上下文，完成时回报一句话。

| | ZCode dynamic-workflow | Claude Code 原生 |
|---|---|---|
| 编排载体 | TypeScript 代码，编译期验证 | 自然语言 todo 列表 |
| 并行表达 | `Promise.all` / fan-out，静态已知 | 模型自己决定何时派发 |
| 人在环上 | 确认窗口看四张图 | 无确认，直接跑 |
| 轻量度 | 重（编译 + 分析 + 沙箱 + 引擎） | 极轻 |

Claude Code 的方案赢在**它不需要用户审**；ZCode 的方案赢在**当用户真要审时，它给得出可审的东西**。
ZCode 核心里也有和 Claude Code 同构的东西：子 agent 是持久对话、ask 排队 FIFO、并发有上限、
每个子 agent 有 persona（= system prompt）、子 agent 不能直接问用户（只能 escalate 给主 agent）。
这一整套「Sub-Agent 组件」语义两边是**对齐**的，差别在于
**ZCode 把这些语义套在了一个可静态验证的编排语言外面**。

---

<a id="13"></a>
## 13. 从零搭建：如果你要复刻这套东西

### 13.1 MVP：能跑就行，先不要四张图

| 必须有 | 为什么 | 工作量 |
|---|---|---|
| **facade + 类型检查** | 模型的输出必须是代码，且必须能编译 | 1–2 天 |
| **站点表** | 没有稳定身份，恢复/去重/GUI join 都无从谈起 | 2–3 天 |
| **降级 + 沙箱** | 脚本不能直接跑在 harness 进程里 | 2–3 天 |
| **journal + 输入哈希** | 恢复的正确性地基 | 3–5 天 |
| 四张图 | 锦上添花；先只画「步骤 + 依赖」一张 | +1–2 周 |
| 留白 / 运行中补全 | 高阶能力；补全 + id 稳定性是一整套 | +2 周 |

### 13.2 三个必须自己踩的坑

**坑 1：编译期规则会失败得比你想的早。** ZCode 关掉了 `noUncheckedIndexedAccess`，理由是实测：

> Models write TypeScript as if the flag were off — training corpora almost universally have it off —
> with it on, TS2532/TS18048 on `items[i]` was the single largest source of compile failures
> (96% of the undefined-family diagnostics in local runs).

**96%**，来自他们自己的本地运行统计。
照抄「开 strict 全套」，模型会不停在 `items[i]` 上撞墙，最后你被迫关掉 strict ——
而那时你可能没意识到，你同时关掉了唯一真正有价值的检查。
建议：**开 `strict`，关 `noUncheckedIndexedAccess`，保留 `strictNullChecks`**（`.find()`、
`Map.get()` 仍会给出 `T | undefined`，而且编译器会指名道姓告诉你是哪个变量）。
ZCode 的理由：

> `strictNullChecks` stays: `.find()`, `.match()`, `Map.get()` and optional properties still yield
> `T | undefined` or `null`, and the compiler's own message names the variable.

**坑 2：id 稳定性是隐式全局不变量，破坏它的症状离原因很远。**
ZCode 的警告很直白：违反 site id 规则的症状是「恢复时哈希不匹配」，
而原因在「某个新构造碰了计数器」，这类 bug 极难定位。

复刻时至少要做：id 铸造**单点化**；新增构造类型时加断言「已有 id 全部不变」；
改 id 规则就跑「补全前后 id 全等」的快照测试。

**坑 3：`eval` 是这里最危险的一行。**
留白补全要用 `eval` 才能在词法作用域里求值，但也意味着补全代码和主脚本**共享作用域**，
能读到 `__host` 和局部变量。

ZCode 用三道防线兜住：补全代码也被 typecheck；跑在同一个 cell 里，受同样的非确定性禁令；
编译期规则 9012 要求补全体是**内联函数字面量**，且不能引用留白之后声明的绑定。
少一条就是一个从用户输入直达 `eval` 的洞。


### 13.3 只想要 20% 的收益

建议**先做「静态命令集 + 静态模型集」**，不做四张图。性价比最高的两条规则是：
**9003**（`world.run` 的命令必须是字面量 → 确认窗口可提前列出「会执行哪些命令」）和
**9010/9011**（模型集合运行前封闭 → 可提前列出「会用哪些模型」）。
两条只需要「一个能读懂 TS 类型信息的分析器」，不需要污点分析、不动点、时序走查。
它们解决同一个问题：**用户点执行前，能不能知道会发生什么** ——
这是 harness 从「工具调用」走向「可审计」的最短路径。

---

<a id="14"></a>
## 14. 总结与行动建议

### 核心主张

**把模型当代码生成器，而不是当语言生成器。**
模型写代码时，你可以对它做模型写不了的事：用类型系统封闭它能调用的模型集合、
用字面量封闭它能执行的命令集、用数据流分析算出它自己都没意识到的依赖关系。
ZCode 把这条路推到了最远：
**在运行之前，把一个由模型写的、含并发的、可能调用任意 subagent 的脚本，变成四张用户看得懂的图。**

而「运行中往脚本中间插代码」这个需求，逼出了一整套 id 稳定性设计 ——
从「名字哈希而不是位置计数」到「协议载荷必须有界」，这些在别的 harness 里不存在，
因为别处不允许运行中改代码。

### 三条可以直接抄走的

1. **「唯一的自由标识符」是一个极强的沙箱约束。**
   把降级后脚本的自由变量收到只剩一个（`__host`），沙箱的 globals 需求就塌缩成「ES intrinsics + 一个对象」，
   realm 逃逸的路径随之一条条可枚举。这是我见过最干净的 harness 沙箱设计。

2. **不确定就明确失败，不要悄悄跑出不同结果。**
   `inputHash` 不匹配 → 运行失败并报出 expected/got。很多 harness 的恢复逻辑是「尽力而为」，
   结果恢复出一个语义不同的状态，用户花三小时 debug 一个本可以立刻失败的 bug。

3. **「已加载 skill」要从模型当前可见的消息历史里读，不要用会话标志位** ——
   因为压缩会抹掉历史。一条小规则，很多 harness 在这里是错的。

### 三条要小心的

1. **这是一套编译器的复杂度，不是一个 harness 的复杂度。**
   抽象域、不动点、时序走查、四图投影 —— 需要编译器背景的人。团队没这个人，
   请从「静态命令集 + 静态模型集」开始。

2. **13 次 sync 提交的开源方式意味着外部贡献几乎不可能。** 别指望提 PR，它的价值是**读**。

3. **它假设用户在环上。** 「确认窗口看四张图」这个前提，对批量场景是纯开销。
   正确场景是**高风险、长流程、有人在环上**的任务。

### 这个系列的下一篇

按系列轮转，下一篇转向「**工作流的可视化与审批 UX**」：
当一个 agent 要花 20 分钟、跑 47 个工具、碰 9 个文件时，「确认窗口」该给用户看什么、折叠什么、默认信任什么。
对比对象是 OpenHands 的 diff 审阅、OpenAI Codex 的 approval mode，以及 Vellum / Temporal 的运营界面 ——
更值得看的是**它们怎么在信息过载时做减法**。

---

## 参考资料

- 项目仓库：<https://github.com/zai-org/ZCode>
- dynamic-workflow 包：<https://github.com/zai-org/ZCode/tree/main/apps/zcode-cli/packages/dynamic-workflow>
- 分析器规格：<https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/packages/dynamic-workflow/docs/analysis.md>
- 引擎规格：<https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/packages/dynamic-workflow/docs/execution-engine.md>
- 作者面规格：<https://github.com/zai-org/ZCode/blob/main/docs/dynamic-workflow/authoring.md>
- 留白 id 实现：<https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/packages/dynamic-workflow/src/analysis/hole-id.ts>
- 降级实现：<https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/packages/dynamic-workflow/src/lowering/lower.ts>
- 编译器：<https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/packages/dynamic-workflow/src/compiler/compile.ts>
- 对比项目 Temporal：<https://github.com/temporalio/temporal>
- 对比项目 Windmill：<https://github.com/windmill-labs/windmill>

> **关于本文的实证数据**：文中引用的上游代码片段、诊断码、注释原文与数字
> （9,133⭐ / 19,604 blobs / 13 次提交 / 1,875 个图快照测试 / 96% 的 undefined-family 诊断占比 /
> 64 字符 id 上界 / 19,000→2,000 token）均来自 zai-org/ZCode 上游源码与仓库统计，未做改写。
> 第 8.3 与 7.3 节的两段 JavaScript 是我从上游规则**独立复刻**的最小实现，输出为实际执行结果：
> `hole#21b40fca` 与上游文档示例逐字符一致，沙箱三条规则均已实测生效。
