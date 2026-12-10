# 03 — Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus & Creusot

[Stage Index](./README.md) | [Previous: 02 — Inductive Loop Invariants, Framing & Termination](./02-loop-invariants-and-framing.md) | [Next: 04 — Proof Engineering & Stabilization via Lemmas](./04-proof-stabilization-and-lemmas.md)

---

Although **Dafny**, **Frama-C/WP**, **Why3**, **KeY**, **Verus**, and **Creusot** share the same logical engine underneath (Hoare Logic + $wp$ + SMT), trying to verify a simple `swap` or search function in each reveals a dramatic difference: **the target language's memory model dictates half of your proof effort!** [5, 32, 33, 35].

In **Dafny**, integers never *overflow* and references follow clean rules with explicit *framing*. In **C (Frama-C/WP)**, two pointers can point to the same address (*aliasing*), an address can fall outside allocated memory (*dangling pointer*), and any addition can trigger Undefined Behavior (UB) via *signed overflow*! Meanwhile, in **Rust (Verus/Creusot)**, the compiler itself enforces exclusive ownership (`&mut`), eliminating dozens of manual memory annotations [5].

---

## Core Concepts & Terminology

* **Dafny:** A language designed end-to-end for deductive verification (K. Rustan M. Leino). It compiles code + contracts to **Boogie IR** $\to$ **Z3**, and transpiles executable code (stripping `ghost` parts) to C#, Go, Java, Python, or JS [5, 33].
* **Frama-C / WP & ACSL:** Open industrial platform for analyzing **real ISO C code**. Specifications live inside special comments `/*@ ... */` written in **ACSL** (*ANSI/ISO C Specification Language*). The **WP** *plugin* dispatches VCs via **Why3** to Alt-Ergo, Z3, and cvc5 [5, 35].
* **WP Memory Models (`Typed`, `Hoare`) & ACSL Predicates:**
  * `\valid(p)` / `\valid_read(p)`: pointer `p` points to legitimately allocated memory for writing/reading (neither `NULL` nor out of bounds).
  * `\separated(p, q)`: memory blocks pointed to by `p` and `q` are physically disjoint in RAM (zero *aliasing*).
  * `assigns`: list of modifiable locations (`assigns \nothing;` declares a pure function with no memory side effects) [35].
  * `-wp-rte`: enables automatic generation of proof obligations for **Runtime Errors (RTE)**—ensuring absence of *signed integer overflow*, division by zero, invalid *shifts*, and out-of-bounds access [11, 35].
* **Why3 & WhyML:** Intermediate multi-prover platform with its own functional/imperative language (**WhyML**). It sends the same VCs to multiple solvers in parallel (Z3, cvc5, Alt-Ergo, Vampire, E, and even Rocq/Isabelle) and serves as the *backend* for Frama-C/WP and Creusot [5].
* **KeY (Java + JML):** Verifier for **Java** with **JML** (*Java Modeling Language*) contracts, using Java Dynamic Logic to model objects, inheritance, and exceptions [5, 32].
* **Verus & Creusot (Rust):** Deductive verifiers for **Rust** that leverage `rustc`'s *ownership* and *borrowing* system to prove mutable-memory separation automatically [5].

---

## 1. Comparative Architecture of the *Auto-Active* Ecosystem

```mermaid
flowchart LR
    DAF["Dafny (.dfy)"] --> BOO["Boogie IR"] --> Z3A["Z3"]
    FC["C + ACSL (.c)"] --> WP["Frama-C / WP (Typed Heap + RTE)"] --> WHY["Why3 Multi-Prover"]
    CRE["Rust (.rs) - Creusot"] --> WHY
    WHYM["WhyML (.mlw)"] --> WHY
    WHY --> ALT["Alt-Ergo / Z3 / cvc5 / Vampire / Rocq"]
    VER["Rust (.rs) - Verus"] --> VIR["Verus IR (Ownership-aware)"] --> Z3B["Z3"]
    KEY["Java + JML (.java)"] --> DL["KeY (Java Dynamic Logic)"] --> SMT["Z3 / CVC / Taclets"]
```

| Tool | Target Language | Specification | Pointer / *Aliasing* Handling | Primary Engines |
| :--- | :--- | :--- | :--- | :--- |
| **Dafny** [5, 33] | Dafny (compiles to C#/Go/Py/JS) | Native (`requires`/`ensures`/`modifies`) | Managed references + `modifies`/`fresh` | Boogie $\to$ Z3 |
| **Frama-C / WP** [5, 35] | **ISO C** | **ACSL** (`/*@ ... */`) | Explicit: `\valid`, `\separated`, `assigns`, `-wp-rte` | Why3 $\to$ Alt-Ergo, Z3, cvc5 |
| **Why3** [5] | WhyML | Native (WhyML) | Controlled functional/mutable regions | Z3, cvc5, Alt-Ergo, Vampire, Rocq |
| **KeY** [5, 32] | **Java** | **JML** (`/*@ ... @*/`) | *Dynamic Frames* over Java *heap* | Rules/Taclets + Z3 |
| **Verus / Creusot** [5] | **Rust** | Rust attributes/macros | **By construction:** `&mut` forbids *aliasing* at compile time | Z3 (Verus) / Why3 (Creusot) |

---

## 2. Complete Dafny Example: Binary Search (Common Bugs vs. Fixed)

Let us see in practice what happens when we try to verify Binary Search in Dafny while making the two most common beginner mistakes, and then how to fix them [33].

### Version A — With Two Common Bugs (Rejected by Dafny!)
```dafny
predicate Sorted(a: array<int>)
  reads a
{
  forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
}

method BinarySearchBuggy(a: array<int>, key: int) returns (idx: int)
  requires Sorted(a)
  ensures 0 <= idx < a.Length ==> a[idx] == key
  ensures idx == -1 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var lo := 0;
  var hi := a.Length;
  while lo < hi
    invariant 0 <= lo <= hi <= a.Length
    // BUG 1: forgot to state that key is neither in [0..lo) nor in [hi..a.Length)!
  {
    var mid := (lo + hi) / 2;
    if a[mid] < key {
      lo := mid; // BUG 2 (off-by-one!): if hi = lo + 1, mid == lo -> infinite loop!
    } else if a[mid] > key {
      hi := mid;
    } else {
      return mid;
    }
  }
  return -1;
}
```
Dafny output when attempting to verify `BinarySearchBuggy`:
```text
binary_search_buggy.dfy(14,2): Error: cannot prove termination; try supplying a decreases clause
binary_search_buggy.dfy(27,2): Error: a postcondition could not be proved on this return path
binary_search_buggy.dfy(9,2): Related location: this is the postcondition that could not be proved
```
*Dafny caught two real bugs immediately:* (1) `lo := mid` without `+ 1` enters an **infinite loop** when `lo = 0, hi = 1` (`mid = 0`, so `hi - lo` never shrinks!); and (2) upon returning `-1`, without the invariant over discarded slices, Z3 cannot prove that `key` was absent from the array!

### Version B — Complete Verified Binary Search
```dafny
predicate Sorted(a: array<int>)
  reads a
{
  forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
}

method BinarySearch(a: array<int>, key: int) returns (idx: int)
  requires Sorted(a)
  ensures 0 <= idx < a.Length ==> a[idx] == key
  ensures idx == -1 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
  ensures idx >= 0 || idx == -1
{
  var lo := 0;
  var hi := a.Length;
  while lo < hi
    invariant 0 <= lo <= hi <= a.Length
    // Processed-slice technique: everything outside [lo..hi) is already ruled out!
    invariant forall k :: 0 <= k < lo || hi <= k < a.Length ==> a[k] != key
    decreases hi - lo
  {
    var mid := lo + (hi - lo) / 2;
    if a[mid] < key {
      // Because a is sorted and a[mid] < key, no k <= mid can equal key
      lo := mid + 1;
    } else if a[mid] > key {
      hi := mid;
    } else {
      return mid;
    }
  }
  return -1;
}
```
Execution and expected output:
```bash
$ dafny verify binary_search.dfy
Dafny program verifier finished with 2 verified, 0 errors
```

---

## 3. Complete C / ACSL Example with Frama-C WP (`\valid`, `\separated`, `assigns`, `-wp-rte`)

Now we bring verification to **real C**, where there is no *garbage collector* and no bounds-checked arrays [35]:

```c
#include <limits.h>

/*@
  requires \valid(a) && \valid(b);
  requires \separated(a, b);
  assigns *a, *b;
  ensures *a == \old(*b) && *b == \old(*a);
*/
void swap(int* a, int* b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

/*@
  requires n >= 0;
  requires \valid_read(arr + (0 .. n - 1));
  assigns \nothing;
  behavior found:
    assumes \exists integer k; 0 <= k < n && arr[k] == key;
    ensures 0 <= \result < n && arr[\result] == key;
  behavior not_found:
    assumes \forall integer k; 0 <= k < n ==> arr[k] != key;
    ensures \result == -1;
  complete behaviors;
  disjoint behaviors;
*/
int linear_search(const int* arr, int n, int key) {
    /*@
      loop invariant 0 <= i <= n;
      loop invariant \forall integer k; 0 <= k < i ==> arr[k] != key;
      loop assigns i;
      loop variant n - i;
    */
    for (int i = 0; i < n; i++) {
        if (arr[i] == key) {
            return i;
        }
    }
    return -1;
}
```

Running with `-wp-rte` (checks *signed overflow*, division by zero, and pointer validity!) [11, 35]:
```bash
$ frama-c -wp -wp-rte -wp-prover alt-ergo,z3 search_and_swap.c
[kernel] Parsing search_and_swap.c (with preprocessing)
[rte:annot] annotating function swap
[rte:annot] annotating function linear_search
[wp] 18 goals scheduled
[wp] Proved goals:   18 / 18
  Qed:               7
  Alt-Ergo:         11
```
*What does `Proved goals: 18 / 18` mean?* Both the functional contracts (`ensures`, `complete/disjoint behaviors`, invariants, `loop variant`) and **every** assertion injected by RTE (`i + 1 <= INT_MAX`, validity of `arr[i]`, `*a`, `*b`) were mathematically proved with no hidden assumptions!

---

## 4. Direct Comparison: C/ACSL vs. Rust (Verus and Creusot)

Look at the exact same `swap` function written in **Verus** (Rust) and **Creusot** (Rust) [5]:

```rust
// In Verus (Rust): no \valid and no \separated!
fn swap(a: &mut i32, b: &mut i32)
    ensures
        *a == *old(b),
        *b == *old(a),
{
    let tmp = *a;
    *a = *b;
    *b = tmp;
}
```
```rust
// In Creusot (Rust): uses prophecy values (final values ^a)
#[ensures(^a == *b && ^b == *a)]
fn swap(a: &mut i32, b: &mut i32) {
    let tmp = *a;
    *a = *b;
    *b = tmp;
}
```
**Compare with the C version above:**
* In C, we needed `\valid(a) && \valid(b)`, `\separated(a, b)`, and `assigns *a, *b;` (4 lines just for pointer hygiene!).
* In Rust, `&mut i32` guarantees at compile time that the pointers are valid, non-null, and **never point to the same address** (*aliasing* is impossible!). The function looks as clean as Dafny, yet compiles straight to native systems code with no *garbage collector* [5]!

---

## Common Pitfalls

1. **Forgetting `-wp-rte` in Frama-C/WP:** Without `-wp-rte`, WP optimistically assumes C arithmetic never *overflows* and pointers are safe wherever no explicit check exists—letting real *Undefined Behavior* slip through [11, 35]!
2. **Omitting `complete behaviors;` / `disjoint behaviors;` in ACSL:** Using `behavior` blocks without proving they cover all cases (`complete`) can leave a corner case completely unchecked.
3. **Omitting `\separated` when handling multiple pointers:** Even if `swap` using `tmp` looks harmless in isolation without `\separated`, any algorithm accepting two arrays (e.g., `merge(a, b, out)`) breaks immediately if `out` can overlap `a` or `b` [35].

---

## Lab Guide (Weeks 9 and 10)

1. **Week 9 (Dafny):** Verify `BinarySearch` (fixed version) and implement the 3-way partition algorithm (*Dutch National Flag*), proving region ordering and element preservation via `multiset(a[..]) == old(multiset(a[..]))` [33].
2. **Week 10 (Frama-C/WP + Comparison):**
   * Install **Frama-C** + Why3 + Alt-Ergo/Z3 [5, 35].
   * Verify in C with `-wp -wp-rte`: `swap`, `linear_search`, and a `reverse_array` function with exact `\separated` and `assigns` [35].
   * Port `swap` or `linear_search` to **Why3** (WhyML), **Verus/Creusot** (Rust), or **KeY** (Java/JML) and record how many lines of memory annotation were eliminated by the language's type system [5].

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[11]** A gentle introduction to C code verification using the Frama-C platform ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
