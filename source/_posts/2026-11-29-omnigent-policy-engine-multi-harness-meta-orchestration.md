---
title: 【Omnigent】策略引擎与多 Harness 元编排深度解析
date: 2026-11-29 08:00:00
categories:
- 技术报告
tags:
- Harness Engineering
- Omnigent
- 策略引擎
- Agent 治理
- 多 Harness 编排
series: harness-engineering
description: 从 omnigent-ai/omnigent（11.6k⭐）出发，拆解一个"元 Harness"如何用 6 个策略触发点、标签污点传播和阶段感知 fail-closed，把 20+ 个厂商 Coding Agent 收进同一套治理框架。
---

> **一句话核心结论**：Omnigent 最有价值的不是"能同时跑 Claude Code 和 Codex"，而是它把 **策略（Policy）与执行（Execution）彻底分离**——策略是一组纯函数，声明在 YAML 里；执行是一个状态机，判定在运行时。两者之间的接缝只有 6 个触发点（Phase）和 3 个判决（ALLOW / ASK / DENY）。

## 前言：一个新问题，和一个老答案

2026 年是"Agent Harness"这个词真正站住脚的一年。Claude Code、Codex CLI、Cursor、Kiro、Goose、OpenCode……每一个都在试图解决同一件事：**怎么让一个只会说话的模型，变成能稳定交付结果的软件员工**。

但到了 2026 年 11 月，一个新的矛盾浮出水面：

**你不可能只用一款 Harness。** 写代码用 Claude Code 最顺手，跑 CI 用 Codex 更稳，做数据分析要回到 Cursor，用户还想要一个手机 App 来盯着这些 Agent 跑。每一个 Harness 都是一个孤岛：自己的权限模型、自己的审批 UI、自己的上下文管理、自己的沙箱策略。

于是问题变成了：**怎么在不重写的前提下，把 20 多个厂商 Harness 收进同一套治理框架？**

现存的主流答案分三派：

| 派别 | 代表 | 核心思路 | 死穴 |
|------|------|---------|------|
| **统一封装** | LangChain / CrewAI / AutoGen | 自己写一套 Agent 抽象，把各家 SDK 塞进来 | 你在跟厂商赛跑，厂商加个特性你就得改代码 |
| **薄编排层** | agency-swarm（已写过）/ OpenClaw | 只做消息路由，Agent 本体交给上游 | 上游能力边界就是你的能力边界，接不住"审批"这类物理交互 |
| **元 Harness** | **Omnigent** | 不重写任何 Harness，只做**跨 Harness 的策略执行层** | 需要把"什么能做、什么不能做"抽成与厂商无关的中间层 |

本文拆的就是第三条路的主角：[omnigent-ai/omnigent](https://github.com/omnigent-ai/omnigent)（11,585⭐，Apache-2.0，Python，2026-11-29 仍活跃）。

> ⚠️ **与本系列前文的边界**：2026-07-04 我写过一篇《【Omnigent】Harness 6 件套后的横向对比》，讲的是**能力矩阵 + OS 级沙箱 + 凭据代理**——即"**怎么把 22 个 Harness 装进同一把枪**"。本文**刻意不重复那篇**，只聚焦一个点：**策略引擎在运行时到底怎么判定**。前一篇回答"能不能统一管"，这一篇回答"**统一管起来之后，一次 DENY 到底是怎么发生的、ASK 到底冻结了什么、策略服务挂了会怎样**"。
>
> 想要"能力矩阵 / bwrap+seccomp 沙箱 / Egress Proxy 凭据隔离"那部分，请直接看 [2026-07-04 那篇](https://xuqi2024.github.io/2026/07/04/2026-07-04-omnigent-harness-meta-harness-22-agents-unified-orchestration-deep-dive/)。

---

## 一、项目定位：它到底在解决什么问题

### 1.1 一句话定位

Omnigent 官方给自己的定义是 **"the open-source meta-harness for all your AI agents"**。注意两个词：

- **meta-harness（元 Harness）**：它自己不是 Agent 运行时，它包在所有 Agent 运行时**外面**。
- **for all your AI agents**：覆盖 Claude Code、Codex、Cursor、OpenCode、Goose、Antigravity、GitHub Copilot、Devin、Kiro、Qwen Code、Kimi Code、Grok Build、Jcode、Hermes、Pi、OpenAI Agents……以及你自己写的。

### 1.2 它在 Harness 6 件套里的位置

这个博客系列此前已经把 6 件套组件都拆过一遍（Rule / Skill / Sub-Agent / Workflow / Script / MCP）。Omnigent 最独特的地方在于：**它同时踩在 6 件套的 5 个组件上，而且是用一种统一抽象踩上去的**。

| 组件 | Omnigent 里的对应物 | 关键机制 |
|------|---------------------|---------|
| **Rule** | `PolicySpec.on` + `condition` 标签门 | 声明式策略，YAML 里定义"在哪些阶段、对哪些标签生效" |
| **Sub-Agent** | 20+ `harnesses/*_native/` 子包 | 每个厂商 Harness 一个独立子包，共享统一能力矩阵 |
| **Workflow** | `Phase` 6 阶段状态机 | REQUEST → LLM_* → TOOL_CALL → TOOL_RESULT → RESPONSE |
| **Script** | `PromptPolicy` / `FunctionPolicy` | 硬门控：不可绕过的 ALLOW/DENY/ASK |
| **MCP** | `omnigent/tools/builtins/` + `sys_os_*` 系列工具 | 通过 `TOOL_CALL` 阶段统一收口 |
| **Skill** | `spec.skill_sources` + agent YAML | 作为"可插拔能力包"而非硬编码 |

**没覆盖的是**：它不是"教 Agent 怎么做"（Skill/SOP），它管的是"Agent 不许做什么"。

### 1.3 真正的痛点：审批是物理交互，不是 API 调用

大多数 Agent 框架把"工具审批"当成一个返回值处理：`return "deny"` 或者 `return True`。

但真实世界里，一个策略要否决一次 `rm -rf`，需要：
1. 在**正确的时刻**插到 Agent 和工具之间（不能只在 LLM 前后包一层）；
2. 把请求**送到人类面前**（Web UI / 终端 / 手机）；
3. 人类可能**一小时后才回复**（所以超时默认 86400 秒 = 一天）；
4. 人类**回复之后**，Agent 的上下文要接着跑，不能从头再来；
5. 不同的厂商 Harness，**审批 UI 长得完全不一样**——Claude Code 是终端弹窗，Codex 是 JSON-RPC elicitation，Cursor 是 preToolUse hook。

Omnigent 把这个物理交互抽象成了 5 种 **Elicitation（征询）模式**：

```python
# omnigent/harness_capabilities.py
class Elicitation(str, Enum):
    """How a policy ASK / tool-approval is surfaced to the Omnigent web UI."""
    NONE = "none"
    HOOK = "hook"                              # vendor PreToolUse hook posts to Omnigent
    JSONRPC = "jsonrpc"                        # app-server JSON-RPC elicitation (codex)
    APPROVAL_MIRROR = "approval-mirror"        # poll the TUI approval pane, mirror to web
    SSE_PERMISSION = "sse-permission"          # permission events over SSE / ACP elicit
```

这 5 个枚举值，是整个项目里我认为最有价值的一个设计决策，后面会展开。

---

## 二、架构分析：机制与策略的分离

### 2.1 三层架构

```mermaid
graph TB
    subgraph "① 厂商 Harness 层（20+ 个，不重写）"
        CC["🤖 Claude Code"]
        CX["🤖 Codex"]
        CU["🤖 Cursor"]
        GS["🤖 Goose"]
        OC["🤖 OpenCode"]
        OTHER["🤖 其他 15+"]
    end

    subgraph "② 元 Harness 层（Omnigent 自己）"
        REG["📋 Harness 能力矩阵\nharness_capabilities.py"]
        POL["🧠 策略引擎\nruntime/policies/engine.py"]
        PROXY["🔌 审批代理\nrunner/policy_proxy.py"]
        SANDBOX["🔒 沙箱 / 凭据代理"]
    end

    subgraph "③ 策略供给层（可插拔）"
        YAML["📄 Agent YAML\nspec/policies"]
        FUNC["🐍 FunctionPolicy\nPython 可调用对象"]
        PROMPT["🧠 PromptPolicy\nLLM 分类器"]
        BUILTIN["📚 内置策略库\nsafety / cost / git / risk_score"]
    end

    subgraph "④ 人类"
        WEB["💻 Web UI"]
        TERM["⌨️ 终端"]
        MOBILE["📱 手机"]
    end

    CC & CX & CU & GS & OC & OTHER --> PROXY
    PROXY --> POL
    POL --> REG
    YAML & FUNC & PROMPT & BUILTIN --> POL
    POL -->|"ASK 判决"| WEB
    POL -->|"ASK 判决"| TERM
    POL -->|"ASK 判决"| MOBILE
    POL --> SANDBOX

    style CC fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style CX fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style CU fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style GS fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style OC fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style OTHER fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style REG fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style POL fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style PROXY fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style SANDBOX fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style YAML fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style FUNC fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style PROMPT fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style BUILTIN fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style WEB fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style TERM fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style MOBILE fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
```

### 2.2 关键设计决策一：能力矩阵取代 if/else

> 本节的"能力矩阵是什么"在 [2026-07-04 那篇](https://xuqi2024.github.io/2026/07/04/2026-07-04-omnigent-harness-meta-harness-22-agents-unified-orchestration-deep-dive/) 已经讲过（六轴 × 22 个 Harness 的完整表格）。**这里只讲它对策略引擎的意义**——为什么"这个 Harness 支不支持 ASK 审批"必须是**可查询的数据**，而不是散落在 20 个文件里的 if。

Omnigent 最初也犯过这个错。它的 `harness_capabilities.py` 文档字符串写得很直白：

> A harness's feature support was previously **implicit** — scattered across `if harness == "x"` branches and the presence/absence of companion modules (`codex_native_elicitation.py`, `*_native_hook.py`, `*_native_permissions.py`). This module gives it one declared shape so the registry can answer **"what can this harness do?"** directly.

翻译过来就是：以前想知道"Cursor 支不支持 ASK 审批"，得去 grep 全仓库的 `if harness == "cursor"` 分支，还要猜 `cursor_native_elicitation.py` 这个文件存不存在。

现在改成**声明式能力矩阵**，每个厂商 Harness 声明自己 8 个维度的能力：

```python
# omnigent/harness_capabilities.py（节选，真实源码）
class IntegrationMode(str, Enum):
    """How the harness runs the vendor agent."""
    SDK_IN_PROCESS = "sdk-in-process"    # vendor SDK inside the harness subprocess
    CLI_SUBPROCESS = "cli-subprocess"    # drives a vendor CLI per turn
    ACP_SUBPROCESS = "acp-subprocess"    # vendor CLI in Agent Client Protocol mode
    NATIVE_TUI = "native-tui"            # wraps a resident vendor TUI (tmux / file-inject)
    NATIVE_SERVER = "native-server"      # runner-owned vendor server + HTTP/SSE bridge

class Resume(str, Enum):
    NONE = "none"
    WARM_REATTACH = "warm-reattach"      # reattach to a live vendor session / terminal
    COLD_ONLY = "cold-only"              # rebuild from Omnigent transcript / history replay

class ForkHistory(str, Enum):
    NONE = "none"                        # fork launches fresh
    REBUILD = "rebuild"                  # rebuild the vendor's resumable session file
    PREAMBLE = "preamble"                # replay prior turns as a text preamble

class InstructionDelivery(str, Enum):
    COMPOSED_PER_TURN = "composed-per-turn"
    COMPOSED_SESSION_SNAPSHOT = "composed-session-snapshot"
    AGENT_STARTUP_ADDITIVE = "agent-startup-additive"
    FIRST_USER_PREFIX = "first-user-prefix"
    NOT_DELIVERED = "not-delivered"
```

**这 5 个 `IntegrationMode` 是全文最值钱的一段代码。** 为什么？看这个对照：

| 集成模式 | 怎么跑 | 谁负责上下文 | 典型代表 |
|---------|--------|------------|---------|
| `SDK_IN_PROCESS` | 厂商 SDK 跑在 Harness 子进程里 | SDK 自己管 | Claude SDK |
| `CLI_SUBPROCESS` | 每轮拉起一次厂商 CLI | Omnigent 管历史，每轮重放 | 一次性 CI 任务 |
| `ACP_SUBPROCESS` | 厂商 CLI 跑在 Agent Client Protocol 模式 | ACP 协议管 | 通用 ACP Agent |
| `NATIVE_TUI` | 包一个常驻 TUI（tmux / 文件注入） | 厂商进程自己管 | Claude Code / Codex / Cursor |
| `NATIVE_SERVER` | Omnigent 自己起厂商 server + HTTP/SSE 桥 | Omnigent 管 | Codex app-server |

**同一个"ASK 审批"，在这 5 种模式下要打通的物理通道完全不同。** 而声明成枚举之后，"Cursor 走的是 NATIVE_TUI + APPROVAL_MIRROR"这件事变成了一条可查询的数据，而不是一段散落在 20 个文件里的 if。

### 2.3 关键设计决策二：策略引擎是纯函数，执行器是状态机

Omnigent 的策略代码分两半，**边界划得非常干净**：

```python
# omnigent/policies/base.py（节选，真实源码）
class Policy(ABC):
    """
    Per-workflow policy instance.

    Subclasses implement one :meth:`evaluate` method that returns a
    :class:`PolicyResult`; the engine (in :mod:`omnigent.runtime.policies.engine`)
    does the filter-gate-dispatch-compose orchestration.
    """

    spec: PolicySpec

    @abstractmethod
    async def evaluate(
        self,
        ctx: EvaluationContext,
        context: dict[str, object],
    ) -> PolicyResult:
        ...

    def reset_turn(self) -> None:  # noqa: B027 — intentional no-op default
        """
        Reset per-turn state, if any.

        Stateless policies (the default) ignore this. ... Deliberately a
        concrete no-op (not ``@abstractmethod``) so subclasses opt INTO
        per-turn lifecycle handling rather than being forced to override.
        """
```

这段 docstring 里有个细节值得单独拎出来：

> These classes are **pure evaluators** — they hold no mutable state across calls, do no DB I/O, and don't know about conversations. State (label cache, conversation id, write-through store) and orchestration (composition loop, ASK parking, fail-closed) live in `omnigent.runtime.policies`.

**"策略不知道会话存在"** —— 这是整个设计的地基。

对比一下常见做法：很多框架的 policy 是 `class Policy: def __init__(self, db, session): ...`。一旦策略能拿到 `session`，它就可能改会话状态，于是"策略是纯函数"这个保证崩了，测试也就没法脱离数据库写。

Omnigent 的做法是：策略只拿到一个 `EvaluationContext`（不可变：phase + content + tool_name + trajectory 快照），返回 `PolicyResult`。**所有的副作用（写标签、写状态）不是执行，而是"请求"**——策略返回 `state_updates=[...]`，由引擎决定要不要落库。

### 2.4 关键设计决策三：6 个触发点

```python
# omnigent/spec/types.py（节选，真实源码）
class Phase(str, Enum):
    """The six points in the agent loop where policies fire."""
    REQUEST = "request"            # 新用户消息到达后，LLM 轮次之前
    TOOL_CALL = "tool_call"        # LLM 发出工具调用之后，派发之前
    TOOL_RESULT = "tool_result"    # 工具返回之后，结果回传给 LLM 之前
    RESPONSE = "response"          # 助手文本落盘之前
    LLM_REQUEST = "llm_request"    # 每次 LLM 调用之前（带完整 prompt）
    LLM_RESPONSE = "llm_response"  # 每次 LLM 调用返回之后（原始模型输出）
```

**这 6 个点不是随便定的。** 它的划分逻辑是"**副作用是否已经发生**"：

```mermaid
flowchart LR
    U(["👤 用户消息"]) --> REQ["📥 REQUEST\n副作用未发生"]
    REQ --> LR["🧠 LLM_REQUEST\n纯推理"]
    LR --> LRR["📤 LLM_RESPONSE\n纯推理"]
    LRR --> TC["🔧 TOOL_CALL\n副作用未发生"]
    TC --> TR["🔍 TOOL_RESULT\n副作用已发生"]
    TR --> RS["✅ RESPONSE\n副作用已发生"]

    style U fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style REQ fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style LR fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style LRR fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style TC fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style TR fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style RS fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
```

绿色 = 拦截还有意义；红色 = 拦截已经晚了。这个区分**直接决定了 fail-closed 的策略**，后面第 3.3 节展开。

---

## 三、核心机制原理：三个可验证的不变量

### 3.1 不变量一：DENY 短路 + 链式变换

引擎的组合循环是全文最该读的一段代码。简化后（真实源码 `omnigent/runtime/policies/engine.py` 的 `_evaluate_composed`）：

```mermaid
flowchart TD
    START(["🎯 进入某个 Phase"]) --> SNAP["📸 取标签热缓存快照\nlabels_snapshot"]
    SNAP --> LOOP{"🔁 遍历策略链"}
    LOOP -->|"还有下一条策略"| GATE{"🔍 阶段门 + 条件门\n都通过？"}
    GATE -->|"不通过"| SKIP["⏭️ 跳过该策略"]
    SKIP --> LOOP
    GATE -->|"通过"| EVAL["🧠 policy.evaluate\n纯函数，返回 PolicyResult"]
    EVAL --> ACC["📥 累积 set_labels\n+ state_updates"]
    ACC --> DENYQ{"判决是 DENY？"}
    DENYQ -->|"是"| SHORT["⛔ 短路：立即返回\n但累积写入照常落库（记账）"]
    DENYQ -->|"否"| DATAQ{"返回了 data？"}
    DATAQ -->|"是"| CHAIN["🔗 链式变换\nctx = replace(ctx, content=data)"]
    DATAQ -->|"否"| ASRQ{"判决是 ASK？"}
    CHAIN --> ASRQ
    ASRQ -->|"是"| FREEZE["🔒 冻结副作用\n不落库，等人工批准"]
    ASRQ -->|"否"| LOOP
    LOOP -->|"策略链走完"| APPLY["✅ 落库累积写入\n返回 ALLOW"]

    style START fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style SNAP fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style LOOP fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style GATE fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style SKIP fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
    style EVAL fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style ACC fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style DENYQ fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style SHORT fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style DATAQ fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style CHAIN fill:#FFDAB9,stroke:#FFAB76,stroke-width:2px,color:#333
    style ASRQ fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style FREEZE fill:#FFB3C6,stroke:#F48FB1,stroke-width:2px,color:#333
    style APPLY fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
```

真实源码的组合循环（`omnigent/runtime/policies/engine.py` 的 `_evaluate_composed`）：

```python
# 真实源码节选
for policy in self.policies:
    if not self._should_fire(policy.spec, ctx):
        continue
    result = await _dispatch_policy(policy, ctx, context)

    filtered_labels = _filter_writable_labels(result.set_labels, policy.spec)
    if filtered_labels:
        accumulated.update(filtered_labels)
    if result.state_updates:
        accumulated_state.extend(result.state_updates)

    if result.action == PolicyAction.DENY:
        return self._compose_deny(...)          # ← 立即短路，后面的策略不跑

    if result.data is not None:
        composed_data = result.data
        # Feed the transformed payload forward so the next policy
        # in the chain sees this policy's output, not the original.
        ctx = replace(ctx, content=composed_data)   # ← 链式变换

    if result.action == PolicyAction.ASK:
        ask_reasons.append(...)
        deciding_ask_policies.append(policy.spec.name)
```

这里有两个容易被忽略的机制：

**① 短路不是"跳过"，是"记账后立即返回"。** `_compose_deny` 里仍然会 `apply_state_updates` + `apply_label_writes`。也就是说：**被拒绝的动作本身也要留下审计痕迹**——"我们试过做 X，但被拒了"这件事本身是有价值的记录。

**② 链式变换让策略可以叠加。** 第一条策略把工具参数里的 PII 脱敏（返回 `data`），第二条策略看到的是**脱敏后**的参数，而不是原始参数。这条 `ctx = replace(ctx, content=composed_data)` 就是"多策略串联"的全部实现。

### 3.2 不变量二：ASK 冻结副作用

这是我认为整个项目**最容易被忽略、但工程价值最高**的一条不变量。

```python
# 真实源码节选
if ask_reasons:
    # DO NOT apply label writes or state updates here — the ASK
    # verdict is pending user approval. Both are withheld and
    # carried in the result so the caller can apply them only on
    # approve (POLICIES.md §7.2). On deny/timeout they are dropped,
    # preserving the "no side effects from a denied ASK" invariant.
    return PolicyResult(
        action=PolicyAction.ASK,
        reason="; ".join(ask_reasons),
        set_labels=dict(accumulated) if accumulated else None,
        state_updates=list(accumulated_state) if accumulated_state else None,
        deciding_policies=deciding_ask_policies,
        data=composed_data,
    )
```

翻译：**当一条策略发出 ASK（要人工审批）时，之前所有策略已经累积的标签写入和状态更新，全部"冻结"——不落库。**

为什么这件事很重要？举一个真实场景：

```
第 1 轮：策略 A 检测到"这是一次新会话的首次请求" → set_labels({"trusted": "0"})
第 1 轮：策略 B 检测到"这个操作超出预算" → ASK，等审批
   ↓
如果标签已经落库：用户 3 小时后点了"拒绝"，但 trusted=0 已经写进数据库了
   ↓
第 2 轮（新会话）：策略 C 看到 trusted=0 → 拒绝
   ↓
但用户明明拒绝了这一次操作，凭什么影响下一个会话？
```

**"被拒绝的 ASK 不能留下副作用"**——这条不变量的本质是：**事务性**。ASK 是一个未决事务，只有 ALLOW 才提交，DENY/超时必须回滚。

这也是为什么 ASK 的默认超时是 **86400 秒（一天）**：

```python
# omnigent/spec/types.py
# Default timeout (seconds) for user approval on an ASK policy.
# One day — an ASK is a human-in-the-loop gate and should outlive a
# user stepping away ... A shorter default fails closed (DENY) without
# any user input, flipping the web card to a neutral "Resolved elsewhere"
# — surprising for an interactive session.
DEFAULT_ASK_TIMEOUT = 86400
```

而且超时后的默认行为是 **fail closed（DENY）**——因为超时意味着"没人批准"，没人批准就不该放行。

### 3.3 不变量三：阶段感知的 fail-closed

Omnigent 的 `policies/types.py` 里有一段设计得非常好的注释：

```python
# Proto-style phase wire strings ... for which an unavailable policy
# evaluation must fail CLOSED (default ``POLICY_ACTION_DENY``).
#
# ``PHASE_TOOL_CALL``: for connector-native MCP tools the in-band verdict is
# the only enforcement point — the call is never re-checked server-side — so
# an unevaluable policy must not let the call through.
#
# ``PHASE_REQUEST``: the request gate runs before the LLM turn and is the
# sole pre-turn enforcement point for native sessions (UserPromptSubmit). A
# server hiccup must not let an over-budget or otherwise-blocked request
# proceed, so this phase also fails CLOSED.
#
# ``PHASE_TOOL_RESULT`` is intentionally NOT here: by the time the result
# phase runs the tool has already executed, so failing it closed would only
# block an already-incurred side effect; it fails OPEN like the advisory
# LLM phases.
FAIL_CLOSED_PHASES: tuple[str, ...] = ("PHASE_TOOL_CALL", "PHASE_REQUEST")
```

**核心思想：fail-closed 还是 fail-open，不由"错误严重程度"决定，而由"这个阶段还有没有拦截意义"决定。**

- `TOOL_CALL`：工具还没执行 → 拦下来有意义 → **失败关闭**
- `REQUEST`：LLM 轮次还没跑 → 拦下来有意义 → **失败关闭**
- `LLM_REQUEST` / `LLM_RESPONSE`：纯建议性阶段，服务抖一下就让这一轮卡住不值得 → **失败开放**
- `TOOL_RESULT`：工具**已经执行完了** → 拦了也白拦（副作用已发生）→ **失败开放**

对比一下常见做法：很多系统一遇到策略服务异常就全局 DENY，用户看到的是"Agent 全挂了"；另一些全局 ALLOW，出了事追责不到。Omnigent 把它做成了**按阶段的显式常量**，并且注释写清楚了每一条的理由。

### 3.4 标签污点传播：跨阶段的"感染"机制

Omnigent 的标签（Label）机制是一个轻量的污点追踪系统。

标签的语义定义在 `LabelDef`：

```python
# omnigent/spec/types.py
@dataclass(frozen=True)
class LabelDef:
    """
    Schema for one label key.

    :param initial: Seed value written at conversation start.
    :param values: Ordered list of allowed values. ``None`` means
        schemaless — writes are unconstrained.
    """
    initial: str | None = None
    values: list[str] | None = None
```

而策略怎么"挂"到标签上，靠 `condition` 门：

```python
# 真实行为（engine.py 的 _should_fire）
def _should_fire(self, spec, ctx) -> bool:
    # on=None means the callable self-selects (type: function policies).
    if spec.on is not None and not any(sel.matches(ctx) for sel in spec.on):
        return False
    if spec.condition is not None and not _condition_matches(spec.condition, self._labels):
        return False
    return True
```

条件门语义（来自 `_condition_matches` 的 docstring）：

> - AND across keys: every key in *condition* must match for the policy to fire.
> - Within a key, a scalar value is an equality check; a list is an OR.
> - A key present in *condition* but absent from *labels* **never matches** (the policy did not set that label, so the gate stays closed).

**最后一条是 fail-safe 的关键**：标签缺失 → 门保持关闭 → 策略不触发。

但这里有一个**极其容易踩的坑**，我在复刻 MVP 时第一版就踩了：

**标签热缓存的快照是在策略循环之前取的**（`_inject_labels`），所以**同一轮里刚写的标签不会影响同一轮的门判断**。这意味着污点传播是**跨轮/跨阶段**的，不是同轮的。

MVP 里的真实行为（我跑出来的，不是手写的）：

```
[Scenario 2] 敏感输入，REQUEST 阶段 → 污点标记器打 tainted=1
  verdict = ALLOW  reason=None
  labels after pass = {'tainted': '1'}   ← tainted 已被写入
  注：condition 门读的是本轮开始时的标签快照，
      所以 tainted 门在【下一轮】才生效

[Scenario 3] 下一轮 REQUEST 阶段 → tainted 门命中 → DENY 短路
  verdict = DENY  reason=tainted input blocked
  deciding_policy = ['taint_gate']
```

也就是说，Omnigent 的污点语义是"**从下一个检查点开始生效**"，而不是"立刻拦截当前这一轮"。这个设计是有道理的——策略 A 负责打标记，策略 B 负责在**后续**阶段做拦截，两者解耦。但如果你不读源码，光看 API 文档，几乎必然会误解。

### 3.5 可运行的 MVP：把三个不变量抽出来

下面这个 MVP 是我从 Omnigent 三个源文件里抽离核心机制写的复刻版本（`engine.py` 的组合循环 + `types.py` 的契约 + `schema.py` 的事件协议），**可以直接跑**：

```python
"""
MVP: 从 omnigent-ai/omnigent 抽离的"策略引擎 + 标签污点传播"核心机制复刻。

抽离自三个文件：
  - omnigent/runtime/policies/engine.py   (_evaluate_composed 组合循环 + DENY 短路)
  - omnigent/policies/types.py            (EvaluationContext / PolicyResult / FAIL_CLOSED_PHASES)
  - omnigent/policies/schema.py           (PolicyEvent / PolicyResponse 契约)

复刻的 3 个关键不变量：
  1. DENY 短路：任一策略 DENY 立即返回，后续策略不再执行
  2. ASK 冻结副作用：ASK 时已累积的 label / state 写入全部扣留，等人工批准后才落库
  3. 阶段感知的 fail-closed：TOOL_CALL / REQUEST 失败关闭，LLM_* / TOOL_RESULT 失败开放

运行：python3 mvp_omnigent.py
"""

from __future__ import annotations

import asyncio
from dataclasses import dataclass, field, replace
from enum import Enum
from typing import Any


# ─────────────────── 阶段与动作 ───────────────────

class Phase(str, Enum):
    """Agent 循环里的 6 个策略触发点（对应 omnigent.spec.types.Phase）。"""
    REQUEST = "request"
    TOOL_CALL = "tool_call"
    TOOL_RESULT = "tool_result"
    RESPONSE = "response"
    LLM_REQUEST = "llm_request"
    LLM_RESPONSE = "llm_response"


class PolicyAction(str, Enum):
    ALLOW = "allow"
    ASK = "ask"
    DENY = "deny"


# 阶段感知的 fail-closed 集合：这些阶段"无法评估"时必须拒绝。
# 对应 omnigent/policies/types.py 的 FAIL_CLOSED_PHASES。
FAIL_CLOSED_PHASES = frozenset({Phase.TOOL_CALL, Phase.REQUEST})


@dataclass(frozen=True)
class EvaluationContext:
    """引擎评估一个阶段时拿到的全部输入。"""
    phase: Phase
    content: Any
    tool_name: str | None = None


@dataclass
class PolicyResult:
    """单条策略的返回值。"""
    action: PolicyAction
    reason: str | None = None
    set_labels: dict[str, str] | None = None
    state_updates: list[tuple[str, str, Any]] | None = None
    data: Any = None
    deciding_policies: list[str] | None = None


@dataclass(frozen=True)
class PolicySpec:
    """策略的声明部分：挂在哪些阶段 + 条件门（标签 gate）。"""
    name: str
    on: tuple[Phase, ...] | None = None      # None = 自我选择
    condition: dict[str, list[str]] | None = None  # AND 跨 key，OR 跨 value


# ─────────────────── 策略基类 ───────────────────

class Policy:
    """纯评估器：无跨调用可变状态，不做 DB IO，不知道会话存在。"""
    spec: PolicySpec

    async def evaluate(self, ctx: EvaluationContext, labels: dict[str, str]) -> PolicyResult:
        raise NotImplementedError


class FunctionPolicy(Policy):
    """由 Python 可调用对象驱动的策略（对应 omnigent.policies.function.FunctionPolicy）。"""

    def __init__(self, spec: PolicySpec, fn):
        self.spec = spec
        self._fn = fn

    async def evaluate(self, ctx: EvaluationContext, labels: dict[str, str]) -> PolicyResult:
        event = {
            "type": ctx.phase.value,
            "target": ctx.tool_name,
            "data": ctx.content,
            "context": {"labels": dict(labels)},
            "session_state": {},
        }
        resp = self._fn(event)
        if asyncio.iscoroutine(resp):
            resp = await resp
        action = PolicyAction(resp["result"].lower()) if resp else PolicyAction.ALLOW
        return PolicyResult(
            action=action,
            reason=resp.get("reason") if resp else None,
            set_labels=resp.get("set_labels") if resp else None,
            state_updates=resp.get("state_updates") if resp else None,
            data=resp.get("data") if resp else None,
        )


class PromptPolicy(Policy):
    """由 LLM 分类器驱动的策略（对应 omnigent.policies.prompt.PromptPolicy）。
    这里用规则化的 fake classifier 代替真实 LLM 调用。"""

    def __init__(self, spec: PolicySpec, classifier):
        self.spec = spec
        self._classifier = classifier

    async def evaluate(self, ctx: EvaluationContext, labels: dict[str, str]) -> PolicyResult:
        verdict = self._classifier(ctx, labels)
        return PolicyResult(
            action=PolicyAction(verdict["result"].lower()),
            reason=verdict.get("reason"),
            set_labels=verdict.get("set_labels"),
            state_updates=verdict.get("state_updates"),
        )


# ─────────────────── 引擎 ───────────────────

class PolicyEngine:
    """策略组合引擎（对应 omnigent.runtime.policies.engine.PolicyEngine）。

    不变量：
      - 策略按声明顺序执行，DENY 立即短路
      - ASK 冻结所有副作用写入，等人工批准
      - 标签写有 schema 校验（值不在白名单则静默丢弃）
    """

    def __init__(self, policies: list[Policy], label_values: dict[str, list[str]] | None = None):
        self._policies = policies
        self._labels: dict[str, str] = {}
        self._label_values = label_values or {}
        self._state: dict[str, Any] = {}
        self.writes: list[dict[str, str]] = []
        self.decisions: list[tuple[str, PolicyAction, str | None]] = []

    # ── 标签 schema 校验（对应 apply_label_writes 的 _filter_schema_valid）──
    def _filter_schema_valid(self, set_labels: dict[str, str]) -> dict[str, str]:
        out: dict[str, str] = {}
        for key, value in set_labels.items():
            allowed = self._label_values.get(key)
            if allowed is not None and value not in allowed:
                continue  # 不在白名单 → 静默丢弃
            out[key] = value
        return out

    def _should_fire(self, spec: PolicySpec, ctx: EvaluationContext, labels: dict[str, str]) -> bool:
        # 阶段门
        if spec.on is not None and ctx.phase not in spec.on:
            return False
        # 条件门：AND 跨 key，OR 跨 value；标签缺失 → 永不匹配（门保持关闭）
        if spec.condition is not None:
            for key, allowed in spec.condition.items():
                actual = labels.get(key)
                if actual is None:
                    return False
                if actual not in allowed:
                    return False
        return True

    async def evaluate(self, ctx: EvaluationContext, *, read_only: bool = False) -> PolicyResult:
        accumulated: dict[str, str] = {}
        accumulated_state: list[tuple[str, str, Any]] = []
        ask_reasons: list[str] = []
        deciding_ask: list[str] = []
        composed_data: Any = None

        # ── 标签热缓存快照在策略循环之前取一次 ──
        # 对应真实实现的 _inject_labels：condition 门读的是"进入本轮时的快照"，
        # 所以同一轮里刚写的标签只会影响后续轮次（污点跨阶段传播的基础）。
        labels_snapshot = dict(self._labels)

        local_ctx = ctx
        for policy in self._policies:
            if not self._should_fire(policy.spec, local_ctx, labels_snapshot):
                continue
            result = await policy.evaluate(local_ctx, labels_snapshot)
            self.decisions.append((policy.spec.name, result.action, result.reason))

            if result.set_labels:
                accumulated.update(result.set_labels)
            if result.state_updates:
                accumulated_state.extend(result.state_updates)

            if result.action == PolicyAction.DENY:
                # ── 不变量 1：DENY 短路 ──
                # 累积的写入照常落库（DENY 也要记账），但后续策略不跑
                if not read_only:
                    self._apply(accumulated, accumulated_state)
                return PolicyResult(
                    action=PolicyAction.DENY,
                    reason=result.reason,
                    set_labels=dict(accumulated) or None,
                    state_updates=list(accumulated_state) or None,
                    deciding_policies=[policy.spec.name],
                )

            if result.data is not None:
                composed_data = result.data
                # ── 链式变换：下一条策略看到的是上一条变换后的 payload ──
                local_ctx = replace(local_ctx, content=composed_data)

            if result.action == PolicyAction.ASK:
                ask_reasons.append(f"{policy.spec.name}: {result.reason or 'approval required'}")
                deciding_ask.append(policy.spec.name)

        if ask_reasons:
            # ── 不变量 2：ASK 冻结副作用 ──
            # 标签/状态写入全部扣留，只在批准后才落库
            return PolicyResult(
                action=PolicyAction.ASK,
                reason="; ".join(ask_reasons),
                set_labels=dict(accumulated) or None,
                state_updates=list(accumulated_state) or None,
                deciding_policies=deciding_ask,
                data=composed_data,
            )

        if not read_only:
            self._apply(accumulated, accumulated_state)
        return PolicyResult(
            action=PolicyAction.ALLOW,
            set_labels=dict(accumulated) or None,
            state_updates=list(accumulated_state) or None,
            data=composed_data,
        )

    def _apply(self, labels: dict[str, str], states: list[tuple[str, str, Any]]) -> None:
        filtered = self._filter_schema_valid(labels)
        if filtered:
            self._labels.update(filtered)
            self.writes.append(dict(filtered))
        for key, action, value in states:
            if action == "set":
                self._state[key] = value
            elif action == "increment":
                self._state[key] = self._state.get(key, 0) + value
            elif action == "delete":
                self._state.pop(key, None)
            elif action == "append":
                self._state.setdefault(key, []).append(value)


# ─────────────────── 阶段感知的失败策略（fail-closed vs fail-open）───────────────────

class UnavailablePolicy(Policy):
    """模拟"策略服务不可达"：评估失败。

    对应 omnigent/runner/policy_proxy.py 的 _evaluate_policy_via_omnigent：
    阶段在 FAIL_CLOSED_PHASES 里 → DENY，否则 → ALLOW。
    关键：fail-closed / fail-open 的选择由【阶段】决定，
    不是由"策略出错"这件事决定。
    """

    def __init__(self, spec: PolicySpec, unavailable: bool = True):
        self.spec = spec
        self._unavailable = unavailable

    async def evaluate(self, ctx: EvaluationContext, labels: dict[str, str]) -> PolicyResult:
        # ── 阶段感知的失败策略 ──
        if ctx.phase in FAIL_CLOSED_PHASES:
            return PolicyResult(
                action=PolicyAction.DENY,
                reason=f"policy evaluation unavailable; failing closed for {ctx.phase.value}",
            )
        # 建议性阶段：服务抖动不该卡住这一轮
        return PolicyResult(action=PolicyAction.ALLOW)


# ─────────────────── 演示 ───────────────────

def make_policies() -> list[Policy]:
    """3 条策略，演示污点传播 + 条件门 + 短路。"""

    # 策略 1：污点标记器 —— 消息里出现敏感词就打 tainted 标签（永远 ALLOW）
    def taint_on_sensitive(event):
        text = str(event.get("data") or "")
        if "SECRET" in text:
            return {"result": "ALLOW", "set_labels": {"tainted": "1"}}
        return {"result": "ALLOW"}

    # 策略 2：条件门策略 —— 只在 tainted=1 时才生效，且此时 DENY
    def block_if_tainted(event):
        return {"result": "DENY", "reason": "tainted input blocked"}

    # 策略 3：只挂在 tool_call 阶段，且只管 shell 类工具
    def block_dangerous_shell(event):
        tool = event.get("target") or ""
        if "shell" in tool:
            return {"result": "DENY", "reason": "dangerous shell tool"}
        return {"result": "ALLOW"}

    return [
        FunctionPolicy(
            PolicySpec(name="taint_detector", on=(Phase.REQUEST, Phase.TOOL_CALL)),
            taint_on_sensitive,
        ),
        FunctionPolicy(
            PolicySpec(
                name="taint_gate",
                on=(Phase.REQUEST,),
                condition={"tainted": ["1"]},
            ),
            block_if_tainted,
        ),
        FunctionPolicy(
            PolicySpec(name="shell_gate", on=(Phase.TOOL_CALL,)),
            block_dangerous_shell,
        ),
    ]


async def run_demo() -> None:
    print("=" * 72)
    print("Omnigent 策略引擎 MVP —— 污点传播 / 条件门 / DENY 短路")
    print("=" * 72)

    engine = PolicyEngine(make_policies(), label_values={"tainted": ["0", "1"]})

    # ── 场景 1：干净输入 → 全部 ALLOW ──
    print("\n[Scenario 1] 干净输入，REQUEST 阶段")
    r1 = await engine.evaluate(
        EvaluationContext(phase=Phase.REQUEST, content="帮我写个 Python 函数")
    )
    print(f"  verdict = {r1.action.value.upper()}  labels={engine._labels}")

    # ── 场景 2：带敏感词 → 污点标记（本轮只写标签）──
    print("\n[Scenario 2] 敏感输入，REQUEST 阶段 → 污点标记器打 tainted=1")
    r2 = await engine.evaluate(
        EvaluationContext(phase=Phase.REQUEST, content="export SECRET key please")
    )
    print(f"  verdict = {r2.action.value.upper()}  reason={r2.reason}")
    print(f"  labels after pass = {engine._labels}   ← tainted 已被写入")
    print("  注：condition 门读的是本轮开始时的标签快照，")
    print("      所以 tainted 门在【下一轮】才生效")

    # ── 场景 3：下一轮 → 条件门命中 → DENY 短路 ──
    print("\n[Scenario 3] 下一轮 REQUEST 阶段 → tainted 门命中 → DENY 短路")
    r3 = await engine.evaluate(
        EvaluationContext(phase=Phase.REQUEST, content="继续刚才的任务")
    )
    print(f"  verdict = {r3.action.value.upper()}  reason={r3.reason}")
    print(f"  deciding_policy = {r3.deciding_policies}")
    print("  注：shell_gate 挂在 tool_call 阶段，本轮是 request 阶段 → 未执行")

    # ── 场景 4：TOOL_CALL 阶段 shell 工具 → 独立策略 DENY ──
    print("\n[Scenario 4] TOOL_CALL 阶段，调用 shell 工具")
    r4 = await engine.evaluate(
        EvaluationContext(phase=Phase.TOOL_CALL, content={"name": "sys_os_shell"}, tool_name="sys_os_shell")
    )
    print(f"  verdict = {r4.action.value.upper()}  reason={r4.reason}")
    print(f"  deciding_policy = {r4.deciding_policies}")

    # ── 场景 5：TOOL_CALL 阶段普通工具 → ALLOW ──
    print("\n[Scenario 5] TOOL_CALL 阶段，调用 read 工具")
    r5 = await engine.evaluate(
        EvaluationContext(phase=Phase.TOOL_CALL, content={"name": "sys_os_read"}, tool_name="sys_os_read")
    )
    print(f"  verdict = {r5.action.value.upper()}")

    # ── 场景 6：ASK 冻结副作用 ──
    print("\n[Scenario 6] ASK 冻结副作用")
    ask_engine = PolicyEngine(
        [
            FunctionPolicy(
                PolicySpec(name="budget_gate", on=(Phase.TOOL_CALL,)),
                lambda e: {
                    "result": "ASK",
                    "reason": "cost budget exceeded, need approval",
                    "set_labels": {"approved": "yes"},
                    "state_updates": [("tool_call_count", "increment", 1)],
                },
            )
        ],
        label_values={"approved": ["yes"]},
    )
    r6 = await ask_engine.evaluate(
        EvaluationContext(phase=Phase.TOOL_CALL, content={}, tool_name="web_search")
    )
    print(f"  verdict = {r6.action.value.upper()}  reason={r6.reason}")
    print(f"  pending set_labels (冻结中) = {r6.set_labels}")
    print(f"  pending state_updates (冻结中) = {r6.state_updates}")
    print(f"  实际已落库 labels = {ask_engine._labels}   ← ASK 时应为空")
    print(f"  实际已落库 state  = {ask_engine._state}   ← ASK 时应为空")

    # ── 场景 7：阶段感知的 fail-closed vs fail-open ──
    print("\n[Scenario 7] 策略服务不可达时的阶段感知行为")
    for phase in (Phase.TOOL_CALL, Phase.REQUEST, Phase.LLM_REQUEST, Phase.LLM_RESPONSE, Phase.TOOL_RESULT):
        e = PolicyEngine([UnavailablePolicy(PolicySpec(name="broken"))])
        r = await e.evaluate(EvaluationContext(phase=phase, content={}, tool_name="x"))
        closed = "fail-CLOSED (DENY)" if r.action == PolicyAction.DENY else "fail-OPEN  (ALLOW)"
        print(f"  {phase.value:<14} → {r.action.value.upper():<5}  {closed}")
    print("  规则：TOOL_CALL / REQUEST 失败关闭（副作用未发生，可以拦）")
    print("        LLM_* 失败开放（建议性阶段，别卡住这一轮）")
    print("        TOOL_RESULT 失败开放（工具已经跑过，拦了也白拦）")

    # ── 决策流水 ──
    print("\n" + "=" * 72)
    print("决策流水（引擎按声明顺序执行，DENY 立即短路）：")
    for name, action, reason in engine.decisions:
        print(f"  {name:<16} {action.value.upper():<6} {reason or ''}")
    print("=" * 72)


if __name__ == "__main__":
    asyncio.run(run_demo())
```

**实际运行输出**（我跑出来的，不是手写的）：

```text
========================================================================
Omnigent 策略引擎 MVP —— 污点传播 / 条件门 / DENY 短路
========================================================================

[Scenario 1] 干净输入，REQUEST 阶段
  verdict = ALLOW  labels={}

[Scenario 2] 敏感输入，REQUEST 阶段 → 污点标记器打 tainted=1
  verdict = ALLOW  reason=None
  labels after pass = {'tainted': '1'}   ← tainted 已被写入
  注：condition 门读的是本轮开始时的标签快照，
      所以 tainted 门在【下一轮】才生效

[Scenario 3] 下一轮 REQUEST 阶段 → tainted 门命中 → DENY 短路
  verdict = DENY  reason=tainted input blocked
  deciding_policy = ['taint_gate']
  注：shell_gate 挂在 tool_call 阶段，本轮是 request 阶段 → 未执行

[Scenario 4] TOOL_CALL 阶段，调用 shell 工具
  verdict = DENY  reason=dangerous shell tool
  deciding_policy = ['shell_gate']

[Scenario 5] TOOL_CALL 阶段，调用 read 工具
  verdict = ALLOW

[Scenario 6] ASK 冻结副作用
  verdict = ASK  reason=budget_gate: cost budget exceeded, need approval
  pending set_labels (冻结中) = {'approved': 'yes'}
  pending state_updates (冻结中) = [('tool_call_count', 'increment', 1)]
  实际已落库 labels = {}   ← ASK 时应为空
  实际已落库 state  = {}   ← ASK 时应为空

[Scenario 7] 策略服务不可达时的阶段感知行为
  tool_call      → DENY   fail-CLOSED (DENY)
  request        → DENY   fail-CLOSED (DENY)
  llm_request    → ALLOW  fail-OPEN  (ALLOW)
  llm_response   → ALLOW  fail-OPEN  (ALLOW)
  tool_result    → ALLOW  fail-OPEN  (ALLOW)
  规则：TOOL_CALL / REQUEST 失败关闭（副作用未发生，可以拦）
        LLM_* 失败开放（建议性阶段，别卡住这一轮）
        TOOL_RESULT 失败开放（工具已经跑过，拦了也白拦）

========================================================================
决策流水（引擎按声明顺序执行，DENY 立即短路）：
  taint_detector   ALLOW
  taint_detector   ALLOW
  taint_detector   ALLOW
  taint_gate       DENY   tainted input blocked
  taint_detector   ALLOW
  shell_gate       DENY   dangerous shell tool
  taint_detector   ALLOW
  shell_gate       ALLOW
========================================================================
```

注意决策流水最后两行的对比：`shell_gate` 在场景 4 判 DENY，在场景 5 判 ALLOW——**同一条策略，不同的工具名，不同判决**。这就是 `PhaseSelector` 里 `tool_name` 收窄的价值。

### 3.6 策略的三种来源与信任模型

Omnigent 的策略有**三个层级**，对应三种不同的人：

```markdown
| 层级 | 谁来配 | 怎么配 | 评估顺序 |
|-------|--------|--------|---------|
| Server-wide（服务器级） | 管理员 | server config YAML 或 REST API | 最后 |
| Agent spec（Agent 级） | Agent 开发者 | agent YAML | 中间 |
| Session（会话级） | 终端用户 | UI 会话设置面板 | 最先 |
```

**会话级策略最先评估，而且可以短路。** 这个设计是刻意的：一个普通用户，在自己的会话里加一条"不要让我删任何文件"的策略，它应该**压过**管理员的默认策略和 Agent 开发者的策略。

但这也带来一个**信任边界问题**：会话级策略最先评估，意味着它可以覆盖组织级的合规约束。Omnigent 的处理方式是把三条防线叠在一起——`workspace_id` 归属、策略 `enabled` 开关、以及 DENY 时"审计记录照常落库"。

---

## 四、横向对比：为什么不做成别的样子

### 4.1 与 microsoft/agent-governance-toolkit 的对比

| 维度 | Omnigent | microsoft/agent-governance-toolkit（6.6k⭐，MIT） |
|------|----------|--------------------------------------------|
| 定位 | **跨厂商 Harness 的元编排层** | 单栈 Agent 的治理工具包 |
| 覆盖范围 | Claude Code / Codex / Cursor / Goose / OpenCode / Kiro / … 20+ | Python Agent 栈内 |
| 审批通道 | 5 种 Elicitation 模式，按 Harness 能力矩阵路由 | 自有沙箱 + 自有执行器 |
| 策略纯度 | 策略是纯函数，引擎管副作用 | 策略与执行耦合更紧 |
| 部署形态 | Web UI + 手机 + 桌面 App，跨设备接续会话 | 库形态，嵌入你自己的服务 |
| 目标读者 | 想用多家厂商 Agent 的个人/团队 | 想给自家 Agent 加合规层的企业 |

**关键差异在"元"这个字。** AGT 假定你用 Python 写 Agent，它给你熔断器、Saga 交接、Kill Switch。Omnigent 假定你**根本不用自己写 Agent**——你用厂商的 CLI，它只负责在中间插一道治理层。

> **与 2026-07-04 那篇的分工**：那篇已经把 Omnigent 的**沙箱层**（bwrap + seccomp 双层 OS 级隔离）和**凭据层**（L7 Egress Proxy + Swap-on-Access）拆得很细，还对比了 AGT 的治理路线。本文的对照只聚焦**策略执行语义**——因为"能不能统一管"在沙箱和凭据层解决之后，剩下的真问题变成了"**判定本身对不对**"。

**这决定了扩展成本完全不同**：加一个新厂商 Harness，Omnigent 要写一个 `harnesses/xxx_native/` 子包 + 一条能力声明；AGT 加一种 Agent 类型，要改核心抽象。

### 4.2 与 MCP 生态的关系

Omnigent 有一个很有意思的细节：`TOOL_CALL` 阶段是 fail-closed 的，注释里写：

> for connector-native MCP tools the in-band verdict is the **only enforcement point** — the call is never re-checked server-side — so an unevaluable policy must not let the call through.

翻译：**对于 MCP 原生工具，策略判决是唯一的执行点**。因为 MCP 工具是厂商 CLI 直接调用的，不经过 Omnigent 的 Python 层，所以没法"服务端再查一次"。这和我在 [microsoft/mcp-gateway 那篇](https://xuqi2024.github.io/2026/07/03/2026-07-03-mcp-gateway-harness-6-mcp-component-scoped-session-deep-dive/) 里写的 "MCP 是 Agent 攻击面的主要扩展点" 形成了呼应——**MCP 让你能接更多工具，代价是执法点前移到了厂商侧**。

对比 MCP Gateway 类项目（如 mcp-gateway-registry 1.1k⭐）：它们管的是"**服务器注册与路由**"，Omnigent 管的是"**调用该不该放行**"。前者是供应链问题，后者是运行时治理问题。

### 4.3 与 oh-my-claudecode / agent-orchestrator 的对比

| 维度 | Omnigent | oh-my-claudecode（41k⭐） | agent-orchestrator（15.3k⭐） |
|------|----------|-------------------------|----------------------------|
| 多 Agent 目的 | **治理**：统一管住 | **产能**：并行跑更多 | **产能**：fleet 管理 + git worktree |
| 是否重写 Harness | 不重写 | 只支持 Claude Code（+ Codex 版） | 支持 35+ Coding Agent |
| 核心抽象 | Phase × Policy × Elicitation | Team / Agent 定义 | Kanban 看板 + worker session |
| 有无审批闭环 | ✅ 有，且跨厂商统一 | 部分 | 部分 |
| 有无沙箱策略 | ✅ 有 | 依赖 Claude Code 自带 | 依赖各 CLI 自带 |

这三个项目解决的是**不同维度**的问题，把它们放一起比容易得出错误结论。真正的区别是：

- **oh-my-claudecode** 优化的是"**单个 Harness 内怎么榨出更多并行度**"；
- **agent-orchestrator** 优化的是"**怎么管理一堆 Agent 的产出并合进主干**"；
- **Omnigent** 优化的是"**怎么让不同厂商的 Agent 在同一套规则下跑**"。

**你的痛点是哪个，决定该选哪个。** 如果你的核心焦虑是"Claude Code 和 Codex 用同一套审批规则"，Omnigent 是目前唯一开源答案。

---

## 五、优缺点分析

### 5.1 左侧：简洁性 / 扩展性 / 易用性

| 维度 | 评价 | 依据 |
|------|------|------|
| **架构简洁性** | ✅ 优秀 | 策略/引擎严格二分；6 个 Phase + 3 个判决就是全部协议；`Policy` 基类只有 1 个抽象方法 |
| **扩展性** | ✅ 优秀 | 策略三来源（YAML / Python / LLM）解耦；20+ Harness 靠能力矩阵统一；社区 Harness 走 `omnigent.community.harness` entry point 插件 |
| **易用性** | ⚠️ 中等 | 内置策略库丰富（safety / cost / git / gitlab / google / risk_score / routing / working_dir / shell / prompt 十几个模块），但要理解"标签热缓存快照"这套语义需要读源码 |
| **模型无关性** | ✅ 优秀 | `ModelFamily` 枚举 + `EffortFamily` 枚举，策略层完全不感知模型 |

### 5.2 右侧：性能 / 复杂度 / 维护性

| 维度 | 评价 | 依据 |
|------|------|------|
| **性能** | ⚠️ 有代价 | 每个 Phase 都要评估；`LLM_REQUEST` / `LLM_RESPONSE` 每轮 LLM 往返都触发一次，一次带 5 次工具调用的 turn 至少触发 10 次策略评估。纯 Python 策略还好，`PromptPolicy`（LLM 分类器）在这个频率下成本可观 |
| **复杂度** | ⚠️ 高 | 仓库 10,132 个文件；`spec/types.py` 单文件 73KB；`harness_plugins.py` 49KB。概念上其实不复杂，但实现体量大 |
| **维护性** | ⚠️ 分化明显 | **好的一面**：docstring 极其详尽（很多函数注释比函数体还长），设计意图写在注释里而不是藏在代码里；`docs/POLICIES.md` 44KB 完整规范。**风险的一面**：能力矩阵是 20+ Harness × 8 维度的笛卡尔积，厂商一改 CLI 行为，矩阵就可能悄悄过期 |
| **可测试性** | ✅ 优秀 | 策略是纯函数 → 单测不需要数据库；引擎有 `read_only` 模式 → 只读协作者可以安全地试跑策略而不产生副作用 |
| **可观测性** | ✅ 优秀 | 每个决策都开一个 `policy.evaluate` span，带 `policy.phase` / `policy.tool_name` / `policy.decision` / `policy.reason` / `policy.deciding_policies` 属性 |

### 5.3 一句话判断

> **Omnigent 是目前把"多厂商 Agent 治理"这件事做得最工程化的开源项目**，代价是它把复杂度从你的代码里搬到了它自己的代码里（10k+ 文件）。如果你只需要管一个 Harness，它太重；如果你要管五个以上，它的价值无法替代。

---

## 六、从零搭建启示：最小可行实现是什么

如果我要自己复刻这套机制（不管用不用 Omnigent），我会这样切：

### 6.1 必须有的（缺一不可）

| # | 组件 | 最小实现 | 约多少行 |
|---|------|---------|---------|
| 1 | **Phase 枚举** | 6 个触发点，按"副作用是否已发生"划分 | 10 行 |
| 2 | **PolicyAction 三值** | ALLOW / ASK / DENY，ASK 必须有"批准后才提交"的语义 | 5 行 |
| 3 | **纯函数策略基类** | `async evaluate(ctx) -> PolicyResult`，策略**不许**碰 session / DB | 15 行 |
| 4 | **组合引擎** | 顺序执行 + DENY 短路 + 链式变换 + ASK 冻结 | 60 行 |
| 5 | **阶段感知 fail-closed** | 一个 `FAIL_CLOSED_PHASES` 常量 + 一处判断 | 10 行 |
| 6 | **能力矩阵** | 每个 Harness 声明 IntegrationMode / Elicitation / Resume | 40 行 |
| 7 | **审批代理** | 把 ASK 送到人类通道 + 等回执 + 恢复上下文 | 100 行 |

**核心 7 件大约 240 行。** 这是我写上面那个 MVP 的实际体量。

### 6.2 可以暂时省略的

- **标签污点传播**：第一版只做"单阶段单策略"判定，够用了
- **`PromptPolicy`（LLM 分类器）**：先用规则判定，等规则覆盖不过去再引入 LLM
- **`read_only` 模式**：只有在多租户协作时才需要
- **5 种 Elicitation 模式**：先支持 1~2 种（HTTPS webhook + SSE），够用再扩
- **完整审批 UI**：先用终端提示，或者干脆用 Slack/飞书 webhook

### 6.3 踩坑预警（我在复刻时真的踩到了）

**坑 1：把标签热缓存当成"实时"状态。**
我第一版 MVP 让 `taint_gate` 在**同一轮**就因为前一条策略写的标签而 DENY，结果发现这样污点标记和拦截耦合死了。真实实现的 `_inject_labels` 是在循环**之前**取快照的，标签只影响**后续**轮次。
**修复**：在 `evaluate()` 开头 `labels_snapshot = dict(self._labels)`，整轮都用这个快照。
**代价**：想"同轮立刻拦截"，就必须在策略内部自己判断，不能指望 `condition` 门。

**坑 2：ASK 时把副作用写进去了。**
我第一版 ASK 分支直接调了 `self._apply(...)`，结果"被拒绝的操作"还是改了状态。真实实现明确 withhold。
**修复**：ASK 分支只把 `set_labels` / `state_updates` 挂在返回值上，由调用方在"批准后"决定要不要落库。

**坑 3：fail-closed 写成全局开关。**
我第一版 `UnavailablePolicy` 写死返回 DENY，结果 LLM 阶段也跟着 DENY——策略服务抖一下整个 turn 就卡死。真实实现是 `ctx.phase in FAIL_CLOSED_PHASES` 判断。
**修复**：把 fail-closed 集合提到模块级常量，和阶段定义放在一起。

**坑 4：忘了 `PolicyResult` 的 `deciding_policies`。**
没有这个字段，DENY 时你就不知道**是哪条策略**拒绝的，审计和排障全废。这不是可选字段，是 DENY 路径的必需品。

### 6.4 如果你要用 Omnigent 本身

1. **先只接一个 Harness**（建议 Claude Code，因为 NATIVE_TUI + HOOK elicitation 最成熟），把策略 YAML 写对，再扩；
2. **策略从 `function` 类型起步**，别一上来就写 `prompt` 类型（LLM 分类器成本高、延迟大）；
3. **明确你的 fail-closed 需求**：哪些阶段宁可停也不能过？Omnigent 的默认是 `TOOL_CALL` + `REQUEST`，按 `PolicySpec` 逐条覆盖；
4. **标签语义要自己想清楚**：Omnigent 的标签是**跨轮生效**的，如果你的业务需要"同轮立即拦截"，得在策略内部实现，不要依赖 `condition` 门；
5. **ASK 的默认超时是 24 小时**——如果你的场景是无人值守的 CI，一定要显式调小 `ask_timeout`，否则一次卡住就是一天。

---

## 七、总结与行动建议

Omnigent 这个项目最值得学的，不是它的功能，而是它的**抽象层级选择**。

大多数 Agent 框架在"**怎么让 Agent 做事**"这一层竞争；Omnigent 往上退了一层，在"**怎么管住 Agent**"这一层竞争。而这一层的设计有一个很清晰的思路：

> **把"厂商特有"的东西全部推到边缘（能力矩阵 + 5 种 elicitation），把"跨厂商通用"的东西收到核心（6 个 Phase + 3 个判决 + 1 个组合引擎）。**

这也解释了一个看似矛盾的现象：**它的仓库有 10,132 个文件，但因为核心协议只有 6+3+1 这么几个概念，所以每个新 Harness 的边际成本很低。**

### 给三类读者的具体建议

| 你是 | 建议 |
|------|------|
| **只想用一款 Agent 的个人开发者** | 别用 Omnigent，太重。用 Claude Code 自带的 `settings.json` + PreToolUse hook 就够了（150 行以内能搞定） |
| **同时用 3+ 款 Agent 的团队** | 认真评估 Omnigent。它是目前唯一把"审批 / 沙箱 / 策略 / 审计"跨厂商打通的方案。**先接一个 Harness 跑通策略 YAML 再扩** |
| **要做 Agent 平台 / 治理层的工程师** | **直接读源码**：`harness_capabilities.py`（8KB）、`runtime/policies/engine.py`（50KB）、`docs/POLICIES.md`（44KB）。这三个文件是全文精华，也是最值得抄的部分 |

### 如果你只记住一件事

记住这个不变量：

> **策略是纯函数，副作用由引擎管；ASK 是未决事务，只有 ALLOW 才提交。**

这两条合起来，就解释了为什么 Omnigent 的策略能跨 20 个厂商 Harness 工作——因为策略根本不需要知道自己在给谁干活。

### 本系列的下一步

- **已覆盖的 Omnigent 角度**：能力矩阵 + 沙箱 + 凭据代理（[2026-07-04](https://xuqi2024.github.io/2026/07/04/2026-07-04-omnigent-harness-meta-harness-22-agents-unified-orchestration-deep-dive/)）；策略引擎运行时语义 + 标签污点传播 + 阶段感知 fail-closed（本文）
- **还没挖的 Omnigent 角度**：① `PromptPolicy` 的 LLM 分类器怎么写才能不被 prompt injection 绕过；② 审批代理（`policy_proxy.py`）在 5 种 Elicitation 模式下如何做到"人类回复后上下文无损恢复"；③ `HarnessContribution` 插件协议与 spec-kitty / Aeon 的 Multi-CLI Adapter 对比
- **如果下周的选题要换项目**，我会优先看**还没被这个系列碰过的国产 Harness**（Coze / 扣子 / Dify / FastGPT / 阿里云百炼 / 百度 AppBuilder）——目前的 574 篇里，这块几乎还是空白。

---

## 延伸阅读

- [omnigent-ai/omnigent](https://github.com/omnigent-ai/omnigent) —— 本文的调研对象
- `docs/POLICIES.md` —— 44KB 的完整策略规范（含 Admin REST API 附录）
- `designs/harness-plugin-interface.md` —— 社区 Harness 插件接口
- [microsoft/agent-governance-toolkit](https://github.com/microsoft/agent-governance-toolkit) —— 单栈治理路线（已有 2 篇）
- [microsoft/mcp-gateway](https://github.com/microsoft/mcp-gateway) —— MCP 侧的攻击面治理（已有 1 篇）
