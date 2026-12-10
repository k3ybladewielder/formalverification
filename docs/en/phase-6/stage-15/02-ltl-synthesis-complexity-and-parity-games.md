# 02 — General LTL Complexity (2EXPTIME) and Parity Games

[Stage 15 Index](./README.md) | [Previous: 01 — Infinite Games and Realizability](./01-reactive-games-and-realizability.md) | [Next: 03 — GR(1) Fragment and Spectra](./03-gr1-synthesis-and-spectra.md)

---

In Stage 7 we saw that LTL *Model Checking* has **PSPACE-complete** complexity—requiring only "one" exponential blowup to turn $\neg\varphi$ into a **Nondeterministic Büchi Automaton (NBA)** [8, 38]. So why does **general LTL synthesis** jump to a vastly more expensive complexity class, **2EXPTIME-complete** [40, 57]? In this module, we explain from scratch why nondeterminism works in *model checking* yet breaks completely in a reactive game, how **determinization** (Safra/Piterman) triggers a second exponential blowup, and how a **Parity Game** works step by step [40, 57].

## Core Concepts and Terminology

### 1. Automata over Infinite Words ($\omega$-Automata)
* **$\omega$-Word (Infinite Run):** An endless sequence of symbols $w = a_0 a_1 a_2 \dots \in \Sigma^\omega$ (where each $a_t = \vec{x}_t \cup \vec{y}_t$ is the combination of inputs and outputs at cycle $t$).
* **Nondeterministic Büchi Automaton (NBA):** A state machine with possible multiple next-state choices (nondeterminism) that accepts an infinite word if there exists *at least one* infinite run that visits the accepting state set $F$ infinitely often ($\text{Inf}(\rho) \cap F \neq \emptyset$) [8, 38]. Every LTL formula $\varphi$ compiles to an NBA of size $2^{O(|\varphi|)}$.
* **Deterministic Büchi Automaton (DBA):** Deterministic version of an NBA (for each state and input, there is **exactly one** next state). Unlike automata over finite words (NFA $\equiv$ DFA), **DBAs are strictly less expressive than NBAs**: there are simple LTL formulas (such as $\Diamond\Box p$) that no DBA can recognize!
* **Parity Condition and DPA (*Deterministic Parity Automaton*):** Deterministic automaton where each state (or transition) is assigned an integer color/priority $c \in \{0, 1, \dots, d\}$. Under the **max-even** convention (or **min-even**, depending on the tool), an infinite word is accepted if and only if the **largest** (or smallest) color visited infinitely often is **even** [57]. DPAs are fully deterministic **and** have the full expressive power of NBAs.
* **Safra / Piterman Construction:** Algorithm that converts an $N$-state NBA into an equivalent DPA by maintaining ordered subset trees (*Safra trees*) so no accepting branch is lost, at a cost of up to $2^{O(N \log N)}$ states [40, 57].

### 2. Parity Games and Complexity
* **Parity Game Arena:** Tuple $G = (V_0, V_1, E, c)$, where $V_0$ are Environment vertices, $V_1$ are System vertices, $E$ are transitions, and $c : V \to \{0, \dots, d\}$ assigns an integer color to each vertex [57].
* **Positional (*Memoryless*) Strategy:** A strategy $\sigma : V_1 \to V$ that chooses a move by looking **only** at the current arena vertex, with no extra memory. The Positional Determinacy Theorem guarantees that in every parity game, one of the two players has a purely positional winning strategy [57].
* **2EXPTIME-Completeness:** Theorem by Pnueli & Rosner (1989) proving that deciding the realizability of an arbitrary LTL formula requires, in the worst case, time proportional to a tower of two exponentials in the formula size: $2^{2^{O(|\varphi|)}}$ [40, 57].

---

## 1. Why an NBA Works in *Model Checking*, Yet Fails in Synthesis

This is the single most important question in all of Stage 15. The intuitive answer boils down to one sentence: **in *model checking*, the verifier can "guess the future" over an already existing trace; in synthesis, the controller must play in the present without knowing what the Environment will do tomorrow.**

### The Role of Nondeterminism in *Model Checking*
In LTL *Model Checking* (Stage 7), we already have a closed system $TS$ and want to check whether any trace violates $\varphi$, searching for an accepting path in $TS \otimes \mathcal{A}_{\neg\varphi}$ [8, 38]. The NBA $\mathcal{A}_{\neg\varphi}$ can make a "lucky guess" along a nondeterministic branch because the graph search explores **all** possible paths *a posteriori*: if at least one lucky branch ends up matching the future and visiting $F$ infinitely often, the bug is found!

### The Fatal Dilemma in Reactive Games
Now imagine trying to use an NBA directly as the game board of a synthesis game between Environment ($\mathcal{X} = \{p\}$) and System ($\mathcal{Y} = \{g\}$) for the stabilization formula:

$$\varphi_{\text{stab}} \equiv \Diamond \Box p \quad \text{("From some point in the future onward, } p \text{ stays true forever.")}$$

A tiny 2-state NBA (initial $q_0$ and accepting $q_1 \in F$) easily recognizes $\Diamond \Box p$:
* At $q_0$, on any input, it can stay in $q_0$ **or** make a "nondeterministic guess" and jump to $q_1$ (betting that *from now on* $p$ will never be false again).
* At $q_1 \in F$, if $p = 1$, it stays in $q_1$; if $p = 0$, it dies (gets stuck).

Try placing that NBA inside a real-time game!
* At time $t=0$, the Environment sends $p = 1$. If the System has to decide inside the NBA whether to jump from $q_0$ to $q_1$ or remain in $q_0$:
  * If it **jumps to $q_1$** betting that $p$ has stabilized, the Environment maliciously sends $p = 0$ at step $t=1$, and the automaton gets stuck—the System loses even if the Environment would have stabilized $p=1$ from $t=2$ onward!
  * If it **stays in $q_0$ forever** out of fear of guessing wrong, it never visits $q_1 \in F$—and loses as well!

**Conclusion:** A nondeterministic automaton forces the player to pick *now* which future guess to follow [40, 57]. Therefore, the synthesis game requires a **100% deterministic** automaton that tracks all possibilities simultaneously without ever asking for guesses. And as we saw with $\Diamond\Box p$, a simple deterministic DBA cannot express "from some point onward, always $p$" (because a DBA cannot endlessly restart a finite guess without falsely accepting inputs where $p=0$ keeps recurring infinitely often)!

> [!IMPORTANT]
> **Why do DPAs solve $\Diamond \Box p$ deterministically?**
> In a 2-state (or single-state transition-colored) **DPA** for $\Diamond\Box p$ (using the **max-even** or **min-even** convention; here we show **max-even**, where the winner needs the **largest** color seen infinitely often to be **even**):
> * Single deterministic state $q$: whenever it reads $p = 1$, it traverses a transition/state of color **2 (even)**; whenever it reads $p = 0$, it traverses a transition/state of color **3 (odd)**!
> * **How to read this in plain English:** If $p = 0$ occurs *infinitely often*, color **3 (odd)** appears infinitely often and outranks color 2 $\implies$ the largest infinite color is odd (reject!). If $p = 0$ occurs only a *finite* number of times and then $p = 1$ stabilizes forever, color 3 stops appearing and the largest infinite color becomes **2 (even)** $\implies$ accept! All of this happens 100% deterministically!

### Step-by-Step Comparison on a Concrete Trace

The table below shows the difference between the **NBA** (which tries to guess) and the **DPA** (deterministic via colors) on the trace $p = 1, 0, 1, 1, 1, \dots$ (which satisfies $\Diamond \Box p$ since it stabilizes at $1$ from $t=2$ onward):

| Step $t$ | Input $p_t$ | NBA (If jumping early to $q_1$) | NBA (If waiting in $q_0$) | DPA (Deterministic, max-even colors) |
| :--- | :--- | :--- | :--- | :--- |
| **$t = 0$** | $p_0 = 1$ | Jumps to $q_1 \in F$ (premature guess!) | Stays in $q_0$ (waiting) | Emits color **2 (even)**, no guessing |
| **$t = 1$** | $p_1 = 0$ | **DIES!** ($q_1$ gets stuck on $p=0$) | Stays in $q_0$ | Emits color **3 (odd)**, stays alive |
| **$t = 2$** | $p_2 = 1$ | Already dead | Jumps to $q_1 \in F$ (now right) | Emits color **2 (even)** |
| **$t \ge 3$** | $p_t = 1$ | Dead | Stays in $q_1 \in F$ forever | Emits color **2 (even)** forever! |
| **Verdict** | $\Diamond\Box p$ holds | **False negative** in the real-time game! | Needed to know at $t=1$ that $t=2$ would stabilize | Largest infinite color = **2 (even) $\implies$ ACCEPTS!** |

---

## 2. From LTL Formula to Parity Game: The Doubly Exponential Blowup

The classic end-to-end translation from an LTL formula $\varphi$ of size $|\varphi|$ to a controller passes through two chained exponential steps [40, 57]:

1. **1st Exponential ($\text{LTL} \to \text{NBA}$):** Standard translation from temporal logic to a Nondeterministic Büchi Automaton with up to $N = 2^{O(|\varphi|)}$ states.
2. **2nd Exponential ($\text{NBA} \to \text{DPA}$):** Safra (1988) or Piterman (2006) determinization, which expands the $N$ NBA states into a DPA with up to $N^{O(N)} = 2^{O(N \log N)}$ states and $O(N)$ colors [40, 57]. Substituting $N = 2^{O(|\varphi|)}$:

$$|\mathcal{D}_\varphi| \approx 2^{O\bigl(2^{|\varphi|} \cdot |\varphi|\bigr)} = 2^{2^{O(|\varphi|)}}$$

**How to read this in plain English:** *"If the formula grows by $1$ operator, the NBA can double in size ($2^n$); when determinizing that already huge NBA, the resulting DPA can be exponential in the size of the NBA—that is, a tower of two exponentials ($2^{2^n}$)."*
**Concrete example:** A small formula with $|\varphi| = 10$ operators can produce an NBA with $\sim 10^3$ states and, in the theoretical worst case of Safra's construction, a DPA with over $2^{1000}$ states—completely impossible to fit in the memory of any computer in the universe!

### Why Does Safra's (or Piterman's) Construction Cost $2^{O(N \log N)}$?

To grasp the intuition without getting bogged down in heavy proofs: when determinizing a classic NFA (over *finite* words), it suffices to track the **subset of active states** ($2^N$ states in the DFA). In an NBA (over *infinite* words), however, tracking only the subset of active states is not enough—because we do not know whether the accepting set $F$ was visited along *one single continuous run* or whether branches keep dying and spawning without ever completing a cycle through $F$!
* Safra's brilliant insight (1988) was to maintain, instead of a flat subset, an **ordered tree of subsets** (*Safra tree*) with at most $N$ nodes [40, 57].
* Whenever some branches visit $F$, the tree spawns a **new child node** to monitor those branches separately; when all branches inside a node hit $F$ simultaneously, the node flashes **green** (even color!) and its children are absorbed; when a branch dies, it is removed (odd color!).
* Since up to $N$ nodes can be ordered and grouped into trees in roughly $N! \approx 2^{O(N \log N)}$ distinct ways, the final DPA reaches up to $2^{O(N \log N)}$ states—and since $N = 2^{O(|\varphi|)}$, we land squarely on $2^{2^{O(|\varphi|)}}$ [40, 57].

```mermaid
flowchart LR
    LTL["LTL Formula phi (size |phi|)"] -->|"1st Exponential: 2^O(|phi|)"| NBA["Nondeterministic Buchi Automaton (NBA)"]
    NBA -->|"2nd Exponential: Safra / Piterman"| DPA["Deterministic Parity Automaton (DPA, 2^2^O(|phi|))"]
    DPA -->|"Split each transition into X (V_0) and Y (V_1)"| PG["Parity Game Arena (V_0, V_1, E, c)"]
    PG -->|"Zielonka / Tangle / Strategy Iteration"| Win{"Does System win from initial state?"}
    Win -->|"Yes (Positional Strategy)"| Mealy["Mealy Transducer (Extraction + Minimization)"]
    Win -->|"No"| Unreal["Unrealizable Specification (Environment Counterstrategy)"]
```

---

## 3. Step-by-Step Worked Example: Solving a Parity Game (Zielonka's Algorithm)

Let's solve a complete **Parity Game** by hand under the **max-even** convention (*Player 1 / System wins if the largest color visited infinitely often is even; Player 0 / Environment wins if it is odd*) [57].

*(Note on conventions: some textbooks use **min-even** or **max-even**; here we adopt **max-even** because it is the classic convention used in Zielonka's algorithm and easy to read visually—just look for the largest number visited infinitely often! When checking another tool, always verify in its manual whether it uses `min` or `max` and whether `0` favors the System or the Environment.)*

Before starting the calculation, recall how the **Attractor ($\text{Attr}_i(U)$)** of a player $i \in \{0, 1\}$ toward a target set $U$ is defined formally:
* **Base:** every vertex in $U$ is already in $\text{Attr}_i(U)$.
* **Inductive step:** a vertex $v$ enters $\text{Attr}_i(U)$ if:
  * $v \in V_i$ (it is player $i$'s turn) and **at least one** outgoing edge from $v$ enters the already captured set; **or**
  * $v \in V_{1-i}$ (it is the opponent's turn) and **all** outgoing edges from $v$ (with at least one existing) enter the already captured set.

Consider the arena $G = (V_0, V_1, E, c)$ with 5 vertices and colors $\{0, 1, 2\}$:
* **Environment vertices ($V_0$):** $A$ (color `1`), $C$ (color `0`).
* **System vertices ($V_1$):** $B$ (color `2`), $D$ (color `1`), $E_{\text{loop}}$ (color `1`).
* **Edges ($E$):**
  * From $A \in V_0$: the Environment chooses to go to $B$ **or** to $D$.
  * From $B \in V_1$: the System can only return to $A$.
  * From $D \in V_1$: the System chooses to go to $C$ **or** to $E_{\text{loop}}$.
  * From $C \in V_0$: the Environment can only go to $A$.
  * From $E_{\text{loop}} \in V_1$: infinite self-loop back to $E_{\text{loop}}$.

```mermaid
flowchart LR
    A["A (Environment V0, color 1)"] -->|"Env choice"| B["B (System V1, color 2)"]
    B --> A
    A -->|"Env choice"| D["D (System V1, color 1)"]
    D -->|"Sys choice"| C["C (Environment V0, color 0)"]
    C --> A
    D -->|"Sys choice"| E["E_loop (System V1, color 1)"]
    E --> E
```

**How to read the winning condition in plain English:**
* Cycle $A \to B \to A$: colors seen infinitely often are $\{1, 2\}$. The largest is **2 (even)** $\implies$ **System wins!**
* Cycle $A \to D \to C \to A$: colors seen infinitely often are $\{1, 1, 0\}$. The largest is **1 (odd)** $\implies$ **Environment wins!**
* Self-loop on $E_{\text{loop}}$: the only infinite color is **1 (odd)** $\implies$ **Environment wins!**

Let's apply **Zielonka's Recursive Algorithm** step by step to find the System's winning region ($W_1$) and the Environment's winning region ($W_0$):

1. **Step 1 — Isolate the highest priority in the arena ($d = 2$, even $\implies$ favors System / Player 1):**
   * Set of highest-color vertices: $U_2 = \{v \in V \mid c(v) = 2\} = \{B\}$.
   * Compute the **System Attractor** $\text{Attr}_1(\{B\})$—from which vertices can the System force reaching $B$?
     * $B \in \text{Attr}_1(\{B\})$.
     * $A \in V_0$ belongs to the Environment and has an edge to $D \notin \{B\}$, so the Environment escapes to $D$. No other vertex enters!
     * Thus, $\text{Attr}_1(\{B\}) = \{B\}$.

2. **Step 2 — Remove $\text{Attr}_1(\{B\})$ and solve the remaining subgame $G' = G \setminus \{B\}$:**
   * Now $G'$ has vertices $\{A, C, D, E_{\text{loop}}\}$, with colors $\{0, 1\}$.
   * Note that in $G'$, vertex $A \in V_0$ has only one remaining outgoing edge: $D$!
   * Highest color in $G'$ is $d' = 1$ (odd $\implies$ favors **Environment / Player 0**).
   * Set of color-$1$ vertices: $U_1 = \{A, D, E_{\text{loop}}\}$.
   * Compute $\text{Attr}_0(U_1)$: the only vertex outside $U_1$ is $C \in V_0$, whose sole outgoing edge goes to $A \in U_1$. Therefore, **all** vertices in $G'$ belong to $\text{Attr}_0(U_1) = \{A, C, D, E_{\text{loop}}\}$!
   * The subgame $G' \setminus \text{Attr}_0(U_1)$ is empty; hence, in $G'$, the **Environment wins from every vertex** ($W'_0 = \{A, C, D, E_{\text{loop}}\}$, $W'_1 = \emptyset$).

3. **Step 3 — Combine the subgame result with color $d=2$:**
   * Since $W'_0 \neq \emptyset$, we check whether the Environment can force entry into its winning region $W'_0$ inside the full arena $G$ (computing $\text{Attr}_0(W'_0)$ in $G$):
     * $W'_0 = \{A, C, D, E_{\text{loop}}\}$ already contains $A$.
     * The only remaining vertex is $B \in V_1$, whose sole outgoing edge goes to $A \in W'_0$!
     * Therefore $\text{Attr}_0(W'_0) = \{A, B, C, D, E_{\text{loop}}\} = V$!

**Final Outcome of the Game:** $W_0 = \{A, B, C, D, E_{\text{loop}}\}$ and $W_1 = \emptyset$! Even starting from $B$ (even color 2!), the System visits $A$, where the Environment chooses $D$ and traps the play forever in colors $\{0, 1\}$, where the largest infinite color is $1$ (odd). The Environment has a positional winning strategy across the entire arena!

### What If We Flipped Ownership of Vertex $A$ (Now $A \in V_1$)?

To see the **System win** via the exact same Zielonka algorithm, imagine the **System controls $A$** ($A \in V_1$) instead of the Environment:
1. In Step 1 ($d = 2$, even $\implies$ System): $U_2 = \{B\}$. Now $A \in V_1$ has an edge to $B \in U_2$! Since $A$ belongs to the System, it chooses to go to $B$, so $A \in \text{Attr}_1(\{B\})$.
2. Next, $C \in V_0$ only exits to $A \in \text{Attr}_1(\{B\})$, so $C$ enters $\text{Attr}_1(\{B\})$.
3. And $D \in V_1$ has an edge to $C \in \text{Attr}_1(\{B\})$, so $D$ enters as well!
4. Only $E_{\text{loop}}$ stays outside ($\text{Attr}_1(\{B\}) = \{A, B, C, D\}$). The remaining subgame is just $\{E_{\text{loop}}\}$ (color `1`, odd $\implies$ Environment wins at $E_{\text{loop}}$).
5. **Result:** $W_1 = \{A, B, C, D\}$ (with positional strategy $\sigma(A) = B$, $\sigma(D) = C$) and $W_0 = \{E_{\text{loop}}\}$!

| Vertex | Owner (Original vs. Flipped) | Color $c(v)$ | Winning Region (Original) | Winning Region ($A \in V_1$) | Positional Strategy (when $A \in V_1$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $A$ | $V_0$ vs. $V_1$ | `1` (odd) | $W_0$ (Environment picks $D$) | **$W_1$** | $\sigma(A) = B$ |
| $B$ | $V_1$ | `2` (even) | $W_0$ | **$W_1$** | Only edge $\to A$ |
| $C$ | $V_0$ | `0` (even) | $W_0$ | **$W_1$** | Only edge $\to A$ |
| $D$ | $V_1$ | `1` (odd) | $W_0$ | **$W_1$** | $\sigma(D) = C$ |
| $E_{\text{loop}}$ | $V_1$ | `1` (odd) | $W_0$ | $W_0$ (trap) | Perpetual self-loop |

---

## 4. The Two Practical Ways Past the 2EXPTIME Barrier

Because building a monolithic $2^{2^{O(|\varphi|)}}$-state DPA is infeasible for large specifications, reactive synthesis engineering split into **two complementary practical paths**, which we master in Modules 03 and 04:

| Practical Path | Algorithmic Strategy | Complexity / Scalability | Tool |
| :--- | :--- | :--- | :--- |
| **1. Structured Restriction (Module 03)** | Restricts the logic to the **GR(1)** fragment ($\varphi^E \rightarrow \varphi^S$), eliminating Safra determinization altogether [40, 55] | **Polynomial in the state space** ($O(mn|S|^2)$ symbolic steps via $\mu$-calculus and BDDs) [40, 55] | **Spectra** [56] |
| **2. Decomposition + *On-the-Fly* Search (Module 04)** | Keeps full **General LTL**, but decomposes subformulas and builds the parity game on demand in parallel [57, 58] | 2EXPTIME in theoretical worst case, yet solves industrial specs in seconds in practice [57] | **Strix** + **Owl** [57, 58] |

---

### Guided Exercise (Week 30) — Step-by-Step Solution

1. Consider a parity game (**max-even** convention) with 4 vertices: $V_0 = \{P, R\}$ with $c(P)=0, c(R)=2$, and $V_1 = \{Q, S\}$ with $c(Q)=1, c(S)=3$. Edges: $P \to \{Q, R\}$, $R \to \{P\}$, $Q \to \{P, S\}$, $S \to \{S\}$.
2. Apply Zielonka's steps manually:
   * **Step 1:** Isolate the highest color ($d = 3$, odd $\implies$ Environment) in $U_3 = \{S\}$;
   * **Step 2:** Compute $\text{Attr}_0(\{S\}) = \{S\}$ (note that $Q \in V_1$ has an edge to $P$, so the System escapes $S$ by going to $P$!);
   * **Step 3:** Solve the remaining subgame $\{P, Q, R\}$ (highest color $d' = 2$ at $R$, even $\implies$ System): $\text{Attr}_1(\{R\}) = \{R\}$ (because $P \in V_0$ belongs to the Environment and prefers going to $Q$!).
   * **Step 4:** In subgame $\{P, Q\}$ (highest color $d'' = 1$ at $Q$, odd $\implies$ Environment), the cycle $P \to Q \to P$ has largest color $1$ (odd!), so $W''_0 = \{P, Q\}$.
   * **Step 5:** Returning to $\{P, Q, R\}$, $\text{Attr}_0(\{P, Q\}) = \{P, Q, R\}$ (since $R$'s sole outgoing edge goes to $P$!). Thus the entire graph belongs to **$W_0 = \{P, Q, R, S\}$**!

---

## References

* **[8]** *GR(1) synthesis for LTL specification patterns* — [SciSpace](https://scispace.com/pdf/gr-1-synthesis-for-ltl-specification-patterns-1r7liy8k96.pdf)
* **[38]** *Principles of Model Checking* (Baier & Katoen) — [PDF](https://is.ifmo.ru/books/_principles_of_model_checking.pdf)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[55]** *GR(1) Reactive Synthesis* — [Emergent Mind](https://www.emergentmind.com/topics/generalized-reactivity-of-rank-1-gr-1)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)
* **[57]** *Practical Synthesis of Reactive Systems from LTL Specifications via Parity Games* — [arXiv:1903.12576](https://arxiv.org/abs/1903.12576)
* **[58]** *Strix | Tool for reactive LTL synthesis* — [strix.model.in.tum.de](https://strix.model.in.tum.de/)

---

## Navigation

* **Up:** [Stage 15: Reactive Synthesis](./README.md)
* **Previous:** [01 — Infinite Two-Player Games and Realizability](./01-reactive-games-and-realizability.md)
* **Next:** [03 — GR(1) Fragment, $\mu$-Calculus, and Spectra Specifications](./03-gr1-synthesis-and-spectra.md)
