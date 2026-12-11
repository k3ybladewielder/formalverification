# Formal Verification Engineering

This project is a structured **32-week curriculum** (6 Macro Phases and 16 Stages) focused on **Applied Software Formal Verification**—progressing from absolute zero in mathematical logic and decidability to the automatic synthesis of controllers and programs that are correct by construction.

Its goal is to unite mathematical rigor (formal logics, type theory, axiomatic semantics, automata, lattices, and infinite games) with hands-on laboratory practice using the most established open-source tools in academia and industry (`CaDiCaL`, `Z3`, `cvc5`, `Vampire`, `Dafny`, `Frama-C`, `Rocq`, `Lean 4`, `TLA+`, `SPIN`, `NuSMV/nuXmv`, `CBMC`, `Kani`, `CPAchecker`, `UPPAAL`, `Infer`, `IKOS`, `Alive2`, `Spectra`, `Strix`, and `Rosette`).

## Interactive Site & Progress Tracking

* **Interactive Portal (`../../index.html`):** Browse phases and stages, search topics in real time, filter (`All`, `Pending`, `Completed`), use the top reading-progress bar and dot navigation, switch languages (`PT | EN | 简体中文`), and keep completion progress synchronized via `localStorage` across main, phase, and stage pages.
* **Rendered Guides (`../../pages/`):** Editorial *Algebrica*-style HTML pages with rendered mathematical equations (KaTeX) and architecture/execution diagrams (Mermaid).

## Documentation Structure

* [**Complete Syllabus (`syllabus.md`)**](./syllabus.md) — Full curriculum covering all 6 Phases, 16 Stages, technical topics, lab deliverables, and the Final Capstone Project.
* [**32-Week Execution Schedule (`schedule.md`)**](./schedule.md) — Week-by-week plan (10–15 hrs/week), validation milestones, the 3 calibrated documentary caveats, and bibliographic references.

### Phase & Stage Study Modules

* **`phase-1/` — Logical Foundations, Decidability & Dependent Types** *(Weeks 1–4)*
  * [Stage 01: Propositional Logic, Circuits & Decidability Limits](./phase-1/stage-01/README.md)
  * [Stage 02: First-Order Logic, Functional Programming & Dependent Types](./phase-1/stage-02/README.md)
* **`phase-2/` — Theorem Proving & Deductive Methods** *(Weeks 5–12)*
  * [Stage 03: SAT & SMT Solvers](./phase-2/stage-03/README.md)
  * [Stage 04: Automated Theorem Provers (ATP)](./phase-2/stage-04/README.md)
  * [Stage 05: Deductive Program Verification (*Auto-Active*)](./phase-2/stage-05/README.md)
  * [Stage 06: Interactive Theorem Provers (ITP)](./phase-2/stage-06/README.md)
* **`phase-3/` — Model Checking** *(Weeks 13–20)*
  * [Stage 07: Transition Systems & Temporal Logics (LTL & CTL)](./phase-3/stage-07/README.md)
  * [Stage 08: Explicit-State Model Checking (TLA+ & SPIN)](./phase-3/stage-08/README.md)
  * [Stage 09: Symbolic Model Checking (BDDs & BMC)](./phase-3/stage-09/README.md)
  * [Stage 10: Software Model Checking (CEGAR), Real-Time, Hybrid & Stochastic Systems](./phase-3/stage-10/README.md)
* **`phase-4/` — Abstract Interpretation & Scalable Static Analysis** *(Weeks 21–24)*
  * [Stage 11: Semantic Approximation Theory & Abstract Domains](./phase-4/stage-11/README.md)
  * [Stage 12: Industrial Static Analysis Tools (Frama-C/Eva, Infer & IKOS)](./phase-4/stage-12/README.md)
* **`phase-5/` — Equivalence Checking** *(Weeks 25–28)*
  * [Stage 13: Combinational Equivalence, Symbolic Simulation & Bridge to Software](./phase-5/stage-13/README.md)
  * [Stage 14: Translation Validation & Verified Compilers (Alive2 & CompCert)](./phase-5/stage-14/README.md)
* **`phase-6/` — Formal Synthesis & Final Capstone Project** *(Weeks 29–32)*
  * [Stage 15: Reactive Synthesis (LTL, GR(1) & Strix)](./phase-6/stage-15/README.md)
  * [Stage 16: Program Synthesis (SyGuS) & Final Capstone Project](./phase-6/stage-16/README.md)

## Five Pillars of Formal Verification

1. **Theorem Proving & Deductive Methods:** SAT/SMT engines, first-order ATPs, auto-active Hoare-logic verifiers, and interactive proof assistants (Rocq/Lean 4).
2. **Model Checking:** Automated verification of concurrent, timed, and probabilistic systems with exact counterexample generation.
3. **Abstract Interpretation:** Sound static analysis over large codebases via complete lattices, Galois connections, and abstract domains.
4. **Equivalence Checking:** Rigorous behavioral comparison across circuits and translation validation in optimizing compilers (LLVM/Alive2).
5. **Formal Synthesis:** Automatic generation of reactive controllers and code routines that are correct by construction from specifications and grammars.
