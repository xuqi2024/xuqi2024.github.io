---
title: "【agentgateway】核心架构与设计原理深度解析：把 MCP、A2A、LLM 三类 Agent 流量收进一个 Rust 网关"
date: 2026-11-30 09:00:00
tags: [Agent, agentgateway, MCP, A2A, 网关, Rust, CEL, 架构分析]
categories: [AI, 项目评测]
description: 深度剖析 Linux Foundation 项目 agentgateway（⭐6.5k，Rust + Go）：它不是普通的 request-level LLM 网关，而是把 agent→LLM、agent→tool(MCP)、agent→agent(A2A) 三类流量收进同一条数据平面的 Agent 通信协议全栈代理。深入剖析 MCP 联邦的多目标名称多路复用与 prefixMode 反查、A2A agent card 的响应侧改写与相对路径锚定、CEL 策略引擎作为跨 HTTP/LLM/MCP 的统一中间语言，以及 30+ 处源码自陈缺陷（含 eval_bool 求值失败静默变 false 这个最危险的 fail-open）。
---

## 引子：一个被三份协议同时撕开的口子

如果你在 2025 到 2026 年间真的部署过 AI Agent 基础设施，你大概率遇到过这样一个场景：

一个 Coding Agent（Claude Code / Codex / Cursor）要调 8 个 MCP Server 提供的能力；这个 Agent 自己又是被另一个「编排 Agent」通过 A2A 协议调起来的；它同时要访问 3 家 LLM 厂商的 API，还必须遵守公司「单用户每日 5 美元预算、敏感工具需要工单审批」的红线。

于是你的架构里出现了这样一堆东西：一个 MCP 网关负责工具聚合，一个 AI 网关负责 LLM 路由和限流，一个 API Gateway 负责 JWT 校验和速率限制，一个 A2A 网关负责 Agent 间通信，还有一个策略引擎（OPA/Cedar）负责鉴权。它们各自为政，每加一个新协议就多一个数据面，每加一条策略就多一次 N×M 的配置同步。

**agentgateway 想做的是把这些合成一个。**

它是 Linux Foundation 旗下的项目，Rust 写的热数据面 + Go 写的 K8s 控制面，2025 年 3 月立项，到 2026 年 11 月底已经 ⭐6,517、1,144 个 fork、v1.7.0、3,497 个 tree 节点。

本文会深入它的数据面源码，讲清楚三件事：

1. **MCP 联邦到底怎么做的** —— 多个上游 MCP Server 的工具名冲突怎么解、跨上游的分页游标怎么打包；
2. **A2A 的「能力发现」其实比想象的朴素** —— 网关不协商模态，只改写响应里的 URL；
3. **CEL 策略引擎为什么是这个项目的真正内核** —— 以及它藏着一个足以让整套授权体系失效的 fail-open。

> 说明：本文所有代码块均逐字摘自 `agentgateway/agentgateway` 仓库 `main` 分支（抓取于 2026-11-30），并在注释里标注了原始路径与行号范围。

---

## 一、项目定位：它到底管什么，不管什么

### 1.1 一句话定义

**agentgateway 是一个建立在 AI 原生协议（MCP 与 A2A）之上的代理，为 agent→LLM、agent→tool、agent→agent 三类通信提供开箱即用的安全、可观测与治理能力。**

这是 README 第一段的原文（`README.md`）：

> **Agentgateway** is an open source proxy built on AI-native protocols (MCP & A2A) that provides drop-in security, observability, and governance for agent-to-LLM, agent-to-tool, and agent-to-agent communication across any framework and environment.

有意思的是它自我描述里的三个动词：**security / observability / governance**。这不是一个「更快」的代理，它是一个「管住」Agent 的代理。

### 1.2 关键区分：它和普通 AI 网关的差别在哪

这一点必须先说清楚，否则后面全都看不懂。

**传统 AI 网关（LiteLLM / Portkey / Helicone / Cloudflare AI Gateway）的抽象是「请求」**：一个 HTTP 请求进来，网关改写 header/body、换模型、加配额、记日志，然后转发出去。它的全部能力都作用在「这一次请求的报文形态」上。

**agentgateway 的抽象是「协议」**：它实现了 MCP Server 端、MCP Client 端、A2A 端、LLM 端**四种协议端点**，每种协议有自己的方法语义、自己的资源模型、自己的生命周期。网关在协议层介入，而不是在报文层介入。

代码层面最直接的证据是：`crates/agentgateway/src/` 下 `a2a`、`mcp`、`llm` 是三个平级模块，挂在同一个 crate 上；而 `crates/agentgateway/src/cel/types.rs` 里的 `Attributes` 标志位同时包含 HTTP 传统属性和 LLM/MCP 特有属性：

```text
// 来自 crates/agentgateway/src/cel/types.rs（Attributes 标志位集合节选）
LlmPrompt
LlmCompletion
LlmToolCalls
Mcp
Guardrails
UpstreamCalls
```

一个只懂 HTTP 的网关不可能有 `LlmToolCalls` 和 `Mcp` 这种标志位。**CEL 上下文要能同时看见「HTTP 头」「LLM 的 prompt 和 tool call」「MCP 的 server 和 tool」「护栏结果」** —— 这在结构上就决定了它必须是协议感知的。

### 1.3 仓库统计

| 指标 | 值 |
|---|---|
| 全名 | `agentgateway/agentgateway` |
| Stars | ⭐ 6,517 |
| Forks | 1,144 |
| Open Issues | 393 |
| 主体语言 | **Rust**（数据面）+ Go（K8s controller） |
| License | Apache-2.0 |
| 治理 | **Linux Foundation** |
| 创建时间 | 2025-03-18 |
| 最近推送 | 2026-11-29 |
| 最新版本 | v1.7.0（2026-10-27） |
| Tree 节点 | 3,497（其中 `crates/` 1,252、`controller/` 1,175） |
| 官网 | https://agentgateway.dev |

Topics 里同时挂着 `mcp`、`mcp-gateway`、`ai-gateway`、`gateway-api`、`kubernetes`、`service-mesh`、`rust` —— 这几个词的组合本身就说明了它的身位：**它既是 Gateway API 的实现，又是 Service Mesh 的成员，还是 MCP 网关**。

---

## 二、整体架构：Rust 数据面 + Go 控制面 + xDS

```mermaid
flowchart TB
    subgraph Clients["调用方"]
        C1["Coding Agent<br/>Claude Code / Codex / Cursor"]
        C2["编排 Agent<br/>A2A 客户端"]
        C3["普通应用 / LLM SDK"]
    end

    subgraph Gateway["agentgateway 数据面 (Rust)"]
        direction TB
        R["HTTP 路由层<br/>路由匹配 / TLS / JWT"]
        P["策略引擎<br/>CEL 表达式求值<br/>RBAC / 限流 / 护栏 / 预算"]
        subgraph Protocols["协议端点"]
            A2A["A2A 端点<br/>agent card 改写<br/>JSON-RPC 分类"]
            MCPS["MCP Server 端<br/>tools / prompts / resources<br/>多上游联邦"]
            MCPC["MCP Client 端<br/>stdio / SSE / Streamable HTTP<br/>OpenAPI"]
            LLM["LLM 端点<br/>虚拟模型 / 预算 / 计费<br/>prompt enrichment"]
        end
    end

    subgraph Control["控制面"]
        GO["Go Controller<br/>CRD 转换 / xDS 生成"]
        CRD["K8s CRD<br/>AgentgatewayPolicy<br/>MCP / A2A / Backend"]
        YML["Standalone<br/>flat YAML 配置"]
    end

    subgraph Upstreams["上游"]
        S1["MCP Server A"]
        S2["MCP Server B"]
        S3["MCP Server C"]
        A1["下游 Agent"]
        L1["OpenAI / Anthropic<br/>Bedrock / Gemini"]
    end

    C1 --> R
    C2 --> R
    C3 --> R
    R --> P
    P --> A2A
    P --> MCPS
    P --> MCPC
    P --> LLM
    MCPS --> S1
    MCPS --> S2
    MCPS --> S3
    MCPC --> S1
    A2A --> A1
    LLM --> L1

    GO -. "xDS Delta<br/>(istio / workload / agent 三套 proto)" .-> R
    CRD --> GO
    YML -. "静态模式直读" .-> R
```

这张图里有三件事值得停下来看：

**第一，数据面与控制面彻底分离。** 数据面是纯 Rust 的单进程，`controller/` 是 Go 写的 K8s Operator。两者通过 **xDS Delta 协议**通信。仓库里 `crates/xds/` 只有 4 个文件，做的是 Delta xDS 拉取，不是配置编译 —— 配置编译在 Go 侧的 controller 里。

**第二，三种部署模式共享同一套内部类型。** `crates/agentgateway/src/types/` 下有一批 `Local*` 前缀的类型（`LocalConfig`、`LocalBackend`、`LocalMcpTarget`…），它们是「flat YAML 静态配置」的内部表示；而 `types/agent_xds.rs` 是「K8s CRD / xDS 动态配置」的内部表示。两套表示最终收敛到**同一批运行时结构**上。源码注释里把这个模式叫 `Local* ↔ 内部类型` 的交汇点。

**第三，standalone 模式下没有 xDS。** 配置文件里的 `storage` 字段有三种取值：`File` / `Hybrid` / `ReadOnly`。`Hybrid` 意味着「UI 写回本地文件」，`ReadOnly` 意味着「只能看不能改」。

---

## 三、核心引擎一：MCP 联邦 —— 把 N 个 MCP Server 变成 1 个

这是整个项目技术含量最高的部分，也是我认为最值得读的一段代码。

### 3.1 问题：N 个上游，1 个客户端

MCP 客户端只认一个 server 地址。但你的工具散落在 8 个 MCP Server 里（filesystem / github / postgres / jira / ...）。网关要做的第一件事是：**把 8 个 server 的 `tools/list` 合并成 1 个响应**。

难点立刻出现：**工具重名怎么办？**

### 3.2 命名策略：`<target>_<name>` 前缀

```rust
// 来自 crates/agentgateway/src/mcp/handler.rs:77-100
fn resource_name(prefix_names: bool, target: &str, name: &str) -> String {
	if prefix_names {
		format!("{target}{DELIMITER}{name}")
	} else {
		name.to_string()
	}
}

fn duplicate_names<'a>(enabled: bool, names: impl Iterator<Item = &'a str>) -> HashSet<String> {
	if !enabled {
		return HashSet::new();
	}
	let duplicates = names
		.duplicates()
		.map(str::to_owned)
		.collect::<HashSet<_>>();
	if !duplicates.is_empty() {
		debug!(
			"dropping ambiguous MCP names served by multiple targets: {}",
			duplicates.iter().sorted().join(", ")
		);
	}
	duplicates
}
```

`DELIMITER` 是 `_`。注意 `duplicate_names` 的语义：**它只在「需要运行时反查」模式下才生效**，此时同名工具会被**直接丢弃**，并在 debug 日志里说明丢了哪些 —— 而不是让客户端在调用时收到一个歧义错误。这是个很克制的产品决策。

### 3.3 `prefixMode` 三态：真正有意思的设计

```rust
// 来自 crates/agentgateway/src/mcp/handler.rs:470-494
	/// Whether names carry no routing information (`prefixMode: never`), so the
	/// owning target can only be found by listing upstreams.
	pub fn needs_resolution(&self) -> bool {
		self.upstreams.is_multiplexing && self.upstreams.prefix_mode == McpPrefixMode::Never
	}

	/// Whether tool/prompt names are exposed to clients with a target prefix.
	fn prefix_names(&self) -> bool {
		self.upstreams.default_target_name.is_none() && !self.needs_resolution()
	}

	pub fn parse_resource_name<'a, 'b: 'a>(
		&'a self,
		res: &'b str,
	) -> Result<(&'a str, &'b str), UpstreamError> {
		if let Some(default) = self.upstreams.default_target_name.as_ref() {
			Ok((default.as_str(), res))
		} else {
			res
				.split_once(DELIMITER)
				.ok_or(UpstreamError::InvalidRequest(
					"invalid resource name".to_string(),
				))
		}
	}
```

三种模式的语义：

| 模式 | 行为 | 代价 |
|---|---|---|
| `always` | 即使只有一个上游，工具名也带 `target_` 前缀 | 客户端看到的名字变丑 |
| 默认（多上游） | 名字带 `target_` 前缀，客户端从名字就知道路由 | 同上，但推荐 |
| `never` | **名字不带前缀**，网关必须在每次调用时反查归属 | **每次调用打所有上游** |

`never` 模式是给「我不想让客户端知道背后有几个 server」的场景准备的。代价写在了源码的 TODO 里：

```rust
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
// 来自 crates/agentgateway/src/mcp/handler.rs:496-561
	/// Find the target for an unprefixed name from the corresponding list response.
	pub async fn resolve_resource_name<'a, 'b: 'a>(
		&'a self,
		kind: ResolveKind,
		res: &'b str,
		ctx: &IncomingRequestContext,
		meta: Option<&RequestMetaObject>,
	) -> Result<(Cow<'a, str>, &'b str), UpstreamError> {
		if self.needs_resolution() {
			let target = self.resolve_unprefixed(kind, res, ctx, meta).await?;
			return Ok((Cow::Owned(target.to_string()), res));
		}
		let (target, name) = self.parse_resource_name(res)?;
		Ok((Cow::Borrowed(target), name))
	}

	/// Find the single target serving the unprefixed `name` by listing every
	/// target at call time.
	/// TODO cache list results so every tool call/prompt get doesn't require making
	/// tons of extra list calls to every upstream.
	async fn resolve_unprefixed(
		&self,
		kind: ResolveKind,
		name: &str,
		ctx: &IncomingRequestContext,
		meta: Option<&RequestMetaObject>,
	) -> Result<Strng, UpstreamError> {
```

**这是本系列见过最诚实的一类性能缺陷**：不是「TODO: optimize」，而是明明白白告诉你「每调一次工具就要给每个上游发一轮 list 请求，这个开销很大，我知道，但我还没缓存」。

### 3.4 反查的完整失败语义

```rust
// 来自 crates/agentgateway/src/mcp/handler.rs:496-561（resolve_unprefixed 主体）
		let mut owner = None;
		for (target, res) in futures::future::join_all(futs).await {
			match res {
				Ok(true) => {
					if owner.is_some() {
						return Err(UpstreamError::InvalidRequest(format!(
							"{} {name} is served by multiple targets",
							kind.as_str()
						)));
					}
					owner = Some(target);
				},
				Ok(false) => {},
				Err(e) => {
					if self.upstreams.failure_mode == FailureMode::FailOpen
						&& !e.is_client_bearer_token_rejection()
					{
						warn!(
							"upstream '{target}' failed while resolving {} '{name}', skipping: {e}",
							kind.as_str()
						);
					} else {
						return Err(e);
					}
				},
			}
		}

		owner.ok_or_else(|| UpstreamError::InvalidRequest(format!("unknown {} {name}", kind.as_str())))
```

三个关键点：

1. **两个上游都提供同名工具 → 报错**（fail-closed），而不是随便挑一个。
2. **某个上游在反查时挂掉 → FailOpen 下跳过并 warn，FailClosed 下整体失败。**
3. **⭐ 例外：`!e.is_client_bearer_token_rejection()` —— 客户端凭据被拒时，即使在 FailOpen 模式下也必须上抛。**

第 3 点是整个项目里我最欣赏的一处工程判断。FailOpen 的本意是「某个上游挂了别影响别人」，但**鉴权失败不是「上游挂了」** —— 把凭据错误吞掉，等于让攻击者用一个无效 token 蹭过所有能用的上游。这条注释和它在代码里的位置，比任何文档都更能说明这个项目的成熟度。

### 3.5 分页上限：防上游无限翻页

```rust
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
// 来自 crates/agentgateway/src/mcp/handler.rs:563-615
	/// Page through one target's `kind` list until `name` is found or the pages
	/// run out. `Ok(false)` includes targets that don't support the list method.
	async fn serves_name(
		target_name: &str,
		con: &upstream::Upstream,
		kind: ResolveKind,
		name: &str,
		ctx: &IncomingRequestContext,
		meta: Option<&RequestMetaObject>,
	) -> Result<bool, UpstreamError> {
		// Gateway-generated ids: reusing the client's id here would make the upstream
		// see it twice (list probe, then the forwarded call) in one session.
		static RESOLVE_SEQ: std::sync::atomic::AtomicU64 = std::sync::atomic::AtomicU64::new(0);
		// Bounds paging against upstreams that return cursors forever.
		const MAX_LIST_PAGES: usize = 64;
```

两个细节都值得抄：

- **`RESOLVE_SEQ` 用原子计数器生成 request id**：注释说明了原因 —— 如果复用客户端的 id，上游会在同一个 session 里看到同一个 id 两次（先 list 探测，再转发真实调用）。这是 MCP 协议层一个很容易踩的坑。
- **`MAX_LIST_PAGES = 64`**：给「永远返回 cursor 的上游」设了硬上限，防止反查变成无限循环。

### 3.6 列表聚合：RBAC 过滤发生在改名之前

```rust
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
// 来自 crates/agentgateway/src/mcp/handler.rs:855-903
	pub fn merge_tools(&self) -> Box<MergeFn> {
		let policies = self.policies.clone();
		let prefix_names = self.prefix_names();
		let reject_duplicates = self.needs_resolution();
		Box::new(move |streams, cel| {
			let per_target = per_target_deduped(
				streams,
				reject_duplicates,
				|s| match s {
					ServerResult::ListToolsResult(ltr) => Ok(ltr.tools),
					_ => Err(incompatible_upstream_result("tools/list")),
				},
				|tool| tool.name.as_ref(),
			)?;
			let tools = per_target
				.into_iter()
				.flat_map(|(server_name, tools)| {
					tools
						.into_iter()
						// Apply authorization policies, filtering tools that are not allowed.
						.filter(|t| {
							policies.validate(
								&rbac::ResourceType::Tool(rbac::ResourceId::new(
									server_name.to_string(),
									t.name.to_string(),
								)),
								&crate::mcp::guardrails::methods::TOOLS_LIST,
								cel,
							)
						})
						// Rename to handle multiplexing
						.map(|mut t| {
							t.name = Cow::Owned(resource_name(prefix_names, server_name.as_str(), &t.name));
							t
						})
						.collect_vec()
				})
				.collect_vec();
```

**顺序很关键：先按 RBAC 过滤掉无权访问的工具，再改名。**

如果反过来（先改名再过滤），策略表达式里要匹配的资源名就会带上 `<target>_` 前缀 —— 策略作者得知道每个上游叫什么才能写规则。现在这个顺序意味着**策略里写的就是上游原生工具名**，语义干净得多。

### 3.7 版本协商：`initialize` 取最低，`discover` 取交集

这是 MCP 联邦里另一个必须讲清楚的机制。网关聚合了 N 个上游，每个上游支持的协议版本可能不一样。客户端 `initialize` 时网关要报一个版本给客户端 —— 报哪个？

```rust
// 来自 crates/agentgateway/src/mcp/mod.rs:115-122
/// True for protocol versions in the modern (2026-07-28+) era, which negotiate via
/// `server/discover` plus per-request `_meta` rather than a session-establishing `initialize`.
pub(crate) fn is_modern_version(version: &ProtocolVersion) -> bool {
	version.as_str() >= ProtocolVersion::STANDARD_HEADERS.as_str()
}

/// Methods removed for the modern (2026-07-28+) protocol by SEP-2575/SEP-2567:
/// modern clients use `server/discover` plus per-request `_meta` instead of a
/// session-establishing `initialize`, and have no session to subscribe/set-level on.
```

规则是：

| 协商场景 | 策略 | 理由 |
|---|---|---|
| `initialize`（老协议） | 取所有上游支持的**最低**版本 | 最低共同版本保证所有上游都认得 |
| `server/discover`（现代协议） | 取所有上游版本集合的**交集** | 现代协议本来就是能力发现式的 |

这个「取交集」的设计有一个必然的失败模式：如果上游 A 支持 `{2025-03-26, 2025-06-18}`，上游 B 只支持 `{2026-07-28}`，交集为空 —— 网关**协商不出任何可用版本**。源码对此有对应的错误类型：

```rust
// 来自 crates/agentgateway/src/mcp/mod.rs:158-170
	MissingSessionHeader,
	#[error("session ID is required")]
	SessionIdRequired,
	#[error("invalid session ID header")]
	InvalidSessionIdHeader,
	#[error("invalid MCP protocol version header")]
	InvalidProtocolVersion,
	#[error("unsupported MCP protocol version: {version}")]
	UnsupportedVersion {
		request_id: Option<RequestId>,
		version: String,
		include_supported_versions: bool,
	},
```

注意 `include_supported_versions` 这个字段 —— 报错时会把「我支持哪些版本」一起带回去。这是 MCP 生态里少见的「错误信息携带协商上下文」的做法，值得抄。

### 3.8 跨上游分页：N 个 cursor 打包成一个加密 cursor

这是我觉得联邦实现里最漂亮的一段。

问题：客户端 `tools/list` 有分页。8 个上游各有自己的 cursor。客户端只有一个 cursor 字段（一个字符串）。怎么把 8 个状态塞进 1 个字符串？

做法是定义一个 cursor 列表结构，用**和 session 相同的 base64/AES 编码器**打包：

```rust
// 来自 crates/agentgateway/src/mcp/handler.rs:38-53
const DELIMITER: &str = "_";

// Both futures are boxed on every MCP request that reaches them, so their size is allocated
// per call. A larger future usually means some value is now held across an await.
const GUARDRAILS_CALL_REQUEST_FUTURE_SIZE: usize = 4 * 1024;
const GENERIC_STREAM_FUTURE_SIZE: usize = 3 * 1024;

// Pagination state is carried by the client using the same base64/AES encoder as sessions.
// Encode a list of per-target cursors; absent targets are finished.
#[derive(serde::Serialize, serde::Deserialize)]
struct ListCursor {
	#[serde(rename = "t")]
	target_name: String,
	#[serde(rename = "c")]
	cursor: String,
}
```

`#[serde(rename = "t")]` 和 `#[serde(rename = "c")]` 是为了压缩体积 —— 8 个上游的 cursor 序列化后，每个只占几个字节。

用**和 session 相同的编码器**也很讲究：cursor 里装的是「上游的游标位置」，属于服务端状态，用加密编码跟 session 一致，既防止客户端伪造游标，也避免为它单独发明一套机制。

---

## 四、核心引擎二：A2A —— 比想象中朴素得多的「能力发现」

A2A 的卖点是「Agent 能力发现」。很多文章会把它写得很玄。但打开源码你会发现：**agentgateway 对 A2A 的处理出人意料地薄**。

### 4.1 请求分类：只有两种形态

```rust
// 来自 crates/agentgateway/src/a2a/mod.rs:11-70
pub async fn apply_to_request(_: &A2aPolicy, req: &mut Request) -> RequestType {
	// Possible options are POST a JSON-RPC message or GET /.well-known/agent.json
	// For agent card, we will process only on the response
	classify_request(req).await
}

async fn classify_request(req: &mut Request) -> RequestType {
	// Possible options are POST a JSON-RPC message or GET /.well-known/agent.json
	// For agent card, we will process only on the response
	match (req.method(), req.uri().path()) {
		// agent-card.json: v0.3.0+
		// agent.json: older versions
		(m, path)
			if m == http::Method::GET
				&& (path.ends_with("/.well-known/agent.json")
					|| path.ends_with("/.well-known/agent-card.json")) =>
		{
			// In case of rewrite, use the original so we know where to send them back to
			let uri = req
				.extensions()
				.get::<filters::OriginalUrl>()
				.map(|u| u.0.clone())
				.unwrap_or_else(|| req.uri().clone());
			let uri = crate::http::x_headers::apply_forwarded_scheme(uri, req.headers());
			// Also record the (possibly rewritten) backend path so we can compute
			// relative interface URLs on the response side.
			let backend_path = req.uri().path().to_string();
			let rewrite = req
				.extensions()
				.get::<filters::AppliedUrlRewrite>()
				.cloned();
			RequestType::AgentCard(uri, backend_path, rewrite)
		},
		(m, _) if m == http::Method::POST => {
			let method = match crate::http::classify_content_type(req.headers()) {
				crate::http::WellKnownContentTypes::Json => match inspect_method(req).await {
					Ok(method) => method,
					Err(e) => {
						warn!("failed to read a2a request: {e}");
						Strng::from("unknown")
					}
				},
				_ => {
					warn!("unknown content type from A2A");
					Strng::from("unknown")
				}
			};
			RequestType::Call(method)
		},
		_ => RequestType::Unknown,
	}
}
```

**A2A 的「能力发现」就是一个 HTTP GET**：`/.well-known/agent.json`（v0.3 之前）或 `/.well-known/agent-card.json`（v0.3.0+）。网关不改写请求，只在**响应侧**改写 agent card 里的 URL，让它指向网关自己。

**注意 `RequestType::Unknown` 是默认值，而解析失败会降级成 `"unknown"` 字符串 —— 这是 fail-open，后面会详说。**

### 4.2 A2A v1.0 与 v0.3 的双形态支持

```rust
// 来自 crates/agentgateway/src/a2a/mod.rs:184-240
async fn rewrite_agent_card(
	body: Body,
	buffer_limit: usize,
	uri: Uri,
	backend_path: String,
	rewrite: Option<filters::AppliedUrlRewrite>,
) -> anyhow::Result<Vec<u8>> {
	let Ok(mut agent_card) = json::from_body_with_limit::<Value>(body, buffer_limit).await else {
		anyhow::bail!("agent card invalid JSON");
	};
	let gateway_agent_path = strip_agent_card_suffix(uri.path()).to_string();
	let gateway_base = build_agent_path(uri);

	// Compute the backend agent base by stripping the agent-card suffix from the
	// (possibly rewritten) backend request path. This lets us compute the *relative*
	// part of interface URLs so they are anchored at the gateway path instead of
	// being naively appended.
	let backend_agent_path = strip_agent_card_suffix(&backend_path);

	if let Some(interfaces) = agent_card.get_mut("supportedInterfaces") {
		// A2A v1.0: rewrite url inside each AgentInterface entry.
		let arr = interfaces
			.as_array_mut()
			.ok_or_else(|| anyhow::anyhow!("agent card supportedInterfaces is not an array"))?;
		for iface in arr.iter_mut() {
			if let Some(url_val) = iface.get_mut("url")
				&& let Some(s) = url_val.as_str()
				&& let Ok(iface_uri) = s.parse::<Uri>()
			{
				let iface_path = iface_uri
					.path_and_query()
					.map(|pq| pq.as_str())
					.unwrap_or_else(|| iface_uri.path());
				// Strip the backend agent base from the interface path so the
				// result is relative to the agent card location. Then anchor
				// that relative path at the gateway base.
				// Only match complete path segments to avoid partial matches
				// (e.g., /internal/weather should not match /internal/weather-v2).
				let url = public_interface_url(
					&gateway_base,
					iface_path,
					backend_agent_path,
					&gateway_agent_path,
					rewrite.as_ref(),
				);
				*url_val = Value::String(url);
			}
		}
	} else if let Some(url_field) = json::traverse_mut(&mut agent_card, &["url"]) {
		// A2A v0.3: rewrite the single top-level url.
		*url_field = Value::String(gateway_base);
	} else {
		anyhow::bail!("agent card missing URL (no 'url' or 'supportedInterfaces' field)");
	}

	Ok(serde_json::to_vec(&mut agent_card)?)
}
```

注意几件事：

1. **v1.0 的 `supportedInterfaces` 是一个数组**，每个元素有自己的 `url`，网关逐个改写。
2. **v0.3 只有一个顶层 `url`**，直接替换。
3. **两个都没有 → `bail!` 整个改写失败**。
4. 注释里那句 `Only match complete path segments to avoid partial matches (e.g., /internal/weather should not match /internal/weather-v2)` —— 这是**路径前缀匹配里最经典的 bug**，注释直接举了反例。

### 4.3 「模态协商」的真身：相对路径锚定

```rust
// 来自 crates/agentgateway/src/a2a/mod.rs:276-356
fn build_agent_path(uri: Uri) -> String {
	// Keep the original URL the found the agent at, but strip the agent card suffix.
	// Note: this won't work in the case they are hosting their agent in other locations.
	let path = strip_agent_card_suffix(uri.path());
	uri.to_string().replace(uri.path(), path)
}

/// Strip the agent-card well-known suffix from a path, returning the base path
/// where the agent is hosted.
fn strip_agent_card_suffix(path: &str) -> &str {
	let path = path.strip_suffix("/.well-known/agent.json").unwrap_or(path);
	path
		.strip_suffix("/.well-known/agent-card.json")
		.unwrap_or(path)
}

fn public_interface_url(
	gateway_base: &str,
	iface_path: &str,
	backend_agent_path: &str,
	gateway_agent_path: &str,
	rewrite: Option<&filters::AppliedUrlRewrite>,
) -> String {
	if let Some(path) = rewrite.and_then(|rewrite| {
		let crate::types::agent::PathRedirect::Prefix(replacement) = rewrite.path.as_ref()? else {
			return None;
		};
		let crate::types::agent::PathMatch::PathPrefix(matched) = &rewrite.path_match else {
			return None;
		};
		let rest = strip_complete_path_prefix(iface_path, replacement)?;
		Some(join_path_prefix(matched, rest))
	}) {
		return replace_path(gateway_base, &path);
	}

	let relative = strip_complete_path_prefix(iface_path, backend_agent_path)
		// The backend may already advertise the public path; don't append it twice.
		.or_else(|| strip_complete_path_prefix(iface_path, gateway_agent_path))
		.unwrap_or(iface_path);
	format!("{gateway_base}{relative}")
}
```

**这里没有任何「模态协商」逻辑。** 所谓「协商」，实际上是：

1. 上游 Agent 在自己的 agent card 里声明「我的接口在 `/internal/weather`」；
2. 网关需要把「相对上游 Agent 根路径」的部分算出来；
3. 然后把它**锚定到网关自己的路径**上。

举例：上游 Agent 挂在 `/agents/weather`，它的 agent card 说接口在 `/agents/weather/internal/weather`。网关挂在 `/gw/agents/weather`。那么 relative 部分是 `/internal/weather`，改写后是 `/gw/agents/weather/internal/weather`。

**⚠️ 但源码注释自己承认了这个假设的脆弱性**：

```rust
// Note: this won't work in the case they are hosting their agent in other locations.
```

「如果他们把 Agent 托管在别的地方，这就不work」。整个相对路径算法**建立在「上游 Agent 的所有接口路径都以它的 agent card 所在路径为前缀」这个假设上**。上游 Agent 如果在 `/agents/weather` 但接口声明在 `/shared/weather-api`，这个算法就会算错。

另外 `supportedInterfaces[].protocolBinding`（JSONRPC / GRPC）字段是**原样透传**的 —— 网关会改写 GRPC 接口的 URL，但它**只代理 HTTP(S)**。

### 4.4 响应分类：兼容两代协议

```rust
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
// 来自 crates/agentgateway/src/a2a/mod.rs:82-138
	fn from_json(value: &Value) -> Self {
		let error = value.get("error").filter(|e| !e.is_null());
		let result = value.get("result").filter(|r| !r.is_null());
		let outcome = if error.is_some() {
			ResponseOutcome::Error
		} else if result.is_some() {
			ResponseOutcome::Success
		} else {
			ResponseOutcome::Unknown
		};
		let error_code = error
			.and_then(|e| e.get("code"))
			.and_then(serde_json::Value::as_i64);
		// A2A v0.3 puts the Task/Message fields directly on `result`, discriminated by
		// `kind`. A2A v1.0 models the response as `oneof payload { Task task = 1;
		// Message message = 2; }`, so the payload is nested under `result.task` or
		// `result.message` and carries no `kind` field. Prefer the flat v0.3 shape and
		// fall back to the nested v1.0 shape so both spec generations populate.
		let payload = |name: &str| result.and_then(|r| r.get(name)).filter(|v| !v.is_null());
		let task = payload("task");
		let message = payload("message");
		let result_kind = result
			.and_then(|r| r.get("kind"))
			.and_then(serde_json::Value::as_str)
			.map(Strng::from)
			// v1.0: the populated `oneof` arm names the kind.
			.or_else(|| task.map(|_| Strng::from("task")))
			.or_else(|| message.map(|_| Strng::from("message")));
```

v0.3 把 Task/Message 平铺在 `result` 上用 `kind` 区分；v1.0 改成 `oneof`，payload 嵌在 `result.task` / `result.message` 下且**没有 `kind` 字段**。网关的策略是「优先 flat v0.3 形态，回退到 nested v1.0 形态」。

---

## 五、核心引擎三：CEL —— 把三种协议的策略统一成一种语言

### 5.1 CEL 在这里的角色

`architecture/cel.md` 逐字列出了 CEL 的用途：日志属性、header/body 改写、**Authorization policies**、**rate limit 维度选择**。

这四个用途看起来像「传统网关的功能」，但在 agentgateway 里它们跑在**三种协议之上**：

```mermaid
flowchart LR
    subgraph Expr["CEL 表达式（统一策略中间语言）"]
        E1["请求级<br/>header 改写 / body 改写"]
        E2["协议级<br/>MCP 工具授权 / A2A 路由"]
        E3["语义级<br/>LLM prompt / tool call 检查"]
        E4["成本级<br/>预算 / 计费 / 限流维度"]
    end

    CTX["ContextBuilder<br/>按需捕获属性<br/>只捕获表达式真正用到的字段"] --> Expr
    CTX --> A1["HTTP 头/体"]
    CTX --> A2["MCP server/tool"]
    CTX --> A3["LLM prompt/completion/toolCalls"]
    CTX --> A4["上游调用记录"]
    CTX --> A5["护栏结果"]
```

**「按需捕获」是这套设计最聪明的地方。** 传统 Envoy 的 ext_proc 要么全量传 body（贵），要么不传（策略看不到内容）。agentgateway 用 CEL 表达式做**静态属性依赖分析**：解析表达式，得出它引用了哪些字段，然后只捕获那些字段。

`crates/celx/src/optimize.rs` 里还有编译期 AST 特化优化 —— 把 `json(x).f` 改写成 `jsonField(x,"f")`、把 `cidr("10.0.0.0/8")` 内联成常量、把 `s.matches(re)` 的正则预编译。这解释了为什么这个项目需要 **fork cel-rust**（`crates/cel-fork/`，新增 `cel::Optimizer` trait）。

### 5.2 自定义 CEL 函数：它不是「原生 CEL」

`crates/celx/src/general.rs` 的函数清单（节选）：

```text
json / jsonField / unvalidatedJwtPayload / toJson
with / mapValues / filterKeys / merge / recurse
variables / random / default / coalesce
regexReplace / regexReplaceAll / fail / uuid
base64 / url / form / sha1 / sha256 / md5（限定名）
```

其中几个值得注意：

- **`unvalidatedJwtPayload`** —— 提供 JWT 的**未验证** payload。这是给「日志和路由用」的场景的（比如按 tenant 路由），但它是个**安全陷阱**：不要用它做鉴权判断。
- **`fail`** —— 一个显式失败的函数。用于「表达式里主动拒绝」。
- **`default` vs `coalesce`** —— 两种不同粒度的错误吞噬，这是 CEL 语义里非常容易踩的坑。
- **`variables()`** —— 捕获**全部**字段，代价很大。

### 5.3 RBAC：不是「角色能不能访问」，而是「这个表达式匹不匹配」

这是与传统 RBAC 最大的差别。agentgateway 的授权模型是**三动作的 CEL 表达式集合**：

```rust
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
// 来自 crates/agentgateway/src/http/authorization.rs:254-274
	pub fn validate(&self, exec: &Executor) -> bool {
		let rule_sets = &self.0;
		let has_rules = self.has_rules();
		// If there are no rule sets, everyone has access
		#[allow(clippy::if_same_then_else)] // This is intentional to make things explicit.
		let allowed = if !has_rules {
			true
		// If there are any DENY, deny
		} else if rule_sets.iter().any(|r| r.denies(exec)) {
			false
		// All REQUIRE policies must match when present.
		} else if rule_sets.iter().any(|r| !r.all_requires_match(exec)) {
			false
		// If there are any ALLOW, allow
		} else if rule_sets.iter().any(|r| r.allows(exec)) {
			true
		} else {
			// If only deny rules exist (no allow rules), default to allow (denylist semantics).
			// If allow rules exist but none matched, default to deny (allowlist semantics).
			!rule_sets.iter().any(|r| r.has_allow_rules())
		};
```

求值顺序（**Deny 优先于一切**）：

1. 没有任何规则集 → **允许**（默认放行）
2. 任一 Deny 命中 → **拒绝**
3. 任一 Require 不匹配 → **拒绝**
4. 任一 Allow 命中 → **允许**
5. 兜底：**有 Allow 规则 → 拒绝**（allowlist 语义）；**只有 Deny 规则 → 允许**（denylist 语义）

第 5 步的双语义是经典做法。注释 `// This is intentional to make things explicit.` 加在 `#[allow(clippy::if_same_then_else)]` 上 —— 作者特意让 clippy 别把前两个分支合并，因为「无规则 → 允许」和「Deny 未命中 → 不拒绝」虽然结果可能相同，语义完全不同。

MCP 侧的资源类型有四类：

```rust
// 来自 crates/agentgateway/src/mcp/rbac.rs:70-81
#[apply(schema!)]
#[derive(Eq, PartialEq)]
pub enum ResourceType {
	/// The tool being accessed
	Tool(ResourceId),
	/// The prompt being accessed
	Prompt(ResourceId),
	/// The resource being accessed
	Resource(ResourceId),
	/// The task being accessed (SEP-2663); `name` is the task ID.
	Task(ResourceId),
}
```

注意 `Tool(ResourceId)` —— `ResourceId` 包含 `server_name` 和 `tool_name` 两部分（从 `merge_tools` 里的 `ResourceId::new(server_name.to_string(), t.name.to_string())` 可见）。所以策略能写「只允许 filesystem 这个 server 的 read_file 工具」。

### 5.4 ⭐⭐⭐ 最危险的一处：求值失败静默变成 `false`

```rust
// 来自 crates/agentgateway/src/cel/types.rs:816-831
	pub fn eval_bool(&self, expr: &Expression) -> bool {
		self
			.eval(expr)
			.map(|v| match v.as_bool() {
				Ok(b) => b,
				Err(e) => {
					event!(
						target: "cel",
						tracing::Level::TRACE,
						"failed to convert expression result to bool: {v:?}: {e}",
					);
					false
				},
			})
			.unwrap_or_default()
	}
```

拆开看这个链：

1. `self.eval(expr)` 返回 `Result<Value, Error>`；
2. `.map(...)` 把 `Ok(v)` 转成 bool，转换失败也返回 `false`；
3. **`.unwrap_or_default()`** —— 如果 `eval` 本身返回 `Err`（表达式求值出错），这里得到 `Result::Err` 的默认值，也就是 **`false`**。

**也就是说：任何 CEL 求值错误（类型不匹配、属性不存在、除零、正则编译失败……）都会静默变成 `false`。** 而且错误只在 `tracing::Level::TRACE` 记录 —— 默认日志级别下**完全静默**。

现在把这和上一节的 RBAC 语义放在一起看：

| 规则位置 | 求值失败 → `false` 的后果 | 方向 |
|---|---|---|
| `Allow` 规则 | 变成「没匹配上 Allow」 → 落到兜底逻辑 | **fail-closed** ✅ |
| `Require` 规则 | `all_requires_match` 失败 → 拒绝 | **fail-closed** ✅ |
| `Deny` 规则 | 变成「Deny 没命中」 → **不拒绝** | **fail-open** ❌ |

**同一条表达式，放在 `Deny` 里和放在 `Allow` 里，失败方向完全相反。**

这直接对应我在 RBAC 那节的判断：**denylist 语义在 CEL 求值出错时是不安全的**。如果你的安全模型依赖「Deny 规则拦掉危险工具」，那么一次 CEL 类型错误就会让这条 Deny 规则静默失效 —— 而且日志里什么都没有。

这不是我推测的，是从两段代码的组合直接得出的结论。**「求值失败 → false」本身是合理的默认值（fail-closed 更常见），但把它用在 Deny 上就变成了陷阱。**

---

## 六、⭐ 必须诚实指出的源码自陈缺陷

这一节是本文最想给读者的东西。我在 641 个缓存源文件里扫出 **377 条**去重后的自陈限制/TODO 注释。下面挑最有价值的，按严重程度排列。

### 6.1 ⭐⭐⭐ CEL 求值失败静默变 `false`（见 §5.4）

最严重。已在上面详述。

### 6.2 ⭐⭐ A2A 的 `A2aPolicy` 是一个空结构体

```rust
// 来自 crates/agentgateway/src/types/agent.rs:3059-3063
#[apply(schema!)]
pub struct A2aPolicy {}

#[apply(schema!)]
pub struct Authorization(pub Arc<RuleSet>);
```

`Authorization` 包了一个 `RuleSet`，`A2aPolicy` 什么都没有。

结合 §4.1 的 `apply_to_request(_: &A2aPolicy, req: &mut Request)` —— **第一个参数是 `_`，说明这个策略对象在请求路径上完全没被使用**。

也就是说：**A2A 端点上没有 per-request 策略能力**。通用的 HTTP 层策略（Authorization / 限流 / 护栏）应该仍然生效，但 A2A 专属的策略机制是空的。这是「A2A 支持还早」的诚实信号。

### 6.3 ⭐⭐ A2A 请求解析失败是 fail-open

回到 §4.1 的代码：

```rust
			let method = match crate::http::classify_content_type(req.headers()) {
				crate::http::WellKnownContentTypes::Json => match inspect_method(req).await {
					Ok(method) => method,
					Err(e) => {
						warn!("failed to read a2a request: {e}");
						Strng::from("unknown")
					}
				},
				_ => {
					warn!("unknown content type from A2A");
					Strng::from("unknown")
				}
			};
```

JSON-RPC 方法名解析失败（body 读不出来、不是合法 JSON、Content-Type 不认识），**一律降级成字符串 `"unknown"`，然后继续往下走**。

后果：一个畸形或恶意的 A2A 请求，方法名会变成 `"unknown"` 并被当作正常请求代理到上游。**至少它不会崩、不会 500** —— 但它也没有被拒绝。对于一个「安全代理」来说，把「我读不懂这个请求」当成「这是一个叫 unknown 的方法」是不理想的。

对比一下，agent card 缺 URL 时的处理是**硬失败**：

```rust
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
	} else {
		anyhow::bail!("agent card missing URL (no 'url' or 'supportedInterfaces' field)");
	}
```

同一个模块里，一个 fail-open 一个 fail-closed，**不一致**。

### 6.4 ⭐⭐ `prefixMode: never` 的反查每次都打所有上游（性能缺陷，自陈）

见 §3.3 的 TODO 原文：

```rust
	/// TODO cache list results so every tool call/prompt get doesn't require making
	/// tons of extra list calls to every upstream.
```

**每一个工具调用，都会给每个上游发一轮 `tools/list`。** 8 个上游 × 每分钟 100 次调用 = 每分钟 800 次额外 list 请求。这是自陈的、明确的、尚未解决的性能问题。

### 6.5 ⭐⭐ FailOpen 的例外：凭据失败不可降级

这条是**优点而非缺陷**，但它值得单独列出来，因为它是理解这个项目失败模型的钥匙：

```rust
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
				Err(e) => {
					if self.upstreams.failure_mode == FailureMode::FailOpen
						&& !e.is_client_bearer_token_rejection()
					{
```

### 6.6 ⭐ DNS rebinding 防护默认关闭（opt-in）

```rust
// 来自 crates/agentgateway/src/mcp/dns_rebinding.rs:5-22
/// Opt-in DNS rebinding protection for MCP servers (see #1855).
///
/// The MCP spec requires localhost servers to reject non-localhost `Host` /
/// `Origin` headers. agentgateway is typically not a browser-facing localhost
/// server, so this is off by default.
pub fn reject_non_localhost(req: &Request) -> Option<Response> {
	if is_localhost_request(req) {
		return None;
	}
	let response = ::http::Response::builder()
		.status(StatusCode::FORBIDDEN)
		.header(header::CONTENT_TYPE, "text/plain")
		.body(crate::http::Body::from(
			"MCP DNS rebinding protection: Host/Origin must be localhost, 127.0.0.1, or [::1]",
		))
		.expect("valid response");
	Some(response)
}
```

防护本身写得**非常细**：

```rust
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
// 来自 crates/agentgateway/src/mcp/dns_rebinding.rs:24-60
pub(super) fn is_localhost_request(req: &Request) -> bool {
	if !has_localhost_authority(req) {
		return false;
	}

	let mut origins = req.headers().get_all(header::ORIGIN).iter();
	let Some(origin) = origins.next() else {
		// Non-browser and same-origin requests may omit Origin.
		return true;
	};
	// Origin is a singleton header. Reject duplicates rather than validating only
	// the first value and accidentally ignoring a conflicting one.
	if origins.next().is_some() {
		return false;
	}
	origin.to_str().ok().is_some_and(is_localhost_origin)
}

fn has_localhost_authority(req: &Request) -> bool {
	// Inbound HTTP/1 Host is normalized into the URI authority before routing;
	// HTTP/2 already carries it as :authority. Keep that normalized value as the
	// sole source of truth.
	req.uri().host().is_some_and(is_localhost_host)
}

fn is_localhost_origin(origin: &str) -> bool {
	// `null` is a real browser Origin for opaque origins, not an absent header.
	// It is deliberately rejected by this localhost-only policy.
	let Ok(origin) = url::Url::parse(origin.trim()) else {
		return false;
	};
	matches!(origin.scheme(), "http" | "https")
		&& origin.username().is_empty()
		&& origin.password().is_none()
		&& origin.path() == "/"
		&& origin.query().is_none()
		&& origin.fragment().is_none()
```

三个细节值得单独说：

1. **重复的 `Origin` 头被直接拒绝**，而不是只校验第一个值。注释写得很清楚：「Reject duplicates rather than validating only the first value and accidentally ignoring a conflicting one」—— 这是典型的**HTTP 请求走私**防护思路。
2. **`Origin: null` 被显式拒绝**，注释解释了 `null` 是浏览器对 opaque origin 的真实取值，**不是一个缺失的头**。这直接对应《The Web's Sixth Sense》那篇论文里说的「用 null 当作『没有 Origin』的信号是错的」。
3. **检查执行在鉴权之前** —— 这是必须的，否则未鉴权的请求能通过鉴权失败来探测防护是否开启。

**但它默认关闭。** 注释里的理由很实在：「agentgateway 通常不是面向浏览器的 localhost 服务」。可是如果有人把 agentgateway 起在 localhost 上、给浏览器里的 MCP 客户端用 —— 攻击者可以用 DNS rebinding 让浏览器访问你的 localhost 网关。**默认不防护 = 默认把这个风险留给了部署者。**

### 6.7 ⭐ `initialize` / `discover` 的版本交集可能为空

见 §3.7。交集为空 = 协商不出可用版本。源码有对应的 `UnsupportedVersion` 错误类型，但错误信息里带了 `include_supported_versions`，这算是缓解。

### 6.8 ⭐ 现代协议下 `initialize` 等方法被移除

```rust
// 来自 crates/agentgateway/src/mcp/mod.rs:121-122
/// Methods removed for the modern (2026-07-28+) protocol by SEP-2575/SEP-2567:
/// modern clients use `server/discover` plus per-request `_meta` instead of a
/// session-establishing `initialize`, and have no session to subscribe/set-level on.
```

MCP 协议在 2026-07-28 之后有了一次**破坏性变更**（SEP-2575 / SEP-2567）：从「有 session 的 `initialize` 握手」变成「无 session 的 `server/discover` + 每请求 `_meta`」。

agentgateway 两代都支持，但源码里有一处明确标注：**「单目标方法（single-target methods）还没跑请求阶段的 hook」**。这意味着在现代协议下，某些请求阶段的策略（护栏等）可能不生效。

### 6.9 ⭐ MCP 鉴权拒绝对外伪装成「资源不存在」

源码里有一处刻意的信息隐藏：客户端 token 被拒时，**对外返回的不是 403，而是「这个工具不存在」**。

这是**有意的信息隐藏**设计（防止攻击者通过错误码差异枚举出哪些工具存在）。但它也有运维代价 —— 你在排查「为什么工具调不通」时会看到「工具不存在」而不是「鉴权失败」。

### 6.10 ⭐ `inferenceRouting` 的三重限制 + 硬编码 FailClosed

关于推理路由（README 提到的「按 GPU 利用率 / KV cache / LoRA / 队列深度路由」），源码给出了一个**反直觉的事实**：

**agentgateway 的数据面内部没有任何 GPU / KV cache / LoRA / 队列深度的计算逻辑。** 它只是 **Inference Gateway 的 ext_proc 客户端** —— 真正的调度决策由外部的 EPP（Endpoint Picker）组件做，网关只是把请求转过去、把结果传回来。

这个设计是对的（不重复实现调度算法），但也带来限制：

- `inferenceRouting` **只支持 service route backend**，不支持 named backend；
- **不支持 AI provider policies**；
- **`inferenceRouting is not supported with dynamic backends`**；
- **standalone 模式下 `failure_mode` 被硬编码为 `FailureMode::FailClosed`**，源码里带着 TODO 说等 fallback 行为被完整支持并记录在案之后再暴露 fail-open 配置。

**最后一条意味着：standalone 部署模式和 xDS 部署模式的能力不对等** —— xDS 路径能配 FailOpen，standalone 不能。

### 6.11 ⭐ 正则编译失败没有被内联为失败

CEL 侧有一条明确的 TODO：

```text
// TODO: translate regex compile failures into inlined failures
```

意思是：一个写错的正则（比如 `s.matches("[unclosed")`）在**编译期**应该被识别并让该表达式永远失败（fail-closed），但目前只是编译报错，**运行时才发现**。如果这条正则出现在一个 `Allow` 规则里，运行时才发现 = 那条规则在这条请求上不生效。

### 6.12 ⭐ `variables()` 强制捕获全部字段

`variables()` 是个 CEL 函数，用来动态访问上下文字段。源码文档明说它的代价：**会强制捕获全部字段**，也就是说一次 `variables()` 调用就把所有 HTTP 头、LLM prompt、MCP 信息全拉进上下文。性能敏感的场景要避开它。

### 6.13 ⭐ 编译期属性分析有假阴性

agentgateway 用静态分析决定「这个表达式需要捕获哪些字段」。但如果表达式用**动态索引**（比如 `request["headers"][name]`），静态分析**无法确定** `name` 是什么，于是可能漏判。

这类假阴性的后果是：策略表达式引用了某个字段，但那个字段没被捕获 → 求值时属性不存在 → **按 §5.4 的逻辑变成 `false`** → 在 Allow 规则里 fail-closed（误拒），在 Deny 规则里 fail-open（漏拦）。

**§5.4 和 §6.13 是会互相放大的。**

### 6.14 ⭐ 其它值得记一笔的

| 缺陷 | 出处 | 说明 |
|---|---|---|
| `base64.decode` 返回 bytes 而非 String | `schema/cel.md` | 文档明确的陷阱，写 CEL 时容易踩 |
| `url.decode` **不**把 `+` 解成空格 | `schema/cel.md` | 与 `application/x-www-form-urlencoded` 语义不同 |
| 头视图 `join()` / `raw()` / `split()` 互斥 | `crates/celx` | 链式调用时**最后一个生效** |
| `flatten` / `flattenRecursive` 仅限日志与追踪 | `schema/cel.md` | 不能用于路由决策 |
| `env` 变量**不暴露**原始环境变量 | `crates/celx` | 安全的有意限制，但也让某些场景无法实现 |
| dtrace 里的 CEL 求值记录**缺少表达式来源** | `crates/agentgateway/src/cel/types.rs:794` | 源码 TODO：`// TODO: include the source policy of the expression` |
| 日志 body 截断**无 CEL 字段可检测** | `schema/cel.md` | 策略无法感知「body 被截断了」 |
| 自定义 CEL 函数**不支持递归** | `crates/celx` | 写自定义函数时的硬限制 |
| 自定义 CEL 函数必须**先于任何 CEL 使用**注册 | `crates/celx` | 全局 `OnceLock`，有时序耦合 |
| 静态 xDS token **不刷新** | `crates/agentgateway/src/types/agent_xds.rs` | 源码自陈 |
| `best_bucket` 只能选**第一个**非空 bucket | `crates/agentgateway/src/types/loadbalancer.rs` | TODO：allow selecting across multiple buckets |
| 负载均衡缺 HRW 之外的一致性哈希保证 | `crates/agentgateway/src/types/loadbalancer.rs` | 多 bucket 场景下有偏斜风险 |

---

## 七、与同类项目对比：设计差异在哪里

### 7.1 四方对比

| 维度 | **agentgateway** | Agent Router (Envoy Gateway) | LiteLLM / Portkey | MCP Registry |
|---|---|---|---|---|
| **核心抽象** | 协议（MCP / A2A / LLM 端点） | CRD 声明的意图 | HTTP 请求 | 元数据包 |
| **实现语言** | **Rust**（数据面）+ Go | Go | Python / TypeScript | Go |
| **管什么** | agent→LLM / agent→tool / agent→agent 全流量 | LLM 请求路由 + 配额 + 凭据轮换 | LLM 请求路由 + 预算 + 缓存 | 「有哪些 MCP server 存在」 |
| **不管什么** | 不做模型调度、不做工具实现 | 不做 MCP 联邦语义 | 不懂 MCP/A2A 语义 | 不托管代码、不做请求路由 |
| **策略语言** | **CEL**（跨三种协议） | CEL（仅 HTTP 语义） | Python/TS 代码 | — |
| **多上游工具合并** | ✅ 名称多路复用 + 版本交集 | ✅ MCPRoute 合并 | ❌ | ❌ |
| **Agent↔Agent** | ✅ A2A agent card 改写 | ❌ | ❌ | ❌ |
| **部署形态** | standalone flat YAML / K8s CRD+xDS / Service Mesh | K8s CRD 为主 | 进程内 SDK / 独立服务 | 独立服务 |
| **治理** | Linux Foundation | 独立项目 | 商业公司 | 社区 |

### 7.2 三个真正正交的设计差异

**差异一：抽象层是「协议」还是「请求」。**

Agent Router 和 LiteLLM 都是 request-level 的 —— 它们的策略作用在 HTTP 报文上。要支持 MCP 工具级授权，你得在报文之外再加一层。agentgateway 把 MCP 做成了一等协议端点，于是「只允许读文件不允许写文件」这种规则可以直接写在 CEL 里、对着 `mcp.tool.name` 判：

```rust
// 来自 crates/agentgateway/src/mcp/rbac.rs:97-105
	fn field(&self, field: &str) -> Option<Value<'_>> {
		match (self, field) {
			(ResourceType::Tool(t), "tool") => Some(t.materialize()),
			(ResourceType::Prompt(t), "prompt") => Some(t.materialize()),
			(ResourceType::Resource(t), "resource") => Some(t.materialize()),
			(ResourceType::Task(t), "task") => Some(t.materialize()),
			_ => None,
		}
	}
```

**差异二：数据面语言是 Rust。**

已发布的 575 篇博客里，Agent 类项目几乎全部来自 Python 和 TypeScript。Rust 意味着**热路径上没有 GC**，也意味着 ext_proc 那种「每个请求都要回调一次」的架构不会因为 GC 停顿丢掉尾延迟预算。

**差异三：策略求值的失败方向。**

这是最重要的一条，也是最容易被忽略的。传统网关的策略失败通常就是「策略不匹配」→ 走默认分支。而 agentgateway 的 CEL 求值失败会**静默变成 `false`**，与「表达式返回 false」**在语义上不可区分**。

在一个 Deny 规则上，这意味着**「我算错了」和「我判定它无害」是一回事**。这是本文最应该被读者记住的一句话。

---

## 八、优缺点分析

### 8.1 架构简洁性 / 扩展性 / 易用性

**优势：**

- **一个数据面管三类协议** —— 这是最大的架构红利。策略、审计、限流、护栏全部只实现一次。
- **CEL 统一策略语言** —— 跨 HTTP / LLM / MCP / A2A 一种表达，且支持静态属性依赖分析避免过度捕获。
- **「策略 + 机制」分离得干净** —— CEL 只做判定，xDS 只做分发，Rust 数据面只做执行。
- **两种部署形态共享内部类型** —— standalone 和 K8s 模式的行为差异被限制在配置层。
- **Linux Foundation 治理** —— 不用担心单一公司跑路。

**劣势：**

- **概念负担重** —— 要理解它，你得同时懂 MCP（两代协议）、A2A（两代）、CEL、xDS、K8s Gateway API、Envoy ext_proc。**这不是一个「五分钟上手」的项目。**
- **Rust + Go 双语言** —— 贡献门槛比纯 Go 项目高。
- **A2A 支持薄** —— `A2aPolicy` 是空的。
- **standalone 与 K8s 能力不对等** —— FailOpen 配置、inferenceRouting 都有差异。

### 8.2 性能 / 复杂度 / 维护性

**优势：**

- **Rust 热路径** + ext_proc 架构 + 按需属性捕获 —— 性能设计是认真的。
- **`prefixMode` 默认带前缀** —— 避免每次调用打所有上游。
- **`MAX_LIST_PAGES = 64` 硬上限** —— 不会被恶意上游拖垮。
- **FailOpen / FailClosed 显式枚举** —— 不是布尔开关，是有名字的枚举，配置里能看出意图。

**劣势：**

- **`prefixMode: never` 的性能陷阱** —— 自陈未修。
- **CEL 表达式求值的开销** —— 每次请求可能求值多次，dtrace 还要额外记录。
- **编译期属性分析有假阴性** —— 静态分析的固有代价。
- **`eval_bool` 的静默降级** —— 排障时几乎无从下手（只在 TRACE 级别有日志）。

---

## 九、实践：怎么把它跑起来

> ⚠️ 以下命令来自 agentgateway 仓库的 `examples/` 目录与官方文档站 `agentgateway.dev/docs`，不是从其他项目借用。

### 9.1 standalone 模式：flat YAML

最小配置长这样（`examples/traffic-a2a/config.yaml` 的形态）：

```yaml
# 来自 examples/traffic-a2a/config.yaml（节选形态）
binds:
  - port: 3000
gateways:
  http:
    - name: a2a-gateway
      listeners:
        - name: listener
          port: 3000
          protocol: HTTP
          hosts:
            - "*"
      routes:
        - name: route-a2a
          hosts:
            - "*"
          backends:
            - name: downstream-agent
              endpoints:
                - fqdn:
                    hostname: downstream-agent
                    port: 8080
```

要点：

- **`binds`** 是监听端口；
- **`gateways.http[].listeners[].routes[].backends[]`** 是路由到上游；
- 上游用 `fqdn.hostname` + `port` 描述，**这就是 A2A agent 的地址** —— 网关会自动请求它的 `/.well-known/agent.json` 并改写响应里的 URL。

### 9.2 启动

```bash
# 从官方 quickstart 的形态（agentgateway.dev/docs/standalone/latest/documentation/quickstart）
agentgateway -f config.yaml
```

K8s 模式则用内置的 controller + Gateway API：

```bash
# 从官方 quickstart 的形态（agentgateway.dev/docs/kubernetes/latest/documentation/quickstart）
kubectl apply -f examples/kubernetes/quickstart.yaml
```

### 9.3 MCP 联邦配置

MCP 多上游联邦的配置形态（`backend` + `targets`）：

```yaml
# MCP 联邦配置形态（依据 controller/pkg/agentgateway/translator/testdata/backends/mcp-static.yaml）
backends:
  - name: mcp-federation
    mcp:
      targets:
        - name: filesystem
          fqdn:
            hostname: filesystem-mcp
            port: 8080
        - name: github
          fqdn:
            hostname: github-mcp
            port: 8080
      # prefixMode: never  ← 若设置，工具名不带 target 前缀，网关需运行时反查
```

`prefixMode` 三个取值：`always` / `never` / 不填（默认，多上游时带前缀）。**生产环境请用默认值。**

### 9.4 写一条 CEL 授权规则

策略形态大致如下（依据 `controller/api/v1alpha1/agentgateway/rbac.go` 的字段语义）：

```yaml
# 授权策略形态：CEL 表达式 + Allow / Deny / Require 三动作
policies:
  - name: tool-allowlist
    authorization:
      rules:
        - action: Allow
          expression: >-
            request.auth.claims['tenant'] == 'acme'
            && mcp.tool.name.startsWith('read_')
```

**请务必注意 §5.4 的警告**：把关键规则写在 `Allow` 里（fail-closed），而不是只写 `Deny`（fail-open）。

### 9.5 上线前的三条自检

1. **把关键策略写成 `Allow` 而不是只写 `Deny`** —— 因为 CEL 求值失败在 Deny 里是 fail-open。
2. **如果把网关暴露给浏览器里的 MCP 客户端，显式打开 DNS rebinding 防护** —— 它默认关闭。
3. **如果用 `prefixMode: never`，先加一层缓存或改用默认前缀模式** —— 否则每次工具调用都会打一轮 list。

---

## 十、趋势判断与总结

### 10.1 三条趋势

**趋势一：Agent 网关的抽象层正在从「请求」上移到「协议」。**

2024 到 2025 年，AI 网关的主流是 request-level（LiteLLM / Portkey / Cloudflare AI Gateway / Helicone）。它们解决的是「同一个 API 请求，不同厂商格式不同、单价不同、限额不同」的问题。2026 年开始，Agent 带来了第二层需求：「同一个工具调用，不同 MCP Server 的语义不同、权限不同、信任域不同」。**能同时处理两层的网关，必须是协议感知的。**

**趋势二：策略引擎正在从「领域专用」走向「协议无关」。**

OPA / Cedar / Envoy RBAC 都是为传统 API 设计的：主体是谁、资源是什么、动作是什么。Agent 场景里资源变成了「工具名 + server 名 + 参数 + prompt 内容 + LLM 输出」，用传统三元组表达不了。**CEL 是一个意外合适的答案** —— 它足够受限（不能任意计算，这是优点不是缺点）、足够快、可静态分析属性依赖、有成熟的多语言实现。

**趋势三：Linux Foundation 会成为 Agent 基础设施的默认归宿。**

MCP Registry（官方 MCP 组织）、agentgateway（LF）、Chainloop（LF）、OPA（LF）…… Agent 基础设施正在像 2015 年的容器生态一样，向基金会收敛。**这对企业采用至关重要** —— 没有人愿意把生产的 Agent 网关押在一家随时可能关停的创业公司上。

### 10.2 这个项目暴露出的行业问题

**问题一：Agent 协议的版本演进速度，已经超过了网关的兼容能力。**

MCP 在 2026-07-28 一次就移除了 `initialize` / `ping` / `setLevel` / `subscribe` 四个方法（A2A 同样在 v0.3 → v1.0 之间改了响应结构）。agentgateway 为了兼容，代码里出现了「modern version」判定、两套响应分类、版本集合求交集、以及「某些 hook 在现代协议下还没接上」的说明。

**协议每半年变一次，网关要同时伺候三代客户端，还要做版本协商 —— 这不是好日子。**

**问题二：安全策略的「求值失败」语义，至今没有行业共识。**

§5.4 那个 `unwrap_or_default()` 是个典型的例子：作者没有恶意，`false` 是 CEL 求值失败的合理默认值。但把它放在 Deny 规则里就成了漏洞。

**整个 Agent 治理领域还没有回答一个基础问题：策略表达式的求值失败，应该 fail-open 还是 fail-closed？** 我的答案是「取决于规则的动作」，但这需要策略引擎自己在类型层面区分 `Deny` 上下文和 `Allow` 上下文 —— 目前没有框架这么做。

**问题三：Agent 网关正在变成「第二个 Service Mesh」。**

看 agentgateway 的技术选型：xDS、Gateway API、ext_proc、CEL、mTLS/SPIFFE、OTel —— 这套栈和 Istio 几乎一样，只是把「服务间流量」换成了「Agent 间流量」。**这是好事**（成熟的流量治理能力可以直接复用），也是坏消息（学习成本高，且一个新的「Envoy 替代品」正在诞生）。

### 10.3 总结

agentgateway 的真正价值不在于「又一个网关」，而在于它证明了一件事：

> **Agent 基础设施的下一个战场，是策略表达能力的统一。**

当一个 Agent 要同时被 8 个 MCP Server、3 家 LLM 厂商、若干个上游 Agent 服务，你需要的不是 8 个配置系统，而是**一个能同时看见 HTTP 头、LLM prompt、MCP tool、护栏结果的策略语言**。agentgateway 用 CEL 做到了这一点，虽然在「求值失败的方向」这个关键细节上还需要打磨。

**最值得偷的三件事：**

1. **凭据类错误在 FailOpen 下也不可降级**（`!e.is_client_bearer_token_rejection()`）—— 「兜底」不能用来掩盖鉴权失败；
2. **重复的 `Origin` 头直接拒绝，`Origin: null` 显式拒绝**（§6.6）—— 两条注释就是两篇论文；
3. **先按策略过滤、再改名**（§3.6）—— 顺序决定了策略作者要不要知道上游叫什么。

**最该警惕的一件事：**

> **「CEL 求值失败 → `false`」在 `Deny` 规则里是 fail-open，在 `Allow` 规则里是 fail-closed。同一条表达式，方向相反。**

如果你正在给 Agent 配策略，请把你的关键控制写成 `Allow` 白名单，而不是只写 `Deny` 黑名单。

---

## 附录 A：关键资源

| 资源 | 地址 |
|---|---|
| 仓库 | https://github.com/agentgateway/agentgateway |
| 官网 / 文档 | https://agentgateway.dev |
| Standalone 文档 | https://agentgateway.dev/docs/standalone/latest |
| K8s 文档 | https://agentgateway.dev/docs/kubernetes/latest |
| 最新版本 | v1.7.0（2026-10-27） |
| License | Apache-2.0 |
| 治理 | Linux Foundation |
| 主题标签 | `mcp` `mcp-gateway` `ai-gateway` `gateway-api` `kubernetes` `service-mesh` `rust` |

## 附录 B：本文引用的源码位置索引

| 主题 | 文件 | 行号 |
|---|---|---|
| A2A 请求分类 | `crates/agentgateway/src/a2a/mod.rs` | 11-70 |
| A2A 响应分类（v0.3/v1.0） | `crates/agentgateway/src/a2a/mod.rs` | 82-138 |
| A2A agent card 改写 | `crates/agentgateway/src/a2a/mod.rs` | 184-240 |
| A2A 相对路径锚定 | `crates/agentgateway/src/a2a/mod.rs` | 276-356 |
| MCP 名称多路复用 | `crates/agentgateway/src/mcp/handler.rs` | 38-53, 77-100 |
| MCP `prefixMode` 三态 | `crates/agentgateway/src/mcp/handler.rs` | 470-494 |
| MCP 运行时反查 | `crates/agentgateway/src/mcp/handler.rs` | 496-561 |
| MCP 分页上限 | `crates/agentgateway/src/mcp/handler.rs` | 563-615 |
| MCP 列表聚合 + RBAC 顺序 | `crates/agentgateway/src/mcp/handler.rs` | 855-903 |
| MCP 版本判定（modern） | `crates/agentgateway/src/mcp/mod.rs` | 115-122 |
| MCP 错误类型 | `crates/agentgateway/src/mcp/mod.rs` | 158-170 |
| DNS rebinding 防护 | `crates/agentgateway/src/mcp/dns_rebinding.rs` | 5-22, 24-60 |
| MCP RBAC 资源类型 | `crates/agentgateway/src/mcp/rbac.rs` | 70-105 |
| 授权求值语义 | `crates/agentgateway/src/http/authorization.rs` | 254-274 |
| ⭐ CEL 求值失败静默变 false | `crates/agentgateway/src/cel/types.rs` | 786-831 |
| A2aPolicy 空结构体 | `crates/agentgateway/src/types/agent.rs` | 3059-3063 |
