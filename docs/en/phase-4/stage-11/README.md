# Stage 11: Semantic Approximation Theory & Abstract Domains

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [32-Week Execution Schedule](../../schedule.md)

---

## Why This Stage Matters

Software testing executes a program on **a few dozen or a few thousand inputs** chosen by humans or random generators—yet a real program with 32- or 64-bit integer variables admits trillions or infinitely many possible inputs [1]. Conversely, *model checking* (Phase 3) attempts to explore the state space exactly, risking memory exhaustion or non-termination whenever the program manipulates unbounded integers or long loops [1, 3].

**Abstract Interpretation**, formulated by Patrick and Radhia Cousot in 1977, resolves this impasse by replacing **individual concrete values** with **compact abstract sets** (such as signs, intervals $[l, u]$, or linear constraints $\pm x \pm y \le c$) and executing the program directly over those sets [3, 43]. By deliberately sacrificing completeness (accepting occasional **false alarms**), it delivers analyses that are **100% automatic, always terminating, and *sound***—that is, **free of false negatives** within model assumptions, scaling to industrial codebases of millions of lines [1, 3, 4].

**Stage 11 (Weeks 21 and 22)** builds the complete mathematical foundation of this theory from the ground up: order theory, complete lattices, fixed points, Galois Connections, the spectrum of numerical domains, acceleration via *widening*/*narrowing*, and the modern duality with under-approximation logics (*Incorrectness Logic*) [3, 43].

---

## Prerequisites & Symbol Guide

No prior background in order theory or abstract algebra is required: each module defines every symbol step by step with numerical examples. Basic familiarity with control-flow graphs (`if/else`, `while`) and elementary set notation ($\in, \subseteq, \cup, \cap, \emptyset, \mathbb{Z}$) is sufficient.

| Symbol | Technical Name | How to read this in plain English | Practical Meaning in Static Analysis |
| :--- | :--- | :--- | :--- |
| $\mathcal{P}(\Sigma)$ | Power set of $\Sigma$ | "Set of all subsets of states" | Every possible group of memory states at a program point [3, 43] |
| $\sqsubseteq$ / $\sqsubseteq^\sharp$ | Partial order (concrete / abstract) | "Is more precise than" / "is contained in" | Compares precision: $[1, 2] \sqsubseteq^\sharp [0, 5]$ (tighter = more precise) |
| $\sqcup$ / $\sqcup^\sharp$ | Supremum (*join*) | "Merge" or "conservative union" | Combines two branches after an `if/else`: $[1, 2] \sqcup^\sharp [5, 7] = [1, 7]$ |
| $\sqcap$ / $\sqcap^\sharp$ | Infimum (*meet*) | "Intersection" or "constraint filter" | Filters a state by a guard `x < 5`: $[0, 10] \sqcap^\sharp (-\infty, 4] = [0, 4]$ |
| $\bot$ / $\bot^\sharp$ | *Bottom* (least element) | "Empty state" / "unreachable code" | No concrete state reaches this point (dead branch) |
| $\top$ / $\top^\sharp$ | *Top* (greatest element) | "Any possible value" / "no information" | The analyzer cannot constrain the variable (e.g., $[-\infty, +\infty]$) |
| $\alpha(c)$ | Abstraction function | "Best abstract summary of set $c$" | Converts concrete states into a compact representation: $\alpha(\{-3, 2, 7\}) = [-3, 7]$ |
| $\gamma(a)$ | Concretization function | "All real values represented by $a$" | Expands an abstract summary into concrete states: $\gamma([1, 3]) = \{1, 2, 3\}$ |
| $F$ / $F^\sharp$ | Transformer (concrete / abstract) | "Execution step over states" | Updates values before $\to$ after statements and branches |
| $\nabla$ | *Widening* | "Accelerated jump to guarantee termination" | Extrapolates unstable loop bounds (e.g., $[0,0] \nabla [0,1] = [0, +\infty)$) |
| $\triangle$ | *Narrowing* | "Descending post-fixpoint refinement" | Uses loop guards to recover lost bounds (e.g., $[0, +\infty) \triangle [0, 10] = [0, 10]$) |

---

## Conceptual Architecture Diagram

```mermaid
flowchart LR
    Concrete["Concrete Collecting Semantics C = P(Sigma)"] -->|"Abstraction alpha"| Abstract["Abstract Domain A (Signs, Intervals, Octagons, Polyhedra)"]
    Abstract -->|"Concretization gamma"| Concrete
    Abstract -->|"Abstract Transformer F#"| Fixpoint["Lattice Fixed-Point Iteration"]
    Fixpoint -->|"Infinite Chains -> Widening (nabla)"| Widened["Sound Post-Fixpoint (lfp F <= gamma(a))"]
    Widened -->|"Narrowing (triangle) + Partitioning"| Refined["Reduced Alarms (Fewer False Positives)"]
    Under["Under-Approximation Logics (Incorrectness Logic)"] -.->|"Complement: 0 False Positives"| Refined
```

---

## Topic Index

| # | Document | Theoretical & Mathematical Focus | Practical Impact on Static Analysis |
| :--- | :--- | :--- | :--- |
| **01** | [Complete Lattices, Fixed Points & Collecting Semantics](./01-complete-lattices-and-fixed-points.md) | From-scratch construction of the Signs lattice (Hasse diagram), partial orders, $\sqcup, \sqcap, \bot, \top$, collecting semantics $\mathcal{P}(\Sigma)$, Knaster–Tarski, and manual Kleene iteration | Formalizes what it means to "execute over sets of values" and shows why exact computation is impossible in general [1, 3, 43] |
| **02** | [Galois Connections & Soundness Theorem](./02-galois-connections-and-soundness.md) | Pair $(\alpha, \gamma)$ between $\mathcal{P}(\mathbb{Z})$ and Intervals with explicit numerical verification, *sound* vs. *unsound* transformers, Fundamental Approximation Theorem | Mathematically guarantees that any abstract post-fixpoint covers 100% of real states, eliminating false negatives [3, 43] |
| **03** | [Spectrum of Abstract Domains: Non-Relational & Relational](./03-abstract-domains-spectrum.md) | Complete table of interval arithmetic ($+, -, \times, /$ with $0$ in the divisor), failures on `y = x` and `if (i < n) a[i]`, $(x, y)$ geometry of Zones/Octagons/Polyhedra, and Reduced Product | Explains the cost–precision trade-off ($O(n)$ vs. $O(n^3)$ vs. exponential) and how relational domains eliminate false alarms [3, 43] |
| **04** | [Widening, Narrowing, Partitioning & Under-Approximation](./04-widening-narrowing-and-underapproximation.md) | Line-by-line trace of `while (i < 10) i++` (without $\nabla$, with $\nabla$ in 2 steps, and with $\triangle$), full Python analyzer, and *Incorrectness Logic* | Guarantees finite termination on real loops, recovers exact bounds, and contrasts *sound* proofs with zero-false-positive detectors [1, 3, 43] |

---

## Weekly Plan (Weeks 21 and 22)

* **Week 21 — Algebraic Foundations, Galois & Interval Engine [43]:**
  * Read Modules **01** and **02** alongside the opening chapters of *Static Program Analysis* (Møller & Schwartzbach) and notes from *Principles of Abstract Interpretation* (Cousot) [43].
  * Derive on paper the Hasse diagram of the Signs domain and manually verify the adjunction condition $\alpha(c) \sqsubseteq^\sharp a \iff c \sqsubseteq \gamma(a)$ on concrete examples.
  * Implement the core `Interval` class in Python (`join`, `meet`, `add`, `sub`, `mul`, `div` with safe zero handling).
* **Week 22 — Relational Domains, *Widening*/*Narrowing* & Deliverable [3, 43]:**
  * Read Modules **03** and **04**, reproducing geometrically in the $(x, y)$ plane the difference between Boxes (Intervals), Zones, Octagons, and Polyhedra.
  * Integrate `widen` ($\nabla$) and `narrow` ($\triangle$) into the Python control-flow graph (CFG) abstract interpreter for the `while` mini-language.
  * Run the comparative experiments (`while (i < 10)` and `while (i < 100)`) and write the technical note comparing Intervals vs. Octagons on `if (i < n) a[i]`.

---

## Deliverable Checklist

Upon completing Stage 11, confirm that you have:
- [ ] Manual Hasse diagram of the Signs lattice and Galois Connection verification table for Intervals;
- [ ] Functional and tested didactic static analyzer in Python (`Interval` + CFG interpreter with assignments, `assume`, and `while` loops);
- [ ] Execution log demonstrating: (1) step-by-step iteration without *widening*; (2) accelerated convergence with *widening* ($\nabla$) to $[0, +\infty)$; and (3) exact bound recovery via *narrowing* ($\triangle$);
- [ ] Short technical note demonstrating step by step why Intervals emit a false alarm on `if (i < n) a[i]` and how Octagons ($i - n \le -1$) eliminate the alarm;
- [ ] Summary table contrasting Over-Approximation (Cousot & Cousot) and Under-Approximation (O'Hearn's *Incorrectness Logic*).

---

## References

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation — and core texts *Static Program Analysis* (Møller & Schwartzbach) and *Principles of Abstract Interpretation* (P. Cousot) ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))

---

## Navigation

* **Previous:** [← Stage 10: Software Model Checking (CEGAR), Real-Time, Hybrid & Stochastic Systems](../../phase-3/stage-10/README.md)
* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md) | [32-Week Execution Schedule](../../schedule.md)
* **Start Reading:** [01 — Complete Lattices, Fixed Points & Collecting Semantics](./01-complete-lattices-and-fixed-points.md)
* **Next Stage:** [Stage 12: Industrial Static Analysis Tools (Frama-C/Eva, Infer & IKOS) →](../stage-12/README.md)
