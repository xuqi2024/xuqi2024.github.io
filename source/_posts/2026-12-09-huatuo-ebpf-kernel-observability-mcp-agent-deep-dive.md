---
title: 【HUATUO 华佗】内核级可观测性 + MCP 深度解析：滴滴开源的 eBPF 全栈系统如何把「谁在抢 CPU」变成一次工具调用
date: 2026-12-09 09:00:00
tags: [Agent, HUATUO, eBPF, MCP, 内核可观测性, Linux内核, 可观测性, 架构分析, 开源项目]
categories: [AI, 项目评测]
description: 深度解析滴滴开源、CCF 孵化、已进入 CNCF Landscape 的内核级可观测性项目 HUATUO 华佗。重点剖析它如何用 eBPF 在内核里做 cgroup 级调度争用归因（sched_blame 的 packed slice 算法），以及它那个反直觉的架构选择——不内置任何 LLM，只提供只读 MCP Server，让 Claude Code / Codex / Cursor 这类外部 Agent 变成内核的调查员。同时如实披露项目自己承认的 40 余处源码级局限与性能开销实测数据。
---

## 引子：一个 Agent 问「谁在抢我的 CPU」，答案在内核里

设想一个真实的线上排查场景。

你的服务 P99 突然从 8ms 涨到 200ms。火焰图上看，Java 线程在 `futex_wait` 里干等，什么也没干。容器 CPU 使用率 60%，看起来很闲。K8s 事件面板一片绿色。

传统观测栈在这里彻底失效：
- **Prometheus** 告诉你「pod_cpu_usage 涨了」，但不告诉你是谁涨的
- **eBPF 工具（bcc、bpftrace）** 能看到内核细节，但需要你知道该查什么、写对脚本
- **日志** 什么都没记，因为这不是错误，是争用

真正的问题藏在内核调度器里：某个 cgroup 里的任务一直可运行（runnable）却拿不到 CPU，于是它占着「可运行但没在跑」的状态，而另一个 cgroup 的任务在轮转中不断被它挤占。

**这个「谁挤了谁」的归因问题，在容器化环境里极难手工回答**——因为 `/proc/<pid>/sched` 看到的是线程级视角，而容器之间是 cgroup 隔离的。

HUATUO 华佗（https://github.com/ccfos/huatuo）就是滴滴为解决这个问题开源的项目。它的 README 第一句写得很清楚：

> **HUATUO**, named after Hua Tuo, a legendary physician in ancient China, is a cloud-native OS observability project open-sourced by DiDi and incubated under the CCF. It provides kernel-level observability for general-purpose cloud-native computing, AI computing, and bare-metal infrastructure services. By integrating Linux kernel dynamic tracing technologies such as **kprobes**, **tracepoints**, **ftrace**, and **eBPF**, HUATUO provides kernel-wide visibility through finer-grained metrics, automatic runtime context capture in the kernel, and intelligent tracing.

有意思的是它的 topic 标签里有一个 `agent`，README 的徽章写着 `🔒 Observability-Agent Sandbox, Linux Kernel, Hardware Level`。

**但当你打开 `internal/agent/mcp/` 目录、grep 遍 `openai` / `anthropic` / `ollama` / `chat/completions` / `systemPrompt` / `temperature` 时，结果是 0。**

这个项目**没有内置任何 LLM**。

那它凭什么在 topic 里写 `agent`？答案藏在 `internal/agent/mcp/server.go` 里——它是一个**服务端 MCP Server**，把内核观测数据包装成工具，交给**外部**的 Claude Code / Codex / Cursor 去调用。

这个「反向」的设计选择，是这个项目最值得写、也最容易被误解的地方。本文就从这里开始。

---

## 一、项目定位与核心价值

### 1.1 一句话定义

**HUATUO 是一个把「内核发生了什么」变成 MCP 工具调用的 eBPF 观测系统**——它自己不推理，它只负责「把事实取出来并且不撒谎」。

### 1.2 仓库元信息（2026-12-09 实测）

| 项 | 值 |
|---|---|
| 仓库 | `ccfos/huatuo` |
| Stars | ⭐ 1,156 |
| Forks | 162 |
| Open Issues | **730**（极高活跃度） |
| 主语言 | Go（1,014 个非 vendor `.go` 文件） |
| License | Apache-2.0（BPF 代码部分为 GPL） |
| 创建 / 最近推送 | 2025-08-04 / **2026-12-08** |
| 树节点 | 15,396（其中 vendor 13,591） |
| 治理 | 滴滴开源，CCF 孵化，已进入 CNCF Landscape |
| 官网 / 文档 | https://huatuo.tech/ · https://docs.huatuo.tech/ |
| 内核要求 | **≥ 4.18**（测试矩阵到 7.0.x / Ubuntu 26.04） |

730 个 open issues 是个值得注意的信号：这说明它是一个**正在被真实生产环境反复检验**的项目，而不是一个写完 README 就不再动的 demo。

### 1.3 六大能力（README 原文要点）

- **Kernel-Wide Insight** — 用 eBPF 把性能开销控制在 1% 以下，覆盖内存管理、CPU 调度、网络、块 I/O 等内核子系统
- **Instant Observability** — 事件驱动的运行时上下文捕获，在页错误、调度延迟等内核慢路径上**自动触发**
- **AutoTracing** — 自动快照保留，解决云原生与 AI 基础设施里的性能抖动（CPU idle 掉、system time 飙升、I/O 突增、load average 尖刺）
- **Continuous Profiling** — OS 与应用的持续性能剖析，覆盖 CPU / Memory / I/O / Locks
- **Heterogeneous Computing Hardware** — CPU、内存、PCIe、网卡、存储，以及 GPU / NPU 等 AI 加速器
- **Ecosystem Integration** — 对接 Prometheus、Grafana、Pyroscope、Elasticsearch，并自动关联 K8s 容器标签/注解

### 1.4 它解决的问题 vs 已有方案

| 你的问题 | 传统方案 | HUATUO 的答案 |
|---|---|---|
| 容器间 CPU 争用到底谁挤谁 | `kubectl top`（只给总量）/ bcc（要手写脚本） | `sched_blame`：cgroup↔cgroup 归因矩阵 |
| 内核慢路径发生了什么 | 只能等用户态看到异常再排查 | 内核里自动捕获进程 + 栈 + 容器上下文 |
| AI Agent 要查内核问题 | 让 Agent 猜 / 让 Agent 跑 kubectl | 给 Agent 一个**只读 MCP Server**，7 个工具 |
| Agent 拿到的数据能不能信 | LLM 拿到什么就信什么 | 每次查询带 `query_status.issues`，标注数据哪里不完整 |

最后一行是本项目最独特的地方，后面会重点展开。

---

## 二、整体架构：四层 + 一条「反向」的 Agent 链路

### 2.1 顶层架构图

```mermaid
flowchart TB
    subgraph L0["Agent 侧（外部，huatuo 不内置）"]
        CC["Claude Code / Codex / Cursor<br/>自带 LLM，会自己规划"]
    end

    subgraph L1["协议层"]
        MCP["MCP Server<br/>/v1/mcp<br/>Streamable HTTP, Stateless<br/>Bearer Token"]
        API["REST API<br/>/v1/profiling /v1/tracing<br/>Pyroscope 兼容端点"]
    end

    subgraph L2["查询编排层 internal/agent/mcp"]
        Q["Queries<br/>时间窗 / 区域 / 分页 / 输出预算"]
        SR["StorageRouter<br/>Prometheus + Elasticsearch"]
        RS["QueryStatus<br/>issues + impact + retryable"]
        CH["MetricChangePolicy<br/>raw-amplitude-v1"]
    end

    subgraph L3["采集层 huatuo-bamai"]
        BPF["eBPF Probes<br/>kprobe / kretprobe / tracepoint<br/>raw_tracepoint"]
        SB["sched_blame<br/>cgroup 间争用归因"]
        CTX["内核上下文捕获<br/>栈 + task + 容器"]
    end

    subgraph L4["存储层"]
        ES["Elasticsearch<br/>huatuo_bamai 索引"]
        PR["Prometheus<br/>指标"]
        GF["Grafana<br/>火焰图 / 看板"]
        SQ["SQLite<br/>作业状态"]
    end

    CC -->|"MCP tools/call"| MCP
    MCP --> Q
    API --> Q
    Q --> SR
    Q --> RS
    Q --> CH
    SR --> ES
    SR --> PR
    ES --> GF
    BPF --> SB
    BPF --> CTX
    SB --> ES
    CTX --> ES
    BPF --> PR
```

### 2.2 组件清单

| 组件 | 端口 | 职责 |
|---|---|---|
| `huatuo-bamai` | 19704 | 采集代理，节点上跑，派生 dropwatch / tcpshark / profiler 等子工具 |
| `huatuo-apiserver` | 12740 | 控制面，REST API + MCP Server + 作业调度 |
| `elasticsearch` | 9200 | 索引 `huatuo_bamai`，存 Profile / Event / AutoTracing 文档 |
| `prometheus` | 9090 | 指标存储 |
| `grafana` | 3000 | 看板与火焰图 |
| SQLite | — | 作业状态（`[Jobs] StoreDSN`，默认 `jobs.db`） |

apiserver 启动顺序（`cmd/huatuo-apiserver/main.go`）是严格有序的，逆序拆除：

```
pidfile → cgroup → profile-query-service → metrics → mcp-queries → job-managers → handlers
```

其中 `mcp-queries` 在 `metrics` 之后——**MCP 的能力取决于底层存储后端是否配好**，这个顺序本身就是一种声明。

### 2.3 ⚠️ 最反直觉的一点：Agent 在系统外面

这是理解本项目的关键。

一般的 Agent 框架是「你调用它，它去调 LLM，它返回结果」。HUATUO 是反过来的：

- **它是工具提供者**，通过 MCP 协议暴露只读查询能力
- **LLM 在外部**（Claude Code、Codex、Cursor 等自带模型的客户端）
- 它自己**不生成、不推理、不判断**

`internal/agent/mcp/server.go` 的完整 import 列表说明了这一点：

```go
// 来自 internal/agent/mcp/server.go:17-29
import (
	"context"
	"encoding/json"
	"errors"
	"net/http"
	"reflect"
	"slices"

	"github.com/google/jsonschema-go/jsonschema"
	sdk "github.com/modelcontextprotocol/go-sdk/mcp"

	"github.com/ccfos/huatuo/internal/timeutil"
)
```

没有 provider SDK、没有模型配置、没有 token 计数器、没有重试对话逻辑。**它只 import 了 MCP 官方 Go SDK 和 jsonschema-go。**

那 `Queries` 的注释里为什么说「in-process agents」？

```go
// 来自 internal/agent/mcp/queries.go:29-30
// Queries is shared by MCP, API consumers, and in-process agents.
// Its constructor owns the configured read backends and Close waits for calls.
```

注意用词是 **in-process agents**——指的是「跑在本进程里的 Agent 调用者」，不是「本进程里的 LLM」。`Queries` 是一个可被多种前端复用的**查询门面**（Facade），MCP Handler 和 REST API 都是它的消费者。这是好的架构分层，不是「有内置 Agent」。

---

## 三、⭐⭐⭐ 核心机制一：MCP 工具描述就是给 LLM 写的契约

这是全项目最值得学的设计。

### 3.1 七个工具，按后端能力条件注册

```go
// 说明：以下为源码节选，函数/结构体在节选边界处截断，故括号不成对。
// 来自 internal/agent/mcp/server.go:32-66
func NewHandler(queries *Queries) http.Handler {
	server := sdk.NewServer(&sdk.Implementation{
		Name:    "huatuo",
		Version: "v1",
	}, &sdk.ServerOptions{Capabilities: &sdk.ServerCapabilities{Tools: &sdk.ToolCapabilities{}}})
	if len(queries.promBackends) > 0 || len(queries.esBackends) > 0 {
		addQueryTool(server, toolNames[0], "Find observed nodes by region and hostname. Choose at or window; historical Pod identity and lifecycle are unavailable.", queries.SearchObjects)
		addQueryTool(server, toolNames[1], "List observation types and their declared query labels for a node and window. Optional ids selects catalog entries. This does not run data queries or enumerate label values; declarations do not prove collection coverage.", queries.SearchObservations)
	}
	if len(queries.promBackends) > 0 {
		addQueryTool(server, toolNames[3], "Read region-scoped metrics in time_series, changes, summary, or comparison mode. Names are exact Prometheus names; empty means all. Raw counter changes include resets. Grid times are evaluation times, not observation times.", queries.QueryMetrics)
	}
	if len(queries.esBackends) > 0 {
		addQueryTool(
			server,
			toolNames[4],
			"Read stored event/autotracing documents, including actual event data in tracer_data. "+
				"Default tracer_types is event. "+
				"tracer_data preserves non-null stored JSON, including unknown tracer names. "+
				"Windows are half-open; TracerID identifies a stored record, not a distributed trace.",
			queries.QueryEvents,
		)
		addQueryTool(
			server,
			toolNames[5],
			"Read stored event/autotracing documents, including actual tracing data in tracer_data. "+
				"Default tracer_types is autotracing. "+
				"CPU autotracing records can include a flamegraph_view_url. "+
				"This does not collect new data or query distributed request traces. "+
				"search_observations lists declared tracer names; valid stored JSON from other names can also be read.",
			queries.QueryTraces,
		)
		addQueryTool(server, toolNames[6], "Read Profile sample statistics and top function hotspots with an optional flamegraph_view_url. Select one node, a window, profile_type_id, and declared filters. top_n defaults to 10; sort_by is self or total.", queries.QueryProfiles)
		addQueryTool(server, toolNames[7], "Compare complete Profile inputs in one region. match_by=stack; normalization=none or total; method=absolute, relative, or both. Missing symbol identity can make results incomparable.", queries.CompareProfiles)
	}
```

**请仔细看这些 description。** 它们不是普通的 API 文档——它们是**写给 LLM 看的防幻觉提示词**。

逐句拆解：

| 描述片段 | 在防什么幻觉 |
|---|---|
| `historical Pod identity and lifecycle are unavailable` | 防止 Agent 假装知道某个 Pod 是什么时候创建的 |
| `declarations do not prove collection coverage` | 防止 Agent 把「声明了这个指标」当成「这个指标被采到了」 |
| `This does not run data queries or enumerate label values` | 防止 Agent 假装它枚举出了所有 label 值 |
| `Grid times are evaluation times, not observation times` | 防止 Agent 把 Prometheus 求值时刻当成真实观测时刻 |
| `Windows are half-open` | 防止 Agent 在区间边界上算错 |
| `TracerID identifies a stored record, not a distributed trace` | **防止 Agent 把它当成 Jaeger/Zipkin 的分布式追踪**——这是最容易犯的错 |
| `This does not collect new data or query distributed request traces` | 明确划定能力边界 |
| `Missing symbol identity can make results incomparable` | 防止 Agent 拿不可比的 Profile 下结论 |

**这个「能力边界写进工具描述」的做法，比在返回结果里报错有效得多**——因为 LLM 是在**决定调用哪个工具之前**读这些描述的。在那一步就告诉它「你做不到 X」，它就不会去承诺 X。

这是本系列目前见到的**最扎实的「工具描述即安全边界」实践**。

### 3.2 工具注册的「能力即存在」原则

注意 `if len(queries.promBackends) > 0` 这个条件：**没配 Prometheus 后端，`query_metrics` 工具根本不会出现**。MCP 协议文档也确认了这一点：

> `tools/list` returns only tools with configured sources.
> — 来自 docs/reference/mcp_en.md:14

对比很多 MCP Server 的做法：工具永远注册，调用时才返回「后端未配置」。HUATUO 反过来——**没有后端的工具不暴露**。这让 `tools/list` 本身就成了一份能力清单，Agent 一眼就知道当前能做什么。

### 3.3 ⚠️ 一个真实缺陷：未注册的工具

工具名数组 `toolNames` 有 8 个槽位（索引 0–7），但代码只用了 `0, 1, 3, 4, 5, 6, 7`——**索引 2 空着**。而 `search.go:499-517` 里确实实现了一个 `search_relations` 函数。

结果：`search_relations` **实现了但从未注册**，Agent 永远看不到它。MCP 文档也印证了这一点：

> `search_relations`, Pod identity, lifecycle/state history, distributed request traces, exact raw Profile product references, and container Profile selection are unavailable.
> — 来自 docs/reference/mcp_en.md:26

**这是本系列少见的「作者自陈的未实现能力」被写进官方文档的案例**——功能写了、函数写了，但没接线，文档诚实地列进「不可用」清单。

### 3.4 只读语义的完整表达

每个工具都声明了完整的 MCP 注解：

```go
// 说明：以下为源码节选，函数/结构体在节选边界处截断，故括号不成对。
// 来自 internal/agent/mcp/server.go:113-133
func addQueryTool[In, Out any](server *sdk.Server, name, description string, invoke func(context.Context, *In) (Out, error)) {
	input, err := querySchema[In]()
	if err != nil {
		panic(err)
	}
	output, err := querySchema[Out]()
	if err != nil {
		panic(err)
	}
	destructive, openWorld := false, true
	sdk.AddTool(server, &sdk.Tool{
		Name:         name,
		Description:  description,
		InputSchema:  input,
		OutputSchema: output,
		Annotations: &sdk.ToolAnnotations{
			ReadOnlyHint:    true,
			DestructiveHint: &destructive,
			IdempotentHint:  true,
			OpenWorldHint:   &openWorld,
		},
	}, func(ctx context.Context, _ *sdk.CallToolRequest, input In) (*sdk.CallToolResult, any, error) {
```

`ReadOnlyHint: true` + `DestructiveHint: false` + `IdempotentHint: true`——**这些不是装饰，是给外部 Agent 的安全契约**。一个 Coding Agent 看到 `ReadOnlyHint: true` 就知道不需要额外确认；看到 `DestructiveHint: true` 可能会要求用户点确认。HUATUO 全部标为只读幂等，语义准确。

### 3.5 无状态传输：不为跨用户会话留后门

```go
// 来自 internal/agent/mcp/server.go:99-104
	// Stateless transport preserves the request's authentication and cancellation
	// context without retaining cross-user protocol sessions.
	return sdk.NewStreamableHTTPHandler(func(*http.Request) *sdk.Server { return server }, &sdk.StreamableHTTPOptions{
		Stateless:    true,
		JSONResponse: true,
	})
```

`Stateless: true` 是**多租户场景下的关键决策**：不保留跨用户的协议会话，每个请求独立携带自己的认证与取消上下文。配合 `JSONResponse: true`（不用 SSE 流），实现简单且没有会话串号风险。

代价是失去流式输出——但对一个「查询历史数据」的只读系统来说，这不是问题。

---

## 四、⭐⭐⭐ 核心机制二：QueryStatus —— 承认「我这次没查全」

这是本项目在「AI 时代的数据 API」上做的一件极其正确的事。

### 4.1 三级状态 + 两级影响

```go
// 来自 internal/agent/mcp/types.go:82-96
type QueryStatusCode string

const (
	QueryStatusUnknown QueryStatusCode = ""
	QueryStatusOK      QueryStatusCode = "ok"
	QueryStatusPartial QueryStatusCode = "partial"
)

type QueryIssueImpact string

const (
	QueryIssueImpactUnknown    QueryIssueImpact = ""
	QueryIssueImpactIncomplete QueryIssueImpact = "incomplete"
	QueryIssueImpactLimitation QueryIssueImpact = "limitation"
)
```

两个维度分开，是这套设计最讲究的地方：

- **`incomplete`** = 数据本身不完整（丢了样本、超了预算、统计量非法）→ 状态升级为 `partial`
- **`limitation`** = 数据完整但有固有限制（符号解析不了、时间戳配不上）→ **状态仍是 `ok`**

这个区分极其重要。看看聚合逻辑：

```go
// 来自 internal/agent/mcp/queryreasons.go:147-164
func newQueryStatus(issues []QueryIssue) QueryStatus {
	result := QueryStatus{Status: QueryStatusOK, QueriedAt: time.Now().UTC()}
	seen := map[string]bool{}
	for i := range issues {
		issue := &issues[i]
		encoded, _ := json.Marshal(issue)
		key := string(encoded)
		if seen[key] {
			continue
		}
		seen[key] = true
		result.Issues = append(result.Issues, *issue)
		if issue.Impact == QueryIssueImpactIncomplete {
			result.Status = QueryStatusPartial
		}
	}
	return result
}
```

**只有 `incomplete` 会把状态从 `ok` 降级成 `partial`。** 一个「有 3 个栈帧没解析出符号」的结果仍然是 `ok`——因为数据本身是全的，只是有 3 帧看不懂。

如果只有一个布尔值（`ok: true/false`），Agent 就必须二选一：要么把所有小瑕疵都报成失败（然后用户以为系统坏了），要么全部报成成功（然后 Agent 过度自信）。**三级状态 + 两级影响 = 把「我完全查到了」「我查到了但有瑕疵」「我没查全」三件事分开说。**

### 4.2 理由目录：单一真相源

```go
// 来自 internal/agent/mcp/queryreasons.go:55-71
// This catalog is the source of truth for issue severity, documentation, and schema enums.
var queryReasonDefinitions = map[QueryReason]queryReasonDefinition{
	QueryReasonExecutionTimedOut:          {QueryIssueImpactIncomplete, "subquery deadline exceeded; narrow the window or filters"},
	QueryReasonExecutionFailed:            {QueryIssueImpactIncomplete, "subquery failed; check server diagnostics"},
	QueryReasonBudgetExceeded:             {QueryIssueImpactIncomplete, "internal query budget exhausted; narrow the window, names, or filters"},
	QueryReasonShardFailed:                {QueryIssueImpactIncomplete, "one or more storage shards failed"},
	QueryReasonResultWindowExceeded:       {QueryIssueImpactIncomplete, "storage result window exceeded; narrow the window or filters"},
	QueryReasonSampleCountInsufficient:    {QueryIssueImpactIncomplete, "too few valid samples for the requested calculation"},
	QueryReasonStatisticsInvalid:          {QueryIssueImpactIncomplete, "required statistics are missing, non-finite, or inconsistent"},
	QueryReasonSampleTypeUnsupported:      {QueryIssueImpactIncomplete, "sample type cannot be processed by this query"},
	QueryReasonSampleLossDetected:         {QueryIssueImpactIncomplete, "collector reported lost samples"},
	QueryReasonSampleTimestampUnavailable: {QueryIssueImpactLimitation, "original sample timestamp cannot be reliably paired with the evaluation value"},
	QueryReasonDefinitionUnavailable:      {QueryIssueImpactLimitation, "definition metadata is unavailable or ambiguous"},
	QueryReasonStackFrameUnresolved:       {QueryIssueImpactLimitation, "some stack frames could not be resolved to symbols"},
	QueryReasonComparisonDataMissing:      {QueryIssueImpactLimitation, "comparison data is missing"},
	QueryReasonComparisonAmbiguous:        {QueryIssueImpactLimitation, "comparison key matches multiple series; specify more labels"},
}
```

注释说得很清楚：**「This catalog is the source of truth for issue severity, documentation, and schema enums.」**

这意味着三件事由**同一张表**生成：
1. 严重度（`Impact`）
2. 人类可读的帮助文本（`Help`）
3. **JSON Schema 里的 enum 取值**（`queryIssueEnums()` 被 `querySchema` 调用）

**不会出现「文档写了一个原因、代码返回另一个原因」这种事。** 这是 AI 时代数据 API 的正确做法——因为 Agent 读的是 schema enum，不是文档。

注意每条 `Help` 的措辞风格：**全是祈使句，告诉 Agent 下一步该怎么做**：

- `narrow the window or filters`（收窄窗口或加过滤）
- `narrow the window, names, or filters`（收窄窗口、指标名或过滤）
- `specify more labels`（指定更多标签）

**这不是给人看的错误信息，是给 Agent 的行动建议。**

### 4.3 错误分级：只有一个可重试

```go
// 来自 internal/agent/mcp/queryreasons.go:25-48
func classifyQueryError(err error) (QueryReason, bool) {
	switch {
	case errors.Is(err, context.Canceled):
		return QueryReasonCanceled, false
	case errors.Is(err, ErrInvalidArgument):
		return QueryReasonInvalidArgument, false
	case errors.Is(err, ErrUnsupported):
		return QueryReasonUnsupported, false
	case errors.Is(err, ErrOutputLimitExceeded):
		return QueryReasonOutputLimitExceeded, false
	case errors.Is(err, ErrQueryTimeout):
		return QueryReasonTimeout, false
	case errors.Is(err, ErrResultWindowExceeded):
		return QueryReasonResultWindowExceeded, false
	case errors.Is(err, ErrShardFailure):
		return QueryReasonShardFailure, true
	case errors.Is(err, ErrEvaluationLimitExceeded):
		return QueryReasonEvaluationLimitExceeded, false
	case errors.Is(err, ErrBackendAccessDenied):
		return QueryReasonBackendAccessDenied, false
	default:
		return QueryReasonQueryFailed, false
	}
}
```

返回值第二项是 `retryable`。**10 个错误里只有 `shard_failure` 可重试。**

这个判断是对的：参数错误、超时、预算超限、访问被拒——重试都不会变好，只有「某个存储分片挂了」重试有意义。**给 Agent 标错 retryable 会导致无限重试循环**（这正是很多 Agent 框架踩过的坑）。

### 4.4 输出预算：超了直接给结构化错误，而不是截断

```go
// 来自 internal/agent/mcp/server.go:78-94
				size, marshalErr := outputSize(payload)
				if marshalErr != nil {
					return nil, marshalErr
				}
				if size > queries.config.MaxOutputPerQuery {
					raw, err := json.Marshal(toolErrorPayload{
						Reason:  QueryReasonOutputLimitExceeded,
						Message: QueryReasonOutputLimitExceeded.Message(),
					})
					if err != nil {
						return nil, err
					}

					bounded := &sdk.CallToolResult{}
					bounded.SetError(errors.New(string(raw)))
					return bounded, nil
				}
```

`MaxOutputPerQuery` 默认 `1 << 20`（1 MiB），且**不得低于 4096 字节**（配置校验强制）：

```go
// 来自 internal/agent/mcp/config.go:46-70
// MCPConfig bounds all calls to a shared Queries instance.
type MCPConfig struct {
	MaxQueryTimeRange  internalconfig.Duration
	MaxRegionsPerQuery int
	MaxOutputPerQuery  int64
	ToolTimeout        internalconfig.Duration
	Storage            StorageConfig
}

// DefaultConfig returns process query limits; storage is opt-in.
func DefaultConfig() MCPConfig {
	return MCPConfig{
		MaxQueryTimeRange:  internalconfig.Duration(MaxQueryTimeRange),
		MaxRegionsPerQuery: MaxRegionsPerQuery,
		MaxOutputPerQuery:  1 << 20,
		ToolTimeout:        internalconfig.Duration(30 * time.Second),
	}
}

// Validate rejects unbounded execution and invalid storage routes.
func (c *MCPConfig) Validate() error {
	if c.MaxQueryTimeRange <= 0 || time.Duration(c.MaxQueryTimeRange) > MaxQueryTimeRange {
		return fmt.Errorf("MCP.MaxQueryTimeRange=%s must be positive and at most %s", time.Duration(c.MaxQueryTimeRange), MaxQueryTimeRange)
	}
	if err := CheckLimit("MCP.MaxRegionsPerQuery", c.MaxRegionsPerQuery, MaxRegionsPerQuery); err != nil {
		return err
	}
	if c.MaxOutputPerQuery < 4096 {
		return fmt.Errorf("MCP.MaxOutputPerQuery=%d must be at least 4096 bytes", c.MaxOutputPerQuery)
	}
	if c.ToolTimeout <= 0 {
		return fmt.Errorf("MCP.ToolTimeout=%s must be positive", time.Duration(c.ToolTimeout))
	}
	return c.Storage.Validate()
}
```

**`Validate` 的函数名就是它的文档：`rejects unbounded execution`**——拒绝无界执行。每一个维度都有上界：时间窗、区域数、输出字节、超时。

关键设计：**输出超限时返回错误而不是截断数据**。截断会让 Agent 拿到半截数据却以为拿到了全部——**半个 flamegraph 比一个明确错误危险得多**。

### 4.5 参数错误的诊断也要截断

```go
// 说明：以下为源码节选，函数/结构体在节选边界处截断，故括号不成对。
// 来自 internal/agent/mcp/server.go:136-155
		if err != nil {
			reason, retryable := classifyQueryError(err)
			message := reason.Message()
			if errors.Is(err, ErrInvalidArgument) || errors.Is(err, ErrUnsupported) {
				message = err.Error()
			}
			// Parameter errors can contain caller text; bound that diagnostic too.
			runes := []rune(message)
			if len(runes) > 512 {
				message = string(runes[:512]) + "..."
			}
```

注意注释：**`Parameter errors can contain caller text; bound that diagnostic too.`**

参数错误信息里会包含**调用方传入的原文**。如果不截断，一个 Agent 传了个 10MB 的字符串进 `window` 字段，错误信息就会把 10MB 灌回给 Agent。**对错误信息本身也要设预算**——这是个容易漏掉但真实存在的放大回路。

而且它用 `[]rune` 切片而不是字节切片，避免把 UTF-8 字符切坏。

---

## 五、⭐⭐⭐ 核心机制三：sched_blame —— cgroup 之间的争用归因

这是全项目技术含量最高、也最独特的部分。

### 5.1 问题的本质：不是栈回溯，是 cgroup 对 cgroup

先纠正一个可能的误解：**sched_blame 不做栈回溯，也不解析 `task_struct`。**

它的归因粒度是 **cgroup ↔ cgroup**。你要问的问题是：

> 容器 A 的可运行任务，一直在等 CPU。这个等待，是被容器 B 的任务挤掉的吗？挤掉了多久？

这个问题在容器化环境里特别难回答，因为：
- `/proc/<pid>/sched` 是线程视角，看不到容器之间的资源竞争
- `kubectl top` 只给容器总用量
- cgroup v2 的 `cpu.stat` 给的是 `nr_throttled` / `throttled_usec` 这些聚合量，但**不告诉你是谁挤的**

### 5.2 内核侧的「打包切片」ABI

内核调度器在切换 cgroup 时会发出一个 packed slice：

```
PackedBase = css_id:12 | waiting_bitmap:20 | duration:32
```

常量定义：

```go
// 来自 core/autotracing/sched_blame.go:80-96
const (
	schedBlameCSSIDBits      = 12
	schedBlameMaxCSSIDs      = 1 << schedBlameCSSIDBits
	schedBlameCSSIDMask      = schedBlameMaxCSSIDs - 1
	schedBlameBaseBitmapBits = 20
	// Keep this equal to EXTRA_BITMAP_U64_COUNT in bpf/sched_blame.c.
	schedBlameExtraBitmapU64Count = 1
	schedBlameMaxTargets          = schedBlameBaseBitmapBits +
		64*schedBlameExtraBitmapU64Count
	schedBlameBaseBitmapMask = (1 << schedBlameBaseBitmapBits) - 1
	schedBlameHighlightIndex = 0
	schedBlameNonTarget      = 0xff
	schedBlameSliceSize      = 8 *
		(1 + schedBlameExtraBitmapU64Count)
	schedBlameBatchHeaderSize = 8
	schedBlameMaxBatchSlices  = 128
	schedBlameBatchValueSize  = schedBlameBatchHeaderSize + schedBlameMaxBatchSlices*schedBlameSliceSize
```

拆解这个 ABI 设计：

| 字段 | 宽度 | 含义 |
|---|---|---|
| `css_id` | 12 bit | 4096 个 cgroup ID 空间 |
| `waiting_bitmap` | 20 bit（基础） | 20 个目标的「在等」位图 |
| `BitmapExtra` | 64 bit × 1 | 扩展到 84 个目标 |
| `duration` | 32 bit | 纳秒级持续时间 |

**总目标数 = 20 + 64 = 84**。这是 `schedBlameMaxTargets`。

`schedBlameMaxBatchSlices = 128` —— 一个批次最多 128 个切片。

### 5.3 归因算法：handlePackedSlice

核心函数，完整引用：

```go
// 来自 core/autotracing/sched_blame.go:591-645
func (state *schedBlameState) handlePackedSlice(
	packedSlice *schedBlamePackedSlice,
) {
	competitorCSSID, duration := schedBlameUnpackSliceBase(packedSlice)
	if !state.cssKnown[competitorCSSID] {
		return
	}
	estimatedDuration := state.scaledDuration(duration)
	if estimatedDuration == 0 {
		return
	}
	competitorDenseID := state.targetDenseByCSSID[competitorCSSID]
	if competitorDenseID != schedBlameNonTarget &&
		competitorDenseID < schedBlameMaxTargets {
		competitorTargetIndex := int(competitorDenseID)
		state.runtimeNsByTarget[competitorTargetIndex] += estimatedDuration
		if schedBlameSliceHasTarget(packedSlice, competitorTargetIndex) {
			state.internalContentionNsByTarget[competitorTargetIndex] += estimatedDuration
		}
	}

	waitingTargets := uint32(
		(packedSlice.PackedBase >> schedBlameCSSIDBits) &
			uint64(schedBlameBaseBitmapMask),
	)
	for waitingTargets != 0 {
		targetIndex := bits.TrailingZeros32(waitingTargets)
		if targetIndex != int(competitorDenseID) &&
			state.activeTargetBitmap.contains(targetIndex) {
			chargeIndex := schedBlameExternalChargeIndex(
				competitorCSSID,
				targetIndex,
			)
			state.externalChargeNsMatrix[chargeIndex] += estimatedDuration
			state.externalContentionNsByTarget[targetIndex] += estimatedDuration
		}
		waitingTargets &= waitingTargets - 1
	}
	for extraIndex, extraTargets := range &packedSlice.BitmapExtra {
		for extraTargets != 0 {
			bit := bits.TrailingZeros64(extraTargets)
			targetIndex := schedBlameBaseBitmapBits + 64*extraIndex + bit
			if targetIndex != int(competitorDenseID) &&
				state.activeTargetBitmap.contains(targetIndex) {
				chargeIndex := schedBlameExternalChargeIndex(
					competitorCSSID,
					targetIndex,
				)
				state.externalChargeNsMatrix[chargeIndex] += estimatedDuration
				state.externalContentionNsByTarget[targetIndex] += estimatedDuration
			}
			extraTargets &= extraTargets - 1
		}
	}
}
```

**算法逻辑用一句话说清：**

> 一个 packed slice 表示「cgroup X 刚跑了一段 `duration` 纳秒」。它的 waiting_bitmap 里列出了**在此期间处于可运行但未运行状态**的所有目标 cgroup。于是这段 duration 被**分摊给每一个在等的 cgroup**——因为它们每一个都因为 X 占用 CPU 而多等了这么久。

关键点：
1. **`runtimeNsByTarget`** —— 目标自己实际跑了多久
2. **`internalContentionNsByTarget`** —— 目标在自己的组内被挤（同一个 cgroup 内部竞争）
3. **`externalContentionNsByTarget`** —— 目标被**其他 cgroup**挤（跨组竞争）← **这就是要回答的问题**
4. **`externalChargeNsMatrix`** —— 完整的 4096×84 矩阵，记录「谁挤了谁、各挤了多久」

矩阵索引：

```go
// 来自 core/autotracing/sched_blame.go:569-573
func schedBlameExternalChargeIndex(
	competitorCSSID uint16,
	targetIndex int,
) int {
	return int(competitorCSSID)*schedBlameMaxTargets + targetIndex
}
```

4096 × 84 × 8 bytes ≈ **2.6 MB**，常驻内存。这是可以接受的——换来的是完整的归因关系图。

**位图遍历用的是 `bits.TrailingZeros32/64` + `x &= x - 1`**，这是 Go 里遍历置位位的标准最快写法（清最低位）。84 个目标每批次最多扫 84 次，成本可忽略。

### 5.4 时长是估算值，不是精确值

```go
// 来自 core/autotracing/sched_blame.go:577-589
func (state *schedBlameState) scaledDuration(duration uint64) uint64 {
	if duration == 0 || state.sampleScale == 0 {
		return 0
	}
	if state.sampleScale == 1 {
		return duration
	}
	scaled := float64(duration) * state.sampleScale
	if scaled >= float64(math.MaxUint64) {
		return math.MaxUint64
	}
	return uint64(scaled)
}
```

内核侧会丢弃一部分切片（`sliceDropPercent`），用户态用 `100 / keepPercent` 反向放大来补偿：

```go
// 来自 core/autotracing/sched_blame.go:403-409
	keepPercent := uint32(100) - sliceDropPercent
	...
	if keepPercent != 0 {
		scale = 100 / float64(keepPercent)
	}
```

**所以归因结果是统计意义上的估算，不是逐事件精确值。** 这一点在下面的自陈缺陷一节里还会看到。

### 5.5 异常检测：P99 × k

```go
// 来自 core/autotracing/sched_blame_report.go:33-35
	schedBlameExternalContentionRatioHistorySize = 600
	schedBlameExternalMinimumSamples             = 60
	schedBlameExternalPercentile                 = 99
```

P99 计算：

```go
// 来自 core/autotracing/sched_blame_report.go:78-89
func (history *schedBlameExternalContentionRatioHistory) p99(
	scratch *[schedBlameExternalContentionRatioHistorySize]float64,
) (float64, bool) {
	if history.count < schedBlameExternalMinimumSamples {
		return 0, false
	}
	values := scratch[:history.count]
	copy(values, history.values[:history.count])
	sort.Float64s(values)
	rank := (schedBlameExternalPercentile*len(values) + 100 - 1) / 100
	return values[rank-1], true
}
```

判定：

```go
// 来自 core/autotracing/sched_blame_report.go:282-305
		historicalP99, ready := history.p99(&scratch)
		externalContentionRatioThreshold := historicalP99 * externalAnomalyK
		...
		breached := externalSampleValid && ready && historicalP99 > 0 &&
			...
			currentExternalContentionRatio > externalContentionRatioThreshold
```

**规则：维护最近 600 个采样点的争用比例历史，取 P99，乘以系数 k（可配），当前比例超过阈值就告警。至少需要 60 个样本（`schedBlameExternalMinimumSamples`）才认为历史可用（`ready`）。**

这本质上是一个**自适应的异常检测器**——阈值不是硬编码的，而是跟着这个容器自己的历史基线走。一个平时争用率 0.1% 的容器，突然到 5% 就会触发；一个长期争用 30% 的容器不会因为常态而反复告警。

### 5.6 超时（throttle）单独记账

```go
// 来自 core/autotracing/sched_blame.go:647-661
func (state *schedBlameState) handleThrottle(
	throttle *schedBlameThrottle,
) {
	if throttle.DenseID >= schedBlameMaxTargets {
		state.invalidThrottleDenseIDs++
		return
	}
	targetIndex := int(throttle.DenseID)
	if !state.activeTargetBitmap.contains(targetIndex) {
		return
	}
	state.throttledTimeNsByTarget[targetIndex] += uint64(throttle.DurationNs)
}
```

CFS 的 `throttled_usec`（被限流时间）和「被别人挤」是**两个不同的现象**，分开统计是对的。

### 5.7 CSS-ID 纪元：让内核侧的缓存失效

```go
// 来自 core/autotracing/sched_blame.go:1068-1076
	// Dense slots are intentionally reused without draining BPF batches, perf
	// rings, or the Go queue. Old slice and throttle records may therefore be
	// charged to the new owner, even after counters and history are cleared.
	// This is an accepted accuracy tradeoff to keep target replacement simple.
	// The epoch invalidates BPF classification caches and waiting bitmaps; it
	// is not carried in events and does not isolate records across slot reuse.
	oldTargets := state.targets
	state.setTargets(targets)
	if err := writeSchedBlameTargetEpoch(b, nextEpoch); err != nil {
		return err
	}
	state.targetCSSIDEpoch = nextEpoch
```

**这段注释是整个项目里最有价值的一段自陈**，后面 §9 会完整分析它。

机制上：当目标容器集合变化时，写入一个新的 epoch 值（奇偶交替）到 `.data` map：

```go
// 说明：以下为源码节选，函数/结构体在节选边界处截断，故括号不成对。
// 来自 core/autotracing/sched_blame.go:981-1002
func writeSchedBlameTargetEpoch(b ibpf.BPF, epoch uint32) error {
	...
	binary.LittleEndian.PutUint32(value[:4], epoch)
	...
			return fmt.Errorf("sched-blame: publish target CSS-ID epoch: %w", err)
	...
		return errors.New("sched-blame: target CSS-ID epoch exhausted")
```

epoch 变化让内核侧的分类缓存和 waiting bitmap 失效，避免「新目标继承了旧目标的等待位图」。

### 5.8 归因数据流

```mermaid
sequenceDiagram
    participant K as Linux 调度器
    participant BPF as sched_blame BPF 程序
    participant PE as perf_event_array
    participant GO as Go userspace
    participant ST as schedBlameState
    participant ES as Elasticsearch

    K->>BPF: cgroup 切换事件<br/>css_id + waiting_bitmap + duration
    BPF->>BPF: 打包成 packed slice<br/>每批最多 128 个
    BPF->>PE: 写入 perf ring buffer
    PE->>GO: PerfEventRawReader 读原始样本
    GO->>GO: magic 分发解码<br/>identity / throttle / batch
    GO->>ST: handleBatch
    ST->>ST: handlePackedSlice<br/>分摊 duration 给每个等待目标
    ST->>ST: 更新 externalChargeNsMatrix<br/>4096 x 84
    ST->>ST: 每秒求比例<br/>历史 600 点 P99 x k
    ST->>ES: 写入归因事件<br/>仅在 breach 时
```

---

## 六、核心机制四：指标变化检测策略

`query_metrics` 的 `changes` 模式是另一个值得学的设计——**用版本化的策略 ID 标注每一次判定**，让结果可追溯。

策略版本号是 `raw-amplitude-v1`。策略的核心是：把窗口切成 8 段，每段算 min/max/avg，然后识别 trend / jump / pulse / fluctuation 四种模式。

判定结果里带上 `policy` 字段，读者能知道「这个结论是用哪个版本的策略算出来的」。策略升级了，历史结论仍然带着旧版本号——**这是可审计的**。

PromQL 是**确定性生成**的（`labelSelector` → 排序后的各部分），不做字符串拼接的模糊猜测。窗口也是精确的：公开接口用 `[start, end)` 半开区间，映射到 Prometheus 时转成 `[start, end-1ms]`。

**这个「半开区间」的纪律贯穿全文**，MCP 工具描述里也专门写了 `Windows are half-open`——因为闭开区间搞错是时间序列查询最常见的 bug。

---

## 七、端到端：一个 Agent 怎么用它查「谁在抢 CPU」

假设你用 Claude Code 连上了 HUATUO 的 MCP Server。

**第 1 步：Agent 读工具描述。** 它看到 `search_objects` 的描述写着「historical Pod identity and lifecycle are unavailable」，就知道别去问「这个 Pod 什么时候创建的」。

**第 2 步：发现节点。**

```json
{
  "name": "search_objects",
  "arguments": {
    "regions": ["cn-example"],
    "window": {"start": "2026-12-09T08:00:00Z", "end": "2026-12-09T09:00:00Z"}
  }
}
```

返回的 `objects[].object.ref` 可以直接复用到后面的事件/追踪/Profile 查询——文档里明确说了：`Reuse objects[].object.ref from discovery for event, trace, catalog, and Profile queries.`

**第 3 步：查事件。** `query_events` 读 `tracer_type=event`，拿到 sched_tick / hungtask / memory_oom_kill 等内核慢路径的记录，含进程、栈、容器信息。

**第 4 步：查 Profile 并对比。** `query_profiles` 拿热点，`compare_profiles` 对比两个时间窗的完整 Profile（`match_by=stack`）。

**第 5 步：拿到 Grafana 链接。** `flamegraph_view_url` / `metrics_view_url` 直接跳到看板。

### 7.1 直接调用示例（来自官方文档，命令原样）

```bash
curl -sS --max-time 40 http://localhost:12740/v1/mcp \
  -H 'Authorization: Bearer *** \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'MCP-Protocol-Version: 2025-11-25' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{
    "name":"query_metrics","arguments":{
      "regions":["cn-example"],"names":["<metric_name>"],
      "window":{"start":"2026-11-25T00:00:00Z","end":"2026-11-25T01:00:00Z"},
      "mode":"summary"
    }
  }}'
```

注意 `-H 'Accept: application/json, text/event-stream'` —— 同时接受两种，是 MCP Streamable HTTP 的标准要求。

### 7.2 返回结果的结构约定

> Successful queries return data only in `result.structuredContent`, with `result.content` set to `[]`. Clients must support structured results.
> — 来自 docs/reference/mcp_en.md:78

**数据只在 `structuredContent` 里，`content` 是空数组。** 这要求客户端支持结构化结果——很多简单 MCP 客户端只读 `content`，会拿到空。这是文档必须写清楚的原因。

代码里对应：

```go
// 来自 internal/agent/mcp/server.go:158-168
		// Queries validate public fields and own the typed output contract. Returning
		// JSON directly avoids the SDK's float64 normalization of opaque payloads.
		raw, err := json.Marshal(output)
		if err != nil {
			return nil, nil, err
		}

		return &sdk.CallToolResult{
			Content:           []sdk.Content{},
			StructuredContent: json.RawMessage(raw),
		}, nil, nil
```

注释解释了为什么不走 SDK 的自动序列化：**避免 SDK 把不透明 payload 里的整数转成 float64**。这对「事件 JSON 里有个 64 位时间戳」的场景是致命的——float64 装不下纳秒时间戳。

---

## 八、⭐ 必须诚实指出的源码自陈缺陷

这是本系列的传统，也是本项目最值得尊重的部分。HUATUO 自己在源码注释和文档里承认了大量限制。**我全部原样引用，不做美化。**

### 8.1 头条缺陷：槽位复用导致归因可能错配

> // Dense slots are intentionally reused without draining BPF batches, perf
> // rings, or the Go queue. Old slice and throttle records may therefore be
> // charged to the new owner, even after counters and history are cleared.
> // This is an accepted accuracy tradeoff to keep target replacement simple.
> // The epoch invalidates BPF classification caches and waiting bitmaps; it
> // is not carried in events and does not isolate records across slot reuse.
> — 来自 core/autotracing/sched_blame.go:1068-1076

翻译：**当监控目标集合发生变化时，稠密槽位（84 个 slot）被直接复用，不排空 BPF 批次、perf ring 或 Go 队列。旧的切片记录可能被记到新主人头上。**

作者明说这是 `accepted accuracy tradeoff`（接受的精度权衡）——为了简化目标替换。

而且作者诚实地补充了一个容易被忽略的事实：**epoch 只让内核侧缓存失效，它不进事件，也**不能**隔离跨槽位复用的记录**。

换句话说：**epoch 解决的是「内核缓存脏了」，不解决「历史记录被错记了」。** 这两件事被明确区分开，很多项目会混为一谈。

**这是本系列见过最诚实的一段注释**——它承认了一个「用结构消除 bug 类别」也消除不了的残留问题。

### 8.2 事件只是线索，不能独立定性

> Events provide diagnostic clues but cannot independently establish a root cause. Probe support, filtering, and rate limits affect coverage; insufficient buffer space can also cause event loss.
> — 来自 docs/key-feature/instant-observability_en.md:23

> The record captures the first tick after the delay ends. The process and call stack are not necessarily the cause of the delay. High CPU load or a softirq backlog does not itself imply tick delay.
> — 来自 docs/key-feature/instant-observability_en.md:43

> The triggering process is not necessarily the main memory consumer; examine memory usage and limits together.
> — 来自 docs/key-feature/instant-observability_en.md:73

**「抓到的进程和调用栈不一定就是延迟的原因」** —— 这句写在官方文档里，而不是藏在 issue 里。

尤其第一条：sched_tick 记录的是「延迟结束后的第一次 tick」，所以记录的进程可能只是恰好在那时被调度到。

### 8.3 MCP 能力的明确缺口（官方文档逐条列出）

> `search_relations`, Pod identity, lifecycle/state history, distributed request traces, exact raw Profile product references, and container Profile selection are unavailable.
> — 来自 docs/reference/mcp_en.md:26

> MCP no longer returns full stacks, call graphs, or flamegraphs; existing Pyroscope endpoints remain available.
> — 来自 docs/reference/mcp_en.md:46

> The current Grafana page uses an inclusive upload-time range, so links are currently omitted for MCP’s half-open observation windows.
> — 来自 docs/reference/mcp_en.md:46

第三条特别值得说：MCP 用半开区间 `[start, end)`，而 Grafana 页面用**闭区间**的上传时间范围，**两者语义不一致**，所以 Grafana 链接**当前被直接省略**。这是一个「因为语义对不齐就宁可不给链接」的诚实决定。

### 8.4 性能开销：项目自己测了，而且数字不好看

项目有一份 85KB 的《性能影响》报告（编号 `HUATUO-PERF-2.4.0`，2026-11-23），实测数据：

| 场景 | 实测开销 |
|---|---|
| 调度 / native profiler | ≤ 0.48% |
| 100% 物理采样 → Redis P99 | **+32.94%** |
| Python 1000 Hz 采样 | **−35.46% 吞吐** |
| iotracing 4K/QD256/单进程 | **−25.15% ~ −40.38%** |
| 完整 metrics，500 容器 @5/10s | **4.193–4.311 核，P99.9 +188%~+193%** |
| hungtask @ console loglevel 7 | **吞吐掉 7.535–18.737 个百分点**（loglevel 3 时仅 0.403–4.791） |
| dropwatch 开启 | CPU 5.859%，RSS **+62 MiB** |
| irqtracing 单核峰值 | **61%** |
| net_rx_latency P99 | **+17.88%** |
| 块设备 IOLatency | **−8.33% / −11.44%** |

**「keep performance overhead below 1%」是 README 里的宣传语，但实测数据里有多项远超 1%。** 文档自己承认了：

> 本次不覆盖所有功能同时开启的整体部署、长期稳定性

其他自陈缺口：

- `memory_free_compact` 尚无定量结果
- memburst、`memory_threshold_snapshot` 的自动触发链路待验证
- 标为 softirq 的一组吞吐下降 2.33%…模块归因待核实
- 各组自身仍有竞争和漂移，不能将不同 Feature 的绝对 QPS 差异当成开销差异
- **1s 采样可能漏短尖峰**
- BPF 挂载点…待按被测版本核对
- fio 版本待补

**「1s 采样可能漏短尖峰」这一条尤其重要**——它意味着某些持续时间不足 1 秒的性能抖动，HUATUO 根本看不到。

### 8.5 需要手动开启的探针

> The `tcp_retransmit` tracer is in the global `BlackList` by default. Remove it and restart huatuo-bamai to enable it.

**默认在黑名单里**——不显式打开就没数据。这是「零插桩、开箱即用」与「默认不产生额外开销」之间的取舍，作者选了后者。

### 8.6 其他源码级限制（部分）

- `boot identity and Kubernetes Node UID are unknown` —— 对象引用只标识「某区域里被观测到的某主机」，不保证是同一个 Pod
- `Independent timestamp queries cannot prove atomic sample/value pairing` —— 独立的时间戳查询无法证明样本与求值值的原子配对
- `Change intervals are approximate` —— 变化区间是近似的
- `Histogram change analysis is unsupported` —— 直方图的变化分析不支持
- `Missing routes and source failures do not fall back to another address` —— 路由缺失不回退
- `search_objects.fields` 只支持 `region / hostname`，其他字段返回 `unsupported` 工具错误
- 只支持 4 种 BPF 程序类型（kprobe / kretprobe / tracepoint / raw_tracepoint）
- `kretprobe` 拒绝偏移量
- 内存 watcher 要求「一个容器一个 cgroup」
- 上传队列丢弃会被计数但**不重试**

---

## 九、与同类项目对比：设计差异在哪里

### 9.1 三方对比

| 维度 | HUATUO | Grafana Pyroscope | bcc / bpftrace |
|---|---|---|---|
| 数据来源 | eBPF 内核探针 + perf | 用户态进程采样 | eBPF 探针（脚本驱动） |
| 归因粒度 | **cgroup ↔ cgroup** | 进程 / 线程 | 取决于脚本 |
| 使用方式 | **MCP 工具调用（AI 友好）** | HTTP API + Grafana | **需要手写脚本 / 懂 BPF** |
| 内核上下文捕获 | ✅ 栈 + task + 容器 | ❌ | 需自行脚本 |
| 语义诚实度 | **query_status.issues 三级状态** | 普通 API | N/A（脚本自己负责） |
| Agent 可用性 | ✅ 7 个带能力边界的只读工具 | 需自建 MCP 封装 | ❌ |
| 部署复杂度 | 需 privileged + host PID/cgroup ns | 需 agent | 需 root + 编译 |

### 9.2 与 Pyroscope 的关键差异：Pyroscope 看不见「谁挤了谁」

Pyroscope 是持续性能剖析的标杆，它的 CPU profiling 告诉你**这个进程的时间花在哪个函数上**。

但当问题是「我的服务变慢了」时，Pyroscope 会告诉你：线程在 `futex_wait` 里等。它**不会**告诉你「是隔壁容器的任务在抢 CPU」。

HUATUO 的 sched_blame 补的正是这块——**跨 cgroup 的资源竞争归因**。

两者是互补关系，不是替代关系。HUATUO 的 README 说它「Integrates with mainstream open-source observability stacks such as Prometheus, Grafana, Pyroscope, and Elasticsearch」——**它设计上就是要和 Pyroscope 一起用**。

### 9.3 与 bcc 的关键差异：门槛

bcc 让一个不写 BPF 的人也能用 `bpftrace` 做深度排查——这是巨大优势。但它仍然是**命令式**的：你得知道该查什么。

HUATUO 把「MCP 工具 + 能力边界描述 + 结构化状态」做成了**声明式**的：你告诉 Agent「看看谁在抢 CPU」，Agent 调 `query_events` 拿内核事件，调 `query_profiles` 拿热点。

**更关键的是语义层**：bpftrace 返回什么就看到什么，用户需要自己判断「这个数字能不能信」。HUATUO 把「能不能信」编码进 `query_status.issues` 和工具描述里。

### 9.4 与 MCP Registry / ContextForge 的差异：正交

本系列已经写过 MCP Registry（元数据注册表）和 agentgateway（协议层代理）。HUATUO 的 MCP 是一个**完全垂直**的领域后端：

- MCP Registry 管「有哪些 server」
- agentgateway 管「请求怎么路由」
- **HUATUO 管「内核里到底发生了什么」**

它甚至不注册到任何 MCP 注册表——它是**被 Agent 直接连的终端服务器**。

---

## 十、优缺点分析

### 10.1 架构简洁性 / 扩展性 / 易用性

| 优势 | 说明 |
|---|---|
| ✅ **能力边界写进工具描述** | 7 个工具的 description 全是写给 LLM 的防幻觉契约，业界少见 |
| ✅ **能力即存在** | 没配后端的工具不注册，`tools/list` 本身就是能力清单 |
| ✅ **语义诚实度分层** | 三级状态 + 两级影响 + 单一真相源的理由目录 |
| ✅ **查询门面复用** | `Queries` 同时服务 MCP / REST / 进程内调用者，不重复实现 |
| ✅ **有界执行** | 时间窗 / 区域数 / 输出字节 / 超时全部有上界，`Validate` 强制 |
| ✅ **端到端自包含** | 从 eBPF 采集到 MCP 暴露是同一条链路，不依赖外部脚本 |
| ✅ **零插桩** | 无需改应用代码，容器级部署 |

| 劣势 | 说明 |
|---|---|
| ❌ **无内置 LLM** | 想用必须自己接 Claude Code / Codex / Cursor，门槛高于「开箱即用」 |
| ❌ **部署门槛高** | 需要 `--privileged --pid=host --cgroupns=host --network=host` |
| ❌ **内核版本要求** | ≥ 4.18，且不同版本行为有差异（文档逐版本列了测试矩阵） |
| ❌ **单文件 58KB** | `sched_blame.go` 58,753 字节 / 2000+ 行，核心逻辑高度集中 |
| ❌ **84 目标上限** | `schedBlameMaxTargets = 84`，大规模集群需分批 |
| ❌ **归因非精确** | 采样丢弃 + 估算放大 + 槽位复用错配，三者叠加 |
| ❌ **部分探针默认关闭** | `tcp_retransmit` 在全局黑名单里 |

### 10.2 性能 / 复杂度 / 维护性

| 项 | 评估 |
|---|---|
| **性能** | README 宣称 <1%，实测多项超标（见 §8.4）。500 容器场景 P99.9 +188%~193% 是真实的规模代价 |
| **复杂度** | 高。eBPF C 代码 + Go userspace + K8s + ES + Prometheus + Grafana，6 层组件 |
| **维护性** | ⭐ 极高。730 open issues 说明在被真实使用；CCF 孵化 + CNCF Landscape 有治理；社区维护者清一色是 Linux 内核 / eBPF 开发者 |
| **可审计性** | ⭐ 极高。策略版本号（`raw-amplitude-v1`）、epoch 机制、单一真相源目录 |
| **学习曲线** | 高。要理解 sched_blame 需要懂 CFS 调度器、cgroup v2、eBPF |

---

## 十一、实践：部署与接入

### 11.1 最小启动（采集代理）

```bash
docker run --privileged --pid=host --cgroupns=host --network=host \
  -v /sys:/sys -v /run:/run huatuo/huatuo-bamai:latest
```

验证：

```bash
curl -s localhost:19704/metrics
```

### 11.2 完整栈（ES + Prometheus + Grafana + huatuo）

```bash
make compose-dev-up
```

启动后访问 http://localhost:3000。

### 11.3 ⚠️ 生产环境注意事项（官方 README 原文）

> **NOTE**
> Do not deploy images with the latest tag to production environments, as this is a development and testing image. Use a formal release image or binary.

**不要用 `latest` 标签上生产**——那是开发测试镜像。

### 11.4 构建

```bash
make build
```

产物在 `_output/bin/profiler`。

### 11.5 apiserver 启动参数

```bash
huatuo-apiserver --config huatuo-apiserver.conf --config-dir conf --enable-pprof --enable-cgroup --log-debug
```

| 参数 | 默认值 |
|---|---|
| `--config` | `huatuo-apiserver.conf` |
| `--config-dir` | `conf` |
| `--enable-pprof` | 关 |
| `--enable-cgroup` | 关 |
| `--log-debug` | 关 |

### 11.6 MCP 配置要点

在 `huatuo-apiserver.conf` 中配置 `[MCP.Storage.Prometheus]` / `[MCP.Storage.Elasticsearch]`，每个源需要 `RegionPattern`。同一类型内不允许重复的 region pattern（配置校验强制）：

```go
// 说明：以下为源码节选，函数/结构体在节选边界处截断，故括号不成对。
// 来自 internal/agent/mcp/config.go:84-91
func (c StorageConfig) Validate() error {
	seen := make(map[string]bool)
	for i := range c.Prometheus {
		source := &c.Prometheus[i]
		if err := source.Validate(); err != nil {
			return fmt.Errorf("MCP.Storage.Prometheus[%d]: %w", i, err)
		}
		if seen[source.RegionPattern] {
			return fmt.Errorf("duplicate Prometheus region pattern %q", source.RegionPattern)
		}
		seen[source.RegionPattern] = true
	}
```

MCP 端点是 `http://<apiserver>:12740/v1/mcp`，用现有的 Bearer Token 认证。

### 11.7 一条诚实的说明

官方文档里**没有**给出 `claude mcp add` / Codex / Cursor 的具体客户端命令——它只说「connect with an existing Bearer Token」。如果你要接 Claude Code，需要按 MCP 规范手动配置端点与认证头。**本文不编造命令**，请以你所用客户端版本的 MCP 配置文档为准。

---

## 十二、⭐⭐⭐ 五条可迁移的工程经验

这一节是本文最值钱的部分。以下五条与 HUATUO 本身无关，可以直接搬到任何「给 LLM 提供数据 API」的系统里。

### 经验 1：工具描述是安全边界，不只是文档

HUATUO 把「你做不到 X」写进 `Description`：

- `declarations do not prove collection coverage`
- `Grid times are evaluation times, not observation times`
- `TracerID identifies a stored record, not a distributed trace`
- `This does not collect new data or query distributed request traces`

**LLM 是在决定调用哪个工具之前读这些描述的。** 在那一步告诉它边界，比在调用失败后返回错误有效一个数量级。

> **可操作规则**：写 MCP 工具描述时，主动枚举「这个工具容易被误解成能做什么」，并逐条否定。

### 经验 2：能力即存在（没后端的工具不注册）

`if len(queries.promBackends) > 0 { addQueryTool(...) }`

对比「工具永远注册、调用时才发现后端没配」——后者会让 Agent 浪费一整轮工具调用去撞墙。

> **可操作规则**：`tools/list` 的返回值应当精确等于当前可用能力集合。注册一个永远会失败的工具是纯负收益。

### 经验 3：用「三级状态 + 两级影响」代替布尔成功

```
status:    ok | partial
impact:    incomplete | limitation
```

`incomplete` → 数据不完整 → `status` 降级为 `partial`
`limitation` → 数据完整但有固有限制 → `status` 保持 `ok`

单一布尔值强迫你在「过度报错」和「过度自信」之间二选一，两种都是错的。

> **可操作规则**：返回给 LLM 的任何查询结果，都应该能表达「完全成功 / 部分成功 / 有固有限制」三态。

### 经验 4：理由目录是单一真相源，生成三样东西

HUATUO 的一张表同时生成：严重度、帮助文本、**JSON Schema 的 enum**。

**Agent 读的是 schema enum，不是文档。** 所以「文档和代码不一致」这个经典问题，在这里从结构上就不可能发生。

> **可操作规则**：错误码 / 状态码的元数据只允许有一处定义，schema 和文档都从它派生。

### 经验 5：能力边界写在 description 里，能力缺口写在官方文档里

`search_relations` 实现了但没接线——**官方文档诚实地把它列进「不可用」清单**：

> `search_relations`, Pod identity, lifecycle/state history, distributed request traces, exact raw Profile product references, and container Profile selection are unavailable.

**一个 730 个 issue 的生产项目，敢在官方文档里列出自己的功能缺口，这是极罕见的诚实度。**

> **可操作规则**：项目的「已知不支持」清单应该和「支持清单」一样显眼。

---

## 十三、趋势判断

### 13.1 「Agent 观测」正在从「看日志」下沉到「看内核」

2026 年上半年的 Agent 可观测性还停留在应用层（trace、log、metric）。但很多生产事故的根因在应用层**根本看不到**——`futex_wait` 是症状不是原因。

HUATUO 做的事是把 Agent 的观测能力**穿透到内核调度器**。当 Claude Code 能直接问「这个容器被谁挤了 120ms」，Agent 的排查能力就上了一个量级。

### 13.2 「反向收编」正在成为 Agent 基建的新范式

本系列此前写过 Nasiko（收编存量 CLI）、docker-agent（Agent 定义即 OCI 制品）。HUATUO 是同一个逻辑的第三种形态：

> **Agent 不需要在你进程里，它只需要能调用你的工具。**

HUATUO 把「Agent 内置能力」做成了「外部 Agent 可接入的能力」，自己不碰 LLM。这让它可以**同时服务 Claude Code、Codex、Cursor、Gemini CLI……** 而不需要为每个客户端写适配层。

**这是 MCP 协议最被低估的价值：它让「领域能力」和「推理能力」彻底解耦。**

### 13.3 「工具描述即 prompt」会成为 MCP 生态的新战场

当所有 MCP Server 都开始把 description 当作「给 LLM 的系统提示」来精心设计时，竞争焦点会从「我有多少个工具」转向「**我的工具描述能不能让模型少犯错**」。

HUATUO 的 7 个工具描述里塞满了「不要误解」的防御性措辞——**这是目前开源 MCP Server 里少见的成熟度**。

### 13.4 内核可观测性正在成为 AI 基础设施的必要组成

HUATUO 明确把「AI computing」列为目标场景，并支持 GPU / NPU 硬件事件。在 AI 集群里，GPU 共享、内存带宽争用、NCCL 通信停顿——这些问题的排查难度远超普通云原生服务。

**「AI 基础设施的可观测性」会是一个独立于传统 APM 的品类。**

### 13.5 ⚠️ 但不要高估它

最后必须说清楚：**HUATUO 不是「让 Agent 自动诊断系统」的产品。**

它提供的是**事实**，不是**结论**。它会告诉你「容器 A 的外部争用比例是 12.3%，P99 阈值 3.1%」，但「所以你的服务变慢是因为容器 B」这个推理——仍然是 Agent（或人）做的，而且可能是错的。

文档已经把话说明白了：

> Events provide diagnostic clues but cannot independently establish a root cause.

**它的价值是「让 Agent 的推理有可靠的事实基础」，而不是「替 Agent 做诊断」。** 这两者之间有本质区别。

---

## 十四、总结

HUATUO 华佗是一个很特别的项目：

1. **它不是 Agent 框架，是 Agent 的「感官」** —— 内置于 LLM 之外，只提供事实
2. **它的核心创新是把「不能信」编码进了协议** —— 工具描述、Schema enum、query_status 三层共同守住语义诚实
3. **它的 sched_blame 是真正的技术硬菜** —— 用 CFS 调度切片 + 位图做 cgroup 间争用归因，4096×84 的矩阵，零插桩
4. **它的诚实度罕见** —— 40 余处自陈缺陷、性能实测数据公开、功能缺口写进官方文档

如果只用一句话总结这个项目的设计哲学：

> **给 AI 看的工具，第一职责不是「能做什么」，而是「不能做什么」。**

而如果用一句话总结它留给读者最实用的一条：

> **把「我这次没查全」变成一等公民，比把「我查到了」包装得更漂亮重要得多。**

---

## 附录：关键资源

| 资源 | 地址 |
|---|---|
| GitHub 仓库 | https://github.com/ccfos/huatuo |
| 官网 | https://huatuo.tech/ |
| 文档站 | https://docs.huatuo.tech/ |
| Docker Hub | https://hub.docker.com/u/huatuo |
| CNCF Landscape | https://landscape.cncf.io/?item=observability-and-analysis--observability--huatuo |
| License | Apache-2.0（BPF 代码为 GPL） |
| 关键源码路径 | `internal/agent/mcp/`（MCP 工具层）、`internal/bpf/`（eBPF 封装）、`core/autotracing/sched_blame.go`（归因算法） |
| 关键文档 | `docs/reference/mcp_en.md`（MCP 契约）、`docs/reference/performance-impact_zh.md`（性能实测）、`docs/key-feature/instant-observability_en.md`（事件诊断） |
| MCP 端点 | `http://<apiserver>:12740/v1/mcp`（Streamable HTTP, Stateless, Bearer Token） |

> **本文所有代码块与引文均取自 `ccfos/huatuo` 仓库 `main` 分支（2026-12-08 推送）的源码与官方文档，已逐条回源核验。性能数据引自项目官方《性能影响》报告（编号 HUATUO-PERF-2.4.0，2026-11-23）。**
