# 04 — Practical Foundations in Lean 4 & Rocq

[Stage Index](./README.md) | [Previous: 03 — Pure Functional Programming & Curry–Howard Isomorphism](./03-functional-programming-and-curry-howard.md) | [Next Phase: Stage 03 — SAT & SMT Solvers →](../../phase-2/stage-03/README.md)

---

In Module 03 we saw that proving theorems via the Curry–Howard Isomorphism means constructing pure typed functions. For small theorems like `(A → B) → A → B`, writing `fun f ha => f ha` by hand is easy. Now try writing out by hand, with no interactive help, the raw $\lambda$-term proving `reverse (reverse xs) = xs` for any list! It would contain dozens of unreadable equality eliminators and nested recursions.

That is why modern proof assistants (**Lean 4** and **Rocq Prover**) provide **Tactic Mode**: instead of crafting the entire proof term from memory, you converse step by step with the checker—looking at what you *have* (hypotheses) and what remains to *prove* (the goal)—while the assistant builds the giant $\lambda$-term behind the scenes and verifies it in its trusted kernel [20, 24].

---

## Concepts & Terminology

* **Lean 4:** a modern pure functional language and proof assistant based on dependent type theory, managed by **`elan`** (toolchain version manager) and **`lake`** (project build tool), with real-time VS Code integration (`leanprover.lean4`) [20, 36].
* **Rocq Prover (formerly Coq):** a classic proof assistant based on the Calculus of Inductive Constructions (CIC), foundation of the renowned *Software Foundations* series [24, 37].
* **Definitional vs. Propositional Equality (`=`):**
  * **Definitional:** two terms are equal simply by evaluating/reducing definitions (e.g., `2 + 2` and `4`, or `myAppend [] ys` and `ys`). The `rfl` tactic (Lean) or `reflexivity` (Rocq) closes this instantly!
  * **Propositional (`a = b`):** equality requiring a proof via logical steps or induction (e.g., `n + 0 = n` when `n` is an unknown symbolic variable).
* **Tactic Mode (`by` in Lean 4 / `Proof. ... Qed.` in Rocq):** an interactive mode where commands called **tactics** transform or split the current goal until no open subgoals remain (`No goals`).
* **Infoview / Goal Buffer:** an editor side panel showing, right at your cursor position, your current hypotheses and the goal (`⊢`) remaining to prove.
* **`sorry` (Lean) / `Admitted` (Rocq):** an "escape hatch" command pretending a theorem is proved so the file keeps compiling with a yellow warning. **Strictly forbidden** in final verified deliverables!

---

## 1. Step-by-Step Installation (Lean 4 or Rocq)

Choose **one** primary ecosystem for the entire track (concepts transfer 1-to-1 between both) [20, 24, 36]:

### Track A — Lean 4 (Recommended for modern automation)
1. **Install `elan` (Linux/macOS):**
   ```bash
   curl https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh -sSf | sh
   ```
   *(On Windows, download and run `elan-init.exe` from the official `lean-lang.org` website.)*
2. **Install the VS Code extension:** open VS Code, search for **`lean4`** (`leanprover.lean4`), and install it.
3. **Create your Phase 1 project:**
   ```bash
   lake new phase1_lean
   cd phase1_lean
   code .
   ```
   Open `Main.lean` (or create `Phase1.lean`). Press `Ctrl+Shift+P` $\to$ `Lean 4: Toggle InfoView` to pin the right-hand panel.

### Track B — Rocq Prover (Classic *Software Foundations* reference)
1. **Install via `opam` (OCaml package manager):**
   ```bash
   opam install coq coqide
   ```
   Or install the **VsCoq** extension in VS Code.
2. **Download *Software Foundations* Vol. 1 (*Logical Foundations*) [24]:**
   Extract the files (`Basics.v`, `Induction.v`, `Lists.v`, `Logic.v`) and run `make` in the terminal to build the initial `.vo` files.

---

## 2. How to Read the *Infoview* and Master the 7 Essential Tactics

When you place your cursor inside a proof, the **Infoview** (or *Goal buffer* in Rocq) looks like this:

```text
1 goal                  <-- How many cases remain to be proved
α : Type                <-- Hypothesis: a generic type α
xs ys zs : List α       <-- Hypotheses: three lists available in context
ih : myAppend xs ys = ... <-- Inductive hypothesis (in the recursive step)
⊢ myAppend (xs ++ ys) zs = myAppend xs (ys ++ zs)   <-- The GOAL (after ⊢)
```

Everything **above** the `⊢` symbol (*turnstile*, read "remains to prove") is a tool already in your hand; everything **below/to the right** of `⊢` is the target you must transform or close.

### Exact Guide to the 7 Core Tactics

| Tactic (Lean 4 / Rocq) | What it does in the *Infoview* / *Goal buffer* | When to use |
| :--- | :--- | :--- |
| **`intro x` / `intros x`** | Moves a hypothesis `A → ...` or quantifier `∀ x, ...` from the goal (`⊢`) above the line (as a local variable). | Whenever the goal begins with `∀` or `→`. |
| **`rfl` / `reflexivity`** | Closes the goal `a = b` if both sides match after definitional reduction. | When both sides of `=` are already identical (`x = x`, `0 + n = n`). |
| **`exact h` / `exact h`** | Closes the goal immediately if you already have a hypothesis `h` of the exact type below `⊢`. | When the ready-made answer is already in your hypotheses. |
| **`cases h` / `destruct h`** | Splits a value or hypothesis into its constructors (`A ∧ B` yields `ha` and `hb`; `A ∨ B` opens 2 subgoals). | To unpack `∧`, `∨`, `∃`, `Bool`, or `Option`. |
| **`induction xs` / `induction xs`** | Opens 2 subgoals (base case `[]` and step `x :: xs'` with hypothesis `ih` ready above `⊢`). | When `rfl`/`simp` stalls because of a variable in the recursive argument. |
| **`rw [h]` / `rewrite h`** | Given `h : A = B`, replaces every `A` in the goal with `B` (use `rw [← h]` or `rewrite <- h` to replace `B` with `A`). | To apply known equalities or the inductive hypothesis `ih`. |
| **`simp [fn]` / `simpl`** | Evaluates/simplifies recursive function calls and applies basic lemmas automatically (`simp` closes the goal if trivial). | To unfold definitions (`myAppend`, `add`) and clean up equations. |

---

## 3. Diagnosing the 4 Most Common Beginner Errors

1. **`type mismatch: expected n + 0 = n, got ...` or `rfl` fails on `add n 0 = n`:**
   * *Cause:* if `add` recurses on its **1st argument** (`match x with | 0 => y | k+1 => ...`), then `add 0 n` reduces to `n` immediately by `rfl`, whereas `add n 0` does **not** reduce because `n` is symbolic!
   * *Solution:* apply `induction n` on the argument that the function matches on.
2. **`induction` error leaving other variables pinned (`generalizing`):**
   * *Cause:* when proving `add n m = add m n`, if you ran `intro n m` before calling `induction` in a theorem where `m` needs to vary inside the inductive hypothesis, `ih` remains pinned to the old `m`.
   * *Solution:* prove an auxiliary lemma `add_succ : add n (m + 1) = (add n m) + 1` first, or use `induction n generalizing m` in Lean (`generalize dependent m` in Rocq).
3. **`rw` cannot find the pattern (`tactic 'rewrite' failed, did not find instance of pattern`):**
   * *Cause:* you have `h : a = b`, but the goal contains `b`, not `a`!
   * *Solution:* flip the rewrite direction with `rw [← h]` (Lean: type `\l` + space for `←`) or `rewrite <- h` (Rocq).
4. **Forgetting the auxiliary lemma in `reverse (reverse xs) = xs`:**
   * *Cause:* when doing induction on `xs = x :: xs'`, you reach `reverse (reverse xs' ++ [x]) = x :: xs'`. No basic tactic knows how to distribute `reverse` over `++`!
   * *Solution:* first prove the lemma `reverse_append : reverse (xs ++ ys) = reverse ys ++ reverse xs`.

---

## 4. Verified Solutions for the Phase 1 Practical Milestone

Below are **all** the proofs required in the Phase 1 Milestone implemented in **Lean 4** (with zero `sorry`) alongside the key **Rocq** equivalent for you to check and test in your environment [20, 24]:

### Complete Lean 4 Solution (`Phase1.lean`)
```lean
-- 1. Propositional and First-Order Theorems
theorem and_comm_prop (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  cases h with
  | intro hp hq => exact ⟨hq, hp⟩

theorem or_comm_prop (P Q : Prop) : P ∨ Q → Q ∨ P := by
  intro h
  cases h with
  | inl hp => exact Or.inr hp
  | inr hq => exact Or.inl hq

theorem contrapositive (P Q : Prop) : (P → Q) → (¬Q → ¬P) := by
  intro hpq hnq hp
  exact hnq (hpq hp)

theorem forall_and_dist {α : Type} (P Q : α → Prop) :
    (∀ x, P x ∧ Q x) ↔ (∀ x, P x) ∧ (∀ x, Q x) := by
  constructor
  · intro h
    exact ⟨fun x => (h x).left, fun x => (h x).right⟩
  · intro h x
    exact ⟨h.left x, h.right x⟩

-- 2. Pure Functions over Naturals (Nat)
def myAdd : Nat → Nat → Nat
  | 0, m => m
  | n + 1, m => (myAdd n m) + 1

theorem myAdd_zero (n : Nat) : myAdd n 0 = n := by
  induction n with
  | zero => rfl
  | succ k ih => simp [myAdd, ih]

theorem myAdd_succ (n m : Nat) : myAdd n (m + 1) = (myAdd n m) + 1 := by
  induction n with
  | zero => rfl
  | succ k ih => simp [myAdd, ih]

theorem myAdd_comm (n m : Nat) : myAdd n m = myAdd m n := by
  induction n with
  | zero => simp [myAdd, myAdd_zero]
  | succ k ih => simp [myAdd, ih, myAdd_succ]

-- 3. Pure Functions over Lists (List)
def myAppend {α : Type} : List α → List α → List α
  | [], ys => ys
  | x :: xs, ys => x :: myAppend xs ys

def myLength {α : Type} : List α → Nat
  | [] => 0
  | _ :: xs => myLength xs + 1

def myReverse {α : Type} : List α → List α
  | [] => []
  | x :: xs => myAppend (myReverse xs) [x]

theorem myAppend_nil {α : Type} (xs : List α) : myAppend xs [] = xs := by
  induction xs with
  | nil => rfl
  | cons x xs ih => simp [myAppend, ih]

theorem myAppend_assoc {α : Type} (xs ys zs : List α) :
    myAppend (myAppend xs ys) zs = myAppend xs (myAppend ys zs) := by
  induction xs with
  | nil => rfl
  | cons x xs ih => simp [myAppend, ih]

theorem myLength_append {α : Type} (xs ys : List α) :
    myLength (myAppend xs ys) = myLength xs + myLength ys := by
  induction xs with
  | nil => simp [myAppend, myLength]
  | cons x xs ih => simp [myAppend, myLength, ih]; omega

theorem myReverse_append {α : Type} (xs ys : List α) :
    myReverse (myAppend xs ys) = myAppend (myReverse ys) (myReverse xs) := by
  induction xs with
  | nil => simp [myAppend, myReverse, myAppend_nil]
  | cons x xs ih => simp [myAppend, myReverse, ih, myAppend_assoc]

theorem myReverse_reverse {α : Type} (xs : List α) :
    myReverse (myReverse xs) = xs := by
  induction xs with
  | nil => rfl
  | cons x xs ih => simp [myReverse, myReverse_append, ih, myAppend]
```

### Key Rocq Equivalent (`phase1.v`)
```coq
Require Import Coq.Lists.List.
Import ListNotations.

Fixpoint my_app {A : Type} (xs ys : list A) : list A :=
  match xs with
  | [] => ys
  | x :: xs' => x :: (my_app xs' ys)
  end.

Fixpoint my_rev {A : Type} (xs : list A) : list A :=
  match xs with
  | [] => []
  | x :: xs' => my_app (my_rev xs') [x]
  end.

Lemma my_app_nil : forall A (xs : list A), my_app xs [] = xs.
Proof.
  intros A xs. induction xs as [| x xs' IH].
  - reflexivity.
  - simpl. rewrite IH. reflexivity.
Qed.

Lemma my_app_assoc : forall A (xs ys zs : list A),
  my_app (my_app xs ys) zs = my_app xs (my_app ys zs).
Proof.
  intros A xs ys zs. induction xs as [| x xs' IH].
  - reflexivity.
  - simpl. rewrite IH. reflexivity.
Qed.

Lemma my_rev_app : forall A (xs ys : list A),
  my_rev (my_app xs ys) = my_app (my_rev ys) (my_rev xs).
Proof.
  intros A xs ys. induction xs as [| x xs' IH].
  - simpl. rewrite my_app_nil. reflexivity.
  - simpl. rewrite IH. rewrite my_app_assoc. reflexivity.
Qed.

Theorem my_rev_rev : forall A (xs : list A), my_rev (my_rev xs) = xs.
Proof.
  intros A xs. induction xs as [| x xs' IH].
  - reflexivity.
  - simpl. rewrite my_rev_app. simpl. rewrite IH. reflexivity.
Qed.
```

---

## Phase 1 Practical Milestone (Final Checklist)

Before advancing to Stage 03 (SAT & SMT Solvers), confirm that you have independently completed:
1. Lean 4 or Rocq environment installed and running with zero `sorry` or `Admitted` warnings;
2. All propositional and FOL theorems (`and_comm`, `or_comm`, `contrapositive`, `forall_and_dist`) typed and verified while understanding every change in the *Infoview*;
3. The proofs over `Nat` (`myAdd_zero`, `myAdd_comm`) and over `List` (`myAppend_assoc`, `myLength_append`, `myReverse_reverse`) compiling cleanly;
4. Initial reading of the introductory chapters of *Theorem Proving in Lean 4* [20] / *Functional Programming in Lean* [36] or *Logical Foundations* [24].

---

## References

* **[20]** *Theorem Proving in Lean 4*.
* **[21]** *Theorem Proving in Lean 4* (PDF Print).
* **[24]** Benjamin C. Pierce et al. — *Software Foundations*.
* **[36]** David Thrane Christiansen — *Functional Programming in Lean* — Next Steps.
* **[37]** *Rocq Books*.
