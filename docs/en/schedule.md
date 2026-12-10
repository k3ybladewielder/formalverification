# 32-Week Execution Schedule (10–15 hrs/week)

[Back to Overview](./README.md) | [Complete Syllabus](./syllabus.md)

This schedule distributes the **16 Stages** and **6 Phases** across **32 weeks** (standard pace of 10 to 15 hours per week; adjustable to 16 weeks full-time or 64 weeks light pace).

## Recommended Weekly Cadence

* **Block 1 — Theoretical Foundations (35–40% | ~4–5 hrs):** Reading primary references, studying formal definitions, and working small examples by hand.
* **Block 2 — Lab & Specification (40–45% | ~4–6 hrs):** Writing formulas (SMT-LIB, TPTP), contracts (Dafny, ACSL), proofs (Lean 4/Rocq), models (TLA+, Promela, UPPAAL), or verified code.
* **Block 3 — Debugging, Sanity Checks & Documentation (20% | ~2–4 hrs):** Inspecting counterexamples, running axiom consistency checks, tuning static alarms, and documenting *Trusted Computing Base* (TCB) assumptions.

---

## Laboratory Calibration (Explicit Documentary Caveats)

1. **Astrée and SpaceEx:** The source literature does not include operational guides for these commercial/specialized tools; hands-on labs use open-source equivalents sharing the same mathematical foundation (**Frama-C/Eva** and **UPPAAL**) [4, 11].
2. **UPPAAL SMC and Monte Carlo Details:** The sources cover general stochastic timed systems and Markov chains without documenting the UPPAAL SMC UI or sequential Monte Carlo sampling tests; this topic is studied conceptually via Baier & Katoen [13].
3. **Hardware Sequential Equivalence Checking (SEC):** Because the available material details combinational equivalence and symbolic simulation [4], hands-on practice focuses on **Translation Validation** in optimizing compilers (**Alive2**) [15].

---

## Phase 1: Logical Foundations, Decidability & Dependent Types (Weeks 1–4)

| Week | Stage | Theory & Lab Focus | Deliverable & Validation |
| :--- | :--- | :--- | :--- |
| **Week 1** | **Stage 01 (Part 1)** | Propositional logic, connectives, tautologies, NNF/CNF, Tseitin transformation, and propositional resolution calculus [4, 18]. | CNF/Tseitin reductions and manual refutation proofs on small combinatorial problems. |
| **Week 2** | **Stage 01 (Part 2)** | Boolean encoding of circuits/control and the theoretical boundary between finite (decidable) and infinite (undecidable) systems [1, 4]. | Combinational circuit in CNF and matrix classifying problems across the verification spectrum. |
| **Week 3** | **Stage 02 (Part 1)** | FOL with equality, interpreted vs. uninterpreted symbols, Skolemization, unification algorithm (MGU), and Lean 4 / Rocq setup [19, 20]. | Manual unification trace with *occurs check* and operational Lean 4 or Rocq environment. |
| **Week 4** | **Stage 02 (Part 2)** | Pure functional programming, inductive types, Curry–Howard isomorphism ($\Pi$/$\Sigma$), and introductory chapters of *FP in Lean* / *SF Vol. 1* [20, 24, 36]. | **Phase 1 Milestone:** Logical theorems and pure functions over naturals and lists proved without `sorry`/`Admitted`. |

---

## Phase 2: Deductive Methods & Theorem Proving (Weeks 5–12)

| Week | Stage | Theory & Lab Focus | Deliverable & Validation |
| :--- | :--- | :--- | :--- |
| **Week 5** | **Stage 03 (Part 1)** | CDCL algorithm (*two-watched literals*, 1-UIP, backjumping, VSIDS) and solving in **MiniSat**, **Kissat**, and **CaDiCaL** [5, 25]. | Combinatorial problem (graph coloring/scheduling) encoded in DIMACS CNF and solved in CaDiCaL/MiniSat. |
| **Week 6** | **Stage 03 (Part 2)** | DPLL($T$) architecture, SMT theories, **SMT-LIB**, **Z3** & **cvc5** Python APIs, **Bitwuzla**, and quantifier fragility [1, 5, 6]. | SMT-LIB scripts (arithmetic, 32-bit bit-vectors, arrays) and counterexample extraction via Z3 Python. |
| **Week 7** | **Stage 04 (Part 1)** | Refutation & saturation ATPs, ordered resolution, superposition (KBO/LPO), and *Given Clause* in **Vampire** and **E Prover** [5, 17, 19]. | Algebraic theorem proofs in TPTP inspecting clausification and derivations. |
| **Week 8** | **Stage 04 (Part 2)** | AVATAR and ALASCA in Vampire, finite model finding in **Mace4**, and axiom sanity checks [6, 17, 31]. | Sanity check suite (consistency against `$false` and non-trivial model $|D| \ge 2$). |
| **Week 9** | **Stage 05 (Part 1)** | Hoare logic, $wp$/VCGen calculus, *auto-active* paradigm, loop invariants, and **Dafny** (*Program Proofs*) [5, 32, 33]. | Classic algorithms (binary search, partitioning) verified for total correctness in Dafny. |
| **Week 10** | **Stage 05 (Part 2)** | Systems verification (**Frama-C/WP + ACSL**, **Why3**, **KeY**, **Verus/Creusot**) and lemma stabilization [5, 26, 35]. | C pointer/array functions proved in Frama-C/WP (or Rust in Verus/Creusot). |
| **Week 11** | **Stage 06 (Part 1)** | Trusted kernel (LCF/CIC/HOL), tactics in **Rocq** (*SF* Vols. 1–3) or **Lean 4** (*TPiL*, *Mathematics in Lean*), **Isabelle/Sledgehammer**, and **Agda** [5, 20, 24]. | Interactive proofs of language/data-structure properties with zero gaps. |
| **Week 12** | **Stage 06 (Part 2)** | Advanced structural induction and large-scale software verification infrastructure (e.g., SymM, Anneal) [5, 24, 27]. | **Phase 2 Milestone:** Complete formal proof of sorting (`Sorted` + `Permutation`) or BST in Rocq/Lean 4. |

---

## Phase 3: Model Checking (Weeks 13–20)

| Week | Stage | Theory & Lab Focus | Deliverable & Validation |
| :--- | :--- | :--- | :--- |
| **Week 13** | **Stage 07 (Part 1)** | Transition Systems, interleaving concurrency, *safety* vs. *liveness* (Alpern–Schneider), and weak/strong fairness [14, 38]. | Mutual-exclusion $TS$ model and formal classification of 10 temporal requirements. |
| **Week 14** | **Stage 07 (Part 2)** | Temporal logics **LTL** ($X, U, \Box/G, \Diamond/F$) and **CTL**, Büchi automata, and accepting-cycle search (*Nested DFS*) [8, 38]. | Manual NBA $\mathcal{A}_{\neg\varphi}$ construction and product $TS \otimes \mathcal{A}_{\neg\varphi}$ with counterexample. |
| **Week 15** | **Stage 08 (Part 1)** | Explicit search, Partial-Order Reduction (POR), **TLA+**, **TLC** model checker, and **AWS** industrial case study [5, 13, 38]. | Concurrent/distributed protocol modeled in TLA+ and verified in TLC under fairness. |
| **Week 16** | **Stage 08 (Part 2)** | Protocol modeling in **Promela** and LTL/*deadlock* verification in **SPIN** with counterexample analysis [1]. | Protocol with injected fault detected and repaired in SPIN via counterexample trace. |
| **Week 17** | **Stage 09 (Part 1)** | Canonical ROBDDs, variable ordering, and symbolic CTL/LTL/IC3 checking in **NuSMV / nuXmv** [1, 38]. | Parameterized scalable model verified in NuSMV/nuXmv comparing BDD memory cost. |
| **Week 18** | **Stage 09 (Part 2)** | **Bounded Model Checking (BMC)** (Biere et al., 1999), *k*-induction, **CBMC**, **JBMC**, **Kani**, **Apalache**, and **SymbiYosys** [5, 38]. | Direct C and Rust code verification with CBMC (`--unwinding-assertions`) and Kani. |
| **Week 19** | **Stage 10 (Part 1)** | Predicate abstraction, **CEGAR** loop, *Lazy Abstraction*, **Craig Interpolation**, **BLAST**, and **CPAchecker** [1]. | C program verification (SV-COMP style) in CPAchecker inspecting ARG refinement. |
| **Week 20** | **Stage 10 (Part 2)** | **Timed Model Checking** (**UPPAAL** / DBMs), **Hybrid MC** (conservative hybridization), and **SMC** (Markov chains) [4, 9, 12, 13]. | Real-time protocol (e.g., Fischer) verified in UPPAAL + comparative Hybrid/SMC note. |

---

## Phase 4: Abstract Interpretation & Scalable Static Analysis (Weeks 21–24)

| Week | Stage | Theory & Lab Focus | Deliverable & Validation |
| :--- | :--- | :--- | :--- |
| **Week 21** | **Stage 11 (Part 1)** | Cousot & Cousot (1977), complete lattices, fixed points (Knaster–Tarski/Kleene), Galois Connections, and soundness [3, 43]. | Didactic static analyzer in Python over the Interval abstract domain. |
| **Week 22** | **Stage 11 (Part 2)** | Non-relational vs. relational domains (Zones, Octagons, Polyhedra), widening, narrowing, partitioning, and under-approximation [1, 3, 43]. | Empirical demonstration of widening termination and narrowing precision recovery. |
| **Week 23** | **Stage 12 (Part 1)** | Aerospace/Airbus context and **Frama-C/Eva** CLI flow: `-cpp-extra-args`, ACSL stubs, `-save`, **RTE**, and precision tuning [4, 11, 48, 49]. | Report reducing RTE alarms in a critical C module using Eva + GUI inspection. |
| **Week 24** | **Stage 12 (Part 2)** | **Eva + WP** synergy for residual alarms and industrial-scale analyzers (**Meta Infer**, **CodeContracts**, **NASA IKOS**) [11, 41, 50, 51]. | **Phase 4 Milestone:** C code proved RTE-free with Eva+WP and hands-on Infer/IKOS run. |

---

## Phase 5: Equivalence Checking (Weeks 25–28)

| Week | Stage | Theory & Lab Focus | Deliverable & Validation |
| :--- | :--- | :--- | :--- |
| **Week 25** | **Stage 13 (Part 1)** | Combinational Equivalence Checking (CEC), tautology proof $P_n \Leftrightarrow P_0$, and *miter* circuit construction [4]. | Python + SAT/SMT miter verifier for optimized combinational circuits. |
| **Week 26** | **Stage 13 (Part 2)** | Symbolic simulation with ternary abstraction (`0, 1, X`), SEC concepts, and transition to compiler equivalence [4, 15]. | Simple ternary symbolic simulator and technical note bridging CEC/STE to compilers. |
| **Week 27** | **Stage 14 (Part 1)** | Certified compilers (**CompCert**, **CertiCoq**) vs. *Translation Validation*; LLVM IR semantics (UB, `undef`, `poison`) & **Alive2** [15, 16, 52]. | Validation of LLVM IR transformations with `alive-tv`, `opt -tv`, and `clang -tv`. |
| **Week 28** | **Stage 14 (Part 2)** | Real-world LLVM miscompilation case studies, CompCert architecture, and GPU kernel / LLM transpilation equivalence [15, 16]. | **Phase 5 Milestone:** Reproduction and analysis of real LLVM miscompilations caught by Alive2. |

---

## Phase 6: Formal Synthesis & Final Capstone Project (Weeks 29–32)

| Week | Stage | Theory & Lab Focus | Deliverable & Validation |
| :--- | :--- | :--- | :--- |
| **Week 29** | **Stage 15 (Part 1)** | Reactive synthesis as an infinite 2-player game, realizability, and **GR(1)** fragment ($\mu$-calculus $O(mn|S|^2)$) in **Spectra** [8, 40, 55, 56]. | Reactive controller synthesized in Spectra and unrealizable specification diagnosis. |
| **Week 30** | **Stage 15 (Part 2)** | General LTL synthesis (2EXPTIME-complete), concurrent parity games in **Strix (Owl)**, and data-aware synthesis (**TSL**) [5, 57, 58, 63]. | LTL controller synthesized via Strix from patterns outside GR(1). |
| **Week 31** | **Stage 16 (Part 1)** | **SyGuS** ($\exists f \forall \vec{x}. P[f, \vec{x}]$ + CFG), **CEGIS** loop, *solution fitting* in **cvc5**, and *sketching* in **Rosette** (`#10578`) [7, 25, 59, 61, 62]. | Synthesis in `SyGuS-IF` (cvc5) and Rosette comparing execution time by formulation. |
| **Week 32** | **Stage 16 (Part 2)** | **Final Capstone Project:** multi-paradigm integration on a real critical component and assurance documentation [41]. | **Final Milestone:** TLA+ + Frama-C/CBMC (or Kani/Verus) + Alive2/SyGuS + documented Assurance Case. |
