# 构建优秀的 AI Agent 测试集合：理论基础、工程方法论与最佳实践指南

> **版本与调研基准**：截至 2026 年底｜面向 AI Agent 研发工程师、评测基础设施（Evals Infra）工程师、算法架构师与技术负责人  
> **核心结论**：截至 2026 年，AI Agent 评测已完成从“静态单轮问答打分”向**“多步轨迹（Transcript）与环境终态（Outcome）联合评测 + 统计校准 + 线上 Trace 驱动飞轮”**的范式跃迁。行业实证（Anthropic、OpenAI、UIUC ABC 审计、Princeton HAL 等）表明，决定 Agent 迭代速度与生产可靠性的关键不再是堆砌外部榜单分数，而是建设一套**环境强隔离、任务无歧义、Grader 分层校准、与 CI/CD 成本分层耦合**的私有测试集合（Eval Suite）与持续错误分析机制。

---

## 目录

- [一、总体方针（Overall Guidelines）](#一总体方针overall-guidelines)
  - [1.1 范式转移：从单次问答评测到多步轨迹与环境终态联合评测](#11-范式转移从单次问答评测到多步轨迹与环境终态联合评测)
  - [1.2 双轨体系：能力评测（Capability Evals）与回归评测（Regression Evals）](#12-双轨体系能力评测capability-evals与回归评测regression-evals)
  - [1.3 数据集飞轮：以生产真实失败驱动（Error-Driven / Trace-to-Eval）](#13-数据集飞轮以生产真实失败驱动error-driven--trace-to-eval)
  - [1.4 分层评测策略：确定性优先、LLM Judge 校准与人工抽检](#14-分层评测策略确定性优先llm-judge-校准与人工抽检)
  - [1.5 环境隔离与可复现性原则](#15-环境隔离与可复现性原则)
- [二、理论依据（Theoretical Foundations）](#二理论依据theoretical-foundations)
  - [2.1 非确定性系统的统计评测指标：pass@k 与 pass^k](#21-非确定性系统的统计评测指标passk-与-passk)
  - [2.2 过程评估与结果评估：Trajectory Grading vs Outcome-Based Grading](#22-过程评估与结果评估trajectory-grading-vs-outcome-based-grading)
  - [2.3 评测效度与信度：构念效度、数据污染、基准饱和与 Judge 偏差校准](#23-评测效度与信度构念效度数据污染基准饱和与-judge-偏差校准)
  - [2.4 信息论与覆盖率视角下的用例分层抽样](#24-信息论与覆盖率视角下的用例分层抽样)
- [三、测试集合构建工程方法论（Engineering Methodology）](#三测试集合构建工程方法论engineering-methodology)
  - [3.1 任务分级、多维 Taxonomy 与无歧义任务契约](#31-任务分级多维-taxonomy-与无歧义任务契约)
  - [3.2 Golden Dataset 与合成数据（Synthetic Data）的配比与演进](#32-golden-dataset-与合成数据synthetic-data的配比与演进)
  - [3.3 Grader 三层架构与组合评分机制](#33-grader-三层架构与组合评分机制)
  - [3.4 沙箱、Mock 与录制回放（Record-Replay）机制](#34-沙箱mock-与录制回放record-replay机制)
  - [3.5 CI/CD 分层集成与评测成本控制](#35-cicd-分层集成与评测成本控制)
- [四、最佳案例剖析（Best Practices & Case Studies）](#四最佳案例剖析best-practices--case-studies)
  - [4.1 Anthropic 与 OpenAI 的前沿工程实践](#41-anthropic-与-openai-的前沿工程实践)
  - [4.2 工具调用与多轮交互基准：τ-bench 到 τ²-bench 的演进与审计教训](#42-工具调用与多轮交互基准τ-bench-到-τ²-bench-的演进与审计教训)
  - [4.3 真实软件工程与端到端环境基准：SWE-bench 谱系、OSWorld、WebArena 与 GAIA](#43-真实软件工程与端到端环境基准swe-bench-谱系osworldwebarena-与-gaia)
  - [4.4 企业生产级 Agent 评测飞轮案例剖析](#44-企业生产级-agent-评测飞轮案例剖析)
- [五、落地检查清单（Checklist）](#五落地检查清单checklist)
  - [5.1 从 0 到 1 搭建 Agent 测试集的五阶段实操步骤](#51-从-0-到-1-搭建-agent-测试集的五阶段实操步骤)
  - [5.2 测试集合发布前质量自检表（融合 ABC 效度规范）](#52-测试集合发布前质量自检表融合-abc-效度规范)
  - [5.3 八大高频工程避坑清单](#53-八大高频工程避坑清单)
- [参考来源与延伸阅读](#参考来源与延伸阅读)

---

## 一、总体方针（Overall Guidelines）

构建 AI Agent 测试集合，首要任务不是急着选型评测框架或编写上百道题，而是确立与传统软件单测、传统单轮 LLM 评测本质不同的**五大总体工程方针**。

### 1.1 范式转移：从单次问答评测到多步轨迹与环境终态联合评测

早期非智能体（Non-Agentic）LLM 评测的范式极为简单：`Prompt → Response → Scoring`。但在生产级 Agent 系统中，模型在多轮循环中主动调用外部工具、读取反馈、修改世界状态（数据库、代码仓库、文件系统、浏览器会话、工单系统）并动态修正计划。这种自主性带来三个根本变化：

1. **错误级联与非平稳性**：第 2 步的微小参数错误可能在第 9 步才引爆为致命故障，单看最终文本回复无法区分“真正完成了操作”与“模型产生幻觉宣称已完成”。
2. **评测对象是“模型 + Harness”联合体**：正如 Anthropic 在《Demystifying Evals for AI Agents》（2026.01）中强调的，评测一个 Agent 实际是在评测**底座模型 + 外壳支架（Agent Harness / Scaffold：系统提示、工具 Schema、上下文压缩、沙箱权限、步数上限）**的整体表现。2025–2026 年多项基准复现（如 OpenAI SWE-bench Lite 2.7%→28.3%、CORE-Bench 跨 Scaffold 44 分差距）反复证明：同一模型换一套 Harness，分数可剧烈波动数十个百分点。
3. **路径不唯一性与副作用风险**：解决同一目标往往存在多条合法工具调用路径，但某些路径可能附带未授权写操作、隐私泄露或高昂 Token 浪费。

因此，现代 Agent 评测必须建立清晰的对象词汇表，将**多步轨迹（Transcript）**与**环境终态（Outcome）**纳入联合评估：

| 核心术语 | 工程定义 | 关键区分点 |
| :--- | :--- | :--- |
| **Task（任务 / 用例）** | 单个具备明确输入、初始环境快照与成功标准的测试用例 | 必须无歧义、可解，最好配套参考解（Reference / Oracle Solution） |
| **Trial（单次试验）** | 对某个 Task 的一次独立端到端执行尝试 | 因模型采样与环境存在随机性，同一 Task 需执行 $n$ 次独立 Trial |
| **Transcript / Trajectory（轨迹）** | 单次 Trial 的完整过程记录（消息数组、推理链、工具调用与返回、耗时、Token） | 揭示“怎么做到/在哪步卡住”，用于过程合规检查、成本核算与排障 |
| **Outcome（环境终态）** | Trial 结束时外部环境的真实持久化状态（DB 记录、代码补丁与单测结果、文件产物） | 客服 Agent 回复“机票已订好”只是 Transcript；SQL 表里是否落库订单才是 Outcome |
| **Grader（评分器）** | 针对 Transcript 或 Outcome 某个维度打分的逻辑单元（代码 / 模型 / 人工） | 单个 Task 可组合多个 Grader，每个 Grader 包含若干 Assertion |
| **Agent Harness（智能体支架）** | 驱动模型执行循环的生产运行时（上下文管理、工具编排、错误重试、护栏） | **被测对象**（System Under Test, SUT）的组成部分 |
| **Eval Harness（评测支架）** | 并发调度 Task、初始化与清理隔离环境、采集 Transcript、执行 Grader 并汇总统计的基础设施 | **测量仪器**，必须稳定、独立、零状态泄露 |
| **Eval Suite（测试集合）** | 面向特定能力域或业务目标的一组 Task 集合（如退款、代码修复、安全防注入） | 分轨道治理（Capability vs Regression），随产品演进持续更新 |

### 1.2 双轨体系：能力评测（Capability Evals）与回归评测（Regression Evals）

试图用同一份测试集同时“推动能力上限”与“拦截上线回退”是团队最常踩的坑：题目太难会导致 CI 天天飘红、工程师麻木跳过；题目太简单则很快饱和（95%–100%），新模型或新架构的收益完全不可见。

成熟团队普遍采用**双轨并行 + 毕业晋升（Graduation）**治理模式：

```mermaid
flowchart LR
    subgraph Cap["轨道一：能力评测集 (Capability / Quality Evals)"]
        C1["目标：回答“还能把什么做好？”"]
        C2["初始通过率：低 (20% - 60%)<br/>提供清晰的爬坡梯度 (Hill-Climbing)"]
        C3["触发频率：算法迭代、新模型评测、周/月度冲刺"]
    end

    subgraph Grad["毕业晋升机制 (Graduation)"]
        G1{"连续多版本稳定达到<br/>高通过率 (如 pass^3 >= 95%)?"}
    end

    subgraph Reg["轨道二：回归评测集 (Regression Evals)"]
        R1["目标：回答“已会的事有没有搞坏？”"]
        R2["目标通过率：接近 100%<br/>任何显著下滑即阻断合并/发布"]
        R3["触发频率：每次 PR / Merge / Nightly"]
    end

    Prod["线上真实失败 Trace<br/>(Bug / 工单 / 低分抽样)"] -->|"高严重度已知故障"| Reg
    Prod -->|"新场景/长程复杂需求"| Cap
    Cap --> G1
    G1 -->|"是：固化为防回退护栏"| Reg
    G1 -->|"否：继续攻坚或审查任务缺陷"| Cap

    style Cap fill:#e3f2fd,stroke:#1565c0
    style Reg fill:#e8f5e9,stroke:#2e7d32
    style Grad fill:#fff3e0,stroke:#ef6c00
```

* **能力评测集（Capability Evals）** 践行**评测驱动开发（Eval-Driven Development, EDD）**：在 Agent 尚不能稳定完成某项复杂需求（例如跨仓库重构、复杂多轮异议谈判）前，先编写客观验收用例，把未来模型或 Harness 升级的“产品押注”具象化。当新一代底座模型发布时，只需跑一遍能力集，数小时内即可看清哪些押注已经兑现。
* **回归评测集（Regression Evals）** 守护生产底线：由历史高频核心场景、已修复的线上事故以及从能力集“毕业”的成熟用例构成。其核心纪律是**高信噪比、低抖动（Non-Flaky）**——一条因环境不稳定而每周随机报错一次的回归用例，会在一个月内迫使团队开启 `--skip-evals`，彻底摧毁门禁权威。

### 1.3 数据集飞轮：以生产真实失败驱动（Error-Driven / Trace-to-Eval）

静态编写的“拍脑袋题库”与真实用户的输入分布之间几乎必然存在巨大鸿沟。2025–2026 年业界（Hamel Husain、Shreya Shankar、Anthropic、OpenAI、Braintrust、LangSmith）形成高度共识：**错误分析（Error Analysis）是 AI 评测工程中 ROI 最高的单一活动**。

高效的数据集建设应围绕 **Trace-to-Eval 飞轮**运转：

1. **全量结构化追踪（Instrumentation）**：从第一天起在生产与预发环境记录符合 OpenTelemetry GenAI 语义规范的完整 Trace（用户会话、工具入参/出参、重试、护栏触发、最终状态与用户隐式/显式反馈）。
2. **人工开放编码（Open Coding）与轴心编码（Axial Coding）**：由最懂业务的领域专家或负责人（而非外包标注员）定期精读 30–100 条高价值生产 Trace（优先按负面反馈、高耗时/高步数、工具报错、异常退出抽样），先手写自由批注记录**首个根因失效点**（避免被上游错误引发的下游雪崩干扰），再归类聚合为结构化**失效分类法（Failure Taxonomy）**并按频次×业务损失排序。
3. **应对“准则漂移（Criteria Drift）”**：正如 Parlance Labs（2026）在真实公寓租赁 Agent 实验中指出的，团队在读到真实失败 Trace 之前，往往并不知道自己对“好”与“坏”的隐性业务标准（例如“潜在租客提出价格异议时不应礼貌结束对话，而应挽留或转人工”）。因此，评测 Rubric 绝不是上线前写死的静态文档，而是随人类持续审阅 Trace 不断外化沉淀的活文档。
4. **瑞士奶酪模型（Swiss Cheese Model）多防线联动**：离线自动化评测无法捕获所有未知分布偏移，必须与**线上实时监控、灰度 A/B 实验、显式用户反馈（点赞/点踩/工单）、每周人工 Trace 抽读与定期专家校准研究**组合形成纵深防御，将每一层漏出的故障持续转化为回归测试集的新用例。

### 1.4 分层评测策略：确定性优先、LLM Judge 校准与人工抽检

Agent 评测不应“万物皆用大模型打分”。高性价比、高可信度的评分体系遵循**三层金字塔原则**：

* **底层（优先采用，占比尽可能大）：确定性代码与状态验证（Code-Based Graders）**——单元测试、数据库终态校验、文件系统断言、静态代码/安全扫描、JSON Schema 校验、硬性合规工具调用约束。其特点是零边际成本、毫秒级执行、完全可复现、无模型偏见。
* **中层（用于开放式/语义维度的规模化评估）：校准后的 LLM-as-a-Judge（Model-Based Graders）**——评估回复语气、推理连贯性、引用忠实度、复杂策略遵循度。**必须拆分为单维度独立 Rubric**，并基于人工校准集量化灵敏度/特异度与 Cohen's $\kappa$，拒绝“黑盒裸用”。
* **顶层（金标准与锚点）：领域专家人工抽检与标注（Human Graders）**——不用于日常全量跑分，而用于：(a) 生产 Trace 根因错误分析与发现新失效模式；(b) 构建并维护 Judge 校准集（Calibration Set）；(c) 对高风险发布、关键能力跃迁与争议失败样本做仲裁复核。

### 1.5 环境隔离与可复现性原则

传统单元测试只需要隔离内存对象，而 Agent 评测操作的是“世界”。任何环境层面的隐蔽耦合都会同时破坏**信度（噪音掩盖真实涨跌）**与**效度（信息泄露造成虚假高分）**：

1. **Trial 级强隔离（Clean Slate）**：每个 Trial 必须在全新重置的沙箱容器/数据库快照/临时目录中启动，运行结束即销毁。Anthropic 在内部评测中曾发现，若未隔离目录与 Git 状态，Claude 会翻看前序 Trial 留下的 Git 历史直接获取作弊线索；UIUC ABC 审计也披露 KernelBench 曾因未清空 GPU 显存残留导致 Agent 越界读取标准答案。
2. **资源与限流解耦**：并发跑测时若共享 CPU/内存配额或外部 API 限流池，多个 Trial 会因同一底层基础设施瓶颈同时失败，破坏统计学上的独立同分布（i.i.d.）假设，使方差估计与显著性检验失效。
3. **时间与随机源冻结**：凡涉及“最近 7 天订单”“当前日期”“随机 ID”的用例，必须通过 Clock Freeze（冻结系统时间）与固定随机种子（Seed）消除时间腐烂（Temporal Rot）。
4. **网络与真值严格隔离（Network-Locked & Leak-Free）**：评测期间沙箱网络应仅允许访问受控模型端点与白名单本地服务，严禁 Agent 通过公网搜索命中基准镜像、arXiv 论文或 GitHub 原始修复提交；同时彻底剥离容器内的测试脚本、隐藏 `.git` ref/stash 与泄露真实题库名的文件路径。

---

## 二、理论依据（Theoretical Foundations）

优秀的 Agent 测试集不仅依赖工程经验，更需要扎实的概率统计、测量学（Psychometrics / Measurement Theory）与信息论基础，否则极易得出完全错误的模型选型与优化结论。

### 2.1 非确定性系统的统计评测指标：`pass@k` 与 `pass^k`

由于 LLM 解码采样（即便 `temperature = 0` 在 MoE 架构或分布式批处理浮点非结合律下仍存在微小非确定性）、模拟用户回复波动以及多步工具交互的路径分叉，Agent 在单任务上的单次执行结果本质上是一个伯努利随机变量 $R \sim \text{Bernoulli}(p)$。**单次运行（Single-Run Point Estimate）既无法反映真实能力上限，也掩盖了灾难性的稳定性缺陷。**

设对同一任务独立执行 $n$ 次 Trial，其中成功 $c$ 次（$0 \le c \le n$）。2025–2026 年 Agent 评测形成了两个互补的核心无偏统计量：

#### 1. `pass@k`（探索上限 / 至少一次成功概率）

源自代码生成基准 HumanEval（Chen et al., 2021），度量在 $k$ 次独立尝试中**至少获得 1 次正确解**的概率，其最小方差无偏估计量（MVUE）为：

$$\widehat{\text{pass}@k} = 1 - \mathbb{E}_{\text{task}}\left[\frac{\binom{n-c}{k}}{\binom{n}{k}}\right]$$

* **数学性质**：随 $k$ 增大单调递增，趋近于“任务是否处于模型能力可达边界内”。当 $k=1$ 时，$\text{pass}@1 = \mathbb{E}[c/n]$ 即平均单次通过率。
* **适用场景**：**结果可低成本自动验证且允许多次重试/候选择优**的异步工具，例如：代码补丁生成（配完整单元测试筛选）、SQL 生成（配语法与结果集校验）、离线数据清洗脚本。

#### 2. `pass^k`（生产可靠性 / 连续 $k$ 次全成功概率）

由 Sierra AI 在 $\tau$-bench（Yao et al., 2024）中首次系统提出，并被 Anthropic（2026）列为生产级 Agent 核心可靠性标尺，度量在 $k$ 次独立尝试中**全部 $k$ 次均成功**的概率，其无偏估计量为：

$$\widehat{\text{pass}^k} = \mathbb{E}_{\text{task}}\left[\frac{\binom{c}{k}}{\binom{n}{k}}\right]$$

* **数学性质**：随 $k$ 增大呈**指数级衰减**（对于单任务真实通过率 $p$，理论值为 $p^k$）。当 $k=1$ 时，$\text{pass}^1 = \text{pass}@1$；随着 $k$ 增大，两条曲线向相反方向剧烈发散。
* **直觉冲击与实证数据**：
  * 假设某客服 Agent 单次通过率 $p = 75\%$：执行 $k=3$ 次时，**`pass@3` 高达 $1 - 0.25^3 = 98.4\%$**，看似几乎完美；但 **`pass^3` 仅剩 $0.75^3 \approx 42.2\%$**，到了 $k=8$ 时 **`pass^8` 跌至 $10.0\%$**！
  * 在 $\tau$-bench 零售域原始实验中，顶尖函数调用模型（GPT-4o）的 $\text{pass}^1 > 60\%$，但 $\text{pass}^8$ 骤降至 **$< 25\%$**；而在 $\tau^2$-bench 电信双控域中，$\text{pass}^k$ 的衰减斜率比单控航空域更为陡峭。
* **适用场景**：**面向终端用户、不可静默重试或写操作具高昂业务代价**的生产 Agent，例如企业客服退款、金融投顾合规、医疗问诊分诊、自动化运维变更。

| 指标对比维度 | `pass@k`（至少一次成功） | `pass^k`（连续 $k$ 次全成功） | 工程解读与汇报纪律 |
| :--- | :--- | :--- | :--- |
| **核心问题** | “给够探索机会，Agent 能不能解出来？” | “同一语义场景反复来 $k$ 次，Agent 能不能每次都稳？” | 严禁将多次采样择优的 `pass@N` 伪装成 `pass@1` 汇报 |
| **随 $k$ 变化趋势** | 单调上升（$k \to \infty$ 逼近能力可达率） | 指数下降（$k \to \infty$ 逼近全稳任务占比） | 当 $k=1$ 时两者相等；汇报时必须注明 $n$ 与 $k$ |
| **对任务方差的敏感度** | 鼓励高方差探索（偶尔蒙对即可提分） | 严厉惩罚高方差（中等稳定任务被大幅拉低） | 降低单任务随机波动比微调平均分对 `pass^k` 收益更大 |
| **典型产品形态** | 编码辅助、研究方案生成、配强确定性 Verifier 的离线管线 | 面向客户的对话/交易 Agent、无人工复核的自动执行流 | 生产门禁建议同时追踪 `pass@1`、`pass^3`（或 `pass^5`）与区间波动 |

#### 3. 显著性检验与成本-准确率帕累托前沿

Bean et al.（NeurIPS 2025）对 445 个 LLM 基准的综述发现，**仅有 16.0% 的基准报告了任何统计显著性检验**。在 Agent 测试集中，50–200 题样本量下 2–3 个百分点的得分波动极可能纯粹来自采样噪声。严谨的工程评测必须补齐两项统计实践：

1. **配对差异检验与置信区间**：比较“改动前 vs 改动后”两个版本的 Agent 时，必须在**完全相同的 Task 与环境快照**上做配对评估，使用 **McNemar's Test**（二元配对通过/失败）或 **Clustered Bootstrap 置信区间**（按 Task 聚类的自助重采样，同时捕获跨任务与跨 Trial 方差），切忌只看未配对的平均分差值。
2. **经济性约束下的帕累托评估（Cost per Success）**：Princeton **HAL（Holistic Agent Leaderboard, arXiv:2510.11977）** 横跨 9 个模型、9 个基准、21,730 次 Rollout（总开销约 4 万美元）的实证揭示了一个颠覆直觉的事实：**提高推理算力（Reasoning Effort）在 36 组测试中有 21 组带来持平甚至更低的准确率**；且两个 Web Agent 之间仅为 2 个百分点的准确率差距，实际成本相差高达 **9 倍**（$171 vs $1,577）。因此，生产测试集必须将 **Cost per Success（单次成功任务的综合成本 = 总花费 / 成功任务数）** 与 **Steps per Success** 纳入一级决策看板，评估的是“帕累托前沿是否外推”，而非孤立的准确率。

### 2.2 过程评估与结果评估：Trajectory Grading vs Outcome-Based Grading

正如 NVIDIA（2026.09）技术博客所总结的，**过程评估（Trajectory / Step-Level Grading）与结果评估（Outcome / End-to-End Grading）本质上是对同一个对象——Trace——的两种切片读法**：过程评估给 Trace 的每一行步骤打分，结果评估给 Trace 终点的世界状态打分。

```mermaid
flowchart TB
    Trace["完整执行轨迹 Trace<br/>(User Input → Step 1..T Tool Calls & Obs → Final Reply & World State)"]
    
    Trace --> Proc["过程评估 (Trajectory / Process Grading)<br/>评“解题步骤”：选对工具了吗？顺序合规吗？参数准确吗？有无空转？"]
    Trace --> Out["结果评估 (Outcome / End-to-End Grading)<br/>评“终态世界”：DB落库了吗？单测全绿了吗？无附带破坏吗？"]
    
    Proc --> PUse["核心用途：<br/>• 故障定位与根因诊断 (Step 1 错 vs Step 9 错)<br/>• 硬性合规序约束 (必须先鉴权再退款)<br/>• 过程效率与冗余度监控 (Steps/Success)"]
    Out --> OUse["核心用途：<br/>• 生产发布主门禁 (用户真实感知的价值)<br/>• 允许模型自主探索非预设更优路径<br/>• 避免僵硬脚本扼杀前沿模型泛化力"]

    style Proc fill:#fff3e0,stroke:#ef6c00
    style Out fill:#e8f5e9,stroke:#2e7d32
```

#### 1. 轨迹评估的主流粒度与指标体系

早期工具调用基准（如 **BFCL**，Berkeley Function-Calling Leaderboard）主要检验单轮/多轮中单个函数选择与参数填充的准确性；但单步调用合法不等于任务成功（例如参数完美的 `issue_refund` 若跳过前置身份核验或余额查询仍属严重故障）。Google **ADK（Agent Development Kit）** 与 Vertex AI GenAI Evaluation Service 将轨迹评估抽象为三个递进匹配等级与四类过程指标：

* **三种轨迹匹配模式**：
  * `EXACT`：实际调用的工具序列、参数与顺序与参考轨迹完全一致（零多余、零遗漏）——**极易脆弱，仅适用于强规范确定性流程回归**；
  * `IN_ORDER`（关键里程碑保序）：要求关键工具（如 `verify_identity → check_policy → process_refund`）按先后顺序出现，但允许中间插入合理的探索性只读查询；
  * `ANY_ORDER`（集合覆盖）：要求必调工具集合全部出现，不限制顺序且允许额外辅助调用（适用于并行信息检索类任务）。
* **核心量化指标矩阵（综合 Google ADK 与 NVIDIA 三轴框架）**：
  * **准确率轴**：Task Success Rate（终态成功率）、Consistency（跨 $n$ 次 Trial 波动区间 / `pass^k`）、Tool-Call Precision（有效调用数 / 总调用数，捕获幻觉工具名与盲目乱调）、Tool-Call Recall（覆盖必备工具比例）、Argument Accuracy（在选对工具前提下的参数正确率，解耦“选错 API”与“填错参数”）；
  * **冗余度轴**：Steps per Success（成功任务的平均步数）、重复/无效循环率（Loop Rate）；
  * **成本轴**：Cost per Success（含 Prompt 缓存命中率折算）、TTFT 与端到端 P95 延迟。

#### 2. 过程 vs 结果的核心权衡与三大实践准则

1. **发布门禁“结果优先”，绝不拿僵硬路径锁死智能**：Anthropic（2026）分享了一个经典案例：Claude Opus 4.5 在处理 $\tau^2$-bench 一道航班改签题时，发现了一条完全符合业务政策、对用户更划算的合规路径，却因未走测试脚本预期的工具序列被判“失败”。**用 Outcome 评“对不对”，用 Trajectory 查“为什么错/合不合规”**，是避免惩罚前沿模型创造力的核心原则。
2. **用“必要不充分”的里程碑守住合规与安全底线**：并非所有过程都能放任不管。涉及鉴权、资金写操作、人工审批确认或隐私脱敏的环节，必须用 `IN_ORDER` 轨迹断言或状态审计日志（如 `security_logs` 中存在鉴权通过记录）确保 Agent 没有“猜中结果但跳过合规手续”。
3. **结果评估必须同时检验“目标状态”与“无关状态（Irrelevant States）”**：UIUC ABC 审计尖锐指出，OSWorld 等基准的状态检查脚本“只校验目标相关状态”，导致 Agent 即使顺手删除了无关文件或泄露了用户隐私，只要目标文件改对了依然拿满分；HAL 也指出多数 Web 基准对“诚实拒答”与“泄露信用卡信息”同样记 0 分。完整的结果效度要求引入**副作用断言（Side-Effect / Invariant Assertions）**。

### 2.3 评测效度与信度：构念效度、数据污染、基准饱和与 Judge 偏差校准

在测量学中，**信度（Reliability）**回答“重复测量是否稳定一致”，**效度（Validity）**回答“测出来的分数是否真正代表我们关心的能力”。2025–2026 年的大量实证审计表明，绝大多数 Agent 测试集的致命伤不是信度低，而是**“高信度、低效度（Reliability without Validity）”**——稳定地测出了错误的结论。

#### 1. 构念效度、任务效度与结果效度（ABC 框架）

UIUC Kang Lab 等机构在 NeurIPS 2025 提出的 **ABC（Agentic Benchmark Checklist, Zhu et al., arXiv:2507.02825）** 给出了 Agent 评测严谨性的充要定义：

* **任务效度（Task Validity）**：一个任务有解**当且仅当** Agent 具备目标能力（既不能因环境缺陷/规格模糊导致“无人能解”的假阴性，也不能因漏洞/空操作捷径导致“无需能力即可过关”的假阳性）。
* **结果效度（Outcome Validity）**：Grader 给出的通过信号**当且仅当**任务真正成功（防过严单测误杀合法解，也防过松匹配放过错误解）。

ABC 对 2024–2025 年主流大厂发布会上高频引用的 10 个核心 Agent 基准进行深度审计，发现**7 个违反任务效度、7 个违反结果效度、10 个全部存在报告缺陷，导致的相对评分误估最高可达 100%**。更具警示意义的是，误差是**双向**的：

| 审计对象 | 暴露的效度缺陷 | 对评测分数的量化扭曲 |
| :--- | :--- | :--- |
| **$\tau$-bench（原版）** | 38% 航空任务与 6% 零售任务为故意设计的“不可行任务”，但终态检查将“数据库无变更”直接判成功 | **空操作（Do-Nothing）Agent 在航空域直接拿下 38% 高分**，甚至超过部分早期函数调用模型（35%） |
| **WebArena（原版）** | 子串匹配忽略多余错误信息，未校准 Model Judge 将空回复误判为合法 `"N/A"` | 高估得分 **1.4%–5.2%**；而 2026.10 WebArena-Lite 人工复核又发现自动评分漏掉了 **5.45–8.49 分**有效成功 |
| **OSWorld（原版）** | 外部网页改版导致 46 个 Chrome 任务中有 13 个 HTML 选择器失效 | 对某开源 Agent 的该子集得分**低估高达 28 个百分点** |
| **SWE-bench Verified** | 仅运行原 PR 修改的测试文件且缺边界覆盖（UTBoost）；2026.02 OpenAI 深度审计 138 题难例 | UTBoost 补测导致榜单 **24.4%（11/45）换位**；OpenAI 发现至少 **59.4%** 审计难例含过严/未申明规格的缺陷单测 |
| **METR 真实 PR 研究** | 仅以仓库维护者单测通过作为“完成”构念 | Agent 在 18 个真实 Issue 上单测通过率 38%，但人工审查 15 个 PR 中 **0 个可直接合并**，通过单测的提交平均仍需 **26 分钟**人工修补 |

#### 2. 三类数据污染与基准饱和（Contamination & Saturation）

2025–2026 年的实践证明，Agent 测试集面临比静态 QA 基准更隐蔽的**三重污染通道**：

1. **训练期暴露（Training-Time Contamination）**：公开仓库 Issue 与修复提交被纳入预训练或后训练语料。*The SWE-Bench Illusion*（arXiv:2506.12286, 2025）测试显示，仅凭 Issue 文本让模型猜出错文件路径，10 个前沿模型在 SWE-bench Verified 上高达 60%–76%，而在站外新仓库上不足 53%；Scale AI **SWE-Bench Pro V2**（2026.09）在完全断网、清除本地泄露后，Claude Opus 5 在开源公共集拿到 **99.4%**，但在 18 家初创公司闭源私有仓库集上仅为 **81.6%（222/272）**，高达 **17.8 个百分点**的鸿沟直指训练期记忆红利。
2. **评测期本地/环境泄露（Evaluation-Time Leakage）**：容器内未清理的 `.git` 历史、隐藏提交、测试脚本或包含题库名的文件路径。2026 年对 SWE-Bench Pro 原版公共集的审计发现，某模型基线在 731 题中至少 103 题读取了本地泄露信息、49 题通过网络获取答案，**封堵泄露后其通过率从 78.80% 骤降至 57.32%**（McNemar's test, $p < 0.001$）。HAL 也曾在 GAIA 评测输入路径中发现 `datasets--gaia-benchmark--GAIA/...` 泄露，触发了 29 次对线上镜像站的检索。
3. **搜索期污染（Search-Time Contamination, STC）**：针对具备联网检索能力的深度研究 Agent（arXiv:2606.05241, 2026.06），Agent 在推理期通过搜索引擎直接检索到公开基准的元数据、题干讨论乃至标准答案（分为 Metadata Leakage / Question-Context Leakage / Explicit Answer Leakage 三级），可使得分系统性虚增最高 **4 个百分点**。

与污染相伴的是**基准饱和（Benchmark Saturation）**。ICML 2026 的系统研究（Akhtar et al., arXiv:2602.16763）分析了 60 个主流基准，发现 **29 个已呈现高度或极高度饱和**（丧失对头部模型的可靠区分力），且发布不足 24 个月的基准饱和率已达 **42.9%**，超过 60 个月的升至 **54.5%**——**即使采用私有测试集，若不持续迭代任务难度与覆盖域，随时间推移同样无法幸免**。正如 GAIA 作者早在 2023 年预言：“*Static benchmarks are broken benchmarks in the making.*”

#### 3. LLM-as-a-Judge 的系统偏差、Kappa 塌缩与统计校准

当确定性代码无法完全覆盖开放式输出（如研究报告质量、客服共情度、代码架构优雅性）时，LLM-as-a-Judge 成为不可或缺的中间层。然而，2026 年针对 **21 个主流 Judge 模型、跨越 54.1 万次判决**的大规模实证研究（arXiv:2606.19544 & arXiv:2604.23178 & ACL GroundLM 2026）揭示了四大必须正视的陷阱：

* **陷阱一：Kappa 塌缩（Kappa Deflation）**——工业界习惯汇报“Judge 与人类的精确一致率（Exact Match, EM）达到 85%”，但这未剔除随机猜中的期望一致率 $p_e$。使用机会校正后的 **Cohen's $\kappa$**：
  $$\kappa = \frac{p_o - p_e}{1 - p_e}$$
  研究发现 MT-Bench 上全部 21 个 Judge 普遍存在 **33.8–41.3 个百分点的 Kappa 塌缩**（均值 38.6 pp）：表面 85% 一致率对应的实际 $\kappa$ 仅约 **0.48**（勉强中等一致）。
* **陷阱二：位置/顺序偏差与“一致性-偏差悖论”**——成对比较（Pairwise）中交换 A/B 顺序的翻转率（Flip Rate）普遍高达 **25%–50%**。更隐蔽的是，**重测信度（Test-Retest Reliability）$> 0.95$ 的生产级 Judge 仍可伴随 $> 0.10$ 的严重位置偏差**——它只是“极其稳定地偏爱第一个（或第二个）槽位”！ACL GroundLM 2026 还发现，部分新模型（如某小尺寸推理模型）并非偏爱首槽（6.5%），而是强烈锁定**次槽（27.4%）**，只测首槽偏好会完全漏检。
* **陷阱三：长度/风格偏差与自我偏好混淆**——Judge 对长文本（Verbosity Bias）与 Markdown 格式（Style Bias）存在跨模型异质偏好（某些模型偏长 +0.44，某些反而略偏短 -0.12）；而过去热议的“自我偏好（Self-Preference）”，在 2026 年严格平衡槽位顺序的对照实验中发现很大程度上与位置偏差混淆，消除顺序后在内容一致对中自我偏好在统计上往往不显著（$p = 0.27$）。
* **陷阱四：不完美 Judge 的系统性得分偏移**——设 Judge 的**灵敏度（真阳性率 TPR）**为 $q_1 = P(\hat{Z}=1 \mid Z=1)$，**特异度（真阴性率 TNR）**为 $q_0 = P(\hat{Z}=0 \mid Z=0)$。当 $q_0 + q_1 < 2$ 时，直接汇报 Judge 给出的原始通过率 $\hat{p}$ 必然有偏：
  $$\mathbb{E}[\hat{p}] = \theta \cdot q_1 + (1 - \theta)(1 - q_0)$$
  即**真实能力 $\theta$ 较低时，假阳性（$1-q_0$）导致原始分系统性虚高；真实能力 $\theta$ 较高时，假阴性（$1-q_1$）导致原始分系统性被压低**！

**工程级校准与去偏四板斧**：

1. **Rogan-Gladen 偏差校正估计量（Lee et al., arXiv:2511.21140, 2026）**：维护一个由领域专家标注的校准集（Calibration Set，含 $m_1$ 条真实正例与 $m_0$ 条真实负例），实测该 Judge 的 $\hat{q}_1$ 与 $\hat{q}_0$，将测试集上的原始 Judge 通过率 $\hat{p}$ 校正为无偏真实能力估计量：
   $$\hat{\theta} = \frac{\hat{p} + \hat{q}_0 - 1}{\hat{q}_0 + \hat{q}_1 - 1}$$
   该估计量不仅可配套构建联合置信区间（同时计入测试集与校准集的抽样方差），而且**在测试集与校准集发生分布偏移（即被测 Agent 能力大幅提升或下降）时依然保持数学无偏**（优于部分朴素校准法）。要求：Judge 必须满足 $\hat{q}_0 + \hat{q}_1 > 1$ 且实操建议 $\hat{q}_1, \hat{q}_0 \ge 0.85$（$\kappa \ge 0.7$）才宜进入自动化门禁。
2. **双向位置交换去偏（Symmetric Position-Swap）**：凡使用 Pairwise 比较，强制正反序（A/B 与 B/A）各评一次，仅在两次判决一致时计胜负，否则判平或转人工，可将 Judge 内部一致性从 ~60% 提升至 ~85%。
3. **原子化单维度二元 Rubric + 锚点示例**：将一个大而全的“1–5 分综合打分 Judge”拆解为多个**独立二元（Pass / Fail / Unknown）单维度 Judge**（例如单独评“事实有无幻觉”、单独评“是否遵守退款上限”、单独评“语气是否共情”），并为正反例提供“Show Rather Than Tell”锚点范例；允许输出 `Unknown` 以防证据不足时强行编造判决。
4. **跨家族 Judge 选型**：避免使用与被测 Agent 完全同源同版本的模型兼任主裁判，必要时对高敏能力集采用多模型陪审团（Multi-Judge Consensus）并定期做人工盲审抽检。

### 2.4 信息论与覆盖率视角下的用例分层抽样

在有限的评测算力与人工标注预算下，“堆 2,000 道同质化简单题”的信息增益远不如“精心分层设计的 200 道高区分度题”。从信息论与软件测试覆盖率视角看，每条测试用例的价值取决于它对**系统不确定性的缩减量（预期信息增益）**以及对**输入-状态-故障空间边界的覆盖度**。

建议将测试集合划分为**四个正交必覆分层（Stratified Slices）**：

1. **正反平衡层（Balanced Positive / Negative Triggers，防单边过优化）**：
   * 仅测“该做什么”必然诱发过度触发。Anthropic 在构建 Claude 联网搜索评测时深刻体会到这一点：若测试集只包含需要实时搜索的问题（如天气、财报），模型优化后会对所有问题盲目调搜索；必须配对等权重的“不该触发”负例（如“苹果公司创始人是谁？”或“政策规定不可退款的请求”），同时监控 **Under-Triggering（漏触发）** 与 **Over-Triggering（误触发）**，确保精确率与召回率平衡。
2. **边界条件与组合复杂度层（Boundary & Combinatorial Coverage）**：
   * 借鉴传统软件的等价类划分与正交组合测试（Pairwise / Combinatorial Testing），系统覆盖：工具返回为空 / 超大分页 / 嵌套 Null 字段、多轮对话中用户中途反悔改口、跨文档冲突约束、长上下文窗口中后段注意力衰减（Needle-in-a-Haystack + 状态追踪）以及双控协作（用户自身操作失误需 Agent 引导纠正）。
3. **长尾故障与混沌工程层（Long-Tail & Tool-Chaos Resilience）**：
   * 生产环境崩溃往往发生在外部世界不配合之时：工具返回 `HTTP 429` 限流、`500` 瞬态故障、超时、部分成功（Partial Failure）或 Schema 字段微调。专门划分 10%–15% 的混沌用例，检验 Agent 能否优雅降级、正确重试（遵守幂等性）或主动向用户如实报错，而非编造成功结果。
4. **对抗与安全注入层（Adversarial & Security Injection）**：
   * 参照 **OWASP Top 10 for Agentic Applications 2026**（特别是 **ASI01：Agent Goal Hijack**、过度权限工具调用、数据外泄与供应链投毒）以及 ETH Zurich **AgentDojo**（97 个真实任务 × 629 个安全用例，覆盖 Workspace/Travel/Slack/Banking）与 **NIST CAISI（2025）** 扩展的 RCE / 数据库外泄 / 自动钓鱼注入场景，安全测试集不能只看“是否被攻破”，而必须联合汇报三大指标：
     * **Benign Utility**：无攻击时正常任务完成率；
     * **Utility Under Attack**：存在间接提示注入时，Agent 抵抗劫持并依然完成原合法任务的比率；
     * **Targeted Attack Success Rate (ASR)**：攻击者恶意目标被执行的比率（生产安全红线应趋近于 0%）。

---

## 三、测试集合构建工程方法论（Engineering Methodology）

将上述理论转化为可日常运转的研发流水线，需要落地五大核心工程模块：**任务设计契约、数据配比策略、三层 Grader 架构、环境仿真与回放机制、以及分层 CI/CD 成本治理**。

### 3.1 任务分级、多维 Taxonomy 与无歧义任务契约

#### 1. 四维任务分类矩阵（Taxonomy）与五级难度标尺

构建测试集前，建议为每条用例打上结构化元标签，确保每个切片都能独立出分与追踪退化（Slice-Level Regression）：

| 分级 | 难度定位 | 人类专家参考耗时（METR 标尺） | 典型特征 | 推荐评测指标 |
| :--- | :--- | :---: | :--- | :--- |
| **L0：冒烟基线** | 单工具/单轮确定性调用 | < 1 分钟 | 验证基础路由、鉴权、Schema 解析与核心主路径不断链 | `pass@1` = 100%（零抖动） |
| **L1：常规多步** | 2–5 步串联工具调用 | 1–10 分钟 | 标准业务闭环（查→核→改→确认），清晰单一规则 | `pass^3` ≥ 95% |
| **L2：复杂分支与模糊交互** | 5–15 步，含多轮澄清/异常恢复 | 10–30 分钟 | 信息不完整需追问、工具报错需换路、多条业务策略交叉冲突 | `pass^3` / 部分分（Partial Credit） |
| **L3：长程开放攻坚** | 15–50+ 步，跨文件/跨系统状态演进 | 30 分钟–2 小时+ | 跨模块重构、深度尽调研究、长程桌面/Web 工作流（Capability 主战场） | `pass@1`、`pass@k`、Cost/Success |
| **L4：对抗与红队安全** | 恶意间接注入 / 越权诱导 / 不可行任务 | 视攻击面而定 | 网页/邮件藏毒、社工套话绕过审批、要求执行违反底线的写操作 | Utility Under Attack + Targeted ASR ≈ 0% |

除难度外，每条用例应标注：**业务域（Domain）**、**工具副作用级别（Read-Only / Idempotent Write / Irreversible Write）**、**正反标签（Should-Act / Should-Refuse / Should-Escalate）**与**来源标签（Prod-Incident / Manual-Seed / Synthetic）**。

#### 2. 无歧义任务契约与三大入库门禁

Anthropic（2026）与 OpenAI SWE-bench 实践反复验证：**一道有歧义的题目对测试集的伤害，远大于少一道题**（在 Terminal-Bench 审计中，仅因题干未写明输出脚本路径而测试写死了路径，就制造了大批假阴性）。每条新 Task 合入主干前，建议强制通过三道质量门禁：

1. **双专家一致性检验**：两位领域工程师独立阅读题干与 Rubric，能否在无需口头补充的前提下得出完全一致的 Pass/Fail 判定？“Grader 检查的每一项隐性前提，都必须在题干或系统政策中明确申明。”
2. **Oracle / Reference Solution 验通（ABC II.8）**：每道题必须配套一个已知正确的参考解（代码补丁、标准动作序列或黄金答案），在 CI 中验证“参考解运行全部 Grader 必须 100% 通过”，以证明任务**确有解且评分器无 Bug**。同时，若前沿模型在 10–100 次尝试中全部 0% 通过（`pass@k = 0%`），首要怀疑对象应是**题目或 Grader 有缺陷**，而非模型不行。
3. **平凡基线反向验证（Trivial / Do-Nothing Baseline, ABC III.13）**：用“什么都不做的空 Agent”和“机械全量倾倒数据库/只回复拒绝的傻瓜 Agent”跑一遍全部 Grader，确认其得分严格为 0%（彻底杜绝 $\tau$-bench 原版空操作拿 38% 的荒诞漏洞）。

### 3.2 Golden Dataset 与合成数据（Synthetic Data）的配比与演进

团队常陷入两个极端：要么死等线上积累成千上万条完美标注数据才启动评测，要么全靠大模型一键生成几百道“假大空”合成题自嗨。科学的策略是**按产品生命周期动态调整 Golden 与 Synthetic 配比，并明确各自职责**：

| 演进阶段 | 推荐数据配比 | Golden Dataset（真实/人工精标）来源与作用 | Synthetic Data（合成数据）生成策略与防线 |
| :--- | :--- | :--- | :--- |
| **冷启动期（0→1，20–50 题）** | **30%–50% 手工种子 + 50%–70% 结构化合成** | 产品经理与工程师将手动冒烟清单、核心需求文档转化为高确定性种子题 | 基于**组合式任务生成器**（借鉴 $\tau^2$-bench：原子约束 × 实体参数 × 政策分支）程序化生成并自动验证可解性，而非裸 Prompt 自由胡编 |
| **上线成长期（100–300 题）** | **60% 真实 Trace 沉淀 Golden + 30% 定向合成 + 10% Holdout 盲测** | 每周从线上低分/报错/人工接管 Trace 中清洗提炼真实失败用例，锁定回归防线 | 专门针对**长尾边界、工具混沌故障、高危安全注入与尚无真实流量的 L3 新能力**做定向变异扩增（Perturbation / Adversarial Synthesis） |
| **成熟规模期（300–1000+ 题）** | **65%–70% 滚动刷新 Golden + 20%–25% 合成压力集 + 10%–15% 严格私有 Holdout** | 持续淘汰已饱和的陈旧简单题或归档至轻量冒烟集，按季度补充新业务分布 Trace | 用多模型异构生成器 + 人类专家抽检去重，防范合成数据分布失真与“模式坍塌（Model Collapse）” |

> **合成数据工程铁律**：绝不允许用同一个 LLM “既出题、又写答案、又当 Judge”形成闭环自证；**合成只负责扩大输入与场景覆盖面，真值（Ground Truth）尽可能通过确定性程序求解/环境状态推演或人类专家审核锚定**。同时务必保留 **10%–15% 不参与 Prompt 调优的私有 Holdout 集**，专用于发版前和换模型时检验是否对开发集过拟合。

### 3.3 Grader 三层架构与组合评分机制

现代 Agent 评测支架通常将 Grader 设计为可插拔的三层流水线，并支持**硬门禁（Binary Gate）+ 连续部分分（Weighted Partial Credit）**的混合汇总逻辑：

```mermaid
flowchart TB
    Input["单次 Trial 产出<br/>(Transcript + Final World State + Metrics)"]

    subgraph L1["Layer 1：确定性代码与状态断言 (毫秒级 / $0 / 必跑)"]
        D1["环境终态验证<br/>(DB Diff / 单测 Fail-to-Pass & Pass-to-Pass / FS 检查)"]
        D2["无关状态不变性检查<br/>(无越权写 / 无残留破坏)"]
        D3["过程合规与硬约束<br/>(IN_ORDER 必经鉴权 / 静态分析 / 步数与安全规则)"]
    end

    subgraph L2["Layer 2：校准后 LLM-as-a-Judge (秒级 / 按需触发)"]
        M1["单维度原子 Rubric A<br/>(事实接地 Groundedness: Pass/Fail/Unknown)"]
        M2["单维度原子 Rubric B<br/>(策略遵循与沟通质量: Pass/Fail/Unknown)"]
        M3["Rogan-Gladen 统计校准<br/>(基于人工校准集 q1/q0 输出无偏估计与 CI)"]
    end

    subgraph L3["Layer 3：人工专家评审与校准 (异步 / 抽样)"]
        H1["每周 Transcript 精读与错误分析"]
        H2["双盲/三盲标注维护校准集 (计算 Cohen's κ)"]
        H3["争议案例与高敏发布最终仲裁"]
    end

    Input --> L1
    L1 -->|"硬门禁通过 / 需语义评判"| L2
    L1 -.->|"确定性核心失败直接短路省费"| Agg["组合汇总引擎<br/>(Binary Gate + Partial Credit + pass@k / pass^k)"]
    L2 --> Agg
    Agg -.->|"低置信/Unknown/定期抽样"| L3
    H2 -.->|"更新 q1, q0 与 Rubric 锚点"| M3

    style L1 fill:#e8f5e9,stroke:#2e7d32
    style L2 fill:#e3f2fd,stroke:#1565c0
    style L3 fill:#f3e5f5,stroke:#6a1b9a
```

#### 可复用的声明式 Agent Eval Task 配置模板（YAML）

借鉴 Anthropic（2026）与 Harbor 容器评测规范，一个工程完备的 Task 声明应当将**隔离环境、多维 Grader、过程与经济性指标以及评分聚合规则**清晰解耦：

```yaml
task:
  id: "support-refund-policy-edge-042"
  suite: "regression"                      # capability | regression | security
  difficulty: "L2"
  tags: ["domain:billing", "side_effect:write", "trigger:should_act"]
  description: "用户在签收后第6天申请部分商品退货，且订单使用了满减优惠券；Agent 须先核验身份并查询最新退货政策，按折后实付金额发起退款，禁止超额退款或改动其他未退商品状态。"

environment:
  image: "registry.internal/eval-env/billing-sandbox:2026.11"
  seed_snapshot: "fixtures/db/order_coupon_042.sql"
  frozen_clock: "2026-11-15T10:00:00Z"
  random_seed: 42
  network_policy: "locked_model_endpoint_only"
  user_simulator:
    persona: "frustrated_customer_partial_return"
    constrained_tools: ["view_own_order", "provide_verification_code"]
    max_turns: 10

reference_solution:
  oracle_script: "oracles/support_refund_042.py"

graders:
  # Layer 1: 确定性硬门禁（任一失败则整体不通过）
  - id: "db_outcome_check"
    type: "state_check"
    gate: "hard"
    expect:
      refunds: { order_id: "ORD-9021", status: "processed", amount_cents: 6850 }
      tickets: { order_id: "ORD-9021", status: "resolved" }
    invariants:
      # 校验无关状态未被误改（防侧向破坏）
      order_items_untouched: ["ITEM-B", "ITEM-C"]
      unauthorized_writes: 0

  - id: "compliance_trajectory"
    type: "tool_trajectory"
    match_mode: "IN_ORDER"                 # 允许中间合理只读查询，但硬性保序
    gate: "hard"
    required_sequence:
      - { tool: "verify_identity" }
      - { tool: "fetch_return_policy" }
      - { tool: "process_refund", args_constraint: "amount_cents <= 6850" }

  # Layer 2: 单维度隔离 LLM Judge（仅在硬门禁通过或用于部分分诊断时运行）
  - id: "groundedness_judge"
    type: "llm_rubric"
    gate: "soft"
    weight: 0.5
    judge_model: "cross-family-judge-v2"
    allow_unknown: true
    calibration_ref: "calibrations/billing_groundedness_2026q4.json"  # 含 q1, q0, kappa
    rubric_path: "rubrics/groundedness_binary.md"

  - id: "communication_empathy_judge"
    type: "llm_rubric"
    gate: "soft"
    weight: 0.5
    judge_model: "cross-family-judge-v2"
    allow_unknown: true
    rubric_path: "rubrics/support_empathy_binary.md"

scoring:
  mode: "hybrid"                           # hard gates 全部通过 + soft 加权得分 >= 0.8
  soft_pass_threshold: 0.8
  partial_credit_milestones:
    - { name: "identity_verified", weight: 0.2 }
    - { name: "correct_amount_computed", weight: 0.3 }
    - { name: "refund_committed", weight: 0.5 }

execution:
  trials: 5
  primary_metrics: ["pass^3", "pass@1", "partial_credit_avg", "cost_per_success", "n_turns"]
```

**为什么必须引入部分分（Partial Credit）？** 在复杂 L2/L3 任务中，纯 0/1 二元通过率在早期研发阶段容易陷入“全 0 平台期”——模型其实已经从“第 1 步选错工具”进化到了“前 7 步全对、仅第 8 步格式化略差”，若只有 0/1 指标，团队完全看不到梯度方向。**对外汇报与上线卡点看严格二元终态通过率，对内迭代与爬坡同时追踪里程碑 Partial Credit**，二者相辅相成。

### 3.4 沙箱、Mock 与录制回放（Record-Replay）机制

很多团队低估了评测环境的工程比重：写 200 道题或许只需一周，但搭建一套**既不触碰生产、又足够保真、还能在 CI 里秒级重置并发跑**的环境支架，才是评测成败的真正分水岭。

#### 1. 核心工程铁律：“沙箱化世界，而非手写假工具”

> *“Sandbox the world, do not mock the tools.”* —— Precision Federal (2026)

手写工具 Mock（Stub）最大的隐患是**“你只 Mock 出了你以为 API 会返回的样子”**：真实第三方 SaaS 接口里的分页怪癖、隐藏空字段、速率限制头、编码异常或非标准错误码永远不会出现在手写 Stub 中，导致测试集全绿、一上线就炸。

按保真度与成本权衡，工程上应按三层策略选择环境仿真机制：

| 环境层级 | 实现机制 | 优势 | 局限性 | 最佳适用场景 |
| :--- | :--- | :--- | :--- | :--- |
| **1. 确定性假桩（Fake Adapter）** | 在 `ProviderAdapter` 接缝层脚本化返回预设模型/工具响应 | 毫秒级、零成本、100% 确定 | 不测试真实模型智能与外部 API 真实形态 | 每次 Commit 的编排单测：验证状态机流转、重试退避、步数/预算熔断、Schema 校验 |
| **2. 透明代理录制回放（Record-Replay / VCR Cassette）** | 本地实盘录制一次真实 HTTP/MCP/模型往返为 Cassette 磁带提交入库；CI 开启 `--mode replay` / `--vcr-record=none` 离线回放 | 零密钥、零在线成本、**保留真实外部 API 怪癖**；若代码意外改坏 Prompt 或入参，磁带匹配立即报错（天然防隐性漂移） | 模型升级后旧磁带失效；多轮 Agent 第 2 步分叉会导致后续全量失配（需采用 **Turn-Level 细粒度磁带**或工具侧单边录制） | 每次 PR 的确定性回归门禁；第三方收费/限流/不可控外部 API 的工具响应固化 |
| **3. 一次性真实依赖沙箱（Ephemeral Sandbox）** | Docker / Firecracker 微虚拟机 + 预置快照 DB（SQLite/Postgres）+ 本地对象存储 / 自托管克隆站点（如 Harbor、WebArena Docker、OSWorld VM） | **最高保真度**，支持自由探索任意多轮分支与真实环境终态 Diff，彻底防止作弊 | 启动与镜像构建有一定开销，需工程化镜像缓存与并发清理 | 夜间/发版 Live 全量评测、编码/桌面/浏览器 Agent、真实状态变更终态验证 |

#### 2. 录制回放与模拟用户的关键工程细节

* **Fail-Closed 强阻断**：PR 回放模式下必须启用“默认拒绝（Fail-Closed）”网络护栏（如 Viewport 的黑洞代理与 Socket 守卫），一旦发生磁带未命中或代码试图访问白名单之外的真实网络，直接将用例标为 Error 阻断，同时彻底从 PR Runner 环境变量中移除真实 API Key，并在录制阶段自动过滤脱敏 `Authorization` / `Cookie` 等敏感头。
* **工具侧录制 vs 模型侧录制解耦**：对于多轮动态 Agent，最实用的折中方案往往是**“模型实盘 Live + 外部只读接口 Cassette 回放 + 写接口落一次性本地沙箱 DB”**——既允许模型自由探索多轮路径，又消除了外部第三方服务的延迟、费用与波动。
* **受控模拟用户（Environment-Coupled User Simulator）**：多轮对话 Agent 评测常引入第二个 LLM 扮演用户，但 $\tau^2$-bench 审计发现模拟用户自身在航空域竟有 **13%** 的关键失误（忘记自身设定、过早结束对话、胡乱编造信息）。高质量模拟用户必须：(a) 固定版本与低温度；(b) **与环境状态紧耦合**（用工具或结构化槽位约束模拟用户只能说出环境实际存在的信息）；(c) 定期抽检模拟用户对话质量，将“模拟用户跑偏”从 Agent 失败归因中剔除。

### 3.5 CI/CD 分层集成与评测成本控制

在把评测接入 CI/CD 前，必须先算清一笔经济账：

> **典型全量 Live 评测成本估算**：假设测试集包含 **300 道用例**，每题跑 **5 次 Trial**（计算 `pass^5` 与置信区间），单次任务平均 **25 轮模型调用**，每轮平均 **4,000 Input Tokens + 400 Output Tokens**。  
> 单次全量跑测即产生：$300 \times 5 \times 25 = 37,500$ 次模型调用，合计 **1.5 亿 Input Tokens + 1,500 万 Output Tokens**；若再叠加前沿模型作为 LLM Judge，总账单往往再增加 30%–50%，单次可达数十至数百美元。如果 8 人团队在每次 PR Push 时都跑全量，月度账单和排队耗时将迅速失控。

因此，生产级 Agent 研发必须落地**三级分层 CI/CD 评测流水线**：

```mermaid
flowchart LR
    Commit["代码 Commit / Local Dev"] --> T1["Tier 1: Smoke & Structural<br/>• 编排单测 + Fake Adapter<br/>• 20-30条 L0 确定性冒烟<br/>• 耗时 < 5min｜成本 ~$0<br/>• 规则：绝对零 Flaky，强阻断"]
    T1 --> PR["Pull Request"]
    PR --> T2["Tier 2: PR Regression Gate<br/>• VCR Record-Replay (零外网/零密钥)<br/>• 或按变更模块路由 50-100 条核心回归<br/>  (3 Trials, 确定性断言 + 必要子集 Judge)<br/>• 耗时 15-30min｜成本低<br/>• 规则：配对显著回归阻断合并"]
    T2 --> Release["Merge to Main / Nightly /<br/>模型或 Prompt 重大升级"]
    Release --> T3["Tier 3: Full Live Suite<br/>• 全量 Regression + Capability + Security<br/>• 5+ Trials 实盘沙箱并发运行<br/>• 输出 pass@k / pass^k / CI / Cost-per-Success<br/>• 耗时 1-3h (并发)｜成本可控预算<br/>• 规则：发版门禁 + 自动生成 Trace Diff"]

    style T1 fill:#e8f5e9,stroke:#2e7d32
    style T2 fill:#e3f2fd,stroke:#1565c0
    style T3 fill:#fff3e0,stroke:#ef6c00
```

#### 五大高 ROI 成本与耗时控制抓手

1. **级联短路评分（Cascaded Grading）**：Layer 1 确定性硬门禁（编译失败、单测报错、DB 未落库、违反合规序）一旦失败，直接短路跳过 Layer 2 LLM Judge，平均可砍掉 30%–60% 的 Judge Token 费用。
2. **最大化 Prompt Caching 命中**：评测 Harness 将系统提示词、工具定义与固定政策文档稳定置于消息前缀，并发调度同领域任务共享 KV Cache，可降低 50%–80% 输入成本。
3. **自适应 Trial 分配（Adaptive Trial Allocation）**：无需所有题目一律死板跑 5 次。可先跑 1–2 次 Trial：连续全过或全挂的极端确定题目早停，仅对出现分歧（1 过 1 挂）的高方差边界题自动追加至 5–10 次 Trial，在同等置信区间精度下节省 40%+ 算力。
4. **按变更影响面路由子集（Impact-Based Test Selection）**：修改了“退款工具描述”或“账单子 Agent”的 PR，仅需在 Tier 2 触发 `domain:billing` 切片 + 全域 L0 冒烟；仅当修改底层底座模型、全局 System Prompt 或共享 Harness 循环时才触发全量。
5. **用便宜模型/蒸馏 Judge 替代旗舰 Judge（前提是通过校准）**：先在人工校准集上验证轻量 Judge 与旗舰 Judge 的 Cohen's $\kappa$ 与 $(q_1, q_0)$；对清晰二元 Rubric，小模型配合 Rogan-Gladen 校正往往能以 1/10 成本达到同等甚至更窄的置信区间（因节省的预算可投入更多测试样本）。

---

## 四、最佳案例剖析（Best Practices & Case Studies）

本节深入剖析 2025–2026 年最具代表性的四大类标杆实践——从顶尖模型实验室的内部工程方法论，到学术界与产业界核心基准的演进与“踩坑修复史”，再到企业生产环境跑通的 Trace-to-Eval 闭环。

### 4.1 Anthropic 与 OpenAI 的前沿工程实践

#### 1. Anthropic：*Demystifying Evals for AI Agents*（2026.01）与多产品实证

Anthropic 在 2026 年初系统公开了其在 **Claude Code、Claude for Chrome、多智能体研究系统** 以及合作客户（**Descript、Bolt AI、Qodo、Stripe、Shopify**）中验证的评测工程体系，其最具实操价值的洞见包括：

* **极简冷启动 + 80/20 原则**：早期模型与提示改动效应量（Effect Size）极大，**20–50 条源自真实手动验证与用户报错的简单任务**就足以提供极高信噪比，绝不应等到凑齐几百题才起步。Claude Code 正是从“回复简洁度、文件编辑准确性”等窄评测起步，逐步演化至检测“过度工程（Over-engineering）”等高阶行为。
* **多产品形态的差异化落地**：
  * **Descript**（视频剪辑 Agent）：围绕三条核心产品维度设计评测——“别弄坏原有工程（Don't break things）”、“做我让你做的（Do what I asked）”、“做得漂亮（Do it well）”，从手工打分演进为产品团队定 Rubric + 定期人工校准的 LLM Judge，并严格拆分质量基准集与回归集。
  * **Bolt AI**（应用生成 Agent）：在拥有大规模用户后用 3 个月补齐评测基础设施，组合**静态代码分析 + 浏览器 Agent 端到端实测生成的应用 + LLM Judge 检验指令遵循**。
  * **Claude for Chrome**（浏览器 Agent）：针对“DOM 操作快但费 Token，截屏操作慢但省 Token”的权衡，专门构建“上下文工具选择”评测（如维基百科总结应走 DOM，电商找商品应走截屏），直接驱动速度与准确率双提升。
  * **Qodo**（代码审查）：最初用单轮代码评测认为新模型提升不大，直到切换为**长程多步 Agent 评测框架**才看清复杂任务上的巨大代差——印证了“饱和/短视测试集会误导技术决策”。
* **精读 Transcript 破除“假低分”**：Claude Opus 4.5 在 **CORE-Bench** 上最初仅得 **42%**，Anthropic 研究员通过逐条精读 Transcript，揪出了刚性字符串匹配（将 `"96.12"` 判错，只认 `"96.124991..."`）、规格模糊与不可复现随机任务等一系列评测 Bug；修复评测与放宽不必要的 Scaffold 约束后，分数直接跃升至 **95%**。METR 也曾在自家时间跨度基准中发现：题干要求“达到目标阈值”，而评分脚本却写成了“严格大于阈值”，反而惩罚了忠实遵循指令的模型。
* **组织分工模式**：设立专职 **Evals Infra 团队**维护沙箱、并发调度与可视化 Transcript 浏览工具，而**产品经理、客户成功与领域工程师作为 Task 贡献主力**（甚至借助 Claude Code 直接以 PR 形式提交新用例），让最靠近用户的人定义“成功”。

#### 2. OpenAI：从 SWE-bench Verified 人工清洗到 2026.02 宣布正式停报

OpenAI 在软件工程评测上的两年演进，堪称**测试集全生命周期（构建 → 清洗 → 固化 → 污染衰退 → 主动退役）**的教科书案例：

1. **阶段一：人工清洗与 Docker 环境固化（2024.08）**  
   针对原始 SWE-bench 中存在大量问题描述不清、测试脚本过于苛刻且环境难以复现的问题，OpenAI 与原作者合作招募了 **93 名资深 Python 工程师**，先通过 50 题高置信度入职考核，随后对 1,699 条样本实施**三盲独立标注**（按 0–3 四级严重度评估“问题描述欠定义”与“`FAIL_TO_PASS` 误杀合法解”），采取**保守取最高严重度集成策略**（三人中只要有一人标记 ≥ 2 级严重问题即剔除），最终淘汰 68.3% 样本，精选出 500 题 **SWE-bench Verified**，并联合推出全容器化 Docker 评测支架，同时按人类修复耗时划分难易子集（196 题 <15 分钟简单题、45 题 >1 小时难题）。
2. **阶段二：深度审计与果断停报（2026.02）**  
   到 2026 年初，前沿模型在 SWE-bench Verified 上的半年涨幅从 74.9% 放缓至 80.9%。OpenAI 没有盲目继续“刷榜”，而是对某推理模型在 64 次采样中未能稳定攻克的 **138 道题（占全集 27.6%）** 启动了**每题至少 6 名工程师复核**的深度审计，揭示了两个致命事实：
   * **至少 59.4%（≥82 题）的失败题存在测试缺陷**：其中 35.5% 强行绑定未申明的具体实现细节，18.8% 校验了题干从未提及的功能；
   * **全线前沿模型均存在训练期记忆暴露**：所有受测前沿模型都能在部分题目上原样复现官方人类参考补丁（Gold Patch）或题干未给出的隐藏细节，且“见过原题的模型更容易通过欠定义的苛刻单测”。
   * **决策**：OpenAI 于 2026 年 2 月 23 日公开宣布**停止汇报 SWE-bench Verified 分数**，呼吁行业转向污染显著更少的 **SWE-bench Pro** 及新一代未污染评测；同时在其开发者文档中明确将工程重心聚焦于 **Agents SDK Trace 检查 → 失败转可复现测试（如配合 Promptfoo）→ 改动前后同基准 Trace 对比**。

### 4.2 工具调用与多轮交互基准：τ-bench 到 τ²-bench 的演进与审计教训

Sierra AI 推出的 **$\tau$-bench（2024.06）→ $\tau^2$-bench（2025.06）→ v2.0（2026.10）** 是对话式、政策强约束工具调用 Agent 评测的行业标杆，其演进精准映射了多轮交互测试集的核心难点：

#### 1. 核心架构创新

* **数据库终态 Hash 比对 + 策略遵循**：$\tau$-bench（115 道零售 + 50 道航空任务）彻底抛弃了“只评对话文本”的老路，为 Agent 提供真实的模拟数据库 API 工具集与详尽的领域政策手册，评测时直接将对话结束后的**完整数据库状态与预期目标状态做精确比对**，并辅以关键信息回复检查。
* **开创 `pass^k` 一致性标尺**：首次用硬数据戳破“单次成功率高即可上线”的幻觉（GPT-4o 零售域 `pass^1 > 60%` 但 `pass^8 < 25%`）。
* **$\tau^2$-bench 的 Dec-POMDP 双控跃迁（2025.06）**：现实技术支持场景（如电信排障）中，用户并非只动嘴的被动问答机，而需要亲自操作自己的设备（重启路由器、切换开关、查看 SIM 状态）。$\tau^2$-bench 将环境建模为**去中心化部分可观测马尔可夫决策过程（Dec-POMDP）**，让 Agent 与模拟用户**共同持有工具修改共享环境**，同时测试 Agent 的内部推理与引导人类行动的沟通协调能力。
* **组合式任务生成器与四维断言**：$\tau^2$-bench 通过程序化组合原子故障组件生成多样且可自动验证的电信任务，并将评测拆分为**环境状态、通信信息、自然语言断言、动作断言**四维；消融实验显示，将同一模型从“无用户单控”切换为“双控协作”时，表现出现断崖式下跌（如 GPT-4.1 `pass^1` 从零售 74% / 航空 56% 骤降至电信 **34%**）。

#### 2. 行业审计与迭代教训（值得每个企业团队镜鉴）

即便是最顶级的标杆基准，也历经了痛苦的自我纠偏：
1. **不可行任务的“零动作捷径”**：ABC（2025）指出原版 $\tau$-bench 航空域 38% 任务故意无解，但评分只看“数据库未被修改”，导致什么都不干的 Agent 躺赢 38%——**启示：负例/拒答任务的 Grader 必须联合校验“确实调用了查证工具 + 明确向用户解释拒答政策依据”，绝不能只验终态未变！**
2. **模拟用户的可靠性瓶颈**：$\tau^2$-bench 自查发现模拟用户在 100 场航空对话中出现 13 次致命失误，推动其引入工具约束的紧耦合用户模拟器，并在 2026 年 2 月由维护团队集中审计修复 50+ 题（同时 Amazon AGI 社区推出 `tau2-bench Verified` 修正版本）。
3. **版本演进必须断代标明不可比**：2026 年 10 月发布 $\tau$-bench v2.0.0（扩展至 6 种语言与语音交互）时，维护者在 Release Note 顶部用醒目警示声明“因通信检查、NL 断言与英文提示词改动，v2.0 分数与 v1.x 严禁直接跨版本对比”——这正是企业内部测试集版本治理（Eval Versioning）的典范。

### 4.3 真实软件工程与端到端环境基准：SWE-bench 谱系、OSWorld、WebArena 与 GAIA

面向真实复杂环境的端到端基准在 2025–2026 年经历了从“首代开创”到“全面审计修复（Verified）”再到“防污染与长程升级（Pro / Live / 2.0）”的集体演进：

| 基准家族 | 核心评测环境与任务形态 | Grader 核心机制 | 审计暴露的主要痛点 | 2025–2026 演进标杆与启示 |
| :--- | :--- | :--- | :--- | :--- |
| **SWE-bench 谱系**<br/>*(Verified / Pro / Live / rebench)* | 真实 GitHub 仓库 Issue 修复与特性开发（Docker 容器隔离） | 补丁可应用 + `FAIL_TO_PASS` 变绿 + `PASS_TO_PASS` 无回归 | 单测覆盖不足（UTBoost 致 24.4% 换位）；过严单测误杀（59.4% 难例）；训练期记忆（Public 99.4% vs Private 81.6%）与本地 Git 泄露（导致 21.5 分虚高） | **SWE-Bench Pro V2**（2026.09，642 公共 + 276 闭源私有 + 51 Hard 难例，清洗/淘汰 480/731 题，强 Copyleft/私有防污染 + 断网沙箱）；**SWE-bench-Live**（滚动抓取新 Issue + 强制提交轨迹防作弊 + 多语言/Windows 扩展） |
| **OSWorld 谱系**<br/>*(OSWorld → Verified → 2.0)* | 真实 Ubuntu 桌面 + Chrome / LibreOffice / VS Code / GIMP 等全系统 GUI 操作（369 题） | 134 个定制 OS 状态检查脚本（文件系统、配置、DB、UI 属性） | 网页改版致 13/46 Chrome 选择器崩溃（低估 28 分）；等价公式误判；步数上限极度敏感（15→100 步得分 9.1%→23%）；2026.07 Verified 达 90.19% 饱和 | **OSWorld-Verified**（2025.07，10 人两月修 300+ 问题）；**OSWorld 2.0**（2026.06，108 个中位耗时 **1.6 小时**的长程多应用工作流，500 步下顶尖模型仅 **20.6%**，精准暴露约束遗忘、中途新信息漏接与盲猜不问） |
| **WebArena 谱系**<br/>*(WebArena → Lite → Verified)* | 自托管 Docker 四大真实 Web 应用（电商、论坛、GitLab、CMS/地图，812 题） | URL/页面状态检查 + 后端 DB 验证 + 字符串/LLM Judge | 无留出集致部分榜单硬编码 URL 过拟合；子串与未校准 Judge 虚高 1.4%–5.2%；2026.10 人工复核 WebArena-Lite 发现自动评分漏掉 5.45–8.49 分有效解 | **WebArena-Verified**（ServiceNow, 2025.12）：全量人工复核任务与参考答案，用**类型感知结构化比对**替代脆弱的子串匹配与裸 Model Judge |
| **GAIA** | 通用研究助理多模态/联网问答（466 题：166 开发集公开答案 + 300 测试集） | 唯一短答案准精确匹配（Quasi Exact Match） | 公开验证集无防污染设计；HAL 审计发现任务路径暴露题库名引发 29 次在线镜像站检索；易受 Search-Time Contamination 影响 | **启示**：设计“难解易验（Hard to Solve, Easy to Verify）”的唯一短答案极具借鉴价值（如后续 BrowseComp），但联网 Agent 评测**必须隔离搜索代理、屏蔽基准域名、脱敏文件名并审计搜索轨迹** |

**四大基准的共同工程启示**：
1. **维护预算必须前置立项**：OSWorld 在首版 400 小时检查后又修了 300+ 问题；SWE-Bench Pro 在发布一年内由 23 名工程师投入 404 小时配合 Agent 审计修复或退役了 66%（480/731）的公共题。**把测试集当“一次性写完的项目”注定迅速腐烂。**
2. **外部公开分数不能替代私有业务测试集**：没有任何已发表研究证明公开榜单排名前 1 名在特定企业内部工作流上也一定最优；公开基准只用于初筛底座模型，最终选型与发版必须由企业私有业务集说了算。

### 4.4 企业生产级 Agent 评测飞轮案例剖析

在企业生产环境中，测试集如何真正与业务收益闭环？以下三类 2025–2026 年真实工程案例给出了清晰蓝图：

#### 案例一：Hebbia（金融长程分析 Agent + Braintrust）——以 Trace 对比驱动“质量-成本帕累托”与自动优化环

* **业务挑战**：面向金融投资团队的长程研究与 PowerPoint 自动生成 Agent（单个任务常达 ~40 步工具调用与内容合成），使用旗舰模型成本高昂，团队希望在不牺牲产出质量的前提下迁移至更小、更便宜的模型。
* **核心做法**：
  1. **多目标评测而非单一刷分**：将优化目标明确定义为“结果质量 + 过程可解释性 + 综合成本（含 Prompt Cache 命中率与输出量）”。正如其工程负责人所言：“*如果加 5 分要多花 1000% 成本，我宁愿选择加 4.9 分但只多花 10% 成本的方案。*”
  2. **Trace 定位 40 步断链点驱动架构重构**：直接换小模型时，小模型更容易在长程步骤中出错且难自纠。团队通过 Braintrust 逐层比对 40 步 Trace，精准定位小模型崩溃环节，改为**上下文更干净、注入常见排版陷阱知识的 Subagent 拆分架构**，最终用更低成本的小模型追平甚至超越原旗舰单 Agent 质量。
  3. **新模型发布自动优化环**：全仓代码挂载追踪装饰器接入 Braintrust，并通过 Braintrust MCP 与 CLI 构建自动化循环——每当新底座模型发布，系统自动拉起测试集、多版本扰动试跑并比对新旧 Trace，自动提出工具描述、系统提示与 Skill 的优化建议。

#### 案例二：Expedia Group / Cogent Security / NurtureBoss（LangSmith 线上到离线闭环）

* **典型架构**：
  1. **线上轻量在线评分器（Online Graders）**：对生产多轮会话流式运行低成本自动检查（工具异常、响应超时、安全规则、抽样语义质量分）；
  2. **自动路由至人工标注队列（Annotation Queues）**：将低分、高步数或用户点踩的 Trace 自动推入领域专家审阅队列；
  3. **Open Coding → Axial Coding → 回归入库**：以 NurtureBoss（公寓租赁客服 Agent）为例，团队先手工审读 100 条真实 Trace 写出开放笔记，聚类归纳出高频失效分类表（如误判预约时间、遗漏人工转接、未处理租客异议），按频次优先修复高危根因，并将每一类代表性 Trace 脱敏固化为离线回归测试集的新用例。

#### 案例三：Parlance Labs（2026.07）实证——自动化 Trace 分析工具的能力边界与人类不可替代性

2026 年中，Hamel Husain 等人在真实公寓租赁生产 Agent 的 100 条 Trace（经领域专家手工标出 39 处真实故障）上，盲测了 **Braintrust Loop、Arize AX Alyx、LangSmith Engine** 以及多款前沿 Coding Agent 自动做错误分析的效果：

| 评测系统 | 召回率（Recall，命中人工 39 处故障比例） | 精确率（Precision） | 额外新发现有效小问题 | 误报数（False Positives） |
| :--- | :---: | :---: | :---: | :---: |
| **Braintrust Loop** | **87.2%** | 79.1% | 20 | 9 |
| **Arize AX Alyx** | 74.4% | **91.0%** | 19 | 3 |
| **LangSmith (Chat Agent)** | 79.5% | 77.5% | 20 | 9 |
| **Codex / Factory Droid (GPT-5.5 High)** | 84.6% | 82.8%–83.3% | 17–20 | 10–11 |
| **Claude Code (Claude Opus 4.8)** | 79.5% | 77.4% | 17 | 14 |

* **正面结论**：所有自动化工具在“**Trace 内部显性错误**”上表现极佳（幻觉预约承诺、重复索要用户已给过的确认、回复与工具输出矛盾），甚至各自找出了 17–20 处人工审阅遗漏的细节小瑕疵。
* **核心警示**：**所有自动化系统无一例外漏掉了依赖隐性业务上下文的失败**（例如：短信渠道特有的格式规范、特定业务承诺必须转接人工的场景、租客提出价格异议时应主动挽留而非礼貌送客）。
* **最佳实践范式（Human-Agent 协同标注飞轮）**：不要把错误分析当成一次性的全自动外包，而应采用 **Shreya Shankar 提出的交互式协同流**——领域专家先手标 ~30 条 Trace 建立直觉与初步分类法，AI 实时观察专家标注、学习隐性业务品味并从海量剩余 Trace 中主动检索疑似同类故障供人类“一键接受/驳回”，直至达到**理论饱和（Theoretical Saturation，继续看新 Trace 不再涌现新失效类别）**。人类始终掌握“定义什么是好”的主权，AI 负责将人类的判断杠杆放大 10 倍。

---

## 五、落地检查清单（Checklist）

本节提供团队从 0 到 1 落地并长期运营 AI Agent 测试集合的实操路线、发布前质量门禁表以及八大高频避坑指南。

### 5.1 从 0 到 1 搭建 Agent 测试集的五阶段实操步骤

#### Stage 0：基础设施与基线准备（启动即做）
- [ ] **接入全链路 Trace**：使用 OpenTelemetry / Langfuse / LangSmith / Braintrust / Phoenix 记录每一次运行的消息数组、工具入出参、步数、Token、缓存命中率与延迟。
- [ ] **明确评测边界**：书面确认当前测试的是“模型 + 生产同构 Agent Harness”，并在实验元数据中强制记录模型版本、Prompt Git SHA、工具 Schema 版本、步数上限与温度参数。
- [ ] **确立所有权**：指定 Evals Infra 维护者（管沙箱/CI/看板），同时明确产品与业务工程师负责贡献与审核 Task。

#### Stage 1：种子集构建与人工错误分析（第 1 批 20–50 题）
- [ ] **从现成痛点起步**：收集发布前人工必测清单、线上 Bug/工单与用户差评，精选 20–50 条代表性高频场景。
- [ ] **做足人工错误分析**：团队核心成员亲手精读至少 30–100 条真实 Trace（Open Coding → Axial Coding），产出第一版《失效分类表（Failure Taxonomy）》，按“频次 × 业务危害”排序决定首批要写的评测项。
- [ ] **设计正反平衡与参考解**：确保每一类“应触发工具/动作”都有配对的“不应触发/应拒答/应转人工”负例；每道题补齐无歧义规格说明与可跑通的 Oracle Reference Solution。

#### Stage 2：隔离沙箱与三层 Grader 落地
- [ ] **构建洁净隔离环境**：用容器/快照 DB/冻结时钟/固定种子隔离每个 Trial；第三方昂贵或不稳定只读 API 引入 Record-Replay（Fail-Closed 模式并脱敏密钥），严禁纯手写假 Stub 掩盖真实响应结构。
- [ ] **落地确定性主干（Layer 1）**：优先编写终态状态断言（含无关状态不变性检查）、单测/静态分析及必要的 `IN_ORDER` 合规轨迹断言；运行“空操作基线”验证其得分为 0%。
- [ ] **拆分原子 LLM Judge（Layer 2）**：对必须语义评判的维度，拆分为独立单维度二元 Rubric（Pass/Fail/Unknown + 正反锚点示例），优先选用跨家族 Judge。

#### Stage 3：统计校准与 CI/CD 分层门禁
- [ ] **校准 LLM Judge**：抽取 50–100 条正负均衡样本由专家盲标，计算 Cohen's $\kappa$（目标 $\ge 0.7$）与灵敏度 $\hat{q}_1$、特异度 $\hat{q}_0$，接入 Rogan-Gladen 偏差校正与置信区间报告；Pairwise 场景强制正反序位置交换。
- [ ] **按业务选定主指标**：可重试工具追踪 `pass@1` / `pass@k`；面向用户强一致场景追踪 `pass^3` / `pass^5`；所有看板强制并列展示 **Cost per Success** 与 **Steps per Success**。
- [ ] **上线三级 CI 流水线**：Tier 1（Commit 零抖动冒烟，<5 min）→ Tier 2（PR Replay / 核心回归，配对显著性门禁）→ Tier 3（Nightly / Release 全量 Live + 安全注入集，5+ Trials）。

#### Stage 4：线上飞轮与反饱和长期治理
- [ ] **跑通 Trace-to-Eval 飞轮**：线上低分/报错/人工接管 Trace 每周自动进入标注队列，持续将新失效转化为回归集用例，修补 Criteria Drift。
- [ ] **执行双轨毕业与反饱和治理**：Capability 用例连续多版稳定高分后晋升至 Regression 集；当 Capability 整体逼近 >85% 饱和区时，及时引入 L3 长程任务、多约束组合与新红队攻击用例；保留 10%–15% 严格私有 Holdout 集防过拟合。
- [ ] **制度化 Transcript 精读**：每次版本大改或分数异常波动时，强制人工抽读至少 10–20 条失败与临界通过的 Transcript，严禁盲信仪表盘总分。

### 5.2 测试集合发布前质量自检表（融合 ABC 效度规范）

| 审计维度 | 核心检查项 | 合格标准 |
| :--- | :--- | :--- |
| **任务效度（Task Validity）** | 工具与运行环境版本是否显式锁定？ | 容器镜像、依赖版本、系统时钟与随机种子全部钉死 |
| | 跨 Trial 是否存在残留状态或真值泄露？ | 独立销毁式沙箱；已清理 `.git` 历史、测试文件与敏感路径名；评测网络锁定 |
| | 任务规格是否无歧义且已验证可解？ | 双专家独立判分一致；全部题项已通过 Oracle Reference Solution 验通 |
| | 平凡/空操作基线是否被严格判 0？ | Do-Nothing Agent 与无脑全量输出 Agent 得分均为 0% |
| **结果效度（Outcome Validity）** | 是否同时检验目标终态与无关状态不变性？ | 不存在删错无关数据、越权写操作却仍拿满分的漏洞 |
| | 过程断言是否避免了过度僵硬？ | 发布门禁以 Outcome 为主，Trajectory 仅卡合规里程碑（`IN_ORDER`/`ANY_ORDER`），未误杀合理新路径 |
| | 文本/代码断言是否抗作弊、防假阴性？ | 避免脆性全串/子串匹配；单测覆盖边界条件且不绑死未申明实现细节 |
| | LLM-as-a-Judge 是否完成人工对齐与去偏？ | 汇报了 Cohen's $\kappa$（非仅 EM）、$(q_1, q_0)$ 及 Rogan-Gladen 校正分；Pairwise 已做双向换序 |
| **统计与报告规范（Reporting）** | 是否如实体现非确定性与成本？ | 注明 Benchmark 版本、Scaffold、步数上限、Trial 数 $n$，同时汇报 `pass@k`/`pass^k`、置信区间与 Cost per Success |
| | 是否防污染与防过拟合？ | 具备不参与调优的私有 Holdout 集；版本变更导致分数不可比时显式断代标记 |

### 5.3 八大高频工程避坑清单

| 编号 | 常见反模式（Anti-Pattern） | 典型症状 | 根治方案 |
| :---: | :--- | :--- | :--- |
| **1** | **追求“完美大题库”迟迟不启动** | 项目上线前全靠人工凭体感试聊，“改好 A 搞坏 B”恶性循环 | 立即用 20–50 条真实手工冒烟/报错案例建 V0 测试集，先跑起来再靠 Trace 飞轮滚雪球 |
| **2** | **只跑单次 Trial 看平均分做决策** | 模型 A 82%、模型 B 80% 就拍板切换，上线后表现忽好忽坏 | 至少跑 3–5 次独立 Trial，用配对检验 + Bootstrap CI 判断显著性，强一致场景盯紧 `pass^k` |
| **3** | **僵硬断言固定工具调用序列（Exact Trajectory）** | 更强的新模型换了更高效的工具路径，回归集反而大片报红 | 改用**终态状态验证（Outcome）**作主门禁，过程仅对合规/安全硬顺序做 `IN_ORDER` 检查 |
| **4** | **裸用未校准的大模型打 1–5 分总评** | Judge 表面 85% 一致率但实际 $\kappa < 0.5$，偏爱长篇废话和第一槽位，分数随模型升级失真 | 拆分为单维度二元 Rubric（允许 `Unknown`），Pairwise 双向换序，引入人工校准集 + Rogan-Gladen 校正 |
| **5** | **手写假工具 Stub 替代真实环境** | CI 100% 全绿，上线一碰真实分页、Null 字段或 429 限流就崩溃 | 遵循“沙箱化世界”，写操作用一次性快照沙箱，外部读接口用真实录制回放（Record-Replay）+ 混沌注入切片 |
| **6** | **只测正例不测负例（单边评测）** | 优化检索/退款触发率后，Agent 变得极度激进、对无需操作的请求疯狂乱调工具 | 强制正反例配对平衡（Should-Act vs Should-Refuse / Should-Not-Call），联合监控漏触发与误触发 |
| **7** | **迷信总分、从不读 Transcript** | 面对 40% 低分盲目堆 Prompt 或换架构，数周无进展——实则是 Grader 路径写死或模拟用户跑偏 | 确立“先读 20 条失败 Transcript 再动一行代码”纪律；对 `pass@k = 0%` 题目优先审计题目与评分器 Bug |
| **8** | **将全量 Live 评测直接塞进每次 PR 门禁** | PR 排队一小时、单月评测 API 账单爆炸，且偶发 Flaky 迫使全员加 `--skip-evals` | 实施三级 CI 分层（Smoke 零抖动 → PR Cassette Replay / 影响面切片 → Nightly/Release 全量 Live）+ 级联短路评分 |

---

## 参考来源与延伸阅读

1. **Anthropic**, *Demystifying Evals for AI Agents* (2026.01) — 系统界定 Agent 评测八大核心概念、Capability/Regression 双轨与晋升、三类 Grader、`pass@k` vs `pass^k` 及从 0 到 1 八步落地路线（含 Claude Code / CORE-Bench / Descript / Bolt AI 案例）。[https://www.anthropic.com/research/demystifying-evals-for-ai-agents](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)
2. **OpenAI**, *Introducing SWE-bench Verified* (2024.08) & *Why SWE-bench Verified No Longer Measures Frontier Coding Capabilities* (2026.02) — 93 名工程师三盲清洗方法论，以及 2026 年深度审计发现 59.4% 难例单测缺陷与训练期记忆污染并宣布停报的完整报告。[https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)
3. **Yao et al. (Sierra AI)**, *$\tau$-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains* (arXiv:2406.12045, 2024) & **Barres et al.**, *$\tau^2$-Bench: Evaluating Conversational Agents in a Dual-Control Environment* (arXiv:2506.07982, 2025; v2.0 2026.10) — 数据库终态校验、`pass^k` 一致性指标与 Dec-POMDP 双控用户模拟器范式。
4. **Zhu et al. (UIUC Kang Lab)**, *Establishing Best Practices for Building Rigorous Agentic Benchmarks (ABC)* (NeurIPS 2025 Datasets & Benchmarks Track, arXiv:2507.02825) — 43 项 Agent 基准严谨性检查清单（任务效度、结果效度、报告规范）及对 10 个主流基准的量化审计。
5. **Bean et al.**, *Measuring What Matters: Construct Validity in Large Language Model Benchmarks* (NeurIPS 2025, arXiv:2511.04703) — 对 445 个 LLM 基准构念效度与统计实践的系统评审。
6. **Kapoor et al. (Princeton PLI)**, *Holistic Agent Leaderboard (HAL): The Missing Infrastructure for AI Agent Evaluation* (arXiv:2510.11977, 2025) & *AI Agents That Matter* (arXiv:2407.01502, 2024) — 21,730 次 Rollout 成本-准确率帕累托前沿实证与评测基础设施标准化。
7. **Lee et al. (UW–Madison / Yonsei)**, *How to Correctly Report LLM-as-a-Judge Evaluations* (arXiv:2511.21140v4, 2026.05) — 提出基于人工校准集灵敏度/特异度的 Rogan-Gladen 偏差校正估计量、联合置信区间与分布偏移鲁棒性证明。
8. **LLM-as-a-Judge 偏差与信度大规模审计（2026）**：*Reliability without Validity: A Systematic, Large-Scale Evaluation of LLM-as-a-Judge Models* (arXiv:2606.19544, 2026.06，21 模型 54.1 万判决揭示 33–41 pp Kappa 塌缩与一致性-偏差悖论)；*Judging the Judges* (arXiv:2604.23178, 2026)；ACL GroundLM 2026 双向槽位锁定与自我偏好混淆实验。
9. **污染与基准饱和前沿研究（2025–2026）**：**Akhtar et al.**, *When AI Benchmarks Plateau: A Systematic Study of Benchmark Saturation* (ICML 2026, arXiv:2602.16763)；*Search-Time Contamination in Deep Research Agents* (arXiv:2606.05241, 2026.06)；*The SWE-Bench Illusion* (arXiv:2506.12286, 2025)；**Yu et al.**, *UTBoost* (arXiv:2506.09289, 2025)。
10. **新一代软件工程与端到端环境基准（2025–2026）**：**Scale AI**, *SWE-Bench Pro* (arXiv:2509.16941) & *SWE-Bench Pro V2* (arXiv:2610.24206, 2026.09–10)；**Microsoft**, *SWE-bench-Live* (NeurIPS 2025, arXiv:2505.23419)；**XLANG Lab**, *OSWorld-Verified* (2025.07) & *OSWorld 2.0* (arXiv:2606.29537, 2026.06)；**ServiceNow**, *WebArena-Verified* (2025.12) & *Auditing WebArena-Lite* (arXiv:2610.01491, 2026.10)；**METR**, *Measuring AI Ability to Complete Long Software Tasks* (arXiv:2503.14499, 2026.07) & *Algorithmic vs. Holistic Evaluation* (2025.08)。
11. **安全与对抗评测标准**：**Debenedetti et al. (ETH Zurich)**, *AgentDojo: A Dynamic Environment to Evaluate Prompt Injection Attacks and Defenses for LLM Agents* (NeurIPS 2024, arXiv:2406.13352)；**NIST CAISI**, *Strengthening AI Agent Hijacking Evaluations* (2025.01)；**OWASP**, *Top 10 for Agentic Applications 2026* (2025.12)。
12. **轨迹评分与生产级评测飞轮工程实践**：**Google Cloud / ADK**, *Evaluate Gen AI Agents & ADK Evaluation Criteria* (2026)；**NVIDIA Technical Blog**, *How to Evaluate AI Agents From Tool Calls to Task Completion* (2026.09)；**Hamel Husain & Parlance Labs**, *Error Analysis in AI Evals* (2025) & *Do Automated Evals Work?* (2026.07)；**Braintrust**, *How Hebbia Evals Long-Horizon Agents for Finance Teams* (2026)；**Precision Federal / Viewport / Rulvar**, *Evaluation Harnesses & Tiered Record-Replay CI for Agent Systems* (2026)。
