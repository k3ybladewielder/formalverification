# Stage 13: Combinational Equivalence, Symbolic Simulation & Bridge to Software

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [32-Week Execution Schedule](../../schedule.md)

---

## Why This Stage Matters

Across Phases 1 to 4 of this curriculum, the central question of formal verification was always **vertical**: *"does this circuit or program satisfy a separate logical specification (a Hoare contract, an LTL/CTL formula, or an abstract invariant)?"* [4]. However, in day-to-day hardware and compiler engineering, writing a complete mathematical specification from scratch for every module can be just as labor-intensive—and just as error-prone—as writing the code itself [4].

**Equivalence Checking** answers a **horizontal** question: *"after optimizing, synthesizing, or rewriting a system $P_0$ into a new version $P_n$, do both versions still do the exact same thing?"* [4]. Instead of requiring a full abstract specification, we use the original version itself (simpler, readable, and trusted) as a living reference. This stage builds the foundations of that idea on combinational digital circuits, scales verification with symbolic simulation and ternary abstraction (`{0, 1, X}`), delineates the role of time/memory in sequential machines, and shows why, upon crossing the boundary into software compilers, strict equality must evolve into **asymmetric semantic refinement** [4, 15].

---

## Prerequisites & Symbol Guide

This stage assumes only basic propositional logic (Stage 1) and introductory familiarity with Z3 in Python (Stage 3). No prior experience with hardware synthesis or compiler design is required—every term is built from the ground up.

| Symbol / Notation | Name | How to read this in plain English |
| :--- | :--- | :--- |
| $P_0(\vec{x}),\; P_n(\vec{x})$ | Reference version and optimized version | "Output of the original circuit $P_0$ and the transformed circuit $P_n$ on input $\vec{x}$" |
| $P_n \Leftrightarrow P_0$ | Bi-implication / Logical equivalence | "$P_n$ returns `1` if and only if $P_0$ returns `1` for every input" |
| $a \oplus b$ | `XOR` gate (Exclusive OR) | "`1` when $a$ and $b$ differ; `0` when they are equal" |
| $M(\vec{x})$ | *Miter* circuit | "Difference detector: evaluates to `1` if there is at least one diverging output bit" |
| $\mathcal{T} = \{0, 1, X\}$ | Kleene ternary domain | "Bit `0`, bit `1`, or unknown/indeterminate value `X`" |
| $\sqsubseteq_i$ | Information partial order | "$X \sqsubseteq_i 0$ and $X \sqsubseteq_i 1$: `X` carries less information than `0` or `1`" |
| $M_0 \times M_n$ | Product machine | "System that runs $M_0$ and $M_n$ in parallel step by step on the same input" |
| $\Box \varphi$ | Temporal *Always* operator (LTL) | "Across all future clock cycles, property $\varphi$ remains true" |
| $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Semantic refinement | "Every observable behavior of target $P_{\text{tgt}}$ is permitted by source $P_{\text{src}}$" |

---

## Stage Overview and Flow

```mermaid
flowchart LR
    P0["Original Version P0 (Reference / RTL)"] --> Miter["Miter Circuit: M(x) = P0(x) XOR Pn(x)"]
    Pn["Optimized Version Pn (Gates / AIG)"] --> Miter
    Miter -->|"Tseitin + SAT / Fraiging"| Check{"Is M(x) = 1 UNSAT?"}
    Check -->|"Yes (UNSAT)"| Eq["Combinational Equivalence Proved: Pn <=> P0"]
    Check -->|"No (SAT)"| CEX["Concrete Counterexample x*"]
    P0 -->|"Symbolic Inputs + X"| STE["Ternary Symbolic Simulation {0, 1, X}"]
    STE -->|"X-free Output"| Sound["Sound Proof for Every Concrete Bit in X"]
    Eq -->|"Adding Flip-Flops and Time"| SEC["Sequential Equivalence: Product Machine + Bisimulation"]
    SEC -->|"Bridge to Compilers and UB"| Bridge["Asymmetric Software Refinement (Ptgt <= Psrc)"]
```

---

## Topic Index

| # | Document | Core Focus | Practical Impact & Deliverable |
| :--- | :--- | :--- | :--- |
| **01** | [Combinational Equivalence Checking (CEC) & Miter Construction](./01-combinational-equivalence-and-miters.md) | Boolean functions, proving the tautology $P_n \Leftrightarrow P_0$, step-by-step construction of the *miter* $M(\vec{x})$, reduction to UNSAT, Tseitin, AIGs, and *fraiging* | *Miter* checker in Python + Z3 comparing adders (*ripple-carry* vs. *carry-lookahead*) and extracting counterexamples [4] |
| **02** | [Symbolic Simulation & Ternary Abstraction `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md) | $2^k$ test explosion, symbolic simulation, complete Kleene tables (`NOT`, `AND`, `OR`, `XOR`, `MUX`), monotonicity, *X-pessimism*, and STE | *Dual-rail* ternary-symbolic simulator in Python + Z3 proving register reads with `X` data inputs [4] |
| **03** | [Sequential Equivalence (SEC) & Tooling Boundaries](./03-sequential-equivalence-concepts.md) | Circuits with *flip-flops* ($q_t$), *retiming*, product machine $M_0 \times M_n$, bisimulation relation, and explicit scoping of RTL tools | Clear boundary among CEC, SEC, and Model Checking, preserving the documentary calibration of the sources [4] |
| **04** | [Bridge to Software: From Boolean Equality to Refinement](./04-bridge-to-compiler-equivalence.md) | Why `x * 2` $\rightsquigarrow$ `x << 1` and `(x + 1) > x` $\rightsquigarrow$ `1` fail under Boolean equality due to *signed overflow* (UB), and formalization of $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Comparative technical note paving the way for Translation Validation (Alive2) and certified compilation (CompCert) [4, 15, 16] |

---

## Documentary Calibration for This Stage

> [!NOTE]
> **Explicit Documentary Gap (Hardware Sequential Equivalence):** The core curriculum sources rigorously detail combinational equivalence (CEC) and ternary symbolic simulation [4], without including operational manuals for dedicated industrial RTL SEC tools. For this reason, Module `03` consolidates the theory of *flip-flops*, *retiming*, product machines, and bisimulation with mathematical rigor, while the engineering practice for this pillar solidifies combinational/symbolic equivalence (Weeks 25–26) and directs industrial verification toward its most active software counterpart: **compiler Translation Validation** in Stage 14 [4, 15].

---

## Weekly Plan (Weeks 25 and 26)

* **Week 25 — Combinational Equivalence (CEC) & *Miter* Circuits:**
  * **Days 1–2:** Read Module `01` from scratch; manually construct the truth table of a *miter* for equivalent expressions (De Morgan's laws) and for a version with a subtle bug, observing how `XOR` and `OR` isolate the diverging bit.
  * **Days 3–4:** Implement and run the Python + Z3 *miter* comparator between the *ripple-carry* adder and the *carry-lookahead* adder (8, 16, and 32 bits), inject a defect into the circuit, and inspect the counterexample vector returned by Z3 [4].
  * **Day 5:** Experiment with the difference between bit-level modeling (`Bool` / Tseitin) and bit-vectors (`BitVec`) in Z3, recording execution times and memory usage [4, 25].
* **Week 26 — Ternary Symbolic Simulation, SEC & Bridge to Software:**
  * **Days 1–2:** Read Module `02`; manually fill in outputs from Kleene's tables (`0 AND X`, `X XOR X`, `MUX(X, 1, 1)`) and run the *dual-rail* simulator in Python + Z3 to prove register-bank reads with inactive inputs set to `X` [4].
  * **Days 3–4:** Read Modules `03` and `04`; trace the cycle-by-cycle table of a *retimed* circuit in the product machine (and check the bisimulation invariant in Python + Z3) and understand why `x * 2` vs. `x << 1` in C requires asymmetric refinement under Undefined Behavior [4, 15, 16].
  * **Day 5:** Write the comparative technical note completing the stage deliverable.

---

## How to Navigate Between This Stage and the Next

1. **If you have never seen digital circuits:** Start with Module `01` without skipping the *Concepts & Terminology* section; the logic-gate and adder examples are self-contained.
2. **To connect hardware and compilers:** After finishing Module `03`, read Module `04` focusing on the comparative table—it shows exactly how Kleene's `X` gives way to `undef`/`poison`/UB in Stage 14 [4, 15, 16].

---

## Deliverable Checklist

- [ ] Python + Z3 *miter* checker proving `UNSAT` for *ripple-carry* vs. *carry-lookahead* adders and generating a `SAT` counterexample for a buggy variant [4].
- [ ] *Dual-rail* ternary-symbolic simulator in Python + Z3 operating over `NOT`, `AND`, `OR`, `XOR`, and `MUX`, demonstrating safe `X` absorption and resolution of *X-pessimism* [4].
- [ ] Written analysis (1–2 pages) contrasting symmetric hardware equivalence ($P_n \Leftrightarrow P_0$), sequential equivalence by bisimulation over a product machine, and asymmetric compiler refinement ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) [4, 15, 16].

---

## Navigation

* **Previous:** [Stage 12: Industrial Static Analysis Tools (Frama-C/Eva, Infer & IKOS) ←](../../phase-4/stage-12/README.md)
* **Up:** [Roadmap Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Start Reading:** [01 — Combinational Equivalence Checking (CEC) & Miter Construction](./01-combinational-equivalence-and-miters.md)
* **Next Stage:** [Stage 14: Translation Validation & Verified Compilers (Alive2 & CompCert) →](../stage-14/README.md)
