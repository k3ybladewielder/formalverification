# 03 — SMT-LIB Standard, Z3, cvc5 & Bitwuzla in Practice

[Stage Index](./README.md) | [Previous: 02 — DPLL(T) Architecture & Core SMT Theories](./02-dpll-t-and-smt-theories.md) | [Next: 04 — Quantifier Instantiation & Scaling Fragility](./04-quantifier-instantiation-and-stability.md)

---

In 2006, Joshua Bloch revealed a famous bug that survived for **nine years** in Java's standard library (`java.util.Arrays.binarySearch`) and in nearly every C textbook: the line computing the midpoint as `int mid = (lo + hi) / 2;`. In ordinary unit tests (on arrays of 10 or 10,000 elements), `lo + hi` never fails. Yet if an array has more than $2^{30}$ elements and `lo + hi` exceeds $2^{31} - 1$, the sum suffers **signed overflow** and turns negative—causing an out-of-bounds negative index at runtime!

Testing all $2^{64}$ `(lo, hi)` pairs manually is impossible. However, by writing 10 lines of **SMT-LIB v2** (or Python with **Z3/cvc5**), an SMT solver symbolically inspects **all $2^{64}$ cases at once** and spits out a concrete counterexample in under 10 milliseconds [1, 5].

---

## Core Concepts & Terminology

* **SMT-LIB v2 (`.smt2`):** The global standard textual language for talking to any SMT solver. It uses parenthesized prefix syntax (Lisp-style S-expressions): instead of `x + y <= 10`, we write `(<= (+ x y) 10)`.
* **Core SMT-LIB Commands:**
  * `(set-logic <L>)`: declares which theories will be used.
  * `(declare-const x Int)` / `(declare-fun f (Int) Int)`: declares constants or functions.
  * `(define-fun name (...) Type body)`: defines a reusable shortcut (macro).
  * `(assert <expr>)`: adds a constraint to the current context.
  * `(check-sat)`: asks whether an assignment exists satisfying all assertions (`sat`, `unsat`, or `unknown`).
  * `(get-model)` / `(get-unsat-core)`: extracts the counterexample (when `sat`) or the minimal conflicting subset of constraints (when `unsat`).
  * `(push)` / `(pop)`: creates and pops incremental scopes to test variations without losing learned state.
* **`QF_*` Logics (*Quantifier-Free*):** Prefixing with `QF_` guarantees to the solver that **no quantifiers** (`forall`/`exists`) appear, keeping search decidable:
  * `QF_LIA`: linear mathematical integers ($\mathbb{Z}$).
  * `QF_BV`: fixed-width bit-vectors.
  * `QF_ALIA` / `QF_ABV`: *arrays* combined with integers or bit-vectors.
* **Z3 (Microsoft Research):** General-purpose SMT solver and default *backend* of Dafny, Alive2, Rosette, and many industrial verifiers; provides a mature Python API (`z3-solver`) [5].
* **cvc5:** Successor to CVC4 (Stanford / UIowa), highly modular and a reference engine for *strings*, quantifiers, proof certificates, and SyGuS synthesis [5, 7].
* **Bitwuzla:** Specialized high-performance engine for *bit-vectors* (`BV`), *arrays* (`ABV`), and floating-point (`FP`), repeatedly leading those divisions at **SMT-COMP** [5].
* **Counterexample (`get-model`) vs. Unsatisfiable Core (`get-unsat-core`):** Because we verify properties by negating them, `sat` indicates a **bug found** (and `get-model` gives the exact failing test case!), whereas `unsat` indicates **property proved** (and `get-unsat-core` helps confirm there is no hidden contradiction in the assumptions).

---

## 1. The Golden Rule of SMT Verification

To prove that a precondition $P$ always guarantees a postcondition $Q$, we never ask whether $P \rightarrow Q$ is satisfiable (because that returns `sat` even when $P \rightarrow Q$ fails for other inputs!). Instead, we check whether the **negation** of the implication is impossible:

$$\text{Valid}(P \rightarrow Q) \;\iff\; \text{UNSAT}(P \land \neg Q)$$

* **How to read in plain English:** The rule "$P$ always implies $Q$" holds for all inputs if and only if there exists no input (`UNSAT`) where $P$ is true and $Q$ is false at the same time.
* **Concrete example:** We want to prove "if $x \ge 5$, then $x > 0$". We assert `x >= 5` **and** `NOT (x > 0)` (i.e., `x <= 0`). No number is both $\ge 5$ and $\le 0$ $\implies$ `unsat` $\implies$ rule proved!

```mermaid
flowchart LR
    SPEC["Property P -> Q"] -->|"Negate: assert P AND (NOT Q)"| SMT2["SMT-LIB Script (.smt2) / Python API"]
    SMT2 --> Z3["Z3"]
    SMT2 --> CVC5["cvc5"]
    SMT2 --> BW["Bitwuzla (BV / ABV / FP)"]
    Z3 & CVC5 & BW --> RES{"check-sat"}
    RES -->|"unsat"| PROOF["Property Proved (+ get-unsat-core)"]
    RES -->|"sat"| CEX["Bug Found! (get-model -> Counterexample)"]
    RES -->|"unknown"| UNK["Timeout / Undecidable Theory"]
```

---

## 2. Complete SMT-LIB v2 Scripts (`.smt2`) with Annotated Output

### Example A: Arithmetic Invariant in `QF_LIA`
We want to prove that if $x \ge 0$, $y \ge 0$, and $x + y \le 10$, then $2x + y \le 20$. We negate the conclusion in `arith_inv.smt2`:

```smt2
(set-logic QF_LIA)
(declare-const x Int)
(declare-const y Int)

; Hypotheses (P)
(assert (>= x 0))
(assert (>= y 0))
(assert (<= (+ x y) 10))

; Negation of conclusion (NOT Q): we want this to be impossible!
(assert (not (<= (+ (* 2 x) y) 20)))

(check-sat)
```

Execution and output across both engines:
```bash
$ z3 arith_inv.smt2
unsat

$ cvc5 --lang smt2 arith_inv.smt2
unsat
```
*Interpretation:* `unsat` proves mathematically that no pair of integers $(x, y) \in \mathbb{Z}^2$ satisfies the hypotheses while violating $2x + y \le 20$.

---

### Example B: Catching the Binary Search *Overflow* Bug (`QF_BV`)
Now we model 32-bit signed integers (`(_ BitVec 32)`). Note the `s` prefix in signed operators: `bvsle` (*signed less-or-equal*) and `bvsdiv` (*signed division*), because in two's complement `#x80000000` is negative ($-2^{31}$), whereas unsigned it would be positive ($+2^{31}$)!

Save as `binary_search_overflow.smt2`:

```smt2
(set-logic QF_BV)
(declare-const lo (_ BitVec 32))
(declare-const hi (_ BitVec 32))

; Precondition: 0 <= lo <= hi (SIGNED comparison: bvsle)
(assert (bvsle #x00000000 lo))
(assert (bvsle lo hi))

; Buggy formula: mid = (lo + hi) / 2
(define-fun mid_bug () (_ BitVec 32)
  (bvsdiv (bvadd lo hi) #x00000002))

; Negation of expected property: find a case where mid_bug leaves [lo, hi]
(assert (not (and (bvsle lo mid_bug) (bvsle mid_bug hi))))

(check-sat)
(get-model)
```

Running on **Z3**, **cvc5**, and **Bitwuzla**:
```bash
$ z3 binary_search_overflow.smt2
sat
(
  (define-fun hi () (_ BitVec 32) #x40000000)
  (define-fun lo () (_ BitVec 32) #x40000000)
)

$ bitwuzla binary_search_overflow.smt2
sat
(
  (define-fun lo () (_ BitVec 32) #b01000000000000000000000000000000)
  (define-fun hi () (_ BitVec 32) #b01000000000000000000000000000000)
)
```
*How to read the output:*
* `#x40000000` in hexadecimal is $2^{30} = 1\,073\,741\,824$.
* Both `lo` and `hi` were assigned $2^{30}$ (`0 <= lo <= hi` holds!).
* However, `bvadd lo hi` yields `#x80000000`, which in 32-bit two's complement is **$-2\,147\,483\,648$**. Divided by 2 (`bvsdiv`), `mid_bug` evaluates to `#xc0000000` (**$-1\,073\,741\,824$**), which is negative and violates `lo <= mid_bug`!
* If we replace `mid_bug` with the safe formula `(bvadd lo (bvsdiv (bvsub hi lo) #x00000002))`, Z3, cvc5, and Bitwuzla immediately return **`unsat`**—proving total safety over all $2^{64}$ `(lo, hi)` pairs [5].

---

### Example C: *Array* Preservation After Swap (`QF_ALIA`)
We model swapping elements at indices `i` and `j` of an *array* `a` and verify both that the values were swapped and that every other index `k` ($k \neq i, k \neq j$) remains untouched:

```smt2
(set-logic QF_ALIA)
(declare-const a (Array Int Int))
(declare-const i Int)
(declare-const j Int)
(declare-const k Int)

; Functional swap: a1 = store(a, i, a[j]); a_swapped = store(a1, j, a[i])
(define-fun a_swapped () (Array Int Int)
  (store (store a i (select a j)) j (select a i)))

; Negation of the 3 expected post-swap properties
(assert (not (and
  (= (select a_swapped i) (select a j))
  (= (select a_swapped j) (select a i))
  (=> (and (distinct k i) (distinct k j))
      (= (select a_swapped k) (select a k)))
)))

(check-sat)
```
Expected output in Z3 and cvc5:
```text
unsat
```
Even when `i = j`, the expression works cleanly (notice: the inner `store` writes `a[i]` at position `i` and the outer one writes the original `a[i]` read beforehand).

---

## 3. Complete Python Scripts: Z3 (`z3-solver`) and cvc5 (`cvc5`)

In verification engineering, we write Python query generators to integrate SMT into analysis pipelines. Below is a complete **Z3** script demonstrating: (1) model extraction and incremental solving with `push()`/`pop()`, and (2) diagnosing conflicting hypotheses with `unsat_core()` [5]:

```python
from z3 import (
    And, BitVec, BitVecVal, Int, Not, Solver, sat, unsat
)


def check_midpoint_safe() -> None:
    s = Solver()
    lo = BitVec("lo", 32)
    hi = BitVec("hi", 32)
    zero = BitVecVal(0, 32)
    two = BitVecVal(2, 32)

    # In Z3 Python, <= and / on BitVec are SIGNED by default!
    s.add(zero <= lo, lo <= hi)

    # 1. Test buggy formula: (lo + hi) / 2 inside an incremental scope
    mid_bug = (lo + hi) / two
    s.push()
    s.add(Not(And(lo <= mid_bug, mid_bug <= hi)))
    if s.check() == sat:
        m = s.model()
        print("BUG found in (lo + hi) / 2! Counterexample:")
        print(f"  lo = {m[lo].as_signed_long()}, hi = {m[hi].as_signed_long()}")
        print(f"  mid_bug = {m.eval(mid_bug).as_signed_long()}")
    s.pop()  # Pop only the bug check, preserving (0 <= lo <= hi)

    # 2. Test safe formula: lo + (hi - lo) / 2
    mid_safe = lo + (hi - lo) / two
    s.push()
    s.add(Not(And(lo <= mid_safe, mid_safe <= hi)))
    print("Safe formula lo + (hi - lo) / 2:", s.check())
    s.pop()


def diagnose_contradictory_spec() -> None:
    """Uses assert_and_track and unsat_core() to isolate impossible preconditions."""
    s = Solver()
    x, y = Int("x"), Int("y")

    s.assert_and_track(x > 10, "req_x_min")
    s.assert_and_track(y >= 0, "req_y_nonneg")
    s.assert_and_track(x + y < 5, "req_sum_bound")
    s.assert_and_track(y == 2 * x, "req_unused_relation")

    if s.check() == unsat:
        print("Inconsistent specification! Unsat core:", s.unsat_core())


if __name__ == "__main__":
    check_midpoint_safe()
    diagnose_contradictory_spec()
```

### Annotated Actual Output of the Z3 Script
```text
BUG found in (lo + hi) / 2! Counterexample:
  lo = 1073741824, hi = 1073741824
  mid_bug = -1073741824
Safe formula lo + (hi - lo) / 2: unsat
Inconsistent specification! Unsat core: [req_x_min, req_y_nonneg, req_sum_bound]
```
Notice that `req_unused_relation` (`y == 2 * x`) did **not** enter `unsat_core()`, because the first three constraints alone suffice to produce contradiction! This is vital so you never celebrate a vacuous `unsat` proof by accident.

### Equivalent in the **cvc5** Python API (`pip install cvc5`)
```python
import cvc5
from cvc5 import Kind

solver = cvc5.Solver()
solver.setLogic("QF_BV")
solver.setOption("produce-models", "true")

bv32 = solver.mkBitVectorSort(32)
lo = solver.mkConst(bv32, "lo")
hi = solver.mkConst(bv32, "hi")
zero = solver.mkBitVector(32, 0)
two = solver.mkBitVector(32, 2)

solver.assertFormula(solver.mkTerm(Kind.BITVECTOR_SLE, zero, lo))
solver.assertFormula(solver.mkTerm(Kind.BITVECTOR_SLE, lo, hi))

mid_bug = solver.mkTerm(Kind.BITVECTOR_SDIV, solver.mkTerm(Kind.BITVECTOR_ADD, lo, hi), two)
ok = solver.mkTerm(
    Kind.AND,
    solver.mkTerm(Kind.BITVECTOR_SLE, lo, mid_bug),
    solver.mkTerm(Kind.BITVECTOR_SLE, mid_bug, hi),
)
solver.assertFormula(solver.mkTerm(Kind.NOT, ok))

print("cvc5 result:", solver.checkSat())
print("lo =", solver.getValue(lo), "hi =", solver.getValue(hi))
```
Expected output in **cvc5**:
```text
cvc5 result: sat
lo = #b01000000000000000000000000000000 hi = #b01000000000000000000000000000000
```

---

## Common Pitfalls

1. **Mixing `signed` and `unsigned` operators in Bit-Vectors:** In SMT-LIB v2, the distinction is explicit (`bvsle`/`bvsdiv` vs. `bvule`/`bvudiv`). In Z3 Python, `<`, `<=`, `/`, `>>` over `BitVec` are **signed**; if you model `size_t` indices or memory addresses, you must explicitly use `ULT`, `ULE`, `UDiv`, and `LShR`!
2. **Proving by accident because preconditions are already `UNSAT`:** If your input assumptions include `x > 10` and `x < 5`, any negated property `Q` yields `unsat` (*Ex Falso Quodlibet*). Always run a prior check without `Not(Q)` to confirm the assumptions admit at least one valid state (`sat`).
3. **Forgetting `:produce-unsat-cores` in SMT-LIB:** On the command line, `get-unsat-core` requires `(set-option :produce-unsat-cores true)` at the top and labels `(! expr :named my_name)` on each assertion.
4. **Unnecessarily converting `BitVec` to `Int` (`bv2int`):** Mixing `BV` and `LIA` prevents pure Bitwuzla specialization and introduces nonlinear or exponential constraints between bits and integers.

---

## Lab Guide (Week 6 — Parts 1 & 2)

1. Install **Z3** (`z3` CLI + `pip install z3-solver`), **cvc5**, and **Bitwuzla** [5].
2. Run the three `.smt2` scripts (`QF_LIA`, `QF_BV`, `QF_ALIA`) on the corresponding engines and compare runtimes and output formats.
3. Modify the `QF_BV` script to test another classic C bug: for `int32_t x`, when is `abs(x) < 0`? (Hint: `INT_MIN = -2^31` has no positive opposite in 32 bits!)
4. In Python (`z3-solver`), model resource-allocation or access-control rules, use `solver.model()` to inspect failures, and use `assert_and_track` + `unsat_core()` to diagnose an injected contradiction [5].

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[7]** A Procedure for SyGuS Solution Fitting via Matching and Rewrite ([PDF](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Text](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
