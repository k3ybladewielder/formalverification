# Stage 07: Transition Systems & Temporal Logics (LTL & CTL)

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## Why This Stage Matters

Unit and integration tests execute **only a handful of scenarios chosen by the developer**. In sequential code that already leaves gaps; in concurrent systems—threads sharing memory, network protocols, or distributed services—the scheduler can interleave instructions in practically infinite ways. A race condition that only triggers when *Thread B* preempts *Thread A* right between reading and writing a counter may fail once in ten million production runs while passing 100% of CI tests.

Unlike the deductive methods of Phase 2 (which require a human to write loop invariants or proofs in assistants such as Rocq or Lean 4), **Model Checking** is a **fully automatic** technique [1, 14, 38]: you describe the system as a rigorous operational model—a **Transition System ($TS$)**—and express behavioral requirements over time in a **Temporal Logic** (**LTL** or **CTL**). The model checker systematically explores *all* possible interleavings and, if something fails, returns a concrete **counterexample** showing step by step how to reproduce the bug [1, 38].

**Stage 07 (Weeks 13 and 14)** builds the mathematical foundation of all model checking from the ground up: how to turn concurrent processes into Transition Systems, how to distinguish **safety**, **liveness**, and **fairness** properties, how to read and write LTL and CTL formulas without falling into semantic traps, and how automata over infinite words (**Büchi Automata**) automate temporal property verification [8, 14, 38].

---

## Prerequisites and Symbol Guide

No prior knowledge of modal logics or infinite-word automata is required; basic familiarity with sets and Boolean logic (Phase 1) is enough. Use this table as a quick reference throughout the stage:

| Symbol / Term | Name | Plain-English Reading | Intuitive Meaning |
| :--- | :--- | :--- | :--- |
| $TS$ | Transition System | "State-and-transition model" | Formal graph $(S, Act, \to, I, AP, L)$ describing everything the system can do [38] |
| $s \xrightarrow{\alpha} s'$ | Labeled transition | "From state $s$, via action $\alpha$, move to $s'$" | One atomic step of computation [38] |
| $AP$ and $L(s)$ | Atomic propositions and label | "Facts true in state $s$" | Observable properties (e.g., `crit_0`, `lock == 1`) [38] |
| $\Sigma^\omega$ / $(2^{AP})^\omega$ | Infinite words ($\omega$-words) | "Sequences that never terminate" | Continuous executions of reactive systems or protocols [38] |
| $TS_1 \parallel TS_2$ | Interleaving | "$TS_1$ asynchronously in parallel with $TS_2$" | One step from one process at a time, in arbitrary order [38] |
| $\Box \varphi$ / `G p` | *Always* / *Globally* | "**Always** $\varphi$ holds (throughout the future)" | Invariant across the entire execution [8, 38] |
| $\Diamond \varphi$ / `F p` | *Eventually* / *Finally* | "**Eventually** $\varphi$ will hold (at some point)" | Promise that something will happen sooner or later [8, 38] |
| $\bigcirc \varphi$ / `X p` | *Next* | "In the **next** state $\varphi$ holds" | Refers strictly to the immediately following state [38] |
| $\varphi \, U \, \psi$ | Strong *Until* | "$\varphi$ holds **until** $\psi$ occurs (and $\psi$ occurs)" | Guarantees continuity of $\varphi$ and mandatory occurrence of $\psi$ [38] |
| $\varphi \, W \, \psi$ | *Weak Until* | "$\varphi$ holds **until** $\psi$ occurs (or forever)" | Like `U`, but $\psi$ is not required to occur [38] |
| $\varphi \, R \, \psi$ | *Release* | "$\varphi$ **releases** $\psi$" | $\psi$ holds up to (and including) the moment $\varphi$ occurs [38] |
| $A$ / $E$ | Path quantifiers | "**For all** paths" / "**There exists** a path" | Used in CTL to reason over the tree of possible futures [38] |

---

## Stage Conceptual Flow

```mermaid
flowchart LR
    TS["01 — Transition Systems & Interleaving (TS = (S, Act, ->, I, AP, L))"] -->|"Generates Paths and Infinite Traces"| SLF["02 — Safety, Liveness & Fairness (Bad Prefix, Lasso, WF / SF)"]
    SLF -->|"Formalizes Requirements Unambiguously"| TEMP["03 — Temporal Logics (LTL, CTL & CTL*)"]
    TEMP -->|"Negates LTL Formula (¬φ)"| NBA["04 — Büchi Automata & Product (TS x A_¬φ + NDFS)"]
    NBA -.->|"Returns Counterexample (Lasso)"| TS
```

---

## Topic Index

| # | Document | Theoretical & Algorithmic Focus | Impact on Model Checking |
| :--- | :--- | :--- | :--- |
| **01** | [Transition Systems & Concurrency Models](./01-transition-systems-and-concurrency.md) | Tuple $TS = (S, Act, \to, I, AP, L)$, atomic step, *lost update* on a shared counter, interleaving ($TS_1 \parallel TS_2$), and *handshaking* | Operational foundation for translating concurrent code and protocols into verifiable graphs [38] |
| **02** | [Safety, Liveness & Fairness Properties](./02-safety-liveness-and-fairness.md) | *Deadlock* vs. *livelock* vs. *starvation*, bad prefixes (*safety*), *lassos* (*liveness*), Alpern–Schneider Theorem, and *Weak* vs. *Strong Fairness* | Prevents spurious starvation counterexamples caused by unrealistic schedulers [38] |
| **03** | [Temporal Logics: LTL, CTL & CTL*](./03-ltl-and-ctl-temporal-logics.md) | Operators $X, U, W, R, \Box/G, \Diamond/F$, quantifiers $A, E$, English $\leftrightarrow$ formula translation, and incomparability proof ($\Diamond\Box p$ vs. `AG EF p`) | Enables writing precise specifications and choosing between LTL and CTL engines [8, 38] |
| **04** | [Büchi Automata & Automata-Based LTL Model Checking](./04-buchi-automata-and-ltl-checking.md) | $\omega$-words, NBA, manual translation $\neg\varphi \mapsto \mathcal{A}_{\neg\varphi}$, synchronous product $TS \otimes \mathcal{A}_{\neg\varphi}$, and *Nested DFS* (NDFS) | Explains step by step how tools such as SPIN and NuSMV find *lassos* [8, 38] |

---

## Weekly Plan (Weeks 13 and 14)

* **Week 13 — Operational Foundations and Property Classification:**
  * Read modules **01** and **02** alongside Chapters 2 and 3 of Baier & Katoen [14, 38].
  * Construct on paper the $TS$ of a concurrent counter exhibiting *lost update*, and then the complete $TS$ of **Peterson's** algorithm or two processes sharing a **binary semaphore**.
  * Complete the classification exercise for 10 natural-language requirements across *safety*, *liveness*, *weak fairness*, and *strong fairness*, identifying bad prefixes and *lassos*.
* **Week 14 — Temporal Logics and Büchi Automata:**
  * Read modules **03** and **04** alongside Chapters 4, 5, and 6 of Baier & Katoen [8, 38].
  * Translate the 10 requirements from Week 13 into LTL and CTL, justifying the cases that exist in only one of the two logics ($\Diamond\Box p$ and `AG EF p`).
  * Manually construct the Büchi Automaton for $\neg(\Box\Diamond p) \equiv \Diamond\Box\neg p$, compute its product with the 3-state $TS$, and trace the NDFS algorithm step by step until it finds the counterexample *lasso*.

---

## Common Beginner Pitfalls in This Stage

1. **Confusing nondeterminism with probability:** In classical $TS$ models, two outgoing transitions from a state mean *"the model checker must explore both"*, not *"50% each"*.
2. **Trying to "fix" a *safety* bug with *fairness*:** Fairness (WF/SF) only filters infinite *liveness* cycles; it never eliminates a finite bad prefix [38].
3. **Translating $\Diamond\Box p$ as `AF AG p`:** In CTL, `AF AG p` is strictly stronger and fails on systems with loops that can postpone stabilization [38].

---

## Deliverable Checklist

Upon completing this stage, verify that you have mastered and delivered all items below [8, 14, 38]:

- [ ] Built the complete tuple $TS = (S, Act, \to, I, AP, L)$ (including $L(s)$ for every state) of Peterson's algorithm or a binary semaphore and mapped its reachable graph.
- [ ] Can explain with a concrete example the difference between *deadlock*, *livelock*, and *starvation*, and why *Weak Fairness* does not prevent *starvation* on a contended semaphore.
- [ ] Translated 10 English requirements into LTL and CTL, proving by counterexample why $\Diamond\Box p$ has no CTL equivalent and `AG EF p` has no LTL equivalent.
- [ ] Constructed the NBA $\mathcal{A}_{\Diamond\Box\neg p}$, computed the product $TS \otimes \mathcal{A}_{\Diamond\Box\neg p}$, and traced NDFS showing the accepted *lasso*.

---

## Navigation

* **Top:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Previous Stage:** [← Stage 06: Interactive Theorem Provers (ITP)](../../phase-2/stage-06/README.md)
* **Start Reading:** [01 — Transition Systems & Concurrency Models](./01-transition-systems-and-concurrency.md)
* **Next Stage:** [Stage 08: Explicit-State Model Checking (TLA+ & SPIN) →](../stage-08/README.md)
