# 01 — First-Order Logic, Equality & Interpretations

[Stage Index](./README.md) | [Next: 02 — Unification Algorithm & Most General Unifier (MGU)](./02-unification-and-mgu.md)

---

Suppose you want to specify a simple contract for a binary search or sorting function on an array `arr` of size `n`:

> *"For **every** index `i` between `0` and `n - 2`, `arr[i] <= arr[i + 1]` holds."*

Try writing that sentence using only Stage 01's Propositional Logic! You cannot—unless you know the fixed value of `n` in advance (e.g., `n = 4`) and create separate variables `arr0_le_arr1`, `arr1_le_arr2`, `arr2_le_arr3`. If tomorrow `n` changes to `1,000` or is an unknown compile-time parameter, propositional logic breaks down completely because it has no notion of **individual objects**, **functions** (`arr[i]`, `i + 1`), or **quantifiers** ("for all `i`", "there exists an `x`").

**First-Order Logic (FOL) with Equality** solves precisely this limitation [1, 19]. Nearly every industrial specification and automated proving language—such as SMT-LIB (Z3/cvc5), Dafny, ACSL (Frama-C), and TPTP (Vampire)—is built on FOL or direct extensions of it [1, 19].

---

## Concepts & Terminology

* **Signature $\Sigma = (\mathcal{F}, \mathcal{P}, \text{ar})$:** the typed "vocabulary" of the problem. $\mathcal{F}$ is the set of **function** symbols (such as `add`, `parent_of`, or constants like `0` and `pi`, which are 0-arity functions); $\mathcal{P}$ is the set of **predicate/relation** symbols (such as `Greater`, `Even`, `Sorted`); and $\text{ar}$ specifies how many arguments each symbol takes (its **arity**).
* **Term ($t$) vs. Formula ($\varphi$):** a fundamental grammatical distinction!
  * A **Term** ($t ::= x \mid f(t_1, \dots, t_n)$) denotes a **domain object/datum** (like `x + 1` or `parent(john)`). Terms are **neither** true nor false.
  * A **Formula** represents a **Boolean assertion** (`True` or `False`), built from atomic formulas $P(t_1, \dots, t_n)$ or $t_1 = t_2$ combined with $\neg, \land, \lor, \rightarrow, \forall, \exists$.
  * *Golden rule:* you can never write `add(x, P(y))` (mixing a formula inside a function) or `∀ x. x + 1` (the body of $\forall$ must be a Boolean assertion, not a number!).
* **Quantifiers ($\forall$ and $\exists$):**
  * $\forall x.\, \varphi$ ("for all $x$, $\varphi$ holds"): asserts that $\varphi$ is true for **every** object in the universe.
  * $\exists x.\, \varphi$ ("there exists $x$ such that $\varphi$"): asserts there is **at least one** object in the universe making $\varphi$ true.
* **Free vs. Bound Variables:** an occurrence of $x$ within the scope of $\forall x$ or $\exists x$ is **bound** (just a local parameter name, like `i` in `for i in ...`). If it is not under any quantifier for $x$, it is **free** (like a global variable).
* **Subset ($A \subseteq B$) and Cartesian Power ($D^n$) Notation:** $A \subseteq B$ reads "$A$ is a subset of $B$" (every element of $A$ is also in $B$). $D^n$ is the set of all $n$-tuples drawn from $D$ (for example, if $D = \{1, 2\}$, then $D^2 = \{(1,1), (1,2), (2,1), (2,2)\}$).
* **$\Sigma$-Structure or Tarski Interpretation ($\mathcal{M} = (D, \mathcal{I})$):** the "concrete world" that gives meaning to syntactic symbols. $D$ is a non-empty set of objects (**domain**), and $\mathcal{I}$ maps each function symbol $f$ to an actual function $\mathcal{I}(f) : D^n \to D$ and each predicate $P$ to a set of true tuples $\mathcal{I}(P) \subseteq D^n$.
* **Uninterpreted Symbol:** a function or predicate whose meaning is **not** fixed beforehand (like `f` or `hash`), obeying only the requirement of being a deterministic mathematical function [1, 19].
* **Interpreted Symbol:** a function or predicate with fixed rules imposed by a theory (such as `+`, `*`, `<` in integer arithmetic) [1].
* **$\alpha$-conversion:** safe renaming of a bound variable (e.g., changing $\forall y.\, P(y)$ to $\forall z.\, P(z)$), just like renaming a local function parameter without changing the program.

---

## 1. Tarski Semantics in Practice (Concrete Domain $D = \{1, 2, 3\}$)

Before evaluating formulas, visualize the difference between the abstract syntax tree (AST) of a **Term** and that of a **Formula**:

```mermaid
flowchart TD
    F["Formula: ∀x. (Greater(add(x, 1), x))"] --> Q["Quantifier ∀x"]
    Q --> Pred["Predicate Greater(_, _) — returns True/False"]
    Pred --> T1["Term: add(x, 1) — returns Object in D"]
    Pred --> T2["Term: x — returns Object in D"]
    T1 --> X1["Variable x"]
    T1 --> C1["Constant 1 (arity 0)"]
```

In Propositional Logic, a valuation assigned only `True` or `False` to each letter. In FOL, a formula like $\forall x \, \exists y.\, R(x, y)$ is neither true nor false on its own: it depends on the chosen **world** $\mathcal{M} = (D, \mathcal{I})$!

Given a structure $\mathcal{M} = (D, \mathcal{I})$ and a free-variable assignment $\sigma : \mathcal{V} \to D$ (where $\sigma[x \mapsto d]$ means "keep the rest of $\sigma$, but update $x$'s value to $d$"):

$$\mathcal{M}, \sigma \models \forall x.\, \varphi \quad \Longleftrightarrow \quad \text{for all } d \in D,\; \mathcal{M}, \sigma[x \mapsto d] \models \varphi$$
$$\mathcal{M}, \sigma \models \exists x.\, \varphi \quad \Longleftrightarrow \quad \text{there exists at least one } d \in D \text{ such that } \mathcal{M}, \sigma[x \mapsto d] \models \varphi$$

**How to read this in plain English:** "Under world $\mathcal{M}$ and environment $\sigma$, 'for all $x$, $\varphi$' is true if, testing every element $d$ of domain $D$ in place of $x$, $\varphi$ evaluates to true in every test. Meanwhile, 'there exists $x$, $\varphi$' succeeds if at least one $d$ in $D$ passes the test."

### Step-by-Step Example with $D = \{1, 2, 3\}$
Define a signature with one unary function $s(x)$ and one binary predicate $R(x, y)$. We construct the concrete world $\mathcal{M} = (D, \mathcal{I})$:
* **Domain:** $D = \{1, 2, 3\}$
* **Function $\mathcal{I}(s)$:** $1 \mapsto 2,\; 2 \mapsto 3,\; 3 \mapsto 3$ *(think of $s(x)$ as "next step capped at 3")*.
* **Predicate $\mathcal{I}(R)$:** $\{(1, 2),\; (2, 3),\; (3, 3)\}$ *(think of $R(x, y)$ as "there is an arrow $x \to y$")*.
* **Initial environment:** $\sigma = \{z \mapsto 2\}$ *(only for free variables)*.

Let us evaluate **four** distinct formulas step by step in this exact world:

| Formula | Step-by-Step Evaluation on $D = \{1, 2, 3\}$ | Result ($\mathcal{M}, \sigma \models \varphi$?) |
| :--- | :--- | :---: |
| **1. $\forall x \, \exists y.\, R(x, y)$** | For $x=1$, $y=2 \in \mathcal{I}(R)$ works. For $x=2$, $y=3$ works. For $x=3$, $y=3$ works. All passed! | **True** ($\top$) |
| **2. $\exists y \, \forall x.\, R(x, y)$** | $y=1$ fails at $(1,1)$; $y=2$ fails at $(2,2)$; $y=3$ fails at $(1,3) \notin \mathcal{I}(R)$. No single $y$ works for all! | **False** ($\bot$) |
| **3. $\forall x.\, R(x, s(x))$** | $x=1 \Rightarrow R(1, 2)$ ($\top$); $x=2 \Rightarrow R(2, 3)$ ($\top$); $x=3 \Rightarrow R(3, 3)$ ($\top$). | **True** ($\top$) |
| **4. $\exists x.\, R(z, x) \land (x = z)$** | Since $z$ is **free**, we read $\sigma(z) = 2$. We need $x$ with $(2, x) \in \mathcal{I}(R)$ and $x = 2$, but $(2, 2) \notin \mathcal{I}(R)$! | **False** ($\bot$) |

Compare rows 1 and 2: swapping $\forall x \, \exists y$ to $\exists y \, \forall x$ turns a true statement into a false one! In plain English: *"everyone has a mother"* ($\forall x \, \exists y$) is true; *"there exists a single person who is everyone's mother"* ($\exists y \, \forall x$) is false.

### Variable Capture (Explained Visually)
When substituting a free variable $x$ with a term $t$ inside a formula (written $\varphi[x \mapsto t]$), watch out for **variable capture**! Consider:

$$\varphi = \exists y.\; (x \neq y) \qquad \text{("for the current } x\text{, there exists some element } y \text{ distinct from it")}$$

If we try to substitute the free variable $x$ with the term $y$ (another outer variable):

```text
WRONG (naive substitution):
  (∃ y. x != y)[x |-> y]  ===>  ∃ y. (y != y)   <-- The free 'y' was CAPTURED by ∃y!
                                                    Changed the meaning to FALSE!

CORRECT (alpha-conversion first):
  1. Rename bound y to z:       ∃ z. (x != z)
  2. Now substitute [x |-> y]:  ∃ z. (y != z)   <-- Meaning preserved intact!
```

### Translating Plain English Requirements to FOL (4 Patterns & Pitfalls)
One of the most frequent mistakes when starting to write FOL specifications is mixing up $\rightarrow$ and $\land$ inside quantifiers:
1. **"Every student takes calculus" ($\forall$ uses $\rightarrow$, NEVER $\land$):**
   * **Correct:** $\forall x.\; (\text{Student}(x) \rightarrow \text{TakesCalc}(x))$ *"for every $x$, **if** $x$ is a student, then $x$ takes calculus"*.
   * **Fatal error:** $\forall x.\; (\text{Student}(x) \land \text{TakesCalc}(x))$ would assert that **every object in the universe** (including rocks and numbers!) is a student!
2. **"Some student takes calculus" ($\exists$ uses $\land$, NEVER $\rightarrow$):**
   * **Correct:** $\exists x.\; (\text{Student}(x) \land \text{TakesCalc}(x))$ *"there exists at least one $x$ who is a student **and** takes calculus"*.
   * **Fatal error:** $\exists x.\; (\text{Student}(x) \rightarrow \text{TakesCalc}(x))$ would become trivially true simply because there is a dog that is *not* a student (a false premise makes $\rightarrow$ true)!
3. **"Every distinct element has a distinct image" (Injective Function):**
   $$\forall x, y.\; (x \neq y) \rightarrow \big(f(x) \neq f(y)\big) \quad \equiv \quad \forall x, y.\; \big(f(x) = f(y)\big) \rightarrow (x = y)$$
4. **"There exists exactly one element with property $P$" ($\exists! x.\, P(x)$):**
   $$\exists x.\; \Big(P(x) \;\land\; \forall y.\; \big(P(y) \rightarrow y = x\big)\Big)$$
   *(There exists an $x$ satisfying $P$, and any other $y$ that also satisfies $P$ equals $x$.)*

### Testing the $\forall x.\, (P(x) \rightarrow Q(x))$ vs. $\forall x.\, (P(x) \land Q(x))$ Mistake on $D = \{1, 2, 3\}$
To never make this mistake again, evaluate on $D = \{1, 2, 3\}$ with $\mathcal{I}(P) = \{2\}$ (*"only 2 is an even prime"*) and $\mathcal{I}(Q) = \{2, 3\}$:
* **With $\rightarrow$: $\forall x.\, (P(x) \rightarrow Q(x))$**
  * $x = 1$: $1 \notin \mathcal{I}(P)$ (false $\rightarrow$ anything is **vacuously true**!).
  * $x = 2$: $2 \in \mathcal{I}(P)$ and $2 \in \mathcal{I}(Q)$ (**true**!).
  * $x = 3$: $3 \notin \mathcal{I}(P)$ (**vacuously true**!).
  * **Result:** **$\top$** (*"every $P$ is also $Q$"*).
* **With $\land$: $\forall x.\, (P(x) \land Q(x))$**
  * Fails immediately at $x = 1$ because $1 \notin \mathcal{I}(P)$! **Result:** **$\bot$**.

---

## 2. Equality, Uninterpreted Symbols (EUF) vs. Interpreted Symbols (LIA)

Built-in equality ($=$) plays a special role in FOL: every world $\mathcal{M}$ must treat it as genuine equality (reflexive, symmetric, transitive) and obey the **congruence axioms** [1, 19]:

$$\forall x, y.\; (x = y) \rightarrow \big(f(\dots, x, \dots) = f(\dots, y, \dots)\big)$$
$$\forall x, y.\; (x = y) \rightarrow \big(P(\dots, x, \dots) \leftrightarrow P(\dots, y, \dots)\big)$$

**How to read this in plain English:** "If $x$ and $y$ are the same object, then applying any function $f$ (or testing any predicate $P$) on $x$ produces the exact same result as on $y$—pure mathematical functions are deterministic."

### Practical Difference: EUF vs. LIA in Verification Engineering
Suppose you need to prove two properties of real code [1]:
1. **EUF Case (Equality with Uninterpreted Functions):**
   `if (a == b) { assert(sha256(a) == sha256(b)); }`
   Do we need to model the thousands of bitwise rounds of `sha256`? **No!** The property holds simply because `sha256` is deterministic: equal inputs yield equal outputs. Treating `sha256` as an **uninterpreted symbol** $f$, checking $(a = b) \rightarrow (f(a) = f(b))$ is decided in microseconds by pure congruence!
2. **LIA Case (Linear Integer Arithmetic):**
   `if (x > 0) { assert(x + 1 > 1); }`
   If we treated `+` and `>` as uninterpreted symbols, the verifier could invent a crazy world where $1 = 1$, $x = 2$, $\mathcal{I}(+)(2, 1) = 0$, and $\mathcal{I}(>)(0, 1) = \bot$—returning a spurious counterexample! Because the proof relies on the actual mathematical laws of integer addition and order, we need **interpreted symbols** in the LIA theory [1].

### Step-by-Step Congruence Proof (EUF)
Suppose a compiler optimized two expressions and we want to prove that the following conjunction of premises with the negated bug is **UNSAT** without knowing anything about the code of `f` and `g`:
$$a = b \quad \land \quad f(a) = c \quad \land \quad g(c) \neq g(f(b))$$
1. Since $a = b$, by the congruence axiom for $f$, we deduce **$f(a) = f(b)$**.
2. Since $f(a) = c$ and equality is symmetric/transitive, we deduce **$c = f(b)$**.
3. Applying congruence now to $g$, from $c = f(b)$ we deduce **$g(c) = g(f(b))$**.
4. This directly contradicts the premise $g(c) \neq g(f(b))$! Therefore it is **UNSAT**—validating the optimization regardless of what `f` and `g` compute [1, 19].

---

## 3. Prenex Normal Form (PNF) and Step-by-Step Skolemization

First-order automated theorem provers (such as Vampire and E Prover) [19] operate by **refutation over clauses**, just as we saw in Stage 01—but first they must eliminate all $\forall$ and $\exists$ without losing equisatisfiability.

```mermaid
flowchart LR
    F["Arbitrary FOL Formula"] -->|"1. Eliminate → and ↔; push ¬ inward (NNF)"| NNF["1st-Order NNF"]
    NNF -->|"2. Rename bound vars (α) and pull Qs left"| PNF["Prenex Normal Form (PNF)"]
    PNF -->|"3. Replace ∃y with sk(x1..xr)"| Sk["Skolem Form (∀ only)"]
    Sk -->|"4. Drop implicit ∀ and distribute CNF"| Cl["Clauses for Unification / Resolution"]
```

### Step-by-Step Example 1 (Skolem Constant)
Convert $\Phi = \neg\big(\forall x.\, (P(x) \rightarrow \exists y.\, Q(x, y))\big)$:
1. **First-Order NNF** using $\neg(\forall x.\, A) \equiv \exists x.\, \neg A$ and $\neg(\exists x.\, A) \equiv \forall x.\, \neg A$:
   * Eliminate $\rightarrow$: $\neg\big(\forall x.\, (\neg P(x) \lor \exists y.\, Q(x, y))\big)$
   * Push $\neg$ through $\forall x$: $\exists x.\, \neg\big(\neg P(x) \lor \exists y.\, Q(x, y)\big)$
   * De Morgan and push $\neg$ through $\exists y$: $\exists x.\, \big(P(x) \land \forall y.\, \neg Q(x, y)\big)$
2. **PNF:** pull $\forall y$ to the front while preserving relative order:
   $$\Phi_{\text{PNF}} = \exists x \, \forall y.\; \big(P(x) \land \neg Q(x, y)\big)$$
3. **Skolemization:** since $\exists x$ has no $\forall$ to its left ($r = 0$), we replace $x$ with a fresh **Skolem constant** $c_0$:
   $$\Phi_{\text{Skolem}} = \forall y.\; \big(P(c_0) \land \neg Q(c_0, y)\big)$$
4. **Clauses (with $\forall y$ implicit):** $\{ P(c_0),\quad \neg Q(c_0, y) \}$.

### Step-by-Step Example 2 (Multiple Nested Skolem Functions)
See how the arity of a Skolem function depends on how many $\forall$ quantifiers appear to the left of each $\exists$:
$$\Psi = \forall x.\; \Big( \big(\exists y.\, R(x, y)\big) \;\land\; \forall z \, \exists w.\, S(x, z, w) \Big)$$
1. **PNF** (all variables already have distinct names, so we pull quantifiers out preserving order):
   $$\Psi_{\text{PNF}} = \forall x \, \exists y \, \forall z \, \exists w.\; \big(R(x, y) \land S(x, z, w)\big)$$
2. **Left-to-right Skolemization:**
   * Quantifier $\exists y$ is preceded only by $\forall x$. Thus $y$ may depend on $x$: we replace $y$ with the **1-argument Skolem function** $f(x)$!
   * Quantifier $\exists w$ is preceded by both $\forall x$ and $\forall z$. Thus $w$ may depend on both: we replace $w$ with the **2-argument Skolem function** $g(x, z)$!
   $$\Psi_{\text{Skolem}} = \forall x \, \forall z.\; \big(R(x, f(x)) \land S(x, z, g(x, z))\big)$$
3. **Final clauses:** $\{ R(x, f(x)),\quad S(x, z, g(x, z)) \}$ [19].

### Step-by-Step Example 3 (The Critical Role of Parentheses in Implication)
Compare two nearly identical formulas:
* **Version A:** $\big(\forall x.\, P(x)\big) \rightarrow Q$ *(the $\forall x$ scopes only over the left side of $\rightarrow$!)*
  1. Eliminate $\rightarrow$: $\neg(\forall x.\, P(x)) \lor Q$.
  2. Push $\neg$ through $\forall x$: $(\exists x.\, \neg P(x)) \lor Q$.
  3. Pull the quantifier to the front: **$\exists x.\; (\neg P(x) \lor Q)$**!
  *(It turned into **$\exists x$**! In plain English: "if everyone being mortal implies Q, it suffices for one immortal to exist to satisfy the negation".)*
* **Version B:** $\forall x.\; \big(P(x) \rightarrow Q\big)$ *(the $\forall x$ wraps the entire implication!)*
  Here the quantifier is already in front: $\forall x.\; (\neg P(x) \lor Q)$, which requires **$\forall x$** rather than $\exists x$! Always check the exact scope of parentheses before moving any quantifier to PNF.

### Summary Table: The 4 Negation and PNF Rules

| Original Formula | Equivalent PNF Form | Memory Aid |
| :--- | :--- | :--- |
| $\neg(\forall x.\, \varphi(x))$ | $\exists x.\, \neg \varphi(x)$ | "Not everyone passes" = "Someone fails" |
| $\neg(\exists x.\, \varphi(x))$ | $\forall x.\, \neg \varphi(x)$ | "Nobody passes" = "Everyone fails" |
| $(\forall x.\, \varphi(x)) \rightarrow \psi$ *(with $x$ not free in $\psi$)* | $\exists x.\, (\varphi(x) \rightarrow \psi)$ | Implicit negation in the antecedent flips $\forall$ to $\exists$! |
| $\psi \rightarrow (\forall x.\, \varphi(x))$ *(with $x$ not free in $\psi$)* | $\forall x.\, (\psi \rightarrow \varphi(x))$ | In the (positive) consequent, $\forall$ keeps its $\forall$ type |

### Why Does Skolemization Preserve Only Equisatisfiability?
Compare $\varphi = \forall x \, \exists y.\, R(x, y)$ with its Skolemized form $\varphi_{\text{Sk}} = \forall x.\, R(x, f(x))$:
* $\varphi$ mentions only predicate $R$ (the original signature lacks symbol $f$). Any model $\mathcal{M}$ satisfying $\varphi$ can be extended by picking for $f(x)$ one of the $y$ values guaranteed to exist for each $x$, thereby satisfying $\varphi_{\text{Sk}}$.
* Conversely, if $\varphi_{\text{Sk}}$ is satisfiable, forgetting the function $f$ leaves $\varphi$ satisfied on the same domain!
* Hence $\varphi$ is SAT **if and only if** $\varphi_{\text{Sk}}$ is SAT ($\varphi \equiv_{\text{sat}} \varphi_{\text{Sk}}$)—precisely what a refutation prover needs [19].

---

## Lab Guide

1. Over $D = \{1, 2, 3\}$, invent an interpretation $\mathcal{I}(R)$ different from the one in Section 1 where both $\forall x \, \exists y.\, R(x, y)$ and $\exists y \, \forall x.\, R(x, y)$ are **true**.
2. Translate into FOL with equality the three axioms of an equivalence relation (reflexive, symmetric, and transitive).
3. Manually apply NNF, PNF, Skolemization, and clausification to $\neg\big(\exists x \, \forall y.\, R(x, y) \rightarrow \forall y \, \exists x.\, R(x, y)\big)$ and compare the generated Skolem constants/functions.
4. Analyze `if (x == y && a > 0) { assert(f(x) + a > f(y)); }` and classify which symbols belong to EUF (`f`) and which require LIA (`+`, `>`, `0`) [1].

---

## References

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[19]** Laura Kovács & Andrei Voronkov — *First-Order Theorem Proving and VAMPIRE*.
