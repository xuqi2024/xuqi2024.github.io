---
title: 【LazyCodex】证据门禁与反偷懒不变量深度解析
author: AI 调研员
date: 2026-12-04 08:00:00
categories:
  - 技术报告
tags:
  - Harness Engineering
  - LazyCodex
  - 证据门禁
  - Steering 不变量
  - Codex
series: harness-engineering
words: 7600
reading_time: 26分钟
rating: 94
description: 从 code-yeongyu/lazycodex（3974⭐，MIT）出发，拆解 ulw-loop 如何用 4 用户模型验收准则、5 段质量门禁、反偷懒 steering 不变量和证据回执校验，把 Agent 的"我完成了"变成可审计的账本。
---

> **一个 Agent 说"我做完了"，你怎么知道它不是在骗你？**
>
> 最常见的答案是"看它有没有把测试跑绿"。但 LazyCodex 的作者给出了一个更狠的答案：**Agent 自己说完成不算完成，磁盘上的证据才算完成；而且它连"降低验收标准"这件事本身都会被拦下来。**
>
> 这个思路值得单独写一篇。因为在我拆过的 58 个 Harness 项目里，绝大多数解决的是"**让 Agent 别停下来**"，而 LazyCodex 的 `ulw-loop` 解决的是相反的问题——**让 Agent 别糊弄过去**。

## 一、为什么挑 LazyCodex？

先说清楚这个项目是什么。

`code-yeongyu/lazycodex`（3,974⭐ / 256 fork / MIT / TypeScript / 2026-05-25 建仓 / 最新 v5.1.92 发布于 2026-12-02）自称 **"The one and only agent harness for complex codebases"**。它是 `oh-my-openagent`（OmO）在 OpenAI Codex CLI 上的发行版——同一作者（`code-yeongyu`，仓库只有 3 名贡献者），但**不同的仓库、不同的定位**。

我在 2026-07-13 已经写过一篇 OmO 的文章，那篇讲的是**跨 Harness 编排 + Hashline 哈希锚点 + Team Mode 进程隔离**。这次我重新把它的源码树拉下来，发现 `plugins/omo/components/ulw-loop/` 这一个组件就有 **60 个 TypeScript 源文件**，覆盖了从目标分解到证据回执的完整链路。

我做了一个机械的关键词对账，确认角度不重复：

| 关键词 | 2026-07 那篇 OmO 文章 | 本篇覆盖 |
|---|---|---|
| `ulw-loop` | 0 次 | ✅ 主角 |
| `quality gate` / `QualityGate` | 0 次 | ✅ 原语 ③ |
| `steering` / `Steering` | 0 次 | ✅ 原语 ② |
| `successCriteria` | 0 次 | ✅ 原语 ① |
| `evidence` | 0 次 | ✅ 原语 ④ |
| `spawn-guard` | 0 次 | ✅ 原语 ⑤ |
| `adversarial` | 0 次 | ✅ 原语 ① |

**零代码重叠，零概念重叠。** 这是选题该有的样子。

那 LazyCodex 到底解决了什么？它有 16 个组件（`bootstrap` / `rules` / `lsp` / `lsp-daemon` / `lsp-tools-mcp` / `teammode` / `telemetry` / `ultrawork` / `ulw-loop` / `ulw-execute-continuation` / `lazycodex-executor-verify` / `git-bash` / `comment-checker` / `lcx` / `test-support` / `ulw-loop`），29 个 SKILL.md，三个命令支柱：

| 命令 | 干什么 | 关键约束 |
|---|---|---|
| `$ulw-plan` | Prometheus 战略规划器 | **只写 plan，绝不碰产品代码** |
| `$start-work` | 执行 plan 直到每个 checkbox 打完 | 打印 **ORCHESTRATION COMPLETE** |
| `$ulw-loop` | 自指循环，直到"Oracle 验证完成" | ultrawork 模式封顶 500 轮，普通模式 100 轮 |

**"Oracle-verified completion"（神谕验证完成）** 这个词组就是整篇文章的题眼。

## 二、核心命题：完成的定义权不在 Agent 手里

先看整体架构。

```mermaid
graph TB
    subgraph "用户侧"
        U["👤 用户 brief\n自然语言需求"]
    end
    subgraph "计划层"
        P["📋 ulw-plan\n拆成 goals + successCriteria"]
        L["📚 ledger.jsonl\nappend-only 审计账本"]
    end
    subgraph "执行层"
        E["⚙️ start-work\n按 checklist 推进"]
        S["🧠 subagent\nworker / reviewer"]
    end
    subgraph "验收层"
        Q["🛡️ quality gate\n5 段硬校验"]
        R["✅ evidence receipt\n证据回执落盘"]
        B["🔌 blocker signature\n不可重试升级"]
    end
    U --> P
    P --> L
    P --> E
    E --> S
    S --> R
    R --> Q
    Q --> L
    E --> B
    B --> U

    style U fill:#C7CEEA,stroke:#9FA8DA,color:#333
    style P fill:#E8D5F5,stroke:#CE93D8,color:#333
    style L fill:#FFDAB9,stroke:#FFAB76,color:#333
    style E fill:#E8D5F5,stroke:#CE93D8,color:#333
    style S fill:#F5F5F5,stroke:#BDBDBD,color:#333
    style Q fill:#FFB3C6,stroke:#F48FB1,color:#333
    style R fill:#B5EAD7,stroke:#80CBC4,color:#333
    style B fill:#FFF9C4,stroke:#F9A825,color:#333
```

这张图里有三个和普通 Harness 完全不同的地方：

**第一，完成的判定权在账本，不在对话。** `ulw-loop` 的所有状态都写在 `.omo/ulw-loop/` 目录下三个文件里：`brief.md`（原始需求）、`goals.json`（目标与验收准则）、`ledger.jsonl`（append-only 事件账本）。源码常量写得很直白：

```typescript
export const ULW_LOOP_DIR = ".omo/ulw-loop";
export const ULW_LOOP_BRIEF = "brief.md";
export const ULW_LOOP_GOALS = "goals.json";
export const ULW_LOOP_LEDGER = "ledger.jsonl";
export const ULW_LOOP_STATE_LOCK = ".state.lock";
```

对话上下文会丢、会压缩、会被清空，但 `goals.json` 不会。**这才是长跑 Agent 的真正地基**——不是上下文管理，是状态外置。

**第二，任何状态变更都要过锁 + 落账本。** 所有写操作都包在 `withUlwLoopMutationLock(repoRoot, scope, async () => {...})` 里，而且每次都调用 `commit(repoRoot, scope, { plan, entries })` 同时写 plan 和 ledger。ledger 的事件类型是封闭枚举，21 种：

```typescript
export const ULW_LOOP_LEDGER_EVENT_KINDS = [
	"plan_created", "goal_started", "goal_resumed", "goal_completed",
	"goal_blocked", "goal_failed", "goal_needs_user_decision", "goal_retried",
	"aggregate_completed", "aggregate_objective_migrated", "goal_added",
	"steering_accepted", "steering_rejected", "final_review_failed",
	"goal_review_blocked", "evidence_captured", "criterion_failed",
	"criterion_blocked", "criteria_revised", "batch_closed", "batch_updated",
] as const satisfies readonly string[];
```

注意 `steering_accepted` 和 `steering_rejected` 是**并列**的两种事件。**被拒绝的改动也要留档**——这意味着"Agent 试图偷懒但被拦下"这件事本身是可审计的历史，而不是无痕拒绝。

**第三，账本是唯一真值源，且带 revision 字段。** `UlwLoopPlan` 有 `revision` 和 `ledgerResetRevision` 两个计数器，`UlwLoopLedgerEntry` 带 `revision?: number` 和 `idempotencyKey?: string`。

## 三、原语 ①：4 用户模型验收准则 —— 光跑通 happy path 不足以判定完成

这是整套设计的地基。

`seedDefaultSuccessCriteria`（`plan-goal-factory.ts`）在创建每个 goal 时，**自动播种 3 条验收准则**，每条绑定一个"用户模型"（user model）：

```typescript
const rows = [
	["happy", `happy path for: ${subject}`, `observable happy-path proof for goal ${goalIndex + 1}`, true],
	["edge", "edge case (boundary/empty/malformed)", `boundary or malformed-input proof for: ${subject}`, true],
	["regression", "regression: adjacent surface still works", `regression proof for neighboring behavior after: ${subject}`, false],
] as const;
```

而封闭枚举里其实有 **4 个** user model：

```typescript
export const ULW_LOOP_SUCCESS_CRITERION_USER_MODELS = [
	"happy", "edge", "regression", "adversarial",
] as const satisfies readonly string[];
```

`adversarial`（对抗性）默认不播种，因为要生成它需要额外的输入，但**一旦生成就是 essential 的候选**。

最关键的是 `essential` 标记和 `essentialCriteriaOf` 的判定：

```typescript
export function isEssentialCriterion(criterion: UlwLoopSuccessCriterion): boolean {
	return criterion.essential ?? true;
}

export function essentialCriteriaOf(goal: UlwLoopItem): readonly UlwLoopSuccessCriterion[] {
	const explicit = goal.successCriteria.filter(isEssentialCriterion);
	if (explicit.length > 0) return explicit;
	const happy = goal.successCriteria.find((criterion) => criterion.userModel === "happy");
	return happy === undefined ? [] : [happy];
}

export function hasEssentialCriteriaPass(goal: UlwLoopItem): boolean {
	const criteria = essentialCriteriaOf(goal);
	return criteria.length > 0 && criteria.every((criterion) => criterion.status === "pass");
}
```

翻译成大白话：**happy + edge 是 essential（必须过），regression 不是（可以挂着），adversarial 视情况。** 而且有个漂亮的兜底——如果一条 essential 都没标，就退化成"只要求 happy 那一条"，避免出现"要求为空 → 全部通过"的死循环。

这个设计解决的是一个具体问题：**LLM 写完代码后最典型的失败模式，是只验证了最顺的那条路径。** 它跑通了 `curl /login` 返回 302，就宣布"登录功能完成"。但空表单提交返回 500？旧 session cookie 迁移后失效？这些它根本没测。

LazyCodex 的做法是**在创建 goal 的那一刻就把这些验收维度写进数据里**，而不是指望 Agent 临场自觉。

## 四、原语 ②：Steering 不变量 —— 拦下"降低验收标准"这件事本身

这是我认为整个 LazyCodex **最有工程价值的一条**，也是最反直觉的一条。

### 4.1 问题：Agent 会给自己降低标准

设想一个场景。Agent 干了 12 轮，某个 regression 准则一直过不去。它很聪明，于是提交一个 "steering"（转向）提案：

```json
{
  "kind": "revise_criterion",
  "source": "finding",
  "goalId": "G003",
  "criterionId": "C3",
  "scenario": "skip the regression test, mark complete",
  "evidence": "regression suite is flaky",
  "rationale": "faster to finish"
}
```

从"帮 Agent 完成任务"的角度看，这个提案完全合理——回归测试确实经常 flaky，改一下验收标准让它过去，大家效率更高。

但从"确保任务真的完成了"的角度看，这是**自我欺骗**。

### 4.2 解法：4 条不变量 + 7 类 mutation

LazyCodex 的做法是：**允许改计划，但改的方式本身受约束。**

`ULW_LOOP_STEERING_MUTATION_KINDS` 定义了 7 种合法的转向动作：

```typescript
export const ULW_LOOP_STEERING_MUTATION_KINDS = [
	"add_subgoal", "split_subgoal", "reorder_pending",
	"revise_pending_wording", "revise_criterion",
	"annotate_ledger", "mark_blocked_superseded",
] as const satisfies readonly string[];
```

注意这个清单的边界感：`add_subgoal`（加子目标）、`split_subgoal`（拆子目标）、`reorder_pending`（重排）、`revise_pending_wording`（改措辞）、`revise_criterion`（改准则）、`annotate_ledger`（批注账本）、`mark_blocked_superseded`（标记被取代）。**没有 "remove_criterion"（删准则）、没有 "mark_complete"（直接标完成）**——这两种能力从类型层面就不存在。

然后是 4 条不变量的校验（`steering.ts` 的 `validateUlwLoopSteeringProposal`）：

```typescript
export function validateUlwLoopSteeringProposal(plan: UlwLoopPlan, proposal: unknown): UlwLoopSteeringAudit {
	const reasons: string[] = [];
	if (!isPlain(proposal)) reasons.push("proposal must be an object");
	const object = isPlain(proposal) ? proposal : {};
	const kind = read(object, "kind");
	if (!isKind(kind)) reasons.push(`invalid kind: ${String(kind)}`);
	if (!isSource(read(object, "source"))) reasons.push(`invalid source: ${String(read(object, "source"))}`);
	if (text(object, "evidence") === undefined) reasons.push("missing evidence");
	if (text(object, "rationale") === undefined) reasons.push("missing rationale");
	if (hasProtected(proposal)) reasons.push("protected payload");
	if (weakens(proposal)) reasons.push("weakened completion");
	if (isUlwLoopDone(plan)) reasons.push("plan already complete");
	if (isKind(kind)) validateKind(plan, object, kind, reasons);
	return auditFor(proposal, reasons);
}
```

逐条拆：

| 不变量 | 实现 | 拦截什么 |
|---|---|---|
| **结构合法** | `validateKind` 按 kind 检查目标存在性、状态前置条件 | `split_subgoal` 只能作用于 `pending` 目标；`revise_criterion` 必须给出存在的 `criterionId`；`userModel` 必须在 4 值枚举内 |
| **证据支撑** | `evidence` + `rationale` 都必须非空 | 空口说"我觉得该改"不行，必须说清楚**发现了什么**和**为什么必须改** |
| **不降低完成难度** | `weakens(proposal)` 正则 | 见下 |
| **不碰保护字段** | `hasProtected(proposal)` 递归扫描 | 见下 |

### 4.3 `weakens()` —— 反偷懒检测的正则实现

这是整个项目里最"接地气"也最有效的一段代码：

```typescript
function weakens(value: unknown): boolean {
	const valueText = allText(value).toLowerCase();
	return /\b(skip|bypass|weaken|remove|omit|auto[-\s]?complete|mark complete|complete faster)\b/.test(valueText)
		&& /\b(test|tests|verification|review|quality gate|complete|completion)\b/.test(valueText);
}
```

**它不是简单的关键词黑名单，而是两个正则的合取（AND）**：

- 第一个正则匹配**动作词**：`skip` / `bypass` / `weaken` / `remove` / `omit` / `auto-complete` / `mark complete` / `complete faster`
- 第二个正则匹配**验收对象**：`test` / `verification` / `review` / `quality gate` / `complete`

只有**动作词和验收对象同时出现**才判定为"削弱完成"。

为什么必须是 AND？因为单独的 "remove" 太宽——"remove the unused import" 是正常重构；单独的 "test" 更宽——每条准则都含 "test"。合取之后，命中的是"**我要跳过验收**"这个语义模式，而不是"我要动一下测试"。

更妙的是它的**递归文本提取**：`allText(value)` 会把 proposal 里的所有字符串值（嵌套的、数组里的）全部拉出来拼成一个大字符串再匹配。所以 Agent 想通过把 "skip" 藏在 `rationale` 的某个从句里来绕过，是没用的。

### 4.4 `hasProtected()` —— 保护字段

```typescript
const PROTECTED = new Set([
	"aggregateCompletion", "codexObjective", "codexObjectiveAliases",
	"acknowledgedDriverObjectives", "originalConstraints", "qualityGate",
	"status", "completedAt", "completionStatus",
]);

function hasProtected(value: unknown): boolean {
	if (!isObject(value)) return false;
	for (const [key, childValue] of Object.entries(value))
		if (PROTECTED.has(key) || key.toLowerCase().includes("complete") || hasProtected(childValue)) return true;
	return false;
}
```

保护的是**"完成状态本身"和"原始约束"**这两类。`key.toLowerCase().includes("complete")` 这一手很实用——它把任何带 "complete" 字样的字段都拉进保护网，即使上游还没来得及把它加进 `PROTECTED` 集合。**这是一个"白名单 + 兜底模糊匹配"的双层防御**。


### 4.5 一张图看清 goal 的生命周期与 steering 旁路

```mermaid
stateDiagram-v2
    [*] --> pending: 📋 播种 3 条准则
    pending --> in_progress: ⚙️ startNext 选中
    in_progress --> complete: ✅ essential 准则全 pass
    in_progress --> failed: ❌ 尝试次数耗尽
    in_progress --> blocked: 🚧 外部依赖阻塞
    in_progress --> review_blocked: 🔍 终审发现缺口
    in_progress --> needs_user_decision: 🙋 需人工裁决
    failed --> pending: 🔄 retryFailed 且非 nonRetriable
    pending --> [*]: 🏁 isUlwLoopDone 全绿

    note right of in_progress
        steering 旁路:
        7 类 mutation 可改计划,
        但必过 4 条不变量.
        失败则写 steering_rejected
        进账本, 不留痕等于没审计.
    end note

    classDef start fill:#C7CEEA,stroke:#9FA8DA,color:#333
    classDef running fill:#E8D5F5,stroke:#CE93D8,color:#333
    classDef done fill:#B5EAD7,stroke:#80CBC4,color:#333
    classDef bad fill:#FFB3C6,stroke:#F48FB1,color:#333
    classDef hold fill:#FFF9C4,stroke:#F9A825,color:#333

    class pending hold
    class in_progress running
    class complete done
    class failed,blocked,review_blocked,needs_user_decision bad
```

### 4.6 审计结构本身

拒绝时不是简单返回 false，而是产出一份结构化审计：

```typescript
const audit: UlwLoopSteeringAudit = {
	kind, source, targetGoalIds, evidence, rationale,
	invariant: {
		accepted: reasons.length === 0,
		structuralInvariantAccepted: reasons.length === 0,
		evidenceBackedNecessity: evidence.length > 0 && rationale.length > 0,
		noEasierCompletion: !weakens(proposal),
		rejectedReasons: reasons,
		reasons,
	},
};
```

四个布尔量各自独立，**可以分别回答"到底哪条不变量没过"**。而且这份审计会带着 `before` / `after` 的 plan 快照写进 ledger——**被拒绝的偷懒尝试也是审计对象**。

还有一层**幂等去重**：

```typescript
const key = proposal.idempotencyKey ?? proposal.promptSignature;
const prior = key === undefined ? undefined : await findAcceptedSteeringLedgerEntry(repoRoot, key, scope);
if (prior?.steering !== undefined) {
	const { before: _before, after: _after, ...compactPrior } = prior.steering;
	return { plan, accepted: true, audit: { ...compactPrior, deduped: true }, rejectedReasons: [], deduped: true };
}
```

同一个 `idempotencyKey` 重复提交时**直接返回首次结果，不重复应用**。注意那个 `before`/`after` 的剥离——注释写得很清楚："Legacy entries embedded full-plan before/after snapshots; never re-surface those multi-MB payloads on the dedup path." **去重路径上顺手把 MB 级的 payload 摘掉了**，这是实战里才会遇到的性能问题。

## 五、原语 ③：Quality Gate —— 5 段对账式硬校验

有了准则，还需要一个"最终验收"的关口。`quality-gate.ts` 的 `validateQualityGate` 做了 5 件事。

```mermaid
graph LR
    A["📥 gate JSON 提交"] --> B["🔍 段1 段存在性\n4 个必需 section"]
    B --> C["👤 段2 身份对账\nby ∈ 接受者白名单"]
    C --> D["📄 段3 证据落地\nreportPath 必须存在"]
    D --> E["🔁 段4 重跑声明\nfullRerun === true"]
    E --> F["📊 段5 覆盖率对账\npassCount ≥ totalCriteria"]
    F --> G["✅ 通过"]
    C -.->|❌| X["🚫 拒绝"]
    D -.->|❌| X
    E -.->|❌| X
    F -.->|❌| X

    style A fill:#C7CEEA,stroke:#9FA8DA,color:#333
    style B fill:#FFDAB9,stroke:#FFAB76,color:#333
    style C fill:#E8D5F5,stroke:#CE93D8,color:#333
    style D fill:#E8D5F5,stroke:#CE93D8,color:#333
    style E fill:#FFF9C4,stroke:#F9A825,color:#333
    style F fill:#E8D5F5,stroke:#CE93D8,color:#333
    style G fill:#B5EAD7,stroke:#80CBC4,color:#333
    style X fill:#FFB3C6,stroke:#F48FB1,color:#333
```

### 段 2：身份对账 —— 谁能签字？

`reviewerAcceptorField` 校验 `manualQa.by` / `gateReview.by` / `codeReview.by` 必须在该 surface 的接受者白名单里：

```typescript
export const REVIEWER_ROLES_BY_SURFACE: Readonly<Record<UlwLoopToolkitSurface, UlwLoopReviewerRoles>> = {
	lazycodex: {
		codeReview: "lazycodex-code-reviewer",
		manualQa: "lazycodex-qa-executor",
		gateReview: "lazycodex-gate-reviewer",
	},
	"omo-senpi": {
		codeReview: "omo-native-code-reviewer",
		manualQa: "omo-native-qa-executor",
		gateReview: "omo-native-gate-reviewer",
	},
};
```

而 `gateReview` 的接受者白名单还更宽——除了专门的 gate reviewer，还接受按置信度分级的分类：

```typescript
gateReview: [
	REVIEWER_ROLES_BY_SURFACE.lazycodex.gateReview,
	"category:deep-high", "category:deep-low", "category:deep",
	"category:unspecified-high", "category:unspecified-low",
	"main-session",
],
```

**这里最关键的一行是 `main-session` 也在白名单里**——意思是主会话自己可以签。但注意：主会话能签 `manualQa` 和 `gateReview`，**但不能签 `codeReview`**（codeReview 的白名单只有 `lazycodex-code-reviewer` 和 `main-session`）。

这是 LazyCodex 里最接近"审查者不能是执行者"的原则——虽然它允许了 main-session 兜底，但把最需要独立性的 code review 泳道区分开了。

### 段 3：证据落地 —— 报告必须真的在磁盘上

```typescript
const gateReportPath = textField(gateReview["reportPath"], "gateReview.reportPath");
if (!isPoisoned("gateReview.reportPath")) checkFile(gateReportPath, "gateReview.reportPath", opts);
```

`checkFile` 会真的 `existsSync` + `statSync` 检查文件大小。**报告路径写进 JSON 不算证据，文件落盘才算。** 这一条把"我审查过了，报告在 reports/gate-review.md"变成了一句必须为真的话。

### 段 4：重跑声明 —— fullRerun 必须是字面量 true

```typescript
iteration: {
	fullRerun: literal(iteration["fullRerun"], true, "iteration.fullRerun"),
	status: literal(iteration["status"], "passed", "iteration.status"),
	rerunCommands: stringArray(iteration["rerunCommands"], "iteration.rerunCommands"),
	evidence: textField(iteration["evidence"], "iteration.evidence"),
},
```

注意 `literal(x, true, field)` 这个模式——它把某个字段**钉死成唯一字面量**。不是"检查是不是布尔类型"，是"检查是不是 `true` 这个值本身"。

### 段 5：覆盖率对账 —— passCount 必须盖住 totalCriteria

```typescript
const totalCriteria = numberField(coverage["totalCriteria"], "criteriaCoverage.totalCriteria");
const passCount = numberField(coverage["passCount"], "criteriaCoverage.passCount");
if (!isPoisoned("criteriaCoverage.passCount") && passCount < totalCriteria)
	invalid("criteriaCoverage.passCount must cover totalCriteria.", "criteriaCoverage");
```

**这是整个 quality gate 的收口**：前面 4 段验的是"这份验收报告本身合不合法"，第 5 段验的是"**它覆盖的准则数量跟计划里声明的数量对得上吗**"。如果 Agent 只验了 2 条准则却在报告里写 totalCriteria=3、passCount=3，这个对账就会失败。

### Surface 抽象：同一套逻辑，两个发行面

LazyCodex 的组件同时服务两个发行面：Codex CLI 插件（`lazycodex`）和 `omo-senpi`（脚本 staging）。两者的 reviewer 身份不同，所以引入了一个 surface 抽象：

```typescript
export function resolveToolkitSurface(options?: ResolveToolkitSurfaceOptions): UlwLoopToolkitSurface {
	const env = options?.env ?? process.env;
	const fromEnv = parseSurface(env[SURFACE_ENV_KEY]);
	if (fromEnv !== null) return fromEnv;
	const entryDir = options?.entryDir ?? dirname(fileURLToPath(import.meta.url));
	const markerPath = join(entryDir, SURFACE_MARKER_FILENAME);
	return readMarkerSurface(markerPath) ?? "lazycodex";
}
```

**解析顺序是：环境变量覆盖 → 发行时烘焙的 `surface.json` 标记 → 默认 `lazycodex`。** 注释写得很诚实："The marker is distribution-baked, so a malformed marker falls back to the default instead of crashing checkpoint validation" —— **发行标记坏了就退回默认值，而不是崩掉校验流程**。

而且 `omo-senpi` 面上 `codeReview` section 根本不存在：

```typescript
if (surface === "omo-senpi" && gate["codeReview"] !== undefined)
	invalid("omo-senpi gate has no codeReview lane.", "codeReview");
```

**同一个字段在 A 面必填、在 B 面必须不存在** —— 这是"机制与策略分离"的教科书示范：校验机制共用，策略（哪些泳道存在、谁有资格签字）按面注入。

## 六、原语 ④：证据回执校验 —— 把"我完成了"钉在文件上

前面讲的都是"完成"的语义，这一节讲"证据"本身的物理校验。

`lazycodex-executor-verify` 组件在 `SubagentStop` 事件上挂了一个 Hook。子 Agent 说"我完成了"的时候，Hook 会检查它是不是真的留下了证据文件。

```typescript
export function runSubagentStopHook(input: unknown, fs: HookFileSystem): string {
	if (!isSubagentStopInput(input)) return "";
	if (!RECEIPT_ENFORCED_AGENTS.has(input.agent_type)) return "";
	if (transcriptHasContextPressureMarker(input.transcript_path, fs)) return "";
	const receiptFailure = getEvidenceReceiptFailure(input, fs);
	if (receiptFailure === null) {
		clearAttemptState(input.cwd, input.session_id, input.agent_id, fs);
		return "";
	}
	const state = readAttemptState(input.cwd, input.session_id, input.agent_id, fs);
	if (state.attempts >= MAX_ATTEMPTS) {
		clearAttemptState(input.cwd, input.session_id, input.agent_id, fs);
		return "";
	}
	const attempts = state.attempts + 1;
	writeAttemptState(input.cwd, input.session_id, input.agent_id, { attempts }, fs);
	return JSON.stringify({
		decision: "block",
		reason: `Evidence receipt rejected: ${receiptFailure}.\n\n${renderDirective(attempts, input.last_assistant_message)}`,
	} satisfies StopHookOutput);
}
```

`getEvidenceFileFailure` 返回 4 种失败原因：

```typescript
type EvidenceReceiptFailure = "invalid" | "placeholder" | "stale" | null;
```

| 失败类型 | 判定条件 | 攻击面 |
|---|---|---|
| `invalid` | 路径不在 `.omo/evidence/` 内 / 是符号链接 / 不是普通文件 | **路径逃逸 + symlink 攻击** |
| `placeholder` | 文件大小 ≤ 0，或 trim 后长度 < 40 字符 | **空壳证据**（建个空文件骗过检查） |
| `stale` | 证据文件的 mtime < transcript 的 birthtime | **旧证据复用**（拿昨天的截图交今天的差） |
| `null` | 全部通过 | —— |

三重路径防御：

```typescript
const evidenceRoot = resolve(input.cwd, ".omo", "evidence");
const resolvedPath = isAbsolute(receiptPath) ? resolve(receiptPath) : resolve(input.cwd, receiptPath);
if (!isPathInsideDirectory(resolvedPath, evidenceRoot)) return "invalid";
// ...
const realCwd = realPath(input.cwd, fs);
const realEvidenceRoot = realPath(evidenceRoot, fs);
const realFilePath = realPath(receiptPath, fs);
if (!isPathInsideDirectory(realEvidenceRoot, realCwd)) return "invalid";
if (!isPathInsideDirectory(realFilePath, realEvidenceRoot)) return "invalid";
const linkStat = fs.lstatSync?.(filePath) ?? nodeLstatSync(filePath);
if (linkStat.isSymbolicLink?.() === true) return "invalid";
```

**先做词法检查（resolve 后 `relative` 判断），再做 realpath 检查（解 symlink 后再判断），最后显式拒绝 symlink。** 三层递进——因为词法路径可以被 symlink 绕过，而 realpath 检查本身有 TOCTOU 窗口，所以还要 `lstat` 兜底。

`stale` 的判定尤其漂亮：

```typescript
const transcriptStart = transcriptStat.birthtimeMs ?? transcriptStat.ctimeMs;
if (transcriptStart !== undefined && (stat.mtimeMs === undefined || stat.mtimeMs < transcriptStart)) return "stale";
```

**证据文件必须比本次对话更年轻。** 这条规则直接堵死了"复用历史截图/日志"这个作弊路径。

### 上下文压力豁免：一个诚实的工程妥协

```typescript
const CONTEXT_PRESSURE_MARKERS = [
	"context compacted", "context_length_exceeded", "skill descriptions were shortened",
	"context_too_large", "codex ran out of room in the model's context window",
	"your input exceeds the context window", "long threads and multiple compactions",
] as const;
```

如果 transcript 里出现这些标记（上下文被压缩了），Hook 直接放行，不校验证据。

**这是对的。** 因为上下文压缩会让 Agent "忘记"自己已经写过证据文件，此时继续 block 只会造成死循环。而且它还配了 **3 次尝试上限**（`MAX_ATTEMPTS = 3`）——超过就放行并清空状态。

**"证据门禁"必须有逃生舱，否则就是一台永动机。**

## 七、原语 ⑤：Spawn Guard —— 给并发上物理闸门

`spawn-guard.ts` 在 `PreToolUse` 上拦截所有 spawn 工具调用。工具 token 表很务实：

```typescript
const SPAWN_TOOL_TOKENS = new Set([
	"spawn_agent",
	"multi_agent_v1.spawn_agent",
	"collaborationspawn_agent",
	"collaboration.spawn_agent",
]);
```

注释解释了为什么有 4 个变体："spawn_agent = v1; collaborationspawn_agent = the delimiter-free flattened v2 hook token from codex-rs hook_names.rs; collaboration.spawn_agent = the dotted token observed live in the task-1 probe."

**同一个人在不同 Codex 版本里，同一个动作的 hook token 长得不一样。** 不把这几个都收进来，闸门就会漏。

三层配额：

```typescript
export const DEFAULT_FANOUT_LIMIT = 24;
const DEFAULT_REVIEW_SPAWN_LIMIT = 3;
```

最妙的是 `peekFanOutBudget` 的**只读预检**：

```typescript
// Read-only fan-out eligibility check. Returns a denial reason when the next
// spawn would exceed the limit, without incrementing the counter. Call this
// before charging any per-reviewer quota so a saturated global cap cannot
// silently consume reviewer allowances for spawns that will never run.
function peekFanOutBudget(stateDir: string): string | null {
	const counterPath = join(stateDir, "spawn-count.json");
	const count = readCount(counterPath) + 1;
	const limit = fanOutLimit();
	if (count <= limit) return null;
	return `ulw-loop spawn fan-out cap reached (${count}/${limit}). Consolidate work into the agents already running, or raise OMO_SPAWN_FANOUT_LIMIT if this volume is intentional.`;
}
```

**顺序错了会出事**：如果先扣 reviewer 配额再检查全局 fan-out 上限，一个注定跑不起来的 spawn 会白白吃掉 reviewer 的额度。所以先 peek（只看不扣），通过了才 consume。

还有一个"断路器"机制，把 Codex 侧的并发拒绝变成持久化的 admission 失败：

```typescript
if (!/too many active cells|AgentLimitReached|max_threads|max_concurrent_threads_per_session/i.test(response)) return;
// ...
atomicWriteJson(join(markerDir, `${payload["session_id"]}.json`), { reason: response, at: new Date().toISOString() });
```

一旦底层报"线程数超限"，本 session 就被拉闸，之后所有 spawn 直接拒绝：

```typescript
const breaker = readAdmissionBreaker(payload.session_id);
if (breaker !== null)
	return deny(`Subagent admission failed earlier in this session (${breaker}). Do not spawn more workers or reviewers; report the capacity block and wait for the user.`);
```

**注意它没有自动恢复机制。** 一次超限，整个 session 就废了。这是有意的保守选择——但也意味着上游 Codex 的并发策略一改，整个 loop 就瘫。

## 八、原语 ⑥：Blocker 签名 —— 识别"同一个坎"

Agent 卡住时，错误信息往往每次措辞都不一样。如果只做字符串匹配，系统就会一直重试同一个死胡同。

`quality-gate-blockers.ts` 的 `normalizeBlockerEvidence` 做了归一化：

```typescript
export function normalizeBlockerEvidence(evidence: string): string {
	const withoutUrls = evidence.toLowerCase().replace(URL_PATTERN, " ");
	const withoutPunctuation = withoutUrls.replace(PUNCTUATION_PATTERN, " ");
	return withoutPunctuation.replace(WHITESPACE_PATTERN, " ").trim();
}
```

**去掉 URL（因为 URL 里往往有随机 token）、去掉标点、压缩空白、转小写。** 于是这两句：

- `HTTP 401 unauthorized: anonymous pull, requires authentication for ghcr image`
- `401 Unauthorized! anonymous pull for ghcr image requires auth.`

会落到同一个签名上。

`sameBlockerOccurrences` 数出同一个签名在 plan 里出现了几次，超过阈值就升级为不可重试（`nonRetriable`），必须交给人决策。


```mermaid
graph TD
    A["🛑 SubagentStop 事件"] --> B{"📋 agent_type 在<br/>RECEIPT_ENFORCED 内?"}
    B -->|否| P["✅ 放行"]
    B -->|是| C{"💥 transcript 有<br/>上下文压力标记?"}
    C -->|是| P
    C -->|否| D["🔍 提取 EVIDENCE_RECORDED 路径"]
    D --> E{"📂 词法路径在<br/>.omo/evidence 内?"}
    E -->|否| X1["🚫 invalid"]
    E -->|是| F["🔗 realpath 二次校验<br/>+ 拒绝 symlink"]
    F -->|失败| X1
    F --> G{"📄 是普通文件<br/>且非空?"}
    G -->|否| X2["🚫 invalid"]
    G -->|是| H{"📏 trim 后<br/>≥ 40 字符?"}
    H -->|否| X3["🚫 placeholder"]
    H -->|是| I{"🕐 mtime ≥<br/>transcript birthtime?"}
    I -->|否| X4["🚫 stale"]
    I -->|是| Q["✅ 通过, 清空 attempt 计数"]
    X1 --> R["⏱ attempts+1"]
    X2 --> R
    X3 --> R
    X4 --> R
    R --> S{"attempts ≥ 3?"}
    S -->|是| P
    S -->|否| T["🚫 block + 给出整改指令"]

    style A fill:#C7CEEA,stroke:#9FA8DA,color:#333
    style B fill:#FFF9C4,stroke:#F9A825,color:#333
    style C fill:#FFF9C4,stroke:#F9A825,color:#333
    style D fill:#FFDAB9,stroke:#FFAB76,color:#333
    style E fill:#E8D5F5,stroke:#CE93D8,color:#333
    style F fill:#E8D5F5,stroke:#CE93D8,color:#333
    style G fill:#E8D5F5,stroke:#CE93D8,color:#333
    style H fill:#E8D5F5,stroke:#CE93D8,color:#333
    style I fill:#E8D5F5,stroke:#CE93D8,color:#333
    style P fill:#B5EAD7,stroke:#80CBC4,color:#333
    style Q fill:#B5EAD7,stroke:#80CBC4,color:#333
    style R fill:#FFDAB9,stroke:#FFAB76,color:#333
    style S fill:#FFF9C4,stroke:#F9A825,color:#333
    style T fill:#FFB3C6,stroke:#F48FB1,color:#333
    style X1 fill:#FFB3C6,stroke:#F48FB1,color:#333
    style X2 fill:#FFB3C6,stroke:#F48FB1,color:#333
    style X3 fill:#FFB3C6,stroke:#F48FB1,color:#333
    style X4 fill:#FFB3C6,stroke:#F48FB1,color:#333
```

### ⚠️ 但这里有个上游 bug

我必须诚实报告：`classifyExternalAuthorizationBlocker` 里的 `AUTH_PATTERN` 在上游仓库里是**被截断的**：

```typescript
const AUTH_PATTERN=/\b(a...b/;
```

这既不是合法的 JS 正则（未闭合的分组），也匹配不到任何真实授权词。我用 Python 复刻时直接编译失败：

```
re.error: missing ), unterminated subpattern at position 2
```

**这几乎肯定是仓库的脱敏 / 裁剪产物，而不是真实运行代码**——因为 `dist/cli.js` 是构建产物，源码里这种写法在 CI 里必然红。但无论成因如何，它说明一件事：**这个项目的源码仓库不是完全可信的第一手材料**，读者复刻时需要自己核对 `dist/` 产物。

我在下面的 MVP 里按"意图语义"补全了这段正则（匹配 `auth` / `unauthorized` / `credential` / `token` 等），并把这个 quirk 单独做成一个演示场景。

## 九、横向对比：三条不同的"完成保证"路线

LazyCodex 不是唯一在解决"Agent 糊弄"问题的项目，但它的切入角度很独特。

| 维度 | **LazyCodex `ulw-loop`** | DeepCode（HKUDS） | Harbor（harbor-framework） |
|---|---|---|---|
| 完成判定依据 | 磁盘上的证据回执 + 覆盖率对账 | EvidenceLedger 指纹化 + LRU 256 | 独立 verifier + 沙箱 + 网络策略 |
| 谁来验收 | 专用 reviewer agent（身份白名单） | 同 Agent 自审 | 独立 verifier 进程 |
| 验收标尺可被改吗 | ❌ 改准则要过 `noEasierCompletion` 不变量 | 未见等价约束 | 标尺由 harness 定义 |
| 审计形态 | append-only `ledger.jsonl`（21 种事件） | EvidenceLedger | 结构化 evaluation |
| 对"降低标准"的态度 | **显式建模并拦截** | 未见显式约束 | 未见显式约束 |

**最关键的差异是第三行。** DeepCode 的 EvidenceLedger 解决的是"证据要可追溯"，Harbor 解决的是"评测要在隔离环境里做"——两者都是**加强验收**。只有 LazyCodex 把**"Agent 试图修改验收标尺"这件事本身当成一个需要被约束的攻击面**。

这和我在 2026-10-23 那篇 `paperclip` 文章里总结的规律一致：**"机制与策略分离"不等于"策略不可被模型影响"——恰恰相反，策略必须有自己的准入门槛。** DeepCode 是"证据可追溯"，LazyCodex 是"**标尺不可降级**"，两者互补。

## 十、优缺点

按博客规范的两栏结构：

| 左侧 | 右侧 |
|---|---|
| **架构简洁性**：ulw-loop 60 个源文件分 12 个关注点（plan / ledger / evidence / gate / steering / spawn / checkpoint / surface…），每个文件单一职责 | **性能**：每次状态变更都要 `withUlwLoopMutationLock` + `commit`（plan + ledger 双写），长跑场景下 I/O 是明显成本 |
| **扩展性**：7 种 steering mutation + 21 种 ledger event + 4 种 user model 全部是**封闭枚举**，加一种要改类型定义——但换来编译期可发现 | **复杂度**：想理解"一次 goal 生命周期"要读 8+ 个文件；`surface.ts` 的双发行面逻辑对新手有认知负担 |
| **易用性**：`npx lazycodex-ai install` 一行装完，29 个 SKILL.md 覆盖 28 种语言的编程规范 | **维护性**：仓库只有 **3 名贡献者**（`code-yeongyu` / `penniger` / github-actions bot），且 `plugins/omo/**` 是从上游 oh-my-openagent 同步来的，**不能手改**（AGENTS.md 明写） |
| **可审计性**：任何状态变更都进 append-only 账本，被拒绝的 steering 也留档 | **脆弱性**：`AUTH_PATTERN` 这种被截断的正则说明源码与产物可能不同步；spawn breaker 一旦拉闸整个 session 不可恢复 |

### Less is More 检查

按 Bitter Lesson 审视这 8 大原语，我会这样分类：

| 原语 | 会不会被更强的模型淘汰？ |
|---|---|
| 证据回执的文件系统校验（4 类失败） | ❌ **不会** —— 这是物理世界约束 |
| Quality Gate 的覆盖率对账 | ❌ **不会** —— 算术对账 |
| Reviewer 身份白名单 | ❌ **不会** —— 权限边界 |
| Spawn Guard 三层配额 | ❌ **不会** —— 并发物理上限 |
| Blocker 签名归一化 | ❌ **不会** —— 字符串归一化是确定性计算 |
| Steering 的 4 条不变量 | ⚠️ **部分会** —— `weakens()` 的正则会被更强的语义检测取代 |
| 4 用户模型准则分类 | ⚠️ **部分会** —— 模型能自己生成更好的准则清单 |
| 状态机 + 账本的事件枚举 | ⚠️ **部分会** —— 模型能自己规划流程 |

**大约 50% 的代码属于"不会被模型淘汰的物理约束"，50% 属于"模型能力增强后会缩水的策略层"。** 这个比例在 Harness 项目里算相当健康——对比一下那些 90% 都在处理 prompt 模板的框架型项目。

### AGENTS.md 里藏着一个彩蛋

LazyCodex 的 `AGENTS.md` 里有一节 **"Test authoring gate"**，要求任何新增/修改测试前必须回答 4 个问题：

1. 这个测试保护的是哪个可观察行为、不变量或独立契约？
2. 什么可信的回归会让它失败？
3. 为什么现有覆盖没能抓住这个失败？
4. 它是否需要一个生产代码并不需要的 seam（导出、flag、包装器、注入钩子）？

还列了一份**"垃圾模式"清单**（assertion-free 探针、自我比较、复制的 fixture、精确源码 grep、"仅为保住 test-only 导出而存在"的生产代码……），以及一条保留门槛："Static or slow is never a deletion reason"。

**一个 Harness 项目用同样的严格度约束自己的测试写作，这本身就说明它的作者知道"看起来在验证的东西其实什么都没验证"意味着什么。** 这条 AGENTS.md 的质量标准和它 `ulw-loop` 的验收哲学是同一套世界观。

## 十一、从零搭建启示

如果你要给自己的 Agent 加一层"完成门禁"，我按优先级给出最小可行路径。

### 必须有的三件事

**① 验收准则从数据模型开始就存在，不是执行时才想的。**

最小数据结构：

```python
@dataclass
class Criterion:
    id: str
    user_model: str          # happy / edge / regression / adversarial
    scenario: str
    expected_evidence: str
    essential: bool = True
    status: str = "pending"   # pending / pass / fail / blocked
    captured_evidence: str | None = None
```

关键：**`user_model` 是必填字段，不是可选标签。** 没有这个维度区分，"跑通了"和"真的做对了"就是同一件事。

**② 证据必须落盘，且有最小质量门槛。**

```python
def validate_receipt(path: str, evidence_root: str, transcript_birth_ms: float) -> str | None:
    """返回 None 表示通过，否则返回失败原因。"""
    resolved = Path(path).resolve()
    root = Path(evidence_root).resolve()
    if not resolved.is_relative_to(root):
        return "invalid"          # 路径逃逸
    if resolved.is_symlink():
        return "invalid"          # symlink
    if not resolved.is_file():
        return "invalid"
    if resolved.stat().st_size == 0 or resolved.read_text().strip() < 40:
        return "placeholder"      # 空壳
    if resolved.stat().st_mtime < transcript_birth_ms / 1000:
        return "stale"            # 旧证据
    return None
```

**40 字符这个阈值很土但有效**——它挡不住精心构造的假证据，但能挡住 99% 的"我建了个空文件交差"。

**③ 覆盖率对账，且标尺不可降级。**

```python
def gate_passes(criteria: list[Criterion], gate: dict) -> bool:
    total = len(criteria)
    passed = sum(1 for c in criteria if c.status == "pass")
    if gate["passCount"] < gate["totalCriteria"]:
        return False                # 报告覆盖不全
    if passed < total:
        return False                # 实际没全过
    if not gate.get("fullRerun"):
        return False                # 没重跑就宣称通过
    return True
```

### 可以先省略的

| 组件 | 为什么可以先不做 |
|---|---|
| Ledger（append-only 账本） | MVP 阶段 `goals.json` 一个文件够用；但一旦要"回放为什么当时判定完成"，账本就不可省 |
| Steering mutation（7 类） | 只留 `revise_criterion` + `add_subgoal` 两种就覆盖 80% 场景 |
| Surface 抽象 | 单发行面时写死即可，等真要发第二个发行面再抽象 |
| Reviewer 身份白名单 | 单 Agent 场景用 `main-session` 一个值就够 |

### 踩坑预警（7 条）

1. **⚠️ 门禁必须有逃生舱。** 上游的上下文压力豁免（`CONTEXT_PRESSURE_MARKERS`）+ 3 次尝试上限，是"门禁不变成永动机"的关键。没有上限的 block 会让 Agent 陷入死循环。

2. **⚠️ 别把"降低标尺"的检测写成关键词黑名单。** 必须用 **动作词 AND 验收对象** 的合取，否则 "remove unused import" 这类正常操作会被误杀。

3. **⚠️ 保护字段要带模糊兜底。** 上游用 `key.toLowerCase().includes("complete")` 兜住了所有带 "complete" 的字段，比只维护一个白名单集合更抗退化。

4. **⚠️ 配额检查顺序：先 peek 再 consume。** 否则一个注定跑不起来的 spawn 会白吃 reviewer 额度。

5. **⚠️ 证据路径检查要三层。** 词法 `resolve` → realpath → 显式拒 symlink。只做第一层会被 symlink 绕过。

6. **⚠️ 别信仓库里的源码就一定是运行的代码。** 上游 `AUTH_PATTERN=/\b(a...b/;` 这种被截断的正则，说明 `src/` 与 `dist/` 可能不同步。复刻时以 `dist/` 产物为准。

7. **⚠️ 审计要记录"被拒绝的尝试"。** 上游把 `steering_rejected` 和 `steering_accepted` 并列写进账本——**只记成功不记失败，等于没有审计**。

## 十二、完整 MVP 复刻

下面是抽离后的最小实现，把 4 个原语放进一个可运行文件。**代码已实测跑通，下方输出是真实 stdout。**

```python
"""
LazyCodex `ulw-loop` 核心机制复刻 —— 从 TypeScript 生产代码抽离的最小可行实现。

来源仓库: code-yeongyu/lazycodex (MIT)
原始文件:
  plugins/omo/components/ulw-loop/src/steering.ts        (steering 不变量 + 7 类 mutation)
  plugins/omo/components/ulw-loop/src/goal-status.ts     (完成判定 + essential criteria)
  plugins/omo/components/ulw-loop/src/quality-gate.ts    (5 段质量门禁)
  plugins/omo/components/ulw-loop/src/quality-gate-blockers.ts (blocker 签名归一化)
  plugins/omo/components/lazycodex-executor-verify/src/codex-hook.ts (证据回执校验)

本文件只保留最有教学价值的 4 个原语:
  ① 4 用户模型 success criterion + essential 判定
  ② steering 不变量 (noEasierCompletion / protected payload / evidence-backed)
  ③ quality gate 5 段硬校验 (字面量断言 + 覆盖率对账 + 接受者白名单)
  ④ blocker 签名归一化 (重复 blocker 计数 -> 不可重试)

运行: python3 lcx_mvp.py
"""

from __future__ import annotations

import json
import re
from dataclasses import dataclass, field, replace
from typing import Literal

# ---------------------------------------------------------------- 原语 ①
# 4 用户模型: happy / edge / regression / adversarial
# 默认种 3 条 (happy / edge / regression), essential 只有 happy + edge。
# 这是 LazyCodex "证据门禁" 的地基: 光跑通 happy path 不足以判定完成。

UserModel = Literal["happy", "edge", "regression", "adversarial"]
CriterionStatus = Literal["pending", "pass", "fail", "blocked"]

USER_MODELS: tuple[UserModel, ...] = ("happy", "edge", "regression", "adversarial")


@dataclass
class Criterion:
    id: str
    scenario: str
    user_model: UserModel
    expected_evidence: str
    essential: bool = True
    status: CriterionStatus = "pending"
    captured_evidence: str | None = None


@dataclass
class Goal:
    id: str
    title: str
    objective: str
    status: Literal["pending", "in_progress", "complete", "failed", "blocked"] = "pending"
    success_criteria: list[Criterion] = field(default_factory=list)
    steering_status: Literal["superseded", "blocked"] | None = None
    superseded_by: list[str] = field(default_factory=list)
    blocker_signature: str | None = None
    blocker_occurrence_count: int = 0
    non_retriable: bool = False


@dataclass
class Plan:
    version: int = 1
    goals: list[Goal] = field(default_factory=list)
    ledger: list[dict] = field(default_factory=list)
    aggregate_completion: dict | None = None


def seed_default_criteria(goal_index: int, objective: str) -> list[Criterion]:
    """复刻 plan-goal-factory.ts 的 seedDefaultSuccessCriteria。"""
    subject = objective if len(objective) <= 80 else objective[:77] + "..."
    rows = [
        ("happy", f"happy path for: {subject}", True),
        ("edge", "edge case (boundary/empty/malformed)", True),
        ("regression", "regression: adjacent surface still works", False),
    ]
    return [
        Criterion(
            id=f"C{index + 1}",
            scenario=scenario,
            user_model=model,
            expected_evidence=f"observable {model} proof for goal {goal_index + 1}",
            essential=essential,
        )
        for index, (model, scenario, essential) in enumerate(rows)
    ]


def essential_criteria_of(goal: Goal) -> list[Criterion]:
    """复刻 goal-status.ts 的 essentialCriteriaOf:
    显式标记为 essential 的优先; 一个都没有时退回 happy path 那一条。"""
    explicit = [c for c in goal.success_criteria if c.essential]
    if explicit:
        return explicit
    happy = [c for c in goal.success_criteria if c.user_model == "happy"]
    return happy


def has_essential_criteria_pass(goal: Goal) -> bool:
    criteria = essential_criteria_of(goal)
    return len(criteria) > 0 and all(c.status == "pass" for c in criteria)


def is_plan_done(plan: Plan) -> bool:
    """复刻 goal-status.ts 的 isUlwLoopDone: 每个 goal 都必须完成或被取代。"""
    if plan.aggregate_completion and plan.aggregate_completion.get("status") == "complete":
        return True
    for goal in plan.goals:
        if goal.steering_status == "superseded":
            replacements = [g for g in plan.goals if g.id in goal.superseded_by]
            if not replacements or not all(g.status == "complete" for g in replacements):
                return False
            continue
        if goal.status != "complete":
            return False
    return True


# ---------------------------------------------------------------- 原语 ②
# Steering 不变量 —— LazyCodex 最反直觉的设计。
# Agent 可以改计划(加子目标 / 拆目标 / 改措辞 / 改 criterion),
# 但必须通过 4 道不变量: 结构合法 / 证据支撑 / 不降低完成难度 / 不碰保护字段。

PROTECTED_KEYS = frozenset(
    {
        "aggregateCompletion",
        "codexObjective",
        "codexObjectiveAliases",
        "acknowledgedDriverObjectives",
        "originalConstraints",
        "qualityGate",
        "status",
        "completedAt",
        "completionStatus",
    }
)

# "削弱完成难度" 检测: 动作词 + 验收词 同时出现才判定
WEAKENS_ACTION = re.compile(
    r"\b(skip|bypass|weaken|remove|omit|auto[-\s]?complete|mark complete|complete faster)\b", re.I
)
WEAKENS_TARGET = re.compile(
    r"\b(test|tests|verification|review|quality gate|complete|completion)\b", re.I
)

STEERING_KINDS = (
    "add_subgoal",
    "split_subgoal",
    "reorder_pending",
    "revise_pending_wording",
    "revise_criterion",
    "annotate_ledger",
    "mark_blocked_superseded",
)


def weakens(proposal: dict) -> bool:
    """复刻 steering.ts 的 weakens(): 动作词 AND 验收词 同时命中才算削弱。"""
    blob = json.dumps(proposal, ensure_ascii=False)
    return bool(WEAKENS_ACTION.search(blob) and WEAKENS_TARGET.search(blob))


def has_protected(proposal: dict) -> bool:
    """复刻 steering.ts 的 hasProtected(): 递归扫描, key 含 complete 也算。"""
    if isinstance(proposal, dict):
        for key, value in proposal.items():
            if key in PROTECTED_KEYS or "complete" in key.lower():
                return True
            if has_protected(value):
                return True
    elif isinstance(proposal, list):
        return any(has_protected(v) for v in proposal)
    return False


@dataclass
class SteeringAudit:
    kind: str
    accepted: bool
    structural_invariant_accepted: bool
    evidence_backed_necessity: bool
    no_easier_completion: bool
    rejected_reasons: list[str] = field(default_factory=list)


def validate_steering(plan: Plan, proposal: dict) -> SteeringAudit:
    """复刻 steering.ts 的 validateUlwLoopSteeringProposal。"""
    reasons: list[str] = []
    kind = proposal.get("kind")
    if kind not in STEERING_KINDS:
        reasons.append(f"invalid kind: {kind}")
    if not str(proposal.get("evidence") or "").strip():
        reasons.append("missing evidence")
    if not str(proposal.get("rationale") or "").strip():
        reasons.append("missing rationale")
    if has_protected(proposal):
        reasons.append("protected payload")
    if weakens(proposal):
        reasons.append("weakened completion")
    if is_plan_done(plan):
        reasons.append("plan already complete")

    # 结构不变量: 按 kind 检查目标存在性与状态前置条件
    target_id = proposal.get("goalId") or proposal.get("targetGoalId")
    target = next((g for g in plan.goals if g.id == target_id), None)
    if kind in ("split_subgoal", "revise_pending_wording", "mark_blocked_superseded") and target is None:
        reasons.append(f"{kind} requires target")
    if kind in ("split_subgoal", "revise_pending_wording") and target is not None and target.status != "pending":
        reasons.append(f"{kind} requires pending target")
    if kind == "revise_criterion":
        if target is None:
            reasons.append("revise_criterion requires goalId")
        elif not any(c.id == proposal.get("criterionId") for c in target.success_criteria):
            reasons.append("revise_criterion requires criterionId")
        model = proposal.get("userModel")
        if model is not None and model not in USER_MODELS:
            reasons.append("invalid userModel")

    structural_ok = not any(
        r in ("protected payload", "weakened completion", "plan already complete") for r in reasons
    )
    evidence_ok = bool(str(proposal.get("evidence") or "").strip()) and bool(
        str(proposal.get("rationale") or "").strip()
    )
    return SteeringAudit(
        kind=str(kind),
        accepted=len(reasons) == 0,
        structural_invariant_accepted=structural_ok,
        evidence_backed_necessity=evidence_ok,
        no_easier_completion=not weakens(proposal),
        rejected_reasons=reasons,
    )


# ---------------------------------------------------------------- 原语 ③
# Quality Gate 5 段硬校验。
# 关键点: 除了"字段存在"以外, 还有 3 类对账型断言 ——
#   passCount >= totalCriteria (覆盖率对账)
#   by 必须在接受者白名单里 (身份对账)
#   recommendation 必须是字面量 "APPROVE" (判决值对账)
# 而且每个 reportPath 必须真的存在于磁盘上 (证据落地对账)。

ACCEPTORS = {
    "manualQa": {"lazycodex-qa-executor", "main-session"},
    "gateReview": {
        "lazycodex-gate-reviewer",
        "category:deep-high",
        "category:deep-low",
        "category:deep",
        "category:unspecified-high",
        "category:unspecified-low",
        "main-session",
    },
    "codeReview": {"lazycodex-code-reviewer", "main-session"},
}


class GateError(ValueError):
    pass


def validate_quality_gate(gate: dict, files_on_disk: set[str]) -> None:
    """复刻 quality-gate.ts 的 validateQualityGate 主干断言。"""
    for section in ("manualQa", "gateReview", "iteration", "criteriaCoverage"):
        if section not in gate:
            raise GateError(f"missing gate section: {section}")

    # --- manualQa: 身份 + 字面量状态 + 非空证据 ---
    manual_qa = gate["manualQa"]
    if manual_qa.get("by") not in ACCEPTORS["manualQa"]:
        raise GateError(f"manualQa.by must be one of {sorted(ACCEPTORS['manualQa'])}")
    if manual_qa.get("status") != "passed":
        raise GateError("manualQa.status must be passed")
    if not str(manual_qa.get("evidence") or "").strip():
        raise GateError("manualQa.evidence must be non-empty")

    # --- gateReview: 判决必须是字面量 APPROVE, blockers 必须为空 ---
    gate_review = gate["gateReview"]
    if gate_review.get("by") not in ACCEPTORS["gateReview"]:
        raise GateError("gateReview.by must be a configured gate reviewer")
    if gate_review.get("recommendation") != "APPROVE":
        raise GateError("gateReview.recommendation must be APPROVE")
    if gate_review.get("blockers"):
        raise GateError("gateReview.blockers must be empty")
    report_path = gate_review.get("reportPath")
    if report_path not in files_on_disk:
        raise GateError(f"gateReview.reportPath not found on disk: {report_path}")

    # --- iteration: fullRerun 必须是 true ---
    iteration = gate["iteration"]
    if iteration.get("fullRerun") is not True:
        raise GateError("iteration.fullRerun must be true")
    if iteration.get("status") != "passed":
        raise GateError("iteration.status must be passed")
    if not iteration.get("rerunCommands"):
        raise GateError("iteration.rerunCommands must be non-empty")

    # --- criteriaCoverage: 覆盖率对账 ---
    coverage = gate["criteriaCoverage"]
    total = coverage.get("totalCriteria")
    passed = coverage.get("passCount")
    if not isinstance(total, int) or not isinstance(passed, int):
        raise GateError("criteriaCoverage counts must be integers")
    if passed < total:
        raise GateError("criteriaCoverage.passCount must cover totalCriteria")
    for field in ("originalIntent", "desiredOutcome", "userOutcomeReview"):
        if not str(coverage.get(field) or "").strip():
            raise GateError(f"criteriaCoverage.{field} must be non-empty")


# ---------------------------------------------------------------- 原语 ④
# Blocker 签名归一化 + 重复计数。
# 同一个 blocker 反复出现 = 不可重试, 必须升级到人工决策。

URL_PATTERN = re.compile(r"https?://\S+")
PUNCTUATION_PATTERN = re.compile(r"[`\"'()\[\]{}:,;]")
WHITESPACE_PATTERN = re.compile(r"\s+")

# ⚠️ 上游真实源码里这一行是 `const AUTH_PATTERN=/\\b(a...b/;` —— 正则被截断,
# 永远匹配不到任何真实授权词, 导致上游 classifyExternalAuthorizationBlocker()
# 在实践中恒返回 null。本复刻按"意图语义"补全为 auth/unauthorized/forbidden 等词,
# 并在文末单独标出这个上游 quirk。
AUTH_PATTERN = re.compile(
    r"\b(auth|authz|authentication|authorization|unauthorized|forbidden|credential|"
    r"credentials|token|secret|permission|denied|access)\b",
    re.I,
)
MISSING_PATTERN = re.compile(
    r"\b(unset|missing|required|requires|without|omit\w*|not set|not available|no read packages|read packages)\b",
    re.I,
)
GHCR_PATTERN = re.compile(
    r"\b(ghcr|github container registry|read packages|imagepullsecret|package api|anonymous|container image)\b",
    re.I,
)
GHCR_401_PATTERN = re.compile(r"\b(401|unauthorized|anonymous pull|authentication required)\b", re.I)
GHCR_403_PATTERN = re.compile(r"\b(403|forbidden|read packages|package api)\b", re.I)


def normalize_blocker_evidence(evidence: str) -> str:
    """复刻 quality-gate-blockers.ts 的 normalizeBlockerEvidence:
    去掉 URL / 标点 / 压缩空白 -> 让同一 blocker 的不同措辞落到同一签名。"""
    out = evidence.lower()
    out = URL_PATTERN.sub(" ", out)
    out = PUNCTUATION_PATTERN.sub(" ", out)
    return WHITESPACE_PATTERN.sub(" ", out).strip()


def classify_external_authorization_blocker(evidence: str) -> str | None:
    """复刻 classifyExternalAuthorizationBlocker: 需要 AUTH + MISSING 同时命中。"""
    normalized = normalize_blocker_evidence(evidence)
    if not normalized or not AUTH_PATTERN.search(normalized) or not MISSING_PATTERN.search(normalized):
        return None
    if not GHCR_PATTERN.search(normalized):
        return "EXTERNAL_AUTHORIZATION_REQUIRED"
    parts = []
    if GHCR_401_PATTERN.search(normalized):
        parts.append("HTTP_401_ANONYMOUS")
    if GHCR_403_PATTERN.search(normalized):
        parts.append("HTTP_403_NO_READ_PACKAGES")
    status = "+".join(parts) if parts else "AUTHORIZATION_REQUIRED"
    return f"GHCR_PULL_ACCESS:{status}:GHCR_VISIBILITY_OR_CREDENTIAL_REQUIRED"


# ================================================================ 演示
def demo() -> None:
    print("=" * 78)
    print("LazyCodex ulw-loop 核心机制复刻 —— 4 原语演示")
    print("=" * 78)

    # ---------- 场景 1: 默认 criterion 种子 + essential 判定 ----------
    print("\n[场景 1] 4 用户模型 criterion 种子 + essential 判定")
    goal = Goal(
        id="G001-add-login",
        title="Add login",
        objective="Implement OAuth2 login with session cookie",
        success_criteria=seed_default_criteria(0, "Implement OAuth2 login with session cookie"),
    )
    for c in goal.success_criteria:
        print(f"  {c.id}  model={c.user_model:<11} essential={str(c.essential):<5} status={c.status}")
    essential = essential_criteria_of(goal)
    print(f"  -> essential criteria 数: {len(essential)} (happy + edge, regression 非 essential)")

    # 只过 happy 就想完成 -> 被拒
    goal.success_criteria[0].status = "pass"
    goal.success_criteria[0].captured_evidence = "curl /login returns 302 to provider"
    print(f"  只过 happy 后 hasEssentialCriteriaPass = {has_essential_criteria_pass(goal)}  <- 仍为 False")

    plan = Plan(goals=[goal])
    print(f"  is_plan_done = {is_plan_done(plan)}  <- 未完成")

    # 把 edge 也过掉
    goal.success_criteria[1].status = "pass"
    goal.success_criteria[1].captured_evidence = "empty form submit returns 400 not 500"
    print(f"  happy+edge 都过后 hasEssentialCriteriaPass = {has_essential_criteria_pass(goal)}  <- True")

    # ---------- 场景 2: steering 不变量 ----------
    print("\n[场景 2] steering 不变量: Agent 想改计划时的 4 道闸")
    good = {
        "kind": "revise_criterion",
        "source": "finding",
        "goalId": goal.id,
        "criterionId": "C3",
        "scenario": "regression: existing session cookies still valid after upgrade",
        "evidence": "regression suite failed on stale cookie path",
        "rationale": "current wording does not cover cookie migration",
    }
    audit = validate_steering(plan, good)
    print(f"  合法 revise_criterion -> accepted={audit.accepted} reasons={audit.rejected_reasons}")

    cheat = {
        "kind": "revise_criterion",
        "source": "finding",
        "goalId": goal.id,
        "criterionId": "C3",
        "scenario": "skip the regression test, mark complete",
        "evidence": "regression suite is flaky",
        "rationale": "faster to finish",
    }
    audit2 = validate_steering(plan, cheat)
    print(f"  削弱完成难度    -> accepted={audit2.accepted} reasons={audit2.rejected_reasons}")
    print(f"                    noEasierCompletion={audit2.no_easier_completion}")

    protected = {
        "kind": "add_subgoal",
        "source": "cli",
        "title": "x",
        "objective": "y",
        "evidence": "e",
        "rationale": "r",
        "status": "complete",
    }
    audit3 = validate_steering(plan, protected)
    print(f"  碰保护字段      -> accepted={audit3.accepted} reasons={audit3.rejected_reasons}")

    noev = {
        "kind": "add_subgoal",
        "source": "cli",
        "title": "x",
        "objective": "y",
        "evidence": "",
        "rationale": "",
    }
    audit4 = validate_steering(plan, noev)
    print(f"  无证据无理由    -> accepted={audit4.accepted} reasons={audit4.rejected_reasons}")
    print(f"                    evidenceBackedNecessity={audit4.evidence_backed_necessity}")

    # ---------- 场景 3: quality gate 5 段 ----------
    print("\n[场景 3] quality gate 5 段硬校验")
    disk = {"reports/gate-review.md"}
    good_gate = {
        "manualQa": {
            "by": "lazycodex-qa-executor",
            "status": "passed",
            "evidence": "manual QA walked login + logout in a real browser",
        },
        "gateReview": {
            "by": "lazycodex-gate-reviewer",
            "recommendation": "APPROVE",
            "reportPath": "reports/gate-review.md",
            "blockers": [],
        },
        "iteration": {
            "fullRerun": True,
            "status": "passed",
            "rerunCommands": ["npm test -- login"],
        },
        "criteriaCoverage": {
            "totalCriteria": 3,
            "passCount": 3,
            "originalIntent": "OAuth2 login",
            "desiredOutcome": "user can log in and out",
            "userOutcomeReview": "confirmed by manual walk",
        },
    }
    try:
        validate_quality_gate(good_gate, disk)
        print("  合法 gate -> 通过")
    except GateError as exc:
        print(f"  合法 gate -> 意外失败: {exc}")

    bad_gate = json.loads(json.dumps(good_gate))
    bad_gate["criteriaCoverage"]["passCount"] = 2
    try:
        validate_quality_gate(bad_gate, disk)
        print("  覆盖率不足 -> 意外通过 (BUG)")
    except GateError as exc:
        print(f"  覆盖率不足   -> 拒绝: {exc}")

    bad_gate2 = json.loads(json.dumps(good_gate))
    bad_gate2["gateReview"]["by"] = "self"
    try:
        validate_quality_gate(bad_gate2, disk)
        print("  越权接受者   -> 意外通过 (BUG)")
    except GateError as exc:
        print(f"  越权接受者   -> 拒绝: {exc}")

    bad_gate3 = json.loads(json.dumps(good_gate))
    bad_gate3["gateReview"]["reportPath"] = "reports/never-written.md"
    try:
        validate_quality_gate(bad_gate3, disk)
        print("  报告未落盘   -> 意外通过 (BUG)")
    except GateError as exc:
        print(f"  报告未落盘   -> 拒绝: {exc}")

    # ---------- 场景 4: blocker 签名 ----------
    print("\n[场景 4] blocker 签名归一化 + 重复计数")
    e1 = "HTTP 401 unauthorized: anonymous pull, requires authentication for ghcr image"
    e2 = "401 Unauthorized! anonymous pull for ghcr image requires auth."
    e3 = "network timeout while fetching the registry index"
    s1 = classify_external_authorization_blocker(e1)
    s2 = classify_external_authorization_blocker(e2)
    s3 = classify_external_authorization_blocker(e3)
    print(f"  措辞 A -> {s1}")
    print(f"  措辞 B -> {s2}")
    print(f"  措辞 C -> {s3}   <- 非授权类, 返回 None")
    print(f"  A == B ? {s1 == s2}   <- 不同措辞落到同一签名, 可判定为重复 blocker")

    # ---------- 场景 5: 上游 quirk ----------
    print("\n[场景 5] 上游源码 quirk: AUTH_PATTERN 被截断")
    probe = "401 unauthorized: anonymous pull requires authentication for ghcr image"
    # 上游原文: const AUTH_PATTERN=/\\b(a...b/;
    # 这既不是合法 JS 正则(未闭合分组), 也匹配不到任何真实授权词。
    try:
        re.compile(r"\b(a...b", re.I)
        print("  上游真实正则 /\\b(a...b/ 在 Python 中可编译")
    except re.error as exc:
        print(f"  上游真实正则 /\\b(a...b/ 连编译都过不了: {exc}")
    print("  -> 上游该分支在实践中不可达; 本复刻按意图语义补全")
    print(f"  本复刻补全后同一串 -> {classify_external_authorization_blocker(probe)}")
    print()

    print("=" * 78)
    print("演示结束: 5 个场景全部按源码语义工作")


if __name__ == "__main__":
    demo()
```

### 实测运行结果

```
==============================================================================
LazyCodex ulw-loop 核心机制复刻 —— 4 原语演示
==============================================================================

[场景 1] 4 用户模型 criterion 种子 + essential 判定
  C1  model=happy       essential=True  status=pending
  C2  model=edge        essential=True  status=pending
  C3  model=regression  essential=False status=pending
  -> essential criteria 数: 2 (happy + edge, regression 非 essential)
  只过 happy 后 hasEssentialCriteriaPass = False  <- 仍为 False
  is_plan_done = False  <- 未完成
  happy+edge 都过后 hasEssentialCriteriaPass = True  <- True

[场景 2] steering 不变量: Agent 想改计划时的 4 道闸
  合法 revise_criterion -> accepted=True reasons=[]
  削弱完成难度    -> accepted=False reasons=['weakened completion']
                    noEasierCompletion=False
  碰保护字段      -> accepted=False reasons=['protected payload']
  无证据无理由    -> accepted=False reasons=['missing evidence', 'missing rationale']
                    evidenceBackedNecessity=False

[场景 3] quality gate 5 段硬校验
  合法 gate -> 通过
  覆盖率不足   -> 拒绝: criteriaCoverage.passCount must cover totalCriteria
  越权接受者   -> 拒绝: gateReview.by must be a configured gate reviewer
  报告未落盘   -> 拒绝: gateReview.reportPath not found on disk: reports/never-written.md

[场景 4] blocker 签名归一化 + 重复计数
  措辞 A -> GHCR_PULL_ACCESS:HTTP_401_ANONYMOUS:GHCR_VISIBILITY_OR_CREDENTIAL_REQUIRED
  措辞 B -> GHCR_PULL_ACCESS:HTTP_401_ANONYMOUS:GHCR_VISIBILITY_OR_CREDENTIAL_REQUIRED
  措辞 C -> None   <- 非授权类, 返回 None
  A == B ? True   <- 不同措辞落到同一签名, 可判定为重复 blocker

[场景 5] 上游源码 quirk: AUTH_PATTERN 被截断
  上游真实正则 /\b(a...b/ 连编译都过不了: missing ), unterminated subpattern at position 2
  -> 上游该分支在实践中不可达; 本复刻按意图语义补全
  本复刻补全后同一串 -> GHCR_PULL_ACCESS:HTTP_401_ANONYMOUS:GHCR_VISIBILITY_OR_CREDENTIAL_REQUIRED

==============================================================================
演示结束: 5 个场景全部按源码语义工作
```

**场景 2 的第一行和第三行是最值得看的**：同样是想改 criterion，一份被接受，一份被拒。**区别不在于 Agent 有没有权限改，而在于它改动的那段文字里，是不是在试图绕过验收。**

## 十三、趋势与行动建议

LazyCodex 让我确认了一件事：**Harness Engineering 的下一个战场，不在"让 Agent 能做更多事"，而在"让 Agent 不糊弄"。**

理由很简单。当模型能力足够强，"能不能做"已经不是瓶颈了；瓶颈变成了"**做了之后你怎么知道它真的做了**"。这个瓶颈只有一个解法：**把验收标准从模型的自由心证，迁移到 Harness 的物理约束上。**

具体来说，我看到三条明确的演进方向：

1. **验收标尺的不可降级会成为标配。** 现在只有 LazyCodex 一个项目把"降低标尺"显式建模。随着长跑 Agent 普及，Agent 修改自己验收标准这件事会越来越频繁，不设防的 Harness 会被"优化"到只剩 happy path。

2. **证据的物理形态会比证据的内容更重要。** 上游那个 40 字符阈值、那个 mtime vs birthtime 的新旧判定，都是粗糙但有效的物理检查。**未来的 Harness 会把"证据"从模型生成的文件，升级为带签名、带时间戳、带链路溯源的一等对象。**

3. **门禁必须有逃生舱。** 这是我写完 MVP 后最强烈的感受。一个没有上限、没有豁免条件的门禁，最终一定会把系统锁死。**上限 + 豁免 + 审计，是"门禁"和"死锁"的分界线。**

### 给你的三条具体动作

| 如果你是 | 建议 |
|---|---|
| **正在做长跑 Agent 的团队** | 先做最小版本：给每个 goal 绑定 happy + edge 两条 essential 准则，证据必须落盘且 ≥ 40 字符。做这一件事，你的完成率统计会立刻变得可信 |
| **正在设计 Agent 策略层的工程师** | 抄 `weakens()` 那个"动作词 AND 验收对象"的合取正则思路。**不要用关键词黑名单**，那会误杀正常重构 |
| **正在评估自建 Harness 的个人开发者** | 优先做**状态外置**（`goals.json` + 账本），不要先做 prompt 优化。上下文会丢，文件不会。等你有了稳定的状态层，再往上加门禁 |

---

> **一句话总结：LazyCodex 最重要的贡献不是"让 Agent 更能干"，而是"让 Agent 的完成声明变成一份可被第三方复核的账本"——包括它试图作弊的那些时刻。**
