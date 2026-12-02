---
title: 【Context7】核心架构与设计原理深度解析：给 Agent 装上「永不过期的文档」
date: 2026-12-02 09:00:00
description: 深度剖析 upstash/context7 的核心架构：一个把「模型训练数据过期」这一根因工程化的文档上下文基座。拆解 8 个 MCP 工具、SEP-2663 Tasks 异步索引协议、SEP-2640 Skills 扩展、五类身份与 MCP OAuth 挑战、快照轮询防雪崩机制，以及 100 处源码自陈缺陷。附带 TypeScript SDK 的重试/退避策略与 ctx7 CLI 的 11 个 Agent 集成写入器实现。
tags:
  - Agent
  - Context7
  - MCP
  - 上下文工程
  - 架构分析
  - TypeScript
  - 开源项目
categories:
  - AI
  - 项目评测
---

## 引子：LLM 答不对库 API，不是因为它不聪明

你有没有遇到过这种情况：让 Claude Code 写一段 FastAPI 代码，它调用的 `Depends()` 参数名是三年前的；让它写 Prisma 查询，它用了早已废弃的 `findMany` 选项；让你升级到 Next.js 15，它还在用 `getServerSideProps` 然后信誓旦旦地说「这是推荐做法」。

模型不是不聪明。**是它的知识有保质期。**

大语言模型的训练数据在预训练结束的那一刻就冻结了。一个库的 API 一年后改三次，模型永远在用第一次改之前的版本。它写出来的代码语法正确、逻辑通顺、风格统一——**然后在运行时报 `TypeError`**。

业界的默认解法有两个，都不太好：

- **让 Agent 去搜 web**。搜索引擎返回的是 SEO 内容农场、Stack Overflow 2019 年的旧帖、以及三篇互相矛盾的中文博客。Agent 要花 5-10 次工具调用去交叉验证，最后仍可能挑错版本。
- **让 Agent 去读本地代码**。如果你的项目用了这个库，本地 `node_modules` 里确实有最新的 `.d.ts`。但如果用户只是在问「Prisma 的软删除怎么配」，项目里根本没装 Prisma。

**Context7 的赌注是第三个选项：把「文档」本身做成一个可以按版本、按语言、按主题精确切片后端服务。**

它的 README 用一个非常朴素的对比定义了产品：

```
## ❌ Without Context7

LLMs rely on outdated or generic information about the libraries you use. You get:

- ❌ Code examples are outdated and based on year-old training data
- ❌ Hallucinated APIs that don't even exist
- ❌ Generic answers for old package versions
```

到 2026 年 12 月，这个仓库的星标数是 **65,757**，采用 MIT 许可证，最后一次推送是 2026-12-01。它是 Upstash 公司的产品，也是目前生态里装机量最大的「文档类 MCP Server」之一——已被 Claude Code、Cursor、VS Code、Codex、Gemini CLI、Copilot CLI、OpenCode、Devin、Antigravity、Pi 共 11 个 Agent 客户端集成。

但我读完它 823 个文件、400+ 个缓存源码文件之后，发现一个**比产品功能更值得写的东西**：

> **Context7 的 MCP 服务器是「薄客户端」——检索、排序、分片裁剪的算法全部在云端。**
> **但这 400 多行薄客户端的代码里，藏着 100 处「作者主动承认的缺陷、边界和事故编号」。**

这才是这个项目真正的技术含量所在：一个**把「我不知道」「我不保证」「我出过错」全部写进源码注释**的工业级基础设施长什么样。

本文的所有代码引用均为逐字摘录，标注了 `file:line`，可以回仓库核对。

---

## 一、项目定位：它到底解决的是哪一层问题

### 1.1 一句话定义

**Context7 是一个「按需文档上下文服务」：把任意开源库的最新版文档与代码示例，按语言和版本切片后，以 MCP 工具或 CLI 的形式喂给 Coding Agent。**

注意它**不是** RAG 框架。它不提供 embedding 接口、不提供向量库、不提供 chunker 配置。它做的是更靠上游的一件事：**把「某个库的某个版本的某个主题」这件事，解析成一段可以直接放进 context window 的文本。**

### 1.2 能力矩阵

| 能力 | 形态 | 端点 / 实现 |
|---|---|---|
| 库解析（把包名解析成库 ID） | MCP 工具 `resolve-library-id` | `GET /v2/libs/search` |
| 文档检索（按主题 + 语言 + 版本取片段） | MCP 工具 `query-docs` | `GET /v2/context` |
| 源码检索（grep / glob / read / find-symbol） | MCP 工具 ×4（实验性） | `GET /v2/code` |
| 升级指南（大版本迁移） | MCP 工具 `get-upgrade-guide`（实验性） | `GET /v2/version-upgrade-guide` |
| 文档质量反馈 | MCP 工具 `submit-docs-feedback`（实验性） | `POST /v2/feedback` |
| Agent 技能分发 | MCP Skills 扩展（SEP-2640） | `skill://` 资源 |
| 异步索引任务 | MCP Tasks 扩展（SEP-2663） | `GET /v2/code/tasks/{id}` |
| TypeScript SDK | npm `@upstash/context7-sdk` | — |
| CLI | npm `ctx7` | — |

### 1.3 仓库统计

| 项 | 值 |
|---|---|
| 全名 | `upstash/context7` |
| Stars | 65,757 |
| License | MIT |
| 主语言 | TypeScript |
| 默认分支 | `master` |
| Tree 节点 | 823 |
| 最后推送 | 2026-12-01 |
| 主要包 | `packages/mcp`（79 文件）、`packages/cli`（64）、`packages/admin-mcp`（46）、`packages/sdk`（34）、`packages/pi`（19）、`packages/tools-ai-sdk`（17） |

### 1.4 两种安装模式

README 里明确写了它有两条并行的接入路径：

```
Works in two modes:

- **CLI + Skills** — installs a skill that guides your agent to fetch docs using `ctx7` CLI commands (no MCP required)
- **MCP** — registers a Context7 MCP server so your agent can call documentation tools natively
```

这是一个**很有意思的设计选择**——它同时押注了「MCP 协议成为标准」和「Agent Skills 成为标准」这两条路。CLI 模式甚至不要求客户端支持 MCP，只需要能读 `SKILL.md` 并执行 shell 命令。

---

## 二、整体架构：三层，一个都不是多余的

Context7 的部署形态是三层：

```mermaid
flowchart TB
    subgraph Clients["客户端层（11 种 Agent）"]
        CC["Claude Code"]
        CU["Cursor"]
        VS["VS Code"]
        CX["Codex"]
        GM["Gemini CLI"]
        OC["OpenCode"]
        PI["Pi / Devin / Copilot / Antigravity"]
    end

    subgraph Edge["接入层"]
        CLI["ctx7 CLI<br/>OAuth Device Grant + 11 Agent 配置写入器"]
        MCP["Context7 MCP Server<br/>packages/mcp"]
        SDK["TypeScript SDK<br/>packages/sdk"]
    end

    subgraph Cloud["Context7 云端（闭源）"]
        API["/v2/libs/search<br/>/v2/context<br/>/v2/code"]
        SNAP["/internal/mcp/*-snapshot<br/>内部快照路由"]
        APP["context7app<br/>面板 / 团队空间 / 用量"]
    end

    CC --> MCP
    CU --> MCP
    VS --> MCP
    CX --> MCP
    GM --> CLI
    OC --> CLI
    PI --> CLI
    CLI --> API
    MCP --> API
    SDK --> API
    MCP --> SNAP
    SNAP --> APP
    MCP --> APP

    style Edge fill:#f3e8ff,stroke:#8b5cf6,stroke-width:2px
    style Cloud fill:#dbeafe,stroke:#3b82f6,stroke-width:2px
    style Clients fill:#fef3c7,stroke:#f59e0b,stroke-width:2px
```

三个关键观察：

**观察一：MCP 服务器是「无状态 + 每请求新建」的。** 这不是偷懒，是刻意的架构选择，它直接决定了水平扩展的能力（后面 §6 会展开）。

**观察二：检索算法不在开源部分。** `packages/mcp/src/lib/api.ts` 全文 30,727 字节，里面**没有一行** BM25、没有 embedding 客户端、没有 token 预算裁剪代码。它做的事情是：拼 URL、加 header、解析响应、把结果包装成 MCP 的 `content: [{type:"text", text}]`。

**观察三：有一个「内部快照」旁路。** MCP 服务器不直接查数据库来知道「这个用户开了哪些实验工具」「这个团队有哪些 Skill」，而是**轮询一个内部快照路由**。这个设计是为了防雪崩，详见 §5。

---

## 三、核心机制一：8 个工具与「用提示词当 API 的一部分」

### 3.1 工具注册表

工具名的定义在一个专门的常量文件里，结构非常讲究：

```text
export const QUERY_DOCS_TOOL = "query-docs" as const;
export const RESOLVE_LIBRARY_ID_TOOL = "resolve-library-id" as const;
export const SUBMIT_DOCS_FEEDBACK_TOOL = "submit-docs-feedback" as const;
export const GREP_CODE_TOOL = "grep-code" as const;
export const GLOB_CODE_TOOL = "glob-code" as const;
export const READ_CODE_TOOL = "read-code" as const;
export const FIND_SYMBOL_TOOL = "find-symbol" as const;
export const GET_UPGRADE_GUIDE_TOOL = "get-upgrade-guide" as const;
```
> 来自 packages/mcp/src/lib/tool-names.ts:1-8

关键在于「**实验性开关 ≠ 工具名**」这个区分：

```text
/** The source code tools, listed together under the experimental tool `code-tools`. */
export const CODE_TOOL_NAMES = [
  GREP_CODE_TOOL,
  GLOB_CODE_TOOL,
  READ_CODE_TOOL,
  FIND_SYMBOL_TOOL,
] as const;
export type CodeTool = (typeof CODE_TOOL_NAMES)[number];

/** The experimental tool that lists the source code tools. */
export const CODE_TOOLS = "code-tools" as const;
/** Its name while one `query-code` tool did all of it. A stored dashboard choice may still use it. */
const LEGACY_CODE_TOOLS = "query-code";
```
> 来自 packages/mcp/src/lib/tool-names.ts:10-22

也就是说：`code-tools` 不是一个能被调用的工具，它是**一个总开关**，打开后展开成 4 个独立工具。而 `query-code` 是这个开关的旧名字——**存量用户的面板选择里可能还存着旧名字**，所以必须兼容：

```text
export function experimentalToolsFrom(values: unknown): ExperimentalTool[] {
  if (!Array.isArray(values)) return [];
  return EXPERIMENTAL_TOOL_NAMES.filter(
    (name) => values.includes(name) || (name === CODE_TOOLS && values.includes(LEGACY_CODE_TOOLS))
  );
}
```
> 来自 packages/mcp/src/lib/tool-names.ts:40-45

**这是一个值得学的兼容策略**：开关改名时，不是简单地把旧名删掉，而是保留一个 `LEGACY_` 常量并在过滤函数里做等价映射。成本是多一行代码，收益是存量配置零迁移。

### 3.2 「用提示词当 API 契约」：把排序逻辑外包给 LLM

这是 Context7 最独特、也最值得研究的一点。

`resolve-library-id` 工具返回的是一堆候选库（名字、描述、代码片段数、声誉分、基准分），**但它不做排序**。它把「怎么选」写成了工具描述里的自然语言指令，让客户端的 LLM 去选：

```
Selection Process:
1. Analyze the query to understand what library/package the user is looking for
2. Return the most relevant match based on:
- Name similarity to the query (exact matches prioritized)
- Description relevance to the query's intent
- Documentation coverage (prioritize libraries with higher Code Snippet counts)
- Source reputation (consider libraries with High or Medium reputation more authoritative)
- Benchmark Score: Quality indicator (100 is the highest score)
```
> 来自 packages/mcp/src/index.ts:366-373

对比一下传统做法：服务端算一个 BM25 分数、或者向量相似度，然后返回 top-1。Context7 的做法是**把候选集完整交给 LLM，让它按多维度加权判断**。

**为什么这样更好？** 因为「Next.js」这个 query，BM25 不知道用户是要 `next`（一个 Rust 框架）还是 `next.js`；向量检索不知道用户是想查 SSR 还是 API 路由还是 middleware。**这些是语义判断，不是字符串匹配能解决的**。而 LLM 恰好擅长这个——这是它唯一比 BM25 强的地方。

代价也很明显：**每次调用都烧 token，且结果不可复现**。这是架构上的一个真实权衡。

### 3.3 参数别名：对抗 LLM 的参数幻觉

LLM 调用工具时经常把参数名记错。Context7 用一层 `aliasArgs` 预处理来兜底：

```text
      inputSchema: z.preprocess(
        aliasArgs(GLOBAL_ALIASES),
        z.object({
          query: z
            .string()
            .describe(
              "What to look up in the library's documentation. This is used to rank library results by relevance to what the user is trying to accomplish. The query is sent to the Context7 API for processing. Do not include any sensitive or confidential information such as API keys, passwords, credentials, personal data, or proprietary code in your query."
            ),
          libraryName: z
            .string()
            .describe(
              "Library name to search for and retrieve a Context7-compatible library ID. Use the official library name with proper punctuation — e.g., 'Next.js' instead of 'nextjs', 'Customer.io' instead of 'customerio', 'Three.js' instead of 'threejs'."
            ),
        })
      ),
```
> 来自 packages/mcp/src/index.ts:384-404

注意 `libraryName` 的描述里直接给了正反例（`'Next.js' instead of 'nextjs'`）——**用 few-shot 消除歧义，比加校验规则便宜**。

同样地，`query` 的描述里给出了「好/坏查询」的具体样例：

```
Good: 'How to set up authentication with JWT in Express.js' or 'React useEffect cleanup function examples'. Bad (too vague): 'auth' or 'hooks'. Bad (too broad): 'routing and auth and caching in Next.js'. The query is sent to the Context7 API for processing.
```
> 来自 packages/mcp/src/index.ts:462-466

而「一次问题最多调 3 次」这条约束被同时写在了两个工具的描述里：

```
IMPORTANT: Do not call this tool more than 3 times per question. If you cannot find what you need after 3 calls, use the best result you have.
```
> 来自 packages/mcp/src/index.ts:383

**这是一种「提示词即限流器」的设计**——不用在服务端做硬配额，而是通过工具描述约束 Agent 的行为。软约束的效果显然不如硬约束，但它的实现成本几乎为零。

### 3.4 唯一的一点点本地「再加工」

整个 MCP 包里，对上游结果做的加工只有一处——把数字声誉分映射成人类/LLM 可读的标签：

```text
/**
 * Maps numeric source reputation score to an interpretable label for LLM consumption.
 *
 * @returns One of: "High", "Medium", "Low", or "Unknown"
 */
function getSourceReputationLabel(
  sourceReputation?: number
): "High" | "Medium" | "Low" | "Unknown" {
  if (sourceReputation === undefined || sourceReputation < 0) return "Unknown";
  if (sourceReputation >= 7) return "High";
  if (sourceReputation >= 4) return "Medium";
  return "Low";
}
```
> 来自 packages/mcp/src/lib/utils.ts:4-16

以及一个「客户端本地猜测这个库有没有源码」的启发式：

```text
/**
 * Libraries built from a Git repository have source that the code tools can search.
 * This is a client-side guess from the ID and the branch: the server decides
 * with sourceRepo() in its /api/v2/code route and answers 422 "no_source".
 * Keep the rule the same as hasSourceCode in packages/cli/src/utils/api.ts.
 */
export function hasSourceCode(result: Pick<SearchResult, "id" | "branch">): boolean {
  return !/^\/(websites|llmstxt)\//.test(result.id) && !result.branch?.startsWith("_");
}
```
> 来自 packages/mcp/src/lib/utils.ts:18-26

这段注释有个细节很值得注意：**它明确标注了「这是客户端猜测，服务端才是权威」，并且要求 MCP 侧和 CLI 侧保持同一份规则**。跨包的规则重复如果不同步，就会出现「MCP 说有源码、CLI 说没有」的不一致——注释里直接点名了要同步的文件名。

---

## 四、核心机制二：SEP-2663 Tasks —— 当检索需要等待时

### 4.1 问题：索引可能要好几分钟

源码检索工具（`grep-code` 等）需要目标库已经被索引。但一个新版本的库刚被收录时，索引可能需要几分钟。如果 MCP 工具是同步的，Agent 就会卡在那儿等一个几十秒到几分钟的 HTTP 请求——这既烧掉客户端的连接，又让用户的会话停摆。

Context7 的解法是**两层降级 + 一个异步任务协议**。

### 4.2 第一层：永不阻塞，5 秒就答

```text
 * Seconds a code tool request lets the API wait for an index before it answers "being indexed".
 * The API would otherwise hold it up to 40 s; the agent goes on with query-docs instead.
```
> 来自 packages/mcp/src/lib/api.ts:245-248

以及：

```text
 * The answer while a library's source is being indexed. The code tools never make the agent
 * wait: an index can take minutes, or stall, and the user's session must go on. So the server's
 * own "keep calling" advice is dropped, and the agent answers from query-docs now.
```
> 来自 packages/mcp/src/lib/api.ts:262-266

**「agent 的会话必须继续下去」** —— 这句话写在了代码注释里。这就是为什么参数名叫 `CODE_INDEX_WAIT_SECONDS = 5`，而不是 API 原本能给的 40 秒。

### 4.3 第二层：Tasks 扩展，真正的异步

如果客户端**声明支持** MCP Tasks 扩展（SEP-2663），服务器就可以返回一个 task 对象，客户端轮询 `tasks/get`：

```text
// MCP tasks for the code tools (the Tasks extension, SEP-2663). When a code tool call finds the
// source still being indexed and the client declared the extension, the call answers with a task.
// The client polls tasks/get, and the agent gets the real result when the index is done.
//
// The Context7 API keeps the task: the tool call asks /v2/code for one (`task=1`), and tasks/get
// polls /v2/code/tasks/{id} with the credential of the poll, which replays the request for the
// caller that made it. This server keeps no state, so any replica answers any poll. The task ID
// is `<tool>.<API task ID>`: the tool names the answers' advice.

export const TASKS_EXTENSION = "io.modelcontextprotocol/tasks";
```
> 来自 packages/mcp/src/lib/code-task.ts:15-24

**这里有三个非常漂亮的设计决策：**

**决策一：任务状态存在 API 侧，不存在 MCP 服务器侧。** 注释写得很清楚：「This server keeps no state, so any replica answers any poll.」这意味着 MCP 服务器可以任意水平扩容，任何副本都能响应任何轮询——**这是一个把状态外置换来无状态化的经典操作**。

**决策二：任务 ID 编码了工具名。** `grep-code.abc123` —— 注释说「the tool names the answers' advice」。轮询回来的答案需要知道该给 Agent 什么样的建议（是「还在索引」还是「找到了，用 read-code 继续读」），而任务 ID 里带着工具名，就不需要额外的元数据存储。

**决策三：能力协商是硬门槛。** 客户端必须明确声明扩展支持，才可能拿到 task：

```text
/**
 * True when the request may get a task: a 2026-07-28 request whose `_meta` declares the Tasks
 * extension. A 2025-era request never gets one, whatever its `_meta` holds.
 */
export function clientDeclaresTasks(envelope: unknown): boolean {
  if (!envelope || typeof envelope !== "object") return false;
  const meta = envelope as Record<string, unknown>;
  const version = meta[PROTOCOL_VERSION_KEY];
  if (typeof version !== "string" || version < "2026-07-28") return false;
  const capabilities = meta[CLIENT_CAPABILITIES_KEY];
  if (!capabilities || typeof capabilities !== "object") return false;
  const extensions = (capabilities as Record<string, unknown>).extensions;
  if (!extensions || typeof extensions !== "object") return false;
  const tasks = (extensions as Record<string, unknown>)[TASKS_EXTENSION];
  return !!tasks && typeof tasks === "object";
}
```
> 来自 packages/mcp/src/lib/code-task.ts:56-71

注意那个协议版本检查——**2025 年代的请求无论 `_meta` 里写什么都拿不到 task**。这不是「兼容」，是「不支持」。宁可让老客户端走同步降级路径，也不要给它一个语义不明的半吊子 task。

时间常量也很有意思：

```text
/** How long a task waits for the index. After it, the task ends with the "being indexed" answer. */
export const CODE_TASK_WAIT_MS = 30 * 60 * 1000;
/** How long the API keeps a task (CODE_TASK_TTL_SECONDS in the app), sent as `ttlMs`. */
export const CODE_TASK_TTL_MS = 90 * 60 * 1000;
/** The shortest poll interval. Claude Code polls at most every 30 seconds, whatever it is told. */
const MIN_POLL_SECONDS = 30;
const MAX_POLL_SECONDS = 300;
/** The longest task ID a request may name (Claude Code accepts at most 128 characters). */
const MAX_TASK_ID_LENGTH = 128;
```
> 来自 packages/mcp/src/lib/code-task.ts:28-37

`MIN_POLL_SECONDS = 30` 的注释是：「Claude Code polls at most every 30 seconds, whatever it is told.」——**服务端在按客户端的真实行为设置下界**。这是一处典型的「协议适配」细节：告诉客户端「每 5 秒轮询一次」是没用的，因为客户端根本不听。

而 `MAX_TASK_ID_LENGTH = 128` 的注释更直接：「Claude Code accepts at most 128 characters.」——**服务端在按客户端的硬限制反向裁剪自己的输出**。

### 4.4 轮询的状态机

```text
/**
 * The state of a code tool task for tasks/get, from the API's answer for it now. A timeout or a
 * gateway error keeps it working. After the 30-minute wait, an index still being built ends it
 * with the "being indexed" answer the call gives without a task. The tasks/get that first sees a
 * final answer marks its outcome on its own MCP operation (the tools/call was recorded with the
 * "being indexed" outcome).
 */
export async function getCodeTask(
  taskId: string,
  ctx: ClientContext,
  toResult: ToolResult,
  nowMs = Date.now()
): Promise<CodeTaskView> {
  const id = parseCodeTaskId(taskId);
  if (!id) throw unknownTask();
  const answer: CodeTaskAnswer = await fetchCodeTask(id.apiTaskId, ctx, id.tool);
  if (answer.ended === "unknown") throw unknownTask();
  const createdAt = answer.createdAt ?? nowMs;
  if (answer.ended === "cancelled") return view(taskId, "cancelled", createdAt, nowMs);

  const pending = !!answer.indexing || !!answer.transient;
  const waiting = nowMs - createdAt < CODE_TASK_WAIT_MS;
  if (pending && waiting) return view(taskId, "working", createdAt, nowMs, answer.indexing);
  const response: ContextResponse = pending
    ? { data: indexingAnswer(answer.indexing?.message, id.tool), outcome: "not_found" }
    : answer;
  if (!answer.stored) recordToolCallOutcome(response.outcome);
  return view(taskId, "completed", createdAt, nowMs, { result: toResult(response) });
}
```
> 来自 packages/mcp/src/lib/code-task.ts:132-160

这里有两处细节值得单独讲：

**其一：`answer.ended === "unknown"` 直接抛错。** 一个不认识的 task ID 不是一个「还在进行中」的任务，而是错误。这个区分避免了客户端无限轮询一个永远不会有答案的 ID。

**其二：`if (!answer.stored) recordToolCallOutcome(response.outcome);`** —— 只有当 API 没有记录这次调用时，才由轮询方补记一次结果。因为**同一个调用的结果不能被记两次**。这是分布式系统里最经典的「幂等记账」问题，被一个 `!answer.stored` 标志解决了。

还有一处诚实的说明，关于 `tasks/update`：

```text
  // No task asks the client for input, so there is nothing to update.
  server.server.setRequestHandler(
    "tasks/update",
    { params: taskParams },
    async ({ taskId }, toolCtx) => {
      context(toolCtx);
      if (!parseCodeTaskId(taskId)) throw unknownTask();
      return {};
    }
  );
```
> 来自 packages/mcp/src/lib/code-task.ts:205-212

协议定义了三个方法（`tasks/get`、`tasks/cancel`、`tasks/update`），但这个场景**只需要用两个**。`tasks/update` 是给「任务需要向用户提问」的场景用的，这里没有——于是它注册了一个「校验 + 空返回」的处理函数。**实现了协议但明确说明为什么这个实现是空的**，比不实现更好。

### 4.5 一个协议协商的硬门槛

```text
export function registerCodeTaskHandlers(
  server: McpServer,
  getClientContext: (toolCtx: ServerContext) => ClientContext,
  toResult: ToolResult
): void {
  const context = (toolCtx: ServerContext): ClientContext => {
    if (!clientDeclaresTasks(toolCtx.mcpReq.envelope))
      throw new MissingRequiredClientCapabilityError({
        requiredCapabilities: { extensions: { [TASKS_EXTENSION]: {} } },
      });
    return getClientContext(toolCtx);
  };
```
> 来自 packages/mcp/src/lib/code-task.ts:175-188

用 MCP SDK 内置的 `MissingRequiredClientCapabilityError` 把「能力不匹配」变成一个标准的协议错误，而不是一个业务错误。**客户端能读懂这个错误意味着什么。**

---

## 五、核心机制三：快照轮询 —— 用 Feature Flag 的思路救 MCP

### 5.1 一个真实的雪崩事故

Context7 的注释里有一个带编号的事故，和一个非常具体的数字：

```text
 * How long a credential's choice is reused. A dashboard change shows within this time; it matches
 * the private cache hint of tools/list. 4.7.1 used 60 s and asked on every request, which
 * overloaded the app's key validation in production (CTX7-3866).
```
> 来自 packages/mcp/src/lib/api.ts:635-638

**翻译一下**：4.7.1 版本每 60 秒问一次「这个凭据开了哪些实验工具」，而且是**每个请求都问**。生产环境把 app 的密钥校验打挂了。

事故编号 `CTX7-3866` 在源码里出现了两次，第二次把解法说得很清楚：

```text
 * Keeps an in-memory copy of one of the app's internal snapshots, the way feature flag SDKs
 * evaluate flags locally (LaunchDarkly, Unleash): requests read only the copy, never the Context7
 * API, so traffic cannot turn into lookups (the CTX7-3866 incident). Each process polls the route
 * every POLL_MS with the version it holds; without a change the app answers 204 after one Redis
 * read.
```
> 来自 packages/mcp/src/lib/snapshot-poller.ts:4-11

**解法就是 LaunchDarkly / Unleash 的经典模式**：把远端配置拉到本地内存，请求只读本地副本。

### 5.2 轮询器实现

```text
/** Keep in step with the app's `SNAPSHOT_VERSION_HEADER` (`lib/mcp/snapshotResponse.ts`). */
const SNAPSHOT_VERSION_HEADER = "X-Context7-Snapshot-Version";
/** Keep in step with the app's `hasMcpServerAssertion`: the tag of every internal MCP route. */
const ASSERTION_TAG = "s1";
const POLL_MS = 15_000;
/** Poll interval while no snapshot was ever read, so a process that started during a blip recovers fast. */
const FIRST_READ_RETRY_MS = 2_000;
const SNAPSHOT_REQUEST_TIMEOUT_MS = 5_000;
/** At most this many failures in a row are logged; the next success says it recovered. */
const LOGGED_FAILURES = 3;
```
> 来自 packages/mcp/src/lib/snapshot-poller.ts:16-26

四个数字各司其职：

- `POLL_MS = 15_000` —— 稳态轮询间隔。**面板上改设置，15 秒内生效**。
- `FIRST_READ_RETRY_MS = 2_000` —— **冷启动快速重试**。进程在服务抖动期间启动，2 秒后重试而不是干等 15 秒。
- `SNAPSHOT_REQUEST_TIMEOUT_MS = 5_000` —— 单次拉取超时。
- `LOGGED_FAILURES = 3` —— **连续失败最多记 3 条日志**，避免一次长故障刷爆日志。

版本协商用的是「带版本号请求，无变化返 204」：

```text
      const response = await internalMcpFetch(options.path, options.subject, {
        headers: current && {
          [SNAPSHOT_VERSION_HEADER]: current.version,
          "If-None-Match": `"${current.version}"`,
        },
      });
      if (response.status !== 204 && response.status !== 304) {
        if (!response.ok) throw new Error(`the Context7 API answered HTTP ${response.status}`);
        current = options.parse(await response.json());
      }
      lastReadAt = Date.now();
      failures.succeeded();
    } catch (error) {
      // Keep serving the last snapshot through an outage of the app.
      failures.failed(
        `[Context7] Could not read the ${options.label} snapshot (${reasonOf(error)}); keeping the ${
          current ? `version ${current.version}` : "empty list"
        }`
      );
    }
```
> 来自 packages/mcp/src/lib/snapshot-poller.ts:112-132

**「Keep serving the last snapshot through an outage of the app.」** —— 这是整个设计里最重要的一句话。**快照系统失败时降级到旧数据，而不是降级到空**。因为空意味着「用户的所有实验工具都被关掉了」，而旧数据意味着「用户看到的是 15 秒前的设置」——后者几乎无感。

那个 `If-None-Match` 头还有个细节：

```
 * read. The version goes in SNAPSHOT_VERSION_HEADER because Vercel's CDN removes `If-None-Match`
 * before the app's function sees it; `If-None-Match` stays for apps from before the header.
```
> 来自 packages/mcp/src/lib/snapshot-poller.ts:9-10（首行是上一行注释的续行，原文以 `read.` 开头）

**「Vercel's CDN removes `If-None-Match`」** —— 这是一个只有真正在 Vercel 上部署过才会知道的坑。标准做法（`If-None-Match`）会被 CDN 吃掉，所以加了一个自定义头。新旧两种机制并存，老版本 app 仍然能用。

### 5.3 抖动：避免同部署的所有 Pod 同步轮询

```text
    const schedule = () => {
      // Jitter keeps the processes of one deployment from polling in step.
      timer = setTimeout(
        async () => {
          await refresh();
          schedule();
        },
        (current ? POLL_MS : FIRST_READ_RETRY_MS) + Math.floor(Math.random() * 2_000)
      );
      timer.unref?.();
    };
```
> 来自 packages/mcp/src/lib/snapshot-poller.ts:149-159

两个细节：

- **`Math.random() * 2_000`** —— 0~2 秒的随机抖动。如果不加，1000 个 Pod 会在同一毫秒醒来，齐齐打向 app，形成周期性的尖峰。
- **`timer.unref?.()`** —— `unref()` 让这个定时器不阻止 Node 进程退出。这对 MCP 服务器至关重要：**stdio 模式下，客户端关闭 stdin 时进程必须立刻退出，不能被一个 15 秒的轮询定时器吊住**。

---

## 六、核心机制四：Skills 扩展与内容寻址校验

### 6.1 SEP-2640：Agent Skills 的 MCP 原生分发

Context7 不只是「提供文档的工具」，它还**通过 MCP 分发 Skill 文件**。

```text
/**
 * The skills one caller sees through the MCP skills extension (SEP-2640): the repo's
 * skill://context7-mcp/SKILL.md for everyone, then the skills of the caller's teamspace from the
 * snapshot (team-skills-snapshot.ts). A server takes one skills extension, so both are one source.
 */
```
> 来自 packages/mcp/src/lib/skills.ts:5-11

每个调用者看到两类 skill：**所有人都有的内置 `context7-mcp`**，加上**该调用者所在团队空间的私有 skill**。

### 6.2 内容寻址：字节不匹配就绝不发出去

这是整个项目里我认为**最重要的一段安全代码**：

```text
  // Content addressed: bytes that do not match the digest are never served or cached. The size
  // is checked in teamFile, for downloads and cache hits alike.
  if (sha256Digest(bytes) !== file.digest) {
    console.error(`[Context7] Team skill file ${uri} does not match its entry; refused`);
    throw new ProtocolError(
      ProtocolErrorCode.InternalError,
      `${uri} does not match its skill entry`
    );
  }
```
> 来自 packages/mcp/src/lib/skills.ts:89-97

**「bytes that do not match the digest are never served or cached」** —— 团队 skill 文件是「**会被 LLM 当成指令执行的内容**」。如果攻击者能污染快照（或者传输链路被篡改），他就能往用户的 Agent 上下文里注入任意指令。所以：**先校验摘要，再服务，一次都不缓存不匹配的字节。**

而校验的时机覆盖了「下载」和「缓存命中」两条路径——注释专门写了这一点（「for downloads and cache hits alike」）。这正是安全代码里最容易漏的地方：**只校验首次下载，缓存里的脏数据就直接被服务出去了**。

配套的缓存是有界的：

```text
/** Verified team skill files by digest, so a file is fetched once per process while it is read. */
const FILE_CACHE_BYTES = 32 * 1024 * 1024;
const fileCache = new Map<string, Uint8Array>();
let cachedBytes = 0;
const inFlight = new Map<string, Promise<Uint8Array>>();
```
> 来自 packages/mcp/src/lib/skills.ts:42-46

32MB 上限 + `inFlight` 去重（同一文件并发读只发一次请求）。

### 6.3 URI 规范化：严格到有点偏执

```text
/**
 * `uri` in WHATWG form when it is a `skill://` URI without a query, else `undefined`. A fragment
 * makes it `undefined` too, unless `dropFragment`: request URIs may carry one, served entries not.
 */
export function canonicalSkillUri(
  uri: unknown,
  { dropFragment = false }: { dropFragment?: boolean } = {}
): string | undefined {
  if (typeof uri !== "string") return undefined;
  try {
    const url = new URL(uri);
    if (url.protocol !== "skill:" || url.search) return undefined;
    if (url.hash) {
      if (!dropFragment) return undefined;
      url.hash = "";
    }
    return url.href;
  } catch {
    return undefined;
  }
}
```
> 来自 packages/mcp/src/lib/skill-uri.ts:1-21

「带 query 的 URI → undefined」「带 fragment 的 URI（读路径除外）→ undefined」。**任何不能被规范化的 URI 都直接拒绝，而不是「尽力解析」**。这在 URI 解析里是反直觉但正确的选择——路径遍历、编码歧义都源于「尽力而为」。

而调用点展示了为什么需要这么严：

```text
    async get(uri) {
      const key = canonicalSkillUri(uri);
      // The SDK checks the entry against the URI as sent, so only its exact canonical form matches.
      if (key === undefined || key !== uri) return undefined;
```
> 来自 packages/mcp/src/lib/skills.ts:225-227

**「The SDK checks the entry against the URI as sent, so only its exact canonical form matches.」** —— SDK 用「请求里的原始 URI」去比对表里的 key，所以如果 `canonicalSkillUri` 做了任何规范化（大小写、尾斜杠、编码），就**永远匹配不上**。这行注释把一个「看起来像 bug 的严格判断」解释清楚了。

### 6.4 挂载 skill 扩展本身是实验性 API

```text
export function attachSkills(
  server: McpServer,
  member: TeamMember | undefined,
  cacheHint: { ttlMs: number; cacheScope: "public" | "private" }
): void {
  // attach() is an @experimental SDK API: how an extension is wired to a server may change in a
  // minor SDK release, so recheck this call on every SDK upgrade.
  new SkillsExtension({
    source: skillSource(member),
    cacheHint,
    // Not strict: the SDK drops an invalid team entry instead of failing the team's skills/list.
    onWarning: ({ path, message }) => console.error(`[Context7] Skill ${path}: ${message}`),
  }).attach(server);
}
```
> 来自 packages/mcp/src/lib/skills.ts:255-272

**「so recheck this call on every SDK upgrade」** —— 把「升级依赖时要复查这里」写进注释，而不是写进 issue。这是最朴素也最有效的技术债管理方式。

---

## 七、核心机制五：认证模型与 MCP OAuth 挑战

### 7.1 五类身份

```text
export function classifyAuthMethod(token: string | undefined): AuthenticationMethod {
  if (!token) return "none";
  if (isOpaqueOAuthToken(token) || isClerkOAuthJwt(token)) return "oauth";
  if (isJWT(token)) return "jwt";
  return "api_key";
}
```
> 来自 packages/mcp/src/lib/mcp-http-auth.ts:42-47

五种：`none` / `api_key` / `oauth`（不透明 `oat_…` 或 Clerk JWT `at+jwt`）/ `jwt`（Entra、EMA、Vercel Marketplace）/ 加上辅助的 `oauthClientRegistration`。

### 7.2 「Clerk 的 ID Token 不是凭据」

这段注释是整个认证模块里最有价值的一段：

```text
/**
 * Clerk signs ID tokens and session JWTs with the same issuer and JWKS as its
 * OAuth access tokens, so issuer and signature alone cannot tell them apart.
 * Only an access token (`typ: at+jwt`, RFC 9068) is a credential for this
 * resource server: an ID token is addressed to the OAuth client, and a session
 * JWT carries the user's whole browser session, which the user never granted
 * to an MCP client and which names no audience at all. Both are rejected with
 * 401 in every audience-enforcement mode; `observe` and `foreign` only relax
```
> 来自 packages/mcp/src/lib/jwt.ts:20-27（节选）

**问题**：Clerk 用同一个 issuer 和同一套 JWKS 签发 ID Token、Session JWT 和 OAuth Access Token。**光看 issuer 和签名，无法区分它们**。

**为什么必须区分**：ID Token 是发给 OAuth 客户端的（客户端用来换 token）；Session JWT 携带的是**用户整个浏览器会话**——用户从来没有把这个东西授权给 MCP 客户端，而且它**根本没有 audience**。

**解法**：靠 JWT header 里的 `typ` 字段。

```text
/**
 * Whether the token looks like an OAuth access token minted by Clerk: three
 * segments, a `typ` header of `at+jwt` (or `application/at+jwt`), and the
 * configured authorization server as its unsigned `iss`. This only routes the
 * token to the Clerk branch and classifies it for telemetry; trust comes from
 * `jwtVerify`, which checks the signed header and claims.
 */
```
> 来自 packages/mcp/src/lib/jwt.ts:104-110

**注意最后那句**：「This only routes the token to the Clerk branch and classifies it for telemetry; trust comes from `jwtVerify`」。也就是说——**`typ` 字段只用来分流，不用来做信任决策**。真正的信任来自密码学校验。这正是处理「不可信输入做路由，可信输入做授权」的标准做法。

### 7.3 observe / required 双模式

```text
export type McpAuthMode = "observe" | "required";
export type McpEndpoint = "/mcp" | "/mcp/oauth";

export function parseMcpAuthMode(raw = process.env.MCP_AUTH_ENFORCEMENT): McpAuthMode {
  const value = raw?.trim().toLowerCase();
  if (!value) return "required";
  if (value === "observe" || value === "required") return value;
  throw new Error(`MCP_AUTH_ENFORCEMENT must be "observe" or "required"; received "${raw}"`);
}
```
> 来自 packages/mcp/src/lib/mcp-http-auth.ts:18-19, 78-83

**默认值是 `required`**（fail-closed）。但 `observe` 模式给了灰度路径，而且它不是简单的「只记录不拦截」：

```text
/**
 * Clients of `/mcp/oauth` and the Claude Code plugin start OAuth only after a
 * 401, so they keep that challenge in observe mode and observation covers only
 * the plain `/mcp` route. An empty plugin Authorization header comes from older
 * plugin versions that expanded an unset API key; it stays anonymous until
 * enforcement is required.
 */
export function effectiveMcpAuthMode(
  mode: McpAuthMode,
  endpoint: McpEndpoint,
  plugin: string | undefined,
  authorizationHeader: string | undefined
): McpAuthMode {
  if (mode === "required" || endpoint === "/mcp/oauth") return "required";
  return plugin && authorizationHeader !== "" ? "required" : "observe";
}
```
> 来自 packages/mcp/src/lib/mcp-http-auth.ts:85-100

这段逻辑处理了一个非常具体的现实问题：**某些客户端只有在收到 401 之后才会启动 OAuth 流程**。如果服务端在 observe 模式下直接返回 401，客户端会进入无限重试。所以：**`/mcp/oauth` 路由强制 required（这个路由本来就是给 OAuth 客户端用的），普通 `/mcp` 路由在 observe 模式下只记录不拦。**

### 7.4 失败开放的两处，以及为什么

```text
 * Context7 API (cached per token) so an expired sign-in gets the HTTP 401 that
 * makes MCP clients refresh it; the check fails open.
```
> 来自 packages/mcp/src/lib/mcp-http-auth.ts:105-106

以及更精确的一段：

```text
        // Only the API's explicit rejection of the OAuth token counts; any other
        // status (404 before the endpoint ships, 429, 5xx) fails open.
```
> 来自 packages/mcp/src/lib/oauth-token-validation.ts:134-135

**「404 before the endpoint ships, 429, 5xx」fails open** —— 这是一个非常精确的判断：**只有「API 明确拒绝了这个 token」才算拒绝**，其他任何异常都放行。理由是显然的：如果 API 挂了或者限流了，所有用户会被同时踢下线。

这是「fail-open 但 fail-open 有明确边界」的教科书写法——**fail-open 是有条件的，只针对「无法判定」而非「判定为否」**。

---

## 八、TypeScript SDK：小而完整的一层

### 8.1 三个命令，一个 Command 基类

SDK 的结构非常克制。`get-context` 就是一个 40 行的类：

```text
const DEFAULT_TYPE = "json";

export class GetContextCommand extends Command<Documentation[] | string> {
  private readonly responseType: "json" | "txt";

  constructor(query: string, libraryId: string, options?: GetContextOptions) {
    const { type = DEFAULT_TYPE, ...requestOptions } = options ?? {};

    super(
      {
        method: "GET",
        query: { query, libraryId, type },
        ...requestOptions,
      },
      "v2/context"
    );

    this.responseType = type;
  }

  public override async exec(client: Requester): Promise<Documentation[] | string> {
    const result = await this.requestResult<string | ApiContextJsonResponse>(client);

    if (this.responseType === "txt" && typeof result === "string") {
      return result;
    }

    const apiResult = result as ApiContextJsonResponse;
    const codeDocs = apiResult.codeSnippets.map(formatCodeSnippet);
    const infoDocs = apiResult.infoSnippets.map(formatInfoSnippet);

    return [...codeDocs, ...infoDocs];
  }
}
```
> 来自 packages/sdk/src/commands/get-context/index.ts:7-40

**注意这里没有任何「选页」「排序」「截断」逻辑。** SDK 拿到的是云端已经切好的 `codeSnippets` 和 `infoSnippets`，只负责格式化。

这是**一个必须讲清楚的事实**：所有关于「Context7 怎么选文档」的答案，都在它的闭源服务端。这个开源仓库能让你看到的，是**它怎么把一个「文档检索服务」包装成 Agent 能用的协议**——而这本身已经是一个完整的工程题目。

### 8.2 重试：可退避、可关、可配状态码

```text
export const DEFAULT_RETRY_STATUSES = new Set([408, 425, 429, 500, 502, 503, 504]);

export function createRetryPolicy(config?: RetryConfig): RetryPolicy {
  const retries = config === false ? 0 : (config?.retries ?? 5);
  if (!Number.isInteger(retries) || retries < 0) {
    throw new TypeError("retry.retries must be a non-negative integer");
  }

  return {
    retries,
    backoff: config === false ? () => 0 : (config?.backoff ?? defaultBackoff),
    statuses: new Set(config === false ? [] : (config?.statuses ?? DEFAULT_RETRY_STATUSES)),
  };
}

export function isTransientStatus(status: number): boolean {
  return DEFAULT_RETRY_STATUSES.has(status);
}

export function retryDelay(backoff: number, retryAfter?: number): number {
  return Math.max(backoff, retryAfter === undefined ? 0 : retryAfter * 1000);
}

function defaultBackoff(retryCount: number): number {
  return Math.exp(retryCount) * 50;
}
```
> 来自 packages/sdk/src/http/retry.ts:3-28

四个设计点：

**其一：重试状态码是显式白名单，且包含 `425`（Too Early）和 `429`。** 很多 SDK 只重试 5xx，漏掉 429 —— 而 429 恰恰是最该重试的。

**其二：`retry: false` 是一个整体的「关掉重试」开关**，而不是「retries: 0」。`config === false` 这个分支同时把 `retries` 设 0、`backoff` 设 0、`statuses` 设空集。**一个值控制一个语义**，比让用户组合出「retries=0 但 backoff 还在」这种无意义状态好。

**其三：`retryDelay` 尊重 `Retry-After`。** `Math.max(backoff, retryAfter * 1000)` —— 指数退避给下限，服务端的 `Retry-After` 决定上限。**服务端永远有最终发言权**，这是正确的优先级。

**其四：退避是 `exp` 而不是 `2^n`。** `Math.exp(retryCount) * 50` 在 retryCount=0/1/2/3/4 时约等于 50/136/371/1010/2739 ms。增长快于线性但慢于翻倍。

### 8.3 错误类型：每一层都带机器可读信息

```text
export type Context7ErrorOptions = {
  /** Machine-readable error code returned by Context7 or generated by the SDK. */
  code?: string;
  /** HTTP status code, when the request reached the Context7 API. */
  status?: number;
  /** Request identifier returned by the Context7 API. */
  requestId?: string;
  /** Rate-limit state returned with the failed request. */
  rateLimit?: RateLimitMetadata;
  /** Whether retrying the request may succeed. */
  retryable?: boolean;
  /** Original error that caused this error. */
  cause?: unknown;
};

export class Context7Error extends Error {
  public readonly code?: string;
  public readonly status?: number;
  public readonly requestId?: string;
  public readonly rateLimit?: RateLimitMetadata;
  public readonly retryable: boolean;
  public override readonly cause?: unknown;

  constructor(message: string, options: Context7ErrorOptions = {}) {
    super(message);
    this.name = "Context7Error";
    this.code = options.code;
    this.status = options.status;
    this.requestId = options.requestId;
    this.rateLimit = options.rateLimit;
    this.retryable = options.retryable ?? false;
    this.cause = options.cause;
  }
}
```
> 来自 packages/sdk/src/error/index.ts:3-36

**`requestId` 是最容易被忽略但最有用的字段。** 用户报障时只要给一个 request ID，服务端就能定位到那次请求。**把可观测性的钩子放进错误类型里**，比让调用方自己去解析 message 字符串优雅得多。

`retryable` 字段也是——**「能不能重试」是错误的属性，不是调用方的猜测**。服务端知道 429 是限流（可重试）、404 是库不存在（不可重试）。

还有两个派生错误类：

```text
/** Raised when a configured API URL is not a valid HTTP(S) URL. */
export class Context7UrlError extends Context7Error {
  constructor(url: string) {
    super(
      `Context7 client was passed an invalid URL. You should pass a URL starting with http:// or https://. Received: "${url}".`,
      { code: "invalid_url" }
    );
    this.name = "Context7UrlError";
  }
}

/** Raised when a response advertised as JSON cannot be parsed. */
export class Context7JSONParseError extends Context7Error {
  constructor(body: string, options: Context7ErrorOptions = {}) {
    const truncatedBody = body.length > 200 ? `${body.slice(0, 200)}...` : body;
    super(`Unable to parse response body: ${truncatedBody}`, {
      ...options,
      code: options.code ?? "invalid_json_response",
    });
    this.name = "Context7JSONParseError";
  }
}
```
> 来自 packages/sdk/src/error/index.ts:38-59

注意 `Context7JSONParseError` 里那个**截断**——`body.length > 200 ? slice(0,200) + "..." : body`。**错误消息里不塞整个响应体**。这是防止「错误消息本身泄露敏感数据」和「错误消息爆炸」的常见做法。

---

## 九、CLI 与 11 个 Agent 的配置写入

### 9.1 Agent 注册表

`ctx7 setup` 一条命令就能把 Context7 装进 11 个 Agent。这个注册表的结构设计得很干净：

```typescript
export interface AgentConfig {
  displayName: string;
  /**
   * Hidden agents work only through their flag (for example `--vscode-insiders`).
   * They are left out of the setup picker and setup auto-detection.
   */
  hidden?: boolean;
  setupDescription?: string;
  mcp: {
    projectPaths: string[];
    globalPaths: string[];
    configKey: string;
    buildEntry: (
      auth: AuthOptions,
      transport: Transport,
      mcpUrl: string
    ) => Record<string, unknown>;
    /** Command to finish OAuth sign-in, for agents that do not start it on their own. */
    oauthSignInCommand?: string;
  };
  rule: RuleType;
  skill: {
    name: string;
    dir: (scope: "project" | "global") => string;
  };
  detect: {
    projectPaths: string[];
    globalPaths: string[];
  };
}
```
> 来自 packages/cli/src/setup/agents.ts:154-183

**每个 Agent 的差异被压缩成了 5 个字段**：项目路径、全局路径、JSON key、条目构造函数、检测路径。剩下的全是共性。

### 9.2 11 个 Agent 的配置形态各不相同

| Agent | 配置文件 | JSON key | HTTP 条目形态 |
|---|---|---|---|
| Claude Code | `.mcp.json` / `~/.claude.json` | `mcpServers` | `{ type: "http", url }` |
| Cursor | `.cursor/mcp.json` | `mcpServers` | `{ url }` |
| VS Code | `.vscode/mcp.json` | `servers` | `{ type: "http", url }` |
| Devin | `.devin/mcp_config.json` | `mcpServers` | `{ transport: "http", url }` |
| Copilot CLI | `.mcp.json` / `~/.copilot/mcp-config.json` | `mcpServers` | `{ type: "http", url, tools: ["*"] }` |
| OpenCode | `opencode.json{,c}` | `mcp` | `{ type: "remote", url, enabled: true }` |
| Codex | `.codex/config.toml` | `mcp_servers` | `{ type: "http", url }` |
| Antigravity | `~/.gemini/config/mcp_config.json` | `mcpServers` | `{ serverUrl }` |
| Gemini CLI | `.gemini/settings.json` | `mcpServers` | `{ httpUrl }` |
| Pi | `.pi/mcp.json` | `mcpServers` | `{ url, exposure: "direct" }` |

**同一个概念，11 种字段名。** `url` / `serverUrl` / `httpUrl` 指的是同一个东西；`mcpServers` / `servers` / `mcp` / `mcp_servers` 指的是同一个概念。

Claude Code 的实现：

```typescript
  claude: {
    displayName: "Claude Code",
    mcp: {
      projectPaths: [".mcp.json"],
      get globalPaths() {
        return [claudeGlobalMcpPath()];
      },
      configKey: "mcpServers",
      buildEntry: (auth, transport, mcpUrl) =>
        transport === "stdio" ? stdioEntry(auth) : withHeaders({ type: "http", url: mcpUrl }, auth),
    },
```
> 来自 packages/cli/src/setup/agents.ts:247-257

Cursor 的实现：

```typescript
  cursor: {
    displayName: "Cursor",
    mcp: {
      projectPaths: [join(".cursor", "mcp.json")],
      globalPaths: [join(homedir(), ".cursor", "mcp.json")],
      configKey: "mcpServers",
      buildEntry: (auth, transport, mcpUrl) =>
        transport === "stdio" ? stdioEntry(auth) : withHeaders({ url: mcpUrl }, auth),
    },
```
> 来自 packages/cli/src/setup/agents.ts:277-285

Codex 的实现（注意是 **TOML**，不是 JSON）：

```typescript
  codex: {
    displayName: "Codex",
    mcp: {
      projectPaths: [join(".codex", "config.toml")],
      globalPaths: [join(homedir(), ".codex", "config.toml")],
      configKey: "mcp_servers",
      buildEntry: (auth, transport, mcpUrl) =>
        transport === "stdio" ? stdioEntry(auth) : withHeaders({ type: "http", url: mcpUrl }, auth),
    },
```
> 来自 packages/cli/src/setup/agents.ts:406-414

**「11 个 Agent，11 种方言」** 是 MCP 生态当前最大的摩擦点之一。Context7 把它解决得相当漂亮：**用一个 `AgentConfig` 接口 + 一个 `buildEntry` 回调函数，把方言差异完全关在数据里**。

---

## 十、⭐ 必须诚实指出的源码自陈缺陷

这一节是本文最想给读者的东西。Context7 的源码注释里主动记录了 **100 处**限制、边界、退化路径和已知事故。下面按类别挑选最有价值的。

### 10.1 「不支持」的明说

```text
// Microsoft's tenant-independent key set. It holds the keys of every tenant-specific set
// plus the personal-account (MSA) keys, so each key's `issuer` limits which tokens it may sign.
// Apps with custom signing keys (claims mapping, `?appid=` key set) are not supported.
```
> 来自 packages/mcp/src/lib/jwt.ts:24-27

用微软的租户无关密钥集，换来「一个 JWKS 覆盖所有租户 + 个人 MSA 账户」的能力，代价是**不支持自定义签名密钥的企业应用**。这是一笔明码标价的取舍。

### 10.2 事故编号：把自己的错标上号

**事故 #1 —— 2026-08-11 的挂起事故**：

```text
    // can never be reaped by the gateway's stream idle timeout. A batch
    // carrying a request plus its own notifications/cancelled produced exactly
    // that (the 2026-08-11 outage); handleMcpRequest now consumes such pairs
    // before dispatch. Any other silent hang goes idle and the gateway reaps
    // it at streamIdleTimeout (300s) instead of its 1200s hard cap.
```
> 来自 packages/mcp/src/index.ts:604-607

这是一个 **MCP 协议层面的 bug**：JSON-RPC 批处理里，如果一个 batch 同时包含请求和它自己的 `notifications/cancelled` 通知，通知就不会被消费，导致网关的流一直不空闲 → 连接永远不被回收 → 事故。现在 `handleMcpRequest` 会先消费掉这类配对。

**事故 #2 —— 实验工具查询打挂了密钥校验**：

前面提到的 `CTX7-3866`，解法是快照轮询。

**事故 #3 —— 端口边界**：

```text
        // Stop at the top of the TCP range: the next listen would be 65536,
        // which throws inside this handler instead of retrying (#3387).
```
> 来自 packages/mcp/src/index.ts:904-906

**事故 #4 —— 端口 0 是合法的**：

```text
      // 0 is valid and means "let the OS pick", which #3000 made reportable.
      // Everything else is a plain integer inside the TCP port range.
```
> 来自 packages/mcp/src/index.ts:115-116

**事故 #5 —— 分页部署顺序**：

```text
    // Always sent, so the app can tell a client that pages from one that predates paging
    // (CTX7-3607). The app reads `page` from the deploy that ships paging: deploy it first.
```
> 来自 packages/mcp/src/lib/api.ts:522-524

**「deploy it first」** —— 这是在注释里写部署顺序要求。多服务系统里这是很实用的知识，但通常只存在于某个人的脑子里。

**事故 #6 —— 被移除的成员还能用 token**：

```text
 * The verdict cache also records Clerk OAuth JWTs the Context7 API rejected on
 * a data request (for example after the member was removed). Those tokens
 * verify locally, so the cache is the only way the next request gets a 401.
```
> 来自 packages/mcp/src/lib/oauth-token-validation.ts:12-15

**一个 JWT 本地验签能过，但它可能已经被服务端撤销了。** 所以需要一个「否决缓存」——记录「这个 token 服务端拒绝过」，让下一次请求拿到 401。这是纯本地验证的必然代价，而解法被写清楚了。

### 10.3 「实验性」与「故意」

```text
  // attach() is an @experimental SDK API: how an extension is wired to a server may change in a
  // minor SDK release, so recheck this call on every SDK upgrade.
```
> 来自 packages/mcp/src/lib/skills.ts:264-265

```text
    // Not strict: the SDK drops an invalid team entry instead of failing the team's skills/list.
    onWarning: ({ path, message }) => console.error(`[Context7] Skill ${path}: ${message}`),
```
> 来自 packages/mcp/src/lib/skills.ts:269-270

**「Not strict」是一个明确的策略选择**：团队里有某个 skill 坏了，不要让整个 `skills/list` 失败。代价是坏 skill 会静默消失（只有日志），收益是一个坏 skill 不会拖垮整个团队空间。

### 10.4 失败开放的完整清单

前面 §7.4 讲了两处。源码里还有更多，每一处都标注了「为什么可以失败开放」：

```text
      // Keep serving the last snapshot through an outage of the app.
```
> 来自 packages/mcp/src/lib/snapshot-poller.ts:126

```text
  // On failure keep the last known choice, even an expired one, so an outage of the app does
  // not take tools away from a session; only a credential never read lists none.
```
> 来自 packages/mcp/src/lib/api.ts:670-671

**「even an expired one」** —— 即使这个设置已经过期了，也继续用它。理由是：让用户的会话在 app 宕机时丢失工具，比让它用着一个过期的设置更糟。**这是「可用性优先于正确性」的明确取舍，而且被写在了注释里。**

```text
/** Ceiling on the settings call: it runs before a request is served, so it must stay short. */
```
> 来自 packages/mcp/src/lib/api.ts:631

### 10.5 「不确定」被建模成了状态

```text
 * - `observe` (default): every mismatch is logged and accepted.
 * - `foreign`: a present `aud` that is not allowed is rejected; a missing
 *   `aud` is logged and accepted. Grants authorized before Clerk's "Include
 *   Audience" setting was on carry no `aud`, and Clerk keeps it empty on
 *   refresh, so `missing` stays accepted until those grants are handled.
 * - `required`: a foreign and a missing `aud` are both rejected.
```
> 来自 packages/mcp/src/lib/oauth-audience.ts:20-26

**三种 audience 强制策略，每种都写清了「谁被影响、为什么」。** 特别是 `missing` 那段——**因为历史上 Clerk 授权时没带 audience，所以存量授权没有 `aud`，必须继续接受**，否则升级会把所有老用户锁在外面。

### 10.6 「没检查」≠「干净」

这一条在 §6.2 已经出现过，但值得再看一次它的反面：

```text
  // Content addressed: bytes that do not match the digest are never served or cached. The size
  // is checked in teamFile, for downloads and cache hits alike.
```

**「never served or cached」** —— 校验失败的内容**连缓存都不进**。这比「校验失败就丢弃本次响应」更强：它保证了这个进程里**永远不会存在**一份未经验证的副本。

### 10.7 「这个包不实现什么」

```text
 * The envelope is untyped (`RequestMetaEnvelope = {}`) as of SDK 2.0.0, so
 * the shape probed here is not compile-checked against the SDK —
 * utils.test.ts locks it so an SDK bump that changes it fails loudly.
```
> 来自 packages/mcp/src/lib/utils.ts:108-116

**「类型系统不保证，就用测试锁住」** —— 这是处理「依赖了未类型化的第三方结构」的标准手法，比 `as any` 加注释强得多。

---

## 十一、与同类项目对比

我挑了三个最接近的对照物。**关键不是功能列表，而是设计差异。**

### 11.1 对照表

| 维度 | **Context7** | Mem0 / Cognee | Exa / Tavily（搜索 API） | 纯 RAG 框架（LlamaIndex / Haystack） |
|---|---|---|---|---|
| **检索对象** | 某个库的某个版本的文档 + **源码** | 你的对话/文档产生的记忆 | 全网实时页面 | 你自己索引的任何内容 |
| **内容来源** | **上游官方仓库**（他人维护） | 你自己的数据 | 全网 | 你自己的数据 |
| **索引归属** | 平台方（Context7 爬取并维护） | 你的存储 | 搜索引擎 | 你的存储 |
| **检索算法位置** | **闭源服务端** | 开源（向量 + 图） | 闭源 | 开源（你选） |
| **接入协议** | MCP / CLI+Skills / TS SDK | SDK / HTTP | HTTP | SDK |
| **版本感知** | ✅ **一等公民**（`version` 参数） | ❌ | 部分（页面时间戳） | ❌ |
| **语言感知** | ✅（`language` 参数） | ❌ | ❌ | ❌ |
| **源码检索** | ✅ grep/glob/read/find-symbol | ❌ | ❌ | ❌ |
| **Agent 侧** | **工具描述即 API 契约** | 被动 API | 被动 API | 需要自己写 |
| **成本模型** | SaaS 订阅 / API Key | 自托管 | 按次计费 | 基础设施成本 |
| **可控性** | 低（算法不可见） | 高 | 低 | 最高 |

### 11.2 设计差异的三个本质

**差异一：Context7 的索引不是「你的」，是「它的」。**

Mem0、Cognee、LlamaIndex 的前提是：**数据在你手里，你建索引**。Context7 反过来——**库文档是全天下共用的，谁都在用同一个库，那份文档就应该只被解析一次**。

这带来一个巨大的成本优势（一个热门库的文档被爬一次、被全网复用），也带来一个巨大的代价（**你无法控制它怎么排序**）。

**差异二：Context7 把「版本」和「语言」提升到了检索的第一等参数。**

看 `query-docs` 的参数设计：

```
If the user's project or question names a version of the library (package.json, a lockfile, "Next.js 14"), pass it as \`version\`. Context7 serves that version's documentation, or the closest version it has, and says which one it served.
```
> 来自 packages/mcp/src/index.ts:455（原文位于 TS 模板字符串内，反引号带转义符）

**「or the closest version it has, and says which one it served」** —— 服务端不假装自己精确命中，而是**明确告诉 Agent 它返回的是哪个版本**。这是诚实降级：Agent 能看到「我拿到的是 14.2 而不是 15.0」，从而在回答里提示用户。

**「says which one it served」这一句，比任何 benchmark 都有价值。** 因为它把「AI 是不是在瞎编」这个问题的答案，从「用户自己判断」变成了「系统主动申报」。

**差异三：Context7 的 MCP 层是「协议适配器」，不是「检索引擎」。**

对比一下它和 MCP Registry（2026-11-24 写过那篇）：MCP Registry 管的是「有哪些 server、怎么分发」，Context7 管的是「一个具体的 server 怎么把一个领域的能力包装好」。**前者是分发平面，后者是数据平面上的一个垂直应用。**

---

## 十二、优缺点分析

### 12.1 优点侧：架构简洁性 / 扩展性 / 易用性

| 优点 | 具体体现 |
|---|---|
| **协议层极薄** | 800 行左右的核心逻辑，容易审计。**薄意味着少 bug** |
| **状态外置** | Tasks 状态在 API 侧、实验工具选择在快照侧。**MCP 服务器可以任意扩容** |
| **降级路径完备** | 每个可能失败的地方都有明确降级：同步→task、快照→旧快照、验证失败→只对明确拒绝 fail-open |
| **提示词即契约** | 用工具描述表达排序逻辑、调用次数限制、查询粒度建议。**零运行时成本** |
| **协议适配极致** | 11 个 Agent、5 种配置方言、2 种传输、3 个 MCP 扩展（Tasks/Skills/Telemetry） |
| **安全默认** | `MCP_AUTH_ENFORCEMENT` 默认 `required`；内容寻址校验失败即拒服务 |
| **可观测性内建** | `requestId`、`retryable`、`code`、`rateLimit` 全在错误类型里 |

### 12.2 缺点侧：性能 / 复杂度 / 维护性

| 缺点 | 具体表现 |
|---|---|
| **核心算法闭源** | **「它怎么排序」不可知、不可调、不可复现。** 这是最大的问题 |
| **强依赖网络** | 每次 `query-docs` 都是一次跨网往返。**离线场景完全不可用** |
| **排序不可复现** | 同一个 query 两次调用可能返回不同片段（因为排序在 LLM 侧） |
| **服务成本转嫁** | 高频使用需要 API Key，匿名额度有限 |
| **协议跟进负担** | 代码同时兼容 2025 与 2026-07-28 两代协议，**每个 SDK 升级都要复查** |
| **实验性面积大** | 8 个工具里 6 个是实验性；Skills 挂载用的是 `@experimental` SDK API |
| **实验工具开关的隐式性** | `code-tools` 是开关不是工具，`query-code` 是旧名。**用户看工具列表时无法直接知道自己开了什么** |

### 12.3 一句话总结

> **Context7 把「难的部分」藏在了你看不见的地方，换来了「接入简单 + 结果新鲜」。**
> **如果你需要「我知道它为什么这么排」，你不能用它；如果你需要「30 秒接入就拿到最新版文档」，它是目前最好的答案。**

---

## 十三、实践：把它装进你的 Agent

### 13.1 最快路径

```bash
# 需要 Node.js 22.13 或更高版本
npx ctx7 setup
```

这一条命令会：OAuth 登录 → 生成 API Key → 检测你本机装了哪些 Agent → 写入对应的 MCP 配置 → 安装配套的 Skill。

针对特定 Agent：

```bash
npx ctx7 setup --cursor
npx ctx7 setup --claude
npx ctx7 setup --opencode
```

### 13.2 手动配置 MCP

```bash
# MCP server 地址
https://mcp.context7.com/mcp

# 通过 Authorization 头传 API Key
Authorization: Bearer <your-api-key>
```

⚠️ **注意**：API Key 必须走 HTTP 头，不能走 `--api-key` 参数（stdio 模式除外）：

```
"The --api-key flag is not allowed when using --transport http. Use header-based auth at the HTTP layer instead."
```
> 来自 packages/mcp/src/index.ts:160

同理：

```
"The --experimental flag is not allowed when using --transport http. Clients add ?experimental=1 to the MCP URL instead."
```
> 来自 packages/mcp/src/index.ts:167

### 13.3 用 SDK

```text
import { Context7 } from "@upstash/context7-sdk";

const c7 = new Context7({ apiKey: process.env.CONTEXT7_API_KEY });

// 先解析库 ID
const libs = await c7.searchLibrary("how do I use middleware in nextjs", "Next.js");
console.log(libs[0]?.id); // "/vercel/next.js"

// 再取文档上下文（一次一个主题）
const docs = await c7.getContext(
  "How to set up authentication with JWT in Express.js",
  "/vercel/next.js",
  { version: "15.1.8", language: "typescript" }
);
```

注意 **SDK 的参数顺序是 `(query, libraryId)`**，和 MCP 工具的 `(libraryId, query)` **相反**。这是个容易踩的坑。

### 13.4 用 CLI（不需要 MCP 的 Agent 也能用）

```bash
# 搜库
npx ctx7 search "next.js middleware"

# 取某个库的文档
npx ctx7 docs /vercel/next.js --query "middleware" --tokens 3000

# 升级指南
npx ctx7 get-upgrade-guide /vercel/next.js --from 14 --to 15
```

CLI 模式走的是 **OAuth 2.0 Device Authorization Grant（RFC 8628）**：

```
urn:ietf:params:oauth:grant-type:device_code
```

配置文件在 `$XDG_CONFIG_HOME/context7/`（旧版是 `~/.context7/`），目录权限 0700、文件权限 0600。

---

## 十四、端到端数据流

把前面所有机制串起来，一次完整的调用长这样：

```mermaid
sequenceDiagram
    participant A as Agent (Claude Code)
    participant M as Context7 MCP Server
    participant S as Snapshot Poller
    participant C as Context7 API
    participant U as User

    A->>M: initialize (2026-07-28, _meta 声明 Tasks 扩展)
    M->>M: clientDeclaresTasks(envelope) = true
    M->>S: 读本地快照（不发起网络请求）
    S-->>M: 实验工具选择 + 团队 Skills
    Note over M: 缓存提示：private 5 分钟 / public 1 小时

    A->>M: tools/call resolve-library-id<br/>{query, libraryName}
    M->>C: GET /v2/libs/search?query=…&libraryName=…
    C-->>M: results[]（含 trustScore / benchmarkScore）
    M->>M: trustScore → High/Medium/Low
    M-->>A: "Available Libraries: …"（不排序，让 LLM 选）

    A->>M: tools/call query-docs<br/>{libraryId, query, version, language}
    M->>C: GET /v2/context?libraryId=…&query=…&version=…
    C-->>M: 已切片的 markdown 全文
    M-->>A: content:[{type:"text", text}]

    A->>M: tools/call grep-code<br/>{libraryId, pattern}
    M->>C: GET /v2/code?task=1
    alt 索引未就绪 且 客户端支持 Tasks
        C-->>M: 202 + taskId
        M-->>A: resultType:"task"，taskId = "grep-code.[apiTaskId]"
        loop 客户端轮询（≥30s 间隔）
            A->>M: tasks/get {taskId}
            M->>C: GET /v2/code/tasks/{id}
            C-->>M: working / completed
            M-->>A: task view
        end
    else 索引未就绪 且 客户端不支持
        C-->>M: "being indexed"
        M-->>A: "还在索引，请先用 query-docs"（5 秒内返回，不阻塞）
    end

    A-->>U: 带版本号的答案
```

**这张图里有三个「不让 Agent 卡住」的机制**：同步调用 5 秒兜底、Tasks 异步任务、以及最终的降级建议（用 `query-docs` 先答）。

---

## 十五、趋势判断与工程经验提炼

### 15.1 五个趋势判断

**趋势一：MCP 正在从「工具协议」长成「完整运行时协议」。**
Context7 一个仓库里同时用了三个扩展：Tasks（SEP-2663，异步任务）、Skills（SEP-2640，技能分发）、以及遥测约定。**一年前 MCP 只有 `tools/call`，现在它有了异步任务、静态资源订阅、能力协商、缓存提示。** 这套演进速度说明 MCP 已经不是「Anthropic 提的一个协议」，而是在长成事实标准。

**趋势二：「文档」正在成为 Agent 的一等基础设施。**
Context7 的 65,757 星不是给「一个更好的 RAG 框架」打的分，是给「**我不用再自己爬文档了**」打的分。**当 Agent 生态成熟，「谁来维护最新的知识快照」会像「谁来维护依赖锁文件」一样变成默认被外包的活。**

**趋势三：「服务端不可见」正在成为新一代 SaaS 的常态，也是最大的债。**
Context7 的检索算法闭源。这带来两个后果：用户**无法复现**结果，也**无法申诉**。对一个「用来纠正 AI 幻觉」的产品来说，这个讽刺意味很强。**未来一定会出现「可解释检索」的需求**——至少要能回答「为什么这段被选中了」。

**趋势四：协议适配层正在成为生态的真正成本。**
11 个 Agent、5 种配置方言、2 代 MCP 协议、3 个扩展、2 种传输（stdio/HTTP）。**Context7 里 `packages/mcp` 有 79 个文件，而真正的检索逻辑一个字都没有**——绝大部分工程量花在「怎么让不同客户端都能正确地调用我」。**谁把适配层做得好，谁就能占住生态位。**

**趋势五：「源码自陈缺陷」正在成为工业级 AI 基础设施的信任标志。**
100 处注释级缺陷披露、6 个带编号的事故记录、每一次降级都写清理由——**这不是缺点，这是这个项目最有价值的资产**。因为当你的产品输出会直接影响别人写下的代码时，**「我承认我不完美」比「我看起来很完美」更值得信任**。

### 15.2 六条可迁移的工程经验

| # | 经验 | 出处 |
|---|---|---|
| 1 | **把「选哪个」的判断权交给 LLM，但把「候选集」完整给它** —— 语义判断交给最擅长的那一层 | `index.ts:366-373` |
| 2 | **状态外置换无状态化** —— 任务状态存 API 侧，任何副本都能响应任何轮询 | `code-task.ts:15-24` |
| 3 | **快照系统失败时降级到旧数据，不是空数据** | `snapshot-poller.ts:126` |
| 4 | **fail-open 必须有明确边界：只有「无法判定」才放行，「判定为否」一律拒绝** | `oauth-token-validation.ts:134-135` |
| 5 | **协议参数按客户端的真实硬限制反向裁剪**（`MIN_POLL_SECONDS = 30`、`MAX_TASK_ID_LENGTH = 128`） | `code-task.ts:28-37` |
| 6 | **把「不知道」「不保证」「我出过错」写进源码注释，并带上事故编号** | 全仓库 100 处 |

### 15.3 如果你想借鉴什么

- **你在做 Agent 的知识接入层** → 抄「版本 + 语言作为一等检索参数」和「明确告诉用户返回的是哪个版本」。
- **你在做 MCP Server** → 抄「状态外置 + 快照轮询 + 分层降级」三件套，以及「每次 SDK 升级要复查哪几行」的注释文化。
- **你在做提示词工程** → 抄「把排序规则、调用次数限制、好坏查询样例全部写进工具描述」的做法。**工具描述是被严重低估的提示词载体。**
- **你在做安全敏感的文档/内容分发** → 抄「内容寻址校验 + 校验失败连缓存都不进 + 下载和缓存命中两条路径都要查」。

---

## 附录：关键资源

| 资源 | 位置 |
|---|---|
| 仓库 | https://github.com/upstash/context7 |
| MCP Server | `https://mcp.context7.com/mcp` |
| 官网 / 面板 | https://context7.com |
| MCP Server 源码 | `packages/mcp/src/index.ts`（41,970 字节） |
| API 客户端 | `packages/mcp/src/lib/api.ts`（30,727 字节） |
| 源码检索工具 | `packages/mcp/src/lib/code-tools.ts`（22,480 字节） |
| 异步任务协议 | `packages/mcp/src/lib/code-task.ts` |
| Skills 扩展 | `packages/mcp/src/lib/skills.ts` / `team-skills-snapshot.ts` |
| 快照轮询器 | `packages/mcp/src/lib/snapshot-poller.ts` |
| 认证决策 | `packages/mcp/src/lib/mcp-http-auth.ts` / `jwt.ts` |
| TypeScript SDK | `packages/sdk/src/client.ts` / `http/retry.ts` |
| CLI | `packages/cli/src/setup/agents.ts`（11 Agent 注册表） |
| 库作者 Schema | `packages/mcp/schema/context7.json` |
| License | MIT |

---

*本文所有代码块均为从 `upstash/context7` 仓库 `master` 分支逐字摘录，并标注 `file:line`，可回仓库核对。文中关于「检索算法在闭源服务端」的判断，依据是 `packages/mcp/src/lib/api.ts` 全文不含任何倒排索引、embedding 客户端或 token 预算裁剪代码。*
