# Stage 10: Software Model Checking (CEGAR), Real-Time, Hybrid & Stochastic Systems

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## Why This Stage Matters

Up through Stage 09, nearly everything we verified had rigid, discrete boundaries: finite models in TLA+/SPIN, digital circuits in NuSMV/SymbiYosys, or C/Rust code unrolled to a fixed `--unwind N` bound in CBMC/Kani. Yet the real world breaks through those boundaries in **four directions**:

1. **Software with unbounded or infinite loops:** a C driver or server runs a `while` loop whose iteration count depends on external inputs—no fixed `--unwind N` proves total safety.
2. **Continuous physical time ($\mathbb{R}_{\ge 0}$):** in a braking controller or industrial network protocol, responding "eventually" is not enough—it must respond *in less than 5 milliseconds*!
3. **Continuous physical dynamics ($\dot{x} = f(x)$):** drones, aircraft, and thermostats evolve according to continuous differential equations coupled with software jumps.
4. **Randomness and stochastic failures:** when packets drop with probability $0.05$, we want to know whether reliability exceeds $99.9\%$, not merely whether a zero-probability failure path exists in the graph.

**Stage 10 (Weeks 19 and 20)** concludes Phase 3 by showing how *Model Checking* conquers all four domains: **CEGAR with Craig Interpolation** in **CPAchecker**, **Timed Automata and DBMs** in **UPPAAL**, **Hybrid Automata (conservative hybridization)**, and **Markov Chains / Statistical Model Checking (SMC)**—while explicitly honoring the curriculum's documentary gaps regarding **SpaceEx** and **UPPAAL SMC** [1, 4, 9, 12, 13].

---

## Prerequisites and Symbol Guide

This stage builds on BMC/SSA (Stage 09), SMT (Phase 1), and temporal logics (Stage 07). Refer to the new symbols below:

| Symbol / Term | Name | Plain-English Reading | Practical Meaning |
| :--- | :--- | :--- | :--- |
| CEGAR | *Counterexample-Guided Abstraction Refinement* | "Refining abstractions using counterexamples" | Automatic loop: abstract $\to$ check $\to$ SMT validate $\to$ refine [1] |
| ARG | *Abstract Reachability Graph* | "Graph of reachable abstract states" | Abstract state tree/graph constructed by CPAchecker [1, 5] |
| $A \models I$, $I \land B \models \bot$ | Craig interpolant $I$ | "$A$ implies $I$, and $I$ contradicts $B$" | Explains *why* a spurious path is infeasible using only live shared variables [1] |
| $c \in C$, $\dot{c} = 1$ | Continuous real clock | "Clock advancing at the exact rate of time ($1$ s/s)" | Non-negative real-valued variable used in Timed Automata [9, 12] |
| DBM | *Difference Bound Matrix* | "Matrix of difference bounds ($c_i - c_j \le b_{ij}$)" | Compact matrix representing infinitely many instants in UPPAAL [12] |
| $\dot{x} = f(x)$ | Ordinary Differential Equation (ODE) | "Instantaneous rate of change of $x$ over time" | Models continuous physics (velocity, temperature) in Hybrid Automata [4, 9] |
| DTMC / CTMC / MDP | Markov models | "Discrete / Continuous Chain / Decision Process" | Models with probabilities, exponential rates, or concurrent choices [13, 38] |
| $\mathbb{P}_{\ge p}[\varphi]$ | PCTL operator | "The probability that $\varphi$ holds is at least $p$" | Replaces CTL's `A` and `E` with quantitative thresholds [13, 38] |
| SPRT | Wald's Sequential Test | "Sequential probability ratio test" | Decides statistical hypotheses by stopping as soon as $(\alpha, \beta)$ confidence is reached [13] |

---

## Stage Conceptual Flow

```mermaid
flowchart LR
    CEGAR["01 — Unbounded Software: CEGAR, Craig & ARG (CPAchecker)"] -->|"Adds Real Clocks (c_dot = 1)"| TIMED["02 — Real-Time: Timed Automata & DBMs (UPPAAL)"]
    TIMED -->|"Generalizes to Dynamics x_dot = f(x)"| HYB["03 — Hybrid Automata & Conservative Hybridization"]
    TIMED -->|"Adds Stochastic Transitions"| PROB["04 — Markov Chains, PCTL & SMC (Monte Carlo + SPRT)"]
```

---

## Topic Index

| # | Document | Theoretical & Algorithmic Focus | Impact on Model Checking |
| :--- | :--- | :--- | :--- |
| **01** | [CEGAR Loop, Lazy Abstraction & Craig Interpolation (CPAchecker)](./01-cegar-and-craig-interpolation.md) | Why unbounded `while` needs abstraction, full step-by-step CEGAR loop on C, explicit Craig interpolant calculation, local ARG refinement, and `lock_protocol.c` | Proves C programs with no fixed *unwind* by learning invariants automatically [1, 5] |
| **02** | [Timed Automata, Zone Matrices (DBMs) & UPPAAL](./02-timed-automata-and-uppaal.md) | Clocks $\dot{c}=1$, guards, invariants, step-by-step $3\times 3$ **DBM** matrix, complete **Fischer's Protocol**, and TCTL queries in **UPPAAL** | Verifies exact continuous-time deadlines over $\mathbb{R}_{\ge 0}$ decidably [9, 12] |
| **03** | [Hybrid Automata & Conservative Hybridization](./03-hybrid-automata-and-conservatism.md) | Flows $\dot{x}=f(x)$, **Zeno** phenomenon, undecidability, **conservative hybridization**, polyhedra/zonotopes/polynomial sets, and **SpaceEx documentary gap alert** | Supports *sound* cyber-physical verification while honoring gap #1 [4, 9, 11] |
| **04** | [Probabilistic Systems & Statistical Model Checking (SMC)](./04-probabilistic-and-statistical-mc.md) | DTMC, CTMC, MDP, PCTL, step-by-step reachability calculation, Monte Carlo + numerical SPRT, and **UPPAAL SMC documentary gap alert** | Analyzes quantitative reliability while honoring gap #2 via Baier & Katoen [12, 13, 38] |

---

## Weekly Plan (Weeks 19 and 20)

* **Week 19 — Software Model Checking with CEGAR (CPAchecker):**
  * Read module **01** [1, 5].
  * Trace the CEGAR loop by hand on the 10-line C program and verify the 3 properties of the computed Craig interpolant.
  * Install **CPAchecker** (Java 17+), run `--predicateAnalysis` on `lock_protocol.c`, inspect `output/ARG.dot` / `Report.html`, and then inject the bug by commenting out `new_val++`.
* **Week 20 — Real-Time in UPPAAL + Hybrid & Stochastic Study:**
  * Read modules **02**, **03**, and **04** [4, 9, 12, 13, 38].
  * Install **UPPAAL**, model **Fischer's Protocol** with $A=2, B=3$ (safe) and then break it with $A=3, B=2$ or $x \ge B$, inspecting the timed trace in the *Simulator*.
  * Solve by hand the linear reachability equations of the 4-state DTMC (Module 04) and write the final comparative note (exact DBMs vs. conservative hybridization vs. SMC).

---

## Stage Documentary Calibration

| Area | Practical Status in Curriculum | Base References |
| :--- | :--- | :--- |
| **CEGAR on C Software** | Full executable lab in **CPAchecker** | [1, 5] |
| **Real-Time ($\dot{c}=1$)** | Full executable lab in **UPPAAL** | [9, 12] |
| **Hybrid Systems** | Theoretical/comparative study (documentary gap #1: no **SpaceEx** lab scripts) | [4, 9, 11] |
| **Probabilistic / SMC** | Theoretical/quantitative study (documentary gap #2: no **UPPAAL SMC** lab scripts) | [13, 38] |

---

## Deliverable Checklist

Upon completing this stage, verify that you have completed the items below [1, 9, 12, 13]:

- [ ] Traced a full CEGAR loop while manually computing the Craig interpolant $I$, and ran **CPAchecker** on SV-COMP-style C code inspecting the ARG.
- [ ] Modeled and verified Fischer's protocol in **UPPAAL** (`A[] not deadlock`, `A[] not (P1.CS and P2.CS)`), capturing a timed counterexample trace when violating $A < B$.
- [ ] Understand why Zeno behavior and differing rates make hybrid automata undecidable and how hybridization preserves *soundness* (and know the SpaceEx documentary gap).
- [ ] Computed reachability probabilities on a small DTMC, traced an SPRT step, and completed the comparative technical note (honoring the UPPAAL SMC documentary gap).

---

## Navigation

* **Top:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Previous Stage:** [← Stage 09: Symbolic Model Checking (BDDs & BMC)](../stage-09/README.md)
* **Start Reading:** [01 — CEGAR Loop, Lazy Abstraction & Craig Interpolation (CPAchecker)](./01-cegar-and-craig-interpolation.md)
* **Next Phase / Stage:** [Phase 4 — Stage 11: Semantic Approximation Theory & Abstract Domains →](../../phase-4/stage-11/README.md)
