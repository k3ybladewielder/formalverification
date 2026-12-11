# Stage 03: SAT & SMT Solvers

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## Why This Stage Matters

Almost every modern automated verification tool—from C and Rust contract verifiers (Frama-C, Kani, Verus) to *auto-active* verifiers (Dafny), symbolic model checkers (CBMC, Apalache), and interactive proof assistant tactics (Lean 4 `bv_decide`, Isabelle `Sledgehammer`)—ends up delegating the exact same fundamental question to a decision engine [1, 5]: *"Does there exist any assignment of values to program variables that satisfies the assumptions while violating the desired property?"*

If you treat these engines as black boxes, any `unknown` or *timeout* looks random and impossible to debug. By opening the hood of **SAT** (Boolean logic) and **SMT** (*Satisfiability Modulo Theories*) solvers, you learn how they prune exponential search spaces, why structures such as *bit-vectors* and *arrays* are fast without quantifiers, and exactly why a single poorly formulated `forall` quantifier can turn milliseconds into a *timeout* [1, 5, 6, 25].

## Overview

**Stage 03** (Weeks 5 and 6 of Phase 2) builds the decision-engine foundation at the base of modern **Theorem Proving** and deductive verification [1, 5]:
1. **Boolean Core (CDCL):** How the *Conflict-Driven Clause Learning* algorithm, *Two-Watched Literals*, the **1-UIP** cut, and **DRAT/LRAT** certificates solve propositional formulas with millions of clauses [5, 25].
2. **DPLL($T$) Architecture & Theories:** How to combine the SAT core with decidable mathematical theories (`EUF`, `LIA`/`LRA`, `BV`, `Arrays`, `Strings`, `FP`) using the **Nelson–Oppen** coordinator without destroying algebraic structure [1, 5].
3. **SMT-LIB v2, Z3, cvc5 & Bitwuzla in Practice:** Modeling invariants, catching two's-complement *overflows*, extracting counterexamples (`get-model`), and diagnosing contradictory specifications (`unsat_core`) [5].
4. **Quantifiers & Instability:** The boundary between decidable *ground* fragments and quantified formulas driven by *E-matching*, *triggers*, and **MBQI**, explaining the *butterfly effect* (*solver instability*) [6, 26].

---

## Prerequisites & Quick Symbol Glossary

Before starting, make sure you have mastered **Phase 1** (CNF, Tseitin transformation, propositional resolution, and quantifiers in FOL). Use this table as a quick reference throughout this stage:

| Symbol / Notation | Name | How to read in plain English | Quick Example |
| :--- | :--- | :--- | :--- |
| $\top$ / $\bot$ | True / False (or empty clause) | "Top" (true) / "Bottom" (false or contradiction) | $p \lor \neg p \equiv \top$; deriving $\bot$ proves `UNSAT` |
| $\overline{l}$ or $\neg l$ | Negated literal (complement) | "Negation of $l$" | If $l = x_1$, then $\overline{l} = \neg x_1$ |
| $l^d@k$ | Decided literal at level $k$ | "Decision $l$ at decision level $k$" | $x_1^d@1$ denotes a heuristic choice at level 1 |
| $\kappa$ | Conflict node / clause | "Conflict kappa" | A clause whose literals have all become false |
| $\models$ / $\equiv_{\text{sat}}$ | Entailment / Equisatisfiability | "Satisfies / entails" / "has the same satisfiability as" | $P \models Q$; Tseitin CNF $\equiv_{\text{sat}} \varphi$ |
| $\mathbb{Z}$ / $\mathbb{R}$ | Mathematical integers / reals | "Set of unbounded integers / reals (no bit-width limit)" | `Int` in SMT-LIB models $\mathbb{Z}$ (no *overflow*) |
| $\mathbb{Z} / 2^w \mathbb{Z}$ | $w$-bit modular arithmetic | "Integers modulo $2^w$ (fixed machine width)" | `(_ BitVec 32)` with *wraparound* at $2^{32}$ |
| $\sim$ | Equivalence in `EUF` | "Is in the same equivalence class as" | $a \sim b \implies f(a) \sim f(b)$ |
| $\text{select}(a, i)$ / $\text{store}(a, i, v)$ | Array read and write | "Value of $a$ at index $i$" / "new *array* $a$ with $i \mapsto v$" | $\text{select}(\text{store}(a, 2, 9), 2) = 9$ |

---

## Stage 03 Architecture Diagram

```mermaid
flowchart LR
    DIMACS["DIMACS CNF (Module 01)"] --> CDCL["SAT Core: CDCL (2WL, 1-UIP, Backjumping)"]
    SMTLIB["SMT-LIB v2 / Python Z3 & cvc5 (Module 03)"] --> DPLLT["DPLL(T) / CDCL(T) Architecture (Module 02)"]
    CDCL -->|"SAT / UNSAT + DRAT/LRAT"| OUT1["Boolean Model or Auditable Proof"]
    DPLLT -->|"Boolean Abstraction e(phi)"| CDCL
    DPLLT -->|"Purification & Nelson-Oppen"| TS["Theory Solvers (EUF, LIA/LRA, BV, Arrays)"]
    TS -->|"Theory Propagation & Theory Lemmas"| DPLLT
    DPLLT -->|"Formulas with forall / exists (Module 04)"| QI["Instantiation (E-matching / Triggers / MBQI)"]
    QI -.->|"New Ground Instances (risk of Matching Loop)"| DPLLT
    DPLLT --> OUT2["sat (+ get-model) / unsat (+ unsat-core) / unknown"]
```

---

## Topic Index

| # | Document | Core Technical Focus | Direct Impact on Verification |
| :--- | :--- | :--- | :--- |
| **01** | [CDCL Algorithm & Modern SAT Solvers](./01-cdcl-and-modern-sat-solvers.md) | DPLL vs. CDCL, *Two-Watched Literals*, implication graph, 1-UIP, non-chronological *backjumping*, VSIDS/LRB, restarts, DRAT/LRAT certificates, MiniSat, Kissat, CaDiCaL | Understand why $NP$-complete problems with millions of clauses are solved in practice and how to audit `UNSAT` proofs |
| **02** | [DPLL(T) Architecture & Core SMT Theories](./02-dpll-t-and-smt-theories.md) | Congruence closure (`EUF`), dual Simplex (`LRA`/`LIA`), two's-complement *bit-vectors* (`BV`), McCarthy axioms (`Arrays`), `Strings`/`FP`, Nelson–Oppen | Preserve algebraic structure of integers, pointers, and memory without blowing up formulas via premature *bit-blasting* |
| **03** | [SMT-LIB Standard, Z3, cvc5 & Bitwuzla in Practice](./03-smt-lib-z3-cvc5-bitwuzla.md) | Logics (`QF_LIA`, `QF_BV`, `QF_ALIA`, `QF_ABV`), 32/64-bit modular semantics, Z3 and cvc5 Python APIs, `model()`, `unsat_core()`, `push`/`pop` | Model code invariants, catch real integer *overflows*, and extract counterexamples or contradiction cores |
| **04** | [Quantifier Instantiation & Scaling Fragility](./04-quantifier-instantiation-and-stability.md) | *Ground* vs. quantified formulas ($\forall$/$\exists$), *E-matching*, *triggers*, *matching loops*, MBQI, `unknown`, and the butterfly effect | Diagnose *timeouts* and instability in *auto-active* verifiers before blindly rewriting specifications |

---

## Weekly Study Plan (Weeks 5 and 6)

* **Week 5 — SAT Core & Combinatorial Encodings (Module 01):**
  * *Theory (4–5 h):* Study the DPLL $\rightarrow$ CDCL transition, *Two-Watched Literals*, manual implication-graph tracing with **1-UIP** clause derivation, and DRAT/LRAT certificates [5, 25].
  * *Practice (5–6 h):* Implement a Python generator for DIMACS CNF solving graph $k$-coloring or *N-Queens*, compare direct vs. Tseitin encoding [4] in **CaDiCaL** / **MiniSat** [5], and validate an `UNSAT` refutation with `drat-trim`.
  * *Debugging (2–3 h):* Measure the impact of symmetry breaking on conflict count and propagations per second.
* **Week 6 — SMT Theories, Tooling & Quantifiers (Modules 02, 03, and 04):**
  * *Theory (4–5 h):* Hand-trace congruence closure (`EUF`), dual Simplex (`LRA`), *array* axioms, and Nelson–Oppen combination; study *E-matching* vs. MBQI [1, 5, 6].
  * *Practice (5–6 h):* Write `.smt2` scripts for `QF_LIA`, `QF_BV` (32-bit *overflow* in binary search), and `QF_ALIA`, running them on **Z3**, **cvc5**, and **Bitwuzla**; build Python models (`z3-solver`) with `model()` and `unsat_core()` [5].
  * *Debugging (2–3 h):* Introduce $\forall$ quantifiers over *arrays*, trigger a controlled *matching loop*, and log its impact on solver statistics (`quant-instantiations`) [6].

---

## Deliverable Checklist

- [ ] **Paper CDCL Trace:** Complete implication graph with 1-UIP learned-clause derivation and non-chronological *backjumping*.
- [ ] **DIMACS CNF Generator + CaDiCaL/MiniSat:** Combinatorial problem encoded in Python (comparing Tseitin vs. direct) and validated DRAT certificate on an `UNSAT` instance.
- [ ] **SMT-LIB v2 Suite (`.smt2`):** Scripts tested in Z3, cvc5, and Bitwuzla covering `QF_LIA`, `QF_BV` (`(lo + hi) / 2` bug and fix), and `QF_ALIA` (*array* swap).
- [ ] **Python Diagnostics (`z3-solver`):** Concrete counterexample extraction (`model()`), isolation of contradictory preconditions (`unsat_core()`), and documented *matching loop* / butterfly-effect experiment.

---

## Navigation

* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Previous Stage:** [← Stage 02: First-Order Logic, Functional Programming & Dependent Types](../../phase-1/stage-02/README.md)
* **Start Reading:** [01 — CDCL Algorithm & Modern SAT Solvers](./01-cdcl-and-modern-sat-solvers.md)
* **Next Stage:** [Stage 04: Automated Theorem Provers (ATP) →](../stage-04/README.md)

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[4]** Formal verification - University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Text](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
