# 03 — Tactics, Embedded Automation & ATP/SMT Bridges

[Stage Index](./README.md) | [Previous: 02 — Calculus of Inductive Constructions (Rocq/Lean 4) vs. HOL & Agda](./02-cic-vs-hol-type-theories.md) | [Next: 04 — Practical Milestone: Verified Sorting & Data Structures](./04-verified-sorting-and-data-structures.md)

---

Writing raw $\lambda$-terms by hand to prove the correctness of a sorting algorithm would be as impractical as writing a web server in hexadecimal machine code. Nobody wants to spend 20 lines proving an obvious inequality like `i < j → j + 1 ≤ k → i + 1 < k` by hand, or expanding a 32-bit register into millions of elementary proof steps.

That is precisely why **tactic languages** and **certified automation bridges** exist: they manipulate the proof state interactively, discharge linear arithmetic (`omega`/`lia`) and proof search (`aesop`/`auto`), and even outsource heavy problems to external SAT/ATP solvers (**CaDiCaL** via `bv_decide`, **Vampire/Z3** via **Sledgehammer**)—**reconstructing and checking everything inside the trusted kernel** [5, 20, 23, 24].

---

## Core Concepts & Terminology

* **Proof State (`Γ ⊢ G`):** The panel shown by the Lean 4 / Rocq editor at every step. Above the turnstile `⊢` sits the **local context** ($\Gamma$: available variables and hypotheses); below sits the **goal** $G$ to be proved.
* **Essential Manipulation Tactics:**
  * `intro` / `intros`: moves implication premises (`A → B`) or universal quantifiers (`∀ x`) from below the turnstile into the context above.
  * `exact`: closes the goal by supplying an exact hypothesis or term of the matching type.
  * `apply`: applies a lemma `L : H₁ → H₂ → G` backward—replacing goal `G` with new subgoals `H₁` and `H₂`.
  * `cases` / `destruct`: splits an inductive hypothesis (`Bool`, `A ∨ B`, `Nat`, `List`) into all of its constructors.
  * `induction`: like `cases`, except it automatically generates an **Induction Hypothesis (`ih`)** on recursive branches.
  * `rw` / `rewrite`: substitutes using an equality `h : a = b` (`rw [h]` replaces `a` with `b`; `rw [← h]` or `rewrite <- H.` applies the reverse direction).
  * `simpl` / `simp`: `simpl` (Rocq) unfolds recursive definitions by direct computation; `simp` (Lean 4) repeatedly applies a database of `@[simp]` lemmas until reaching a confluent normal form [20, 24].
* **Linear Decision Procedures (`lia` in Rocq / `omega` in Lean 4):** Complete decision algorithms for **Linear Integer Arithmetic** (Presburger Arithmetic, via the Omega test / Fourier–Motzkin elimination), automatically generating valid kernel proof steps for systems of inequalities over `Nat` and `Int` [20, 24].
* **Automated Search (`auto` / `eauto` in Rocq; `aesop` in Lean 4):** Tree-search engines over configurable rule databases (`Hint Resolve` / `@[aesop]`).
* **Certified Bridges (`Sledgehammer` and `bv_decide`):**
  * **Sledgehammer (Isabelle/HOL):** Translates the current goal + library lemmas into TPTP/SMT-LIB, invokes Vampire, E Prover, Z3, and cvc5 in parallel, identifies the few lemmas actually needed, and reconstructs an internal LCF proof via `metis`/`meson`/`smt` [5].
  * **`bv_decide` (Lean 4):** Lowers `BitVec 32`/`64` or `Bool` expressions to DIMACS CNF, calls the **CaDiCaL** SAT solver to obtain an **LRAT** certificate, and verifies that LRAT certificate by reflection directly inside Lean 4's kernel [5, 23]!

---

## 1. Step-by-Step Trace of a Proof State (`Γ ⊢ G`)

Watch how each tactic line transforms the `Γ ⊢ G` state in Lean 4 when proving `(P → Q) → (Q → R) → P → R`:

```lean
theorem imp_trans (P Q R : Prop) : (P → Q) → (Q → R) → P → R := by
  intro hpq
  intro hqr
  intro hp
  apply hqr
  apply hpq
  exact hp
```

| Executed Line | Resulting Proof State (`Γ ⊢ G`) | What Happened |
| :--- | :--- | :--- |
| *(Start)* | `P Q R : Prop ⊢ (P → Q) → (Q → R) → P → R` | Initial goal |
| `intro hpq` | `..., hpq : P → Q ⊢ (Q → R) → P → R` | Moves `P → Q` into the context |
| `intro hqr` | `..., hpq : P → Q, hqr : Q → R ⊢ P → R` | Moves `Q → R` into the context |
| `intro hp` | `..., hpq : P → Q, hqr : Q → R, hp : P ⊢ R` | Moves `P` into the context; `R` remains to be proved |
| `apply hqr` | `..., hpq : P → Q, hqr : Q → R, hp : P ⊢ Q` | Since `hqr : Q → R`, proving `Q` suffices to prove `R`! |
| `apply hpq` | `..., hpq : P → Q, hqr : Q → R, hp : P ⊢ P` | Since `hpq : P → Q`, proving `P` suffices to prove `Q`! |
| `exact hp` | *(No goals)* | `hp : P` closes the goal! |

### Quick Equivalence Table: Rocq vs. Lean 4

| Proof Action | Rocq (`Ltac`) | Lean 4 |
| :--- | :--- | :--- |
| Introduce variables/hypotheses | `intros x H.` | `intro x h` (or `rintro`) |
| Close goal with exact term | `exact H.` | `exact h` |
| Apply lemma backward | `apply L.` | `apply l` |
| Equality by computation | `reflexivity.` | `rfl` |
| Case split keeping equation | `destruct x eqn:E.` | `cases h : x with \| ...` |
| Structural induction | `induction l as [\| x xs IH].` | `induction l with \| nil => ... \| cons x xs ih => ...` |
| Rewrite by equality | `rewrite H.` / `rewrite <- H.` | `rw [h]` / `rw [← h]` |
| Reduction / Simplification | `simpl.` / `autorewrite` | `dsimp` / `simp [defs]` |
| Linear integer arithmetic | `lia.` | `omega` |
| Automated proof search | `auto.` / `eauto.` | `aesop` |
| Certified *bit-blasting* | *(via SMTCoq)* | `bv_decide` |

---

## 2. Side-by-Side Examples: Tactics, `omega`/`lia`, and `bv_decide`

### In Lean 4 (`induction` + `simp` + `omega` + `bv_decide`)
```lean
import Std.Tactic.BVDecide

-- 1. List property combining induction, simp, and omega
theorem length_append_rev {α : Type} (xs ys : List α) :
    (xs ++ ys).reverse.length = xs.length + ys.length := by
  induction xs with
  | nil => simp
  | cons x xs ih =>
    simp [List.reverse_cons, ih]
    omega

-- 2. Classic 32-bit XOR swap trick verified via CaDiCaL + LRAT!
theorem bv_swap_xor (x y : BitVec 32) :
    let x1 := x ^^^ y
    let y1 := x1 ^^^ y
    let x2 := x1 ^^^ y1
    x2 = y ∧ y1 = x := by
  bv_decide

-- 3. Bit-twiddling identity (x &&& (x - 1) == 0 when x is a power of 2):
theorem bv_pow2_mask (x : BitVec 32) (h : x = 16#32) :
    (x &&& (x - 1#32)) = 0#32 := by
  bv_decide
```

### In Rocq (`induction` + `simpl` + `lia`)
```coq
Require Import Coq.Lists.List Coq.Arith.PeanoNat Coq.micromega.Lia.
Import ListNotations.

Theorem length_app_rev : forall (A : Type) (xs ys : list A),
  length (rev (xs ++ ys)) = length xs + length ys.
Proof.
  intros A xs ys.
  induction xs as [| x xs' IH].
  - simpl. rewrite length_rev. reflexivity.
  - simpl. rewrite length_app, IH. simpl. lia.
Qed.
```
Notice the payoff of linear automation: without `lia` / `omega`, the final step would require manually invoking `Nat.add_succ` and addition associativity; with `lia`/`omega`, the linear decision procedure generates the valid proof term accepted by the kernel [20, 24].

---

## 3. How `Sledgehammer` and `bv_decide` Work Without Violating the Kernel

```mermaid
sequenceDiagram
    autonumber
    participant User as "Lean 4 / Isabelle Proof"
    participant Bridge as "Bridge (bv_decide / Sledgehammer)"
    participant Ext as "External Engine (CaDiCaL / Vampire / Z3)"
    participant Kernel as "Logical Core (Lean / LCF Kernel)"

    User->>Bridge: Hard goal (e.g., BitVec 32 or FOL)
    Bridge->>Ext: Translate negated goal to DIMACS CNF or TPTP
    Ext-->>Bridge: Return Certificate (LRAT Proof or Lemma List)
    Bridge->>Kernel: Check LRAT / reconstruct internal LCF proof (metis)
    Kernel-->>User: Goal closed with 100% assurance in minimal TCB!
```

* **Why is this revolutionary?** CaDiCaL has tens of thousands of lines of optimized C++; Vampire and Z3 have hundreds of thousands. Yet none of them enter the TCB!
  * In Lean 4's **`bv_decide`**, a small verifier proved correct *inside Lean itself* checks whether the **LRAT** certificate returned by CaDiCaL genuinely derives the empty clause from the `BitVec` formula. If CaDiCaL had a bug, the LRAT checker would reject the certificate immediately [5, 23]!
  * In Isabelle's **Sledgehammer**, Z3/Vampire returns *only the names of the 3 or 4 lemmas* used; Isabelle then invokes internal LCF provers (`metis`, `meson`, `blast`) given only those few lemmas to build a genuine `thm` derivation inside the kernel [5].

---

## 4. The #1 Induction Pitfall: Forgetting to Generalize (`revert` / `generalize dependent`)

Consider a fast list-reversal function using an accumulator `acc`:
```lean
def revAcc {α : Type} : List α → List α → List α
  | [], acc => acc
  | x :: xs, acc => revAcc xs (x :: acc)
```
If you try proving `revAcc xs acc = xs.reverse ++ acc` by calling **`induction xs` directly** with `acc` fixed in the context, the Induction Hypothesis (`ih`) gets pinned to that exact `acc` (`revAcc xs acc = xs.reverse ++ acc`)! Yet in the recursive call, the argument changes to `(x :: acc)`—so `ih` fails to match!

**The mandatory fix:** generalize `acc` (`revert acc` or `induction xs generalizing acc` in Lean 4; `generalize dependent acc.` in Rocq) **before** induction:
```lean
theorem revAcc_eq {α : Type} (xs acc : List α) :
    revAcc xs acc = xs.reverse ++ acc := by
  induction xs generalizing acc with
  | nil => simp [revAcc]
  | cons x xs ih =>
    simp [revAcc, ih (x :: acc)]  -- Now ih holds for ANY accumulator, including (x :: acc)!
```

---

## Common Pitfalls

1. **Using `simp [*]` indiscriminately in large contexts:** Simplifying with *every* local hypothesis can cause infinite rewriting loops when an equality such as `h : x = f x` is in scope. Prefer `simp [lemma1, lemma2]` or `simp only [...]` to keep proofs fast and stable.
2. **Forgetting `generalizing` / `generalize dependent` before `induction`:** Always generalize accumulators, varying indices, or states that change across recursive calls [20, 24].
3. **Confusing `rfl` / `reflexivity` with logical rewriting:** `rfl` works only when both sides reduce computationally to the same form; equalities coming from hypotheses `h : a = b` require `rw [h]` or `omega`.

---

## Lab Guide

1. In **Lean 4** or **Rocq**, prove `app_assoc`, `rev_involutive`, and `revAcc_eq` using `induction ... generalizing` / `generalize dependent` [20, 24].
2. Take an integer arithmetic inequality with 4 variables and compare the effort of proving it manually with standard-library lemmas vs. a single call to `omega` (Lean 4) or `lia` (Rocq).
3. In Lean 4, import `Std.Tactic.BVDecide` and prove two 32-bit or 64-bit *bit-twiddling* identities, running `#print axioms` afterward to confirm `bv_decide` kept the TCB clean [5, 23].

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Book](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Article](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Series](https://softwarefoundations.cis.upenn.edu/))
