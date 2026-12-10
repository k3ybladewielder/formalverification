# 03 — Sequential Equivalence (SEC) & Tooling Boundaries

[Stage 13 Index](./README.md) | [Previous: 02 — Symbolic Simulation & Ternary Abstraction `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md) | [Next: 04 — Bridge to Software: From Boolean Equality to Refinement](./04-bridge-to-compiler-equivalence.md)

---

In Modules `01` and `02`, the circuits under evaluation had no memory: the output at the current instant depended solely on the input at the current instant. Yet almost every useful digital system—counters, traffic-light controllers, *pipelines*, and full processors—contains **internal memory** in the form of ***flip-flops* (synchronous registers)** [4].

When the output at clock cycle $t$ depends on the state accumulated $q_t$ in the *flip-flops*—and an optimization alters the number or placement of those *flip-flops* (for instance, applying ***retiming*** or changing state encoding)—Combinational Equivalence Checking (CEC) stops working. We then enter the domain of **Sequential Equivalence Checking (SEC)** [4].

> [!IMPORTANT]
> **Explicit Documentary Calibration (Schedule Gap #3):** As explicitly noted in the base schedule, the core curriculum sources rigorously detail combinational equivalence and symbolic simulation [4], **without including operational manuals for dedicated industrial RTL SEC tools**. This module therefore consolidates the mathematical foundations (sequential machines, *retiming*, product machines, and bisimulation) derived from the sources [4] without extrapolating about absent tools, preparing the practical transition to equivalence validation in software compilers in Stage 14 [4, 15].

---

## Concepts & Terminology

### 1. Sequential Circuits, *Flip-Flops*, and *Retiming*
* ***Flip-Flop* (1-bit Synchronous Register):** Basic memory element in digital hardware. It stores 1 bit of internal state $q_t \in \{0, 1\}$. On every tick of the clock signal (*clock edge*), the *flip-flop* captures the value present on its input $d_t$ and exposes it on its output in the next cycle: $q_{t+1} = d_t$.
* **Sequential Circuit (Mealy / Moore Machine):** Synchronous system formally defined by the tuple $M = (S, s_{\text{init}}, I, O, \delta, \lambda)$, where:
  * $S$ is the set of all possible *flip-flop* states (if there are $r$ *flip-flops*, $S = \{0, 1\}^r$);
  * $s_{\text{init}} \in S$ is the initial state right after the *reset* pulse;
  * $I$ and $O$ are the sets of primary inputs and outputs;
  * $\delta : S \times I \to S$ is the next-state function ($q_{t+1} = \delta(q_t, i_t)$);
  * $\lambda : S \times I \to O$ is the output function ($y_t = \lambda(q_t, i_t)$) [4]. *(In a **Moore** machine, $\lambda(q_t)$ depends only on the current state; in a **Mealy** machine, $\lambda(q_t, i_t)$ may also depend on the current input.)*
* ***Retiming*:** Classic physical synthesis optimization that **moves *flip-flops* forward or backward across combinational gates** to balance maximum delay between stages and increase maximum clock frequency without altering cycle-by-cycle input-output behavior [4].
* **Register Correspondence:** Favorable case in which $P_0$ and $P_n$ have the exact same *flip-flops* in the exact same positions (identical state encoding and no *retiming* between them). When a 1-to-1 correspondence exists, we can treat register outputs as extra inputs and reduce verification back to **CEC** [4].

### 2. Product Machine and Bisimulation
* **Product Machine ($M_1 \times M_2$):** Synchronous construction that places two sequential machines $M_1$ and $M_2$ side by side. The product machine receives **a single input $i_t$** per cycle, feeds that input simultaneously to $M_1$ and $M_2$, advances both states in parallel, and checks whether their outputs match ($\lambda_1(s_1, i) = \lambda_2(s_2, i)$) [4].
* **Bisimulation Relation ($R \subseteq S_1 \times S_2$):** Mathematical relation between pairs of states of $M_1$ and $M_2$ guaranteeing that paired states $(s_1, s_2) \in R$ are externally indistinguishable: for every possible input, they produce the same output and transition to a new pair of states that remains in $R$ [4].

---

## 1. Why CEC Fails When State and *Retiming* Are Present

Consider two implementations of a simple circuit with two Boolean inputs $(x_t, c_t)$ at each clock cycle $t = 0, 1, 2, \dots$:

* **Original Version ($M_1$):** First computes $x_t \land c_t$ and then stores the result in **1 *flip-flop*** $r$, whose output is $y_1(t) = r_t$:
  * Initial state (*reset*): $r_0 = 0$.
  * Next state: $r_{t+1} = x_t \land c_t$.
  * Output: $y_1(t) = r_t$.

* **Retimed Version ($M_2$):** Moves the *flip-flop* behind the `AND` gate, placing **2 *flip-flops*** $r_x$ and $r_c$ directly on the inputs and running the `AND` gate after the registers:
  * Initial state (*reset*): $(r_{x,0},\; r_{c,0}) = (0, 0)$.
  * Next state: $r_{x,t+1} = x_t$ and $r_{c,t+1} = c_t$.
  * Output: $y_2(t) = r_{x,t} \land r_{c,t}$.

```mermaid
flowchart LR
    subgraph M1 ["M1 (1 Flip-Flop on Output)"]
        X1["xt, ct"] --> AND1["AND"] --> FF1["Flip-Flop r (q0=0)"] --> Y1["y1(t) = r_t"]
    end
    subgraph M2 ["M2 (Retiming: 2 Flip-Flops on Inputs)"]
        X2["xt, ct"] --> FF2["Flip-Flops rx, rc (0,0)"] --> AND2["AND"] --> Y2["y2(t) = rx_t AND rc_t"]
    end
    Y1 --> CMP["Comparator: y1(t) == y2(t) in every cycle t"]
    Y2 --> CMP
```

**Why does a combinational *miter* (CEC) fail here?** Because $M_1$ has **1 register** ($r$) and $M_2$ has **2 registers** ($r_x, r_c$)! There is no 1-to-1 correspondence between the *flip-flops*! If we tried comparing only the combinational next-state block, one side computes `x & c` (1 bit) while the other copies `x` and `c` (2 bits).

Still, trace step by step the first 5 cycles for an input sequence $(x_t, c_t)$:

| Cycle $t$ | Input $(x_t, c_t)$ | State of $M_1$ ($r_t$) | Output $y_1(t)$ | State of $M_2$ $(r_{x,t}, r_{c,t})$ | Output $y_2(t) = r_{x,t} \land r_{c,t}$ | Equal? |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $t = 0$ | `(1, 0)` | `0` (*reset*) | **`0`** | `(0, 0)` (*reset*) | `0 & 0 =` **`0`** | Yes |
| $t = 1$ | `(1, 1)` | `1 & 0 = 0` | **`0`** | `(1, 0)` | `1 & 0 =` **`0`** | Yes |
| $t = 2$ | `(0, 1)` | `1 & 1 = 1` | **`1`** | `(1, 1)` | `1 & 1 =` **`1`** | Yes |
| $t = 3$ | `(1, 1)` | `0 & 1 = 0` | **`0`** | `(0, 1)` | `0 & 1 =` **`0`** | Yes |
| $t = 4$ | `(0, 0)` | `1 & 1 = 1` | **`1`** | `(1, 1)` | `1 & 1 =` **`1`** | Yes |

Even with different numbers of *flip-flops*, outputs $y_1(t)$ and $y_2(t)$ are identical for **every finite or infinite input sequence**!

### Second Example: State Encoding Change (Binary vs. *One-Hot*)
Another classic case where CEC fails and SEC is indispensable occurs in **re-encoding finite-state machines (FSMs)**:
* **$M_A$ (Binary Encoding — 2 *flip-flops*):** A 3-phase cyclic controller (`GREEN -> YELLOW -> RED -> GREEN`) uses 2 bits: `00` = Green, `01` = Yellow, `10` = Red (note that code `11` should never be reached).
* **$M_B$ (*One-Hot* Encoding — 3 *flip-flops*):** Synthesis converts the machine to 3 *flip-flops* (one bit per phase) because on FPGAs this reduces combinational logic between registers: `100` = Green, `010` = Yellow, `001` = Red.

Once again, $M_A$ has **2 *flip-flops*** and $M_B$ has **3 *flip-flops***. Moreover, state `11` in $M_A$ (and states `000`, `110`, etc., in $M_B$) never occur starting from *reset*. The equivalence relation must pair only **reachable states**:

$$R_{\text{FSM}} = \big\{ (\text{00}, \text{100}),\; (\text{01}, \text{010}),\; (\text{10}, \text{001}) \big\}$$

If you try to prove equivalence starting from an arbitrary pair outside $R_{\text{FSM}}$ (such as `11` vs. `000`), a naive checker will report a false counterexample! Only by proving that $(s_{A,\text{init}}, s_{B,\text{init}}) \in R_{\text{FSM}}$ and that transitions never leave $R_{\text{FSM}}$ do we obtain the correct proof.

---

## 2. Product Machine and Bisimulation Proof

To formally prove that $M_1$ and $M_2$ agree across all future cycles, we construct the **product machine** $M_1 \times M_2$ and check a *safety* property over time [4]:

$$\text{SEC}(M_1, M_2) \iff (M_1 \times M_2) \models \Box \big( \lambda_1(s_1, i) = \lambda_2(s_2, i) \big)$$

> **How to read this in plain English:** "$M_1$ and $M_2$ are sequentially equivalent if and only if, in the product machine $M_1 \times M_2$ started at $(s_{1,\text{init}}, s_{2,\text{init}})$, **always** ($\Box$) across all clock cycles the output of $M_1$ equals the output of $M_2$ for any input $i$."
> * **Concrete example:** In the circuit above, starting from $r_0 = 0$ and $(r_{x,0}, r_{c,0}) = (0, 0)$, the output pair $(y_1(t), y_2(t))$ can never take `(0, 1)` or `(1, 0)` in any cycle $t \ge 0$.

Formally, the product machine $M_\times = M_1 \times M_2$ has:
* **State space:** $S_\times = S_1 \times S_2$ (pairs of states $(s_1, s_2)$);
* **Initial state:** $(s_{1,\text{init}}, s_{2,\text{init}})$;
* **Joint transition:** $\delta_\times((s_1, s_2), i) = (\delta_1(s_1, i),\; \delta_2(s_2, i))$;
* **Error condition (*Sequential Miter*):** $\text{err}(s_1, s_2, i) \iff \lambda_1(s_1, i) \neq \lambda_2(s_2, i)$.

### Proving for Infinite Time: Bisimulation Relation $R$
Because testing cycles up to $t = \infty$ is impossible, we seek a **bisimulation relation** (relational equivalence invariant) $R \subseteq S_1 \times S_2$ satisfying three conditions [4]:
1. **Initialization:** $(s_{1,\text{init}}, s_{2,\text{init}}) \in R$.
2. **Output Agreement:** $\forall (s_1, s_2) \in R,\; \forall i \in I.\; \lambda_1(s_1, i) = \lambda_2(s_2, i)$.
3. **Inductive Preservation:** $\forall (s_1, s_2) \in R,\; \forall i \in I.\; \big(\delta_1(s_1, i),\; \delta_2(s_2, i)\big) \in R$.

> **How to read this in plain English:** "If the initial states are related by $R$ (1), every pair in $R$ produces equal outputs (2), and every transition takes pairs in $R$ back into $R$ (3), then by mathematical induction no error is reachable in finite or infinite time."
> * **Concrete example (*Retiming*):** We define the relation:
>   $$R = \big\{ \big(r,\; (r_x, r_c)\big) \;\big|\; r = (r_x \land r_c) \big\}$$
>   1. *Initialization:* $0 = (0 \land 0)$ holds.
>   2. *Output agreement:* $y_1 = r = r_x \land r_c = y_2$ holds directly by definition of $R$.
>   3. *Preservation:* After any input $(x, c)$, the next state is $r' = x \land c$ and $(r'_x, r'_c) = (x, c)$, satisfying $r' = r'_x \land r'_c$. Complete proof for infinitely many cycles!

---

## 3. Inductive Verification of the Product Machine in Python + Z3

We can check the 3 axioms of bisimulation $R$ automatically in seconds using Z3—just as an inductive checker does over the product machine—and also test what happens when we inject a subtle bug into $M_2$ (for example, initializing `rc` to `True` at *reset* or using `Or` instead of `And`):

```python
from z3 import Bool, And, Or, Implies, Not, Solver, unsat, sat


def check_retiming_bisimulation(buggy_reset=False):
    r, rx, rc, x, c = Bool("r"), Bool("rx"), Bool("rc"), Bool("x"), Bool("c")

    # Candidate bisimulation relation R(r, rx, rc)
    def R(st_r, st_rx, st_rc):
        return st_r == And(st_rx, st_rc)

    # Initial condition: M1 starts with r=0; M2 starts with (0,0) or bug (0,1)
    init_r, init_rx, init_rc = False, False, buggy_reset
    init_ok = R(init_r, init_rx, init_rc)

    # Output agreement: R => (y1 == y2)
    out_ok = Implies(R(r, rx, rc), r == And(rx, rc))

    # Preservation under transition: R(current) => R(next)
    r_next, rx_next, rc_next = And(x, c), x, c
    step_ok = Implies(R(r, rx, rc), R(r_next, rx_next, rc_next))

    s = Solver()
    # Negate the validity of the 3 axioms (for some current state and input)
    s.add(Not(And(init_ok, out_ok, step_ok)))
    res = s.check()
    if res == unsat:
        print(f"[UNSAT] Bisimulation R proved for all cycles t >= 0 (buggy_reset={buggy_reset}).")
    elif res == sat:
        print(f"[SAT] Bisimulation axiom violated! Counterexample/state: {s.model()}")


if __name__ == "__main__":
    check_retiming_bisimulation(buggy_reset=False)
    check_retiming_bisimulation(buggy_reset=True)
```

Note that if we set `rc = 1` at *reset* (`buggy_reset=True`), when `x = 1, c = 0` at cycle `t = 0`, `M1` has `r = 0`, `M2` has `(0, 1)` (which still gives `0 & 1 = 0`), but if `rx` and `rc` both start at `1`, already at cycle `0` the outputs diverge (`y1 = 0` vs. `y2 = 1`)—and Z3 flags the violation immediately!

---

## 4. Connection to Phase 3 and Calibration of the Documentary Gap

Because $\text{SEC}(M_1, M_2)$ reduces temporal equivalence to *safety checking* $\Box(\lambda_1 = \lambda_2)$ over $M_1 \times M_2$, the symbolic algorithms from **Stage 9** connect directly here [4]:
* **BMC (*Bounded Model Checking*):** Unrolls $M_1 \times M_2$ for $k$ clock cycles ($k$-*step sequential miter*) to catch defects near *reset*.
* **$k$-Induction and IC3/PDR:** Attempt to synthesize the relational invariant $R$ automatically without unrolling the system forever.

### Cycle-by-Cycle Equivalence vs. *Pipelining* (Shifted Latency)
Consider a common optimization in processors and AI accelerators: splitting a slow computation (e.g., a 1-cycle multiplier $M_{\text{1-cycle}}$) into **2 *pipeline* stages** ($M_{\text{2-cycle}}$) to double the clock frequency.
* At cycle $t$, $M_{\text{1-cycle}}$ delivers the answer at cycle $t+1$;
* Meanwhile, $M_{\text{2-cycle}}$ delivers that same answer only at cycle $t+2$!

| Cycle $t$ | Input $x_t$ | Output $M_{\text{1-cycle}}$ | Output $M_{\text{2-cycle}}$ | Direct Comparison ($\lambda_1(t) = \lambda_2(t)$) |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `5` | `0` (reset) | `0` (reset) | Yes |
| `1` | `8` | **`25`** ($5^2$) | **`0`** (still in stage 1) | **Naive failure!** |
| `2` | `3` | **`64`** ($8^2$) | **`25`** ($5^2$ came out now!) | **Naive failure!** |

If we compare the two machines directly at the same cycle $t$, the product machine flags divergence at cycle `1`! To verify *pipelining*, we must **align the reference** by inserting an artificial delay register on the output of $M_{\text{1-cycle}}$ (or compare complete transactions via a `valid` signal), turning the problem back into a synchronous bisimulation!

However, returning to **Documentary Calibration #3** highlighted at the beginning:
* In **RTL hardware**, commercial SEC tools employ advanced proprietary heuristics (*pipeline* alignment, *clock-gating*, and *reset* detection) that are not included in this curriculum's references [4].
* In **software**, the equivalent problem—comparing two versions of a program with different internal states (variables moved from stack to registers, reordered instructions, unrolled loops)—has state-of-the-art open tooling and exhaustive documentation in our sources: **CompCert** and **Alive2** [4, 15]. That is the transition we make in Module `04`.

---

## 5. Conceptual Pitfalls in Sequential Equivalence

1. **Applying CEC Where *Retiming* Occurred:** Directly comparing registers by name in a combinational *miter* when a *flip-flop* changed position produces immediate false counterexamples [4].
2. **Ignoring Registers Without *Reset*:** If some *flip-flops* start at an indeterminate value before an initialization sequence, starting the product machine from arbitrary states triggers spurious pre-initialization divergences.
3. **Confusing Cycle-by-Cycle Equivalence with Transactional Equivalence:** *Pipelining* optimizations shift the output by $+1$ or more cycles; in such cases, cycle-by-cycle equality ($\lambda_1(t) = \lambda_2(t)$) fails and must be replaced by transactional alignment or a *valid/ready* protocol.

---

## Transition Summary (Week 26 — Part 2)

| Criterion | CEC (Modules 01–02) | SEC (This Module) | General Model Checking (Phase 3) |
| :--- | :--- | :--- | :--- |
| **Memory / State** | None (no *flip-flops*) | Finite (*flip-flops* in $M_1 \times M_2$) | Finite or infinite (arbitrary systems) |
| **Proof Target** | Boolean equality $P_n \Leftrightarrow P_0$ | Temporal safety $\Box(\lambda_1 = \lambda_2)$ | General LTL / CTL properties ($\Box, \Diamond$) |
| **Specification** | Reference circuit $P_0$ | Reference machine $M_1$ | Formulas written from scratch by the engineer |

1. **CEC ($P_n \Leftrightarrow P_0$)** decides memoryless equivalence via *miter* and SAT/SMT [4].
2. **SEC** turns temporal equivalence into safety $\Box(\lambda_1 = \lambda_2)$ over the product machine $M_1 \times M_2$, characterized by a bisimulation relation $R$ [4].
3. **In software**, that bisimulation relation evolves into **simulation diagrams** (in CompCert) and **asymmetric semantic refinement ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)** (in Alive2) [4, 15].

### Quick Reinforcement Exercise
Before moving to Module `04`:
1. In the `check_retiming_bisimulation` script, change `r_next` to `Or(x, c)` while keeping `M2` with `And(rx, rc)`, and run it to inspect the counterexample generated by Z3.
2. Check by hand why the 3-state machine `GREEN -> YELLOW -> RED` in *one-hot* encoding preserves $R_{\text{FSM}}$ at every step starting from `(00, 100)`.

---

## References

* **[4]** John Harrison, *Formal Verification* (Cambridge Notes — Combinational Equivalence, State Machines, and Symbolic Simulation).
* **[15]** Nuno P. Lopes, Juneyoung Lee, Chung-Kil Hur, Zhengyang Liu, John Regehr, *Alive2: Bounded Translation Validation for LLVM* (Transition to compiler equivalence checking).

---

## Navigation

* **Up:** [Stage 13 Index](./README.md)
* **Previous:** [02 — Symbolic Simulation & Ternary Abstraction `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md)
* **Next:** [04 — Bridge to Software: From Boolean Equality to Refinement](./04-bridge-to-compiler-equivalence.md)
