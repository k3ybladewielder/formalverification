# 02 — DPLL(T) Architecture & Core SMT Theories

[Stage Index](./README.md) | [Previous: 01 — CDCL Algorithm & Modern SAT Solvers](./01-cdcl-and-modern-sat-solvers.md) | [Next: 03 — SMT-LIB Standard, Z3, cvc5 & Bitwuzla in Practice](./03-smt-lib-z3-cvc5-bitwuzla.md)

---

Imagine verifying this simple condition from real code:
`if (x <= y && y <= x && f(x) != f(y))`
(for example, `f` is a pure *hash* function or table lookup). Any programmer sees in one second that if `x <= y` and `y <= x`, then `x == y`, so `f(x)` **must** equal `f(y)`—the `if` branch is unreachable!

Now try throwing that directly into a Boolean SAT solver:
1. If `x` and `y` are unbounded mathematical integers ($\mathbb{Z}$), it is **impossible** to represent them in a finite number of bits!
2. Even if they are 64-bit integers, converting `+`, `<=`, and `f(...)` into millions of logic gates (*bit-blasting*) destroys high-level mathematics: proving something obvious like `a + b == b + a` turns into a heavy battle over 64-bit adder circuits [25].

**SMT (*Satisfiability Modulo Theories*)** solvers resolve this dilemma by preserving the original mathematics: they keep the SAT core (CDCL) to manage `AND`/`OR`/`NOT` and couple it with **specialized theory engines** (*Theory Solvers*) capable of reasoning directly over equality, linear arithmetic, bit-vectors, and *arrays* [1, 5].

---

## Core Concepts & Terminology

### 1. The Bridge Between SAT & Theories: DPLL($T$) / CDCL($T$)
* **Boolean Skeleton ($e(\varphi)$):** A bijective translation replacing each distinct theory atom (for instance, $x \le y$ or $f(x) = f(y)$) with a fresh Boolean variable ($p_1, p_2$). The CDCL core only sees $p_1, p_2$ and has no idea what $+, \le$, or $f$ mean.
* **Theory Solver ($T$-Solver):** A specialized algorithm for a mathematical theory $T$ (such as arithmetic or equality). It receives the list of theory literals the SAT core has assumed true so far and answers: "Are these facts consistent in $T$, or is there a contradiction?" [1, 5].
* **Theory Propagation:** When the $T$-Solver notices that the literals already assumed force another atom $q$ in the formula to be true (or false)—for example, $x = y$ and $y = z$ force $x = z$—it notifies the SAT core early, preventing wasted decisions.
* **Theory Lemma (Explanation Clause):** When the $T$-Solver discovers that a minimal set of literals $\{l_1, \dots, l_k\}$ is impossible in theory $T$, it sends the clause $(\neg l_1 \lor \dots \lor \neg l_k)$ to the CDCL core. Because this clause is always valid in $T$, CDCL can use it normally for **1-UIP** conflict analysis and *backjumping*!

### 2. Core Theories in Software Verification
* **`EUF` (*Equality with Uninterpreted Functions*):** Theory of equality ($=$) with functions whose internal implementation is ignored (deterministic "black boxes"). Its sole law is **congruence**: equal inputs yield equal outputs ($x = y \rightarrow f(x) = f(y)$) [1, 5].
* **Congruence Closure & *E-graph*:** An $\mathcal{O}(n \log n)$ algorithm deciding `EUF` by grouping equivalent expressions in a term graph (**E-graph**) using a **Union-Find** (disjoint-set) data structure.
* **`LRA` and `LIA` (*Linear Real / Integer Arithmetic*):** Linear inequalities $\sum a_i x_i \bowtie c$ (where $\bowtie$ is $\le, <, =, \ge, >$, with no variable-times-variable products).
  * `LRA` (over reals $\mathbb{R}$) uses an incremental version of the **dual Simplex** algorithm (introducing slack variables to turn inequalities into equalities $A\vec{x} = \vec{0}$ with simple bounds $l_i \le x_i \le u_i$).
  * `LIA` (over integers $\mathbb{Z}$) builds on Simplex by adding **cutting planes** (Gomory cuts) and ***branch-and-bound*** (splitting cases when the real solution is fractional, e.g., $x = 2.5 \implies x \le 2 \lor x \ge 3$).
* **`NIA` and `NRA` (*Nonlinear Arithmetic*):** Expressions with products of variables ($x \cdot y$, $x^2$). `NRA` (reals) is decidable via **CAD** (*Cylindrical Algebraic Decomposition*, doubly exponential cost), whereas `NIA` (integers) is **undecidable** by Matiyasevich's Theorem (Hilbert's 10th Problem).
* **Two's-Complement Bit-Vectors (`BV`):** Models real $w$-bit machine registers ($\mathbb{Z} / 2^w \mathbb{Z}$). A $w$-bit vector $b_{w-1}\dots b_0$ represents unsigned integers in $[0, 2^w - 1]$ or **signed two's-complement** integers in $[-2^{w-1}, 2^{w-1} - 1]$, where the most significant bit $b_{w-1}$ carries negative weight $-2^{w-1}$ [5].
* **`Arrays` (McCarthy's Theory):** Models immutable memory/vectors with two pure operations: `select(a, i)` (reads index `i`) and `store(a, i, v)` (returns a new *array* identical to `a`, except at `i` where it holds `v`) [1, 5].
* **`Strings` and `FP`:** Theory of text + regular expressions and exact IEEE-754 floating-point arithmetic (handling `NaN`, `+0.0`/`-0.0`, and rounding modes) [5].

### 3. Theory Combination: Nelson–Oppen
* **Disjoint Signatures ($\Sigma_1 \cap \Sigma_2 = \emptyset$):** Two theories share only variables and the equality symbol `=`.
* **Purification:** A step that separates mixed terms (such as `f(x + 1) = x`) by introducing intermediate variables (`v = x + 1` in `LIA` and `f(v) = x` in `EUF`).
* **Equality Sharing (Convex vs. Non-Convex):** The $T$-Solvers exchange deduced equalities over shared variables. **Convex** theories (`EUF`, `LRA`) always propagate simple equalities ($x = y$); **non-convex** theories (`LIA`, `BV`) may need to propagate disjunctions ($x = 1 \lor x = 2$).

---

## 1. Step by Step: Congruence Closure (`EUF`) & DPLL($T$) on `x = y ∧ f(x) != f(y)`

For every function $f$, the law of **congruence** states:

$$\forall x, y.\; x = y \;\longrightarrow\; f(x) = f(y)$$

* **How to read in plain English:** For any two values $x$ and $y$, if $x$ equals $y$, then applying the same pure function $f$ to both necessarily produces equal results.
* **DPLL($T$) trace on the basic conflict `x = y ∧ f(x) != f(y)`:**
  1. **Boolean Abstraction:** The CDCL core creates $p_1 \leftrightarrow (x = y)$ and $p_2 \leftrightarrow (f(x) = f(y))$, receiving $(p_1) \land (\neg p_2)$.
  2. **BCP (Level 0):** SAT forces $p_1 = \top$ and $p_2 = \bot$, sending $\{x = y,\; f(x) \neq f(y)\}$ to the `EUF` *Theory Solver*.
  3. **E-graph Initialization (*Union-Find*):** Each subterm starts in its own equivalence class: $\{x\}$, $\{y\}$, $\{f(x)\}$, $\{f(y)\}$.
  4. **Process $x = y$:** Merges $\{x\}$ and $\{y\}$ into $\{x, y\}$.
  5. **Congruence Propagation:** Because $f(x)$ and $f(y)$ share symbol $f$ and have arguments in the same class ($x \sim y$), the algorithm automatically merges $\{f(x), f(y)\}$ and records a proof edge linking $f(x) = f(y)$ back to $x = y$.
  6. **Check $f(x) \neq f(y)$:** Both lie in the same class $\{f(x), f(y)\}$! **Conflict** in $\mathcal{O}(n \log n)$.
  7. **Theory Lemma returned to CDCL:** $(\neg p_1 \lor p_2)$, i.e., $(x \neq y \lor f(x) = f(y))$. CDCL resolves at level 0 and returns **`UNSAT`**.

---

## 2. Full Step-by-Step Trace of DPLL($T$) + Nelson–Oppen (`LIA` + `EUF`)

Now consider a conflict that **neither theory can see alone**:

$$\varphi \;\equiv\; (x \le y) \;\land\; (y \le x) \;\land\; (f(x) \neq f(y))$$

`LIA` does not understand `f`, and `EUF` does not understand `<=`. Watch how **DPLL($T$)** + **Nelson–Oppen** coordinates both:

```mermaid
sequenceDiagram
    autonumber
    participant SAT as "SAT Core (CDCL)"
    participant NO as "Nelson-Oppen Coordinator"
    participant LIA as "LIA Theory Solver"
    participant EUF as "EUF Theory Solver"

    Note over SAT: Unit clauses force p1, p2 true and p3 false
    SAT->>NO: Active literals: (x <= y), (y <= x), (f(x) != f(y))
    NO->>LIA: Check consistency: x <= y and y <= x
    LIA-->>NO: Consistent, but deduces shared equality: x = y
    NO->>EUF: Propagate interface equality: x = y
    EUF->>EUF: Congruence closure: x ~ y implies f(x) ~ f(y)
    EUF-->>NO: Conflict! f(x) = f(y) contradicts f(x) != f(y)
    NO-->>SAT: Return Theory Lemma: NOT(p1) OR NOT(p2) OR p3
    SAT->>SAT: Conflict at level 0 -> UNSAT!
```

1. CDCL assigns $p_1 : (x \le y)$, $p_2 : (y \le x)$, and $\neg p_3 : (f(x) \neq f(y))$.
2. `LIA` checks $x \le y \land y \le x$: it is consistent (e.g., $x=0, y=0$), **but it deduces the interface equality $x = y$**.
3. The **Nelson–Oppen** coordinator sends $x = y$ to `EUF`.
4. `EUF` applies congruence closure ($\{x, y\} \implies \{f(x), f(y)\}$) and detects a clash with $f(x) \neq f(y)$.
5. The coordinator combines the explanations from both engines and returns the *Theory Lemma* $(\neg(x \le y) \lor \neg(y \le x) \lor f(x) = f(y))$ to CDCL, closing the proof with **`UNSAT`**!

### Why `LIA` Needs Disjunctions (Non-Convexity)
Suppose we have $(1 \le x \le 2) \land f(x) \neq f(1) \land f(x) \neq f(2)$ in `LIA` + `EUF`: `LIA` cannot assert $x = 1$ or $x = 2$ individually, but it knows $(x = 1 \lor x = 2)$! In a **non-convex** theory like `LIA`, the coordinator sends the case-split clause $(x = 1 \lor x = 2)$ back to CDCL, which tests $x = 1$ first (conflict with $f(x) \neq f(1)$) and then $x = 2$ (conflict with $f(x) \neq f(2)$) $\implies$ `UNSAT`!

---

## 3. How `LRA`/`LIA`, `BV`, and `Arrays` Work Step by Step

### A. Incremental Dual Simplex (`LRA` / `LIA`)
In `LRA`, each linear sum becomes a **slack variable** $s_j$ in a fixed matrix $A\vec{x} = \vec{0}$ with simple bounds $l_i \le x_i \le u_i$:
* **Concrete example:** Consider $x \ge 2$, $y \ge 3$, and $x + y \le 4$.
  1. We introduce slack variable $s = x + y$, i.e., fixed equation $x + y - s = 0$.
  2. The literals impose bounds: $x \in [2, +\infty)$, $y \in [3, +\infty)$, $s \in (-\infty, 4]$.
  3. We start with an initial assignment satisfying the equation: $x = 2, y = 3 \implies s = 5$.
  4. But $s = 5$ **violates** the upper bound $s \le 4$! Dual Simplex tries to decrease $s$ by decreasing $x$ or $y$ along row $s = x + y$. However, both $x = 2$ and $y = 3$ are already pinned at their lower bounds ($l_x = 2, l_y = 3$)!
  5. **Immediate conflict** + minimal explanation read straight from the tableau row: $(\neg(x \ge 2) \lor \neg(y \ge 3) \lor \neg(x + y \le 4))$. When CDCL *backjumps*, matrix $A$ stays intact—only the bounds are relaxed!

### B. Bit-Vectors (`BV`) in Two's Complement
In a $w$-bit register, the signed value of vector $b = (b_{w-1}, \dots, b_0)$ is:

$$\text{signed}(b) = -b_{w-1} \cdot 2^{w-1} + \sum_{i=0}^{w-2} b_i \cdot 2^i$$

* **How to read in plain English:** The leftmost bit ($b_{w-1}$) contributes $-2^{w-1}$ when `1`; all other bits add positive powers of 2.
* **Concrete 4-bit table ($w = 4$):**

| Bits | Unsigned (`bvule`) | Signed (`bvsle`) | Key Phenomenon |
| :--- | :--- | :--- | :--- |
| `0111` | `7` | `+7` | Largest signed positive integer in 4 bits |
| `1000` | `8` | **`-8`** | `0111 + 0001 = 1000` (wraps from `+7` to `-8`!) |
| `1111` | `15` | **`-1`** | `1111 < 0000` signed (`bvsle`), yet `1111 > 0000` unsigned (`bvule`)! |

### C. *Array* Theory Axioms (McCarthy)
For every *array* $a$, indices $i, j$, and value $v$:

$$\text{select}(\text{store}(a, i, v), i) = v \qquad\qquad i \neq j \;\longrightarrow\; \text{select}(\text{store}(a, i, v), j) = \text{select}(a, j)$$
$$\bigl(\forall i.\; \text{select}(a, i) = \text{select}(b, i)\bigr) \;\longrightarrow\; a = b$$

* **How to read in plain English:** (1) Reading at the index $i$ just written with $v$ returns $v$; (2) reading at a different index $j \neq i$ returns whatever was already in $a$; (3) two *arrays* equal at every index are the same *array*.
* **Concrete example:** Let $a' = \text{store}(a, i, 10)$ and $a'' = \text{store}(a', j, 20)$. We ask whether $\text{select}(a'', i) = 10$ always holds. The $T$-Solver instantiates the axioms only at indices $\{i, j\}$:
  * If $i \neq j$, $\text{select}(a'', i) = \text{select}(a', i) = 10$ (true!).
  * If $i = j$, $\text{select}(a'', i) = \text{select}(a'', j) = 20 \neq 10$ (**counterexample found: `i = j`**)!

---

## 4. Comparative Table of SMT-LIB Theories

| Theory | Typical Domain | Core Algorithm | Decidability (*Quantifier-Free*) | Typical Practical Cost |
| :--- | :--- | :--- | :--- | :--- |
| `EUF` | Uninterpreted functions, equality | Congruence closure + *proof forest* | Decidable | $\mathcal{O}(n \log n)$ — very fast |
| `LRA` | Linear reals/rationals ($\mathbb{R}$) | Incremental dual Simplex | Decidable | Polynomial in practice |
| `LIA` | Linear integers ($\mathbb{Z}$) | Simplex + cutting planes + *branch-and-bound* | Decidable | $NP$-complete (scales well on code) |
| `NIA` | Nonlinear integers ($x \cdot y$) | Partial linearization, intervals, heuristic CAD | **Undecidable** | Frequent `unknown` / *timeout* |
| `BV` | Fixed-width integers ($2^{32}, 2^{64}$) | Algebraic rewriting + CDCL *bit-blasting* | Decidable | $NP$-complete (64-bit multiplication is costly) |
| `Arrays` | Memory / functional vectors | Lazy McCarthy instantiation | Decidable | Case explosion with long `store` chains |

---

## Common Pitfalls

1. **Silently falling into `NIA` when modeling code:** Multiplying two variables (`x * y`) in program models moves the problem out of `QF_LIA` (decidable) and into `QF_NIA` (undecidable!). When working at fixed width (32/64 bits) and needing machine operations, prefer `QF_BV` or isolate products with lemmas.
2. **Confusing `Int` (`LIA`) with C's `int32_t` (`BV`):** In `LIA`, `x + 1 > x` is always true. In C/Java (32-bit `BV`), when `x = 2147483647` (`INT_MAX`), `x + 1` *overflows*! Using `LIA` to verify C code without width bounds produces false safety guarantees [5].
3. **Long conditional `store` chains:** Writing 50 chained `store`s wrapped in `ite` (*if-then-else*) creates $2^{50}$ potential case splits under McCarthy's $i \neq j$ rule.

---

## Lab Guide

1. Trace congruence closure step by step on paper for: $f(f(a)) = a \;\land\; f(a) = b \;\land\; f(b) \neq a$. List the *Union-Find* equivalence classes after each step and the final *Theory Lemma*.
2. Execute dual Simplex on paper with slack variable $s = x + y$ to prove the conflict among $x \ge 2$, $y \ge 3$, and $x + y \le 4$.
3. Trace the **Nelson–Oppen** combination for $(x + 1 \le y) \land (y \le x + 1) \land (f(y) \neq f(x + 1))$ applying purification ($v = x + 1$).

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Text](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
