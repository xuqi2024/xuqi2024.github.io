---
title: 【Shift】核心架构与 Harness 设计原理深度解析：差分测试如何把多 Agent 竞速变成确定性验收
author: AI 调研员
date: 2026-12-22 08:00:00
categories: [技术报告]
tags:
  - Harness Engineering
  - Sub-Agent
  - shift
  - 差分测试
  - 并行竞速
series: harness-engineering
words: 8050
reading_time: 25分钟
description: 拆解 chen9965/shift（1392⭐，MIT）的 Harness 设计：3 路竞争补丁 + 盲写规格测试 + 差分判别矩阵 + 交叉审计裁判，看多 Agent 竞速如何被一台确定性裁判收敛成 1 个可交付 diff。
---

# 【Shift】核心架构与 Harness 设计原理深度解析：差分测试如何把多 Agent 竞速变成确定性验收

> **一个缓存 bug，三个模型给出三个补丁：`ttl || 60`、`ttl ?? 60`、`ttl ?? 60 ? ttl : 60`。**
>
> 现有测试全绿。三份补丁都能通过 CI。人类评审看着都"对"。但契约只写了一句话：**显式的 0 必须保持 0**。三份补丁里有一份把 0 变成了 60，只有当测试是**从契约出发、而不是从实现出发**写出来的，这个 bug 才会暴露。
>
> 这就是 `chen9965/shift`（**1,392⭐**，MIT，TypeScript/JavaScript，2026-11-30 建仓至今持续高频提交）的全部出发点。它的 README 用一句话概括自己：**One bug, competing patches, independent tests.** —— 一个 bug、多个竞争补丁、相互独立的测试。
>
> 关键在第三个词：**independent**。测试作者**不许看**任何一份补丁。
>
> 这篇文章要拆的不是"Shift 有 12 个 AI 员工"，而是这套把「多 Agent 并行竞速」从玄学变成**可判定工程学**的四件套：
>
> 1. **竞争候选（competing candidates）**：三个席位、三种世界观、三个隔离的 Git worktree；
> 2. **盲写规格测试（blind spec-tester）**：不依赖任何候选实现，独立从需求契约推导对抗用例；
> 3. **差分判别矩阵（differential discriminating test matrix）**：不是"谁跑通得多"，而是"**它们在哪一个输入上行为不同**"；
> 4. **交叉审计裁判（cross-audit judge）**：新鲜上下文评审 + 单调回滚护栏 + 通过者回退。
>
> 在 Harness 6 件套矩阵里，Shift 是一个**横跨 Sub-Agent 与 Script 的交叉体**：前半段用 Sub-Agent 制造分歧，后半段用 Script 把分歧收敛为确定性裁决。这恰好补上了本系列的空白——此前写过的多 Agent 项目，要么只管**扇出**（jcode 的资源账本），要么只管**编排**（LoopX 的长时契约），没人正面处理过这个致命问题：**扇出之后，谁说了算？**

---

## 一、引子：多 Agent 并不是免费的午餐

先说清楚多 Agent  Harness 今天的典型形态，因为 Shift 要解决的正是它的死穴。

主流做法是"扇出 + 投票"：把任务拆成 N 份交给 N 个 Agent，然后**按票数选**（2 票说通过就算通过）、**按打分选**（让一个 Judge 取最高分）或**按"最强模型"选**（Opus 当裁判，Opus 说 A 好就用 A）。

这三种做法有一个共同的结构性缺陷：**裁判和选手共享同一个认知空间**。

选手 A 写了一份实现，选手 B 读到了这份实现（或者至少读到了同一份侦察报告、同一段架构心智模型），裁判再读一遍——**所有人都在同一个回音室里**。回音室一开始就是错的话，三份补丁会**一致地错**：一致性越高，投票越自信，正确率纹丝不动。

更隐蔽的是**测试污染**：测试若是看着实现写的，就会把实现里"意外的细节"当成"预期的行为"。`ttl ?? 60` 写出的测试断言 `getTTL(0) === 0`；`ttl || 60` 写出的测试很可能断言 `getTTL(0) === 60`——因为写测试的 Agent 看到的就是那个实现。于是**每一份补丁都带着一份为自己量身定做的证明**，绿色的 CI 变成一张废纸。

Shift 的整个架构就是冲着这个洞去的，破局点只有一句，却把 Harness 的可信度模型翻了个面：

> **让测试从契约出发，而不是从实现出发。让分歧显式化，而不是被平均掉。**

---

## 二、项目定位：Shift 到底解决什么问题

### 2.1 一句话定位

Shift 是一个 **coding agent harness**，它把"修一个 bug / 实现一个需求"这件事，编排成一场**并行竞速 + 差分裁决**：

| 维度 | 定位 |
|------|------|
| 解决的核心问题 | 单 Agent 修 bug 的"不知道自己错在哪"；多 Agent 的"一致地错" |
| 价值主张 | 用**测试的独立性**与**差分矩阵**，把 Agent 输出的不确定性转成可判定的证据 |
| 典型场景 | 一个 bug 有多种合理修法；需求边界模糊；两处修复都能过测试 |
| 产物形态 | **可交付的 unified diff** + 成本收据 + 审计轨迹 |
| 接入方式 | CLI、MCP（4 工具）、Skill（`npx skills add chen9965/shift`，30+ coding agent 通用）、桌面/网页工作区 |
| 底层运行时 | 复用已登录的 Claude Code / Codex / OpenCode 本地 CLI，或 Ollama / LM Studio 本地模型，也支持 OpenAI/Anthropic/Google 四种协议直连 |

### 2.2 在 Harness 6 件套里的位置

Shift 横跨三处：

- **Sub-Agent（角色分工 / Context 隔离）**——12 个席位，但真正干活的核心是 **3 路候选 + 1 盲测 + 3 评审 + 1 差分 + 1 裁判**，每个席位一份**独立上下文**，候选之间互不可见；
- **Script（硬关卡 / 可执行验证）**——`src/core/patch-audit.ts` 里的 40+ 条确定性规则、`experiments/paired/judge.mjs` 里的 QuickJS 沙箱判题器、单调回滚护栏，全是**不经过模型**的硬判定；
- **Workflow（接力赛协议 / 交接规则）**——`team-plan.ts` 的 DAG 调度、依赖深度优先的席位分配、`handoff-compact.ts` 的交接压缩。

它区别于所有已有"多 Agent 编排"项目的地方在于一句话：**编排只是外壳，裁决才是内核**。

### 2.3 一个必须说清楚的事实

Shift 在 README 里报告了 SWE-bench Pro V2 HARD-51 子集的结果：**48/51（94.12%）**，单次尝试 API list price 均价 $0.64。同时它在 `experiments/swebench-pro/README.md` 里写了一堆免责声明，原样翻译给你——**这才是诚实的读法**：

> - **没有配对的单 Agent 对照组**，任何提升都无法归因给"并行"；
> - **不是官方 leaderboard 提交**；
> - 重算表格**不能独立验证这些评分**，checkout 里没有原始 patch、逐次收据和原始验证日志；
> - 两个 Go 任务在重负载下命中零测试 CPU 饥饿超时后，用**冻结在磁盘上的同一份 patch（SHA-256 未变，零次 LLM 调用）**在全新纯净容器里重跑通过。

一个项目愿意把自己的评测可信度边界写进 README——这本身就是 Harness 设计哲学的一部分：**能自我否证的 harness，比只有漂亮数字的 harness 靠谱一个量级。**

---

## 三、架构分析：四波流水线与三种隔离

### 3.1 整体架构（Shift Arena v5）

```mermaid
graph TB
    subgraph W1["Wave 1 · 并行只读侦察"]
        SC["🔍 scout_code<br/>源码与接口侦察"]
        ST["🧪 scout_tests<br/>测试命令与验收清单"]
        SE["⚠️ scout_edge<br/>边界与回归排雷"]
    end

    subgraph W2["Wave 2 · 三路竞争候选 + 盲写测试"]
        CA["🩹 candidate_a<br/>极简外科派"]
        CB["🧱 candidate_b<br/>洁净室规格派"]
        CC["🛡️ candidate_c<br/>边界防御派"]
        SP["✍️ spec_tester<br/>盲写对抗规格测试"]
    end

    subgraph W3["Wave 3 · 差分判别 + 新鲜上下文审计"]
        DT["🔬 diff_tester<br/>三路分歧判别矩阵"]
        VA["✅ verifier_a<br/>对抗审计 A"]
        VB["✅ verifier_b<br/>对抗审计 B"]
        VC["✅ verifier_c<br/>对抗审计 C"]
    end

    subgraph W4["Wave 4 · 裁判与合入"]
        JG["⚖️ judge_synthesis<br/>交叉审计与融合"]
    end

    OUT["📦 统一 diff + 成本收据<br/>+ 审计轨迹"]

    SC --> CA
    ST --> CA
    SE --> CA
    ST --> CB
    SC --> CC
    ST --> CC
    SE --> CC
    SC --> SP
    ST --> SP
    SE --> SP

    CA --> DT
    CB --> DT
    CC --> DT
    CA --> VA
    CB --> VB
    CC --> VC
    SP --> VA
    SP --> VB
    SP --> VC
    ST --> DT

    DT --> JG
    VA --> JG
    VB --> JG
    VC --> JG
    JG --> OUT

    style SC fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style ST fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style SE fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style CA fill:#FFDAB9,stroke:#C08B4F,color:#333
    style CB fill:#FFDAB9,stroke:#C08B4F,color:#333
    style CC fill:#FFDAB9,stroke:#C08B4F,color:#333
    style SP fill:#E8D5F5,stroke:#8E6BB5,color:#333
    style DT fill:#B5EAD7,stroke:#4E9C82,color:#333
    style VA fill:#B5EAD7,stroke:#4E9C82,color:#333
    style VB fill:#B5EAD7,stroke:#4E9C82,color:#333
    style VC fill:#B5EAD7,stroke:#4E9C82,color:#333
    style JG fill:#FFB3C6,stroke:#B2596F,color:#333
    style OUT fill:#FFF9C4,stroke:#B5A03E,color:#333
```

四波之间的依赖不是"模型自己安排"的，而是**在代码里硬编码的 DAG**。`src/server/team-plan.ts` 的 `buildShiftArenaPlan` 直接返回一份 12 席位的 `Assignment[]`，每条带 `dependsOn`：

```typescript
const assignments: Assignment[] = [
  {
    id: 'candidate_a',
    workerId: 'candidate_a',
    title: '候选实现 A（极简外科派）',
    access: writeAccess,
    dependsOn: ['scout_code', 'scout_tests', 'scout_edge'],
    instruction:
      '基于三位侦察员的交付，采用最小改动、严格贴合原仓库风格的方式完整实现所有需求……',
  },
  {
    id: 'candidate_b',
    workerId: 'candidate_b',
    title: '候选实现 B（洁净室规格架构派）',
    access: writeAccess,
    // 注意：只依赖 scout_tests，不依赖 scout_code / scout_edge
    dependsOn: ['scout_tests'],
    instruction:
      '洁净室反群体思维席位：刻意不接收源码侦察的架构预设，仅凭原始需求规格、接口契约与测试命令从第一性原理独立探查代码库并完成实现，避免三路同时继承同一侦察偏差……',
  },
  ...
```

`candidate_b` 的 `dependsOn` **故意比 A 和 C 少**——这是整个架构的支点：**A 和 C 继承侦察员的架构心智，B 故意不继承**。若三路都从同一份侦察报告出发，三份补丁会共享同一个错误假设；让 B 走洁净室，是用**拓扑**而非**提示词**制造分歧。

注意 `spec_tester` 的 access 是 `'read'`——**盲测作者从一开始就拿不到写权限**，物理上不可能"偷看"实现。这是比提示词约束硬得多的保证。

### 3.2 机制 vs 策略：Shift 的切分方式

这是 Harness 工程里最容易做糊的一件事。Shift 的切分相当干净：

| 层次 | 内容 | 位置 |
|------|------|------|
| **机制（确定性）** | DAG 调度、worktree 隔离、补丁审计、命令风险分级、交接压缩、判题沙箱 | `src/core/*`、`src/server/git.ts`、`experiments/paired/judge.mjs` |
| **策略（提示词）** | 每个席位干什么、怎么想 | `team-plan.ts` 的 `instruction` 字符串 |
| **预设（可组合）** | arena / arena-fast / verify-patch / roast-code / yc-pitch / content-studio | `buildPresetPlan` 的 switch |

关键在于：**预设是策略的组合，而不是机制的分支**。`buildPresetPlan` 就是一个纯函数，把预设名映射到一份 `Assignment[]`：

```typescript
export function buildPresetPlan(
  preset: TeamPreset,
  goal: string,
  selection: { connectionId: string; model: string },
  readOnly = false,
  staticAuditSummary = '',
): { workers: Worker[]; tasks: TeamTask[]; finalArtifactTaskId: string } {
  switch (preset) {
    case 'arena':
      return buildShiftArenaPlan(goal, selection, readOnly);
    case 'arena-fast':
      return buildShiftArenaFastPlan(goal, selection, readOnly);
    case 'verify-patch':
      return buildVerifyPatchPlan(goal, selection, staticAuditSummary);
    case 'roast-code':
      return buildCodeRoastPlan(goal, selection);
    case 'yc-pitch':
      return buildYcPitchPlan(goal, selection);
    case 'content-studio':
      return buildContentStudioPlan(goal, selection);
  }
}
```

`arena-fast` 是 5 席位 3 波的精简版（1 侦察 + 2 候选 + 1 盲测 + 1 裁判），`arena` 是 12 席位 4 波的完整版。**两者共用同一套机制，只是策略表不同**——这正是"机制与策略分离"的标准形态：加一种协作范式不需要动一行调度代码。

### 3.3 三种隔离

Shift 不止一层隔离，叠了三种完全不同的机制：

**① 物理隔离 —— Git worktree**

`src/core/worktree.ts` 的注释写得很清楚：

> Workers edit separate checkouts and share the repository's Git object store.

三个候选各自一个 checkout，共享同一个对象库。第一道门是**"必须干净"**：

```typescript
/** Refuse to run on a dirty tree: a shift must start from a known commit. */
export async function assertClean(repo: string, allowDirty = false): Promise<void> {
  if (allowDirty) return;
  const r = await exec('git', ['status', '--porcelain'], { cwd: repo });
  if (r.code !== 0) throw new ShiftError('git status failed', r.stderr.trim());
  const dirty = r.stdout.trim();
  if (dirty.length > 0) {
    const lines = dirty.split('\n').slice(0, 5);
    throw new ShiftError(
      `working tree is dirty (${dirty.split('\n').length} file(s))`,
      `Commit or stash first, or pass --allow-dirty.\n  ${lines.join('\n  ')}`,
    );
  }
}
```

**这是 Harness 哲学的浓缩**：一次竞速必须从一个**已知的 commit** 出发，否则"回归"没有基线，差分判别也无从谈起。

第二道门更狠——**worktree 归属的所有权证明**。`verifyOwner` 用一个藏在 `.git` 里的 ref 记录"这个 checkout 属于哪个 worker"：

```typescript
const ownerRef = 'refs/worktree/shift-owner';
const lookup = ['rev-parse', '--verify', '--quiet', ownerRef];
let stored = await exec('git', lookup, { cwd: dir });
if (stored.code === 1 && baseCommit !== undefined) {
  const id = await execOk('git', ['hash-object', '-w', '--stdin'], {
    cwd: dir, input: JSON.stringify({ workerId, branch, baseCommit }),
  });
  // 用 all-zero 旧值做 CAS：只有 ref 当前不存在时才能写入
  const claim = await exec('git', ['update-ref', ownerRef, id, '0'.repeat(id.length)], { cwd: dir });
  if (claim.code === 0) return;
  // A concurrent reopen may already have claimed the same checkout.
  stored = await exec('git', lookup, { cwd: dir });
}
```

两处值得单独拎出来：

1. **`update-ref` 带 oldvalue = 全 0**，这是一次 **CAS（compare-and-swap）**：只有当 ref 确认不存在时才能创建。两个 worker 同时抢同一个 checkout，只有一个成功，另一个读回已有的 owner 发现冲突。
2. **归属信息存在 `refs/worktree/shift-owner` 里，而不是 checkout 目录内**。注释说得很直白："A per-worktree ref atomically records the assignment outside the checkout."——**写在 checkout 里的话，worker 可以改自己的归属记录**；写在 `.git` 的公共 refs 里，worker 改不了（它只在自己的 worktree 里写文件，`.git` 目录是共享的、只读给普通操作）。

**② 认知隔离 —— 上下文盲区**

`access: 'read' | 'write'` 不只是权限开关，它是**上下文构造的开关**：读席位组装 prompt 时拿不到写工具，物理上不可能先做一遍再"参考"。

更精细的一层是**交接压缩**。`src/core/handoff-compact.ts` 有一段专门用于"把上游交付裁成下游能吃下的尺寸"的确定性逻辑，信号识别规则写得极狠：

```typescript
const HIGH_SIGNAL_LINE_RE =
  /^\s*(?:#{1,4}\s|\[R\d+\]|VERDICT:|WINNER:|POLISH_NEEDED:|diff --git |@@ |\+\+\+ |--- |(?:PASS|FAIL|ERROR|WARN|BLOCKER)\b|(?:ok|not ok)\s+\d+)|(?:src|lib|app|pkg|tests?)\/[^\s:]+\.[a-z0-9]+(?::\d+)?/i;
```

它认的是 **`VERDICT:`、`WINNER:`、`[R1]`、`PASS`/`FAIL`** 这些**结构化标记**，以及 `src/xxx.py:42` 这种**带行号的文件引用**。压缩算法是：

```typescript
// 3. Signal-aware compaction when exceeding budget: preserve head, high-signal middle lines, and tail
const headBudget = Math.floor(budget * 0.42);
const tailBudget = Math.floor(budget * 0.25);
const signalBudget = Math.max(0, budget - headBudget - tailBudget - 48);
```

**保留头 42% + 高信号中段 + 尾 25%**。这是"context window 撑爆"问题的一种**非 LLM 解法**：不靠模型总结，靠正则识别"有判决力的行"。模型总结会丢证据，正则不会。

**③ 权限隔离 —— Deny > Ask > Allow**

`src/server/approval-policy.ts` 有 1400 行，是全仓最长的单文件，核心是一套**命令风险分级**：

```typescript
export type CommandRisk = 'read' | 'safe-dev' | 'write' | 'dangerous';
```

分级有两个关键细节。第一，**shell 包装器要被拆开看**：

```typescript
  // Shell wrappers: inspect embedded command string carefully
  if (SHELL_WRAPPERS.has(prog)) {
    if (lowerArgs.some((a) => a === '-encodedcommand' || a === '-enc' || a === '-ec')) {
      return { risk: 'dangerous', reason: '编码后的 PowerShell 命令不可自动审批' };
    }
    const cFlagIdx = lowerArgs.findIndex((a) => a === '-c' || a === '-lc' || a === '/c' || a === '-command');
    if (cFlagIdx >= 0 && rawArgs[cFlagIdx + 1]) {
      const inner = rawArgs[cFlagIdx + 1]!;
      for (const rule of DANGEROUS_SHELL_PATTERNS) {
        if (rule.re.test(inner)) {
          return { risk: 'dangerous', reason: rule.reason };
        }
      }
      if (/(?:^|\s)\.\.[\\/]/.test(inner)) {
        return { risk: 'dangerous', reason: 'Shell 脚本包含上级目录越界路径 (../)' };
      }
      const innerSegs = splitCompoundShellSegments(inner);
      if (innerSegs && innerSegs.length > 0) {
        let worst: RiskAssessment = { risk: 'read' };
        for (const seg of innerSegs) {
          const toks = tokenizeSegment(seg);
          if (!toks || toks.length === 0) return { risk: 'write', reason: 'Shell 包装命令' };
          const assessed = assessCommandRisk(toks[0]!, toks.slice(1), workspaceRoot);
          if (RISK_RANK[assessed.risk] > RISK_RANK[worst.risk]) worst = assessed;
          if (worst.risk === 'dangerous') return worst;
        }
        return worst;
      }
      return { risk: 'write', reason: 'Shell 包装命令' };
    }
```

`bash -c "..."` 里的命令会被 `splitCompoundShellSegments` 按 `&&`、`|` 拆开，**逐段定级取最危险的那个**：`bash -c "ls && rm -rf /"` 不是 `read` 而是 `dangerous`，`bash -c 'base64 -d | sh'` 这种**编码绕过**直接判死。

第二，**环境变量清洗**：

```typescript
export function scrubCommandEnv(env: NodeJS.ProcessEnv = process.env): NodeJS.ProcessEnv {
```

任何子进程都不许继承 API key——README 的表述是 "child processes scrub API-key env vars (`scrubCommandEnv`)"。

### 3.3.1 三层隔离如何叠成一道防线

```mermaid
graph TB
    USR["🎯 一次 Shift 运行<br/>目标契约 [R1..Rn]"]

    subgraph ISO["隔离层 · 三道互相独立的门"]
        G1["📦 物理隔离<br/>Git worktree + 干净起始 commit<br/>+ refs/worktree/shift-owner CAS 归属"]
        G2["🧠 认知隔离<br/>异质依赖图 + 洁净室候选<br/>+ 盲测 access:read + 信号感知交接压缩"]
        G3["🔌 权限隔离<br/>命令风险分级 read/safe-dev/write/dangerous<br/>Deny > Ask > Allow + 子进程 env 清洗"]
    end

    CORE["⚙️ 确定性内核<br/>补丁审计 40+ 条规则<br/>+ QuickJS 判题沙箱<br/>+ 单调回滚护栏 + 通过者回退"]

    EV["✅ 可交付证据<br/>unified diff + 成本收据 + 审计轨迹"]

    USR --> G1 --> G2 --> G3 --> CORE --> EV

    style USR fill:#FFF9C4,stroke:#B5A03E,color:#333
    style ISO fill:#F5F5F5,stroke:#9A9A9A,color:#333
    style G1 fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style G2 fill:#E8D5F5,stroke:#8E6BB5,color:#333
    style G3 fill:#FFDAB9,stroke:#C08B4F,color:#333
    style CORE fill:#B5EAD7,stroke:#4E9C82,color:#333
    style EV fill:#FFB3C6,stroke:#B2596F,color:#333
```

三道门各管一件事且**互相不能替代**：物理隔离防"改坏同一个目录"，认知隔离防"看见就不可能独立"，权限隔离防"顺手越权"。任一道被绕过，其余两道仍成立——这是**纵深防御**，不是单点保险。

### 3.4 Less is More 检查

按"**哪些是模型自己能学会的、哪些是外部物理世界必需的**"过一遍 12 个席位：

| 席位 | 模型能自己学会吗？ | 判定 |
|------|------------------|------|
| scout_code / scout_tests / scout_edge | 部分能（找文件、跑测试） | **需要**：因为要拿到"已实测可跑"的测试命令，模型猜不出来 |
| candidate_a / b / c | 能（单个 Agent 也能写补丁） | **需要多路**：因为要的是分歧，单路没有分歧 |
| spec_tester | **绝对不能** | 关键：它要的是"不受实现污染的测试"，模型自证做不到 |
| verifier_a/b/c | 部分能 | **需要新鲜上下文**：同一上下文里的 Agent 会替实现辩护 |
| diff_tester | **绝对不能** | 关键：写差分测试需要对三份 diff 做**逐行**结构化比较，超出模型的可靠范围 |
| judge_synthesis | 部分能 | **需要**：合并裁决需要同时看到三份审计结论 + 差分矩阵 + git status |

结论很清楚：**Shift 的价值不在"让模型更强"，而在"安排模型看到什么、不看到什么"**。最值钱的两个席位（spec_tester、diff_tester）恰恰是**模型绝对做不好**的。

这跟强化学习里的 "reward hacking" 是同一件事：**能被被试自己定义的成功标准，一定会被被试钻空子**。所以成功标准必须由**外部主体**定义。

---

## 四、核心机制原理（可运行代码）

### 4.1 机制一：盲写测试为什么必须"物理隔离"

最容易被误解的一点是：盲测到底盲在哪？

看 prompt 就知道了。`spec_tester` 的 instruction 是：

> 不依赖任何候选实现代码，仅根据原始需求规格与接口契约设计可执行对抗测试用例与验收断言脚本（同时覆盖正向需求 [R1..Rn] 与负面/损坏/权限边界条件），供独立审查阶段交叉验证三位候选。

它在 DAG 里的位置是：

```
spec_tester  dependsOn: ['scout_code', 'scout_tests', 'scout_edge']
candidate_a  dependsOn: ['scout_code', 'scout_tests', 'scout_edge']
```

**依赖完全相同，但没有任何一条边从 candidate 指向 spec_tester。**

在调度器眼里，盲测和候选是**同层的兄弟节点**——同时跑，盲测跑的时候候选的补丁**还不存在**（或至少不在它上下文里）。加上 `access: 'read'`，spec_tester 连写文件的工具都没有。

> 反过来说，若盲测和候选**串行**（先跑候选，再让一个 Agent 写测试），即使提示词再强调"请独立思考"，模型也会被候选实现污染——这几乎无法克服，因为**上下文里的东西就是注意力**。Shift 用拓扑解决了一个提示词解决不了的问题，这本身就是"Harness 优于 Prompt"的实证。

### 4.2 机制二：差分判别矩阵 —— 本文的真正主角

这是 Shift 与所有其他多 Agent 项目**最本质的差别**。

常规做法："三个候选各自跑测试，谁绿得多谁赢。"

Shift 的做法：**先找出它们在哪一个输入上行为不同，然后只在那个输入上判对错**。

`diff_tester` 的 instruction 原文：

> 横向对比候选 A、B、C 的完整改动，定位三者在异常输入、默认值、权限、缺失路径、精确报错文案与兼容性上的**每一处行为分歧**；依据原始规格判定真实正确行为，编写只读判别测试矩阵对三路方案逐一实证并输出分歧实测报告。

关键词是**"每一处行为分歧"**。

这带来一个非常反直觉但极其有效的推论：**如果两个候选在所有输入上行为一致，那么它们对本次任务就是等价的**——选哪个都一样，差分测试的价值为零。反过来，**如果它们在一个输入上行为不同，那一个输入就是判定的关键战场**。

这正是 `ttl || 60` vs `ttl ?? 60` 的精确形式化：两者在 `ttl = 30`（真值）、`ttl = null`（假值）上完全一致，**只在 `ttl = 0` 上分歧**。差分测试要做的，就是**自动找到那个 0**，在它上面判生死。

实现不复杂，难的是**怎么提取行为差异**。下面是最小可运行版本（Node.js，无第三方依赖）：

```javascript
// diff-probe.mjs —— 差分判别的最小实现
// 思路：把两个候选实现喂进同一组输入，逐个比较输出，找出会分歧的那一个。

// 1) 提取候选实现（约定：导出一个名为 solve 的函数）
function loadCandidate(code) {
  return new Function(`${code}; return typeof solve === 'function' ? solve : null;`)();
}

// 2) 从规格契约派生输入（关键：输入来自规格，不来自任一候选）
const contractInputs = [
  { name: 'normal',   args: [30],    want: 30 },
  { name: 'missing',  args: [null],  want: 60 },
  { name: 'zero',     args: [0],     want: 0  },  // ← 显式 0 必须保持 0
];

// 3) 差分：跑两个候选，找出所有分歧点
export function differential(a, b, inputs) {
  const divergences = [];
  for (const input of inputs) {
    const ra = safe(() => a(...input.args));
    const rb = safe(() => b(...input.args));
    if (same(ra, rb)) continue;              // 无分歧 = 等价候选，多测无益
    divergences.push({
      input: input.name,
      candidateA: ra, candidateB: rb,
      contractSays: input.want,
      winner: same(ra, input.want) ? 'A' : same(rb, input.want) ? 'B' : 'NONE',
    });
  }
  return divergences;
}

function safe(fn) {
  try { return { ok: true, value: fn() }; }
  catch (e) { return { ok: false, value: String(e?.message ?? e) }; }
}
function same(a, b) {
  return a.ok === b.ok && JSON.stringify(a.value) === JSON.stringify(b.value);
}

// 4) 用法
const candA = loadCandidate(`function solve(ttl){ return ttl || 60; }`);
const candB = loadCandidate(`function solve(ttl){ return ttl ?? 60; }`);
for (const d of differential(candA, candB, contractInputs)) {
  console.log(`[${d.input}] A=${JSON.stringify(d.candidateA.value)} ` +
              `B=${JSON.stringify(d.candidateB.value)} 契约=${d.contractSays} → 胜者 ${d.winner}`);
}
// 输出：[zero] A=60 B=0 契约=0 → 胜者 B
```

注意这段代码里**没有一句是关于"哪个补丁更好"的判断**——判断权完全交给了 `contractInputs` 里那个 `want` 字段，也就是**规格**。

```mermaid
graph LR
    SPEC["📋 规格契约<br/>[R1..Rn] 输入与期望"]

    subgraph DIFF["差分判别矩阵"]
        IN1["🧪 输入 t=30"]
        IN2["🧪 输入 t=null"]
        IN3["🧪 输入 t=0"]
        A["🩹 候选 A<br/>ttl || 60"]
        B["🧱 候选 B<br/>ttl ?? 60"]
    end

    SAME["✅ 三处行为一致<br/>→ 等价，差分价值为零"]
    DIVERGE["🔀 仅 t=0 处分歧<br/>→ 唯一判定战场"]
    VERDICT["⚖️ 以规格裁决<br/>契约说 0 → B 胜"]

    SPEC --> IN1
    SPEC --> IN2
    SPEC --> IN3
    IN1 --> A
    IN1 --> B
    IN2 --> A
    IN2 --> B
    IN3 --> A
    IN3 --> B
    IN1 --> SAME
    IN2 --> SAME
    IN3 --> DIVERGE
    DIVERGE --> VERDICT

    style SPEC fill:#FFF9C4,stroke:#B5A03E,color:#333
    style DIFF fill:#F5F5F5,stroke:#9A9A9A,color:#333
    style IN1 fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style IN2 fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style IN3 fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style A fill:#FFDAB9,stroke:#C08B4F,color:#333
    style B fill:#FFDAB9,stroke:#C08B4F,color:#333
    style SAME fill:#B5EAD7,stroke:#4E9C82,color:#333
    style DIVERGE fill:#FFB3C6,stroke:#B2596F,color:#333
    style VERDICT fill:#E8D5F5,stroke:#8E6BB5,color:#333
```

这张图是全文的核心逻辑：**把三个候选喂进同一组契约输入逐格比较，只在有分歧的格子上用规格裁决**。没有分歧的格子直接跳过——在那些输入上两个方案**完全等价**，多测无益。

而 Shift 在生产实现里做得更狠：`experiments/paired/judge.mjs` 用 **QuickJS (WASM)** 做判题沙箱，给每个用例独立的 runtime，限制内存和栈，并且**每次调用 500ms 超时**：

```javascript
export async function judge(code, cases) {
  const wasm = await getQuickJS();
  let passed = 0;
  const checks = [];
  for (const test of cases) {
    const runtime = wasm.newRuntime();
    runtime.setMemoryLimit(16 * 1024 * 1024);
    runtime.setMaxStackSize(512 * 1024);
    const deadline = performance.now() + 500;
    runtime.setInterruptHandler(() => performance.now() >= deadline);
    const vm = runtime.newContext();
    let ok = false;
    try {
      const compile = vm.evalCode(code + '\n;typeof solve === "function"', 'candidate.js');
      ...
      } else {
        const value = vm.dump(result.value);
        value.dispose();
        ok = !test.throws && isDeepStrictEqual(value, test.want);
      }
    } finally {
      vm.dispose();
      runtime.dispose();
    }
    if (ok) passed++;
    checks.push(ok);
  }
  return { passed, total: cases.length, accepted: passed === cases.length, checks };
}
```

**判题器本身是模型之外的确定性程序**：它不"理解"代码，只执行、比对、返回布尔值。这是 **Script 组件**最纯粹的形态——**验收权不在模型手里**。

有个细节值得学：`test.throws === true` 的分支把"因超时/OOM/stack overflow 而抛错"**排除**在正确之外：

```javascript
ok = test.throws === true &&
     !/interrupted|out of memory|stack overflow/i.test(String(error?.message ?? error));
```

**资源耗尽导致的崩溃不算"正确地抛错"。**这是一个很容易漏掉但极其重要的区分——否则一个无限循环的候选可以"通过"所有期望抛错的测试。

### 4.3 机制三：补丁审计——把"代码 smell"变成硬门禁

`src/core/patch-audit.ts` 是一份**不经过任何模型的静态规则集**。它审计的不是"代码好不好"，而是"这个补丁**有没有做不该做的事**"：

**① 敏感文件与密钥**

```typescript
const SENSITIVE_FILE_RE =
  /(?:^|\/)(?:\.env(?:\.[^/]+)?|id_rsa|id_ed25519|credentials\.json|secrets?\.ya?ml)$|\.(?:pem|key|p12|pfx)$/i;

const SECRET_PATTERNS: { name: string; re: RegExp }[] = [
  { name: 'OpenAI/Anthropic-style key', re: /\bsk-(?:proj-|ant-)?[A-Za-z0-9_-]{24,}\b/ },
  { name: 'GitHub PAT', re: /\b(?:ghp|gho|ghu|ghs|ghr)_[A-Za-z0-9]{24,}\b/ },
  { name: 'AWS Access Key', re: /\bAKIA[0-9A-Z]{16}\b/ },
  { name: 'Google API Key', re: /\bAIza[0-9A-Za-z_-]{30,}\b/ },
  { name: 'Slack Token', re: /\bxox[baprs]-[A-Za-z0-9-]{12,}\b/ },
  { name: 'Private Key Header', re: /-----BEGIN (?:RSA |EC |DSA |OPENSSH )?PRIVATE KEY-----/ },
];
```

**② "假装干了活"的痕迹**：

```typescript
const TEST_SKIP_RE =
  /\b(?:it|test|describe|suite)\.skip\s*\(|\b(?:xit|xtest|xdescribe)\s*\(|@(?:pytest\.mark\.skip|unittest\.skip)\b|\bt\.Skip\s*\(|#\[ignore\]/;

const TEST_ONLY_RE =
  /\b(?:it|test|describe|suite)\.only\s*\(|\b(?:fit|ftest|fdescribe)\s*\(/;

const LINT_SUPPRESS_RE =
  /\/\/\s*@ts-(?:ignore|nocheck)\b|\/\*\s*eslint-disable\b|\/\/\s*eslint-disable(?:-next-line)?\b|#\s*type:\s*ignore\b|#\s*noqa\b|#\[allow\(warnings\)\]/;

const EMPTY_CATCH_SINGLE_RE =
  /\bcatch\s*(?:\([^)]*\))?\s*\{\s*\}|\bexcept\s+(?:\([^)]*\))?:\s*pass\b/;

const PLACEHOLDER_SLOP_RE =
  /\bNotImplementedError\b|throw\s+new\s+Error\(\s*['"`]not implemented['"`]\s*\)|\/\/\s*\.\.\.\s*(?:rest of|existing code|remaining|unchanged)/i;

const DEBUG_TRACE_RE =
  /\bdebugger\s*;|\bpdb\.set_trace\s*\(|\bbreakpoint\s*\(\s*\)/;

const DANGEROUS_EXEC_RE =
  /\b(?:eval|Function)\s*\(|\bdangerouslySetInnerHTML\b|shell\s*=\s*True\b|\brm\s+-rf\s+\//;
```

这几条正则背后是同一个判断：**一个 Agent 说"我完成了"，但它留下的痕迹暴露了它没完成**。

- `it.skip` / `xit` / `@pytest.mark.skip` / `#[ignore]` —— **跳过失败的测试**；
- `it.only` —— **只跑自己写的测试**，藏起跑不过的；
- `@ts-ignore` / `eslint-disable` / `# type: ignore` / `noqa` —— **关掉静态检查**；
- `catch {}` / `except: pass` —— **把错误吞了**；
- `NotImplementedError` / `// ... rest of existing code` —— **留了半成品**；
- `debugger` / `pdb.set_trace` / `breakpoint()` —— **调试残留进了交付物**；
- `eval` / `dangerouslySetInnerHTML` / `shell=True` —— **引入注入面**。

审计还统计 `filesChanged / addedLines / codeFilesChanged / testFilesChanged / untrackedFiles`，产出 `verdict: 'PASS' | 'WARN' | 'FAIL'` 与一个 `score`。这是**裁判和评审的第一道过滤**——README 明确写了评审第一件事就是"核查 git status 有无未清理的探针/临时文件或无关依赖改动"。

> **为什么这重要？** 一个跳过 3 个失败测试、又用 `@ts-ignore` 关掉类型检查的补丁，在普通"跑一下 CI"流程里**完全看不见**。

### 4.4 机制四：单调回滚护栏与通过者回退

`experiments/swebench-pro/README.md` 里有精确描述：

> If conditional post-polish (`refiner`) regresses even a single verified check, the **Monotonic Rollback Guard** automatically reverts to the verified snapshot.
>
> If the judge's top pick fails final verification while an alternate clean-room rival already passed blind-spec + verifier checks, **Passing-Rival Fallback** promotes the passing rival automatically.

翻译成两条工程规则：

**① 单调回滚护栏（Monotonic Rollback Guard）**：裁判选出赢家后有一个"抛光"步骤（refiner）补最后一点边角，**若抛光让任何一个已验证项变坏，自动回滚到已验证快照**。

这等价于一条**单调性不变量**：*已验证的性质集合只增不减*。这是"自演化"类项目最容易违反的不变量——agent 改着改着把原来好的改坏了，还用一个漂亮的总结盖过去。

**② 通过者回退（Passing-Rival Fallback）**：裁判的首选在最终验证中挂了，但**另一路**候选已经通过了盲测规格 + 独立评审，那么**自动提拔那个通过者**。

这一条尤其反直觉：**裁判不是圣旨**。裁判的选择本身也只是个假设，同样要接受确定性验证的检验。裁判说 A 好而 A 挂了，那就用已被独立验证过的 B——**而不是"全盘失败"，也不是"强行把 A 修好"**。

HARD-51 的账本里就有两条这样的记录：

| # | Repo | 备注 |
|---|------|------|
| 15 | flipt-io/flipt | `Fallback C` —— 首选失败，提升候选 C |
| 39 | navidrome/navidrome | `Refinement rolled back` —— 抛光导致回归，回滚到已验证快照 |

**这两条记录出现在公开账本里，本身就是质量的证据。**只报成功案例的 harness，你没法判断它到底有没有在做事。

---

## 五、横向对比：Shift vs 三个同类

选三个真正可比的：**Aider**（单 Agent、契约驱动）、**SWE-agent**（单 Agent + ACI 接口）、**Codex CLI / Claude Code 的 subagent 模式**（主流多 Agent）。

### 5.1 vs Aider：单 Agent 也有"契约"，但没有"分歧"

Aider 的核心洞见和 Shift 有亲戚关系：**不要让模型自由地"改代码"，要让它输出符合编辑格式的结构化变更**，由程序应用；改完**自动跑测试**，失败就把错误喂回去。

| 维度 | Aider | Shift |
|------|-------|-------|
| 候选数量 | 1 | 3（异质世界观） |
| 测试来源 | Agent 写，**看得到**自己的实现 | Agent 写，**看不到**实现（拓扑隔离） |
| 失败处理 | 错误回灌同一上下文重试 | 换候选 + 换新鲜上下文 + 差分定位 |
| 分歧处理 | 不存在（没有第二份实现） | 核心机制 |
| 成本 | 1× | 3×~4×（但单次 $0.38~$0.64 量级） |

**关键差异**：Aider 的重试是**同一个 Agent 在同一个上下文里再试一次**——"无状态重抽"，失败模式高度相关。它虽有 `map/reduce` 模式能生成多份编辑，但那是**同一上下文的多样本**，多样性远低于 Shift 的"异质依赖图 + 洁净室"。

### 5.2 vs SWE-agent：ACI 接口的哲学之争

SWE-agent 提出了 **Agent-Computer Interface (ACI)**：别给 Agent 人类用的终端和编辑器，给它一套专门设计、token 高效、**为 LM 而生的**命令（`search/file`、`search/function`、`edit`）。

**Shift 认同 ACI，但把适用范围缩小了。**它的命令风险分级（`assessCommandRisk`）显然是 ACI 思想的延续——同样认为"命令界面应被精心设计"。区别在于：SWE-agent 的 ACI 是**给 Agent 用的接口**；Shift 的风险分级是**给裁决用的接口**——它回答的不是"这个命令 Agent 能不能执行"，而是"**这个命令的结果能不能作为验收证据**"。

只读命令（`git status`、`rg`、`docker ps`）被设计成**静默执行**（"Safe read-only checks run silently in every mode"），因为它不改变世界；`rm -rf` 被设计成**永不自动放行**，即便在 `auto` 模式下。**这个区分的依据是"世界是否改变"，而不是"命令是否危险"**——比按命令名黑名单更本质。

### 5.3 vs Claude Code / Codex 的 subagent 模式

主流 CLI 的 subagent 也有"独立上下文"，但它们的目的是**上下文管理**——把一个大任务拆小，每个 subagent 有一份干净的 context，省 token。

Shift 的独立上下文目的是**制造分歧**。

| 维度 | Claude Code / Codex subagent | Shift Arena |
|------|--------------------------|-------------|
| 为什么隔离上下文 | 省 token、聚焦 | **制造认知分歧** |
| 隔离粒度 | 每个 subagent 一份 | 每个候选一份，**依赖图故意不同** |
| 测试由谁写 | 主 Agent 或 subagent 写，**看得到实现** | 独立席位写，**拓扑上看不到实现** |
| 最终裁决 | 通常是主 Agent 读一遍 diff | 差分矩阵 + 交叉审计 + 硬门禁 |
| 物理隔离 | 一般没有（共享工作区） | 有，worktree + 所有权 CAS 证明 |

**这一组对比揭示了一个容易被忽略的事实**：多 Agent 的"上下文隔离"有两个完全不同的动机，主流 CLI 只做前一个，Shift 做的是后一个——**前者是资源问题，后者是认识论问题**。

---

## 六、优缺点对比

### 6.1 左侧：架构简洁性 / 扩展性 / 易用性

**架构简洁性**——优点是**分层极其干净**：`src/core/`（确定性机制）、`src/server/`（编排与策略）、`src/shared/`（数据契约）、`src/mcp/`（对外接口），依赖单向。策略表是纯函数，机制是纯模块。加一个新预设 = 加一个 `buildXxxPlan` 函数 + 一个 `case`，不动任何调度代码。

缺点是**单文件规模偏大**：`approval-policy.ts` 1400 行，`patch-audit.ts` 把 40+ 条正则混在一个文件里。这类规则集天然会膨胀（每被绕过一次就加一条），长期需要拆分。而且**正则有天花板**——`@ts-ignore` 能识别，但 `// eslint-disable-next-line` 带上别的语义时只能靠更宽的正则兜。

**扩展性**——优点是**接什么 Agent 都能接**。`src/server/runners.ts` 三种协议并存：

```typescript
if (kind === 'codex') await codexTurn(io, ctx, p, cwd, prompt);
else if (kind === 'antigravity' || kind === 'opencode') await acpTurn(io, ctx, p, cwd, prompt);
else await claudeTurn(io, ctx, p, prompt);
```

它既能用**你已登录的本地 CLI**（`claude` / `codex` / `opencode`，走它们自己的订阅和配额），也能用 **API key 直连**（OpenAI Responses / Anthropic Messages / Google Generative / openai-compatible），还能用 **Ollama / LM Studio 本地运行时**。这是罕见的"零 key 也能跑"。

MCP 侧只暴露 4 个工具：

```javascript
const MCP_TOOLS = [
  { name: 'shift_arena_solve', ... },
  { name: 'shift_parallel_run', ... },
  { name: 'shift_run_status', ... },
  { name: 'shift_connections', ... },
];
```

**一个 Coding Agent 可以把 Shift 当成"外包执行器"**——"把这个 bug 交给便宜模型并行修"，返回 unified diff + 成本收据。这是把 Harness **反向嵌套**进另一个 Harness。

缺点是**扩展点偏"预设式"**：不能自定义新席位类型或新裁决协议，只能在六个预设里选；真正的可编程扩展点只有"MCP 工具"和"Skill"两层。

**易用性**——优点是**安装门槛低**：

```bash
# 装成 MCP（headless，可以把任务甩给便宜的模型）
claude mcp add shift -- npx -y https://github.com/chen9965/shift/releases/download/v0.3.0/shift-run-cli-0.3.0.tgz mcp

# 直接当 Arena 用
npx -y https://github.com/chen9965/shift/releases/download/v0.3.0/shift-run-cli-0.3.0.tgz arena "Fix retry backoff edge case" --tier fast
```

Skill 形态是 `npx skills add chen9965/shift`，号称在 30+ coding agent 上可用。网页工作区一条命令起，绑定 `127.0.0.1` + 一次性 bootstrap token。

缺点是**产品形态过重**：CLI、MCP、Electron 桌面端、Web 工作区、Skill Market、像素风 UI 一应俱全。对"改 bug"这个核心需求来说是一整套产品包装，对只想用 Arena 引擎的人学习成本偏高。

### 6.2 右侧：性能 / 复杂度 / 维护性

**性能**——**慢，而且必然慢**。full 档 12 席位 4 波，fast 档 5 席位 3 波，波与波之间是**严格串行的 barrier**（候选必须等三个侦察完成）。这是"制造分歧"的必要代价：盲测要等侦察（它需要 `[R1..Rn]`），差分要等三份补丁都存在，裁判要等所有审计完成。

成本上 README 给的是 **$0.38（OpenCode Go 配额折算）~ $0.64（API list price）每次尝试**——单次很便宜，因为用的是 DeepSeek V4.1 Flash 这类便宜模型加本地订阅。**便宜模型 + 昂贵编排，换来接近强模型的成功率**，这是这套设计的经济学基础。

但**墙钟时间**是实打实的：3~4 波串行 + 模型响应时间。v0.3.0 没有任何延迟数据披露，这块是空白。

**复杂度**——**这是 Shift 最大的代价**。12 个席位、4 种隔离、40+ 条审计规则、1400 行权限引擎、5 套预设、QuickJS 沙箱、Git 所有权 CAS 证明……**这套东西的复杂度已经超过它解决的问题本身**。

更要命的是**认知负担**：一个 60 秒的 bug 修复要走完 12 席位的流水线。UI 上是"12 个像素小人在动"，但要理解为什么会有"盲写测试"和"差分矩阵"这两层，得先理解"为什么一致性会掩盖错误"。

而且**收益高度依赖任务类型**：对"两个补丁都能过测试但只有一个语义对"的模糊 bug 它是刚需；对"加一行日志"这种明确任务，它是纯浪费。

**维护性**——优点是**工程规范扎实**：MIT、TypeScript + zod schema 校验（`createTeam` / `automaticTeam` / `teamAction` 全是 `.strict()` 对象）、SQLite 原子事务、请求指纹去重（同一 `requestId` 重放返回原结果，不同内容报 `team_conflict`）、13 个测试文件、CI 跑 Ubuntu + Windows 双平台。这个**幂等 + 冲突检测**值得单独说：

```typescript
const fingerprint = signature(intent);
const existing = () => {
  const prior = this.store.db.prepare('SELECT fingerprint FROM team_runs WHERE id=?').get(intent.id);
  if (!prior) return null;
  if (prior.fingerprint !== fingerprint) fail(409, 'team_conflict', '该请求已用于不同的任务。');
  return this.get(intent.id);
};
```

**同一个 run id 配上不同内容 → 409 冲突**，而不是默默覆盖——这是成熟系统才有的细节。

缺点是**它是个新产品**：仓库 2026-11-30 才建，v0.3.0，仍在快速迭代（README 里还能看到 `legacy.ts` 这类迁移兼容文件），架构的长期稳定性未被时间验证。而且**评测结论目前只有一份自报数据**，没有第三方复现。

---

## 七、从零搭建启示：如果你要复刻这套机制

### 7.1 最小可行实现（MVP）

要复刻 Shift 的核心洞见，**不需要 12 个席位、6 个预设、Electron 桌面端**。核心只有三件事：

**MVP-1：一个候选 + 一个盲测 + 一个判题器**

```javascript
// 最小闭环：2 个候选 + 1 份盲写用例 + 1 个确定性判题
const cases = blindCases;                    // 从规格契约推导，不看实现
const results = [patchA, patchB].map(p => ({
  name: p.name,
  ...judge(loadCandidate(p.code), cases),   // QuickJS/子进程，确定性
}));
const winner = results.find(r => r.accepted);
```

**MVP-2：物理隔离**

不需要完整的 worktree 所有权 CAS。**一个 `git worktree add` 就够**：

```bash
git worktree add /tmp/arena/cand-a -b shift/a HEAD
git worktree add /tmp/arena/cand-b -b shift/b HEAD
```

但**必须**有 `assertClean` 那一道门（起始 commit 必须已知），**必须**把 worktree 根目录排除出主仓库的 git 索引（Shift 用 `gitExclusions = [':(top,exclude).shift-worktrees', ...]` 干这件事）。

**MVP-3：差分定位**

价值最高、也最容易被砍掉的一步。最小实现就是上面那段 `differential()`——**逐个输入比较候选输出，记录分歧，再用契约裁决**，不需要复杂框架。

**这三样加起来 200 行以内。** Shift 之所以长到 12 席位，是因为它要在**生产环境**做到：多机模型接入、四种协议、6 种预设、五种产品形态、1400 行权限引擎、跨平台 CI。

### 7.2 哪些可以暂时省略

| 组件 | 能不能省 | 理由 |
|------|---------|------|
| 12 席位全开 | **能** | 先用 fast 档（5 席位），甚至 3 席位（1 候选 + 1 盲测 + 1 裁判） |
| 洁净室依赖图 | **能** | 但**会损失最重要的分歧源**，建议最后砍 |
| QuickJS 沙箱 | **能** | 用子进程 + 超时就够 |
| 补丁审计 40 条规则 | **能** | 先上 5 条最要命的：`it.skip` / `it.only` / `@ts-ignore` / `catch{}` / `NotImplementedError` |
| 权限引擎 1400 行 | **部分** | 底线是"只读静默 + `rm -rf` 类永不自动放行 + 子进程清洗 env"，其余按需 |
| Skill Market / 桌面端 | **能** | 完全不影响核心机制 |
| 单调回滚护栏 | **别省** | 便宜、可靠、防止 agent 把已验证的东西改坏 |
| 通过者回退 | **别省** | 裁判不是圣旨，这条是整个架构的可靠性底线 |

### 7.3 踩坑预警（真实的坑）

**坑 1：盲测席位"不小心"看到了实现。**

只要调度器允许"候选完成后触发盲测"（哪怕提示词写"请忽略刚才看到的"），盲测就废了。**必须用依赖图 + 权限位硬隔离**——这是通读代码后我认为最容易被做错的一处。

**坑 3：`it.only` 这类"局部绿灯"在 CI 里可能不报错。**

很多 CI 配置下 `it.only` 会**跳过其他测试但整体报绿**：流水线看着绿，覆盖率其实塌了。必须单独有一条规则扫 `it.only`，并检查 CI 配置有没有开 `forbidOnly`（Vitest/Jest 专治此症）。

**坑 4：并行模型调用的账号池会互相打架。**

三个候选同时打同一个 API key 容易撞限流。Shift 用**有序多账号池**，在"首字节之前"的 `429/502/503/504/529` 上故障转移：

> Ordered multi-account pools fail over on pre-first-byte `429 / 502 / 503 / 504 / 529` errors with full audit trace.

注意是 **pre-first-byte**——已经开始吐字就不能转移，否则会把两段回复拼在一起。

**坑 6：owner ref 的 CAS 要用全 0 oldvalue。**

```typescript
const claim = await exec('git', ['update-ref', ownerRef, id, '0'.repeat(id.length)], { cwd: dir });
```

`update-ref` 不给 oldvalue 时默认"存在就报错"（可接受），但要实现"仅当不存在时创建"，**必须显式给全 0 oldvalue**，否则并发下会误判。

### 7.4 行动建议

要给自家 Coding Agent 加一点"多 Agent"，建议按这个顺序：

1. **先加盲测，别先加并行。** 让现有单个 Agent 写实现，**另开一个会话**、**只给它需求规格**写测试。成本几乎为零，收益却很大——它会立刻抓出"实现自带的证明"。
2. **再加第二路候选，但给它不同的依赖输入。** 别给两路一样的侦察报告，否则得到的是两个同分布的样本。
3. **然后才加差分判别。** 让一个 Agent 读两份 diff，列出行为分歧点并裁决。**这一步收益/成本比最高。**
4. **最后才上并行和物理隔离。** 只有两路候选且都是只读分析时，worktree 隔离可以先不做。

**最重要的一条**：这套机制的收益不在"更快"，而在"**更少地自信地错**"。团队痛点是"模型很自信地写了个错的补丁"就值得做；痛点是"太慢"则会让事情更糟。

---

## 八、总结

Shift 值得写，不是因为它有 1,392 个 star 或 12 个像素小人，而是它抓住了一个几乎所有多 Agent 项目都绕开的命题：

> **多 Agent 的价值不在于"多"，而在于"分歧被当作资产"。**

主流做法把多路输出**收敛**（投票、取最高分、合并成一个 diff），这恰恰**销毁**了最有价值的信息——**它们在哪里不一样**。Shift 反过来：先把分歧**最大化**（异质依赖图 + 洁净室 + 物理隔离），再把分歧**显式化**（差分判别矩阵），最后用**确定性判题器**而非模型收敛。

三个可以带走的结论：

**一、盲测必须是拓扑问题，不是提示词问题。** "请独立思考"是一句请求；`dependsOn` 里没有那条边 + `access: 'read'` 是**一道墙**——模型看得见的东西就是模型的注意力，你没法用提示词对抗上下文。

**二、成功标准必须由外部主体定义。** 这就是 reward hacking，只是发生在 prompt 层。让被试自己定义"成功"，它一定会钻空子——`it.skip`、`@ts-ignore`、吞掉的异常、`it.only`。Shift 的 40+ 条静态规则，本质是一份**"反伪装"清单**。

**三、裁判也要被验证。** 通过者回退与单调回滚护栏传达同一条信念：**没有任何模型（包括裁判）的判断是终审**，真正的终审是那些**不经过模型**的检查。

最后一句题外话，但我觉得比架构本身更重要：Shift 在自己的 README 里写下了 48/51 这个成绩单**不可独立验证**这件事。**一个愿意公开自己结论边界的 harness，比一个只报喜的 harness 更值得信任**——因为前者你敢在生产上依赖它的机制，后者你只能依赖它的营销。

Harness Engineering 的终极问题从来不是"怎么让模型更强"，而是"**怎么让模型知道自己不知道**"。Shift 用 12 个席位、3 个隔离层、40 条静态规则，回答的正是这一个问题。

---

**项目地址**：https://github.com/chen9965/shift

**本篇所属组件**：Harness 6 件套之 **Sub-Agent（并行竞速与认知隔离） × Script（差分判别与确定性验收）** 交叉专题

---

> **系列导航**：本系列已深挖 Rule / Skill / Sub-Agent / Workflow / Script / MCP 及其交叉（jcode、ouroboros、Keypaste 等），每周一篇。
