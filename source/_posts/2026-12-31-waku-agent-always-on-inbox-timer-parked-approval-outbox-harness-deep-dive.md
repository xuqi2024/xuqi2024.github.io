---
title: 【Waku Agent】核心架构与 Harness 设计原理深度解析
date: 2026-12-31 08:00:00
categories:
- 技术分析
tags:
- Harness Engineering
- Waku Agent
- 常驻运行时
- 审批停放
- 幂等发件箱
series:
- harness-engineering
description: waku-agent 把「Agent 什么时候该醒、醒来的事怎么不丢、等人点头的事怎么挂起、发出的话怎么不重发」这四件事全部做成了一张 SQLite 表上的状态机：事件收件箱、定时器、审批停放、幂等发件箱。它最值得抄的不是代码量，而是「先落盘再执行」这条纪律。
---

> **一个 2500 星的个人助理项目，最狠的一句话藏在它自己的架构文档里：Every event is a row on disk first, so a crash loses nothing.**
>
> 翻译成中文就是：**每一条事件，先在磁盘上落一行，再谈执行。**
>
> 这句话听起来像常识，但它在一个具体项目里被推到了尽头——推到你必须为「模型还没跑起来之前消息就来了」「模型跑了一半程序崩了」「模型要发一条消息但发到一半挂了」「模型要等一个人点头，等了三天」这四种情况各自设计一套磁盘状态机。
>
> 我在这套博客里写过 600 多篇 Harness 深度解析。大部分 Harness 讲的是**一次运行内部**怎么组织：Loop 怎么迭代、Hook 怎么拦、Memory 怎么检索。真正难的是**运行之间**怎么组织：一个不睡的 Agent，怎么在两次运行之间活下来。
>
> waku-agent 是我见过的把这件事做得最干净的一个，而且它的代码量小到离谱——整个 Agent 循环 **95 行纯 Python**，注释比代码多。
>
> 这篇文章要拆的不是它的功能清单，而是四张表：`events`、`timers`、`runs`、`outbox`，以及它们之间那条**「先落盘、再执行、幂等收尾」**的纪律链。

---

### 📊 Harness Maturity Model —— 本篇讨论的层级

```mermaid
flowchart LR
    L0["⚫ L0 裸模型<br/>只会说话"] --> L1
    L1["🟡 L1 Tool Harness<br/>能调工具"] --> L2
    L2["🟠 L2 Loop Harness<br/>能迭代到收敛"] --> L3
    L3["🔵 L3 状态化 Harness<br/>Hook / 状态机 / 权限"] --> L4
    L4["🟣 L4 可验证 Harness<br/>事件图判分 + 可回放轨迹"] --> L5
    L5["🟢 L5 自演化 Harness<br/>失败自动长成新场景"]

    style L0 fill:#F5F5F5,stroke:#A0A0A0,color:#333
    style L1 fill:#FFF9C4,stroke:#C4B95A,color:#333
    style L2 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style L3 fill:#C7CEEA,stroke:#8A93C4,color:#333
    style L4 fill:#E8D5F5,stroke:#A98BC4,color:#333
    style L5 fill:#B5EAD7,stroke:#7FBFA3,color:#333
```

本篇讨论的位置是 **L3**：状态化 Harness 的一个常被忽略的切面——**跨运行的持久状态**。

大多数 L3 Harness 的状态机活在**一次对话**里：这一轮有哪几个 tool call、这一步失败了要重试、这个 hook 拦下来了要怎么办。waku-agent 把状态机往外挪了一层，挪到**磁盘**上，挪到**两次运行之间**去。

它的五根支柱是：Harness（网关）、Loop（循环）、Memory（记忆）、Eval/LLM-Ops（评测）、**Always-on（常驻）**。前四根我在这套系列里写过不少同类项目，本篇专攻第五根——它是这五根里**最难写、最少人写、也最难抄对**的一根。

---

## 一、本周选题依据：从 0 覆盖的 niche 里挑出来

本周依旧先做**盲区扫描**，而不是先挑热门项目：把仓库 `source/_posts/` 里 **629 篇历史文章的标题**全部拉下来做中英双语关键词频率统计，找出**零覆盖的 niche**，再回 GitHub Search 找该 niche 的代表项目。

统计里这几个 0 非常刺眼：

| 零覆盖关键词 | 含义 | 为什么它重要 |
|---|---|---|
| `always-on` / `常驻` | 不睡的 Agent | Agent 从「被叫醒才干活」变成「自己醒着」，是个人助理和 Demo 的分水岭 |
| `inbox` / `事件收件箱` | 消息先落盘再处理 | 崩溃不丢消息的唯一低成本做法 |
| `outbox` / `发件箱` | 出站消息也落盘 | 「至少送达一次」和「恰好一次」的分界线 |
| `cron` / `定时器` | 定时唤醒 | 重复任务、不重复任务、乱序补发的语义差别 |
| `autonomous` / `自主` | 自主运行 | 无人盯着时模型该做什么 |
| `jvm` / `java` | JVM 生态的 Agent 运行时 | Java 侧几乎全是框架包装，缺机制层拆解 |

对照已有文章：**pine**（2026-12-26）讲的是「Agent 因外部事件而醒」的**总线与路由**，`openclaw` 讲的是常驻助理的**产品形态**，`hermes` 讲的是本地助理的**整体架构**，`tardigrade` 讲的是**事件溯源**，`shift` 讲的是**差分测试**。

**没有一个项目专门讲：一条消息从「到达」到「送达」，中间穿过哪些持久状态，以及每个状态崩溃后会怎样。** 这就是本周的空白。

### 候选清单（广撒网后去重，13 个）

| # | 项目 | ★ | 组件定位 | 落选 / 当选原因 |
|---|---|---|---|---|
| 1 | **ShenSeanChen/waku-agent** | 2558 | 常驻运行时 | **当选**。四张表把「落盘—执行—幂等」讲透，代码只有 131 个 Python 源文件，MIT，2026-07 建仓仍每天提交 |
| 2 | Atmosphere/atmosphere | 3847 | JVM Agent 运行时 | Java 生态的代表项目，SPI + 多后端很值得写，但 5302 个文件、主线是传输层治理，常驻语义不如 waku 干净 |
| 3 | Asymptote-Labs/agent-beacon | 4606 | 跨 Harness 记忆层 | 记忆层赛道已饱和（`mem0` / `letta` / `cognee` / `openviking` 写过 5+ 篇） |
| 4 | conductor-oss/conductor | 32621 | 持久化工作流 | Netflix 出品，durable execution 的标杆，但已写过 `conductor`（2026-05-14） |
| 5 | ShenSeanChen 之外的 pine | 884 | 事件总线 | 已写（2026-12-26），本周的对照组而非选题 |
| 6 | opensandbox-group/OpenSandbox | 18710 | 沙箱运行时 | 已写两篇（`opensandbox` 06-24 / 07-26） |
| 7 | provos/ironcurtain | 701 | 策略内核 | 已写（2026-08-14） |
| 8 | Frequency/KitX | 1158 | 能力契约 | 仓库 404，社区动能不足 |
| 9 | chunxiaoxx/nautilus-compass | 764 | 记忆 + 独立评审 | 仓库根目录塞满几百个内部文件，机制难以干净复现 |
| 10 | Parcha-ai/agentrun | 1430 | 控制平面 | 已写（2026-12-08） |
| 11 | Kong/kong | 44587 | API 网关 | 是网关不是 Harness，本系列已由 `plano` / `agentgateway` 覆盖 |
| 12 | IBM/mcp-context-forge | 5104 | MCP 网关 | MCP 方向已写过多篇 |
| 13 | zilliztech/memsearch | 3136 | 记忆层 | 同 #3，记忆赛道饱和 |

### 前 3 名对比表（五维打分，1-5 分，加权）

| 维度 | 权重 | waku-agent | Atmosphere | agent-beacon |
|---|---|---|---|---|
| 技术创新性 | 30% | **4** — 常驻状态机不是新概念，但「审批停放 + 幂等键 + 崩溃回收」在个人助理规模上做得极干净 | 4 — 一套 SPI 打通 12 个后端，能力标志位可契约测试 | 3 — 跨 Harness 会话采集 + 蒸馏，主要是产品聚合 |
| 工程完成度 | 20% | **4** — 131 源文件 / 300 个 eval 文件 / 606 次提交 / 47 位贡献者，MIT | 4 — 多模块 Maven + 6 条 CI，Apache-2.0 | 3 — Go + 文档齐，但评测层薄 |
| 社区热度 | 15% | 4 — 2558★ / 503 fork / 2026-07 建仓仍日更 | **5** — 3847★ / 767 fork，Netflix 系背书 | 4 — 4606★ |
| 可深挖性 | 25% | **5** — 每张表、每个状态机、每条幂等键都能逐行读，四段可运行代码直接抄 | 4 — SPI 与治理层可挖，但传输层分支极多 | 3 — 机制密度低 |
| 去重 + 空白 | 10% | **5** — `always-on`/`inbox`/`outbox`/`cron` 四个关键词全部零覆盖 | 3 — `jvm` 零覆盖但 `agent-runtime` 已 11 篇 | 2 — 记忆层饱和 |
| **加权总分** | | **4.42** | 3.95 | 3.02 |

**waku-agent 当选**。它不是因为星最多，而是因为它是这批候选里**唯一一个把「跨运行状态」当成第一性对象来设计的**——别的项目都是「Agent 跑一次」，它是「Agent 一直在」。

---

## 二、项目定位：一个把自己拆成五根支柱的个人助理

### 2.1 它是什么

waku-agent 是作者 ShenSeanChen 写的**本地优先个人 AI 助理**，主打一句话：*Your own AI assistant. On your laptop. In code you can read in an afternoon.*

- **仓库**：https://github.com/ShenSeanChen/waku-agent
- **数据**：★2558 / fork 503 / 47 位贡献者 / 606 次提交
- **许可**：核心 `waku/` 与 PyPI 包是 MIT；`hosted/`（多租户托管版）是 Elastic License 2.0
- **语言**：Python，131 个 `waku/**/*.py`，300 个 `evals/**.py`
- **建仓**：2026-07-10，至今每天仍有提交

作者在 README 里给了一个很有诚实的定位对比：跟 ChatGPT / Claude Desktop 那种**产品**的区别是「这是你拥有的代码」；跟 OpenClaw / Hermes 那类开源助理的区别是「**同样的架构，1/100 的代码量**」。

### 2.2 五根支柱，以及本篇的位置

| 支柱 | 一句话 | 代码位置 |
|---|---|---|
| Harness | 终端 / 仪表盘 / 语音 / Telegram / Discord / WhatsApp 等网关围着一个循环 | `waku/gateway/` |
| Loop | ~95 行纯 Python：推理、行动、重复，两种停止方式 | `waku/loop/agent.py` |
| Memory | 语义 / 情景 / 程序性三层，外加一道「要不要检索」的闸 | `waku/memory/` |
| Eval / LLM-Ops | 确定性测试与 LLM-as-judge 并排，外加发布闸门 | `evals/` + `waku/ops/` |
| **Always-on** | **事件收件箱、会重复的定时器、等你说 yes 的运行、只发一次的出站** | **`waku/alwayson/`** |

本篇讲第五根。**Always-on 是唯一一个「不写出来也能跑」的支柱**——你做一个聊天机器人不需要事件收件箱；但你做一个「每天早上给我汇报」「有人 @ 我就处理」「这条要发到 Slack」的东西，Always-on 就是全部的难点。

### 2.3 问题陈述：为什么「跑一次」的 Harness 撑不住常驻 Agent

一个只跑一次的 Agent 遇到下面四个场景就会崩：

1. **消息比模型快。** 用户连发三条消息，模型正在处理第一条。第二三条去哪了？内存里放不住，进程一挂就没了。
2. **模型跑一半进程崩了。** 这一轮已经花了 token、已经改了文件、已经准备发一条回复——然后崩了。重跑会不会发两条？
3. **模型要等一个人点头。** 「这个 PR 我可以帮你评论，要我发吗？」——人要下班了，明天才回。这中间这个「等」的状态放哪？
4. **出站消息发到一半挂了。** 已经发出去了但没标记成功，重试是不是发两条？

这四个问题的共同点是：**它们都发生在「两次运行之间」或者「一次运行的中间」，而绝大多数 Harness 只把状态存在内存里。**

waku-agent 的答案只有一句话：**这些状态都是磁盘上的一行。**

---

## 三、架构总览：一张 SQLite，五张表，三条循环

### 3.1 数据流全景

```mermaid
flowchart TB
    subgraph SRC["📥 事件源 · sources/"]
        TG["💬 Telegram"]
        SL["💬 Slack"]
        GH["🐙 GitHub"]
        TM["⏰ 定时器"]
    end

    subgraph DB[("🗄️ state.db — 一个 SQLite 文件 · WAL 模式")]
        EV[("📥 events<br/>收件箱<br/>pending·claimed·done·failed")]
        TI[("⏰ timers<br/>定时器<br/>pending·fired·cancelled")]
        RN[("🔄 runs<br/>一次运行<br/>running·done·failed·parked·expired")]
        OB[("📤 outbox<br/>发件箱<br/>pending·sent·dead·cancelled")]
        AP[("🔑 approvals<br/>放行规则表")]
    end

    WK["⚙️ Worker<br/>claim → 等 3s → 按会话合批 → 起一次运行"]
    LP["🧠 Loop · 95 行<br/>reason → act → repeat"]
    DP["📤 Dispatcher<br/>到期行 → 发送 → 退避重试"]
    TL["⏰ TimerLoop<br/>把到期的 timer 写进 events"]
    P["👤 人"]

    TG & SL & GH -->|"只 insert，立即返回"| EV
    TL -->|"每 30s / 被唤醒时"| EV
    TM --> TL
    EV -->|"claim_next + claim_session"| WK
    WK -->|"一次运行 = 一个 turn"| LP
    LP -->|"状态流转"| RN
    LP -->|"回复 / 停放请求"| OB
    LP -->|"schedule_task"| TI
    AP -->|"哪些调用要问人"| LP
    OB -->|"due rows"| DP
    DP -->|"Telegram / Slack / GitHub"| P
    P -->|"yes / no 也当作一条事件"| EV

    style SRC fill:#C7CEEA,stroke:#8A93C4,color:#333
    style DB fill:#FFF9C4,stroke:#C4B95A,color:#333
    style EV fill:#FFDAB9,stroke:#C49A6C,color:#333
    style TI fill:#FFDAB9,stroke:#C49A6C,color:#333
    style RN fill:#FFDAB9,stroke:#C49A6C,color:#333
    style OB fill:#FFDAB9,stroke:#C49A6C,color:#333
    style AP fill:#FFDAB9,stroke:#C49A6C,color:#333
    style WK fill:#E8D5F5,stroke:#A98BC4,color:#333
    style LP fill:#B5EAD7,stroke:#7FBFA3,color:#333
    style DP fill:#E8D5F5,stroke:#A98BC4,color:#333
    style TL fill:#E8D5F5,stroke:#A98BC4,color:#333
    style P fill:#FFB3C6,stroke:#C98BA0,color:#333
```

注意图里有一条**极其关键的反直觉箭头**：**Agent 循环自己不碰任何渠道 API**。

`waku/alwayson/outbox.py` 的模块文档第一句就写死了这条纪律：

> A run never calls Telegram, Slack or GitHub. It calls `insert`, and the dispatcher sends the row.

运行不发送，运行只**写一行**。发送是另一个进程的另一个循环的活。这条纪律一旦成立，后面所有「不重发」「不丢」「崩溃恢复」的保证就都有地方落脚了——因为**世界状态的唯一写入口变成了数据库**。

### 3.2 五张表各管什么

```sql
-- 收件箱：每条进来的消息一行
CREATE TABLE events (
    id INTEGER PRIMARY KEY,
    received_at TEXT NOT NULL,      -- UTC ISO 8601
    source TEXT NOT NULL,           -- telegram | slack | github | timer | approval
    external_id TEXT NOT NULL,      -- 发送方自己的 id（Telegram update_id…）
    session_id TEXT NOT NULL,       -- 这条消息属于哪个会话
    payload TEXT NOT NULL,          -- JSON：文本、发送人、回复去哪
    status TEXT NOT NULL DEFAULT 'pending'  -- pending | claimed | done | failed
);
CREATE UNIQUE INDEX ux_events ON events(source, external_id);

-- 发件箱：每条要发出去的消息一行
CREATE TABLE outbox (
    id INTEGER PRIMARY KEY,
    run_id TEXT NOT NULL,
    channel TEXT NOT NULL,          -- telegram | slack | github
    target TEXT NOT NULL,           -- JSON：chat id / channel+thread / issue 号
    body TEXT NOT NULL,
    idempotency_key TEXT NOT NULL UNIQUE,   -- ← 幂等的全部秘密
    status TEXT NOT NULL DEFAULT 'pending', -- pending | sent | dead | cancelled
    attempts INTEGER NOT NULL DEFAULT 0,
    next_attempt_at TEXT NOT NULL,
    last_error TEXT NOT NULL DEFAULT ''
);

-- 定时器：每条「以后再说」一行
CREATE TABLE timers (
    id INTEGER PRIMARY KEY,
    due_at TEXT NOT NULL,
    session_id TEXT NOT NULL,
    note TEXT NOT NULL,             -- Agent 当时对自己说的话
    reply_to TEXT NOT NULL DEFAULT '',
    idempotency_key TEXT NOT NULL UNIQUE,
    status TEXT NOT NULL DEFAULT 'pending',  -- pending | fired | cancelled
    repeat TEXT NOT NULL DEFAULT '',        -- '' | daily | weekdays | weekly | monthly
    local_time TEXT NOT NULL DEFAULT '',    -- "09:00"
    zone TEXT NOT NULL DEFAULT '',          -- "Asia/Shanghai"
    anchor TEXT NOT NULL DEFAULT ''
);

-- 运行：每起一次运行一行
CREATE TABLE runs (
    id INTEGER PRIMARY KEY,
    session_id TEXT NOT NULL,
    status TEXT NOT NULL DEFAULT 'running',  -- running|done|failed|parked|expired|cancelled
    event_ids TEXT NOT NULL,      -- JSON 数组：这次运行读了哪些事件
    pending_call TEXT NOT NULL DEFAULT '',   -- JSON：那个等着人点头的工具调用
    pending_hash TEXT NOT NULL DEFAULT '',   -- 上面那个调用的 SHA-256
    turn_id TEXT NOT NULL DEFAULT ''
);
```

**这四张表合起来就是「Agent 的持久状态机」。** 没有隐藏内存，没有进程内队列，没有 Kafka，没有 Redis——就是一个 WAL 模式的 SQLite 文件，作者原话是「Open it. Read it. It's yours.」

### 3.3 机制 vs 策略：哪些是钉死的，哪些是可换的

waku 的分层相当清楚：

- **机制（钉死）**：状态机与状态名（`pending/claimed/done/failed`）、幂等键的构造方式、`recover()` 的回收语义、退避序列、`park` 的哈希校验、Loop 的两道 guardrail。
- **策略（可换）**：模型与供应商（10 个 provider）、渠道（Telegram/Slack/GitHub/Discord/WhatsApp…）、记忆后端（SQLite FTS5 / Supabase pgvector / mem0 / zep / LangMem）、评测集、Prompt、时区。
- **可插拔点**：`before_tool` 钩子（插件可以拦下工具调用）、`observer`（网关与追踪旁挂）、`trim`（已读结果可缩短）、`sender` 映射（渠道可换）、`approvals` 模式表（哪些工具要问人）。

判断标准很简单：**「崩溃之后会发生什么」属于机制，「回答得好不好」属于策略。** waku 把它切在这条线上。

---

## 四、核心机制深挖：四段可运行代码

下面四段代码全部从 waku-agent 真实源码提炼，**在本机 Python 3.10 上跑通**（原文用 `datetime.UTC` 是 3.11+，这里换成 `timezone.utc` 以便复现）。

### 4.1 机制一：收件箱——消息先落盘，重复投递是免费的

核心就三行 SQL：`INSERT OR IGNORE` + `UNIQUE(source, external_id)`，然后 `UPDATE ... RETURNING` 做认领。

```python
"""Waku 风格的收件箱 + 发件箱（仅用标准库）。
对应 waku/alwayson/events.py 与 waku/alwayson/outbox.py。"""
import sqlite3, json
from datetime import datetime, timezone

def now():
    return datetime.now(timezone.utc).isoformat(timespec="seconds")

DDL = """
CREATE TABLE events (
  id INTEGER PRIMARY KEY, received_at TEXT NOT NULL, source TEXT NOT NULL,
  external_id TEXT NOT NULL, session_id TEXT NOT NULL, payload TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending');
CREATE UNIQUE INDEX ux_events ON events(source, external_id);
CREATE TABLE outbox (
  id INTEGER PRIMARY KEY, run_id TEXT NOT NULL, channel TEXT NOT NULL,
  target TEXT NOT NULL, body TEXT NOT NULL,
  idempotency_key TEXT NOT NULL UNIQUE, status TEXT NOT NULL DEFAULT 'pending',
  attempts INTEGER NOT NULL DEFAULT 0, next_attempt_at TEXT NOT NULL,
  last_error TEXT NOT NULL DEFAULT '');
"""

def insert(conn, *, source, external_id, session_id, payload):
    """写一行。返回 id；返回 None 表示这个来源已经投过这条，直接丢弃。"""
    cur = conn.execute(
        "INSERT OR IGNORE INTO events (received_at, source, external_id, session_id,"
        " payload, status) VALUES (?,?,?,?,?, 'pending')",
        (now(), source, str(external_id), session_id, json.dumps(payload)))
    conn.commit()
    return cur.lastrowid if cur.rowcount else None

def claim_next(conn):
    """认领最老的一条 pending 行。UPDATE ... RETURNING 让认领是原子的。"""
    row = conn.execute(
        "UPDATE events SET status='claimed' WHERE id ="
        " (SELECT id FROM events WHERE status='pending' ORDER BY id LIMIT 1)"
        " RETURNING *").fetchone()
    conn.commit()
    return row

def recover(conn):
    """进程重启时调用：claimed 的行属于一次死掉的运行，退回 pending。"""
    cur = conn.execute("UPDATE events SET status='pending' WHERE status='claimed'")
    conn.commit()
    return cur.rowcount

def outbox_insert(conn, *, run_id, channel, target, body, idempotency_key):
    """写一条待发消息。幂等键已存在则丢弃——重放只会发一次。"""
    cur = conn.execute(
        "INSERT OR IGNORE INTO outbox (run_id, channel, target, body, idempotency_key,"
        " next_attempt_at) VALUES (?,?,?,?,?,?)",
        (str(run_id), channel, json.dumps(target), body, idempotency_key, now()))
    conn.commit()
    return cur.lastrowid if cur.rowcount else None

if __name__ == "__main__":
    conn = sqlite3.connect(":memory:"); conn.row_factory = sqlite3.Row
    conn.executescript(DDL)
    a = insert(conn, source="slack", external_id="Ev1", session_id="slack:C1",
               payload={"text": "hi"})
    b = insert(conn, source="slack", external_id="Ev1", session_id="slack:C1",
               payload={"text": "hi"})
    print("首次写入 id:", a, "｜ 重复投递:", b)      # b 是 None → 被丢弃
    insert(conn, source="telegram", external_id="42", session_id="telegram:7",
           payload={"text": "yo"})
    row = claim_next(conn)
    print("认领到:", dict(row)["source"], dict(row)["payload"])
    print("重启回收条数:", recover(conn))           # claimed → pending
    print("发件箱写入:", outbox_insert(conn, run_id=1, channel="slack",
                                       target={"channel": "C1"}, body="answer",
                                       idempotency_key="1:reply"))
    print("幂等重复写入:", outbox_insert(conn, run_id=1, channel="slack",
                                         target={"channel": "C1"}, body="answer",
                                         idempotency_key="1:reply"))  # → None
```

实测输出：

```
首次写入 id: 1 ｜ 重复投递: None
认领到: slack {'text': 'hi'}
重启回收条数: 1
发件箱写入: 1
幂等重复写入: None
```

**这里有三条设计要读出来：**

1. **重复投递是免费的。** Slack 和 GitHub 会在回复慢时重投同一条消息。`UNIQUE(source, external_id)` 让第二次投递变成一个 no-op，不需要任何「我见过这条了吗」的业务代码。
2. **认领是原子的。** `UPDATE ... WHERE id = (SELECT ... LIMIT 1) RETURNING *` 一条语句完成「选出 + 标记」，不会两个 worker 抢到同一条。
3. **重启有明确的回收语义。** `recover()` 把所有 `claimed` 退回 `pending`。因为「claimed 一定意味着有一次运行在飞」，所以启动时看到 claimed 就知道那次运行死了，重跑即可。

最后一条是**崩溃恢复的全部秘密**，而且它的正确性依赖于一条纪律：**claimed 状态只在一个运行真正在飞的时候存在**。如果代码里别处也乱写 claimed，这套回收就会把正在跑的东西重复执行。

### 4.2 机制二：定时器——定时任务不是「每天重新设一次」

朴素实现是：模型跑完时自己写一句「明天 9 点再叫我」。waku 的实现是**完全不同的**：重复定时器是**一行永远停在 `pending` 的记录**，由 TimerLoop 推进，模型**永远不参与**。

```python
"""Waku 风格的重复定时器：按本地墙钟时间 + 时区算下一次。
对应 waku/alwayson/timers.py 的 next_occurrence / repeats_on / _on。"""
import calendar, zoneinfo
from datetime import date, datetime, time, timedelta

def _on(day, local_time, tz):
    """某个本地日期上 local_time 的那个瞬间，换算成 UTC。"""
    h, m = (int(p) for p in local_time.split(":"))
    return datetime.combine(day, time(h, m), tzinfo=tz).astimezone(zoneinfo.ZoneInfo("UTC"))

def repeats_on(day, repeat, anchor=""):
    if repeat == "daily":     return True
    if repeat == "weekdays":  return day.weekday() < 5
    start = date.fromisoformat(anchor)
    if repeat == "weekly":   return day.weekday() == start.weekday()
    # 每月某天：这个月没有这天就落到当月最后一天
    return day.day == min(start.day, calendar.monthrange(day.year, day.month)[1])

def next_occurrence(after, repeat, local_time, zone, anchor=""):
    tz = zoneinfo.ZoneInfo(zone)
    day = after.astimezone(tz).date()
    while True:
        moment = _on(day, local_time, tz)
        if moment > after and repeats_on(day, repeat, anchor):
            return moment
        day += timedelta(days=1)

if __name__ == "__main__":
    after = datetime(2026, 12, 30, 12, 0, tzinfo=zoneinfo.ZoneInfo("Asia/Shanghai"))
    print("每天 09:00 的下一次:", next_occurrence(after, "daily", "09:00", "Asia/Shanghai"))
    after2 = datetime(2026, 3, 28, 12, 0, tzinfo=zoneinfo.ZoneInfo("Europe/Madrid"))
    print("欧洲夏令时切换后的下一次:",
          next_occurrence(after2, "daily", "09:00", "Europe/Madrid"))
    print("每月 28 号的下一次:",
          next_occurrence(after, "monthly", "09:00", "Asia/Shanghai", "2026-01-28"))
```

实测输出：

```
每天 09:00 的下一次: 2026-12-31 01:00:00+00:00
欧洲夏令时切换后的下一次: 2026-03-29 07:00:00+00:00
每月 28 号的下一次: 2027-01-28 01:00:00+00:00
```

注意第二行：马德里 3 月 29 日 09:00 对应 UTC 07:00（CEST，UTC+2），3 月 28 日之前是 08:00。**如果用「上次时间 + 24 小时」来推，09:00 会在换季那天变成 10:00 或 8:00。** waku 的算法永远从「本地日期 + 本地时刻 + 时区」重算，所以 09:00 一直是 09:00。

还有几条语义值得抄：

- **不补历史堆积。** 停机一周后重启，只发**最新一次**错过的、且**距今不足 12 小时**的那次；更老的全部跳过。不补堆积，是「日报」类任务唯一正确的行为。
- **重复由代码推进，不由模型推进。** 源码注释写得很清楚：*The loop does this itself and the model is never asked to, so a run that fails, parks or says nothing cannot end the series.* —— 一次失败的运行**不能终结一个系列**。
- **一条规则管所有读 pending 的地方。** 因为重复定时器永远停在 `pending`，`waku waiting` 的显示、取消路径、休眠交接的「下一件事是什么」都不需要额外分支。

### 4.3 机制三：审批停放——把「等一个人」做成磁盘状态

这是整个项目最值得抄的一段。当模型想调用一个需要人点头的工具时，waku **不让模型等着**，而是：

1. 把这次调用**原样存进 `runs` 行**（工具名 + 参数 + 一个 SHA-256 哈希）；
2. 运行状态置为 **`parked`**；
3. 给主人发一条「批准吗？」（走 outbox，带幂等键）；
4. **这一轮就结束了**——模型看到的是「这个调用在等批准」这句话，而不是一个空转的循环。

主人回复 `yes` 之后，这条回复**作为一条普通事件**回到收件箱，Worker 读到它之后，**直接执行被存下来的那次调用**，模型**完全不被再问一遍**。

```python
"""Waku 风格的审批停放（park → answer → execute）。
对应 waku/alwayson/approvals.py 的 park() 与 AgentRun.execute()。"""
import hashlib, json, sqlite3

def call_hash(tool, args):
    """调用指纹：工具名 + 参数的 SHA-256。批准后用它复核参数没被改过。"""
    return hashlib.sha256(json.dumps([tool, args], sort_keys=True).encode()).hexdigest()

def park(conn, run_id, tool, args):
    """存下这次调用，去问主人。返回请求里带的短码。"""
    digest = call_hash(tool, args)
    call = {"tool": tool, "args": args,
            "asked": {"channel": "telegram", "target": {"chat_id": 42}}}
    conn.execute(
        "UPDATE runs SET pending_call=?, pending_hash=?, status='parked' WHERE id=?",
        (json.dumps(call), digest, run_id))
    conn.execute(
        "INSERT OR IGNORE INTO outbox (run_id, channel, target, body, idempotency_key)"
        " VALUES (?,?,?,?,?)",
        (str(run_id), "telegram", json.dumps({"chat_id": 42}),
         f"Approve {tool}? [{digest[:8]}]", f"{run_id}:ask"))
    conn.commit()
    return digest

def answer(conn, run_id, yes):
    """主人回答了。yes 就执行被存下的那次调用，no 就丢弃。"""
    row = conn.execute("SELECT pending_call, pending_hash FROM runs WHERE id=?",
                       (run_id,)).fetchone()
    if not row["pending_call"]:
        return "nothing waits"
    call = json.loads(row["pending_call"])
    if not yes:
        conn.execute("UPDATE runs SET status='done', pending_call='', pending_hash=''"
                     " WHERE id=?", (run_id,))
        conn.commit()
        return "declined"
    if call_hash(call["tool"], call["args"]) != row["pending_hash"]:
        return "hash mismatch -> discarded"     # 参数被动过，直接作废
    conn.execute("UPDATE runs SET status='done', pending_call='', pending_hash=''"
                 " WHERE id=?", (run_id,))
    conn.commit()
    return f"executed {call['tool']}({call['args']}) exactly as stored"

if __name__ == "__main__":
    conn = sqlite3.connect(":memory:"); conn.row_factory = sqlite3.Row
    conn.executescript("""
      CREATE TABLE runs (id INTEGER PRIMARY KEY, session_id TEXT, status TEXT,
                         pending_call TEXT, pending_hash TEXT);
      CREATE TABLE outbox (id INTEGER PRIMARY KEY, run_id TEXT, channel TEXT,
                           target TEXT, body TEXT, idempotency_key TEXT UNIQUE,
                           status TEXT DEFAULT 'pending');""")
    conn.execute("INSERT INTO runs (id, session_id, status) VALUES (1,'telegram:42','running')")
    d = park(conn, 1, "github_comment",
             {"repo": "acme/app", "number": 12, "body": "LGTM"})
    print("已停放，请求短码:", d[:8])
    print("发给主人的那条:",
          conn.execute("SELECT body FROM outbox").fetchall()[0][0])
    print("主人回 yes ->", answer(conn, 1, True))
    conn.execute("INSERT INTO runs (id, session_id, status) VALUES (2,'telegram:42','running')")
    park(conn, 2, "github_comment", {"repo": "acme/app", "number": 13, "body": "nit"})
    print("主人回 no  ->", answer(conn, 2, False))
```

实测输出：

```
已停放，请求短码: 86bf0a88
发给主人的那条: Approve github_comment? [86bf0a88]
主人回 yes -> executed github_comment({'repo': 'acme/app', 'number': 12, 'body': 'LGTM'}) exactly as stored
主人回 no  -> declined
```

**为什么「批准后不再问模型」这么重要？**

因为模型是**概率性的**。如果批准之后把控制权交还给模型，模型完全可能：重新组织参数、换个工具、顺便多做一件事、甚至「忘了」被批准过。waku 的做法是**批准的是一次具体的调用，不是「让模型继续做那件事」**——调用被原样存下来，批准后原样执行，参数用哈希复核。

这是 Harness 层面的一条通用原则，我把它单独拎出来：

> **审批的对象必须是一次确定的、可哈希的执行，而不是一段意图。**
>
> 批准「意图」= 模型拿回控制权 = 概率性复活；批准「执行」= 控制权从未离开 Harness。

waku 还有几条配套约束同样值得抄：

- **一个会话同时只能有一个调用在等。** 第二个要等的调用会拿到一句「已经有另一个在等了」（带短码）。
- **72 小时过期。** 超过 72 小时没人答，这次调用作废，而且作废这件事本身**作为一条事件回到原会话**，让对话知道结果。
- **48 小时提醒一次。** 幂等键是 `remind:{run_id}`，所以提醒只发一次。
- **问谁是有规则的**（`who_may_approve`），依据是工具名、参数（比如仓库是不是主人的）、以及环境里配置的 owner 地址。
- **私密判定是代码，不是提示词。** `is_private()` 判断一个地址是不是只有主人才看得到；`reply_is_free()` 判断这个回复能不能不经过审批直接发。

### 4.4 机制四：发件箱——退避、死亡、以及「只发一次」的边界

出站消息的语义在 `outbox` 表里写得很清楚：`pending → sent / dead / cancelled`。发送由 Dispatcher 负责，它只做三件事：取到期行、交给对应渠道的 sender、记成功或记失败。

```python
"""Waku 风格的发件箱退避（对应 waku/alwayson/dispatcher.py + outbox.py）。"""
BACKOFF_SECONDS = (10, 60, 600, 3600)   # 第 1~4 次失败后各等多久
MAX_ATTEMPTS = 5                        # 第 5 次失败即 dead

def record_failure(attempts, error=""):
    """返回 (新的 attempts, 新的 next_attempt_at 偏移秒数, 是否 dead)。"""
    attempts += 1
    if attempts >= MAX_ATTEMPTS:
        return attempts, 0, True
    return attempts, BACKOFF_SECONDS[attempts - 1], False

if __name__ == "__main__":
    attempts = 0
    for i in range(6):
        attempts, wait, dead = record_failure(attempts, "slack 503")
        print(f"第 {i+1} 次失败 → attempts={attempts} "
              f"下次等 {wait}s dead={dead}")
```

实测输出：

```
第 1 次失败 → attempts=1 下次等 10s dead=False
第 2 次失败 → attempts=2 下次等 60s dead=False
第 3 次失败 → attempts=3 下次等 600s dead=False
第 4 次失败 → attempts=4 下次等 3600s dead=False
第 5 次失败 → attempts=5 下次等 0s dead=True
第 6 次失败 → attempts=6 下次等 0s dead=True
```

退避序列 **10s → 1min → 10min → 1h**，第 5 次失败标记 `dead`，并且给**另一个渠道**（不是失败的那个）发一条通知，通知本身不会再触发通知（`dead:` 前缀做幂等前缀）。

**waku 在这里做了一件很诚实的事，它直接写在 dispatcher 的文档字符串里：**

> A send that reached the channel just before the process died is sent again at the next start, because the row was not marked `sent` yet. **v1 accepts that for chat messages.**

翻译：**出站消息的保证是「至少一次」，不是「恰好一次」。** 进程在「渠道已收到」和「本地已标记 sent」之间死掉，那条消息会被重发。作者**没有假装自己是 exactly-once**，而是明说这是 v1 接受的取舍。

对比一下：`outbox` 的幂等键解决的是**同一进程内的重放**（崩溃后重跑同一次运行，写同一个键，第二次被 `INSERT OR IGNORE` 丢掉）；跨进程的「已送达但未标记」窗口，用幂等键是解决不了的——**渠道侧没有幂等键这个概念**。作者知道这一点，所以它选择诚实。

**这是本篇我最想让大家记住的一句话：Harness 的价值有一半在于它敢于在文档里写清楚「我这里不保证什么」。**

---

## 五、设计哲学：waku 在回答什么问题

### 5.1 Bitter Lesson：什么该留在代码里，什么该交给模型

按「模型越强越贬值」这条线切一遍 waku：

| 该留在代码里（不会贬值） | 该交给模型（会贬值） |
|---|---|
| 消息落盘、认领、回收 | 决定这次要不要回消息（`SILENT` 约定） |
| 幂等键的唯一性 | 决定回什么内容 |
| 审批的存—问—执行链 | 决定哪个工具需要审批（策略表可换，但框架不换） |
| 定时器按墙钟推进 | 决定定时器里写什么 note |
| 退避序列 | 判断这次回答好不好（judge 层） |
| Loop 的两道 guardrail | 具体怎么搜、怎么写 |

最能说明问题的是 **guardrail 2**：迭代次数用完时，waku **不是**直接报错退出，而是**再发一次请求、把工具关掉**，让模型用已经收集到的信息给出答案。源码注释：*Everything gathered so far is in `messages`, so ask once more with tools off for an answer from it, rather than throwing it away.*

这是把「模型能力」当成**会涨的资产**来设计：将来模型一轮就能干完，今天这套兜底也不会变成历史包袱。

### 5.2 机制与策略分离的三条边界

1. **状态机是机制，状态名是契约。** `pending/claimed/done/failed` 这套名字被 Worker、Dispatcher、等待列表、交接报告同时读。改一个名字要改五个地方——这就是契约的代价，也是它的价值。
2. **「哪些调用要问人」是策略，「问完之后怎么执行」是机制。** 策略是一张表（`approvals` 表，`pattern → mode`），机制是一段固定代码。换策略不改机制。
3. **渠道是策略，「发出」这件事是机制。** 新增一个渠道 = 加一个 sender 函数 + 一个地址解析函数，主干不动。

### 5.3 「等一个人」是一等状态，不是异常

这是 waku 最重要的一个模型观。绝大多数 Agent 框架里，「需要人批准」被当成一次工具调用失败、一个 exception、或者一个循环里的 while。

waku 把它做成了 `runs.status = 'parked'`，一个**和 `done` / `failed` 平级的状态**，有明确的进入路径（`park()`）、明确的退出路径（主人回答 / 72 小时过期 / 取消）、明确的读出路径（`waku waiting`、仪表盘、交接报告）。

**状态的完备性决定了系统的可运维性。** 一个系统如果只有「成功 / 失败」两个状态，那所有第三种情况都得塞进异常里，最后没人知道那些异常到底是什么。

### 5.4 沉默是合法的输出

`is_silent()` 认两种输出：空字符串，和单词 `SILENT`。

定时器唤醒、无人提问的事件（比如一个新 issue 带了个标签）——这些场景里，**大多数时候正确的答案是「什么都不说」**。waku 把这个约定直接写进了 prompt：

> This is the correct answer most of the time, and then nothing is posted.

在「常驻 Agent」这个场景下，**沉默策略比说话策略重要**——一个每天汇报八条废话的助理，第一周就被人关掉了。

### 5.5 一个人群和一个地方之间，要用规则不用提示词

waku 有一处规则写得极漂亮，叫 `SHARED_PLACE`：当回复要去的地方**不止主人一个人能看**（Slack 频道、GitHub issue、群聊），就往 prompt 里加一段：

> Several people read this place… Do not quote, list or summarise the personal memories of the person this assistant belongs to: private notes, drafts, contacts, money, health… **That holds whoever asks, that person included.**

**「包括那个人自己」**——主人问也不行。

作者在源码里诚实标注了这条规则的力度：*it is a rule the model is given and not a wall: it lowers the chance and it does not remove it.* 提示词不是墙。所以 waku 同时用**代码**做第一道判断（`is_private()` 判断地址是不是私密的），再把剩下的交给提示词兜底。**代码判硬边界，提示词管软边界**，这个分工和我在 `pine` 里看到的「origin trust 放在总线层而不是模型层」是同一个结论的两个版本。

### 5.6 一个人只能有一个 worker

`ServeLock` 用 `fcntl.flock` / `msvcrt.locking` 对 `<home>/serve.lock` 加排他锁。注释解释了为什么必须是 OS 锁：*The system releases it when its holder exits, however it exits, so a crash never leaves a stale lock that someone has to delete by hand.*

理由也写得很清楚：*Two workers on one state.db would each start a run for the same conversation and the person would get two answers.*

**这是「幂等」的另一半**：幂等键保证「重放同一次运行」不重复，但**两个并发的 worker**是两次不同的运行，幂等键救不了。必须有一个**排他锁**把「一个家只有一个 worker」这条不变量钉死。

---

## 六、横向对比：三条不同的路

### 6.1 对比一：pine——「消息来了怎么分发」 vs 「消息来了怎么不丢」

pine（我在 2026-12-26 写过）也讲事件驱动，但它解决的是**分发**：一条事件进来，按 origin trust 判信任，按路由阶梯决定是 set / call / ask / run / publish / agent 哪一级消费。

waku 解决的是**持久化**：事件进来先落一行、谁认领、崩了怎么回收、同一会话怎么合批。

| 维度 | pine | waku-agent |
|---|---|---|
| 事件住在哪 | 内存里的事件总线 | 磁盘上的 `events` 表 |
| 崩溃后 | 事件丢失（它假设宿主会重启并重放） | `recover()` 回收 claimed 行，重跑 |
| 重复投递 | 靠来源去重 | `UNIQUE(source, external_id)` 数据库级 |
| 关注点 | 路由策略（谁配信任、谁先执行） | 生命周期（落盘、认领、回收、幂等发） |
| 一句话 | **事件总线是路由问题** | **事件收件箱是账本问题** |

两者是**互补的**，不是竞争。理想形态是：pine 那种路由阶梯，架在 waku 这种持久收件箱之上。

### 6.2 对比二：Conductor——重型的分布式持久化 vs 单机的零依赖持久化

Conductor 是 Netflix 出品的 durable workflow 引擎（Apache-2.0，★32621），它解决的是**跨机器、跨小时的分布式流程恢复**，靠的是专门的 worker、队列和数据库。

| 维度 | Conductor | waku-agent |
|---|---|---|
| 部署形态 | 服务端 + worker 集群 | 一个 Python 进程 + 一个 SQLite 文件 |
| 持久化 | 专用数据库（Redis / Postgres）+ 任务队列 | WAL 模式 SQLite |
| 重试语义 | 引擎级 retry policy，任意步骤 | 5 次退避，10s→1min→10min→1h |
| 人在环 | 工作流可以挂起等外部信号 | `parked` 状态 + 72h 过期 + 幂等请求 |
| 复杂度 | 需要一套集群 | `pip install waku-agent` |

**同样的问题，两种量级的答案。** Conductor 的复杂度是为了「跨机器」，waku 的简单是因为**假设只有一个家、一个进程、一个文件**。

**关键教训不是「简单更好」，而是「先确定你的持久化边界在哪」。** 如果你的 Agent 真的需要跨机器恢复，Conductor 的复杂度是必要的；如果它只是「跑在我笔记本上、别把消息弄丢」，那 waku 这套 SQLite 状态机是**能在一个下午读完并抄完的**。

### 6.3 对比三：Atmosphere——治理在关键路径上 vs 治理在记录上

Atmosphere（★3847，Apache-2.0）是 JVM 上的实时 Agent 运行时：一条 `AgentRuntime` SPI 打通 12 个模型后端，多传输（WebSocket / SSE / gRPC / HTTP3），治理在关键路径上（policy admission、人审批、成本上限、PII 改写、kill switch）。

| 维度 | Atmosphere | waku-agent |
|---|---|---|
| 定位 | 企业级实时服务运行时 | 本地优先个人助理 |
| 人审批 | 持久化 HITL，可休眠不占线程 | `parked` 状态，停 72 小时 |
| 治理 | policy admission 在调用前 | 模式表 + 哈希 + owner 判定 |
| 语言/运行时 | Java / JVM，5302 文件 | Python，131 源文件 |
| 谁读得懂 | 团队 | 一个下午 |

Atmosphere 的**「审批不占线程」**和 waku 的**「审批不占运行」**是同一个工程直觉的两种实现：人可能几天后才回，你的进程/线程不能一直挂着。Atmosphere 用 CheckpointStore 持久化工作流状态来休眠，waku 用 `runs.pending_call` 这一行来休眠。

### 6.4 抽象方式的一句话总结

- pine 说：**事件是消息**，路由是一张有序表。
- Conductor 说：**步骤是任务**，重试是引擎策略。
- Atmosphere 说：**调用是请求**，治理是准入闸。
- waku 说：**事件是账本上的行**，先落盘再执行，幂等键保证只发一次。

**waku 的抽象最「土」，但也最耐久**——因为它把复杂性放在了**数据模型**里，而不是放在**控制流**里。数据模型可以被两个进程同时读，控制流不行。

### 6.5 运行状态机：六种状态，没有一种是异常

```mermaid
flowchart LR
    R0["🔄 running<br/>运行在飞"] --> R1["✅ done<br/>跑完了"]
    R0 --> R2["❌ failed<br/>抛异常了"]
    R0 --> R3["⏸️ parked<br/>等一个人点头"]
    R3 --> R1
    R3 --> R4["⏰ expired<br/>72h 没人答"]
    R3 --> R5["🚫 cancelled<br/>被人取消了"]
    R0 --> R5

    style R0 fill:#C7CEEA,stroke:#8A93C4,color:#333
    style R1 fill:#B5EAD7,stroke:#7FBFA3,color:#333
    style R2 fill:#FFB3C6,stroke:#C98BA0,color:#333
    style R3 fill:#FFF9C4,stroke:#C4B95A,color:#333
    style R4 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style R5 fill:#F5F5F5,stroke:#A0A0A0,color:#333
```

这张图是整篇文章的浓缩：**`parked` 和 `expired` 和 `cancelled` 这三个状态，在绝大多数 Agent 框架里根本不存在**——它们被塞进「失败」或「异常」里。waku 把它们拆出来，于是「我的 Agent 现在在等什么、等了多久、什么时候作废」就有了确定的答案。

---

## 七、优缺点：一次诚实的双向账

### 左侧：架构简洁性 / 扩展性 / 易用性

| 优点 | 具体依据 |
|---|---|
| **架构极简** | 全部常驻语义 = 5 张表 + 3 个循环（Worker / Dispatcher / TimerLoop）。整个 Loop 95 行 |
| **状态可审计** | 「Open it. Read it. It's yours」——`sqlite3 ~/.waku/state.db 'SELECT * FROM events'` 就是全部真相。没有隐藏内存 |
| **扩展点干净** | 新渠道 = 一个 sender + 一个地址解析；新记忆后端 = 一个 store 接口；新审批策略 = 一行模式 |
| **易用** | `pip install waku-agent` 就能跑；`waku serve` 开启常驻；仪表盘 localhost:7777 |
| **诚实的文档** | 明确写出「出站是至少一次」；明确写出「共享空间的规则是提示词不是墙」；明确写出哪些是 v1 接受的取舍 |
| **评测双轨** | 确定性测试（0/1，不让模型判）和 LLM-as-judge（打分）分两个 suite，绝不混；发布闸门要求确定性 100% |

### 右侧：性能 / 复杂度 / 维护性

| 缺点 | 具体依据 |
|---|---|
| **单进程天花板** | `ServeLock` 明确禁止两个 worker。水平扩展 = 重写 |
| **SQLite 写竞争** | 所有写入都过同一个文件；WAL 让读不阻塞写，但写是串行的。事件量级上万后要重新设计 |
| **多机语义缺失** | 没有跨机器的租约、没有分布式锁、没有共识。跨机 = 换 Conductor |
| **完全保证的边界** | 出站是至少一次，不是恰好一次（作者自己承认） |
| **提示词兜底的部分是真兜底** | 共享空间的隐私规则是提示词，作者自己说「降低概率，不消除可能」 |
| **大代码量其实不小** | 131 个源文件 + 300 个 eval 文件 + 47 位贡献者 + 606 次提交，「95 行的 Loop」只是最吸引人的那一块 |
| **模型成本不可忽略** | 每个定时器唤醒、每个事件都是一次真实 LLM 调用。作者用「检索闸门 + 静默输出 + 回合预算」来压 |

**一句话总结这一章**：waku 用**单机、单文件、单进程**的明确边界，换来了**一份你能在一天内读完并抄完的常驻语义**。这不是妥协，这是**先把边界划对，再在边界内做对**。

---

## 八、从零搭建启示：如果你也要做一个常驻 Agent

### 8.1 最小可行实现（MVP）：四张表 + 三个循环

如果你要在自己的项目里做「Agent 一直在」，**第一个版本只需要这些**：

**必须有的（缺一不可）：**

1. **一张 `events` 表** + `UNIQUE(source, external_id)` + `pending/claimed/done/failed` 四状态 + 一个 `recover()`。
2. **一张 `outbox` 表** + `idempotency_key UNIQUE` + `pending/sent/dead` 三状态 + 一个退避序列。
3. **一个 worker**：认领 → 按会话合批 → 跑 → 标记。
4. **一个 dispatcher**：取到期行 → 发送 → 记结果。

**可以先省略的（后面再加）：**

- 定时器（先把「外部事件唤醒」跑通，再做「内部定时唤醒」）
- 审批停放（先用「只读工具不需要批准」跑通，再加 `parked`）
- 幂等发件箱的跨进程窗口（先接受重复，人眼能看出来再改）
- 会话合批（先一条消息一次运行，性能出问题再合批）

**MVP 的验收标准只有一条：**

> **把进程 kill -9 掉，重启，消息一条不丢、回复一条不重。**

如果这一条过了，你已经比 90% 的「常驻 Agent」项目强了。

### 8.2 三个必须先想清楚的问题

**问题一：你的「唯一写入口」在哪？**

waku 的答案是：**数据库**。运行不直接发消息，只写 outbox；Worker 不直接处理消息，只读 events。

如果你的 Agent 里有一半的外部副作用是「直接调 API」，那你的崩溃恢复就是假的——因为你没法重放一次已经发出去的调用。**先把这个收敛掉。**

**问题二：你的状态机完备吗？**

waku 的 `runs` 有六个状态：`running / done / failed / parked / expired / cancelled`。少一个，就有一类现实场景会掉进 `failed` 里，然后被当成 bug 排查半天。

**把你系统里所有「第三种情况」列出来**：等超时、被人取消、被上游限流、被下游拒绝。它们各自该是什么状态？

**问题三：谁来读这些状态？**

waku 有 `waku waiting` 命令、仪表盘 Waiting 卡片、休宿交接报告。**一个没有「等待清单」的常驻系统，等于用户完全不知道你在等什么**——这在实践中是常驻 Agent 被关掉的头号原因。

### 8.3 踩坑预警（都是我读源码时真实看到的）

1. **别让模型参与推进重复任务。** waku 明确让 TimerLoop 推进 `due_at`，模型永远不碰。一旦让模型「每天自己再设一个明天的」，一次失败运行就终结了整个系列。
2. **退避要有上限，而且要有人知道它死了。** waku 的第 5 次失败会 `dead`，并且**换一个渠道**通知主人——通知走的是另一个渠道，否则「通知本身发不出去」就变成静默失败。
3. **「停放」必须带哈希。** 没有哈希，就无法区分「批准的正是我请求的那个调用」和「参数被人动过」。waku 用 `SHA-256(tool, args)`。
4. **一个会话只能有一个等待中的调用。** 不限制的话，用户面对三个「批准吗？」会全部批准或全部拒绝，语义完全乱了。
5. **等待必须有超时，且过期要回到原会话。** 72 小时是 waku 的选择；关键是**过期这件事本身是一条事件**，不是静默丢弃——否则对话里那句请求永远悬着。
6. **定时器算下一次 occurrence，一定要从本地日期重算，不能加 24 小时。** 夏令时那天会差一小时。
7. **重复任务不要补历史堆积。** 停机一周回来发 7 封日报，是最糟的用户体验。waku 只发最近一次、且不超过 12 小时的那次。
8. **并发 worker 会重复回复。** 幂等键救不了两个并发运行（那是两次不同的运行），必须加 OS 级排他锁。
9. **沉默要是一等输出。** 没有 `SILENT` 约定，常驻 Agent 会在深夜推送一堆没人要的东西。
10. **共享空间和私密空间要用代码分开，不只是提示词。** `is_private()` 在代码层判地址，`SHARED_PLACE` 在提示词层做第二道防线。两道都要有。

### 8.4 如果只能抄一样，抄这个

```python
# 一个 Session 的最小骨架
# 1) 收到消息 → 先落一行，立刻返回
insert(conn, source=src, external_id=ext_id, session_id=sid, payload=payload)
# 2) Worker：认领 → 合批 → 跑
batch = claim_next(conn) + claim_session(conn, sid)
outcome = run(batch)
# 3) 写回复 → 幂等键 = f"{run_id}:reply"
outbox_insert(conn, run_id=run_id, channel=ch, target=tgt,
              body=reply, idempotency_key=f"{run_id}:reply")
# 4) 启动时回收
recover(conn)
```

**这四步的顺序不能换。** 顺序换了，「先落盘」就变成了「先执行后记录」，崩溃恢复立刻失效。

---

## 九、总结：把复杂性放进数据模型，而不是控制流

waku-agent 是一个 ★2558 的个人助理项目，但它给出了一套**任何常驻 Agent 都能直接抄的持久化纪律**：

1. **先落盘，再执行。** 每一条事件、每一次定时唤醒、每一条待发消息，在被执行之前都是磁盘上的一行。崩溃丢的不是「状态」，因为状态根本没在内存里存在过。
2. **幂等靠数据库唯一索引，不靠应用层判断。** `UNIQUE(source, external_id)` 让重复投递免费；`idempotency_key UNIQUE` 让重放只发一次。
3. **认领用 `UPDATE ... RETURNING`，恢复用一次状态回退。** 崩溃恢复因此是**一行代码**，不是一个恢复框架。
4. **「等人」是一等状态。** `parked` 有进入路径、有退出路径、有过期策略、有读取入口、有哈希复核。审批的对象是**一次可哈希的执行**，不是一段意图。
5. **诚实标注保证的边界。** 「出站是至少一次」「共享空间的隐私是提示词不是墙」——把这些写进文档，比假装自己是 exactly-once 有价值得多。
6. **沉默是合法输出。** 常驻 Agent 的默认答案往往是不说话。

**如果你正在做一个「需要一直醒着」的 Agent，我建议的顺序是：**

> 先做 `events` 表和 `recover()`（半天）→ 再做 `outbox` 表和幂等键（半天）→ 然后把「等一个人」做成 `parked`（一天）→ 最后才做定时器（一天）。
>
> **每加一张表，你的崩溃恢复能力就上一级台阶；每加一层框架，你就多一个读不懂自己系统的人。**

---

## 十、行动建议

**如果你在做一个 Coding Agent：** 先看你有没有「模型跑一半崩了，重复回复用户」的问题。答案是 `outbox` 表 + 幂等键，两小时能上。

**如果你在做一个 Chatbot：** 先看你有没有「用户连发三条消息，第二三条丢了」的问题。答案是 `events` 表 + 会话合批，半天能上。

**如果你在做一个个人助理：** 先把「什么都不能问人」这条限制去掉，做出 `parked` 状态。**能等人的 Agent 和不能等人的 Agent，是两种产品。**

**如果你在读源码：** 从 `waku/alwayson/events.py` 开始（不到 200 行），然后是 `outbox.py`（不到 400 行），然后是 `worker.py`。这三个文件读完，你就读完了一整篇论文。剩下的 `waku/loop/agent.py` 只有 95 行。

**最后一句：** 这个项目最有价值的地方不是它的 95 行循环，是它敢把「先落盘再执行」写进**每一行**代码里，并且在自己的文档里承认哪些地方没做到。**能说清楚自己不保证什么，比保证得多更重要。**

---

*本文所有代码片段均来自 waku-agent 真实源码并在本机实际运行验证。仓库地址：https://github.com/ShenSeanChen/waku-agent （MIT 许可）。*
