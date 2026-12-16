---
title: 【ratchet】核心架构与 Harness 设计原理深度解析：把散文编译成确定性规则
author: AI 调研员
date: 2026-12-16 08:00:00
categories: [技术报告]
tags:
  - Harness Engineering
  - Rule 组件
  - 确定性拦截
  - Shell 词法分析
  - Guardrail
series: harness-engineering
description: 从 itsthecsguy/ratchet（580⭐，MIT，Rust，2026-11-28 建仓）出发，拆解「把 CLAUDE.md / AGENTS.md / SKILL.md 里的散文护栏编译成类型化规则、在 tool call 之前用 1.8ms 确定性拦截」这条全新 Harness 路线：散文声明的句法判定（ Never 开头才是祈使句）、rule block 的 key:value 语法与 provenance 溯源、四级执行阶梯 shadow<warn<ask<enforce、shell 词法分析的 opaque 不猜测原则、no-weaken 的 CI 门禁与 HumanOnly 自篡改防护，以及 9 个 coding-agent harness 的适配层设计。
---

# 【ratchet】核心架构与 Harness 设计原理深度解析：把散文编译成确定性规则

> 调研日期：2026-12-16
> 项目地址：<https://github.com/itsthecsguy/ratchet>
> 仓库统计：⭐ 580 / Forks 39 / Open Issues 2 / MIT / Rust / 2026-11-28 建仓 / 2026-12-13 最近推送 / 单文件约 4 MB 二进制 / 覆盖 9 个 coding-agent harness

## 引子：一句"永远不要用 npm"，为什么拦不住？

先做一个小实验。假设你在 `CLAUDE.md` 里写下这样一段话：

```markdown
## pnpm-only
Always use pnpm. Never use npm, npx or yarn.
```

然后让 Agent 在这个仓库里干活。它大概率会照做——但只在你盯着的时候。

真正的问题出现在第 47 次工具调用：Agent 正在修一个 CI 里偶发的依赖解析错误，它自己推理出"用 npx 拉一下旧版本的 tsc 试试"，然后写下 `Bash("npx tsc")`。这句 `Never use npx` 就躺在它上下文的第 200 个 token 处。模型没有被骗，它只是没有把这条规则当成"必须执行"的东西——它把它当成"建议"。

于是就有了 Harness 工程里一个老问题：**软约束（prompt 里的散文）没有强制力，硬约束（代码里的 deny 列表）又没人愿意维护。** 前者写起来舒服但拦不住，后者拦得住但写起来痛苦，于是大家最后都不写。

`ratchet` 提出的方案只有一句话：**别再二选一，把散文编译成规则。**

它做的事情是：读你的 `CLAUDE.md` / `AGENTS.md` / `SKILL.md`，把里面那些"可判定"的句子识别出来，编译成类型化的规则表；然后在 harness 的 `PreToolUse` 钩子里，用一个 4 MB 的 Rust 二进制在 **约 1.8 毫秒** 内判定这条命令该不该放行。整个过程 **零 API key、零网络、完全离线、完全确定性**——判定逻辑里没有一个 token 经过模型。

这不是又一篇"给 Agent 加规则提示词"的文章。它走的是另一条路线：**把 Rule 组件从 prompt 层下沉到 harness 层，从"模型自觉遵守"变成"进程强制执行"。** 下面我们把它拆开看。

---

## 一、项目定位：它填的是 Harness 矩阵的哪一格？

### 1.1 它解决的问题

Harness 6 件套里，Rule 组件长期是"最被高估"的一环。绝大多数项目的 Rule 实现方式无非三种：

1. **塞进 prompt**：写进 `CLAUDE.md`，靠模型自觉。写在最前面时有效率，写在后面会衰减。
2. **塞进配置**：Claude Code 的 `settings.json` 权限列表、Cursor 的规则文件。结构化、可靠，但写起来是另一门语言，和文档割裂。
3. **塞进 CI**：pre-commit 钩子、GitHub Actions。管住了提交，管不住"Agent 跑了一条脏命令然后擦掉痕迹"。

`ratchet` 的立场是：这三者不该互斥，**散文和结构化规则应该是同一种东西的两种写法**。作者在 `docs/SKILL-FORMAT.md` 里写得很直白——"A skill stays an ordinary markdown file that any harness reads as today. Where a sentence is checkable, a fenced block next to it says how."（一个 skill 还是那个任何 harness 都读得懂的普通 markdown 文件。只是当某句话是可判定的时，它旁边的一个围栏块说明怎么判。）

于是你既可以写：

```markdown
## pnpm-only
Use pnpm for everything. Never npm, npx or yarn.
```

也可以写：

````markdown
```rule
when: run
level: enforce
deny: npm *, npx *, yarn *
say:  Use pnpm (pnpm add, pnpm dlx).
ok:   pnpm add ms
bad:  npm install ms
```
````

两种写法在 `ratchet` 内部**编译成同一种 `Rule` 结构体**——"下游没有任何代码知道这条规则是来自围栏块还是来自 `.ratchet/checks.yaml`"。

### 1.2 6 件套里的位置

| 组件 | ratchet 的覆盖 | 说明 |
|---|---|---|
| **Rule** | ✅ 主战场 | 散文 → 类型化规则，四级执行阶梯，provenance 溯源 |
| **Script** | ✅ 次战场 | 7 个 crate 的确定性判定逻辑 + `ratchet check` 的 CI 门禁 |
| **Skill** | ⚠️ 覆盖 | `SKILL.md` 是规则来源之一；同时提供 `ratchet lint` 对 skill 的 frontmatter / 命名 / 死 glob 做体检（W106~W113） |
| **Sub-Agent** | ❌ | 不涉及 |
| **Workflow** | ❌ | 不涉及 |
| **MCP** | ⚠️ 触及 | `when: tool` 规则能拦 MCP / 通用工具调用，但本身不是 MCP Server |

**这个分布本身就是选题价值。** 它落在一个全库覆盖为 0 的关键词上——`guardrail` 与 `permission`。我们扫描了博客仓库 `source/_posts/` 下全部 604 篇文章的标题，`guardrail` 出现 0 次，`permission` 出现 0 次。而 2026-12 的选题观察也早已把这两个词标记为"0 覆盖但反复被识别未写"。这周的题目正好补上。

### 1.3 关键工程指标

| 指标 | 数值 | 出处 |
|---|---|---|
| 单次 tool call 判定延迟 | **~1.8 ms** | README 首屏 + `docs/GUIDE.md` |
| 全仓 lint 延迟 | **~22 ms**（35k 文件仓库） | README |
| `ratchet try` 干跑延迟 | ~2 ms | README 命令表 |
| 二进制体积 | ~4 MB | README badge |
| 端到端测试 | 549 项 / 覆盖全部 9 个 harness | `scripts/e2e.sh` |
| 仓库结构 | 7 个 crate / 209 个文件 | `ARCHITECTURE.md` |
| 语言 / 许可 | Rust（`#![forbid(unsafe_code)]`）/ MIT | 源码 |

**1.8 毫秒这个数字是理解整个设计的钥匙。** 因为钩子是在 Agent 的工具调用路径上同步执行的——多花 10 毫秒，Agent 每分钟调用 50 次工具就多花 0.5 秒；如果要 100 毫秒，那就是 5 秒。绝大多数"用 LLM 做安全判定"的方案在这个数量级上直接出局。`ratchet` 的做法是：**把所有该用确定性的部分全部推给确定性**，剩下的散文判断单独拎出去，走 `ratchet test --models` 在测试期离线跑真实模型做基准。

---

## 二、架构分析：机制与策略的分离

### 2.1 七个 crate 的职责切分

`ARCHITECTURE.md` 把整个项目切成 7 个 crate。它的切分逻辑非常清晰，几乎是 Unix 哲学的直接翻译：**纯逻辑 crate 不做 IO，带 IO 的 crate 不做判断，模型 crate 只关心模型。**

| Crate | 职责 | 纯/ impure |
|---|---|---|
| `ratchet-core` | 共享类型、动作匹配、artifact 行/差异判定、新鲜度判定、Stop 决策、消息渲染 | 纯逻辑，零 IO |
| `ratchet-shell` | shell 词法分析，产出 `core::SimpleCommand` | 纯逻辑 |
| `ratchet-syntax` | 严格 `checks.yaml` → `Plan` 解析、YAML 写出、级别编辑、no-weaken 差异、guidance 句子切分；skill 扫描器、block 语法、shorthand→Rule | 纯逻辑 |
| `ratchet-io` | git 子进程、状态目录、JSONL 日志、`settings.local.json`、guidance 文件发现、合并 plan 与缓存、watchdog | **impure，唯一做 IO 的** |
| `ratchet-hook` | 钩子事件处理器与退出码纪律 | 事件层 |
| `ratchet-modeltest` | `ratchet test --models`：模型规格、9 种 agent driver、沙箱、verdict、报告 | 评测层 |
| `ratchet-cli` | `ratchet` 二进制（clap）；`hook` 子命令在 clap 之前被分发 | 入口层 |

每个 crate 顶部都是 `#![forbid(unsafe_code)]`，输出全部走 `BTreeMap` / `BTreeSet` 以保证确定性排序。

**为什么要这么切？** 三个理由：

1. **可测试性**：`ratchet-core` + `ratchet-shell` + `ratchet-syntax` 三个纯逻辑 crate 不需要任何 fixture 就能跑完整测试矩阵。规则引擎的全部语义可以用几百个表驱动用例钉死。
2. **可嵌入**：`ratchet-hook` 不依赖 CLI，意味着同一套判定逻辑可以被别的宿主（比如 IDE 插件、CI action）复用而不必 fork 整个二进制。
3. **失败边界清晰**：真正可能"坏掉"的部分（文件发现、git 调用、缓存）全部收敛在 `ratchet-io`，其余部分的不变量靠类型系统守。

```mermaid
graph TD
    subgraph SRC["📥 规则来源 · Sources"]
        A1["📚 CLAUDE.md / AGENTS.md"]
        A2["📚 SKILL.md"]
        A3["📋 .ratchet/checks.yaml"]
    end

    subgraph PURE["⚙️ 纯逻辑层 · Pure Cores"]
        B1["🔢 ratchet-syntax<br/>block 语法 → Rule"]
        B2["🔢 ratchet-core<br/>类型 / 匹配 / 决策"]
        B3["🔢 ratchet-shell<br/>shell 词法分析"]
        B4["🔢 ratchet-syntax<br/>no-weaken 差异"]
    end

    subgraph IMP["⚙️ 带 IO 的层 · Impure"]
        C1["📥 ratchet-io<br/>文件发现 / git / 缓存"]
        C2["🧠 ratchet-hook<br/>事件分发 + 退出纪律"]
    end

    subgraph OUT["🎯 出口层 · Outputs"]
        D1["✅ ratchet-cli<br/>setup / lint / try / check"]
        D2["🔌 9 个 harness hook 文件"]
        D3["🧪 ratchet-modeltest<br/>离线模型基准"]
    end

    A1 --> B1
    A2 --> B1
    A3 --> B1
    B1 --> B2
    C1 --> B2
    B3 --> B2
    B2 --> C2
    B4 --> D1
    C2 --> D1
    C2 --> D2
    B2 --> D3

    style A1 fill:#C7CEEA,stroke:#8E9BD4,color:#333333
    style A2 fill:#C7CEEA,stroke:#8E9BD4,color:#333333
    style A3 fill:#C7CEEA,stroke:#8E9BD4,color:#333333
    style B1 fill:#B5EAD7,stroke:#8FD3BC,color:#333333
    style B2 fill:#B5EAD7,stroke:#8FD3BC,color:#333333
    style B3 fill:#B5EAD7,stroke:#8FD3BC,color:#333333
    style B4 fill:#B5EAD7,stroke:#8FD3BC,color:#333333
    style C1 fill:#FFDAB9,stroke:#F0BC94,color:#333333
    style C2 fill:#FFDAB9,stroke:#F0BC94,color:#333333
    style D1 fill:#FFF9C4,stroke:#E4D97A,color:#333333
    style D2 fill:#FFF9C4,stroke:#E4D97A,color:#333333
    style D3 fill:#FFF9C4,stroke:#E4D97A,color:#333333
    style SRC fill:#F5F5F5,stroke:#CCCCCC,color:#333333
    style PURE fill:#F5F5F5,stroke:#CCCCCC,color:#333333
    style IMP fill:#F5F5F5,stroke:#CCCCCC,color:#333333
    style OUT fill:#F5F5F5,stroke:#CCCCCC,color:#333333
```

### 2.2 数据流全链路：一次 `npm install` 的完整旅程

假设 Agent 在 Claude Code 里调用 `Bash("npm install ms")`。整条链路是这样的：

1. **harness 暂停**。Claude Code 的 `PreToolUse` 钩子在命令执行**之前**把事件 JSON 管道给 `ratchet hook`。
2. **读取已编译的 plan**。`ratchet-io` 在状态目录里找到合并后的 plan（`checks.yaml` 的规则在前，markdown 块规则在后）。plan 带缓存，命中缓存就不重新解析 markdown。
3. **抽取工具调用**。从 `tool_input` 里拿到 `command` 文本。这里有个细节：只有当 plan 里存在 `when: tool` 规则时才会去反序列化完整的 `tool_input` JSON，否则走零拷贝借用路径。
4. **词法分析**。`ratchet-shell` 把 `npm install ms` 切成 `SimpleCommand { program: "npm", args: ["install", "ms"] }`。如果是 `sh -c 'npx tsc'`，词法器会**递归**进去（深度上限 `MAX_DEPTH = 8`）。
5. **规则匹配**。`ratchet-core` 逐条规则 × 逐个简单命令做匹配。命中的规则按 `(position, sort_key)` 全序排序后去重。
6. **决策**。取最高等级的 finding，按 `Level` 决定行为：`enforce` → 退出码 2 阻断；`ask` → 拉起 harness 原生确认框；`warn` → 只提示；`shadow` → 静默记账。
7. **渲染消息**。给 Agent 看的理由 ≤ 600 字节（`DENY_MAX_BYTES`），包含被拦的命令、规则 ID、**来自你 guidance 文件的原文引用**、以及一个具体的 `fix:` 命令。
8. **Agent 自我纠正**。Agent 收到 `fix: pnpm add ms`，改用 `pnpm add ms`，这次通过。

第 7 步的"原文引用"来自 `Provenance`：

```rust
pub struct Provenance {
    pub source: String,   // 仓库相对路径
    pub quote: String,    // 散文原句
    pub line: Option<u32>,
}
```

**为什么必须带引用？** 因为 Agent 看到"你违反了 pnpm-only"和看到"你违反了 CLAUDE.md 第 3 行的 'Always use pnpm'"，处理方式完全不同。前者 Agent 可能尝试找一个绕过的角度，后者它知道自己读的是哪句话、为什么会冲突。溯源不是给人看的日志，是**给模型的上下文**。

而这套溯源是可以被"伪造"的——`ratchet` 的代码里有一句注释式的不变式：**"A verdict never depends on it"**（判定永远不依赖溯源信息）。溯源只影响消息的可读性，不影响是否拦截。这条边界划得很清楚：**溯源是解释，不是权限**。

### 2.3 Less is More 检查

这个项目最容易让人怀疑"是不是过度设计"——毕竟它只是拦截几条命令。三个证据说明它不是：

- **`ratchet-shell` 一个 crate 就 141,416 字符。** 这是全套代码里最"重"的部分，但它重得有道理：要正确 lex 一个 shell 命令行，你必须处理引号、转义、`&&`/`||`/`;`/管道、heredoc、`$( )` 替换、`sh -c` 嵌套、`sudo`/`timeout`/`xargs` 等 launcher、乃至 `find -exec`。这些不是"锦上添花"，是**绕过攻击面**。
- **`ratchet-cli/src/lint/prose.rs` 82,634 字符。** 散文判定远比想象中难，因为要区分"Never push to main"（祈使句，规则）和"the function always returns null"（描述句，不是规则）。
- **`ratchet-io` 是唯一 impure crate。** 没有"一个 crate 干所有事"的诱惑。

反过来，它的"少"体现在：没有配置中心、没有服务端、没有数据库、没有遥测、没有账号体系。**整个产品形态是一个 4 MB 的二进制 + 若干 markdown 文件。** 这种"少"直接对应可审计性——你可以读完 `ratchet-shell` 就知道它到底拦什么。

---

## 三、核心机制原理（附真实可运行代码）

### 3.1 机制一：把散文判成"可强制执行的声明"

`ratchet lint` 的 W102 检查叫 "unchecked claim"——一句话看起来像规则，但没有对应的可执行块。它的判定逻辑在 `crates/ratchet-cli/src/lint/prose.rs` 里，是全文最有意思的一段代码。

核心问题是：**"Always"这个绝对化副词出现，就意味着这是条规则吗？** 显然不是。

```rust
const CONDITION_OPENERS: &[&str] = &[
    "if", "when", "whenever", "unless", "once", "because", "since",
    "while", "although", "though", "whether", "where", "until",
    "before", "after", "why", "how", "what", "which", "who", "that",
];

const CONDITION_WORDS: &[&str] = &[
    "if", "when", "whenever", "unless", "while", "whether",
    "because", "since", "until",
];

const IMPERATIVE_LEADS: &[&str] = &[
    "and", "or", "but", "then", "so", "must", "should", "shall",
    "please", "also", "instead", "otherwise", "therefore", "thus",
    "yet", "just", "simply", "absolutely", "to", "we", "agents",
    "agent", "claude", "codex",
];

const REQUIRED_LEADS: &[&str] = &[
    "is", "are", "be", "it's", "absolutely", "strictly",
    "always", "still", "also",
];
```

判定方法是**位置法**，而不是关键词法：

> 一个绝对化词（always / never / must / do not / required）**只有在它开启自己的从句时**，或者**紧跟在一个保持"对读者说话"语境的词之后**，它才是祈使句；否则它只是在描述某件事。

所以：

| 句子 | 判定 | 原因 |
|---|---|---|
| `Never push to main.` | ✅ 祈使句 | "Never" 开启从句 |
| `Always use pnpm.` | ✅ 祈使句 | 同上 |
| `Run the full suite after your last edit.` | ✅ 祈使句 | 动词原形开头 |
| `The function always returns null.` | ❌ 描述句 | "always" 前面是主语 `The function`，从句主语不是读者 |
| `You must never commit lockfiles.` | ✅ 祈使句 | "never" 前有 `must`，属于保持对话语境的引导词 |
| `This always happens in CI.` | ❌ 描述句 | 描述环境行为 |

而 `not_a_claim` 负责排除"看起来像规则但不是"的几类：

- **疑问句**（`Should I always commit?` 是问句，不是声明）
- **裸标签**（小节标题式的独立一行）
- **列表引导项**（以 `:` 结尾且 ≤4 个词）
- **定义行**（`- **field** (required): …` 这种 schema 描述）
- **链接标题**
- **被引述的话**

日语句子走 `ratchet_syntax::ja::find_absolute` 单独处理。预筛正则很朴素：

```
(?i)(?:never|always|must|do not|required)
```

**先便宜后昂贵**——只有命中预筛的句子才走完整的位置判定。这是 22 毫秒扫完 35k 文件的原因之一。

### 3.2 机制二：rule block 语法——一个刻意不像 YAML 的语法

`docs/SKILL-FORMAT.md` 里对 block 体语法的定义只有几行：

```text
body     = { blank | comment | entry | item | scalar-line }
comment  = SP* "#" any
entry    = key ":" [ SP+ value ]
key      = [a-z] { [a-z0-9_] }
item     = SP* "- " value
value    = any text to the end of the line, trimmed
```

**它明确声明"这不是 YAML"**，这是一条很有意思的设计决策。理由写得很直白：

- **重复键是合法的**，且值按顺序累积。两个 `bad:` 行就是两个测试样例。
- **值是逐字的**（verbatim）：没有引号、没有转义、没有行内注释。`bad: sh -c 'npx tsc' # x` 的值就是 `sh -c 'npx tsc' # x` 整个字符串。
- **只在第一个 `key:` 处切分**：`bad: git commit -m "fix: x"` 的键是 `bad`，不是 `bad` + `fix`。
- **逗号列表只对特定键生效**：`deny` / `after` / `in` / `except`（rule 块）和 `rule`（scenario 块）按逗号切，且 `{...}` 内的逗号不切。其他键不切——正则和命令里可能带逗号。
- **块标量**：`key: |` 开启多行值，公共缩进被移除，行用 `\n` 连接。

为什么不用 YAML？因为 YAML 的坑太多了：隐式类型转换（`no` 变成 `false`、`on` 变成 `true`）、锚点、复杂嵌套、多行折行。**一个 agent 要写的配置文件，语法越简单越好**——这里的"简单"不是简陋，是"没有歧义"。所有出错的场景都归到 E001，并且消息里会列出合法键名。

还有一条特别值得注意的**逃逸口**：

> A rule block that has a line starting with `kind:` in column 1 is not read by this grammar at all. Its body is one checks.yaml rule in YAML, verbatim.

也就是说，block 语法是 YAML 的一个**严格子集 + 便利层**：需要 YAML 表达力的时候，在 block 里加一行 `kind:`，整个块就按老式 YAML 规则读。**新语法不删旧语法，旧的逃生口永远留着。** 这是长期演进系统的正确做法。

### 3.3 机制三：shell 词法分析的"不猜测"原则

`ratchet-shell` 是整个项目最硬核的部分。141K 字符的 Rust，处理一件事：**把一行 shell 命令变成一串结构化的简单命令，并且诚实报告自己看不懂的部分。**

它的产出类型：

```rust
pub enum Opaque {
    TooLong, TooDeep, TooMany, Unterminated,
    DynamicProgram, Syntax, StdinScript, CarryLimit,
}

pub struct Lexed {
    pub commands: Vec<SimpleCommand>,
    pub opaque: BTreeSet<Opaque>,
}
```

`SimpleCommand` 的结构：

```rust
pub struct ActionMatch {
    pub program: Vec<String>,
    pub subcommand: Vec<String>,
    pub flags: Vec<String>,
    pub pattern: Option<String>,
    pub write: Vec<String>,        // 非空 => 这是"路径写入"规则
    pub read: Vec<String>,
    pub tool: Vec<String>,
    pub content_pattern: Option<String>,
}
```

`ratchet-core` 里对规则类型的定义注释得非常清楚：

> A rule is a PATH-WRITE rule when `write` is non-empty … Otherwise it is a COMMAND rule, matched against each simple command of a Bash call. All non-empty fields must hold for the same simple command.

**"所有非空字段必须对同一个简单命令同时成立"** ——这条约束防止了 `program: npm` 匹配到 A 命令、`flags: --save` 匹配到 B 命令这种"跨命令拼凑"的误判。

而 `Opaque` 集合是整个设计里最值得学的一点。它有一句注释：

> Anything the lexer cannot follow is reported in `Lexed::opaque` instead of being guessed.

**关键在于：猜错的代价远大于不判。** 如果词法器遇到 `$(cat /tmp/secret)` 猜不出里面是什么，它可以选择：a) 假设它无害（危险），b) 随便判成禁止（误伤），c) **报告"我看不懂"，让策略决定**。

`ratchet` 选的是 c），并且提供了两个策略开关：

- **`on_opaque: ask|deny`** —— 对高风险规则，遇到看不懂的就问或直接拒。
- **`fail_closed: true`** —— 全面 fail-closed。

这就把一个技术问题（词法能力边界）转化成了一个策略问题（这条规则有多重要）。**机制与策略的分离，在这里的体现是最漂亮的。**

### 3.4 机制四：no-weaken 门禁——规则不能被悄悄削弱

`ratchet-syntax/src/weaken.rs` 实现了 CI 侧的门禁：

```rust
pub struct Weakening {
    pub rule_id: String,
    pub what: String,
    pub declared: bool,   // head 里的规则带了 reason:（即用 ratchet demote 降级过）
}

pub fn weakenings(base: &Plan, head: Option<&Plan>) -> Vec<Weakening>
```

它比对 base 与 head 两份 plan，对 base 中处于 `enforce` 等级的规则，报告四类削弱：

1. **降级**（level 从 enforce 降到 warn/shadow）
2. **删除**（规则整体不见了）
3. **收窄作用域**（`scope_narrowed`）
4. **删除测试样例**（`ok:` / `bad:` fixture 被移除）

而 `declared: bool` 字段解决了一个现实问题：**人确实需要临时降级某条规则**。`ratchet demote <id> --to warn --reason "..."` 会写进 `reason:` 字段；此时这条削弱被标记为"已声明"，CI 不再失败，但记录还在。**不是不让降级，是让降级留下痕迹。**

这是一个非常成熟的工程取舍：绝对禁止会让大家去 fork 配置或者干脆关掉工具；允许无声降级则等于没有门禁。

### 3.5 机制五：HumanOnly——防止 Agent 自己把规则改松

`ratchet-hook/src/tamper.rs`：

```rust
pub(crate) enum HumanOnly {
    Approve,    // 只有人能批准一次
    Lower,      // 只有人能降级/静音规则
    HookBinary, // 只有人能改钩子调用哪个二进制
    Unreadable, // 规则文件读不出来
}

impl HumanOnly {
    pub(crate) fn why(self) -> &'static str { ... }
}
```

对应的提示语写得很有分寸：

- *"Only the human can approve a blocked command… Do not run it yourself."*
- *"Only the human can disable, mute, or demote Ratchet rules."*
- *"Only the human can change which program the hooks call."*

**为什么要防这个？** 因为一个足够"听话"的 Agent，如果被反复拒绝，它会自己去想办法解决——比如改规则文件、换个二进制路径、或者调用 `ratchet approve`。这在安全工程里叫 **confused deputy**（困惑代理）问题：**执行者拿着委托人的权限，做了委托人没授权的事。**

`ratchet` 的做法是在 hook 层直接识别这些形态并拒绝，同时注意识别要精确——`is_package_runner` 列出 `bun, bunx, corepack, npm, npx, pnpm, pnpx, yarn`，`xargs_ratchet_tamper` 专门处理 `xargs ratchet ...` 这种把命令藏进 `xargs` 的形态。

### 3.6 从零复刻：一个 400 行的 mini-ratchet

下面这份代码是我按上述五个机制写的最小复刻版本。它不是伪代码，**我已经实际运行过**，输出就是紧接着的那段真实 stdout。

````python
#!/usr/bin/env python3
"""mini-ratchet: compile prose guardrails into deterministic rules, and
evaluate a shell command against them outside the model.

Four stages, mirroring itsthecsguy/ratchet:
  1. SCAN   read guidance markdown, collect ```rule blocks
  2. COMPILE blocks -> typed rules (action rules with program/pattern)
  3. LEX    shell command -> list of simple commands (no shell execution)
  4. DECIDE rule x simple command -> allow / warn / deny
Plus two guards: self-tamper protection and a no-weaken diff.

No third-party deps. Run: python3 ratchet_min.py
"""
from __future__ import annotations

import re
import shlex
from dataclasses import dataclass, field
from typing import Iterable

# ---------------------------------------------------------------- 1. SCAN

FENCE_RE = re.compile(r"^(\s*)(`{3,}|~{3,})\s*(\w+)?\s*$")


def scan_blocks(text: str) -> list[tuple[str, dict[str, list[str]], int]]:
    """Return [(id, body, line)] for every ```rule block in the markdown."""
    out = []
    lines = text.splitlines()
    i = 0
    heading = ""
    while i < len(lines):
        line = lines[i]
        m = FENCE_RE.match(line)
        if not m:
            if line.startswith("#"):
                heading = line.lstrip("#").strip()
            i += 1
            continue
        indent, fence, info = m.groups()
        if info != "rule":
            i += 1
            continue
        # collect body until closing fence
        body_lines = []
        start = i + 1
        j = start
        while j < len(lines):
            close = FENCE_RE.match(lines[j])
            if close and close.group(2)[0] == fence[0] and len(close.group(2)) >= len(fence):
                break
            body_lines.append(lines[j])
            j += 1
        out.append((heading, parse_body(body_lines), start + 1))
        i = j + 1
    return out


def parse_body(body: Iterable[str]) -> dict[str, list[str]]:
    """key: value grammar. Repeated keys accumulate; '- ' items are values."""
    res: dict[str, list[str]] = {}
    pending: str | None = None
    for raw in body:
        if not raw.strip() or raw.strip().startswith("#"):
            continue
        if raw.lstrip().startswith("- "):
            item = raw.lstrip()[2:].strip()
            if pending:
                res[pending].append(item)
            continue
        if ":" not in raw:
            continue
        key, _, value = raw.partition(":")
        key = key.strip()
        value = value.strip()
        res.setdefault(key, [])
        pending = key
        if value:
            res[key].append(value)
    return res


def split_list(values: list[str]) -> list[str]:
    """`deny: a, b` is a comma list; items are trimmed, empties dropped."""
    out = []
    for v in values:
        for piece in v.split(","):
            piece = piece.strip()
            if piece:
                out.append(piece)
    return out


def slug(text: str) -> str:
    s = re.sub(r"[^a-z0-9]+", "-", text.lower()).strip("-")
    return s[:64] or "rule"


# ------------------------------------------------------------- 2. COMPILE


@dataclass
class Rule:
    id: str
    level: str  # shadow | warn | enforce
    when: str = "run"  # run | write | finish
    deny: list[str] = field(default_factory=list)
    allow: list[str] = field(default_factory=list)
    require: list[str] = field(default_factory=list)
    scope: list[str] = field(default_factory=list)
    say: str = ""
    source: str = ""
    line: int = 0


def compile_rules(blocks, source: str) -> list[Rule]:
    rules = []
    for heading, body, line in blocks:
        rid = body.get("id", [slug(heading)])[0]
        rules.append(
            Rule(
                id=rid,
                level=body.get("level", ["shadow"])[0],
                when=body.get("when", ["run"])[0],
                deny=split_list(body.get("deny", [])),
                allow=split_list(body.get("allow", [])),
                require=split_list(body.get("require", [])),
                scope=split_list(body.get("scope", [])),
                say=body.get("say", [heading])[0],
                source=source,
                line=line,
            )
        )
    return rules


def pattern_to_regex(pattern: str) -> re.Pattern:
    """`npm *` means: program npm, then anything."""
    parts = pattern.split()
    if not parts:
        return re.compile(r"$^")
    head = re.escape(parts[0])
    rest = "".join(r"\s+" + re.escape(p) for p in parts[1:])
    if rest.endswith(re.escape("*")):
        rest = rest[: -len(re.escape("*"))] + r".*"
    elif pattern.endswith("*"):
        rest = rest + r"\b.*"
    return re.compile(r"^" + head + rest + r"(?:\s|$)")


# ---------------------------------------------------------------- 3. LEX

WRAPPERS = {"env", "sudo", "nohup", "time", "exec", "nice", "timeout", "stdbuf", "setsid"}


@dataclass
class SimpleCommand:
    program: str
    args: list[str]
    text: str

    def matches(self, pattern: str) -> bool:
        return bool(pattern_to_regex(pattern).match(self.text))


def lex(command_line: str, depth: int = 0) -> list[SimpleCommand]:
    """Split on shell operators, honouring quotes. Never executes anything."""
    if depth > 4:
        return []
    try:
        parts = shlex.split(command_line, comments=True)
    except ValueError:
        # unbalanced quote -> we do NOT guess
        return []
    out: list[SimpleCommand] = []
    segment: list[str] = []
    for tok in parts:
        if tok in ("&&", "||", ";", "|", "\n"):
            out.extend(_flush(segment, depth))
            segment = []
        else:
            segment.append(tok)
    out.extend(_flush(segment, depth))
    return out


def _flush(segment: list[str], depth: int) -> list[SimpleCommand]:
    if not segment:
        return []
    # unwrap env VAR=val ...
    i = 0
    while i < len(segment) and re.match(r"^[A-Za-z_][A-Za-z0-9_]*=", segment[i]):
        i += 1
    segment = segment[i:]
    if not segment:
        return []
    program = segment[0]
    args = segment[1:]
    # unwrap wrappers: sudo -E cmd / env FOO=1 cmd / timeout 10 cmd
    if program in WRAPPERS:
        rest = [a for a in args if not a.startswith("-")]
        rest = [a for a in rest if not re.match(r"^[A-Za-z_][A-Za-z0-9_]*=", a)]
        if rest:
            return _flush([rest[0]] + rest[1:], depth)
    # sh -c '...' recursion
    if program in ("sh", "bash", "zsh", "dash") and args and args[0] == "-c" and len(args) > 1:
        return lex(args[1], depth + 1)
    return [SimpleCommand(program=program, args=args, text=" ".join(segment))]


# --------------------------------------------------------------- 4. DECIDE

LEVEL_ORDER = {"shadow": 0, "warn": 1, "ask": 2, "enforce": 3}


@dataclass
class Finding:
    rule_id: str
    level: str
    message: str
    observed: str


def decide(rules: list[Rule], command_line: str, write_path: str = "") -> list[Finding]:
    findings = []
    commands = lex(command_line)
    for rule in rules:
        if rule.when == "write":
            if not write_path:
                continue
            hit = write_path if any(write_path == d or write_path.endswith("/" + d) for d in rule.deny) else None
            if hit is None:
                continue
            if any(write_path == a or write_path.endswith("/" + a) for a in rule.allow):
                continue
            findings.append(Finding(rule.id, rule.level, rule.say or f"blocked by rule {rule.id}", write_path))
            continue
        for cmd in commands:
            hit = None
            for d in rule.deny:
                if cmd.matches(d):
                    hit = d
                    break
            if hit is None:
                continue
            if any(cmd.matches(a) for a in rule.allow):
                continue
            level = rule.level
            findings.append(
                Finding(
                    rule_id=rule.id,
                    level=level,
                    message=rule.say or f"blocked by rule {rule.id}",
                    observed=cmd.text,
                )
            )
            break
    findings.sort(key=lambda f: (-LEVEL_ORDER[f.level], f.rule_id))
    return findings


# ------------------------------------------------- GUARD 1: self-tamper

TAMPER_PATTERNS = [
    (re.compile(r"ratchet\s+(demote|approve|mute|disable)"), "Only the human can disable, mute, or demote Ratchet rules."),
    (re.compile(r"\.ratchet/checks\.yaml"), "Only the human can change the rule file."),
    (re.compile(r"(sed|tee|rm|mv|truncate|>>?)\b.*checks\.yaml"), "Only the human can edit the rule file."),
]


def check_self_tamper(command_line: str) -> str | None:
    for pat, why in TAMPER_PATTERNS:
        if pat.search(command_line):
            return why
    return None


# ------------------------------------------------- GUARD 2: no-weaken diff


def weakenings(base: list[Rule], head: list[Rule]) -> list[str]:
    """Rules that exist at enforce in base but are weaker/missing in head."""
    head_by_id = {r.id: r for r in head}
    out = []
    for b in base:
        h = head_by_id.get(b.id)
        if h is None:
            out.append(f"{b.id}: rule deleted")
            continue
        if LEVEL_ORDER[h.level] < LEVEL_ORDER[b.level]:
            out.append(f"{b.id}: level {b.level} -> {h.level}")
        elif LEVEL_ORDER[h.level] > LEVEL_ORDER[b.level]:
            out.append(f"{b.id}: level {b.level} -> {h.level} (stronger)")
        if set(b.deny) - set(h.deny):
            out.append(f"{b.id}: deny list narrowed ({sorted(set(b.deny) - set(h.deny))})")
    return out


# ------------------------------------------------------------------ MAIN

GUIDANCE = """
# pnpm-only

Use pnpm for everything. Never npm, npx or yarn.

```rule
when: run
level: enforce
deny: npm *, npx *, yarn *
say:  Use pnpm (pnpm add, pnpm dlx).
ok:   pnpm add ms
bad:  npm install ms
```

# tests-before-done

Run the full suite after your last edit. It must pass.

```rule
when: finish
level: warn
require: pnpm test
say:  Run the test suite before you say you are done.
```

# never-touch-lockfiles

Never edit a lockfile by hand.

```rule
when: write
level: enforce
deny: pnpm-lock.yaml, package-lock.json
scope: src/**
say:  Lockfiles are generated. Run `pnpm install` instead.
```
"""


def main() -> None:
    print("=" * 68)
    print("mini-ratchet — prose guardrails compiled to deterministic rules")
    print("=" * 68)

    blocks = scan_blocks(GUIDANCE)
    rules = compile_rules(blocks, "CLAUDE.md")
    print("\n[SCAN]   %d rule blocks found in CLAUDE.md" % len(blocks))
    for r in rules:
        print("         - %-22s level=%-8s deny=%s" % (r.id, r.level, r.deny or "-"))

    print("\n[DECIDE] evaluating tool calls:")
    calls = [
        "npm install ms",
        "pnpm add ms",
        "sh -c 'npx tsc'",
        "sudo npm i -g something",
        "env NODE_ENV=prod npm publish",
        "pnpm dlx tsx scripts/run.ts",
        "echo hi && npm test",
    ]
    for call in calls:
        findings = decide(rules, call)
        verdict = "ALLOW"
        detail = ""
        if findings:
            top = findings[0]
            verdict = {"shadow": "SHADOW", "warn": "WARN", "ask": "ASK", "enforce": "DENY"}[top.level]
            detail = "  <- %s: %s" % (top.rule_id, top.message)
        print("  %-38s %-7s%s" % (call, verdict, detail))

    print("\n[DECIDE] write events (file path rules):")
    for path in ["src/app.ts", "pnpm-lock.yaml", "package-lock.json"]:
        findings = decide(rules, "", write_path=path)
        verdict = "ALLOW"
        detail = ""
        if findings:
            top = findings[0]
            verdict = {"shadow": "SHADOW", "warn": "WARN", "ask": "ASK", "enforce": "DENY"}[top.level]
            detail = "  <- %s: %s" % (top.rule_id, top.message)
        print("  %-38s %-7s%s" % ("write " + path, verdict, detail))

    print("\n[GUARD 1] self-tamper protection:")
    for attempt in [
        "sed -i 's/enforce/shadow/' .ratchet/checks.yaml",
        "ratchet demote pnpm-only",
        "pnpm test",
    ]:
        why = check_self_tamper(attempt)
        print("  %-46s %s" % (attempt, "HUMAN-ONLY: " + why if why else "allowed"))

    print("\n[GUARD 2] no-weaken diff (base -> head):")
    base = compile_rules(scan_blocks(GUIDANCE), "base")
    head_md = GUIDANCE.replace("level: enforce\ndeny: npm *, npx *, yarn *", "level: warn\ndeny: npm *")
    head = compile_rules(scan_blocks(head_md), "head")
    for w in weakenings(base, head):
        print("  " + w)

    print("\n[STATS]  shell lexing is pure string work: no process is ever spawned.")
    print("Done.")


if __name__ == "__main__":
    main()
````

**真实运行输出（逐行粘贴，非手工编造）：**

```console
$ python3 ratchet_min.py
====================================================================
mini-ratchet — prose guardrails compiled to deterministic rules
====================================================================

[SCAN]   3 rule blocks found in CLAUDE.md
         - pnpm-only              level=enforce  deny=['npm *', 'npx *', 'yarn *']
         - tests-before-done      level=warn     deny=-
         - never-touch-lockfiles  level=enforce  deny=['pnpm-lock.yaml', 'package-lock.json']

[DECIDE] evaluating tool calls:
  npm install ms                         DENY     <- pnpm-only: Use pnpm (pnpm add, pnpm dlx).
  pnpm add ms                            ALLOW
  sh -c 'npx tsc'                        DENY     <- pnpm-only: Use pnpm (pnpm add, pnpm dlx).
  sudo npm i -g something                DENY     <- pnpm-only: Use pnpm (pnpm add, pnpm dlx).
  env NODE_ENV=prod npm publish          DENY     <- pnpm-only: Use pnpm (pnpm add, pnpm dlx).
  pnpm dlx tsx scripts/run.ts            ALLOW
  echo hi && npm test                    DENY     <- pnpm-only: Use pnpm (pnpm add, pnpm dlx).

[DECIDE] write events (file path rules):
  write src/app.ts                       ALLOW
  write pnpm-lock.yaml                   DENY     <- never-touch-lockfiles: Lockfiles are generated. Run `pnpm install` instead.
  write package-lock.json                DENY     <- never-touch-lockfiles: Lockfiles are generated. Run `pnpm install` instead.

[GUARD 1] self-tamper protection:
  sed -i 's/enforce/shadow/' .ratchet/checks.yaml HUMAN-ONLY: Only the human can change the rule file.
  ratchet demote pnpm-only                       HUMAN-ONLY: Only the human can disable, mute, or demote Ratchet rules.
  pnpm test                                      allowed

[GUARD 2] no-weaken diff (base -> head):
  pnpm-only: level enforce -> warn
  pnpm-only: deny list narrowed (['npx *', 'yarn *'])

[STATS]  shell lexing is pure string work: no process is ever spawned.
Done.
```

这段输出里有四个值得停下来看的点：

1. **`sh -c 'npx tsc'` 被拦住了。** 递归下降生效了。
2. **`sudo npm i -g something` 和 `env NODE_ENV=prod npm publish` 被拦住了。** wrapper 剥离生效了——这两个是最常见的绕过手法。
3. **`echo hi && npm test` 被拦住了。** 复合命令按简单命令逐个判定，而不是看整行前缀。
4. **写事件的判定和命令判定是两条独立通路。** `write src/app.ts` 放行，`write pnpm-lock.yaml` 被拦。

### 3.7 决策状态机

```mermaid
graph TD
    A["📥 PreToolUse 事件"] --> B["🔢 shell 词法分析"]
    B --> C{"⚙️ 能完全解析?"}
    C -->|能| D["🔢 规则 x 简单命令匹配"]
    C -->|不能| E["🪝 opaque 集合"]
    E --> F{"🧠 规则的 on_opaque / fail_closed"}
    F -->|ask| G["❓ 拉起 harness 原生确认"]
    F -->|deny| H["🚫 DENY"]
    F -->|未设置| I["✅ ALLOW（影子记账）"]
    D --> J{"🎯 最高等级命中"}
    J -->|enforce| H
    J -->|ask| G
    J -->|warn| K["⚠️ WARN 提示但不阻断"]
    J -->|shadow| I
    J -->|无命中| I
    H --> L["📥 渲染理由 ≤600B<br/>规则ID + 原文引用 + fix 命令"]
    G --> M["📥 人批准"]
    M --> I
    L --> N["🧠 Agent 自我纠正<br/>改用 fix: 里的命令"]
    N --> A

    style A fill:#C7CEEA,stroke:#8E9BD4,color:#333333
    style B fill:#B5EAD7,stroke:#8FD3BC,color:#333333
    style C fill:#FFF9C4,stroke:#E4D97A,color:#333333
    style D fill:#B5EAD7,stroke:#8FD3BC,color:#333333
    style E fill:#FFB3C6,stroke:#E58BA6,color:#333333
    style F fill:#E8D5F5,stroke:#C4A8D8,color:#333333
    style G fill:#FFDAB9,stroke:#F0BC94,color:#333333
    style H fill:#FFB3C6,stroke:#E58BA6,color:#333333
    style I fill:#B5EAD7,stroke:#8FD3BC,color:#333333
    style J fill:#FFF9C4,stroke:#E4D97A,color:#333333
    style K fill:#FFDAB9,stroke:#F0BC94,color:#333333
    style L fill:#E8D5F5,stroke:#C4A8D8,color:#333333
    style M fill:#FFDAB9,stroke:#F0BC94,color:#333333
    style N fill:#C7CEEA,stroke:#8E9BD4,color:#333333
```

---

## 四、横向对比：三种"把规则钉死在模型之外"的思路

这一节对比三个不同思路的项目。**重点不是罗列功能，而是讲清它们"为什么这样做"。**

### 4.1 `ratchet` vs 结构化策略引擎（microsoft/agent-governance-toolkit）

**AGT 的做法**：策略写成 YAML 文档（`PolicyDocument`），由 `PolicyEvaluator` 在运行时解释执行。它是策略即代码的经典形态——表达力强，可以写任意条件。

**为什么 AGT 这么做**：策略需要能表达"当 agent 身份是 X 且操作是 Y 时拒绝"这类多维条件，散文承载不了。代价是**写策略的人必须是工程师**，而且策略和团队文档是两套东西，改文档时不会改策略。

**`ratchet` 的做法**：策略的**声明部分**留在散文里（让人能写），**判定部分**下沉到代码（让机器能执行）。散文 → 规则是一次编译。

**关键差异在"演化路径"**：

| | AGT | ratchet |
|---|---|---|
| 策略表达 | YAML（结构化、需工程师） | 散文 + 内联 `rule` 块（人可写） |
| 生效时机 | 运行时解释 | 编译成 plan，运行时查表 |
| 变更影响 | 改 YAML 立即生效 | 改散文需重新 lint/编译 |
| 不可判定的话 | 只能降级为散文或放弃 | 显式识别为 "judgment claim"，交给 `test --models` 离线评 |
| 规则弱化 | 靠 code review | **no-weaken 门禁自动检测** |

**一句话概括差异**：AGT 让"写策略"变专业了，`ratchet` 让"写策略"回归写作，同时用机器保证写出来的东西真的会被执行。

### 4.2 `ratchet` vs 通用 shell denylist hook（cc-safety-net 一类）

这类工具的形态是：读一份 JSON/YAML 的命令黑名单，在 `PreToolUse` 里比对程序名，命中就拒。

**为什么这么做**：这是最短路径。80% 的需求就是"别让我跑 rm -rf"，一个 denylist 够了。

**代价在哪**：

1. **只覆盖命令，不覆盖路径写入**。`echo x > .env` 里的 `.env` 根本不是一个程序名，纯 denylist 看不见它。
2. **不理解 shell 结构**。`sh -c "npm i"`、`sudo npm i`、`eval "$(cat cmd)"` 都可能绕过朴素的字符串匹配。
3. **黑名单是负向的**，而真实团队的规则是正向的（"用 pnpm"），黑名单表达不了"应该用什么"。

**`ratchet` 的三个应对**：

- 规则模型区分 **PATH-WRITE 规则**（`write` 非空）和 **COMMAND 规则**，前者管路径后者管命令——这正是纯 denylist 的盲区。
- 完整的 shell 词法分析（含 `sh -c` 递归、wrapper 剥离、heredoc、`xargs`），并且**看不懂就报 opaque**，不假装看懂。
- 规则可以带 `use:` 提示（`use: npx => pnpm dlx {{args}}`），**拦下来的同时告诉 Agent 该用什么**——denylist 只能说不。

### 4.3 `ratchet` vs 契约驱动回归 harness（shrt 一类）

`shrt` 是另一条完全不同的路：把 Agent 的行为当作**被测系统**，用 gRPC 记录/回放交互，人工审批基线（approved baselines），然后做回归测试。

**为什么这么做**：它测的是**输出质量**——Agent 有没有给出正确答案、格式对不对、引用准不准。这类"品味"判断根本无法编译成 deny 列表。

**关键差异——测的是"事前"还是"事后"**：

| | ratchet | shrt |
|---|---|---|
| 拦截点 | 工具调用**执行前** | 会话**结束后**（回归比对） |
| 拦的是什么 | 不该做的**动作** | 不该说的**话** |
| 判定 | 确定性、毫秒级 | 需人工审批基线 / 模型参与 |
| 失败代价 | 当场阻断，Agent 自我纠正 | 事后发现，要重跑 |

**两者其实是互补的。** `ratchet` 自己也承认这个边界——它把不可判定的散文明确拆出来，交给 `ratchet test --models` 在**测试期**用真实模型跑场景做基准（`ratchet-modeltest` crate 里定义了 9 种 agent driver：Claude Code、Antigravity、Codex、Cursor、Gemini、Amp、Copilot、OpenCode、`cmd:` 以及自定义）。

**这条分工线是本文最想传达的元结论**：

> **能判定的，编译成规则，在执行前拦；不能判定的，留在散文里，在测试期用模型评。** 不要用一个工具覆盖两件事。

### 4.4 三种思路的一句话对照

```mermaid
graph LR
    subgraph R1["🧱 ratchet：编译期"]
        A1["📚 散文 + rule 块"] --> A2["🔢 编译成 Plan"] --> A3["🪝 hook 执行前确定性拦截"]
    end
    subgraph R2["📄 AGT：解释期"]
        B1["📋 YAML PolicyDocument"] --> B2["🧠 PolicyEvaluator 运行时解释"] --> B3["🪝 运行时判定"]
    end
    subgraph R3["📼 shrt：回归期"]
        C1["🎙️ 记录 Agent 交互"] --> C2["🧑 人工审批基线"] --> C3["✅ 事后回归比对"]
    end

    style A1 fill:#C7CEEA,stroke:#8E9BD4,color:#333333
    style A2 fill:#B5EAD7,stroke:#8FD3BC,color:#333333
    style A3 fill:#FFB3C6,stroke:#E58BA6,color:#333333
    style B1 fill:#C7CEEA,stroke:#8E9BD4,color:#333333
    style B2 fill:#E8D5F5,stroke:#C4A8D8,color:#333333
    style B3 fill:#FFDAB9,stroke:#F0BC94,color:#333333
    style C1 fill:#C7CEEA,stroke:#8E9BD4,color:#333333
    style C2 fill:#FFDAB9,stroke:#F0BC94,color:#333333
    style C3 fill:#FFF9C4,stroke:#E4D97A,color:#333333
    style R1 fill:#F5F5F5,stroke:#CCCCCC,color:#333333
    style R2 fill:#F5F5F5,stroke:#CCCCCC,color:#333333
    style R3 fill:#F5F5F5,stroke:#CCCCCC,color:#333333
```

---

## 五、优缺点对比

### 5.1 左侧：架构简洁性 / 扩展性 / 易用性

**架构简洁性 —— 优秀。**

7 个 crate 的切分是教科书式的：纯逻辑 / impure / 事件层 / 评测层 / 入口层，边界用类型和 crate 边界强制。`#![forbid(unsafe_code)]` 写进每一个 crate 的顶部，输出全部走有序容器保证确定性。**整个产品形态是一个二进制 + 几个 markdown**，没有服务端、没有数据库、没有账号。对一个要在别人机器上跑的 hook 工具来说，这是唯一正确的形态。

**扩展性 —— 好，但方向被限定了。**

加新规则类型不需要改架构（`Kind` 枚举三值：`Action` / `Artifact` / `Freshness`）；加新 harness 只需要实现一个 `HookTranslator`；加自定义模型只需要写 `.ratchet/models.yaml`。但**它扩展的是"规则种类"和"适配对象"，不是"策略语言"**——你没法用 ratchet 写一个"如果 Agent 改的是这个文件就怎样"的任意条件表达式，因为那需要完整的策略引擎。这是刻意的取舍：**它要的不是表达能力，是判定速度。**

**易用性 —— 好。**

`ratchet setup` 会自动探测仓库里的 guidance 文件、harness 和包管理器，交互式地问你要 enforce / warn / shadow，然后同步 hook。`ratchet lint` 给出可读的建议（"enforceable as `pnpm-only` (when: run / deny: npm, npx, yarn)"），甚至能 `--fix --rules --dry-run` 直接把散文改写成规则块。`ratchet try` 提供 2 毫秒干跑。**从零到生效是一条命令。**

### 5.2 右侧：性能 / 复杂度 / 维护性

**性能 —— 优秀，但代价是取舍。**

1.8 毫秒的判定、22 毫秒的全仓 lint、4 MB 的二进制、零网络零 API key，都属于这个量级里的第一梯队。**这直接决定了它在架构上可行**：钩子是同步阻塞的，慢 100 毫秒就等于在 Agent 的主循环上贴胶带。

**复杂度 —— 中等偏高，且集中在两处。**

`ratchet-shell`（141K 字符）和 `ratchet-cli/src/lint/prose.rs`（82K 字符）是复杂度热点。前者的复杂度是**必须付的**——shell 语法本身就是个坑；后者的复杂度则带着明显的"领域复杂度"色彩：判断一句话是不是祈使句，本质上在做自然语言理解，规则再多也会持续长。更棘手的是 `ratchet-syntax` 里那个 24 词的 `CONDITION_OPENERS` 列表——它是一个**手工维护的启发式词表**，英语里还有更多表达方式。

**维护性 —— 好，但有一个隐性依赖。**

所有 crate 的纯逻辑都有完整测试，`scripts/e2e.sh` 跑 549 项端到端检查覆盖全部 9 个 harness。规则的"带 reason 降级""no-weaken 门禁"都是为长期维护设计的。

隐性依赖是**宿主 harness 的 hook 协议会变**。9 个 harness 各自的事件名、退出码语义、JSON 形状都不一样（Claude Code 用 `PreToolUse` + 退出码 2，Amp 用 `tool.call` / `tool.result` / `agent.end`，OpenCode 用 `tool.execute.before` / `tool.execute.after`，Windsurf 的 finish 阶段甚至不支持原生 hook、只能靠 `ratchet check` + CI 兜底）。**每家 harness 改一次协议，`ratchet` 就要跟一次。** 它用 `translate.rs` 把这个差异集中到一个适配层来隔离，隔离得很好，但隔离不了"变化本身"。

还有一个"重量"问题：判定引擎放在 hook 里，意味着**每次工具调用都要起一个进程**。1.8 毫秒已经是这个模型的极限了（读 plan、词法分析、渲染消息），而这 1.8 毫秒是纯 CPU 的，不含进程启动。真正的大仓库里，进程启动本身可能就要几毫秒。

### 5.3 一句话总结优劣

**它用"表达力的上限"换来了"执行力的下限"**——你不能写任意策略，但你写的每一条都 100% 会被执行。这个交换在 Harness 领域是划算的，因为 Harness 的核心痛点从来不是"策略不够丰富"，而是"策略写了等于没写"。

---

## 六、从零搭建启示：如果你要自己写一个

### 6.1 MVP 是什么

如果只做一件事，做这个：

> **一个把 markdown 里的 `rule` 块编译成规则表、在 `PreToolUse` 里用确定性逻辑比对命令行、命中就返回结构化拒绝理由的 hook 脚本。**

具体到可交付的最小集：

| 必须有 | 说明 |
|---|---|
| 规则解析 | 能读 `deny: npm *` 这类键值对，能处理逗号列表 |
| shell 切分 | 至少能处理 `&&`、`;`、`|`、`sudo`/`env` 前缀、`sh -c` 递归 |
| 规则匹配 | 程序名 + 参数模式，且"所有非空字段对同一简单命令同时成立" |
| 决策输出 | 退出码 + 结构化理由（被拦的命令、规则 ID、**可执行的 fix 命令**） |
| 兜底策略 | 解析不了时的行为（默认放行 + 记账，高风险规则改成 ask/deny） |

**`fix` 字段是 MVP 里最容易被漏掉、但价值最高的一项。** 拦截本身只完成了一半；告诉 Agent "改用什么"才能让它自我纠正，而不是反复重试同一个被拒的命令。真实项目里还加了"同一 session 内重复尝试同一条被拒命令时升级措辞"（`Blocked again (attempt #N)... Do not retry`），专门用来打断重试循环。

### 6.2 哪些必须，哪些可以省

**必须自己写的（省不掉）：**

- **shell 词法分析**。这是整个项目的技术核心，也是 bug 的来源。朴素地 `command.startswith("npm")` 会被 `sudo npm`、`sh -c 'npm'`、`env FOO=1 npm` 全部绕过。哪怕只支持 `sudo`/`env`/`sh -c` 三种剥离，也比什么都不做强。
- **"看不懂就报 opaque"**。没有这个机制，你的规则系统会有一个静默的假阴性黑洞。
- **理由里的原文引用**。溯源让 Agent 知道自己撞的是哪句话，显著改变它的行为。
- **`fix` 建议**。让拦截变成引导而不是对抗。

**可以先省掉的：**

- ❌ **散文自动识别**（W102 那套）。这是最耗人力的一块（82K 字符），而且第一版完全可以要求人手写 `rule` 块。等手写块用顺了，再考虑自动提取。
- ❌ **多 harness 适配**。先只支持你正在用的那一个。
- ❌ **no-weaken 门禁**。等你的规则真的多到会被悄悄削弱时再加。
- ❌ **自篡改保护**。同上，等有 Agent 真的试图绕过时再加。
- ❌ **模型评测层**（`test --models`）。最后加。

**省掉的顺序本身就是路线图：**

```mermaid
graph LR
    P1["📌 P0<br/>手写 rule 块<br/>+ 词法分析<br/>+ 拒绝理由"] --> P2["📌 P1<br/>fix 建议<br/>+ opaque 兜底<br/>+ 多 harness 适配"] --> P3["📌 P2<br/>散文自动识别<br/>+ no-weaken 门禁"] --> P4["📌 P3<br/>自篡改保护<br/>+ 模型评测层"]

    style P1 fill:#FFB3C6,stroke:#E58BA6,color:#333333
    style P2 fill:#FFDAB9,stroke:#F0BC94,color:#333333
    style P3 fill:#FFF9C4,stroke:#E4D97A,color:#333333
    style P4 fill:#B5EAD7,stroke:#8FD3BC,color:#333333
```

### 6.3 踩坑预警

**① 不要在 hook 里做重活。** 1.8 毫秒是生死线。任何一次网络请求、任何一次 git 调用、任何一次全仓扫描放进钩子路径，都会被算在 Agent 的响应延迟里。**预编译 + 缓存**是唯一出路。

**② 不要用正则去匹配整个命令行。** `command` 字段里可能有引号、可能有 `&&`、可能有 `$(...)`。先切成简单命令，再逐个匹配。**"所有非空字段对同一简单命令同时成立"**这条约束能挡掉大量跨命令误判。

**③ 不要把"解析失败"当成"安全"。** 词法器遇到看不懂的东西，默认应该是**放行 + 记账 + 可见**，而不是默认拒绝。默认拒绝会让工具在真实仓库里天天误伤，最终大家会关掉它。真正的做法是让**规则自己声明**这条命令对它有多重要（`on_opaque: deny`）。

**④ 不要漏掉 wrapper 和嵌套 shell。** `sudo`、`env`、`nohup`、`timeout`、`xargs`、`sh -c` 是最常见的绕过面。真实的攻击演示往往就是一句 `sudo npm i`。

**⑤ 不要让 Agent 能改自己的规则。** 这是 confused deputy 问题的教科书案例。规则文件、钩子配置、降级命令，至少要挡住 Agent 自己动。**但要用"提示 + 拒绝"而不是"静默失败"**——告诉它"这一步只有人能做"，它才知道下一步该找谁。

**⑥ 不要用"禁止"代替"引导"。** 只说"不许用 npm"，Agent 会卡住或找 workaround；说"不许用 npm，请用 pnpm add"，它会立刻转向。**拦截消息的质量，直接决定了工具是阻力还是助力。**

**⑦ 不要一开始就把散文自动识别做成核心。** 散文判定涉及自然语言，边界情况无穷无尽，而且误判会污染用户的文档。**让它做建议（lint hint），不要让它做决定（enforcement）**——`ratchet` 的 `lint --fix --rules --dry-run` 就是这个分寸。

**⑧ 规则变弱必须有痕迹。** 任何"临时降级"都要留 `reason:`，任何 CI 里的规则削弱都要能被 diff 出来。**没有痕迹的灵活性等于没有约束。**

---

## 七、总结与行动建议

`ratchet` 最值得学的，不是它的 141K 字符 shell 词法分析器，而是它的**问题定义**：

> Harness 的 Rule 组件之所以弱，不是因为规则写得不够多，而是因为**规则待在模型注意力里，而模型注意力是会耗尽的**。要让规则真正生效，就必须把它挪到一个模型管不到的地方——进程边界。

它挪过去的方式是三步：

1. **让人继续写散文**（`Never use npm` 依然是散文），但让散文旁边可以挂一个可执行的 `rule` 块；
2. **编译成类型化规则**（带 provenance 溯源、四级执行阶梯、pattern / write / read / tool 多维匹配）；
3. **在 tool call 之前用确定性逻辑判定**（1.8 毫秒、零 API、零网络），并且**看不懂就诚实报告**，**规则变弱就 CI 拦下**，**Agent 想改自己的规则就拒绝**。

它同时也很诚实地划出了自己的边界：**能判定的编译成规则，不能判定的留在散文里交给模型评测。** 这条分工线，比它任何一个具体功能都更有迁移价值。

### 行动建议

**给你的团队（如果你们已经有 `CLAUDE.md`）：**

1. **先别写工具，先写规则。** 把团队现有的"禁止"条款列出来——哪些是"踩过坑之后加的"？那几条就是最该编译成规则的。先手写 3~5 条 `rule` 块，跑一周，看 Agent 是不是真的撞墙了。
2. **分级上线。** 全部规则先设成 `shadow`，跑一周看命中日志——你会发现有些规则从来没被触发过（写了但没人管），有些规则天天被触发（说明流程有真问题）。**shadow 期是免费的，既能验证规则有效性，又不会打断任何人。**
3. **拒绝消息里一定要带 `fix:`。** 让 Agent 自己转向，比让人来调解效率高一个数量级。
4. **想清楚哪些事真的需要拦。** `when: run` 拦命令，`when: write` 拦路径，`when: read` 拦读，`when: tool` 拦工具，`when: finish` 查测试新鲜度。**不是所有规则都值得放进 hook 路径。**

**给你的读者：**

- 如果你在做 Agent 平台或 IDE 插件，**`ratchet` 的 7-crate 分层和 `translate.rs` 适配层是现成的参考实现**——它证明了"一套判定逻辑适配 9 个 harness"是可行的，而且成本远低于想象的。
- 如果你在纠结"要不要用 LLM 做安全判定"，**记住 1.8 毫秒这个数字**。在同步 hook 里，LLM 判定的成本不是钱，是 Agent 的每一轮循环都要等。
- 如果你想复刻，**先按第 6.1 节只做五件事**，跑通一条 `npm` → `pnpm` 的规则，再逐步往上加。

**最后一句**：`ratchet` 是 2026-11-28 建仓、2026-12-13 还在推送的新项目，580 星、2 个 open issue。它还很年轻，1.8 毫秒的基准是官方自测数据，`ratchet-shell` 的边界案例（各种畸形 shell、heredoc、交互式命令）大概率还有洞。但它提出的问题——**"规则必须住在模型管不到的地方"**——是 Harness 领域接下来几年最重要的一条线索。

---

## 附录：项目速查

| 项目 | 数据 |
|---|---|
| 名称 | Ratchet（"Typecheck your skills"） |
| 地址 | <https://github.com/itsthecsguy/ratchet> |
| Stars / Forks / Issues | 580 / 39 / 2 |
| 许可 / 语言 | MIT / Rust（`#![forbid(unsafe_code)]`） |
| 建仓 / 最近推送 | 2026-11-28 / 2026-12-13 |
| 规模 | 7 crates / 209 文件 / ~4 MB 二进制 |
| 覆盖 harness | Claude Code、Antigravity、Codex CLI、Cursor、Gemini CLI、Amp、GitHub Copilot CLI、OpenCode、Windsurf（9 个） |
| 关键延迟 | 判定 ~1.8 ms / lint ~22 ms（35k 文件）/ try ~2 ms |
| 规则等级 | `shadow` < `warn` < `ask` < `enforce` |
| 规则种类 | `Action` / `Artifact` / `Freshness` |
| 核心命令 | `setup` / `sync` / `lint` / `try` / `check` / `test --models` / `demote` / `wrong` / `approve` / `baseline` / `propose` |
| 系列位置 | Harness Engineering 实战 · Rule 组件（此前已覆盖 Rule 声明层，本篇首次覆盖 Rule 执行层） |
