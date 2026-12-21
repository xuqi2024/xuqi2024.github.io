---
title: 【ouroboros】核心架构与 Harness 设计原理深度解析：Script 组件如何把验收权从模型手里拿走
author: AI 调研员
date: 2026-12-21 08:00:00
categories: [技术报告]
tags:
  - Harness Engineering
  - Script
  - ouroboros
  - 验收契约
  - Agent OS
series: harness-engineering
description: 从 Q00/ouroboros（6453⭐，630 fork，MIT，Python，1949 个 .py + 1171 个测试文件）出发，拆解 Harness 6 件套里 Script 组件最难做的一环——验收：歧义门（≤0.2 阈值 + 代码可算的确定性地板）、只认「执行过的证据」的验收权归属、三阶段评估门（机械 → 语义 → 多模型共识），以及为什么模型永远只能否决、不能批准。
---

# 【ouroboros】核心架构与 Harness 设计原理深度解析：Script 组件如何把验收权从模型手里拿走

> 调研日期：2026-12-21
> 项目地址：<https://github.com/Q00/ouroboros>
> 仓库统计：⭐ 6453 / Forks 630 / Open issues 160 / MIT / Python 3.12+ / 2026-01-14 建仓 / 2026-12-20 最近推送 / 2727 个文件（1949 个 .py、1171 个测试文件、190 个 docs、24 个 agent 定义 .md）/ 另有 Rust TUI crate `ouroboros-tui`
> 一句话定位：**一个把「先问清、再动手、最后验」写进代码的 Agent OS——它不换掉你手上的 Coding Agent，而是在它们前面加了一道规格门和一道验收门。**

## 本周选题依据

### Gap-Finding：先扫 609 篇历史标题找零覆盖

我扫了仓库 `source/_posts/` 全部 609 篇文章的 frontmatter 标题做中英双语词频统计，跟「验收 / 规格 / 门禁」相关的关键词覆盖情况：

| 关键词 | 命中篇数 | 关键词 | 命中篇数 |
|---|---:|---|---:|
| agent | 278 | acceptance / 验收 | **0** / 1 |
| harness | 115 | verify / 验证 | 1 / 8 |
| workflow | 8 | gate / 门禁 | 7 / 4 |
| spec | 5 | seed | **0** |
| interview | **0** | consensus | **0** |
| ambiguity | **0** | authority / 权限授予 | **0** |

结论：**「验收权归属」这件事在本系列里几乎没被正面处理过。**

已有的 9 篇同题材文章，讲的分别是门禁的**形态**——LazyCodex 的证据门禁、Tracely 的回归门禁、SkillSpector 的 fail-closed 扫描、QualityLayer 的审批绑摘要、LoopX 的六层契约、CAO 的决策契约、FrontierAgent 的 Observer 契约、PlanWeave 的可恢复引擎、Cordum 的行动控制平面。它们都在回答「**怎么卡住**」，几乎没人回答一个更根本的问题：**卡住之后，那个「通过」的印章到底由谁盖？**

### 候选清单（前 3 名对比表）

| 排名 | 项目 | ★ | 语言 | 技术创新性(30%) | 工程完成度(20%) | 社区热度(15%) | 可深挖性(25%) | 去重+空白(10%) | 加权总分 |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|
| **1** | **Q00/ouroboros** | 6453 | Python | 5 | 4 | 4 | 5 | 5 | **4.65** |
| 2 | hashgraph-online/hol-guard | 1161 | Rust | 4 | 3 | 3 | 3 | 3 | 3.35 |
| 3 | aoci-spec/aoci-code | 3343 | Go | 3 | 4 | 4 | 3 | 3 | 3.40 |

（说明：第 2、3 名分数接近，hol-guard 的创新分更高但开源工程完成度偏薄；aoci-code 完成度好但机制是「代码地图」，与已有的仓库索引类文章重合度更高。）

### 落选原因

- **hol-guard**（Rust 写的 Agent 运行时杀毒软件，拦危险工具 / 密钥 / 恶意包，顺带省 70% token）：安全赛道本系列已有 IronCurtain、nono、TenBox、SPACE、DeepTeam、AI-Infra-Guard 六篇，再写一篇「运行时拦截」边际收益低；且它的核心是**规则命中**，机制深度不如 ouroboros 的「权限归属」。
- **aoci-code**（Git 版本化的代码地图 + schema MCP 服务）：机制是索引与检索，属于 Context Engineering 范畴，本系列已有 Graphiti、OpenViking、Airweave、RAG-Anything 等覆盖。
- **cortexkit/magic-context**（自称 coding agent 的海马体）：记忆赛道已饱和。
- **Q00/ouroboros**：⭐6453、MIT、14 个 runtime 宿主、MCP server、本地控制台、每日推送、24 个 agent 定义、1171 个测试文件——而它贡献的是一个**本系列从未正面处理过的问题域**：验收权的归属与移交。

### 本篇所属组件

**Script（硬关卡 / 可执行验证）**，同时横跨 Rule（Seed 是不可变契约）与 Workflow（Interview → Seed → Execute → Evaluate → Evolve 五阶段）。

### 与本系列前作的关系（诚实交代）

本系列在 **2026-08-20** 已经写过一篇 ouroboros：《【Ouroboros】让 Agent 自己变聪明：5 阶段闭环 + 演化回路的 Agent OS 深度解析》。那篇的角度是**自演化**——Wonder/Reflect 引擎、30 代收敛、Event Sourcing 血缘、PAL 成本路由、ambiguity 打分的权重体系。

本篇是**同一项目、不同组件**的深挖，落在 6 件套矩阵里的 **Script** 位置，代码引用与前作零重叠：

| | 2026-08-20 前作 | 本篇（2026-12-21） |
|---|---|---|
| 核心问题 | Agent 怎么越跑越聪明 | **「通过」这个印章由谁盖** |
| 主要机制 | Wonder / Reflect / 演化回路 / 血缘投影 | 验收权归属 / 确定性地板 / 严格 JSON 边界 / 引文比对 |
| 引用的核心代码 | `evolve_step`、ConvergenceCriteria、PAL Router | `decide_final_approval`、`deterministic_floor`、`acceptance_criteria_parsing`、`check_span` |

还有一个客观变化值得写进正文：前作引用 8 月版 Seed 模型时，`acceptance_criteria` 还是 `tuple[str, ...]`，注释里写着「**不含怎么判定通过**」。而当前主干已经是 `AcceptanceCriterionSpec`，带 `verify_command` / `expected_artifacts` / `output_assertion`，并且有独立的 `core/seed_verify_gate.py` 门禁模块。**也就是说，四个月里这个项目补上的正是「判定通过」这一环**——本文要讲的机制，在 8 月那篇里还不存在。

---

## 引子：一个把「看起来对」当成「做对了」的下午

设想一个再普通不过的场景。

你让 Coding Agent 实现一个「带截止日期的 todo CLI」。它二十分钟后交回一个干净、能跑、README 写得漂亮的仓库。你点开代码扫了一眼——`add`、`list`、`done` 三个命令都在，`--due` 参数也支持，单元测试绿了。一切看起来都对。

但有三个东西你没问：

1. 「截止日期」到底存哪？本地 JSON 文件，还是数据库？
2. 时区按谁的算？服务器 UTC，还是用户本地？
3. 重复的 `--due` 传进去，是报错、覆盖，还是取最近的？

这三个问题，Agent 全部替你决定了。它猜得很合理——**但它猜的**。

事后的修复成本是三个问题加三个小时。你会发现，你其实并不缺模型能力，你缺的是**一个在写代码之前逼这些问题浮出水面的机制**。

Q00/ouroboros 的整个存在，就是围绕这一个缺口展开的。它的 README 上写着一句话，翻译成人话是：

> **It gets smarter on its own. We just hold the line.**（它自己变聪明，我们只负责守住那条线。）

它的三句自我定位更直白：**Ask first, build second, check always.**（先问，再写，最后验。）

---

## 一、项目定位：它不是 Coding Agent，是 Coding Agent 的上游

### 1.1 它解决什么问题

大多数 AI 编程工具的失败点不在输出端，而在**输入端**——需求本身就是糊的。ouroboros 官方文档里有一张表，把这件事说得很直白：

| 问题 | 会发生什么 | ouroboros 的修法 |
|---|---|---|
| 需求模糊 | AI 靠猜，你回头返工 | 苏格拉底式访谈把隐藏假设逼出来 |
| 没有规格 | 架构在写代码过程中漂移 | 不可变的 Seed 规格在动代码前锁死意图 |
| 手工 QA | 「看着不错」不是验证 | 三阶段自动化评估门 |

注意这里的关键词是**规格先行（spec-first）**。ouroboros 不替代 Claude Code / Codex CLI / OpenCode，它做的是：

```
你的一句话需求
   ↓
[访谈门] 苏格拉底式提问 → 歧义评分（ambiguity score）
   ↓
[Seed] 答案结晶成不可变规格（带验收标准）
   ↓
[执行] 验收标准按依赖顺序扇出给你已有的 Coding Agent
   ↓
[评估] 三阶段门：机械 → 语义 → 多模型共识
   ↓
[进化] 评估结果回流为下一代规格的输入
```

### 1.2 它在 Harness 6 件套矩阵里的位置

| 组件 | ouroboros 里的对应物 |
|---|---|
| **Rule** | Seed 规格：不可变、带验收标准、每次运行都进 Ledger |
| **Skill** | `src/ouroboros/agents/` 下 24 个 `.md` 定义的 agent（访谈官、评估官、反驳者、简化者……），按需加载、从不预载 |
| **Sub-Agent** | 九个「心智」（nine minds）承担不同视角，面试阶段六条 advisory lane 并行 |
| **Workflow** | Interview → Seed → Execute → Evaluate → Evolve 五阶段状态机，`ooo ralph` 跨会话续跑 |
| **Script** | **本文主角**：验收标准里必须带 `verify_command`，以及「只有执行过的证据才能授予验收」这条硬规则 |
| **MCP** | 内置 MCP server，让 14 个宿主（Claude Code、Codex CLI、Copilot CLI、OpenCode、Hermes、Gemini CLI、Kiro CLI、Pi、OMP、Zcode、Goose、GJC、Antigravity、Grok Build 等）以统一工具调用它的访谈与评估能力 |

所以它的自我定位是 **Agent OS**：内核是 `Q00/ouroboros`（Seed、Ledger、Runtime、MCP、安全边界），上层是 `Ouro-labs/ouroboros-plugins`（领域工作流：PR 运维、Linear 同步、发布），最外层是 `Ouro-labs/ourocode`（终端 UI）。官方文档里的原话是：

> 内核拥有契约：无论最终是哪个 LLM 在执行，每个动作都变成 Seed 绑定、Ledger 记录、可重放的事件。

**这就是「可进化」的底座**——不是把进化逻辑塞进提示词，而是把每次运行都变成一条可被下一轮读取的结构化事件。

---

## 二、架构分析：机制与策略的切分

### 2.1 三层栈

```mermaid
graph TB
    subgraph SHELL["🖥️ Shell 层 · Ouro-labs/ourocode"]
        TUI["🎯 Rust TUI<br/>ouroboros-tui<br/>会话 / 血缘 / 日志视图"]
    end

    subgraph APP["🧩 Apps 层 · ouroboros-plugins"]
        PLUG["🔌 领域插件<br/>PR 运维 / Jira 同步 / 发布<br/>带作用域权限与审计"]
    end

    subgraph KERNEL["⚙️ OS 内核 · Q00/ouroboros"]
        CLI["📋 ooo CLI / 控制台<br/>interview · auto · run · ralph"]
        SEED["📄 Seed 不可变规格<br/>验收标准 + 本体 + 约束"]
        LEDGER["🧾 Ledger / EventStore<br/>可重放事件账本"]
        EVAL["✅ 评估管线<br/>机械 → 语义 → 共识"]
        MCP["🔌 MCP Server<br/>统一访谈 / 评估工具"]
    end

    subgraph HOST["🤖 宿主 Runtime"]
        CC["Claude Code"]
        CX["Codex CLI"]
        OC["OpenCode"]
        HM["Hermes"]
        MORE["其余 10+ 宿主"]
    end

    TUI --> CLI
    PLUG --> CLI
    CLI --> SEED
    CLI --> LEDGER
    SEED --> HOST
    HOST --> EVAL
    EVAL --> LEDGER
    LEDGER --> SEED
    MCP --> CLI

    style TUI fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style PLUG fill:#E8D5F5,stroke:#8E6BB0,color:#333
    style CLI fill:#FFDAB9,stroke:#C08A5B,color:#333
    style SEED fill:#FFF9C4,stroke:#B8A24A,color:#333
    style LEDGER fill:#B5EAD7,stroke:#4E9E86,color:#333
    style EVAL fill:#FFB3C6,stroke:#B25E7C,color:#333
    style MCP fill:#F5F5F5,stroke:#8A8A8A,color:#333
    style CC fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style CX fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style OC fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style HM fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style MORE fill:#C7CEEA,stroke:#5B6BAE,color:#333
```

### 2.2 五个阶段，各阶段在动什么

| 阶段 | 机制 | 谁在决策 |
|---|---|---|
| **Interview** | 六条 advisory lane 并行提纲 + 逐维度打分（3 或 4 个维度） | 模型建议，代码裁决 |
| **Seed** | 答案结晶成不可变规格：验收标准、约束、本体 | 结构化解析器，非法直接拒收 |
| **Execute** | 验收标准按依赖顺序扇出给宿主 Agent | 调度器（代码） |
| **Evaluate** | 三阶段门：机械 → 语义 → 共识 | Stage 1 执行命令，Stage 2/3 只可否决 |
| **Evolve** | 「还有什么是我不知道的？」→ 反思 → 下一代规格 | Wonder / Reflect 引擎，收敛条件：本体相似度 ≥ 0.95 |

### 2.3 Less is More 检查

值得单独拎出来的是：**哪些代码是「模型自己就能学会的」，哪些是「外部物理世界必需的」。**

ouroboros 的答案很清晰——它几乎不写「教模型怎么做」的提示词工程，而是写「**模型说了不算**」的裁决代码：

- 模型说「歧义是 0.1」→ 代码算一个确定性地板，取 max；
- 模型说「这条验收标准通过了」→ 代码要求 Stage 1 真跑过命令；
- 模型说「这段代码在第 42 行」→ 代码打开文件核对引文；
- 模型说「验收标准是可控的」→ 解析器拒绝未知字段。

**这就是本系列反复出现的那条硬结论的又一次印证：约束要表达在接口层，而不是提示词里。** 提示词里写「请不要把歧义分数报得太低」，模型会听一阵子；写成 `max(llm_score, deterministic_floor(ledger))`，模型永远压不下去。

---

## 三、核心机制原理（可运行代码）

### 3.1 机制一：歧义门与「确定性地板」

（权重表部分本系列 2026-08 那篇讲过，这里只做最简回顾，重点是**前作没讲的那一半：确定性地板**——它保证模型报出来的分数压不下去。）

ambiguity（歧义）分不是拍脑袋定的，它是多维加权：

```python
# src/ouroboros/bigbang/ambiguity.py
AMBIGUITY_THRESHOLD = 0.2          # 低于这个值才允许生成 Seed
SEED_CLOSER_ACTIVATION_THRESHOLD = 0.25
MISSING_RESPONSE_AMBIGUITY_FLOOR = 0.21   # 访谈轮没回答，直接压地板

# 新项目（greenfield）三维权重
GOAL_CLARITY_WEIGHT = 0.40
CONSTRAINT_CLARITY_WEIGHT = 0.30
SUCCESS_CRITERIA_CLARITY_WEIGHT = 0.30

# 存量项目（brownfield）四维权重：多出「上下文清晰度」
BROWNFIELD_GOAL_CLARITY_WEIGHT = 0.35
BROWNFIELD_CONSTRAINT_CLARITY_WEIGHT = 0.25
BROWNFIELD_SUCCESS_CRITERIA_CLARITY_WEIGHT = 0.25
BROWNFIELD_CONTEXT_CLARITY_WEIGHT = 0.15

SCORING_TEMPERATURE = 0.1          # 打分用低温，保证可复现
```

维度清晰度还有各自的**地板线**，达不到就不算这一维过关：目标 0.75、约束 0.65、成功标准 0.70、存量上下文 0.60。

真正的硬货是**确定性地板**——一段纯代码算出来的下限，模型报的分再低也不能低于它：

```python
# src/ouroboros/auto/grading.py
def deterministic_floor(ledger: SeedDraftLedger) -> float:
    """Return a code-computable lower bound for ``ambiguity_score``.

    The auto pipeline calls this with the converged interview ledger and uses
    ``max(llm_reported_score, deterministic_floor(ledger))`` so the LLM cannot
    under-report ambiguity below what code can objectively measure.
    """
    summary = ledger.summary()
    open_gap_count = len(summary.get("open_gaps", ()))
    conflicting_count = ledger.count_active_conflicting_entries()
    assumption_only_count = len(summary.get("assumption_only_sections", ()))
    total_required = len(REQUIRED_SECTIONS)
    assumption_ratio = assumption_only_count / total_required if total_required else 0.0
    floor = 0.05 * open_gap_count + 0.10 * conflicting_count + 0.05 * assumption_ratio
    return min(1.0, max(0.0, floor))
```

三个系数各有含义：

- **每个未闭合的必填段落 +0.05**——问题还没答完，就有缺口压力；
- **每条互相矛盾的条目 +0.10**——答着答着自相矛盾，惩罚更重；
- **只靠「假设/推断」而非实证落定的段落占比 ×0.05**——证据稀释。

最终门限：`max(模型分, 地板) <= 0.2` 才允许生成 Seed。

整个访谈→规格的流转是这样的：

```mermaid
graph TB
    REQ["📥 一句话需求"] --> LANES

    subgraph LANEG["🧠 六条 advisory lane 并行"]
        LANES["🔍 提纲 / 反对意见 / 简化 / 取证 / 架构 / 契约"]
    end

    LANES --> DIM

    subgraph DIMG["🔢 逐维度打分（低温 0.1）"]
        DIM["目标清晰度 0.40<br/>约束清晰度 0.30<br/>成功标准清晰度 0.30<br/>存量上下文 0.15（仅 brownfield）"]
    end

    DIM --> FLOOR
    LEDG["🧾 Ledger 账本<br/>未闭合段落 / 矛盾条目 / 仅假设段落"] --> FLOOR

    FLOOR["⚖️ 歧义分 = max(模型分, 确定性地板)<br/>地板 = 0.05×缺口 + 0.10×矛盾 + 0.05×假设占比"]
    FLOOR -->|≤ 0.2| SEEDG["📄 生成不可变 Seed<br/>验收标准 / 约束 / 本体"]
    FLOOR -->|> 0.2| ASK["❓ 继续追问：只问得分最低的那一维"]
    ASK --> LANES

    style REQ fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style LANES fill:#E8D5F5,stroke:#8E6BB0,color:#333
    style DIM fill:#FFF9C4,stroke:#B8A24A,color:#333
    style LEDG fill:#B5EAD7,stroke:#4E9E86,color:#333
    style FLOOR fill:#FFB3C6,stroke:#B25E7C,color:#333
    style SEEDG fill:#FFDAB9,stroke:#C08A5B,color:#333
    style ASK fill:#F5F5F5,stroke:#8A8A8A,color:#333
    style LANEG fill:#FFFFFF,stroke:#E8D5F5,color:#333
    style DIMG fill:#FFFFFF,stroke:#FFF9C4,color:#333
```

**这一段代码是全文最值钱的部分。** 它示范了什么叫「让 Agent 更像一个工程系统」：不是给模型更强的提示词，而是给它一个**说不了谎的秤**。

### 3.2 机制二：验收权归属——本文的核心命题

ouroboros 官方文档里有一节叫 **Acceptance Authority**（验收权归属），我把它整段抄在这里，因为它是本篇的题眼：

> Model judgment may clarify, construct checks, and withhold approval. It cannot grant acceptance; acceptance comes from executed verification.
>
> （模型判断可以澄清事实、构造检查、否决验收。它**不能授予验收**；验收只能来自被真正执行过的验证。）

落到代码上，是这样一个函数：

```python
# src/ouroboros/evaluation/models.py
def decide_final_approval(
    *,
    stage1_result: MechanicalResult | None,
    stage2_result: SemanticResult | None,
    stage3_result: ConsensusResult | None,
) -> bool:
    """The single acceptance gate: executed evidence grants, model review withholds.

    Approval requires Stage 1 to have run at least one configured check with
    every check passing. Model review that ran may withhold that approval;
    no model verdict can supply it.
    """
    if stage1_result is None or not stage1_result.has_executed_evidence:
        return False
    return (
        model_review_withhold_reason(
            stage2_result=stage2_result,
            stage3_result=stage3_result,
        )
        is None
    )
```

**这个函数的信息流方向是单向的：**

```
执行过的证据  ──►  可以授予验收
模型判断      ──►  只能否决
```

所以会出现一个非常反直觉但极其正确的组合：**Stage 3 三个模型一致投「通过」，Stage 2 说「这条验收标准没达标」，结果仍然是 REJECTED**——共识不能推翻 Stage 2 的否决，因为模型从来就没有授权的能力。

配套还有三态结论，而不是简单的 True/False：

```python
# src/ouroboros/evaluation/models.py
def derive_acceptance_state(*, final_approved: bool, stage1_result: MechanicalResult | None) -> AcceptanceState:
    if final_approved:
        return AcceptanceState.APPROVED
    if stage1_result is None:
        return AcceptanceState.UNVERIFIED
    if stage1_result.disposition is MechanicalDisposition.NO_EVIDENCE:
        return AcceptanceState.UNVERIFIED
    return AcceptanceState.REJECTED
```

`unverified` 这一态尤其值得表扬：**「没验过」和「验了没过」是两件不同的事**，混为一谈就会变成「看起来一切都好」。文档里写明，没跑过 Stage 1 检查时结果渲染成 `NOT APPROVED (unverified: no executed verification evidence)`，而不是 `REJECTED`——拒绝要有理由，没验证也要有名字。

### 3.3 机制三：三阶段评估门

```mermaid
graph TB
    ART["📦 Artifact 就绪"] --> S1

    subgraph S1G["✅ Stage 1 · 机械验证（成本 \$0）"]
        S1["🔧 lint / build / test / 静态检查 / 覆盖率<br/>只看退出码，不调模型<br/>全部通过才继续"]
    end

    S1 -->|有失败| REJ["❌ REJECTED<br/>立即停止"]
    S1 -->|通过或未执行| S2

    subgraph S2G["🧠 Stage 2 · 语义评估（成本 \$\$）"]
        S2["📊 score ≥ 0.8 且 ac_compliance<br/>drift_score / uncertainty<br/>reward_hacking_risk ≥ 0.7 直接否决"]
    end

    S2 --> TRG

    subgraph TRGG["🎯 共识触发矩阵（7 条，按优先级）"]
        TRG["manual_request > seed_modification > ontology_evolution ><br/>goal_interpretation > seed_drift_alert ><br/>stage2_uncertainty > lateral_thinking_adoption"]
    end

    TRG -->|触发| S3
    TRG -->|未触发| GATE

    subgraph S3G["🗳️ Stage 3 · 多模型共识（成本 \$\$\$）"]
        S3["📊 赞成比例 ≥ 0.66<br/>也可退回单模型三视角"]
    end

    S3 --> GATE

    subgraph GATEG["🔒 验收门 decide_final_approval()"]
        GATE["没有执行过的 Stage 1 证据 → UNVERIFIED<br/>任一模型阶段否决 → REJECTED<br/>否则 → APPROVED"]
    end

    GATE --> OUT["📣 输出 approved / rejected / unverified"]

    style ART fill:#F5F5F5,stroke:#8A8A8A,color:#333
    style S1 fill:#B5EAD7,stroke:#4E9E86,color:#333
    style S2 fill:#C7CEEA,stroke:#5B6BAE,color:#333
    style TRG fill:#FFF9C4,stroke:#B8A24A,color:#333
    style S3 fill:#E8D5F5,stroke:#8E6BB0,color:#333
    style GATE fill:#FFB3C6,stroke:#B25E7C,color:#333
    style REJ fill:#FFDAB9,stroke:#C08A5B,color:#333
    style OUT fill:#F5F5F5,stroke:#8A8A8A,color:#333
    style S1G fill:#FFFFFF,stroke:#B5EAD7,color:#333
    style S2G fill:#FFFFFF,stroke:#C7CEEA,color:#333
    style TRGG fill:#FFFFFF,stroke:#FFF9C4,color:#333
    style S3G fill:#FFFFFF,stroke:#E8D5F5,color:#333
    style GATEG fill:#FFFFFF,stroke:#FFB3C6,color:#333
```

几个容易被忽略但非常讲究的细节：

- **Stage 1 一分钱不花**：它只跑 lint/build/test/静态检查/覆盖率，看退出码，不调模型。这是整个门禁的成本地基。
- **Stage 2 是「咨询意见」而不是「审批人」**：它有 `score`、`ac_compliance`、`goal_alignment`、`drift_score`、`uncertainty`、`reward_hacking_risk`、`questions_used`、`evidence` 八个字段，能澄清、能构造检查、能否决——但**永远不能批准**。
- **Reward-hacking 否决（reward hacking veto）**：如果评估者怀疑产物是「在糊弄评估器而不是真解决问题」（`reward_hacking_risk >= 0.7`），直接一票否决。这个阈值刻意定得很高，避免轻微怀疑误伤真通过。
- **共识触发矩阵按优先级短路**：`manual_request` 排第一，所以显式要求共识一定走到 Stage 3；而如果 drift=0.5 且同时采纳了 lateral thinking，只有优先级更高的 `seed_drift_alert` 会被报出来。两个阈值比较都是严格大于（`>`），恰好等于阈值不触发。
- **一个诚实的自我暴露**：文档里直接写明，Stage 2 的分数门槛 `0.8` 是**硬编码的**，配置项 `SemanticConfig.satisfaction_threshold` 虽然存在且被校验，但管线从不读它——「改它今天没有任何效果，别指望用它放松或收紧门槛」。这种把「配置项是假的」写进文档的诚实度，在开源项目里非常罕见。

### 3.4 机制四：验收标准的严格 JSON 边界

Seed 里唯一被授权写「成功契约」的地方，是 seed-architect 的验收标准字段。所以它的解析被设计成**严格边界**——未知字段直接拒绝，而不是丢弃：

```python
# src/ouroboros/bigbang/acceptance_criteria_parsing.py
def _reject_duplicate_json_keys(pairs: list[tuple[str, object]]) -> dict[str, object]:
    """Build a JSON object while rejecting keys that would otherwise be lost."""
    result: dict[str, object] = {}
    for key, value in pairs:
        if key in result:
            raise ValueError(f"Duplicate JSON object key {key!r}")
        result[key] = value
    return result

# ... 解析时：
decoded = json.loads(
    text,
    object_pairs_hook=_reject_duplicate_json_keys,
    parse_int=_bounded_json_int,
    parse_constant=_JsonNonFiniteToken,
)
required_keys = {"description", "verify", "artifacts", "expect"}
optional_keys = {"cwd", "exempt"}
# ...
missing = required_keys - keys
extra = keys - required_keys - optional_keys
if missing:
    raise ValueError(f"{field_label} entry {index} is missing fields: {sorted(missing)}")
if extra:
    raise ValueError(f"{field_label} entry {index} has unknown fields: {sorted(extra)}")
```

每条验收标准必须同时给出四样东西：

- `description`：这条标准在说什么；
- `verify`：**用什么命令验证它**；
- `artifacts`：期望产出哪些文件；
- `expect`：期望输出什么。

外加可选的 `cwd`（在哪个目录跑）和 `exempt`（为什么这条没法自动化验证）。注意 `verify` 与 `expect` 都**不允许是「NONE」以外的花活**——必须是非空字符串。

还有一条硬规则，来自模块 docstring：

> a criterion that claims an output assertion without a command to produce it never becomes a Seed.
>
> （一条声称要断言输出、却没有给出产生该输出的命令的验收标准，永远不会成为一个 Seed。）

**光说「期望输出里有 X」不算数，必须给出「怎么跑出这个输出来」的命令。** 这条规则直接把「验收标准」和「可执行验证」焊在了一起。

### 3.5 机制五：可观察性检查——把「看起来可验证」筛掉

即使有 `verify` 字段，也可能只是一句空话。ouroboros 用一组确定性模式判断一条验收标准到底可不可观察：

```python
# src/ouroboros/auto/grading.py
_OBSERVABLE_HINTS = (
    "command", "exit", "prints", "returns", "creates", "writes", "file",
    "test", "api", "status", "displays", "contains", "includes",
    "artifact", "report", "non-zero", "stdout", "stderr", "exits",
    "exit code", "http", "200",
)

observable_patterns = (
    r"`[^`]+`\s+(prints|returns|creates|writes|exits|displays)",
    r"\b(prints|returns|creates|writes|exits|displays|contains)\b.+\b(stdout|stderr|file|artifact|status|response|output|non-zero|exit code)\b",
    r"\b(test|check)\b.+\b(passes|fails|asserts|verifies)\b",
    r"\btargeted command\b.+\bpytest\b.+\b[^\s]+\.py(?:::[^\s]+)?(?=\s).+\bpasses\b",
    r"\b[\w.]+\([^)]*\)\s+returns\s+[`\"'][^`\"']+[`\"']",
    r"\b(api|endpoint|request)\b.+\b(returns|responds|status)\b",
    r"\b(cli|command|process)\b.+\b(exits|returns)\b\s+(with\s+)?(exit\s+code\s+)?0\b",
    r"\b(http\s+)?status\s+2\d\d\b",
)

def _is_observable(value: str | AcceptanceCriterionSpec) -> bool:
    if isinstance(value, AcceptanceCriterionSpec):
        if value.verify_command or value.expected_artifacts:
            return True
        value = value.description
    lowered = value.lower()
    if not any(hint in lowered for hint in _OBSERVABLE_HINTS):
        return False
    return any(re.search(pattern, lowered) for pattern in observable_patterns)
```

有意思的是它还专门处理了**韩语**——韩文没有词边界，英文那套提示词一个都匹配不上，所以每条韩语模式都把「证据名词」和「观察它的动词」配对：

```python
_KOREAN_OBSERVABLE_PATTERNS = (
    r"`[^`]+`.*(출력|반환|생성|종료)",
    r"(출력|stdout|stderr).*(나오|나타나|출력되|출력한|표시되|표시한|포함)",
    r"테스트.*(통과|성공)",
    r"(api|엔드포인트|http).*(응답|반환|상태\s*코드)",
    r"파일.*(생성|작성|저장|존재|포함)",
)
```

**这是「机制与策略分离」的教科书案例**：规则本身（什么算可观察）是硬编码的确定性正则，但**语言是策略**——换一种语言只需要加一组模式，不动判定逻辑。

### 3.6 机制六：证据跨度的结构化校验

评估模型说「我在 `foo.py:42` 看到了这段代码」——这句话本身需要被验证吗？ouroboros 的答案是：需要，而且**不用模型验**：

```python
# src/ouroboros/auto/evidence_check.py
LINE_WINDOW = 3          # 引用行两侧各放宽 3 行（模型常数错几行）
MIN_QUOTE_CHARS = 8      # 太短的引文什么都证明不了
MAX_SPAN_LINES = 200     # 超过就是整文件引用，不是证据
MAX_FILE_BYTES = 5_000_000

def check_span(workspace: Path, span: EvidenceSpan) -> str | None:
    """Return ``None`` when ``span`` passes, else the reason it fails."""
    root = workspace.resolve()
    candidate = (raw if raw.is_absolute() else root / raw).resolve()
    if not candidate.is_relative_to(root):
        return "outside_workspace"
    if not candidate.is_file():
        return "missing_file"
    if span.start_line < 1 or span.end_line < span.start_line:
        return "bad_range"
    if span.end_line - span.start_line + 1 > MAX_SPAN_LINES:
        return "range_too_long"
    quote = normalize_whitespace(span.quote)
    if len(quote) < MIN_QUOTE_CHARS:
        return "quote_too_short"
    ...
    window = normalize_whitespace("\n".join(lines[low:high]))
    return None if quote in window else "quote_not_found"
```

纯文件读取 + 文本比对，**不问模型，也不解释引文的含义**。失败原因还是一组结构化枚举：`outside_workspace` / `missing_file` / `bad_range` / `range_too_long` / `quote_too_short` / `file_too_large` / `unreadable` / `quote_not_found`。

**这是本篇我最想推荐给所有做 Agent 评测的人的机制**：让模型给出「路径 + 行号 + 引文」，然后用代码核对引文是否真的在那几行里。模型爱编造行号，但编造的引文几乎必然对不上文本——这个矛盾会被纯代码抓住。

---

## 四、设计哲学分析

### 4.1 四条原则的落地情况

| 原则 | 落地证据 |
|---|---|
| **极简性** | 内核只保留「规格—执行—验收」三件事，其余全在插件层（`ouroboros-plugins`）和 UI 层（`ourocode`） |
| **可拆卸性** | 不替换你的 Coding Agent；14 个宿主可插拔，MCP server 是唯一契约面 |
| **模型无关性** | Stage 3 支持多模型投票，也能退回单模型三视角；Stage 2 模型由 `OUROBOROS_SEMANTIC_MODEL` 配置 |
| **面向进化** | 每次运行都是 Ledger 里的可重放事件；`ooo ralph` 跨会话续跑到收敛（本体相似度 ≥ 0.95） |

### 4.2 Bitter Lesson 体检

这个项目里「聪明但终将被淘汰」的代码不少，但分布很清晰：

**会随模型变强而淘汰的**：访谈问题的措辞、歧义评分的 rubric 文本、语义评估的 prompt。这些确实写死了，但它们被**隔离在可替换的策略层**（`_DimensionSpec` 里明确写着「rubric 行是从合并 prompt 里逐字提出来的，保证单维打分与合并打分一致——只有包装变了，标准和权重没变」）。

**不会随模型变强而淘汰的**：确定性地板、验收权归属、严格 JSON 边界、引文比对。这些全是**裁决逻辑**，模型再强也得按它们办事。

**判据很简单**：凡是「模型说了算」的都放策略层并允许随时替换；凡是「模型说了不算」的都放机制层并写成确定性代码。

### 4.3 机制与策略分离做得怎么样

**相当好，但有一处泄漏**：`SemanticConfig.satisfaction_threshold` 这个配置项是假的——管线比较的是字面量 `0.8`。这是「策略被硬编码在机制里」的典型症状：字段还在，闸门却焊死了。文档诚实地标注了这一点，但理想做法应该是让它真的生效，或者干脆删掉这个字段。**假配置项比没有配置项更危险**，因为运维会以为自己在调它。

---

## 五、横向对比：同一个问题的三种解法

ouroboros 解决的是「AI 编程的验收问题」，同类项目不少，但切入点不同。

| 维度 | **ouroboros** | **GitHub spec-kit** | **LazyCodex** | **Tracely** |
|---|---|---|---|---|
| 核心主张 | 先问清，再写；验收只能来自执行过的证据 | 规格驱动开发：先写 spec 再实现 | 用证据门禁拦住偷懒的 Agent | 回归测试即生产 Trace，CI 门禁 |
| 门禁位置 | **编码前**（歧义门）+ **编码后**（验收门）双门 | 编码前（spec 先于 code） | 编码后（产出检查） | 编码后（回归） |
| 谁盖章 | 执行过的验证命令 | 人 / 实现者的自检 | 证据规则 | CI 通过 |
| 模型能否自己宣布通过 | **不能** | 能（spec 由 Agent 写、实现也由 Agent 验） | 有限（证据需可检查） | 不能（CI 说了算） |
| 强制力来源 | 协议层代码 + 事件账本 | 流程约定 + 模板 | Hook / 规则 | CI 配置 |

三点差异值得展开：

1. **ouroboros 把门禁放在了「模型不擅长的地方」**。spec-kit 关心的是「先有规格」，这解决的是漂移；ouroboros 额外解决「规格本身是不是在猜」——用歧义分和确定性地板把猜测挡在门外。
2. **ouroboros 的验收权不可被模型夺取**，而 spec-kit 这类「同一批 Agent 既写 spec 又验 spec」的流程里，Agent 有动机让自己的 spec 变得容易通过（这是 reward hacking 的温床）。ouroboros 用「模型只能否决」的权限模型，把这条路堵死了。
3. **Tracely 那类 CI 门禁解决的是「回归」，ouroboros 的 Stage 1 解决的是「这一次到底对不对」**。前者是历史基线，后者是当下判定。两者互补，不冲突——事实上 ouroboros 的 Stage 1 命令完全可以配一个 `pytest` 或 `npm test`，把 Tracely 的门禁接进来。

---

## 六、优缺点

### 左侧：架构简洁性 / 扩展性 / 易用性

**架构简洁性——中上。** 核心循环只有五段，概念少而正：访谈、规格、执行、评估、进化。但实现层很重（1949 个 .py、24 个 agent 定义、三个仓库组成一栈），「概念简单」和「代码简单」在这个项目里是两件事。理解成本集中在 `auto/` 那 50 多个模块里。

**扩展性——强。** 三层栈的切分很干净：内核（契约）、插件（领域）、UI（人机界面）。新增一个领域工作流写插件，新增一个宿主写 runtime adapter，新增一种验收方式改策略层——都不需要动内核。1171 个测试文件也说明内核是被认真测过的。

**易用性——中。** `pip install` 后 `ouroboros gui` 打开控制台，或在 Claude Code 里 `/ouroboros:setup` 一路点过去，安装器会自动发现你机器上已有的 Agent 工具并接上——首体验做得相当克制。但「一次访谈可能十几轮」「要理解 Seed / 本体 / Ledger / 演进循环」对非工程背景的用户仍然是陡坡。官方也承认它主要面向愿意读文档的工程用户。

### 右侧：性能 / 复杂度 / 维护性

**性能——中。** Stage 1 零成本是最大优点，三阶段设计天然把多数任务挡在花钱的阶段之前。但完整一轮 = 访谈多轮 × 多维度打分 × 六条 advisory lane，再加执行与评估，成本明显高于「一句话交给 Agent」。对批量、小任务场景偏重。

**复杂度——偏高。** 硬编码阈值（0.8）、假配置项、多仓库分层、多宿主适配，都会带来维护摩擦。

**维护性——中上但有风险。** 优点是测试多、文档厚（190 个 docs 文件），连「这个配置项不生效」都写进文档；风险在于**它把大量「聪明」固化成了代码**——一旦模型能力或评测范式变化，那些正则和 rubric 会成为需要重写的沉没成本。

---

## 七、从零搭建启示：如果你要复刻一个最小可行版本

### 7.1 MVP 是什么

最小可行的版本只需要三个文件：

```python
# 1) 歧义门：不是问模型「清楚吗」，而是数清楚有几处没落地
def ambiguity_floor(unanswered: list[str], conflicting: int) -> float:
    floor = 0.05 * len(unanswered) + 0.10 * conflicting
    return min(1.0, max(0.0, floor))

# 2) 验收契约：每条标准必须带一条能跑的验证命令
@dataclass(frozen=True)
class Criterion:
    description: str
    verify_command: str      # 必填
    expect: str              # 必填
    exempt_reason: str | None = None   # 确实没法自动验时，写清楚为什么

# 3) 验收权归属：执行过的证据才能授予验收，模型只能否决
def approve(executed_ok: bool, model_objected: bool) -> bool:
    return executed_ok and not model_objected
```

**就这三段。** 分别对应三个门：入口门（问清楚）、契约门（可验证）、出口门（谁来盖章）。

### 7.2 哪些是必须的，哪些可以先省

**必须有（缺一个整套就不成立）：**

- **验收标准与验证命令绑定**。这是全部意义所在。哪怕只有一条标准、只有一条 `pytest` 命令，也比没有强一百倍。
- **「没验过」和「验了没过」分开**。三态比布尔值重要得多。
- **模型不能授予验收**。哪怕暂时不区分 Stage 2/3，也要在代码结构上让「模型路径」没有返回值的那条路。

**可以先省（但要知道它们解决的是什么问题）：**

- 歧义分的四维权重体系 → 简化为「未回答项计数 + 矛盾项计数」即可；
- 三阶段评估 → 先只做 Stage 1（纯命令 + 退出码），Stage 2/3 是锦上添花；
- 多模型共识 → 完全没有必要起步就有；
- Ledger / 事件账本 → 初期用普通日志；
- 14 个宿主适配 → 先只接一个你天天用的。

### 7.3 踩坑预警

1. **别把「模型说通过」当成通过**。这是最容易犯、也最贵的错。一个 `has_executed_evidence` 标志就能挡住 80% 的自欺欺人。
2. **别让「不可验证」成为默认选项**。ouroboros 强制每条标准要么给命令、要么给豁免理由——正是为了堵住「写个看起来像样但没法自动验的验收标准然后永远 passes」这条路。你自己的实现里，如果 `exempt` 是可选的，它会变成默认。
3. **引用证据一定要用代码核对**。模型给的行号经常偏，但引文几乎必然对不上——让代码去比对，成本极低。
4. **硬编码阈值就硬编码，别留假配置项**。ouroboros 那个「存在但不生效」的 `satisfaction_threshold` 是活教材：所有运维都会先去调它，然后困惑为什么没效果。
5. **成本要分层**。零成本阶段必须真的零成本。ouroboros 的 Stage 1 完全不调模型，这是它成本可控的根本原因；如果你的「机械检查」里塞了一个 LLM 调用，三阶段设计就白做了。
6. **门禁要能被显式绕过，但要留痕**。ouroboros 的歧义门支持 `force` 越过——工程上很关键：门禁总有误伤，硬堵会让团队绕过整个系统。留痕比硬堵更重要。

### 7.4 三条可直接照抄的工程准则

- **能力从模型手里挪到代码里**：模型可以建议，代码必须裁决。
- **给每个状态一个诚实的名字**：approved / rejected / unverified 三个词，比一个 True/False 有用一百倍。
- **任何「模型可以宣布成功」的地方，都要换成「模型可以宣布失败」**。

---

## 八、总结与行动建议

ouroboros 的贡献，不是又一个 Agent 框架，也不是又一个提示词库。它给出的是一个**权限模型**：

> **模型可以澄清事实、构造检查、否决验收；但它永远不能授予验收。**

这句话可以原封不动地搬到你自己的 Harness 里。而且它给出了一个几乎零成本的起点——你甚至不需要多 Agent、不需要插件系统、不需要控制台：

1. 把你的任务描述从「一段话」改成「几条带验证命令的标准」；
2. 让验证命令真的跑起来，检查退出码；
3. 让 LLM 只能在这之上**否决**，不能在这之上**批准**；
4. 把「没跑过」显式标成 `unverified`，别让它悄悄变成 pass。

### 行动建议

- **这周**：挑你手上一个正在返工的 bug 或 feature，把它改写成 3 条带 `verify_command` 的验收标准。你会发现，模糊的地方全在标准里，而不在代码里。
- **这个月**：给你的 Agent 评测加一条「引文比对」机制——要求模型输出路径 + 行号 + 引文，用代码核对。成本几乎为零，抓到的伪造率却不低。
- **下个季度**：如果你的团队同时用多个 Coding Agent，考虑在它们前面加一层「规格 + 验收」的外壳，而不是继续在各家的提示词里打补丁。

### 一句话总结

**ouroboros 证明了「验收」不该是一个模型判断的结果，而应该是一次执行的事实；它真正贡献给 Harness 的方法论是：把「谁能宣布成功」这件事从提示词层挪到接口层——模型永远只能关门，不能开门。**

---

## 参考

- 仓库：<https://github.com/Q00/ouroboros>
- 工作原理（Agent OS 栈、九个心智、五阶段循环）：<https://github.com/Q00/ouroboros/blob/main/docs/how-ouroboros-works.md>
- 评估管线（验收权归属、三阶段门、共识触发矩阵）：<https://github.com/Q00/ouroboros/blob/main/docs/guides/evaluation-pipeline.md>
- 歧义评分与确定性地板：`src/ouroboros/bigbang/ambiguity.py`、`src/ouroboros/auto/grading.py`
- 验收标准严格 JSON 边界：`src/ouroboros/bigbang/acceptance_criteria_parsing.py`
- 验收门裁决：`src/ouroboros/evaluation/models.py::decide_final_approval`
- 证据跨度结构化校验：`src/ouroboros/auto/evidence_check.py`
- 验证命令门禁：`src/ouroboros/core/seed_verify_gate.py`
