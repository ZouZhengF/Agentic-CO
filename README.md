# Vehicle Routing Problems Meet Agentic AI: An Overview and Perspectives

A reading list on agentic AI for vehicle routing problems (VRPs), with a focus on how LLM agents use feedback to model problems, solve instances, and design solvers. The main examples use the capacitated vehicle routing problem (CVRP), with related variants identified in the tables.

## Contents

- [A. Agents as Modelers](#a-agents-as-modelers)
  - [A1. Constraint Modeling and Repair](#a1-constraint-modeling-and-repair)
  - [A2. Solver-Oriented Reformulation](#a2-solver-oriented-reformulation)
- [B. Agents as Instance Solvers](#b-agents-as-instance-solvers)
  - [B1. Feedback-Guided Route Construction and Repair](#b1-feedback-guided-route-construction-and-repair)
  - [B2. Online Solver Orchestration](#b2-online-solver-orchestration)
- [C. Agents as Solver Designers](#c-agents-as-solver-designers)
  - [C1. Automated Heuristic Component Design](#c1-automated-heuristic-component-design)
  - [C2. Agent-Guided Search over Solver Programs](#c2-agent-guided-search-over-solver-programs)
- [Benchmarks and Related Reading](#benchmarks-and-related-reading)

## How to Read This List

| Section | What is updated? | What is delivered? |
| --- | --- | --- |
| A | The representation of the optimization problem | A solver-ready model or an alternative formulation |
| B | The route or the search decisions for the current instance | A route plan for that instance |
| C | A heuristic, solver component, or design policy | A reusable rule or program for future runs |

The tables identify the feedback and what it influences. **Baseline** marks a comparison method, **Reference** marks a related technique or validation resource, and **Pending** marks a tentative placement. A paper with several roles is listed under its main mechanism, with cross-links where relevant.

## A. Agents as Modelers

### A1. Constraint Modeling and Repair

Translate requirements into executable models. Use solver output or constraint checks to revise the encoding. Updates to business requirements also belong here because the revised model is checked against those requirements.

| Paper | Tasks | Feedback and decision | Links |
| --- | --- | --- | --- |
| **DRoC** · ICLR 2025 | CVRP and rich VRP variants | An LLM router uses execution errors to choose between self-debugging and retrieving constraint documentation. The generator revises the solver-facing code. §4, Fig. 2. | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/file/73d6c3e4b214deebbbf8256e26d2cf45-Paper-Conference.pdf) |
| **RLEA** · PPSN 2026 | 48 VRP variants | A learned Soft Q planner chooses refinement, retrieval, or memory reuse. The LLM executor uses that choice to revise the modeling code. §§4.2–4.4. | [Proceedings](https://doi.org/10.1007/978-3-032-36217-9_21) · [Full text](https://arxiv.org/html/2609.00859v1) |
| **AFL** · ICLR 2026 | CVRP and rich VRP variants | The framework reviews and revises structured problem descriptions and their implementation. This entry focuses on the description and constraint-encoding steps. §§3.2–3.4, Fig. 1. | [Paper](https://openreview.net/pdf?id=BMOgYw4EhQ) · [Code](https://github.com/ZHANG-NI/AFL) |
| **Dynamic VRP Model Modification with a Chain of Experts** · *Journal of Computer Applications*, 2026 | VRP model updates | Expert agents revise a model when objectives or constraints change. Validation results inform the modeling knowledge base. | [Paper](https://www.joca.cn/CN/Y2026/V46/I11/3435) |
| **OptiMind** · NeurIPS 2026 | Optimization modeling benchmarks that include CVRPTW | The LLM reads Gurobi status, logs, and objective values and can revise the formulation. Main results aggregate multiple problem types. §§5–6, Appendix I. | [Paper](https://arxiv.org/html/2509.22979v3) · [Venue](https://neurips.cc/virtual/2026/poster/152943) |
| **LangNCO** · 2026 preprint | CVRP with additional natural-language constraints | JSON parsing, schema, or compilation errors are returned to the LLM to rewrite an instance-specific constraint rule. The decoder applies the compiled rule as an action mask. Routes are validated separately after decoding. §§3–4, Appendix A.4.1. | [Full text](https://arxiv.org/html/2610.23190v1) |
| **PEARL** · NeurIPS 2026 · Reference | General optimization modeling | The LLM decides when to test a partial model, revise it using solver feedback, or stop. | [Paper](https://arxiv.org/html/2607.18256v2) |
| **VRPCoder and VRPBench** · Findings of EMNLP 2026 · Reference | VRP variants | Constraint-specific probes check whether generated code preserves the stated requirements. | [Paper](https://aclanthology.org/2026.findings-emnlp.1787/) |

### A2. Solver-Oriented Reformulation

Start from an existing mathematical model. Propose a different formulation, check that it preserves the original optimization problem, and compare solver performance under the same settings. Repairing a missing capacity constraint belongs in A1. Re-encoding a correct capacity constraint while preserving route feasibility and cost belongs in A2.

| Paper | Tasks | Feedback and decision | Links |
| --- | --- | --- | --- |
| **ReFrame** · 2025 preprint, revised December 2026 · Reference | CVRP and last-mile routing with time windows | Stagnation in original-task scores triggers the LLM to rewrite the mappings to and from a transformed problem. The program reruns the existing heuristics through the new mappings and retains scoring improvements that pass feasibility checks. A CVRP case maps instances to capacity-constrained partitioning and ordering. §§3.3, 4.1–4.3, 5.4–5.5, 6.1, Appendix C.3. | [December 2026 revision](https://arxiv.org/html/2505.20242v2) |
| **FormuEvo** · EMNLP 2026 · Reference | TSP and other optimization tasks | Solver statistics such as relaxation and branching diagnostics guide the LLM toward revised formulations. §§3.2–3.4, Table 3. | [Paper](https://aclanthology.org/2026.emnlp-main.221/) |
| **Improving Constraint Models with LLM Agents** · ICTAI 2026 · Reference | Includes TSP among 15 constraint-programming problems | The agent proposes a new model, checks its candidate solutions against the original CPMpy model, and uses validity and runtime feedback to diagnose and revise the formulation. Validation tests the observed solutions on selected instances. §§2.1–2.3, 3.2, 4.4. | [Paper](https://arxiv.org/html/2608.08127v2) |
| **FLARE** · NeurIPS 2026 · Reference | MILP reformulation verification with a TSP example | An agent uses Lean to verify a proposed formulation against a reference. This work covers the validation step. §§3–4, Appendices E–F. | [Paper](https://arxiv.org/html/2608.25220) · [Code](https://github.com/henryrobbins/flare) |
| **AutoREM** · NeurIPS 2026 · Reference | Robust optimization | Experience from prior failures guides the generation of deterministic counterparts. | [Paper](https://arxiv.org/abs/2605.11813) |

ReFrame provides CVRP evidence for rewriting representations during heuristic design. Its first transformation starts from a problem description. The A2-related step revises an existing transformation, checking mapped-back solutions on finite instances. Formal equivalence of the feasible sets and objectives remains a separate question. FormuEvo, FLARE, and *Improving Constraint Models with LLM Agents* provide TSP examples for solver-oriented reformulation or its validation.

## B. Agents as Instance Solvers

### B1. Feedback-Guided Route Construction and Repair

The LLM proposes or changes a route for a particular instance. A checker or solver returns feasibility or cost information that can guide the next revision.

| Paper | Tasks | Feedback and decision | Links |
| --- | --- | --- | --- |
| **MLLM-V** · IEEE MCII 2025 | CVRP | A checker reports missing, repeated, or invalid customers. The LLM revises the current route, and a separate procedure handles capacity repair. §3.3. | [Paper](https://arxiv.org/html/2403.01757v1) |
| **DRAGON** · AAMAS 2026 | Includes CVRP | Working from the current solution, the system selects a local subproblem, reconstructs routes, and checks the result before acceptance. The subproblem-selection step also connects to B2. §3, Appendix B.2. | [Proceedings](https://ifaamas.org/Proceedings/aamas2026/pdfs/SBAY6258.pdf) · [Full text](https://arxiv.org/html/2601.06502v2) |
| **Ask2Decide** · 2026 preprint · Reference | Dial-a-ride and a 25-customer task derived from Solomon R101, among 43 planning tasks | The agent decides which facts to ask the operator for, solves, and submits a plan. Operator rejection can trigger up to two revisions. The scoring judge's result stays hidden from the agent. The main benchmark uses a human-calibrated simulated operator. §2.1, Fig. 1, §4, Appendices A and C. | [Full text](https://arxiv.org/html/2611.13015v1) |
| **Constraint-aware Path Planning from Natural Language Instructions Using Large Language Models** · 2026 preprint · Reference | Small single- and multi-depot, multi-route planning tasks | The structured check flags conditions such as a missed location or an incorrect depot. The LLM revises the current route plan and can propose and compare further candidates for travel cost. §§3.1–3.2, 4, Table 1. | [Full text](https://arxiv.org/html/2603.19257v1) |
| **From Words to Routes** · 2024 preprint · Reference | Includes multi-vehicle TSP variants | Execution errors or failed tests prompt the LLM to revise a program for the current task. The delivered artifact is that task's route plan. §§III-B and IV-B, Fig. 2. | [Paper](https://arxiv.org/html/2403.10795v1) |
| **LLMCoSolver** · NeurIPS 2025 · Baseline | Includes CVRP | Reinforcement learning improves direct solution generation. At inference, independently generated candidates provide a comparison for iterative route repair. | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/f0c6c93e1dbff84daf6082fef7e1a094-Paper-Conference.pdf) |
| **CoEKS** · ICLR 2026 · Baseline | Cross-task VRP | A neural solver combines constraint-specific experts and shares learned knowledge across tasks. | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4572bc2f514e627914cbe60d0398a2d1-Abstract-Conference.html) |
| **Feasibility before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization** · Pending | Tasks pending verification | The lab lists it under end-to-end combinatorial optimization and reports AAAI 2027. The use of inference-time feedback is pending verification. | [Lab bibliography](https://github.com/OLLab-SYSU/FM4OR/blob/7a96090304db1f98b44461a289421f42d293783a/README.md#4-llm-as-designer-for-heuristic-design-and-end-to-end-solution-reasoning) |

### B2. Online Solver Orchestration

The LLM reads the search state of the current instance and influences which region, operator, or configuration the solver uses next.

| Paper | Tasks | Feedback and decision | Links |
| --- | --- | --- | --- |
| **A-DEC** · 2026 preprint | Large-scale CVRP | The LLM uses cluster state, capacity, and coverage to choose how to partition or refine the current instance. §§3–4. | [Paper](https://arxiv.org/html/2606.31820v1) |
| **LLM-ALNS** · *Systems*, 2026 | Multi-depot CVRP with time windows | The LLM reads search stagnation, operator statistics, and feasibility, then sets the destroy size, operator weights, and temperature for the current run. §§4.2–4.4, Table 5. | [Paper](https://www.mdpi.com/2079-8954/14/10/1200) |
| **VERAS** · 2026 preprint | ORAgentBench, including multimodal relief routing and compartmented fuel delivery | Task checks report violations, residuals, and verification coverage. The controller schedules repair or improvement, and the coding agent chooses how to revise the current instance's solving procedure. The relief-routing trace records a constructive alternative and a warm-started SCIP solve. The paper's main results aggregate tasks. §§3.2–3.4, Table 1. | [Full text](https://arxiv.org/html/2610.24329v1) · [Routing trace](https://github.com/holimario/VERAS/tree/main/veras/reports/benchmark-results/tasks/flood_relief_multimodal_routing) |
| **Multi-Level Natural Language Interaction for Eliciting Implicit Preferences in Interactive Vehicle Routing** · AHFE 2026 · Reference | Capacitated road-cleaning routes, demonstrated on service arcs | The LLM reads planner comments, current task assignments, region definitions, and performance metrics. It updates assignment probabilities and search preferences, the algorithm generates new candidates, and the planner selects the next incumbent. LLM-Based Preference Mapping, Fig. 1, Scenario-Based Demonstrations. | [Full text](https://doi.org/10.54941/ahfe1007539) |
| **HeurAgenix** · 2025 preprint | Includes CVRP | The LLM shortlists existing heuristics from the current instance state. The framework ranks and dispatches them with rollouts. §3.2, Appendix F.2. The separate heuristic design loop in §3.1 belongs in C. | [Paper](https://arxiv.org/html/2506.15196v2) |
| **LLM-Q-CVRPTW** · IEEE ITSC 2025 · Reference | CVRPTW with road disruptions | The LLM guides exploration during training. A learned DQN chooses routing actions at test time. | [Paper](https://arxiv.org/html/2505.06178v1) · [Proceedings](https://doi.org/10.1109/ITSC60802.2025.11423177) |

## C. Agents as Solver Designers

**B versus C.** DRAGON chooses which subproblem to improve in the current solution. *Revisiting Learning to Delegate* designs a reusable program that will make that choice on later instances. Both can run a subproblem solver and inspect route quality. They update different objects. [DRAGON](https://arxiv.org/html/2601.06502v2) · [Revisiting Learning to Delegate](https://arxiv.org/abs/2611.31090)

### C1. Automated Heuristic Component Design

Write or revise components such as a construction score, a destruction operator, or a population update rule. Evaluate candidate code on development instances and test the selected rules on held-out instances.

| Paper | Tasks | Feedback and decision | Links |
| --- | --- | --- | --- |
| **ReEvo** · NeurIPS 2024 | Includes CVRP-ACO | The LLM reflects on better and worse candidate functions and uses those comparisons to revise the heuristic. §§4 and 5.2. | [Paper](https://arxiv.org/abs/2402.01145) |
| **CALM** · ICLR 2026 | Includes CVRP-ACO | Candidate evaluations feed evolutionary selection and updates to the language model. Table 3 reports CVRP results. | [Paper](https://openreview.net/pdf?id=x6bG2Hoqdf) |
| **PyVRP+** · AAMAS 2026 | Includes CVRP | The LLM uses candidate code, measured costs, and reflections to revise components of hybrid genetic search. §4, Appendices B–D. | [Paper](https://arxiv.org/html/2604.07872v1) · [Code](https://github.com/ra-MANUJ-an/pyvrp-code) |
| **RouteRepair** · 2026 preprint | Includes CVRP construction and ACO | Failure cases guide targeted edits to reusable scoring rules. The same rule is evaluated across instances. §§3.4–3.6. | [Paper](https://arxiv.org/pdf/2609.11452) |
| **VRPAgent** · TMLR 2026 · Baseline | CVRP, VRPTW, and prize-collecting VRP | The LLM writes customer-removal and insertion-order operators for LNS. A genetic algorithm selects implementations by fitness. | [Paper](https://arxiv.org/pdf/2510.07073v2) · [Code](https://github.com/ai4co/vrpagent) |
| **G-LNS** · 2026 preprint · Baseline | Includes CVRP | The framework scores pairs of destroy and repair operators and co-evolves them with LLM-generated variants. | [Paper](https://arxiv.org/html/2602.08253v1) · [Code](https://github.com/ZBoyn/G-LNS) |
| **AILS-AHD** · 2026 preprint · Baseline | CVRPLIB | The LLM generates ruin heuristics. The framework selects them using performance within adaptive iterated local search. | [Paper](https://arxiv.org/html/2602.23092v2) |
| **EPOCH** · 2026 preprint · Reference | TSP, online bin packing, and knapsack | Teacher feedback guides new candidates and provides data for preference training of the heuristic generator. | [Paper](https://arxiv.org/html/2610.17379v1) |
| **ERDR** · 2026 preprint · Reference | Dynamic TSP | Candidate selection and fitness evaluation account for re-solving time. The evolved rules are deployed after design. | [Paper](https://arxiv.org/html/2611.32576v1) |

### C2. Agent-Guided Search over Solver Programs

Compare how systems decide which candidate to extend, which design action to take, and when to diagnose, evaluate, or stop. Here the search concerns candidate programs or design policies.

| Paper | Tasks | Feedback and decision | Links |
| --- | --- | --- | --- |
| **PathWise** · ICML 2026 | Includes CVRP-ACO | A policy uses candidate evaluations to choose a parent and how to develop its program. A separate module generates the code. §3, Fig. 2, Appendix D.1. | [Paper](https://proceedings.mlr.press/v306/gungordu26a.html) · [Code](https://github.com/oguzhangungordu/PathWise) |
| **RefineEvo** · ICML 2026 | Includes CVRP-ACO | Population state and positive or negative experience guide the next heuristic generation strategy. §§3.2–3.3 and 4.3. | [Paper](https://proceedings.mlr.press/v306/wu26ap.html) · [Code](https://github.com/samwu-learn/RefineEvo) |
| **SimpleEvol** · NeurIPS 2026 | Includes CVRP-ACO | The LLM chooses its next candidate from the results and history of prior attempts within a fixed submission and evaluation loop. §§4–5, Appendix C. | [Paper](https://arxiv.org/html/2609.37172v2) |
| **AHD Agent** · 2026 preprint | CVRP construction and ACO | The agent can inspect the design instances or code similarity before deciding whether to submit an evaluation or edit again. Appendix B, Table 4. | [Paper](https://arxiv.org/html/2605.08756v2) · [Code](https://github.com/Antoniano1963/AHD-Agent) |
| **AlgoEvo** · 2026 preprint | CVRP construction and joint design of construction, destroy, and repair rules | The agent chooses whether to read, diagnose, edit, or evaluate, informed by tool results and prior experience. §§3–4, Fig. 4, Appendix F.2. | [Paper](https://arxiv.org/html/2609.15820v2) |
| **Revisiting Learning to Delegate** · 2026 preprint | Large-scale CVRP | The agent evaluates and rewrites a reusable subproblem selection rule for use on new instances. | [Paper](https://arxiv.org/abs/2611.31090) · [Code](https://github.com/MaxWangZY/revisiting-learning-to-delegate) |
| **PAEvo** · PPSN 2026 · Reference | NP-hard CO tasks. VRP coverage pending. | The proceedings abstract describes the joint evolution of high-level plans and executable heuristics. The planner's feedback and decision process still require a full-text check. | [Proceedings, pp. 316–331](https://doi.org/10.1007/978-3-032-36217-9_20) |
| **Ballad** · NeurIPS 2026 · Baseline | Includes CVRP-ACO | The bandit uses measured performance and program genealogy to decide which LLM generates candidates next. | [Paper](https://arxiv.org/html/2611.17241v2) · [Code](https://github.com/idea-iitd/Ballad) |
| **LaF-MCTS** · 2026 preprint · Baseline | Large-scale CVRP | Tree search selects branches and the LLM proposes code for decomposition and sub-solver components. | [Paper](https://arxiv.org/html/2605.03339v1) |
| **BEAM** · *Machine Learning for Computational Science and Engineering*, 2026 · Baseline | Includes CVRP | A genetic algorithm evolves the solver structure and tree search fills component slots. | [Paper](https://doi.org/10.1007/s44379-026-00108-5) |
| **Dream-COP** · 2026 preprint · Reference | Includes TSP | An agent replays historical search trees to learn executable policies for branching and stopping. | [Paper](https://arxiv.org/html/2610.36618v1) |
| **TRACE** · 2026 preprint · Reference | Dynamic resource assignment | An agent uses execution logs to design diagnostic tools and inform reusable assignment heuristics. | [Paper](https://arxiv.org/html/2610.01887v1) |
| **Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers** · Pending | Neural VRP solvers | The lab lists a co-evolutionary model-merging method and reports AAAI 2027. The LLM's decision and feedback are pending verification. | [Lab bibliography](https://github.com/OLLab-SYSU/FM4OR/blob/7a96090304db1f98b44461a289421f42d293783a/README.md#5-llm-as-coordinators-for-solving-workflow-organization) |

## Benchmarks and Related Reading

- **RoutBench** provides natural-language descriptions, instances, and feasibility checks for complex VRP variants. [Paper](https://arxiv.org/abs/2502.15359)
- **CO-Bench** evaluates candidate algorithm implementations across combinatorial optimization tasks. [Paper](https://arxiv.org/abs/2504.04310) · [Code](https://github.com/sunnweiwei/CO-Bench)
- **Vehicle Routing Problem Meets Large Language Models** motivates the role-based headings. A draws on the modeling role (§III), B brings together route reasoning and solver workflow orchestration (§§IV-B, V-A), and C develops automated heuristic design (§IV-A). [Xiu et al.](https://arxiv.org/html/2607.00604v1)
- **Large Language Models for Combinatorial Optimization** gives the broader systematic review of LLM roles and evaluation in combinatorial optimization. [Da Ros et al.](https://doi.org/10.1145/3801961)
- **Literature discovery**. [Awesome LLM4AAD](https://github.com/CIAM-Group/awesome-llm4aad) · [Foundation Models for Optimization and Reasoning](https://github.com/OLLab-SYSU/FM4OR)
