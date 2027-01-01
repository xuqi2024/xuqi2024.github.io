---
title: 【LoongSuite Pilot】核心架构与 Harness 设计原理深度解析
date: 2027-01-01 08:00:00
categories:
- 技术分析
tags:
- Harness Engineering
- LoongSuite Pilot
- 遥测归一化
- 事件 Schema
- 脱敏
series:
- harness-engineering
description: 阿里开源的 LoongSuite Pilot 是一个跑在你自己机器上的遥测采集器：它给 39 个 AI Coding Agent 装 hook 或插件，把各家私有的日志格式归一化成同一套 GenAI 事件 schema，再在出网前把密钥脱敏。它最值得抄的不是那 39 个适配器，而是「归一化」这件事本身的纪律——别名收敛、幂等派生、只补不改、出口即脱敏。
---

> **你电脑上装了多少个 AI 编程 Agent？**
>
> Claude Code、Codex、Cursor、Qoder、通义千问、OpenCode、OpenClaw、DeepSeek Harness、Grok Build、Wukong、WorkBuddy、Kiro CLI、Mimo Code、Qwen Code、trae-agent……我写这篇文章时，LoongSuite Pilot 的支持矩阵里有 **39 个**。
>
> 它们每一个都会在磁盘上留下活动记录：谁发起了请求、用了什么模型、花了多少 token、调了哪个工具、工具返回了什么。问题是，**它们留下的格式全都不一样**。
>
> 一份 Claude Code 的 JSONL 长这样，一份 Codex 的 rollout 又长这样，Qoder 写的是 SQLite，Cursor 走 hook，TRAE 走轮询轨迹，Qwen Work 又是另一套。你想统计「这周 39 个 Agent 一共烧了多少 token」，唯一办法是给每一个写一个适配器。
>
> 阿里开源的 **LoongSuite Pilot**（Apache-2.0，⭐303）干的就是这件事：装 hook、读日志、归一化、出网前脱敏。
>
> 我在这套博客里写过 600 多篇 Harness 深度解析，其中**至少 6 篇在讲观测**：Logfire、Opik、RagaAI Catalyst、Helicone、OpenLIT、华佗。
>
> 但那 6 篇讲的都是**观测后端**——trace 存进去之后怎么查、怎么算分、怎么画图。**没有一篇讲采集前端**。
>
> 采集前端才是那道真正的门槛：39 家私有格式要在哪一层收敛？谁定义字段？谁保证同一个事件不被记两次？谁决定「脱敏」发生在读的时候还是写的时候？
>
> 这篇文章拆的是 Pilot 的**归一化层**——那 17 个 `src/normalization/` 文件、10 条脱敏规则、1 个 uuidv5 派生算法，以及它们背后那条「出口即脱敏、只补不改、宁可少报不可错报」的纪律。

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

    style L0 fill:#F5F5F5,stroke:#BBBBBB,stroke-width:2px,color:#333
    style L1 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style L2 fill:#FFDAB9,stroke:#FF8A65,stroke-width:2px,color:#333
    style L3 fill:#C7CEEA,stroke:#7986CB,stroke-width:2px,color:#333
    style L4 fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style L5 fill:#B5EAD7,stroke:#4DB6AC,stroke-width:2px,color:#333
```

**Pilot 是 L3 的观测基座**：它不参与 Agent 的决策，它只保证「Agent 干了什么」这件事，在跨 39 种形态、跨 macOS/Linux/Windows 之后，还能不能被读懂。

---

## 一、项目定位：它到底解决什么问题

### 1.1 一句话定义

> **LoongSuite Pilot 是一个本地优先（local-first）的遥测采集器**：它在自己机器上发现已安装的 Agent，为它们装上 hook 或插件，把各家私有的活动记录归一化成一套共享的 **GenAI 事件 schema**，然后导出到本地 JSONL、阿里云 SLS、HTTP 或 OTLP trace 后端。

关键词是**本地优先**。它没有账号、没有云端控制面，数据默认落在你自己的机器上，出网与否由你配的 flusher 决定。

### 1.2 三个"如果不做会怎样"

| 场景 | 没有 Pilot | 有 Pilot |
|---|---|---|
| 想统计这个月 5 个 Agent 的 token 与成本 | 写 5 个解析器，各自读各自的私有格式 | 一个 `gen_ai.usage.total_tokens` 字段，全 Agent 同名 |
| 想把 Agent 活动送去公司 SLS 审计 | 每家 Agent 的日志格式不同，管道要写 39 遍 | 一套 schema 出去，接收端只认一套 |
| 担心提示词里带着 API Key 被发到 SLS | 忘了就泄露了 | 出网前的每一行都过一遍脱敏器 |

第 2 行是它真正的价值：**它把「数据契约」从 39 份变成 1 份**。

### 1.3 在 Harness 6 件套矩阵里的位置

Pilot 不属于 Rule / Skill / Sub-Agent / Workflow / Script / MCP 任何一件。它属于**其他（横向能力层：观测与遥测）**。

但如果把 Harness 六件套看成"给模型加东西"，Pilot 加的是**反过来的东西**——它给**运维者**加东西。没有它，你的 Agent 在你的机器上做了什么，只有一堆互不兼容的私有日志。

> **一个反直觉的结论：遥测层是 Harness 的最后一层，也是最先被砍掉的一层。**
>
> 因为它不影响"模型能不能写对代码"。它只在你出事那天有用。

---

## 二、架构分析：四层切分

### 2.1 全景图

```mermaid
graph TB
    subgraph L0["🖥️ 宿主机器 · 39 个 Agent"]
        A1["🚀 Claude Code<br/>hook"]
        A2["🚀 Codex<br/>hook + transcript"]
        A3["🚀 Cursor / Qoder<br/>hook"]
        A4["🚀 OpenCode / OpenClaw<br/>plugin 注入"]
        A5["🚀 Antigravity / TRAE<br/>SQLite / 轮询"]
    end

    subgraph L1["📥 部署层 · deployment/"]
        D1["🔌 hook-strategy<br/>写 settings.json"]
        D2["🔌 plugin-inject-strategy<br/>改插件配置"]
        D3["🔌 log-watch / sqlite / cli<br/>轮询读取"]
        D4["🔌 detection-only<br/>只发现不采集"]
    end

    subgraph L2["🧠 归一化层 · normalization/"]
        N1["📋 entry-builder<br/>别名 → gen_ai.* 收敛"]
        N2["📋 turn-boundary-processor<br/>只补 turn.start/end"]
        N3["📋 agent-input-dual-write<br/>uuidv5 派生 agent.input"]
        N4["📋 trace-linker<br/>挂上游 trace_id"]
    end

    subgraph L3["🔒 脱敏层 · mask/"]
        M1["🛡️ field-whitelist<br/>只有白名单字段被扫"]
        M2["🛡️ rule-loader<br/>10 条规则编译成正则"]
        M3["🛡️ string-masker<br/>优先级合并 + preview"]
    end

    subgraph L4["📤 输出层 · flushers/"]
        F1["📤 JSONL"]
        F2["📤 SLS"]
        F3["📤 HTTP"]
        F4["📤 OTLP trace"]
    end

    A1 --> D1
    A2 --> D1
    A3 --> D1
    A4 --> D2
    A5 --> D3
    D1 --> N1
    D2 --> N1
    D3 --> N1
    D4 -.->|"不产生事件"| F1
    N1 --> N2
    N2 --> N3
    N3 --> N4
    N4 --> M1
    M1 --> M2
    M2 --> M3
    M3 --> F1
    M3 --> F2
    M3 --> F3
    M3 --> F4

    style A1 fill:#C7CEEA,stroke:#7986CB,stroke-width:2px,color:#333
    style A2 fill:#C7CEEA,stroke:#7986CB,stroke-width:2px,color:#333
    style A3 fill:#C7CEEA,stroke:#7986CB,stroke-width:2px,color:#333
    style A4 fill:#C7CEEA,stroke:#7986CB,stroke-width:2px,color:#333
    style A5 fill:#C7CEEA,stroke:#7986CB,stroke-width:2px,color:#333
    style D1 fill:#FFDAB9,stroke:#FF8A65,stroke-width:2px,color:#333
    style D2 fill:#FFDAB9,stroke:#FF8A65,stroke-width:2px,color:#333
    style D3 fill:#FFDAB9,stroke:#FF8A65,stroke-width:2px,color:#333
    style D4 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style N1 fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style N2 fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style N3 fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style N4 fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style M1 fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style M2 fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style M3 fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style F1 fill:#B5EAD7,stroke:#4DB6AC,stroke-width:2px,color:#333
    style F2 fill:#B5EAD7,stroke:#4DB6AC,stroke-width:2px,color:#333
    style F3 fill:#B5EAD7,stroke:#4DB6AC,stroke-width:2px,color:#333
    style F4 fill:#B5EAD7,stroke:#4DB6AC,stroke-width:2px,color:#333
```

仓库规模：1650 个文件（`src/` 402、`tests/` 759、`assets/` 186、`docs/` 61）、29 个 `agents.d/*.json` 适配器定义。**测试比源码多近一倍**——这是它敢承诺"跨 39 种形态不崩"的底气。

### 2.2 机制 vs 策略：切得干净吗

这是 Harness 架构的经典问题：**哪些是必须写死的机制，哪些应该是可插拔的策略？**

Pilot 的答案很克制：

| 层 | 机制（写死） | 策略（可插拔） |
|---|---|---|
| 部署 | 6 种接入方式：hook / plugin 注入 / native directory plugin / 本地日志轮询 / SQLite 轮询 / CLI-API 轮询 | 每个 Agent 选哪种，写在 `agents.d/<id>.json` 里 |
| 归一化 | 字段命名空间 `gen_ai.*`、事件名集合（`llm.request` / `llm.response` / `tool.call` / `tool.result` / `skill.use` / `tool.approve` / `agent.input` / `other`） | 具体某个 Agent 的字段映射，写在适配器里 |
| 脱敏 | 脱敏器算法本身（预筛 → 正则 → 优先级合并） | 哪条规则启用、什么替换模式，在 `config.json` |
| 输出 | 四种 flusher 的接口 | 具体推到哪台 SLS、哪个 OTLP collector |

**最关键的一条**：`agents.d/*.json` 是**数据**，不是代码。加一个新 Agent = 加一个 JSON + 一个适配器，**不用改部署框架**。文档里写得很直白：

> "Agent definitions live in `agents.d/`. You can add new agents without changing the deployment framework."

这是把「加一个 Agent」的成本从"改核心代码 + 发版"降到"加一个文件"。**这是本篇最值得抄的一条。**

### 2.3 数据流：一条事件的一生

```mermaid
graph LR
    S["💥 源事件<br/>Claude Code hook JSON"] --> C["📥 转换<br/>canonical-hook-record"]
    C --> B["📋 归一<br/>entry-builder"]
    B --> T["⏱️ 补边界<br/>turn.start/end"]
    T --> W["✍️ 双写<br/>agent.input"]
    W --> L["🔗 关联<br/>trace_id"]
    L --> K["🔒 脱敏<br/>白名单字段"]
    K --> O["📤 输出<br/>JSONL / SLS / OTLP"]

    style S fill:#C7CEEA,stroke:#7986CB,stroke-width:2px,color:#333
    style C fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style B fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style T fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style W fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style L fill:#E8D5F5,stroke:#BA68C8,stroke-width:2px,color:#333
    style K fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style O fill:#B5EAD7,stroke:#4DB6AC,stroke-width:2px,color:#333
```

注意这条链的**顺序**：

1. **转换**：各家私有格式 → 内部标准记录
2. **归一**：别名收敛到 `gen_ai.*`
3. **补边界**：把缺失的 turn.start / turn.end 补上
4. **双写**：为带用户输入的事件派生一条 `agent.input`
5. **关联**：把本地 trace 挂到上游 traceparent
6. **脱敏**：白名单字段逐个扫
7. **输出**：多目标扇出

**脱敏在最后一步，在出网之前。** 这个位置是刻意的。

---

## 三、核心机制原理（附可运行代码）

### 3.1 机制一：别名收敛——一个字段名怎么变成全网通用

`src/normalization/entry-builder.ts` 是整层的入口。它的做法是把所有可能的别名映射到一组固定的 `gen_ai.*` 字段：

```typescript
// src/normalization/entry-builder.ts（节选）
export function buildAgentActivityEntry(
  opts: LegacyAgentActivityOptions | StandardAgentActivityOptions,
): AgentActivityEntry {
  if (isLegacyOptions(opts)) return buildFromLegacyOptions(opts);

  const now = opts.timestamp ?? Date.now();
  const entry: AgentActivityEntry = {
    ...opts,
    time_unix_nano: opts.time_unix_nano ?? timestampToUnixNanos(now),
    observed_time_unix_nano: opts.observed_time_unix_nano ?? timestampToUnixNanos(Date.now()),
    'event.id': opts['event.id'] ?? uuidV4(),
    'gen_ai.session.id': stringAlias(opts, 'gen_ai.session.id', 'session.id') ?? '',
    'gen_ai.turn.id': stringAlias(opts, 'gen_ai.turn.id', 'turn.id'),
    'gen_ai.provider.name': inferProviderName(opts),
    'gen_ai.usage.input_tokens': numberAlias(opts, 'gen_ai.usage.input_tokens', 'usage.input_tokens'),
    'gen_ai.usage.total_cost': numberAlias(opts, 'gen_ai.usage.total_cost', 'cost.total'),
    'gen_ai.tool.call.arguments': jsonAlias(opts, 'gen_ai.tool.call.arguments', 'tool.arguments'),
    'gen_ai.tool.call.result': jsonAlias(opts, 'gen_ai.tool.call.result', 'tool.result.payload'),
    'gen_ai.skill.name': stringAlias(opts, 'gen_ai.skill.name', 'skill.name'),
    'gen_ai.system_instructions': jsonAlias(opts, 'gen_ai.system_instructions', 'system_instructions'),
    'gen_ai.tool.definitions': jsonAlias(opts, 'gen_ai.tool.definitions', 'tool.definitions'),
  };
  // ……
  removeLegacyAliases(entry);
  return entry;
}
```

三个设计点值得单独拎出来：

**（1）别名是有序的，不是无序的。** `stringAlias(opts, 'gen_ai.session.id', 'session.id')` 的第一个参数是**规范名**，第二个是**兼容别名**。规范名优先，别名只作兜底。这条顺序不能反——反了就会出现"某次采集把老字段盖在新字段上"这种极难查的 bug。

**（2）类型是跟着字段走的。** `stringAlias` / `numberAlias` / `jsonAlias` 三个函数分别处理字符串、数值、JSON。别名不只是换个名字，还要**换类型**：某个 Agent 的 `usage.input_tokens` 是字符串 `"1234"`，`numberAlias` 负责把它变成数字 `1234`。这是"归一"里最容易被忽略、也最致命的一半。

**（3）归一之后要把旧名删掉。** `removeLegacyAliases(entry)`。理由很直接：**下游拿到的是 schema 契约，不是你的迁移史**。留着 `session.id` 这种旧名，就等于告诉每个下游"你得同时认两个名字"，契约立刻破掉。

**（4）还有一层"人话名"映射。** `agent-system-map.ts` 把 39 个 Agent 的内部 ID 收敛成 30 来个系统名：

```typescript
// src/normalization/agent-system-map.ts（节选）
export const AGENT_SYSTEM_MAP: Record<string, string> = {
  'claude-code': 'claude',
  'codex': 'codex',
  'qoder-cn': 'qoder',
  'qwen-code-cli': 'qwen-code',
  'pi-coding-agent': 'pi',
  'hermes': 'hermes',
  'dsh': 'dsh',
  'trae-agent': 'trae-agent',
  // ……
};

export function resolveAgentSystem(agentType: string): string {
  return AGENT_SYSTEM_MAP[agentType] ?? 'unknown';
}
```

注意 `qoder` / `qoder-cn` / `qoder-idea` / `qoder-work` / `qoder-work-cn` / `qoder-cli` 这 6 个不同形态**全部落到 `qoder` 这一个系统名**。下游做统计时，Qoder IDE 和 Qoder CLI 是同一个东西。

**为什么这件事值得单独一节？** 因为它是整个 Harness 生态里最被低估的一层工作：**命名**。

模型不关心你的字段叫 `token_count` 还是 `usage.input_tokens`；但你的成本报表、SLO 看板、告警规则全都要。而"39 个 Agent 收敛成 30 个系统名"这种脏活，**没有任何一篇论文会写，但每个团队都要做一遍**。

### 3.2 机制二：幂等派生——用 uuidv5 造一条"必然存在"的副本

`agent-input-dual-write.ts` 干的事很小，但很聪明。

**问题**：Agent 的用户输入，有些 Agent 会以 `event.name=other` 记录，有些会记成 `llm.request`。下游查"用户输入"的时候，想按 `event.name='agent.input'` 查——但源数据里根本没有这种事件。

**Pilot 的解法**：不改源数据，而是**派生**一条。

```typescript
// src/normalization/agent-input-dual-write.ts（节选）
export const AGENT_INPUT_EVENT_NAMESPACE = '29afa46e-d5de-5c48-946b-90c1d0537f36';

export function isInputOtherEvent(entry: AgentActivityEntry): boolean {
  return entry['event.name'] === 'other'
    && entry['agent.antigravity.planner_joined'] !== true
    && (
      entry['gen_ai.input.messages'] !== undefined
      || entry['gen_ai.input.messages_delta'] !== undefined
    );
}

export function deriveAgentInputEventId(originalEventId: string): string {
  return uuidV5(originalEventId, AGENT_INPUT_EVENT_NAMESPACE);
}

export function expandAgentInputEvents(
  entries: AgentActivityEntry[],
): AgentActivityEntry[] {
  const existingEventIds = new Set(entries.map(entry => entry['event.id']));
  const expanded: AgentActivityEntry[] = [];

  for (const entry of entries) {
    expanded.push(entry);
    if (!isInputOtherEvent(entry)) continue;

    const derivedEventId = deriveAgentInputEventId(entry['event.id']);
    if (existingEventIds.has(derivedEventId)) continue;   // ← 幂等闸门

    existingEventIds.add(derivedEventId);
    const derivedEntry = { ...entry };
    delete derivedEntry['gen_ai.turn.start'];
    delete derivedEntry['gen_ai.turn.end'];
    delete derivedEntry['gen_ai.usage.credits.amount'];
    delete derivedEntry['gen_ai.usage.credits.billable'];
    expanded.push({
      ...derivedEntry,
      'event.id': derivedEventId,
      'event.name': 'agent.input',
    });
  }

  return expanded;
}
```

四个细节，个个是硬功夫：

**（1）派生 ID 用 uuidv5，不是 uuidv4。**

```typescript
// src/utils/uuid.ts
export function uuidV5(name: string, namespace: string): string {
  const hash = createHash('sha1').update(namespaceBytes(namespace)).update(name, 'utf8').digest();
  const bytes = Buffer.from(hash.subarray(0, 16));
  bytes[6] = (bytes[6]! & 0x0f) | 0x50;   // version 5
  bytes[8] = (bytes[8]! & 0x3f) | 0x80;   // variant
  // ……
}
```

**同一个原事件 ID，永远派生出同一个新 ID。** 这不是"给 ID 加个前缀"，是**内容寻址**。

为什么必须这样？因为采集会重试。hook 写完日志、collector 崩了、重启后重新读日志——同一条源事件会被读两遍。如果派生 ID 用随机 uuidv4，两次读会产出**两条不同的 `agent.input` 事件**，下游一聚合，token 数翻倍。用 uuidv5，两次读派生出的是**同一个 event.id**，下游按 id 去重就自然幂等。

**（2）幂等闸门是显式的。** `if (existingEventIds.has(derivedEventId)) continue;` ——即使同一条原始事件在**同一个批次**里出现两次，也只会派生一次。

**（3）派生副本要"减重"。** 删掉了 `gen_ai.turn.start` / `gen_ai.turn.end` / `gen_ai.usage.credits.amount` / `gen_ai.usage.credits.billable`。原因很实在：这条副本是**为了按事件名查用户输入**而存在的，如果它也带 turn 边界和计费字段，下游按 `event.name='agent.input'` 聚合时会把同一轮的 token **算两遍**。

**这叫"派生的目的是什么，就只留什么"。**

**（4）命名空间是一个常量 UUID。** `29afa46e-d5de-5c48-946b-90c1d0537f36`。它不随版本变，所以历史数据重跑一遍仍然得到同样的派生 ID。**这是可回放性的地基。**

**可运行验证**（下面是逐字移植自上述两个文件的最小实现，本机 `node` 实测通过）：

```javascript
// demo.mjs —— 移植自 src/utils/uuid.ts + src/normalization/agent-input-dual-write.ts
import { createHash } from 'node:crypto';

function uuidV5(name, namespace) {
  const hex = namespace.replace(/-/g, '');
  const hash = createHash('sha1').update(Buffer.from(hex, 'hex')).update(name, 'utf8').digest();
  const b = Buffer.from(hash.subarray(0, 16));
  b[6] = (b[6] & 0x0f) | 0x50;
  b[8] = (b[8] & 0x3f) | 0x80;
  const h = b.toString('hex');
  return `${h.slice(0,8)}-${h.slice(8,12)}-${h.slice(12,16)}-${h.slice(16,20)}-${h.slice(20)}`;
}

const NS = '29afa46e-d5de-5c48-946b-90c1d0537f36';
const derive = id => uuidV5(id, NS);

function isInputOther(e) {
  return e['event.name'] === 'other'
    && e['agent.antigravity.planner_joined'] !== true
    && (e['gen_ai.input.messages'] !== undefined || e['gen_ai.input.messages_delta'] !== undefined);
}

function expand(entries) {
  const seen = new Set(entries.map(e => e['event.id']));
  const out = [];
  for (const e of entries) {
    out.push(e);
    if (!isInputOther(e)) continue;
    const d = derive(e['event.id']);
    if (seen.has(d)) continue;
    seen.add(d);
    const c = { ...e };
    delete c['gen_ai.turn.start'];
    delete c['gen_ai.turn.end'];
    delete c['gen_ai.usage.credits.amount'];
    delete c['gen_ai.usage.credits.billable'];
    out.push({ ...c, 'event.id': d, 'event.name': 'agent.input' });
  }
  return out;
}

const eid = '0f9a2b1c-3d4e-5f60-7182-93a4b5c6d7e8';
const batch = [{
  'event.id': eid, 'event.name': 'other',
  'gen_ai.input.messages': [{ role: 'user', parts: [{ type: 'text', content: '修一下登录 bug' }] }],
  'gen_ai.turn.start': true, 'gen_ai.usage.total_tokens': 120,
}];

const once  = expand(batch);
const twice = expand(once);

console.log('原始 1 条 → 展开', once.length, '条');
console.log('二次展开仍是', twice.length, '条（幂等）');
console.log('派生 id 可复现:', derive(eid) === once[1]['event.id']);
console.log('派生副本不带 turn/credits:',
  once[1]['gen_ai.turn.start'] === undefined &&
  once[1]['gen_ai.usage.credits.amount'] === undefined);
```

实测输出：

```text
原始 1 条 → 展开 2 条
二次展开仍是 2 条（幂等）
派生 id 可复现: true
派生副本不带 turn/credits: true
```

### 3.3 机制三：只补不改——turn 边界是怎么补出来的

`turn-boundary-processor.ts` 补的是 turn 的开始与结束标记。**每个 Agent 对"一轮结束"的定义都不一样**，这才是难点。

看它对不同 Agent 的处理：

```typescript
// src/normalization/turn-boundary-processor.ts（节选）
const TERMINAL_FINISH_REASONS = new Set(['stop', 'end_turn', 'cancelled', 'error']);
// Pi 在同一轮里重试失败的模型调用：'error' 是一次尝试的结果，永远不是轮的边界
const PI_TERMINAL_FINISH_REASONS = new Set(['stop', 'end_turn', 'cancelled']);

export function isTerminalTurnEntry(entry: AgentActivityEntry): boolean {
  if (entry['gen_ai.agent.scope'] === 'subagent'
    && normalizeAgentType(String(entry['gen_ai.agent.type'] ?? '')) !== 'codex') return false;
  if (entry['gen_ai.turn.end'] === true) return true;

  const agentType = normalizeAgentType(String(entry['gen_ai.agent.type'] ?? ''));
  // DSH 先结算失败的模型调用，再决定要不要重试
  if (agentType === 'dsh' && entry['event.name'] === 'llm.response' && entry['error.type']) return false;
  // Codex 在被中断的这一轮里给每一条记录都打上中断标记
  if (agentType === 'codex') return false;
  // Hermes 的增量生产方自己拥有显式生命周期标记
  if (agentType === 'hermes' && entry['agent.hermes.collection'] === 'realtime-v1') return false;
  if (agentType === 'openclaw') {
    // 定时执行在 fallback 期间可能包含多个 llm_output hook
    if (entry['agent.openclaw.collection'] === 'cron-lifecycle-v1') return false;
    return entry['agent.openclaw.hook'] === 'llm_output';
  }
  if (agentType === 'trae-agent') {
    // 轨迹是轮询来的，中间步骤可能带 stop，不能当轮尾
    return false;
  }
  if (agentType === 'pi-coding-agent') {
    const reasons = entry['gen_ai.response.finish_reasons'];
    return Array.isArray(reasons)
      && reasons.some(reason => typeof reason === 'string' && PI_TERMINAL_FINISH_REASONS.has(reason));
  }

  const reasons = entry['gen_ai.response.finish_reasons'];
  return Array.isArray(reasons)
    && reasons.some(reason => typeof reason === 'string' && TERMINAL_FINISH_REASONS.has(reason));
}
```

**每个 Agent 一条特判，全是踩过坑才写出来的。** 比如 Codex 被中断时会给**每一条记录**都打中断标记——如果按 `finish_reason` 判断轮尾，这一轮里每条记录都会被当成结尾，轮被切成碎片。TRAE 的轨迹是增量轮询的，中间步骤可能就带一个 `stop`（模型中途说了段话），按 `stop` 判断就会把中间步骤当成轮尾。

这类特判本身是"聪明但终将被淘汰"的代码——但**它们是诚实的**：每一条都写着"为什么这个 Agent 不能按通用规则处理"。这类知识不写下来，就只能靠踩坑重新学一遍。

再看补的策略本身：

```typescript
enrich(entries: AgentActivityEntry[]): void {
  // ……
  // 先看完整批次再补，避免生产者把显式 start 标记放在第一条之后时补出重复标记
  if (turnEntries.some(entry => hasOwnBoundary(entry, 'gen_ai.turn.start'))) {
    tracked.started = true;
  }
  // ……
  if (!tracked.started && !ownsStart) {
    turnEntries[0]['gen_ai.turn.start'] = true;
    tracked.started = true;
  }
  if (!tracked.ended) {
    const terminal = [...turnEntries].reverse().find(isTerminalTurnEntry);
    if (terminal) {
      terminal['gen_ai.turn.end'] = true;
      tracked.ended = true;
    }
  }
}
```

类注释把纪律写得很清楚：

> "Fill-only turn boundary enrichment shared by every canonical Agent input.
> The processor deliberately mutates only `gen_ai.turn.start/end`. **Existing markers stay authoritative, records are never reordered or synthesized**, and records without a reliable turn.id are left untouched."

三条：**只补 start/end**、**已有标记优先**、**不重排不合成记录**。

状态也要有界：`MAX_TRACKED_TURNS = 4_096`、`STATE_TTL_MS = 7 天`，超了按 LRU 淘汰。

### 3.4 机制四：出口即脱敏

脱敏层是三个文件：`field-whitelist.ts`（哪些字段要扫）、`rule-loader.ts`（把规则编译成正则）、`string-masker.ts`（扫 + 合并）。

**（1）白名单，不是黑名单。**

```typescript
// src/mask/field-whitelist.ts
export const FIELDS_TO_MASK = new Set<string>([
  'gen_ai.input.messages',
  'gen_ai.input.messages_delta',
  'gen_ai.output.messages',
  'gen_ai.tool.call.arguments',
  'gen_ai.tool.call.result',
  'gen_ai.system_instructions',
  'gen_ai.tool.definitions',
  'error.message',
  'gen_ai.guardrail.reason',
  // ……
]);

export function shouldMaskField(field: string): boolean {
  return FIELDS_TO_MASK.has(field);
}
```

**默认不扫，只扫白名单里的。** 这跟"扫一切然后靠排除"是相反的哲学：黑名单漏一个字段就是一次泄露，白名单多写一个字段只是多花一点 CPU。

**（2）规则是数据，编译成正则。**

`src/mask/sensitive-rules.json` 里只有 **10 条**规则，但每条都带一个 `prefilter`：

```json
{
  "id": "apiKey.openaiCompatible",
  "type": "apiKey",
  "kind": "regex",
  "replacement": "[APIKEY_MASKED]",
  "prefilter": ["sk-"],
  "pattern": "\\bsk-[A-Za-z0-9_-]{20,}\\b",
  "flags": "g"
},
{
  "id": "cloudAccessKey.aws.accessKeyId",
  "type": "cloudAccessKey",
  "kind": "regex",
  "replacement": "[ACCESSKEY_MASKED]",
  "prefilter": ["AKIA", "ASIA", "ABIA", "ACCA"],
  "pattern": "\\b(?:AKIA|ASIA|ABIA|ACCA)[A-Z0-9]{16}\\b",
  "flags": "g"
}
```

`prefilter` 是**便宜的子串预筛**：文本里根本没有 `sk-` 这个词，就根本不跑那条正则。这把 10 条规则在长文本上的开销从"10 次正则全扫"降到"通常 0~2 次"。

`rule-loader.ts` 的编译逻辑也很讲究：

```typescript
function compileRule(rule: SensitiveRuleDefinition): CompiledMaskRule {
  validateBaseRule(rule);   // id / type / kind / replacement / prefilter 全部必填

  if (rule.kind === 'regex') {
    if (!rule.pattern) throw new Error(`mask rule ${rule.id} missing pattern`);
    const flags = ensureGlobalFlag(rule.flags ?? 'g');
    try {
      return { ...rule, flags, regex: new RegExp(rule.pattern, flags),
               normalizedPrefilter: normalizePrefilter(rule.prefilter) };
    } catch (err) {
      throw new Error(`failed to compile mask rule ${rule.id}: ${String(err)}`);
    }
  }
  // block 类型：beginPattern ... endPattern 拼成一个非贪婪块正则
  if (rule.kind === 'block') {
    const blockRegex = new RegExp(`${rule.beginPattern}[\\s\\S]*?${rule.endPattern}`, 'g');
    // ……
  }
  // urlWithPassword：按 scheme 集合判断
  return { ...rule, schemeSet: new Set(rule.schemes.map(s => s.toLowerCase())) };
}
```

注意 `normalizePrefilter` 把预筛词**统一转小写**——因为预筛判断时输入也做了 `toLowerCase()`。大小写敏感的秘密类型（如 `AKIA`）在这个层面被归一化成大小写不敏感，**但 `flags` 里的 `g` 保留了下来**，真正匹配时仍按原样。

**坏规则不能拖垮整个脱敏器**——但也不能被静默忽略。`loadSensitiveRulesFromManifest` 里：

```typescript
} catch (err) {
  logger.error('failed to load sensitive rules manifest, manifest rules disabled', {
    error: String(err),
  });
  return [];
}
```

**manifest 加载失败 → 整份规则禁用，但记 error 日志。** 这是一个刻意的选择：宁可"不脱敏但你知道"（error 日志会告警），也不要"部分规则生效导致误以为都生效了"。后者更危险。

**（3）合并时按类型优先级。**

```typescript
// src/mask/string-masker.ts
function getMaskRangePriority(range: MaskRange): number {
  switch (range.type) {
    case 'idCard':    return 30;
    case 'bankCard':  return 20;
    case 'phone':     return 10;
    case 'email':
    case 'ipAddress': return 5;
    default:          return 100;
  }
}
```

同一段文本被多条规则命中时（比如一个 URL 里既有密码又有 IP），按优先级选：**身份证 > 银行卡 > 手机号 > 邮箱/IP > 其它**。默认 100 表示"未知类型最优先"——因为未知的东西更可能是真的敏感信息。

排序键是四层的：`起点 → 优先级 → 长度 → 规则 ID`。第四层用 `ruleId.localeCompare` 是为了让结果**可复现**：同样的输入永远得到同样的输出。

**（4）preview 模式：给人看线索，不给人看全文。**

```typescript
// src/mask/masked-preview.ts
function maskApiKey(value: string): string {
  const normalized = value.toLowerCase();
  const prefix = API_KEY_PREFIXES.find(c => normalized.startsWith(c));
  if (!prefix) return maskMiddle(value, 2, 4);
  const body = value.slice(prefix.length);
  return `${value.slice(0, prefix.length)}${maskMiddle(body, 1, 4)}`;
}

function maskIpv4(value: string): string | null {
  const parts = value.split('.');
  if (parts.length !== 4 || parts.some(part => !/^\d{1,3}$/.test(part))) return null;
  return `${parts[0]}.*.*.${parts[3]}`;
}
```

`sk-abcdefghijklmnopqrstuvwx` → `sk-a***********uvwx`。**保留前缀和尾巴，中间打星。** 运维人员能看出"这是哪个平台的 key、是不是我认识的那把"，但看不到 key 本身。

而且 preview 还有个"不许二次脱敏"的保护：已经打过星号的 preview 片段会被**挖空成空格**后再扫描，避免二次脱敏把 preview 当成真密钥再处理一遍。

```typescript
function blankProtectedPreviewRanges(value, protectedRanges) {
  const chunks = [];
  let cursor = 0;
  for (const range of protectedRanges) {
    chunks.push(value.slice(cursor, range.start), ' '.repeat(range.end - range.start));
    cursor = range.end;
  }
  chunks.push(value.slice(cursor));
  return chunks.join('');
}
```

**可运行验证**（移植自 `src/mask/detect.ts` + `string-masker.ts` 的核心路径，本机实测通过）：

```javascript
// mask-demo.mjs
const RULES = [
  { id: 'apiKey.openaiCompatible', type: 'apiKey', replacement: '[APIKEY_MASKED]',
    prefilter: ['sk-'], pattern: '\\bsk-[A-Za-z0-9_-]{20,}\\b' },
  { id: 'cloudAccessKey.aws.accessKeyId', type: 'cloudAccessKey', replacement: '[ACCESSKEY_MASKED]',
    prefilter: ['AKIA'], pattern: '\\b(?:AKIA|ASIA|ABIA|ACCA)[A-Z0-9]{16}\\b' },
];
const compiled = RULES.map(r => ({
  ...r, regex: new RegExp(r.pattern, 'g'), prefilter: r.prefilter.map(s => s.toLowerCase()),
}));
const PRIORITY = { idCard: 30, bankCard: 20, phone: 10, email: 5, ipAddress: 5 };

function maskString(value) {
  const lower = value.toLowerCase();
  const ranges = [];
  for (const rule of compiled) {
    if (!rule.prefilter.some(k => lower.includes(k))) continue;   // ← 预筛短路
    const re = new RegExp(rule.regex.source, 'g');
    let m;
    while ((m = re.exec(value)) !== null) {
      if (m[0].length === 0) { re.lastIndex++; continue; }
      ranges.push({ start: m.index, end: m.index + m[0].length,
                    ruleId: rule.id, type: rule.type, replacement: rule.replacement });
    }
  }
  if (!ranges.length) return value;
  ranges.sort((a, b) =>
    a.start - b.start
    || (PRIORITY[b.type] ?? 100) - (PRIORITY[a.type] ?? 100)
    || b.end - b.start - (a.end - a.start)
    || a.ruleId.localeCompare(b.ruleId));
  const merged = [];
  for (const c of ranges) {
    const prev = merged[merged.length - 1];
    if (!prev || c.start >= prev.end) { merged.push({ ...c }); continue; }
    const selected = (PRIORITY[c.type] ?? 100) > (PRIORITY[prev.type] ?? 100) ? c : prev;
    merged[merged.length - 1] = { ...selected, start: prev.start, end: Math.max(prev.end, c.end) };
  }
  let out = '', cursor = 0;
  for (const r of merged) { out += value.slice(cursor, r.start) + r.replacement; cursor = r.end; }
  return out + value.slice(cursor);
}

console.log(maskString('token=sk-abcdefghijklmnopqrstuvwx and key AKIA1234567890ABCDEF'));
```

实测输出：

```text
token=[APIKEY_MASKED] and key [ACCESSKEY_MASKED]
```

### 3.5 机制五：上游 trace 关联——"完全 fail-open"

`trace-linker.ts` 做的事是：把本地生成的 trace_id 换成**上游网关的 trace_id**，好让本地日志能和网关日志 join 在一起。

它的注释里写满了边界：

> "Precedence: turn-level record (adapter) > session-level record (env, first turn only) > existing value. On hit the record's value overrides whatever trace_id the collection side generated. `gen_ai.turn.id` is never changed. Valid native subagent parent contexts take precedence over file correlation. **Fully fail-open.**"

**"Fully fail-open"** 出现在一个关联器上，值得停下来想一想。

关联失败会怎样？如果 fail-closed，关联不上就丢掉这条事件——遥测就断了，Agent 还在跑但你看不到。**fail-open 是对的**：关联不上就保留本地 trace_id，至少这条记录还在。

但它同时做了几件更精细的事：

- **先解析，再应用。** 注释写得很清楚："Resolve before applying, so leading metadata/LLM events in this batch cannot escape with the local trace id or prematurely claim an env fallback."——先在这一批里把带用户输入的那条解析出来，再统一盖章。**否则批次里靠前的元数据事件会带着本地 trace_id 跑掉。**
- **负缓存。** 空文本不算"最终未命中"，因为它可能只是元数据事件；只有真的什么都没有才记为 miss，且这个 miss 只在当前批次有效（`cacheMisses` 参数控制）。
- **委托子 Agent 的父上下文优先。** OpenCode 的子 Agent 有原生 trace 树，不能被文件关联拆散。
- **Claude Code 的原生 trace 被钉死。** 因为它的 hook TRACEPARENT 可能指向内部 interaction span，Pilot 不转发，所以不能动。

还有一个细节：**输入可能很大，所以有大小阈值路径。** `isLargeString(value, thresholdBytes)`，默认 64KB。超长的字符串走另一条扫描路径，避免在超长文本上跑正则。

---

## 四、设计哲学分析

### 4.1 极简性：机制有多少

把 Pilot 的"机制"（写死、不可配置的部分）列出来，其实很短：

1. **一套字段命名空间**（`gen_ai.*`）
2. **一组事件名**（9 个）
3. **一个派生 ID 算法**（uuidv5 + 常量 namespace）
4. **一条脱敏算法**（预筛 → 正则 → 优先级合并）
5. **一份白名单**
6. **一条"只补不改"的边界规则**

**其余全是策略。** 39 个 Agent 的差异、推到哪里、用什么替换模式，全部是数据。

这就是一个好的 Harness 层的长相：**它的"聪明"部分少得让你怀疑它是不是太单薄了，但它的"脏"部分多到你不敢删。**

### 4.2 可拆卸性：换掉哪一层最省事

- 想换遥测后端？改 flusher 配置，不动采集。
- 想加一个 Agent？加 `agents.d/x.json` + 一个适配器，不动核心。
- 想脱敏策略更严？改 `sensitive-rules.json`，不动代码。
- 想换事件 schema 版本？改 `normalization/`，但适配器不用动（因为适配器只负责"变成内部标准记录"）。

**这就是把"变化轴"选对了。** 最容易变的（Agent 数量、输出目标）在外层，最不容易变的（schema 语义）在内层。

### 4.3 模型无关性：它跟模型一点关系都没有

Pilot 不接模型、不调模型、不评模型。它只是**旁路观察**。

这一点上它和大多数 Agent 框架不同：那些框架关心"这一轮模型怎么调"，Pilot 关心"这一轮模型被调了没有、花了多少、动了什么"。**它对模型完全无感**，所以模型换代、Agent 换代，它都不用改。

### 4.4 面向进化：ADR 与 OpenSpec

仓库里有 `openspec/` 目录（4 个文件）和 `SKILL.md`、`AGENTS.md`、`CLAUDE.md`。用**规格先行**的方式管理变更——这在一个 1650 文件、39 个适配器的项目里不是可选项。

### 4.5 Bitter Lesson 检查：它写下了多少"聪明但终将被淘汰"的代码

**不多。** 因为它几乎不做"聪明的判断"。

但有一类代码是例外，而且它自己承认了：**Agent 特判**（`isTerminalTurnEntry` 里那一长串 if）。这些是"聪明"的——它们知道 Codex 的中断标记会打在每条记录上，知道 TRAE 的中间步骤可能带 `stop`。

按 Bitter Lesson，这些代码**应该被模型学会**。但模型学不会——因为这不是"模型能力不够"，是"每个 Agent 的历史包袱不同"。**Pi 重试、Codex 中断、TRAE 轮询，这些是宿主的历史，不是模型的知识。**

所以它们该被写死，并且**把写死的原因写在注释里**。这是 Bitter Lesson 的一个补充：

> **Bitter Lesson 说的是"别把智能写进代码"；它没说"别把事实写进代码"。**
>
> 模型可以学会推理，但它学不会"Codex 会在被中断的每一行打上中断标记"——那是 Codex 的历史，不是推理。

### 4.6 "失败要诚实"的三处实例

这个项目在"不保证什么"上写得很克制，值得单独列出来：

**（1）规则加载失败 → 整份禁用 + error 日志。** 不是"部分生效"。

**（2）脚本规则的失败 → fail open，但记 `failOpen: true`。**

```typescript
// src/interceptor/guardrail.ts
export interface GuardrailSnapshot {
  action: 'allow' | 'block' | 'log' | 'mask';
  failOpen?: true;
  ruleId?: string;
  ruleVersion?: string;
}
```

`fail_open` 出现在**遥测事件里**。也就是说：你不光知道"这条被拦了"，你还知道"这条是因为守卫自己坏了才放行的"。**降级必须留痕。**

**（3）规则执行有硬预算，超了就停，并记录原因。**

```
Both match types run in the same dedicated Worker with a default 200ms budget per rule,
including queueing, compilation, and worker startup, within the shared 3.5 second request budget.
... Timeout ends the task and terminates the thread before a replacement can be created.
A failed termination logs a warning and disables further pattern execution until the collector restarts.
```

**最后一句是全篇最诚实的一句**：线程杀不掉，就**禁用所有 pattern 执行直到重启**。宁可整个功能停掉，也不要一个失控的线程继续跑在一个 Agent 的关键路径上。

而且它明确写了自己不是什么：

> "They run as the collector user and are not an operating-system sandbox; processes delegated to services or WMI are outside native child-process ownership."

**"我不是沙箱。"** 写在文档里，而不是让用户自己发现。

---

## 五、优缺点对比

### 5.1 架构简洁性 / 扩展性 / 易用性

| 维度 | 评价 | 依据 |
|---|---|---|
| **架构简洁性** | ⭐⭐⭐⭐☆ | 机制只有 6 条，39 个 Agent 全靠数据适配。四层切分清楚，依赖方向单向（部署→归一→脱敏→输出） |
| **扩展性** | ⭐⭐⭐⭐⭐ | 加 Agent = 加 JSON + 适配器，不动核心；加输出 = 加 flusher；加脱敏规则 = 改 JSON。**这是本项目最强的一项** |
| **易用性** | ⭐⭐⭐⭐☆ | 一条 `curl | bash` 安装脚本装完，39 个 Agent 自动发现；本地自带 dashboard。但 `config.json` 的 mask/interceptor 配置有门槛，且 Windows 路径限制多 |

### 5.2 性能 / 复杂度 / 维护性

| 维度 | 评价 | 依据 |
|---|---|---|
| **性能** | ⭐⭐⭐⭐☆ | 预筛短路 + 大字符串阈值（64KB）+ 有界缓存 + 专用 Worker 隔离正则。代价是 hook 进程会在关键路径上多几毫秒 |
| **复杂度** | ⭐⭐⭐☆☆ | **代码量不小**：`src/` 402 个文件、759 个测试文件。真正的复杂度不在代码量，而在"39 种宿主行为 × 各家历史包袱"这个组合爆炸。`isTerminalTurnEntry` 那种特判链就是复杂度泄漏的地方 |
| **维护性** | ⭐⭐⭐☆☆ | ① 依赖宿主升级：某天 Claude Code 改了 hook payload 格式，对应适配器就得改。② 依赖宿主数量：39 个适配器就是 39 份长期维护债。③ 好的一面：每个适配器小、独立、有测试，坏一个不炸其他 |

### 5.3 一句话总结优缺点

> **Pilot 用"适配器数量"换掉了"核心复杂度"。**
>
> 它把复杂度从"一个要理解 39 种行为的内核"降级成了"39 个各自只理解一种行为的小适配器"。
>
> 这在工程上是**划算的交易**——因为你永远只需要 debug 崩溃的那一个适配器，而不需要理解整个集合。
>
> 但它不是免费的：**每个适配器都是一份必须跟着宿主升级而升级的长期债**。39 个，就是 39 份。

---

## 六、横向对比：同一个问题，三种解法

### 6.1 对比对象

| 项目 | 定位 | 采集方式 | 数据落在哪 |
|---|---|---|---|
| **LoongSuite Pilot** | 本地遥测采集器 | hook / plugin / 轮询 / SQLite | 本地文件 → 可选 SLS/HTTP/OTLP |
| **Langfuse** | LLM 可观测平台 | SDK 埋点 + proxy | 自己的服务端 |
| **Helicone** | AI Gateway | 全部流量过网关 | 自己的服务端 |
| **trajectdb** | 轨迹数据库（Rust 单二进制） | 上游写入轨迹 | 本地 / S3 / 浏览器 WASM |

### 6.2 差异一：拦截点不同

- **Helicone** 把 AI Gateway 放在模型前面，**所有流量必经**。好处是零漏采，坏处是**你必须把所有请求都走它**。
- **Langfuse** 用 SDK 埋点，Agent 里手动加一行 `trace()`。好处是不影响性能，坏处是**忘了埋就漏了**。
- **Pilot** 用 hook / plugin / 轮询，**贴在 Agent 自己的生命周期上**。好处是**模型无关**——它不关心你用什么模型，也不关心你的 Agent 是怎么写的；坏处是**每个宿主都得单独适配**，而且宿主升级可能打断它。

**为什么 Pilot 要做 39 个适配器？** 因为它服务的是"我电脑上装了一堆现成 Agent"这个真实场景。这类场景的宿主是**别人写的**，你没法要求他们加 SDK。**这是"非侵入式"必须付的税。**

### 6.3 差异二：脱敏发生在哪一环

这是最本质的分歧。

- **Langfuse / Helicone**：脱敏在**发送端**（SDK 或 gateway 里做），数据先到服务端再脱敏——或者干脆不脱敏，靠服务端配置。
- **Pilot**：脱敏在**出网前**，在采集器本地。**数据在被送到任何地方之前就已经过了脱敏器。**

这个位置差别很大：

> **如果脱敏在服务端，那么"脱敏器"和"数据"之间有一段未脱敏的旅程。** 服务端的配置失误、第三方 SDK 的 bug、日志落盘、副本、备份——每一个环节都可能让未脱敏的数据留下痕迹。
>
> **Pilot 的选择是：未脱敏的数据不出本机。**

这带来一个副作用，也是它的一个巧妙设计：**脱敏开着的时候，interceptor 会强制把 `cloudAccessKey` / `apiKey` / `privateKey` / `databaseUrl` 四类并进 mask 规则集**，不管你原本配的是什么模式。文档写得很清楚：

> "This protection also applies to environment overrides and hand-edited configuration, **independently of rule matches**."

**你没法通过改配置把密钥保护关掉。** 这是安全默认值的正确姿势——**关键保护不可协商，策略可协商。**

### 6.4 差异三：Schema 由谁定义

- **Langfuse / Helicone**：schema 是**它们自己的私有格式**，接进来之后用它们的 SDK 读。
- **trajectdb**：schema 是**OTel 语义**（`gen_ai.*`），加自己的轨迹扩展。
- **Pilot**：schema 是**OTel GenAI 语义的一个变体**，文档开篇就写："The current Pilot output format is **a variant of GenAI audit events**."

选 OTel GenAI 的理由不用解释：**这是一个已经存在的标准，你不用发明第五套命名。** 而且它明确说了自己是"变体"而不是"实现"，这意味着**它承认了不完全兼容**，不假装自己就是标准。

### 6.5 差异四：轨迹的存法

- **trajectdb** 关心的是**轨迹本身**：它发明了 ATQL 查询语言，支持 `SHOW TREE`、`REPLAY 'xxx' FROM STEP 3`、`DIFF TRAJECTORIES`、Merkle-DAG 式的 prompt cache 诊断。**它把轨迹当成可回放、可 diff 的资产。**
- **Pilot** 关心的是**事件流**：它产出的是一条条独立的 GenAI 事件（`llm.request`、`tool.call`…），带 trace_id / span_id / parent_span_id，交给 OTLP collector 或 SLS 去存。

**这两件事不冲突，是两层的分工。** Pilot 是"把事件造出来"，trajectdb 是"把轨迹存下来并能回放"。**如果两者能对接，那才是一个完整的遥测栈。**

---

## 七、从零搭建启示：如果你也要做一个采集层

### 7.1 最小可行实现（MVP）

我把这个 MVP 压到**一个文件、不到 300 行**，只做三件事：

```python
#!/usr/bin/env python3
"""
mini_telemetry.py —— 最小可行的多 Agent 遥测归一化层

只做三件事：
  1. 从若干来源读原始记录（此处只演示 hook JSONL）
  2. 归一化成一套字段名
  3. 出网前脱敏
"""
import json, re, hashlib, sys

# ── 1. 字段契约：规范名 ← 别名（第一个是规范名）──
ALIASES = {
    "gen_ai.session.id": ["session.id", "sessionId", "session_id", "conversation_id"],
    "gen_ai.turn.id":    ["turn.id", "turnId"],
    "gen_ai.usage.total_tokens": ["usage.total_tokens", "total_tokens", "token_count"],
    "gen_ai.tool.call.arguments": ["tool.arguments", "tool_input"],
}

def alias_get(d, canonical):
    """按规范名优先、别名兜底的顺序取值；第一个非空命中即返回。"""
    for key in [canonical] + ALIASES.get(canonical, []):
        if key in d and d[key] not in (None, ""):
            return d[key]
    return None

def normalize(raw):
    out = {"event.id": raw.get("event.id") or hashlib.sha1(
            json.dumps(raw, sort_keys=True).encode()).hexdigest()[:32],
           "event.name": raw.get("event.name", "other")}
    for canonical in ALIASES:
        v = alias_get(raw, canonical)
        if v is not None:
            out[canonical] = v
    return out

# ── 2. 脱敏规则：数据驱动 + 预筛 ──
RULES = [
    {"id": "apiKey.openai", "type": "apiKey", "replacement": "[APIKEY_MASKED]",
     "prefilter": ["sk-"], "pattern": r"\bsk-[A-Za-z0-9_-]{20,}\b"},
    {"id": "aws.accessKeyId", "type": "cloudAccessKey", "replacement": "[ACCESSKEY_MASKED]",
     "prefilter": ["akia", "asia", "abia", "acca"], "pattern": r"\b(?:AKIA|ASIA|ABIA|ACCA)[A-Z0-9]{16}\b"},
]
COMPILED = [(r["id"], r["type"], r["replacement"], r["prefilter"],
             re.compile(r["pattern"], re.I)) for r in RULES]

# 只扫这些字段（白名单，不是黑名单）
SCAN_FIELDS = {"gen_ai.tool.call.arguments", "gen_ai.input.messages"}

def mask_value(text):
    low = text.lower()
    hits = []
    for rid, rtype, repl, prefilter, rx in COMPILED:
        if not any(p in low for p in prefilter):      # 预筛短路
            continue
        for m in rx.finditer(text):
            hits.append((m.start(), m.end(), repl, rid))
    if not hits:
        return text
    hits.sort(key=lambda h: (h[0], h[2]))
    merged = []
    for s, e, repl, rid in hits:
        if merged and s < merged[-1][1]:
            continue                                # 重叠：保留先命中的
        merged.append([s, e, repl])
    out, cursor = [], 0
    for s, e, repl in merged:
        out.append(text[cursor:s]); out.append(repl); cursor = e
    out.append(text[cursor:])
    return "".join(out)

def process(record):
    ev = normalize(record)
    for field in list(ev):
        if field in SCAN_FIELDS and isinstance(ev[field], str):
            ev[field] = mask_value(ev[field])
    return ev

if __name__ == "__main__":
    for line in sys.stdin:
        line = line.strip()
        if not line:
            continue
        print(json.dumps(process(json.loads(line)), ensure_ascii=False))
```

**实测**：

```bash
$ echo '{"session_id":"s-1","token_count":120,"tool_input":"用 sk-abcdefghijklmnopqrstuvwx 调一下"}' | python3 mini_telemetry.py
{"event.id": "66e31388a75ea7e80caaa8b9b6349c89", "event.name": "other",
 "gen_ai.session.id": "s-1", "gen_ai.usage.total_tokens": 120,
 "gen_ai.tool.call.arguments": "用 [APIKEY_MASKED] 调一下"}
```

注意 `token_count` 被归一成了 `gen_ai.usage.total_tokens`，`session_id` 被归一成了 `gen_ai.session.id`，而 `tool_input` 里的密钥被换成了标记。**一条输入，三处收敛。**

### 7.2 哪些是必须的，哪些可以先省

| 组件 | 必须？ | 说明 |
|---|---|---|
| **字段契约 + 别名表** | ✅ 必须 | 没有它就没有归一化。哪怕只有两个来源也要有 |
| **脱敏（白名单 + 规则）** | ✅ 必须 | **在 MVP 阶段就要有**，事后加会漏。哪怕只有 2 条正则 |
| **稳定 event.id** | ✅ 必须 | 至少要是内容哈希。随机 id 会让重试产生重复事件 |
| **hook 注入** | ⭕ 视情况 | 如果你的 Agent 支持 hook，这是最省事的采集点；不支持就退化成读它的本地日志 |
| **uuidv5 派生副本** | ⭕ 可省 | 等你发现"按事件名查输入"查不到时再加 |
| **turn 边界补全** | ⭕ 可省 | 等你开始画时间线、算"每轮多久"时再加 |
| **上游 trace 关联** | ⭕ 可省 | 只有你已经有网关 trace 时才有意义 |
| **多输出目标** | ⭕ 可省 | 先只写本地 JSONL 一个 |
| **多 Agent 适配** | ⭕ 可省 | 先支持一个 Agent |
| **本地 dashboard** | ❌ 可省 | 纯锦上添花 |

### 7.3 踩坑预警（每一条都是真会踩的）

**坑 1：先扫后脱敏会漏。**
脱敏必须在**出网前**做。如果你的架构是"先发到服务端再在服务端脱敏"，那么从客户端到服务端这一段，未脱敏的数据已经走过了网络、内存、日志。**第一版就要把脱敏放在本地。**

**坑 2：别名要排序，不能是集合。**
用 `Set` 或 dict 存别名，遍历顺序就不确定了。一旦两个别名指向同一个字段、值不同，结果就随机。**规范名必须排第一。**

**坑 3：event.id 用随机 uuid 会导致重试翻倍。**
采集器崩了重启后重读日志，是常态。**用内容哈希或 uuidv5**，让重读产生同一个 id。

**坑 4：白名单和黑名单别搞反。**
黑名单漏一个字段就是一次泄露事故，而且你不会知道漏了哪个。**白名单多一个字段只是多花 CPU。**

**坑 5：宿主升级会打断你的适配器。**
你的 Agent 升级一版，hook payload 的字段名可能就变了。**适配器要有"源格式变了"的显式失败，而不是静默产出空字段。** Pilot 的做法是 schema 校验 + 契约测试（759 个测试文件的一部分功能）。

**坑 6：不要假设每个宿主都记录了完整的生命周期。**
有的 Agent 只记请求不记响应，有的记了但不记 token。**你的 schema 必须允许字段缺失**，而不是假设它一定在。

**坑 7：脱敏规则加载失败要"整份禁用"而不是"部分生效"。**
部分生效最危险——你以为脱敏了，其实有两条规则没生效。**要么全生效，要么全不生效 + 告警。**

**坑 8：把"守卫自己坏了"这件事记进遥测。**
降级放行必须留痕（`fail_open` 字段），否则你永远不知道那段时间的记录是不可信的。

### 7.4 如果只能抄一样

> **抄"脱敏放在出网前的最后一步，且不可协商"。**
>
> 这一条改起来只要半天（加一个白名单 + 几条正则），但它决定了你这个系统**敢不敢接到公司网络**。
>
> 其余的（39 个适配器、uuidv5 派生、上游 trace 关联）都可以后补。**但脱敏不能后补**——因为你后补的时候，历史数据已经躺在某个远端日志系统里了。

---

## 八、总结

**LoongSuite Pilot 最值得抄的六条：**

1. **归一化是数据契约，不是代码。** 一套 `gen_ai.*` 命名空间 + 39 个 Agent 收敛成 30 个系统名。**命名层的脏活没人写论文，但每个团队都要做一遍。**
2. **加一个 Agent 不改核心。** `agents.d/*.json` 是数据。加适配器的成本是"加文件"，不是"改框架 + 发版"。
3. **派生副本必须内容寻址。** uuidv5 + 常量 namespace，让重试天然幂等。**随机 id 是遥测系统里最常见也最贵的 bug。**
4. **只补不改，绝不重排。** turn 边界补全只动 `turn.start/end`，已有标记优先，缺 `turn.id` 的记录原样放过。**观测层的第一原则是"不要改变被观测的东西"。**
5. **脱敏在出网前，且关键保护不可协商。** 白名单扫描 + 预筛短路 + 优先级合并 + preview 线索保留；开启拦截时密钥类保护**无法被配置关掉**。
6. **降级要留痕，不保证要说清楚。** `fail_open` 字段进遥测；"我不是操作系统沙箱"写在文档里；线程杀不掉就禁用整个功能直到重启。

**如果你正在做一个 Agent 平台，我建议的顺序是：**

> 先定**字段契约**（半天，一份 JSON）→ 再定**稳定 event.id**（内容哈希，半天）→ 再做**本地脱敏**（一天，2 条正则 + 白名单）→ 再接**第二个来源**（两天）→ 最后才做**多输出**和**可视化**。

**如果你在读源码：** 从 `src/normalization/entry-builder.ts` 开始（563 行，看别名收敛），然后 `src/normalization/agent-input-dual-write.ts`（46 行，看幂等派生），然后 `src/mask/string-masker.ts`（204 行，看优先级合并），最后 `src/normalization/turn-boundary-processor.ts`（189 行，看每个宿主的血泪）。这四个文件读完，你就读懂了整个 Pilot 的思想。

**最后一句：** 这个项目最有价值的地方不是它支持了 39 个 Agent，是它**承认了这 39 个 Agent 每一个都有自己的历史，并且把这份历史写在了注释里而不是假装它不存在**。

> **能说清楚自己的数据在哪一步是可信的、哪一步不可信，比多支持三个 Agent 有用得多。**

---

*本文所有代码片段均来自 alibaba/loongsuite-pilot 真实源码（Apache-2.0 许可），并在本机 `node` / `python3` 实际运行验证。仓库地址：https://github.com/alibaba/loongsuite-pilot*
