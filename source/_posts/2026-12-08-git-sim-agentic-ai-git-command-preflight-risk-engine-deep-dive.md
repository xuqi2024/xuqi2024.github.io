---
title: 【git-sim】核心架构与设计原理深度解析：让 AI Agent 在执行危险 Git 命令前先看见后果
date: 2026-12-08 09:00:00
tags: [Agent, git-sim, Git, 架构分析, 安全网关, MCP, Claude Code, 预执行分析]
categories: [AI, 项目评测]
description: 深度剖析 initialcommit-com/git-sim 的核心架构：用三级风险枚举与单调升级阶梯把 Git 命令的破坏性后果变成可审批的事实流，让 Claude Code / Cursor / Codex 等 AI Agent 在执行 reset --hard、force-push 前必须先给出可核验的丢失清单与撤销方案。
---

## 引子：AI Agent 写代码越快，Git 越危险

过去十年，"让 AI 帮我重构一下"这句话基本等于"帮我把仓库搞乱"。

这不是模型能力问题，而是**信息不对称问题**。当你让 Claude Code 执行 `git reset --hard HEAD~2` 时，你看到的是终端里一行干巴巴的命令输出；Agent 心里想的是"应该没事吧"，你心里想的是"应该没事吧"。**双方都不知道那 2 个 commit 里有什么、会不会丢、有没有 stash 兜底**——于是两边都点了回车。

这个问题的本质，是 Agent 的"决策依据"里缺了一个可核验的事实层。模型只能靠概率猜测后果，而 Git 恰好提供了 `merge-tree`、`clean -n`、`rev-list` 这些**确定性的 dry-run 原语**——只要有人愿意去调用它们。

`initialcommit-com/git-sim` 就是那个人。它做的事情一句话说清：

> **把「这条 Git 命令会毁掉什么」变成一张图和一份事实清单，然后交给人审批。**

它 ⭐4,707 星、2022 年建仓、2026 年 10 月仍在推送，是一个**用 Python 写的、面向人类和 Agent 双读者的 Git 可视化与预执行分析引擎**。本系列已经写过 34+ 篇 Agent 安全文章，但它们几乎全部在回答"**Agent 跑起来之后怎么限制它**"——沙箱、权限、审计、拦截。而 git-sim 回答的是一个**更前置、也更少人做**的问题：

> **Agent 执行这条命令之前，能不能先把"后果"算出来给人看？**

按本系列的方法论，这是一个**全新的正交维度**：不是"运行时隔离"、不是"制品准入"、不是"事后取证"、也不是"策略漂移检测"——而是 **「预执行事实计算」**：判定发生在命令执行**之前**，判定依据是**目标仓库的真实状态**，判定结果是**可展示、可审批、可撤销的事实**。

本文拆解它的四个核心设计：三值风险枚举与单调升级阶梯、确定性事实引擎、六方言 Hook 适配层、以及一套自建的几何渲染栈。

---

## 一、项目定位：它到底解决什么问题

### 1.1 一句话定义与能力边界

git-sim 的官方描述（`pyproject.toml:10`）是：

```text
description = "Simulate Git commands on your own repos by generating an image (default) or video visualization depicting the command's behavior."
```

注意这里的三个关键词：**Simulate**（模拟而非执行）、**on your own repos**（在你自己真实的仓库上）、**depicting the command's behavior**（画出来的是行为，不是清单）。

但这只是它面向人类的那一面。面向 Agent 的一面，README 的 `## git-sim for agentic AI` 一节写得更直接：

```text
AI coding agents run Git commands for you. git-sim helps you and your agents do the right thing in two ways:

- **A git-sim pre-flight hook** stops the agent before it runs a risky Git command, presents you with the details of what the command will do and how to undo it, and asks you to approve or deny it.
- **The git-sim MCP server** gives the agent two tools it can call as needed: `git_preflight(command, repo_path)` to check if a command is safe to run, and `git_simulate(command, repo_path)` to visually simulate the command (`interactive=true` for the interactive page).
```

**两条接入路径**：

| 路径 | 形态 | 触发方式 | 谁来读结果 |
|---|---|---|---|
| **PreToolUse Hook** | 进程级钩子 | Agent 即将调用 Bash 工具时**自动触发** | 人（审批弹窗 / deny 理由） |
| **MCP Server** | 工具服务 | Agent **主动调用** `git_preflight` | Agent 读取事实 → 再转述给人 |

这两条路径的分工是本项目最值得学的设计：**Hook 是被动的、强制性的（Agent 绕不过去）；MCP 是主动的、协作性的（Agent 可以选择不调）**。前者管"底线"，后者管"协作"。

### 1.2 仓库统计（2026-12-08 实测）

| 指标 | 值 | 来源 |
|---|---|---|
| Stars | 4,707 | GitHub API |
| Forks | 128 | GitHub API |
| Open Issues | 11 | GitHub API |
| 创建时间 | 2022-10-18 | GitHub API |
| 最近推送 | 2026-10-12 | GitHub API |
| 主语言 | Python | GitHub API |
| License | GPL-2.0 | `pyproject.toml:28` |
| Python 要求 | >=3.10（声明支持到 3.14） | `pyproject.toml:11` |
| 树节点 | 493 | `git/trees?recursive=1` |
| Python 源文件 | 114（其中 `src/` 下 78） | tree 统计 |
| 源码总量 | 约 1.25 MB（已缓存实测） | 本地抓取统计 |

一个容易被低估的细节：该项目**创建于 2022 年**——比大多数 Agent 项目都早。它原本是给人用的 Git 可视化工具，**Agent 接入是后来长出来的**。这解释了它的设计气质：它不是"为了防 Agent 而造的东西"，而是"一个碰巧把人类看不懂的 Git 语义画清楚了的工具，正好也能给 Agent 用"。

### 1.3 依赖策略：把重量级依赖挡在核心之外

`pyproject.toml:37-56` 的依赖表透露了一个很克制的工程选择：

```text
# The default ("core") install: pre-flight engine, text graph, static image
# simulation (skia), MCP server and Claude Code hook. No Manim.
dependencies = [
    "git-dummy>=0.2.0",
    "gitpython",
    "mcp>=2.0",
    "numpy",
    "pydantic_settings",
    "skia-python",
    "typer",
    "fonttools",
]
```

而 Manim（真正的数学动画引擎，动辄数百 MB 依赖）在 `extras` 里：

```text
[project.optional-dependencies]
# Animated video output (--animate) via Manim.
extras = ["manim", "opencv-python-headless"]
dev = ["black", "pillow", "pytest"]
# Kept so `pip install git-sim[mcp]` from older docs still works; the MCP
# server is part of the core install now.
mcp = []
```

**核心安装包含 MCP Server 和 Hook**——也就是说，"给 Agent 做预执行检查"这件事不需要用户额外装任何东西。这个决策看似平淡，实际上决定了这种安全能力的**普及率**：如果 Agent 集成藏在 `extras` 里，99% 的人不会装。

三个可执行入口（`pyproject.toml:64-66`）：

```text
[project.scripts]
git-sim = "git_sim.__main__:app"
git-sim-mcp = "git_sim.mcp_server:main"
git-sim-hook = "git_sim.claude_hook:main"
```

---

## 二、整体架构：四层，一句话概括

git-sim 的架构可以压缩成一句话：**把「Git 命令」翻译成「事实 + 图形」，再翻译成「Agent 能读的 JSON」。**

```mermaid
flowchart TB
    subgraph L1["入口层 · 三条路"]
        CLI["git-sim CLI<br/>src/git_sim/__main__.py"]
        HOOK["git-sim-hook<br/>PreToolUse 钩子"]
        MCP["git-sim-mcp<br/>MCP Server"]
    end

    subgraph L2["分析层 · 事实引擎"]
        PF["preflight.py<br/>1353 行 · 18 个分析器"]
        TG["textgraph.py<br/>纯文本提交图"]
        SIM["simulate.py<br/>渲染桥 · 子进程隔离"]
    end

    subgraph L3["执行层 · Git 只读原语"]
        GP["GitPython 只读查询"]
        DRY["git 自己的 dry-run<br/>clean -n / merge-tree --write-tree"]
        CLONE["一次性裸克隆<br/>no_hardlinks"]
    end

    subgraph L4["呈现层 · 自建几何栈"]
        REND["git_sim.render<br/>manim 兼容几何层"]
        SKIA["skia-python<br/>光栅化"]
        SVG["SVG 输出"]
        HTML["HTML 输出"]
    end

    CLI --> PF
    CLI --> SIM
    HOOK --> PF
    HOOK --> SIM
    MCP --> PF
    MCP --> SIM
    PF --> GP
    PF --> DRY
    PF --> CLONE
    PF --> TG
    SIM --> REND
    REND --> SKIA
    REND --> SVG
    REND --> HTML
```

**最关键的一点**：分析层从不"自己推理"Git 的语义，它**把活交给 Git 自己**。这一点在 `preflight.py:1-13` 的模块 docstring 里写得极其明确：

```text
"""Deterministic pre-flight analysis of git commands.

Given a git command string and a repository path, compute the concrete,
ground-truth consequences of running that command in that repo: which
commits become unreachable, which files get deleted or overwritten,
whether published history gets rewritten, and how (or whether) the
operation can be undone.

Everything in this module is read-only with respect to the repository.
Analyzers use GitPython queries and git's own dry-run plumbing
(clean -n, merge-tree) — never the model's guess — so the output can be
trusted at the moment a human approves or rejects the command.
"""
```

最后那句话是整个项目的立身之本：**`never the model's guess`**。

对比一下：让 LLM 判断"`git reset --hard HEAD~2` 会不会丢东西"，模型只能给出"可能会丢失最近两个提交"这种**基于模式的猜测**；而 git-sim 会去查 `repo.iter_commits(f"{target_commit.hexsha}..HEAD")`，得到**确切的 sha 列表**，再逐个检查工作区是否干净。这两者输出的差别，不是"精度高一点"，而是**一个是事实、一个是意见**。

---

## 三、核心机制一：三值风险枚举与单调升级阶梯

这是整个引擎最优雅、也最值得单独拿一节讲的设计。

### 3.1 枚举：只有三个值

`preflight.py:40-43`，逐字：

```python
class Risk(str, Enum):
    SAFE = "safe"
    CAUTION = "caution"
    DESTRUCTIVE = "destructive"
```

一个有意思的细节：**代码里的第三个值叫 `DESTRUCTIVE` 而不是 `DANGER`**。我 grep 过整个源码树，`danger` 这个词**一次都没出现过**。

这个用词选择是有信息量的。"danger" 描述的是一种**模糊的感受**——"这个操作看起来很危险"。而 "destructive" 描述的是一个**可判定的属性**——"这个操作会丢弃数据"。前者暗示"需要人自己判断"，后者暗示"机器已经算过了"。

对于一个要喂给 LLM 和审批 UI 的枚举值，这个区别很要紧：**`DESTRUCTIVE` 是一个可以被程序验证的断言**，而不是一个需要人类共鸣的情绪词。

CLI 层的展示（`preflight_cli.py:27-28`）：

```python
RISK_LABELS = {"safe": "SAFE", "caution": "CAUTION", "destructive": "DESTRUCTIVE"}
RISK_BADGES = {"safe": "🟢 Safe", "caution": "🟠 Caution", "destructive": "🔴 Destructive"}
```

三档而非五档（没有 INFO / WARNING / ERROR / CRITICAL）。这个克制是**功能性的**，不是审美偏好——见下一节。

### 3.2 单调升级阶梯：为什么不能"降级"

`preflight.py:118-121`，逐字：

```text
    def escalate(self, risk: Risk) -> None:
        order = [Risk.SAFE, Risk.CAUTION, Risk.DESTRUCTIVE]
        if order.index(risk) > order.index(self.risk):
            self.risk = risk
```

报告从 `Risk.SAFE` 起步（`preflight.py:95`），此后只能**升不能降**。整个 `preflight.py` 里**没有 `downgrade`、没有 `set_risk`、没有任何能把等级改低的 API**。

这个设计的价值在于**消灭了一整类 bug**。设想一个更"灵活"的实现：

```text
# 反面教材 —— 作者手写的伪代码，用来对比真实的 escalate() 单调阶梯，不要这样写
def set_risk(self, risk):     # 任何人都可以在任何地方调用
    self.risk = risk
```

那么下面这段代码就可能把一个 DESTRUCTIVE 的命令判成 SAFE：

```python
def _analyze_restore(repo, args, report):
    if any_dirty:
        report.set_risk(Risk.DESTRUCTIVE)
    ...
    report.set_risk(Risk.SAFE)   # ← 某个"正常路径"的收尾把等级抹了
```

而在单调阶梯下，这段代码**根本写不出来**——`escalate(SAFE)` 是个 no-op。也就是说，**bug 类别被结构消灭了，而不是被测试覆盖了**。

这正是本系列反复强调的方法论：**用结构消灭 bug 类别，而不是用测试覆盖它**。

### 3.3 三档为什么够用

这里有个值得展开的判断。安全领域常见的做法是五档甚至七档（Info / Low / Medium / High / Critical）。git-sim 砍到三档，理由藏在它的**决策模型**里：

看 `claude_hook.py:246-249` 的阈值判定：

```python
def _risk_triggers(risk: Risk, threshold: str) -> bool:
    if threshold == "destructive":
        return risk == Risk.DESTRUCTIVE
    return risk in (Risk.CAUTION, Risk.DESTRUCTIVE)
```

**只有一个二值阈值**：`caution`（默认，CAUTION 和 DESTRUCTIVE 都拦）还是 `destructive`（只拦 DESTRUCTIVE）。

那么档位多了没有意义——因为**下游只做"拦 / 不拦"的二元决策**。分出 INFO 和 LOW 之后，它们在两个阈值下都归为"不拦"。

这是一条很实用的设计经验：**枚举的档位数应该由下游消费方式决定，而不是由"风险有多复杂"决定**。三档 + 单调升级 + 二元阈值，恰好是一个自洽的闭环。

### 3.4 完整判定表（从源码逐条核对）

下面是 18 个分析器的实际判定结果（`preflight.py:1331-1353` 定义分析器，`:118-121` 定义升级规则）：

| 命令形态 | 判定 | 源码位置 |
|---|---|---|
| 未知子命令 | CAUTION | preflight.py:389 |
| 只读命令（status/log/diff） | SAFE | preflight.py:384-385 |
| add / init / clone / mv / cherry-pick / revert / fetch / notes / bisect | SAFE | preflight.py:386-387 |
| rebase（任意形态） | CAUTION | preflight.py:665 |
| rebase 已推送的提交 | DESTRUCTIVE | preflight.py:701 |
| merge 有冲突 | CAUTION | preflight.py:772 |
| push --delete | DESTRUCTIVE | preflight.py:1061 |
| force-push 覆盖远端独有提交 | DESTRUCTIVE | preflight.py:868 |
| force-push 但无远端独有提交 | CAUTION | preflight.py:885 |
| branch -D 含未合并提交 | DESTRUCTIVE | preflight.py:922 |
| reset --hard 且工作区脏 | DESTRUCTIVE | preflight.py:575 |
| reset --hard 但工作区干净 | CAUTION | preflight.py:575 |
| clean -f 且有文件 | DESTRUCTIVE | preflight.py:623 |
| restore 覆盖已修改文件 | DESTRUCTIVE | preflight.py:965 |
| stash clear 且有条目 | DESTRUCTIVE | preflight.py:1031 |
| commit --amend 且 HEAD 已推送 | DESTRUCTIVE | preflight.py:1281 |
| commit --amend 但未推送 | CAUTION | preflight.py:1273 |
| worktree remove --force 且有脏改动 | DESTRUCTIVE | preflight.py:1132 |
| rm 已修改的跟踪文件 | DESTRUCTIVE | preflight.py:1212 |
| reflog expire / delete | DESTRUCTIVE | preflight.py:1227 |
| filter-branch | DESTRUCTIVE | preflight.py:1257 |
| gc --prune=now | CAUTION | preflight.py:1244 |
| submodule deinit --force 且脏 | DESTRUCTIVE | preflight.py:1307 |
| pull --rebase 且有本地提交 | CAUTION | preflight.py:527 |

**注意 CAUTION 的双重角色**：它既表示"确实有点风险"（rebase 总是 CAUTION），也表示"**我们不确定**"（未知子命令、force-push 但远端可能已移动）。这两种语义共用一档，是本项目枚举设计里**唯一一处会丢失信息**的地方——但它被下游的"信息完整性"设计补上了（见 5.3 节的 `would_lose` / `recovery` / `warnings` 三列表）。

---

## 四、核心机制二：确定性事实引擎——如何做到"不猜"

### 4.1 派发顺序决定了行为

`preflight.py:346-399` 的 `analyze()` 是整个引擎的骨架。逐字：

```text
    args = tokens[1:]
    analyzer = _ANALYZERS.get(subcommand)
    resume = next((a[2:] for a in args if a in RESUME_FLAGS), None)
    try:
        _attach_worktrees(repo, report)
        if resume and subcommand in IN_PROGRESS_STATE:
            _analyze_in_progress(repo, subcommand, resume, report)
        elif subcommand == "pull":
            _analyze_pull(repo, args, report)
        elif analyzer:
            analyzer(repo, args, report)
            if render_text and report.error is None:
                report.text_graph = render_text_graph(repo, report)
        elif subcommand in READ_ONLY_COMMANDS:
            report.summary = _read_only_summary(subcommand, args, report)
        elif subcommand in NON_DESTRUCTIVE_COMMANDS:
            report.summary = f"'{subcommand}' {NON_DESTRUCTIVE_COMMANDS[subcommand]}."
        else:
            report.escalate(Risk.CAUTION)
            report.summary = (
                f"No analyzer implemented for '{subcommand}'. "
                "Treat with caution and review manually."
            )
    except git.GitCommandError as e:
        report.error = f"git error while analyzing: {e}"
    except Exception as e:  # analysis must never crash the caller
        report.error = f"{type(e).__name__}: {e}"
```

三个设计点：

**① 未知子命令默认 CAUTION**（`:388-393`）。这是引擎的**兜底方向**——没有实现的分析器不会静默放行，而是给出手动审查提示。用"没实现"当成"要小心"，是安全产品的正确默认。

**② 异常被吞进 `report.error` 而不是抛出**（`:392-394`）。注释写得很直白：`# analysis must never crash the caller`。分析器崩溃不能让 Agent 的工具调用崩掉——这是"预执行分析"作为**旁路增强**而非**必经关卡**的必然选择。

**③ `pull` 的特殊待遇会跳过文本图**。注意 `elif subcommand == "pull"` 排在 `elif analyzer:` **之前**——而 `pull` 并不在 `_ANALYZERS` 里（它在 `NON_DESTRUCTIVE_COMMANDS`），所以 `pull` 走的是自己的分支，`report.text_graph` **永远不会被赋值**。这是一个真实的实现细节，不是 bug。

### 4.2 让 Git 自己算冲突

冲突检测是"确定性"最能体现价值的地方。`preflight.py:759-765` 附近：

```python
        # Deterministic conflict detection via git's own merge machinery
        # (git >= 2.38)
```

实际调用是 `git merge-tree --write-tree --name-only --no-messages`。而在渲染层（`merge.py:303-311`），同样的机制被解释得更清楚：

```text
    def check_merge_conflict(self, branch1, branch2, squash=False):
        """Whether merging branch2 into branch1 conflicts, and in which files.
        Returns (conflicted, None). A squash conflicts exactly when the merge
        would, so the same check serves both.

        git merge-tree --write-tree (git 2.38+) does the whole merge in memory,
        in this repository, touching no working tree or ref. Older git gets a
        throwaway clone to merge in instead."""
```

**"does the whole merge in memory, touching no working tree or ref"** —— 这是模拟 Git 操作最理想的形态：不写工作区、不动 ref、纯内存算完。

注意最后一句：`Older git gets a throwaway clone to merge in instead.` —— **对老版本 git 的降级路径是"克隆一份来合并"**，而不是"猜会不会冲突"。即使降级，答案依然来自 Git 自己。

### 4.3 五种隔离策略

git-sim 要在真实仓库上"模拟"，就必须**确保不污染真实仓库**。它一共用了五种隔离手段：

| 策略 | 用在哪 | 关键代码 |
|---|---|---|
| 只读 GitPython 查询 | 大部分分析器 | `repo.iter_commits(...)` 等 |
| `git merge-tree --write-tree` | merge 冲突检测 | merge.py:309-311 |
| 一次性克隆（`no_hardlinks=True`） | fetch / push 模拟 | fetch.py:93, push.py:122 |
| **第二个裸克隆冒充远端** | push 模拟 | push.py:125-128 |
| `objects/info/alternates` 借用对象 | rebase 模拟 | rebase.py:170-171 |

第 4 种特别值得看。`push.py:118-132`：

```text
        # Everything drawn already existed locally; only the remote's label moves.
        known = set(user_repo.git.rev_list("--all").split())

        # Create local clone of local repo
        self.repo = git.Repo.clone_from(git_root, new_dir, no_hardlinks=True)
        remote_url = next(self.remote_url(r) for r in orig_remotes if r.name == remote_name)

        # Create local clone of remote repo to simulate push to so we don't touch the real remote
        self.remote_repo = git.Repo.clone_from(
            remote_url, new_dir2, no_hardlinks=True, bare=True
        )
```

注释原文：**"Create local clone of remote repo to simulate push to so we don't touch the real remote"**。

这是"模拟 push"最诚实的做法——不模拟远端状态机，而是**拿一个真的远端克隆来扮演远端**。模拟的保真度直接来自 Git 本身。

### 4.4 一个必须点出的例外

渲染路径上有一处**不是只读**的。`commit.py:64` 调用了 `git.Commit.create_from_tree(...)`——这是在真实仓库里**写下一个不可达的 commit 对象**（没有被任何 ref 指向，因此不影响任何分支）。

我在源码里没有找到对应的清理或 gc 路径。这不影响正确性（不可达对象最终会被 git gc 回收），但它说明"完全只读"这个承诺在**对象存储层面**有一个小例外。文章该把这个例外说清楚，而不是把 `read-only` 当成绝对真理。

---

## 五、核心机制三：给 Agent 看的那份 JSON

### 5.1 报告结构

`preflight.py:91-136` 的 `Report` 对象是引擎的输出契约。它的字段分两类：

**事实类**（对外导出）：
- `command` / `subcommand` — 被分析的命令
- `risk` — 三值判定
- `summary` — 一句话结论
- `facts[]` — 关键事实列表
- `would_lose[]` — **会丢失什么**
- `recovery[]` — **怎么撤销**
- `warnings[]` — 警告
- `text_graph` — 纯文本提交图
- `worktree` / `error`

**渲染类**（不导出，只喂给画图引擎）：
- `marks{}` — sha → 标签映射
- `graph_tips[]`
- `panel_title` / `panel_rows[]`
- `worktrees[]` / `worktree_branches{}`

`to_dict()`（`preflight.py:123-136`）只导出事实类字段。**这个区分很重要**：JSON 消费者（Agent、Hook、CLI）拿到的是**结论**；画图引擎额外需要**标注位置**。两者共用一个对象但暴露不同视图，避免把渲染细节塞进给 LLM 的上下文里。

### 5.2 would_lose / recovery / warnings：三列缺一不可

这是本项目**信息设计**上最值得抄的一点。

很多同类工具只告诉你"这个命令有风险"。git-sim 的输出是三列：

```
git-sim preflight: DESTRUCTIVE  git reset -q --hard HEAD~2
Moves main from e35b0b7 to cb54632 (hard reset).
Loses: 2 commits removed from branch main; unstaged changes in README.md (NOT recoverable)
Undo: Commits stay in the reflog ~90 days: git reset --hard e35b0b7
```

（这段是 README 里给出的真实输出示例。）

三列各自回答一个人类的三个本能问题：

| 列 | 回答的问题 | 缺失的后果 |
|---|---|---|
| **Loses**（会丢什么） | "最坏会怎样？" | 无法评估损失 |
| **Undo**（怎么撤销） | "还能救回来吗？" | 恐慌，或不敢批准 |
| **Warnings**（还有什么要注意） | "还有别的坑吗？" | 漏掉边角风险 |

只给风险等级而不给"丢什么"，用户只能凭感觉点按钮。给出"丢什么 + 怎么救"，用户可以**基于事实做决策**——包括"这个我接受，因为能撤销"。

### 5.3 事实如何被压缩成一句话

`_losses`（`claude_hook.py:329-334`）只显示前 4 条丢失项，然后接上 `"; and N more"`。`_warnings`（`claude_hook.py:337-346`）有两个精细的处理：

```text
def _warnings(report: PreflightReport) -> List[str]:
    """Warnings that add something: "can't be recovered" goes without saying
    once a loss is already marked NOT recoverable."""
    unrecoverable = any("NOT recoverable" in loss for loss in report.would_lose)
    kept = [
        w
        for w in report.warnings
        if not (unrecoverable and re.search(r"cannot be recovered|permanent", w, re.I))
    ]
    return [f"Warning: {w}" for w in kept[:2]]
```

也就是说，**当某个丢失项已经标了"不可恢复"时，重复的"不可恢复"警告会被去掉**——避免同一件事说三遍。警告最多保留 2 条。

这类细节在功能列表里完全看不见，但它决定了输出在**终端窄栏 / TUI / LLM 上下文**里是否还读得下去。这是"为消费者设计输出"而不是"为作者设计输出"。

---

## 六、核心机制四：六种 Agent 方言的 Hook 适配层

### 6.1 六个 Agent，两种能力

`claude_hook.py:91-98`，逐字：

```python
AGENTS = {
    "claude": {"label": "Claude Code", "asks": True},
    "codex": {"label": "Codex CLI", "asks": False},
    "cursor": {"label": "Cursor", "asks": True},
    "copilot": {"label": "GitHub Copilot CLI", "asks": True},
    "gemini": {"label": "Gemini CLI", "asks": False},
    "vscode": {"label": "VS Code", "asks": True},
}
```

注意 `asks` 这个字段——它区分的是**这个 Agent 的 hook 协议能不能弹窗问用户**。能问的（Claude Code / Cursor / Copilot / VS Code）拿到 `ask` 决策；不能问的（Codex / Gemini）拿到 `deny`，但 deny 的理由里**带着事实和"用户批准后怎么继续"的指引**。

`claude_hook.py:1-58` 的 docstring 把这个思路讲清楚了：

```text
It speaks the hook dialects of Claude Code, Codex CLI, Cursor, GitHub
Copilot CLI, Gemini CLI and VS Code's agent hooks (which read Copilot CLI
hook files, so the two share one). The agent is taken from ``--agent <name>``
when the installer put it in the config, and detected from the payload shape
otherwise. Agents whose hooks can ask the user (Claude Code, Cursor, Copilot,
VS Code) get an "ask" decision; agents whose hooks can only allow or deny
(Codex, Gemini) get a deny whose reason carries the facts and tells the
agent how to proceed once the user has approved.
```

**"deny 的理由里带着事实"** 是这里的关键：当 Agent 的协议不支持交互时，git-sim 不放弃传递信息，而是**把事实塞进 deny 消息里**，让 Agent 自己转述给人，再带一个批准标记重跑。

`_cannot_ask_note`（`claude_hook.py:598-605`）就是这个机制的实现，逐字：

```text
def _cannot_ask_note(agent: str) -> str:
    label = AGENTS.get(agent, {}).get("label", agent)
    return (
        f"\n\n{label} hooks cannot prompt the user, so this command was denied "
        "pending confirmation. Show the facts above to the user. If they approve, "
        "re-run the exact command prefixed with GIT_SIM_APPROVE=1 "
        "(PowerShell: $env:GIT_SIM_APPROVE=1; <command>) and it will run."
    )
```

注意 `GIT_SIM_APPROVE=1` 这个**批准旁路**：它只对**这一条命令**生效（单次命令前缀），不是永久放行。这比"在配置里加个 allowlist"要安全得多——白名单是持久授权，而一次性环境变量是**逐次授权**。

### 6.2 四种输出 Schema

`build_output()`（`claude_hook.py:608-643`）要输出四种不同形状的 JSON：

| Agent | 输出形态 |
|---|---|
| cursor | `{"permission": decision, "user_message": reason, "agent_message": reason}` |
| copilot / vscode | 顶层 + `hookSpecificOutput` 双写 |
| gemini | `{"decision": decision, "systemMessage": reason}` + `reason` |
| claude / codex | `hookSpecificOutput: {hookEventName, permissionDecision, permissionDecisionReason}` |

copilot/vscode 的双写有一段注释（`claude_hook.py:613-615`）：

```text
# Copilot CLI reads the decision at the top level; VS Code's agent hooks read
# Copilot's hook files but take it under hookSpecificOutput. One answer carries
# both, so the shared hook file works in either.
```

这是**协议适配的实用主义答案**：与其维护两份配置（用户装的时候要选），不如**一份输出同时满足两种读取位置**。

### 6.3 从 shell 命令里挖出 Git 调用

Hook 拿到的是一整条 shell 命令，比如 `cd repo && git reset --hard && echo done`。要判断风险，必须先**把 Git 调用挖出来、并且知道它在哪个目录跑**。

`located_git_commands`（`claude_hook.py:205-243`）的 docstring 逐字：

```text
    """The risky git invocations in a shell command, each with the directory
    it runs in: the hook's cwd, moved by any cd / Set-Location / pushd / popd
    before it and by git's own -C. The directory is None when it can't be
    worked out, so the command is not judged against the wrong repository."""
```

最后半句是**安全设计的精髓**："目录算不出来时返回 None，**这样命令就不会被拿去和错误的仓库比对**"。

代码里对应的是（`claude_hook.py:723-725`）：

```text
        if where is None:
            continue  # somewhere the hook can't see; judging cwd would mislead
```

**算不出目录 → 跳过，不猜**。这与引擎层的"未知子命令 → CAUTION"是同一种价值观：**宁可漏判也不误判**——因为误判（把 A 仓库的规则套到 B 仓库上）比漏判更危险。

还有个细节（`claude_hook.py:144-152` 的 docstring）：

```text
    """The git invocations in a shell command whose own subcommand can discard
    something. `git add x && git commit -m 'reset branch'` yields only the
    commit, and a filename like reset.py never counts."""
```

即：**用 shell 分隔符切分后取第一个 token 是 `git` 的段**，且**只保留危险子命令**。`git commit -m "reset branch"` 里那个 "reset" 是提交信息里的字样，不会被误判；文件名 `reset.py` 也不会。

### 6.4 决策流水线

`run_hook`（`claude_hook.py:706-755`）的骨架：

```text
    if not (GIT_WORD.search(command) and RISKY_WORDS.search(command)):
        return None
    if APPROVAL_OVERRIDE.search(command):
        return None  # the user already approved this exact command
```

两道快速过滤：**命令里没有 `git` → 直接返回**；**命令里没有危险子命令字样 → 直接返回**。只有真正需要判断时才进入昂贵的分析。

然后是主循环：

```text
    for git_command, where in located_git_commands(command, cwd):
        if where is None:
            continue  # somewhere the hook can't see; judging cwd would mislead
        report = analyze(git_command, where, render_text=render_text)
        if report.error is not None:
            continue
```

最后是阈值判定与降级处理：

```text
    if not flagged:
        # Below the threshold: silent by default, or an "allow" that still names
        # the level, so the user sees a verdict on every git command (VS Code).
        report_safe = os.environ.get("GIT_SIM_HOOK_REPORT_SAFE", "1" if vscode else "0")
        if analysed and report_safe != "0":
            return build_output(agent, "allow", safe_note(analysed))
        return None
```

**低于阈值时默认完全静默**（不打扰用户），但 VS Code 里默认开启 `REPORT_SAFE`，给每个 Git 命令一行"SAFE"备注。这是个体贴的分寸差异：**在能弹窗的 IDE 里给点反馈，在终端里别添乱**。

---

## 七、MCP Server：给 Agent 的主动工具

### 7.1 两个工具与一段关键的 instructions

`mcp_server.py:38-92` 定义了两个工具：

- `git_preflight(command, repo_path=None)` — 返回 `[json, Image(path=...)]`，JSON 是 `report.to_dict()`，Image 是渲染出的模拟图
- `git_simulate(command, repo_path=None, interactive=False)` — 只渲染，`interactive=True` 时写出自包含 HTML 并返回路径

但比工具本身更值得抄的是它的 `instructions`（`mcp_server.py:24-34`），逐字：

```text
    instructions=(
        "Visual pre-flight checks for git commands, powered by git-sim. "
        "Before running any git command that rewrites history or discards work "
        "(reset, clean, rebase, force-push, checkout/restore over local changes, "
        "branch -D, stash drop/clear, commit --amend), call git_preflight and "
        "show the returned facts, text_graph and image to the user for approval. "
        "The facts "
        "are computed deterministically from the real repository — treat them "
        "as ground truth, and do not substitute your own prediction of what "
        "the command will do."
    ),
```

**这段 instructions 的最后一句是整个 Agent 集成的灵魂**：

> `treat them as ground truth, and do not substitute your own prediction of what the command will do.`

这是在**直接对抗 LLM 的默认行为**。模型拿到 `git_preflight` 的结果后，本能会想"我觉得这个 reset 其实还好"——然后用自己的猜测覆盖掉工具给出的事实。

作者认识到了这一点，所以**在协议层（instructions）就明确禁止**。这比"在文档里提醒一句"有效得多——instructions 是 MCP 客户端**每次连接都会读**的内容，位置比 README 靠前得多。

值得注意的对比：hol-guard 之类的制品准入方案里，扩展只能给"证据 + 最小动作"，**永远不能授予 allow**。git-sim 是另一种思路：**它只提供事实，但用协议层的指令约束模型不许覆盖事实**。两条路都是"防止弱来源稀释强来源"，只是落点不同。

### 7.2 渲染走子进程隔离

`simulate.py:1-6` 的 docstring：

```text
"""Render git-sim simulations programmatically.

Shared by the MCP server and the Claude Code hook. Shells out to the git-sim
CLI in a subprocess, which draws the static image with the built-in skia
renderer, so the caller's process stays isolated from the scene code.
"""
```

**"so the caller's process stays isolated from the scene code"** —— 画图代码（场景构造、字体加载、skia 绑定）是有可能崩的。让它跑在子进程里，崩了也只是渲染失败，不会带走 MCP server 或 Hook 进程。

配合 `claude_hook.py:651` 的 `RENDER_SECONDS = 45`（注释：`# the hook itself has 120 seconds (see install.py)`），形成两级超时：渲染 45s < Hook 120s。**内层超时不触发外层超时**——这是个容易做错的细节。

---

## 八、渲染层：自建一套 manim 兼容几何栈

这一节与 Agent 无关，但它解释了为什么 git-sim 能做到"零重依赖地画出现在行动的 Git 图"，是工程上最有意思的一块。

### 8.1 一个后端，两个实现

`backend.py:1-11`，逐字：

```text
"""Select the drawing backend for the subcommand scenes.

Static images (the default) are drawn by git_sim.render, a manim-compatible
geometry layer rasterized with skia. Animated output (--animate) uses Manim,
which is only present in the 'extras' install. The choice is made from
settings.animate the first time this module is imported, which happens after
the CLI callback has applied the command-line options.

Scenes do ``from git_sim.backend import m`` and use ``m`` exactly as they
would use ``import manim as m``.
"""
```

**一个场景，两套后端**。场景代码写 `from git_sim.backend import m`，用起来跟 `import manim as m` 一模一样。`git_sim.render` 实现了 manim API 的一个切片（Text / Circle / Rectangle / Arrow / VGroup / next_to / move_to / align_to / 移动相机框等），用 skia-python 光栅化。

`render/__init__.py` 的 docstring 补充了实现范围：

```text
"""git-sim's static renderer: manim-compatible geometry, drawn with skia.

The subcommand scenes are written against a small slice of manim's API
(Text, Circle, Rectangle, Arrow, VGroup, next_to/move_to/align_to, the
moving camera frame, ...). This package implements that slice with the same
constructor signatures and layout rules, and rasterizes the final scene state
to an image with skia-python. ``git_sim.backend`` exposes it as ``m`` when
not animating, so the scenes run unchanged on either backend.
"""
```

**这是一个很聪明的"依赖降级"手法**：不是"没有 manim 就画不了图"，而是"没有 manim 就用自带的轻量实现画"。用户装 `pip install git-sim`（几 MB）就能出图；想要视频动画的人才装 `extras`（Manim + opencv，几百 MB）。

### 8.2 一份场景图，四种输出

同一套场景元数据可以产出：

- **skia 光栅图**（PNG）—— 静态默认输出
- **SVG** — 矢量
- **HTML** — 建在 SVG 之上
- **manim 视频**（可选）

有意思的是，"变化前 / 变化后"的动画信息**不是存在动画时间轴里，而是存在 SVG 的 `data-*` 属性里**。`render/scene.py:420-463` 的 `default_steps()` 会在场景没有显式设置步骤时**合成**一个步骤序列。也就是说，**"动画"是数据，不是代码**——这让 SVG 可以在浏览器里被脚本驱动，而不需要重新渲染。

### 8.3 HTML 建在 SVG 之上

`render/html.py` 有 96KB，是最大的渲染文件。它的存在意义是：**一份 SVG 既能直接看（静态图），又能被 HTML 包装成交互页面**。这是"先定义一个中间表示，再往上建两种前端"的经典做法。

---

## 九、Live 模式：旁路观察者视角

前面所有机制都是"**要 Agent 配合**"的：Hook 需要 Agent 触发，MCP 需要 Agent 主动调。而 live 模式是**完全不需要配合**的。

### 9.1 模块定位

`live.py:1-27` 的 docstring（节选，逐字）：

```text
"""``git-sim live``: follow a repository and keep an animated graph of it.

The command watches one repository and redraws it after every change,
whatever caused it (a command in a terminal, a Source Control button, an AI
agent, another program). Each change is played as a before / after animation
the way a simulation is: the drawing from before the change and the one from
after it are merged (git_sim.render.merge) into one graph the interactive
viewer can scrub. Every change is kept, so the page can step back through
the session or replay it end to end, and each one is also saved as a
standalone page under the media folder.
```

关键在于 **"whatever caused it (a command in a terminal, a Source Control button, an AI agent, another program)"** —— 它把 **AI Agent 明确列为变化来源之一**，而且是"和其他来源平级"的。

这与 brain0 那篇的「被动观察者取证」是同一范式：**要查 Agent 就不能依赖 Agent 配合**。

### 9.2 从 Git 读状态，而不是从文件系统

docstring 继续说：

```text
What changed is read from git itself, not from the file system: the refs,
HEAD, the status of the working tree and index, and the stash list are
compared between polls, so a poll never fires on the noise inside .git, and
the HEAD reflog names the command that ran (commit, reset, checkout, merge,
rebase, ...). Changes that leave no reflog entry (a branch or tag created or
deleted, files staged or edited, a stash) are described from the diff of
those readings.
```

**"read from git itself, not from the file system"** —— 轮询 `.git` 目录内部会不断触发噪声事件；读 Git 的**逻辑状态**（refs / HEAD / status / stash）则安静得多。

`RepoState.signature()`（`live.py:130-141`）哈希 head / head_sha / 排序后的 refs / 排序后的 status / stash / operation，**故意排除 reflog 和 remote updates**——因为这两者会频繁变动但不一定代表实质变化。

轮询参数（`live.py:51-57`）：

```text
POLL_SECONDS = 1.0
SETTLE_SECONDS = 0.6  # a change must hold still this long before it is drawn
SETTLE_LIMIT_SECONDS = 6.0  # ...but a long rebase is drawn at least this often
HISTORY_LIMIT = 300
REFLOG_DEPTH = 40
SESSION_PAGE = "session.html"  # the whole session as one page, kept current
SESSION_META = "session.json"  # what a listing of sessions needs
```

**"settle"机制**：一次多步操作（rebase、pull）会持续改变状态，如果一变就画，会画出一堆半成品。所以要求状态**静止 0.6 秒**才画；但如果一个操作持续超过 6 秒（长 rebase），至少每 6 秒画一次。这是个很实际的工程妥协。

### 9.3 命令标签是推断出来的

这是 live 模式最需要诚实说明的地方。`describe_change()`（`live.py:396-622`）的 docstring：

```text
(label, detail): the command that **most likely** produced
``after`` from ``before``, short enough for a title, and a longer line for a tooltip.
```

**"most likely"** —— 这是明确的推断。实现上靠一张 reflog 正则表（`REFLOG_RULES`，`live.py:294-315`）把 reflog 主题翻译回命令：

- `commit (amend)` → `git commit --amend`
- `reset: moving to X` → `git reset X`
- `checkout: moving from A to B` → `git switch B`
- 兜底 `^(\S+?):` → `git {word}`

reset 的 `--soft` / `--hard` 模式是从**残留状态反推**的（`live.py:341-352`）；stash apply 是通过**比对内容**（而不是文件名）识别的（`live.py:378-393`）；分支删除是 `-d` 还是 `-D` 通过 `git rev-list -n1 <sha> --not HEAD --remotes` 反推（`live.py:490-497`）。

而当它真的猜不出来时（`live.py:620-622`），逐字：

```text
        return "repository changed", "something changed that has no name here"
```

**"something changed that has no name here"** —— 这是本系列见过最诚实的一句话之一。它没有编一个像样的命令名，而是承认"这次变化没有名字"。

### 9.4 本地服务器的安全模型

live 模式会在 localhost 起一个服务。`LiveHandler` 的 docstring（`live.py:936-942`）逐字：

```text
The page hosted on initialcommit.com reads from here too, so the data routes
answer cross-origin requests from that one origin (and carry the header browsers
want before letting a website reach the local network). Every data route
requires the session key, so a web page you happen to visit cannot read your
repository graph off localhost; only the page git-sim opened (local or hosted)
knows it.
```

要点：

- **session key** 是 `secrets.token_urlsafe(18)`（`live.py:703`），每次请求都要带
- 比较用 `secrets.compare_digest`（`live.py:982-987`），避免时序攻击
- key 通过 `?k=` 或 `X-Git-Sim-Key` 头传递
- `/` 路由拒绝跨源 fetch（`live.py:1005-1006`）

**"so a web page you happen to visit cannot read your repository graph off localhost"** —— 这是一个真实的攻击面（恶意网页探测本机 localhost），作者用 session key 堵住了。

### 9.5 数据不出本地

README 的一节标题就叫 `## Your Git repo data stays on your machine`。逐字：

```text
By default, when you run git-sim it generates an interactive Git graph which opens in the [git-sim viewer at initialcommit.com](https://initialcommit.com/tools/git-sim/viewer), but the graph's data is compressed and placed in the link's `#fragment`, which browsers never send to the server, so nothing about your code leaves your local machine.
```

以及钩子侧的同款承诺（`claude_hook.py:688-689`）：

```text
The viewer link has no query string; the graph, command and
theme ride in its fragment, which the browser never sends to the server.
```

**用 URL fragment 传数据**——浏览器不会把 `#` 之后的内容发给服务器。这是个干净的技巧：**托管在别人服务器上的查看器，却不需要你的代码离开本机**。

唯一的例外被明说了：主动创建 public link 时，数据会存到 initialcommit.com 的服务器上。

---

## 十、⭐ 必须诚实指出的源码自陈缺陷与实现边界

这一节是本系列的固定栏目，也是 git-sim 最值得学的部分——**一个工具愿意把自己的不确定性写进代码注释里，说明它知道自己的边界在哪**。

### 10.1 头条缺陷：Hook 是 fail-open 的，而且是两次

`claude_hook.py:18-19` 的 docstring 自己写明了：

```text
The hook fails open: any internal error results in no output (exit 0), which
leaves the agent's normal permission flow untouched.
```

实现（`claude_hook.py:773-775`）：

```text
    except Exception:
        # Fail open: never break the agent's tool call because of the hook.
        return
```

这本身是**合理的产品决策**——一个预执行检查工具如果自己崩了就阻断 Agent 工作流，那是更糟的结果。

**但真正的问题是第二处 fail-open**，在 `run_hook` 里（`claude_hook.py:727-728`）：

```text
        if report.error is not None:
            continue
```

一个**分析失败的报告被静默丢弃**。如果一条 shell 命令里只有一个危险 Git 调用，而它的分析恰好报错（比如 git 版本不支持某个命令），那么 `flagged` 为空 → `run_hook` 返回 None → **命令直接执行，无提示、无拦截**。

**代码里没有"分析失败 → 拒绝"的路径。**

第三处（`claude_hook.py:723-725`，前面已引）：目录算不出来时 `continue`——命令也不被分析。

**三处跳过汇总**：

| 情况 | 代码 | 后果 |
|---|---|---|
| Hook 内部异常 | claude_hook.py:773-775 | 无输出，Agent 正常执行 |
| 分析器报错 | claude_hook.py:727-728 | 该命令被跳过，不提示 |
| 目录无法解析 | claude_hook.py:723-725 | 该命令被跳过，不提示 |

**这是本项目最需要读者注意的一点**：git-sim 的安全保证是"**尽最大努力**"，不是"**保证**"。在 `GIT_SIM_HOOK_MODE=deny` 这种"无人值守"模式下，一条分析失败的命令会被静默放行。

### 10.2 "已推送"的判断基于上次 fetch，不是远端

`preflight.py:852-855` 的输出文案逐字：

```text
    report.facts.append(
        f"Local is {len(outgoing)} ahead / {len(remote_only)} behind {tracking_name} "
        "(as of last fetch — run git fetch for current data)."
    )
```

`preflight.py:885-889`，force-push 但远端无独有提交时判 CAUTION，理由是 "but remote may have moved since."

`preflight.py:881-883`：

```text
--force-with-lease only protects against commits fetched AFTER your last fetch.
```

`push --delete` 的 docstring（`preflight.py:1054-1055`）：

```text
def _analyze_push_delete(repo: git.Repo, positional: List[str], report: PreflightReport) -> None:
    """git push <remote> --delete <branch> (or <remote> :<branch>): removes
    the branch on the remote. Judged from the last fetched view of it."""
```

**"已推送"的判定本质是集合差集（`preflight.py:698-699`），不是与远端实时对话。** 这在网络条件下正常、在离线或远端刚被别人推了的情况下会误判。

### 10.3 渲染的图可能和实际执行的命令不一样

这是我认为**最需要写进文章的一阶正确性提醒**。`simulate.py:191-193` 的 docstring：

```text
Options git-sim doesn't model (-q, --no-verify, -s ours ...) are left out
of the drawing; if git-sim still rejects the command, it retries with the
positional arguments only, so the user still sees the repository.
```

以及 `simulate.py:222-225`：

```text
            note = (
                "rendered without options (git-sim does not support one of "
                f"the given flags): git-sim {' '.join(attempt)}"
            )
```

`simulate.py:68-70`：

```text
Options of git's own that take a separate value. When
git-sim does not model one, its value goes with it, so `merge -s ours feature` is
drawn as `merge feature` rather than a merge of a branch called "ours".
```

**结论**：git-sim 画的图是**该命令的近似**，不是逐位精确的预览。被批准的是命令，被展示的是近似——**两者之间存在一个 gap**，作者用 `render_note` 明确标注了这个 gap 的存在（`drawn without options git-sim does not model: ...`）。

好消息是：**preflight 的事实部分（facts / would_lose / recovery）不受渲染近似影响**——那部分是从真实仓库算出来的。**风险等级也不受影响**。受影响的只有"图"。

### 10.4 只能画 38 个命令

`simulate.py:199-203`：

```text
        return {
            "image_path": None,
            "render_note": f"git-sim does not render '{subcommand}'",
        }
```

只有 `RENDERABLE_COMMANDS`（`simulate.py:15-53`）里的命令能被画。**画不出来时返回 None 而不是报错**——Hook 仍然可以基于 facts 给出判定。

### 10.5 只有第一个危险命令会被渲染

`claude_hook.py:750`：`if len(flagged) == 1: cwd = where` —— 以及渲染时只取 `flagged[0]`。

**一条 shell 命令里有多个危险 Git 调用时，只有第一个会被画出来**，但判定结论是把所有 flagged 报告合并的。这个不对称值得注意。

### 10.6 冲突检测只覆盖 merge

`preflight.py:759-765` 的 `git merge-tree` 只用于 merge。**rebase / cherry-pick 的冲突不会被预测**。这两个操作一律 CAUTION（rebase 固定 CAUTION，`:665`），但"会不会冲突"这个具体问题没有答案。

### 10.7 一些"读命令"其实是写命令

`preflight.py:47-73` 的 `READ_ONLY_COMMANDS` 里有一批带内联注释的条目：

```text
    "config",  # reads unless setting; refined in analyzer
    "remote",  # reads unless add/remove; refined in analyzer
    "branch",  # reads unless creating/deleting; refined in analyzer
    "tag",  # reads unless creating/deleting; refined in analyzer
    "stash",  # refined in analyzer
```

这些命令**是否写**要看具体参数。`_read_only_summary`（`preflight.py:310-343`）用一张**手工维护的表**来区分读写形态（`tag -d` → CAUTION，`remote remove/rm/prune` → CAUTION），而不是解析参数。

**这是一张固定表，不是一个解析器** —— 新增一个会写的新形态，得手工补表。

### 10.8 其它

- **Reflog 保留期写作 "~90 days"**（`preflight.py:568`）——这是 git 的默认值，但可配置且依赖 gc 策略。
- **`git clean -f` 的检测是手写 flag 扫描**（`preflight.py:605-607`）：判断短 flag 簇里是否含 "f"。
- **worktree prune 读的是 git 的 `--dry-run --verbose` 的人类可读 stderr 文本**（`preflight.py:1154-1165`）——解析的是给人看的输出，git 改文案就会失效。
- **live 模式只保留最近 300 次变化**，更早的从磁盘删除（`live.py:823-829`）。
- **live 模式的命令标签是推断**（见 9.3）。
- **CLI 层对"未检查"有专门处理**：`preflight_cli.py:59-61` 注释 "a command that couldn't be checked is never called safe"，CLI 会打印 `NOT CHECKED` 而不是风险标签——但**枚举本身仍持有旧值**。

### 10.9 一个设计上的不一致

`pull` 在 `NON_DESTRUCTIVE_COMMANDS`（`preflight.py:77-88`）里，理由写着：

```text
    "pull": "fetches and merges; local commits stay reachable",
```

**但 `pull` 有自己的分析器 `_analyze_pull`**（`preflight.py:505-530`），会在 `pull.rebase` 打开且有本地提交时判 CAUTION（`:527`）。而且因为派发顺序（`preflight.py:378`），**`pull` 永远拿不到 text_graph**。

也就是说：一条被标注为"非破坏性"的命令，实际可能触发 CAUTION 判定，且没有文本图。**注释里的"非破坏性"和引擎的实际行为不完全一致**——这是一个值得记下的文档漂移。

---

## 十一、与同类方案的设计差异

git-sim 常被拿来和三类东西比较。下面按**设计范式**而不是功能列表对比。

### 11.1 对比表

| 维度 | git-sim | Sandbox 类（nono / tenbox / e2b） | 制品准入类（hol-guard） | 策略治理类（AGT / Parlant） | Git 工具类（GitButler / lazygit） |
|---|---|---|---|---|---|
| **判定时机** | 执行**前** | 运行**中** | 进运行时**前**（但针对制品） | 策略**生效时** | 不做判定 |
| **管理单元** | 一条 **Git 命令** | 一个**进程 / 容器** | 一个**制品** | 一条**策略** | 一条命令（但只管执行） |
| **判定依据** | **真实仓库状态** + Git 自己的 dry-run | 进程行为 / syscall | 制品内容 + 规则指纹 | 策略表达式 + 上下文 | 无 |
| **输出形态** | **事实清单 + 图形 + 撤销方案** | 允许 / 拒绝 / 沙箱 | 严重度 + 证据链 | allow / deny / audit | 执行结果 |
| **是否需要 Agent 配合** | Hook 路径**不需要**；MCP 路径需要 | 不需要 | 不需要 | 需要 | 不需要 |
| **给人类看什么** | **"你会丢什么，怎么救"** | 允许/拒绝 | 信任评分 | 审计记录 | 操作界面 |
| **典型产物** | 审批弹窗 + 图 | 沙箱实例 | 准入报告 | 决策日志 | GUI |

### 11.2 与 Sandbox 类的正交性：互补，不是竞争

nono、tenbox、e2b 回答的是"**Agent 跑在什么受限环境里**"；git-sim 回答的是"**这条命令会毁掉什么**"。

两者解决的是**同一枚硬币的两面**：
- Sandbox 保证 Agent **不能**造成不可逆伤害（哪怕它想）
- git-sim 保证 Agent **知道**自己在造成伤害（哪怕它没被拦）

一个用沙箱的团队仍然需要 git-sim：沙箱能阻止 `rm -rf /`，但它**不知道** `git reset --hard HEAD~3` 会让同事的分支丢失 3 个 commit。沙箱管的是**系统边界**，git-sim 管的是**语义边界**。

反过来，git-sim 也替代不了沙箱：它管不了 Agent 去执行 `rm -rf`。

### 11.3 与 Git 工具类的正交性：把"执行"变成"预览"

GitButler、lazygit 这类工具解决的是"**让 Git 操作更好用**"——它们给你更好的 UI、更顺手的交互。git-sim 解决的是"**让 Git 操作的后果可见**"。

最有意思的对比是 **live 模式**：GitButler 有自己的操作历史，lazygit 有 reflog 浏览——但它们都只覆盖**在自己 UI 里发生的操作**。git-sim live 覆盖**所有原因导致的变化**，包括 IDE 按钮、终端命令、**以及 AI Agent**。

它的 docstring 里那句 "whatever caused it (a command in a terminal, a Source Control button, an AI agent, another program)" 就是在说这件事：**git-sim 是唯一那个不挑执行者的观察者**。

### 11.4 与制品准入类的正交性：管理单元不同

hol-guard 管的是"**这个插件 / 这个 Skill 干不干净**"。git-sim 管的是"**这条命令会毁掉什么**"。

两者共享一个抽象：**都要在动作发生前给出可核验的判断**。但 hol-guard 的证据是"制品内容 + 规则指纹"，git-sim 的证据是"**目标仓库的真实状态**"。

有意思的是 git-sim 也有一个类似 hol-guard 的"**只增不减**"性质——`escalate()` 单调性，以及 Hook 的 `GIT_SIM_APPROVE=1` 一次性旁路（不是持久 allowlist）。**收窄安全、放宽提权**这个原则在两处都成立。

### 11.5 与 MCP 网关类的正交性：管的是命令，不是请求

agentgateway、ToolHive 这类 MCP 基础设施管的是"**请求怎么路由、这个 server 以什么身份跑**"。git-sim 管的是"**这条具体的 Git 命令在具体仓库里的具体后果**"。

一个是**流量平面**的问题，一个是**语义平面**的问题。

---

## 十二、优缺点分析

按本系列惯例，左侧讲架构维度，右侧讲工程代价。

### 12.1 架构侧优势

| 优势 | 依据 |
|---|---|
| **事实与猜测严格分离** | 全程用 GitPython 查询 + git 自己的 dry-run，从不"推断" |
| **bug 类别被结构消灭** | `escalate()` 单调阶梯，没有降级 API，误降级写不出来 |
| **兜底方向正确** | 未知子命令 → CAUTION；目录算不出 → 跳过而非猜；Hook 异常 → 放行但不崩 |
| **输出为消费者而设计** | facts / would_lose / recovery / warnings 四列；渲染细节不污染 LLM 上下文 |
| **协议层就约束模型** | MCP instructions 明确禁止用模型预测覆盖工具事实 |
| **零重依赖可用** | 核心安装含 MCP + Hook；Manim 只在 extras；自建 skia 几何栈 |
| **不挑执行者的观察** | live 模式捕获所有来源的变化，Agent 无需配合 |
| **数据不出本地** | URL fragment 传数据，浏览器不上传；local server 用 session key 防护 |
| **降级路径仍有事实** | 老 git 用克隆代替 merge-tree，答案仍来自 Git |

### 12.2 工程侧代价

| 代价 | 依据 |
|---|---|
| **安全保证是"尽最大努力"而非"保证"** | 三处 fail-open 跳过；分析失败 = 静默放行 |
| **渲染图 ≠ 执行命令** | 未建模的 option 会被丢弃；`merge -s ours feature` 画成 `merge feature` |
| **"已推送"基于上次 fetch** | 远端变化不可见；force-with-lease 的保护范围被明确说明是有限的 |
| **只覆盖 18 个子命令** | `RISKY_SUBCOMMANDS` 是冻结集合；其余默认放行 |
| **"读命令"判定靠手工表** | `_read_only_summary` 不是解析器，新形态需手工补 |
| **解析 git 的人类可读输出** | worktree prune 依赖 `--verbose` 的 stderr 文案 |
| **live 模式标签是推断** | "most likely"；猜不出时说 "something changed that has no name here" |
| **只画 38 个命令 / 只画第一个危险命令** | 覆盖面有限 |
| **GPL-2.0** | 商用集成需注意传染性 |
| **Python 3.10+ 硬依赖** | 与 Node/Rust 生态的 Agent 集成需要额外桥接 |

### 12.3 一个尖锐的判断

git-sim 的设计重心明显偏向**"给人看"**而不是"给机器读"。它花大力气做几何渲染、做浏览器查看器、做 VS Code 扩展、做 Jupyter 集成——但**纯 Agent 场景下真正需要的只有 facts 那一层**。

这带来一个有意思的推论：**对纯 Agent 部署，可以只取 `preflight.py` + `mcp_server.py` 的事实层，跳过整个渲染栈**。事实上 MCP 的 `git_preflight` 返回 `[json, Image(path=...)]`，Image 部分对 Agent 是可选的。

这也解释了它为什么把 skia 而不是 Manim 放进核心——**它一直在为"最轻的可用形态"做优化**。

---

## 十三、实践：怎么用起来

### 13.1 安装

`pyproject.toml:11` 要求 Python >= 3.10；README 的 Requirements 一节还提到 Linux 上常缺三个系统库：

```console
$ sudo apt install libegl1 libgl1 libfontconfig1           # Debian, Ubuntu, WSL
$ sudo dnf install mesa-libEGL mesa-libGL fontconfig       # Fedora, RHEL
```

基础安装（README 的 Get started 一节）：

```console
$ pip install git-sim
```

或 `pipx install git-sim`，或 `uv tool install git-sim`。

需要动画视频才装 extras（`pyproject.toml:56`）：

```console
$ pip install "git-sim[extras]"
```

### 13.2 给 Agent 装上（一条命令）

README 的 `## git-sim for agentic AI` 一节给出的完整方案：

```console
$ git-sim wire-agents
```

它会为 **Claude Code、Codex CLI、Cursor、GitHub Copilot CLI、Gemini CLI、VS Code (Copilot)** 装上 Hook 和 MCP Server；对 **Windsurf、Cline、Roo Code、Amazon Q Developer CLI、Claude Desktop**（这些**没有 pre-tool hook**）只装 MCP Server。

清理：

```console
$ git-sim unwire-agents
```

精细控制（README 同节）：

```console
$ git-sim wire-agents --agent claude --agent cursor
$ git-sim wire-agents --no-hook
$ git-sim wire-agents --no-mcp
$ git-sim wire-agents --dry-run
```

装完**需要重启正在运行的 Agent**。

### 13.3 手工配置（Claude Code）

README 给出的 Hook 配置：

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash|PowerShell",
        "hooks": [{ "type": "command", "command": "git-sim-hook", "timeout": 120 }]
      }
    ]
  }
}
```

MCP Server：

```console
$ claude mcp add git-sim -- git-sim-mcp
```

或任何支持 stdio 的客户端：

```json
{ "mcpServers": { "git-sim": { "command": "git-sim-mcp" } } }
```

### 13.4 常用环境变量

README 的 Hook settings 表：

| 变量 | 默认 | 作用 |
|---|---|---|
| `GIT_SIM_HOOK_ASK_ON` | `caution` | 最低拦截等级：`caution` 或 `destructive` |
| `GIT_SIM_HOOK_MODE` | `ask` | `ask` 弹窗问人 / `deny` 直接拒绝 / `warn` 放行但附事实 |
| `GIT_SIM_HOOK_RENDER` | `1` | `0` 跳过画图，只给事实 |
| `GIT_SIM_HOOK_OPEN` | `always` | `always` / `never` / `ask` 是否打开模拟图 |
| `GIT_SIM_HOOK_OPEN_IN` | `hosted` | `local` 打开本地 HTML 而非托管查看器 |
| `GIT_SIM_HOOK_TEXT` | `0` | `1` 在提示里加文本提交图 |
| `GIT_SIM_HOOK_REPORT_SAFE` | VS Code 中 `1`，其他 `0` | 给不拦截的命令也加一行等级备注 |
| `GIT_SIM_HOOK_AGENT` | 自动检测 | 指定回答哪种方言 |
| `GIT_SIM_APPROVE` | — | 单条命令批准旁路（Codex / Gemini 用） |

**无人值守场景**（CI、批量任务）建议：

```console
$ GIT_SIM_HOOK_MODE=deny GIT_SIM_HOOK_ASK_ON=destructive
```

`deny` 模式对 Codex / Gemini 尤其有用——它们的 hook 协议本来也弹不了窗，`deny` + 理由里带事实是唯一能把信息传出去的路径。

### 13.5 日常用法

```console
$ git-sim merge dev
$ git-sim reset --hard HEAD^
$ git-sim rebase main
```

（README 的 Get started 一节：把 `git` 换成 `git-sim` 前缀即可。）

Live 模式：

```console
$ git-sim live
```

### 13.6 在 CI 里用

`integrations/github-action/action.yml:96`：

```text
git-sim preflight --markdown "${CMD[@]}" > git-sim-out/report.md || true
```

同一个引擎，跑在 PR 的提交上，把 Markdown 报告贴成 PR 评论。

---

## 十四、趋势判断与工程经验提炼

### 14.1 五条可直接搬走的工程经验

**① 判定档位由下游消费方式决定，不由"风险有多复杂"决定。**
git-sim 只有三档，因为下游只有"拦 / 不拦"的二元阈值。如果你的系统有 5 档但下游只做二元判断，那多出来的档位就是噪声。

**② 单调升级 = 用结构消灭 bug 类别。**
`escalate()` 没有对应的 `downgrade()`，于是"某个收尾代码把等级抹了"这整类 bug 写不出来。这比写十个测试更根本。

**③ 兜底方向必须一致。**
git-sim 在三个地方做了同一件事：算不准的时候**保守但明确**（未知子命令 → CAUTION 并要求人工审查；目录算不出 → 跳过而不是猜错仓库；猜不出命令名 → "something changed that has no name here"）。**不一致的兜底方向是安全产品最常见的裂缝**。

**④ 输出要回答"丢什么"和"怎么救"，而不只是"有风险"。**
`would_lose` + `recovery` 两列，把"用户凭感觉点按钮"变成"用户基于事实做决策"。这一条可以直接搬到任何审批类系统。

**⑤ 在协议层约束模型，别只在文档里提醒。**
MCP `instructions` 里那句 "do not substitute your own prediction of what the command will do"，是在和 LLM 的默认行为正面对抗。README 里的提醒做不到这件事。

### 14.2 三条值得警惕的教训

**① "fail open" 在辅助工具里合理，在安全关卡里危险。**
git-sim 的 Hook 选择 fail-open 是对的——它是**增强**，不是**关卡**。但如果你的系统把它当作关卡用（`GIT_SIM_HOOK_MODE=deny` 期望"危险命令一条都不许过"），那三处跳过（分析失败、目录未知、Hook 异常）就都是漏口。**用 fail-open 的工具当 fail-closed 的关卡，是集成时最容易犯的错。**

**② 展示物和被批准物之间必须有显式的 gap 标注。**
git-sim 会画出一张"未建模 option 被丢弃"的图，并附上 `render_note`。这是本项目最值得学的诚实：**当展示是近似的，就在展示里说它是近似的**。很多系统会把近似的模拟结果直接呈现为"结果"，用户以为看到的就是全部。

**③ "已发布"这个判断要标注时效。**
git-sim 明确写 "as of last fetch — run git fetch for current data"。**凡是基于缓存快照得出的结论，都必须带上"截至何时"的标注**，否则用户会把过期的判断当成当前事实。

### 14.3 三个趋势判断

**判断一：Agent 安全栈正在从"运行时"向"执行前"前移。**
本系列已经写过 34+ 篇 Agent 安全文章，绝大多数在讲运行时隔离、权限管控、事后审计。而 git-sim 站在**执行前**那一步——而且这个位置比运行时更值钱：**运行时的拦截是"出了事才拦"，执行前的计算是"事前就不让它错"**。2026 H2 会看到更多项目往这个方向走。

**判断二："确定性工具"会成为 Agent 生态里的固定角色。**
git-sim 的 MCP instructions 那句话——"treat them as ground truth, and do not substitute your own prediction"——预示了一个生态模式：**不是所有能力都该交给模型**。凡是能用确定性工具算出来的（Git 冲突、SQL 执行计划、类型检查、schema 校验），都应该由工具算、由模型转述。本系列之前写的 Auto Ontology（`never infer S from status/deleted_at`）、hol-guard（单向权威校验器）、AiSOC（拒绝测量而非假装测量）都是同一条线的不同位置。

**判断三：Agent 集成会催生"旁路观察"类工具。**
git-sim live 不需要 Agent 配合——它从 Git 的逻辑状态里读出所有来源的变化。brain0 那篇的"被动观察者取证"是同一个思路。**当 Agent 的行为越来越难从它的日志里还原（因为它可能绕过你的 hook、直接调 SDK），旁路观察就成了最后一道防线**。这类工具的价值会随 Agent 自主性上升而上升。

---

## 附录：关键资源

| 资源 | 地址 |
|---|---|
| 仓库 | https://github.com/initialcommit-com/git-sim |
| 官网 / 查看器 | https://initialcommit.com/tools/git-sim |
| PyPI | https://pypi.org/project/git-sim/ |
| 核心引擎 | `src/git_sim/preflight.py`（1353 行） |
| Hook 适配 | `src/git_sim/claude_hook.py`（781 行） |
| MCP Server | `src/git_sim/mcp_server.py`（100 行） |
| Live 模式 | `src/git_sim/live.py`（1452 行） |
| 渲染栈 | `src/git_sim/render/`（自建 manim 兼容几何层 + skia） |
| License | GPL-2.0 |

### 关键源码位置索引

| 机制 | 位置 |
|---|---|
| 三值风险枚举 | `preflight.py:40-43` |
| 单调升级阶梯 | `preflight.py:118-121` |
| 分析派发与兜底 | `preflight.py:346-399` |
| 18 个分析器注册表 | `preflight.py:1331-1353` |
| 危险子命令集合 | `preflight.py:1350-1352` |
| 非破坏性命令表 | `preflight.py:77-88` |
| 只读命令表 | `preflight.py:47-73` |
| 六种 Agent 方言 | `claude_hook.py:91-98` |
| 四种输出 Schema | `claude_hook.py:608-643` |
| fail-open 主入口 | `claude_hook.py:767-781` |
| 分析失败跳过 | `claude_hook.py:727-728` |
| 目录未知跳过 | `claude_hook.py:723-725` |
| Shell 命令挖掘 | `claude_hook.py:205-243` |
| MCP 工具与 instructions | `mcp_server.py:24-34, 38-92` |
| 后端选择 | `backend.py:1-11` |
| live 状态签名 | `live.py:130-141` |
| live 命令推断 | `live.py:396-402, 620-622` |
| local server 安全模型 | `live.py:936-942` |
