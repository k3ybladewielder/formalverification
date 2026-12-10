# 03 — GR(1) Fragment, $\mu$-Calculus, and Spectra Specifications

[Stage 15 Index](./README.md) | [Previous: 02 — General LTL Complexity and Parity Games](./02-ltl-synthesis-complexity-and-parity-games.md) | [Next: 04 — Modern General LTL Synthesis in Strix (Owl) and TSL](./04-strix-owl-and-tsl.md)

---

In the previous module we saw that synthesizing an arbitrary LTL formula costs **2EXPTIME** due to Safra determinization [40, 57]. In 2006, Nir Piterman, Amir Pnueli, and Yaniv Sa'ar discovered an extraordinary sweet spot: the **GR(1)** (*Generalized Reactivity of Rank 1*) fragment [40, 55]. By organizing the specification into a disciplined ***assume-guarantee* contract** ($\varphi^E \rightarrow \varphi^S$), GR(1) **completely eliminates Safra determinization** and solves the game symbolically in **$\mu$-calculus** in only **$O(mn|S|^2)$** steps—making it practical to synthesize real controllers in **Spectra** [40, 55, 56].

## Core Concepts and Terminology

### 1. *Assume-Guarantee* Contract and GR(1) Anatomy
* ***Assume-Guarantee* Contract ($\varphi^E \rightarrow \varphi^S$):** Logical structure separating what we require from the **Environment** (assumptions $\varphi^E$, `asm` in Spectra) from what we promise to deliver in the **System** (guarantees $\varphi^S$, `gar` in Spectra). The System is only obligated to satisfy $\varphi^S$ **if** the Environment respects $\varphi^E$ [40, 55].
* **Initial Conditions ($\theta^E, \theta^S$):** Boolean formulas without temporal operators restricting the allowed values at initial time $t = 0$ (`ini` in Spectra) [40, 55].
* **Safety / Transition Invariants ($\Box \rho^E, \Box \rho^S$):** Rules holding in every cycle relating the current state to the next state (`next(...)`), determining which moves are legal at each step (`alw` in Spectra) [40, 55].
* **Fairness / Recurrent *Liveness* Goals ($\Box\Diamond A_i, \Box\Diamond G_j$):** Conditions that must be satisfied **infinitely often** along an execution—$A_1, \dots, A_m$ by the Environment and $G_1, \dots, G_n$ by the System (`alwEv` in Spectra) [40, 55].

### 2. *Mu-Calculus* ($\mu$-Calculus) and Monitors
* **$\mu$-Calculus ($\mu Z$ and $\nu Z$):** Language for computing state sets by successive iterations until stabilization (fixed points) [40, 55]:
  * **Least Fixed Point ($\mu Z.\, F(Z)$):** Starts from the **empty** set ($Z_0 = \emptyset$) and adds states that reach the target in $1, 2, 3, \dots$ finite steps. Captures **reachability / finite progress**.
  * **Greatest Fixed Point ($\nu Z.\, F(Z)$):** Starts from **all** states ($Z_0 = S$) and prunes bad states until only the region where the System can remain indefinitely survives. Captures **invariance / infinite safety**.
* **Controllable Predecessor ($\text{CPre}(Z)$):** Set of current states from which the System has an output move $\vec{y}'$ (respecting $\rho^S$) capable of guaranteeing that the next state lands inside $Z$, **for any** legal Environment input $\vec{x}'$ (respecting $\rho^E$).
* **Deterministic Observers (Dwyer et al. Patterns):** Auxiliary state variables that remember past events (e.g., *"has a `req` arrived without an `ack` yet?"*) to translate rich LTL patterns from Dwyer et al.'s 55 industrial patterns into pure GR(1) form [8, 53].
* **Unrealizable Core:** Minimal subset of conflicting `gar` guarantees that renders the specification impossible to satisfy, automatically isolated by **Spectra** for debugging [56].

---

## 1. Dissecting Every Piece of a GR(1) Specification

In GR(1), a specification over state space $S = 2^{\mathcal{X} \cup \mathcal{Y}}$ always has two symmetric halves connected by implication [40, 55]:

$$\varphi = \varphi^E \rightarrow \varphi^S$$

where each half consists of three fixed layers:

$$\varphi^E \triangleq \theta^E \land \Box \rho^E \land \bigwedge_{i=1}^{m} \Box \Diamond A_i \qquad\qquad \varphi^S \triangleq \theta^S \land \Box \rho^S \land \bigwedge_{j=1}^{n} \Box \Diamond G_j$$

**How to read this in plain English:**
*"If at the start ($t=0$) the Environment begins in a valid state $\theta^E$, if at every step it respects transition rules $\rho^E$, and if over time it visits all its fairness conditions $A_1, \dots, A_m$ infinitely often, **then** the System will start in $\theta^S$, always obey its transitions $\rho^S$, and visit all its goals $G_1, \dots, G_n$ infinitely often."* [40, 55]

**Concrete example (2-Client Arbiter):**
* $\theta^E$: `req0 = 0 & req1 = 0` ("initially no client is requesting the bus").
* $\theta^S$: `gnt0 = 0 & gnt1 = 0` ("initially no grant is active").
* $\Box \rho^E$: $\Box\bigl((\text{req}_0 \land \neg \text{gnt}_0) \rightarrow X\,\text{req}_0\bigr)$ ("a client that requested and was not served keeps its request in the next cycle").
* $\Box \rho^S$: $\Box\neg(\text{gnt}_0 \land \text{gnt}_1)$ ("the arbiter never grants both clients in the same cycle").
* $\Box \Diamond A_1$: $\Box\Diamond(\neg \text{req}_0 \lor \text{gnt}_0)$ or $\Box\Diamond(\text{env\_ready})$ ("the Environment does not permanently block certain conditions").
* $\Box \Diamond G_1, \Box\Diamond G_2$: $\Box\Diamond(\text{req}_0 \rightarrow \text{gnt}_0)$ and $\Box\Diamond(\text{req}_1 \rightarrow \text{gnt}_1)$ ("every requesting client is granted infinitely often").

> [!WARNING]
> **Vacuous Satisfaction Trap:** In classical logic, an implication $F \rightarrow G$ is **true** whenever $F$ is false! Therefore, if the System finds a clever way to *prevent* the Environment from fulfilling $\theta^E$ or $\rho^E$, or if the Environment can violate $\Box\Diamond A_i$ on its own, the System wins "vacuously" without doing useful work [40, 56]. That is why strict game semantics forbid the System from blocking $\rho^E$ (the game requires the System to win the safety block by maintaining $\theta^S \land \Box\rho^S$ as long as the Environment maintains $\theta^E \land \Box\rho^E$), and the engineer must check that assumptions $A_i$ are not impossible to satisfy!

---

## 2. Understanding $\mu$-Calculus and the $O(mn|S|^2)$ Algorithm

Before looking at the full GR(1) formula, let's see from scratch how $\text{CPre}$, $\mu$, and $\nu$ operate on a finite state set $S = \{s_0, s_1, s_2\}$:

* **$\text{CPre}(Z)$ in practice:** Suppose $Z = \{s_2\}$. To test whether $s_1 \in \text{CPre}(Z)$, we ask: *"If we are in $s_1$, does there exist some System output $\vec{y}'$ such that, for all legal Environment inputs $\vec{x}'$, the next state lands in $\{s_2\}$?"* If yes, $s_1 \in \text{CPre}(Z)$.
* **How $\mu Y$ iterates (bottom-up):** We start with $Y_0 = \emptyset$ and repeat $Y_{k+1} = T \cup \text{CPre}(Y_k)$ until $Y_{k+1} = Y_k$. States in $Y_1$ reach $T$ in $\le 1$ step; states in $Y_2$ reach $T$ in $\le 2$ steps; since there are at most $|S|$ states, it stabilizes in at most $|S|$ steps!
* **How $\nu Z$ iterates (top-down):** We start with $Z_0 = S$ (all states) and prune bad states using $Z_{k+1} = \text{Cond}(Z_k)$. Whoever survives at the fixed point never loses the invariant forever!

### The Three-Alternation GR(1) Formula

Without going through Safra determinization or generic parity games, Piterman, Pnueli, and Sa'ar showed that the entire winning region $W$ of a GR(1) game is given directly by the $\mu$-calculus formula [40, 55]:

$$W = \nu Z. \bigwedge_{j=1}^{n} \mu Y. \left( \bigvee_{i=1}^{m} \nu X. \Bigl( \bigl(G_j \land \text{CPre}(Z)\bigr) \;\lor\; \text{CPre}(Y) \;\lor\; \bigl(\neg A_i \land \text{CPre}(X)\bigr) \Bigr) \right)$$

**How to read this in plain English (from outside in):**
1. **$\nu Z$ (Outer Layer — Infinite Cycle):** *"Remain inside a safe set of states $Z$ from which the System can satisfy **all** goals $G_1, G_2, \dots, G_n$ in round-robin order and still land back inside $Z$ to restart the cycle forever."*
2. **$\mu Y$ (Middle Layer — Reaching $G_j$):** *"For the current goal $G_j$, find the states from which the System reaches, in finitely many steps, the target $(G_j \land \text{CPre}(Z))$—that is, hits $G_j$ and drops back into the winning region $Z$ to move on to the next goal $G_{j+1}$."*
3. **$\nu X$ (Inner Layer — Winning by Environment Default):** *"Is there any other way for the System to win without ever reaching $G_j$? Yes: if the System can force the game to stay forever inside a set $X$ where **some Environment assumption $A_i$ stays permanently false** ($\neg A_i$). In that case, the Environment violated $\Box\Diamond A_i$ and the contract $\varphi^E \rightarrow \varphi^S$ awards victory to the System!"* [40, 55]

**Why is the complexity $O(mn|S|^2)$?**
* The outer conjunction $\bigwedge_{j=1}^n$ loops over the $n$ goals ($n$ iterations);
* Each $\nu Z$, $\mu Y$, and $\nu X$ iterates at most $|S|$ times over the state space; however, because the values of $\nu X$ can be reused monotonically and the effective nesting of re-evaluations between $\nu Z$ (size $\le |S|$) and $\mu Y$ (size $\le |S|$) for each pair $(i, j)$ is bounded, the total number of symbolic calls to $\text{CPre}$ (computed rapidly over **ROBDDs**, without enumerating states!) is bounded by **$O(mn|S|^2)$** [40, 55].
* Moreover, the extracted strategy is a simple counter from $1$ to $n$ (*which goal $G_j$ am I pursuing right now?*), avoiding any Safra tree!

### Miniature 3-State Numeric Example of $\mu Y$ and $\nu Z$

Suppose a tiny system has $S = \{s_0, s_1, s_2\}$, no extra assumptions ($A_1 = \top$), one goal $G_1 = \{s_2\}$, and controllable transitions where: from $s_2$ the System can return to $s_0$; from $s_1$ the System forces going to $s_2$ in 1 step; from $s_0$ the System can go to $s_1$ (here $s_0$ forces $s_1$).
* **Iteration of $\mu Y$ (starting from $Z_0 = \{s_0, s_1, s_2\}$):**
  1. $Y_0 = \emptyset$;
  2. $Y_1$: states in $G_1 \cap \text{CPre}(Z_0) = \{s_2\}$ (since from $s_2$ we move to $s_0 \in Z_0$);
  3. $Y_2$: adds $\text{CPre}(Y_1) = \{s_1\}$, so $Y_2 = \{s_1, s_2\}$;
  4. $Y_3$: adds $\text{CPre}(Y_2) = \{s_0\}$, so $Y_3 = \{s_0, s_1, s_2\}$ (stabilized in 3 steps!).
* If there were a "trap" state $s_{\text{dead}}$ from which the System can never reach $G_1$, it would never enter $Y$, would be pruned from $Z_1$ in the outer $\nu Z$ iteration, and $\mu Y$ would re-run over $Z_1$ until $Z$ stabilizes!

---

## 3. Encoding Dwyer et al. Patterns in GR(1) via Observers

A common criticism of GR(1) is: *"But my guarantees talk about things like 'after a request `req`, no failure ever occurs before `ack`', and that is not in $\Box\Diamond G_j$ form!"*
In industrial practice, nearly all of **Dwyer et al.'s 55 LTL specification patterns** can be automatically translated into GR(1) by adding **auxiliary deterministic observer variables** (small 1- or 2-bit monitors) inside $\theta^S$ and $\rho^S$ [8, 53].

**Step-by-step example: Translating Bounded/Obligatory Response ("Every `req` must eventually produce `ack`")**
In pure LTL, we write $\Box(\text{req} \rightarrow \Diamond \text{ack})$. Because $\Diamond\text{ack}$ is nested inside $\Box$, this formula is *not* syntactically in $\Box\Diamond G_j$ form. How do we solve it with an auxiliary Boolean observer `pend` ("there is a pending request")?
1. **Initial state ($\theta^S$):** `pend = req & !ack` (if it already started with an unanswered request, it stays pending).
2. **Deterministic monitor transition ($\rho^S$):**
   $$\text{next}(\text{pend}) \leftrightarrow \bigl(\text{next}(\text{req}) \lor (\text{pend} \land \neg \text{ack})\bigr) \land \neg \text{next}(\text{ack})$$
   *(If there was an unanswered pending request or a new request arrived in the next step, and the next step did not respond with `ack`, then `pend` remains true).*
3. **Pure fairness goal ($\Box\Diamond G_j$):** $\Box\Diamond(\neg \text{pend})$!

**Why does it work?** If `pend` becomes true at some step, it only returns to false when `ack` occurs! Requiring $\neg\text{pend}$ to hold *infinitely often* ($\Box\Diamond \neg\text{pend}$) guarantees that no request remains pending forever! **Spectra** implements these patterns natively via constructs like `pRespondsToS` and `PREV(...)` [53, 56].

The table below shows the `pend` observer in action across 4 concrete cycles:

| Cycle $t$ | Input (`req`) | Output (`ack`) | Monitor State (`pend`) | Explanation |
| :--- | :--- | :--- | :--- | :--- |
| **$t = 0$** | `1` | `0` | **`1`** (`req & !ack`) | Request arrived and has not been served yet |
| **$t = 1$** | `0` | `0` | **`1`** (`pend & !ack`) | Even with `req = 0`, `pend` remembers the obligation! |
| **$t = 2$** | `0` | `1` | **`0`** (`!next(ack)` fails) | System replied `ack = 1`; obligation cleared (`!pend`)! |
| **$t = 3$** | `1` | `1` | **`0`** (served immediately) | Request served in the same cycle (`ack = 1`) $\implies$ no pending debt |

---

## 4. Hands-On Lab in Spectra (`Arbiter2.spectra`)

The **Spectra** tool [56] uses intuitive blocks: `env` (inputs $\mathcal{X}$), `sys` (outputs $\mathcal{Y}$), `asm ini`/`asm alw`/`asm alwEv` (assumptions $\theta^E, \rho^E, A_i$), and `gar ini`/`gar alw`/`gar alwEv` (guarantees $\theta^S, \rho^S, G_j$).

```mermaid
flowchart TD
    Write["Write .spectra (env, sys, asm, gar)"] --> Check["Spectra: mu-Calculus Fixed Points (O(mn|S|^2) via BDDs)"]
    Check -->|"Realizable"| Synth["Synthesize Mealy Controller (BDD / Java / C)"]
    Check -->|"Unrealizable"| Core["Extract Unrealizable Core"]
    Core --> Contra["Generate Concrete Environment Counterstrategy"]
    Contra --> Fix["Adjust Assumptions (asm) or Fix Guarantees (gar)"]
    Fix --> Check
```

### Specification 1: Realizable Resource Arbiter (`Arbiter2.spectra`)

```text
spec Arbiter2

// Variables controlled by the Environment (clients)
env boolean req0;
env boolean req1;

// Variables controlled by the System (arbiter)
sys boolean gnt0;
sys boolean gnt1;

// System initial condition (theta^S): no grant in cycle 0
gar ini !gnt0 & !gnt1;

// Safety 1 (rho^S): strict mutual exclusion (never grant both at once)
gar alw !(gnt0 & gnt1);

// Safety 2 (rho^S): only grant to a client that is actually requesting
gar alw gnt0 -> req0;
gar alw gnt1 -> req1;

// Fairness / Liveness (G_1 and G_2): every request is eventually served
// (or the client stops requesting)
gar alwEv req0 -> gnt0;
gar alwEv req1 -> gnt1;
```

**Step-by-step analysis:**
* This file is **realizable**: if client 0 requests (`req0 = true`) and client 1 also requests (`req1 = true`), the arbiter alternates the grant (`gnt0 = true` on even steps, `gnt1 = true` on odd steps), respecting mutual exclusion and visiting both `req0 -> gnt0` and `req1 -> gnt1` infinitely often!

### Specification 2: Triggering Unrealizability, Reading the Core, and Fixing It

Now add a realistic bus requirement: *"when a grant begins, the client needs at least 2 consecutive cycles of access (`gnt0` must stay high in the next cycle)"*:

```text
// Added rule that triggers UNREALIZABILITY:
gar alw (gnt0 & !PREV(gnt0)) -> next(gnt0);
```

When running the realizability and *unrealizable core* check in **Spectra** (`spectra-tutorial` via CLI or Eclipse IDE [56]):
1. **Verdict:** `Result: Specification is UNREALIZABLE`.
2. **Unrealizable Core:** Spectra highlights the exact minimal conflicting set of rules:
   * `gar alw gnt0 -> req0;`
   * `gar alw (gnt0 & !PREV(gnt0)) -> next(gnt0);`
3. **Extracted Environment Counterstrategy:**
   * Step $t=0$: Environment sends `req0 = true`. System may wait or grant; to satisfy `alwEv req0 -> gnt0`, eventually the System must respond `gnt0 = true` (with `PREV(gnt0) = false`).
   * Step $t+1$: As soon as the System raises `gnt0 = true`, the Environment maliciously drops `req0 = false`!
   * Fatal conflict: the duration rule requires `next(gnt0) = true`, whereas `gnt0 -> req0` forbids `gnt0 = true` when `req0 = false`!
4. **Fix (*Assume-Guarantee*):** We make the expected client protocol explicit as an **Environment assumption** (`asm`):
   ```text
   // Assumption: if a client just started receiving access,
   // it does not abort the request before completing the minimum cycle:
   asm alw (gnt0 & !PREV(gnt0)) -> next(req0);
   ```
   With this `asm`, the specification becomes **realizable** again and Spectra generates the full controller in BDD/C/Java [56].

---

## 5. Practical Roadmap (Week 29)

1. Clone and set up the **`spectra-tutorial`** repository [56].
2. Write and synthesize the complete `Arbiter2.spectra`, adding an auxiliary variable or response pattern (`pRespondsToS`) to ensure no request goes unanswered even if it pulses.
3. Deliberately trigger the conflict from Section 4, inspect the *unrealizable core* and the generated counterstrategy, and restore realizability by adding the appropriate `asm` assumption [40, 56].

### Quick Spectra Debugging Checklist
* **Unrealizable right from the start?** Check whether a persistence `asm` is missing on Environment inputs (e.g., a request cannot vanish before being served) or whether two `gar alw` rules contradict within the same cycle.
* **Synthesized too fast, yet the controller does nothing useful?** Suspect **vacuous satisfaction** in some `asm alwEv` that the System managed to sabotage or that already contradicted `asm alw` [40, 56].
* **Formula grows beyond dozens of Booleans?** Shrink integer variable ranges (`Int(0..N)`) and use auxiliary predicates (`define`) to keep the BDDs compact [56].

### Summary of Spectra Keywords $\leftrightarrow$ GR(1) Formulas

| Spectra Construct | GR(1) Mathematical Component | Practical Meaning |
| :--- | :--- | :--- |
| `env boolean x;` / `sys boolean y;` | $\mathcal{X}$ / $\mathcal{Y}$ | Declares Environment inputs and System outputs |
| `asm ini ...;` / `gar ini ...;` | $\theta^E$ / $\theta^S$ | Constrains the initial cycle $t=0$ |
| `asm alw ...;` / `gar alw ...;` | $\Box \rho^E$ / $\Box \rho^S$ | Invariants and `next(...)` transitions holding at all times |
| `asm alwEv ...;` / `gar alwEv ...;` | $\Box\Diamond A_i$ / $\Box\Diamond G_j$ | Recurrent fairness infinitely often |

---

## References

* **[8]** *GR(1) synthesis for LTL specification patterns* — [SciSpace](https://scispace.com/pdf/gr-1-synthesis-for-ltl-specification-patterns-1r7liy8k96.pdf)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[53]** *GR(1) synthesis for LTL specification patterns* — [ResearchGate](https://www.researchgate.net/publication/299909728_GR1_synthesis_for_LTL_specification_patterns)
* **[55]** *GR(1) Reactive Synthesis* — [Emergent Mind](https://www.emergentmind.com/topics/generalized-reactivity-of-rank-1-gr-1)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)

---

## Navigation

* **Up:** [Stage 15: Reactive Synthesis](./README.md)
* **Previous:** [02 — General LTL Complexity (2EXPTIME) and Parity Games](./02-ltl-synthesis-complexity-and-parity-games.md)
* **Next:** [04 — Modern General LTL Synthesis in Strix (Owl) and TSL](./04-strix-owl-and-tsl.md)
