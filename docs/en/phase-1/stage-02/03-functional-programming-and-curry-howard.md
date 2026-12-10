# 03 — Pure Functional Programming & Curry–Howard Isomorphism

[Stage Index](./README.md) | [Previous: 02 — Unification Algorithm & Most General Unifier (MGU)](./02-unification-and-mgu.md) | [Next: 04 — Practical Foundations in Lean 4 & Rocq](./04-lean4-and-rocq-foundations.md)

---

Suppose you wrote a function `sort(xs)` and want to prove it never drops or duplicates elements. In the traditional workflow, you write `sort` in C or Python, and then you must manually translate the function into another language inside an external logic tool—risking a mismatch between the logical model and the actual code!

Yet there is an approach used by tools such as **Lean 4** and **Rocq** where **the very same language** expresses both the executable algorithm and the mathematical proof [20, 24]! How can functions, tuples, and `match` literally be logical theorems? The key is the **Curry–Howard Isomorphism**: **Propositions are Types**, and **Proofs are pure, total Programs inhabiting those types** [20].

---

## Concepts & Terminology

* **Pure Function:** a function with no side effects (mutates no global variables, writes no files, performs no network I/O) that satisfies **referential transparency**: called with the same arguments, it always returns the same value and can be replaced by its result in any expression.
* **Total Function:** a pure function that **always terminates** in finitely many steps for *every* valid input of its type (no `while True`, no infinite recursion, no exceptions).
* **Inductive Type:** a type defined by listing all of its **constructors** (the only legal ways to build a value of that type). Example: `Nat` has two constructors: `zero` (zero) and `succ (k : Nat)` (the successor $k + 1$).
* **Structural Recursion:** a recursion discipline where every recursive call operates on a strictly smaller sub-piece extracted from a constructor (e.g., calling `f k` inside the `succ k` branch, or `f xs` inside `x :: xs`). Because every finite value has finite depth, structural recursion **always terminates**.
* **Exhaustive Coverage & Strict Positivity:** every `match` must cover **all** constructors of the type, and no inductive type may take itself in a negative position (such as `inductive Bad | mk : (Bad → False) → Bad`), preventing logical paradoxes.
* **Dependent Type:** a type parameterized by a concrete **value** (not merely by another type). Example: `Vec α n` is the type of lists of *exact* length `n : Nat`.
* **$\Pi$-Type (Dependent Product):** written `(x : A) → B x` in Lean or `forall x : A, B x` in Rocq. It is the type of functions whose return type `B x` depends on the input value `x`—corresponding to $\forall x : A.\, B(x)$ [20].
* **$\Sigma$-Type (Dependent Sum):** written `Σ x : A, B x` (or `{ x : A // B x }`). It is a dependent pair `⟨w, hw⟩` carrying a witness object `w : A` together with a proof `hw : B w`—corresponding to $\exists x : A.\, B(x)$ [20].

---

## 1. Why Are Purity and Totality Mandatory? (The Loop Paradox)

Before mapping logic to types, see what happens if we try to use an ordinary language (like Python, Java, or Haskell with unrestricted recursion) as a theorem prover:

```text
-- If a logical language allowed recursion without a termination proof:
def false_proof () : False :=
  false_proof ()   -- Never terminates, yet matches the return type "False"!
```

If the checker accepted `false_proof` as a valid value of type `False` ($\bot$, absurdity), every false claim in the universe (`1 == 2`, "no overflow exists") would become "provable"! Moreover, if variables could be mutated globally between line 1 and line 2 of a proof, a premise proved on line 1 could stop holding on line 2!

For this reason, the kernels of Lean 4 and Rocq strictly enforce [20, 24]:
1. **Immutability and Purity** (values never change);
2. **Termination Checking** (every recursion decreases structurally or by a well-founded measure);
3. **Exhaustive Coverage** (no `match` case may be left uncovered).

---

## 2. Building Curry–Howard from Scratch (Connective by Connective)

Think of it this way: **a proposition $P$ is a contract (a type); proving $P$ means constructing and handing the compiler a valid object whose type is $P$**. If it is impossible to fabricate any object of that type (the type is *empty*), the proposition is unprovable!

### 1. Implication ($A \rightarrow B$) = Function (`A → B`)
What proves *"if $A$, then $B$"?* A **function** that accepts any proof `ha : A` as input and produces a proof of `B` as output!
```lean
-- Modus Ponens: if you have (A -> B) and you have A, then you have B
def modus_ponens (A B : Prop) (f : A → B) (ha : A) : B :=
  f ha

-- Transitivity: if A -> B and B -> C, then A -> C (function composition!)
def impl_trans (A B C : Prop) (f : A → B) (g : B → C) : A → C :=
  fun ha => g (f ha)
```
**How to read this in plain English:** "To prove $A \rightarrow C$, assume we receive a proof `ha` of $A$; we apply `f` to obtain $B$, and apply `g` to return $C$."

### 2. Conjunction ($A \land B$) = Pair / Product (`And A B` or `Prod A B`)
To prove "$A$ **and** $B$", you deliver a **pair** `⟨ha, hb⟩` containing both proofs! And to *consume* a pair `h : A ∧ B`, you extract `h.left : A` or `h.right : B`:
```lean
-- Logical currying: prove (A ∧ B → C) → (A → B → C)
def curry_logic (A B C : Prop) (f : A ∧ B → C) : A → B → C :=
  fun ha hb => f ⟨ha, hb⟩
```
**Step-by-step trace of how the *type-checker* validates `curry_logic`:**
1. The target after receiving `f : A ∧ B → C` asks for a value of type `A → (B → C)`.
2. `fun ha => ...` introduces `ha : A`, reducing the target to `B → C`.
3. `fun hb => ...` introduces `hb : B`, reducing the target to `C`.
4. `⟨ha, hb⟩` constructs a pair of type `A ∧ B`; applying `f`, we obtain `C`. Type-checked!

In **Rocq**, the same idea uses `fun` and `conj` (`conj ha hb` instead of `⟨ha, hb⟩`):
```coq
Definition curry_logic (A B C : Prop) (f : A /\ B -> C) : A -> B -> C :=
  fun ha hb => f (conj ha hb).
```

### 3. Disjunction ($A \lor B$) = Sum Type / `Either` (`Or A B`)
To prove "$A$ **or** $B$", we choose one side and tag it: `Or.inl ha` (came from the left) or `Or.inr hb` (came from the right). To *use* a hypothesis `h : A ∨ B`, we `match` on both branches:
```lean
-- Commutativity of OR: given (A ∨ B), return (B ∨ A)
def or_swap (A B : Prop) (h : A ∨ B) : B ∨ A :=
  match h with
  | Or.inl ha => Or.inr ha   -- If A came from the left, place it on the right of (B ∨ A)
  | Or.inr hb => Or.inl hb   -- If B came from the right, place it on the left of (B ∨ A)
```

### 4. Truth ($\top$), Falsity ($\bot$), and Negation ($\neg A$)
* **$\top$ (`True` / `Unit`):** a type with **1 constructor** (`True.intro` / `()`). Always inhabited.
* **$\bot$ (`False` / `Empty`):** an `enum` with **0 constructors**! There is no way to build a `False` value out of thin air. However, if someone hands you an impossible `h : False`, `False.elim h` (or `match h with` with 0 branches!) yields any type `C` (*Ex Falso Quodlibet*).
* **Negation ($\neg A \triangleq A \rightarrow \text{False}$):** stating "not $A$" means providing a function that turns any supposed proof of $A$ into a contradiction `False`!
```lean
-- Non-contradiction: P ∧ ¬P → False
def absurd_pair (P : Prop) (h : P ∧ (P → False)) : False :=
  h.right h.left   -- Apply the function (P -> False) to the proof of P!
```

### 5. Quantifiers ($\forall$ and $\exists$) = $\Pi$ and $\Sigma$ Types
* **Universal ($\forall x : A, P(x)$) $\equiv$ $\Pi$-Type (`(x : A) → P x`):** a function that for *any* value `x : A` constructs a specific proof of `P x`.
* **Existential ($\exists x : A, P(x)$) $\equiv$ $\Sigma$-Type (`Σ x : A, P x` / `Exists`):** a pair containing the concrete **witness** `w` and the proof of `P w`. For example, to prove $\exists x : \mathbb{N}.\; x + 3 = 5$, we deliver the pair `⟨2, rfl⟩`!
  ```lean
  -- Concrete example of a Sigma Type (Constructive existential):
  def exists_solution : ∃ x : Nat, x + 3 = 5 := ⟨2, rfl⟩

  -- And to use an existential proof h : ∃ x, P x, we destructure the witness with match/let:
  def use_exists {α : Type} {P Q : α → Prop}
      (h : ∃ x, P x) (f : ∀ x, P x → ∃ y, Q y) : ∃ y, Q y :=
    let ⟨w, hw⟩ := h
    f w hw
  ```

| Mathematical Logic | Dependent Type Theory | Proof / Term Example |
| :--- | :--- | :--- |
| Proposition $P$ | Type $P$ (in `Prop` or `Type`) | Any well-typed term `h : P` |
| Truth ($\top$) / Falsity ($\bot$) | `True` (1 constructor) / `False` (0 constructors) | `True.intro` / 0-branch elimination |
| $A \rightarrow B$ and $\neg A$ | `A → B` and `A → False` | `fun ha => ...` |
| $A \land B$ and $A \lor B$ | `And A B` (pair) and `Or A B` (`Either`) | `⟨ha, hb⟩` and `Or.inl ha` / `Or.inr hb` |
| $\forall x : A, P(x)$ / $\exists x : A, P(x)$ | $\Pi$-type: `(x : A) → P x` / $\Sigma$-type: `⟨w, hw⟩` | Dependent function / Witness + proof pair |

### Constructive De Morgan Laws: What Holds Without Excluded Middle?
In classical logic, $\neg\neg A \rightarrow A$ (double negation) and $A \lor \neg A$ (excluded middle) are always accepted. In pure Curry–Howard (**constructive logic**), to inhabit `A ∨ (A → False)` you must deliver **either** an actual proof of `A` **or** an actual proof of `¬A`—nobody gets to "guess" which one holds for an open problem! See what is constructively provable with pure terms:
* **$\neg(A \lor B) \rightarrow (\neg A \land \neg B)$ (Valid!):** if assuming `A ∨ B` leads to `False`, then assuming just `A` (wrapping it in `Or.inl`) also leads to `False`, and similarly for `B`:
  ```lean
  def de_morgan_1 (A B : Prop) (h : (A ∨ B) → False) : (A → False) ∧ (B → False) :=
    ⟨fun ha => h (Or.inl ha), fun hb => h (Or.inr hb)⟩
  ```
* **$(\neg A \lor \neg B) \rightarrow \neg(A \land B)$ (Valid!):** if you know `A` is false or `B` is false, they can never be true together:
  ```lean
  def de_morgan_2 (A B : Prop) (h : (A → False) ∨ (B → False)) : (A ∧ B) → False :=
    fun ⟨ha, hb⟩ => match h with
      | Or.inl hna => hna ha
      | Or.inr hnb => hnb hb
  ```
* **Careful:** the converse $\neg(A \land B) \rightarrow (\neg A \lor \neg B)$ and double-negation elimination $\neg\neg A \rightarrow A$ have **no** pure constructive term (in Lean/Rocq, they require importing the classical axiom `Classical.em`!).

```mermaid
flowchart LR
    Code["Pure Functional Code + Inductive Types"] -->|"Same Type = Proposition"| Prop["Logical Theorem (Π, Σ, →, ∧, ∨)"]
    Proof["Total Function / Structural Recursion"] -->|"Type Checker (Kernel)"| Valid["Machine-Verified Mathematical Proof!"]
```

---

## 3. Dependent Types in Practice & Induction as Recursion

### Preventing Buffer Overflow at Compile Time (`Vec α n`)
In C or Python, an array carries only the pointer/data, and its size `n` floats around in a separate integer variable—one off-by-one bug is enough to read garbage memory or trigger an `IndexError` in production. In dependent type theory, we can define the type **`Vec α n`** of vectors of **exact length `n`**, indexed by a natural number:

```lean
-- Vec α n has only two constructors:
--   nil  : empty vector, of exact length 0
--   cons : prepends an element (a : α) onto a (Vec α k), yielding (Vec α (k + 1))
inductive Vec (α : Type) : Nat → Type where
  | nil  : Vec α 0
  | cons : {k : Nat} → α → Vec α k → Vec α (k + 1)

-- safeHead ONLY accepts vectors with length >= 1 (n + 1)!
def safeHead {α : Type} {n : Nat} : Vec α (n + 1) → α
  | Vec.cons x _ => x   -- The Vec.nil case is IMPOSSIBLE here; the compiler doesn't even ask for it!
```

If anyone tries to call `safeHead Vec.nil`, the code is **rejected at compile time** before any executable exists! No runtime `if (len == 0) throw ...` is needed.

### Mathematical Induction over Naturals = Dependent Recursion
How do we prove properties over **all** infinitely many natural numbers `Nat`? Under the Curry–Howard isomorphism, **mathematical induction is literally dependent structural recursion** [20, 24]! Compare side by side the recursive function that adds naturals and the inductive proof over `Nat`:

```lean
-- SIDE A: Ordinary recursive function adding two naturals (returns Nat)
def myAdd : Nat → Nat → Nat
  | 0, m => m
  | k + 1, m => (myAdd k m) + 1

-- SIDE B: Proof by induction (myAdd n 0 = n) is a dependent recursive function on n!
theorem myAdd_zero (n : Nat) : myAdd n 0 = n :=
  match n with
  | 0 => rfl                                -- Base Case: type (myAdd 0 0 = 0)
  | k + 1 =>                                -- Inductive Step:
      let ih : myAdd k 0 = k := myAdd_zero k -- Recursive call on k = Inductive Hypothesis!
      congrArg Nat.succ ih                   -- If (myAdd k 0 = k), then (myAdd k 0 + 1 = k + 1)
```

Look at `let ih := myAdd_zero k`: the "inductive hypothesis" from school mathematics is actually **just the recursive call of the proof on the smaller number `k`**! And because `k` is smaller than `k + 1`, the compiler knows the recursion terminates and validates the theorem for all infinitely many natural numbers [20, 24].

### Induction over Lists (`List α`) = Structural Recursion on `nil` and `cons`
The exact same principle extends to **any** inductive data structure (lists, binary trees, compiler ASTs)! Inspect a list-length function and the corresponding proof that `myLength (myAppend xs ys) = myLength xs + myLength ys`:

```lean
def myAppend {α : Type} : List α → List α → List α
  | [], ys => ys
  | x :: xs, ys => x :: myAppend xs ys

def myLength {α : Type} : List α → Nat
  | [] => 0
  | _ :: xs => myLength xs + 1

-- Pure functional proof (no tactics): same match [] / x :: xs structure!
theorem myLength_append {α : Type} (xs ys : List α) :
    myLength (myAppend xs ys) = myLength xs + myLength ys :=
  match xs with
  | [] =>
      -- myLength (myAppend [] ys) = myLength ys = 0 + myLength ys
      (Nat.zero_add (myLength ys)).symm
  | _ :: xs' =>
      -- Recursive call on tail xs' produces the inductive hypothesis ih!
      let ih := myLength_append xs' ys
      -- Add +1 to both sides and adjust arithmetic associativity
      Eq.trans (congrArg Nat.succ ih) (Nat.succ_add (myLength xs') (myLength ys)).symm
```

Writing these pure proof terms by hand shows exactly what happens "under the hood": there is no magic. However, manually fiddling with arithmetic details like `Nat.succ_add` and `.symm` gets tedious fast—which is why in **Module 04** we switch to **Tactic Mode** (`induction`, `simp`, `rw`), letting the proof assistant build those $\lambda$-terms for us automatically!

---

## Lab Guide

1. Write by hand (without tactics, using only `fun` functions and `⟨..., ...⟩` pairs) proof terms for:
   * `(A → B) → (B → C) → (A → C)`
   * `(A → B → C) → (A ∧ B → C)` *(uncurrying)*
   * `P ∨ Q → (P → R) → (Q → R) → R` *(disjunction elimination)*
2. Explain in one paragraph why `def loop : False := loop` would destroy the consistency of a proof assistant and how `match` with structural recursion prevents this issue.

---

## References

* **[20]** *Theorem Proving in Lean 4* (Chapters 2 & 3: *Dependent Type Theory* and *Propositions and Proofs*).
* **[24]** Benjamin C. Pierce et al. — *Software Foundations*, Vol. 1: *Logical Foundations*.
* **[36]** David Thrane Christiansen — *Functional Programming in Lean*.
