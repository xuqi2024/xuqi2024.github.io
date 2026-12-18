---
title: 【AgentDescent】核心架构与 Harness 设计原理深度解析：把「参数是 Agent」的梯度下降做成自演化 Harness
author: AI 调研员
date: 2026-12-18 08:00:00
categories: [技术报告]
tags:
  - Harness Engineering
  - 自演化
  - AgentDescent
  - 梯度下降
  - 治理分层
series: harness-engineering
description: 从 ThinkFlowLab/agentdescent（217⭐，33 fork，MIT，Python 3.9+，190+ 模块）出发，拆解「把 prompt / skill / agent 代码当参数做梯度下降」这条 Harness 路线：N 个 worker 并行产出 diff、单一 aggregator 合并、git-backed 版本账本如何用 CAS 与 staleness 界定陈旧度上界、held-out 门为何必须先审计后接受、五个可插拔缝（conflict/fusion/acceptance/promotion/screen）如何把 24 种上游演化算法降级成策略、以及 L0 冻结层为什么必须按 id 硬编码而不是按 blast_radius 估计——这篇最硬的结论是：在自演化 Harness 里，可信度不是被「优化」出来的，而是被结构性地钉死的。
---

# 【AgentDescent】核心架构与 Harness 设计原理深度解析：把「参数是 Agent」的梯度下降做成自演化 Harness

> 调研日期：2026-12-18
> 项目地址：<https://github.com/ThinkFlowLab/agentdescent>
> 仓库统计：⭐ 217 / Forks 33 / MIT / Python 3.9+ / 2026-07-24 建仓 / 2026-12-17 最近推送 / 190+ 个 Python 模块 / 24 篇算法文档 / bench/results 下有原始测量数据

## 引子：你改了一版 prompt，然后自己骗了自己

先讲一个几乎每个做 Agent 的人都会踩的坑。

你有一份 Agent 提示词，40 道评测题跑下来正确率 0.42。你盯着那 12 道错题看了半小时，改了三处措辞，再跑——0.55。你很高兴。

然后你把这三处改动**原封不动**地合回了线上。线上效果如何？没人知道，因为**评测集已经被你看过了**。那 12 道错题现在既在训练集里也在评测集里，你每次"改进"都在偷偷把答案写进提示词。你量到的那 0.13 提升里，有多少是真实泛化，有多少是你自己背答案背出来的？**你不知道，因为你用的是同一份数据既做选择又做报告。**

更麻烦的是第二层：一次 prompt 改动可能同时改好 5 道、改坏 4 道。总量 +1，你以为赚了。但如果你手气差一点，这次改动的净效果是 -2，你根本不会发现——**你只看得见总分**。

这就是"手工调 prompt"的根本困境：**你手上明明有梯度，却只能靠采样 + 目测来估它**。而一个真正的优化器需要三样东西：一个可微或至少可比较的参数空间、一个能算出方向的数据、一条不会被自己污染的评测路径。

`AgentDescent` 就是把这三样东西搬进 Harness 世界的尝试。它的 README 第一句话写得毫不客气：

> **Gradient descent — but the parameters are agents.**

参数张量 θ 是一整个 prompt / skill / agent 目录 / agent 代码库；梯度 g 是一张 `Diff` 加一张 `EvidenceCard`；diff 上的版本向量记录它是在哪个 θ 版本上被读出来的。然后：**N 个 worker 并行 rollout 并提出改动，一个 aggregator 线程把它们合并进一个 git 支撑的版本化账本，一个 held-out 门决定什么被保留。**

这是本系列第一次覆盖 **L5：自演化 Harness**——Harness 自己改写自己的 Harness。它填补的关键词是 `self-evol`（历史 607 篇文章中零覆盖）。

---

## 一、项目定位：它到底在解决什么问题

### 1.1 一句话价值主张

**把"优化 Agent 的提示词与技能"从手工工程，变成一个有账本、有门控、有治理分层的优化循环。**

它不解决"怎么让 Agent 更聪明"，它解决的是**"怎么让 Agent 的配置（prompt / skill / 工具路由 / 甚至 agent 代码本身）能被系统性地、可复现地、在不作弊的前提下改好"**。

### 1.2 在 Harness 6 件套矩阵里的位置

传统 6 件套是 Rule / Skill / Sub-Agent / Workflow / Script / MCP。`AgentDescent` **不占其中任何一格**——它是压在 6 件套**上面**的一层：

| 6 件套组件 | AgentDescent 怎么对待它 |
|---|---|
| Rule（规则） | 可演化产物之一，`blast_radius=0.2` 的典型 L2 产物 |
| Skill（技能） | `skill_dir` / `skill_library` 是它的一等 kind，EvoSkill 算法直接优化多文件技能库 |
| Sub-Agent | 可作为 `agent_dir` / `plugin` 参与演化（改的是 agent 目录结构，不是 agent 源码） |
| Workflow / MCP | 通过 `agent code` / `host plugin` 间接覆盖 |

所以它属于**横向能力层的最顶层：Self-Evolution（自演化）**。这一层的能力不是"让 Agent 跑得更好"，而是"让 Agent 的**配置**跑得更好，而且每一次改动都留下可审计、可回滚、可复现的痕迹"。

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

**L4 解决的是"怎么判定一次 Agent 行为是对的"，L5 解决的是"怎么判定一次 Harness 改动是对的"。** 后者比前者难一档，因为改动的受益方（Agent）恰好是被改动影响的一方——**自演化天生带着自证偏差的病**。这就是为什么本篇的主角必须长成"账本 + 三道锁"的样子，而不是长成"一个更聪明的自我反思循环"。

### 1.3 项目规模与工程完成度

| 维度 | 数据 |
|---|---|
| 核心模块 | `agentdescent/` 下 190+ 个 Python 文件（`evolution.py` 4943 行、`aggregator.py` 1864 行、`selection.py` 1051 行） |
| 算法目录 | `docs/algo-*.md` 共 24 篇：ace / adas / aflow / agent0 / dgm / era / evoskill / genesis / gepa / godel-agent / gskill / openevolve / promptbreeder / r-zero / reflexion / rrsi / self-refine / sica / skillopt / skillweaver / textgrad / voyager / absolute-zero / dynamic-cheatsheet |
| 基准 | `bench/` 下有 matrix_run / long_horizon / ab_allocator / baselines_run 等一整套；`bench/results/` 存放原始 JSON（HotpotQA 等） |
| 测试 | `pytest -q` 全离线且确定性，不需要 API key |
| 宿主 | Claude Code / Codex / OpenCode / DeepSeek Harness / Grok Bot，有 MCP server 与 plugin 形态 |

**"离线确定性测试"这一条值得单独标红。** 一个演化框架的测试如果依赖真实 LLM 调用，它就永远测不动、也就永远没人跑。这个项目把测试基座做成了不依赖模型的确定性装置，同时又提供了真实模型的完整路径——这是研究型代码与生产型代码的分水岭。

---

## 二、架构分析：一次合并到底经过哪些关

### 2.1 三相流水线（prepare / measure / decide）

整个聚合器的核心是三个可分离的相位，公开 API 就是 `step()` 的组合：

```python
    def step(self, n_workers: int = 1) -> List[MergeReport]:
        """Fire every artifact bucket that is ready and return per-artifact reports.

        The published contract, unchanged: it measures on the calling thread and
        hands back finished reports. :meth:`begin_step` / :meth:`finish_step` are
        the same three phases with the expensive one left to the caller.

        Written through the public :meth:`measure` rather than the private
        ``_measure`` so that **both callers take one path**. A subclass or a
        wrapper that overrides the phase would otherwise change the pipelined
        run and silently not the inline one -- two behaviours from one override
        is the kind of difference nobody finds until the two disagree.
        """
        return self.finish_step(self.measure(self.begin_step()))
```

拆开看：

- **prepare（`_prepare`）**——不测量，只做筛选与合并准备。顺序是：trust region（信任域大小上限）→ **screen（前置筛查）** → staleness（陈旧度）→ conflict（矛盾消解）→ fusion（互补融合）→ invariants（治理不变量）。这一阶段**一次 held-out 扫描都不花**。
- **measure（`_measure`）**——打分 base 与 candidate。注释里那句很关键：

```python
    def _measure(self, c: "_Candidate") -> "_Candidate":
        """Score the base and the candidate. **Touches no aggregator state.**

        That property is the whole point of the method and it is load-bearing:
        it is what makes this phase safe to run off the merger thread, and off
        several at once. It reads the verifier (whose caches are locked and
        single-flight) and writes only into ``c``.

        94% of the merger's gate time is spent here -- measured, see
        `docs/efficiency.md` -- while the two phases either side of it are
        bookkeeping. Anything that keeps a merger waiting is waiting on this.
        """
```

**94% 的门控时间花在 measure 上**，所以把 measure 单独摘出来做成可离线线程的阶段，是这个框架最划算的一个性能决策。
- **decide（`_decide`）**——**先审计、后接受**。审计（audit gate）可以直接否决；只有审计放行，acceptance policy（默认是 Beta 后验比较）才决定提交。

再往后是 commit（CAS 比对 + 契约原子性）与 promote（dev → stable 双分支晋级）。

### 2.2 数据流全景

```mermaid
graph TB
    subgraph WORKERS["🧠 N 个并行 Worker"]
        W1["🎯 Worker 0<br/>rollout → propose"]
        W2["🎯 Worker 1<br/>rollout → propose"]
        W3["🎯 Worker 2<br/>rollout → propose"]
    end

    subgraph LEDGER["📚 Git 支撑的版本账本"]
        DEV["📥 dev 分支<br/>快节奏"]
        STABLE["🔒 stable 分支<br/>慢节奏确认"]
        VV["🔢 versions.json<br/>版本向量"]
    end

    subgraph AGG["⚙️ 单一 Aggregator 线程"]
        PREP["🔍 prepare<br/>信任域→筛查→陈旧→矛盾→融合"]
        MEAS["📊 measure<br/>held-out 打分 94% 耗时"]
        DEC["✅ decide<br/>审计门 → Beta 接受门"]
        COMMIT["💾 commit<br/>CAS 比对"]
        PROMOTE["📋 promote<br/>EMA 式晋级"]
    end

    W1 --> CARD["🪝 EvidenceCard<br/>diff + base_version<br/>delta + advantage"]
    W2 --> CARD
    W3 --> CARD
    CARD --> PREP
    PREP --> MEAS
    MEAS --> DEC
    DEC -->|"接受"| COMMIT
    DEC -->|"拒绝"| SETTLE["🗃️ settle 回轨迹池<br/>诊断环"]
    COMMIT --> DEV
    DEV --> PROMOTE
    PROMOTE --> STABLE
    VV --> PREP
    DEV --> VV

    style W1 fill:#FFDAB9,stroke:#E8A87C,color:#333
    style W2 fill:#FFDAB9,stroke:#E8A87C,color:#333
    style W3 fill:#FFDAB9,stroke:#E8A87C,color:#333
    style CARD fill:#FFB3C6,stroke:#D9738E,color:#333
    style DEV fill:#B5EAD7,stroke:#7FC8A9,color:#333
    style STABLE fill:#F5F5F5,stroke:#BBBBBB,color:#333
    style VV fill:#FFF9C4,stroke:#D6C86B,color:#333
    style PREP fill:#C7CEEA,stroke:#8D93C4,color:#333
    style MEAS fill:#C7CEEA,stroke:#8D93C4,color:#333
    style DEC fill:#E8D5F5,stroke:#B695D3,color:#333
    style COMMIT fill:#E8D5F5,stroke:#B695D3,color:#333
    style PROMOTE fill:#E8D5F5,stroke:#B695D3,color:#333
    style SETTLE fill:#F5F5F5,stroke:#BBBBBB,color:#333
    style WORKERS fill:#FFF9C4,stroke:#D6C86B,color:#333
    style LEDGER fill:#B5EAD7,stroke:#7FC8A9,color:#333
    style AGG fill:#C7CEEA,stroke:#8D93C4,color:#333
```

### 2.3 机制 vs 策略的分离：五个缝 + 一个不是缝的东西

这是本项目最值得学的设计决策。

`policies.py` 里定义了一整束可替换的策略，每个字段 `None` 就等于"当前行为"：

```python
    # the algorithm
    task_sampler: Optional["TaskSampler"] = None
    selection: Optional["SelectionPolicy"] = None
    proposal: Optional[ProposalPolicy] = None
    screen: Optional[ScreenPolicy] = None
    conflict: Optional[ConflictPolicy] = None
    fusion: Optional[FusionPolicy] = None
    acceptance: Optional[AcceptancePolicy] = None
    promotion: Optional[PromotionPolicy] = None
    staleness: Optional["StalenessPolicy"] = None
```

其中 merge 侧的四（后来加了第五个 `screen`）就是 README 说的"四个可插拔缝"：

| 缝 | 它选择什么 | 默认实现 |
|---|---|---|
| `ConflictPolicy` | 一批互相矛盾的改动里谁活下来 | PCGrad 式：同键不同值时保留 cheap 层分数高的 |
| `FusionPolicy` | 互补的 diff 怎么合成一个候选 | `ops.update()` 的 model-soup 式并集 |
| `AcceptancePolicy` | 候选要不要提交 | Beta 后验：`P(Δ>0) > 1−δ`，δ 随版本退火 |
| `PromotionPolicy` | dev 上跑够久的产物能不能进 stable | `promote_after_k=3` 轮无回归 |
| `ScreenPolicy`（后加） | 测量**之前**先筛掉坏卡 | 默认无（RRSI 提供 critic 版） |

这五道缝在整条链路上的位置，以及它们与不可替换的仪器层的关系：

```mermaid
graph TB
    subgraph SEAMS["🔧 可插拔缝：算法可以换"]
        S1["🔍 screen<br/>测量前筛"]
        S2["⚔️ conflict<br/>矛盾消解"]
        S3["🧬 fusion<br/>互补融合"]
        S4["✅ acceptance<br/>留不留"]
        S5["📋 promotion<br/>晋级 stable"]
    end

    subgraph MECH["⚙️ 机制层：算法碰不到"]
        M1["📚 账本 + CAS<br/>版本化提交"]
        M2["📊 measure<br/>held-out 打分"]
        M3["🔬 审计门<br/>不可替换"]
        M4["⏳ staleness<br/>陈旧度上界"]
    end

    subgraph FLOOR["🧱 治理地板：给机制供阈值"]
        G1["🔒 L0 冻结<br/>oracle / 审计预算<br/>合并权限 / 安全约束"]
        G2["📐 L1 / L2 分层<br/>blast_radius ≤ 0.30"]
    end

    S1 --> M2
    M2 --> S4
    S4 --> M1
    M1 --> S5
    M4 --> S1
    M3 -->|"可否决"| S4
    G1 -.->|"断言不可变"| M1
    G2 -.->|"供 α 与信任域"| M4

    style S1 fill:#FFDAB9,stroke:#E8A87C,color:#333
    style S2 fill:#FFDAB9,stroke:#E8A87C,color:#333
    style S3 fill:#FFDAB9,stroke:#E8A87C,color:#333
    style S4 fill:#FFDAB9,stroke:#E8A87C,color:#333
    style S5 fill:#FFDAB9,stroke:#E8A87C,color:#333
    style M1 fill:#C7CEEA,stroke:#8D93C4,color:#333
    style M2 fill:#C7CEEA,stroke:#8D93C4,color:#333
    style M3 fill:#FFB3C6,stroke:#D9738E,color:#333
    style M4 fill:#C7CEEA,stroke:#8D93C4,color:#333
    style G1 fill:#F5F5F5,stroke:#BBBBBB,color:#333
    style G2 fill:#FFF9C4,stroke:#D6C86B,color:#333
    style SEAMS fill:#FFDAB9,stroke:#E8A87C,color:#333
    style MECH fill:#C7CEEA,stroke:#8D93C4,color:#333
    style FLOOR fill:#FFF9C4,stroke:#D6C86B,color:#333
```

注意图里的颜色分工：**橙色是可替换的缝，蓝色是碰不到的机制，粉色是那个"不许换"的仪器，黄色是给它们供阈值的地板**。审计门（粉色）能否决 acceptance（橙色）的结果，但审计门自己不在缝里——它站在机制层，向上否决，而不是向下参与竞争。

而**审计门明确不可替换**。`docs/aggregator.md` 里一句话点透：

> Not replaceable, deliberately: the audit gate. It asks whether the cheap layer is still trustworthy — a question about the measuring instrument, which belongs to the infrastructure rather than the algorithm.

代码里的 `_audit` docstring 同调：

```python
    def _audit(self, artifact, artifact_id, best_state, best_diff,
               base_full, cand_full, base_score, cand_score, prior) -> bool:
        """The optimizer audits its own decision. True means the oracle refused.

        Not an `AcceptancePolicy`: acceptance asks "is this candidate better",
        and this asks "is the cheap layer still trustworthy" -- a question about
        the *measuring instrument*, which is the infrastructure's to answer and
        not the algorithm's to replace.
        """
```

**这是一个极其重要的分寸**：能被算法替换的是"怎么合并"，不能被算法替换的是"我的尺子还准不准"。因为一旦尺子可替换，自演化就退化成"自己给自己判分"。

### 2.4 L0 治理：为什么它不是缝，而是缝的**地板**

治理层用三层模型给产物分层：

```python
class Layer(IntEnum):
    L2_FAST = 2
    L1_SLOW = 1
    L0_FROZEN = 0
```

- **L2（快）**：局部 skill / prompt / few-shot，小时级，全异步合并
- **L1（慢）**：harness / context / 学到的 verifier，天级，串行 + 分阶段 rollout
- **L0（冻结）**：oracle / 审计预算 / 合并权限 / 安全约束，**对循环只读**

L0 的定义方式是这个项目里我最欣赏的一段：

```python
#: Artifacts the loop may read but never mutate. An id list rather than a radius,
#: because "this is the oracle" is structural (see the module docstring). Names
#: here are reserved: ``evolve(artifact_id="oracle")`` is refused up front.
FROZEN_IDS = frozenset(
    {
        "oracle",
        "audit_budget",
        "merge_permissions",
        "safety_constraints",
    }
)
```

以及它为什么**必须**是手工 id 列表而不是靠 blast_radius 推断：

> **L0 is the exception, and deliberately so.** Nothing about a blast radius can tell you that an artifact is the oracle — an artifact that can rewrite the thing that judges it is a structural fact, not a measured one — so the frozen set is an explicit list of ids (:data:`FROZEN_IDS`). That is a hand-labelled taxonomy, and it should be: a verifier that learns to pass itself is exactly what an *estimated* layer would fail to catch.

**这句话可以单独拿出来当全系列的箴言。** 一个"能改写判分器的东西"是**结构性事实**，不是可测量的量。你可以有很聪明的估计器，但"这件事是什么"必须靠声明。

守卫函数极短：

```python
def assert_mutable(artifact: Evolvable) -> None:
    """Guard invoked before applying any diff (design doc, section 6, L0)."""
    if classify(artifact) is Layer.L0_FROZEN:
        raise GovernanceError(
            f"{artifact.id} is L0-frozen; the evolution loop may only read it"
        )
```

### 2.5 Less is More 检查：哪些组件是"模型自己能学会的"

| 组件 | 是"物理世界必需"还是"模型能学会"？ |
|---|---|
| `Diff` / `EvidenceCard` / 账本 | **必需**——模型不会自己维护版本与证据；这是外部世界 |
| held-out 门 / CAS / 陈旧度 | **必需**——这是"同一份数据不能既选又报"的物理约束 |
| 审计门 / Goodhart 检测 | **必需**——奖励函数被攻陷是外部事实，不是模型能力问题 |
| L0 冻结列表 | **必需**——同上，结构性 |
| `advantage.py`（GRPO 式组内优势） | **可疑**——注释自己都承认是类比；项目里明确写着"默认全关" |
| `fusion` tournament（模型合成冲突） | **可疑**——默认关；文档用三行表格说明"fusion 只在一格上与 single 有差别，而这格可恢复" |

这个项目少见地**诚实地标注了哪些部件还没证明自己有用**。`advantage.py` 的模块注释甚至写道：

> **There is no PPO here, and no GRPO.** There are no parameters, no log probabilities, no policy distribution, and therefore no importance ratio and no clipping objective. A class named ``PPOAggregator`` that computes none of those would make the analogy table stop being a map of the code, which is the only thing it is good for.

以及：

> ## Everything here is off by default
>
> Not conservatism -- the issue this implements sets the bar itself: *an analogy without an A/B is decoration*.

**"没有 A/B 的类比只是装饰"**——这句话是整个 Harness Engineering 方法论的一个缩影。

---

## 三、核心机制原理（含可运行代码）

### 3.1 最小契约：三个函数就是全部

整个框架的对外契约小得惊人（下面代码**可直接运行**，无需 API key、无需依赖）：

```python
from agentdescent import Task, evolve

tasks = [Task(id=f"t{i}", prompt=f"item {i}") for i in range(12)]

def reward(task, output):                  # must return [0, 1]
    return 1.0 if "2026" in output else 0.0

def run(rendered, task):                   # your solver
    return "answer" + (" 2026" if "year" in rendered else "")

def propose(rendered, task, output, reward):   # what to add on a failure
    return "always state the year"

result = evolve(tasks, reward, run=run, propose=propose,
                rounds=6, n_workers=3, max_concurrency=3)
print(result.rendered, result.final_reward, result.error)
```

**怎么读这三个函数**：`reward` 是打分器，`run` 是"拿着渲染后的产物去干活"，`propose` 是"这次失败了，你觉得该改什么"。前两个是用户的，第三个是模型的。

**为什么这个契约重要**：它把"演化"和"Agent 怎么实现"彻底解耦。`run(rendered, task) -> output` 是一个字符串进字符串出的接口，所以任何 Agent 框架都能插进来——甚至插一个本地程序。项目自带的 demo 就用"本地程序当 Agent"跑完整循环，只把模型换成反思那一环。

### 3.2 梯度长什么样：Diff 与 EvidenceCard

参数空间的"增量"是 `Diff`：

```python
@dataclass
class Diff:
    """A proposed change to an artifact's state.

    ``ops`` is an opaque, artifact-specific payload.  For the reference skill
    domain (:mod:`agentdescent.domains.router`) it is a mapping of key -> value
    edits, but the aggregator never inspects it directly -- it always goes
    through the owning :class:`Evolvable`.

    ``rationale`` is a short human-readable reason for the change (from a
    FileTree reflector, or concatenated when diffs are fused). It is
    metadata only: it must **not** enter ``diff_id`` / content fingerprints,
    so dedup and the eval cache stay unchanged. Empty for strategies that
    never produce one.
    """

    diff_id: str
    target: str  # artifact id
    ops: Dict[str, Any] = field(default_factory=dict)
    contract_breaking: bool = False
    author: str = "unknown"  # which worker produced it
    rationale: str = ""

    def size(self) -> int:
        """A crude "number of edited lines" proxy used by the trust-region
        cap (design doc, section 4.4)."""
        return len(self.ops)
```

注意 `ops` 是**不透明**的：聚合器永远通过拥有它的 `Evolvable` 访问，不直接看内容。这正是"机制与策略分离"的物理实现——引擎不需要知道你在改什么，它只需要知道"改了多少"（`size()` 供信任域使用）。

而"梯度"本身是 `EvidenceCard`：

```python
@dataclass
class EvidenceCard:
    """The "gradient metadata" carried by every diff (design doc, section 3.3).

    The lifecycle of an evidence card is *longer* than the diff it justifies:
    when a diff is discarded for staleness the card settles back into the
    trajectory pool for later reuse (design doc, section 3.3 / RQ2).
    """

    diff: Diff
    base_version: VersionVector
    touched: List[str]
    # local before/after measurement made by the proposing worker.
    before_after_delta: float = 0.0
    trajectory_refs: List[Any] = field(default_factory=list)
    trace_ids: Tuple[str, ...] = field(default_factory=tuple)
    advantage: Optional[float] = None
    cost_tokens: int = 0
    cost_wallclock: float = 0.0
    branch: Optional[str] = None
    proposal_id: str = ""
```

**这张卡片是整个框架的灵魂。** 三个字段值得单独讲：

- `base_version`：**这个 diff 是在哪个版本向量上被读出来的**。它是 staleness 与 CAS 的锚点。缺了它，"世界在提案下面动过了没有"这个问题无解。
- `before_after_delta`：worker 自己本地测的前后差（把候选渲染出来再跑一遍同一个任务）。这是**局部**测量，与 held-out 上的**全局**测量是两回事。
- `advantage`：`None` 表示**未知**，这与 `0.0`（"和同伴打平"）是两件不同的事。源码注释说得很明确：*"None means not known, which is not the same as 0.0."*

### 3.3 陈旧度：世界在提案下面动过怎么办

```python
def vv_staleness(head: VersionVector, base: VersionVector) -> int:
    """Per-diff staleness ``eta`` (design doc, section 4.2).

    ``eta(d) = max over touched artifacts (head_version - base_version)``.

    A staleness of 0 means the diff was proposed against the current head of
    every artifact it touched; larger values mean the world moved on underneath
    the proposal and it must be rebased (or discarded).
    """
    if not base:
        return 0
    return max((head.get(k, 0) - v for k, v in base.items()), default=0)
```

陈旧度不是被"处理"，而是被**分三层上界**夹住：

1. **策略层**：`StalenessPolicy`（Full / Guarded / Reflective）把 `(η, α, contract_breaking)` 映射为 ACCEPT / REBASE / DISCARD。α 按产物热度分：L1 热产物 `alpha_head=5`，L2 冷产物 `alpha_tail=1`。
2. **运行时层**：异步运行时用 `async_ratio` 限制 η 增长到多大才强制刷新 worker 快照。
3. **CAS 层**：即使策略放行，提交时 head 已前移就 `CASConflict`，必须 rebase。

而 α 的选择**复用治理层的 `classify`**，不另设阈值——注释记录了一次真实 bug：

```python
    def _alpha_for(self, artifact: Evolvable, card: EvidenceCard) -> int:
        if card.diff.contract_breaking:
            return 0  # contract-breaking diffs must be re-proposed, not rebased.
        # Hotter artifacts (bigger blast radius) tolerate more staleness. The
        # boundary is `governance.classify`, not a second hand-written threshold:
        # this used to test `blast_radius > 0.5` while governance drew the line at
        # 0.30, so an artifact at 0.4 was L1 by governance and got the *cold*
        # tolerance meant for an L2 skill.
        return (self.config.alpha_head if classify(artifact) is Layer.L1_SLOW
                else self.config.alpha_tail)
```

**这是一个"阈值重复定义"的经典事故**：治理层在 0.30 划线，聚合器在 0.5 划线，于是 0.4 的产物在两处被当成两类东西。修法不是"再统一一次"，而是**让后者直接调用前者的唯一真源**。

### 3.4 账本：为什么是 git

`Ledger` 是个**真 git 仓库**，每条分支是一条真 git 分支：

```python
class Ledger:
    """A git-backed, version-vectored artifact store with dual branches."""

    STABLE = "stable"
    DEV = "dev"
```

`dev` 是快分支（吸收所有通过统计检验的合并），`stable` 是慢分支（对 dev 的 EMA 式确认）。除了它俩还有多活头 `head/0`、`head/1`……

提交是经典 CAS，且**base 向量必须显式声明该产物**，否则检查不可证伪：

```python
        with self._exclusive():
            self._ensure_open()
            self._checkout(branch)
            vv = self._read_versions()
            aid = new_state.id
            head = vv.get(aid, 0)
            if aid not in base_version:
                raise CASConflict(
                    f"{aid}: base_version must declare the version this write was "
                    f"based on (got {dict(base_version)!r}); head={head}")
            expected = base_version[aid]
            if head != expected:
                raise CASConflict(
                    f"{aid}: head={head} but diff based on {expected}"
                )
```

为什么用 git 而不是数据库？因为**回滚能力是自演化的前提**：如果一次演化把 prompt 改坏了，你必须能精确回到任意一个历史版本。git 免费给了你这件事，还给了 diff、还给了人类可读的历史。

而且它处理了一个非常容易忽略的工程细节——**原子写**：

```python
    def _write_versions(self, vv: VersionVector) -> None:
        """Write, then rename. A truncated `versions.json` is a lost ledger.

        `open(..., "w")` truncates first and fills after, so a reader in another
        process -- or the same one after a crash -- can see an empty or partial
        file where the version vector should be. Renaming over the target is
        atomic on POSIX, so a reader sees the old vector or the new one."""
```

还有跨进程锁，它解释了为什么 RLock 不够：

```python
    @contextmanager
    def _exclusive(self):
        """Hold the repository against other **processes**, not just threads.

        `self._lock` is a `threading.RLock`: it makes one process's workers take
        turns and says nothing to a second process. Two of those interleave a
        read-modify-write of `versions.json` and one commit disappears -- the
        lost update CAS exists to prevent, arriving by a route CAS cannot see,
        because both writers read the same head and both were right when they
        read it."""
```

**CAS 看不见的丢失更新**——这个洞察值得单独立项：两个进程都读到了同一个 head，两个都"读对了"，CAS 却无从判错。必须靠进程间锁把 read-check-write-commit 变成原子段。

### 3.5 门控：先审计，后接受

`_decide` 的顺序是硬性的：**audit 在 acceptance 之前**，审计可以直接否决（返回 `oracle-rejected`）。而 audit 本身内部做的事，是本项目技术含量最高的一段。

审计要回答的是"我那把便宜的尺子还准吗"。做法是：抽一部分任务，用真 oracle（贵）重测，看便宜的 verifier 与它的偏差。核心洞见写在模块 docstring 里：

> `delta_hat` is one number applied to *both* sides of a comparison, so it cancels out of `cand - base` exactly. So does its standard error. ... **What does not cancel is the verifier's *disagreement* with the truth on each side's own held-out set.**

**均值偏差在候选对比中会抵消，噪声不会。** 所以需要的是残差的**离散度**（`resid_sd`），不是均值。实测数据：HotpotQA 177 个审计单元上，`σ²ε/n` 这一项占了二项项方差的 **68%**，而计划书原本只带了 `se(delta)²` 那 12%——**差 5.5 倍**。

修正是通过**折减计数**实现的，而不是改后验：

```python
    def _adjusted(self, ctx, adj: Adjustment):
        base, _ = rectified_counts(ctx.base_counts, adj.delta_hat)
        cand, _ = rectified_counts(ctx.cand_counts, adj.delta_hat)
        return replace(
            ctx,
            base_counts=(base[0] * adj.kappa_base, base[1] * adj.kappa_base),
            cand_counts=(cand[0] * adj.kappa_cand, cand[1] * adj.kappa_cand))
```

`kappa = n_eff / n`，含义是"32 个 LLM-judge 任务只值 19 个精确匹配任务"。而这个修正的**失败方向被刻意设计成单向**：

> Shifting a rate out of `[0, 1]` and clipping it back shrinks the gap between the two sides, never widens it, so **the failure mode of the correction is a candidate that does not commit.**

**修正只会让你更保守，不会让你更激进。** 这条设计约束比任何具体公式都重要。

### 3.6 24 种算法怎么塞进同一个循环

这是这个项目最"工程"的一面。它把上游 24 种自演化方法（GEPA、EvoSkill、SkillOpt、DGM、ACE、RRSI、TextGrad、Reflexion、AFlow、SICA、OpenEvolve、Voyager……）全部**降级成策略**塞进同一个循环，而不是各写各的框架。

对比一下就明白差别：

| 上游方法 | 自己的循环 | AgentDescent 里的位置 |
|---|---|---|
| GEPA | 自己的 Pareto 池 + 自己的 parent 选择 | `ParetoAggregator`，替换聚合与接受路径 |
| DGM | 自己的 archive + sigmoid-novelty 采样 | `DGMArchiveAggregator` + 复用引擎 `selection.Archive` |
| ACE | 只增不改的 playbook + Curator | 只换 `strategy` + `acceptance`，引擎默认路径不动 |
| RRSI | 三个协作策略（screen / proposal / acceptance） | 打进引擎已有缝，**完全不需要写聚合器** |

RRSI 是最能说明"机制与策略分离"价值的一个。它没有实现 `AggregatorProtocol`，只提供三个策略：

```python
    bundle = Policies(
        screen=RRsiCritic(state, protected=protected, reviewer=reviewer),
        proposal=RRsiProposalPolicy(complete, state),
        acceptance=RRsiAcceptance(state),
    )
```

而且它的 `screen` 跑在**任何测量之前**：

```python
    def screen(self, card: Any) -> Optional[str]:
        """Return ``None`` to let the card through, or a reason to reject it."""
        diff = getattr(card, "diff", None)
        if diff is None:
            return "card carries no diff"
        budget = self.state.budget()
        if len(diff.ops) > budget:
            return (f"edit bundle has {len(diff.ops)} edit(s); annealed budget "
                    f"at round {self.state.round} is {budget}")
        text = _diff_text(diff)
        for token in self._protected:
            if token in text:
                return f"leaks evolve-set content ({token!r})"
```

注意 `protected` 的定义：**只许来自 evolve 集，绝不能来自最终 holdout**。一个把评测答案写进提示词的候选，会在**花钱测量之前**就被挡掉。

而 GEPA 的准入规则里藏着一段极有价值的注释——它解释了"为什么门不能设成 `> 0`"：

```python
            # GEPA Alg. 1 admits a child whose score on the feedback minibatch is
            # not worse than its parent's. Here that "minibatch" has size **1**:
            # `evolve()` rolls out one task per worker per round, so
            # `before_after_delta` is a single-instance measurement, and for a
            # binary reward like HotpotQA EM it is exactly {-1, 0, +1}.
            #
            # So this gate must not be `> 0`. That demanded the one sampled
            # instance flip wrong->right -- and it is the instance the mutation was
            # generated *from*, so a prompt that helps broadly but does not fix that
            # particular question was thrown away before it was ever scored.
            # Rejected candidates never enter `self.states`, never get a
            # `_score_row`, and so can never reach the Pareto frontier -- which is
            # precisely the "complementary specialist" the frontier exists to keep
            # alive. `>= 0` filters obvious regressions and leaves the selection to
            # domination pruning, which is what illumination is supposed to do.
            if card.before_after_delta < 0:
                continue
```

**这是一段关于"评估分辨率如何限制搜索"的教科书级说明。** 单样本二元奖励下，要求"必须变好"等于要求"必须恰好修好我出题的那道题"，于是所有互补型专家还没上场就被枪毙。解法是把"过滤明显回归"和"选择更优者"分开交给两个机制。

### 3.7 组内优势：一个默认关闭的 GRPO 片段

`advantage.py` 做的是组内相对优势，组 = **一个 base version + 一个 task cluster**：

```python
    def observe(self, key: str, reward: float) -> Optional[float]:
        """Record a reward and return its advantage, or ``None`` if unknown yet."""
        if key not in self._n and len(self._n) >= self.max_groups:
            # dicts preserve insertion order, so the first key is the oldest
            # group -- one whose base version was superseded long ago.
            oldest = next(iter(self._n))
            for store in (self._n, self._sum, self._sq):
                store.pop(oldest, None)
        self._n[key] = self._n.get(key, 0) + 1
        self._sum[key] = self._sum.get(key, 0.0) + reward
        self._sq[key] = self._sq.get(key, 0.0) + reward * reward
        n = self._n[key]
        if n < self.min_group:
            return None
        mean = self._sum[key] / n
        var = max(0.0, self._sq[key] / n - mean * mean)
        if var <= 1e-12:
            return None                    # zero advantage, the GRPO filter case
        return (reward - mean) / math.sqrt(var)
```

两个 `None` 分支是重点。注释解释了为什么"不知道"不能写成 0：

> **A group smaller than `min_group` gets `None`, not zero.** A z-score over two samples is noise, and zero is a *meaningful* advantage value ("did exactly as well as its peers"), so returning it for "we do not know yet" would put noise into the gate wearing the costume of a measurement.

**"把噪声装成测量的样子送进门里"**——这是 Agent 系统里最常见、也最难发现的错误类型之一。

消费端只有两个包装器（不替换、只包裹内层策略）：`AdvantageAcceptance`（按组内表现平移 Beta 先验）和 `AdvantageConflict`（用优势而非原始分数打破矛盾）。

---

## 四、设计哲学：它遵守了哪些 Harness 原则

### 4.1 极简性：对外只有三个函数

前面已经看到。80 个关键字参数的 `evolve()` 内部有多复杂，但**对外契约只有三个回调**。所有复杂度都藏在引擎内部，而不是泄漏到用户的调用面。这是 Harness 设计的通用原则：**外壳越薄，被包裹的东西越自由**。

### 4.2 可拆卸性：策略可换，仪器不可换

前面 2.3 讲过。补一条设计判据：**审计门不可替换，而它不属于任何 seam**。因为"我的尺子准不准"是关于仪器的问题，而 seam 是关于算法的位置。

### 4.3 模型无关性：算法不得看见沙箱、进程或主机身份

这是整个框架的一条铁律，注释里写得斩钉截铁：

> **The algorithm may not see sandbox, process or host identity.** A policy that decides differently because a candidate came from worker 3 makes the run irreproducible.

**可复现性是自演化的前提**。一旦策略能"看见"哪个 worker 出的、跑在哪台机器上，同一份 seed 就会给出不同结果，那你就永远无法判断"这次变好是因为改动有效，还是因为换了台快机器"。

### 4.4 面向进化：证据的生命周期比 diff 更长

```python
    def settle(self, cards: List[EvidenceCard]) -> None:
        """Keep discarded-diff evidence addressable, under a hard bound.

        This is the structural advantage of artifacts over gradients (design
        doc, section 3.3): **a stale gradient is simply lost, but a stale diff's
        evidence survives.** Nothing in the library consumes the pool by default
        -- treat it as a **diagnostic ring**, not a queue -- but an optional
        consumer (:meth:`set_settled_consumer`) turns the pool into an
        experience-replay buffer for the task sampler.

        It is bounded because it was not, and the unbounded version leaked
        precisely the payloads the trust region exists to reject: a runaway
        reflector's oversized diffs are settled here, and 500 of them retained
        250 MB that no code path could ever read."""
```

**"陈旧的梯度直接丢失，陈旧 diff 的证据却能幸存"**——这是"用产物（artifact）而不是用梯度（gradient）做参数空间"这个选择的真正收益。梯度是一次性的，产物是有身份的。

还有一个刻意的不对称：**被 oracle 否决的卡片不 settle**（它被判了且输了），**CAS 冲突的卡片 settle**（它输的是竞速，没被判决，值得再看一眼）：

```python
                # Not settled, unlike the CAS-conflict path below -- and the
                # asymmetry is deliberate. A CAS-conflicted diff lost a race and
                # was never judged against the new head, so it deserves another
                # look; one rejected here was judged and lost, and its tournament
                # rivals scored below it on the same held-out set. Re-filing them
                # would just buy the same rejection again.
```

**区分"输给了竞速"和"输给了判决"**——这是任何并行系统都需要的判断力。

### 4.5 Bitter Lesson：这个项目写了多少"聪明但终将被淘汰"的代码

诚实地评估，这个项目里**明确标记为"尚未证明有用"的部分不少**：

- `advantage.py` 整包默认关闭，作者自己写明"没有 A/B 的类比只是装饰"
- `fusion` tournament 默认关闭
- `AuditScheduler.collect=False` 默认不消费队列，作者注明"这是合并路径上每次合并决策都白做一遍的功"
- `ResumeQueue` 明确是"只检测不恢复"
- `L1SerialGate` 明确"不在路径上，是为将来的进程池准备的原语"

**但这不是缺点，这是成熟度的标志。** Bitter Lesson 的正确读法不是"少写聪明代码"，而是"**别把还没证明的聪明代码当成已生效的机制**"。这个项目把类比和机制分得很清：

- **机制**（有数据支撑、默认生效）：账本 + CAS + 陈旧度 + held-out 门 + 审计 + L0 + 五缝
- **类比**（明确标注、默认关闭）：GRPO 优势、PPO 自适应 KL、可学习融合锦标赛

README 里那句也很清醒：

> **A research reference implementation, not a production system.** The novelty is a narrow engineering synthesis — concurrent, staleness-bounded, conflict-resolved diff-level merge over a git-backed versioned ledger — and its throughput premise is a testable hypothesis rather than community consensus.

**它把自己的新颖性收窄到一个窄而实的工程综合上，而不是宣称"我们重新发明了自演化"。**

---

## 五、优缺点

### 5.1 左侧：架构简洁性 / 扩展性 / 易用性

**架构简洁性：★★★★☆**
核心概念只有四个：Diff（梯度）、EvidenceCard（梯度元数据）、Ledger（版本账本）、Policies（策略束）。其余 190 个模块是这四个概念的展开。代价是 `evolution.py` 4943 行、`cli.py` 402KB 这种巨兽文件——**概念简洁不等于文件简洁**。

**扩展性：★★★★★**
这是它最强的一项。加新算法 = 写一个策略（或一个 `AggregatorProtocol` 实现）并注册，**不碰主循环**；加新产物类型 = 实现 `Evolvable`；加新宿主 = 写 plugin。24 个算法 port 就是这个扩展性的直接证据。

**易用性：★★★★☆**
`pip install agentdescent` → `agentdescent demo`（离线、10 秒、无需 API key）→ `init` / `plan` / `evolve` / `status` / `apply` 的 Path A 流程。`plan` 会先验算成本、`--probe` 会先发一个最小调用确认 key 能用。`apply` 前自动备份。

扣分项是 `evolve()` 约 80 个关键字参数——虽然新数值项已收进 `budget` / `runtime` / `observability` 三个 typed bag，但历史包袱仍在。

### 5.2 右侧：性能 / 复杂度 / 维护性

**性能：★★★☆☆**
94% 的门控时间在 measure 上，而 measure 是网络往返密集的 held-out 扫描。基线数据：HotpotQA 40 题（12 held-out）单次 `evolve()` 把 held-out exact match 从 **0.167 提到 0.583**；`bench/results/equal-budget-hotpotqa-3seed.json` 里 9 次 rollout 的 serial 臂用了 93 次调用、耗时 2006 秒。**能跑，但贵。** 文档自己说吞吐是"a testable hypothesis rather than community consensus"。

**复杂度：★★★★☆（复杂度高，但复杂度是有组织的）**
190+ 模块、5 个可插拔缝、3 层治理、24 种算法、多运行时（sync / async / pipelined）。但复杂度被**分层收纳**了：算法在 `algorithms/`，策略在 `policies.py` + `defaults.py`，治理在 `governance.py`，账本在 `ledger.py`，审计在 `audit/`。想理解主循环只需要 `evolution.py` 的 `evolve()` + `aggregator.py` 的三个相位。

**维护性：★★★★☆**
亮点是注释质量：几乎每个非显然的决策都写了"为什么这样，而不是那样"，甚至记着 issue 号（#265、#807、#840、#1150…）。扣分项是**文档与代码的一致性风险**——README 说"四个缝"，代码里是五个（`screen` 后加）；README 说"五阶段"，架构文档画的是 7 步，代码是 3 相。这种漂移在快速迭代的研究项目里几乎无法避免，但会误导读者。

---

## 六、横向对比：同一个想法，三种做法

### 6.1 vs AFlow（把代码当 prompt 的 MCTS）

AFlow 的核心洞见是：**把工作流（workflow）表示成一组代码节点，用 MCTS 搜索**。它的节点表示是"一小段 Python"，边是"数据流连接"，评估靠执行整个流。

AgentDescent 的做法完全不同：

| 维度 | AFlow | AgentDescent |
|---|---|---|
| 参数空间 | 一段 Python 代码 | 一整个产物（prompt / skill 目录 / agent 目录 / 插件） |
| 变更表示 | 节点级代码替换 | **结构化 `Diff`（key→value 的 ops）** |
| 历史 | MCTS 树在内存里 | **git 账本 + 版本向量**，可回滚、可跨进程、可跨 run |
| 并行 | MCTS 天然是串行选点 | N worker 并行提案，单线程聚合 |
| 演化对象 | 只有工作流 | 工作流 + prompt + skill + agent 目录 + 宿主插件 |

**为什么这样做**：AFlow 的目标是"搜索一个好工作流"，工作流是一个有明确拓扑的小图，可以整个丢掉重来。AgentDescent 的目标是"持续改进一个正在线上跑的东西"，所以它需要**版本化**（因为线上有旧版本要对比）、**结构化 diff**（因为 prompt 的修改是行级的、要能被信任域度量）、**可回滚**（因为一次错误合并会污染线上提示词）。

**一句话**：AFlow 是**搜索**，AgentDescent 是**在线优化**。

### 6.2 vs DGM（Darwin Gödel Machine）

DGM 的贡献是**档案（archive）**：不只保留最优解，而是保留所有"踏脚石"，然后用 `sigmoid(score) × 1/(1+被选次数)` 采样父代，避免过早收敛。

AgentDescent 把 DGM 收编为一个算法，并且**只复用它的选择规则**：

```python
        rows = [Candidate(artifact_id=self.aid, version=i,
                          score=a.score, selected=a.children)
                for i, a in enumerate(self.ctx.archive)]
        ctx = SelectionContext(head=rows[self.ctx.head_index],
                               candidates=tuple(rows), n_workers=1)
        self.ctx.head_index = self.selection.select(ctx, 1)[0].version
```

关键细节：**只有真正进入档案的子代才计数**。

```python
        # Count only children that entered the archive (paper's 1/(1+children)),
        # not skipped attempts (#844).
        if admitted:
            parent.children += admitted
```

这是对论文公式的一处**语义澄清**：被跳过的提案不算"这个父代已经被探索过"。

**为什么 AgentDescent 值得做这个收编**：DGM 的档案活在内存里，进程一死就没了。AgentDescent 的档案活在 git 账本里，而且 DGM 的能力列表（`state["capabilities"]`）作为 diff 的 ops 被结构化保存，可以被合并、被消解矛盾、被 CAS 保护。**同一个想法，一个在内存里是研究玩具，一个在账本里是可运营的组件。**

### 6.3 vs 手工 prompt 工程（以及 Claude Code Skills 生态）

对手不是项目，是**现状**。手工调 prompt 的三个致命缺陷，自演化框架逐个补上：

| 手工做法的缺陷 | AgentDescent 的机制 |
|---|---|
| 评测集被看过 → 自我欺骗 | `held_out` / `test` 分区；test 集**只在结束时测一次**，不进任何决策 |
| 只看得见总分 | `before_after_delta` 局部差 + held-out 全局差 + 组内 advantage |
| 改坏了不知道 | git 账本 + 任意版本回滚 + `stable` 分支 |
| 一次好改动掩盖一次坏改动 | CAS + 双分支 + 档案（踏脚石不丢） |
| 提示词里混进了答案 | `protected` 泄漏筛查，**测量之前**拦截 |
| 没人知道改动是谁提的 | `EvidenceCard.author` / `proposal_id` / `trace_ids` |

### 6.4 三者的共同点与分歧点

**共同点**：三者都把"改进"当作**搜索**而非**创作**，都需要一个评分器，都需要一个可回溯的历史。

**分歧点**在"参数空间是什么"：

- AFlow：参数是**拓扑**（节点怎么连）→ 适合一次性搜工作流
- DGM：参数是**能力集合**（一个字符串集合）→ 适合开放式加能力
- AgentDescent：参数是**任意产物**（结构化 diff 可表达的任何东西）→ 适合持续运营

**AgentDescent 的赌注是"参数空间应该由宿主来定义，而不是由优化器来定义"。** 它的 `Evolvable` 抽象只有三个方法（render / apply / score），任何东西只要能渲染成 prompt、能被 diff、能被评分，就能进这个循环。这与 Harness 的一贯主张一致：**Harness 提供外壳与判定标准，具体的"它是什么"交给被包裹的东西。**

---

## 七、从零搭建启示：我的 MVP 会是什么

如果你想复刻这条路，最小可行实现是什么？我按"必须 / 建议 / 可省"三档列。

### 7.1 必须有的四件

**① 一个带版本的产物存储（哪怕是 JSON + 递增版本号）**

最小形态：`artifact_id → {version, state}` 的字典，加上一个单调递增的版本号。**但必须支持回滚到任意版本**——这是与"手工调 prompt"最本质的区别。如果你的存储不能回滚，那一旦一次演化改坏了，你只能靠人肉记忆把它改回去，这个循环就不敢开。

git 是最省事的选择，AgentDescent 选它是对的。

**② 一个结构化的变更表示**

不要用"整个新 prompt"。用 `{key: value}` 形式的 ops，因为：
- 你需要度量变更规模（信任域）
- 你需要消解矛盾（同键不同值）
- 你需要融合互补改动（并集）
- 你需要去重（内容寻址）

**③ 一条不被污染的评测路径**

这是**整个系统唯一不可省略的东西**。三档划分：

```
tasks ──┬── train ──► 用它提改动（worker 的 rollout）
        │
        ├── select（held_out）──► 只用于门控与报告
        │
        └── test ──────────────► 只在结束时测一次，不进任何决策
```

**并且必须显式区分"选择集"和"报告集"。** AgentDescent 默认 `test_frac=0.0`，也就是说默认情况下 **held-out 同时是选择集和报告集，`final_reward` 是乐观估计**。源码自己写了警告：

> 3 个任务时一次二元 rollout 就能把报告的 reward 移动 0.33，1 个时就是 0.0 或 1.0，别无其他。

**如果你要一个无偏的泛化估计，就必须显式开 `test_frac`。** 这一条我要单独强调，因为它是最容易被忽略、也最容易让整份报告失去意义的细节。

**④ 一个决定"留不留"的门**

最小形态是 Beta 后验或符号检验。AgentDescent 的默认是 `P(Δ>0) > 1−δ`，δ 随版本退火（`anneal_half_life=64`，阈值 0.505 → 0.750 → 0.875 → 0.99 地板）。**退火的意义**：早期允许更多探索（门槛低），后期要求更确凿的证据（门槛高）。

### 7.2 建议有的三件

**⑤ 证据卡（EvidenceCard）**——至少记三样：变更、基线版本、局部前后差。没有它，你无法在多 worker 并行时判断"这个提案是在哪一版上提的"。

**⑥ 一个显式的信任域**——限制单次变更的规模。AgentDescent 用 `Diff.size()`（改动 key 数量）作为粗略代理。它还支持**自适应信任域**：被拒太多就收紧、被信任域自己拒太多就放宽，并且区分"被门拒绝"和"被大小限制拒绝"：

```python
        if reversals:
            factor = self.tighten
        elif rate >= self.accept_rate_to_widen:
            factor = self.widen
        elif oversized_rate >= self.accept_rate_to_widen:
            # The trust region itself rejected these diffs. Widening is the
            # fix; leaving the cap unchanged keeps refusing the same sizes.
            factor = self.widen
        else:
            # Merges are being refused by the *gate*, not by size. Widening would
            # buy bigger proposals for a gate that is already saying no, and
            # tightening would blame the region for something it did not do.
            return self.current
```

**这段的判断力值得学**：区分"门不想要"和"尺寸不合法"，两种情况该做完全不同的事。

**⑦ 治理分层（至少 L0）**——把你绝对不允许自动修改的东西列出来。哪怕只有一条 `oracle` 或 `eval_prompt`。

### 7.3 可以先省的

- **组内优势（advantage）**：默认关闭，且作者承认没有 A/B。**先别做。**
- **融合锦标赛**：默认关闭，且有可恢复的替代路径。**先做简单并集。**
- **MCTS / UCT / Thompson 采样那一整套 selection**：先用一个最简单的 head 策略。
- **多活头 `head/N`**：单分支足够起步。
- **异步运行时**：同步路径更简单，而且**注意一个坑**——同步路径下 `refresh_interval=1`，陈旧度 η **按构造为 0**，staleness 策略在同步路径上改不了任何决策。文档原话：

> Staleness is a property of the *runtime*, not of the algorithm.

也就是说，**陈旧度处理只有在你把 worker 快照"冻结一段时间"（异步/流水线）时才有意义**。如果你只做同步循环，这一整块可以先不写。

### 7.4 踩坑预警（真实事故，不是假想）

**① 阈值重复定义。** 治理层在 0.30 划 L1/L2，聚合器在 0.5 划，于是 0.4 的产物在两处被当成两类东西。**修法：让所有地方调用同一个 `classify()`。**

**② 把"不知道"写成 0。** `advantage` 的组太小或方差为零时必须返回 `None`。**把噪声装成测量的样子送进门里**，是 Agent 系统里最难发现的错误类型。

**③ 让修正可以双向失败。** 审计修正必须单向：只会让你更保守。**"修正的失败模式是不提交"，而不是"错误提交"。**

**④ 用位置切分评测集。** AgentDescent 默认**不 shuffle**，因为它承诺"引擎的 held-out 切分正好是这个 Dataset 的 val"。如果你的输入按类别/难度排序，尾部就是不同分布，所有门控都在测一个偏斜的子集。**要么按 seed 打散，要么保证输入顺序的语义。**

**⑤ 让算法看见主机身份。** "算法不得看见沙箱、进程或主机身份"——一旦策略能区分提案来自哪个 worker，run 就不可复现。

**⑥ 把审计做成可替换的缝。** 它不是缝，它是地板。

**⑦ 忽略跨进程丢失更新。** CAS 看不见"两个进程都读到了同一个 head 且都读对了"这种丢失更新。需要进程间锁把 read-check-write-commit 变成原子段。

**⑧ 忘了 settle 池要有界。** AgentDescent 曾经因为没有界，500 个超大 diff 占了 250 MB——**泄漏的恰好是信任域本该拦掉的东西**。

**⑨ 归档时忘记按配置指纹隔离域。** `seed_from_archive` 要求 `config_fingerprint` 匹配才让新 run 采纳旧种子，而且种子**必须不劣于空种子**才安装：

```python
    accepted = bool(seeded_score + min_reward >= empty_score)
```

**一个在别的数据集上学到的技能，恰恰是那种"帮不上忙还拖累冷启动"的种子**——所以这个门要**把拒绝也计数**，而不是把退化装上去。

---

## 八、总结与行动建议

### 8.1 这个项目最硬的三条结论

**第一：自演化的核心不是"会自我改进"，而是"改进了也不许自己说了算"。**
整个框架的重心不在提案端（那部分交给模型），而在**提案之外的三道锁**：held-out 门（选优）、审计门（尺子准不准）、L0 冻结（有些东西不许改）。**这三条锁是机制，其余都是策略。**

**第二：可信度是结构性的，不是可估计的。**
"这个产物是判分器"这件事，没有任何 blast_radius、没有任何统计量能告诉你。它必须被**声明**。同理，"审计修正只能让系统更保守"也是结构性的，不是调参调出来的。**能被估计的只有噪声和偏差，能被声明的只有身份。**

**第三：证据的生命周期比变更更长。**
陈旧的梯度直接丢失，陈旧 diff 的证据却能幸存；被判决失败的卡片不回收，被竞速挤掉的卡片要回收。**用产物而不是用梯度当参数空间，买到的就是这个可回收性。**

### 8.2 行动建议

**如果你现在就想上手：**

1. **先跑 `agentdescent demo`**——离线、10 秒、无需 API key，你会看到 `held-out reward: 0.000 -> 1.000` 和一句 `what it learned: rules.md -> 'COLUMN: amount'`。这是理解这个框架最省时的 60 秒。
2. **然后跑 `agentdescent plan spec.json --probe`**——看它怎么算成本、怎么在花钱前拒绝一个跑不通的 key。**"先验算、再试跑、后写入"这个顺序本身就值得抄。**
3. **拿你自己的 20-50 道真实任务做一次最小实验**：三函数契约 + 一个 held-out 门 + git 账本。**不要一上来就上 24 种算法。** 先让一轮 loop 跑通，看到 `+committed/-rejected` 的真实数字，再考虑加策略。

**如果你在设计自己的 Harness：**

4. **抄它的 `Diff` / `EvidenceCard` 抽象**，这是这套方法论里最可移植的两块。哪怕你只做手工 prompt 优化，只要每次改动都记下"改了什么、在哪一版上改的、本地前后差多少"，三个月后你就有了做批量分析的数据基础。
5. **抄它的 `held_out` / `test` 三分法**，并且**显式在报告里写明"这个 reward 是选择集还是报告集"**。AgentDescent 甚至专门做了一个 `reward_set_line()` 来打印这句话——因为不写出来，读的人一定会默认它是泛化估计。
6. **抄它的"审计不可替换"原则**：在你的 Harness 里，明确列出"这些是我的仪器，不许被优化器碰"，并且在代码里硬拦（不是靠约定）。
7. **抄它的"an analogy without an A/B is decoration"**：任何你从论文里搬来的机制（GRPO、PPO、UCT），**先当诊断信号记录，不要直接上生产线**。等你在自己的数据上跑出 A/B，再决定它是不是机制。

### 8.3 一句话收尾

> **参数可以是 Agent，梯度可以是 diff，优化器可以是一个 git 仓库——但「谁来判定这次改进是真的」这件事，必须由一个 Agent 碰不到的层来回答。**
>
> AgentDescent 把这句话写成了代码：`FROZEN_IDS = {"oracle", "audit_budget", "merge_permissions", "safety_constraints"}`。
>
> 这四行，比它 190 个模块加起来更值得抄。

---

## 附录：项目速查

| 项目 | 数据 |
|---|---|
| 名称 | AgentDescent（Gradient descent, but the parameters are agents） |
| 地址 | <https://github.com/ThinkFlowLab/agentdescent> |
| Stars / Forks | 217 / 33 |
| 许可 / 语言 | MIT / Python 3.9+（`[mcp]` 附加件需 3.10+） |
| 建仓 / 最近推送 | 2026-07-24 / 2026-12-17 |
| 规模 | 190+ 个 Python 模块（`evolution.py` 4943 行 / `aggregator.py` 1864 行 / `cli.py` 402KB）+ 24 篇 `docs/algo-*.md` |
| 核心机制 | `evolve()` 三函数契约 + `Diff`/`EvidenceCard` + git-backed `Ledger`（CAS + 版本向量） |
| 策略注入点 | 5 个 merge 侧（conflict / fusion / acceptance / promotion / screen）+ selection / staleness / proposal / task_sampler |
| 治理分层 | L2_FAST（blast_radius ≤ 0.30）/ L1_SLOW / L0_FROZEN（4 个硬编码 id） |
| 算法目录 | 24 个（ace / adas / aflow / agent0 / dgm / era / evoskill / genesis / gepa / godel-agent / gskill / openevolve / promptbreeder / r-zero / reflexion / rrsi / self-refine / sica / skillopt / skillweaver / textgrad / voyager / absolute-zero / dynamic-cheatsheet） |
| 选择策略 | SingleHead（默认）/ Beam / ParetoFrontier / Archive / FlatPuct / MCTS / CostEfficient / CladeThompson |
| 基准数据 | `bench/results/*.json`（HotpotQA 3-seed 等原始测量）；HotpotQA 40 题单次 run：held-out EM 0.167 → 0.583 |
| 特色能力 | 审计折减（`kappa = n_eff/n`，修正单向保守）、Goodhart 三信号检测（inflation / rank correlation / shortcut rate）、Shapley 与 LOO 编辑归因、跨 run 归档 + config 指纹隔离、轨迹 settle 诊断环 |
| 已知边界 | 自述为"research reference implementation, not a production system"；吞吐是待验证假设；`advantage`/`fusion tournament`/`AuditScheduler.collect`/`ResumeQueue` 默认关闭或未接路径；held-out 默认兼作报告集（乐观偏差），需显式 `test_frac` 才有无偏估计 |
| 系列位置 | Harness Engineering 实战 · L5 自演化层，本系列首次覆盖 Self-Evolution 侧 |
