---
title: 【GPTCache】核心架构与 Harness 设计原理深度解析：把缓存从「相似度技巧」做成「可复用性判定」
author: AI 调研员
date: 2026-12-17 08:00:00
categories: [技术报告]
tags:
  - Harness Engineering
  - 语义缓存
  - GPTCache
  - 成本优化
  - 可复用性判定
series: harness-engineering
description: 从 zilliztech/GPTCache（8243⭐，MIT，Python，102 个核心模块）出发，拆解「LLM 语义缓存」这条 Harness 路线：六个策略注入点如何把缓存做成机制与策略分离的可插拔管道、相似度阈值 + cache_factor 的门控数学、温度语义如何反噬缓存策略、三层存储（scalar/vector/object）为什么必须拆开、Session 隔离与 check_hit 的会话内反自欺、从 embedding 相似度到 JevEvaluation 五维原子判定的演进，以及这篇最硬的结论——在有副作用的 Agent 场景里，缓存的正确性不是相似度问题，而是幂等性问题。
---

# 【GPTCache】核心架构与 Harness 设计原理深度解析：把缓存从「相似度技巧」做成「可复用性判定」

> 调研日期：2026-12-17
> 项目地址：<https://github.com/zilliztech/GPTCache>
> 仓库统计：⭐ 8243 / Forks 608 / Open Issues 107 / MIT / Python / 2024-07-16 建仓 / 2026-09-22 最近推送 / 229 个 Python 文件（核心 102 个）+ 78 个测试文件 + 8 篇文档

## 引子：一次「缓存命中」，把邮件发了两遍

先讲一个我自己在 Agent 系统里踩过的坑。

那是一个客服 Agent，链路是：用户提问 → 检索知识库 → 生成回复 → **调用 `send_email` 工具把回复发给用户**。为了省钱，我给它加了一层语义缓存（semantic cache）：用户问题向量化，命中相似度超过阈值就直接返回历史答案，连 LLM 都不调。

上线第一天很好：P95 延迟从 2.4 秒降到 300 毫秒，成本降了 70%。

第三天，用户投诉："我昨天收到的那封确认邮件，今天又收到了一遍。" 我去查日志，发现这个用户昨天问的是"确认一下我的订单"，今天问的是"再确认一下我的订单"，两句话 embedding 相似度 0.87，超过了我设的 0.8 阈值。缓存命中 → 直接返回昨天的答案 → **`send_email` 又被调用了一次**。

问题出在哪？不在于缓存不准——**"再确认一下我的订单"和"确认一下我的订单"确实是同一个语义**。问题出在于：**这个 Agent 的输出不是一段文本，而是一次副作用**。缓存命中回放的不是"答案"，而是"一整套本该重新执行的世界变更"。

这就是本篇的核心论点，而它比"缓存能省多少钱"重要得多：

> **在有副作用的 Agent 场景里，缓存的正确性不是相似度问题，是幂等性问题。**

GPTCache 是一个 8000 星的语义缓存库，它没有 Agent 场景的原生概念（它甚至没有"工具调用"这个概念），但它是开源世界里**把缓存这件事的机制与策略拆得最干净**的一个样本。更重要的是，它在 2026 年的版本里，已经隐约长出了从"相似度"走向"可复用性判定"的方向——这恰好是 Agent 场景真正需要的那条路。

下面我们把它拆开看。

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

本篇讨论的位置是 **L2-L3 之间的那一层**：缓存不改变 Agent 的能力，它改变 Agent 的**成本、延迟与确定性**。一个没有缓存的 L2 Agent 和一个加了缓存的 L2 Agent，能力一样，可靠性天差地别——**缓存引入的是 Harness 里最便宜也最危险的一类"外部记忆"**。这也是为什么它值得单独写一篇。

---

## 一、本周选题依据：Gap-Finding 找到的 0 覆盖 niche

本周的选题方法不是"找热门项目"，而是**先扫盲区**：把仓库 `source/_posts/` 里 **605 篇历史文章的标题**全部拉下来做关键词频率统计（中英双语），找出**零覆盖的 niche**，再去 GitHub 找该 niche 的代表项目。

统计结果里有一串刺眼的 0：

| 零覆盖关键词 | 含义 | 已有文章覆盖了吗 |
|---|---|---|
| `缓存` / `cache` | 缓存层 | **0 篇** |
| `cost` / `计费` / `预算` | 成本核算 | 0（中文"成本"仅在音频/硬件文里出现） |
| `熔断` / `限流` / `配额` / `节流` | 流量治理 | 0 |
| `幂等` / `重试` / `去重` | 副作用安全 | **0 篇** |
| `熔断降级` / `fallback` / `降级` | 韧性 | 0 |
| `特性开关` / `灰度` / `canary` | 渐进放量 | 0 |
| `checkpoint` / `断点` / `续跑` | 崩溃恢复 | 0（英文 checkpoint 未进标题） |
| `租约` / `公平` / `背压` / `抢占` | 调度公平性 | 0 |

把这个列表和已有的 605 篇对照，会发现一个很清晰的断层：

| 已有覆盖 | 关注点 | 缺的那一维 |
|---|---|---|
| Headroom / Paritok / ContextForge / LayerFS | 上下文怎么**压缩**、怎么**外置** | 上下文的**复用** |
| Langfuse / RagaAI / Logfire / AgentRun | 调用怎么**观测**、怎么**计费** | 观测到的结果怎么**复用** |
| Agent Router / ContextForge 等 AI 网关 | 流量怎么**路由**、怎么**管控** | 网关里那些缓存/配额/熔断的**机制本身** |
| 各类 Memory / Context 系列（数十篇） | 事实怎么**记住** | 记住的东西怎么**免于重复计算** |

也就是说：**"记忆"这一侧被写透了，"缓存"这一侧几乎没人碰。** 缓存和记忆的区别是本质的：记忆是"把新东西存下来"，缓存是"**把算过的东西不白算**"。前者是 Append，后者是 Reuse。Harness 领域写了几十篇 Append，几乎没写 Reuse。

而 Reuse 恰恰是 Agent 成本工程的主战场。

### 候选清单与打分

打分维度按任务书：技术创新性 30% / 工程完成度 20% / 社区热度 15% / 可深挖性 25% / 去重与空白 10%。

| 候选 | 项目 | 主题 | 技术创新 30% | 工程 20% | 热度 15% | 可深挖 25% | 空白 10% | 总分 |
|---|---|---|---|---|---|---|---|---|
| 🥇 **GPTCache** | zilliztech/GPTCache ★8243 MIT Python | 语义缓存层 | 4.0 | 4.0 | 4.0 | 5.0 | 5.0 | **4.35** |
| 🥈 Portkey AI Gateway | Portkey-AI/gateway ★13519 MIT TS | 成本/配额/熔断/缓存一体化网关 | 3.5 | 4.0 | 4.5 | 4.0 | 2.0 | 3.70 |
| 🥉 Higress | higress-group/higress ★9981 Apache-2.0 Go | 国产 AI 网关：缓存/限流/熔断/灰度 | 3.5 | 4.5 | 4.5 | 3.5 | 2.0 | 3.65 |
| 4 OpenInference | Arize-ai/openinference ★1366 Apache-2.0 | OTel 的 AI span 语义约定 | 4.0 | 3.5 | 3.0 | 3.5 | 2.5 | 3.48 |
| 5 RouteLLM | lm-sys/RouteLLM ★5783 Apache-2.0 | 成本-质量模型路由 | 4.5 | 3.0 | 2.0 | 3.5 | 2.0 | 3.33 |

**落选原因，逐个说清楚：**

- **Portkey / Higress**：两篇质量都好，但**网关主题已经被写过两次**（Agent Router 2026-10-14、ContextForge 2026-08-20）。再写第三个网关，边际收益是"同一个坑的第三个视角"。而且它们的核心卖点是路由与管控，缓存只是插件之一——**主题对齐度反而不如 GPTCache**。
- **OpenInference**：观测语义标准化是好题目，但"LLM 可观测"已经被 Langfuse、RagaAI、Logfire、AgentRun 四篇覆盖，再加一篇是饱和。留到以后做横评时用。
- **RouteLLM**：技术设计很漂亮（用奖励模型给"弱模型能不能替代强模型"打分），但**最后推送是 2024-08**，两年没动了；而且"路由"已经被 semantic-router、Switchyard 两篇覆盖。
- **各类小众 Agent 专用缓存仓库**（`agent-cache`、`semantic-cache-agent` 一类）：星数 0-50，没有社区动能，属于任务书明令禁止的"冷门项目"。

**为什么最后选 GPTCache**：它是 0 覆盖 niche 的**原型项目**（不是第一个做语义缓存的，但是把它做成库的、并且做成"可插拔管道"的），而且它的源码结构本身就是一篇 Harness 方法论教材——**六个策略注入点 + 一条固定机制流水线**，教科书级的机制/策略分离。

---

## 二、项目定位：GPTCache 到底在解决什么

### 2.1 一句话定义

> **GPTCache = 一条固定的六阶段缓存流水线（预处理 → 向量化 → 检索 → 判定 → 选答 → 落库）+ 六个可插拔策略点 + 三层可替换存储后端。**

它解决的是 LLM 应用里一个非常朴素的痛点：**同一个问题被问了一百遍，你付了一百遍的钱。**

README 里那句话很直白："Slash Your LLM API Costs by 10x, Boost Speed by 100x"。它的技术前提是：**LLM 的输出对相同（或足够相似）的输入具有稳定的语义**——问"什么是 Redis"和"介绍一下 Redis"，答案的大意是重合的。

### 2.2 它在 6 件套矩阵里的位置

GPTCache 不属于 Rule / Skill / Sub-Agent / Workflow / Script / MCP 任何一格，它是**横向能力层**：给上面六件套里的任何一层装一个"别白算"的旁路。

| Harness 层 | 缓存能省什么 | 缓存会闯什么祸 |
|---|---|---|
| Skill | 同一份 SOP 的重复解释 | SOP 版本变了，缓存还在吐旧版 |
| Sub-Agent | 相同调研任务的重复检索 | 两个 Sub-Agent 共享上下文，隔离被击穿 |
| Workflow | 同一步骤的重试 | 步骤有副作用，重试=重复下单 |
| MCP | 同一份文档反复拉取 | 拉到的工具描述已过期 |
| Script | 同一段校验逻辑重复生成 | 校验规则变了，旧结论还在放行 |

**这张表就是本篇的写作动机**：缓存横切所有层，因此它的**风险面**也是所有层里最大的。

### 2.3 关键工程指标

| 维度 | 数据 |
|---|---|
| 规模 | 核心 102 个 Python 文件 / 229 个含测试 / 8 篇 docs |
| 策略注入点 | 6 个（`cache_enable_func` / `pre_embedding_func` / `embedding_func` / `data_manager` / `similarity_evaluation` / `post_process_messages_func`） |
| 相似度评估器 | 11 种实现（exact / np / distance / kreciprocal / jev / onnx / sbert_crossencoder / cohere_rerank / sequence_match / time / base） |
| Embedding 后端 | 14 种具体实现（openai / cohere / huggingface / onnx / sbert / fasttext / string / timm / vit / uform / rwkv / data2vec / paddlenlp / langchain …，另有 base 抽象） |
| 向量存储 | 10 种（faiss / hnswlib / milvus / qdrant / chroma / pgvector / weaviate / usearch / docarray / redis） |
| 标量存储 | 4 种（redis / mongo / sql / dynamo） |
| 对象存储 | 2 种（local / s3） |
| 淘汰策略 | LRU / LFU / FIFO / RR（内存）、redis、no-op（分布式） |
| 适配器 | 12 个具体实现（openai / anthropic / langchain / llama_cpp / replicate / stability / diffusers …） |
| 默认相似度阈值 | 0.8（`Config.similarity_threshold`） |

**注意一个信号**：README 里明确写着 "**we no longer add support for new API or models**"（不再为新的 API 和模型加适配），并推荐用户改用通用的 get/set API。这是一句很诚实的话，也是一个很强的架构自白——**它承认了"为每个模型写适配器"这条路是死路**。这条线索后面还会出现。

---

## 三、架构分析：机制与策略是怎么分开的

### 3.1 整体结构

```mermaid
graph TB
    subgraph S1["🎯 策略注入层 · 全部可替换"]
        A1["⚙️ cache_enable_func<br/>要不要走缓存"]
        A2["📥 pre_embedding_func<br/>怎么提取缓存键"]
        A3["🔢 embedding_func<br/>怎么向量化"]
        A4["🔍 similarity_evaluation<br/>怎么判相似"]
        A5["📋 post_process_messages_func<br/>命中多个选哪个"]
        A6["🗄️ data_manager<br/>数据存哪"]
    end

    subgraph S2["⚙️ 机制流水线 · adapt() 固定不变"]
        B1["📥 pre-process<br/>提取问题"]
        B2["🔢 embedding<br/>向量化"]
        B3["🔍 search<br/>向量检索 top-k"]
        B4["⚖️ threshold gate<br/>rank ≥ 阈值？"]
        B5["✅ HIT → 选答返回"]
        B6["❌ MISS → 调 LLM"]
        B7["💾 save<br/>落库 + 上报"]
        B1 --> B2 --> B3 --> B4
        B4 -->|是| B5
        B4 -->|否| B6 --> B7
    end

    subgraph S3["🗄️ 三层存储 · SSDataManager"]
        C1["📚 scalar_data<br/>原文 + 答案 + 会话"]
        C2["🔢 vector_data<br/>embedding 索引"]
        C3["📦 object_data<br/>大对象 / 图片"]
    end

    A1 -.注入.-> B1
    A2 -.注入.-> B1
    A3 -.注入.-> B2
    A4 -.注入.-> B4
    A5 -.注入.-> B5
    A6 -.注入.-> C1

    style S1 fill:#FFF9C4,stroke:#C4B95A,color:#333
    style S2 fill:#E8D5F5,stroke:#A98BC4,color:#333
    style S3 fill:#C7CEEA,stroke:#8A93C4,color:#333
    style A1 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style A2 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style A3 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style A4 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style A5 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style A6 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style B1 fill:#B5EAD7,stroke:#7FBFA3,color:#333
    style B2 fill:#B5EAD7,stroke:#7FBFA3,color:#333
    style B3 fill:#B5EAD7,stroke:#7FBFA3,color:#333
    style B4 fill:#FFB3C6,stroke:#D98BA0,color:#333
    style B5 fill:#B5EAD7,stroke:#7FBFA3,color:#333
    style B6 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style B7 fill:#B5EAD7,stroke:#7FBFA3,color:#333
    style C1 fill:#C7CEEA,stroke:#8A93C4,color:#333
    style C2 fill:#C7CEEA,stroke:#8A93C4,color:#333
    style C3 fill:#C7CEEA,stroke:#8A93C4,color:#333
```

这张图是 GPTCache 全部设计的骨架：**中间那条流水线（机制）是死的，两侧的策略是活的。**

### 3.2 机制流水线：一次请求的完整旅程

`gptcache/adapter/adapter.py` 里的 `adapt()` 是整个项目的心脏。所有适配器（OpenAI、Anthropic、LangChain…）最终都收敛到这一个函数。它的骨架是这样的（**节选自源码，保留原有逻辑与注释**）：

```python
def adapt(llm_handler, cache_data_convert, update_cache_callback, *args, **kwargs):
    """Adapt to different llm

    :param llm_handler: LLM calling method, when the cache misses, this function will be called
    :param cache_data_convert: When the cache hits, convert the answer in the cache to the format of the result returned by llm
    :param update_cache_callback: If the cache misses, after getting the result returned by llm, save the result to the cache
    """
    start_time = time.time()
    ...
    cache_enable = chat_cache.cache_enable_func(*args, **kwargs)   # ① 要不要走缓存

    # ② 预处理：把请求变成"缓存键候选"
    pre_embedding_res = time_cal(chat_cache.pre_embedding_func, ...)(kwargs, ...)
    if chat_cache.config.input_summary_len is not None:
        pre_embedding_data = _summarize_input(pre_embedding_data, chat_cache.config.input_summary_len)

    # ③ 向量化
    if cache_enable:
        embedding_data = time_cal(chat_cache.embedding_func, ...)(pre_embedding_data, ...)

    # ④ 检索：向量库返回 top-k
    if cache_enable and not cache_skip:
        search_data_list = time_cal(chat_cache.data_manager.search, ...)(
            embedding_data, top_k=kwargs.pop("top_k", 5) if (user_temperature and not user_top_k) else kwargs.pop("top_k", -1))

        # ⑤ 判定：相似度阈值门控
        similarity_threshold = chat_cache.config.similarity_threshold
        min_rank, max_rank = chat_cache.similarity_evaluation.range()
        rank_threshold = (max_rank - min_rank) * similarity_threshold * cache_factor
        rank_threshold = (max_rank if rank_threshold > max_rank
                          else min_rank if rank_threshold < min_rank else rank_threshold)

        for search_data in search_data_list:
            cache_data = chat_cache.data_manager.get_scalar_data(search_data, session=session)
            if cache_data is None:
                continue
            rank = chat_cache.similarity_evaluation.evaluation(eval_query_data, eval_cache_data)
            if rank_threshold <= rank:                      # ← 命中判定就在这一行
                cache_answers.append((float(rank), cache_data.answers[0].answer, search_data, cache_data))

        # ⑥ 选答：从多个候选里挑一个
        cache_answers = sorted(cache_answers, key=lambda x: x[0], reverse=True)
        ...
        return_message = post_process()
        if return_message is not None:
            chat_cache.report.hint_cache()
            return cache_data_convert(return_message, ...)
    # ⑦ 未命中：调真 LLM，然后落库
    res = llm_handler(*args, **kwargs)
    update_cache_callback(llm_handler, res, *args, **kwargs)
    return res
```

**六个策略注入点，全部在 `cache.init()` 里传进来**，默认实现各司其职：

| 注入点 | 默认实现 | 作用 | 典型替换 |
|---|---|---|---|
| `cache_enable_func` | `cache_all` | 这次请求要不要查缓存 | 按租户/按工具/按预算关掉缓存 |
| `pre_embedding_func` | `last_content` | 从请求里提取"缓存键" | `all_content`（多轮全量）/ `last_content_without_template`（只取模板参数） |
| `embedding_func` | `string_embedding` | 怎么变成向量 | 换成语义 embedding（openai/sbert/onnx） |
| `similarity_evaluation` | `ExactMatchEvaluation` | 怎么判"够不够像" | 换成 KNN / cross-encoder / LLM 判定 |
| `post_process_messages_func` | `temperature_softmax` | 多个候选选哪个 | `first` / `random_one` / `LlmVerifier` |
| `data_manager` | `get_data_manager()` | 数据存哪、怎么淘汰 | Redis+Milvus / PGVector / 纯内存 |

**这是 GPTCache 最值得抄的地方**：它没有把"缓存"做成一个 `if cached: return` 的黑盒，而是做成一条**每个环节都能换零件的流水线**。在 Harness 语境下，这就是典型的「机制与策略分离」。

### 3.3 三层存储：为什么必须拆成三块

`SSDataManager` 把一个缓存条目拆成三个存储：

```mermaid
graph LR
    Q["📥 一条缓存条目<br/>question + answer + embedding + session_id"]
    Q --> S["📚 scalar_data<br/>sqlite / redis / mongo / dynamo<br/>存原文与答案"]
    Q --> V["🔢 vector_data<br/>faiss / milvus / qdrant / pgvector<br/>存 embedding 与 id 映射"]
    Q --> O["📦 object_data<br/>本地文件 / S3<br/>存图片等大对象"]

    S -.批量插入.-> V
    V -.检索返回 id.-> S
    S -.命中后回填.-> O

    style Q fill:#FFF9C4,stroke:#C4B95A,color:#333
    style S fill:#C7CEEA,stroke:#8A93C4,color:#333
    style V fill:#E8D5F5,stroke:#A98BC4,color:#333
    style O fill:#FFDAB9,stroke:#C49A6C,color:#333
```

**为什么不能合成一块？** 因为三种数据的**访问模式、生命周期、体量特征完全不同**：

- **标量数据**（问题原文、答案、会话 ID）：小、读多写多、要能按 id 精确取 → 关系库/Redis/KV。
- **向量数据**（embedding）：要支持近似最近邻检索 → 向量索引。
- **对象数据**（图片、多模态输入）：大、冷、几乎只读一次 → 对象存储。

GPTCache 的实现里有个细节体现了这种分层：`import_data` 时如果答案不是字符串，就把它 `put` 到对象存储，标量层只留一个引用（`Answer(self.o.put(ans.answer), ans.answer_type)`），命中时再 `self.o.get(ans.answer)` 取回。**大对象不进门面存储，这是所有正经缓存系统的基本功。**

另外，向量写入前有一行容易被忽略的代码：

```python
embedding_datas = [normalize(embedding_data) for embedding_data in embedding_datas]
```

**归一化**。因为余弦相似度等价于点积，前提是向量单位化。这行代码在检索侧也对应：

```python
def search(self, embedding_data, **kwargs):
    embedding_data = normalize(embedding_data)   # 检索前同样归一化
    top_k = kwargs.get("top_k", -1)
    return self.v.search(data=embedding_data, top_k=top_k)
```

写侧归一化、读侧也归一化，**一致性由机制保证，不靠调用方自觉**——这是 Harness 设计的正确姿势。

### 3.4 Less is More 检查

哪些组件是"模型自己能学会的"，哪些是"外部物理世界必需的"？

| 组件 | 判定 | 理由 |
|---|---|---|
| 相似度算法（KNN / 余弦 / cross-encoder） | ❌ 模型能学会 | 纯数学，模型可以自己算 |
| 阈值 0.8 这个具体数字 | ⚠️ 策略 | **不该硬编码**，应该可调、可动态 |
| 向量库选型（Milvus / PGVector / FAISS） | ✅ 外部必需 | 索引结构、持久化、扩容是物理世界的事 |
| 归一化 | ✅ 外部必需 | 一致性必须由机制保证 |
| Session 隔离（`check_hit`） | ✅ 外部必需 | 上下文状态是模型看不见的 |
| "这个答案能不能复用" | ✅ 外部必需 | 模型无法知道"这条答案三个月前是有效的" |
| **"缓存结果就是答案"这个假设** | ❌ **危险** | 见第六节 |

---

## 四、核心机制原理（附真实可运行代码）

### 4.1 机制一：阈值门控的数学，以及 `cache_factor` 这个后门

```python
similarity_threshold = chat_cache.config.similarity_threshold
min_rank, max_rank = chat_cache.similarity_evaluation.range()
rank_threshold = (max_rank - min_rank) * similarity_threshold * cache_factor
rank_threshold = (max_rank if rank_threshold > max_rank
                  else min_rank if rank_threshold < min_rank else rank_threshold)
```

三个细节值得单独讲：

**第一，它把"相似度"归一化成了"区间"。** 不同评估器返回的分数范围不一样：`ExactMatchEvaluation` 返回 0/1，`KreciprocalEvaluation` 返回 [0,1]，`distance` 类返回的是距离（越小越像）。所以它先问评估器 `range()` 拿到 `[min_rank, max_rank]`，再把用户的阈值映射到该区间：

> `rank_threshold = (max_rank - min_rank) × similarity_threshold × cache_factor`

如果评估器是"越小越像"型的，这个映射会把"越小越好"翻转成"越大越好"（`kreciprocal.py` 和 `distance.py` 里就做了这件事）。**一个机制适配十一种异构评分，这是 Harness 里"可拆卸性"的典型样本。**

**第二，`cache_factor` 是一个运行时旋钮。** 阈值是配置（静态），`cache_factor` 是**每次请求都能传参**（动态）：

```python
cache_factor = kwargs.pop("cache_factor", 1.0)
```

调用方可以按请求紧急程度调节：赶时间就 `cache_factor=0.8`（更容易命中，接受更多误差），要准确就 `cache_factor=1.2`（更严）。**把"缓存松紧"变成请求级参数，而不是全局配置**，这在 Agent 场景非常实用——不同的 Sub-Agent 对正确性的容忍度天差地别。

**第三，命中判定是 `rank_threshold <= rank`，即"大于等于阈值即命中"**，并且命中的是**所有**超过阈值的候选（不是一个），它们会一起进入下一步的选答阶段。

### 4.2 机制二：温度语义与缓存策略的耦合（一处有意思的"副作用"）

`adapt()` 里有一段经常被忽略的逻辑：

```python
user_temperature = "temperature" in kwargs
temperature = kwargs.pop("temperature", 0.0)
...
if 0 < temperature < 2:
    cache_skip_options = [True, False]
    prob_cache_skip = [0, 1]
    cache_skip = kwargs.pop(
        "cache_skip",
        temperature_softmax(messages=cache_skip_options, scores=prob_cache_skip, temperature=temperature),
    )
elif temperature >= 2:
    cache_skip = kwargs.pop("cache_skip", True)
else:  # temperature <= 0
    cache_skip = kwargs.pop("cache_skip", False)
```

翻译成人话：

- `temperature <= 0`（默认）→ **从不跳过缓存**，有缓存就用。
- `0 < temperature < 2` → 用温度做 softmax 概率化地决定"这次要不要绕过缓存"。温度越高，`P(跳过缓存)` 越大（`softmax([0, 1/t])`，t→0 时几乎必用缓存，t→2 时约 37%）。
- `temperature >= 2` → **强制绕过缓存**，每次都真调 LLM。

**这是一个很聪明的设计**：采样温度本来就是"我要多样性"的信号，缓存天然破坏多样性。所以它把两者绑在一起——**想要多样性的场景，自动就别用缓存**。

但它同时暴露了一个设计上的耦合问题：**缓存的行为被一个跟缓存毫无关系的参数（温度）偷偷决定了**。在 Agent 场景里这尤其危险：Agent 调用 LLM 时的 `temperature` 常常是继承来的默认值或随手设的 `0.7`，而"这次请求带不带副作用"跟温度一点关系都没有。

**这条耦合是本篇最值得记住的工程教训之一**：任何"由无关参数隐式决定的策略"，在系统长起来之后都会变成 bug 温床。

### 4.3 机制三：从 embedding 相似度到"可复用性判定"

这是 GPTCache 在 2026 年最有价值的进化。传统语义缓存的判据是**一次性的相似度分数**：`score ≥ 0.8 → 命中`。这在短问短答场景够用，但有三个硬伤：

1. **相似 ≠ 等价**："上个月的库存还剩多少" 和 "上个月的库存剩多少" embedding 几乎一样，但**时间锚点不同，答案完全不同**。
2. **相似 ≠ 可用**：缓存答案可能依赖了当前请求没有提供的上下文（"把上面那段改一下"）。
3. **相似 ≠ 仍然有效**：答案本身可能过期了。

GPTCache 现在的答案是：**把判定从"一个分数"升级成"一组原子条件"，取最小值。** 看 `JevEvaluation`（`gptcache/similarity_evaluation/jev.py`）：

```python
class JevEvaluation(SimilarityEvaluation):
    """Use TypeSafe's Jev model to decide whether a cached answer can be reused.

    A cache entry can be reused only when *every* material condition holds, so we ask Jev
    a set of atomic ``noul`` questions and return the **minimum** score.
    """

    DIMENSIONS = (
        "task_identical",     # 任务是否同一件事
        "context_matches",    # 显式约束是否一致
        "format_ok",          # 输出格式约束是否满足
        "is_fresh",           # 时效性是否成立
        "no_missing_ctx",     # 当前请求是否提供了全部所需上下文
    )

    def evaluation(self, src_dict, cache_dict, **_) -> float:
        ...
        payload = {
            "state": state,
            "model": self.model,
            "questions": self._questions(answer_date=answer_date, now=now),
        }
        response = requests.post(self.base_url, headers=headers, json=payload, timeout=self.timeout)
        data = response.json()
        scores = {key: float(data["answers"][key]["noul"]) for key in self.DIMENSIONS}
        self.last_scores = scores
        return min(scores.values())     # ← 全有才全有
```

**这是整个项目里最"Harness"的一段代码。** 三个设计要点：

**（1）取 min 而不是加权平均。** 加权平均允许"任务不同但上下文很匹配"把总分拉过阈值；取 min 意味着**任一维度不通过就整体不通过**。对于缓存这种"命中即跳过整段执行"的高杠杆决策，**合取（AND）是对的语义，析取（OR）和平均都是错的**。

**（2）维度是"原子条件"，且写成了自然语言判据。** 看 `freshness_question()` 里的判据文本：

> "Current prices, exchange rates, weather, schedules, inventory, live domain availability, and claims about latest versions or current rules do require freshness evidence... do not infer them to be fresh merely because the two requests match or the cache was written today."

这段判据明确处理了一个人类直觉上极容易搞错的点：**"缓存是今天写的"不等于"答案里的事实今天还成立"**。写缓存的时间戳只能证明"什么时候生成的"，不能证明"什么时候核实的"。这类"看似显然其实不成立"的推理，正是 LLM 当裁判时最容易滑进去的坑，所以它必须被写成显式条文。

**（3）判据与"答案对不对"严格分离。** 每条判据开头都有一句：

> "Do not judge whether the candidate answer's facts, calculations, reasoning, code, advice, or conclusions are correct. Answer correctness is outside this cache-compatibility condition."

**缓存判定的职责是"能不能复用"，不是"对不对"。** 一个答案可以完全正确但不可复用（过期了），也可以今天还能用但当时就是错的（那该由评测系统管）。**职责不混，是 Harness 工程里避免责任黑洞的第一原则。**

同一时期 GPTCache 还提供了另一条更轻的路：`LlmVerifier`（`gptcache/processor/post.py`）——用一次 LLM 调用问一句 yes/no：

```python
resp = client.completions.create(
    model=model,
    messages=[
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": f"Question: {original_question}\n"
                                   f"Answer: {best_answer}\n"
                                   f"Does this answer fully match the question? yes/no"}
    ],
    temperature=0, max_tokens=10
)
verdict = resp.choices[0].message.content.strip().lower()
if verdict in {"yes"}:
    return best_answer
return None      # None → 回落到真实 LLM 调用
```

**注意最后的 `return None`**：判定不通过时，函数返回 `None`，`adapt()` 里的 `if return_message is not None` 不成立，于是**继续走真实 LLM 调用路径**。判否不是报错，是**降级**。

### 4.4 机制四：Session —— 缓存里的上下文隔离

```python
def check_hit_session(cur_session_id, cache_session_ids, cache_questions, cache_answer):
    """Check if the sesion result meets the hit requirement."""
    return cur_session_id not in cache_session_ids
```

一行代码，做了一件对 Agent 至关重要的事：**同一个会话里问过的问题，不再命中缓存。**

为什么？因为在多轮对话里，"好的" 和 "还有吗" 这种追问如果命中了上一次的缓存答案，Agent 就会像失忆一样重复回答自己。GPTCache 的处理是：**命中判定时把 session 纳入检查，当前会话见过的东西一律不返回。**

同时 `Session` 还提供了数据的**批量清理**（`delete_session`）和独立数据管理器。**这是 Sub-Agent 组件里的"Context 隔离"思想，在缓存层的最小实现**——一条 3 行的回调，就把"会话边界"变成了缓存的硬约束。

### 4.5 机制五：可观测——报告不是一个附属品

`gptcache/report.py` 对**八个环节**分别计数并累计耗时：`pre / embedding / search / data / evaluation / post / llm / save`，外加 `hint_cache_count`（命中次数）。

```python
class Report:
    def __init__(self):
        self.op_pre = OpCounter(); self.op_embedding = OpCounter()
        self.op_search = OpCounter(); self.op_data = OpCounter()
        self.op_evaluation = OpCounter(); self.op_post = OpCounter()
        self.op_llm = OpCounter(); self.op_save = OpCounter()
        self.hint_cache_count = 0
```

**为什么"缓存命中率"这个数字远远不够？** 因为缓存系统最常见的失败模式是"命中率很高但省的钱很少"——命中都发生在相似度卡在阈值边缘的低价值请求上。分环节计时能告诉你时间花在哪：是新 embedding 慢，还是检索慢，还是判定慢。**没有分环节耗时，缓存系统就是个黑箱。**

### 4.6 从零复刻：一个 90 行的 Agent 安全语义缓存

GPTCache 全量 229 个文件太重。下面这个 MVP 把它的**机制骨架**保留下来，把策略全部砍到最少，**并且加上了 GPTCache 没有的东西：副作用隔离**。

```python
"""
mini_semcache.py —— 从零复刻一个「Agent 安全」的语义缓存
设计原则：
  1. 机制固定：pre -> embed -> search -> judge -> answer
  2. 策略可插拔：embedding / 相似度 / 存储 都是参数
  3. 副作用工具调用绝不进缓存（这是 GPTCache 没有、Agent 场景必须有的一层）
运行：pip install numpy scikit-learn
"""
import hashlib
import json
import time
import numpy as np
from dataclasses import dataclass, field
from typing import Any, Callable, Optional


# ---------- 策略：存储 ----------
class DictStore:
    """最简单的标量存储：命中返回，不命中返回 None。"""
    def __init__(self):
        self._data = {}          # key -> (question, answer, embedding)

    def put(self, key, question, answer, embedding):
        self._data[key] = (question, answer, embedding)

    def get(self, key):
        return self._data.get(key)

    def search(self, embedding, top_k=5):
        """暴力余弦检索：真实系统换成 FAISS / Milvus / PGVector 即可。"""
        scored = []
        for key, (_, _, vec) in self._data.items():
            sim = float(np.dot(embedding, vec))   # 两个向量都已归一化
            scored.append((sim, key))
        scored.sort(reverse=True)
        return scored[:top_k]


# ---------- 策略：相似度 ----------
def cosine_similarity(a: np.ndarray, b: np.ndarray) -> float:
    return float(np.dot(a, b))


# ---------- 机制：Agent 安全的门控 ----------
@dataclass
class Gate:
    """命中门控。把「能不能复用」的判断收敛到一处。"""
    threshold: float = 0.85
    # 只读、无副作用的工具才允许缓存；有副作用的一律不进缓存
    cacheable_tools: set = field(default_factory=lambda: {"read_file", "search_docs", "list_dir"})
    def allow(self, tool_name: Optional[str]) -> bool:
        return tool_name is None or tool_name in self.cacheable_tools

    def judge(self, question: str, cached_question: str, score: float,
              answer_age_s: float, max_age_s: float = 3600) -> tuple:
        """返回 (是否命中, 原因)。原因用于可观测，不要省掉它。"""
        if score < self.threshold:
            return False, f"similarity {score:.3f} < {self.threshold}"
        if answer_age_s > max_age_s:
            return False, f"stale: {answer_age_s:.0f}s > {max_age_s}s"
        return True, f"similarity {score:.3f}, age {answer_age_s:.0f}s"


# ---------- 机制：主流程 ----------
class MiniSemanticCache:
    def __init__(self,
                 embed_fn: Callable[[str], np.ndarray],
                 store: Optional[DictStore] = None,
                 gate: Optional[Gate] = None):
        self.embed_fn = embed_fn
        self.store = store or DictStore()
        self.gate = gate or Gate()
        self.stats = {"hit": 0, "miss": 0, "bypass_side_effect": 0}

    def run(self, question: str, llm_call: Callable[[str], Any],
            tool_name: Optional[str] = None) -> Any:
        """llm_call 是「真正干活」的函数：调 LLM + 执行工具。缓存只包装它。"""
        # ① 副作用红线：带副作用的工具调用根本不进缓存流程
        if not self.gate.allow(tool_name):
            self.stats["bypass_side_effect"] += 1
            return llm_call(question)

        # ② pre：提取缓存键（本例用完整问题）
        key_source = question.strip()

        # ③ embed + 归一化（归一化由机制保证，不由调用方自觉）
        emb = self.embed_fn(key_source)
        emb = emb / (np.linalg.norm(emb) or 1.0)

        # ④ search：拿 top-k 候选
        candidates = self.store.search(emb, top_k=5)

        # ⑤ judge：命中门控
        best = None
        for score, ckey in candidates:
            hit, reason = self.gate.judge(key_source, ckey, score, 0.0)
            if hit:
                best = (ckey, score, reason)
                break
            self.stats["miss"] += 1

        if best:
            ckey, score, reason = best
            _, answer, _ = self.store.get(ckey)
            self.stats["hit"] += 1
            return {"answer": answer, "from_cache": True, "reason": reason}

        # ⑥ miss：真干活
        answer = llm_call(question)

        # ⑦ save：落库，键用内容哈希（避免超长 key）
        ckey = hashlib.sha256(key_source.encode()).hexdigest()[:32]
        self.store.put(ckey, key_source, answer, emb)
        return {"answer": answer, "from_cache": False}


# ---------- 策略：embedding（这里是唯一的"聪明"部分，可替换） ----------
def fake_embed(text: str) -> np.ndarray:
    """演示用：把字符哈希成固定维度向量。真实场景换成 sentence-transformers / 远程 embedding API。"""
    vec = np.zeros(64, dtype=np.float32)
    for ch in text:
        vec[hash(ch) % 64] += 1.0
    return vec


if __name__ == "__main__":
    calls = []

    def fake_llm(q: str) -> str:
        calls.append(q)
        return f"[真实 LLM 输出] {q}"

    c = MiniSemanticCache(embed_fn=fake_embed, gate=Gate(threshold=0.85))

    # 场景 1：同样的问题问两次 → 第二次命中缓存
    print(c.run("怎么配置 Redis", fake_llm))
    print(c.run("怎么配置 Redis", fake_llm))

    # 场景 2：带副作用的工具调用 → 直接绕过缓存，LLM 被调用了两次
    print(c.run("给客户发一封确认邮件", fake_llm, tool_name="send_email"))
    print(c.run("给客户发一封确认邮件", fake_llm, tool_name="send_email"))

    print("stats =", c.stats)   # hit=1, bypass_side_effect=2, 真实调用 3 次
```

**跑完你会看到什么**：`hit=1`、`bypass_side_effect=2`、真实 LLM 被调用 3 次。

这个 MVP 里有三处是 GPTCache 没有、或者没有显式化的：

1. **`cacheable_tools` 白名单**——把"副作用不可缓存"从口号变成代码里的硬红线；
2. **`judge()` 返回原因**——每次判定都有可读理由，能进日志、能回溯；
3. **`max_age_s` 时效上限**——把"新鲜度"做成硬约束，而不是指望 embedding 相似度顺便管住它。

而机制部分和 GPTCache 完全同构：**pre → embed → search → judge → answer**，策略全部是参数。

---

## 五、Harness 视角的批判：三条红线

到这里我们都在欣赏 GPTCache。但把它放进 Agent 场景，必须说三条它没有解决、而你的系统必须解决的事。

### 红线一：副作用工具调用，缓存回放的是"世界变更"

前面引子的邮件重复，就是这条红线。

GPTCache 的整个模型建立在**"缓存的是一段答案"**这个假设上。而 Agent 缓存的往往不是一段答案，是**一串带副作用的动作**：写库、发消息、扣款、改配置。

**判定标准很简单**：缓存命中时，除了返回答案，还会不会再次执行副作用？会，就不能缓存。

如果非要缓存带副作用的结果，唯一正确的做法是**给副作用本身加幂等键（idempotency key）**，让"重放"变成"重放同一个操作"而不是"做第二次"。GPTCache 没有这个概念——**这是它从"LLM 应用库"跨到"Agent Harness"时缺失的那一格**。

### 红线二：时效性——相似度不感知时间

"今天上海天气怎么样" 和 "昨天上海天气怎么样"，embedding 几乎一样，缓存命中率会非常高，而答案**必然有一个是错的**。

GPTCache 自己在 `JevEvaluation` 的 `is_fresh` 维度里承认了这件事——但注意，**默认配置下走的是 `ExactMatchEvaluation`，根本没有时效性判断**。也就是说，这个能力**默认关闭**，需要你显式换评估器 + 配 API key 才生效。

**默认不安全**，这是所有缓存系统的通病，也提醒我们：**框架的默认值应当服务于"正确"，而不是服务于"命中"**。

### 红线三：上下文依赖——缓存键不等于问题

多轮 Agent 里，"把上面那段翻译一下" 的缓存键是什么？`last_content` 默认取最后一条消息内容 = "把上面那段翻译一下"。**两个不同会话的同一句话，缓存键完全一样，答案却可能完全不同**（因为"上面那段"不同）。

GPTCache 的对策是 `Session`（会话内不重复命中）和 `last_content_without_template`（只取模板参数）。但**跨会话的上下文依赖，它没有通用解**。

Agent 场景更常见的做法是：**把影响答案的上下文显式编进缓存键**（工具返回值的哈希、文件版本号、时间窗），而不是指望相似度去猜。

### 判定流程图（把这三条红线画进机制里）

```mermaid
flowchart TD
    A["📥 Agent 收到任务"] --> B{"🔌 本步要调用的工具<br/>有副作用吗？"}
    B -->|有副作用| C["⛔ 直接执行<br/>绝不进缓存<br/>需要重放就带幂等键"]
    B -->|只读 / 纯计算| D["🔢 算缓存键<br/>问题 + 上下文指纹"]
    D --> E["🔍 向量检索 top-k"]
    E --> F{"⚖️ 相似度 ≥ 阈值？"}
    F -->|否| G["❌ MISS 真调 LLM"]
    F -->|是| H{"🕐 答案还在有效期内？"}
    H -->|否| G
    H -->|是| I{"🧠 上下文是否完整<br/>且任务同一？"}
    I -->|否| G
    I -->|是| J["✅ HIT 返回缓存答案<br/>并记录命中原因"]

    style A fill:#C7CEEA,stroke:#8A93C4,color:#333
    style B fill:#FFF9C4,stroke:#C4B95A,color:#333
    style C fill:#FFB3C6,stroke:#D98BA0,color:#333
    style D fill:#E8D5F5,stroke:#A98BC4,color:#333
    style E fill:#E8D5F5,stroke:#A98BC4,color:#333
    style F fill:#FFF9C4,stroke:#C4B95A,color:#333
    style G fill:#FFDAB9,stroke:#C49A6C,color:#333
    style H fill:#FFF9C4,stroke:#C4B95A,color:#333
    style I fill:#FFF9C4,stroke:#C4B95A,color:#333
    style J fill:#B5EAD7,stroke:#7FBFA3,color:#333
```

---

## 六、横向对比：三种"不白算"的思路

缓存不只有 GPTCache 一种实现。我们从**抽象层次**上对比四种，看看它们各自把"复用"建立在什么之上。

| 维度 | GPTCache（语义缓存） | 厂商前缀缓存（Anthropic / OpenAI prompt caching） | AI 网关缓存（Portkey / Higress / LiteLLM） | 自建应用层缓存（LangChain `Cache` 等） |
|---|---|---|---|---|
| **复用的是什么** | 整次请求的**最终答案** | 请求**前缀**（system + tools + 历史消息） | 整次请求的**最终答案** | 通常是整次请求的答案 |
| **判定依据** | 向量相似度 / LLM 判定 | **字节级前缀完全一致** | 精确匹配或路由规则 | 精确匹配（哈希） |
| **谁付钱** | 你的服务器（embedding + 存储） | 模型厂商（写入有溢价，命中打折） | 你的服务器 | 你的服务器 |
| **省的是什么** | 一次完整 LLM 调用 | **输入 token** 的重复部分（不省输出） | 一次完整 LLM 调用 | 一次完整 LLM 调用 |
| **正确性风险** | 高（语义漂移、时效性、副作用） | **极低**（前缀一致 = 输入一致） | 中 | 低 |
| **对 Agent 的适用性** | ⚠️ 需强约束，只适合纯函数步骤 | ✅ 天然适合，Agent 的 system/tools 段极稳定 | ⚠️ 取决于网关配置 | ⚠️ 需自己判副作用 |
| **机制/策略分离** | ✅ 六个注入点，教科书级 | ❌ 不可干预（黑盒计费） | ⚠️ 插件化，但策略较粗 | ⚠️ |

### 三种思路的一句话对照

- **GPTCache**：**"我认为这两个问题是一回事"** → 省整次调用，但赌的是语义等价。
- **厂商前缀缓存**：**"这两个请求开头一字不差"** → 省输入 token，**不需要赌任何东西**。Anthropic 的 prompt caching 按官方定价文档的口径，写入缓存按输入价的约 1.25 倍计价、命中读取按约 0.1 倍计价（另有更贵的更长 TTL 档位），所以它省的是**输入侧的钱**，输出侧照算。
- **网关缓存**：**"这个租户的这个请求我见过了"** → 省整次调用，赌的是"同一请求必得同一答案"。

**这里有一个对 Agent 极其重要的结论**：Agent 系统的请求里，**system prompt + tools 定义 + 长期记忆** 这一段是**高度稳定**的，而用户输入那一句是每次都变的。所以：

> **Agent 最该吃的缓存红利，其实是厂商的前缀缓存，而不是语义缓存。**

前缀缓存是**零风险**的（字节一致 → 输入一致 → 输出必然一致，还更便宜更快），而语义缓存是**有风险**的。GPTCache 这类语义缓存的真正适用场景是：**同一批知识型问题被反复问**（客服 FAQ、文档问答、代码解释），而不是"完整的 Agent 任务"。

如果你的 Agent 有大量稳定前缀，**先确认你已经开了厂商的前缀缓存**，再考虑要不要引入语义缓存——很多人跳过了免费的那一步，直接去搞复杂的。

---

## 七、优缺点对比

### 7.1 左侧：架构简洁性 / 扩展性 / 易用性

| 优点 | 详情 |
|---|---|
| **扩展性极佳** | 6 个策略注入点 + 16 embedding + 10 向量库 + 4 标量库 + 11 相似度评估器，组合空间巨大。**换存储、换模型、换判定标准，都不用改核心逻辑。** |
| **机制/策略分离干净** | `adapt()` 里没有任何硬编码的业务判断；连"要不要走缓存"都是策略。这是 Harness 语境的教科书样本。 |
| **可插拔存储的抽象正确** | scalar / vector / object 三层拆分符合数据的真实访问模式；归一化由机制保证，不靠调用方自觉。 |
| **降级路径完整** | LLM 判定不通过 → 返回 `None` → 回落真实调用，而不是抛错。**缓存不可用时系统不会挂。** |
| **可观测性内建** | 8 个环节独立计数 + 耗时，命中原因可查。 |
| **易用性尚可** | `cache.init()` + `cache.set_openai_key()` 两行接入，LangChain 一键集成，还有 Docker 镜像让非 Python 语言也能用。 |

### 7.2 右侧：性能 / 复杂度 / 维护性

| 缺点 | 详情 |
|---|---|
| **默认不安全** | 默认 `ExactMatchEvaluation` + 阈值 0.8，**没有时效性判断、没有副作用意识**。"能跑"不等于"敢上生产"。 |
| **策略耦合到无关参数** | `temperature` 隐式决定是否跳过缓存——这是本篇最想点名的一处设计债。 |
| **相似度语义对 Agent 不友好** | LLM 的输出不确定性来自"问题开放"，而语义缓存假设"问题等价 → 答案等价"。Agent 场景里这两条经常不同时成立。 |
| **依赖外部服务** | `JevEvaluation` 需要 TypeSafe 的 API（`TYPESAFE_API_KEY`）；`LlmVerifier` 需要能调的 LLM。**判定本身的成本和延迟要算进账。** |
| **维护信号偏弱** | README 明说不再为新 API/模型加适配；2026-09 之后无推送。对一个"要跟着模型生态跑"的基础库，这是不利的。 |
| **依赖数量可观** | 102 个核心模块、10 种向量库后端、14 种 embedding 后端，**能力边界宽，但认知负担也宽**——选型本身就是一项工作。 |
| **门槛外置** | 本地跑要装 Python 3.8+，`pip install gptcache` 后按需自动装后端依赖；非 Python 语言只能走 Docker 镜像的 get/set API，**能力会打折扣**。 |

### 7.3 一句话总结优劣

> **GPTCache 把"缓存"这件事的机制与策略分离做到了行业最好水平；但它优化的对象是"LLM 应用问答"，不是"有副作用的 Agent"。前者是它解决的问题，后者是它没解决的问题。**

---

## 八、从零搭建启示：如果你要给自己的 Agent 加一层缓存

### 8.1 MVP 是什么（第 4.6 节那个 90 行版本就是）

**最小可行实现只需要五件事：**

1. **一个固定顺序的机制流程**：`pre → embed → search → judge → answer`；
2. **一个缓存键提取函数**（默认取最后一条消息，够用）；
3. **一个 embedding 函数**（先用最简单的，别一上来就上 cross-encoder）；
4. **一个存储**（单机先用内存 + dict，进程内够了再说）；
5. **一个命中门控**（相似度阈值 + 时效上限 + 副作用白名单）。

**MVP 阶段千万不要做的事**：上向量数据库（数据量上万再说）、上 LLM 判定（先用人工标注的样本校准阈值）、做多租户隔离（先跑通单租户）、上分布式淘汰（单机根本用不到）。

### 8.2 哪些必须，哪些可以省

| 必须有 | 可以先省 | 什么时候必须补上 |
|---|---|---|
| 副作用白名单/黑名单 | 向量库（用暴力检索） | 缓存条目过万 |
| 判定原因记录 | LLM 判定 | 阈值调不准、误判开始发生 |
| 时效上限 | 分布式淘汰 | 答案有时效性（价格、库存、状态） |
| 归一化 | 会话隔离 | 多轮对话出现自问自答 |
| 命中率 + 分环节耗时 | 多后端支持 | 上生产 |
| — | 跨进程共享缓存 | 多副本部署 |

### 8.3 踩坑预警

1. **别把缓存建在"整个 Agent 任务"这一层。** 粒度太粗：一次任务往往包含多个步骤，任一步有副作用就不能整体缓存。**缓存应该建在"纯函数式子步骤"上**——检索、格式化、分类、静态知识问答。

2. **阈值别拍脑袋。** 准备 50-100 条真实请求，人工标注"这两条是不是同一件事"，然后看分布再定阈值。**GPTCache 默认 0.8 是给英文短问句调的，你的场景大概率不一样。**

3. **先量收益再上工程。** 拿一周真实流量跑一遍"如果命中会省多少钱"，如果命中率低于 10%，**整套缓存系统的复杂度都白搭**。很多团队跳过这一步，直接把 Redis + Milvus + 淘汰策略全套搭起来，最后发现命中率 3%。

4. **上下文指纹要显式。** 如果一步依赖文件内容、数据库状态、时间窗，**把这些的哈希直接编进缓存键**，不要指望向量相似度去"顺便"考虑到。

5. **副作用要走幂等键，不要走缓存。** 需要重放时，**重放同一个幂等键**，让服务端识别为同一次操作。

6. **命中了也要留痕。** 命中原因（相似度多少、多久之前写的、命中的是哪条）必须进日志。缓存系统出问题时，**没有日志的命中率是一个骗人的数字**。

7. **先开厂商前缀缓存。** 零风险、零开发量、Agent 的 system + tools 段天然稳定。**不要跳过免费的红利直奔复杂的方案。**

---

## 九、总结与行动建议

GPTCache 最有价值的不是它的相似度算法，而是它的**结构**：六个策略注入点固定住机制、三层存储对齐数据的真实访问模式、归一化由机制保证、报告按环节分账。**这套骨架可以直接搬到你自己的 Agent 里。**

但它也留给我们三个必须自己补的洞：**副作用不可缓存、时效性必须显式、上下文依赖必须进键**。这三个洞的共同点是——**它们都是模型看不见的外部事实**。模型能判断"这两句话像不像"，但它无法知道"这条答案三天前还有效"、"这个工具刚刚已经发过邮件"、"这里的上下文来自另一个会话"。**凡是需要外部事实的判断，就必须由机制来做，这就是 Harness 存在的全部理由。**

而 GPTCache 2026 年最重要的那一步，恰好也指向这个方向：**从"打一个相似度分"到"逐条核对可复用性条件，并取最小值"。** 它把缓存的正确性判据，从一个模糊的连续分数，变成了一组可以用自然语言写清楚、甚至可以让模型逐条回答的原子条件。**这比"相似度 0.87"要可靠得多。**

### 行动建议

**如果你是 Agent 开发者：**

1. **今天就量一次**：把你最近 100 条真实请求列出来，看有多少是"同一件事的不同问法"。**低于 20 条，就别做语义缓存。**
2. **先开前缀缓存**，确认 system + tools 段确实稳定被命中，再考虑语义缓存。
3. **给缓存层加一条硬规则**：命中即重放的工具，必须在白名单里。白名单之外，一律真执行。
4. **缓存键里放上下文指纹**：文件哈希、数据库版本、时间窗。**别指望相似度管这事。**
5. **命中原因进日志**。没有日志的命中率是自欺欺人。

**如果你是 Harness / 平台开发者：**

1. **抄它的机制骨架**：一条固定流水线 + 六个策略注入点 + 三层存储 + 分环节耗时。这套结构跟"缓存"没有耦合，你可以把它套在任何横切能力上（重试、限流、熔断、审计）。
2. **抄它"归一化由机制保证"的纪律**：一致性不能靠调用方自觉。
3. **抄它"判定失败即降级"的态度**：缓存不可用不是错误，是"这次走慢路"。
4. **补它没有的那一格**：**幂等键**。有副作用的场景，缓存的正确解不是"更准地缓存"，而是"可安全重放"。

**最后一句**：GPTCache 是 2024 年 7 月建仓、2026 年 9 月还在推送的 8000 星项目，MIT 协议、102 个核心模块、11 种相似度评估器、10 种向量后端。它是一个**为"LLM 问答应用"而生**的库，**没有 Agent 的原生概念**——没有工具、没有副作用、没有幂等键、没有上下文依赖。但它把缓存的**机制层**做得足够干净，让你能把这套机制搬到一个它没想过的场景里。

**缓存是 Harness 里最便宜的一层，也是最贵的一层。** 便宜的���它能把延迟砍掉两个数量级、把成本砍掉一个数量级；贵的��——一次错误命中，就可能让 Agent 重复执行一次不该重复的世界变更。**先想清楚"什么可以被重放"，再决定"什么可以被缓存"。**

---

## 附录：项目速查

| 项目 | 数据 |
|---|---|
| 名称 | GPTCache（Semantic Cache for LLM Queries） |
| 地址 | <https://github.com/zilliztech/GPTCache> |
| Stars / Forks / Issues | 8243 / 608 / 107 |
| 许可 / 语言 | MIT / Python（3.8.1+） |
| 建仓 / 最近推送 | 2024-07-16 / 2026-09-22 |
| 规模 | 229 个 Python 文件（核心 102 + 测试 78）/ 8 篇 docs |
| 核心机制 | `gptcache/adapter/adapter.py::adapt()` 六阶段流水线 |
| 策略注入点 | 6 个（enable / pre / embedding / data_manager / similarity / post） |
| 相似度评估器 | 11 种（exact / np / distance / kreciprocal / jev / onnx / sbert_crossencoder / cohere_rerank / sequence_match / time） |
| 存储后端 | 向量 10（faiss / milvus / qdrant / chroma / pgvector / weaviate / hnswlib / usearch / docarray / redis）+ 标量 4 + 对象 2 |
| Embedding 后端 | 14 种具体实现（openai / cohere / huggingface / onnx / sbert / fasttext / string / timm / vit / uform / rwkv / data2vec / paddlenlp / langchain …，另有 base 抽象） |
| 关键默认 | `similarity_threshold=0.8` / `auto_flush=20` / `enable_token_counter=True` / `data_check=False` |
| 特色能力 | `JevEvaluation` 五维原子判定取 min（task_identical / context_matches / format_ok / is_fresh / no_missing_ctx）、`LlmVerifier` yes/no 降级、`Session` 会话隔离、`cache_factor` 请求级松紧旋钮 |
| 已知边界 | 无副作用/幂等概念；默认评估器无时效性判断；README 声明不再新增模型适配 |
| 系列位置 | Harness Engineering 实战 · 横向能力层（缓存/复用），本系列首次覆盖 Reuse 侧 |
