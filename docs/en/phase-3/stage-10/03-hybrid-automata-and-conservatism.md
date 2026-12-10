# 03 — Hybrid Automata & Conservative Hybridization

[Stage 10 Index](./README.md) | [Previous: 02 — Timed Automata, Zone Matrices (DBMs) & UPPAAL](./02-timed-automata-and-uppaal.md) | [Next: 04 — Probabilistic Systems & Statistical Model Checking (SMC)](./04-probabilistic-and-statistical-mc.md)

---

In Module 02, every clock obeyed a clean, comfortable rule: all clocks always advanced at exact unit rate $\dot{c} = 1$. Yet the real physical world rarely runs on simple stopwatches! In an autonomous vehicle, a temperature controller, or an aircraft, a discrete computer (software with modes `Accelerate`, `Brake`, `On`, `Off`) governs continuous physical variables—position $x$, velocity $v$, angle $\theta$, temperature $T$—that evolve according to **Ordinary Differential Equations (ODEs)** such as $\dot{x} = v$ or $\dot{v} = -g$ [4, 9].

A system combining **discrete software jumps** with **continuous evolution via differential equations** is called a **Hybrid System**, formally modeled by a **Hybrid Automaton** [4, 9]. Unlike timed automata, verifying whether a hybrid automaton reaches a collision state is **mathematically undecidable**—forcing modern algorithms to rely on **conservative over-approximations** and **hybridization** [9].

> [!NOTE]
> **Explicit Documentary Gap Alert (SpaceEx):** As established in the curriculum introduction (*Cronograma de Verificação Formal*, documentary gap #1), although the hybrid checker **SpaceEx** belongs to the theoretical reference hierarchy of this area, the consulted base sources **do not contain operational documentation or practical lab scripts specific to SpaceEx**, covering only the underlying mathematical principles (conservative hybridization and non-convex reachable sets) [4, 9]. Therefore, this module focuses entirely on the conceptual and algorithmic rigor of conservative reachability analysis, while the hands-on lab for this fortnight uses the documented open equivalent for timed systems (**UPPAAL**) [11, 12].

---

## Concepts and Terminology

### 1. Anatomy of a Hybrid Automaton
* **Ordinary Differential Equation (ODE — $\dot{x} = f(x)$):** The notation $\dot{x}$ ("x dot") means the derivative $\frac{dx}{dt}$, i.e., **the instantaneous rate at which continuous variable $x$ changes over time** [9].
  * *Plain-English reading of $\dot{T} = -0.1(T - 20)$:* **"The rate of change of temperature $T$ is proportional to the difference between $T$ and ambient temperature $20^\circ\text{C}$ (continuous cooling)."**
* **Hybrid Automaton ($HA$):** A machine with discrete locations $q \in Q$ (operating modes), continuous variables $\vec{x} \in \mathbb{R}^n$, and for each location:
  1. A **Flow:** ODE $\dot{\vec{x}} = f_q(\vec{x})$ (or differential inclusion $\dot{\vec{x}} \in F_q(\vec{x})$ when parameters have uncertainty) [9].
  2. A **Domain Invariant ($\text{Inv}(q)$):** the region within which the system is permitted to keep flowing (e.g., $T \ge 18$).
  3. **Discrete Jumps:** edges carrying a **Guard** (when a jump may fire, e.g., $T \le 18$) and a **Reset Map** (how $\vec{x}$ jumps instantaneously, e.g., $v' := -0.8 v$) [9].
* **Hybrid Trajectory:** Alternating between **flowing continuously** along ODE solution curves inside $\text{Inv}(q)$ for some duration $\Delta t$ and taking an **instantaneous discrete jump** when a guard is satisfied [9].
* **Zeno Behavior:** When a hybrid automaton executes **infinitely many discrete jumps within a finite interval of physical time**—freezing the physical clock! (See concrete example in Section 1.1.)

### 2. Undecidability, Hybridization, and Geometry
* **Reachable Set ($\text{Reach}(HA)$):** All states $(q, \vec{x})$ the physical system can reach from initial states $X_0$ [9].
* **Conservative Over-Approximation ($\widehat{\text{Reach}} \supseteq \text{Reach}(HA)$):** Because we cannot compute $\text{Reach}(HA)$ exactly for general ODEs, we compute a geometric envelope guaranteed to be **a superset of** the true set (*sound*) [4, 9]. If that envelope never touches the danger zone (`Unsafe`), the real system is **guaranteed never to collide**; if it touches it, that could be either a real bug or approximation slack!
* **Hybridization:** A technique that partitions the continuous state space into small cells and, within each cell, replaces a hard nonlinear ODE ($\dot{x} = \sin(x) + x^2$) with a **simple linear/polynomial ODE + a rigorous worst-case error bound** ($\dot{x} \in A_i x + b_i \oplus [-\varepsilon, +\varepsilon]$) enclosing 100% of the true dynamics [9].
* **Wrapping Effect:** Explosive artificial inflation of geometric slack when enclosing a tilted or curved reachable set inside an axis-aligned rectangular box repeatedly step after step [9].

---

## 1. Intuitive Examples: Thermostat, Bouncing Ball, and Zeno Behavior

### 1.1 Example 1: Bouncing Ball and Zeno Behavior
Consider a ball dropped from height $x = 10\text{ m}$ with velocity $v = 0\text{ m/s}$ under gravity $g = 9.8\text{ m/s}^2$ and restitution coefficient $r = 0.5$:
* **Single Mode (`Falling`):** Invariant $x \ge 0$; continuous flow $\dot{x} = v$ and $\dot{v} = -9.8$.
* **Bounce Jump (`Falling -> Falling`):** Guard $x = 0 \land v < 0$; Reset $v' := -0.5\, v$ (reverses velocity, losing 50% per bounce).

```mermaid
flowchart LR
    Q0["Mode: Falling (x >= 0) | Flow: x_dot = v, v_dot = -9.8"] -->|"Guard: x == 0 ∧ v < 0 / Reset: v' := -0.5*v"| Q0
```

Now compute how long each bounce takes!
* Initial drop: $t_0 = \sqrt{20/9.8} \approx 1.43\text{ s}$.
* 1st bounce (up and down): $t_1 = 0.5 \times (2 t_0) = 1.43\text{ s}$.
* 2nd bounce: $t_2 = 0.5\, t_1 = 0.715\text{ s}$.
* $k$-th bounce: $t_k = (0.5)^k (2 t_0)$.

What is the total elapsed time after **infinitely many** bounces? It is a convergent geometric series:
$$T_{\text{total}} = t_0 + \sum_{k=1}^{\infty} (0.5)^k (2 t_0) = 3 t_0 \approx \mathbf{4.29\text{ seconds}}!$$
The idealized model executes **infinitely many discrete jumps before $t = 4.3\text{ s}$** and never reaches $t = 5\text{ s}$! That is **Zeno behavior**. In realistic verification, we must add a `Resting` mode ($\dot{x}=0, \dot{v}=0$) once $|v|$ drops below a minimum threshold $\epsilon$ [9].

### 1.2 Why Are Hybrid Automata Undecidable?
In timed automata (Module 02), every clock has derivative $\dot{c} = 1$, so differences $c_i - c_j$ remain constant during flow and only finitely many equivalence regions exist. As soon as we allow two distinct rates ($\dot{x} = 1$ and $\dot{y} = 2$) or nonlinear equations, ratios between variables let us simulate two arbitrary integer counters (**Minsky Machine**)—which is Turing-complete and renders the Halting / reachability problem **mathematically undecidable** [9]!

---

## 2. How Conservative Hybridization Works Step by Step

Because exact reachability is undecidable and standard numerical simulations (such as Euler or Runge–Kutta RK4) only test **a single isolated initial point** (missing sensor uncertainty and rounding), we need **conservative reachability analysis (*flowpipe computation*)** [4, 9]:

```mermaid
flowchart LR
    NL["True Nonlinear ODE (x_dot = f(x))"] -->|"1. Partition space + guaranteed error"| HYB["2. Conservative Hybridization (f(x) ∈ A_i x + b_i ⊕ E_i)"]
    HYB -->|"3. Propagate per step δ (Zonotopes / Taylor Models)"| FLOW["Flowpipe (Reach_hat ⊇ Reach)"]
    FLOW --> CHK{"Reach_hat ∩ Unsafe == ∅ ?"}
    CHK -->|"Yes"| SAFE["Sound Guarantee: System Safe!"]
    CHK -->|"No"| REF["Refine step δ / partition or inspect real bug"]
```

### Step by Step on a Nonlinear ODE ($\dot{x} = x^2$)
Suppose a system evolves via $\dot{x} = x^2$ starting from $x(0) \in [0.9, \; 1.1]$ and we want to verify the reachable set inside local domain $\Omega = [0.8, \; 1.3]$:
1. **Local Linearization / Polynomialization:** At midpoint $x_0 = 1$, the tangent line to $f(x) = x^2$ is $\tilde{f}(x) = 1 + 2(x - 1) = 2x - 1$.
2. **Compute the Guaranteed Conservative Error ($\varepsilon$):** What is the maximum gap $|f(x) - \tilde{f}(x)| = |x^2 - (2x - 1)| = (x - 1)^2$ inside $\Omega = [0.8, \; 1.3]$?
   * The maximum occurs at $x = 1.3$: $(1.3 - 1)^2 = \mathbf{0.09}$!
3. **Replace with the Conservative Hybrid Inclusion:**
   $$\dot{x} \in (2x - 1) + [0, \; 0.09] \qquad \text{(for all } x \in [0.8, \; 1.3]\text{)}$$
   We now have a **simple affine linear dynamic** with bounded disturbance $[0, 0.09]$! Every true trajectory of $\dot{x} = x^2$ is **guaranteed to lie inside** the trajectories of this linear inclusion, preserving full *soundness*!

### Choosing the Geometric *Flowpipe* Domain

| Geometric Representation | Intuitive Definition | Advantage vs. Limitation |
| :--- | :--- | :--- |
| **Boxes / Intervals** | Axis-aligned rectangles ($l_i \le x_i \le u_i$) | Very fast ($O(n)$), yet suffer catastrophic **wrapping effect** under any rotation [9] |
| **Zonotopes** | Center + weighted sum of generator vectors ($c + \sum \beta_i g_i$) | Excellent for linear ODEs (no *wrapping effect* under rotation!), yet hard to intersect with linear guards |
| **Convex Polyhedra** | Intersection of half-spaces ($A\vec{x} \le \vec{b}$) | Intersect cleanly with linear guards, though cost explodes with dimension $n$ |
| **Non-Convex Polynomial Sets / *Taylor Models*** | High-order polynomial $p(\vec{x})$ + interval remainder $I$ | Capture **nonlinear curvature** without inflating the envelope, avoiding false alarms on curved flows (*conservative polynomialization*) [9] |

---

## 3. Critical Pitfalls

1. **Confusing RK4 Simulation with Formal Verification:** Running 10,000 numerical simulations checks isolated points and does **not** prove collision freedom between sample points or under sensor noise. Only conservative methods guarantee *soundness* [4, 9].
2. **Ignoring the *Wrapping Effect*:** Using simple boxes on rotational trajectories causes the over-approximation to blow up to $[-\infty, +\infty]$ within a few simulated seconds, making safety impossible to prove [9].
3. **Forgetting the SpaceEx Documentary Gap:** Do not invent SpaceEx commands or configuration files beyond official documentation; in this curriculum's lab track, executable continuous-time labs are conducted in **UPPAAL** (Module 02), while the hybrid study is strictly theoretical and comparative [4, 9, 11].

---

## 4. Conceptual Study Guide (Week 20 — Part 2)

Explicitly respecting **documentary gap #1** regarding SpaceEx [4, 9, 11]:

1. **Directed Theoretical Reading:**
   * Study **conservative polynomialization/hybridization with non-convex sets** in reference [9] and hybrid-system foundations in the Cambridge notes [4].
2. **Comparative Note Section (Week 20 Deliverable):**
   * Answer clearly in writing:
     1. Why does $\dot{c} = 1$ keep UPPAAL decidable via DBMs while $\dot{x} = f(x)$ leads to undecidability?
     2. How does hybridization in the $\dot{x} = x^2$ example guarantee that no true trajectory escapes the approximated set $\widehat{\text{Reach}}$?
     3. Why do non-convex polynomial sets outperform boxes and polyhedra when dynamics are curved and nonlinear [9]?

---

## References

* **[4]** Formal verification - Department of Computer Science and Technology (University of Cambridge / John Harrison).
* **[9]** Reachability Analysis of Nonlinear Systems using Conservative Polynomialization and Non-Convex Sets.
* **[11]** A gentle introduction to C code verification using the Frama-C platform (lab calibration cross-reference).
* **[12]** UPPAAL Lec 02 1 Timed Automata - YouTube.

---

## Navigation

* **Top:** [Stage 10 Index](./README.md)
* **Previous:** [02 — Timed Automata, Zone Matrices (DBMs) & UPPAAL](./02-timed-automata-and-uppaal.md)
* **Next:** [04 — Probabilistic Systems & Statistical Model Checking (SMC)](./04-probabilistic-and-statistical-mc.md)
