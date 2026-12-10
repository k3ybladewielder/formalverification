# 03 — Alive2: Bounded Translation Validation in Practice

[Stage 14 Index](./README.md) | [Previous: 02 — LLVM IR Semantics: UB, `undef`, `poison` & Refinement](./02-llvm-ir-ub-undef-poison.md) | [Next: 04 — Frontiers: GPU Kernels & LLM-Assisted Transpilations](./04-gpu-kernels-and-llm-transpilation.md)

---

We saw in Module `02` that the real semantics of LLVM IR (`UB`, `undef`, `poison`, `freeze`) are full of traps that easily deceive experienced C++ programmers. Unit testing cannot solve this because compiler bugs often surface only for a single corner-case combination (such as `%x = INT_MAX` or `%b = poison`) [15, 16].

Developed by Nuno Lopes, John Regehr, and collaborators, **Alive2** turns those formal semantics into a push-button automatic verifier [15, 16, 52]. Rather than proving all of LLVM's C++ code in Rocq, Alive2 performs **Bounded Translation Validation**: it reads the original function (`@src`) and the optimized one (`@tgt`), unrolls any loops up to a finite bound, encodes memory and refinement into **Z3**, and—within seconds—either proves the pair valid within the bound or prints the exact counterexample that breaks compilation [15, 16, 52].

---

## Concepts & Terminology

### 1. Alive2 Operating Modes
* **`alive-tv` (*Standalone Translation Validator*):** Command-line tool that takes two LLVM IR files (`src.ll` and `tgt.ll`), or a single `.ll` file containing functions `@src` and `@tgt`, and automatically checks $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ [15, 16].
* **`opt -tv` (`opt -load-pass-plugin=... -passes=tv`):** Loads Alive2 as a plugin inside LLVM's official optimizer (`opt`), intercepting each pass (such as `instcombine`, `gvn`, or the entire `-O2` pipeline) and validating `(before, after)` in real time [15].
* **`clang -tv`:** Integrated mode inside the Clang compiler (via wrapper or `-fpass-plugin`) to audit real compilations of C/C++ programs [15].

### 2. Bounded Scope & Memory Model
* **Bounded Unrolling:** Because checking equivalence for `for`/`while` loops with unbounded iterations is undecidable in general, Alive2 unrolls each loop a configurable finite number of times (flags `--src-unroll=N` and `--tgt-unroll=N`), analogous to *Bounded Model Checking* (Stage 9) [15, 52].
* **Alive2 Finite Memory Model:** Real optimizations eliminate redundant `load`/`store` instructions and promote pointers. To validate them, Alive2 models a finite set of logical memory blocks (globals, stack `alloca` allocations, and heap `malloc`), tracking **pointer provenance** (which block a pointer belongs to), block size, live/freed (`free`) state, alignment, and byte-by-byte contents in SMT arrays [15, 52].

---

## 1. How Alive2 Encodes Memory, Loops, and Refinement in Z3

When we run `alive-tv`, the engine translates the `@src` / `@tgt` pair into an SMT formula in four stages [15, 16, 52]:

```mermaid
flowchart LR
    IR["LLVM IR: @src and @tgt (.ll)"] --> Unroll["1. Bounded Loop Unrolling"]
    Unroll --> Sym["2. Encoding: (val, np) + UB + Memory Blocks"]
    Sym --> Ref["3. Refinement Negation: not(Ptgt <= Psrc)"]
    Ref --> Z3["4. SMT Solver (Z3)"]
    Z3 -->|"UNSAT"| OK["Transformation seems to be correct!"]
    Z3 -->|"SAT"| Bug["Counterexample: Inputs + Memory + poison / UB"]
```

1. **Bounded Unrolling:** If loops are present, Alive2 duplicates the loop body $k$ times and assumes that paths exceeding $k$ iterations are blocked by the boundary condition (they do not fail within bound $k$).
2. **Value & Finite Memory Encoding:** Each register becomes `(val, np)`. Each pointer becomes a pair `(bid, offset)` (memory block ID + offset), allowing Z3 to check precisely whether a `load`/`store` accessed out-of-bounds or after `free` (triggering `src_ub` / `tgt_ub`).
3. **Constructing the Refinement Formula:** Alive2 builds the formula we saw in Module `02`:

$$\Phi_{\text{ref}} \triangleq \neg \text{src\_ub} \implies \Big( \neg \text{tgt\_ub} \;\land\; \text{mem\_eq}(M_{\text{src}}, M_{\text{tgt}}) \;\land\; \big(\text{src\_np} \implies (\text{tgt\_np} \land \text{src\_val} = \text{tgt\_val})\big) \Big)$$

> **How to read this in plain English:** "For every input vector and initial memory state, if the source version does not trigger immediate UB, then the target version also does not trigger UB, leaves memory identical, and returns an equivalent value whenever the source was not `poison`."
> * **Concrete example:** If `@src` writes `5` at address `%p` and returns `5`, and `@tgt` eliminates the redundant load by returning `5` directly, `mem_eq` requires that `store 5` at `%p` still occurs in `@tgt`, and `src_val = tgt_val` confirms both return `5`.

4. **Negation for Z3 ($\neg \Phi_{\text{ref}}$):** Just like the *miter* circuit in Stage 13, Alive2 asks Z3 to satisfy **the negation** of $\Phi_{\text{ref}}$:
   * If **UNSAT**: no state breaks refinement within the bound $\to$ `Transformation seems to be correct!`
   * If **SAT**: Z3 found a concrete model refuting the optimization, and Alive2 translates that model back into readable LLVM IR values!

---

## 2. Four Complete `.ll` Files Executable in `alive-tv`

Below are **4 complete examples** ready to save as `.ll` files and run with `alive-tv`: 1 valid optimization and 3 classic *miscompilations* (including a `freeze` fix) [15, 16].

### Case 1: Valid Optimization (*Strength Reduction* with `nsw`)
Save as `valid_strength.ll`:

```llvm
; valid_strength.ll — Replacing (x * 2) with nsw by (x << 1) with nsw is valid
define i32 @src(i32 %x) {
  %r = mul nsw i32 %x, 2
  ret i32 %r
}

define i32 @tgt(i32 %x) {
  %r = shl nsw i32 %x, 1
  ret i32 %r
}
```

Execution and explained output:
```bash
alive-tv valid_strength.ll
```
```text
----------------------------------------
define i32 @src(i32 %x) {
  %r = mul nsw i32 %x, 2
  ret i32 %r
}
=>
define i32 @tgt(i32 %x) {
  %r = shl nsw i32 %x, 1
  ret i32 %r
}
Transformation seems to be correct!
```
**Why did it pass?** For every two's-complement `i32`, shifting left by 1 bit equals multiplying by 2, and the signed overflow cases (`x > INT_MAX/2` or `x < INT_MIN/2`) yield `poison` in **both** instructions.

---

### Case 2: *Miscompilation* via Unlawful `nsw` Introduction (`poison`)
Save as `check_nsw.ll`:

```llvm
; check_nsw.ll — Adding nsw where original code wrapped modulo 2^32 is illegal
define i32 @src(i32 %x) {
  %r = add i32 %x, 1
  ret i32 %r
}

define i32 @tgt(i32 %x) {
  %r = add nsw i32 %x, 1
  ret i32 %r
}
```

Execution and explained output:
```bash
alive-tv check_nsw.ll
```
```text
ERROR: Target is more poisonous than source

Example:
i32 %x = #x7fffffff (2147483647)

Source value: #x80000000 (-2147483648)
Target value: poison
```
**Understanding the output:** Z3 chose `%x = 0x7fffffff` (`INT_MAX`). In `@src`, `add` without `nsw` is modular and returns `INT_MIN` (`-2147483648`, `src_np = true`). In `@tgt`, `add nsw` suffers signed overflow and returns `poison` (`tgt_np = false`), violating refinement!

---

### Case 3: Classic *Miscompilation* Involving `select` and `and` (and Fix with `freeze`)
Save as `select_to_and.ll`:

```llvm
; select_to_and.ll — Real historical LLVM bug when simplifying select to and
define i1 @src(i1 %a, i1 %b) {
  %r = select i1 %a, i1 %b, i1 false
  ret i1 %r
}

define i1 @tgt(i1 %a, i1 %b) {
  %r = and i1 %a, %b
  ret i1 %r
}
```

Execution and explained output:
```bash
alive-tv select_to_and.ll
```
```text
ERROR: Target is more poisonous than source

Example:
i1 %a = #x0 (0)
i1 %b = poison

Source value: #x0 (0)
Target value: poison
```
**Understanding the output:** When `%a = 0 (false)` and `%b = poison`, `select` discards `%b` and returns `0`. By contrast, `and` propagates `poison` from `%b`, returning `poison`!
To fix it, create `select_to_and_fixed.ll` by freezing `%b` before `and`:

```llvm
; select_to_and_fixed.ll — Fix using freeze
define i1 @src(i1 %a, i1 %b) {
  %r = select i1 %a, i1 %b, i1 false
  ret i1 %r
}

define i1 @tgt(i1 %a, i1 %b) {
  %bf = freeze i1 %b
  %r = and i1 %a, %bf
  ret i1 %r
}
```
Running `alive-tv select_to_and_fixed.ll`, Z3 returns `Transformation seems to be correct!`.

---

### Case 4: *Miscompilation* via Speculative Division (Introducing Immediate UB)
Save as `hoist_div.ll`:

```llvm
; hoist_div.ll — Hoisting sdiv out of a conditional guard introduces immediate UB
define i32 @src(i1 %cond, i32 %a, i32 %b) {
entry:
  br i1 %cond, label %then, label %else
then:
  %d = sdiv i32 %a, %b
  ret i32 %d
else:
  ret i32 0
}

define i32 @tgt(i1 %cond, i32 %a, i32 %b) {
entry:
  %d = sdiv i32 %a, %b
  %r = select i1 %cond, i32 %d, i32 0
  ret i32 %r
}
```

Execution and explained output:
```bash
alive-tv hoist_div.ll
```
```text
ERROR: Target is more undefined than source

Example:
i1 %cond = #x0 (0)
i32 %a = #x00000000 (0)
i32 %b = #x00000000 (0)

Source value: #x00000000 (0)
Target value: UB triggered!
```
**Understanding the output:** With `%cond = 0` and `%b = 0`, `@src` branches to `%else` and returns `0` without ever dividing by zero (`src_ub = false`). Meanwhile, `@tgt` executes `sdiv i32 %a, 0` before `select`, triggering **immediate UB** (`tgt_ub = true`)!

---

## 3. Validating Real LLVM Passes: `opt -tv` and `clang -tv`

Beyond comparing hand-written `.ll` files, you can embed Alive2 directly inside LLVM's official tools (`opt` and `clang`) to audit real optimizations on C code [15]:

```bash
# 1. Compile C to LLVM IR without optimizations, BUT without blocking future passes (removes optnone)
clang -O0 -Xclang -disable-O0-optnone -emit-llvm -S example.c -o example.ll

# 2. Validate the InstCombine pass using Alive2's opt plugin
opt -load-pass-plugin=/path/to/tv.so -passes="tv<instcombine>" example.ll -o /dev/null

# 3. Validate every pass in a full -O2 pipeline and save failure reports
opt -load-pass-plugin=/path/to/tv.so -passes="default<O2>" -tv-report-dir=./reports example.ll -o example_opt.ll

# 4. Direct integration during Clang compilation (or clang-tv / clang -tv wrapper depending on build)
clang -O2 -fpass-plugin=/path/to/tv.so example.c -c -o example.o
```

Whenever any pass in the middle of `-O2` introduces a semantic divergence, the `tv.so` plugin captures the `(IR before pass, IR after pass)` pair, invokes Z3, and writes a reproducible `.ll` file into `./reports` for direct inspection in `alive-tv` [15].

---

## 4. Practical Pitfalls When Operating Alive2

1. **Forgetting the *Bounded* Nature of Loops:** When `alive-tv` returns `Transformation seems to be correct!` on a function with `for`/`while`, the proof holds only up to the default unrolling bound (e.g., 1 or a few iterations unless `--src-unroll`/`--tgt-unroll` are raised). A bug triggered only on the 10th iteration requires setting `--src-unroll=10 --tgt-unroll=10` [15, 52].
2. **Interpreting a Z3 Timeout as a Proof:** On 64-bit multiplications or large memory-heavy functions, Z3 may hit the timeout (`--smt-to=...`), causing `alive-tv` to print `Unknown / Timeout`. *Timeout* means **"I don't know,"** never proved equivalence!
3. **Compiling with `clang -O0` Without `-disable-O0-optnone`:** By default, `clang -O0` attaches the `optnone` attribute to functions in `.ll`. When you pass that file to `opt`, LLVM skips all optimizations and Alive2 only validates an identical copy from `@src` to `@tgt` [15].

---

## Lab (Weeks 27 and 28 — Part 1)

Following the Weeks 27 and 28 schedule [15, 16]:
1. **Running `alive-tv`:** Install/build Alive2 (or use an official Docker image) and run the four `.ll` cases above (`valid_strength.ll`, `check_nsw.ll`, `select_to_and.ll`, `select_to_and_fixed.ll`, `hoist_div.ll`), checking each Z3 counterexample [15, 16].
2. **Auditing C Passes with `opt -tv` / `clang -tv`:** Write two small C functions (bit manipulation with shifts and overflow-guarded addition), emit `.ll` with `-Xclang -disable-O0-optnone`, and validate `instcombine` and `-O2` using `tv.so` [15].
3. **Miscompilation Case Study:** Select at least 2 historical *miscompilations* from Lopes & Regehr's slides/paper [15, 16], reproduce them in `.ll`, and document the root cause and fix.

---

## References

* **[15]** Nuno P. Lopes, Juneyoung Lee, Chung-Kil Hur, Zhengyang Liu, John Regehr, *Alive2: Bounded Translation Validation for LLVM*.
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides* (`alive-tv` examples and real LLVM *miscompilations*).
* **[52]** Nuno P. Lopes et al., *Alive2: Bounded translation validation for LLVM* (University of Lisbon).

---

## Navigation

* **Up:** [Stage 14 Index](./README.md)
* **Previous:** [02 — LLVM IR Semantics: UB, `undef`, `poison` & Refinement](./02-llvm-ir-ub-undef-poison.md)
* **Next:** [04 — Frontiers: GPU Kernels & LLM-Assisted Transpilations](./04-gpu-kernels-and-llm-transpilation.md)
