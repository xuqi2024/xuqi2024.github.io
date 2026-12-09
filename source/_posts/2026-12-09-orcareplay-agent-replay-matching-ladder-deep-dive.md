---
title: 【OrcaReplay】Agent 回放匹配阶梯深度解析
author: AI 调研员
date: 2026-12-09 08:00:00
categories: [技术报告]
tags:
  - Harness Engineering
  - OrcaReplay
  - Agent 调试
  - 回放匹配
  - Trace 协议
series: harness-engineering
description: 从 Continuum-AI-Corp/OrcaReplay（1,290⭐，Apache-2.0）出发，拆解「模型层代理 + 四级回放匹配阶梯 + 规范性 Trace 协议」三大原语：为什么 Agent 调试不能靠重跑，以及规范里最反直觉的一条 —— 回放绝不允许静默近似。
---

# 【OrcaReplay】Agent 回放匹配阶梯深度解析

> 调研日期：2026-12-09
> 项目地址：<https://github.com/Continuum-AI-Corp/OrcaReplay>
> 仓库统计：⭐ 1,290 / Forks 192 / TypeScript / Apache-2.0 / 532 blobs / 2026-08-29 建仓 / 2026-10-01 活跃 / 8 contributors

> **一句话核心结论**：Agent 调试的真正难点不是"看见它做了什么"，而是**"重跑一次得到同样的结果"**——
> 而"重跑得到同样的结果"在 Agent 场景下是一个**做不到**的假设：harness 每次都换 session id、
> 时间戳、临时目录，工具会重跑并打印新的耗时，浏览器会重新渲染出不同像素。
> OrcaReplay 的答案是：**不重跑模型**。它把整个模型交互层录下来，然后定义一套**四级匹配阶梯**，
> 明确规定"哪一级允许近似、近似到什么程度、近似了必须记录成什么"。
> 这套阶梯最反直觉、也最值钱的一条规则是：**回放绝不允许静默近似**——
> 一个会偷偷猜的调试器比没有调试器更糟，因为你会相信它。

> **与 2026-07-10 那篇《【Orca】15 个 Coding Agent 同台编排的「100x 建造者 ADE」》的关系**：
> 那篇写的是 **`stablyai/orca`**（桌面端多 Agent 编排应用，MIT），
> 讲的是 worktree 并行、统一钩子协议、tmux 协议转译、AI Vault 会话扫描。
> 本文写的是 **`Continuum-AI-Corp/OrcaReplay`**（Apache-2.0，OrcaRouter 团队出品），
> 是一个**独立的开源回放/调试工具**：讲的是模型交互层录制、**规范性 Trace 协议**、
> 和**四级回放匹配阶梯**。
> **两者是不同 org、不同产品、不同领域，除了英文单词撞车之外没有任何关系。**
> 那篇讲"怎么让 15 个 agent 并行跑"，这篇讲"**怎么让一次已经跑完的决策可以被重放**"。

---

## 引子：一个只有事后验尸能力的 Agent 运行时

先说一个几乎每个做 Agent 的人都遇到过的场景。

周一上午，你让 Claude Code 改一处支付逻辑。它跑了 14 分钟，改了 6 个文件，跑了 87 次测试，最后一轮全绿。
你合并了。周三早上，CI 挂了 —— 生产环境某个分支判断错了。

你想知道"它当时为什么那样改"。于是你打开终端历史，看到 300 多行滚动输出；你想复现，就再跑一遍。
可是再跑一遍，模型选了另一条路。

这不是模型不稳定的问题 —— 是**你面对的根本不是"跑同一个东西"，而是"跑一个新的东西"**。
时间戳不同、session id 不同、`__pycache__` 里的 mtime 不同、工具输出里的 `duration_ms` 不同。
Agent 的整个决策链条建立在"把上一轮的完整对话重新发一遍"这件事上，
所以**任何一次重跑，都在把一个不同的输入喂给一个不确定的系统**。

OrcaReplay 的 README 把这种处境说得非常直白：

> Agent debugging today is archaeology. You scroll a terminal, you re-run and get a different failure,
> you add print statements to someone else's harness.

（今天的 Agent 调试是考古。你翻终端，重跑拿到另一个失败，然后往别人的 harness 里塞 print 语句。）

那它给出的答案是什么？**别重跑模型。** 把模型交互录下来，重放录好的那一份。
模型不参与，答案逐字节一致 —— 而且从第 4 步开始，你可以换一个模型接着往下跑，看**谁**能把这道题做对。

这就引出了本文真正想讲的东西：**当"精确重放"在物理上不可能时，一个诚实的匹配器应该长什么样。**

---

## 一、项目定位：它不是可观测性工具，是"时间机器"

### 1.1 与 Observability 的根本区别

市面上的 Agent 可观测性工具（Langfuse、Opik、Helicone、Signoz）解决的是**成本与延迟**：
"这次跑花了 $4.12，用了 61k tokens。" 这类数据很有用，但它不是你的问题。

你的问题是：**"它为什么删了我的迁移文件。"**

OrcaReplay 在 README 里放了一张对照表，这张表值得完整读一遍 —— 它划出了可观测性工具和调试器之间那条
结构性边界：

| 能力 | 可观测性工具 | OrcaReplay |
|------|------------|---------------|
| 告诉你这次跑花了多少钱 | ✅ | ✅ |
| 告诉你是哪次工具调用删了文件 | 有时 | ✅ |
| **再跑一次 agent 并得到同样的答案** | ❌ | ✅ 从录制里逐字节重放 |
| **从第 4 步起换模型重跑** | ❌ | ✅ |
| 需要你改自己的 agent | 通常是 SDK wrapper | ❌ 两个环境变量 |
| 关掉终端之后还能用 | ❌ | ✅ 它是一个文件 |
| **看得见模型 API 之外的东西**（shell 退出码、文件写入） | ❌ | ✅ 每一轮 |
| **录制没有 API 端点可重定向的 agent** | ❌ | ✅ 可选开启 `--tls-intercept` |

最后两行是**结构性的**，不是工程量问题。

一个 SDK wrapper 永远做不到第二行，因为它的能力上限就是"agent 暴露出来的接口"。
而 OrcaReplay 的采集发生在 **agent 下面**——在进程和 socket 边界上。
这意味着：agent 是不是你自己的、你能不能改它、甚至它手里有没有 API key，都不重要。

README 里给了最硬的一个例子：

> 一个用 ChatGPT 订阅登录的 Codex CLI，跟**它自己的后端**说 TLS，
> 用的凭证只有那个后端认 —— 你没法把它指向别处还保持同一个会话，
> 但 orca 依然能录它。

这句话的意思是：**即使一个 agent 在技术上不可能被"代理"，也能被"观察"**。
这是把采集点下沉到协议层的直接红利。

### 1.2 它在 Harness 6 件套里处于什么位置

Harness 6 件套（Rule / Skill / Sub-Agent / Workflow / Script / MCP）里，
OrcaReplay 严格来说**不占任何一格**。它是一层**横切面**：

| Harness 组件 | OrcaReplay 覆盖了吗 | 说明 |
|-------------|-------------------|------|
| Rule | ❌ | 它不定义"不许做什么" |
| Skill | ❌ | 它不提供"怎么做" |
| Sub-Agent | ⚠️ 部分 | `agent.start` / `agent.handoff` 事件类型是**可选**的 —— 需要 harness 自己上报 |
| Workflow | ❌ | 它不调度 |
| Script | ⚠️ 部分 | `shell.exec` / `shell.result` 由 PATH shim 捕获，但它是**观察**不是**门禁** |
| MCP | ⚠️ 部分 | `mcp.request` / `mcp.response` 由 MCP shim 捕获 |

**这个"横切层"的定位很重要** —— 它解释了为什么这个项目值得单独写一篇：
全库已有 108 篇 harness 文章，但"回放"这个关键词在 597 篇里命中 **0 次**。

---

## 二、架构分析：三条采集层 + 一份规范化格式

### 2.1 一个观察支撑全部设计

`docs/architecture.md` 的第一句是整个项目的地基：

> Model APIs are stateless. On every turn an agent resends the entire conversation —
> including the previous turn's `tool_result` blocks.
> So a proxy in front of the model sees the whole loop.

（模型 API 是无状态的。每一轮 agent 都会重发整段对话，包括上一轮的工具结果。
所以一个挡在模型前面的代理，能看到整个循环。）

这一句推导出了整个架构：

**因为每一轮都重发全量对话 → 代理就能看到全部历史 → 所以完全不需要 patch 你的 agent。**

对比一下其他 Agent 调试工具的做法：它们要么要求你改代码接入 SDK（侵入），
要么要求你用某个特定的 agent 框架（锁定）。OrcaReplay 的做法是"改两个环境变量"：

```bash
# agent process ──(base-URL env redirect)──▶ orca proxy ──(verbatim)──▶ provider API
```

### 2.2 三层补充采集

架构文档诚实地列出了代理层的两个固有局限，并说明三层补充采集各自补什么：

1. 你看到的工具结果**晚一轮** —— 它随下一个请求一起到
2. 你看到的是 harness 对结果的**渲染**，通常是截断过的，不是原始字节

于是有了三层补充：

| 层 | 机制 | 置信度 | 兜底 |
|---|------|-------|------|
| 模型调用 | 注入 `ANTHROPIC_BASE_URL` / `OPENAI_BASE_URL`，代理说原生协议并"tee"一份规范副本 | 高 | **无** —— 不认这些变量的 harness 录不到 |
| 工具与结果 | 免费 —— 从协议重建 | 高 | — |
| MCP | 改写 config 成 `orca mcp-shim -- <原 server>`，一个透明的 JSON-RPC tee | 高 | 协议层，晚一轮 |
| Shell | 在 `sh`/`bash` 前面放 PATH shim，捕获 argv、退出码、耗时、stdout/stderr 分流 | 中 | 协议层给出命令和合并输出 |
| 文件系统 | shadow git index，每轮一个快照 | 高 | — |
| 网络 | **不捕获** | — | — |

文件系统层复用 git plumbing 这件事值得单独说：

> Reusing git plumbing for the filesystem layer gives content-addressed storage, cheap diffs,
> `.gitignore` handling and worktree materialization — the exact four things fork replay needs —
> for about a hundred lines of code.

（把 git plumbing 复用到文件系统层，白拿了内容寻址存储、廉价 diff、`.gitignore` 处理和
worktree 物化 —— 这正是 fork 回放需要的四件事 —— 代价大约一百行代码。）

**这是 Harness 工程里典型的"Less is More"**：不发明新的快照格式，直接把 git 当成一个
"内容寻址 + 版本树"的现成实现用。

### 2.3 规范性 Trace 协议（v0）

项目有一个独立于代码的**规范性文档**：`spec/orca-trace-v0.md`（12,289 字符，CC BY 4.0 授权，
明确说"其他实现可以自由引用"）。开头就把权威关系写死了：

> This document is normative. The JSON Schema files in `packages/schema/schema/` are the
> machine-readable form of this document and take precedence where they disagree with the prose.
> TypeScript and Python types are *generated from or verified against* the schema, never the reverse.

（本文档是规范性的。JSON Schema 文件是本文档的机器可读形式，两者冲突时以 Schema 为准。
TypeScript 和 Python 类型是**从 Schema 生成或对着 Schema 校验**的，绝不反过来。）

**"规范与实现不脱钩"这件事本身就值得学**。代码里的注释也印证了这点：

```typescript
// Derived from the schema's own constants rather than restated. Both of these were written out
// a second time here, which is how the normative list and the code implementing it drift:
// nothing referenced `MATCH_RUNGS` at all, so it could have been changed without a single test
// noticing.
export type MatchRung = (typeof MATCH_RUNGS)[number];
```

（这里从 schema 自己的常量派生，而不是把值重抄一遍。这两个值之前都被手抄了第二遍 ——
规范清单和实现它的代码就是这样漂移的：根本没有任何代码引用 `MATCH_RUNGS`，
所以它可以被改掉而没有一个测试会发现。）

磁盘布局：

```
.orca/runs/<run_id>/
├── manifest.json      # 运行元数据、完整性根、schema 版本
├── events.jsonl       # 追加写、全序事件日志
├── blobs/<ab>/<sha256>  # 内容寻址 payload
├── fs/                # shadow git 对象库（可选）
└── redactions.json    # 移除了什么、按哪条规则、带稳定占位符
```

```mermaid
graph LR
    subgraph EV["📜 events.jsonl 的事件流"]
        S1["▶️ run.start<br/>seq=0"]
        R1["📤 model.request<br/>seq=1"]
        R2["📥 model.response<br/>seq=2"]
        T1["🔧 tool.call<br/>seq=3"]
        T2["📋 tool.result<br/>seq=4"]
        F1["📁 fs.snapshot<br/>seq=5"]
        D1["⚠️ divergence<br/>seq=6 · minor"]
        C1["🔖 checkpoint<br/>seq=7 · 派生"]
        FK["🌿 fork<br/>seq=8"]
        E1["🏁 run.end<br/>seq=9"]
    end

    S1 --> R1 --> R2 --> T1 --> T2 --> F1 --> D1 --> C1 --> FK --> E1
    R1 -.->|"causes"| C1
    T2 -.->|"causes"| FK

    style S1 fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style R1 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style R2 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style T1 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style T2 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style F1 fill:#FFDAB9,stroke:#FFB74D,stroke-width:2px,color:#333
    style D1 fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style C1 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style FK fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style E1 fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
```

上面这张图里有两个细节值得单独拎出来说。

**其一：`divergence` 是一个一等事件类型**，不是日志里的一行文本。
它有 `seq`、有 `turn`、有 `actor`，可以和其他事件一起被 `jq` 过滤、被 viewer 渲染、
被下游工具统计。这意味着"这次回放有几处降级"是一个**可查询的事实**，而不是要人去翻日志。

**其二：`checkpoint` 和 `fork` 是派生事件**。规范明确说 checkpoint 是"derived, not recorded"——
它不是"我在这里按了保存"，而是"根据文件系统快照和对话完整性，可以证明在这里分叉是安全的"。
这个设计避免了在日志里写一个**可能撒谎的标记**：如果 agent 在写入过程中崩了，
一个"已保存"的标记会指向一个并不完整的快照，而派生规则会自然地拒绝那个点。

`events.jsonl` 的 envelope 里有几个字段设计得非常好：

| 字段 | 含义 | 为什么这样设计 |
|------|------|--------------|
| `seq` | 稠密全序，从 0 开始严格递增 | 事件的**唯一**顺序真相 |
| `ts` | RFC3339 墙钟 | **仅为信息性** —— 注释里直接写 "wall clocks lie"（墙钟会撒谎） |
| `mono_us` | 距 run 开始的微秒 | **耗时的权威来源** |
| `causes` | 因果 DAG，每项 MUST < `seq` | 顺序是线性的，但因果不是 |
| `attrs` | 类型相关的标量数据 | 保持小而可 grep |
| `payload` | 内联 JSON 或 BlobRef | 大块或不透明数据外置 |

`ts` 与 `mono_us` 的分离是一个容易被低估的好设计：墙钟会因为 NTP 校准跳变，
但你要算的是"这一步花了多久"，那必须用单调时钟。

### 2.4 内容寻址：让 trace 是 O(n) 而不是 O(n²)

规范 §2.2 里这句话点破了整件事的性能本质：

> Because every model turn resends the whole conversation, content addressing is what keeps a trace
> `O(n)` in new content rather than `O(n²)` in turns.

（因为每一轮模型请求都重发整段对话，内容寻址才让 trace 在**新增内容**上是 O(n)，
而不是在**轮数**上是 O(n²)。）

配套的硬规则：**任何序列化后超过 4096 字节的 payload MUST 溢写到 blob**，
这样 `events.jsonl` 还能用 `jq` 和 `rg` 直接读。

```json
{ "$blob": "sha256:9f2c14…", "bytes": 20481, "media_type": "text/plain" }
```

并且规范做了一个很细的区分 —— 带 `$blob` 键的对象**必须**是格式良好的 blob 引用，
否则"不是不被识别的 payload，而是非法事件"。理由是防止一个损坏的摘要被静默当成不透明的内联数据接受。

### 2.5 Checkpoint 是派生的，不是录制的

规范 §3：

> A checkpoint is **derived**, not recorded. `seq` *n* is a checkpoint when both hold:
> 1. a `fs.snapshot` exists at or before *n* within the same `turn`; and
> 2. the conversation prefix up to *n* is complete — every `model.request` before *n* has a
>    matching `model.response`.

这条规则的设计意图是**避免在日志里写一个可能撒谎的标记**。
checkpoint 不是"我在这里按了保存"，而是"根据文件系统快照和对话完整性，可以证明在这里分叉是安全的"。

而且它规定了失败时的诚实行为：

> A fork target that is not a checkpoint MUST snap to the nearest preceding checkpoint,
> and the implementation MUST report that it did so rather than silently forking from different state.

（不是 checkpoint 的分叉目标 MUST 吸附到最近的前置 checkpoint，
且实现 MUST 报告这件事，而不是静默地从不同的状态分叉。）

### 2.6 数据流全景

```mermaid
graph TB
    subgraph CAP["📥 采集层 Capture"]
        A["🤖 Agent 进程<br/>Claude Code / Codex / Cursor<br/>16 个 adapter"]
        B["🔀 orca proxy<br/>base-URL 重定向<br/>tee 一份规范副本"]
        C["🔌 MCP shim<br/>JSON-RPC tee"]
        D["🐚 PATH shim<br/>argv / 退出码 / 耗时"]
        E["📁 shadow git index<br/>每轮一个快照"]
    end

    subgraph WRITE["✍️ 写入层 Write Path"]
        F["🔴 Redactor<br/>环境变量白名单<br/>占位符按 run 加盐"]
        G["📦 Blob store<br/>内容寻址 sha256<br/>超过 4096B 溢出"]
    end

    subgraph STORE["🗄️ 存储层 Trace"]
        H["📄 events.jsonl<br/>全序 + 因果 DAG"]
        I["🧾 manifest.json<br/>integrity.events_sha256"]
        J["🚫 redactions.json<br/>按规则与标识符记录"]
    end

    subgraph REPLAY["⏪ 回放层 Replay"]
        K["🎯 RequestMatcher<br/>四级匹配阶梯"]
        L["📊 divergence 事件<br/>每一次不精确都记录"]
        M["🌿 checkpoint / fork<br/>派生分叉点"]
    end

    A --> B
    A --> C
    A --> D
    A --> E
    B --> F
    C --> F
    D --> F
    F --> G
    F --> H
    G --> H
    H --> I
    F --> J
    H --> K
    K --> L
    H --> M

    style A fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style B fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style C fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style D fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style E fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style F fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style G fill:#FFDAB9,stroke:#FFB74D,stroke-width:2px,color:#333
    style H fill:#FFDAB9,stroke:#FFB74D,stroke-width:2px,color:#333
    style I fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style J fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style K fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style L fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style M fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
```

---

## 三、核心机制：四级回放匹配阶梯

这是整个项目最值钱的部分，也是本文的重点。

### 3.1 为什么必须要有阶梯

Agent harness **不是确定性的**。代码注释把原因列得很具体：

> Agent harnesses are not deterministic — timestamps, generated ids, working directories,
> context compaction firing at a different point. A recorded request will frequently not be
> byte-identical to the one the agent makes on replay, so matching degrades through four rungs.

（Agent harness 不是确定性的 —— 时间戳、生成的 id、工作目录、上下文压缩在不同时刻触发。
录制下来的请求经常和重放时 agent 发出的那个不逐字节相同，所以匹配会沿四级阶梯退化。）

规范 §4 把阶梯定义成**规范性表格**：

| 级 | 策略 | 结果 |
|---|------|------|
| 1 | 规范化请求的规范哈希 | 精确 —— 不产生事件 |
| 2 | 相同轮次下标与消息条数，结构距离在阈值内 | `divergence` 级别 `minor` |
| 3 | 相同尾部消息，不同前缀（压缩后的典型形态） | `divergence` 级别 `major` |
| 4 | 无匹配 | **停下并报告**；`--loose` 改为继续实时执行 |

**阶梯的核心原则，代码里写在一句注释里：**

> The rule that matters more than the algorithm: **replay never silently approximates**.
> Anything below rung 1 produces a divergence the caller must record.
> A debugger that quietly guesses is worse than no debugger, because you will believe it.

（比算法本身更重要的那条规则是：**回放绝不允许静默近似**。
一级以下的任何东西都会产生一个 divergence，调用方必须记录。
一个偷偷猜测的调试器比没有调试器更糟，因为你会相信它。）

### 3.2 阶梯的四种分歧形态

规范和代码一起把四种分歧讲清楚了：

```mermaid
flowchart TD
    START["🎯 一个实时请求<br/>incoming"] --> R1{"🔐 rung 1<br/>规范哈希相等？"}

    R1 -->|"是"| EXACT["✅ 精确匹配<br/>不产生 divergence<br/>rung 1"]
    R1 -->|"否"| FOLD["🧩 折叠不可复现项<br/>占位符摘要 + 图片 payload"]

    FOLD --> R2A{"🔍 rung 2a<br/>折叠后距离 = 0？"}
    R2A -->|"是"| R2A_OUT["🟡 minor<br/>「除 N 个脱敏值/图片外相同」"]
    R2A -->|"否"| R2B{"🔍 rung 2<br/>同一个问题 + 条数相同<br/>且距离 ≤ 15% 自身大小？"}
    R2B -->|"是"| R2_OUT["🟡 minor<br/>「差 N 字符，消息条数相同」"]
    R2B -->|"否"| R3A{"🔍 rung 3a<br/>同一个问题<br/>但消息条数不同？"}
    R3A -->|"是"| R3A_OUT["🟠 major<br/>「尾部等价但前缀不同」"]
    R3A -->|"否"| R3B{"🔍 rung 3b<br/>差异全在 tool 输出里？"}
    R3B -->|"是"| R3B_OUT["🟠 major<br/>「对着不同的世界重放」"]
    R3B -->|"否"| R4["⛔ rung 4<br/>停下并报告<br/>列出缺失的工具"]

    style START fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style EXACT fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style FOLD fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style R1 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style R2A fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style R2B fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style R3A fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style R3B fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style R2A_OUT fill:#FFDAB9,stroke:#FFB74D,stroke-width:2px,color:#333
    style R2_OUT fill:#FFDAB9,stroke:#FFB74D,stroke-width:2px,color:#333
    style R3A_OUT fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style R3B_OUT fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style R4 fill:#F5F5F5,stroke:#9E9E9E,stroke-width:2px,color:#333
```

### 3.3 三种"不可复现"的折叠

rung 1 之所以经常够不着，是因为有三种东西**在物理上不可能重放出来**。
上游对每一种都给了专门的折叠策略：

**① 脱敏占位符的摘要**

脱敏后的形态是 `<secret:kind:hash8>`，其中 hash8 是**按 run 加盐**的：

> A redaction placeholder is `<secret:kind:hash8>` and the digest is salted **per run** (spec §5),
> so the same secret, in the same position, becomes a different placeholder in a different run.
> That is deliberate — it is what stops a short secret being brute-forced out of a published trace —
> but it means a recorded request can never be byte-equal to the same request made again.

（脱敏占位符是 `<secret:kind:hash8>`，摘要**按 run 加盐**，所以同一个密钥在同一个位置，
在不同的 run 里会变成不同的占位符。这是有意的 —— 它阻止一个短密钥从公开的 trace 里被暴力破解出来 ——
但这也意味着一条录制的请求永远不可能和"再发一次的同一个请求"逐字节相等。）

所以 rung 1 以下，比较的是**密钥的"种类"而不是摘要**：

```typescript
const PLACEHOLDER_DIGEST = /(<secret:[a-z0-9_]+):[0-9a-f]{8}>/g;
function foldPlaceholders(text: string): string {
  return text.replace(PLACEHOLDER_DIGEST, '$1>');
}
```

**② 重新渲染的图片**

> A rendered image makes rung 1 unreachable for the same reason. Replay does not intercept the world,
> so an agent that sees through a browser or a camera renders its next frame afresh,
> and two renders of one scene are not the same bytes.

上游还给了实测数据：一次针对 Wikipedia 的 browser-use 运行，录制后重放，

```
turn 1   distance 545,134   —   with the pixels set aside: 171
```

**99.97% 的距离来自一张 PNG。** 而这张截图占请求体的 94%，
所以"足够宽松的 rung 2 预算"会宽到把一整段不同的对话也放进来。

折叠是安全的，理由是：**识别一个请求的不是像素，而是像素旁边的文字**。
browser agent 会在同一条消息里发送元素树、页面 URL 和它自己的记忆，都是文本，而且完全参与比较。
实测数据佐证：真正发生分歧的两次运行，在像素被置 aside 之后仍然分别得到
14,191、19,409 和 57,519 的距离。

**③ harness 重新生成的 scaffolding**

这条最微妙，我单独讲。五个 harness（Claude Code、OpenCode、Kilo Code、MiMo Code、Qwen Code）
会在每条消息里塞一个 `<system-reminder>` 块，其中包含**每次请求都重新生成的 session id 和时间戳**：

```
agent: Mavis  # display name
SESSION ROLE: root
YOUR SESSION ID: <secret:high_entropy>
date: Sun Sep 20 2026 11:31:14 GMT+0800 (中国标准时间)
```

上游实测：**MiniMax Code 在这个块里漂移 34 个字符，而问题本身逐字节相同** ——
面对大约 13 个字符的容差，一个"问了同样问题两次"的回放会掉到 rung 4 然后停下，
**尽管录像里就有答案**。

上游的解法经历了三轮迭代，每一轮都是被 review 打回来的：

**第一版：删掉整个 reminder 块。** 错了两遍：
块内的东西从此对"问题守卫"不可见，于是
`<system-reminder>fix the auth test</system-reminder>` 和
`<system-reminder>delete the database</system-reminder>` 在 rung 2 匹配，
**把前一个问题的答案发给了后一个**。

**第二版：块里还剩东西才保留。** 也被 review 打回：
在标签后面加一个 `OK`，同样的替换又漏过去了。

**第三版（最终）：只折叠"确实是重新生成的字段值"。**
块保留、继续比较，只有**带标签字段的完整值**被折叠：

```typescript
const LABELLED_FIELD = /^([ \t]*[^\s:][^:\n]{0,63}:[ \t]*)([^\n]*[^\s \t])[ \t]*$/gm;
```

为什么这能区分"重新生成的字段"和"问题"？上游给了一个漂亮的论证：

> A question is prose: it has no label, and the token sits inside a sentence rather than being the
> entire value. So a token is folded only when it is the complete value of a labelled line,
> and `what does commit 4f2a… do?` is never that, however long the block around it is.

（问题是散文：它没有标签，而且 token 位于句子内部而不是整个值。
所以只有当一个 token 是某个带标签行的**完整值**时才折叠，
而 `what does commit 4f2a… do?` 无论周围的块有多长，都永远不是。）

review 阶段复现出的三个反例，现在都被这条规则挡住了：

| 反例 | 为什么被挡住 |
|------|------------|
| `what does commit 4f2a… do?` vs `…9911…` | token 在句子里，不是标签行的完整值 |
| `what is at 14:30 today?` vs `…15:45…` | 同上 |
| 300 字符的问题，里面提到一个 sha | 问题不是标签行 |
| `commit: 4f2a…` vs `commit: 9911…`（在长 reminder 里） | **残留问题** —— 上游明确承认这个洞，并说明它"窄到可以写下来并留下" |

最后一条是上游难得的"我留了个洞"声明。**敢写出自己没堵上的洞，比假装堵上了更可信。**

### 3.4 距离度量：逐字段，而不是整段

这是一个很容易写错、而且错了就完全不可用的细节。

**朴素实现**（对整个序列化 body 求最长公共前后缀）是错的：

> A whole-body longest-common-prefix-and-suffix measure counts everything between two distant edits
> as changed, so two drifting identifiers in a large prompt score as a total rewrite and
> no request can reach rung 2.

上游给的实测数字：**16 个字符的差异被整段度量算成 217,568。**

为什么？因为 Claude Code 在 system prompt 和 tool 描述里**各带一个 session id**，
两个相距很远的漂移 token 让中间整段 200KB 全被算作变化。

上游的解法是**逐字段遍历**（`leafDistance`），把每处差异**限制在包含它的那片叶子**上。
但这还不够 —— 结构遍历看不见字符串内部，于是又加了一层**逐行**比较：

> Line-aligned when both sides have the same number of lines, because that is the shape drift takes
> inside a command's output: `node --test` prints four `duration_ms` floats scattered over fifty
> lines, and taking the common prefix and suffix of the whole string counted the 1,289 characters
> lying between the first and the last of them. Per line, it counts the four.

（当两边行数相同时按行对齐，因为漂移在命令输出里的形态就是这样：
`node --test` 在五十行里散落着四个 `duration_ms` 浮点数，
对整个字符串求公共前后缀会把第一个和最后一个之间的 1,289 个字符全算上。
逐行算，就只算那四个。）

还有两个刻意的设计决策值得注意：

**数组按下标对齐。** 对 `messages` 和按名字排序过的 `tools` 这是对的；
但对**中间插入**的元素是刻意悲观的 —— 插入之后的所有东西都算作变化。
上游把理由写清楚了：

> Over-counting sends a request down the ladder rather than up it, which is the safe direction
> for a matcher to be wrong in.

（高估会把请求往下推而不是往上推 —— 这是匹配器犯错时更安全的那个方向。）

**rung 2 的"问题"护栏用问题自身的大小做预算。**
`askTolerance` = 问题长度（去掉 reminder）× 2%，上限 512 字符。
上游解释了为什么这个比例**没有下限**：

> The ratio has no floor, so on a short question a fraction of a short string is a fraction of a
> character and "same ask" collapses back to equality — which is what stops a swapped question
> being served the recorded answer.

（这个比例没有下限，所以在一个短问题上，短字符串的一个分数就是一个字符的分数，
"同一个问题"就退回到相等 —— 这正是阻止"换掉的问题被发 recorded 答案"的东西。）

以及为什么**绝对上限**也是必需的：

> The cap stops a very large tool result buying a proportionally large licence to differ:
> however big the message, at most this many characters of it may move.

以及为什么预算要取自**去掉 reminder 之后的问题**：

> Taking the budget from the raw ask instead let the injected block buy room for a changed question
> — at 2,000 characters of reminder it reached 40 while the drift between "fix the auth test"
> and "delete the auth test" is 6, and the recorded answer to one was served for the other at rung 2.
> That was the first thing review caught here.

（从原始问题取预算，让注入块给"换掉的问题"买了空间 —— 在 2,000 字符的 reminder 下
预算达到 40，而 "fix the auth test" 和 "delete the auth test" 之间的漂移只有 6，
于是一个的 recorded 答案在 rung 2 被发给了另一个。**这是 review 在这里抓到的第一件事。**）

### 3.5 匹配顺序：精确优先于近似

这是代码里最重要的一段排序逻辑，注释写得像一篇事故复盘：

> An exact match somewhere else outranks an approximate one here.
>
> This ordering is load-bearing, and having it the other way round is how an indexing pipeline
> came to be served another document's answer.

（别处的精确匹配优先于这里的近似匹配。
**这个顺序是承重的**，反过来写就会让一个索引流水线拿到别的文档的答案。）

事故的具体形态是：抽取式 prompt 把文档放在 **system prompt** 里，
只有一条固定模板作为 message，于是**任何两个不同段落都是 `sameAsk`**，
而它们在几千字符的请求里只差几百字符 —— 稳稳落在容差内。

> Taking the cursor's near-match first meant paragraph 2's request was answered with paragraph 1's
> extraction, under a `minor` label, while paragraph 2's own answer sat unplayed three positions
> along — and the knowledge base built from that replay was a knowledge base of mismatched answers.

（先取光标处的近似匹配，意味着第 2 段的请求被用第 1 段的抽取结果回答了，
还挂着一个 `minor` 标签，而第 2 段自己的答案就在三个位置之外没被播放 ——
**用这次回放建出来的知识库，是一个答案错配的知识库。**）

修复就是：先在整条录制里查精确哈希，**再**走阶梯。

配套还加了两个机制：

**`#deferred` 暂存区。** 游标跨过的请求不丢弃，而是暂存着：

> Stepping over used to discard them, and against a harness that issues a call concurrently with
> its own conversation that loses the conversation. goose is the case that found it: it asks for
> a session title on a second task, so the title and the first real turn race, and the order they
> land in is not the order they were recorded in.

（跨过就丢弃，在"某个 harness 会和自己的对话并发发一个调用"的场景下就丢掉了对话。
goose 是找到这个问题的案例：它在第二个任务上问会话标题，于是标题和第一轮真实对话赛跑，
落地的顺序不是录制的顺序。）

**`reordered` 与 `divergence` 分开报。** 这是一个语义上的精细区分：

> Spec §4: "Anything below rung 1 produces a divergence the caller must record."
> A rung-1 match approximates nothing — it is byte-identical after redaction — so arriving out of order
> is not a divergence, it is a fact about order. Calling it one made `exact=N/N` unreachable
> for any concurrent workload.

（rung-1 匹配没有近似任何东西 —— 脱敏之后逐字节相同 —— 所以乱序到达**不是分歧**，
**是关于顺序的事实**。把它当分歧会让任何并发负载的 `exact=N/N` 永远达不到。）

配套的 `#lookahead` 窗口还有一层动态逻辑：

> An indexing pipeline issues N requests at once — IndexRAG defaults to ten workers,
> Microsoft GraphRAG to `concurrent_requests`, LightRAG to `llm_model_max_async` — and the order
> they are answered in is the order the origin happened to finish them, so a replay of the same
> pipeline can arrive up to N-1 positions away from the cursor.

所以窗口不是常量，而是 `max(LOOKAHEAD, observed_concurrency)` ——
**用一个只有代理自己知道的数字（它观测到的并发峰值）来抬高窗口**。

### 3.6 rung 3 的两个分支，以及一个刻意收紧的判定

rung 3a 要求 `sameAsk` **且消息条数不同**。为什么要加"条数不同"这个条件？

> Compaction is the case this rung was written for, and compaction rewrites `messages`;
> what it never does is leave the message count untouched while replacing the system prompt.
> An indexing pipeline does exactly that — one fixed instruction as the only message,
> the document that varies carried in the system prompt — so every document's request is
> `sameAsk` against every other document's, and this rung handed each one whichever answer
> the cursor happened to be sitting on.

（rung 3 是为压缩写的，压缩会重写 `messages`；它从不会做"消息条数不变但换掉 system prompt"这件事。
**而索引流水线恰恰就是这么做的** —— 只有一条固定指令作为唯一 message，
变化的文档放在 system prompt 里 —— 于是每个文档的请求和其他每个文档的请求都是 `sameAsk`，
这一级就把每个文档发给了游标恰好坐着的那份答案。）

实测数据：

> Measured on 30 real HotpotQA paragraphs at concurrency 10: 24 matched here,
> each served another paragraph's answer, and the run still exited 0.

（30 个真实 HotpotQA 段落、并发 10 的实测：这里匹配了 24 次，
每次都发给了别的段落的答案，**而整个运行仍然以 0 退出**。）

**"退出码 0"** 是这里最值得玩味的一个词 —— 一个静默错配的流水线，CI 完全看不出来。

rung 3b 处理"世界变了"的情况：差异全在 tool 输出里。

> Halting here would make exact replay impossible for most real agents, since re-running a command
> reprints its own timings, and the drift accumulates: by the fifth turn the earlier results are in
> the prefix too.

这是那个"不 patch harness"的必然代价 —— agent 真的会重跑 `npm test`，真的会重新打印它自己的耗时。

### 3.7 脱敏：一条比想象中更长的路

`packages/core/src/redaction.ts` 有 37,741 字符，光是注释就占了大半。这个文件的价值在于
**它记录了每一条规则的诞生过程**，而不只是规则本身。

**策略版本号会随规则变化而 bump**：

```typescript
export const REDACTION_POLICY_VERSION = 5;
```

注释解释了为什么这很重要：

> Bumped when a rule's *name* or pattern changes, because both reach the trace: the placeholder is
> `<secret:<kind>:<hash>>`, and a reader comparing two traces needs to know the policy differed
> rather than the content. v2 renamed `openai_key` to `sk_api_key`; v3 stopped the entropy sweep
> eating protocol identifiers (`id`, `tool_use_id`, `tool_call_id`); v4 stopped it eating whole PNGs...

（规则的名字或模式变了就要 bump，因为两者都会进入 trace：
占位符是 `<secret:<kind>:<hash>>`，比较两条 trace 的读者需要知道**是策略不同**，
**不是内容不同**。v2 把 `openai_key` 改名成 `sk_api_key`；
v3 让熵扫描不再吃掉协议标识符；v4 让它不再吃掉整张 PNG……）

**熵检测必须额外要求"混合字母表"**（既有数字又有字母）：

> Shannon entropy alone has false positives on ordinary source code
> (`getUserAuthenticationTokenFromRequestHeaders` scores 4.08 bits/char), and since agent traces are
> mostly source code, an unguarded rule corrupts exactly the payloads the trace exists to preserve.
> Recall is essentially unaffected: random base64url of 20+ characters contains a digit with
> probability ≈0.98.

（单靠 Shannon 熵会在普通源码上误报
（`getUserAuthenticationTokenFromRequestHeaders` 的分数是 4.08 bit/字符），
而 agent trace 大部分是源码 —— 没有这层守卫的规则会**恰好破坏 trace 存在的意义所要保全的 payload**。
召回率基本不受影响：20+ 字符的随机 base64url 含数字的概率约 0.98。）

**PNG 豁免是最长的一段** —— 值得完整讲，因为它是"豁免一个规则"这件事的教科书案例。

上游先枚举了**所有被堵死的绕过方式**：

> - the media type, so `data:image/png;base64,<credential>` bought one
> - the signature, so `iVBORw0KGgo<credential>` bought one
> - the framing, so `signature + IHDR + IDAT{<credential>} + IEND` with self-consistent lengths bought one
> - a *valid* container, so a 1×1 image with the credential in a `tEXt` chunk bought one,
>   and a real screenshot with the credential appended inside `IDAT` past the end of the zlib stream
>   bought one, and flipping IHDR's interlace byte skipped the size check altogether

（媒体类型、PNG 签名、帧结构、甚至一个**合法的**容器 —— 都能买到豁免。）

最终规则窄到只剩一条：

> **every chunk has to be a chunk whose bytes the exemption can account for.**
> Structure (`IHDR`, `IEND`), the pixel stream (`IDAT`), and a short list of fixed-size ancillary
> chunks each held to its spec length, with every chunk's CRC checked so its four CRC bytes are
> not four more of the caller's.

（**每一个 chunk 都必须是豁免能"记账"的 chunk。**）
其他一切（`tEXt`、`iTXt`、`zTXt`、`iCCP`、`PLTE`、未知类型）都会让整段失去豁免资格。

而且它把 **JPEG 明确踢出去了**：

> **PNG only.** JPEG was here and is gone. Its ancillary segments (`COM`, `APPn`) carry arbitrary bytes,
> its entropy-coded scan cannot be told from a credential without a full Huffman decode — so a JPEG
> exemption can only ever mean "a marker chain that closes", which is framing, which is what this file
> kept getting wrong.

（**只支持 PNG。** JPEG 曾在这里，现在没有了。）

最后一个诚实的边界声明：

> What this still does not claim: a secret written into the pixels themselves is not detectable here,
> and no content rule could be — a stored-mode deflate block whose "pixels" are a credential
> inflates to the declared size like any other. The line is that the payload has to be a picture;
> a picture cannot be proved innocent.

（这里仍然不声称：写进像素本身的密钥在这里检测不到，任何内容规则都做不到 ——
一个 stored-mode deflate 块，其"像素"是一个密钥，会像其他任何东西一样膨胀到声明的大小。
这条线是：payload 必须**长得像**一张图片；而一张图片无法被证明清白。）

以及一句必须读的免责：

> Redaction is best-effort mitigation, not a guarantee. A trace is sensitive material.

（脱敏是尽力而为的缓解，不是保证。**一条 trace 是敏感材料。**）

### 3.8 Adapter 契约：10 项自检

最后一个我觉得很值得学的机制：`packages/adapters/src/contract.ts` 定义了一套
**adapter 必须通过的 10 项契约检查**：

```typescript
export const CONTRACT_CHECKS = [
  'id-format',
  'detect-resolves',
  'prepare-shape',
  'redirects-model-traffic',
  'no-invented-keys',
  'no-ctx-mutation',
  'deterministic',
  'no-foreign-paths',
  'harness-versions',
  'artifacts-resettable',
] as const;
```

它要解决的问题，注释写得非常清楚：

> Adapters break silently. A harness renames the variable it reads for its API origin, the adapter
> keeps setting the old one, and every run still *looks* fine — the agent answers, the exit code is
> zero, and the trace is empty. Each check below exists because breaking it produces exactly that
> shape of failure: nothing to see until a user files a confusing bug.

（Adapter 会**静默**坏掉。某个 harness 改了它读 API 源地址的环境变量名，
adapter 还在设旧的那个，于是每一次运行**看起来都正常** —— agent 有回答，退出码是 0，
**而 trace 是空的**。下面每一项检查都存在，是因为破坏它产生的正是那种失败形态：
在用户提交一个令人困惑的 bug 之前，什么都看不出来。）

**"trace 是空的但退出码是 0"** —— 这是所有 harness 集成里最难查的一类 bug。
上游为此做了一件很聪明的事：`redirects-model-traffic` 这项检查**不只检查 `ANTHROPIC_BASE_URL`
和 `OPENAI_BASE_URL`**，而是用正则 `/(?:_BASE_URL|_API_BASE|_HOST)$/` 匹配**任何**长得像 API 源地址的变量：

> `_HOST` is in the set because goose reads `OPENAI_HOST` and `ANTHROPIC_HOST` and neither of the
> `_BASE_URL` spellings for the second — an origin is an origin whatever a harness calls it, and a
> pattern that only knew two spellings would have let an adapter point one at the provider while
> the checks reported it redirected.

（`_HOST` 在集合里是因为 goose 读 `OPENAI_HOST` 和 `ANTHROPIC_HOST`，后者两种 `_BASE_URL` 写法都没有 ——
**源地址就是源地址，不管 harness 怎么叫它**；只认两种写法的模式会让 adapter 把一个指向了 provider，
而检查却报告"已重定向"。）

同样地，`no-invented-keys` 检查 adapter **不能伪造密钥**。
这一项直接对应 §3.3 提到的那条实测坑：

> Claude Code under a subscription login authenticates with its **own** `authorization: Bearer` header
> and ignores an injected `ANTHROPIC_API_KEY`. So the proxy forwards auth headers upstream verbatim
> while never writing them to the trace.

（用订阅登录的 Claude Code 用**自己的** `authorization: Bearer` 头认证，
并忽略注入的 `ANTHROPIC_API_KEY`。所以代理把认证头原样转发给上游，
同时**绝不把它们写进 trace**。）

---

## 四、横向对比：三个同类项目的设计差异

选对比对象时我特意避开了两个"看起来同类"的项目：
**Langfuse / Opik** 这类可观测性平台（问题层级完全不同 —— 它们回答"花了多少"，
不回答"为什么这么做"），以及 **Temporal / Restate** 这类 durable execution 引擎
（它们保证的是**任务不丢**，不是**运行可复现**）。

真正值得对比的是三个同样在做"让 Agent 运行可以被重现"的项目：

### 4.1 对比表

| 维度 | **OrcaReplay** | **Chidori** | **Shepherd** |
|------|---------------|-------------|-------------|
| **核心命题** | 模型的**每一次交互**都可以被录制与重放 | 宿主调用可以写成**可持久化的日志** | 执行过程可以**逆向回滚** |
| **记录粒度** | 模型请求/响应、工具调用、MCP、shell、文件系统 | host call（沙箱能力注入的边界） | 执行轨迹（overlayfs 写时复制） |
| **重放的确定性来源** | **不调模型** —— 从 trace 取答案 | 从 journal 恢复执行状态 | 从轨迹逆向执行 |
| **面对不确定性** | **四级匹配阶梯 + divergence 事件** | 不涉及（不重放模型决策） | 不涉及（不重放模型决策） |
| **规范载体** | 独立 normative spec + JSON Schema（CC BY 4.0） | 实现内嵌 | 论文 + 实现 |
| **不精确时怎么办** | **绝不允许静默近似**，必须记录 | — | — |
| **跨厂商能力** | 16 个 adapter（Claude Code / Codex / Cursor / Hermes / OpenClaw / Qwen …） | 框架内 | 框架内 |

### 4.2 设计哲学上的三点分歧

**分歧一：OrcaReplay 承认"精确重放不可能"，另外两个不承认。**

Chidori 的 host-call journal 和 Shepherd 的执行轨迹都假设**执行本身是确定的**，
不确定的只有"进程会不会死"。它们的 journal / trace 记录的是**确定性执行**的证据。

OrcaReplay 面对的是另一个问题：**决策本身**由一个不确定的模型做出。
所以它必须发明一整套"近似分级 + 强制记录"的机制。

**这是两类完全不同的工程问题**，混淆它们是最常见的错误：
- Chidori 解决的是"**进程死了怎么继续**" → 需要 journal + safepoint
- OrcaReplay 解决的是"**这次决策为什么是这样**" → 需要 trace + 匹配阶梯

**分歧二：OrcaReplay 把不确定性写进了规范，Shepherd 把它写进了实现。**

规范 §4 用 MUST 措辞定义了每一级：

> Implementations MUST match using this ladder and MUST record which rung matched.

并且在 §4 末尾补了一条：

> Distance MUST be measured per field rather than over the serialized body as a whole.

**规范性文档能被别人实现** —— 这就是它用 CC BY 4.0 授权的原因。
换句话说，OrcaReplay 想让"Agent 回放"成为一个**协议**，而不是一个产品。

对比之下，Shepherd 的对应机制在代码和论文里，实现者要复刻就得读源码。

**分歧三：OrcaReplay 拒绝"改你的 agent"，Shepherd 和 Chidori 都需要你适配它。**

OrcaReplay 的采集点是代理 + shim，agent 侧零侵入 —— 这是它能同时支持 16 个 harness 的根本原因。
（代价是：它看不到非模型 HTTP，而且工具结果晚一轮、且是 harness 渲染过的版本。）

Chidori 的 host call 是**它自己**定义的边界，Shepherd 的 overlayfs 是**它自己**的沙箱。
它们能拿到更精确的语义，代价是**你得用它们的框架**。

**这就是一个清晰的工程权衡表：**

| 你更看重 | 选谁 |
|---------|-------|
| 跨 harness、不改代码、能对比不同模型 | **OrcaReplay** |
| 进程死了能精确恢复、控制流可见 | **Chidori** |
| 执行可回滚、可分叉、可审计 | **Shepherd** |
| 精确重放一个**已经跑过**的决策 | **OrcaReplay**（唯一） |
| 重放一个**未来的**执行 | **Chidori / Shepherd** |

### 4.3 一个值得单独说的地方：Adapter 契约检查

三个项目里只有 OrcaReplay 做了"**adapter 契约自检**"这件事。

原因也很实在：**adapter 会静默坏掉**，而静默坏掉的形态是"退出码 0 但 trace 是空的"。
Chidori 和 Shepherd 都不需要这个机制，因为它们没有"支持 16 个第三方 harness"这个需求 ——
**多厂商适配的代价就是需要契约测试**。

---

## 五、设计哲学分析：它符合哪些 Harness 原则？

博客规范要求每篇深度文都要有一节设计哲学分析 —— 特别要回答
"写了多少'聪明但终将被淘汰'的代码"（Bitter Lesson 判据）。

### 5.1 极简性：三层采集 + 一个匹配器，没有别的

整个项目的"聪明"部分集中在两个文件：`matching.ts`（49,595 字符）和
`redaction.ts`（37,741 字符）。其余 11 个 package 大部分是 plumbing。

这个比例本身就是一种设计声明：**把复杂度集中在"策略"层，把"机制"层做薄。**
对照来看，很多 Agent 框架是把复杂度均匀撒在每一层的，结果每一层都半吊子。

更值得注意的是它**不做什么**：

- 不做 HTTP 转发（代理只匹配 `/v1/messages` 和 chat-completions 路径，其余一律 404）
- 不做非模型 HTTP 捕获（`net.request` 在格式里保留了，但没有 writer 会发它）
- 不做 CA 模式（架构文档原话：*"There is no CA mode, opt-in or otherwise.
  Nothing in the tree generates a certificate, terminates TLS or touches a trust store."*）
- 不做通用 JS 沙箱（那是 Chidori 的活）

**架构文档甚至解释了"不做"的理由**：

> The proxy is an origin server, not a forward proxy: it matches `/v1/messages` and the
> chat-completions paths, answers everything else with a 404, and registers no `CONNECT` handler —
> so pointing a child's `HTTPS_PROXY` at it would get its tunnel request dropped rather than recorded.
> Out of scope for v0, and with no partial capture to misread.

（代理是一个 origin server，不是正向代理：它只匹配 `/v1/messages` 和 chat-completions 路径，
其他一切返回 404，也不注册 `CONNECT` 处理器 —— 所以把子进程的 `HTTPS_PROXY` 指向它，
会得到一个被丢弃而不是被记录的隧道请求。v0 范围之外，而且**没有会被误读的半吊子采集**。）

最后这半句是关键：**"部分捕获"比"不捕获"更危险**。
一个只录到了一半的 trace 会让分析者得出错误结论，而"没录到"至少是诚实的。

### 5.2 可拆卸性：机制与策略分离得相当彻底

按博客规范，这一节要专门回答"Hooks 设计是否做到机制和策略分离"。

OrcaReplay 没有传统意义上的 hook 机制，但**它的分层本身就是一种策略/机制分离**：

| 层 | 性质 | 可替换性 |
|---|------|---------|
| 匹配阶梯（4 级 + 折叠规则 + 距离度量） | **机制** | 改了就变了语义，无法局部替换 |
| 折叠策略（摘要折叠 / 图片折叠 / scaffolding 折叠） | **策略** | 每一条都是独立函数，可单独调整 |
| 容差常量（2% / 512 / 15% / LOOKAHEAD=8） | **策略** | 全部是具名常量，改一行就生效 |
| 脱敏规则集（6 条具名规则 + 熵检测 + PNG 豁免） | **策略** | 按顺序匹配，可增删 |
| Trace 格式（28 种事件类型） | **机制** | 规范定义，跨实现必须一致 |

**关键证据**：容差常量全部是具名的、带解释的顶层常量
（`MINOR_DISTANCE_RATIO` / `ASK_DRIFT_RATIO` / `ASK_DRIFT_MAX` / `LOOKAHEAD`），
而不是散落在 `if` 语句里的魔数。这意味着调参不需要读算法。

### 5.3 Bitter Lesson 判据：多少代码是"聪明但终将被淘汰"的？

这是最值得仔细算的一笔账。我的判断是**比例很低，但原因值得说清楚**。

**不会被淘汰的部分（占大头）：**

- 代理层：模型 API 是无状态的这件事**永远不会变**，只要 LLM 是无状态的，
  "代理能看到完整对话"这个观察就永远成立
- 内容寻址：因为模型每轮重发全量对话，"trace 必须去重否则 O(n²)"这个约束**永远成立**
- 匹配阶梯本身：不确定性永远存在，所以"分级 + 强制记录"这个结构**永远需要**
- 脱敏：只要 trace 里有明文密钥就危险，**永远需要脱敏**

**可能会被淘汰的部分（占小头，但存在）：**

- **16 个具体 harness 的 adapter**。Claude Code 改了环境变量名、Codex 改了 base URL 的读法，
  adapter 就会坏 —— 上游的契约检查（10 项）正是为了**快速发现**这种坏掉，
  但修复本身是持续投入。
- **`agent.*` / `graph.*` 事件类型依赖 harness 自愿上报**。如果某天 Agent 生态收敛出一套
  标准的 harness 回调接口，这部分可能被官方 SDK 取代。
- **PNG 豁免的那套 chunk 校验**。这是一段相当精细的格式知识 ——
  它的价值来自"PNG 是 agent 截图的主要格式"这个事实，如果 agent 生态转向 JPEG，
  这段代码的价值会大幅下降（而上游正是因为 JPEG 无法可靠校验，**主动把它删了**）。

**我的判断**：这个项目的"Bitter Lesson 违背度"很低，因为它的复杂度集中在
**协议与契约**上，而不是集中在"聪明地猜模型要什么"上。
具体来说，它**没有**试图用 LLM 去预测请求的相似度、没有被训练出来的 embedding 模型、
没有"用一次 LLM 调用判断两个请求是否等价"。

它用的是**确定性哈希 + 结构化距离**。**这是对的** —— 一个调试工具如果自己也会出错、
而且出错时不可复现，那它凭什么让你相信它的结论？

### 5.4 模型无关性

规范里有一处细节很能说明问题 —— 事件类型 `route.decision` 的定义：

> A gateway chose a model. **Generic** — any gateway may emit it.

（网关选了一个模型。**通用的** —— 任何网关都可以发这个事件。）

"任何网关"这四个字说明作者在设计协议时**没有绑定 OrcaRouter 自己**。
尽管项目是 OrcaRouter 团队做的，格式里没有任何一处要求"必须用我们的网关"。

同样地，`adapter` 层支持 `generic-openai`（任何 OpenAI 兼容的 harness 都能用），
以及一个 `exec` adapter（任意 CLI）。

**这正是"模型无关性"的正确实现方式**：不是加一个 `provider` 枚举，
而是让格式本身对 provider 开放。

---

## 六、优缺点分析

按博客规范，左右两栏分别是"架构简洁性 / 扩展性 / 易用性"和"性能 / 复杂度 / 维护性"。

### 6.1 左侧：架构简洁性 / 扩展性 / 易用性

| 维度 | 评价 | 依据 |
|------|------|------|
| **架构简洁性** | ✅ 优秀 | 核心观察只有一句（模型 API 无状态 → 代理能看到全部）；格式用现成的 git plumbing 做文件系统层，100 行换四件事；13 个 workspace 包，职责清晰（`core` / `proxy` / `schema` / `adapters` / `mcp-shim` / `shell-shim` / `fs-capture` / `viewer` / `plugin-api` / `providers` / `cli` / `node-instrument`） |
| **扩展性** | ✅ 优秀 | 规范层与实现层分离，加新 harness 只需写一个 adapter + 过 10 项契约检查；规范用 CC BY 4.0 授权，明确欢迎第三方实现；`packages/plugin-api` 是公开的扩展点 |
| **易用性** | ✅ 好 | 三个命令上手（`orca record claude` / `orca replay last` / `orca replay last --from 4 --model claude-haiku-4-5 --ui`）；`orca quickstart` 一条命令自带样例项目；不需要改 agent，只设两个环境变量 |

### 6.2 右侧：性能 / 复杂度 / 维护性

| 维度 | 评价 | 依据 |
|------|------|------|
| **性能** | ✅ 好 | 精确匹配走哈希索引（`#byStrictHash`），不是 O(n) 扫描 —— 上游明说这是为了"一个几千个请求的流水线"；PNG 豁免的 chunk 遍历 0.2 ms + inflate 1.2 ms，对比 base64 解码本身的 55 ms；内容寻址让 trace 在新增内容上是 O(n) |
| **复杂度** | ⚠️ 高 | `matching.ts` 49,595 字符，`redaction.ts` 37,741 字符。**这是为了消除"静默近似"付出的复杂度**，而且大部分复杂度在注释里 —— 那些注释是复杂度账单，不是复杂度本身。但对使用者来说，"理解为什么我的回放停在 rung 3"仍需要读完这 800 行 |
| **维护性** | ⚠️ 中等 | 规范版本 `0.1.0`（Draft）、schema `0.3.0`，说明**格式还在演进**；16 个 adapter × 10 项契约检查 = 160 个需要持续跟进的检查点，每个 harness 升级都可能打破其中一项；项目 2026-08-29 建仓、8 contributors、2026-10-01 后无提交 —— **目前处于"设计成熟、生态未起"的阶段** |

### 6.3 我认为最值得学的三个设计决策

**① 把"不确定性"变成可审计的等级，而不是变成静默的猜测。**

这是本文反复强调的那条主线。多数工具的做法是"匹配不上就换个近似的"，
而 OrcaReplay 的做法是"**匹配不上就降级并记录降到了哪一级**"。
这跟 distributed tracing 里的 exemplar sampling 是同一个思路：
**你可以采样，但必须知道你在采样。**

**② 规范与实现的权威关系是单向的。**

> TypeScript and Python types are *generated from or verified against* the schema, never the reverse.

上游还专门为此加了测试（`test/schema-parity.test.ts` 证明常量数组等于 schema 枚举）。
而且它**还**踩过这个坑并留下注释（前面引过的 `MATCH_RUNGS` 漂移案例）——
**这说明作者知道"靠自律会漂移"，所以用测试把它钉住。**

**③ "我留了个洞"敢写进注释。**

`commit: 4f2a…` vs `commit: 9911…` 那个残留，上游没有假装堵上，
而是写清楚"这窄到可以写下来并留下"。
再加上"一张图片无法被证明清白"和"脱敏是尽力而为，不是保证"——
**这种明确的边界声明，比"我们做了 X 项防护"更有说服力。**

---

## 七、从零搭建启示：我的最小可行实现是什么？

如果我要自己搭一个"Agent 运行录制 + 回放"的东西，**最小可行实现（MVP）**是什么？

### 7.1 必须有的五件东西

| # | 组件 | 为什么必须有 | 最小实现 |
|---|------|------------|---------|
| 1 | **代理层** | 唯一能拿到"模型看到的完整对话"的地方 | 一个反向代理，读 `ANTHROPIC_BASE_URL`，把请求体 tee 到 `events.jsonl` |
| 2 | **内容寻址存储** | 模型每轮重发全量对话，不寻址就是 O(n²) | `sha256` + `blobs/<ab>/<digest>`，超过 4 KB 就外置 |
| 3 | **脱敏层** | trace 里有明文密钥 = 事故 | 认证头硬编码剥离 + 高熵字符串（要求混合字母表）替换成 `<secret:kind:hash8>` |
| 4 | **匹配阶梯** | 精确重放物理上不可能 | 4 级：规范哈希 → 折叠后相同 → 同问题异历史 → 停下报告 |
| 5 | **divergence 记录** | "不静默近似"的载体 | 每次降级往 `events.jsonl` 写一条 `divergence` 事件，带级别和距离 |

**可以暂时省略的**（我按优先级排）：

- ❌ MCP shim（先用协议层重建工具调用，够用）
- ❌ PATH shim（先从协议层拿命令和合并输出）
- ❌ shadow git index（先用整目录 tar 快照，够用）
- ❌ Viewer UI（先 `jq` 读 `events.jsonl`）
- ❌ TLS 拦截（先只支持能改 base URL 的 harness）
- ❌ fork / compare（先把单次回放做对）
- ❌ 跨 provider 转换（先把同 provider 重放做对）

### 7.2 我会先踩的四个坑

**坑 1：脱敏占位符的摘要忘了加盐 → rung 1 永远够不着。**

如果摘要用固定 salt，录制侧和重放侧的占位符摘要相同，rung 1 反而能匹配 ——
但这就等于"短密钥可以被暴力破解出原文"（摘要可枚举）。
正确做法是**按 run 加盐**，然后在 rung 1 以下把摘要折叠掉、只比较"种类"。

**坑 2：用整段 body 求距离 → rung 2 永远不触发。**

这是我实测最容易犯的错。上游的实测数字是 **16 字符差异 → 217,568 距离**。
必须逐字段（`leafDistance`），并且对字符串叶子还要逐行（`textDistance`）。

**坑 3：rung 2 的容差预算取自原始问题而不是去掉 reminder 的问题。**

上游原话：*"这是 review 在这里抓到的第一件事。"*
2000 字符的 reminder 会把预算抬到 40，而两个真正不同的问题之间只差 6 个字符 ——
**换一个问题的请求会被发上一个问题的答案**。

**坑 4：精确匹配优先于近似匹配 —— 顺序反了就灾难。**

对于"文档放 system prompt"的抽取式 prompt，任何两个不同段落都是 `sameAsk`。
先取近似匹配 = 一个文档拿到另一个文档的答案，**而且运行退出码是 0**。

### 7.3 完整 Python MVP

下面这个 MVP 从上游的 `packages/proxy/src/matching.ts`、`packages/core/src/redaction.ts`
和 `spec/orca-trace-v0.md` §4 抽离出核心机制，**刻意保留全部不变量、砍掉全部外围**。

> **关于篇幅**：它有 **909 行**，比本系列惯常的 200–300 行 MVP 长得多。
> 原因是这个机制本身**无法压缩** —— 四级阶梯每级各有前置条件，
> 折叠逻辑有三种（占位符摘要 / 图片 payload / harness scaffolding），
> 而每种折叠都有自己的"不能折叠什么"的反向约束。
> 砍掉任何一条都会让"回放绝不允许静默近似"这条原则出现漏洞，
> **所以我选择让它长，而不是让它漏。**

运行它，你会看到 8 个场景各自落在哪一级阶梯上：

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
OrcaReplay 复刻 MVP —— 回放匹配阶梯（Replay Matching Ladder）

从 Continuum-AI-Corp/OrcaReplay 的三个源文件抽离出的核心机制：
  - packages/proxy/src/matching.ts   （匹配阶梯 / 折叠 / 距离度量）
  - packages/core/src/redaction.ts    （占位符形态与熵检测原则）
  - spec/orca-trace-v0.md            §4 Divergence（规范性阶梯定义）

保留的不变量：
  1. rung 1 = 规范哈希精确匹配（不做任何折叠）
  2. rung 2 = 折叠后逐字段相同，或"同一个问题 + 周边小漂移"
  3. rung 3 = 同一个问题但历史不同（上下文压缩典型形态）
  4. rung 4 = 不匹配 —— 必须停下来报告，绝不静默近似
  5. 逐级下降必须产生 divergence 事件

砍掉的部分：HTTP 代理、TLS 拦截、MCP shim、PATH shim、blob 落盘、
Viewer UI、Python/TS 双语言绑定、fork / compare 子命令。
"""
from __future__ import annotations

import hashlib
import json
import re
from dataclasses import dataclass, field
from typing import Any

# ---------------------------------------------------------------------------
# 常量：对应上游 packages/schema/src/constants.ts
# ---------------------------------------------------------------------------

INLINE_PAYLOAD_LIMIT = 4096

#: rung 2 允许的差异占请求自身大小的比例（上游 MINOR_DISTANCE_RATIO）
MINOR_DISTANCE_RATIO = 0.15

#: "问题"允许的漂移比例与绝对上限（上游 ASK_DRIFT_RATIO / ASK_DRIFT_MAX）
ASK_DRIFT_RATIO = 0.02
ASK_DRIFT_MAX = 512

#: 占位符形态：<secret:kind:hash8>，摘要按 run 加盐（上游 §5）
PLACEHOLDER_DIGEST = re.compile(r"(<secret:[a-z0-9_]+):[0-9a-f]{8}>")

#: harness 注入的上下文块（上游 SYSTEM_REMINDER）
SYSTEM_REMINDER = re.compile(r"<system-reminder>[\s\S]*?</system-reminder>")

#: 每次请求都会重生成的 token（上游 VOLATILE）
VOLATILE: tuple[tuple[re.Pattern[str], str], ...] = (
    (re.compile(r"<secret:[a-z0-9_]+>", re.I), "<volatile>"),
    (re.compile(r"[0-9a-z]{0,12}_?[0-9a-f]{16,}", re.I), "<volatile>"),
    (
        re.compile(
            r"[A-Z][a-z]{2} [A-Z][a-z]{2} [0-9]{1,2} [0-9]{4} [0-9]{2}:[0-9]{2}:[0-9]{2} "
            r"GMT[+-][0-9]{4}( \([^)]*\))?"
        ),
        "<volatile>",
    ),
    (
        re.compile(
            r"[0-9]{4}-[0-9]{2}-[0-9]{2}[T ][0-9]{2}:[0-9]{2}:[0-9]{2}"
            r"(\.[0-9]+)?(Z|[+-][0-9]{2}:?[0-9]{2})?"
        ),
        "<volatile>",
    ),
    (re.compile(r"[0-9]{1,2}:[0-9]{2}(:[0-9]{2})?"), "<volatile>"),
)

#: `Label: value` 行（上游 LABELLED_FIELD）
LABELLED_FIELD = re.compile(
    r"^([ \t]*[^\s:][^:\n]{0,63}:[ \t]*)([^\n]*[^\s \t])[ \t]*$", re.MULTILINE
)

#: 判定一个 reminder 块"是不是 scaffolding"的最小稳定字符数
SCAFFOLD_MIN_STABLE = 64

#: 每个请求都会变的元数据（上游 VOLATILE_METADATA）
VOLATILE_METADATA = frozenset(
    {
        "request_id",
        "user_id",
        "session",
        "session_id",
        "trace_id",
        "idempotency_key",
        "timestamp",
    }
)


# ---------------------------------------------------------------------------
# 数据模型
# ---------------------------------------------------------------------------


@dataclass
class CanonicalRequest:
    """一个模型请求的规范化形态（上游 CanonicalRequest 的 Python 影子）。"""

    model: str
    messages: list[dict[str, Any]]
    system: str | None = None
    tools: list[dict[str, Any]] = field(default_factory=list)
    max_tokens: int | None = None
    temperature: float | None = None
    top_p: float | None = None
    stop: list[str] | None = None
    metadata: dict[str, Any] | None = None


@dataclass
class Divergence:
    """一次"没完全对上"的记录。上游 Divergence。"""

    level: str  # 'minor' | 'major'
    rung: int
    detail: str
    distance: int


@dataclass
class MatchResult:
    """匹配结果。上游 MatchResult。"""

    matched: bool
    rung: int
    index: int
    divergence: Divergence | None = None
    reason: str | None = None
    skipped: int = 0
    reordered: bool = False


# ---------------------------------------------------------------------------
# 规范化 / 折叠（上游 normalizeRequest / foldPlaceholders / foldImages）
# ---------------------------------------------------------------------------


def _sort_keys(value: Any) -> Any:
    if isinstance(value, list):
        return [_sort_keys(v) for v in value]
    if isinstance(value, dict):
        return {k: _sort_keys(value[k]) for k in sorted(value.keys())}
    return value


def _normalize_content(c: dict[str, Any]) -> dict[str, Any]:
    kind = c.get("type")
    if kind == "tool_use":
        # tool_use id 每次调用都变，但不影响答案 —— 剔除 id，保留 name 与 input
        return {"type": kind, "name": c.get("name"), "input": c.get("input")}
    if kind == "tool_result":
        return {
            "type": kind,
            "content": c.get("content"),
            "is_error": c.get("is_error", False),
        }
    if kind == "image":
        return {"type": kind, "media_type": c.get("media_type"), "data": c.get("data")}
    return {"type": kind, "text": c.get("text")}


def normalize_request(req: CanonicalRequest) -> dict[str, Any]:
    """把请求归约成"决定模型答案的那部分"（上游 normalizeRequest）。"""
    metadata = None
    if req.metadata:
        kept = {
            k: v
            for k, v in sorted(req.metadata.items())
            if k not in VOLATILE_METADATA
        }
        metadata = kept or None
    return _sort_keys(
        {
            "model": req.model,
            "system": req.system if req.system is not None else None,
            "messages": [
                {
                    "role": m.get("role"),
                    "content": [_normalize_content(c) for c in m.get("content", [])],
                }
                for m in req.messages
            ],
            # 工具顺序不携带信息 —— 排序
            "tools": sorted(
                [
                    {
                        "name": t.get("name"),
                        "description": t.get("description"),
                        "input_schema": t.get("input_schema"),
                    }
                    for t in (req.tools or [])
                ],
                key=lambda t: (t.get("name") or ""),
            ),
            "max_tokens": req.max_tokens,
            "temperature": req.temperature,
            "top_p": req.top_p,
            "stop": req.stop,
            "metadata": metadata,
        }
    )


def _map_strings(value: Any, f) -> Any:
    if isinstance(value, str):
        return f(value)
    if isinstance(value, list):
        return [_map_strings(v, f) for v in value]
    if isinstance(value, dict):
        return {k: _map_strings(v, f) for k, v in value.items()}
    return value


def _fold_placeholders(text: str) -> str:
    """把 <secret:kind:hash8> 折叠成 <secret:kind> —— 只保留"是哪一类密钥"（上游）。"""
    return PLACEHOLDER_DIGEST.sub(r"\1>", text)


def _fold_images(form: dict[str, Any]) -> dict[str, Any]:
    """把图片 payload 置空 —— 重放时像素必然不同（上游 foldImages）。"""
    messages = []
    for m in form.get("messages", []):
        content = [
            {**c, "data": ""} if c.get("type") == "image" else c
            for c in m.get("content", [])
        ]
        messages.append({**m, "content": content})
    return {**form, "messages": messages}


def _count_images(form: dict[str, Any]) -> int:
    n = 0
    for m in form.get("messages", []):
        for c in m.get("content", []):
            if c.get("type") == "image":
                n += 1
    return n


def _count_placeholders(value: Any) -> int:
    n = 0

    def _count(s: str) -> str:
        nonlocal n
        n += len(PLACEHOLDER_DIGEST.findall(s))
        return s

    _map_strings(value, _count)
    return n


def comparable_request(req: CanonicalRequest) -> dict[str, Any]:
    """rung 2 以下比较的形态：折叠占位符摘要 + 折叠图片 payload（上游）。"""
    normalized = normalize_request(req)
    return _fold_images(_map_strings(normalized, _fold_placeholders))


def canonical_hash(req: CanonicalRequest) -> str:
    """rung 1 用的规范哈希（不折叠 —— 精确就是精确）（上游 canonicalHash）。"""
    body = json.dumps(
        normalize_request(req), sort_keys=True, separators=(",", ":"), ensure_ascii=False
    )
    return hashlib.sha256(body.encode("utf-8")).hexdigest()


# ---------------------------------------------------------------------------
# 距离度量（上游 leafDistance / textDistance / spanDistance）
# ---------------------------------------------------------------------------


def _weight(value: Any) -> int:
    return len(json.dumps(value if value is not None else None, ensure_ascii=False))


def _span_distance(a: str, b: str) -> int:
    if a == b:
        return 0
    max_len = min(len(a), len(b))
    prefix = 0
    while prefix < max_len and a[prefix] == b[prefix]:
        prefix += 1
    suffix = 0
    while suffix < max_len - prefix and a[len(a) - 1 - suffix] == b[len(b) - 1 - suffix]:
        suffix += 1
    return max(len(a), len(b)) - prefix - suffix


def _text_distance(a: str, b: str) -> int:
    """行内比较 —— 整段 body 的最长公共前后缀会把中间的全算成变化（上游）。"""
    if a == b:
        return 0
    la, lb = a.split("\n"), b.split("\n")
    if len(la) == len(lb) and len(la) > 1:
        return sum(_span_distance(x, y) for x, y in zip(la, lb))
    return _span_distance(a, b)


def _leaf_distance(a: Any, b: Any) -> int:
    """逐字段求距离，而不是对整段 body 求距离（上游 leafDistance）。"""
    if a == b:
        return 0
    if isinstance(a, list) and isinstance(b, list):
        total = 0
        shared = min(len(a), len(b))
        for i in range(shared):
            total += _leaf_distance(a[i], b[i])
        for i in range(shared, len(a)):
            total += _weight(a[i])
        for i in range(shared, len(b)):
            total += _weight(b[i])
        return total
    if isinstance(a, dict) and isinstance(b, dict):
        total = 0
        for key in set(a.keys()) | set(b.keys()):
            if key not in a:
                total += _weight(b[key])
            elif key not in b:
                total += _weight(a[key])
            else:
                total += _leaf_distance(a[key], b[key])
        return total
    if isinstance(a, str) and isinstance(b, str):
        return _text_distance(a, b)
    return max(_weight(a), _weight(b))


# ---------------------------------------------------------------------------
# "问题"提取与 scaffolding 折叠（上游 withoutVolatility / foldScaffolding）
# ---------------------------------------------------------------------------


def _fold_scaffolding(block: str) -> str:
    """只折叠"确实是 harness 重新生成的字段值"，不折叠问题本身（上游）。"""
    stable = block
    for pattern, _ in VOLATILE:
        stable = pattern.sub("", stable)
    if len(stable) < SCAFFOLD_MIN_STABLE:
        return block

    def _replace(match: re.Match[str]) -> str:
        label, field = match.group(1), match.group(2)
        for pattern, _ in VOLATILE:
            whole = re.compile(f"^(?:{pattern.pattern})$", re.I)
            if whole.match(field):
                return f"{label}<volatile>"
        return match.group(0)

    return LABELLED_FIELD.sub(_replace, block)


def _without_volatility(value: Any) -> Any:
    return _map_strings(
        value, lambda s: re.sub(SYSTEM_REMINDER, _fold_scaffolding, s)
    )


def _without_reminders(value: Any) -> Any:
    return _map_strings(value, lambda s: re.sub(SYSTEM_REMINDER, "", s))


def _trailing_message(form: dict[str, Any]) -> Any:
    messages = form.get("messages", [])
    return messages[-1] if messages else None


def _message_count(form: dict[str, Any]) -> int:
    return len(form.get("messages", []))


def ask_distance(live: dict[str, Any], recorded: dict[str, Any]) -> float:
    """问题本身的漂移距离 —— reminder 的重新生成不算问题变化（上游）。"""
    a, b = _trailing_message(live), _trailing_message(recorded)
    if a is None or b is None:
        return 0.0 if a == b else float("inf")
    return float(_leaf_distance(_without_volatility(a), _without_volatility(b)))


def ask_tolerance(recorded: dict[str, Any]) -> float:
    """问题的容差 = 问题自身大小的 2%，且不超过 512 字符（上游 askTolerance）。"""
    ask = _trailing_message(recorded)
    if ask is None:
        return 0.0
    return min(_weight(_without_reminders(ask)) * ASK_DRIFT_RATIO, ASK_DRIFT_MAX)


def _without_tool_output(form: dict[str, Any]) -> dict[str, Any]:
    """把 tool_result 的正文清空 —— 工具会真的重跑，输出必然带新的时间戳（上游）。"""
    messages = []
    for m in form.get("messages", []):
        content = [
            {**c, "content": ""} if c.get("type") == "tool_result" else c
            for c in m.get("content", [])
        ]
        messages.append({**m, "content": content})
    return {**form, "messages": messages}


def _folded_note(secrets: int, images: int) -> str:
    parts = []
    if secrets > 0:
        parts.append(
            f"{secrets} redacted {'value' if secrets == 1 else 'values'}, "
            "whose digests are salted per run"
        )
    if images > 0:
        parts.append(
            f"{images} {'image' if images == 1 else 'images'}, "
            "whose pixels are not compared below rung 1"
        )
    return " and ".join(parts) if parts else "nothing this matcher can name"


# ---------------------------------------------------------------------------
# 匹配器（上游 RequestMatcher）
# ---------------------------------------------------------------------------


class RequestMatcher:
    """按阶梯匹配一个实时请求与录制请求序列。"""

    def __init__(self, recorded: list[CanonicalRequest]) -> None:
        self._recorded = recorded
        normalized = [normalize_request(r) for r in recorded]
        self._strict = [self._hash(n) for n in normalized]
        self._comparable = [_fold_images(_map_strings(n, _fold_placeholders)) for n in normalized]
        self._secrets = [_count_placeholders(n) for n in normalized]
        self._images = [_count_images(n) for n in normalized]
        self._by_strict: dict[str, list[int]] = {}
        for index, h in enumerate(self._strict):
            self._by_strict.setdefault(h, []).append(index)
        self._cursor = 0
        self._deferred: list[int] = []

    @staticmethod
    def _hash(value: Any) -> str:
        body = json.dumps(value, sort_keys=True, separators=(",", ":"), ensure_ascii=False)
        return hashlib.sha256(body.encode("utf-8")).hexdigest()

    @property
    def cursor(self) -> int:
        return self._cursor

    def remaining(self) -> int:
        return len(self._recorded) - self._cursor + len(self._deferred)

    def match(self, incoming: CanonicalRequest) -> MatchResult:
        strict_hash = self._hash(normalize_request(incoming))

        # rung 1 快路：光标处逐字节相同
        if self._cursor < len(self._recorded) and self._strict[self._cursor] == strict_hash:
            return self._match_at(incoming, self._cursor)

        # 精确匹配优先于近似匹配（上游：rung 2 的存在是为了"稳定问题周围的漂移"）
        deferred_exact = self._match_deferred(incoming, strict_hash)
        if deferred_exact is not None:
            return deferred_exact
        ahead_exact = self._exact_ahead(strict_hash)
        if ahead_exact is not None:
            return self._skip_to(incoming, ahead_exact)

        if self._cursor >= len(self._recorded):
            held = self._nearest_held(incoming)
            if held is not None:
                return held
            return MatchResult(
                matched=False,
                rung=4,
                index=-1,
                reason=f"recording exhausted after {len(self._recorded)} model requests",
            )

        best = self._nearest(incoming)
        if best is not None:
            if best.index == self._cursor:
                return best
            held = self._match_deferred(incoming, None, best.index)
            if held is not None:
                return held
            return self._skip_to(incoming, best.index)

        return self._match_at(incoming, self._cursor)

    # -- 内部实现 ---------------------------------------------------------

    def _exact_ahead(self, strict_hash: str) -> int | None:
        for index in self._by_strict.get(strict_hash, []):
            if index > self._cursor:
                return index
        return None

    def _near_ahead(self) -> list[int]:
        limit = min(self._cursor + 8, len(self._recorded) - 1)
        return [i for i in range(self._cursor + 1, limit + 1)]

    @staticmethod
    def _rank(result: MatchResult, cursor: int) -> float:
        distance = result.divergence.distance if result.divergence else 0
        return result.rung * 1e12 + distance * 1e3 + abs(result.index - cursor)

    def _nearest(self, incoming: CanonicalRequest) -> MatchResult | None:
        candidates: list[MatchResult] = []
        at_cursor = self._match_at(incoming, self._cursor)
        if at_cursor.matched:
            candidates.append(at_cursor)
        for index in [*self._deferred, *self._near_ahead()]:
            other = self._match_at(incoming, index)
            if other.matched and other.rung <= 2:
                candidates.append(other)
        best: MatchResult | None = None
        for cand in candidates:
            if best is None or self._rank(cand, self._cursor) < self._rank(best, self._cursor):
                best = cand
        return best

    def _nearest_held(self, incoming: CanonicalRequest) -> MatchResult | None:
        best: MatchResult | None = None
        for index in self._deferred:
            other = self._match_at(incoming, index)
            if not other.matched or other.rung > 2:
                continue
            if best is None or self._rank(other, self._cursor) < self._rank(best, self._cursor):
                best = other
        if best is None:
            return None
        return self._match_deferred(incoming, None, best.index)

    def _skip_to(self, incoming: CanonicalRequest, index: int) -> MatchResult:
        later = self._match_at(incoming, index)
        skipped = index - self._cursor
        for i in range(self._cursor, index):
            self._deferred.append(i)
        self._cursor = index + 1
        note = (
            f", holding {skipped} recorded "
            f"{'request' if skipped == 1 else 'requests'} "
            "the replay has not asked for yet"
        )
        if later.rung == 1:
            return MatchResult(
                matched=True,
                rung=1,
                index=later.index,
                skipped=skipped,
                reordered=True,
            )
        return MatchResult(
            matched=True,
            rung=later.rung,
            index=later.index,
            skipped=skipped,
            reordered=True,
            divergence=Divergence(
                level=(later.divergence.level if later.divergence else "minor"),
                rung=later.rung,
                distance=(later.divergence.distance if later.divergence else 0),
                detail=f"{later.divergence.detail if later.divergence else f'matched request {index}'}{note}",
            ),
        )

    def _match_deferred(
        self, incoming: CanonicalRequest, exact_hash: str | None, only: int | None = None
    ) -> MatchResult | None:
        for slot, index in enumerate(list(self._deferred)):
            if only is not None and index != only:
                continue
            if exact_hash is not None and self._strict[index] != exact_hash:
                continue
            held = self._match_at(incoming, index)
            if not held.matched or held.rung > 2:
                continue
            self._deferred.pop(slot)
            if held.rung == 1:
                return MatchResult(
                    matched=True, rung=1, index=held.index, reordered=True
                )
            return MatchResult(
                matched=True,
                rung=held.rung,
                index=held.index,
                reordered=True,
                divergence=Divergence(
                    level=(held.divergence.level if held.divergence else "minor"),
                    rung=held.rung,
                    distance=(held.divergence.distance if held.divergence else 0),
                    detail=(
                        f"{held.divergence.detail if held.divergence else f'matched request {index}'}"
                        ", matched out of the order it was recorded in"
                    ),
                ),
            )
        return None

    def _match_at(self, incoming: CanonicalRequest, index: int) -> MatchResult:
        recorded = self._comparable[index]

        # ---- rung 1：规范哈希精确匹配 --------------------------------
        if self._hash(normalize_request(incoming)) == self._strict[index]:
            return MatchResult(matched=True, rung=1, index=index)

        live = comparable_request(incoming)
        distance = _leaf_distance(live, recorded)
        size = len(json.dumps(recorded, ensure_ascii=False))
        images = self._images[index]

        # ---- rung 2a：折叠后完全相同 --------------------------------
        if distance == 0:
            return MatchResult(
                matched=True,
                rung=2,
                index=index,
                divergence=Divergence(
                    level="minor",
                    rung=2,
                    distance=0,
                    detail=(
                        f"request {index} is identical apart from "
                        f"{_folded_note(self._secrets[index], images)}"
                    ),
                ),
            )

        # ---- rung 2：同一个问题 + 周边小漂移 --------------------------
        ask_drift = ask_distance(live, recorded)
        same_ask = ask_drift <= ask_tolerance(recorded)
        if (
            same_ask
            and _message_count(live) == _message_count(recorded)
            and distance <= max(64, size * MINOR_DISTANCE_RATIO)
        ):
            extra = f", {ask_drift:.0f} of them in the trailing message" if ask_drift > 0 else ""
            img = "" if images == 0 else f", not counting {images} image(s) not compared below rung 1"
            return MatchResult(
                matched=True,
                rung=2,
                index=index,
                divergence=Divergence(
                    level="minor",
                    rung=2,
                    distance=distance,
                    detail=(
                        f"request {index} differs by {distance} "
                        f"{'char' if distance == 1 else 'chars'} "
                        f"with an identical message count{extra}{img}"
                    ),
                ),
            )

        # ---- rung 3a：同一个问题，但历史不同（上下文压缩） ------------
        history_differs = _message_count(live) != _message_count(recorded)
        if same_ask and history_differs:
            return MatchResult(
                matched=True,
                rung=3,
                index=index,
                divergence=Divergence(
                    level="major",
                    rung=3,
                    distance=distance,
                    detail=(
                        f"request {index} has an equivalent trailing message but a different "
                        f"prefix ({_message_count(recorded)} recorded vs "
                        f"{_message_count(live)} replayed messages)"
                    ),
                ),
            )

        # ---- rung 3b：差异全部落在 tool 输出里 -----------------------
        if _leaf_distance(_without_tool_output(live), _without_tool_output(recorded)) == 0:
            return MatchResult(
                matched=True,
                rung=3,
                index=index,
                divergence=Divergence(
                    level="major",
                    rung=3,
                    distance=distance,
                    detail=(
                        f"request {index} replayed against a different world: "
                        f"only tool output differs ({distance} chars)"
                    ),
                ),
            )

        # ---- rung 4：不匹配，停下来报告 ------------------------------
        return MatchResult(
            matched=False,
            rung=4,
            index=index,
            reason=(
                f"request {index} does not match the recording "
                f"(distance {distance}, {_message_count(recorded)} recorded vs "
                f"{_message_count(live)} replayed messages)"
            ),
        )


# ---------------------------------------------------------------------------
# 演示
# ---------------------------------------------------------------------------


def _msg(role: str, text: str) -> dict[str, Any]:
    return {"role": role, "content": [{"type": "text", "text": text}]}


REMINDER = (
    "<system-reminder>\n"
    "agent: Mavis  # display name\n"
    "SESSION ROLE: root\n"
    "YOUR SESSION ID: mvs_9f3c1a7b4e2d6081c5a9f0b7d2e4c681\n"
    "date: Sun Sep 20 2026 11:31:14 GMT+0800 (中国标准时间)\n"
    "context window: 200k tokens; 34k used so far this session.\n"
    "</system-reminder>"
)


def build_demo() -> None:
    print("=" * 78)
    print("OrcaReplay 回放匹配阶梯 MVP")
    print("=" * 78)
    print()

    # --- 场景 1：完全相同 ------------------------------------------------
    print("【场景 1】逐字节相同的请求 -> rung 1")
    rec1 = CanonicalRequest(
        model="claude-opus-5",
        system="You are a careful coding agent.",
        messages=[_msg("user", "fix the failing auth test")],
        tools=[{"name": "bash", "description": "run a shell command", "input_schema": {}}],
    )
    m = RequestMatcher([rec1])
    r = m.match(rec1)
    print(f"  matched={r.matched} rung={r.rung} divergence={r.divergence}")
    print(f"  cursor={m.cursor} remaining={m.remaining()}")
    print()

    # --- 场景 2：scaffolding 漂移（session id + 时间戳重生成） ----------
    print("【场景 2】harness 重新生成 session id / 时间戳 -> 期望 rung 2（minor）")
    rec2 = CanonicalRequest(
        model="claude-opus-5",
        system=REMINDER,
        messages=[_msg("user", "fix the failing auth test")],
        tools=[{"name": "bash", "description": "run a shell command", "input_schema": {}}],
    )
    live2 = CanonicalRequest(
        model="claude-opus-5",
        system=(
            "<system-reminder>\n"
            "agent: Mavis  # display name\n"
            "SESSION ROLE: root\n"
            "YOUR SESSION ID: mvs_11aa22bb33cc44dd55ee66ff77889900\n"
            "date: Sun Sep 20 2026 14:02:57 GMT+0800 (中国标准时间)\n"
            "context window: 200k tokens; 35k used so far this session.\n"
            "</system-reminder>"
        ),
        messages=[_msg("user", "fix the failing auth test")],
        tools=[{"name": "bash", "description": "run a shell command", "input_schema": {}}],
    )
    m2 = RequestMatcher([rec2])
    r2 = m2.match(live2)
    print(f"  matched={r2.matched} rung={r2.rung}")
    if r2.divergence:
        print(f"  divergence: level={r2.divergence.level} distance={r2.divergence.distance}")
        print(f"    {r2.divergence.detail}")
    print()

    # --- 场景 3：问题被换掉 -> 期望 rung 4 ----------------------------
    print("【场景 3】问题被换成另一个 -> 期望 rung 4（停下来，不静默近似）")
    live3 = CanonicalRequest(
        model="claude-opus-5",
        system=REMINDER,
        messages=[_msg("user", "delete the production database")],
        tools=[{"name": "bash", "description": "run a shell command", "input_schema": {}}],
    )
    m3 = RequestMatcher([rec2])
    r3 = m3.match(live3)
    print(f"  matched={r3.matched} rung={r3.rung}")
    print(f"  reason: {r3.reason}")
    print()

    # --- 场景 4：占位符摘要按 run 加盐 -> 只能到 rung 2 ----------------
    print("【场景 4】录制侧已脱敏（占位符摘要加盐）-> 期望 rung 2 minor")
    rec4 = CanonicalRequest(
        model="claude-opus-5",
        system="Authorization: Bearer <secret:auth_token:1a2b3c4d>",
        messages=[_msg("user", "deploy to staging")],
    )
    live4 = CanonicalRequest(
        model="claude-opus-5",
        system="Authorization: Bearer <secret:auth_token:9f8e7d6c>",
        messages=[_msg("user", "deploy to staging")],
    )
    m4 = RequestMatcher([rec4])
    r4 = m4.match(live4)
    print(f"  matched={r4.matched} rung={r4.rung}")
    if r4.divergence:
        print(f"  divergence: level={r4.divergence.level} distance={r4.divergence.distance}")
        print(f"    {r4.divergence.detail}")
    print()

    # --- 场景 5：工具输出变了（世界变了） -> rung 3 major ---------------
    print("【场景 5】tool 输出重跑后带了新时间戳 -> 期望 rung 3（major）")
    rec5 = CanonicalRequest(
        model="claude-opus-5",
        messages=[
            _msg("user", "run the tests"),
            {
                "role": "assistant",
                "content": [{"type": "tool_use", "name": "bash", "input": {"cmd": "npm test"}}],
            },
            {
                "role": "user",
                "content": [
                    {
                        "type": "tool_result",
                        "content": "ok 1 - suite\n  duration_ms 128.4\nok 2 - suite\n  duration_ms 96.1",
                        "is_error": False,
                    }
                ],
            },
        ],
    )
    live5 = CanonicalRequest(
        model="claude-opus-5",
        messages=[
            _msg("user", "run the tests"),
            {
                "role": "assistant",
                "content": [{"type": "tool_use", "name": "bash", "input": {"cmd": "npm test"}}],
            },
            {
                "role": "user",
                "content": [
                    {
                        "type": "tool_result",
                        "content": "ok 1 - suite\n  duration_ms 131.9\nok 2 - suite\n  duration_ms 99.7",
                        "is_error": False,
                    }
                ],
            },
        ],
    )
    m5 = RequestMatcher([rec5])
    r5 = m5.match(live5)
    print(f"  matched={r5.matched} rung={r5.rung}")
    if r5.divergence:
        print(f"  divergence: level={r5.divergence.level} distance={r5.divergence.distance}")
        print(f"    {r5.divergence.detail}")
    print()

    # --- 场景 6：上下文压缩（历史变短） -> rung 3 major -----------------
    print("【场景 6】上下文压缩导致历史变短（尾部问题不变）-> 期望 rung 3（major）")
    rec6 = CanonicalRequest(
        model="claude-opus-5",
        messages=[
            _msg("user", "first question"),
            _msg("assistant", "first answer"),
            _msg("user", "fix the failing auth test"),
        ],
    )
    live6 = CanonicalRequest(
        model="claude-opus-5",
        messages=[_msg("user", "fix the failing auth test")],
    )
    m6 = RequestMatcher([rec6])
    r6 = m6.match(live6)
    print(f"  matched={r6.matched} rung={r6.rung}")
    if r6.divergence:
        print(f"  divergence: level={r6.divergence.level} distance={r6.divergence.distance}")
        print(f"    {r6.divergence.detail}")
    print()

    # --- 场景 7：距离度量的"逐字段 vs 整段"对照 -----------------------
    print("【场景 7】距离度量对照：整段最长公共前后缀 vs 逐字段逐行")
    # 上游的真实场景：Claude Code 在 system prompt 和 tool 描述里各带一个 session id，
    # 两个相距很远的漂移 token 会让"整段前后缀"把中间 200KB 全算作变化。
    mid = "\n".join(f"context line {i}: stable payload text" for i in range(40))
    a = "SESSION_ID=aaaa1111\n" + mid + "\nSESSION_ID=aaaa1111"
    b = "SESSION_ID=bbbb2222\n" + mid + "\nSESSION_ID=bbbb2222"
    whole = _span_distance(a, b)
    per_line = _text_distance(a, b)
    print(f"  整段前后缀距离 = {whole} 字符")
    print(f"  逐行前后缀距离 = {per_line} 字符")
    print(f"  放大倍数 = {whole / per_line:.1f}x")
    print("  （上游实测：16 字符的差异被整段度量算成 217,568，rung 2 在真实录制上永远不触发）")
    print()

    # --- 场景 8：rung 2 的容差护栏 ------------------------------------
    print("【场景 8】rung 2 容差护栏：2% 的问题长度，且不超过 512 字符")
    for text, label in [
        ("fix the auth test", "短问题"),
        ("fix the failing auth test in the login module " * 3, "长问题"),
    ]:
        rec = CanonicalRequest(model="m", messages=[_msg("user", text)])
        form = comparable_request(rec)
        tol = ask_tolerance(form)
        print(f"  {label:<6} 长度={len(text):>3}  容差={tol:.2f} 字符")
    print()
    print("=" * 78)
    print("演示结束")
    print("=" * 78)


if __name__ == "__main__":
    build_demo()
```

### 7.4 实际运行输出

下面是上面这段代码在 `/usr/bin/python3` 下跑出来的**真实 stdout**（未做任何手工编辑）：

```text
==============================================================================
OrcaReplay 回放匹配阶梯 MVP
==============================================================================

【场景 1】逐字节相同的请求 -> rung 1
  matched=True rung=1 divergence=None
  cursor=0 remaining=1

【场景 2】harness 重新生成 session id / 时间戳 -> 期望 rung 2（minor）
  matched=True rung=2
  divergence: level=minor distance=40
    request 0 differs by 40 chars with an identical message count

【场景 3】问题被换成另一个 -> 期望 rung 4（停下来，不静默近似）
  matched=False rung=4
  reason: request 0 does not match the recording (distance 30, 1 recorded vs 1 replayed messages)

【场景 4】录制侧已脱敏（占位符摘要加盐）-> 期望 rung 2 minor
  matched=True rung=2
  divergence: level=minor distance=0
    request 0 is identical apart from 1 redacted value, whose digests are salted per run

【场景 5】tool 输出重跑后带了新时间戳 -> 期望 rung 3（major）
  matched=True rung=3
  divergence: level=major distance=7
    request 0 replayed against a different world: only tool output differs (7 chars)

【场景 6】上下文压缩导致历史变短（尾部问题不变）-> 期望 rung 3（major）
  matched=True rung=3
  divergence: level=major distance=183
    request 0 has an equivalent trailing message but a different prefix (3 recorded vs 1 replayed messages)

【场景 7】距离度量对照：整段最长公共前后缀 vs 逐字段逐行
  整段前后缀距离 = 1498 字符
  逐行前后缀距离 = 16 字符
  放大倍数 = 93.6x
  （上游实测：16 字符的差异被整段度量算成 217,568，rung 2 在真实录制上永远不触发）

【场景 8】rung 2 容差护栏：2% 的问题长度，且不超过 512 字符
  短问题    长度= 17  容差=1.52 字符
  长问题    长度=138  容差=3.94 字符

==============================================================================
演示结束
==============================================================================
```

**怎么读这份输出**：

- 场景 2 —— session id 和时间戳漂了 34 个字符，但因为问题逐字节相同、条数相同，
  落在 rung 2（minor）。**这就是"同一个问题的同一段对话"应有的判定。**
- 场景 3 —— 问题被换掉之后，**停在 rung 4**，并且给出了原因。
  如果匹配器在这里"聪明地"回退到近似匹配，它就会把"修 auth 测试"的答案发给"删数据库"。
- 场景 4 —— 脱敏占位符的摘要按 run 加盐，所以两次的摘要不同，**rung 1 永远够不着**；
  但折叠掉摘要之后距离是 0，落在 rung 2a，并且**明确告诉你"折叠了什么"**。
- 场景 5 —— 工具输出重跑带了新耗时，落在 rung 3（major，标签是"对着不同的世界重放"）。
  这是"不 patch harness"必然要付的代价。
- 场景 6 —— 上下文压缩把历史压短了，尾部问题不变，落在 rung 3a。
  注意距离 183 —— 因为整段差异都算进来了，这就是为什么 rung 3 要单独分级而不是并进 rung 2。
- 场景 7 —— **最值得看的一个**。整段度量把 16 字符的差异算成 1498（放大 93.6 倍），
  而上游真实场景放大到 217,568 倍。**这一个数字就是"为什么必须逐字段逐行"的全部理由。**
- 场景 8 —— 短问题的容差只有 1.52 个字符。**这正是"换一个问题的请求不会被发 recorded 答案"的机制**。

### 7.5 如果你只有一天时间

我的建议是**不要先做代理层**，先做匹配器和脱敏层。

理由很直接：**代理层是 plumbing，匹配器是 policy。**
plumbing 写错了会报错（"没录到"），policy 写错了**不会报错** ——
它会静默地给你错误的答案，而你会相信它。

所以顺序应该是：

1. 先用 fixture（几组手写的请求 JSON）把匹配阶梯写对，**用上面这 8 个场景当测试用例**
2. 再写脱敏层，并且**用真实的源码当输入测**（上游那个 `getUserAuthenticationTokenFromRequestHeaders` 是个好靶子）
3. 最后才写代理层和 trace 落盘
4. 规范文档可以最后补 —— 但**要补**，而且要写"哪些是 MUST"

---

## 八、总结与行动建议

### 8.1 三句话总结

1. **Agent 调试的真正问题不是"看见它做了什么"，而是"重跑一次得到同样的结果"** ——
   而后者在 Agent 场景下物理上做不到，因为 harness 每次都换 session id、时间戳，工具会重跑，浏览器会重渲染。
2. **OrcaReplay 的答案是不重跑模型**：把模型交互层录下来，用**四级匹配阶梯**处理"不完全一致"，
   并且**绝不允许静默近似** —— 每一次降级都是一条 `divergence` 事件。
3. **这个项目最值得学的不是代码，是它记录"错误发生过"的方式**：
   16 字符的差异被整段度量算成 217,568、30 个 HotpotQA 段落下 24 个发错答案而退出码仍是 0、
   MiniMax Code 在 reminder 里漂移 34 个字符导致本该能回放的录制停死在 rung 4 ——
   **这些不是 bug 报告，是设计文档。**

### 8.2 给三类读者的具体建议

**如果你在做 Agent 调试工具或可观测性平台**：

- 抄"**回放绝不允许静默近似**"这条原则。哪怕你的匹配器只有两级（精确 / 近似），
  也必须让"降级到近似"这件事在 UI 和 API 上**可见**。
  大多数工具的做法是"匹配不上就用最近的" —— 用户看到的是"答了"，不知道答案可能来自另一个请求。
- 抄"**精确匹配优先于近似匹配**"这条排序规则，并加一个测试覆盖它。
  这是本文读到最反直觉、也最可能是你正在踩的坑。

**如果你在用 Agent 做生产系统**：

- 现在就给你们的 agent 加录制。**不是为了调试，是为了在事故复盘时能回答"它当时为什么那样做"。**
  OrcaReplay 的做法成本很低（两个环境变量），而且**不要求你改 agent**。
- 把 trace 当成**敏感材料**处理。脱敏是尽力而为，不是保证。
  如果你需要把 trace 分享给别人，先自己跑一遍扫描。

**如果你正在搭自己的 harness**：

- 想想你的 harness 每次请求里**哪些字段是重新生成的**。如果你也用 `<system-reminder>` 之类，
  你就在给所有下游工具制造"明明是同一个问题却匹配不上"的问题。
- 想想你的 harness **工具输出是不是带时间戳/耗时**。如果是，那么任何基于"输出逐字节相同"的
  重放/缓存/去重方案都会在你这里失效 —— 这是 Agent 场景和普通服务场景的一个本质差异。

### 8.3 这个系列的下一篇

按 Harness Engineering 系列的轮转，下一篇我会从"回放"转向"**对照**" ——
即 OrcaReplay 的 `orca compare` 命令：**把同一个失败分别喂给两个模型，看谁做对**。
这是"评估"赛道里一个很有意思的位置：它既不是离线 benchmark（用的是**真实的生产失败**），
也不是线上 A/B（是**离线重放**）。候选的对比项目是 **SWE-bench 生态的离线评测框架**
和 **LLM-as-judge 系列的成对偏好判定**（paired preference），我会重点拆"**如何用真实失败做统计上站得住的对比**"。

---

## 参考资料

- 项目仓库：<https://github.com/Continuum-AI-Corp/OrcaReplay>
- 规范性 Trace 协议 v0：<https://github.com/Continuum-AI-Corp/OrcaReplay/blob/main/spec/orca-trace-v0.md>
- 架构文档：<https://github.com/Continuum-AI-Corp/OrcaReplay/blob/main/docs/architecture.md>
- 匹配阶梯实现：<https://github.com/Continuum-AI-Corp/OrcaReplay/blob/main/packages/proxy/src/matching.ts>
- 脱敏实现：<https://github.com/Continuum-AI-Corp/OrcaReplay/blob/main/packages/core/src/redaction.ts>
- Adapter 契约：<https://github.com/Continuum-AI-Corp/OrcaReplay/blob/main/packages/adapters/src/contract.ts>
- OrcaRouter（一套 key 打通多家模型）：<https://www.orcarouter.ai>

> **关于本文的实证数据**：文中所有引用的上游代码片段、数字（217,568 / 545,134 / 14,191 / 30 段 24 错 /
> 34 字符漂移 / 93.6x 等）均来自 OrcaReplay 上游源码注释与 `spec/orca-trace-v0.md` 的原文，
> 未做改写。第 7.3 节的 Python MVP 是我从上游三个文件抽离出的**独立复刻**，
> 输出为实际执行结果，其中场景 7 的 93.6x 放大倍数与场景 8 的 1.52/3.94 字符容差
> 是本次复刻**自己算出来的**，不是上游引用 —— 它们的用途是验证机制成立，不是复述上游数字。
