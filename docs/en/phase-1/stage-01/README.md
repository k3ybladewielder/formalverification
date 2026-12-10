# Stage 01: Propositional Logic, Circuits & Decidability Limits

[Back to Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)

---

## 1. Why This Stage Matters

Testing software the traditional way—running a suite of test cases and checking whether the output matches—only proves that the program works for **those specific inputs**. A safety-critical bug in a flight controller, a payment protocol, or a CPU chip can hide in the single input combination out of $2^{64}$ possibilities that no unit test ever sampled.

**Formal verification** overcomes this limitation by replacing test sampling with **exhaustive mathematical proof**: instead of running the program a few times, we translate the system and its safety rule into logical formulas and prove mathematically that **no** combination of inputs can violate the rule [1].

This **Stage 01 (Weeks 1–2)** builds the complete foundation from absolute zero [1, 4, 18]:
* How to translate business rules, `if/else` branches, and hardware gates into Boolean formulas;
* How to convert any formula into **Conjunctive Normal Form (CNF)** in linear size (via the Tseitin transformation), the standard input format required by industrial SAT solvers;
* How a machine automatically deduces contradictions using the **Resolution Calculus**;
* And where the mathematical boundary lies between what can be verified 100% automatically (finite systems) and what is fundamentally undecidable (arbitrary programs), explaining why the field is divided into five major tool families [1, 4].

---

## 2. Prerequisites & Quick Leveling (Symbol Glossary)

You do **not** need prior coursework in mathematical logic or theory of computation before starting. Use the table below as a quick-reference dictionary while reading the four modules:

| Symbol / Term | How to read this in plain English | Practical meaning in computing |
| :--- | :--- | :--- |
| $\top$ and $\bot$ (or $\square$) | "True" (*top*) and "False" (*bottom*) | The only two Boolean values (`True`/`1` and `False`/`0`); $\square$ denotes the empty clause (contradiction). |
| $\neg p$ | "Not $p$" (negation) | Flips the bit: if $p = 1$, $\neg p = 0$ (equivalent to `!p` in C or `not p` in Python). |
| $p \land q$ and $\bigwedge$ | "$p$ and $q$" / "AND of all terms" | True only when **all** operands are true (`&&` / `all(...)`). |
| $p \lor q$ and $\bigvee$ | "$p$ or $q$" / "OR of all terms" | True when **at least one** operand is true (`\|\|` / `any(...)`). |
| $p \oplus q$ | "$p$ exclusive-or $q$" (XOR) | True when $p$ and $q$ have **different** values (`p != q`). |
| $p \rightarrow q$ | "If $p$, then $q$" (implication) | Contractual promise: fails only when $p$ is true and $q$ is false ($\neg p \lor q$). |
| $p \leftrightarrow q$ | "$p$ if and only if $q$" | Equivalence: $p$ and $q$ have the exact same Boolean value (`p == q`). |
| $\equiv$ and $\equiv_{\text{sat}}$ | "Equivalent" and "Equisatisfiable" | $\equiv$: same truth table; $\equiv_{\text{sat}}$: both are SAT or both are UNSAT (even with extra variables). |
| $\in$ and $\mathcal{P}$ | "Belongs to" and "Set of atoms" | $p \in \mathcal{P}$ means "$p$ is one of the Boolean variables of the problem". |
| $\nu \models \varphi$ | "Assignment $\nu$ satisfies $\varphi$" | If we substitute each variable with the bit chosen in $\nu$, formula $\varphi$ evaluates to `True`. |
| $S \vdash C$ | "From $S$, $C$ is syntactically derived" | By applying mechanical rewrite rules to the formulas in $S$, we arrive at $C$. |
| **AST / DAG** | Abstract Syntax Tree / Directed Acyclic Graph | Cycle-free node structure used by compilers to represent expressions. |

---

## 3. Conceptual Flow of Stage 01

```mermaid
flowchart LR
    Problem["System / Circuit / Loop-Free Code"] -->|"Boolean Modeling (Module 02)"| Prop["Propositional Formula φ"]
    Prop -->|"NNF + Tseitin Transformation (Module 01)"| CNF["Linear CNF in DIMACS Format"]
    CNF -->|"Refutation Proof ¬φ (Module 03)"| Res["Resolution → Empty Clause ⊥"]
    Prop -->|"State Space Size (Module 04)"| Bound{"Finite vs. Infinite?"}
    Bound -->|"Finite"| Dec["Decidable (NP-complete for SAT)"]
    Bound -->|"Infinite (General Programs)"| Undec["Undecidable (Halting / Rice) → Deductive, BMC, or Abstract"]
```

---

## 4. Topic Index

| # | Module | Conceptual Focus | Impact on Formal Verification |
| :--- | :--- | :--- | :--- |
| **01** | [Propositional Syntax, Semantics & CNF (Tseitin)](./01-propositional-syntax-semantics-and-cnf.md) | Connectives, valuations, refutation, NNF, naive CNF vs. Tseitin, and DIMACS format | Input foundation for every SAT/CDCL solver and *bit-blasting* encoder |
| **02** | [Propositional Modeling of Circuits & Control](./02-circuits-and-control-modeling.md) | Wires as variables, Half/Full-Adder, multiplexers (`ite`), and SSA form | Exact translation of combinational hardware and loop-free code paths into logic |
| **03** | [Propositional Resolution Calculus](./03-propositional-resolution.md) | Resolution rule, unit resolution, subsumption, completeness, and $PHP_n^{n+1}$ | Inferential engine behind clause learning (CDCL) and ATPs |
| **04** | [Decidability Boundary & Verification Spectrum](./04-decidability-and-verification-spectrum.md) | Finite vs. infinite systems, Cook–Levin, Halting Problem, Rice's Theorem, and trilemma | Explains why 5 tool families exist and when to choose each one |

---

## 5. How to Study This Stage (Practical Method)

1. **Read every formula aloud:** every module includes a *"How to read this in plain English"* note and a small concrete example right below each mathematical formula. Never skip a symbol without checking its meaning in the Symbol Glossary above.
2. **Trace on paper before running code:** do at least one NNF $\to$ Tseitin conversion (Module 01) and one resolution derivation (Module 03) by hand—this builds the intuition that SAT/SMT engines automate later.
3. **Run the Python scripts locally:** all presented algorithms (Tseitin-to-DIMACS encoder, 2-bit adder, and resolution solver) are self-contained in standard Python 3 with no external dependencies.

---

## 6. Step-by-Step Weekly Plan (Weeks 1 and 2)

* **Week 1 — Language, Circuits & Encoding (10–12 h):**
  1. **Days 1–2:** Read **Module 01**, perform the NNF $\to$ CNF conversion of at least two small formulas by hand, and understand why distributivity blows up to $2^n$ while Tseitin grows as $O(n)$.
  2. **Days 3–4:** Run the Python Tseitin-to-DIMACS encoder script from Module 01; inspect the generated `.cnf` files and experiment with adding `Iff`.
  3. **Days 5–6:** Read **Module 02**, draw the complete truth table of the *Full-Adder* (8 rows), and translate a small C snippet with `if/else` into SSA equations using `ite` multiplexers, identifying the SAT vs. UNSAT cases.
* **Week 2 — Mechanical Inference & Theoretical Boundaries (10–12 h):**
  1. **Days 1–3:** Read **Module 03**, manually trace resolution derivations (including the case where unit resolution gets stuck), and run the Python solver on $PHP_2^3$ and $PHP_3^4$.
  2. **Days 4–5:** Read **Module 04**, follow the diagonalization proof of the Halting Problem step by step, and write your own justification for each row of the 6-problem matrix.
  3. **Day 6:** Review every item in the **Deliverable Checklist** below before moving on to Stage 02.

---

## 7. Deliverable Checklist (Weeks 1 and 2)

Upon completing this stage, you should be able to confidently demonstrate the four milestones below:

- [ ] **Manual & Automated CNF Conversion:** Reduced an implication formula and a DNF formula to CNF via Tseitin [4], generating a valid `.cnf` file in DIMACS format.
- [ ] **Hardware & Software Modeling:** Modeled a 2-bit adder or comparator circuit and an `if/else` snippet in SSA, identifying the exact counterexample when a bug is present (SAT) and the proof when the bug is fixed (UNSAT).
- [ ] **Resolution Refutation:** Derived the empty clause $\square$ ($\bot$) by hand in a refutation proof [18] and tested the Python solver with tautology elimination and subsumption.
- [ ] **Decidability Matrix:** Classified the 6 concrete verification problems by state space, decidability, complexity, and applicable tool family [1].

---

## Navigation

* **Up:** [Overview](../../README.md) | [Complete Syllabus](../../syllabus.md)
* **Start Reading:** [01 — Propositional Syntax, Semantics & CNF (Tseitin)](./01-propositional-syntax-semantics-and-cnf.md)
* **Next Stage:** [Stage 02: First-Order Logic, Functional Programming & Dependent Types →](../stage-02/README.md)
