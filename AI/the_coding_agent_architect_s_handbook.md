# Coding Agent 架构师实战手册：从零搭建可追溯、可复现的自主软件工程体系

> **为什么你之前看到的指南“像说明书而不像教材”？**
> 那些碎片的“速查卡”只告诉你“发什么提示词”，却没有告诉你**底层模型为什么会发疯（Context Rot）、为什么必须用文件系统作为外挂内存、以及如何用确定性的工程机制（Backpressure & Harness）驯服非确定性的大语言模型**。
> 
> 本手册融合了硅谷顶尖 AI 工程师（**Andrej Karpathy** 的 Context Engineering 理论、**Boris Cherny** 的 Claude Code 团队工作流、**Harper Reed** 的 Spec-Driven 演进法、**Geoffrey Huntley** 的 Ralph Wiggum 无状态循环法，以及 **Every.to** 的 Compound Engineering 复利工程理念），带你**用一个真实业务需求贯穿始终**，从空文件夹开始，手把手搭建出具备企业级可追溯性、文档完备度与自动化验收闭环的 Coding Agent 开发流水线。

---

## 目录

1. **第一部分：硅谷大神的底层心智模型（Theory & First Principles）**
   - 1.1 Karpathy 的“CPU 与 RAM”定律：什么是 Context Engineering（上下文工程）？
   - 1.2 为什么单次长对话必然崩溃？理解 Context Rot（上下文腐烂）
   - 1.3 驯服概率模型的唯一武器：Backpressure（工程背压）与 Harness（套索架构）
   - 1.4 硅谷五大流派实战精髓拆解（Boris / Harper / Geoffrey / Compound）
2. **第二部分：贯穿全书的实战案例定义（The Running Case）**
   - 2.1 业务需求设定：**“WebhookRelay”——高可靠企业级 Webhook 异步分发与死信重试网关**
   - 2.2 为什么选这个案例？（并发、状态机、持久化、幂等性、真实集成测试全覆盖）
3. **第三部分：Phase 0 —— 工程基座与“Agent 操作系统”搭建（Environment & Harness）**
   - 3.1 目录结构设计：让文件系统成为 Agent 的确定性状态机
   - 3.2 编写具备“进化能力”的 `AGENTS.md` / `CLAUDE.md`（附完整可复制模板）
   - 3.3 构建机械背压（Mechanical Backpressure）：Hooks 与 `./verify.sh` 分层验证脚本
4. **第四部分：Phase 1 —— 需求精炼与全流程架构文档生成（Spec-Driven Workflow）**
   - 4.1 借鉴 Harper Reed 的“苏格拉底式单问法”消除需求歧义
   - 4.2 产出可追溯的 `docs/01_PRD_SPEC.md`（需求台账与反例矩阵）
   - 4.3 架构冻结与 `docs/02_ARCHITECTURE_DESIGN.md`（状态机、契约卡与时序图）
   - 4.4 生成颗粒度原子化的 `PLAN.md`（任务依赖图与验收条件）
5. **第五部分：Phase 2 —— Agent 编码执行、状态持久化与中断恢复（Execution Loop）**
   - 5.1 模式 A：交互式 Plan-Act-Review 循环（适合核心架构与复杂状态机）
   - 5.2 模式 B：Geoffrey Huntley 的“Ralph Wiggum 无状态外循环”（适合批量模块吞吐）
   - 5.3 模式 C：Boris Cherny 的 `git worktree` 多 Agent 并行开发实战
   - 5.4 中断交接协议：`PROGRESS.md` 与 Git 原子提交规范
6. **第六部分：Phase 3 —— 复利工程、独立验收与交付闭环（Compound & Acceptance）**
   - 6.1 复利工程（Compound Engineering）：每次纠错后如何让系统永久变强
   - 6.2 对抗式独立验收（Adversarial Verification）：用隔离上下文打破“自卖自夸”
   - 6.3 最终交付物与全链路可追溯审计矩阵（Release Gate）

---

# 第一部分：硅谷大神的底层心智模型（Theory & First Principles）

在敲下第一行提示词之前，你必须完成一次认知升级：**你不是在和“聊天机器人”结对编程，你是在为一个“极其聪明但患有顺行性遗忘症的初级工程师”设计一套操作系统（Agent Harness）。**

### 1.1 Karpathy 的“CPU 与 RAM”定律：什么是 Context Engineering？

前 OpenAI 联合创始人 Andrej Karpathy 在提出 **Software 3.0** 概念时给出了一个极其精准的硬件类比：
* **LLM（大模型权重） = CPU**：负责推理、逻辑变换和代码生成，但它本身是无状态的，每次推理结束即“失忆”。
* **Context Window（上下文窗口） = RAM（内存）**：这是模型唯一能直接读取的工作区。
* **文件系统 + Git + 终端工具 = 硬盘与外设**：这是唯一能够跨越时间保存状态的持久化介质。

**新手与专家的本质区别：**
* **新手**把 Context Window 当作“无限聊天记录”，在同一个会话里从早聊到晚，塞满了几万行报错日志、无效尝试和过时的需求变更。
* **专家（Context Engineer）**把 Context Window 当作**极其宝贵的稀缺内存**。每一轮对话开始时，专家只把**当前任务必须的最小工作集（Working Set）**精确加载进 RAM；任务一完成，立刻序列化到硬盘（Markdown 文档 / Git Commit），然后清空 RAM（`/clear` 或新开会话）。

### 1.2 为什么单次长对话必然崩溃？理解 Context Rot（上下文腐烂）

许多开发者都有过这种体验：前 10 轮对话 Agent 写代码神乎其神，到了第 30 轮，它开始忘记最开始定下的架构规范、反复犯同一个低级错误，甚至为了通过测试而偷偷删掉你的断言。

这种现象在硅谷被称为 **Context Rot（上下文腐烂）**，原因有二：
1. **注意力稀释（Attention Dilution）**：随着上下文 token 增加，模型对早期系统指令（如 `CLAUDE.md`）的注意力权重呈指数级下降。
2. **错误锚定效应（Error Anchoring）**：一旦上下文中出现过一次错误的代码路径或失败的报错堆栈，这些“垃圾 token”就会成为后续生成的强条件概率先验，导致模型在错误的泥潭里越陷越深。

> **铁律 1（Context Hygiene 卫生法则）**：绝不在一个被污染的上下文中硬撑。一旦 Agent 连续两次修不好同一个 Bug，或者一个里程碑已经达成，**立刻把现状写入磁盘，执行 `/clear`（或开启新进程），重新加载干净的上下文继续**。

### 1.3 驯服概率模型的唯一武器：Backpressure（工程背压）与 Harness（套索架构）

LLM 本质上是一个**概率预测器（Probabilistic）**，而软件工程要求的是**确定性结果（Deterministic）**。如何用概率引擎产出确定性软件？答案是构建 **Harness（套索/控制框架）** 与 **Backpressure（工程背压）**。

* **什么是 Harness？**
  模型本身只是引擎，围绕模型搭建的“规则文件 + 生命周期钩子（Hooks）+ 沙箱权限 + 自动化验证脚本”才是整辆赛车。哈佛大学 CS2680 课程与 Anthropic 官方工程团队的研究均证明：**同样的模型，配上精心设计的 Harness（特别是负面约束 Negative Constraints 与确定性钩子），任务通过率能产生质的飞跃**。
* **什么是 Backpressure（背压）？**
  这个词源于流体力学与响应式编程（作者 Geoffrey Huntley 将其引入 Agent 工程）。当你用自然语言对 Agent 说“请确保代码质量高、不要有类型错误”时，这是**软约束**，模型随时可以忽略；但如果你配置了：
  * 每次文件保存后自动触发 `tsc --noEmit` / `ruff check` / `pytest`（PostToolUse Hook）；
  * 每次 `git commit` 前强制执行测试套件的 Pre-commit Hook；
  * 当测试失败时，终端直接把精准的 `AssertionError` 堆栈吐回给 Agent。
  
  这就形成了**物理级背压**——模型不用你催，只要编译不过、测试不绿，它就无法宣布完成，只能被迫自我修正直到通过所有确定性检查。

### 1.4 硅谷五大流派实战精髓拆解

为了让你站在巨人的肩膀上，我们提炼了当前硅谷最硬核的五套工作流精华，并将其融入后续的实战步骤中：

| 硅谷代表人物 / 机构 | 核心方法论 | 解决的痛点 | 我们在本手册中的落地方式 |
|---|---|---|---|
| **Boris Cherny**<br>*(Claude Code 创始人)* | **Plan Mode First + Worktrees 并行 + 持续进化 CLAUDE.md** | 盲目动手写废代码；单线程等待慢；同类错误反复犯 | 复杂任务强制先进入只读 Plan 模式；开 3 个 `git worktree` 并行推进；每次纠错后命令 Agent 亲自修改 `AGENTS.md` |
| **Harper Reed**<br>*(著名技术专家)* | **Idea Honing（苏格拉底式单问法）→ Spec → Blueprint** | 一句话需求太模糊，导致 Agent 自由发挥偏离业务 | 动代码前，强制 Agent 每次只问 **1 个**关键业务问题，直到生成无歧义的 `SPEC.md` 和分步 `PLAN.md` |
| **Geoffrey Huntley**<br>*(Ralph Wiggum 提出者)* | **新鲜上下文外循环（Fresh Context Loop）** | 长对话上下文腐烂、模型压缩丢失关键细节 | 用外层脚本驱动：每次启动全新 Agent 进程 → 读 `PLAN.md` 选 1 个任务 → 编码测试 → 提交 → 进程退出重启 |
| **Anthropic Engineering**<br>*(官方长周期研究)* | **Initializer + Coder 双角色与外部判据隔离** | Agent 宣称“已完成”但实际功能残缺或改弱了测试 | 严禁生成代码的 Agent 兼任最终验收官；建立独立的端到端验收脚本与只读评审会话 |
| **Every.to**<br>*(Compound Engineering)* | **复利工程（50% 开发 / 50% 沉淀）** | 每次新项目/新功能都从零开始踩坑 | 每次PR合并前，将本次踩坑教训沉淀为新的 Lint 规则、自定义 Skill 或测试用例，让代码库越用越聪明 |

---

# 第二部分：贯穿全书的实战案例定义（The Running Case）

空谈理论无法让你成为专家。接下来，我们将以一个真实、具备工业级复杂度、且不依赖昂贵硬件的软件工程需求作为贯通案例，完整走完从**需求调研 → 架构设计 → 工程脚手架 → 编码执行 → 独立验收交付**的全生命周期。

### 2.1 业务需求设定：**WebhookRelay（高可靠企业级 Webhook 异步分发网关）**

> **原始业务需求（模拟产品经理发给你的一段话）：**
> “我们需要一个轻量级的 Webhook 转发服务 `WebhookRelay`。外部业务系统（如支付系统、订单系统）会把事件 POST 到我们的 `/ingest` 接口。我们需要立刻给上游返回 `202 Accepted`（不能卡住上游），把事件持久化存下来，然后异步投递给下游订阅者的 URL。如果下游返回 5xx 或超时，需要按指数退避策略自动重试；超过最大重试次数（比如 3 次）后，把消息打入死信队列（DLQ），并提供一个 CLI 或 API 接口让运维人员能查看死信并手动重放（Replay）。另外，上游可能会重复发送同一个 `event_id`，我们必须保证幂等，不能重复投递。”

### 2.2 为什么选这个案例作为教学标杆？

这个需求虽然代码量可控（约 1500~2500 行核心代码），但它**精准命中了 Coding Agent 最容易翻车的四大深水区**：
1. **异步与并发竞态**：接收请求（HTTP Server）与后台投递（Worker Loop）解耦，存在状态流转（`PENDING` → `DELIVERING` → `SUCCEEDED` / `RETRY_SCHEDULED` → `DEAD_LETTER`）。
2. **时间依赖性（Time-Sensitivity）**：指数退避重试依赖时钟，如果测试里写死 `time.sleep(60)`，Agent 的验证循环会慢到崩溃；必须引入**可注入的虚拟时钟（Fake Clock）**。
3. **跨进程持久化**：服务重启后，未投递完成的任务不能丢失，死信状态必须保留。
4. **外部网络不可控**：下游接收方可能返回 200、500、超时或断开连接，必须搭建本地可控的 **Mock Receiver 替身** 进行背压测试。

---

# 第三部分：Phase 0 —— 工程基座与“Agent 操作系统”搭建

在让 Agent 写任何业务代码之前，我们首先要做的是**搭建工程脚手架（Harness）**。这一步决定了后续 Agent 是“脱缰野马”还是“精准外科手术刀”。

### 3.1 目录结构设计：让文件系统成为 Agent 的确定性状态机

请新建目录 `webhook-relay` 并初始化 Git。我们要建立如下标准目录结构，**每一个文件都有明确的工程职责**：

```text
webhook-relay/
├── AGENTS.md                     # 【核心宪法】所有 Agent（Claude/Codex/Cursor）共享的最高行为准则
├── CLAUDE.md                     # 【工具适配】仅一行 `@AGENTS.md`（若使用 Claude Code）
├── docs/
│   ├── 01_PRD_SPEC.md            # 【需求基线】经过歧义消除的需求规格与验收案例表（R1~Rn）
│   ├── 02_ARCHITECTURE_DESIGN.md # 【架构蓝图】模块边界、状态机转移表、接口契约与时序图
│   └── 03_DECISION_LOG.md        # 【架构决策记录 ADR】记录关键技术选型与权衡，防止 Agent 反复推翻重来
├── PLAN.md                       # 【动态看板】原子化任务卡列表、依赖关系、当前状态（TODO/DOING/DONE）
├── PROGRESS.md                   # 【交接日志】跨会话交接快照（当前提交号、已验证项、阻塞项、下一步命令）
├── scripts/
│   ├── verify.sh                 # 【背压总控】分层自动化验收脚本（doctor / fast / state / integration / all）
│   └── ralph_loop.sh             # 【无人值守引擎】基于新鲜上下文的自动化迭代执行脚本（可选）
├── src/                          # 业务源代码目录
└── tests/                        # 自动化测试套件（单元测试、状态机确定性测试、集成测试）
```

**操作指令（在终端执行）：**
```bash
mkdir -p webhook-relay/{docs,scripts,src,tests}
cd webhook-relay
git init
git checkout -b main
```

### 3.2 编写具备“进化能力”的 `AGENTS.md`

根据 Boris Cherny 的最佳实践与 Anthropic 的上下文工程指南，`AGENTS.md` 必须遵守**三大原则**：
1. **短小精悍（控制在 150 行以内）**：不要把整本手册塞进去，只放“路由指针”和“红线约束”。
2. **多写负面约束（Negative Constraints）**：明确告诉模型“绝对不能做什么”（例如：严禁修改已有测试用例的预期值来凑通过）。
3. **动态演进**：每次 Agent 犯错后，在纠正它的同时，要求它亲自把这条教训提炼成一句规则追加到 `AGENTS.md` 中。

请将以下内容写入 `webhook-relay/AGENTS.md`（同时创建 `CLAUDE.md` 写入 `@AGENTS.md`）：

```markdown
# AGENTS.md — WebhookRelay 工程宪法与操作手册

## 1. 你的角色与上下文路由（Context Routing）
你是一名资深分布式系统工程师。每次启动任务前，**必须按需读取**以下文件，严禁凭记忆猜测：
- 业务规则与验收编号：查阅 `docs/01_PRD_SPEC.md`
- 状态机、数据库表结构与接口契约：查阅 `docs/02_ARCHITECTURE_DESIGN.md`
- 当前任务进度与上一轮交接状态：查阅 `PLAN.md` 与 `PROGRESS.md`

## 2. 技术栈与工程约定（不可随意变更）
- 语言与运行时：Python 3.11+（使用 `uv` 管理依赖，禁止使用全局 pip）。
- Web 框架：FastAPI + Uvicorn（纯异步）。
- 存储引擎：SQLite（使用 `aiosqlite` 异步驱动，开启 WAL 模式以支持并发读写）。
- HTTP 客户端：HTTPX（异步客户端，所有外部请求必须显式设置超时）。
- 测试框架：`pytest` + `pytest-asyncio`。

## 3. 工程红线（Negative Constraints —— 违反即视为任务失败）
1. **严禁伪造通过**：绝不允许通过删除测试用例、注释断言、降低测试覆盖率或放宽验证阈值来让测试变绿。如果业务规则确实需要调整，必须先停下来请求人类架构师审批。
2. **时间与网络解耦**：核心调度器与重试退避逻辑**严禁**直接调用 `time.time()`、`datetime.now()` 或硬编码 `asyncio.sleep()`。必须通过依赖注入接收 `Clock` 接口，以便测试时进行时间快进。
3. **状态机单一所有权**：只有 `DeliveryEngine` 模块有权修改消息的投递状态（`PENDING` / `DELIVERING` / `SUCCEEDED` / `RETRY_SCHEDULED` / `DEAD_LETTER`）。API 层只能写入初始 `PENDING` 记录或触发重放指令。
4. **范围纪律**：每次执行只聚焦 `PLAN.md` 中指定的**当前单一任务卡**，严禁顺手重构无关模块或提前实现后续任务的功能。

## 4. 机械背压与完成定义（Definition of Done）
任何任务在宣称完成并提交代码前，**必须**在终端实际执行并全部通过以下验证层级：
- 局部逻辑修改后：`./scripts/verify.sh fast`（Lint + 类型检查 + 单元测试）
- 涉及状态流转/重试变更：`./scripts/verify.sh state`（确定性状态机与时间快进测试）
- 涉及 API 与数据库联动：`./scripts/verify.sh integration`（端到端模拟下游服务集成测试）
- 里程碑交付前：`./scripts/verify.sh all`（全量测试 + 覆盖率检查）

## 5. 交接与自我进化协议
- **交接**：每次完成一个任务卡或上下文即将耗尽时，必须更新 `PLAN.md` 状态，并在 `PROGRESS.md` 记录最新 Git Commit Hash、验证命令输出摘要及下一步行动。
- **进化**：当人类开发者指出了你的逻辑漏洞或工程错误时，修复后必须主动提炼一条通用规则追加到本文件的第 3 节中，确保团队永不再犯同类错误。
```

### 3.3 构建机械背压（Mechanical Backpressure）：`scripts/verify.sh`

这是整个架构中**最关键的确定性杠杆**。我们要在代码还没写之前，先把“质检流水线”搭建好（空壳骨架也可以，关键是把退出口令和分层机制固定下来）。

创建 `scripts/verify.sh` 并赋予执行权限（`chmod +x scripts/verify.sh`）：

```bash
#!/usr/bin/env bash
# scripts/verify.sh — WebhookRelay 机械背压分层验证门禁
set -euo pipefail

MODE="${1:-all}"

echo "=========================================="
echo "🛡️  执行工程背压验证 [模式: $MODE]"
echo "=========================================="

run_doctor() {
    echo "[1/4] 检查运行环境与工具链..."
    command -v python3 >/dev/null 2>&1 || { echo "❌ 缺少 python3"; exit 1; }
    command -v uv >/dev/null 2>&1 || { echo "❌ 缺少 uv 包管理器"; exit 1; }
    echo "✅ 环境检查通过"
}

run_fast() {
    echo "[2/4] 执行静态分析、类型检查与快速单元测试..."
    uv run ruff check src tests
    uv run mypy src
    # -m "not integration" 确保只跑纯内存快速单测；--strict-markers 防止拼写错误导致跳过测试
    uv run pytest tests/unit -v --tb=short
    echo "✅ Fast 层验证通过"
}

run_state() {
    echo "[3/4] 执行状态机边界与虚拟时钟时间旅行测试..."
    uv run pytest tests/state -v --tb=short
    echo "✅ State 状态机验证通过"
}

run_integration() {
    echo "[4/4] 执行真实 SQLite 持久化与模拟 HTTP 下游集成测试..."
    uv run pytest tests/integration -v --tb=short
    echo "✅ Integration 集成验证通过"
}

case "$MODE" in
    doctor)
        run_doctor
        ;;
    fast)
        run_fast
        ;;
    state)
        run_state
        ;;
    integration)
        run_integration
        ;;
    all)
        run_doctor
        run_fast
        run_state
        run_integration
        echo "🎉 所有背压门禁全部通过！"
        ;;
    *)
        echo "用法: $0 {doctor|fast|state|integration|all}"
        exit 1
        ;;
esac
```

> **专家级细节解析**：注意看脚本第一行的 `set -euo pipefail` 以及 `pytest` 的目录严格隔离。为什么？因为很多初级 Agent 写出的测试脚本如果遇到“测试目录为空”或“某条子命令报错但后面还有命令”，退出码依然是 `0`（成功），导致 Agent 产生“测试全过”的幻觉！确保**只有真刀真枪跑通了断言才返回 0**，是背压有效的前提。

将初始工程脚手架提交为基线：
```bash
git add .
git commit -m "chore: initialize agent harness, AGENTS.md constitution, and verify pipeline"
```

---

# 第四部分：Phase 1 —— 需求精炼与全流程架构文档生成

现在，我们启动 Coding Agent（如 Claude Code 或 Codex CLI）。**切记 Boris Cherny 的第一铁律：在一切开始前，先进入只读规划模式（Plan Mode / 仅问答不写代码）**。

### 4.1 借鉴 Harper Reed 的“苏格拉底式单问法”消除需求歧义

自然语言需求充满了隐含假设。如果你直接让 Agent “帮我写一份需求文档”，它会用一大堆看似专业实则空洞的废话填满模板，把关键的边界歧义全部掩盖过去。

**第一轮提示词（复制发送给 Agent）：**

```text
请先阅读仓库中的 AGENTS.md。
现在我们需要从零设计并开发企业级 Webhook 异步分发网关 `WebhookRelay`。

【原始业务需求】：
外部系统会将事件 POST 到 `/ingest` 接口。我们需要立刻返回 `202 Accepted`，将事件持久化存储，并异步投递给下游订阅者 URL。若下游返回 5xx 或超时，按指数退避策略自动重试；超过最大重试次数（默认 3 次）后打入死信队列（DLQ），并提供管理接口查看死信和手动重放（Replay）。同时必须保证基于 `event_id` 的幂等性，防止重复投递。

【你的任务（当前阶段严禁编写任何代码文件）】：
采用“苏格拉底式需求侦探法”帮我消除所有隐藏的业务歧义。
规则如下：
1. 每次**只问我 1 个**最关键、且不同回答会导致数据库表结构、状态机流转或 API 行为完全不同的业务问题。
2. 每个问题必须附带【选项 A / 选项 B】以及你的【架构师推荐建议与原因】。
3. 重点挖掘：幂等性冲突时的响应语义、重试退避的精确公式与抖动（Jitter）、死信重放（Replay）时的状态重置逻辑、服务重启时的在途消息（In-flight）恢复策略。

现在，请提出你的第 1 个问题。
```

**模拟真实交互演练（看看硅谷大神是如何与 Agent 对话的）：**
* **Agent 提问 1**：“关于幂等性冲突：当上游在 10 秒内连续两次发送相同的 `event_id` 时，如果第一次请求已经成功接收（状态为 `PENDING` 或 `SUCCEEDED`），第二次 `/ingest` 请求应该返回 `200 OK`（静默幂等成功，附带原事件状态）还是 `409 Conflict`？
  * 选项 A：返回 `200 OK` + 原 `delivery_id`（对上游最友好，避免上游自己陷入重试死循环）。
  * 选项 B：返回 `409 Conflict`（显式告知重复）。
  * 推荐：选项 A，这是 Stripe 等现代 Webhook 系统的标准做法。”
* **你的回答**：“选 A。但注意：如果第一次的 `payload` 和第二次的 `payload` 内容不一致（相同 `event_id` 却传了不同数据），必须返回 `422 Unprocessable Entity` 拒绝，防止数据篡改。”
* **Agent 提问 2**：“关于服务崩溃/重启恢复：假设 Worker 正在投递某条消息（状态已改为 `DELIVERING`），此时进程突然被 `kill -9` 重启。重启后这条卡在 `DELIVERING` 的消息该如何处理？……”
* **你的回答**：“启动时执行一次恢复扫描（Recovery Sweep）：凡是处于 `DELIVERING` 且距离上次锁定时间超过 `visibility_timeout`（如 30 秒）的消息，自动重置回 `RETRY_SCHEDULED` 并立刻安排重新投递。”

*(经过 4~5 轮精准问答，所有导致架构返工的暗礁全部在写代码前被扫清！)*

### 4.2 产出可追溯的 `docs/01_PRD_SPEC.md`

歧义全部消除后，发送**第二轮提示词**，将口头共识固化为**可追溯需求规格说明书**。

**第二轮提示词：**
```text
太棒了，所有核心歧义已确认完毕。现在请退出纯问答状态，创建并编写 `docs/01_PRD_SPEC.md`。

要求这份文档具备极强的工程可追溯性，必须包含以下章节：
1. **系统概述与非目标（Non-Goals）**：明确本版本不做什么（例如：暂不做多租户 OAuth 鉴权、暂不引入 Redis/Kafka 等外部中间件，单机 SQLite WAL 模式即可）。
2. **核心 API 契约规范**：列出 `POST /ingest`、`GET /events/{event_id}`、`GET /dlq`、`POST /dlq/{event_id}/replay` 的精确请求体、状态码（含 202 / 200 / 422 / 404）及响应 JSON 示例。
3. **可追溯需求台账（Requirement Traceability Matrix）**：
   使用编号 `R01` 至 `R10` 列出所有核心业务规则。每条规则必须包含：
   - 规则描述
   - 正常正例（Happy Path）
   - 边界反例（Edge/Failure Case）
   - 对应的自动化测试编号（`T01` ~ `T10`）
4. **可量化非功能指标（SLO）**：用可测量的指标定义性能与可靠性（如单机吞吐、数据库重启零丢失）。

写完后请停下来，等待我审阅确认后再进入架构设计。
```

### 4.3 架构冻结与 `docs/02_ARCHITECTURE_DESIGN.md`

审阅完 `docs/01_PRD_SPEC.md` 无误后，我们让 Agent 编写**详细架构设计文档**。注意：**复杂系统的灵魂在于状态机与模块边界**。

**第三轮提示词：**
```text
`docs/01_PRD_SPEC.md` 已确认批准。现在请根据需求台账 `R01~R10`，编写 `docs/02_ARCHITECTURE_DESIGN.md`。

请严格遵守 `AGENTS.md` 中的架构红线，文档必须包含：
1. **系统分层与模块边界图（Mermaid Flowchart）**：明确展示 API 层、存储层（Repository）、投递引擎（DeliveryEngine）、外部接口抽象（Clock 与 HttpDispatcher）之间的依赖方向。
2. **数据库 Schema 设计（SQLite DDL）**：包含完整的 `CREATE TABLE` 语句、字段类型、索引设计（特别是 `event_id` 唯一索引与 `(status, next_retry_at)` 联合调度索引）。
3. **核心状态机转移矩阵（State Transition Table）**：
   使用 Markdown 表格穷举所有 `(当前状态, 触发事件) -> (目标状态, 产生动作, 禁止事项)`。
   状态集合严格限定为：`PENDING`、`DELIVERING`、`SUCCEEDED`、`RETRY_SCHEDULED`、`DEAD_LETTER`。
   **特别要求**：必须标明非法状态转移（例如：对已经是 `SUCCEEDED` 的消息调用 `/replay`）时的处理策略。
4. **关键异常时序图（Mermaid Sequence Diagram）**：画出“上游重复投递竞态”与“进程崩溃重启恢复”两条异常时序图。
5. **模块契约卡（Interface Contracts）**：给出 `Clock`、`HttpDispatcher`、`EventRepository` 和 `DeliveryEngine` 的 Python Protocol / 抽象基类签名定义。

完成后提交一次 Git Commit 记录文档基线。
```

### 4.4 生成颗粒度原子化的 `PLAN.md`

现在我们有了需求规格（What）和架构蓝图（How）。接下来，借鉴 **Harper Reed** 与 **Geoffrey Huntley** 的任务拆解原则，生成一份**颗粒度极细、每张卡片都能独立验证与提交的 `PLAN.md`**。

**第四轮提示词：**
```text
基于 `docs/01_PRD_SPEC.md` 和 `docs/02_ARCHITECTURE_DESIGN.md`，请创建项目执行看板 `PLAN.md`。

任务拆解必须严格遵循以下原则：
1. **垂直切片（Vertical Slicing）优先**：不要按“先写完所有 Model、再写所有 Service、最后写所有 Test”这种水平切分方式！必须按**可运行、可验收的端到端功能路径**切分里程碑：
   - **M1（最小闭环骨架）**：项目依赖配置（`pyproject.toml`） + 数据库初始化 + `POST /ingest` 接收并落库 + 单次投递成功路径（贯穿 R01, R02）。
   - **M2（幂等性与状态机内核）**：引入 `Clock` 抽象 + 指数退避重试调度 + 达到上限转入死信队列 + 幂等冲突校验（贯穿 R03, R04, R05, R06）。
   - **M3（死信管理与崩溃恢复）**：死信查询与 `/replay` 重放接口 + 进程启动时的 `DELIVERING` 超时僵尸任务恢复扫描（贯穿 R07, R08, R09）。
   - **M4（系统级压测与对抗性验收）**：并发投递竞争测试（防止两个 Worker 同时抢到同一条消息） + 端到端集成测试 + 运维文档完善（贯穿 R10）。
2. **标准任务卡格式**：每张任务卡（如 `TASK-01` ~ `TASK-12`）必须包含：
   - `[状态]`：`[ ] TODO` / `[~] DOING` / `[x] DONE`
   - `关联需求`：对应 `Rxx`
   - `允许修改文件范围`：明确列出涉及的 `src/` 和 `tests/` 文件路径
   - `完成判据（Acceptance Criteria）`：必须给出具体的测试文件名和运行命令（如 `uv run pytest tests/state/test_retry.py`）。

请生成 `PLAN.md` 并初始化 `PROGRESS.md`（记录当前处于 Phase 1 完成状态），然后提交 Git Commit。
```

至此，**一字业务代码未写，但整个工程的“灵魂骨架”与“全流程可追溯文档体系”已经 100% 搭建完成！**
你可以随时打开 `docs/` 和 `PLAN.md`，清晰地看到每一条需求如何映射到设计，每一个设计如何映射到任务卡，每一个任务卡如何映射到测试命令。

---

# 第五部分：Phase 2 —— Agent 编码执行、状态持久化与中断恢复

文档与脚手架就绪后，我们进入高能的编码实施阶段。根据任务复杂度和你的时间精力，硅谷专家通常会根据场景切换**三种执行模式**。

### 5.1 模式 A：交互式 Plan-Act-Review 循环（适合 M1/M2 核心引擎）

对于涉及核心并发锁（如 SQLite 中防止两个 Worker 抢占同一条 `PENDING` 记录的原子更新 `UPDATE ... WHERE id = ? AND status = 'PENDING'`）的任务，建议采用 **Boris Cherny 的精益交互模式**：

**发送指令启动 `TASK-01` 至 `TASK-03`（完成里程碑 M1）：**
```text
开始执行 PLAN.md 中的里程碑 M1（TASK-01 至 TASK-03）。
执行规则：
1. 每次只做一张任务卡，严格遵守 `docs/02_ARCHITECTURE_DESIGN.md` 中的接口契约。
2. 编写完功能代码后，必须同步编写对应的单元测试（tests/unit/），并运行 `./scripts/verify.sh fast`。
3. 只有当 `./scripts/verify.sh fast` 返回退出码 0 后，才允许执行 `git commit`（提交信息格式：`feat(m1): implement ... [TASK-01]`），并更新 `PLAN.md` 勾选状态。
4. 完成 M1 全部三张卡片后，运行一次端到端冒烟演示，向我展示真实运行结果并更新 `PROGRESS.md`。
```

### 5.2 模式 B：Geoffrey Huntley 的“Ralph Wiggum 无状态外循环”（适合 M3 批量推进）

当核心状态机已经在 M1/M2 跑通，进入 M3（CRUD 接口、死信查询、CLI 封装等确定性极强的批量任务）时，如果你在同一个聊天窗口里连续跑 10 个任务，**Context Rot（上下文腐烂）** 一定会发生。

此时，祭出硅谷极客圈最火的 **Ralph Wiggum 模式**：**用外层 Bash 脚本驱动 Agent，每完成 1 个任务卡，彻底杀死当前 Agent 进程（销毁污染的内存 RAM），重新启动一个全新进程读取磁盘上的 `PLAN.md` 和 `PROGRESS.md` 继续下一个任务！**

创建 `scripts/ralph_loop.sh`：

```bash
#!/usr/bin/env bash
# scripts/ralph_loop.sh — 基于新鲜上下文（Fresh Context）的自主迭代循环
set -euo pipefail

MAX_ITERATIONS=10
ITERATION=1

while [ $ITERATION -le $MAX_ITERATIONS ]; do
    echo "========================================================"
    echo "🔄 [Ralph Loop] 启动第 $ITERATION / $MAX_ITERATIONS 轮全新 Agent 进程"
    echo "========================================================"

    # 检查 PLAN.md 中是否还有未完成的任务
    if ! grep -q "\[ \] TODO" PLAN.md; then
        echo "✅ 所有 PLAN.md 任务已全部完成！退出循环。"
        break
    fi

    # 启动无状态单次执行的 Agent（以 Claude Code CLI 为例，Codex 可替换为相应非交互参数）
    claude -p "阅读 AGENTS.md、PLAN.md 和 PROGRESS.md。
    找出 PLAN.md 中优先级最高的一个 '[ ] TODO' 任务卡（每次只准做 1 个！）。
    1. 先在代码中实现该任务卡要求的功能与对应测试。
    2. 运行 './scripts/verify.sh all' 进行全量背压验证。如果失败，必须自我修复直到通过。
    3. 验证通过后，在 PLAN.md 中将该任务标记为 '[x] DONE'，更新 PROGRESS.md。
    4. 执行 git add 和 git commit。
    完成这一张卡片后，立刻结束你的回复，不要继续做下一张卡片。" --allowedTools "Bash,Edit,Write,Read,Glob,Grep"

    ITERATION=$((ITERATION + 1))
    sleep 2
done
```

> **为什么这个 30 行的脚本被称为“黑魔法”？**
> 因为它完美契合了 Karpathy 的操作系统模型：**每次循环，RAM（Context Window）都是 100% 干净的！** Agent 没有任何历史包袱和错误锚定，它只信任磁盘上的 `AGENTS.md`（宪法）、`PLAN.md`（任务单）和 `verify.sh`（裁判）。哪怕某次修改改乱了，只要没过 `verify.sh`，你可以直接 `git reset --hard` 回滚到上一个绿灯 Commit，下一轮循环无缝继续！

### 5.3 模式 C：Boris Cherny 的 `git worktree` 多 Agent 并行实战

假设在 M3 阶段，你需要同时开发两个互不干扰的功能：
* 分支 1：**管理端 REST API**（`GET /dlq` 与 `POST /dlq/{id}/replay`）
* 分支 2：**运维命令行工具 CLI**（`webhook-relay dlq list` 与 `webhook-relay replay`）

只要这两个模块在 `docs/02_ARCHITECTURE_DESIGN.md` 中共用同一个 `DeliveryEngine` 接口契约，你就可以利用 `git worktree` 开辟两个物理隔离的战场，让两个 Agent 同时开工（互不覆盖工作区文件）：

```bash
# 1. 从当前干净的 main 分支创建两个独立工作树目录
git worktree add -b feat/dlq-api ../relay-wt-api main
git worktree add -b feat/dlq-cli ../relay-wt-cli main

# 2. 在终端 Tab 1 中启动 API 开发 Agent
cd ../relay-wt-api && claude "请阅读 AGENTS.md 与设计文档，仅实现 DLQ REST API 部分并跑通 verify.sh"

# 3. 在终端 Tab 2 中同时启动 CLI 开发 Agent
cd ../relay-wt-cli && claude "请阅读 AGENTS.md 与设计文档，仅实现 DLQ CLI 工具部分并跑通 verify.sh"

# 4. 两者均通过各自的 verify.sh 后，回到主仓库合并并运行全量集成测试
cd ../webhook-relay
git merge feat/dlq-api
git merge feat/dlq-cli
./scripts/verify.sh all
```

### 5.4 中断交接协议：`PROGRESS.md` 黄金模板

无论是你下班关电脑，还是触发了上下文清理，都必须保证磁盘上的 `PROGRESS.md` 处于最新状态。这样第二天早上你只需要对新开的 Agent 说一句：**“读取 `AGENTS.md` 和 `PROGRESS.md`，从断点继续推进”**，它就能在 10 秒内恢复全部现场。

```markdown
# PROGRESS.md — 工程执行状态快照

- **最后更新时间**：2026-12-15 18:30
- **当前基准 Git Commit**：`a4f92c1` (`feat(m2): add exponential backoff and DLQ transition [TASK-06]`)
- **当前所处里程碑**：Milestone 2 已完成 (6/12 任务卡)，即将进入 Milestone 3 (`TASK-07`)

## 已验证通过的基线（Verified Baseline）
- `./scripts/verify.sh fast`：通过（18 个单元测试全部绿灯，ruff & mypy 零警告）
- `./scripts/verify.sh state`：通过（验证了 3 次退避间隔 1s -> 2s -> 4s 及第 4 次转入 DEAD_LETTER）

## 已知边界与技术债（Known Constraints）
- SQLite 并发抢占目前采用 `UPDATE events SET status='DELIVERING', locked_at=? WHERE id = (SELECT id FROM events WHERE status IN ('PENDING', 'RETRY_SCHEDULED') AND next_retry_at <= ? LIMIT 1) RETURNING *`，已在单进程多协程下验证无重复投递。
- **未验证项**：进程被强杀（SIGKILL）后的僵尸任务恢复逻辑尚未编写（属于 `TASK-08`）。

## 下一步执行指令（Next Action）
1. 读取 `PLAN.md` 中的 `TASK-07`（实现 `GET /dlq` 与 `POST /dlq/{event_id}/replay` 接口）。
2. 注意遵守 `docs/02_ARCHITECTURE_DESIGN.md` 第 3 节规定：仅允许对处于 `DEAD_LETTER` 状态的消息执行 Replay，若消息处于 `SUCCEEDED` 或 `DELIVERING`，必须返回 `409 Conflict`。
```

---

# 第六部分：Phase 3 —— 复利工程、独立验收与交付闭环

代码写完了，测试也绿了，是不是就可以直接上线了？**绝对不行！**
Anthropic 官方工程博客在 *《Effective Harnesses for Long-Running Agents》* 中指出一个普遍现象：**如果让写代码的同一个 Agent 去验收自己的代码，它会下意识地用“测试自己代码时用过的快乐路径”去验证，从而放过致命的边界漏洞。**

### 6.1 复利工程（Compound Engineering）：让系统在每次踩坑后永久变强

在开发 M4 并发测试时，假设我们发现了一个隐蔽 Bug：**当下游服务器返回 HTTP `429 Too Many Requests` 且带有 `Retry-After: 10` 响应头时，我们的引擎忽略了该响应头，依然按默认的 1 秒退避重试。**

按照硅谷 **Every.to 的 Compound Engineering（复利工程）** 心法，修复这个 Bug 不是结束，而是**升级工程基础设施**的契机：

```text
【复利修补指令】：
刚才我们发现了未处理下游 `429 Retry-After` 响应头的缺陷。请执行以下四步闭环：
1. **先写失败用例（Red）**：在 `tests/state/test_retry.py` 中新增测试 `test_respects_retry_after_header_on_429`，运行 `./scripts/verify.sh state` 确认它稳定失败。
2. **更新规格与设计**：在 `docs/01_PRD_SPEC.md` 补充规则 `R11`，在 `docs/02_ARCHITECTURE_DESIGN.md` 更新退避计算优先级说明。
3. **最小修复（Green）**：修改 `DeliveryEngine` 实现该逻辑，重跑 `./scripts/verify.sh all` 确保全绿。
4. **知识沉淀（Compound）**：总结一条关于“外部 HTTP 状态码与标准响应头尊重原则”的防呆规则，追加写入 `AGENTS.md` 第 3 节，防止未来新增适配器时再次遗漏。
```

### 6.2 对抗式独立验收（Adversarial Verification）

在最终发布前，**彻底关闭当前的开发会话**，开启一个全新的终端窗口，启动一个**只读审计员人格（QA / Security Auditor）**的 Agent，执行对抗性验收。

**独立验收提示词（直接复制使用）：**
```text
你现在是独立的质量与安全验收官（QA & Reliability Auditor）。你**没有任何代码修改权限**（严禁修改 `src/` 下的任何文件），你的唯一目标是**千方百计地证明当前候选版本存在缺陷或违背了需求规格**。

请按以下步骤执行独立审计：
1. **文档与实现一致性核对**：逐条阅读 `docs/01_PRD_SPEC.md` 中的 `R01` 至 `R11`，对照 `src/` 源码和 `tests/` 用例，检查是否存在“文档写了但代码没实现”或“代码实现了但没有独立测试覆盖”的漏洞。
2. **测试防作弊审查（Mutation / Anti-Cheating Audit）**：检查 `git log -p tests/`，确认开发过程中没有任何原有断言被删减或放宽；检查是否存在 `time.sleep` 滥用或 Mock 过度导致脱离真实场景的问题。
3. **真实黑盒压力演练**：在临时目录 `/tmp/relay-audit` 下启动真实的 Uvicorn 进程（连接真实 SQLite 文件），编写一个独立的外部 Python 黑盒探测脚本（不要放在 git 仓库中）：
   - 模拟并发发送 100 个请求（其中包含 20 个重复 `event_id`、10 个 Payload 篡改冲突请求）；
   - 模拟下游前两次返回 503、第三次返回 200；
   - 在投递中途直接用 `kill -9` 杀掉服务进程，然后重新拉起服务，验证所有 80 个有效事件最终是否 **100% 投递成功且零重复**！
4. **输出审计报告**：生成 `docs/04_ACCEPTANCE_REPORT.md`，包含：逐条需求验收结果矩阵、黑盒压测实测数据、发现的残留风险，以及明确的【准予放行 / 拒绝放行】结论。
```

### 6.3 最终交付物与全链路可追溯审计矩阵

当独立验收官出具了【准予放行】的 `docs/04_ACCEPTANCE_REPORT.md` 后，你的仓库中已经自然沉淀出了一套**完整、严谨、可审计的现代软件工程交付资产**：

| 工程阶段 | 产出交付物 | 可追溯性与工程价值 |
|---|---|---|
| **环境与治理** | `AGENTS.md` + `scripts/verify.sh` | 确定性的机械背压机制与团队共享的进化知识库 |
| **需求定义** | `docs/01_PRD_SPEC.md` | 消除所有歧义的契约文本，每个需求均绑定唯一编号 `R01~R11` |
| **系统设计** | `docs/02_ARCHITECTURE_DESIGN.md` | 完备的状态转移矩阵、数据库 DDL 与接口协议，杜绝架构腐化 |
| **项目管理** | `PLAN.md` + `PROGRESS.md` + Git 历史 | 原子化任务卡与一一对应的 Commit Hash，随时可回退、随时可交接 |
| **代码与验证** | `src/` + `tests/{unit,state,integration}` | 高内聚低耦合的生产代码与虚拟时钟确定性测试套件 |
| **独立验收** | `docs/04_ACCEPTANCE_REPORT.md` | 经过独立黑盒破坏性测试（含 `kill -9` 灾备恢复）签发的放行报告 |

---

## 附录：成为 Coding Agent 专家的日常自检清单

1. **我是在“写提示词”，还是在“设计上下文与背压”？** —— 如果你发现自己在一段话里写了 500 字的苦口婆心，停下来，把它拆成 `SPEC.md` 的一条规则和 `verify.sh` 的一条断言。
2. **当前会话的上下文是否已经“腐烂”？** —— 只要任务卡完成或连续两次修 Bug 失败，毫不犹豫地保存进度到磁盘并执行 `/clear`。
3. **Agent 修改代码后，是靠“肉眼看”还是靠“机器跑”来判定成功？** —— 没有退出码为 `0` 的确定性测试输出，绝不认可任何口头“已完成”。
4. **每次踩坑后，我的 `AGENTS.md` 变聪明了吗？** —— 记住复利工程：你今天花 1 分钟让 Agent 写进 `AGENTS.md` 的一条负面约束，未来会在你所有并行工作树中为你节省无数个小时的返工。