# 02 — LLVM IR Semantics: UB, `undef`, `poison` & Refinement

[Stage 14 Index](./README.md) | [Previous: 01 — Certified Compilation: CompCert & CertiCoq Architecture](./01-certified-compilers-compcert-certicoq.md) | [Next: 03 — Alive2: Bounded Translation Validation in Practice](./03-alive2-bounded-translation-validation.md)

---

If you ask a modern compiler like LLVM where its hardest-to-find bugs (*miscompilations*) originate, the answer is rarely a wrong arithmetic formula. Most arise from the subtle interaction among three mechanisms in **LLVM IR**: **immediate Undefined Behavior (UB)**, nondeterministic values (**`undef`**), and deferred error values (**`poison`**) [15, 16, 52].

An algebraic rewrite that looks obvious on paper—such as replacing `select c, a, false` with `and c, a`, or replacing `2 * x` with `x + x`—can be **mathematically invalid** if it breaks the exact propagation rules of `undef` and `poison` [15, 16]. This module explains **LLVM IR in SSA form** from scratch and builds, line by line, the complete semantics that **Alive2** uses to catch these bugs [15, 16, 52].

---

## Concepts & Terminology

### 1. Fundamentals of LLVM IR and SSA
* **LLVM IR (*Intermediate Representation*):** Typed intermediate language used across the LLVM ecosystem (Clang for C/C++, `rustc` for Rust, Swift, Zig). It sits halfway between high-level languages and machine assembly, resembling a "portable assembly with unbounded virtual registers."
* **SSA Form (*Static Single Assignment*):** Structural property of LLVM IR in which **every virtual register (`%x`, `%r`, `%tmp`) is assigned a value in exactly one instruction in the program text**. We never write `%x = %x + 1`; we write `%x1 = add i32 %x0, 1`. When two paths of an `if/else` merge, a special **`phi`** instruction selects which register to use depending on the incoming basic block.
* **Integer Types (`i1`, `i32`, `i64`):** `i1` represents a 1-bit boolean (`true`/`1` or `false`/`0`); `i32` represents a 32-bit two's-complement word (with no signed vs. unsigned distinction in the type itself—the instruction defines signedness, e.g., signed `sdiv` vs. unsigned `udiv`).

### 2. The Three Levels of Undefinedness in LLVM IR + `freeze`
* **Immediate UB (*Immediate Undefined Behavior*):** An action whose execution voids all obligations on the behavior of the entire program (e.g., division by zero `sdiv i32 %x, 0`, loading/storing through a null or invalid pointer, or branching on `br i1 poison, ...`) [15, 16]. If $P_{\text{src}}$ reaches immediate UB, any $P_{\text{tgt}}$ is valid [15, 16].
* **`undef` (Independent Nondeterministic Value):** Models an arbitrary bit pattern of the given type (for example, the unknown contents of an uninitialized local variable on the stack). **Crucial pitfall:** the same register or `undef` constant **can yield a different number on each independent read**! [15, 16]
* **`poison` (Deferred Error Value):** Special value produced when an instruction violates an optimization flag (such as `nsw`, `nuw`, `exact`, or shift amount $\ge$ bit width) **without triggering immediate UB** [15, 16]. Instead of crashing the program on the spot, `poison` sits quietly in the virtual register and **travels** through arithmetic/logic operations until it reaches an observable side-effecting operation (such as `br`, division, or memory access), at which point it explodes into **immediate UB** [15, 16].
* **`freeze %x` (Value Freezing):** Instruction introduced into LLVM specifically to tame `undef` and `poison`. If `%x` is a normal integer `5`, `freeze %x` returns `5`; if `%x` is `poison` or `undef`, `freeze %x` picks **a single arbitrary concrete value** (e.g., `42`) and **locks** that value for all future reads of that register, eliminating `poison` and preventing inconsistent reads [15, 16].
* **Flags `nsw`, `nuw`, `exact`:**
  * `nsw` (*No Signed Wrap*): promises that the operation did not experience signed overflow; if it did, the result becomes **`poison`**.
  * `nuw` (*No Unsigned Wrap*): promises no unsigned overflow; if it occurs, the result becomes **`poison`**.
  * `exact`: in divisions (`sdiv exact`) or right shifts (`lshr exact`), promises zero remainder / only zero bits shifted out; if violated, the result becomes **`poison`**.

---

## 1. Step by Step: Immediate UB vs. `undef` vs. `poison` vs. `freeze`

To never confuse these four concepts again, examine the annotated examples below line by line.

### Example 1: Why `poison` Does NOT Cause Immediate UB (The Speculation / LICM Case)
Consider this C code inside a loop or conditional:

```c
int example_licm(int cond, int x) {
    int y = 0;
    if (cond) {
        y = x + 1; // in C, signed overflow here would be UB if cond != 0
    }
    return cond ? y : 0;
}
```

Below is the LLVM IR **after** the compiler optimizes using **speculative code motion (*LICM / Hoisting*)**, pulling the `add nsw` *above* the conditional branch `br` [16]:

```llvm
define i32 @example_spec(i1 %cond, i32 %x) {
entry:
  %inc = add nsw i32 %x, 1               ; Line 1: executes ALWAYS! If x = INT_MAX, %inc = poison (NOT UB!)
  br i1 %cond, label %then, label %else  ; Line 2: tests %cond (does NOT depend on %inc)
then:
  ret i32 %inc                           ; Line 3: if %cond = true, uses %inc (here x could not be INT_MAX in src)
else:
  ret i32 0                              ; Line 4: if %cond = false, %inc is DISCARDED! No UB!
}
```

Tracing two possible inputs step by step:
* **Input 1 (`%cond = true`, `%x = 10`):** Line 1 computes `%inc = 11`; Line 2 branches to `%then`; Line 3 returns `11`. Completely well-defined.
* **Input 2 (`%cond = false`, `%x = INT_MAX`):** In the original C code, `if (cond)` was false, so `x + 1` never executed (**zero UB!**). In the optimized LLVM IR, Line 1 *executes before the `if`* and computes `INT_MAX + 1` with `nsw`. If `add nsw` triggered **immediate UB**, the optimization would have invented UB where none existed! Because `add nsw` produces only **`poison`** (a silent deferred error inside `%inc`), Line 2 branches to `%else`, Line 4 returns `0`, and `poison` dies without ever touching `br`, `sdiv`, `store`, or `ret` [15, 16]!

### Example 2: The Danger of Multiple `undef` Reads (`2 * x` vs. `x + x` and `x ^ x` vs. `0`)
Look at these LLVM IR functions [15, 16]:

```llvm
; P_src: multiplies %x by 2
define i32 @mul2(i32 %x) {
  %r = mul i32 %x, 2               ; Reads %x ONCE and multiplies by 2 -> result ALWAYS EVEN!
  ret i32 %r
}

; P_tgt: attempts to "optimize" by turning multiplication into addition
define i32 @add_self(i32 %x) {
  %r = add i32 %x, %x              ; Reads %x TWICE!
  ret i32 %r
}
```

For any ordinary integer (`%x = 5`), both return `10`. Now pass **`%x = undef`**:
* In `@mul2(undef)`: `undef` is read a single time (say `3`), so `3 * 2 = 6`. **Every possible result is even!**
* In `@add_self(undef)`: because each use of `undef` is independent, the first read of `%x` can return `1` and the second read can return `2`! Result: `1 + 2 = 3` (**odd!**).
* Since `@add_self(undef)` can return `3` while `@mul2(undef)` can never return `3`, **`@add_self` does NOT refine `@mul2`**! (Conversely, the opposite transformation, `add %x, %x` $\rightsquigarrow$ `mul %x, 2`, **is valid**, since $\{\text{evens}\} \subseteq \mathbb{Z}_{2^{32}}$!)
* **The same applies to `xor i32 %x, %x` $\rightsquigarrow$ `0` vs. its reverse:** If `@src` returns `0` and `@tgt` computes `xor i32 %x, %x`, when `%x = undef` the first read can yield `0x00000001` and the second `0x00000002`, returning `3` instead of `0`!
* **How to fix it with `freeze`?** If we write `%xf = freeze i32 %x; %r = add i32 %xf, %xf`, `freeze` locks a single concrete value for `%xf` before the two reads, guaranteeing an always-even result (and `xor %xf, %xf` always `0`)!

### Example 3: When `poison` Travels Until It Becomes UB vs. `select` (and How `freeze` Saves It)
Compare two LLVM IR instructions over 1-bit booleans `i1`:

```llvm
; P_src: uses select (does not propagate poison from the unchosen branch)
define i1 @use_select(i1 %c, i1 %a) {
  %r = select i1 %c, i1 %a, i1 false  ; Line 1: if %c = false and %a = poison, returns false (clean!)
  ret i1 %r                           ; Line 2: returns false
}

; P_tgt_bug: attempts to simplify to bitwise AND
define i1 @use_and(i1 %c, i1 %a) {
  %r = and i1 %c, %a                  ; Line 1: if %c = false and %a = poison, returns POISON!
  ret i1 %r                           ; Line 2: returns poison (more poisonous than source!)
}

; P_tgt_ok: freezes %a before the AND
define i1 @use_and_freeze(i1 %c, i1 %a) {
  %af = freeze i1 %a                  ; Line 1: if %a = poison, locks to a fixed bit (0 or 1)
  %r = and i1 %c, %af                 ; Line 2: and false, (0 or 1) = false always!
  ret i1 %r                           ; Line 3: returns false (100% equivalent!)
}
```

Now imagine the caller executes `br i1 %r, label %A, label %B` immediately after calling this function:
* In `@use_select(false, poison)`: `%r` is `false`, so control branches cleanly to `%B`.
* In `@use_and(false, poison)`: `%r` is **`poison`**, so `br i1 poison` triggers **immediate UB** [15, 16]!
* In `@use_and_freeze(false, poison)`: `freeze` prevents `poison` from crossing `and`, guaranteeing `false` and preserving refinement $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$!

### Example 4: Final Practical Difference Between `undef` and `poison`
Suppose we want to optimize `select i1 %c, i32 %x, i32 undef` $\rightsquigarrow$ `%x` (i.e., *"if the `false` branch value was undefined, can I just return `%x` always?"*):
* If `%x` is `5` and `%c = false`, `undef` could have chosen `5` anyway—so it looks right!
* What if `%x = poison` and `%c = false`? Then `select false, poison, undef` returns **`undef`**, whereas returning `%x` directly yields **`poison`**! Because `poison` is *more undefined* than `undef`, **`poison` does NOT refine `undef`**! This subtle bug explains why the LLVM community spent years migrating away from `undef` toward `poison` + `freeze` [15, 16].

---

## 2. `poison` Propagation Flow & Complete Refinement Table

```mermaid
flowchart TD
    Op["Flag Violation (e.g., add nsw INT_MAX, 1)"] -->|"Produces"| Poison["poison value"]
    Poison -->|"Arithmetic / Bitwise / icmp (add, and, xor)"| Prop["Propagates poison to output"]
    Poison -->|"select cond, a, b instruction"| Sel{"Where is poison?"}
    Sel -->|"cond = poison"| Prop
    Sel -->|"cond = true, b = poison"| Clean["Returns a (does NOT propagate poison from b!)"]
    Poison -->|"freeze %x instruction"| Frozen["Freezes to arbitrary concrete bit (no poison)"]
    Poison -->|"Observable Sink (br, sdiv by 0/poison, store/load poison ptr)"| UB["Triggers Immediate UB"]
```

The table below summarizes the value and instruction refinement rules in Alive2's formal model [15, 16, 52]:

| Value / Case in $P_{\text{src}}$ | What Is Valid in $P_{\text{tgt}}$ ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)? | Why? |
| :--- | :--- | :--- |
| $v_{\text{src}} = \text{immediate UB}$ | **Anything** (concrete value, `undef`, `poison`, or UB) | UB in source gives the compiler full license |
| $v_{\text{src}} = \text{poison}$ | **Anything without new UB** (any integer, `undef`, or `poison`) | `poison` is the top element of value undefinedness |
| $v_{\text{src}} = \text{undef}$ | Any concrete integer (e.g., `0`, `42`) or `undef` (**NOT** `poison`!) | `poison` is *more undefined* than `undef`, so it does not refine `undef` |
| $v_{\text{src}} = 7$ (concrete) | **Exactly `7`** (and no new UB) | Defined values require exact equality |
| `add nsw` $\rightsquigarrow$ `add` | **Valid!** | Removes a `poison` case, making the target more defined |
| `add` $\rightsquigarrow$ `add nsw` | **Invalid!** (without proving no overflow) | Introduces `poison` where wraparound addition was previously defined |
| `select c, a, false` $\rightsquigarrow$ `and c, a` | **Invalid!** | When `c = false` and `a = poison`, `select` yields `false` whereas `and` yields `poison` |
| `select c, a, false` $\rightsquigarrow$ `and c, (freeze a)` | **Valid!** | `freeze` blocks `poison` leakage |

---

## 3. Alive2's Z3 Refinement Formula

In Alive2's SMT engine [15, 52], every $w$-bit integer value is encoded as a pair `(val, np)`:
* `val`: a `BitVec(w)` bit-vector (e.g., 32 bits);
* `np`: a boolean (*not poison*) that is `true` if the value is defined and `false` if it is `poison`.

In addition, each function accumulates a boolean condition `src_ub` and `tgt_ub` indicating whether execution reached any **immediate UB** instruction. Alive2 asks Z3 whether the following condition holds for **all** inputs $\vec{x}$, initial memory $M$, and nondeterministic choices [15, 52]:

$$\neg \text{src\_ub} \implies \Big( \neg \text{tgt\_ub} \;\land\; \text{mem\_eq}(M_{\text{src}}, M_{\text{tgt}}) \;\land\; \big(\text{src\_np} \implies (\text{tgt\_np} \land \text{src\_val} = \text{tgt\_val})\big) \Big)$$

> **How to read this in plain English:** "If the source function **did not** trigger immediate UB ($\neg \text{src\_ub}$), then: (1) the target function **also must not** trigger immediate UB ($\neg \text{tgt\_ub}$), **AND** (2) the observable final memories of both must match, **AND** (3) if the source output was **not** `poison` ($\text{src\_np}$), then the target output also must **not** be `poison` ($\text{tgt\_np}$) and both bit-vector values must be equal ($\text{src\_val} = \text{tgt\_val}$)."
> * **Concrete example:** In `@use_select` vs. `@use_and` with `%c = false, %a = poison`: $\text{src\_ub} = \text{false}$, $\text{src\_np} = \text{true}$ (since `select` returned `false`), but $\text{tgt\_np} = \text{false}$ (since `and` returned `poison`)! The implication fails, and Z3 flags the *miscompilation*!

### Python + Z3 Prototype of Alive2's `(val, np)` Encoding
To make this formula tangible, the short script below implements 1-bit `(val, np)` values in Z3 and directly reproduces the `select` $\rightsquigarrow$ `and` bug detection and its `freeze` fix:

```python
from z3 import Bool, And, Or, Not, Implies, If, Solver, unsat, sat

def verify_select_to_and(use_freeze=False):
    # Inputs %c and %a as 1-bit (val, np) pairs + free bit for freeze
    c_val, c_np = Bool("c_val"), Bool("c_np")
    a_val, a_np = Bool("a_val"), Bool("a_np")
    freeze_choice = Bool("freeze_choice")

    # P_src: select i1 %c, i1 %a, false
    # If %c is poison (not c_np), result is poison; if c_val=True, copies a; else (False, True)
    src_np = And(c_np, If(c_val, a_np, True))
    src_val = If(c_val, a_val, False)

    # P_tgt: and i1 %c, (%a or freeze(%a))
    if use_freeze:
        eff_a_val = If(a_np, a_val, freeze_choice)
        eff_a_np = True
    else:
        eff_a_val, eff_a_np = a_val, a_np

    # In LLVM IR, 'and' propagates poison from any operand!
    tgt_np = And(c_np, eff_a_np)
    tgt_val = And(c_val, eff_a_val)

    # Refinement: if src is not poison, tgt cannot be poison and values must match
    ref_ok = Implies(src_np, And(tgt_np, src_val == tgt_val))

    s = Solver()
    s.add(Not(ref_ok))
    res = s.check()
    print(f"use_freeze={use_freeze}:", "UNSAT (Valid!)" if res == unsat else f"SAT (Bug!): {s.model()}")

if __name__ == "__main__":
    verify_select_to_and(use_freeze=False)
    verify_select_to_and(use_freeze=True)
```

---

## 4. Common Pitfalls When Reading LLVM IR

1. **Assuming `add` Without Flags Has Overflow UB:** Unlike C, in LLVM IR `add i32 %a, %b` **without** `nsw`/`nuw` is always modular arithmetic (it wraps silently modulo $2^{32}$ without producing `poison` or UB). Only `nsw`/`nuw` create `poison`; by contrast, `sdiv` even without flags triggers **immediate UB** when the divisor is `0` or for `INT_MIN / -1` [15, 16].
2. **Forgetting That `ret poison` Does Not Trigger UB Alone, Yet Fails Refinement:** Returning `poison` is not immediate UB inside the function, but if the source function returned `0` (`src_np = true`) and the target returned `poison` (`tgt_np = false`), the target is rejected as *more poisonous than source*.
3. **Confusing `undef` Passed as an Argument vs. `freeze`:** Using the same variable `%x` twice in `xor i32 %x, %x` does not guarantee `0` if `%x` can be `undef`! In modern LLVM, `undef` is gradually being replaced by `poison` + `freeze` precisely to eliminate this historical source of bugs [15, 16].

---

## Lab (Week 27 — Part 1)

1. Write two small LLVM IR `.ll` files containing:
   * Pair A: `select i1 %c, i1 %a, i1 false` $\rightsquigarrow$ `and i1 %c, %a` (invalid due to `poison` leakage) [15, 16];
   * Pair B: `select i1 %c, i1 %a, i1 false` $\rightsquigarrow$ `%af = freeze i1 %a; and i1 %c, %af` (valid!).
2. Trace by hand in the formula $\neg \text{src\_ub} \implies (\dots)$ which assignment to `(%c, %a)` makes `src_np = true` and `tgt_np = false` in Pair A, and why `freeze` guarantees `tgt_np = true` in Pair B [15, 52].

---

## References

* **[15]** Nuno P. Lopes et al., *Alive2: Bounded Translation Validation for LLVM*.
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides* (`undef`, `poison`, UB, `freeze`, and refinement).
* **[52]** Nuno P. Lopes et al., *Alive2: Bounded translation validation for LLVM* (University of Lisbon publication).

---

## Navigation

* **Up:** [Stage 14 Index](./README.md)
* **Previous:** [01 — Certified Compilation: CompCert & CertiCoq Architecture](./01-certified-compilers-compcert-certicoq.md)
* **Next:** [03 — Alive2: Bounded Translation Validation in Practice](./03-alive2-bounded-translation-validation.md)
