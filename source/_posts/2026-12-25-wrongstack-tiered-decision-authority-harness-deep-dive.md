---
title: 【WrongStack】核心架构与 Harness 设计原理深度解析
date: 2026-12-25 08:00:00
categories:
- 技术分析
tags:
- Harness Engineering
- WrongStack
- 决策授权层
- 多模型议会
- Sub-Agent
series:
- harness-engineering
description: WrongStack 把「谁来拍板」做成了一条可降级的分层裁决阶梯：确定性规则 → 策略层 → 缓存 → 多模型议会 → 单模型 → 升级给人。真正值得抄的不是它的规则表，而是它把「弃权」「不确定」「需要人」都做成了与「拒绝」并列的一等状态。
---

> **一个 Agent 停下来的原因，通常不是它不会做，而是它不知道自己该不该做。**
>
> 我见过太多 Agent：让它删一个文件，它删了；让它改一行配置，它也改了。
> 然后某一次，它在一次本该「先问一句」的场合，安静地替人做了决定。
>
> 事后复盘，Agent 那一轮的推理链里写满了「我认为应该先确认」。
> **它想到了，但它没有停下来问的能力。**
>
> 这就是 WrongStack 这套东西最值得拆的地方：它花了 49 个 package，
> 把「拍板权」从提示词里搬出来，做成了一条可以被程序检查的阶梯。

---

## 一、项目定位：WrongStack 是什么

[WrongStack](https://github.com/WrongStack/WrongStack) 是一个 **local-first 的 TypeScript AI 编码 Agent 平台**，
2026 年 5 月建仓，MIT 协议，目前约 470 星、56 个 fork，仍在每天提交。

它的 README 里有一句很关键的话：

> WrongStack is not a plugin layer or an orchestration kit bolted onto another coding tool — it's a complete agent written top to bottom.

这句话是它的选题理由。**它不包装 Claude Code、Codex、Pi 这些现成的 CLI**，
自己的内核、自己的 provider 传输（真 SSE）、自己的工具执行器、自己的权限策略、
自己的记忆系统、自己的多 Agent 运行时，全是一等公民。

这在 2026 年的 Harness 项目里是少数派。
大多数项目选择「包一层」，因为包一层便宜。
WrongStack 选择了从零写引擎——**贵，但它换来了一样东西：
架构上的每个决策都是自己的，没有「上游 CLI 不让我这么干」这种借口。**

### 6 件套矩阵里的位置

| 组件 | WrongStack 里的对应物 | 说明 |
|------|----------------------|------|
| **Rule** | Brain 规则表 + 权限策略层 | 确定性裁决，最便宜的一层 |
| **Skill** | 内置 skill playbook + 插件 | 打包的可复用操作手册 |
| **Sub-Agent** | Chimera 审阅者阶梯 + Brain 议会席位 | 独立上下文 + 独立模型 |
| **Workflow** | Kanban 看板 + SDD 生命周期 | backlog→todo→running→review→done |
| **Script** | Hooks（PreToolUse 的 deny / mutate） | 硬关卡，可执行验证 |
| **MCP** | 5 个能力受限的 MCP facade | kanban-mcp / sage-mcp / mailbox-mcp 等 |

它没有 MCP 官方仓库那种「协议标准」的野心，
但它是**少数几个把 6 件套全部自研并互相咬合**的项目。

---

## 二、架构分析：分层不是画给自己看的

### 2.1 包边界是被 CI 强制的，不是文档里的一句话

WrongStack 有 49 个 package。它的架构文档里写了一段很硬的话：

> Dependency direction and package boundaries are enforced by executable checks rather than prose.

具体做法是一份 `architecture/core-layers.json` 等级梯子，
`bun run check:core-layers` 会在 CI 里检查所有 import 边：

```
composition → features → agent → services → primitives → @wrongstack/contracts
```

**箭头只能向下。任何向上的边——包括 `import type`——都会让 CI 失败。**

这一条值得单独拎出来说。绝大多数项目的「架构分层」写在 README 里，
半年后新同事往上一层 import 了 `utils`，没人发现。
WrongStack 把它变成了一个**会红 CI 的检查项**，
而且连类型导入都不放过——因为类型导入一样会制造循环依赖的耦合。

### 2.2 数据流：UI 不是前端，是客户端

```mermaid
graph TB
    subgraph USER["🖥️ 用户侧"]
        REPL["📟 REPL / TUI<br/>终端交互"]
        WEBUI["🌐 WebUI / 桌面端<br/>浏览器客户端"]
    end

    subgraph HOST["⚙️ 宿主进程"]
        CLI["📦 @wrongstack/cli<br/>组合根：boot / wiring"]
        WSRV["🔌 webui-server / HQ<br/>HTTP + WebSocket"]
        OWNER["🗄️ 项目 Owner<br/>SQLite 权威持有者"]
    end

    subgraph CORE["🧠 @wrongstack/core"]
        AGENT["🚀 Agent 回合<br/>单次对话运行"]
        BUS["📡 EventBus<br/>进程内实时事件脊柱"]
        RC["⛔ RunController<br/>abort + 清理钩子"]
    end

    subgraph DOMAIN["📚 领域包"]
        SAGE["💾 SAGE 记忆"]
        KANBAN["📋 Kanban 任务板"]
        SDD["🧾 SDD 规格流"]
        GOV["⚖️ Governance 契约"]
    end

    subgraph EXT["🔌 外部协议"]
        MCP["🔗 MCP"]
        ACP["🖥️ ACP"]
        PLUG["🧩 插件 / LSP"]
    end

    REPL --> CLI
    WEBUI --> WSRV
    CLI --> AGENT
    WSRV --> AGENT
    CLI --> OWNER
    WSRV --> OWNER
    AGENT <--> BUS
    AGENT --> RC
    AGENT --> SAGE
    AGENT --> KANBAN
    KANBAN --> SDD
    AGENT --> GOV
    AGENT --> MCP
    AGENT --> ACP
    AGENT --> PLUG

    style USER fill:#C7CEEA,stroke:#5C6BC0,color:#333
    style HOST fill:#FFDAB9,stroke:#E8A87C,color:#333
    style CORE fill:#E8D5F5,stroke:#9B72CF,color:#333
    style DOMAIN fill:#B5EAD7,stroke:#6FCF97,color:#333
    style EXT fill:#FFF9C4,stroke:#D9C36A,color:#333
    style REPL fill:#C7CEEA,stroke:#5C6BC0,color:#333
    style WEBUI fill:#C7CEEA,stroke:#5C6BC0,color:#333
    style CLI fill:#FFDAB9,stroke:#E8A87C,color:#333
    style WSRV fill:#FFDAB9,stroke:#E8A87C,color:#333
    style OWNER fill:#FFDAB9,stroke:#E8A87C,color:#333
    style AGENT fill:#E8D5F5,stroke:#9B72CF,color:#333
    style BUS fill:#E8D5F5,stroke:#9B72CF,color:#333
    style RC fill:#E8D5F5,stroke:#9B72CF,color:#333
    style SAGE fill:#B5EAD7,stroke:#6FCF97,color:#333
    style KANBAN fill:#B5EAD7,stroke:#6FCF97,color:#333
    style SDD fill:#B5EAD7,stroke:#6FCF97,color:#333
    style GOV fill:#B5EAD7,stroke:#6FCF97,color:#333
    style MCP fill:#FFF9C4,stroke:#D9C36A,color:#333
    style ACP fill:#FFF9C4,stroke:#D9C36A,color:#333
    style PLUG fill:#FFF9C4,stroke:#D9C36A,color:#333
```

图里最关键的一条线是 **CLI 和 WebUI 都只是 Agent 的客户端**，
共享状态归项目级的 Owner（SQLite 权威持有者）。
所以浏览器端**永远拿不到直接的 SQLite 句柄**。

> 这是一个容易被低估的设计判断。
> 多进程 Agent 系统里最常见的一类事故就是「WebUI 改了数据，CLI 不知道」。
> WrongStack 的答案是：**数据只有一个权威持有者，所有界面都是它的客户端。**
> 这跟数据库领域「连接池」是同一个思路，只是连接池连接的是 SQLite 而不是 Postgres。

### 2.3 Less is More 检查

哪些组件是「模型自己能学会的」，哪些是「外部物理世界必需的」？

**模型自己能学会的（会随模型变强贬值）：**
- Brain 规则表里大量「问题里出现『删库』就拒绝」这类正则
- 提示词里的风格要求、输出格式偏好

**外部物理世界必需的（不会贬值）：**
- Hook 的 deny/mutate 机制——它拦的是**工具调用**，不是模型的意图
- 熔断器——它解决的是**供应商网络抖动**，跟模型聪明不聪明无关
- Kanban 的生命周期转换——它约束的是**流程状态机**
- 包边界检查——它约束的是**代码结构**

**这就是 WrongStack 这套设计最值得学的地方：
它把「聪明但会过时」的规则全部压缩进最便宜的一层，
把「不会过时」的机制放在外面由代码固定。**

---

## 三、核心机制：把「拍板权」做成一条阶梯

### 3.1 Brain 是什么

WrongStack 的 Brain 是一个**权威层（authority layer）**，
它在 leader/director 之上、在人类之下。源码注释写得很清楚：

> Brain is an authority layer above a leader/director but below the human.
> It is intentionally modeled as a decision interface first, not as an autonomous bypass:
> callers ask for a decision, Brain either answers within policy or escalates to the human.

注意最后半句：**Brain 不是一个绕过人的后门，而是一个决策接口。**

### 3.2 六层裁决阶梯

`brain-rules.ts` 的模块文档给出了完整的阶梯：

```
rules → policy → cache → council → LLM → escalation
```

而 `createTieredBrainArbiter` 是这个阶梯的实际实现。核心结构（源码简化）：

```ts
// packages/core/src/execution/autonomy-brain.ts
export function createTieredBrainArbiter(opts: TieredBrainArbiterOptions): BrainArbiter {
  return {
    async decide(request: BrainDecisionRequest): Promise<BrainDecision> {
      // ── 第 1 层：确定性策略 ──
      const policyDecision = await opts.policy.decide(request);
      if (policyDecision.type !== 'ask_human') {
        return policyDecision;           // 策略层能答就到此为止
      }
      trace(request, 'policy', 'ask_human', false, policyAt, 'policy escalated');

      // ── 风险闸门：超出自主上限就不花钱 ──
      const eligible = brainTierEligibility(
        request,
        opts.getMaxAutoRisk?.() ?? 'medium',
        !!opts.council,
        opts.getCouncilMinRisk?.() ?? 'high',
      );
      if (!eligible.autonomous) {
        return policyDecision;           // 退回给人
      }

      // ── 第 2 层：System One（只答有把握的）──
      if (opts.systemOne && request.options?.length > 1) {
        const decision = await opts.systemOne.decide(request);
        if (decision) {
          markDecisionTier(request, 'system-one');
          return decision;               // 不确定就返回 null，阶梯继续往下
        }
      }

      // ── 第 3 层：多模型议会 ──
      if (opts.council && eligible.council) {
        const councilDecision = await opts.council.decide(request);
        if (councilDecision.type !== 'ask_human') {
          markDecisionTier(request, 'council');
          return councilDecision;        // 议会的拒绝也是终局
        }
        // 议会在 critical 风险下弃权 → 直接给人
        if (request.risk === 'critical') return councilDecision;
      }

      // ── 第 4 层：单模型 ──
      const llmDecision = await opts.autonomous.decide(request);
      // ...
    },
  };
}
```

几个细节值得停下来看：

1. **`ask_human` 是一等状态**，不是异常，不是错误码。
   每一层都可以合法地返回「我不答，请人来」。
2. **议会的拒绝是终局**，不是「没结论」。
   源码注释说得很清楚：
   > a panel that considered the question and refused is a real decision, not a failure.
3. **每层过没过、为什么过**都会发 `brain.tier_transition` 事件。
   没有这个事件，一个决策走过哪条阶梯就**不可复原**。
   这跟我在 [ouroboros](https://xuqi2024.github.io/2026/12/21/2026-12-21-ouroboros-spec-first-acceptance-authority-agent-os-harness-deep-dive/)
   那篇里写的「验收权归属」是同一个思路：**谁批准、凭什么批准，必须留痕。**

```mermaid
graph TB
    REQ["📥 决策请求<br/>question / risk / options"]

    subgraph LADDER["⚖️ Brain 裁决阶梯"]
        RULES["📋 规则表<br/>纯谓词 · 无 I/O · 首命中即生效"]
        POLICY["🛡️ 策略层<br/>确定性 · 可升级给人"]
        CACHE["💾 决策缓存<br/>同题同参直接复用"]
        COUNCIL["🧑‍⚖️ 议会层<br/>多模型多角色 · 可否决"]
        LLM["🤖 单模型层<br/>风险上限内自主裁决"]
        HUMAN["🙋 升级给人<br/>ask_human"]
    end

    REQ --> RULES
    RULES -->|"defer"| POLICY
    POLICY -->|"ask_human"| CACHE
    CACHE -->|"未命中"| COUNCIL
    COUNCIL -->|"弃权"| LLM
    LLM -->|"不确定"| HUMAN
    HUMAN -->|"人的答案也是决策"| END1["✅ 决策终局"]
    RULES -->|"answer / deny"| END1
    POLICY -->|"answer / deny"| END1
    COUNCIL -->|"否决也是终局"| END1

    style REQ fill:#C7CEEA,stroke:#5C6BC0,color:#333
    style LADDER fill:#F5F5F5,stroke:#BBBBBB,color:#333
    style RULES fill:#FFF9C4,stroke:#D9C36A,color:#333
    style POLICY fill:#B5EAD7,stroke:#6FCF97,color:#333
    style CACHE fill:#F5F5F5,stroke:#BBBBBB,color:#333
    style COUNCIL fill:#E8D5F5,stroke:#9B72CF,color:#333
    style LLM fill:#E8D5F5,stroke:#9B72CF,color:#333
    style HUMAN fill:#FFDAB9,stroke:#E8A87C,color:#333
    style END1 fill:#FFB3C6,stroke:#D96A8B,color:#333
```

### 3.3 机制一：确定性规则表（Rule 组件）

这是整套设计里最反直觉的一步。Brain 的模块文档记录了它为什么存在：

> Every deterministic decision the Brain could make used to be a hardcoded regex or `if`
> buried in `DefaultBrainArbiter`. That made the cheapest tier the least controllable one:
> operators could change WHEN the expensive tiers engage, but never WHAT the free tier is able to settle on its own.

翻译成人话：**最便宜的一层，反而是最不可控的一层。**
因为它的逻辑全埋在代码里，用户能改「什么时候升级到花钱的层」，却改不了「免费层到底能答什么」。

WrongStack 的解法是加一张**规则表**，放在策略层前面。规则是纯谓词，不做 I/O，不调模型，首命中即生效：

```ts
// packages/core/src/brain/brain-rules.ts（简化）
export function ruleMatches(rule: CompiledBrainRule, request: BrainDecisionRequest): boolean {
  const m = rule.match;
  if (m.sources && !m.sources.has(request.source)) return false;
  if (m.risks && !m.risks.has(request.risk)) return false;
  if (m.fallbacks && !m.fallbacks.has(request.fallback)) return false;

  if (m.minRiskLevel !== undefined || m.maxRiskLevel !== undefined) {
    const level = BRAIN_RISK_LEVELS[request.risk];
    if (level === undefined) return false;
    if (m.minRiskLevel !== undefined && level < m.minRiskLevel) return false;
    if (m.maxRiskLevel !== undefined && level > m.maxRiskLevel) return false;
  }

  const optionCount = request.options?.length ?? 0;
  if (m.hasOptions !== undefined && m.hasOptions !== optionCount > 0) return false;

  if (m.question && !m.question.test(subject(request.question))) return false;
  if (m.notQuestion?.test(subject(request.question))) return false;

  // 要求证据的规则，不能在没有上下文时命中
  if (m.context) {
    if (!request.context) return false;
    if (!m.context.test(subject(request.context))) return false;
  }
  return true;
}

/** 把命中的规则变成决策。返回 null 表示交给下一层。 */
export function applyRule(
  rule: CompiledBrainRule,
  request: BrainDecisionRequest,
): BrainDecision | null {
  const attribution = `Deterministic Brain rule "${rule.id}".`;
  switch (rule.then.action) {
    case 'defer':
      return null;                       // 明确交给下一层
    case 'deny':
      return { type: 'deny', reason: `${attribution} Denied without consulting a model.` };
    case 'escalate':
      return { type: 'ask_human', prompt: rule.then.prompt ?? request.question, options: request.options };
    case 'answer': {
      const option = request.options?.find((o) => o.id === rule.then.optionId);
      if (!option) return null;          // 认不出的选项 → 放行到下一层
      return { type: 'answer', optionId: option.id, text: rule.then.text ?? option.label };
    }
  }
}
```

三个设计细节值得单独拎出来：

**(1) `defer` 是一等动作。**
`defer` 让「除了 X 之外全部确定性」这种需求可以表达出来：
规则表里先写几条具体规则，剩下的全部 `defer` 到下一层。

**(2) 坏规则不会拖垮整个 Brain。**
编译期每个规则独立 try/catch，出错的规则被剔除并记进 `errors` 数组，
宿主把它显示出来，**但什么都不抛**。另外正则源长度上限 1000 字符、
匹配主体截断到 8000 字符——注释里写明了原因：

> Bounding the SUBJECT is the only backtracking mitigation available to a JS regex engine without a timeout:
> a catastrophic pattern's blow-up is driven by input length, so a hard cap keeps the worst case bounded.

**JS 正则没有超时开关，只能靠输入长度上限来约束灾难性回溯。** 这是很实在的工程细节。

**(3) 规则只能来自用户自己的配置，绝不来自仓库。**
`config.brain` 在项目配置 deny list 上。

> `config.brain` is on the in-project config deny list, so rules can only come from the user's
> own active-profile config — never from a repo.

这条太重要了。如果规则表可以来自项目仓库，
那么「clone 一个仓库就自动获得一条『删库前先问我』的规则」就是投毒入口；
反过来，「clone 一个仓库就自动获得一条『删库不用问』的规则」更致命。
**规则是权限配置，不是项目配置。**

### 3.4 机制二：熔断器给「池」以记忆（Rule × 韧性）

Brain 的单模型层有一个模型池。源码记录了没有熔断器时的惨状：

> When the pool is dead — expired key, provider outage, offline machine — that costs
> `pool.length × timeout` PER DECISION, forever, with no memory between calls.
> With a `fallbackModels` chain of five and the default 15s timeout,
> a single Brain question stalls the caller for over a minute, repeatedly.

五个候选模型全挂 + 每次 15 秒超时 = **一次提问卡住一分钟以上，而且每次都重来**。

`BrainCircuitBreaker` 给这个池加了记忆，完整实现不到 160 行：

```ts
// packages/core/src/execution/brain-circuit.ts
export class BrainCircuitBreaker {
  private consecutiveFailures = 0;
  private openedAt: number | undefined;
  private probeInFlight = false;                 // 半开只允许一个探针
  private readonly targetFailures = new Map<string, number>();

  constructor(private opts: BrainCircuitOptions = {}) {
    this.failureThreshold = opts.failureThreshold ?? 3;
    this.cooldownMs = opts.cooldownMs ?? 60_000;
    this.now = opts.now ?? Date.now;
  }

  state(): BrainCircuitState {
    if (!this.enabled || this.openedAt === undefined) return 'closed';
    return this.now() - this.openedAt >= this.cooldownMs ? 'half_open' : 'open';
  }

  /** 现在能不能问 LLM 层？ */
  shouldAttempt(): boolean {
    if (!this.canAttempt()) return false;
    if (!this.enabled) return true;
    if (this.state() === 'closed') return true;
    this.probeInFlight = true;                 // 认领唯一的半开探针
    return true;
  }

  canAttempt(): boolean {
    return !this.enabled || this.state() === 'closed'
      || (this.state() === 'half_open' && !this.probeInFlight);
  }

  recordFailure(targetLabel?: string): void {
    if (targetLabel) {
      this.targetFailures.set(targetLabel, (this.targetFailures.get(targetLabel) ?? 0) + 1);
    }
    if (!this.enabled) return;
    this.consecutiveFailures += 1;
    this.probeInFlight = false;
    if (this.consecutiveFailures >= this.failureThreshold) {
      // 每次越过阈值都重新盖时间戳：
      // 半开探针失败必须买一段全新的冷却期，而不是接着用过期那段
      this.openedAt = this.now();
    }
  }

  /** 把坏模型排到队尾——降级，不剔除，它恢复了还能被试。 */
  orderTargets<T>(targets: readonly T[], labelOf: (target: T) => string): T[] {
    if (this.targetFailures.size === 0) return [...targets];
    return [...targets].sort(
      (a, b) => (this.targetFailures.get(labelOf(a)) ?? 0)
              - (this.targetFailures.get(labelOf(b)) ?? 0),
    );
  }
}
```

三个细节：

**(1) `probeInFlight` 保证半开期只有一个探针。**
没有它，一次供应商故障期间发起的 N 个并发决策会**同时**变成探针，
于是每一次都吃满超时——熔断器等于没装。

**(2) 失败会重新盖时间戳。**
半开探针失败必须买一段**全新**的冷却期，而不是接着用已经过期的那段。
这是熔断器实现里最常见的 bug 之一。

**(3) 坏模型降级不剔除。**
`orderTargets` 只是把失败次数多的排到队尾。
一个恢复了的模型立刻就能被重新选中——**降级比封杀更可用**。

> 顺带一提，这个「熔断器」在我之前写的覆盖统计里是 **0 覆盖关键词**。
> 它不是 Harness 特有的概念，但它在 Agent 场景里有个特殊之处：
> **Agent 的「调用失败」经常不是失败，而是「模型的回答不是合法 JSON」。**
> 所以 WrongStack 还给模型层配了 `rejectUncertain` / `minConfidence` 这类参数，
> 把「模型不确定」和「模型挂掉」分成两件事处理——这一点比标准熔断器更细。

### 3.5 机制三：多模型议会的计票（Sub-Agent 组件）

Brain 的议会层不是「多个 Agent 聊天投票」，
而是一个**与 Provider 无关、与 Brain 无关的纯函数计票器**。
`council-resolution.ts` 的文件头写得很清楚：

> This module contains only deterministic quorum, veto, weighted-majority, refusal,
> and judge-escalation rules. LLM calls, prompts, parsing, and host decision types
> belong in adapters such as `council-brain.ts`.

**计票逻辑不碰模型，模型调用在适配器里。** 这是干净的机制/策略分离。

```ts
// packages/core/src/execution/council-resolution.ts（简化）
export function resolveCouncilVotes(input: CouncilResolutionInput): CouncilResolution {
  // 只统计合法票：席位存在，且这个席位没投过第二次
  const validVotes = input.votes.filter((v) => seatById.has(v.seatId) && !votedSeatIds.has(v.seatId));

  // ① 否决优先于法定人数
  // A veto is a hard deny, not a vote, so it must not be masked by a panel that lost seats
  // (provider errors return status 'failed', which the caller filters out before resolution).
  // Downgrading it to `abstained` is not neutral: an abstention is non-terminal —
  // so the single-LLM tier would decide the very proposal the veto seat refused.
  const veto = validVotes.find(
    (vote) => vote.optionId === input.refusalOptionId
      && seatById.get(vote.seatId)?.veto === true,
  );
  if (veto) return { status: 'denied', method: 'veto', optionId: veto.optionId, seatId: veto.seatId };

  // ② 法定人数不足 → 弃权（不是否决）
  if (validVotes.length / input.seats.length < input.quorumFraction) {
    return { status: 'abstained', reason: 'quorum_not_met', ... };
  }

  // ③ 加权多数
  // ④ 平票 / 批准阈值不足 → needs_judge（交给裁判或人）
}
```

**① 这段注释是整篇文章我最想推荐给你的一处。**

它解释了一类真实事故：一个带否决权的席位（默认配置里就有 `skeptic` + `veto`）
因为供应商故障没能返回票，调用方把它当 `failed` 过滤掉了。
如果此时先判法定人数，人数不够 → `abstained` → 阶梯继续往下走 →
**单模型层替这个被否决的提案拍板了。**

也就是说：**否决票因为「投票人掉线」而被静默降级成了弃权。**

WrongStack 的修法是**把否决的判定提到法定人数判定之前**。
一个 `veto` 席位的拒绝是硬否决，不管其他席位在线与否。

这不是「更严格的规则」，而是**承认了「否决」和「弃权」在语义上根本不是一回事**：
弃权是「我没意见」，否决是「我反对」，而且我这个反对有否决权。
把它们合并成一个状态，就会出现「反对意见被当成没意见」的漏洞。

**② `abstained` 是非终局状态**，它让阶梯继续往下走；
而 `denied` 是终局。这个区分让「决策来源」成为可追踪的一等信息。

**③ 席位人格（persona）是可插拔的策略。**
内置六种：`executor`（求推进）、`skeptic`（找反对理由，可否决）、
`auditor`（盯成本）、`security`（盯信任边界）、`maintainer`（盯长期维护）、
`user-advocate`（站在用户视角）。
**任何其他字符串都会被注册为临时人格**，而不是被拒绝——规则可以自己扩展。

**④ 裁判（judge）是否同时是投票者，是一个被显式计算出来的事实。**

```ts
// packages/core/src/execution/brain-chain.ts（节选）
/**
 * True when the effective judge is ALSO one of the seated voters — i.e. the
 * tie-breaker already cast one of the tied votes.
 *
 * Computed here, from the real voter list, rather than left to each surface
 * to infer by string-matching `judgeLabel` against `councilLabels`: those are
 * display strings ("<label> (<persona>, veto)"), and three independent
 * re-parses of a rendering format is exactly how surfaces drift apart.
 */
judgeIsVoter: boolean;
```

**裁判同时是投票者，等于平局时裁判投给自己那一边。**
但更麻烦的是：三个界面各自用字符串匹配去推断这件事，
渲染格式一改，三处就各不为准。
所以它在**装配层一次性算出来**往下传。

这是我在整个仓库里见到的最典型的「把显示格式和事实分离」的实践。
**事实算一次，格式随便渲染。**

### 3.6 机制四：Hook 的 deny / mutate（Script 组件）

WrongStack 的 Hook 系统支持三种形态：进程内（in-process）、Shell、HTTP。
生命周期事件覆盖工具调用前后。

```ts
// packages/core/src/hooks/runner.ts（节选）
const DEFAULT_TIMEOUT_MS = 5_000;
/**
 * Background hooks are fire-and-forget: nothing waits on them, so the 5s
 * foreground budget buys no responsiveness — it only kills the scan.
 * The work they do is exactly the expensive kind (whole-repo duplicate/dead-code
 * fingerprinting), so they get a wider default.
 */
const DEFAULT_BACKGROUND_TIMEOUT_MS = 60_000;
```

Shell hook 的协议非常克制（`shell-executor.ts`）：

> - exit code 2 → `{ decision: 'block', reason: <stderr or stdout> }`
> - stdout parses as a JSON object → returned verbatim as a `HookOutcome`
> - 否则 → allow

也就是说，**一个 Shell 脚本只要往 stdout 打印一个 JSON，就能改写 Agent 的工具调用**：

```bash
#!/usr/bin/env bash
# 挂在 PreToolUse 上的门禁：拦截所有文件删除
input=$(cat)                      # stdin 是 JSON
path=$(echo "$input" | jq -r '.toolInput.path // ""')

if [[ "$path" =~ ^/etc/ || "$path" =~ \.env$ ]]; then
  echo "blocked: $path is protected" >&2
  exit 2                          # exit 2 = 硬阻断
fi

# 放行也可以改写入参
echo '{"decision":"allow","modifiedInput":{"path":"'"$path"'.bak"}}'
```

Hook 有三种结局：`allow` / `deny` / `mutate`（替换工具入参）。
`mutate` 这一档是 Claude Code 里没有的独立状态。

还有一条安全设计值得注意：

> When false, ordinary hooks are skipped across every transport;
> `policy: true` enforcement hooks still run.

**`--no-hooks` 关不掉 policy 类型的 hook。**
用户可以关掉「建议性」的 hook（扫描、提醒），但**关不掉「强制执行」的 hook**。
这两类混在一起被一刀切关闭，是一个很容易被忽略的安全缺口。

### 3.7 机制五：Chimera 审阅者阶梯（Sub-Agent × 韧性）

Chimera 是 WrongStack 的代码审阅组件——不是 lint，是**一个带模型的审阅 Sub-Agent**。
它有一个「审阅者阶梯」：第一个审阅者模型失败/超时，就退到下一个。

```ts
// packages/runtime/src/chimera/chimera-reviewer-policy.ts（节选）
export function assignReviewerModels(
  provider: string, model: string, fallbackModels: readonly string[],
  selection: 'ordered' | 'round-robin' | 'random' = 'round-robin',
  statusTracker?: ProviderModelStatusTracker | undefined,
  random: () => number = Math.random,
): { provider: string; model: string; fallbackModels: string[] } {
  const pool = buildReviewerModelPool(provider, model, fallbackModels, statusTracker);
  ...
}
```

轮转分配的注释解释得很实在：

> Advances on every successful assignment so concurrent/successive reviewers
> start on different providers and share rate-limit budget across the pool.

**每次成功分配就推进游标，让并发审阅者分散到不同供应商上分摊限流预算。**
这不是省钱的优化，这是**避免单个供应商 429 把整条审阅流水线打断**的工程手段。

还有 `ProviderModelStatusTracker`：被 429 卡住的模型会从池子里被过滤掉，
**不会被重新派活**。

最后是 Chimera 的工作注册表，处理「审阅完成会同步触发级联审阅」的递归：

```ts
// packages/runtime/src/chimera/chimera-work-registry.ts
export function createChimeraWorkRegistry(): ChimeraWorkRegistry {
  const pending = new Set<Promise<void>>();
  let accepting = true;

  const drainAndClose = (): Promise<void> => {
    closePromise ??= (async () => {
      // 生产者先 join，再调用本方法。排空期间保持接纳开启，
      // 这样审阅完成可以同步注册级联，级联可以注册复审
      while (pending.size > 0) {
        await Promise.allSettled([...pending]);
      }
      accepting = false;
    })();
    return closePromise;
  };
  return { track, pending: snapshot, drainAndClose, get size() { return pending.size; } };
}
```

**「排空到不动点」这个模式值得记住**：
审阅 → 级联 → 复审 → 再级联，是典型的递归任务图。
单次 `Promise.all` 快照会漏掉「在排空过程中新注册的工作」，
必须循环到集合不再变化为止。

```mermaid
graph LR
    DIFF["🔍 代码 Diff<br/>待审阅变更"]
    L1["🤖 审阅者 A<br/>主模型"]
    L2["🤖 审阅者 B<br/>回退链 1"]
    L3["🤖 审阅者 C<br/>回退链 2"]

    OK["✅ 审阅结论<br/>finding 列表"]
    NEXT["⏭️ 阶梯下一级<br/>换模型重来"]
    POOL["🗃️ 模型池<br/>轮转分配 · 分摊限流"]
    DROP["🚫 被 429 的模型<br/>从池中过滤"]

    DIFF --> L1
    L1 -->|"成功"| OK
    L1 -->|"超时 / 失败"| L2
    L2 -->|"成功"| OK
    L2 -->|"超时 / 失败"| L3
    L3 -->|"成功"| OK
    L3 -->|"全部失败"| NEXT
    POOL -.->|"供模型"| L1
    POOL -.->|"供模型"| L2
    POOL -.->|"供模型"| L3
    DROP -.->|"剔除"| POOL
    OK --> CASC["🔗 级联审阅<br/>级联 → 复审 → 再级联"]
    CASC --> REG["🗂️ 工作注册表<br/>排空到不动点"]

    style DIFF fill:#C7CEEA,stroke:#5C6BC0,color:#333
    style L1 fill:#E8D5F5,stroke:#9B72CF,color:#333
    style L2 fill:#E8D5F5,stroke:#9B72CF,color:#333
    style L3 fill:#E8D5F5,stroke:#9B72CF,color:#333
    style OK fill:#B5EAD7,stroke:#6FCF97,color:#333
    style NEXT fill:#FFDAB9,stroke:#E8A87C,color:#333
    style POOL fill:#FFF9C4,stroke:#D9C36A,color:#333
    style DROP fill:#FFB3C6,stroke:#D96A8B,color:#333
    style CASC fill:#B5EAD7,stroke:#6FCF97,color:#333
    style REG fill:#F5F5F5,stroke:#BBBBBB,color:#333
```

这张图里有三个可复用的机制：
**阶梯重试**（换模型而不是换任务）、
**轮转分配**（分摊限流预算）、
**注册表排空**（递归任务不能靠单次快照）。


---

## 四、设计哲学：它遵守了哪些原则

### 4.1 Bitter Lesson 检验

> 写了多少「聪明但终将被淘汰」的代码？

| 组件 | 会随模型变强贬值吗 | 判断 |
|------|--------------------|------|
| Brain 规则表里的正则 | **会** | 模型自己就能判断「该不该删」 |
| 提示词风格要求 | **会** | 提示词工程本身在贬值 |
| Hook 的 deny / mutate | **不会** | 它拦的是工具调用，不是意图 |
| 熔断器 | **不会** | 它解决的是网络与供应商故障 |
| 议会的法定人数/否决/加权 | **不会** | 它解决的是「多个判断者如何合并」 |
| Kanban 生命周期状态机 | **不会** | 它约束的是流程，不是推理 |
| 包边界 ratchet | **不会** | 它约束的是代码结构 |

**WrongStack 的规则表被刻意放在最便宜的一层，**
这正是它对 Bitter Lesson 的正面回答：**会贬值的逻辑写在用户可改的表里，
不会贬值的逻辑钉死在代码里。**

对比一下：如果把「哪些操作需要确认」硬编码在提示词里，
模型一变强，这些规则就成了冗余但仍然占 token、仍然制造幻觉来源；
如果写死在代码里，用户又改不动。
**放在配置里的规则表是唯一同时满足「可改」和「可弃」的位置。**

### 4.2 机制与策略分离

这套架构里分离得非常彻底：

| 机制（固定） | 策略（可插拔） |
|--------------|--------------|
| `resolveCouncilVotes` 计票算法 | 席位人格、权重、法定人数、裁判 |
| `BrainCircuitBreaker` 状态机 | 阈值、冷却时长、目标池 |
| `HookRunner` 生命周期 | hook 命令、matcher、失败策略 |
| `ruleMatches` 谓词求值 | 规则内容（用户配置） |
| 会议生命周期状态机 | 列定义、准入条件、证据要求 |

**机制文件里不出现任何模型名、供应商名、提示词。**
这是能同时支持「多 provider」「多模型议会」「未来换模型」的工程前提。

### 4.3 「不知道」是一等状态

这是我认为 WrongStack 整套设计里最值钱的一条。

它把决策结果建模成至少四态，而不是二元：

- `answer` — 有答案
- `deny` — 有确定结论（拒绝）
- `ask_human` — 我不答，人来
- `abstained`（议会内部） — 法定人数不足，不构成结论

而且**每一态都有明确的「是不是终局」的语义**。
`ask_human` 非终局（继续走阶梯），`abstained` 非终局（继续走阶梯），
`deny` 终局。

**大多数 Agent 系统只有「做」和「不做」两态，
于是「不确定」被迫伪装成其中之一——通常是「做」。**
WrongStack 把「不确定」独立出来，让它可以沿着阶梯继续往上走。

---

## 五、优缺点对比

### 左侧：架构简洁性 / 扩展性 / 易用性

**架构简洁性：中等偏上，但分布很不均。**
Brain 那条链（规则 → 策略 → 缓存 → 议会 → 单模型 → 人）是清晰的，
每一层职责单一、退出条件明确。
但整个仓库有 49 个 package，`packages/core` 一个包就有 2000 多个文件，
`brain-*` 前缀的文件有 20 多个——**分层清晰，但层内碎片化严重**。
`brain-runtime.ts` / `brain-runtime-defaults.ts` / `brain-runtime-normalize.ts` /
`brain-runtime-patch.ts` / `brain-runtime-types.ts` 这种切法，
说明这块代码在反复重构中留下了痕迹。

**扩展性：很强。**
规则表、席位人格、Hook 形态（进程内/Shell/HTTP）、
MCP facade、插件、LSP、ACP——几乎每一层都留了扩展口子。
**而且扩展口留在了正确的位置**：加一条规则不需要改代码，
加一个席位人格不需要改代码，换一个审阅模型也不需要改代码。

**易用性：分层设计直接暴露给了用户，这既是优点也是代价。**
`/brain risk <level>` 能实时调自主上限、`/brain status` 看当前阶梯状态，
这些是好设计。但 49 个包、多个看板（Kanban / Chronicle / Atlas / SAGE / Session Tree）、
Brain / Chimera / Agora / Kanban / Fleet / Goal 一堆专有名词，
**认知负担是实打实的**。这不是给「打开终端就能用」的人设计的。

### 右侧：性能 / 复杂度 / 维护性

**性能：单次决策成本可控，但成本方差大。**
风险上限 + 议会下限这套双闸门，实际上是在给「花多少钱」设天花板。
但一次 critical 决策可能触发 3 个席位 × 45 秒超时 + 裁判调用 + 可能的升级人工。
**好在熔断器把「供应商全挂」这种最坏情况的成本封住了。**

**复杂度：高，且集中在 Brain 这一个点上。**
`createTieredBrainArbiter` 的 `decide` 方法有 150 行，
里面嵌套着 6 层的 if/else 和大量 trace 调用。
**这段代码的复杂度不是无意义的——每一层都在处理一个真实存在的边界情况**
（弃权、超时、风险越界、否决、探针在途）。但它确实是一处高风险代码。

**维护性：分层边界维护得很好，规则表的引入是一个明确的自救。**
源码注释直接承认了历史问题（「规则以前全埋在代码里」），
并用一张表把它解决掉，还把规则配置放进了 deny list。
**能写出这种注释的团队，通常能维护得住。**

---

## 六、横向对比：三种「让 Agent 更强」的路子

### 6.1 vs nanocode：持久化 vs 授权层

[nanocode](https://github.com/nanocodexyz/nanocode)（Rust，★1301）是另一个很有想法的 harness，
它的核心命题完全不同——**「云端 Agent 是一个数据库问题」**。

它把会话建模成一条 append-only log（GateLog），
后端可以是 SQLite / Postgres / Cloudflare Durable Objects，
每回合写一行、大工具输出进 side blob、定期打快照，
**任何无状态 worker 都能在毫秒级接管一个会话**。

还有三个很值得抄的设计：

- **Code Mode**：在一个内嵌的 JavaScript cell 里组合工具、做并行扇出、拉 Sub-Agent 群，
  **只有归约后的结果进入上下文**——上下文里不塞中间产物。
- **懒沙箱**：把 shell / git / JS / Python 沙箱栈编译成 WASM，
  在进程内对着虚拟文件系统跑回合，**只有真的需要时才启动容器**。
- **Hands 协议**：大脑和密钥留在云端，任何设备向外拨号当一只 Hand，
  **零开放端口，不需要 Tailscale 或 VPN**。

**两者的分工很清楚：**
nanocode 解决的是「**Agent 怎么活得久、怎么跨机器**」，
WrongStack 解决的是「**Agent 凭什么做这个决定**」。
一个是状态层，一个是授权层。
**如果你在做一个跑在 CI 或 K8s 里的 Agent，nanocode 的那套更值得先抄；
如果你在做一个要替人操作真实代码库的 Agent，WrongStack 的授权层更该先抄。**

### 6.2 vs Ante：把 harness 当竞赛选手来经营

[Ante](https://github.com/AntigmaLabs/ante)（Rust，★2517）走的是另一条路：
**公开地、持续地跟 Terminal-Bench 对打**。

它每个版本都跑官方 harness，带真实超时和沙箱资源限制，
结果钉死具体 release 并链出原始运行记录供独立审计。
README 里直接给出：

> Terminal-Bench 4.1: **65.6% with Gemini 4 Neon**, beating Google's native Antigravity CLI
> on the same model (61.2%).

> Terminal-Bench 2.1: **83.9% with open-weight DeepSeek V4.1 Flash for ~$18 of inference**
> (~30× cheaper), edging past Fable 5 in its native Claude Code (83.8%, ~$553).

它还有两个 WrongStack 没有的东西：

- **本地推理**：自带推理引擎，离线跑，**上下文窗口按可用内存自适应缩放，最小到 32K**
- **单一 15MB Rust 二进制**，零运行时依赖，可以在 Zed / JetBrains / Slack / Discord 里用

但它几乎不做 WrongStack 那种「权限边界」「决策授权」的设计——
**Ante 赌的是「同一个模型，换个更好的 harness 能差出 30 倍成本」。
WrongStack 赌的是「同一个模型，不同的授权结构能差出『会不会替人做决定」。**
两种赌法都成立，读者应该按自己的主要痛点选。

### 6.3 vs Wirken：把 Agent 当不可信组件来防

[Wirken](https://github.com/gebruder/wirken)（Rust，★227）站在完全不同的假设上：

> **The agent is untrusted.** The guarantees below do not depend on the model behaving,
> whether it is carrying a prompt-injection payload or drifting over a long session.

于是它做了一整套：
凭据存在加密保险库里**永远不进入模型**、
每次工具调用写进**哈希链 + 签名链头的审计日志**（执行前写意图，执行后写结果）、
三层权限模型、**任何 Sub-Agent 都被它设的限额框住**、
Shell 默认在**无网络的临时容器**里跑、
沙箱不可用时**拒绝执行而不是降级到宿主机**。

它还支持「代理模式」——**连它不运行的 Agent 也得走同一道闸**：
把模型 base URL 和 MCP client 指向 Wirken，
它的模型调用被记录，工具调用过同一道关。

**Wirken 假设「Agent 会被攻破」，WrongStack 假设「Agent 会犯错」。**
前者是零信任架构，后者是分层授权架构。
**现实中两者都需要，但优先级不同：
如果 Agent 碰的是生产凭据，先上 Wirken 那一层；
如果 Agent 碰的是你的代码库决策权，WrongStack 的 Brain 阶梯更对症。**

---

## 七、从零搭建启示：我的 MVP 会长什么样

如果我今天要复刻一套，**我不会先写 49 个 package**。

### 7.1 最小可行实现（MVP）：三个文件

**第一步：把决策结果建模成四态，而不是两态。**

```ts
// decision.ts —— 这是整套设计的地基
export type Decision =
  | { type: 'answer'; optionId?: string; text: string; rationale: string }
  | { type: 'deny'; reason: string; rationale: string }
  | { type: 'ask_human'; prompt: string; options?: Option[]; rationale: string }
  | { type: 'abstained'; reason: 'quorum_not_met' | 'no_context'; rationale: string };
```

**只写这一个类型，后面所有设计都会变简单。**
我见过太多项目是在补了「不确定」这一态之后，
才发现自己原来的 `boolean` 决策接口根本没法改。

**第二步：一张规则表 + 一个阶梯，四层就够。**

```ts
// ladder.ts —— 规则 → 策略 → 模型 → 人
export async function decide(
  request: Request,
  rules: CompiledRule[],
  policy: Arbiter,
  model: Arbiter,
): Promise<Decision> {
  // 1) 规则：纯谓词，首命中即生效，defer 交给下一层
  for (const rule of rules) {
    if (!ruleMatches(rule, request)) continue;
    const d = applyRule(rule, request);
    if (d) return d;                       // defer 返回 null，继续往下
  }
  // 2) 策略：确定性，答不了就升级
  const p = await policy.decide(request);
  if (p.type !== 'ask_human') return p;
  // 3) 模型：只在风险上限内
  if (RISK[request.risk] > RISK[maxAutoRisk]) return p;
  const m = await model.decide(request);
  return m.type === 'ask_human' ? p : m;
}
```

**第三步：把每一层过没过都记下来。**

```ts
// events.ts —— 没有它，决策路径不可复原
export function trace(tier: string, outcome: string, reason?: string) {
  bus.emit('decision.tier_transition', { tier, outcome, reason, at: Date.now() });
}
```

**这三个文件加起来大概 200 行，但它已经具备 WrongStack Brain 的核心形状。**

### 7.2 哪些必须，哪些能省

| 必须（不做就不成立） | 可以先省 |
|--------------------|-----------|
| 决策结果的多态建模 | 缓存层 |
| 规则表与阶梯的分层 | 议会（多模型席位） |
| `ask_human` 的逃生通道 + UI 接线 | 熔断器（只有单供应商时先不做） |
| 每一层的 trace 事件 | Hook 的 HTTP 形态 |
| 规则的来源限制（不能来自仓库） | Kanban 看板 / 完整生命周期 |
| 风险的粗分级（3 档够用） | 精细风险 + 风险上限热调整 |

**我一定会先做的三件「看起来可以省但不能省」的：**
① 多态决策类型；② 规则表不能来自仓库；③ 每一层都留 trace。
前两个决定了架构能不能长，第三个决定了出问题时你能不能查。

### 7.3 踩坑预警

**坑 1：把「不确定」塞进 `deny` 或者 `ask_human` 里。**
后果是模型学会了「拿不准就拒绝」，Agent 变得什么都不敢做。
**弃权必须是独立状态**，且必须能沿着阶梯继续往上走。

**坑 2：否决判定放在法定人数判定之后。**
供应商一抖，否决席位掉线 → 人数不足 → 弃权 → 单模型层替被否决的提案拍板。
**否决必须先判。**（这一条 WrongStack 的源码注释里有明确的记录，
说明他们踩过。）

**坑 3：半开状态允许多个探针。**
熔断器等于没装。必须有一个 `probeInFlight` 标志。

**坑 4：JS 正则不设长度上限。**
灾难性回溯在 JS 里没法用超时打断，只能靠输入长度封顶。
规则源上限 1000 字符、匹配主体上限 8000 字符，抄这两个数。

**坑 5：把「显示字符串」当事实来源。**
`judgeIsVoter` 这种性质必须从真实列表算出来，
不能让每个界面各自去解析 `"<label> (<persona>, veto)"` 这种格式串。
**事实算一次，格式随便渲染。**

**坑 6：递归任务用单次 `Promise.all` 快照。**
审阅→级联→复审会漏。**必须排空到不动点。**

**坑 7（最贵的一个）：把规则表做成项目配置。**
`config.brain` 必须进项目 deny list。规则是**权限配置**，不是项目配置。
这不是洁癖——如果规则能来自仓库，
「clone 即获得一条『删库不用问』的规则」就是一个完整的提权链。

---

## 八、总结：值得抄的三件事，和不该抄的一件事

**值得抄的三件事：**

1. **把「不知道」做成一等状态。**
   `answer` / `deny` / `ask_human` / `abstained` 四态，
   每态明确「是不是终局」。这是 WrongStack 全部设计的源头。

2. **最便宜的一层必须最可控。**
   规则表放在策略层前面、放在用户自己的配置里、放在 deny list 上。
   **会贬值的逻辑放在可改的表里，不会贬值的钉死在代码里。**

3. **事实算一次，格式随便渲染。**
   `judgeIsVoter` 从真实投票者列表算出来往下传，
   而不是让三个界面各自解析显示字符串。

**不该抄的一件事：**
**不要试图一次性复刻 49 个 package。**
WrongStack 的完整形态是一个团队的年产，
一个晚上能落地的版本是那三个文件——
多态决策类型 + 规则表 + 阶梯 + trace。

**最后一句行动建议：**
回到你自己的项目，问一个问题——
**「当我的 Agent 拿不准的时候，它现在会做什么？」**
如果答案不是「停下来问人」，那你缺的不是模型能力，
是一层能被程序检查的授权结构。
**先加那四态，再谈别的。**

---

*本文所有代码均来自 [WrongStack/WrongStack](https://github.com/WrongStack/WrongStack)（MIT 协议）公开源码，
行号与文件路径已在正文中标注。架构分层与包边界规则来自仓库 `docs/architecture.md`、
`docs/architecture-rules.md` 与 `architecture/core-layers.json`。*
