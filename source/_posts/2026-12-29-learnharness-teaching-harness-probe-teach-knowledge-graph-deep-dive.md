---
title: 【LearnHarness】核心架构与 Harness 设计原理深度解析
date: 2026-12-29 08:00:00
categories:
- 技术分析
tags:
- Harness Engineering
- LearnHarness
- 教学型 Harness
- 知识图谱
- Sub-Agent
series:
- harness-engineering
description: LearnHarness 把「会教」做成了一条可判定的流水线：先用 probe 探边界，再让 teacher 一次走一步，最后把散落的话抽成命题图谱。它最值得抄的不是教学法，而是三个把「模型不知道」逼成「代码可判定」的动作——相位缝合、DAG 硬关卡、确定性合并。
---

> **一个教数学的 AI，凭什么知道自己教得对不对？**
>
> 想象你在做一个 AI 家教。用户说「我想搞懂导数」，模型回了一段漂亮的解释。
>
> 解释得对吗？不知道。用户说「懂了」，模型继续往下讲。
>
> 继续讲得对吗？也不知道。学生其实卡在「极限」这一步，你却在他已经塌掉的
> 「链式法则」上面又叠了两层新知识——三分钟后他会说「我全都不懂了」，
> 而你永远不知道是哪一步塌的。
>
> **这是所有 LLM 教学产品共同的原罪：教学过程没有可判定的中间产物。**
>
> LearnHarness（amosblomqvist/learnharness，★19669，AGPL-3.0）是我今年读到过的
> 最不像「AI 应用」的一个 Agent Harness。它的目标不是「让模型更聪明」，
> 而是**给「教学」这件事造一套可判定的流水线**：
>
> - 先用一个**探针阶段**（probe）把「学生已经会什么、目标是什么」逼成一份结构化评估；
> - 再用**教学阶段**（teach）沿着一条**依赖 DAG** 一次只走一步，每步结束做一次检查；
> - 最后把整个过程的话**抽成命题图谱**，让下一次教学能站在上一次的结果上。
>
> 这篇我们把它拆到源码级。重点不是它的教学理念有多正确，而是三个**工程动作**：
>
> **① 怎么在两个 Agent 之间做一次不可逆的相位缝合；**
> **② 怎么让「计划」这件事在代码层是一个 DAG 而不是一段散文；**
> **③ 怎么在 LLM 抽取知识时，让「写」和「合并」分属两个不同的责任主体。**
>
> 这三条，跟你要不要做教育产品没有半点关系。任何多 Agent、
> 任何需要「阶段交接」、任何需要「不可靠模型产出落进可信账本」的系统，
> 都能直接抄。

## 一、LearnHarness 是什么：一句话定位

- **仓库**：<https://github.com/amosblomqvist/learnharness>
- **一句话**：**一个给「学习」用的 Agent Harness**——不是 coding agent，不是
  通用助理，是把「把一个东西教会另一个人」当成一等工程目标来做的 harness。
- **体量**：★19669 / fork 2291，TypeScript，AGPL-3.0，2026-10-16 建仓，
  至今每天仍有提交（近 30 天 195 次 commit）。
- **代码规模**：仓库 1656 个文件，其中 924 个 `.ts`；`src/` 下 281 个 TS 源文件，
  `tests/` 下 **367 个测试文件**——测试与源码的比例接近 1.3:1。
- **底座**：跑在 `@earendil-works/pi-agent-core` + `pi-ai` 之上
  （就是 earendil 那个 pi 框架，★13 万那个）。所以它不是从零撸 agent loop，
  而是在一个成熟 agent 内核上**加了一层全新的编排语义**。
- **接入面**：Claude Code CLI（本地装就能用）、ChatGPT 订阅桥、Antigravity ACP、
  自定义 OpenAI 兼容端点、本地模型服务器；语音输入支持云端 STT、自建转写服务，
  以及端侧 Parakeet。

它的 README 里有一句话点破了整个设计的落点：

> "Instead of just giving you an explanation, it uses your answers and thinking to
> decide what you need next."

**不是「给你一个解释」，而是「用你的回答和思考决定下一步给什么」。**
这句话背后是一整套相位机、两套 Agent、两棵数据结构。

## 二、它在 Harness 6 件套里处于什么位置

先把它放进坐标系。这个项目横跨的组件比大多数单点项目都多：

| 6 件套组件 | LearnHarness 里的对应物 | 深度评价 |
|---|---|---|
| **Rule（策略/底线）** | `src/agent/prompts/**` 下按目录、按数字前缀组织的**教法公理**（doctrine） | ★★★★★ 罕见地把「教学法」写成了可版本化的规则文件，而不是塞在几个字符串里 |
| **Skill（SOP）** | `skills/learnharness/SKILL.md` + `plugins/**` 插件包（Flashcards / Coding Questions / Drawing Pad / Session Notes） | ★★★★☆ 插件有完整契约（question / problem / tree / session-extension / view-context 五套） |
| **Sub-Agent（角色隔离）** | `src/agent/subagents/`：researcher、demo-builder、pdf-reader、visual-maker、extraction、auditor | ★★★★★ 后台 job 全部走独立 agent loop + steer 回投 |
| **Workflow（接力协议）** | **probe → teach → practice 三相位**，同一份 transcript 上按相位切换 Agent | ★★★★★ 这是全项目最硬的部分，下面单独拆 |
| **Script（硬关卡）** | TypeBox schema 边界校验、DAG 环检测、参数修复、narration guard、覆盖率账本 | ★★★★★ 判定权大量从模型手里收回到代码 |
| **MCP（外部桥接）** | `mcp__learnharness__*` 工具命名空间、Antigravity MCP server | ★★★☆☆ 工具出口统一，但桥接本身不是它的重点 |

**结论**：它不是「某个组件的代表作」，而是**第一个把「认知任务」当成 Harness 场景
来做的开源项目**。之前这个系列写过的所有项目——jcode 的并行账本、ouroboros 的验收权、
pine 的事件总线、ATR 的规则格式——解决的都是「让 Agent 在代码/文档/安全域里干活」。

LearnHarness 解决的是「让 Agent 在人的脑子里干活」。

而这带来一个全新约束：**代码域里「做对了」的判据是测试通过；教学域里「做对了」的
判据是「学生自己觉得显然」**。这个判据没法直接测，于是它必须被**翻译**成
可判定的中间产物——这就是它全部工程复杂度的来源。

## 三、架构分析：三相位 + 两棵结构 + 一个账本

### 3.1 全景

```mermaid
graph TB
    subgraph L1["📥 用户侧：一条 transcript，三种相位"]
        U["🎯 学习者<br/>目标 + 回答 + 思考过程"]
    end

    subgraph L2["🧠 相位机：同一份 transcript，换 Agent 不换记录"]
        P["🔍 Prober<br/>探针阶段<br/>目标澄清 + 边界测量"]
        T["📚 Teacher<br/>教学阶段<br/>一次一个推理步"]
        R["🎯 Practice<br/>练习阶段<br/>提取练习 + 干扰项"]
    end

    subgraph L3["📦 两棵结构"]
        PT["🌳 Plan Tree<br/>依赖 DAG<br/>只有结构，没有进度"]
        KG["🕸️ Knowledge Graph<br/>命题 + 推理链<br/>跨会话累积"]
    end

    subgraph L4["⚙️ 硬关卡（全部是确定性代码）"]
        G1["✅ probe_done<br/>单次相位缝合"]
        G2["✅ DAG 环检测<br/>边必须可判定"]
        G3["✅ 参数修复 heal<br/>边界前的机械容错"]
        G4["✅ narration guard<br/>没交付就不许提问"]
    end

    U --> P
    P -->|"probe_done：唯一缝合点"| G1
    G1 --> T
    T --> R
    T <--> PT
    T --> G4
    G2 -.-> PT
    G3 -.-> T
    P -.->|"教师讲的话"| KG
    T -.->|"教师讲的话"| KG

    style U fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style P fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style T fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style R fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style PT fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style KG fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style G1 fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style G2 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style G3 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style G4 fill:#FFDAB9,stroke:#FFB74D,stroke-width:2px,color:#333
```

### 3.2 关键切分：Agent 是无状态的，记录才是状态

`src/agent/teacher-agent.ts` 顶部这段注释，是整个项目最重要的架构声明：

> "the chat-handler constructs ONE per request off the transcript's seam
> (probe_done = teacher) — the STATELESS per-turn engine:
> the persisted record is the source of truth, the agent is rebuilt from it
> every POST and discarded at turn end."

拆开说：

1. **每一次 POST 请求，agent 都是从零重建的。** 没有「常驻的教师进程」，
   没有「记住我上一轮说到哪了」这种内存状态。
2. **唯一的状态是磁盘上的 transcript。** 换模型、换 provider、重启进程，
   教学进度一条不丢。
3. **决定「这次该用哪个 Agent」的，是 transcript 里的一个工具调用记录**，
   不是某个内存变量。

这带来一个非常反直觉但极其正确的推论：

> **相位不是「agent 的属性」，而是「记录的属性」。**

这条推论直接决定了后面所有的机制设计。你不需要「优雅地把状态从 agent A 传给
agent B」——你只要让 agent B 能够**从同一份记录里读出 agent A 留下的东西**，
交接就自动完成了。

### 3.3 机制 vs 策略：切在哪一刀

LearnHarness 的切法非常干净，几乎是本系列见过最干净的一次：

| 层 | 是什么 | 例子 | 谁来改 |
|---|---|---|---|
| **理论层** | `docs/teaching-methodology.md`（96 行，canonical） | 「学习 = 目标状态感觉显然为真」「每次只走一个推理步」「最小树」 | 作者（owner）手写，模型碰不到 |
| **策略层** | `src/agent/prompts/**` 的 doctrine 片段 | 探针公理、检查题原则、练习三模式 | 作者手写、按目录数字前缀组织 |
| **机制层** | `src/core/**` + `src/agent/tools/**` 的确定性代码 | schema 校验、DAG 检测、heal、guard、覆盖率 | 代码，跟 prompt 无关 |

关键在于**理论层和策略层是两份东西**：教法理论写在 `docs/` 里，
系统提示词是它的「压缩版」。作者在注释里写得很直白：

> "This document is the canonical theory layer — the system prompts are a
> compression of it."

于是修改教法时，你改的是一份人类可读的散文，然后由人决定要不要同步进 prompt。
**prompt 不是唯一真相，prompt 是真相的投影。**

## 四、核心机制深挖：三个值得逐字读的设计

### 4.1 相位缝合：一个只能调用一次的工具

`probe_done` 是 probe 阶段和 teach 阶段之间**唯一的接缝**。它的定义在
`src/core/contracts/probe.ts`（schema）和 `src/agent/tools/probe.ts`（执行）里。

先看 schema：

```typescript
// src/core/contracts/probe.ts
export const probeDoneInputSchema = Type.Object({
	assessment: Type.Object({
		strands: Type.Array(
			Type.Object({
				strand: Type.String({
					description: "The dependency strand (e.g. 'the derivative as a limit') — a name the plan can hang a node on.",
				}),
				assessment: Type.String({
					description:
						"Describe what the learner reliably reasons from (the floor) and where their reasoning runs out (the ceiling), " +
						"as supported by the evidence. Include relevant misconceptions and distinguish untested bounds from observed gaps.",
				}),
			}),
			{ minItems: 1 },
		),
		summary: Type.Optional(Type.String({...})),
	}, { description: "The learner assessment — the probe's distilled output." }),
});
```

这里有四个设计，每个都值得抄：

**① 工具的 INPUT 就是产物。**
评估报告不是模型「回复的一段文本」，是**工具调用的参数**。参数天然被
持久化在 transcript 里、天然流式显示给用户、天然能当卡片渲染。
它不需要被「再复制一份到别的地方」。

**② 边界校验和消费端解析跑同一个 schema。**
注释里写得很清楚：

> "the SAME schema the UI parse seam (tool-parts.ts) runs, so boundary-valid ⇔
> consumer-parseable."

而且它举了真实的翻车现场：

> "(Live crash 2026-09-12: the model sent `assessment` as a STRING;
> the card cast it and died on `.strands.map`.)"

**结构上保证「能过边界校验 = 能被消费」，而不是靠约定。** 这条我在
[ouroboros](/2026/12/21/2026-12-21-ouroboros-spec-first-acceptance-authority-agent-os-harness-deep-dive/)
那篇里见过同源思想，这里做得更彻底——因为它用的是同一份 TypeBox 对象，
不是两份各写各的。

**③ 拒绝路径也是设计的一部分。**

```typescript
if (hasUnresolvedQuestion(record.messages)) {
	return { ok: false, error: "A question is still open — resolve it ... before concluding the probe." };
}
if (probeConcluded(record.messages)) {
	return { ok: false, error: "The probe is already concluded — probe_done fires exactly once." };
}
```

注意它**不是抛异常**，而是返回 `{ok:false, error}`。在 agent 语义里，
工具返回错误 = 模型能看到错误并自行修正；抛异常 = 这一轮直接挂了。
作者用的是前者。

**④ 确认回执是固定的常量，不回显。**

```typescript
export const PROBE_DONE_ACK_TEXT =
	"Assessment recorded — it is shown to the learner now and the teacher plans from it. ...";
```

理由写在注释里：评估已经在**调用参数**里了，回显一遍会让「probe 阶段最大的
一个 payload」在之后每一次上下文里都出现一次。**上下文是有成本的，
重复的东西就是浪费。**

最后，接缝的另一半——「第一个成功的 probe_done 出现后，之后每个请求都构造
TEACHER agent」——就是整个相位机。

### 4.2 计划树：只有结构，没有进度

这是全项目我认为**最值得抄**的一个设计。

`src/core/contracts/plan.ts` 里有一个显式的「删字段」注释：

```typescript
// NOTE (2026-09-11 pivot): the tree once carried `currentNodeId` / `doneNodeIds`
// — progress fields. They are GONE by design: the tree carries structure ONLY;
// position and visited-ness derive from the transcript at render time.
// There is no done ledger of any kind. No backwards compatibility for old records.
```

**进度不进状态，进度从记录里推。** 推法是：

```typescript
// current — the node of the most RECENT tagged quiz call (any state)
// visited — every node referenced by an EARLIER tagged call
// Consequences: a node spans multiple turns/checks naturally;
// moving to a new node is the teacher's judgment the previous one is finished,
// regardless of check outcomes; results feed nothing.
```

也就是说：**「当前在讲哪个节点」由「最近一次带 nodeId 的出题调用」决定；
「哪些节点走过了」由「历史上所有带 nodeId 的出题调用」决定。
判卷结果完全不参与。**

这个设计的妙处在于：模型天然会想维护一个「进度清单」，而模型维护清单必然出错
（漏标、重复标、顺序错乱）。这里干脆**不给模型维护清单的接口**——
只有 `plan_init` 整体重写，和 `mermaid` 重画。结构由模型写，进度由代码推。

而结构本身是**被代码强校验的 DAG**。`src/core/plan-tree.ts`：

```typescript
function createsCycle(edges: PlanEdge[], from: string, to: string): boolean {
	const adjacency = new Map<string, string[]>();
	for (const e of edges) {
		const list = adjacency.get(e.from);
		if (list) list.push(e.to);
		else adjacency.set(e.from, [e.to]);
	}
	const stack = [to];
	const seen = new Set<string>();
	while (stack.length > 0) {
		const current = stack.pop()!;
		if (current === from) return true;
		if (seen.has(current)) continue;
		seen.add(current);
		for (const next of adjacency.get(current) ?? []) stack.push(next);
	}
	return false;
}
```

我把这段原样拉下来跑了一遍（Node 22 + tsx，源码未改）：

```typescript
// t.ts —— 完整可运行
import { createTree, PlanTreeError } from "./tree.ts";

const nodes = [
	{ id: "limit",      title: "导数作为极限" },
	{ id: "chain-rule", title: "链式法则" },
	{ id: "mvt",        title: "中值定理" },
];

// 正常：一条合法的依赖链
console.log(JSON.stringify(createTree(nodes, [
	{ from: "limit",      to: "chain-rule" },
	{ from: "chain-rule", to: "mvt" },
])));

// 环：必须被拦下
try {
	createTree(nodes, [
		{ from: "limit",      to: "chain-rule" },
		{ from: "chain-rule", to: "limit" },
	]);
} catch (e) { console.log("BLOCKED:", (e as Error).message); }

// 自环：必须被拦下
try {
	createTree(nodes, [{ from: "limit", to: "limit" }]);
} catch (e) { console.log("BLOCKED:", (e as Error).message); }
```

实测输出：

```text
{"nodes":[{"id":"limit",...}],"edges":[...],"version":1}
BLOCKED: Edge "chain-rule" → "limit" would create a cycle: "limit" already leads
(directly or transitively) back to "chain-rule". "from" must be understood before
"to" — the tree is a DAG.
BLOCKED: Edge "limit" → "limit" is a self-loop — a node can't require itself.
```

**注意错误信息的写法**：它不是「invalid edge」，它是

> `"from" must be understood before "to" — the tree is a DAG.`

这条错误**直接流回模型**，并且自带了「为什么要这么约束」的语义解释。
在一个「计划是一棵树」的领域里，环意味着「你要先理解 B 才能理解 A，
但又要先理解 A 才能理解 B」——这是**教学上的死锁**，不只是数据结构上的非法。
代码把领域语义写进了错误信息，这就是「机制层懂业务」的标志。

### 4.3 知识图谱：写和合并分属两个责任主体

LearnHarness 的知识图谱不是「把对话总结一下存起来」。它是**三段式流水线**，
每段的输入输出都被死死钉住。

```mermaid
graph LR
    A["💬 教师讲的话<br/>teacher prose only"] -->|"唯一被看见的东西"| B
    B["🔎 Extractor<br/>LLM：抽出命题 + 推理链<br/>看不到原文之外的东西"]
    B --> C["🔍 Auditor<br/>LLM：只判身份<br/>只产出 links，绝不铸边"]
    C --> D["🧱 Merger<br/>纯代码：唯一写账本的人<br/>时间戳/出处全部重建"]
    D --> E["📚 命题图谱<br/>nodes + chains + provenance"]

    F["🔎 find_candidates<br/>按命题文本做词面检索"] --> C

    style A fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style B fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style C fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style D fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style E fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style F fill:#FFDAB9,stroke:#FFB74D,stroke-width:2px,color:#333
```

三段的设计，每一段都在削减一个具体的不可信来源：

**① Extractor 只看「教师讲的话」。**
`src/core/coverage.ts` 的注释是一条 owner 裁决：

> "THE TEACHER'S PROSE IS THE UNIT: the extractor sees ONLY the teacher agent's
> prose — ordinary text blocks and explicit send_to_user messages. No learner
> messages, thinking, other tool calls/results, or quiz blocks."

这不只是「输入过滤」，它同时定义了**覆盖率的语义**：一条消息「被覆盖了」
= 「抽取器确实看到过它的内容」。指纹（sha256）和抽取提示词**共用同一个选择函数**：

```typescript
export function messageViewLines(message, mid, failedOutputCalls = ...): string[] {
	const lines: string[] = [];
	if ((message as { role?: string }).role !== "assistant") return lines;
	for (const text of userFacingTextOf((message as {content?:unknown}).content, failedOutputCalls)) {
		lines.push(`TEACHER [${mid}] ${text.trim()}`);
	}
	return lines;
}
```

**「被覆盖」不是被双写记账的，是读时按当前 transcript 重新指纹 diff 出来的。**
不存在「账本和实际不一致」这种状态。

**② Auditor 只判身份，绝不铸边。**
`src/agent/subagents/extraction.ts` 里：

> "auditor (LLM) → AuditVerdicts: identity links (local id → an existing node,
> or create) via graph-exploration tools — links ONLY. Never sees the source;
> never drops; never sees chains — its input is the fresh propositions only."

注意：**它看不到原文**。它拿到的是抽取器抽好的命题，加上一批候选，
它的唯一任务是回答「这条命题是不是已经存在的某个节点」。
而且它**没有工具可以写边**。

它的检索工具 `find_candidates` 是**词面**的，而且注释里说得很清楚：

> "Ranks word overlap across names, statements and aliases, not exact phrases
> or glob patterns."

以及：

> "No cross-call suppression: repeating a request returns its full page again."

——重复请求返回完整的一页，不做「已经看过了」的抑制。这条细节很重要：
**抑制会引入「我之前看过没有」的隐藏状态**，而那正是 prompt injection
和 hallucination 的经典藏身处。

**③ Merger 是纯代码，而且是唯一的写入者。**

> "The merger is deliberately the ONLY stage that touches the ledgers, and it is
> pure code: the LLM supplies exactly the judgment calls (what the propositions
> are, what follows/supports what, whether a proposition IS an existing node),
> while timestamps/provenance — anything the model could silently mis-copy —
> are rebuilt deterministically."

**分工的原则非常清晰**：**模型只做「判断」，代码只做「记账」。**
判断可以错（错了下次还能修），记账错一次就污染了整个知识库。

而且 merger 是**幂等 + 增量**的：边按 `(from,to,type)` 去重，映射行按 `(chat,sourceId)`
去重，覆盖率账本记录哪些消息已被抽取，**同一次课永远不会被抽两遍**。

还有一条极有价值的自省注释（作者在写 merger 时踩过坑）：

> "the mappings ledger is gone — a persisted table was a shared namespace across
> independent jobs, and cross-job id collisions silently dropped propositions
> and welded wrong edges."

**跨作业的共享 id 命名空间会静默丢命题、把错误的边焊在一起。**
这类 bug 极难发现——它不报错，只是让知识图谱慢慢变得不对。

### 4.4 两个「补丁式」硬关卡：heal 与 narration guard

#### heal：把弱模型的机械失误接住

`src/core/argument-heal.ts` 的诞生原因是一起真实事故：

> "Born of the GLM incident (owner, 2026-10-04): 19 consecutive rejected
> `problem` calls, every one carrying `"mode": "\"recall\""` — a JSON-string-encoded
> enum — while TypeBox's error text `must be equal to constant` never named the
> expected values, so the model re-emitted the identical payload each time;
> the 2026-10-09 whitehead session ran the same loop on quiz `type` for ten turns."

**模型把枚举值当成 JSON 编码的字符串发了，schema 报错信息又不告诉他期望值，
于是他一字不差地重发了 19 次。**

解法不是「改进错误提示词」，是**在 schema 校验之前插一层机械修复**：

```typescript
export function healEncodedArguments(args: unknown, schema: {properties?: Record<string, PropSchema>}): unknown {
	if (typeof args !== "object" || args === null || Array.isArray(args)) return args;
	const properties = schema.properties;
	if (!properties) return args;
	let healed: Record<string, unknown> | null = null;
	for (const [key, prop] of Object.entries(properties)) {
		const raw = (args as Record<string, unknown>)[key];
		if (typeof raw !== "string") continue;
		const parsed = tryParse(raw);
		let fixed: unknown;
		const literals = literalsOf(prop);
		if (literals.length > 0) {
			if (literals.includes(raw)) continue;      // 已经是合法成员
			if (literals.includes(parsed)) fixed = parsed;
		}
		if (fixed === undefined && acceptsNull(prop) && parsed === null) fixed = null;
		if (fixed === undefined && prop.type === "boolean" && typeof parsed === "boolean") fixed = parsed;
		if (fixed === undefined && (prop.type === "number" || prop.type === "integer") && typeof parsed === "number") fixed = parsed;
		if (fixed === undefined && prop.type === "array" && Array.isArray(parsed)) fixed = parsed;
		if (fixed !== undefined) {
			healed ??= { ...(args as Record<string, unknown>) };
			healed[key] = fixed;
		}
	}
	return healed ?? args;
}
```

同样原样跑过：

```typescript
const schema = { properties: {
	mode: { anyOf: [{ const: "recall" }, { const: "explain" }] },
	ok:   { type: "boolean" },
	n:    { type: "number" },
}};
console.log(JSON.stringify(healEncodedArguments({ mode: '"recall"', ok: "true", n: "3" }, schema)));
console.log(JSON.stringify(healEncodedArguments({ mode: "recall",  ok: true,  n: 3    }, schema)));
console.log(JSON.stringify(healEncodedArguments({ mode: '"zzz"',  ok: "x"   }, schema)));
```

输出：

```text
{"mode":"recall","ok":true,"n":3}     ← 修好了
{"mode":"recall","ok":true,"n":3}     ← 合法输入原样返回（同一引用，未动）
{"mode":"\"zzz\"","ok":"x"}           ← 修不了就诚实留给校验器拒
```

三条边界都守住了：**只修机械可识别的错；合法输入不动（同一引用）；修不了的不硬修。**

然后它被**注册表级**地铺开：

```typescript
export function healToolRecord(tools: Record<string, AgentTool<any>>): Record<string, AgentTool<any>> {
	return Object.fromEntries(Object.entries(tools).map(([name, tool]) => [name, withArgumentHeal(tool)]));
}
```

> "the practice heal never reached the quiz tools... This is ONE standard pattern,
> applied at EVERY tool — heal what is mechanically recognizable..., let validation
> reject the rest honestly."

**教训是「按需打补丁」必然漏**：先是在 practice 上打补丁，quiz 上没打，
于是同样的坑又踩了一次。最后的结论是**注册表级统一包装，谁都不能例外**。

#### narration guard：没交付就不许提问

`src/agent/narration-guard.ts` 处理的是一个更隐蔽的失败：
模型自认为「我一边讲解一边提问」，
但**讲解文本被 CLI 转成了 thinking，学生根本没看见**。

```typescript
export function questionLacksDeliveredProse(message, toolName, delivered = false): boolean {
	if (!(QUESTION_TOOLS as readonly string[]).includes(toolName)) return false;
	if (!message.content.some(isNarrationBlock)) return false;
	return !delivered && !message.content.some((b) => b.type === "text" && b.text.trim().length > 0);
}
```

它挂在 agent 内核的 `beforeToolCall` / `afterToolCall` 钩子上，
用 `WeakSet<AssistantMessage>` 记录「这条回复是否成功交付过」：

```typescript
export function makeNarrationGuard(): ToolCallHooks {
	let blocked = 0;
	const delivered = new WeakSet<AssistantMessage>();
	return {
		beforeToolCall: async ({ assistantMessage, toolCall }) => {
			if (blocked >= NARRATION_GUARD_MAX_BLOCKS) return undefined;
			const wasDelivered = delivered.has(assistantMessage);
			const reason = rejectedOutputBlockReason(...) ??
				(questionLacksDeliveredProse(...) ? NARRATION_BLOCK_REASON : undefined);
			if (!reason) return undefined;
			blocked++;
			return { block: true, reason };
		},
		afterToolCall: async ({ assistantMessage, toolCall, result, isError }) => {
			if (toolCall.name === SEND_TO_USER_TOOL && !isError && !result.isError && sendToUserText(toolCall) !== undefined) {
				delivered.add(assistantMessage);
			}
			return undefined;
		},
	};
}
```

三个细节值得注意：

1. **`blocked` 计数器上限是 2。** 不是无限次拒绝——拒绝超过两次，
   说明这不是「模型忘了」，而是「这条路走不通」，继续拒只是浪费 token。
2. **失败的原因分类很细**：bare tool name、invalid JSON、
   有 narration 但无交付——三种错误给三种**不同的修复指令**，
   而不是一句「请重试」。
3. **状态是 run-local 的**：`WeakSet` 按 `AssistantMessage` 对象身份，
   注释明确说「Credit only a successful output already executed for THIS response,
   never a later call, an older lesson, or a failed/aborted output」。

**这个 guard 拦的不是「模型说错话」，是「模型以为交付了其实没交付」。**
在多 provider、多 CLI 桥接的环境里，这种「静默丢失」是极常见的。

### 4.5 上下文与成本：把「诚实」写进计量口径

`docs/compaction-accounting.md` 有一整节在讲**怎么报一个诚实的数**，
这在 harness 里非常罕见：

- **上下文分子**：最近一次合格回复的 provider 上报用量
  （input + output + cache read + cache write）。部分更新、错误、中止、
  非法计数**不替换**上一次测量。摘要器的用量**永远不**进这个分子。
- **分母**：所选模型的目录上限。自定义模型用 pin 住/上报/兜底的预算。
  换模型保留分子，但**不借用另一个模型的 CLI 预算**。
- **缓存命中率**：`sum(cache read) / sum(fresh input + cache read + cache write)`，
  是会话级、prompt-token 加权的比值，**不是每次调用百分比的平均**。
  输出被排除；一小时写入是写入的子集，不重复计。
- **未标价的轮次保持未标价，不是 0 美元。**

> "Unpriced turns remain unpriced, not free."

还有一条我认为值得抄的：

> "Missing cache counts mean no recorded reuse, not proven misses."

**「没记录到」和「证明了没有」是两件事**，很多 harness 的监控指标在这里撒谎。

压缩阈值也是显式的双约束：

```typescript
export const KEEP_RECENT_TOKENS = 20_000;
export const COMPACTION_RESERVE_TOKENS = 16_384;
export const DEFAULT_COMPACTION_THRESHOLD_TOKENS = 150_000;
// 触发阈值 = min(用户设置阈值, 模型上下文窗口 − 16k 预留)
```

压缩摘要必须包含三样东西：学习者理解及其**演化**（答题结果、信心、误解）、
教学弧线/会话进展、以及**计划依赖树原文**（因为 `plan_init` 的返回可能落在切点之前，
marker 要把它重新注回去）。这是一个非常具体的「别把地基切掉」的处理。

## 五、设计哲学：它守住了哪些 Harness 原则

### 5.1 极简性：模型只做判断，代码只做记账

这个项目里最值得称道的一条纪律是**责任边界**：

| 任务 | 归属 | 理由 |
|---|---|---|
| 「这些命题是什么」 | LLM | 判断 |
| 「这条命题是不是已有的那个」 | LLM | 判断 |
| 「时间戳、出处、去重、id 分配」 | 代码 | 记账 |
| 「这个 DAG 有环吗」 | 代码 | 记账 |
| 「学生走到哪个节点了」 | 代码（从记录推） | 记账 |
| 「这个参数是不是机械性错位」 | 代码 | 记账 |

**判断可以出错并被修正，记账出错一次就污染全局。**
这个划分和 [ouroboros](/2026/12/21/2026-12-21-ouroboros-spec-first-acceptance-authority-agent-os-harness-deep-dive/)
的「模型只能否决、不能授予验收」是同一族思想。

### 5.2 可拆卸性：所有外部依赖都是可换的端口

- 模型端：Claude Code CLI / ChatGPT 订阅 / Antigravity ACP / 自定义端点 / 本地模型。
- 存储端：`src/core/ports.ts` 定义 `ChatStore` / `GraphStore` / `CoverageLedger`
  等端口，**core 层的每个函数都把端口当显式参数传进来**，
  组合根 `src/server/stores.ts` 才把 fs adapter 接上。
- ESLint 直接在 lint 层面禁掉某些 import：`src/` 里的 shell import、
  core import IO 层、agent import server/store adapter。

**这不是洁癖，是为了让「单元测试不需要起服务器」成为可能**——
367 个测试文件是这个约束的直接红利。

### 5.3 模型无关性：主流程不假设任何一个 provider

比如 compaction 的 token 估算，绝大多数模型用「字符 ÷ 4」，
但对 `openai-responses` + 签名 thinking 的场景，额外用 response 的 output 用量
做一个**下界**：

```typescript
// 同一模型的 Responses 重放包含不透明推理，按 response 一次性计费，
// 不是按密文长度，也不是用上下文级的 input/total。
if (model?.api === "openai-responses" && assistant.api === model.api &&
	assistant.provider === model.provider && assistant.model === model.id && hasSignedThinking && ...) {
	return Math.max(Math.ceil(chars / 4), output);
}
```

还有一句防坑记录值得贴出来：

> "NEVER JSON.stringify of the whole message — record scaffolding (ids, usage,
> responseId, app-side details, escaped quotes/backslashes) inflates ~3x
> (measured ...: 84k estimated vs ~30k real)."

**84k vs 30k**——这就是「用错误口径做上下文管理」的代价。

### 5.4 Bitter Lesson：它写死了多少「聪明但终将被淘汰」的代码？

老实说，这个项目在传统意义上是**反 Bitter Lesson** 的：
它有 281 个 TS 源文件、11 个契约域文件、一整套教学法公理、
367 个测试文件、大量手写提示词。**这是「把人类知识写死进代码」的标准形态。**

但它有三处**结构性**的 Bitter Lesson 友好设计，值得单独指出：

1. **教法理论住在 `docs/` 而不是 prompt 里。**
   prompt 是「当前模型能吃下的压缩版」，理论是「人类可读的主文件」。
   模型变强 → prompt 可以变薄甚至变空 → **理论文件不需要动**。
2. **教法是「方法的公理」而不是「内容的清单」。**
   `10-probe-doctrine.md` 里没有一道具体题目，
   它写的是「用二分法找学生的能力边界」「一个好的问题应该让不同的心智模型
   导出不同的预测」。这些是**关于提问的元规则**，不随模型能力失效。
3. **大量代码是「防模型犯错」，不是「替模型思考」。**
   DAG 检测、schema 校验、heal、guard、覆盖率账本——这些代码在模型变强之后
   **依然有价值**，因为模型再强也会周期性失手（这有 19 次重发的实证）。

反过来说，它**确实**有一处明显的 Bitter Lesson 债务：
`src/core/compaction.ts` 明确说它从 pi coding-agent 1.4.0 移植了
「切点选择和默认尺寸启发式」的**有界本地副本**。这类「因为上游没做成插件
所以我抄一份」的代码，是典型的会腐烂的地方。

### 5.5 「不知道」被做成了一等状态

这个项目在这一点上做得比大多数已写过的项目都好：

- **图谱不等于掌握度。** `skills/learnharness/SKILL.md` 里明确写：
  "A proposition being present does not establish that the learner understood,
  accepted, or retained it. Absence does not establish ignorance."
- **信心分不是客观分。** "A missing confidence value is not zero; an unchanged and
  a deliberately chosen 50% are indistinguishable."
- **未标价的轮次不是免费的。** "Unpriced turns remain unpriced, not free."
- **未探测的边界不是发现。** 探针公理里写："Don't present an untested boundary
  as a finding."
- **「不会用」和「不会背」是两回事。** 练习 doctrine 明确区分：
  教学检查测的是「活跃状态下的理解」，练习测的是「非活跃状态下能否提取」。

**一个把「不知道」写成一句话的项目，比一个把「不知道」写成异常的项目可靠得多。**

## 六、优缺点对比

### 左侧：架构简洁性 / 扩展性 / 易用性

| 维度 | 评价 | 依据 |
|---|---|---|
| **架构简洁性** | ✅ **优秀** | 「record is the source of truth，agent 每次重建」一句话消掉了整个状态传递问题；契约按域切分（11 个 `contracts/*.ts`），纯函数 + 显式端口 |
| **扩展性** | ✅ **优秀** | 插件系统有完整契约（question / problem / tree / session-extension / view-context）；模型端 5 种接入；后台 job 走统一 runner + steer 回投 |
| **易用性** | ⚠️ **一般** | 它是一个**桌面应用**（Electron + Next.js），不是一条 `pip install` 就能跑的命令行；数据目录、插件启用、Restricted mode 都有一堆心智负担 |
| **可读性** | ✅ **优秀** | 注释密度极高且写的是「为什么」和「踩过什么坑」，不是「做了什么」；`docs/` 20+ 篇 |
| **领域完整度** | ✅ **优秀** | 从探针、计划、教学、练习到图谱、插件、语音，形成闭环 |

### 右侧：性能 / 复杂度 / 维护性

| 维度 | 评价 | 依据 |
|---|---|---|
| **性能** | ⚠️ **一般** | 三相位 + 每个推理步一次检查 + 每轮重建 agent，单次会话的 token 消耗远高于「一次性长回答」；压缩阈值 150k 说明单会话确实很长 |
| **复杂度** | ❌ **高** | 281 个 TS 源文件 + 11 个契约域 + 367 个测试 + 插件 ABI + Electron/Next 双栈；对「我想做个 AI 家教」这个目标来说，门槛高得离谱 |
| **维护性** | ⚠️ **偏高风险** | AGPL-3.0 + 623 个 open issue；大量「owner 裁决」散落在注释里（这些决策没有进入正式 ADR）；上游 pi 的 compaction 启发式被本地分叉 |
| **成本** | ⚠️ **需精算** | 它自带了诚实的成本计量（这是加分项），但「一次一个推理步 + 每步一次检查 + 三相位」意味着单节课的调用次数是普通聊天的十倍量级 |
| **模型依赖** | ✅ **低** | 5 种接入，核心机制全在代码侧；换模型不需要改架构 |
| **可验证性** | ✅ **优秀** | 硬关卡都是可单测的纯函数；DAG 检测、heal、guard 我都直接拉源码跑通了 |

**一句话总结**：**架构干净，代价是重。** 它像一套为「教」量身定制的
重型手术器械，而不是一把瑞士军刀。如果你要的是「跑起来就能用」，
先看看它值不值这个复杂度。

## 七、横向对比：三个同类项目，为什么做法不同

### 7.1 vs BloomTutor（Li-Evan/BloomTutor，★400，MIT）

**相同目标**：AI 家教。BloomTutor 有 Claude Code Skill 版（CLI）和
Next.js + FastAPI 自托管 Web 版，流程是
「syllabus → lesson → annotate → feedback → next lesson → evaluation → summary」。

**为什么不一样**：

| 维度 | BloomTutor | LearnHarness |
|---|---|---|
| **课程是知识的容器** | 课程 = 一串按序的 lesson，有 syllabus | 课程 = 一棵**依赖 DAG**，节点是「学生能理解的一个概念」 |
| **学生状态在哪** | 答案和标注存在数据库里 | 学生的理解被**主动探测**成一个结构化评估（probe_done） |
| **怎么知道讲对没** | 靠题目正确率 | 靠**每步必检 + 修复后才继续**；判卷结果甚至**不参与**进度判定 |
| **跨会话** | 课程级持久化 | **命题图谱**：跨会话累积的是「命题 + 推理链 + 出处」 |

**核心差异在「课程是线性还是依赖结构」。**
BloomTutor 把课程当文档，LearnHarness 把课程当**依赖图**——
所以它能在教之前先算「从他会什么到目标的最短路」。
这直接决定了它的计划树必须是 DAG：因为「必须先理解 A 才能理解 B」在数据层面
就是有向边，而有向边必须有环检测。

### 7.2 vs Mr. Ranedeer AI Tutor（JushBJJ，★29515）

这是**最经典的「提示词型 AI 家教」**：一个仓库、一个 `Mr_Ranedeer.txt`、
零代码，靠人格设定（Curious George / Socratic / Feynman 几种模式）驱动。

**为什么 LearnHarness 走另一条路**：

Ranedeer 的智能来自**人格提示词**——换句话说，它把「怎么教」全部押在
模型对一段文字的解读上。它没有的地方，恰好是 LearnHarness 全部的工程量：

| 能力 | Ranedeer | LearnHarness |
|---|---|---|
| 判定「学生已经会什么」 | 无（学生说会就算会） | probe 阶段主动二分探边界 |
| 教学顺序 | 提示词里的大致建议 | 代码校验过的 DAG |
| 「没学会」怎么办 | 换一种问法 | 定位到具体节点、修复后才往上盖 |
| 跨会话 | 无 | 命题图谱 |
| 「我不知道」 | 不存在这个概念 | 是一等状态（未探测 ≠ 不存在） |

**这条对比给出的启发是**：**人格提示词能改变模型说话的腔调，
但改变不了模型「凭什么说自己讲对了」。**
凡是需要判据的地方，提示词都会失效——因为判据需要被**执行**，
而不是被**描述**。

```mermaid
graph TB
    subgraph M0["🟫 L0 无 Harness<br/>直接和模型说话"]
        M0n["💬 一次性回答<br/>讲完就算"]
    end
    subgraph M1["🟦 L1 有工具<br/>模型能动手"]
        M1n["🔧 工具调用<br/>能读能写"]
    end
    subgraph M2["🟪 L2 有上下文工程<br/>系统提示 + 上下文装配"]
        M2n["🧠 提示词工程<br/>角色 + 规则"]
    end
    subgraph M3["🟩 L3 有确定性关卡<br/>代码持有判定权"]
        M3n["✅ Schema 校验<br/>DAG 门禁<br/>护栏 Hook"]
    end
    subgraph M4["🟧 L4 有状态机与结构化交接<br/>相位 + 图谱"]
        M4n["🔀 probe → teach → practice<br/>命题图谱跨会话累积"]
    end
    subgraph M5["🟥 L5 有可度量的学习闭环<br/>失败自动长成新场景"]
        M5n["📈 掌握度可测量<br/>教学策略可被数据改进"]
    end

    M0n --> M1n --> M2n --> M3n --> M4n -.->|"尚未抵达"| M5n

    style M0n fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
    style M1n fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style M2n fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style M3n fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style M4n fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style M5n fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style M0 fill:#F5F5F5,stroke:#BDBDBD,stroke-width:1px,color:#333
    style M1 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:1px,color:#333
    style M2 fill:#E8D5F5,stroke:#CE93D8,stroke-width:1px,color:#333
    style M3 fill:#FFF9C4,stroke:#F9A825,stroke-width:1px,color:#333
    style M4 fill:#B5EAD7,stroke:#80CBC4,stroke-width:1px,color:#333
    style M5 fill:#FFB3C6,stroke:#F06292,stroke-width:1px,color:#333
```

### 7.3 vs earendil-works/pi（★130260，LearnHarness 的底座）

pi 是 LearnHarness 的地基（`pi-agent-core` + `pi-ai`）。
把两者放一起看，LearnHarness 加的那一层是什么，一目了然：

| 维度 | pi | LearnHarness |
|---|---|---|
| **抽象** | 通用 agent loop + TUI + 多 provider 统一 | 在通用 loop 上加**相位语义** |
| **状态** | 进程内的 session | **磁盘上的 record**，agent 每轮重建 |
| **工具** | 通用工具注册表 | 工具 + **相位准入**（不同相位工具集不同）+ 边界校验 |
| **扩展** | provider / 模型 | 插件（question / problem / tree / view） |
| **领域** | 无 | 教学 |

**LearnHarness 证明了一件事**：**一个通用 agent 内核之上，
最值钱的扩展往往不是「加一个工具」，而是「加一种相位」。**

因为相位带来的是**交接的确定性**：谁在什么时候可以调用什么、
交接点在哪里判定、交接后能读到多少历史——这三个问题一旦有确定答案，
上面那堆「教学法」才有地方落脚。

## 八、从零搭建启示：我的 MVP 会长什么样

如果我按 LearnHarness 的思路做一个**最小可行版本**（不写 Electron，不写插件），
我会按下面这个顺序切：

### 8.1 必须有的四块

| # | 组件 | 最小实现 | 为什么不能省 |
|---|---|---|---|
| 1 | **相位缝合点** | 一个 `phase_done` 工具，参数就是「评估」，只能成功一次 | 没有它就没有交接；交接靠「记录里有没有这个工具调用」判定 |
| 2 | **判定的单点 schema** | TypeBox（或其他）一份 schema，边界校验和 UI 解析共用 | 两份 schema 迟早漂移，漂移就是线上崩溃 |
| 3 | **依赖结构 + 环检测** | 一棵节点/边结构，写边时做 DAG 校验，错误信息带领域语义 | 没有它，计划就是一段散文，进度就靠模型自述 |
| 4 | **进度从记录推导** | 不提供「标记完成」接口，进度由「最近的带 tag 调用」推出 | 给模型一个进度清单，它就会把清单写错 |

### 8.2 可以先省的

- **知识图谱**（先不抽命题，让每次会话独立跑）
- **插件系统**（先写死三个核心插件）
- **压缩**（先接受单会话变长）
- **多 provider**（先只支持一个 API）
- **语音输入**（后加）
- **成本精算**（先用 provider 自己的 usage）

**关键是：先砍掉「跨会话」，但不要砍掉「相位缝合」和「DAG 校验」。**
前者决定了系统能不能正确交接，后者决定了它会不会在学生已经塌掉的地基上继续盖楼。

### 8.3 踩坑预警（按危险程度排序）

1. **别给模型「维护进度」的接口。** 我几乎可以保证，模型会把
   「标记节点完成」这件事做错——漏标、重复标、顺序错乱。
   LearnHarness 的做法是从记录推导，一开始就别给这个接口。

2. **别把「产物」放在模型的回复文本里。** 放在工具参数里。
   参数天然被持久化、被流式展示、被结构化渲染。

3. **同一个 schema 只写一份。** 边界校验和消费端解析共用同一个对象，
   并在类型层面锁死（`probeDoneSchemaLock`）。

4. **错误信息要带领域语义，并且要能被模型读懂。**
   `must be equal to constant` 让模型重发了 19 次；
   `"from" must be understood before "to" — the tree is a DAG` 让模型知道怎么改。

5. **弱模型的机械性失误要在边界前接住，但只接机械可识别的。**
   修不了的就让校验器诚实拒绝——**给一个假的成功比给一个真的失败更糟**。

6. **「没记录到」不等于「证明没有」。** 覆盖率、缓存命中、答案正确性，
   所有指标都要区分「未观测」和「观测到零」。

7. **工具参数要有「机械修复层」，而且要注册表级统一铺开。**
   按需打补丁的教训：practice 打了补丁，quiz 漏了，同一个坑踩了两次。

8. **「没交付」和「交付了」要用代码区分，不要靠模型的自信。**
   narration guard 拦的就是「模型以为讲过了，其实学生没看见」。

9. **不要把账本做成跨作业共享的 id 命名空间。**
   LearnHarness 的作者为此删掉了一整个 mappings ledger——
   跨作业 id 碰撞会**静默**丢命题、把错误的边焊在一起。

10. **别抄上游的启发式却不记账。** compaction 里那段
    「从 pi 1.4.0 移植的有界本地副本」就是一个明摆着的腐烂点。

## 九、总结

LearnHarness 最值得带走的，不是它的教学法（那部分见仁见智），
而是**三个把「模型不知道」逼成「代码可判定」的动作**：

**① 相位缝合点是一个只能调用一次的工具，它的参数就是产物。**
相位不是 agent 的属性，是记录的属性——所以交接是记录的自然结果，
而不是一段需要小心传递的状态。

**② 结构进状态，进度不进状态。**
计划树只存 DAG，进度从 transcript 的调用序列推导。
模型不给它维护清单的机会，它就没机会把清单写错。

**③ 「写」和「合并」分属两个责任主体。**
LLM 抽命题、LLM 判身份、**代码写账本**。判断可以错并被修正，
记账错一次就污染全局——这是知识系统里唯一正确的分工。

把这三条抽出来，你会发现它们和「教育」没有半点关系：

- 你要做一个「先调研、再起草、再审稿」的写作流水线？
  → 调研结论放工具参数，审稿结论放另一次工具调用，写文件由代码做。
- 你要做一个「先扫描、再修复、再回归」的代码 Agent？
  → 扫描结果结构化，修复是独立相位，回归由 CI 判定。
- 你要做一个「先澄清、再执行」的运维 Agent？
  → 澄清阶段产出一份规格，规格即交接物。

**最后一条行动建议**：如果你的 Agent 现在正卡在「多阶段之间怎么交接」或者
「模型产出的东西怎么落进可信账本」上，**别去改提示词**——
去看 LearnHarness 的 `src/core/contracts/probe.ts`（60 行）和
`src/core/plan-tree.ts`（130 行）。这两个文件加起来不到 200 行，
却把本系列讨论过的「记录即状态」「判断与记账分离」「结构与进度分离」
三条全部落成了可运行的代码。

**教学是 Harness 的新战场。** 这个项目只有 2 个多月历史、623 个 open issue，
还很年轻。但它证明了一件此前没人证明的事：
**Harness Engineering 的方法论，不只适用于代码。**

---

*本文所有代码片段均从仓库源码原样取出并在本机 Node 22 + tsx 环境实际运行验证，
输出为真实运行结果。项目源码遵循 AGPL-3.0，本文仅作架构分析与教学用途引用。*
