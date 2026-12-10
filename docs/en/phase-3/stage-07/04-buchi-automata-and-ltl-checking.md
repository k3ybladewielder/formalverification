# 04 — Büchi Automata & Automata-Based LTL Model Checking

[Stage 07 Index](./README.md) | [Previous: 03 — Temporal Logics: LTL, CTL & CTL*](./03-ltl-and-ctl-temporal-logics.md) | [Next Stage: Stage 08 →](../stage-08/README.md)

---

From compilers, you already know finite automata (NFA/DFA) that read a **finite** string (such as `"if"` or `"123"`) and decide acceptance upon reaching the end of the string. Yet a network protocol or operating system **never terminates**—its traces are **infinite** words ($\omega$-words)! How can an algorithm running in finite time and finite memory verify that *no* infinite trace of a Transition System $TS$ violates an LTL formula $\varphi$?

The elegant solution—introduced by Moshe Vardi and Pierre Wolper in 1986 and used at the core of industrial checkers like **SPIN** and **NuSMV**—turns temporal logic into graph theory in three moves: (1) **negate** the property ($\neg\varphi$, searching for a bug); (2) translate $\neg\varphi$ into a **Nondeterministic Büchi Automaton (NBA)** that accepts exactly the traces violating $\varphi$; and (3) take the product of $TS$ with that automaton and search for a **reachable cycle (lasso)** passing through an accepting state [8, 38].

---

## Concepts and Terminology

### 1. Infinite Words and Büchi Automata
* **$\omega$-Word (Infinite Word):** An infinite sequence $w = A_0 A_1 A_2 \dots \in \Sigma^\omega$ over a finite alphabet $\Sigma$ (in model checking, the alphabet is $\Sigma = 2^{AP}$, i.e., the possible state labels $L(s)$) [38]. The Greek letter $\omega$ ("omega") denotes the first countably infinite ordinal ($\mathbb{N}$).
* **Nondeterministic Büchi Automaton (NBA):** A 5-tuple $\mathcal{A} = (Q, \Sigma, \delta, Q_0, F)$ structurally identical to a classical NFA ($Q$ = states, $\Sigma$ = alphabet, $\delta$ = transition relation, $Q_0$ = initial states, $F$ = accepting states), differing **only in the rule for what it means to accept an infinite word** [38].
* **Büchi Acceptance Condition:** Because an $\omega$-word never ends, there is no "final state." Instead, an infinite run $\rho = q_0 q_1 q_2 \dots$ is **accepted** if and only if it visits some state in $F$ **infinitely often** ($\text{Inf}(\rho) \cap F \neq \emptyset$) [38]. *(Watch out: visiting $F$ once or a hundred times and then leaving $F$ forever does **not** accept!)*
* **Generalized Büchi Automaton (GNBA):** A variant with multiple acceptance sets $\mathcal{F} = \{F_1, F_2, \dots, F_k\}$, where a run must visit **each** $F_i$ infinitely often. It simplifies automatic translation of large LTL formulas and converts into a standard NBA using a cyclic counter from $1$ to $k$ [38].

### 2. Product and Cycle-Search Algorithms
* **Synchronous Product ($TS \otimes \mathcal{A}_{\neg\varphi}$):** A combined graph whose states are pairs $\langle s, q \rangle$ (current system state + current automaton state observing label $L(s)$), advancing **together in lockstep** [38].
* **Emptiness Check:** Asking whether the product accepts any word. If the set of accepted words is **empty**, no system trace violates $\varphi$ ($TS \models \varphi$); if non-empty, the algorithm returns a counterexample **lasso** [38].
* **Nested Depth-First Search (NDFS):** An ingenious algorithm by Courcoubetis et al. that detects accepting cycles using two depth-first searches (blue and red) and only 2 extra memory bits per state [38].
* **Strongly Connected Components (SCCs) / Tarjan:** An alternative algorithm that partitions the graph into subgraphs where every node reaches every other node, searching for a non-trivial SCC containing an accepting state [38].

---

## 1. The Complete LTL Verification Pipeline

We want to prove $TS \models \varphi$, i.e., $\text{Traces}(TS) \subseteq \text{Words}(\varphi)$. By set theory, this is equivalent to proving that the intersection between system traces and traces that **violate** $\varphi$ is empty:

$$TS \models \varphi \iff \text{Traces}(TS) \cap \text{Words}(\neg\varphi) = \emptyset$$

**Plain-English reading:** *"System $TS$ satisfies formula $\varphi$ if and only if there exists no trace of the system that is also a trace of the negation $\neg\varphi$."*

```mermaid
flowchart LR
    PHI["LTL Formula φ"] -->|"Negate"| NEG["¬φ (What we want to prove impossible)"]
    NEG -->|"Vardi-Wolper / Tableau"| NBA["Büchi Automaton A_¬φ"]
    TS["Transition System TS"] --> PROD["Synchronous Product TS ⊗ A_¬φ"]
    NBA --> PROD
    PROD -->|"NDFS or Tarjan SCC"| CHECK{"Reachable cycle passing through F?"}
    CHECK -->|"No (Empty Language)"| OK["TS |= φ (Verified!)"]
    CHECK -->|"Yes"| LASSO["Counterexample: Prefix + Cycle (Lasso)"]
```

### 1.1 How Does Automatic LTL-to-NBA Translation (Vardi–Wolper / GPVW) Work?
When SPIN or NuSMV translates an arbitrary LTL formula $\psi = \neg\varphi$ into an automaton, it does not guess states by eye—it uses a systematic 3-step algorithm [8, 38]:
1. **Negation Normal Form (NNF):** Push all negations `¬` inward until they sit only directly in front of atomic propositions (`¬p`), using $\neg\Box p \equiv \Diamond\neg p$, $\neg\Diamond p \equiv \Box\neg p$, and $\neg(p \, U \, q) \equiv \neg q \, R \, \neg p$.
2. **Temporal Expansion (Present vs. Next):** Apply the identities $p \, U \, q \equiv q \lor (p \land \bigcirc(p \, U \, q))$ and $p \, R \, q \equiv q \land (p \lor \bigcirc(p \, R \, q))$ to split each **GNBA** state into two parts: what must hold **now** ($L(s)$) and the $\bigcirc(\dots)$ obligations that must hold in the **next step**.
3. **Anti-Postponement Acceptance Set:** Consider the danger of $\Diamond q \equiv \top \, U \, q$ ("$q$ happens eventually"): by expanding $\Diamond q \equiv q \lor \bigcirc(\Diamond q)$, a naive automaton could keep picking the $\bigcirc(\Diamond q)$ branch forever ($q_0 \to q_0 \to q_0 \dots$), postponing $q$ eternally without ever fulfilling it! To forbid that cheat, the algorithm creates a Büchi acceptance set $F_{\psi_1 U \psi_2}$ containing only states where **either** $\psi_1 \, U \, \psi_2$ is not required **or** $\psi_2$ has already been satisfied at that step—forcing the cycle to genuinely fulfill every `Until` promise infinitely often [38]!

---

## 2. Step by Step: Building the NBA for $\neg(\Box\Diamond p) \equiv \Diamond\Box\neg p$

Suppose we want to verify the recurrence property $\varphi = \Box \Diamond p$ (*"always eventually $p$ occurs"*, i.e., "$p$ occurs infinitely often").
1. **Negate the formula:**
   $$\neg\varphi = \neg(\Box \Diamond p) \equiv \Diamond \Box \neg p$$
   **Plain-English reading:** *"From some future instant onward, $p$ never becomes true again."*
2. **Construct the NBA $\mathcal{A}_{\Diamond\Box\neg p}$:**
   * Alphabet: $\Sigma = 2^{\{p\}} = \{ \emptyset, \{p\} \}$ (where $\emptyset$ means $\neg p$ and $\{p\}$ means $p$).
   * States: $Q = \{q_0, q_1\}$, initial $Q_0 = \{q_0\}$, accepting $F = \{q_1\}$ (drawn with a double circle).
   * Transitions:
     * $q_0 \xrightarrow{\top} q_0$ (accepts any letter, `{p}` or `∅`): *"I am still in the initial phase before $\neg p$ stabilizes; I wait in $q_0$."*
     * $q_0 \xrightarrow{\neg p} q_1$ (only with `∅`): *"I nondeterministically guess that $\Box\neg p$ starts NOW! I jump to $q_1$."*
     * $q_1 \xrightarrow{\neg p} q_1$ (only with `∅`): *"I stay in $q_1 \in F$ as long as $p$ remains false. If $p$ appears, I die (no outgoing transition)!"*

```mermaid
flowchart LR
    INIT((" ")) --> Q0(("q0"))
    Q0 -->|"any (p or ¬p)"| Q0
    Q0 -->|"¬p"| Q1((("q1 ∈ F")))
    Q1 -->|"¬p"| Q1
```

**Why is nondeterminism at $q_0$ mandatory?** If a word starts with $\neg p$, the automaton cannot tell from the first step alone whether that $\neg p$ is already the permanent start of $\Box\neg p$ or whether another $p$ will appear later! Thus $q_0$ has two choices on $\neg p$: remain in $q_0$ or gamble on moving to $q_1$. It is a classic theorem that no *Deterministic* Büchi Automaton (DBA) can recognize $\Diamond\Box\neg p$ [38]!

---

## 3. Step by Step: Synchronous Product $TS \otimes \mathcal{A}_{\neg\varphi}$ and *Lasso* Detection

Now let us run the entire algorithm by hand on a concrete 3-state system!

### Step 1: Define the 3-state $TS$
Consider $TS$ with $S = \{s_0, s_1, s_2\}$, initial state $I = \{s_0\}$, and proposition $AP = \{p\}$:
* Labels: $L(s_0) = \{p\}$ ($p$ holds), $L(s_1) = \emptyset$ ($\neg p$ holds), $L(s_2) = \emptyset$ ($\neg p$ holds).
* Transitions of $TS$: $s_0 \to s_1$, $s_1 \to s_0$, $s_1 \to s_2$, and $s_2 \to s_2$.

Intuitively, does $TS \models \Box\Diamond p$ hold? **No!** Because although the good path $(s_0 s_1)^\omega$ exists where $p$ occurs infinitely often, the bad path $s_0 \to s_1 \to s_2 \to s_2 \to \dots$ also exists, where $p$ never happens again!

### Step 2: Formal rules of the Synchronous Product $TS \otimes \mathcal{A}$
Using the standard convention of Baier & Katoen [38] (where the automaton transition consumes the label of the system state being entered):
* **Initial states of the product:** A pair $\langle s_0, q \rangle$ is initial if $s_0 \in I$ and there exists $q_{\text{init}} \in Q_0$ such that $q_{\text{init}} \xrightarrow{L(s_0)} q$.
  * Since $s_0 \in I$ has $L(s_0) = \{p\}$ and $Q_0 = \{q_0\}$, the only transition from $q_0$ accepting $\{p\}$ is $q_0 \xrightarrow{\top} q_0$.
  * Thus, the sole initial state of the product is **`<s0, q0>`**.
* **Transitions of the product:** $\langle s, q \rangle \to \langle s', q' \rangle$ iff $s \to s'$ in $TS$ **and** $q \xrightarrow{L(s')} q'$ in $\mathcal{A}$.
* **Accepting states of the product:** $F_\otimes = \{ \langle s, q \rangle \mid q \in F \} = \{ \langle s, q_1 \rangle \mid s \in S \}$.

### Step 3: Complete Reachable Table of the Product $TS \otimes \mathcal{A}_{\Diamond\Box\neg p}$

| Product State | Initial? | Accepting ($\in F_\otimes$)? | Valid Successors ($s \to s'$ and $q \xrightarrow{L(s')} q'$) | Note |
| :--- | :--- | :--- | :--- | :--- |
| **`<s0, q0>`** | **Yes** | No | `<s1, q0>`, `<s1, q1>` | `s1` has $\neg p$, so `q0` may stay in `q0` or guess `q1` |
| **`<s1, q0>`** | No | No | `<s0, q0>`, `<s2, q0>`, `<s2, q1>` | `s0` ($p$) keeps `q0`; `s2` ($\neg p$) goes to `q0` or `q1` |
| **`<s1, q1>`** | No | **Yes ($q_1 \in F$)** | `<s2, q1>` *(branch to `s0` dies!)* | `q1` requires $\neg p$; `s0` has $p$, so `<s1, q1> -> <s0, ...>` does not exist! |
| **`<s2, q0>`** | No | No | `<s2, q0>`, `<s2, q1>` | `s2` ($\neg p$) stays trapped in `s2` |
| **`<s2, q1>`** | No | **Yes ($q_1 \in F$)** | **`<s2, q1>`** | **Accepting self-loop!** |

### Step 4: Execute Nested DFS (NDFS) Step by Step
How does the NDFS algorithm automatically find this accepting cycle without enumerating infinite paths [38]? Follow the color flags (`blue` = visited in 1st DFS, `red` = visited in 2nd DFS) and the active stack:

| Stage | NDFS Action | Active Blue Stack | Accepting State Triggered? | Outcome |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Enters `<s0, q0>` (`blue`), then `<s1, q0>` (`blue`) | `[<s0,q0>, <s1,q0>]` | No | Sees `<s0,q0>` already `blue` (skips), proceeds to `<s2, q0>` |
| **2** | Enters `<s2, q0>` (`blue`), proceeds to `<s2, q1>` (`blue`) | `[..., <s2,q0>, <s2,q1>]` | — | `<s2, q1>` only has successor `<s2, q1>` (already `blue` and on stack!) |
| **3** | **Backtracks out of `<s2, q1>` in post-order!** Since `<s2, q1>` $\in F_\otimes$, starts **Red DFS** from `<s2, q1>` | `[..., <s2,q0>]` | **Yes (`<s2, q1>` $\in F_\otimes$)!** | Red DFS explores `<s2, q1> -> <s2, q1>` and hits its own seed `<s2, q1>`! |
| **4** | **Accepting Cycle Confirmed!** | — | — | Stops immediately and reconstructs the **lasso**: `s0 -> s1 -> (s2)^ω` |

* **Returned Counterexample (*Lasso*):**
  * **Finite prefix:** `s0` $\to$ `s1` $\to$ `s2`
  * **Infinite cycle:** `(` `s2` $)^\omega$
  * Violating trace: $\{p\}, \emptyset, \emptyset, \emptyset, \dots \models \Diamond\Box\neg p$, proving that $TS \not\models \Box\Diamond p$!

### 3.1 Second Practical Example: NBA for $\neg\Box(\text{req} \to \Diamond\text{ack})$
In the lab, you will also need the NBA for the negation of guaranteed response:
$$\neg\Box(\text{req} \to \Diamond\text{ack}) \equiv \Diamond(\text{req} \land \Box\neg\text{ack})$$
* **Plain-English reading:** *"At some point `req` occurs, and from that exact state onward `ack` never occurs again forever!"*
* **2-state NBA:** $Q = \{q_0, q_1\}$, $Q_0 = \{q_0\}$, $F = \{q_1\}$:
  * $q_0 \xrightarrow{\top} q_0$ (waits until the unanswered `req`).
  * $q_0 \xrightarrow{\text{req} \land \neg\text{ack}} q_1$ (`req` occurred and `ack` did not occur in this step—triggers the failure!).
  * $q_1 \xrightarrow{\neg\text{ack}} q_1$ (remains accepting in $q_1 \in F$ as long as `ack` never appears!). Note that if `req` and `ack` happen together in the same state, edge $q_0 \to q_1$ does not fire because `req -> <>ack` was satisfied immediately!

---

## 4. Comparison: NDFS vs. Tarjan's Algorithm (SCCs)

| Criterion | Nested DFS (NDFS) | Tarjan (Strongly Connected Components) |
| :--- | :--- | :--- |
| **Extra memory per state** | Only 2 bits (`blue`, `red`) [38] | Requires two integers (`index`, `lowlink`) + SCC stack |
| **On-the-Fly Execution** | Excellent: constructs states on demand and stops at the first *lasso* (basis of **SPIN**) [1, 38] | Also *on-the-fly*, especially well suited to GNBAs |
| **Multiple Fairness ($F_1, \dots, F_k$)** | Requires a cyclic counter multiplying states by $k$ | Directly checks whether a non-trivial SCC intersects every $F_i$! |

---

## 5. Critical Pitfalls

1. **LTL Formula Blowup ($2^{O(|\varphi|)}$):** The size of NBA $\mathcal{A}_{\neg\varphi}$ can grow exponentially with the number of operators in the formula [38]. Putting 20 fairness clauses inside the LTL formula instead of using the checker's native fairness support can blow up translation before the search even starts!
2. **Mixing Up Product Labeling Conventions:** In Baier & Katoen's convention [38], $\mathcal{A}$ reads $L(s')$ upon entering the target state; in SPIN *never claims*, it reads $L(s)$ at the source state. Mixing the two shifts the `X` (*Next*) operator by one step!
3. **Thinking Every Cycle in the Product Is a Bug:** The cycle `<s0, q0>` $\to$ `<s1, q0>` $\to$ `<s0, q0>` exists in our example above, yet it passes through **no** state with $q_1 \in F$. That cycle represents a good execution (`(s0 s1)^ω`) that does **not** violate $\Box\Diamond p$!

---

## 6. Lab Guide (Week 14 — Part 2)

Implement on paper (and optionally in Python) the final deliverable of Stage 07 [8, 38]:

1. **NBA Construction:**
   * Reproduce step by step the NBA $\mathcal{A}_{\Diamond\Box\neg p}$ and also construct the NBA for the negation of guaranteed response: $\neg \Box(\text{req} \to \Diamond \text{ack}) \equiv \Diamond(\text{req} \land \Box \neg \text{ack})$.
2. **Product and NDFS Trace:**
   * Rebuild the transition table of product $TS \otimes \mathcal{A}_{\Diamond\Box\neg p}$ using the Baier & Katoen convention and trace the Blue and Red NDFS stacks step by step until printing the *lasso* $s_0 \to s_1 \to (s_2)^\omega$ [38].

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[8]** GR(1) synthesis for LTL specification patterns - SciSpace.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 4: *Regular Properties* and Ch. 5: *Linear Temporal Logic*).

---

## Navigation

* **Top:** [Stage 07 Index](./README.md)
* **Previous:** [03 — Temporal Logics: LTL, CTL & CTL*](./03-ltl-and-ctl-temporal-logics.md)
* **Next Stage:** [Stage 08: Explicit-State Model Checking (TLA+ & SPIN) →](../stage-08/README.md)
