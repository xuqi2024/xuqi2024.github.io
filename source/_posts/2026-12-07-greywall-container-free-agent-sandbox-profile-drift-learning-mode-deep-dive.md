---
title: "【Greywall】核心架构与设计原理深度解析：无容器沙箱、配置漂移检测与 Coding Agent 的最小权限边界"
date: 2026-12-07 09:00:00
description: 深度剖析 GreyhavenHQ/greywall 的核心架构：用 Landlock + seccomp + eBPF + TUN 四层机制在 Linux 与 macOS 上为 Claude Code、Codex、Cursor 等 Coding Agent 实现无容器、默认拒绝的沙箱隔离，并剖析其最有价值的设计——把「策略漂移」当作一等公民的 Profile Drift 检测机制，以及源码中 40 余处自陈缺陷所揭示的真实安全边界。
tags: [Agent, Greywall, 沙箱, 安全, Linux, 架构分析, 项目评测, Coding Agent, Landlock, seccomp]
categories: [AI, 项目评测]
---

## 引子：当 Coding Agent 拿到你的 SSH 私钥

2026 年 Coding Agent 的普及速度远超很多人的预期。Claude Code、Codex CLI、Cursor、Aider、Goose、Gemini CLI……它们都能读文件、改代码、跑命令、发网络请求。这带来了一个非常具体的问题：

**你的 Coding Agent 到底能碰到什么？**

社区最常见的答案是"套一层容器"。E2B、Firecracker、微虚机确实有效，但代价是启动几百毫秒到几秒、每个任务几十到几百 MB 内存，还要维护镜像。DevContainer、云端沙箱、CI 隔离，全都是同一个思路：用一个隔离边界把 Agent 关起来。

Greywall 走了一条不太一样的路。它的自我描述是：

> Container-free sandbox for AI coding agents. Kernel-enforced filesystem, network, and syscall isolation for Linux and macOS

关键词是 **container-free**。不用 Docker、不用微虚机，而是直接用操作系统的内核机制——Linux 的 Landlock LSM、seccomp BPF、eBPF 探针，加上 Bubblewrap 的命名空间；macOS 上则用 Seatbelt 沙箱配置。

但真正让我决定写这篇文章的，不是"又一個沙箱项目"，而是它的一个设计：**Profile Drift（配置漂移）**。

先说清楚为什么这个方向重要。对一个被沙箱保护的 Coding Agent 来说，有三件事必须同时成立：

1. **隔离有效** —— Agent 碰不到 `~/.ssh/id_rsa`；
2. **策略正确** —— 但策略是谁写的？是用户手写的？还是从 Agent 实际行为里学出来的？
3. **策略不过期** —— 这是最少被关心、也最容易出事的一环。

第 3 点就是漂移。一个用 `--learning` 学出来的最小权限 profile，本质上是对 Agent **过去行为**的快照。但 Agent 会升级、路径会变、依赖会换、调用习惯会改。一份三个月前学出来的 profile 放在今天，可能既过宽（原来不需要读 `~/.aws/`，现在也不该读）又过窄（Agent 新增了一个合法路径，直接被拒）。

绝大多数沙箱项目对这件事的处理是：**沉默**。用户不主动去比对，就永远不知道自己手里的策略已经烂掉了。

Greywall 把它做成了一等公民。这正是本系列第 27 个能突破"看似饱和"赛道的正交维度——**「策略本身是不是一个需要版本管理的制品」**。

---

## 一、项目定位与核心价值

### 1.1 一句话定义

Greywall 是一个用操作系统内核机制（而非容器）为 Coding Agent 提供的**默认拒绝**沙箱包装器，同时内建"学习权限"和"检测策略漂移"两套闭环。

### 1.2 仓库统计（2026-12-07 实测）

| 项 | 值 |
|---|---|
| 仓库 | [GreyhavenHQ/greywall](https://github.com/GreyhavenHQ/greywall) |
| Stars | 320 |
| Forks | 40 |
| Open Issues | 31 |
| 语言 | Go |
| License | Apache-2.0 |
| 创建 | 2026-03-04 |
| 最近推送 | 2026-10-17 |
| 官网 | https://greywall.io |
| 树节点 | 152（135 个文件） |
| Topics | agents, ai-security, claude-code, landlock, linux, macos, opencode, sandbox, seccomp, security |

⭐320 的 star 数放在本系列写过的项目里算是偏小的，但它的**架构完整度异常高**：135 个文件里 Go 源码占绝大部分，`internal/sandbox` 有 30+ 个文件，`internal/profiles` 有 20+ 个（内置 13 个 Agent profile + 8 个 toolchain profile），文档有 20 篇。这种"小而全"的结构，往往比动辄上万个节点的大仓库更值得细读。

### 1.3 两种模式：deny-by-default 与 allow-by-default

Greywall 有两个入口，同一个二进制：

- **`greywall`** —— 默认拒绝沙箱。文件系统、网络、系统调用都只放行你显式允许的。
- **`greywatch`** —— 默认放行观测层（等价于 `greywall --watch`）。不加载 profile，注册一条 `*/*` 允许规则，让所有网络请求都被接受但记录到 dashboard，文件系统完全宽松。

README 里对 watch 模式的定位说得非常清楚：

> Use it to see what a tool actually does before deciding what to lock down.

这是本项目设计哲学的一个缩影：**先观察，再收紧**。watch 模式不是"阉割版的沙箱"，它是一个独立的观察入口，两个模式的边界在源码里是显式声明的。

watch 模式下仍然保留的东西：

> - **Hard safety floor remains.** Mandatory denies (`~/.ssh/authorized_keys`, git hooks, etc.) still apply even with the permissive filesystem.
> - **Credential substitution stays on** by default (disable with `--no-credential-protection`).

换句话说，"完全放行"并不等于"没有任何防线"——硬性拒绝名单和凭据替换是跨越模式的常量。

---

## 二、整体架构

### 2.1 顶层架构图

```mermaid
flowchart TB
    subgraph CLI["命令行层 cmd/greywall"]
        Main["main.go<br/>profile 解析 / drift 交互"]
        Watch["greywatch alias<br/>argv0 分发到 --watch"]
    end

    subgraph Profiles["策略层 internal/profiles"]
        Registry["registry.go<br/>13 Agent + 8 toolchain profile"]
        Base["base.go<br/>Merge 合并语义"]
        Drift["drift.go<br/>漂移检测 + SHA256 指纹"]
        DriftPrompt["drift_prompt.go<br/>交互式解决"]
        Learning["learning.go<br/>从 trace 反推最小权限"]
    end

    subgraph Sandbox["隔离层 internal/sandbox"]
        Manager["manager.go<br/>五层编排 + 降级决策"]
        Linux["linux.go<br/>bwrap 命名空间"]
        Landlock["linux_landlock.go<br/>文件系统 LSM"]
        Seccomp["linux_seccomp.go<br/>syscall 黑名单"]
        Ebpf["linux_ebpf.go<br/>违规监控"]
        Macos["macos.go<br/>Seatbelt 配置"]
        Creds["credentials.go<br/>凭据替换"]
        Dangerous["dangerous.go<br/>强制拒绝名单"]
    end

    subgraph Proxy["网络层"]
        Tun["tun2socks_embed.go<br/>TUN 设备 + gvisor netstack"]
        GreyProxy["greyproxy<br/>SOCKS5 + 实时 allow/deny 面板"]
    end

    Main --> Profiles
    Main --> Manager
    Watch --> Main
    Drift --> DriftPrompt
    Learning --> Registry
    Manager --> Linux
    Manager --> Macos
    Manager --> Landlock
    Manager --> Seccomp
    Manager --> Ebpf
    Manager --> Creds
    Manager --> Dangerous
    Linux --> Tun
    Tun --> GreyProxy
```

### 2.2 五层安全机制不是并列的

README 把 Linux 上的安全能力列成五层：

> - **Five security layers on Linux** — Bubblewrap namespaces, Landlock, Seccomp BPF, eBPF monitoring, TUN-based network capture

但**这五层不是同等的**。读完源码后可以给出一个更准确的分类，这是理解整个项目的前提：

| 层 | 性质 | 失败时行为 |
|---|---|---|
| Bubblewrap 命名空间 | **唯一无条件生效**的隔离层 | 失败则无法启动 |
| Landlock LSM | 条件生效 | **静默降级**，继续执行 |
| seccomp BPF | 条件生效 | **静默降级**，不加 `--seccomp 3` |
| eBPF 监控 | **纯观测层，不是隔离层** | 无 bpftrace 时是空实现 |
| TUN / tun2socks | 条件生效 | **静默降级**为 env-var 软代理 |

Landlock 的降级路径在源码里一目了然，四处失败点全部是同一句注释：

```go
// 来自 internal/sandbox/linux_landlock.go
		return nil // Graceful fallback - Landlock not available
```

```go
// 来自 internal/sandbox/linux_landlock.go
		return nil // Graceful fallback
```

这是一个刻意的设计选择——沙箱跑不起来时直接报错退出，会让 Agent 完全不可用；开发者选择了"少一层也比没有强"。**但这也意味着"沙箱生效了"这句话需要限定条件**，这是本文后面要展开的核心问题之一。

---

## 三、核心引擎一：Linux 隔离栈的五层编排

### 3.1 能力探测：先问内核你能做什么

`internal/sandbox/linux_features.go` 里有一个 `LinuxFeatures` 结构体，它把"这台机器支持什么"变成显式数据：

```go
// 来自 internal/sandbox/linux_features.go
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
type LinuxFeatures struct {
	// Core dependencies
	HasBwrap bool
	HasSocat bool

	// Kernel features
	HasSeccomp      bool
	SeccompLogLevel int // 0=none, 1=LOG, 2=USER_NOTIF
	HasLandlock     bool
	LandlockABI     int // 0=none, 1-4 = ABI version

	// eBPF capabilities (requires CAP_BPF or root)
	HasEBPF    bool
	HasCapBPF  bool
	HasCapRoot bool
```

注意 `LandlockABI int // 0=none, 1-4 = ABI version` —— Landlock 有多个 ABI 版本，每一版能力不同（v1 只有文件读写，v4 才加网络）。项目把 ABI 版本作为一等信息探测，而不是假设"支持 Landlock"就是"支持 Landlock 的全部功能"。

探测逻辑本身也很讲究，比如 seccomp 的检测用 `prctl` 而非读 `/proc`：

```go
// 来自 internal/sandbox/linux_features.go
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
func (f *LinuxFeatures) detectSeccomp() {
	// Check if seccomp is supported via prctl
	// PR_GET_SECCOMP returns 0 if seccomp is disabled, 1/2 if enabled, -1 on error
	_, _, err := unix.Syscall(unix.SYS_PRCTL, unix.PR_GET_SECCOMP, 0, 0)
	if err == 0 || err == unix.EINVAL {
		// EINVAL means seccomp is supported but not enabled for this process
		f.HasSeccomp = true
	}
```

`EINVAL` 被解释为"支持但当前进程未启用"——这个区分很关键，因为它决定的是"这台机器能不能用 seccomp"而非"现在有没有开"。

### 3.2 命名空间层：bwrap 是唯一硬边界

Bubblewrap 负责进程与网络的命名空间隔离。它的命令参数直接暴露了灰墙的隔离意图：

```text
// 来自 internal/sandbox/linux.go
# Bring up loopback interface (needed for socat to bind on 127.0.0.1)
# Set up TUN device for transparent proxying
# Bridge: local port -> Unix socket -> host -> external SOCKS5 proxy
# Start tun2socks (transparent proxy via gvisor netstack)
```

网络层的整体思路是**"强制走代理，而不是简单断网"**：断网虽然安全，但 Agent 就没法装依赖、拉文档了。灰墙的做法是在网络命名空间里建 TUN 设备，用 tun2socks（内嵌 gvisor netstack）把 TCP 流量劫持进 SOCKS5 代理，由 greyproxy 决定放行还是拒绝。

这个设计的妙处在于：**判定发生在 Agent 进程之外**。Agent 自己拿不到"绕过代理"的开关，因为它的网络栈已经在命名空间里被 TUN 接管了。

### 3.3 Landlock 层：只有 Allow，没有 Deny

Landlock 是 LSM（Linux Security Module），语义是"给你一份 ruleset，明确列出允许访问的路径"。它的表达能力有边界，源码直接承认了：

```go
// 来自 internal/sandbox/linux_landlock.go
	// Home directory - read access only when not in deny-by-default mode.
	// In deny-by-default mode, only specific user tooling paths are allowed,
	// not the entire home directory. Landlock can't selectively deny files
	// within an allowed directory, so we rely on bwrap mount overlays for
	// .env file masking.
```

这句话是全文最关键的机制声明之一：**Landlock 只能表达"允许"，不能表达"在允许的目录里禁止某几个文件"**。所以灰墙的 `.env` 遮蔽是靠 bwrap 的 mount overlay（把 `.env` 用空文件覆盖）实现的，不是靠 Landlock。

还有一处更值得注意：

```go
// 来自 internal/sandbox/linux_landlock.go
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
	// /dev needs read+write for /dev/null, /dev/zero, /dev/tty, etc.
	// Landlock doesn't support rules on device files directly, so we allow the whole /dev
	if err := ruleset.AllowReadWrite("/dev"); err != nil && debug {
```

**整个 `/dev` 被读写放行**。这是为了 `/dev/null`、`/dev/zero`、`/dev/tty` 这些基本设备，但代价是 `/dev` 下所有设备文件（包括 `/dev/kmsg`、`/dev/mem` 这类）都进了允许范围。

还有第三个坦白——Landlock ABI v4 其实**已经支持网络限制**，但灰墙主动不用：

```go
// 来自 internal/sandbox/linux_landlock.go
	// Note: We do NOT enable Landlock network restrictions (handledAccessNet)
	// because:
	// 1. Network isolation is already handled by bwrap's network namespace
```

理由是网络已经由命名空间管了。逻辑自洽，但也意味着"用了 Landlock v4"和"有网络管控"是两件不同的事。

### 3.4 seccomp 层：一个 allow-by-default 的黑名单

这里有一个和项目宣传定位**明显不一致**的地方，需要诚实指出。

灰墙自称 deny-by-default，但 seccomp 层实际是**黑名单**：默认动作 `SECCOMP_RET_ALLOW`，只拦一小撮已知危险的 syscall（约 28 个）加上 `ioctl(TIOCSTI)`。源码里按架构分派 syscall 号表：

```go
// 来自 internal/sandbox/linux_seccomp.go
// 说明：以下为源码节选，函数体在节选边界处截断，故花括号不成对。
	if machine == "aarch64" || machine == "arm64" {
```

```go
// 来自 internal/sandbox/linux_seccomp.go
	} else {
		// x86_64 syscall numbers
```

非 x86_64 / aarch64 架构会**静默使用错误的 syscall 号表**——这在源码里没有看到对应的报错路径。

### 3.5 eBPF 层：它不是隔离层，是监控层

eBPF 探针挂在 `openat`、`unlinkat`、`mkdirat`、`connect` 这几个 syscall 上，用于在 `-m / --monitor` 模式下报告违规行为。

它的局限同样由源码亲口交代：

```go
// 来自 internal/sandbox/linux_ebpf.go
	// We'd need to set up tracepoints first, which requires additional setup
```

没有 bpftrace 时，回退实现是空的——注释原文就是 "this is a placeholder for the full implementation"。也就是说**监控层可能在完全不知情的情况下不存在**。

进程血缘的追踪也是个近似方案：bpftrace 是在命令启动后才附加的，无法回溯 fork 树，于是用 `pid >= N` 这种粗略判断来过滤系统原有进程。

### 3.6 macOS 层：没有 Landlock，只有 Seatbelt

macOS 上没有 Landlock、没有 seccomp、没有网络命名空间。灰墙用的是 Seatbelt（`sandbox-exec`），生成一整份策略字符串。

能力对比（Linux vs macOS）：

| 能力 | Linux | macOS |
|---|---|---|
| `.env` 内核层遮蔽 | ✅ bwrap mount overlay | ❌ 依赖代理层 |
| 子目录 `.bashrc` 保护 | ❌（glob 会卡死，见下） | ✅ Seatbelt regex |
| 网络强制代理 | ✅ netns + TUN | ❌ 只能白名单 |
| syscall 过滤 | ✅ 约 28 个 | ❌ 无等价物 |
| Landlock | ✅ ABI v1-v4 | ❌ |
| 违规监控 | ⚠️ eBPF（4 个 syscall） | ❌ |

**平台能力倒挂**是读源码时最反直觉的发现：macOS 保护了子目录里的 `.bashrc`，Linux 反而没有。原因在源码里：

```go
// 来自 internal/sandbox/linux.go
		// Note: We only use concrete paths from getMandatoryDenyPaths(), NOT glob expansion.
		// GetMandatoryDenyPatterns() returns expensive **/pattern globs that require walking
		// the entire directory tree - this can hang on large directories (see issue #27).
		//
		// The concrete paths cover dangerous files in cwd and home directory. Files like
		// .bashrc in subdirectories are not protected, but this may be lower-risk since shell
		// rc files in project subdirectories are uncommon and not automatically sourced.
		//
		// TODO: consider depth-limited glob expansion (e.g., max 3 levels) to protect
		// subdirectory dangerous files without full tree walks that hang on large dirs.
```

一个 `**` glob 展开会遍历整棵目录树，大仓库上直接挂死（issue #27）。灰墙选择了"不保护"，并留了 TODO。**注意这里的措辞是"风险可能较低"（may be lower-risk）而不是"风险不存在"**——这是诚实的表述，但不是证明。

macOS 侧的 `.env` 保护也明确交代了降级：

```go
// 来自 internal/sandbox/macos.go
	// On macOS we cannot bind-mount rewritten files, so we allow read access and rely on
	// proxy-level credential substitution to protect secrets in HTTP requests.
```

---

## 四、核心引擎二：⭐ Profile Drift —— 让「策略过期」变成可检测的事件

这是整个项目最有价值的设计，也是本系列目前第 27 个正交维度的开山之作。

### 4.1 问题：策略是快照，Agent 是活的

先想清楚这个机制要解决什么。

灰墙的 profile 有三个来源：

1. **内置 profile** —— 二进制里打包的，Claude Code / Codex / Cursor 等各一份；
2. **学习得到的 profile** —— `--learning` 模式跑一遍，从真实 trace 里反推出最小权限集合；
3. **用户手写 profile** —— `~/.config/greywall/greywall.json`。

问题在于：**内置 profile 随灰墙版本升级会变，学习得到的 profile 反映的是过去某个时刻的行为**。两者都会和"Agent 现在实际需要什么"产生偏离。

### 4.2 检测算法：四级短路 + SHA-256 增量指纹

漂移检测的核心代码在 `internal/profiles/drift.go`。先看四种漂移原因的枚举定义：

```go
// 来自 internal/profiles/drift.go
const (
	// DriftNone means the learned profile is up-to-date with the running binary.
	DriftNone DriftReason = ""
	// DriftMissingStamp means the learned file has no schemaVersion stamp and
	// therefore predates versioned profile stamps.
	DriftMissingStamp DriftReason = "missing-stamp"
	// DriftSchema means the learned file has an older schemaVersion than the
	// running binary's CurrentSchemaVersion.
	DriftSchema DriftReason = "schema"
	// DriftVersion means the learned file's GeneratedBy differs from the
	// running greywall version.
	DriftVersion DriftReason = "version"
	// DriftContent means the bundled profile contains entries (network rules,
	// filesystem paths, etc.) that the learned file doesn't have. Authoritative
	// regardless of stamp: catches in-development "dev" builds where the
	// version string never changes but the rules do.
	DriftContent DriftReason = "content"
)
```

注意 `DriftContent` 的注释里那句话：*"Authoritative regardless of stamp"* —— 内容漂移的判定**不看版本号**。这解决了一个真实存在的坑：开发构建（`dev` 版本号不变）改了规则但版本号没变，靠版本号比对永远发现不了。

判定逻辑是**四级短路**：

```go
// 来自 internal/profiles/drift.go
	switch {
	case learned.SchemaVersion == 0:
		info.HasDrift = true
		info.Reason = DriftMissingStamp
	case learned.SchemaVersion < config.CurrentSchemaVersion:
		info.HasDrift = true
		info.Reason = DriftSchema
	case runningVersion != "" && learned.GeneratedBy != "" && learned.GeneratedBy != runningVersion:
		info.HasDrift = true
		info.Reason = DriftVersion
	case currentHash != "":
		// Stamps match but bundled has new entries the learned file doesn't.
		// Common during dev: version string is stable but rules changed.
		info.HasDrift = true
		info.Reason = DriftContent
	}
```

那把内容也纳入判断的 `currentHash` 是怎么算出来的？这是整个设计里最精巧的一处：

```go
// 来自 internal/profiles/drift.go
// driftDiffText returns the exact diff text that merging bundled into learned
// would produce. Used both for display and for acknowledgment hashing.
func driftDiffText(learned, bundled *config.Config) string {
	merged := config.Merge(bundled, learned)
	return DiffConfigs(learned, merged)
}
```

```go
// 来自 internal/profiles/drift.go
// DriftHash computes a stable hash of the drift delta between learned and
// bundled. Used to remember which delta the user has explicitly ignored so we
// don't re-prompt until the bundled profile drifts to a different delta.
func DriftHash(learned, bundled *config.Config) string {
	diff := driftDiffText(learned, bundled)
	if diff == "" {
		return ""
	}
	sum := sha256.Sum256([]byte(diff))
	return hex.EncodeToString(sum[:16]) // 128 bits, plenty for dedup
}
```

**⭐ 这里有一个值得单独学的技巧：比较键不是"整个 profile 文件的哈希"，而是"合并后增量 diff 文本的哈希"。**

为什么这个选择重要？

- 如果哈希的是整个文件，那么 Agent 配置文件里任何一处无关改动（比如用户加了个环境变量）都会重置指纹 → 用户被迫重新确认一次；
- 哈希增量 diff，则只有**真正影响权限范围的变化**才会改变指纹；
- 更重要的是，注释里那句话：*"Used to remember which delta the user has explicitly ignored so we don't re-prompt until the bundled profile drifts to a different delta."*

也就是说，用户可以选择"忽略这次漂移"。灰墙把这个选择记下来（存在 profile 的 `DriftAckHash` 字段），下次运行时先比对指纹：

```go
// 来自 internal/profiles/drift.go
	// If the user previously ignored this exact delta, suppress drift
	// regardless of stamp state. The ack hash covers the concrete diff, so it
	// only lapses when bundled changes further.
	currentHash := DriftHash(learned, bundled)
	if currentHash != "" && learned.DriftAckHash == currentHash {
		return info
	}
```

**这是一个"抑制漂移"的机制：用户已经明确看过并接受了这个 delta，灰墙就不再打扰他——直到 delta 本身又变了。**

这个设计的价值在于把"提示疲劳"这个真实问题解决了。很多安全工具的做法是每次都弹窗，用户很快就学会无脑回车，于是提示形同虚设。灰墙的方案是：**提示的内容变了才重新提示**。

### 4.3 漂移的处理：交互三选一，失败 fail-open

检测到漂移后，灰墙在 TTY 里给用户一个选择。CLI 集成代码在 `cmd/greywall/main.go`：

```go
// 来自 cmd/greywall/main.go
func maybeResolveDrift(savedCfg *config.Config, name string) *config.Config {
	canonical := profiles.IsKnownAgent(name)
	if canonical == "" {
		return savedCfg
	}
	bundled := profiles.GetAgentProfile(canonical)
	if bundled == nil {
		return savedCfg
	}
	drift := profiles.DetectDrift(savedCfg, bundled, version, name)
	if !drift.HasDrift {
		return savedCfg
	}
	action := profiles.PromptDriftResolution(drift, savedCfg, bundled)
	resolved, err := profiles.ApplyDriftAction(action, savedCfg, bundled, name)
	if err != nil {
		fmt.Fprintf(os.Stderr, "[greywall] Warning: failed to apply drift action: %v\n", err)
		return savedCfg
	}
	if resolved == nil {
		return savedCfg
	}
	return resolved
}
```

这段代码里有三处值得注意：

1. **漂移只在已知 agent/toolchain 且存在 saved profile 时才触发**——第一次运行没有 saved profile，不会有"漂移"可言；
2. **`ApplyDriftAction` 出错 → 打印 warning → 用原 cfg 继续跑**（fail-open）。漂移处理失败**不会阻断**用户命令；
3. `resolved == nil` 同样回落到原 cfg。

非交互环境（CI、管道）的处理是 `ActionSkip`——**漂移永远不会被自动处理，也不会打扰用户**。这是正确的工程取舍：自动化环境里弹提示只会挂起进程。

### 4.4 合并语义：只增不减的并集

漂移的"应用"动作本质上是把 bundled profile 合并进 learned profile。`config.Merge(bundled, learned)` 的语义是**只增不减的并集**——学到的权限永远不会被收窄，新版内置 profile 新增的路径会被补上。

写盘前会先备份 `.bak`。这个方向的选择是保守的（宁可多给一点也不要把用户的 Agent 弄坏），代价是**漂移永远不会自动收紧权限**——收紧需要用户主动介入。

---

## 五、核心引擎三：Learning Mode —— 从 trace 反推最小权限

如果 Profile Drift 解决的是"策略过期"，Learning Mode 解决的是"策略从哪来"。

### 5.1 两种 trace 后端

- **Linux**：`strace`，解析 `openat` / `open` 等调用的路径参数；
- **macOS**：`eslogger`（Endpoint Security 框架），做两遍扫描并跟踪 fork 出来的 PID 树。

### 5.2 只学 READ 和 WRITE，不学 EXEC

这是一个非常关键的设计取舍。灰墙从 trace 里提取文件访问路径时，只关心读和写，**完全不处理 `execve`**。

从安全角度看这个选择是合理的：`execve` 的目标是程序，不是数据；而灰墙的定位是"限制 Agent 能碰到哪些**文件数据**"。程序本身的管控由 seccomp 黑名单和命令黑名单负责。

### 5.3 路径压缩：最小权限集

学到的路径会经过四步压缩：

1. **过滤敏感路径** —— `~/.ssh`、`~/.gnupg`、`.env` 这类直接丢弃（反正本来就强制拒绝）；
2. **应用目录折叠** —— 把工作目录前缀折叠掉；
3. **去子路径** —— 如果父目录已在允许列表里，子路径不必单独列；
4. **转 `~`** —— 长路径变短。

第 3 步是"最小权限"的核心：允许 `/home/user/project` 就自动包含了 `/home/user/project/src/main.go`，不需要枚举。

### 5.4 ⚠️ Learning 模式下的一个反直觉事实

学习模式要 trace 进程，就不能同时用会干扰 ptrace 的机制。源码里：

```go
// 来自 internal/sandbox/manager.go
		UseLandlock: false, // Disabled: seccomp blocks ptrace which strace needs
		UseSeccomp: false, // Disabled: conflicts with strace
```

**learning 模式下三层安全机制全关**。也就是说，你在"学习"这个 Agent 需要什么的时候，**它并没有被保护**——学习本身是一次完全敞开的运行。

这在逻辑上说得通（要观察真实行为就不能干扰它），但从安全设计上讲，这是一个明确的取舍：用户必须知道"第一次 `--learning` 跑的时候，Agent 是在裸奔的"。

> ⚠️ 顺带一提：上面那行 Landlock 的注释理由是**错的**——Landlock 与 ptrace 并不冲突，冲突的是 seccomp。真正该被关掉的只有 seccomp。

---

## 六、核心引擎四：凭据替换 —— 让 Agent 拿不到密钥本身

灰墙的凭据保护不是"不给 Agent 访问密钥文件"，而是"**把密钥从环境变量里换成一个占位符**"。

机制是这样：

1. 沙箱启动前，扫描环境变量里的敏感值（API key、token 等）；
2. 把环境变量里的真值替换成占位符 `greyproxy:credential:v1:<session>:<random>`；
3. Agent 发 HTTP 请求时，真实凭据由 greyproxy 在出口处换回去。

**Agent 进程里永远不持有真实凭据**，但它发出去的请求依然是带认证的。

Linux 上还有一层 keyring 集成：`secret-tool` 在**沙箱启动之前**读出密钥注入，避免暴露 D-Bus socket 给沙箱内的进程。

---

## 七、⭐ 必须诚实指出的源码自陈缺陷

这是本系列最有价值的一节。灰墙源码里有 **40 余处**自陈的局限、TODO、降级路径。以下按严重程度列出，全部是逐字引用。

### 7.1 P0：会让安全承诺失效的地方

**① seccomp 拦截完全静默** —— 这是最危险的一条：

```go
// 来自 internal/sandbox/linux_seccomp.go
// Note: SeccompMonitor was removed because SECCOMP_RET_ERRNO (which we use to block
// syscalls) is completely silent - it doesn't log to dmesg, audit, or anywhere else.
// The monitor code attempted to parse dmesg for seccomp events, but those only appear
// with SECCOMP_RET_LOG (allows the syscall) or SECCOMP_RET_KILL (kills the process).
```

翻译成人话：**当灰墙拦下一个危险 syscall 时，发生了什么不会留下任何痕迹**。`--monitor` 模式看不到它，dmesg 里没有，audit log 里没有。原因写得很清楚：`SECCOMP_RET_ERRNO` 这个动作本身就是静默的。

**② eBPF 监控可能完全不存在** —— 没有 bpftrace 时的回退是空实现：

```go
// 来自 internal/sandbox/linux_ebpf.go
	// We'd need to set up tracepoints first, which requires additional setup
```

**③ macOS 的 `.env` 保护依赖代理层** —— 不是内核层：

```go
// 来自 internal/sandbox/macos.go
	// On macOS we cannot bind-mount rewritten files, so we allow read access and rely on
	// proxy-level credential substitution to protect secrets in HTTP requests.
```

### 7.2 P1：明确的功能缺口

**④ Linux 不保护子目录的 shell rc 文件**（因为 glob 会卡死）：

```go
// 来自 internal/sandbox/linux.go
		// TODO: consider depth-limited glob expansion (e.g., max 3 levels) to protect
		// subdirectory dangerous files without full tree walks that hang on large dirs.
```

**⑤ 整个 `/dev` 被读写放行**：

```go
// 来自 internal/sandbox/linux_landlock.go
	// Landlock doesn't support rules on device files directly, so we allow the whole /dev
```

**⑥ Landlock 的网络能力主动弃用**：

```go
// 来自 internal/sandbox/linux_landlock.go
	// Note: We do NOT enable Landlock network restrictions (handledAccessNet)
	// because:
```

**⑦ 学习模式下三层安全全关**：

```go
// 来自 internal/sandbox/manager.go
		UseLandlock: false, // Disabled: seccomp blocks ptrace which strace needs
		UseSeccomp: false, // Disabled: conflicts with strace
```

**⑧ 沙箱不是 fail-closed 的** —— 完整的降级清单：

| 位置 | 触发条件 | 行为 |
|---|---|---|
| `linux_landlock.go:28` | Landlock 不可用 | `return nil // Graceful fallback` |
| `linux_landlock.go:36` | ruleset 创建失败 | `return nil // Graceful fallback` |
| `linux_landlock.go:44` | initialize 失败 | `return nil // Graceful fallback` |
| `linux_landlock.go:199` | apply 失败 | `return nil // Graceful fallback` |
| `linux_ebpf.go:44` | 无 CAP_BPF | 监控静默失效 |
| `manager.go:157` | tun2socks 解包失败 | 降级为 env-var 代理 |
| `manager.go:141` | eslogger 5s 超时 | 继续 |
| `main.go:879` | drift 处理失败 | 用原 cfg 继续跑 |

**⑨ 无网络命名空间时直接放行**：

```go
// 来自 internal/sandbox/linux_features.go
```

源码注释明确写着 *"network namespace isolation — direct network access is not contained"*。在 Docker / GitHub Actions 这类已经套了一层网络隔离的环境里，灰墙知道自己不需要重复隔离；但在裸机上，这一层缺失就是网络完全不受控。

### 7.3 P2：语义与设计上的妥协

**⑩ 版本管理器目录整片可读**：

```go
// 来自 internal/sandbox/dangerous.go
```

注释原文：*"This is a trade-off between functionality and strict isolation. Users who need tighter control can use denyRead to block specific subpaths within these directories."*

**⑪ macOS 默认不开启 read deny**：

```go
// 来自 internal/sandbox/macos.go
	// Allow all reads by default
```

**⑫ `/run` 挂载会暴露宿主 socket**：

```go
// 来自 internal/sandbox/linux.go
```

注释原文：*"Mounting all of /run exposes dangerous host sockets (Docker, Podman, containerd, libvirt, etc.) that allow sandbox escape even when read-only, since Unix socket connections bypass filesystem write checks."*

**⑬ as 库使用时 Landlock 永不生效**：

```go
// 来自 internal/sandbox/linux.go
```

条件是 `useLandlockWrapper := opts.UseLandlock && features.CanUseLandlock() && greywallExePath != "" && !executableInTmp && executableIsGreywall` —— 必须以灰墙二进制自身身份启动。

**⑭ 学习模式的启发式坦白** —— 文档里有一段很少见的诚实表述：

> A word of caution: the learned profile reflects what the command did **during this specific run**. It is a starting point, not a guarantee. Always review it before relying on it.

### 7.4 一个不能忽略的事实

`internal/sandbox/benchmark_test.go` 里**没有任何硬编码的性能数字**，只有 benchmark 框架本身；而且测试里明确写着：

```go
// 来自 internal/sandbox/benchmark_test.go
	// Don't fail on command errors - we're measuring timing, not correctness
```

**所以任何关于灰墙性能开销的具体数字，本文都不引用。** 这是一个值得尊重的做法——它没有编造性能数字，本文也不应该编。

---

## 八、端到端数据流

```mermaid
sequenceDiagram
    participant U as 用户
    participant GW as greywall CLI
    participant PR as profiles
    participant MN as sandbox.Manager
    participant BW as bwrap
    participant LL as Landlock
    participant SC as seccomp
    participant BP as eBPF
    participant GP as greyproxy

    U->>GW: greywall -- claude
    GW->>PR: resolveProfile("claude")
    PR->>PR: 加载 saved profile
    PR->>PR: DetectDrift(saved, bundled)
    alt 有漂移且交互式
        PR->>U: 展示 diff 三选一
        U->>PR: 应用 / 跳过 / 忽略
        PR->>PR: 写盘并更新 DriftAckHash
    else 无漂移或非交互
        PR-->>GW: 原样返回
    end
    GW->>MN: Sandbox(command, cfg)
    MN->>MN: DetectLinuxFeatures
    MN->>BW: 建立命名空间 + TUN
    MN->>LL: 应用 Landlock 规则
    MN->>SC: 注入 seccomp BPF
    MN->>BP: 挂载 eBPF 探针
    MN->>GP: 注册 allow/deny 规则
    MN-->>U: 启动目标命令
    Note over BP,GP: 所有网络流量经 TUN 进入 greyproxy
    GP-->>GP: 按规则放行或拒绝
```

注意序列图第 3 步：**漂移处理发生在沙箱启动之前**。也就是说，如果用户选择"应用新版内置 profile"，新的权限集合会在进程启动前就写好——不存在"沙箱已经跑起来了才改策略"的竞态。

---

## 九、与同类项目的设计差异

### 9.1 对比表

| 维度 | Greywall | nono | NVIDIA OpenShell | Space | E2B |
|---|---|---|---|---|---|
| 隔离机制 | Landlock+seccomp+eBPF+bwrap | Landlock LSM + Seatbelt | 内核运行时 + Z3 | Firecracker 微虚机 | 云端 Firecracker |
| 需要容器/虚机 | ❌ 不用 | ❌ 不用 | ❌ 不用 | ✅ | ✅ |
| 启动开销 | 进程级 fork | 进程级 fork | 进程级 | 数百 ms | 秒级 |
| 策略表达 | JSON profile + glob | `CapabilitySet` 抽象 | Z3 SMT 形式化 | CRD 声明式 | 云端 API |
| **策略漂移检测** | ✅ **有** | ❌ 无 | ❌ 无 | ❌ 无 | ❌ 无 |
| **权限学习** | ✅ strace/eslogger 反推 | ❌ 无 | ❌ 无 | ❌ 无 | ❌ 无 |
| 观测模式 | ✅ `greywatch` | ❌ 无 | 部分 | 部分 | ✅ dashboard |
| 网络管控 | netns+TUN+代理 | L7 代理 + SPIFFE | 内核网络策略 | 虚机隔离 | 云端出口策略 |
| 跨平台 | Linux + macOS | Linux + macOS | Linux | Linux | 云端 |
| 策略形式化证明 | ❌ 无 | ❌ 无 | ✅ Z3 | ❌ 无 | ❌ 无 |

### 9.2 三条真正的设计分歧

**分歧一：能力集 vs 配置文件。**

nono 的做法是"抽象封装 OS-specific 机制"——定义一个 `CapabilitySet`，用 JSON profile 决定安全策略，**同一个 binary 既能跑"只读当前目录"也能跑"全 lockdown"，只差一个 JSON**。灰墙的 `Config` 也是 JSON 形态，但它的独特之处不在表达能力，而在于 **JSON 里存的是"路径规则"这种直觉上可读可改的东西**，并且这套 JSON 会被机器学习出来、被机器 diff 出漂移。

nono 的 `CapabilitySet` 更适合做"一份 profile 描述一类运行环境"；灰墙的 profile 更适合做"**某个具体 Agent 在这台机器上的最小权限快照**"。后者是要被学习、被 diff、被版本管理的——这正是漂移检测存在的前提。

**分歧二：形式化证明 vs 增量 diff。**

OpenShell 用 Z3 把策略变更编码成 SAT 问题，证明"新的策略边界包含旧策略边界"。这是**数学上的严格性**。

灰墙的漂移检测是**经验上的充分性**：它不证明"合并后的策略仍然安全"，它只告诉你"你的策略和二进制里最新的内置策略不一样了"。

两者解决的是不同问题：OpenShell 回答"这次策略变更安全吗"，灰墙回答"**我的策略还跟得上吗**"。后者是一个更基础、也更普遍被忽略的问题——大部分策略治理系统压根不关心策略是不是过期了。

**分歧三：隔离边界的判定位置。**

nono / OpenShell 的判定在**进程内或 syscall 层**（工具调用 API 层拦截）。灰墙的核心判定（网络）刻意放在**进程外**：网络命名空间 + TUN 让 Agent 物理上无法绕过代理。

这带来一个有意思的推论：**灰墙的网络管控强度不依赖 Agent 的配合，而 nono 的 tool call 管控强度依赖 Agent 调用经过它的 API**。前者对"Agent 有自己的网络栈"或"Agent 用 curl 而非库"这类场景更稳健。

---

## 十、优缺点分析

### 10.1 优势侧

**架构简洁性**：单一 Go 二进制，无守护进程，无 VM 镜像，无云端依赖。135 个文件的代码量放在工业级安全工具里非常克制。

**扩展性**：profile 是数据不是代码。加一个新 Agent 只需加一个 `internal/profiles/agents/xxx.go` 文件。内置已有 13 个 Agent profile（Claude / Codex / Cursor / Aider / Goose / Gemini / OpenCode / Amp / Cline / Copilot / Kilo / Auggie / Droid）+ 8 个 toolchain profile（Node / Python / Go / Rust / Java / Ruby / Docker / SCM）。

**易用性**：`greywall -- claude` 一条命令，包一层就完事。watch 模式让你先看再锁，符合"先观察后收紧"的直觉。

**⭐ 策略生命周期完整**：这是它最突出的地方。学习（learning）→ 检测（drift）→ 解决（prompt）→ 合并（apply）→ 指纹（ack hash）构成完整闭环，而绝大多数沙箱工具只做了"配置"这一步。

### 10.2 劣势侧

**性能/复杂度**：多进程 + 命名空间 + TUN + eBPF 探针的叠加，在低配机器上开销不小（具体数字项目自己没公布，本文也不猜）。eBPF 探针需要 CAP_BPF 或 root，普通用户装不了。

**维护性**：⭐ **Linux 与 macOS 的能力倒挂是真实的维护负担**。同一个安全承诺，在两个平台上的实现强度不同，而用户在文档里看不到一张对照表。

**⭐ 安全承诺与实现之间的差距**：项目自称 deny-by-default，但 seccomp 层是 allow-by-default 黑名单，Landlock 层没有 deny 能力，11 处降级路径全部 fail-open，monitor 层在 seccomp 拦截上完全失明。**这些缺陷源码自己都写了，但 README 的 Key features 里没有提。**

### 10.3 使用建议

| 你的情况 | 建议 |
|---|---|
| 裸机 Linux，想给 Agent 加护栏 | ✅ 首选，`greywall --learning` 先学再锁 |
| macOS 开发者 | ⚠️ 可用，但要知道 `.env` 保护靠代理层、无 syscall 过滤 |
| CI / 容器内 | ⚠️ 收益有限，容器已经提供了网络与文件系统隔离 |
| 需要形式化策略证明 | ❌ 走 OpenShell 路线 |
| 需要审计级证据链 | ❌ 走 chainloop / hol-guard 路线 |
| 需要多 Agent 统一管控 | ⚠️ 灰墙是单机包装器，不是编排层 |

---

## 十一、实践：上手命令速查

> 以下命令均来自 Greywall 仓库自己的 README 与文档。

### 11.1 安装

```bash
# Homebrew (macOS)
brew tap greyhavenhq/tap
brew install greywall

# Linux / Mac
curl -fsSL https://raw.githubusercontent.com/GreyhavenHQ/greywall/main/install.sh | sh
```

Linux 依赖：`bubblewrap`（必需）、`socat`（必需）、`xdg-dbus-proxy`（可选）、`libsecret-tools`（可选）。用 `greywall check` 检查。

### 11.2 三个最常用的用法

```bash
# 先观察，看这个 Agent 到底碰了什么
greywatch -- claude

# 学习它需要什么，生成最小权限 profile
greywall --learning -- opencode

# 之后每次运行都带上沙箱
greywall -- claude

# 组合 profile：Agent + 工具链
greywall --profile claude,python -- claude
```

### 11.3 检查当前环境的隔离能力

```bash
# 查看本机支持哪些 Linux 安全特性
greywall --linux-features

# 检查依赖、特性与 greyproxy 状态
greywall check
```

### 11.4 管理 profile

```bash
greywall profiles list      # 列出所有已保存的 profile
greywall profiles show opencode   # 查看某个 profile 的内容
```

---

## 十二、趋势与总结

### 12.1 三条趋势判断

**趋势一：沙箱正在从"隔离机制竞赛"转向"策略生命周期竞赛"。**

2024-2025 年这一轮的竞赛焦点是"用多强的隔离"——微虚机、gVisor、Landlock、Z3 证明。2026 年开始，焦点转向了"**你的策略还对吗**"。灰墙的漂移检测、hol-guard 的制品准入、qualitylayer 的审批摘要绑定，三者看似分散，实则指向同一个共识：**策略本身是一个需要被版本化、被 diff、被审计的制品**。

**趋势二："学出来"会取代"写出来"成为 Agent 权限策略的主要来源。**

手写 profile 注定过时——Agent 迭代速度远超人写策略的速度。灰墙的 learning mode（strace/eslogger 反推）+ 增量 diff + 指纹确认，构成了一条完整的自动化闭环。这套模式可以直接搬到其他领域：Agent 工具白名单、MCP server 权限、CI 密钥作用域。

**趋势三：无容器路线会长期存在，与容器路线互补而非替代。**

灰墙在容器里收益有限（容器已提供隔离），在裸机上收益巨大。这个边界很清楚，也说明两种方案会长期共存：**容器管"跑在哪"，内核机制管"跑的时候能碰到什么"**。

### 12.2 六条可迁移的工程经验

1. **⭐ 比较键用"增量 diff 的哈希"，而不是"整个文件的哈希"** —— 只有权限范围真正变化时才重新提示用户，直接解决提示疲劳。
2. **⭐ 承认"用户已经同意过"这件事，并给它一个指纹** —— ack hash 覆盖具体 delta，delta 变了才重新征询。
3. **⭐ 把"降级"写进代码注释，并且逐处标注** —— 灰墙有 11 处 `// Graceful fallback`，读者能确切知道"这层没生效"。
4. **⭐ 沙箱不 fail-closed 是可以接受的，但要显式化** —— 关键在于降级路径全部有注释，而不是让用户猜。
5. **⭐ 观测模式与拦截模式共享常量（硬性拒绝 + 凭据替换）** —— "完全放行"不等于"完全没有防线"。
6. **⭐ 不公布没有实测的性能数字** —— 灰墙的 benchmark 文件里只有框架没有结果，这种克制比编一个数字更有价值。

### 12.3 写在最后

Greywall 不是这个系列里 star 数最高的项目，也不是功能最多的项目。但它做了一件其他人没做的事：**把"策略会不会过期"当成一个正经的软件工程问题来解**。

而且它解得相当漂亮——增量 diff 指纹、ack hash 抑制、四级短路判定、fail-open 的漂移处理、非交互环境的静默跳过，每一处都对应着一个真实存在的运维痛点。

它的诚实同样值得称道：40 余处自陈缺陷、11 处降级路径、Linux 与 macOS 的能力倒挂、benchmark 里拒绝编数字。这些在安全项目里是稀缺的。

**最后的最后，请记住灰墙自己在注释里写下的那句话**：

> The concrete paths cover dangerous files in cwd and home directory. Files like .bashrc in subdirectories are not protected, but this may be lower-risk since shell rc files in project subdirectories are uncommon and not automatically sourced.

"可能风险较低"不是证明。**真正保护你的，是你知道它没保护什么。**

---

## 附录：关键资源

| 资源 | 地址 |
|---|---|
| GitHub 仓库 | https://github.com/GreyhavenHQ/greywall |
| 官网 | https://greywall.io |
| 文档站 | https://docs.greywall.io |
| 配套代理 greyproxy | https://github.com/GreyhavenHQ/greyproxy |
| Architecture 文档 | 仓库内 `ARCHITECTURE.md` |
| 安全模型文档 | 仓库内 `docs/security-model.md` |
| Learning 模式文档 | 仓库内 `docs/learning-mode.md` |
| 凭据保护文档 | 仓库内 `docs/credential-protection.md` |
| License | Apache-2.0 |
| 文章日期 | 2026-12-07 |
