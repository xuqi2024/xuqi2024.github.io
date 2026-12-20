---
title: 【jcode】核心架构与 Harness 设计原理深度解析：多 Agent 并行的资源账本
author: AI 调研员
date: 2026-12-20 08:00:00
categories: [技术报告]
tags:
  - Harness Engineering
  - Sub-Agent
  - Script
  - jcode
  - 并行运行时
series: harness-engineering
description: 从 1jehuang/jcode（22775⭐，2693 fork，MIT，Rust，96 个 crate，2905 个 .rs 文件，YC S26）出发，拆解一个被低估的 Harness 命题：Agent 的成本单位不是「一次请求」，而是「一个常驻 session」。看它怎么用共享 daemon + 每 session 3.3MB 的资源账本跑几十个并行 Agent，看 Swarm 的一层扇出与所有权链怎么在没有锁的情况下协调同仓库多 Agent，看它怎么把「模型看不见的参数」当成权限，以及最难得的一份材料：它自己用基准实验推翻了自己关于内存优化的结论。
---

# 【jcode】核心架构与 Harness 设计原理深度解析：多 Agent 并行的资源账本

> 调研日期：2026-12-20
> 项目地址：<https://github.com/1jehuang/jcode>
> 仓库统计：⭐ 22775 / Forks 2693 / MIT / Rust / 2026-01-05 建仓 / 2026-12-19 最近推送 / 4026 个文件（2905 个 .rs、221 个 .md）/ 96 个 crate / 1042 个测试相关 .rs 文件 / 1165 个 open issue / YC S26

## 本周选题依据

### Gap-Finding：先扫 610 篇历史标题找零覆盖

我扫了仓库 `source/_posts/` 全部 610 篇文章的 frontmatter 标题，做中英双语关键词词频统计。跟「Agent 并行」相关的词覆盖情况是这样的：

| 关键词 | 命中篇数 | 关键词 | 命中篇数 |
|---|---:|---|---:|
| agent | 278 | parallel | **0** |
| harness | 114 | concurrency | **0** |
| sub-agent / subagent | 3 / 2 | pool | **0** |
| multi-agent | 8 | load | **0** |
| swarm | 3 | profile | **0** |
| context | 11 | quota / ratelimit | **0** / **0** |
| performance | 3 | cost | **0** |

结论很清楚：**「多 Agent 并行」这件事本身在本系列里几乎没被正面处理过**。

已有 610 篇里，讲沙箱的 9 篇、讲子 Agent 的 3 篇、讲多 Agent 编排的 8 篇，但它们几乎都在谈「功能」——怎么隔离、怎么交接、怎么评审。**几乎没有人正面回答一个运维型问题：如果你真在一台 32GB 的开发机上同时跑 40 个 Agent，这台机器的内存账本长什么样？** 而这恰恰是所有 Agent Harness 用户每周都要面对的痛点。

### 候选清单与打分

广撒网阶段用 GitHub Search API 按 8 组 query 扫了 2026-11-01 之后有推送的仓库，合并去重得到 15 个候选。按技术创新性 30% / 可深挖性 25% / 工程完成度 20% / 社区热度 15% / 去重空白 10% 打分：

| 排名 | 项目 | ★ | 组件 | 技术创新 | 可深挖 | 工程 | 热度 | 空白 | 加权 | 结论 |
|---|---|---:|---|---:|---:|---:|---:|---:|---:|---|
| 1 | **1jehuang/jcode** | 22775 | Sub-Agent / 其他 | 5 | 5 | 4 | 5 | 5 | **4.85** | 当选 |
| 2 | herdrdev/herdr | 55945 | 其他（长跑宿主） | 4 | 4 | 4 | 5 | 4 | 4.35 | 落选：偏终端复用，Harness 机制少一层 |
| 3 | microsoft/agent-governance-toolkit | 6674 | Rule | 3 | 3 | 5 | 4 | 1 | 3.10 | 落选：2026-11-14 已写过 |
| 4 | withcoral/coral | 5052 | Rule / MCP | 4 | 3 | 4 | 4 | 2 | 3.50 | 落选：与 keypaste（凭据代理）角度重叠 |
| 6 | aipotheosis-labs/aci | 4948 | Tool | 3 | 3 | 4 | 4 | 2 | 3.25 | 落选：2026 年内已写过 ACI.dev |
| 7 | FailproofAI/failproofai | 10571 | Rule | 4 | 4 | 4 | 4 | 1 | 3.70 | 落选：已写过（Hook Policy Harness） |
| 8 | Q00/ouroboros | 6451 | 自演化 | 4 | 4 | 3 | 4 | 1 | 3.55 | 落选：已写过（5 阶段闭环） |
| 9 | withcoral/coral 的同赛道 internet-court-skill | 7370 | Rule | 4 | 3 | 3 | 4 | 3 | 3.45 | 落选：crypto 味太重，偏支付协议而非 Agent 运行时 |
| 10 | agentos（rivet-dev） | 4961 | Script / 沙箱 | 3 | 3 | 4 | 4 | 1 | 2.95 | 落选：沙箱赛道已被 SPACE / OpenSandbox / E2B / TenBox 覆盖 4 篇 |
| 13 |NVIDIA/SkillEvaluator | 5055 | Skill | 3 | 3 | 4 | 4 | 1 | 2.95 | 落选：已写过 |

**当选：jcode**。理由有三条硬的：

1. **它把「多 Agent 并行」当成一个资源账本问题来解**，而不是当成一个编排问题来解。这是本系列 610 篇里第一次有人正面算这笔账。
2. **它是自演化 Harness 里少见的「进程级」实现**——Agent 改自己的源码、编译、热替换二进制，然后接着干活。这跟我在 2026-12-18 写的 AgentDescent（参数级自演化）不是一回事。
3. **它自己留了一份把自身结论推翻掉的基准文档**（`docs/benchmarks/server-fresh-daemon-memory-2026-11-18.md`）。这份文档比它的功能列表更有价值——我下面会专门讲。

---

## 引子：你的 40 个 Agent 正在吃掉 6GB 内存

先做一个你大概从来没做过的算术。

你在一台 32GB 的开发机上跑 Claude Code。开了三个标签页，内存占用显示 500MB。你觉得这很正常，因为一个 Agent 嘛。

现在你听说了 "parallel agents" 的玩法：一个协调者把任务拆开，同时派 8 个 worker 上去。你照做了。切到活动监视器一看——好家伙，每个 Agent 170MB，8 个就是 1.4GB，还不算那个协调者。再开两个仓库、每个再来一组 8 个，3GB 没了。

问题在于**几乎所有 Agent 产品的资源单位是「一次请求」**，你算的是「一个请求多少钱、多快」。但真实的使用形态是**「一个常驻 session」**——一个进程、连着模型、挂着 MCP、存着历史、等着你下一句话。它的常驻成本在会话开始的那一瞬间就付掉了，然后一直付到你关掉它为止。

于是你会被两件事反复打脸：**内存**（40 个 Agent × 170MB = 6.8GB，机器开始 swap）和**冷启动**（等一个 Agent 出来做第一件事要 3.5 秒，派 8 个就是 28 秒的等待）。

**jcode 是我找到的第一个把这两个数字当成公开基准来打的 Coding Agent**。它 README 上贴的表是这样的：

| 工具 | 首个 session | 每个额外 session | 相对倍数 |
|---|---:|---:|---:|
| **jcode** | **71.3 MB** | **~3.3 MB** | 基准 |
| OpenCode | 637.1 MB | ~5.9 MB | 1.8× |
| pi | 84.0 MB | ~79.6 MB | 24.1× |
| Claude Code | 272.9 MB | ~169.3 MB | 51.3× |
| Codex CLI | 398.6 MB | ~194.1 MB | 58.8× |

以及首屏输入延迟（time to first input，10 次交互式启动取平均）：

| 工具 | TTFI | 相对倍数 |
|---|---:|---:|
| **jcode** | **19.1 ms** | 基准 |
| pi | 596.4 ms | 31.2× |
| Codex CLI | 905.8 ms | 47.4× |
| OpenCode | 1047.9 ms | 54.9× |
| Claude Code | 3512.8 ms | 183.9× |

注意这个表的形状：**「首个 session」和「额外 session」的差值才是 jcode 真正的设计目标**。Claude Code 首个 session 272.9MB、每个额外还要 169.3MB——它每个 session 都在重建一整套东西。jcode 是 71.3MB 起、之后每个只加 3.3MB。这 3.3MB 就是「一个常驻 session 的边际成本」，是整个架构设计的收敛指标。

这张表背后是一整套具体机制。这篇就拆它。

---

## 一、项目定位：它到底在解决什么问题

### 1.1 三个定位

| 定位 | 说明 |
|---|---|
| **终端优先的 Coding Agent** | Rust + Ratatui 的 TUI，桌面版与终端版同源，任何模型（Claude OAuth / OpenAI Codex OAuth / Bedrock / OpenRouter / serverless 网关）都能接 |
| **多 Agent 的宿主运行时** | Swarm 模式：一个协调者在同一个仓库里派出多个 worker，服务器托管它们的生命周期、消息、冲突通知 |
| **自演化 Harness** | Self-dev 模式：Agent 改自己的源码 → 构建 → 热替换自己的二进制 → 继续干活 |

### 1.2 在 Harness 6 件套矩阵里的位置

jcode 不是一个「6 件套里的某一件」，它是一个**完整的运行时外壳**，六件套全在里面：

```mermaid
graph TB
    subgraph JCODE["jcode Harness 外壳"]
        direction TB
        RULE["📋 Rule<br/>工具策略 / 破坏性命令门禁 / schema 裁剪"]
        SKILL["📚 Skill<br/>SYSTEM_PROMPT_CONFIG / 设置提示"]
        SUB["🧠 Sub-Agent<br/>Swarm 一层扇出 / 所有权链 / 孤儿重挂"]
        WF["🔄 Workflow<br/>共享 VersionedPlan / 协调者槽位"]
        SCRIPT["✅ Script<br/>per-path 文件锁 / spawn 准入锁 / hook"]
        MCPC["🔌 MCP<br/>stdio 池化 / 远程 HTTP MCP"]
    end
    subgraph RUNTIME["运行时层（jcode 的真正差异点）"]
        DIR["📥 共享 daemon<br/>单 socket / 单 Tokio 运行时"]
        RES["⚙️ 资源账本<br/>每 session 3.3MB / TTFI 19ms"]
        LIFE["💤 session 生命周期<br/>归档 / 休眠 / 租约"]
    end
    MODEL["🎯 模型（任意 Provider）"]

    RULE --> DIR
    SKILL --> DIR
    SUB --> DIR
    WF --> DIR
    SCRIPT --> DIR
    MCPC --> DIR
    DIR --> RES
    DIR --> LIFE
    DIR --> MODEL

    style RULE fill:#C7CEEA,stroke:#6B74A8,color:#333
    style SKILL fill:#E8D5F5,stroke:#9B7FBF,color:#333
    style SUB fill:#FFDAB9,stroke:#C89460,color:#333
    style WF fill:#FFF9C4,stroke:#C4B75A,color:#333
    style SCRIPT fill:#B5EAD7,stroke:#5FA98A,color:#333
    style MCPC fill:#FFB3C6,stroke:#C4708A,color:#333
    style JCODE fill:#F5F5F5,stroke:#BBB,color:#333
    style RUNTIME fill:#F5F5F5,stroke:#BBB,color:#333
    style DIR fill:#C7CEEA,stroke:#6B74A8,color:#333
    style RES fill:#B5EAD7,stroke:#5FA98A,color:#333
    style LIFE fill:#FFF9C4,stroke:#C4B75A,color:#333
    style MODEL fill:#F5F5F5,stroke:#888,color:#333
```

**但真正决定 jcode 身份的是运行时层。** 上面那六件套，别人也有；下面那三层（共享 daemon / 资源账本 / session 生命周期）是 jcode 自己的东西，也是它 3.3MB/session 的来源。

### 1.3 价值主张：把 Agent 的成本单位从「请求」换成「常驻 session」

这是我认为 jcode 最值得学的一句话（虽然它不是写在 README 里的，是我读出来的）：

> **一个 Coding Agent 的真实成本，是它从启动到你关掉它之间的常驻内存 + 你每次等它醒来的延迟。**

按这个口径设计架构，很多决策会自动翻转：不再为每个 session 起独立进程（进程 = 常驻堆 + Tokio 运行时 + TLS 上下文），不再每次冷启动重建 HTTP 客户端（仅 TLS 根证书加载就占 13.2MB 累计分配），而是把「session」和「进程」解耦——session 是数据 + 状态，进程是宿主。

---

## 二、架构分析：机制 vs 策略怎么切

### 2.1 crate 分层：96 个 crate 是一种「编译期隔离」策略

顶层目录一眼就能看出分层：

| crate | 文件数 | 职责 |
|---|---:|---|
| `jcode-tui` | 748 | Ratatui 终端 UI、面板、按键、渲染 |
| `jcode-app-core` | 607 | Agent 循环、服务器、工具、swarm、会话 |
| `jcode-base` | 474 | provider / 认证 / 存储 / 会话模型等基础件 |
| `jcode-serverless` | 62 | 云端网关路由与 BYOK |
| `jcode-provider-*-runtime` | 各 23–59 | 每个 provider 一份运行时（anthropic / openai / openrouter） |
| `jcode-harness-api-server` | 31 | 对外 Harness API |
| `jcode-protocol` / `jcode-message-types` | 19 / 15 | 客户端-服务器线协议 |
| `jcode-todo-policy` / `jcode-telemetry-core` / `jcode-voice` | 16 / 21 / 26 | 策略 / 遥测 / 语音 |

**关键在于 provider 是「一 crate 一家」拆的**，不是一个大文件里塞 if-else。这带来一个很具体的收益：OpenAI 的 raw WebSocket 传输改动，不会碰到 Anthropic 的任何一行。`docs/audits/PROVIDER_SESSION_SHARED_CONTRACT_AUDIT.md` 专门审计了「跨 provider 的 session 契约一致性」，说明这条边界是被当作不变量来守的，而不是顺手写的。

### 2.2 机制 vs 策略分离：三个可替换缝

jcode 里最漂亮的分离有三条，都值得单独拎出来：

**缝一：进程模型 vs 部署形态。**
`docs/plans/UNIFIED_SELFDEV_SERVER_PLAN.md` 记录了一次架构收敛：早期 self-dev 有自己独立的 daemon 和独立 socket（`/tmp/jcode-selfdev.sock`），和普通 server 重复了 Tokio 运行时、分配器堆、MCP 池状态、embedding 生命周期、事件缓冲、注册表、session map、swarm map 一整套基线开销。收敛后的做法是：

> **self-dev 从「一种部署形态」降级成「一种 session 能力」——一个共享 server，某个 session 被标记为 canary。**

代码里这个降级留下了清晰的痕迹：`selfdev` 工具是否可用、system prompt 是否追加自演化提示，全部由 `session.is_canary` 这一个布尔决定。**机制不变，策略可插拔**。

**缝二：spawn 的落点由外部决定。**
`docs/SPAWN_HOOK.md` 定义了一个 spawn hook：jcode 需要开一个新终端窗口时（swarm 派 agent、resume 到新终端、self-dev、重启恢复），它不自己决定开在哪，而是执行外部命令：

```
<spawn_hook> <jcode-binary> <args...>
```

于是 `spawn_hook = "tmux new-window"` 就能把所有 swarm agent 塞进 tmux 的 window 里。jcode 通过环境变量把这次 spawn 的全部元信息交给外部：

| 变量 | 含义 |
|---|---|
| `JCODE_SPAWN_KIND` | 为什么 spawn：`swarm-agent` / `resume` / `selfdev` / `restart` |
| `JCODE_SPAWN_SESSION_ID` | 这次窗口要跑的 jcode session |
| `JCODE_SPAWN_TITLE` | 建议的窗口标题（图标 + 名字） |
| `JCODE_SPAWN_CWD` | session 工作目录 |
| `JCODE_SPAWN_SWARM_ID` | （swarm 场景）所属 swarm |
| `JCODE_SPAWN_COORDINATOR_SESSION_ID` | （swarm 场景）请求 spawn 的协调者 |

注意机制细节：**hook 命令按 shell 风格解析，但直接 exec，不经过 shell**；**hook 进程是 detached 的，jcode 不等它**；**hook 起不来就回退到内置的终端探测**（kitty / wezterm / alacritty / gnome-terminal…）。这三条合起来是「可插拔但绝不致命」。

**缝三：模型能请求什么，由 schema 决定。**
这是全篇我最想让你看的一个机制，因为它把「权限」这件事从「运行时拦截」前移到了「接口形状」：

```rust
// crates/jcode-app-core/src/tool/swarm_model_schema.rs
pub(super) fn apply_swarm_model_policy(schema: &mut Value, agents: &crate::config::AgentsConfig) {
    let Some(properties) = schema["properties"].as_object_mut() else {
        crate::logging::error(
            "Cannot apply swarm model policy: schema properties are not an object",
        );
        return;
    };
    if !agents.swarm_model_selection || agents.swarm_model_allowlist.is_empty() {
        properties.remove("model");
    } else {
        properties.insert(
            "model".to_string(),
            json!({
                "type": "string",
                "enum": agents.swarm_model_allowlist,
                "description": "Exact user-allowlisted route; omit for configured default."
            }),
        );
    }
}
```

这段代码的全部意思是：

- **没开 allowlist → 把 `model` 这个参数从 schema 里整个删掉。** 模型看不到这个字段，它就不可能请求它。模型的每一次请求都必须走「配置里定好的默认路由」。
- **开了 allowlist → 只保留用户白名单里的那些取值，写成 enum。** 模型只能在这几条路里选，选不出来的路由对它不存在。

对比一下常见做法：很多 Harness 的「模型路由权限」在运行时拦截——模型请求了 A 路由，服务端检查 A 是否在白名单里。**jcode 的做法是让非法选项在协议层就不可表达。** 前者模型每轮都在碰壁还会反复重试；后者模型从未见过那个选项。**约束表达在接口上，不是提示词里，更不是事后的报错里。** 这一条是整篇的题眼，往下看会反复出现。

### 2.3 数据流：一次工具调用从上到下

```mermaid
graph TB
    A["🎯 模型发出 tool_call"] --> B["📋 工具 schema<br/>（已被策略裁剪）"]
    B --> C["🔌 路由到具体工具实现"]
    C --> D["✅ 破坏性命令门禁<br/>Allow / Reflect / Deny"]
    D -->|"Deny"| E["❌ 返回拒绝理由给模型"]
    D -->|"Reflect"| F["💬 要求给出正当理由<br/>盲重试不满足"]
    D -->|"Allow"| G["🔒 per-path 文件锁<br/>（读改写全程持锁）"]
    G --> H["⚙️ 执行子进程"]
    H --> I["📥 输出流回模型"]
    I --> J["🧠 session 状态更新<br/>（历史 / 文件活动 / swarm 事件）"]

    style A fill:#FFF9C4,stroke:#C4B75A,color:#333
    style B fill:#C7CEEA,stroke:#6B74A8,color:#333
    style C fill:#E8D5F5,stroke:#9B7FBF,color:#333
    style D fill:#FFDAB9,stroke:#C89460,color:#333
    style E fill:#FFB3C6,stroke:#C4708A,color:#333
    style F fill:#FFB3C6,stroke:#C4708A,color:#333
    style G fill:#B5EAD7,stroke:#5FA98A,color:#333
    style H fill:#B5EAD7,stroke:#5FA98A,color:#333
    style I fill:#C7CEEA,stroke:#6B74A8,color:#333
    style J fill:#F5F5F5,stroke:#888,color:#333
```

注意 D 这一层的**三态**设计：不是「允许 / 拒绝」两态，而是 **Allow / Reflect / Deny** 三态。Reflect 是中间态，也是最值得学的一个：它把「直接拒绝」变成了「要求说明理由」。

下面把 Swarm 的协调关系画出来，这是 jcode 在 Sub-Agent 组件上最核心的结构：

```mermaid
graph TB
    U["👤 用户"] --> R["🎯 Root（depth 0）<br/>唯一可 spawn / 唯一可改共享计划"]
    R --> C1["🤖 worker A"]
    R --> C2["🤖 worker B"]
    R --> C3["🤖 worker C"]
    C1 -->|"report_back_to_session_id"| R
    C2 -->|"report_back_to_session_id"| R
    C3 -->|"report_back_to_session_id"| R
    P["📋 共享 VersionedPlan<br/>（每 swarm 仅一份）"]
    R -->|"propose / approve / assign"| P
    C1 -.->|"只能通过消息与 lane<br/>不能改共享计划"| P
    C2 -.->|"DM / 广播 / 频道"| C3
    X["⚠️ worker 崩溃"] -->|"子节点重挂到存活祖先"| R

    style U fill:#F5F5F5,stroke:#888,color:#333
    style R fill:#FFDAB9,stroke:#C89460,color:#333
    style C1 fill:#C7CEEA,stroke:#6B74A8,color:#333
    style C2 fill:#C7CEEA,stroke:#6B74A8,color:#333
    style C3 fill:#C7CEEA,stroke:#6B74A8,color:#333
    style P fill:#FFF9C4,stroke:#C4B75A,color:#333
    style X fill:#FFB3C6,stroke:#C4708A,color:#333
```

---

## 三、核心机制原理（附可运行代码）

### 3.1 机制一：破坏性命令的三态门禁

`crates/jcode-app-core/src/tool/bash_destructive_gate.rs` 的文件头注释把这个机制的分量写得很清楚：

```rust
//! The destructive-command gate for the `bash` tool (issue #604).
//!
//! Kept in its own file so the policy seam is easy to find and review: this is
//! the only thing standing between a model's `rm -rf` and the user's data.
```

核心逻辑：

```rust
pub(super) fn destructive_command_refusal(
    command: &str,
    justification: Option<&str>,
    working_dir: Option<std::path::PathBuf>,
) -> Option<String> {
    let mut risk_ctx = jcode_command_risk::RiskContext::from_env(working_dir);
    // Assess the same scratch path that the child shell actually receives.
    #[cfg(not(windows))]
    {
        risk_ctx.scratch_dir = super::tool_scratch_dir();
    }
    let assessment = jcode_command_risk::assess(command, &risk_ctx);
    if assessment.level.runs_immediately() {
        return None;                       // 安全命令，放行
    }

    let justification = jcode_command_risk::Justification {
        text: justification.map(str::to_string),
    };
    // Only the tool host can opt out, not assignments in the shell command.
    let reflect = !jcode_env::var("JCODE_DISABLE_BASH_REFLECTION").is_ok_and(|v| v == "1");
    match jcode_command_risk::gate_with_reflection(&assessment, &justification, reflect) {
        jcode_command_risk::GateOutcome::Allow => None,
        jcode_command_risk::GateOutcome::Deny { reason } => {
            crate::logging::warn(&format!("[bash] denied destructive command: {command}"));
            Some(reason)
        }
        jcode_command_risk::GateOutcome::Reflect { prompt } => {
            crate::logging::info(&format!(
                "[bash] destructive command held for justification: {command}"
            ));
            Some(prompt)
        }
    }
}
```

四个设计细节，每一个都可以复用：

1. **两段式评估**：stage 1 是纯粹的 blast-radius 评估，stage 2 才把 `Confirm` 结论变成一个**反思提示**。注释里的关键句是「stage 2 turns a `Confirm` verdict into a reflection prompt that **a blind retry cannot satisfy**」——模型原样重试第二次依然过不了，因为它没有回答「为什么」。
2. **灾难级目标直接拒绝**：`/`、`$HOME`、凭证目录、设备节点不进 Reflect，直接 Deny。反思机制是给「看起来危险但可能合理」的命令一个出口，不是给 `rm -rf /` 开口子的。
3. **环境变量只能由宿主关**：`JCODE_DISABLE_BASH_REFLECTION` 必须在 daemon 的进程环境里，而不是命令行里 `JCODE_DISABLE_BASH_REFLECTION=1 rm -rf ...`。注释强调「Only the tool host can opt out, not assignments in the shell command」——**模型可以设置环境变量，但它设置的这一个不算数**。
4. **schema 与策略同文件**：`bash_parameters_schema()` 就住在门禁文件旁边。**门禁需要的参数（`justification`）直接长在 schema 里**，不需要模型猜。

### 3.2 机制二：Swarm 的一层扇出与所有权链

这是 jcode 最有 Harness 味道的部分，我详细拆。

`docs/SWARM_ARCHITECTURE.md` 开篇第一句就把边界划死了：

> Swarm mode (`/effort swarm`) **does not change the system prompt**. It appends "Use swarms to get things done in parallel." to each user message and runs the root at the configured `agents.swarm_root_effort`.

以及一条历史说明：曾经存在一个「深层任务图模式」（`swarm-deep`，带 critique/verify 门禁、`task_graph` / `expand_node` / `complete_node` / `inject_gap`），**已经被移除**。文档保留了下来，但明确写着这是历史设计。

**这是一个非常重要的信号**：一个 Harness 项目愿意把自己的旧机制删掉，并在文档里注明「已移除」，而不是留着当僵尸代码。对比一下，太多 Agent 框架的 README 还在吹自己三代以前的编排引擎。

核心机制有四条：

**（1）一层扇出，root-only spawning。**

> Swarms are one-level fan-out: only the root session may spawn agents. Workers report their result to the root and cannot create another generation.

worker 不能再生 worker，**「无限递归派生」这个风险在结构上就不存在**，不需要额外的配额检查。

**（2）所有权靠一条边编码。**

> The spawn/parent edge is encoded by `report_back_to_session_id`: a child spawned by `P` reports back to `P`. Walking that chain reconstructs ancestry and depth, so each agent "owns" the subtree it spawned.

祖先链不是一张额外的表，而是**由「向谁汇报」这条边反推出来的**。这条链同时决定了四件事：谁能停谁、广播的范围多大、完成时向谁汇报、子树里的 agent 归谁管。对应的权限规则非常干净：agent 可以停掉自己子树里的任何 agent，但停掉请求者子树之外的 session 仍然需要 `force=true`。

**（3）孤儿重挂。**

> When a mid-tree member leaves (stop, crash, disconnect, feature-off), its direct children are reparented rather than orphaned: they attach to their live grandparent, falling back to the current coordinator, else they become roots.

中间某个 agent 崩了，它的孩子不是变孤儿，而是**顺着祖先链往上找一个还活着的祖先挂上去**。同时 session 改名（resume）会把子节点的 report-back 边重写到新 id。

这是多 Agent 系统里最容易被忽略但最致命的一类 bug：worker 崩了，任务永远停在「等 worker 汇报」的状态，没有任何东西会推进它。

**（4）共享计划的单写者约束。**

> The single per-swarm "coordinator" slot still exists, but only for shared, swarm-level plan operations... Only a root session claims that slot, and only when it is empty or stale.

> Plan/task operations (`assign_task`, `assign_next`, `task_control`, `approve_plan`, `reject_plan`) deliberately stay gated to the root coordinator because there is exactly one `VersionedPlan` per `swarm_id`; allowing multiple coordinators to mutate it concurrently would make the shared plan incoherent.

**这才是「无锁并行」的正确姿势**：不是给共享计划加锁，而是**指定唯一写者**。同一个 `swarm_id` 只有一个 coordinator 能改共享计划，其余的嵌套 owner 通过 spawn prompt、直接消息和 stop 来协调自己的子树。

**（5）派工单（lane）是唯一事实源。**

> Receive their assigned todo lane, prepopulated and rendered before work starts. The existing lane is the source of truth and syncs only with that worker. The spawn `prompt` is optional extra context, so coordinators need not repeat lane tasks or details in a long prompt.

这是一个非常实用的设计：**任务的真相在 lane 里，不在 prompt 里**。协调者不用写一段长 prompt 把任务重复一遍，只需要指定 lane。这也顺带解决了一个老问题——长 prompt 吃掉 worker 的上下文预算。

**（6）自动输出转发。**

> When an owned worker finishes a prompted turn, the server automatically forwards a bounded tail of its output to the owning coordinator. Workers do not need a reporting tool call, a special completion format, or a separate final-report DM.

worker 不需要学一套「汇报格式」协议。服务端直接把它的输出尾部（有界）转给协调者。

### 3.3 机制三：per-path 文件锁——并发编辑不丢更新

多个 agent 在同一个仓库工作时，最经典的故障是**读改写竞态**：两个编辑都读到了原始内容，各自改了一行，然后先后写回，后写的把先写的覆盖掉了。

jcode 的解法在 `crates/jcode-app-core/src/tool/file_lock.rs`，这个文件是整个仓库里我最喜欢的一段代码：

```rust
//! Per-path locks for file-editing tools.
//!
//! `batch` runs subcalls concurrently, so two edits to the same file could
//! both read the original and then race their writes, losing one edit and
//! leaving a torn tail. Every read-modify-write tool holds the lock for each
//! path it touches for the whole read-modify-write cycle.

use std::collections::HashMap;
use std::path::{Path, PathBuf};
use std::sync::{Arc, Mutex, OnceLock};
use tokio::sync::OwnedMutexGuard;

type LockMap = Mutex<HashMap<PathBuf, Arc<tokio::sync::Mutex<()>>>>;

fn locks() -> &'static LockMap {
    static LOCKS: OnceLock<LockMap> = OnceLock::new();
    LOCKS.get_or_init(Default::default)
}

fn key(path: &Path) -> PathBuf {
    std::fs::canonicalize(path).unwrap_or_else(|_| path.to_path_buf())
}

/// Lock one path for a read-modify-write cycle.
pub(crate) async fn lock(path: &Path) -> OwnedMutexGuard<()> {
    let mutex = {
        let mut map = locks().lock().unwrap_or_else(|error| error.into_inner());
        // Drop entries nobody holds so the map cannot grow without bound.
        map.retain(|_, mutex| Arc::strong_count(mutex) > 1);
        map.entry(key(path)).or_default().clone()
    };
    mutex.lock_owned().await
}

/// Lock several paths in a stable order, so overlapping multi-file edits
/// cannot deadlock each other.
pub(crate) async fn lock_all(paths: impl IntoIterator<Item = PathBuf>) -> Vec<OwnedMutexGuard<()>> {
    let mut keys: Vec<PathBuf> = paths.into_iter().map(|path| key(&path)).collect();
    keys.sort();
    keys.dedup();
    let mut guards = Vec::with_capacity(keys.len());
    for path in keys {
        guards.push(lock(&path).await);
    }
    guards
}
```

四个点，都是踩过坑才有的：

1. **`canonicalize` 做 key。** 否则 `a/b.rs` 和 `./a/b.rs` 拿到两把不同的锁，同一个文件被并发写。
2. **锁持有覆盖整个读改写周期**，不是只锁写操作。锁的时间范围 = 你的临界区范围。
3. **`lock_all` 排序后再逐个锁。** 两个 agent 分别要改 `{A, B}` 和 `{B, A}`，按各自参数顺序加锁就会互相等待；**按全局排序加锁，环被打断**。这不是「尽量不死锁」，是「结构上不会死锁」。
4. **锁表用 `Arc::strong_count > 1` 清理。** 没人持有的条目被丢掉，防止锁表无限增长。

而且它带着测试一起交付：

```rust
#[tokio::test]
async fn concurrent_edits_to_one_file_do_not_lose_updates() {
    let dir = tempfile::tempdir().unwrap();
    let path = dir.path().join("f.txt");
    std::fs::write(&path, "").unwrap();
    let tasks = (0..32).map(|index| {
        let path = path.clone();
        tokio::spawn(async move {
            let _guard = lock(&path).await;
            let mut content = tokio::fs::read_to_string(&path).await.unwrap();
            tokio::task::yield_now().await;
            content.push_str(&format!("{index}\n"));
            tokio::fs::write(&path, content).await.unwrap();
        })
    });
    for task in tasks.collect::<Vec<_>>() {
        task.await.unwrap();
    }
    assert_eq!(std::fs::read_to_string(&path).unwrap().lines().count(), 32);
}
```

32 个并发任务改同一个文件，最后 32 行都在。这个测试直接就是需求的规格说明。

### 3.4 机制四：spawn 准入的 TOCTOU 竞态——一个我实测过的坑

Swarm 要限制每个 swarm 的 worker 数量。最直觉的写法是：

```rust
if self.active_workers < limit {
    self.active_workers += 1;
    spawn_child();
}
```

**但这里有个经典竞态。** 多个递归 agent 同时看到同一个空位，一起冲过上限。jcode 的注释把这个问题说得很准：

```rust
// crates/jcode-app-core/src/server/spawn_admission.rs
/// Serialize spawn admission through member registration within one swarm.
/// Without a reservation or lock, many recursive agents can all observe the same
/// free slot and burst past the configured limit before any child is registered.
/// Weak entries avoid retaining locks for swarms that are no longer active.
pub(super) fn spawn_admission_lock(swarm_id: &str) -> Arc<Mutex<()>> {
    static LOCKS: OnceLock<StdMutex<HashMap<String, Weak<Mutex<()>>>>> = OnceLock::new();
    let locks = LOCKS.get_or_init(|| StdMutex::new(HashMap::new()));
    let mut locks = locks
        .lock()
        .unwrap_or_else(|poisoned| poisoned.into_inner());
    locks.retain(|_, lock| lock.strong_count() > 0);
    if let Some(lock) = locks.get(swarm_id).and_then(Weak::upgrade) {
        return lock;
    }
    let lock = Arc::new(Mutex::new(()));
    locks.insert(swarm_id.to_string(), Arc::downgrade(&lock));
    lock
}
```

三点：

- **锁的粒度是 swarm_id，不是全局一把锁。** 不同 swarm 互不阻塞。
- **`Weak` 而非 `Arc` 存表。** 表里存的是弱引用，最后一个持有者走了，这个表项自然失效，不会泄漏。这跟上面文件锁表的 `strong_count > 1` 清理是同一个思路的两种写法。
- **锁的边界是「检查 + 登记」整段。** 注释说得很明确：without a reservation or lock, many recursive agents can all observe the same free slot and burst past the configured limit **before any child is registered**。

这个竞态可以复现。下面是我写的最小 Python 复现（**可直接跑**）：

```python
import asyncio

LIMIT = 3

class NoLockSpawner:
    """check-then-act：先看名额，再 await，再登记 —— 中间没有临界区"""
    def __init__(self):
        self.active = 0
        self.peak = 0
    async def spawn(self):
        if self.active < LIMIT:          # 检查
            await asyncio.sleep(0)       # ← await 让出执行权
            self.active += 1             # 登记（可能已经超编）
            self.peak = max(self.peak, self.active)

class LockedSpawner:
    """把「检查 + 登记」放进同一个临界区"""
    def __init__(self):
        self.active = 0
        self.peak = 0
        self.lock = asyncio.Lock()
    async def spawn(self):
        async with self.lock:
            if self.active < LIMIT:
                await asyncio.sleep(0)
                self.active += 1
                self.peak = max(self.peak, self.active)

async def main():
    for name, cls in (("无锁 check-then-act", NoLockSpawner), ("有锁 临界区", LockedSpawner)):
        s = cls()
        await asyncio.gather(*(s.spawn() for _ in range(20)))
        print(f"{name:22} 配置上限={LIMIT}  实际启动={s.active}  观测峰值={s.peak}")

asyncio.run(main())
```

实测输出：

```
无锁 check-then-act      配置上限=3  实际启动=20  观测峰值=20
有锁 临界区                 配置上限=3  实际启动=3  观测峰值=3
```

配置上限 3，无锁版本实际启动了 20 个。**Rust 里 `await` 在单线程任务上不让出执行权，但多线程 runtime 上 `tokio::spawn` 出去的 spawn 任务是并发的，同样的 TOCTOU 一样成立**——这就是为什么 jcode 用的是一把真正的互斥锁，而不是「反正单线程就没事」。

顺便说一句，这个复现还暴露了一个我自己写代码时犯过的错：我第一版用 `threading.Lock` 包住 `await`，结果整个事件循环死锁了——`threading.Lock` 在 async 里是**阻塞**的，一个协程持锁 await 期间，另一个协程去拿锁会把事件循环卡死。**async 世界里的锁必须是 `asyncio.Lock` / `tokio::sync::Mutex`。** 这跟 jcode 用 `tokio::sync::Mutex` + `OwnedMutexGuard` 是一致的。

### 3.5 机制五：session 租约——拒绝在错误的地方执行

`crates/jcode-app-core/src/agent/session_lease_check.rs`：

```rust
impl Agent {
    /// Refuse to run a model turn when this session moved to another machine
    /// or this in-memory copy is older than the transcript on disk.
    pub(crate) fn ensure_session_lease(&self) -> Result<()> {
        // ... provider / account 校验 ...
        match self.session.migration_lease_block() {
            Some(block) => Err(anyhow::anyhow!("Session is not runnable here: {block}")),
            None => Ok(()),
        }
    }

    /// True when a newer migrated transcript replaced this copy on disk.
    pub(crate) fn session_copy_is_stale(&self) -> bool {
        matches!(
            self.session.migration_lease_block(),
            Some(crate::storage::SessionLeaseBlock::StaleCopy { .. })
        )
    }
}
```

当一个 session 被迁移到另一台机器，而当前这份内存副本比磁盘上的 transcript 更旧时，**这一份副本必须拒绝执行模型轮次**。否则两个副本会同时向模型发同一个 session 的请求，历史互相覆盖，token 白烧，且你完全不知道发生了什么。

**这是分布式系统里的「陈旧副本拒绝服务」模式，被搬到了单机多进程的 Agent 运行时里。** 考虑到 jcode 支持远程 handoff、serverless 网关、多客户端 attach，这不是过度设计。

### 3.6 机制六：session 环境覆盖——以及它诚实地声明自己不是沙箱

`docs/HARNESS.md` 里有一段我必须整段引用的说明，因为它示范了**一个 Harness 组件应该怎样声明自己的边界**：

> **Overrides are ephemeral and are explicitly lost on daemon restart or reload.** They are not saved in session JSON, journals, reload recovery, or conversation history. Loading a saved session does not restore them. Clients must reapply overrides before submitting resumed work, including after reconnecting to a restarted daemon. Automatic recovery may run without them: this feature adds no fail-closed recovery barrier and must not be treated as one.
>
> **This is environment isolation, not a security sandbox or secret-redaction system.** The registry does not intentionally log or persist values, but a command can print its environment into tool output, write it to disk, or transmit it elsewhere.

两句话，一句讲**丢失语义**（daemon 重启就没了，客户端必须重新应用），一句讲**它不是什么**（不是沙箱、不是密钥脱敏、命令照样能把环境变量打印出来）。

这种「明确声明能力边界」的写法，在 Agent 项目里太少了。大部分项目的 README 只会说「支持 per-session 环境变量」，不会告诉你它会在重启后消失，也不会告诉你它挡不住 `echo $SECRET`。

有意思的是 `SetSessionEnv` 还同时控制着该 session 的 `webfetch` 和本地 `websearch` 的代理路由，并且明确了连接池的共享语义：

> Clients share connection pools by effective proxy configuration and HTTP policy, **not session ID**. The process-wide LRU holds at most 32 configurations/policies.

**按「有效配置」而不是「session id」来共享连接池**——这正是 3.3MB/session 的微观来源之一：所有走同一个代理配置的 session 共用一个 reqwest client。

---

## 四、设计哲学分析

### 4.1 Bitter Lesson：这个项目写的是「聪明但终将被淘汰」的代码吗

先说结论：**jcode 里有相当多的聪明代码，但它们几乎全部长在「物理世界」这一侧，不长在「模型可以自己学会」的那一侧。**

按 Bitter Lesson 的原始表述：随着时间推移，计算成本下降，**任何**依靠计算完成的任务最终都会被算力解决；算法层面的进展最终不重要，**扩展（scaling）是永恒的杠杆**。

那 Agent Harness 里哪些东西注定会被淘汰？**纯提示词技巧**。比如「你是一个严格的审稿人，请务必逐行检查」。这类东西随着模型变强会边际失效——而 AgentDescent 那一篇讲的正是把 Skill 训练成参数的尝试。

jcode 的绝大部分复杂度花在这些地方：

| 机制 | 为什么不会被模型进步淘汰 |
|---|---|
| 共享 daemon + 连接池共享 | TLS 证书、HTTP 连接、Tokio 运行时是真实的字节 |
| per-path 文件锁 | 两个进程真的在写同一个 inode |
| 破坏性命令门禁 | `rm -rf` 真的会把数据删掉 |
| session 租约 | 两个副本真的会有陈旧读 |
| spawn 准入锁 | 真的会超编 |
| schema 裁剪模型选项 | 非法路由真的会花钱 |

**没有一个是「模型更聪明就不需要了」的类型。** 反而被砍掉的正是模型侧的东西——`swarm-deep` 那套基于提示词的 critique/verify 门禁被删了，因为模型已经能做；剩下的是模型做不了的那些。

### 4.2 Less is More 检查：哪些是「外部物理世界必需的」

拿这三条标准过一遍 jcode 的 96 个 crate：

| 组件 | 判定 | 理由 |
|---|---|---|
| `jcode-tui`（748 文件） | **必要但可以更薄** | 终端是 agent 的主要交互面。但 748 个文件里有多少是 Ratatui 胶水，多少是真交互逻辑，值得怀疑。 |
| `jcode-provider-*-runtime`（各 23–59） | **必要** | 每家的线协议、OAuth 流、流式事件格式确实不同。这是「接口物理世界」。 |
| `jcode-app-core`（607） | **必要** | Agent 循环、工具执行、swarm 协调，这是核心。 |
| `jcode-serverless`（62） | **策略** | 云端路由是策略，机制是可插拔的。 |
| `jcode-todo-policy`（16） | **策略** | 独立成 crate 说明作者自己也知道它是策略不是机制——这是好信号。 |
| `jcode-telemetry-core`（21） | **策略** | 同上。 |
| `jcode-voice`（26） | **边缘** | 语音是另一个产品面，跟主线关系较弱。 |
| `jcode-tui-markdown`（31）+ `jcode-tui-mermaid`（30） | **边缘** | 渲染子系统，跟 Harness 机制无关。 |
| `jcode-setup-hints`（22） | **策略** | 按键冲突、终端安装提示，属于 onboarding。 |

**分界线相当清楚**：跟「模型怎么思考 / 怎么被约束 / 怎么被隔离」有关的都在 `app-core`，跟「长什么样 / 走哪条线路 / 记哪些指标」有关的都被拆出去了。**这就是「机制 vs 策略分离」在目录结构上的体现**——不是写在文档里的口号，是 `git mv` 的结果。

### 4.3 「模型看不见的参数」这个哲学，值得单独提炼

我在 2.2 节讲了 `apply_swarm_model_policy`。我觉得这条可以提炼成一条独立的 Harness 设计原则：

> **权限的最好表达方式，是让越权在协议层不可表达；而不是在提示词里劝阻，不是在运行时事后拦截。**

三层对比：

| 层次 | 做法 | 失败模式 |
|---|---|---|
| 提示词层 | 「请不要使用 X 模型」 | 概率性遵守，越狱即失效 |
| 运行时层 | 请求了 X 就报错 | 浪费 token，反复重试 |
| **接口层** | **schema 里没有 X 这个字段** | **不可越界** |

jcode 在破坏性命令门禁上也用了同样的思路：**`justification` 参数直接长在 bash 工具的 schema 里**（`bash_parameters_schema()` 和门禁住在同一个文件里），所以模型在需要正当理由的时候，「正当理由」是一个**结构化的参数**，不是一句需要它自己发明的客套话。

### 4.4 最让我佩服的一点：它推翻了自己的结论

`docs/benchmarks/server-fresh-daemon-memory-2026-11-18.md` 不是「我们的内存优化了 20MB」的宣传稿，而是一份**对自己结论的审计报告**。

他们发现 fresh daemon 的 RSS 是 91.39 MiB，其中 anonymous PSS 只有 15.95 MiB，live allocator bytes 只有 3.26 MiB——**91MB 里有 75MB 不是堆**。

他们没有就此收手，而是继续往下挖：

> `smaps-12.txt` attributes 56,784 KiB to **resident executable instructions**, 16,524 KiB to the executable's read-only mapping, 5,920 KiB to relocated read-only pages, and 2,928 KiB to the main-thread stack. **File-backed clean pages are reclaimable and can be shared by processes using the same executable inode.**

然后是最关键的一段——**他们发现自己的优化结论是假的**：

> The repeated parser-variant RSS difference was challenged using only private pinned scratch executables. `startup-cache-control.py` reads each entire file before warm controls, or uses `fsync` plus `POSIX_FADV_DONTNEED` on that private file before advisory cold controls.
>
> Final RSS for control/variant: warm **54.69 / 47.37 MiB**, advisory cold **46.98 / 47.49 MiB**. Live allocator bytes remained **2,400,448 / 2,405,888 / 2,406,928 / 2,390,864**. Raw fixtures: `fresh-{warm,cold}-{control,clap3}-20261118`. **Under matched advisory-cold conditions the previously apparent ~20 MiB improvement disappears. This is strong evidence that executable page-cache/fault residency contaminated the original comparison, not evidence of a 20 MiB heap optimization.**

翻译成人话：**他们原本观察到一个「优化了 20MB」的效果，用严格的 page-cache 冷/热对照一测，这个效果消失了——原来是操作系统的文件页缓存污染了测量。**

然后他们做了两个教科书级的动作：

1. **只接受被归因清楚的优化。** 唯一被接受的是共享重复的 mobile HTTP client（commit `bbd9a2d66`），并且明确说清楚收益的边界：

   > Its 47.4% CPU and 4.64 MiB cumulative-allocation savings describe **the duplicate client-construction primitive**, not the entire daemon or its retained heap.

2. **对「看起来不错」的实验说不。** `clap_builder` / `clap_lex` 的 opt-level 3 覆盖实验，release 模式下 CPU 比是 1.0667 和 1.0423，于是：

   > Exact CLI exit/stdout/stderr parity passed five fixtures in two optimized release runs (16 alternating pairs per fixture). Release `serve --help` CPU ratios were 1.0667 and 1.0423, so the experiment is **not accepted as a pure efficiency**.

   > A release startup sample showed 46.91 MiB RSS for the variant versus 66.83 MiB for its control, while live heaps were effectively equal (~2.4 MB). Total executable sections differed by only 29,035 bytes. **The apparent ~20 MiB resident difference is therefore not a demonstrated removal of 20 MiB of required state.**

   **这 20MB 是假的。他们说出来了。**

**这是我想在这篇文章里说的事。** 一个 Harness 项目的性能声明有多可信，取决于它有没有能力在同样的数据上推翻自己。同类的话在这份文档里还有一堆：

> This is a selfdev executable, not a distribution optimization profile. It is not evidence that the daemon has a 90 MiB live heap.

> The normal daemon reports the **system allocator**. `MALLOC_CONF=prof:false` is a fixture setting, not evidence that the ordinary executable uses jemalloc.

> Boxing by itself is not a demonstrated memory reduction.

每一句都在**收窄自己结论的适用范围**。这是把「营销数字」和「工程事实」分开的技术文化，也是我认为 jcode 整个仓库最值钱的东西——比它的 Swarm 机制还值钱。

顺便说，这段也解释了那 3.3MB/session 的可信度来源：**它不是从「优化了什么」推出来的，而是从「什么被共享了」推出来的。** daemon 已经在那里了，TLS 上下文已经在了，连接池已经在了，多一个 session 就只需要多一个「session 自己的状态」。

---

## 五、优缺点对比

按要求的左右结构：

| 维度 | 优点 | 缺点 |
|---|---|---|
| **架构简洁性** | ① 96 crate，provider 一家一份，跨 provider 契约有专门审计<br>② 机制与策略的切分在目录结构上可见<br>③ 历史机制敢删（`swarm-deep` 整套移除并留档）<br>④ 单共享 server，不为 self-dev 留第二套 daemon | ① 96 crate 对终端 Agent 偏多，认知负担不小<br>② 共享 daemon 即单点：崩了所有 session 一起受影响<br>③ 221 个 .md，新人阅读成本高<br>④ 拆分换来编译期收益，代价是心智模型碎片化 |
| **扩展性** | ① provider 扩展 = 加一个 crate，不改核心<br>② spawn hook 让「session 出现在哪」完全外部化<br>③ Harness API Server + TS SDK 对外暴露能力<br>④ remote/stdio MCP、远程 handoff、serverless 网关并存<br>⑤ 自演化走「会话能力」而非「新进程」 | ① 扩展点多了，「哪条路径生效」的判定成本上升<br>② 改一个机制可能要跨多 crate 同步<br>③ 自演化的安全边界只有 `session.is_canary` 一个布尔，缺分级<br>④ 服务端与客户端资源账本不是同一套，TUI 侧成本未被同等对待 |
| **易用性** | ① 一行 curl 安装，可用已有终端<br>② Claude/Codex OAuth 直接登录<br>③ Swarm 是 `/effort swarm` 一句话开启<br>④ 破坏性命令有 Reflect 出口，不是只会说「不」<br>⑤ 多 Agent 天然落在 tmux 里 | ① 1165 open issue，成熟度仍在爬坡<br>② 强绑终端，Web/移动端依赖额外桥接<br>③ 3.3MB/session 是 headless 口径，交互式需自己复现<br>④ 部分特性仍是 preview/self-dev 形态<br>⑤ 默认配置偏保守（spawn mode inline、root effort low），需要调 |
| **性能** | ① 每额外 session ~3.3MB（Claude Code ~169MB）<br>② TTFI 19.1ms（Claude Code 3512.8ms）<br>③ 连接池按有效代理配置复用<br>④ 重复 client 构造被消掉（CPU −47.4%）<br>⑤ per-path 锁让并发编辑不丢更新 | ① 首 session 71.3MB 仍不算小<br>② RSS 大部分是**可执行文件页**不是堆，天花板被二进制体积锁死<br>③ 严格对照下真正的堆收益远小于表面数字<br>④ 1165 open issue 意味着性能回归引入快于修复<br>⑤ 96 crate 的产物体积直接体现在那 56MB resident instructions 上 |
| **复杂度** | ① 关键机制都有边界清晰的注释与专门文件<br>② 复杂度外置：provider、策略、遥测、渲染都拆出去<br>③ 每个机制都有对应测试（1042 个测试相关 .rs）<br>④ 失败路径 fail-closed | ① 96 crate 的依赖图对新人不友好<br>② session env 的分层语义很细，读了也不一定记住<br>③ provider × 协议 × 部署形态交叉出组合爆炸<br>④ 基准文档 10+ 篇，方法论正确但读的成本极高 |
| **维护性** | ① 文档质量罕见地高：架构决策、审计报告、原始基准数据<br>② 基准数据连 fixture 路径与二进制 SHA-256 一起钉住，可复现<br>③ 敢写「这个结论被推翻了」并保留证据链<br>④ 跨 provider 契约有专门审计文档 | ① 1165 open issue 是大负担，「工程完成度」我只给 4 分<br>② 基准文档过于诚实，结论区间很难一句话转述<br>③ 复杂度沉淀在代码里，**换人维护门槛明显高于同类**<br>④ 部分文档标注为「历史计划」仍在仓库，读者需自行分辨现状 |

---

## 六、横向对比

### 6.1 与同类的四个 Coding Agent：竞争维度换了

大多数 Coding Agent 的比较维度是「支持哪些模型 / 工具多不多 / UI 好不好用」。jcode 把维度换成了**单位资源成本**：

| 项目 | 定位重心 | 资源主张 |
|---|---|---|
| **jcode** | 多 Agent 宿主的常驻成本 | 每额外 session 3.3MB，TTFI 19ms |
| Claude Code | 模型能力与 Anthropic 一等公民集成 | 每额外 session ~169MB，TTFI 3513ms |
| Codex CLI | OpenAI 生态 + 沙箱执行 | 每额外 session ~194MB，TTFI 906ms |
| pi | 高度可组合的模块化 harness | 每额外 session ~80MB，TTFI 596ms |
| OpenCode | 多 provider 广度 | 首 session 637MB，每额外 ~5.9MB |

**架构差异的根因**在于「session 是不是进程」：Claude Code / Codex CLI 是**一个 Agent 一个进程**，每个进程自带完整的 Tokio/HTTP/TLS/配置栈，边际成本接近首 session 成本；jcode 是**一个 daemon 管所有 session**，客户端只是订阅流，边际成本 = session 自己的状态 + 独占连接。

这不是「更省内存」的表面结论，而是**两套不同的进程模型**。选前者换来「一个 Agent 崩了不影响别人」，选后者换来「40 个 Agent 跑得动」。

### 6.2 与多 Agent 编排框架（OpenHands / CrewAI / AutoGen）

这是另一条完全不同的路线：

| 维度 | jcode Swarm | Python 系多 Agent 框架 |
|---|---|---|
| 编排位置 | **在 OS 进程与服务器层**：一个 daemon 管所有 worker 的生命周期、消息、冲突通知 | **在 Python 运行时内**：agent 是对象，编排是函数调用 |
| 隔离单位 | 进程 / session / worktree | 上下文 / 内存对象 / 容器 |
| 状态持久化 | daemon 快照，**survives reloads and crash recovery** | 多数依赖外部 DB 或不做持久化 |
| 并行度上限 | 受**内存账本**约束（这正是它优化的东西） | 受 Python GIL / 容器数量约束 |
| 冲突处理 | 文件级锁 + 文件活动通知 | 少有原生机制 |

jcode Swarm 文档里有一条目标：**Parallel work across many agents without locks.** 这跟 3.3 节的 per-path 文件锁不矛盾——**锁是加在「文件」这个物理资源上的，不是加在「编排」上的**。编排状态是单写者的，文件状态才需要互斥。很多框架的失败恰恰是把编排状态也做成多写者，然后加一把大锁把性能问题盖住。

### 6.4 与自演化 Harness（AgentDescent / Ouroboros / Evolver）

我在 2026-12-18 写的 AgentDescent 是**参数级**自演化：把「参数就是 Agent」，用梯度下降式的搜索优化 skill 参数。jcode 的 self-dev 是**进程级**自演化：Agent 改自己的源码 → 构建 → 热替换二进制 → 继续干活。

| 维度 | AgentDescent | jcode self-dev |
|---|---|---|
| 演化的对象 | Skill 的可微参数 | Agent 自己的 Rust 源码 |
| 执行者 | 离线搜索循环 | 正在干活的那个 Agent 自己 |
| 产物 | 参数向量 | 一个新的可执行文件 |
| 风险 | 参数漂移、能力退化 | 代码写坏了，整个 runtime 挂掉 |
| 验证方式 | held-out 集 + 审计门 | 编译 + 测试 + 热替换前的 canary |

jcode 这里的处理很值得学：自演化被建模成 **session-local 的 canary 能力**（`session.is_canary`），作用在单个 session 上，而不是开一个特权进程。这让「哪些 session 被允许自我修改」变成一个可枚举、可审计的状态，而不是一个环境变量。

---

## 七、从零搭建启示：我的最小可行实现（MVP）

如果我要复刻这套东西，我会这么切。**目标不是复刻 jcode（96 个 crate 是三年多的沉淀），而是复刻它的三条关键机制。**

### 7.1 MVP 边界：先做这三个，其他全部砍掉

| 组件 | 必做？ | 理由 |
|---|---|---|
| 单 daemon + 多客户端订阅 | **必做** | 3.3MB/session 的全部来源 |
| 任务派工单（lane）为唯一事实源 | **必做** | 成本一张表，收益是省 prompt、省 token |
| per-path 文件锁 | **必做** | 30 行代码，不做就是随机丢编辑 |
| spawn 准入锁 | **必做** | 15 行代码，不做就是随机超编 |
| schema 裁剪模型选项 | 强烈建议 | 把越权从「概率」变成「不可能」 |
| 破坏性命令三态门禁 | 强烈建议 | Reflect 那一档是体验分水岭 |
| session 租约 | 视规模 | 多客户端/远程再上 |
| 自演化 / TUI | **后置** | 先把上面的做稳，先 CLI |

### 7.2 我会怎么写第一步：一个 daemon，多个 session

```
┌──────────────────────────────────────────────┐
│ daemon（唯一进程）                            │
│  ├── 连接池：按有效配置 key 共享（LRU 32）     │
│  ├── TLS 上下文 / 根证书：进程级，一次加载    │
│  ├── session 表：id → {状态, 历史, 订阅者}    │
│  └── 事件总线：所有 session 的输出流         │
└──────────────────────────────────────────────┘
        ▲ 一个 WS/Socket 连接
        │
   ┌────┴─────┐
   │ 客户端 A  │  ← 订阅 session-1 的输出流
   └──────────┘
```

**判定这套设计对不对的唯一指标**：多开一个 session 的边际内存是多少。如果它跟首 session 差不多，说明你只是把「多进程」换成了「多线程」，没换过来。

### 7.3 三段必须自己写、自己测的代码

**第一段：spawn 准入（防超编）**

```python
import asyncio

class SwarmAdmission:
    """每个 swarm 一把锁；锁内完成「检查 + 登记」"""
    def __init__(self):
        self._locks: dict[str, asyncio.Lock] = {}
        self._active: dict[str, int] = {}

    def _lock(self, swarm_id: str) -> asyncio.Lock:
        # 借用 jcode 的思路：锁表要有清理机制，否则长跑 daemon 会泄漏
        return self._locks.setdefault(swarm_id, asyncio.Lock())

    async def admit(self, swarm_id: str, limit: int) -> bool:
        async with self._lock(swarm_id):
            if self._active.get(swarm_id, 0) >= limit:
                return False
            self._active[swarm_id] = self._active.get(swarm_id, 0) + 1
            return True

    async def release(self, swarm_id: str) -> None:
        async with self._lock(swarm_id):
            n = self._active.get(swarm_id, 0) - 1
            if n <= 0:
                self._active.pop(swarm_id, None)
            else:
                self._active[swarm_id] = n
```

**第二段：per-path 文件锁（防丢更新）**

直接照搬 jcode 的结构，翻译成你熟悉的语言就行。四要素一个都不能少：`canonicalize` 做 key、锁覆盖整个读改写、`lock_all` 排序后加锁、锁表定期清理。

**第三段：schema 裁剪（把越权变成不可表达）**

```python
def apply_model_policy(schema: dict, allowed_routes: list[str] | None) -> dict:
    """没有 allowlist → 模型根本看不到 model 这个字段"""
    props = schema.get("properties")
    if not isinstance(props, dict):
        return schema
    if not allowed_routes:
        props.pop("model", None)
    else:
        props["model"] = {
            "type": "string",
            "enum": allowed_routes,
            "description": "Exact user-allowlisted route; omit for configured default.",
        }
    return schema
```

### 7.4 踩坑预警（我在这条路上会踩，或者已经在上面踩过了）

**坑 1：把「无锁并行」理解成「编排状态也不用管」。**
jcode 的做法是：编排状态（`VersionedPlan`）**单写者**，文件状态**加细粒度锁**。把共享计划做成多写者再补一把全局锁，你会同时失去并行度和正确性。

**坑 2：在 async 里用 `threading.Lock`。**
我写那个复现脚本时第一版就是这么写的，整个事件循环直接死锁（exit 124）。**async 世界里必须用 `asyncio.Lock` / `tokio::sync::Mutex`**——`threading.Lock` 在协程里是阻塞的，一个协程持锁 await 期间，另一个协程去拿锁会把事件循环卡死。

**坑 3：锁顺序不一致导致死锁。**
两个 agent 分别要改 `{A, B}` 和 `{B, A}`，按各自参数顺序加锁就是死锁。**按 path 全局排序后加锁**，环被打断。注意 `canonicalize` 必须在排序之前，否则 `a/b` 和 `./a/b` 排序后仍不等价。

**坑 4：锁表无限增长。**
长跑 daemon 跑几小时，锁表里几万个陈旧条目。jcode 用 `Weak` + `strong_count` 清理，我要么用 `Weak` 要么定期清理。

**坑 5：把 RSS 当成堆。**
jcode 那份基准文档用一整节教我：**RSS 91MB ≠ 堆 91MB**，该看的是 anonymous PSS 和 live allocator bytes。而且**页缓存会污染你的对照实验**，必须做 advisory-cold 对照（`fsync` + `POSIX_FADV_DONTNEED`）才能下结论。

**坑 6：把「session 环境隔离」当成沙箱。**
jcode 明确说它不是沙箱：命令照样能 `echo $SECRET`。**隔离 ≠ 保密**，两者的设计目标和验证方式完全不同。

**坑 7：session 状态在 daemon 重启后丢失，却不告诉用户。**
jcode 明确说 session env overrides 在 daemon 重启/重载后**必然丢失**，客户端必须重新应用，并强调「this feature adds no fail-closed recovery barrier and must not be treated as one」。**你的文档如果不说，用户一定会踩。**

**坑 8：让多个 Agent 并发改同一个文件却不加锁。**
这不是罕见竞态，是**必然发生**。32 个并发任务改一个文件的测试是需求的规格说明，不是可选加固。

---

## 八、总结

回到那个算术题：40 个 Agent × 170MB = 6.8GB。

jcode 用三个具体的设计把它压下来：**进程模型换掉**（session 不再等于进程，一个共享 daemon 扛住所有 session，边际成本从 ~169MB 降到 ~3.3MB）、**连接按有效配置共享而非按 session 共享**（TLS 上下文、HTTP 客户端、连接池全部进程级复用）、**把「Agent 数量」当成需要预算的资源**（限额、准入锁、文件锁、租约检查全部围绕「并发到底在干什么」设计）。

但比这三个更值钱的是第四条，它不在性能表里：

> **它把「我可能错」写进了基准文档。**

`docs/benchmarks/server-fresh-daemon-memory-2026-11-18.md` 里那句「Under matched advisory-cold conditions the previously apparent ~20 MiB improvement disappears」，配上后面那句「the experiment is not accepted as a pure efficiency」，是整个 Agent 开源生态里罕见的成熟度信号。

**性能数字会过期，「推翻自己数字的流程」不会。** 当你的 Harness 团队第一次想写「我们优化了 30%」的时候，先问一句：**我有做 advisory-cold 对照吗？我有把 RSS 拆成 executable pages 和 anonymous PSS 吗？如果结论消失了，我会不会把它写进文档？**

### 行动建议

如果你在搭自己的 Agent Harness，这周可以做三件事：

1. **量一遍你的边际成本。** 多开一个 session，你的进程多了多少 MB？首屏多了多少 ms？没有这两个数字，你没法判断任何优化有没有意义——这也是 jcode 把基准脚本（`scripts/bench_headless_memory.py`）开源出来、可复现的原因。
2. **把权限往前移到 schema 层。** 今晚就能做：模型看不到的参数，它就不会请求。比你加一百条运行时拦截都有效。
3. **给你的多 Agent 编排写一份「孤儿重挂」规则。** worker 崩了之后它的子任务归谁？这个问题的答案必须是「结构上确定」的，而不是「看运气」。

### 一句话总结

**jcode 证明了 Agent 的成本单位不是「请求」而是「常驻 session」；而它真正贡献给 Harness 的方法论是：把「模型做不了的物理约束」做成机制，把「模型能做的策略」做成可插拔缝，并且诚实地推翻自己的性能结论。**

---

## 参考

- 仓库：<https://github.com/1jehuang/jcode>
- Swarm 架构：<https://github.com/1jehuang/jcode/blob/main/docs/SWARM_ARCHITECTURE.md>
- Harness 细节（session env / 代理 / 上下文上限）：<https://github.com/1jehuang/jcode/blob/main/docs/HARNESS.md>
- Spawn Hook：<https://github.com/1jehuang/jcode/blob/main/docs/SPAWN_HOOK.md>
- 破坏性命令门禁：`crates/jcode-app-core/src/tool/bash_destructive_gate.rs`
- 文件锁：`crates/jcode-app-core/src/tool/file_lock.rs`
- Spawn 准入锁：`crates/jcode-app-core/src/server/spawn_admission.rs`
- Session 租约：`crates/jcode-app-core/src/agent/session_lease_check.rs`
- 自演化 server 收敛计划：`docs/plans/UNIFIED_SELFDEV_SERVER_PLAN.md`
- 内存基准与自我审计：`docs/benchmarks/server-fresh-daemon-memory-2026-11-18.md`
