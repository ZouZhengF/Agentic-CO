# LLM Agents for Vehicle Routing: An Overview and Perspectives

## Contents

- [A. Agents as Modelers](#a-agents-as-modelers)
  - [A1. Problem Formulation](#a1-problem-formulation)
  - [A2. Model Reformulation](#a2-model-reformulation)
- [B. Agents as Solvers](#b-agents-as-solvers)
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

![Modeling workflow with separate feedback loops for problem formulation and model reformulation](figures/A-modeling-workflow.png)

A1 checks whether a new model captures the VRP requirements. A2 checks solutions from a revised formulation against the original problem and measures solver performance.

### A1. Problem Formulation

Translate requirements into variables, objectives, constraints, or solver-facing code. Execution errors and constraint-specific checks can guide revisions to the encoding. Updating the model to reflect a changed delivery requirement also belongs here. The description and constraint-encoding stages of [AFL](#b-agents-as-solvers) illustrate modeling within an end-to-end workflow.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **DRoC** · ICLR 2025 | Core | CVRP and rich VRP variants | Execution tracebacks and constraint documentation retrieved from solver resources. | The LLM router decides whether to debug or retrieve constraint examples. A generator revises the solver code. | [Paper](https://proceedings.iclr.cc/paper_files/paper/2025/file/73d6c3e4b214deebbbf8256e26d2cf45-Paper-Conference.pdf) |
| **RLEA** · PPSN 2026 | Core | 48 VRP variants | Execution status, retrieved solver knowledge, and successful revisions stored in memory. | A Soft Q-learning planner selects refinement, retrieval, or memory reuse. The LLM executor decides how to implement the selected revision. | [Proceedings](https://doi.org/10.1007/978-3-032-36217-9_21) · [Full text](https://arxiv.org/html/2609.00859v1) |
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

These papers evaluate instance solving on combinatorial vehicle routing problems, including CVRP and constrained VRP variants. During solving, the LLM uses instance, execution, or search feedback to revise a route, choose a subproblem or search setting, or repair the code used to solve the current instance.

![Instance-solving workflow showing how the LLM, solver, and route checker exchange decisions and feedback](figures/B-instance-solving-workflow.png)

The two paths show actions that can occur within the same solve. The LLM can propose a concrete route change or direct a search tool to produce a candidate. Route checks and search diagnostics inform subsequent decisions.

1. **Start with route correction.** MLLM-V shows the shortest feedback loop. A checker identifies customer-visit errors and the model edits the sequence.
2. **Walk through a complete iteration with DRAGON.** The decomposer identifies which segments to reopen, the reconstructor proposes a new sequence, and the framework checks it before integration. A-DEC gives a related example earlier in the solve, where the agent chooses a decomposition and OR-Tools constructs the routes.
3. **Show how the agent directs an existing solver with LLM-ALNS.** Explain how search diagnostics lead to parameter changes and how ALNS produces the actual route edits. HeurAgenix illustrates a different split of decision authority, with the LLM shortlisting heuristics and Monte Carlo rollouts deciding which one to execute.
4. **Close with execution repair in AFL.** During solution derivation, agents diagnose a failure and revise code so the framework can solve the current instance. Section C turns to evaluating heuristics for reuse across instances.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **MLLM-V** · IEEE MCII 2025 | Core | CVRP | A route checker flags missing, repeated, or invalid customers. | The LLM revises the customer sequence. A separate procedure repairs capacity violations. | [Paper](https://arxiv.org/html/2403.01757v1) |
| **DRAGON** · AAMAS 2026 | Core | Includes CVRP | The decomposer reads the current routes and instance data. The reconstructor also receives local continuity constraints and feedback on earlier infeasible attempts. | The decomposer chooses which segments to reopen. The reconstructor proposes a specific local route, which the framework checks before integration. | [Proceedings](https://ifaamas.org/Proceedings/aamas2026/pdfs/SBAY6258.pdf) · [Full text](https://arxiv.org/html/2601.06502v2) |
| **A-DEC** · 2026 preprint | Core | Large-scale CVRP | Cluster compactness, demand–capacity balance, and resource utilization. | The LLM selects a partition, a split or rebalance tool and parameters, or stopping. OR-Tools solves the subinstances and refines the merged routes. | [Paper, §§3.2–3.3, §4.2](https://arxiv.org/html/2606.31820v1) |
| **LLM-ALNS** · *Systems*, 2026 | Core | Multi-depot CVRPTW | Every 50 iterations the solver reports progress, acceptance, operator effectiveness, feasibility, and the outcome of the last intervention. | The LLM proposes bounded changes to destroy size, operator weights, or temperature. ALNS chooses customers and insertions, evaluates routes, and returns the next summary. | [Paper, §§4.1–4.4, §5.1](https://www.mdpi.com/2079-8954/14/10/1200) |
| **HeurAgenix** · 2025 preprint | Core | Includes CVRP | Current instance state and descriptions of available heuristics. | The LLM shortlists existing heuristics. Monte Carlo rollouts rank that shortlist and the program executes the best-scoring method. §3.1 contains a separate design loop. | [Paper, §3.2, Appendix F.2](https://arxiv.org/html/2506.15196v2) |
| **AFL** · ICLR 2026 | Core | CVRP and rich VRP variants | During solution derivation, execution and feasibility errors trigger error analysis. The revision agent also receives code review feedback. | LLM agents diagnose the failure and decide how to revise the instance-solving code. The framework re-executes it to obtain a feasible route plan. | [Paper, §3.4 and Table 3](https://arxiv.org/html/2510.16701) · [Proceedings](https://openreview.net/pdf?id=BMOgYw4EhQ) · [Code](https://github.com/ZHANG-NI/AFL) |

## C. Agents as Heuristic Designers

An instance-solving agent can choose which subproblem to tackle in its current instance. A heuristic-design agent can build a reusable rule that makes this choice on future instances. [DRAGON](https://arxiv.org/html/2601.06502v2) and [Revisiting Learning to Delegate](https://arxiv.org/html/2611.31090v1) illustrate the two cases.

![Agent feedback loop and three decision targets in heuristic design](figures/C-heuristic-design-workflow.png)

The upper panel shows how the harness supplies context, dispatches actions, and returns observations to the LLM agent. The lower panel compares decisions about the next candidate or search strategy (C1), which evidence to gather (C2), and which rules to revise for future design (C3). A method can illustrate more than one kind of decision.

Core papers document a feedback-driven design decision by an LLM agent and report results on VRP instances.

### C1. Heuristic Design with Evaluation Feedback

SimpleEvol uses a fixed evaluation cycle and lets the LLM choose which design to try next from the history of attempts. PathWise and RefineEvo make the planning decision explicit through program derivations and adaptive operator selection. ReVEL and RouteRepair show how detailed feedback guides exploration or targeted repair. Revisiting Learning to Delegate and HeurEvo extend the discussion to reusable subproblem-selection rules and hybrid solvers.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **SimpleEvol** · NeurIPS 2026 | Core | Includes CVRP-ACO | Objective scores, runtime, errors, and a periodically compressed history of attempts. | The LLM decides the next heuristic idea and implementation. The framework evaluates each submitted candidate automatically. | [Paper, §4](https://arxiv.org/html/2609.37172v3) |
| **PathWise** · ICML 2026 | Core | Includes CVRP-ACO | Candidate fitness, a graph of program derivations, and feedback from specialized critics. | The policy agent proposes parent programs and a derivation instruction. A separate agent implements it and the evaluator selects the best rollout. | [Paper](https://proceedings.mlr.press/v306/gungordu26a.html) · [Code](https://github.com/oguzhangungordu/PathWise) |
| **RefineEvo** · ICML 2026 | Core | CVRP construction and CVRP-ACO | Population stagnation and diversity, operator validity and success rates, and retrieved positive and negative experiences. | The planner chooses a search mode and which evolutionary operations to apply. The system can revise operation prompts that stop working. | [Paper](https://proceedings.mlr.press/v306/wu26ap.html) · [Code](https://github.com/samwu-learn/RefineEvo) |
| **Revisiting Learning to Delegate** · 2026 preprint | Core | Large-scale CVRP | Earlier hypotheses, validity outcomes, route-cost reductions, and per-instance diagnostics. | The LLM proposes the next design hypothesis and implements a reusable subproblem-selection rule. A fixed screening and validation protocol selects the final candidate. | [Paper, §3, Algorithm 2, Appendix C.1](https://arxiv.org/html/2611.31090v1) · [Code](https://github.com/MaxWangZY/revisiting-learning-to-delegate) |
| **HeurEvo** · 2026 preprint | Core | Uniform and clustered CVRP, TSP, and other optimization tasks | Execution scores, progress within each island, and cross-island evidence about reusable components. | The LLM planner revises a candidate solver's component composition and budget allocation. The coder implements it. A bandit and a stagnation rule schedule the island and the plan review. | [Paper, §§3–4.1](https://arxiv.org/html/2609.36303v1) |
| **ReVEL** · Findings of EMNLP 2026 | Core | TSP and bin packing, with CVRP-ACO at 20, 50, and 100 customers | Relative candidate scores, recurrent failures, and compressed revision history within behavior-based groups. | The LLM uses this history to choose between exploring a different mechanism and refining existing code. The framework determines the number of reflection rounds and checks the new candidates. | [Paper, §§3.2–3.3, Algorithm 1, Appendix D.4 and Table 14](https://aclanthology.org/2026.findings-emnlp.1030.pdf) |
| **RouteRepair** · 2026 preprint | Core | CVRP construction and CVRP-ACO, plus TSP | Per-instance losses, routing traces, and prior repairs identify where a rule fails and where it works. | The diagnostic LLM attributes failures and specifies a bounded repair, then a second LLM revises the reusable rule. Matched parent–child tests measure both recovery and degradation. | [Paper, §§3.4–3.6 and §§4.3.1–4.3.2](https://arxiv.org/pdf/2609.11452v1) |
| **PyVRP+** · AAMAS 2026 | Comparison | Components evolved on TSP and evaluated on CVRP and other VRP variants | Selected parent code, measured performance, and prior critiques. | The LLM diagnoses weaknesses, proposes a design hypothesis, and implements a revised HGS component. The framework supplies the parents and schedules evaluation. | [Paper, §4.2 and §6.5](https://arxiv.org/html/2604.07872v1) |
| **CF-AHD** · 2026 preprint | Comparison | CVRP including CVRPLIB X, job-shop scheduling, and online bin packing | A prescribed counterfactual substitutes a reference choice at one construction step and reports the resulting route-cost change. | The LLM interprets the evidence and revises the scoring rule. The evaluation procedure chooses which counterfactuals to run. | [Paper, §§3.3–3.4 and Algorithm 1](https://arxiv.org/html/2612.11831v1) |
| **DiSH** · 2026 preprint | Comparison | CVRPLIB Set X, TSP, and other CO tasks | Instance-level feasibility and execution outcomes, grouped into representative successes and failures. | The harness sets the revision scope and selects evidence with its sampling rules. The LLM revises the reusable solver within that scope. | [Paper, §§3.1–3.4, Table 1 and Appendix E.1](https://arxiv.org/html/2610.05221v1) |

### C2. Heuristic Design with Agent-Directed Experiments

The agent decides what evidence to gather or when to gather it. AHD Agent and AlgoEvo illustrate decisions to inspect or diagnose. OR-Agent lets the experimenter request more observations, ARES lets the theorist choose which mechanism to test, and EpicCO lets a coding agent run development trials on a complete CVRP solver.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **AHD Agent** · 2026 preprint | Core | CVRP construction and CVRP-ACO | Train-instance characteristics, AST novelty and similarity, feasibility, errors, scores, and evaluation budget. | The agent chooses whether to inspect instances or code, revise the heuristic, or submit it for evaluation. | [Paper](https://arxiv.org/html/2605.08756v2) · [Code](https://github.com/Antoniano1963/AHD-Agent) |
| **AlgoEvo** · 2026 preprint | Core | CVRP construction and CVRP destroy–repair design | Scores, tool results, component attribution, and evidence of interactions between operators. | The agent selects when to inspect, diagnose, edit, or evaluate. A documented CVRP run switches from editing one operator to jointly editing two. | [Paper, §§3–4, Fig. 4, Appendix F.2](https://arxiv.org/html/2609.15820v1) |
| **EpicCO** · 2026 preprint | Core | HGS-CVRP on CVRPLIB X, last-mile routing, and other CO tasks | Source code, island experiment history, a shared board, and results from development-instance trials. | The agent chooses a source-code modification and can build and test it before submission. An independent judge accepts or rejects it through matched tests. | [Paper, §§IV-A–IV-C, Table I](https://arxiv.org/html/2612.02477v1) |
| **OR-Agent** · 2026 preprint | Core | CVRP-ACO, CVRP-POMO, CVRP-LEHD, and other OR tasks | Experiment scores, execution failures, timeouts, and reports from earlier attempts. | The Experiment Agent chooses code or parameter edits and can request callback changes to expose additional observations. The controller allocates trials and traverses the research tree. Table 1 evaluates the full system on CVRP. | [Paper, §§2.3–2.4 and Table 1](https://arxiv.org/html/2602.13769v4) |
| **ARES** · *Swarm and Evolutionary Computation*, 2026 | Core | CVRP-ACO, including an expanded 24-instance set, and other tasks | Best and worst candidate code and scores, existing strategy notes, and validation reports from structural ablations and parameter scans. | The Theorist proposes which heuristic mechanism to isolate and uses the Critic's validation report to guide the next design. The framework schedules the validation stage. | [Paper, §§3.1–3.3, Fig. 1 and Tables 4–5](https://doi.org/10.1016/j.swevo.2026.102487) |
| **TRACE** · 2026 preprint | Comparison | Cloud and 5G resource assignment | Simulation-log excerpts and the results of running generated diagnostic programs. | The Reasoner chooses a hypothesis to investigate and the Coder implements the diagnostic or surrogate. The framework schedules these investigations. | [Paper, §§3.1–3.3, Fig. 3 and Appendix E](https://arxiv.org/html/2610.01887v1) |

### C3. Heuristic Design with Evolving Workflows

The system revises reusable guidance or decision rules for future design. HEMO reruns operator design to evaluate harness revisions on bi-objective CVRP. AutoSECO evaluates skill revisions through fresh solver development on TSP and tests the retained skill on CVRP. Dream-COP, MeLA, and EvoPH give comparisons from TSP and other CO problems for changing executable search policy or reusable prompts.

| Paper | Use in review | Evaluated tasks | Feedback | LLM decision and execution | Sources |
| --- | --- | --- | --- | --- | --- |
| **AutoSECO** · 2026 preprint | Core | Skill evolution on TSP, transfer to CVRP and other CO tasks | Per-instance gaps, solver source code, and the records of how a solver was developed. | The skill evolver decides how to rewrite solver-development instructions. A fresh agent builds a solver under the revised skill, and its score determines retention. | [Paper, §§III-B–III-C, §IV-D](https://arxiv.org/html/2611.30139v1) |
| **HEMO** · 2026 preprint | Core | Bi-objective CVRP and other multi-objective CO tasks | Downstream hypervolume and runtime from a new harness version, plus history and stagnation reports. | Discounted UCB selects the harness module to update. LLM agents design and implement the replacement, such as a rule for experience retrieval or target selection. | [Paper, §§IV-A–IV-C, §V](https://arxiv.org/html/2610.40023v1) |
| **Dream-COP** · 2026 preprint | Comparison | Constructive TSP, knapsack, bin packing, and flow-shop scheduling | Replay of historical search trees estimates the quality of discovered programs and the cost of discovery. | The policy agent proposes executable rules for branching, extending, and stopping. Replay selects a policy for later discovery runs. | [Paper, §§3.2–3.5, §4.4 and Appendix D.6](https://arxiv.org/html/2610.36618v1) |
| **MeLA** · *Expert Systems with Applications*, 2026 | Comparison | TSP, bin packing, and other optimization tasks | Design reasoning, execution errors, and measured fitness across generations. | The LLM distills the evidence into a revised prompt that guides subsequent heuristic generation. | [Paper, Prompt Evolution and Appendix A.2](https://arxiv.org/html/2507.20541v2) · [Journal article](https://doi.org/10.1016/j.eswa.2026.133022) |
| **EvoPH** · Findings of ACL 2026 | Comparison | TSP and bin packing | Execution outcomes and performance indicators from heuristics produced under earlier prompts. | The LLM revises guiding prompts using this evidence. The framework evolves the prompts jointly with executable heuristics for later generations. | [Paper, §3 and Fig. 7](https://aclanthology.org/2026.findings-acl.245.pdf) |

**Also discussed in C2.** AlgoEvo consolidates recurring design patterns into reusable skills after a task ends. Its CVRP-to-CVRP-DR experiment tests transfer of accumulated experience. The CVRP-DR ablation separately removes the skill hub and the experience bank. [AlgoEvo, §§3.2–3.4, Table 4 and Appendix E.3](https://arxiv.org/html/2609.15820v1)

## Benchmarks and Related Reading

- **RoutBench** provides natural-language descriptions, instances, and feasibility checks for complex VRP variants. [Paper](https://arxiv.org/abs/2502.15359)
- **CO-Bench** evaluates candidate algorithm implementations across combinatorial optimization tasks. [Paper](https://arxiv.org/abs/2504.04310) · [Code](https://github.com/sunnweiwei/CO-Bench)
- **Vehicle Routing Problem Meets Large Language Models** motivates the role-based headings. A draws on the modeling role (§III), B brings together route reasoning and solver workflow orchestration (§§IV-B, V-A), and C develops automated heuristic design (§IV-A). [Xiu et al.](https://arxiv.org/html/2607.00604v1)
- **Large Language Models for Combinatorial Optimization** gives the broader systematic review of LLM roles and evaluation in combinatorial optimization. [Da Ros et al.](https://doi.org/10.1145/3801961)
- **CALM and From Search to Signal** provide CVRP-ACO comparisons for training heuristic generators. CALM uses fitness rewards, and From Search to Signal studies rewards based on candidate retention and estimated reuse as a parent. [CALM](https://openreview.net/pdf?id=x6bG2Hoqdf) · [From Search to Signal](https://arxiv.org/html/2609.39383v2)
- **Literature discovery**. [Awesome LLM4AAD](https://github.com/CIAM-Group/awesome-llm4aad) · [Foundation Models for Optimization and Reasoning](https://github.com/OLLab-SYSU/FM4OR)
