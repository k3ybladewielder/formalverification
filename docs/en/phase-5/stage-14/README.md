# Stage 14: Translation Validation & Verified Compilers (Alive2 & CompCert)

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [32-Week Execution Schedule](../../schedule.md)

---

## Why This Stage Matters

Suppose you have formally proved in Dafny, Frama-C, or Rocq that a critical algorithm has neither buffer overflows nor logical errors (Phases 2–4). One silent vulnerability still remains in your *Trusted Computing Base* (TCB): **the compiler** [15]. Modern industrial compilers such as GCC and LLVM contain millions of lines of C++ with hundreds of human-written optimization passes—and they accumulate compilation bugs (*miscompilations*) in which 100% correct source code is transformed into a binary with wrong behavior [15, 16].

Because there is no simple from-scratch functional specification for "what an arbitrary optimized C program does," we verify compilers by comparing the program before and after compilation ($P_{\text{src}} \rightsquigarrow P_{\text{tgt}}$) under the refinement relation $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ [15]. This stage masters the two complementary paths of modern compiler verification: **Certified Compilation** (**CompCert** and **CertiCoq**, proved in Rocq) and **Automatic Translation Validation** (**Alive2** over **LLVM IR**), closing the loop with parallel GPU kernels and certification of LLM-translated code [5, 15, 16, 52].

---

## Prerequisites & Symbol Guide

This stage builds on the concept of semantic refinement ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) introduced in [Stage 13, Module 04](../stage-13/04-bridge-to-compiler-equivalence.md) and on the foundations of Z3 (Stage 3) and Rocq (Stages 2 and 6). All LLVM IR, SSA, and compiler architecture vocabulary is explained from scratch.

| Symbol / Term | Name | How to read this in plain English |
| :--- | :--- | :--- |
| $P_{\text{src}} \rightsquigarrow P_{\text{tgt}}$ | Compilation / optimization step | "The compiler transforms source program $P_{\text{src}}$ into target program $P_{\text{tgt}}$" |
| $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Semantic refinement | "Every possible behavior of $P_{\text{tgt}}$ is permitted by $P_{\text{src}}$ (and $P_{\text{tgt}}$ introduces no new UB)" |
| `(val, np)` | Value encoding in Alive2 | "Pair consisting of bit-vector value `val` and boolean `np` (`true` = not `poison`)" |
| `nsw` / `nuw` / `exact` | LLVM optimization flags | "Annotations promising no signed overflow, unsigned overflow, or remainder; violating them produces `poison`" |
| `undef` / `poison` | Nondeterminism / Deferred error | "`undef` chooses fresh bits on each read; `poison` propagates an error until observed, becoming UB" |
| `freeze %x` | Value freezing | "Turns `undef`/`poison` into a single arbitrary—yet fixed—concrete value" |
| $\mathcal{R}$ | Coupling / simulation relation | "Invariant linking the source IR state to the target IR state at every step" |

---

## Stage Overview & Flow

```mermaid
flowchart TD
    Src["Source Program P_src (C / Gallina / LLVM IR)"] --> Strat{"Assurance Strategy"}
    Strat -->|"Static Compiler Proof (Once and For All)"| Cert["Certified Compiler: CompCert / CertiCoq (Rocq)"]
    Cert -->|"Clight -> Cminor -> RTL -> Assembly"| Bin1["Guaranteed Target Code (x86 / ARM / RISC-V / Wasm)"]
    Strat -->|"Per-Pass Validation (A Posteriori)"| Opt["Industrial Compiler: LLVM / Clang (-O2)"]
    Opt -->|"P_src ~> P_tgt"| TV["Alive2 (alive-tv / opt -tv / clang -tv)"]
    TV -->|"Refinement Ptgt <= Psrc in Z3 (Bounded)"| Res{"Valid for Every State?"}
    Res -->|"UNSAT"| Valid["Transformation seems to be correct!"]
    Res -->|"SAT"| CEX["Concrete Miscompilation Counterexample"]
```

---

## Topic Index

| # | Document | Core Focus | Practical Impact & Deliverable |
| :--- | :--- | :--- | :--- |
| **01** | [Certified Compilation: CompCert & CertiCoq Architecture](./01-certified-compilers-compcert-certicoq.md) | **CompCert** stages (*Clight* $\to$ *Cminor* $\to$ *RTL* $\to$ *Assembly*), simulation diagrams (*forward/backward*), **CertiCoq**, and why LLVM cannot be rewritten in Rocq | Decision matrix among CompCert, CertiCoq, and LLVM + Alive2 [15] |
| **02** | [LLVM IR Semantics: UB, `undef`, `poison` & Refinement](./02-llvm-ir-ub-undef-poison.md) | SSA form of LLVM IR, line-by-line distinction among **immediate UB**, `undef`, `poison`, and `freeze`, and complete refinement table | Rigorous reading of `.ll` files detecting unlawful UB introduction and `poison` leakage [15, 16, 52] |
| **03** | [Alive2: Bounded Translation Validation in Practice](./03-alive2-bounded-translation-validation.md) | Finite memory encoding, *bounded unrolling*, and Z3 refinement; 4 executable `.ll` files in `alive-tv`, plus `opt -tv` and `clang -tv` | Reproduction of real *miscompilations* (`nsw`, `select`/`and`, speculative division) and `-O2` inspection [15, 16, 52] |
| **04** | [Frontiers: GPU Kernels & LLM-Assisted Transpilations](./04-gpu-kernels-and-llm-transpilation.md) | SIMT execution, barriers (`__syncthreads()`), *shared memory*, and *data races* on GPUs; *translation validation* as a deterministic oracle for LLM-driven C $\to$ Rust transpilations | Neuro-symbolic LLM + Alive2 architecture and final Phase 5 synthesis [5, 15] |

---

## Weekly Plan (Weeks 27 and 28)

* **Week 27 — LLVM IR Semantics and Alive2 in Practice:**
  * **Days 1–2:** Read Modules `02` and `03` from scratch; trace the propagation of `undef`, `poison`, and `freeze` by hand on the C/LLVM IR examples and verify each term of the Z3 refinement formula [15, 16, 52].
  * **Days 3–4:** Install/run `alive-tv` on the 4 `.ll` files from Module `03` (valid optimization, `nsw` bug, `select`/`and` bug with `freeze` fix, and speculative division), analyzing the counterexamples returned by Z3 [15, 16].
  * **Day 5:** Run `opt -load-pass-plugin=... -passes="tv<instcombine>"` and `default<O2>` on small C functions compiled with `-Xclang -disable-O0-optnone`, inspecting the generated reports [15].
* **Week 28 — CompCert, CertiCoq, and Modern Frontiers:**
  * **Days 1–2:** Read Module `01`; follow the full lowering *Clight* $\to$ *Cminor* $\to$ *RTL* $\to$ *LTL* $\to$ *Assembly*, draw a simulation diagram by hand for constant propagation, and understand why LLVM cannot be rewritten in Rocq [15].
  * **Days 3–4:** Reproduce 2 historical *miscompilation* case studies from Lopes & Regehr [15, 16] and study Module `04` on barriers/*data races* in GPU *kernels* and deterministic validation of LLM-generated C $\to$ Rust transpilations [5, 15].
  * **Day 5:** Consolidate the comparative matrix (CompCert vs. CertiCoq vs. LLVM + Alive2) and the *miscompilations* report.

---

## How to Navigate Between Modules

1. **If you have never read LLVM IR or SSA:** Read Module `02` carefully before running `alive-tv` in Module `03`; understanding `poison` vs. `undef` prevents 90% of confusion when reading Z3 counterexamples.
2. **To connect theory and industrial practice:** Module `01` explains maximal *a priori* assurance (CompCert/CertiCoq), whereas Modules `02`–`04` show the pragmatic verification used today across LLVM, GPUs, and LLMs [5, 15].

---

## Quick Stage Command Summary

```bash
# Validate a @src/@tgt pair in a standalone .ll file
alive-tv file.ll

# Generate optimizable LLVM IR from C (without the optnone lock)
clang -O0 -Xclang -disable-O0-optnone -emit-llvm -S example.c -o example.ll

# Validate real LLVM passes using the tv.so plugin
opt -load-pass-plugin=/path/to/tv.so -passes="tv<instcombine>" example.ll -o /dev/null
```

---

## Deliverable Checklist

- [ ] Execution and commented analysis in `alive-tv` of valid optimizations and *miscompilations* involving `nsw`/`poison`, `select`/`and` (with `freeze` fix), and speculative division [15, 16].
- [ ] Validation of real LLVM passes (`instcombine` and `-O2`) via `opt -tv` / `clang -tv` on C functions [15].
- [ ] Report on 2 documented *miscompilations* and an engineering comparison table across **CompCert**, **CertiCoq**, and **LLVM + Alive2** [15, 16].

---

## Navigation

* **Previous:** [Stage 13: Combinational Equivalence, Symbolic Simulation & Bridge to Software ←](../stage-13/README.md)
* **Up:** [Roadmap Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Start Reading:** [01 — Certified Compilation: CompCert & CertiCoq Architecture](./01-certified-compilers-compcert-certicoq.md)
* **Next Phase:** [Stage 15: Reactive Synthesis (LTL, GR(1), and Strix) →](../../phase-6/stage-15/README.md)
