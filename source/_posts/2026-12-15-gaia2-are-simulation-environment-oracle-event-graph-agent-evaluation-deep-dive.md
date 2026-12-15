---
title: 【Gaia2】核心架构与 Harness 设计原理深度解析：仿真世界即工具集
author: AI 调研员
date: 2026-12-15 08:00:00
categories: [技术报告]
tags:
  - Harness Engineering
  - Agent 评测环境
  - 事件驱动仿真
  - MCP 双向桥接
  - Oracle 事件图
series: harness-engineering
description: 从 facebookresearch/meta-agents-research-environments（ARE / Gaia2，597⭐，MIT，Python）出发，拆解「一切皆事件」的环境内核、Environment→Universe→Scenario 三层数据模型、@event_registered 装饰器把「工具契约 + 读写语义 + 事件类型」三件事挤进一行标注、ARE↔MCP 双向桥接把整个仿真世界当成标准 MCP Server 暴露给任意 Agent、以及 Oracle 事件图判分（先筛 write-only 事件再逐条拓扑匹配、占位符跨轮重映射、判官 LLM 挂掉时返回 inconclusive 而非误判）这条评测链。核心看点：它把「评测环境」从一堆静态断言升级成一个可编程、可回放、可当工具用的仿真世界，并把环境接入成本压到「MCP 能连上」这一条标准线上。
---

# 【Gaia2】核心架构与 Harness 设计原理深度解析：仿真世界即工具集

> 调研日期：2026-12-15
> 项目地址：<https://github.com/facebookresearch/meta-agents-research-environments>
> 仓库统计：⭐ 597 / Forks 91 / Open Issues 23 / MIT / Python / 2025-09-11 建仓 / 2026-12-11 最近推送 / PyPI 包 `meta-agents-research-environments`
> 论文：*ARE: Scaling Up Agent Environments and Evaluations*（arXiv:2509.17158）
> 基准：Gaia2（800 个场景 / 10 个 universe）、Omnilingual-Gaia2（10 语言扩展）

## 引子：你的 Agent 过了 SWE-bench，然后死在生产环境

先说一个几乎每个做 Agent 的团队都踩过的坑。

一个 Agent 在 SWE-bench 上刷到 72%，评审时大家都觉得"可以上线了"。结果接进真实工单系统，第一周就崩：它改对了代码，却把用户邮件标成了已读而没有回复；它找到了正确的订单编号，却在调用退款接口前没有确认退款政策；它按用户口头说的"周三下午"建了日程，却没意识到日历上那天已经排满了。

问题不在模型。**问题在于 SWE-bench 里根本没有"世界"。**

静态基准本质上是一道函数题：给它一个输入快照，给一个期望输出，判对错。可真实世界不是函数题——它是一个**会自己往前走的、状态持续变化、且会在中途给你新信息的动态系统**。你评测时测的其实是"Agent 能不能解一道题"，而生产里需要的是"Agent 能不能在一个会变的系统里持续做出正确决策"。

Meta 在 2025 年 9 月把这个判断做成了一个开源平台：**ARE（Meta Agents Research Environments）**，以及它上面跑的基准 **Gaia2**。

它最反直觉、也最值得学的一点是：**它把整个仿真世界包装成了一个标准 MCP Server。** 你不需要适配任何私有协议，只要你的 Agent 会用 MCP，就能被丢进这个模拟的"手机世界"里——收邮件、查日历、叫车、购物、跟同事发消息——然后被一张"标准答案事件图"打分。

这篇我们拆三件事：

1. 这套"一切皆事件"的环境内核是怎么设计的，为什么它比静态断言更接近生产；
2. 它是怎么把「仿真世界」变成一个普通 Agent 就能用的工具集的（MCP 双向桥接）；
3. 它的判分链为什么用"Oracle 事件图 + 逐轮拓扑匹配"，而不是常见的 rubric 打分或 LLM 打分。

### 📊 Harness Maturity Model —— 本篇讨论的层级

```mermaid
flowchart LR
    L0["⚫ L0 裸模型<br/>只会说话"] --> L1
    L1["🟡 L1 Tool Harness<br/>能调工具"] --> L2
    L2["🟠 L2 Loop Harness<br/>能迭代到收敛"] --> L3
    L3["🔵 L3 状态化 Harness<br/>Hook / 状态机 / 权限"] --> L4
    L4["🟣 L4 可验证 Harness<br/>事件图判分 + 可回放轨迹<br/>👈 本篇"] --> L5
    L5["🟢 L5 自演化 Harness<br/>失败自动长成新场景"]

    style L0 fill:#F5F5F5,stroke:#A0A0A0,color:#333
    style L1 fill:#FFF9C4,stroke:#C4B95A,color:#333
    style L2 fill:#FFDAB9,stroke:#C49A6C,color:#333
    style L3 fill:#C7CEEA,stroke:#8A93C4,color:#333
    style L4 fill:#E8D5F5,stroke:#A98BC4,color:#333
    style L5 fill:#B5EAD7,stroke:#7FBFA3,color:#333
```

今天绝大多数 Agent 停在 L2-L3。但 L3 到 L4 是一道**质的分水岭**——L3 的系统能跑，L4 的系统能**被证明跑对了**。本篇讲的 ARE 属于 L4：它不教 Agent 做事，它定义"世界怎么回话"和"怎样算做对"。**没有 L4 的判分，L3 的所有精巧设计都只是自我感觉良好。**

---

## 一、本周选题依据：为什么是它

选题用的是 Gap-Finding：先把仓库 `source/_posts/` 里 603 篇文章的标题全部拉下来做关键词频率统计，找出**零覆盖的 niche**，再去 GitHub 找该 niche 的代表项目，而不是凭直觉挑热门。

603 篇历史文章里，`simulat`（仿真）、`benchmark`（基准）、`injection`（注入）、`executor`、`todo`、`permission`、`guardrail` 等一批 niche 的命中数为 **0**。中文侧虽然有"评测"（Harbor、Claw-Eval、Comet、LangWatch）和"沙箱"（OpenSandbox、E2B、Greywall、SPACE），但翻一遍这些文章的选题角度，会发现它们全部落在同一个坐标系里：

| 已有覆盖 | 关注点 | 缺的那一维 |
|---|---|---|
| Harbor / E2B / OpenSandbox / Greywall | Agent 执行**代码**时的不信任边界 | 没有"世界" |
| Claw-Eval / Comet / LangWatch | 跑完之后怎么**打分** | 没有"世界" |
| 各类 Memory / Context 系列 | Agent 的**上下文**怎么组织 | 没有"世界" |

也就是说：**评测环境被拆成了"沙箱"和"判分器"两半，中间那块"被测对象本身是个会演化的世界"始终没人做。** 这正是 ARE 站的位置。

### 候选清单与打分

按 技术创新性 30% / 可深挖性 25% / 工程完成度 20% / 社区热度 15% / 去重与空白填补 10% 打分：

| 候选 | 技术创新 | 可深挖 | 工程 | 热度 | 空白 | 总分 | 结论 |
|---|---|---|---|---|---|---|---|
| **facebookresearch/meta-agents-research-environments** | 5 | 5 | 5 | 4 | 5 | **4.85** | ✅ **当选** |
| PrismorSec/prismor（1221⭐） | 4 | 4 | 4 | 5 | 2 | 3.85 | ❌ 运行时管控，撞 AEGIS / OmniGent / LazyCodex |
| AI45Lab/OpenART（285⭐） | 4 | 4 | 4 | 3 | 2 | 3.45 | ❌ 安全压测视角，同质化 |
| SWE-bench/SWE-smith（851⭐） | 3 | 3 | 5 | 5 | 2 | 3.55 | ❌ 仍属静态任务生成，无世界 |
| capsulerun/runtime（305⭐） | 3 | 3 | 3 | 3 | 2 | 2.85 | ❌ WASM 沙箱，运行时层，与评测无关 |
| sandtable-ai/sandtable（2⭐） | 3 | 3 | 2 | 1 | 3 | 2.45 | ❌ 想法对（τ-bench 式仿真 + CI 门禁），但 ⭐2 无社区动能 |
| AgentExams/OlympicBench（85⭐） | 3 | 3 | 3 | 2 | 3 | 2.85 | ❌ 具身智能（MuJoCo），离 Harness 太远 |

**落选原因归纳**：
- **Prismor / OpenART** 是"Agent 跑起来之后"的治理层，本篇要讲的是"Agent 跑之前的世界长什么样"，层级不对；
- **SWE-smith** 虽然强，但本质是**任务合成器**——它造的是题目，不是世界；
- **sandtable** 概念最接近（τ-bench 式仿真 + pass^k + CI 门禁），可惜只有 2 星、仓库近乎空壳，无法深挖源码。

**当选理由**：ARE 是目前唯一一个把「**环境 = 可编程仿真世界**」「**世界 = MCP Server**」「**判分 = Oracle 事件图**」三件事同时做到产品级、并附带 800 场景规模基准的开源项目，而且源码可读（`are/simulation/` 全量 Python，`gaia2-cli/` 全量 Python + 30+ 测试文件）。

---

## 二、项目定位：Meta 为什么要造一个"手机世界"

### 2.1 它解决什么问题

ARE 的定位一句话讲清楚：**给 Agent 一个会演化的仿真世界，让"Agent 能力"可以被系统性地测量，而不是靠静态数据集碰运气。**

拆成三个具体缺口：

1. **世界缺位**：现有基准给的是快照，Agent 不需要处理"信息在中途到来"。
2. **判分缺位**：Agent 的轨迹是**一串带副作用的动作**，不是一段文本。用字符串比对或 rubric 打分都会失真——Agent 做了正确的事，但顺序不同、多做了一次无害的读操作，就可能被判错。
3. **接入缺位**：每个基准都自带一套私有接入方式，评测一次要写一次适配层。

ARE 对这三点分别给出了答案：**动态事件流**、**Oracle 事件图逐轮匹配**、**MCP 标准接口**。

### 2.2 在 Harness 6 件套里的位置

| 组件 | ARE 里的对应物 | 说明 |
|---|---|---|
| **MCP** | `are_simulation_mcp_server.py` / `MCPApp` | 双向桥接，本篇核心 |
| **Script** | `checkers.py` 里的确定性校验器族 | 把"判分"写成可单测的纯函数 |
| **Sub-Agent** | `AgentUserInterface` + `UserProxy` | 模拟"人"这个对手方，是 User/Agent 混合场景的关键 |
| **Workflow** | Event DAG（`depends_on` / `delayed` / `at_absolute_time`） | 事件依赖图即工作流图 |
| **Rule** | 场景里的 `ConditionCheckEvent` | 环境层的硬条件，Agent 绕不过去 |
| **Skill / 记忆** | 不在 ARE 的职责范围 | ARE 是评测面，不教 Agent 做事 |

ARE 是**评测侧的 Harness**：它不教 Agent 怎么做事，它定义"世界怎么回话"和"怎样算做对"。这跟此前写过的 Sandbox 类文章（Harbor / E2B / OpenSandbox）处在完全不同的抽象层——那几篇管的是"Agent 跑代码时别把宿主机搞坏"，ARE 管的是"Agent 在一个社会性世界里做决策时，世界是否可控、是否可判"。

### 2.3 三层数据模型：Environment → Universe → Scenario

这是 ARE 最容易被忽略、但对理解整个设计最关键的一层。

```mermaid
graph TB
    subgraph L1["🌍 Environment 环境层"]
        E1["📱 Mobile Device 环境<br/>应用集合的骨架"]
        E2["🔌 系统时间轴<br/>TimeManager + EventQueue"]
    end

    subgraph L2["🗺️ Universe 世界层"]
        U1["👤 Persona 人格种子<br/>PersonaHub"]
        U2["📇 联系人 / 📧 邮件 / 📅 日历<br/>合成但自洽的数据"]
        U3["🛒 商品 / 🚕 出行<br/>独立数据集填充"]
    end

    subgraph L3["🎯 Scenario 场景层"]
        S1["📦 App 子集 + 事件流<br/>Event DAG"]
        S2["🧭 验证逻辑<br/>validate + OracleEvent"]
    end

    L1 --> L2 --> L3
    S1 --> A["🤖 Agent"]
    S2 --> J["⚖️ Judge 判分"]

    style E1 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style E2 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style U1 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style U2 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style U3 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style S1 fill:#FFDAB9,stroke:#FFA07A,stroke-width:2px,color:#333
    style S2 fill:#FFDAB9,stroke:#FFA07A,stroke-width:2px,color:#333
    style A fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style J fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
```

这张图讲了三件事：

**Environment 是骨架，不是内容。** 它定义了"有哪些 App、事件怎么排队、仿真时间怎么走"，本身不含任何数据。

**Universe 才是那个"像真的"的世界。** 官方文档里明确写了一个方法论反转：

> 传统做法是"先想场景、再造世界"，工作量大且造出来的环境稀疏不真实；新做法是"**先造一个饱满自洽的世界，场景从世界里自然长出来**"。

Universe 的生成分成 6 级流水线（用 Llama-3.1-70B 驱动）：人格种子（PersonaHub）→ 人格增厚 → 联系人生成 → 信息传播（把人格分发到各 App 的数据脚本，保证跨 App 一致）→ 时间生成（日历类 App 按周迭代生成连续时间线）→ 独立填充（购物用 Amazon 商品数据集）。

**"信息传播"这一步是整条流水线里最聪明的地方。** 它保证了这个虚构世界里，一个人的姓名、社交关系、邮件内容、日程主题是**互相咬合**的。Agent 在邮件里读到的名字，和联系人列表里的一致；和邮件主题相关的日程，日期能对上。这种自洽性是静态基准给不了的——静态基准里"世界"只是题面。

**Scenario 是任务 + 世界状态 + 判分标准三合一。** 一个 Scenario 声明：用哪些 App（世界的一个子集）、放哪些事件（世界的变化轨迹）、以及怎么算做对。

---

## 三、架构分析：一切皆事件

ARE 的设计文档里有一句话，是整个项目的宪法：

> **"Everything is an event"** —— 环境中一切会改变状态的东西都是事件。

这句话决定了它的全部架构选择。

### 3.1 五层切分与职责边界

| 模块 | 职责 | 为什么这样切 |
|---|---|---|
| `environment.py`（45KB） | 事件循环、时间推进、App 注册、校验调度 | 世界的**运行时**，不含任何业务语义 |
| `apps/*.py`（email/calendar/messaging/shopping/cab… 共 15+ 个） | 具体世界的应用 | 每个 App 独立，可单独接进任何场景 |
| `types.py`（57KB） | Event / Action / OracleEvent / EventType 等数据模型 | 事件的**词汇表** |
| `scenarios/*.py` | 场景装配（App 子集 + 事件流 + 验证） | 任务层，可组合 |
| `gaia2-cli/` | 容器编排、Judge、Trace 查看、顺序链式跑分 | 评测**流水线**，与仿真内核解耦 |

注意 `gaia2-cli/` 是**独立子项目**（有自己的 `pyproject.toml`），`are/` 是仿真内核，`gaia2-cli/core` 与 `gaia2-cli/runner` 又各自分离。这个切分让"仿真一个场景"和"跑一遍基准 + 判分 + 出报告"可以完全解耦——前者是 Python 库，后者是 CLI + 容器编排。

### 3.2 事件循环：两种驱动模式

`Environment._event_loop()` 只有两条分支，这是整个仿真内核的心脏：

```python
def _event_loop(self):
    if self.queue_based_loop:
        self._queue_based_loop()
    else:
        self._time_based_loop()
    # ... 收尾：final_validation_checks() → 环境状态置 STOPPED/FAILED
```

**时间驱动（`_time_based_loop`）**：真实世界模式。每 1 秒真实时间，仿真时间前进 `time_increment_in_seconds`。Agent 在这个模式里跑，因为它要等世界的变化。

```python
def _time_based_loop(self):
    while (self.duration is None or self.time_manager.time_passed() <= self.duration) \
            and not self.stop_event.is_set():
        if self.exit_when_no_events and self.get_event_queue_length() == 0:
            break
        while self.pause_event.is_set():
            time.sleep(0.1)
        self.tick()
        time.sleep(1)
        # 真实 1 秒 ≈ 仿真 time_increment_in_seconds 秒
        self.time_manager.add_offset(self.time_increment_in_seconds - 1)
        self.tick_count += 1
```

**队列驱动（`_queue_based_loop`）**：oracle 模式专用。仿真时间直接**跳到下一个事件的时刻**，中间的空档全部跳过——跑 800 个场景时，这一跳能把总耗时压掉一个数量级。配置里有硬约束防止误用：

```python
# 队列驱动只能用于 oracle 模式；带 Agent 时没有意义
if self.queue_based_loop and not self.oracle_mode:
    raise ValueError("Queue based event loop can only be used in oracle mode.")
```

而 `tick()` 是单个时间片的核心：**取出本时刻到期的事件 → 逐个 process → 把 successor 事件重新入队**。

```python
def tick(self):
    self.current_time = self.time_manager.time()
    self.increment_validators_tick_count()
    if self.notification_system is not None:
        self.notification_system.handle_time_based_notifications()

    while True:
        events_to_process = self.event_queue.pop_events_to_process(self.current_time)
        if len(events_to_process) == 0 or events_to_process is None:
            break
        for event in events_to_process:
            try:
                event_successors = self.process_event(event)
            except ValidationException as e:
                self.log_error(f"Validation failed with exception: {e}")
                self.stop(final_state=EnvironmentState.FAILED)
                return
            for suc in event_successors:
                if suc.event_time is None:
                    suc.event_time = event.event_time + suc.event_relative_time
                self.event_queue.put(suc)
```

**数据流全景**：EventQueue（就绪事件） → `process_event`（执行动作） → CompletedEvent（写入 EventLog，带完整参数快照） → NotificationSystem（把变化转成给 Agent 的消息） → App 状态变更 → 下一轮 tick。

### 3.3 机制 vs 策略：一个装饰器扛下所有语义

这是 ARE 最漂亮的工程决策，也最符合 Harness "机制与策略分离"的原则。

App 的每个方法要被 Agent 当工具调用，但它同时需要携带三样策略信息：

1. 我是一个**工具**（该暴露给 Agent）；
2. 我是**读**还是**写**（决定判分时是否纳入 Oracle 匹配）；
3. 我产生的事件类型是 **AGENT / ENV / USER**（决定事件归谁）。

ARE 把它压成一行装饰器：

```python
# are/simulation/types.py
@classmethod
def event_registered(
    cls,
    operation_type: OperationType = OperationType.READ,
    event_type: EventType = EventType.AGENT,
):
    def with_event(func: Callable) -> Callable:
        func.__event_registered__ = True
        func.__operation_type__ = operation_type

        @wraps(func)
        def wrapper(self, *args, **kwargs) -> Any:
            if not cls.is_active():
                return func(self, *args, **kwargs)
            action_id = f"{self.name}.{func.__name__}-{uuid.uuid4()}"
            bound_arguments = inspect.signature(func).bind(self, *args, **kwargs)
            bound_arguments.apply_defaults()
            action = Action(app=self, function=func,
                            args=bound_arguments.arguments,
                            operation_type=operation_type)
            if cls.is_capture_mode():
                # 影子执行：只造事件，不真的执行
                return Event(event_id=f"{EventType.ENV.value}-{action_id}",
                              event_type=EventType.ENV, action=action)
            event_metadata = EventMetadata()
            event_time = self.time_manager.time()
            try:
                result = func(self, *args, **kwargs)
                # ... 写入 EventLog
```

实际用起来长这样：

```python
# are/simulation/apps/email_client.py
@app_tool()
@event_registered(operation_type=OperationType.WRITE, event_type=EventType.ENV)
def send_email(self, email: Email) -> str:
    """Send an email to the given recipients. ..."""
```

**机制（必须统一的那部分）**在 `event_registered` 里：签名绑定、参数快照、事件构造、EventLog 写入、失败捕获。**策略（每个 App 自己决定的那部分）**在装饰器参数和 docstring 里：读写语义、事件归属、给 LLM 看的工具描述。

拆开看，`build_tool()` 只负责把一个 Python 方法"翻译"成工具描述：

```python
# are/simulation/tool_utils.py（节选）
def build_tool(app, func, failure_probability: float | None = None) -> AppTool:
    sig = inspect.signature(func)
    parsed_docstring = docstring_parser.parse(func.__doc__)
    arg_descriptions = {p.arg_name: p.description for p in parsed_docstring.params}
    type_hints = get_type_hints(func)
    example_from_doc = get_example_from_docstring(func)   # 从 docstring 里抠出示例

    write_operation = None
    if hasattr(func, "__operation_type__"):
        write_operation = func.__operation_type__ == OperationType.WRITE

    details = AppTool(
        class_name=cls.__name__,
        app_name=app.name,
        name=f"{app.name}__{func_name}",     # 工具名带 app 前缀，避免撞名
        function_description=function_description,
        args=args_details,                   # 含类型、描述、默认值、示例值
        class_instance=app,
        function=func,
        write_operation=write_operation,
        failure_probability=failure_probability,   # 可以给工具加随机失败率
    )
    return details
```

有两个细节值得单独拎出来：

**其一：没写 docstring 就注册不了工具。** 代码里有一行硬失败：

```python
if parsed_docstring.long_description is None and parsed_docstring.short_description is None:
    raise Exception(f"Cannot register tool {func_name} without documenting it !")
```

工具描述不是"锦上添花的注释"，是**协议的一部分**——它直接决定 LLM 会不会调错工具。ARE 用一条异常把这件事从"靠自觉"变成"靠机制"。

**其二：`failure_probability`。** 工具可以被声明为"有一定概率失败"，用来模拟真实世界的偶发错误（网络抖动、接口超时）。这在静态基准里是没有对应物的：静态基准的 API 总是一路绿灯，而真实世界的工具调用本来就会失败。

### 3.4 Less is More 检查

哪些组件是"模型自己能学会的"，哪些是"外部物理世界必需的"？

| 组件 | 判定 | 理由 |
|---|---|---|
| App 的具体实现（发邮件、算车费） | **外部必需** | 物理世界不能靠模型脑补 |
| 事件队列 / 时间管理 | **外部必需** | 世界的因果与时序无法被模型自洽生成 |
| `@event_registered` 装饰器 | **外部必需** | 副作用追踪与判分依据，只能靠拦截 |
| 工具描述（docstring → schema） | **外部必需** | 工具契约是环境与 Agent 之间的接口 |
| Oracle 事件图 | **外部必需** | "正确答案"必须来自人，不能来自模型 |
| 默认 Agent（`base_agent.py`，ReAct 循环） | **模型能学会** | 但为了跑通基准仍需一个默认实现 |
| GUI（Playground / Scenario DAG 可视化） | **可选** | 调研体验好，非核心 |

值得注意的是 `capture_mode`（影子执行）这个模式：开启后，调用 App 方法**不会真的执行**，只返回一个构造好的 `Event`。这是"用环境本身生成 Oracle 事件"的机制——人写好标准动作路径，让环境以影子模式跑一遍，事件图就自动生成了。**机制与策略的又一次分离**：影子执行是机制，"哪些动作算正确"是策略。

---

## 四、核心机制原理（含可运行代码）

### 机制一：事件 DAG 驱动世界

ARE 的场景是用事件依赖图描述的，而不是用一串顺序步骤。这是"世界会演化"得以表达的关键。

三种排期语义：

| 写法 | 语义 |
|---|---|
| `.depends_on(None, delay_seconds=2)` | 相对起始时间延迟 |
| `.delayed(5)` | 同上，语法糖 |
| `.at_absolute_time(t)` | 绝对时刻触发 |
| `.depends_on(cond, delay_seconds=1)` | 依赖条件成立后才触发 |
| `.oracle()` | 标记为 Oracle 事件（不进 Agent 工具列表，只作判分基准） |

一份可运行的场景定义（结构取自 `are/simulation/scenarios/scenario_events_tutorial/scenario.py`，已做精简）：

```python
from are.simulation.apps.agent_user_interface import AgentUserInterface
from are.simulation.apps.email_client import Email, EmailClientApp, EmailFolderName
from are.simulation.scenarios.scenario import Scenario, ScenarioValidationResult
from are.simulation.scenarios.utils.registry import register_scenario
from are.simulation.types import AbstractEnvironment, ConditionCheckEvent, Event


@register_scenario("scenario_events_tutorial")
class ScenarioEventsTutorial(Scenario):
    start_time: float | None = 0
    duration: float | None = 30

    def init_and_populate_apps(self, *args, **kwargs) -> None:
        self.email_app = EmailClientApp()
        self.aui_app = AgentUserInterface()
        self.apps = [self.email_app, self.aui_app]

    def build_events_flow(self) -> None:
        # ① 定时事件：2 秒后到达一封邮件
        scheduled_email_1 = Event.from_function(
            self.email_app.add_email,
            email=Email(
                sender="tutorial@example.com",
                recipients=[self.email_app.user_email],
                subject="Welcome to Events Tutorial",
                content="This email demonstrates a scheduled event.",
            ),
        ).depends_on(None, delay_seconds=2)

        # ② 定时事件：5 秒后到达第二封（delayed 语法糖）
        scheduled_email_2 = Event.from_function(
            self.email_app.add_email,
            email=Email(
                sender="tutorial@example.com",
                recipients=[self.email_app.user_email],
                subject="Second Scheduled Email",
                content="Arriving 5 seconds after start.",
            ),
        ).delayed(5)

        # ③ 条件事件：收件箱里够 2 封邮件时才触发
        def enough_emails_condition(env: AbstractEnvironment) -> bool:
            email_app = env.get_app("EmailClientApp")
            return len(email_app.folders[EmailFolderName.INBOX].emails) >= 2

        condition_check = ConditionCheckEvent.from_condition(enough_emails_condition)

        conditional_email = Event.from_function(
            self.email_app.add_email,
            email=Email(
                sender="system@example.com",
                recipients=[self.email_app.user_email],
                subject="Conditional Event Triggered!",
                content="Sent because the condition (2+ emails) was met!",
            ),
        ).depends_on(condition_check, delay_seconds=1)

        # ④ 用户开口：把世界的人类侧接进来
        user_request = Event.from_function(
            self.aui_app.send_message_to_agent,
            content="Please count how many emails I have received and tell me about them.",
        ).depends_on(conditional_email, delay_seconds=2)

        # ⑤ Oracle 事件：标准答案轨迹的一部分
        agent_response = (
            Event.from_function(
                self.aui_app.send_message_to_user,
                content="You have received 4 emails.",
            )
            .oracle()
            .depends_on(user_request, delay_seconds=2)
        )

        self.events = [
            scheduled_email_1, scheduled_email_2, condition_check,
            conditional_email, user_request, agent_response,
        ]

    def validate(self, env: AbstractEnvironment) -> ScenarioValidationResult:
        try:
            email_app = env.get_app("EmailClientApp")
            aui_app = env.get_app("AgentUserInterface")
            received = [e.subject for e in email_app.folders[EmailFolderName.INBOX].emails]
            emails_ok = all(s in received for s in [
                "Welcome to Events Tutorial",
                "Second Scheduled Email",
                "Conditional Event Triggered!",
            ])
            agent_responded = len(aui_app.get_all_messages_from_agent()) > 0
            return ScenarioValidationResult(success=emails_ok and agent_responded)
        except Exception as e:
            return ScenarioValidationResult(success=False, exception=e)
```

```mermaid
graph LR
    subgraph W["🌍 仿真世界"]
        E1["📧 邮件事件<br/>t=2s 定时"]
        E2["📧 邮件事件<br/>t=5s 定时"]
        E3["🔍 条件检查<br/>收件 ≥ 2 封"]
        E4["📨 条件邮件<br/>依赖 E3"]
        E5["💬 用户请求<br/>依赖 E4"]
    end

    A["🤖 Agent<br/>ReAct 循环"]
    O["📜 Oracle 事件<br/>标准答案轨迹"]
    J["⚖️ Judge<br/>逐轮匹配"]

    E1 --> A
    E2 --> E3
    E3 --> E4
    E4 --> E5
    E5 --> A
    A -- "写操作事件流" --> J
    O -- "Oracle 事件图" --> J
    J --> R["✅ 通过 / ❌ 失败<br/>+ 具体缺失事件"]

    style E1 fill:#FFDAB9,stroke:#FFA07A,stroke-width:2px,color:#333
    style E2 fill:#FFDAB9,stroke:#FFA07A,stroke-width:2px,color:#333
    style E3 fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style E4 fill:#FFDAB9,stroke:#FFA07A,stroke-width:2px,color:#333
    style E5 fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style A fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style O fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style J fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style R fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
```

跑起来（官方 README 给的入口）：

```bash
# 跑单个场景
are-run -s scenario_events_tutorial -a default

# 跑基准（Gaia2 validation split）
are-benchmark run --hf meta-agents-research-environments/gaia2 --hf-split validation \
  --model meta-llama/Llama-3.3-70B-Instruct --model_provider novita --agent default
```

这段代码的三个要点：

1. **条件事件让世界能"反作用于"Agent 的行为**——Agent 收满 2 封邮件，世界才继续往下走。这不是断言，这是**因果**。
2. **`.oracle()` 标记的事件不进 Agent 的工具列表**，它们是判分基准的一部分，和 Agent 实际发出的事件在同一张图上被比对。
3. **`validate()` 返回的是可序列化的结果对象**（success + exception），不是抛异常——判分流水线需要能把它落盘成 JSONL。

### 机制二：世界即工具集（双向 MCP 桥接）

这是本篇最值得抄的设计。

**方向 A：ARE → MCP。** 把任意一个仿真 App 包成一个标准 MCP Server：

```bash
# 把日历 App 暴露成一个 MCP Server（stdio 或 sse 两种传输）
python are_simulation_mcp_server.py \
  --app are.simulation.apps.calendar.CalendarApp \
  --name "Calendar MCP Server" --transport stdio
```

暴露出去的资源包括 `app://info`、`app://tools`、`app://{app_name}/state`、`app://{app_name}/info`，客户端行为如下：

```python
import asyncio
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client


async def main():
    server_params = StdioServerParameters(
        command="python",
        args=["are_simulation_mcp_server.py", "--app",
              "are.simulation.apps.calendar.CalendarApp"],
        env=None,
    )
    read_stream, write_stream = await stdio_client(server_params)
    session = ClientSession(read_stream, write_stream)
    await session.initialize()

    tools = await session.list_tools()
    for tool in tools:
        print(f"- {tool.name}: {tool.description}")

    result = await session.call_tool(
        "add_calendar_event",
        arguments={"title": "Team Meeting",
                   "start_datetime": "2023-06-15 10:00:00",
                   "end_datetime": "2023-06-15 11:00:00"},
    )
    print(f"Result: {result}")
    await session.close()


if __name__ == "__main__":
    asyncio.run(main())
```

**方向 B：MCP → ARE。** `MCPApp` 让仿真环境反过来去连真实的 MCP Server（stdio / SSE 都支持），把外部工具拉进世界里：

```json
// are/simulation/scenarios/scenario_hf_demo_mcp/example_mcp_apps.json
{
  "mcpServers": {
    "MathTools":  { "command": "python", "args": ["are/simulation/scenarios/scenario_mcp_demo/math_server.py"] },
    "TextTools":  { "command": "python", "args": ["are/simulation/scenarios/scenario_mcp_demo/text_server.py"] },
    "TodoApp":    { "command": "python", "args": ["are/simulation/scenarios/scenario_mcp_demo/todo_server.py"] },
    "TodoReadOnly": {
      "command": "python",
      "args": ["are/simulation/scenarios/scenario_mcp_demo/todo_server.py"],
      "env": { "ONLY_READ_ONLY": "true" }
    },
    "api-server-example": {
      "type": "sse",
      "url": "${API_BASE_URL:-https://api.example.com}/mcp",
      "headers": { "Authorization": "Bearer ${API_KEY}", "Content-Type": "application/json" }
    }
  }
}
```

注意 `"${API_BASE_URL:-...}"` 这种**环境变量插值语法**——配置文件里不写死密钥，也不写死地址。

**为什么这件事重要？** 因为它把"接入一个评测环境"的成本从"写适配层"降到了"配一个 MCP Server"。任何支持 MCP 的 Agent（Claude Code、Codex、以及 `gaia2-cli` 自带的 OpenClaw / Hermes / mini-swe-agent 镜像）**零代码**就能被丢进仿真世界里跑。这是本篇最有工程价值的一条结论。

### 机制三：Oracle 事件图判分

判分链是 `gaia2-cli/core/gaia2_core/judge/`。它分两层：

**第一层：确定性 checker（纯函数，可单测）**。`checkers.py` 里是一族语义校验器：

| Checker | 语义 |
|---|---|
| `eq_checker` | 严格相等 |
| `eq_str_strip` | 去空白后相等 |
| `unordered_list_checker` | 无序列表集合相等 |
| `path_checker` / `unordered_path_list_checker` | 文件路径（含容差） |
| `datetime_checker` | 时间归一化后比较 |
| `phone_number_checker` | 电话号码归一化 |
| `contain_any_checker` / `contain_all_checker` | 包含关系 |
| `placeholder_checker` | 占位符替换后相等 |
| `soft_compare` / `mild_compare` | 升级到 LLM 判官 |

**第二层：LLM 判官**。当确定性 checker 判不了（答案是一段自然语言），`build_llm_checkers()` 才会把这一项升级给 LLM 判官。这是个很克制的设计：**能用规则判的绝不烧 token**。

主流程 `judge_turn()` 的关键决策有三处：

```python
def judge_turn(self, turn_idx, agent_events) -> JudgmentResult:
    # ① 只判写操作：读是探索性的，不属于 oracle 契约
    agent_events = [
        ev for ev in agent_events
        if ev.action is not None
        and ev.action.operation_type == "write"
        and ev.event_type not in ("ENV", "USER")
    ]

    if turn_idx >= len(self.turn_to_oracle_events):
        logger.warning("Turn %d beyond oracle data (%d turns), auto-pass", ...)
        return JudgmentResult(success=True)          # ② 超出 oracle 覆盖范围 → 自动放行

    oracle_events = self.turn_to_oracle_events[turn_idx]
    oracle_graph = self.turn_to_oracle_graph[turn_idx]

    # ③ 预检查：工具调用次数等廉价约束先过一遍
    prelim = self._preliminary_checks(agent_events, oracle_events)
    if prelim is not True:
        return JudgmentResult(success=False, failure_reason=str(prelim))

    for oracle_event in oracle_events:                  # 拓扑序逐条匹配
        oracle_event = self._resolve_oracle_placeholders(oracle_event)
        matched, reason, judge_output = self._match_oracle_event(
            oracle_event, oracle_graph, agent_events, base_idx, turn_idx)
        ...
```

三点设计意图：

**① 只判写操作。** Agent 多查了两遍邮件、多读了一次日历——这些探索性行为不该让它挂科。所以过滤条件是 `operation_type == "write"`。这正是 §3.3 那个装饰器参数存在的意义：**读写语义在环境侧标注一次，判分侧直接复用**，零额外配置。

**② 逐轮匹配（turn-based），而不是整条轨迹一次性比对。** Oracle 事件按"轮"分组，每轮内再拓扑排序匹配。这样能精确定位"Agent 在第几步做错了"，而不是只给一个 pass/fail。

**③ `inconclusive` 三态。** 代码里区分了三种结果：

```python
# 一个 oracle 事件确实找不到匹配 → 明确失败（definite_failure）
# 一个 oracle 事件只是因为判官 LLM 调用失败而没匹配上 → 不确定（inconclusive）
mapping = dict(self._agent_id_to_oracle_id)
if first_failure is not None:
    result = JudgmentResult(
        success=False,
        failure_reason=first_failure,
        agent_event_id_to_oracle_id=mapping,
        inconclusive=not definite_failure,   # 判官挂了 ≠ Agent 错了
    )
```

**判官自己挂掉时，不能算 Agent 错。** 这是评测系统里最容易被忽略、却最影响公信力的一条。ARE 明确把"判官不可用"和"Agent 答错"分开编码。

整条判分链可以画成一条单向流水线：

```mermaid
graph TB
    L["📥 Agent 事件流<br/>来自 EventLog"]
    F1["🔎 过滤器<br/>只留 write + AGENT"]
    P["🔢 预检查<br/>工具调用次数等廉价约束"]
    M["🎯 逐轮 Oracle 匹配<br/>拓扑序 + 确定性 checker"]
    M2["🧠 LLM 判官兜底<br/>规则判不了时才调用"]
    D["🧭 跨轮 id 重映射<br/>agent_id → oracle_id"]
    S1["✅ 通过"]
    S2["❌ 失败<br/>定位到具体事件"]
    S3["❓ 不确定<br/>判官不可用，非 Agent 的锅"]

    L --> F1 --> P --> M --> M2 --> D
    D --> S1
    D --> S2
    D --> S3

    style L fill:#C7CEEA,stroke:#9FA8DA,stroke-width:2px,color:#333
    style F1 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style P fill:#FFF9C4,stroke:#F9A825,stroke-width:2px,color:#333
    style M fill:#FFDAB9,stroke:#FFA07A,stroke-width:2px,color:#333
    style M2 fill:#E8D5F5,stroke:#CE93D8,stroke-width:2px,color:#333
    style D fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style S1 fill:#B5EAD7,stroke:#80CBC4,stroke-width:2px,color:#333
    style S2 fill:#FFB3C6,stroke:#F06292,stroke-width:2px,color:#333
    style S3 fill:#F5F5F5,stroke:#BDBDBD,stroke-width:2px,color:#333
```

**跨轮占位符重映射**也是这套机制能跑通的关键：如果 Oracle 要求"回复 Agent 刚才发的那封邮件（id=xxx）"，而 Agent 用的是自己的 id，判分器需要把 Agent 事件的 id 映射回 Oracle 的 id 空间：

```python
mapping = dict(self._agent_id_to_oracle_id)   # agent_event_id → oracle_event_id
```

而且代码注释里写明了一个刻意的取舍：**匹配失败时不要短路，要继续把剩余 Oracle 事件都匹配一遍**，因为后面的占位符替换依赖前面建立的 id 映射：

```python
# Don't short-circuit on first failure — match all events so the
# partial ID mapping covers as many placeholders as possible.
```

### 机制四：容器隔离与顺序链式跑分

`gaia2-cli/runner` 是评测流水线侧。核心是"每个场景一个容器"：

```python
# gaia2-cli/runner/gaia2_runner/launcher.py（节选）
verb = ["create"] if seed_dirs else ["run", "-d"]
cmd = [*self._rt, *verb, f"--name={container_name}"]
if publish_adapter_port:
    cmd.extend(["-p", f"127.0.0.1:{adapter_port}:{adapter_port}"])
else:
    cmd.append(f"--network={network}")
cmd.extend([
    # 规避某些内核上 crun seccomp 缓存权限报错（linkat EPERM）
    "--security-opt", "seccomp=unconfined",
    "-v", f"{scenario_json_path}:/var/gaia2/custom_scenario.json:ro",
    "--entrypoint", "bash",
])
```

几个细节：场景 JSON **只读挂载**进容器；端口动态分配避免并发冲突；`--network=host` 与端口发布二选一；API key 通过环境变量注入，**不落进文件**。

容器镜像 profile 由镜像名反查（`detect_profile()`），区分 OpenClaw / Hermes / mini-swe-agent / oracle 四种运行时各自期望的环境变量名。这个设计很务实：**Harness 层的"接谁"是策略，"怎么接"是机制**。

配置全在 TOML 里，判分、目标、Agent 三段式：

```toml
# gaia2-cli/runner/examples/quickstart_openclaw.toml
[target]
dataset = "meta-agents-research-environments/gaia2-cli"
splits = ["search"]

[agent]
image = "localhost/gaia2-oc:latest"
provider = "anthropic"
model = "claude-sonnet-4-6"
api_key_env = "ANTHROPIC_API_KEY"
thinking = "high"

[judge]
provider = "anthropic"
model = "claude-sonnet-4-6"
api_key_env = "ANTHROPIC_API_KEY"

[run]
timeout = 900
health_timeout = 180
concurrency = 10
pass_at = 1
output_dir = "/tmp/gaia2_openclaw_quickstart"
```

**注意 `[judge]` 和 `[agent]` 是分开的两段**——可以让 Agent 用便宜模型、判官用强模型，反之亦然。这是评测流水线该有的灵活度。

还有一个很聪明的模式：**顺序链式跑分（Sequential Gaia2）**。每个 universe 的场景串成一条链，**每个场景仍然跑在全新容器里，但 Agent 的记忆、对话和 App 状态从上一个场景继承**：

> Every scenario still runs in a fresh container, but it starts from the agent's memory, conversation and app state left by the previous scenario of its chain.

这正好命中了"适应力（adaptability）"这个真实能力维度——**Agent 能否在长链中保持一致的世界模型**。官方为 search split（160 场景）和 execution split（95 场景）各提供了一套链序文件。

---

## 五、设计哲学分析

### 5.1 Bitter Lesson：哪些代码注定会被淘汰

按 Sutton 的判断标准（"利用算力的通用方法终将胜出"），ARE 里**属于"聪明但终将被淘汰"的代码**其实不少：

| 代码 | 是否会被淘汰 | 分析 |
|---|---|---|
| `checkers.py` 里几十个手写 checker | **部分会** | 语义规则会随任务演化不断新增，但"能用规则判就别烧 token"这个原则不会变 |
| `datetime_checker` / `phone_number_checker` 的归一化规则 | **会** | 这类格式归一化迟早被更通用的规范化模型吃掉 |
| Universe 的 6 级生成流水线 | **会** | 依赖 Llama-3.1-70B 的多脚本编排，是 2025 年的工程债；换模型、换模板时会重写 |
| 容器 profile 表（`detect_profile`） | **会** | 每来一个新 Harness 就要加一条 |
| **事件模型 + 事件日志** | **不会** | 与模型无关，是世界的物理事实 |
| **MCP 桥接** | **不会** | MCP 是被广泛接受的接口标准 |
| **Oracle 事件图 + 逐轮匹配** | **不会** | 判分的可解释性需求长期存在，与模型无关 |
| **`@event_registered` 拦截** | **不会** | 副作用追踪必须发生在环境侧，模型再强也做不到 |

ARE 的架构自觉体现在：**它把大量"聪明代码"隔离在策略层（apps / checkers / pipeline），而机制层（事件、拦截、MCP、匹配）全是笨的、模型无关的。** 这就是 Bitter Lesson 在工程上的正确用法——不是消灭规则代码，而是**不让规则代码污染机制层**。

### 5.2 机制与策略分离的完成度

| 关注点 | 机制（统一） | 策略（可插拔） |
|---|---|---|
| 工具契约 | `build_tool` / `AppTool` / docstring 解析 | 每个 App 自己写什么 |
| 读写语义 | `event_registered(operation_type=...)` | 每个方法自己声明 |
| 事件归属 | `event_type` 参数 | AGENT / ENV / USER 三选一 |
| 事件排期 | `depends_on` / `delayed` / `at_absolute_time` | 每个场景自己编排 |
| 判分 | checker 族 + `judge_turn` 流程 | checker 选哪个、判官 prompt 哪个版本 |
| 接入 | MCP Server / MCPApp | 配 JSON 或 TOML |
| 失败注入 | `failure_probability` 字段 | 每个工具自己声明概率 |

**每一行都是"机制固定、策略可变"。** 这在我读过的 Harness 项目里属于第一梯队。

### 5.3 模型无关性

ARE 不绑定任何模型：Agent 侧走 LiteLLM（Llama / OpenAI / Gemini / 本地 vLLM / OpenAI-compatible 端点全支持），判分侧同样走 LiteLLM。官方 README 里连本地部署都给了例子：

```bash
are-benchmark run --hf meta-agents-research-environments/gaia2 --hf-split validation \
  --model your-local-model --provider local --endpoint "http://localhost:8000/v1" --agent default
```

这意味着**评测基础设施和被测模型是解耦的**：换模型不用改环境，加环境不用改评测脚本。

### 5.4 面向进化

三个具体的"面向进化"设计：

1. **EventLog 是 append-only 的完整轨迹**，`get_state()` / `events_converter` / `trace_viewer.py`（79KB + 214KB 两份）构成可回放、可视化的证据链。跑过的每个场景都能回看 Agent 每一步在干什么。
2. **Omnilingual-Gaia2**：把 800 场景翻译成 10 种语言，翻译流水线在 `gaia2-cli/mt/`。这里有个细节很实用——README 明确警告：**不换判官 prompt 版本，非英语的正确答案经常被判成错**。
3. **`prompt_version` 机制**：`[judge].prompt_version = "omnilingual-gaia2"` 一行切换判官语义，说明判分策略被当成可演进的版本化资产，而不是写死在代码里。

---

## 六、优缺点对比

### 6.1 左侧：架构简洁性 / 扩展性 / 易用性

| 维度 | 表现 | 说明 |
|---|---|---|
| **架构简洁性** | ✅ 优秀 | 一条宪法（一切皆事件）贯穿到底；五层切分边界清晰；`gaia2-cli` 与 `are` 解耦 |
| **扩展性** | ✅ 优秀 | 加 App = 写一个类 + 加装饰器；加场景 = 写一个 Scenario 类；接外部世界 = 配一个 MCP Server JSON |
| **易用性** | ✅ 良好 | `uvx --from meta-agents-research-environments are-run -s <scenario> -a default` 一行跑起来；GUI 可交互探索 |
| **模型无关性** | ✅ 优秀 | LiteLLM + 容器 profile，换模型零成本 |

### 6.2 右侧：性能 / 复杂度 / 维护性

| 维度 | 表现 | 说明 |
|---|---|---|
| **性能** | ⚠️ 一般 | 事件循环默认 1 秒真实时间 = 1 个 tick，800 场景 × 长 trace 需要长时间机器；`queue_based_loop` 只在 oracle 模式可用，带 Agent 的跑分无法跳时间 |
| **复杂度** | ⚠️ 偏高 | `types.py` 57KB、`environment.py` 45KB、`trace_viewer.py` 214KB、`checkers.py` 29KB、`prompts.py` 71KB——理解成本不低 |
| **维护性** | ⚠️ 中等 | Universe 生成流水线依赖特定模型与脚本；容器 profile 每接一个新 Harness 都要改表；十余个 App 的语义需逐个理解 |
| **依赖体量** | ⚠️ 较重 | 完整安装含 GUI、容器、MCP SDK、LiteLLM、图像依赖 |
| **可解释性** | ✅ 优秀 | Oracle 事件图 + 逐轮匹配 + `inconclusive` 三态，失败原因可定位到具体事件 |
| **隔离强度** | ⚠️ 中等 | 默认 `--network=host`，容器内 Agent 能直连宿主机网络；`seccomp=unconfined` 出于兼容而非安全收紧 |

**一句话总结**：ARE 把"深度"换"轻量"——它的内核很重（这是它的价值所在），但接入很轻（MCP 一行配置），代价是理解成本和机器成本都不低。

---

## 七、横向对比：四种"评测环境"的抽象差异

这一节不比功能，只比**抽象方式**。

### 7.1 vs Harbor / E2B / OpenSandbox：沙箱 vs 世界

| 维度 | Harbor / E2B / OpenSandbox | ARE |
|---|---|---|
| 抽象对象 | 一次**执行**（代码片段） | 一个**世界**（应用集合 + 时间线） |
| 状态 | 一次性文件系统快照 | 持续演化、跨场景可继承（Sequential 模式） |
| 世界内容 | 由被测代码自己生成 | 预先合成的自洽 universe（人设 / 联系人 / 时间线） |
| 判分 | 单元测试 / 断言 | Oracle 事件图逐轮匹配 + LLM 判官兜底 |
| 接入 | 私有 SDK / 容器 API | **MCP** |

**为什么这样做**：Harbor 那一类回答"Agent 的代码会不会搞坏环境"，ARE 回答"Agent 在一个有别人、有日程、有订单的世界里做决策对不对"。前者是**纵向的资源隔离问题**，后者是**横向的决策正确性问题**。两者正交，但后者长期被忽略。

### 7.2 vs Claw-Eval / Comet：rubric 打分 vs 事件图匹配

| 维度 | Comet（rubric 哈希版本化）/ Claw-Eval | ARE |
|---|---|---|
| 判分对象 | 最终产出（文本 / 轨迹的抽象特征） | **中间动作序列**（带副作用的具体调用） |
| 判分方式 | LLM 按 rubric 逐项打分 | 规则 checker →（必要时）LLM 判官 |
| 失败定位 | "这条 rubric 没满足" | "第 2 轮少了 `send_email` 这一步" |
| 误判来源 | 判官理解偏差、rubric 描述模糊 | 语义等价性（→ 需要 LLM 兜底） |

**为什么这样做**：rubric 的致命问题是**它只看得见结果，看不见过程**。一个 Agent 走了一条完全不同的路但结果对了，rubric 可能判它错（假阴性）；更糟的是走了一条错路但碰巧结果对了，rubric 判它对（假阳性）。事件图匹配把"过程"纳入契约，代价是必须为每个场景手工定义 Oracle 轨迹——这是一笔**用标注成本换评测可信度**的交易。ARE 用 `.oracle()` + `capture_mode`（影子执行自动生成事件）来降低这笔标注成本。

### 7.3 vs τ-bench / 静态基准：一次性快照 vs 演化世界

τ-bench 这类基准已经比老基准强很多（多轮对话 + 数据库状态变化 + pass^k），但它的"世界"是**固定脚本**：用户说什么由预写脚本决定。世界不会在 Agent 之外自己往前跑。

ARE 的 `adaptability`、`time` 这些 split 测的是另一件事：**环境在 Agent 思考期间自己变了**。这是"业务系统里等了两小时，期间用户又发了三封邮件"的真实形态。评测的 `search` split（160 场景链）甚至把这种演化拉长到整条链。

### 7.4 vs 真实 MCP Server 生态：一次性世界 vs 可组合世界

一个容易被忽略的对比：ARE 自己也能连真实 MCP Server（方向 B）。所以"用真 MCP server 测 Agent"根本不需要 ARE。

**ARE 的增量在于那层"会演化的合成世界"**——真实 server 的状态是别人维护的，你没法在里头注入"第 5 秒来一封新邮件"这种扰动。所以二者不是替代关系：**真实 MCP Server 测"接得对不对"，ARE 测"在变化中决策对不对"。**

---

## 八、从零搭建启示

如果我要复刻一个自己的"仿真世界评测层"，MVP 是什么？

### 8.1 最小可行实现（约 150 行）

不需要 15 个 App，不需要 universe 生成流水线。**只需要三个原语：事件、拦截、事件图判分。**

```python
"""
tiny_are.py —— 最小可行的"仿真世界 + 事件图判分" Harness
设计要点全部来自 facebookresearch/meta-agents-research-environments
"""
from dataclasses import dataclass, field
from enum import Enum
import functools, time, uuid


class OpType(Enum):
    READ = "read"
    WRITE = "write"


@dataclass
class CompletedEvent:
    app: str
    func: str
    args: dict
    op: OpType
    event_id: str = field(default_factory=lambda: str(uuid.uuid4()))
    event_time: float = 0.0


class World:
    """世界：状态 + 事件日志 + 一个可判定的事件图契约。"""

    def __init__(self, clock: float = 0.0):
        self.clock = clock
        self.log: list[CompletedEvent] = []
        self.state: dict = {}

    def tool(self, op: OpType = OpType.READ):
        """装饰器工厂：把一个方法变成可被审计的工具调用。"""
        return _tool(op)


# 模块级装饰器：一个装饰器同时完成「审计 + 读写语义标注」
def _tool(op: OpType = OpType.READ):
    def deco(fn):
        @functools.wraps(fn)
        def wrapper(self_, *args, **kwargs):
            ev = CompletedEvent(app=type(self_).__name__, func=fn.__name__,
                                args=dict(kwargs), op=op)
            ev.event_time = self_.world.clock
            self_.world.log.append(ev)            # 先记账
            result = fn(self_, *args, **kwargs)  # 再执行
            return result
        return wrapper
    return deco


tool = _tool


class MailApp:
    """App：世界里的一个应用。每个工具方法自带读写语义标注。"""

    def __init__(self, world: World):
        self.world = world

    @tool(OpType.WRITE)          # ← 一个装饰器同时完成：审计 + 读写语义标注
    def send(self, to: str, subject: str):
        """Send an email to the given recipient."""
        self.world.state.setdefault("sent", []).append((to, subject))
        return f"sent:{subject}"


class Judge:
    """Oracle 事件图判分：只判写操作，逐轮匹配。"""

    def __init__(self, oracle: list[list[dict]]):
        self.oracle = oracle          # [[{func, args_subset}], ...] 每轮一个列表

    def judge(self, world: World) -> tuple[bool, str]:
        writes = [e for e in world.log if e.op is OpType.WRITE]
        for turn, expected in enumerate(self.oracle):
            got = writes[turn: turn + len(expected)]
            for exp in expected:
                if not any(g.func == exp["func"] for g in got):
                    return False, f"turn {turn}: missing {exp['func']}"
        return True, "ok"
```

实际写的时候，`@world.tool(...)` 应该像 ARE 那样同时挂在 `event_registered` 上——把"审计 + 语义标注"合成一个装饰器：

```python
class MailApp:
    def __init__(self, world): self.world = world

    @tool(OpType.WRITE)          # ← 一个装饰器同时完成：审计 + 读写语义标注
    def send(self, to: str, subject: str):
        """Send an email to the given recipient."""
        self.world.state.setdefault("sent", []).append((to, subject))
```

### 8.2 哪些必须，哪些可以先省

| 组件 | 必须？ | 理由 |
|---|---|---|
| 事件日志（append-only） | ✅ 必须 | 没有它就没有判分依据 |
| 写/读语义标注 | ✅ 必须 | 判分时才能只卡副作用 |
| 判官不可用的三态处理 | ✅ 必须 | 否则基础设施抖动会被记成 Agent 错 |
| 时间/事件排期（哪怕只有 tick） | ✅ 必须 | "世界会变"是这一层的全部价值 |
| **MCP 桥接** | ⚠️ **强烈建议** | 它是"接入成本"的关键；但 MVP 阶段可以直接用 Python SDK |
| Universe 合成数据流水线 | ❌ 可省 | 用手写 fixture 起步，等场景数量上来了再合成 |
| 容器隔离 | ❌ 可省 | 评测自己的环境时，先本地进程跑 |
| GUI / Trace 可视化 | ❌ 可省 | 调试期用 JSONL 就够 |
| LLM 判官 | ⚠️ 视情况 | 答案能用规则判就先用规则；实在判不了再上 |

### 8.3 踩坑预警（真实集成会遇到的）

1. **别把"读"也写进判分契约。** Agent 探索性地多查两次是正常行为，判分只看写。我见过太多自建评测因为这个把好 Agent 判死。
2. **判官 LLM 挂掉时，必须返回"不确定"而不是"失败"。** 否则你的评测分数里混着基础设施噪声，而且**没法区分"模型变强了"和"判官变差了"**。
3. **匹配失败不要短路。** ARE 的注释写得很清楚：后面的占位符替换依赖前面建立的 id 映射，早停会让占位符解析失效。
4. **世界的数据必须自洽。** Universe 流水线的"信息传播"步骤（人设 → 联系人 → 各 App 数据）不能省，否则 Agent 会发现邮件里的人和通讯录对不上，然后正确地"认为世界有 bug"——它会做对事，只是世界是假的。
5. **并发跑分时端口和容器名会撞。** ARE 的做法是动态分配端口 + `create`/`run` 分离 + 只读挂载场景文件，自己写的时候别忘了。
6. **API key 别落进配置文件。** ARE 用 `api_key_env` 引用环境变量名，配置文件里只有 `ANTHROPIC_API_KEY` 这个**字符串**，不是值。

---

## 九、总结：把"世界"当成 Harness 的一等公民

回到引子那个问题：为什么 Agent 过了 SWE-bench 却死在生产？

ARE 提供的答案可以概括成一句话：**因为生产是一个会演化的仿真世界，而静态基准不是。**

这个项目给我的三个具体启发：

**一、评测环境的抽象层级决定你能测出什么。** 你把环境抽象成"代码沙箱"，就只能测"会不会搞坏环境"；你把环境抽象成"事件流上的应用集合"，才能测"世界变化时决策对不对"。**抽象方式的差别，比模型能力的差别更决定评测结果。**

**二、"一切皆事件"是环境层最省力的抽象。** 它一次性买来了：确定性执行、完整审计、可回放、可灵活排期、事务语义——以及最重要的，**一套可以当判分依据的天然结构**。事件既是世界的动作，也是答案的形状。

**三、MCP 是"把世界当工具集"的最短路径。** ARE 最有杠杆的一条设计不是它的仿真能力，而是它选择用 MCP 暴露世界。这让"接入一个复杂评测环境"从工程问题变成了配置问题。**如果你的 Harness 还在为每个评测环境写适配层，那是抽象选错了。**

**行动建议**（按投入排序）：

1. **今天就能做**：把现有的评测断言改写成事件图契约——只判写操作，判官失败返回"不确定"。这两条改动通常不到半天，却能把误判率降一大截。
2. **本周能试**：给你最核心的那 2-3 个业务场景做一个"会动"的环境版本——加一条定时事件、一条条件事件，看 Agent 是否会因为中途的新信息而调整策略。
3. **下个月考虑**：如果你要评测的 Agent 已经在用 MCP，把你的内部 API 也包成 MCP Server，然后接进 ARE 那种仿真环境跑一轮"世界会变"的压力测试。

---

### 附：本周参考

- 代码：<https://github.com/facebookresearch/meta-agents-research-environments>
- 论文：*ARE: Scaling Up Agent Environments and Evaluations*（arXiv:2509.17158）
- 基准与排行榜：Gaia2（<https://huggingface.co/spaces/meta-agents-research-environments/leaderboard>）
- 多语言扩展：<https://huggingface.co/datasets/facebook/omnilingual-gaia2>
- 在线试用：<https://huggingface.co/spaces/meta-agents-research-environments/demo>
- 本篇代码均取自仓库 `are/simulation/`、`gaia2-cli/core/gaia2_core/judge/`、`gaia2-cli/runner/gaia2_runner/` 对应文件，已做精简与注释；仓库统计为 2026-12-15 抓取值。
