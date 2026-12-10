# Stage 06: Interactive Theorem Provers (ITP)

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## Why This Stage Matters

*Auto-active* verifiers (Stage 05) are fantastic whenever a problem fits within an SMT solver's heuristic budget. Yet at the frontier of systems engineering and formal mathematics, there are properties no SMT solver can discharge on its own: **nested structural inductions**, reasoning over **pointer-linked data structures** (linked lists, balanced trees, lock-free concurrent queues in **Separation Logic**), and **compiler/language metatheory** (proving that an entire optimizing compiler preserves the semantics of arbitrary C programs, as in **CompCert**) [5, 24].

Moreover, a trust question arises: *how can you trust a proof if the verifier contains hundreds of thousands of lines of complex code?* **Interactive Theorem Provers (ITPs)** solve both challenges: they offer unbounded mathematical expressiveness and validate every step through a **tiny *trusted kernel***, guaranteeing absolute soundness even when leveraging complex tactics, external ATPs, or artificial intelligence [5, 20, 23].

## Overview

**Stage 06** (Weeks 11 and 12 of Phase 2) closes the Deductive Methods journey at the top of the expressiveness ladder [5, 20, 24]:
1. **LCF Architecture & Trusted Kernel:** How the **De Bruijn Criterion** and the abstract `thm` type of the **LCF architecture** isolate the *Trusted Computing Base* (TCB) to a few thousand auditable lines [5, 20].
2. **CIC vs. HOL vs. Agda:** Practical comparison among the **Calculus of Inductive Constructions** (**Rocq** and **Lean 4**—`Prop` vs. `Type` universes, *proof irrelevance*, dependent types), **Higher-Order Logic** (**Isabelle/HOL**—simple types, Isar, *seL4*), and **Agda** [5, 20, 23, 27].
3. **Tactics & Certified Bridges:** Manipulating proof states (`intro`, `apply`, `cases`/`destruct`, `induction`, `rw`, `simp`), linear decision procedures (`lia`/`omega`), proof search (`auto`/`aesop`), and sound bridges to SAT/ATP (`bv_decide` with LRAT certificates and **Sledgehammer**) [5, 20, 23, 24].
4. **Phase 2 Final Milestone:** Complete verification—with zero `sorry`/`Admitted` and zero extra axioms—of the functional correctness of **Insertion Sort** (`Sorted` + `Permutation`) or a **Binary Search Tree (BST)** [24].

---

## Prerequisites & Quick Symbol Glossary

This stage builds on the Curry–Howard Isomorphism and the introduction to Lean 4 / Rocq from **Phase 1 (Stage 02)**.

| Symbol / Term | Name | How to read in plain English | Quick Example |
| :--- | :--- | :--- | :--- |
| $\Gamma \vdash G$ | Proof state (*Goal*) | "Under hypotheses $\Gamma$, we must prove target $G$" | `x : Nat, h : x > 0 ⊢ x + 1 > 1` |
| `Prop` vs. `Type` | Universes in CIC | "Universe of logical propositions" vs. "universe of computable data" | `2 + 2 = 4 : Prop`; `Nat : Type` |
| `(x : A) -> P x` | Dependent $\Pi$-type | "For every `x` of type `A`, returns a proof/value of type `P x`" | The return type depends on the value of `x` |
| `thm` (LCF) | Abstract theorem type | "Certified object that only the kernel can construct" | Tactics cannot forge a `thm` |
| `IH` | Induction Hypothesis | "Automatic assumption that the theorem holds for the smaller case" | On `x :: xs`, `IH` holds for `xs` |
| `rfl` / `reflexivity` | Definitional equality | "Both sides reduce computationally to the exact same normal form" | `2 + 3 = 5` closes immediately with `rfl` |
| `rw` / `rewrite` | Equational rewriting | "Replaces left-hand side with right-hand side using equality `h`" | `rw [h]` or `rw [← h]` (reverse direction) |
| `sorry` / `Admitted` | Proof gap | "Temporary magic axiom skipping the proof (forbidden in deliverables!)" | `#print axioms` flags `sorryAx` |
| `Sorted` + `Perm` | Sorting specification | "Output is sorted **and** contains the exact same elements as input" | Returning `[]` satisfies `Sorted` but fails `Perm` |

---

## Stage 06 Architecture Diagram

```mermaid
flowchart LR
    USER["Engineer / Mathematician"] -->|"Tactic Scripts (intro, induction, rw, simp)"| TAC["Tactic Engine (Untrusted - Module 03)"]
    TAC <-->|"ATP / SAT Bridges"| BRIDGE["Sledgehammer (Isabelle) / bv_decide CaDiCaL (Lean 4)"]
    TAC -->|"Typed Lambda Term or LCF Derivation"| KERNEL["Minimal Logical Core (Trusted Kernel - Module 01)"]
    KERNEL -->|"De Bruijn / LCF: Primitive Type Rules (CIC / HOL - Module 02)"| VER{"Valid Term / thm?"}
    VER -->|"Yes + Clean TCB"| QED["Certified Theorem: Insertion Sort / BST (Module 04)"]
    VER -->|"No"| ERR["Rejected by Kernel!"]
```

---

## Topic Index

| # | Document | Core Technical Focus | Direct Impact on Verification |
| :--- | :--- | :--- | :--- |
| **01** | [LCF Architecture & Small Trusted Kernel](./01-trusted-kernel-and-lcf-architecture.md) | Limits of *auto-active*, Separation Logic (Iris), *Trusted Computing Base* (TCB), De Bruijn Criterion, **LCF** architecture, and `#print` / `#print axioms` | Why bugs in complex tactics, external SAT solvers, or AI cannot approve false theorems |
| **02** | [Calculus of Inductive Constructions (Rocq/Lean 4) vs. HOL & Agda](./02-cic-vs-hol-type-theories.md) | **CIC** (`Prop` vs. `Type`, *proof irrelevance*, universes, *large elimination*) vs. **HOL** (Isabelle/Isar, seL4) vs. **Agda**, side-by-side code, industrial adoption (SymM, Anneal, AlphaProof) | Choose the right logical foundation among formal math, certified compilers, and systems code |
| **03** | [Tactics, Embedded Automation & ATP/SMT Bridges](./03-tactics-and-automation-bridges.md) | Proof-state evolution (`intro`, `apply`, `cases`, `induction`, `rw`, `simp`), `lia`/`omega`, `auto`/`aesop`, **Sledgehammer**, and **`bv_decide`** (LRAT) | Combine interactive rigor with linear arithmetic and certified *bit-blasting* without enlarging the TCB |
| **04** | [Practical Milestone: Verified Sorting & Data Structures](./04-verified-sorting-and-data-structures.md) | Dual specification (`Sorted` + `Permutation`), step-by-step annotated *Insertion Sort* proof in Lean 4 and Rocq, and BST alternative | Deliver the Phase 2 Final Milestone without `sorry`/`Admitted` and bridge to Phase 3 (*Model Checking*) |

---

## Weekly Study Plan (Weeks 11 and 12)

* **Week 11 — LCF Kernel, CIC/HOL & Tactic Fluency (Modules 01, 02, and 03):**
  * *Theory (4–5 h):* Study LCF architecture vs. De Bruijn Criterion, differences between CIC (`Prop`/`Type`, *proof irrelevance*) and HOL, and how certified bridges (`bv_decide`, Sledgehammer) operate [5, 20, 23].
  * *Practice (5–6 h):* Pick your primary ecosystem (**Lean 4** or **Rocq**) [36]:
    * *In Lean 4:* complete the tactics, inductive types, and induction chapters in *Theorem Proving in Lean 4* [20] and exercises in *Mathematics in Lean*.
    * *In Rocq:* complete `IndProp.v`, `Maps.v`, and `Imp.v` (Vol. 2) or the start of Vol. 3 (*Verified Functional Algorithms*) of *Software Foundations* [24, 37].
  * *Debugging (2–3 h):* Practice `revert`/`generalize dependent` in proofs with accumulators (`rev_acc`), inspect proof terms with `#print`/`Print`, and audit TCB with `#print axioms`/`Print Assumptions`.
* **Week 12 — Phase 2 Final Milestone (Module 04):**
  * *Development (6–8 h):* Formalize and completely prove—**zero `sorry` / `Admitted` and zero extra axioms**—the correctness of *Insertion Sort* (or *Merge Sort* with well-founded termination) establishing `Sorted` **and** `Permutation`, **or** a Binary Search Tree (`BST`) proving invariant preservation under `insert` and correctness of `lookup` [24].
  * *Audit & Synthesis (3–4 h):* Compile from the command line (`lake build`/`lean` or `coqc`), run `#print axioms` / `Print Assumptions`, and write a synthesis comparing all four stages of Phase 2 (SAT/SMT $\to$ ATP $\to$ *Auto-Active* $\to$ ITP) [1, 5].

---

## Deliverable Checklist

- [ ] **TCB & Proof-Term Audit:** Basic theorems proved via tactics inspected with `#print` / `Print` and verified free of `sorryAx` via `#print axioms` / `Print Assumptions`.
- [ ] **Tactic & Automation Mastery:** Proofs over lists and `BitVec` using `induction`, `revert`/`generalize dependent`, `omega`/`lia`, and (in Lean 4) `bv_decide`.
- [ ] **Phase 2 Final Milestone (Zero Gaps):** Lean 4 or Rocq file compiling on the CLI proving `Sorted (sort xs) ∧ Perm xs (sort xs)` (or full `BST` invariant), with clean `#print axioms` / `Print Assumptions` output [20, 24].

---

## Navigation

* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Previous Stage:** [← Stage 05: Deductive Program Verification (*Auto-Active*)](../stage-05/README.md)
* **Start Reading:** [01 — LCF Architecture & Small Trusted Kernel](./01-trusted-kernel-and-lcf-architecture.md)
* **Next Phase / Stage:** [Stage 07: Transition Systems & Temporal Logics (LTL & CTL) →](../../phase-3/stage-07/README.md)

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Book](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Article](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Series](https://softwarefoundations.cis.upenn.edu/))
* **[27]** Theorem Proving in Industry with Lean ([Talk](https://lean-lang.org/presentations/20260604_DFMD/))
* **[36]** Next Steps - Functional Programming in Lean ([Book](https://lean-lang.org/functional_programming_in_lean/Next-Steps/))
* **[37]** Rocq Books ([List](https://rocq-prover.org/books))
