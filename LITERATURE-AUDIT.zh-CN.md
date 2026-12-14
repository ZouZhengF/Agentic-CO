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

<a id="c4-review"></a>

## 2026-12-14 算法设计与多智能体协作复核

本轮新增 5 篇独立论文，阅读清单由 78 篇增至 83 篇。C1、C2、C3、C4 分别列出 16、11、4、8 条记录，去重后为 34 篇方法论文。另有 8 篇对照和 3 篇待核实论文，C 章合计 45 篇独立论文。

### C4 的纳入依据

研究对象须为可复用的算法或求解器。作者须明确将自己的方法描述为多智能体设计，且协作是主要机制。方法部分还应能追踪另一智能体给出的信息怎样改变后续设计。仅出现多个角色名、提示词、候选程序或自动评测流程，均不足以单独支持纳入。

| 工作 | 作者如何界定方法 | 传递的证据与接收方的决定 | 主要定位 |
|---|---|---|---|
| [PathWise](https://arxiv.org/html/2601.20539v2) | §3.2 专门定义多智能体推理步骤 | 策略评审与世界模型评审各自把意见送到选父代、定改法与生成代码的环节。表 3 分别移除两位评审，也移除两者。 | C1、C4 |
| [RefineEvo](https://arxiv.org/html/2607.11358v1) | 引言将其界定为多智能体框架 | 规划者选择算子，反思者从父子程序提炼正反经验，进化者检索这些记录来生成新候选。见图 1、算法 1。 | C1、C4 |
| [Sun 等的 MAEF](https://doi.org/10.3390/math14112010) | §2.2 和 §3 描述三智能体架构 | 反思智能体根据程序及其执行记录为下一次交叉和变异提供指导，算子智能体据此改写代码。§4.1 使用独立测试实例，§4.3 表 4 检验移除反思模块的影响。 | C4，新增 |
| [OR-Agent](https://arxiv.org/html/2602.13769v4) | §2.1 明确采用协作式多智能体系统 | 负责人组织构思、编程和实验，研究树的结果影响后续扩展或回退。多个负责人能共享启发式库。见图 1、§§2.1–2.3。 | C2、C4 |
| [HMACE](https://arxiv.org/html/2605.07214v1) | 以异构多智能体协同进化为研究主线 | 提议者基于档案样本设计策略，生成者实现对应启发式。§3.3 区分 LLM 调用与程序化评测、档案维护，表 4 有单次调用对照。 | C1、C4 |
| [RoCo](https://doi.org/10.1109/TAI.2026.3730656) | [公开稿 §3.1](https://arxiv.org/pdf/2512.03762v1) 定义多智能体系统 | 探索和局部改进两条路线接收批评，整合者融合优秀代码。表 3 检验角色及协作轮次。 | C4，新增 |
| [EpicCO](https://arxiv.org/html/2612.02477v1) | 摘要和引言明确提出多智能体框架 | 两个探索智能体把通过检验的补丁传给主智能体，后者适配并重新评测。§IV-C、§VI-C 和图 4 对照协作与独立运行。 | C2、C4 |
| [MOTIF](https://doi.org/10.1609/aaai.v40i43.41028) | [公开稿摘要及 §4.1](https://arxiv.org/pdf/2508.03929v2) 说明双智能体轮流决策机制 | 两位智能体读取彼此的代码与历史，轮流改进同一组件。外部控制器选择待优化的组件。见图 2 和 §4.2。 | C4，新增 |

图中选取 PathWise、EpicCO 和 MOTIF 展示三种信息传递方式。不同团队可以共用一种底座模型。角色消融支持对特定模块的分析，整套框架优于单智能体基线时，还需区分预算、信息共享、同步和迁移的共同作用。

### C1 补录与交叉边界

- [PyVRP+](https://www.ifaamas.org/Proceedings/aamas2026/pdfs/ISFV2587.pdf) 在 [§4.2、表 3](https://arxiv.org/pdf/2604.07872v1) 说明模型怎样分析父代得分、提出修改假设并保留自评。种群与父代选择由外部流程管理。正式论文集可核对到年份，发布日期按年记录。
- [BRAPO](https://arxiv.org/pdf/2611.39790v1) 的研究智能体根据试验结果修改假设并预测正式结果。主程序决定试验选择、汇总预测并选择正式评估的候选。§3、表 1 涉及 AHC027 路径规划和 MaxSAT，前者与标准 CVRP 的评价协议不同。
- AgenticEvolve §III-C 明确写出邻岛程序的可选读取，主要实验检验自主实验工具，保留 C2。HeurEvo 保留 C1。AutoSECO、HEMO 和 Dream-COP 保留 C3。多角色本身不足以重复收录。
- [ASRO](https://proceedings.mlr.press/v306/ke26b.html) 的 §3.4、附录 B.1 描述程序种群间的博弈。角色由两个程序池承担，外层选择种群与进化操作，未据此认定为多智能体协作。

### 本轮来源和限制

复查 [ICML 2026 论文集](https://proceedings.mlr.press/v306/)、[NeurIPS 2026 项目目录](https://neurips.cc/Downloads/2026)、[OpenReview](https://openreview.net/group?id=ICLR.cc/2027/Conference)、[AAAI 2027](https://aaai.org/conference/aaai/aaai-27/)、arXiv 和出版方记录。重新取得的 [LLM4AAD](https://github.com/CIAM-Group/awesome-llm4aad/tree/ef4095ca8893f1bf2d6d32fd34991bd0134ffdb0) 和 [FM4CO](https://github.com/ai4co/awesome-fm4co/tree/80e66d65fe3b2b411dbf5cc100a2c1f6cc309994) 与前次记录的提交一致。检索词覆盖 heuristic design、heuristic discovery、agentic heuristic、multi-agent heuristic design、algorithm discovery、heuristic evolution 等。检索结果有重复，无法由命中条目数推算独立论文数。

AAAI 2027 未取得完整官方论文清单，补查范围限于可公开检索到的记录及 arXiv 的作者备注。ICLR 2027 公开投稿按实际状态记录。部分 OpenReview 全文无法打开。[Jolly-MILP](https://neurips.cc/virtual/2026/poster/153103)、[CAMEO](https://openreview.net/forum?id=r7Q4nXtGBg) 等仅凭现有可访问材料未列入 C4。未将会议摘要或录用声明单独用作智能体决策的证据。

<a id="b-review"></a>

## 2026-12-14 · B 章按智能体能力重排

本次保留全部旧条目，新增 3 篇，独立论文由 83 篇增至 86 篇。B 的两张主表收录 10 篇。另有 10 篇列入[求解对照表](README.md#instance-solving-comparisons)。Albrecht 等的同一篇论文在 B2 和编程智能体评测中各出现一次，计数时只计一次。

| 位置 | 论文与证据 |
|---|---|
| [B1 · Planning and Search](README.md#b1-planning-and-search) | DRAGON、TASA、ReflecSched、A-DEC、PALL、LLM-ALNS。依据当前解、分解状态、模拟轨迹或历史动作收益决定下一步。 |
| [B2 · Tool Use](README.md#b2-tool-use) | RIFT、Albrecht 等的 mode A、AutoMIP、LLM4MIP。依据实验结果决定如何继续调用工具、修改程序或调整求解方案。AutoMIP 的实验树由框架管理。RIFT 对全局界的在线检查只确认支持材料非空。 |
| [求解对照](README.md#instance-solving-comparisons) | AFL、HeurAgenix、LLM4EO 转入流程对照。APEC、LDST、GRIMIP 转入配置对照。保留 Know the Ropes、TRAIL-LNS、Nominate-then-Adjudicate，并补入 IJCAI 2026 的割平面研究。 |

B 和 C 共享能力名称。B 按当前实例的解或界验收，C 按可复用算法或设计能力验收。B1 与 B2 的划分依据是论文重点展示的决策。TASA 有工具，但其 LLM 决定搜索策略，由程序分配具体工具。B2 关注智能体如何主动组织求解实验。

- [TASA §§3.3–3.4、图 2](https://arxiv.org/pdf/2610.14736v1#page=4) 说明策略选择和工具分配的分工。§4.1 给出标准 0–1 KP。严格在线装箱仍缺少核实过的 B 类主例。
- [ReflecSched §§5.2–5.3、图 6](https://arxiv.org/pdf/2508.01724v3#page=9) 将动态事件触发的模拟反思与日常派工分开。链接为 2026 年修订稿，日期按 [arXiv v1](https://arxiv.org/abs/2508.01724v1) 记为 2025-08。
- [割平面研究 §4.2](https://ijcai.org/proceedings/2026/0736.pdf#page=5) 的式 (6) 说明实际运行时在策略库中选择规则。按[论文集 BibTeX](https://ijcai.org/proceedings/2026/bibtex/736) 记录 2026-08。
- [PALL 全文 §3.4、图 3](https://lacuna.tiptreesystems.com/pdf/art_7fe29afb47c06f98b4b9543edec6d81b) 已复核在线动作与回报历史。按 §4.1 和附录，MIKS 指多维背包（Multidimensional Knapsack）。以 [NeurIPS 项目页](https://neurips.cc/virtual/2026/poster/150513) 核实会议信息。正式出版日期和 arXiv 首版日期均未确认，日期留作“—”。

<a id="a-review"></a>

## 2026-12-14 · 建模补检与三章分类调整

按产物确定角色，按反馈改变了哪项决策组织小节。建模、重建模和需求变更仍作为任务属性。A 的 22 篇旧文献全部保留，原核心 16 篇中 10 篇留在主表，6 篇转入[建模对照](README.md#modeling-comparisons)。补入 4 篇主表论文和 1 篇对照。全库从 86 增至 91 篇。

| 位置 | 本轮增加的正文证据 |
|---|---|
| [A2](README.md#a2-verification-and-reflection) | [Opt-Verifier §§4.2–4.4](https://arxiv.org/html/2605.29556v1) 从解和模型结构两侧给出评语。[MIRROR §3.2](https://arxiv.org/html/2602.03318) 根据执行错误与历史修订提示先修数学模型，再修代码。两者都含通用 OR 实验，不能把汇总成绩当成单项 CO 成绩。 |
| [A3](README.md#a3-memory-and-skill-evolution) | [Agora-Opt §§3.1–3.3](https://arxiv.org/html/2604.25847) 复用解题、调试与争议记录。[MAPLE §3 图 3](https://arxiv.org/html/2609.11636) 根据历史计划和新需求修改声明或评估逻辑。只计入模型更新，历史绑定由运行程序执行，不将其视为技能演化。 |
| 对照 | [人机协同建模 §3.2](https://arxiv.org/html/2612.14832) 由专家接手多次修订仍不合格的模型。另查 [EfficientOpt §3](https://arxiv.org/html/2609.38884)，主要用于基准构建和效率评估，未单列为主例。 |

本轮初筛时 A1、A2、A3 分别为 4、6、5 行。后续调整见[离线反馈复核](#offline-memory-review)。RLEA 在 A1 讲规划器选动作，在 A3 讲经验如何影响修改，去重后为 14 篇。OptiMind、OptiAgent、VERAS、LangNCO、LLM-Guided Evolutionary Search 和 ReFrame 的对照理由逐条列在 README。混合基准与明确的离散任务分列标注。A1 的调度编程案例体现工具辅助建模，未据此推断其能独立规划全部阶段。

B1 改为 Planning and Search，B2 保留 Tool Use。C1 改为 Planning and Reflection，MEMOIR 移至 C3。C3 改为 Memory and Self-Evolution，补充 SimpleEvol 和 RefineEvo 的记忆证据。C2 与 C4 保留。C1 至 C4 共 8、6、7、9 行，去重 23 篇。检索限公开可核查材料，未取得完整正文的旧条目继续标明证据限制。

<a id="offline-memory-review"></a>

## 2026-12-14 建模补检与离线反馈复核

本次集中补检 A 类。检索 arXiv、ICML 2026 论文集、ACL Anthology、NeurIPS 和公开 OpenReview 记录，重点查找 optimization modeling、reformulation、skill refinement、solver feedback、agentic information seeking。只根据可核对的方法描述归类。混合 OR 实验不能直接证明某个特定 CO 任务上的效果。

固定迭代次数、验证门槛和回滚规则可以与模型决策共存。复核时分别记录反馈来自哪里、LLM 能决定什么、固定程序决定什么，以及变化是否保留到下一道题。以下判定更新了初筛记录。

| 归类与变动 | 原文定位 | 判定依据 |
|---|---|---|
| A1 新增 | [Opt-Miner §3、表 7](https://proceedings.mlr.press/v306/liu26d.html) | 阅读检索结果或 Python 日志后，模型决定继续查资料、运行代码或提交建模程序。 |
| A2 对照转主表 | [OptiMind 表 3、正文 pp. 6–7](https://arxiv.org/pdf/2509.22979) | 仅纳入 self-correction 设置。模型可以根据 Gurobi 日志和上一次程序修正不等号等建模细节。 |
| A2 对照转主表 | [OptiAgent §2、图 1](https://arxiv.org/pdf/2607.05346) | 验证智能体指出遗漏、标明责任角色，专家据此返修。返回路径和重试上限预设。 |
| A2 新增 | [SAC-Opt §§3.5–3.6](https://proceedings.mlr.press/v306/zhang26cb.html) | 限 LLM 核验版本。核验模型判断语义是否一致，程序汇总错误集合，翻译模型局部重写并重新核验。 |
| A2 新增 | [OptiCycle 与 OptiState §§3.2–3.3](https://arxiv.org/pdf/2610.30917) | 同一论文。前者基于执行结果修改代码，后者还能同步修正显式数学模型及对应代码。 |
| A3 对照转主表 | [AutoREM §§4.2–4.3、图 2、算法 3](https://arxiv.org/pdf/2605.11813) | 离线阶段 Reflector 接收错误和回归反馈，提议增删改经验。DCC 控制提交，VBA 控制回滚。部署时整份记忆随上下文提供。应用集包含 LP 和 MILP。 |
| A3 新增 | [OptSkills §3.4](https://arxiv.org/pdf/2605.29829) | Phase II 根据正负轨迹修改或扩展技能库。与 [OptiSkill](https://aclanthology.org/2026.emnlp-main.1316/) 是两篇工作。 |

**暂未纳入主表的边界情况**

- [ArchOR](https://arxiv.org/pdf/2610.41909) 冻结 OptSkills 技能库，检索排序和仲裁本身不足以证明 A3 的技能更新。
- [Draft-and-Audit RL §4](https://proceedings.mlr.press/v306/min26g.html) 由草稿进入审查时没有中间执行反馈。终局奖励单独不足以证明与 AutoREM 相同的离线经验编辑机制。
- [EvoOptiGraph](https://arxiv.org/pdf/2606.26578) 重点在生成训练问题和模型适应。尚未从相关流程中确认由 LLM 自主编辑可复用建模经验。
- [VERAS](https://arxiv.org/pdf/2610.24329) 混合改模型、改算法和改善当前解。保留在对照区，理由是难以单独归因到建模决策。

[Opt-Verifier](https://proceedings.mlr.press/v306/liu26el.html) 更新为 ICML 2026。3 篇从对照转入，4 篇为清单新增。A1、A2、A3 分别有 5、10、7 条，RLEA 重复一次，A 去重后为 21 篇。B 10 篇，C 23 篇。全库去重后 95 篇，主表共 54 篇。
