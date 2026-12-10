# 02 — Timed Automata, Zone Matrices (DBMs) & UPPAAL

[Stage 10 Index](./README.md) | [Previous: 01 — CEGAR Loop, Lazy Abstraction & Craig Interpolation (CPAchecker)](./01-cegar-and-craig-interpolation.md) | [Next: 03 — Hybrid Automata & Conservative Hybridization](./03-hybrid-automata-and-conservatism.md)

---

In Stage 08, we saw that Promela's `timeout` **does not measure real physical time**: it merely triggers when no other process can take a step. Yet in real embedded systems—an automotive airbag, a railway crossing gate, or a wireless network protocol—safety depends on **exact continuous-time deadlines** (*"the gate must close within at most 10.0 seconds after the train hits the sensor; if ACK does not arrive within 5.0 ms, retransmit"*).

Because physical time is continuous ($\mathbb{R}_{\ge 0}$, containing uncountably many real numbers between `1.0` and `1.1`, such as `1.0001`, `1.00001`...), a protocol with clocks has **uncountably infinitely many states**! Even so, in 1994 Rajeev Alur and David Dill proved an extraordinary theorem: **Timed Automata** keep reachability **100% decidable**—making possible the industrial verifier **UPPAAL** [9, 12].

---

## Concepts and Terminology

### 1. Timed Automata (Alur & Dill, 1994)
* **Continuous Real Clocks ($c \in C$):** Special non-negative real-valued stopwatches ($\mathbb{R}_{\ge 0}$). While the system waits in a location, **all clocks advance together at the exact same unit rate ($\dot{c} = 1$, i.e., 1 second per second)** [9, 12].
* **Location ($\ell$):** A discrete control state of the automaton (such as `Idle`, `Req`, `Wait`, `CS`). The full system state is the pair $(\ell, v)$, where $v$ gives the current real value of each clock [12].
* **Transition Guard:** A clock constraint attached to an edge, of the form $c \bowtie k$ or $c_1 - c_2 \bowtie k$ (with $k \in \mathbb{N}$ and $\bowtie \in \{<, \le, =, \ge, >\}$). **What it does:** *enables* the transition—the edge may only be taken when its guard evaluates to true [12].
* **Location Invariant:** A clock constraint placed **inside** a location (usually an upper bound like `x <= 5`). **What it does:** *forces* the system to leave that location before the clock exceeds the bound! Without invariants, the system could sit in a location for 10 million years without firing any edge [12].
* **Clock Reset ($c := 0$):** An action executed instantaneously when crossing an edge, resetting one or more stopwatches to zero to restart timing [9, 12].
* **`urgent` and `committed` (UPPAAL):** Special locations where time **cannot elapse** ($\Delta t = 0$): `urgent` forces exit at the same instant of time; `committed` goes further and requires the very next system-wide transition to leave a committed location (useful for atomic message broadcast).

### 2. Regions and Difference Bound Matrices (DBMs)
* **Clock Regions:** A finite theoretical partitioning of $\mathbb{R}_{\ge 0}^{|C|}$ that groups continuous clock valuations satisfying the same guards and having the same ordering of fractional parts—proving decidability [9, 12].
* **Convex Zones and DBM (*Difference Bound Matrix*):** Rather than splitting space into millions of tiny regions, **UPPAAL** groups entire sets of continuous instants into a **convex zone** described by pairwise clock differences ($c_i - c_j \le b_{ij}$), stored in a compact $(|C|+1) \times (|C|+1)$ square matrix called a **DBM** [9, 12].

---

## 1. How a DBM Stores Infinitely Many Real Instants in a Finite Matrix

We add a fixed dummy clock $c_0 \equiv 0$ ("zero") so we can express absolute bounds as differences:
* $x \le 4$ becomes $x - c_0 \le 4$;
* $x \ge 1$ (i.e., $-x \le -1$) becomes $c_0 - x \le -1$.

Each matrix entry $D_{ij} = (m_{ij}, \prec_{ij})$ stores the inequality $c_i - c_j \prec_{ij} m_{ij}$ (where $\prec_{ij}$ is $\le$ or $<$, and $\infty$ means unbounded) [12].

### 1.1 Concrete $3 \times 3$ DBM Example (2 Clocks $x, y$ + $c_0$)
Suppose the system has just entered a location where we know $1 \le x \le 4$, $0 \le y \le 3$, and $x - y < 2$. The DBM over $(c_0, x, y)$ is:

| $c_i \setminus c_j$ | **$c_0$ ($0$)** | **$x$** | **$y$** | Row Meaning |
| :--- | :--- | :--- | :--- | :--- |
| **$c_0$** | $(0, \le)$ | $(-1, \le)$ | $(0, \le)$ | $c_0 - x \le -1 \iff x \ge 1$; $y \ge 0$ |
| **$x$** | $(4, \le)$ | $(0, \le)$ | $(2, <)$ | $x \le 4$; $x - y < 2$ |
| **$y$** | $(3, \le)$ | $(\infty, <)$ | $(0, \le)$ | $y \le 3$ |

Look at how UPPAAL performs two fundamental operations on this matrix in microseconds:
1. **Continuous Time Passage (`up`):** When time elapses freely, both $x$ and $y$ increase by the same $\Delta t$, so **clock differences $x - y$ never change**! Simply replace column 0 (upper bounds $x \le 4, y \le 3$) with $(\infty, <)$ and then intersect with the current location's invariant!
2. **Closed Canonical Form (Floyd–Warshall in $O(|C|^3)$):** In the table above, since $y - c_0 \le 3$ and $c_0 - x \le -1$, we can tighten the implicit bound on $y - x \le \dots$ by summing: $y - x \le 3 + (-1) = 2$! The **Floyd–Warshall** all-pairs shortest-path algorithm tightens every matrix entry at once. If a negative value ever appears on the main diagonal ($D_{ii} < 0$, like $x - x < 0$), the zone is **empty** (that transition is infeasible under the current timing constraints)!

---

## 2. Complete UPPAAL Example: Fischer's Mutual Exclusion Protocol

**Fischer's Protocol** guarantees that two or more processes never enter the critical section (`CS`) together, using only a single shared integer variable `id` (initially `0`, meaning free) and one local clock `x` per process with timing constants $A$ and $B$ [12]:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Req : "id == 0 / x := 0"
    Req --> Wait : "x <= A / id := pid, x := 0"
    Wait --> Idle : "x > B && id != pid"
    Wait --> CS : "x > B && id == pid"
    CS --> Idle : "id := 0"
```

**Location (invariant) and transition rules:**
* **`Idle`:** No invariant (a process can rest as long as it wants). Seeing `id == 0`, it resets its clock (`x := 0`) and moves to `Req`.
* **`Req` (Invariant `x <= A`!):** The process commits to writing its ID `id := pid` **within at most $A$ time units**, resetting `x := 0` again upon entering `Wait`.
* **`Wait`:** The process waits **strictly longer than $B$** time units (`x > B`). If it still sees `id == pid`, it enters `CS`; if another process overwrote `id`, it falls back to `Idle`.

### 2.1 Why Does the Inequality $A < B$ Decide Everything?

1. **Safe Case ($A = 2, B = 3$, i.e., $A < B$):**
   * Suppose $P_1$ reads `id == 0` at $t = 0$ and enters `Req`. Right before it writes, $P_2$ also reads `id == 0` at $t = 0.5$ and enters `Req`.
   * $P_1$ writes `id := 1` at some time $t_1 \le 2$ and enters `Wait` (resetting $x_1$). To enter `CS`, $P_1$ must wait until strictly after $t_1 + 3$ before testing `x_1 > 3`.
   * Since $P_2$ entered `Req` before $P_1$ wrote `id := 1`, $P_2$ started in `Req` prior to $t_1$, and by invariant `x_2 <= 2`, $P_2$ **must** write `id := 2` no later than $t_1 + 2 < t_1 + 3$—that is, **before** $P_1$ can exit `Wait`! When `x_1 > 3` finally holds, $P_1$ sees `id == 2 != 1` and retreats to `Idle`, preventing collision!
2. **Buggy Timeout Case ($A = 3, B = 2$, i.e., $A \ge B$):**
   * $t = 0.0$: $P_1$ reads `id == 0` $\to$ `Req` ($x_1 = 0$).
   * $t = 0.1$: $P_2$ reads `id == 0` $\to$ `Req` ($x_2 = 0$).
   * $t = 0.2$: $P_1$ writes `id := 1` $\to$ `Wait` ($x_1 = 0$).
   * $t = 2.3$: $x_1 = 2.1 > B (2)$! $P_1$ sees `id == 1` and **enters `CS`**!
   * $t = 2.5$: $P_2$ (whose `Req` invariant is $x_2 \le 3$, so it still has slack!) writes `id := 2` $\to$ `Wait` ($x_2 = 0$).
   * $t = 4.6$: $x_2 = 2.1 > B (2)$! $P_2$ sees `id == 2` and **also enters `CS`**—violating mutual exclusion!

### 2.2 Verification Queries (UPPAAL TCTL Subset)

| UPPAAL Query | Plain-English Reading | Result ($A=2, B=3$) | Result ($A=3, B=2$) |
| :--- | :--- | :--- | :--- |
| `A[] not (P1.CS and P2.CS)` | *"Always, on all paths, P1 and P2 are not simultaneously in CS"* | **Satisfied** | **NOT satisfied** (exhibits trace above!) |
| `A[] not deadlock` | *"No deadlock (or timelock) ever occurs"* | **Satisfied** | **Satisfied** |
| `E<> P1.CS` | *"There exists some path where P1 reaches CS"* (sanity!) | **Satisfied** | **Satisfied** |
| `P1.Req --> P1.CS` | *"Whenever P1 enters Req, it eventually enters CS"* | **NOT satisfied** (without fairness, P2 can keep winning) | **NOT satisfied** |

---

## 3. Critical Pitfalls

1. **Forgetting the `x <= A` Invariant in Location `Req`:** Without the invariant inside `Req`, $P_2$ could linger 100 seconds in `Req` before writing `id := 2`, breaking mutual exclusion for any $B$! [12]
2. **Timelock and Zeno Behavior:** If a location has invariant `x <= 5` and its only outgoing edge requires `x >= 6`, the system freezes at $t = 5$ unable to let time advance—an error caught by `A[] not deadlock`. Meanwhile, **Zeno behavior** happens when a transition loop fires infinitely many times in 0 seconds (`x == 0 / x := 0`), blocking real time from advancing! [12]
3. **Confusing `>` with `>=` on the Boundary ($A = 2, B = 2$ with `x >= 2`):** With `x <= 2` in `Req` and `x >= 2` on `Wait -> CS`, both can fire **at the exact instant** $t = 2.0$ and enter `CS` together! UPPAAL's DBMs distinguish `<` from `<=` precisely to catch boundary bugs [12].

---

## 4. Lab Guide (Week 20 — Part 1)

Based on the Week 20 lab guide [12]:

1. **Manual DBM Construction:**
   * Write the $3 \times 3$ DBM for $x \in [2, 5]$, $y \in [1, 4]$, and $x - y \le 2$, apply Floyd–Warshall to derive the tight implicit bound on $y - x$, and simulate the `up` (time-elapse) operator.
2. **Fischer's Protocol in UPPAAL:**
   * Install **UPPAAL** and model the template `Process(const int[1,N] pid)` with `A = 2, B = 3`.
   * Run the 4 queries from Section 2.2. Then switch to `A = 3, B = 2` (and also test `A = 2, B = 2` with `x >= B`), reproducing the concrete timed trace with `x` values in the **Simulator** [12].

---

## References

* **[9]** Reachability Analysis of Nonlinear Systems using Conservative Polynomialization and Non-Convex Sets.
* **[12]** UPPAAL Lec 02 1 Timed Automata - YouTube.

---

## Navigation

* **Top:** [Stage 10 Index](./README.md)
* **Previous:** [01 — CEGAR Loop, Lazy Abstraction & Craig Interpolation (CPAchecker)](./01-cegar-and-craig-interpolation.md)
* **Next:** [03 — Hybrid Automata & Conservative Hybridization](./03-hybrid-automata-and-conservatism.md)
