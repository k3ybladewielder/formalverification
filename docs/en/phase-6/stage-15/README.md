# Stage 15: Reactive Synthesis (LTL, GR(1), and Strix)

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [Schedule](../../schedule.md)

---

## Why This Stage Matters

Up through Stage 14, all of our work followed the classic formal verification workflow: first the engineer writes the program or state model, and only then runs a verifier to answer *"does this code I already wrote satisfy the specification?"* [1, 4]. In **Formal Synthesis** (Weeks 29–32), we radically invert that question [7, 40]: we supply only the **mathematical specification** of the desired behavior so that the synthesizer **automatically generates** a controller or circuit that is **correct by construction**.

**Stage 15 (Weeks 29–30)** is dedicated to synthesizing **open reactive systems**—systems that interact continuously with an external world outside their control (bus arbiters, communication protocols, embedded controllers, and robots) [40]. Instead of testing or model-checking finished code, we model the problem as an **infinite two-player game** between an adversarial **Environment** and the **System** [40]. To overcome the theoretical complexity barrier of general LTL (**2EXPTIME-complete** [40, 57]), we master two complementary paths in modern engineering: the tractable **GR(1)** fragment solved in $O(mn|S|^2)$ in **Spectra** [40, 55, 56] and *on-the-fly* general LTL synthesis in **Strix (Owl)**, advancing all the way to synthesis modulo theories with infinite data in **TSL** [5, 57, 58, 63].

| Paradigm | Central Question | Primary Input | Primary Output |
| :--- | :--- | :--- | :--- |
| **Verification (Stages 1–14)** | *"Does this program I wrote satisfy the spec?"* | Code/Model $M$ + Spec $\varphi$ | Proof (`OK`) or bug counterexample |
| **Reactive Synthesis (Stage 15)** | *"Generate a controller that satisfies the spec by construction!"* [40] | Spec $\varphi$ only ($\mathcal{X} \uplus \mathcal{Y}$) | Mealy/Moore machine or counterstrategy [40] |

---

## Prerequisites and Quick Symbol Guide

Before starting the modules below, make sure you recall Linear Temporal Logic (**LTL**, Stage 7: operators $\Box$, $\Diamond$, $X$, $U$) and the basics of finite-state machines. The table below summarizes the symbols used step by step throughout Stage 15:

| Symbol / Term | Plain English Reading | Role in Reactive Synthesis |
| :--- | :--- | :--- |
| $\mathcal{X} \uplus \mathcal{Y}$ | Disjoint Inputs ($\mathcal{X}$) and Outputs ($\mathcal{Y}$) | $\mathcal{X}$ is controlled by the Environment; $\mathcal{Y}$ is controlled by the System [40] |
| $\Box p$ / `G p` | "Always $p$" (*Globally*) | Safety invariant holding at every step $t \ge 0$ |
| $\Diamond p$ / `F p` | "At some future step, $p$" (*Eventually*) | Progress or goal that must happen at least once in the future |
| $X\, p$ / `next(p)` | "In the next cycle, $p$" (*NeXt*) | Relates the current state $t$ to the immediately following state $t+1$ |
| $\Box\Diamond p$ / `G(F p)` | "Infinitely often $p$" | Fairness condition (recurrent *liveness*): $p$ never stops occurring |
| $\Diamond\Box p$ / `F(G p)` | "From some point onward, always $p$" | Permanent stabilization (outside pure GR(1)) [57] |
| $\varphi^E \rightarrow \varphi^S$ | "If the Environment satisfies $\varphi^E$, the System guarantees $\varphi^S$" | *Assume-guarantee* contract in the GR(1) fragment [40, 55] |
| $\mu Z.\, F(Z)$ / $\nu Z.\, F(Z)$ | Least ($\mu$) and greatest ($\nu$) fixed point | $\mu$ computes finite reachability; $\nu$ computes infinite invariance [40] |
| $\text{Attr}_i(T)$ | Player $i$'s attractor set toward $T$ | States from which Player $i$ can force reaching $T$ against the opponent [57] |

```mermaid
flowchart LR
    Spec["Reactive Specification (LTL or GR(1))"] --> Split{"Logical Fragment"}
    Split -->|"GR(1): phi_E -> phi_S"| Spectra["Spectra (mu-Calculus Fixed Points)"]
    Split -->|"General LTL (TLSF / LTL)"| Owl["Strix + Owl (Decomposition + DPA)"]
    Spectra -->|"O(mn|S|^2) Symbolic"| Check1{"Realizable?"}
    Owl -->|"On-the-Fly Parity Games"| Check2{"Realizable?"}
    Check1 -->|"Yes"| Mealy["Mealy / Moore Controller Correct by Construction"]
    Check2 -->|"Yes"| Mealy
    Check1 -->|"No"| Counter["Environment Counterstrategy / Unrealizable Core"]
    Check2 -->|"No"| Counter
    TSL["TSL (Synthesis Modulo Theories)"] -.->|"Temporal Control + Infinite Data"| Owl
```

---

## Topic Index

| # | Document | Theoretical & Algorithmic Focus | Practical & Tooling Impact |
| :--- | :--- | :--- | :--- |
| **01** | [Infinite Two-Player Games and Realizability](./01-reactive-games-and-realizability.md) | Verification vs. synthesis, open vs. closed systems, game arena, attractors, **realizability** vs. satisfiability, Mealy/Moore | Detecting contradictions in requirements before writing code via Environment counterstrategies [40] |
| **02** | [General LTL Complexity (2EXPTIME) and Parity Games](./02-ltl-synthesis-complexity-and-parity-games.md) | Why NBA fails in games, DBA vs. DPA, Safra/Piterman determinization, **2EXPTIME-complete**, parity and Zielonka | Understanding the barrier that motivates polynomial fragments (GR(1)) and *on-the-fly* engines [8, 40, 57] |
| **03** | [GR(1) Fragment, $\mu$-Calculus, and Spectra Specifications](./03-gr1-synthesis-and-spectra.md) | *Assume-guarantee* structure ($\varphi^E \rightarrow \varphi^S$), fixed points ($\mu/\nu$) in $O(mn|S|^2)$, Dwyer et al. patterns | Synthesis and unrealizability debugging in `.spectra` (`spectra-tutorial`) [8, 40, 53, 55, 56] |
| **04** | [Modern General LTL Synthesis in Strix (Owl) and TSL](./04-strix-owl-and-tsl.md) | LTL decomposition, translation via **Owl**, concurrent *on-the-fly* parity games, TLSF/AIGER format, and **TSL** | General LTL synthesis outside GR(1) with **Strix** (SYNTCOMP champion) and data-aware synthesis [5, 57, 58, 63] |

---

## Weekly Plan (Weeks 29 and 30)

* **Week 29 — Foundations of Games and GR(1) Synthesis in Spectra:**
  * Read Modules **01** and **03** in depth, practicing manual attractor computation on a 2-player arena and distinguishing satisfiability from realizability [40].
  * Study the examples in the `spectra-tutorial` repository [56], write a complete `.spectra` specification (e.g., a 2–3 client arbiter or traffic-light/elevator controller), and intentionally trigger a conflict to inspect the *unrealizable core* [56].
* **Week 30 — LTL Complexity, Parity Games, and Strix/TSL:**
  * Read Modules **02** and **04**, manually tracing a small parity game and understanding the $\text{LTL} \to \text{NBA} \to \text{DPA}$ pipeline [57].
  * Run **Strix** on formulas with stabilization (`F(G(...))`) and `.tlsf` files, exporting and inspecting the generated transducers in `--dot` and AIGER (`.aag`) [57, 58].

---

## Deliverable Checklist

- [ ] Differentiate in writing between **satisfiability** and **realizability** with a causality counterexample (e.g., $\Box(\text{ack} \leftrightarrow X\,\text{req})$).
- [ ] Manually solve a small parity or safety game by computing attractors $\text{Attr}_1(T)$.
- [ ] Synthesize a working controller in `.spectra` (e.g., a fair arbiter with `asm` and `gar`) and document an **unrealizable** case repaired via unrealizable-core diagnosis [56].
- [ ] Synthesize an LTL specification outside GR(1) (containing `F(G(...))` or free nesting) via **Strix** (`--tlsf` or `-f`), generating and visually validating the Mealy transducer in `.dot`/`.aag` [57, 58].

---

## How to Study This Stage Without Pitfalls

1. **Do not confuse satisfiability with realizability:** Always ask *"does the System need to know the Environment's future input to respond now?"*. If it does, the specification is unrealizable even when a valid cooperative trace exists [40].
2. **Write assumptions (`asm`) sparingly in Spectra:** Overly strong assumptions can let the System win "vacuously" by forcing the Environment to break its own rules [40, 56].
3. **Always inspect the extracted machine:** When generating a `.dot` or `.aag` file in Strix, manually simulate 3 or 4 input/output cycles to confirm that the Mealy semantics match your engineering intent [57, 58].
4. **Choose the right engine for the problem:** Use **Spectra** when the specification fits $\varphi^E \rightarrow \varphi^S$ (huge scaling gains with BDDs and *unrealizable core* diagnostics), and use **Strix** when you need $\Diamond\Box$ or unrestricted LTL nesting [40, 57].

### Connection to the Next Stage
By completing Stage 15, you can synthesize infinite-horizon controllers over Boolean states. In [Stage 16](../stage-16/README.md), we apply synthesis to generate **functional code and invariants** over integers and bit-vectors (**SyGuS**, **cvc5**, and **Rosette**) and bring all phases of the course together in the **Capstone**.

---

## Navigation

* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [Schedule](../../schedule.md)
* **Start Reading:** [01 — Infinite Two-Player Games and Realizability](./01-reactive-games-and-realizability.md)
* **Previous Stage:** [← Stage 14: Translation Validation and Verified Compilers](../../phase-5/stage-14/README.md)
* **Next Stage:** [Stage 16: Program Synthesis (SyGuS) and Final Capstone Project →](../stage-16/README.md)
