---
title: 【Docker Agent】核心架构与设计原理深度解析：把 Agent 本身做成 OCI 制品，用 DSSE + in-toto 给它签名
date: 2026-11-29 09:00:00
tags: [Agent, Docker, OCI, 制品分发, 供应链安全, DSSE, in-toto, 架构分析]
categories: [AI, 项目评测]
description: 深度剖析 Docker Engineering 官方开源项目 docker/docker-agent（⭐4,724，Go，Apache-2.0）的核心架构。关键洞察是它提出了一个此前无人认领的范式——Agent 的定义本身就是一份可签名、可加密、可 push/pull 的 OCI 制品。本文拆解 pkg/protect 的 DSSE + in-toto attestation 实现、严格/宽松二分的元数据解析策略、签名到底覆盖什么与不覆盖什么，以及一个诚实的发现：签名机制完整存在，但默认接线让外部 sub-agent 永不做签名验证。
---

## 引子：一个没人问过的问题

过去两年，AI Agent 的基础设施沿着三条线在长：

- **运行时**：LangGraph、CrewAI、AutoGen —— 负责「Agent 怎么跑」
- **记忆**：Mem0、Zep、Letta —— 负责「Agent 记得什么」
- **注册表**：MCP Registry、SkillHub —— 负责「有哪些东西存在、从哪拿」

但有第四个问题，573 篇技术文章里几乎没人正面回答过：

> **一个 Agent 本身，能像 Docker 镜像一样被分发吗？**

不是把 Agent 的**元数据**登记到某个目录（那是 MCP Registry / SkillHub 干的事），也不是给一个**正在运行的** Agent 套个容器（那是容器化运行时干的事）。而是：

> 把 Agent 的完整定义 —— 模型、指令、工具集、子 Agent、RAG 配置 —— 打包成一个**可寻址、可签名、可校验、可跨机器拉取运行**的制品？

`docker/docker-agent`（Docker Engineering 官方，⭐4,724，Go，Apache-2.0）给的答案是：**可以，而且顺手把供应链安全做进去了。**

它的做法是：**把 Agent 的 YAML 定义塞进一个 OCI artifact 的 layer 里，然后在 manifest 的 annotations 上挂一份 DSSE + in-toto attestation**。这样：

- `docker agent share push ./agent.yaml myorg/agent:v1` → 推送到任意 OCI registry（Docker Hub / GHCR / Harbor）
- `docker agent share pull myorg/agent:v1 --key file://~/.ssh/id_ed25519.pub` → 拉取并**验证签名**
- `docker agent run myorg/agent:v1` → 直接从 registry 跑
- 甚至可以把 registry 里的 agent **直接当子 Agent 用**：

```yaml
agents:
  root:
    model: openai/gpt-5
    description: Coordinator
    instruction: Delegate tasks to the right sub-agent.
    sub_agents:
      - myorg/agent:tag             # auto-named "agent"
      - my_reviewer:myorg/reviewer  # explicitly named "my_reviewer"
```

本文拆解三件事：**这个制品的字节布局是什么**、**签名到底覆盖了哪些字节（以及明确没覆盖什么）**、以及**这套机制在默认路径上有没有真的生效**。

---

## 一、项目定位与核心价值

### 1.1 它是什么

`docker/docker-agent` 是 Docker Engineering 团队维护的开源 Agent 运行时与构建器，形态上是一个 `docker` CLI 插件。核心能力矩阵：

| 维度 | 能力 | 备注 |
|---|---|---|
| **Agent 定义** | 声明式 YAML | `agent-schema.json` 严格 schema，**版本化**（v0..v15 全部冻结） |
| **多 Agent** | root + sub_agents + handoffs + routing | 两趟加载（先建 agent 再打图边） |
| **工具** | 内置工具 + 任意 MCP server | 本地 / 远程 / Docker-based 三种 |
| **模型** | OpenAI / Anthropic / Gemini / Bedrock / Mistral / xAI / Docker Model Runner | 统一 Provider Registry |
| **RAG** | BM25 / embeddings / hybrid / reranking | 可插拔，索引按定义共享 |
| **制品分发** | **Agent → OCI artifact** | push / pull / 运行 / 作为子 Agent |
| **供应链安全** | **DSSE + in-toto attestation** | 可签名、可加密、可验证 |
| **协议出口** | MCP server / A2A server / API server | `docker agent serve mcp|a2a|api` |

### 1.2 仓库统计

```
仓库    docker/docker-agent（Docker Engineering 官方）
Stars   4,724        Forks  581        Open Issues  79
语言    Go 100%      许可   Apache-2.0
创建    2025-09-01   推送   2026-11-28
最新    v1.167.0（2026-11-27）
节点    4,476 个 tree 节点 / 93 个一级包
文档    143 篇 docs/*.md
```

93 个一级包这个数字本身就说明了问题：**它不是「一个 Agent 框架」，而是一整套 Agent 基础设施** —— `pkg/protect`（签名加密）、`pkg/oci`（制品打包）、`pkg/teamloader`（团队装配）、`pkg/toolinstall`（工具安装）、`pkg/rag`（检索）、`pkg/sandbox`（沙箱）、`pkg/hooks`（99 个文件）、`pkg/tui`（689 个文件）、`pkg/modelsdev`（模型目录快照 3.3MB）……

### 1.3 一个容易被忽略的定位

项目 README 的第一条卖点是「用 YAML 定义 Agent」。但真正让它和 Dify / LangFlow 这类可视化编排工具拉开距离的，是那句：

> **Package & share — Push agents to any OCI registry, pull and run them anywhere**

「YAML 是配置文件」不新鲜；**「YAML 是一个带签名的容器镜像」** 才是。

---

## 二、整体架构

### 2.1 分层

```mermaid
flowchart TB
    subgraph CLI["接入层"]
        CLIPlugin["docker CLI 插件<br/>docker agent run / share / serve"]
        TUI["TUI 交互界面<br/>pkg/tui 689 文件"]
        API["API Server / MCP / A2A<br/>pkg/server"]
    end

    subgraph Definition["定义层 —— 本文重点"]
        Schema["agent-schema.json<br/>严格 schema + 版本号"]
        Versions["pkg/config/v0..v15<br/>历史版本全部冻结"]
        Latest["pkg/config/latest<br/>当前格式"]
        Legacy["pkg/config/legacy/register.go<br/>唯一允许 import 历史 schema 的地方"]
    end

    subgraph Protect["信任层 —— 本文重点"]
        ProtectPkg["pkg/protect<br/>7 个 Go 文件"]
        DSSE["DSSE Envelope<br/>PAE 预认证编码"]
        InToto["in-toto Statement v1<br/>subject digest + predicate"]
        Key["Key 抽象<br/>对称 secret / Ed25519 / ECDSA / RSA"]
    end

    subgraph Distribution["分发层 —— 本文重点"]
        OCI["pkg/oci<br/>单 layer application/yaml"]
        Source["pkg/config/sources<br/>本地 / URL / OCI / builtin"]
        OciSource["pkg/config/ocisource<br/>registry 为准 + 本地缓存"]
    end

    subgraph Runtime["运行层"]
        TeamLoader["pkg/teamloader<br/>两趟加载 + 图边"]
        Toolsets["pkg/tools 389 文件<br/>pkg/teamloader/toolsets"]
        RAG["pkg/rag 64 文件<br/>BM25 / embedding / hybrid"]
        Sandbox["pkg/sandbox"]
    end

    CLIPlugin --> Definition
    CLIPlugin --> Runtime
    TUI --> Runtime
    API --> Runtime
    Definition --> TeamLoader
    TeamLoader --> Toolsets
    Toolsets --> RAG
    Definition --> OCI
    OCI --> ProtectPkg
    ProtectPkg --> DSSE
    ProtectPkg --> InToto
    ProtectPkg --> Key
    OCI --> Distribution
    Distribution --> Source
    Source --> OciSource
    OciSource --> ProtectPkg
```

注意架构图里那条**闭环**：`OCI → protect → OCI` 和 `OciSource → protect → OciSource`。制品被打包时签名，制品被读取时验签 —— 同一个 `pkg/protect` 包负责两端。

### 2.2 数据流：从 YAML 到制品

```mermaid
sequenceDiagram
    participant U as 用户
    participant CLI as share push
    participant OCI as pkg/oci
    participant P as pkg/protect
    participant R as OCI Registry

    U->>CLI: docker agent share push agent.yaml myorg/agent:v1 --key k
    CLI->>OCI: PackageFileAsOCIToStore(...)
    OCI->>OCI: config.Load(WithVersions(legacy.Register))
    OCI->>OCI: 读取原始字节 + BOM/HCL/version 探测
    alt 无 version / HCL / 用了 instruction_file
        OCI->>OCI: yaml.MarshalWithOptions(cfg, Indent 2) 重新序列化
    else 默认
        OCI->>OCI: 保留原始字节（保留注释与格式）
    end
    OCI->>P: NewStatement(artifactRef, data, createdAt)
    P->>P: subject.digest = sha256(YAML 字节)
    P->>P: DSSE Envelope = PAE(payloadType, statement)
    P->>P: 签名 / 加密 → 写入 annotations
    OCI->>OCI: static.NewLayer(data, application/yaml)
    OCI->>OCI: mutate.MediaType / ConfigMediaType / Annotations
    OCI->>R: push manifest + layer
    R-->>U: digest
```

**注意 `createdAt` 的处理** —— 这是个容易被忽略但很讲究的细节：

```go
// 来自 pkg/oci/package.go
	// Prepare OCI annotations. createdAt is shared with the signed statement
	// below so the advertised creation date and the attested one cannot drift.
	createdAt := time.Now()
```

同一个时间戳同时用于**未签名的 annotation** 和**签名的 statement predicate**。这样即使有人改写 annotation 里的 `created`，验签方看到的仍然是签名里的那个。文档里也点明了这一点：

> `created` appears in both places: `share pull --key` reports the signed one, so a rewritten annotation does not change what a verifying client sees.

---

## 三、核心引擎一：制品布局与「自包含」规则

### 3.1 单层 OCI artifact

```go
// 来自 pkg/oci/package.go:125-134
	layer := static.NewLayer(data, "application/yaml")
	img, err := mutate.AppendLayers(empty.Image, layer)
	if err != nil {
		return "", fmt.Errorf("appending layer: %w", err)
	}

	// Convert to OCI manifest format to support annotations
	img = mutate.MediaType(img, types.OCIManifestSchema1)
	img = mutate.ConfigMediaType(img, "application/vnd.docker.agent.config.v1+json")
	img = mutate.Annotations(img, annotations).(v1.Image)
```

整个 Agent 就是**一个 layer**，mediaType 是 `application/yaml`。这意味着它复用了 Docker 生态全部现成基础设施：registry 认证、镜像扫描、digest 寻址、跨云拉取、离线镜像仓库 —— 一样都不需要另造。

manifest 上挂的 annotations：

| Annotation | 内容 | 是否被签名 |
|---|---|---|
| `io.docker.cagent.version` | 构建版本 | ❌ |
| `io.docker.agent.version` | 构建版本（历史改名遗留，与上一项重复） | ❌ |
| `org.opencontainers.image.created` | 创建时间 | ❌ |
| `org.opencontainers.image.description` | `OCI artifact containing <basename>` | ❌ |
| `org.opencontainers.image.authors` | `cfg.Metadata.Author` | ❌ |
| `org.opencontainers.image.licenses` | `cfg.Metadata.License` | ❌ |
| `org.opencontainers.image.revision` | `cfg.Metadata.Version` | ❌ |
| `io.docker.agent.tags` | `cfg.Metadata.Tags`（逗号连接） | ❌ |
| `io.docker.agent.attestation` | **base64 的 DSSE Envelope** | ✅（内部） |
| `in-toto.io/predicate-type` | statement 的 `predicateType` | ❌（仅提示） |
| `io.docker.agent.signature.algorithm` | 签名算法名 | ❌ |
| `io.docker.agent.encrypted` | **base64 的 AEAD 密文** | ✅（AEAD） |
| `io.docker.agent.encrypted.algorithm` | 加密算法名 | ❌ |

这张表在第三节之后会全部再讨论一遍 —— 因为**「哪些被签名」正是本项目最值得学的地方**。

### 3.2 ⭐「自包含制品」规则

一个 Agent 的 YAML 常常引用外部文件（`instruction_file: ./prompts/x.md`、HCL 的 `file()` 调用）。如果原样打包，拉取方本地根本没有那个目录，YAML 就成了空指针。

Docker Agent 的处理很直接 —— **把引用的内容内联进制品**：

```go
// 来自 pkg/oci/package.go:73-88
	// Push a self-contained artifact. Normally we preserve the author's raw
	// bytes (keeping comments and formatting), but we must serialize the
	// resolved config instead when either:
	//   - the config has no version (config.Load injected the latest one),
	//   - the config is HCL: its file() calls resolve against the local
	//     directory, and the artifact is always stored as YAML, or
	//   - any agent uses instruction_file: its contents have already been
	//     inlined into Instruction by config.Load, and a pulled artifact has
	//     no local directory to resolve the original path against, so the raw
	//     reference would be unreadable.
	if raw.Version == "" || isHCL || configUsesInstructionFile(parseData) {
		data, err = yaml.MarshalWithOptions(cfg, yaml.Indent(2))
		if err != nil {
			return "", fmt.Errorf("marshaling config: %w", err)
		}
	}
```

三个触发条件，注释里写得很清楚。注意第二个条件的一个额外后果：**HCL 配置打包后一定变成 YAML**（因为 `the artifact is always stored as YAML`）—— 制品格式是统一的。

第一个条件也值得单独说：**config 没有 `version:` 字段时，`config.Load` 会注入最新版号**。如果此时还保留原始字节，那制品里的 YAML 声明的版本和实际解析用的版本就对不上了。所以必须重新序列化，让版本号落进字节里。

**这就是「制品」和「配置文件」的根本区别**：配置文件只在你有那个目录时才有意义；制品必须**在任何机器上都能跑出一样的结果**。

### 3.3 配置版本化：冻结的历史 + 唯一的迁移桥

Docker Agent 的 config schema 是版本化的，`pkg/config/v0` 到 `pkg/config/v15` 一路留了下来。项目自己的 `AGENTS.md` 里有硬规矩：

> `./pkg/config/v0`, `./pkg/config/v1`, ... packages handle older versions of the config
> `./pkg/config/latest` package handles the current, work-in-progress config format
> `./pkg/config/legacy/register.go` opts into historical parsers and the final migration bridge; when freezing a new version, update both. **The core/latest packages must not import historical schemas.**

> When adding new features to the config, **only add them to the latest config**
> Older config types are **frozen** — do not modify them

这套「**历史版本只读冻结 + 唯一迁移桥 + 核心包不得反向依赖历史**」的做法，是把一份配置格式演进出 16 个版本还能保持可用的关键 —— 也是「Agent 制品能存十年」的前提。

而历史解析器是 **opt-in** 的：

```go
// 来自 pkg/teamloader/defaults/defaults.go
// 说明：以下为源码节选，函数体在节选边界处截断，故括号不成对。
teamloader.WithConfigVersions(legacy.Register),
```

不打这个选项，就只认最新版；打上，就启用 v0..vN 的完整迁移链。`pkg/oci` 打包时用的是 `config.WithVersions(legacy.Register)` —— 因为打包一份 v7 时代写的 Agent 必须能读。

---

## 四、核心引擎二：`pkg/protect` —— 把 Agent 签成供应链制品

这是整个项目技术含量最高的部分。7 个 Go 文件，`key.go` 的**包级文档注释本身就是一篇安全模型论文**。

### 4.1 制品格式：DSSE + in-toto

```go
// 来自 pkg/protect/attestation.go:16-32
const (
	// PayloadType is the DSSE payloadType of the signed body: an in-toto
	// Statement. It is part of the pre-authentication encoding (see
	// paeEncode), so it cannot be swapped without invalidating the signature.
	PayloadType = "application/vnd.in-toto+json"
	// StatementType is the in-toto Statement v1 `_type`.
	StatementType = "https://in-toto.io/Statement/v1"
	// PredicateTypePublication identifies the predicate holding the
	// publication metadata of a shared agent. The URI is the version: a
	// breaking change to the predicate shape gets a new URI, and verifiers
	// that do not know a URI report the predicate as not understood instead of
	// rejecting the artifact.
	PredicateTypePublication = "https://docker.com/docker-agent/share/publication/v1"
	// digestAlgorithm is the only digest algorithm we produce in a subject's
	// digest set. Values are bare hex, as in-toto requires.
	digestAlgorithm = "sha256"
)
```

**这里没有发明新格式**。它用的是 cosign / in-toto / SLSA 生态的标准件：

- **DSSE**（Dead Simple Signing Envelope）—— 签名容器
- **in-toto Statement v1** —— 声明主体
- **PAE**（Pre-Authentication Encoding）—— 签名覆盖的字节序列

好处是直接的：**任何 DSSE/in-toto 工具都能读懂它**，不需要 Docker Agent 也能验。

### 4.2 in-toto Statement：subject 绑定字节与位置

```go
// 来自 pkg/protect/attestation.go:62-92
// 说明：以下为源码节选，函数体在节选边界处截断，故括号不成对。
// Subject is one in-toto subject: a name and a digest set of bare-hex digests.
type Subject struct {
	Name   string            `json:"name"`
	Digest map[string]string `json:"digest"`
}

// Statement is an in-toto Statement v1: the signed body of the envelope.
//
// The security-critical part is parsed strictly: `_type`, `subject` (each with
// its digest set) and `predicateType` bind the artifact to a location and to
// its bytes, so unknown fields there are refused rather than ignored. The
// predicate is parsed leniently — see [Predicate].
type Statement struct {
	// Type is always [StatementType].
	Type string
	// Subject lists the artifacts the predicate is about. A statement attests
	// all of its subjects equally: a match against any entry is a match.
	Subject []Subject
	// PredicateType names the predicate shape, and is its version.
	PredicateType string
	// Predicate is the publication metadata, populated only when
	// PredicateUnderstood is set.
	Predicate Predicate
	// PredicateRaw is the predicate exactly as received (nil when absent). It
	// is what Marshal re-emits, so unknown fields survive a round-trip.
	PredicateRaw json.RawMessage
	// PredicateUnderstood reports whether PredicateType is a shape this
```

文档里给出了 statement 的实际样子：

```json
{
  "_type": "https://in-toto.io/Statement/v1",
  "subject": [
    {
      "name": "index.docker.io/myorg/agent:v1",
      "digest": { "sha256": "889871ef7773a7f535b04b7c79c456ce7f0f70983a3f073d33b2cee07f9939dc" }
    }
  ],
  "predicateType": "https://docker.com/docker-agent/share/publication/v1",
  "predicate": {
    "registry": "index.docker.io",
    "repository": "myorg/agent",
    "tag": "v1",
    "created": "2026-09-11T08:30:00Z"
  }
}
```

文档里对 `subject` 的解释是全项目最精准的一段：

> The `subject` is the security-critical part: `name` is the fully qualified reference the artifact was published as, and `digest` (bare hex, as in-toto requires) covers the agent YAML as stored in the layer. **The digest binds the statement to the YAML, so a valid statement paired with a different layer is rejected. The name binds it to a location, which is what makes a signed artifact copied to another repository or tag detectable.**

也就是说 `subject` 的两个字段各有分工：
- **digest** → 挡住「换了 layer」（篡改 YAML）
- **name** → 挡住「换了位置」（把签名过的制品复制到另一个仓库/标签冒充）

### 4.3 ⭐⭐⭐ 严格 / 宽松二分 —— 本项目最值得抄的一条设计

这是我认为整个项目里**最值得移植到任何 Agent 平台**的机制。

**问题**：`statement` 里既有「绑定安全性」的字段（`_type` / `subject` / `predicateType`），又有「将来一定会扩展」的字段（`predicate` 里的发布元数据）。如果一刀切严格解析，那么发布方加一个 `predicate.publisher_email` 就会让所有已部署的 verifier 全部失败 —— 这是供应链系统最经典的翻车方式。

**Docker Agent 的解法**：劈成两半。

```go
// 来自 pkg/protect/attestation.go:116-124
// statementWire is the strict on-the-wire shape of a statement. The predicate
// stays raw so the strict decoder (DisallowUnknownFields, which recurses into
// nested structs) never touches it.
type statementWire struct {
	Type          string          `json:"_type"`
	Subject       []Subject       `json:"subject"`
	PredicateType string          `json:"predicateType"`
	Predicate     json.RawMessage `json:"predicate,omitempty"`
}
```

```go
// 来自 pkg/protect/attestation.go:250-276
// parsePredicate reads the known fields of a publication predicate and keeps
// everything else opaque. It reports whether the predicate was an object at
// all; anything else is metadata this version cannot read.
func parsePredicate(raw json.RawMessage) (Predicate, bool) {
	var fields map[string]json.RawMessage
	if err := json.Unmarshal(raw, &fields); err != nil || fields == nil {
		return Predicate{}, false
	}
	var p Predicate
	known := map[string]*string{
		"registry":   &p.Registry,
		"repository": &p.Repository,
		"tag":        &p.Tag,
		"created":    &p.Created,
	}
	for field, value := range fields {
		if target, ok := known[field]; ok {
			var s string
			if err := json.Unmarshal(value, &s); err == nil {
				*target = s
				continue
			}
		}
		if p.Unknown == nil {
			p.Unknown = map[string]string{}
		}
		p.Unknown[field] = string(value)
	}
	return p, true
}
```

文档里把这条设计原则写得非常清楚：

> **The two halves of the statement are treated differently on purpose:**
>
> - The **statement** is strict. `_type`, `subject` (with its digest set) and `predicateType` are what bind an artifact to its bytes and its location, so a verifier rejects unknown fields there.
> - The **predicate** is lenient. Fields a future version adds are surfaced as opaque values rather than rejected, and an unknown `predicateType` yields "signature valid, predicate not understood" instead of a failure.
>
> So new publication metadata can be added without breaking already-deployed verifiers. **The `predicateType` URI is the version**: a breaking change to the predicate shape gets a new URI, and old verifiers report the predicate as not understood while still checking the signature and the subject binding.

包注释里的措辞更狠：

> Adding metadata must never break a deployed verifier; predicateType URIs are the version.

**这是一条可以直接搬走的通用工程原则**：

> **凡是「绑定安全性」的数据解析严格并拒绝未知字段；凡是「将来会扩展」的数据解析宽松并原样保留未知字段；版本号用 URI 表达而不是用「必须认识的字段列表」表达。**

「签名有效但 predicate 不理解」这个结果尤其漂亮 —— 它把**「我验证了什么」**和**「我读懂了多少」**这两件事彻底分开。一个新版本 verifier 遇到老 predicateType，得到的不是崩溃，而是一个明确的「签名 OK，但这部分元数据我读不懂」。

### 4.4 DSSE PAE：为什么签名不直接覆盖 YAML

```go
// 来自 pkg/protect/sign.go:108-118
// paeEncode is the DSSE pre-authentication encoding:
//
//	"DSSEv1" SP LEN(type) SP type SP LEN(body) SP body
//
// Length-prefixing every field makes the encoding unambiguous, so no body can
// be read as a different (type, body) pair. Verifiers outside this repo
// (cosign, in-toto tooling) compute the same bytes.
func paeEncode(payloadType string, body []byte) []byte {
	header := fmt.Sprintf("DSSEv1 %d %s %d ", len(payloadType), payloadType, len(body))
	return append([]byte(header), body...)
}
```

PAE 的作用是**类型绑定**：签名覆盖的是 `PAE(payloadType, body)` 而不是裸 body，所以一个签在 in-toto statement 上的签名，不能被挪去验另一个 payloadType 的 body。

长度前缀消除了歧义：`["ab","c"]` 和 `["a","bc"]` 编码后是不同的字节序列。

**关键实现细节：验签必须用「收到的原始字节」，不能重新序列化。**

```go
// 来自 pkg/protect/attestation.go:192-200
// ParseStatement decodes a statement from the exact bytes the signature
// covered. Callers must verify those bytes first: nothing here is trustworthy
// before that, and re-serializing to verify would make verification depend on
// this process's JSON encoder.
```

```go
// 来自 pkg/protect/attestation.go:41-51
type Envelope struct {
	// Payload is the base64 SERIALIZED_BODY. Verification covers the exact
	// bytes it decodes to, never a re-serialized copy.
	Payload string `json:"payload"`
	// PayloadType must be [PayloadType]; it is authenticated through the PAE.
	PayloadType string `json:"payloadType"`
	// Signatures holds one entry per signer. At least one must verify.
	Signatures []Signature `json:"signatures"`
}
```

这是一个**跨语言协作的隐蔽 bug 源**：如果 Go 侧验签后重新 marshal 一遍 statement 再解析，字节序/字段序/转义方式的任何差异都会导致验证失败。所以它明确规定了顺序：

```go
// 来自 pkg/protect/annotations.go:240-247
	// Verify first, then parse the exact bytes the signature covered: DSSE
	// forbids re-reading the payload out of the envelope after verification,
	// and canonicalization must not depend on this process's JSON encoder.
	body, err := k.VerifyEnvelope(env)
	if err != nil {
		return Statement{}, err
	}
	stmt, err := ParseStatement(body)
```

**「先验签，再解析；解析用的必须是验签时那份字节」** —— 顺序反了就是漏洞。

### 4.5 ⭐ keyid 永远不参与安全决策

```go
// 来自 pkg/protect/attestation.go:53-60
// Signature is one DSSE signature over PAE(payloadType, body).
type Signature struct {
	// KeyID is an unauthenticated hint identifying the signing key. It must
	// never drive a security decision: verification tries every signature.
	KeyID string `json:"keyid,omitempty"`
	// Sig is the base64 raw signature (or MAC).
	Sig string `json:"sig"`
}
```

验证循环：

```go
// 来自 pkg/protect/attestation.go:378-396
func (k *Key) VerifyEnvelope(env Envelope) ([]byte, error) {
	if !k.CanVerify() {
		return nil, fmt.Errorf("%w (%s)", ErrCannotVerify, k.Describe())
	}
	body, err := decodeBase64(env.Payload)
	if err != nil {
		return nil, fmt.Errorf("%w: malformed payload: %w", ErrMalformedAttestation, err)
	}
	for _, signature := range env.Signatures {
		sig, err := decodeBase64(signature.Sig)
		if err != nil {
			continue
		}
		if k.Verify(body, sig) == nil {
			return body, nil
		}
	}
	return nil, ErrInvalidSignature
}
```

`keyid` 是**未认证的提示**（攻击者可以随便填），所以验证时**遍历所有签名**，而不是「按 keyid 挑一个」。如果按 keyid 选，攻击者只要把真签名的 keyid 改掉、再塞一个自己签的进去，就能让验证走错分支。

**这是一条通用安全规则：任何「自称标识自己」的字段，在被认证之前都不能用来做选择决策。**

### 4.6 密钥种类检测：fail closed 是硬要求

```go
// 来自 pkg/protect/key.go:126-154
// ParseKey detects the key kind from its encoding. PEM blocks and OpenSSH
// authorized_keys lines (with or without options) are parsed as asymmetric
// keys. Anything else is a raw symmetric secret (surrounding whitespace is
// trimmed so a trailing newline does not change the key) — unless it
// contains a PEM boundary or an OpenSSH key-type token, in which case it is
// treated as a broken key file and rejected. Failing closed here matters: a
// truncated or BOM-prefixed public key must never silently become an HMAC
// key made of public material. Random secrets never contain those markers.
func ParseKey(data []byte) (*Key, error) {
	if block, _ := pem.Decode(data); block != nil {
		return parsePEM(block, data)
	}
	pub, sshErr := parseAuthorizedKey(data)
	if sshErr == nil {
		return fromPublic(pub)
	}
	if bytes.Contains(data, []byte(pemMarker)) {
		return nil, fmt.Errorf("malformed PEM key (a raw secret must not contain %q)", pemMarker)
	}
	if hasOpenSSHKeyType(data) {
		return nil, fmt.Errorf("malformed OpenSSH public key: %w (a raw secret must not contain an OpenSSH key type such as \"ssh-\")", sshErr)
	}

	secret := bytes.Clone(bytes.TrimSpace(data))
	if len(secret) < MinSecretLen {
		return nil, ErrSecretTooShort
	}
	return &Key{secret: secret}, nil
}
```

**这个设计值得反复读。** 密钥种类是「从内容猜」的（PEM → 非对称；OpenSSH authorized_keys → 非对称；其它 → 对称 secret）。但「猜错」的后果很严重：如果一个**被截断的公钥**或者**带 BOM 前缀的公钥**被误判成对称 secret，它就会被当成 HMAC 密钥使用 —— 而公钥是公开的，等于**没有任何密钥保护**。

所以它加了双重保险：

1. 明确检查 `-----BEGIN`（PEM 边界）和 `ssh-` / `ecdsa-sha2-` / `sk-ssh-` / `sk-ecdsa-`（OpenSSH 类型标记），命中就**拒绝**，不降级
2. 代码注释诚实地承认这个检查是保守的近似：

```go
// 来自 pkg/protect/key.go:172-183
// hasOpenSSHKeyType reports whether data contains an OpenSSH key-type marker
// anywhere. A plain substring match, like the PEM check: anything subtler
// (field boundaries, trailing material) leaves a BOM- or garbage-prefixed
// public key free to pass as a secret.
```

**「我们用的是朴素子串匹配，理论上还有更隐蔽的绕过方式」** —— 这句自陈放在注释里，比藏起来强得多。

密钥种类对照表（来自 `docs/concepts/distribution/index.md`）：

| 密钥内容 | 种类 | 签名 | 验签 | 加密 |
|---|---|---|---|---|
| PEM / OpenSSH **Ed25519** 私钥 | 非对称 | ✓ | ✓ | ✗ |
| PEM / OpenSSH **ECDSA** / **RSA** 私钥 | 非对称 | ✓ | ✓ | ✓ |
| PEM / OpenSSH 公钥（`.pub`） | 非对称 | ✗ | ✓ | ✗ |
| 其它：≥16 字节裸 secret | 对称 | ✓ | ✓ | ✓ |

### 4.7 ⭐ 对称密钥的最小长度 —— 因为明文就在旁边

```go
// 来自 pkg/protect/key.go:78-83
// MinSecretLen is the minimum accepted length of a symmetric secret. The
// clear YAML plus its MAC/ciphertext is an offline oracle for guessing the
// secret, and HKDF adds no entropy, so short secrets are refused outright.
const MinSecretLen = 16
```

**为什么对称 secret 至少要 16 字节？** 因为：

1. Agent 的 YAML **始终以明文躺在 artifact layer 里**（`The YAML is always pushed in clear`）
2. MAC / 密文就挂在 manifest annotation 上
3. 攻击者手握明文 + MAC → 可以**离线穷举** secret 直到 MAC 匹配
4. HKDF 派生**不增加熵**（它是从已有熵派生，不是拉伸）

所以短 secret 在这个威胁模型下形同虚设。文档里也明确说了：

> Symmetric secrets can be guessed offline against the public YAML, so use random material (`openssl rand -hex 32`), not a password.

**「密码」在这里是错误的选择，因为人脑产生的熵远远不够。**

### 4.8 加密：三种算法 + 绑定 AAD

```go
// 来自 pkg/protect/encrypt.go:17-23
const (
	AlgAESGCM  = "aes-256-gcm"
	AlgRSAOAEP = "rsa-oaep-sha256-aes-256-gcm"
	// ECIES algorithms are "ecies-<curve>-aes-256-gcm", see eciesAlgorithm.
	eciesPrefix = "ecies-"
	eciesSuffix = "-aes-256-gcm"
)
```

AEAD 的附加认证数据（AAD）把**协议标识**和**算法标签**绑进密文：

```go
// 来自 pkg/protect/sign.go:120-126
// encryptAAD is the AEAD additional data binding a ciphertext to this
// protocol and to its algorithm label, so a relabeled blob fails to open. NUL
// separators keep the header unambiguous since none of the fields contain NUL.
// Signatures use the DSSE PAE instead (see paeEncode).
func encryptAAD(alg string) []byte {
	return []byte("docker-agent/agent-yaml/v1\x00encrypt\x00" + alg + "\x00")
}
```

效果：把 `aes-256-gcm` 的密文标签改成 `ecies-p256-aes-256-gcm` 去解密，AAD 不匹配 → 认证失败。**算法标签本身是被认证的。**

ECDH 的 KDF info 绑定双方公钥：

```go
// 来自 pkg/protect/encrypt.go:160-162
// eciesEncrypt performs ephemeral-static ECDH and encrypts under the derived
// key. Binding both public keys into the KDF info prevents key-substitution.
```

**防的是「key substitution」攻击** —— 攻击者用自己的公钥替换接收方公钥，让派生密钥落到自己知道的值上。把双方公钥都进 KDF info 就堵死了。

对称路径的 KDF info 同样做了用途隔离：

```go
// 来自 pkg/protect/encrypt.go:119-128
// 说明：以下为源码节选，函数体在节选边界处截断，故括号不成对。
// deriveKey stretches secret material into an AES-256 key. The
// purpose-specific info keeps the AES key independent from other uses of the
// same material (e.g. HMAC on a shared secret).
func deriveKey(secret []byte, info string) ([]byte, error) {
	key, err := hkdf.Key(sha256.New, secret, nil, info, aesKeySize)
```

同一个 secret 用于 HMAC 签名和 AES 加密时，派生出的密钥互相独立 —— 即使一个子密钥泄露，另一个不受影响。

### 4.9 ⭐⭐⭐ 非对称加密为什么必须同时签名

这是整个 `pkg/protect` 里最关键的一条推理，写在包注释里：

```go
// 来自 pkg/protect/key.go:30-39
// # Security model
//
// Verification answers "was this produced by a holder of the key?". For a
// symmetric secret, both the MAC and the AEAD ciphertext require the secret,
// so either annotation alone is proof. For an asymmetric key, only a
// signature proves possession of the private key: anyone holding the public
// key can encrypt. Encrypt mode with an asymmetric key therefore requires the
// private key and records both a signature and an encrypted copy, and
// verification with an asymmetric key always requires a signature. This also
// rules out downgrading a signed artifact to an encrypted-only one.
```

拆开说：

| 密钥 | 谁能产生 MAC | 谁能产生密文 | 加密模式还需签名吗 |
|---|---|---|---|
| 对称 secret | 持 secret 者 | 持 secret 者 | **不需要**（密文本身就是证明） |
| 非对称（私钥） | 持私钥者 | **持公钥者也能** | **必须**（否则无法证明是谁发的） |

对非对称密钥，「加密」根本不证明发布者身份 —— 公钥是公开的，任何人都能加密一份给你。所以代码里有一条硬错误：

```go
// 来自 pkg/protect/annotations.go:42-49
var (
	ErrNotProtected     = errors.New("artifact is neither signed nor encrypted")
	ErrNotEncrypted     = errors.New("artifact has no encrypted copy")
	ErrNotSigned        = errors.New("artifact is not signed: an encrypted copy alone does not prove who published it when the key is asymmetric")
	ErrTampered         = errors.New("encrypted copy does not match the artifact content")
	ErrAlgorithmMism    = errors.New("algorithm mismatch")
	ErrEncryptNeedsPriv = errors.New("encrypt mode with an asymmetric key requires the private key, so the artifact can also be signed")
)
```

以及发布侧的强制检查：

```go
// 来自 pkg/protect/annotations.go:89-110
func (k *Key) Protect(annotations map[string]string, data []byte, stmt Statement, mode Mode) error {
	if err := k.Supports(mode); err != nil {
		return err
	}
	if !stmt.describes(data) {
		return fmt.Errorf("%w: no subject digest matches the agent YAML", ErrStatementMismatch)
	}
	if mode == ModeSign || !k.Symmetric() {
		if err := k.sign(annotations, stmt); err != nil {
			return err
		}
	}
	if mode == ModeEncrypt {
		blob, err := k.Encrypt(data)
		if err != nil {
			return err
		}
		annotations[AnnotationEncrypted] = base64.StdEncoding.EncodeToString(blob)
		annotations[AnnotationEncryptedAlgorithm] = k.EncryptAlgorithm()
	}
	return nil
}
```

注意 `if mode == ModeSign || !k.Symmetric()` 这一行 —— **非对称密钥的加密模式会自动附加签名**。这同时堵住了一个降级攻击：攻击者不能把一个「已签名」的制品改造成「只有加密」来骗过验证。

### 4.10 验证端：拿到什么就验什么

```go
// 来自 pkg/protect/annotations.go:170-220
// 说明：以下为源码节选，函数体在节选边界处截断，故括号不成对。
// VerifyAnnotations checks that data is what a holder of this key published,
// using the protection annotations carry, and reports what was checked.
//
// A DSSE attestation, when present, is always verified: the signature covers
// the in-toto statement, whose subject digest must in turn match data — so a
// valid statement paired with a different layer is rejected. The authenticated
// statement is returned in the report, and callers that know which reference
// they requested should also call [Verification.CheckSubject].
//
// An encrypted copy is decrypted and compared to data when the key can
// decrypt; a public key only checks its algorithm label and relies on the
// signature. With an asymmetric key a signature is mandatory, since anyone
// holding the public key could have produced the encrypted copy.
// ErrNotProtected is returned when the artifact carries no protection at all.
func (k *Key) VerifyAnnotations(annotations map[string]string, data []byte) (Verification, error) {
```

「**验证方知道自己要读的是哪个引用，就必须自己再查一次 subject**」：

```go
// 来自 pkg/protect/annotations.go:257-275
// CheckSubject reports whether the attestation names ref as a subject.
// Callers that know which reference they requested should use this to detect a
// signed artifact copied to another location, which the signature alone cannot
// catch. It is a no-op when the artifact carried no attestation (nothing was
// signed) or when ref cannot be parsed.
func (v Verification) CheckSubject(ref string) error {
	if v.Statement.SubjectName() == "" {
		return nil
	}
	normalized, err := fullyQualified(ref)
	if err != nil {
		// An unparseable reference is the caller's problem, not a mismatch.
		return nil //nolint:nilerr // best-effort check; the signature already verified
	}
	if !v.Statement.names(normalized) {
		return fmt.Errorf("%w: signed as %s but read from %s", ErrSubjectMismatch, v.Statement.SubjectName(), normalized)
	}
	return nil
}
```

**「签名本身证明不了位置」** —— 签名只证明「这个字节是持钥者签的」，不证明「你从哪读到的就是签的��个」。所以 `CheckSubject` 是必须由调用方主动调用的第二道检查。

---

## 五、⭐⭐⭐⭐⭐ 必须诚实指出的源码自陈缺陷

这是本系列文章固定的一节。Docker Agent 的自陈密度相当高，而且**敢把「机制存在但默认没接线」这种问题写进代码注释**。

### 5.1 头条：签名机制完整存在，但默认路径绕过了它

`pkg/protect` 提供了完整的验证能力：

```go
// 来自 pkg/config/ocisource/ocisource.go:25-30
// 说明：以下为源码节选，函数体在节选边界处截断，故括号不成对。
// New returns a source reading the agent configuration stored in the OCI
// artifact at reference. The registry stays the source of truth; the local
// content store is a cache and offline fallback.
func New(reference string, opts ...Option) config.Source {
```

`sources.Resolve` 也支持把验证选项传进去：

```go
// 来自 pkg/config/sources/sources.go:94-95
// 说明：以下为源码节选，函数体在节选边界处截断，故括号不成对。
// ociOpts (e.g. ocisource.WithVerificationKey) apply to them and are ignored for other kinds.
func ResolveSources(agentsPath string, envProvider environment.Provider, ociOpts ...ocisource.Option) (config.Sources, error) {
```

**但是** —— 默认的 team loader 接线是这样的：

```go
// 来自 pkg/teamloader/defaults/defaults.go:46-50
// resolveExternalAgent resolves sub-agent references with every source type;
// external agents are never signature-verified, so no OCI options apply.
func resolveExternalAgent(ref string, env environment.Provider) (config.Source, error) {
	return sources.Resolve(ref, env)
}
```

`ociOpts` 是**可变参数**，而这里**一个都没传**。于是：

```
sources.Resolve(ref, env)          → ociOpts 为空
  → resolveOne(...) → ociSource(ref, [])   → ocisource.New(ref)  → verifyKey == nil
    → VerifyAnnotations 根本不会被调用
```

**结论：从 registry 拉取的外部 sub-agent，其签名/加密证明在默认路径上不会被校验。**

这个结论的严谨性来自三点：

1. 代码注释**自己承认**了这件事（"external agents are never signature-verified"）
2. `sources.Resolve` 的签名证明 `ociOpts` 是可选的，不传就是 nil
3. `ocisource.New` 不带 `WithVerificationKey` 时 `verifyKey` 为 nil，读取路径里没有验证分支

**这不是「bug」，而是「默认不信任」的有意选择**（外部 agent 的来源不可控，验证需要用户先提供公钥），但它意味着：**一个用户如果以为「拉下来的 agent 会被验签」，那是误解。**

从架构上说，正确的修法很明确：把验证 key 提升为**团队级配置**（就像 `toolsets` / `models` 一样是 YAML 的一部分），而不是「嵌入方在写代码时传的选项」。这样「这个团队信任哪些发布者」就成了**可审计、可版本化、可分发**的数据 —— 恰好是「Agent 即制品」范式本来应该提供的东西。

### 5.2 签名到底不覆盖什么（官方自己的表格）

```go
// 来自 pkg/protect/key.go:49-55
// Only the agent YAML and the statement's own contents are authenticated. The
// subject digest covers the YAML layer, not the manifest, so the other manifest
// annotations (author, licenses, revision, tags, the advertised creation date)
// are unauthenticated: a party who can push to the repository can rewrite them
// while the signature still verifies. Callers must not base decisions on them;
// use [Verification.Statement] instead. Authenticating the whole manifest would
// require publishing the envelope as a referring artifact (OCI Referrers API).
```

文档里的对照表：

| 已认证（在签名的 statement 里） | **未认证** |
|---|---|
| Agent YAML 字节（通过 subject `digest`） | `org.opencontainers.image.authors`、`.licenses`、`.revision`、`.description` |
| 发布的引用（通过 subject `name`） | `io.docker.agent.tags`、`io.docker.agent.version`、`io.docker.cagent.version` |
| `predicateType`，以及 predicate（registry / repository / tag / 创建时间） | `in-toto.io/predicate-type`（只是提示；签名值在 envelope 内）、`org.opencontainers.image.created` |

文档把后果说得非常直白：

> The practical consequence is that anyone who can push to the repository can rewrite the unauthenticated annotations of a signed artifact and the signature still verifies — **the agent YAML they describe cannot be changed, but the metadata around it can. Do not build policy on those annotations.** Use the values the pull side prints after verification, which come from the signed statement, and treat everything else in the manifest as advisory.

**为什么不能直接签 manifest？** 因为会循环依赖：

```go
// 来自 pkg/protect/attestation.go:126-131
// NewStatement describes data published at ref at time created.
//
// The subject digest covers the agent YAML, not the manifest: annotations are
// part of the manifest, so a manifest digest could never be recorded inside
// one without a circular dependency. Attesting the manifest instead would mean
// storing the envelope as a referring artifact (OCI Referrers API).
```

**「annotations 在 manifest 里，manifest 的 digest 又要记在 manifest 里」** —— 循环。所以要么签 layer（当前选择），要么用 OCI Referrers API 把 envelope 作为「引用制品」单独发布。

### 5.3 因为不是 Referrers artifact，`cosign verify-attestation` 找不到它

```go
// 来自 pkg/protect/annotations.go:12-19
const (
	// AnnotationAttestation holds the base64 DSSE [Envelope] whose payload is
	// the in-toto [Statement] describing this artifact: the reference it was
	// published as, the digest of the agent YAML, and the publication
	// metadata. Stored in clear so anyone (and any DSSE/in-toto tool) can read
	// it, and authenticated by the signature it carries so only a key holder
	// can have produced it.
	AnnotationAttestation = "io.docker.agent.attestation"
```

格式是标准的，但**位置**不是标准的。文档说得很清楚：

> Authenticating the whole manifest would mean publishing the envelope as a referring artifact (OCI Referrers API) so the subject can be the manifest digest, which also covers every annotation. **That is also what would make the attestation discoverable by `cosign verify-attestation`: the envelope here is a conformant DSSE/in-toto object, but tools that expect attestations as referring artifacts will not find it in an annotation.**

**这是一个非常具体的互操作缺口**：envelope 本身完全符合 DSSE/in-toto 规范，但**放在 annotation 里而不是 Referrers artifact 里**，所以生态里最常用的发现工具找不到它。

### 5.4 同标签回滚不被检测

> Serving an older signed version under the same tag is not detected: the attestation records the tag, not which version is current. **Pin digests** (`myorg/agent@sha256:…`) when rollback protection matters.

attestation 记的是**发布时的引用**，不是「当前最新是哪个版本」。所以攻击者只要有 push 权限，把旧版本重新推上去，签名照样有效。

**对策就是 digest pinning** —— 这一点在多 Agent 场景尤其重要，文档在 multi-agent 里也重复了：

> Tag references are re-resolved against the registry on **every** `docker agent run`: each unpinned external sub-agent triggers a digest lookup at startup, even when that sub-agent is never invoked in the session. On a healthy connection this typically adds a second or two per reference ... and it is one of the paths that can stall if the registry or credential helper misbehaves.

代码里也有对应警告：

```go
// 来自 pkg/teamloader/teamloader.go
// maxExternalDepth is the maximum nesting depth for loading external agents.
// This prevents infinite recursion when external agents reference each other.
const maxExternalDepth = 10
```

**「安全」和「启动速度」在这里直接冲突**：用 tag 方便但每次运行都要往返 registry 且挡不住回滚；用 digest 安全但用户得手动抄 64 位 hex。**项目把这个权衡摆到用户面前，但没有替用户做决定。**

### 5.5 加密不隐藏 YAML

> The YAML is **always pushed in clear**; only the proof goes into the OCI manifest annotations.

**加密模式不是「保密模式」** —— 它加密的是一份**副本**放在 annotation 里，layer 里那份明文照样在。所以：

- **加密** 的意义是「让持钥者能从 annotation 单独恢复 YAML」（即使 layer 丢了/被 registry 清了），以及「AEAD 密文证明内容未被篡改」
- **不是** 为了隐藏 Agent 定义

文档里说得很清楚：

> Encrypt mode with an asymmetric key this requires the private key and a signature is still recorded — **a copy encrypted to a public key could have been produced by anyone, so it proves nothing on its own.**

### 5.6 predicate 是「声明」不是「身份」

> The metadata in the predicate is what the publisher declared, not a verified identity: **a valid signature proves a key holder published an artifact claiming that metadata, not that the claim is true.**

签名能证明「持钥者发布了这个东西」，不能证明「这个东西真的是 Docker 官方发布的」—— 除非你的公钥本身就来自 Docker 官方。

### 5.7 其它自陈缺口

| # | 缺口 | 出处 |
|---|---|---|
| 1 | **外部 sub-agent 永不做签名验证**（默认路径） | `pkg/teamloader/defaults/defaults.go:47` |
| 2 | manifest annotations 未被签名，不可用于策略 | `pkg/protect/key.go:49-55` |
| 3 | 不是 OCI Referrers artifact → cosign 找不到 | `docs/concepts/distribution/index.md` |
| 4 | 同 tag 回滚不被检测 | 同上 |
| 5 | 加密不隐藏 YAML | 同上 |
| 6 | 对称 secret 可被离线爆破 | `pkg/protect/key.go:78-81` |
| 7 | 密钥类型检测用朴素子串匹配（承认有更隐蔽绕过） | `pkg/protect/key.go:172-183` |
| 8 | passphrase 保护的密钥不支持 | `pkg/protect/key.go:187-188` |
| 9 | RSA < 2048 位拒绝 | `pkg/protect/key.go:216-218` |
| 10 | Ed25519 不能加密 | `pkg/protect/encrypt.go:31-46` |
| 11 | HTTP(S)/OCI 配置解压后 32 MiB 上限 | `docs/concepts/distribution/index.md` |
| 12 | 外部 ref 拼错静默跳过（不报错） | `pkg/teamloader/teamloader.go` |
| 13 | 循环引用靠深度上限 10 检测，不是图分析 | 同上 |
| 14 | 带 `routing.allowed_agents` 的 agent 不能被导入 | 同上 |

第 12 条值得展开 —— 它是「**静默失败**」的典型：

```go
// 来自 pkg/teamloader/teamloader.go
// maxExternalDepth is the maximum nesting depth for loading external agents.
// This prevents infinite recursion when external agents reference each other.
const maxExternalDepth = 10
```

用户写 `sub_agents: [code-reviewer]` 但名字拼错，**不报错，agent 就是不存在**。在安全语境下这是「fail open」—— 配置里少了一个本该有的 agent，系统照常跑，只是能力缺了一块。

第 14 条则是一个**很讲究的拒绝**：

```go
// 来自 pkg/teamloader/teamloader.go
	// Route targets live in the imported configuration and are not part of the
	// importing team, so they could resolve to an unrelated agent of the same name.
	if len(imported.Routing().AllowedAgents) > 0 {
		return nil, errors.Join(fmt.Errorf("agent %q declares routing.allowed_agents; routed agents cannot be imported because their route targets are not part of the importing team", imported.Name()), result.Dispose(context.WithoutCancel(ctx)))
	}
```

外部 agent 声明了 `routing.allowed_agents`，它想路由到的目标不在导入方团队里 —— **同名可能命中一个毫不相干的 agent**。所以宁可直接拒绝，也不让它「路由到同名 agent」。

---

## 六、多 Agent 编排：两趟加载 + 外部 agent 解析

### 6.1 两趟加载

`pkg/teamloader` 的加载分两趟：

1. **第一趟**：把所有 agent（含外部引用解析出来的）**构建出来**
2. **第二趟**：通过 `agent.WithSubAgents/WithHandoffs/WithForceHandoff/WithRouting` **打补丁建图边**

为什么要分两趟？因为 A 的 `sub_agents` 可能引用 B，而 B 的 `sub_agents` 可能引用 A —— 一次遍历无法完成拓扑。分两趟后，图的边是「后补」的，不受声明顺序影响。

工具方面，`transfer_task` 和 `handoff` 是**自动注入**的（依据团队里是否存在 `sub_agents` / `handoffs` 声明）—— 用户不需要手写工具声明。

### 6.2 外部 agent 的解析语义

```yaml
agents:
  root:
    model: openai/gpt-5
    instruction: Delegate tasks to the right sub-agent.
    sub_agents:
      - myorg/agent:tag             # auto-named "agent"
      - my_reviewer:myorg/reviewer  # explicitly named "my_reviewer"
```

语义要点：

- **本地优先**：本地定义的 agent 名**永远压过**外部引用
- **名字冲突是硬错误**：外部引用的派生名与本地 agent 名冲突 → 报错
- **只导入外部团队的 default agent**：外部团队里其它 agent 不会被整体导入
- **深度上限 10**：

```go
// 来自 pkg/teamloader/teamloader.go
// maxExternalDepth is the maximum nesting depth for loading external agents.
// This prevents infinite recursion when external agents reference each other.
const maxExternalDepth = 10
```

```go
// 来自 pkg/teamloader/teamloader.go
	depth := externalDepthFromContext(ctx)
	if depth >= maxExternalDepth {
		return nil, fmt.Errorf("maximum external agent nesting depth (%d) exceeded — check for circular references", maxExternalDepth)
	}
```

**注意这个注释**：循环引用不是被「检测」出来的，是被「撞到深度上限」发现的。这在报错信息里也如实反映了（"check for circular references" 是在提示，不是诊断结论）。

### 6.3 继承规则：能力继承，输入不继承

```go
// 来自 pkg/teamloader/teamloader.go
// inheritOptions carries a parent load's capability options (registries,
// resolver, expander, feature wrappers, strictness, model options) into the
// load of an external agent, so it is built under the same rules. Per-load
// inputs — working directory, model overrides, prompt files — are not
// inherited.
```

| 继承 | 不继承 |
|---|---|
| registries / resolver / expander | 工作目录 |
| code-mode / toon / deferred 包装器 | 模型覆盖 |
| strictness | prompt 文件 |
| model options / config versions | |

**「能力继承，输入不继承」** 是一条很干净的边界：外部 agent 在**同一套安全规则**下被构建（这是重要的 —— 不能让外部 agent 绕过 strictness 检查），但它不该继承调用方的具体工作目录和模型覆盖。

### 6.4 读取路径的信任边界

```go
// 来自 pkg/config/ocisource/ocisource.go
// ociReadMemoizer caches successful OCI reads for a short window, keyed by
// fully-qualified reference (registry host included, so references that
// differ only by registry can never share an entry). A single command
// invocation reads the same source several times (the sandbox-default probe
```

```go
// 来自 pkg/config/ocisource/ocisource.go
	// The memoization key must include the registry host: two references that
	// differ only by registry are distinct trust boundaries and must never
	// share cached bytes.
	cacheKey, err := remote.FullyQualifiedReference(a.reference)
```

```go
// 来自 pkg/config/ocisource/ocisource.go
	// A verified read must never be served to a reader holding a different
	// key (or none, or only the public half), so the key identity is part of
	// the cache key.
	if a.verifyKey != nil {
		cacheKey += "#" + a.verifyKey.Identity()
	}
```

**缓存键 = 引用（含 registry host）+ 密钥身份（含 private/public 半边）。** 两个设计点：

1. **registry host 进键** —— `evil.com/foo:1` 和 `docker.io/foo:1` 是**两个不同的信任边界**，不能共享缓存字节
2. **密钥身份进键** —— 用私钥验证过的字节，不能被只有公钥的读者复用（虽然验签结果一样，但**私钥验证还证明了持有私钥**这个更强的事实）

还有一条很细的处理：**降级读取不入缓存**。

```go
// 来自 pkg/config/ocisource/ocisource.go
// degradedReadError smuggles a successful-but-degraded read (registry
// unreachable, stale local copy served) out of the memoized closure as an
// error, so memoize does not cache it. Read unwraps it back into a success.
type degradedReadError struct {
	data []byte
}
```

registry 不可达时回退到本地缓存是**成功**（用户体验优先），但**绝不能缓存这个结果** —— 否则 registry 恢复后，本地那份过期内容会被反复返回。**「降级成功」必须标记出来，且不污染缓存。**

```go
// 来自 pkg/config/ocisource/ocisource.go
// 说明：以下为源码节选，函数体在节选边界处截断，故括号不成对。
// New returns a source reading the agent configuration stored in the OCI
// artifact at reference. The registry stays the source of truth; the local
// content store is a cache and offline fallback.
func New(reference string, opts ...Option) config.Source {
```

**「registry 是真相来源，本地 store 只是缓存和离线兜底」** —— 这一条保证了「本地缓存不会变成影子真相」。

---

## 七、RAG：索引生命周期挂在「定义」上，不挂在「Agent」上

### 7.1 配置形状

```yaml
rag:
  knowledge:
    docs: ["/path/to/knowledge"]
    strategies:
      - type: chunked-embeddings
        embedding_model: openai/text-embedding-3-small
        vector_dimensions: 1536
        database: "/path/to/rag.db"
agents:
  root:
    model: openai/gpt-4o
    toolsets:
      - type: rag
        ref: knowledge
```

`ref:` 是**和 MCP toolset 完全相同的间接机制** —— 一个命名资源，多个 agent 共享。

### 7.2 ⭐ 共享索引是一次 bug 修复的结果

```go
// 来自 pkg/teamloader/toolsets/rag_shared_test.go
// 说明：以下为源码节选，函数体在节选边界处截断，故括号不成对。
// Agents referencing one RAG definition must index and re-index each file
// once, not once per agent (https://github.com/docker/docker-agent/issues/4637).
func TestRAGReferencesShareOneIndex(t *testing.T) {
```

这个测试用一个会计数的假 embedding provider 验证：三个 agent 共享 `ref: knowledge` 时，**初始索引只跑一次**，文件变更后**只重新嵌入一次**。

**朴素设计（每个引用它的 agent 各建一份索引）会把 embedding 成本乘以 agent 数量。** 修复后的语义是：

- 索引的生命周期挂在 **RAG 定义**上，不是 agent 上
- 索引是**懒加载**的（`StartableToolSet.Start`，首次使用时才建）
- 文件 watcher 有 **2 秒 debounce** → 索引与文件系统之间是**最终一致**，不是同步一致

### 7.3 RAG 没有独立的凭据路径

```go
// 来自 pkg/teamloader/teamloader.go
	// Make model definitions available to toolset creators (e.g., RAG reranking)
	runConfig.Models = cfg.Models
	runConfig.Providers = cfg.Providers
	// Share the resolved provider registry so toolsets that build providers at
	// load time (e.g. RAG embeddings/reranking) use the same one as agent models.
	runConfig.ProviderRegistry = loadOpts.providerRegistry
```

**RAG 的 embedding 模型和 rerank 模型就是普通的 config model**，走和 Agent 对话模型完全相同的 provider registry。后果很直接：**如果 provider registry 里没有 `embedding_model` 那个 provider，RAG 建不出 embedder**。

这是一个很划算的设计 —— 不需要第二套凭据管理、不需要第二套 rate limit 处理、不需要用户在两个地方配 API key。

---

## 八、端到端：一次完整的「签名 → 分发 → 组合 → 运行」

```mermaid
sequenceDiagram
    participant A as 作者
    participant CLI as docker agent
    participant OCI as pkg/oci
    participant PR as pkg/protect
    participant REG as OCI Registry
    participant TS as pkg/teamloader
    participant OCIS as pkg/config/ocisource
    participant RUN as Agent Runtime

    Note over A,REG: 发布阶段
    A->>CLI: share push agent.yaml myorg/agent:v1 --key ed25519
    CLI->>OCI: PackageFileAsOCIToStore
    OCI->>OCI: config.Load(legacy.Register) → 解析 + 迁移
    OCI->>OCI: 自包含判定 → 保留原始字节或重新序列化
    OCI->>PR: NewStatement(ref, data, createdAt)
    PR->>PR: subject = {name: ref, digest: sha256(YAML)}
    PR->>PR: DSSE: PAE(payloadType, statement) → ed25519 签名
    PR-->>OCI: annotations[io.docker.agent.attestation] = base64(envelope)
    OCI->>REG: push manifest(annotations + layer)

    Note over A,RUN: 组合阶段
    A->>CLI: 用 YAML 声明 sub_agents: [myorg/agent:v1]
    CLI->>TS: teamloader.Load
    TS->>TS: 第一趟：建 agent
    TS->>OCIS: resolveExternalAgent("myorg/agent:v1")
    OCIS->>REG: pull
    REG-->>OCIS: manifest + layer
    OCIS->>OCIS: ⭐ verifyKey == nil → 不验签（默认路径）
    OCIS-->>TS: YAML 字节
    TS->>TS: 第二趟：打图边（WithSubAgents / WithHandoffs / WithRouting）
    TS->>RUN: 启动团队

    Note over TS,RUN: 运行阶段
    RUN->>RUN: root agent 收到消息
    RUN->>RUN: transfer_task 委派给子 agent（自动注入的工具）
```

图里标了星号的那一行，就是第 5.1 节说的那个缺口。

---

## 九、与同类项目对比

选三个最近邻：

| 维度 | **docker/docker-agent** | **modelcontextprotocol/registry**（MCP Registry） | **iflytek/skillhub**（SkillHub） | **nanoclaw**（容器化 Agent 运行时） |
|---|---|---|---|---|
| **制品是什么** | **可执行的 Agent 定义（YAML）** | MCP server 的**元数据** | Skill **包**（含审核/扫描流程） | 运行中的 Agent |
| **分发介质** | **OCI artifact（单 layer）** | 专用 JSON API + 命名空间 | 专用发布流水线（13 步） | 容器镜像（运行宿主） |
| **签名机制** | **DSSE + in-toto attestation** | 无（依赖生态原生元数据做归属证明） | 无（靠审核 + 扫描） | 无 |
| **能不能直接跑** | ✅ `docker agent run ref:tag` | ❌ 只提供元数据 | ❌ 需人工审核后安装 | ✅ 但容器是宿主 |
| **制品能否组合** | ✅ registry agent 直接当 sub_agent | ❌ 只做发现 | ✅ 按版本组合 | ❌ |
| **信任模型** | **持钥者发布**（对称/非对称） | 生态原生声明（OAuth/DNS/HTTP） | 组织内审批 | 容器运行时边界 |
| **核心问题** | **Agent 怎么被分发和信任** | MCP server 从哪来 | Skill 怎么被治理 | Agent 怎么被隔离 |

**设计差异的本质**：

- **MCP Registry / SkillHub 是「目录」范式** —— 它们回答「**有哪些东西存在、从哪拿、凭什么可信**」，托管的是元数据，制品本体在别处
- **docker-agent 是「制品」范式** —— 它回答「**这个 Agent 是什么、由谁发布、能否验证**」，托管的就是制品本体，且**能直接执行**
- **nanoclaw 是「运行时」范式** —— 容器是 Agent 的**运行宿主**；docker-agent 里容器是 Agent **定义的载体**

一个有意思的对照：**MCP Registry 明确说 OCI 和 MCPB 完全不被覆盖**（它的恶意软件扫描章节里写着「OCI 和 MCPB 完全不被覆盖」），而 docker-agent 恰好就是往 OCI registry 里塞东西 —— 但塞的是 **Agent**，不是 MCP server。**两个项目在同一个 registry 里说着不同的话，这个对比本身就说明了范式差异。**

---

## 十、优缺点分析

### 10.1 左侧：架构简洁性 / 扩展性 / 易用性

| 优点 | 具体表现 |
|---|---|
| **生态复用最大化** | 不用发明新的分发协议 —— Docker Hub / GHCR / Harbor / 镜像扫描 / digest 寻址 / 离线仓库全部现成 |
| **供应链标准件** | 用 DSSE + in-toto，而不是自造签名格式；cosign / in-toto 工具链可直接消费 |
| **配置版本化做到底** | v0..v15 冻结 + 唯一迁移桥 + 历史解析器 opt-in；Agent 定义能存十年 |
| **严格/宽松二分** | 绑定安全的字段严格、未来扩展的字段宽松；predicateType URI 即版本 |
| **能力继承/输入不继承** | 外部 agent 在同一套安全规则下构建，不继承调用方的工作目录和模型覆盖 |
| **降级成功不入缓存** | registry 不可达时的本地回退不会污染缓存，下次自动重试 |
| **RAG 无独立凭据路径** | embedding/rerank 复用 agent 的 provider registry，一处配置 |
| **零代码起步** | `docker agent new` 交互式生成配置；`docker agent run` 直接跑 |

### 10.2 右侧：性能 / 复杂度 / 维护性

| 代价 | 具体表现 |
|---|---|
| **外部 agent 签名验证默认关闭** | 机制完整但默认不接线（5.1 节） |
| **tag 引用每次运行往返 registry** | 每个未 pin 的外部 sub-agent 启动时多 1-2 秒；registry 异常时会卡住启动 |
| **同 tag 回滚不被检测** | 必须 digest pinning 才安全 |
| **manifest annotations 未认证** | 不能基于 `authors` / `licenses` / `revision` 做策略 |
| **cosign 生态工具发现不了 attestation** | 因为不是 Referrers artifact |
| **加密不隐藏 YAML** | 加密模式容易被误解为「保密模式」 |
| **配置体积不小** | 93 个一级包、`pkg/tui` 689 文件、`pkg/hooks` 99 文件、`pkg/modelsdev` 3.3MB 模型目录快照 —— 二进制体积和构建时间有成本 |
| **配置迁移链要维护** | 16 个冻结版本，每次破坏性变更都要新开一个版本目录 |
| **RAG 索引最终一致** | watcher 2 秒 debounce，不是同步一致 |

**一个观察**：这个项目的复杂度分布很不均匀 —— **信任层（`pkg/protect`，7 个文件）做得极为精致，而运行层（`pkg/tui` 689 文件）相对粗放**。这是对的取舍：运行层的复杂度是「功能复杂度」，信任层的复杂度是「安全复杂度」，后者错一次就是安全事故。

---

## 十一、实践：从零到跑起来

### 11.1 安装

README 和 AGENTS.md 给了三条路径：

```bash
# Docker Desktop 4.63+ —— docker-agent CLI 插件已预装
docker agent

# Homebrew
brew install docker-agent
# 或者把二进制软链到 CLI 插件目录
ln -s "$(which docker-agent)" ~/.docker/cli-plugins/docker-agent

# GitHub Releases 下载二进制后同样软链
```

### 11.2 最小 Agent 配置

```yaml
# agent.yaml
agents:
  root:
    model: openai/gpt-5-mini
    description: A helpful AI assistant
    instruction: |
      You are a knowledgeable assistant that helps users with various tasks.
      Be helpful, accurate, and concise in your responses.
    toolsets:
      - type: mcp
        ref: docker:duckduckgo
```

```bash
export OPENAI_API_KEY=your-key
docker agent run agent.yaml
```

### 11.3 签名发布与验证拉取

```bash
# 签名发布（用 Ed25519 私钥）
docker agent share push ./agent.yaml myorg/agent:v1 \
  --key file://~/.ssh/id_ed25519

# 验证拉取（用公钥）
docker agent share pull myorg/agent:v1 \
  --key file://~/.ssh/id_ed25519.pub
```

拉取成功时打印的内容全部来自**签名内的 statement**：

```console
Pulling agent myorg/agent:v1
Verified signature (ed25519)
  image:   index.docker.io/myorg/agent:v1
  digest:  sha256:889871ef7773a7f535b04b7c79c456ce7f0f70983a3f073d33b2cee07f9939dc
  created: 2026-09-11T08:30:00Z
Agent saved to myorg_agent:v1.yaml
```

### 11.4 加密发布（对称）

```bash
# 生成随机 secret（不要用密码 —— 明文 YAML 在旁边，MAC 就是离线 oracle）
openssl rand -hex 32 > agent.key

docker agent share push ./agent.yaml myorg/agent:v1 \
  --key file://agent.key --encrypt
```

### 11.5 直接从 registry 运行

```bash
docker agent run docker.io/username/my-agent:latest
docker agent run myorg/agent:tag              # Docker Hub 简写

# 从 registry 启动多 agent 团队中的某一个
docker agent run docker.io/username/dev-team:latest -a developer
```

### 11.6 本地开发：绕过 registry

```bash
python3 -m http.server 8080
docker agent run http://localhost:8080/agent.yaml
```

> Agent configurations loaded from HTTP(S) URLs or OCI artifacts are limited to 32 MiB after decompression.

### 11.7 用 registry agent 组团队

```yaml
agents:
  root:
    model: openai/gpt-5
    description: Coordinator
    instruction: Delegate tasks to the right sub-agent.
    sub_agents:
      - myorg/agent:tag             # 自动命名为 "agent"
      - my_reviewer:myorg/reviewer  # 显式命名
```

**生产环境请用 digest 而不是 tag**：

```yaml
sub_agents:
  - myorg/agent@sha256:889871ef7773a7f535b04b7c79c456ce7f0f70983a3f073d33b2cee07f9939dc
```

### 11.8 暴露为 MCP / A2A / API

```bash
docker agent serve mcp ./agent.yaml    # 作为 MCP server
docker agent serve a2a ./agent.yaml    # 作为 A2A server
docker agent serve api                 # 启动 API server
```

API server 支持从 registry 启动并自动刷新：

```bash
docker agent serve api docker.io/username/agent:latest --pull-interval 10
```

---

## 十二、趋势判断与工程经验提炼

### 12.1 三条趋势判断

**趋势一：「Agent 制品化」会成为 Agent 平台的标准能力。**

2026 年 H1 的主流做法是「Agent 是一段代码 / 一份配置 / 一个 prompt」；H2 开始，「Agent 是一份带签名的制品」正在成为事实标准。Docker Agent 把**容器镜像的分发模型**整套搬过来，等于跳过了「Agent 到底该怎么打包」这个问题的所有争论 —— 因为答案已经被 Docker 生态验证了十年。

更关键的是**它复用了整套现成基础设施**。一个团队要自建「Agent 注册表」，要重新解决认证、寻址、镜像扫描、离线仓库、跨云拉取 —— 而用 OCI，这些全是白送的。

**趋势二：供应链安全会成为 Agent 分发的准入门槛，而不只是「最佳实践」。**

`pkg/protect` 的设计水平（DSSE + in-toto、严格/宽松二分、keyid 不参与决策、非对称加密必须签名）已经超过了很多传统软件制品的做法。当 Agent 定义开始像代码一样被第三方分发，「这个 Agent 是谁发布的、有没有被改过」就会从「nice to have」变成「必须有」。

**趋势三：「Agent 即制品」会催生一个新的制品类型市场。**

现在往 registry 里推 Agent 的，主要还是开发者自己和平台厂商。但一旦 Agent 定义能签名、能版本化、能组合，**就会出现「Agent 商店」** —— 而这正是 MCP Registry 和 SkillHub 想做但没做成的事（它们托管元数据，托管不了可执行制品）。

### 12.2 ⭐⭐⭐ 可迁移的工程经验（本节最值钱的部分）

**1. 严格 / 宽松二分：把「绑定安全性」和「未来会扩展」分开解析**

绑定安全性的字段（`_type` / `subject` / `predicateType`）用 `DisallowUnknownFields` 严格解析并**拒绝**未知字段；未来会扩展的字段（predicate）用 `json.RawMessage` 保留原样、未知字段进 `Unknown` map、未知类型返回「读不懂但不失败」。

**版本号用 URI 表达，而不是用「必须认识的字段列表」表达。** 这条可以直接搬到任何需要长期兼容的元数据格式上 —— 任何配置 schema、任何 API 版本、任何 Agent 描述格式。

**2. keyid 这类「自称标识自己」的字段，在被认证之前绝不能用来做选择决策**

`verification tries every signature` —— 遍历所有签名而不是按 keyid 挑一个。这条规则适用于任何带多签/多签者/多密钥的协议。

**3. 验签后不得重新序列化被签字节**

`Verification covers the exact bytes it decodes to, never a re-serialized copy.` —— 先验签，再用验签时那份字节去解析。跨语言（Go / TypeScript / Python）协作时，这是隐蔽 bug 的高发区。

**4. 缓存键必须包含完整的信任边界**

这里同时放了两样东西：**registry host**（不同 registry = 不同信任边界）+ **密钥身份**（私钥验证 ≠ 公钥验证）。任何「按引用缓存远端内容」的系统都应该照抄这个。

**5. 降级成功必须显式标记，且不污染缓存**

registry 不可达时的本地回退是成功，但**绝不能缓存**，否则恢复了也回不来。实现手法很巧妙：用 `degradedReadError` 把成功「伪装成错误」逃出 memoize 闭包，再在外层解包回成功。

**6. 密钥类型检测要 fail closed，且要承认自己的检测是保守近似**

「坏掉的公钥绝不能悄悄降级成 HMAC 密钥」；同时用注释写明「我们用的是朴素子串匹配，理论上还有更隐蔽的绕过」。

**7. 对称密钥的长度下限应该由威胁模型决定，而不是习惯**

「明文 YAML 就在旁边 + MAC 在旁边 = 离线 oracle」→ 所以至少 16 字节随机 material，**不要用人写的密码**。

**8. 非对称加密不能替代签名**

只有公钥的人也能加密。所以「加密模式」在非对称密钥下**必须**同时签名 —— 这同时堵住了降级攻击。

**9. 「Agent 的定义」必须有明确的「自包含」判定**

哪些情况下要内联外部引用、哪些情况下要重新序列化、为什么 —— 这些必须写清楚。Docker Agent 的三条判定（HCL / `instruction_file` / 无 version）就是一份可执行的自包含契约。

**10. 索引的生命周期挂在「定义」上，不是挂在「使用者」上**

RAG 的共享索引是 bug 修复（issue #4637）的产物。**共享对象的生命周期应该由共享的那份定义决定**，而不是由引用它的每个 agent 决定 —— 否则成本会随使用者数量线性膨胀。

### 12.3 如果你要自建一套

从 Docker Agent 的设计里能直接抄走的最小可行方案：

```
1. Agent 定义 → 打包成单 layer OCI artifact（mediaType: application/yaml）
2. 自包含判定 → 外部引用一律内联，保证「任何机器上跑出一样结果」
3. 签名 → DSSE Envelope + in-toto Statement v1，subject = {name: 发布引用, digest: sha256(YAML)}
4. PAE 绑定 payloadType，keyid 不参与决策，验签后不重新序列化
5. statement 严格 / predicate 宽松，predicateType URI 作版本
6. 验签缓存键 = 引用(含 registry host) + 密钥身份
7. 显式记录「签名覆盖什么 / 不覆盖什么」，并把不覆盖的部分在文档里写死
8. 关键决策：验证 key 是「配置项」还是「嵌入方的代码选项」？
   —— Docker Agent 选了后者，导致默认不验证。选前者才能让信任关系可审计、可版本化、可随 Agent 一起分发。
```

第 8 条尤其值得强调：**当「Agent 即制品」的范式成立，「你信任谁」就应该是 Agent 定义的一部分（可审计、可版本化、可分发），而不是宿主应用的编程选项。** 这可能是 docker-agent 下一步最该补的一块。

---

## 附录：关键资源

| 资源 | 位置 |
|---|---|
| 仓库 | https://github.com/docker/docker-agent |
| 文档站 | https://docs.docker.com/ai/docker-agent/ |
| 分发概念文档 | `docs/concepts/distribution/index.md`（含完整的「签名覆盖什么」表格） |
| 多 Agent 概念文档 | `docs/concepts/multi-agent/index.md` |
| 签名核心 | `pkg/protect/`（attestation.go / sign.go / key.go / encrypt.go / annotations.go） |
| 制品打包 | `pkg/oci/package.go` |
| OCI 读取 + 验证 | `pkg/config/ocisource/ocisource.go` |
| 默认接线（含缺口注释） | `pkg/teamloader/defaults/defaults.go:46-50` |
| Agent 配置 schema | `agent-schema.json` |
| 配置迁移桥 | `pkg/config/legacy/register.go` |
| License | Apache-2.0 |
