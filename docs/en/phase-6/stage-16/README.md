# Stage 16: Program Synthesis (SyGuS) & Final Capstone Project

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [Schedule](../../schedule.md)

---

## Why This Stage Matters

Whereas Stage 15 synthesized **reactive controllers** over infinite temporal traces, **Stage 16 (Weeks 31–32)** applies formal synthesis directly to **program code**—generating arithmetic functions, loop invariants, and high-performance *branchless* routines (*bit-twiddling*, *superoptimization*) provably correct for **all** possible inputs [7, 41, 59, 60]—and concludes the 32-week curriculum with the **Final Capstone Project** [41].

In **Week 31**, we study the **SyGuS (*Syntax-Guided Synthesis*)** paradigm, which combines a mathematical specification in second-order logic ($\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$) with a structural constraint given by a **Context-Free Grammar (CFG)** $G$ [7, 59, 60]. We see how the **CEGIS** loop, ***solution fitting*** in **cvc5**, and ***sketching*** in **Rosette** solve this problem—and why choosing the right formulation can cut synthesis time from **1.5 hours down to ~2 seconds** (case `#10578`) [7, 61, 62]. In **Week 32**, the **Capstone** integrates all five major areas of the course into a single critical component documented by an ***Assurance Case*** and an auditable **TCB** [5, 11, 15, 41].

| Approach | What the Engineer Writes | Engine / Algorithm | Best Use Case |
| :--- | :--- | :--- | :--- |
| **SyGuS (`cvc5`)** | Spec $\forall \vec{x}.\, P[f, \vec{x}]$ + CFG Grammar $G$ | CEGIS + Unification + *Solution Fitting* [7, 59] | Bit tricks, invariants (`synth-inv`), arithmetic functions |
| **Sketching (`Rosette`)** | Racket skeleton + `choose` holes + `assert` | Partial symbolic evaluation + SMT solver [61] | Routines with known structure but uncertain constants/branches [62] |
| **Capstone (Week 32)** | TLA+ + verified C/Rust + Alive2/SyGuS | Multi-paradigm pipeline + *Assurance Case* [41] | End-to-end real critical components [5, 41] |

---

## Prerequisites & Quick Symbol Guide

This stage connects SMT logic (Stage 3), Hoare invariants (Stage 5), model checking in TLA+/CBMC/Kani (Phases 3–4), and equivalence in Alive2 (Stage 14). The table below summarizes the key symbols and concepts:

| Symbol / Term | Plain English Reading | Role in Stage 16 |
| :--- | :--- | :--- |
| $\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$ | "There exists a function $f$ such that for all inputs $\vec{x}$, $P$ holds" | Synthesis query in **2nd-order logic** [7, 60] |
| $G$ and $L(G)$ | Context-Free Grammar ($G$) and its language ($L(G)$) | Defines the allowed syntactic building blocks to construct $f$ [7, 60] |
| **CEGIS** | *Counter-Example Guided Inductive Synthesis* | Alternating loop between *Learner* (proposes $f_t$) and *Verifier* (finds $\vec{x}^*$) [25, 61] |
| $E_t$ and $\vec{x}^*$ | Finite example set ($E_t$) and counterexample ($\vec{x}^*$) | Test points accumulated until the *Verifier* returns `UNSAT` [25, 61] |
| `choose` / `??` | Symbolic choice holes (*sketching*) | Gaps in a program skeleton filled by **Rosette** [7, 61] |
| $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Target program refines source program | **Alive2** criterion in Step 3 of the *Capstone* [15, 16] |
| **TCB** | *Trusted Computing Base* | Minimal set of components whose correctness is *assumed* without proof [5, 15] |

```mermaid
flowchart LR
    SyGuS["SyGuS Formulation (Semantic Spec + CFG)"] --> CEGIS["CEGIS Loop (Learner <-> SMT Verifier)"]
    Rosette["Rosette Sketching (define-symbolic / choose)"] --> SMT["Underlying Solver (Z3 / cvc5)"]
    CEGIS --> CodeSynth["Synthesized Routine Correct by Construction"]
    SMT --> CodeSynth
    TLA["Step 1: TLA+ / UPPAAL (Protocol)"] --> CodeVer["Step 2: Frama-C + CBMC or Kani + Verus"]
    CodeSynth -.->|"Branchless Subroutine"| CodeVer
    CodeVer --> Equiv["Step 3: Alive2 (alive-tv) or Synthesis"]
    Equiv --> Cap["Step 4: Assurance Case and TCB (Week 32)"]
```

---

## Topic Index

| # | Document | Theoretical & Algorithmic Focus | Practical & Tooling Impact |
| :--- | :--- | :--- | :--- |
| **01** | [SyGuS Formulation: 2nd-Order Logic & Grammars (CFGs)](./01-sygus-formulation-and-cfgs.md) | $\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$, background theory $T$, role of CFG $G$ and $L(G)$, preventing *overfitting* | Writing complete problems in **SyGuS-IF** (`synth-fun`, `synth-inv`, `constraint`) for `LIA` and `BV` [7, 54, 59, 60] |
| **02** | [CEGIS Inductive Loop & *Solution Fitting*](./02-cegis-and-solution-fitting.md) | Eliminating $\exists\forall$ via *Learner* + SMT *Verifier*, 4-iteration trace, unification, and ***solution fitting*** | How **cvc5** finds candidates in $L(G)$ and proves universal correctness via `UNSAT` [7, 25, 59, 61] |
| **03** | [cvc5 (SyGuS-IF), Rosette & Formulation Impact (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md) | *Solver-aided programming* and *sketching* (`choose`), symbolic evaluation, and analysis of case **`#10578`** | Executable examples in **cvc5 (`--lang=sygus2`)** and **Rosette** (~2 s vs. 1.5 h) [7, 59, 61, 62] |
| **04** | [Final Capstone Project: Multi-Paradigm Verification Pipeline](./04-capstone-multi-paradigm-verification.md) | Complete 4-step *Ring Buffer* architecture (TLA+, Frama-C/CBMC or Kani/Verus, Alive2/SyGuS, **TCB**) | Step-by-step Week 32 guide (*Assurance Case*), post-course tracks, and conferences [5, 15, 23, 41] |

---

## Weekly Plan (Weeks 31 and 32)

* **Week 31 — Program Synthesis (SyGuS, CEGIS, and Rosette):**
  * Read Modules **01**, **02**, and **03**, understanding why CFG $G$ prevents giant *lookup* tables and tracing the CEGIS loop step by step down to `UNSAT` [7, 60].
  * Install and run **`cvc5`** (`--lang=sygus2`) and **Racket + Rosette** (`#lang rosette`) on `LIA`, loop invariants (`synth-inv`), and *bit-twiddling* (`BV`) problems, reproducing the formulation difference discussed in `#10578` [59, 62].
* **Week 32 — Final Capstone Project:**
  * Read Module **04** and select a single tightly scoped target (e.g., SPSC *ring buffer* or binary packet validator) [41].
  * Execute all 4 chained steps (TLA+ $\to$ Frama-C/CBMC or Kani/Verus $\to$ Alive2/SyGuS) and write the ***Assurance Case*** report with an explicit **TCB** inventory [5, 15, 41].

---

## Deliverable Checklist

- [ ] Write and run 3 `.sy` problems in **cvc5** (`--lang=sygus2`): one `LIA` function, one loop `synth-inv`, and one branchless `BV` routine [59, 60].
- [ ] Implement a *sketch* in **Rosette** (`#lang rosette`) and empirically compare execution time against a direct SyGuS formulation [61, 62].
- [ ] Complete the **Week 32 Capstone** with reproducible artifacts from Steps 1, 2, and 3 for the same component [41].
- [ ] Deliver the complete ***Assurance Case*** answering the 4 audit questions (what was proved, assumptions, model-to-code correspondence, **TCB**) [15, 41].

---

## Practical Advice for Completing the Curriculum

1. **Keep your SyGuS CFG lean:** Whenever a `.sy` file hits a timeout, prune unnecessary operators or switch to a structural *sketch* in **Rosette** [59, 62].
2. **Do not skip Step 4 of the Capstone:** The engineering value of a multi-paradigm project lies in how clearly you separate what was proved from what remained in the **TCB** [15, 41].
3. **Preserve all reproducible commands and logs:** A professional *Assurance Case* records exact tool versions (`cvc5`, `frama-c`, `cbmc`, `kani`, `alive-tv`) and the exact flags used at every step [41].

### Closing View of the 32 Weeks
By completing Stage 16, you will have traversed the full spectrum of modern formal verification—from propositional logic (Stage 1) and deductive/SMT proving (Stages 2–6), through Model Checking and Abstract Interpretation (Stages 7–12) and hardware/compiler equivalence (Stages 13–14), all the way to reactive synthesis, program synthesis, and multi-paradigm integration (Stages 15–16). This repertoire equips you to choose the right engine—or combine several into one unified *Assurance Case*—for any real-world critical system [1, 5, 41].

> [!NOTE]
> **Tip for the Capstone:** Start by writing a minimal TLA+ model with just 2 or 3 crisp invariants, then translate that same invariant into ACSL/Kani before adding optimizations or synthesized routines [41].
> * **Suggested execution order:** (1) Close the proof in TLC/Apalache $\to$ (2) Verify code in Frama-C/CBMC or Kani/Verus $\to$ (3) Add the synthesized routine or Alive2 check $\to$ (4) Complete the *Assurance Case* and TCB [5, 15, 41].

---

## Navigation

* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [Schedule](../../schedule.md)
* **Start Reading:** [01 — SyGuS Formulation: 2nd-Order Logic & Grammars (CFGs)](./01-sygus-formulation-and-cfgs.md)
* **Previous Stage:** [← Stage 15: Reactive Synthesis (LTL, GR(1), and Strix)](../stage-15/README.md)
* **Curriculum Completion:** [Complete Syllabus (Integrated View) →](../../syllabus.md)
