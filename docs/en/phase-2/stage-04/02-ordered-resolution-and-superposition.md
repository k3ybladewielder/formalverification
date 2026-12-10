# 02 — Ordered Resolution & Superposition Calculus

[Stage Index](./README.md) | [Previous: 01 — Clausification, Refutation & Saturation Proving](./01-clausification-and-refutation.md) | [Next: 03 — Given Clause Algorithm, Vampire (AVATAR/ALASCA) & E Prover](./03-given-clause-vampire-e-prover.md)

---

Try imagining how a pure resolution prover (from Module 01) attempts to prove a simple equality from algebra or code: *"if $a = b$ and $b = c$, and we have $f(g(a)) = d$, prove $f(g(c)) = d$"*. Without built-in support for equality (`=`), you must explicitly add all equality axioms to the clause set:
* Reflexivity: $x = x$
* Symmetry: $x = y \rightarrow y = x$
* Transitivity: $x = y \land y = z \rightarrow x = z$
* Congruence for **every** function and predicate: $x = y \rightarrow f(x) = f(y)$, $x = y \rightarrow g(x) = g(y)$, etc.

The result is an immediate disaster: the symmetry axiom turns into an infinite generator of mirrored equations ($a = b \leadsto b = a \leadsto a = b$), and transitivity combines *any* pair of equalities in the database, drowning the prover in millions of clauses within seconds! The **Superposition Calculus** (developed by Bachmair and Ganzinger in the 1990s) resolves this bottleneck by baking equality directly into the inference rules and using **term orderings (KBO and LPO)** to force all rewrites in a single strictly decreasing direction—while preserving refutational completeness [6, 17, 19].

---

## Core Concepts & Terminology

* **Ordered Resolution:** A refinement of binary resolution that imposes an ordering on literals within each clause: resolving is permitted only on the **maximal literal** of a clause (or on a negative literal explicitly marked by a **selection function** `sel`) [17, 19].
* **Simplification Ordering ($\succ$):** A strict rule for comparing two terms (deciding whether $s \succ t$, "term $s$ is strictly more complex/larger than $t$") satisfying 4 mathematical properties [17, 19]:
  1. **Well-founded:** No infinite descending chain $t_1 \succ t_2 \succ t_3 \succ \dots$ exists (guarantees simplification always terminates!).
  2. **Monotonic under context:** If $s \succ t$, then $f(\dots, s, \dots) \succ f(\dots, t, \dots)$.
  3. **Stable under substitution:** If $s \succ t$, then $s\sigma \succ t\sigma$ for any substitution $\sigma$.
  4. **Subterm property:** Every compound term is strictly greater than any of its proper subterms (e.g., $f(x) \succ x$). Furthermore, on variable-free (*ground*) terms, $\succ$ is **total** (it always compares two distinct terms).
* **KBO (*Knuth–Bendix Ordering*):** A simplification ordering based on **positive numerical weights** assigned to each symbol and variable ($w(f), w(x) \ge w_0 > 0$) plus a precedence over symbols. It compares total term weight first; on ties (provided every variable occurs at least as many times on the left as on the right), it breaks ties by root precedence and then lexicographically left-to-right [17, 19].
* **LPO (*Lexicographic Path Ordering*):** A weight-free simplification ordering driven purely by a **precedence** hierarchy among function symbols (e.g., $\text{inv} \succ m \succ e$) and structural recursion on subterms [17, 19]. Ideal when one side duplicates variables (such as distributivity).
* **Superposition (Ordered Paramodulation):** The core rule for equality: uses an oriented equation ($l = r$ with $l\theta \succ r\theta$) to **replace $l$ with $r$** inside a non-variable subterm of the larger side of another clause [17, 19].
* **Demodulation:** A **destructive simplification** rule (deletes the old clause!). Given an orientable unit equation $l = r$ ($l\sigma \succ r\sigma$), any occurrence of $l\sigma$ in another clause is rewritten in place to $r\sigma$, replacing the older, larger clause with the new smaller one [17, 19].

---

## 1. The Rules of the Superposition Calculus (Explained & Exemplified)

We treat any predicate $P(\vec{t})$ as a Boolean equality $P(\vec{t}) = \top$, so every positive literal has the form $s = t$ and every negative literal has the form $s \neq t$ [17, 19]. The notation $s[u]$ means "a term $s$ containing subterm $u$ at a specific position", and $s[r]$ is the result of replacing that $u$ with $r$.

### A. Superposition (Right and Left)
$$\frac{C \lor l = r \qquad D \lor s[u] \bowtie t}{(C \lor D \lor s[r] \bowtie t)\theta} \qquad \text{where } \bowtie \in \{=, \neq\},\; u \notin \mathcal{V},\; \theta = \text{mgu}(l, u)$$

* **How to read in plain English:** If the first clause asserts "$C$ or $l = r$", and the second asserts "$D$ or $s$ (containing a piece $u$ that is **not** a bare variable) relates to $t$", and there is an MGU $\theta$ matching $l$ with $u$, then we derive a new clause replacing $u$ by $r$—**provided** three ordering locks hold:
  1. $l\theta \not\preceq r\theta$ (we only rewrite from the **larger** side $l$ to the **smaller** side $r$, never backward!).
  2. $s[u]\theta \not\preceq t\theta$ (we only touch the larger side of the second equation).
  3. The participating literals are **maximal** (or negative selected) in their respective clauses.
* **Why forbid $u$ from being a variable ($u \notin \mathcal{V}$)?** Consider the rule $x \cdot e = x$. If we allowed matching $l = r$ inside the bare variable $x$, we could apply the rule inside itself infinitely many times (`((x * e) * e) * e ...`) without making progress! Forbidding overlaps into variables cuts off combinatorial blowup while preserving refutational completeness [17, 19].

### B. Ordered Resolution & Ordered Factoring
$$\frac{C \lor A \qquad D \lor \neg B}{(C \lor D)\theta} \quad (\theta = \text{mgu}(A, B)) \qquad\qquad \frac{C \lor A_1 \lor A_2}{(C \lor A_1)\theta} \quad (\theta = \text{mgu}(A_1, A_2))$$

* **How to read in plain English:**
  * *Ordered Resolution:* Combine two clauses only if $A$ and $\neg B$ are the maximal (or selected) literals after applying $\theta$.
  * *Ordered Factoring:* If a clause contains two literals of the same polarity that unify, merge them into a single literal.
* **Concrete example (why Factoring is mandatory):** Consider $\{P(x) \lor P(y),\; \neg P(u) \lor \neg P(v)\}$. If you only use Binary Resolution, combining the two clauses produces $P(y) \lor \neg P(v)$ (still 2 literals!) forever, never reaching $\square$! Factoring $P(x) \lor P(y)$ ($\theta = \{y \mapsto x\}$) yields $P(x)$; factoring the second yields $\neg P(u)$; resolving both yields $\square$!

### C. Equality Reflexivity
$$\frac{C \lor s \neq t}{C\theta} \quad (\theta = \text{mgu}(s, t))$$

* **How to read in plain English:** If a clause contains a contradictory disequality $s \neq t$ where $s$ and $t$ unify via $\theta$, that disequality becomes false under $\theta$ and can be dropped from the clause, leaving $C\theta$.
* **Concrete example:** In $P(a) \lor f(x) \neq f(b)$? Does not unify; but from $P(a) \lor f(x) \neq f(a)$ with $\theta = \{x \mapsto a\}$, only $P(a)$ remains!

---

## 2. KBO vs. LPO in Practice: Concrete Calculation Table

Let us test 4 classic pairs with uniform weights $w = 1$ in **KBO** and precedence $\text{ack} \succ \text{mult} \succ \text{add} \succ \text{inv} \succ m \succ e$:

| Equation ($L = R$) | **KBO** Analysis (weights 1) | **LPO** Analysis ($\text{inv} \succ m$, $\text{mult} \succ \text{add}$) | Which orients better? |
| :--- | :--- | :--- | :--- |
| `m(m(x,y),z) = m(x,m(y,z))` | Weight 5 vs 5; same vars; 1st arg `m(x,y)` (3) > `x` (1) $\implies L \succ R$ | Same root (`m`); 1st arg `m(x,y)` $\succ x$ by subterm property $\implies L \succ R$ | Tie: both orient $L \to R$ |
| `inv(m(x,y)) = m(inv(y),inv(x))` | Weight 4 vs 5 $\implies$ **orients backward ($R \to L$)**! | Root `inv` $\succ$ `m` and `inv(m(x,y))` $\succ$ `inv(y), inv(x)` $\implies L \succ R$ | **LPO** pushes `inv` toward the leaves! |
| `mult(x, add(y,z)) = add(mult(x,y), mult(x,z))` | Var `x` occurs **1 time** in $L$ and **2 times** in $R$ $\implies$ **KBO fails** (incomparable)! | Root `mult` $\succ$ `add` and $L \succ \text{mult}(x,y), \text{mult}(x,z)$ $\implies L \succ R$ | **LPO** is essential for distributivity! |
| `ack(s(m), 0) = ack(m, s(0))` | Equal weight; lexicographic tiebreak `s(m) > m` $\implies L \succ R$ | Same root; 1st arg `s(m)` $\succ m$ $\implies L \succ R$ | Both orient $L \to R$ |

*(Note on KBO: in the `inv(m(x, y))` case, KBO would only orient $L \succ R$ if we assigned weight $w(\text{inv}) = 0$, which is permitted for unary symbols maximal in precedence [17, 19].)*

---

## 3. Complete Step-by-Step Superposition Example: Proving `m(x, e) = x`

Suppose a group is axiomatized using **left axioms only**:
* **(A1)** Associativity: $m(m(x_1, y_1), z_1) = m(x_1, m(y_1, z_1))$
* **(A2)** Left identity: $m(e, x_2) = x_2$
* **(A3)** Left inverse: $m(\text{inv}(x_3), x_3) = e$

We want to prove the right-identity **conjecture**: $\forall x.\; m(x, e) = x$.
We negate the conjecture ($\exists x.\, m(x,e) \neq x$) and Skolemize with a fresh constant $c$:
* **(N1)** $m(c, e) \neq c$

Under KBO (weights 1, $\text{inv} \succ m \succ e \succ c$), all of (A1), (A2), and (A3) orient **left to right**! Follow the exact 6 steps to $\square$:

1. **Superposition of (A3) into (A1):**
   * In (A1), subterm $u = m(x_1, y_1)$ on the larger side matches $l = m(\text{inv}(x_3), x_3)$ via $\theta_1 = \{x_1 \mapsto \text{inv}(x_3),\; y_1 \mapsto x_3\}$.
   * We replace $u$ with $r = e$: $m(e, z_1) = m(\text{inv}(x_3), m(x_3, z_1))$.
   * **Demodulation by (A2)** ($m(e, z_1) \to z_1$) and reorientation ($l \succ r$):
     $$\mathbf{(C1)}\quad m(\text{inv}(x_3), m(x_3, z_1)) = z_1$$

2. **Superposition of (A3) inside (C1):**
   * In (C1), subterm $u = m(x_3, z_1)$ matches (A3) $m(\text{inv}(x_4), x_4) = e$ via $\theta_2 = \{x_3 \mapsto \text{inv}(x_4),\; z_1 \mapsto x_4\}$.
   * We replace $u$ with $e$:
     $$\mathbf{(C2)}\quad m(\text{inv}(\text{inv}(x_4)), e) = x_4$$

3. **Superposition of (C2) inside (C1) to cancel double inverse:**
   * In renamed (C1) $m(\text{inv}(x_5), m(x_5, z_5)) = z_5$, we match subterm $u = m(x_5, z_5)$ with the larger side of (C2) $m(\text{inv}(\text{inv}(x_4)), e) = x_4$ via $\theta_3 = \{x_5 \mapsto \text{inv}(\text{inv}(x_4)),\; z_5 \mapsto e\}$:
     $$\mathbf{(C3)}\quad m(\text{inv}(\text{inv}(\text{inv}(x_4))), x_4) = e$$
   * Superposing **(C3)** into **(C1)** with $x_3 \mapsto \text{inv}(\text{inv}(x_4))$ and simplifying with **(C2)** directly produces the double-inverse cancellation lemma in Vampire: $\text{inv}(\text{inv}(x)) = x$ (**C4**)!
4. **Demodulation of (C2) by (C4) ($\text{inv}(\text{inv}(x)) \to x$):**
   * Rewriting $\text{inv}(\text{inv}(x_4))$ to $x_4$ in (C2) $m(\text{inv}(\text{inv}(x_4)), e) = x_4$ yields:
     $$\mathbf{(C5)}\quad m(x_4, e) = x_4$$
5. **Demodulation of (N1) by (C5):**
   * Rewrites $m(c, e) \neq c$ to: $c \neq c$.
6. **Equality Reflexivity:**
   * Eliminates $c \neq c$, deriving **$\square$**!

```mermaid
flowchart LR
    EQ["Equation: inv(mult(x,y)) = mult(inv(y), inv(x))"] --> ORD{"Compare sides via KBO / LPO"}
    ORD -->|"LPO: inv >> mult"| DIR1["Orient: inv(mult(x,y)) -> mult(inv(y), inv(x))"]
    ORD -->|"KBO equal weights"| DIR2["Orient: mult(inv(y), inv(x)) -> inv(mult(x,y))"]
    DIR1 & DIR2 --> DEMOD["Demodulation rewrites and deletes larger clauses"]
```

---

## 4. Generating Rules vs. Simplifying Rules

Every superposition-based ATP strictly separates its rules into two families [17, 19]:
1. **Generating Rules:** Superposition, Ordered Resolution, Factoring, Reflexivity. They create **new** clauses while keeping the old ones in the database.
2. **Simplifying Rules:** *Demodulation* (unit-equality rewriting), *Subsumption*, *Tautology Deletion*. They **replace or delete** old clauses in favor of strictly smaller versions under the ordering $\succ$!

---

## Common Pitfalls

1. **Commutativity axiom $x \cdot y = y \cdot x$:** Neither KBO nor LPO can orient $x \cdot y \succ y \cdot x$ for all variables, because swapping $x$ and $y$ flips the result! The calculus remains complete (*ordered rewriting* still applies to distinct *ground* terms, such as $b \cdot a \succ a \cdot b$), yet you cannot delete $x \cdot y = y \cdot x$ via plain demodulation.
2. **Allowing superposition into variables ($u \in \mathcal{V}$):** Spawns infinite redundant inferences with zero gain in completeness.
3. **Inverted LPO precedence:** Placing "basic" symbols (like `s` or `+`) above recursive functions (like `mult` or `ack`) orients recursive definitions backward—expanding terms endlessly instead of reducing them.

---

## Lab Guide

1. Verify in the KBO vs. LPO table why $w(\text{inv}) = 0$ in KBO (with $\text{inv}$ maximal in precedence) lets KBO orient $\text{inv}(m(x, y)) \succ_{\text{KBO}} m(\text{inv}(y), \text{inv}(x))$ without violating well-foundedness.
2. Carry out the explicit superposition steps of **(A3)** into **(C1)** with $x_3 \mapsto \text{inv}(\text{inv}(x))$ and $z_1 \mapsto x$ using **(C2)** to confirm the derivation of $\text{inv}(\text{inv}(x)) = x$.
3. Run `vampire --proof tptp -to kbo` vs. `-to lpo` on the group theory problem and compare how many clauses are generated under each ordering.

---

## References

* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
