# Stage 08: Explicit-State Model Checking (TLA+ & SPIN)

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## Why This Stage Matters

In Stage 07 we learned how to model systems on paper as Transition Systems and verify LTL properties using Büchi Automata. Doing that by hand for a real system with 10,000 or 10,000,000 states, however, is impossible. We need automated tools that build the state graph in RAM and expose bugs in seconds.

That is the mission of **Explicit-State Model Checking**: the checker stores each reached state individually in a hash table and traverses transitions via breadth-first search (**BFS**) or depth-first search (**DFS**) [1, 13, 38]. To prevent concurrent processes from drowning memory in millions of redundant interleavings, these tools apply **Partial-Order Reduction (POR)**, **symmetry reduction**, and *bitstate hashing* [1, 13, 38].

**Stage 08 (Weeks 15 and 16)** puts into your hands the two most influential explicit-state tools in software and protocol engineering: **TLA+ / TLC**, the mathematical language created by Leslie Lamport that uncovered critical 35-step bugs in **AWS** DynamoDB and S3 [5], and **SPIN / Promela**, the classic Bell Labs checker that compiles concurrent models into optimized C code and debugs failures step by step with `spin -t -p` [1, 38].

---

## Prerequisites and Symbol Guide

This stage assumes only the Transition Systems ($TS$), *safety*/*liveness*, fairness (WF/SF), and LTL concepts from Stage 07. Refer to the new symbols below:

| Symbol / Term | Name | Plain-English Reading | Practical Meaning |
| :--- | :--- | :--- | :--- |
| $\text{ample}(s)$ | *Ample set* | "Sufficient subset of actions at $s$" | Actions chosen by POR instead of expanding all of $\text{enabled}(s)$ [38] |
| $\text{LTL}_{\setminus \bigcirc}$ | LTL without *Next* | "LTL without counting individual steps" | Stuttering-invariant fragment preserved by POR [38] |
| $x$ and $x'$ | Unprimed and *primed* variable | "$x$ now and $x'$ in the next state" | TLA+ notation relating before and after inside an action [5] |
| `[Next]_vars` | Action or stuttering | "Either `Next` occurs, or `vars` stays unchanged" | Allows *stuttering* steps (`vars' = vars`) in TLA+ [5] |
| `UNCHANGED <<v1, v2>>` | Unchanged variables | "`v1' = v1` and `v2' = v2`" | Prevents unmentioned variables from changing arbitrarily in TLA+ [5] |
| `WF_vars(A)` / `SF_vars(A)` | Fairness in TLA+ | "Weak / Strong Fairness on action `A`" | Ensures action `A` progresses according to Stage 07 WF/SF [5, 38] |
| `proctype` / `chan` | Promela process and channel | "Process template / FIFO queue" | SPIN primitives for modeling threads and message passing [1] |
| `never claim` | Error claim | "Büchi automaton for $\neg\varphi$ in SPIN" | Promela code automatically generated from `ltl` [1, 38] |

---

## Stage Conceptual Flow

```mermaid
flowchart LR
    ALG["01 — Explicit Search (BFS / DFS) & POR (Ample Sets, Symmetry)"] -->|"Underpins Explicit Engines"| TLA["02 — TLA+ & TLC Checker (Init ∧ □[Next]_vars ∧ Fairness)"]
    TLA -->|"Real Cloud Case"| AWS["03 — AWS Case Study (S3, DynamoDB, EBS, Locks)"]
    ALG -->|"NDFS Engine + Never Claims"| SPIN["04 — SPIN, Promela & Debugging (spin -a, ./pan, spin -t -p)"]
```

---

## Topic Index

| # | Document | Theoretical & Algorithmic Focus | Impact on Model Checking |
| :--- | :--- | :--- | :--- |
| **01** | [Explicit Search & Partial-Order Reduction (POR)](./01-explicit-search-and-partial-order-reduction.md) | BFS vs. DFS, *on-the-fly* search, POR avoiding $2^n$ interleavings step by step, Peled's C0–C3 rules, symmetry, and *Bitstate Hashing* | Prevents independent actions from exponentially multiplying the state space [1, 13, 38] |
| **02** | [Temporal Logic of Actions in TLA+ & TLC Model Checker](./02-tla-plus-and-tlc.md) | $x/x'$ variables, `UNCHANGED`, `EXCEPT`, `TwoPhase.tla` annotated line by line, real TLC counterexample output, `WF`/`SF`, and refinement | Enables designing and debugging distributed algorithms before writing code [5] |
| **03** | [Industrial Case Study: Distributed Systems at AWS](./03-aws-distributed-systems-case-study.md) | Concrete lessons from Newcombe et al. (2015): DynamoDB (35-step bug), S3, EBS, *locks*, *Small Scope Hypothesis*, and the code-to-model gap | Demonstrates the practical ROI of formal modeling in cloud engineering [5] |
| **04** | [SPIN, Promela & Counterexample Debugging](./04-spin-promela-and-debugging.md) | `proctype`, `[0]` and `[N]` channels, `atomic`/`d_step`, full model with injected bug, `spin -a`, `pan` compilation, and reading `spin -t -p` | Complete workflow for hunting *race conditions*, *deadlocks*, and LTL violations [1, 38] |

---

## Weekly Plan (Weeks 15 and 16)

* **Week 15 — Explicit Search, POR, and TLA+ / TLC:**
  * Read modules **01**, **02**, and **03** alongside the AWS paper (Newcombe et al., 2015) and selected chapters of *Specifying Systems* [5, 13, 38].
  * Perform the manual partial-order reduction calculation ($2^n \to n+1$) and check the C3 cycle condition case.
  * Install the **TLA+** extension in VS Code (or TLA+ Toolbox) + JDK 11+, write `TwoPhase.tla`, inject the `TMCommit` bug, read TLC's error trace, then fix it and add `WF_vars(...)`.
* **Week 16 — SPIN, Promela, and Protocol Debugging:**
  * Read module **04** and Chapter 8 of Baier & Katoen [1, 38].
  * Install **SPIN** and `gcc`, implement Peterson's algorithm or the *Alternating Bit Protocol* (ABP) in Promela, run `spin -a`, compile `pan.c`, and run `./pan -a -f`.
  * Inject a race condition (failing `assert`), a *deadlock* (`invalid end state`), and a missing `-f` flag (LTL *lasso*), debugging each trace with `spin -t -p -g -l` until reaching `errors: 0`.

---

## Quick Guide: When to Use TLA+ vs. SPIN

| Criterion | TLA+ / TLC | SPIN / Promela |
| :--- | :--- | :--- |
| **Best for** | Distributed algorithms, consensus, replication, sets and maps [5] | Point-to-point network protocols, FIFO channels, drivers, and C-style *locks* [1] |
| **Network representation** | Mathematical sets (`msgs' = msgs \cup {m}`) | Explicit typed channels (`chan q = [N] of { ... }`) |
| **Native optimizations** | Symmetry (`SYMMETRY`), multi-threaded BFS | POR (*Ample Sets*), NDFS, *Bitstate Hashing* [1, 38] |

---

## Deliverable Checklist

Upon completing this stage, verify that you have completed the items below [1, 5, 38]:

- [ ] Demonstrated why POR reduces $2^n$ intermediate states of independent actions without missing $\text{LTL}_{\setminus \bigcirc}$ bugs, and explained the role of rule C3 against infinite cycles.
- [ ] Modeled and verified a TLA+ specification in TLC (`INVARIANT` and `PROPERTY` under `WF`/`SF`), capturing at least one real counterexample after injecting a bug.
- [ ] Summarized the lessons from the AWS case study (Newcombe et al., 2015), explaining why tests and reviews miss long sequences of asynchronous failures.
- [ ] Compiled and ran a Promela model in SPIN (`spin -a` + `gcc` + `./pan -a -f`), inspected `spin -t -p -g -l` output (including `<<<<<START OF CYCLE>>>>>`), and achieved `errors: 0`.

---

## Navigation

* **Top:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Previous Stage:** [← Stage 07: Transition Systems & Temporal Logics (LTL & CTL)](../stage-07/README.md)
* **Start Reading:** [01 — Explicit Search & Partial-Order Reduction (POR)](./01-explicit-search-and-partial-order-reduction.md)
* **Next Stage:** [Stage 09: Symbolic Model Checking (BDDs & BMC) →](../stage-09/README.md)
