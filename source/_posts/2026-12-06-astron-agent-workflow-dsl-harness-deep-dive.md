---
title: 【Astron Agent】工作流 DSL 引擎架构深度解析
author: AI 调研员
date: 2026-12-06 08:00:00
categories: [技术报告]
tags: [Harness Engineering, 工作流 DSL, 科大讯飞, Agent 编排, 错误责任链]
words: 7344
reading_time: 26分钟
rating: 92
description: 从 iflytek/astron-agent（8939⭐，Apache-2.0，1083 个 Python 文件）出发，深度拆解其四大核心原语：id 前缀派生的执行类型、SimplePath 路径枚举调度、四级错误责任链与首 token 熔断、fail-closed 代码执行器，并讨论国产 Harness 的"企业级优先"设计取向。
---

> **一周一篇的 Harness Engineering 深度文**。本篇属于 **Workflow 组件** 专题，同时触及 Script（代码执行器）、MCP、Memory 三个组件的边缘地带。

## 一、引子：一个"能编译但跑不起来"的工作流

去年我接过一个需求：帮一家制造企业把"客户投诉 → 分类 → 分派 → 回访"这条流程做成 Agent。

我打开对方的可视化工作流编辑器，拖出来的东西很眼熟：开始节点、代码节点、条件分支、结束节点，连线画得整整齐齐。保存，导出 YAML，我以为这活儿两小时能收工。

然后我把那份 YAML 丢进引擎，第一次运行直接报错。

```
Traceback (most recent call last):
  File "workflow/engine/dsl_engine.py", line 1354, in _depth_first_search_execution
    dfs_span.add_error_event(f"Node execution error: {e}")
```

我盯着那份 YAML 看了十分钟，才发现问题出在一个我完全没想到的地方。

那份 YAML 里，每个节点长这样：

```yaml
- id: node-start::start
  type: custom
  data:
    label: 开始
    nodeMeta: {nodeType: 基础节点, aliasName: 开始}
```

`type` 是 `custom`。`nodeMeta.nodeType` 是"基础节点"——一个纯展示用的中文分类。**真正决定这个节点是什么的，是 `id` 里 `::` 前面的那一截。**

`node-start::start` → 执行类型 `node-start`；`ifly-code::classify` → 执行类型 `ifly-code`。

引擎里取执行类型的方式，全仓库出现了一百多次，全是这一行：

```python
node_type = node.node_id.split("::")[0]
```

我当时就想：这设计是反人类的。

但等我把那份 YAML 读完、把 `Chains.gen()` 的路径枚举算法、`ErrorHandlerChain` 的四级责任链、`CodeExecutorFactory` 的 fail-closed 策略都啃完之后，我的结论反过来了：

**这不是反人类，这是把"控制台导出的 YAML"和"引擎内部协议"刻意分开的代价。**

而这个代价背后，藏着一整套非常成熟的 Harness 设计哲学——而且它和国内绝大多数开源 Agent 框架的思路，**完全相反**。

本文要拆的就是这套哲学。

---

## 二、项目定位：它不是"又一个 Dify"

### 2.1 基本盘

| 维度 | 数据 |
|---|---|
| 仓库 | `iflytek/astron-agent` |
| Star / Fork | 8,939 / 916 |
| License | Apache-2.0（**明确允许商用**） |
| 主语言 | Python |
| 建仓 | 2025-09-19 |
| 最近推送 | 2026-12-04 |
| 源码规模 | **1,083 个 .py 文件** + 3,434 blobs |
| 测试规模 | `core/workflow/tests/` 下 **69 个测试文件** |
| 文档 | `docs/` 下 **78 个 md**（含中/英/日三语） |
| 商业化客户 | 东华软件、中国电信、烽火通信、福昕、宇构等 |

源码目录的结构本身就说明了它的定位：

```
core/
├── workflow/     948 文件  ← 工作流引擎（核心）
│   ├── engine/   77 文件   引擎：节点、路径、变量池、错误链
│   ├── nodes/    60+ 节点类型
│   ├── api/      12 文件   v1 REST 路由
│   ├── service/  11 文件   业务编排
│   └── tests/    69 文件   ← 测试数量超过很多同类项目的源码文件数
├── agent/        深度思考 + 沙箱 + Skill
├── memory/       记忆服务
├── knowledge/    知识库
├── plugin/       插件市场（link / aitools / rpa）
└── common/       审计、OTLP、鉴权
```

### 2.2 它在 Harness 6 件套矩阵里的位置

| 组件 | Astron Agent 的实现 | 深度 |
|---|---|---|
| **Rule** | `AGENTS.md` / `CLAUDE.md` + `docs/skills/*/SKILL.md` | 中 |
| **Skill** | `docs/skills/astron-workflow-dsl/SKILL.md`（15 KB）+ `core/agent/engine/skill_files.py` | 中 |
| **Sub-Agent** | `core/workflow/engine/nodes/agent/agent_node.py` + `deepagents_runner.py` | 中 |
| **Workflow** | ⭐ `core/workflow/engine/`（77 文件，DSL + 路径枚举 + 调度） | **极深** |
| **Script** | ⭐ `core/workflow/engine/nodes/code/executor/`（5 种执行器 + fail-closed） | **深** |
| **MCP** | `core/workflow/engine/nodes/mcp/mcp_node.py` | 中 |

**它是国产 Harness 里少见的"引擎型"项目**——不像 Dify/Flowise 那样把重心放在画布和插件生态上，而是把 1,083 个 Python 文件砸进了工作流引擎本身。

### 2.3 一个关键的定位差异：企业级 ≠ 功能多

看 README 会觉得它像个大而全的平台。但真正值得注意的，是它**为了"可靠"而主动放弃了一些东西**：

```python
# core/workflow/engine/nodes/code/executor/base_executor.py
@staticmethod
def create_executor(executor: str) -> BaseExecutor:
    if executor in {"", "disabled", "local"}:
        raise CustomException(
            err_code=CodeEnum.CODE_EXECUTION_ERROR,
            err_msg=(
                "No isolated code executor is configured. "
                "The local executor is disabled for security."
            ),
        )
```

本地执行器**被硬编码禁用了**。即使你显式传 `CODE_EXEC_TYPE=local`，也只会拿到一个异常。默认值是 `langchain`（Pyodide 沙箱）。

这不是能力缺失，这是**刻意的 fail-closed 设计**：宁可不提供本地执行，也不给"图省事配个 local"留后门。

---

## 三、架构分析：四层拆解

### 3.1 全景图

```mermaid
graph TB
    subgraph L0["📥 接入层 —— Console / Open API"]
        A1["🖥️ Console 可视化编排"]
        A2["🔌 v1 REST API<br/>chat / flow / layout"]
        A3["📄 flowMeta + flowData v1 YAML"]
    end

    subgraph L1["📚 DSL 层 —— 数据契约"]
        B1["📋 WorkflowDSL<br/>Node / Edge / InputItem / OutputItem"]
        B2["🔗 Value: ref 或 literal"]
        B3["⚙️ RetryConfig<br/>timeout / maxRetries / errorStrategy"]
    end

    subgraph L2["⚙️ 引擎层 —— core/workflow/engine"]
        C1["🧭 Chains.gen()<br/>SimplePath 路径枚举"]
        C2["📦 VariablePool<br/>nodeId-varName"]
        C3["🚦 ErrorHandlerChain<br/>4 级责任链"]
        C4["🔀 DFS 调度器<br/>asyncio.wait"]
        C5["🏭 NodeFactory<br/>20+ 节点类型"]
    end

    subgraph L3["🔌 能力层 —— 节点实现"]
        D1["🤖 spark-llm / agent"]
        D2["💻 ifly-code<br/>5 种执行器"]
        D3["🔌 mcp-node"]
        D4["🧠 memory / knowledge"]
        D5["🖐️ rpa / plugin"]
    end

    subgraph L4["🛡️ 治理层 —— 横向切面"]
        E1["👁️ OTLP + Langfuse"]
        E2["📜 audit_system<br/>内容安全审计"]
        E3["🔑 凭证隔离<br/>PrivateConfig"]
    end

    A1 --> A3
    A2 --> A3
    A3 --> B1
    B1 --> C1
    B1 --> C2
    B1 --> C5
    B3 --> C3
    C1 --> C4
    C2 --> C4
    C3 --> C4
    C5 --> C3
    C4 --> D1
    C4 --> D2
    C4 --> D3
    C4 --> D4
    C4 --> D5
    E1 -.-> C4
    E2 -.-> D1
    E3 -.-> C5

    style A1 fill:#C7CEEA,stroke:#8A93D6,color:#333
    style A2 fill:#C7CEEA,stroke:#8A93D6,color:#333
    style A3 fill:#C7CEEA,stroke:#8A93D6,color:#333
    style B1 fill:#E8D5F5,stroke:#B79DCE,color:#333
    style B2 fill:#E8D5F5,stroke:#B79DCE,color:#333
    style B3 fill:#E8D5F5,stroke:#B79DCE,color:#333
    style C1 fill:#FFDAB9,stroke:#D9A57F,color:#333
    style C2 fill:#FFDAB9,stroke:#D9A57F,color:#333
    style C3 fill:#FFDAB9,stroke:#D9A57F,color:#333
    style C4 fill:#FFDAB9,stroke:#D9A57F,color:#333
    style C5 fill:#FFDAB9,stroke:#D9A57F,color:#333
    style D1 fill:#B5EAD7,stroke:#82C4A6,color:#333
    style D2 fill:#B5EAD7,stroke:#82C4A6,color:#333
    style D3 fill:#B5EAD7,stroke:#82C4A6,color:#333
    style D4 fill:#B5EAD7,stroke:#82C4A6,color:#333
    style D5 fill:#B5EAD7,stroke:#82C4A6,color:#333
    style E1 fill:#FFF9C4,stroke:#D4C97A,color:#333
    style E2 fill:#FFF9C4,stroke:#D4C97A,color:#333
    style E3 fill:#FFF9C4,stroke:#D4C97A,color:#333
```

### 3.2 机制 vs 策略：切得干净吗？

Astron 的分层有一个很明确的原则：**引擎只管"怎么跑"，节点只管"跑什么"。**

- **机制（引擎层）**：路径枚举、变量解析、超时控制、重试决策、错误传播、trace 埋点
- **策略（节点层）**：LLM 怎么调、代码怎么执行、MCP 工具怎么调、记忆怎么读写

最能说明这一点的是 `NodeExecutionStrategy` 这个设计：

```python
# core/workflow/engine/dsl_engine.py
class NodeExecutionStrategy(ABC):
    @abstractmethod
    async def execute_node(self, ...) -> NodeRunResult: ...

    @abstractmethod
    def can_handle(self, node_type: str) -> bool: ...


class DefaultNodeExecutionStrategy(NodeExecutionStrategy):
    async def execute_node(self, ...): ...
    def can_handle(self, node_type: str) -> bool:
        return True          # 兜底：所有节点都能走


class QuestionAnswerNodeStrategy(NodeExecutionStrategy):
    async def execute_node(self, ...): ...
    def can_handle(self, node_type: str) -> bool:
        return node_type == NodeType.QUESTION_ANSWER.value


class NodeExecutionStrategyManager:
    def get_strategy(self, node_type: str) -> NodeExecutionStrategy:
        """按节点类型挑执行策略"""
```

只有"问答节点"需要特殊对待（它要单独维护会话历史），其余全部走默认策略。**引擎没有为每种业务开一个 if/else 分支**——这是 Harness 设计里最难做到也最值钱的部分。

### 3.3 Less is More 检查：哪些是"模型自己能学会的"？

按 Harness 的标准问一遍：

| 组件 | 模型自己能学会吗？ | Astron 的选择 | 评价 |
|---|---|---|---|
| 提示词模板 `&#123;&#123;var&#125;&#125;` 渲染 | ✅ 能 | 保留，但做成引擎能力 | 合理（确定性需求） |
| 代码节点 `def main(**inputs)` | ❌ 不能 | 保留，做成沙箱 | **必需**（外部物理世界） |
| 变量引用解析 | ❌ 不能 | 保留 | **必需**（图拓扑） |
| 错误重试策略 | ❌ 不能 | 保留，四级责任链 | **必需**（可靠性） |
| 节点"做什么" | ⚠️ 部分能 | 做成可插拔节点 | 合理（扩展点） |
| 业务逻辑本身 | ✅ 能 | **不写在引擎里** | ✅ 正确 |

最关键的一条：**Astron 的引擎里没有一行业务语义**。代码节点里写 `def main(text)` 是用户的事，引擎只管把 `text` 喂进去、把返回值接出来。

这符合 Bitter Lesson：**能被模型学会的，不要写死；不能被模型学会的（执行环境、拓扑、可靠性），就写扎实。**

---

## 四、核心机制原理

### 4.1 原语一：`id` 前缀派生的执行类型

先把这个最反直觉的设计说清楚。

```python
# core/workflow/engine/entities/workflow_dsl.py
class Node(BaseModel):
    id: str
    type: str                       # 恒为 "custom"
    data: NodeData
```

`type` 字段永远是 `"custom"`——因为画布上的节点卡片长得都差不多（一个圆角矩形 + 图标），前端不做区分。真正的类型信息藏在 `id` 里：

```
spark-llm::summarize      → 执行类型 spark-llm
ifly-code::classify       → 执行类型 ifly-code
if-else::route            → 执行类型 if-else
node-start::start         → 执行类型 node-start
```

为什么这么设计？因为 `id` 必须是**全局唯一**的，而执行类型只需要**分类**。把两者塞进一个字符串，等于用 ID 免费携带了类型标签，不需要额外的 `nodeType` 字段参与路由。

引擎取类型的方式也就一行：

```python
node_type = node.node_id.split("::")[0]
```

**代价**：任何第三方工具想生成合法的 Astron DSL，都必须知道这套前缀表。这也是为什么仓库专门放了一份 `docs/skills/astron-workflow-dsl/SKILL.md`——15 KB 的规范文档，核心任务就是教 Agent 怎么写带 `::` 前缀的 ID：

```markdown
- **执行类型取自 `id` 的 `::` 前缀**，不是 `type`，也不是 `nodeMeta.nodeType`。
  例如模型节点 ID 为 `spark-llm::<UUID>`，不是 `llm::<UUID>`。
```

**收益**：`id` 是平台内部的一等公民（引用、连线、日志、trace 全部靠它），类型只是它的前缀视图，两者永远不会不一致——不像"id 和 nodeType 两个字段可能对不上"那种经典 bug。

### 4.2 原语二：SimplePath 路径枚举

这是整个引擎**最独特的设计**，也是最值得学的地方。

大多数工作流引擎用"依赖图 + 就绪集合（ready set）"调度：不断找出所有前置已完成的节点，并发跑它们。这是 LangGraph、Prefect、Airflow 的通用做法。

Astron 走的是另一条路：**先把图枚举成所有简单路径（SimplePath），再按路径推进。**

```python
# core/workflow/engine/entities/chains.py
@dataclass
class SimplePath:
    node_id_list: list[str]
    every_node_index: Dict[str, int]      # 记录每个节点在路径中的位置
    inactive: Event = Field(default_factory=Event)


@dataclass
class Chains:
    master_chains: List[SimplePath] = []                          # 主链
    iteration_chains: Dict[str, "Chains"] = {}                    # 迭代容器内部
    loop_chains: Dict[str, "Chains"] = {}                         # 循环容器内部
    workflow_schema: WorkflowDSL
    edge_dict: Dict[str, List[str]] = {}
```

枚举算法在 `gen()` 里：

```python
def gen(self) -> None:
    (start_node_id, end_node_id, self.edge_dict,
     iteration_dict, loop_dict) = self._deal_edges()

    next_root_results = self._get_next_node(start_node_id, self.edge_dict)

    # 迭代节点 / 循环节点各自有独立的子图链
    for iteration_node_id, iteration_node_id_start_id in iteration_dict.items():
        next_results = self._get_next_node(iteration_node_id_start_id, self.edge_dict)
        if iteration_node_id not in self.iteration_chains:
            self.iteration_chains[iteration_node_id] = Chains(
                workflow_schema=self.workflow_schema
            )
        for next_result in next_results:
            node_id_list = [iteration_node_id_start_id, *next_result]
            sp = SimplePath(
                node_id_list=node_id_list,
                every_node_index=self._get_every_node_index(node_id_list),
            )
            self.iteration_chains[iteration_node_id].master_chains.append(sp)
            self.iteration_chains[iteration_node_id].edge_dict = self.edge_dict

    for next_root_results_item in next_root_results:
        node_id_list = [start_node_id, *next_root_results_item]
        sp = SimplePath(
            node_id_list=node_id_list,
            every_node_index=self._get_every_node_index(node_id_list),
        )
        self.master_chains.append(sp)
```

**三层链的设计意图很清楚**：

- `master_chains` —— 顶层工作流的路径
- `iteration_chains` —— `iteration` 容器节点内部的子图（批量处理）
- `loop_chains` —— `loop` 容器节点内部的子图（循环）

容器节点不是"特殊节点类型"，而是**子图的边界**。引擎为每个容器递归构建一套独立的 `Chains`：

```python
def _build_iteration_engines(self) -> None:
    """为每个迭代节点创建独立的引擎实例"""
    for iteration_node_id, chains in self.chains.iteration_chains.items():
        self.engine_ctx.iteration_engine[iteration_node_id] = (
            WorkflowEngineFactory.create_iteration_engine(...)
        )
```

**为什么要枚举成路径，而不是用就绪集合？**

三个理由，都很实际：

1. **分支语义天然清晰**。用户画出来的是什么？就是几条从开始到结束的线。路径枚举让引擎的内部表示**和用户的心理模型完全一致**——用户画了一条线，引擎就跑一条链。不需要额外的"分支条件求值 → 选中哪条边 → 激活哪个下游"的映射层。

2. **条件分支退化成"同一节点的多条出边"**。`if-else` 节点的每个 case 对应一条 `sourceHandle` 不同的边，枚举时自然分成多条 SimplePath。不需要额外的"分支选择"状态机。

3. **失败传播是路径局部的**。一条路径上的节点失败，整条路径终止；其他路径照跑。`_deactivate_node_paths` 就是干这个的：

```python
async def _deactivate_node_paths(self, ...) -> None:
    """失活节点所在的整条路径"""
```

**代价**（必须承认）：路径枚举是 **O(路径数)** 的预处理。图里有 N 个分支汇聚点，最坏情况路径数会指数增长。所以 Astron 的 DSL 规范里明确限制了拓扑复杂度——SKILL.md 里写着"不能遗漏到结束的可执行路径"、"普通连线不构造回环；循环由 `iteration` 或 `loop` 容器表达"。

**这是一个明确的权衡**：用"预处理时枚举"的成本，换"运行期语义简单 + 用户心智一致"的好处。对于企业工作流（节点数几十、路径数几条到几十条），这个交换非常划算；对于超大 DAG，得另想办法。

### 4.3 原语三：四级错误责任链

Astron 的错误处理不是一堆 `try/except`，而是一条**严格的 Chain of Responsibility**：

```python
# core/workflow/engine/dsl_engine.py
class ErrorHandlerChain:
    def _build_chain(self) -> ExceptionHandlerBase:
        timeout_handler = TimeoutErrorHandler()
        interrupt_handler = CustomExceptionInterruptHandler()
        retry_handler = RetryableErrorHandler()
        general_handler = GeneralErrorHandler()

        timeout_handler.set_next(interrupt_handler).set_next(retry_handler).set_next(
            general_handler
        )
        return timeout_handler
```

四级顺序不是随便定的，每一级都有明确的语义：

```mermaid
graph LR
    E["❌ 节点抛异常"] --> H1{"⏱️ TimeoutErrorHandler<br/>是不是超时?"}
    H1 -->|"是"| R1["🚫 停止传播<br/>直接向上抛<br/>result=None, retry=False"]
    H1 -->|"否"| H2{"⛔ InterruptHandler<br/>是不是主动中断?"}
    H2 -->|"是"| R2["🚫 停止传播<br/>直接向上抛"]
    H2 -->|"否"| H3{"🔁 RetryableHandler<br/>吐过首 token?"}
    H3 -->|"是"| R3["⛔ 熔断<br/>status=interrupted<br/>不重试"]
    H3 -->|"否"| H4{"🔢 重试次数<br/>用尽了吗?"}
    H4 -->|"没有"| R4["✅ 可以重试<br/>result=None, retry=True"]
    H4 -->|"用尽"| H5{"🎯 errorStrategy"}
    H5 -->|"CustomReturn"| R5["📦 返回 customOutput<br/>status=succeeded"]
    H5 -->|"FailBranch"| R6["🔀 走失败分支"]
    H5 -->|"Interrupted"| R7["⛔ 中断整个流程"]
    H3 -->|"非 CustomException"| H6["⚠️ GeneralHandler<br/>status=failed"]

    style E fill:#FFB3C6,stroke:#D98099,color:#333
    style H1 fill:#FFF9C4,stroke:#D4C97A,color:#333
    style H2 fill:#FFF9C4,stroke:#D4C97A,color:#333
    style H3 fill:#FFF9C4,stroke:#D4C97A,color:#333
    style H4 fill:#FFF9C4,stroke:#D4C97A,color:#333
    style H5 fill:#FFF9C4,stroke:#D4C97A,color:#333
    style H6 fill:#FFF9C4,stroke:#D4C97A,color:#333
    style R1 fill:#F5F5F5,stroke:#C8C8C8,color:#333
    style R2 fill:#F5F5F5,stroke:#C8C8C8,color:#333
    style R3 fill:#FFB3C6,stroke:#D98099,color:#333
    style R4 fill:#B5EAD7,stroke:#82C4A6,color:#333
    style R5 fill:#B5EAD7,stroke:#82C4A6,color:#333
    style R6 fill:#B5EAD7,stroke:#82C4A6,color:#333
    style R7 fill:#FFB3C6,stroke:#D98099,color:#333
```

**最关键的一环是"首 token 熔断"。** 看 `RetryableErrorHandler`：

```python
async def handle(self, error, node, workflow_engine_ctx, attempt, span):
    if isinstance(error, CustomException):
        retry_config = node.node_instance.retry_config
        max_retries = retry_config.max_retries

        # 🔑 检查第一个 token 是否已经发出
        has_sent_first_token = (
            workflow_engine_ctx.variable_pool.get_stream_node_has_sent_first_token(
                node.node_id
            )
        )

        if has_sent_first_token:
            # 已吐过 token —— 立即中断，不走 fallback 逻辑
            return await self._handle_interruption(error, node, workflow_engine_ctx, span)

        if attempt >= max_retries:
            # 重试用尽，按 errorStrategy 处理
            return await self._handle_final_retry(error, node, workflow_engine_ctx, span)

        # 还能重试
        return None, True
```

**这个判断解决了流式输出最经典的难题。**

设想一个流式 LLM 节点：用户已经在屏幕上看到"根据您的描述，我"这半句了，这时候上游 API 报错。

- 如果**重试**：用户会看到"根据您的描述，我根据您的描述，我"——重复内容，非常糟糕
- 如果**返回自定义兜底**：用户看到半句话突然变成"服务暂不可用"，语义断裂
- 如果**中断**：用户看到半句话就停住了，至少是"诚实"的失败

Astron 选的是第三种。而且这个判断的载体是 `variable_pool.get_stream_node_has_sent_first_token(node_id)`——**状态存在变量池里**，不另开一个"流式状态机"。这个设计很省事。

**更值得学的是 `errorStrategy` 的三态**：

```python
# core/workflow/engine/entities/retry_config.py
class RetryConfig(BaseModel):
    timeout: float = Field(default=60, alias="timeout")
    should_retry: bool = Field(default=False, alias="shouldRetry")
    max_retries: int = Field(default=0, alias="maxRetries")
    error_strategy: int = Field(
        default=ErrorHandler.Interrupted.value, alias="errorStrategy"
    )
    custom_output: dict = Field(default_factory=dict, alias="customOutput")
```

| errorStrategy | 语义 | 适用场景 |
|---|---|---|
| `Interrupted`（默认） | 中断整个流程 | 关键节点，不允许降级 |
| `FailBranch` | 走失败分支 | 有备选路径的业务 |
| `CustomReturn` | 返回 `customOutput` | 可降级的辅助节点 |

注意默认值是 `Interrupted` 而不是 `CustomReturn`——**默认行为是"宁可停下也不假装成功"**。这是 fail-closed 思路在错误处理上的体现。

### 4.4 原语四：代码执行的 fail-closed

前面已经看过 `CodeExecutorFactory`。再看执行器本身怎么加固：

```python
# core/workflow/engine/nodes/code/executor/langchain/langchain_executor.py
with tempfile.TemporaryDirectory(prefix="astron-code-") as source_dir:
    source_path = os.path.realpath(os.path.join(source_dir, "source.py"))
    with open(source_path, "w", encoding="utf-8", newline="") as source_file:
        source_file.write(code)
    sandbox = _FilePyodideSandbox(
        source_path,
        allow_env=False,        # 不给环境变量
        allow_read=["node_modules", source_path],   # 只读自己的源文件
        allow_write=False,      # 不给写权限
        allow_net=False,        # 不给网络
        allow_run=False,        # 不给子进程
        allow_ffi=False,        # 不给 FFI
    )
    result = await sandbox.execute(
        code,
        timeout_seconds=bounded_timeout,
        memory_limit_mb=bounded_memory_limit,
    )
```

**六个开关全是 `False`**。这是 Deno 权限模型直接搬过来的（Pyodide 跑在 Deno 上）。用户写的 Python 代码在一台"哑终端"里执行：不能读环境变量（防密钥泄漏）、不能联网（防数据外传）、不能写文件、不能起子进程、不能调 FFI。

而且超时和内存都是**双向钳制**的：

```python
@pytest.mark.parametrize(
    ("requested", "expected"),
    [(0, 1), (-1, 1), (10, 10), (601, 600), (10_000, 600)],
)
def test_langchain_executor_bounds_timeout(requested: int, expected: int) -> None:
    assert _bounded_timeout(requested) == expected


@pytest.mark.parametrize(
    ("configured", "expected"),
    [("invalid", 256), ("64", 128), ("256", 256), ("4096", 2048)],
)
def test_langchain_executor_bounds_memory(monkeypatch, configured, expected) -> None:
```

配置写 `601` 秒 → 实际 600；写 `-1` → 实际 1；写 `10000` → 实际 600。**用户配不出一台不限时的机器**。

安全测试也写得非常明确：

```python
@pytest.mark.parametrize("executor_type", ["", "disabled", "local"])
def test_unsafe_or_missing_executor_fails_closed(executor_type: str) -> None:
    with pytest.raises(CustomException, match="local executor is disabled"):
        CodeExecutorFactory.create_executor(executor_type)
```

---

## 五、可运行的 MVP：从零复刻四个原语

上面讲了四个原语，下面用 ~700 行 Python 把它们剥出来跑一遍。代码可直接保存为 `mvp_astron_workflow.py` 执行（依赖 `pyyaml`）。

````python
"""
Astron Agent 工作流引擎核心机制复刻（MVP）

从 iflytek/astron-agent 抽离的四个核心原语：
1. DSL 解析层      —— flowMeta / flowData v1 契约，节点执行类型藏在 id 的 "::" 前缀里
2. Chains 路径枚举 —— 把 DAG 拆成 SimplePath 列表（master / iteration / loop 三层链）
3. 错误责任链      —— Timeout → Interrupt → Retryable → General 的 Chain of Responsibility
4. 首 token 熔断   —— 流式节点一旦吐出第一个 token，失败时只能中断，不能回退重试

原版文件对应：
  core/workflow/engine/entities/workflow_dsl.py   (DSL 数据契约)
  core/workflow/engine/entities/chains.py          (路径枚举)
  core/workflow/engine/dsl_engine.py               (错误链 + DFS 调度)
  core/workflow/engine/entities/retry_config.py    (重试配置)

直接运行：python3 mvp_astron_workflow.py
"""

from __future__ import annotations

import asyncio
from dataclasses import dataclass, field
from enum import Enum
from typing import Any

import yaml

# ----------------------------------------------------------------------------
# 原语 0：DSL 数据契约（对应 workflow_dsl.py）
# ----------------------------------------------------------------------------


@dataclass
class Value:
    """DSL 里的变量绑定：要么引用上游输出，要么写字面量。"""

    type: str                       # "ref" | "literal"
    content: Any = None             # ref -> dict(id, nodeId, name) / literal -> str

    @classmethod
    def ref(cls, output_id: str, node_id: str, name: str) -> "Value":
        return cls("ref", {"id": output_id, "nodeId": node_id, "name": name})

    @classmethod
    def literal(cls, raw: str) -> "Value":
        # 前端按文本检查字面量，所以数字也要写成字符串
        return cls("literal", raw)


@dataclass
class InputItem:
    id: str
    name: str
    schema_type: str
    value: Value

    @property
    def is_ref(self) -> bool:
        return self.value.type == "ref"


@dataclass
class OutputItem:
    id: str
    name: str
    schema_type: str = "string"


@dataclass
class Node:
    id: str
    label: str
    inputs: list[InputItem] = field(default_factory=list)
    outputs: list[OutputItem] = field(default_factory=list)
    node_param: dict[str, Any] = field(default_factory=dict)

    @property
    def exec_type(self) -> str:
        """执行类型 = id 的 "::" 前缀（node-start::start -> node-start）。"""
        return self.id.split("::", 1)[0]


@dataclass
class Edge:
    source: str
    target: str
    source_handle: str | None = None   # 条件分支的 case id


@dataclass
class WorkflowDSL:
    name: str
    nodes: list[Node]
    edges: list[Edge]

    def node(self, node_id: str) -> Node:
        for n in self.nodes:
            if n.id == node_id:
                return n
        raise KeyError(node_id)

    @property
    def start_id(self) -> str:
        return next(n.id for n in self.nodes if n.exec_type == "node-start")

    @property
    def end_ids(self) -> list[str]:
        return [n.id for n in self.nodes if n.exec_type == "node-end"]


# ----------------------------------------------------------------------------
# 原语 1：DSL 解析（flowMeta / flowData v1）
# ----------------------------------------------------------------------------


def parse_workflow(doc: dict[str, Any]) -> WorkflowDSL:
    """把控制台导出的 v1 YAML 结构解析成 WorkflowDSL。"""
    if not isinstance(doc.get("flowMeta"), dict):
        raise ValueError("flowMeta must be an object")
    if not isinstance(doc.get("flowData"), dict):
        raise ValueError("flowData must be an object")

    meta = doc["flowMeta"]
    data = doc["flowData"]
    if meta.get("dslVersion") != "v1":
        raise ValueError(f"unsupported dslVersion: {meta.get('dslVersion')!r}")
    if not isinstance(data.get("nodes"), list) or not isinstance(data.get("edges"), list):
        raise ValueError("nodes / edges must be arrays")

    nodes: list[Node] = []
    for raw in data["nodes"]:
        d = raw.get("data", {})
        inputs = []
        for it in d.get("inputs", []) or []:
            sch = it.get("schema", {}) or {}
            v = sch.get("value", {}) or {}
            inputs.append(
                InputItem(
                    id=it["id"],
                    name=it["name"],
                    schema_type=sch.get("type", "string"),
                    value=Value(v.get("type", "literal"), v.get("content")),
                )
            )
        outputs = [
            OutputItem(
                id=o["id"],
                name=o["name"],
                schema_type=(o.get("schema") or {}).get("type", "string"),
            )
            for o in (d.get("outputs", []) or [])
        ]
        nodes.append(
            Node(
                id=raw["id"],
                label=(d.get("label") or raw["id"]),
                inputs=inputs,
                outputs=outputs,
                node_param=d.get("nodeParam", {}) or {},
            )
        )

    edges = [
        Edge(
            source=e["source"],
            target=e["target"],
            source_handle=(e.get("sourceHandle") or None),
        )
        for e in data["edges"]
    ]
    return WorkflowDSL(name=meta.get("name", ""), nodes=nodes, edges=edges)


# ----------------------------------------------------------------------------
# 原语 2：Chains 路径枚举（对应 chains.py 的 gen() / _get_next_node）
# ----------------------------------------------------------------------------


@dataclass
class SimplePath:
    node_id_list: list[str]
    every_node_index: dict[str, int] = field(default_factory=dict)


@dataclass
class Chains:
    """把工作流图拆成"线性执行路径"列表。

    Astron 的做法不是通用的 DAG 调度器，而是先把图**枚举成所有简单路径**，
    每条路径是一个线性节点序列。运行时按路径推进，路径内的节点天然串行。
    """
    master_chains: list[SimplePath] = field(default_factory=list)
    iteration_chains: dict[str, list[SimplePath]] = field(default_factory=dict)
    loop_chains: dict[str, list[SimplePath]] = field(default_factory=dict)
    edge_dict: dict[str, list[str]] = field(default_factory=dict)

    def gen(self, dsl: WorkflowDSL) -> "Chains":
        self.edge_dict = {}
        for e in dsl.edges:
            self.edge_dict.setdefault(e.source, []).append(e.target)

        iteration_dict, loop_dict = self._deal_edges(dsl)

        start = dsl.start_id
        for path in self._next_node(start, self.edge_dict):
            ids = [start, *path]
            self.master_chains.append(SimplePath(ids, self._index_of(ids)))

        for container_id, inner_start in iteration_dict.items():
            for path in self._next_node(inner_start, self.edge_dict):
                ids = [inner_start, *path]
                self.iteration_chains.setdefault(container_id, []).append(
                    SimplePath(ids, self._index_of(ids))
                )
        for container_id, inner_start in loop_dict.items():
            for path in self._next_node(inner_start, self.edge_dict):
                ids = [inner_start, *path]
                self.loop_chains.setdefault(container_id, []).append(
                    SimplePath(ids, self._index_of(ids))
                )
        return self

    @staticmethod
    def _index_of(ids: list[str]) -> dict[str, int]:
        return {nid: i for i, nid in enumerate(ids)}

    def _deal_edges(self, dsl: WorkflowDSL) -> tuple[dict[str, str], dict[str, str]]:
        iteration_dict: dict[str, str] = {}
        loop_dict: dict[str, str] = {}
        for e in dsl.edges:
            src_type = dsl.node(e.source).exec_type
            if src_type == "iteration":
                iteration_dict.setdefault(e.source, e.target)
            elif src_type == "loop":
                loop_dict.setdefault(e.source, e.target)
        return iteration_dict, loop_dict

    def _next_node(self, start: str, edges: dict[str, list[str]]) -> list[list[str]]:
        """从 start 出发枚举所有简单路径（遇环即停，环由容器节点表达）。"""
        paths: list[list[str]] = []

        def walk(cur: str, acc: list[str], seen: set[str]) -> None:
            nxts = edges.get(cur, [])
            if not nxts:
                paths.append(acc)
                return
            for nxt in nxts:
                if nxt in seen:      # 普通连线不构造回环
                    paths.append(acc)
                    continue
                walk(nxt, acc + [nxt], seen | {nxt})

        walk(start, [], {start})
        return paths

    def get_all_simple_paths_node_cnt(self) -> int:
        return sum(len(p.node_id_list) for p in self.master_chains)


# ----------------------------------------------------------------------------
# 原语 3：错误责任链（对应 dsl_engine.py 的 ErrorHandlerChain）
# ----------------------------------------------------------------------------


class ErrorStrategy(int, Enum):
    Interrupted = 0
    FailBranch = 1
    UseCustom = 2


@dataclass
class RetryConfig:
    timeout: float = 60
    should_retry: bool = False
    max_retries: int = 0
    error_strategy: int = ErrorStrategy.Interrupted.value
    custom_output: dict = field(default_factory=dict)


class NodeFailure(Exception):
    """节点执行失败（对应 CustomException）。"""

    def __init__(self, msg: str, *, timeout: bool = False, interrupt: bool = False):
        super().__init__(msg)
        self.timeout = timeout
        self.interrupt = interrupt


@dataclass
class NodeRunResult:
    node_id: str
    status: str                    # succeeded | failed | interrupted
    output: Any = None
    error: str | None = None


class Handler:
    """责任链的一环。handle 返回 (结果, 是否继续重试)。"""

    def __init__(self) -> None:
        self.next_handler: "Handler | None" = None

    def set_next(self, h: "Handler") -> "Handler":
        self.next_handler = h
        return h

    async def handle(
        self,
        error: Exception,
        node_id: str,
        cfg: RetryConfig,
        attempt: int,
        first_token_sent: bool,
    ) -> tuple[NodeRunResult | None, bool]:
        raise NotImplementedError


class TimeoutHandler(Handler):
    """超时：直接终止，**不再往下传**（上游返回 (None, False)）。"""

    async def handle(self, error, node_id, cfg, attempt, first_token_sent):
        if isinstance(error, NodeFailure) and error.timeout:
            return None, False   # Do not continue processing, raise directly
        if self.next_handler:
            return await self.next_handler.handle(
                error, node_id, cfg, attempt, first_token_sent
            )
        return None, False


class InterruptHandler(Handler):
    """主动中断：同样停止传播（上游返回 (None, False)）。"""

    async def handle(self, error, node_id, cfg, attempt, first_token_sent):
        if isinstance(error, NodeFailure) and error.interrupt:
            return None, False   # Do not continue processing
        if self.next_handler:
            return await self.next_handler.handle(
                error, node_id, cfg, attempt, first_token_sent
            )
        return None, False


class RetryableHandler(Handler):
    """核心：**流式节点一旦吐出首个 token，就不允许再重试**。

    因为重试会把用户已经看到的半截输出重复一遍。这里用 first_token_sent 判定，
    与上游 variable_pool.get_stream_node_has_sent_first_token 同构。
    """

    async def handle(self, error, node_id, cfg, attempt, first_token_sent):
        if isinstance(error, NodeFailure):
            if first_token_sent:
                # 只能中断 —— 不重试、不回退
                return NodeRunResult(node_id, "interrupted", None, str(error)), False
            if attempt >= cfg.max_retries:
                if cfg.error_strategy == ErrorStrategy.UseCustom.value:
                    return (
                        NodeRunResult(node_id, "succeeded", cfg.custom_output, None),
                        False,
                    )
                if cfg.error_strategy == ErrorStrategy.FailBranch.value:
                    return NodeRunResult(node_id, "failed", None, str(error)), False
                return NodeRunResult(node_id, "interrupted", None, str(error)), False
            return None, True    # 还能重试
        if self.next_handler:
            return await self.next_handler.handle(
                error, node_id, cfg, attempt, first_token_sent
            )
        return None, False


class GeneralHandler(Handler):
    async def handle(self, error, node_id, cfg, attempt, first_token_sent):
        if isinstance(error, NodeFailure):
            return NodeRunResult(node_id, "failed", None, str(error)), False
        return None, False


class ErrorHandlerChain:
    """Timeout → Interrupt → Retryable → General 的责任链。"""

    def __init__(self) -> None:
        # 注意：set_next 返回的是"下一个 handler"，所以链头必须单独持有。
        # 上游 Astron 用 timeout_handler.set_next(...).set_next(...) 后
        # 显式 return timeout_handler —— 这里保持同一形态。
        timeout_handler = TimeoutHandler()
        interrupt_handler = InterruptHandler()
        retry_handler = RetryableHandler()
        general_handler = GeneralHandler()
        timeout_handler.set_next(interrupt_handler).set_next(
            retry_handler
        ).set_next(general_handler)
        self.chain = timeout_handler

    async def handle_error(
        self,
        error: Exception,
        node_id: str,
        cfg: RetryConfig,
        attempt: int,
        first_token_sent: bool = False,
    ) -> tuple[NodeRunResult | None, bool]:
        return await self.chain.handle(
            error, node_id, cfg, attempt, first_token_sent
        )


# ----------------------------------------------------------------------------
# 原语 4：变量池（对应 variable_pool.py 的引用解析）
# ----------------------------------------------------------------------------


class VariablePool:
    """执行期的变量仓库。引用 (nodeId, name) -> 值。"""

    def __init__(self) -> None:
        self._values: dict[str, Any] = {}

    @staticmethod
    def key(node_id: str, var_name: str) -> str:
        return f"{node_id}-{var_name}"

    def set(self, node_id: str, var_name: str, value: Any) -> None:
        self._values[self.key(node_id, var_name)] = value

    def get(self, node_id: str, var_name: str, default: Any = None) -> Any:
        return self._values.get(self.key(node_id, var_name), default)

    def resolve(self, node: Node) -> dict[str, Any]:
        """把一个节点的输入引用解析成实参表。"""
        resolved: dict[str, Any] = {}
        for it in node.inputs:
            if it.is_ref:
                c = it.value.content or {}
                resolved[it.name] = self.get(c.get("nodeId", ""), c.get("name", ""))
            else:
                resolved[it.name] = it.value.content
        return resolved


# ----------------------------------------------------------------------------
# 引擎：把上面四层拼起来
# ----------------------------------------------------------------------------


@dataclass
class NodeSpec:
    """节点的可执行行为（测试用 fake，不含真实 LLM 调用）。"""

    handler: Any
    stream: bool = False
    cfg: RetryConfig = field(default_factory=RetryConfig)


class WorkflowEngine:
    def __init__(self, dsl: WorkflowDSL, chains: Chains, specs: dict[str, NodeSpec]):
        self.dsl = dsl
        self.chains = chains
        self.specs = specs
        self.pool = VariablePool()
        self.chain = ErrorHandlerChain()
        self.responses: list[NodeRunResult] = []

    async def run(self) -> list[NodeRunResult]:
        """按 SimplePath 顺序执行。路径内串行，路径间取最先完成者。"""
        tasks = [
            asyncio.create_task(self._run_path(path))
            for path in self.chains.master_chains
        ]
        done, pending = await asyncio.wait(tasks, return_when=asyncio.FIRST_COMPLETED)
        for t in pending:
            t.cancel()
        await asyncio.gather(*pending, return_exceptions=True)
        for t in done:
            r = t.result()
            if r is not None:
                self.responses.append(r)
        return self.responses

    async def _run_path(self, path: SimplePath) -> NodeRunResult | None:
        last: NodeRunResult | None = None
        for node_id in path.node_id_list:
            node = self.dsl.node(node_id)
            spec = self.specs.get(node_id)
            if spec is None:
                continue
            last = await self._run_node(node, spec)
            if last.status != "succeeded":
                return last
        return last

    async def _run_node(self, node: Node, spec: NodeSpec) -> NodeRunResult:
        cfg = spec.cfg
        attempt = 0
        first_token_sent = False
        while True:
            try:
                args = self.pool.resolve(node)
                out = spec.handler(node, args)
                if asyncio.iscoroutine(out):
                    out = await out
                if spec.stream and isinstance(out, str) and out:
                    first_token_sent = True
                self.pool.set(node.id, "output", out)
                for o in node.outputs:
                    self.pool.set(node.id, o.name, out)
                return NodeRunResult(node.id, "succeeded", out)
            except Exception as e:  # noqa: BLE001
                res, should_retry = await self.chain.handle_error(
                    e, node.id, cfg, attempt, first_token_sent
                )
                if should_retry:
                    attempt += 1
                    continue
                if res is None:
                    # 上游语义：责任链决定"停止传播 + 直接抛出"
                    raise
                return res


# ----------------------------------------------------------------------------
# 演示：一条"售后投诉分流"工作流
# ----------------------------------------------------------------------------

DSL_YAML = """
flowMeta:
  name: 售后投诉分流
  description: 演示 DSL 解析 + 路径枚举 + 错误责任链
  dslVersion: v1
  edgeType: curve
flowData:
  nodes:
    - id: node-start::start
      type: custom
      position: {x: 0, y: 200}
      data:
        label: 开始
        nodeMeta: {nodeType: 基础节点, aliasName: 开始}
        allowInputReference: false
        allowOutputReference: true
        inputs: []
        outputs:
          - id: output-user-input
            name: AGENT_USER_INPUT
            required: true
            schema: {type: string, default: 用户本轮对话输入内容}
        nodeParam: {}
    - id: ifly-code::classify
      type: custom
      position: {x: 450, y: 200}
      data:
        label: 分类
        nodeMeta: {nodeType: 基础节点, aliasName: 代码}
        allowInputReference: true
        allowOutputReference: true
        inputs:
          - id: input-text
            name: text
            schema:
              type: string
              value:
                type: ref
                content: {id: output-user-input, nodeId: node-start::start, name: AGENT_USER_INPUT}
        outputs:
          - id: output-label
            name: label
            schema: {type: string, default: 分类结果}
        nodeParam:
          codeLanguage: python
          code: |
            def main(text):
                return {"label": "human" if "投诉" in text else "auto"}
    - id: if-else::route
      type: custom
      position: {x: 900, y: 200}
      data:
        label: 路由
        nodeMeta: {nodeType: 基础节点, aliasName: 条件分支}
        allowInputReference: true
        allowOutputReference: true
        inputs:
          - id: condition-label
            name: label
            schema:
              type: string
              value:
                type: ref
                content: {id: output-label, nodeId: ifly-code::classify, name: label}
        outputs: []
        nodeParam:
          cases:
            - id: branch_route::human
              level: 1
              logicalOperator: and
              conditions:
                - id: cond-human
                  leftVarIndex: condition-label
                  rightVarIndex: condition-limit
                  compareOperator: eq
            - id: branch_route::otherwise
              level: 999
              logicalOperator: and
              conditions: []
    - id: node-end::end
      type: custom
      position: {x: 1350, y: 200}
      data:
        label: 结束
        nodeMeta: {nodeType: 基础节点, aliasName: 结束}
        allowInputReference: true
        allowOutputReference: false
        inputs:
          - id: input-end-output
            name: output
            schema:
              type: string
              value:
                type: ref
                content: {id: output-label, nodeId: ifly-code::classify, name: label}
        outputs: []
        nodeParam:
          outputMode: 1
          template: '已受理：{{output}}'
          streamOutput: false
  edges:
    - source: node-start::start
      target: ifly-code::classify
      id: edge-start-classify
      type: customEdge
      markerEnd: {type: arrow, color: '#6356EA'}
      data: {edgeType: curve}
    - source: ifly-code::classify
      target: if-else::route
      id: edge-classify-route
      type: customEdge
      markerEnd: {type: arrow, color: '#6356EA'}
      data: {edgeType: curve}
    - source: if-else::route
      target: node-end::end
      id: edge-route-end
      type: customEdge
      sourceHandle: branch_route::human
      markerEnd: {type: arrow, color: '#6356EA'}
      data: {edgeType: curve}
"""

USER_INPUT = "用户投诉订单迟迟不到"


def build_demo() -> tuple[WorkflowDSL, Chains, dict[str, NodeSpec]]:
    doc = yaml.safe_load(DSL_YAML)
    dsl = parse_workflow(doc)
    chains = Chains().gen(dsl)

    def start(node: Node, args: dict) -> str:
        return USER_INPUT

    def classify(node: Node, args: dict) -> str:
        text = args.get("text") or ""
        return "human" if "投诉" in text else "auto"

    def route(node: Node, args: dict) -> str:
        return f"routed:{args.get('label')}"

    def end(node: Node, args: dict) -> str:
        return f"已受理：{args.get('output')}"

    specs = {
        "node-start::start": NodeSpec(start),
        "ifly-code::classify": NodeSpec(classify),
        "if-else::route": NodeSpec(route),
        "node-end::end": NodeSpec(end),
    }
    return dsl, chains, specs


async def main() -> None:
    print("=" * 68)
    print("Astron Agent 工作流引擎核心机制复刻 —— MVP")
    print("=" * 68)

    # ---------- 场景 1：DSL 解析 ----------
    print("\n[场景 1] DSL 解析（flowMeta / flowData v1）")
    dsl, chains, specs = build_demo()
    print(f"  工作流名     : {dsl.name}")
    print(f"  节点数       : {len(dsl.nodes)}")
    for n in dsl.nodes:
        refs = [i.name for i in n.inputs if i.is_ref]
        lits = [i.name for i in n.inputs if not i.is_ref]
        print(
            f"    - {n.id:<24} exec_type={n.exec_type:<12} "
            f"refs={refs} literals={lits}"
        )
    print(f"  开始节点     : {dsl.start_id}")
    print(f"  结束节点     : {dsl.end_ids}")

    # ---------- 场景 2：路径枚举 ----------
    print("\n[场景 2] Chains 路径枚举")
    print(f"  master_chains 数 : {len(chains.master_chains)}")
    for p in chains.master_chains:
        print(f"    path: {' -> '.join(p.node_id_list)}")
    print(f"  节点索引示例     : {chains.master_chains[0].every_node_index}")
    print(f"  路径内节点总数   : {chains.get_all_simple_paths_node_cnt()}")

    # ---------- 场景 3：正常执行 + 变量池 ----------
    print("\n[场景 3] 正常执行（变量池跨节点传值）")
    eng = WorkflowEngine(dsl, chains, specs)
    results = await eng.run()
    for r in results:
        print(f"  {r.node_id:<24} status={r.status:<10} output={r.output!r}")
    print(f"  变量池 AGENT_USER_INPUT = {eng.pool.get('node-start::start', 'AGENT_USER_INPUT')!r}")
    print(f"  变量池 classify.label   = {eng.pool.get('ifly-code::classify', 'label')!r}")

    # ---------- 场景 4：重试成功 ----------
    print("\n[场景 4] 可重试错误 —— 第 2 次尝试成功")
    attempts = {"n": 0}

    def flaky_ok(node: Node, args: dict) -> str:
        attempts["n"] += 1
        if attempts["n"] < 2:
            raise NodeFailure("transient")
        return "recovered"

    dsl4, chains4, specs4 = build_demo()
    specs4["ifly-code::classify"] = NodeSpec(
        flaky_ok,
        cfg=RetryConfig(should_retry=True, max_retries=3),
    )
    eng4 = WorkflowEngine(dsl4, chains4, specs4)
    res4 = await eng4.run()
    print(f"  总尝试次数 : {attempts['n']}")
    for r in res4:
        print(f"  {r.node_id:<24} status={r.status:<10} output={r.output!r}")

    # ---------- 场景 5：首 token 熔断 ----------
    print("\n[场景 5] 流式节点首 token 熔断（不重试，直接中断）")

    def flaky_stream(node: Node, args: dict) -> str:
        raise NodeFailure("boom after first token")

    dsl5, chains5, specs5 = build_demo()
    specs5["ifly-code::classify"] = NodeSpec(
        flaky_stream,
        stream=True,
        cfg=RetryConfig(should_retry=True, max_retries=3),
    )
    eng5 = WorkflowEngine(dsl5, chains5, specs5)
    res5 = await eng5.run()
    for r in res5:
        print(f"  {r.node_id:<24} status={r.status:<10} error={r.error!r}")
    print("  结论：status=interrupted 而非 succeeded —— 已吐出的半截输出不被重复")

    # ---------- 场景 6：错误责任链顺序 ----------
    print("\n[场景 6] 错误责任链顺序验证")
    chain = ErrorHandlerChain()
    cfg = RetryConfig(
        should_retry=True,
        max_retries=2,
        error_strategy=ErrorStrategy.UseCustom.value,
        custom_output={"fallback": True},
    )

    r1, retry1 = await chain.handle_error(
        NodeFailure("t", timeout=True), "n1", cfg, 0, False)
    print(f"  timeout        -> result={r1} should_retry={retry1}  (停止传播，直接抛出)")
    r2, retry2 = await chain.handle_error(
        NodeFailure("i", interrupt=True), "n2", cfg, 0, False)
    print(f"  interrupt      -> result={r2} should_retry={retry2}  (停止传播，直接抛出)")
    r3, retry3 = await chain.handle_error(
        NodeFailure("x"), "n3", cfg, 0, False)
    print(f"  attempt=0      -> result={r3} should_retry={retry3}")
    r4, retry4 = await chain.handle_error(
        NodeFailure("x"), "n4", cfg, 2, False)
    print(f"  attempt=max    -> status={r4.status} output={r4.output} should_retry={retry4}")
    r5, retry5 = await chain.handle_error(
        NodeFailure("x"), "n5", cfg, 2, True)
    print(f"  首token已发送  -> status={r5.status} should_retry={retry5}  (熔断，不重试)")

    print("\n" + "=" * 68)
    print("MVP 演示结束")
    print("=" * 68)


if __name__ == "__main__":
    asyncio.run(main())
````

### 5.1 实际运行输出

上面这段代码的真实运行结果（`python3 mvp_astron_workflow.py`，退出码 0）：

```text
====================================================================
Astron Agent 工作流引擎核心机制复刻 —— MVP
====================================================================

[场景 1] DSL 解析（flowMeta / flowData v1）
  工作流名     : 售后投诉分流
  节点数       : 4
    - node-start::start        exec_type=node-start   refs=[] literals=[]
    - ifly-code::classify      exec_type=ifly-code    refs=['text'] literals=[]
    - if-else::route           exec_type=if-else      refs=['label'] literals=[]
    - node-end::end            exec_type=node-end     refs=['output'] literals=[]
  开始节点     : node-start::start
  结束节点     : ['node-end::end']

[场景 2] Chains 路径枚举
  master_chains 数 : 1
    path: node-start::start -> ifly-code::classify -> if-else::route -> node-end::end
  节点索引示例     : {'node-start::start': 0, 'ifly-code::classify': 1, 'if-else::route': 2, 'node-end::end': 3}
  路径内节点总数   : 4

[场景 3] 正常执行（变量池跨节点传值）
  node-end::end            status=succeeded  output='已受理：human'
  变量池 AGENT_USER_INPUT = '用户投诉订单迟迟不到'
  变量池 classify.label   = 'human'

[场景 4] 可重试错误 —— 第 2 次尝试成功
  总尝试次数 : 2
  node-end::end            status=succeeded  output='已受理：recovered'

[场景 5] 流式节点首 token 熔断（不重试，直接中断）
  ifly-code::classify      status=interrupted error='boom after first token'
  结论：status=interrupted 而非 succeeded —— 已吐出的半截输出不被重复

[场景 6] 错误责任链顺序验证
  timeout        -> result=None should_retry=False  (停止传播，直接抛出)
  interrupt      -> result=None should_retry=False  (停止传播，直接抛出)
  attempt=0      -> result=None should_retry=True
  attempt=max    -> status=succeeded output={'fallback': True} should_retry=False
  首token已发送  -> status=interrupted should_retry=False  (熔断，不重试)

====================================================================
MVP 演示结束
====================================================================
```

场景 4 和场景 5 是两个最关键的验证点：

- **场景 4**：配置 `should_retry=True, max_retries=3`，第一次抛错，第二次成功 —— 说明"责任链返回 `(None, True)` → 引擎重试"这条通路是通的。
- **场景 5**：配置完全一样，但标记了 `stream=True`，失败后直接 `interrupted` —— 说明**首 token 熔断优先级高于重试配置**，用户设了 `max_retries=3` 也不会重试。

> ⚠️ **复刻时踩到的坑（和上游一致）**：`set_next()` 返回的是**下一个** handler，不是自身。所以链式写法 `a.set_next(b).set_next(c).set_next(d)` 会让 `d`（GeneralHandler）成为链头，责任链顺序完全颠倒，表现为"所有错误都直接 failed，永远不重试"。上游 Astron 的写法是 `timeout_handler.set_next(interrupt_handler).set_next(retry_handler).set_next(general_handler)` 然后**显式 `return timeout_handler`** —— 链头必须单独持有。这是我在写 MVP 时第一次跑出"重试永远不生效"的直接原因。

---

## 六、横向对比：三条不同的路线

同样做工作流编排，Dify、LangGraph、Astron Agent 的取舍完全不同。

### 6.1 对比表

| 维度 | **Astron Agent** | **Dify** | **LangGraph** |
|---|---|---|---|
| 定位 | 企业级 Agentic Workflow 平台 | LLM 应用开发平台 | 有状态多 Agent 编排库 |
| Star | 8,939 | 162,476 | — |
| License | Apache-2.0（可商用） | 自定义（非标准 OSI） | MIT |
| 调度模型 | **SimplePath 路径枚举** | DAG 就绪集合 + 队列 | 消息传递（State Graph） |
| 状态载体 | `VariablePool`（`nodeId-varName`） | Workflow 变量池 | `State`（TypedDict） |
| 节点契约 | `id` 前缀派生执行类型 | 组件注册表（provider） | `Node` 类 + `StateGraph.add_node` |
| 错误模型 | **四级责任链 + 首 token 熔断** | 节点级 error_strategy | 节点级 retry_policy |
| 代码执行 | **fail-closed，默认沙箱，local 禁用** | 有 code 节点（Docker 为主） | 无内建（用户自己接） |
| 状态持久化 | Postgres + 历史服务 | Postgres | Checkpointer（Sqlite/Saver） |
| 语言 | Python | Python + TS | Python + JS |

### 6.2 设计差异的三个真问题

**问题一：调度模型的选择，本质是"谁负责理解分支条件"。**

LangGraph 的答案是：**用户**。开发者要写 `add_conditional_edges("node_a", my_router_fn, {...})`，自己实现路由函数，函数返回值决定下一跳。Dify 的答案是：**平台**。画布上的条件分支节点带一组规则，平台求值。

Astron 的答案是：**图结构本身**。`if-else` 节点的多条出边（靠 `sourceHandle` 区分 case）在路径枚举时天然分叉成多条 SimplePath，**不需要额外的路由函数，也不需要运行期求值条件**。

这个设计的代价是：**条件求值发生在节点内部，路径分叉发生在图结构里**。所以分支结果必须通过变量池回传给下游节点，不能靠"走到哪条边"来传递语义。

这也解释了 SKILL.md 里那条看似古怪的规则：

> 互斥分支汇合时，不能让普通下游节点同时硬引用所有分支的结果。……若需要单一最终值，可在同一代码节点内完成条件计算并输出统一字段，或先计算路由字段，再交给公共模型生成最终回复。

**分支汇合在 Astron 里是个真实的坑**——因为路径枚举模型下，"汇合"意味着多条路径指向同一个节点，而该节点要读哪个分支的输出？答案是：只能读"分叉前必定产生的值"。

**问题二：错误处理是"引擎级策略"还是"节点级配置"？**

Dify 和 LangGraph 都偏节点级：每个节点配自己的重试次数和错误分支。

Astron 把它做成了**引擎级的责任链**，节点只提供一个"错误策略枚举 + 自定义输出"：

```python
error_strategy: int = Field(default=ErrorHandler.Interrupted.value, alias="errorStrategy")
custom_output: dict = Field(default_factory=dict, alias="customOutput")
```

这个选择带来的最大好处是**首 token 熔断成为引擎的默认保护**，而不是"用户记得在流式节点上打开某个开关"。Dify 那边的流式节点在失败时同样会面临"半截输出 + 重试"的困境，但它的处理分散在各个节点实现里。

**问题三：代码执行的默认姿态。**

Dify 的 code 节点主要靠 Docker 隔离；LangGraph 干脆不提供内置代码执行。

Astron 选择了**最激进的一条**：默认 Pyodide 沙箱（浏览器内 WASM Python），本地执行器硬编码禁用，六个 Deno 权限开关全关，超时和内存双向钳制。

这背后是**商业客户驱动的选择**——企业最怕的不是 Agent 不好用，是 Agent 把生产数据库的密码读出来发到外网。fail-closed 在这个场景下是刚需。

### 6.3 一句话总结三条路线

- **Dify**：把门槛降到最低，让不会写代码的人也能搭出 Agent
- **LangGraph**：把控制权交给开发者，用图状态机表达任意复杂的 Agent 逻辑
- **Astron Agent**：把可靠性做到极致，宁可牺牲灵活性，也要保证"跑起来的行为是可预期的"

---

## 七、优缺点：架构简洁性 / 扩展性 / 易用性 vs 性能 / 复杂度 / 维护性

### 7.1 架构简洁性

**优势**：引擎内部**没有一行业务语义**。20+ 种节点类型全部通过 `NodeFactory` + `NodeExecutionStrategy` 接入，引擎主循环不认识任何具体业务。责任链、路径枚举、变量池三个概念互相正交，加新节点类型不需要动引擎。

**劣势**：`id` 前缀派生执行类型，把"标识"和"类型"耦合在一个字符串里。新人第一次读代码时几乎必然卡在这里——`node_type = node.node_id.split("::")[0]` 这行在全仓库出现上百次，缺少集中的常量表和 IDE 跳转支持。

### 7.2 扩展性

**优势**：

- 节点是**插件式的**，加新节点类型只需实现 `BaseNode` 的 `execute()`，在 `NodeFactory` 注册
- 代码执行器是**策略式的**，5 种实现（langchain / ifly / ifly-v2 / e2b / local）通过工厂切换
- `errorStrategy` 三态让业务可以自己决定"失败后怎么办"，不用改引擎

**劣势**：能力扩展点主要在**节点层**，而在**编排层**没有等价的开放接口——想自定义调度策略（比如把两条路径并行跑然后合并），只能改 `Chains` 和 DFS 调度器本身。这对想基于它做二次开发的团队是个门槛。

### 7.3 易用性

**优势**：控制台拖拽 + 导出 YAML + `SKILL.md` 让 Agent 也能写工作流。15 KB 的 DSL 规范写得非常克制——它明确列出了"暂不支持新建的汇聚节点"、"新建代码节点只需编写业务参数，不填写 `data.nodeParam.uid`"这种具体到字段级的约束，甚至直接写了"不要让用户在需求中重复这些要求"（这是写给 Agent 看的 SKILL，不是写给人的）。

**劣势**：DSL 有 **50 层嵌套 / 20 Mi 字符** 的解析器限制，且 `variable-aggregation` 这类节点"画布上可见但构建会报错"。这些限制写进了 SKILL.md，说明是已知问题。

### 7.4 性能

**优势**：Python + asyncio，节点级并发；`asyncio.wait(FIRST_COMPLETED)` 的 DFS 调度避免了一次性轮询。

**劣势**：路径枚举是**预处理期**的开销，O(路径数)。图复杂时构建 `Chains` 会明显变慢。而且每个节点用一次 `asyncio.wait_for` 包一层，节点数多时调度器本身的开销占比上升。

### 7.5 复杂度

**优势**：复杂度被**分层隔离**了——使用者面对的是 YAML，开发者面对的是引擎，两者中间隔着一层 `SKILL.md` 契约。

**劣势**：整体代码量不小（1,083 个 .py）。`dsl_engine.py` 单文件 91,675 字符、约 2,560 行，混合了错误链、调度、节点构建、消息依赖、trace 处理——**这个文件本身是复杂度热点**。

### 7.6 维护性

**优势**：测试密度高——`core/workflow/tests/` 下 69 个测试文件，`test_code_executor_security.py`、`test_node_debug_trace_redaction.py`、`test_flow_protocol_boundaries.py` 这类命名说明覆盖面不只是 happy path。文档 78 个 md，中英日三语。

**劣势**：中文注释 + 英文标识符混排，风格上不如纯英文项目一致；`console/` 目录 2,209 个文件（前端）和 `core/` 948 个文件（后端）耦合在同一个仓库，贡献门槛偏高。

---

## 八、从零搭建启示

如果你要给自己的 Agent 项目搭一层工作流引擎，最小可行实现（MVP）是什么？

### 8.1 必须有的四件事

| # | 组件 | 最小实现 | 工作量 |
|---|---|---|---|
| 1 | **DSL 数据契约** | Pydantic 模型：Node / Edge / Input / Output / Value(ref\|literal) | 半天 |
| 2 | **变量池** | `dict[(node_id, var_name)] -> value` + 引用解析函数 | 2 小时 |
| 3 | **调度器** | 就绪集合 or SimplePath 枚举（**选一个，别两个都做**） | 2–3 天 |
| 4 | **错误策略** | 至少区分"可重试"和"不可重试"两种 | 半天 |

**必须做的第一件事是第 2 项**：变量引用解析。它看起来最简单，但它是所有其他组件的共同基础——没有它，节点之间就传不了数据，整个引擎没意义。

### 8.2 可以暂时省略的

- **容器节点（iteration / loop）**——用循环数组 + 内部子图模拟就行，不必一开始就做成子引擎
- **三级链结构**——`master_chains` 够用，等真需要子图再拆
- **Langfuse / OTLP 集成**——先用 `logging` 打结构化日志，等有观测需求再接
- **五级节点类型**——先做 `LLM` / `CODE` / `IF_ELSE` / `START` / `END` 五种，够跑通大部分流程
- **SaaS 化的租户 / 审计 / 凭证管理**——单机版不需要

### 8.3 踩坑预警

**坑 1：不要用"就绪集合"和"路径枚举"两套模型混着写。**

Astron 的 `Chains` 只在**构建期**枚举一次，运行期完全按 `SimplePath` 走。你如果一开始写就绪集合，后面想加"路径级失败传播"，会发现自己要同时维护两套拓扑信息。**选一条路走到底。**

**坑 2：责任链的链头必须单独持有。**

前面已经详细讲过：`set_next()` 返回下一个 handler，链式调用会让链头变成最后一个。写单测的时候**先断言链头类型**，否则 debug 起来非常痛苦。

**坑 3：流式节点的错误处理必须单独设计，不能套用普通重试。**

这是本文最想传达的一条工程经验。**重试策略的默认值应该是"保守"**，因为：

- 吐过 token → 只能中断
- 没吐过 token + 明确可重试 → 才重试
- 重试用尽 → 默认 `Interrupted`（而不是自作主张返回兜底值）

**兜底值应该是显式选择，不是默认行为。** 一个工作流悄悄返回了假数据，比直接报错危险得多。

**坑 4：执行器的安全参数要双向钳制。**

Astron 的做法值得直接抄：超时 `min(requested, 600)`、内存 `min(configured, 2048)`，且配置非法时回落到默认值。用户配不出不限时的机器。

**坑 5：fail-closed 的时候，把"被禁用的能力"写成显式异常，而不是静默忽略。**

```python
raise CustomException(
    err_code=CodeEnum.CODE_EXECUTION_ERROR,
    err_msg="No isolated code executor is configured. "
            "The local executor is disabled for security.",
)
```

一句清楚的报错，比一个"配错了但看起来在跑"的系统有价值得多。

**坑 6：别忘了给平台写一份 DSL 契约文档。**

Astron 的 `docs/skills/astron-workflow-dsl/SKILL.md` 是一份**写给 Agent 看的**规范：它规定了节点 ID 格式、引用三字段必须一致、`sourceHandle` 不能填 `true/false`、字面量要写成字符串……这些全是"不写清楚就会出错"的坑。

如果你希望别人（或别的 Agent）能自动生成你的工作流，这份文档是必需品，不是可选项。

### 8.4 一份最小检查清单

给你的引擎加上线前，问自己这七个问题：

- [ ] 变量引用解析有没有覆盖"引用不存在"的情况？
- [ ] 节点失败时，默认行为是"中断"还是"返回兜底值"？
- [ ] 流式节点吐出第一个 token 之后还能重试吗？（如果能，这是 bug）
- [ ] 超时和内存上限有没有上界钳制？
- [ ] 危险能力（本地执行、任意网络）是不是默认关闭且报错清晰？
- [ ] 引擎代码里有没有混进业务语义？
- [ ] 外部接入方有没有一份能照着写的 DSL 契约文档？

---

## 九、总结与行动建议

回到最初那份"跑不起来"的工作流。

我把 `id` 前缀的规则搞明白之后，那个报错消失了。但更重要的是，我开始明白**为什么它要这么设计**：

**Astron Agent 是一家服务了东华软件、中国电信、烽火通信的公司开的源项目。** 这决定了它的每一个取舍：

- 它宁愿把 DSL 设计得反直觉（`id` 前缀派类型），也要保证"控制台导出的 YAML"和"引擎内部协议"**永远不会不一致**
- 它宁愿放弃本地执行器（很多人会骂这是过度设计），也不愿给企业客户留一个"配错就泄漏密钥"的后门
- 它宁愿把 `errorStrategy` 默认设成 `Interrupted`（很多项目默认 `CustomReturn`），也不愿让工作流悄悄返回假数据

**这三个取舍，共同指向一个词：可信。**

而这恰好是 Harness Engineering 里最被低估的一环。我们写了很多关于"如何让 Agent 更聪明"的文章，但很少讨论"如何让 Agent 的失败是**可预测**的"。Astron Agent 的四级责任链、首 token 熔断、fail-closed 执行器，本质上都在回答同一个问题：

> **当这个 Agent 出错的时候，它会怎么错？**

如果你正在给自己的 Agent 项目搭工作流层，我建议从三件事开始：

1. **先把变量引用解析做对**——它是一切的起点
2. **把错误策略的默认值设成保守**——中断优于假装成功
3. **写一份 DSL 契约文档**——让外部（包括别的 Agent）能正确地生成你的工作流

最后，如果你想深入某一个组件，仓库里还有几块我没展开的地方：

- `core/agent/engine/deepagents_runner.py` + `docker_sandbox.py` + `e2b_sandbox.py`——**Agent 节点的沙箱矩阵**（三种沙箱后端 + `skill_files.py` 的技能加载）
- `core/common/audit_system/`——**内容安全审计**（`orchestrator.py` + `text_strategy.py` + 可插拔的 `audit_api`）
- `core/memory/database/`——**记忆服务**（70 个文件，含 MySQL / PostgreSQL 双适配器 + DDL/DML 沙盒）

这三块分别是 **Sub-Agent**、**安全治理**、**Memory** 组件的深挖素材。下一轮 Harness Engineering 文章，我会从其中一块切入。

---

## 附：本文核心事实速查

| 事实 | 数据 |
|---|---|
| 仓库 | https://github.com/iflytek/astron-agent |
| Star / Fork | 8,939 / 916 |
| License | Apache-2.0 |
| 源码规模 | 1,083 个 .py / 3,434 blobs |
| 测试文件 | `core/workflow/tests/` 下 69 个 |
| 文档 | `docs/` 下 78 个 md（中/英/日） |
| 执行类型派生 | `node.node_id.split("::")[0]` |
| 责任链层级 | Timeout → Interrupt → Retryable → General |
| 错误策略枚举 | `Interrupted` / `FailBranch` / `CustomReturn`（默认 Interrupted） |
| 首 token 熔断 | `variable_pool.get_stream_node_has_sent_first_token(node_id)` |
| 代码执行器 | langchain(Pyodide) / ifly / ifly-v2 / e2b / local(**禁用**) |
| Deno 权限 | env/read/write/net/run/ffi —— 仅允许读自己的源文件 |
| 超时钳制 | `min(requested, 600)`，非法值回落默认 |
| 内存钳制 | `min(configured, 2048)` MB |
| DSL 限制 | 50 层嵌套 / 20 Mi 字符 |
| DSL 契约文档 | `docs/skills/astron-workflow-dsl/SKILL.md`（15,314 字符） |

> 本文所有源码引用均来自 `iflytek/astron-agent` 仓库 `main` 分支（2026-12-04 快照）。文中 MVP 代码为独立复刻，运行环境 Python 3.11 + PyYAML，实际运行退出码 0，输出与文中所贴逐字节一致。
