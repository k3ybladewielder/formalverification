# Stage 09: Symbolic Model Checking (BDDs & BMC)

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## Why This Stage Matters

The explicit-state checkers from Stage 08 (TLC and SPIN) work by storing each visited state individually in a RAM hash table. That works great for abstract protocols with hundreds of thousands of states, yet hits a physical wall on real hardware or production code: a digital circuit with just 64 *flip-flops* (1-bit registers) has $2^{64} \approx 1.8 \times 10^{19}$ possible states! Enumerating states one by one is impossible.

In the 1990s, Edmund Clarke, Ken McMillan, and collaborators launched a revolution that transformed both the semiconductor and software industries: **Symbolic Model Checking** [1, 38]. The core idea is to stop listing states individually and instead manipulate **entire sets of millions of states simultaneously as compressed logical formulas**—first using **Binary Decision Diagrams (ROBDDs)** and later using SAT/SMT solvers via **Bounded Model Checking (BMC)** and **$k$-Induction** [1, 5, 38].

**Stage 09 (Weeks 17 and 18)** brings this theory directly to real code and hardware: you will build ROBDDs by hand and run **NuSMV/nuXmv**, write BMC unwindings for C/C++ (**CBMC**), Java (**JBMC**), and Rust (**Kani**), scale TLA+ specifications with Z3 (**Apalache**), and prove Verilog RTL circuits (**SymbiYosys**) [1, 5, 38].

---

## Prerequisites and Symbol Guide

This stage builds on propositional/SMT logic (Phase 1) and LTL/CTL temporal logics (Stage 07). Use this notation guide:

| Symbol / Term | Name | Plain-English Reading | Practical Meaning |
| :--- | :--- | :--- | :--- |
| $\chi_A(\vec{x})$ | Characteristic function | "Boolean formula that is 1 iff state $\vec{x}$ is in $A$" | Represents a huge set of states with a single logical expression [38] |
| $\Delta(\vec{x}, \vec{x}')$ | Symbolic transition relation | "Equation relating current state $\vec{x}$ and next state $\vec{x}'$" | Encodes all system transitions in one Boolean formula [38] |
| ROBDD | *Reduced Ordered BDD* | "Compressed Boolean DAG with fixed variable order" | Canonical DAG structure that compresses Boolean functions [38] |
| $\text{Pre}_\exists(Z)$ | Existential pre-image | "States that can reach $Z$ in 1 step" | Symbolic core of `EX` and CTL fixed points [38] |
| $\Phi_k$ | BMC formula up to step $k$ | "Execution of up to $k$ steps violating $P$" | Formula sent to SAT/SMT to hunt for bugs of length $\le k$ [38] |
| $\mathcal{CT}$ | *Completeness Threshold* | "Complete-depth bound" | Maximum depth beyond which no new bugs can appear [38] |
| CTI | *Counterexample to Induction* | "Counterexample to the inductive step" | Unreachable state making the $k=1$ inductive step fail [5] |
| SSA | *Static Single Assignment* | "Each variable assigned only once" | Renames `x` into `x_1, x_2...` to turn C/Rust into logic [5] |
| `--unwinding-assertions` | Unwinding assertion | "Fail if loop needs more than $N$ iterations" | Prevents silent false passes when bounding loops in CBMC [5] |

---

## Stage Conceptual Flow

```mermaid
flowchart LR
    BDD["01 — Canonical ROBDDs & Symbolic CTL (NuSMV / nuXmv / IC3)"] -->|"When BDDs Blow Up on Arithmetic"| BMC["02 — Bounded Model Checking (Φ_k) & k-Induction"]
    BMC -->|"Direct Application on Compiled Code"| CODE["03 — CBMC (C/C++), JBMC (Java) & Kani (Rust MIR)"]
    BMC -->|"Symbolic TLA+ & RTL Hardware"| EXT["04 — Apalache (TLA+ via Z3) & SymbiYosys (Verilog SVA)"]
```

---

## Topic Index

| # | Document | Theoretical & Algorithmic Focus | Impact on Model Checking |
| :--- | :--- | :--- | :--- |
| **01** | [Canonical ROBDDs & Symbolic CTL Checking (NuSMV/nuXmv)](./01-robdds-and-symbolic-ctl.md) | Shannon expansion $\to$ ROBDD step by step (2 rules), catastrophic effect of bad variable order, $\text{Pre}_\exists$, CTL fixed points, `arbiter.smv`, and **IC3/PDR** | Compresses $10^{20}+$ states into a canonical DAG with $O(1)$ equivalence [1, 38] |
| **02** | [Bounded Model Checking (BMC) & k-Induction](./02-bounded-model-checking-and-k-induction.md) | Explicit unrolling $\Phi_k$ for $k=0, 1, 2$, $\mathcal{CT}$, failure of $k$-induction without strengthening (CTI), and simple paths | Finds deep bugs via SAT/SMT and turns BMC into an unbounded proof [1, 5, 38] |
| **03** | [Direct Code BMC: CBMC, JBMC & Kani](./03-cbmc-jbmc-and-kani.md) | CFG/GOTO, step-by-step SSA conversion, *bit-blasting*, deceptive `--unwind` vs. `--unwinding-assertions` in C, and `kani::any()` harnesses in Rust | Catches *out-of-bounds*, *overflows*, and `unsafe` errors directly in production code [5] |
| **04** | [Apalache (Symbolic TLA+) & RTL Frontier with SymbiYosys](./04-apalache-and-symbiyosys.md) | `@type:` annotations (Snowcat) and Z3 in **Apalache** vs. TLC; Verilog/SystemVerilog RTL verification with SVA, `prove`, and `cover` in **SymbiYosys** | Scales TLA+ to large integer domains and proves synchronous hardware [5] |

---

## Weekly Plan (Weeks 17 and 18)

* **Week 17 — BDDs and Symbolic Verification in NuSMV / nuXmv:**
  * Read module **01** alongside Chapter 6 of Baier & Katoen [1, 38].
  * Build on paper the Shannon tree and reduce it step by step into an ROBDD for $f = (x_1 \land x_2) \lor x_3$, then compare node counts between interleaved and grouped orders on $(x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2)$.
  * Install **NuSMV** or **nuXmv**, run `arbiter.smv` for $N=3, 6, 10$ clients, and measure the impact of `-dynamic` on allocated BDD nodes.
* **Week 18 — BMC, $k$-Induction, CBMC, Kani, and Apalache/SymbiYosys:**
  * Read modules **02**, **03**, and **04** [5, 38].
  * Install **CBMC** and **Kani** (`cargo kani`), test `packet_parser.c` first with insufficient `--unwind` *without* `--unwinding-assertions` (observing the false pass!) and then *with* `--unwinding-assertions`, and write a Rust *proof harness* validating `unsafe` code.
  * *(Optional)* Test a TLA+ specification with `@type:` in **Apalache** and/or `counter_fifo.sv` in **SymbiYosys**.

---

## Quick Guide to Symbolic Tools

| Tool | Input Target | Core Engine | Key Strength |
| :--- | :--- | :--- | :--- |
| **NuSMV / nuXmv** | `.smv` models | ROBDDs + SAT/IC3 [1, 38] | Complete CTL/LTL proofs on control systems |
| **CBMC / JBMC** | C/C++ and Java *bytecode* | SSA + SAT/SMT (*bit-blasting*) [5] | Catches *overflows*, null pointers, and *out-of-bounds* |
| **Kani** | Rust code (via MIR) | CBMC backend [5] | Verifies `unsafe` blocks and absence of `panic!` |
| **Apalache / sby** | TLA+ / Verilog RTL | SMT (Z3) + $k$-Induction [5] | Scales large integer domains and proves hardware |

---

## Deliverable Checklist

Upon completing this stage, verify that you have completed all items below [1, 5, 38]:

- [ ] Constructed an ROBDD on paper using the two reduction rules and proved the exponential size difference caused by variable ordering.
- [ ] Modeled and verified CTL/LTL formulas for a scalable arbiter/controller in NuSMV/nuXmv while measuring the effect of `-dynamic`.
- [ ] Wrote out $\Phi_0, \Phi_1, \Phi_2$ explicitly and exhibited a counterexample to induction (CTI), explaining why $k$-induction requires strengthening or simple paths.
- [ ] Verified C code in **CBMC** (demonstrating the danger of omitting `--unwinding-assertions`) and Rust code with `kani::any()` in **Kani**.

---

## Navigation

* **Top:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Previous Stage:** [← Stage 08: Explicit-State Model Checking (TLA+ & SPIN)](../stage-08/README.md)
* **Start Reading:** [01 — Canonical ROBDDs & Symbolic CTL Checking (NuSMV/nuXmv)](./01-robdds-and-symbolic-ctl.md)
* **Next Stage:** [Stage 10: Software Model Checking (CEGAR), Real-Time, Hybrid & Stochastic Systems →](../stage-10/README.md)
