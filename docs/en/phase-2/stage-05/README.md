# Stage 05: Deductive Program Verification (*Auto-Active*)

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## Why This Stage Matters

Manually writing hundreds of lines of SMT-LIB v2 (Stage 03) or TPTP clauses (Stage 04) for every function in a real C, Rust, or Dafny program would be completely impractical. We need tools that read **source code directly** and generate the mathematical formulas for Z3 or Alt-Ergo behind the scenes [5, 32].

That is the role of ***Auto-Active* Deductive Verification**. Instead of building manual proofs tactic by tactic (as in an interactive proof assistant), the engineer annotates the source code itself with contracts (`requires`, `ensures`, `assigns`, `invariant`, `decreases`), and the verifier translates every imperative construct—assignments, `if/else` branches, `while` loops, and function calls—into automatically checkable logical obligations [5, 26, 32]. Mastering this stage equips you to prove **absence of memory bugs, *overflows*, and full functional correctness** over all possible inputs in real systems code [33, 35].

## Overview

**Stage 05** (Weeks 9 and 10 of Phase 2) brings **Theorem Proving** directly onto imperative source code by compiling contracts into verification conditions discharged by SMT/ATP engines [5, 32, 33, 35]:
1. **Hoare Logic & $wp$ / VCGen Calculus:** How $\{P\}\, S \,\{Q\}$ triples and the *Weakest Precondition* transformer turn code with `if` and `while` into Verification Conditions (VCs) sent to SMT, and why pointer *aliasing* demands explicit memory models [5, 32].
2. **Inductive Loop Invariants, Framing & Termination:** Systematic techniques for constructing loop invariants from scratch, preventing memory amnesia with `modifies`/`assigns`/`\separated` clauses, and proving termination via `decreases` [32, 33, 35].
3. ***Auto-Active* Ecosystem in Practice:** Full binary search verification in **Dafny** (common errors vs. fixed code), pointers and *arrays* in **C with Frama-C/WP + ACSL** (`-wp-rte`), and architectural contrast with **Why3**, **KeY (Java)**, and **Verus/Creusot (Rust)** [5, 11, 33, 35].
4. **Proof Engineering & Stabilization:** How to diagnose SMT *timeouts* using `assert` bisection, helper lemmas, `assert ... by { ... }` scopes, `{:opaque}`/`reveal`, and deterministic resource budgets (`rlimit`) [26].

---

## Prerequisites & Quick Symbol Glossary

This stage assumes familiarity with first-order logic (`forall`, `exists`), implication, and basic SMT usage (`sat` vs. `unsat`) from Stages 02 and 03.

| Symbol / Keyword | Meaning | How to read in plain English | Quick Example |
| :--- | :--- | :--- | :--- |
| $\{P\}\, S \,\{Q\}$ | Hoare triple (partial) | "If $P$ holds before and $S$ terminates, $Q$ holds after" | $\{x = 1\}\; x := x + 1 \;\{x = 2\}$ |
| $[P]\, S \,[Q]$ | Total correctness | "If $P$ holds, $S$ **always terminates** and $Q$ holds" | Requires a well-founded `decreases` variant |
| $Q[x \mapsto E]$ | Syntactic substitution | "Formula $Q$ replacing every free $x$ with $E$" | $(x > 5)[x \mapsto y + 1] \equiv (y + 1 > 5)$ |
| $wp(S, Q)$ | *Weakest Precondition* | "Weakest condition before $S$ guaranteeing $Q$ after $S$" | $wp(x := x + 1,\; x > 5) = (x + 1 > 5)$ |
| `requires` / `ensures` | Precondition / Postcondition | "What the caller guarantees" / "what the function promises" | `requires n >= 0; ensures r >= 0;` |
| `assigns` / `modifies` | *Framing* clause | "Only these memory locations may be modified" | `assigns dst[0..n-1];` or `assigns \nothing;` |
| `\valid(p)` / `\separated(p,q)` | ACSL predicates (C) | "`p` points to allocated memory" / "`p` and `q` do not overlap" | Prevents *aliasing* and *segmentation faults* |
| `old(e)` / `\old(e)` | Entry-state value | "The value expression `e` had **before** the function ran" | `ensures *a == \old(*b)` |
| `ghost` / `{:opaque}` | Proof-only / Opaque | "Exists only for verification (erased at compilation)" / "hidden from SMT" | `ghost function Sum(...)`; `reveal P();` |

---

## Stage 05 Architecture Diagram

```mermaid
flowchart LR
    CODE["Annotated Code (Dafny / C+ACSL / Rust+Verus)"] -->|"requires, ensures, invariant, assigns"| VCGEN["VCGen Engine: wp / Hoare Calculus (Module 01)"]
    VCGEN -->|"Passive Form / VCs (FOL)"| BACK["Orchestrator (Boogie / Why3 / VIR)"]
    BACK --> SMT["SMT / ATP Solvers (Z3, cvc5, Alt-Ergo)"]
    SMT -->|"All VCs UNSAT"| OK["Program Verified!"]
    SMT -->|"VC Failed or Timeout"| DIAG{"Diagnosis (Modules 02 & 04)"}
    DIAG -->|"Weak invariant / Missing framing"| INV["Strengthen Invariant / assigns / separated"]
    DIAG -->|"SMT context explosion"| LEM["Extract Lemmas + assert by + opaque"]
    INV & LEM --> CODE
```

---

## Topic Index

| # | Document | Core Technical Focus | Direct Impact on Verification |
| :--- | :--- | :--- | :--- |
| **01** | [Hoare Logic, Weakest Precondition & VCGen](./01-hoare-logic-and-wp-vcgen.md) | Hoare triples (partial vs. total), pointer *aliasing*, line-by-line $wp$ calculation on `if` and `while`, passive form (DSA), and Boogie `--bprint` | Understand exactly how imperative code turns into logical formulas sent to Z3/cvc5 |
| **02** | [Inductive Loop Invariants, Framing & Termination](./02-loop-invariants-and-framing.md) | The 3 invariant obligations, from-scratch construction technique (weaken postcondition / prefix), *framing* (`modifies`/`assigns`/`\separated`), `ghost`, and `decreases` | Avoid overly weak invariants and preserve guarantees about unmodified memory |
| **03** | [Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus & Creusot](./03-dafny-and-systems-verifiers.md) | Binary search in Dafny (buggy vs. fixed), `swap` and search in C with Frama-C/WP (`-wp-rte`), contrast with Rust (Verus/Creusot), Why3, and KeY | Compare in practice how the target language's memory model reduces or increases specification effort |
| **04** | [Proof Engineering & Stabilization via Lemmas](./04-proof-stabilization-and-lemmas.md) | SMT context pollution, `assert` bisection, `lemma` extraction, `assert ... by { ... }` scopes, `{:opaque}`/`reveal`, `rlimit`, and `-wp-split` | Resolve *timeouts* and brittleness in large proofs without weakening the specification |

---

## Weekly Study Plan (Weeks 9 and 10)

* **Week 9 — Hoare Logic, $wp$ & Dafny (Modules 01, 02, and 03):**
  * *Theory (4–5 h):* Manually derive $wp$ for conditionals and `while` loops, practice invariant construction (replacing constants with loop variables), and study `decreases` termination variants [32, 33].
  * *Practice (5–6 h):* Install **Dafny** and follow *Program Proofs* [33]: verify complete binary search (`BinarySearch`), *array* partitioning (Quicksort-style / *Dutch National Flag*), and `PrefixSums` with `fresh` and `decreases`.
  * *Debugging (2–3 h):* Inspect intermediate Boogie code (`dafny verify --bprint`) and diagnose deliberate weak-invariant errors.
* **Week 10 — Real Systems (Frama-C/WP, Rust) & Stabilization (Modules 03 and 04):**
  * *Theory (4–5 h):* Study C memory models in ACSL (`\valid`, `\separated`, `assigns`, `-wp-rte`), contrast with Rust *borrowing* (Verus/Creusot), and study stabilization via lemmas and `{:opaque}` [5, 26, 35].
  * *Practice (5–6 h):* Install **Frama-C** + Why3 + Alt-Ergo/Z3; verify in C with `-wp -wp-rte` `swap`, *array* reversal, and linear/binary search; optionally port `swap` to Why3 or Verus/Creusot [5, 35].
  * *Debugging (2–3 h):* Deliberately provoke a *timeout* or failure from polluted context and stabilize the proof with a helper lemma, `{:opaque}`, and `--resource-limit` [26].

---

## Deliverable Checklist

- [ ] **Paper $wp$ Derivation:** Line-by-line calculation of $wp$ for an `if/else` and a `while` loop (showing Initialization, Preservation, and Exit).
- [ ] **Verified Dafny Suite (0 errors):** `BinarySearch`, *array* partition, and `PrefixSums` with complete invariants and `decreases` [33].
- [ ] **Verified C Module in Frama-C/WP + ACSL:** `swap` (with `\separated`) and *array* search/reversal passing `-wp -wp-rte` with zero *overflow* or invalid-pointer warnings [11, 35].
- [ ] **Stabilization Report:** Documented before-and-after (`--resource-limit` / time metric) applying a helper lemma or `{:opaque}`/`reveal` to eliminate an SMT bottleneck [26].

---

## Navigation

* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Previous Stage:** [← Stage 04: Automated Theorem Provers (ATP)](../stage-04/README.md)
* **Start Reading:** [01 — Hoare Logic, Weakest Precondition & VCGen](./01-hoare-logic-and-wp-vcgen.md)
* **Next Stage:** [Stage 06: Interactive Theorem Provers (ITP) →](../stage-06/README.md)

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[11]** A gentle introduction to C code verification using the Frama-C platform ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
