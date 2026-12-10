# Stage 02: First-Order Logic, Functional Programming & Dependent Types

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## 1. Why This Stage Matters

In Stage 01, we worked with individual Boolean variables ($p, q, r$). Yet almost no real software contract fits into standalone bits: how do you write *"for **every** user $u$ in the database, if $u$ is active, then there exists a valid token associated with $u$"* or *"the function `reverse(reverse(xs))` returns the original list `xs` for **every** list of arbitrary length"*?

To talk about objects, functions, relations, and quantifiers ("for all", "there exists"), we must step up in mathematical expressiveness [1, 19]. **Stage 02 (Weeks 3–4)** builds this second half of the foundation along two complementary tracks that converge in modern tools:
1. **First-Order Logic (FOL) & Unification:** the *lingua franca* of program contracts (Dafny, Frama-C/ACSL), SMT solvers, and automated theorem provers (Vampire) [1, 19];
2. **Pure Functional Programming, Curry–Howard & Proof Assistants:** how pure programs and mathematical proofs are literally the same object viewed from two angles—culminating in installing and proving your first machine-checked theorems in **Lean 4** or **Rocq** [20, 24, 36].

### The Bridge Between Both Halves of Stage 02
* In **Modules 01 and 02**, we study **automatable classical logic** (FOL, Skolemization, Unification), which powers automated theorem provers and SMT engines.
* In **Modules 03 and 04**, we uncover **typed constructive logic** (Curry–Howard, Dependent Types, Lean 4 / Rocq), where humans and compilers collaborate to prove properties over infinite structures such as natural numbers, lists, and entire compilers.

---

## 2. Prerequisites & Quick Leveling (Symbol Glossary)

In addition to the propositional connectives from Stage 01 ($\neg, \land, \lor, \rightarrow, \leftrightarrow, \top, \bot$), this stage introduces notation for objects, sets, quantifiers, and types. Consult this glossary whenever you encounter a new symbol:

| Symbol / Term | How to read this in plain English | Practical meaning in computing |
| :--- | :--- | :--- |
| $\forall x.\, P(x)$ | "For all $x$, $P(x)$ holds" | Universal quantifier: equivalent to an `assert` valid for **any** input `x`. |
| $\exists x.\, P(x)$ | "There exists at least one $x$ such that $P(x)$" | Existential quantifier: asserts there is a "witness" `x` satisfying `P(x)`. |
| $x \in D$ and $A \subseteq B$ | "$x$ belongs to $D$" and "$A$ is a subset of $B$" | Elements inside a domain set $D$ (such as `D = {1, 2, 3}` or `Int`). |
| $\mathcal{M} = (D, \mathcal{I})$ | Tarski Structure / Interpretation | A universe of values $D$ paired with a dictionary $\mathcal{I}$ defining what each symbol means. |
| $\{x \mapsto t\}$ | "Substitute $t$ for $x$" | Syntactic substitution map (like renaming or filling in function parameters). |
| $\sigma \circ \theta$ | "Composition: $\theta$ then $\sigma$" | Applies substitution $\theta$ first, then applies $\sigma$ to the result. |
| $\Pi$ (`(x : A) -> B x`) | Dependent product (Pi type) | Function whose **return type** depends on the **value** of input `x` (corresponds to $\forall$). |
| $\Sigma$ (`Σ x : A, B x`) | Dependent sum (Sigma type) | Pair `(x, proof)` carrying a value `x` together with a proof about `x` (corresponds to $\exists$). |
| `⊢` (in the *Infoview*) | "Remains to prove" (*turnstile*) | Separates your available hypotheses (above) from the current goal (below/to the right). |
| `:=` vs. `:` | "Is defined as" vs. "Has type" | `x : Nat := 3` reads "`x` has type `Nat` and is defined as `3`". |
| `[]` and `x :: xs` | "Empty list" and "`x` followed by `xs`" | The two inductive constructors of any list (`nil` and `cons`). |
| `match x with` | "Analyze the cases of `x`" | Exhaustively destructs an inductive type into its constructors. |
| **Structural Recursion** | Recursion on smaller sub-pieces | Function that calls itself only on strictly smaller parts (e.g., tail `xs` of `x :: xs`), guaranteeing termination. |

---

## 3. Conceptual Flow of Stage 02

```mermaid
flowchart LR
    FOL["First-Order Logic + Equality (Module 01)"] -->|"EUF vs. Theories (LIA)"| SMT["Foundation for Contracts & SMT"]
    FOL -->|"PNF + Skolemization + MGU (Module 02)"| ATP["Foundation for ATP (Resolution / Superposition)"]
    FP["Pure Total Functional Programming (Module 03)"] -->|"Curry–Howard Isomorphism"| DTT["Dependent Types (Π, Σ, =)"]
    DTT -->|"Interactive Assistants (Module 04)"| ITP["Lean 4 / Rocq: Verified Code + Proofs"]
```

---

## 4. Topic Index

| # | Module | Conceptual Focus | Impact on Formal Verification |
| :--- | :--- | :--- | :--- |
| **01** | [First-Order Logic, Equality & Interpretations](./01-first-order-logic-and-interpretations.md) | Terms, $\forall/\exists$, Tarski semantics, EUF vs. LIA, variable capture, PNF, and Skolemization | Semantic foundation of specifications (ACSL/Dafny), SMT-LIB, and automated provers |
| **02** | [Unification Algorithm & Most General Unifier (MGU)](./02-unification-and-mgu.md) | Substitutions, Martelli–Montanari, clash, occurs check, and Python implementation | Core operation of ATP provers and type inference (Rust/OCaml/Lean) |
| **03** | [Pure Functional Programming & Curry–Howard Isomorphism](./03-functional-programming-and-curry-howard.md) | Totality, inductive types, Propositions as Types ($\to, \land, \lor, \bot, \Pi, \Sigma$), and induction | Explains how a single type checker validates both code and mathematical proofs |
| **04** | [Practical Foundations in Lean 4 & Rocq](./04-lean4-and-rocq-foundations.md) | Setup (`elan`/Rocq), reading the *Infoview*, tactics, error diagnosis, and Phase 1 solutions | Verified practical environment for the entire interactive layer of the curriculum |

---

## 5. What to Prepare Before Week 4

* **For Week 3 (Modules 01 and 02):** just paper, pen, and Python 3.10+ to run and modify the Martelli–Montanari unification algorithm.
* **For Week 4 (Modules 03 and 04):** pick **Lean 4** (installed via `elan` + `lean4` extension in VS Code—recommended for *Infoview* ergonomics and its modern ecosystem) **or** **Rocq Prover** (via `opam` + VsCoq/CoqIDE, following *Software Foundations* [24]). Detailed installation steps are in Module 04.
* **Reading Tip:** whenever a formula has nested quantifiers ($\forall x \, \exists y$), test it mentally on a 3-number set ($D = \{1, 2, 3\}$) before moving to syntactic rules. That way you will never mix up quantifier order!
* **Connection to Phase 2:** everything you learn here—especially uninterpreted terms (EUF), MGU, and the tactics `intro`/`induction`/`rw`—will be used directly in Stages 03, 04, and 06.

---

## 6. Step-by-Step Weekly Plan (Weeks 3 and 4)

* **Week 3 — First-Order Logic, Skolemization & Unification (10–12 h):**
  1. **Days 1–3:** Read **Module 01**, manually evaluate formulas with $\forall/\exists$ on the domain $D = \{1, 2, 3\}$, and practice step-by-step PNF + Skolemization conversion.
  2. **Days 4–6:** Read **Module 02**, trace Martelli–Montanari on success, *clash*, and *occurs check* cases, and implement/run the Python unifier (~75 lines).
* **Week 4 — Curry–Howard & First Theorems in Lean 4 / Rocq (12–15 h):**
  1. **Days 1–2:** Read **Module 03**, build $\lambda$-terms proving implications, conjunctions, and disjunctions without tactics yet, and understand why infinite recursion would break logic.
  2. **Days 3–6:** Follow the installation guide in **Module 04** (Lean 4 via `elan` + VS Code or Rocq via `opam`), master `intro`, `cases`, `induction`, `simp`, `rw`, `exact`, and `rfl`, and complete every exercise in the **Phase 1 Milestone** with zero `sorry` or `Admitted` [20, 24, 36].

---

## 7. Deliverable Checklist (Weeks 3 and 4 — Phase 1 Milestone)

- [ ] **Semantics & Skolemization:** Evaluated quantified formulas over a finite domain $D = \{1,2,3\}$ and converted nested formulas to PNF + Skolem form [19].
- [ ] **Unification (Martelli–Montanari):** Traced by hand and ran in Python pairs exhibiting success (MGU), *clash* failure, and *occurs check* failure.
- [ ] **Active Lean 4 or Rocq Environment:** Toolchain installed and running in VS Code with *Infoview* / *Goal buffer* working cleanly.
- [ ] **Verified Phase 1 Practical Milestone (Zero `sorry`/`Admitted`):** Proved propositional/FOL theorems, arithmetic properties over `Nat`, and inductive properties over `List` (including `reverse (reverse xs) = xs` with an auxiliary lemma) [20, 24, 36].

---

## Navigation

* **Previous Stage:** [← Stage 01: Propositional Logic, Circuits & Decidability Limits](../stage-01/README.md)
* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Start Reading:** [01 — First-Order Logic, Equality & Interpretations](./01-first-order-logic-and-interpretations.md)
* **Next Phase:** [Stage 03: SAT & SMT Solvers →](../../phase-2/stage-03/README.md)
