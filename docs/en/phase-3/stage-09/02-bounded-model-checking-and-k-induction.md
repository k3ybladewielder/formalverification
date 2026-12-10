# 02 — Bounded Model Checking (BMC) & k-Induction

[Stage 09 Index](./README.md) | [Previous: 01 — Canonical ROBDDs & Symbolic CTL Checking (NuSMV/nuXmv)](./01-robdds-and-symbolic-ctl.md) | [Next: 03 — Direct Code BMC: CBMC, JBMC & Kani](./03-cbmc-jbmc-and-kani.md)

---

Despite the extraordinary success of ROBDDs on digital controllers, by the late 1990s it became clear that they stumble on arithmetic circuits (multipliers, wide comparators, *hashes*) where BDD size explodes exponentially regardless of variable ordering. At the same time, modern **SAT** solvers (CDCL) and **SMT** solvers (like Z3) were becoming capable of solving formulas with hundreds of thousands of variables in seconds.

In 1999, Armin Biere, Alessandro Cimatti, Edmund Clarke, and Yunshan Zhu proposed a pragmatic shift: **Bounded Model Checking (BMC)** [5, 38]. Rather than trying to construct all reachable states up to infinity at once, BMC asks a much sharper question to a SAT/SMT solver: *"Unrolling the system for exactly $k$ steps from the start, does any execution violate the property?"* And to recover the power to **prove safety for infinitely many steps**, we combine BMC with **$k$-Induction** [5, 38].

---

## Concepts and Terminology

### 1. Bounded Verification
* **Unrolling to Depth $k$:** Creating $k+1$ separate copies of the state variables—$s_0, s_1, s_2, \dots, s_k$—linked step by step via the transition relation $T(s_i, s_{i+1})$ [38].
* **BMC Formula ($\Phi_k$):** A single logical formula (with no temporal operators!) whose satisfiability (SAT) means literally *"there exists a counterexample of up to $k$ steps"* [38].
* **Bounded Incompleteness:** If $\Phi_k$ is **SAT**, the solver outputs concrete values for $s_0, \dots, s_k$ and the bug is **100% real**. Yet if $\Phi_k$ is **UNSAT**, we have only proved that *no bug exists within the first $k$ steps*—a bug occurring at step $k+1$ may still exist! [1, 38]

### 2. From *Bug-Hunting* to Unbounded Proof
* **Completeness Threshold ($\mathcal{CT}$):** A magic bound $M$ (e.g., the **recurrence diameter** of the finite graph—the longest path without repeating states) such that if no failure occurs up to $k = \mathcal{CT}$, no failure exists at any depth [38]. (In practice, computing exact $\mathcal{CT}$ is usually as hard as verifying the whole system!)
* **$k$-Induction (Sheeran et al., 2000):** A practical technique that turns BMC into a complete proof for **all** steps ($t \ge 0$), splitting the proof into a **Base Case** ($k$-step BMC) and an **Inductive Step** over $k$ arbitrary steps [5, 38].
* **Counterexample to Induction (CTI):** An unreachable state that satisfies property $P$ for $k$ steps yet violates $P$ at the next step, causing the inductive step to fail even when the real system is safe!
* **Simple Path Constraint:** An extra constraint requiring $s_0, s_1, \dots, s_k$ to all be pairwise distinct ($s_i \neq s_j$), preventing unreachable cycles from fooling $k$-induction on a finite system [38].

---

## 1. Mathematical Formulation and Explicit Unrolling for $k = 0, 1, 2$

Given a system described by initial predicate $I(s)$, transition relation $T(s, s')$, and desired safety invariant $P(s)$, the BMC formula at depth $k$ is [38]:

$$\Phi_k \triangleq I(s_0) \;\land\; \left(\bigwedge_{i=0}^{k-1} T(s_i, s_{i+1})\right) \;\land\; \left(\bigvee_{i=0}^{k} \neg P(s_i)\right)$$

**Plain-English reading:** *"The system starts in a valid initial state $s_0$, takes $k$ consecutive valid steps ($s_0 \to s_1 \to \dots \to s_k$), **and** in at least one of those states ($s_0$ or $s_1$ or $\dots$ or $s_k$) property $P$ is false ($\neg P$)."*

### 1.1 Step-by-Step Worked Example: $\Phi_0, \Phi_1, \Phi_2$

Consider a 2-bit counter ($x \in \{0, 1, 2, 3\}$) where:
* Initial state: $I(x) \triangleq (x = 0)$
* Transition (buggy increment): $T(x, x') \triangleq \big(x < 2 \to x' = x + 1\big) \land \big(x = 2 \to x' = 3\big) \land \big(x = 3 \to x' = 3\big)$ (or simply $x' = (x + 1) \bmod 4$)
* Desired property: $P(x) \triangleq (x \neq 2)$, i.e., $\neg P(x) \triangleq (x = 2)$.

Let us expand $\Phi_k$ explicitly for $k = 0, 1, 2$:

1. **For $k = 0$ (0 steps—checks only the initial state):**
   $$\Phi_0 \equiv I(x_0) \land \neg P(x_0) \equiv (x_0 = 0) \land (x_0 = 2)$$
   * SAT/SMT result: **UNSAT**! ($x_0$ cannot be both `0` and `2`.)

2. **For $k = 1$ (1 step):**
   $$\Phi_1 \equiv I(x_0) \land T(x_0, x_1) \land \big(\neg P(x_0) \lor \neg P(x_1)\big)$$
   Substituting $T(x_0, x_1) \equiv (x_1 = (x_0 + 1) \bmod 4)$:
   $$\Phi_1 \equiv (x_0 = 0) \land (x_1 = 1) \land (x_0 = 2 \lor x_1 = 2)$$
   * SAT/SMT result: **UNSAT**! (In 1 step we only reach $x_1 = 1 \neq 2$.)

3. **For $k = 2$ (2 steps):**
   $$\Phi_2 \equiv I(x_0) \land T(x_0, x_1) \land T(x_1, x_2) \land \big(\neg P(x_0) \lor \neg P(x_1) \lor \neg P(x_2)\big)$$
   Substituting: $x_0 = 0 \implies x_1 = 1 \implies x_2 = 2$, which satisfies $\neg P(x_2)$!
   * SAT/SMT result: **SAT!** The solver returns the concrete assignment **`x_0 = 0, x_1 = 1, x_2 = 2`**, which is the **shortest counterexample** (length 2)! [38]

### 1.2 How BMC Encodes *Liveness* (LTL) with *Loop-Back*
What if we want BMC to check an infinite-trace property such as $\Box\Diamond p$ (i.e., search for a violating *lasso* where $\Diamond\Box\neg p$ holds)? We simply require the last state $s_k$ to loop back to some earlier state $s_l$ ($0 \le l \le k$):

$$\text{Loop}_k \triangleq \bigvee_{l=0}^{k} (s_k = s_l)$$

For instance, at $k = 3$, we look for a path $s_0 \to s_1 \to s_2 \to s_3$ where $s_3 = s_1$ (closing the cycle $s_1 \to s_2 \to s_1 \to \dots$) and **every** state inside the cycle ($s_1, s_2$) satisfies $\neg p$. If that formula is SAT in Z3, the solver outputs the exact *lasso* $s_0 \to (s_1 \to s_2)^\omega$ [38]!

### 1.3 Executable Python Prototype (`z3-solver`)
See how the entire BMC ($\Phi_k$) and $k$-Induction ($\text{Step}_k$) formulation translates into 20 lines of Python with Z3:

```python
from z3 import Int, And, Or, Not, Solver, sat

def trans(x, x_next):
    # Safe counter 0 -> 1 -> 2 -> 0, plus unreachable component 4 -> 5 -> 6 -> 7
    return Or(
        And(x == 0, x_next == 1), And(x == 1, x_next == 2), And(x == 2, x_next == 0),
        And(x == 4, x_next == 5), And(x == 5, x_next == 6), And(x == 6, x_next == 7),
        And(x == 7, x_next == 7),
    )

def prop(x):
    return x != 7

# k-Induction with simple paths for k = 1..5
for k in range(1, 6):
    s = Solver()
    xs = [Int(f"x_{i}") for i in range(k + 1)]
    for x in xs:
        s.add(x >= 0, x <= 7)
    for i in range(k):
        s.add(prop(xs[i]), trans(xs[i], xs[i + 1]))
    # Simple-path constraint (all states pairwise distinct!)
    for i in range(k + 1):
        for j in range(i + 1, k + 1):
            s.add(xs[i] != xs[j])
    s.add(Not(prop(xs[k])))
    print(f"Step_{k}:", "SAT (CTI)" if s.check() == sat else "UNSAT (PROVED!)")
```
Running this script prints `SAT (CTI)` (`4->5->6->7`) for `Step_1`, `Step_2`, and `Step_3`, and right at **`Step_4`** prints **`UNSAT (PROVED!)`**, proving `x != 7` for infinitely many steps!

---

## 2. $k$-Induction: How to Prove Safety Without a Step Bound

Consider a 2-bit state machine ($x \in \{0, 1, 2, 3\}$) with:
* Initial state: $I(x) \triangleq (x = 0)$
* Transitions: `0 -> 1`, `1 -> 0`, `2 -> 3`, `3 -> 3` (notice that component `{2, 3}` is completely **unreachable** from `0`!).
* Invariant to prove: $P(x) \triangleq (x \neq 3)$.

If we run BMC up to $k = 100$, $\Phi_k$ will always be **UNSAT**—yet pure BMC can never rule out step $k = 101$! Let us apply **$k$-Induction** [5, 38]:

```mermaid
flowchart TD
    START["Invariant P, System (I, T), start with k = 1"] --> BASE["1. Base Case (BMC): I(s0) ∧ T(s0..sk-1) ∧ ¬(P(s0) ∧ ... ∧ P(sk-1))"]
    BASE -->|"SAT"| BUG["Real Counterexample Found!"]
    BASE -->|"UNSAT"| STEP["2. Inductive Step: (∧ P(si) ∧ T(si,si+1)) ∧ SimplePaths ∧ ¬P(sk)"]
    STEP -->|"UNSAT"| PROVED["COMPLETE PROOF: P holds for all t >= 0!"]
    STEP -->|"SAT (CTI found!)"| INC["Increment k <- k + 1 (or strengthen P)"]
```

### 2.1 Why $k = 1$ Fails Without Strengthening (Step-by-Step CTI!)

At $k = 1$, we check two formulas:
1. **Base Case ($\text{Base}_1$):** $I(x_0) \land \neg P(x_0) \equiv (x_0 = 0) \land (x_0 = 3) \implies$ **UNSAT** (passes!).
2. **Inductive Step ($\text{Step}_1$):** *"Starting from **any** state $x_0$ where $P(x_0)$ holds (without requiring $I(x_0)$!), is it possible to take 1 step to $x_1$ and violate $P(x_1)$?"*
   $$\text{Step}_1 \equiv P(x_0) \land T(x_0, x_1) \land \neg P(x_1) \equiv (x_0 \neq 3) \land T(x_0, x_1) \land (x_1 = 3)$$
   * **What does the SMT solver answer?** **SAT!** It picks **`x_0 = 2`** and **`x_1 = 3`**!
   * Notice: `x_0 = 2` satisfies $P(2)$ ($2 \neq 3$), has a valid transition `2 -> 3`, and `x_1 = 3` violates $P(3)$! Thus `x_0 = 2` is a **Counterexample to Induction (CTI)**! It is **not** a real system bug (since `2` is unreachable from `0`), yet the $k=1$ inductive step does not know that!

### 2.2 How to Resolve $k$-Induction Failure

There are three classic approaches:
1. **Increase $k$ with Simple Paths:**
   * Let us try **$k = 2$** in our example! Now we require 2 consecutive steps where $P$ holds at $x_0$ and $x_1$, all states $x_0, x_1, x_2$ are distinct ($x_0 \neq x_1 \land x_0 \neq x_2 \land x_1 \neq x_2$), and $x_2 = 3$.
   * Which states can reach `3`? Only `2 -> 3` or `3 -> 3`. Since $P(x_1)$ forbids $x_1 = 3$, we must have $x_1 = 2$. Yet **no** state other than `2` and `3` transitions to `2`! Thus no valid $x_0$ can reach $x_1 = 2$!
   * Result of $\text{Step}_2$: **UNSAT!** Property $P(x) \triangleq (x \neq 3)$ is now **100% proved for infinitely many steps**!
2. **Manual Invariant Strengthening:** If instead of proving just $x \neq 3$, we strengthen the invariant to $P'(x) \triangleq (x = 0 \lor x = 1)$ (which is **inductive**!), it succeeds immediately at $k = 1$ because neither `2` nor `3` satisfies $P'(x_0)$!
3. **IC3 / PDR (Automated Strengthening):** In larger systems, increasing $k$ up to the longest simple path can blow up; the **IC3/PDR** algorithm (seen in Module 01) automatically discovers lemmas blocking CTIs like `x != 2` so that $k = 1$ suffices [1].

---

## 3. Comparison: BDDs vs. BMC vs. $k$-Induction / IC3

| Dimension | BDDs (NuSMV) | Pure BMC (SAT/SMT) | $k$-Induction / IC3 |
| :--- | :--- | :--- | :--- |
| **Main Strength** | Complete CTL and *liveness* proofs on control models [38] | Blazing-fast hunt for deep bugs even with arithmetic [5, 38] | Complete *safety* proofs for infinite depth without BDDs [1, 5] |
| **Main Weakness** | Variable-order sensitive; blows up on multipliers [38] | Only proves up to $k$ steps (incomplete alone!) [1, 38] | $k$-Induction fails if huge $k$ is needed without strengthening |
| **Tools** | NuSMV, nuXmv | CBMC, JBMC, Kani, Apalache [5] | SymbiYosys, nuXmv (`ic3`) [1, 5] |

---

## 4. Critical Pitfalls

1. **Declaring "Code Safe" after BMC UNSAT Without a Completeness Threshold:** `BMC UNSAT at k=15` is **not** a proof of bug freedom—it only means no failure exists within 15 steps [1, 38]. It is only a complete proof if $k \ge \mathcal{CT}$ or if the inductive step passes!
2. **Forgetting the Simple-Path Constraint ($\bigwedge_{i<j} s_i \neq s_j$):** Suppose in our example unreachable state `2` had a self-loop (`2 -> 2`) in addition to `2 -> 3`. Without the simple-path constraint, the solver would repeat `2 -> 2 -> ... -> 2 -> 3` for *every* $k = 1, 2, 3, \dots, 1000$, causing $k$-induction to **never terminate** even on a 4-state machine!
3. **Confusing $k$ Model Steps with $k$ High-Level Calls:** If a distributed algorithm takes 5 steps just to exchange one message, $k=10$ covers only 2 messages!

---

## 5. Lab Guide (Week 18 — Part 1)

Experiment directly in Python with `z3-solver` [5, 38]:

1. **Prototyping BMC ($\Phi_0, \Phi_1, \Phi_2$) in Z3:**
   * Model counter `0 -> 1 -> 2 -> 0` alongside unreachable component `4 -> 5 -> 6 -> 7` (3 bits, $x \in 0..7$) with property $P(x) \triangleq (x \neq 7)$.
   * Run the BMC loop in Z3 for $k = 0, 1, \dots, 6$ and confirm $\Phi_k$ is always UNSAT.
2. **Testing CTIs and Simple Paths in $k$-Induction:**
   * Implement $\text{Step}_k$ in Z3 **without** $x_i \neq x_j$ (adding `4 -> 4` to the unreachable component) and watch the CTI loop on `4` forever.
   * Enable the simple-path constraint ($x_i \neq x_j$ for all $i < j$) and verify the exact value of $k$ ($k = 4$) at which $\text{Step}_k$ turns **UNSAT**, proving $x \neq 7$ forever!

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[5]** hohieuai/awesome-formal-verification - GitHub.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 6 — *Bounded Model Checking*).

---

## Navigation

* **Top:** [Stage 09 Index](./README.md)
* **Previous:** [01 — Canonical ROBDDs & Symbolic CTL Checking (NuSMV/nuXmv)](./01-robdds-and-symbolic-ctl.md)
* **Next:** [03 — Direct Code BMC: CBMC, JBMC & Kani](./03-cbmc-jbmc-and-kani.md)
