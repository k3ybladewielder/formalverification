# 02 — Calculus of Inductive Constructions (Rocq/Lean 4) vs. HOL & Agda

[Stage Index](./README.md) | [Previous: 01 — LCF Architecture & Small Trusted Kernel](./01-trusted-kernel-and-lcf-architecture.md) | [Next: 03 — Tactics, Embedded Automation & ATP/SMT Bridges](./03-tactics-and-automation-bridges.md)

---

Entering the world of interactive proof assistants introduces four giants—**Rocq**, **Lean 4**, **Isabelle/HOL**, and **Agda**—and raises an immediate question: *"If they are all interactive theorem provers, why do Lean 4 and Rocq let you define types that depend on numbers (such as a vector `Vec α n` of exact length `n`), while Isabelle/HOL forbids it—yet Isabelle/HOL verified the entire **seL4** operating-system microkernel?"*

The answer lies in the **mathematical foundation** chosen by each family: the **Calculus of Inductive Constructions (CIC)** versus **simple Higher-Order Logic (HOL)** [5, 20, 23].

---

## Core Concepts & Terminology

* **Calculus of Inductive Constructions (CIC):** Dependent type theory used by **Rocq** and **Lean 4**. It unifies functional programming and logic in a single language built on three pillars [5, 20]:
  1. **Dependent Types ($\Pi$ and $\Sigma$):**
     * **$\Pi$-type (`(x : A) → P x`):** a function whose return type `P x` depends on the **value** of argument `x` (in mainstream languages with *generics*, return types can depend only on another type `T`, never on a number `n`!).
     * **$\Sigma$-type (`Σ x : A, P x` or `{ x : A // P x }`):** a dependent pair carrying a value `x` **together** with a proof that `x` satisfies `P x`.
  2. **Inductive Types:** Types defined by their valid constructors (`Nat`, `List`, `Even`).
  3. **Cumulative Universe Hierarchy (`Type 0 : Type 1 : Type 2 ...`):** If `Type : Type` existed, a logical contradiction would arise (Girard's Paradox, analogous to Russell's Paradox: the set of all sets not containing themselves). Hence each universe sits one level below the next:

     $$\text{Nat} : \text{Type}_0, \qquad \text{List } \text{Nat} : \text{Type}_0, \qquad \text{List } \text{Type}_0 : \text{Type}_1, \qquad \text{Type}_u : \text{Type}_{u+1}$$

     * **How to read in plain English:** `Nat` and `List Nat` live at level 0 (`Type 0`); a list of types (`List Type 0`) must live at level 1 (`Type 1`); every level-$u$ universe lives in level $u + 1$, blocking self-referential cycles.
* **`Prop` vs. `Type` (`Set`):** In Rocq and Lean 4, logical statements (`2 + 2 = 4`, `Sorted xs`) inhabit the special universe **`Prop`**, while executable data (`Nat`, `List Nat`) inhabit **`Type`** (or `Set` in Rocq) [5, 20]. During compilation or code extraction, **everything in `Prop` is erased** (zero runtime overhead!).
* ***Proof Irrelevance*:** Principle stating that **how** you proved `P : Prop` does not matter—any two proofs `h1 h2 : P` are identical:

  $$\forall (P : \text{Prop})\, (h_1\, h_2 : P).\; h_1 = h_2$$

  * **How to read in plain English:** For every proposition $P$ in `Prop`, any two distinct proofs $h_1$ and $h_2$ of $P$ are considered equal.
  * **Difference between Lean 4 and Rocq:** In **Lean 4**, *proof irrelevance* is built-in and definitional in the kernel (`rfl` proves `h1 = h2`!). In **Rocq**, it is not definitional in classical `Prop` (requiring an optional axiom or the `SProp` universe) [5, 20, 23].
* ***Large Elimination* (`Prop` $\to$ `Type` Restriction):** Because `Prop` is erased at runtime and any two proofs are indistinguishable, CIC **forbids** pattern-matching on a proof `∃ x, P x` (in `Prop`) to extract a number `Nat` (in `Type`). For that, we use subtypes `{ x : Nat // P x }` in `Type`.
* **HOL (*Higher-Order Logic* / Church's Simple Type Theory):** Classical foundation of **Isabelle/HOL**. It has neither dependent types nor infinite universes; it offers polymorphic simple types (`'a list`), classical total functions, and **type classes** [5].
* **Isar (*Intelligible Semi-Automated Reasoning*):** Isabelle/HOL's declarative proof language designed to read like structured mathematical prose (`assume ... have ... show ...`) [5].
* **Agda:** Constructive proof assistant based on Martin-Löf Type Theory (MLTT), with no separate tactic language: the user writes recursive functions directly using **dependent *pattern matching*** [5].

---

## 1. Technical Comparison of the Four Major ITP Ecosystems

| Dimension | Rocq Prover (formerly Coq) | Lean 4 | Isabelle / HOL | Agda |
| :--- | :--- | :--- | :--- | :--- |
| **Logical Foundation** | CIC (Intuitionistic by default; classical optional) [5, 24] | CIC + native *proof irrelevance* in `Prop` + `Classical.choice` [20, 23] | **HOL** (Classical higher-order logic + simple types + *locales*) [5] | Martin-Löf Type Theory (Intuitionistic; dependent *pattern matching*) [5] |
| **Primary Proof Style** | Imperative tactics (`Ltac`/`Ltac2`) + *SSReflect* [24, 37] | Structured tactics + hygienic metaprogramming [20, 23] | Declarative (**Isar**) + tactics + **Sledgehammer** [5] | Direct proof terms with interactive *holes* (`?`), no tactics [5] |
| **Extraction / Compilation** | Extraction to OCaml / Haskell / Scheme | Native language compiled to C (*self-hosted*) [23, 36] | Code generation to SML, OCaml, Haskell, Scala | Compiles via GHC (Haskell) or JS |
| **Reference Books** | *Software Foundations* Vols. 1–6 [24, 37] | *Theorem Proving in Lean 4*, *Functional Programming in Lean* [20, 21, 36] | *Concrete Semantics* (Nipkow & Klein) | *Programming Language Foundations in Agda (PLFA)* [5] |
| **Industrial Milestones** | **CompCert** compiler, **Iris** concurrency logic (*RustBelt*) [5, 24] | **`mathlib`**, **SymM** & **Anneal** (Google for `unsafe` Rust), **AlphaProof** [5, 23, 27] | **seL4** microkernel, protocol & hardware verification [5] | Programming-language theory, Cubical Agda [5] |

---

## 2. Side-by-Side Code Examples: CIC (Rocq / Lean 4) vs. HOL (Isabelle) vs. Agda

### Example A: Inductive Proof of $n + 0 = n$ Across All 4 Systems

* **In Rocq (CIC — `Ltac` Tactics):**
  ```coq
  Theorem add_n_0 : forall n : nat, n + 0 = n.
  Proof.
    intros n. induction n as [| n' IH].
    - reflexivity.
    - simpl. rewrite IH. reflexivity.
  Qed.
  ```
* **In Lean 4 (CIC — Tactics + `simp`):**
  ```lean
  theorem add_n_0 (n : Nat) : n + 0 = n := by
    induction n with
    | zero => rfl
    | succ n' ih => simp [Nat.add_succ, ih]
  ```
* **In Isabelle/HOL (HOL — Declarative Isar Style):**
  ```isabelle
  lemma add_n_0: "(n::nat) + 0 = n"
  proof (induction n)
    case 0
    then show ?case by simp
  next
    case (Suc n)
    then show ?case by simp
  qed
  ```
* **In Agda (MLTT — Direct Dependent *Pattern Matching*):**
  ```agda
  add-n-0 : ∀ (n : ℕ) → n + 0 ≡ n
  add-n-0 zero    = refl
  add-n-0 (suc n) = cong suc (add-n-0 n)
  ```

### Example B: *Proof Irrelevance* and `Prop` vs. `Type` in Lean 4
See in practice the distinction between `Prop` and `Type` (subtypes):
```lean
-- 1. Native proof irrelevance in Prop: any two proofs are identical to the kernel!
theorem two_proofs_equal (P : Prop) (h1 h2 : P) : h1 = h2 := rfl

-- 2. ERROR (Large Elimination): trying to extract Nat (Type) from Exists (Prop) fails!
-- def bad_extract (h : ∃ n : Nat, n > 5) : Nat := match h with | ⟨n, _⟩ => n

-- 3. CORRECT: use Subtype { n : Nat // n > 5 } (lives in Type, carrying data + proof!)
def safe_extract (x : { n : Nat // n > 5 }) : Nat := x.val
```
When compiled to native C code, `x.val` is just a plain `Nat`, and the proof `x.property : n > 5` is **100% erased**!

---

## 3. The Design Trade-Off: `Vec α n` (CIC) vs. `'a list` + Hypothesis (HOL)

In CIC (Lean 4 / Rocq / Agda), we can embed length inside the type:
```lean
inductive Vec (α : Type) : Nat → Type where
  | nil  : Vec α 0
  | cons : α → Vec α n → Vec α (n + 1)

def safeHead {α : Type} {n : Nat} : Vec α (n + 1) → α
  | .cons x _ => x   -- No nil case needed: Vec α 0 is impossible here!
```
In **Isabelle/HOL**, dependent types do not exist—we write `hd :: "'a list ⇒ 'a"` alongside the logical precondition `xs ≠ []` (or `length xs > 0`).
* **Why did HOL choose not to have `Vec α n`?** Without dependent types, translating HOL goals to First-Order Logic is clean and direct, making **Sledgehammer** extraordinarily effective with Vampire, E Prover, and Z3 [5].
* **Why do even Lean 4 and Rocq users avoid `Vec α n` in large algorithms?** As shown in *Software Foundations Vol. 3* [24], indexed lists (`Vec α (n + m)` vs. `Vec α (m + n)`) force rewriting proofs inside types (*heterogeneous equality* / `HEq`). Separating `List α` (in `Type`) from `xs.length = n` (in `Prop`) typically causes 10x less friction!

---

## 4. Contemporary Large-Scale Industrial Adoption

* **Rocq (CompCert & Iris):** End-to-end verified optimizing C compiler (**CompCert**) and verification of concurrent Rust libraries (**Iris / RustBelt**) [5, 24].
* **Isabelle/HOL (seL4):** Operating-system microkernel proved functionally correct down to the binary [5].
* **Lean 4 (`mathlib`, SymM, Anneal, AlphaProof):** Mathematical library `mathlib`, Google industrial tools (**SymM** and **Anneal** for verifying **`unsafe` Rust** code), and neuro-symbolic systems such as **AlphaProof** [5, 23, 27].

---

## Common Pitfalls

1. **Trying to return data (`Type`) by destructuring a proof (`Prop`):** Use subtypes `{ x : A // P x }` (Sigma in `Type`) whenever you need the value at runtime [20].
2. **Ignoring which argument drives recursion (`0 + n` vs. `n + 0`):** One side closes by `rfl`, while the other requires `induction`!
3. **Overusing `Vec α n` too early:** Start with `List α` + predicates in `Prop` whenever lengths vary dynamically [24].

---

## Lab Guide

1. Choose your primary ecosystem for Weeks 11 and 12 (**Lean 4** or **Rocq**) [36].
2. In **Lean 4**: complete the tactics, inductive types, and induction chapters in *Theorem Proving in Lean 4* [20] and exercises from *Mathematics in Lean* [23, 36]. In **Rocq**: complete `IndProp.v`, `Maps.v`, and `Imp.v` / early Vol. 3 in *Software Foundations* [24, 37].
3. Implement `safeHead` and `append` using `Vec α n` vs. `List α` + `xs.length > 0` and observe firsthand the cost of dependent equality (`n + m = m + n`).

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Book](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[21]** Theorem Proving in Lean 4 (PDF Print) ([PDF](http://anggtwu.net/snarf/https/lean-lang.org/theorem_proving_in_lean4/print.pdf))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Article](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Series](https://softwarefoundations.cis.upenn.edu/))
* **[27]** Theorem Proving in Industry with Lean ([Talk](https://lean-lang.org/presentations/20260604_DFMD/))
* **[36]** Next Steps - Functional Programming in Lean ([Book](https://lean-lang.org/functional_programming_in_lean/Next-Steps/))
* **[37]** Rocq Books ([List](https://rocq-prover.org/books))
