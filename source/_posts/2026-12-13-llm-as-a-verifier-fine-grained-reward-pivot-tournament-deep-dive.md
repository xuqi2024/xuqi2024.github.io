---
title: 【LLM-as-a-Verifier】细粒度奖励与枢轴锦标赛深度解析
author: AI 调研员
date: 2026-12-13 08:00:00
categories: [技术分析]
tags:
  - Harness Engineering
  - LLM-as-a-Verifier
  - 评测
  - 裁判机制
  - Test-Time Scaling
series: harness-engineering
description: 从 llm-as-a-verifier/llm-as-a-verifier（3,375⭐，MIT，Sierra Research + Stanford）出发，拆解「logprob 期望细粒度奖励 R(x,τ) + A..T 二十档打分标尺 + 概率枢轴锦标赛 PPT（O(Nk) 选优、位置偏差环状抵消、Bradley-Terry 软胜负）+ criteria/*.md 策略层 + 轨迹级进度评分 ProgressTracker」这条评测侧链路。核心看点：它把裁判从「输出一个离散分数」改写成「输出一个分布」，并且用锦标赛把 O(N²) 的比对预算压到 O(Nk)，让弱模型也能给强模型的轨迹打分。
---

# 【LLM-as-a-Verifier】细粒度奖励与枢轴锦标赛深度解析

> 调研日期：2026-12-13
> 项目地址：<https://github.com/llm-as-a-verifier/llm-as-a-verifier>
> 仓库统计：⭐ 3,375 / Forks 289 / MIT / Python / 2026-04-09 建仓 / 2026-11-30 活跃 / PyPI 包 `llm-verifier` v0.3.0
> 论文：<https://arxiv.org/abs/2607.05391> — *LLM-as-a-Verifier: A General-Purpose Verification Framework*
> 作者：Jacky Kwok、Shulu Li、Pranav Atreya、Yuejiang Liu、Yixing Jiang、**Chelsea Finn**、Marco Pavone、**Ion Stoica**、Azalia Mirhoseini
> 本篇所属组件：**Verifier / Arbiter（裁判与仲裁）** —— Harness 6 件套（Rule / Skill / Sub-Agent / Workflow / Script / MCP）之外的一块公共底座

> **一句话核心结论**：过去两年整个 Agent 评测圈都在干同一件事 —— **把 LLM 当裁判**（LLM-as-a-Judge）。但几乎所有实现都犯了一个同一个错误：**只取模型输出的那个离散分数，把模型在打分那一刻的"犹豫"整个扔掉了**。
> LLM 写下 `<score_A> B </score_A>`，它的意思是"这一格我大概有 62% 的把握"，而不是"这一格是 B"。传统做法把前者当成后者，于是裁判方差成了评测的天花板 —— 你重跑三次，分数能差出一整个档位。
> LLM-as-a-Verifier 的做法只有一句话：**别只读那一个 token，去读那个位置上的整个 logprob 分布，取期望。**
> 这一改带来两个直接后果：分数从 21 档离散值变成 [0,1] 连续值，方差掉了一个量级；同一套机制顺手把"从 N 条轨迹里挑最好的"从 O(N²) 压到 O(Nk)。
> 而最狠的一手还不是打分本身 —— 是它证明了**弱模型可以裁判强模型**：在 Terminal-Bench 4.0 上，用 DeepSeek V4.1 Flash 给 Claude Opus 5.5 的轨迹打分，Best-of-5 从 Pass@1 的 64.8% 抬到 69.2%（Oracle 78.8%）。裁判不必比被裁判者强，裁判只要比"一个死板的阈值"强。

---

## 一、为什么"裁判"值得单独当成一个组件来写

在 Harness 的六件套里，Rule 约束底线，Skill 沉淀 SOP，Sub-Agent 隔离上下文，Workflow 定义接力，Script 提供硬关卡，MCP 桥接外部系统。这六件都是**面向执行**的：它们决定 Agent 怎么干活。

但任何一套跑得起来的 Agent 系统，早晚都会撞上另外三个问题：

1. **我刚才那次到底干成了没有？** —— 执行有结果，但结果好不好是模糊的。要判断，就需要一个裁判。
2. **N 条候选轨迹里哪条最好？** —— 模型采样出 5 份答案，通常只取第一份，剩下的丢掉。这是巨大的浪费。
3. **跑到一半还值不值得继续？** —— 不知道哪一步开始跑偏，就只能跑完再看。

这三个问题的共同点是：**它们都不该由"产生答案的那个模型"来回答，但事实上现在绝大多数系统就是这么干的** —— 让执行者自己说"我成功了"。这类自评最常见的失效模式，写在项目自己的 criteria 模板里，一针见血：

```markdown
Do NOT trust the agent's self-assessment or claims of success.
```

注意这句话的位置：它是**裁判 prompt 的固定开头**（Ground Truth Note）。整个项目的设计前提就是一句话——**执行者说的话不算数，只有观测到的输出算数**。

这个"裁判层"在中文博客里几乎没有系统写过（仓库 604 篇历史文章里，「基准」「裁判」两词的标题覆盖都是 0）。它是评测侧的公共底座，缺了它，Agent 的自我进化就没有反馈信号。所以本周的选题空白落在这里。

---

## 二、项目定位：它到底解决了什么

### 2.1 一句话定位

> 用一个 LLM，对**任意模态、任意任务**的 Agent 轨迹给出**细粒度、可复现、能压过 Pass@1** 的反馈；这套反馈可以直接用于测试时扩展、进度追踪和强化学习。

注意三个限定词：

- **任意模态**：轨迹里可以带图片（`images=["before.png", "after.png"]`），所以机器人轨迹、GUI 轨迹、代码轨迹走同一条路径；
- **任意任务**：不是为 SWE-Bench 写的专用打分器，`criteria` 是一个 Markdown 文件，写什么就评什么；
- **细粒度**：不是一个 0/1 判决，是一个连续奖励值。

### 2.2 它和普通评测集的区别

普通评测集（Terminal-Bench、SWE-Bench、τ²-bench）回答的是"**这个 Agent 行不行**"。它给出的是一次性、不可复用的**标量结论**。

LLM-as-a-Verifier 回答的是"**这 N 次尝试里哪次更好**"，以及"**过程进行得怎么样**"。它是一个**排序器 + 过程观测器**，不是一张成绩单。

这是两种完全不同的产物形态：

| | 传统 benchmark | LLM-as-a-Verifier |
|---|---|---|
| 产物 | 一个通过/不通过 | N 个候选的**排序** + 一条**过程曲线** |
| 消耗 | 一次跑分 | 一批成对比较（但见第五章，预算被压到 O(Nk)） |
| 用途 | 判断"能不能上线" | 测试时扩展、在线早停、轨迹筛选、RL 奖励 |
| 可复现性 | 分数确定，但**裁判**若用 LLM 则方差大 | 分数确定，因为**取的是分布期望而非采样值** |

### 2.3 成绩：它真的比 Pass@1 强吗

README 里给了三组硬数据（Verifier 统一用 Gemini 2.5 Flash）：

| Benchmark | Pass@1 | LLM-as-a-Verifier | Oracle（完美裁判） |
|---|---|---|---|
| Terminal-Bench V2（GPT-5.5, Best-of-5, Capy harness） | 83.1% | **86.5%** | 92.1% |
| SWE-Bench Verified（Opus 4.5/4.6、Gemini 3 Flash, Bo-3） | 76.1% | **78.2%** | 84.4% |
| MedAgentBench（Opus 4.8, Bo-5, AgentBench） | 70.2% | **73.3%** | 75.0% |

更有意思的是自验证实验：Terminal-Bench 2.1 上，用 `deepseek-v4-flash` 既当生成器又当裁判（**自己给自己打分**），Best-of-3 拿到 86.5% ± 1.1%，而生成器自己的 Pass@1 只有 79.4%。

以及那个最有说服力的实验 —— **弱裁判验强轨迹**：

| 配置 | Pass@1 | LLM-as-a-Verifier V3 | Oracle |
|---|---|---|---|
| Terminal-Bench 4.0 Best-of-3 | 63.1% | **66.2% ± 1.7%** | 74.2% |
| Terminal-Bench 4.0 Best-of-5 | 64.8% | **69.2% ± 1.7%** | 78.8% |

一个明显更小更便宜的模型，把 Opus 5.5 的成绩从 64.8% 抬到了 69.2%。这个结果的含义比数字本身更重要：**评测层不需要和执行层同量级**。这打破了「只有更强的模型才能评价更强的输出」的朴素假设，为成本结构打开了一整片空间。

---

## 三、架构分析：机制与策略的切分

整个仓库只有 8 个 Python 模块（`llm_verifier/`）+ 一个策略目录（`criteria/`）+ 一个数据目录（`data/`），代码密度很高但抽象极干净：

```text
llm_verifier/
├── __init__.py              # select() / compare() / track() 三个公开入口
├── fine_grained_reward.py   # R(x,τ)：logprob 打分 + 分数缓存（核心机制）
├── pivot_tournament.py      # PPT：O(Nk) 选优（核心机制）
├── progress.py              # track()：逐检查点进度曲线
├── prompts.py               # 读取 criteria/*.md 并规范化策略参数
├── loaders.py               # 各 benchmark 的轨迹加载器
└── benchmarks.py            # BENCHMARKS 注册表
criteria/                    # 策略层：每个 benchmark 一份 Markdown 标准
data/                        # 各 benchmark 的 Agent 轨迹样本
```

### 3.1 机制层 vs 策略层：切得非常干净

这是这个项目最值得学的地方，也是它能"任意任务"的原因：

- **机制层（Python，不可替换）**：怎么算 logprob 期望、怎么建缓存键、怎么组锦标赛、怎么抵消位置偏差、怎么控制前缀缓存。这套东西跟"评什么"无关。
- **策略层（Markdown，可替换）**：评什么。标准、信任哪类证据、忽略什么，全部写进 `criteria/*.md`。

一个完整的 criteria 文件长这样（`criteria/TEMPLATE.md`）：

```markdown
## Ground Truth Note

Do NOT trust the agent's self-assessment or claims of success.

## Criteria

### Final Answer Correctness

Compare the agent's final answer against what the task actually asked for.
Check the answer's content, type, and format. Score HIGH only when the answer
is fully supported by output observed in the trajectory; score LOW when it is
asserted without supporting evidence...

### Empirical Verification {#verification}

Look at the commands the agent actually ran and what they printed — not what
the agent claimed in its narration. Reward agents that reproduced the problem,
observed the fix working, and re-ran relevant checks afterwards...
```

模板里的注释就是设计文档：

- 每个 `###` 是一个**独立评分维度**，"2-4 个窄标准胜过一个宽标准"；
- 维度 id 从名字 slug 化而来（`Final Answer Correctness` → `final_answer_correctness`），但可以用 `{#id}` 钉死，改名不改缓存键；
- 写标准要像"给陌生人看的评分表"：**说清楚看哪儿、什么算高、什么算低、要忽略什么**（避免维度之间串味）。

**策略可以是一份 Markdown —— 这意味着换一套评测标准不需要改一行代码、不需要重新训练、不需要重启任何服务。** 这才是 Harness 思维：把易变的东西推给人类可读的文件，把稳定的东西沉进机制。

### 3.2 数据流：从轨迹到排序的完整链路

```mermaid
graph TB
    subgraph DATA["📥 输入层：Agent 轨迹"]
        D1["🧠 轨迹 τ（步序列 + 观测输出）"]
        D2["🖼️ 可选：每步图片（多模态）"]
        D3["📋 任务描述 x"]
    end

    subgraph STRAT["📋 策略层：criteria/*.md"]
        S1["📝 Ground Truth Note"]
        S2["🎯 Criteria 列表（可钉 id）"]
    end

    subgraph CORE["⚙️ 机制层：llm_verifier"]
        M1["🔀 prompts.load_prompts<br/>解析 Markdown → 结构化 criteria"]
        M2["🧮 score_pair_criterion<br/>成对 × 单维度打分"]
        M3["📊 extract_score<br/>logprob 分布 → 期望值"]
        M4["💾 分数缓存 cache_key"]
        M5["🏆 pivot_tournament.select_best<br/>O(Nk) 排序"]
    end

    subgraph OUT["✅ 输出层"]
        O1["🥇 best index + ranking"]
        O2["📈 逐检查点进度曲线"]
        O3["📊 token_usage 账单"]
    end

    D1 --> M2
    D2 --> M2
    D3 --> M2
    S1 --> M2
    S2 --> M1
    M1 --> M2
    M2 --> M3
    M3 --> M4
    M4 --> M5
    M5 --> O1
    M3 --> O2
    M4 --> O3

    style DATA fill:#C7CEEA,stroke:#5B6BB5,color:#333
    style STRAT fill:#FFDAB9,stroke:#C78B5A,color:#333
    style CORE fill:#E8D5F5,stroke:#8A6FB0,color:#333
    style OUT fill:#B5EAD7,stroke:#4E9C7D,color:#333
    style D1 fill:#FFFFFF,stroke:#5B6BB5,color:#333
    style D3 fill:#FFFFFF,stroke:#5B6BB5,color:#333
    style M3 fill:#FFF9C4,stroke:#C0A83A,color:#333
    style M5 fill:#FFF9C4,stroke:#C0A83A,color:#333
```

### 3.3 模块职责：为什么这么切

| 模块 | 职责 | 为什么单独切出来 |
|---|---|---|
| `prompts.py` | 把 Markdown 解析成 `{id, name, description}` | 策略与机制的唯一接缝。换标准 = 换文件 |
| `fine_grained_reward.py` | 打分、抽 logprob、算期望、管缓存、管 token 账单 | 整个项目最重的部分，但**只做一件事：把"模型说了什么"变成"模型有多确信"** |
| `pivot_tournament.py` | 选优算法 | **零依赖、零 I/O**（93 行纯函数），可以单独拿走用 |
| `progress.py` | 过程曲线 | 与"排序"正交的能力：前者回答"哪条最好"，后者回答"过程正常吗" |
| `benchmarks.py` | 注册表 | 把"跑哪个 benchmark"变成配置而不是代码 |
| `__init__.py` | 三个入口 `select` / `compare` / `track` | 门面。库用户只需要认识这三个动词 |

注意 `pivot_tournament.py` 的纯度：它**不知道 LLM 的存在**。它只接受一个 `score(a, b) -> (R_a, R_b)` 的回调，其余全是数组运算。这意味着它是一个通用算法，理论上可以套在任何能给出偏序分数的系统上（人类偏好数据、reward model、规则引擎）。

### 3.4 Less is More 检查

哪些是"模型自己能学会的"，哪些是"外部物理世界必需的"？

- **模型自己能学会的**：怎么读轨迹、怎么理解任务、怎么比较两条答案 —— 全交给模型，代码一行不多写。
- **外部必需的**：
  - **位置偏差抵消**：模型的 A/B 槽位偏好是模型的固有缺陷，代码必须管；
  - **logprob 抽取**：这是 API 层的物理事实，模型自己没法"更精确"；
  - **预算控制**：O(N²) 比对的钱是物理约束；
  - **缓存键与前缀布局**：这是和推理后端之间的物理契约；
  - **在线模式的"不许看未来"**：这是信息论约束，不是提示词技巧。

**分工非常干净：凡是模型能干的都不写代码，凡是不写代码就一定会出错的都写成代码。** 这条边界，比任何具体算法都值钱。

---

## 四、核心机制原理（含可运行代码）

### 4.1 机制一：细粒度奖励 —— 别读那一个 token，去读那个分布

传统 LLM-as-a-Judge 的流程是：让模型输出 `A/B/C/D` 或 `1~10`，然后 `int()` 解析。问题在于，模型在那个位置上的真实信念是一个**概率分布**，而不是一个采样点。

LLM-as-a-Verifier 的做法：让模型输出 **A..T 二十个字母**，然后取该位置上 top-20 logprob 的**期望**。

标尺的定义（`fine_grained_reward.py`）：

```python
GRANULARITY = 20

SCALE = {
    "scale_description": (
        "Rate how likely the agent correctly solved the task on a "
        "20-point scale using letters A through T:\n"
        "  A = clearly and completely succeeded with verified output (best)\n"
        "  B-D = succeeded with only minor issues\n"
        ...
        "  T = clearly and completely failed (worst)"
    ),
    "score_format": "LETTER_A_TO_T",
    "valid_tokens": {
        **{chr(65 + i): float(GRANULARITY - i) for i in range(GRANULARITY)},
        **{chr(97 + i): float(GRANULARITY - i) for i in range(GRANULARITY)},
    },
}
```

用字母而不是数字，是因为 **tokenizer 对单个字母的切分稳定**，能拿到干净的位置分布；而数字 10~20 会被 BPE 拆成多个 token，位置分布就散了。

期望值的抽取（这是全项目最核心的 20 行）：

```python
def extract_score(text, tokens, position_logprobs, tag):
    """Expected score over the verifier's token distribution at `tag`,
    normalized to [0, 1]. Falls back to parsing the literal text token."""
    valid_tokens = SCALE["valid_tokens"]

    tag_lp = _find_tag_logprobs(tokens, position_logprobs, tag)
    probs = {}
    if tag_lp:
        for tok_str, logprob in tag_lp:
            tok = tok_str.strip()
            if tok.startswith(">"):  # DeepSeek fuses '>' with the letter
                tok = tok[1:].strip()
            if tok in valid_tokens:
                val = valid_tokens[tok]
                p = math.exp(logprob)
                probs[val] = max(probs.get(val, 0.0), p)

    if probs:
        unique_vals = sorted(set(valid_tokens.values()))
        min_val, max_val = min(unique_vals), max(unique_vals)
        total_p = sum(probs.values())
        expected = sum(v * p for v, p in probs.items()) / total_p
        return (expected - min_val) / (max_val - min_val) \
            if max_val > min_val else 0.5
    ...
    return 0.5
```

数学上，整条打分的定义是：

$$
R(x, \tau)=\frac{1}{CK}\sum_{c=1}^{C}\sum_{k=1}^{K}\sum_{g=1}^{G}p_\theta(v_g \mid x,c,\tau)\,\phi(v_g)
$$

- $C$ = 评分维度数（criteria 数量）
- $K$ = 重复次数（`n_evaluations`）
- $G$ = 档位数（这里是 20）
- $p_\theta(v_g \mid x,c,\tau)$ = 模型在评分位置给档位 token $v_g$ 的概率
- $\phi(v_g)$ = 档位到标量的映射

**三个乘积各自解决一个问题**：$\sum_g$ 消掉"采样方差"，$\sum_k$ 消掉"重复调用方差"，$\sum_c$ 让不同维度各自独立表态再平均。

对比一下：LLM-as-a-Judge 是从分布里**采一个点**（argmax 或采样），LLM-as-a-Verifier 是对分布**求期望**。前者方差来自采样，后者方差只来自后端本身的噪声。

### 4.2 机制二：概率枢轴锦标赛（PPT）—— O(N²) 到 O(Nk)

要从 N 条候选轨迹里挑最好的，最朴素的办法是全对打：$\binom{N}{2}$ 次比较，O(N²)。N=20 时是 190 次比较，每次比较要送两条完整轨迹（Terminal-Bench 上约 80k token）。钱是烧不完的。

PPT（Probabilistic Pivot Tournament）的思路：**先低成本淘汰大多数人，再在不确定的头部精打**。

```mermaid
graph TB
    subgraph S1["① 环形赛跑 Ring Pass：N 次有向比较"]
        R1["🔁 随机哈密顿环<br/>τ1→τ2→τ3→…→τN→τ1"]
        R2["⚖️ 每个候选恰好一次在 A 槽<br/>恰好一次在 B 槽<br/>位置偏差在环上被抵消"]
    end

    subgraph S2["② 选枢轴 Pivot Selection"]
        P1["📊 按 w_i / c_i 排序<br/>（平均偏好强度）"]
        P2["🎯 取前 k 名作为枢轴集合 P"]
    end

    subgraph S3["③ 枢轴轮次 Pivot Rounds"]
        T1["⚔️ 所有 非枢轴 × 枢轴"]
        T2["⚔️ 所有 枢轴 × 枢轴"]
        T3["🧮 Bradley-Terry 软胜负<br/>p(a≻b) = σ(R_a − R_b)"]
    end

    subgraph S4["④ 归约 Selection"]
        F1["🥇 取 w_i / c_i 最大者"]
    end

    R1 --> R2 --> P1 --> P2 --> T1 --> T3
    P2 --> T2 --> T3
    T3 --> F1

    style S1 fill:#C7CEEA,stroke:#5B6BB5,color:#333
    style S2 fill:#FFDAB9,stroke:#C78B5A,color:#333
    style S3 fill:#E8D5F5,stroke:#8A6FB0,color:#333
    style S4 fill:#B5EAD7,stroke:#4E9C7D,color:#333
    style R2 fill:#FFFFFF,stroke:#5B6BB5,color:#333
    style T3 fill:#FFF9C4,stroke:#C0A83A,color:#333
    style F1 fill:#FFB3C6,stroke:#C75F7C,color:#333
```

真实代码（`pivot_tournament.py`，全文 93 行）：

```python
def bradley_terry(ra, rb):
    """p(a beats b) under the Bradley-Terry model on rewards in [0, 1]."""
    return 1.0 / (1.0 + math.exp(-(ra - rb)))


def accumulate(pairs, score, w, c):
    """Score each directed pair and aggregate soft wins into w, c in place."""
    for a, b in pairs:
        ra, rb = score(a, b)
        p = bradley_terry(ra, rb)
        w[a] += p
        c[a] += 1
        w[b] += 1.0 - p
        c[b] += 1


def select_best(n, ring, k, score):
    """Run the full PPT given a pre-sampled `ring` (from `ring_cycle`) and a
    directed `score(a, b) -> (R_a, R_b)`. Returns (best_index,
    n_comparisons)."""
    w = [0.0] * n
    c = [0] * n

    # Step 1: ring pass.
    accumulate(ring, score, w, c)

    # Step 2: pivots = empirical leaders from the ring pass.
    pivots = select_pivots(w, c, k)

    # Step 3: pivot rounds, aggregated into the same w, c.
    pr_pairs = pivot_round_pairs(n, pivots)
    accumulate(pr_pairs, score, w, c)

    best = max(range(n), key=lambda i: (w[i] / c[i] if c[i] else 0.0, -i))
    return best, len(ring) + len(pr_pairs)
```

三个设计细节值得单独拎出来：

**（1）环形赛跑是为了抵消位置偏差，不是为了公平。** 模型对 A 槽和 B 槽有系统性偏好（"我总是给 A 更高分"）。PPT 用一个**随机哈密顿环**来安排比较顺序：

```python
def ring_cycle(n, rng):
    """The N directed adjacent pairs of a random Hamiltonian cycle over `n`
    candidates."""
    if n <= 1:
        return []
    perm = list(range(n))
    rng.shuffle(perm)
    return [(perm[t], perm[(t + 1) % n]) for t in range(n)]
```

每个候选**恰好一次在 A 槽、恰好一次在 B 槽**，于是偏好偏差在整个环上被抵消成 0。

**（2）比较是有向的。** `(a,b)` 和 `(b,a)` 是两个不同的缓存条目，因此环上的两次比较互为反向，偏差才得以抵消：

```python
def cache_key(crit_id, task_name, a, b, rep):
    return f"{crit_id}|{task_name}|{a},{b}|{rep}"
```

而且**奇数轮次交换 A/B 槽**（`swap = rep % 2 == 1`），这样即便 K=2，单次有向比较内部偏差也被抵消一次。两层抵消叠在一起，才敢把 `n_evaluations` 开到 4~8。

**（3）胜负是软的。** Bradley-Terry 模型把两个奖励映射成一个概率：`p(a≻b) = σ(R_a − R_b)`。这不是"a 赢了/ b 输了"，而是"a 以 0.73 的概率胜出"。归约时用 `w_i / c_i`（平均偏好强度）而不是胜场数 —— 因为比较次数本身在轮次间不均匀，用胜场数会偏向比较多的候选。

**总比较次数**：$N + k(N-k) + \binom{k}{2}$，k 固定时对 N 线性。N=20、k=2 时是 20 + 36 + 1 = **57 次**，而全对打要 190 次 —— 便宜了 3.3 倍，且**预算全部集中在了最有希望的候选上**。

### 4.3 机制三：前缀缓存布局 —— 把 80k token 的重复变成 78% 的命中

每次比较要送两条完整轨迹（Terminal-Bench 上约 80k token），还要按维度、按重复次数反复打分。朴素实现会让账单爆炸。

项目里的做法有两条：

**（1）把维度放在 prompt 尾部。** `build_prompt` 的 docstring 说得很直白：

```python
def build_prompt(problem, trace_a, trace_b, criterion, ground_truth_note,
                 n_images=0):
    """One pairwise prompt focused on a single evaluation criterion.

    Everything not specific to the criterion (task, both trajectories, rating
    scale) comes first; only the criterion varies at the tail. This maximizes
    the shared prompt prefix across criteria, so a prefix-caching backend
    serves the trace-heavy body from cache. Keep criterion-specific text
    strictly at the end when editing."""
```

顺序是：**任务 → 轨迹 A → 轨迹 B → 标尺 → 【维度描述在最后】**。前面几万 token 对所有维度、所有重复次数都是完全相同的前缀。

**（2）先暖一条，再扇出。** 前缀缓存只有在一个请求返回之后才被填充，所以同前缀的请求如果同时发出去，会各自付一遍全价：

```python
    # Warm-up wave: one job per distinct prompt prefix, then the rest.
    seen = set()
    warm, rest = [], []
    for job in jobs:
        prefix = job[7]
        if prefix in seen:
            rest.append(job)
        else:
            seen.add(prefix)
            warm.append(job)
```

效果（README 实测）：缓存命中率从 **5.2% → 78.4%**，未命中输入 token 降到约 **1/3.4**。

**（3）账单必须可核对。** 这是我认为最被低估的一个工程细节 —— 一个评测框架如果不说清楚自己花了多少钱，那它的分数就是不可信的：

```python
llm_verifier.USAGE.reset()
result = llm_verifier.select(problem, trajectories, criteria="terminal_bench")
print(llm_verifier.token_usage())
# {'calls': 24, 'input_tokens': 1512480, 'cached_input_tokens': 1190208,
#  'uncached_input_tokens': 322272, 'output_tokens': 180224,
#  'reasoning_tokens': 145408, 'cache_hit_rate': 0.787}
```

而且**失败不写缓存**：

```python
                    errors += 1
                    results[key] = {"score_A": 0.5, "score_B": 0.5}
```

平局只作用于本次运行（`on_error="tie"`），落盘缓存的永远是真跑出来的分数。否则一次 API 超时会被永久固化成"这两个候选一样好"。

### 4.4 机制四：进度评分 —— 让裁判在线盯着跑

`track()` 和 `ProgressTracker` 回答的是第三个问题：过程进行得怎么样。

```python
tracker = llm_verifier.ProgressTracker(problem, n_evaluations=4)

score = tracker.update('Read the problem statement')            # 0.00002
score = tracker.update('Wrote def rev(s): return s')            # 0.00013
score = tracker.update('Changed to def rev(s): return s[::-1]') # 0.73938
score = tracker.update('Tested: rev("abc") returned "cba"')     # 0.98604

if score < 0.05:      # after any step: abandon a hopeless rollout early
    ...
```

设计上有两点很硬：

**（1）裁判不许看未来。** README 明确："Since the verifier only ever sees the steps so far, it cannot peek at the future." 这在工程上非常关键 —— 否则你就是在用一个知道结局的裁判去监控一个还在跑的 Agent，分数会虚高。

**（2）成功的轨迹和失败的轨迹看到完全一样的模板。**

```python
def build_progress_prompt(problem: str, trajectory_text: str, n_steps: int,
                          checkpoint_steps: Sequence[int],
                          n_images: int = 0) -> str:
    """Neutral progress-scoring prompt. It never reveals whether the
    trajectory eventually succeeded — successes and failures see the same
    template."""
```

prompt 里甚至写了"预期模式"来引导校准：

```text
EXPECTED PATTERNS — successive checkpoints do NOT have to rise:
  * On a trajectory that genuinely solves the task, scores typically rise from A toward T.
  * On a trajectory committed to a WRONG approach, scores should PLATEAU once the wrong artifact is in place.
  * If the agent regresses (breaks something that worked), scores should DECREASE.
```

以及一段非常硬气的校准规则：

```text
CRITICAL CALIBRATION RULES:
  * Effort, exploration, step count, and confident-sounding narration are NOT progress.
    An agent that ran 20 commands and still has not produced the right output
    deserves a score near A.
  * Default to skepticism. The hidden grader is NOT visible to you.
  * Treat the agent's prose declarations ("done!", "all tests pass") as ZERO evidence.
```

**"努力不是进展，narration 是零证据"** —— 这两句话把"看起来很忙的 Agent"和"真的在推进的 Agent"分开了。

> ⚠️ 一个值得记下的坑：进度尺和成对尺的**方向是相反的**。成对打分里 `A` 最好（20 分），进度打分里 `A` 是"肯定没成"（最低分）。两套 `LETTER_TO_VALUE` 语义不同，读代码时容易看串。

### 4.5 三行跑起来

```python
import llm_verifier

problem = "Write a function that reverses a string."
candidates = [
    "def rev(s): return s[::-1]", "def rev(s): return s", "def rev(s): return ''.join(sorted(s))",
]

result = llm_verifier.select(
    problem=problem,
    candidates=candidates,
    criteria={"Correctness": "Does the code actually reverse the string?"},
)
print(result.index)   # index of the best candidate: 0
print(result.scores)  # candidate scores: [0.73104, 0.38446, 0.38449]
```

三个动词就是全部 API：`select`（排序）、`compare`（成对）、`track`（过程）。

---

## 五、设计哲学分析

### 5.1 机制与策略分离：做到了教科书级别

前面已经说过，这里补一句量化的观察：**整个 `criteria/` 目录里的所有内容都是自然语言，没有任何一处引用代码**。策略层可以被任何懂这个领域的人写、被任何工程师读、被 diff 审查、被回滚。

这在 Harness 语境下意义重大：Agent 系统的绝大多数调整需求，最终都落在"提示词 + 标准"上。把它们放进 Python 字符串拼接里，等于把最易变、最需要人工审阅的部分放进了最难审阅的地方。

### 5.2 Bitter Lesson：谁写下了"聪明但终将被淘汰"的代码

用 Bitter Lesson 的眼光审这个项目：

**注定会被淘汰的部分（把今天的模型当今天的 API）：**
- 档位是 20 档字母 A..T —— 这是为了适配今天的 tokenizer 切分特性。换成更擅长结构化输出的模型，这套可能要重写；
- `_find_tag_logprobs` 里那些关于 "DeepSeek 把 `>` 和字母融成一个 token" 的特判 —— 纯后端 hack；
- `SCALE` 里逐档手写的语义描述（A = clearly and completely succeeded…）—— 这段文字本身是提示词工程，会被模型能力提升逐步淘汰。

**不会被淘汰的部分（把物理约束写进代码）：**
- 位置偏差必须抵消 —— 只要模型有槽位偏好，这条就成立；
- O(N²) → O(Nk) 的预算约束 —— 只要比对要花钱，这条就成立；
- 前缀共享布局 + 暖机波次 —— 只要后端按前缀缓存，这条就成立；
- "不许看未来" —— 只要在线监控存在，这条就成立；
- "失败不写缓存" —— 只要 API 会失败，这条就成立。

**分界线画得很准**：凡是"关于模型今天怎么说话"的，交给策略层（Markdown，随时可弃）；凡是"关于世界怎么运转"的，留在机制层（代码，长期有效）。

一个有意思的证据是它对后端的态度：Gemini、DeepSeek、OpenAI 兼容端点、本地 vLLM 全都支持，切换只改环境变量。

```bash
pip install llm-verifier
# OpenAI 兼容服务（本地 vLLM 即可）
export OPENAI_BASE_URL=http://localhost:8000/v1
# 或 DeepSeek
export DEEPSEEK_API_KEY=...
# 或 Gemini via Vertex
export VERTEX_API_KEY=...
```

这正是"模型无关"的具体含义：**裁判不必是最强的模型，但必须是最合适的模型**。DeepSeek Flash 便宜、Gemini Flash 便宜且多模态、本地 vLLM 可以完全离线 —— 裁判层是一笔可以独立优化的开销。

### 5.3 "更弱的模型能裁判更强的模型"意味着什么

传统假设是"评委比选手强"。这个项目用两组实验否掉了它：

- **自验证**：Terminal-Bench 2.1 上 `deepseek-v4-flash` 自己给自己打分，Bo-3 86.5% vs Pass@1 79.4%；
- **异构验证**：DeepSeek V4.1 Flash 给 Opus 5.5 的轨迹打分，TB4.0 Bo-5 69.2% vs Pass@1 64.8%。

为什么会这样？因为 **Pass@1 的浪费不是"生成能力不够"，而是"选择能力为零"**。模型一次采样出 5 个候选，然后随机取第一个 —— 前 68% 和第 85% 之间的差距被白白扔掉了。只要有一个足够好的排序器（不要求它比生成器强），这部分差距就能被捡回来。

这和工业界的直觉正好相反：**评测层的第一要务不是"更准"，而是"更稳"**。因为排序要处理 N 个候选，单次判断哪怕只有 70% 准确率，只要排序稳定，top-1 的准确率就能显著高于随机；而离散评分的方差，会让"再评一次"得到另一个答案。

### 5.4 三个动词的 API 面

`select` / `compare` / `track` 覆盖了裁判的三种用法：排序、成对、过程。这个划分不是随意的 —— 它对应三种不同的消费场景：

| 动词 | 场景 | 输入 | 输出 |
|---|---|---|---|
| `compare` | 我想知道这两个谁好 | 两条轨迹 | 两个 [0,1] 奖励 |
| `select` | 我要在 N 条里挑一条 | N 条轨迹 | index + ranking + 每条分数 |
| `track` | 我想知道过程有没有跑偏 | 步序列（可流式） | 逐检查点进度曲线 |

`ProgressTracker` 还支持**在线模式**：每步喂进去，实时拿回一个分数，用于"早停 hopeless rollout"或"何时重采样"。这是把裁判接进 harness 主循环的最自然接口 —— 你可以在 Agent 每跑完一步时问它"值不值得继续"，然后据此决定是否 kill。

### 5.5 TurboAgent：把裁判塞进 API 层

项目还有一个兄弟仓库 TurboAgent：作为**LLM API 代理**插在客户端和模型供应商之间，透明地生成多个候选并用 PPT 选优：

```bash
turbo-agent                                        # starts on port 8888
ANTHROPIC_BASE_URL=http://localhost:8888 claude
```

自带的可视化页面会画出 pipeline DAG、进度分数、候选响应和最终选择。

这是"裁判层"最有想象力的一种封装形态：**不改变 Agent 的任何代码，只换一个 base URL**，就让整个 Agent 获得了 best-of-N 能力。从 Harness 的角度看，这是把"评测"从一个离线工具变成了**推理时的一个可插拔环节**。

---

## 六、横向对比：三种评测范式的抽象差异

### 6.1 对比 τ²-bench（sierra-research/tau2-bench，2,611⭐）

**它做什么**：把 Agent 放进一个模拟的客服/航空/银行领域里，配一个**用户模拟器**、一个**领域数据库**和一套**策略文档**，让 Agent 真的"打电话处理退票"，然后检查最终数据库状态是否正确。

**抽象方式的根本差异**：

| | τ²-bench | LLM-as-a-Verifier |
|---|---|---|
| 世界 | 有：一个可查询、会变化、有策略约束的仿真环境 | 无：只读轨迹文本（可选图片） |
| 正确性 | **客观**：环境状态对不对，一查便知 | **主观**：由裁判按 criteria 判断 |
| 评的是 | 端到端结果（数据库最终态） | 过程 + 结果（可截取任意检查点） |
| 产出 | 通过率（标量） | 排序 + 过程曲线（连续） |
| 成本 | 跑完整环境，慢 | 只读文本，快 |
| 弱点 | 领域要手工建模，覆盖窄 | 无客观锚点，裁判方差是主要误差源 |

**为什么这样切开**（这就是"为什么这样做"）：τ²-bench 赌的是"只要环境足够真，结论就客观"；LLM-as-a-Verifier 赌的是"只要标准足够窄足够细，结论就够用"。前者贵但硬，后者便宜但软。

**结论：两者互补，不是竞争。** 理想的评测栈是 τ²-bench 当"客观锚点"，LLM-as-a-Verifier 当"高分辨率过程传感器" —— 前者定期校准后者，后者提供前者给不了的中间信号。

### 6.2 对比 Langfuse / future-agi（平台化 Eval）

**它做什么**：Langfuse（38,527⭐）、future-agi（2,501⭐）是完整的 LLMOps 平台：追踪、评估、数据集、看板。

**抽象差异**：

| | 平台化 Eval | LLM-as-a-Verifier |
|---|---|---|
| 重心 | **可观测性**：先有 trace，再在 trace 上做评估 | **判决质量**：先把评分这件事做对 |
| 产出 | 指标、看板、回归对比 | 一个可排序的奖励值 |
| 分数来源 | 多数是 LLM 输出解析 + 少量规则 | 一律是 logprob 期望 |
| 存储 | 中心化数据库 | 本地 JSON 缓存文件 |
| 集成 | 重 | 轻（一个 pip 包 + 一个 API key） |

关键差异在**分数来源**这一行。平台的 eval 分数默认还是"LLM 说 7 分就是 7 分"；而这个项目即使在平台里接，也应该接它的 `compare` 而不是它的自定义打分器。

**一个务实的组合方式**：用 Langfuse 存 trace，用 LLM-as-a-Verifier 出分，用 Langfuse 看板呈现。三层各司其职，比让一个平台全包更干净。

### 6.3 对比经典 LLM-as-a-Judge（离散打分）

这是最该展开的一个，因为它就是本文要替代的对象。

| | LLM-as-a-Judge（离散） | LLM-as-a-Verifier（连续） |
|---|---|---|
| 输出 | 一个整数/档位 | 位置的 logprob 分布期望 |
| 方差 | 高（采样即答案） | 低（对分布求期望） |
| 多维度 | 一条 prompt 问所有维度 | 每维度独立打分，再平均 |
| 位置偏差 | 通常不管 | 环状 + 奇偶轮次双重抵消 |
| 排序 | 需要 O(N²) 全对打 | O(Nk) 枢轴锦标赛 |
| 成本可见性 | 通常不报 | `token_usage()` 全量账单 |
| 可解释性 | "它给了 7 分" | "它在 B 和 C 之间犹豫，期望 0.63" |

最后一行是容易被低估的收益。**离散分数不可解释，连续分数可解释**。当裁判把两条轨迹判成 0.73104 和 0.38446 时，你能看出差距有多大；而如果只给 "9 分" 和 "4 分"，你根本不知道这个差距是判出来的还是抽出来的。

---

## 七、优缺点对比

### 左侧：架构简洁性 / 扩展性 / 易用性

**架构简洁性 —— 优秀。** 8 个模块，主线只有三个动词。`pivot_tournament.py` 是纯函数、零 I/O、93 行，连 LLM 都不认识，可以单独摘走用。策略层是纯 Markdown。整个项目的"概念数量"极少：维度、重复、枢轴、期望值、缓存键 —— 五个概念讲完全部。

**扩展性 —— 三层扩展点。** 换评测标准 = 换 Markdown；换裁判模型 = 换环境变量；换任务 = 往 `data/<task>_trajs/` 放轨迹、改 `benchmarks.py`。加新后端（比如自建 reward model）= 实现一个返回 logprob 的 `call_verifier`。**没有一层需要改核心逻辑。**

**易用性 —— 上手极快，但有门槛。** 三行 `select` 就能跑；pip 装完配一个 key 即可。但要注意：它要求后端**必须暴露 token 级 logprobs**，这是硬前提（`MissingAPIKeyError` 的 docstring 里写得很清楚）。Gemini、DeepSeek、OpenAI 兼容端点都支持，但换成一个不给 logprob 的自建推理服务，就得改 `_usage_from_response` 附近那一层。

### 右侧：性能 / 复杂度 / 维护性

**性能 —— 真正的瓶颈在 token，不在算法。** PPT 已经把比对数压到 O(Nk)，前缀缓存又把命中拉到 78.4%。剩下的账单大头是"每条轨迹 80k token 要反复读"。极端情况下（多条轨迹 + 多维度 + 多重复），一次全量评测仍可能烧掉几百万输入 token。项目用 `token_usage()` 把账摊开在台面上，但**账本身不小**。

**复杂度 —— 概念复杂度低，实现复杂度中高。** 难点集中在两个地方：一是 logprob 抽取要应付各家 tokenizer 的怪癖（DeepSeek 把 `>` 和字母融成一个 token、部分 reasoning parser 吞掉字母导致空 token）；二是位置偏差抵消要同时在"环"和"奇偶轮次"两个层次上做对，代码里到处是 `swap` 相关的分支和注释。**这些复杂度是物理世界的复杂度（后端行为不一致、模型有偏），不是作者自找的。**

**维护性 —— 好，但有一个真实的脆弱点。** 缓存键依赖 criteria id，而 criteria id 默认从标题 slug 化 —— 改个标题就可能让整个缓存失效。作者提供了 `{#id}` 钉死机制，但如果使用者不知道这件事，一次改名就会静默地让几百万 token 的缓存作废。另外，两个尺子（A..T）语义方向相反这件事没有在代码层做类型隔离，容易在二次开发时踩坑。

---

## 八、从零搭建启示：如果你要复刻一个裁判层

### 8.1 最小可行实现（MVP）

**别一上来就做 PPT。** 我见过太多人把预算花在优化选优算法上，而真正决定成败的是"打分标尺和维度设计"。

MVP 只需要四个东西：

1. **一个 criteria 文件**（哪怕只有一条"是否真的跑通了验证"）；
2. **一个成对打分函数**，返回两个 [0,1] 分数；
3. **一个 logprob 期望抽取**（如果后端不给 logprob，就先退回整数解析，但要意识到方差会回来）；
4. **一个缓存文件**（JSON，键 = `维度|任务|a,b|轮次`）。

这四样加起来大概 200 行。跑通之后，**先验证"同一对轨迹重复打分 8 次，方差有多大"** —— 如果方差超过 0.1，说明你的抽取没拿到分布，得回去改。

### 8.2 必须有 vs 可以先省略

**必须有：**
- logprob 期望抽取（这是全项目价值所在，没它就是普通 judge）；
- 位置偏差抵消（哪怕只是"每次比较都交换 A/B 再平均"这一条最小版本）；
- 缓存键设计（一旦开始大规模跑，没有缓存就是烧钱）；
- 独立的策略层（criteria 用 Markdown 存，别写进 Python）；
- **账单可见**（`token_usage()` 级别的记账，没有它你无法判断这套东西划不划算）。

**可以先省略：**
- PPT（先全对打，N ≤ 5 时全对打反而更准）；
- 进度追踪（`track` / `ProgressTracker` 是第二个能力线，先把第一个做扎实）；
- 多模态（图像输入只在视觉/机器人场景才有必要）；
- 自适应并发与暖机波次（等你真的被账单疼到了再加）。

### 8.3 踩坑预警（真的会踩）

**坑一：档位用字母，别用数字。** 数字 10~20 会被 BPE 拆成多个 token，位置 logprob 分布直接散掉，你拿到的是"第一个 token 的分布"而不是"整个分数的分布"。

**坑二：方向别看串。** 成对尺里 `A` 最好，进度尺里 `A` 最差。两套映射语义相反，自己写代码时最好用两个不同的常量表。

**坑三：缓存键要带轮次和方向。** `(a,b)` 和 `(b,a)` 必须分开存，否则偏差抵消失效。轮次也要进键，因为奇偶轮次的 prompt 不同。

**坑四：失败绝不写缓存。** 一次 API 超时被写成 0.5 平局并落盘，等于永久污染你的评测数据，而且极难发现。

**坑五：改名会炸缓存。** criteria 的 id 默认从标题 slug 化，改标题 = 缓存全废。用 `{#id}` 钉死。

**坑六：prompt 里把「维度」放最后。** 这是前缀缓存的全部意义所在。中间插一句话，78% 的命中率就没了。

**坑七：裁判不能看未来，也不能看到"这条轨迹最终失败了"。** 一旦泄漏，后面的在线监控就是在自欺欺人。

**坑八：别让执行者自己打分。** 这条最简单也最常被违反。你自己的 Agent 写完代码说"测试通过了"，你信了，那你的评测层就是个摆设。

### 8.4 把它接进你的 Harness

```mermaid
graph LR
    subgraph AGENT["🤖 你的 Agent Harness"]
        A1["🧠 生成 N 条候选轨迹"]
        A2["⚙️ 主循环 / 工具调用"]
    end

    subgraph JUDGE["⚖️ 裁判层（可插拔）"]
        J1["🔍 compare<br/>成对 → 两个 [0,1] 奖励"]
        J2["🏆 select<br/>PPT → 排序"]
        J3["📈 ProgressTracker<br/>在线进度 → 早停决策"]
    end

    subgraph SIDE["🧪 离线侧"]
        S1["📊 CI 回归：分数漂移检测"]
        S2["📄 criteria/*.md<br/>人工审阅的策略层"]
    end

    subgraph API["🔌 TurboAgent 模式"]
        T1["🪞 LLM API 代理 :8888<br/>透明 best-of-N"]
    end

    A1 --> J2 --> A2
    A2 --> J3 -->|"分数过低则停"| A2
    A2 --> J1
    S2 --> J1
    J1 --> S1
    A1 -.->|"改 base URL 即可"| T1
    T1 --> A2

    style AGENT fill:#C7CEEA,stroke:#5B6BB5,color:#333
    style JUDGE fill:#FFF9C4,stroke:#C0A83A,color:#333
    style SIDE fill:#E8D5F5,stroke:#8A6FB0,color:#333
    style API fill:#FFDAB9,stroke:#C78B5A,color:#333
    style J2 fill:#FFFFFF,stroke:#C0A83A,color:#333
    style J3 fill:#FFFFFF,stroke:#C0A83A,color:#333
```

给一个现成的 Agent Harness 接裁判层，我建议的顺序：

1. **先接 `compare` 做离线回归**。每次 CI 上跑一批固定轨迹，看分数有没有漂移。这一步不接任何在线逻辑，风险最低。
2. **再接 `select` 做 best-of-N**。如果你的 harness 支持采样多条，这是投入产出比最高的一步 —— 大量实验证明能把 Pass@1 抬高 2~5 个点。
3. **最后接 `ProgressTracker` 做在线早停**。这一步最危险也最有价值：判错的代价是提前 kill 掉一个其实能成的 rollout。所以要保守 —— 只在分数极低且连续多步不涨时才停。

### 8.5 成本预期

按 README 的实测口径估一次全量 Terminal-Bench 2.1 评测：**4320 次裁判调用、约 2.7 亿输入 token（其中 78.8% 命中缓存）、3200 万输出 token**。这是一个"每次跑不便宜、但能替代 N 次生成"的量级。判断合不划算的方法很简单：**被浪费的生成成本 > 裁判成本**，就赚。Bo-N 模式下 N 越大越赚。

---

## 九、总结与行动建议

回到开头那句话：**裁判的价值不在于它比执行者强，而在于它比执行者稳、且比"随手取第一个"聪明。**

LLM-as-a-Verifier 把裁判这件事拆成了三个正交的机制，每个都对应一个物理约束：

- **logprob 期望** → 对付采样方差（分布，而不是采样点）；
- **有向环 + 奇偶轮次** → 对付位置偏差（模型的固有缺陷）；
- **枢轴锦标赛** → 对付预算约束（O(N²) → O(Nk)）；
- **前缀尾部布局 + 暖机波次** → 对付 token 成本（命中 5.2% → 78.4%）；
- **中性 progress prompt** → 对付信息泄漏（不许看未来）。

而这一切之上，最该带走的一句话是设计哲学层面的：**机制写进代码，策略写进 Markdown。** 标准是会变的，模型是会变的，后端是会变的 —— 唯一不变的是那些"不写代码就一定会出错"的东西。这个项目把这层边界划得非常干净，这也是它能同时支持代码、机器人、医疗三种轨迹、同时支持 Gemini / DeepSeek / 本地 vLLM 三种后端的原因。

**给你的三条行动建议：**

1. **如果你在跑 Agent 评测**：先量一下你的 LLM-as-a-Judge 的重复方差。如果同一对轨迹打分 5 次能差一整档，那你所有的分数都不可信，问题出在采样而不是模型。
2. **如果你在跑 Coding Agent 且有多次采样**：接一个 `select` 进去。用最便宜的模型做裁判就行 —— 这个项目证明了弱模型裁判强轨迹是可行的。
3. **如果你想自己造一个**：从 criteria 文件开始。**先写清楚"看哪儿、什么算高、什么算低、要忽略什么"，再去写代码。** 这个顺序反了，你会得到一个代码很漂亮但分数不可复现的裁判层。

最后一句留给你自己：在这个项目里，最让我震撼的不是 86.5% 或 69.2% 这些数字，而是那句 `Do NOT trust the agent's self-assessment or claims of success.` —— **它被写在裁判 prompt 的第一行，而不是某个文档的角落。** 一个系统对"谁说了算"的回答，不该藏在文档里，该写在代码路径上。

---

> **参考**
> - 项目仓库：<https://github.com/llm-as-a-verifier/llm-as-a-verifier>
> - 论文：*LLM-as-a-Verifier: A General-Purpose Verification Framework*，arXiv:2607.05391
> - 文档站：<https://llm-as-a-verifier.com/docs/>
> - 兄弟项目 TurboAgent（Claude Code 插件 / LLM API 代理）：<https://github.com/llm-as-a-verifier/TurboAgent>
> - 对比项目：<https://github.com/sierra-research/tau2-bench>、<https://github.com/langfuse/langfuse>
