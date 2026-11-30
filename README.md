# Bandwidth Minimization Problem on Graphs

*A comparative experimental study of SAT, CP, MIP, and heuristic approaches.*

This repository contains the implementation, benchmark curation pipeline, verification suite, and empirical evaluation for Assignment 2 of *Modern Issues in Computer Science* (University of Engineering and Technology, Vietnam National University, Hanoi, Academic Year 2026–2027). The project investigates the classical one-dimensional **Graph Bandwidth Minimization Problem (BMP)** across the 113 Harwell–Boeing benchmark entries published in Tables 6–8 of Torres-Jimenez et al. (2015), evaluating 10 solving methods across four computational paradigms—Boolean Satisfiability (SAT), Constraint Programming (CP), Mixed Integer Programming (MIP), and graph heuristics/metaheuristics—together with two propositional BMP encodings and six At-Most-One (AMO) cardinality encodings.

| Project Scope | Verified Value |
|---|---|
| Benchmark entries (Harwell–Boeing, Tables 6–8) | 113 entries (111 unique graph topologies) |
| Data provenance split | 54 `READY`, 58 `NEEDS_VERIFICATION`, 1 `INVALID_DATA` |
| Evaluated solving methods | 10 methods across 4 paradigms (SAT, CP, MIP, Heuristic/Metaheuristic) |
| Propositional SAT formulations | 2 main encodings (`pairwise`, `order`) $\times$ 6 AMO encodings |
| SAT search strategies | Repeated (`linear`, `binary`, `adaptive`) and Incremental (`linear`) |
| Reference literature baseline | Torres-Jimenez et al., *Information Sciences* 303 (2015), 33–49 |

---

## 1. Problem Formulation

Let $G = (V, E)$ be a finite, undirected, unweighted simple graph with $n = |V|$ vertices and $m = |E|$ edges. A **labeling** (linear arrangement) of $G$ is a bijection

$$\pi : V \to \{1, 2, \dots, n\}.$$

The **bandwidth** of $G$ under labeling $\pi$ is the maximum label difference across all edges:

$$B_\pi(G) = \begin{cases} 0 & \text{if } E = \emptyset \text{ or } n \le 1, \\ \displaystyle\max_{\{u, v\} \in E} |\pi(u) - \pi(v)| & \text{otherwise.} \end{cases}$$

The **Bandwidth Minimization Problem (BMP)** seeks a labeling that minimizes this maximum edge stretch:

$$B^*(G) = \min_{\pi \in \Pi(V)} B_\pi(G),$$

where $\Pi(V)$ denotes the set of all $n!$ bijections from $V$ to $\{1, \dots, n\}$. The associated decision problem, denoted $\text{SAT}(G, k)$, asks whether there exists $\pi \in \Pi(V)$ such that

$$\forall \{u, v\} \in E, \qquad |\pi(u) - \pi(v)| \le k.$$

The decision version of BMP is **NP-complete** even on restricted graph classes such as trees of maximum degree 3 (Papadimitriou, 1976; Garey & Johnson, 1979), and the optimization version is **NP-hard**. Minimizing graph bandwidth has direct applications in **sparse matrix reordering** (reducing fill-in and memory footprint during Gaussian elimination and Cholesky factorization), **graph layout and VLSI circuit placement** (minimizing maximum wire length), and **data locality optimization** in high-performance computing.

---

## 2. Research Objectives

The experimental study addresses eight concrete research questions grounded in controlled ablations and extended benchmark campaigns:

1. **Main SAT Encodings:** Compare Pairwise Position Encoding against Order Encoding in terms of CNF variable/clause growth, memory footprint, and solvability.
2. **Cardinality Encodings:** Evaluate six At-Most-One (AMO) encodings (`pairwise`, `sequential`, `binary`, `commander`, `product`, `ladder`) under a unified variable-allocation interface.
3. **SAT Solving Strategies:** Compare Repeated SAT (fresh solver state per threshold) against Incremental SAT (persistent solver instance with assumption/monotonic tightening).
4. **Threshold Search Policies:** Evaluate Linear, Binary, and Adaptive threshold search strategies for locating feasible witnesses and proving optimality.
5. **SAT Backends:** Compare three CDCL SAT solvers—CaDiCaL, Glucose4, and MiniSat22—through a common PySAT backend interface.
6. **Cross-Paradigm Evaluation:** Compare SAT, CP (OR-Tools CP-SAT, IBM CP Optimizer), MIP (Gurobi, IBM CPLEX), and heuristics/metaheuristics (RCM, SA, DRSA) on coverage, solution quality, and proof capability.
7. **Literature Comparison:** Compare obtained bandwidths on verified Harwell–Boeing instances against the published baselines in Torres-Jimenez et al. (2015).
8. **Resource and Proof Boundaries:** Characterize practical limits imposed by formula size, RAM guards, wall-clock budgets, commercial licenses, and UNSAT proof hardness.

Because the full Cartesian product of encodings, AMO variants, backends, search strategies, and 113 graphs is intractable under fixed resource limits, controlled comparisons were conducted on matched subsets while extended campaigns targeted maximum verified coverage per solver family.

---

## 3. Implemented Methods

The repository integrates **10 solving methods** spanning four optimization families. Throughout this project, we distinguish between **external solver engines** (CaDiCaL, Glucose4, MiniSat22, OR-Tools CP-SAT, IBM CP Optimizer, Gurobi, IBM CPLEX), **heuristic/metaheuristic algorithms** (RCM, SA, DRSA), **propositional encodings** (Pairwise, Order, and six AMO encodings), and **search strategies** (Repeated/Incremental, Linear/Binary/Adaptive). All underlying mathematical models and algorithms are established methods from the literature, implemented or wrapped by the team for unified evaluation rather than proposed as novel algorithms.

| Family | Solver / Algorithm | Implementation Module | Principle and Role in Study |
|---|---|---|---|
| SAT | **CaDiCaL** | [`src/bmp/solvers/sat/backends/cadical.py`](src/bmp/solvers/sat/backends/cadical.py) | Modern CDCL SAT solver via PySAT (`cadical195`); primary SAT backend for L6–L10 encoding and search campaigns. |
| SAT | **Glucose4** | [`src/bmp/solvers/sat/backends/glucose.py`](src/bmp/solvers/sat/backends/glucose.py) | LBD-based CDCL SAT solver via PySAT (`Glucose4`); evaluated in controlled studies and full Tables 6–8 SAT/MIP campaigns. |
| SAT | **MiniSat22** | [`src/bmp/solvers/sat/backends/minisat.py`](src/bmp/solvers/sat/backends/minisat.py) | Classic lightweight CDCL SAT solver via PySAT (`Minisat22`); evaluated across 113 instances and Product/Ladder ablations. |
| CP | **OR-Tools CP-SAT** | [`src/bmp/solvers/exact/cpsat.py`](src/bmp/solvers/exact/cpsat.py) | Lazy Clause Generation CP solver; models integer positions with `AddAllDifferent` ($n \le 75$) or unit-interval `AddNoOverlap` ($n > 75$). |
| CP | **IBM CP Optimizer** | [`src/bmp/solvers/exact/cp_optimizer.py`](src/bmp/solvers/exact/cp_optimizer.py) | Constraint programming solver via `docplex.cp`; evaluated under legacy full-binary, Community Edition, and licensed 2 s/instance campaigns. |
| MIP | **Gurobi** | [`src/bmp/solvers/exact/gurobi.py`](src/bmp/solvers/exact/gurobi.py) | Commercial branch-and-cut solver (`gurobipy`) running a binary assignment MIP ($x_{v,p} \in \{0,1\}$, $n^2+1$ variables) with optional symmetry breaking. |
| MIP | **IBM CPLEX** | [`src/bmp/solvers/exact/cplex.py`](src/bmp/solvers/exact/cplex.py) | Commercial branch-and-cut solver (`cplex`) running the same assignment MIP formulation, with Community Edition `Error 1016` and licensed retry audits. |
| Heuristic | **Reverse Cuthill–McKee (RCM)** | [`src/bmp/heuristics/rcm.py`](src/bmp/heuristics/rcm.py) | Deterministic BFS-based sparse-matrix ordering; fast polynomial-time baseline and warm-start upper-bound generator. |
| Metaheuristic | **Simulated Annealing (SA)** | [`src/bmp/heuristics/sa.py`](src/bmp/heuristics/sa.py) | Seeded single-operator (vertex swap) Metropolis local search with incremental bandwidth updates, initialized from RCM. |
| Metaheuristic | **Dual Representation Simulated Annealing (DRSA)** | [`src/bmp/heuristics/drsa.py`](src/bmp/heuristics/drsa.py) | Implementation of Torres-Jimenez et al. (2015) using dual $(p,q)$ arrays, REX/NEX/ROT neighborhoods, continued-fraction evaluation $f = b + \delta$, and Markov cooling; tested in both paper-faithful (`DRSA-P`) and RCM-warm-started (`DRSA-M`) modes. |

---

## 4. SAT Framework

The SAT pipeline converts a BMP decision query $\text{SAT}(G, k)$ into DIMACS-compatible CNF, invokes a PySAT backend inside a resource-bounded worker, decodes satisfying assignments into permutations, and independently verifies validity:

```mermaid
flowchart LR
    G[Input Graph G] --> P[Preflight & Bounds<br/>estimator.py, search.py]
    P --> E[Main + AMO Encoding<br/>pairwise.py / order.py]
    E --> C[CNF Formula<br/>CNFFormula]
    C --> S[CDCL Backend<br/>CaDiCaL / Glucose4 / MiniSat22]
    S -->|SAT| D[Model Decoding<br/>Bijection pi]
    S -->|UNSAT / TIMEOUT| O[Proof or Incumbent<br/>Repeated / Incremental]
    D --> V[Independent Validator<br/>validation.py]
    V --> O
```

### Core Components

- **Main Encodings:**
  - **Pairwise Position Encoding** ([`src/bmp/encodings/pairwise.py`](src/bmp/encodings/pairwise.py)): Boolean variables $x_{v,p}$ indicate $\pi(v) = p$, enforcing At-Least-One and At-Most-One per vertex, At-Most-One per position, and pairwise edge-conflict clauses $\neg x_{u,p} \lor \neg x_{v,q}$ for $|p - q| > k$.
  - **Order Encoding** ([`src/bmp/encodings/order.py`](src/bmp/encodings/order.py)): Unary threshold variables $y_{v,t}$ represent $\pi(v) \ge t$ for $t \in \{2, \dots, n\}$, enforcing monotonicity ($y_{v,t+1} \implies y_{v,t}$), channeling to exact position variables $x_{v,p}$ for injectivity, and linear $O(n)$ edge-bandwidth clauses $\neg y_{u,t+k} \lor y_{v,t}$ and $\neg y_{v,t+k} \lor y_{u,t}$.
- **AMO Cardinality Encodings** ([`src/bmp/encodings/cardinality/`](src/bmp/encodings/cardinality/)): All six encoders are implemented directly in Python (without calling `pysat.card.CardEnc`) behind a shared `AMOEncoder` registry:
  - `pairwise` ([`pairwise_amo.py`](src/bmp/encodings/cardinality/pairwise_amo.py)): $\binom{m}{2}$ binary clauses, 0 auxiliary variables.
  - `sequential` ([`sequential.py`](src/bmp/encodings/cardinality/sequential.py)): Sinz (2005) sequential counter ($3m - 4$ clauses, $m - 1$ auxiliaries for $m \ge 3$; specialized to 1 clause, 0 auxiliaries at $m = 2$).
  - `binary` ([`binary.py`](src/bmp/encodings/cardinality/binary.py)): Bitwise encoding with $\lceil \log_2 m \rceil$ auxiliary variables.
  - `commander` ([`commander.py`](src/bmp/encodings/cardinality/commander.py)): Recursive commander encoding with groups of size at most 3.
  - `product` ([`product.py`](src/bmp/encodings/cardinality/product.py)): 2-Product encoding on a $\lceil \sqrt{m} \rceil \times \lceil m / r \rceil$ grid.
  - `ladder` ([`ladder.py`](src/bmp/encodings/cardinality/ladder.py)): Implication-chain ladder encoding. As documented in [`ladder.py`](src/bmp/encodings/cardinality/ladder.py), for every $m \ge 3$ it generates the exact same $m - 1$ auxiliary variables and $3m - 4$ clauses as `sequential` (differing only at $m = 2$).
- **SAT Backends:** `CadicalBackend`, `GlucoseBackend`, and `MiniSatBackend`, all adhering to [`src/bmp/solvers/sat/backends/base.py`](src/bmp/solvers/sat/backends/base.py).
- **Solving Strategies & Threshold Search:**
  - `RepeatedSATSolver` ([`src/bmp/solvers/sat/repeated.py`](src/bmp/solvers/sat/repeated.py)): Builds a fresh solver instance per candidate threshold $k$; supports `linear`, `binary`, and `adaptive` threshold search modes.
  - `IncrementalSATSolver` ([`src/bmp/solvers/sat/incremental.py`](src/bmp/solvers/sat/incremental.py)): Maintains a single persistent backend instance across descending linear thresholds, asserting $k$-independent structural clauses once and adding monotonic tightening clauses as $k$ decreases.

### Implemented Engineering & Encoding Optimizations

All techniques below are implemented in `src/bmp/` and verified by unit/regression tests:

- **Reversal Symmetry Breaking** (`symmetry_breaking=True` in [`search.py`](src/bmp/solvers/sat/search.py), [`pairwise.py`](src/bmp/encodings/pairwise.py), [`order.py`](src/bmp/encodings/order.py)): Exploits $\pi'(v) = n + 1 - \pi(v)$ by constraining a deterministically chosen anchor vertex $a = \arg\max_v (\deg(v), \sum_{u \in N(v)} \deg(u), -v)$ to $\pi(a) \le \lceil n / 2 \rceil$.
- **Warm-Start & Initial Upper Bounds** ([`search.py`](src/bmp/solvers/sat/search.py)): Injects validated heuristic incumbents (RCM, Identity, SA, or DRSA) as starting upper bounds alongside analytical lower bounds ($\lceil \Delta(G) / 2 \rceil$ and bitmask-BFS component diameter bounds $\max_C \lceil (|C| - 1) / \operatorname{diam}(C) \rceil$).
- **Connected-Component Decomposition** (`decompose_components` in [`repeated.py`](src/bmp/solvers/sat/repeated.py), [`incremental.py`](src/bmp/solvers/sat/incremental.py)): Solves nontrivial connected components independently and combines their optimal/incumbent labelings since $B^*(G) = \max_C B^*(C)$, placing isolated vertices at trailing labels.
- **Pigeonhole Occupancy** (`occupancy_mode="pigeonhole"` in [`pairwise.py`](src/bmp/encodings/pairwise.py)): Enforces vertex ALO + position AMO only, relying on the pigeonhole principle to force bijectivity and eliminating $n$ per-vertex AMO blocks.
- **Support and Support-Single Bandwidth Clauses** (`bandwidth_mode="support" | "support_single"` in [`pairwise.py`](src/bmp/encodings/pairwise.py)): Replaces quadratic conflict clauses with support clauses $x_{u,p} \implies \bigvee_{|q-p|\le k} x_{v,q}$ (either bidirectional or single-sided per edge).
- **One-Sided Channeling** (`channel_mode="one_sided"` in [`order.py`](src/bmp/encodings/order.py)): Replaces biconditional channeling with $(y_{v,p} \land \neg y_{v,p+1}) \implies x_{v,p}$, reducing channeling clauses by roughly $3\times$ while preserving exactness under monotone All-Different AMO.
- **Compact Boundary** (`compact_boundary=True` in [`order.py`](src/bmp/encodings/order.py)): Eliminates boundary channeling variables $x_{v,1}$ and $x_{v,n}$ by reusing $\neg y_{v,2}$ and $y_{v,n}$ directly in position-1 and position-$n$ AMO constraints, saving $2n$ variables.
- **Resource Preflight & Subprocess Isolation** ([`estimator.py`](src/bmp/encodings/estimator.py), [`worker.py`](src/bmp/solvers/sat/worker.py)): Analytically computes CNF variable/clause counts prior to construction against `ResourceLimits` and enforces hard wall-clock/memory limits via isolated worker subprocesses.
- **Independent Solution Validation** ([`core/validation.py`](src/bmp/core/validation.py)): Independently verifies bijectivity onto $\{1, \dots, n\}$ and recomputes exact edge bandwidth for every reported permutation.

---

## 5. Dataset and Data Provenance

The benchmark corpus comprises the **113 Harwell–Boeing sparse matrix instances** referenced in Tables 6, 7, and 8 of Torres-Jimenez et al. (2015), acquired in Matrix Market format (`.mtx.gz`) from the NIST Matrix Market archive:

- **Table 6:** 31 instances
- **Table 7:** 41 instances
- **Table 8:** 41 instances
- **Total benchmark entries:** 113 entries
- **Unique graph structures:** **111** unique topologies according to SHA-256 topology fingerprints (`saylr3` and `sherman1` share an identical undirected graph topology, and `mbeacxc` and `mbeaflw` share an identical undirected graph topology).

Each raw matrix was audited for dimensions, symmetry headers, explicit zero entries, and SHA-256 integrity, yielding three provenance classes:

| Data Provenance Status | Instances | Meaning |
|---|---:|---|
| `READY` | 54 | Declared symmetric Matrix Market files whose dimensions and `nonzero_union` undirected graph conversion pass all provenance checks (53 unique topologies because `saylr3 == sherman1`). |
| `NEEDS_VERIFICATION` | 58 | Unsymmetric (`real general`) or explicit-zero matrices whose exact undirected conversion rule in the original 2015 paper is not explicitly documented. |
| `INVALID_DATA` | 1 | `mbeause`, due to an unresolved vertex-count discrepancy between raw matrix dimensions ($496$) and Table 8 ($492$). |

### Key Provenance Clarifications

- **`READY` vs. Solver Eligibility:** `READY` is strictly a *dataset verification* label, not a solver status. A `READY` instance may still exceed SAT CNF or commercial MIP license caps (`RESOURCE_LIMIT` / `UNAVAILABLE`). Conversely, `NEEDS_VERIFICATION` does not mean an instance is unsolvable; solvers execute normally on those graphs under our declared conversion rule, while cross-paper comparisons are restricted to `READY` instances.
- **`nonzero_union` vs. `stored_union`:** The project's official conversion policy (`nonzero_union`, defined in [`src/bmp/io/readers.py`](src/bmp/io/readers.py)) ignores diagonal entries and explicit `0.0` off-diagonal entries, forming undirected edge $\{u, v\}$ whenever $A_{u,v} \neq 0$ or $A_{v,u} \neq 0$. By contrast, `stored_union` retains all stored off-diagonal coordinate entries including explicit zeros.
- **The `steam3` Conversion Discrepancy:** The raw NIST file `steam3.mtx.gz` ($80 \times 80$, `real general`) contains 234 nonzero off-diagonal entries and **614 explicit off-diagonal zeros** (`structural_symmetry_nonzero = 0.6667`, `structural_symmetry_stored = 1.0000`). Under `nonzero_union` ($m = 156$), exact solvers (CaDiCaL, Glucose4, Gurobi, CP-SAT) certify $B^*(G_{\text{nonzero\_union}}) = 5$, which lies below the paper's published lower bound and best value ($LB = 7, \text{Best} = 7$). Under `stored_union` ($m = 424$), exact solving certifies $B^*(G_{\text{stored\_union}}) = 7$, matching both published $LB = 7$ and $\text{Best} = 7$. Consequently, **`steam3 = 5` is not claimed as a new record beating Torres-Jimenez et al. (2015)**; it reflects the difference between `nonzero_union` and `stored_union` graph construction (see [`results/member3_m3_5/steam3_case_study.md`](results/member3_m3_5/steam3_case_study.md)).
- **The `mbeause` Vertex-Count Discrepancy:** The raw NIST file `mbeause.mtx.gz` is $496 \times 496$ ($m = 36{,}209$ undirected edges) with four isolated vertices (`493, 494, 495, 496`). Table 5 of Torres-Jimenez et al. (2015) lists `Total = 496` and `Largest component = 492`, whereas Table 8 lists `n = 492`. Although adding isolated vertices does not alter $B^*(G)$, `mbeause` is kept as `INVALID_DATA` for official provenance auditing without mutating the raw matrix (see [`results/member3_m3_5/mbeause_case_study.md`](results/member3_m3_5/mbeause_case_study.md)).

**Provenance & Audit Files:**
- Benchmark catalog & transcribed paper tables: [`src/bmp/core/benchmark_catalog.py`](src/bmp/core/benchmark_catalog.py), [`src/bmp/core/official_paper_results.csv`](src/bmp/core/official_paper_results.csv)
- Checksums & provenance registry: [`data/benchmark_provenance.json`](data/benchmark_provenance.json), [`data/harwell_boeing/manifest.json`](data/harwell_boeing/manifest.json), [`data/hb_table6_7_8/manifest.csv`](data/hb_table6_7_8/manifest.csv)
- Dataset audit reports: [`docs/leader_l8_audit.md`](docs/leader_l8_audit.md), [`docs/member3-m3_5-dataset-report.md`](docs/member3-m3_5-dataset-report.md)

---

## 6. Experimental Methodology

All experimental campaigns follow a standardized five-stage pipeline:

$$\text{Dataset (Provenance Audit)} \longrightarrow \text{Modeling (CNF / CP / MIP / Heuristic)} \longrightarrow \text{Solving (Isolated Execution)} \longrightarrow \text{Validation (Independent Verifier)} \longrightarrow \text{Benchmark Aggregation}$$

### Evaluation Criteria and Evidence Taxonomy

Every solver run is evaluated along five dimensions: **feasible solution coverage**, **bandwidth quality**, **optimality evidence**, **wall-clock runtime**, and **peak memory consumption**. To prevent misattribution, the benchmark logs strictly separate:

- **Controlled ablation studies** (matched graph subset, identical backend, identical timeout, single manipulated factor — e.g., M2.3 Studies A–G, M3.6 Stages A–D, L9/L10 matched pilots) from **extended experimental campaigns** (maximizing verified coverage across all 113 instances).
- **Initial incumbents** (passed in from RCM or Identity before solver search) from **direct solver witnesses** (valid permutations produced or strictly improved by the solver itself) and **optimality proofs** (UNSAT at $k - 1$, dual bound closure $LB = UB$, or certified analytical bound equality).
- **Termination statuses:** `OPTIMAL`, `FEASIBLE`, `TIMEOUT` (with or without a valid incumbent), `RESOURCE_LIMIT` (blocked pre-construction by analytical CNF/MIP estimators), `UNAVAILABLE` / `BLOCKED_LICENSE` (blocked by commercial edition limits), and `NOT_RUN` (excluded due to invalid/skipped input).

### Campaign-Specific Resource and License Boundaries

Resource limits are defined per campaign rather than as a single global preset:

- **SAT Campaigns (L8/L9/L10, M2.3, M3.2, M3.6, M3.9):** Extended SAT runs commonly apply analytical preflight guards of **500,000 variables** and **2,500,000 clauses**, with a **4,096 MiB memory guard** in Leader L9/L10 subprocess workers (`results/leader_l10_cadical_optimization/metadata.json`) and per-run wall-clock budgets commonly ranging from **30 to 120 seconds** in extended SAT/MIP campaigns (while rapid controlled ablations in M3.6 and M3.9 use 3–25 s budgets).
- **MIP Campaigns (Gurobi & CPLEX):** Community/evaluation licenses cap Gurobi at $\le 2{,}000$ variables/constraints and CPLEX CE at $\le 1{,}000$ variables/constraints (`Error 1016`) in M2.2/M2.3. Subsequent full-license retry campaigns (`results/member2_gurobi_retry/`, `results/member2_cplex_retry_1016/`) removed license caps under a 60 s wall-clock budget per configuration.
- **IBM CP Optimizer Campaigns (Three Distinct Regimes):**
  1. *Legacy full-binary campaign* ([`results/member3-harwell-boeing.csv`](results/member3-harwell-boeing.csv)): **72/72** Tables 6–7 instances produced feasible solutions.
  2. *M3.8 / Complete Community Edition campaign* ([`results/member3_complete/cp_optimizer_results.csv`](results/member3_complete/cp_optimizer_results.csv)): **20/113** feasible solutions; 93/113 blocked by the IBM CP Optimizer CE $2^{1000}$ search-space limit (`BLOCKED_LICENSE`).
  3. *Licensed campaign* ([`results/member2_ibm_cp_table6_7_8/runs.csv`](results/member2_ibm_cp_table6_7_8/runs.csv)): Executed with a **2-second time limit per instance**, yielding **112 backend starts**, **109 feasible valid results**, **3 timeouts without solution** (`mbeacxc`, `mbeaflw`, `mcfe`), **1 `NOT_RUN`** (`mbeause`), and **0 optimality proofs**.

---

## 7. Main Experimental Results

### Summary Across All 10 Methods (113 Harwell–Boeing Instances)

Table below consolidates the final campaign outcomes verified directly from each method's authoritative CSV/JSON artifacts. Because campaigns operated under different hardware, initial baselines (Identity vs. RCM), and time limits, runtimes are **not** ranked across campaigns, and solver attempts, direct witnesses, baseline improvements, and optimality proofs are reported in distinct terms.

| Method | Campaign Source | Attempted / Executed | Recorded Outcome | Optimality Evidence |
|---|---|---:|---|---|
| **CaDiCaL** | [`leader_l10_cadical_optimization/per_instance_best.csv`](results/leader_l10_cadical_optimization/per_instance_best.csv) | 71/113 | 37 direct SAT witnesses (L9+L10 cumulative) | 4 SAT-proved optimal (`bcspwr01`, `pores_1`, `steam3`, `nos1`); 1 bound-proved optimal (`nos1`) |
| **Glucose4** | [`member2_hb_table6_7_8/runs.csv`](results/member2_hb_table6_7_8/runs.csv) | 53/113 | 43 improvements over **Identity** | 4 reported optimal (`bcspwr01`, `pores_1`, `steam3`, `nos1`) |
| **MiniSat22** | [`member3_m3_9_minisat_full113/per_instance_best.csv`](results/member3_m3_9_minisat_full113/per_instance_best.csv) | 85/113 | 13 direct SAT witnesses (`incumbent_source=SAT`) | 3 SAT-proved optimal (`nos1`, `pores_1`, `steam3`) |
| **OR-Tools CP-SAT** | [`member3_complete/cpsat_results.csv`](results/member3_complete/cpsat_results.csv) | 113/113 | 113 valid solutions (97 `FEAS` + 16 `OPT`) | 16 optimal |
| **IBM CP Optimizer** | [`member2_ibm_cp_table6_7_8/runs.csv`](results/member2_ibm_cp_table6_7_8/runs.csv) (Licensed, 2 s/inst) | 112/113 | 109 valid feasible solutions (3 timeouts without solution, 1 `NOT_RUN`) | 0 optimal |
| **Gurobi** | [`member2_gurobi_retry/runs_merged.csv`](results/member2_gurobi_retry/runs_merged.csv) | 108/113 | 50 improvements over **Identity** | 5 reported optimal (`bcspwr01`, `bcsstk01`, `pores_1`, `steam3`, `will57`) |
| **IBM CPLEX** | [`member2_cplex_retry_1016/runs_merged.csv`](results/member2_cplex_retry_1016/runs_merged.csv) | 68/113 | 26 improvements over **Identity** | 1 reported optimal (`pores_1`) |
| **RCM** | [`member3_m3_8_full113/rcm_113.csv`](results/member3_m3_8_full113/rcm_113.csv) | 113/113 | 113 valid solutions | — |
| **SA** | [`member3_m3_8_full113/sa_113.csv`](results/member3_m3_8_full113/sa_113.csv) | 113/113 | 113 valid solutions | — |
| **DRSA** | [`member3_m3_8_full113/drsa_113.csv`](results/member3_m3_8_full113/drsa_113.csv) | 113/113 | 113 valid solutions (`DRSA-M` & `DRSA-P`) | — |

**Audit Notes on Specific Counts:**
- **CaDiCaL (`71/113`):** 71 instances are eligible and attempted across the union of L9 (70 attempted) and L10 (59 attempted). Note that `nos1` is counted in both `cumulative_sat_proved_optimal` (4) and `cumulative_bound_proved_optimal` (1) in `per_instance_best.csv`.
- **Glucose4 (`53/113`):** Derived from `member2_hb_table6_7_8/runs.csv` as the 53 instances having at least one row with status `OPTIMAL` (4 instances) or `TIMEOUT` (49 instances), excluding 59 `RESOURCE_LIMIT` and 1 `UNAVAILABLE` (`mbeause`). Because hard-timeout rows may report `incumbent_origin = identity_start` with blank `sat_calls`, recorded `TIMEOUT` status alone is not equated with confirmed backend invocation. The 43 improvements are strictly measured against the **Identity** labeling baseline, not RCM.
- **MiniSat22 (`85/113`):** All 85 executed instances record `actual_minisat_invoked = True` (28 blocked by `RESOURCE_LIMIT`). Of the 3 `SAT_PROVED_OPTIMAL` instances, `nos1` and `pores_1` also produced direct SAT witnesses, whereas on `steam3` RCM supplied the incumbent (`bw = 7`) and MiniSat22 proved UNSAT below it (`13` direct SAT witnesses total).
- **Gurobi (`108/113`):** Reflects the 63 initial solver runs plus 45 retried instances reported in [`results/member2_gurobi_retry/comparison.md`](results/member2_gurobi_retry/comparison.md) (4 additional rows in `runs_merged.csv` reached wall timeout before optimization progress).

### Key Controlled Ablation Findings

- **Pairwise Position vs. Order Encoding (`ash85`, $n = 85, m = 219$):** In M3.6 Study `SAT_B_MainEncoding` ([`results/member3_m3_6/runs.csv`](results/member3_m3_6/runs.csv), Sequential AMO, Incremental CaDiCaL, 10 s timeout), Order Encoding reduced formula size by **$15.6\times$** (`82,746` vs. `1,291,097` clauses; identical `21,505` variables) and cut peak RSS by **$3.7\times$** (`142.19` MB vs. `527.03` MB). On `nos4` ($n = 100$) and `saylr1` ($n = 238$), Pairwise exceeded the 2.5M clause preflight cap (`RESOURCE_LIMIT`), whereas Order remained executable.
- **Pairwise AMO vs. Sequential Counter AMO (`ash85`):** In M3.6 Study `SAT_C_Cardinality_AMO` (Order Encoding, Incremental CaDiCaL), Sequential Counter reduced clause count by **$4.4\times$** (`82,746` vs. `364,861` clauses) and peak RSS by **$2.2\times$** (`142.42` MB vs. `317.19` MB) relative to Pairwise AMO, at the cost of $7,140$ auxiliary variables (`21,505` vs. `14,365`).
- **Product AMO vs. Ladder AMO:** Across 64 matched Order + Incremental runs (32 `product`, 32 `ladder` across MiniSat22 and CaDiCaL in [`results/member3_complete/product_ladder_comparison.csv`](results/member3_complete/product_ladder_comparison.csv)), `product` used **24.1% fewer mean variables** (`4,442.2` vs. `5,856.4`) with nearly identical mean clauses (`26,353.5` vs. `26,792.9`), identical optimality count (`12` OPT each), and comparable wall time (`2.568` s vs. `2.527` s). On `ash85`, `product` achieved `15,980` variables and `148.80` MB peak RSS, while `ladder` produced the exact same `21,505` variables and `82,746` clauses as `sequential`.
- **Repeated vs. Incremental SAT:** On small oracle instances (`cycle_c4` through $n \le 12$), both strategies match brute-force optima while Incremental SAT reuses a single backend instance across thresholds. On Harwell–Boeing instances under fixed budgets (M3.6 `SAT_D_Strategy` 10 s; L9 `strategy_comparison.csv` 24 runs each: 8 repeated vs. 7 incremental SAT witnesses), Incremental SAT reduced solver calls on `bcspwr02` (4 vs. 5 calls) and lowered RSS on `ash85` (`143.0` MB vs. `150.2` MB), though both strategies remain bounded by UNSAT proof hardness at tight thresholds.
- **CaDiCaL Optimization Campaigns (L9 $\to$ L10):** Adding compact Order variants (`one_sided`, `compact_boundary`), adaptive threshold search, and component decomposition expanded validated CaDiCaL SAT witnesses from **23** (L9) to **37** cumulative witnesses (L10) and SAT-proved optima from **3** to **4**.
- **CP-SAT Recovery & Proof Campaign:** Profiling revealed that OR-Tools `v9.15.6755` expanded `AddAllDifferent` into $O(n^2)$ Boolean variables and stalled in presolve on 35/113 instances in M3.8 (`78/113` valid, `4` OPT, `35` timeouts without incumbent). Switching to unit-interval `AddNoOverlap` with `cp_model_presolve=False` for $n > 75$ ([`src/bmp/solvers/exact/cpsat.py`](src/bmp/solvers/exact/cpsat.py)) resolved all 35 stalls, reaching **113/113 valid solutions**, **16 `OPT`**, and **0 timeouts without incumbent** ([`results/member3_complete/cpsat_results.csv`](results/member3_complete/cpsat_results.csv)).

### Representative Experimental Figures

#### Pairwise Position vs. Order Encoding (Controlled Study SAT-B)
![Pairwise vs Order Encoding](results/member3_m3_6/figures/fig06_sat_pairwise_vs_order.svg)

#### Six Cardinality AMO Encodings (Controlled Study SAT-C)
![Six Cardinality AMO Variants](results/member3_m3_6/figures/fig07_sat_six_amo_variants.svg)

#### Product AMO vs. Ladder AMO Variable Scaling (MiniSat22)
![Product vs Ladder AMO CNF Variables](results/member3_m3_9_minisat_full113/figures/fig03_product_vs_ladder.svg)

#### MiniSat22 Full 113-Instance Attribution Breakdown
![MiniSat22 Full 113 Coverage](results/member3_m3_9_minisat_full113/figures/fig01_minisat_coverage_113.svg)

#### Heuristic Gap to Published Best Across 54 READY Instances
![Heuristics Gap Across 54 READY Instances](results/member3_m3_6/figures/fig10_heuristics_54_ready.svg)

---

## 8. Comparison with Published Results

Primary cross-paper comparisons are restricted strictly to the **54 `READY` instances** against the reference values in Torres-Jimenez et al. (2015), *A dual representation simulated annealing algorithm for the bandwidth minimization problem on graphs*, *Information Sciences* 303, 33–49. Values below are verified directly against [`results/member3_complete/cpsat_results.csv`](results/member3_complete/cpsat_results.csv) and [`results/member3_m3_8_full113/published_best_comparison.csv`](results/member3_m3_8_full113/published_best_comparison.csv).

| Method | Matched Published Best (on 54 `READY`) | Higher Bandwidth (on 54 `READY`) | Notes |
|---|---:|---:|---|
| **CP-SAT** | 18/54 | 36/54 | Final adaptive `no_overlap` + multi-pass recovery campaign (4 threads). |
| **RCM** | 5/54 | 49/54 | Deterministic polynomial-time ordering. |
| **SA** | 5/54 | 49/54 | Seeded swap SA initialized from RCM (0.8 s budget in M3.8). |
| **DRSA-M** | 5/54 | 49/54 | RCM-warm-started DRSA (`drsa_modified_variant`, $T_0 = 2.0$, 0.8 s budget). |
| **DRSA-P** | 0/54 | 54/54 | Paper-faithful cooling schedule ($T_0 = 1000$, random start) truncated at 0.8 s (`BOUNDED`). |

**Important Methodological Distinctions:**
- **Published Best vs. Proven Optimal:** The paper's `Best` column represents the best-known upper bound found by metaheuristics (GRASP-PR, SA, VNS, DRSA), not a mathematical optimality certificate unless $LB = \text{Best}$.
- **No Unverified Claims of Beating Literature:** On the 54 canonical `READY` instances, zero methods recorded bandwidth strictly below `published_best`. Cases where a solver produced a bandwidth below `published_best` on `NEEDS_VERIFICATION` matrices (such as `steam3 = 5` under `nonzero_union`) are treated as conversion-policy discrepancies rather than new records unless matrix-to-graph equivalence with the 2015 study is independently confirmed.

---

## 9. Repository Structure

```text
.
├── pyproject.toml                   # Package metadata, core & optional solver extras, CLI entrypoint
├── README.md                        # Project overview and experimental documentation
├── MEMBER3_COMPLETION_REPORT.md     # Member 3 CP-SAT 113/113 recovery & MiniSat22 summary
├── src/bmp/
│   ├── cli.py                       # Unified `bmp` CLI (solve, estimate-cnf, inspect, validate, preflight)
│   ├── core/                        # Graph model, SolutionStatus, validator, bounds, generators, catalog
│   ├── io/readers.py                # Edge-list, adjacency-matrix, and Matrix Market parsers (`nonzero_union`)
│   ├── data/harwell_boeing.py       # Harwell–Boeing loader and conversion diagnostics
│   ├── encodings/
│   │   ├── base.py, estimator.py    # CNFFormula, BMPEncoder interface, analytical CNF size & ResourceLimits
│   │   ├── pairwise.py, order.py    # Pairwise Position and Order SAT encodings with compact/support variants
│   │   └── cardinality/             # 6 AMO encoders: pairwise, sequential, binary, commander, product, ladder
│   ├── solvers/
│   │   ├── brute_force.py           # Exact DFS oracle for small-graph verification
│   │   ├── sat/                     # RepeatedSATSolver, IncrementalSATSolver, search.py, worker.py, 3 backends
│   │   └── exact/                   # CPSATSolver, CPOptimizerSolver, GurobiMIPSolver, CPLEXMIPSolver
│   ├── heuristics/                  # RCMSolver, SimulatedAnnealingSolver, DRSASolver, DualRepresentation
│   └── experiments/                 # Reproducible runners & plotters (leader_l9, member2*, member3_m3_*)
├── configs/                         # TOML configs for quick solve and L9 / M2 / M3 benchmark campaigns
├── scripts/                         # Standalone acquisition, audit, retry, and campaign CLI scripts
├── data/
│   ├── samples/                     # 5 small verification edge-list graphs (P5, K5, K1,4, C4, edgeless_5)
│   ├── benchmark_provenance.json    # SHA-256 checksums and provenance metadata for all 113 HB instances
│   ├── harwell_boeing/              # Harwell–Boeing manifest, metadata, and raw .mtx.gz files
│   ├── benchmarks/raw/              # Canonical raw Matrix Market archive used by L8/L9/M2.3/M3.6+
│   └── hb_table6_7_8/               # Member 2 Tables 6–8 manifest, sources, and converted graphs
├── results/                         # Immutable CSV/JSON logs, summaries, and SVG plots for all campaigns
├── tests/                           # Unit, oracle, encoding-equivalence, solver, and dataset audit tests
└── docs/                            # Phase-by-phase technical audit and experimental reports
```

---

## 10. Installation and Quick Start

### Prerequisites and Installation

Python 3.11 or newer is required (`pyproject.toml`). Core SAT solving (`python-sat`) installs with the base package; CP, MIP, plotting, and dataset utilities are installed via optional extras defined in [`pyproject.toml`](pyproject.toml).

```bash
# 1. Clone the repository
git clone https://github.com/anhson1207/HK1_2627_INT3011E_4_Assignment2.git
cd HK1_2627_INT3011E_4_Assignment2

# 2. Create and activate a virtual environment
python3 -m venv .venv
source .venv/bin/activate

# 3. Install core package (includes python-sat>=1.8)
pip install -e .

# 4. Install open-source optional extras (CP-SAT, plotting, datasets, pytest)
pip install -e ".[cp-sat,plots,datasets,dev]"
```

### Optional Commercial Solvers and Licenses

The base installation runs **CaDiCaL**, **Glucose4**, **MiniSat22**, **RCM**, **SA**, **DRSA**, and **Brute-Force** without external licenses, and `.[cp-sat]` adds open-source **OR-Tools CP-SAT**. Commercial solvers require separate installation and valid academic or commercial licenses:

```bash
pip install -e ".[gurobi]"        # Requires Gurobi Optimizer + valid gurobi.lic
pip install -e ".[cplex]"         # Requires IBM ILOG CPLEX Python API + license
pip install -e ".[cp-optimizer]"  # Requires docplex + local IBM CP Optimizer binary (cpoptimizer)
```

If a commercial package is absent or exceeds Community/Evaluation caps (`Gurobi <= 2,000` vars/constrs, `CPLEX CE <= 1,000` vars/constrs, `CP Optimizer CE <= 2^1000` search space), the framework returns `UNAVAILABLE` / `BLOCKED_LICENSE` cleanly without fabricating results.

### Quick Start CLI Examples

All commands below correspond directly to [`src/bmp/cli.py`](src/bmp/cli.py):

```bash
# Inspect a sample graph
bmp inspect data/samples/star_k1_4.edgelist

# Analytically estimate CNF size without constructing clauses
bmp estimate-cnf data/samples/cycle_c4.edgelist --encoding order --amo sequential

# Solve with Repeated SAT (Pairwise Encoding + CaDiCaL)
bmp solve data/samples/star_k1_4.edgelist --solver cadical --encoding pairwise --strategy repeated --amo pairwise

# Solve with Incremental SAT (Order Encoding + Sequential Counter + Symmetry Breaking)
bmp solve data/samples/cycle_c4.edgelist --solver cadical --encoding order --strategy incremental --amo sequential --symmetry-breaking

# Solve with Glucose4 + Binary AMO or MiniSat22 + Product AMO (Binary Search)
bmp solve data/samples/star_k1_4.edgelist --solver glucose --encoding order --strategy repeated --amo binary --search-mode binary
bmp solve data/samples/star_k1_4.edgelist --solver minisat --encoding order --strategy repeated --amo product --search-mode binary

# Solve with OR-Tools CP-SAT (requires .[cp-sat])
bmp solve data/samples/complete_k5.edgelist --solver cp-sat --timeout 10

# Solve with commercial MIP solvers (requires valid licenses)
bmp solve data/samples/cycle_c4.edgelist --solver gurobi --symmetry-breaking --timeout 10
bmp solve data/samples/cycle_c4.edgelist --solver cplex --symmetry-breaking --timeout 10

# Solve with Heuristics and Metaheuristics (RCM, SA, DRSA)
bmp solve data/samples/star_k1_4.edgelist --solver rcm
bmp solve data/samples/star_k1_4.edgelist --solver sa --seed 17 --timeout 1.0
bmp solve data/samples/star_k1_4.edgelist --solver drsa --drsa-variant modified_warm --seed 17 --timeout 1.0

# Run a TOML configuration or verify Harwell–Boeing dataset readiness
bmp run-config configs/quick.toml
bmp preflight-benchmark --dir data/benchmarks/raw --table all
```

---

## 11. Reproducing Experiments

The table below maps each major experimental campaign to its configuration file, execution command, and output directory. All listed paths exist in this repository.

| Experiment Campaign | Configuration | Execution Command | Result Directory |
|---|---|---|---|
| Synthetic SAT encoding & strategy comparison | Built-in CLI suite | `bmp benchmark-sat --output-json data/leader_sat_benchmark.json --output-csv data/leader_sat_benchmark.csv` | [`data/`](data/) |
| Member 2 sample SAT vs. MIP & 4-AMO check | [`configs/member2.toml`](configs/member2.toml) | `python -m bmp.experiments.member2 configs/member2.toml` | [`results/member2/`](results/member2/) |
| Member 2 Phase M2.3 (54 `READY` & Studies A–G) | [`configs/member2_m2_3_studies.toml`](configs/member2_m2_3_studies.toml) | `python -m bmp.experiments.member2_m2_3 configs/member2_m2_3_studies.toml` | [`results/member2_m2_3/`](results/member2_m2_3/) |
| Member 2 Harwell–Boeing Tables 6–8 (Glucose4/MIP) | [`configs/member2_hb_table6_7_8.toml`](configs/member2_hb_table6_7_8.toml) | `python -m bmp.experiments.member2_hb configs/member2_hb_table6_7_8.toml` | [`results/member2_hb_table6_7_8/`](results/member2_hb_table6_7_8/) |
| Gurobi & CPLEX licensed retries (Tables 6–8) | [`results/member2_gurobi_retry/benchmark.toml`](results/member2_gurobi_retry/benchmark.toml) / [`results/member2_cplex_retry_1016/benchmark.toml`](results/member2_cplex_retry_1016/benchmark.toml) | `python scripts/retry_member2_gurobi.py` / `python scripts/retry_member2_cplex_1016.py` | [`results/member2_gurobi_retry/`](results/member2_gurobi_retry/), [`results/member2_cplex_retry_1016/`](results/member2_cplex_retry_1016/) |
| IBM CP Optimizer licensed 2 s/instance (Tables 6–8) | Script defaults (`2.0 s` limit) | `python scripts/run_member2_ibm_cp_678.py` | [`results/member2_ibm_cp_table6_7_8/`](results/member2_ibm_cp_table6_7_8/) |
| Leader Phase L9 Full 113 CaDiCaL SAT | [`configs/leader_l9_full113.toml`](configs/leader_l9_full113.toml) | `python scripts/run_leader_l9.py --config configs/leader_l9_full113.toml --plots` | [`results/leader_l9_full113/`](results/leader_l9_full113/) |
| Leader Phase L10 Adaptive CaDiCaL Optimization | Script defaults (`500k/2.5M/4096 MiB`) | `python scripts/run_leader_l10.py --max-batch-seconds 2400 --primary-seconds 6.0` | [`results/leader_l10_cadical_optimization/`](results/leader_l10_cadical_optimization/) |
| Member 3 Phase M3.6 Unified 10-Method Benchmark | [`configs/member3_m3_6.toml`](configs/member3_m3_6.toml) | `python scripts/run_member3_m3_6.py --config configs/member3_m3_6.toml --plots` | [`results/member3_m3_6/`](results/member3_m3_6/) |
| Member 3 Phase M3.8 Full 113 Heuristics & Coverage | [`configs/member3_m3_8.toml`](configs/member3_m3_8.toml) | `python scripts/run_member3_m3_8.py --config configs/member3_m3_8.toml --plots` | [`results/member3_m3_8_full113/`](results/member3_m3_8_full113/) |
| Member 3 Complete CP-SAT 113/113 & Product/Ladder | CLI flags | `python scripts/run_member3_complete.py --cpsat-threads 4 --cpsat-pass1-timeout 3.0 --cpsat-pass2-timeout 12.0 --cpsat-proof-timeout 15.0 --sat-timeout 4.0 --sa-timeout 0.2` | [`results/member3_complete/`](results/member3_complete/) |
| Member 3 Phase M3.9 Full 113 MiniSat22 | Script defaults (`resume=True`) | `python scripts/run_member3_m3_9.py` | [`results/member3_m3_9_minisat_full113/`](results/member3_m3_9_minisat_full113/) |

Note that extended wall-clock runtimes, peak RSS, and timeout boundaries depend on solver build versions, CPU architecture, thread count, memory limits, and commercial license tiers.

---

## 12. Results and Artifacts

The curated index below links directly to the primary CSV/JSON result tables and technical audit documents needed to verify all numbers in this README:

| Category | Key Files |
|---|---|
| **Dataset Provenance & Forensics** | [`data/benchmark_provenance.json`](data/benchmark_provenance.json), [`results/member3_m3_5/steam3_case_study.md`](results/member3_m3_5/steam3_case_study.md), [`results/member3_m3_5/mbeause_case_study.md`](results/member3_m3_5/mbeause_case_study.md), [`docs/leader_l8_audit.md`](docs/leader_l8_audit.md), [`docs/member3-m3_5-dataset-report.md`](docs/member3-m3_5-dataset-report.md) |
| **CaDiCaL L9 / L10** | [`results/leader_l10_cadical_optimization/per_instance_best.csv`](results/leader_l10_cadical_optimization/per_instance_best.csv), [`per_table_summary.csv`](results/leader_l10_cadical_optimization/per_table_summary.csv), [`encoding_optimization_comparison.csv`](results/leader_l10_cadical_optimization/encoding_optimization_comparison.csv), [`docs/leader-l9-full113-sat-report.md`](docs/leader-l9-full113-sat-report.md), [`docs/leader-l10-cadical-optimization-report.md`](docs/leader-l10-cadical-optimization-report.md) |
| **Glucose4 & Commercial MIP** | [`results/member2_hb_table6_7_8/runs.csv`](results/member2_hb_table6_7_8/runs.csv), [`results/member2_gurobi_retry/runs_merged.csv`](results/member2_gurobi_retry/runs_merged.csv), [`results/member2_gurobi_retry/comparison.md`](results/member2_gurobi_retry/comparison.md), [`results/member2_cplex_retry_1016/runs_merged.csv`](results/member2_cplex_retry_1016/runs_merged.csv), [`docs/member2-hb-table6-7-8.md`](docs/member2-hb-table6-7-8.md) |
| **Member 2 M2.3 Controlled Studies** | [`results/member2_m2_3/preflight_54.csv`](results/member2_m2_3/preflight_54.csv), [`results/member2_m2_3/runs.csv`](results/member2_m2_3/runs.csv), [`results/member2_m2_3/comparison.md`](results/member2_m2_3/comparison.md), [`docs/member2-m2_3-report.md`](docs/member2-m2_3-report.md) |
| **Member 3 M3.6 Unified Benchmark** | [`results/member3_m3_6/runs.csv`](results/member3_m3_6/runs.csv), [`results/member3_m3_6/paired_comparisons.csv`](results/member3_m3_6/paired_comparisons.csv), [`results/member3_m3_6/per_method_summary.csv`](results/member3_m3_6/per_method_summary.csv), [`docs/member3-m3_6-unified-benchmark-report.md`](docs/member3-m3_6-unified-benchmark-report.md), [`docs/final-integration-readiness.md`](docs/final-integration-readiness.md) |
| **Member 3 M3.9 MiniSat22 (113)** | [`results/member3_m3_9_minisat_full113/per_instance_best.csv`](results/member3_m3_9_minisat_full113/per_instance_best.csv), [`summary.json`](results/member3_m3_9_minisat_full113/summary.json), [`product_ladder_comparison.csv`](results/member3_m3_9_minisat_full113/product_ladder_comparison.csv), [`docs/member3-m3_9-minisat-full113-report.md`](docs/member3-m3_9-minisat-full113-report.md) |
| **CP-SAT Final 113/113 & Heuristics** | [`results/member3_complete/cpsat_results.csv`](results/member3_complete/cpsat_results.csv), [`product_ladder_comparison.csv`](results/member3_complete/product_ladder_comparison.csv), [`results/member3_m3_8_full113/published_best_comparison.csv`](results/member3_m3_8_full113/published_best_comparison.csv), [`MEMBER3_COMPLETION_REPORT.md`](MEMBER3_COMPLETION_REPORT.md) |
| **IBM CP Optimizer Licensed (2 s)** | [`results/member2_ibm_cp_table6_7_8/runs.csv`](results/member2_ibm_cp_table6_7_8/runs.csv) (licensed), [`results/member3_complete/cp_optimizer_results.csv`](results/member3_complete/cp_optimizer_results.csv) (CE), [`results/member3-harwell-boeing.csv`](results/member3-harwell-boeing.csv) (legacy 72) |

---

## 13. Testing and Validation

The test suite under [`tests/`](tests/) verifies correctness across nine layers:

- **Graph construction & I/O:** [`tests/test_graph.py`](tests/test_graph.py), [`tests/test_readers.py`](tests/test_readers.py), [`tests/core/test_core_models.py`](tests/core/test_core_models.py)
- **Permutation validation & bandwidth evaluation:** [`tests/test_validation.py`](tests/test_validation.py)
- **Known optimal instances (brute-force oracle cross-checks):** [`tests/test_known_optima.py`](tests/test_known_optima.py), [`tests/sat/test_audit_exhaustive.py`](tests/sat/test_audit_exhaustive.py), [`tests/sat/test_audit_random_100.py`](tests/sat/test_audit_random_100.py)
- **Encoding equivalence & CNF estimator:** [`tests/sat/test_encoding_equivalence.py`](tests/sat/test_encoding_equivalence.py), [`tests/encodings/test_estimator.py`](tests/encodings/test_estimator.py), [`tests/encodings/test_order_sequential.py`](tests/encodings/test_order_sequential.py)
- **AMO correctness (all six encodings):** [`tests/test_cardinality_amo.py`](tests/test_cardinality_amo.py), [`tests/encodings/test_cardinality.py`](tests/encodings/test_cardinality.py)
- **SAT, CP, MIP, and DRSA solver integration:** [`tests/sat/`](tests/sat/), [`tests/test_glucose_backend.py`](tests/test_glucose_backend.py), [`tests/test_gurobi.py`](tests/test_gurobi.py), [`tests/test_cplex.py`](tests/test_cplex.py), [`tests/test_mip_strengthening.py`](tests/test_mip_strengthening.py), [`tests/test_member3_cp_m3_3.py`](tests/test_member3_cp_m3_3.py), [`tests/test_member3_drsa_m3_4.py`](tests/test_member3_drsa_m3_4.py)
- **Dataset consistency & provenance:** [`tests/core/test_benchmark_catalog.py`](tests/core/test_benchmark_catalog.py), [`tests/test_l8_dataset_audit.py`](tests/test_l8_dataset_audit.py), [`tests/test_member3_forensics_m3_5.py`](tests/test_member3_forensics_m3_5.py)
- **Benchmark result & CLI validation:** [`tests/test_cli.py`](tests/test_cli.py), [`tests/test_member2_hb_tables678.py`](tests/test_member2_hb_tables678.py), [`tests/test_member3_unified_m3_6.py`](tests/test_member3_unified_m3_6.py), [`tests/test_member3_complete_suite.py`](tests/test_member3_complete_suite.py)

Run the test suite from the repository root:

```bash
# Run full test suite (pytest.ini_options in pyproject.toml sets pythonpath = ["src", "."])
pytest -v

# Run core + SAT + encoding tests only (no commercial solver licenses required)
pytest tests/core tests/encodings tests/sat tests/test_graph.py tests/test_validation.py tests/test_cardinality_amo.py
```

Tests covering optional commercial solvers (Gurobi, CPLEX, IBM CP Optimizer) inspect local availability and licenses at runtime; execution results depend on installed optional extras and active licenses in the local environment.

---

## 14. Team Members and Contributions

| Member | Role | Main Responsibilities |
|---|---|---|
| **Nguyen Anh Son** | Team Leader | Core framework (`core/`, `io/`, `cli.py`, `brute_force.py`), Pairwise and Order SAT encodings, Pairwise AMO and Sequential Counter AMO, CaDiCaL backend, Repeated/Incremental/Adaptive SAT strategies, CNF estimator and subprocess worker, encoding optimization (L6–L10), project integration (`integration/final` $\to$ `main`), and report coordination. |
| **Tran Minh Truc** | Member 2 | Binary AMO and Commander AMO encodings, Glucose4 backend, Gurobi and IBM CPLEX MIP models with reversal symmetry strengthening, Member 2 benchmark framework and visualization (M2.1–M2.3, Tables 6–8), comparative SAT/MIP studies, Gurobi/CPLEX retry campaigns, and additional licensed IBM CP Optimizer 2 s/instance experiments. |
| **Bui Xuan Thi** | Member 3 | Product AMO and Ladder AMO encodings, MiniSat22 backend, OR-Tools CP-SAT and IBM CP Optimizer models, RCM, SA, and DRSA implementations, Harwell–Boeing dataset loader and forensic verification (M3.5), unified 10-method benchmarks (M3.6), and MiniSat22 full-113 evaluations (M3.9). |

In addition to primary module ownership, team members collaborated on cross-branch reviews and targeted recovery tasks—such as integrating the adaptive `no_overlap` CP-SAT presolve fix for $n > 75$, bitmask BFS lower-bound acceleration, M3.7 paired-summary scoping fixes, and independent cross-verification of dataset anomalies (`steam3`, `mbeause`).

---

## 15. References and External Dependencies

### Literature References

- **DRSA & Benchmark Baselines:** J. Torres-Jimenez, J. Perez-Pelayo, H. Avila-George, N. Sanchez-Hernandez, C. Gomez-Santillan, and H. Fraire-Huacuja (2015). *A dual representation simulated annealing algorithm for the bandwidth minimization problem on graphs.* Information Sciences, 303, 33–49. DOI: `10.1016/j.ins.2014.12.041`.
- **Harwell–Boeing Sparse Matrix Collection / NIST Matrix Market:** I. S. Duff, R. G. Grimes, and J. G. Lewis (1989). *Sparse matrix test problems.* ACM Transactions on Mathematical Software (TOMS), 15(1), 1–14. Archive: [https://math.nist.gov/MatrixMarket/matrices.html](https://math.nist.gov/MatrixMarket/matrices.html).
- **BMP Complexity, Bounds & Heuristics:**
  - C. H. Papadimitriou (1976). *The NP-completeness of the bandwidth minimization problem.* Computing, 16(3), 263–270.
  - E. Cuthill and J. McKee (1969). *Reducing the bandwidth of sparse symmetric matrices.* Proceedings of the 24th ACM National Conference, 157–172.
  - P. Z. Chinn, J. Chvátalová, A. K. Dewdney, and N. E. Gibbs (1982). *The bandwidth problem for graphs and matrices—a survey.* Journal of Graph Theory, 6(3), 223–254.
  - R. Martí, M. Laguna, F. Glover, and V. Campos (2001). *Reducing the bandwidth of a sparse matrix with tabu search.* European Journal of Operational Research, 135(2), 450–459; E. Piñana, I. Plana, V. Campos, and R. Martí (2004). *GRASP and path relinking for the bandwidth minimization problem.* Journal of Heuristics, 10(6), 615–638.
  - A. Caprara and J.-J. Salazar-González (2005). *Laying out sparse graphs with provably minimum bandwidth.* INFORMS Journal on Computing / Mathematical Programming, 104(2–3), 295–315.
  - S. Kirkpatrick, C. D. Gelatt, and M. P. Vecchi (1983). *Optimization by simulated annealing.* Science, 220(4598), 671–680.
- **SAT & Cardinality Encodings:**
  - N. Tamura, A. Taga, S. Kitagawa, and M. Banbara (2009). *Compiling finite linear CSP into SAT.* Constraints, 14(2), 254–272.
  - S. Prestwich (2009) & A. Biere, M. Heule, H. van Maaren, T. Walsh (2021). *Handbook of Satisfiability.* IOS Press.
  - C. Sinz (2005). *Towards an optimal CNF encoding of boolean cardinality constraints.* CP 2005, LNCS 3709, 827–831.
  - A. M. Frisch, B. Hnich, Z. Kiziltan, I. Miguel, and T. Walsh (2005). *Symmetry breaking and at-most-one constraints.* CP Workshop on Symmetry in CSPs.
  - W. Klieber and G. Kwon (2007/2014). *Efficient CNF encoding for selecting 1 from $N$ objects.*
  - J. Chen (2010). *A new SAT encoding of the at-most-one constraint.* ISAIM 2010.
  - I. P. Gent and P. Nightingale (2004/2013). *A new encoding of AllDifferent into SAT / The ladder encoding of cardinality constraints.*

### External Solvers and Python Libraries

To distinguish provenance cleanly: the **algorithms and formulations** above come from published literature; the **encodings, heuristic engines, wrappers, preflight estimator, validator, and runners** in `src/bmp/` are implemented by the team; and the **solver engines and scientific utilities** below are external dependencies called through their public APIs:

- **PySAT (`python-sat`):** A. Ignatiev, A. Morgado, and J. Marques-Silva (2018), *PySAT: A Python toolkit for prototyping with SAT oracles*, SAT 2018, 428–437 — wrapping **CaDiCaL** (Biere, 2019), **Glucose4** (Audemard & Simon, 2018), and **MiniSat22** (Eén & Sörensson, 2003).
- **Google OR-Tools CP-SAT (`ortools`):** L. Perron and V. Furnon (2024), Google OR-Tools CP-SAT Solver.
- **Gurobi Optimizer (`gurobipy`):** Gurobi Optimization, LLC.
- **IBM ILOG CPLEX (`cplex`) & IBM ILOG CP Optimizer (`docplex`):** IBM Corporation (Laborie et al., *Constraints* 23, 2018, 210–250).
- **Supporting Python libraries** verified in `pyproject.toml` and `src/bmp/`: `cnsplots`, `matplotlib`, `pandas`, `numpy`, `scipy`, `requests`, `pypdf`, and `pytest`.

---

## 16. Conclusion

This project delivers a unified, reproducible benchmark framework implementing **10 solving methods across 4 optimization paradigms** (SAT, CP, MIP, and heuristics/metaheuristics) for the one-dimensional Graph Bandwidth Minimization Problem on the 113-instance Harwell–Boeing benchmark suite:

- **OR-Tools CP-SAT** achieved the strongest exact coverage and proof count across the executed campaigns (`113/113` valid solutions, `16` certified optima, `18/54` matching published best on `READY` instances) once quadratic `AllDifferent` presolve stalls were eliminated via unit-interval `AddNoOverlap` for $n > 75$.
- **Heuristics and metaheuristics (RCM, SA, DRSA)** delivered valid feasible solutions across all `113/113` instances in polynomial or sub-second budgets, supplying essential upper bounds for exact methods, though time-truncated `DRSA-P` requires substantially longer budgets than 0.8 s to match its full cooling schedule.
- **SAT encoding optimizations**—particularly Order Encoding ($15.6\times$ fewer clauses than Pairwise on `ash85`), compact AMO encoders (Sequential Counter, Product, Binary, Commander), one-sided channeling, compact boundary, and adaptive threshold search—substantially reduced CNF memory footprints and expanded CaDiCaL's cumulative witness coverage from 23 to 37 instances, while UNSAT proofs remain the primary bottleneck on larger graphs.
- **No single method dominates on every criterion:** solver choice depends on graph order, density, available proof budget, and commercial licensing constraints.
- **Data provenance and strict evidence classification** (`READY` vs. `NEEDS_VERIFICATION` vs. `INVALID_DATA`, `nonzero_union` vs. `stored_union`, and separating direct witnesses from initial incumbents and optimality proofs) are essential for scientifically valid comparisons in combinatorial optimization benchmarking.
