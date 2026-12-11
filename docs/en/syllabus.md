# Formal Verification Engineering — Complete Syllabus

[Back to Overview](./README.md) | [32-Week Execution Schedule](./schedule.md)

This syllabus unifies **16 theoretical and laboratory stages** organized into **6 Macro Phases**, spanning from absolute zero in mathematical logic to automatic system synthesis and the Final Capstone Project, grounded in [Cronograma de Verificação Formal](../../.docs/Cronograma%20de%20Verificação%20Formal.md).

---

## Phase 1: Logical Foundations, Decidability & Dependent Types *(Weeks 1–4)*

*Focus: Establish the shared logical and mathematical vocabulary across all five verification areas and understand fundamental decidability limits.*

### Stage 01: Propositional Logic, Circuits & Decidability Limits

* **Modules:**
  * [`01` — Propositional Syntax, Semantics & CNF (Tseitin)](./phase-1/stage-01/01-propositional-syntax-semantics-and-cnf.md)
  * [`02` — Propositional Modeling of Circuits & Control](./phase-1/stage-01/02-circuits-and-control-modeling.md)
  * [`03` — Propositional Resolution Calculus](./phase-1/stage-01/03-propositional-resolution.md)
  * [`04` — Decidability Boundary & Verification Spectrum](./phase-1/stage-01/04-decidability-and-verification-spectrum.md)
* **Study Deliverable:** Encode a small combinational circuit into CNF (via Tseitin), derive manual resolution refutations, and produce a matrix classifying finite and infinite verification problems by decidability and applicable paradigm.

### Stage 02: First-Order Logic, Functional Programming & Dependent Types

* **Modules:**
  * [`01` — First-Order Logic, Equality & Interpretations](./phase-1/stage-02/01-first-order-logic-and-interpretations.md)
  * [`02` — Unification Algorithm & Most General Unifier (MGU)](./phase-1/stage-02/02-unification-and-mgu.md)
  * [`03` — Pure Functional Programming & Curry–Howard Isomorphism](./phase-1/stage-02/03-functional-programming-and-curry-howard.md)
  * [`04` — Practical Foundations in Lean 4 & Rocq](./phase-1/stage-02/04-lean4-and-rocq-foundations.md)
* **Study Deliverable:** A verified module in **Lean 4** or **Rocq** containing basic logical theorems and inductive properties of pure functions over naturals and lists (with no `sorry` / `Admitted`).

---

## Phase 2: Theorem Proving & Deductive Methods *(Weeks 5–12)*

*Focus: Master the complete Theorem Proving and deductive verification hierarchy—from foundational SAT/SMT engines to automated theorem provers (ATPs), auto-active program verifiers, and interactive proof assistants (ITPs).*

### Stage 03: SAT & SMT Solvers

* **Modules:**
  * [`01` — CDCL Algorithm & Modern SAT Solvers](./phase-2/stage-03/01-cdcl-and-modern-sat-solvers.md)
  * [`02` — DPLL(T) Architecture & Core SMT Theories](./phase-2/stage-03/02-dpll-t-and-smt-theories.md)
  * [`03` — SMT-LIB Standard, Z3, cvc5 & Bitwuzla in Practice](./phase-2/stage-03/03-smt-lib-z3-cvc5-bitwuzla.md)
  * [`04` — Quantifier Instantiation & Scaling Fragility](./phase-2/stage-03/04-quantifier-instantiation-and-stability.md)
* **Study Deliverable:** Encode a combinatorial problem in CNF for **CaDiCaL/MiniSat**, verify arithmetic, 32-bit bit-vector, and array invariants in **SMT-LIB** with **Z3** and **cvc5**, and extract concrete counterexamples via the Python API.

### Stage 04: Automated Theorem Provers (ATP)

* **Modules:**
  * [`01` — Clausification, Refutation & Saturation Proving](./phase-2/stage-04/01-clausification-and-refutation.md)
  * [`02` — Ordered Resolution & Superposition Calculus](./phase-2/stage-04/02-ordered-resolution-and-superposition.md)
  * [`03` — Given Clause Algorithm, Vampire (AVATAR/ALASCA) & E Prover](./phase-2/stage-04/03-given-clause-vampire-e-prover.md)
  * [`04` — TPTP Format & Axiom Sanity Checks](./phase-2/stage-04/04-tptp-and-axiom-sanity-checks.md)
* **Study Deliverable:** Formalize and prove algebraic theorems in **TPTP** using **Vampire** and **E Prover**, running explicit sanity checks (verifying `$false` is not derivable and checking non-trivial finite models with **Mace4**).

### Stage 05: Deductive Program Verification (*Auto-Active*)

* **Modules:**
  * [`01` — Hoare Logic, Weakest Precondition & VCGen](./phase-2/stage-05/01-hoare-logic-and-wp-vcgen.md)
  * [`02` — Inductive Loop Invariants, Framing & Termination](./phase-2/stage-05/02-loop-invariants-and-framing.md)
  * [`03` — Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus & Creusot](./phase-2/stage-05/03-dafny-and-systems-verifiers.md)
  * [`04` — Proof Engineering & Stabilization via Lemmas](./phase-2/stage-05/04-proof-stabilization-and-lemmas.md)
* **Study Deliverable:** Verify full algorithms over arrays (binary search, partitioning) in **Dafny** and C functions with pointers/memory in **Frama-C/WP + ACSL** (or Rust with **Verus/Creusot**).

### Stage 06: Interactive Theorem Provers (ITP)

* **Modules:**
  * [`01` — LCF Architecture & Small Trusted Kernel](./phase-2/stage-06/01-trusted-kernel-and-lcf-architecture.md)
  * [`02` — Calculus of Inductive Constructions (Rocq/Lean 4) vs. HOL & Agda](./phase-2/stage-06/02-cic-vs-hol-type-theories.md)
  * [`03` — Tactics, Embedded Automation & ATP/SMT Bridges](./phase-2/stage-06/03-tactics-and-automation-bridges.md)
  * [`04` — Practical Milestone: Verified Sorting & Data Structures](./phase-2/stage-06/04-verified-sorting-and-data-structures.md)
* **Study Deliverable:** Complete inductive proof in **Rocq** or **Lean 4** establishing functional correctness (`Sorted` + `Permutation`) of a classic sorting algorithm or functional data structure.

---

## Phase 3: Model Checking *(Weeks 13–20)*

*Focus: Explore automated state-space verification, temporal logics, and counterexample-driven debugging across concurrent protocols, source code, and real-time systems.*

### Stage 07: Transition Systems & Temporal Logics (LTL & CTL)

* **Modules:**
  * [`01` — Transition Systems & Concurrency Models](./phase-3/stage-07/01-transition-systems-and-concurrency.md)
  * [`02` — Safety, Liveness & Fairness Properties](./phase-3/stage-07/02-safety-liveness-and-fairness.md)
  * [`03` — Temporal Logics: LTL, CTL & CTL*](./phase-3/stage-07/03-ltl-and-ctl-temporal-logics.md)
  * [`04` — Büchi Automata & Automata-Based LTL Model Checking](./phase-3/stage-07/04-buchi-automata-and-ltl-checking.md)
* **Study Deliverable:** Manually model a mutual-exclusion protocol as a Transition System, translate requirements into LTL/CTL, and construct a Büchi product automaton to detect accepting cycles.

### Stage 08: Explicit-State Model Checking (TLA+ & SPIN)

* **Modules:**
  * [`01` — Explicit Search & Partial-Order Reduction (POR)](./phase-3/stage-08/01-explicit-search-and-partial-order-reduction.md)
  * [`02` — Temporal Logic of Actions in TLA+ & TLC Model Checker](./phase-3/stage-08/02-tla-plus-and-tlc.md)
  * [`03` — Industrial Case Study: Distributed Systems at AWS](./phase-3/stage-08/03-aws-distributed-systems-case-study.md)
  * [`04` — SPIN, Promela & Counterexample Debugging](./phase-3/stage-08/04-spin-promela-and-debugging.md)
* **Study Deliverable:** Specify a distributed/concurrent protocol in **TLA+ (TLC)** and a mutual-exclusion or leader-election protocol in **SPIN (Promela)**, injecting and fixing a deliberate concurrency bug using counterexamples.

### Stage 09: Symbolic Model Checking (BDDs & BMC)

* **Modules:**
  * [`01` — Canonical ROBDDs & Symbolic CTL Checking (NuSMV/nuXmv)](./phase-3/stage-09/01-robdds-and-symbolic-ctl.md)
  * [`02` — Bounded Model Checking (BMC) & k-Induction](./phase-3/stage-09/02-bounded-model-checking-and-k-induction.md)
  * [`03` — Direct Code BMC: CBMC, JBMC & Kani](./phase-3/stage-09/03-cbmc-jbmc-and-kani.md)
  * [`04` — Apalache (Symbolic TLA+) & RTL Frontier with SymbiYosys](./phase-3/stage-09/04-apalache-and-symbiyosys.md)
* **Study Deliverable:** Symbolically verify CTL/LTL invariants in **NuSMV/nuXmv** and detect memory errors, overflows, and panics directly in C and Rust source code using **CBMC** and **Kani**.

### Stage 10: Software Model Checking (CEGAR), Real-Time, Hybrid & Stochastic Systems

* **Modules:**
  * [`01` — CEGAR Loop, Lazy Abstraction & Craig Interpolation (CPAchecker)](./phase-3/stage-10/01-cegar-and-craig-interpolation.md)
  * [`02` — Timed Automata, Zone Matrices (DBMs) & UPPAAL](./phase-3/stage-10/02-timed-automata-and-uppaal.md)
  * [`03` — Hybrid Automata & Conservative Hybridization](./phase-3/stage-10/03-hybrid-automata-and-conservatism.md)
  * [`04` — Probabilistic Systems & Statistical Model Checking (SMC)](./phase-3/stage-10/04-probabilistic-and-statistical-mc.md)
* **Study Deliverable:** Verify C programs with **CPAchecker** inspecting Craig-interpolation refinements, and verify a real-time clock protocol in **UPPAAL**.

---

## Phase 4: Abstract Interpretation & Scalable Static Analysis *(Weeks 21–24)*

*Focus: Master the mathematical theory of sound semantic approximations and operate industrial static analyzers with zero false negatives within model assumptions.*

### Stage 11: Semantic Approximation Theory & Abstract Domains

* **Modules:**
  * [`01` — Complete Lattices, Fixed Points & Collecting Semantics](./phase-4/stage-11/01-complete-lattices-and-fixed-points.md)
  * [`02` — Galois Connections & Soundness Theorem](./phase-4/stage-11/02-galois-connections-and-soundness.md)
  * [`03` — Spectrum of Abstract Domains: Non-Relational & Relational](./phase-4/stage-11/03-abstract-domains-spectrum.md)
  * [`04` — Widening, Narrowing, Partitioning & Under-Approximation](./phase-4/stage-11/04-widening-narrowing-and-underapproximation.md)
* **Study Deliverable:** Implement a didactic static analyzer in Python over the Interval abstract domain with widening and narrowing, demonstrating loop termination and precision recovery.

### Stage 12: Industrial Static Analysis Tools (Frama-C/Eva, Infer & IKOS)

* **Modules:**
  * [`01` — Aerospace Context & Frama-C/Eva Architecture](./phase-4/stage-12/01-frama-c-eva-architecture.md)
  * [`02` — CLI Workflow, ACSL Stubs, RTE Plugin & Eva Tuning](./phase-4/stage-12/02-eva-cli-rte-and-tuning.md)
  * [`03` — Hybrid Synergy: Eva + WP for Residual Alarms](./phase-4/stage-12/03-hybrid-eva-and-wp.md)
  * [`04` — Large-Scale Analysis: Meta Infer, CodeContracts & NASA IKOS](./phase-4/stage-12/04-industrial-analyzers-infer-ikos.md)
* **Study Deliverable:** Sound analysis (zero false negatives within declared assumptions) of a critical C module using **Frama-C (Eva + RTE + WP)** alongside practical exploration of **Infer** or **IKOS**.

---

## Phase 5: Equivalence Checking *(Weeks 25–28)*

*Focus: Prove behavioral preservation between two representations of a system or program—from combinational circuits to optimizing compilers.*

### Stage 13: Combinational Equivalence, Symbolic Simulation & Bridge to Software

* **Modules:**
  * [`01` — Combinational Equivalence Checking (CEC) & Miter Construction](./phase-5/stage-13/01-combinational-equivalence-and-miters.md)
  * [`02` — Symbolic Simulation & Ternary Abstraction {0, 1, X}](./phase-5/stage-13/02-symbolic-simulation-ternary-abstraction.md)
  * [`03` — Sequential Equivalence (SEC) & Tooling Boundaries](./phase-5/stage-13/03-sequential-equivalence-concepts.md)
  * [`04` — Bridge to Software: From Boolean Equality to Refinement](./phase-5/stage-13/04-bridge-to-compiler-equivalence.md)
* **Study Deliverable:** Combinational equivalence checker (miter) in Python + Z3/CaDiCaL and a prototype ternary symbolic simulator `{0, 1, X}`.

### Stage 14: Translation Validation & Verified Compilers (Alive2 & CompCert)

* **Modules:**
  * [`01` — Certified Compilation: CompCert & CertiCoq Architecture](./phase-5/stage-14/01-certified-compilers-compcert-certicoq.md)
  * [`02` — LLVM IR Semantics: UB, undef, poison & Refinement](./phase-5/stage-14/02-llvm-ir-ub-undef-poison.md)
  * [`03` — Alive2: Bounded Translation Validation in Practice](./phase-5/stage-14/03-alive2-bounded-translation-validation.md)
  * [`04` — Frontiers: GPU Kernels & LLM-Assisted Transpilations](./phase-5/stage-14/04-gpu-kernels-and-llm-transpilation.md)
* **Study Deliverable:** Automated validation of LLVM IR optimization passes using **`alive-tv`**, `opt -tv`, and `clang -tv`, including reproduction of documented miscompilations.

---

## Phase 6: Formal Synthesis & Final Capstone Project *(Weeks 29–32)*

*Focus: Invert the traditional workflow by generating reactive controllers and code routines that are correct by construction, culminating in a multi-paradigm capstone project.*

### Stage 15: Reactive Synthesis (LTL, GR(1) & Strix)

* **Modules:**
  * [`01` — Infinite Two-Player Games & Realizability](./phase-6/stage-15/01-reactive-games-and-realizability.md)
  * [`02` — General LTL Synthesis Complexity (2EXPTIME) & Parity Games](./phase-6/stage-15/02-ltl-synthesis-complexity-and-parity-games.md)
  * [`03` — GR(1) Fragment, μ-Calculus & Spectra Specifications](./phase-6/stage-15/03-gr1-synthesis-and-spectra.md)
  * [`04` — Modern General LTL Synthesis with Strix (Owl) & TSL](./phase-6/stage-15/04-strix-owl-and-tsl.md)
* **Study Deliverable:** Synthesize an assume-guarantee reactive controller in **Spectra** (including unrealizability diagnosis) and synthesize a general LTL specification via **Strix**.

### Stage 16: Program Synthesis (SyGuS) & Final Capstone Project

* **Modules:**
  * [`01` — SyGuS Formulation: 2nd-Order Logic & Grammars (CFGs)](./phase-6/stage-16/01-sygus-formulation-and-cfgs.md)
  * [`02` — CEGIS Inductive Loop & Solution Fitting](./phase-6/stage-16/02-cegis-and-solution-fitting.md)
  * [`03` — cvc5 (SyGuS-IF), Rosette & Formulation Impact (#10578)](./phase-6/stage-16/03-cvc5-sygus-and-rosette-sketching.md)
  * [`04` — Final Capstone Project: Multi-Paradigm Verification Pipeline](./phase-6/stage-16/04-capstone-multi-paradigm-verification.md)
* **Study Deliverable / Capstone:** Synthesize routines via **cvc5 (SyGuS-IF)** and **Rosette**, followed by the **Final Capstone Project** (Week 32) integrating concurrent specification (TLA+), C/Rust code verification (Frama-C + CBMC or Kani + Verus/Creusot), equivalence validation (Alive2) or auxiliary synthesis, and a full Assurance Case document.
