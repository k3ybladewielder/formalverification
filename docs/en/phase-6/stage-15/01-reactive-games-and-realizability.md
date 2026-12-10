# 01 — Infinite Two-Player Games and Realizability

[Stage 15 Index](./README.md) | [Next: 02 — General LTL Complexity and Parity Games](./02-ltl-synthesis-complexity-and-parity-games.md)

---

Up to this point in the curriculum, every problem followed one fundamental question: *"Given a program or circuit I already wrote, does it satisfy the specification?"* This document inaugurates **Reactive Synthesis**, which inverts that logic [40]: instead of writing the controller manually and verifying it afterward, we write **only the mathematical rules of the contract** and ask the algorithm to **build the controller automatically**—or prove that no possible controller exists [7, 40]. We explain each concept from scratch, manually building a two-player game arena and demonstrating how unrealizability arises.

## Core Concepts and Terminology

### 1. Verification vs. Synthesis and Open vs. Closed Systems
* **Verification (*Model Checking* / Deductive Proof):** Traditional workflow where the engineer implements a concrete system $M$ and asks the verifier whether $M \models \varphi$ ("does this program I wrote satisfy the spec?") [1, 40].
* **Formal Synthesis (*Synthesis*):** Inverse workflow where the engineer provides only the specification $\varphi$ and asks: "generate a program or controller $M$ that satisfies $\varphi$ **by construction** (*correct-by-construction*), for all possible inputs!" [7, 40].
* **Closed System:** A system whose behavior evolves on its own from internal non-deterministic choices modeled inside a single state graph, without distinguishing who sends inputs and who responds (typical in basic *Model Checking*, Stage 7).
* **Open Reactive System:** A system that maintains continuous, potentially infinite interaction with an external world outside its control—such as a CPU bus arbiter, an intersection traffic light with sensors, or an elevator controller [40].
* **Variable Partition ($\mathcal{X} \uplus \mathcal{Y}$):** Disjoint split of the specification's Boolean variables ($AP = \mathcal{X} \uplus \mathcal{Y}$). The **Environment** controls the inputs $\vec{x} \in 2^{\mathcal{X}}$ (e.g., buttons pressed by clients) and the **System** controls the outputs $\vec{y} \in 2^{\mathcal{Y}}$ (e.g., green light turned on by the controller) [40].

### 2. Infinite Games, Arenas, and Strategies
* **Church's Problem (1957/1962):** Foundational problem formulated by logician Alonzo Church: given a logical specification over infinite sequences of inputs and outputs, is there an algorithm that decides whether a finite circuit exists capable of always beating the Environment—and automatically builds that circuit [40]?
* **Game Arena ($G = (V_0, V_1, E)$):** Mathematical board represented by a directed bipartite graph where vertices are partitioned into **Player 0 / Environment** vertices ($V_0$) and **Player 1 / System** vertices ($V_1$), connected by legal move edges $E$ [40, 57].
* **System Strategy ($f$) and Winning Strategy:** A strategy is an instruction manual $f : (2^{\mathcal{X}})^+ \to 2^{\mathcal{Y}}$ that, looking **only** at the past and current input history $\vec{x}_0, \vec{x}_1, \dots, \vec{x}_t$ (without guessing the future $\vec{x}_{t+1}$!), specifies which output $\vec{y}_t$ the System must emit. It is **winning** if the resulting infinite trace satisfies $\varphi$ against *any* infinite sequence of Environment moves [40].
* **Realizability vs. Synthesis vs. Satisfiability:**
  * **Satisfiability ($\text{SAT}$):** Asks whether there exists *at least one* cooperative scenario where System and Environment coordinate moves to satisfy $\varphi$.
  * **Realizability:** Decision problem (*Yes* or *No*) asking whether **there exists a causal winning strategy** $f$ for the System against a fully adversarial Environment [40].
  * **Synthesis:** Goes one step beyond realizability—when the answer is *Yes*, it actually extracts executable code or a finite-state machine implementing $f$ [40, 57].
* **Environment Counterstrategy:** When $\varphi$ is **unrealizable**, there exists a strategy $g$ for the Environment that corners any possible controller and forces a violation of $\varphi$—exposing hidden contradictions in the requirements [40, 56].

### 3. Extracted Machines: Mealy and Moore
* **Mealy Transducer:** Deterministic finite-state machine whose output depends on both the **current state and current input** ($\lambda : Q \times 2^{\mathcal{X}} \to 2^{\mathcal{Y}}$). Within the same clock cycle, the Environment presents $\vec{x}_t$ and the System reacts immediately with $\vec{y}_t$ [57].
* **Moore Machine:** Finite-state machine whose output depends **only on the current state** ($\lambda : Q \to 2^{\mathcal{Y}}$). The System emits $\vec{y}_t$ before seeing $\vec{x}_t$ (minimum 1-cycle response delay).

---

## 1. From Verification to Synthesis: Inverting the Workflow

To ground the practical difference between verifying and synthesizing, imagine designing an access arbiter for two CPU cores contending for a single memory bus:

1. **In Verification (Stages 4–11):** You write 150 lines of C, Verilog, or TLA+ implementing a queue or priority rotation. Then you run CBMC or NuSMV asking: *"Does this code $M$ of mine satisfy mutual exclusion and fairness?"* If there is a subtle corner-case bug, you get a counterexample, edit the code by hand, and verify everything again.
2. **In Reactive Synthesis (Stage 15):** You **do not write the arbiter's code** [40]. You write only the desired rules in temporal logic ($\varphi$: "never grant to both at the same time; every active request must receive a grant") and run a synthesizer. If the rules are consistent against an adversarial Environment, the synthesizer **returns the ready-to-use, mathematically proven state machine for the arbiter** [40, 57].

Mathematically, we compare the two problems with the formulas:

$$\text{Verification:} \quad M \models \varphi \qquad \text{vs.} \qquad \text{Synthesis:} \quad \exists M.\; \bigl(M \text{ causal} \land \forall \vec{x} \in (2^{\mathcal{X}})^\omega.\; \text{play}(M, \vec{x}) \models \varphi\bigr)$$

**How to read this in plain English:**
* **Verification:** *"Given this concrete system $M$ I already built, does it obey the rule $\varphi$?"*
* **Synthesis:** *"Does there exist some causal machine $M$ such that, for absolutely any infinite sequence of inputs $\vec{x}$ that the Environment sends in the future, the resulting execution $\text{play}(M, \vec{x})$ obeys $\varphi$?"* [40]
* **Concrete example:** If $\varphi$ states *"when the `req` button is pressed, the `ack` light must turn on in the same cycle or the next one"*, verification checks pre-existing wiring; synthesis invents the circuit states and transitions that guarantee that response for every infinite sequence of `req` presses.

---

## 2. The Infinite Turn-Based Game and Causality

In a reactive system, the game never ends after a single computation; it runs in an infinite loop of turns in discrete time $t = 0, 1, 2, \dots$ [40]:

```mermaid
flowchart TD
    Start(["Game Start (t = 0)"]) --> Env["Environment Turn (V_0): chooses input x_t in 2^X"]
    Env --> Sys["System Turn (V_1): chooses output y_t = f(x_0..x_t) in 2^Y"]
    Sys --> Emit["Record pair (x_t, y_t) in infinite trace pi"]
    Emit --> Next["Advance to step t + 1"]
    Next --> Env
    Emit -.->|"Evaluates entire infinite trace pi"| Cond{"Does pi satisfy phi?"}
    Cond -->|"For ALL infinite x_0 x_1 ..."| WinSys["System Wins (Winning Strategy f -> Mealy Transducer)"]
    Cond -->|"Environment counterstrategy g exists"| WinEnv["Environment Wins (Unrealizable Specification)"]
```

Formally, the realizability condition for a specification $\varphi$ is written as a game with strict quantifier alternation [40]:

$$\exists f : (2^{\mathcal{X}})^+ \to 2^{\mathcal{Y}} \;\; \forall \vec{x}_0 \vec{x}_1 \vec{x}_2 \dots \in (2^{\mathcal{X}})^\omega. \quad (\vec{x}_0 \cup f(\vec{x}_0))(\vec{x}_1 \cup f(\vec{x}_0\vec{x}_1))\dots \models \varphi$$

**How to read this in plain English:**
*"There exists a choice function $f$ that looks only at the input history up to time $t$ ($\vec{x}_0 \dots \vec{x}_t$), such that for every infinite future sequence $\vec{x}_0 \vec{x}_1 \dots$ the Environment might pick to sabotage the system, the combined sequence of inputs and responses $\vec{y}_t = f(\vec{x}_0 \dots \vec{x}_t)$ satisfies the formula $\varphi$."*

**Concrete causality example (Mealy vs. Impossible Oracle):**
Suppose an inexperienced engineer writes a spec with input `req` ($\mathcal{X}$) and output `ack` ($\mathcal{Y}$):

$$\varphi_{\text{oracle}} \equiv \Box\bigl(\text{ack} \leftrightarrow X\,\text{req}\bigr)$$

**How to read this in plain English:** *"In every cycle $t$, the output `ack` now must be true if and only if the input `req` will become true in the next cycle ($t+1$)."*

1. **Is it satisfiable ($\text{SAT}$)?** **Yes!** If Environment and System are friends and agree before the game: *"let's keep `req = false` and `ack = false` forever"*, that single trace satisfies $\varphi_{\text{oracle}}$.
2. **Is it realizable in an open game?** **No!** At step $t=0$, it is the System's turn to emit `ack_0`, but the Environment has not chosen `req_1` yet. If strategy $f$ emits `ack_0 = true`, the Environment picks `req_1 = false` in the next step and wins immediately. If $f$ emits `ack_0 = false`, the Environment picks `req_1 = true` and also wins! No causal machine wins [40].

| Criterion | Satisfiability ($\text{SAT}$) | Realizability (Synthesis) |
| :--- | :--- | :--- |
| **Role of Environment ($\mathcal{X}$)** | Cooperative (only *one* good trace needs to exist) | Adversarial (universally quantified $\forall$) |
| **Causality** | Not required (may depend on the future) | Strict ($\vec{y}_t$ only sees $\vec{x}_0 \dots \vec{x}_t$) |
| **Complexity (LTL)** | **PSPACE-complete** | **2EXPTIME-complete** [40, 57] |
| **Meaning of Failure** | "Self-contradictory rules even with help" | "Rules impossible to guarantee against an adversary" [40] |

---

## 3. Step-by-Step Worked Example: Building a Game Arena and the Attractor Set

Let's move beyond abstraction and build **from scratch** a small two-player game arena for a **simplified 2-client access arbiter/controller** (or simple barrier gate), seeing exactly how the algorithm solves the game and how a contradiction creates a winning Environment counterstrategy.

### 3.1 Scenario A (Realizable): 1-Button Safe Gate / Arbiter

Consider a safe door controller with:
* **Environment Input ($\mathcal{X}$):** `req` $\in \{0, 1\}$ (open request button).
* **System Output ($\mathcal{Y}$):** `open` $\in \{0, 1\}$ (door actuator).
* **Safety + Immediate Response Rule:**
  1. If the button is off (`req = 0`), the door **cannot** open (`open = 0`), preventing accidental opening.
  2. If the button is pressed (`req = 1`), the system **must** open (`open = 1`) or maintain a consistent rule without violating safety. Let us require:
     $$\varphi_{\text{seg}} \equiv \Box\bigl((\neg \text{req} \rightarrow \neg \text{open}) \land (\text{req} \rightarrow \text{open})\bigr)$$

We build the **explicit arena** from 1 base state $q_0$:
1. In $q_0 \in V_0$ (Environment's turn), the Environment has 2 possible moves:
   * Choose `req = 0`, leading to decision vertex $v_{\text{req}=0} \in V_1$.
   * Choose `req = 1`, leading to decision vertex $v_{\text{req}=1} \in V_1$.
2. At vertices $V_1$ (System's turn), the System chooses `open = 0` or `open = 1`:
   * From $v_{\text{req}=0}$: choosing `open = 0` returns to $q_0$ (valid!); choosing `open = 1` falls into error vertex `ERR` (Environment trap, where the System loses).
   * From $v_{\text{req}=1}$: choosing `open = 1` returns to $q_0$ (valid!); choosing `open = 0` falls into `ERR`.

**How does the algorithm find the winning region using Attractors?**
In safety games, we first compute the states from which the **Environment (Player 0)** can force entry into the error set $U_0 = \{\text{ERR}\}$—that is, the **Environment's attractor set** $\text{Attr}_0(\{\text{ERR}\})$ [57]:
* **Step 0:** $A^{(0)} = \{\text{ERR}\}$.
* **Step 1:** Which vertices can be forced into $A^{(0)}$ in 1 move?
  * For $v \in V_0$ (Environment plays): there only needs to **exist** one edge into $A^{(0)}$. At $q_0$, both edges go to $v_{\text{req}=0}$ and $v_{\text{req}=1}$ (neither goes directly to `ERR`). Thus $q_0 \notin A^{(1)}$.
  * For $v \in V_1$ (System plays): the Environment only forces moving to $A^{(0)}$ if **all** outgoing edges of the System lead to $A^{(0)}$. At $v_{\text{req}=0}$, the edge `open = 0` escapes to $q_0$; at $v_{\text{req}=1}$, the edge `open = 1` escapes to $q_0$. Thus neither enters $A^{(1)}$.
* **Fixed Point Reached:** $A^{(1)} = A^{(0)} = \{\text{ERR}\}$.

Therefore, the **System's winning region** is the complement $W_1 = V \setminus \text{Attr}_0(\{\text{ERR}\}) = \{q_0, v_{\text{req}=0}, v_{\text{req}=1}\}$! The winning strategy directly extracts the edges that **do not** enter $\text{Attr}_0$:
* At $v_{\text{req}=0} \implies \text{open} = 0$; at $v_{\text{req}=1} \implies \text{open} = 1$.

### 3.2 Scenario B (Unrealizable!): Adding a Subtle Temporal Contradiction

Now imagine that, on the same controller, the architect adds a realistic physical actuator constraint: *"Once the door is open, it cannot close instantaneously—if `open` was 1 in the previous cycle, it must remain 1 in the current cycle"*:

$$\varphi_{\text{conflict}} \equiv \Box(\neg \text{req} \rightarrow \neg \text{open}) \;\land\; \Box\bigl(\text{req} \rightarrow \text{open}\bigr) \;\land\; \Box\bigl(\text{open} \rightarrow X\,\text{open}\bigr)$$

**How to read this in plain English:** *"Whenever there is no request, the door must be closed; whenever there is a request, it must be open; and if the door opened now, it must remain open in the next cycle."*

See what happens in the arena with extended state $(q_{\text{prev\_open}})$ starting from $q_0$ (`prev_open = 0`):
1. **Round 1 ($t=0$):** The Environment chooses `req = 1` (moves to $v_{0, \text{req}=1} \in V_1$). To avoid falling into `ERR` via $\text{req} \rightarrow \text{open}$, the System is forced to choose `open = 1`, advancing to state $q_1$ (`prev_open = 1`).
2. **Round 2 ($t=1$, at $q_1 \in V_0$):** Now the Environment chooses `req = 0`, moving to $v_{1, \text{req}=0} \in V_1$!
   * If the System chooses `open = 0`, it violates $\text{open} \rightarrow X\,\text{open}$ $\implies$ goes to `ERR`!
   * If the System chooses `open = 1`, it violates $\neg \text{req} \rightarrow \neg \text{open}$ $\implies$ goes to `ERR`!

Now we recompute the **Environment Attractor $\text{Attr}_0(\{\text{ERR}\})$** step by step:
* **Step 0:** $A^{(0)} = \{\text{ERR}\}$.
* **Step 1:** At $v_{1, \text{req}=0} \in V_1$, **all** choices (`open = 0` and `open = 1`) lead to `ERR`. Thus $v_{1, \text{req}=0} \in A^{(1)}$.
* **Step 2:** At $q_1 \in V_0$ (Environment's turn), there **exists** a move (`req = 0`) leading to $v_{1, \text{req}=0} \in A^{(1)}$. Since the Environment controls $q_1$, it picks that edge! Thus $q_1 \in A^{(2)}$.
* **Step 3:** At $v_{0, \text{req}=1} \in V_1$, the only move that did not immediately fall into `ERR` (`open = 1`) leads to $q_1 \in A^{(2)}$. Thus **all** choices at $v_{0, \text{req}=1}$ lead to $A^{(2)}$, so $v_{0, \text{req}=1} \in A^{(3)}$.
* **Step 4:** At $q_0 \in V_0$ (initial state!), there **exists** an Environment move (`req = 1`) leading to $v_{0, \text{req}=1} \in A^{(3)}$. Thus **$q_0 \in A^{(4)} = \text{Attr}_0(\{\text{ERR}\})$**!

The initial state $q_0$ fell into the Environment's attractor! The specification is **unrealizable**, and the attractor computation itself automatically delivered the **winning Environment counterstrategy** [40, 56]:
> *Environment counterstrategy $g$:* in cycle $t=0$, send `req = 1`; in cycle $t=1$, immediately drop to `req = 0`. The System is mathematically cornered before a single line of code even exists!

---

## 4. Mealy Transducer vs. Moore Machine During Extraction

When the initial state remains outside the System's losing region, the synthesizer extracts a finite-state machine implementing the winning strategy $f$ [40, 57]. The two main conventions differ in when the input $\vec{x}_t$ is read:

| Property | Mealy Transducer ($\lambda : Q \times 2^{\mathcal{X}} \to 2^{\mathcal{Y}}$) | Moore Machine ($\lambda : Q \to 2^{\mathcal{Y}}$) |
| :--- | :--- | :--- |
| **Order in Cycle $t$** | Environment picks $\vec{x}_t$ first $\to$ System reacts with $\vec{y}_t$ in the same cycle | System emits $\vec{y}_t$ first $\to$ Environment picks $\vec{x}_t$ |
| **Expressive Power** | Stronger: can respond in the same cycle to $\vec{x}_t$ (e.g., $\Box(r \rightarrow g)$) | Requires a 1-cycle delay (can only guarantee $\Box(r \rightarrow X\, g)$) |
| **Hardware Risk** | Can create combinational loops if two Mealy modules are wired without a register | Free of combinational loops (registered output) |

Consider the simple specification $\varphi_3 \equiv \Box(r \rightarrow (g \lor X\,g))$ ("whenever there is a request `r`, grant `g` now or in the next cycle") with $\mathcal{X}=\{r\}$ and $\mathcal{Y}=\{g\}$:
* In a **1-state Mealy transducer** $q_0$, the combinational function $g = r$ suffices: upon receiving $r=1$, it immediately responds $g=1$ and stays in $q_0$; upon receiving $r=0$, it responds $g=0$ and stays in $q_0$.
* In a **Moore machine**, since $g$ depends only on the state before seeing $r$, it needs **2 states**: $q_{\text{idle}}$ (output $g=0$; if $r=1$ transition to $q_{\text{grant}}$) and $q_{\text{grant}}$ (output $g=1$; if $r=0$ return to $q_{\text{idle}}$, if $r=1$ stay in $q_{\text{grant}}$).

```mermaid
stateDiagram-v2
    direction LR
    [*] --> q_idle
    q_idle --> q_grant: "r = 1 (emits g = 0 in current cycle)"
    q_idle --> q_idle: "r = 0 (emits g = 0)"
    q_grant --> q_grant: "r = 1 (emits g = 1 in current cycle)"
    q_grant --> q_idle: "r = 0 (emits g = 1 to serve previous request)"
```

Observe step by step in the table below how the 2-state **Moore Machine** satisfies $\varphi_3 \equiv \Box(r \rightarrow (g \lor X\,g))$ even without knowing the future value of `r`:

| Cycle $t$ | Current State | Moore Output ($g_t$) | Environment Input ($r_t$) | Next State | Check $r_t \rightarrow (g_t \lor g_{t+1})$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$t = 0$** | $q_{\text{idle}}$ | $g_0 = 0$ | $r_0 = 1$ (request!) | $q_{\text{grant}}$ | $g_0 = 0$, but in the next cycle $g_1$ will be $1$! |
| **$t = 1$** | $q_{\text{grant}}$ | $g_1 = 1$ | $r_1 = 0$ | $q_{\text{idle}}$ | Request from $t=0$ served by $X\,g$; at $t=1$ no request |
| **$t = 2$** | $q_{\text{idle}}$ | $g_2 = 0$ | $r_2 = 1$ (request!) | $q_{\text{grant}}$ | $g_2 = 0$, next cycle $g_3$ will be $1$! |
| **$t = 3$** | $q_{\text{grant}}$ | $g_3 = 1$ | $r_3 = 1$ (new request!) | $q_{\text{grant}}$ | Serves $r_2$ and already answers $r_3$ with $g_3 = 1$! |

---

## 5. Engineering Payoff and Week 29 Exercises

In critical systems engineering, the biggest win of reactive synthesis is not just generating code, but **finding impossible or incomplete requirements during the specification phase** [40, 56]. When a spec fails, the Environment counterstrategy reveals which physical or protocol assumption was left unstated (for instance, in Scenario B, the missing assumption was $\Box(\text{open} \rightarrow X\,\text{req})$ or that the request stays active while the door is open).

### Preparatory Exercises
1. **Classification (Satisfiability vs. Realizability):** For $\mathcal{X} = \{r\}$ and $\mathcal{Y} = \{g\}$, classify each formula below as *unsatisfiable*, *satisfiable but unrealizable*, or *realizable*, justifying with a trace or counterstrategy:
   * $\varphi_1 \equiv \Box(r \rightarrow \Diamond g) \land \Box \neg g$
   * $\varphi_2 \equiv \Box(g \leftrightarrow X\, r)$
   * $\varphi_3 \equiv \Box(r \rightarrow (g \lor X\, g))$
2. **Attractor Calculation:** In Scenario B of Section 3.2, add the Environment assumption *"if `open` is on right now, `req` cannot turn off in the next cycle"* ($\Box(\text{open} \rightarrow X\,\text{req})$). Redraw the transitions from $q_1$ and show that $q_0$ leaves $\text{Attr}_0(\{\text{ERR}\})$.

> [!TIP]
> **Quick Answer Key (Exercise 1):**
> * $\varphi_1$: **Satisfiable** (cooperative choice $r=0, g=0$ always), yet **Unrealizable** (Environment counterstrategy: sending $r_0 = 1$ forces $\Diamond g$, which clashes with $\Box \neg g$).
> * $\varphi_2$: **Satisfiable** ($r=0, g=0$ always), yet **Unrealizable** (requires predicting $r_{t+1}$ at cycle $t$).
> * $\varphi_3$: **Realizable** (implemented by both the 1-state Mealy transducer and the 2-state Moore machine above).

---

## References

* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[8]** *GR(1) synthesis for LTL specification patterns* — [SciSpace](https://scispace.com/pdf/gr-1-synthesis-for-ltl-specification-patterns-1r7liy8k96.pdf)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[55]** *GR(1) Reactive Synthesis* — [Emergent Mind](https://www.emergentmind.com/topics/generalized-reactivity-of-rank-1-gr-1)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)
* **[57]** *Practical Synthesis of Reactive Systems from LTL Specifications via Parity Games* — [arXiv:1903.12576](https://arxiv.org/abs/1903.12576)

---

## Navigation

* **Up:** [Stage 15: Reactive Synthesis](./README.md)
* **Next:** [02 — General LTL Complexity (2EXPTIME) and Parity Games](./02-ltl-synthesis-complexity-and-parity-games.md)
