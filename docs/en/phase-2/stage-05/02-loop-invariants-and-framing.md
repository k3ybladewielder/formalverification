# 02 — Inductive Loop Invariants, Framing & Termination

[Stage Index](./README.md) | [Previous: 01 — Hoare Logic, Weakest Precondition & VCGen](./01-hoare-logic-and-wp-vcgen.md) | [Next: 03 — Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus & Creusot](./03-dafny-and-systems-verifiers.md)

---

Every beginner in deductive verification goes through the same frustration in week one: you write a completely bug-free `while` loop, run Dafny or Frama-C, and the verifier rejects it saying **`postcondition might not hold`**. You stare at the code thinking: *"But it's obvious that by the end of the loop the array is summed!"*

The reason for this rejection is simple: the SMT solver **does not execute** your loop—it suffers from **deliberate amnesia** about everything happening inside the loop, remembering **only** what you explicitly write in the `invariant` clause! Likewise, if you call `copy_array(src, dst, n)`, the verifier forgets everything it knew about `src` unless you declare a **frame axiom** (`modifies` / `assigns`) stating exactly which memory regions may change [5, 32, 35].

---

## Core Concepts & Terminology

* **Loop Invariant ($I$):** A logical formula evaluated **immediately before** testing the `while B` loop condition—so it must hold prior to iteration 1, after each iteration completes, and at the exact moment the loop exits.
* **The Three Invariant Obligations:** To prove postcondition $Q$ from pre-loop state $P$, $I$ must satisfy [32]:
  1. **Initialization (Base Case):** $P \longrightarrow I$ (holds before the loop starts).
  2. **Preservation (Inductive Step):** $\{I \land B\}\; \text{Body} \;\{I\}$ (if it held at the start of the iteration and entered the body, it still holds at the end of the iteration).
  3. **Utility (Exit):** $(I \land \neg B) \longrightarrow Q$ (when the loop terminates, $I$ together with the negated guard implies what we wanted to prove!).
* **Frame Axiom & *Framing* (`modifies` / `assigns`):** In formal verification, the **frame problem** is knowing what did *not* change after an action. `modifies` (Dafny) and `assigns` (ACSL/Frama-C) clauses explicitly list the fields or addresses a function or loop is allowed to mutate—guaranteeing by construction that **all remaining memory stays unchanged** (`x == old(x)`) [5, 35].
* ***Ghost* Variable (`ghost var` / `ghost function`):** A variable, parameter, or pure function that exists **solely to assist specification and proof** (e.g., tracking a reference sum or the original multiset of elements). During compilation to executable code, everything marked `ghost` is **completely erased**, with zero runtime overhead [33].
* **Termination Variant (`decreases` / `loop variant`):** An expression mapping the loop state into a **well-founded** set (typically integers $\ge 0$ or lexicographic tuples) that **strictly decreases** on every iteration, proving the program never enters an infinite loop [32, 33].
* **`fresh(p)`:** Predicate guaranteeing that object/array `p` was freshly allocated inside the current method—so it cannot *alias* any input parameter.

---

## 1. How to Build a Loop Invariant from Scratch (Two Systematic Techniques)

```mermaid
flowchart TD
    PRE["Pre-loop State (P)"] -->|"1. Initialization: P => I"| ENTRY{"Loop Guard B?"}
    ENTRY -->|"True (I AND B)"| BODY["Loop Body + Decreases shrinks?"]
    BODY -->|"2. Preservation: Body maintains I"| ENTRY
    ENTRY -->|"False (I AND NOT B)"| EXIT["3. Utility: (I AND NOT B) => Q"]
```

### Technique A — Weaken the Postcondition (Replace a Constant with a Variable)
Take the final postcondition $Q$ (which talks about the entire array `0..a.Length`) and replace the final bound `a.Length` with the running loop counter `i`!

**Complete example 1: finding the maximum value `m` of a non-empty array `a`** (`requires a.Length > 0`, `ensures forall k :: 0 <= k < a.Length ==> m >= a[k]` and `exists k :: 0 <= k < a.Length && m == a[k]`):

* **Attempt 1 (Classic mistake — invariant too weak):**
  ```dafny
  var m := a[0];
  var i := 1;
  while i < a.Length
    invariant 1 <= i <= a.Length
  {
    if a[i] > m { m := a[i]; }
    i := i + 1;
  }
  ```
  * Diagnosis: Passes Initialization (`1 <= 1 <= a.Length`) and Preservation, **but fails Utility**! On exit, Z3 only knows `i == a.Length`—it completely forgot what `m` is!
* **Attempt 2 (Applying Technique A — replace `a.Length` with `i`):**
  ```dafny
  invariant 1 <= i <= a.Length
  invariant forall k :: 0 <= k < i ==> m >= a[k]
  invariant exists k :: 0 <= k < i && m == a[k]
  ```
  * Checking the 3 obligations step by step:
    1. **Initialization (`i = 1`, `m = a[0]`):** for `0 <= k < 1`, the only index is `k = 0`, and `m == a[0] >= a[0]` $\implies$ **OK!**
    2. **Preservation (`i < a.Length`):** if `a[i] > m`, we set `m := a[i]` (`m` stays $\ge$ `a[0..i]` by transitivity and equals `a[i]`). Incrementing `i := i + 1` covers `0 <= k < i + 1` $\implies$ **OK!**
    3. **Utility (`!(i < a.Length)` + `i <= a.Length`):** forces `i == a.Length`, turning `0 <= k < i` into the exact postcondition `0 <= k < a.Length` $\implies$ **OK!**

### Technique B — Split the Processed Prefix from the Unprocessed Suffix
When an algorithm scans an array or writes a prefix while leaving the suffix untouched (or narrows from both ends `[0..lo)` and `[hi..n)`):
* **Complete example 2: Linear Search (`0..i` already checked, `i..n` remaining):**
  * Postcondition if the loop exits without finding `key`: `forall k :: 0 <= k < a.Length ==> a[k] != key`.
  * We split it: the **processed prefix** `0 <= k < i` does not contain `key` (`forall k :: 0 <= k < i ==> a[k] != key`), while the **remaining** slice `i <= k < a.Length` is yet to be checked!
  * Upon exit with `i == a.Length`, the remaining slice shrinks to length zero and the processed prefix becomes the entire array!

---

## 2. The *Framing* Problem: `modifies` (Dafny) vs. `assigns` + `\separated` (C/ACSL)

First consider a **Dafny** method that zeroes out an array `dst`:
```dafny
method ZeroArray(dst: array<int>)
  modifies dst // <--- FRAME AXIOM: only dst may change; no other object changes!
  ensures forall k :: 0 <= k < dst.Length ==> dst[k] == 0
```
If the caller has another array `src` with `src[0] == 42` and calls `ZeroArray(dst)` (with `src != dst`), thanks to `modifies dst`, Dafny **automatically preserves** `src[0] == 42` across the call! Without `modifies`, Dafny will not even let you write `dst[i] := 0`.

Now see the exact same scenario in **C with Frama-C / WP + ACSL** [35]:
```c
/*@
  requires n >= 0;
  requires \valid_read(src + (0..n-1)) && \valid(dst + (0..n-1));
  requires \separated(src + (0..n-1), dst + (0..n-1));
  assigns dst[0..n-1];
  ensures \forall integer k; 0 <= k < n ==> dst[k] == src[k];
*/
void copy_array(const int* src, int* dst, int n);
```
Why are both `assigns` and `\separated` vital in C [35]?
1. **Without `assigns dst[0..n-1];`:** The caller loses all guarantees over every global variable and every other array in the program (total *havoc*).
2. **Without `\separated(src + (0..n-1), dst + (0..n-1))`:** In C, `dst` could point to `src + 1`, causing the copy loop to overwrite `src[1]` before reading it! `\separated` forbids *aliasing* between the memory blocks.
3. **In Rust (Verus/Creusot):** `&mut [i32]` guarantees exclusive separation at compile time—eliminating `\valid` and `\separated` [5]!

---

## 3. Termination Variants (`decreases`) & *Ghost* Variables

To prove **total correctness** ($[P]\, S \,[Q]$), every loop needs a metric descending toward zero [33]:
* **Increasing loop:** `while i < a.Length decreases a.Length - i`.
* **Two-pointer loop:** `while lo < hi decreases hi - lo`.
* **Lexicographic tuples:** `decreases m, n` (either `m` shrinks, or `m` stays equal and `n` shrinks).
* **Frama-C / ACSL:** `/*@ loop variant n - i; */` [35].

And when we need to compare the final state against something the program does not store in memory (like a mathematical reference sum or a snapshot of original elements), we use **`ghost` variables and functions**—which guide the SMT solver and vanish at compile time!

---

## 4. Complete Dafny Example: `PrefixSums` with `ghost`, `fresh`, and `decreases`

```dafny
// Pure ghost function: exists solely to specify the mathematical sum (erased at runtime!)
ghost function Sum(s: seq<int>): int
{
  if |s| == 0 then 0 else Sum(s[..|s|-1]) + s[|s|-1]
}

method PrefixSums(a: array<int>) returns (p: array<int>)
  ensures p.Length == a.Length + 1
  ensures fresh(p) // Guarantees p was freshly allocated and does not alias a
  ensures forall k :: 0 <= k <= a.Length ==> p[k] == Sum(a[..k])
{
  p := new int[a.Length + 1];
  p[0] := 0;
  var i := 0;
  // Optional ghost variable illustrating proof-time-only tracking
  ghost var processed := [];

  while i < a.Length
    invariant 0 <= i <= a.Length
    invariant processed == a[..i]
    invariant forall k :: 0 <= k <= i ==> p[k] == Sum(a[..k])
    decreases a.Length - i
  {
    // Stepping stone: helps Z3 unfold Sum(a[..i+1]) from Sum(a[..i])
    assert a[..i+1][..i] == a[..i];
    p[i + 1] := p[i] + a[i];
    processed := processed + [a[i]];
    i := i + 1;
  }
}
```
Execution and expected output:
```bash
$ dafny verify prefix_sums.dfy
Dafny program verifier finished with 2 verified, 0 errors
```

---

## Common Pitfalls

1. **Forgetting bounds `0 <= i <= a.Length` in the invariant:** Without `0 <= i <= a.Length`, Dafny rejects `a[i]` inside the loop, and on exit `!(i < a.Length)` only gives `i >= a.Length` (not `i == a.Length`!).
2. **Omitting the loop counter in C/ACSL `loop assigns`:** Writing `loop assigns dst[0..n-1];` without `i` (`loop assigns i, dst[0..n-1];`) makes Frama-C/WP fail immediately [35].
3. **Ignoring the edge case `a.Length == 0`:** Every invariant must hold prior to iteration 1 and imply the postcondition even if the loop body executes 0 times.

---

## Lab Guide

1. Implement and verify `FindMax(a: array<int>)` and `PrefixSums(a: array<int>)` in **Dafny** with `fresh(p)` and `decreases` [33].
2. Deliberately break `FindMax` by removing first `0 <= i <= a.Length` and then `exists k`, observing the messages `loop invariant might not be maintained` vs. `postcondition might not hold`.
3. Implement `copy_array` in C with **ACSL** in **Frama-C/WP**, removing `assigns` and then `\separated` to observe exactly which obligations fail [35].

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
