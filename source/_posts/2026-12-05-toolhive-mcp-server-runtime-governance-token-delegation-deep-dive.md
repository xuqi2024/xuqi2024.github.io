---
title: 【ToolHive】核心架构与设计原理深度解析：把 MCP Server 变成受管运行时，以及 162 处源码自陈缺陷
date: 2026-12-05 09:00:00
tags: [Agent, ToolHive, MCP, 架构分析, 安全, Kubernetes, 令牌委派, 供应链]
categories: [AI, 项目评测]
description: 深度剖析 stacklok/toolhive（⭐2,369 / Apache-2.0 / Go）—— 一个把 MCP Server 当作受管工作负载来运行的平台级项目。本文逐行读它的 22 份架构文档与核心源码，讲清 vMCP 虚拟 MCP 服务器、Legacy/Modern 双协议边缘、Cedar 逐请求授权、RFC 8693 令牌委派与 confused-deputy 防御、Kubernetes Operator 的 13 个 CRD，以及它自己写下的 162 处已知限制。
---

## 引子：MCP 生态缺的那一层

先说一个几乎所有 MCP 相关文章都会绕开的事实。

过去两年，围绕 MCP（Model Context Protocol）这个协议，业界产出最多的三类东西是：

1. **MCP Client / IDE 插件** —— 让 Claude Code、Cursor 能连上工具；
2. **MCP Server** —— 各种官方、社区、企业自己写的工具服务器；
3. **MCP Gateway / Registry** —— 把 N 个 Server 聚合到 1 个端点，或者托管它们的元数据。

这三类东西有一个共同的隐含前提：**MCP Server 是别人的事**。你负责把协议调通，服务器本身怎么跑、跑在什么身份下、拿着谁的凭据、访问谁的资源、留下了什么审计日志——都不在你的关注范围内。

但 2026 年下半年，企业开始把 MCP 当成**生产基础设施**来管了。这时候冒出来一串完全不同的需求：

- 开发者随手 `npx` 一个包，这个包现在以什么身份访问我们的 GitHub 企业账号？
- 这个 MCP Server 半夜访问了一个不该访问的 URL，**谁批准的**？
- 一个 Coding Agent 通过令牌交换拿到了用户的 GitHub token，然后转头拿它去调了另一个后端——**这算谁的权限**？
- 我们的安全团队要求「MCP 只能出现在集群里，不能出现在每个工程师的笔记本上」，K8s Operator 怎么写？

这些问题的答案不来自协议层，来自**运行时层**。而这一层，到目前为止几乎没有一个开源项目做得完整。

ToolHive（`stacklok/toolhive`）就是其中一个。它的自我定位是：

> The open source MCP platform trusted by developers and enterprises

> ToolHive runs every MCP server in an isolated container, enforces identity and access policy per request when configured with an authentication source, and gives platform teams the observability they need to put MCP in production.
>
> —— 来自 `README.md`

三个关键词：**isolated container**（隔离容器）、**per request**（逐请求）、**observability**（可观测）。

本文基于该仓库 **3,923 个文件节点、390 个缓存源文件（4.6MB）、22 份架构文档**（单份 vMCP 文档 155KB / 2,360 行，令牌交换文档 244KB / 3,815 行）的实际阅读，以及从源码注释与文档中提取出的 **162 处项目自陈的已知限制**。

---

## 一、项目定位：它到底管什么，不管什么

### 1.1 仓库快照

| 项 | 值 |
|---|---|
| 仓库 | `stacklok/toolhive` |
| Star | 2,369 |
| Fork | 351 |
| Open Issues | 368 |
| 语言 | Go（3,923 tree 节点，`pkg/` 下 2,410 个文件） |
| License | Apache-2.0 |
| 创建 | 2025-03-12 |
| 最近推送 | 2026-12-04 |
| 默认分支 | `main` |
| 所属 | Stacklok（商业公司，开源版 + Enterprise 双轨） |

**代码分布**（按二级目录统计 Go 文件数）：

```
pkg/vmcp            512    ← 虚拟 MCP 服务器（Virtual MCP）
pkg/authserver      373    ← 内嵌 OAuth2/OIDC 授权服务器
cmd/thv-operator    363    ← Kubernetes Operator
pkg/transport       128    ← 传输层（stdio / streamable / http-sse）
pkg/auth            118    ← 身份、令牌委派、动态客户端注册
pkg/skills          113    ← Skills 系统
pkg/authz            64    ← Cedar 授权引擎 + 响应过滤
pkg/container        59    ← 容器运行时抽象
pkg/registry         50    ← 注册表客户端
pkg/runner           35    ← 进程生命周期
pkg/secrets          35    ← 密钥管理
pkg/ratelimit        14    ← 限流
```

这个分布本身就说明了一切：**它的一半代码是授权服务器，不是 MCP 客户端**。这在整个 MCP 生态里相当罕见。

### 1.2 四个组件，三层分工

ToolHive 的架构文档把整个系统拆成四块：

| 组件 | 职责 |
|---|---|
| **Registry Server** | 策展可信 MCP Server 目录（独立仓库 `stacklok/toolhive-registry-server`） |
| **Runtime** | 把 MCP Server 部署成隔离工作负载（本地 Docker/Podman 或 K8s） |
| **Gateway** | 统一入口，处理入站认证、出站令牌交换、逐请求授权、审计 |
| **Interfaces** | ToolHive UI（桌面，独立仓库）/ `thv` CLI |

官方工作流描述是：

> 1. **Admins** curate and organize MCP servers in the **Registry**, configuring access and policies.
> 2. **Users** discover, configure, and run MCP servers through **ToolHive UI** or the **CLI**, and ToolHive orchestrates deployment and access.
> 3. **Runtime** securely deploys and manages MCP servers across local and cloud environments, integrating seamlessly with existing SDLC workflows, exporting analytics, and enforcing fine-grained access control.
> 4. **Gateway** handles all inbound traffic, secures context and credentials, optimizes tool selection, and applies organizational policies.
>
> —— 来自 `README.md`「How it works together」

### 1.3 它明确不做什么

这是本系列最看重的部分。ToolHive 的文档有个罕见的习惯：**明确写出自己不做什么**。

比如 vMCP 库文档里有一节标题就叫：

> ### What ToolHive Does Not Provide for Embedders — Goroutine leak protection in Experimental/Internal packages — test your shutdown paths. Guarantees about the behaviour of K8s-internal packages (`k8s`, `workloads`, `conversion`) outside a Kubernetes environment.
>
> —— `docs/arch/vmcp-library.md` L494-497

Operator 文档里则写：

> The operator is intentionally thin: it materialises a Deployment, Service, ServiceAccount, RBAC, and a config ConfigMap. All registry-source logic (Git cloning, file watching, database access, refresh scheduling) lives in the registry-api server and is driven entirely by the `configYAML` the user supplies.
>
> —— `docs/arch/09-operator-architecture.md` L721

翻译成中文：**Operator 不做注册表同步**。它只负责「把 YAML 变成 Deployment」，注册表拉取、文件监听、刷新调度全在另一个服务里。

还有：

> The operator does not poll, schedule, or trigger registry syncs.
>
> —— `docs/arch/09-operator-architecture.md` L748

这种「我不做什么」的写法，让你在评估这个项目时能非常精确地知道边界在哪。这在开源项目里并不常见。

---

## 二、整体架构：三层平面

### 2.1 顶层架构图

```mermaid
flowchart TB
    subgraph ClientPlane["接入平面"]
        Claude["Claude Code / Cursor"]
        IDE["VS Code / VS Code Server"]
        Own["团队自有 Agent"]
    end

    subgraph ToolHivePlane["ToolHive 控制面"]
        UI["ToolHive UI<br/>桌面应用"]
        CLI["thv CLI"]
        Reg["Registry Server<br/>可信目录策展"]
        Op["K8s Operator<br/>13 CRD"]
    end

    subgraph GatewayPlane["Gateway 数据面"]
        Vmcp["Virtual MCP Server<br/>vMCP 聚合器"]
        AuthZ["Cedar 授权引擎<br/>逐请求裁决"]
        AuthS["内嵌 Auth Server<br/>OAuth2 / OIDC"]
        Filter["响应过滤器<br/>二次授权"]
    end

    subgraph RuntimePlane["Runtime 执行平面"]
        Pod1["MCPServer Pod<br/>隔离容器"]
        Pod2["MCPRemoteProxy<br/>远程代理"]
        Pod3["VirtualMCPServer Pod"]
    end

    subgraph UpstreamPlane["上游"]
        IdP["企业 IdP<br/>Okta / Entra / Keycloak"]
        Tool["真实 MCP Server<br/>GitHub / S3 / DB"]
        SPIFFE["SPIFFE / 内部服务"]
    end

    Claude --> GatewayPlane
    IDE --> GatewayPlane
    Own --> GatewayPlane
    UI --> CLI
    CLI --> Vmcp
    Reg --> Op
    Op --> RuntimePlane
    Vmcp --> AuthZ
    Vmcp --> AuthS
    AuthZ --> Filter
    AuthS --> IdP
    AuthS --> SPIFFE
    Vmcp --> Pod1
    Vmcp --> Pod2
    Vmcp --> Pod3
    Pod1 --> Tool
    Pod2 --> Tool
```

### 2.2 两种运行形态

ToolHive 支持本地与集群两种部署。二者的区别不是「本地版功能少」，而是**信任边界不同**。

| 维度 | 本地（Docker / Podman） | Kubernetes |
|---|---|---|
| 隔离机制 | 容器 + 权限 Profile | 容器 + 命名空间 + NetworkPolicy |
| 身份 | 本机 OS keyring | K8s ServiceAccount + Secret |
| 授权存储 | 内存 | Redis / Valkey（支持多副本） |
| 审计 | 本地文件 | OpenTelemetry + Prometheus |
| 多副本 | 不支持（stdio 独占 stdin/stdout） | 支持，但需要 session affinity |

本地模式的限制写得很直白：

> - Multiple replicas may be possible with session affinity (not currently tested)
> - Note: stdio transport requires single proxy instance due to exclusive stdin/stdout attachment
>
> —— `docs/arch/01-deployment-modes.md` L445-446

### 2.3 容器权限 Profile

MCP Server 跑在什么文件系统视图里，是这个项目的核心安全决策之一。Profile 结构如下：

```go
type Profile struct {
    Name       string              `json:"name,omitempty"`
    Read       []MountDeclaration  `json:"read,omitempty"`
    Write      []MountDeclaration  `json:"write,omitempty"`
    Network    *NetworkPermissions `json:"network,omitempty"`
    Privileged bool                `json:"privileged,omitempty"`
}
```

> —— 来自 `docs/arch/05-runconfig-and-permissions.md` L402-410

`NetworkPermissions` 还有一个 `Mode` 字段（`"host"` / `"bridge"` / `"none"`）：

> `NetworkPermissions` also carries a `Mode` field (`"host"`, `"bridge"`, `"none"`) that selects the container runtime network mode; when empty, the runtime default is used. **Network isolation is only enforceable in bridge mode**; see [Network isolation requires bridge networking](#network-isolation-requires-bridge-networking).
>
> —— `docs/arch/05-runconfig-and-permissions.md` L412

注意加粗那句：**网络隔离只在 bridge 模式下才生效**。用 host 网络模式跑 MCP Server，等于放弃了这一层防护。这是一个容易被忽略但影响很大的设计约束。

---

## 三、核心引擎一：Virtual MCP（vMCP）——把 N 个 Server 变成 1 个

### 3.1 它解决的问题

> The Virtual MCP Server (vMCP) aggregates multiple MCP servers from a ToolHive group into a single unified interface. This document explains the architecture and design of vMCP.
>
> vMCP solves the problem of **MCP server sprawl**. As organizations deploy more specialized MCP servers, clients need to connect to multiple endpoints.
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L3, L7

官方列出七项收益：

> - **Unified endpoint** - One URL for clients to access many backends
> - **Tool aggregation** - Combine tools from multiple servers
> - **Conflict resolution** - Handle duplicate tool names automatically
> - **Composite workflows** - Create new tools that orchestrate multiple backends
> - **Centralized security** - Single authentication and authorization point
> - **Token management** - Exchange and cache tokens for backend access
> - **Shared telemetry** - Reference an MCPTelemetryConfig via `telemetryConfigRef` for fleet-wide OpenTelemetry settings
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L9-15

以及五个核心概念：

> | Routing | Forward MCP requests (tools, resources, prompts) to appropriate backends |
> | Aggregation | Discover capabilities, resolve conflicts, merge into unified view |
> | Authentication | Two-boundary model: incoming (client → vMCP) and outgoing (vMCP → backend) |
> | Composition | Execute multi-step workflows across multiple backends |
> | Caching | Reduce auth overhead by caching exchanged tokens |
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L72-78

### 3.2 聚合流水线

四个阶段：**Discovery → Query → Resolve → Merge**（L108-127）。

冲突消解有三种策略：`prefix` / `priority` / `manual`（L316-322）。

这里有一个**极其重要的安全陷阱**，值得完整引用：

> The invariant does **not** promise that an advertised *string* keeps naming the same prompt. Under `priority`, two listed backends can claim the same bare name and the higher-ranked one takes it, so a `permit(... resource == Prompt::"review")` written while `b1` owned `review` silently begins authorizing `b2`'s **different** prompt once a higher-ranked `b2` advertising that name deploys — **no config edit involved**. Cedar's resource identity is the advertised name and nothing else (it carries no backend attribute), so whoever wins a shared name inherits every policy written for it. `forbid` still fails closed, because the priority loser is **dropped rather than aliased**; it is `permit` that gets redirected. Keep `priorityOrder` and name-scoped `permit` policies under review together.
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L357-367

翻译一下这个坑：

- 你写了一条 Cedar 策略，允许调用 `Prompt::"review"`；
- 当时 `b1` 后端拥有 `review` 这个名字，策略是给 `b1` 写的；
- 后来 `b2` 上线，优先级更高，也叫 `review`；
- **你没有改任何配置**，但这条 `permit` 现在授权的是 `b2` 的 `review`。

因为 Cedar 的资源身份**就是那个字符串本身**，不带后端归属信息。谁抢到这个名字，谁就继承写给这个名字的所有策略。

而且 `forbid` 和 `permit` 的失败方向相反：`forbid` 仍然 fail-closed（优先级输家被**丢弃**而不是被别名），但 `permit` 会被**重定向**。

这不是实现 bug，是「用字符串做资源身份」这个设计的固有代价。项目自己的建议是：**`priorityOrder` 和按名字作用域的 `permit` 策略必须一起评审**。

还有一个更技术性的不确定性：

> Resources, resource templates and prompts are processed in sorted-backend-ID order, so their outcomes are stable across runs; tool resolution (`prefix_resolver.go`, `manual_resolver.go`) still iterates backends in **map order**, so a tool collision *after* prefixing or a manual override picks a **nondeterministic winner**.
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L400-406

资源/提示是稳定排序的，但**工具**不是。Go 的 map 遍历顺序随机，所以两个工具在 prefix 之后仍然撞名时，胜者是不确定的。

### 3.3 双协议边缘：Legacy vs Modern

这是 vMCP 最复杂、也最有价值的部分。

MCP 协议有两个版本边缘：

- **Legacy（2025-11-25）**：有会话，用 `Mcp-Session-Id` 头标识；服务端可以主动向客户端发起请求（elicitation / sampling）。
- **Modern（2026-07-28）**：**无状态**，每请求自带 `_meta`；**移除了服务端主动发起请求**这一机制。

vMCP 的探测策略是「Modern 优先」：先试 `server/discover`，失败则回退 Legacy。

但有个重要的精确性约束：

> The containment check is an **exact match**, deliberately stricter than go-sdk's reference client ... That exactness is a tripwire: **adding a newer Modern revision must widen this to a set/range check, or a newer-only backend is misclassified Legacy.**
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L600-604

也就是说，今天写死的「等于 2026-07-28」在出现下一个版本时会误判。作者把这写成了显式的 tripwire。

还有一条看起来奇怪但正确的规则：

> **SSE backends short-circuit to Legacy.** A `TransportType` of `sse` is the 2024-11-05 two-endpoint transport (`GET /sse` + `POST /messages`), which has no Modern endpoint at `BaseURL` to discover. This gate is *ToolHive routing*, not a protocol rule — HTTP+SSE is Deprecated in the spec, not removed.
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L588-591

作者特意澄清：**这是 ToolHive 的路由策略，不是协议规则**。HTTP+SSE 在规范里是 Deprecated，不是 Removed。这种「不把实现策略包装成规范要求」的诚实度，在大厂开源项目里很罕见。

### 3.4 Code Mode 与工具搜索

ToolHive 提供了一种「元工具」模式：把整个工具列表替换成两个元工具 `find_tool` / `call_tool`，客户端先搜再调。

README 宣称：

> ToolHive wraps every MCP server in an isolated container with a minimal permission file (no local credentials) and uses **semantic tool search to reduce your token usage by up to 85%**.
>
> —— `README.md` L31

⚠️ **一个必须诚实指出的点**：「85%」这个数字**只出现在 README 里**，架构文档中没有任何机制层面或基准层面的佐证。文档里能查到的只是四档优化器（`vmcp-local.md` L132-137）：FTS5 关键词检索 / TEI 语义检索 / 外部 embedding。

而这个元工具机制有个硬性限制：

> | Optimizer (`find_tool`/`call_tool`) | The meta-tools are Serve-layer and **session-scoped** (`serve_optimizer.go`) ... a Modern client would silently receive the raw aggregated tool set and `tools/call find_tool` would fail. |
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L1128

以及本地模式下更狠的一条：

> Any tier >= 1 keeps clients on MCP 2025-11-25 (Legacy): the `find_tool`/`call_tool` meta-tools are session-scoped, so Modern-capable (2026-07-28) clients are negotiated down to Legacy by the capability gate (`pkg/vmcp/server/modern_gate.go`; Modern parity is tracked in #6089)
>
> —— `docs/arch/vmcp-local.md` L139

**开了优化器 = 客户端被降级到 Legacy**。这是一个非常实质的代价。

---

## 四、核心引擎二：逐请求授权与「响应也要授权」

### 4.1 授权发生在核心，而不是 HTTP 中间件

这是 ToolHive 架构上最讲究的一处：

> On the New/Serve path, authorization is enforced by the **core admission seam** (`pkg/vmcp/core`), not by HTTP middleware. The seam applies one Cedar decision to both the list side (`ListTools`/`ListResources`/`ListPrompts` filter the advertised set) and the call side (`CallTool`/`ReadResource`/`GetPrompt` deny before dispatch), closing the **"list says yes / call says no" gap**.
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L1884-1888

「list 说行、call 说不行」的缺口，是很多 MCP 网关的经典漏洞——列举时给你看，调用时才拒绝，攻击者至少拿到了工具的存在性和参数模式。ToolHive 用**同一个 Cedar 决策**同时管两侧。

但这里有个 HTTP 层的补偿逻辑：

> Because the SDK maps a call-side deny to a tool result, a raw denied `tools/call` would otherwise return **HTTP 200** (either the SDK's `-32602 "not found"` for a list-filtered tool, or a `200 + IsError` tool result for an argument-gated deny). To make a denial a first-class wire rejection, Serve installs a **pre-dispatch authorization gate** (`pkg/vmcp/server/call_gate.go`) on the Streamable HTTP transport, but only when Cedar policies are configured:
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L1906-1910

SDK 默认把拒绝映射成「工具结果」而不是「协议错误」，所以拒绝会返回 HTTP 200。ToolHive 加了一道 pre-dispatch gate 把它变回真正的 wire-level 拒绝。

### 4.2 响应也要过滤：list 被授权 ≠ item 被授权

这是一个我在其他项目里很少见的设计。授权通过的是「这个 list 请求」，但 list 里的**每一项**仍然要单独授权。

`pkg/authz/response_filter.go` 里的 `ResponseFilteringWriter` 负责这件事，它有三条 fail-closed 路径：

```go
// Check if this response needs filtering
if !requiresResponseFiltering(rfw.method) {
    rfw.ResponseWriter.WriteHeader(rfw.statusCode)
    _, err := rfw.ResponseWriter.Write(rfw.buffer.Bytes())
    return err
}

rawResponse := rfw.buffer.Bytes()

// A body still carrying a Content-Encoding is opaque to every decode and
// sniff below, which would pass it through unfiltered whatever its status.
```

> —— 来自 `pkg/authz/response_filter.go` L105-122

关键判断在这里：

> A body still carrying a Content-Encoding is opaque to every decode and sniff below, **which would pass it through unfiltered whatever its status**. Callers withhold the client's Accept-Encoding from the backend so Go's transport decodes gzip itself, but a backend can compress unprompted, or with a coding the transport does not decode. Decide here, before the entity headers that name the coding are dropped below.
>
> —— `pkg/authz/response_filter.go` L115-121

**如果响应体还带着 Content-Encoding，过滤器就无法解码它，就只能原样放行——不管状态码是什么。** 攻击者只要让后端返回一个 gzip 压缩的 body，就能绕过全部过滤。

ToolHive 的处理方式是：**在决定之前就把这些 entity headers 丢掉**，让 net/http 重新按实际写出的字节数分帧：

> Every path below commits the head after the backend has finished, and may write other bytes than the backend sent: filtering rewrites the body, an error may replace it, and a leading BOM is stripped even from a body passed through. The backend's entity headers (Content-Length, ETag, Last-Modified, digests, and the like) describe its bytes, so they are dropped once here and net/http frames what is written. The backend's trailers describe its bytes too, so they are dropped as well.
>
> —— `pkg/authz/response_filter.go` L124-130

### 4.3 Cedar 的 claim 命名空间隔离

ToolHive 用 Cedar 做策略引擎。有一处设计我觉得非常值得单独讲。

```go
// claimPrefix namespaces every JWT claim in the Cedar context/principal
// attributes. claimSetPrefix namespaces the synthetic multi-valued-claim Sets.
// They are deliberately disjoint: because every JWT claim is emitted under
// claimPrefix, a token can never produce a claimSetPrefix key, so the synthetic
// Sets cannot be shadowed or spoofed by claim content.
const (
	claimPrefix    = "claim_"
	claimSetPrefix = "claimset_"
)
```

> —— 来自 `pkg/authz/authorizers/cedar/core.go` L154-162

这是一个**用类型消除 bug 类别**的经典手法：所有 JWT claim 都以 `claim_` 开头，所有合成的 Set 以 `claimset_` 开头，两者**故意不相交**，所以攻击者无法通过在 token 里塞一个 claim 来伪造或遮蔽合成的 Set。

同样的手法还用在 provenance 属性上：

> The name deliberately does not start with claimPrefix or claimSetPrefix: every JWT claim is emitted under claimPrefix, so a token cannot produce this key and cannot spoof its own provenance. It is written after preprocessClaims for the same reason.
>
> ```go
> const claimSourceAttr = "thv_claim_source"
> ```
>
> —— `pkg/authz/authorizers/cedar/core.go` L170-174

`thv_claim_source` 记录「这次请求的 claim 是哪个信任根断言的」，策略可以写：

```cedar
when { principal.thv_claim_source == "upstream:github" }
```

但 token 自己没法伪造这个字段。

还有一处更微妙的：`thv_client_id` 和 `thv_scopes` 之所以单独存在，是因为**一旦 provider 被钉死（pinned），`claim_*` 属性回答不了「是哪个 MCP 客户端在调用」**：

> They exist because the claim_* attributes cannot answer "which MCP client is calling" once a provider is pinned. Under primaryUpstreamProvider the claim_* attributes come from the pinned upstream's tokens, which never carry the ToolHive-issued token's `client_id` (session.New in `pkg/authserver/server/session`) or its fosite `scp`, so a `forbid ... when { principal has claim_client_id && ... }` **silently stops firing and lifts the restriction**.
>
> —— `pkg/authz/authorizers/cedar/core.go` L185-191

**注意 `silently stops firing and lifts the restriction`** —— 也就是说，一个本来要禁止的规则，因为上游钉死后 claim 语义变了，**悄悄不再触发，限制被解除了**。这是「静默失败」最危险的一种形态：没有报错，没有日志，规则就是不起作用了。

---

## 五、核心引擎三：RFC 8693 令牌委派与 confused-deputy 防御

这一节是整个项目技术含量最高的部分，也是本系列目前没写过的主题。

### 5.1 反转的令牌交换

常规的 OAuth 令牌交换（RFC 8693）是**授权服务器消费第三方令牌**。ToolHive 把方向反了过来：

> exchanges a client's token for an upstream IdP token. Here the server is the token *issuer*, accepting an externally-minted token as proof of identity and re-issuing a ToolHive-scoped delegated token.
>
> —— `docs/arch/17-token-exchange-delegation.md` L3-11

也就是说：企业 IdP 签的令牌 → 换取一个 ToolHive 作用域内的**降权**委派令牌。

```text
Normally the grant accepts only the server's own self-issued tokens as
`subject_token`. `trustedIssuers` extends that to tokens minted by an external
IdP (e.g. a corporate IdP), so a client already holding a token from that IdP
can exchange it for a ToolHive delegated token without a separate ToolHive
login.
```

> —— `docs/arch/17-token-exchange-delegation.md` L13-17

### 5.2 核心威胁模型：confused deputy

这是整篇文档最重要的一段，我完整引用：

> A trusted issuer plus a matching audience and a valid signature only proves the token was minted for ToolHive to consume — it authorizes ToolHive as a *resource*, not any particular *client* as a delegate. Accepting the token on that basis alone would let any client presenting a validly-signed token exchange it: **a confused-deputy risk (CWE-863)**. The handler therefore requires an explicit consent signal before treating the request as an authorized delegation.
>
> —— `docs/arch/17-token-exchange-delegation.md` L481-487

翻译：**「这个令牌是给我们看的」不等于「这个客户端有权代表用户行事」**。

这就是 confused deputy（混淆代理）攻击：一个持有合法令牌的恶意客户端，冒充用户的意图，把令牌换成一票代理权。

### 5.3 四条有序的同意信号

`checkDelegationConsent` 按固定顺序检查四条路径：

**① `may_act` 声明（RFC 8693 §4.4）**

> A trusted issuer must explicitly set `allow_may_act: true` before its well-formed `may_act` claim is considered. It is otherwise **rejected outright, not silently ignored or fallen through to external-issuer authorization**. When enabled, `may_act` is authoritative: external-issuer authorization below is skipped entirely ... and `checkDelegationConsent` enforces `may_act.sub` against the resolved actor (for a SPIFFE client, the client ID is also accepted). A malformed `may_act` is rejected outright by `validateMayActShape`, not silently ignored. On the external path, `may_act.iss` is mandatory, not merely constrained when present as on the self-issued path — `validateMayActShape`'s `requireIss` parameter is `true` there. Without this, an external issuer omitting `iss` could authorize any ToolHive client by naming its ID in a bare `may_act.sub`, bypassing `allowedActors`/`actorMatcher` external authorization entirely. The handler still enforces `allowedDelegateClients` for every external token.
>
> —— `docs/arch/17-token-exchange-delegation.md` L503-518

三个「不是静默忽略」：格式错误的 `may_act` 直接拒绝、不静默忽略；外部路径上 `may_act.iss` 是**强制**的（缺失会让外部 issuer 仅仅通过写一个客户端 ID 就绕过整套外部授权）。

**② 外部 actor 授权**

> the claim named by that issuer's `actorClaim` (default `azp`; `appid` for Microsoft Entra v1, `cid` for Okta) matched an entry in that issuer's `allowedActors`, **or** its `actorMatcher` CEL expression evaluated to `true`. `allowedActors` holds client IDs in the *external* IdP's namespace, not ToolHive client IDs — **the likeliest misconfiguration**.
>
> —— `docs/arch/17-token-exchange-delegation.md` L519-525

注意那句「the likeliest misconfiguration」——`allowedActors` 里填的是**外部 IdP 命名空间**的客户端 ID，不是 ToolHive 的。填错了就静默失效。

**③ `client_id` 绑定**

> For a self-issued subject token (not part of the external path above), the token's `client_id` must match the authenticated client — **unless** the authenticated client is a configured delegate client (`Handler.configuredDelegateClients`, sourced from `Config.DelegateClients`), in which case the binding is skipped and any self-issued subject token is accepted regardless of which client it was originally issued to.
>
> —— `docs/arch/17-token-exchange-delegation.md` L552-558

**④ 无绑定 → 拒绝**

> If none of the above apply, the token carries no verifiable client binding and the exchange is rejected.
>
> —— `docs/arch/17-token-exchange-delegation.md` L571-572

### 5.4 `allowedDelegateClients`：为什么它是强制的

这是整个「Accepted limitations」章节的第一条，也是我认为最有工程价值的一段设计：

> 1. **`allowedDelegateClients` binds external actor authorization to specific ToolHive clients, and is mandatory, not opt-in.** `allowedActors` or `actorMatcher` by itself authorizes "these external tokens may be exchanged here," not "…by this particular ToolHive client" — the external actor claim (when one exists) is never compared against the authenticated ToolHive client ID. **Without a separate binding, every ToolHive confidential client holding the token-exchange grant would be delegation-equivalent with respect to an authorized external token, so compromise of the weakest such client would be as good as compromise of all of them.**
>
> `TrustedIssuer.AllowedDelegateClients` (`allowed_delegate_clients` on a hand-written `authserver.RunConfig`) closes this per issuer: a list of ToolHive client IDs permitted to use that issuer's allowlisted actors, or the wildcard `"*"` to explicitly permit any ToolHive client holding the token-exchange grant. `validateTrustedIssuer` **rejects the field when it is empty or absent — permissiveness must be *declared* with the wildcard, not obtained by leaving the field out** — and rejects the wildcard combined with specific client IDs. The wildcard is also rejected when `allow_may_act` is enabled: trusting a foreign issuer to name ToolHive clients in `may_act` requires explicit per-client containment.
>
> —— `docs/arch/17-token-exchange-delegation.md` L1150-1168

三个值得抄走的设计决策：

1. **强制而非可选**。字段为空或缺失直接拒绝配置——「宽松必须是显式声明的，不能靠不填得到」。
2. **通配符要显式写 `"*"`**，不能靠留空蒙混。
3. **通配符 + `allow_may_act` 互斥**——因为「让外部 issuer 命名 ToolHive 客户端」必须配合显式的逐客户端收敛。

最核心的洞察是那句：**「在没有这个绑定的情况下，任何持有令牌交换授权的 ToolHive 机密客户端在授权外部令牌这件事上都是等价的 —— 所以攻破其中最弱的那个，就等于攻破了全部。」**

### 5.5 降权的三条独立通道

委派出去的令牌必须是**降权**的，三条机制各自独立：

**① Scope 收窄（交集，不是并集）**

> - **Scopes.** `grantScopes` **rejects — it does not intersect** — any requested scope absent from the subject token's granted scopes, with `invalid_scope`. Both the RFC 9068 `"scope"` string claim and the `"scp"` array claim are read (`"scope"` wins if both are present) ...
>
> —— `docs/arch/17-token-exchange-delegation.md` L2271-2277

注意这里的设计选择：**请求的 scope 里只要有一个超出 subject token 的授权，就整体拒绝**，而不是悄悄取交集。理由很直接——交集会让调用方以为拿到了某个 scope，实际没有。

**② Audience 收窄**

> On token exchange, every audience the client receives must also appear, exactly, ...
>
> —— `docs/arch/17-token-exchange-delegation.md` L930-934

配合 `ensureAudienceSubsetOfSubject`：客户端拿到的每个 audience 都必须原样出现在 subject token 的 `aud` 里。

**③ 有效期收窄**

`exp = min(subject 剩余有效期, delegationLifespan)`。

### 5.6 委派深度：一个「故意调低」的上限

```go
// DefaultMaxDelegationDepth is ToolHive's default cap on how many RFC 8693
// delegation hops are retained when parsing an "act" claim. It is aligned
// with the issuance-side cap in pkg/authserver/server/tokenexchange/handler.go
// (maxDelegationDepth) and the claim-nesting cap in
// pkg/authz/authorizers/cedar/entity.go (maxClaimNestingDepth), both 10.
//
// This is deliberately LOWER than toolhive-core's audit.DefaultMaxDelegationDepth
// (16): core's value is a library-wide parse ceiling, while 10 is ToolHive's own
// minting cap. Parsing at the mint cap preserves the signal that a chain with
// Truncated=true could not have been minted by ToolHive's own issuance path.
const DefaultMaxDelegationDepth = 10
```

> —— 来自 `pkg/auth/context.go` L18-28

这是本系列见过最精细的「为什么要用两个不同的数」：

- 底层库的解析上限是 **16**（库级天花板）；
- ToolHive 自己的签发上限是 **10**；
- **在签发上限处解析**， thereby 保留了一个信号：如果解析出的链带 `Truncated=true`，那它**不可能**是 ToolHive 自己签发出来的。

也就是说，深度上限不只是「防止链无限增长」，它还是一个**完整性标记**——超限即意味着这条链来路不明。

配套的解析逻辑写得很克制：

```go
// Parse the RFC 8693 "act" claim (if present) into a delegation chain.
// This is primarily for audit: per RFC 8693 §4.1, an authorizer applying
// access control MUST consider only the current actor (chain.Chain[0]);
// any nested actors in chain.Chain[1:] are informational only.
// The parse cannot fail by design: a malformed act claim must never fail
// authentication, only be recorded (Malformed/MalformedReason on the chain).
if act, ok := claims["act"]; ok && act != nil {
	chain := audit.ParseDelegationChain(act, DefaultMaxDelegationDepth)
	if !chain.IsZero() {
		identity.DelegationChain = chain
	}
}
```

> —— 来自 `pkg/auth/context.go` L230-241

注意那句 **「The parse cannot fail by design」**：畸形的 `act` claim **绝不能导致认证失败**，只能被记录。解析失败会让整条链路挂掉，这比「记录一个畸形链」危险得多。

另外，RFC 8693 §4.1 规定授权时**只看当前 actor**（`chain.Chain[0]`），嵌套的 actor 仅供审计。项目严格遵守了这个语义。

### 5.7 终态令牌：委派不能无限链式

> The claim `https://toolhive.dev/claims/delegated_access` marks an access token issued through an approved delegated redemption. A gateway that holds a user's stored upstream credentials may read them for a marked token. **Nothing in the shape of `sub` can say this**: a synthetic subject, made for an upstream provider with no userinfo endpoint, looks like a real one.
>
> —— `docs/arch/17-token-exchange-delegation.md` L3588-3592

这里的关键洞察：**你没法从 `sub` 的形状判断一个令牌是不是委派来的**。合成 subject（给没有 userinfo 端点的上游造的）和真实 subject 长得一样。所以必须用一个**专有 claim** 来标记。

> A token that carries the delegated-access marker or an `authorization_details` claim is **terminal**: it is never exchanged into another token. The marker cannot become a token that lives longer or names another party, and a token narrowed with `authorization_details` cannot become one without the restriction, since **no exchange copies the claim into the token it mints**.
>
> —— `docs/arch/17-token-exchange-delegation.md` L3609-3613

**终态令牌**这个概念很值得学：一旦令牌被标记为「已委派」或带了 `authorization_details`，它就**不可再交换**。而且这条性质是**结构性保证**的——因为「没有任何一次交换会把这个 claim 复制进它签发的令牌」。

---

## 六、核心引擎四：密钥管理与容器边界

### 6.1 威胁模型表格

ToolHive 的密钥管理文档用了一张非常清晰的表：

> **Threat protection:**
> - Plaintext on disk: ✅
> - Accidental git commits: ✅
> - Log exposure: ✅
> - **Malicious container: ❌ (has env access)**
>
> —— `docs/arch/04-secrets-management.md` L135-139

第四行是加粗的失败项：**恶意容器读不到密钥**——这一项**没有**防护。原因是密钥最终要通过环境变量注入容器，而容器里的进程当然能读自己的环境变量。

这是本系列见过最诚实的一张威胁表：三项通过、一项明确标红。

### 6.2 加密方案

> - Password in OS keyring (platform-specific secure storage)
> - Secrets encrypted at rest (AES-256-GCM)
> - File permissions: 0600
> - Key derivation: Argon2id over the password with a per-file random salt (16 bytes). Cost parameters are the OWASP minimum for Argon2id (19 MiB, 2 iterations, 1 lane) and are **fixed in code per format version, not stored in the file**.
>
> —— `docs/arch/04-secrets-management.md` L127-133

最后一句是安全设计里常被忽略的一点：**Argon2id 的成本参数不存进文件**。

> The version selects the Argon2id cost parameters, which live in code. Keeping them out of the file means **no attacker-controllable value reaches Argon2id's memory allocation**, and raising the cost becomes an explicit new format version rather than a silent per-file property.
>
> —— `docs/arch/04-secrets-management.md` L152-155

如果成本参数存在文件里，攻击者拿到文件后可以把它改成 `memory: 1`（甚至 `memory: 0`）来削弱 KDF。固定在代码里就没有这个攻击面。而且「提升成本」变成一个显式的格式版本变更，而不是每文件静默属性。

文件格式：

> ```
> magic    "THVSEC"  6 bytes
> version  0x01      1 byte
> salt               16 bytes
> body               nonce|ciphertext|tag
> ```
>
> —— `docs/arch/04-secrets-management.md` L146-150

还有向后兼容的处理：

> Files written before this framing existed have no header and were keyed with an unsalted SHA-256 of the password. They are detected by the absent magic prefix and remain readable by current ToolHive releases.
>
> —— `docs/arch/04-secrets-management.md` L157-159

注意用的是**无盐 SHA-256**——这是真实的旧实现遗留。新格式改用 Argon2id 之后，旧文件仍然可读。

---

## 七、Kubernetes Operator：13 个 CRD 的体系

### 7.1 CRD 分层

```mermaid
flowchart TB
    subgraph Core["Core 核心层"]
        MS["MCPServer"]
        MRP["MCPRemoteProxy"]
        MSE["MCPServerEntry"]
    end
    subgraph Org["Organization 组织层"]
        MG["MCPGroup"]
    end
    subgraph Agg["Aggregation 聚合层"]
        VMS["VirtualMCPServer"]
        VC["VirtualMCPCompositeToolDefinition"]
    end
    subgraph Disc["Discovery 发现层"]
        Reg["MCPRegistry"]
    end
    subgraph Conf["Configuration 配置层"]
        TC["MCPToolConfig"]
        EAC["MCPExternalAuthConfig"]
        OIDC["MCPOIDCConfig"]
        Tel["MCPTelemetryConfig"]
        WH["MCPWebhookConfig"]
    end
    subgraph Aux["Auxiliary 辅助层"]
        ES["EmbeddingServer"]
    end

    MSE --> MG
    MS --> MG
    MRP --> MG
    MG --> VMS
    TC --> MS
    TC --> VMS
    EAC --> MS
    EAC --> MRP
    EAC --> VMS
    OIDC --> MS
    OIDC --> MRP
    Tel --> MS
    Tel --> VMS
    WH --> MS
    VC --> VMS
    ES --> VMS
```

> —— 依据 `docs/arch/09-operator-architecture.md` L79-109

原文的表格：

> | Layer | CRDs | Purpose |
> | **Core** | MCPServer, MCPRemoteProxy, MCPServerEntry | Run, proxy, or declare MCP servers |
> | **Organization** | MCPGroup | Group related servers together |
> | **Aggregation** | VirtualMCPServer, VirtualMCPCompositeToolDefinition | Combine multiple servers into one endpoint |
> | **Discovery** | MCPRegistry | Help clients find available servers |
> | **Configuration** | MCPToolConfig, MCPExternalAuthConfig, MCPOIDCConfig, MCPTelemetryConfig, MCPWebhookConfig | Shared config that attaches to any layer |
> | **Auxiliary** | EmbeddingServer | Supporting infrastructure (e.g., embedding inference for vMCP) |
>
> —— `docs/arch/09-operator-architecture.md` L79-86

**5 个 workload CRD**（会创建 Pod）：

> | CRD | Deploys | Purpose |
> | **MCPServer** | Deployment + StatefulSet | Container-based MCP server with proxy |
> | **MCPRemoteProxy** | Deployment | Proxy to external/remote MCP servers |
> | **VirtualMCPServer** | Deployment | Aggregates multiple backends into one endpoint |
> | **MCPRegistry** | Deployment | Registry API server for MCP discovery |
> | **EmbeddingServer** | StatefulSet | HuggingFace text-embeddings-inference server (e.g., for vMCP semantic search) |
>
> —— `docs/arch/09-operator-architecture.md` L90-96

### 7.2 一个真实的 CRD 示例

```yaml
# MCPRemoteProxy with embedded auth server (incoming) + AWS STS (outgoing)
apiVersion: toolhive.stacklok.dev/v1beta1
kind: MCPRemoteProxy
metadata:
  name: bedrock-proxy
spec:
  remoteUrl: https://bedrock-mcp.example.com
  authServerRef:
    kind: MCPExternalAuthConfig
    name: my-auth-server          # type: embeddedAuthServer
  externalAuthConfigRef:
    name: bedrock-sts-config      # type: awsSts
```

> —— 来自 `docs/arch/09-operator-architecture.md` L366-379

注意 `authServerRef` 和 `externalAuthConfigRef` 的分工：**入站**（客户端→代理）用前者，**出站**（代理→上游 AWS）用后者。一个 CRD 同时表达双向的认证需求。

### 7.3 默认资源配置的一段细节

这段关于默认资源配置的描述，是我在这份文档里读到的最「工程师味」的一段：

> **Default resources**: unless the user removes them, the proxy container gets default requests and limits (requests: 50m CPU / 64Mi memory; limits: 200m CPU / 256Mi memory). User values override them per field, from `resources` or from the `toolhive` container in `podTemplateSpec`, with `podTemplateSpec` taking precedence. The controller layers all three sources before it applies the `podTemplateSpec` strategic merge patch. **If the user sets a limit without a request, the default request is dropped, so Kubernetes copies the limit into the request at Pod creation, as it would with no defaults. A limits-only proxy therefore keeps its QoS class and reservation.** If the user sets a request without a limit and the request is above the default limit, the limit is raised to match. For example, `requests.memory: 512Mi` on its own yields a 512Mi memory limit rather than the 256Mi default. A `null` in `podTemplateSpec` removes that default instead. Proxies that predate these defaults roll once on operator upgrade to pick them up.
>
> —— `docs/arch/09-operator-architecture.md` L362

这段话把 Kubernetes 里最反直觉的三件事讲清楚了：

1. **只设 limit 不设 request 时，K8s 会把 limit 复制成 request** —— 所以 QoS 类不变，资源预留不受影响；
2. **只设 request 且 request 大于默认 limit 时，limit 会被抬到和 request 一样** —— 不是报错，是抬升；
3. **`podTemplateSpec` 里的 `null` 表示「删除这个默认值」**，而不是「设成 null」。

这三点如果不知道，Operator 的行为会完全出乎意料。

---

## 八、⭐ 必须诚实指出的源码自陈缺陷（162 处）

这是本系列的核心特色。ToolHive 的自陈缺陷密度是我见过的项目里最高的——**162 处**，分布在架构文档、Go 源码注释和架构说明里。它们的写法有一个共同特点：**承认缺口 → 说明为什么现在不补 → 规定补上时的行为**。

下面按主题挑最有价值的。

### 8.1 「干净的错误不代表什么都没发生」

这是全套文档里我认为最好的一段工程文档：

> **A clean error does not mean nothing happened.** The refusal reaches the backend mid-call, so a real backend tool may have executed — including side effects — up to the point it demanded input. A Modern client receiving this error must not assume the call was side-effect-free. (The integration fixture's tools elicit as their first action, so the tests cannot exhibit this; production tools can.)
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L742-747

三个层次的信息：

1. **机制解释**：拒绝是在后端调用的中途传回去的，所以后端工具**可能已经执行了副作用**；
2. **客户端契约**：收到这个错误的 Modern 客户端**不能假设这次调用无副作用**；
3. **为什么测试测不出来**：集成测试夹具的工具都是「一上来就 elicitation」，所以测不到这个场景——**但生产工具会这样**。

最后那半句括号里的解释是点睛之笔：它主动指出了自己测试覆盖的盲区。这比写一百条 TODO 都有价值。

### 8.2 「评估过、算过账、然后拒绝了」

> **Bridging was considered, costed, and rejected.** Serving MRTR to Modern clients on top of a *Legacy* backend would require parking the live, mid-flight backend call server-side (the blocked goroutine and its open session cannot be serialized into the opaque `requestState` the SEP designed for handler re-invocation) and keying the resume on an unguessable token — per-round server state with TTL/eviction, identity binding on a token that becomes a capability to resume someone else's in-flight call, and replica affinity with no `Mcp-Session-Id` to route on. **That would reintroduce, in different clothes, the per-request server state the 2026-07-28 revision removed.**
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L766-775

这段的层次：**不只是说「不支持」，而是把「如果要支持，需要付出什么代价、那个代价为什么不可接受」逐条列出来**。最后那句「换一身衣服，把 2026-07-28 修订版移除的每请求服务端状态又请回来」是整段的收束。

然后它给出了**规范认可的替代路径**：

> The spec's own sanctioned path for genuinely stateful `input_required` work is the **Tasks** extension (SEP-2663: `tools/call` returns `resultType: "task"` with a `taskId`; the client polls `tasks/get` and answers outstanding `inputRequests` via `inputResponses` on `tasks/update` ...) — if Modern-client elicitation over Legacy backends is ever truly demanded, that is the machinery to reach for, not parked `tools/call`.
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L775-782

### 8.3 协议词汇表里根本没有「不支持」这个码

> For a client that DID declare the capability, the 2026-07-28 vocabulary has no conformant code for vMCP's unsupported MRTR implementation: there is no "operation not supported" code, MRTR is not a server-advertised capability, and SEP-2322 has no decline mechanism. ToolHive therefore continues to return an explicit vMCP-owned `-32603` at **HTTP 200** naming SEP-2322 for this case.
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L733-737

这是一个非常实际的工程妥协：**规范没给「拒绝」这个语义留位置**，所以只能自己造一个私有错误码，同时在 HTTP 200 上返回（避免破坏连接）。作者把这个选择写清楚了，而不是让读代码的人去猜。

### 8.4 订阅只到 ack 层

> vMCP advertises `resources.subscribe: true` and answers `resources/subscribe` / `resources/unsubscribe` at **ack level**: the request is accepted (enforcing session binding and validating the URI is an advertised, admitted resource), and go-sdk records the subscription. vMCP does **not** currently propagate backend `notifications/resources/updated` to the subscribed client — doing so requires persistent per-session backend connections, which is out of scope. **Clients that subscribe will receive a success ack but no update stream yet.**
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L1202

**声明支持 `resources.subscribe: true`，但实际只回 ack，不推送更新。** 这是个「能力声明与实际行为不符」的典型。值得提醒的是：这在 MCP 生态里非常常见，而这项目至少明确写出来了。

### 8.5 明文 PII 的自觉取舍

> The binding is stored as **plaintext** in the session store (Redis/Valkey). It is not a credential — it identifies but does not authenticate a principal — but it contains personally identifying information (the issuer URL and user subject). Delegated bindings also store `client_id` and, when present, `act.iss` and `act.sub` in plaintext; the actor subject may be a SPIFFE ID.
>
> The session store prior to issue #5306 held an HMAC of the bearer token rather than the raw `(iss, sub)` pair. That scheme reduced the value of a Redis dump at the cost of **breaking on every legitimate OAuth token refresh**. The current scheme accepts plaintext PII at rest as the price of correctness; operators who require additional protection against a Redis compromise must layer Redis-side access controls as described above.
>
> —— `docs/arch/13-vmcp-scalability.md` L128-144

完整交代了：**之前的 HMAC 方案更安全，但每次合法的 OAuth 刷新都会失效**；所以换成了明文，并在文档里明确说这是「以明文 PII 换取正确性」的代价，还给出了补偿措施（Redis ACL + NetworkPolicy）。

### 8.6 内存里的东西会没

> **Persistence expectation.** Recent writes can be lost when Redis restarts without AOF, or when it fails over to a replica that had not yet received them. **A lost replay marker allows a second exchange of the subject access token.** A lost revocation makes the grant, and its children, usable again until `ExpiresAt`. A lost record only makes its refresh token unusable. Enable AOF (and prefer a strict fsync policy) if these losses matter.
>
> —— `docs/arch/11-auth-server-storage.md` L512

具体到每种丢失的后果：丢 replay marker → **同一个 subject token 可以被二次交换**；丢 revocation → 已撤销的 grant 复活。

### 8.7 SPIFFE JWT-SVID 可以重放

> ### Known limitation: JWT-SVID replay
>
> A JWT-SVID is a bearer credential, and the SPIFFE path has **no application-level replay protection: no `jti` persistence, nonce, or proof-of-possession binding**. Its `jti` is not stored, and the replay store that Fosite uses for `private_key_jwt` is wired only into the default strategy. A captured valid assertion can therefore be reused until its expiry, subject to these limits:
>
> —— `docs/arch/18-spiffe-association-declarations.md` L203-205

更狠的是后面这句：

> With the `client_credentials` grant, each request that presents a replayed SVID mints a new access token. **One captured SVID can therefore mint any number of access tokens until it expires, not just one.** ... Tokens are not bound to the client certificate or key (RFC 8705), and that binding is not implemented. This is accepted behavior: the SPIFFE specification treats JWT-SVIDs as bearer tokens and does not require `jti`.
>
> —— `docs/arch/18-spiffe-association-declarations.md` L214

以及那句关于「明文传输仍暴露」的坦率：

> Token-exchange-only JWT-SVID associations are excluded so that existing deployments keep working, **not because they are safer**. Token exchange over plain HTTP is still exposed. A passive observer captures the JWT-SVID and the subject token from the same request, and can exchange them again for as long as the SVID is valid. Serve the issuer over TLS.
>
> —— `docs/arch/18-spiffe-association-declarations.md` L212

### 8.8 沙箱关了会怎样

> `sandbox: false` runs scripts inside the vMCP process, as before the sandbox existed: no process start per script and no concurrency cap, but **nothing bounds a script's memory, so one script can take the server down for every caller**. It is meant for deployments where every client is fully trusted, and vMCP logs it at WARN on startup.
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L511-514

以及跨平台的差异：

> Starting the child costs tens of milliseconds per script (about 40 ms for the `vmcp` binary in a container). **The memory limit is enforced on Linux only**, and not in race-detector builds there ... On macOS and Windows (for example `thv vmcp serve` on a laptop) a script still runs in its own process, so a crash cannot take vMCP down, but **its memory is not limited**.
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L518-525

### 8.9 滚动升级会破坏委派会话

> **Rolling upgrades.** Older replicas do not understand a delegated binding, and how they react depends on the version:
>
> - Ordinary proxies (streamable, transparent and HTTP+SSE) check session owners only from v0.51.0. Before that they did not read the binding at all, so a streamable `DELETE` removed a session without checking who owned it.
> - vMCP rejects an unparsable binding when it restores a session, and on each per-operation check, since v0.29.0. It answers 404 to every session request with such a binding only since v0.57.0.
>
> A proxy replica older than v0.51.0, or a vMCP replica older than v0.57.0, that shares the session store may serve, change or delete a delegated session. **Do not serve delegated sessions from a store that such replicas share.**
>
> —— `docs/arch/10-virtual-mcp-architecture.md` L1813-1825

跨版本升级的具体行为差异被逐版本列出，并给出明确禁令。

### 8.10 配置收窄不是撤销

> A replica can grant scopes and audiences from the shared row that its own config would reject. ... So **narrowing a delegate is not a reliable revocation until every replica runs the new config and no old-config pod restarts.** If an old-config pod restarts after the rollout, the wider policy stays in the row until a new-config pod restarts. The subject token still bounds what is granted.
>
> —— `docs/arch/11-auth-server-storage.md` L1026

「把委派权限改窄 ≠ 撤销授权」，因为共享存储里的行才是权威。

### 8.11 内存 / 文件描述符的真实上限

> Each open backend connection consumes one file descriptor on the vMCP pod. A pod aggregating many MCP backends at high session concurrency **can exhaust the OS-level `nofile` limit before hitting the 1,000-session cache cap.** ... The default Linux per-process `nofile` soft limit is typically 1,024. When this limit is reached, new `connect()` calls fail with `EMFILE`
>
> —— `docs/arch/13-vmcp-scalability.md` L222-228

以及 pod 挂掉时的静默数据丢失：

> In both cases, **in-flight tool calls are lost without a response** when a pod dies. Callers should implement retry logic with idempotency guards for any tool invocations that modify external state.
>
> —— `docs/arch/13-vmcp-scalability.md` L360-362

### 8.12 其他值得记的（摘要）

| # | 出处 | 限制摘要 |
|---|---|---|
| 1 | `10:1674` | Nested claim paths（如 Keycloak 的 `realm_access.roles`）**不支持**，IdP 必须拍平成顶层字符串数组 |
| 2 | `10:1898` | **复合工具没有单一来源，因此没有 Backend 父节点** —— 后端作用域的 `permit`/`forbid` 都匹配不到它 |
| 3 | `10:1546` | 资源模板按**模板串**授权，但具体读取按**展开后的 URI** 准入 —— 策略要按具体 URI 模式写 |
| 4 | `10:1518` | 转发的后端日志**没有按客户端请求的级别过滤**，Modern 客户端的级别偏好也不被尊重 |
| 5 | `10:1511` | 整套 mid-call 转发**只适用于 Legacy 客户端会话**，Modern 客户端没有会话也没有服务端发起通道 |
| 6 | `13:169` | 省略 `tls` 时连接**保持不加密**（向后兼容），只在启动时打一条 WARN |
| 7 | `13:327` | 副本之间**不协调 embedding 调用**，两个副本同时 miss 就会重复 embedding |
| 8 | `13:370` | session affinity 在 NAT / 企业代理 / 云 LB 后面**不可靠** —— 所有流量看起来来自同一个 IP，生产有状态负载建议纵向扩展 |
| 9 | `09:170` | 旧的 `permissionProfile` 字段**保留但已弃用并忽略**，K8s 部署靠原生 workload/network 管控 |
| 10 | `09:395` | MCPServerEntry 控制器是**纯校验型**，从不探测远程 URL，也从不创建基础设施 |
| 11 | `09:249` | 所有声明项都引用不支持的 auth 类型时，VirtualMCPServer 被置为 `Failed` 且**不再重排队** |
| 12 | `16:375` | `mcpcompat` **双向丢弃 MRTR 字段** —— 解码时丢失，重试时也发不回去 |
| 13 | `16:389` | `resultType` / `annotateServerInfo` 等**在 SDK 里未导出**，ToolHive 只能手工拼响应信封 |
| 14 | `vmcp-local:191` | 默认 TEI 镜像是 **amd64-only**，Apple Silicon 上走 Rosetta 2 模拟 |
| 15 | `vmcp-library:90` | 环回检查**只对 loopback 连接生效**，绑 0.0.0.0 + 匿名认证 = 无保护 |
| 16 | `vmcp-library:162` | `NewDefaultAggregator` 改成可变参，**不兼容旧代码**，需要用闭包包一层 |
| 17 | `04:139` | **恶意容器读不到密钥：❌**（有 env 访问权） |
| 18 | `17:1148` | `allowedDelegateClients` 是**强制**的，空或缺失直接拒绝配置 |

---

## 九、端到端数据流

一次带委派的工具调用，完整走一遍：

```mermaid
sequenceDiagram
    participant C as Coding Agent
    participant G as Gateway / vMCP
    participant AS as 内嵌 Auth Server
    participant IdP as 企业 IdP
    participant CZ as Cedar 引擎
    participant B as 后端 MCP Server

    C->>G: tools/call (client_id=agent-gateway, scope=mcp:tools)
    G->>G: 校验入站令牌签名
    G->>AS: 校验 act 链 / 委派深度 ≤ 10
    AS->>AS: checkDelegationConsent<br/>(may_act → actor 授权 → client_id 绑定)
    AS->>AS: allowedDelegateClients 强制检查
    AS-->>G: 降权令牌 (scope ⊆ subject, aud ⊆ subject, exp = min)
    G->>CZ: 请求工具授权
    CZ-->>G: permit（带 BackendID 父节点）
    G->>B: 转发调用 (注入上游凭据)
    B-->>G: 响应
    G->>G: ResponseFilteringWriter<br/>逐项二次授权
    G-->>C: 过滤后的响应
```

关键点：

1. **委派校验在发往后端之前完成**；
2. **降权发生在签发端**，靠三条独立通道（scope 交集、aud 子集、exp 取小）；
3. **授权在核心做，不在 HTTP 层做**，list 和 call 共用一个决策；
4. **响应还要再过一次授权**。

---

## 十、与同类项目的设计差异

先声明：本系列已经写过 26 篇 MCP 相关文章，包括 MCP Registry、ContextForge（两篇）、AgentRouter、agentgateway、Archestra 等。所以这里必须先说清楚**范式差异**，而不是功能罗列。

### 10.1 范式定位

| 项目 | 管理单元 | 回答的问题 | 本系列文章 |
|---|---|---|---|
| **MCP Registry** | 元数据条目 | 「有哪些东西存在，从哪拿，凭什么可信」 | 2026-11-24 |
| **ContextForge / agentgateway** | 请求 | 「N 个上游怎么合并成 1 个端点」 | 2026-08-20 / 2026-11-30 |
| **Archestra** | 工具调用 | 「这次调用是不是提示注入」 | 2026-09-13 |
| **ToolHive** | **工作负载 + 令牌** | **「这个 MCP Server 以什么身份跑、拿谁的凭据、谁批准的」** | 本文 |

**一句话判据**：看有没有一章在讲「**MCP Server 作为一个进程/容器，它拿的是谁的凭据**」。

ContextForge 的 54 个二级标题全是「协议联邦 / 插件框架 / 网关抽象」；agentgateway 的 58 个全是「MCP 联邦 / A2A / CEL 策略引擎」；MCP Registry 的 63 个全是「命名空间 / 所有权证明 / server.json 契约」。

**它们都不谈「这个 MCP Server 跑在什么身份下」。** 而 ToolHive 有 373 个 Go 文件在 `pkg/authserver/`，专门解决这件事。

### 10.2 与 Docker / MCPB / Podman 的差异

| 维度 | ToolHive | 裸容器 | MCPB（Anthropic 参考实现） |
|---|---|---|---|
| 隔离 | 容器 + 权限 Profile + 网络模式 | 容器 | 容器 |
| **身份** | **OIDC/SSO + 逐请求授权 + 委派** | 无 | 无 |
| **凭据** | **按请求从上游 IdP 换取降权令牌** | 挂载进容器 | 挂载进容器 |
| 审计 | **OTel + Prometheus + 逐请求** | `docker logs` | 无 |
| 聚合 | vMCP 虚拟服务器 | 无 | 无 |
| K8s | **13 CRD Operator** | 自己写 Helm | 无 |
| 许可证 | Apache-2.0 | — | 参考实现 |

**最核心的差异**：Docker/MCPB 把凭据**挂进容器**，容器里的进程拿到就是拿到了。ToolHive 的模型是凭据**不落地**，每次调用时从上游 IdP 现换一个**降权**令牌。

### 10.3 与 MCP Gateway 的差异

关键在于**信任边界的画法**：

- 普通 MCP Gateway：信任边界画在「客户端 ↔ 网关」之间，网关内部是可信的；
- ToolHive：信任边界画在**每一个 MCP Server 容器**周围，每个容器都是一个独立的、身份受限的执行主体。

Gateway 聚合 N 个 server 时，N 个 server 各自持有自己的身份。工具调用经过 gateway 时会被重新授权，而不是「进了 gateway 就等于拿到了全部权限」。

---

## 十一、优缺点分析

### 11.1 架构简洁性 / 扩展性 / 易用性

**优点：**

- **概念极少**。用户只需要理解三件事：Registry（目录）、Runtime（跑）、Gateway（进）。剩下全是 YAML。
- **CRD 分层清晰**。Core / Organization / Aggregation / Discovery / Configuration / Auxiliary 六层，每层职责单一，共享配置通过 `*ConfigRef` 挂载，加一种新配置不用改 workload CRD。
- **双协议兼容做得非常彻底**。Legacy / Modern 双边缘 + 精确匹配的版本探测 + 不对称自愈。
- **嵌入式友好**。`pkg/vmcp` 可以当库嵌进别的 Go 程序（`vmcp-library.md` 专门有一节讲 embedder 该做什么、不该做什么）。
- **诚实**。162 处自陈缺陷，写在架构文档里而不是 issue 里。

**扩展性：**加一个新 MCP Server 只需在 Registry 里加一条；要接一个新 IdP 走 `trustedIssuers`；要加一种 auth 类型走 `MCPExternalAuthConfig` 的类型枚举。

**易用性：**`thv` CLI 的子命令树覆盖了从 `build`（动态构建 MCP Server）到 `group run`（起一组）的全流程。

```bash
# 从包管理器动态构建一个 MCP Server
thv build uvx mcp-server-fetch

# 列出并启动一组 MCP Server
thv list
thv group run my-group

# 导出某个 server 的配置
thv export my-server
```

> —— 命令名均取自项目自身的 `docs/cli/` 与 `docs/arch/` 文档

### 11.2 性能 / 复杂度 / 维护性

**缺点：**

- **复杂度极高**。3,923 个文件节点，22 份架构文档合计约 800KB。**这是给平台团队用的，不是给个人开发者用的**。本地模式虽然能用，但完整的价值要等上 K8s 才发挥出来。
- **Modern 边缘的能力缺失是结构性的**。elicitation / sampling 在 Modern 下完全不可用，而且作者明确说了「评估过、算过账、拒绝了」，短期内不会变。
- **多副本要 session affinity**，而 session affinity 在云 LB 后面不可靠。作者的建议是「生产有状态负载用纵向扩展」——这等于把水平扩展这条路堵住了一半。
- **配置收窄不是撤销**，滚动升级期间行为可能不一致。
- **文件描述符是隐性瓶颈**，`nofile` 默认 1024 可能比 1000 会话缓存先撞顶。
- **Redis 是单点依赖**，且默认不要求 AOF，丢了 replay marker 会导致令牌可二次交换。
- **优化器与 Modern 不兼容**，开优化器 = 客户端降级到 Legacy。
- **`permissionProfile` 已弃用**，历史配置会静默失效（不报错，只是不生效）。

---

## 十二、实践：最小可跑路径

### 12.1 本地起一个 MCP Server

```bash
# 安装（按项目 README 的 Downloads 链接获取对应平台二进制）
thv --version

# 从 registry 查一个可信 server
thv registry list

# 跑起来（Docker 或 Podman）
thv run fetch

# 看日志
thv logs fetch

# 停掉并清理
thv rm fetch
```

### 12.2 在 K8s 上声明一个带认证的 Server

```yaml
apiVersion: toolhive.stacklok.dev/v1beta1
kind: MCPServer
metadata:
  name: github-mcp
spec:
  image: ghcr.io/stackloklabs/mcp-github:v0.1.0
  group: engineering
  secrets:
    - name: github-token
      secretKeyRef:
        name: github-mcp-secret
        key: token
  telemetryConfigRef:
    name: shared-otel
```

关键点：**`secrets` 引用的是 K8s Secret 的名字，不是明文**。Secret 的值由 Runtime 在启动时注入容器环境变量。

### 12.3 授权策略（Cedar）

策略挂在 `MCPExternalAuthConfig` / workload 的 `authzConfig` 上：

```cedar
// 允许特定上游来源的主体调用读类工具
permit (
    principal is MCP::Client,
    action == Action::"call_tool",
    resource is Tool::"github_search"
)
when {
    principal.thv_claim_source == "upstream:github"
};

// 显式禁止某个危险工具，无论来源
forbid (
    principal,
    action == Action::"call_tool",
    resource is Tool::"delete_repo"
);
```

注意 `thv_claim_source` 这个属性**不能被 token 伪造**（前面讲过），所以 `when` 条件里的来源判断是可靠的。

但要记住前面那个坑：`permit` 的资源身份就是字符串，**按名字作用域的 `permit` 策略要和 `priorityOrder` 一起评审**。

### 12.4 委派配置（Auth Server）

```yaml
# authserver.RunConfig 片段
trustedIssuers:
  - issuer: https://okta.example.com/oauth2/default
    allowedActors:
      - "0oaExampleClientId"
    # 强制声明：哪些 ToolHive 客户端可以用这些 actor
    allowedDelegateClients:
      - agent-gateway
      - claude-code
    actorClaim: cid          # Okta 用 cid；Entra v1 用 appid；默认 azp
```

`allowedDelegateClients` **留空会被直接拒绝配置**。要放开所有客户端，必须显式写 `["*"]`，而且不能和 `allow_may_act: true` 同时出现。

---

## 十三、趋势判断与总结

### 13.1 三个趋势

**趋势一：MCP 的竞争焦点正在从「协议互通」转向「运行时治理」。**

2024-2025 年 MCP 的关键词是「怎么连上」；2026 年开始变成「连上之后，以什么身份、能访问什么、留下了什么证据」。ContextForge 们解决了「怎么聚」，ToolHive 解决的是「聚起来之后怎么管」。这两个层次不会互相替代，只会叠加。

**趋势二：令牌委派正在成为 Agent 时代的基础设施。**

Agent 要代替用户做事，就必须有「比用户权限小、但仍然是用户的权限」的东西。RFC 8693 是为此设计的，但 ToolHive 补上了规范没写的那一半：**谁能用这个令牌做委派**（confused deputy 防御）。`allowedDelegateClients` 强制显式声明的做法，值得任何做多 Agent 权限体系的团队照抄。

**趋势三：文档里的「已知限制」正在成为开源项目的新信任基础设施。**

我在这 585 篇里读过很多 README，但很少见到像 ToolHive 这样，把「我们做不到什么、为什么做不到、什么时候会做到」写进正式架构文档的。它的 `docs/arch/` 目录本身就是产品的一部分——不是附属文档。

### 13.2 可直接迁移的六条工程经验

1. **「看起来像」与「真的是」要分开写。** 「A clean error does not mean nothing happened」这种句子，价值远超一百条 TODO。
2. **用类型消灭 bug 类别。** `claim_` / `claimset_` 前缀不相交，让 token 无法伪造合成 Set；`thv_claim_source` 不带前缀且在预处理之后写入，让 token 无法伪造自己的来源。
3. **宽松必须是显式声明的。** `allowedDelegateClients` 留空即拒绝，而不是留空即允许。
4. **区分「没检查」和「检查通过」。** ToolHive 的 SPIFFE 路径明确说 JWT-SVID **没有**重放保护，而不是让用户以为有。
5. **数值上限可以承载语义。** 委派深度解析上限（10）低于库级上限（16），保留了「这条链不可能是我签发的」这个信号。
6. **失败要能被一行数据发现。** ToolHive 的存储文档明确写出「丢了 replay marker 会导致令牌二次交换」——静默失效是最贵的 bug。

### 13.3 总结

ToolHive 不是一个「又一个 MCP 客户端」，也不是一个「又一个 MCP 网关」。它填补的是生态里最缺、也最不性感的那一层：**把 MCP Server 当成一个有身份、有凭据边界、有审计轨迹的受管工作负载**。

它的技术含量集中在两个地方：

- **vMCP 的双协议边缘**：Legacy / Modern 的能力差异被逐条分析清楚，哪些是「不支持」、哪些是「结构性不可能」、哪些是「评估过后拒绝」，每一条都给出了代价核算。
- **令牌委派的 confused-deputy 防御**：`allowedDelegateClients` 强制显式声明、委派深度上限承载完整性信号、终态令牌不可再交换。

它也有明显的短板：**复杂度极高**（3,923 个节点、22 份架构文档），**Modern 边缘能力缺失是结构性的**，**水平扩展被 session affinity 卡住**，**Redis 单点且默认不持久化**。

但把这些短板**一条条写进架构文档并给出补偿措施**，本身就是这个项目最值得学的地方。

---

## 附录：关键资源

| 资源 | 位置 |
|---|---|
| 仓库 | https://github.com/stacklok/toolhive |
| 官网 / 下载 | https://stacklok.com/download/ |
| 文档站 | https://docs.stacklok.com/toolhive/ |
| 桌面 UI | https://github.com/stacklok/toolhive-studio |
| 注册表服务 | https://github.com/stacklok/toolhive-registry-server |
| 内置目录 | https://github.com/stacklok/toolhive-catalog |
| 架构文档目录 | `docs/arch/`（22 份，README 见 `docs/arch/README.md`） |
| vMCP 架构 | `docs/arch/10-virtual-mcp-architecture.md`（155KB / 2,360 行） |
| 令牌交换与委派 | `docs/arch/17-token-exchange-delegation.md`（244KB / 3,815 行） |
| Auth Server 存储 | `docs/arch/11-auth-server-storage.md`（214KB / 2,072 行） |
| Operator 架构 | `docs/arch/09-operator-architecture.md`（47KB / 834 行） |
| 密钥管理 | `docs/arch/04-secrets-management.md` |
| 权限模型 | `docs/arch/05-runconfig-and-permissions.md` |
| Cedar 授权核心 | `pkg/authz/authorizers/cedar/core.go` |
| 响应过滤器 | `pkg/authz/response_filter.go` |
| 身份与委派链 | `pkg/auth/context.go` |
| License | Apache-2.0 |
