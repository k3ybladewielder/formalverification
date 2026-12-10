# 01 — Certified Compilation: CompCert & CertiCoq Architecture

[Stage 14 Index](./README.md) | [Next: 02 — LLVM IR Semantics: UB, `undef`, `poison` & Refinement](./02-llvm-ir-ub-undef-poison.md)

---

Imagine an aerospace team that used Frama-C/Eva and Rocq to mathematically prove that the C or functional code of a satellite's flight controller never divides by zero or overflows memory. Next, the team compiles that code with `gcc -O2` or `clang -O2` to generate the machine binary. An uncomfortable question arises: **if the compiler has a silent bug (*miscompilation*), all formal verification effort on the source code goes down the drain—because the final executable will do something different from the proved code!** [15, 16].

Because we do not want to require engineers to write a separate mathematical specification for the binary behavior of every program, we use equivalence checking: we prove that the compiled binary preserves the behavior of the source code ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) [15]. To guarantee this, computer science created two complementary strategies: **Certified Compilers** (**CompCert** and **CertiCoq**, proved once and for all in Rocq) and **Translation Validation** (**Alive2**, which automatically checks each individual compilation) [15].

---

## Concepts & Terminology

### 1. Assurance Strategies and Trusted Computing Base
* **Trusted Computing Base (TCB):** The minimal set of tools and assumptions that we are forced to trust without an internal mechanical proof. In an ordinary compiler, the entire compiler (millions of lines of C++) sits inside the TCB. Shrinking the TCB means removing the compiler from the list of things we must trust blindly.
* **Certified Compilation:** Strategy in which the compiler itself is programmed and mathematically proved inside an interactive proof assistant (such as **Rocq**, formerly called Coq) [15]. One proves, *once and for all*, the theorem: *"for any valid source program $P_{\text{src}}$ that has no Undefined Behavior, the target code $P_{\text{tgt}}$ produced by the compiler preserves all observable semantics of $P_{\text{src}}$"* [15].
* **Translation Validation:** Strategy in which the compiler remains written in unverified C++ (to preserve speed and dozens of aggressive optimizations), while each specific pair $(P_{\text{src}}, P_{\text{tgt}})$ produced during a compilation is checked *a posteriori* by an automatic SMT verifier (such as **Alive2**) [15].

### 2. CompCert, Intermediate Representations, and Simulation
* **CompCert:** Optimizing certified compiler for a broad subset of **ISO C99**, created and proved in **Coq/Rocq** by Xavier Leroy and colleagues [15].
* **CompCert Intermediate Representations (IRs):** A compiler does not jump directly from C to processor instructions (x86/ARM); it translates code step by step through intermediate languages progressively closer to hardware. In CompCert, the main stages are **Clight**, **Cminor**, and **RTL** (*Register Transfer Language*) before emitting **Assembly** [15].
* **Simulation Diagram (*Forward / Backward Simulation*):** Inductive mathematical technique used to prove that a pass $T_i$ between two languages ($L_i \rightsquigarrow L_{i+1}$) preserves behavior step by step without having to compare entire programs all at once [15].
* **CertiCoq:** Certified compiler in **Rocq** that translates pure functional programs written in **Gallina** (Rocq's own language) directly to **C** or **WebAssembly (Wasm)**, preserving proofs made in the proof assistant all the way down to executable code [15].

---

## 1. CompCert Staged Architecture (*Clight* $\to$ *Cminor* $\to$ *RTL* $\to$ *Assembly*)

Why does CompCert use roughly 20 small passes instead of proving "C equals x86" in one shot? Because reasoning simultaneously about complex C expressions, stack allocation, algebraic optimizations, and CPU registers in a single proof would be humanly impossible. Each intermediate language removes **one** layer of complexity at a time [15]:

```mermaid
flowchart LR
    C["ISO C99 (CompCert C)"] -->|"Removes expr. side effects"| Clight["Clight (Clean Typed C AST)"]
    Clight -->|"Stack layout and memory"| Cminor["Cminor (No C types, explicit memory)"]
    Cminor -->|"Converts trees to graphs"| RTL["RTL (CFG Graph + Pseudo-Registers)"]
    RTL -->|"CSE, ConstProp, DeadCode, RegAlloc"| LTL["LTL / Linear / Mach (Physical registers)"]
    LTL -->|"Final emission"| ASM["Assembly: x86 / ARM / RISC-V / PowerPC"]
```

Let us make this concrete with a small C snippet showing what happens at each stage:

```c
// Original C code (CompCert C)
int adjust(int x) {
    int y = 0;
    if (x > 0) {
        y = (x++) + 1;
    }
    return y;
}
```

1. **CompCert C $\to$ Clight:** In standard C, `(x++) + 1` mixes arithmetic with a hidden side effect (`x++`) and depends on subtle evaluation-order rules (*sequence points*). **Clight** rewrites this into a structured form where expressions are pure and side effects become explicit separate statements (`tmp = x; x = x + 1; y = tmp + 1`).
2. **Clight $\to$ Cminor:** **Cminor** strips high-level C types (`struct`, `union`, complex signatures) and converts any local variable whose address is taken (`&x`) into an explicit numerical offset inside the **stack frame** memory block. Expressions now operate directly on integer words, pointers, and explicit memory loads/stores.
3. **Cminor $\to$ RTL (*Register Transfer Language*):** Structured control flow (`if`, `while`) is lowered into a **Control-Flow Graph (CFG)** composed of numbered nodes with simple three-address instructions over unbounded virtual **pseudo-registers**:
   * Node `L1`: if `r1 > 0` go to `L2`, else go to `L3`;
   * Node `L2`: `r2 = r1 + 1` $\to$ go to `L4`;
   * Node `L3`: `r2 = 0` $\to$ go to `L4`;
   * Node `L4`: `return r2`.
   It is precisely on **RTL** that CompCert runs its classical optimizations: constant propagation, common subexpression elimination (CSE), dead-code elimination, and *inlining*.
4. **RTL $\to$ LTL / Linear / Mach $\to$ Assembly:** The unbounded pseudo-registers are mapped onto the processor's limited physical registers (e.g., `EAX`, `RBX` on x86—with *spilling* to the stack when more variables are live than physical registers), the graph is linearized into instruction sequences with conditional branches, and finally real **Assembly** is emitted for x86, ARM, RISC-V, or PowerPC [15].

### Why Is Each Arrow Proved Separately?
Because proving equivalence between `CompCert C` and `Clight` only requires reasoning about expression side effects (without worrying about x86 registers), whereas proving `RTL` $\to$ `LTL` only requires reasoning about register allocation (without worrying about C `if`/`while` syntax). By chaining ~20 small modular theorems through transitivity, CompCert delivers a complete end-to-end formal proof from C source to Assembly [15]!

| CompCert Stage / IR | What It Represents | Main Proved Transformation |
| :--- | :--- | :--- |
| **CompCert C** | Formalized subset of ISO C99 | Operational semantics with nondeterministic expression evaluation |
| **Clight** | C AST without side effects inside expressions | Splits embedded assignments (`x++`) into clear sequential statements |
| **Cminor** | Imperative language without C types | Converts `struct`s and address-taken variables into explicit stack offsets |
| **RTL** | Control-flow graph (CFG) + unbounded pseudo-registers | Where optimizations run (CSE, constant propagation, DCE, *inlining*) |
| **LTL / Linear / Mach** | Linear flow + real physical registers | Register allocation (*spilling*), call prologue/epilogue (ABI) |
| **Assembly** | Native x86, ARM, RISC-V, PowerPC instructions | Final emission maintaining end-to-end semantic preservation [15] |

### How CompCert Models Memory Across Stages (Bridge to Alive2)
A crucial design choice that makes CompCert so influential (and directly inspired Alive2's memory model in Module `03`) is its **block-based memory model**:
* Rather than treating RAM as one giant flat byte array, CompCert represents each allocation (global variable, stack array, or `malloc`) as a **separate logical block** identified by a pair `(block_id, offset)`.
* Pointers belonging to different blocks can never alias accidentally through integer address arithmetic, and writing outside `[0, block_size)` is undefined.
* During **Clight $\to$ Cminor**, only variables whose address is taken (`&x`) receive their own stack block; ordinary local variables remain in virtual pseudo-registers, dramatically reducing aliasing proof effort in subsequent passes!

---

## 2. Simulation Diagrams (*Forward* and *Backward Simulation*)

How do we prove in Rocq that each arrow $T_i : L_i \to L_{i+1}$ does not alter program behavior? CompCert uses **simulation diagrams** [15]—the compiler counterpart of **bisimulation** from Stage 13, Module `03`!

```mermaid
flowchart LR
    S0["Source State s_i"] -->|"Source step (trace t)"| S1["Next Source State s'_i"]
    S0 ---|"Invariant R(s_i, s_{i+1})"| T0["Target State s_{i+1}"]
    T0 -->|"0 or more target steps (same trace t)"| T1["Next Target State s'_{i+1}"]
    S1 ---|"Invariant R(s'_i, s'_{i+1})"| T1
```

Formally, we define a coupling invariant $\mathcal{R}(s_i, s_{i+1})$ relating a program state before the pass ($L_i$) and a program state after the pass ($L_{i+1}$):

$$\forall s_i, s'_i, s_{i+1}, t:\quad \Big( \mathcal{R}(s_i, s_{i+1}) \;\land\; s_i \xrightarrow{t}_{L_i} s'_i \Big) \implies \exists s'_{i+1}:\; \Big( s_{i+1} \xrightarrow{t}^*_{L_{i+1}} s'_{i+1} \;\land\; \mathcal{R}(s'_i, s'_{i+1}) \Big)$$

> **How to read this in plain English:** "Whenever states before and after the pass are aligned by invariant $\mathcal{R}$ and the source program takes a step producing external event $t$ (for example, an I/O call or silent step $\varepsilon$), the target program can take zero or more steps producing the **exact same** external event $t$ and ending in new states still aligned by $\mathcal{R}$!"
> * **Concrete example (Constant Propagation in RTL):** Suppose the pass replaced `x := 3; y := x + 2; return y` with `x := 3; y := 5; return y`.
>   * **Invariant $\mathcal{R}$:** *"register `x` in the target always holds `3`, all other live registers hold the same value as in the source, and memory matches"*.
>   * **Step 1 (`x := 3`):** Both store `3` in `x`; $\mathcal{R}$ continues to hold.
>   * **Step 2 (`y := x + 2` vs. `y := 5`):** In the source, `x` is `3` by $\mathcal{R}$, so `y` receives `3 + 2 = 5`; in the target, `y` receives `5` directly. Both states remain aligned by $\mathcal{R}$!
>   * **Step 3 (`return y`):** Both emit the observable return event `5`.

### *Forward* vs. *Backward Simulation* and *Trusted Computing Base* (TCB)
* **Forward Simulation:** Given a step of the **source** $P_{\text{src}}$, there exists a matching move in the **target** $P_{\text{tgt}}$ (diagram above). It is much more natural to prove manually in Rocq because the proof follows the structure of the source semantics.
* **Backward Simulation:** Given any possible step of the **target** $P_{\text{tgt}}$, either the source hits UB or the source can reproduce it. That is precisely the definition of **semantic refinement ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)**! CompCert proves a general theorem in Rocq showing that because the target language (assembly) is deterministic and the source has no UB, every *forward simulation* automatically converts into a *backward simulation* [15].
* **Beware Silent Loops (*Stuttering*):** When an optimization deletes dead code and the target takes **0 steps** ($s_{i+1} = s'_{i+1}$), you must supply a well-founded decreasing measure ($\mu(s'_i) < \mu(s_i)$) to prevent infinitely many source steps from being mapped to zero target steps—ensuring loops are neither destroyed nor invented!
* **What Still Remains in CompCert's TCB?** Even in a certified compiler, there is no "zero trust": we still trust the formalization of C semantics and target ISA (x86/ARM) written in Rocq, Rocq's small proof-checking kernel, and the external *assembler*/*linker* that convert textual assembly into an executable ELF binary.

### Step-by-Step Simulation Diagram with *Stuttering* (Dead Code)
Consider a Dead Code Elimination (DCE) pass:
* **Source ($P_{\text{src}}$):** `(1) x := 10;` $\to$ `(2) tmp := x + 5;` $\to$ `(3) return x;`
* **Target ($P_{\text{tgt}}$):** `(1) x := 10;` $\to$ `(2) return x;`

Here `tmp` is never read. We define coupling invariant $\mathcal{R}(s_{\text{src}}, s_{\text{tgt}})$ as: *"variable `x` and the relevant program counter match (ignoring `tmp`)"*, and measure $\mu$ as the number of remaining source instructions.
1. At step `(1) x := 10`, source and target both take 1 step, set `x = 10`, and preserve $\mathcal{R}$.
2. At source step `(2) tmp := x + 5`, the target takes **0 steps** (*stuttering*!). $\mathcal{R}$ remains valid because $\mathcal{R}$ ignores `tmp`, and $\mu$ drops from `2` to `1`—proving the target cannot stall forever!
3. At step `(3) return x`, both emit the observable return value `10`.

> [!NOTE]
> **Hybrid Strategy Inside CompCert Itself:** Even inside CompCert, some algorithms (such as graph-coloring register allocation or *instruction scheduling*) are easy to implement quickly in OCaml, yet very laborious to prove directly in Rocq. For those, CompCert itself uses internal *translation validation*: the OCaml algorithm proposes an allocation, and a small certified verifier in Rocq checks whether that specific allocation preserves live variables before accepting it!

---

## 3. CertiCoq: Carrying Gallina Proofs All the Way to C and WebAssembly

While CompCert focuses on imperative **C** code, engineers who develop systems or algorithms proved directly in **Rocq** (Stage 6) face another bottleneck: Rocq's standard extraction to OCaml or Haskell **is not formally verified** and still depends on the unverified runtime and garbage collector of those languages [15].

**CertiCoq** solves this problem by building a certified compiler in Rocq for functional programs written in **Gallina** [15]:

```mermaid
flowchart LR
    Gallina["Gallina (Code + Proofs in Rocq)"] -->|"MetaRocq Reification"| AST["Formalized AST in Rocq"]
    AST -->|"Erasure"| Clean["Removes Dependent Types and Proofs"]
    Clean -->|"ANF / CPS + Closure Conversion"| Low["Low-Level Functional IR + Certified GC"]
    Low -->|"Codegen"| Out["C (compilable by CompCert) or WebAssembly (Wasm)"]
```

1. **Reification (via MetaRocq):** Converts Gallina terms (for instance, a recursive function `sum_list : list nat -> nat` together with a proof that it preserves an invariant) into a formalized syntax tree inside Rocq itself.
2. **Erasure:** Strips dependent types and proof terms that exist only for static checking and do not affect runtime computation (e.g., proofs that an index is in bounds vanish from compiled code).
3. **ANF/CPS Transformations & *Closure Conversion*:** Lowers higher-order functions (`map`, `fold`), pattern matching, and recursion into explicit low-level representations with certified garbage-collection support.
4. **C or WebAssembly Codegen:** Emits **C** code (which can even be fed into CompCert to produce end-to-end certified Assembly!) or **WebAssembly (Wasm)** executable in browsers/sandboxed runtimes with a semantic preservation theorem proved in Rocq [15].

Thus, combining **Rocq + CertiCoq + CompCert**, a theorem proved about a functional data structure in Gallina traverses the entire compilation chain down to x86/ARM machine code without relying on unverified OCaml/Haskell compilers!

### Flow Comparison: Traditional Extraction vs. CertiCoq + CompCert
| Pipeline Stage | Standard Rocq Flow | Certified Flow (**CertiCoq + CompCert**) [15] |
| :--- | :--- | :--- |
| **Logic Proof** | Checked by Rocq's kernel | Checked by Rocq's kernel |
| **Gallina Translation** | Unverified extraction to OCaml/Haskell | **CertiCoq** (proved in Rocq down to C) |
| **Native Compilation** | `ocamlopt` / GHC (unverified) | **CompCert** (proved in Rocq down to x86/ARM) |
| **Runtime / GC** | Complex OCaml/Haskell runtime | Certified garbage collector + minimal C code |

Notice that in the standard flow, a bug in the extractor or OCaml compiler could still compromise the property proved in Gallina; in the **CertiCoq + CompCert** chain, every stage carries a formal proof linked by composition [15].

---

## 4. Why a Traditional Compiler Like LLVM Needs Alive2 (and Cannot Be Rewritten in Rocq)

Given CompCert's elegance, an obvious question arises: **why not rewrite all of LLVM in Rocq and eliminate compiler bugs forever?** There are four decisive practical reasons [15]:

1. **Scale and Velocity of Evolution:** LLVM consists of tens of millions of lines of C++, hundreds of optimization passes (`InstCombine`, `GVN`, `LoopVectorize`, etc.), and receives hundreds of commits per week. Proving a single new pass in Rocq can take months of doctoral-level effort; industry cannot wait months for each new vectorization optimization targeting a new CPU generation.
2. **Multiple Languages and Architectures:** CompCert compiles a clean subset of ISO C99. LLVM must support C, C++23, Rust, Swift, Julia, Zig, CUDA, and dozens of hardware targets.
3. **Peak Performance (`-O3`):** To extract the last 15–30% of performance in numerical kernels and modern systems, LLVM uses interprocedural analyses, aggressive aliasing, and complex heuristics that would be prohibitively expensive to formalize in interactive proofs.
4. **Proof Cost vs. SMT Automation:** That is exactly why **Alive2** shines as a complement to CompCert [15]: rather than proving the compiler's C++ implementation once and for all, Alive2 automatically checks **the concrete output** of each LLVM pass (`P_src ~> P_tgt`) using Z3, catching real bugs in upstream LLVM in seconds!

| Comparison Criterion | Certified Compilation (**CompCert** / **CertiCoq**) [15] | *Translation Validation* (**Alive2** over LLVM) [15, 16] |
| :--- | :--- | :--- |
| **What Is Proved?** | The **entire compiler** (holds for *every* input program) | **Each individual pass/compilation** ($P_{\text{src}} \rightsquigarrow P_{\text{tgt}}$) |
| **Proof Engine** | Interactive proof assistant (**Rocq**); simulation diagrams | Automatic SMT solver (**Z3**); refinement formula |
| **Loop Coverage** | **Unbounded / Complete** (via inductive invariants) | **Bounded** (unrolls loops up to finite bound $k$) |
| **Evolution Speed** | Slow (proving a new optimization takes weeks/months in Rocq) | Very fast (keeps pace with upstream LLVM day to day) |
| **Ecosystem / Performance** | ISO C99 (CompCert) or Gallina (CertiCoq); solid performance | C, C++, Rust, Swift, Julia, Zig; peak `-O2`/`-O3` performance |
| **Residual TCB** | Formal semantics + Rocq logical kernel + *assembler* | Alive2 encoding + Z3 + unrolling bound |

### Practical Selection Guide: When to Use Each
* **Use CompCert** when writing **safety-critical certified C** (DO-178C avionics, rail, medical devices, nuclear energy), when you can restrict code to clean ISO C99, and when you want to eliminate the compiler as a bug source for *every* possible input [15].
* **Use CertiCoq** when you have already formalized critical algorithms or checkers in **Rocq/Gallina** and need an executable binary via **C** or **WebAssembly** without trusting unverified OCaml extraction [15].
* **Use LLVM + Alive2** when you need **peak performance (`-O2`/`-O3`)**, **C++ / Rust / Swift / Julia**, or when you are a compiler developer/auditor validating new passes or hunting *miscompilations* in the LLVM pipeline [15, 16].

---

## 5. Pitfalls in Interpreting Certified Compilers

1. **Assuming CompCert Proves Your C Code:** CompCert preserves source semantics **provided the source code has no Undefined Behavior (UB)** [15]. If your C program has an out-of-bounds access or *signed overflow*, CompCert is completely free to generate arbitrary code. Therefore, CompCert complements—rather than replaces—tools like **Frama-C/Eva + WP** or prior proofs in Rocq.
2. **Ignoring FFI, Inline Assembly, and the Linker:** CompCert's proof covers only code compiled by CompCert within its formalized semantics; external C/assembly libraries or the final *linker* remain in the TCB or require axiomatized contracts.
3. **Confusing Certified Optimization with LLVM `-O3`:** In cycle-critical code (e.g., vectorized cryptography or LLM inference), CompCert lacks many cutting-edge LLVM optimizations—making **LLVM + Alive2** the dominant pragmatic combination [15].

---

## Conceptual Lab (Week 28 — Part 2)

1. Build an **architectural decision matrix** justifying which approach to adopt (**CompCert**, **CertiCoq**, or **LLVM + Alive2**) for three projects [15]:
   * *(a)* Safety-critical embedded firmware in ISO C99 for railway control;
   * *(b)* High-performance cryptographic library in Rust with SIMD vectorization via LLVM;
   * *(c)* Functional verifier written in Rocq that must run inside a web browser via WebAssembly.
2. Draw by hand a complete simulation diagram for a dead-code elimination pass (`a := 1; b := a + 2; return a` $\rightsquigarrow$ `a := 1; return a`), explicitly stating the coupling invariant $\mathcal{R}$ and decreasing measure $\mu$ for the silent (*stuttering*) step.
3. Compare the resulting TCB of **CertiCoq + GCC** vs. **CertiCoq + CompCert**, explaining which link is eliminated in the second option [15].

---

## References

* **[15]** Nuno P. Lopes, Juneyoung Lee, Chung-Kil Hur, Zhengyang Liu, John Regehr, *Alive2: Bounded Translation Validation for LLVM* (CompCert, CertiCoq, and contrast with Translation Validation).
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides*.

---

## Navigation

* **Up:** [Stage 14 Index](./README.md)
* **Next:** [02 — LLVM IR Semantics: UB, `undef`, `poison` & Refinement](./02-llvm-ir-ub-undef-poison.md)
