# 01 — Clausification, Refutation & Saturation Proving

[Stage Index](./README.md) | [Next: 02 — Ordered Resolution & Superposition Calculus](./02-ordered-resolution-and-superposition.md)

---

Suppose you need to automatically prove a property about a permissions system or a mathematical library: *"Every user owns at least one valid key; anyone who owns a valid key can authenticate; Alice is a user; therefore, there exists a key with which Alice can authenticate."*

If we try validating this by testing every possible user and key over an infinite domain (such as strings or integers), a brute-force algorithm will never terminate. Conversely, if we send nested quantifiers ($\forall$ together with $\exists$) to a traditional SMT solver, *E-matching* may return `unknown` because it does not know how to invent the right existential witness [6]. **Automated Theorem Provers (ATPs)** solve this by converting all formulas into a uniform quantifier-free format (**clausification**) and running a **refutation by saturation** loop until deriving an explicit contradiction ($\square$) [17, 19].

---

## Core Concepts & Terminology

* **Refutation Proof ($\Gamma \cup \{\neg C\}$):** Instead of trying to build a direct proof of $C$ from axioms $\Gamma$, we assume the axioms $\Gamma$ **along with the negation of the conjecture** ($\neg C$) and try to prove that this combined set is impossible (*unsatisfiable*).
* **First-Order Clause:** A disjunction ($\lor$) of positive or negative literals (e.g., $\neg \text{User}(X) \lor \text{Auth}(X)$). By convention, **all variables inside a clause are implicitly universally quantified ($\forall$)**, and variables in different clauses have independent scopes.
* **Clausification:** A syntactic pipeline of steps transforming arbitrary formulas with $\rightarrow, \leftrightarrow, \neg, \forall, \exists$ into a flat set of clauses while preserving **equisatisfiability** [17, 19].
* **Miniscoping:** A technique that pushes quantifiers ($\forall$ and $\exists$) as far inward as possible inside the formula tree *before* Skolemizing, reducing the arity (number of arguments) of Skolem functions.
* **Skolem Function / Constant:** A fresh symbol invented by the algorithm to eliminate an existential quantifier ($\exists y$) [19].
  * If $\exists y$ is **not** inside the scope of any $\forall$, it becomes a fixed **Skolem constant** (e.g., `sk_c`).
  * If $\exists y$ lies inside $\forall x_1, \dots, x_k$, the value of $y$ may depend on $x_1, \dots, x_k$—so $y$ becomes a **Skolem function** $sk(x_1, \dots, x_k)$!
* **Structural Clausification (Tseitin in FOL):** If a formula contains many `↔` (*if and only if*) or `∨` over `∧`, naive distribution blows up the number of clauses exponentially. Structural clausification introduces auxiliary predicates $def(x_1, \dots, x_k)$ for inner subformulas, keeping size linear [17, 19].
* **Herbrand Universe ($H_U$) & Herbrand Base ($H_B$):**
  * $H_U$ is the set of **all variable-free (*ground*) terms** constructible by combining the constants and function symbols of the problem (if no constant exists initially, a dummy constant $a$ is added) [18, 19].
  * $H_B$ is the set of **all variable-free atoms** formed by applying predicates to terms in $H_U$.
* **Herbrand's Theorem:** A set of first-order clauses $S$ is unsatisfiable if and only if there exists a **finite** subset of *ground* instances of $S$ (obtained by replacing variables with terms from $H_U$) that is propositionally unsatisfiable [18, 19].
* **Most General Unifier (MGU) & *Lifting*:** Rather than guessing terms from $H_U$, the unification algorithm finds the minimal substitution $\theta$ making two literals identical. This "lifts" infinitely many *ground* proofs into a single symbolic inference rule [18, 19].
* ***Occurs Check* & *Standardizing Apart*:** *Standardizing apart* renames variables in each clause prior to unification to prevent name collisions; the *occurs check* blocks impossible circular substitutions such as $X \mapsto f(X)$.
* **Saturation & *Subsumption*:** Applying inference rules in a loop until deriving $\square$ (**refutation**) or until no new inferences remain (**saturated set**). Subsumption deletes weaker clauses already covered by more general ones [17, 19].

---

## 1. The Mathematical Rules of Clausification

The foundation of refutation proving in FOL is:

$$\Gamma \models C \quad \Longleftrightarrow \quad \Gamma \cup \{\neg C\} \text{ is unsatisfiable}$$

* **How to read in plain English:** Conjecture $C$ is an unavoidable logical consequence of axioms $\Gamma$ if and only if it is impossible to satisfy all axioms in $\Gamma$ and the negation of $C$ simultaneously.
* **Concrete example:** If $\Gamma = \{\text{Human}(\text{socrates}),\; \forall x.\,(\text{Human}(x) \rightarrow \text{Mortal}(x))\}$ and $C = \text{Mortal}(\text{socrates})$, then assuming $\neg \text{Mortal}(\text{socrates})$ alongside $\Gamma$ yields a contradiction.

To push negation inward down to the atoms (Negation Normal Form — NNF), we use the quantifier duality identities:

$$\neg (\forall x.\, \varphi) \;\equiv\; \exists x.\, (\neg \varphi) \qquad \text{and} \qquad \neg (\exists x.\, \varphi) \;\equiv\; \forall x.\, (\neg \varphi)$$

* **How to read in plain English:** Negating "for all $x$, $\varphi$ holds" is equivalent to "there exists at least one $x$ where $\varphi$ is false"; negating "there exists an $x$ where $\varphi$ holds" is equivalent to "for all $x$, $\varphi$ is false".
* **Concrete example:** Negating the conjecture "there exists a key $k$ that Alice owns and is valid" ($\neg \exists k.\, (\text{Owns}(\text{alice}, k) \land \text{Valid}(k))$) becomes "for every key $k$, either Alice does not own it or it is not valid" ($\forall k.\, (\neg \text{Owns}(\text{alice}, k) \lor \neg \text{Valid}(k))$).

### Vital Skolemization Rule: $\forall x \exists y$ vs. $\exists y \forall x$
* **$\forall x.\, \exists y.\, \text{KeyOf}(x, y)$:** *"Every user $x$ has some key $y$."* The key may differ for each user! Thus $y$ depends on $x$ and becomes the function **$sk(x)$**: $\forall x.\, \text{KeyOf}(x, sk(x))$.
* **$\exists y.\, \forall x.\, \text{MasterKey}(y, x)$:** *"There is a single master key $y$ that opens for every user $x$."* Here $y$ is chosen before $x$ and works for all! Thus $y$ becomes a fixed **constant** **$c$**: $\forall x.\, \text{MasterKey}(c, x)$.

---

## 2. Complete Worked Example: Clausification + Unification + Refutation

Let us prove the opening property of this module using the full ATP pipeline.

**Axioms ($\Gamma$):**
* $A_1$: $\forall x.\, \bigl(\text{User}(x) \rightarrow \exists k.\, (\text{Key}(k) \land \text{Owns}(x, k))\bigr)$
* $A_2$: $\forall k.\, (\text{Key}(k) \rightarrow \text{Valid}(k))$
* $A_3$: $\text{User}(\text{alice})$

**Conjecture ($C$):** $\exists k.\, (\text{Owns}(\text{alice}, k) \land \text{Valid}(k))$

### Step 1 — Negate the Conjecture ($\neg C$) & Rectify Variables
We form $S_0 = \{A_1, A_2, A_3, \neg C\}$ and ensure distinct variable names in every quantifier:
* $A_1$: $\forall x.\, \bigl(\neg \text{User}(x) \lor \exists k_1.\, (\text{Key}(k_1) \land \text{Owns}(x, k_1))\bigr)$
* $A_2$: $\forall k_2.\, (\neg \text{Key}(k_2) \lor \text{Valid}(k_2))$
* $A_3$: $\text{User}(\text{alice})$
* $\neg C$: $\neg \exists k_3.\, (\text{Owns}(\text{alice}, k_3) \land \text{Valid}(k_3))$

### Step 2 — Negation Normal Form (NNF) on $\neg C$
We push $\neg$ inward in $\neg C$ via $\neg \exists$ and De Morgan's laws:
$$\neg C \;\equiv\; \forall k_3.\, (\neg \text{Owns}(\text{alice}, k_3) \lor \neg \text{Valid}(k_3))$$

### Step 3 — Skolemization (with *Miniscoping*)
In $A_1$, $\exists k_1$ lies inside the scope of $\forall x$. We replace $k_1$ with the Skolem function **`sk(x)`**:
* $A_1$: $\forall x.\, \bigl(\neg \text{User}(x) \lor (\text{Key}(sk(x)) \land \text{Owns}(x, sk(x)))\bigr)$
*(Notice that $\neg C$ turned into $\forall k_3$, so it generates **no** Skolem function!)*

### Step 4 — PNF, Drop $\forall$, and Distribute into CNF
We pull $\forall$ outward, drop the $\forall$ prefix, and distribute $\lor$ over $\land$ in $A_1$:
* **Clause 1** (from $A_1$, left branch): $\neg \text{User}(x_1) \lor \text{Key}(sk(x_1))$
* **Clause 2** (from $A_1$, right branch): $\neg \text{User}(x_2) \lor \text{Owns}(x_2, sk(x_2))$
* **Clause 3** (from $A_2$): $\neg \text{Key}(k_2) \lor \text{Valid}(k_2)$
* **Clause 4** (from $A_3$): $\text{User}(\text{alice})$
* **Clause 5** (from $\neg C$): $\neg \text{Owns}(\text{alice}, k_3) \lor \neg \text{Valid}(k_3)$

*(Note: if $A_1$ had 10 more subformulas with `↔`, the ATP would avoid blowup by creating an auxiliary predicate `def(x)` via structural clausification: $\neg \text{User}(x) \lor \text{def}(x)$, $\neg \text{def}(x) \lor \text{Key}(sk(x))$, $\neg \text{def}(x) \lor \text{Owns}(x, sk(x))$.)*

### Step 5 — Step-by-Step Unification (Martelli–Montanari) & Refutation
How does the algorithm find the MGU between two literals? Watch a unification example:
* We want to unify $P(X, f(a))$ with $P(g(Y), f(Y))$:
  1. Decompose $P$: $\{X \stackrel{?}{=} g(Y),\; f(a) \stackrel{?}{=} f(Y)\}$.
  2. Eliminate $X$: $\theta = \{X \mapsto g(Y)\}$, leaving $\{f(a) \stackrel{?}{=} f(Y)\}$.
  3. Decompose $f$: $\{a \stackrel{?}{=} Y\}$.
  4. Orient and eliminate: $Y \mapsto a$. Substituting into $X \mapsto g(Y)$, we get $\theta = \{X \mapsto g(a),\; Y \mapsto a\}$!
  5. *(If we had $X \stackrel{?}{=} f(X)$, the **occurs check** rule would fail immediately because $X$ occurs inside $f(X)$.)*

Now we apply binary resolution + MGU to our problem:
1. Resolve **Clause 1** and **Clause 4** ($\theta_1 = \{x_1 \mapsto \text{alice}\}$):
   $$\text{Clause 6}: \;\text{Key}(sk(\text{alice}))$$
2. Resolve **Clause 2** and **Clause 4** ($\theta_2 = \{x_2 \mapsto \text{alice}\}$):
   $$\text{Clause 7}: \;\text{Owns}(\text{alice}, sk(\text{alice}))$$
3. Resolve **Clause 3** and **Clause 6** ($\theta_3 = \{k_2 \mapsto sk(\text{alice})\}$):
   $$\text{Clause 8}: \;\text{Valid}(sk(\text{alice}))$$
4. Resolve **Clause 5** and **Clause 7** ($\theta_4 = \{k_3 \mapsto sk(\text{alice})\}$):
   $$\text{Clause 9}: \;\neg \text{Valid}(sk(\text{alice}))$$
5. Resolve **Clause 8** and **Clause 9**:
   $$\text{Clause 10}: \;\square \quad (\text{Empty Clause!})$$

### What Is the Herbrand Universe $H_U$ of This Example?
The clausal signature has one constant (`alice`) and one unary function (`sk`). Hence $H_U$ is infinite:
$$H_U = \{\text{alice},\; sk(\text{alice}),\; sk(sk(\text{alice})),\; sk(sk(sk(\text{alice}))),\; \dots\}$$
The Herbrand Base $H_B$ contains all atoms built with `User`, `Key`, `Owns`, `Valid` applied to those terms. By **Herbrand's Theorem**, instantiating $x_1 = x_2 = \text{alice}$ and $k_2 = k_3 = sk(\text{alice})$—a finite set of 5 *ground* instances—sufficed to reach a propositional contradiction [18, 19]!

---

## 3. Saturation Loop & Redundancy Elimination

```mermaid
flowchart TD
    S0["S0 = Axioms Gamma U {NOT Conjecture C}"] -->|"Rectify -> NNF -> Skolem -> PNF -> CNF"| CL["Initial Clause Set S"]
    CL --> LOOP{"Saturation Loop"}
    LOOP -->|"Select clauses and unify (MGU)"| INF["Generate Inferences (Resolution / Superposition)"]
    INF --> RED["Eliminate Redundancies (Tautology / Subsumption)"]
    RED --> CHECK{"Empty clause □ derived?"}
    CHECK -->|"Yes"| REF(["UNSAT -> Theorem Proved!"])
    CHECK -->|"No"| SATCHECK{"New non-redundant inferences remain?"}
    SATCHECK -->|"Yes"| LOOP
    SATCHECK -->|"No"| SAT(["Saturated Set -> Conjecture False / Model Exists"])
```

### Subsumption in Practice (*Forward* vs. *Backward*)
| Situation | Clause in Database ($S$) | New Clause ($N$) | Prover Action |
| :--- | :--- | :--- | :--- |
| **Forward Subsumption** | $C = \text{User}(x)$ | $N = \text{User}(\text{alice}) \lor \text{Guest}(y)$ | Since $\{x \mapsto \text{alice}\}$ makes $C\sigma \subseteq N$, $N$ is weaker $\implies$ **discard $N$**! |
| **Backward Subsumption** | $D = \text{User}(\text{bob}) \lor \text{Admin}(z)$ | $N = \text{User}(x)$ | $N$ is stronger than $D$ $\implies$ **delete $D$** and keep $N$! |
| **Tautology** | — | $N = \neg \text{Key}(x) \lor \text{Key}(x)$ | Always true $\implies$ **discard $N$** immediately. |

---

## Common Pitfalls

1. **Skolemizing *before* negating the conjecture:** Negation $\neg C$ must be applied **before** clausification. If you Skolemize $C = \exists k.\, P(k)$ to $P(c)$ and then negate to $\neg P(c)$, you replaced $\forall k.\,\neg P(k)$ with $\neg P(c)$—destroying the *soundness* of the proof!
2. **Forgetting *standardizing apart*:** Trying to unify $\neg P(x) \lor Q(x)$ with $P(f(x))$ using the same variable name $x$ fails the *occurs check* ($x \stackrel{?}{=} f(x)$), when in reality $x_1 \mapsto f(x_2)$ unifies cleanly!
3. **Assuming non-termination means an ATP bug:** FOL is **semi-decidable** (Church–Turing Theorem): if the conjecture is false and only infinite models exist, the loop generates clauses forever ($sk(\text{alice}), sk(sk(\text{alice})), \dots$). That is why we run finite model finders (**Mace4**) in parallel [5, 31].

---

## Lab Guide

1. Convert manually to clausal form (showing NNF, *miniscoping*, and Skolemization step by step):
   * $\forall x.\, (\text{Node}(x) \rightarrow \exists y.\, \text{Edge}(x, y))$
   * $\exists x.\, \forall y.\, \text{Rel}(x, y)$
   * The negation of the conjecture: $\forall x.\, \exists y.\, (P(x) \rightarrow Q(x, y))$
2. Manually derive $\square$ via binary resolution + MGU for a transitive ancestry problem: $\text{Parent}(\text{ana}, \text{bia})$, $\text{Parent}(\text{bia}, \text{caio})$, $\forall x, y.\,(\text{Parent}(x, y) \rightarrow \text{Anc}(x, y))$, $\forall x, y, z.\,(\text{Anc}(x, y) \land \text{Anc}(y, z) \rightarrow \text{Anc}(x, z))$, conjecture $\text{Anc}(\text{ana}, \text{caio})$.
3. Construct the first 5 elements of the Herbrand Universe $H_U$ for a signature with constant `zero`, unary function `s(_)`, and binary function `add(_, _)`.

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[18]** Automated Reasoning - Stanford Encyclopedia of Philosophy ([Article](https://plato.stanford.edu/archives/fall2016/entries/reasoning-automated/))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notes](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
