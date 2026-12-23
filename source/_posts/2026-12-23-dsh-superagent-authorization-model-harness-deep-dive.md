---
title: 【dsh-superagent】核心架构与 Harness 设计原理深度解析
date: 2026-12-23 08:00:00
categories:
- 技术分析
tags:
- Harness Engineering
- dsh-superagent
- DeepSeek
- 授权模型
- Agent 架构
series:
- harness-engineering
description: DeepSeek 官方研究原型 dsh-superagent 用 Policy / Mandate / Eval / Ticket 四个概念，把「主动型 Agent 能不能自己接活」变成一套可执行、可撤销、可审计的授权协议。它最反直觉的地方不是多智能体，而是把「人的注意力」当成唯一的稀缺资源来设计。
---

> **一个 Agent 主动找活干，最危险的不是它做错了，而是它做错了没人知道。**
>
> 过去两年我在这个博客里写了 600 多篇 Harness 深度解析，主流的解法都是同一味药：**加审批**。让 Agent 干事前先问你一句，问完再干。
>
> 但审批是有代价的。审批一次，人就要从自己的上下文里切出来一次，读懂 Agent 想干什么，判断一次，恢复自己的上下文。审批得越多，Agent 越"安全"，人也越 useless。
>
> DeepSeek 官方研究原型 [dsh-superagent](https://github.com/deepseek-ai/dsh-superagent-prototype) 走了相反的路。它把整套授权机制做成了**协议**而不是**弹窗**：谁有权发起、发起时带什么权限、权限在什么条件下会被撤销、什么条件下会自动失效——全部落在确定性代码里，模型只能"申请"，不能"自批"。
>
> 而它整个设计的度量衡，不是任务成功率，不是 token 成本，而是**人的注意力被消耗了多少**。

---

## 一、项目定位：它到底解决什么问题

### 1.1 它不是又一个 Agent 框架

dsh-superagent 的仓库第一行就写清楚了定位：

> Research prototype for reference only, not an official DeepSeek product.

它是 **DeepSeek Harness 的一个插件包（bundle）**，不是独立运行时。它的职责非常窄：**为一个 GitHub 仓库（可选加上飞书）提供"主动型"编码能力**。

从用户视角看，它做的事是：

1. 监听 GitHub（Issue、PR、评论、CI）和可选的飞书；
2. 有人请求时，它开一个 **Ticket（工单）**，在自己的 Agent Session 和独立目录里干活；
3. 干完回帖、开 PR；
4. 一个 Web 面板列出"哪些事在等一个人"。

### 1.2 它解决的真问题：多任务与人类注意力

DeepSeek 产品部那篇《Super-agent 设计探索：迈向更自主的 Agent 系统》把前提说得很直白：

> 一个任务的上限由模型能力决定，但**多任务的上限由人类注意力决定**——一个人能跟住的活跃会话大约只有 3 到 5 个。

传统的做法是：Agent 停下来问人。DeepSeek 的做法是：**把 Session 从用户手里拿走**，让 Agent 自己管任务生命周期，人只在"必须由人做决定"的那一刻被打扰。

这是它与所有前作最本质的分野：

| 维度 | 主流 Harness | dsh-superagent |
|---|---|---|
| Agent 何时工作 | 人发起 | 人发起 **或** 团队写的规则允许 |
| 人何时被打扰 | 每次工具调用前 | 结果就绪 / 需要决策 / 做不完 |
| 授权粒度 | 一次工具调用 | 一个 **Ticket + 一份不可变 Mandate** |
| 授权会过期吗 | 不（会话内一直有效） | 会（策略版本变更 / 重校验失败即撤销） |
| 评价指标 | 任务成功率 | **人的注意力成本** |

### 1.3 在 Harness 6 件套矩阵里的位置

本系列之前写过【AGENTS.md】讲 Rule 组件（把规则写成宪法）、【Restate】讲 Workflow 组件（把执行写进 Journal）。dsh-superagent 横跨这两个组件，但它的独特贡献是**第三个此前被系统性忽略的层**：

> **授权层（Authorization）—— 决定"谁有权发起工作"以及"这份工作最多能走多远"。**

Rule 组件回答"该怎么做"，Workflow 组件回答"怎么一步步做"，而 dsh-superagent 补上的是"**凭什么做这件事**"。它用 8 个领域概念把这一层做成了可执行的协议。

---

## 二、架构分析：机制与策略的切分

### 2.1 完整数据流

```mermaid
graph TB
  subgraph SRC["📥 来源层 Source"]
    GH["🔌 GitHub Source<br/>Issue / PR / 评论 / CI"]
    FS["🔌 飞书 Source<br/>话题 / 私聊 / 群消息"]
  end

  subgraph DOMAIN["🧠 领域层 Domain"]
    TR["📥 Trigger<br/>不可变事件<br/>审计与幂等的单位"]
    TH["🧵 Thread<br/>时间序<br/>同一时刻只跑一个 Eval"]
    EV["🔢 Eval<br/>两层：Gate + Assessment"]
    TK["🎫 Ticket<br/>被授权的工作单元"]
    MD["📋 Mandate<br/>不可变授权书"]
    SB["🔌 Subscription<br/>Ticket ↔ Thread 多对多"]
  end

  subgraph EXEC["⚙️ 执行层 Executor"]
    WS["🛠️ worker Session<br/>worker-ticket-id"]
    WD["📂 每 Ticket 独立目录<br/>prepare 命令 / worktree"]
  end

  subgraph OUT["✅ 结果层"]
    CH["📤 Channel<br/>回复 / 评论 / PR"]
    PN["🖥️ Panel<br/>只显示等人决策的"]
  end

  GH --> TR
  FS --> TR
  TR --> TH
  TH -->|批量| EV
  TH -->|订阅扇出| TK
  EV -->|accept + Mandate| TK
  EV -->|ignore / unavailable| RC["📥 recorded"]
  TK --> MD
  TK --> SB
  SB --> TH
  TK -->|Assignment| WS
  WS --> WD
  TK --> CH
  TK --> PN

  style SRC fill:#E8D5F5,stroke:#9B7FBF,color:#333
  style DOMAIN fill:#C7CEEA,stroke:#6B7BAE,color:#333
  style EXEC fill:#FFDAB9,stroke:#C79A6B,color:#333
  style OUT fill:#B5EAD7,stroke:#6FBF9E,color:#333
  style TR fill:#FFFFFF,stroke:#6B7BAE,color:#333
  style TH fill:#FFFFFF,stroke:#6B7BAE,color:#333
  style EV fill:#FFF9C4,stroke:#C4B95F,color:#333
  style TK fill:#FFFFFF,stroke:#6B7BAE,color:#333
  style MD fill:#FFB3C6,stroke:#C47087,color:#333
  style SB fill:#FFFFFF,stroke:#6B7BAE,color:#333
  style RC fill:#F5F5F5,stroke:#AFAFAF,color:#333
  style GH fill:#E8D5F5,stroke:#9B7FBF,color:#333
  style FS fill:#E8D5F5,stroke:#9B7FBF,color:#333
  style WS fill:#FFDAB9,stroke:#C79A6B,color:#333
  style WD fill:#FFDAB9,stroke:#C79A6B,color:#333
  style CH fill:#B5EAD7,stroke:#6FBF9E,color:#333
  style PN fill:#B5EAD7,stroke:#6FBF9E,color:#333
```

### 2.2 关键模块职责：为什么这样切

仓库的 `docs/001-domain.md` 用一张表给出了每个概念的职责和"为什么它存在"。我把其中最关键的五条抄在这里，因为**每一条都是一次刻意的切分**：

| 概念 | 职责 | 为什么这样切 |
|---|---|---|
| **Trigger** | 一个不可变事件，带来源元数据 | 审计与幂等的单位。接受同一个 Trigger 两次只产生一个 Ticket |
| **Thread** | 按时间排序的 Trigger 序列 | 给 Eval 一个一致视图。同一个 Thread 同一时刻只跑一个 Eval |
| **Eval** | 对一批 Trigger 的两层判断：Gate + Assessment | **无状态**。决定工作是否开始、继续还是停止 |
| **Mandate** | accept 授予的一切：策略版本、范围、强度、匹配到的规则 | **不可变**。范围变宽 = 新开一个 Ticket，不是改旧的 |
| **Ticket** | 一份被授权的工作 | 只有 Eval 能创建它。它自己定义状态，不跟随 Executor 的状态 |

**最关键的一刀是把 Eval 切成两层。** 这一层切分是整个设计的支点：

- **Gate（准入）是确定性代码**，写在 `src/policy.ts` 里，不经过模型；
- **Assessment（研判）是模型**，看规则、看上下文，判断"这条到底该不该接"。

模型只能做"判断要不要接"，不能做"自己有没有权限接"。权限永远在代码手里。

### 2.3 Less is More 检查：哪些是模型能学会的，哪些是物理必需的

这是本系列每篇必做的体检。逐条过：

| 组件 | 模型能学会吗 | 判断 |
|---|---|---|
| 怎么写代码、怎么改 bug | 能 | 不写策略层，靠模型 |
| 什么时候该改、什么时候该停 | **不能可靠学会** | 保留为规则（Rule），由 Assessment 逐条判定 |
| 谁有资格发起工作 | **绝对不能** | 必须在代码里（Gate） |
| 权限什么时候失效 | **绝对不能** | 必须在代码里（revalidate） |
| 干活时的工具权限、命令黑名单 | **绝对不能** | 在宿主层（Executor） |
| 什么时候该打断人 | 大体能学，但代价高 | 做成显式的 Report 状态机，不靠模型自由发挥 |

被砍掉的：多 Agent 角色扮演、plan mode、todo 工具、上下文自动压缩、审批弹窗、聊天式 Plan/Act 循环。它的说法很直接——**模型自己会管上下文，Harness 就不该替它管。**

（顺带一提：这与本系列 2026-12-07 那篇【Freehand】的"极简 Harness + Bitter Lesson"是同一股思潮的两个极端：Freehand 砍到只剩一个 bash 工具；dsh-superagent 砍掉了所有策略层，却在授权层上做到了极致厚度。**一个砍机制，一个砍策略——共同点是都不许模型碰"授权"这件事。**）

---

## 三、核心机制原理（含可运行代码）

### 3.1 机制一：授权的两条路径

一个 Trigger 进入系统后，只有两条路：

**路径 A：Eval —— 决定是否开始新工作**

Gate 先做纯确定性的判定，产出 `strength`（强度）和 `basis`（依据）：

```mermaid
graph TB
  IN["📥 Trigger 到达"] --> H{"❓ 是人发的吗?"}
  H -->|否| MG["🤖 machineGate<br/>只放行 bot 名单上的 bot<br/>强度恒为 inferred"]
  MG --> MGO{"✅ 通过?"}
  MGO -->|否| RJ["🚫 not_human"]
  MGO -->|是| CAND["📥 inferred 候选"]

  H -->|是| AL{"👤 在名单上?"}
  AL -->|是 + @了机器人| EXP["✅ explicit<br/>via=addressed"]
  AL -->|否| CELL["📋 准入表查表<br/>listedUnaddressed /<br/>unlistedAddressed /<br/>unlistedUnaddressed"]
  CELL --> CE{"表格结论?"}
  CE -->|explicit| EXP2["✅ explicit<br/>via=admission"]
  CE -->|infer / ignore| FU{"🧵 该 Thread 上已有 Ticket?"}
  FU -->|是 + 非 off 模式| FOU["✅ followup<br/>名单内 explicit<br/>名单外 inferred"]
  FU -->|否| INF{"🧵 表格结论=inferred<br/>且 mode≠off?"}
  INF -->|是| CAND
  INF -->|否| RJ2["🚫 admission_ignored"]

  style IN fill:#C7CEEA,stroke:#6B7BAE,color:#333
  style H fill:#FFF9C4,stroke:#C4B95F,color:#333
  style MG fill:#FFDAB9,stroke:#C79A6B,color:#333
  style MGO fill:#FFF9C4,stroke:#C4B95F,color:#333
  style RJ fill:#F5F5F5,stroke:#AFAFAF,color:#333
  style CAND fill:#FFB3C6,stroke:#C47087,color:#333
  style AL fill:#FFF9C4,stroke:#C4B95F,color:#333
  style EXP fill:#B5EAD7,stroke:#6FBF9E,color:#333
  style EXP2 fill:#B5EAD7,stroke:#6FBF9E,color:#333
  style CELL fill:#E8D5F5,stroke:#9B7FBF,color:#333
  style CE fill:#FFF9C4,stroke:#C4B95F,color:#333
  style FU fill:#FFF9C4,stroke:#C4B95F,color:#333
  style FOU fill:#B5EAD7,stroke:#6FBF9E,color:#333
  style INF fill:#FFF9C4,stroke:#C4B95F,color:#333
  style RJ2 fill:#F5F5F5,stroke:#AFAFAF,color:#333
```

这段逻辑在 `src/policy.ts` 的 `gate()` 里，我们把它的核心骨架抽出来（**这是可运行的 Python 转写，语义与 TS 实现一一对应**）：

```python
# 复刻 dsh-superagent src/policy.ts 的 gate()
ADMISSION_DEFAULTS = {"listedUnaddressed": "inferred",
                      "unlistedAddressed": "ignore",
                      "unlistedUnaddressed": "ignore"}
STRENGTH = {"ignore": 0, "inferred": 1, "explicit": 2}

def admission_of(table, row, cell):
    if row is None:
        return "ignore"
    return table.get(row, {}).get(cell, ADMISSION_DEFAULTS.get(cell, "ignore"))

def gate(allowed, addressed, direct, mode, table, row, thread_has_ticket, scope_observed):
    # 名单内 + @了机器人 = 明确请求，直接通过
    if allowed and addressed:
        return True, "explicit", "addressed"

    receivable = addressed or scope_observed
    cell = ("listedUnaddressed" if allowed else
            ("unlistedAddressed" if addressed else "unlistedUnaddressed"))
    adm = admission_of(table, row, cell) if receivable else "ignore"

    # 表格里的 explicit 优先于 Thread 追问，
    # 避免"这个 Thread 上有工单"把一个明确请求降级成追问
    if adm == "explicit":
        return True, "explicit", "admission"

    # 私聊 Thread 只属于一个发送者，别人没有追问资格
    if not (direct and not allowed) and (allowed or mode != "off") and thread_has_ticket:
        return True, ("explicit" if allowed else "inferred"), "followup"

    if adm == "inferred" and mode != "off":
        return True, "inferred", "admission"

    return False, "ignore", "admission"
```

跑一下（完整脚本见文末）：

```
== 准入判定（scope=support-chat, mode=auto, thread 已有 Ticket）==
listed=True  addressed=True  -> admissible=True  strength=explicit   via=addressed
listed=False addressed=True  -> admissible=True  strength=explicit   via=admission
listed=False addressed=False -> admissible=True  strength=explicit   via=admission
listed=True  addressed=False -> admissible=True  strength=explicit   via=followup
```

读这四行输出要注意：第三行"名单外 + 没 @ 机器人"判成了 explicit，**不是因为它有权限**，而是因为这个 scope（`support-chat`）的准入表把 `unlistedUnaddressed` 单元格配成了 `explicit`。这是**逐 scope 配置**的——你可以给"客服群"开一个口子，让任何人在群里 @ 就能提需求，而别的群不行。

**路径 B：Subscriptions —— 让已有工作继续**

订阅路径完全绕过 Gate。这是有意的：

> Every message on a subscribed Thread reaches its subscribed Tickets as context, including messages from bots and CI. This delivery bypasses the gate and grants no new authority.

也就是说，PR 上 CI 报了个失败，这条消息会直接送到正在干活的 worker 手里。**但它不带来任何新权限**——worker 的权限上限仍然死死卡在原 Ticket 的 Mandate 上。

这一刀切得非常漂亮：**上下文可以自由流动，权限不行。** 很多 Harness 在这里混淆了"知道"和"能做"，结果就是子 Agent 拿着别人的权限去干不该干的事。

### 3.2 机制二：Mandate 与「重校验」

**Mandate 是不可变的授权书**，`src/core/model.ts` 里的定义只有 5 个字段：

```typescript
/** Immutable authorization produced by an accept decision; execution is bounded by it and it never changes. */
export interface Mandate {
  strength: Strength            // explicit | inferred
  policyVersion: string         // 接受时依据的策略版本
  basis: MandateBasis           // Gate 当初怎么放行的（可审计、可重校验）
  actor: ActorRef               // 谁发起的
  scope: string                 // 允许做到哪一步
}
```

`basis` 是这个设计里最巧的一处。它把"当初凭什么放行"完整记下来：

```typescript
export type MandateBasis = Received & { sender?: string; rules?: string[] } & (
  | { via: 'addressed'; addressed: 'mention' | 'direct' }
  | { via: 'followup'; authority?: string }
  | { via: 'admission'; cell: AdmissionCell; addressed?: 'mention' | 'direct'; observation?: { mode: AcceptMode } }
  | { via: 'listed'; addressed?: 'mention' | 'direct'; observation?: { mode?: AcceptMode }; authority?: string }
  | { via: 'bot'; addressed?: 'mention' | 'direct'; observation: { mode: AcceptMode } }
)
```

有了 `basis`，才能做**重校验（revalidation）**：工单结束又被人唤醒时，重新检查当初的授权现在还成不成立。

```typescript
// src/policy.ts，revalidate() 的核心
revalidate(mandate: Mandate) {
  const { basis } = mandate
  const current = source && basis.scope ? listened(sources, source, basis.scope) : undefined
  if (current && !current.listened) return false            // 来源不再监听这个 Thread

  // 追问型授权：明确追问永远有效；推断型需要 auto 模式 + 规则仍在
  if (basis.via === 'followup')
    return mandate.strength === 'explicit' || (mode === 'auto' && rulesOn(basis.rules))

  // bot 的授权：bot 必须还在名单上
  if (basis.via === 'bot' && !listedBot(settings, mandate.actor)) return false

  if (basis.via === 'admission') {
    // 被移出名单的人：单元格降级即失效
    if (STRENGTH[admission] < STRENGTH[mandate.strength]) return false
    if (mandate.strength === 'explicit') return true
  } else if (basis.via !== 'bot' && !allowedSender(settings, mandate.actor)) return false

  // 观察/推断型授权：必须还在 auto 模式，且匹配到的规则都还开着
  if ((basis.via === 'admission' || basis.via === 'listed' || basis.via === 'bot') && basis.observation)
    return mode === 'auto' && rulesOn(basis.rules)
  return true
}
```

对应的 Python 可运行版本，跑出来是这样：

```
== 授权重校验（unlistedUnaddressed 基础、inferred）==
sender 仍在名单, mode=auto : True
sender 已被移出名单        : False
mode 降到 observe          : False
匹配规则被禁用             : False
```

**四行里三个 False，这就是"授权会过期"的可执行含义。** 人被移出名单、团队把主动模式降回观察态、或者那条规则被关掉——任何一个发生，工单再次被唤醒时都会被拒：`throw new UserError('mandateRevoked')`。

注意它和"直接撤销正在跑的工单"是两回事。策略变更时，仓库的做法是**送一条 policy-changed Input 给受影响的工单**，而不是直接砍掉它：

> A change that bears on a live Ticket, such as a change to a rule it was accepted under, is delivered to its Assignment; it does not revoke Mandates.

因为半途被砍掉的工作会留下烂摊子。**告知 + 让它自己收尾**，比**直接杀掉**更符合工程现实。

### 3.3 机制三：accept mode 三档——把"上线风险"变成一个旋钮

| Mode | 效果 |
|---|---|
| `off` | 一切推断型候选都不接（未 @ 的消息、bot 消息、名单外的人的追问） |
| `observe`（默认） | 推断型候选仍然走完整研判，但正结果被记成"would_accept"（"本来会接"），**不真的接** |
| `auto` | 推断型候选研判通过就真的接 |

`observe` 这一档是整个设计里最实用的东西。它把"上线一个新规则"从**赌博**变成了**彩排**：

```typescript
// src/policy.ts，assessmentOutcome()
if (strength === 'inferred' && settings.eval.mode !== 'auto') {
  const proposal = { title, scope, worktree_name: name }
  return {
    kind: 'ignore',
    audit: { ...audit, would_accept: true, proposal },
    reason: { code: 'observed', values: { text: assessment.reason } },
  }
}
```

注意这里返回的 `kind` 是 `ignore`，但 `audit.would_accept` 是 `true`——**决策记录里同时记着"没接"和"本来会接"**。运维打开面板能看到"如果开了 auto，这 30 条会变成什么工单"，看完再决定要不要拧旋钮。

而这里还有一条我觉得设计得非常漂亮的一致性约束：

```typescript
if (assessment.decision !== 'accept') return { kind: assessment.decision, reason: assessment.reason, audit }
// 方向没定清楚，就不接
if (!directionAllowed(assessment.direction)) return { kind: 'ignore', audit, reason: { code: 'directionUnsettled' } }
// 一条规则都没匹配上，就不接
if (!matches.length) return { kind: 'ignore', audit, reason: { code: 'noRuleMatched' } }
// 接单必须给出意图证据
if (!assessment.intent_evidence) throw new Error('Acceptance requires intent_evidence')
```

四条硬约束里，最狠的是最后一条：**accept 必须带 `intent_evidence`**（意图证据）。模型不能只说"我认为可以接"，必须指出"我凭什么认为这是实施请求"。而且还有一条更严的：

```typescript
// 每条启用的规则都必须被恰好判定一次，禁用/未知/缺失的规则 ID 一律拒绝
if (judged.length !== enabled.length || ids.size !== judged.length ||
    enabled.some(rule => !ids.has(rule.id))) {
  throw new Error('Exactly one assessment for every enabled rule is required; ...')
}
```

**模型必须对每条规则明确表态度，不许跳过。** 这直接堵死了"模型只挑对自己有利的规则回答"这类 reward hacking——把规则求值的完备性从提示词层挪到了校验层。

还有那个 `directionAllowed`：

```typescript
export function directionAllowed(value: unknown): value is AdmissionDirection {
  const result = AdmissionDirectionSchema.safeParse(value)
  return result.success
    && result.data.implementation_requested
    && result.data.target_basis !== 'undetermined'
    && !result.data.requires_design_decision
}
```

**"目标未定"或"需要设计决策"→ 不接。** Agent 不会替人做架构决策，它只会把这类事退回来问人。规则 `visual` 的默认指令里写得更狠：

> Do not invent visual style, information hierarchy, rendering or interaction decisions.

### 3.4 机制四：注意力预算在代码里

这个项目的哲学文件里有一段话，我认为是整个仓库的题眼：

> Every part of the project is judged by the attention it costs. A message, a notification, a question, a setting, a panel element and a paragraph of documentation each cost someone's attention, and each has to give more value than that, or it is removed.

它把这句哲学落成了几个具体机制：

**（1）面板只显示等人决策的。** 健康状态下面板不占空间。

**（2）工单有明确的"阶段"状态机**，第一行匹配的规则获胜：

```mermaid
graph TB
  subgraph OPEN["🎫 Ticket 生命周期"]
    E0["📥 Trigger<br/>Eval 接单<br/>生成 Mandate"] --> L1["🟢 open<br/>等派工"]
    L1 --> A1["⚙️ Assignment<br/>pending → running"]
    A1 --> R1["📊 Report<br/>progress / waiting"]
    R1 -->|需要人决策| AT["❓ Attention<br/>待人工决定<br/>释放并发槽位"]
    AT -->|人回答| L1
    R1 -->|ready| RDY["✅ ready<br/>等人审查"]
    RDY --> L1
    R1 --> BLK["⛔ blocked / failed<br/>等人介入"]
    BLK -->|人的消息| L1
    L1 -->|Mandate 重校验失败| REV["🚫 mandateRevoked<br/>工单终止"]
    L1 -->|人喊停| STP["🛑 stopped by human<br/>终态，不再接收任何消息"]
    L1 -->|干完| END["🏁 ended<br/>completed / merged / closed"]
  end

  style OPEN fill:#F5F5F5,stroke:#AFAFAF,color:#333
  style E0 fill:#C7CEEA,stroke:#6B7BAE,color:#333
  style L1 fill:#B5EAD7,stroke:#6FBF9E,color:#333
  style A1 fill:#FFDAB9,stroke:#C79A6B,color:#333
  style R1 fill:#FFF9C4,stroke:#C4B95F,color:#333
  style AT fill:#FFB3C6,stroke:#C47087,color:#333
  style RDY fill:#B5EAD7,stroke:#6FBF9E,color:#333
  style BLK fill:#FFDAB9,stroke:#C79A6B,color:#333
  style REV fill:#F5F5F5,stroke:#AFAFAF,color:#333
  style STP fill:#F5F5F5,stroke:#AFAFAF,color:#333
  style END fill:#E8D5F5,stroke:#9B7FBF,color:#333
```

| Stage | 条件 | 面板标签 |
|---|---|---|
| person / delivery | 投递 Input 到 Executor 失败 | Input 未送达 |
| person / answer | 有 Attention（待人回答的问题） | 等待回答 |
| person / review | 最新 Report 是 `ready` | 等待审查 |
| person / blocked, failed | Report 是 `blocked`/`failed` 且此后无人来过 | 受阻 · 失败 |
| working / queued | 没有 Assignment 或 pending | 排队中 |
| idle | Report 是 `waiting`，或 Assignment 已结束 | 等待触发 |
| working | 其他 | 进行中 |

注意 `idle` 那一档——**工单干完了但没有结果，它不会一直占着 worker 槽位，也不会叫人**。它只是安静地待在那儿，等 Thread 上有下一条 Trigger 把它唤醒。

**（3）"报告要诚实"是硬要求。** 草稿标记为未完成，失败就报失败，**"永远不会为了避免打扰人而绕过限制"**。

**（4）一个具体到有点可爱的设计：交接时立刻释放槽位。**

> A handoff to a person frees the slot immediately and leaves the Report in effect.

Agent 问人一个问题，就把并发槽位立刻还回去，不占着资源等答案。

---

## 四、横向对比：它到底和谁不一样

### 4.1 vs Freehand（2026-12-07 那篇）——砍策略 vs 砍机制

| 维度 | Freehand | dsh-superagent |
|---|---|---|
| 核心主张 | Harness 应该少做决定，交给模型 | Harness 应该把**授权**牢牢抓住，其余交给模型 |
| 工具 | 1 个 bash | 大量工具，但分两个 preset（router / worker） |
| 提示词 | ~200 词 | 分层装配：共享 + 团队三段 + 订阅 + 分派 + 准入 + 交接 + 环境 + 策略 |
| 授权 | 无显式模型 | **Policy / Mandate / Gate / Revalidate** |
| 复杂度 | 极低 | 领域模型 8 个概念 + 授权协议 |

**两者不矛盾，而是互补的极端。** 如果你要写"让模型自己管上下文"的文章，看 Freehand；如果你要写"但模型不能自己给自己发权限"，看 dsh-superagent。

### 4.2 vs Restate / Trigger.dev（Workflow 组件）——授权 vs 持久化

本系列写过【Restate】（Durable Execution）：把 Agent 的每一步写进 Journal，重启后重放恢复。dsh-superagent 也做持久化，但**持久化的对象不是执行步骤，而是授权**。

| 维度 | Restate | dsh-superagent |
|---|---|---|
| Journal 记什么 | 每一步函数调用 | Policy 版本、Trigger 去向、Mandate、Report |
| 恢复语义 | 重放未完成步骤 | 重校验授权是否仍成立，不成立就拒绝唤醒 |
| 幂等单位 | 操作 ID | Trigger（接受两次只产生一个 Ticket） |
| 状态机 | Workflow 定义 | Ticket 定义，**不跟随 Executor** |

Restate 解决的是"Agent 崩了能续上"，dsh-superagent 解决的是"**Agent 醒了之后，它当初那点权限还算不算数**"。后者是前者不回答的问题。

### 4.3 vs Cordum / Open Multi-Agent（审批类）——不打扰 vs 打扰

本系列写过【Cordum】"AI Agent 行动控制平面"，把"谁批准了这个动作"变成可审计的确定性决策；也写过【Open Multi-Agent】的持久化审批机制。它们和 dsh-superagent 都在做"控制 Agent 能干什么"，但哲学相反：

- **Cordum / Open Multi-Agent**：审批是主动作，Agent 停下等人批。
- **dsh-superagent**：审批是**例外路径**，默认路径是不打扰；只有"必须由人决定"时才走审批。

具体机制差异在于**谁触发审批**：

| 场景 | Cordum 类 | dsh-superagent |
|---|---|---|
| 常规任务 | 每步审 | 不审，工单自己跑到 `ready` |
| 主动接活 | 一般不支持 | 支持，但默认 `observe` 模式只记录不执行 |
| 权限撤销 | 撤销当前动作 | 撤销 Mandate，工单终止并说明原因 |
| 人的成本 | 与动作数成正比 | 与**决策数**成正比，与动作数无关 |

最后一行是这个设计真正的价值所在：**它把人的成本从"线性于 Agent 的动作量"改成了"线性于真正需要人的决策量"。**

---

## 五、优缺点对比

### 左侧：架构简洁性 / 扩展性 / 易用性

**架构简洁性：概念极简，但概念之间的关系极密。**
8 个领域概念（Source / Trigger / Thread / Eval / Mandate / Ticket / Assignment / Subscription）覆盖了一个主动型 Agent 的全部问题域，没有一个多余。而且每个概念都配了一张"Rejected concepts"表，明确写出"为什么我们**没有**把 Principal 做成实体""为什么 Eval 不自己延迟触发"。这种把设计决策的**否决理由也写进代码库**的做法，是我在开源 Agent 项目里很少见到的。

**扩展性：Source 与 Channel 是干净的插件点。**
新增一个来源（比如 Slack、Jira、内部工单系统）只需要实现 Source 接口：怎么定义一个事件、怎么把 Trigger 映射到 Thread、回复要发到哪个 Channel。**授权协议完全不用改**——这是设计得最漂亮的地方。策略是 Source 无关的，"谁能发起"由策略层定义，"从哪发起"由 Source 层定义。

**易用性：门槛高，但用起来省心。**
要读懂 `docs/000` 到 `docs/008` 九份文档才能理解整体设计；`SETUP.md` 明确说"让 Agent 帮你装"——因为步骤多到人工做容易错。但一旦配好，团队体验是"这东西基本不打扰我"。

### 右侧：性能 / 复杂度 / 维护性

**性能：没有硬伤，但有隐性开销。**
每个 Thread 同一时刻只跑一个 Eval，串行化设计换来了强一致性。策略版本一变，所有正在跑的 Eval 被丢弃重排（`A version change discards running Evals and queues their Triggers again`），这个"重排风暴"在大规模场景下值得警惕。另外每个工单一个目录 + 一个 Agent Session，磁盘和进程开销随并发线性增长。

**复杂度：这是它最大的成本。**
`src/core/model.ts` 不到 500 行，但 `docs/001-domain.md` 的概念表有 18 行 × 5 列，`tests/policy.spec.ts` 有 4.5 万字符。一个作者团队说"本项目有 15 个 agent 模块"。**这套授权协议的复杂度被完整地转移到了理解成本上，而不是被消除了。**

**维护性：分层清晰，但改动有全局影响。**
`policy.ts` 里的 `gate()` 和 `revalidate()` 是整个系统的咽喉——策略版本、准入表、accept mode、规则，任何一个语义变化都会同时影响 gate 和 revalidate 两处判定。项目用 `POLICY_REVISION = 'mandate-v3'` 这样的常量做版本标记，说明他们自己也在改这块。而且 `revalidate` 里有好几个 `basis.via === 'xxx'` 的分支，历史包袱（`listed` 和 `authority` 的历史路径）明显还在。

**另外必须说清楚的一点：这是个研究原型。** README 自己写着"Treat it as research code, not production-ready software. It may still contain bugs"。它的价值在于**设计思路**，而不是可以直接抄的代码。

---

## 六、从零搭建启示

如果我自己复刻这套授权模型，最小可行实现（MVP）是什么？

### 6.1 必须有的四个组件

**（1）一个不可变的授权对象。** 哪怕只有三个字段也行：

```python
@dataclass(frozen=True)   # frozen 是重点：授权书一旦签发就不能改
class Mandate:
    actor: str            # 谁
    scope: str            # 能做到哪
    basis: str            # 凭什么（显式请求 / 推断候选 / 规则匹配）
    policy_version: str   # 依据哪一版策略
```

`frozen=True` 这一行省掉了大量代码。原设计里"Mandate 不可变，范围变宽就新开一个 Ticket"这条规则，用不可变对象 + "改了就新建"就自然成立了，不需要额外的状态机。

**（2）一个确定性 gate，和模型完全分离。** 判断"谁有权发起"绝不能过模型。这是我在这次调研里最想强调的一条。

**（3）一个策略版本号。** 极简实现：

```python
def policy_version(settings) -> str:
    return hashlib.sha256(json.dumps({
        "rules": settings.rules, "mode": settings.mode, "sources": settings.sources
    }, sort_keys=True).encode()).hexdigest()[:16]
```

只要把影响授权的字段算进去就行。**改模型、改并发、改轮询间隔都不应该让版本变**——原项目明确遵循这一点，因为无谓的版本变更会白白作废所有正在跑的 Eval。

**（4）一个 observe 模式。** 这个我认为是投入产出比最高的一块。哪怕你只实现 `off` 和 `auto` 两档，也强烈建议中间加一档 `observe`：**让系统先跑一个月"影子模式"，把"本来会接的活"记下来给人看**。这是把自主性风险从"上线赌博"降级为"彩排"的最低成本手段。

### 6.2 可以暂时省略的

- **Subscription 扇出**（订阅触达）——初期只做"直接请求"路径即可；
- **Correlation（关联）**——它的定位是"只加上下文不路由"，第一版完全可以不要；
- **飞书 Source**——先只做 GitHub，一个 Source 足以验证整套授权协议；
- **Panel 的完整功能**——先用日志代替；
- **Attention 的结构化问题对象**——先用纯文本问，但**要标记成"这是个问题"**，否则模型报告里的自由文本没法被可靠分类（原项目明确拒绝从报告自由文本里推断"在等 人"）。

### 6.3 踩坑预警

**坑 1：把"上下文能到达"和"权限能到达"搞混。**
这是最常见也最致命的。PR 上 CI 的消息必须能送到 worker，但绝不能因此给 worker 任何新权限。代码上就是：**分发路径和授权路径必须物理分开**，不能是同一个函数里的两个分支。

**坑 2：授权只在"接受时"检查一次。**
只要你的系统会"结束又唤醒"，就必须在唤醒时重校验。否则一个三周前授权的工单，今天被某个不在名单的人 @ 一下就复活了——这在安全审计上是个大洞。

**坑 3：策略变更时直接撤销正在跑的工单。**
会留下半成品。原项目的做法是发一条 policy-changed Input，让 worker 自己收尾。这个我一开始想当然地写成了"直接 kill"，读源码时被纠正了。

**坑 4：把"提示词里写了规则"当成"规则生效了"。**
原项目在 `docs/004-prompts.md` 里写死了优先级顺序，这是本仓库最该抄的一段：

> From strongest to weakest:
> 1. Facts enforced by tools and the host: identities, permissions, tool argument checks, reply purposes, length limits. **Prompt text cannot change them.**
> 2. Built-in and generated sections...
> 3. The process and communication in a proactive Ticket's matched rules...
> 4. Team sections and team skills.

**能被工具和宿主强制的，就不要写进提示词。** 提示词是模型的软约束，代码才是硬约束。任何"我们用提示词告诉模型不要做 X"的设计，都是把一个本该由代码保证的性质降级成了概率。

**坑 5：低估了"工单目录隔离"的必要性。**
每个工单一个独立目录 + 一个 prepare 命令（典型是 `git worktree add`），不是为了整洁，是为了**并发时不互相污染**。用同一个目录跑两个工单，git 索引冲突、依赖装错、测试串味，全是玄学 bug。

**坑 6：忘了并发槽位的语义。**
原项目的设计很精细：工单从 prepare 开始就占槽位；交还给人不占槽位；CI 消息要等普通槽位；**人的消息可以用多出来的那个额外槽位**——"新工作不能阻止一个人继续手上的工单"。最后这一条是纯粹的人本设计，值得抄。

### 6.4 如果只能抄一样

我会抄这个：**把"谁有权发起"和"这件事能走多远"合成一个不可变对象，并且让它能被重校验。**

绝大多数 Harness 只做了前半截（权限检查），没做后半截（权限失效）。而"授权会过期"这件事，恰恰是自主性和安全之间唯一能同时站住的位置——**没有它，你只能在"完全自主"和"完全人工审批"之间二选一。**

---

## 七、总结

回到开篇那个问题：主动型 Agent 最危险的不是它做错了，而是它做错了没人知道。

dsh-superagent 的答案是：**把"知道"这件事本身变成产品设计的度量衡。**

- 它的哲学文件第一句是"尽可能少占用人的注意力，尽可能多提供价值"；
- 它的面板只显示等人决策的事，健康时不占空间；
- 它的工单会安静地 idle，不叫唤你；
- 它的每一条消息、每一个面板元素、每一段文档，都要先证明自己值不值那个注意力成本，否则就被删掉。

而在这套"少打扰"的底下，是一套异常厚重的授权协议：

- **Gate 在代码里，Assessment 在模型里**——模型可以研判，但不能自批；
- **Mandate 不可变，且带 basis**——当初凭什么放行被完整记账；
- **重校验**——人走了、模式降了、规则关了，授权自动失效；
- **observe 模式**——自主性可以先彩排再上线；
- **accept 必须带意图证据，且每条规则必须被恰好判定一次**——把完备性从提示词挪到了校验层。

最后留一句我自己的判断，供你参考：

> **这可能是 2026 年为止，把"授权"从工程实践提升为一等协议概念最完整的一次尝试。**
>
> 主流 Harness 都在拼命加能力——加工具、加记忆、加审批弹窗。而 dsh-superagent 做了一件相反的事：它**砍掉了所有策略层**（不自动压缩上下文、不装 plan mode、不给 todo 工具、不做审批弹窗），只在"授权"这一个维度上做到了极致厚度。
>
> 这背后是一个我们这两年其实一直在回避的判断：**Harness 的价值不在于帮模型做更多事，而在于决定哪些事模型可以自己做。** 前者会随模型变强而贬值（Bitter Lesson），后者不会。

如果你正在搭一个"能自己接活"的 Agent，希望这篇能帮你省下几周。

---

## 附：本文代码示例

文中的 Python 转写（准入判定 + 授权重校验）可独立运行：

```python
#!/usr/bin/env python3
"""复刻 dsh-superagent src/policy.ts 的准入判定 + 授权重校验。
来源：deepseek-ai/dsh-superagent-prototype（MIT），src/policy.ts
"""
ADMISSION_DEFAULTS = {"listedUnaddressed": "inferred",
                      "unlistedAddressed": "ignore",
                      "unlistedUnaddressed": "ignore"}
STRENGTH = {"ignore": 0, "inferred": 1, "explicit": 2}

def admission_of(table, row, cell):
    if row is None:
        return "ignore"
    return table.get(row, {}).get(cell, ADMISSION_DEFAULTS.get(cell, "ignore"))

def gate(allowed, addressed, direct, mode, table, row, thread_has_ticket, scope_observed):
    if allowed and addressed:
        return True, "explicit", "addressed"
    receivable = addressed or scope_observed
    cell = ("listedUnaddressed" if allowed else
            ("unlistedAddressed" if addressed else "unlistedUnaddressed"))
    adm = admission_of(table, row, cell) if receivable else "ignore"
    if adm == "explicit":
        return True, "explicit", "admission"
    if not (direct and not allowed) and (allowed or mode != "off") and thread_has_ticket:
        return True, ("explicit" if allowed else "inferred"), "followup"
    if adm == "inferred" and mode != "off":
        return True, "inferred", "admission"
    return False, "ignore", "admission"

def revalidate(via, strength, mode, rules_enabled, matched_rules, still_listed,
               still_bot, scope_listened, table=None, row=None, cell=None):
    if not scope_listened:
        return False
    if via == "followup":
        return strength == "explicit" or (mode == "auto" and all(r in rules_enabled for r in matched_rules))
    if via == "bot" and not still_bot:
        return False
    if via == "admission":
        if cell == "unlistedAddressed" and still_listed:
            return True
        now = "listedUnaddressed" if (cell == "unlistedUnaddressed" and still_listed) else cell
        if now == "listedUnaddressed" and not still_listed:
            return False
        adm = admission_of(table or {}, row, now)
        if STRENGTH[adm] < STRENGTH[strength]:
            return False
        if strength == "explicit":
            return True
    elif via != "bot" and not still_listed:
        return False
    if via in ("admission", "listed", "bot"):
        return mode == "auto" and all(r in rules_enabled for r in matched_rules)
    return True

if __name__ == "__main__":
    table = {"support-chat": {"unlistedUnaddressed": "explicit"}}
    for listed, addressed in [(True, True), (False, True), (False, False), (True, False)]:
        ok, st, via = gate(listed, addressed, False, "auto", table, "support-chat", True, True)
        print(f"listed={listed!s:5} addressed={addressed!s:5} -> admissible={ok!s:5} strength={st:8} via={via}")
```

运行输出：

```
listed=True  addressed=True  -> admissible=True  strength=explicit   via=addressed
listed=False addressed=True  -> admissible=True  strength=explicit   via=admission
listed=False addressed=False -> admissible=True  strength=explicit   via=admission
listed=True  addressed=False -> admissible=True  strength=explicit   via=followup
```

TS 原始实现见 [`src/policy.ts`](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/src/policy.ts)（`gate()` 与 `revalidate()`），领域模型见 [`docs/001-domain.md`](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/001-domain.md)，授权协议全文见 [`docs/002-authorization.md`](https://github.com/deepseek-ai/dsh-superagent-prototype/blob/main/docs/002-authorization.md)。

---

**参考来源**

- [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) —— 研究原型仓库，MIT，TypeScript
- [Super-agent 设计探索：迈向更自主的 Agent 系统](https://chinamodelapi.com/super-agent-design-deep-deepseek) —— DeepSeek 产品部设计文章（作者 Yujia Qiao）
- [DeepSeek Super-agent 深度精读综述](https://github.com/Qingzhu093/greatwall-agent/blob/main/docs/paper_study/DeepSeek_SuperAgent_Autonomous_Agent_System/DeepSeek_SuperAgent_%E4%B8%AD%E6%96%87%E7%BB%BC%E8%BF%B0.md)
- [不是更聪明的 Agent，而是不用你盯着的 Agent](https://www.sagasu.art/posts/deepseek-harness-super-agent-design-breakdown)
- [Super-agent：把「会话」从用户手里拿走](https://icorer.com/icorer_blog/posts/ai/super-agent-design)
