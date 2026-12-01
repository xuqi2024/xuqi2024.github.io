---
title: 【design.md】核心架构与设计原理深度解析：Google Labs 如何让 Coding Agent 读懂设计系统
date: 2026-12-01 09:00:00
description: 深度解析 google-labs-code/design.md 的架构与设计原理：DESIGN.md 格式如何把设计 token 与散文理念结合成一个 Coding Agent 可消费的设计契约；11 条 lint 规则、配置驱动的规范、外部引用解析、token 导出与 diff 的实现细节；以及源码中 20 余处自陈缺陷与工程取舍。
tags: [Agent, design.md, 设计系统, 规范, 架构分析, linter, Google Labs, 前端工程, 代码质量]
categories: [AI, 项目评测]
---

## 引子：Agent 会写代码，但不会做设计

2026 年 Coding Agent 的能力曲线已经相当陡峭。让它写一个 React 组件、接一个 API、修一个 bug、甚至重构整个仓库，它都能干。

但只要任务里出现"设计"两个字，一切就开始塌方。

你让 Agent 做一个"企业级后台管理系统"，它会给你生成 `#3B82F6` 蓝色的主按钮、16px 的圆角、`font-family: system-ui`。第二次开新会话，它可能换成 `#2563EB`。第三次，间距从 8px 跳到 10px。

问题不在模型。在**上下文**。

Agent 每次生成界面时，手里只有一句模糊的 prompt 和从代码库里扒下来的零散样式片段。它没有"这个产品的视觉基调是什么"这个持续存在的答案。于是每次生成都是一次独立的即兴创作——单看每一次都没毛病，合起来却像五个不同的产品拼在一起。

行业给出的标准答案是 **design token**。Figma 导出 JSON、Style Dictionary 转 Tailwind/STYLEOVR、Tokens Studio 同步仓库。这套工具链解决的是"值的精确传递"：让 `#1A1C1E` 这个颜色在设计和代码之间不丢失。

但 token 解决不了一个更根本的问题。**光有值，没有意图。**

两个颜色都是 `#1A1C1E`，一个是"深墨，用于标题与正文"，另一个是"品牌黑，来自 2024 年一次没通过评审的改版"。token 文件对这两种情况的描述完全一致。Agent 读到的也完全一致。

Google Labs 在 2026 年 4 月发布的 [`google-labs-code/design.md`](https://github.com/google-labs-code/design.md) 试图正面回答这个问题。它的 README 第一句就写得很清楚：

> A format specification for describing a visual identity to coding agents. DESIGN.md gives agents a persistent, structured understanding of a design system.

到本文写作时，这个仓库已经有 **⭐ 29,235 star、2,365 fork**，Apache-2.0 协议，165 个文件，主体是一份 624 行的格式规范文档加一个 30 余模块的 TypeScript linter。

这可能是 2026 年最值得细看的一个小项目——它小，但切口极准。

---

## 项目定位：一份给 Agent 读的"设计契约"

### 它到底解决什么问题

先说清楚它**不是**什么。design.md 不是设计工具，不画 UI，不生成代码，不连 Figma。它不产出任何视觉产物。

它产出的是一份**声明式契约**——一个 `DESIGN.md` 文件，放进仓库根目录，Agent 每次开工前读它，就知道这个产品的视觉该怎么定。

它的定位可以拆成三层：

| 层次 | 传统方案 | design.md 的做法 |
|:-----|:----------|:-----------------|
| 值的传递 | design token（JSON/CSS 变量） | YAML front matter 里的 token，**但只是上下文** |
| 意图的传递 | 散落在 Figma 注释、Notion 文档、口头评审 | **markdown 散文正文，规范的主体** |
| 一致性的保证 | CI 里跑 Stylelint / token lint | `npx @google/design.md lint` —— 11 条规则，结构化 JSON 输出 |

关键在第二层。design.md 的哲学文档 [PHILOSOPHY.md](https://github.com/google-labs-code/design.md/blob/main/PHILOSOPHY.md) 里有句话，是整个项目的立论基础：

> **The quality of a generated design is determined less by the precision of its values than by how clearly the intent is described.**

（生成设计的质量，与其说取决于数值有多精确，不如说取决于意图被描述得有多清楚。）

### 一个真实的 DESIGN.md 长什么样

这是仓库自带的示例 `examples/atmospheric-glass/DESIGN.md`，我们截取它的关键结构：

```yaml
---
name: Atmospheric Glass
colors:
  surface: "#0b1326"
  surface-container-high: "#222a3d"
  on-surface: "#dae2fd"
  primary: "#ffffff"
  on-primary: "#2f3131"
typography:
  display-lg:
    fontFamily: Inter
    fontSize: 84px
    fontWeight: "700"
    lineHeight: 90px
    letterSpacing: -0.04em
```

散文部分则是这样：

```markdown
## Overview

Atmospheric Glass treats the interface as a pane of frosted glass suspended
in deep space. Surfaces are translucent layers, never opaque blocks. Depth
comes from blur and luminance, not from drop shadows.

## Colors

- **Surface (#0b1326):** The deep backdrop. Every surface floats above it.
- **Primary (#ffffff):** Maximum-contrast action color, reserved for the
  single most important action on any screen.
```

看到区别了吗？token 给出"这个颜色是 `#0b1326`"，散文给出"这是一个悬浮在深空里的磨砂玻璃界面，深度来自模糊和亮度，而不是投影"。

**后者才是 Agent 真正需要的。**

### 仓库规模速览

| 项 | 值 |
|:---|:---|
| Star / Fork | ⭐ 29,235 / 2,365 |
| License | Apache-2.0 |
| 创建时间 | 2026-04-10（约 7.5 个月） |
| 主语言 | TypeScript |
| Tree 节点 | 165 |
| 核心文档 | `docs/spec.md` 624 行 / 27,757 B |
| Linter 源码 | `packages/cli/src/linter/` 约 30 个规则与模块 |
| 格式版本 | `alpha` |

165 个节点，属于典型的小而专项目。整个 `packages/cli/src/linter/` 目录下光规则就有 11 条独立实现 + 对应测试。

---

## 整体架构：两层文档、一个引擎

design.md 的架构比它的大小看起来更工整。整个系统可以拆成四层：

```mermaid
flowchart TB
    subgraph L0["输入层 · DESIGN.md 文档"]
        FM["YAML front matter<br/>机器可读 token"]
        BODY["markdown 散文正文<br/>设计理念与约束"]
        EXT["外部 @ 引用<br/>指向组件源码 / token 文件"]
    end

    subgraph L1["解析层 · parser"]
        PH["handler.ts<br/>remark AST 解析<br/>切分 H2 section"]
        ER["external-refs.ts<br/>外部引用与锚点提取"]
    end

    subgraph L2["模型层 · model"]
        MH["handler.ts<br/>token 树遍历<br/>点分路径构建"]
        CP["color-parser.ts<br/>8 类颜色函数族解析"]
        GC["buildCollisionGuard<br/>flat vs grouped 冲突检测"]
    end

    subgraph L3["规则层 · linter"]
        RN["runner.ts<br/>11 条规则顺序执行<br/>findings 聚合"]
        RULES["rules/<br/>broken-ref / contrast-ratio<br/>unknown-key / orphaned-tokens ..."]
        FIX["fixer/handler.ts<br/>分级修复建议"]
    end

    subgraph L4["消费层 · CLI"]
        LINT["lint 子命令<br/>结构化 JSON + exit code"]
        DIFF["diff 子命令<br/>token 级回归检测"]
        EXP["export 子命令<br/>4 种目标格式"]
        SPEC["spec 子命令<br/>输出规范供 agent 注入"]
    end

    FM --> PH
    BODY --> PH
    PH --> ER
    PH --> MH
    MH --> CP
    MH --> GC
    ER --> RN
    MH --> RN
    RN --> RULES
    RULES --> FIX
    RN --> LINT
    LINT --> DIFF
    LINT --> EXP
    RN --> SPEC
```

这张图里有一个值得注意的设计：**规范本身是生成产物**。

`docs/spec.md` 的开头两行写着：

```markdown
<!-- Generated from spec.mdx + spec-config.ts -->
<!-- Do not edit directly. Run `bun run spec:gen` to regenerate. -->
```

也就是说，规范文档不是手写维护的 Markdown，而是由 `spec.mdx`（模板）+ `spec-config.yaml`（配置）编译出来的。`spec-gen/generate.ts` 里还有一个 `--check` 模式，会逐行报告第一处差异——这是典型的 CI 防漂移设计。

而 `spec` 子命令更直接：

```bash
npx @google/design.md spec --rules
```

输出的就是可以直接塞进 Agent prompt 的规范文本。这是整个项目最容易被忽视但可能最重要的一个设计：**规范是给 Agent 读的，不是给人读的**。

---

## 核心机制一：解析层——双层文档如何被拆开

### 一次 parse 拿到全部

解析层用的是 `remark` 家族（`unified` + `remark-parse` + `remark-frontmatter`）：

```typescript
// 来自 packages/cli/src/linter/parser/handler.ts:43-63
visit(ast, (node) => {
  if (node.type === 'yaml') {
    const yamlNode = node as Yaml;
    blocks.push({
      yaml: yamlNode.value,
      block: 'frontmatter',
      startLine: node.position?.start.line ?? 1
    });
  }

  if (node.type === 'code') {
    const codeNode = node as Code;
    if (codeNode.lang === 'yaml' || codeNode.lang === 'yml') {
      blocks.push({
        yaml: codeNode.value,
        block: blockIndex,
        startLine: node.position?.start.line ?? 1
      });
      blockIndex++;
    }
  }
```

一次 parse 出来的 AST 里，front matter 是 `node.type === 'yaml'` 的节点，markdown 里交织的 ```yaml 代码块是 `node.type === 'code' && (lang === 'yaml' || lang === 'yml')` 的节点。

这解释了规范里允许的两种 token 布局：

````markdown
---
name: Heritage
colors:
  primary: "#1A1C1E"
---

## Colors

```yaml
colors:
  secondary: "#6C7278"
```
````

front matter 放全局 token，正文里每个 `##` section 可以再放自己的 YAML 块。**两种布局产出等价的 token 空间。**

### section 切分用行号而不是 AST

值得注意的是 `##` section 的切分方式：

```typescript
// 来自 packages/cli/src/linter/parser/handler.ts:92-104
for (let i = 0; i < headingsWithLines.length; i++) {
  const current = headingsWithLines[i];
  if (!current) continue;

  const next = headingsWithLines[i + 1];
  const startIdx = current.line - 1;
  const endIdx = next ? next.line - 1 : contentLines.length;

  documentSections.push({
    heading: current.text,
    content: contentLines.slice(startIdx, endIdx).join('\n')
  });
}
```

用行号切片，而不是用 AST 的 children 数组。理由不难猜——散文段落里的 token 引用（`{colors.paper}`）和锚点匹配都需要原始行号上下文，AST 会丢掉这些。

这里也暴露出一个诚实的局限：**sourceMap 只到顶层 key，且 `column` 恒为 0**（`parser/handler.ts:184`）。也就是说，定位信息只精确到"这个 token 块从第几行开始"，没有列级定位，也给不出某个 key 的精确行号。

### 外部引用的 6 条硬约束

design.md 支持在散文里引用外部文件：

```markdown
## Components

- **Buttons** → `@components/button.html` — `button-primary`, `button-secondary`
```

解析规则相当严格（`parser/external-refs.ts:47-81`）：

1. 必须以 `@` 开头
2. 路径中不得含空白
3. 不得含反斜杠
4. fragment 只能有一段
5. 必须有合法扩展名，且扩展名匹配 `/^[a-zA-Z][a-zA-Z0-9]*$/`
6. 主干不得是纯点（挡住 `..`）

只有 **inline code span** 里的 `@path#fragment` 才会被识别，普通正文里的 `@` 不管。

fragment 的锚点匹配分两套实现：

- **Markdown**：GitHub slug 规则，外加"折叠连字符"变体（`color--contrast` 和 `color-contrast` 都收）
- **HTML**：手写扫描器，只认 `id` 属性，跳过 `<script>` / `<style>`，并且会把 HTML 注释里的 `COMPONENT: xxx` 也收成锚点

---

## 核心机制二：模型层——token 树的扁平化与冲突守卫

### 点分路径在模型层构建

解析层不负责构建 token 路径，那是模型层的事：

```typescript
// 来自 packages/cli/src/linter/model/handler.ts:585-601
function traverseTokenTree(node, prefix, visit) {
  for (const [key, value] of Object.entries(node)) {
    const path = prefix ? `${prefix}.${key}` : key;
    if (isPlainObject(value)) {
      traverseTokenTree(value, path, visit);
    } else {
      visit(path, value);
    }
  }
}
```

于是嵌套的 YAML：

```yaml
colors:
  light:
    surface: "#ffffff"
```

会被扁平化成 `colors.light.surface`，然后进 `symbolTable` 时再加 category 前缀，形成一张扁平的查表。规范里明确允许这种写法：

> **Grouped token sub-map** | Flatten to dot-separated token path | `colors.light.surface`, `typography.sm.headline-lg`

### flat vs grouped 冲突守卫

这是模型层最实用的一个机制。

`colors.primary-light`（扁平）和 `colors.primary.light`（分组）**扁平化后是同一个路径**。design.md 用一个专门的守卫函数处理：

```typescript
// 来自 packages/cli/src/linter/model/handler.ts:288-313
function buildCollisionGuard(
  category: string,
  findings: Finding[],
): (name: string) => boolean {
  const seenKeys = new Set<string>();
  const seenNormalized = new Map<string, string>();
  return (name: string): boolean => {
    const normalized = name.replace(/\./g, '-');
    if (seenKeys.has(name)) {
      findings.push({
        severity: 'error',
        path: `${category}.${name}`,
        message: `Duplicate token path '${category}.${name}' detected.`,
      });
      return true;
    }
    if (seenNormalized.has(normalized)) {
      findings.push({
        severity: 'error',
        path: `${category}.${name}`,
        message: `Grouped ${category} token flattens to '${normalized}', which is already defined.`,
      });
      return true;
    }
    seenKeys.add(name);
    seenNormalized.set(normalized, name);
    return false;
  };
```

错误信息长这样（`${category}` 会被替换成实际类别）：

```text
Grouped colors token flattens to 'brand-primary', which is already defined.
```

注意注释里写明的调用方式：

> so callers can skip it with a simple `if (isCollision(name)) return;`

**先出现的赢，后出现的被丢弃**——这是一个顺序依赖的行为，源码里没有明确文档化。

还有一个盲区：**motion 没有冲突守卫**。守卫函数只在 colors / typography / rounded / spacing 四类上调用（`model/handler.ts:63`、`:90`、`:102`、`:134`），motion 不在其中。

### 颜色解析器：8 类函数族

`model/color-parser.ts` 有 595 行，支持的颜色格式相当全：

| 格式族 | 说明 |
|:-------|:-----|
| hex | `#RGB` / `#RRGGBB` / `#RRGGBBAA` |
| `rgb()` / `rgba()` | 百分比按 refMax=255 归一 |
| `hsl()` / `hsla()` | s/l 按 refMax=1 归一，hue 支持 deg/grad/rad/turn |
| `hwb()` | |
| `lab()` | L 按 refMax=100 归一 |
| `lch()` | |
| `oklab()` | L 按 refMax=1 归一 |
| `oklch()` | |
| `color-mix()` | **仅支持 `in srgb`** |
| 命名色 | CSS 命名色 |

`color-mix()` 的限制是源码里逐字写明的：

```typescript
// 来自 packages/cli/src/linter/model/color-parser.ts:202-204
return null; // We only support "in srgb" blending standard
```

`color-mix(in oklab, ...)` 直接解析失败——不是降级，是返回 `null`。

---

## 核心机制三：规则引擎——11 条规则的三档严重度

### 规则表是固定的

```typescript
// 来自 packages/cli/src/linter/linter/rules/index.ts:30-43
/** The default set of lint rule descriptors, in order. */
export const DEFAULT_RULE_DESCRIPTORS: RuleDescriptor[] = [
  brokenRefRule,
  missingPrimaryRule,
  contrastCheckRule,
  orphanedTokensRule,
  tokenSummaryRule,
  missingSectionsRule,
  missingTypographyRule,
  sectionOrderRule,
  unknownKeyRule,
  tokenLikeIgnoredRule,
  omittedRule,
];
```

11 条规则，顺序固定。规则可以用两种形态存在——裸函数 `LintRule` 或带元信息的 `RuleDescriptor`：

```typescript
// 来自 packages/cli/src/linter/linter/rules/types.ts:30-35
export interface RuleDescriptor {
  name: string;
  severity: Severity;
  description: string;
  run: (state: DesignSystemState) => RuleFinding[];
}
```

`Severity` 类型本身定义在 `packages/cli/src/linter/spec.ts`，取值为 `'error' | 'warning' | 'info'` 三档。

严重度三档：**`error` / `warning` / `info`**。

### 11 条规则全表

| 规则 | 严重度 | 检查什么 |
|:-----|:-------|:---------|
| `broken-ref` | **error** | 未解析的 token 引用 `{colors.primary}`、未知组件子 token、越界或损坏的外部 `@` 引用 |
| `missing-primary` | warning | 定义了颜色但没有 `primary` —— Agent 会自己编一个 |
| `contrast-ratio` | warning | 组件 `backgroundColor`/`textColor` 对低于 WCAG AA 最低 4.5:1 |
| `orphaned-tokens` | warning | 定义了颜色 token 但没有任何组件引用它 |
| `token-summary` | info | 汇总每个 section 定义了多少 token |
| `missing-sections` | info | 其他 token 存在时，可选 section（spacing / rounded）缺失 |
| `missing-typography` | warning | 定义了颜色但没有 typography token —— Agent 会用默认字体 |
| `section-order` | warning | section 顺序偏离规范定义的规范序 |
| `unknown-key` | warning | 顶层 YAML key 看起来像已知 schema key 的拼写错误（如 `colours:` → `colors:`）；**自定义扩展 key 保持沉默** |
| `token-like-ignored` | warning | 未知顶层 key 的值长得像 token（hex 色、字体名、尺寸），说明它可能被丢了或拼错了 |
| `omitted-rules` | info | 校验 `omitted` 配置映射里的未知或冗余 section |

**只有 `broken-ref` 是 error 级**，其余全是 warning / info。这个分布很能说明问题——design.md 对"结构性问题"零容忍，对"审美问题"保持克制。

### CLI exit code 只看 error

```typescript
// 来自 packages/cli/src/commands/lint.ts:50-53
process.exitCode = report.summary.errors > 0 ? 1 : 0;
```

warning 不会让 CI 失败。这是有意的：CI 里跑 `design.md lint` 卡住整个构建，对一个还在演进中的 alpha 格式来说是灾难性的。

### 三条最有意思的规则

#### ① `unknown-key`：只抱怨"看起来像 typo"的键

这是全文最精巧的规则。它的前提写在注释里：

```typescript
// 来自 packages/cli/src/linter/linter/rules/unknown-key.ts:23-28
/**
 * Unknown key — warns when a top-level YAML key looks like a typo of a known
 * schema key. The DESIGN.md schema is intentionally extensible (custom keys
 * are allowed), so only close matches to known keys are reported; unrelated
 * extension keys stay silent.
 */
```

"schema 是**故意可扩展**的，所以只对已知键的近似匹配报警，无关的扩展键保持沉默。"

实现是 Levenshtein 编辑距离，阈值 2：

```typescript
// 来自 packages/cli/src/linter/linter/rules/unknown-key.ts:20-21
/** Max edit distance to consider a typo (not a custom key). */
const MAX_TYPO_DISTANCE = 2;
```

而这里有一个**教科书级的性能注释**：

```typescript
// 来自 packages/cli/src/linter/linter/rules/unknown-key.ts:37-41
// Edit distance is at least the length difference, so a key whose length
// differs from a known key by more than the typo threshold can never be a
// typo — skip the O(n*m) distance computation for it. This keeps the rule
// cheap on long, attacker-supplied keys without changing any result.
if (Math.abs(key.length - known.length) > MAX_TYPO_DISTANCE) continue;
```

"编辑距离至少是长度差，所以长度差超过阈值的键永远不可能是 typo——跳过 O(n*m) 的距离计算。这让规则在长且攻击者可控的键上保持廉价，且不改变任何结果。"

利用的是"编辑距离 ≥ 长度差"这个数学事实，**零结果差异**地剪掉绝大部分计算。这是本系列见过最漂亮的一处注释。

配套的 Levenshtein 实现是标准的 DP：

```typescript
// 来自 packages/cli/src/linter/linter/rules/levenshtein.ts:16-30
export function levenshtein(a: string, b: string): number {
  const m = a.length;
  const n = b.length;
  const dp: number[][] = Array.from({ length: m + 1 }, (_, i) =>
    Array.from({ length: n + 1 }, (_, j) => (i === 0 ? j : j === 0 ? i : 0))
  );
  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      dp[i]![j] = a[i - 1] === b[j - 1]
        ? dp[i - 1]![j - 1]!
        : 1 + Math.min(dp[i - 1]![j]!, dp[i]![j - 1]!, dp[i - 1]![j - 1]!);
    }
  }
  return dp[m]![n]!;
}
```

**但有一个边界**：`knownSet.has(key)` 是大小写敏感的，所以 `Colors` 会被当成 typo 报 "did you mean colors?"；而 `rounding`（距离 3）**被沉默**——明确的"宁漏勿误"取舍。

#### ② `token-like-ignored`：管"语义维度"的兜底

`unknown-key` 管拼写，`token-like-ignored` 管语义。后者检查的是"你可能有一个 key 拼错了，也可能有一个 key 被整个丢掉了"。

它的判据是：未知顶层 key 的值如果长得像 token（hex 颜色、字体名、带单位的尺寸），就警告。

两条规则合起来构成双保险：**拼写维度** + **语义维度**。

#### ③ `contrast-ratio`：WCAG AA 检查

```typescript
// 来自 packages/cli/src/linter/linter/rules/contrast-ratio.ts:19
const WCAG_AA_MINIMUM = 4.5;
```

亮度计算在模型层：

```typescript
// 来自 packages/cli/src/linter/model/handler.ts:545-549
// (L1 + 0.05) / (L2 + 0.05)
```

只有 AA 一档（4.5:1），没有 AAA（7:1），也没有大字号豁免（3:1）。

---

## 核心机制四：`diff` 与 `export`——契约的演进管理

### diff：只做 token 级比较

```typescript
// 来自 packages/cli/src/commands/diff.ts:59-80
const diff = {
  tokens: {
    colors: diffMaps(beforeReport.designSystem.colors, afterReport.designSystem.colors),
    typography: diffMaps(beforeReport.designSystem.typography, afterReport.designSystem.typography),
    rounded: diffMaps(beforeReport.designSystem.rounded, afterReport.designSystem.rounded),
    spacing: diffMaps(beforeReport.designSystem.spacing, afterReport.designSystem.spacing),
    components: diffMaps(
      serializeComponents(beforeReport.designSystem.components),
      serializeComponents(afterReport.designSystem.components),
    ),
  },
  findings: {
    before: beforeReport.summary,
    after: afterReport.summary,
    delta: {
      errors: afterReport.summary.errors - beforeReport.summary.errors,
      warnings: afterReport.summary.warnings - beforeReport.summary.warnings,
    },
  },
  regression: afterReport.summary.errors > beforeReport.summary.errors
    || afterReport.summary.warnings > beforeReport.summary.warnings,
};
```

`diffMaps` 的实现也很朴素：

```typescript
// 来自 packages/cli/src/utils.ts:178-200
export function diffMaps<V>(
  before: Map<string, V>,
  after: Map<string, V>,
): { added: string[]; removed: string[]; modified: string[] } {
  const added: string[] = [];
  const removed: string[] = [];
  const modified: string[] = [];

  for (const key of after.keys()) {
    if (!before.has(key)) {
      added.push(key);
    } else if (JSON.stringify(before.get(key)) !== JSON.stringify(after.get(key))) {
      modified.push(key);
    }
  }

  for (const key of before.keys()) {
    if (!after.has(key)) {
      removed.push(key);
    }
  }

  return { added, removed, modified };
}
```

`modified` **只给 key 列表，不给 before/after 的值**——你得自己去 git diff 看具体改了什么。

**regression 的判定**是"after 的 errors 或 warnings **严格大于** before"，而 `delta` 是有符号差值。两者语义不一致：errors 减少但 warnings 增加 → delta 里 errors 是负的、warnings 是正的，但仍被判为 regression。

### export：4 种目标格式

```bash
npx @google/design.md export --format json-tailwind DESIGN.md > tailwind.theme.json
npx @google/design.md export --format css-tailwind DESIGN.md > theme.css
npx @google/design.md export --format dtcg DESIGN.md > tokens.json
```

| 格式 | 输出 |
|:-----|:-----|
| `json-tailwind` | Tailwind v3 `theme.extend` 配置对象 |
| `css-tailwind` | Tailwind v4 `@theme { ... }` 块，用 CSS 变量命名空间 |
| `tailwind` | `json-tailwind` 的别名 |
| `dtcg` | W3C Design Tokens Format Module 2025.10 |

**DTCG 导出器里藏着全文最值钱的一段注释**：

```typescript
// 来自 packages/cli/src/linter/dtcg/handler.ts:151-152
// Never guess: a dimension lineHeight read as a multiplier (e.g. 22px → 22)
// is silently wrong. Omit it and tell the caller instead.
```

"绝不猜测：一个维度型 lineHeight 被当作倍率读（例如 22px → 22）是静默错误的。省略它，然后告诉调用方。"

**"silently wrong"（静默地错）是软件工程里最危险的一类 bug。** 一个 `22px` 的 lineHeight 如果被误读成 `22` 倍，渲染出来的行高会是 22 倍字号——页面直接炸掉，但工具不会报错。

于是它选择：省略 + 产出结构化 warning。

```typescript
// 来自 packages/cli/src/linter/dtcg/handler.ts:156-160
warnings.push({
  code: 'LINE_HEIGHT_NOT_CONVERTIBLE',
  path: `${path}.lineHeight`,
  message: `lineHeight '${typo.lineHeight.value}${typo.lineHeight.unit}' cannot be converted to a unitless DTCG multiplier with ${fontSizeDesc}; lineHeight was omitted.`,
});
```

同一文件里还有另外两个诚实的选择：

```typescript
// 来自 packages/cli/src/linter/dtcg/handler.ts:20-24
/** DESIGN.md has no required letterSpacing field; DTCG typography requires one. */
const DEFAULT_LETTER_SPACING: Readonly<DtcgDimensionValue> = Object.freeze({ value: 0, unit: 'px' });

/** Root font size assumed when converting between px and rem. */
const ROOT_FONT_SIZE_PX = 16;
```

DTCG 强制要求 `letterSpacing`，DESIGN.md 不要求——缺失时**静默补 `0px`**。px↔rem 换算**假定根字号 16px**。

还有一个安全细节：

```typescript
// 来自 packages/cli/src/linter/dtcg/handler.ts:26-30
const UNSAFE_OBJECT_KEYS: ReadonlySet<string> = new Set([
  '__proto__',
  'constructor',
  'prototype',
]);
```

导出到 JSON 时防原型污染。

---

## 核心机制五：`spec`——把规范本身变成 Agent 的输入

这是最容易被忽略、但可能最有长期价值的一个子命令。

```bash
npx @google/design.md spec
npx @google/design.md spec --rules
npx @google/design.md spec --rules-only --format json
```

README 里的说明一针见血：

> Output the DESIGN.md format specification (useful for injecting spec context into agent prompts).

**输出的规范可以直接注入 Agent prompt。** 这意味着 Agent 不只是"读你的 DESIGN.md"，还可以"读这份格式规范，从而知道怎么写一份合格的 DESIGN.md"。

这个闭环很关键。想象一下：你在项目里放一份 `DESIGN.md`，Agent 读它生成 UI；但 Agent 每次生成前都得先理解"DESIGN.md 这个格式到底是什么"。有了 `spec` 子命令，Agent 可以把它作为系统提示的一部分。

### 规范用词的四层严格度

design.md 的规范文本用词相当讲究，`spec-config.ts` 里甚至有**类型级编码**：

```typescript
// 来自 packages/cli/src/linter/spec-config.ts:144-147
// note: "Additional **normative** or implementation note"
// recommendation: "**Non-normative** authoring recommendation"
```

渲染器按这两个键分两个分支。规范文档里也有一节显式标注：

```markdown
# Recommended Token Names (Non-Normative)

They are not required but are provided as guidance for consistency.
```

四层用词：

| 用词 | 强度 | 例子 |
|:-----|:-----|:-----|
| must / error | 强制，违反即 error | 顶层 key 唯一、扁平化冲突、越界引用 |
| should / may | 建议 | section 顺序是软约束（`section-order` 只是 warning） |
| recommendation | 非规范 | 推荐 token 命名 |
| actively evolving / reserved | 未来可能变 | 格式本身仍是 `alpha` |

### 「Consumer Behavior for Unknown Content」——未知即宽容

规范里有一张表，规定消费者遇到未知内容时该怎么做：

| 场景 | 行为 |
|:-----|:-----|
| 未知 section 标题 | 保留；不报错 |
| 未知颜色 token 名 | 值合法就接受 |
| 未知 typography token 名 | 接受为合法 typography |
| 未知 motion token 名 | 接受为合法 motion |
| 未知 spacing 值 | 接受；不是合法 dimension 就按字符串存 |
| 分组 token 子 map | 扁平化为点分路径 |
| 扁平与分组 token 名冲突 | **Error；拒绝冲突的 token** |
| 未知组件属性 | 接受并警告 |
| 散文里的外部 `@` 引用 | 保留；按需解析引用文件 |
| 外部 `@` 引用 fragment 对不支持的文件类型 | 忽略 fragment 用整个文件；**不得视为 broken** |
| 重复 section 标题 | **Error；拒绝该文件** |
| 重复顶层 YAML key | **Error；拒绝该文件** |

**设计意图非常清晰：只有"结构性冲突"才是 error，其余一律宽容。**

这与 `unknown-key` 规则里那句"schema 是故意可扩展的"是同一条哲学的两次体现。

（顺便一个细节：README 说这张表是 11 条，规范里实际列了 12 行——规范文本自身的一处小不严谨。）

### `omitted` 机制：声明"我故意省略了"

```yaml
omitted:
  - spacing
  - rounded
```

规范里的定义：

> **Omitted**: An array of sections that are intentionally omitted from the design system. This suppresses linter warnings for missing sections (e.g. colors, typography, spacing, rounded, motion, components).

`omitted` 规则本身产出三种 severity：

- `unknown-omission`（warning）：声明了不存在或不认识的 section
- `redundant-omission`（warning）："`omitted` declaration has no effect"——声明了一个本来就存在的 section
- `declared-omission`（info）：正常声明

**合法的 section 名是硬编码的六个**：`colors` / `typography` / `spacing` / `rounded` / `motion` / `components`。

这个机制的价值在于：**它把"我这里没有间距系统"从"沉默地没有"变成了"显式地声明没有"**。对一个要被 Agent 读的契约来说，能显式声明边界是极其重要的——Agent 不会自己猜"这个产品没定义间距，那我就自己定一套"。

---

## 与同类项目对比：为什么"规范 + linter"这个组合此前没人做

### 对比一：Figma / Style Dictionary / Tokens Studio（token 流水线）

这是 design.md 最直接的对照。它们的共同点是把 Figma 里的设计变量导出成代码可用的 token。

**但它们处理的是"值"，design.md 处理的是"意图"。**

| 维度 | Tokens Studio / Style Dictionary | design.md |
|:-----|:-------------------------------|:-----------|
| 主要产出 | `tokens.json` / CSS 变量 / Tailwind config | `DESIGN.md`（散文 + token） |
| 表达力 | 严格的 key-value 树 | 散文 + token 双层，散文是主体 |
| Agent 可读性 | Agent 读到的是一堆值，读不出"这个产品什么调性" | Agent 读到的是完整的设计说明 |
| 与 Figma 关系 | 双向同步的源头 | **不连 Figma**，刻意独立 |
| CI 集成 | token diff（值变了会报错） | token diff **+ prose 存在性检查 + 11 条规则** |

design.md 的定位不是取代 token 流水线，而是**补上 token 流水线丢掉的那一层**。它的 `export` 子命令导出的 `dtcg` 格式恰好就是 W3C Design Tokens Format——**可以直接喂回现有 token 流水线**。这是互补，不是竞争。

### 对比二：`AGENTS.md` / `CLAUDE.md`（通用 Agent 指令文件）

这是最容易被拿来比较的东西。`AGENTS.md` 就是"给 Agent 读的仓库说明"，`DESIGN.md` 是"给 Agent 读的设计说明"。

| 维度 | `AGENTS.md` | `DESIGN.md` |
|:-----|:------------|:-------------|
| 范围 | 整个仓库的构建 / 测试 / 约定 | 只管视觉 |
| 格式 | 自由 markdown | 有 schema、有 linter、有 10 个规范 section 序 |
| 机器可读部分 | 几乎没有 | YAML front matter，结构化 token |
| CI 校验 | 通常无 | `lint` 子命令 + exit code |
| 版本差异检测 | 无 | `diff` 子命令 + regression 判定 |
| 跨工具导出 | 无 | 4 种格式（Tailwind v3/v4/DTCG） |

**关键差别在于"有 schema"这件事。** `AGENTS.md` 是纯散文，Agent 读了就知道，但没有任何机制保证它没写过时、没写错、没和代码里的实际样式脱节。design.md 把散文装进了一个可校验的容器里。

有意思的是，design.md 仓库里也有 `.agents/skills/` 目录（`agent-dx-cli-scale`、`ink`、`tdd`、`typed-service-contracts` 四个 SKILL.md）——它自己也是一个遵守 `AGENTS.md` 约定的仓库。

### 对比三：Shadcn/ui、MUI、Ant Design（组件库）

组件库提供的是**可复用的实现**，design.md 提供的是**可复用的判断依据**。

- MUI 给你的不是"这应该用蓝色"，而是"这个按钮长这样"
- design.md 给你的不是"这个按钮长这样"，而是"这个产品的按钮应该长这样，理由是……"

两者不冲突：design.md 完全可以描述一个基于 shadcn/ui 的系统该怎么定制。

### 一句话总结正交性

| 项目 | 管的是什么 | 回答的问题 |
|:-----|:-----------|:-----------|
| Tokens Studio | 值的同步 | "这个色值变了没有" |
| `AGENTS.md` | 通用约定 | "这个仓库怎么构建" |
| MUI / shadcn | 组件实现 | "这个按钮长什么样" |
| **design.md** | **视觉意图** | **"这个产品应该长什么样，为什么"** |

---

## ⭐ 必须诚实指出的源码自陈缺陷

这一节是本系列的核心惯例——**源码注释里主动记录的自己的 bug、边界与语义损失，比功能列表更能说明成熟度**。design.md 在这方面相当突出。

### 缺陷 1：alpha 被完全忽略，对比度算错

`ResolvedColor` 结构体里有 `a`（alpha）字段，`computeLuminance` 只接受三个通道：

```typescript
// 来自 packages/cli/src/linter/model/color-parser.ts:303-309
function computeLuminance(r: number, g: number, b: number): number { ... }
```

对比度公式 `(L1+0.05)/(L2+0.05)` 也不含 alpha。**结果是半透明前景色的对比度被虚高**——50% 透明的文字实际上可能完全看不清，但 linter 会说它通过了。

源码里**没有**任何"opacity is ignored"的显式注释。这是一个隐式限制，只能从代码结构推断出来。

### 缺陷 2：`color-mix()` 只支持 `in srgb`

```typescript
// 来自 packages/cli/src/linter/model/color-parser.ts:202-204
return null; // We only support "in srgb" blending standard
```

`color-mix(in oklab, ...)` 解析失败返回 `null`。这个是**显式自陈**的——注释直接写明。

### 缺陷 3：外部引用在无 baseDir 时完全不校验

```typescript
// 来自 packages/cli/src/linter/linter/rules/broken-ref.ts:87
if (!ctx.rootDir) continue;
```

没有 rootDir（也就是从 stdin 读入）时，**所有外部引用的路径逃逸检查直接跳过**。

### 缺陷 4：传递引用静默截断

```typescript
// 来自 packages/cli/src/linter/linter/rules/broken-ref.ts:27
const MAX_TRANSITIVE_MARKDOWN_FILES = 32;
```

超过 32 个 markdown 文件后，传递引用**不再报任何 warning**——静默停止。

### 缺陷 5：`diff` 漏掉 motion，且根本不做 prose diff

`diff.ts:60-69` 的 tokens 对象只有 colors / typography / rounded / spacing / components 五项，**没有 motion**。

而 `LintReport.documentSections`（解析出的散文 section）**存在但 diff 从不使用**。所以散文 diff 不是"暂不支持"，是**根本没写**。

对一个"以散文为主体"的设计格式来说，这是最刺眼的一个缺口。

### 缺陷 6：`unknown-key` 的注释与实现不符

规则 `token-like-ignored` 的注释写 `// Recurse one level`，但实现是**无限深度递归**（`token-like-ignored.ts:67-68`）。

### 缺陷 7：`section-order` 的别名解析大小写敏感

`resolveAlias`（`spec-config.ts:204`）是大小写敏感的，而其他规则普遍用 `toLowerCase`。结果：`## color` 不会被识别为 `## Colors` 的别名。

### 缺陷 8：未使用的死枚举

`model/spec.ts:114-123` 定义了 8 个 `ModelErrorCode`，**从未被 handler 使用**——是死代码。

### 缺陷 9：嵌套未知键不会被识别

`unknownKeys` 从 `input.sourceMap.keys()` 派生（只有顶层 key）→ 嵌套在 group 里的未知键**不会被 `unknown-key` 规则发现**。

### 缺陷 10：引用深度超限与循环引用静默失败

`max_reference_depth: 10`，超出或循环引用时**静默 `return null`**，不产生任何结构化 finding。

### 缺陷 11：spec-helpers 的历史自白

```typescript
// 来自 packages/cli/src/linter/spec-gen/spec-helpers.ts:31-32
// This replaces the previous 5-candidate shotgun approach with clear,
// auditable paths that work across OSes and execution contexts.
```

"这**取代了之前 5 候选散弹枪式的做法**（shotgun approach）……"

全仓库少见的"我们以前写得很烂"的自白。这种坦白在开源项目里极为罕见——大多数项目只会展示修好后的样子。

### 缺陷 12：文档漂移

`model/spec.ts:51` 的注释说标准单位是 `px` / `rem`，但 `spec-config.yaml` 实际是 `px` / `em` / `rem`。

### 缺陷 13：`--format text` 是无效参数

`diff.ts:38` 的描述写 "Output format: json or text"，但 `utils.ts:64-69` 只识别 `markdown` / `md`。传 `text` 会**静默回退到 JSON**。

### 缺陷 14：`export` 成功即退 0，即使源文件有 lint error

README 里写得很清楚：

> Exit code `0` on a successful export (regardless of any lint findings in the source — run `lint` to gate on those)

这是**有意的设计**（导出和校验是两件事），但也是一个容易踩的坑。

### 缺陷 15：五种导出格式无一能导出 components

DTCG 丢 motion + components；`css-vars` 只导 colors/spacing/rounded；Tailwind v4（`css-tailwind`）**丢 motion 而 v3 导**——版本间能力回退。

### 缺陷 16：规则引擎的 duck-typing 判别只看 `rules[0]`

```typescript
// 来自 packages/cli/src/linter/linter/runner.ts:21-23
function isDescriptorArray(rules: LintRule[] | RuleDescriptor[]): rules is RuleDescriptor[] {
  return rules.length > 0 && typeof rules[0] === 'object' && 'run' in rules[0];
}
```

**只看数组第一个元素**。传一个混合形态的数组会被静默误判——前面是裸函数、后面是描述符，整个数组会被当作裸函数处理，描述符的 `severity` 全部丢失。

### 缺陷 17：两条路径的 `rule` 字段不一致

`runner.ts:34-38` 的描述符分支只映射 `severity` / `path` / `message`，**不写 `rule` 字段**；而 `rules/index.ts:52` 的 `toLintRule` 会写。两条路径产出的 finding 形状不同。

### 缺陷 18：`preEvaluate` 不生成任何补丁

```typescript
// 来自 packages/cli/src/linter/linter/runner.ts:53-70
export function preEvaluate(...): GradedTokenEdits {
  const { findings } = runLinter(state, rules);
  const fixes: TokenEditEntry[] = [];
  ...
  const entry: TokenEditEntry = { path: d.path ?? '', findings: [d] };
```

`TokenEditEntry.currentValue` / `suggestedValue` **永远是 `undefined`**——它只是把 findings 按严重度分了三档（fixes / improvements / suggestions），并没有给出修复值。真正的修复在 `fixer/handler.ts` 里另做。

### 缺陷 19：`orphaned-tokens` 只查 colors

```typescript
// 来自 packages/cli/src/linter/linter/rules/orphaned-tokens.ts:88
```

typography / spacing / rounded / motion 的孤儿 token **一律不报**。而且没有组件时整条规则不执行。

它还有一个自陈的取舍：

> custom tokens like brand-blue keep getting flagged when truly unused

（像 `brand-blue` 这样的自定义 token 老是明明没被用到却还是被标记。）

它靠 MD3 家族归约来缓解——剥掉 `on-` / `inverse-` 前缀和 `-container*` / `-fixed*` / `-dim|bright|tint|variant` 后缀，认作同一族。

### 缺陷 20：模型层的两处历史崩溃防御

```typescript
// 来自 packages/cli/src/linter/model/handler.ts:192-196
// passing them to string-only helpers like isTokenReference or isValidColor,
// which would either silently coerce or crash
```

```typescript
// 来自 packages/cli/src/linter/model/handler.ts:336-337
// Defensive type guard – prevents "raw.match is not a function" crash
```

两处都是"以前崩过，现在加了防御"的痕迹。

还有一处：

```typescript
// 来自 packages/cli/src/linter/model/handler.ts:453-455
// silently dropped (never resolved or emitted), so warn rather than ignore
```

typography 的未知子属性会**被静默丢弃**（不解析也不导出），所以这里选择警告而不是忽略。

---

## 优缺点分析

### 架构简洁性 / 扩展性 / 易用性

| 维度 | 评价 | 依据 |
|:-----|:-----|:-----|
| **架构简洁性** | ⭐⭐⭐⭐⭐ | 双层文档 + 纯函数 linter + 4 个 CLI 子命令，没有插件系统、没有配置层、没有中间抽象。`runLinter` 是纯函数，`lint()` 无副作用 |
| **扩展性** | ⭐⭐⭐⭐ | schema 明确"故意可扩展"，未知内容默认宽容；`omitted` 机制允许按项目裁剪；`spec-config.yaml` 让规范部分可配置。**但**配置驱动的边界是"混合体"——schema 骨架、Consumer Behavior 表、External References 整章都是手写硬编码在 `spec.mdx` 里，**规范里最重要的兼容性契约不受配置驱动** |
| **易用性** | ⭐⭐⭐⭐ | `npx @google/design.md lint DESIGN.md` 就能跑，输出结构化 JSON，exit code 语义清晰。**但** npm 包名 `@google/design.md` 在 Windows PowerShell 上会因 `.md` 后缀与 Markdown 文件关联冲突而**静默无输出**，必须改用 `designmd` 别名——README 里为此专门写了警告 |

### 性能 / 复杂度 / 维护性

| 维度 | 评价 | 依据 |
|:-----|:-----|:-----|
| **性能** | ⭐⭐⭐⭐⭐ | linter 是纯内存计算，无 IO 缓存问题（文件读取有 cache）。`unknown-key` 的长度闸门让拼写检查保持 O(已知键数) 量级。**但** `broken-ref` 会递归读 markdown 文件（上限 32 个） |
| **复杂度** | ⭐⭐⭐⭐ | 代码量小（165 节点），但"散文是主体、token 是上下文"这个反直觉的定位需要读者重新校准认知。30 个 linter 模块对一个人维护的项目来说不算小 |
| **维护性** | ⭐⭐⭐⭐ | 规范是生成产物 + `--check` 防漂移；11 条规则各有独立测试文件。**但**格式仍是 `alpha`，README 明确说 "Expect changes to the format as it matures" |

### 一句话总结

**它用"小而专"换来了"能被完全理解"。** 一个 165 节点的仓库，你可以读完它的全部源码；相比之下 Figma 导出流水线是一堆第三方工具拼起来的黑盒。

但它的适用面也因此很窄：**只有当你愿意让 Agent 直接读这个文件的时候，它才产生价值**。如果你的团队还在用 Figma 双向同步 + 人工 review 设计稿，这套东西是额外的负担而不是帮助。

---

## 实践：怎么用起来

### 最小可用路径

**第一步**：在仓库根目录建 `DESIGN.md`。不需要从零写——仓库自带三个完整示例（`atmospheric-glass` / `paws-and-paths` / `totality-festival`），每个都配了 `design_tokens.json` 和 `tailwind.config.js`，可以直接改。

**第二步**：跑 linter。

```bash
npx @google/design.md lint DESIGN.md
```

Windows / PowerShell 上用别名：

```bash
npx -p @google/design.md designmd lint DESIGN.md
```

或装到 `package.json` scripts 里：

```jsonc
{
  "scripts": {
    "design:lint": "designmd lint DESIGN.md"
  }
}
```

**第三步**：接进 CI。

```yaml
- name: Lint DESIGN.md
  run: npx -p @google/design.md designmd lint DESIGN.md
```

只有 error 会让 CI 失败（退出码 1），warning 不会。

**第四步**：导出到你的 token 流水线。

```bash
npx @google/design.md export --format css-tailwind DESIGN.md > theme.css
npx @google/design.md export --format dtcg DESIGN.md > tokens.json
```

### 给 Agent 注入规范

这是最容易被忽略、但可能价值最高的一步：

```bash
npx @google/design.md spec --rules > design-spec.md
```

把输出作为系统提示的一部分，Agent 就同时知道"你的设计系统长什么样"和"DESIGN.md 这个格式怎么写"。

### 用 diff 守住设计契约

```bash
npx @google/design.md diff DESIGN.md DESIGN-v2.md
```

输出会告诉你 token 层哪些新增/删除/修改，以及 findings 数量是涨了还是跌了。`regression: true` 时退出码 1，可以直接卡 CI。

### 给 Agent 的 prompt 模板

```markdown
# 项目设计契约

本仓库根目录的 `DESIGN.md` 是本产品的视觉契约。开始任何 UI 工作前必须完整阅读它。

## 优先级

1. **散文（`##` 各节的正文）决定设计意图**。它描述了这个产品的调性、材质感、信息层级和明确的禁止事项。
2. **token（YAML）提供精确值**。当散文中出现 `{colors.paper}` 这样的引用时，取对应 token 的值。
3. **两者冲突时，以散文描述的意图为准**，并按 token 取值。

## 硬性约束

- 不得引入 `DESIGN.md` 之外的颜色、字体、间距、圆角。
- 不得添加渐变、发光、毛玻璃、投影、圆角卡片，除非 `DESIGN.md` 明确允许。
- 新增组件时，其配色必须引用现有 token，不得写死字面量。
- 提交前运行 `npx @google/design.md lint DESIGN.md`。
```

这份模板把 design.md 的哲学转成了 Agent 可执行的行为约束。

---

## 趋势与总结

### 三个趋势判断

**① "Agent 上下文制品化"正在从代码领域蔓延到设计领域。**

design.md 之前，本系列写过 [AOCI-CODE](https://github.com/xuqi2024/xuqi2024.github.io)（2026-11-08）——「理解即版本化制品」：让模型先写好、存在 Git 里的系统理解制品。design.md 是同一条思路在视觉领域的应用：**设计理解本身就是一份需要被编写、校验、版本化的制品**，而不是每次对话里重新描述一遍的 prompt。

这两篇合起来看，信号很清楚：**2026 H2，Agent 的输入正在从"临时 prompt"变成"仓库里的一等制品"。**

**② 格式规范正在成为新的竞争维度。**

"给 Agent 一个 MCP server"已经是 2025 年的标准做法。但"给 Agent 一个**格式**"是新的——而格式规范天然要回答几个别人不用回答的问题：schema 怎么定、未知内容怎么办、版本怎么演进、规范本身怎么生成、怎么给 Agent 注入。

design.md 里那套「未知即宽容，只有结构性冲突才 error」的 Consumer Behavior 表，是目前公开可见的最完整的 Agent 格式兼容性契约之一。

**③ "值"和"意图"的分层，会出现在越来越多的 Agent 输入格式里。**

`CLAUDE.md` 是纯散文（意图），`design_tokens.json` 是纯值。design.md 把两者合在一个文件里，而且明确宣告了**谁是主体**——散文是主体，token 是上下文。

这个判断未必对所有人成立（数值密集的场景 token 才是主体），但它至少给出了一个明确的答案，而不是让两个来源打架。

### 五条可迁移的工程经验

**1. "绝不猜测，静默错误比缺失更危险"**
DTCG 导出器宁可省略 lineHeight 并产出结构化 warning，也不把 `22px` 写成 `22`。这条规则可以直接搬到任何单位换算、schema 迁移、格式转换场景。

**2. "用数学事实做零差异剪枝"**
`unknown-key` 的长度闸门利用"编辑距离 ≥ 长度差"跳过大半计算，**且结果完全不变**。注释里明确写了 "without changing any result"——这种自我约束的注释值得抄。

**3. "未知即宽容，结构性冲突才 fail"**
DESIGN.md 的 Consumer Behavior 表和 `unknown-key` 规则的沉默策略，是同一条哲学的两次体现。对于要接受人和 AI 共同产出的输入格式，这条几乎必守。

**4. "把规范性写进类型，而不是文档"**
`spec-config.ts` 里 `note` 是 "normative"、`recommendation` 是 "Non-normative"——用类型区分规范强度，渲染器按类型分支。文档里的"推荐"和"必须"很容易混，类型不会。

**5. "主动披露自己以前写得很烂"**
`spec-helpers.ts` 里那句 "This replaces the previous 5-candidate shotgun approach"——这是本系列见过最罕见的一类注释。它告诉你：维护者知道历史包袱，并且已经用"清晰可审计的路径"替换掉了。

### 结尾

design.md 只有 165 个文件，⭐29k 的星数说明它踩中了一个真问题。

AI 编程的下半场，瓶颈正在从"能不能写出代码"转向"能不能写出一致的代码"。前者是模型能力问题，后者是**上下文契约**问题。

design.md 给出的答案很朴素：**把你要的东西写下来，放在 Agent 每次都会读的地方，并且让它可校验。**

散文负责说清"为什么是这个调性"，token 负责说清"具体是多少"，linter 负责在你偷懒时戳你一下。三者加起来，是一个可以被 Agent 稳定消费的最小设计契约。

而这，可能正是当前所有设计 token 工具链条里，唯一真正缺失的那一层。

---

## 附录：关键资源

| 资源 | 地址 |
|:-----|:-----|
| 仓库 | https://github.com/google-labs-code/design.md |
| 格式规范 | https://github.com/google-labs-code/design.md/blob/main/docs/spec.md |
| 设计哲学 | https://github.com/google-labs-code/design.md/blob/main/PHILOSOPHY.md |
| npm 包 | `@google/design.md`（Windows 用 `designmd` 别名） |
| W3C DTCG | https://www.designtokens.org/ |
| 示例目录 | `examples/{atmospheric-glass, paws-and-paths, totality-festival}/` |
| License | Apache-2.0 |

> 注：本文写作时该格式仍处于 `alpha` 阶段，规范、token schema 与 CLI 均在活跃演进中，README 明确提示 "Expect changes to the format as it matures"。项目同时声明**不符合** Google 开源软件漏洞奖励计划（Google OSS VRP）的资格。
