# Stage 04: Automated Theorem Provers (ATP)

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## Why This Stage Matters

In Stage 03 we saw the limit of SMT solvers: as soon as a specification depends on **arbitrary quantifiers** ($\forall$ and $\exists$) chained across mathematical axioms, abstract algebra, or domain logic rules, heuristics such as *E-matching* become incomplete and return `unknown` [6]. **Automated Theorem Provers (ATPs)** tackle this exact problem: they operate over **full First-Order Logic (FOL) with equality**, providing **refutationally complete** calculi—if the conjecture is a logical consequence of the axioms, the ATP is guaranteed to find a proof in finitely many steps (bounded only by time and RAM) [17, 19].

Mastering ATPs also protects you from one of the most dangerous mistakes in formal modeling: proving "anything" from contradictory axioms (*Ex Falso Quodlibet*) or trivial ones (domain collapse to a single element) [31]. Moreover, understanding superposition and *splitting* prepares you to operate proof bridges such as **Sledgehammer** in Isabelle (Stage 06) [5].

## Overview

**Stage 04** (Weeks 7 and 8 of Phase 2) dissects the internal architecture of modern automated theorem provers [5, 6, 17, 19, 31]:
1. **Clausification & Refutation:** How to transform $\Gamma \cup \{\neg C\}$ into clauses via NNF, *miniscoping*, **Skolemization**, and CNF, connecting Herbrand's Theorem to saturation via resolution with **MGU** [17, 18, 19].
2. **Ordered Resolution & Superposition:** How to build equality in natively and orient rewrites with **KBO/LPO** term orderings and **demodulation**, avoiding the blowup of explicit congruence axioms [6, 17, 19].
3. **Given Clause, Vampire (AVATAR/ALASCA) & E Prover:** How the *Active* and *Passive* sets evolve in the **Otter** and **Discount** loops, how **AVATAR** couples a SAT/SMT engine to split clauses, and how **ALASCA** integrates quantified arithmetic [5, 6, 17, 19, 28].
4. **TPTP & Axiom Sanity Checks:** `cnf`/`fof`/`tff` syntax, the **SZS** ontology, and a 4-test protocol with **Mace4** / `--mode casc_sat` against contradictions and domain collapse [31].

---

## Prerequisites & Quick Symbol Glossary

Be sure to review unification, MGU, and Skolemization from **Phase 1 (Stage 02)**. Use this table as a quick reference:

| Symbol / Notation | Name | How to read in plain English | Quick Example |
| :--- | :--- | :--- | :--- |
| $\Gamma \models C$ | Semantic entailment | "From axioms $\Gamma$, conjecture $C$ always follows" | $\Gamma \cup \{\neg C\}$ is `UNSAT` |
| $\square$ or $\bot$ | Empty clause | "Explicit contradiction / end of refutation" | Resolving $P(a)$ with $\neg P(a)$ yields $\square$ |
| $sk(x)$ | Skolem function | "Existential witness depending on $x$" | $\forall x \exists y.\, R(x,y) \leadsto R(x, sk(x))$ |
| $\theta = \text{mgu}(s, t)$ | Most General Unifier | "Minimal substitution making $s$ and $t$ identical" | $\text{mgu}(P(x, a), P(b, y)) = \{x \mapsto b, y \mapsto a\}$ |
| $H_U$ / $H_B$ | Herbrand Universe & Base | "All variable-free terms / atoms constructible" | With `0`, `s(_)`: $H_U = \{0, s(0), s(s(0)), \dots\}$ |
| $l \succ r$ | Term ordering | "$l$ is strictly greater than $r$ under KBO/LPO" | `m(m(x,y),z) > m(x,m(y,z))` |
| `![X]:` / `?[X]:` | TPTP quantifiers | "For all `X`" ($\forall$) / "There exists `X`" ($\exists$) | Variables in **UPPERCASE**; constants in **lowercase** |
| `$o`, `$int`, `$tType` | Basic `tff` types | "Boolean, integer, and new abstract sort" | `user: $tType`, `level: user > $int` |

---

## Stage 04 Architecture Diagram

```mermaid
flowchart LR
    TPTP["TPTP Problem (fof / tff / cnf): Axioms Gamma + Conjecture C"] --> NEG["Negate Conjecture: S0 = Gamma U {NOT C}"]
    NEG --> CLAUS["Clausification (NNF -> Skolem -> PNF -> CNF) (Module 01)"]
    CLAUS --> GC["Given Clause Algorithm: Active vs. Passive (Module 03)"]
    GC --> SUP["Ordered Resolution & Superposition KBO/LPO (Module 02)"]
    SUP -->|"Demodulation & Subsumption"| GC
    GC <-->|"AVATAR: Splitting disjoint components"| AVA["Embedded SAT / SMT Engine"]
    GC -->|"Derives empty clause"| THM["SZS status Theorem (Run Sanity Checks! Module 04)"]
    GC -->|"Saturated / Mace4"| SAT["Finite Counterexample (Model |D| >= 2)"]
```

---

## Topic Index

| # | Document | Core Technical Focus | Direct Impact on Verification |
| :--- | :--- | :--- | :--- |
| **01** | [Clausification, Refutation & Saturation Proving](./01-clausification-and-refutation.md) | Pipeline NNF $\to$ *miniscoping* $\to$ Skolem $\to$ PNF $\to$ CNF, Herbrand Universe/Base, *lifting* with MGU, saturation, and redundancy elimination | Understand why negating the conjecture and searching for $\square$ avoids testing infinite models |
| **02** | [Ordered Resolution & Superposition Calculus](./02-ordered-resolution-and-superposition.md) | Simplification orderings (**KBO**, **LPO**), maximal literals, left/right Superposition, Factoring, *Demodulation*, and *Subsumption* | Eliminate the combinatorial blowup of explicit equality and congruence axioms in algebraic proofs |
| **03** | [Given Clause Algorithm, Vampire (AVATAR/ALASCA) & E Prover](./03-given-clause-vampire-e-prover.md) | *Active*/*Passive* evolution, fairness (weight vs. age), Otter vs. Discount loop, **AVATAR**, **ALASCA** & induction, E Prover, Prover9/Mace4 | Operate CASC-leading ATPs and understand how they combine superposition, SAT/SMT, and arithmetic |
| **04** | [TPTP Format & Axiom Sanity Checks](./04-tptp-and-axiom-sanity-checks.md) | `cnf`/`fof`/`tff` syntax, SZS ontology, Principle of Explosion (*Ex Falso Quodlibet*), domain collapse ($|D|=1$), and **Mace4** / `casc_sat` | Guarantee that a successful proof does not stem from contradictory axioms or degenerate models |

---

## Weekly Study Plan (Weeks 7 and 8)

* **Week 7 — Clausification, Superposition & First TPTP Theorems (Modules 01, 02, and 03):**
  * *Theory (4–5 h):* Manually carry out full clausification with Skolemization, compute **KBO** and **LPO** weights/precedences, and trace superposition steps and the *Given Clause* loop [17, 19].
  * *Practice (5–6 h):* Install **Vampire**, **E Prover**, and **Prover9 / Mace4** [5]. Write classic problems in TPTP `fof` (group theory axioms: uniqueness of identity/inverse and $(a \cdot b)^{-1} = b^{-1} \cdot a^{-1}$; partial orders and lattices).
  * *Debugging (2–3 h):* Inspect derivations (`--proof tptp` in Vampire; `--tstp-format` in E Prover) locating Skolemization, superposition, and demodulation steps [17, 19].
* **Week 8 — AVATAR/ALASCA, TFF & Sanity Checks (Modules 03 and 04):**
  * *Theory (4–5 h):* Study **AVATAR** *splitting*, **ALASCA** for quantified arithmetic, and axiomatization traps (*Ex Falso Quodlibet* and domain collapse) [6, 17, 31].
  * *Practice (5–6 h):* Model a typed arithmetic problem in `tff` on Vampire comparing `-av on` vs. `-av off` [6]; encode a custom domain (RBAC / business rules) and execute the full 4-test sanity battery [31].
  * *Debugging (2–3 h):* Use **Mace4** and `vampire --mode casc_sat` to construct non-trivial finite models ($|D| \ge 2$) and debug injected faults [5, 31].

---

## Deliverable Checklist

- [ ] **Paper Clausification & Superposition:** Step-by-step conversion to CNF with proper Skolemization and manual trace of KBO/LPO-oriented superposition.
- [ ] **Verified TPTP Proofs:** `.p` files (group theory and lattices) returning `% SZS status Theorem` in both Vampire and E Prover.
- [ ] **AVATAR / Strategy Comparison:** Logged runtime and generated clauses in Vampire comparing `-av on` vs. `-av off` and `discount` vs. `otter` modes.
- [ ] **Axiom Sanity Report:** Custom axiom set tested against all 4 checks (`$false` conjecture, absurd claim, $|D| \ge 2$ model in Mace4 / `casc_sat`, and true theorems).

---

## Navigation

* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Previous Stage:** [← Stage 03: SAT & SMT Solvers](../stage-03/README.md)
* **Start Reading:** [01 — Clausification, Refutation & Saturation Proving](./01-clausification-and-refutation.md)
* **Next Stage:** [Stage 05: Deductive Program Verification (*Auto-Active*) →](../stage-05/README.md)

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[18]** Automated Reasoning - Stanford Encyclopedia of Philosophy ([Article](https://plato.stanford.edu/archives/fall2016/entries/reasoning-automated/))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[28]** Experiments with Strategy Learning for E Prover ([PDF](https://lat.inf.tu-dresden.de/tcs-auth/proceedings/IJCAR12/proceedings/107512.pdf))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notes](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
