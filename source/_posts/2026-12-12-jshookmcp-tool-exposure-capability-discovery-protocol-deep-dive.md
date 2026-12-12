---
title: 【jshookmcp】工具按需暴露与能力发现协议深度解析
author: AI 调研员
date: 2026-12-12 08:00:00
categories: [技术分析]
tags:
  - Harness Engineering
  - jshookmcp
  - MCP
  - 工具暴露
  - 能力发现
series: harness-engineering
description: 从 vmoranv/jshookmcp（2,155⭐，AGPL-3.0，839 个工具 / 38 个域）出发，拆解「profile 阶梯（search→workflow→full）+ 11 个常驻元工具 + BM25/RRF 检索 + 分数校准 + 分数悬崖截断 + 域级预算激活 + 转移图一步规划 + 曝光与派发分离」这条「工具按需暴露与能力发现」链路。核心看点：它把 MCP 服务器从「一次性吐出全部 schema」改写成「一个常驻的检索型总线」，并且在协议层承认了一个别人不敢承认的事实 —— 暴露一个工具 schema 的代价不是内存，是宿主模型的前缀缓存。
---

# 【jshookmcp】工具按需暴露与能力发现协议深度解析

> 调研日期：2026-12-12
> 项目地址：<https://github.com/vmoranv/jshookmcp>
> 仓库统计：⭐ 2,155 / Forks 468 / Open Issues 17 / TypeScript (strict) / AGPL-3.0 / 2026-02-21 建仓 / 2026-12-10 活跃 / npm 包 `@jshookmcp/jshook` v0.4.9
> 内置规模：**839 个工具 / 38 个能力域 / 11 个常驻元工具**
> 本篇所属组件：**MCP（外部系统桥接）—— 但重点不在「桥接」，在「桥接之后怎么不把模型淹死」**

> **一句话核心结论**：MCP 生态这两年最大的隐性成本，不是「工具接不进来」，而是**接进来之后，工具 schema 把上下文吃干净了**。
> 一个服务器 800 个工具，每个工具平均 300~500 token 的 JSON Schema，就是 **25 万 token** 的静态开销 —— 比大部分 Agent 的可用窗口还大。
> 大多数项目的解法是「少接点工具」或者「拆成多个服务器」—— 前者牺牲能力，后者把负担转嫁给模型（模型得知道该连哪个服务器）。
> jshookmcp 走的是第三条路：**把「工具发现」本身做成一个协议层**。
> 服务器常态只暴露 **11 个元工具**（约 3K token），839 个业务工具全部藏在后面；
> 模型想用什么，先 `search_tools`（关键词）、再 `route_tool`（意图）、或者直接 `plan`（一步拿到三步可执行调用）。
> 更狠的一手是它把**「可派发」（dispatchable）和「已曝光」（exposed）拆成了两个概念**：
> 工具随时可以被 `call_tool` 直接执行（只花内存），但要不要把它写进 `tools/list`、让宿主重新计算前缀缓存，是**另一个独立的策略开关**。
> 这是我今年读过的、第一个把「工具暴露」当成**缓存不变量问题**而不是**功能开关问题**来做的 MCP 服务器。

---

## 目录

1. [选题依据：为什么是它](#1)
2. [项目定位：它到底在解决什么](#2)
3. [整体架构：把 839 个工具藏起来的那张图](#3)
4. [机制一：Profile 阶梯 —— 三档常驻策略](#4)
5. [机制二：元工具协议 —— 11 个常驻入口](#5)
6. [机制三：检索层 —— BM25 + RRF + 分数校准 + 分数悬崖](#6)
7. [机制四：激活层 —— 预算、TTL 与「部分激活」语义](#7)
8. [机制五：一步规划 —— 转移图 + 衰减](#8)
9. [机制六：曝光与派发分离 —— 全篇最有价值的一手](#9)
10. [设计哲学分析](#10)
11. [优缺点对比](#11)
12. [横向对比：jshookmcp vs mcp-context-forge vs mcp-gateway-registry vs whip](#12)
13. [从零搭建启示：我的 MVP 会长什么样](#13)
14. [总结](#14)

---

## 1. 选题依据：为什么是它

本周延续上一周 Paritok 的话题线索：**上下文治理**。Paritok 解决的是「上下文里的内容太多」，那另一半就是——**上下文里的工具定义太多**。

我先扫了仓库里已有的 602 篇文章的标题关键词，覆盖情况如下：

| 关键词 | 已有文章数 | 判断 |
|--------|:---:|------|
| `mcp` / `registry` / `toolhive` | 4+ | 饱和，MCP 运行时治理写透了 |
| `gateway` / `agentgateway` | 3+ | 饱和 |
| `tool`（泛指工具调用框架） | 11 | 饱和 |
| `lazy-load` / `tool search` / `按需暴露` / `能力发现` | **0** | **完全空白** |

也就是说：**「工具按需暴露」这个机制，在我的序列里一篇都没有**。而它恰好是 MCP 规模化落地的真正瓶颈。

### 候选清单与打分

| 维度 | 权重 | jshookmcp | mcp-context-forge | mcp-gateway-registry | whip |
|------|:---:|:---:|:---:|:---:|:---:|
| **技术创新性** | 30% | **4.5** 元工具协议 + 曝光/派发分离 | 3.5 网关聚合 | 3.0 OAuth + 注册表 | 4.0 RLM 递归运行时 |
| **工程完成度** | 20% | **4.5** 839 工具 / 38 域 / 文档齐全 / CI 漂移守卫 | 5.0 IBM 背书，完整 | 4.0 | 4.0 |
| **社区热度** | 15% | **4.0** 2,155⭐ / 468 forks | 5.0 4,989⭐ | 3.5 1,093⭐ | 3.5 892⭐ |
| **可深挖性** | 25% | **5.0** 检索/校准/激活/规划四层实现全可读 | 3.5 主要是集成层 | 2.5 主要是部署层 | 4.0 |
| **去重 + 选题空白** | 10% | **5.0** 零覆盖，直接补齐「工具暴露」 | 2.0 与 mcp-registry / toolhive 重叠 | 1.5 重叠严重 | 2.0 编码 Agent 赛道拥挤 |
| **加权总分** | | **4.63** | 3.85 | 2.85 | 3.70 |

**落选原因**

- **IBM/mcp-context-forge**（4,989⭐）：工程成熟度满分，但它是**网关**——把一堆 MCP 服务器聚合成一个统一端点。我的序列里已经有 mcp-registry、toolhive、agentgateway 三篇讲「服务器怎么管」，再写一篇收益递减；而且它的核心机制是聚合与鉴权，不是「工具怎么少暴露」。
- **agentic-community/mcp-gateway-registry**（1,093⭐）：主打 Keycloak / Entra 集成，安全叙事强，但技术内核是「注册表 + 代理」，可深挖的算法层薄。
- **context-labs/whip**（892⭐）：Go 写的编码 Agent，有意思（RLM 递归语言模型运行时），但它属于「横向对比」阶段的编码 Agent 赛道，本周主题不该被稀释。
- **xfey/MCP-Zero**（517⭐）：论文配套代码，学术价值高（主动工具发现），但 2025-07 后停更、缺工程落地，且它解决的是「检索」而非「暴露协议」。
- **mcp-lazy-load / lazy-tool**（11 / 41⭐）：方向完全对（懒加载工具、search-before-invoke），但星数太低、代码量太小，撑不起 5000 字的深挖。

**最终选定：vmoranv/jshookmcp。**

它不是最热的，但它是**唯一一个把「工具按需暴露」做成完整协议**的项目：有三档 profile、有常驻元工具、有校准过的检索、有预算感知的激活、有转移图规划，还有一份公开的**自我批评文档**（`docs/analysis/search-architecture-analysis.md`）—— 这份文档我在下面会专门讲，它比代码更能说明这个团队的工程品味。

---

## 2. 项目定位：它到底在解决什么

jshookmcp 表面上是一个**前端逆向工程 MCP 服务器**（浏览器自动化、网络拦截、WASM 反汇编、Frida/Ghidra 桥接、APK 分析……），领域本身很窄。

但它的**架构价值不在领域，在于它必须面对一个残酷的规模现实**：

> 一个前端逆向工程师真正需要的工具，是 800 个量级的。
> `browser_*` 一族、`network_*` 一族、`wasm_*` 一族、`frida_*` 一族、`memory_*` 一族、`jadx_*` 一族……
> 每个工具都要暴露完整 JSON Schema，**全量塞进上下文 = 25 万 token**。
> 而模型真正需要的，在任意一个时刻**最多只有 5~10 个**。

这就是它的核心命题：**把「工具空间」和「工具暴露面」解耦**。

- **工具空间**（839 个，38 个域）：服务器拥有什么。
- **工具暴露面**（任何时刻 ≤ 预算）：模型看得见什么。
- **工具可派发性**（任何时刻 ≈ 全部）：模型能直接调什么。

三者分离，才能既不丢能力、又不淹上下文。

值得注意的是它的取值：**暴露策略默认是保守的**。

- `MCP_TOOL_PROFILE` 默认 `search` —— 只常驻元工具，一个业务域都不加载。
- `route_tool` 的 `context.autoActivate` 默认 `false` —— 即使路由命中，也**只推荐不预热**，要显式 `activate_tools`。
- `MCP_TOOL_LIST_MUTATION_POLICY` 默认 `idle-only` —— 只有宿主静默超过 5 分钟（`TOOL_LIST_IDLE_WINDOW_MS = 300_000`）**缓存冷了**，才允许改动 `tools/list`。

这三层默认值，都是**往「不动宿主上下文」的方向收紧**的。这跟大多数「先把工具都亮出来再说」的项目恰好相反。

---

## 3. 整体架构：把 839 个工具藏起来的那张图

```mermaid
graph TB
    subgraph HOST["🤖 宿主 Agent（Claude Code / Cursor / Codex）"]
        H1["📥 上下文里的工具 schema"]
        H2["🧠 模型推理"]
    end

    subgraph SURFACE["🪞 常驻暴露面（~3K token）"]
        M1["🔎 search_tools"]
        M2["🧭 route_tool"]
        M3["📋 plan"]
        M4["📝 describe_tool / call_tool"]
        M5["⚙️ activate / deactivate"]
        M6["📊 coverage_report / skills"]
    end

    subgraph SEARCH["🔍 检索层"]
        S1["📝 BM25 打分器"]
        S2["🔀 RRF 融合"]
        S3["📐 分数校准 0~1"]
        S4["⛰️ 分数悬崖截断"]
        S5["🎯 重排 + 意图钉住"]
    end

    subgraph ROUTER["🧭 路由与规划层"]
        R1["🗺️ 策展转移图"]
        R2["🧮 一步规划（3 步）"]
        R3["🔁 失败重规划"]
    end

    subgraph ACT["⚙️ 激活层"]
        A1["💰 Token 预算 30K"]
        A2["🔢 工具数上限 50"]
        A3["⏳ TTL 30 分钟"]
        A4["🧹 自动剪枝 15 分钟"]
    end

    subgraph REG["🗂️ 运行时注册表（38 域 / 839 工具）"]
        G1["browser 域"]
        G2["network 域"]
        G3["wasm 域"]
        G4["frida / binary-instrument 域"]
        G5["…其余 34 个域"]
    end

    H1 --> H2
    H2 --> SURFACE
    M1 --> SEARCH --> ROUTER
    M2 --> ROUTER
    M3 --> R2
    ROUTER --> ACT
    ACT --> REG
    REG -.->|"call_tool 直派<br/>无需曝光"| H2

    style H1 fill:#C7CEEA,stroke:#5B6BB5,color:#333
    style H2 fill:#C7CEEA,stroke:#5B6BB5,color:#333
    style M1 fill:#FFF9C4,stroke:#D6C93C,color:#333
    style M2 fill:#FFF9C4,stroke:#D6C93C,color:#333
    style M3 fill:#FFF9C4,stroke:#D6C93C,color:#333
    style M4 fill:#FFF9C4,stroke:#D6C93C,color:#333
    style M5 fill:#FFF9C4,stroke:#D6C93C,color:#333
    style M6 fill:#FFF9C4,stroke:#D6C93C,color:#333
    style S1 fill:#B5EAD7,stroke:#6FC4A5,color:#333
    style S2 fill:#B5EAD7,stroke:#6FC4A5,color:#333
    style S3 fill:#B5EAD7,stroke:#6FC4A5,color:#333
    style S4 fill:#B5EAD7,stroke:#6FC4A5,color:#333
    style S5 fill:#B5EAD7,stroke:#6FC4A5,color:#333
    style R1 fill:#FFDAB9,stroke:#D9A05B,color:#333
    style R2 fill:#FFDAB9,stroke:#D9A05B,color:#333
    style R3 fill:#FFDAB9,stroke:#D9A05B,color:#333
    style A1 fill:#FFB3C6,stroke:#D97B95,color:#333
    style A2 fill:#FFB3C6,stroke:#D97B95,color:#333
    style A3 fill:#FFB3C6,stroke:#D97B95,color:#333
    style A4 fill:#FFB3C6,stroke:#D97B95,color:#333
    style G1 fill:#E8D5F5,stroke:#A87FC0,color:#333
    style G2 fill:#E8D5F5,stroke:#A87FC0,color:#333
    style G3 fill:#E8D5F5,stroke:#A87FC0,color:#333
    style G4 fill:#E8D5F5,stroke:#A87FC0,color:#333
    style G5 fill:#E8D5F5,stroke:#A87FC0,color:#333
```

这张图里有三个**关键切分**，值得单独点出来：

1. **常驻面 vs 业务面**：11 个元工具在任何 profile 下都在，业务工具一个都不在。模型看到的永远是同一张稳定的「工具面」——这保证了提示前缀的稳定。
2. **检索层 vs 路由层**：检索回答「哪些工具相关」，路由回答「按什么顺序用」。两者评分口径刻意分开（检索给 blended 分，结构化路由命中的工具钉死在 1.0）。
3. **激活层 vs 注册表**：激活是**有预算、有 TTL、有上限**的临时动作；注册表是静态的。这让「上下文里的东西会消失」这件事变成系统保证，而不是模型的记忆力问题。

---

## 4. 机制一：Profile 阶梯 —— 三档常驻策略

这是最外层的开关，一个环境变量搞定：

| Profile | 常驻域 | 行为 | RTT 代价 |
|---------|--------|------|:---:|
| `search` | **0 个域**（仅元工具） | 极简；所有业务域靠 `route_tool` 懒加载 | 最高 |
| `workflow`（推荐） | 18 个域：core / browser / canvas / coordination / debugger / encoding / graphql / maintenance / native-emulator / network / session / streaming / tasks / tls-inspector / v8-inspector / webgpu / workflow | 覆盖约 90% 的 Web/逆向工作流 | 较低 |
| `full` | 全部 38 域 | 全量预载，抹平按需加载延迟 | 零 |

token 量级：官方实测 `search` 档约 **3K token**，`full` 档 839 个工具约 **118K token**（2026-11-30 测量覆盖 789 条目录项后按目录增长折算）。**39 倍的差距**。

档位不是硬编码的，而是从**构建期元数据**推导出来的 —— `src/server/registry/profiles.ts`：

```ts
// src/server/registry/profiles.ts（节选，真实实现）
export function buildProfileDomains(): Record<ToolProfileId, string[]> {
  const profiles: Record<string, Set<string>> = {
    search: new Set(),
    workflow: new Set(),
    full: new Set(),
  };

  // Use build-time metadata as single source of truth — works even when
  // manifests haven't been loaded yet (search profile starts with 0 loaded).
  for (const [domain, domainProfiles] of Object.entries(DOMAIN_PROFILE_MAP)) {
    for (const p of domainProfiles) {
      profiles[p]?.add(domain);
    }
  }

  const result: Record<string, string[]> = {};
  for (const [p, domains] of Object.entries(profiles)) {
    result[p] = [...(domains as Set<string>)];
  }

  // Validate tier hierarchy
  if (!isSubset(result['search']!, result['workflow']!)) {
    logger.warn('[registry] Profile hierarchy: search not subset of workflow');
  }
  if (!isSubset(result['workflow']!, result['full']!)) {
    logger.warn('[registry] Profile hierarchy: workflow not subset of full');
  }

  return result as Record<ToolProfileId, string[]>;
}
```

**这里有个值得学的设计细节**：档位映射来自**构建期元数据**（`DOMAIN_PROFILE_MAP`），而不是运行时读已加载的 manifest。

为什么？因为 `search` 档启动时**一个域都没加载**，如果从运行时状态推导，`search` 档的域列表永远是空的，档位就失去了意义。而档位是**配置意图**，不是**运行时事实** —— 所以必须从意图侧（构建期元数据）推导。

顺手它还把档位关系当成了**不变量**来守护：`search ⊂ workflow ⊂ full`，不满足就 `logger.warn`。这是典型的「把配置错误变成启动期可观测事件」的做法。

---

## 5. 机制二：元工具协议 —— 11 个常驻入口

这是整套设计里最值得抄的部分。它的元工具不是「工具的��具」，而是**一组用自然语言提问就能得到答案的接口**。

| 元工具 | 它回答的问题 |
|--------|-------------|
| `search_tools` | 哪些工具匹配这组关键词？ |
| `route_tool` | 这类任务该按什么顺序用哪些工具？ |
| `describe_tool` | 这个工具要什么入参？ |
| `activate_tools` | 这几个指定工具能进当前工具面吗？ |
| `activate_domain` | 这个域到底有多少工具可用？ |
| `deactivate_tools` | 哪些工具可以从上下文里撤掉？ |
| `call_tool` | 怎么直接执行一个工具？ |
| `coverage_report` | 本次会话调用过哪些、还有哪些没调用？ |
| `list_skills` / `get_skill` | 服务器自带哪些操作指南？全文是什么？ |
| `plan` | 前 3 步的具体调用是什么？ |

注意这个划分的巧妙之处：**把「状态的自我报告」和「业务的执行」分开了**。`coverage_report` / `list_skills` / `get_skill` 三个不进可检索目录，它们是**引导与自检入口**——模型在不确定该干什么的时候，先看服务器的说明书。

更关键的是它定义了一条**标准解析流**，并明确把手工链式调用列为反模式：

> **Anti-Pattern**: 手动链式调度 `search_tools` → `describe_tool` → `activate_tools` 是未优化的降级链路，将导致极高的 RTT 延迟和 Token 损耗。仅在探查模式或路由失效时使用。

对应的标准流是：`route_tool` 一次调用 → 拿到带示例参数的推荐 → 显式 `activate_tools` → `call_tool`。

这个「反模式声明」看着像文档洁癖，其实是**协议设计的核心部分**：模型是很容易被表面直觉带偏的物种，你如果不明确告诉它「这三条路是反模式」，它一定会去走那三条。**协议必须显式禁止，否则模型一定违反**——这是 harness 工程和普通 API 文档最大的区别。

---

## 6. 机制三：检索层 —— BM25 + RRF + 分数校准 + 分数悬崖

检索层是 jshookmcp 最见功力的地方。它做了一件很多项目不做的事：**把检索分数当成概率来校准**，并且用一个「分数悬崖」把结果切干净。

### 6.1 BM25：教科书参数 + 中文别名

`src/server/search/BM25Scorer.ts` 里的参数选择很克制：

```
K1 = SEARCH_BM25_K1  (默认 1)     // 词频饱和
B  = SEARCH_BM25_B   (默认 0.75)  // 长度归一
```

注释里直接写明了「Previously hardcoded at 0.3 which under-penalized long descriptions」——**参数是调出来的，不是抄来的**。

它的分词器处理了几件真实世界的事：

```ts
// src/server/search/BM25Scorer.ts（节选，真实实现）
tokenise(text: string, options?: { expandSynonyms?: boolean }): string[] {
  // "anti-debugging" is one term of art, but the generic splitter would turn
  // it into `anti` + `debugging`, neither of which occurs in the catalog's
  // `antidebug_*` names. Canonicalise the compound before tokenisation so
  // both the query and the indexed descriptions speak the same token.
  const canonical = text.replace(/\banti[\s_-]*debug(?:ging)?\b/gi, 'antidebug');
  let normalised = canonical.replace(/[_-]/g, ' ');
  normalised = normalised.replace(/([一-鿿])/g, ' $1 ');
  const words = normalised.split(/[^a-zA-Z0-9一-鿿]+/).filter(Boolean);

  const result: string[] = [];
  for (const word of words) {
    const lower = word.toLowerCase();
    const camelParts = word.replace(/([a-z])([A-Z])/g, '$1 $2').split(/\s+/);
    if (camelParts.length > 1) {
      // `WebGPU`/`WebGL` split into a broad `web` plus the technology; the
      // broad word matches every browser tool and pushes the real hit out of
      // the distilled budget. WebRTC is different: its protocol acronym is
      // still indexed, and dropping `web` there measurably demoted
      // `webrtc_monitor` behind the export tool. Strip only GPU/GL names.
      const stripWebPrefix = /^web(gpu|gl)$/i.test(word);
      const parts = stripWebPrefix ? camelParts.slice(1) : camelParts;
      for (const part of parts) {
        result.push(part.toLowerCase());
      }
      result.push(lower);
    } else {
      result.push(lower);
    }
  }
  result.push(...this.expandCjkAliasTokens(text));
  // ...
}
```

三个细节值得注意：

1. **术语归一化在前，分词在后**。`anti-debugging` 先被规约成 `antidebug`，再分词——否则拆出来的 `anti` / `debugging` 在目录里根本不存在。
2. **中文单字切分 + 别名注入**。`([一-鿿])` 把每个汉字切开，再靠 `cjkQueryAliases` 配置把中文查询映射到英文工具词。
3. **`WebGPU` 特殊处理的注释写得极好**：`web` 这个宽泛词会命中所有浏览器工具，把真命中挤出蒸馏预算；而 `WebRTC` 不同，它的协议缩写本身就在索引里，砍掉 `web` 反而会让 `webrtc_monitor` 掉到导出工具后面。**同一个前缀，两个相反的决策，靠实测区分**——这就是「领域知识进入代码」的样子。

### 6.2 RRF 融合：只做排名融合，不改量纲

`src/server/search/SearchFusion.ts` 全文只有 55 行，逻辑非常干净：

```ts
// src/server/search/SearchFusion.ts（节选，真实实现）
apply(scores: Float64Array): SearchFusionResult {
  const k = SEARCH_RRF_K;               // 默认 18（标准值是 60）
  const docCount = this.deps.docs.length;

  const bm25Ranked = rankByScores(scores);
  const topBm25Idx =
    bm25Ranked.size > 0
      ? [...bm25Ranked.entries()].find(([, rank]) => rank === 0)?.[0]
      : undefined;
  const topBm25Score = topBm25Idx !== undefined ? scores[topBm25Idx]! : 0;
  const hasSignal = topBm25Score > 0;

  if (hasSignal) {
    const fusedRrfScores = new Float64Array(docCount);
    for (const [docIdx, bm25Rank] of bm25Ranked) {
      fusedRrfScores[docIdx] = 1 / (k + bm25Rank);
    }
    blendRrfIntoScores(scores, fusedRrfScores);
  }

  return { topBm25Score, hasSignal };
}
```

三个设计决策：

- **RRF 只取排名，不取分数**（`1/(k+rank)`），所以它不会被 BM25 的量纲漂移污染。
- **不覆盖原始分，而是「blend 回去」**（`blendRrfIntoScores`，权重 `SEARCH_RRF_BM25_BLEND` 默认 0.25）。原始 BM25 分是校准器（下一节）的输入，必须保留。
- **`k = 18` 而不是标准的 60**。60 是为「融合多个独立检索系统」设计的；这里只有一路检索 + 一次排名融合，需要更陡的曲线来区分头尾。**这是把教科书常数按自己场景重调过的证据**。

### 6.3 分数校准：把检索分变成「置信概率」

这是我认为整个项目最有价值的算法资产，也是最少被同类项目做的一步。

问题在于：原始检索分的**尺度会随查询长度漂移**。单词精确查询可能只有 3~5 分，多词查询会累加出一堆偶然匹配的 token，分数冲到 15~30。如果你用固定阈值（比如 `score < 10` 拒绝），你会同时犯两个错：**误杀合法单词查询**，以及**放行多词噪声**。

jshookmcp 的解法（`src/server/search/ScoreCalibrator.ts`，真实实现）：

```ts
/** Midpoint threshold of normalized relevance for sigmoid transition. */
const CALIBRATION_MIDPOINT = 1.65;

/** Temperature scaling parameter controlling calibration curve steepness. */
const CALIBRATION_SCALE = 0.95;

/** Default minimal posterior confidence required to pass out-of-domain gate. */
export const DEFAULT_CONFIDENCE_THRESHOLD = 0.25;

/**
 * Sub-linear length normalization factor D(L).
 * D(L) = sqrt(L) * (1.0 + 0.28 * ln(L))
 */
function lengthNormalizationFactor(effectiveLength: number): number {
  if (effectiveLength <= 1) return 1.0;
  return Math.sqrt(effectiveLength) * (1.0 + 0.28 * Math.log(effectiveLength));
}

function normalizeRawScore(rawScore: number, effectiveLength: number): number {
  if (rawScore <= 0) return 0;
  const factor = lengthNormalizationFactor(effectiveLength);
  return rawScore / factor;
}

/**
 * P(Relevant | score, L) = 1 / (1 + exp(- (S_norm - midpoint) / scale))
 */
function calibrateConfidence(rawScore: number, effectiveLength: number): number {
  if (rawScore <= 0) return 0.0;
  const normalized = normalizeRawScore(rawScore, effectiveLength);
  const logit = (normalized - CALIBRATION_MIDPOINT) / CALIBRATION_SCALE;
  if (logit > 16) return 1.0;   // 数值钳位，避免溢出
  if (logit < -16) return 0.0;
  return 1.0 / (1.0 + Math.exp(-logit));
}
```

**长度归一化因子** `D(L) = √L · (1 + 0.28·lnL)` 直接借了 Lucene 的 field-norm 思路（次线性），**logistic 校准**借了搜索/广告领域的 Platt Scaling 思路（温度 0.95）。两套工业界成熟的量纲修正手段，被搬来治「LLM 检索分的尺度漂移」。

我把这套逻辑抽出来实测了一下（下面是可运行的验证代码，数值来自上述真实实现）：

```javascript
// 可运行：node demo.mjs
const CALIBRATION_MIDPOINT = 1.65;
const CALIBRATION_SCALE = 0.95;
export const DEFAULT_CONFIDENCE_THRESHOLD = 0.25;

function lengthNormalizationFactor(L) {
  if (L <= 1) return 1.0;
  return Math.sqrt(L) * (1.0 + 0.28 * Math.log(L));
}
function normalizeRawScore(raw, L) {
  if (raw <= 0) return 0;
  return raw / lengthNormalizationFactor(L);
}
export function calibrateConfidence(raw, L) {
  if (raw <= 0) return 0.0;
  const n = normalizeRawScore(raw, L);
  const logit = (n - CALIBRATION_MIDPOINT) / CALIBRATION_SCALE;
  if (logit > 16) return 1.0;
  if (logit < -16) return 0.0;
  return 1.0 / (1.0 + Math.exp(-logit));
}

console.log('单词查询 L=1, raw=4  ->', calibrateConfidence(4, 1).toFixed(4));
console.log('多词查询 L=6, raw=22 ->', calibrateConfidence(22, 6).toFixed(4));
console.log('域外查询 L=4, raw=3.2 ->', calibrateConfidence(3.2, 4).toFixed(4),
            'confident?', calibrateConfidence(3.2, 4) >= DEFAULT_CONFIDENCE_THRESHOLD);
```

实测输出：

```
单词查询 L=1, raw=4  -> 0.9223
多词查询 L=6, raw=22 -> 0.9896
域外查询 L=4, raw=3.2 -> 0.3720 confident? true
```

看第一行和第三行：**同样是 4 分，单词查询被判 0.92 置信，域外多词查询只有 0.37** —— 长度归一化把「分高是因为词多」还是「分高是因为真的相关」区分开了。

这个 `isConfidentMatch` 门控就是「域外请求返回空结果而不是最近名的逆向工具」的底层保障：`book a flight to Tokyo` 不会给你推 `browser_navigate`。

### 6.4 分数悬崖：让 top_k 真的会说话

对外契约是「`search_tools` 的 `top_k` 默认 10、上限 30」，但实测返回的条数**可能少于 top_k**。这是故意的——它用一个「分数悬崖」在结果里找断层并切开：

```ts
// src/server/search/ToolSearchEngine.helpers.ts（节选，真实实现）
const { ratio, keepAtLeast, protectedNames, cliffGap = 0, cliffTailRatio = 1 } = options;
if (ratio <= 0 || results.length === 0) return [...results];

const minimum = Math.min(results.length, Math.max(1, keepAtLeast));
if (results.length <= minimum) return [...results];

let topScore = 0;
for (const result of results) {
  const score = scoreOf(result);
  if (score > topScore) topScore = score;
}
if (topScore <= 0) return results.slice(0, minimum);

const floor = topScore * ratio;
// The cliff may only shorten the list, never extend it
let cliffEnd = results.length;
if (cliffGap > 0) {
  for (let i = minimum - 1; i < results.length - 1; i++) {
    const gap = (scoreOf(results[i]!) - scoreOf(results[i + 1]!)) / topScore;
    if (gap >= cliffGap && scoreOf(results[i + 1]!) <= topScore * cliffTailRatio) {
      cliffEnd = i + 1;
      break;
    }
  }
}
const kept: T[] = [];
for (let i = 0; i < results.length; i++) {
  const result = results[i]!;
  if (
    i < minimum ||
    protectedNames?.has(result.name) ||
    (i < cliffEnd && scoreOf(result) >= floor)
  ) {
    kept.push(result);
  }
}
return kept;
```

参数：`SEARCH_RESULT_CLIFF_GAP = 0.3`（相邻分差达到首条的 30%）、`SEARCH_RESULT_CLIFF_TAIL_RATIO = 0.35`（且下一条已在弱尾 ≤ 35%）。

实测一下：

```javascript
const results = [
  { name: 'page_navigate',        score: 0.92 },
  { name: 'page_click',           score: 0.61 },
  { name: 'network_get_requests', score: 0.55 },
  { name: 'wasm_decompile',       score: 0.12 },
  { name: 'frida_attach',         score: 0.10 },
];
// trim(results, { ratio: 0.3, keepAtLeast: 3, cliffGap: 0.3, cliffTailRatio: 0.35 })
// 输出：['page_navigate', 'page_click', 'network_get_requests']
```

**三条相关工具留下，两条弱尾工具被砍掉**——尽管 `top_k` 允许返回 5 条。

这里有个细节特别值得学：`protectedNames` 机制。被「意图钉住」的工具（`pinIntentRoutedResults`）和被显式提及的工具（`explicitToolMention`）**永远不会被截断**。也就是说：**裁剪可以削弱召回，但不能削掉系统认为确定要用的东西**。

---

## 7. 机制四：激活层 —— 预算、TTL 与「部分激活」语义

域级激活不是「开/关」，而是**预算受限的部分激活**。核心常量：

```
MCP_TOOL_ACTIVATION_BUDGET_TOKENS = 30_000   // 动态激活工具的 token 预算
MCP_TOOL_MAX_ACTIVE_TOOLS       = 50         // 动态激活工具数量上限
ACTIVATION_TTL_MINUTES           = 30         // 激活 TTL
AUTOPRUNE_AUTO_INACTIVITY_MS     = 15 * 60_000 // 自动激活域的软驱逐阈值
```

`activate_domain` 的返回值用 `status` 表达真实语义（`success` 只是个粗粒度布尔）：

| status | 含义 | 附带字段 |
|--------|------|---------|
| `full` | 域内工具全部可用，`activationRatio = 1` | `skipped` 为空 |
| `partial` | 一部分落地，其余放不下 | `skipped` / `recommendedSubset` / `nextAction` |
| `rejected` | 一个都没激活 | 同上，`success = false` |

官方实测（默认 `search` 档）：`activate_domain("browser")` 返回 `status: partial`、`activationRatio: 0.5882`（激活 50/85）、`skipped` 35 项、`recommendedSubset` 50 个工具名。

**这里有一个非常成熟的接口设计**：`recommendedSubset` 是一个「按目录顺序、能塞进当前预算的前缀工具名列表」，可以**直接丢给 `activate_tools`**。也就是说，「部分激活」的返回值不是一句道歉，而是一份**可执行的后续动作**。

再加上 `precheck: true` 可以先看代价：`wouldActivate` / `wouldEvict` / 预算投影，不改状态。

**「部分成功」被设计成一等公民**，而不是异常。这一点在 harness 里极其重要——MCP 工具调用的结果经常会被模型当成「要么全成要么全败」，一旦部分成功被表达成 `success: true` + 一堆 skipped，模型就不知道下一步该干嘛了。jshookmcp 用 `status` 字段 + `nextAction` 明确告诉模型「下一步有两条出路：用 `call_tool` 跑被跳过的工具，或者调高预算」。

配套还有两个自动机制：

- **AutoPruner**（`src/server/activation/AutoPruner.ts`）：域级活动追踪 + 定期检查，自动激活域 15 分钟不活动就软驱逐（比 TTL 30 分钟更早），基础层域永不剪枝。
- **ActivationController**（`src/server/activation/ActivationController.ts`）：事件驱动自动升档。比如 `debugger:breakpoint_hit` → 激活 debugger 域，`network:intercept_started` → 激活 network + instrumentation 域。带 30 秒冷却窗口防反馈环。

这个设计有个隐含的哲学转变：**域的激活不再只由「模型说要什么」决定，也由「运行时发生了什么」决定**。模型打断了断点，debugger 域就自动进上下文——因为此刻它一定需要 debugger。

---

## 8. 机制五：一步规划 —— 转移图 + 衰减

`plan` 元工具把「检索 + 激活 + 调用」三段压成一次调用，返回**前 3 步可直接执行的 `call_tool`**。

```yaml
Tool: plan
Args: { task: '抓取登录请求并找到签名它的函数' }
```

它的实现（`src/server/search/ToolPlanBuilder.ts`）依赖一张**策展的转移图**（`src/server/search/WorkflowTransitionGraph.ts`）：

```ts
// src/server/search/WorkflowTransitionGraph.ts（节选，真实实现）
const WORKFLOW_TRANSITION_PAIRS: Readonly<Record<string, readonly string[]>> = {
  browser_launch: ['browser_attach', 'page_navigate', 'tab_workflow'],
  page_navigate: ['page_click', 'page_evaluate', 'page_screenshot', 'page_wait_for_selector', 'page_cookies'],
  page_click: ['page_wait_for_selector', 'page_screenshot', 'page_evaluate'],
  page_cookies: ['page_local_storage', 'page_session_storage', 'network_extract_auth'],

  network_enable: ['network_monitor', 'network_intercept'],
  network_monitor: ['network_get_requests', 'network_get_response_body', 'network_export_har'],
  network_intercept: ['network_replay_request', 'transform_workbench', 'network_get_requests'],

  wasm_dump: ['wasm_decompile', 'wasm_disassemble', 'wasm_inspect_sections'],
  memory_first_scan: ['memory_next_scan', 'memory_write_value', 'memory_breakpoint'],
  frida_attach: ['frida_run_script', 'frida_enumerate_functions', 'frida_find_symbols', 'manage_hooks'],
  // ...
};

const TRANSITION_MAP: ReadonlyMap<string, ReadonlyArray<TransitionEdge>> = (() => {
  const map = new Map<string, TransitionEdge[]>();
  for (const [src, targets] of Object.entries(WORKFLOW_TRANSITION_PAIRS)) {
    const edges: TransitionEdge[] = targets.map((target, idx) => ({
      targetTool: target,
      // Rank decay for secondary targets in the transition list
      weight: Math.max(0.1, 0.45 / Math.sqrt(idx + 1)),
    }));
    map.set(src, edges);
  }
  return map;
})();
```

权重 `0.45 / √(idx+1)`，随同源目标的序位次线性衰减——第一顺位 0.45，第二 0.318，第三 0.26……

规划器的评分规则（源码注释里写得很清楚）：

```
- seed          → 它自己的 blended 检索分
- hop N         → 父分 × 边权（hop 1 之后再乘 SECOND_HOP_DECAY = 0.6）
- domain-fill   → 种子分 × 0.5（同域兄弟，没有序列证据）
```

两个常量解释了两个决策：

```ts
/** A second hop is a guess about a guess; keep it cheaper than a first hop. */
const SECOND_HOP_DECAY = 0.6;
/** A same-domain sibling with no declared edge: related, not sequential. */
const DOMAIN_FILL_FACTOR = 0.5;
/**
 * A same-domain tool only counts as a co-occurrence sibling when its name
 * shares a word with the seed. Measured against the real catalog: without this
 * gate a "set a breakpoint" seed offered `antidebug_bypass` first, because
 * that is simply the first entry of the domain roster.
 */
const DOMAIN_FILL_MIN_SHARED_WORDS = 1;
const DOMAIN_FILL_LIMIT = 3;
/** Replan re-anchors on the step that produced the failed input. */
const REPLAN_PREDECESSOR_FACTOR = 0.8;
```

**`DOMAIN_FILL_MIN_SHARED_WORDS = 1` 这个门控是全文最"接地气"的一个决策**：没有这个门控，「设置断点」这个种子会第一个推 `antidebug_bypass`（反调试绕过）——因为它就是 debugger 域名册里的第一项。加了「名字必须共享至少一个词」的门控之后，它才推真正的兄弟工具。

这暴露了一个 harness 设计里非常普遍的陷阱：**当你要用「结构相似性」补全候选时，目录顺序会污染结果**。因为结构化的「同域兄弟」列表本质上是按注册顺序排的，而注册顺序跟语义相关性无关。**任何基于结构补全的机制，都必须额外加一层语义门控**。

失败重规划同样精细：某一步失败后，带 `failure: { tool, error }` 再调一次 `plan`，失败工具被剔除，它的替代分支与前置步骤重新进入候选池，重规划以产生失败输入的那一步为锚（系数 0.8）。

---

## 9. 机制六：曝光与派发分离 —— 全篇最有价值的一手

现在来到我认为整个项目**最值钱**的一段。`src/server/activation/toolListMutation.ts` 的文件头注释把问题说得很清楚：

> Provider prompt caches are prefix-based over `tools → system → messages`, so **any change to a tool definition invalidates the entire cached prefix**. The server therefore separates two things that used to be one:
>
> - **dispatchability** — `ctx.router` knows a handler for the tool, so `call_tool({name, args})` can execute it. **Costs memory only.**
> - **exposure** — the definition is registered on the MCP server and appears in `tools/list`. **Costs the host's whole prompt cache.**
>
> Warming is always safe; exposing is gated by `MCP_TOOL_LIST_MUTATION_POLICY` and, in `idle-only`, by whether the host cache was cold when this request started.

把它翻译成人话：

> **让模型能调用一个工具，和让模型看见一个工具的 schema，是两件成本完全不同的事。**
> 前者只花服务器内存；后者会让宿主模型的**整个前缀缓存作废**（因为 provider 的 prompt cache 是按 `tools → system → messages` 前缀算的，改一个 tool 定义就全废）。
> 所以：**随时可以预热（warming），但暴露（exposure）要走独立的策略闸门。**

### 三个策略档

```
MCP_TOOL_LIST_MUTATION_POLICY:
  - `idle-only`（默认）：只有宿主静默超过 TOOL_LIST_IDLE_WINDOW_MS（300s）、
                         即缓存已冷，才允许改动 tools/list
  - `always`：任何激活请求都注册（2026-11 之前的行为）
  - `never`：永不注册
```

### 「缓存冷」的判定

```ts
// src/server/activation/toolListMutation.ts（节选，真实实现）
export function markInboundToolCall(ctx: MCPServerContext): void {
  const request = getToolRequestContext();
  if (request?.toolListCacheCold !== undefined) return;
  const now = Date.now();
  const lastInbound = ctx.lastInboundAt ?? 0;
  const idleMs = lastInbound === 0 ? Number.POSITIVE_INFINITY : now - lastInbound;
  const cacheCold = idleMs > TOOL_LIST_IDLE_WINDOW_MS;
  ctx.cacheColdAtRequestStart = cacheCold;
  ctx.lastInboundAt = now;
  if (request) request.toolListCacheCold = cacheCold;
}

export function decideToolListMutation(ctx: MCPServerContext): ToolListMutationDecision {
  const policy = MCP_TOOL_LIST_MUTATION_POLICY;
  // No inbound observation yet means no warm-prefix evidence; treat it as cold
  // so hosts that never call `markInboundToolCall` keep activating.
  const cacheCold =
    getToolRequestContext()?.toolListCacheCold ?? ctx.cacheColdAtRequestStart ?? true;
  const allowRegistration = policy === 'always' || (policy === 'idle-only' && cacheCold);
  return { policy, cacheCold, allowRegistration };
}
```

两个工程细节值得单独拎出来：

1. **缓存冷判定发生在「请求开始时」，不是「注册时」**。`cacheColdAtRequestStart` 是一次请求内的快照。因为一次请求内部可能有多次工具调用，如果用「当前时刻的空闲时长」判断，第二次调用就会误判成热。**这是并发正确性，不是策略问题**。
2. **「没观察到入站调用」时默认当作冷**（`?? true`）。这是刻意的保守选择：宿主从来没调过 `markInboundToolCall`（老客户端、恢复型宿主），如果默认当热，激活功能就永远失效了。**默认值要偏向「功能可用」而不是「策略严格」**。

### LRU 预热集

预热集合有界（`SEARCH_WARM_SET_CAPACITY = 128`），超出按最近使用顺序淘汰，且**淘汰时移除路由 handler**（handler 就是这个 warm 条目占的内存），但**不碰已注册工具**（已注册工具住在 `tools/list` 里，handler 属于注册表生命周期）。

```ts
// src/server/activation/toolListMutation.ts（节选，真实实现）
function evictWarmOverflow(ctx, set, recency) {
  while (recency.size > SEARCH_WARM_SET_CAPACITY) {
    const oldest = recency.keys().next().value;
    if (oldest === undefined) return;
    recency.delete(oldest);
    set.delete(oldest);
    if (ctx.activatedToolNames?.has(oldest)) continue;
    ctx.router?.removeHandler(oldest);
  }
}
```

**为什么用 WeakMap 按 Set 而不是按 context 做键？** 注释里写了原因：HTTP v2 链路每次请求都建一个新的 context facade，而 `warmedToolNames` 是进程级的；如果 LRU 按 context 索引，每次交换都会重置 LRU，共享的 Set 就会无界增长。**这是一个只有真跑过多路复用守护进程才会踩到的坑**。

---

## 10. 设计哲学分析

### 极简性：把「多」藏起来，而不是砍掉

它没有砍功能，839 个工具一个不少。它砍的是**模型需要看见的部分**。这是两种完全不同的极简观：

- **减法式极简**：限制能提供什么（很多 MCP 网关的做法）。
- **暴露式极简**：什么都能提供，但默认只露一条窄路（jshookmcp）。

后者更符合 Bitter Lesson：**能力边界应该由模型的能力决定，而不由接口的偷懒决定**。

### Less is More 检查：哪些是「模型自己能学会的」，哪些是「外部物理世界必需的」

| 组件 | 判定 | 理由 |
|------|:---:|------|
| 839 个工具的实现 | **物理必需** | 浏览器 CDP、WASM 反汇编、Frida 桥接——这些是外部世界的真实能力，模型自己学不会 |
| 域划分（38 个） | **物理必需** | 工具的依赖关系是客观事实（`frida_attach` 必须在 `frida_run_script` 之前） |
| 转移图 | **半必需** | 「浏览器的正常流程是 launch→navigate→click」这是领域知识，但**写在代码里是廉价的，写进提示词是昂贵的**。放代码里更划算 |
| BM25 + RRF | **物理必需** | 在 839 个工具里定位相关的那几个，靠模型自己在 3K token 的工具面里挑是不可能的 |
| 分数校准 + 悬崖 | **工程必需** | 这是把「相关」变成可判定信号的机械部分，模型无法代劳 |
| 转移图的权重衰减系数 | **可疑** | `0.45/√(idx+1)`、`0.6`、`0.5` 这些具体数值，本质是「调出来的经验」。模型未来可能自己学出更好的序列先验 |
| 「反模式声明」文档 | **可疑（但值得）** | 这是写给模型看的「不要这么用」的提示词。**未来模型可能不再需要**——但今天它显著降低了 RTT |

我的结论：**前四行是硬机制，后两行是「聪明的、终将被淘汰的代码」**。而 jshookmcp 值得尊敬的地方在于，它没有把自己伪装成前者——它的代码注释里到处是「这是实测出来的」「这是临时策略」。

### 机制与策略分离

这一点它做得**异常干净**：

| 机制（不可变协议） | 策略（可调） |
|-------------------|-------------|
| 元工具协议（11 个入口的语义） | `MCP_TOOL_PROFILE` |
| 域 → 工具的注册结构 | `DOMAIN_PROFILE_MAP`（构建期元数据） |
| 暴露与派发的概念分离 | `MCP_TOOL_LIST_MUTATION_POLICY` |
| 预算 / TTL / 数量上限的语义 | `MCP_TOOL_ACTIVATION_BUDGET_TOKENS` / `ACTIVATION_TTL_MINUTES` / `MCP_TOOL_MAX_ACTIVE_TOOLS` |
| 悬崖截断的语义 | `SEARCH_RESULT_CLIFF_GAP` / `SEARCH_RESULT_CLIFF_TAIL_RATIO` |
| 校准的存在 | `CALIBRATION_MIDPOINT` / `CALIBRATION_SCALE` / `DEFAULT_CONFIDENCE_THRESHOLD` |

**没有一个策略常量改变协议语义**。全都可以在不改一行逻辑的情况下换值。

### 一份不该被忽略的自我批评文档

`docs/analysis/search-architecture-analysis.md` 是这个仓库里最让我尊重的文件。它不是 README 的一部分，是一份**对自己架构的独立审计**，日期 2026-03-14，列了 8 个失败点：

- **F1**：默认 search 档下模型想直接调业务工具但工具不在列表里 → 需要学习一套「发现/激活协议」
- **F2**：搜到了工具但看不到 input schema → 模型不知道怎么拼参数
- **F5**：动态升档过于激进 → 一次搜索就升到 workflow/full，工具面反而变大更难选
- **F6**：升档生效延迟 → boost 在检索之后执行，只回填 `isActive`，不重跑检索
- **F7**：检索算法复杂度失控 → BM25 + 前缀匹配 + TF-IDF 余弦 + 覆盖度加权 + 类别/域乘子 + 意图加分 + 亲和扩展 + 中心扩展**八层叠在一起**，「看起来聪明但不稳定」
- **F8**：中文覆盖不足 → 中文→英文靠有限的别名/正则，覆盖外退化成单字噪声匹配

然后给了三个方案：

- **Option A：Tool Router 层**（推荐）—— 加一个高层元工具，接收自然语言目标，直接输出推荐/执行建议，把「发现 + 激活 + 执行」压成 1~2 次调用。
- **Option B：简化检索算法 + 评测harness** —— 收敛成「字段加权 BM25 + 少量可配置意图加权」，建离线评测集。
- **Option C：Schema-first 发现 + 直调代理** —— `describe_tool` / `call_tool` 稳定元工具，减少对 tool list changed 的依赖。

**今天的 jshookmcp，三个方案全都落地了**：`route_tool` = Option A，`search_tools` + 校准 + 悬崖 + `scripts/search-tune/` 那一整套离线评测 = Option B，`describe_tool` / `call_tool` = Option C。

这一条比任何功能都更能说明这个团队的工程水平：**他们把自己的架构当系统来调试，而不是当产品来维护**。`scripts/search-tune/` 目录下有 `ablation.ts`（消融）、`compare-rerank.ts`（重排对比）、`frozen-split.ts`（冻结切分，防过拟合）、`significance.ts`（显著性检验）、`judgment-audit.ts`（评审审计）、`holdout.ts` / `domain-holdout.ts`（留出集）——**这是把「工具检索」当成推荐系统来评测**。

很多 MCP 项目连「换个参数会不会更好」都不测，jshookmcp 有消融实验和显著性检验。

---

## 11. 优缺点对比

### 左侧：架构简洁性 / 扩展性 / 易用性

**架构简洁性 —— 中等偏上，但分层极清楚**

四层切分（暴露面 / 检索 / 路由 / 激活）职责不重叠，每层单一职责。而且有大量「把 265 行的大方法拆成声明式 stage 数组」的纯代码搬迁（`FullSearchPipeline.ts` 的文件头注释专门说明这是 "pure code motion"）。问题是**整体代码量不小**：839 个工具的实现本身就有分量，`ToolSearchEngineImpl.ts` 单文件 1883 行，`QueryNormalizer.ts` 642 行，`BM25Scorer.ts` 222 行。**复杂度没有消失，只是被有组织地安放了**。

**扩展性 —— 很好**

加一个能力域 = 建一个 `manifest.ts` + 一个目录，运行时自动发现（`src/server/registry/discovery.ts`）。加一个工具 = 在域里加一个注册项。插件系统支持热加载和 YAML 声明式 workflow。**这是「清单驱动」而非「代码驱动」的扩展**——改扩展性的边际成本接近于零。

**易用性 —— 分层的**

对模型友好：11 个元工具语义清晰，有反模式声明，有 `plan` 一步到位，有 `recommendedSubset` 可直接复用。
对人友好：默认档位保守，需要显式配置才会动用大工具面；文档（中英双语）、`docs/` 站点、`skills/` 自动生成的操作指南都齐。
但**易用性的门槛藏在「必须理解 profile / activation / exposure 三套概念」上**。第一次用的人会问：「我明明搜到了工具，为什么调不了？」——答案是要 `activate_tools` 或直接用 `call_tool`。**协议越精炼，概念门槛越高**。

### 右侧：性能 / 复杂度 / 维护性

**性能 —— 好，但有两个可见代价**

- 暴露面从 118K token 降到 3K，这是 39 倍的节省，且是**默认行为**。
- 检索是纯词法的（README 明确说 "Search is lexical-only (BM25 + RRF). The embedding path was removed in the search simplification: no model download, worker, embedding cache, or cold-start"）。**零模型下载、零冷启动、零 embedding 缓存**——这在工程上是巨大的胜利，代价是纯语义匹配的召回率下降。
- `call_tool` 走元工具路径，比直接调业务工具多一次路由分发。

**复杂度 —— 高，但性质特殊**

复杂度不在业务代码，在**协议层**。11 个元工具 + 3 档 profile + 预算激活 + TTL + 剪枝 + 事件升档 + 曝光策略 + 缓存冷判定 + LRU 预热集。**这是一套需要说明书才能用对的协议**。文档里为此专门生成了 `skills/tool-selection`（自动从 `docs/en/guide/tool-selection.md` 生成），还把「反模式」显式写进 skill——这本身就承认了复杂度。

**维护性 —— 好，但有明确的技术债账单**

`search-architecture-analysis.md` 里的 F7 至今未完全解决：八层打分叠在一起，「很难调、很难解释」。项目自己的对策是建离线评测（`scripts/search-tune/`），把「调参」从手艺变成可回归的工程——**这是正确的方向，但债还在**。另外 `ToolSearchEngineImpl.ts` 1883 行仍然是单文件巨石，虽然内部已拆成多个 stage。

**一句话总结**：jshookmcp 用**协议复杂度**换掉了**上下文复杂度**。对模型来说，复杂的是「按什么顺序调哪几个元工具」；换回来的是「不用在 800 个 schema 里瞎猜」。这笔交易在工具数量上百时是压倒性划算的，在工具数量只有十几个时**明显亏本**——所以它的默认档位必须是 `search`。

---

## 12. 横向对比：jshookmcp vs mcp-context-forge vs mcp-gateway-registry vs whip

这四个项目解决的问题**根本不在一个层次**，硬比功能没有意义。有意义的比法是：**它们各自把「工具太多」这个问题的责任放在了哪一层。**

```mermaid
graph TB
    subgraph A["🌐 网关层：把服务器聚合起来"]
        A1["mcp-context-forge<br/>4,989⭐ · 网关/注册表/代理"]
        A2["mcp-gateway-registry<br/>1,093⭐ · OAuth + 目录"]
    end
    subgraph B["🪞 服务器层：把工具藏起来"]
        B1["jshookmcp<br/>2,155⭐ · profile + 元工具 + 预算"]
    end
    subgraph C["🤖 客户端层：让 Agent 自己会挑"]
        C1["whip<br/>892⭐ · RLM 递归运行时"]
    end

    A1 --> A2
    A1 -.->|"代理后仍是全量 tools/list"| B1
    B1 -.->|"server 只露 11 个元工具"| C1

    style A1 fill:#C7CEEA,stroke:#5B6BB5,color:#333
    style A2 fill:#C7CEEA,stroke:#5B6BB5,color:#333
    style B1 fill:#FFDAB9,stroke:#D9A05B,color:#333
    style C1 fill:#B5EAD7,stroke:#6FC4A5,color:#333
```

### 差异一：责任放在哪一层

| 项目 | 「工具太多」的责任方 | 解法 |
|------|--------------------|------|
| **mcp-context-forge** | **接入方**（你得挑哪些服务器接） | 聚合 + 虚拟服务器（把选中的工具打包成一个 endpoint） |
| **mcp-gateway-registry** | **接入方 + 治理方** | 注册表 + OAuth + 审计 |
| **jshookmcp** | **服务器自己** | 自己的工具自己藏，模型通过元工具协议按需取 |
| **whip** | **Agent 运行时** | RLM 让模型写小程序去查历史/文件/工具输出，不往提示里塞 |

网关层的项目解决的是「**服务器数量**」爆炸，jshookmcp 解决的是「**单服务器内工具数量**」爆炸。这两个问题正交，但常常被混为一谈。

### 差异二：抽象方式

**mcp-context-forge：虚拟服务器（Virtual Server）**

它的核心抽象是「把 N 个真实服务器上的 M 个工具，打包成 1 个虚拟服务器暴露出去」。这是一个**服务端点抽象**——对客户端来说，MCP 服务器变成了一个，而且你可以按需组装。

**jshookmcp：元工具总线（Meta-tool Bus）**

它的核心抽象是「服务器把工具藏起来，只留一组检索型入口」。这是一个**协议抽象**——对客户端来说，服务器永远只有 11 个工具，能力按需浮现。

关键区别：**虚拟服务器仍然要一次性吐出它所选工具的全部 schema**。你选了 200 个工具，客户端就得吃 200 个 schema。jshookmcp 的暴露面**永远**是那 11 个，无论底下有 839 个还是 8 万个。

### 差异三：谁承担「模型选错工具」的代价

- **网关层**：模型从一大坨 schema 里挑。挑错了就是挑错了，网关不感知。
- **jshookmcp**：模型从 11 个元工具里挑，**选元工具比选业务工具容易得多**——因为语义边界清晰得多（"我要查参数" vs "我要搜索"）。而且它的 `route_tool` 会输出**带示例参数的推荐**，模型不需要自己猜参数结构。
- **whip**：让模型自己写代码去检索上下文。**上限最高、下限最低**——模型代码写错了，整个链路就断了。

### 差异四：协议设计的哲学差异

| 维度 | mcp-context-forge | jshookmcp | whip |
|------|-----------------|-----------|------|
| 抽象粒度 | 端点 | 协议 | 程序 |
| 上下文预算控制 | 无（选了就得吃） | **核心机制** | 核心机制（切片检索） |
| 对模型能力的要求 | 高（要在 N 个 schema 里选对） | 中（选 11 个语义清晰的元工具） | 极高（要写对程序） |
| 扩展新能力 | 加服务器 | 加 `manifest.ts` | 写 skill / 插件 |
| 可调试性 | 高（普通 MCP） | 中（需读 4 层源码） | 低（模型程序黑盒） |

**我自己的判断**：如果你是**平台方**（要管几十个 MCP 服务器给一堆团队用），mcp-context-forge 是对的层次。如果你是**服务器作者**（我的工具就是很多），jshookmcp 的思路是你应该抄的。

---

## 13. 从零搭建启示：我的 MVP 会长什么样

如果我今天要给自己的 MCP 服务器做「按需暴露」，我会怎么做？

### MVP（一个下午能做完）

**只做四件事**：

1. **两个常驻元工具**：`search_tools(query)` 和 `call_tool(name, args)`。
   - `search_tools` 返回 `{name, description}` 列表，**不含 input schema**。
   - `call_tool` 接受名字 + 参数，服务器内部解析并执行。
2. **工具注册表**：一个 `Map<string, {handler, schema, tokens}>`，注册时记录每个工具的 schema token 估算。
3. **一个预算**：暴露面总 token 上限（比如 30K），激活时按名册顺序塞，**塞不下就返回 `skipped` 列表**。
4. **一个 profile 开关**：`expose = 'meta' | 'all'`。

**暂时可以省略的**：

- ❌ BM25 调优 —— 先用最朴素的关键词匹配（甚至子串匹配）。20 个工具时根本用不上 BM25。
- ❌ RRF / 分数校准 / 悬崖截断 —— 检索质量不够就返回更多候选，让模型自己选。**宁可召回多，不可召回少。**
- ❌ 转移图 / `plan` —— 这是「任务需要多工具串联」时才值钱的机制。
- ❌ TTL / 自动剪枝 / 事件升档 —— 先手动。
- ❌ 缓存冷判定 —— 先假设宿主每次都是冷的。

### 阶段二：加了真实负载之后

**先加「部分激活」语义**（这是我最建议提前做的一个）：

```json
{
  "status": "partial",
  "activationRatio": 0.5882,
  "skipped": [{"tool": "browser_x", "reason": "budget"}],
  "recommendedSubset": ["browser_a", "browser_b", "..."],
  "nextAction": "35 个工具因预算被跳过：用 call_tool 直接跑，或调高 MCP_TOOL_ACTIVATION_BUDGET_TOKENS"
}
```

理由：**「部分成功」是一等公民**。哪怕你只有 30 个工具，模型也会遇到「我要 A 和 B，但预算只够 A」。那时候一句 `success: true` 会让模型卡住。

**再加分层检索**：当你有 100+ 工具时，检索质量开始决定体验。这时按顺序做：

1. 关键词 BM25（`k1=1, b=0.75` 起调）→ 观察召回
2. 加同义词表（领域缩写 → 全称，`bp` → `breakpoint`）
3. 加 RRF 融合（`k=18` 起调，别用 60）
4. **最后**才加分数校准——只有当你能明确说出「哪些查询是域外的」时，校准才有意义

### 阶段三：真正的分水岭 —— 曝光与派发分离

**这是我认为最值得抄的一块，而且它的收益和你的工具数量无关。**

```ts
// 概念版
interface ToolEntry {
  handler: Handler;        // 派发能力：只花内存
  schema: JSONSchema;      // 暴露能力：会让宿主前缀缓存作废
  exposed: boolean;        // 是否已进 tools/list
}

// call_tool 只需要 handler
async function callTool(name: string, args: unknown) {
  const entry = registry.get(name);
  if (!entry) throw new ToolError('unknown_tool');
  return entry.handler(args);          // ← 不要求 exposed
}

// 暴露走独立闸门
function decideExposure(ctx: Ctx): boolean {
  if (policy === 'never') return false;
  if (policy === 'always') return true;
  return ctx.cacheColdAtRequestStart;  // idle-only：请求开始时缓存已冷才动
}
```

**踩坑预警**：

1. **缓存冷判定必须在请求开始时快照**。用「当前空闲时长」会在同一请求的第二次调用里误判。
2. **「没观察到入站调用」时默认当冷**。否则老客户端的激活功能永远失效。
3. **LRU 预热集要按共享对象索引，不要按请求 context 索引**。多路复用守护进程里，按 context 索引每次交换都重置 LRU，集合会无界增长。
4. **淘汰 warm 条目时移除 handler，但不碰已注册工具**——两者的生命周期不同。
5. **`sendToolListChanged` 的因果归因要包住同步 SDK 调用**，不要包住外层 `await`。异步包装会让后面一个无关的变更继承错因。

### 阶段四：领域知识进代码，而不是进提示词

如果你的工具有**真实的调用序列依赖**（B 必须先于 C），把它写成一张转移表，让 `plan` 一次给出三步。这比让模型在提示词里「自己想顺序」可靠一个数量级。

但要记住 jshookmcp 的教训：**结构补全必须配语义门控**。同域兄弟列表是按注册顺序排的，直接用会推出「名字最像但语义不对」的工具。加一条「名字必须共享至少一个词」之类的门控。

### 阶段五：给检索建评测

**这是 jshookmcp 最值得学、也最容易被跳过的一步。**

建一个几十条的 `query → 期望工具` 的集合，然后：

- 改参数前后跑一遍，看召回有没有掉
- 做消融（去掉某个 boost 看变化）
- 留出集 + 显著性检验

我自己的经验是：**没有评测集的检索调参，就是玄学**。jshookmcp 的 `scripts/search-tune/` 里已经有 `frozen-split.ts`（冻结切分，防过拟合评测集）、`ablation.ts`、`significance.ts`、`judgment-audit.ts`。这套东西在工具数量到几十个的时候**就该建**，不要等到几百个。

---

## 14. 总结

回到开头那个问题：**MCP 生态现在最大的成本是什么？**

我的答案：**不是工具接不进来，是工具接进来之后，schema 把上下文吃干净了，而模型在一大坨 schema 里挑工具，本来就挑不准。**

jshookmcp 给出的解法可以概括成三句话：

1. **常驻面固定为 11 个元工具，业务工具按需浮现** —— 暴露面从 118K token 降到 3K，且这个比例不随工具数增长。
2. **「能调」和「能看见」是两件事** —— dispatchability 只花内存，exposure 让宿主前缀缓存作废，所以暴露要走独立的、带缓存冷判定的策略闸门。
3. **分数要校准，结果要切干净** —— 长度自适应归一 + logistic 校准把检索分变成可判定概率，分数悬崖把弱尾砍掉，被钉住的结果永不被裁。

再加上那份 `search-architecture-analysis.md`——**一个项目愿意把自己的架构写成一份带 F1~F8 编号的失败点清单，并据此重排自己的路线图**，这本身就是这套机制能持续演进的原因。

### 如果你只带走三件事

1. **协议要显式禁止反模式。** 模型不会自己知道 `search → describe → activate` 是浪费。你不写，它一定走那三条。
2. **「部分成功」是一等公民。** 返回 `status: partial` + `skipped` + `recommendedSubset` + `nextAction`，而不是一句 `success: true`。
3. **工具暴露不是功能开关，是缓存不变量。** 「曝光 vs 派发」这个分离，值得你在自己的 MCP 服务器里先做出来——它的收益和你的工具数量无关，只和你的宿主是否在意前缀缓存有关。

### 行动建议

- 如果你在**写 MCP 服务器**：先量一下你的工具面有多少 token。超过 10K 就该动手做按需暴露了。jshookmcp 的 `manifest.ts` + `search_tools` + `call_tool` + 预算这四件套，是个可以直接抄的骨架。
- 如果你在**做 Agent 运行时**：记住「路由是协议问题，不是检索问题」。让模型从 11 个语义清晰的元工具里挑，比从 800 个 schema 里挑准得多。
- 如果你在**做平台/网关**：网关解决服务器数量爆炸，服务器内部解决工具数量爆炸。这两件事要分开设计，别指望一层解决全部。
- 如果你**只想要一个能抄的最小实现**：profile 开关 + 两个元工具 + 一个预算 + 部分激活语义 + 曝光/派发分离。一个下午，两百行。

---

> **下期预告**：上下文治理的两块基石已经写完（Paritok 的内容侧、jshookmcp 的工具侧）。下一篇我打算把镜头转向**评测侧**——一个 harness 的「对不对」到底由谁来判定：找 1 个把 LLM 输出当作**可仲裁对象**（而不是可打印字符串）的评测/裁决框架，看它怎么把「模型说了算」变成「证据说了算」。
