# 04 — Practical Milestone: Verified Sorting & Data Structures

[Stage Index](./README.md) | [Previous: 03 — Tactics, Embedded Automation & ATP/SMT Bridges](./03-tactics-and-automation-bridges.md) | [Next Phase: Stage 07 — Transition Systems & Temporal Logics →](../../phase-3/stage-07/README.md)

---

Suppose you implement `sort(xs)` and formally prove `Sorted (sort xs)` ("the returned list is in non-decreasing order"). Your engineering lead reviews the code and uncovers a hilarious yet catastrophic flaw: a buggy function `def sort_fake (xs : List Nat) := []` **satisfies `Sorted []` 100%**!

To guarantee that a sorting algorithm actually works—without dropping elements, duplicating numbers, or inventing data—we need a **complete specification via two independent properties**: `Sorted` **and** `Permutation` [24]. This is the **Phase 2 Final Milestone (Week 12)**: delivering in **Lean 4** or **Rocq**, with zero `sorry` / `Admitted` and zero extra axioms, the complete formal proof of a sorting algorithm (*Insertion Sort* or *Merge Sort*) or a Binary Search Tree (BST) [24].

---

## Core Concepts & Terminology

* **Complete Sorting Specification (`Sorted` + `Permutation`):** For any `sort : List Nat → List Nat` and every input list `xs`:
  1. **Sortedness (`Sorted (sort xs)`):** Every consecutive pair is in non-decreasing order ($x \le y$).
  2. **Permutation (`Perm xs (sort xs)`):** The output contains the exact same elements with the exact same multiplicities (preserved multiset) as the input `xs` [24].
* **Inductive Predicate (`inductive` / `Inductive`):** Rather than defining "being sorted" via a Boolean function full of `if`s, we define the property by listing its logical construction rules (`nil`, `single`, `cons`). This unlocks **induction on the proof derivation** (*rule induction*), making cases far cleaner [20, 24].
* **Representation Invariant:** An internal structural property defining when a data structure is valid (for instance, in a BST, all keys in the left subtree are strictly smaller than the root and all keys in the right subtree are strictly larger), which must be assumed on entry and preserved on exit by every public operation [24].
* **Well-Founded Induction (`termination_by`):** Whereas *Insertion Sort* performs structural recursion on constructor `x :: xs` (always shortening by 1 element), divide-and-conquer algorithms like *Merge Sort* require proving termination via an explicit decreasing measure (`xs.length`).

---

## 1. Formal Anatomy of `Sorted` and `Perm` (In Plain English)

Following *Software Foundations Vol. 3: Verified Functional Algorithms* [24], we define `Sorted` with three rules:

$$\frac{}{\text{Sorted}([])} \qquad \frac{}{\text{Sorted}([x])} \qquad \frac{x \le y \qquad \text{Sorted}(y :: l)}{\text{Sorted}(x :: y :: l)}$$

* **How to read in plain English:**
  1. The empty list `[]` is sorted.
  2. Any single-element list `[x]` is sorted.
  3. If $x \le y$ **and** the tail `y :: l` is already sorted, prepending `x` (`x :: y :: l`) produces a sorted list.
* **Concrete example:** For `[1, 3, 5]`: `[5]` is `Sorted.single 5`; since $3 \le 5$, `[3, 5]` is `Sorted.cons`; since $1 \le 3$, `[1, 3, 5]` is `Sorted.cons`!

And we define `Perm` ($\approx$, "is a permutation of") with four rules:

$$\frac{}{[] \approx []} \qquad \frac{l_1 \approx l_2}{x :: l_1 \approx x :: l_2} \qquad \frac{}{x :: y :: l \approx y :: x :: l} \qquad \frac{l_1 \approx l_2 \quad l_2 \approx l_3}{l_1 \approx l_3}$$

* **How to read in plain English:**
  1. `[]` is a permutation of `[]`.
  2. If `l₁` is a permutation of `l₂`, prepending the same `x` to both preserves permutation (`skip`).
  3. Swapping the first two adjacent elements `x` and `y` preserves permutation (`swap`).
  4. Transitivity (`trans`): if `l₁ ≈ l₂` and `l₂ ≈ l₃`, then `l₁ ≈ l₃`.
* **Concrete example:** `[3, 1, 2]` $\approx$ `[1, 3, 2]` (by `swap` at the head) and `[1, 3, 2]` $\approx$ `[1, 2, 3]` (by `skip 1` followed by `swap 3 2`); hence by `trans`, `[3, 1, 2] ≈ [1, 2, 3]`!

```mermaid
flowchart LR
    IN["Input List xs"] --> SORT["Insertion Sort (insert + isort)"]
    SORT --> OUT["Output List (isort xs)"]
    OUT --> P1["Theorem 1: Sorted (isort xs)"]
    IN & OUT --> P2["Theorem 2: Perm xs (isort xs)"]
    P1 & P2 -->|"Zero sorry / Zero Admitted"| THM["Full Functional Correctness (isort_correct)"]
```

---

## 2. Step-by-Step Annotated Proof: *Insertion Sort* in Lean 4 (Zero `sorry`)

Below is the complete **self-contained** module in **Lean 4** (compiles directly with zero external packages!) [20]. Read the comments step by step—especially the critical case in `insert_sorted` where we must determine what `insert x (y :: z :: ys)` produces when `x > y`:

```lean
-- Inductive predicate: list sorted in non-decreasing order
inductive Sorted : List Nat → Prop where
  | nil : Sorted []
  | single (x : Nat) : Sorted [x]
  | cons {x y : Nat} {xs : List Nat} : x ≤ y → Sorted (y :: xs) → Sorted (x :: y :: xs)

-- Inductive permutation relation
inductive Perm : List Nat → List Nat → Prop where
  | nil : Perm [] []
  | skip (x : Nat) {l l' : List Nat} : Perm l l' → Perm (x :: l) (x :: l')
  | swap (x y : Nat) (l : List Nat) : Perm (x :: y :: l) (y :: x :: l)
  | trans {l₁ l₂ l₃ : List Nat} : Perm l₁ l₂ → Perm l₂ l₃ → Perm l₁ l₃

-- Basic lemma: every list is a permutation of itself (reflexivity)
theorem perm_refl (l : List Nat) : Perm l l := by
  induction l with
  | nil => exact Perm.nil
  | cons x xs ih => exact Perm.skip x ih

-- Pure implementation of Insertion Sort
def insert (x : Nat) : List Nat → List Nat
  | [] => [x]
  | y :: ys => if x ≤ y then x :: y :: ys else y :: insert x ys

def isort : List Nat → List Nat
  | [] => []
  | x :: xs => insert x (isort xs)

-- Lemma 1: Inserting x into an already-sorted list preserves sortedness
theorem insert_sorted (x : Nat) {xs : List Nat} (h : Sorted xs) :
    Sorted (insert x xs) := by
  -- Induction on the DERIVATION of Sorted (rule induction!)
  induction h with
  | nil =>
    -- insert x [] = [x], which is Sorted.single x
    exact Sorted.single x
  | single y =>
    simp [insert]
    split
    · next hxy => exact Sorted.cons hxy (Sorted.single y)        -- Case x <= y: [x, y]
    · next hxy =>
      have hyx : y ≤ x := Nat.le_of_not_ge hxy                  -- Case x > y: y <= x -> [y, x]
      exact Sorted.cons hyx (Sorted.single x)
  | @cons y z ys hyz hsorted ih =>
    simp [insert]
    split
    · next hxy =>
      -- x <= y and (y :: z :: ys) is already sorted -> x :: y :: z :: ys is sorted!
      exact Sorted.cons hxy (Sorted.cons hyz hsorted)
    · next hxy =>
      -- x > y: insert x recurses into (z :: ys), producing y :: insert x (z :: ys).
      -- We need to know the new head of insert x (z :: ys): is it x or z?
      have hyx : y ≤ x := Nat.le_of_not_ge hxy
      cases ys with
      | nil =>
        -- Here insert x [z] produces [x, z] (if x <= z) or [z, x] (if x > z)
        simp [insert] at ih ⊢
        split at ih <;> split
        · next hxz _ => exact Sorted.cons hyx ih     -- head is x, and we know y <= x
        · contradiction
        · contradiction
        · next _ _ => exact Sorted.cons hyz ih       -- head is z, and we know y <= z
      | cons w ws =>
        -- Here insert x (z :: w :: ws) produces (x :: ...) or (z :: ...), both with y <= head
        simp [insert] at ih ⊢
        split
        · exact Sorted.cons hyx ih
        · exact Sorted.cons hyz ih

-- Theorem 1: isort always returns a sorted list
theorem isort_sorted (xs : List Nat) : Sorted (isort xs) := by
  induction xs with
  | nil => exact Sorted.nil
  | cons x xs ih => exact insert_sorted x ih

-- Lemma 2: insert x xs is a permutation of (x :: xs)
theorem insert_perm (x : Nat) (xs : List Nat) : Perm (x :: xs) (insert x xs) := by
  induction xs with
  | nil => exact perm_refl [x]
  | cons y ys ih =>
    simp [insert]
    split
    · exact perm_refl (x :: y :: ys)                  -- If x <= y, nothing moved!
    · -- If x > y, swap x and y at the head and apply skip y with the IH!
      apply Perm.trans (Perm.swap x y ys)
      exact Perm.skip y ih

-- Theorem 2: isort always returns an exact permutation of the input
theorem isort_perm (xs : List Nat) : Perm xs (isort xs) := by
  induction xs with
  | nil => exact Perm.nil
  | cons x xs ih =>
    simp [isort]
    -- Step 1: x :: xs ~ x :: isort xs (via skip x ih)
    -- Step 2: x :: isort xs ~ insert x (isort xs) (via insert_perm)
    apply Perm.trans (Perm.skip x ih)
    exact insert_perm x (isort xs)

-- Final Milestone: Complete Joint Specification
theorem isort_correct (xs : List Nat) :
    Sorted (isort xs) ∧ Perm xs (isort xs) :=
  ⟨isort_sorted xs, isort_perm xs⟩

-- TCB Audit: must confirm zero sorryAx and zero custom axioms!
#print axioms isort_correct
```

Expected output when running `lean insertion_sort.lean`:
```text
'isort_correct' does not depend on any axioms
```

---

## 3. Complete Equivalent Proof in Rocq (*Software Foundations Vol. 3*)

In Rocq, using `Coq.Sorting.Permutation` and `lia` [24]:

```coq
Require Import Coq.Lists.List Coq.Sorting.Permutation Coq.Arith.PeanoNat Coq.micromega.Lia.
Import ListNotations.

Inductive sorted : list nat -> Prop :=
  | sorted_nil : sorted []
  | sorted_1 : forall x, sorted [x]
  | sorted_cons : forall x y l, x <= y -> sorted (y :: l) -> sorted (x :: y :: l).

Fixpoint insert (i : nat) (l : list nat) : list nat :=
  match l with
  | [] => [i]
  | h :: t => if i <=? h then i :: h :: t else h :: insert i t
  end.

Fixpoint sort (l : list nat) : list nat :=
  match l with
  | [] => []
  | h :: t => insert h (sort t)
  end.

Lemma insert_sorted : forall a l, sorted l -> sorted (insert a l).
Proof.
  intros a l H. induction H; simpl.
  - constructor.
  - destruct (Nat.leb_spec a x); constructor; try lia; constructor.
  - destruct (Nat.leb_spec a x).
    + constructor; [lia | constructor; assumption].
    + destruct l as [| z l']; simpl in *.
      * destruct (Nat.leb_spec a y); constructor; try lia; assumption.
      * destruct (Nat.leb_spec a y); constructor; try lia; assumption.
Qed.

Theorem sort_sorted : forall l, sorted (sort l).
Proof.
  induction l; simpl; [constructor | apply insert_sorted; assumption].
Qed.

Lemma insert_perm : forall x l, Permutation (x :: l) (insert x l).
Proof.
  intros x l. induction l as [| y ys IH]; simpl.
  - apply Permutation_refl.
  - destruct (x <=? y).
    + apply Permutation_refl.
    + eapply perm_trans; [apply perm_swap | apply perm_skip; exact IH].
Qed.

Theorem sort_perm : forall l, Permutation l (sort l).
Proof.
  induction l as [| x xs IH]; simpl.
  - apply Permutation_refl.
  - eapply perm_trans; [apply perm_skip; exact IH | apply insert_perm].
Qed.

Theorem insertion_sort_correct : forall l,
  sorted (sort l) /\ Permutation l (sort l).
Proof.
  intro l. split; [apply sort_sorted | apply sort_perm].
Qed.

Print Assumptions insertion_sort_correct.
(* Expected output: Closed under the global context *)
```

---

## 4. Alternative Milestone: Verified Binary Search Tree (BST)

If you opt for the **functional data structure** track (*SearchTree.v* in *Software Foundations Vol. 3* [24]):
1. Define `Tree V := leaf | node (left : Tree V) (k : Nat) (v : V) (right : Tree V)`.
2. Define the **representation invariant** `BST : Tree V → Prop`: every node `node l k v r` satisfies `ForallT (fun k' _ => k' < k) l`, `ForallT (fun k' _ => k < k') r`, `BST l`, and `BST r`.
3. Implement `lookup`, `insert`, and `elements` (*in-order* traversal).
4. Prove with zero `sorry`/`Admitted`:
   * `insert_BST`: `BST t → BST (insert k v t)`.
   * `lookup_insert_eq` and `lookup_insert_neq`: `BST t → lookup k (insert k v t) = some v` and preservation for `k' ≠ k`.
   * `elements_sorted`: `BST t → Sorted (keys (elements t))`.

---

## Common Pitfalls

1. **Proving only `Sorted` and forgetting `Permutation`:** Without `Perm`, a function that discards the entire input passes the proof [24]!
2. **Defining `Sorted` as a Boolean function `is_sorted : List Nat → Bool` too early:** In ITPs, inductive definitions (`nil`/`single`/`cons`) make induction on the derivation far cleaner than unfolding nested `if ... && ...` expressions inside proofs (though you can later prove `is_sorted xs = true ↔ Sorted xs` via Boolean reflection!).
3. **Leaving a hidden `sorry`/`Admitted` in a lemma:** The editor compiles with no red error, yet `#print axioms` flags `sorryAx`. Always audit the final file from the command line (`lean` or `coqc`).
4. **Attempting `Merge Sort` without `termination_by`:** Unlike *Insertion Sort*, `mergeSort` is not structurally recursive on tail `xs`—it requires defining a termination measure (`termination_by xs.length` in Lean 4) and proving that `split` strictly decreases length.

---

## Lab Guide (Week 12 — Phase 2 Final Milestone)

1. Complete with zero gaps (`sorry`/`Admitted`) and zero extra axioms [24]:
   * **Option A:** *Insertion Sort* (or *Merge Sort*) proving `Sorted` + `Permutation`.
   * **Option B:** Binary Search Tree (`BST`) proving `insert_BST`, `lookup_insert_eq/neq`, and `elements_sorted`.
2. Validate on the CLI (`lean insertion_sort.lean` / `lake build` or `coqc insertion_sort.v`), confirming a clean TCB via `#print axioms` / `Print Assumptions` [20, 24].
3. **Bridge to Phase 3:** Write a brief synthesis comparing the four layers of **Phase 2** (SAT/SMT $\to$ ATP $\to$ *Auto-Active* $\to$ ITP) and identify which classes of systems (asynchronous concurrent and distributed protocols) are better tackled automatically via **Model Checking** in **Phase 3 (Stage 07)** [1, 5].

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Book](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[24]** Software Foundations (Pierce et al.) ([Series](https://softwarefoundations.cis.upenn.edu/))
* **[36]** Next Steps - Functional Programming in Lean ([Book](https://lean-lang.org/functional_programming_in_lean/Next-Steps/))
* **[37]** Rocq Books ([List](https://rocq-prover.org/books))
