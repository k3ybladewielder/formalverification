# 03 — Given Clause Algorithm, Vampire (AVATAR/ALASCA) & E Prover

[Stage Index](./README.md) | [Previous: 02 — Ordered Resolution & Superposition Calculus](./02-ordered-resolution-and-superposition.md) | [Next: 04 — TPTP Format & Axiom Sanity Checks](./04-tptp-and-axiom-sanity-checks.md)

---

Having the Superposition rules (Module 02) still does not tell the computer **how to manage the search**: after 10 seconds of execution, a prover may have generated **50,000 clauses**. If it combines them randomly, it loses completeness; if it only combines the smallest ones first and ignores a size-12 clause essential to the proof forever, it stalls indefinitely; and if it receives clauses full of disconnected "OR"s (such as $P(x) \lor Q(y) \lor R(z)$) or arithmetic inequalities ($\forall x.\, x > 0 \rightarrow f(x) > f(x-1)$), pure superposition suffers combinatorial explosion.

All major modern ATPs—**Vampire**, **E Prover**, and **Prover9**—organize the engine around the ***Given Clause*** algorithm, using term indexing to look up unifications in microseconds and, in Vampire's case, supercharging the search with **AVATAR** and **ALASCA** [5, 6, 17, 19].

---

## Core Concepts & Terminology

* ***Given Clause* Algorithm:** Central saturation loop partitioning clauses into two disjoint sets [17, 19]:
  * ***Passive* (Unprocessed):** Initial or newly derived clauses waiting for their turn to be selected.
  * ***Active* (Processed):** Clauses already chosen as *given clauses* that have performed all possible inferences among themselves.
* **Fairness — Weight vs. Age Ratio:** If the algorithm *always* picked the clause with the fewest symbols (syntactic weight), a slightly larger clause needed for refutation could wait forever (*starvation*). To guarantee completeness, ATPs alternate selections using a **weight/age ratio** (e.g., pick 5 lightest clauses and then 1 oldest clause from the FIFO queue!) [17, 19].
* **Term Indexing:** Tree-based data structures (such as *Discrimination Trees* and *Substitution Trees*) allowing the prover to retrieve all clauses in *Active* that unify with a given term without scanning 100,000 clauses one by one!
* **Otter Loop vs. Discount Loop:** The two primary engineering variants of *Given Clause* [17, 19]:
  * **Otter Loop:** Both *Active* and *Passive* enter the simplification indices (*forward/backward demodulation* and *subsumption*). Clears redundancies earlier, but consumes heavy RAM and CPU indexing millions of *Passive* clauses that may never be selected.
  * **Discount Loop:** **Only *Active*** enters the simplification indices! Clauses in *Passive* sit in a compact unindexed queue until selected. Much faster and leaner on large problems (default in Vampire and E Prover).
* **Vampire:** Leading automated theorem prover of the **CASC** competition for 15 years, developed by Andrei Voronkov and Laura Kovács [5, 17, 19].
* **AVATAR (*Advanced Vampire Architecture for Theories and Resolution*):** Integrates a **SAT/SMT** solver into the superposition loop to *split* clauses whose components share no variables—keeping tiny clauses in the superposition core while delegating Boolean case splits and *ground* theories to SAT/SMT [6, 17].
* **ALASCA & Structural Induction:** Recent calculus integrated into Vampire combining superposition directly with **quantified linear arithmetic** and automatic **structural induction** schemas over lists and naturals [6, 17].
* **E Prover:** Open-source equational theorem prover (Stephan Schulz) renowned for modularity and automatic strategy selection via machine learning (*strategy learning*) [5, 28].
* **Prover9 / Mace4:** Classic pairing where **Prover9** searches for first-order proofs and **Mace4** searches for **finite counterexamples** (models of size $1, 2, 3, \dots$) in parallel [5].

---

## 1. How *Active* and *Passive* Evolve: Otter Loop vs. Discount Loop

```mermaid
flowchart TD
    INIT["Passive = Initial Clauses; Active = {}"] --> EMPTY{"Passive empty?"}
    EMPTY -->|"Yes"| SAT(["Saturated: Axioms are Satisfiable!"])
    EMPTY -->|"No"| PICK["Select Given Clause G from Passive (Weight / Age)"]
    PICK --> SIMP_G["Forward Simplification on G using Active"]
    SIMP_G -->|"Redundant / Tautology"| EMPTY
    SIMP_G -->|"Survived"| BACK["Backward Simplification on Active using G"]
    BACK --> MOVE["Move G to Active (index G!)"]
    MOVE --> GEN["Generate Inferences (Superposition/Resolution) between G and Active"]
    GEN --> BOT{"Empty clause □ generated?"}
    BOT -->|"Yes"| UNSAT(["Refutation Complete: Theorem!"])
    BOT -->|"No"| PUSH["Simplify new clauses and push to Passive"]
    PUSH --> EMPTY
```

### Step-by-Step Trace: *Active* vs. *Passive* in Action
Consider an initial set of 5 clauses in `Passive`:
* `1`: $P(a)$ (weight 2) | `2`: $\neg P(x) \lor Q(x)$ (weight 4) | `3`: $f(a) = b$ (weight 3)
* `4`: $\neg Q(a) \lor R(f(a))$ (weight 5) | `5`: $\neg R(b)$ (weight 2)

Follow the evolution (picking by lowest weight; comparing **Discount** vs. **Otter**):

| Iteration | *Given* $G$ | What happens in **Discount** | Difference in **Otter** | `Active` after step | `Passive` after step |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0 (Start)** | — | Nothing indexed yet | Everything indexed upfront | `{}` | `{1, 5, 3, 2, 4}` |
| **1** | `1: P(a)` | Move `1` to `Active` | Same | `{1}` | `{5, 3, 2, 4}` |
| **2** | `5: ¬R(b)` | No overlap with `1` | Same | `{1, 5}` | `{3, 2, 4}` |
| **3** | `3: f(a) = b` | Move `3` to `Active`; **`4` in `Passive` stays untouched!** | **Otter** uses `3` to rewrite `4` *inside `Passive`* to `¬Q(a)∨R(b)` (weight drops from 5 to 4!) | `{1, 5, 3}` | `{2, 4}` (in Otter: `4'` with weight 4) |
| **4** | `2: ¬P(x)∨Q(x)` | Resolve `2` with `1` in `Active` $\implies$ generates **`6: Q(a)`** (weight 2) | Same | `{1, 5, 3, 2}` | `{6: Q(a), 4}` |
| **5** | `6: Q(a)` | Move `6` to `Active` | Same | `{1, 5, 3, 2, 6}` | `{4}` |
| **6** | `4: ¬Q(a)∨R(f(a))` | **Forward Demodulation** against `3` in `Active` rewrites `4` upon selection to `¬Q(a)∨R(b)`, resolves with `6` $\to$ `R(b)`, resolves with `5` $\to$ **$\square$**! | `4'` was already simplified; resolves directly $\to$ **$\square$**! | — | **Refutation!** |

Notice why **Discount** wins at scale: when `Passive` holds 500,000 clauses, Otter spends 90% of its memory and time indexing and rewriting clauses that will never be selected; Discount defers simplification until the exact moment a clause is promoted [17, 19]!

---

## 2. What AVATAR and ALASCA Actually Do Inside Vampire

### A. Complete Trace of **AVATAR** (*SAT/SMT Splitting*)
Consider a clause with two or more variable-disjoint components:

$$\forall x, y.\; \bigl(P(x) \lor Q(y) \lor R(a)\bigr) \;\Longleftrightarrow\; \bigl(\forall x.\, P(x)\bigr) \;\lor\; \bigl(\forall y.\, Q(y)\bigr) \;\lor\; R(a)$$

* **How to read in plain English:** Saying "for all $x$ and all $y$, $P(x)$ or $Q(y)$ or $R(a)$ holds" is logically identical to saying "either $P(x)$ holds for all $x$, or $Q(y)$ holds for all $y$, or $R(a)$ holds"—because $x$ and $y$ do not mix across literals!
* **Step-by-step trace of an AVATAR proof:**
  Suppose we also have the clauses: $\neg P(c)$, $\neg Q(d) \lor S(d)$, $\neg S(d)$, and $\neg R(a)$.
  1. **Splitting:** AVATAR creates 3 Boolean variables in the embedded SAT engine: $b_1 \leftrightarrow \forall x.\, P(x)$, $b_2 \leftrightarrow \forall y.\, Q(y)$, $b_3 \leftrightarrow R(a)$, and passes the Boolean clause $(b_1 \lor b_2 \lor b_3)$ to SAT.
  2. **SAT Branch 1 ($b_1 = \top$):** SAT picks $b_1 = \top$. The superposition core receives **only the unit clause $P(x) \text{ [b1]}$**!
  3. **Contradiction in Branch 1:** Superposition resolves $P(x) \text{ [b1]}$ with $\neg P(c)$ and derives $\square \text{ [b1]}$. AVATAR sends the learned clause **`¬b1`** back to the SAT engine!
  4. **SAT Branch 2 ($b_1 = \bot, b_2 = \top$):** SAT *backjumps*, forces $\neg b_1$, and picks $b_2 = \top$. Superposition receives $Q(y) \text{ [b2]}$, resolves with $\neg Q(d) \lor S(d)$ and $\neg S(d)$ $\implies$ $\square \text{ [b2]}$. AVATAR learns **`¬b2`**!
  5. **SAT Branch 3 ($b_3 = \top$):** SAT propagates $b_3 = \top$ (the only literal left in $b_1 \lor b_2 \lor b_3$); superposition receives $R(a) \text{ [b3]}$, clashes with $\neg R(a)$ $\implies$ **`¬b3`**!
  6. **Closure:** The SAT engine now holds $(b_1 \lor b_2 \lor b_3) \land \neg b_1 \land \neg b_2 \land \neg b_3 \implies$ **`UNSAT` -> Theorem Proved!** [6, 17].

*(And when using **AVATAR Modulo Theories** with Z3, ground literals such as `x + 1 < y` stay directly in Z3 while quantifiers run in Vampire [6]!)*

### B. What **ALASCA** + Structural Induction Do in Vampire
In `tff` problems mixing quantifiers with linear arithmetic (such as proving $\forall x : \text{Int}.\; (x \ge 0 \rightarrow f(x) \ge x)$ given $f(0) = 0$ and $\forall x.\, f(x + 1) = f(x) + 2$), traditional superposition does not understand `+` or `>=`, and E-matching gets stuck. Vampire's **ALASCA** (*Abstraction-based Linear Arithmetic Superposition Calculus*) module embeds **linear arithmetic elimination rules directly into superposition** and automatically triggers **structural induction schemas** over integers and algebraic datatypes (lists, trees) [6, 17]!

---

## 3. Executable Practical Example: Vampire and E Prover

Save the file `group_inv.p` in TPTP `fof` syntax:

```prolog
% group_inv.p — Inverse of a product in group theory
fof(assoc, axiom,    ![X, Y, Z]: mult(mult(X, Y), Z) = mult(X, mult(Y, Z))).
fof(left_id, axiom,  ![X]: mult(e, X) = X).
fof(left_inv, axiom, ![X]: mult(inv(X), X) = e).

fof(inv_prod, conjecture, inv(mult(a, b)) = mult(inv(b), inv(a))).
```

Running on both engines:
```bash
# Vampire with TPTP proof and Discount + AVATAR comparison
vampire --proof tptp -sa discount -av on  -t 10 group_inv.p
vampire --proof tptp -sa discount -av off -t 10 group_inv.p

# E Prover with automatic strategy and TSTP format
eprover --auto --tstp-format --cpu-limit=10 group_inv.p
```

Annotated expected output from **Vampire** and **E Prover**:
```text
# Vampire:
% SZS status Theorem for group_inv
% SZS output start Proof for group_inv
...
cnf(c42,plain,( $false ),inference(forward_demodulation,[],[c39,c41])).
% SZS output end Proof for group_inv
% Active clauses: 18 | Generated clauses: 64 | Success in time 0.004 s

# E Prover:
# Proof found!
% SZS status Theorem for group_inv
# Initial clauses    : 4
# Processed clauses  : 22
# Generated clauses  : 71
```

---

## Common Pitfalls

1. **Testing an ATP with a single fixed strategy:** On real problems, use portfolio mode (**`vampire --mode casc`** or **`eprover --auto-schedule`**), which cycles through dozens of KBO/LPO, Otter/Discount, and AVATAR combinations in short time slices [17, 28].
2. **Running without a *timeout* (`-t` / `--cpu-limit`):** If the conjecture is false, FOL can enter an infinite search. Always set a time limit and run **Mace4** or `vampire --mode casc_sat` in parallel [5, 31].
3. **Confusing `SZS status Satisfiable` with `Theorem`:** When a `conjecture` is present, proof success is **`Theorem`** (or **`Unsatisfiable`** in pure `cnf` files).

---

## Lab Guide (Week 7 & Week 8 Part 1)

1. Install **Vampire**, **E Prover**, and **Prover9 / Mace4** [5].
2. Encode in `fof` and prove: uniqueness of identity, uniqueness of inverse, $(a \cdot b)^{-1} = b^{-1} \cdot a^{-1}$, and lattice axioms.
3. Compare `Processed/Active clauses` and `Generated clauses` between `-sa otter` and `-sa discount` in Vampire and `--auto-schedule` in E Prover [17, 19, 28].
4. On a problem with multi-component disjunctions or arithmetic `tff`, compare performance with `-av on` vs. `-av off` [6, 17].

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[28]** Experiments with Strategy Learning for E Prover ([PDF](https://lat.inf.tu-dresden.de/tcs-auth/proceedings/IJCAR12/proceedings/107512.pdf))
* **[30]** The Vampire Diary - ResearchGate ([Link](https://www.researchgate.net/publication/393948274_The_Vampire_Diary))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notes](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
