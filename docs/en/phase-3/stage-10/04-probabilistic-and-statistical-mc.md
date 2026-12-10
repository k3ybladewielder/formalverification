# 04 — Probabilistic Systems & Statistical Model Checking (SMC)

[Stage 10 Index](./README.md) | [Previous: 03 — Hybrid Automata & Conservative Hybridization](./03-hybrid-automata-and-conservatism.md) | [Next: Stage 11 (Phase 4) →](../../phase-4/stage-11/README.md)

---

Imagine a retransmission protocol over a noisy Wi-Fi link: each sent packet arrives with $80\%$ probability and gets lost in transit with $20\%$ probability. If we model this in classical LTL or CTL (Stage 07), packet loss becomes a nondeterministic choice—so the checker reports that it **is possible** to drop packets forever and fails `AF delivered`! Yet in real engineering, we want to ask a **quantitative** question: *"What is the exact probability that the packet is delivered within at most 3 attempts? Is it at least $99\%$?"*

To answer questions with numbers, we extend Transition Systems with probabilities (**DTMCs**, **CTMCs**, and **MDPs**) and replace Boolean quantifiers `A`/`E` with the probabilistic logic **PCTL** [13, 38]. When a model grows too large to solve exact linear systems, **Statistical Model Checking (SMC)** combines **Monte Carlo** simulations with sequential statistical hypothesis tests (**Wald's SPRT**) to decide with a controlled error margin [13].

> [!NOTE]
> **Explicit Documentary Gap Alert (UPPAAL SMC):** As established in the curriculum introduction (*Cronograma de Verificação Formal*, documentary gap #2), the consulted base sources cover the general theory of stochastic timed systems, probabilistic automata, and Markov chains [13, 38], yet **do not document the specific interface of the UPPAAL SMC module nor provide operational details for Monte Carlo hypothesis testing in that tool**. Consequently, this module conducts the study rigorously and conceptually from the probabilistic chapters of Baier & Katoen and the statistical verification literature [13, 38].

---

## Concepts and Terminology

### 1. Probabilistic Models (From Scratch)
* **Discrete-Time Markov Chain (DTMC):** A transition system with no nondeterminism where, out of each state $s$, outgoing transitions carry **fixed probabilities** $\mathbf{P}(s, s') \in [0, 1]$ summing to exactly $1$ ($\sum_{s'} \mathbf{P}(s, s') = 1$) [13, 38]. (The next step depends solely on the current state—the Markov property!)
* **Continuous-Time Markov Chain (CTMC):** Instead of discrete steps, edges carry **exponential rates** $\mathbf{R}(s, s') > 0$ (e.g., failure rate $\lambda = 0.01\text{ failures/hour}$). Residence time in $s$ follows an exponential distribution with total exit rate $E(s) = \sum_{s'} \mathbf{R}(s, s')$, preserving the *memoryless* property [13, 38].
* **Markov Decision Process (MDP / Probabilistic Automaton):** Combines both worlds! At state $s$, there is first a **nondeterministic choice** among concurrent actions (e.g., Process A acts or Process B acts) and, once action $\alpha$ is chosen, the next state is sampled from distribution $\mathbf{P}(s, \alpha, s')$ [13, 38].
* **Scheduler / Adversary:** A policy resolving all nondeterministic choices in an MDP, reducing it to a DTMC and allowing us to compute the **worst-case** ($\mathbb{P}_{\min}$) and **best-case** ($\mathbb{P}_{\max}$) probabilities over all possible schedulers [13, 38].

### 2. PCTL Logic and Algorithms
* **PCTL (*Probabilistic CTL*):** Replaces CTL's `A` ("all") and `E` ("exists") quantifiers with the probabilistic operator $\mathbb{P}_{\bowtie p}[\varphi]$, where $\bowtie \in \{<, \le, \ge, >\}$ and $p \in [0, 1]$ [13, 38].
  * *Plain-English reading of $\mathbb{P}_{\ge 0.99}[\Diamond^{\le 3} \text{delivered}]$:* **"The probability that the system reaches `delivered` within at most 3 steps is greater than or equal to $0.99$ ($99\%$)."**
* **Exact Numerical Model Checking:** Computes probabilities by solving **systems of linear equations** (in DTMCs/CTMCs) or value iteration / linear programming (in MDPs) [13, 38].
* **Statistical Model Checking (SMC):** Rather than assembling giant matrices in memory, generates hundreds or thousands of independent random runs (**Monte Carlo simulations**) and applies statistical hypothesis tests (such as **Wald's SPRT**) to decide $\mathbb{P}(\varphi) \ge \theta$ with bounded errors $(\alpha, \beta)$ [13].

---

## 1. Comparing DTMC, CTMC, and MDP — and the $\mathbb{P}_{=1}[\Diamond p]$ vs. `AF p` Paradox

| Formalism | Has Nondeterminism? | How Is Time Measured? | Typical Example |
| :--- | :--- | :--- | :--- |
| **DTMC** | **No** (purely probabilistic) | Discrete steps ($0, 1, 2, \dots$) | Channel with loss $p=0.2$; fair coin |
| **CTMC** | **No** | Continuous time (exponential) | $M/M/1$ queues; physical disk failure rate |
| **MDP** | **Yes** (concurrent actions) | Discrete (or timed) | Two processes flipping coins + interleaving [13, 38] |

### 1.1 Subtle Difference: "Almost Surely" ($\mathbb{P}_{=1}[\Diamond p]$) $\neq$ "Always" (`AF p`)
Consider flipping a fair coin ($1/2$ heads, $1/2$ tails) until **tails** (`p`) appears:
* **In CTL (`AF p`):** There exists an infinite path where **heads** comes up forever (`heads, heads, heads, ...`)! Thus `AF p` is **FALSE**!
* **In PCTL ($\mathbb{P}_{=1}[\Diamond p]$):** What is the probability of flipping heads infinitely many times? $\lim_{n\to\infty} (1/2)^n = \mathbf{0}$! Therefore, the probability of eventually getting tails is $1 - 0 = \mathbf{1}$! Hence $\mathbb{P}_{=1}[\Diamond p]$ ("reaches $p$ almost surely") is **TRUE** even where `AF p` fails [13, 38]!

---

## 2. Step-by-Step Reachability Probability Calculation on a DTMC

Let us solve by hand a **4-state DTMC** representing a send protocol with **at most 2 attempts** (if both fail, it transitions to `fail`), where each transmission succeeds with probability **$0.8$** and drops with probability **$0.2$**:
* States: $S = \{ s_0\text{ (attempt 1)}, \; s_1\text{ (attempt 2)}, \; s_2\text{ (`done` / success)}, \; s_3\text{ (`fail`)} \}$.
* Transitions:
  * From $s_0$: goes to $s_2$ (`done`) with prob. $0.8$; goes to $s_1$ with prob. $0.2$.
  * From $s_1$: goes to $s_2$ (`done`) with prob. $0.8$; goes to $s_3$ (`fail`) with prob. $0.2$.
  * From $s_2$ and $s_3$: absorbing self-loops $s_2 \xrightarrow{1.0} s_2$ and $s_3 \xrightarrow{1.0} s_3$.

We want the exact probability $x_i = \mathbb{P}_{s_i}(\Diamond \, \text{done})$ of reaching $s_2$ starting from each state $s_i$:
1. **Terminal states (boundary conditions):**
   * Already at `done`: $x_2 = 1$.
   * Trapped in `fail` with no path to `done`: $x_3 = 0$.
2. **Linear equations for intermediate states** ($x_i = \sum_{s'} \mathbf{P}(s_i, s') \cdot x_{s'}$) [38]:
   * For $s_1$: $x_1 = 0.8 \cdot x_2 + 0.2 \cdot x_3 = 0.8(1) + 0.2(0) = \mathbf{0.80}$.
   * For $s_0$: $x_0 = 0.8 \cdot x_2 + 0.2 \cdot x_1 = 0.8(1) + 0.2(0.80) = 0.80 + 0.16 = \mathbf{0.96}$!
3. **PCTL Verification:**
   * Property $\mathbb{P}_{\ge 0.95}[\Diamond \text{done}]$ at $s_0$ is **TRUE** ($0.96 \ge 0.95$)!
   * Property $\mathbb{P}_{\ge 0.99}[\Diamond \text{done}]$ at $s_0$ is **FALSE** ($0.96 < 0.99$—that would require 3 attempts, giving $1 - 0.2^3 = 0.992$!).

---

## 3. How *Statistical Model Checking* (SMC) Works (Monte Carlo + SPRT)

When a system has $10^{12}$ states or uses non-exponential distributions (such as *uniform* or *Weibull*, breaking CTMCs), assembling the linear system above blows up memory [13]. **SMC** solves this by simulating trajectories one at a time (**$O(1)$ memory** in $|S|$!) [13]:

```mermaid
flowchart LR
    MOD["Purely Stochastic Model (DTMC / CTMC)"] -->|"Draws independent random trace i"| SIM["Monte Carlo Simulator (z_i ∈ {0, 1})"]
    SIM -->|"Accumulates successes d_m over m samples"| SPRT["Wald's Sequential Test SPRT (Ratio Λ_m)"]
    SPRT -->|"Indecision Region"| SIM
    SPRT -->|"Λ_m <= β/(1-α)"| H0["Accept H0: P(φ) >= p0"]
    SPRT -->|"Λ_m >= (1-β)/α"| H1["Accept H1: P(φ) <= p1"]
```

### 3.1 Numerical Example of Wald's Sequential Test (SPRT)

Suppose we want to test whether the delivery probability is at least $\theta = 0.90$ with indifference margin $\delta = 0.05$ (i.e., $H_0: p_0 = 0.95$ vs. $H_1: p_1 = 0.85$) and maximum error bounds $\alpha = 0.05$ (false negative) and $\beta = 0.05$ (false positive) [13]:
* **SPRT stopping thresholds:**
  * Lower threshold (accept $H_0$, system passes): $B = \frac{\beta}{1-\alpha} = \frac{0.05}{0.95} \approx \mathbf{0.0526}$.
  * Upper threshold (reject $H_0$, accept $H_1$): $A = \frac{1-\beta}{\alpha} = \frac{0.95}{0.05} = \mathbf{19.0}$.
* **Likelihood Ratio after $m$ runs with $d_m$ successes ($z_i = 1$):**
  $$\Lambda_m = \frac{p_1^{d_m} (1 - p_1)^{m - d_m}}{p_0^{d_m} (1 - p_0)^{m - d_m}} = \left(\frac{0.85}{0.95}\right)^{d_m} \left(\frac{0.15}{0.05}\right)^{m - d_m} \approx (0.8947)^{d_m} \cdot (3.0)^{m - d_m}$$
* **Simulating step by step:**
  * Suppose the first $m = 27$ simulations **all succeed** ($d_{27} = 27$, zero failures):
    $\Lambda_{27} = (0.8947)^{27} \approx 0.0496 \le 0.0526$!
  * SPRT **stops immediately at simulation 27** and accepts $H_0$ with controlled statistical confidence! Conversely, if 3 failures occur within the first 5 runs ($m=5, d_5=2$): $\Lambda_5 = (0.8947)^2 \cdot (3.0)^3 \approx 21.6 \ge 19.0$—the algorithm **stops after just 5 simulations** and rejects the property!

---

## 4. Critical Pitfalls

1. **Applying SMC to an MDP with Unresolved Nondeterminism:** If a model contains concurrent processes with no probability distribution over scheduler choices, a Monte Carlo simulator picks among scheduler actions uniformly at random, **hiding adversarial worst cases**! SMC requires purely stochastic (*closed*) models [13, 38].
2. **Testing Ultra-Rare Events ($p = 10^{-9}$) with Naive Monte Carlo:** If a failure happens once in 1 billion runs, you would need tens of billions of simulations just to observe it once. Use exact numerical checking or *importance sampling* techniques.
3. **Using Unbounded Properties in SMC:** Each Monte Carlo run must terminate in finite time to return $z_i \in \{0, 1\}$. Always evaluate time/step-bounded properties ($\Diamond^{\le T} \text{goal}$) or properties with almost-sure termination.

---

## 5. Conceptual Study Guide & Comparative Note (Week 20 — Part 3)

Explicitly respecting **documentary gap #2** regarding UPPAAL SMC [13, 38]:

1. **Mathematical Exercise (Baier & Katoen, Ch. 10):**
   * Re-solve the DTMC linear equations from Section 2 now allowing **unbounded retransmissions** ($s_0 \xrightarrow{0.8} \text{done}$, $s_0 \xrightarrow{0.2} s_0$), compute $\mathbb{P}_{s_0}(\Diamond \text{done})$, and compare with `AF done`.
2. **Final Stage 10 Comparative Note (Deliverable):**
   * Consolidate in a 1-page technical note a comparison among **exact UPPAAL (DBMs)** [12], **conservative hybridization for hybrid systems** [9], and **statistical model checking (SMC)** [13] across: (a) decidability, (b) type of guarantee (exact *soundness* vs. over-approximation vs. statistical $(\alpha, \beta)$), (c) nondeterminism, and (d) memory consumption.

---

## References

* **[4]** Formal verification - Department of Computer Science and Technology (University of Cambridge / John Harrison).
* **[9]** Reachability Analysis of Nonlinear Systems using Conservative Polynomialization and Non-Convex Sets.
* **[12]** UPPAAL Lec 02 1 Timed Automata - YouTube.
* **[13]** Principles of model checking - Semantic Scholar (Baier & Katoen).
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 10: *Probabilistic Systems*).

---

## Navigation

* **Top:** [Stage 10 Index](./README.md)
* **Previous:** [03 — Hybrid Automata & Conservative Hybridization](./03-hybrid-automata-and-conservatism.md)
* **Next Phase:** [Phase 4 — Stage 11: Semantic Approximation Theory & Abstract Domains →](../../phase-4/stage-11/README.md)
