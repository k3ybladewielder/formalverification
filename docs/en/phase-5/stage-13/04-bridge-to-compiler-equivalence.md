# 04 — Bridge to Software: From Boolean Equality to Refinement

[Stage 13 Index](./README.md) | [Previous: 03 — Sequential Equivalence (SEC) & Tooling Boundaries](./03-sequential-equivalence-concepts.md) | [Next Stage: Stage 14 — Translation Validation & Verified Compilers →](../stage-14/README.md)

---

When moving from digital hardware circuit verification (CEC/SEC) to verifying optimizations in software compilers (such as GCC, Clang/LLVM, or `rustc`), a natural temptation arises: *"if I compile a program $P_{\text{src}}$ into an optimized version $P_{\text{tgt}}$, it suffices to prove with a miter that $P_{\text{tgt}} \Leftrightarrow P_{\text{src}}$ for all inputs, right?"* [4, 15].

**No!** If a verifier demands symmetric Boolean equality ($P_{\text{tgt}} \Leftrightarrow P_{\text{src}}$) over C code or LLVM IR compiled with `-O2`, nearly every legitimate optimization of a modern compiler will be falsely rejected as a bug [15, 16]! This module explains from scratch why that happens—stepping through the examples of `x * 2` turning into `x << 1` and `(x + 1) > x` turning into `1`—and builds the right mathematical notion for software: **asymmetric semantic refinement ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)** [15, 16].

---

## Concepts & Terminology

### 1. Compiler Optimizations and Observable Behavior
* ***Peephole Optimization*:** A local optimization where the compiler inspects a small window of consecutive instructions in the intermediate representation (IR) and replaces them with a shorter or faster sequence—for example, replacing `x * 2` with `x << 1` (*strength reduction*), simplifying `x - x` to `0`, or eliminating unreachable code [15, 16].
* **Intermediate Representation (IR / SSA):** The compiler's internal language situated between source code (C, Rust) and machine assembly. In **SSA (*Static Single Assignment*)** form, each virtual variable is defined in only one place, simplifying algebraic analyses.
* **Observable Behavior:** Unlike circuits with fixed physical pins, two programs do not need to execute the same number of instructions or store the same intermediate values on the stack; they need only agree on what is externally visible: return value, final observable memory, external / I/O calls, `volatile` accesses, and termination vs. divergence [15].

### 2. Undefined Behavior (UB), Non-Determinism, and Refinement
* **Undefined Behavior (UB):** A situation in which the language standard (C/C++ or LLVM IR) **imposes no rule whatsoever** on the result—for example, division by zero, out-of-bounds access, or *signed integer overflow* [15, 16]. When the source program triggers UB, the compiler has full license to assume that case never occurs and generate any behavior [15, 16].
* **Non-Determinism:** A situation in which the source program permits **more than one** valid behavior (for instance, reading an uninitialized variable marked `undef`, or pointers returned by `malloc`) [15, 16].
* **Semantic Refinement ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$):** An **asymmetric** relation requiring that every observable behavior possible for target program $P_{\text{tgt}}$ is also permitted by source program $P_{\text{src}}$ [15, 16]. The target may **reduce** non-deterministic choices and may **concretize** source UB cases, but it can **never** invent an impossible result or introduce new UB [15, 16].

---

## 1. Why `x * 2` $\rightsquigarrow$ `x << 1` Is NOT Simple Boolean Equality

Every programmer learns that multiplying an integer by 2 corresponds in binary to shifting all bits left by 1 position (`x << 1`). So why does verifying that replacement in C require much more care than building a 32-bit Boolean *miter*?

Consider these two C functions (ISO C99/C11 standard) using 32-bit signed `int` (`INT_MIN = -2147483648`, `INT_MAX = 2147483647`):

```c
int double_mul(int x) {
    return x * 2;
}

int double_shift(int x) {
    return x << 1;
}
```

Analyze what happens across **four** distinct ranges of input `x`:

| Range of `x` (32-bit signed) | Example | `x * 2` in C | `x << 1` in C99/C11 | Boolean Equality (`BitVec`) vs. Real C |
| :--- | :--- | :--- | :--- | :--- |
| **Safe positives** ($0 \le x \le 2^{30}-1$) | `x = 5` | `10` (Defined) | `10` (Defined) | Identical in bits and in C |
| **Positive *overflow*** ($x \ge 2^{30}$) | `x = INT_MAX` | **UB** (*signed overflow*) | **UB** (*signed overflow*) | In `BitVec(32)` both yield `-2`, yet in C the compiler may optimize assuming it never happens! |
| **Safe negatives** ($-2^{30} \le x < 0$) | **`x = -3`** | **`-6` (100% Defined!)** | **UB in C99/C11!** (left *shift* of negative!) | **Trap!** In `BitVec(32)` both yield `-6`, yet in C99/C11 semantics `(-3) << 1` introduces illegal UB! |
| **Negative *overflow*** ($x < -2^{30}$) | `x = INT_MIN` | **UB** | **UB** | In `BitVec(32)` both yield `0`, yet in C they are UB |

See the double contrast?
1. At the **C-level direction**, replacing `x * 2` with `x << 1` without checking the sign would introduce UB for `x = -3` (where `x * 2` was perfectly well-defined)!
2. At the **LLVM IR level**, where two's-complement bit shifting is bitwise defined, the compiler uses the **`nsw`** (*no signed wrap*) flag. If the source has `mul nsw i32 %x, 2` and the target has `shl i32 %x, 1` (without `nsw`), the target is more defined on *overflow* and **refines** the source; but if the source was `mul i32 %x, 2` (modular, without `nsw`) and the target added `shl nsw i32 %x, 1`, the target introduced deferred error where none existed!

### Second Classic Example: `(x + 1) > x` $\rightsquigarrow$ `1`
Now consider another classic `-O2` case [15, 16]:

```c
// Source program P_src
int greater_than_self(int x) {
    return (x + 1) > x;
}

// Target program P_tgt transformed by Clang/GCC -O2
int greater_than_self_opt(int x) {
    return 1;
}
```

If we test **strict Boolean equality** ($P_{\text{tgt}} \Leftrightarrow P_{\text{src}}$) as in a hardware *miter* [4]:
* For $x = \text{INT\_MAX}$ (`0x7fffffff`): in modular two's-complement arithmetic, `INT_MAX + 1` wraps to `INT_MIN` (`0x80000000`). So `(x + 1) > x` evaluates to **`0` (`false`)**, whereas $P_{\text{tgt}}$ returns **`1` (`true`)**!
* The *miter* would report counterexample $x = \text{INT\_MAX}$ and reject one of the most basic optimizations in GCC/Clang!

Why is `return 1` right? Because for $x = \text{INT\_MAX}$, `x + 1` on `int` triggers **signed overflow (UB)**—and whenever $P_{\text{src}}$ triggers UB, the compiler is allowed to return `1` [15, 16]. And why is the reverse transformation (`return 1` $\rightsquigarrow$ `return (x + 1) > x`) **ILLEGAL**? Because `return 1` was well-defined for `x = INT_MAX`, and the reverse step would introduce new UB!

**Core lesson:** Equivalence in hardware is **symmetric** ($P_n \Leftrightarrow P_0$); equivalence in compilers is **asymmetric**—a **refinement** relation [15, 16]:

$$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$$

---

## 2. Formalizing Semantic Refinement ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)

Denote by $\llbracket P \rrbracket(\sigma)$ the set of possible observable behaviors of program $P$ starting from initial state $\sigma$, including a special element $\text{UB}$ representing *"the program triggered Undefined Behavior, so any result is admitted"* [15, 16]:

$$P_{\text{tgt}} \sqsubseteq P_{\text{src}} \iff \forall \sigma: \quad \text{UB} \in \llbracket P_{\text{src}} \rrbracket(\sigma) \;\lor\; \Big( \text{UB} \notin \llbracket P_{\text{tgt}} \rrbracket(\sigma) \;\land\; \llbracket P_{\text{tgt}} \rrbracket(\sigma) \subseteq \llbracket P_{\text{src}} \rrbracket(\sigma) \Big)$$

> **How to read this in plain English:** "The optimized program $P_{\text{tgt}}$ refines the source program $P_{\text{src}}$ if and only if, for **every** possible input $\sigma$: **EITHER** the source program $P_{\text{src}}$ already triggered UB (in which case the compiler may do anything), **OR** the target $P_{\text{tgt}}$ does **not** trigger UB and every possible result of $P_{\text{tgt}}$ is contained within the results permitted by $P_{\text{src}}$."
> * **Concrete example:** For $\sigma = (x = 10)$ in `(x + 1) > x`, $P_{\text{src}}$ has no UB and returns $\{1\}$, so $P_{\text{tgt}}$ must return $\{1\}$ without UB. For $\sigma = (x = \text{INT\_MAX})$, $\text{UB} \in \llbracket P_{\text{src}} \rrbracket(\sigma)$, making the formula true even when $P_{\text{tgt}}$ returns $\{1\}$.

| Situation of $P_{\text{src}}(\sigma)$ | What $P_{\text{tgt}}(\sigma)$ may do to preserve $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Example |
| :--- | :--- | :--- |
| **1. $P_{\text{src}}$ triggers UB** | **Anything:** return a constant, abort, or keep UB | `(INT_MAX + 1) > INT_MAX` $\rightsquigarrow$ `1` |
| **2. $P_{\text{src}}$ is well-defined and non-deterministic** | UB-free and return a **non-empty subset** | `add i32 undef, 0` ($\mathbb{Z}_{2^{32}}$) $\rightsquigarrow$ `0` |
| **3. $P_{\text{src}}$ is well-defined and deterministic** ($v, M$) | UB-free, return **exactly** $v$ and same memory $M$ | `x * 2` (for $x = 5$) $\rightsquigarrow$ `10` |

```mermaid
flowchart TD
    In["Input State Sigma"] --> CheckSrc{"Does P_src(Sigma) trigger UB?"}
    CheckSrc -->|"Yes"| ValidUB["Refinement Satisfied: P_tgt may assume any value"]
    CheckSrc -->|"No (Well-Defined)"| CheckTgtUB{"Did P_tgt(Sigma) introduce new UB?"}
    CheckTgtUB -->|"Yes"| FailUB["MISCOMPILATION: P_tgt introduced illegal UB!"]
    CheckTgtUB -->|"No"| CheckVal{"P_tgt results / memory subset of P_src?"}
    CheckVal -->|"Yes"| ValidEq["Refinement Satisfied: Ptgt <= Psrc"]
    CheckVal -->|"No"| FailVal["MISCOMPILATION: Value or memory divergence!"]
```

---

## 3. Runnable Demonstration in Python + Z3: Symmetric Equality vs. Refinement

To see in practice why a symmetric hardware *miter* rejects real compiler optimizations, the script below compares `(x + 1) > x` vs. `1` (in 32-bit signed arithmetic) under **two** criteria in Z3:
1. **Symmetric Criterion (Hardware *Miter*):** requires `src_res == tgt_res` always $\to$ fails at `x = 2147483647` (`INT_MAX`)!
2. **Asymmetric Criterion (Refinement with UB):** requires `Implies(Not(src_ub), And(Not(tgt_ub), src_res == tgt_res))` $\to$ proves `UNSAT` (valid!), and also rejects the reverse transformation (`1` $\rightsquigarrow$ `(x + 1) > x`)!

```python
from z3 import BitVec, BitVecVal, BoolVal, And, Not, Implies, If, Solver, unsat, sat


def check_compiler_equiv():
    x = BitVec("x", 32)
    INT_MAX = BitVecVal(0x7FFFFFFF, 32)
    one = BitVecVal(1, 32)

    # P_src: (x + 1) > x in C (signed overflow when x == INT_MAX -> UB!)
    src_ub = (x == INT_MAX)
    src_res = If(x + one > x, BitVecVal(1, 32), BitVecVal(0, 32))

    # P_tgt: return 1 (never has UB)
    tgt_ub = BoolVal(False)
    tgt_res = one

    # 1. Symmetric Miter (Hardware): fails at INT_MAX!
    s_sym = Solver()
    s_sym.add(src_res != tgt_res)
    res_sym = s_sym.check()
    print("1. Symmetric Miter ((x+1)>x == 1):", res_sym, "| CEX:", s_sym.model() if res_sym == sat else "-")

    # 2. Refinement (P_tgt <= P_src): valid!
    s_ref = Solver()
    refinement_ok = Implies(Not(src_ub), And(Not(tgt_ub), src_res == tgt_res))
    s_ref.add(Not(refinement_ok))
    print("2. Refinement (1 <= (x+1)>x):", "UNSAT (Valid Optimization!)" if s_ref.check() == unsat else "SAT")

    # 3. Reverse (introducing (x+1)>x where before it was return 1): ILLEGAL!
    s_inv = Solver()
    inverse_ok = Implies(Not(tgt_ub), And(Not(src_ub), tgt_res == src_res))
    s_inv.add(Not(inverse_ok))
    res_inv = s_inv.check()
    print("3. Reverse ((x+1)>x <= 1):", res_inv, "| CEX:", s_inv.model() if res_inv == sat else "-")


if __name__ == "__main__":
    check_compiler_equiv()
```

Run it and observe the exact asymmetry: the direction `(x + 1) > x` $\rightsquigarrow$ `1` returns `UNSAT` (accepted), whereas the opposite direction returns `SAT` with `x = 2147483647` (rejected for introducing UB!).

> **Extra Experiment with `x * 2` vs. `x << 1`:** If you repeat this same script replacing `src_ub` with the *overflow* condition of `x * 2` (`Or(x > 0x3fffffff, x < -0x40000000)`) and `tgt_ub` with the C99 rule for `x << 1` (`Or(x < 0, x > 0x3fffffff)`), Z3 will immediately return **`SAT` with counterexample `x = -1`** (`tgt_ub = True`, `src_ub = False`)—proving that `x << 1` in C99 does not refine `x * 2` for negative numbers!
>
> **And in the opposite case (`x << 1` as source and `x * 2` as target)?** Then for `x = -1`, `src_ub` is already true in C99, so the target is allowed to return `-2`. Because for all non-negative values without *overflow* both give the same result, `x * 2` refines `x << 1`, while `x << 1` does **not** refine `x * 2`! This pair captures the exact meaning of an "asymmetric relation".

### Third Case: Null-Pointer Check Elimination After Dereference
Another famous effect of UB in C occurs when the programmer writes:
```c
int use_pointer(int *p) {
    int v = *p;              // Line 1: if p == NULL, this already triggers UB!
    if (p == NULL) return 0; // Line 2: check comes too late!
    return v;
}
```
A modern compiler removes all of Line 2 (`if (p == NULL) return 0;`). Why? Because if `p == NULL`, Line 1 already triggered **UB** ($\text{UB} \in \llbracket P_{\text{src}} \rrbracket(\text{NULL})$), so the compiler has no obligation whatsoever for `p == NULL`—and for `p != NULL`, Line 2 was never executed! This behavior can only be validated under **asymmetric semantic refinement** [15, 16].

---

## 4. Comparison Table: Hardware vs. Software

| Dimension | Hardware (CEC / STE / SEC) [4] | Compilers (CompCert / Alive2) [15, 16] |
| :--- | :--- | :--- |
| **Mathematical Relation** | Symmetric ($P_n \Leftrightarrow P_0$) or Bisimulation ($R$) | Asymmetric — **Refinement** ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) |
| **Value Domain** | Bits $\{0, 1\}$ and ternary abstraction $\{0, 1, X\}$ | Integers (`BitVec`), pointers, memory, `undef`, `poison`, UB |
| **Role of Indeterminacy** | `X` over-approximates ignored physical signals (monotonic) | `undef` / `poison` / UB model optimization permissions |
| **State and Memory** | Combinational or finite synchronous *flip-flops* | Stack, dynamic *heap*, pointer *aliasing* |
| **Cycles / Flow** | Unrolling by clock cycles | Bounded unrolling (*bounded* in Alive2) or simulation (CompCert) |
| **Automatic Oracle** | *Miter* $\to$ SAT / AIG *fraiging* | Refinement formula $\to$ SMT (Z3) in `alive-tv` |

---

## 5. Pitfalls in the Transition from Hardware to Software

1. **Modeling C Integers Only as `BitVec(32)` Without UB:** Ignoring UB makes valid optimizations (`(x + 1) > x` $\rightsquigarrow$ `1`) look like bugs and hides dangerous *miscompilations* in which the compiler hoists a division or pointer access outside an `if` [15, 16].
2. **Treating `undef` and `poison` like Kleene's `X`:** In hardware, `X` is always conservative and monotonic. In LLVM IR, `undef` and `poison` have specific rules for non-determinism and propagation deferred until observable points—mistakes in this distinction lie at the heart of **Stage 14** [15, 16].
3. **Forgetting Memory, *Aliasing*, and External Calls:** Unlike fixed wires on a chip, C functions receive pointers `int *p, int *q` that may point to the same address (*aliasing*). An optimization that reorders `*p = 1; return *q;` is valid only if it proves `p` and `q` never overlap (or under `restrict` constraints)—precisely what memory models in CompCert and Alive2 verify [15].

---

## Closing Deliverable for Stage 13 (Week 26)

To conclude Stage 13 before entering CompCert and Alive2 [4, 15]:
1. Write a **comparative technical note** (1–2 pages) contrasting:
   * A combinational example verified by a symmetric *miter* ($P_n \Leftrightarrow P_0$), explaining the role of `UNSAT` [4];
   * An example with ternary abstraction `{0, 1, X}` illustrating monotonicity and *X-pessimism* [4];
   * A software example (`x * 2` $\rightsquigarrow$ `x << 1` or `(x + 1) > x` $\rightsquigarrow$ `1`) demonstrating why refinement $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ is asymmetric and requires modeling UB explicitly [15, 16].
   * A table summarizing when an optimization is accepted vs. rejected in the formula $\text{UB} \in \llbracket P_{\text{src}} \rrbracket(\sigma) \lor (\dots)$ [15, 16].

---

## References

* **[4]** John Harrison, *Formal Verification* (Cambridge Notes — CEC, Symbolic Simulation, and Sequential Equivalence).
* **[15]** Nuno P. Lopes et al., *Alive2: Bounded Translation Validation for LLVM* (Refinement model $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$).
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides* (UB, `undef`, `poison`, and *miscompilations*).

---

## Navigation

* **Up:** [Stage 13 Index](./README.md)
* **Previous:** [03 — Sequential Equivalence (SEC) & Tooling Boundaries](./03-sequential-equivalence-concepts.md)
* **Next Stage:** [Stage 14: Translation Validation & Verified Compilers (Alive2 & CompCert) →](../stage-14/README.md)
