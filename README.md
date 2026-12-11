# LLM Agents for Combinatorial Optimization: A Brief Survey

This reading list covers LLM agents that formulate optimization models, solve individual instances, or design reusable algorithms. It includes **78 papers** and records each paper's evaluated tasks, feedback, LLM decisions, and supporting sections or figures. Literature checked through 10 December 2026. Review labels rechecked on 11 December 2026.

The task map shows representative benchmarks across routing, scheduling, packing and knapsack, and MIP/MILP. A task can appear in several roles. For example, generating constraints for a CVRP model belongs to A, improving a route for the current CVRP instance belongs to B, and evolving an operator for future CVRP instances belongs to C.

![Representative benchmarks in routing, scheduling, packing and knapsack, and MIP/MILP](figures/Agentic-CO-problem-coverage.png)

## Contents

- [A. Agent as Modeler](#a-agent-as-modeler) · [B. Agent as Optimizer](#b-agent-as-optimizer) · [C. Agent as Designer](#c-agent-as-designer)
- [A1. Problem Formulation](#a1-problem-formulation) · [A2. Model Reformulation](#a2-model-reformulation)
- [C1. Planning and Memory](#c1-planning-and-memory) · [C2. Tool Use](#c2-tool-use) · [C3. Skill and Harness Evolution](#c3-skill-and-harness-evolution)
- [Task coverage](#task-coverage) · [Benchmarks and evidence boundaries](#benchmarks-and-evidence-boundaries) · [Venue checks](#venue-checks)
- [LLM-based AHD comparisons](#llm-based-ahd-comparisons) · [Pending full-text checks](#pending-full-text-checks) · [Source audit and changes](#source-audit-and-changes)

## How to Read This List

The `Use in review` labels in A and B describe how each paper is used.

- **Core** papers provide a documented example of the mechanism discussed in the section. Each entry identifies the feedback, a decision made by the LLM, and an evaluation of the resulting workflow. Several papers can share a role while illustrating different decisions or feedback sources.
- **Comparison** papers clarify a specific boundary, such as fixed workflow control, solver verification, or model training. The relevance of each comparison is stated in its row.
- The [pending full-text checks](#pending-full-text-checks) list records with a concrete link to a role and a specific question still open. These papers count toward the reading list. The list limits each entry to claims supported by the available sources. Publication status appears alongside the paper title.

For papers with several workflows, assign the role by the output of the experiment under discussion. Albrecht et al. return a schedule in one mode and a reusable program in others. The same source therefore appears in B and C. [§7.1 and Table 12](https://arxiv.org/html/2611.17682)

## A. Agent as Modeler

![Two modeler workflows with parallel rows for problem formulation and model reformulation](figures/A-modeling-workflow.png)

**A1 starts from requirements or data.** PEARL illustrates how the agent can execute a partial formulation, inspect solver diagnostics, and decide how to revise it. **A2 starts from an existing model or formulation.** FormuEvo illustrates how the agent uses solver behavior to find a more efficient representation. For both, record whether validation uses execution, constraint probes, or a formal equivalence check. [PEARL §3](https://arxiv.org/html/2607.18256v2) · [FormuEvo §§3.2–3.4](https://aclanthology.org/2026.emnlp-main.221.pdf) · [FLARE §5](https://arxiv.org/html/2608.25220)

### A1. Problem Formulation

| Paper and status | Use in review | Evaluated tasks | Feedback and LLM decision | Source |
|---|---|---|---|---|
| **PEARL** · NeurIPS 2026 | Core | Natural-language optimization modeling benchmarks, including mixed-integer models | Partial Python execution and solver diagnostics inform when to test an unfinished model, what to revise, and when to return it. | [§3, Fig. 2 and §4.2](https://arxiv.org/html/2607.18256v2) · [NeurIPS](https://neurips.cc/virtual/2026/poster/152032) |
| **OptiMind** · NeurIPS 2026 | Core | Mixed optimization modeling benchmarks, with a CVRPTW example | The LLM uses solver statuses, errors, or objective values to revise its formulation and implementation. Headline results aggregate across problem types. | [Paper](https://arxiv.org/html/2509.22979v3) · [NeurIPS](https://neurips.cc/virtual/2026/poster/152943) |
| **NEMO** · ICML 2026 | Core | Mixed optimization modeling and industrial scheduling use cases | A coding agent revises the optimizer using execution feedback and results from a separately implemented simulator. The simulator and optimizer share an upstream structured description, which limits what their agreement establishes. | [§§3.5–3.7, Tables 1–3](https://arxiv.org/html/2601.21372) · [PMLR](https://proceedings.mlr.press/v306/song26z.html) |
| **OptMaster** · ICML 2026 | Core | General optimization modeling benchmarks. The paper also evaluates reusable heuristic design separately. | The LLM reuses candidate solutions, verifier outputs, and prior debugging context to revise executable formulations. The DAG controller samples parents and allocates the search. | [§§3.2–3.3, §4.2.2 and Algorithm 1](https://raw.githubusercontent.com/mlresearch/v306/main/assets/lin26i/lin26i.pdf) · [PMLR](https://proceedings.mlr.press/v306/lin26i.html) |
| **DRoC** · ICLR 2025 | Core | CVRP and rich VRP variants | The LLM router sees an execution error and chooses debugging or retrieval. The generator revises constraint-handling code using the traceback or retrieved documentation. | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/file/73d6c3e4b214deebbbf8256e26d2cf45-Paper-Conference.pdf) |
| **RLEA** · PPSN 2026 | Core | 48 VRP variants | The learned planner chooses refinement, retrieval, or memory reuse from execution outcomes and history. The LLM executor decides how to revise the implementation. | [Full text](https://arxiv.org/html/2609.00859v1) · [Proceedings](https://doi.org/10.1007/978-3-032-36217-9_21) |
| **Agentic AI-Assisted Modeling for Production Scheduling** · 2026 preprint | Core | JSSP, FJSP, flow shop and warehouse scheduling cases | Coding agents use CP Optimizer documentation retrieved through MCP and execution traces to implement and revise models. Expert assessment checks formulation and execution against a direct-LLM baseline. | [§§3–4 and Table 7](https://arxiv.org/html/2610.10184) |
| **OptiSkill** · EMNLP 2026 | Core | Mixed OR benchmarks, with a TSP case study | Result and verification feedback prompt the LLM to revise the model. Successful revisions also supply reusable entries for the modeling SkillBank. The system governs skill admission and regression checks. | [§§2.2–2.3, Appendix C.1 and Fig. 5](https://aclanthology.org/2026.emnlp-main.1316.pdf) |
| **OptiAgent** · 2026 preprint | Core | Four benchmark suites spanning LP, MILP and nonlinear models | Feedback about interpretation, mathematical structure, or code execution routes back to the relevant agent, which revises its artifact. The framework specifies these return paths. | [§§2–3, especially §3.4.2](https://arxiv.org/html/2607.05346) |
| **ORSMT** · 2026 preprint | Core | Twelve optimization-modeling benchmarks, limited to supported affine rational relations for formal checks | SMT counterexamples localize disagreement among source requirements, written math, and runnable code. A revision LLM can edit the source artifact, and the verifier checks the revised result. The framework can also reconstruct an artifact directly. | [§4, Fig. 1, §5 and Appendices B.4, D.3](https://arxiv.org/html/2610.29145) |
| **VERAS** · 2026 preprint | Core | ORAgentBench, mixed OR tasks | Candidate execution, structural checks and residual violations guide the coding LLM's revisions to the current program. The recovery and acceptance rules are fixed. Modeling edits belong here and direct search improvements for an instance connect to B. | [§§3.1–3.4, Fig. 2, §5](https://arxiv.org/html/2610.24329v1) |
| **LangNCO** · 2026 preprint | Core | CVRP with additional natural-language constraints | Parsing, schema validation or compilation failures prompt the LLM to revise a constraint rule. The compiled constraint supplies an action mask to a neural route decoder. | [Paper](https://arxiv.org/html/2610.23190v1) |
| **Self-Guided LLM Reasoning for Error Diagnosis** · 2026 preprint | Comparison | VRP variants and bin-packing input checks | The LLM revises diagnostic code after execution errors and interprets its reports to correct an instance specification. Use this to compare input auditing with formulation of variables, objectives, and constraints. | [§§4.2–4.3, Tables 2 and 5](https://arxiv.org/html/2610.21393) |
| **VRPCoder and VRPBench** · Findings of EMNLP 2026 | Comparison | 21 VRP variants | Constraint probes test semantic omissions in generated Gurobi code and provide training signals. Use it to compare model validation protocols. | [ACL Anthology](https://aclanthology.org/2026.findings-emnlp.1787/) |
| **Complex Optimization Modeling via Multiagent Fine-Tuning and Skill-Augmented Reasoning** · NeurIPS 2026 | Comparison | NL4Opt, MAMO EasyLP and ComplexLP, IndustryOR, and OptMATH, as listed in Table 1 | Fig. 2 assigns modeling subtasks to six agents. The documented solver-verification loop resamples failed trajectories for training. At inference, agents receive skill checklists. Use this to compare staged modeling and training-time feedback. The full paper was unavailable in this check. | [NeurIPS](https://neurips.cc/virtual/2026/poster/155127) · [OpenReview](https://openreview.net/forum?id=8DDcXg3IK4) · [Reproduced Fig. 2 and Table 1](https://lacuna.tiptreesystems.com/work/complex-optimization-modeling-via-multiagent-fine-tuning) |

### A2. Model Reformulation

| Paper and status | Use in review | Evaluated tasks | Feedback and LLM decision | Source |
|---|---|---|---|---|
| **FormuEvo** · EMNLP 2026 | Core | TSP, JSSP and other integer optimization settings | The diagnostic LLM interprets solver logs and proposes changes to variables, constraints, or relaxations. The evolutionary controller selects and tests candidate formulations. Finite-instance agreement and formal equivalence are different evidence. | [§§3.2–3.4, Tables 1–3 and Appendix A.2](https://aclanthology.org/2026.emnlp-main.221.pdf) |
| **LLM-Guided Evolutionary Search for Constraint Model Reformulation** · 2026 preprint | Core | Eight constraint-programming benchmarks, including car sequencing, aircraft tail assignment, and vessel loading | A search strategy chooses the archived examples and prompt context. The LLM uses measured solver performance and retained examples to write a revised formulation. Candidate solutions are checked against the original model, and Table 2 reports held-out solve performance. | [§4, Algorithm 1 and §6, Table 2](https://arxiv.org/html/2607.28268) |
| **Improving Constraint Models with LLM Agents** · ICTAI 2026 | Core | Constraint programming, including TSP | The agent proposes alternative CP models and diagnoses solver runtime or sanity-check failures. The verifier tests candidate solutions against the original CPMpy model. | [Full text](https://arxiv.org/html/2608.08127v2) · [Official program](https://ictai.computer.org/2026/wp-content/uploads/sites/7/2026/10/ICTAI-Conference-Program.pdf#page=2) |
| **ReFrame** · preprint, revised December 2026 | Core | CVRP, last-mile routing with time windows, KP, online and offline BPP, and other CO tasks | The LLM revises mappings into and out of a transformed problem using feasibility and original-task solution quality. The paper also co-designs heuristics, a C component. | [December revision, §3 and Appendix C.3](https://arxiv.org/html/2505.20242v2) |
| **FLARE** · NeurIPS 2026 | Comparison | MILP FormulationBench, including a TSP cutting-plane example | Proof-state feedback guides the LLM's revisions to an equivalence proof for a supplied reformulation. Lean checks the certificate. This is evidence for certifying a reformulation. | [§5 and Appendix C](https://arxiv.org/html/2608.25220) · [NeurIPS](https://neurips.cc/virtual/2026/poster/149137) |
| **FJSP-E2E** · *Journal of Manufacturing Systems*, 2026 | Comparison | Flexible job-shop model reconfiguration | The system edits data and CP-SAT extensions as shop-floor requirements change. Its process checks expose omitted scheduling constraints even when makespan agrees. This provides a validation reference for reformulation under unchanged requirements. | [Journal article](https://www.sciencedirect.com/science/article/abs/pii/S0278612526002219) |
| **AutoREM** · NeurIPS 2026 | Comparison | AutoRO-Bench and external robust optimization instances | A reflector uses failed offline reformulation attempts to build an experience memory. The LLM uses that memory to derive deterministic counterparts during evaluation. This extends the discussion to offline memory and robust optimization. | [§§4–5 and Appendix N.3, Table 12](https://arxiv.org/html/2605.11813) |

## B. Agent as Optimizer

![Instance-solving loop with direct solution edits, solver execution, and feedback from verification](figures/B-instance-solving-workflow.png)

**The output is a verified result for the current instance.** Start with DRAGON, where the agent chooses a region to reopen and proposes a local replacement. Then compare LLM4EO, where the agent rewrites an operator during a single scheduling run, and RIFT, where it launches solver experiments and returns verified bounds. This lets us discuss route repair, search control and per-instance code together in one chapter. [DRAGON §§3–4](https://arxiv.org/html/2601.06502v2) · [LLM4EO §§4.2–4.3](https://arxiv.org/html/2511.16485v3) · [RIFT §§2–4](https://arxiv.org/html/2612.10892v1)

| Paper and status | Use in review | Evaluated tasks | Feedback and LLM decision | Source |
|---|---|---|---|---|
| **DRAGON** · AAMAS 2026 | Core | TSPLIB, CVRPLIB. Full-length case studies also cover offline 1D BPP and true multiple-knapsack assignment. | From the incumbent and earlier feasibility feedback, the decomposer chooses which part to reopen and the reconstructor proposes a local replacement. A checker validates reintegration. The Weibull packing cases start from First-Fit Decreasing and refine a full packing. | [§§3, 4.1.3–4.1.4, 4.4, Tables A12 and A14](https://arxiv.org/html/2601.06502v2) · [Proceedings record](https://ink.library.smu.edu.sg/sis_research/11394/) |
| **AFL** · ICLR 2026 | Core | CVRP and rich VRP variants | LLM agents use execution failure, feasibility diagnostics, and code review to revise the instance-specific solution program. An external execution stage verifies the resulting route plan. | [§3.4 and Table 3](https://arxiv.org/html/2510.16701) · [Proceedings](https://openreview.net/pdf?id=BMOgYw4EhQ) |
| **A-DEC** · 2026 preprint | Core | Large-scale CVRP | Tells the LLM cluster compactness, demand–capacity balance, and resource use. The LLM decides whether to split, rebalance, or stop. OR-Tools solves and refines the resulting routes. | [§§3.2–3.3 and §4.2](https://arxiv.org/html/2606.31820v1) |
| **HeurAgenix** · 2025 preprint | Core | Includes CVRP | Current state and tool descriptions guide the LLM's shortlist of existing heuristics. Monte Carlo rollouts rank the shortlist and the program executes the chosen heuristic. | [§3.2 and Appendix F.2](https://arxiv.org/html/2506.15196v2) |
| **LLM-ALNS** · *Systems*, 2026 | Core | Multi-depot CVRPTW | Every 50 iterations ALNS reports progress, acceptance, operator effectiveness, and feasibility. The LLM proposes bounded changes to destroy size, operator weights, or temperature. ALNS executes the neighborhood moves. | [§§4.1–4.4 and §5.1](https://www.mdpi.com/2079-8954/14/10/1200) |
| **LLM4EO** · 2026 arXiv revision | Core | FJSP | Evidence of stagnation and current operator behavior leads the LLM to rewrite the gene-selection function. The GA applies it to choose neighborhoods and evaluates schedules for the same instance. | [§§4.2–4.3, Algorithms 1–2, Fig. 3 and §5.3](https://arxiv.org/html/2511.16485v3) |
| **Agent-written Heuristics for Unsolved Job-Shop Instances** · November 2026 preprint | Core | JSSP and FJSP, including transport-constrained cases | In mode A, the coding agent tests instance-specific approaches, including changing to a fixed-makespan formulation with time windows for a large JSSP. An independent checker verifies the schedule. The same paper's modes B and C deliver reusable solvers and belong with C. | [§5.3, §7.1 and Table 12](https://arxiv.org/html/2611.17682) |
| **Know-The-Ropes** · 2025 preprint | Comparison | Standard 0–1 KP with 3–8 items and a task-assignment case | A controller sends each item and the previous feasible states to a worker, then sends the expanded states to a trimmer. A reporter extracts the best final state. This is a fixed dynamic-programming workflow for comparison with adaptive control of the current solve. | [§4.1 and Appendix D.1](https://arxiv.org/html/2505.16979) |
| **RIFT** · December 2026 preprint | Core | All 240 MIPLIB 2017 Benchmark v2 instances | The agent uses instance structure, bounds, solve status, and tool results to try reformulation, decomposition, instance-specific code, or proof. A parallel conventional solver advances the same solve and the controller aggregates valid bounds. | [§§2–4 and §6](https://arxiv.org/html/2612.10892v1) |
| **LLM4MIP** · 2026 preprint | Core | 217 open MIPLIB instances in the study's snapshot | The agent uses instance structure and solver experiments to decide which primal heuristic, equivalent reformulation, or bound to try. The workflow checks the result on the original problem. | [§§2–3](https://arxiv.org/html/2611.38194) · [Project](https://llm4mip.github.io/) |
| **APEC** · 2026 preprint | Core | Per-instance MIP configuration with COPT | Solve logs and performance profiles guide the LLM's next parameter hypothesis. Independent COPT trials test those proposals on the current instance. | [Paper](https://arxiv.org/html/2611.30670) |
| **LDST** · November 2026 preprint | Core | 215 MIP instances across five benchmark sets, with individual and grouped tuning experiments | SCIP logs yield diagnostic summaries. The LLM proposes sparse edits to the incumbent configuration within a whitelist. The controller validates the proposal, reruns SCIP, and records the next result. | [§§3–4, Fig. 1, §§5.1–5.3 and Table 3](https://arxiv.org/html/2611.00621v1) |
| **GRIMIP** · 2026 preprint | Core | Instance-specific Gurobi configuration for MIP | The LLM proposes configurations and predicts their performance and uncertainty using previous trials. An expected-improvement acquisition rule chooses which proposal Gurobi runs next. | [Fig. 1, Methodology and Tables 3–4](https://arxiv.org/html/2606.23299v3) |
| **AutoMIP** · ICLR 2027 submission, 2026 preprint | Core | MIPLIB and MINLPLib. Only the MIP results support the MIP entry here. | Verified experiment outcomes are stored in an algorithm tree. The agent chooses a hypothesis or branch to investigate for the current instance. | [§§3–4](https://arxiv.org/html/2609.39360) · [Submission record](https://acceptodds.com/papers/iclr2027-49156) |
| **PALL** · NeurIPS 2026 | Core | Large-scale SC, MVC, MIS, and mixed-integer knapsack set (MIKS) | The fine-tuned LLM reads the current MILP search state and recent operator choices and rewards. It selects an existing operator that fixes part of the incumbent. A sub-MIP solver repairs the neighborhood. The authors also compare the selector with bandits on the same operator bank. Classification is supported by Fig. 1 and the authors’ public tables. The full paper was unavailable in this check. | [NeurIPS](https://neurips.cc/virtual/2026/poster/150513) · [OpenReview](https://openreview.net/forum?id=hXb3PI8MAB) · [Reproduced Fig. 1](https://lacuna.tiptreesystems.com/work/process-aware-lns-for-large-scale-milp) · [Authors’ shared-bank comparisons](https://acceptodds.com/papers/neurips2026-150513) |
| **TRAIL-LNS** · AAAI 2027 acceptance reported by authors | Comparison | SC, capacitated facility location, MIPLIB | A learned graph-based policy chooses which binary variables to release. SCIP repairs that neighborhood. This is a neural control comparison for PALL's online LLM selector. | [Appendices C–D](https://arxiv.org/pdf/2612.13129#page=14) · [Venue note](https://arxiv.org/abs/2612.13129) |
| **Nominate-then-Adjudicate** · IEEE BigData 2026 short paper, author-reported | Comparison | Synthetic MIP families and Ecole instances | The LLM chooses one SCIP configuration from a learned shortlist before solving, using instance features and memory from prior runs. This is a comparison for trial-based tuning. | [§IV and Algorithm 1](https://arxiv.org/html/2610.29391) |

## C. Agent as Designer

![Three designer workflows for planning and memory, tool use, and skill and harness evolution](figures/C-algorithm-design-workflow.png)

**The output is reusable across instances or future design runs.** The first two subsections concern candidate algorithms. The third concerns the design workflow itself. Some papers contribute to multiple mechanisms, so each entry names the mechanism supported by its evidence.

- **C1 · Planning and Memory.** PathWise uses prior scores, derivations and critic feedback to choose the next design to explore. [PathWise §3 and Fig. 2](https://arxiv.org/html/2601.20539v2)
- **C2 · Tool Use.** AgenticEvolve lets the agent design and run its own diagnostic experiments before submitting a candidate. [AgenticEvolve §§III–V](https://arxiv.org/html/2610.31326)
- **C3 · Skill and Harness Evolution.** HEMO tests changes to modules that steer later design, such as how the system retrieves prior evidence. [HEMO §§IV–V](https://arxiv.org/html/2610.40023)

**Date** uses the arXiv v1 month when an arXiv version is listed. Other entries use the publication or conference month, or the year when only that is verified. **Problem** lists representative tasks.

### C1. Planning and Memory

| Paper | Problem | Planning and memory | Venue | Date |
|---|---|---|---|---|
| [SimpleEvol](https://arxiv.org/html/2609.37172v3) | TSP, CVRP-ACO, FSSP | Uses scores, failures, and trial history to choose the next heuristic idea. The framework evaluates each proposal. | NeurIPS 2026 | 2026-09 |
| [PathWise](https://arxiv.org/html/2601.20539v2) | TSP, CVRP, KP, BPP, OBPP | Selects parent programs and a design direction from scores, derivation history, and critic feedback. | ICML 2026 | 2026-01 |
| [RefineEvo](https://arxiv.org/html/2607.11358) | CVRP, CVRP-ACO, TSP, OBPP | Uses population state and retrieved experience to choose exploration, refinement, and an evolutionary operator. | ICML 2026 | 2026-07 |
| [HeurEvo](https://arxiv.org/html/2609.36303v1) | TSP, CVRP | Uses trial and cross-island evidence to revise solver composition and internal budgets. | arXiv | 2026-09 |
| [MEMOIR](https://arxiv.org/pdf/2605.17539) | PVRP | Revises solvers using branch-local traces and cross-branch lessons. The tree controller selects repair or improvement. | arXiv | 2026-05 |
| [ReVEL](https://aclanthology.org/2026.findings-emnlp.1030/) | TSP, CVRP-ACO, BPP | Uses grouped scores and recurring failures to propose a new mechanism or refine an existing one. | Findings of EMNLP 2026 | 2026-10 |
| [Revisiting Learning to Delegate](https://arxiv.org/html/2611.31090v1) | CVRP | Uses past tests and route-cost changes to form the next hypothesis and revise a reusable subproblem-selection rule. | arXiv | 2026-11 |
| [RouteRepair](https://arxiv.org/pdf/2609.11452v1) | TSP, CVRP, CVRP-ACO | Diagnoses a failure from route traces and specifies a targeted repair for a second LLM to implement. | arXiv | 2026-09 |
| [CF-AHD](https://arxiv.org/html/2612.11831v1) | CVRP, JSSP, OBPP | Uses evaluator-provided counterfactual gains to identify weaknesses and revise the scoring rule. | arXiv | 2026-12 |
| [EPOCH](https://arxiv.org/html/2610.17379v1) | TSP, KP, OBPP | Revises a candidate after a teacher LLM diagnoses its failures. The resulting pairs also train the generator. | arXiv | 2026-10 |
| [MeEvo](https://arxiv.org/html/2606.14202v5) | TSP, TSP-ACO, BPP-ACO | Uses scores, errors, and reasoning traces to propose the next edit within a scheduled evolution cycle. | arXiv | 2026-06 |
| [HMACE](https://arxiv.org/html/2605.07214) | TSP, OBPP, PFSP | Uses archived heuristics to propose a strategy for the generator. The framework retrieves examples and selects survivors. | arXiv | 2026-05 |
| [MEoH-IDS](https://neurips.cc/virtual/2026/poster/155553) | TSP, CVRP, VRPTW | Distills reusable insights from successful programs. UCB selects insights for the next prompt. [Fig. 1 and Table 1](https://lacuna.tiptreesystems.com/work/insight-driven-search-a-framework-for-multi-objective) | NeurIPS 2026 | 2026-12 |
| [LLM-LNS](https://proceedings.mlr.press/v267/ye25j.html) | SC, MIS, MVC, MIKS | Uses prior designs and performance differences to revise reusable neighborhood rules and their guiding prompts. | ICML 2025 | 2025-07 |

### C2. Tool Use

| Paper | Problem | Tool use | Venue | Date |
|---|---|---|---|---|
| [AHD Agent](https://arxiv.org/html/2605.08756v2) | CVRP, CVRP-ACO | Chooses when to inspect instances or code, revise a heuristic, and submit it for evaluation. | arXiv | 2026-05 |
| [AlgoEvo](https://arxiv.org/html/2609.15820v1) | CVRP | Chooses what to inspect, diagnose, edit, or evaluate. Tool results can trigger joint operator edits. | arXiv | 2026-09 |
| [AgenticEvolve](https://arxiv.org/html/2610.31326) | OBPP, dynamic JSSP | Writes and runs diagnostic scripts, then chooses which revision to submit for formal evaluation. | arXiv | 2026-10 |
| [EpicCO](https://arxiv.org/html/2612.02477v1) | CVRP, JSSP, 2D BPP, MWIS | Uses source, experiment history, and a shared board to choose code changes and test them before judging. | arXiv | 2026-12 |
| [OR-Agent](https://arxiv.org/html/2602.13769v4) | CVRP | Chooses which code to revise or callback to add when current observations fail to explain a result. | arXiv | 2026-02 |
| [Agentic MIP Research](https://arxiv.org/html/2605.09186) | MILP, MIPLIB | Uses SCIP diagnostics to choose which constraint structure to investigate and how to test or repair a solver plugin. | arXiv | 2026-05 |
| [RACE-Sched](https://arxiv.org/html/2605.29262) | Dynamic FJSP | Interprets sandbox rollouts, guides the next dispatch-rule revision, and decides whether to continue exploring. | IJCAI 2026 main track | 2026-05 |
| [Agent-written Heuristics for Unsolved Job-Shop Instances](https://arxiv.org/html/2611.17682) | JSSP, FJSP | Uses experiments to revise or combine solvers and redirect compute toward promising approaches. | arXiv | 2026-11 |
| [How Good Are Coding Agents at Automatic Algorithm Design?](https://arxiv.org/html/2611.36339) | TSP, PFSP, ROADEF tasks | Chooses what code to write, run, or revise using shell, compiler, and evaluator feedback. | arXiv | 2026-11 |
| [ARES](https://doi.org/10.1016/j.swevo.2026.102487) | CVRP-ACO | Proposes mechanisms to investigate and interprets ablation or parameter-scan results. The framework schedules validation. | *Swarm and Evolutionary Computation* | 2026-08 |
| [LACE](https://doi.org/10.1038/s42256-026-01307-8) | JSSP, BPP, MDKP, MIS, SC | Builds and tests the problem interface and its verification code. The framework schedules heuristic evaluation and portfolio selection. | *Nature Machine Intelligence* | 2026-10 |

### C3. Skill and Harness Evolution

| Paper | Problem | Skill and harness evolution | Venue | Date |
|---|---|---|---|---|
| [AutoSECO](https://arxiv.org/html/2611.30139v1) | TSP, CVRP | Rewrites reusable development skills from solver gaps and development traces. Fresh solver-building runs test each revision. | arXiv | 2026-11 |
| [HEMO](https://arxiv.org/html/2610.40023) | MO-TSP, MO-CVRP, MO-KP, MO-FJSP | Proposes and implements a harness-module revision from recent traces. Discounted UCB selects the module. | arXiv | 2026-10 |
| [Dream-COP](https://arxiv.org/html/2610.36618v1) | TSP, KP, BPP, FSSP | Uses replay feedback to revise executable policies for opening branches, continuing them, and stopping. | arXiv | 2026-10 |
| [MeLA](https://arxiv.org/html/2507.20541v2) | TSP, BPP | Turns fitness, errors, and reasoning traces into revised prompts for later heuristic generation. | *Expert Systems with Applications*, 2026 | 2025-07 |

### LLM-based AHD Comparisons

| Paper | Problem | Comparison point | Venue | Date |
|---|---|---|---|---|
| [MECo](https://arxiv.org/html/2610.03316) | VRP, FJSP | The transfer-gap rule selects source populations. The LLM writes or combines heuristics from supplied examples. | arXiv | 2026-10 |
| [Ballad](https://arxiv.org/html/2611.17241) | TSP, CVRP, BPP, OBPP, GED | A bandit uses scores and program ancestry to choose the next LLM. The chosen model generates code. | NeurIPS 2026 | 2026-11 |
| [ERDR](https://arxiv.org/html/2611.32576) | Dynamic TSP | Re-solving time changes the fitness and selection rules for reusable heuristics. | arXiv | 2026-11 |
| [LaF-MCTS](https://arxiv.org/html/2605.03339) | CVRP | UCT chooses the design branch. The LLM implements components along that branch. | arXiv | 2026-05 |
| [LLM4Branch](https://arxiv.org/html/2605.10401) | SC, MIS, MILP | The LLM writes a branching program. The outer search samples parents and fits numerical parameters. | ICML 2026 | 2026-05 |
| [CheckMate](https://arxiv.org/html/2605.31049) | Distributed FJSP | A fixed verifier returns constraint violations. The LLM uses them to revise the program. | IJCAI 2026 main track | 2026-05 |
| [CALM](https://arxiv.org/abs/2505.12285) | TSP, CVRP-ACO, OBPP, OP | Heuristic evaluations supply rewards for updating generator weights. | ICLR 2026 | 2025-05 |
| [From Search to Signal](https://arxiv.org/html/2609.39383v2) | TSP, CVRP and other AHD tasks | Candidate validity, retention, and reuse supply rewards for generator post-training. | arXiv | 2026-09 |

### Pending Full-Text Checks

| Paper | Problem | Evidence still needed | Venue | Date |
|---|---|---|---|---|
| [PAEvo](https://link.springer.com/chapter/10.1007/978-3-032-36217-9_20) | CO tasks | C1. The [proceedings abstract](https://link.springer.com/chapter/10.1007/978-3-032-36217-9_20) confirms plan and code co-evolution. The chapter is subscription-only. Verify the task list and feedback to the planner. | PPSN 2026 | 2026-08 |
| [TRACE-EA](https://openreview.net/forum?id=jvrq9c1Y4a) | MO-TSP, MO-CVRP, MO-FJSP | C2. [Author responses](https://acceptodds.com/papers/iclr2027-14703) describe agent-selected trajectory queries. The PDF is inaccessible in this check. Verify the query-to-edit trace and ablation budgets. | ICLR 2027 submission | 2026 |
| [LSH](https://ieeexplore.ieee.org/abstract/document/11358979) | JSSP, FSSP, OSSP | C1. The publisher abstract confirms scheduling heuristic generation. Verify whether evaluation results reach the LLM and shape the next design. | *IEEE Transactions on Evolutionary Computation* | 2026 |

## Task coverage

| Family shown in figure | A · Modeler | B · Optimizer | C · Designer |
|---|---|---|---|
| **Routing · TSP/CVRP** | DRoC, RLEA, OptiSkill, FormuEvo, ReFrame | DRAGON, AFL, A-DEC, HeurAgenix | SimpleEvol, PathWise, RefineEvo, AlgoEvo, EpicCO |
| **Scheduling · JSSP/FJSP** | Production Scheduling modeling study, FormuEvo, FJSP-E2E for process checks | LLM4EO for FJSP, Albrecht et al. mode A for current-instance scheduling | CF-AHD and EpicCO for JSSP, AgenticEvolve for dynamic JSSP, RACE-Sched for dynamic FJSP, HEMO for multi-objective FJSP |
| **Packing and knapsack · KP/OBPP** | ReFrame for problem transformation | DRAGON for offline BPP and true multiple knapsack. Know-The-Ropes is a small fixed-pipeline KP comparison. Strict streaming OBPP lacks a strong B entry in this update. | PathWise and EPOCH for KP and online BPP, AgenticEvolve and CF-AHD for online BPP, LACE for offline 1D BPP and multidimensional KP |
| **MIP/MILP · MIS/MVC/SC and general benchmarks** | PEARL, OptiMind, ORSMT, FormuEvo, FLARE | RIFT and LLM4MIP for general MIP, LDST and GRIMIP for tuning, PALL for online operator selection on MIS, MVC, SC, and MIKS | LLM-LNS for MIS, MVC and SC, LLM4Branch and LACE for MIS and SC, Agentic MIP Research for solver plugins |

## Benchmarks and evidence boundaries

- **Packing.** Online construction receives one item and current bin capacities at a time. DRAGON uses the same Weibull distribution as online work, but it initializes with First-Fit Decreasing and revises existing groups from the full instance. Keep those protocols distinct when comparing scores. [PathWise online evaluator](https://github.com/oguzhangungordu/PathWise/blob/main/problems/bpp_online/eval.py#L19-L37) · [DRAGON §§4.1.3 and 4.4.1](https://arxiv.org/html/2601.06502v2)
- **Knapsack.** KP selects items under one capacity. The public PathWise MKP-ACO implementation selects one subset under several resource limits. DRAGON's multiple-knapsack case allocates items to independent knapsacks, as documented by the problem definition and synthetic experiments. [PathWise Appendix B.2](https://arxiv.org/html/2601.20539v2) · [PathWise MKP-ACO evaluator](https://github.com/oguzhangungordu/PathWise/blob/main/problems/mkp_aco/aco.py#L116-L135) · [DRAGON §§4.1 and 4.4.2](https://arxiv.org/html/2601.06502v2)
- **Benchmarking design.** CO-Bench tests reusable algorithms across 36 CO tasks. Its one-dimensional BPP contract provides all item sizes at once. HeuriGym and FrontierOR offer additional environments for agent-generated algorithms. [CO-Bench](https://sunnweiwei.github.io/co-bench/) · [Offline BPP contract](https://huggingface.co/datasets/CO-Bench/CO-Bench/blob/main/Bin%20packing%20-%20one-dimensional/config.py) · [HeuriGym](https://arxiv.org/html/2506.07972) · [FrontierOR](https://neurips.cc/virtual/2026/poster/139096)
- **Benchmarking current schedules.** DynaSchedBench gives a calibrated dynamic FJSP simulator and evaluates scheduling policies under different observations. Use the benchmark to analyze what a deployed agent can actually see. [ICML 2026 proceedings](https://proceedings.mlr.press/v306/cao26z.html) · [Paper](https://arxiv.org/html/2605.27566)
- **Benchmarking MIP.** Report the exact dataset and version. RIFT uses MIPLIB's 240 Benchmark v2 instances. LLM4MIP studies 217 instances from an open-instance snapshot. PALL reports a selected set of problem families in the public discussion. [MIPLIB](https://miplib.zib.de/) · [RIFT §4.2](https://arxiv.org/html/2612.10892v1) · [LLM4MIP](https://llm4mip.github.io/) · [PALL](https://acceptodds.com/papers/neurips2026-150513)

## Venue checks

| Source | Treatment in this update |
|---|---|
| **NeurIPS 2026** | Check acceptance against the official program. The PALL and MEoH-IDS entries identify the reproduced paper figures or tables that support their classification and record the remaining full-text access limitation. [Official program](https://neurips.cc/Downloads/2026) |
| **ICML 2026** | Use PMLR to confirm the archival paper and venue. PathWise, RefineEvo, NEMO, OptMaster, LLM4Branch and DynaSchedBench have proceedings records. [PMLR 306](https://proceedings.mlr.press/v306/) |
| **ICLR 2027** | Use the submission version and record its status per paper. The decision date in the official call is 16 December 2026. AutoMIP has readable methods. The remaining TRACE-EA checks are documented in the pending section. [Call for papers](https://iclr.cc/Conferences/2027/CallForPapers) |
| **AAAI 2027** | The official main-track decision date was 30 November 2026. TRAIL-LNS has a public manuscript and an author-reported acceptance, and is included as a comparison. The supplied bibliography screenshot lists *Feasibility before Optimality* and *Large Language Model-Empowered Co-Evolutionary Model Merging for Neural Vehicle Routing Solvers*. Their agent decisions and evaluated tasks remain unverified. [Main track timetable](https://aaai.org/conference/aaai/aaai-27/main-technical-track-call/) · [TRAIL-LNS venue note](https://arxiv.org/abs/2612.13129) |
| **2026 journals and preprints** | Journal articles link to their publisher, with arXiv identified separately. New versions can change experiment coverage and method framing. [LACE](https://doi.org/10.1038/s42256-026-01307-8) · [ARES](https://doi.org/10.1016/j.swevo.2026.102487) · [JSSP survey](https://doi.org/10.1016/j.jmsy.2026.10.020) |

## Source audit and changes

The follow-up screened 332 paper pages in the LLM4AAD snapshot and 374 dated entries in the two FM4CO tables. The lists overlap. Paper-level classification uses full texts and official venue records where available. The individual rows identify cases supported by reproduced paper figures and public author responses. The pending section states which source or methodological detail was unavailable. The [11 December review-label audit](LITERATURE-AUDIT.zh-CN.md#2026-12-11-用途标签与候选复核) records the earlier label changes and their evidence. [LLM4AAD snapshot](https://github.com/CIAM-Group/awesome-llm4aad/tree/ef4095ca8893f1bf2d6d32fd34991bd0134ffdb0) · [FM4CO snapshot](https://github.com/ai4co/awesome-fm4co/tree/80e66d65fe3b2b411dbf5cc100a2c1f6cc309994)

See the [Chinese change log and screening notes](LITERATURE-AUDIT.zh-CN.md) for the additions relative to the vehicle-routing edition, work restored from that edition, and remaining candidates. Other search sources include official programs and proceedings, ACL Anthology, public OpenReview records, arXiv, and journal sites.
