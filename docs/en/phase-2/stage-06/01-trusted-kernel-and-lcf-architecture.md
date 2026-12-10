# 01 — LCF Architecture & Small Trusted Kernel

[Stage Index](./README.md) | [Next: 02 — Calculus of Inductive Constructions (Rocq/Lean 4) vs. HOL & Agda](./02-cic-vs-hol-type-theories.md)

---

Ask yourself a reliability-engineering question: **would you trust the safety of a satellite or a C compiler to 500,000 lines of C++ packed with heuristic optimizations, or to a 500–4,000-line kernel where every single line can be audited by a human reviewer?**

SMT solvers (Z3, cvc5) and *auto-active* verifiers (Boogie, Dafny) are huge, intricate programs—and like any large codebase, they have occasionally suffered rare preprocessor bugs that falsely returned `unsat`! Furthermore, they stall on nested structural inductions or pointer-linked structures in **Separation Logic**. Today even AI models (such as Google DeepMind's **AlphaProof**) generate complex mathematical proofs [5, 23]. How can we harness sophisticated tactics, external ATPs, and even neural networks to discover proofs without risking acceptance of a false theorem? The answer is the **LCF architecture** and the **De Bruijn Criterion** [5, 20, 24].

---

## Core Concepts & Terminology

* **When *Auto-Active*/SMT Is Not Enough:** Automated verifiers fail or lose predictability on: (1) **nested inductions** or mutually recursive structures; (2) **complex existential witnesses**; (3) **deep representation invariants**; (4) **Separation Logic** (used in the **Iris** framework in Rocq to verify concurrent pointer-linked structures—linked lists, trees, *lock-free* queues—via separating conjunction $P * Q$); and (5) **compiler metatheory** (proving correctness over the entire operational semantics of a language, such as CompCert) [5, 24].
* **Separation Logic ($P * Q$):** An extension of Hoare Logic for heap pointers. Whereas $P \land Q$ allows `p` and `q` to point to the same address (*aliasing*), separating conjunction **$P * Q$** asserts that $P$ holds over one heap region and $Q$ holds over a **completely disjoint** memory region (e.g., `p ↦ 10 * q ↦ 20` automatically guarantees `p ≠ q`!).
* **TCB (*Trusted Computing Base*):** The smallest possible set of code and axioms we must trust implicitly in order to believe the "proved" verdict. Any bug **outside** the TCB may fail to find a proof, but can **never** validate a false theorem!
* **De Bruijn Criterion:** An architectural principle (used by **Rocq**, **Lean 4**, and **Agda**) requiring every proof step to produce an **explicit proof object** (a typed $\lambda$-term under the Curry–Howard Isomorphism) checked from scratch by a **small, independent type-checker**—the *trusted kernel* [5].
* **LCF Kernel (*Logic for Computable Functions*):** An architecture invented by Robin Milner in the 1970s (the foundation of **Isabelle/HOL** and **HOL4**). Rather than storing giant proof trees in memory, the host language (ML/OCaml) defines an **abstract data type `thm`** whose module seals all constructors, exposing only the logic's axioms and primitive inference rules [5].
* **Tactic:** A heuristic program written outside the kernel (in `Ltac2`/OCaml in Rocq, metaprogramming in Lean 4, or ML in Isabelle) that deconstructs a goal backward and attempts to build a valid proof term or primitive LCF calls [5, 20, 24].
* **Termination & Strict Positivity Checker:** In CIC, non-terminating functions (`loop x = loop x`) or non-strictly-positive inductive types would let you fabricate a fake "proof" of `False` (`⊥`). Therefore, termination and strict positivity checking are mandatory parts of the *kernel* [20].

---

## 1. LCF Architecture Explained from Scratch (Impossible to Forge a `thm`)

Why can a buggy tactic or a hallucinating AI **never** forge a theorem in the LCF architecture? Inspect this complete educational example in OCaml/ML style:

```ocaml
(* ================================================================ *)
(* FILE 1: kernel.ml (TRUSTED KERNEL — ~500 auditable lines!)       *)
(* ================================================================ *)
module Kernel : sig
  type formula = Var of string | Imp of formula * formula
  type thm  (* <--- ABSTRACT TYPE! Outside code CANNOT see how thm is represented! *)

  val axiom_k      : formula -> formula -> thm       (* |- A -> (B -> A) *)
  val axiom_s      : formula -> formula -> formula -> thm
  val modus_ponens : thm -> thm -> thm               (* From |- A -> B and |- A, derive |- B *)
  val conclude     : thm -> formula                  (* Read-only inspection of proved formula *)
end = struct
  type formula = Var of string | Imp of formula * formula
  type thm = formula  (* Only inside this module do we know thm = formula *)

  let axiom_k a b = Imp (a, Imp (b, a))
  let axiom_s a b c = Imp (Imp (a, Imp (b, c)), Imp (Imp (a, b), Imp (a, c)))
  let modus_ponens th_ab th_a =
    match th_ab with
    | Imp (a, b) when a = th_a -> b
    | _ -> failwith "Primitive rule modus_ponens violated!"
  let conclude th = th
end
```

Now look at the **untrusted** code (500,000 lines of tactics, SMT translators, or AI):
```ocaml
(* ================================================================ *)
(* FILE 2: tactics.ml (UNTRUSTED — may contain bugs!)               *)
(* ================================================================ *)
(* Derived tactic: proves |- P -> P using only Kernel rules! *)
let prove_imp_refl (p : Kernel.formula) : Kernel.thm =
  let k1 = Kernel.axiom_k p (Imp (p, p)) in          (* |- P -> ((P -> P) -> P) *)
  let k2 = Kernel.axiom_k p p in                     (* |- P -> (P -> P) *)
  let s  = Kernel.axiom_s p (Imp (p, p)) p in
  Kernel.modus_ponens (Kernel.modus_ponens s k1) k2  (* |- P -> P *)

(* What if a bug tries returning "Imp (True, False)" directly as a thm? *)
(* COMPILE ERROR! The OCaml type-checker forbids creating any Kernel.thm outside Kernel! *)
```
**See the brilliant trick?** Thanks to the host language's type system, it is physically impossible for a `Kernel.thm` value to exist in RAM unless it was constructed through the primitive rules inside module `Kernel` [5]!

---

## 2. De Bruijn vs. LCF: Two Ways to Isolate the Trusted Kernel

```mermaid
flowchart TD
    subgraph DB ["De Bruijn Criterion (Rocq / Lean 4 / Agda)"]
        T1["Tactic Engine (Ltac / Lean Meta / AI)"] -->|"Builds"| TERM["Typed Lambda Term (Explicit Proof)"]
        TERM -->|"Independent audit"| K1["Minimal Type-Checker (Kernel)"]
        K1 -->|"Well-typed?"| OK1["Theorem Accepted (Exportable to external checker!)"]
    end

    subgraph LCF ["LCF Architecture (Isabelle/HOL / HOL4)"]
        T2["Tactics / Sledgehammer (ML)"] -->|"Calls only sealed module API"| K2["Kernel Module: Abstract Type thm"]
        K2 -->|"Executes axioms and primitive rules"| OK2["Certified thm Value in Memory"]
    end
```

*Extra advantage of the De Bruijn Criterion (Lean 4 / Rocq):* Because a proof becomes an **exportable explicit $\lambda$-term**, tiny independent external checkers (such as `lean4checker`) can re-verify every theorem from scratch without trusting even the main compiler [5, 23]!

---

## 3. Inspecting the Proof Term & Understanding Strict Positivity

Under the Curry–Howard Isomorphism (Stage 02), tactics simply assemble a typed functional term handed to the *kernel* [20, 24]:

```lean
theorem and_comm_tactic (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  cases h with
  | intro hp hq => exact ⟨hq, hp⟩

#print and_comm_tactic
-- Actual output:
-- fun P Q h => And.casesOn h fun hp hq => ⟨hq, hp⟩
```
In Rocq, `Print and_comm_tactic.` displays the term `match H with | conj HP HQ => conj HQ HP end`.

### Why Does the Kernel Require Strict Positivity in Inductive Types?
Imagine if the *kernel* allowed you to declare an inductive type where `Bad` appears to the **left** of an arrow (`->`):
```lean
-- REJECTED BY KERNEL (non-positive occurrence of Bad!):
-- inductive Bad : Type where | mk : (Bad → False) → Bad
```
If that were permitted, we could define `delta (x : Bad) : False := match x with | .mk f => f x`, and then applying `delta (.mk delta)` would produce **a proof of `False`**—shattering logical consistency! Checking strict positivity and termination is therefore an indispensable part of the *trusted kernel* [20].

---

## 4. Auditing the TCB in Practice: `#print axioms` and `Print Assumptions`

Even with a tiny *kernel*, you can punch a hole in your TCB by declaring a wrong `axiom` or leaving behind a `sorry` / `Admitted`:
```lean
#print axioms and_comm_tactic
-- 'and_comm_tactic' does not depend on any axioms
```
If any `sorry` hides inside a helper lemma, Lean reports `depends on axioms: [sorryAx]`. In **Rocq**, the equivalent command is `Print Assumptions my_theorem.` (`Closed under the global context` confirms zero extra axioms!) [20, 24].

---

## Common Pitfalls

1. **Declaring an inconsistent `Axiom` to "shortcut" a proof:** This is the ITP version of *Ex Falso Quodlibet*. Always run `#print axioms` / `Print Assumptions` to verify that only expected standard axioms (such as `propext`, `Classical.choice`, `Quot.sound` in Lean 4) appear.
2. **Thinking `bv_decide` or `Sledgehammer` put CaDiCaL/Z3 inside the TCB:** They do not! `bv_decide` runs CaDiCaL outside the TCB to find an **LRAT** certificate, and Lean's kernel checks that LRAT certificate internally [5, 23].
3. **Confusing a proof of the mathematical model with extracted code:** The *kernel* proves that the mathematical model is sound; if there is a bug in code extraction or the initial specification, that flaw lives outside the kernel.

---

## Lab Guide

1. In **Lean 4** or **Rocq**, prove three propositional and first-order theorems using tactics and inspect the generated lambda terms with `#print` / `Print` [20, 24].
2. Manually rewrite one of those lambda terms without `by` / `Proof.` to see directly what the *kernel* checks.
3. Run `#print axioms` / `Print Assumptions` before and after inserting a `sorry` / `Admitted` in a helper lemma to observe the TCB audit output.

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Book](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Article](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Series](https://softwarefoundations.cis.upenn.edu/))
