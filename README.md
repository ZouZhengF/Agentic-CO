# LLM Agents for Combinatorial Optimization: A Brief Survey

This survey covers three roles of LLM agents in combinatorial optimization. **Modelers** formulate problems, **optimizers** solve individual instances, and **designers** develop reusable algorithms.

**Tasks.** We cover routing (TSP, CVRP), scheduling (JSSP, FJSP), packing and knapsack (BPP, OBPP, KP), and general MIP/MILP benchmarks, including formulations of independent set, vertex cover, and set covering.

<p align="center">
  <img src="figures/role-capability-taxonomy.png" width="660" alt="Three agent roles and nine research topics in combinatorial optimization, listed in the contents below">
</p>

## Contents

- **[Role–Capability Matrix](#role-capability-matrix)**
- **[A. Agent as Modeler](#a-agent-as-modeler)**
  - [A1. Planning-Guided Model Construction](#a1-planning-guided-model-construction)
  - [A2. Tool Use in Model Verification and Repair](#a2-tool-use-in-model-verification-and-repair)
  - [A3. Memory-Augmented Modeling](#a3-memory-augmented-modeling)
- **[B. Agent as Optimizer](#b-agent-as-optimizer)**
  - [B1. Planning-Guided Solution Search](#b1-planning-guided-solution-search)
  - [B2. Tool Use in Solver Orchestration](#b2-tool-use-in-solver-orchestration)
- **[C. Agent as Designer](#c-agent-as-designer)**
  - [C1. Planning-Guided Algorithm Search](#c1-planning-guided-algorithm-search)
  - [C2. Tool Use in Algorithm Design](#c2-tool-use-in-algorithm-design)
  - [C3. Skill and Harness Evolution](#c3-skill-and-harness-evolution)
  - [C4. Multi-Agent Collaboration](#c4-multi-agent-collaboration)

## Role-Capability Matrix

| Agentic Mechanism | A. Modeler | B. Optimizer | C. Designer |
| --- | --- | --- | --- |
| **Planning** | [A1. Planning-Guided Model Construction](#a1-planning-guided-model-construction) | [B1. Planning-Guided Solution Search](#b1-planning-guided-solution-search) | [C1. Planning-Guided Algorithm Search](#c1-planning-guided-algorithm-search) |
| **Tool Use** | [A2. Tool Use in Model Verification and Repair](#a2-tool-use-in-model-verification-and-repair) | [B2. Tool Use in Solver Orchestration](#b2-tool-use-in-solver-orchestration) | [C2. Tool Use in Algorithm Design](#c2-tool-use-in-algorithm-design) |
| **Reflection** | Diagnosis and correction of modeling errors | Analysis of failed moves and search stagnation | Critique of design choices and code |
| **Memory** | [A3. Memory-Augmented Modeling](#a3-memory-augmented-modeling) | Reuse of search history and operator rewards | Reuse of past programs and trial results |
| **Self-Evolution** | Evolution of modeling skills and reformulation rules | — | [C3. Skill and Harness Evolution](#c3-skill-and-harness-evolution) |
| **Collaboration** | Joint formulation and verification by agents | — | [C4. Multi-Agent Collaboration](#c4-multi-agent-collaboration) |

*Codes mark dedicated subsections. Other entries describe supporting mechanisms. A dash indicates insufficient evidence in this review.*

[PDF](figures/role-capability-matrix.pdf) · [PNG](figures/role-capability-matrix.png) · [LaTeX](figures/role-capability-matrix.tex)

## Research Timelines

Both figures show the same 54 studies and seven background papers. The first groups studies by their primary role. The second traces their development over time.

### By role

![Timeline by role with 21 modeling, 10 instance optimization and 23 algorithm design studies](figures/timeline-by-role.png)

### By stage

![Timeline showing the emergence, development and acceleration of research on LLM agents for combinatorial optimization](figures/timeline-by-stage.png)

The timelines use the first identified arXiv submission or publication date. PALL uses the NeurIPS program date. See the [paper and logo sources](figures/timeline-sources.csv). The timeline layouts draw on Xiu et al.’s surveys of [vehicle routing](https://arxiv.org/abs/2607.00604) and operations research. Role icons are adapted from [Lucide](figures/Lucide-LICENSE.txt).

## Agent Architecture

![An LLM agent receives a CO task, takes actions and uses feedback from the environment to guide its next decision](figures/agent-architecture.png)

The architecture adapts Fig. 2 of [Zhou et al., Self-Evolving Coding Agents](https://arxiv.org/abs/2608.03392v4). The architecture and taxonomy reuse pictograms from that figure.

## How to Read This List

The reading list includes **95 distinct papers** across the main tables, comparisons, evaluations and pending checks. Each paper counts once, even when it appears in several sections.

Start with the output. The modeler produces a formulation, the optimizer solves the current instance, and the designer creates a reusable method. The same capability can support several roles. Planning determines what to build in A1, where to search in B1 and how to change an algorithm in C1. The third column identifies what the agent observes and what it decides.

In the paper tables, **Problem** lists representative tasks. **Date** links to the publication date in the proceedings or publisher record. If that date is unavailable, we use the first arXiv submission date and mark this fallback for conference papers. A year alone means only the year was verified. A dash means neither date was confirmed. Paper links can point to a later version.

**Capabilities can overlap.** Planning sets the next action. Reflection interprets feedback. Memory retrieves earlier evidence. Tool use obtains new observations or runs an experiment. Self-evolution updates reusable skills or control policies. Collaboration lets one agent change another’s decision. A paper may appear under multiple headings when each entry explains a different decision.

**Selection.** Feedback can change a specific formulation during execution or a reusable modeling skill during offline adaptation. A fixed retry limit still allows the model to choose what to repair. Retrieval alone or a terminal reward alone does not demonstrate feedback-guided revision. Main tables identify an observation, a decision by an LLM or agent and the resulting change. Comparison tables document narrower mechanisms, external controllers and evidence limits.

The [pending full-text checks](#pending-full-text-checks) identify what still needs verification. These records count toward the reading list.

For studies with several workflows, classify each experiment by its output. In [Albrecht et al. §5.3](https://arxiv.org/html/2611.17682), mode A returns a schedule for one instance and appears in [B2](#b2-tool-use-in-solver-orchestration). The experiments on developing reusable solvers appear under [Coding agent evaluations](#coding-agent-evaluations).

## A. Agent as Modeler

**The agent builds or changes the model a solver receives.** Formulation starts with requirements or data. Reformulation starts with an existing model and seeks a better representation of the same problem. A change in requirements calls for a model update. All three tasks can involve planning, verification and memory.

**Reading the workflow diagrams.** Solid red arrows show actions, dashed green arrows show feedback, dotted blue arrows show memory access or reuse, and purple dash-dotted arrows show messages between agents. Each diagram illustrates how mechanisms can work together. Individual studies may use only a subset.

![Planning model construction, verifying and repairing formulations with tools, and reusing modeling experience.](figures/A-modeling-workflow-v2.png)

*Model checks (A2) can prompt a new formulation decision (A1). Modeling memory (A3) supplies prior rules and can retain verified repairs.*

[Download SVG](figures/A-modeling-workflow-v2.svg) · [Download PNG](figures/A-modeling-workflow-v2.png) · [Modeling comparisons](#modeling-comparisons)

The tables cover **21 distinct papers**. RLEA illustrates two decisions. Mixed OR benchmarks include several problem types, so their aggregate scores do not establish performance on a specific discrete task.

### A1. Planning-Guided Model Construction

Which part of the formulation should the agent build, test or look up next? A tool call is relevant here when it changes how the agent constructs the model.

| Paper | Problem | Modeling decision | Venue | Date |
|---|---|---|---|---|
| [PEARL: Solver-in-the-Loop Interactive Optimization Modeling from Natural Language](https://arxiv.org/html/2607.18256v2) | MILP, mixed OR | PEARL decides when to run a partial model, what to test and whether to revise variables or constraints before returning it. §3, Fig. 2. | [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/152032) | [2026-07](https://arxiv.org/abs/2607.18256v1) (arXiv v1) |
| [Opt-Miner: Empowering Information-Seeking Agent with Tree-Guided Data Synthesis for Optimization Modeling](https://proceedings.mlr.press/v306/liu26d.html) | Mixed OR, MILP | Opt-Miner reads retrieved documents or Python logs and chooses whether to search again, execute code or finalize the solver program. §3, Table 7. | [ICML 2026](https://proceedings.mlr.press/v306/liu26d.html) | [2026-09](https://proceedings.mlr.press/v306/liu26d.html) |
| [DRoC: Elevating Large Language Models for Complex Vehicle Routing via Decomposed Retrieval of Constraints](https://proceedings.iclr.cc/paper_files/paper/2025/file/73d6c3e4b214deebbbf8256e26d2cf45-Paper-Conference.pdf) | CVRP, rich VRP | After an execution error, the DRoC router chooses debugging or document retrieval. The generator uses the traceback or example to implement constraints. | ICLR 2025 | [2025](https://proceedings.iclr.cc/paper_files/paper/2025/file/73d6c3e4b214deebbbf8256e26d2cf45-Paper-Conference.pdf) |
| [Reinforcement Learning Enhanced LLM Agents for Complex Vehicle Routing Problems](https://arxiv.org/html/2609.00859v1) | 48 VRP variants | RLEA’s learned planner selects refinement, retrieval or memory reuse from execution history. The LLM implements the change. §4.2. | [PPSN 2026](https://doi.org/10.1007/978-3-032-36217-9_21) | [2026-09](https://arxiv.org/abs/2609.00859v1) (arXiv v1) |
| [Agentic AI-Assisted Modeling for Production Scheduling: Assessment in Constraint Programming](https://arxiv.org/html/2610.10184) | JSSP, FJSP, flow shop | Coding agents consult CP Optimizer documentation through MCP and revise scheduling models using execution traces. §§3–4, Table 7. | arXiv | [2026-10](https://arxiv.org/abs/2610.10184v1) |

### A2. Tool Use in Model Verification and Repair

What evidence prompts the agent to repair a model? A simulator or SMT solver can expose a mismatch. Some workflows run checks automatically and let the agent choose the repair. We also cover reformulations motivated by solver performance. Passing finite tests alone cannot establish equivalence.

| Paper | Problem | Check and revision | Venue | Date |
|---|---|---|---|---|
| [NEMO: Execution-Aware Optimization Modeling via Autonomous Coding Agents](https://arxiv.org/html/2601.21372) | Scheduling, mixed OR | NEMO revises model code using execution and simulation results. The simulator and optimizer share a problem description, so both can miss the same requirement. §§3.5–3.7. | [ICML 2026](https://proceedings.mlr.press/v306/song26z.html) | [2026-09](https://proceedings.mlr.press/v306/song26z.html) |
| [OptiMind: Improving Small Language Models for Optimization Modeling through Formulation Guidance and Multi-Turn Learning](https://arxiv.org/html/2509.22979v3) | Mixed OR, CVRPTW example | In the self-correction setting, OptiMind reads the previous program, runtime errors and Gurobi logs and decides what to revise, such as the direction of an inequality. Single-pass generation is excluded. Table 3, pp. 6–7. | [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/152943) | [2025-09](https://arxiv.org/abs/2509.22979v1) (arXiv v1) |
| [SAC-Opt: Semantic Anchors for Iterative Correction in Optimization Modeling](https://proceedings.mlr.press/v306/zhang26cb.html) | Mixed OR | In the LLM-verifier variant, the verifier compares reconstructed constraints and objectives with the original requirements. The translator regenerates mismatched code segments and the system checks them again. §§3.5–3.6. | [ICML 2026](https://proceedings.mlr.press/v306/zhang26cb.html) | [2026-09](https://proceedings.mlr.press/v306/zhang26cb.html) |
| [OptiAgent: End-to-End Optimization Modeling via Multi-Agent Iterative Refinement](https://arxiv.org/html/2607.05346) | LP, MILP, NLP | The validation agent flags a missing or incorrect requirement and names the responsible agent. A specialist revises the formulation within fixed retry paths. §2, Fig. 1. | arXiv | [2026-07](https://arxiv.org/abs/2607.05346v1) |
| [Harnessing Language Models as Optimization Modeling Agents](https://arxiv.org/pdf/2610.30917) | Mixed OR | OptiCycle uses execution results to choose the next code action. OptiState also lets the model revise stored variable definitions and constraints and propagate those edits into solver code. §§3.2–3.3, Table 1. | arXiv | [2026-10](https://arxiv.org/abs/2610.30917v1) |
| [ORSMT: Unleashing the Potential of Satisfiability Modulo Theories for Semantic Verification and Repair in LLM-Based Optimization](https://arxiv.org/html/2610.29145) | Mixed OR | In the revision branch, ORSMT supplies SMT counterexamples to the LLM to repair disagreements between requirements, math and code. Direct reconstruction is separate. §4, Fig. 1. | arXiv | [2026-10](https://arxiv.org/abs/2610.29145v1) |
| [Opt-Verifier: Unleashing the Power of LLMs for Optimization Modeling via Dual-Side Verification](https://arxiv.org/html/2605.29556v1) | Mixed OR | Opt-Verifier critiques an interpretation of the solution and checks model structure. The revision LLM uses these comments to change the formulation. §§4.2–4.4. | [ICML 2026](https://proceedings.mlr.press/v306/liu26el.html) | [2026-09](https://proceedings.mlr.press/v306/liu26el.html) |
| [MIRROR: A Multi-Agent Framework with Iterative Adaptive Revision and Hierarchical Retrieval for Optimization Modeling in Operations Research](https://arxiv.org/html/2602.03318) | Mixed OR | In MIRROR, the modeling agent uses execution errors and prior repair notes to revise the math. A separate agent then updates code against that model. §3.2, Figs. 5–6. | arXiv | [2026-02](https://arxiv.org/abs/2602.03318v1) |
| [FormuEvo: LLM-Guided Evolution for Discovering Solver-Efficient Mixed-Integer Programming Formulations](https://aclanthology.org/2026.emnlp-main.221.pdf) | TSP, JSSP, MIP | FormuEvo diagnoses bottlenecks from solver logs and proposes changes to variables, constraints or relaxations. An evolutionary controller selects candidates. §§3.2–3.4. | EMNLP 2026 | [2026-10](https://aclanthology.org/2026.emnlp-main.221/) |
| [Improving Constraint Models with LLM Agents](https://arxiv.org/html/2608.08127v2) | CP, TSP | The agent proposes an alternative CP model, tests solutions against the original and diagnoses runtime or validation failures before trying again. Fig. 1. | [ICTAI 2026](https://ictai.computer.org/2026/wp-content/uploads/sites/7/2026/10/ICTAI-Conference-Program.pdf#page=2) | [2026-08](https://arxiv.org/abs/2608.08127v1) (arXiv v1) |

### A3. Memory-Augmented Modeling

What can a later modeling decision reuse? A memory may preserve an accepted assignment, a repair or an entire debate. AutoREM updates individual reformulation rules offline. OptSkills refines skills for problem families. OptiSkill maintains a hierarchical skill bank. Skill evolution additionally changes the guidance available for future models.

| Paper | Problem | Memory and reuse | Venue | Date |
|---|---|---|---|---|
| [Automated Reformulation of Robust Optimization via Memory-Augmented Large Language Models](https://arxiv.org/html/2605.11813) | Robust LP/MILP | AutoREM’s Reflector uses failed derivations and solver feedback to add, edit or delete experience offline. Validation gates commit or roll back edits. At inference, the memory is fixed. §§4.2–4.3, Fig. 2, Alg. 3. | NeurIPS 2026 | [2026-05](https://arxiv.org/abs/2605.11813v1) (arXiv v1) |
| [OptSkills: Learning Generalizable Optimization Skills from Problem Archetypes via Cluster-Based Distillation](https://aclanthology.org/2026.findings-emnlp.394/) | Mixed OR | OptSkills analyzes successful and failed rollouts. During skill learning, an LLM revises a matching skill or distills a new one for an uncovered problem archetype. Test-time use is separate. §§3.3–3.4. | Findings of EMNLP 2026 | [2026-10](https://aclanthology.org/2026.findings-emnlp.394/) |
| [OptiSkill: A Hierarchical and Evolving SkillBank for LLM-Based Optimization Modeling](https://aclanthology.org/2026.emnlp-main.1316.pdf) | Mixed OR, TSP case | OptiSkill turns successful revisions into new or repaired skills. Batch checks govern which updates enter the SkillBank. §§2.2–2.3, Appendix C.1. | EMNLP 2026 | [2026-10](https://aclanthology.org/2026.emnlp-main.1316/) |
| [From Soliloquy to Agora: Memory-Enhanced LLM Agents with Decentralized Debate for Optimization Modeling](https://arxiv.org/html/2604.25847) | Mixed OR | Agora-Opt reuses verified formulations, debugging records and earlier debates to help teams resolve disagreements. §§3.1–3.3. | arXiv | [2026-04](https://arxiv.org/abs/2604.25847v1) |
| [Reinforcement Learning Enhanced LLM Agents for Complex Vehicle Routing Problems](https://arxiv.org/html/2609.00859v1) | 48 VRP variants | RLEA draws on patterns distilled from successful and failed VRP attempts to correct constraint implementations. The planner controls access to memory. §§4.2–4.3. | [PPSN 2026](https://doi.org/10.1007/978-3-032-36217-9_21) | [2026-09](https://arxiv.org/abs/2609.00859v1) (arXiv v1) |
| [MAPLE: Memory-Augmented Planning with Language and Evolution](https://arxiv.org/html/2609.11636) | Routing, scheduling | MAPLE uses accepted plans to resolve requests such as keeping a customer on the same vehicle. The model edits affected declarations or evaluation logic. A fixed runtime validates and commits the edit. §3, Fig. 3. | arXiv | [2026-09](https://arxiv.org/abs/2609.11636v1) |
| [OptMaster: A DAG-Based Framework for Formulation and Heuristic Discovery in Optimization](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lin26i/lin26i.pdf) | Mixed OR | OptMaster combines parent formulations, verifier outputs and debugging context within one search. The controller samples parents. Only the formulation experiments appear here. §§3.2–3.3, §4.2.2. | [ICML 2026](https://proceedings.mlr.press/v306/lin26i.html) | [2026-09](https://proceedings.mlr.press/v306/lin26i.html) |

## B. Agent as Optimizer

**The goal is a solution or a bound for the current instance.** The agent can write code, revise a plan, or call a solver. To classify the work, check what the experiment evaluates. For example, [TASA](https://arxiv.org/pdf/2610.14736v1#page=4) uses search history to improve a route. [PathWise](https://arxiv.org/html/2601.20539v2) uses a history of programs to design a heuristic for other instances.

![Planning the next search move and choosing solver tools for the current instance.](figures/B-instance-solving-workflow-v2.png)

*The agent chooses a search move (B1) and a tool to execute it (B2). Feasibility, objective value and remaining budget guide the next move on the same instance.*

[Download SVG](figures/B-instance-solving-workflow-v2.svg) · [Download PNG](figures/B-instance-solving-workflow-v2.png) · [Related methods and comparisons](#instance-solving-comparisons)

The two tables cover **10 papers**. When a study demonstrates both capabilities, its placement reflects the decision we examine.

- **B1 · Planning-Guided Solution Search** — How do current observations and past attempts change the next search decision?
- **B2 · Tool Use in Solver Orchestration** — Which tool or experiment does the agent choose, and how does it use the result?

### B1. Planning-Guided Solution Search

Search planning ranges from organizing several steps to choosing the next move within a fixed search. We identify single-step choices, such as operator selection, separately from explicit multi-step plans. A failed route repair, a simulated schedule, or a sequence of unproductive moves can change the next decision. In TASA, for example, the LLM chooses a strategy such as repair or escape. A separate selection rule chooses the tool that executes it.

| Paper | Problem | Search decision | Venue | Date |
|---|---|---|---|---|
| [DRAGON: LLM-Driven Decomposition and Reconstruction Agents for Large-Scale Combinatorial Optimization](https://arxiv.org/html/2601.06502v2) | TSP, CVRP, offline BPP, multiple knapsack | The decomposer picks a region of the current solution. The reconstructor uses previous infeasible attempts and their causes to propose a replacement. Fig. 1, Algorithm 1, §4. | [AAMAS 2026](https://doi.org/10.65109/SBAY6258) | [2026-05](https://ink.library.smu.edu.sg/sis_research/11394/) |
| [Think in Strategies, Act with Tools: Traceable Agentic Optimization for Combinatorial Problems](https://arxiv.org/pdf/2610.14736v1) | TSP, CVRP, KP, JSSP | TASA uses feasibility, recent gains, stagnation, tool outcomes and remaining budget to choose whether to rebuild, repair, polish or escape. §§3.3–3.4, Fig. 2. | arXiv | [2026-10](https://arxiv.org/abs/2610.14736v1) |
| [ReflecSched: Solving Dynamic Flexible Job-Shop Scheduling via LLM-Powered Hierarchical Reflection](https://arxiv.org/pdf/2508.01724v3) | Dynamic FJSP | After a disruption, the LLM compares good and bad simulated schedules. It combines the resulting lessons with the current shop state to choose an operation and a machine. §§5.2–5.3, Fig. 6. | arXiv | [2025-08](https://arxiv.org/abs/2508.01724v1) |
| [Adaptive Cluster-First Route-Second Decomposition for Industrial-Scale Vehicle Routing](https://arxiv.org/pdf/2606.31820v1) | Heterogeneous CVRP | A-DEC uses cluster compactness, demand–capacity balance and invalid-action warnings to split a cluster, redo a partition or stop. OR-Tools solves and refines the routes. §§3.2–3.3, Algorithm 1. | arXiv | [2026-06](https://arxiv.org/abs/2606.31820v1) |
| [Process-Aware LNS for Large-Scale MILP via Context-Enhanced Fine-Tuned LLM-driven Selector](https://openreview.net/forum?id=hXb3PI8MAB) | SC, MVC, MIS, MIKS | At solve time, PALL uses the current state and recent operator–reward pairs to choose an existing operator. A sub-MIP solver repairs the neighborhood. [§3.4, Fig. 3](https://lacuna.tiptreesystems.com/pdf/art_7fe29afb47c06f98b4b9543edec6d81b). | [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/150513) | — |
| [Representing Search State to a Large Language Model: A Structured Telemetry Interface for Runtime Control of Adaptive Large Neighbourhood Search](https://www.mdpi.com/2079-8954/14/10/1200) | MD-CVRPTW | Every 50 iterations, the LLM-ALNS supervisor uses progress, acceptance and stagnation to adjust destroy size, operator weights or temperature within limits. ALNS executes the moves. §§4.1–4.4, §5.1. | *Systems*, 2026 | [2026-09](https://www.mdpi.com/2079-8954/14/10/1200/notes) |

### B2. Tool Use in Solver Orchestration

The agent chooses what to inspect, which solver or program to run, and how to act on the result. In RIFT, for example, the agent identifies structure in a MIP instance, writes a specialized enumeration routine and submits a solution for independent checking.

| Paper | Problem | Tool and solving decision | Venue | Date |
|---|---|---|---|---|
| [Mixed-Integer Programming with LLM-Driven Solve-Time Algorithm Design](https://arxiv.org/html/2612.10892v1) | MIPLIB 2017 | RIFT uses solve status, bounds and experiment results to try a decomposition, specialized code or a proof. A checker validates primal solutions. Global bound claims need separate review. §§3.2–3.5, Fig. 3. | arXiv | [2026-12](https://arxiv.org/abs/2612.10892v1) |
| [Agent-written heuristics versus commercial solvers on unsolved job-shop benchmark instances](https://arxiv.org/html/2611.17682) | JSSP, FJSP | In mode A, the agent reads program output and revises its approach, including a switch to fixed-makespan feasibility search. An independent checker verifies the schedule. §§5.3, 6.2, 7.1. | arXiv | [2026-11](https://arxiv.org/abs/2611.17682v1) |
| [Autoresearch in Mixed-Integer Linear and Nonlinear Programming](https://arxiv.org/html/2609.39360) | MIPLIB | AutoMIP uses experiment records and saved code to propose and test new hypotheses. The controller manages the experiment tree and samples alternative directions. §§3.2–3.4, Algorithm 1, §4.1. | [ICLR 2027 submission](https://acceptodds.com/papers/iclr2027-49156) | [2026-09](https://arxiv.org/abs/2609.39360v1) (arXiv v1) |
| [How Much Can Large Language Models Help Solve MIPs?](https://arxiv.org/html/2611.38194) | MIPLIB 2017 | LLM4MIP uses screening results and known solutions to guide literature searches, code and solver calls. Primal solutions are checked on the original model. Many dual claims require manual review. §§2.2–2.3, 3.1. | arXiv | [2026-11](https://arxiv.org/abs/2611.38194v1) |

## C. Agent as Designer

![Four complementary mechanisms for algorithm design: planning the search, choosing tools, evolving skills and harnesses, and coordinating multiple agents.](figures/C-algorithm-design-workflow-v2.png)

*Planning (C1) and tool use (C2) can both benefit from reusable skills and workflows (C3) and from collaboration (C4). The proposer, reviewer and integrator illustrate one possible team structure.*

[Download SVG](figures/C-algorithm-design-workflow-v2.svg) · [Download PNG](figures/C-algorithm-design-workflow-v2.png)

*Pictograms in the A, B and C workflow diagrams are from Fig. 2 of [Zhou et al., Self-Evolving Coding Agents](https://arxiv.org/abs/2608.03392v4).*

**The agent designs a reusable algorithm or improves how future algorithms are designed.** Each entry identifies the evidence the agent receives and the decision it can change. The four tables contain **23 distinct papers across 28 entries**. Each repeated entry illustrates a different decision.

[Related methods](#related-llm-based-algorithm-design-methods) illustrate how a framework can supply feedback, select operators, or manage memory. [Coding agent evaluations](#coding-agent-evaluations) report what existing agents can achieve under a given protocol.

- **C1 · Planning-Guided Algorithm Search.** Which design should the agent try next? PathWise uses scores, derivation history, and critique to choose parents and propose an edit. [§3 and Fig. 2](https://arxiv.org/html/2601.20539v2)
- **C2 · Tool Use in Algorithm Design.** What should the agent inspect or test? AgenticEvolve writes and runs diagnostic scripts before submitting a candidate. [§III-B](https://arxiv.org/html/2610.31326)
- **C3 · Skill and Harness Evolution.** Which skill or workflow module changes for subsequent designs? HEMO revises the modules that guide operator design, including how the system retrieves evidence. [§IV and Fig. 2](https://arxiv.org/html/2610.40023)
- **C4 · Multi-Agent Collaboration.** How does one agent influence another’s decision? EpicCO scouts send successful changes to a lead agent, which adapts and retests them. [§IV-C and Fig. 4](https://arxiv.org/html/2612.02477v1)

### C1. Planning-Guided Algorithm Search

The agent uses scores, earlier attempts and critiques to choose a direction, refine a design or stop. SimpleEvol compresses its history, while RefineEvo retrieves both positive and negative experiences. C3 covers changes to the design process itself.

| Paper | Problem | Design decision | Venue | Date |
|---|---|---|---|---|
| [PathWise: Planning through World Model for Automated Heuristic Design via Self-Evolving LLMs](https://arxiv.org/html/2601.20539v2) | TSP, CVRP, KP, BPP, OBPP | The policy agent uses scores, derivation history, and critique to select parent programs and specify how to change them. §§3.2, 3.4, Fig. 2. | ICML 2026 | [2026-09](https://proceedings.mlr.press/v306/gungordu26a.html) |
| [RefineEvo: Planning-Guided Heuristic Evolution with Bidirectional Experience](https://arxiv.org/html/2607.11358v1) | CVRP, CVRP-ACO, TSP, OBPP | The planner uses population and operator statistics to choose a search mode and operators. The evolver retrieves positive and negative experiences for the edit. §§3.2–3.3, Algorithm 1. | ICML 2026 | [2026-09](https://proceedings.mlr.press/v306/wu26ap.html) |
| [SimpleEvol: An Agent-Loop Framework for LLM-Driven Automated Heuristic Design with Minimal Human Priors](https://arxiv.org/html/2609.37172v3) | TSP, CVRP-ACO, FSSP | The LLM uses scores, errors, and compressed trial notes to decide which idea to extend or abandon. The framework evaluates each proposal. §4, Figs. 1, 5, 8. | NeurIPS 2026 | [2026-09](https://arxiv.org/abs/2609.37172v1) (arXiv v1) |
| [HeurEvo: Agentic Evolution of Hybrid Solver-Augmented Heuristics for Time-Critical Mathematical Optimization](https://arxiv.org/html/2609.36303v1) | TSP, CVRP | When progress stalls, the planner uses execution reports to replace or reorder solver steps. A bandit selects the island to evaluate. §3.2, Fig. 2. | arXiv | [2026-09](https://arxiv.org/abs/2609.36303v1) |
| [BRAPO: Alternating Belief Refinement and Program Optimization for Sample-Efficient LLM-Guided Program Search](https://arxiv.org/pdf/2611.39790v1) | AHC027 routing, MaxSAT | Researcher agents revise hypotheses and forecast scores after pilot trials. The host selects pilots and the candidate for formal evaluation. §3, Algorithm 1. | arXiv | [2026-11](https://arxiv.org/abs/2611.39790v1) |
| [ReVEL: Multi-Turn Reflective LLM-Guided Heuristic Evolution via Structured Performance Feedback](https://aclanthology.org/2026.findings-emnlp.1030/) | TSP, CVRP-ACO, BPP | The LLM uses grouped scores and repeated failures to choose between exploring a new heuristic family and refining the current one. §3.3, Algorithm 1. | Findings of EMNLP 2026 | [2026-10](https://aclanthology.org/2026.findings-emnlp.1030/) |
| [Revisiting Learning to Delegate: LLM Discovered Heuristics for Large-Scale Vehicle Routing](https://arxiv.org/html/2611.31090v1) | CVRP | The LLM uses prior hypotheses, validity checks, and route-cost reductions to propose a new subproblem-selection rule. The framework screens and retests proposals. §3, Algorithm 2. | arXiv | [2026-11](https://arxiv.org/abs/2611.31090v1) |
| [Harmonizing Real-Time Constraints and Long-Horizon Reasoning: An Asynchronous Agentic Framework for Dynamic Scheduling](https://arxiv.org/html/2605.29262) | Dynamic FJSP | In RACE-Sched, the reflector interprets sandbox results and decides whether to continue improving a dispatch rule. Fixed tests govern deployment. §4.2, Eq. (12). | IJCAI 2026 main track | [2026-08](https://www.ijcai.org/proceedings/2026/684) |
| [Memory-Guided Tree Search with Cross-Branch Knowledge Transfer for LLM Solver Synthesis](https://arxiv.org/pdf/2605.17539) | PVRP | MEMOIR summarizes branch failures as designs to avoid. The proposer uses these lessons to start the next branch. The tree controller chooses repair or improvement. §3.2, Table 2. | arXiv | [2026-05](https://arxiv.org/abs/2605.17539v1) |
| [Dream-COP: Guiding Algorithm Discovery for Combinatorial Optimization Problems in an Experience World](https://arxiv.org/html/2610.36618v1) | TSP, KP, BPP, FSSP | The policy agent uses search-tree replay to revise executable policies for opening branches, continuing a branch, or stopping. The selected policy steers the next real search. §§3.1–3.5, Fig. 2. | arXiv | [2026-10](https://arxiv.org/abs/2610.36618v1) |

### C2. Tool Use in Algorithm Design

The agent chooses what to inspect, which experiment to run, or when to submit a candidate. Automatic evaluation after every generation provides feedback. To qualify here, the agent must choose how or when to gather evidence.

| Paper | Problem | Tool and design decision | Venue | Date |
|---|---|---|---|---|
| [AHD Agent: Agentic Reinforcement Learning for Automatic Heuristic Design](https://arxiv.org/html/2605.08756v2) | CVRP, CVRP-ACO | The agent uses evaluation feedback and its remaining budget to decide whether to inspect instances, compare code, revise, or submit. Fig. 3, Table 4. | arXiv | [2026-05](https://arxiv.org/abs/2605.08756v1) |
| [AlgoEvo: Self-Evolving Agentic Search for Automated Algorithm Discovery](https://arxiv.org/html/2609.15820v1) | CVRP | Given recent edits and diagnostic results, the agent chooses when to read code, edit operators, diagnose failures, or evaluate a candidate. Fig. 2, Algorithm 1. | arXiv | [2026-09](https://arxiv.org/abs/2609.15820v1) |
| [AgenticEvolve: Evolutionary Program Search with Persistent Language Model Agents that Design and Run Experiments](https://arxiv.org/html/2610.31326) | OBPP, dynamic JSSP | Between submissions the agent writes and runs diagnostic scripts, inspects the results, and chooses which revision to submit for formal evaluation. §III-B–D. | arXiv | [2026-10](https://arxiv.org/abs/2610.31326v1) |
| [EpicCO: Evolving Frontier Solvers for Combinatorial Optimization with LLM Agents](https://arxiv.org/html/2612.02477v1) | CVRP, JSSP, 2D BPP, MWIS | Each island agent can build and test edits on development instances before submission. A paired statistical test governs acceptance. §IV-A–B. | arXiv | [2026-11](https://arxiv.org/abs/2612.02477v1) |
| [OR-Agent: Bridging Evolutionary Search and Structured Research for Automated Heuristic Design](https://arxiv.org/html/2602.13769v4) | TSP, CVRP, BPP | When aggregate metrics leave a failure unexplained, the experiment agent can request new callbacks to collect evidence before revising code or parameters. §2.4. | arXiv | [2026-02](https://arxiv.org/abs/2602.13769v1) |
| [Agentic MIP Research: Accelerated Constraint Handler Generation](https://arxiv.org/html/2605.09186) | MILP, MIPLIB | The agent runs SCIP with and without a plugin, reads logs and statistics, and chooses what to debug or which constraint pattern to investigate next. §§3.1–3.4. | arXiv | [2026-05](https://arxiv.org/abs/2605.09186v1) |

### C3. Skill and Harness Evolution

A skill supplies reusable design guidance. A harness controls how the agent carries out design work. Here the system updates that guidance or a decision module and uses it in subsequent design attempts. C1 covers the reuse of search history.

| Paper | Problem | Skill or harness update | Venue | Date |
|---|---|---|---|---|
| [AutoSECO: Automated Skill Evolution for Cross-Problem Combinatorial Optimization with General-Purpose LLM Agents](https://arxiv.org/html/2611.30139v1) | TSP, CVRP | The evolver traces solver gaps back to development decisions and revises the guidance when warranted. A fresh agent builds a solver to test the revision. §III, Fig. 1, Algorithm 1. | arXiv | [2026-11](https://arxiv.org/abs/2611.30139v1) |
| [AlgoEvo: Self-Evolving Agentic Search for Automated Algorithm Discovery](https://arxiv.org/html/2609.15820v1) | CVRP | After evaluation, the system consolidates patterns that worked across tasks into the Design Skill Hub. Later agents load guidance for the new task. Fig. 2, Algorithm 1, lines 1 and 15. | arXiv | [2026-09](https://arxiv.org/abs/2609.15820v1) |
| [HEMO: Harness Self-Evolution for Multi-Objective Combinatorial Optimization](https://arxiv.org/html/2610.40023) | MO-TSP, MO-CVRP, MO-KP, MO-FJSP | A bandit selects a harness module. Agents use recent traces to propose and implement a revision, then test it in an operator-design run. §IV, Fig. 2, Algorithm 1. | arXiv | [2026-10](https://arxiv.org/abs/2610.40023v1) |

### C4. Multi-Agent Collaboration

We include studies that explicitly frame their own algorithm design method as multi-agent and make interaction central to the search. For each study, we trace how one agent’s output changes another agent’s next decision. Assigning several role names, calling a fixed evaluator, or running independent samples alone is insufficient.

**Role specialization and review.** Who chooses a design direction, who implements it, and where does criticism go?

| Paper | Problem | Multi-agent collaboration | Venue | Date |
|---|---|---|---|---|
| [PathWise: Planning through World Model for Automated Heuristic Design via Self-Evolving LLMs](https://arxiv.org/html/2601.20539v2) | TSP, CVRP, KP, BPP, OBPP | The policy critic guides parent and edit selection. The world model critic guides how the generator implements the next edit. §§3.2, 3.4, Fig. 2, Table 3. | ICML 2026 | [2026-09](https://proceedings.mlr.press/v306/gungordu26a.html) |
| [RefineEvo: Planning-Guided Heuristic Evolution with Bidirectional Experience](https://arxiv.org/html/2607.11358v1) | CVRP, CVRP-ACO, TSP, OBPP | The planner selects operators. The reflector compares parents with offspring and stores positive and negative experiences for the evolver to retrieve. Fig. 1, Algorithm 1. | ICML 2026 | [2026-09](https://proceedings.mlr.press/v306/wu26ap.html) |
| [An LLM-Driven Multi-Agent Evolution Framework for Solver Code Generation in Job Shop Scheduling](https://doi.org/10.3390/math14112010) | JSSP | In MAEF, a seed agent initializes the solver pool. A reflection agent uses execution histories to guide the operator agent’s next crossover or mutation. §§2.2, 3.2–3.3, Table 4. | *Mathematics* | [2026-06](https://doi.org/10.3390/math14112010) |
| [OR-Agent: Bridging Evolutionary Search and Structured Research for Automated Heuristic Design](https://arxiv.org/html/2602.13769v4) | TSP, CVRP, BPP | The lead coordinates idea, code, and experiment agents. Trial outcomes inform branch expansion and backtracking. Research teams share a heuristic database. Fig. 1, §§2.1–2.3. | arXiv | [2026-02](https://arxiv.org/abs/2602.13769v1) |
| [HMACE: Heterogeneous Multi-Agent Collaborative Evolution for Combinatorial Optimization](https://arxiv.org/html/2605.07214v1) | TSP, OBPP, PFSP | A proposer uses archive examples to suggest strategies for a generator to implement. Programmed evaluation and archive updates determine the evidence for the next round. §§3.2–3.3, Fig. 2, Table 4. | arXiv | [2026-05](https://arxiv.org/abs/2605.07214v1) |
| [A multi-agent framework powered by large language models for automatic heuristic design](https://doi.org/10.1016/j.swevo.2026.102487) | CVRP-ACO | In ARES, the theorist proposes a hypothesis. The critic tests it by ablation or a parameter scan. The theorist uses the results to guide the experimenter’s next program. §3.1, Fig. 1. | *Swarm and Evolutionary Computation* | [2026-08](https://doi.org/10.1016/j.swevo.2026.102487) |

**Collaborative search and integration.** How do agents combine independent ideas or learn from competing implementations?

| Paper | Problem | Multi-agent collaboration | Venue | Date |
|---|---|---|---|---|
| [RoCo: Role-Based LLMs Collaboration for Automatic Heuristic Design](https://arxiv.org/pdf/2512.03762v1) | TSP, CVRP, BPP | An explorer and an exploiter revise proposals after critique. An integrator combines their strongest designs. §§3.4–3.5, Fig. 1, Table 3. | *IEEE Transactions on Artificial Intelligence* | [2026-11](https://doi.org/10.1109/TAI.2026.3730656) |
| [EpicCO: Evolving Frontier Solvers for Combinatorial Optimization with LLM Agents](https://arxiv.org/html/2612.02477v1) | CVRP, JSSP, 2D BPP, MWIS | Two scouts share search directions and transfer accepted patches. The lead adapts each patch to its current solver and resubmits it for a paired test. §§IV-C, VI-C, Fig. 4. | arXiv | [2026-11](https://arxiv.org/abs/2612.02477v1) |
| [MOTIF: Multi-strategy Optimization via Turn-based Interactive Framework](https://arxiv.org/pdf/2508.03929v2) | TSP, CVRP, BPP | Two agents take turns improving a component using both players’ code and histories. An external controller chooses the component. §§4.1–4.3, Fig. 2, Table 2. | AAAI 2026 | [2026-03](https://doi.org/10.1609/aaai.v40i43.41028) |

**Evidence for collaboration.** [PathWise, Table 3](https://arxiv.org/html/2601.20539v2) removes the two critics separately and together. [EpicCO, Fig. 4](https://arxiv.org/html/2612.02477v1) compares coordinated search with the best of three independent runs. The former tests specialized feedback. The latter tests the combined effect of sharing directions, migrating patches, and synchronizing solver versions.

### Related LLM-Based Algorithm Design Methods

These studies help distinguish the decisions made by the model from those made by the surrounding algorithm. Some include agentic steps. The comparison column explains which choices the framework controls.

| Paper | Problem | Comparison point | Venue | Date |
|---|---|---|---|---|
| [RouteRepair: Instance-Level Failure Diagnosis and Targeted Repair in LLM-Based Automated Heuristic Design for Routing Optimization](https://arxiv.org/pdf/2609.11452v1) | TSP, CVRP, CVRP-ACO | RouteRepair diagnoses failures and fixes the repair brief before the second model edits the rule. Matched tests check recovery and regressions. §§3.5–3.6. | arXiv | [2026-09](https://arxiv.org/abs/2609.11452v1) |
| [PyVRP+: LLM-Driven Metacognitive Heuristic Evolution for Hybrid Genetic Search in Vehicle Routing Problems](https://arxiv.org/pdf/2604.07872v1) | CVRP, VRPTW, VRPB | The framework supplies the parents and fixes a reason–act–reflect sequence. The LLM diagnoses weaknesses and proposes an edit within that sequence. §4.2, Fig. 2. | [AAMAS 2026](https://doi.org/10.65109/ISFV2587) | [2026](https://www.ifaamas.org/Proceedings/aamas2026/forms/contents.htm) |
| [MeEvo: Metacognitive Evolution Combined with Natural Evolution for Automatic Heuristic Design](https://arxiv.org/html/2606.14202v5) | TSP, TSP-ACO, BPP-ACO | The LLM diagnoses stagnation and suggests a new direction. The framework schedules the alternation between natural and metacognitive evolution. §III, Algorithm 1. | arXiv | [2026-06](https://arxiv.org/abs/2606.14202v1) |
| [Insight-Driven Search: A Framework for Multi-objective Automated Heuristic Design with Large Language Models](https://openreview.net/forum?id=4hPzFmpJng) | TSP, CVRP, VRPTW | MEoH-IDS uses an LLM to extract principles from successful programs. A UCB-based sampler chooses which principles guide the next proposal. §§4.1–4.3, Fig. 1. | NeurIPS 2026 | — |
| [Large Language Model-driven Large Neighborhood Search for Large-Scale MILP Problems](https://proceedings.mlr.press/v267/ye25j.html) | SC, MIS, MVC, MIKS | LLM-LNS uses fitness differences to revise neighborhood rules and prompts. A preset stagnation condition triggers prompt evolution. §§3.1.1–3.1.2. | ICML 2025 | [2025-10](https://proceedings.mlr.press/v267/) |
| [MeLA: A Metacognitive LLM-Driven Architecture for Automatic Heuristic Design](https://arxiv.org/html/2507.20541v2) | TSP, BPP | MeLA updates the generation prompt from errors and fitness within a run. Its protocol tests successive generations under the same workflow. Fig. 2, Algorithm 1. | *Expert Systems with Applications*, 2026 | [2026-12](https://doi.org/10.1016/j.eswa.2026.133022) |
| [Beyond Scalar Fitness: Counterfactual Feedback for LLM-Driven Automated Heuristic Design](https://arxiv.org/html/2612.11831v1) | CVRP, JSSP, OBPP | CF-AHD gives the LLM counterfactual gains for specific decisions. The framework supplies five evolutionary operators and screens candidates. §3.3, Algorithm 1. | arXiv | [2026-12](https://arxiv.org/abs/2612.11831v1) |
| [EPOCH: Coverage-Aware Evolution with Experiential Preference Optimization for LLM-based Automated Heuristic Design](https://arxiv.org/html/2610.17379v1) | TSP, KP, OBPP | A teacher critiques candidate heuristics before a second sampling round. A bandit allocates operators and preference pairs train the generator. §§3.4–3.7, Algorithm 1. | arXiv | [2026-10](https://arxiv.org/abs/2610.17379v1) |
| [Large language models discover complementary heuristics for combinatorial optimization](https://doi.org/10.1038/s42256-026-01307-8) | JSSP, BPP, MDKP, MIS, SC | In LACE, the LLM [builds verification tools](https://github.com/PJ-NTU/LACE/blob/main/lace/contract/tool_designer.py). The [reference implementation](https://github.com/PJ-NTU/LACE/blob/main/lace/evolution/evolve.py) samples generation operators and schedules evaluation. Evidence here is limited to public materials and code. | *Nature Machine Intelligence* | [2026-10](https://www.nature.com/articles/s42256-026-01307-8) |
| [Multi-Task Evolution for Zero-Shot Cross-Problem Generalization using LLMs](https://arxiv.org/html/2610.03316) | VRP, FJSP | The transfer-gap rule selects source populations. The LLM writes or combines heuristics from supplied examples. | arXiv | [2026-10](https://arxiv.org/abs/2610.03316v1) |
| [Ballad: Bandit-Based LLM Routing for Automated Heuristic Discovery](https://arxiv.org/html/2611.17241) | TSP, CVRP, BPP, OBPP, GED | A bandit uses scores and program ancestry to choose the next LLM. The chosen model generates code. | NeurIPS 2026 | [2026-11](https://arxiv.org/abs/2611.17241v1) (arXiv v1) |
| [Accelerating Dynamic Route Re-solving via Robust Solver Evolution in Automatic Heuristic Design](https://arxiv.org/html/2611.32576) | Dynamic TSP | Re-solving time changes the fitness and selection rules for reusable heuristics. | arXiv | [2026-11](https://arxiv.org/abs/2611.32576v1) |
| [Automated Large-scale CVRP Solver Design via LLM-assisted Flexible MCTS](https://arxiv.org/html/2605.03339) | CVRP | UCT chooses the design branch. The LLM implements components along that branch. | arXiv | [2026-05](https://arxiv.org/abs/2605.03339v1) |
| [LLM4Branch: Large Language Model for Discovering Efficient Branching Policies of Integer Programs](https://arxiv.org/html/2605.10401) | SC, MIS, MILP | The LLM writes a branching program. The outer search samples parents and fits numerical parameters. | ICML 2026 | [2026-09](https://proceedings.mlr.press/v306/) |
| [Learning to Solve and Optimize by Evolving Code](https://arxiv.org/html/2605.31049) | Distributed FJSP | A fixed verifier returns constraint violations. The LLM uses them to revise the program. | IJCAI 2026 main track | [2026-08](https://www.ijcai.org/proceedings/2026/451) |
| [CALM: Co-evolution of Algorithms and Language Model for Automatic Heuristic Design](https://arxiv.org/abs/2505.12285) | TSP, CVRP-ACO, OBPP, OP | Heuristic evaluations supply rewards for updating generator weights. | ICLR 2026 | [2026-04](https://proceedings.iclr.cc/paper_files/paper/2026/hash/75ed738c083f8941cfc990245e4f6265-Abstract-Conference.html) |
| [From Search to Signal: Online Post-Training in Automatic Heuristic Design](https://arxiv.org/html/2609.39383v2) | TSP, CVRP and other AHD tasks | Candidate validity, retention, and reuse supply rewards for generator post-training. | arXiv | [2026-09](https://arxiv.org/abs/2609.39383v1) |

### Pending Full-Text Checks

| Paper | Problem | Evidence still needed | Venue | Date |
|---|---|---|---|---|
| [PAEvo: Plan-Algorithm Evolution with LLMs for Automatic Heuristic Design](https://link.springer.com/chapter/10.1007/978-3-032-36217-9_20) | CO tasks | C1. The [proceedings abstract](https://link.springer.com/chapter/10.1007/978-3-032-36217-9_20) confirms plan and code co-evolution. The chapter is subscription-only. Verify the task list and feedback to the planner. | PPSN 2026 | [2026-08](https://link.springer.com/chapter/10.1007/978-3-032-36217-9_20) |
| [TRACE-EA: Adaptive Trajectory Observation for Automatic Operator Design in Multi-Objective Combinatorial Optimization](https://openreview.net/forum?id=jvrq9c1Y4a) | MO-TSP, MO-CVRP, MO-FJSP | C2. [Author responses](https://acceptodds.com/papers/iclr2027-14703) describe agent-selected trajectory queries. The PDF is inaccessible in this check. Verify the query-to-edit trace and ablation budgets. | ICLR 2027 submission | — |
| [Automated Scheduling Heuristic Generation and Evaluation via Large Language Model](https://ieeexplore.ieee.org/abstract/document/11358979) | JSSP, FSSP, OSSP | C1. The publisher abstract confirms scheduling heuristic generation. Verify whether evaluation results reach the LLM and shape the next design. | *IEEE Transactions on Evolutionary Computation* | [2026](https://api.crossref.org/works/10.1109/TEVC.2026.3655772) |

## Task coverage

| Family shown in figure | A · Modeler | B · Optimizer | C · Designer |
|---|---|---|---|
| **Routing · TSP/CVRP** | DRoC, RLEA, OptiSkill, FormuEvo and MAPLE (routing updates) | DRAGON, TASA and A-DEC | SimpleEvol, PathWise, RefineEvo, HeurEvo, AlgoEvo, EpicCO, RoCo, MOTIF |
| **Scheduling · JSSP/FJSP** | Production Scheduling modeling study, FormuEvo, FJSP-E2E for process checks | TASA for JSSP, ReflecSched for dynamic FJSP and Albrecht et al. mode A for JSSP/FJSP | MAEF and EpicCO for JSSP, AgenticEvolve for dynamic JSSP, RACE-Sched for dynamic FJSP, HEMO for multi-objective FJSP |
| **Packing and knapsack · KP/OBPP** | ReFrame for problem transformation (comparison only) | TASA for 0–1 KP. DRAGON covers offline BPP and multiple knapsack. B has no verified example of strict streaming OBPP yet. | PathWise for KP and online BPP, Dream-COP for KP and BPP, RoCo for offline BPP, AgenticEvolve and HMACE for online BPP |
| **MIP/MILP · MIS/MVC/SC and general benchmarks** | PEARL, ORSMT, FormuEvo and Opt-Miner. AutoREM includes robust MILP applications. FLARE checks proofs (comparison) | RIFT, AutoMIP and LLM4MIP on MIPLIB. PALL selects operators online for SC, MVC, MIS and MIKS. | Agentic MIP Research for SCIP plugins on MIPLIB. [Related methods](#related-llm-based-algorithm-design-methods) include LLM-LNS for MIS, MVC and SC. |

## Benchmarks and evidence boundaries

### Modeling comparisons

These studies help distinguish model revision from input repair, proof checking, prescribed retries and external search control. Some contain individual agent decisions. The rows explain why they are discussed separately.

| Paper | Problem | Comparison point | Venue | Date |
|---|---|---|---|---|
| [VERAS: Verification-Guided Adaptive Search for Reliable Operations Research](https://arxiv.org/html/2610.24329v1) | ORAgentBench | VERAS mixes modeling edits with solution improvement. Rules control recovery, acceptance and rollback. §§3.1–3.4. | arXiv | [2026-10](https://arxiv.org/abs/2610.24329v1) |
| [LangNCO: Compiling Natural-Language Constraints into Inference-Time Interventions for Neural Combinatorial Optimization](https://arxiv.org/html/2610.23190v1) | CVRP | LangNCO repairs parsing or compilation failures before a neural decoder uses the compiled rule. | arXiv | [2026-10](https://arxiv.org/abs/2610.23190v1) |
| [Self-Guided LLM Reasoning for Error Diagnosis in Vehicle Routing Problems](https://arxiv.org/html/2610.21393) | VRP, BPP | The feedback targets input specifications and diagnostic scripts. §§4.2–4.3. | arXiv | [2026-10](https://arxiv.org/abs/2610.21393v1) |
| [Beyond Objective Equivalence: Constraint Injection for LLM-Based Optimization Modeling on Vehicle Routing Problems](https://aclanthology.org/2026.findings-emnlp.1787/) | 21 VRP variants | VRPBench probes constraint omissions and supports training. A probe score alone does not demonstrate inference-time repair. | Findings of EMNLP 2026 | [2026-10](https://aclanthology.org/2026.findings-emnlp.1787/) |
| [Complex Optimization Modeling via Multiagent Fine-Tuning and Skill-Augmented Reasoning](https://neurips.cc/virtual/2026/poster/155127) | Mixed OR | The [available evidence](https://lacuna.tiptreesystems.com/work/complex-optimization-modeling-via-multiagent-fine-tuning) shows training-time resampling. Inference-time model revision remains unverified. | [NeurIPS 2026](https://openreview.net/forum?id=8DDcXg3IK4) | — |
| [LLM-Guided Evolutionary Search for Constraint Model Reformulation](https://arxiv.org/html/2607.28268) | CP, sequencing | An external search strategy supplies archived models and prompt context. The LLM generates variants. §4, Algorithm 1. | arXiv | [2026-07](https://arxiv.org/abs/2607.28268v1) |
| [ReFrame: Automatic Problem Transformation for LLM-Based Heuristic Design](https://arxiv.org/html/2505.20242v2) | CVRP, KP, BPP | ReFrame co-evolves mappings and heuristics. Original-task scores reflect both components. §3, Appendix C.3. | arXiv | [2025-05](https://arxiv.org/abs/2505.20242v1) |
| [FLARE: Verifying MILP Reformulations with LLM-Based Theorem Proving](https://arxiv.org/html/2608.25220) | MILP, TSP | FLARE revises a proof of a supplied reformulation. Lean checks the proof. §5. | [NeurIPS 2026](https://neurips.cc/virtual/2026/poster/149137) | [2026-08](https://arxiv.org/abs/2608.25220v1) (arXiv v1) |
| [FJSP-E2E: A process-verified framework for automatic scheduling-model reconfiguration in smart manufacturing](https://www.sciencedirect.com/science/article/abs/pii/S0278612526002219) | FJSP | Changing shop requirements motivates reconfiguration. Process checks can expose missing constraints even when makespan agrees. | *Journal of Manufacturing Systems* | [2026-12](https://www.sciencedirect.com/science/article/abs/pii/S0278612526002219) |
| [A Human in the Loop LLM Expert Pipeline for Formulating Operations Research Problems](https://arxiv.org/html/2612.14832) | IP, MILP | A checklist triggers targeted regeneration. An expert corrects persistent errors and an independent validator checks the solution. §3.2, stages 2–4. | arXiv | [2026-12](https://arxiv.org/abs/2612.14832v1) |

### Instance-solving comparisons

These papers clarify who controls a decision and what the experiment measures. The first group isolates choices inside an existing workflow. The second group studies configuration across solver trials. Both groups are outside the ten papers in [B1](#b1-planning-guided-solution-search) and [B2](#b2-tool-use-in-solver-orchestration).

**Decisions inside a solver or a fixed workflow**

| Paper | Problem | Comparison point | Venue | Date |
|---|---|---|---|---|
| [LLM-guided Cutting-plane Management for Mixed-integer Linear Programming](https://ijcai.org/proceedings/2026/0736.pdf) | SC, MIS, multiple knapsack, MIK | The initial separator configuration stays fixed. During the solve, the LLM matches the tree state to a stored cut-selection heuristic. Compare with PALL’s explicit action–reward history. §§4.1–4.2, Eqs. (5)–(6). | [IJCAI 2026](https://ijcai.org/proceedings/2026/736) | [2026-08](https://ijcai.org/proceedings/2026/bibtex/736) |
| [HeurAgenix: Leveraging LLMs for Solving Complex Combinatorial Optimization Challenges](https://arxiv.org/html/2506.15196v2) | CVRP | The LLM filters available heuristics using the current state. Monte Carlo rollouts rank the candidates and determine which heuristic runs. §3.2, Appendix F.2. | arXiv | [2025-06](https://arxiv.org/abs/2506.15196v1) |
| [An Agentic Framework with LLMs for Solving Complex Vehicle Routing Problems](https://proceedings.iclr.cc/paper_files/paper/2026/file/b9c91701ff28d480f186e4643e71ad11-Paper-Conference.pdf) | CVRP, rich VRP | AFL diagnoses execution errors and revises the generated program until it produces a feasible plan. The execution loop illustrates code repair. §3.4. | ICLR 2026 | [2026-04](https://proceedings.iclr.cc/paper_files/paper/2026/hash/b9c91701ff28d480f186e4643e71ad11-Abstract-Conference.html) |
| [Online Operator Design in Evolutionary Optimization for Flexible Job Shop Scheduling via Large Language Models](https://arxiv.org/html/2511.16485v3) | FJSP | A stagnation rule triggers LLM4EO to rewrite a gene-selection operator using population statistics. The GA controls the search. §§4.2–4.3, Algorithms 1–2. | arXiv | [2025-11](https://arxiv.org/abs/2511.16485v1) |
| [Know the Ropes: A Heuristic Strategy for LLM-based Multi-Agent System Design](https://arxiv.org/html/2505.16979) | 0–1 KP | A fixed dynamic programming loop assigns state expansion, pruning and reporting to separate agents on 3–8 items. §4.1, Appendix D.1. | arXiv | [2025-05](https://arxiv.org/abs/2505.16979v1) |
| [Learning Which Mistakes Matter: Topology- and Repair-Aware Neural Large Neighborhood Search for Mixed-Integer Programming](https://arxiv.org/pdf/2612.13129#page=14) | SC, CFL, MIPLIB | In TRAIL-LNS a graph policy releases variables and SCIP repairs the neighborhood. Compare the learned policy with PALL’s online LLM selector. Appendices C–D. | [AAAI 2027](https://arxiv.org/abs/2612.13129) (author-reported) | [2026-12](https://arxiv.org/abs/2612.13129v1) (arXiv v1) |

**Solver configuration**

| Paper | Problem | Comparison point | Venue | Date |
|---|---|---|---|---|
| [Beyond the Black Box: A Diagnosis-Driven Agent for Interpretable MIP Solver Tuning](https://arxiv.org/html/2611.30670) | MIP | APEC interprets solve logs and performance profiles to propose a parameter hypothesis. Separate COPT runs test it. | arXiv | [2026-11](https://arxiv.org/abs/2611.30670v1) |
| [Log-Driven Semantic Tuning for Mixed Integer Programming Solvers](https://arxiv.org/html/2611.00621v1) | MIP | LDST diagnoses SCIP logs and proposes small parameter changes. The controller validates each configuration before another trial. §§3–4, Fig. 1. | arXiv | [2026-10](https://arxiv.org/abs/2611.00621v1) |
| [GRIMIP: A General Framework for Instance-Specific MIP Solver Configuration Using Large Language Models](https://arxiv.org/html/2606.23299v3) | MIP | The LLM proposes configurations and predicts their performance and uncertainty. Expected improvement determines which configuration Gurobi tries next. Fig. 1, Tables 3–4. | arXiv | [2026-06](https://arxiv.org/abs/2606.23299v1) |
| [Nominate-then-Adjudicate: LLM-Assisted One-Pass and Per-Instance MIP Solver Tuning](https://arxiv.org/pdf/2610.29391) | MIP | The LLM nominates one SCIP configuration before solving, using instance features and prior runs. It gets no further decision on this instance. §IV, Algorithm 1. | [IEEE BigData 2026](https://arxiv.org/abs/2610.29391) (author-reported) | [2026-10](https://arxiv.org/abs/2610.29391v1) (arXiv v1) |

### Coding agent evaluations

These studies evaluate existing coding agents on algorithm development. They count toward the reading list and are reported separately from the 23 design papers in C1–C4.

| Paper | Problem | What the experiment tests | Venue | Date |
|---|---|---|---|---|
| [Agent-written heuristics versus commercial solvers on unsolved job-shop benchmark instances](https://arxiv.org/html/2611.17682) | JSSP, FJSP | Mode B requires a reusable solver. In mode C the agent chooses experiments to improve existing solvers and schedules. [B2](#b2-tool-use-in-solver-orchestration) covers mode A, which returns a schedule for one instance. §5.3, §7.1, Table 12. | arXiv | [2026-11](https://arxiv.org/abs/2611.17682v1) |
| [How Good Are Coding Agents at Automatic Algorithm Design?](https://arxiv.org/html/2611.36339) | TSP, PFSP, ROADEF tasks | Coding agents edit, build, and evaluate programs using development feedback. The evaluator tests each frozen candidate on held-out instances. §3.2, Fig. 1. | arXiv | [2026-11](https://arxiv.org/abs/2611.36339v1) |

### Task-specific evaluation notes

- **Packing.** Online construction receives one item and current bin capacities at a time. DRAGON uses the same Weibull distribution as online work, but it initializes with First-Fit Decreasing and revises existing groups from the full instance. Keep those protocols distinct when comparing scores. [PathWise online evaluator](https://github.com/oguzhangungordu/PathWise/blob/main/problems/bpp_online/eval.py#L19-L37) · [DRAGON §§4.1.3 and 4.4.1](https://arxiv.org/html/2601.06502v2)
- **Knapsack.** [TASA §4.1](https://arxiv.org/pdf/2610.14736v1#page=6) tests 0–1 KP with one capacity. The public PathWise MKP-ACO implementation selects one subset under several resource limits. DRAGON's multiple-knapsack case allocates items to independent knapsacks, as documented by the problem definition and synthetic experiments. [PathWise Appendix B.2](https://arxiv.org/html/2601.20539v2) · [PathWise MKP-ACO evaluator](https://github.com/oguzhangungordu/PathWise/blob/main/problems/mkp_aco/aco.py#L116-L135) · [DRAGON §§4.1 and 4.4.2](https://arxiv.org/html/2601.06502v2)
- **Benchmarking design.** CO-Bench tests reusable algorithms across 36 CO tasks. Its one-dimensional BPP contract provides all item sizes at once. HeuriGym and FrontierOR offer additional environments for agent-generated algorithms. [CO-Bench](https://sunnweiwei.github.io/co-bench/) · [Offline BPP contract](https://huggingface.co/datasets/CO-Bench/CO-Bench/blob/main/Bin%20packing%20-%20one-dimensional/config.py) · [HeuriGym](https://arxiv.org/html/2506.07972) · [FrontierOR](https://neurips.cc/virtual/2026/poster/139096)
- **Benchmarking current schedules.** DynaSchedBench gives a calibrated dynamic FJSP simulator and evaluates scheduling policies under different observations. Use the benchmark to analyze what a deployed agent can actually see. [ICML 2026 proceedings](https://proceedings.mlr.press/v306/cao26z.html) · [Paper](https://arxiv.org/html/2605.27566)
- **Benchmarking MIP.** Report the exact dataset and version. RIFT uses MIPLIB's 240 Benchmark v2 instances. LLM4MIP studies 217 instances from an open-instance snapshot. PALL evaluates an online operator selector on SC, MVC, MIS and multidimensional knapsack (MIKS). [MIPLIB](https://miplib.zib.de/) · [RIFT §4.2](https://arxiv.org/html/2612.10892v1) · [LLM4MIP](https://llm4mip.github.io/) · [PALL §§3.4, 4.1 and Fig. 3](https://lacuna.tiptreesystems.com/pdf/art_7fe29afb47c06f98b4b9543edec6d81b)

## Venue checks

| Source | Treatment in this update |
|---|---|
| **NeurIPS 2026** | The [official program](https://neurips.cc/Downloads/2026) confirms the venue. [MEoH-IDS](https://neurips.cc/virtual/2026/poster/155553) describes insight selection in [§4.2](https://openreview.net/forum?id=4hPzFmpJng). For [PALL](https://neurips.cc/virtual/2026/poster/150513), [§3.4 and Fig. 3](https://lacuna.tiptreesystems.com/pdf/art_7fe29afb47c06f98b4b9543edec6d81b) document online selection. The proceedings and arXiv v1 dates remain unconfirmed. |
| **ICML 2026** | Use PMLR to confirm the archival paper and venue. Opt-Miner, SAC-Opt, Opt-Verifier, PathWise, RefineEvo, NEMO, OptMaster, LLM4Branch and DynaSchedBench have proceedings records. [PMLR 306](https://proceedings.mlr.press/v306/) |
| **ICLR 2027** | Use the submission version and record its status per paper. The decision date in the official call is 16 December 2026. AutoMIP has readable methods. The remaining TRACE-EA checks are documented in the pending section. [Call for papers](https://iclr.cc/Conferences/2027/CallForPapers) |
| **AAAI 2027** | The official main-track decision date was 30 November 2026. TRAIL-LNS has a public manuscript and an author-reported acceptance, and is included as a comparison. The supplied bibliography screenshot lists *Feasibility before Optimality* and *Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers*. Their agent decisions and evaluated tasks remain unverified. [Main track timetable](https://aaai.org/conference/aaai/aaai-27/main-technical-track-call/) · [TRAIL-LNS venue note](https://arxiv.org/abs/2612.13129) |
| **2026 journals and preprints** | Journal articles link to their publisher, with arXiv identified separately. New versions can change experiment coverage and method framing. [LACE](https://doi.org/10.1038/s42256-026-01307-8) · [ARES](https://doi.org/10.1016/j.swevo.2026.102487) · [JSSP survey](https://doi.org/10.1016/j.jmsy.2026.10.020) |

## Source audit and changes

The [modeling follow-up](LITERATURE-AUDIT.zh-CN.md#offline-memory-review) moves AutoREM, OptiMind and OptiAgent into the main tables and adds OptSkills, SAC-Opt, Opt-Miner and the OptiCycle/OptiState study. A1, A2 and A3 contain 5, 10 and 7 entries. RLEA appears twice.

The [14 December design review](LITERATURE-AUDIT.zh-CN.md#c4-review) added five papers to the reading list. A second pass kept 9 entries in C1, 6 in C2, 4 in C3, and 9 in C4. Nine papers moved to [related methods](#related-llm-based-algorithm-design-methods) and two to [coding agent evaluations](#coding-agent-evaluations). This brought the list to 83 distinct papers.

The [14 December optimizer review](LITERATURE-AUDIT.zh-CN.md#b-review) added TASA and ReflecSched to [B1](#b1-planning-guided-solution-search) and a cutting-plane study to the [comparison tables](#instance-solving-comparisons). This brought the list to 86 distinct papers.

The [modeling review](LITERATURE-AUDIT.zh-CN.md#a-review) added Opt-Verifier, Agora-Opt, MIRROR, MAPLE and a human-in-the-loop comparison. After the follow-up, the list contains 95 distinct papers. Sections A, B and C cover 21, 10 and 23 distinct main papers respectively.

The review checked the ICML 2026 proceedings and NeurIPS 2026 program, public OpenReview submissions, arXiv, and publisher records. The AAAI 2027 search was limited to publicly identifiable papers.

The follow-up screened 332 paper pages in the LLM4AAD snapshot and 374 dated entries in the two FM4CO tables. The lists overlap. Paper-level classification uses full texts and official venue records where available. The individual rows identify cases supported by reproduced paper figures and public author responses. The pending section states which source or methodological detail was unavailable. The [11 December review-label audit](LITERATURE-AUDIT.zh-CN.md#2026-12-11-用途标签与候选复核) records the earlier label changes and their evidence. [LLM4AAD snapshot](https://github.com/CIAM-Group/awesome-llm4aad/tree/ef4095ca8893f1bf2d6d32fd34991bd0134ffdb0) · [FM4CO snapshot](https://github.com/ai4co/awesome-fm4co/tree/80e66d65fe3b2b411dbf5cc100a2c1f6cc309994)

See the [Chinese change log and screening notes](LITERATURE-AUDIT.zh-CN.md) for the additions relative to the vehicle-routing edition, work restored from that edition, and remaining candidates. Other search sources include official programs and proceedings, ACL Anthology, public OpenReview records, arXiv, and journal sites.
