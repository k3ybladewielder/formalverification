# 01 — Complete Lattices, Fixed Points & Collecting Semantics

[Stage 11 Index](./README.md) | [Next: 02 — Galois Connections & Soundness Theorem](./02-galois-connections-and-soundness.md)

---

Suppose you are handed a C function with just two inputs `int a, b` and must guarantee that it **never** divides by zero or accesses an array out of bounds. Why cannot a compiler or static analyzer simply "run the program on every input" and observe what happens?

There are three direct reasons:
1. **Combinatorial explosion:** Even two 32-bit `int` variables admit $2^{32} \times 2^{32} = 2^{64} \approx 1.84 \times 10^{19}$ input pairs. At 1 billion tests per second, testing a single trivial function would take **more than 584 years**!
2. **Potentially infinite inputs and loops:** If the program reads a network stream, a continuous sensor, or runs a `while (cond())`, the number of possible execution paths is infinite.
3. **A single run sees only one path at a time:** Running the program with `a = 5, b = 2` tests a single point; it says nothing about `a = -1, b = 0`.

The core idea of **Abstract Interpretation** [3, 43] is to replace the question *"what happens in this concrete execution?"* with *"what happens when we execute the program over **abstract sets of values**?"*. Instead of computing `x = 2 + 3 = 5`, the analyzer computes something like `x ∈ (>0) + (>0) = (>0)` or `x ∈ [1, 5] + [2, 10] = [3, 15]`, summarizing **infinitely many concrete values in a single finite representation**. For this set-level reasoning to work without contradictions and always yield a well-defined answer across branches (`if/else`) and loops (`while`), we need a precise mathematical structure: the **complete lattice** and **fixed-point theorems** [1, 3, 43].

---

## Core Concepts & Terminology

### 1. Order Relations, Hasse Diagrams, and Lattices

* **Partial Order ($\sqsubseteq$) and Partially Ordered Set (*Poset*, $(L, \sqsubseteq)$):**
  A binary relation $\sqsubseteq$ over a set $L$ that lets us compare elements by "precision" or "inclusion" [3, 43].
  * **How to read this in plain English:** $x \sqsubseteq y$ reads as *"$x$ is contained in $y$"* or *"$x$ is at least as precise (restrictive) as $y$"* (or *"$y$ over-approximates $x$"*).
  * To be a partial order, $\sqsubseteq$ must satisfy three axioms:
    1. **Reflexivity:** $\forall x \in L.\; x \sqsubseteq x$ (*"every element is contained in itself"*; e.g., $[2, 5] \sqsubseteq [2, 5]$).
    2. **Antisymmetry:** $\forall x, y \in L.\; (x \sqsubseteq y \land y \sqsubseteq x) \implies x = y$ (*"if $x$ is contained in $y$ and $y$ in $x$, they are equal"*).
    3. **Transitivity:** $\forall x, y, z \in L.\; (x \sqsubseteq y \land y \sqsubseteq z) \implies x \sqsubseteq z$ (*"if $[2,3] \sqsubseteq [1,4]$ and $[1,4] \sqsubseteq [0,10]$, then $[2,3] \sqsubseteq [0,10]$"*).
  * It is called *partial* because not every pair is comparable: for example, $[1, 3]$ and $[2, 5]$ have no $\sqsubseteq$ relation between them (neither contains the other).

* **Hasse Diagram:** A graph drawing of a finite *poset* that places smaller elements below and larger elements above, drawing edges only between immediate neighbors (omitting reflexive and transitive edges to keep the diagram clean).

* **Upper Bound and Supremum (*Join*, $\sqcup$):**
  Given a subset $S \subseteq L$, an element $u \in L$ is an **upper bound** of $S$ if $\forall s \in S.\; s \sqsubseteq u$ (*"it covers every element of $S$"*). The **supremum** (least upper bound, written $\bigsqcup S$, or $x \sqcup y$ for two elements) is the **smallest** (most precise) upper bound possible.
  * **How to read this in plain English:** $x \sqcup y$ reads as *"$x$ join $y$"*—it is the **most precise merge** covering both $x$ and $y$ (used when two paths from an `if/else` rejoin).
  * **Immediate numerical example:** Over integer intervals, $[1, 3] \sqcup [5, 7] = [1, 7]$ (note that $[0, 10]$ also covers both, but $[1, 7]$ is the *least* upper bound).

* **Lower Bound and Infimum (*Meet*, $\sqcap$):**
  Given $S \subseteq L$, an element $l \in L$ is a **lower bound** if $\forall s \in S.\; l \sqsubseteq s$. The **infimum** (greatest lower bound, written $\bigsqcap S$, or $x \sqcap y$ for two elements) is the **largest** lower bound possible.
  * **How to read this in plain English:** $x \sqcap y$ reads as *"$x$ meet $y$"*—it is the **intersection / combination of constraints** of $x$ and $y$ (used when filtering a state by a Boolean guard such as `if (x < 5)`).
  * **Immediate numerical example:** $[0, 10] \sqcap [4, 20] = [4, 10]$; whereas $[0, 3] \sqcap [5, 10] = \bot$ (they share no numbers in common).

* **Bottom ($\bot$) and Top ($\top$):**
  * **$\bot$ (*Bottom* / least element):** Represents the empty set of concrete states ($\emptyset$)—that is, **unreachable code** or a logical contradiction (e.g., after `if (x > 5 && x < 2)`). $\bot \sqsubseteq x$ holds for all $x \in L$.
  * **$\top$ (*Top* / greatest element):** Represents the full set ($\Sigma$)—that is, **total absence of information** ("the variable can take *any possible value*"). $x \sqsubseteq \top$ holds for all $x \in L$.

* **Complete Lattice $(L, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$:**
  A *poset* in which **every** subset $S \subseteq L$ (finite or infinite, including $S = \emptyset$ and $S = L$) has both a supremum $\bigsqcup S$ and an infimum $\bigsqcap S$ in $L$ [3, 43]. In particular, every complete lattice automatically has $\bot = \bigsqcup \emptyset = \bigsqcap L$ and $\top = \bigsqcap \emptyset = \bigsqcup L$.

* **Ascending Chain Condition (ACC):**
  A lattice satisfies ACC if every ascending chain $x_0 \sqsubseteq x_1 \sqsubseteq x_2 \sqsubseteq \dots$ stabilizes after finitely many steps ($\exists k.\; x_k = x_{k+1} = \dots$). Finite lattices always satisfy ACC; the lattice of integer Intervals over $\mathbb{Z}$ does **not** satisfy ACC ($[0,0] \sqsubset [0,1] \sqsubset [0,2] \sqsubset \dots$ grows forever).

### 2. Collecting Semantics, Monotonicity, and Fixed Points

* **Concrete State ($\sigma \in \Sigma$) and Control-Flow Graph (CFG):**
  A **concrete state** $\sigma : \text{Var} \to \mathbb{V}$ is an instantaneous snapshot of memory (e.g., $\sigma = \{ x \mapsto 2, y \mapsto -5 \}$). A **CFG** represents the program as nodes $p_0, p_1, \dots, p_k$ (program points, or *locations* $\text{Loc}$) connected by edges labeled with instructions (`x := x + 1`) or guards (`assume(x < 3)`).

* **Concrete Collecting Semantics ($\mathcal{C} = \mathcal{P}(\Sigma)$):**
  Instead of following a single execution, we associate with each CFG point $p$ the **set of all concrete states reachable at $p$** from some valid initial input [3, 43]. The symbol $\mathcal{P}(\Sigma)$ denotes the set of all subsets of $\Sigma$ (ordered by $\subseteq$, with $\sqcup = \cup$, $\sqcap = \cap$, $\bot = \emptyset$, and $\top = \Sigma$).

* **Monotone Function ($F : L \to L$):**
  A function that preserves the partial order:
  $$\forall x, y \in L.\quad x \sqsubseteq y \implies F(x) \sqsubseteq F(y)$$
  * **How to read this in plain English:** *"If I give a larger (or less precise) set of inputs to statement $F$, the output of $F$ will also be larger (or less precise)—never smaller!"*
  * **Immediate numerical example:** For $F_{\text{+1}}(S) = \{ v + 1 \mid v \in S \}$, if $S_1 = \{1, 2\} \subseteq S_2 = \{1, 2, 5\}$, then $F_{\text{+1}}(S_1) = \{2, 3\} \subseteq \{2, 3, 6\} = F_{\text{+1}}(S_2)$.

* **Scott Continuity:**
  $F$ is Scott-continuous if it preserves suprema of ascending chains: $F\big(\bigsqcup_{n \ge 0} x_n\big) = \bigsqcup_{n \ge 0} F(x_n)$. For standard instructions in deterministic or finitely nondeterministic programs over $\mathcal{P}(\Sigma)$, this always holds.

* **Pre-Fixpoint, Fixpoint, and Post-Fixpoint:**
  * **Fixpoint:** $F(x) = x$ (*"running one more iteration of the program discovers no new states"*).
  * **Pre-fixpoint:** $x \sqsubseteq F(x)$ (*"the next iteration still covers or expands $x$"*).
  * **Post-fixpoint:** $F(x) \sqsubseteq x$ (*"applying one iteration to $x$ lands inside $x$ itself"*—that is, **$x$ is a closed inductive invariant!**) [3, 43].

---

## 1. Building a Lattice from Scratch: The Signs Domain

To move beyond abstract theory and see a lattice directly, let us construct the **Signs Lattice** $S$ for an integer variable $x \in \mathbb{Z}$. We want to answer simple questions such as *"can this variable be zero?"* or *"is this variable guaranteed to be non-negative?"*.

We start from the three disjoint basic signs:
* **`<0`** (strictly negative: $\{\dots, -3, -2, -1\}$)
* **`=0`** (exactly zero: $\{0\}$)
* **`>0`** (strictly positive: $\{1, 2, 3, \dots\}$)

The issue is: what happens when we join two branches of an `if/else`, where on one branch $x$ is `<0` and on the other $x$ is `=0`? If we only had those three labels, we would be forced to jump straight to $\top$ ("any integer"), losing the fact that $x$ is never positive! To represent exact combinations of these three blocks, we add their partial unions and the empty element, forming **8 elements**:

$$S = \{\bot,\; <0,\; =0,\; >0,\; \le 0,\; \ge 0,\; \neq 0,\; \top\}$$

Where each element represents the following concrete set of integers:
* $\bot \leftrightarrow \emptyset$ (no values / unreachable)
* `<0` $\leftrightarrow \{z \in \mathbb{Z} \mid z < 0\}$
* `=0` $\leftrightarrow \{0\}$
* `>0` $\leftrightarrow \{z \in \mathbb{Z} \mid z > 0\}$
* `<=0` $\leftrightarrow \{z \in \mathbb{Z} \mid z \le 0\} = (<0) \cup (=0)$
* `>=0` $\leftrightarrow \{z \in \mathbb{Z} \mid z \ge 0\} = (>0) \cup (=0)$
* `!=0` $\leftrightarrow \{z \in \mathbb{Z} \mid z \neq 0\} = (<0) \cup (>0)$
* $\top \leftrightarrow \mathbb{Z}$ (all integers)

### Hasse Diagram of the Signs Lattice

The partial order $a \sqsubseteq b$ simply means that the set represented by $a$ is contained in the set represented by $b$. Drawing from bottom ($\bot$) to top ($\top$), we obtain a three-dimensional cube (because there are $2^3 = 8$ subsets formed from the 3 atoms `{<0, =0, >0}`):

```mermaid
flowchart BT
    Bot["bot (empty)"] --> Neg["&lt;0"]
    Bot --> Zero["=0"]
    Bot --> Pos["&gt;0"]
    Neg --> Le0["&lt;=0"]
    Zero --> Le0
    Zero --> Ge0["&gt;=0"]
    Neg --> Ne0["!=0"]
    Pos --> Ne0
    Pos --> Ge0
    Le0 --> Top["top (any Z)"]
    Ne0 --> Top
    Ge0 --> Top
```

### Computing $\sqcup$ (*Join*) and $\sqcap$ (*Meet*) on the Hasse Diagram

On a Hasse diagram, finding $x \sqcup y$ means moving upward from $x$ and $y$ to their **lowest common ancestor** above both; finding $x \sqcap y$ means moving downward to their **highest common descendant** below both:

* **$(<0) \sqcup (=0)$:** Moving up from `<0` and `=0`, the first common ancestor is **`<=0`**.
* **$(<0) \sqcup (>0)$:** The first common ancestor above `<0` and `>0` is **`!=0`**.
* **$(<=0) \sqcup (>0)$:** Since `<=0` already includes `<0` and `=0`, joining it with `>0` covers all integers, rising to **$\top$**.
* **$(<=0) \sqcap (>=0)$:** Moving down from `<=0` and `>=0`, the greatest element below both is **`=0`** (the only number simultaneously $\le 0$ and $\ge 0$ is $0$).
* **$(<0) \sqcap (>0)$:** Moving down from `<0` and `>0`, there is nothing in common other than **$\bot$** (contradiction: no number is both negative and positive).

Because the set $S$ has only 8 elements and possesses $\sqcup$ and $\sqcap$ for every pair (and hence for every subset), $(S, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$ is a **complete lattice** and trivially satisfies **ACC** (any strictly ascending chain has at most 4 steps: $\bot \sqsubset (<0) \sqsubset (\le 0) \sqsubset \top$) [43].

---

## 2. From a CFG Program to a Fixed-Point Equation

Consider an imperative program represented by its Control-Flow Graph (CFG), with nodes $V = \{p_0, p_1, \dots, p_k\}$ ($p_0$ is the entry) and edges labeled by elementary commands or guards (`x := x + 1`, `assume(x < 3)`).

At a single program point $p$, the **concrete collecting semantics** lives in the Boolean complete lattice:

$$(\mathcal{P}(\Sigma), \subseteq, \cup, \cap, \emptyset, \Sigma)$$

For the entire program with $k+1$ points, the concrete domain is the **pointwise Cartesian product** $C = (\text{Loc} \to \mathcal{P}(\Sigma)) \cong \mathcal{P}(\Sigma)^{k+1}$, where we compare two state maps pointwise: $X \sqsubseteq Y \iff \forall p \in \text{Loc}.\; X(p) \subseteq Y(p)$ [43].

Each edge $e = (q \xrightarrow{op} p)$ defines a concrete transformer $\llbracket op \rrbracket : \mathcal{P}(\Sigma) \to \mathcal{P}(\Sigma)$:
* **Assignment:** $\llbracket x := E \rrbracket(S) = \{ \sigma[x \mapsto \llbracket E \rrbracket\sigma] \mid \sigma \in S \}$.
  * **How to read this in plain English:** *"For every possible state $\sigma$ in $S$, evaluate expression $E$ and produce a new state identical to $\sigma$, except with the value of $x$ updated."*
  * **Immediate numerical example:** If $S = \{\{x \mapsto 0\}, \{x \mapsto 1\}\}$, then $\llbracket x := x + 1 \rrbracket(S) = \{\{x \mapsto 1\}, \{x \mapsto 2\}\}$.
* **Conditional guard:** $\llbracket \text{assume}(B) \rrbracket(S) = \{ \sigma \in S \mid \llbracket B \rrbracket\sigma = \text{true} \}$.
  * **How to read this in plain English:** *"Keep only the states in $S$ in which Boolean condition $B$ is true; discard the rest."*
  * **Immediate numerical example:** If $S = \{\{x \mapsto 2\}, \{x \mapsto 3\}\}$, then $\llbracket \text{assume}(x < 3) \rrbracket(S) = \{\{x \mapsto 2\}\}$.

Collecting all incoming edges at each point $p$, the exact vector of reachable states $X \in C$ must satisfy the system of simultaneous equations:

$$X(p_0) = \Sigma_{\text{init}} \cup \bigcup_{(q \xrightarrow{op} p_0) \in E} \llbracket op \rrbracket(X(q)) \qquad\text{and}\qquad X(p_j) = \bigcup_{(q \xrightarrow{op} p_j) \in E} \llbracket op \rrbracket(X(q)) \quad (j \neq 0)$$

* **How to read this in plain English:** *"The reachable states at point $p_j$ are the union of all states arriving along edges incoming to $p_j$, after transforming each set by the instruction on its respective edge."*

Grouping all CFG equations into a single global operator $F : C \to C$, the exact set of states reachable from $\Sigma_{\text{init}}$ in $0, 1, 2, \dots$ steps is precisely the least solution of $X = F(X)$—the **least fixed point** $\text{lfp } F$ [3, 43].

---

## 3. Knaster–Tarski and Kleene Theorems

How can we be sure that $\text{lfp } F$ always exists and how can we compute it? Two classical theorems answer these questions [3, 43].

### 3.1 Knaster–Tarski Fixed-Point Theorem (1928 / 1955)

Let $(L, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$ be a **complete lattice** and $F : L \to L$ a **monotone** function. Then:
1. The set of fixed points of $F$, $\text{Fix}(F) = \{ x \in L \mid F(x) = x \}$, is non-empty.
2. The **least fixed point** exists and equals the infimum of all **post-fixpoints**:

$$\text{lfp } F = \bigsqcap \{ x \in L \mid F(x) \sqsubseteq x \}$$

* **How to read this in plain English:** *"If you gather all candidates $x$ that are closed under one program step ($F(x) \sqsubseteq x$, meaning applying the program to $x$ produces nothing outside $x$), the intersection (infimum) of all of them is precisely the least solution $\text{lfp } F$."*
* **Immediate numerical example:** In the lattice $(L = \{0, 1, 2, 3, 4\}, \le)$, let $F(x) = \max(1, x)$ when $x < 3$ and $F(x) = x$ when $x \ge 3$ (a monotone function!). The post-fixpoints ($F(x) \le x$) are $\{1, 2, 3, 4\}$, because $F(0)=1 \not\le 0$, whereas $F(1)=1 \le 1$, $F(2)=2 \le 2$, etc. The infimum (minimum) of $\{1, 2, 3, 4\}$ is $1$, so $\text{lfp } F = 1$.

> [!NOTE]
> **Why Knaster–Tarski is the pillar of verification:** Because $\text{lfp } F$ is the *infimum* (least) of all post-fixpoints, **any** post-fixpoint $x$ ($F(x) \sqsubseteq x$) automatically satisfies $\text{lfp } F \sqsubseteq x$! In practice, if a static analyzer finds *some* post-fixpoint $x$ that contains no division by zero, then the real set $\text{lfp } F$ also contains no division by zero—even without finding the exact least fixed point [3, 43].

### 3.2 Kleene Iteration Theorem

Knaster–Tarski proves that $\text{lfp } F$ exists, but does not tell us how to compute it step by step. If $F : L \to L$ is additionally **Scott-continuous**, Kleene's Theorem provides the constructive iterative recipe starting from the empty element $\bot$ [3, 43]:

$$\bot \sqsubseteq F(\bot) \sqsubseteq F^2(\bot) \sqsubseteq \dots \sqsubseteq F^n(\bot) \sqsubseteq \dots \qquad \text{and} \qquad \text{lfp } F = \bigsqcup_{n \ge 0} F^n(\bot)$$

* **How to read this in plain English:** *"Start with everything empty ($\bot$). Apply the program operator $F$ repeatedly: $F^1(\bot), F^2(\bot), F^3(\bot), \dots$. This sequence never shrinks (it is ascending) and the union of all steps converges to the least fixed point $\text{lfp } F$."*

---

## 4. Step-by-Step Worked Example: Manual Kleene Iteration on a CFG

Consider the following C program and its Control-Flow Graph with 4 points ($p_0, p_1, p_2, p_3$):

```c
// p0: entry (assume initial states Sigma_init = { x |-> v : v in Z })
int x = 0;
// p1: loop header
while (x < 3) {
    // p2: loop body
    x = x + 1;
}
// p3: loop exit
```

```mermaid
flowchart TD
    P0["p0 (Entry)"] -->|"x := 0"| P1["p1 (Loop Header)"]
    P1 -->|"assume(x &lt; 3)"| P2["p2 (Body)"]
    P2 -->|"x := x + 1"| P1
    P1 -->|"assume(x &gt;= 3)"| P3["p3 (Exit)"]
```

We write the global operator $F(X)$ over the sets of values of `x` at $(p_0, p_1, p_2, p_3)$:
* $X_{\text{new}}(p_0) = \mathbb{Z}$ (arbitrary possible states at function entry)
* $X_{\text{new}}(p_1) = \{0 \mid X(p_0) \neq \emptyset\} \cup \{v + 1 \mid v \in X(p_2)\}$
* $X_{\text{new}}(p_2) = \{v \in X(p_1) \mid v < 3\}$
* $X_{\text{new}}(p_3) = \{v \in X(p_1) \mid v \ge 3\}$

Now we execute Kleene iteration **manually** starting from $X_0 = \bot = (\emptyset, \emptyset, \emptyset, \emptyset)$ and $X_{n+1} = F(X_n)$ step by step:

| Iteration $n$ | $p_0$ (Entry) | $p_1$ (Header) | $p_2$ (Body `x < 3`) | $p_3$ (Exit `x >= 3`) | What happened in this step? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $n = 0$ ($F^0(\bot)$) | $\emptyset$ | $\emptyset$ | $\emptyset$ | $\emptyset$ | Empty initial state at every point |
| $n = 1$ ($F^1(\bot)$) | $\mathbb{Z}$ | $\emptyset$ | $\emptyset$ | $\emptyset$ | $\Sigma_{\text{init}}$ enters $p_0$ |
| $n = 2$ ($F^2(\bot)$) | $\mathbb{Z}$ | $\{0\}$ | $\emptyset$ | $\emptyset$ | Edge `x := 0` propagates $p_0 \to p_1$ |
| $n = 3$ ($F^3(\bot)$) | $\mathbb{Z}$ | $\{0\}$ | $\{0\}$ | $\emptyset$ | At $p_1$, `0 < 3` is true $\to$ enters $p_2$; `0 >= 3` is false |
| $n = 4$ ($F^4(\bot)$) | $\mathbb{Z}$ | $\{0, 1\}$ | $\{0\}$ | $\emptyset$ | Body `x := x + 1` sends $\{1\}$ back to $p_1$ ($\{0\} \cup \{1\}$) |
| $n = 5$ ($F^5(\bot)$) | $\mathbb{Z}$ | $\{0, 1\}$ | $\{0, 1\}$ | $\emptyset$ | `1 < 3` is true $\to$ enters $p_2$ |
| $n = 6$ ($F^6(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2\}$ | $\{0, 1\}$ | $\emptyset$ | `x := x + 1` sends $\{2\}$ back to $p_1$ |
| $n = 7$ ($F^7(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2\}$ | $\{0, 1, 2\}$ | $\emptyset$ | `2 < 3` is true $\to$ enters $p_2$ |
| $n = 8$ ($F^8(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2, 3\}$ | $\{0, 1, 2\}$ | $\emptyset$ | `x := x + 1` sends $\{3\}$ back to $p_1$ |
| $n = 9$ ($F^9(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2, 3\}$ | $\{0, 1, 2\}$ | $\{3\}$ | At $p_1$, `3 < 3` is false (does not enter $p_2$), while `3 >= 3` reaches $p_3$! |
| $n = 10$ ($F^{10}(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2, 3\}$ | $\{0, 1, 2\}$ | $\{3\}$ | **$F^{10}(\bot) = F^9(\bot)$: stabilized! We found $\text{lfp } F$!** |

Notice how iteration rigorously discovered that at exit $p_3$ we have $x \in \{3\}$, inside body $p_2$ we have $x \in \{0, 1, 2\}$, and at header $p_1$ we have $x \in \{0, 1, 2, 3\}$.

---

## 5. Why Is Concrete Collecting Semantics Uncomputable?

If Kleene iteration in $\mathcal{P}(\Sigma)$ worked so cleanly for `while (x < 3)`, why do static analyzers not use it directly on real code? There are **two insurmountable barriers** [1, 3, 43]:

1. **Infinite Ascending Chains ($\mathcal{P}(\Sigma)$ does not satisfy ACC):**
   Replace the guard `x < 3` with an input-dependent loop (`while (x < n)`) or an event loop (`while (1) { x = x + 1; }`). Concrete iteration generates:
   $$F^2(\bot)(p_1) = \{0\} \subset \{0, 1\} \subset \{0, 1, 2\} \subset \dots \subset \{0, 1, \dots, k\} \subset \dots$$
   Kleene iteration in the concrete domain **never terminates**! Even for a bounded loop `while (x < 1000000000)`, it would burn billions of steps and gigabytes of memory just counting `x`.
2. **Fundamental Undecidability (Halting Problem and Rice's Theorem):**
   If there existed an algorithm capable of computing $\text{lfp } F(p)$ exactly for any program, we could ask whether the exit point $p_{\text{exit}}$ satisfies $\text{lfp } F(p_{\text{exit}}) \neq \emptyset$—deciding Turing's **Halting Problem** exactly [1]. By **Rice's Theorem**, **every non-trivial semantic property about the behavior of arbitrary programs is undecidable** [1].

That is precisely why we abandon exact computation in $\mathcal{P}(\Sigma)$ and instead compute an **approximate post-fixpoint** in an **abstract domain** $(A, \sqsubseteq^\sharp)$ connected to the concrete world by a **Galois Connection**—the subject of the next module [3, 43].

---

## 6. Common Pitfalls & Engineering Mistakes

* **Confusing "Least Fixed Point" with "Greatest Fixed Point" ($\text{gfp } F$):** In forward reachability analysis, we start from $\bot$ (empty) to obtain the **least** fixed point ($\text{lfp } F$). If you start at $\top$ ("everything is possible") and apply $F$ top-down, you obtain the *greatest* fixed point ($\text{gfp } F$), which preserves unreachable states that sustain themselves inside dead loops (e.g., `if (false) { while (true) x = x; }` would keep `x = top`!) [3, 43].
* **Writing Non-Monotone Transformers:** If an analyzer implements a heuristic where widening the input set causes the analyzer to return a *smaller* output set (violating $x \sqsubseteq y \implies F(x) \sqsubseteq F(y)$), the Knaster–Tarski and Kleene Theorems fail, causing infinite oscillation or loss of *soundness*.
* **Assuming You Must Find the Exact $\text{lfp } F$:** By the Knaster–Tarski Theorem, **any** post-fixpoint $x$ ($F(x) \sqsubseteq x$) is already a *sound* over-approximation of $\text{lfp } F$. Refinement and *narrowing* work to reduce false alarms, not to make the proof valid [3, 43].

---

## 7. Hands-On Lab (Week 21 — Part 1)

As practical preparation for the Week 21 Python analyzer [43]:
1. **Construction and Algebra on the Signs Lattice:** Using the Hasse diagram from Section 1, fill out a complete $8 \times 8$ table for $x \sqcup y$ and $x \sqcap y$, verifying that both are associative, commutative, and idempotent ($x \sqcup x = x$).
2. **Kleene Simulation in Python:** Write a short script using `frozenset` of integers for the 4 points $(p_0, p_1, p_2, p_3)$ of the CFG in Section 4 with `while (x < 5)` and print $F^n(\bot)$ step by step until stabilization. Next, remove the condition `x < 5` (`while (1)`) and observe the ascending chain diverge indefinitely.

---

## References

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation — and core texts *Static Program Analysis* (Møller & Schwartzbach) and *Principles of Abstract Interpretation* (P. Cousot) ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))

---

## Navigation

* **Up:** [Stage 11 Index](./README.md)
* **Next:** [02 — Galois Connections & Soundness Theorem](./02-galois-connections-and-soundness.md)
