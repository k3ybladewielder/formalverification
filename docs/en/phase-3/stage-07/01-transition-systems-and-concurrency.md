# 01 — Transition Systems & Concurrency Models

[Stage 07 Index](./README.md) | [Next: 02 — Safety, Liveness & Fairness Properties](./02-safety-liveness-and-fairness.md)

---

Imagine two simple programs (two *threads*) running on the same server and incrementing a shared counter `x`, initially `0`: both execute a single line of C or Python, `x = x + 1;`. Intuitively, after both finish, we would expect `x` to equal `2`. Yet under real concurrency on a multicore CPU, if you run this code 1,000 times in unit tests, you will almost always see `x == 2`—until one day in production, under load, you observe **`x == 1`**! This classic bug is called a **lost update**.

Why do traditional tests fail to catch it? Because `x = x + 1` **is not a single step**: the processor splits it into three separate instructions (`read x`, `add 1`, `write x`), and the operating system can switch (*interleave*) the two threads at any boundary between instructions. To reason mathematically about **all** possible interleavings—without relying on the luck of a random test run—we must translate concurrent programs and protocols into a precise mathematical object: the **Transition System ($TS$)** [1, 14, 38].

---

## Concepts and Terminology

### 1. The Building Blocks of a Transition System
* **State ($s \in S$):** A complete "snapshot" of the system at a given instant. In a concurrent program, the state contains the value of all global and local variables **plus** the current line (*program counter*, `pc`) at which each process is located [38].
* **Action ($\alpha \in Act$):** A name/label identifying an atomic step of computation (for example, `load_0`, `store_1`, `send_msg`, or an internal silent action $\tau$, pronounced "tau"). Actions let us tell *which* process or component took the step and model synchronizations [38].
* **Transition Relation ($\to \subseteq S \times Act \times S$):** The set of arrows $s \xrightarrow{\alpha} s'$ describing from which state $s$ the system can move to the next state $s'$ by executing action $\alpha$ [38]. If there is no arrow out of $s$ labeled $\alpha$, that action is disabled in $s$.
* **Initial States ($I \subseteq S$):** The states in which the system may start its execution. Often there is only one initial state ($|I| = 1$), though when a system starts with unknown parameters, $|I|$ can be larger [38].
* **Atomic Propositions ($AP$):** A finite set of Boolean questions (true/false) that we care to observe about states. For example, $AP = \{\text{crit}_0, \text{crit}_1, \text{x\_eq\_1}\}$ [38].
* **Labeling Function ($L : S \to 2^{AP}$):** A table mapping each state $s$ to the exact subset of atomic propositions that hold in that state. The symbol $2^{AP}$ reads "the set of all subsets of $AP$" (power set). Temporal properties observe **only** the labels $L(s)$ [38].
* **Nondeterminism:** Occurs when, from a single state $s$, there are **two or more possible transitions** (for example, Process 0 may take a step *or* Process 1 may take a step; or a network packet may be delivered *or* dropped). In formal verification, nondeterminism does **not** mean probabilistic randomness—it means *"any of these paths may occur, and the checker must verify all of them"* [38].

### 2. Executions, Paths, and Traces
* **Successors and Predecessors ($\text{Post}(s)$ and $\text{Pre}(s)$):** $\text{Post}(s)$ is the set of all states reachable in a single step from $s$; $\text{Pre}(s)$ is the set of states that can reach $s$ in one step [38].
* **Terminal State (*Deadlock* / *Sink*):** A state $s$ with no outgoing transitions ($\text{Post}(s) = \emptyset$). In a sequential program that finishes with `return 0`, stopping is normal; in a server or protocol meant to run continuously, falling into an unexpected terminal state is a severe **deadlock** bug [38].
* **Path ($\pi$):** A maximal sequence of states $s_0 s_1 s_2 \dots$ starting from an initial state $s_0 \in I$, connected by valid transitions ($s_{i+1} \in \text{Post}(s_i)$), that either continues forever or stops at a terminal state [38].
* **Trace ($\text{trace}(\pi)$):** The sequence of propositions observed along a path $\pi = s_0 s_1 s_2 \dots$, namely $\text{trace}(\pi) = L(s_0) L(s_1) L(s_2) \dots$ [38]. If $\pi$ is infinite, $\text{trace}(\pi)$ belongs to $(2^{AP})^\omega$—the set of infinite sequences ($\omega$-words) of subsets of $AP$ [38].

### 3. Concurrency and Communication
* **Interleaving ($TS_1 \parallel TS_2$):** The standard mathematical model for asynchronous concurrency on one or more CPUs: at each discrete step, **only one** process executes an atomic instruction, while the scheduling order among processes is completely arbitrary [38]. (Even when two cores execute physically in the same clock cycle, unsynchronized instructions produce the same observable effect as some interleaved order of atomic steps.)
* **Shared Variables:** Common memory read and written by multiple processes (such as `x`, `turn`, or `lock`).
* **Action Synchronization (*Handshaking* / *Rendezvous*):** Synchronous communication in which two processes execute a joint action $\alpha \in H$ **in the exact same step** (for example, one sends and the other receives simultaneously, with no intermediate buffer) [38].
* **State-Space Explosion:** The central obstacle of model checking: when composing $n$ processes, the number of combined states grows multiplicatively (exponentially in $n$) [1, 38].

---

## 1. Formal Definition of a Transition System

Following Baier & Katoen [38], a **Transition System** is defined by six components:

$$TS = (S, Act, \to, I, AP, L)$$

**Plain-English reading:** *"A transition system $TS$ consists of a set of states $S$, a set of actions $Act$, a transition relation $\to$ linking states via actions, a subset of initial states $I$, a set of observable atomic propositions $AP$, and a labeling function $L$ stating which propositions hold in each state."*

Formally [38]:
1. $S$ is a set of states ($TS$ is called **finite** when $S$, $Act$, and $AP$ are finite).
2. $Act$ is a set of actions.
3. $\to \subseteq S \times Act \times S$ is the transition relation (we write $s \xrightarrow{\alpha} s'$ for $(s, \alpha, s') \in \to$).
4. $I \subseteq S$ is the set of initial states.
5. $AP$ is a set of atomic propositions.
6. $L : S \to 2^{AP}$ is the labeling function.

### 1.1 Why Path $\neq$ Trace (and Why We Complete Terminal States)

Consider two different states $s_1$ and $s_2$ that have the exact same label $L(s_1) = L(s_2) = \{\text{wait}_0\}$. Even though they are distinct states in memory (e.g., with different internal counters), an external observer who only sees $AP$ observes the **same trace**! Moreover, so that temporal logic formulas (LTL and CTL) never have to deal with paths that "end mid-way," legitimate terminal states are commonly eliminated by adding an artificial silent self-loop (*stuttering*) $s_{\text{done}} \xrightarrow{\tau} s_{\text{done}}$ [38]. Thus, every maximal path is infinite:

$$\text{Traces}(TS) = \{ L(s_0) L(s_1) L(s_2) \dots \mid s_0 \in I \text{ and } \forall i \ge 0.\; s_i \to s_{i+1} \} \subseteq (2^{AP})^\omega$$

**Plain-English reading:** *"The set of traces of $TS$ consists of all infinite sequences of labels $L(s_0) L(s_1) \dots$ generated by paths that start in an initial state and follow valid transitions forever."*

---

## 2. Step-by-Step Worked Example: Building the $TS$ of a *Lost Update*

Let us build **from scratch**, state by state, the Transition System for the problem that opened this module: two processes $P_0$ and $P_1$ incrementing `x` (initially `0`) without a lock (*mutex*).

At the atomic-instruction level, each process $P_i$ ($i \in \{0, 1\}$) has a private local register $r_i$ and executes three steps, moving through program counters `l0`, `l1`, `l2`, `done`:
* `l0 -> l1`: action `load_i`, sets $r_i := x$ (reads shared memory into the register).
* `l1 -> l2`: action `add_i`, sets $r_i := r_i + 1$ (adds in the private register).
* `l2 -> done`: action `store_i`, sets $x := r_i$ (writes the result back to memory).
* `done -> done`: silent action $\tau$ (remains terminated).

### Step 1: Define the shape of a state
A state must capture everything that affects future execution: `s = (pc0, pc1, x, r0, r1)`.
* Initially, `x = 0`, `r0 = 0`, `r1 = 0`, and both processes are at `l0`.
* Therefore, $I = \{ s_0 \}$, where $s_0 = (\text{l0}, \text{l0}, x=0, r_0=0, r_1=0)$.

### Step 2: Define $AP$ and $L$
We want to verify whether, once both finish, `x == 2`. So we choose:
$$AP = \{ \text{both\_done}, \text{x\_is\_2} \}$$
For instance:
* In $s_0 = (\text{l0}, \text{l0}, 0, 0, 0)$: neither has finished and $x=0$, so $L(s_0) = \emptyset$.
* In a good final state $(\text{done}, \text{done}, 2, 1, 2)$: both finished and $x=2$, so $L(s) = \{\text{both\_done}, \text{x\_is\_2}\}$.
* In an erroneous final state $(\text{done}, \text{done}, 1, 1, 1)$: both finished and $x=1$, so $L(s) = \{\text{both\_done}\}$.

### Step 3: Explore transitions under interleaving
From $s_0 = (\text{l0}, \text{l0}, 0, 0, 0)$, two steps are enabled: `load_0` (from $P_0$) or `load_1` (from $P_1$). Let us trace two different paths in the same structure:

1. **Sequential Execution (no issue—seems to work in tests!):**
   * $s_0 = (\text{l0}, \text{l0}, 0, 0, 0) \xrightarrow{\text{load\_0}} (\text{l1}, \text{l0}, 0, 1\text{? no, } r_0=0, 0)$
   * $\xrightarrow{\text{add\_0}} (\text{l2}, \text{l0}, 0, 1, 0) \xrightarrow{\text{store\_0}} (\text{done}, \text{l0}, x=1, 1, 0)$
   * $\xrightarrow{\text{load\_1}} (\text{done}, \text{l1}, 1, 1, r_1=1) \xrightarrow{\text{add\_1}} (\text{done}, \text{l2}, 1, 1, 2) \xrightarrow{\text{store\_1}} s_{\text{ok}} = (\text{done}, \text{done}, x=2, 1, 2)$.
   * Final label: $L(s_{\text{ok}}) = \{\text{both\_done}, \text{x\_is\_2}\}$. Everything looks fine here!

2. **Adversarial Interleaved Execution (*Lost Update*!):**
   * $s_0 = (\text{l0}, \text{l0}, 0, 0, 0) \xrightarrow{\text{load\_0}} s_1 = (\text{l1}, \text{l0}, 0, 0, 0)$ ($P_0$ read $x=0$).
   * **The scheduler switches to $P_1$!** $s_1 \xrightarrow{\text{load\_1}} s_2 = (\text{l1}, \text{l1}, 0, 0, 0)$ ($P_1$ also read $x=0$!).
   * $s_2 \xrightarrow{\text{add\_0}} s_3 = (\text{l2}, \text{l1}, 0, 1, 0)$ ($P_0$ computes $r_0=1$).
   * $s_3 \xrightarrow{\text{add\_1}} s_4 = (\text{l2}, \text{l2}, 0, 1, 1)$ ($P_1$ computes $r_1=1$).
   * $s_4 \xrightarrow{\text{store\_0}} s_5 = (\text{done}, \text{l2}, x=1, 1, 1)$ ($P_0$ writes `1`).
   * $s_5 \xrightarrow{\text{store\_1}} s_{\text{bug}} = (\text{done}, \text{done}, x=1, 1, 1)$ ($P_1$ overwrites `x` with `1`!).
   * Final label: $L(s_{\text{bug}}) = \{\text{both\_done}\}$ — **`x_is_2` is FALSE!**

How many total orderings exist? With 3 steps in $P_0$ and 3 steps in $P_1$, there are $\binom{6}{3} = \frac{6!}{3!3!} = 20$ possible complete interleavings. The model checker builds the complete graph and immediately finds the 6-step path to $s_{\text{bug}}$.

---

## 3. Formal Rules of Parallel Composition ($TS_1 \parallel TS_2$)

When two transition systems $TS_1$ and $TS_2$ synchronize over a set of shared actions $H \subseteq Act_1 \cap Act_2$ (for instance, $H = \{\text{send\_msg}\}$ where one sends and the other receives at the same instant), the product $TS_1 \parallel_H TS_2$ obeys three operational rules (known as SOS rules — *Structural Operational Semantics*) [38]:

1. **Independent step of $TS_1$** (when $\alpha \notin H$):
   $$\frac{s_1 \xrightarrow{\alpha}_1 s_1'}{\langle s_1, s_2 \rangle \xrightarrow{\alpha} \langle s_1', s_2 \rangle}$$
   *(Read: if $TS_1$ can move from $s_1$ to $s_1'$ without synchronizing, the composed system advances only component $s_1$, keeping $s_2$ idle.)*
2. **Independent step of $TS_2$** (when $\alpha \notin H$):
   $$\frac{s_2 \xrightarrow{\alpha}_2 s_2'}{\langle s_1, s_2 \rangle \xrightarrow{\alpha} \langle s_1, s_2' \rangle}$$
3. **Synchronization (*Handshaking*)** (when $\alpha \in H$):
   $$\frac{s_1 \xrightarrow{\alpha}_1 s_1' \quad \land \quad s_2 \xrightarrow{\alpha}_2 s_2'}{\langle s_1, s_2 \rangle \xrightarrow{\alpha} \langle s_1', s_2' \rangle}$$
   *(Read: if $\alpha$ is a synchronization action, both processes must be simultaneously ready to execute $\alpha$ together; otherwise, whichever arrives first blocks waiting for the other.)*

When processes communicate via **shared variables** rather than synchronous channels ($H = \emptyset$), each process is described by a **Program Graph ($PG$)** with Boolean guards (such as `y > 0`) and variable effects (`y := y - 1`). A composite state has the form $\langle \ell_1, \ell_2, \eta \rangle$, where $\eta$ is the current variable evaluation [38].

```mermaid
flowchart TD
    subgraph P1 ["Process 1 (Binary Semaphore)"]
        N1["noncrit1"] -->|"req1: y > 0 / y := y - 1"| C1["crit1"]
        C1 -->|"rel1 / y := y + 1"| N1
    end
    subgraph P2 ["Process 2 (Binary Semaphore)"]
        N2["noncrit2"] -->|"req2: y > 0 / y := y - 1"| C2["crit2"]
        C2 -->|"rel2 / y := y + 1"| N2
    end
    subgraph TS ["Reachable TS (State = (l1, l2, y))"]
        S0["(noncrit1, noncrit2, y=1)"]
        S1["(crit1, noncrit2, y=0)"]
        S2["(noncrit1, crit2, y=0)"]
        S0 -->|"req1"| S1
        S0 -->|"req2"| S2
        S1 -->|"rel1"| S0
        S2 -->|"rel2"| S0
    end
```

Notice in the diagram above: the theoretical Cartesian product has $2 \times 2 \times 2 = 8$ possible combinations for `(l1, l2, y)` (including `(crit1, crit2, y=0)`), yet **only 3 states are reachable** from `(noncrit1, noncrit2, y=1)`! Let us write out the complete formal 6-tuple $TS_{\text{sem}} = (S, Act, \to, I, AP, L)$ of this binary semaphore step by step [38]:

* **$S$:** $\{ s_0 = (\text{noncrit}_1, \text{noncrit}_2, 1),\; s_1 = (\text{crit}_1, \text{noncrit}_2, 0),\; s_2 = (\text{noncrit}_1, \text{crit}_2, 0) \}$ (or all 8 vectors, with 5 unreachable).
* **$Act$:** $\{ \text{req}_1, \text{rel}_1, \text{req}_2, \text{rel}_2 \}$.
* **$\to$:** $\{ (s_0, \text{req}_1, s_1),\; (s_1, \text{rel}_1, s_0),\; (s_0, \text{req}_2, s_2),\; (s_2, \text{rel}_2, s_0) \}$.
* **$I$:** $\{ s_0 \}$ (the semaphore starts free, $y = 1$).
* **$AP$:** $\{ \text{crit}_1, \text{crit}_2 \}$.
* **$L$:** $L(s_0) = \emptyset$, $L(s_1) = \{\text{crit}_1\}$, $L(s_2) = \{\text{crit}_2\}$.

Because $\{ \text{crit}_1, \text{crit}_2 \} \subseteq L(s)$ does not hold in any reachable state, we have proved by exhaustive inspection that mutual exclusion holds [38]!

---

## 4. Peterson's Algorithm and the Impact of Granularity

In **Peterson's** algorithm for two processes $P_0$ and $P_1$, there is no hardware semaphore instruction; processes rely solely on normal reads and writes over three shared variables: `b[0]`, `b[1]` (Booleans initially `false` meaning "I want to enter") and `turn` ($\in \{0, 1\}$, indicating "yielding the turn") [38]. Each process $P_i$ ($j = 1 - i$) executes:

1. `noncrit_i`: normal work $\to$ `b[i] := true` (announces interest) $\to$ `turn := j` (politely yields the turn).
2. `wait_i`: waits while `b[j] == true && turn == j`.
3. `crit_i`: critical section (where $\text{crit}_i \in L(s)$).
4. Exit: `b[i] := false` $\to$ returns to `noncrit_i`.

### 4.1 Step-by-Step Trace of How Reordering Breaks Peterson's Algorithm
Suppose a developer swaps the order of the first two instructions to `turn := j` **before** `b[i] := true`, with states `(pc0, pc1, b0, b1, turn)`:

| Step | Process / Action | Resulting State `(pc0, pc1, b0, b1, turn)` | What Happened? |
| :--- | :--- | :--- | :--- |
| **0** | Initial $s_0$ | `(noncrit, noncrit, F, F, 0)` | Both outside the critical section |
| **1** | $P_0$: `turn := 1` | `(set_b0, noncrit, F, F, 1)` | $P_0$ yielded the turn, but has **not** set `b0` yet! |
| **2** | $P_1$: `turn := 0` | `(set_b0, set_b1, F, F, 0)` | $P_1$ also has not set `b1` yet |
| **3** | $P_1$: `b[1] := true` | `(set_b0, wait, F, T, 0)` | $P_1$ reaches `wait` seeing `b0 == F`! |
| **4** | $P_1$: checks guard | `(set_b0, crit, F, T, 0)` | `b0 == F`, so $P_1$ **enters `crit`!** |
| **5** | $P_0$: `b[0] := true` | `(wait, crit, T, T, 0)` | $P_0$ sets `b0` and checks the guard; but **`turn == 0`!** |
| **6** | $P_0$: checks guard | **`(crit, crit, T, T, 0)`** | `turn != 1`, so $P_0$ **also enters `crit`!** |

In just 6 atomic interleaving steps, both processes enter the critical section together—a bug impossible to spot if someone modeled `turn := j; b[i] := true` as a single artificial atomic step!

Notice how the choice of **atomic granularity** changes everything in modeling:

| Modeling Decision | Effect on State Space | Practical Consequence |
| :--- | :--- | :--- |
| **Fine Granularity:** `b[i] := true` and `turn := j` as **two separate steps** | Creates more intermediate states | Faithful to a real CPU; if someone reverses the order (`turn := j` before `b[i] := true`), $TS$ uncovers the bug where both enter `crit_0` and `crit_1` simultaneously! [38] |
| **Artificial Coarse Granularity:** merging `b[i] := true; turn := j;` into one atomic step | Fewer states, faster checking | **Hides real bugs!** Would mask the reversed-order bug if the CPU lacks a compound atomic instruction |
| **Large Variable Domains:** using `int32` instead of `0..2` | $2^{32}$ values per variable | Immediate state explosion; requires abstraction or symbolic methods (Stages 09–10) [1, 38] |
| **Scaling Processes ($N$):** going from 2 to 10 processes | Grows as $O(|S_1|^N)$ | Naive interleaving explodes; requires POR and symmetry (Stage 08) [1, 38] |

---

## 5. Critical Pitfalls

1. **Confusing $S_1 \times S_2$ with Reachable States:** Having `(crit1, crit2)` in the theoretical combination table does not mean a bug exists—it is only a violation if a path from $I$ reaches it [38].
2. **Forgetting Terminal States (*Silent Deadlocks*):** Before checking temporal properties over infinite traces, always verify that no unintended state has $\text{Post}(s) = \emptyset$. Otherwise, the artificial extension $s \xrightarrow{\tau} s$ can mask a severe deadlock [38].
3. **Overly Optimistic Atomicity:** If you model `x := x + 1` as a single indivisible transition in an unlocked shared-memory model, the checker will report "safe" while the C/Rust program loses updates in production.

---

## 6. Lab Guide (Week 13 — Part 1)

Based on the Week 13 lab guide [14, 38]:

1. **Manual Construction of $TS$:**
   * Choose **Peterson's** algorithm (with `b[i] := true` and `turn := 1 - i` as separate steps) or the **binary semaphore** from Section 3.
   * Write out the full 6-tuple $TS = (S, Act, \to, I, AP, L)$ explicitly using $AP = \{\text{wait}_0, \text{crit}_0, \text{wait}_1, \text{crit}_1\}$.
2. **Breadth-First Exploration (BFS) on Paper:**
   * Starting from $I$, list layer by layer (distance 0, 1, 2, ...) all reachable states until no new states appear, drawing the resulting graph.
   * Confirm that in no reachable state does $\{\text{crit}_0, \text{crit}_1\} \subseteq L(s)$ hold.
3. **Reordering Bug Injection:**
   * Swap the order in Peterson's algorithm to `turn := 1 - i` before `b[i] := true` and write down the exact path $s_0 \to s_1 \to \dots \to s_{\text{err}}$ where both processes occupy the critical section simultaneously [38].

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[14]** Principles of Model Checking - Wikipedia.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 2: *Modelling Concurrent Systems*).

---

## Navigation

* **Top:** [Stage 07 Index](./README.md)
* **Next:** [02 — Safety, Liveness & Fairness Properties](./02-safety-liveness-and-fairness.md)
