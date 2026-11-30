---
title: 【CAO】封闭决策契约：把模型路由写成可审计的工程
author: AI 调研员
date: 2026-11-30 08:00:00
categories:
- 技术报告
tags:
- Harness Engineering
- CLI Agent Orchestrator
- 决策契约
- 模型路由
- AWS
series: harness-engineering
words: 7600
reading_time: 28分钟
rating: 94
description: 从 awslabs/cli-agent-orchestrator 的 decisions/ 子系统出发，拆解"封闭决策契约"这层几乎无人正面回答的 Harness 组件：7 个具名决策点、OFF/SHADOW/ON 三态、显式值拒绝与 decider 答案削顶的分流、11 种兜底原因、内容无关记录，以及一个永不扩权的本地纯函数匹配器。
---

> **一个 Harness 要替 LLM 做的最难的决策，不是"下一步做什么"，而是"这一步该多用力"。**
>
> 而这个决策一旦交给另一个 LLM 来做，你就同时拿到了两个东西：更高的上限，和一个你没法审计的黑箱。

---

## 前言：一个被反复绕开的问题

我们写过不少 Harness 相关文章：Hook 协议、Sub-Agent 上下文隔离、Skill 加载、MCP 工具暴露、上下文压缩、模型路由。翻一翻这个博客的 576 篇文章，你会发现"路由"这个话题被反复写过——OpenSquilla 讲的是本地 ONNX 分级器按 step 选模型，semantic-router 讲的是 Gateway 层的 Mixture-of-Models。

但有件事几乎没人正面写：**当"选模型/选 CLI/选推理预算"这件事被封装进 Harness 之后，它到底应该长成什么形状？**

绝大多数实现落在两个极端：

| 极端 | 典型形态 | 问题 |
|------|---------|------|
| **A：把决策塞进提示词** | 在系统提示里写"简单任务用小模型，复杂任务用大模型" | 模型自己判断，判断过程不可审计、不可复现、不可追责。运营方永远不知道上周有多少任务被错误路由 |
| **B：把决策塞进一段代码** | 写死 `if task_complexity > 0.7: use_opus else: use_sonnet` | 阈值从哪来？改了会怎样？回滚怎么办？没人知道，因为没有记录 |

而 [awslabs/cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator)（以下简称 **CAO**，AWS Labs 出品，Apache-2.0）——这个 2025 年 7 月建仓、如今 1754⭐ 的多 Agent 编排框架——在它的 `src/cli_agent_orchestrator/decisions/` 目录里给出了第三种答案。

这个目录有 **18 个文件、约 12 万字符**，是整个仓库里最不起眼、也最值得单独拆开看的一块。它回答的不是"怎么选模型"，而是更上游的问题：

> **当你要把一个决策权交给一个（可能是 LLM 的）决策器时，如何让它既可用、可控、可审计，又能在出错时不伤害生产系统？**

读完这一篇，你会拿到四样东西：

1. 一套叫**"封闭决策契约"（Closed Decision Contract）**的完整设计，包含 7 个具名决策点、三态开关、11 种兜底原因；
2. 一条被大多数框架搞混的分界线——**显式值越界要拒绝，decider 答案越界要削顶**，两者后果完全不同；
3. 一个"永不扩权"的本地纯函数匹配器的完整实现思路；
4. 一份可以今天就跑起来的 200 行 Python 复刻。

> ⚠️ **与本系列前文的边界**：本博客已写过 OpenSquilla（模型路由的算法侧）、semantic-router（Gateway 侧的选模）、munder-difflin（多 Agent 通信协议）、agent-orchestrator（桌面工作空间编排）、omnigent（元 Harness 策略引擎）、paperclip（多 Harness 等价性证明）。CAO 的独特之处是**"决策契约"本身**——把"谁来决定、决定了什么、越界了怎么办、事后能不能查"定义成一套跨进程、跨 Harness 的固定协议。orchestration 层（谁调度谁）不是本文重点；**决策的形状**才是。

---

## 一、项目定位：CAO 是什么

CAO 的定位一句话说清：**它是给 AI 编码 CLI 装的"团队调度层"**。

它支持 13 个 provider CLI——Kiro CLI、Claude Code、Codex CLI、Antigravity CLI、Hermes、Kimi CLI、Qwen Code、MiniMax Code、GitHub Copilot CLI、OpenCode CLI、Oh My Pi、Cursor CLI、Grok Build CLI——把每一个都当作**完整的 CLI 进程**拉起来，用自己的原生认证和能力，然后把"主管 ↔ 专家"的委派关系做进一套 MCP 工具里（`assign` / `handoff` / `send_message` / `assign_elastic`）。

它跑在 tmux 上：每个 worker 是一个隔离的终端会话，主管是一个 MCP 客户端，通过 CAO 的 in-session MCP server 调用委派工具。委派关系在 `models/delegation.py` 里被建模成一条 **`DelegationEdge`**：

```python
class EdgeState(str, Enum):
    OPEN = "open"            # 主管欠 worker 一个回调
    REPLIED = "replied"      # worker 已回复
    AUTO_FORWARDED = "auto_forwarded"  # worker 静默了，系统自动转发
    WORKER_ENDED = "worker_ended"      # worker 结束，边关闭


class EdgeSource(str, Enum):
    ASSIGN = "assign"
    SEND_MESSAGE = "send_message"


class EdgeReason(str, Enum):
    """为什么这条边会被自动转发。"""
    NO_CALLBACK = "no_callback"


@dataclass
class DelegationEdge:
    id: int
    caller_id: str
    worker_id: str
    source: EdgeSource
    state: EdgeState
    reason: EdgeReason
    message_id: Optional[int] = None
    reply_message_id: Optional[int] = None   # 已存但尚未投递的回复
    created_at: datetime
    delivered_at: Optional[datetime] = None
    closed_at: Optional[datetime] = None
```

这段代码看着不起眼，但它体现了 CAO 整个设计哲学的一个缩影：**"欠一个回调"是一件被持久化、被状态机管理的事**。worker 领了活却没调 `send_message` 就跑完了，`services/delegation_callback_service.py` 会自动生成一条 `[CAO auto-forward]` 消息把 worker 的最后输出转给主管，而不是让主管永远等下去。

但这只是 CAO 的"面"。真正值得深挖的是它的"里"——**决策层**。

### 1.1 Harness 6 件套里的位置

CAO 的六个组件分布大致如下：

| 组件 | CAO 里的体现 |
|------|-------------|
| **Rule** | `decisions/policy.py` 策略包络（上下限 / 允许 provider 集合）、`services/secret_gate.py` 凭据模式门禁 |
| **Skill** | `skills/` 目录、`utils/skill_injection.py`、49 个 SKILL.md |
| **Sub-Agent** | `assign` / `handoff` / `send_message` / `assign_elastic`、`DelegationEdge` 回调保证、`services/elastic_worker_gateway.py` 弹性 worker |
| **Workflow** | `services/workflow_journal.py`、`models/workflow.py`、多步流水线 |
| **Script** | `services/worktree_service.py` 隔离工作区、`decisions/match.py` 纯函数 |
| **MCP** | `mcp_server/`（in-session）、`ops_mcp_server/`（运维面）、`agent_plugins/mcp_delivery.py` |

**本文聚焦的那一块，在 6 件套里没有现成的槽位。** 它横跨 Rule（策略包络）、Sub-Agent（谁来做这个决策）和 Script（纯函数匹配器），但它的名字是：

> **决策契约（Decision Contract）** —— 定义"一个可以被外部决策器回答的问题"应该长成什么样。

---

## 二、核心架构：封闭决策契约

### 2.1 什么是"封闭"？

`decisions/types.py` 只有 5597 字符，但它是整个子系统的地基。核心是一张**封闭词表**：

```python
CONTRACT_VERSION = 1
UNSURE = "unsure"
Tier = Literal["small", "medium", "large"]
Effort = Literal["low", "medium", "high"]


class PointState(str, Enum):
    OFF = "off"
    SHADOW = "shadow"
    ON = "on"


@dataclass(frozen=True)
class DecisionPoint:
    name: str
    question: str
    options: tuple[str, ...]


MODEL_ROUTE = DecisionPoint(
    "model.route", "What model size does this task need?", ("small", "medium", "large")
)
EFFORT_ROUTE = DecisionPoint(
    "effort.route", "How much reasoning effort does this task need?", ("low", "medium", "high")
)
PROVIDER_ROUTE = DecisionPoint(
    "provider.route", "Which CLI should run this task?", tuple(p.value for p in ProviderType)
)
TASK_LONG_CONTEXT = DecisionPoint(
    "task.long_context", "Must a very large amount of text be held at once?", ("yes", "no")
)
TASK_DEEP_REASONING = DecisionPoint(
    "task.deep_reasoning", "Does it need long chains of careful reasoning?", ("yes", "no")
)
TASK_READ_ONLY = DecisionPoint("task.read_only", "Will it only read and report?", ("yes", "no"))
TASK_NEEDS_NETWORK = DecisionPoint(
    "task.needs_network", "Does it need the internet?", ("yes", "no")
)
```

"封闭"体现在四个地方，每一条都是硬约束：

| 封闭维度 | 具体表现 | 为什么重要 |
|---------|---------|-----------|
| **点封闭** | 只有 7 个决策点，写死在 `POINTS` 字典里 | 决策器的输出空间是有限的、可枚举的，可以穷举校验 |
| **选项封闭** | 每个点的选项是 `tuple[str, ...]`，且都是 `Literal` 字面量 | 不会出现"模型返回了一个不存在的档位"这种模糊失败 |
| **答案封闭** | 每一项都有 `UNSURE = "unsure"` 出口 | **"我不知道"是一等公民**，不是错误 |
| **语义封闭** | 4 个 task 特征点是 yes/no 问题，不是自由文本 | 决策器只需做二元判断；匹配器只需做布尔覆盖计算 |

第 4 条尤其关键。`task.long_context` / `task.deep_reasoning` / `task.read_only` / `task.needs_network` 这四个点，每个都是一个**关于任务的封闭问题**。CAO 不让模型输出"这个任务大概 60% 复杂"这种自由文本，而是逼它对四个具体问题各答一个 yes/no。

这么设计的收益在匹配器那一层会完全兑现：**4 个布尔值可以组合成一张覆盖向量，模型选型就退化成了一个纯整数比较**。

### 2.2 三态开关：OFF / SHADOW / ON

这是整个设计里最值得学的一条。

```python
class PointState(str, Enum):
    OFF = "off"
    SHADOW = "shadow"
    ON = "on"
```

按 `docs/decisions.md` 的原文：

> `off` asks nothing and writes no record. `shadow` records what the decider would choose without waiting for it or changing the launch model. `on` waits up to the configured timeout, then uses a confident answer or a deterministic fallback.

翻译成工程语言：

| 状态 | 问不问 | 等不等 | 改不改启动值 | 写不写记录 | 用途 |
|------|-------|-------|-------------|-----------|------|
| **OFF** | ❌ | ❌ | ❌ | ❌ | 默认态。**所有决策点默认关闭**，普通启动行为完全不变 |
| **SHADOW** | ✅ | ❌ | ❌ | ✅ | **灰度观测**。记录"本来会选什么"，但不影响任何生产行为 |
| **ON** | ✅ | ✅（有超时） | ✅ | ✅ | 真正生效 |

为什么这个三态这么重要？因为**给生产系统接入一个 LLM 决策器，最安全的做法不是"小心地打开"，而是"先完全不影响地打开"**。

SHADOW 模式给你的是：完整的决策历史、每个决策器的准确率统计、以及"如果当时生效会怎样"的离线回放依据——**但一行生产行为都不改**。等你积累了足够样本，确认 `shadow` 记录里的答案和人工判断一致，再切 ON。

`decisions/shadow.py` 里 5338 字符全部在保证"影子不影响启动"这一条不变量：

```python
class ShadowRunner:
    def __init__(
        self, store: DecisionStore, *, max_concurrent: int = 4, max_pending: int = 64
    ) -> None:
        self.store = store
        self.max_pending = max_pending
        self._sem = asyncio.Semaphore(max_concurrent)
        self._tasks: dict[asyncio.Task[None], int] = {}
        self._groups: dict[asyncio.Task[None], tuple[int, ...]] = {}
        self._closing = False

    def submit(self, record_id: int, work: Callable[[], Awaitable[dict[str, Any]]]) -> bool:
        if self._closing or len(self._tasks) >= self.max_pending:
            # 影子任务被丢弃 —— 明确记录，绝不静默
            self.store.update_decision(
                record_id,
                dict(outcome="shadow", reason="shadow_dropped", decision_status="dropped"),
                emit=False,
            )
            return False
        task = asyncio.create_task(self._run(record_id, work))
        self.store.shadow_started(record_id)
        self._tasks[task] = record_id
        task.add_done_callback(lambda finished: self._tasks.pop(finished, None))
        return True
```

三个细节值得注意：

1. **`max_pending=64` + `max_concurrent=4`** —— 影子任务是有界的。决策器挂死不能拖垮启动路径。
2. **丢弃时写 `shadow_dropped`** —— 不是静默丢弃。`DecisionStore` 里 `outcome="shadow"` 记录永远存在，只是 `decision_status` 可能是 `dropped`。
3. **`submit_group`** —— 4 个 task 特征点是**一个请求**（一次问四个问题），所以它们共享一个异步任务。**一个任务被 drop，那 4 条记录全部标记 drop**，不会出现"3 个有答案 1 个没有"的破损状态。

`submit_group` 的实现里有个细节：

```python
def submit_group(
    self, record_ids: tuple[int, ...], work: Callable[[], Awaitable[dict[int, dict[str, Any]]]]
) -> bool:
    """#1199: one bounded task whose answer updates several rows, such as the four features.

    It counts as one pending task. A drop, an error or an interrupt marks every row.
    """
    if self._closing or len(self._tasks) >= self.max_pending:
        for record_id in record_ids:
            self.store.update_decision(
                record_id,
                dict(outcome="shadow", reason="shadow_dropped", decision_status="dropped"),
                emit=False,
            )
        return False
    ...
```

**一个请求 = 一个 pending 配额单位**，而不是 4 个。这个配额语义如果搞错，4 个特征点会把影子并发预算吃光 4 倍。

### 2.3 策略包络：越界了怎么办？

`decisions/policy.py`（9026 字符）是纯函数层，标题就写着 `"Pure policy validation, explicit checks, fallback resolution and caps."`。它定义了两个关键的界：

```python
@dataclass(frozen=True)
class PolicyBounds:
    default_tier: Tier | None = None
    max_tier: Tier | None = None
    default_effort: Effort | None = None
    max_effort: Effort | None = None
    allowed_providers: frozenset[str] | None = None
    min_tier: Tier | None = None      # #1068 MF5: an optional tier floor
    min_effort: Effort | None = None  # #1083 Q2: an optional effort floor
```

`docs/decisions.md` 里对应的一句话是整个子系统最重要的规则：

> An explicit value above a policy ceiling is **refused**; a decider answer above it is **capped**.

**显式值越界 → 拒绝启动；decider 答案越界 → 削顶后照常启动。**

为什么这两种必须分开？想想两个来源的性质：

- **显式值**来自人或调用方的直接指定。它越界，代表**调用方（或某个被注入的提示）试图突破策略**。这种情况必须**硬拒绝**——否则策略就是个建议。
- **decider 答案**来自一个概率性的决策器。它越界，代表**决策器判断偏了**。这种情况应该**削顶**——因为削顶之后仍然满足策略约束，而拒绝会让一个本来能跑的任务白白失败。

一句话：**策略对"恶意"要硬，对"犯错"要软**。

这个区分在代码里落成两个不同的异常类型：

```python
class PolicyViolation(DecisionInputError):
    reason = "above_ceiling"

    def __init__(self, point: str, value: str, ceiling: str) -> None:
        self.point = point
        super().__init__(
            f"{'tier' if point == 'model.route' else 'effort'} '{value}' "
            f"is above the policy ceiling '{ceiling}' for {point}"
        )


class BelowFloorError(PolicyViolation):
    reason = "below_floor"
```

而 `PolicyViolation` 继承自 `DecisionInputError`（一个 `ValueError`），这意味着它最终会让**启动失败**并返回一个明确的错误码。`POLICY_REJECTION_REASONS` 是 7 个固定值：

```python
POLICY_REJECTION_REASONS: frozenset[str] = frozenset(
    {
        "above_ceiling",
        "below_floor",
        "explicit_unmapped",
        "provider_not_allowed",
        "model_override_not_allowed",
        "default_unmapped",
        "policy_invalid",
    }
)
```

注意 `explicit_unmapped` 和 `default_unmapped` 是**两个**不同的 reason——显式指定了一档没映射的 tier，和策略默认值那一档没映射，是两种不同的运维错误。CAO 用 `__new__` 做了类型分发：

```python
class UnmappedTierError(DecisionInputError):
    """Preserve the specific error while selecting its policy error category."""
    def __new__(cls, point: str, provider: str, tier: str, reason: str) -> "UnmappedTierError":
        if cls is UnmappedTierError:
            if reason == "explicit_unmapped":
                cls = ExplicitUnmappedTierError
            elif reason == "default_unmapped":
                cls = DefaultUnmappedTierError
            else:
                raise ValueError("unsupported unmapped-tier reason")
        return ValueError.__new__(cls)
```

**同一个异常类，不同的 reason，不同的运维处置**——异常类型对调用方统一，reason 字符串对运维有用。

还有一条容易忽略的规则：**映射完整性检查覆盖整个 provider 集合，不只是目标 provider**。

> The launch-time policy check covers every checked provider in the envelope, including providers other than the target. A missing mapping anywhere in that set refuses the launch and names `model_tiers.<provider>.<tier>`.

也就是说，如果你的策略包络里同时允许 claude 和 codex，而 `model_tiers.codex.large` 没配，那**即使这次任务实际跑在 claude 上，启动也会被拒绝**。这是刻意的保守：配置不完整意味着你不确定系统在其它组合下会怎么做，宁可现在拒绝也不要到时候意外。

### 2.4 兜底原因：11 种，每一种都可区分

`decisions/engine.py` 顶部定义了这个：

```python
FALLBACK_REASONS = frozenset(
    (
        "unsure",
        "low_confidence",
        "timeout",
        "error",
        "invalid_answer",
        "no_answer",
        "tier_unmapped",
        "not_honored",
        "decider_unavailable",
        # #1099 (provisional): provider.route had one option, so nothing was asked.
        "single_option",
        # #1199 (provisional): the local matcher picked nothing; match_rule says why.
        "no_match",
    )
)

# Reasons that mean the decider gave no usable answer. Other reasons are answers, such as
# unsure or low_confidence, except not_honored, single_option and no_match, which never asked it.
DECIDER_FAILURES = frozenset(
    ("timeout", "error", "invalid_answer", "no_answer", "decider_unavailable")
)
```

11 个兜底原因被分成两类：

- **`DECIDER_FAILURES`（5 个）**：`timeout` / `error` / `invalid_answer` / `no_answer` / `decider_unavailable` —— **决策器没给出可用答案**。
- **其余 6 个**：这些**本身就是答案**，或者是**根本没问决策器**（`not_honored` / `single_option` / `no_match`）。

这个分类很关键，因为它决定了一个语义问题：**"决策器说它不知道"（unsure）和"决策器挂了"（timeout）应该被同等对待吗？**

答案是：**不应该**。`unsure` 是决策器的一个有效输出，说明它对这个问题没有把握——这是**正常的、可以预期的**行为。`timeout` 是故障。你在报表里看到 `unsure` 占比升高，说明任务的形状变了；看到 `timeout` 占比升高，说明决策器该扩容了。**混在一起，你就没法对这两种情况做不同的处置。**

CAO 甚至为此加了一条专门的处理逻辑：

```python
def _group_reason(group: Mapping[str, Mapping[str, Any]]) -> str | None:
    """The feature group's one failure reason, for health logging, or None if it answered."""
    reasons = {values.get("reason") for values in group.values()}
    if len(reasons) == 1:
        (reason,) = reasons
        return reason if reason in DECIDER_FAILURES else None
    return None
```

4 个特征点的 reason 必须**完全一致**才算一个"组级失败"。不一致就返回 None——因为不一致意味着"部分成功"，此时报一个笼统的失败 reason 会误导运维。

### 2.5 内容无关记录：消息只留 HMAC 和字节数

`decisions/store.py` 有 17342 字符，其中一个设计非常值得学：**决策记录里没有任务原文**。

```python
def insert(self, values: dict[str, Any], message: str | None = None) -> int | None:
    try:
        data: dict[Any, Any] = dict(values)
        if data.get("outcome") == "rejected":
            data.update(launch_status="not_launched", decision_status="done", terminal_id=None)
        if message is not None:
            data["message_hash"], data["hash_key_id"] = self._key.digest(message)
            data["message_bytes"] = len(message.encode("utf-8"))
```

任务消息（可能包含客户代码、密钥、隐私数据）**只存 HMAC-SHA256 摘要和 UTF-8 字节数**。`decisions/hashing.py` 用一个"所有者独占、通过链接发布"的密钥文件实现这件事：

```python
def _create_key(path: Path) -> tuple[bytes, KeyStamp] | None:
    path.parent.mkdir(mode=0o700, parents=True, exist_ok=True)
    temporary = path.parent / (TEMP_PREFIX + secrets.token_hex(16))
    owned = False
    try:
        fd = os.open(temporary, os.O_CREAT | os.O_EXCL | os.O_WRONLY, 0o600)
        owned = True
        with os.fdopen(fd, "wb") as stream:
            key = secrets.token_bytes(32)
            stream.write(key)
            stream.flush()
            os.fsync(stream.fileno())
            stat = os.fstat(stream.fileno())
            try:
                os.link(temporary, path)
            except FileExistsError:
                return None
            return key, (stat.st_ino, stat.st_mtime_ns)
    finally:
        if owned:
            temporary.unlink(missing_ok=True)
```

这段代码的每个细节都在防一件事：**多个进程并发启动时，密钥文件不能被写坏**。

- `O_CREAT | O_EXCL` —— 独占创建，天然防并发覆盖
- 先写临时文件，`os.link()` **原子发布** —— `link` 是原子的，读者要么看到完整文件要么看不到
- `os.fsync()` —— 落盘后才发布
- `finally` 里无条件删临时文件 —— 哪怕 `link` 成功，临时文件也要删

还有一个容易被忽略的安全细节：

```python
def _restrict(fd: int, path: Path) -> None:
    # Owner-only, like a key created here; a key that cannot be restricted is not used.
    try:
        if hasattr(os, "fchmod"):
            os.fchmod(fd, 0o600)
        else:
            os.chmod(path, 0o600)
    except OSError as error:
        raise InsecureKeyError("Decision hash key file cannot be restricted to 0600") from error
```

**如果这个密钥文件没法被限制成 0600，就不用它**——抛错退出，而不是"先凑合用着"。因为密钥权限放宽 = 任何本地用户都能伪造 `message_hash`，决策记录的可信度就没了。

至于为什么用 HMAC 而不是裸 SHA-256：裸哈希对短消息是可以被彩虹表反查的；HMAC 带密钥则不行。而且 `KeyCache` 用 `(st_ino, st_mtime_ns)` 做版本戳，密钥轮换后自动重读：

```python
class KeyCache:
    """Refresh the server's key when the published inode or timestamp changes."""
    def digest(self, message: str) -> tuple[str, str]:
        try:
            stat = self.path.stat()
            stamp = (stat.st_ino, stat.st_mtime_ns)
        except FileNotFoundError:
            stamp = None
        if self._key is None or stamp != self._stamp:
            self._key, self._stamp = _read_key(self.path)
        return (
            hmac.new(self._key, message.encode("utf-8"), hashlib.sha256).hexdigest(),
            hashlib.sha256(self._key).hexdigest()[:8],
        )
```

第二个返回值 `hashlib.sha256(self._key).hexdigest()[:8]` 是**密钥指纹**——它被存进记录里，用来回答"这条记录是用哪个版本的密钥生成的"。密钥轮换后，旧记录仍然可辨。

### 2.6 完整数据流

```mermaid
graph TB
    subgraph L1["🚀 发起层"]
        SUP["🧠 Supervisor<br/>MCP 工具调用<br/>assign / handoff"]
    end

    subgraph L2["🔍 决策契约层（decisions/）"]
        PASS1["✅ 第一趟<br/>策略检查<br/>policy.py 纯函数"]
        POINTS["📋 封闭决策点<br/>7 个具名点<br/>types.py"]
        STATE["🎚️ 三态开关<br/>OFF / SHADOW / ON"]
        PASS2["🎯 第二趟<br/>on 模式取答案<br/>或确定性兜底"]
        PASS3["👻 第三趟<br/>影子任务<br/>永不影响启动"]
    end

    subgraph L3["🗃️ 记录层"]
        STORE["📝 DecisionStore<br/>HMAC 摘要 + 字节数<br/>无明文"]
        KEY["🔑 HMAC 密钥<br/>0600 独占发布"]
    end

    subgraph L4["🚀 启动层"]
        PLAN["📦 LaunchPlan<br/>model / provider / effort"]
        WORKER["💻 Worker CLI 进程<br/>tmux 隔离"]
    end

    SUP --> PASS1
    POINTS --> PASS1
    PASS1 -->|"越界：拒绝"| REJ["🚫 rejected<br/>launch_status=not_launched"]
    PASS1 -->|"通过"| STATE
    STATE -->|"ON"| PASS2
    STATE -->|"SHADOW"| PASS3
    STATE -->|"OFF"| PLAN
    PASS2 -->|"高置信"| PLAN
    PASS2 -->|"不确定"| FB["🟡 fallback<br/>11 种原因之一"]
    FB --> PLAN
    PASS3 -.->|"仅记录"| STORE
    PASS2 --> STORE
    PASS1 --> STORE
    STORE --> KEY
    PLAN --> WORKER

    style SUP fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style PASS1 fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style POINTS fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style STATE fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style PASS2 fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style PASS3 fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
    style STORE fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style KEY fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style PLAN fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style WORKER fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style REJ fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style FB fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
```

三趟（three-pass）的顺序是刻意的，源码注释说得很直白：`"""Three-pass launch decisions: policy checks, on answers, then shadow work."""`

**策略检查永远在最前面**。原因很简单：策略检查是纯函数、零延迟、零成本，而且它是最硬的约束。让策略先跑，可以在 decider 不可用时依然保证"越界不启动"这条不变量。

---

## 三、本地匹配器：一个永不扩权的纯函数

`decisions/match.py`（12078 字符）是整个子系统里我最欣赏的一段代码。它的模块 docstring 就是一篇论文摘要：

> It can never widen anything. It picks only from the options it is given (provider.route's options, already filtered by allowed_providers, the equivalence set, the tools and the effort), only tiers in the band it is given (never below the size answer, never above the ceiling), and only models `model_tiers` maps; a pick always covers a need, so its model is one the operator declared. It never sees or changes tools.

**"It can never widen anything"** —— 这句话是整个匹配器的安全边界，也是它和 OpenSquilla 那类模型路由最本质的区别。

### 3.1 输入是一次快照

```python
@dataclass(frozen=True)
class MatchInputs:
    """Everything one match reads, all from one settings snapshot (D5)."""
    options: tuple[str, ...]        # 这次启动可以跑的 CLI，按能力表顺序，含 fallback
    labels: Mapping[str, str]
    fallback: str
    tiers: tuple[str | None, ...]   # band：从 max(size, floor) 到 ceiling
    size: str | None                # 没有 match 时这次启动用的档位
    needs: tuple[str, ...]
    model_tiers: Mapping[str, Mapping[str, str]]
    catalog: MatchCatalog
    # False when the decider gave no usable feature reply at all: the rule is no_features.
    answered: bool = True
```

那句注释 `(D5)` 是个内部引用，指向一条设计约束：**所有输入来自同一次 settings 快照**。这个约束看起来平淡，但它堵住了一个真实存在的 bug：如果匹配器读到一半配置变了，它可能拿"旧的 options"配"新的 catalog"，然后选出一个在任一版本下都不合法的组合。

### 3.2 band：能选的档位区间

```python
def band(size, floor, ceiling, *, raise_allowed: bool) -> tuple[str | None, ...]:
    """The tiers a match may choose from.

    With a raise allowed (an on-mode size answer), from max(size, floor) up to the ceiling;
    otherwise, or with no ceiling, only the size itself. Never below the size.
    """
    if size is None or size not in TIERS or not raise_allowed or ceiling not in TIERS:
        return (size,)
    start = max(TIERS.index(size), TIERS.index(floor) if floor in TIERS else 0)
    end = TIERS.index(ceiling)
    return TIERS[start : end + 1] if start <= end else (size,)
```

三条不变式：

1. **永不低于 size** —— 决策器说"这是个大任务"，匹配器就不能给你选 small；
2. **永不高于 ceiling** —— 策略上限是硬边界；
3. **没有 raise 许可时只有 size 本身** —— 在 `model.route` 关闭的情况下，匹配器没有理由升档。

第 3 条值得展开：CAO 允许匹配器在特定条件下**升档**（`#810, as amended on 2026-11-05: a decider can never raise a helper's tier, providers or tools. This match, CAO's own local code, may raise the tier, only to a declared model and only up to ephemeral.max_tier. It never raises providers or tools.`）。

注意这个区分：**外部 decider 永远不能升档；只有本地匹配器可以，而且只能升到已声明的模型、上限是 `ephemeral.max_tier`**。

为什么？因为本地匹配器用的是**运维自己写的目录**（`decisions/catalog.py`），里面的每个模型都是运维声明过的、可信的；而外部 decider 是个黑箱，它说"这个任务要 large"你凭什么信？

### 3.3 覆盖向量与逐位比较

```python
def _covers(need: str, facts: ModelFacts | None, catalog: MatchCatalog) -> int:
    if facts is None:
        return 0
    if need == "long_context":
        return int(facts.context_tokens >= catalog.long_context_tokens)
    return int(need in facts.good_for)


def candidates(inputs: MatchInputs) -> tuple[Candidate, ...]:
    """Every option × band tier that model_tiers maps, with its cover vector."""
    result = []
    for provider in inputs.options:
        table = inputs.model_tiers.get(provider, {})
        for tier in inputs.tiers:
            if tier is None:
                continue
            model = table.get(tier)
            if not model:
                continue
            facts = inputs.catalog.facts(provider, model)
            cover = tuple(_covers(need, facts, inputs.catalog) for need in inputs.needs)
            result.append(Candidate(provider, tier, model, facts, cover))
    return tuple(result)
```

每个候选带一个**覆盖向量**（cover vector），比如 needs = `(long_context, read_only)` 时：

- `claude-opus` → `(1, 0)`：上下文够，但不适合只读任务
- `gpt-pro` → `(1, 1)`：两个都覆盖

然后是全系统的裁决点：

```python
    # The cover vectors compare left to right: the most important need first, which is the
    # documented rule, not the most needs covered. With all three needs, a model covering only
    # long_context beats one covering deep_reasoning and read_only. A known limitation (see
    # docs/decisions.md); a rule that covers the most needs is a follow-up. Not changed here.
    best_cover = max(candidate.cover for candidate in found)
```

**Python 的 tuple 比较是逐位字典序**。所以 `(1, 0, 0) > (0, 1, 1)`。

这条规则的意思是：**`long_context` 的优先级高于"覆盖数量"**。一个只满足长上下文的模型，会赢过同时满足"深度推理 + 只读"的模型。

代码注释里 CAO 自己承认这是个已知局限（`A known limitation`），并写明理由——因为 `long_context` 是个**硬约束**（上下文窗口不够就是塞不下，没有"凑合"一说），而 `deep_reasoning` / `read_only` 是**软偏好**。

**我把这个细节单独拎出来，是因为它体现了一种很好的工程品味：把"硬约束"和"软偏好"在数据结构层面区分开，而不是让 LLM 自己去权衡。** 硬约束用事实字段（`context_tokens`）判定，软偏好用声明字段（`good_for`）判定，两者不混在同一个打分函数里。

### 3.4 五级 tiebreak

```python
def _break_tie(remaining, inputs) -> tuple[str, list[Candidate]]:
    """Lower cost, then lower tier, then the fallback, then the options' order."""
    cheapest = min(COSTS.index(c.facts.cost) for c in remaining if c.facts is not None)
    remaining = [c for c in remaining if c.facts is not None and COSTS.index(c.facts.cost) == cheapest]
    if len(remaining) == 1:
        return "cost", remaining
    lowest = min(TIERS.index(c.tier) for c in remaining)
    remaining = [c for c in remaining if TIERS.index(c.tier) == lowest]
    if len(remaining) == 1:
        return "tier", remaining
    fallback = [c for c in remaining if c.provider == inputs.fallback]
    if fallback:
        return "fallback", fallback
    first = min(inputs.options.index(c.provider) for c in remaining)
    ...
```

平局消解顺序：**成本 → 档位 → fallback → options 顺序**。每一步都是确定性的，最终落到 `options` 顺序——而 options 是"能力表顺序"，本身就是确定的。

`TIEBREAKS = ("only", "cost", "tier", "fallback", "order")` 这 5 个值会写进记录的 `match_tiebreak` 字段。**知道"为什么选了这个"比知道"选了什么"更有价值**——前者能让你判断这个决策是否合理。

### 3.5 防御性拒绝

最后这段是整个匹配器的收尾，也是我最欣赏的一处：

```python
    # Defensive: the options already keep advisory and hard or sandboxed apart (#1099).
    fallback_label = inputs.labels.get(inputs.fallback)
    pick_label = inputs.labels.get(pick.provider)
    if (
        pick.provider not in inputs.options
        or pick.tier not in inputs.tiers
        or pick_label is None
        or fallback_label is None
        or (pick_label != fallback_label and ADVISORY in (pick_label, fallback_label))
    ):
        return _default("rejected", needs, found)
```

即使前面的逻辑都正确，**最后还要再检查一遍选出来的东西是不是在允许集合里**。特别是最后那一条：**如果 fallback 是 advisory 级别（软约束），而选中的 provider 是 hard 或 sandboxed 级别，也不允许**——因为把一个"安全兜底"换成一个"高权限"的东西，是在提权而不是在匹配。

`MATCH_RULES = ("none_needed", "covered", "no_cover", "no_features", "catalog_invalid", "rejected")` —— 6 种规则，每一种都写进记录。**"没匹配上"和"匹配上了"同样重要**，因为前者才是你需要去改目录的信号。

---

## 四、200 行复刻：把契约跑起来

上面讲的机制，抽离掉 I/O、SQLite、tmux 之后，核心就是下面这 200 行。它可以直接跑，你可以自己改参数看行为变化。

```python
"""
CAO "封闭决策契约" —— 从 awslabs/cli-agent-orchestrator
src/cli_agent_orchestrator/decisions/ 抽离出的最小可运行复刻。

抽离的核心原语：
  1. 封闭决策点词表（7 个具名决策点，非自由文本）
  2. OFF / SHADOW / ON 三态开关语义
  3. 策略包络：显式值越过上限 = 拒绝；decider 答案越过上限 = 削顶
  4. 本地纯函数 match 匹配器：只从给定 options × band 里选，永不扩权
  5. 内容无关记录：消息只留 HMAC 摘要 + 字节数，绝不留明文
"""

from __future__ import annotations

import hashlib
import hmac
import json
from dataclasses import dataclass, field, replace
from enum import Enum
from typing import Any, Mapping, Optional

TIERS = ("small", "medium", "large")
EFFORTS = ("low", "medium", "high")


class PointState(str, Enum):
    OFF = "off"        # 不问，不写记录
    SHADOW = "shadow"  # 记录"本会选什么"，但不等、不改
    ON = "on"          # 等到超时，用有把握的答案或确定性兜底


@dataclass(frozen=True)
class DecisionPoint:
    name: str
    question: str
    options: tuple[str, ...]


MODEL_ROUTE = DecisionPoint("model.route", "这个任务需要多强的模型？", TIERS)
EFFORT_ROUTE = DecisionPoint("effort.route", "这个任务需要多少推理预算？", EFFORTS)
TASK_LONG_CONTEXT = DecisionPoint("task.long_context", "需要同时容纳超大量文本吗？", ("yes", "no"))
TASK_DEEP_REASONING = DecisionPoint("task.deep_reasoning", "需要长链条的谨慎推理吗？", ("yes", "no"))
TASK_READ_ONLY = DecisionPoint("task.read_only", "只读取并汇报吗？", ("yes", "no"))
TASK_NEEDS_NETWORK = DecisionPoint("task.needs_network", "需要访问网络吗？", ("yes", "no"))

POINTS = {p.name: p for p in (MODEL_ROUTE, EFFORT_ROUTE, TASK_LONG_CONTEXT,
                              TASK_DEEP_REASONING, TASK_READ_ONLY, TASK_NEEDS_NETWORK)}
# 匹配器只认这三个；needs_network 只是提示，永不参与路由。
ROUTING_FEATURES = ("long_context", "deep_reasoning", "read_only")


class PolicyViolation(Exception):
    reason = "above_ceiling"

    def __init__(self, point: str, value: str, kind: str, bound: str = "") -> None:
        self.point = point
        self.value = value
        super().__init__(f"{point}='{value}' 触发策略约束 {kind}" + (f" ('{bound}')" if bound else ""))


class BelowFloor(PolicyViolation):
    reason = "below_floor"


@dataclass(frozen=True)
class PolicyBounds:
    default_tier: Optional[str] = None
    max_tier: Optional[str] = None
    min_tier: Optional[str] = None
    allowed_providers: Optional[frozenset] = None
    model_tiers: Mapping[str, Mapping[str, str]] = field(default_factory=dict)


@dataclass
class DecisionRecord:
    record_id: int
    point: str
    decider: str
    outcome: str                 # applied / fallback / shadow / rejected / off
    reason: Optional[str] = None
    applied_value: Optional[str] = None
    answer: Optional[str] = None
    message_hash: Optional[str] = None
    message_bytes: Optional[int] = None
    launch_status: str = "launched"


class DecisionStore:
    """内存版记录存储（真实实现是 SQLite + SQLAlchemy）。"""

    def __init__(self) -> None:
        self.records: list[DecisionRecord] = []
        self._seq = 0

    def insert(self, **kw: Any) -> DecisionRecord:
        self._seq += 1
        rec = DecisionRecord(record_id=self._seq, **kw)
        self.records.append(rec)
        return rec

    @staticmethod
    def digest(message: str) -> tuple[str, int]:
        mac = hmac.new(HASH_KEY, message.encode("utf-8"), hashlib.sha256).hexdigest()
        return mac, len(message.encode("utf-8"))


@dataclass(frozen=True)
class ModelFacts:
    context_tokens: int
    cost: str                       # low / medium / high
    good_for: tuple[str, ...] = ()


@dataclass(frozen=True)
class MatchCatalog:
    long_context_tokens: int
    models: Mapping[str, Mapping[str, ModelFacts]]
    ignore_features: tuple[str, ...] = ()


@dataclass(frozen=True)
class MatchInputs:
    options: tuple[str, ...]
    fallback: str
    tiers: tuple[str, ...]
    size: Optional[str]
    needs: tuple[str, ...]
    model_tiers: Mapping[str, Mapping[str, str]]
    catalog: MatchCatalog
    answered: bool = True


@dataclass(frozen=True)
class MatchResult:
    rule: str
    provider: str
    tier: Optional[str]
    covered: tuple[str, ...] = ()
    tiebreak: Optional[str] = None

    @property
    def picked(self) -> bool:
        return self.rule == "covered"


COSTS = ("low", "medium", "high")
HASH_KEY = b"cao-mvp-demo-key-32-bytes-exactly!!"


def band(size, floor, ceiling, *, raise_allowed: bool) -> tuple[str, ...]:
    """匹配器能选的档位带。永不低于 size；不允许抬升时只有 size 本身。"""
    if size is None or size not in TIERS or not raise_allowed or ceiling not in TIERS:
        return (size,) if size else ()
    start = max(TIERS.index(size), TIERS.index(floor) if floor in TIERS else 0)
    end = TIERS.index(ceiling)
    return TIERS[start:end + 1] if start <= end else (size,)


def _covers(need: str, facts: Optional[ModelFacts], catalog: MatchCatalog) -> int:
    if facts is None:
        return 0
    if need == "long_context":
        return int(facts.context_tokens >= catalog.long_context_tokens)
    return int(need in facts.good_for)


def match(inputs: MatchInputs) -> MatchResult:
    """纯函数：从给定 options × band 里挑 (CLI, tier)，或者说明为什么保持默认。"""
    if not inputs.answered:
        return MatchResult("no_features", inputs.fallback, inputs.size)
    needs = tuple(n for n in ROUTING_FEATURES
                  if n in inputs.needs and n not in inputs.catalog.ignore_features)
    if not needs:
        return MatchResult("none_needed", inputs.fallback, inputs.size)

    cands = []
    for provider in inputs.options:
        table = inputs.model_tiers.get(provider, {})
        for tier in inputs.tiers:
            model = table.get(tier)
            if not model:
                continue
            facts = inputs.catalog.models.get(provider, {}).get(model)
            cover = tuple(_covers(n, facts, inputs.catalog) for n in needs)
            cands.append((provider, tier, facts, cover))
    if not cands:
        return MatchResult("no_cover", inputs.fallback, inputs.size)

    best = max(c[3] for c in cands)
    if not any(best):
        return MatchResult("no_cover", inputs.fallback, inputs.size)
    remaining = [c for c in cands if c[3] == best]

    tiebreak = "only"
    if len(remaining) > 1:
        cheapest = min(COSTS.index(c[2].cost) for c in remaining if c[2])
        remaining = [c for c in remaining if c[2] and COSTS.index(c[2].cost) == cheapest]
        tiebreak = "cost"
        if len(remaining) > 1:
            lowest = min(TIERS.index(c[1]) for c in remaining)
            remaining = [c for c in remaining if TIERS.index(c[1]) == lowest]
            tiebreak = "tier"
            if len(remaining) > 1:
                fb = [c for c in remaining if c[0] == inputs.fallback]
                remaining = fb or remaining
                tiebreak = "fallback" if fb else "order"

    (provider, tier, _facts, cover) = remaining[0]
    covered = tuple(n for n, bit in zip(needs, cover) if bit)
    return MatchResult("covered", provider, tier, covered, tiebreak)


class DecisionEngine:
    def __init__(self, store: DecisionStore, settings: Mapping[str, PointState],
                 confidence_threshold: float = 0.6) -> None:
        self.store = store
        self.settings = dict(settings)
        self.confidence_threshold = confidence_threshold

    def _policy_check(self, point: str, explicit: Optional[str],
                      policy: PolicyBounds) -> str:
        if point != "model.route":
            return explicit or policy.default_tier or "small"
        if explicit is None:
            value = policy.default_tier
            if value is None:
                return "small"   # 没有策略包络 = 直接放行最小档
        else:
            value = explicit
            # 显式值越上限 = 直接拒绝启动
            if policy.max_tier and TIERS.index(value) > TIERS.index(policy.max_tier):
                raise PolicyViolation(point, value, "above_ceiling", policy.max_tier)
            if policy.min_tier and TIERS.index(value) < TIERS.index(policy.min_tier):
                raise BelowFloor(point, value, "below_floor", policy.min_tier)
        for provider, table in policy.model_tiers.items():
            if value not in table:
                raise PolicyViolation(point, f"{provider}.{value}", "tier_unmapped", value)
        return value

    def _cap(self, point: str, answer: str, policy: PolicyBounds) -> tuple[str, str]:
        """decider 答案越界 = 削顶并记录 capped（与显式值拒绝不同）。"""
        if point != "model.route":
            return answer, "applied"
        if policy.max_tier and TIERS.index(answer) > TIERS.index(policy.max_tier):
            return policy.max_tier, "capped"
        if policy.min_tier and TIERS.index(answer) < TIERS.index(policy.min_tier):
            return policy.min_tier, "capped"
        return answer, "applied"

    def decide(self, point: str, explicit: Optional[str], message: str,
               policy: PolicyBounds, decider: Optional[Any] = None) -> DecisionRecord:
        state = self.settings.get(point, PointState.OFF)
        mh, mb = DecisionStore.digest(message)

        if state is PointState.OFF:
            value = self._policy_check(point, explicit, policy)
            return self.store.insert(point=point, decider="off", outcome="off",
                                     applied_value=value, message_hash=mh, message_bytes=mb)

        try:
            baseline = self._policy_check(point, explicit, policy)
        except PolicyViolation as exc:
            return self.store.insert(point=point, decider="off", outcome="rejected",
                                     reason=exc.reason, launch_status="not_launched",
                                     message_hash=mh, message_bytes=mb)

        answer, confidence, reason = (None, 0.0, None)
        if decider is not None:
            answer, confidence, reason = decider.answer(point, message)

        if state is PointState.SHADOW:
            # 影子模式：记录"本会选什么"，但从不落地任何值
            return self.store.insert(point=point, decider=getattr(decider, "name", "shadow"),
                                     outcome="shadow",
                                     reason=None if answer else (reason or "no_answer"),
                                     applied_value=None, answer=answer,
                                     message_hash=mh, message_bytes=mb)

        if answer is None or answer not in POINTS[point].options:
            outcome, final, why = "fallback", baseline, reason or "no_answer"
        elif confidence < self.confidence_threshold:
            outcome, final, why = "fallback", baseline, "low_confidence"
        else:
            final, how = self._cap(point, answer, policy)
            outcome, why = "applied", ("capped" if how == "capped" else None)

        return self.store.insert(point=point, decider=getattr(decider, "name", "none"),
                                 outcome=outcome, reason=why, applied_value=final,
                                 answer=answer, message_hash=mh, message_bytes=mb)


class FakeDecider:
    """假 decider：按任务关键词给答案 + 置信度。"""

    name = "fake"

    def __init__(self, table: Mapping[str, tuple[str, float]], fail: bool = False) -> None:
        self.table = table
        self.fail = fail

    def answer(self, point: str, message: str) -> tuple[Optional[str], float, Optional[str]]:
        if self.fail:
            return None, 0.0, "timeout"
        for key, (val, conf) in self.table.items():
            if key in message:
                return val, conf, None
        return None, 0.0, "unsure"


CATALOG = MatchCatalog(
    long_context_tokens=200_000,
    models={
        "claude": {"claude-sonnet": ModelFacts(200_000, "medium", ("deep_reasoning", "read_only")),
                   "claude-opus": ModelFacts(1_000_000, "high", ("deep_reasoning",))},
        "codex": {"gpt-lite": ModelFacts(128_000, "low", ("read_only",)),
                  "gpt-pro": ModelFacts(400_000, "medium", ("deep_reasoning", "read_only"))},
    },
)

MODEL_TIERS = {
    "claude": {"small": "claude-sonnet", "medium": "claude-sonnet", "large": "claude-opus"},
    "codex": {"small": "gpt-lite", "medium": "gpt-pro", "large": "gpt-pro"},
}


def show(rec: DecisionRecord) -> None:
    print(f"  record#{rec.record_id} point={rec.point:<16} outcome={rec.outcome:<9} "
          f"reason={str(rec.reason):<14} applied={rec.applied_value} "
          f"answer={rec.answer} launch={rec.launch_status}")
    print(f"            message_hash={rec.message_hash[:16]}…  bytes={rec.message_bytes}")


def main() -> None:
    print("=" * 78)
    print("场景 1：off —— 决策点关闭，不问、不改、照常启动")
    print("=" * 78)
    store = DecisionStore()
    eng = DecisionEngine(store, {p: PointState.OFF for p in POINTS})
    rec = eng.decide("model.route", None, "修复登录竞态", PolicyBounds(model_tiers=MODEL_TIERS))
    show(rec)

    print()
    print("=" * 78)
    print("场景 2：shadow —— 记录本会选什么，但启动值不变")
    print("=" * 78)
    store = DecisionStore()
    eng = DecisionEngine(store, {"model.route": PointState.SHADOW})
    dec = FakeDecider({"登录竞态": ("large", 0.95)})
    pol = PolicyBounds(default_tier="small", model_tiers=MODEL_TIERS)
    rec = eng.decide("model.route", None, "修复登录竞态", pol, dec)
    show(rec)
    print(f"  → 影子答案 answer={rec.answer}（本会选 large），"
          f"applied_value={rec.applied_value}（影子记录从不落地任何值，"
          f"启动仍走策略默认 small）")

    print()
    print("=" * 78)
    print("场景 3：on + 高置信度 —— 答案生效")
    print("=" * 78)
    store = DecisionStore()
    eng = DecisionEngine(store, {"model.route": PointState.ON})
    dec = FakeDecider({"登录竞态": ("large", 0.95)})
    rec = eng.decide("model.route", None, "修复登录竞态", PolicyBounds(model_tiers=MODEL_TIERS), dec)
    show(rec)

    print()
    print("=" * 78)
    print("场景 4：显式值越过策略上限 —— 直接拒绝启动（不是削顶）")
    print("=" * 78)
    store = DecisionStore()
    eng = DecisionEngine(store, {"model.route": PointState.ON})
    pol = PolicyBounds(default_tier="small", max_tier="medium", model_tiers=MODEL_TIERS)
    rec = eng.decide("model.route", "large", "随便什么任务", pol)
    show(rec)

    print()
    print("=" * 78)
    print("场景 5：decider 答案越过上限 —— 削顶并记录 capped（仍然启动）")
    print("=" * 78)
    store = DecisionStore()
    eng = DecisionEngine(store, {"model.route": PointState.ON})
    pol = PolicyBounds(default_tier="small", max_tier="medium", model_tiers=MODEL_TIERS)
    dec = FakeDecider({"随便什么任务": ("large", 0.99)})
    rec = eng.decide("model.route", None, "随便什么任务", pol, dec)
    show(rec)
    print("  → 与场景 4 对照：显式值=拒绝，decider 答案=削顶。两种越界，处理完全不同。")

    print()
    print("=" * 78)
    print("场景 6：低置信度 —— 退回确定性兜底")
    print("=" * 78)
    store = DecisionStore()
    eng = DecisionEngine(store, {"model.route": PointState.ON})
    pol = PolicyBounds(default_tier="small", model_tiers=MODEL_TIERS)
    dec = FakeDecider({"任务": ("large", 0.30)})
    rec = eng.decide("model.route", None, "任务", pol, dec)
    show(rec)

    print()
    print("=" * 78)
    print("场景 7：本地纯函数匹配器 —— 按 needs 挑 (CLI, tier)")
    print("=" * 78)
    inputs = MatchInputs(
        options=("claude", "codex"),
        fallback="claude",
        tiers=band("small", None, "large", raise_allowed=True),
        size="small",
        needs=("long_context", "read_only"),
        model_tiers=MODEL_TIERS,
        catalog=CATALOG,
    )
    print(f"  band = {inputs.tiers}")
    res = match(inputs)
    print(f"  rule={res.rule} provider={res.provider} tier={res.tier} "
          f"covered={res.covered} tiebreak={res.tiebreak}")

    print()
    print("=" * 78)
    print("场景 8：匹配器永不扩权 —— options 里没有的 CLI 永远选不到")
    print("=" * 78)
    inputs2 = replace(inputs, options=("claude",))
    res2 = match(inputs2)
    print(f"  options=('claude',) → rule={res2.rule} provider={res2.provider} tier={res2.tier}")
    print("  → 即使 codex 更便宜，也选不到：匹配器只在给定集合里选。")

    print()
    print("=" * 78)
    print("场景 9：记录里没有明文 —— 只有 HMAC 摘要和字节数")
    print("=" * 78)
    store = DecisionStore()
    eng = DecisionEngine(store, {"model.route": PointState.ON})
    secret = "修复登录竞态：把 access_token=sk-ant-abcdef123456 挪到环境变量"
    rec = eng.decide("model.route", None, secret, PolicyBounds(model_tiers=MODEL_TIERS),
                     FakeDecider({"登录竞态": ("large", 0.9)}))
    show(rec)
    blob = json.dumps([r.__dict__ for r in store.records], default=str, ensure_ascii=False)
    print(f"  记录全文里出现 'access_token' 吗？ {'access_token' in blob}")
    print(f"  记录全文里出现 'sk-ant-' 吗？     {'sk-ant-' in blob}")


if __name__ == "__main__":
    main()
```

### 4.1 实测输出

这段代码是**真实跑过的**（Python 3.11，exit code 0），下面是原始 stdout：

```text
==============================================================================
场景 1：off —— 决策点关闭，不问、不改、照常启动
==============================================================================
  record#1 point=model.route      outcome=off       reason=None           applied=small answer=None launch=launched
            message_hash=479a3fb9f3383083…  bytes=18

==============================================================================
场景 2：shadow —— 记录本会选什么，但启动值不变
==============================================================================
  record#1 point=model.route      outcome=shadow    reason=None           applied=None answer=large launch=launched
            message_hash=479a3fb9f3383083…  bytes=18
  → 影子答案 answer=large（本会选 large），applied_value=None（影子记录从不落地任何值，启动仍走策略默认 small）

==============================================================================
场景 3：on + 高置信度 —— 答案生效
==============================================================================
  record#1 point=model.route      outcome=applied   reason=None           applied=large answer=large launch=launched
            message_hash=479a3fb9f3383083…  bytes=18

==============================================================================
场景 4：显式值越过策略上限 —— 直接拒绝启动（不是削顶）
==============================================================================
  record#1 point=model.route      outcome=rejected  reason=above_ceiling  applied=None answer=None launch=not_launched
            message_hash=16a039de844842b0…  bytes=18

==============================================================================
场景 5：decider 答案越过上限 —— 削顶并记录 capped（仍然启动）
==============================================================================
  record#1 point=model.route      outcome=applied   reason=capped         applied=medium answer=large launch=launched
            message_hash=16a039de844842b0…  bytes=18
  → 与场景 4 对照：显式值=拒绝，decider 答案=削顶。两种越界，处理完全不同。

==============================================================================
场景 6：低置信度 —— 退回确定性兜底
==============================================================================
  record#1 point=model.route      outcome=fallback  reason=low_confidence applied=small answer=large launch=launched
            message_hash=b3104dca188332da…  bytes=6

==============================================================================
场景 7：本地纯函数匹配器 —— 按 needs 挑 (CLI, tier)
==============================================================================
  band = ('small', 'medium', 'large')
  rule=covered provider=claude tier=small covered=('long_context', 'read_only') tiebreak=tier

==============================================================================
场景 8：匹配器永不扩权 —— options 里没有的 CLI 永远选不到
==============================================================================
  options=('claude',) → rule=covered provider=claude tier=small
  → 即使 codex 更便宜，也选不到：匹配器只在给定集合里选。

==============================================================================
场景 9：记录里没有明文 —— 只有 HMAC 摘要和字节数
==============================================================================
  record#1 point=model.route      outcome=applied   reason=None           applied=large answer=large launch=launched
            message_hash=e60b35f3e3c8515a…  bytes=76
  记录全文里出现 'access_token' 吗？ False
  记录全文里出现 'sk-ant-' 吗？     False
```

**场景 4 和场景 5 是全文最值得盯的两行。** 同样的"越界"（`large` > `max_tier=medium`），一个来自显式值 → `outcome=rejected` + `launch=not_launched`；一个来自 decider 答案 → `outcome=applied` + `reason=capped` + `applied=medium`。**策略对恶意硬、对犯错软**，这一条在代码里是真的跑出来的，不是文档里的一句话。

---

## 五、设计哲学：这条契约符不符合 Harness 原则

### 5.1 Less is More 检查

Harness Engineering 的一个核心判断是：**哪些代码是"模型自己能学会的"，哪些是"外部物理世界必需的"**。按这条尺子过一遍 `decisions/` 目录：

| 代码 | 归类 | 会不会被模型淘汰 |
|------|------|----------------|
| 封闭词表 + `UNSURE` 出口 | 契约定义 | **不会**。这是跨进程协议的一部分，模型再强也改不了协议 |
| 策略包络（上下限 / 允许集合） | 物理约束 | **不会**。策略是运维的意志 |
| 显式值拒绝 vs decider 答案削顶 | 安全语义 | **不会**。这是"权限 vs 概率"的分界 |
| 覆盖向量的逐位比较 | 算法 | **可能会**。模型学会推理后可能不需要这种硬编码的优先级 |
| 5 级 tiebreak | 算法 | **可能会**。成本表结构变了就得重写 |
| HMAC 摘要 + 0600 密钥发布 | 物理约束 | **不会**。数据保护不是模型能力问题 |
| `single_option` / `no_match` 等 reason | 可观测性 | **不会**。没有它就没法运维 |

粗略估计：**约 70% 属于"不会被模型淘汰的物理约束与契约"，30% 属于可被更强的模型简化掉的算法**。

这个比例和本系列其它文章里的结论一致：**Harness 的价值不在于"帮模型思考"，而在于"把不该由模型决定的事情拦在模型之外"。**

### 5.2 机制与策略分离

CAO 的 `decisions/` 是分离得很干净的：

| 层 | 文件 | 变更频率 |
|----|------|---------|
| **契约** | `types.py`（词表、协议版本、请求/响应结构） | 极低。`CONTRACT_VERSION = 1` |
| **策略** | `policy.py`（包络）、`settings.py`（开关）、`catalog.py`（运维目录） | 中。运维随时改 |
| **机制** | `engine.py`（三趟流程）、`store.py`（记录）、`shadow.py`（异步） | 低。改了就破坏不变量 |
| **适配** | `registry.py`（decider 插件）、`match.py`（本地匹配器）、`fixed_table.py` | 高。新 decider 不断接入 |

`CONTRACT_VERSION = 1` 这个常量的存在意义，比它本身的值重要得多——**它意味着"你新增一个决策点"是一件需要版本协商的事**，而不是随手往 `POINTS` 字典里加一行。跨进程契约必须这样。

### 5.3 Bitter Lesson 检验

Sutton 的 Bitter Lesson 说：长期来看，能被泛化的方法终将胜过被专门编程的方法。

CAO 的 `decisions/` 站在 Bitter Lesson 的**对面**，但站得理直气壮：它的目标恰恰是**限制**泛化能力，而不是扩展它。

这合理吗？我认为合理，理由是：

1. **Bitter Lesson 讲的是"能力"，不讲"权限"。** 让模型更会推理，和让模型有权突破策略上限，是两件正交的事。
2. **在权限边界上，泛化是负资产。** 一个"足够聪明"的 decider，如果它学会了怎么绕过 ceiling，那它越聪明越危险。
3. **在审计边界上，泛化无法替代确定性。** "我能不能证明上周三那次启动为什么用了 large 模型？"——这个问题只有确定性的记录层能回答。

> **换句话说：模型能力可以泛化，但模型的权限不能。** CAO 的 `decisions/` 层做的事情，就是把"能力"和"权限"在代码层面彻底分开。

### 5.4 一个我认为的不足

CAO 的 `decisions/` 子系统里，**决策记录缺少与"最终启动结果"的强关联**。`outcome=applied` 只说明"这个值被应用了"，但没有直接告诉你"这次启动最终跑的是哪个 CLI、耗时多久、成功没有"。

`models/delegation.py` 里的 `DelegationEdge` 其实承载了这类信息（`state` / `closed_at` / `delivered_at`），但两个模型之间的连接是隐式的——要靠 `terminal_id` 之类的字段去 join。一个真正好用的审计视图应该是：**点开任意一条决策记录，直接跳到对应的启动记录和最终结果**。

这不是原则性问题，是可观测性的最后一公里没做完。

---

## 六、横向对比：三种"决策该长成什么形状"

### 6.1 CAO vs OpenSquilla：决策契约 vs 分级算法

| 维度 | CAO `decisions/` | OpenSquilla（已覆盖 x1） |
|------|------------------|------------------------|
| **决策单元** | 一次启动（一个决策点 + 一次请求） | 一轮带状态的执行（step-level） |
| **决策者** | 外部 decider（插件）+ 本地纯函数匹配器 | 本地 ONNX/LightGBM 分级器 |
| **封闭性** | 7 个具名点 + 封闭选项集 + `UNSURE` 出口 | 380 维特征 → tier 概率 |
| **越界处理** | 显式值拒绝 / 答案削顶，**两种分流** | 概率阈值 → 单一路径 |
| **灰度** | OFF → SHADOW → ON 三态，SHADOW 永不改变行为 | 无对应机制（路由器本身就是生产路径） |
| **审计** | 每条决策一行记录，消息只留 HMAC + 字节数 | `ModelPolicyAudit` 记录原始概率与最终 intent |
| **扩权风险** | **结构上不可能**：匹配器只在给定集合内选 | 分类器可自由输出任意 tier |
| **可解释性** | 记录 `match_rule` + `match_tiebreak` + `fallback_reason` | 记录阈值改写前后的概率 |

**最本质的差异**：OpenSquilla 优化的是"**怎么选得更准**"，CAO 优化的是"**怎么让选这件事变得可控、可审计、可回退**"。

前者是算法问题，后者是契约问题。两者其实互补——**一个好的 Harness 完全可以同时有这两层**：底层用分级算法给出建议，上层用决策契约约束它能落地成什么。

### 6.2 CAO vs OpenSquilla 的成本视角

OpenSquilla 那篇文章里有个很重要的诚实披露：**"routed tokens 反而更多（108.6K vs 103.5K）——省的是价格组合不是 prompt 长度"**，并且 `MANIFEST_HASH` 硬编码导致"用户无法部署自己的路由模型"。

CAO 的 `decisions/catalog.py` 在这一点上做得不一样：

```python
CATALOG_VERSION = 1
COSTS = ("low", "medium", "high")
# long_context comes from context_tokens, a fact, so it is never a declared strength;
# needs_network never routes, so it can't be one either.
GOOD_FOR = ("deep_reasoning", "read_only")
TOP_KEYS = ("version", "long_context_tokens", "models", "ignore_features")
DECLARATION_KEYS = ("context_tokens", "cost", "good_for")
REQUIRED_DECLARATION_KEYS = ("context_tokens", "cost")
```

**目录是运维手写的 YAML/JSON，不是训练出来的模型权重。** 因此：

- 没有哈希锁定问题——你改自己的目录就行；
- 没有"训练数据飞轮只能由官方跑"的问题；
- 代价是**要人写**——每个 provider 的每个 tier 都要声明 `context_tokens` / `cost` / `good_for`。

这是一个**明确的取舍**：CAO 用"人写目录"换取了"完全可控 + 完全可解释 + 零训练成本"。在有 13 个 provider CLI、每个 3 档模型的环境里，这个取舍是划算的。

CAO 还在目录上做了一件很对的事——**"每个叶子都是整数、封闭词、封闭词的子集、provider id 或 model id：there is no free-text field, so nothing needs redacting."**

```python
@dataclass(frozen=True)
class MatchCatalog:
    """A validated catalog, or an invalid one that disables matching (``invalid`` is set)."""
    version: int | None = CATALOG_VERSION
    long_context_tokens: int = DEFAULT_LONG_CONTEXT_TOKENS
    models: Mapping[str, Mapping[str, ModelFacts]] = field(default_factory=dict)
    ignore_features: tuple[str, ...] = ()
    invalid: str | None = None
    warnings: tuple[str, ...] = ()
```

**目录里没有自由文本字段 → 目录本身不需要脱敏 → 目录的哈希可以安全地写进决策记录。** 这是一个从数据结构出发贯彻到存储的安全设计。

而且目录的失效是**降级而不是崩溃**：

> A structural error disables matching for every launch (`catalog_invalid`); a bad entry is dropped with a warning that names its key path. Either way launches run as they would without matching.

**目录坏了 → 匹配能力整体关闭 → 所有启动退回默认行为 → 没有一个任务因此失败。** 这和"策略层 fail-closed"形成了一个有意思的对照：策略是安全边界，必须 fail-closed；目录是优化能力，坏了就该 fail-open。

### 6.3 CAO vs AGT / Omnigent：契约 vs 策略引擎

| 维度 | CAO `decisions/` | AGT（已覆盖 x2） | Omnigent（已覆盖 x2） |
|------|-----------------|------------------|-------------------|
| **核心抽象** | 决策点 + 答案 + 记录 | Phase 状态机 + 策略判决 | Phase 状态机 + 策略引擎 |
| **策略粒度** | 只管"用多强的模型/哪个 CLI" | 工具调用 / 数据流 / 凭据 | 全链路 hook 拦截 |
| **决策者** | 外部 decider 插件（可换） | 策略代码（不可换） | 策略代码（不可换） |
| **越界语义** | 拒绝 vs 削顶双分流 | DENY / ASK（ASK 会冻结副作用） | DENY 短路 / ASK 冻结 / 阶段感知 fail-closed |
| **可替换性** | **decider 是插件，换掉不影响引擎** | 策略是代码，要改就改代码 | 策略是代码 |
| **灰度** | OFF/SHADOW/ON | 无内置灰度 | 无内置灰度 |

CAO 的独特之处是**决策者可替换且可灰度**。AGT 和 Omnigent 的策略是硬编码在引擎旁边的 Python 代码——你当然可以改代码，但没有办法"先在旁边观察一会儿"。

**这是两种不同的成熟度模型**：AGT / Omnigent 假设"策略是系统的一部分，要靠 code review 保证正确"；CAO 假设"策略可能要频繁调整（因为模型在变、成本在变），所以要给它一个可插拔 + 可灰度 + 可审计的运行时位置"。

对于一个每天都要根据成本和模型能力调整路由策略的运维团队，后者显然更实用。

---

## 七、从零搭建启示

如果你要在自己的 Harness 里加一层"决策契约"，我把它拆成四个阶段。

### 7.1 最小可行实现（MVP）是什么

**最低限度只需要三样东西：**

1. **一张封闭的决策点表** —— 名字、问题、选项集，全部写死；
2. **一个策略包络** —— 至少包含"上限"和"允许集合"；
3. **一行记录** —— 至少包含"决策了什么、为什么、对应哪次启动"。

这三个加起来大概 100 行代码。上面第四节那份 200 行复刻是完整版（含影子模式、HMAC、匹配器），但**最小可用版本砍掉影子模式和匹配器就能上线**。

### 7.2 必须组件 vs 可省组件

| 组件 | 必须？ | 理由 |
|------|-------|------|
| 封闭决策点表 | ✅ 必须 | 没有封闭词表，输出就无法校验，兜底逻辑写不出来 |
| `UNSURE` 出口 | ✅ 必须 | 没有它，"我不知道"会被误判成故障 |
| 策略包络 | ✅ 必须 | 没有它，decider 就是不受约束的 |
| 显式值拒绝 / 答案削顶分流 | ✅ 必须 | 这是整个设计的安全核心 |
| 兜底原因枚举 | ✅ 必须 | 没有它就无法运维 |
| 决策记录 | ✅ 必须 | 没有它就是黑箱 |
| 记录与启动的关联 ID | ✅ 必须 | 否则审计链断掉 |
| OFF 状态 | ✅ 必须 | 默认不改行为是底线 |
| SHADOW 状态 | ⬜ 可省（但强烈建议） | 没有它就没法安全地灰度 |
| 本地纯函数匹配器 | ⬜ 可省 | 只有在"要按任务特征选 CLI"时才需要 |
| HMAC 摘要替代明文 | ⬜ 可省（但强烈建议） | 任务消息含敏感数据时必须做 |
| 11 种兜底原因 | ⬜ 可省（建议至少 5 种） | 区分"不知道"和"故障"是刚需 |
| `match_tiebreak` 记录 | ⬜ 可省 | 但没有它你不知道选型是否合理 |

### 7.3 七条踩坑预警

**① 越界处理只有一条路径，是最常见的错误。**
最省事的实现是"超出上限就 fallback"。但这样一来，显式值越界和 decider 答案越界就无法区分。前者可能是提示注入，后者只是判断偏了。**必须先分清来源，再决定拒绝还是削顶。**

**② 影子模式偷偷改变了生产行为。**
最常见的写法是"shadow 也调用 decider，但把结果记下来"。问题在于：**如果你在 shadow 分支里也走了 `applied_value` 的赋值，或者 shadow 超时影响了启动延迟，那它就不是影子了。**
CAO 的做法是 `ShadowRunner` 完全独立于启动路径，影子任务的丢弃/异常/中断都有独立的状态标记。**判据：影子模式下，decider 挂了，启动必须毫秒级完成。**

**③ 把"我不知道"当成故障。**
如果 decider 返回 `unsure` 被算进错误率，你会因为决策器的"诚实"而误判它坏了。**`unsure` 是有效输出，必须和 `timeout` 分开统计。**

**④ 记录里存了任务原文。**
决策记录会长期存在、进备份、进 BI。一旦里面出现任务原文（可能含密钥、客户代码），你的决策记录系统就变成了一个泄漏面。**只存摘要 + 字节数。**

**⑤ 密钥文件用 `open(path, "wb")` 写。**
并发启动时两个进程同时写密钥文件，一个写了一半另一个读到了 → 摘要全部对不上。**用 `O_CREAT|O_EXCL` + 临时文件 + `os.link()` 原子发布。**

**⑥ 匹配器能选到 options 之外的东西。**
这是最危险的一种 bug，因为它**在测试里几乎不会出现**（测试只有一个 provider）。**必须在最后加一道防御性检查：选出来的东西必须在允许集合里。**

**⑦ 契约变更没有版本号。**
你给决策点加了一个新选项，老版本的 decider 插件还在按老格式返回。**`CONTRACT_VERSION` 必须存在，且新增决策点要触发版本协商。**

### 7.4 落地路线图

```mermaid
graph LR
    subgraph P0["P0 · 一周"]
        A1["📋 封闭决策点表<br/>3-5 个点起步"]
        A2["🛡️ 策略包络<br/>上限 + 允许集合"]
        A3["📝 记录表<br/>决策点/答案/原因/时间"]
    end
    subgraph P1["P1 · 两周"]
        B1["🎚️ OFF 状态<br/>默认零影响"]
        B2["🔀 显式拒绝 vs 答案削顶"]
        B3["🔢 兜底原因枚举<br/>至少 5 种"]
    end
    subgraph P2["P2 · 一月"]
        C1["👻 SHADOW 模式<br/>有界异步 + 不影响启动"]
        C2["🔑 HMAC 摘要<br/>0600 密钥原子发布"]
        C3["🔗 记录 ↔ 启动关联"]
    end
    subgraph P3["P3 · 按需"]
        D1["🧮 本地纯函数匹配器<br/>永不扩权"]
        D2["🔌 decider 插件注册表"]
        D3["📊 决策质量报表<br/>按 reason 分组"]
    end

    P0 --> P1 --> P2 --> P3

    style A1 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style A2 fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style A3 fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style B1 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style B2 fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style B3 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style C1 fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
    style C2 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style C3 fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style D1 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style D2 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style D3 fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
```

---

## 八、总结

回到开篇那个问题：**当你要把一个决策权交给一个（可能是 LLM 的）决策器时，怎么办？**

CAO 的答案可以浓缩成六条：

| # | 原则 | 具体形态 |
|---|------|---------|
| 1 | **问题要封闭** | 7 个具名决策点，封闭选项集，`UNSURE` 是一等出口 |
| 2 | **默认不改行为** | 所有点默认 OFF；SHADOW 记录但永不改变启动 |
| 3 | **越界要分流** | 显式值拒绝（恶意），decider 答案削顶（犯错） |
| 4 | **兜底要分类** | 11 种原因，"我不知道"和"我挂了"必须分开统计 |
| 5 | **记录要无内容** | 任务原文只留 HMAC 摘要 + 字节数 |
| 6 | **算法不许扩权** | 本地匹配器只在给定集合内选，且最后还有一道防御性检查 |

这六条里，**第 3 条和第 6 条是我认为最值钱的两条**，因为它们背后是同一个洞察：

> **能力和权限必须分开。模型可以越来越聪明，但它的权限必须被结构性地锁死。**

一个 Harness 之所以是 Harness，不是因为它让 LLM 更聪明，而是因为**它替 LLM 承担了那些 LLM 不该也不该有能力承担的责任**——包括"这次该多用力"这个问题的**边界**在哪里。

---

### 行动建议

**如果你在给团队做 Agent 编排平台：**

1. **今天就能做的**：把你现在用的"路由提示词"翻译成一张封闭决策点表。哪怕只有 2 个点、3 个选项，你也会立刻发现"我原来不知道哪些情况该走哪条路"。
2. **本周就能做的**：给你的路由逻辑加一个 `SHADOW` 模式。跑一周，把"本会选什么"和"实际用了什么"做对比。**这是投入产出比最高的一步**——它不需要你相信任何模型，只需要它把话说出来。
3. **别做的事**：不要一上来就接 LLM 决策器。先把"策略包络"和"兜底原因"这两块纯逻辑写完。**没有包络的决策器就是一台随机数生成器。**

**如果你在做模型路由：**

- 借鉴 CAO 的"显式拒绝 vs 答案削顶"分流——这条规则本身值得你直接抄。
- 如果你用了训练出来的分类器，考虑补一个**手写目录**作为兜底通道。CAO 用人写目录换来了完全可控，这个取舍在 provider 数量可控时是划算的。
- 给你的记录加一个 **`unsure` 和 `timeout` 的分离统计**。如果你还没有这一条，你的路由质量报表是在说谎。

**如果你在读源码：** `src/cli_agent_orchestrator/decisions/` 是一个 18 文件、约 12 万字符的独立子系统。它不依赖 tmux、不依赖 SQLite 就能读懂核心逻辑（`types.py` + `policy.py` + `match.py` 三个文件加起来不到 3 万字符）。这是整个 CAO 仓库里**密度最高的一段代码**，也是最容易直接借鉴的一段。

---

> **Harness 的能力上限，由模型看不见的那部分决定；而模型的上限，由它够不着的那部分决定。**
>
> 决策契约做的，就是把后者变成前者。

---

## 参考

- 项目仓库：https://github.com/awslabs/cli-agent-orchestrator
- 核心子系统：`src/cli_agent_orchestrator/decisions/`（18 个文件）
  - `types.py`（5597 字符）—— 封闭决策契约定义
  - `policy.py`（9026 字符）—— 策略包络与越界分流
  - `engine.py`（62263 字符）—— 三趟决策流程
  - `match.py`（12078 字符）—— 永不扩权的本地纯函数匹配器
  - `shadow.py`（5338 字符）—— 有界异步影子任务
  - `store.py`（17342 字符）—— 内容无关记录存储
  - `hashing.py`（3722 字符）—— 0600 独占发布的 HMAC 密钥
  - `catalog.py`（15222 字符）—— 运维手写的模型目录
- 官方文档：`docs/decisions.md`（51535 字符）、`docs/control-planes.md`
- 许可证：Apache-2.0
