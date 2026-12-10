# Stage 12: Industrial Static Analysis Tools (Frama-C/Eva, Infer & IKOS)

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [32-Week Execution Schedule](../../schedule.md)

---

## Why This Stage Matters

In Stage 11, we built the mathematics of complete lattices, Galois Connections, numerical domains, and *widening*/*narrowing* over ideal mathematical variables [3, 43]. Real **C and C++ code**, however, does not operate on infinite mathematical integers $\mathbb{Z}$: it manipulates bytes in memory, pointers, fixed-width arithmetic (32/64 bits with undefined signed overflow), *casts*, *unions*, external libraries without source code, and millions of lines spread across dozens of headers [11, 48].

In safety-critical systems such as **Airbus (A380)** flight controllers and space software, a single *Runtime Error* (RTE) can be catastrophic [4, 48]. The commercial analyzer **Astrée** proved that abstract interpretation scales to hundreds of thousands of lines in aviation; because the sources for this curriculum do not include operational manuals for that proprietary tool, this stage adopts the open-source equivalent platform **Frama-C/Eva** [4, 11], integrating it with the deductive prover **WP** [50] and contrasting it with corporate- and aerospace-scale industrial engines (**Meta Infer**, **CodeContracts/Clousot**, and **NASA IKOS**) [41, 51].

---

## Prerequisites & Symbol Guide

This stage assumes mastery of Stage 11 concepts (over-approximation, *join* $\sqcup^\sharp$, *meet* $\sqcap^\sharp$, *widening* $\nabla$, *narrowing* $\triangle$, Octagons) and basic familiarity with C compilation (`gcc`, `#include`, pointers, and `struct`). All ABI, ACSL, and industrial analysis terms are explained from scratch in the modules below:

| Term / Symbol | Technical Meaning | How to read / interpret this in practice |
| :--- | :--- | :--- |
| **C ABI / `-machdep`** | *Application Binary Interface* / target architecture | Defines the byte width of `int`, `long`, and pointers (e.g., `x86_64` vs. `arm_eabi`) and *endianness* |
| **RTE (*Runtime Error*)** | Runtime error / *Undefined Behavior* | Division by zero, *signed overflow*, invalid pointer dereference, out-of-bounds array access, invalid *shift* [11, 48] |
| **`cvalue` / `ival`** | Base domain of Eva (region + offset) | Represents each pointer as `(base, offset)` where `offset` is interval + congruence (`ival`) [11] |
| **ACSL *Stub*** | Substitute contract `/*@ requires; assigns; ensures; */` | Describes modified memory and return values of external functions without source code [49] |
| **`-eva-slevel N`** | State-partitioning budget | Keeps up to $N$ separate abstract states per program point before merging with $\sqcup^\sharp$ [11, 49] |
| **`Valid` / `Unknown` / `Invalid`** | Property statuses in Frama-C | `Valid` = proved safe; `Unknown` = alarm (bug or false alarm); `Invalid` = definite error [11] |
| **WP (*Weakest Precondition*)** | Frama-C's deductive SMT engine (via Why3) | Discharges non-linear or quantified ($\forall k$) residual alarms using Alt-Ergo/Z3 [11, 50] |
| **Bi-Abduction** | Abduction + *Frame Inference* (Meta Infer) | Automatically infers required *heap* precondition and untouched remaining memory, without annotations [51] |

---

## Conceptual Architecture & Operational Flow

```mermaid
flowchart LR
    CodeC["Critical C Code + Headers"] -->|"1. CLI Prep (-cpp-extra-args, -machdep, ACSL Stubs, -save)"| Session["Normalized Session (.sav)"]
    Session -->|"2. RTE Plugin (-rte)"| Asserts["ACSL Safety Assertions (Div0, Overflow, Pointers, Arrays)"]
    Asserts -->|"3. Eva (-eva, -eva-slevel, Octagon/Gauges)"| Status{"Property Status"}
    Status -->|"Valid (~95-99%)"| Safe["Proved Free of RTE (Sound)"]
    Status -->|"Invalid"| Bug["Real Error Found"]
    Status -->|"Unknown (Residual Alarm)"| WP["4. Deductive WP Plugin (Alt-Ergo / Z3 / cvc5)"]
    WP -->|"Discharges Obligations Without Circularity"| Safe
    Scale["Corporate & Aerospace Scale C++/Java/.NET"] -.->|"Architectural Alternatives"| Tools["Meta Infer (Bi-abduction) / CodeContracts / NASA IKOS (LLVM IR)"]
```

---

## Topic Index

| # | Document | Tooling & Architectural Focus | Impact on Critical & Large-Scale Engineering |
| :--- | :--- | :--- | :--- |
| **01** | [Aerospace Context & Frama-C/Eva Architecture](./01-frama-c-eva-architecture.md) | Airbus A380, explicit **Astrée** documentary caveat, C ABI, `cvalue`/`ival` (base + bit-level offset), context/path sensitivity, and dead-branch pruning | Shows how Stage 11 theory adapts to pointers, `struct`s, *casts*, and real binary C semantics [4, 11, 47, 48] |
| **02** | [CLI Workflow, ACSL Stubs, RTE Plugin & Eva Tuning](./02-eva-cli-rte-and-tuning.md) | Complete tutorial with real C code: `-cpp-extra-args`, writing ACSL *stubs*, `-save`, exact `-rte` assertions, `-eva` before vs. after `-eva-slevel` and `octagon,gauges` | Step-by-step reproducible pipeline to isolate embedded code and eliminate false alarms while preserving *soundness* [11, 48, 49] |
| **03** | [Hybrid Synergy: Eva + WP for Residual Alarms](./03-hybrid-eva-and-wp.md) | Limits of numerical domains, acyclic Eva $\to$ WP witness handoff, consolidated `-report`, and memory-model bridge (`cvalue` vs. `Typed`) | Combines ~95–99% Eva automation with WP's SMT logical power to close 100% of critical properties [11, 35, 50] |
| **04** | [Large-Scale Analysis: Meta Infer, CodeContracts & NASA IKOS](./04-industrial-analyzers-infer-ikos.md) | Compositional and incremental analysis, step-by-step **bi-abduction** in Separation Logic, real `infer run` and `ikos` (LLVM IR) examples, and CodeContracts/Clousot | Contrasts aerospace *whole-program* verification with sub-minute CI/CD analysis across tens of millions of lines [3, 41, 51] |

---

## Weekly Plan (Weeks 23 and 24)

* **Week 23 — Frama-C/Eva Operational Mastery [11, 48, 49]:**
  * Read Modules **01** and **02** and verify the local Frama-C installation (`eva`, `rtegen`, `wp`).
  * Select or author the embedded C module (controller/filter with ring buffer and input pointer) and write conservative ACSL *stubs* in a `.h` file.
  * Run the full CLI pipeline: `-cpp-extra-args` $\to$ `-save` $\to$ `-rte` $\to$ baseline `-eva` (cataloging `Unknown` alarms) $\to$ tuning (`-eva-slevel`, `-eva-partition-history`, `-eva-domains equality,gauges,octagon`) and inspection in `frama-c-gui` / `ivette`.
* **Week 24 — Eva + WP Synergy & Industrial Scale (Infer / IKOS) [11, 41, 50, 51]:**
  * Read Modules **03** and **04**.
  * Add a non-linear or quantified (`\forall integer k`) property to the C module, discharge the residual alarm with `-wp` without circular dependencies, and audit `-report`.
  * Run `infer run` (or `ikos`) on a small C project with interprocedural defects (*null dereference* and *resource leak*) and compare annotation effort vs. guarantee strength.

---

## Deliverable Checklist

Upon completing **Phase 4 (Stage 12)**, confirm that you have:
- [ ] Critical C module with audited ACSL *stubs* and a reproducible CLI script (`-cpp-extra-args`, `-machdep`, `-rte`, `-eva`, `-save`);
- [ ] Documented before-vs.-after alarm comparison for Eva tuning (`-eva-slevel`, `gauges`, `octagon`);
- [ ] Consolidated report (`-report`) combining **Eva + WP** with 0 unjustified `Unknown` alarms and no circular dependencies;
- [ ] Practical execution log of **Meta Infer** (or **NASA IKOS**) automatically detecting interprocedural flaws without manual annotations;
- [ ] Explicit list of the *Trusted Computing Base* (TCB) and assumed hypotheses (*stubs*, memory model, and architecture).

---

## References

> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[35]** Introduction to C program proof with Frama-C and its WP plugin — Allan Blanchard ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
> * **[41]** CS615: Formal Specification and Verification of Programs — IIT Bombay ([Link](https://www.cse.iitb.ac.in/~supratik/courses/cs615/))
> * **[43]** The Compiler Science Behind Abstract Interpretation ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))
> * **[47]** On-the-fly Abstract Debugging for Frama-C/Eva — HAL ([PDF](https://cea.hal.science/cea-05673292/document))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[49]** A simple Eva tutorial, part 1 — Frama-C Blog ([Link](https://www.frama-c.com/2017/03/07/A-simple-Eva-tutorial-part-1.html))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))
> * **[51]** NYU, CIMS, CSCI-GA.3140-001, Spring 2019, Abstract Interpretation — Patrick Cousot ([Link](https://cs.nyu.edu/~pcousot/courses/spring19/CSCI-GA.3140-001/))

---

## Navigation

* **Previous:** [← Stage 11: Semantic Approximation Theory & Abstract Domains](../stage-11/README.md)
* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [32-Week Execution Schedule](../../schedule.md)
* **Start Reading:** [01 — Aerospace Context & Frama-C/Eva Architecture](./01-frama-c-eva-architecture.md)
* **Next Phase:** [Phase 5 — Stage 13: Combinational Equivalence, Symbolic Simulation & Bridge to Software →](../../phase-5/stage-13/README.md)
