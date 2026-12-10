# Agentic CO 文献增量与来源核查

核查日期为 2026 年 12 月 10 日。以最近的 VRP 版 README 的 A、B、C 文献表为基线，按论文去重。“新增”表示首次进入这两版的文献表，与论文首次发表日期无关。

| 版本 | 独立论文数 | 相对最近 VRP 版的变化 |
|---|---:|---|
| 最近 VRP 版 | 54 | 基线 |
| 上一轮广义 CO 版 | 58 | 38 篇共有，20 篇新增 |
| 双仓库复查后 | 78 | 43 篇共有，35 篇新增。79 个分类条目，其中 Albrecht 等的两组实验分列 B 和 C |

## 上一轮新增的 20 篇

| 章节 | 核心 | 对照或待核验 |
|---|---|---|
| **A · 建模** | **NEMO**、**OptMaster**、**Agentic AI-Assisted Modeling for Production Scheduling**、**OptiSkill** | **FJSP-E2E**（对照）、**Complex Optimization Modeling via Multiagent Fine-Tuning and Skill-Augmented Reasoning**（待核验） |
| **B · 实例求解** | **LLM4EO**、**Agent-written Heuristics versus Commercial Solvers on Unsolved Job-Shop Benchmark Instances** 的逐实例实验 | **Know-The-Ropes**（小规模 KP 对照）、**TRAIL-LNS**（神经策略对照，AAAI 2027 由作者报告录用） |
| **C · 算法设计** | **MeEvo**、**LLM-LNS**、**LACE**、**How Good Are Coding Agents at Automatic Algorithm Design?** | **LaF-MCTS**、**EPOCH**、**LSH**、**From Search to Signal**（对照），**PAEvo**、**MEoH-IDS**（待核验） |

Albrecht 等的论文在 C 里还有一条复用求解器的实验记录，总数只计一次。每篇的任务、反馈、LLM 决策和原文位置见[分类表](README.md)。

## 两个仓库这轮补入的 15 篇

| 位置 | 新增论文 | 为什么放这里 |
|---|---|---|
| **A1 核心** | **OptiAgent** | 多条返修路径把解释、模型或代码执行的问题交回相应智能体。看 §§2–3、§3.4.2。 [原文](https://arxiv.org/html/2607.05346) |
| **A1 核心** | **ORSMT** | 用 SMT 反例定位数学模型与求解代码的语义差异，LLM 可改写候选，验证器重新检查。看 §4、图 1、附录 B.4 和 D.3。 [原文](https://arxiv.org/html/2610.29145) |
| **A1 核心** | **VERAS** | LLM 依据执行结果和违规残差改写当前程序。模型修订放 A，对当前实例搜索策略的修订与 B 相连。看 §§3.1–3.4、图 2 和 §5。 [原文](https://arxiv.org/html/2610.24329v1) |
| **A1 对照** | **Self-Guided LLM Reasoning for Error Diagnosis** | 针对 VRP 和装箱实例的输入错误，工具执行提供诊断证据。适合比较规格纠错与模型验证。看 §§4.2–4.3。 [原文](https://arxiv.org/html/2610.21393) |
| **A2 对照** | **LLM-Guided Evolutionary Search for Constraint Model Reformulation** | 保留的候选模型和实测时间进入后续改写，验证集用于最终模型选择。排程与装载相关案例为车序、飞机尾号分配和船舶装载。看算法 1、§§5–6。 [原文](https://arxiv.org/html/2607.28268) |
| **B 核心** | **LDST**、**GRIMIP** | 两者都反复试跑当前 MIP 实例。LDST 让 LLM 读 SCIP 日志后提出稀疏参数改动，GRIMIP 让 LLM 产生候选和性能预测，再由采集函数挑出下一次 Gurobi 试跑。 [LDST §§3–5](https://arxiv.org/html/2611.00621v1) · [GRIMIP 方法及表 3–4](https://arxiv.org/html/2606.23299v3) |
| **C1 核心** | **HMACE** | 行为档案检索历史启发式，LLM 根据实例和档案例子提出下一种改法。TSP 与在线装箱是可直接定位的实验。主流程的筛选由程序执行。 [§§3.2–3.3、表 4](https://arxiv.org/html/2605.07214) |
| **C1 对照** | **Ballad**、**MECo**、**ERDR** | Ballad 的 bandit 选择下次调用的 LLM，MECo 用跨任务成绩控制迁移和组合，ERDR 用扰动后的重求解时间改进 AHD 评估与选择。三者可分别比较模型调度、跨任务复用和动态任务评测。 [Ballad §§3–4](https://arxiv.org/html/2611.17241) · [MECo](https://arxiv.org/html/2610.03316) · [ERDR](https://arxiv.org/html/2611.32576) |
| **C2 核心** | **AgenticEvolve**、**RACE-Sched** | AgenticEvolve 的 LLM 自己设计并执行诊断实验，评测在线装箱和动态 JSSP。RACE-Sched 在后台演化动态 FJSP 的派工规则，经沙箱比较后交给实时调度器使用。 [AgenticEvolve §§III–V、表 II](https://arxiv.org/html/2610.31326) · [RACE-Sched §4](https://arxiv.org/html/2605.29262) · [IJCAI 主会](https://ijcai.org/proceedings/2026/684) |
| **C2 对照** | **CheckMate** | 进化系统生成复用程序，声明式工具检查程序为每个实例生成的解。能源感知分布式 FJSP 提供了形式验证对照。 [原文](https://arxiv.org/html/2605.31049) · [IJCAI 主会](https://www.ijcai.org/proceedings/2026/451) |
| **C3 对照** | **CALM** | TSP、CVRP、在线装箱等任务的得分驱动生成模型的权重更新。与 From Search to Signal 一起用于比较模型后训练与技能、运行框架的改进。 [ICLR 2026 正文](https://openreview.net/pdf?id=x6bG2Hoqdf) |

这轮另从旧版补回 **LangNCO、MEMOIR、RouteRepair、Revisiting Learning to Delegate、HeurEvo**。这五篇已经出现在旧版，因此不计入首次新增的 35 篇。

## 两个目录的筛查范围

| 来源 | 固定快照 | 已完成 |
|---|---|---|
| **CIAM-Group/awesome-llm4aad** | 332 个文献页，其中 294 页标为 2026 年 | 读取各页的标题、日期、任务标签、简介和来源，检索相关关键词，按论文链接或简称与综述表对照。 [固定快照](https://github.com/CIAM-Group/awesome-llm4aad/tree/ef4095ca8893f1bf2d6d32fd34991bd0134ffdb0) |
| **ai4co/awesome-fm4co** | 两张表共 374 条有日期的条目，其中 194 条标为 2026 年 | 筛查建模、求解和设计相关条目以及领域模型，对入表候选回查原文方法与评测。 [固定快照](https://github.com/ai4co/awesome-fm4co/tree/80e66d65fe3b2b411dbf5cc100a2c1f6cc309994) |

目录条目筛查已完成。两库有重叠，706 是条目数。正文核查聚焦符合本综述范围的优先候选，其余近邻条目还处于筛选或待复核阶段。两库的快照无法代表 2026 年 12 月全网的新稿。

## 仍值得精读的候选和边界工作

| 工作 | 已确认的内容与下一项核查 |
|---|---|
| **BiFE** | 涉及 SC、MIS 的可复用分支规则。优先与 LLM4Branch 对读，核对低、高保真评价如何分配以及 LLM 看到哪些回传。 [原文](https://arxiv.org/html/2609.36735) |
| **DGA₂D、DGS** | 目录覆盖 FJSP、JSSP、MIS、KP 和在线装箱中的若干任务。需逐项对照正式实验，并区分图或代理模型的预设选择与 LLM 的实际决策。 [DGA₂D](https://arxiv.org/abs/2608.00700) · [DGS](https://arxiv.org/abs/2607.13911) |
| **RAISE、SailSearch** | RAISE 的困难实例生成由独立进化过程承担，可比较设计期的压力测试。SailSearch 的 MIS 实验主要生成带可证明最优值的困难实例，Market Split 是可复用算法案例。 [RAISE §2.4](https://arxiv.org/html/2606.31801) · [SailSearch §§4–6](https://arxiv.org/html/2611.25087) |
| **ATLAS、SpecEvo** | 都涉及可复用代码的演化。SpecEvo 的附表包含 CO-Bench 的装箱和排程结果。两篇都需要进一步核对自主行动和外层演化调度各自承担的步骤。 [ATLAS](https://arxiv.org/abs/2608.15546) · [SpecEvo 附表](https://arxiv.org/html/2610.28706) |
| **EvoOptiGraph、Harnessing Language Models as Optimization Modeling Agents** | 作为 A 类候选继续检查。对照训练数据或搜索结构的改进与测试时执行反馈，逐篇确认模型生成后的修订证据。 [EvoOptiGraph](https://arxiv.org/abs/2606.26578) · [Optimization Modeling Agents](https://arxiv.org/abs/2610.30917) |
| **LM-GRASP** | 实际任务是置换流水车间排程。KP 是正文中用于解释可行性结构的例子。可作为实例内训练策略的比较线索。 [数据与实验设置](https://arxiv.org/html/2607.28135) |

旧 VRP 版另外 11 篇仍可作为较窄范围的资料，包括 **AutoLR、DiSH、Dynamic VRP Model Modification with a Chain of Experts、Evo-B&B、EvoPH、Jolly-MILP、MILP-Evo、MLLM-V、PyVRP+、SOVER、TRACE**。本次的新增统计保留这一版本差异。

## 2026-12-11 用途标签与候选复核

README 的 `Use in review` 记录文献在小节中的用途。`Core` 对应可举证的本节机制，`Comparison` 对应具体对照点。待全文核查的条目集中列出，逐篇记录已知事实和待查问题。录用状态单独保留。

### 升为 Core 的七篇

| 章节 | 论文 | 核查结论 |
|---|---|---|
| A2 | **LLM-Guided Evolutionary Search for Constraint Model Reformulation** | 搜索策略挑选历史样本，LLM 用样本和求解表现重写模型。生成的解回原模型验证，在独立实例上比较求解耗时。 [算法 1、表 2](https://arxiv.org/html/2607.28268) |
| B | **PALL** | Fig. 1 交代 LLM 根据实例搜索状态和近期动作奖励，从固定算子库选算子，再由子 MIP 完成修复。公开作者回复用同一个算子库比较 LLM 和 bandit，并列出 SC、MVC、MIS、MIKS。这个范围足以支持 B 的归类。OpenReview 全文未能读取。 [会议记录](https://neurips.cc/virtual/2026/poster/150513) · [原图转录页](https://lacuna.tiptreesystems.com/work/process-aware-lns-for-large-scale-milp) · [公开作者回复](https://acceptodds.com/papers/neurips2026-150513) |
| C1 | **MECo** | 控制器用迁移差距选来源种群，LLM 读来源任务、父代代码和得分，决定如何改写或组合规则。留出的 VRP、FJSP 变体用于评估跨任务迁移。 [§§3.2–3.4、表 4](https://arxiv.org/html/2610.03316) |
| C1 | **EPOCH** | 同一轮里教师反馈诊断，生成器据此重写方案。两批方案的执行结果还构成偏好训练对。这两处都用了反馈，直接支撑 C1 的是其中的诊断驱动修订。 [§§3.4–3.7](https://arxiv.org/html/2610.17379v1) |
| C1 | **LLM4Branch** | 附录 D 给出包含历史候选表现和示例的提示词，LLM 据此生成新的分支规则。父代采样和数值参数拟合由算法承担。 [附录 D、表 1–2](https://arxiv.org/html/2605.10401) |
| C1 | **MEoH-IDS** | Fig. 1 将洞见提炼和选取分开。LLM 从入选 Pareto 档案的程序中提炼新洞见，再根据提供的洞见写程序。UCB 负责选取洞见。Table 1 给出 TSP、CVRP 和 VRPTW 的代表性结果。OpenReview 全文未能读取，归类限定于公开图表所支持的机制。 [会议记录](https://neurips.cc/virtual/2026/poster/155553) · [原图表转录页](https://lacuna.tiptreesystems.com/work/insight-driven-search-a-framework-for-multi-objective) |
| C3 | **MeLA** | LLM 根据历史性能、执行错误和推理痕迹改写后续生成用的提示词。论文报告了去掉提示词演化的对照，并给出改写实例。 [方法、消融与附录 A.2](https://arxiv.org/html/2507.20541v2) |

### 转为具体对照与待查条目

- **Complex Optimization Modeling** 转为 A1 对照。公开 Fig. 2 和 Table 1 已支持六角色建模和五组测试基准，反事实求解反馈用于构造训练样本。推理阶段公开材料支持技能检索和自检，尚缺外部执行结果触发在线重建模的证据。因此用它对照多角色分工和训练阶段的反馈。 [公开图表](https://lacuna.tiptreesystems.com/work/complex-optimization-modeling-via-multiagent-fine-tuning)
- **PAEvo** 保留在待查表。Springer 可读摘要确认计划与程序协同演化，未披露具体基准和测评结果如何回给计划代理。查过出版页、DOI、题名和作者公开结果，这轮没有取到可读正文。 [Springer 章节](https://link.springer.com/chapter/10.1007/978-3-032-36217-9_20)
- **TRACE-EA** 保留在待查表。公开作者回复已明确查询决策和消融设计，且报告了 TSP、CVRP、FJSP 的测试。OpenReview PDF 和 API 都返回访问验证。仍需查看修订稿附录 E 的逐步案例和完整消融表，核实具体诊断如何传入算子修改，以及各项比较的预算。 [公开作者回复](https://acceptodds.com/papers/iclr2027-14703)
- **LSH** 从对照表移到待查表。IEEE 摘要足以确认它研究三类排程的自动启发式生成。题名、DOI 和作者公开结果尚未找到可读全文，缺的是提示词和评估回路，现阶段无法判定 LLM 是否收到评估反馈。 [IEEE 记录](https://ieeexplore.ieee.org/abstract/document/11358979)

其他对照沿用已有分节。Ballad 对照模型调度，LaF-MCTS 对照树搜索控制，ERDR 对照适应度和筛选，CheckMate 对照固定验证器，CALM 与 From Search to Signal 对照生成器参数更新。这些条目各自提供明确的比较用途。
