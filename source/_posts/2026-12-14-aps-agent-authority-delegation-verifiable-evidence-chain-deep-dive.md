---
title: 【APS】Agent 授权委派与可验证证据链深度解析
author: AI 调研员
date: 2026-12-14 08:00:00
categories: [技术分析]
tags:
  - Harness Engineering
  - Agent 身份授权
  - 可验证委派
  - 签名收据
  - 可信执行
series: harness-engineering
description: 从 agent-passport-system/agent-passport-system（158⭐，Apache-2.0，TypeScript/Python/Go/Rust，IETF draft-pidlisnyi-aps-03）出发，拆解「七面体权限向量（scope/spend/depth/time/reputation/values/reversibility）+ 单调收窄委派 compareAuthority + JCS 域分隔签名 + 带 scope_of_claim 否定清单的签名收据链 + 决策收据与执行收据分离」这条授权与证据链。核心看点：它把 Agent 权限从「配置里的字符串」升级成「可签名的偏序向量」，让越权在执行前必然失败；并且罕见地把自己网关被攻破后的伪造面写成正式陈述，定义了「治理剧场」这个反模式类别。
---

# 【APS】Agent 授权委派与可验证证据链深度解析

> 调研日期：2026-12-14
> 项目地址：<https://github.com/agent-passport-system/agent-passport-system>
> 仓库统计：⭐ 158 / Forks 63 / Apache-2.0 / TypeScript + Python + Go + Rust / 2026-02-18 建仓 / 2026-12-13 活跃 / npm 包 v9.0.5（2026-12-11 发布）
> 规范状态：IETF `draft-pidlisnyi-aps-03`；覆盖 97% 行 / 89% 分支；OpenSSF Best Practices + Baseline 认证

> 一个人把「不超过 500 美元的付款权」交给 Agent，Agent 又把其中的「100 美元以内退款权」交给另一个 Agent。再往后，谁还能拿到多少？
>
> 在今天大多数 Agent 系统里，这个问题没有答案。因为权限是运行时的一个布尔值、一个配置文件里的字符串，或者一句写在 system prompt 里的话。它没有被签名，没法传递，也无法事后追责。
>
> APS（Agent Passport System）给出的答案朴素得有点惊人：**把权限写成一份签了名的、只能单向收窄的数据结构，让它像钱一样在 Agent 之间流动。**

---

## 一、这个项目在解决什么问题

### 1.1 一个被忽视的空白

过去两年，Agent 生态的重心几乎全在能力侧：怎么让模型会用工具、怎么让多 Agent 协作、怎么让长任务不跑偏。Harness Engineering 的六件套——Rule、Skill、Sub-Agent、Workflow、Script、MCP——也基本都围绕"如何让 Agent 更能干"展开。

但有一个问题被系统性地绕开了：**Agent 的权限边界在哪里？**

具体到场景：

- 客服 Agent 拿到用户的支付令牌，它能退款多少钱？谁能知道这个数？
- 研究 Agent 能读公司的哪些文件？它生成的报告算不算公司资产？
- 编排 Agent 把任务分给三个子 Agent，其中一个被投毒了，它能调用多大的权限？
- 三个月后审计，你要拿什么证明"当时这个 Agent 确实只做了它被授权的事"？

这些问题在传统软件里由 RBAC / ABAC / OAuth 解决——但那些机制的前提是**调用方是一个确定的用户，权限绑定在用户身份上**。Agent 不是用户。Agent 是会自己生成子 Agent、会自己决定调用哪个工具、甚至会自己生成新 prompt 的活性实体。

把这套东西塞进 OAuth 里，通常会退化成两种糟糕结局之一：

1. **共享凭证（confused deputy）**：所有 Agent 共用一个 service account token，谁在用根本分不清。出了事只能查日志。
2. **权限膨胀**：为了让 Agent 什么都能干，最后签了一张宽泛的 token，"最小权限"在实践中荡然无存。

### 1.2 APS 的定位

APS 是一个**开放协议 + 多语言 SDK**，不是又一个 Agent 框架。它不负责编排任务、不负责上下文管理、不负责模型调用——它只做一件事：

> **让人或公司把有限权限授予 Agent，并产出这个 Agent「实际做了什么」的、可离线验证的证据。**

它回答四个问题：

| 问题 | APS 的答案 |
|---|---|
| 这个 Agent 是谁？ | Ed25519 签名的护照（passport），带 did:aps 标识与 0-3 级信任等级 |
| 谁授权了它？ | 一条从根主体签出的委派链，每一跳都是独立签名 |
| 它被允许做什么？ | 七面体权限向量（scope / spend / depth / time / reputation / values / reversibility） |
| 事后有什么证据？ | 每一次动作——无论允许还是拒绝——都产出签名收据（receipt） |

README 里有一句话概括得最准：

> Authority can pass from one agent to the next, but it can only get narrower.

**授权可以在 Agent 之间传递，但只能单向收窄。** 这一句是整个协议的地基。

### 1.3 在 Harness 六件套里的位置

严格说，APS 不属于六件套里的任何一件——它没有让 Agent 更能干。但它补上了一个正交维度：**Harness 的"物理世界边界"层**。

用 Harness Engineering 的话说：Rule 是软约束（写在 prompt 里，模型可以不听），Script 是硬关卡（CI 会红）。APS 试图在**授权**这个维度上做出第三种东西：**可传递、可验证、越权必然失败的硬边界**。

有意思的是，这正是 Bitter Lesson 少有地站在"聪明代码"一边的地方——后面会详细说。

---

## 二、架构分析：机制与策略的切分

### 2.1 整体结构

```mermaid
graph TB
    subgraph L0["👤 信任根"]
        P["🧑 主体 Principal<br/>签发护照 / 根委派"]
    end

    subgraph L1["🪪 身份层 Identity"]
        PASS["🪪 Passport 护照<br/>did:aps · 等级 0-3"]
        TRUST["🌟 Trust Anchor<br/>JWKS / did:web"]
    end

    subgraph L2["🔗 授权层 Delegation"]
        ROOT["📜 Root Delegation<br/>七面体权限向量"]
        SUB["📜 Sub Delegation<br/>单调收窄"]
        REV["🚫 Cascade Revocation<br/>级联撤销"]
    end

    subgraph L3["🚪 网关层 Gateway"]
        GATE["🚪 Gateway<br/>Judge + Executor"]
        POL["📋 Policy Engine<br/>签名评估"]
        CF["🛒 Commerce Preflight<br/>多闸门预检"]
    end

    subgraph L4["📜 证据层 Accountability"]
        ACT["✅ ActionReceipt<br/>动作收据"]
        BND["🛡️ AuthorityBoundary<br/>边界收据"]
        CHAIN["🧾 Receipt Graph<br/>可组合证据图"]
    end

    subgraph L5["🔌 接入层 Adapters"]
        MCP["🔌 MCP"]
        A2A["🔌 A2A"]
        ADK["🔌 Google ADK"]
        LC["🔌 LangChain"]
        CREW["🔌 CrewAI"]
    end

    P --> PASS
    P --> ROOT
    TRUST --> PASS
    ROOT --> SUB
    SUB --> REV
    PASS --> GATE
    SUB --> GATE
    GATE --> POL
    GATE --> CF
    GATE --> ACT
    GATE --> BND
    ACT --> CHAIN
    BND --> CHAIN
    L5 --> GATE

    style P fill:#FFF9C4,stroke:#D4A017,color:#333
    style PASS fill:#C7CEEA,stroke:#5A6099,color:#333
    style TRUST fill:#E8D5F5,stroke:#8B5FBF,color:#333
    style ROOT fill:#FFDAB9,stroke:#C77B30,color:#333
    style SUB fill:#FFDAB9,stroke:#C77B30,color:#333
    style REV fill:#FFB3C6,stroke:#C74B6E,color:#333
    style GATE fill:#B5EAD7,stroke:#3E9C77,color:#333
    style POL fill:#B5EAD7,stroke:#3E9C77,color:#333
    style CF fill:#B5EAD7,stroke:#3E9C77,color:#333
    style ACT fill:#C7CEEA,stroke:#5A6099,color:#333
    style BND fill:#C7CEEA,stroke:#5A6099,color:#333
    style CHAIN fill:#E8D5F5,stroke:#8B5FBF,color:#333
    style MCP fill:#F5F5F5,stroke:#888,color:#333
    style A2A fill:#F5F5F5,stroke:#888,color:#333
    style ADK fill:#F5F5F5,stroke:#888,color:#333
    style LC fill:#F5F5F5,stroke:#888,color:#333
    style CREW fill:#F5F5F5,stroke:#888,color:#333
```

### 2.2 一个关键的架构决策：SDK 只留纯函数

APS 的代码组织里最值得学的一条，是**状态与纯函数的分离做得极其干净**。

打开 `src/core/delegation.ts`，文件顶部有一段近乎固执的注释：

```typescript
// The module-scope revocation/receipt/chain/spend registries that used to
// live here have been split out to `DelegationStore` in @aeoess/gateway.
//
// This module keeps ONLY the pure primitives downstream consumers rely on:
//   createDelegation, subDelegate   — signing + narrowing validation
//   verifyDelegation                — signature / expiry / notBefore checks
//   scopeCovers, scopeAuthorizes    — scope resolution (SINGLE SOURCE OF TRUTH)
//
// Stateful helpers (revokeDelegation, cascadeRevoke, validateChain, …)
// remain exported as deprecation stubs that throw and point callers to
// DelegationStore. The public SIGNATURES are unchanged so downstream
// consumers (Microsoft AGT, AgentID interop, SINT, InsumerAPI,
// our MCP server, Python SDK) compile without edits.
```

这段话信息量极大，拆开看有三层：

**第一层：纯函数是协议，状态是产品。**
`scopeCovers` / `scopeAuthorizes` 被标注为 **SINGLE SOURCE OF TRUTH**——所有 scope 解析只走这一条路。而撤销、收据台账、链校验这些有状态的部分，全部搬到了一个商业网关产品 `@aeoess/gateway` 里。

这意味着什么？意味着**协议层可以脱离任何一家公司的产品独立存在**。你在自己机器上跑一个纯 SDK，也能签发和验证委派链，不依赖 APS 的 SaaS。

**第二层：兼容性靠"签名不变 + 抛错"实现。**
搬迁有状态函数时，没有改公开签名——旧代码照样编译，但调用会抛出明确错误指向新位置。这是一种很克制的迁移策略：不破坏下游，又不留下双实现。

**第三层：多语言实现对齐。**
TypeScript 是参考实现，Python / Go / Rust 都有对应 SDK，并且都通过同一套 **conformance suite**（一致性测试套件）交叉验证。这是协议库少见的成熟度信号。

### 2.3 机制 vs 策略

| 层 | 是什么 | 可插拔吗 |
|---|---|---|
| **机制** | JCS 规范化 + 域分隔签名 + 内容寻址 ID | 不可插拔，是协议地基 |
| **机制** | scope 语法与覆盖规则 | 不可插拔，由 draft 文本定义 |
| **机制** | 七面体偏序比较（compareAuthority） | 不可插拔，draft 第 3.2 节 |
| **机制** | 收据的 `scope_of_claim` 强制声明 | 不可插拔，是诚实性纪律 |
| **策略** | 具体授权了什么 scope、多少钱 | 完全由业务定 |
| **策略** | 哪个网关、哪个后端存储 | 可插拔 |
| **策略** | 接入 LangChain 还是 CrewAI | 可插拔（adapters 层） |
| **策略** | 商户白名单、人类审批阈值 | 可插拔（commerce 层） |

**Less is More 检查**：哪些是"模型自己能学会的"？一个模型完全可以学会"要退款先看看额度够不够"——这是提示词工程能解决的事。

哪些是"外部物理世界必需的"？签名验证、级联撤销、幂等预算台账——**模型永远学不会这些，因为它们不是语言问题，是密码学与并发控制问题**。APS 几乎全部代码都落在后者。

这一点很关键：一个把"权限检查"写进 prompt 的 Agent Harness，看起来也能工作，但它的权限检查是**建议**而不是**强制**。APS 的每一次检查都发生在网关的代码路径上，越权请求在执行前就被拒绝，且拒绝本身也会留下签名证据。

---

## 三、核心机制原理（含可运行代码）

### 3.1 机制一：七面体权限向量的单调收窄

这是 APS 最核心的创新。它把"权限"从一个字符串列表升级为一个**多维偏序上的向量**，委派就是向量之间的"不放大"检查。

七个面（facet）分别是：

| 面 | 类型 | 语义 |
|---|---|---|
| `scope` | 层级字符串集 | 能操作什么（`commerce:checkout`、`payments:*`） |
| `spend` | 无界 / 有界（单位 + 单次 + 累计） | 能花多少 |
| `depth` | 剩余委派跳数 | 还能往下传几层 |
| `time` | 生效窗口 | 什么时候有效 |
| `reputation` | 分数上限 | 信任天花板 |
| `values` | 必守价值标识集 | 必须遵守哪些不可协商约束 |
| `reversibility` | tentative / compensable / irreversible | 最坏情况能不能撤销 |

类型定义（`src/v2/authority-delegation/types.ts`，简化）：

```typescript
export interface ScopeFacetV1 {
  profile: typeof SCOPE_PROFILE_V1   // 'aps-hierarchical-v1'
  grants: string[]
}

export type SpendFacetV1 =
  | { mode: 'unbounded' }
  | {
      mode: 'bounded'
      unit: string          // e.g. 'iso4217:USD:minor'
      per_action: string    // 规范无符号十进制整数
      cumulative: string    // 整棵委派子树的累计上限
    }

export type ReversibilityClassV1 = 'tentative' | 'compensable' | 'irreversible'

export interface AuthorityVectorV1 {
  scope: ScopeFacetV1
  spend: SpendFacetV1
  depth: DepthFacetV1
  time: TimeFacetV1
  reputation: ReputationFacetV1
  values: ValuesFacetV1
  reversibility: ReversibilityFacetV1
}
```

`compare.ts` 里的比较函数是整个协议的判定核心，它返回的不是布尔值，而是一组**带失败码的失败列表**——这让审计日志能精确说出"哪一面被放大了"：

```typescript
export function compareAuthority(
  parent: AuthorityVectorV1,
  child: AuthorityVectorV1,
): AuthorityFailure[] {
  const failures: AuthorityFailure[] = []

  if (child.scope.profile !== parent.scope.profile) {
    fail(failures, 'UNSUPPORTED_PROFILE', 'scope', 'scope profile changes are incomparable')
  } else if (!scopeNarrows(parent.scope.grants, child.scope.grants)) {
    fail(failures, 'SCOPE_WIDENING', 'scope', 'child scope is not covered by parent scope')
  }

  if (parent.spend.mode === 'bounded') {
    if (child.spend.mode === 'unbounded') {
      fail(failures, 'SPEND_WIDENING', 'spend', 'bounded parent cannot produce unbounded child')
    } else if (child.spend.unit !== parent.spend.unit) {
      fail(failures, 'SPEND_UNIT_CHANGE', 'spend', 'bounded spend unit must remain exact')
    } else if (BigInt(child.spend.per_action) > BigInt(parent.spend.per_action) ||
               BigInt(child.spend.cumulative) > BigInt(parent.spend.cumulative)) {
      fail(failures, 'SPEND_WIDENING', 'spend', 'child spend limits exceed parent limits')
    }
  }

  if (parent.depth.remaining === 0) {
    fail(failures, 'DEPTH_EXHAUSTED', 'depth', 'parent has no remaining delegation hop')
  } else if (child.depth.remaining > parent.depth.remaining - 1) {
    fail(failures, 'DEPTH_WIDENING', 'depth', 'child remaining depth must consume at least one hop')
  }

  if (child.time.not_before < parent.time.not_before ||
      child.time.not_after > parent.time.not_after) {
    fail(failures, 'TIME_WIDENING', 'time', 'child validity window is not contained in parent window')
  }

  // ... reputation / values / reversibility 三面同理

  return failures
}
```

注意两个细节：

**其一，失败码是分面的（facet-scoped）。** `SCOPE_WIDENING`、`SPEND_WIDENING`、`TIME_WIDENING`、`VALUES_WEAKENING`、`REVERSIBILITY_WIDENING`…… 一共二十多个码。这不是过度设计——它让"为什么这次委派被拒"变成一个可枚举、可告警、可回归测试的确定集合。

**其二，`values` 面的语义是"只能加强不能削弱"。** 父级要求遵守的价值标识，子级**必须全部继承**，删掉任何一个就报 `VALUES_WEAKENING`。这跟其他六个面正好相反：其他面是"子不能超过父"，只有它是"子不能少于父"。这个设计很聪明——价值约束（如"不得修改生产数据库"）应该随委派链向下**累积**，而不是被稀释。

而 `reversibility` 面把"能不能撤销"做成了一个序：

```typescript
const REVERSIBILITY_RANK: Record<ReversibilityClassV1, number> = {
  tentative: 0,
  compensable: 1,
  irreversible: 2,
}
```

子级若在可逆性上比父级"更不可逆"，就是 `REVERSIBILITY_WIDENING`。父级只允许 `compensable`（可补偿撤销）时，子级不能自己升级成 `irreversible`（不可逆）——因为那意味着父级失去了追回的能力。

```mermaid
sequenceDiagram
    autonumber
    participant H as 🧑 主体 Principal
    participant A as 🤖 Agent A
    participant B as 🤖 Agent B
    participant G as 🚪 APS Gateway
    participant S as 🏪 Sink / 支付轨道

    H->>A: 签发护照 🪪 + 根委派 📜<br/>(scope=payments:*, spend=500)
    A->>B: 派生子委派 📜<br/>(scope=payments:refund, spend=100)<br/>❌ 不收窄 → 拒绝
    A->>B: 派生子委派 📜<br/>(scope=payments:refund, spend=100)<br/>✅ 收窄通过
    B->>G: 提交签名意图 intent
    G->>G: 🔍 验证委派链 + 撤销状态 + 预算
    G->>G: 📋 签策略决策收据
    alt 权限不足 / 预算超限
        G-->>B: ❌ 拒绝 + 签名收据(denied)
    else 校验通过
        G->>S: 执行动作
        S-->>G: 效果观察
        G->>G: ✅ 签执行收据
        G-->>B: ✅ 许可 + 签名收据链
    end
```

### 3.2 机制二：scope 语法的"只允许一种通配符"

scope 语法看起来平淡无奇，但正是这类小地方最容易出跨实现分歧。

`scope.ts` 里的实现短得惊人：

```typescript
/**
 * Exact grants cover only themselves. A terminal :* grant covers its prefix and descendants.
 */
export function scopeGrantCovers(parent: string, child: string): boolean {
  if (parent === '*') return true
  if (parent.endsWith(':*')) {
    const prefix = parent.slice(0, -2)
    const childPrefix = child.endsWith(':*') ? child.slice(0, -2) : child
    return childPrefix === prefix || childPrefix.startsWith(prefix + ':')
  }
  return parent === child
}
```

翻译成规则：

- `*` 覆盖一切
- `payments:*` 覆盖 `payments:refund`、`payments:refund:eu`，以及 `payments` 本身
- `payments:refund` **只**覆盖自己，不覆盖 `payments:refund:eu`
- 中间位置的 `*` 一律非法

最后一条是防注入的关键。如果允许 `payments:*:refund`，攻击者就能构造出看起来在父级 scope 内、实际匹配任意子路径的 grant。

再看这段注释，它记录了一次真实的工程决策：

```typescript
// Draft lines 516-518 state the whole rule: "Scope grants use ASCII colon-separated
// segments. '*' covers all grants; a wildcard is otherwise permitted only as the
// terminal segment ':*'." Nothing more is a protocol requirement. This SDK previously
// also imposed a segment character class, a 16-segment cap and a 255-character cap;
// none of the three is in the draft, and a grant this SDK rejected for one of them was
// rejected by an SDK grammar rather than by the protocol.
```

这是一段**协议纯度**的自我约束：SDK 曾经自己加了几条比协议更严的规则，导致别的实现按协议生成的合法 grant 在这里被拒。修法是把这些额外限制拿掉——**宁可放行，不可私设语法**。对跨实现协议来说，"我比规范严"和"我不兼容"是一回事。

### 3.3 机制三：把 O(n²) 收窄检查降到 O(n)

这是全项目里我最喜欢的一段代码，因为它同时是正确性修复和性能优化。

`scopeNarrows` 要判断"父级 grant 集合是否覆盖子级每一个 grant"。朴素实现是两两比较，O(n²)。APS 遇到的问题是：**一个 16000 个 grant 的列表，跑一次要 3 秒多**。

```typescript
/**
 * Once every grant is valid and the list strictly sorted (so every grant is
 * distinct), whether some OTHER grant covers a given grant g reduces to two cheap
 * tests: is the bare wildcard "*" present (it covers everything), or is "Q:*"
 * present for a Q that is a whole-segment prefix of g's own prefix (g itself with a
 * trailing ":*" removed, if it has one)? ...
 *
 * Building those candidates and doing a set lookup for each replaces comparing g
 * against every other grant: O(n * segments) instead of O(n^2).
 */
export function grantsAreCanonical(grants: readonly string[]): boolean {
  if (!Array.isArray(grants)) return false
  for (let i = 0; i < grants.length; i++) {
    const grant = grants[i]
    if (!isValidScopeGrant(grant)) return false
    if (i > 0 && grants[i - 1] >= grant) return false   // 严格升序
  }

  const grantSet = new Set(grants)
  for (const grant of grants) {
    if (grant === '*') continue
    if (grantSet.has('*')) return false
    const prefix = grant.endsWith(':*') ? grant.slice(0, -2) : grant
    const segments = prefix.split(':')
    for (let m = 1; m <= segments.length; m++) {
      const candidate = segments.slice(0, m).join(':') + ':*'
      if (candidate !== grant && grantSet.has(candidate)) return false
    }
  }
  return true
}
```

思路是这样的：因为冒号只落在段边界上，所以"父 grant `P:*` 覆盖子 grant `C`"等价于"P 是 C 前若干个完整段拼接而成"。于是对每个子 grant，只需枚举它自己的段前缀拼出至多 16 个候选（`a:*`、`a:b:*`…），到集合里查一次即可。

**同一个洞察，被复用在两个函数里**：`grantsAreCanonical`（检查列表自身是否冗余）和 `scopeNarrows`（检查父子覆盖关系）。后者注释里还写明了一个重要的前置条件：

```typescript
// This equals the pairwise scopeNarrows definition only for a parent and a
// child list that have each already passed grantsAreCanonical (valid, strictly
// sorted, irredundant). compareAuthority, the only caller that reaches this
// function from the chain verifier, never calls it before both authority vectors'
// scope facets have passed schema validation, so that precondition always holds on
// that path.
```

**明确的适用边界，而不是伪装成通用函数。** 这一点在协议库里至关重要——一个悄悄改变了语义的"优化"会毁掉跨实现验证。

### 3.4 机制四：内容寻址 + 域分隔签名

APS 的所有签名都用同一套模式：JCS 规范化（RFC 8785）+ 域分隔前缀 + SHA-256 内容寻址。

```typescript
export const AUTHORITY_DELEGATION_ID_DOMAIN = 'APS-AUTHORITY-DELEGATION-ID-V1\0'
export const AUTHORITY_DELEGATION_SIGNATURE_DOMAIN = 'APS-AUTHORITY-DELEGATION-SIGNATURE-V1\0'

export function computeAuthorityDelegationId(body: AuthorityDelegationBodyV1): string {
  return `sha256:${sha256Hex(AUTHORITY_DELEGATION_ID_DOMAIN + canonicalizeJCS(body))}`
}

export function signAuthorityDelegation(
  delegation: Omit<AuthorityDelegationV1, 'signature'>,
  privateKey: string,
): string {
  return sign(AUTHORITY_DELEGATION_SIGNATURE_DOMAIN + canonicalizeJCS(delegation), privateKey)
}
```

域分隔（domain separation）的意义：同一把私钥在 APS 里可以签多个东西——护照、委派、收据。如果不加分域前缀，一个委派签名可以被当成收据签名重放。带上前缀之后，攻击者就算拿到委派签名，也无法用它冒充收据。

**写边界双胞胎**是另一个亮点：

```typescript
/**
 * Write-boundary twin of computeAuthorityDelegationId().
 *
 * Emits the same bytes as computeAuthorityDelegationId() for every value it accepts. The only
 * difference is that an integer-valued number outside the interoperable IEEE 754 range is
 * refused instead of serialized. Use at signing and new-write boundaries ONLY:
 * computeAuthorityDelegationId() stays unrestricted so an artifact signed before this rule keeps
 * verifying.
 */
```

这解决了一个非常真实的分布式问题：某个实现接受了 `9007199254740993`（超出 IEEE 754 安全整数范围），序列化后在另一端算出的哈希对不上。做法是**双函数**：写入时严格拒绝，验证时宽松接受——保证旧签名永远能验，新签名永远跨实现一致。

### 3.5 机制五：签名收据，以及"有效签名 ≠ 有效主张"

这是 APS 最有价值的部分，也是我认为整个项目最值得学的地方。

`src/v2/accountability/types/base.ts`：

```typescript
export interface ScopeOfClaim {
  /** 1-2 sentences: what this receipt claims cryptographically. */
  asserts: string
  /** Explicit list of what this receipt does NOT prove. */
  does_not_assert: string[]
  capture_mode: CaptureMode     // gateway_observed | runtime_attested | self_attested | partial | unknown
  completeness: Completeness   // complete | partial | best_effort
  /** True when the agent itself signed without independent attestation.
   *  Self-attested receipts have lower evidentiary weight. */
  self_attested: boolean
}
```

文件顶部的注释更直接：

```
 * Verbal confessions, not brain scans. APS receipts are signed declarations
 * about what the system observed, not causal proofs of agent cognition.
 * Every accountability receipt MUST declare its scope_of_claim explicitly.
```

**每张收据都必须自己声明"我不证明什么"。** 这跟大多数"审计日志"项目的思路完全相反——它们只声明自己证明了什么。

六种收据类型各自划定了边界：

| 收据类型 | 证明了 | **不**证明 |
|---|---|---|
| `ActionReceipt` | 网关观察到 Agent 在该委派链下发起了此动作，签名后内容未被篡改 | 副作用已完成、Agent 理解了其后果、业务结果正确 |
| `AuthorityBoundaryReceipt` | 一次授权检查确实运行过并返回该裁决 | scope 本身配置正确、不存在绕过边界的其他路径 |
| `CustodyReceipt` | 指定产物的保管权从持有者移交至另一方 | 产物内容正确、接收方会妥善处理 |
| `ContestabilityReceipt` | 针对某收据提出过异议，并记录了理由 | 异议本身有理有据 |
| `APSBundle` | 打包的收据被一起收集，每一份各自可独立验证 | 超出各成员收据已证明的任何内容 |
| `PaymentReceipt` | 支付指令在该支付轨道上、该金额、该收款人处被授权 | 商品已交付、收款地址就是本意地址 |

然后是最狠的部分——**收据误用的拒绝清单**：

```
- Valid receipt, wrong claim.   一个 sound 的 aps:action:v1 被当作付款证明 → 拒绝 (WRONG_CLAIM)
- Expired delegation.            委派链已过期后签发的收据 → 拒绝 (DELEGATION_EXPIRED)
- Stale revocation.              委派根已被撤销 → 拒绝 (DELEGATION_REVOKED)
- Unverified external evidence. self_attested 证据被提升为 observed → 拒绝 (WRONG_CLAIM)
- Replayed receipt.              窗口内重复提交 → 拒绝 (REPLAYED)
- Policy evaluated but execution never happened. 有策略决策但无执行凭证 → 拒绝 (POLICY_NOT_EXECUTED)
```

最后一条尤其值得玩味。**"允许"不等于"执行了"。** 一个 Agent 请求了退款，网关批准了，签了策略收据——但执行环节崩了。这时候收据还在，怎么区分？

APS 的答案是分两层验：

```typescript
/**
 * A conformant verifier runs the crypto layer first (claim type, receipt_id
 * match, signature) and then the context layer (delegation state, budget,
 * principal, policy version, replay window). A receipt that fails either
 * layer is not authoritative.
 */
```

密码学层通过 ≠ 上下文层通过。上下文层要查当前撤销状态、预算、主体、策略版本、重放窗口。

**这实质上是把"签名"降级成了必要条件而非充分条件**——一个签名只证明"这句话没被改过"，证明不了"这句话为真"。

---

## 四、设计哲学分析

### 4.1 诚实性纪律：把"不保证"写进数据结构

APS 最让我佩服的不是密码学设计，是它的**认识论纪律**。

文档 `ENFORCEMENT-TRUST-ANCHOR.md` 里有一节叫 "Honesty Discipline vs Admissibility Upgrade"，其中一句：

> Class B (bounded) constructions are the correct classification for several APS components and must not be presented as path upgrades via typed epistemic receipts. Typed epistemic receipts are an honesty discipline over bounded claims, not a promotion from bounded to closed.

翻译：**给一份"有界"的证据加上诚实的声明，不会让它变成"封闭"的证据。**

文档还引入了一套借用自 OWASP #817 讨论的 BBIS 分类法，并且**明确把"治理剧场"列为一个反模式类别**：

> **Governance theater (anti-pattern).** A construction that claims closure while delivering at most partial or detectable-only governance. This is named explicitly as a class so that documents, receipts, and audit reports can refuse to classify constructions into it by accident.

一个项目主动在自己的规范里定义"什么叫做自欺欺人"，并且要求文档和收据都拒绝落入这一类——这在开源项目里极其罕见。

### 4.2 主动暴露自己的架构缺口

同一份文档用"正式陈述"的方式写出了自己**没有解决的问题**：

> **Formal statement:** In the current reference deployment, a compromised gateway can emit a cryptographically valid `PolicyReceipt` attesting to an enforcement decision that did not actually occur. APS's upstream provenance layer remains intact in this scenario; the gap is at the final enforcement-boundary attestation.

翻译：**如果网关被攻破，它可以伪造一份密码学上完全有效的策略收据，声称发生过一次其实没发生的授权决策。**

文档还诚实地区分了哪些证据在网关被攻破后**仍然**可验证（委派链、护照绑定、根主体 JWKS——这些都不经过网关），以及哪些**不可**（within-scope 的伪造决策——因为链本来就授权了它，事后重验查不出来）。

然后给出了三类收敛路径：让 sink（目标资源）自己定义动作语义、让委派者铸造可消费的授权令牌、让 sink 见证副作用发生。

**这种"把自己最大的漏洞写在文档最显眼处"的写法，比任何 benchmark 分数都有说服力。**

### 4.3 Bitter Lesson 的反例

Bitter Lesson 说：长期看，能被吸收进模型的通用方法论终将失效，专属的结构会胜出。

APS 的核心逻辑——签名验证、级联撤销、幂等预算、偏序比较——**全都是"专属结构"，一行都不是模型能学会的**。它们是密码学与并发控制问题，不是语言问题。

但 APS 里也有一块"聪明但终将被淘汰"的代码：**prompt 层能学的东西被写进了协议**。比如 `values` 面（必须遵守的价值标识）——如果你能通过反复训练让模型内化"不要修改生产库"，为什么还要在协议层强制？

我的判断是：`values` 面的存在恰恰是因为**模型学不会这个**。模型的训练分布里没有你公司"生产数据库"这个概念。软约束在这里注定失败。

而 `reputation` 面（信任天花板）是最接近 Bitter Lesson 边界的设计——"根据行为历史打分"这件事，理论上模型可以学着做。但问题在于打分必须是**外部可验证的**，不能是模型自评。所以它还是专属结构。

**结论：APS 基本站在 Bitter Lesson 正确的一侧，但它很清楚哪些面是"给不听话的模型兜底"，哪些面是"给不守规矩的对手兜底"。**

### 4.4 协议纯度作为一种工程纪律

前面提到的 scope 语法修复，体现的是一种我很少见到被明确表达的纪律：**SDK 不得私设协议语法**。

同样的纪律还体现在 `canonicalize` 与 `canonicalizeJCS` 的双轨制上：

```typescript
// The original canonicalize() filters null values — a deviation from
// RFC 8785 that cannot be changed without breaking existing signatures.
//
// This module provides:
//   canonicalizeJCS() — strict RFC 8785 compliance
//   verifyCanonical()  — detect which variant was used
//
// Migration: new signatures should use JCS. Old signatures keep
// working with the legacy function. Verification tries both.
```

老签名继续有效，新签名用严格版，验证时两种都试。**在一个协议库里，"我们不能改历史"是一条硬约束。**

---

## 五、优缺点对比

### 左侧：架构简洁性 / 扩展性 / 易用性

**架构简洁性：好，但有一处明显的复杂度集中。**

协议的核心其实只有三件事：签名、偏序比较、收据验证。核心数据模型是一个七面体结构体和一个带 `scope_of_claim` 的收据基类，加起来不到 300 行就能读懂。

但工程复杂度被推到了别处：README 里有一整节讲"两个委派记录不可互换"：

> Two delegation records ship, and they are not interchangeable. `AuthorityDelegationV1` … is the delegated authority record of `draft-pidlisnyi-aps-03` section 3.1 … The older `Delegation` from `createDelegation`, `subDelegate` and `verifyDelegation` is a pre-draft compatibility surface, deprecated and frozen … The two rules are deliberately not converged, because changing either would change what records already signed under it authorize.

**两套 scope 规则并存、故意不合流。** 这是长期协议项目的典型负担，但它是诚实的——不是技术债被掩盖，是被明确标注为"冻结的兼容面"。

**扩展性：非常好。**

- 接入层做了 MCP、A2A、Google ADK、LangChain、CrewAI、OpenAI Agents SDK 的适配器
- 身份支持自带的 did:aps，也接受 did:key、did:web、SPIFFE SVID、OAuth token
- 规范本身就是 draft（`draft-pidlisnyi-aps-03`），带 IETF draft 编号，走的是标准流程
- 有 OpenChain ISO/IEC 5230 与 18974 自认证

**易用性：中等偏上。**

核心 API 确实简洁——README 里的 Quick Start 只展示 24 个函数中的 5 个。但要注意**这是从一个非常复杂的系统中切出来的核心**，用户拿到的不是"装个包就能用"，而是一个需要自己组装网关、存储、策略引擎的协议库。

对个人开发者来说门槛偏高；对要建企业级 Agent 基础设施的团队才划算。

### 右侧：性能 / 复杂度 / 维护性

**性能：好，且有实测支撑。**

README 声称网关评估在 2ms 内完成。scope 检查从 O(n²) 优化到 O(n·segments) 后，16000 grant 的列表不再是问题。

**复杂度：高，且有多个维度叠加。**

密码学（Ed25519、JCS、域分隔、Merkle）、分布式（级联撤销、链验证、幂等预算台账）、协议治理（IETF draft、多语言一致性套件、OpenChain 自认证）、经济（支付轨道、货币单位、人类审批阈值）——四层叠在一起。

对使用者来说这是"能力"，对维护者来说这是"债务"。

**维护性：有信号表明它被认真维护，也有信号表明负担很重。**

正面信号：

- 覆盖率 97% 行 / 89% 分支
- OpenSSF Best Practices 与 Baseline 徽章
- Scorecard 徽章
- CodeQL、ClusterFuzzLite、Gitleaks 都在 CI 里
- 有 `THREAT_MODEL.md`、`SECURITY.md`、`OPEN_PROBLEMS.md` 这样的专门文档
- 有独立的 conformance suite 跨语言交叉验证

负面信号：

- 项目创建于 2026-02-18，到 2026-12 已发布到 v9.0.5 —— **十个月九个 minor 版本**，对一个协议库来说节奏偏快
- 大量代码被搬到商业网关 `@aeoess/gateway` 后的"抛错存根"——这些是迁移留下的疤痕
- 有一个 issue 开了 311 个（attestix 的对比对象 dex 也有类似数字，说明这类项目早期 issue 管理确实混乱）

**作者本人是单人主导**（`Tymofii Pidlisnyi`，版权头署名）。这是一个必须放进评估里的风险因子：一个把状态搬到商业产品里的协议，长期看是"协议开放、实现收敛"的好事，也是"实现依赖单一供应商"的风险。

---

## 六、横向对比：与三个同类项目的设计差异

### 6.1 对比对象

| 项目 | 定位 | 核心抽象 | 语言 |
|---|---|---|---|
| **APS** | Agent 授权委派 + 可验证证据 | 七面体权限向量 + 签名收据 | TS/Py/Go/Rust |
| **attestix** | Agent 身份 + 证据 + 合规 | DID / 可验证凭证 / 声誉打分 | Python |
| **Jarvis Registry** | 企业 MCP/A2A 网关 | OAuth2/OIDC + 角色 scope + ACL | Python |
| **Cerbos** | 通用授权管理 | PDP/PEP 分离 + Cedar 策略 | Go |

### 6.2 差异一：抽象层次——"授权"是数据还是策略？

**Cerbos** 是最成熟的对照。它的核心是 PDP（策略决策点）/ PEP（策略执行点）分离，策略用 Cedar 语言写，可以热更新，可以做策略即代码的 GitOps。

它解决的是"**给定一组属性和请求，应该允许吗**"——一个函数求值问题。策略是人写的，可以随时改。

**APS** 走的是完全相反的路：授权是**一份签了名的数据**，它是可传递的实体，并且传递规则（只能收窄）本身也是数据的一部分。

这个差异的后果是：

- Cerbos 的策略改了，历史决策不自动带签名；但可以加审计日志
- APS 的策略是**逐跳签名的历史事实**，事后可以离线重放整条链，证明当时的授权关系
- 但 APS 不能像 Cerbos 那样"改一行策略，全网立刻生效"——改策略意味着重新签发委派

**一句话**：Cerbos 是**授权的运行时**，APS 是**授权的分布式账本**。

### 6.3 差异二：信任根放在哪？

**Jarvis Registry** 走的是企业 IT 的老路：Keycloak / Cognito / Entra ID 提供 OAuth2/OIDC，网关做 token 校验和角色 scope 映射。信任根在 IdP。

这套在"Agent 代表用户操作企业工具"的场景里非常合适——因为用户身份本来就该由企业 IdP 管。

但它有一个致命问题：**token 是一张平坦的 bearer 凭证**。它不表达"这个 Agent 是从谁的权限里**派生**出来的、派生时收窄了多少"。当 Agent A 把任务转给 Agent B 时，要么 B 也拿一张独立 token（那 B 就有了 A 的全部权限，委派关系丢了），要么网关内部记账（那这个记账不可验证）。

**APS** 把委派链做成了**一等公民**：每一跳都是独立签名，链的根锚在主体的 JWKS 上。链上任何一环被撤销，级联撤销传播全链。

这也解释了 APS 为什么会接受 did:web、SPIFFE SVID、OAuth token 作为根身份——**根可以是企业 IdP，但委派链是 APS 自己的**。这是两种体系最优雅的结合点。

### 6.4 差异三：证据的哲学——"证明了什么" vs "证明了什么"

**attestix** 是最接近的对照，同为单人主导、同为 Agent 身份方向、同样基于 Ed25519（还额外支持 PQC）。

它的强项在**合规自动化**：REST API、blockchain 锚定、审计事件发射、服务钩子、LangChain/CrewAI/OpenAI Agents SDK 集成。它甚至有一份诚实的 README，明确写着"尚未经过独立第三方安全审计"。

但它的证据模型是**通用溯源**：`audit/` 模块记录事件，`provenance` 路由器记录数据血缘，链上做锚定。这更像"给 Agent 行为做审计日志 + 加区块链存证"。

APS 的证据模型则是**强类型主张 + 显式否定清单**。差别体现在：

```typescript
export interface ScopeOfClaim {
  asserts: string
  does_not_assert: string[]
  capture_mode: CaptureMode
  self_attested: boolean
}
```

attestix 也强调"不能宣称超过证据的东西"，但它是**文档层面的诚实**（README 里逐项说明什么没被验证）；APS 是**数据结构层面的强制**——`ScopeOfClaim` 是必填字段，不填编译不过，收据格式里没有这个字段就验不过。

**文档层面的诚实，靠的是作者自律；数据结构层面的诚实，靠的是类型系统。** 后者不会因为赶工期被跳过。

另外 APS 独有的一个概念是 `capture_mode` + `self_attested` 的**证据权重分级**：一个 Agent 自己签的收据，权重低于网关观测到的收据。验证方应该按权重打折，而不是一视同仁。这在多 Agent 互签场景里非常实用。

### 6.5 小结：三个轴

| 轴 | Cerbos | Jarvis Registry | attestix | **APS** |
|---|---|---|---|---|
| 授权是 | 策略（可热改） | Token（平坦） | 凭证（通用） | **签名数据（可传递、只收窄）** |
| 信任根 | Cedar 策略库 | 企业 IdP | DID / VC | **主体 JWKS + 委派链** |
| 证据是 | 审计日志 | 请求日志 | 溯源事件 | **强类型收据 + 否定清单** |
| 委派语义 | 无 | 无 | 有（但不收窄） | **偏序单调收窄** |
| 事后可验证 | 需信任 PDP | 需信任网关 | 需信任签名服务 | **离线可验（除最终执行断言）** |

**APS 真正独到的地方是最后一行和倒数第二行**：它把"委派"从一个运行时约定变成了一个**可验证的代数结构**。

---

## 七、从零搭建启示：如果你要复刻这套东西

### 7.1 最小可行实现（MVP）

如果你要在自己的 Agent Harness 里做最小版本，我建议**只实现三个文件**。

**第一步：把权限写成一个有类型的结构，而不是字符串列表。**

```python
# 最小权限向量：先只做三个面，别一上来做七个
from dataclasses import dataclass, field
from typing import Literal

Reversibility = Literal["tentative", "compensable", "irreversible"]

@dataclass(frozen=True)
class Authority:
    scope_grants: frozenset[str]      # {'commerce:checkout', 'payments:*'}
    spend_limit: int | None            # None = 无界
    reversibility: Reversibility = "tentative"
    remaining_depth: int = 1

def narrows(parent: Authority, child: Authority) -> list[str]:
    """返回失败码列表，空列表表示合法收窄。"""
    failures = []
    for g in child.scope_grants:
        if not any(_covers(p, g) for p in parent.scope_grants):
            failures.append("SCOPE_WIDENING")
            break
    if parent.spend_limit is not None:
        if child.spend_limit is None:
            failures.append("SPEND_WIDENING")
        elif child.spend_limit > parent.spend_limit:
            failures.append("SPEND_WIDENING")
    if child.remaining_depth > parent.remaining_depth - 1:
        failures.append("DEPTH_WIDENING")
    if _RANK[child.reversibility] > _RANK[parent.reversibility]:
        failures.append("REVERSIBILITY_WIDENING")
    return failures

def _covers(parent: str, child: str) -> bool:
    if parent == "*":
        return True
    if parent.endswith(":*"):
        prefix = parent[:-2]
        cp = child[:-2] if child.endswith(":*") else child
        return cp == prefix or cp.startswith(prefix + ":")
    return parent == child

_RANK = {"tentative": 0, "compensable": 1, "irreversible": 2}
```

**第二步：把"检查通过"和"动作发生"分成两张收据。**

这是 APS 最容易被抄走、也最有价值的一条：

```python
def execute_action(chain, intent) -> tuple[Receipt, Receipt]:
    # 第一张：策略决策收据——网关决定允不允许
    decision = policy_evaluate(chain, intent)
    decision_receipt = sign_receipt(
        claim_type="aps:authority_boundary:v1",
        asserts="网关对该意图返回了指定裁决",
        does_not_assert=["副作用已发生", "业务结果正确"],
        capture_mode="gateway_observed",
        chain=chain,
    )
    if not decision.allowed:
        return decision_receipt, None   # 拒绝也是证据

    # 第二张：执行收据——动作确实跑了
    effect = do_the_thing(intent)
    execution_receipt = sign_receipt(
        claim_type="aps:action:v1",
        asserts="该副作用在执行后被观察到",
        does_not_assert=["结果符合业务预期", "Agent 理解了其后果"],
        capture_mode="runtime_attested",
        chain=chain,
    )
    return decision_receipt, execution_receipt
```

**第三步：给每张收据强制写 `does_not_assert`。**

不要用可选字段。用一个必填的构造签名，让它无法被跳过：

```python
@dataclass(frozen=True)
class ScopeOfClaim:
    asserts: str
    does_not_assert: tuple[str, ...]   # 允许空元组，但字段本身不能省
    capture_mode: Literal["gateway_observed", "runtime_attested", "self_attested"]
```

### 7.2 哪些必须，哪些可以省略

| 组件 | 必须？ | 说明 |
|---|---|---|
| 权限结构 + 收窄比较 | **必须** | 这是全部价值所在 |
| 签名与链式验证 | **必须** | 没签名就只是配置，不是凭据 |
| `scope_of_claim` 强制声明 | **必须** | 这是本项目最值得抄的一条 |
| 决策收据 / 执行收据分离 | **强烈建议** | 区分"批准了"和"做了" |
| 级联撤销 | 建议 | 父级撤销后子级自动失效 |
| 预算幂等台账 | 有支付场景才需要 | 涉及金额就必须 |
| 七面体中的 values / reputation | **可以先砍** | 建议先做 scope + spend + depth + time |
| 可逆性分级 | **可以先砍** | 但如果业务有"不可撤销操作"，值得加 |
| 链式撤销传播、OpenChain 认证 | 可以砍 | 属于规模化阶段 |
| 跨语言一致性套件 | 单语言可砍 | 多语言必须做 |

**我建议的落地顺序**：scope + spend → 签名链 → `scope_of_claim` → 决策/执行分离 → 级联撤销 → 其余。

### 7.3 踩坑预警

**坑 1：把授权检查写进 prompt。**
这是最常见的错误，也是 APS 全部存在的理由。Prompt 里的权限检查是**建议**，模型在长上下文、指令冲突、越狱攻击下都可能忽略。权限检查必须在代码路径上，越权请求在**执行前**被拒绝。

**坑 2：所有 Agent 共用一个 service account token。**
这就是 confused deputy。后果是每次审计都变成"这个 Agent 是谁？"。委派链的价值就在于把身份随任务一起传下去。

**坑 3：只签"允许"，不签"拒绝"。**
拒绝的证据比允许的更重要。允许的收据证明"额度够"；拒绝的收据证明"网关真的在检查"。只有两者都有，审计才敢相信检查发生过。

**坑 4：签名域不分隔。**
同一个密钥要签护照、签委派、签收据。不加域分隔前缀，攻击者可以把委派签名重放成收据签名，或者反过来。

**坑 5：签名覆盖了字段但验证时忘了排除签名本身。**
APS 的做法是：算 `receipt_id` 时把 `receipt_id` 和 `signature` 都置空；验签时只把 `signature` 置空。搞错这两处的顺序，ID 永远算不对。

**坑 6：浮点数做金额。**
APS 的 spend 面用的是**规范无符号十进制整数**（字符串），并用 `BigInt` 比较。因为 `0.1 + 0.2 !== 0.3` 这种事在预算检查里是能出事的。

**坑 7：货币单位不匹配时静默换算。**
APS 的做法是**直接拒绝**：

```typescript
if (purchaseCcy && budgetCcy && purchaseCcy !== budgetCcy) {
  return {
    check: 'spend_limit',
    passed: false,
    detail: `Currency mismatch: purchase in ${estimatedTotal.currency} cannot be charged against a ${delegation.currency} budget`,
  }
}
```

因为"换算"需要汇率来源，而汇率来源本身就是个信任问题。宁可拒绝。

**坑 8：SDK 自己加协议没写的限制。**
前面提到的 scope 语法修复就是活案例。在跨实现协议里，"我比规范严"就是"我不兼容"。

**坑 9：过早优化前，先确认语义。**
APS 的 O(n) 优化有个明确前置条件（父子列表都已通过 canonical 校验）。**带前置条件的优化必须把条件写进文档**，否则下游直接调用会得到静默错误的结果。

**坑 10：单向撤销 vs 级联撤销。**
只支持撤销"这一跳"，那父级撤销后子级还活着，整个安全模型就漏了。

### 7.4 什么时候**不**该用这套东西

诚实地讲，这套东西有明确的适用边界：

- **单 Agent、本地、无副作用的任务**（比如整理笔记）——完全不需要，纯属过度工程
- **信任模型里所有人都是自己人**——用配置就行
- **没有"事后要证明"的需求**——比如内部原型

它值得的成本发生在：**Agent 会代表人在外部世界产生不可逆后果，且第三方需要在没有系统参与的情况下验证发生了什么。**

---

## 八、总结与行动建议

### 8.1 这篇文章的核心结论

APS 证明了一件值得记住的事：

> **Agent 授权可以被建模成一个代数结构，而不只是配置。**

具体地说，它做了三件别的项目没做的事：

1. **把权限表达为七维偏序上的向量**，让"只能收窄"成为可执行的检查而不是文档里的承诺
2. **把证据表达为带否定清单的签名主张**，承认"签名有效 ≠ 主张为真"
3. **把自己的架构缺口写成正式陈述**，定义了"治理剧场"这个反模式类别并拒绝落入其中

第 1 点是工程创新，第 2 点是方法论创新，第 3 点是文化创新。三者叠加，让这个 158 star 的项目在协议设计上走得比很多 5000 star 的项目更远。

### 8.2 给 Harness 建设者的行动建议

**如果你在给 Agent 加权限控制：**

1. 先做一个**只有一个面**（scope）的收窄检查，跑通"签发 → 传递 → 验证"整条链，再扩展
2. 把 `does_not_assert` 做成**必填字段**，不是文档段落
3. **决策收据和执行收据分开签**——这一步的成本极低，收益极高
4. 拒绝也要留证据
5. 权限检查放代码路径，不放 prompt

**如果你在评估 APS：**

- 优势：协议设计扎实、诚实度罕见、跨语言一致性套件完整、SDK 与商业实现分离得干净
- 风险：单人主导、十个月九个 minor 版本、核心网关在商业产品里（社区版只到 SDK 层）
- 适合：企业级、多 Agent、跨组织协作、需要外部审计的场景
- 不适合：个人项目、单 Agent 原型

**如果你只想学一样东西：**

> 学它把"我不保证什么"写进数据结构。

这一条几乎可以迁移到任何 Harness 设计里——不只是权限系统。任何"给 Agent 装上自动化能力"的项目，都该问一句：**我做完之后，怎么证明它真的做了，而不是只是声称做了？**

---

## 附：项目信息

| 项目 | Agent Passport System (APS) |
|---|---|
| 仓库 | https://github.com/agent-passport-system/agent-passport-system |
| 规范 | `draft-pidlisnyi-aps-03`（IETF Internet-Draft 流程） |
| 许可证 | Apache-2.0 |
| 语言 | TypeScript（参考实现）、Python、Go、Rust |
| 协议标签 | Canonical / Stable extension / Experimental 三档 |
| 特色 | 七面体权限向量、单调收窄委派、签名收据链、跨语言一致性套件、OpenChain 自认证 |
| 星标 | ★158（2026-12-14） |

---

*本文基于 APS 仓库 v9.0.5（2026-12-11 发布）及 `src/v2/authority-delegation/`、`src/v2/accountability/`、`src/core/delegation.ts`、`src/core/commerce.ts`、`docs/ENFORCEMENT-TRUST-ANCHOR.md` 的源码分析撰写。所有代码片段均取自仓库原文，协议细节以 draft-03 正式文本为准。*
