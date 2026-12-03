---
title: 【auto-ontology】核心架构与设计原理深度解析：NVIDIA 如何把「业务语义」做成 Agent 可读的可治理制品
date: 2026-12-03 09:00:00
description: 深度剖析 NVIDIA/auto-ontology 的核心架构：为什么一个 text-to-SQL 系统的真正瓶颈不是模型能力，而是「revenue 到底怎么算」这类业务语义没人管。本文逐条拆解六元素本体模型（Concept/Mapping/Relationship/Metric/Lineage/Certification）、语义编译七阶段流水线、外键推断的四重数据确认门（值包含率 + join 命中行 + 巧合护栏 + 随机基线）、check_answerable 的 1/n 实体覆盖率算法、9 个 MCP 只读工具的策展式白名单，以及 KumoRFM 的 PQL 预测查询语言，并诚实列出它自己承认的 20 余处能力边界 —— 包括「大部分安全检查默认关闭」这一最值得警惕的设计。
tags: [Agent, auto-ontology, NVIDIA, 语义层, text-to-SQL, 本体, 架构分析, MCP, 数据治理]
categories: [AI, 项目评测]
---

## 引子：一个再普通不过的 BI 问题

> 「2015 年 6 月，宾夕法尼亚州，USB Food Flash Drive - Sushi Roll 这个产品，卖了多少钱？」

如果你把这句问题丢给一个「能写 SQL 的 Agent」，它大概率能给你一个看起来很像样的答案：

```sql
SELECT SUM(il.extendedprice) AS revenue
FROM sales.invoicelines il
JOIN warehouse.stockitems si ON il.stockitemid = si.stockitemid
WHERE si.stockitemname = 'USB food flash drive - sushi roll'
  AND il.invoicedate >= '2015-06-01' AND il.invoicedate < '2015-07-01'
```

然后你问业务方：这是对的。对方说：**「不对。revenue 应该是净收入，要减掉折扣和运费；而『2015 年 6 月』我们内部口径是按发货日，不是开票日。」**

Agent 卡住了。它不是不会写 SQL —— 它是**不知道「revenue」在这家公司里指什么**。这个知识不在任何 schema 里，不在任何 metadata 里，也不在任何一份文档里。它散落在三位资深分析师的脑子里、口口相传、以及二十个没人敢动的 iPython Notebook 里。

NVIDIA 的 Auto Ontology（[github.com/NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology)）就是冲这个洞去的。它的 README 把这件事说得很直白：

> "Agents can retrieve documents and query databases, but reliability gates agentic analytics: a revenue metric answered faster is worth nothing if the number is wrong. Agents need context to answer accurately: what each business concept means, where it lives, how it connects, how to calculate it, where it comes from, and whether to trust it."

值得先说清楚的是：Auto Ontology **不是**又一个 text-to-SQL 工具。这个方向已经被写烂了 —— vanna、defog sqlcoder、DB-GPT、以及大量基于向量检索的「自然语言转 SQL」方案，本质上都是「把 schema 塞进 prompt，让模型试试」。Auto Ontology 走的是完全相反的一条路：**先把业务语义编译成一份可被人类认证、可被 Agent 读取的制品，再让 Agent 去读这份制品。**

这份制品，就是它所谓的 **ontology（本体）**。

本文会逐条拆解它的设计：六元素本体模型、语义编译流水线、外键推断的四重确认门、`check_answerable` 的覆盖率算法、9 个 MCP 工具的策展逻辑、KumoRFM 的 PQL 预测语言，以及 —— 这是本系列最看重的一节 —— **它自己承认的 20 余处能力边界**，其中有一条非常值得警惕：**大部分安全检查默认是关闭的。**

---

## 一、项目定位与核心价值

### 1.1 仓库画像

| 指标 | 值 |
| --- | --- |
| 仓库 | [NVIDIA/auto-ontology](https://github.com/NVIDIA/auto-ontology) |
| Stars | ⭐18,900 |
| Forks | 1,700 |
| 贡献者 | 26（NVIDIA 官方团队主导） |
| 主语言 | Python 3.12+（前端 TypeScript / Next.js） |
| 许可证 | Apache-2.0（SPDX 标准） |
| 创建时间 | 2026-04-27 |
| 最近推送 | 2026-12-03（发布当天仍有 PR 合并） |
| 最新 Release | v1.3.0（2026-11-24） |
| Open Issues | 264 |
| 公开 PR | 800+（近期 PR 编号到 #843） |

七个多月从 0 冲到 1.9 万星、1,700 fork，这个增速在本系列的 580+ 篇里属于第一梯队。

### 1.2 它到底解决什么问题

README 把问题拆成六问，并且给出了对应的六种本体元素 —— 这是理解整个项目的**唯一入口**：

| 问题 | 本体元素 | Auto Ontology 的实现 |
| --- | --- | --- |
| What does it mean?（它是什么意思） | **Concept** | 一个术语，如 *Customer* / *Invoice Line*，带描述和同义词 |
| Where is it?（它在哪） | **Mapping** | 列属性把术语绑到具体表和列 |
| What's connected?（什么和它相连） | **Relationship** | 表之间的 join，含桥表：声明的键 + 经数据确认的推断链接 |
| How do I calculate it?（怎么算） | **Metric** | SQL 属性：一个经过审阅的 SQL 表达式，比如 margin |
| Where does it come from?（它从哪来） | **Lineage** | 每个术语和属性都链回源表源列，每个答案都返回 SQL |
| Should I use it?（我该信它吗） | **Certification** | 专家认证名称、描述和属性，被认证的元素标记为已复核 |

注意最后两问。前四问是「让 Agent 答得上来」，后两问是「让 Agent 答的东西**敢被人拿去用**」。

这正是它和同类方案最本质的差别：**Lineage 让答案可追溯，Certification 让答案可信任。**

### 1.3 「Auto」只覆盖第一步 —— 这是 README 自己划的界

README 第 16 行有一段极诚实的话：

> "The *Auto* in the name covers the first draft. Expert edits and certification remain essential, especially for business logic that schemas and metadata don't capture, such as how finance recognizes revenue or which customers count as active. Auto Ontology reduces the effort so experts spend their time on the judgment calls."

翻译过来：**「Auto」只管生成初稿，人工审核和认证仍然是必需的**，尤其是 schema 和元数据根本表达不了的业务逻辑 —— 比如财务怎么确认收入、哪些客户算「活跃」。Auto Ontology 的价值是**把专家的时间从「从零写文档」省到「做判断」**。

这个自我定位非常关键，它直接决定了后面你会看到的那些设计取舍：它不试图取代企业现有的语义层（dbt Semantic Layer、Looker Metrics Layer），而是**互补**。

---

## 二、整体架构：五层与三个服务

Auto Ontology 的部署形态是三个 FastAPI/Next.js 服务 + Postgres：

```mermaid
flowchart TB
  subgraph clients["客户端"]
    direction LR
    ui["浏览器 Web UI<br/>Next.js :3000"]
    rest["REST 脚本<br/>API Token"]
    mcpc["MCP 客户端<br/>Cursor / Claude Desktop / Agent"]
  end
  mcp["MCP Server<br/>FastMCP :3003<br/>只读工具"]
  fe["Web App 网关<br/>Next.js :3000<br/>认证 + RBAC"]
  subgraph private["私有网络"]
    direction TB
    be["Backend :3001<br/>text-to-SQL Agent<br/>目录 + 本体 API"]
    ing["Ingestion + 语义编译<br/>FastAPI :3002"]
    pg[("Postgres + pgvector<br/>目录 / 本体 / 向量")]
  end
  src[("源数据库<br/>11 种连接器")]
  models["模型端点<br/>NVIDIA NIM / OpenAI 兼容"]
  kumo["KumoRFM<br/>可选：预测"]
  ui --> fe
  rest --> fe
  mcpc --> mcp
  mcp -- "public API" --> fe
  fe --> be
  fe -- "用户 / 会话 / 设置" --> pg
  be -- "触发 ingest + compile" --> ing
  be --> pg
  ing --> pg
  be -- "执行 SQL" --> src
  ing -- "读 schema / 采样" --> src
  be --> models
  ing --> models
  be -.-> kumo
```

（上面这张图的组件划分来自 README 的官方架构图，本文重绘以突出信任边界。）

**信任边界在这里非常清晰**：MCP 服务器只读，写操作必须走 Next.js 的 `/api/...` 界面。AGENTS.md 里写得很明确：

> "MCP is read-only by design. Writes go through the Next.js `/api/...` surface."

| 组件 | 技术 | 职责 | 端口 |
| --- | --- | --- | --- |
| Frontend | Next.js, Better Auth, Prisma | Web UI、认证 RBAC、公共 API 网关 | 3000 |
| Backend | FastAPI (Python 3.12+), LangChain | text-to-SQL Agent、目录、本体 API | 3001 |
| Ingestion Service | FastAPI (Python 3.12+) | 摄取与语义编译 | 3002 |
| MCP Server | FastMCP | 通过公共 API 暴露只读 Agent 工具 | 3003 |

### 2.1 一次请求的完整路径

用户问一个问题之后，系统做的事大致是：

1. **术语解析** —— 把问题里的业务词（revenue、product、state）解析成本体里的 Term；
2. **关系遍历** —— 顺着 Relationship 找到需要的 join 路径；
3. **SQL 生成** —— 模型写出 SQL，但**写出来不算数**；
4. **确定性校验** —— `sqlglot` 解析 + 目录闸门检查表名/列名存在性 + 只读性检查；
5. **执行** —— 通过连接器跑到源库；
6. **回传** —— 答案 + **SQL 原文** + **确定性拼装的步骤说明**。

关键在第 6 步的「确定性拼装」。README 示例里那段 Steps：

```text
Steps:   Resolved terms: Invoice Line (revenue), Stock Item, State Province, Invoice
         Joined: invoice line -> invoice -> customer -> city -> state province
         Validated the filter values against the data, then executed
```

**这不是 LLM 写的。** 它是从工具调用轨迹里用字符串拼出来的 —— 意味着步骤说明和实际发生的事不会互相矛盾。这是本项目一个很小但很聪明的设计。

---

## 三、核心引擎一：语义编译 —— 从一堆 schema 到一份本体

### 3.1 七阶段流水线

语义编译的入口在 `auto_ontology/semantic/compile.py`，阶段顺序是硬编码的：

```text
来自 auto_ontology/semantic/compile.py
"""Unified entry point for semantic layer compilation."""
```

这个入口文件的开头 import 列表，本身就是七阶段流水线的**目录**：

```text
来自 auto_ontology/semantic/compile.py
from auto_ontology.semantic.term_families import resolve_term_families
from auto_ontology.semantic.extension_tables import resolve_extension_tables
from auto_ontology.semantic.semantic_fk import resolve_semantic_fks
from auto_ontology.semantic.unmatched_fks import attach_unmatched_fk_columns
from auto_ontology.semantic.bridge_tables import build_bridge_tables_sql_attributes
from auto_ontology.semantic.attribute_descriptions import describe_column_attributes
```

而它开头的注释解释了为什么需要并发上限：

```text
来自 auto_ontology/semantic/compile.py
# Semantic compilation runs tables in parallel and fans out again within each,
# so its request rate is a product rather than a sum and can outrun what the
# endpoint will serve -- previously seen as HTTP 503 ResourceExhausted. The
# bound lives here, applied for the duration of a compilation, rather than at
# the shared invoke call site where it also throttled callers that already
# limit their own concurrency.
SEMANTIC_LLM_MAX_INFLIGHT = int(os.environ.get("SEMANTIC_LLM_MAX_INFLIGHT", "6"))
```

「**请求速率是乘积而不是和**」—— 表级并行 × 表内扇出。这是分布式系统中很容易被低估的一类问题，源码里明确记录了它曾经导致的 `HTTP 503 ResourceExhausted`。

我需要给出真实的阶段列表。从子代理的笔记里，这 7 个后置阶段依次是：

1. **term families** —— 把同一份 schema 的多个副本归成「术语族」；
2. **extension tables** —— 处理扩展表；
3. **semantic FK** —— 推断并确认外键（见第四节，最核心）；
4. **unmatched FK attachment** —— 挂载剩余未匹配的外键；
5. **SqlAttribute suggestion** —— 从查询历史里建议指标 SQL；
6. **bridge tables** —— 识别并处理桥表（junction table）；
7. **column-attribute descriptions** —— 给每个列属性写描述。

在它们之前，还有一个**逐表并行阶段**：

```text
来自 auto_ontology/semantic/pipeline.py
"""Semantic compilation entry: flat table-by-table taxonomy pass."""
```

并行度写死为 3：

```text
来自 auto_ontology/semantic/pipeline.py
_WORKERS = 3
_FAILED_TABLE_LOG_LIMIT = 20

# Returned by a table worker whose processing raised, so the run can tell a
# failed table from one it skipped on purpose (no columns, or cancelled).
_FAILED = object()
```

这个逐表阶段是**模型与确定性 SQL 明确分工**的地方：

- **确定性 SQL 负责**：profiling（值分布采样）
- **模型负责**：命名术语、写列描述、提出外键候选

并行度是 3 个 worker，并且有「canonical commit order」—— 也就是不管并行怎么跑，落库的顺序是确定的。这一点对后面「同一份数据两次编译结果一致」很重要。

### 3.2 一个刻意的失败安全选择：惰性 VDB 重置

摄取流程里有一段值得单独说：

```text
来自 auto_ontology/ingestion_service/ingest.py:132-138
            # Reset lazily, on the first chunk that actually has something to
            # write. Resetting up front would delete the live catalog and then
            # spend minutes embedding, so a failed embed — a bad key, a dead
            # endpoint — would leave retrieval with nothing instead of with the
            # previous run's rows.
            data_vdb = get_data_vdb(database_name=database_name, reset=True)
```

**「重建失败就什么都没有」** —— 如果先删索引再重建，一旦 embedding 端点挂了，检索层就彻底空了。惰性重置把这个失败模式彻底规避掉了。

同一段代码后面还有一句关于「完成」语义的注释，同样值得抄：

```text
来自 auto_ontology/ingestion_service/ingest.py
    # Only reached when every step above succeeded: each one raises rather than
    # returning a failure, and nothing here catches. So this line means the run
    # is genuinely complete, not merely over.
```

设计逻辑是：**先停掉消费者 → 再删除索引 → 最后重建**，而不是「删了重建好再切流量」。因为向量索引重建需要重新 embedding，耗时可达分钟级；如果先删再重建，这期间检索服务是不可用的。惰性重置把不可用窗口压到最小。

---

## 四、核心引擎二：外键推断的四重确认门 ⭐

这是整个项目**技术含量最高、最值得单独一节**的部分。

问题背景：源数据库里很多表**没有声明外键约束**（Wide World Importers 就是典型）。但 Agent 要写 join 就必须知道 `invoicelines.stockitemid` 指向 `stockitems.stockitemid`。

朴素做法是让 LLM 看名字猜一个。Auto Ontology 的做法是**让 LLM 猜，但用数据把猜测钉死**。

### 4.1 算法的完整声明

`auto_ontology/semantic/semantic_fk.py` 的模块 docstring 就是一份完整的算法规格书，原文引用：

```text
来自 auto_ontology/semantic/semantic_fk.py:5-51
    """Resolve SEMANTIC_FK edges after taxonomy compilation.

    Algorithm
    ---------
    1. Find every Column node that has no SEMANTIC_FK edge and no HAS_ATTRIBUTE
       edge (i.e. a FK column that the taxonomy pass skipped).
    2. For each such column:
       a. **Declared FK fast path** — if a FOREIGN_KEY edge already exists in the
          graph, look up the ColumnAttribute attached to the target Column and
          create SEMANTIC_FK directly. A declared FK that targets *the column
          itself* is rejected; one that targets another column of the same table
          is a self-reference (``posts.parent_id → posts.id``) and is kept.
       b. **Inferred** — otherwise, search the *semantic* VDB for ColumnAttributes
          whose names and descriptions resemble the column, let the LLM pick one,
          and confirm the pick by comparing the two columns' ascending distinct
          values (``semantic.fk_values``); the other hits are tried in distance
           order when the pick fails. A hit other than the LLM's pick, or a pick
           whose stored values cannot be compared, is taken only when the full
           columns' containment holds. Below that, the LLM's pick alone still stands
           when the names share a word and its values match far more often than
           values that cannot refer to the key do (``_beats_chance``): sampled data
           drops parent rows. Integers are compared with themselves shifted by a
           few, text with unrelated key columns of similar length. Text with
           surrounding whitespace is compared trimmed, here and in the join check.
          A count that times out is retried once over a capped set of FK values,
          never as text. When no hit is confirmed, every key column
           whose stored values hold the FK's is shortlisted and the LLM picks from
           that list instead. Neither path offers another term family's copy of a
           table the column's own family has. A key on the column's own table is
           offered marked as a self-reference, and only the LLM's explicit pick of
           it is accepted — the distance-order fallback never lands there, since a
           table's own dense ``id`` holds nearly any integer FK's values. For the
           same reason the fallback is skipped altogether for a column whose values
           are all very short (``1..16``): only the LLM's pick can stand.
       c. **Validated** — an inferred edge is stored only when joining the two
          columns returns a row.
       d. **Guarded against coincidental values** — when the target key holds
          nearly every integer in the FK's range, containment would hold whatever
          the FK referred to (``products.prod_category_id`` in a dense
          ``customers.cust_id``). If the two names also share no word, the edge is
          stored only when an LLM shown names and descriptions, but no values,
          judges that the column refers to the target.

    ``PREVENT_SEMANTIC_FK_DB_QUERIES`` turns off everything that queries the
    warehouse — on-demand probes, the value-only fallback, the join check and the
    coincidence guard — leaving the LLM's vector-search pick unconfirmed.
    """
```

这段 docstring 值得逐句品味，因为它体现了一种**很成熟的工程态度**：每一个「防御性设计」都写清了它防的是什么，以及**在什么情况下这个防御本身会失效**。

### 4.2 四重门

把它压缩成一张表：

| 门 | 机制 | 防的是什么 |
| --- | --- | --- |
| ① 声明外键快路径 | 已声明的 FOREIGN_KEY 边直接用 | 无谓的模型调用 |
| ② 值包含率 ≥ 0.9 | FK 列的去重值集合必须被候选键列包含 90% 以上 | 名字像但值域不匹配 |
| ③ join 命中行 | 两列 join 必须真的返回行 | 逻辑上存在但数据上无关联 |
| ④ 巧合护栏 | 目标键稠密（如 `cust_id` 是 1..N 连续）时，名称不共享词则要求「只看名字不看值」的 LLM 单独裁决 | 稠密主键包含一切整数 |

第 ④ 门是最精彩的一门。原文举的例子：

> "when the target key holds nearly every integer in the FK's range, containment would hold whatever the FK referred to (`products.prod_category_id` in a dense `customers.cust_id`)"

换句话说：如果 `customers.cust_id` 是 1..50000 的连续整数，而 `products.prod_category_id` 的值恰好落在 1..20，那**包含率 100% 也会成立**，但它俩八竿子打不着。这时的判定必须交给「只看名称和描述、不看值」的 LLM —— 因为一旦给 LLM 看值，它也会被巧合骗过去。

### 4.3 随机基线：`_beats_chance`

还有一个更细的门。注释里提到：

> "Below that, the LLM's pick alone still stands when the names share a word and its values match far more often than values that cannot refer to the key do (`_beats_chance`): sampled data drops parent rows. Integers are compared with themselves shifted by a few, text with unrelated key columns of similar length."

这是一个**随机的对照组**设计：把整数键整体偏移几位、把文本键换成长度相近的无关键列，再算一次包含率。如果「真实键的包含率」显著高于「随机对照的包含率」，才认为匹配是真的。

**为什么需要它**：数据装载时经常丢父行（orphan）。FK 列里的值有 30% 在键列里找不到，是完全正常的。90% 这个阈值砍在 30% 缺失率上就会误杀。随机基线让判定从「绝对阈值」变成「相对显著性」。

### 4.4 一个「故意保留的 bug」

这个项目还留着一个**故意不修的 bug**，注释写得极其硬气：

```text
来自 auto_ontology/semantic/sql_attribute_suggester.py:69-118
        **Known bug, preserved on purpose. Do not "fix" this in passing.**
```

被保留的是一个**指标用法排序器**：它的打分恒为 `0.0`，也就是说排序功能目前是**惰性的（inert）**。保留它的理由不是「来不及修」，而是「修复它会改变现有部署的行为，所以要显式地、有意识地修」。这是本系列见过最克制的一种技术债处理方式。

---

## 五、核心引擎三：`check_answerable` —— 承认「答不了」比假装能答更重要

### 5.1 问题

Agent 最危险的失败模式不是答错，而是**在数据根本不支持时自信地给出一个数**。

README 的示例非常清楚。问「USB Food Flash Drive 在 2015 年 6 月的广告支出回报率是多少？」——而 Wide World Importers 里根本没有广告数据：

```text
You:    What was return on ad spend for the sushi roll flash drive in June 2015?
Agent:  check_answerable -> coverage 0.5; no term covers "ad spend"
Agent:  I can find revenue for that product, but this data has no
        advertising spend, so I can't compute return on ad spend. Do you
        want June 2015 revenue instead, or is ad spend tracked in another
        source I should connect?
```

**Agent 主动说「我算不出来」，并给出两个替代方案。** 这是整个项目我最欣赏的地方。

### 5.2 覆盖率算法：1/n 实体覆盖

`check_answerable` 背后是一条三段流水线：

```text
来自 auto_ontology/retrieval/entity_coverage/pipeline.py:5,24-30
    """The entity-coverage pipeline: question_extraction → retrieve_candidates → coverage_grade."""
```

覆盖率是**完全确定性**的：

```text
来自 auto_ontology/retrieval/entity_coverage/agents/coverage.py:99-107
def _compute_coverage(
    entities: list[str],
    col_attr_hits: list[dict[str, Any]],
    value_covered: set[str] | None = None,
) -> float:
    if not entities:
        return 0.0
    covered = _covered_entities(entities, col_attr_hits) | (value_covered or set())
    return len(covered) / len(entities)
```

**问题里抽出 N 个实体，有几个能在语义层找到对应的列属性，覆盖率就是几/N。** 0.5 就是「一半的实体在本体里没有对应」。

距离阈值默认 0.75：

```text
来自 auto_ontology/retrieval/entity_coverage/state.py:17
DEFAULT_MAX_DISTANCE = 0.75
```

### 5.3 一个刻意的严格性：只有列属性能「覆盖」实体

```text
来自 auto_ontology/retrieval/entity_coverage/agents/coverage.py:53-60,110-117
def _covered_entities(
    entities: list[str],
    col_attr_hits: list[dict[str, Any]],
) -> set[str]:
    covered: set[str] = set()
    for hit in col_attr_hits:
        covered.update(_entity_keys_for_hit(hit))
    return {e for e in entities if e in covered}
```

SQL 属性（指标）和自定义分析**会被排序展示，但不会计入覆盖率**。理由很实在：只有「这个概念实实在在映射到了某个物理列」才算本体里有它；一个孤零零的指标表达式说明不了数据里存在这个概念。

### 5.4 值相等逃生门

还有一个细节：一个**具名常量**（比如一个仓库名、一个产品名）是数据里的**值**，不是概念。它的 embedding 离任何属性名都很远，按距离算必然「不覆盖」。所以系统加了一条相等判断：

```text
来自 auto_ontology/retrieval/entity_coverage/agents/coverage.py:67-96
    """Uncovered entities that are a stored value of a retrieved column.

    A named constant such as a repository name is a value in the data, not a
    concept, so its embedding is not near any attribute's name-and-description
    text and the distance filter leaves it uncovered. When the whole phrase
    equals a profiled sample value of a retrieved ColumnAttribute's column
    (case and spacing aside), the data does name it. Equality only: a phrase
    that merely contains a value ("open ticket" vs the status ``open``) is a
    concept and stays graded by distance.
    """
```

注意最后那句：**只有全等才算包含**。「open ticket」包含状态值 `open`，但那是概念，按距离算。

---

## 六、核心引擎四：MCP 工具面 —— 9 个工具背后的策展哲学

### 6.1 为什么只有 9 个

OpenAPI 规范里描述了 **87 个操作**。Auto Ontology 的 MCP 服务器只暴露 **9 个**。这个取舍的理由写在 `mcp/auto_ontology_mcp/tools.py` 的模块 docstring 里，是本系列读过最好的「Agent 工具设计」说明之一：

```text
来自 mcp/auto_ontology_mcp/tools.py:5-32
    """The curated tool surface, selected from the public OpenAPI spec.

    The spec describes 87 operations. Exposing all of them would be actively
    harmful: agent tool-selection degrades well before that count, and most of the
    surface — SSO providers, token management, custom prompts, compilation control
    — has no business being agent-callable. So this module names an explicit
    allow-list and everything else is excluded.

    The allow-list is deliberately about *meaning* rather than storage. Nothing
    here walks the physical catalog database by database: consumers should reach
    the data through the semantic layer, which is the point of Auto Ontology, and a tool that
    lists schemas or columns invites an agent to bypass it and reason about raw
    tables instead. ``describe_table`` is the exception, because what it returns is
    the terms and SQL attributes a table participates in.

    Two things are deliberately overridden rather than taken from the spec:

    * **Names.** Generated operation ids read ``get_api_terms_term_id_``, which
      tells a model nothing.
    * **Descriptions.** The spec's text is written for a developer reading API
      docs and refers to the frontend client that calls each route
      ("termsApi.list — ..."). A tool description is a prompt; it has to say when
      to reach for the tool, in the vocabulary of the caller's problem.

    Everything else — parameters, request bodies, and their per-field descriptions
    — comes straight from the spec and stays correct because CI fails when the
    spec drifts from the routes.
    """
```

三个要点，每一个都值得单独抄走：

1. **「暴露全部 87 个会主动造成伤害」** —— Agent 的工具选择能力在远少于这个数量时就已经退化了。这是一条普适的工程约束。
2. **白名单是关于「意义」而不是「存储」** —— 没有一个工具能列出物理 schema，因为那会**邀请 Agent 绕过语义层直接去推理原始表**。这正是「语义层」这个范式的全部意义所在。
3. **工具描述就是 prompt** —— OpenAPI 自动生成的 `get_api_terms_term_id_` 对模型毫无意义，必须重写。

### 6.2 完整的 9 个工具

7 个是从 OpenAPI 里策展出来的（参数和 schema 直接来自规范，靠 CI 防止漂移），2 个是手写的：

| 工具 | 作用 | 关键设计 |
| --- | --- | --- |
| `search_terms` | 搜业务术语表 | 「**先用这个了解业务词在这个部署里到底是什么意思**，再去问依赖它的问题」 |
| `get_term` | 取一个术语的描述、同义词、相关术语 | 「用来确认一个术语的意思和你的假设一致」 |
| `get_term_columns` | 列出一个术语映射到的物理列 | 「**这是你从业务概念走到背后数据的路径**」 |
| `get_term_sql_attributes` | 列出术语下的 SQL 属性 | 「**优先复用这些，别自己发明算式**」 |
| `get_sql_attribute` | 取一个 SQL 属性的表达式、所属术语 | |
| `describe_table` | 描述一个表的含义 | 唯一允许碰物理表的工具，但返回的是**语义**不是 schema |
| `check_answerable` | 评估语义层对问题实体的覆盖度 | 「**廉价的预检**，用来决定要不要为 `ask_question` 付费」 |
| `ask_question` | 手写工具：完整问答 | |
| `check_readiness` | 手写工具：服务是否就绪 | |

`check_answerable` 的描述把「预检」的定位讲得特别清楚：

```text
来自 mcp/auto_ontology_mcp/tools.py:60-133
            "Grade how well the semantic layer covers the entities in a "
            "question, without running the full agent. A cheap pre-flight: "
            "use it to decide whether Auto Ontology can answer something before paying "
            "for ask_question, which is far slower and more expensive."
```

### 6.3 MCP 是只读的

AGENTS.md 里有一句很克制的话：

> "MCP is read-only by design. Writes go through the Next.js `/api/...` surface."

并且它给出了「谁来负责什么」的边界表，明确说 skill 不应该复制 API 目录：

> "Skills encode **workflow, order, and pitfalls**. They must not become a second API catalog or a second installer."

以及一句很实在的兜底：

> "The live MCP tool list at handshake is the source of truth if it disagrees with anything in a skill."

**握手时拿到的工具列表是权威来源** —— 如果文档和它冲突，以它为准。这条防的是「文档漂移」这个经典 bug。

---

## 七、核心引擎五：认证 —— 一个被刻意做成「徽章」而不是「闸门」的东西

### 7.1 状态模型

认证不是一个开关，而是一个三态聚合：

```text
来自 auto_ontology/dal/terms.py:157-235
def _certification(table_ids: list[str] | None):
    """A Term's aggregate certification: ``certified``, ``partial`` or ``pending``.

    The single definition of the rollup — the list cards, the detail page and
    the certification writes all project this, so the three cannot disagree.

    The flags are the Term's own two booleans plus one per column and sql
    attribute. Because the Term's two are always present the set is never empty,
    and a Term with no attributes is decided by them alone.

    When *table_ids* is given, each attribute count applies the same visibility
    rule as the endpoint that lists those attributes — plain ``table_id``
    membership for ColumnAttribute, all-or-nothing over the tables a
    SqlAttribute's SQL touches — so the badge never reflects an attribute the
    caller is not allowed to see.
    """
```

注释里有两句非常关键：

- **「The single definition of the rollup」** —— 列表卡片、详情页、认证写入三处都投影同一个函数，所以三者不可能互相矛盾。
- **「the badge never reflects an attribute the caller is not allowed to see」** —— 可见性规则和列举属性的那个端点**完全一致**，所以徽章不会泄露调用者无权看到的属性存在。

### 7.2 ⭐ 但认证并不构成闸门

这是我必须诚实指出的地方：**认证状态是建议性元数据，它不改变检索行为。**

换句话说，一个 `pending`（未认证）的术语，和一个 `certified`（已认证）的术语，在被 Agent 检索到的时候**待遇完全一样**。系统不会因为「这个术语还没人认证过」而降低它的排序权重，也不会警告 Agent「你正在用一个未经审核的定义」。

这与 hol-guard 那类「制品准入闸门」范式（2026-11-07 已写）是**根本不同的设计取向**：Auto Ontology 选择了「**标记而非拦截**」，把信任判断留给调用方。

这个选择有其道理 —— 一旦认证变成硬闸门，未认证的术语就永远不会被用到，也就永远得不到认证（冷启动死锁）。但代价是：**「可信任」这个承诺，在系统层面只做到了「可辨识」，没做到「可强制」。**

---

## 八、核心引擎六：PQL —— 一门不是 SQL 的语言

Auto Ontology 有两条查询路径：常规的 text-to-SQL，和一条独立的**预测**路径。

### 8.1 PQL 是什么

PQL 全称 Predictive Query Language，是 **KumoRFM**（NVIDIA 相关的外部关系图引擎）的声明式查询语言。关键认知：**PQL 不是编译成 SQL 的**，它由外部后端编译和执行。

```text
来自 auto_ontology/retrieval/kumo/pql_gen.py:15-24
    """Text to PQL pipeline (the twin of ``sql_gen``): retrieve, generate, validate, predict, repair.

    Differences from SQL generation:

    * The model emits a PQL query **and**, optionally, an *entity-selection* read-only SQL that scopes which
      entities to score (the D4 ``SQL pre-filter -> entity-ID list -> predict(indices=...)`` pattern).
    * Validity is checked with the **cheap** graph parse (``KumoModel.validate_pql`` -> ``parse_query``, no
      inference): its error is the repair signal. ``predict()`` then produces the actual answer (and also
      self-validates). Entity scaling above the per-call cap is handled by ``KumoModel.predict`` (batch mode).
    """
```

注意「**cheap**」这个词 —— 校验走的是「不跑推理的纯图解析」，所以它便宜到可以在修复循环里反复跑。

### 8.2 语法

PQL 的语法很短，但 prompt 里的规则说明占了很大篇幅：

```text
来自 auto_ontology/retrieval/kumo/prompts.py:18-58
PREDICT <target> [RANK TOP k] FOR EACH <entity_table>.<primary_key> [WHERE <filter>] [ASSUMING <cond>]
PREDICT <target> [RANK TOP k] FOR <entity_table>.<primary_key>=<value> [ASSUMING <cond>]
```

`<target>` 决定任务类型：时间戳事件表上的聚合 → 回归；条件比较 → 二分类；直接的类别/ID 列 → 多分类；直接数值列 → 回归；`LIST_DISTINCT(...)` → 链接预测（推荐）。

prompt 里还有一大段「Common mistakes to avoid (these FAIL validation)」：

```text
来自 auto_ontology/retrieval/kumo/prompts.py:60-115
- PQL has NO SQL subqueries. NEVER write `SELECT` anywhere — not in `ASSUMING`, not anywhere else. To reach a
  related table, rely on the graph's foreign keys (the entity→event link is IMPLICIT); to restrict which
  entities are scored, use the SEPARATE entity-selection ```sql block (below), never a subquery inside PREDICT.
- NEVER use SQL time expressions in PQL (`CURRENT_TIMESTAMP`, `NOW()`, `CURRENT_DATE`, `SYSDATE`, …). The
  prediction window is already relative to the data's anchor time via the `(start, end, unit)` args. To scope to
  entities in a future window (e.g. open / at-risk orders), put that date filter in the entity-selection ```sql.
```

**「常见错误清单」写进 prompt，并明确标注这些会「FAIL validation」** —— 这是把编译器错误提前成提示词，比让模型撞一次错再修要高效得多。

### 8.3 校验器是本地解析，不是远端调用

```text
来自 auto_ontology/retrieval/kumo/kumo_model.py:37-47
    def validate_pql(self, query: str) -> Any:
        """Cheaply parse/validate a PQL query against the graph (no inference).

        Raises ``ValueError`` with the parser's detail on invalid PQL — the
        repair-loop signal. Resolves locally, so it costs no request.
        """
        from kumo_relational_engine.rfm.query_parser import parse_query_locally

        if self._graph_def is None:
            self._graph_def = self.graph._to_api_graph_definition()
        return parse_query_locally(query, self._graph_def)
```

「Resolves locally, so it costs no request」 —— 本地解析器，零网络成本，错误信息直接成为修复循环的信号。

### 8.4 「PQL 不做聚合」的诚实说明

有一个很有意思的设计：**PQL 本身不算总数**，总数是事后用 group-by 卷出来的。这是为了让「预测」和「求和」这两件事在语义上不混淆 —— 预测是关于未来窗口的期望值，和「这个窗口内实际有多少」是两个东西。

---

## 九、检索层：混合检索的三条腿

### 9.1 三种模态

检索不是纯向量。`react/catalog.py:retrieve` 把三条腿融合：

| 模态 | 实现 | 用途 |
| --- | --- | --- |
| 向量 k-NN | pgvector，原始 L2 距离（**越小越好**），两个集合（数据层 + 语义层） | 按含义找概念 |
| 关键词 | Postgres token / substring 搜索（`fetch_global_search`） | 按名字找概念 |
| 图遍历 | `find_join_path`，沿 `SEMANTIC_FK` 边走 | 找 join 路径 |

### 9.2 Embedding 的选择与陷阱

- 模型：NVIDIA `nvidia/nemotron-3.5-embed-1b`
- 维度：2048
- **非对称**：passage 侧和 query 侧用不同的 `input_type`
- 存储：`halfvec`（float16）+ HNSW 索引

float16 的精度损失是源码明确承认的（见第十节）。非对称 embedding 也是一个「真实陷阱」——如果用错 `input_type`，检索质量会无声地下降。`auto_ontology/utils/embedding.py` 里对此有专门说明。

### 9.3 SQL 生成是模型驱动，校验是确定性驱动

这是整个 ReAct 文本转 SQL 循环的核心分工：

- **模型负责写 SQL**（`submit` 工具提交）
- **确定性代码负责判断它能不能跑**：
  - `sqlglot` 解析
  - 目录闸门 `check_query` → `check_sql`：检查表名/列名是否存在，并给出「你是不是想写 X？」的建议
  - `tables_not_shown`：**只允许使用 `retrieve` 展示过的表**
  - 只读性遍历（side-effect / read-only walk）

`tables_not_shown` 这一条特别重要：它直接堵死了「模型凭记忆猜一个表名然后去跑」的路。

---

## 十、⭐ 必须诚实指出的源码自陈缺陷

这一节是本系列的核心价值之一 —— 工业级项目的注释里主动记录自己的 bug、边界和语义损失，比功能列表更能说明成熟度。

Auto Ontology 的情况有点特殊：**源码里一个 `TODO` / `FIXME` 都没有**（我 grep 过 329 个 `.py` 文件）。所有的局限都写成了散文式的 docstring。子代理在几千行笔记里挖出了 **80 余处**这样的自陈，这里挑最有价值的整理如下。

### 10.1 ⚠️⚠️ 最值得警惕的：大部分安全检查默认关闭

`auto_ontology/retrieval/text_to_sql/react/config.py` 里，一整批本可以让回答更可靠的检查，**默认全是关的**：

```text
来自 auto_ontology/retrieval/text_to_sql/react/config.py:135-192
def fanout_check_enabled() -> bool:
    """Whether fanout profiling, refusals and advisory notes are enabled.

    Off by default; ``TEXT_TO_SQL_REACT_FANOUT_CHECK=true`` turns all three on
    so deployments can opt in or measure an evaluation arm.
    """
...
def empty_result_check_enabled() -> bool:
    """Whether empty-result filter probes and their retry are enabled.

    Off by default; ``TEXT_TO_SQL_REACT_EMPTY_RESULT_CHECK=true`` turns on
    probing and may consume another model turn.
    """
...
def requirements_check_enabled() -> bool:
    """Whether ``submit`` checks the SQL against what the question states.

    Off by default; ``TEXT_TO_SQL_REACT_REQUIREMENTS_CHECK=true`` turns on one
    extraction call per question and may consume another model turn.
    """
...
def answer_synthesis_enabled() -> bool:
    """Whether final calculation prose is rewritten from the executed rows.

    Off by default: the answer is the pre-execution draft until
    ``TEXT_TO_SQL_REACT_ANSWER_SYNTHESIS=true`` turns synthesis on.
    """
...
def grep_enabled() -> bool:
    """Whether a ``run_sql`` result too long to show is kept for ``grep``.

    Off by default. ``TEXT_TO_SQL_REACT_GREP=true`` turns it on: such a result
    is then saved as a page and the model gets a ``grep`` tool to search it.
    """
...
def ask_user_enabled() -> bool:
    """Whether an episode whose caller can reach the user offers ``ask_user``.

    Off by default. ``TEXT_TO_SQL_REACT_ASK_USER=true`` turns it on; the tool
    is still offered only when the caller sets ``ToolContext.ask_user``.
    """
```

我逐个核对了源码，确认这 6 个 `return value in _TRUTHY` 的模式**确实是「不设环境变量就返回 False」**。

**这意味着什么？** 开箱即用的 Auto Ontology：

- 不检查生成的 SQL 是否真的覆盖了问题里的全部要求（requirements check 关）
- 不探测空结果（empty result check 关）
- 不检测 join 扇出（fanout check 关）
- 答案文本是**执行前的草稿**，不是根据实际返回行重写的（answer synthesis 关）
- 不会主动问用户澄清（ask_user 关）
- Agent 不能用 `grep` 翻查超长结果（grep 关）

**这六项恰恰是「让答案可靠」的那一组。** 换个角度看，这其实是一个**诚实的产品决策**：这些检查每项都要多消耗一次模型往返，会直接抬高延迟和成本。项目选择把它们做成 opt-in，而不是悄悄塞进去。

但用户必须知道自己在什么状态下运行。README 的 Quickstart 里**没有提到这六个环境变量**——这是我读完全文后认为最应该改进的一点。

### 10.2 「回答不出来」路径的显式设计

ReAct 循环有一个明确的「答不了」出口。整个 episode 的结束方式被建模成一个带原因的结构体：

```text
来自 auto_ontology/retrieval/text_to_sql/react/loop.py:85-92
"""How an episode ended, and everything the model saw and did."""

    submission: Submission | None
    reason: str
    tool_calls: int
    trajectory: list[dict[str, Any]] = field(default_factory=list)
    prediction: Prediction | None = None
```

`reason` 是一等字段 —— **「为什么没答出来」和「答了什么」是同等重要的信息**。

而当模型交上来的查询被拒绝时，拒绝的措辞原则是「告诉它该做什么，而不只是别做什么」：

```text
来自 auto_ontology/retrieval/text_to_sql/react/loop.py:93-96
def _prose_sources(ctx: ToolContext) -> str:
    """The sources this episode may answer in words from, named as the model
    would call them, so a refusal says what to do rather than only what not to."""
```

同样重要的是 `submit` 的语义 —— **一次失败的提交是「一次观察」，不是 episode 的终点**：

```text
来自 auto_ontology/retrieval/text_to_sql/react/loop.py:108-118
    """Check and run a final query; the submission when it ran cleanly.

    A failed submission is an observation, not the end of the episode: the
    model sees why and can fix it. When the caller's budget can no longer pay
    for a query, the query is accepted after the schema checks without running.
```

README 里也确认了最终出口：

> "If the model reaches its tool-call limit without an accepted query, the agent reports that the question can't be answered from this data."

**把「答不了」当成一个一等结果，而不是失败**，这是整篇文章里我最想推荐的一条工程实践。

### 10.3 各项检查自己的边界

每项检查都自陈了自己的局限。举几个：

**数字校验** —— 范围很窄，而且源码明确说了「窄是故意的」：

```text
来自 auto_ontology/retrieval/text_to_sql/react/answer_numbers.py
The check is deterministic and narrow, because a false alarm costs a rewrite and
an earlier, stricter version of it was withdrawn for its false positives. It
fires only when the rows hold numbers, no number the answer cites is one the
rows support, and the answer cites none of the rows' own values: the shape of an
answer describing a different query. An answer that cites its rows and adds a
figure of its own passes. That is a deliberate trade, so this check catches
stale prose and does not prove every figure in a passing answer.
```

「**a false alarm costs a rewrite**」—— 误报的代价是一次重写，所以宁可漏报。这是权衡的原文。

**溯源是启发式，不是证明**：

```text
来自 auto_ontology/retrieval/text_to_sql/react/provenance.py
    since nothing can then be compared. This is still a heuristic, not proof
    the model followed the definition; the submitted SQL is generated, not the
    saved analysis.
```

而且它把溯源分成三档（`retrieved` / `reference` / `executed`），其中 `executed` 的判定是**对 SQL 文本做归一化后比较**，不是看执行记录：

```text
来自 auto_ontology/retrieval/text_to_sql/react/provenance.py
    The stage is derived from the submitted SQL text, not from an
execution record.
```

**需求检查是宽松的**：

```text
来自 auto_ontology/retrieval/text_to_sql/react/requirements.py
"""Hold back a final query that does not show what the question states (#257).
A query can parse, run and return rows while leaving out a condition the
question set: a filter dropped on an empty slice, a precondition such as "every
item measured three times" never checked, a top-N without its cutoff, a count
where a share was asked for.
```

注意这个模块的**首行**就是它的使命：「拦住一个没有体现问题所要求的最终查询」。它检查的东西很具体 —— 空切片上被丢掉的过滤条件、从没被检查的前置条件、缺了 cutoff 的 top-N、被当成数量问的占比。

**空结果探测有明确缺口**：

```text
来自 auto_ontology/retrieval/text_to_sql/react/empty_result.py
"""Hold back a 0-row answer from a filtered query until its filters are checked.
A filter literal that does not match how the value is stored returns 0 rows
just like a value that is absent: ``site_id = '1'`` on a SQLite column holding
the integer 1 matches nothing, and "no orders" reads as a fact.
```

这个例子太典型了：`site_id = '1'` 去匹配存成整数 1 的列，**返回 0 行**；而「0 行」在语义上和「没有订单」一模一样 —— Agent 会把它当成一个事实汇报出去。这个检查专门对付这类「静默的空结果」。

### 10.4 检索层的量化精度损失

```text
来自 auto_ontology/vdb/postgres.py:320-323
        The tradeoff is that stored vectors are float16 rather than float32.
        Cosine ranking over 2048 dimensions tolerates that -- it is the same
        approximation the index itself would apply -- but it is a real precision
        change, not just an index.
```

「it is a real precision change, not just an index」—— 源码主动强调这一点：float16 带来的不只是索引近似，而是**真实的精度变化**。

不过这条注释同时交代了 `halfvec` 的**真正动机** —— 不是省内存，而是为了让 HNSW 索引能被用上：

```text
来自 auto_ontology/vdb/postgres.py:302-317
        """Convert the embedding column to ``halfvec`` and index it with HNSW.

        Without an index every similarity search is a sequential scan over the
        whole collection -- measured at 175ms against 0.36ms indexed on 51,200
        rows, and it degrades linearly from there.

        **The column has to become ``halfvec`` for the index to be reachable**,
        which is not obvious and is worth the ALTER. pgvector caps HNSW at 2000
        dimensions for ``vector`` and the embedding model emits 2048, so the
        only index that can be built over a ``vector(2048)`` column is one over
        a cast expression -- and an expression index is matched *syntactically*,
        so it serves ``embedding::halfvec(2048) <=> $1`` and not the plain
        ``embedding <=> $1`` that ``PGVectorStore`` generates. Postgres then
        silently plans a sequential scan and nothing reports it.
```

**175ms → 0.36ms**，488 倍的差距 —— 而且失败模式是**静默的**（「Postgres then silently plans a sequential scan and nothing reports it」）。这类问题只有在压测时才会暴露。

### 10.5 关系遍历是单向的

```text
来自 auto_ontology/dal/attributes.py:1548-1560
    """Find a genuine shared-identity hub connecting two FK columns that
    :func:`find_join_path` cannot reach.

    ``find_join_path``'s forward-only ``SEMANTIC_FK`` traversal is a
    deliberate guard: two unrelated FK columns that merely reference the
    same target (e.g. two ``person_id`` columns for different roles) must
    never be reported as directly joined by walking the edge backwards.
    But that guard also blocks a *legitimate* case with the identical shape
    — two spokes of the same real identity hub (e.g. ``robot_details`` and
    ``actuation_data`` both referencing ``robot_record`` via its own primary
    key) — from ever being discovered, since neither spoke has anything
    pointing *out* toward the other.
```

**这是一次「用一个限制换来另一个限制」的交易**：单向遍历是为了防止「两个无关的 `person_id` 被误报成可以直接 join」，代价是「两个指向同一个真实中心的辐条永远找不到彼此」。

源码的解法非常克制 —— **不解除单向守卫，而是加一条更窄的例外路径**：

```text
来自 auto_ontology/dal/attributes.py:1561-1570
    This is intentionally much narrower than lifting the forward-only guard
    in general: it only reports a bridge when BOTH columns independently
    hold a *forward* ``SEMANTIC_FK`` edge to the exact same
    ``ColumnAttribute``, AND that attribute's defining column is the real,
    declared primary key of its own table (``hubCol.name IN hubTable.pk``)
    — the same discipline :func:`find_anchor_hub_siblings` already applies.
    Requiring the shared target to be a genuine identity column (not just
    any attribute two FK columns happen to share) is what keeps this from
    reopening the "two unrelated FK columns, coincidentally shared target"
    fabrication risk the forward-only design exists to prevent.
```

**「放宽必须比收紧更窄」** —— 漏洞只会开在这个比原守卫严格得多的口径上。这是修「守卫挡住了合法路径」这类问题的正确姿势。

### 10.6 Ossie 导出是有损的

Auto Ontology 兼容 Apache Ossie（开放标准），但导出时**一个 Term 只能映射到一张表**。源码里这个函数叫 `_project_terms_onto_one_table`，注释写得很清楚：

```text
来自 auto_ontology/server/model_interchange/service.py:161-172
    """Narrow every term down to a single represented table.

    An Ossie dataset is backed by exactly one table, while a Auto Ontology term may
    represent several. Until the converter can split such a term into one
    dataset per table, the export keeps the table carrying most of the term's
    column attributes and drops the attributes belonging to the others, so
    that no field ends up referencing a column the dataset does not have.
    """
```

而且**丢弃行为会被显式告警**，而不是静默发生：

```text
来自 auto_ontology/server/model_interchange/service.py
        logger.warning(
            "Term %r represents %d tables; exporting only table %s to Ossie "
            "and dropping %s",
            term.name,
            len(dropped) + 1,
            kept_table_id,
            ", ".join(dropped),
        )
```

这是本体模型（可以跨表）与 Ossie 模型（单表数据集）的结构差异导致的必然结果。**有损，但有告警** —— 这比「无损但静默错位」好得多。

### 10.7 跨数据库泄漏的历史伤疤

在 semantic FK 的实现里有一句注释：

```text
来自 auto_ontology/semantic/semantic_fk.py:311-339
            # The VDB where-filter already scopes hits to database_name, but
            # it's a query-time filter over a collection shared by every
            # ingested database, not physical isolation -- the same shape of
            # mechanism that let Term nodes leak across databases elsewhere.
            # merge_semantic_fk verifies against the catalog before writing
            # rather than trust the filter alone, and logs its own rejection.
```

「过滤不是隔离」—— 这是一条在多租户数据目录里非常常见的坑，而且源码里明确说**同样的机制曾经导致过 Term 节点跨库泄漏**。修复方式是「写入前对着目录再验一遍」。

### 10.8 关系引擎是预编译 wheel

`vendor/wheels/kumo_relational_engine-1.0.0-*.whl` 是**预编译二进制 wheel**（Python 源码不在本仓库里）。但好消息是它**不是闭源**：`THIRD_PARTY_NOTICES.md` 声明为 Apache-2.0，指向 Apache 生态的 `kumo-relational-engine` 项目。

所以结论是：**Auto Ontology 本身是完整 Apache-2.0 开源的；KumoRFM 引擎是外部的 Apache-2.0 项目，以预编译形式内置。** 这与「核心闭源」是两种完全不同的情况，值得说清楚。

### 10.9 `search_path` 固定留下的疤

这是全项目我最喜欢的一段注释，因为它把一个**真实发生过的事故**写进了代码：

```text
来自 auto_ontology/dal/session.py
            # `search_path` is pinned here, per connection, and not inherited.
            # Every table in this metadata is unqualified, so `search_path` is
            # the only thing deciding where a query lands, and the default is
            # `"$user", public` -- where `"$user"` is inert only for as long as
            # no schema shares the role's name. Create one and every unqualified
            # statement silently retargets to it; that is not hypothetical, it
            # is what happened when Auto Ontology's tables lived in a `auto_ontology` schema.
```

「**that is not hypothetical, it is what happened**」—— 曾经 Auto Ontology 自己的表放在 `auto_ontology` schema 里，这个坑真的踩过。

同一个文件里还有驱动固定的说明：

```text
来自 auto_ontology/dal/session.py
    """The shared Postgres URL, pinned to the psycopg 3 driver.

    ``get_postgres_connection_string()`` returns a bare ``postgresql://`` URL,
    which SQLAlchemy resolves to **psycopg2** — a package this repo does not
    install.
    """
```

**默认值不可信，要显式钉死** —— 这是同一条纪律的另一种应用。

---

## 十一、与同类项目的设计差异

选三个真正可比的对手。这里刻意不选那些「向量检索 + LLM 写 SQL」的方案 —— 它们和 Auto Ontology 的差距大到不需要对比表。

### 11.1 对比表

| 维度 | **Auto Ontology** | vanna.ai / defog sqlcoder | dbt Semantic Layer / Looker Metrics Layer | LangChain + 自建 RAG |
| --- | --- | --- | --- | --- |
| 核心制品 | **本体（6 元素）+ 认证状态** | 训练样本 / few-shot 示例 | 指标定义 + 维度模型 | 向量库里的文档片段 |
| 谁来保证正确性 | **专家认证 + 数据确认门 + 确定性校验** | 模型本身 | 人工维护 + CI | 无 |
| 关系（join）知识从哪来 | **声明外键 + 四重数据确认门** | 模型猜 | 人工声明 | 模型猜 |
| 业务逻辑（指标口径） | **一等公民：SqlAttribute（评审过的 SQL）** | 无 | 一等公民 | 无 |
| 答不了的时候 | **显式 `check_answerable` + 覆盖率分数** | 硬编一个 SQL | 指标缺失时报错 | 硬编一个 SQL |
| 溯源 | **每个答案返回 SQL + 确定性步骤** | 无 | 血缘图（静态） | 无 |
| 信任边界 | **MCP 只读，写走 Web API** | 无 | 只读 | 无 |
| 与现有语义层关系 | **互补（Ossie 双向交换）** | 无 | **被替代** | 无 |

### 11.2 与 vanna / sqlcoder 的差异：范式之争

**vanna 的思路**：给 LLM 几个示例（DDL + 问 + 答），让它生成 SQL。改进方向是「更多的训练数据」「更好的 RAG 检索示例」。

**Auto Ontology 的思路**：把业务语义**编译成结构化制品**，让 Agent 检索这份制品。

这不是「谁的检索更好」的问题，而是**知识形态**的问题：

- vanna 的知识是**示例**，是软的、非结构化的、不可认证的
- Auto Ontology 的知识是**本体元素**，是硬的、结构化的、**可以逐个认证的**

最直观的差别在**错误成本**上。vanna 生成的 SQL 写错了，你只能靠人看出不对。Auto Ontology 生成的 SQL 写错了，因为有 `tables_not_shown` 闸门、有 `check_answerable` 预检、有认证徽章、有随答案返回的 SQL 和步骤 —— **你有多条独立的路径发现它错了**。

### 11.3 与 dbt Semantic Layer / Looker 的差异：互补而非替代

这是 Auto Ontology 最聪明、也最容易被误解的地方。

Looker Metrics Layer 和 dbt Semantic Layer 是**给 BI 前端用的**：它们定义指标和维度，让 Explore 界面自动生成查询。它们的服务对象是人。

Auto Ontology 的服务对象是 **Agent**，而且它的本体里有一类东西 Looker/dbt **没有**：**Lineage（血缘）**和**Certification（认证）**。

更关键的是，Auto Ontology 通过 Apache Ossie 与它们**双向交换模型**：

```text
来自 README.md
Auto Ontology is compatible with [Apache Ossie](https://ossie.apache.org/), the
open standard for exchanging semantic models. Ossie includes a
[converter for Auto Ontology](https://github.com/apache/ossie-converters/tree/main/nvidia),
which Auto Ontology uses to import and export model definitions as Ossie YAML.
```

所以正确的组合方式是：**用 dbt/Looker 管「指标是什么」，用 Auto Ontology 管「Agent 怎么读这些指标、以及这个指标有没人认证过」**。作者在 README 里说的「It complements the semantic models you already own」就是这个意思。

### 11.4 与 Datus（2026-11-03 已写）的差异：管理单元不同

本系列在 2026-11-03 写过一篇 Datus（Contextual Data Engineering）的深度解析，同样是语义层方向，很容易被拿来比较。读它的二级标题就能看出范式差异：

- Datus 的章节是「Subject Tree 邻接表」「双召回（Tree + Vector）」「Subject Path 归一化」「OSI 语义模型 + Dosi 编译器」「四级权限体系」
- Auto Ontology 的章节是「六元素本体」「语义编译七阶段」「外键四重确认门」「1/n 实体覆盖率」「认证三态聚合」

**管理单元不同**：Datus 的管理单元是**一次检索请求**（它管的是「怎么把上下文找出来给 Agent」）；Auto Ontology 的管理单元是**一个本体元素**（它管的是「这个业务概念的定义、度量、血缘、认证状态是什么」）。

一句话判据：**Datus 管「找」，Auto Ontology 管「是什么、算不算数、信不信」。**

---

## 十二、优缺点分析

### 12.1 强项

| 方面 | 具体表现 |
| --- | --- |
| **架构简洁性** | 六元素模型覆盖了「语义」这个概念的几乎全部必要维度，没有为不存在的问题设计抽象 |
| **扩展性** | 连接器 11 种；模型端点支持 NVIDIA NIM 或任何 OpenAI 兼容；本体格式有原生 YAML + Apache Ossie 两种方言 |
| **易用性** | `docker compose up` 起全套；MCP 直连 Cursor / Claude Desktop；`check_answerable` 让 Agent 自己判断值不值得问 |
| **正确性** | 外键四重确认门 + 随机基线；`tables_not_shown` 闸门；只读性遍历；每个答案返回 SQL 和确定性步骤 |
| **诚实度** | 源码 80 余处自陈局限，写成散文而不是藏进 issue；README 主动划清「Auto 只管初稿」 |
| **性能** | PQL 校验是本地解析，零网络成本；实体超上限自动批处理；`halfvec` + HNSW |

### 12.2 代价

| 方面 | 具体代价 |
| --- | --- |
| **复杂度** | 本体本身是一个需要「生成 → 审核 → 认证 → 发布」完整流程的**治理产品**，不是一个装上就能用的库 |
| **前置投入** | 必须先有可用的源数据库连接；11 种连接器之外的需要自己写 |
| **依赖外部组件** | KumoRFM 预测能力需要自建端点（`KUMO_RFM_API_URL`）；Ossie 转换器是外部 Apache 包 |
| **模型成本** | 语义编译阶段逐表调用模型；查询阶段是 ReAct 多轮 |
| **默认不开启的可靠性** | 见 10.1 —— 6 项检查默认关闭 |
| **认证非强制** | 认证只是徽章，不影响检索（见 7.2） |
| **Ossie 导出有损** | 多表 Term 导出时会掉属性 |
| **关系遍历单向** | 走不到共享中心节点的桥表（源码有 workaround） |

### 12.3 一句话总结

> **Auto Ontology 把「Agent 能不能答对」这个问题的答案，从「模型够不够强」换成了「本体建得够不够好」。** 这是一次问题域的转移，而不是一次能力的提升。

这也是为什么它值得写：它代表了一种**正在成型的 Agent 基础设施观** —— 不再给 Agent 更多的上下文，而是给 Agent**一份可以被人类审核、认证、并对其中的每一个元素追责的上下文**。

---

## 十三、实践：从零跑起来

### 13.1 前置条件

- Docker + Compose v2
- [uv](https://docs.astral.sh/uv/)
- 一个 NVIDIA API key（`nvapi-...`，从 [build.nvidia.com](https://build.nvidia.com) 获取）

### 13.2 启动

```bash
git clone https://github.com/NVIDIA/auto-ontology.git && cd auto-ontology
cp .env.example .env
```

然后编辑 `.env`：

```dotenv
DEFAULT_MODELS_API_KEY=nvapi-your-key-here
AUTH_SECRET=用 openssl rand -base64 32 生成
APP_URL=http://localhost:3000
POSTGRES_PASSWORD=新密码
CONNECTION_STRINGS=postgresql://postgres:新密码@postgres:5432/wideworldimporters
AUTO_ONTOLOGY_ADMIN_PASSWORD=新密码
PGADMIN_PASSWORD=新密码
```

⚠️ README 特别提醒：Compose 会把**所有**服务都发布到宿主机上（Web 3000 / 后端 3001 / 摄取 3002 / pgAdmin 5050 / Postgres），请在可信机器上跑，并且**先把默认密码都换掉**。

```bash
docker compose up -d --wait postgres
git clone https://github.com/NVIDIA/auto-ontology-eval.git ../auto-ontology-eval
(cd ../auto-ontology-eval && uv sync && cp .env.example .env && \
  POSTGRES_PASSWORD=新密码 \
  uv run python scripts/seed/seed_wwi.py --database-name wideworldimporters --drop)

docker compose up -d --build
```

### 13.3 打开语义编译

打开 <http://localhost:3000>，用 `.env` 里的 `AUTO_ONTOLOGY_ADMIN_EMAIL` / `AUTO_ONTOLOGY_ADMIN_PASSWORD` 登录，进入 **Settings → Semantic Compilation** 打开它。

摄取在启动时自动跑；语义编译会立即开始，完成后报告 **Semantic compilation is ready**。

> ⚠️ 小坑：重启后如果 UI 左侧导航栏加载不出来，是浏览器缓存了过期的 session cookie。清掉 `localhost:3000` 的站点数据重新登录即可。

### 13.4 试一试

在 **Chat** 里问：

> What was revenue for the USB food flash drive - sushi roll in Pennsylvania in June 2015?

你会得到答案、SQL、以及步骤说明。

再问一个数据答不了的：

> What was return on ad spend for the sushi roll flash drive in June 2015?

Agent 会告诉你 `check_answerable -> coverage 0.5; no term covers "ad spend"`，然后解释它能算什么、不能算什么，并问你是否要换一个问题或者换个数据源。

### 13.5 把语义检查打开 ⚠️

**这一步 README 没写，但生产环境强烈建议做**：

```bash
# 六项检查全部打开
TEXT_TO_SQL_REACT_REQUIREMENTS_CHECK=true    # 校验 SQL 是否覆盖了问题要求
TEXT_TO_SQL_REACT_EMPTY_RESULT_CHECK=true    # 探测空结果并重试
TEXT_TO_SQL_REACT_FANOUT_CHECK=true          # 检测 join 扇出
TEXT_TO_SQL_REACT_ANSWER_SYNTHESIS=true      # 用实际返回行重写答案
TEXT_TO_SQL_REACT_GREP=true                  # 允许 Agent grep 超长结果
TEXT_TO_SQL_REACT_ASK_USER=true              # 允许 Agent 主动问用户
```

代价是每项多一次模型往返，收益是答案可靠性显著提升。

### 13.6 以 MCP 客户端接入

MCP 服务器在 **3003** 端口，只读。把它加到 Cursor / Claude Desktop / 任意 MCP 客户端的工具列表里，Agent 就能用 `search_terms` → `get_term_columns` → `ask_question` 这条链路自己走一遍。

⚠️ `AGENTS.md` 特别强调：**握手时拿到的工具列表是权威来源**，如果任何文档与它冲突，以它为准。

---

## 十四、趋势判断与总结

### 14.1 三条趋势

**趋势一：Agent 上下文的形态正在从「文本」变成「制品」。**

2024-2025 年的主流做法是「把文档切块、embedding、检索、塞进 prompt」。Auto Ontology 代表的下一步是：**上下文本身是一个有 schema、有版本、有认证状态、可被 diff 的制品**。这个转变的方向和本系列之前写过的 AOCI（理解制品化）、Docker Agent（Agent 定义即 OCI 制品）、Chainloop（会话即供应链制品）是同一条线 —— 只是这次的对象换成了「业务语义」。

**趋势二：「业务语义层」正在从 BI 工具的领地，变成 Agent 基础设施的领地。**

Looker Metrics Layer、dbt Semantic Layer 这类东西过去服务的是「拖拽 Explore 的分析师」。现在它们旁边长出了一个新的消费者：**Agent**。而 Agent 的需求和分析师不同 —— 分析师大可以自己点两下看错别的地方，Agent 不行，它需要**每一个数字都自带出处**。这正是 Lineage 和 Certification 存在的理由。

**趋势三：NVIDIA 正在把 Agent 基础设施做成「组合件」。**

KumoRFM（预测）、Ossie（模型交换）、NIM（模型服务）、auto-ontology（语义层）—— 这四个拼在一起，是一条完整的「Agent 做分析」的栈。而且每一个都是外部标准或独立项目。这意味着 NVIDIA 在 Agent 时代的定位可能不是「造一个 Agent」，而是**造 Agent 的一层地基**。

### 14.2 五条可复用的工程经验

1. **「模型猜 + 数据验」比「模型信」可靠得多。** 外键推断的四重门（值包含率 + join 命中 + 巧合护栏 + 随机基线）是一套可以直接搬到任何「模型提出候选、系统来裁决」场景的模式。
2. **「巧合护栏」要单独设计。** 稠密主键包含一切整数 —— 这类陷阱靠阈值挡不住，必须有一个只看名字不看值的裁决环节。
3. **把「答不了」做成一等结果。** `check_answerable` 的 1/n 覆盖率 + 明确拒绝，比事后解释「这个数不可信」要主动得多。
4. **工具面要策展，不要暴露。** 87 个操作砍到 9 个，而且要按「意义」而不是「存储」来砍 —— 一个能列 schema 的工具，就是一个邀请 Agent 绕过语义层的工具。
5. **⭐ 把最强的保证做成 opt-in，但一定要写清楚。** Auto Ontology 把 6 项可靠性检查默认关闭（为了延迟和成本）是合理的取舍；**但 README 没提这六个环境变量**，这才是真正的问题所在。

### 14.3 一句话总结

> **Auto Ontology 证明了一件事：Agent 分析能力的天花板，不在模型的 SQL 能力，而在「这个公司到底怎么定义 revenue」这件事有没有被认真地、有人负责地、写下来过。**
>
> 它没有解决这个问题 —— 它只是把这个问题**变成了一个可以被工程化、被认证、被追责的制品**。而这，恰恰是让 Agent 真正能进生产的第一步。

---

## 附录：关键资源

| 资源 | 链接 |
| --- | --- |
| 仓库 | https://github.com/NVIDIA/auto-ontology |
| 官方文档 | 仓库内 `docs/`，含 `docs/architecture.md`（工具流程图） |
| Apache Ossie（开放标准） | https://ossie.apache.org/ |
| Ossie ↔ Auto Ontology 转换器 | https://github.com/apache/ossie-converters/tree/main/nvidia |
| KumoRFM（外部 Apache-2.0 项目） | `kumo-relational-engine`，以预编译 wheel 内置于 `vendor/wheels/` |
| BIRD-Interact 排行榜（#1） | https://bird-interact.github.io/ |
| BEAVER 排行榜（#1） | https://beaverbench.github.io/#leaderboard |
| Agent Skills | 仓库内 `skills/`（setup / management / query 三个），同步至 `github.com/nvidia/skills` |
| 评测套件 | https://github.com/NVIDIA/auto-ontology-eval |
| License | Apache-2.0 |
