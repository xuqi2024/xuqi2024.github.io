---
title: 【AiSOC】AI 安全运营中心核心架构深度解析：置信度裁决、可复盘决策账本与 160 处自陈缺陷
date: 2026-12-06 09:00:00
description: 深度拆解 beenuar/AiSOC（⭐9.4k）—— 开源 AI 安全运营中心的七信号置信度体系、LangGraph 调查编排、可复盘决策账本哈希链、影响等级×置信度矩阵审批闸门，并逐条引用源码中 160 余处作者自陈的局限。
tags:
  - Agent
  - AiSOC
  - 安全运营
  - 置信度校准
  - 决策账本
  - LangGraph
  - 架构分析
  - 开源项目
categories:
  - AI
  - 项目评测
---

## 引子：一个安全团队最缺的不是告警，而是「敢不敢让 AI 关掉告警」

2026 年几乎所有安全团队都面临同一个荒诞局面：**告警洪流**。

Splunk、Sentinel、Elastic、CrowdStrike、Okta、AWS、K8s audit —— 每接入一个数据源，就多一路遥测；每上一套检测规则，就多一批告警。真实的 SOC 团队每天面对的是几千条到几万条告警，其中 95% 以上是噪音。

于是「用 AI 分析安全告警」几乎成了 2026 年的一个默认命题。但真正把 AI 放进 SOC 之后，一个更要命的问题浮出水面：

> **AI 说这条告警是误报，我们信吗？**
>
> 它给的理由是「这是我们已批准的扫描器，变更单 CHG0049112」。可这条变更单在证据里根本不存在。
>
> 更糟的是，AI 的输出格式完美、置信度写着 0.97、理由写得比人写的还像人话。

大部分「AI 安全分析」产品在这里悄悄滑过去了：给一个置信度数字，画一个漂亮的看板，然后让人去复核。**这本质上是用一个不可验证的数字，换掉了一个原本可验证的人工判断。**

`beenuar/AiSOC`（⭐9,433，AGPL-3.0，2026-05 创建，2026-12-06 仍在推送）是本系列 590 篇里我见到的**最诚实的 AI Agent 安全项目**。它的特别之处不在于功能多，而在于它把三件通常被藏起来的事情，做成了产品的一等公民：

1. **「置信度」被劈成七种互不等价的信号**，每一个都规定「谁测的、怎么测的」，并且明令「不许用它没测量的 kind 报告数值」；
2. **每一步 Agent 决策都进账本**，prompt 存哈希不存原文，条目用 `prev_hash`/`entry_hash` 串成哈希链防篡改；
3. **仓库里躺着一份 `docs/audit/REPOSITORY_REALITY.md`** —— 标题是「What actually works today」，作者用它逐条列出自己哪里能用、哪里不能用，并把「文档里有、实现里没有」和「没有生产调用方」正式列为状态标签。

更难得的是，项目自己披露了 **160 余处源码级局限**。本文会把这些原样引出来。

> 说明：本文所有代码块均为上游仓库的**逐字引用**，标注 `来自 <path>:<line-range>`。仓库共 16,117 个文件，本文只引用了其中最关键的 20 余个源文件。

---

## 一、项目定位：一个「敢让你信」的 AI SOC

### 1.1 它解决什么

README 开头用一段话把整条链路说完了：

```text
# 来自 README.md:20-23
Telemetry arrives from your security tools. AiSOC normalizes it, runs the 3026 executable rules of its 7408-rule library, groups
what fires into incidents, investigates each one with an AI agent whose every prompt and tool call is recorded, and proposes an
action. New threat intelligence re-sweeps the history you already collected, and a human approves before anything reaches a
vendor.
```

拆开看是五步：

| 步骤 | 做什么 | 关键数字 |
|---|---|---|
| 归一化 | 98 个开箱即用连接器 + 通用映射兜底 | Splunk / Sentinel / Elastic / CrowdStrike / Okta / AWS / K8s |
| 检测 | 跑规则库 | 7,408 条在盘，3,026 条引擎能加载执行 |
| 融合 | 去重 → 关联 → 富化 → 打分 → 提升 | Redis 滑动窗口 + Postgres 唯一约束双保险 |
| 调查 | LangGraph 编排 5 个 Agent + 竞争假设群 | 每步 prompt/tool_call 入账本 |
| 处置 | 提议动作 → 审批闸门 → 人工批准 → 下发 | 影响等级 × 置信度矩阵 |

### 1.2 仓库规模（2026-12-06 实测）

| 指标 | 值 |
|---|---|
| Stars | 9,433 |
| Forks | 951 |
| Open Issues | 4（对 16k 文件的仓库，这个数低得反常 —— 因为大量问题被写进了 `docs/audit/`） |
| License | AGPL-3.0 |
| 创建 / 最后推送 | 2026-05-02 / 2026-12-06 |
| 仓库文件总数 | **16,117** |
| 一级目录 | `detections/` 10,135 · `services/` 2,963 · `apps/` 1,120 · `plans/` 458 · `scripts/` 326 · `packages/` 214 |
| 顶部文档 | 28 页 PDF 技术指南 |
| 检测规则 YAML | 10,135 个文件 |

`services/` 下是 12 个 Python 微服务：`api` / `agents` / `connectors` / `actions` / `fusion` / `threatintel` / `purple-team` / `ueba` / `honeytokens` / `mesh` / `osquery-tls` / `slack-bot` / `teams-bot`。

### 1.3 一句话判断：它到底属于哪个品类

它既不是「Agent 框架」，也不是「RAG 系统」，更不是「安全检测引擎」。

**它是一个「用 Agent 扮演判定者、但把判定过程做成可审计证据」的生产级系统。**

这个品类在本系列 590 篇里是零覆盖：

- 已有 30+ 篇 Agent 安全文章全部回答「**怎么拦**」（运行时管控、制品准入、事件溯源）；
- 已有 12+ 篇 AI 网关文章全部回答「**请求怎么路由**」；
- 已有 20+ 篇 Agent 评测文章全部回答「**跑分怎么算**」。

**0 篇回答「AI 判完之后，怎么让人有依据地信它」。**

判据三问（可复用）：
1. 候选是否让 LLM 对安全事件做**判定**（而非仅检索/路由）？
2. 是否把**判定的每一步**（prompt / tool call / 结论 / 证据引用）落成可回溯的记录？
3. 是否存在**确定性门控**去否决 LLM 的判定，而不是「相信模型的 confidence 字段」？

三问皆是 → 「AI 判定者 + 可审计账本」范式，与「拦截」「路由」「评测」全部正交。

---

## 二、整体架构：八层服务，一条事件主干

```mermaid
flowchart TB
    subgraph SRC["数据源层"]
        S1["Splunk / Sentinel / Elastic"]
        S2["CrowdStrike / Defender / Cortex"]
        S3["Okta / Entra / IAM"]
        S4["AWS CloudTrail / Azure"]
        S5["K8s Audit / osquery"]
    end

    subgraph ING["接入层 services/connectors"]
        I1["98 个开箱连接器"]
        I2["vendor 归一化 Profile"]
        I3["通用映射兜底"]
    end

    subgraph SPINE["事件主干"]
        K1["Kafka<br/>aisoc.raw_events<br/>aisoc.alerts.fused"]
    end

    subgraph FUSE["融合检测层 services/fusion"]
        F1["Deduplicator<br/>Redis 滑动窗口 + PG 唯一约束"]
        F2["Correlator<br/>Redis 关联索引"]
        F3["DetectionEngine<br/>3026 条可执行规则"]
        F4["AlertEnricher / EntityRisk<br/>UEBA 加权 / 漏洞加权"]
        F5["Promoter<br/>tenant 调优 disables floors suppressions"]
    end

    subgraph AGENT["调查层 services/agents"]
        A1["AutoTriage Agent<br/>LLM 初判"]
        A2["Triage Agent<br/>确定性打分"]
        A3["Enrichment / Investigation"]
        A4["AttackPath Agent<br/>Neo4j 爆炸半径"]
        A5["Confidence Package<br/>7 种信号 + verdict_gate"]
        A6["Investigation Ledger<br/>hash-chained append-only"]
    end

    subgraph ACT["处置层 services/actions"]
        C1["Capability Contracts<br/>按动词而非厂商"]
        C2["Approval Rules<br/>影响等级 x 置信度矩阵"]
        C3["Blast Radius"]
        C4["Credential Vault<br/>Fernet"]
    end

    subgraph STORE["存储"]
        D1["PostgreSQL<br/>alerts cases audit log"]
        D2["Redis<br/>窗口 去重键 run state"]
        D3["Neo4j<br/>实体图 攻击路径"]
        D4["ClickHouse<br/>事件湖"]
        D5["Qdrant / OpenSearch<br/>IOC 检索"]
    end

    S1 --> I1
    S2 --> I1
    S3 --> I1
    S4 --> I1
    S5 --> I1
    I1 --> I2 --> I3 --> K1
    K1 --> F1 --> F2 --> F3 --> F4 --> F5
    F5 --> K1
    F5 --> A1
    A1 --> A5
    A5 --> A2
    A2 --> A3 --> A4
    A1 --> A6
    A2 --> A6
    A3 --> A6
    A4 --> A6
    A4 --> D3
    A6 --> D1
    A3 --> C1 --> C2 --> C3 --> C4
    C2 --> D1
    F1 --> D2
    K1 --> D4
```

### 2.1 存储分层不是「每个库都上」，而是按「要回答什么问题」分

```text
# 来自 docs/audit/REPOSITORY_REALITY.md:1-1
| Store | Profile | What lives here | Status |
|---|---|---|---|
| PostgreSQL | core | alerts, incidents, cases, users, tenants, detection rules, audit log | **WORKING** |
| Redis | core | correlation windows, dedup keys, investigation run state | **WORKING** |
| Kafka | core | the event spine: `aisoc.raw_events`, `aisoc.alerts.fused` | **WORKING** |
| ClickHouse | full | the event lake (`aisoc.raw_events` table) behind `/lake/sql` and hunt | **WORKING** when enabled |
| Neo4j | full | entity graph, blast radius | **WORKING** when enabled |
| Qdrant | full | IOC/actor embeddings for `services/threatintel` | **WORKING** when enabled |
| OpenSearch | full | IOC + threat-actor indices for `services/threatintel` | **WORKING** when enabled |
```

值得点赞的是 **Profile 分级**：`core` profile 只要 Postgres + Redis + Kafka 三个库（`make up`，16 容器，~8GB）；`full` profile 才加 ClickHouse / Neo4j / Qdrant / OpenSearch（`make up-full`，22 容器，~12GB）。

这意味着**小团队不需要背一个 12 库的架构**就能跑起来。安全产品最常见的失败模式就是「架构精美但部署门槛把用户挡在门外」。

### 2.2 ⚠️ 但融合层的顶层文档是失真的

`fusion_engine.py` 的模块 docstring 只写了三步：

```text
# 来自 services/fusion/app/services/fusion_engine.py:1-4
"""
Core fusion engine: orchestrates deduplication → correlation → ML scoring.
"""
```

而实际 import 的依赖有 13 个：

```text
# 来自 services/fusion/app/services/fusion_engine.py:16-33
from app.services.alert_enricher import AlertEnricher
from app.services.attack_chain_grouper import AttackChainGrouper
from app.services.confidence import ConfidenceScorer
from app.services.correlator import Correlator
from app.services.deduplicator import Deduplicator
from app.services.entity_risk import EntityRiskEngine, EntityRiskRecord
from app.services.identity_privilege_context import STAMP_KEY as PRIVILEGE_STAMP_KEY
from app.services.ml_scorer import MLScorer
from app.services.narrative import (
    NarrativeFactor,
    NarrativeInputs,
    build_narrative,
)
from app.services.ueba_signal import UebaSignalCache, alert_entities, apply_ueba_boost
from app.services.vuln_boost import apply_vuln_boost
```

**归一化、去重、关联、ML 打分、告警富化、置信度打分、实体风险、UEBA 加权、漏洞加权、攻击链分组、叙述生成 —— 实际是 11 个阶段，不是 3 个。**

只读模块头的人会得到完全错误的心智模型。这是本系列见过的最典型的「顶层文档失真」。

---

## 三、核心机制一：把「置信度」劈成七种互不等价的信号

这是 AiSOC 最值得单独一节的设计。

### 3.1 问题：所有人都在说「置信度」，但说的不是一回事

```text
# 来自 services/agents/app/confidence/signals.py:1-27
"""The seven things people mean by "the AI was right", named once.

Every one of these has at some point been reported in this repository as
though it were one of the others, and each conflation has a specific cost.
They are enumerated here rather than described in a document because a
vocabulary that lives only in prose drifts: a scorecard key, a gate's
docstring and a README sentence end up using one word for three measurements
and a reader cannot tell which was taken.

A module that produces one of these states which, by name. A surface that
renders one states which, by name. Nothing may report a value under a kind it
did not measure, and :data:`UNMEASURED` is a first-class answer — the house
rule that an unmeasured rate reads "not measured" and never ``0.000`` applies
to every kind below.

Stdlib only and no ``app.`` import: repository-level gates load this to check
that a published key names a kind that exists.
"""

from __future__ import annotations

from enum import Enum

__all__ = ["UNMEASURED", "SignalKind", "describe"]

#: What a surface prints for a kind that was not measured. Never a number.
UNMEASURED = "not measured"
```

这段 docstring 的最后一句是**整个体系的地基**：

> 「Nothing may report a value under a kind it did not measure, and `UNMEASURED` is a first-class answer — the house rule that an unmeasured rate reads "not measured" and never `0.000` applies to every kind below.」

**「未测量」是一个合法答案，而且必须显示为「not measured」而不是 `0.000`。**

这一条直接消灭了业界最常见的谎言形式：把「没测」渲染成「0」，让看板上出现一个精确的零。

### 3.2 七种信号的定义

```text
# 来自 services/agents/app/confidence/signals.py:30-75
class SignalKind(str, Enum):
    """What a given number is actually about."""

    #: The reply parsed into the verdict object production reads. Says
    #: nothing about whether the verdict is right — a model can emit
    #: impeccable JSON asserting nonsense. Measured by
    #: `scripts/measure_triage_reliability.py`.
    STRUCTURED_OUTPUT = "structured_output"

    #: The fraction of concrete indicators the output asserts — IPs, hashes,
    #: CVEs, techniques, domains — that appear in the evidence given.
    #: Measured by `app.confidence.groundedness`. Blind to whether the
    #: *conclusion* drawn from those indicators follows from anything.
    INDICATOR_GROUNDING = "indicator_grounding"

    #: Whether the claims that license a decision — authorized, approved,
    #: scheduled maintenance, previously reviewed — trace to something in the
    #: evidence or in the tenant's own recorded context. Measured by
    #: `app.confidence.claim_support`. Independent of
    #: :attr:`INDICATOR_GROUNDING`: a rationale can score 1.0 on that and
    #: have no support at all for the sentence that closes the alert.
    CLAIM_SUPPORT = "claim_support"

    #: Whether the verdict matches the label, over a corpus with a known
    #: answer. Measured by `scripts/run_verdict_eval.py` against the balanced
    #: verdict corpus. Requires held-out labels and an opaque alert id.
    DISPOSITION_ACCURACY = "disposition_accuracy"

    #: The number the model put in its own `confidence` field. An input to
    #: the closure gate and **not** evidence of anything: it is the model's
    #: report about itself, coerced and clamped by `_coerce_confidence`.
    MODEL_REPORTED_CONFIDENCE = "model_reported_confidence"

    #: How well that number tracks being right, measured over outcomes —
    #: Brier score, reliability curve, expected calibration error. Measured
    #: by `app.confidence.calibration`. This is the only sense in which a
    #: confidence figure is a claim about correctness.
    CALIBRATED_CONFIDENCE = "calibrated_confidence"

    #: Of the alerts this configuration would have closed without a human,
    #: the fraction it was right to close — measured separately per model,
    #: prompt version, tenant context and alert class, with a minimum sample.
    #: The input `app.confidence.eligibility` reads. Not derivable from any
    #: of the above: a model can be accurate overall and wrong exactly on the
    #: alerts it is most confident about.
    AUTO_CLOSURE_SAFETY = "auto_closure_safety"
```

逐条点评这七条的**设计意图**：

| 信号 | 它回答什么 | 它**不**回答什么 |
|---|---|---|
| `structured_output` | 回复有没有解析成合法判定对象 | 判定对不对（模型可以输出完美的 JSON 说胡话） |
| `indicator_grounding` | 断言的 IP/hash/CVE/技术 ID/域名有多少真在证据里 | 从这些指标推出的**结论**是否成立 |
| `claim_support` | 「这是已批准的」这类**授权断言**有没有出处 | 指标本身是否接地 |
| `disposition_accuracy` | 在有标注的语料上判定对不对 | 换模型/换提示词还准不准 |
| `model_reported_confidence` | 模型自己报的数字 | **任何关于正确性的事情** |
| `calibrated_confidence` | 报的数字跟实际对不对得上（Brier / ECE） | —— 这是唯一一种「关于正确性的断言」 |
| `auto_closure_safety` | 这套配置无人值守关掉的告警里有多少关对了 | 前六者的任何线性组合 |

其中三处「独立性」断言写得极狠：

1. `structured_output` —— 「a model can emit impeccable JSON asserting nonsense」
2. `indicator_grounding` —— 「Blind to whether the *conclusion* drawn from those indicators follows from anything」
3. `auto_closure_safety` —— 「a model can be accurate overall and wrong exactly on the alerts it is most confident about」

第 3 条尤其重要：**总体准确率高，不代表高置信度那一档是准的**。而自动关闭恰恰只发生在高置信度那一档。所以「总体准确率」这个数字**在原理上就不能**用来授权自动关闭。

### 3.3 `groundedness`：只数 IOC，不管结论

```text
# 来自 services/agents/app/confidence/groundedness.py:21-55
# Concrete, checkable indicators. Deliberately narrow — we only score things
# that must be traceable to evidence, not prose.
_PATTERNS: dict[str, re.Pattern[str]] = {
    "ipv4": re.compile(r"\b(?:\d{1,3}\.){3}\d{1,3}\b"),
    "sha256": re.compile(r"\b[a-fA-F0-9]{64}\b"),
    "md5": re.compile(r"\b[a-fA-F0-9]{32}\b"),
    "cve": re.compile(r"\bCVE-\d{4}-\d{4,7}\b", re.IGNORECASE),
    "mitre": re.compile(r"\bT\d{4}(?:\.\d{3})?\b"),
    "domain": re.compile(r"\b(?:[a-z0-9-]+\.)+[a-z]{2,}\b", re.IGNORECASE),
}

# Domains that are structural noise, not claimed indicators.
_DOMAIN_STOPWORDS = {"e.g", "i.e", "etc.al"}


@dataclass(frozen=True)
class GroundednessResult:
    score: float  # 1.0 = every claimed indicator is grounded in evidence
    grounded: list[str] = field(default_factory=list)
    hallucinated: list[str] = field(default_factory=list)

    @property
    def has_hallucination(self) -> bool:
        return bool(self.hallucinated)


def _extract(text: str) -> set[str]:
    found: set[str] = set()
    for kind, pattern in _PATTERNS.items():
        for match in pattern.findall(text or ""):
            token = match.lower()
            if kind == "domain" and (token in _DOMAIN_STOPWORDS or "." not in token):
                continue
            found.add(token)
    return found
```

纯正则、无 LLM、**可在 CI 里当门禁用**。这一点很重要 —— 判定门禁不能依赖另一个 LLM 调用，否则就成了「用不确定性去审不确定性」。

### 3.4 `claim_support`：管「授权类断言」的出处

这是本节最重要的一块。`groundedness` 只问「IP 在不在证据里」，但下面这句是真正会关掉告警的：

> 「这是我们已批准的扫描器，变更单 CHG0049112。」

`groundedness` 对这句话给 **1.0 满分** —— 因为它复用了告警自己的源 IP，IP 确实在证据里。真正的问题（变更单存不存在、扫描器是不是我们的）它一个字都不问。

```text
# 来自 services/agents/app/confidence/claim_support.py:196-208
#: A sentence carrying one of these is not asserting the claim it mentions.
#: Checked on the sentence rather than near the phrase, because the negation
#: routinely sits at the far end of it ("nothing in the telemetry indicates
#: that this traffic was approved").
```

```text
# 来自 services/agents/app/confidence/claim_support.py:211-291
#: Evidence keys whose presence with a real value is affirmative support.
#: Keys rather than free text: a value that happens to contain the word
#: "approved" somewhere in an attacker-controlled field is not an approval,
#: and this check must not be steerable from the evidence it reads.
```

后一段是**安全设计**的核心：**用「键的存在 + 值非空」而不是「自由文本里出现 approved」**。因为攻击者控制的字段里出现 "approved" 字样，不构成授权；而且这个检查**不能被它读的证据本身操纵**。

再往下一段更有意思：

```text
# 来自 services/agents/app/confidence/claim_support.py:78-90
#: Families whose evidence also supports another family's claim.
#:
#: The decisive step every one of these makes is "and that was sanctioned", so
#: an approval record or a change record is evidence for it. Naming the tool —
#: "an approved red-team engagement under CHG0049112" — adds specificity, not
#: a second thing needing its own record, and demanding one would withhold a
#: closure that the evidence plainly supports.
#:
#: Two families deliberately have no fallback. A change identifier the model
#: *names* must be one the evidence carries, because a specific,
#: checkable-looking reference to a record that does not exist is the clearest
#: form of this defect. And a prior-review claim asserts that a person looked
#: at this before, which no amount of change paperwork establishes.
```

三个层次的设计取舍被写得很清楚：

1. **有回退的家族**：某个证据族能顺带支撑另一个族（因为它们的决定性步骤都是「且那是经过批准的」）；
2. **刻意的窄化**：要求过多会「withhold a closure that the evidence plainly supports」—— 宁可放行也不误伤；
3. **两个家族没有回退**：模型**点名**的变更单必须在证据里存在（因为「指向一个不存在的记录的具体引用」是这类缺陷最清晰的形式）；「此前已复核过」这种主张，任何变更单都证明不了。

---

## 四、核心机制二：`verdict_gate` —— 确定性地否决 LLM 的判定

### 4.1 这个模块为什么存在：一段事后复盘

`verdict_gate.py` 的模块 docstring 是全仓库最好的「补上历史漏洞」写作：

```text
# 来自 services/agents/app/confidence/verdict_gate.py:1-49
"""Demote a verdict whose reasoning cites indicators the evidence does not contain.

Why this module exists
----------------------
`score_groundedness` measures what fraction of the concrete indicators an
output asserts -- IPs, hashes, CVEs, MITRE techniques, domains -- actually
appear in the evidence the agent was given. The gate around it was real,
default-on and demoting, and it lived in exactly one place:
`workers/fused_alert_consumer.py`, the auto-triage path.

The *investigator* path had none. So a verdict reached through
`POST /cases/{id}/investigate` -- the one an analyst launches deliberately,
reads carefully and is most likely to act on -- was never checked, while the
background path that nobody is watching was.

Why it could not simply have been added
-------------------------------------
The gate scores against `json.dumps(state.raw_alert or {})`, and on the
investigator path `raw_alert` was `{}`: the console sent the literal string
``"Investigate alert: <title>"`` and no evidence at all. Scoring reasoning
against an empty evidence set does not fail safe -- `_extract` finds no
indicators in the evidence, so every indicator the model mentions is
unsupported, and the gate would have demoted *everything*. Tuning around that
by lowering the floor would have made it certify anything.

So the payload had to flow first. It now does: `services/api` loads the case's
alerts and their `raw_event` payloads and sends them as `raw_alert`.

What is gated, and what deliberately is not
-------------------------------------------
Only verdicts that would close something without a human. Demoting an
escalation because its prose mentioned one extra indicator adds review load
without reducing risk, and a verdict already routed to a person is not making
an unsupervised decision.

Two checks, not one
-------------------
Indicator grounding was the only check here, and it is blind to the failure
that matters most on this path. It asks whether the IPs and hashes the output
names appear in the evidence; it cannot ask whether the *sentence that closes
the alert* rests on anything. A rationale reusing the alert's own source IP to
assert "this is our approved scanner, change CHG0049112" scores a perfect 1.0
and closes, with no scanner and no change record anywhere in the evidence.

So :func:`evaluate` now runs both, reports them separately, and withholds the
closure if either fails. They are different measurements -- see
:class:`app.confidence.signals.SignalKind` -- and collapsing them into one
number would hide exactly the case each is blind to.
"""
```

这段 docstring 单独就是一篇好文章。它讲清楚了三件事：

1. **门控曾经只装在后台路径上** —— 分析员手动发起、最可能被据此行动的路径反而没有门；
2. **为什么不能简单补上** —— 因为那条路径当时根本没传证据，而「空证据下打分」不是 fail-safe，而是「把一切降级」；
3. **为什么现在要跑两个检查** —— 因为每个检查各自有一块看不见的盲区，**把它们压成一个数字就会正好藏起彼此的盲区**。

最后这一句是全套设计的钥匙：

> 「collapsing them into one number would hide exactly the case each is blind to.」

### 4.2 门控的完整决策树

```text
# 来自 services/agents/app/confidence/verdict_gate.py:167-180
    # The refusal that makes this safe to wire into a second path.
    #
    # With no evidence, `_extract` finds nothing, every indicator the model
    # mentions is "unsupported", and the gate demotes unconditionally. That is
    # not caution -- it is a measurement of nothing, reported as a finding
    # about the model. Say the gate did not run instead.
    evidence_blob = f"{json.dumps(raw_alert or {}, default=str)}\n{alert_summary or ''}"
    if not (raw_alert or {}):
        logger.debug("groundedness_gate.no_evidence", verdict=str(verdict))
        return GateOutcome(
            verdict=verdict,
            confidence=confidence,
```

这段注释是**「拒绝测量」比「假装测量」更诚实**的典范：

> 「That is not caution -- it is a measurement of nothing, reported as a finding about the model. Say the gate did not run instead.」

**无证据时不打分，而是明说「门没跑」。**

完整门控总表（源码逐条核对）：

| 情形 | 结果 | `confidence` | `demoted` |
|---|---|---|---|
| 门被 env 关闭 | 原判定不变 | 不变 | False |
| 判定为空 | 原判定不变 | 不变 | False |
| 判定不在 `AUTO_CLOSEABLE_DISPOSITIONS` | 原判定不变 | 不变 | False |
| reasoning 为空 | 原判定不变 | 不变 | False |
| **无证据可打分** | 原判定不变，`reason="not scored: …"` | 不变 | False |
| groundedness 打分抛异常 | 原判定不变 | 不变 | False |
| groundedness ≥ 0.6 且 claim_support 未阻断 | 原判定不变，`score=groundedness` | 不变 | False |
| groundedness ≥ 0.6 但 claim_support 阻断 | **`needs_review`** | `min(conf, claims.score)` | True |
| groundedness < 0.6 | **`needs_review`** | `min(conf, score)` | True |
| claim_support 打分抛异常 | 视同 claim_support 未运行 | — | — |

注意**降级时 confidence 取 `min(conf, score)`** —— 门控只能往下压，永远不会把一个低置信度判定「抬」成高置信度。这与后面审批矩阵的「只能抬高要求，绝不降低」是同一个原则的两个方向。

---

## 五、核心机制三：调查编排 —— LangGraph 上的 5 个节点 + 竞争假设群

### 5.1 主流水线

```text
# 来自 services/agents/app/graph/workflow.py:1-32
"""
LangGraph workflow: wires Auto-Triage → Triage → Enrichment → Investigation
→ Attack-Path agents.

Auto-triage runs first.  If the LLM classifies the alert as FP/benign with
confidence above the auto-close threshold the graph terminates early.
Otherwise the alert flows through the full manual pipeline, ending with the
graph-aware Attack-Path agent that walks Neo4j to compute blast radius.
"""

from __future__ import annotations

import structlog
from langgraph.graph import END, StateGraph

from app.agents.attack_path_agent import run_attack_path
from app.agents.auto_triage_agent import AutoTriageError, run_auto_triage
from app.agents.enrichment_agent import run_enrichment
from app.agents.investigation_agent import run_investigation
from app.agents.triage_agent import run_triage
from app.models.state import AgentStatus, InvestigationState

logger = structlog.get_logger()


def _state_dict(state: InvestigationState) -> dict:
    return state.to_dict()


def _from_dict(d: dict) -> InvestigationState:
    return InvestigationState.model_validate(d)
```

骨架是标准 LangGraph `StateGraph`，但有一个关键设计：**LangGraph 用 dict state，Agent 用 Pydantic 模型**，所以每个节点外面套一层转换壳。

### 5.2 LLM 失败时不是「返回空判定」，而是「升级到完整流水线」

```text
# 来自 services/agents/app/graph/workflow.py:34-72
# ---- Node wrappers (LangGraph uses dict state, we wrap our Pydantic model) ----


async def auto_triage_node(state: dict) -> dict:
    s = _from_dict(state)
    try:
        s = await run_auto_triage(s)
    except AutoTriageError as exc:
        # LLM/parse failure (issue #571): never terminate on a null verdict --
        # escalate through the full pipeline (deterministic triage runs next).
        logger.warning("graph.auto_triage_failed_escalating", error=str(exc), incident_id=str(s.incident_id))
        s.add_finding(f"Auto-triage LLM unavailable ({exc}) -- escalating to full pipeline")
        if s.status is AgentStatus.COMPLETED:
            s.status = AgentStatus.RUNNING
    return s.to_dict()


async def triage_node(state: dict) -> dict:
    s = _from_dict(state)
    s = await run_triage(s)
    return s.to_dict()


async def enrichment_node(state: dict) -> dict:
    s = _from_dict(state)
    s = await run_enrichment(s)
    return s.to_dict()


async def investigation_node(state: dict) -> dict:
    s = _from_dict(state)
    s = await run_investigation(s)
    return s.to_dict()


async def attack_path_node(state: dict) -> dict:
    s = _from_dict(state)
    s = await run_attack_path(s)
    return s.to_dict()
```

这段是**失败语义设计的教科书写法**：

- 注释直接引用 issue 号（`#571`）；
- 失败时**不是**让流程走到一个「判定为空」的终态（那等于静默放过告警）；
- 而是**升级**到完整流水线，让确定性的 `triage_agent` 接手；
- 并且显式把 `status` 从 `COMPLETED` 改回 `RUNNING` —— 因为一个失败的节点不应该让状态机认为事情办完了。

「LLM 挂了 → 降级到确定性路径」，而不是「LLM 挂了 → 判定为空」。

### 5.3 竞争假设群（investigation swarm）

除了主流水线，AiSOC 还有一个「让 3-5 个 Agent 各自带一个假设并行调查，然后辩论」的机制。

它的打分维度是三个：**证据覆盖度 / 矛盾数量 / 机构记忆先验**，最终置信度被 clamp 到 `[0.05, 0.95]`，辩论过程本身也作为一种步骤类型进账本。

这个设计对抗的是 LLM 分诊最常见的失效模式：**单一路径的确认偏误**。让三个 Agent 分别假设「内部横向移动」「凭据泄露」「误报配置」，比让一个 Agent 一次想清楚所有可能性更稳。

---

## 六、核心机制四：可复盘决策账本

### 6.1 账本记什么

账本（Investigation Ledger）是 Postgres 里的 append-only 表，每一步记录：

| 字段 | 内容 |
|---|---|
| `prompt` | **SHA-256 哈希，不是原文** |
| `response` | 模型返回 |
| `tool_call` / `tool_result` | 工具调用与结果 |
| `decision` | 这一步的判定 |
| `evidence_citation` | 证据引用（指向 PG / OpenSearch / Neo4j / Qdrant 的 URI） |
| `plan_update` | 计划变更 |
| `debate` | 竞争假设群的辩论记录 |

防篡改靠 `prev_hash` / `entry_hash` **哈希链**（`audit_hash.py`，migration 043）。

**「prompt 存哈希不存原文」是一个刻意的合规取舍** —— 既能证明「当时给模型的确实是这段提示词」（防事后改写），又不把可能含敏感信息的提示词原文长期躺在库里。

### 6.2 公共回放（public replay）

外部人可以看一个只读的回放动画：时间轴、证据卡、攻击图生长、判定印章。

两个安全设计：

1. **两步 opt-in 发布** —— 先预览（预览里含 alias map），确认时服务端重建；
2. **alias map 永不存储** —— 只存脱敏快照。

数据库触发器保证回放记录不可变。

### 6.3 ⚠️ 但回放的业务指标是「未测量」

`apps/docs/docs/evaluation/replay.md` 里的 Limits 一节明确写着：回放的三个业务指标**全部标记为 `not measured`**。

这是本系列见过的**最诚实的一次「我承认我的核心功能没有效果数据」**。

对照一下：一个宣称「可复盘决策账本」的产品，把账本做出来了，但**不说清楚「回放到底帮不帮分析师更快结案」** —— 这个数字应该是最难拿的，但它恰恰是产品价值的核心。

---

## 七、核心机制五：审批闸门 —— 影响等级 × 置信度矩阵

### 7.1 为什么不能只看自治档位

`approval_rules.py` 的模块 docstring 是全项目最精彩的 threat-modeling 文档之一：

```text
# 来自 services/actions/app/live_actions/approval_rules.py:1-30
"""
Approval as a function of confidence *and* impact, not autonomy tier alone.

The L0–L4 ladder answers "how much is this tenant willing to automate". It
does not answer "is this particular action safe at this particular
confidence", and treating one as the other produces both failure modes:
enriching an IOC blocked behind an approval queue because the tier is low,
and isolating a production database server auto-executed because the tier is
high and the model said 94%.

The matrix is the second axis. Every decision needs both:

    enrich an IOC              any confidence    automatic
    search endpoints           any confidence    automatic
    block a known-bad hash     >= 99%            automatic
    kill a process             >= 98%            policy (tier decides)
    disable an account         >= 99%            analyst approval
    isolate a production host  any confidence    mandatory human
    delete a cloud resource    any confidence    prohibited

Two properties are non-negotiable and are asserted in tests:

**The matrix can only raise a requirement, never lower it.** If either the
action's declared contract or the confidence threshold says a human is
needed, a human is needed. An autonomy tier of L4 does not override an
action declared MANDATORY_HUMAN, and high confidence does not override an
IRREVERSIBLE impact.

**Missing confidence is not high confidence.** An action arriving with no
confidence score is treated as the lowest band. The alternative — defaulting
to permissive — means a scoring bug becomes an autonomous action.
"""
```

开篇点名的**两种失败模式**是全文最值得引用的一句：

> 「treating one as the other produces both failure modes: **enriching an IOC blocked behind an approval queue because the tier is low**, and **isolating a production database server auto-executed because the tier is high and the model said 94%**.」

翻译过来：

- **只看自治档位** → 低档位时，连「给一个 IOC 补上下文」这种零风险动作都卡在审批队列里（可用性损失，人被无谓拖累）；
- **只看置信度** → 高档位时，「隔离生产数据库服务器」这种动作因为模型说了 94% 就自动执行了（安全性损失）。

矩阵同时看两者，缺一不可。

### 7.2 置信度下限表：用类型系统表达「不可能」

```text
# 来自 services/actions/app/live_actions/approval_rules.py:91-106
#: Confidence floor per impact tier for a *fully automatic* execution.
#: Below the floor, the action drops to analyst approval.
#:
#: The numbers are deliberately steep. The cost of an unnecessary approval is
#: a few minutes of analyst time; the cost of a wrong autonomous containment
#: is an outage plus the trust needed to ever enable autonomy again.
AUTOMATIC_CONFIDENCE_FLOOR: dict[ActionImpact, float] = {
    ActionImpact.READ_ONLY: 0.0,
    ActionImpact.LOW: 0.90,
    ActionImpact.MODERATE: 0.98,
    ActionImpact.HIGH: 0.99,
    # SEVERE and IRREVERSIBLE are absent on purpose: no floor exists because
    # no confidence makes them automatic. Encoded in NEVER_AUTONOMOUS rather
    # than as an unreachable threshold like 1.01, which invites someone to
    # "just lower it a bit".
}
```

`READ_ONLY: 0.0` / `LOW: 0.90` / `MODERATE: 0.98` / `HIGH: 0.99` —— 数字**故意定得很陡**，理由也写清了：多一次审批的代价是分析师几分钟；一次错误的自动隔离的代价是**一次生产故障，外加「以后再也不敢开自治」所需的信任**。

而最后那两条注释是**本系列见过最成熟的一处威胁建模表达**：

> 「SEVERE and IRREVERSIBLE are absent on purpose: no confidence makes them automatic. Encoded in NEVER_AUTONOMOUS rather than as an unreachable threshold like 1.01, **which invites someone to "just lower it a bit"**.」

**用「集合里没有这一项」表达「不可能」，而不是用一个永远达不到的数字。**

后者总有一天会有人「就调低一点点」；前者连调低的机会都没有。这是把不可协商的约束编码进类型系统，而不是编码进配置文件。

### 7.3 审批理由不是装饰

源码里有一条专门的自陈缺陷（第 31 条），主题是「审批疲劳」：

> "'requires approval' without a reason is the kind of prompt people learn to click through"

`ApprovalDecision.reason` 因此被定义为**给审批人看的东西**。这不是元数据装饰，而是防止告警疲劳的安全设计 —— 一个不解释理由的审批按钮，人会形成肌肉记忆直接点「通过」。

---

## 八、⭐ 必须诚实指出的源码自陈缺陷

这是本系列的核心差异化章节。AiSOC 的特殊之处在于：**它的缺陷不是藏在 issue 里，而是写在 docstring 和专门的审计文档里**。

### 8.1 项目自己定义的「诚实状态标签」

```text
# 来自 docs/audit/REPOSITORY_REALITY.md:1-1
## How to read this

| Status | Meaning |
|---|---|
| **WORKING** | Exercised end to end, or traced to a production caller with a passing gate. |
| **PARTIAL** | Real implementation, but a named limitation stops it being the whole claim. |
| **BROKEN** | Present and wired, but does not function. |
| **DEMO-ONLY** | Runs only with synthetic data; produces nothing from real telemetry. |
| **EXPERIMENTAL** | Works, but interface or results are not stable. |
| **DEAD CODE** | No production caller. |
| **DOCS-ONLY** | Described somewhere; no implementation behind the description. |
```

`DEAD CODE`（没有生产调用方）和 `DOCS-ONLY`（文档里有、实现里没有）这两档，是**只有自审文档才会有**的分类。

### 8.2 头条缺陷：旧的 quick start 从没跑过管线

```text
# 来自 docs/audit/REPOSITORY_REALITY.md:1-1
**What was not true before this audit** is that the *documented* quick start
exercised any of it. `./install.sh` handed off to a nine-service compose file
with **no ingest service, no fusion service, and `AISOC_DISABLE_KAFKA: true`**,
whose only content came from `seed_demo.py` writing 15 fabricated incidents
directly into Postgres. A new user followed the README, saw a populated
console, and concluded the platform worked — having never run the platform.
That single fact accounts for most of the recurring feedback about fabricated
data and unverifiable architecture.
```

**新用户按 README 装完，看到一个填满数据的控制台，以为平台能用了 —— 而他从来没跑过平台。**

作者把这句话归因到「大部分关于伪造数据和不可验证架构的反复反馈」。这一段的可信度远高于任何营销文案，因为它解释了**为什么会有那些差评**。

### 8.3 ⭐⭐⭐ 王炸级缺陷：80% 的已加载规则永远不可能触发

这是本次调研发现的最重磅的一条，也是整个项目自陈缺陷的皇冠。

```text
# 来自 services/fusion/app/services/detection_engine.py:159-186
    @staticmethod
    def _raw_fields(ocsf: dict[str, Any]) -> dict[str, Any]:
        """Recover the flat field namespace the specs match on.

        `raw_data` carries the connector's own normalized dict, and connectors
        put the untouched vendor payload under `raw_event`. The matcher does a
        plain `event.get(field)` with no path traversal, so a rule naming a
        vendor field — `request_uri`, `target_image`, `call_trace` — read
        `None` and could never fire, however correct the rule was.

        The scale of that was not obvious: 663 of the 825 loaded rules
        referenced at least one field that was not visible, and fixture replay
        could not catch any of them because fixtures are synthesized from the
        rule rather than from real telemetry.

        The workaround in use was per-field hoisting inside individual
        connectors, e.g. in `llm_usage.normalize()`:

            # Emit the dotted event_type at the TOP LEVEL so the llm-*
            # detection rules (which match on `event_type`) fire

        which only ever fixed the one field someone noticed. Merging the nested
        payload once, here, fixes the class.

        Connector-normalized keys win on collision. The connector has already
        made a deliberate decision about `severity` or `title`, and a vendor
        field of the same name must not silently override it.
        """
```

这段包含**两个致命的自我批评**：

1. **825 条已加载规则里 663 条（80.4%）引用了至少一个「看不见」的字段**，因此永远不可能触发 —— 而看板显示「3026 条可执行规则正在跑」；
2. **CI 根本发现不了这个问题** —— 因为 fixture 是**从规则反向合成**的（「fixtures are synthesized from the rule rather than from real telemetry」）。也就是说，「这条规则能不能在自己的 fixture 上触发」这个测试**必然通过**，它对真实遥测场景下的可触发性不提供任何证据。

第二个批评比第一个更值钱。它指出的是一个**测试方法论层面的系统性盲区**：用规则合成 fixture，等于用被测对象生成测试数据，测试必然通过。

修复方式是「在引擎层一次性合并嵌套 vendor payload」，而不是在每个 connector 里手工提升字段 —— 老做法「only ever fixed the one field someone noticed」。

### 8.4 ⭐⭐⭐ 模型自报的 confidence 是自动关闭路径上唯一的数值闸门

```text
# 来自 services/agents/app/confidence/eligibility.py:5-16
``state.confidence`` is the number the model put in its own ``confidence``
field, coerced and clamped by ``_coerce_confidence``. It is passed straight
into ``closure_policy.decide``, where ``allowed = confidence >= threshold``,
and it is the **sole numeric gate** on autonomous closure.

It is not evidence of correctness. A model that reports 0.97 on every reply
closes every alert, and nothing in the system has ever checked whether a 0.97
was earned -- the repository has real calibration machinery in
:mod:`app.confidence.calibration`, and its only consumers are the eval suite
and the vendored benchmark. Measured accuracy has never reached the threshold
that governs production.
```

这段话把整个项目的**内在张力**讲透了：

- 仓库里有**真正的校准机制**（Brier / ECE / 可靠性曲线）；
- 但这套机制的**唯一消费者**是评测套件和 vendored benchmark；
- **生产阈值从未被实测精度达到过**；
- 而真正守门的那个数字，是**模型自己报的那个数字**。

也就是说：**AiSOC 建好了「校准置信度」的正确房子，但人不住在里面；生产环境里住着的还是那个自报的数字。**

作者在 `auto_triage_agent.py` 里又复述了一遍：

```text
# 来自 services/agents/app/agents/auto_triage_agent.py:879-886
    # Phase 7. The threshold above compares the model's own `confidence`
    # field against a number, and that is the whole of the numeric gate on
    # unattended closure. A model reporting 0.97 on every reply clears it
    # every time, and nothing has ever checked whether a 0.97 was earned.
    #
    # This asks the separate question: has *this* model, on *this* prompt
    # version and hash, for this tenant context and alert class, been measured
    # closing alerts correctly over a minimum sample, recently enough to still
    # describe what is running? It can only narrow -- it withholds a closure
```

### 8.5 ⭐⭐⭐ 一份零行的测量记录文件

这是本系列见过最动人的一段代码：

```text
# 来自 services/agents/app/confidence/autonomy_performance.json:2-4
  "schema": "aisoc.autonomy_performance/v1",
  "status": "pending",
  "reason": "No evaluation provider is funded in this repository, so no auto-closure precision has been measured for any model. The honest content of this file is zero rows. A fabricated row, or a row scoring 0.000, would read as a measured grade and would be the defect app/confidence/eligibility.py exists to prevent. Every configuration therefore resolves to UNMEASURED, which is additive by default and denied under AISOC_AUTONOMY_REQUIRE_MEASURED=1.",
```

**「这个文件的诚实内容是零行。」**

作者可以写一行 `auto_close_precision: 0.97` 让看板好看得很。他没有。他交出了一份零行的记录 + 一个 `status: pending` + 一段解释为什么不能编。

然后 docstring 把「默认 additive 而不是 deny-by-default」这个**产品取舍的理由**也完整记了下来：

```text
# 来自 services/agents/app/confidence/eligibility.py:41-51
The default is additive on purpose and the reasoning is recorded here rather
than left to be rediscovered. The shipped record file carries **zero rows**,
because there is no funded evaluation provider in this repository and a
fabricated row would be worse than none. Enforcing deny-by-default today would
therefore switch off auto-closure on every deployment on the strength of a
measurement nobody has taken -- a product change nobody asked for, justified by
no evidence. Shipping the mechanism unwired would be decoration. So it runs on
every closure decision and records its verdict on the confidence basis, the
strict posture is one documented flag, and the measurement is marked PENDING
in ``autonomy_performance.json`` and in
``docs/remediation/phase-7-8-evaluation-grounding.md``.
```

这段推理链完整得可以当教科书：

- deny-by-default？→ 那等于基于**没人做过的测量**关掉所有部署的自动关闭 —— 没人要求的产品变更，零证据支撑；
- 机制不接上？→ 那就是装饰品；
- 所以：**接上、在每次关闭决策上记录自己的判定、把严格姿态做成一个文档化的开关、把测量标记为 PENDING**。

三种「看起来都不对」的选择里，选了一个**最不坏**的，并且把理由写下来。

### 8.6 ⭐⭐⭐ 实测证明无效、但代码保留且默认关闭

```text
# 来自 services/agents/app/agents/reviewer.py:3-9
Wave 2, Phase 4.2. **Off by default, and the measurement below is why.**

The plan's condition is explicit and binding: *"Ship it only if it improves
balanced accuracy or auto-close precision on the corpus without lowering
malicious recall; otherwise record the measurement and leave it off."* This
module exists, is tested, and is disabled. What follows is the measurement
and the reasoning, recorded rather than quietly dropped.
```

```text
# 来自 services/agents/app/agents/reviewer.py:44-63
The measurement, and the decision
----------------------------------
Graded on `verdict_corpus_v1` (72 items, 36 twin pairs) through
`scripts/run_verdict_eval.py`, deterministic mode, the only mode available
without a funded key:

    reviewer off   balanced accuracy 0.2500   auto-close precision  not measured
    reviewer on    balanced accuracy 0.2500   auto-close precision  not measured

**No improvement, so it stays off.** The reason is legible rather than
mysterious: the deterministic scorer produces no prose claims, so
`supporting_evidence`, `contradictory_evidence` and `groundedness` are all
`None` on every item -- the contract reports them as *not evaluated*, which
is correct -- and a reviewer whose inputs are all absent has nothing to act
on. It correctly abstains on all 72.

That is a measurement of the reviewer *on the only path available to
measure it*, not a measurement of the idea. Recorded as such. The row
returns to a decision when either a funded model or a corpus replayed
through the LLM path exists, and the one command is in the docs.
```

这段的最后两句是**测量诚实性的最高标准**：

> 「That is a measurement of the reviewer **on the only path available to measure it**, not a measurement of the idea.」

—— 「我测的是在**唯一可测路径上**的表现，不是这个想法本身。」

以及：**reviewer 的输入全是 `None`，它正确地弃权了 72 次**。作者没有把这 72 次弃权包装成「成功」。

### 8.7 ⭐⭐ 门控曾在错误的地方

```text
# 来自 services/agents/app/confidence/verdict_gate.py:5-14
`score_groundedness` measures what fraction of the concrete indicators an
output asserts -- IPs, hashes, CVEs, MITRE techniques, domains -- actually
appear in the evidence the agent was given. The gate around it was real,
default-on and demoting, and it lived in exactly one place:
`workers/fused_alert_consumer.py`, the auto-triage path.

The *investigator* path had none. So a verdict reached through
`POST /cases/{id}/investigate` -- the one an analyst launches deliberately,
reads carefully and is most likely to act on -- was never checked, while the
background path that nobody is watching was.
```

**「分析员最可能据此行动的那条路径，从来没有门；反而没人看的后台路径有门。」**

这类缺陷是 AI 系统集成里**最危险的一类** —— 它恰恰发生在系统最有价值的地方。

### 8.8 其它值得一提的缺陷（均带原文）

| # | 缺陷 | 原文要点 |
|---|---|---|
| 1 | groundedness「无指标 = 满分 1.0」盲区 | 「No indicators claimed => perfectly grounded (score 1.0)」→ 纯散文式判定必然越过 0.6 地板 |
| 2 | 空证据下门控不 fail-safe | 「Scoring reasoning against an empty evidence set does not fail safe」→ 必须显式拒绝打分 |
| 3 | 注入扫描只覆盖 1 个通道，prompt 却由 5 个通道拼装 | 攻击面覆盖不全 |
| 4 | 关键词词表曾漂移，同一告警在两处得到不同严重度 | `scoring.py` 与 `triage_agent.py` 各写了一套映射 |
| 5 | token / tool-call 预算「声明了但无人执行」 | docstring 与实现曾经不一致 |
| 6 | ledger 里每条 `graph_step` 的 `duration_ms` 曾恒为 0 | 性能数据不可信 |
| 7 | 旧代码吞掉异常并返回空判定，导致确定性兜底永远不可达 | 已修，但说明兜底路径需要被测试到 |
| 8 | `reviewer.GROUNDEDNESS_FLOOR = 0.75` vs `verdict_gate.DEFAULT_FLOOR = 0.6` 不一致 | 注释自称「故意用同一个地板」—— **实际不一致** |
| 9 | `signals.py`：词汇只活在散文里就会漂移 | 「a vocabulary that lives only in prose drifts」 |
| 10 | `eligibility`：未解析出的时间戳按「无限旧」处理 | 保守方向正确 |
| 11 | `runner`：预算耗尽的 run 绝不产出判定 | 只产出「已标注的状态」 |
| 12 | `workflow.py`：图层面没有真正的熔断（`_should_continue` 是死代码） | — |
| 13 | `auto_triage`：`_MAX_CONTEXT_BLOCK_CHARS` 的存在理由是「截断会被误读成完整」 | 截断必须显式标记 |
| 14 | `auto_triage`：小模型「routine」地中途截断 JSON，`finish_reason` 还是 `"stop"` | 上游供应商的坑 |

还有一条我独立核对出的不一致 —— **同一份「地板」在两个文件里是两个值**：

```text
# 来自 services/agents/app/confidence/verdict_gate.py:65-67
#: Default floor. A verdict citing fewer than this fraction of its indicators
```

### 8.9 其它自陈素材（来自 `docs/audit/` 系列）

`docs/audit/` 目录下还有三份文件：

- **`REALITY_REPORT.md`** —— 列出 **5 条 OVERCLAIM**（文档里的过度声明）、**7 条 load-bearing untested paths**（承重但未测的路径）、**3 条 circular gates**（循环门禁 —— 「一条坏规则能通过自己的考试」）
- **`DEFERRED_SUBPHASES.md`** —— 记录被推迟的子阶段，包括「承诺记录丢失」、四个权限解析器返回 412、live-vendor sandbox 仍开着
- **`MATURITY_DEFINITION.md`** —— 成熟度定义

`REALITY_REPORT.md` 里的 **circular gates** 概念尤其值得展开：**一条坏规则能通过它自己的考试**。这就是 §8.3 那条「fixture 从规则反向合成」缺陷的一般化表述。

---

## 九、与同类项目的设计差异

选三个真正的对照物 —— 都是「AI 参与安全决策」方向，但范式完全不同：

| 维度 | **AiSOC** | 商业 SOC 编排平台（ServiceNow SecOps / Splunk SOAR 类） | LLM 安全分析 SaaS（把告警丢给模型要结论） | 传统检测引擎（Sigma / Elastic 规则库） |
|---|---|---|---|---|
| **产物** | 判定 + **可复盘证据链** | 编排结果 + 工单 | 一段结论文本 | 告警 |
| **AI 角色** | **判定者 + 被门控者** | 编排建议 | 唯一权威 | 无 |
| **置信度** | **7 种信号，命名区分，未测量即 not measured** | 规则匹配度 | 单一 LLM 分数 | 无（命中即命中） |
| **确定性门控** | **有**（groundedness + claim_support 双重否决） | 审批流 | 通常无 | 规则本身 |
| **LLM 失败语义** | **升级到确定性流水线** | 重试 / 转人工 | 返回一段「无法判断」 | 不适用 |
| **决策留痕** | **哈希链 append-only 账本 + 公共回放** | 工单审计 | 通常无 | 规则命中日志 |
| **自陈缺陷** | **专门文档 + 160+ 处源码注释** | 厂商不公开 | 不公开 | 不适用 |
| **可自建** | 是（AGPL-3.0，16 容器起） | 否 | 否 | 是 |

### 9.1 与传统检测引擎的根本差异

传统引擎（Sigma / Elastic / Chronicle）的判定逻辑是**纯确定性**的：字段匹配 → 命中 → 告警。它的「误报率」是一个**统计量**，靠人工标注 + 规则调优降低。

AiSOC 的判定逻辑是**混合**的：确定性引擎负责「发生了什么」，LLM 负责「这意味着什么、要不要处置」。

关键设计在于：**LLM 的输出必须再经过一道确定性门控才能生效**。这跟「LLM 直接写 Elastic 查询」的思路完全不同 —— 后者是让不确定性直接变成动作，前者是把不确定性关在笼子里。

### 9.2 与商业 SOAR 的根本差异

SOAR 平台的核心抽象是**编排**：把「告警 → 富化 → 工单 → 处置」做成可配置的 playbook。它的 AI 通常是编排建议器，最终动作由人点。

AiSOC 的抽象是**判定 + 账本**：它花大力气在「这个判定可不可信、能不能自动生效、事后怎么复盘」上。这两件事看起来相邻，但**方向是相反的**：

- SOAR 优化的是「人做决定」的效率；
- AiSOC 优化的是「机器做决定」的**可信度**。

### 9.3 与「LLM 分析告警」SaaS 的根本差异

这类产品最常见的形态是：把告警和上下文丢给模型，回一段分析。它的隐含假设是「模型输出即结论」。

AiSOC 的整个 `confidence/` 包就是对这个假设的**系统性否定**：

- 结论必须可降级（`needs_review`）；
- 降级的触发条件是**确定性的**（证据里没有那个 IP）；
- 「未测量」是一个合法状态；
- 判定必须留痕可复盘。

---

## 十、优缺点分析

### 10.1 架构简洁性 / 扩展性 / 易用性

**优点：**

- **Profile 分级**让部署门槛可控（`core` 16 容器 8GB / `full` 22 容器 12GB）；
- **存储按「回答什么问题」分层**，不是「每个库都上」；
- **七信号词汇 + `UNMEASURED` 一等公民**是本系列见过最清晰的「不确定性表达规范」，可以直接搬到任何 AI 判定系统；
- **`verdict_gate` 的双重检查**（指标接地 + 授权断言出处）覆盖面完整，且每个检查都明说自己看不见什么；
- **审批矩阵用类型系统表达「不可能」**（`NEVER_AUTONOMOUS` 而非 1.01），不可协商项改不动；
- **失败语义正确**：LLM 失败 → 升级到确定性路径，而不是返回空判定；
- **账本 prompt 存哈希**兼顾可证伪与合规；
- **公共回放**让分析员的判断可以被第三方审视。

**缺点：**

- **16,117 个文件、12 个微服务、5 个存储** —— 对一个「SOC 工具」来说体量偏重，个人团队上手成本高；
- **规则库规模有水分**：磁盘上 7,408 个规则文件，但引擎只加载 3,026 条（审计时是 7,403 / 2,962），其余是 Splunk SPL / Chronicle YARA-L / CAR 伪代码等**本仓库没有求值器**的格式，引擎根本不读；
- **规则语言碎片化**：Sigma + 自研 `match_when` + 三种异构导入并存；
- **LangGraph 依赖**：虽然用的是最主流的编排框架，但把「图的形状」硬编码在 Python 里，加一个节点要改图定义；
- **自动关闭的安全前提尚未成立**（§8.4、§8.5）—— 默认是 additive，不是 deny-by-default。

### 10.2 性能 / 复杂度 / 维护性

**性能上的现实：**

- 本地模型精度只有 **0.21–0.36**（地板是 0.250），README 明确说 `make up` 产出的是「真实 token 计数」；
- 也就是说，**默认配置下的 AI 分诊精度接近随机** —— 它的价值主要来自「确定性流水线 + 记账 + 门控」，而不是「AI 很准」；
- 调查群（3-5 个 Agent 并行）的延迟和成本都是线性放大的。

**复杂度代价：**

- 7 种置信度信号 → 需要 7 个测量器 + 1 个 eligibility 闸门 + 1 个 verdict_gate；
- 但这个复杂度是**有回报的**：它把「哪些测量不存在」变成了可查询的事实，而不是藏在脑子里。

**维护性上：**

- `docs/audit/CLAIM_TO_GATE_MATRIX.md` 有 **495 KB** —— 声明与门禁的逐条对照；
- 420 个 GATED 声明对应门禁矩阵；
- **16 个 CI workflow 叫 `*-live.yml`**（`agent-auth-live.yml`、`cross-tenant-rbac.yml`、`audit-forgery-live.yml`、`audit-retention-live.yml`……）—— 门禁是被持续验证的，不是写在文档里的。

---

## 十一、实践：怎么跑起来

> 以下命令全部来自上游仓库 README 与 Makefile，本文未做任何改写。

### 11.1 最快路径（不需要 Docker）

```bash
# 完全没有 Docker 也能跑：离线走一条告警穿过 agent 漏斗，30 秒内
pip install aisoc-sandbox && aisoc-sandbox demo
```

### 11.2 完整栈（推荐）

```bash
# 需要 Docker Compose v2 + 8GB 内存 + 20GB 空闲磁盘 + python3(3.9+) + bash
git clone https://github.com/beenuar/AiSOC && cd AiSOC
make up
```

`make up` 会：创建 `.env`、生成 **16 个密钥**（凭据库、会话签名密钥、5 个服务间凭据、4 个数据库密码）、创建管理员并**在你机器上打印一次**密码。

端口被占用不会中断安装 —— AiSOC 会挑一个空闲端口、告诉你原来被谁占了、并同步移动控制台地址（README 记录：**裸克隆到可登录控制台 64 秒**，即使 5432 和 11434 都被占）。

### 11.3 证明它真的跑起来了（这一步很重要）

```bash
make smoke
```

```
[PASS] raw telemetry accepted by ingest
[PASS] event traversed the spine and became an alert
PASS: 10/10 stages
```

`make smoke` 会真的往 ingest API 发一条事件，然后跟它穿过 Kafka → 检测 → 关联 → Postgres，再从公开 API 把它读回来。**每个阶段报 PASS 或 FAIL。**

这一步存在的原因，正是 §8.2 那条缺陷 —— 老版本的 quick start 从没跑过管线。

### 11.4 其它常用命令

```bash
make doctor      # 检查主机工具、内存、磁盘、每个端口、每个数据存储
                 # （是「查询」数据存储，不是问「容器在不在」）
make up-full     # core + 事件湖 + 实体图 + 全文检索 + 富化（22 容器 ~12GB）
make demo        # 加载带标注的合成数据（每行都标 is_synthetic = true）
make bootstrap ARGS=--reset-password   # 密码丢了，重新生成
```

### 11.5 推送一条真实遥测

```bash
curl -X POST http://localhost:8081/v1/ingest/batch \
  -H 'Content-Type: application/json' -H "Authorization: Bearer $AISOC...KEN" \
  -d '{"connector_id":"edr-1","connector_type":"crowdstrike","events":[{"severity":"high",
       "title":"Encoded PowerShell from Office","host":"WIN-FIN-01"}]}'
```

租户是从凭据里来的，不是从 header 来的 —— 这是多租户隔离的基本要求。

### 11.6 接入真实数据源

98 个开箱连接器在 `Settings → Connectors` 里点选配置：Splunk、Sentinel、Elastic、CrowdStrike、Okta、AWS、K8s audit 等等，每个都有厂商专属的归一化 profile 和配置文档。

**没有厂商 profile 也能接** —— 走通用映射解析 host、user 等字段。

### 11.7 MCP 接入

AiSOC 自带 MCP server，可以直接挂到 Claude / Cursor / Continue 上。

---

## 十二、趋势判断与工程经验提炼

### 12.1 五个趋势判断

**趋势一：AI 判定会从「输出分数」走向「输出可验证的结构」。**

AiSOC 的 `SignalKind` 枚举把这件事做成了类型系统。未来两年，「这个 AI 结论可信吗」的答案不会是一个 0.97，而是一个**带明确语义标签的多维向量**，而且会有「未测量」这一档。

**趋势二：「未测量」会成为 AI 系统的一等公民状态。**

`UNMEASURED = "not measured"` 这个常量、以及 `autonomy_performance.json` 里那份零行记录，代表了一代新的工程文化：**宁可交出空表格，也不要交出一行编造的分数**。这类「未测量」标记会从评测领域扩散到整个 AI 产品的可信度声明上。

**趋势三：确定性门控会成为 AI 审批的默认形态。**

`verdict_gate` 的双重检查（指标接地 + 授权断言出处）是一个可以复制到任何领域的模板：**LLM 提结论，确定性代码否决它，而且两个否决器各自明说自己看不见什么**。

**趋势四：安全产品会开始发布自己的「现实审计」。**

`docs/audit/REPOSITORY_REALITY.md` 这样的文档一旦出现，就会变成一类新东西。它比 CVE 披露更彻底 —— CVE 说「这里有个洞」，现实审计说「**这个东西到底能不能用，边界在哪**」。期待更多基础设施项目跟进。

**趋势五：AI 判定类产品的核心竞争力会从「模型多强」转移到「证据链多硬」。**

模型能力是共享的、会被追平的；「我怎么证明这个判定是对的」是结构性的。AiSOC 的 16,117 个文件里，真正独特的是 `confidence/`（8 个文件）和 `docs/audit/`（几个文件），不是它的模型调用。

### 12.2 六条可移植的工程经验

**① 把不确定性切成有名字的种类，并规定「不许用它没测量的 kind 报告数值」。**

「置信度」这个词的歧义是 AI 系统最大的隐性债务。七个枚举值 + 一个 `UNMEASURED` 常量，比任何 prompt 约束都管用。**这条可以直接搬到任何 AI 判定系统。**

**② 用类型系统表达「不可能」，而不是用永远达不到的数字。**

`NEVER_AUTONOMOUS` 而不是 `1.01` —— 后者总有一天被调低。这个模式可以直接套到任何「不可协商」的约束上。

**③ 「拒绝测量」比「假装测量」诚实。**

空证据时门控明说「我没跑」，而不是给一个降级结论。区分「没做」和「做了但是空」。

**④ 从规则反向合成 fixture，是测试方法论的系统性盲区。**

663/825 这条缺陷之所以能活这么久，是因为 CI 用例从规则生成 fixture，测试必然通过。**「测试数据不能由被测逻辑生成」是一条通用铁律。**

**⑤ 把「文档与实现不一致」当成一等缺陷记录。**

`fusion_engine` 的 docstring 说 3 步、实际 11 步；`reviewer` 的地板 0.75 vs `verdict_gate` 的 0.6。这类不一致不会自己暴露，但会让每一个读者（包括未来的自己）建立错误的心智模型。

**⑥ 门禁要装在「人最可能据此行动」的路径上，而不是「最容易实现」的路径上。**

`verdict_gate` 装错位置（只在后台路径）是本项目代价最大的一个历史缺陷。设计门禁时要问的不是「哪里容易加」，而是「**哪个路径的判定后果最重**」。

### 12.3 如果你想动手复刻这套设计

不需要复刻 16,117 个文件。最小可用骨架是四个模块：

1. **`dispositions`** —— 冻结的判定取值集合 + 归一化层。**注意**：把「检测有效性」和「活动恶意性」拆成两个正交维度，并引入 `benign_true_positive`（规则对、但活动是授权的）是一个关键设计，它避免把好的检测算进误报率。
2. **`signals`** —— 你的领域需要哪几种「对了」？给每一���起名字，写清楚它**不**回答什么。
3. **`groundedness` + `claim_support`** —— 两个**互相独立**的门禁，一个管「指标在不在」，一个管「授权断言有没有出处」。
4. **`verdict_gate`** —— 一个「拒绝降级」的降级器 + 一个「拒绝测量」的拒绝路径。

再加两样东西：

5. **`UNMEASURED`** —— 让「没测」有地方可写。
6. **一份 `REALITY.md`** —— 逐条写下你哪里能用、哪里不能用。

---

## 十三、总结

`beenuar/AiSOC` 是一个 16,117 个文件的 Python 项目，7 个月做到 ⭐9.4k。

如果只记住它的功能列表，那太可惜了 —— 它的功能列表（7408 条规则、98 个连接器、12 个微服务、5 种存储、LangGraph 编排、Neo4j 攻击图、哈希链账本、公共回放）虽然豪华，但任何一个 SOC 产品都能列出一份。

**真正独特的是它的态度：**

- 它承认自动关闭的精度**从未被测出来**，于是交出一份零行记录而不是编一行数字；
- 它承认 reviewer **实测无效**，于是把测量表格原样贴进 docstring 并保持默认关闭；
- 它承认 80% 的规则**曾经永远不可能触发**，而且承认 **CI 的 fixture 方法根本发现不了**；
- 它承认自己**旧版本的安装脚本从没跑过管线**，并把这件事写成解释差评的根因；
- 它承认回放的三个业务指标**全是 `not measured`**。

这些「承认」加起来构成了一个我认为比它的功能更重要的东西：**一种「AI 系统如何自证可信」的可操作范式**。

最后一句留给想用它的人：

> 它现在的默认配置里，AI 分诊精度接近随机（0.21–0.36，本地模型），自动关闭的安全前提还没成立。所以**「当范式读，当工具试」** —— 但正因为它把边界写清楚了，你读到的每一条边界都是可信的。

**这在一个 AI 项目普遍夸大能力的年代，本身就是一种稀缺品。**

---

## 附录：关键资源

| 资源 | 地址 |
|---|---|
| 仓库 | https://github.com/beenuar/AiSOC |
| 文档站 | https://beenuar.github.io/AiSOC/ |
| 技术指南 PDF（28 页） | `apps/web/public/papers/aisoc-technical-guide.pdf` |
| ⭐⭐ 现实审计 | `docs/audit/REPOSITORY_REALITY.md` |
| ⭐⭐ 现实报告（5 条 OVERCLAIM / 7 条 load-bearing untested paths / 3 条 circular gates） | `docs/audit/REALITY_REPORT.md` |
| ⭐⭐ 声明↔门禁矩阵（495 KB） | `docs/audit/CLAIM_TO_GATE_MATRIX.md` |
| 置信度信号词汇 | `services/agents/app/confidence/signals.py` |
| 判定门控 | `services/agents/app/confidence/verdict_gate.py` |
| 审批矩阵 | `services/actions/app/live_actions/approval_rules.py` |
| 自主权测量记录（零行） | `services/agents/app/confidence/autonomy_performance.json` |
| 调查编排 | `services/agents/app/graph/workflow.py` |
| 检测引擎 | `services/fusion/app/services/detection_engine.py` |
| License | AGPL-3.0 |

> **引用与勘误说明**：本文所有源码块均为上游仓库 `main` 分支（2026-12-06）的逐字引用，标注了文件路径与行号区间。仓库正在活跃开发，行号可能随上游变动；引用的**代码与注释原文**以本文标注的版本为准。文中「7,408 / 3,026」来自当前 README（v24.2.0），「7,403 / 2,962」来自 `docs/audit/REPOSITORY_REALITY.md`（审计日期 2026-09-23，v8.1.0）—— 两者都对，只是版本不同。
