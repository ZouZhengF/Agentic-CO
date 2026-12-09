# LLM Agents for Vehicle Routing: An Overview and Perspectives

A reading list on how large language model (LLM) agents use feedback to model vehicle routing problems (VRPs), solve individual instances, and design reusable solvers. The main examples use the capacitated vehicle routing problem (CVRP), with related variants identified in the tables.

## Contents

- [A. Agents as Modelers](#a-agents-as-modelers)
  - [A1. Problem Formulation](#a1-problem-formulation)
  - [A2. Model Reformulation](#a2-model-reformulation)
- [B. Agents as Solvers](#b-agents-as-solvers)
  - [B1. Route Generation and Repair](#b1-route-generation-and-repair)
  - [B2. Problem Decomposition and Solver Control](#b2-problem-decomposition-and-solver-control)
- [C. Agents as Heuristic Designers](#c-agents-as-heuristic-designers)
  - [C1. Heuristic Design with Evaluation Feedback](#c1-heuristic-design-with-evaluation-feedback)
  - [C2. Heuristic Design with Agent-Directed Experiments](#c2-heuristic-design-with-agent-directed-experiments)
  - [C3. Heuristic Design with Evolving Workflows](#c3-heuristic-design-with-evolving-workflows)
- [Benchmarks and Related Reading](#benchmarks-and-related-reading)

## How to Read This List

| Role | What the system works on | Output |
| --- | --- | --- |
| Modeler | The variables, constraints, objective, or representation of the problem | A solver-ready model or reformulation |
| Solver | A given instance and its current route or search state | A route plan for that instance |
| Heuristic Designer | Candidate heuristics, solvers, or the workflow that designs them | A reusable heuristic, solver, or design workflow |

**Core** denotes a main example for this review backed by VRP evidence. **Comparison** covers baselines, related mechanisms, and evidence from other tasks. **Comparison (provisional)** marks a bibliographic lead whose feedback or decision authority needs full-text confirmation. The tables identify what the system observes and who makes the next decision. A method spanning roles is listed where its mechanism is most useful to the discussion.

## A. Agents as Modelers

### A1. Problem Formulation

Translate requirements into variables, objectives, constraints, or solver-facing code. Execution errors and constraint-specific checks can guide revisions to the encoding. Updating the model to reflect a changed delivery requirement also belongs here.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **DRoC** · ICLR 2025 | Core | CVRP and rich VRP variants | Execution tracebacks and constraint documentation retrieved from solver resources. | The LLM router decides whether to debug or retrieve constraint examples. A generator revises the solver code. | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/file/73d6c3e4b214deebbbf8256e26d2cf45-Paper-Conference.pdf) |
| **RLEA** · PPSN 2026 | Core | 48 VRP variants | Execution status, retrieved solver knowledge, and successful revisions stored in memory. | A Soft Q-learning planner selects refinement, retrieval, or memory reuse. The LLM executor decides how to implement the selected revision. | [Proceedings](https://doi.org/10.1007/978-3-032-36217-9_21) · [Full text](https://arxiv.org/html/2609.00859v1) |
| **AFL** · ICLR 2026 | Core | CVRP and rich VRP variants | Judgment agents flag mismatches in descriptions or code. Execution errors provide further evidence. | LLM agents decide how to correct descriptions and solver code. A test-and-revision workflow checks the result. | [Paper](https://openreview.net/pdf?id=BMOgYw4EhQ) · [Code](https://github.com/ZHANG-NI/AFL) |
| **Dynamic VRP Model Modification with a Chain of Experts** · *Journal of Computer Applications*, 2026 | Core | VRP model updates | Changes to objectives or constraints and validation results on candidate models. | Expert agents revise the encoding of the changed requirements and feed validated results back to the modeling knowledge base. | [Paper](https://www.joca.cn/CN/Y2026/V46/I11/3435) |
| **OptiMind** · NeurIPS 2026 | Core | General optimization benchmarks that include CVRPTW | Gurobi statuses, logs, and objective values. Results are aggregated across problem types. | The LLM decides how to revise the candidate formulation after executing it. | [Paper](https://arxiv.org/html/2509.22979v3) · [Venue](https://neurips.cc/virtual/2026/poster/152943) |
| **LangNCO** · 2026 preprint | Core | CVRP with additional natural-language constraints | Parsing, schema validation, or compilation errors for a generated constraint rule. | The LLM rewrites the constraint rule. The compiled rule supplies an action mask to the neural decoder, which generates the route. | [Full text](https://arxiv.org/html/2610.23190v1) |
| **PEARL** · NeurIPS 2026 | Comparison | General optimization modeling | Partial-program execution, solver status, and validation diagnostics. | The LLM decides when to execute a partial model, how to revise it, and when to stop. | [Paper](https://arxiv.org/html/2607.18256v2) |
| **VRPCoder and VRPBench** · Findings of EMNLP 2026 | Comparison | 21 VRP variants | Constraint-specific probes detect semantic omissions or errors in generated Gurobi code. They also provide training signals. | The LLM generates solver code. The verifier checks the encoding and supplies feedback for training. | [Paper](https://aclanthology.org/2026.findings-emnlp.1787/) |

### A2. Model Reformulation

Rewrite an existing model or transformation and check how the change affects solutions to the original problem. For example, adding a missing capacity constraint is A1. Re-encoding an already specified capacity constraint to improve solver performance is A2.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **ReFrame** · 2025 preprint, revised December 2026 | Core | CVRP and last-mile routing with time windows | Original-task solution quality and feasibility after mapping back, including a signal when improvement stalls. | The LLM revises the mappings to and from a transformed problem. Existing heuristics are run through the new mappings. CVRP example in Appendix C.3. | [December 2026 revision](https://arxiv.org/html/2505.20242v2) |
| **FormuEvo** · EMNLP 2026 | Comparison | TSP and other mixed-integer optimization tasks | Candidate formulation validity and solver diagnostics, including relaxation and branching behavior. | The LLM proposes crossover, mutation, or repair of executable formulations. The evolutionary evaluator compares solver efficiency. | [Paper](https://aclanthology.org/2026.emnlp-main.221/) |
| **Improving Constraint Models with LLM Agents** · ICTAI 2026 | Comparison | Constraint programming, including TSP | Candidate runtime and empirical validity checks that inject candidate solutions into the original CPMpy model. | The agent proposes alternative formulations and uses check results to diagnose and revise them. | [Paper](https://arxiv.org/html/2608.08127v2) |
| **FLARE** · NeurIPS 2026 | Comparison | MILP equivalence with a TSP example | Lean proof state and verification outcomes for proposed equivalence claims. | The agent constructs or repairs a proof connecting a proposed formulation to a reference. Lean certifies the proof. | [Paper](https://arxiv.org/html/2608.25220) · [Code](https://github.com/henryrobbins/flare) |
| **AutoREM** · NeurIPS 2026 | Comparison | Robust optimization | Feedback from prior failed attempts at deriving deterministic counterparts. | The LLM uses that experience to propose corrected reformulations. | [Paper](https://arxiv.org/abs/2605.11813) |
| **SOVER** · 2026 preprint | Comparison | General nonlinear reformulation equivalence (NLEquiv-150) | Ambiguous or inconsistent proposed mappings trigger a targeted refinement. SMT subsequently checks feasibility and objective-order counterexamples. | The LLM proposes and refines variable and parameter mappings. The SMT verifier makes the certification decision. | [Paper, §4](https://arxiv.org/html/2609.00728v1) |

ReFrame checks mapped-back solutions on evaluated instances. FLARE and SOVER illustrate how formal verification can supplement empirical checks.

## B. Agents as Solvers

### B1. Route Generation and Repair

The LLM proposes a route or a concrete edit to the current route. A checker can return feasibility violations or cost information for the next attempt.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **MLLM-V** · IEEE MCII 2025 | Core | CVRP | A route checker flags missing, repeated, or invalid customers. | The LLM revises the customer sequence. A separate procedure repairs capacity violations. | [Paper](https://arxiv.org/html/2403.01757v1) |
| **DRAGON** · AAMAS 2026 | Core | Includes CVRP | The reconstructor receives localized route data, continuity constraints, and feedback on earlier infeasible attempts. | The LLM proposes a concrete local route. See B2 for the separate decision about which segment to reopen. | [Proceedings](https://ifaamas.org/Proceedings/aamas2026/pdfs/SBAY6258.pdf) · [Full text](https://arxiv.org/html/2601.06502v2) |
| **Constraint-aware Path Planning from Natural Language Instructions Using Large Language Models** · 2026 preprint | Comparison | Small single- and multi-depot routing tasks | Structured checks flag missed locations or incorrect depots on known tasks. The framework also compares route costs. | The LLM rewrites the concrete route and can propose further candidates after reaching feasibility. | [Full text](https://arxiv.org/html/2603.19257v1) |
| **LLMCoSolver** · NeurIPS 2025 | Comparison | Includes CVRP | Feasibility and objective signals are used in training. Decoding provides independently generated candidates for comparison. | The LLM directly generates a route. Candidate generation illustrates a direct-solving baseline. | [Paper](https://proceedings.neurips.cc/paper_files/paper/2025/file/f0c6c93e1dbff84daf6082fef7e1a094-Paper-Conference.pdf) |
| **CoEKS** · ICLR 2026 | Comparison | Cross-task VRP | Constraint and task information condition neural routing policies. | A neural solver combines constraint-specialized experts to construct routes. | [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4572bc2f514e627914cbe60d0398a2d1-Abstract-Conference.html) |
| **Feasibility before Optimality: Feasibility-Aligned Policy Optimization for End-to-End LLM-Based Combinatorial Optimization** | Comparison (provisional) | Tasks pending full-text verification | The lab bibliography establishes an end-to-end CO topic. Inference-time feedback remains unverified. | Inference-time decision and revision behavior remain unverified. | [Lab bibliography](https://github.com/OLLab-SYSU/FM4OR/blob/7a96090304db1f98b44461a289421f42d293783a/README.md#4-llm-as-designer-for-heuristic-design-and-end-to-end-solution-reasoning) |

### B2. Problem Decomposition and Solver Control

The agent uses feedback to decide which part of the current instance to solve next or how to run the search. A downstream optimizer determines the specific route changes. In [DRAGON](https://arxiv.org/html/2601.06502v2), the decomposer selects the segment to reopen (B2), and the reconstructor proposes the updated sequence (B1).

#### Decomposition and Reoptimization Scope

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **A-DEC** · 2026 preprint | Core | Large-scale CVRP | Cluster compactness, demand–capacity balance, and resource utilization. | The LLM selects a partition, a split or rebalance tool and parameters, or stopping. OR-Tools solves the subinstances and refines the merged routes. | [Paper, §§3.2–3.3, §4.2](https://arxiv.org/html/2606.31820v1) |
| **GeoDis-Act** · *Transactions in GIS*, 2026 | Comparison | Dynamic freight dispatch with trucks, trailers, and orders | Disruption reports, graph-tool observations, and a learned recommendation for local or global reoptimization. | The ReAct agent selects checks and uses the Graph Projector's recommendation to decide how to proceed. The dispatching environment validates and executes the changes. | [Paper, §§4.1–4.2](https://doi.org/10.1111/tgis.70447) |
| **Learning to Segment (L2Seg)** · ICLR 2026 | Comparison | CVRP and VRPTW | The neural segment selector observes the incumbent route structure during search. | A trained model identifies stable segments. The solver aggregates them and searches the remaining parts. | [Paper, §§3–4](https://proceedings.iclr.cc/paper_files/paper/2026/file/f274af80a7a3aa9ed23ba6f7908470bc-Paper-Conference.pdf) |

#### Heuristic Selection and Search Parameter Control

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **LLM-ALNS** · *Systems*, 2026 | Core | Multi-depot CVRPTW | Every 50 iterations the solver reports progress, acceptance, operator effectiveness, feasibility, and the outcome of the last intervention. | The LLM proposes bounded changes to destroy size, operator weights, or temperature. ALNS chooses customers and insertions, evaluates routes, and returns the next summary. | [Paper, §§4.1–4.4, §5.1](https://www.mdpi.com/2079-8954/14/10/1200) |
| **HeurAgenix** · 2025 preprint | Core | Includes CVRP | Current instance state and descriptions of available heuristics. | The LLM shortlists existing heuristics. Monte Carlo rollouts rank that shortlist and the program executes the best-scoring method. §3.1 contains a separate design loop. | [Paper, §3.2, Appendix F.2](https://arxiv.org/html/2506.15196v2) |
| **Multi-Level Natural Language Interaction for Eliciting Implicit Preferences in Interactive Vehicle Routing** · AHFE 2026 | Comparison | Capacitated road cleaning on service arcs | Planner comments, current assignments, and performance metrics. | The LLM translates preferences into assignment probabilities and search guidance. The algorithm creates candidates and the planner selects the next incumbent. | [Paper](https://doi.org/10.54941/ahfe1007539) |
| **COAgents** · 2026 preprint | Comparison | CVRP and VRPTW | A partial search graph records explored solutions and local moves. | Learned neural policies select nodes, moves, and jumps for local search. | [Paper, §4](https://arxiv.org/html/2605.20618v1) |
| **LLM-Q-CVRPTW** · IEEE ITSC 2025 | Comparison | CVRPTW with road disruptions | Feedback from an exploration environment is used when training the routing policy. | The LLM guides exploration during training. A DQN selects routing actions at inference. | [Paper](https://arxiv.org/html/2505.06178v1) · [Proceedings](https://doi.org/10.1109/ITSC60802.2025.11423177) |

#### Related Instance-Solving Workflows

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **VERAS** · 2026 preprint | Comparison | ORAgentBench, including relief routing and compartmented fuel delivery | Witnessed violations, residuals, and verification coverage for an instance-specific program. | The coding agent chooses how to revise the solving program. The controller uses fixed rules to schedule repair, audit, and improvement. The trace includes a constructive alternative and a warm-started SCIP solve. | [Paper, §§3.2–3.4](https://arxiv.org/html/2610.24329v1) · [Relief-routing trace](https://github.com/holimario/VERAS/tree/main/veras/reports/benchmark-results/tasks/flood_relief_multimodal_routing) |
| **Ask2Decide** · 2026 preprint | Comparison | Dial-a-ride and a task derived from Solomon R101 | Operator answers and acceptance or rejection of the proposed plan. The final benchmark score is held back. | The LLM decides which facts to ask for and how to revise the solver-backed plan. The main experiment uses a human-calibrated simulated operator. | [Full text](https://arxiv.org/html/2611.13015v1) |
| **From Words to Routes** · 2024 preprint | Comparison | Single- and multi-vehicle TSP variants | Python execution errors and tests derived from the task constraints. | The LLM revises Python code for the current routing request. Executing that code outputs the task's route plan. | [Paper](https://arxiv.org/html/2403.10795v1) |

## C. Agents as Heuristic Designers

In B2, an agent can choose which subproblem to solve in the current instance. In C, it can design a reusable rule that will make that choice on future instances. [DRAGON](https://arxiv.org/html/2601.06502v2) and [Revisiting Learning to Delegate](https://arxiv.org/html/2611.31090v1) illustrate the two cases.

### C1. Heuristic Design with Evaluation Feedback

The agent uses available evaluations, design history, or diagnostic reports to decide which candidate to develop and how to change it. This includes explicit planning over candidate programs, as in PathWise. CF-AHD illustrates rich feedback produced by a prescribed diagnostic routine.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **SimpleEvol** · NeurIPS 2026 | Core | Includes CVRP-ACO | Objective scores, runtime, errors, and a periodically compressed history of attempts. | The LLM decides the next heuristic idea and implementation. The framework evaluates each submitted candidate automatically. | [Paper, §4](https://arxiv.org/html/2609.37172v3) |
| **PathWise** · ICML 2026 | Core | Includes CVRP-ACO | Candidate fitness, a graph of program derivations, and feedback from specialized critics. | The policy agent proposes parent programs and a derivation instruction. A separate agent implements it and the evaluator selects the best rollout. | [Paper](https://proceedings.mlr.press/v306/gungordu26a.html) · [Code](https://github.com/oguzhangungordu/PathWise) |
| **RefineEvo** · ICML 2026 | Core | CVRP construction and CVRP-ACO | Population stagnation and diversity, operator validity and success rates, and retrieved positive and negative experiences. | The planner chooses a search mode and which evolutionary operations to apply. The system can revise operation prompts that stop working. | [Paper](https://proceedings.mlr.press/v306/wu26ap.html) · [Code](https://github.com/samwu-learn/RefineEvo) |
| **ReVEL** · 2026 preprint | Core | Mainly TSP and online bin packing, with additional CVRP-ACO tests | Structured performance profiles group candidates by behavior. Subsequent rounds provide scores and a history of prior refinements. | The LLM interprets the profile of a group and proposes targeted program refinements. | [Paper, §3 and Appendix D](https://arxiv.org/html/2604.04940v1) |
| **PyVRP+** · AAMAS 2026 | Core | CVRP and VRP variants, with evolution on TSP | Candidate code and measured performance, plus recorded critiques of earlier design hypotheses. | The LLM diagnoses weaknesses, forms a design hypothesis, and implements a revised HGS component. | [Paper](https://arxiv.org/html/2604.07872v1) · [Code](https://github.com/ra-MANUJ-an/pyvrp-code) |
| **RouteRepair** · 2026 preprint | Core | TSP and CVRP, including CVRP construction and ACO | Routing failures, solver traces, program context, and matched parent–child evaluations. | The LLM edits a reusable scoring rule to address the bounded failure objective. The evaluation protocol measures recovery and collateral degradation. | [Paper, §§3.4–3.6](https://arxiv.org/html/2609.11452v1) |
| **Revisiting Learning to Delegate** · 2026 preprint | Core | Large-scale CVRP | A discovery history and per-case development diagnostics, including variation by customer distribution. | The LLM proposes a reusable subproblem-selection rule. A fixed routing harness evaluates it and validation selects the final candidate. | [Paper](https://arxiv.org/abs/2611.31090) · [Code](https://github.com/MaxWangZY/revisiting-learning-to-delegate) |
| **HeurEvo** · 2026 preprint | Core | Uniform and clustered CVRP, TSP, and other optimization tasks | Execution scores, progress within each island, and cross-island evidence about reusable components. | The LLM planner revises a candidate solver's component composition and budget allocation. The coder implements it. A bandit and a stagnation rule schedule the island and the plan review. | [Paper, §§3–4.1](https://arxiv.org/html/2609.36303v1) |
| **HMACE** · 2026 preprint | Comparison | TSP, online bin packing, knapsack, and flow-shop scheduling | The evaluator returns a fitness score and a behavior descriptor. The archive supplies diverse historical examples. | The proposer drafts new strategies from retrieved examples and the generator implements them. Archive updates follow the evaluation results. | [Paper, §3.2, Fig. 2](https://arxiv.org/html/2605.07214v1) |
| **CF-AHD** · 2026 preprint | Comparison | CVRP, including CVRPLIB X, job-shop scheduling, and online bin packing | A prescribed counterfactual check substitutes a reference decision at one construction step, completes the route with the existing rule, and reports the resulting cost change. | The LLM interprets the selected counterfactuals and revises the scoring rule. The outer program schedules which checks to run. | [Paper, §§3.3–3.4, Algorithm 1](https://arxiv.org/html/2612.11831v1) |
| **ReEvo** · NeurIPS 2024 | Comparison | Includes CVRP-ACO | Fitness-ranked candidate pairs and short- and long-term verbal reflections. | The LLM describes differences between candidates and uses those reflections to write a revised heuristic. The framework schedules the evolutionary operators. | [Paper](https://arxiv.org/abs/2402.01145) |
| **Directing to Diversify (PRS)** · 2026 preprint | Comparison | Includes CVRP | Fitness changes and stagnation indicators drive adaptation of the search. | The LLM perturbs and rewrites candidates along a selected direction. Epsilon-greedy and UCB rules select the root and perturbation direction. | [Paper, Algorithm 1](https://arxiv.org/html/2610.31048v1) |
| **VRPAgent** · TMLR 2026 | Comparison | CVRP, VRPTW, and prize-collecting VRP | Fitness of generated removal and insertion-order operators within LNS. | The LLM writes operator implementations. The genetic search selects candidates by fitness. | [Paper](https://arxiv.org/pdf/2510.07073v2) · [Code](https://github.com/ai4co/vrpagent) |
| **G-LNS** · 2026 preprint | Comparison | Includes CVRP | Joint performance of destroy–repair pairs. | The LLM proposes operator variants. The evolutionary framework pairs and selects them through joint evaluation. | [Paper](https://arxiv.org/html/2602.08253v1) · [Code](https://github.com/ZBoyn/G-LNS) |
| **AILS-AHD** · 2026 preprint | Comparison | CVRPLIB | Routing performance after embedding candidate ruin heuristics in adaptive iterated local search. | The LLM generates ruin heuristics. The outer design framework evaluates and selects implementations. | [Paper](https://arxiv.org/html/2602.23092v2) |
| **LLM-BS** · GECCO Companion 2026 | Comparison | CVRPLIB | The design loop evaluates pairs of construction and guided-local-search heuristics. | The LLM supplies candidate heuristics. The beam search expands and prunes combinations. | [Proceedings abstract](https://doi.org/10.1145/3795101.3815561) |
| **Ballad** · NeurIPS 2026 | Comparison | Includes CVRP-ACO | Measured program performance and program genealogy. | The selected LLM generates candidates. A bandit uses feedback to route requests to the next LLM. | [Paper](https://arxiv.org/html/2611.17241v2) · [Code](https://github.com/idea-iitd/Ballad) |
| **LaF-MCTS** · 2026 preprint | Comparison | Large-scale CVRP | Scores of candidate decompositions and subsolver components. | The LLM proposes component code. Tree search selects which branch to extend. | [Paper](https://arxiv.org/html/2605.03339v1) |
| **BEAM** · *Machine Learning for Computational Science and Engineering*, 2026 | Comparison | Includes CVRP | Performance of evaluated solver configurations. | A genetic algorithm evolves solver structures and tree search fills component slots. This provides a structure-search baseline. | [Paper](https://doi.org/10.1007/s44379-026-00108-5) |
| **PAEvo** · PPSN 2026 | Comparison (provisional) | CO benchmarks. VRP coverage pending verification. | The proceedings abstract describes plan–algorithm co-evolution. The exact feedback path needs full-text confirmation. | The abstract supports LLM-based plan and heuristic generation. Decision authority within the planning loop remains unverified. | [Proceedings, pp. 316–331](https://doi.org/10.1007/978-3-032-36217-9_20) |
| **Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers** | Comparison (provisional) | Neural vehicle routing solvers | The lab bibliography identifies the topic. Feedback and experimental scope remain unverified. | The exact merging decisions made by the LLM remain unverified. | [Lab bibliography](https://github.com/OLLab-SYSU/FM4OR/blob/7a96090304db1f98b44461a289421f42d293783a/README.md#5-llm-as-coordinators-for-solving-workflow-organization) |

### C2. Heuristic Design with Agent-Directed Experiments

The agent can choose an inspection, diagnosis, or development trial to gather evidence before editing or submitting a candidate. The formal evaluator may still own acceptance. EpicCO illustrates this division on a complete CVRP solver.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **AHD Agent** · 2026 preprint | Core | CVRP construction and CVRP-ACO | Train-instance characteristics, AST novelty and similarity, feasibility, errors, scores, and evaluation budget. | The agent chooses whether to inspect instances or code, revise the heuristic, or submit it for evaluation. | [Paper](https://arxiv.org/html/2605.08756v2) · [Code](https://github.com/Antoniano1963/AHD-Agent) |
| **AlgoEvo** · 2026 preprint | Core | CVRP construction and CVRP destroy–repair design | Scores, tool results, component attribution, and evidence of interactions between operators. | The agent selects when to inspect, diagnose, edit, or evaluate. A documented CVRP run switches from editing one operator to jointly editing two. | [Paper, §§3–4, Fig. 4, Appendix F.2](https://arxiv.org/html/2609.15820v1) |
| **EpicCO** · 2026 preprint | Core | HGS-CVRP on CVRPLIB X, last-mile routing, and other CO tasks | Source code, island experiment history, a shared board, and results from development-instance trials. | The agent chooses a source-code modification and can build and test it before submission. An independent judge accepts or rejects it through matched tests. | [Paper, §§IV-A–IV-C, Table I](https://arxiv.org/html/2612.02477v1) |
| **TRACE** · 2026 preprint | Comparison | Cloud and 5G resource assignment | System logs expose behaviors hidden by aggregate fitness scores. | The reasoner proposes what to test and the coder implements and runs the diagnostic. The resulting insight or tool informs heuristic generation. | [Paper](https://arxiv.org/html/2610.01887v1) |

### C3. Heuristic Design with Evolving Workflows

The system revises reusable guidance or decision rules for subsequent design runs. AutoSECO evaluates a revised skill by developing a fresh solver. HEMO evaluates revised harness modules by running the operator-design workflow again. This differs from editing the source code of one candidate solver.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **AutoSECO** · 2026 preprint | Core | Skill evolution on TSP, transfer to CVRP and other CO tasks | Per-instance gaps, solver source code, and the records of how a solver was developed. | The skill evolver decides how to rewrite solver-development instructions. A fresh agent builds a solver under the revised skill, and its score determines retention. | [Paper, §§III-B–III-C, §IV-D](https://arxiv.org/html/2611.30139v1) |
| **HEMO** · 2026 preprint | Core | Bi-objective CVRP and other multi-objective CO tasks | Downstream hypervolume and runtime from a new harness version, plus history and stagnation reports. | Discounted UCB selects the harness module to update. LLM agents design and implement the replacement, such as a rule for experience retrieval or target selection. | [Paper, §§IV-A–IV-C, §V](https://arxiv.org/html/2610.40023v1) |
| **Dream-COP** · 2026 preprint | Comparison | Includes TSP | Replay on historical search trees shows discovered program quality and search cost. | A policy agent proposes executable rules for opening branches, extending branches, and stopping. Replay selects a policy that runs during later discovery. | [Paper](https://arxiv.org/html/2610.36618v1) |
| **MeLA** · *Expert Systems with Applications*, 2026 | Comparison | TSP, bin packing, and other applications | History of design reasoning, execution errors, and measured fitness. | The LLM distills that history into revised instructions for subsequent heuristic generation. | [Paper, Prompt Evolution](https://arxiv.org/html/2507.20541v2) · [Journal article](https://doi.org/10.1016/j.eswa.2026.133022) |
| **EvoPH** · Findings of ACL 2026 | Comparison | TSP and bin packing | Historical performance and failures of heuristics produced under different prompts. | The framework co-evolves reusable guidance prompts with candidate programs. The LLM uses the evolved guidance to produce and revise the programs. | [Paper, §3](https://aclanthology.org/2026.findings-acl.245/) |

#### Comparisons on Generator Training and Evaluation Design

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **CALM** · ICLR 2026 | Comparison | Includes CVRP-ACO | Candidate fitness informs population selection and supplies reward for GRPO. | The LLM generates code under externally sampled operators and parents. GRPO updates its generation policy. | [Paper](https://openreview.net/pdf?id=x6bG2Hoqdf) |
| **EPOCH** · 2026 preprint | Comparison | TSP, online bin packing, and knapsack | Instance-level coverage, candidate comparisons, and a teacher's critique yield preference and distillation signals. | The teacher proposes a critique and the generator revises the code. The outer bandit and selection rules choose operators and parents. | [Paper](https://arxiv.org/html/2610.17379v1) |
| **From Search to Signal (SVC)** · 2026 preprint | Comparison | Includes CVRP-ACO and TSP | Actual admission to the retained set and a proxy for future parent reuse shape the generator's training reward. | The LLM generates candidate code under CALM's existing search rules. SVC changes the reward used to update the model. | [Paper, §3, Fig. 1, Appendix B.1](https://arxiv.org/html/2609.39383v2) |
| **ERDR** · 2026 preprint | Comparison | Dynamic TSP | Held-out reselection scores, re-solving time, inter-group variability, and tail-risk measures. | The underlying LLM-AHD method generates candidates. The ERDR wrapper changes how candidates are evaluated and retained. | [Paper](https://arxiv.org/html/2611.32576v1) |

## Benchmarks and Related Reading

- **RoutBench** provides natural-language descriptions, instances, and feasibility checks for complex VRP variants. [Paper](https://arxiv.org/abs/2502.15359)
- **CO-Bench** evaluates candidate algorithm implementations across combinatorial optimization tasks. [Paper](https://arxiv.org/abs/2504.04310) · [Code](https://github.com/sunnweiwei/CO-Bench)
- **Vehicle Routing Problem Meets Large Language Models** motivates the role-based headings. A draws on the modeling role (§III), B brings together route reasoning and solver workflow orchestration (§§IV-B, V-A), and C develops automated heuristic design (§IV-A). [Xiu et al.](https://arxiv.org/html/2607.00604v1)
- **Large Language Models for Combinatorial Optimization** gives the broader systematic review of LLM roles and evaluation in combinatorial optimization. [Da Ros et al.](https://doi.org/10.1145/3801961)
- **Literature discovery**. [Awesome LLM4AAD](https://github.com/CIAM-Group/awesome-llm4aad) · [Foundation Models for Optimization and Reasoning](https://github.com/OLLab-SYSU/FM4OR)
