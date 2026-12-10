# 02 — Safety, Liveness & Fairness Properties

[Stage 07 Index](./README.md) | [Previous: 01 — Transition Systems & Concurrency Models](./01-transition-systems-and-concurrency.md) | [Next: 03 — Temporal Logics: LTL, CTL & CTL*](./03-ltl-and-ctl-temporal-logics.md)

---

Suppose you have already built the Transition System $TS$ of your concurrent system. Now you must answer: **what does it mean for the system to "work correctly"?** In practice, engineers conflate three very different failures when they say "the system hung":
* ***Deadlock* (mutual blocking):** nobody can advance—for example, *Thread A* holds *Lock 1* waiting for *Lock 2*, and *Thread B* holds *Lock 2* waiting for *Lock 1*. The system froze in a state with no exit ($\text{Post}(s) = \emptyset$).
* ***Livelock* (active blocking):** processes keep executing instructions (CPU usage is 100%!), yet they spin in circles without ever making useful progress—like two people in a hallway repeatedly stepping to the same side and never passing each other.
* ***Starvation*:** the system as a whole keeps making progress (other processes enter and leave the critical section normally), but one specific process never gets its turn and waits forever.

These failures fall into two fundamental mathematical categories: **Safety** ("nothing bad ever happens," violated in finite time like *deadlock*) and **Liveness** ("something good eventually happens," violated only by an infinite execution like *livelock* and *starvation*). Even more importantly: in interleaving concurrency models, unless we filter out absurd schedulers using **fairness**, almost every liveness property fails artificially [38].

| Failure Type | $TS$ Behavior | Temporal Class | Minimal 2-Process Example |
| :--- | :--- | :--- | :--- |
| ***Deadlock*** | Reaches a terminal state with no outgoing transitions ($\text{Post}(s) = \emptyset$) [38] | ***Safety*** (finite bad prefix leading to the stall) | $P_0$ holds $L_1$ and waits for $L_2$; $P_1$ holds $L_2$ and waits for $L_1$ |
| ***Livelock*** | The system keeps transitioning in a cycle, yet no process makes useful progress | ***Liveness*** (infinite execution in an unproductive cycle) | $P_0$ and $P_1$ acquire $L_1$/$L_2$, detect conflict, release both, and repeat forever |
| ***Starvation*** | One process progresses normally while another is neglected forever | ***Liveness*** (infinite lasso ignoring one process) | $P_0$ enters and exits the semaphore infinitely often; $P_1$ is never scheduled [38] |

---

## Concepts and Terminology

### 1. Linear Properties, *Safety*, and *Liveness*
* **Linear-Time Property ($P \subseteq (2^{AP})^\omega$):** A set containing all infinite traces considered "good" or acceptable. We say the system satisfies the property ($TS \models P$) when **every** possible trace of the system belongs to $P$: $\text{Traces}(TS) \subseteq P$ [38].
* **Invariant ($\Phi$):** The simplest and most common kind of *safety*: a Boolean condition $\Phi$ (such as `!(crit_0 && crit_1)`) that must hold in **all** reachable states of the system [38].
* **Safety Property:** "Nothing bad ever happens." Its mathematical signature is: whenever a trace violates the property, the violation is already finalized in **finite time**—there is no recovery [38].
* **Bad Prefix ($\hat{\sigma}$):** A finite sequence of observations $\hat{\sigma} \in (2^{AP})^+$ that has already irremediably violated a safety property, such that **no future continuation** can ever repair the execution [38].
* **Liveness Property:** "Something good eventually happens." It means that no matter how long the finite history traversed so far, the system **can still** fulfill the promise in the future [38].
* **Lasso:** The canonical shape of any infinite counterexample in a finite $TS$: a **finite prefix** $\hat{\sigma}_1$ reaching a state, followed by a **cycle** $\hat{\sigma}_2$ repeating forever ($\hat{\sigma}_1 (\hat{\sigma}_2)^\omega$) [38]. Because a finite $TS$ has finitely many states, every infinite trace that fails to fulfill a promise must inevitably revisit states and form a *lasso*!

### 2. Fairness
* **Spurious Starvation:** A false alarm produced by the checker when the model allows the scheduler to run only Process 0 forever, completely ignoring Process 1 even though it is ready to run [38].
* **Unconditional Fairness:** Requires certain actions to occur infinitely often, whether enabled or not (unrealistic if a process can legitimately block on a semaphore) [38].
* **Weak Fairness (WF / *Justice*):** *"Whatever stays continuously ready to advance cannot be ignored forever."* If an action remains **continuously enabled** without interruption from some point onward, it must be executed infinitely often [38].
* **Strong Fairness (SF / *Compassion*):** *"Whatever gets repeated opportunities eventually gets to advance."* If an action becomes enabled **infinitely often** (even if it loses enabledness between opportunities), it must be executed infinitely often [38].

---

## 1. Formal Taxonomy: *Safety* vs. *Liveness*

Informal phrasing can be deceptive: for example, *"the server responds in at most 5 seconds"* sounds like "something good happening" (*liveness*), yet it is actually **safety**! Why? Because if by second 6 there is still no response, the property **has already been violated forever**—that 6-second prefix is an irreparable bad prefix! That is why we need the formal definitions of Baier & Katoen [38]:

### 1.1 Formal Definition of *Safety*

$$P \text{ is } \textit{safety} \iff \forall \sigma \notin P,\; \exists \hat{\sigma} \in \text{pref}(\sigma) \text{ finite such that } \forall \sigma' \in (2^{AP})^\omega,\; \hat{\sigma}\sigma' \notin P$$

**Plain-English reading:** *"A property $P$ is a safety property when, for every bad trace $\sigma$ outside $P$, there exists a finite initial piece $\hat{\sigma}$ (the bad prefix) such that regardless of what happens afterward ($\sigma'$), no infinite extension $\hat{\sigma}\sigma'$ will ever belong to $P$."*

**Concrete examples of bad prefixes:**
* **Mutual exclusion** ("never both in the critical section"): if at step 4 we observe $\{\text{crit}_0, \text{crit}_1\}$, the finite prefix up to step 4 is already a bad prefix; even if both exit at step 5, the error already occurred.
* **Deadlock freedom**: reaching a sink state at step $k$ is a bad prefix of length $k$.
* **Request–response with a fixed deadline**: if `req` occurred at step 1 and steps 2, 3, and 4 had no `ack`, the 4-step prefix has already violated "response within 3 steps."

### 1.2 Formal Definition of *Liveness*

$$P \text{ is } \textit{liveness} \iff \forall \hat{\sigma} \in (2^{AP})^*,\; \exists \sigma' \in (2^{AP})^\omega \text{ such that } \hat{\sigma}\sigma' \in P$$

**Plain-English reading:** *"A property $P$ is a liveness property when, for any finite history $\hat{\sigma}$ the system has traversed so far, there always exists some possible infinite continuation $\sigma'$ that can still satisfy $P$."*

Direct consequence: a *liveness* property **has no bad prefixes** ($\text{BadPref}(P) = \emptyset$). You can never point to step 1,000 and say "it failed right here," because at step 1,001 the promise could still be fulfilled! Therefore, the only way to prove that *liveness* failed is to exhibit an **entire infinite execution**—in a finite $TS$, a **lasso** [38].

### 1.3 Alpern and Schneider Decomposition Theorem (1985)

What about mixed specifications, such as *"There are never two processes in the critical section **and** every request eventually receives a response"*? Alpern and Schneider proved a remarkable theorem: **every** linear-time property can be decomposed into exactly two parts—one *safety* and one *liveness* [38]:

$$P = P_{\text{safe}} \cap P_{\text{live}}$$

**Plain-English reading:** *"Any linear-time property $P$ is exactly the intersection of a safety property $P_{\text{safe}}$ and a liveness property $P_{\text{live}}$."*

#### Worked Example of the Decomposition
Consider the composite requirement $P$: *"A collision never occurs (`!(crit0 && crit1)`) **and** every request (`req`) eventually receives confirmation (`ack`)."*
1. **What is the $P_{\text{safe}}$ part?** All traces where `{crit0, crit1}` never co-occur in the same state. If a collision happens at step 5, we have a **bad prefix of length 5**.
2. **What is the $P_{\text{live}}$ part?** If we took only *"every `req` receives `ack`"*, it would not form the exact topological complement if we tried to couple the invariant directly—instead, we define $P_{\text{live}}$ topologically as *"either the trace satisfies all of $P$, or it already violated $P_{\text{safe}}$ in a finite prefix"* ($\text{closure}(P) = P_{\text{safe}}$, and $P_{\text{live}} = P \cup ((2^{AP})^\omega \setminus P_{\text{safe}})$) [38]!
   * See why $P_{\text{live}}$ is pure *liveness*: given any finite prefix $\hat{\sigma}$, either it already broke `!(crit0 && crit1)` (so every extension falls into $(2^{AP})^\omega \setminus P_{\text{safe}} \subseteq P_{\text{live}}$!), or it has not broken it yet (so we can extend it by answering all pending `req`s with `ack` without colliding)!
3. **In real tools:** Every model checker splits its algorithms into two families—reachability (BFS/DFS) for checking $P_{\text{safe}}$ and cycle (*lasso*) detection for checking $P_{\text{live}}$ [38].

### 1.4 Distinguishing *Deadlock*, *Livelock*, and *Starvation* in the State Graph
Here is how the three bugs appear in tiny transition graphs:
* **Deadlock (state with no exit):** $s_0 \xrightarrow{\text{lock}_A} s_1 \xrightarrow{\text{lock}_B\text{?}} \emptyset$. At $s_1$, $\text{Post}(s_1) = \emptyset$. This is a ***safety*** violation: the prefix $[s_0, s_1]$ has already doomed the execution.
* **Livelock (cycle with no progress):** $s_0 \xrightarrow{\text{try}} s_1 \xrightarrow{\text{collide\_back\_off}} s_0$. The system alternates between $s_0$ and $s_1$ at 100% CPU, yet `progress` never happens along $(s_0 s_1)^\omega$—a ***liveness*** violation.
* **Starvation (cycle where only one advances):** $s_0 \xrightarrow{\text{P0\_enter}} s_1 \xrightarrow{\text{P0\_exit}} s_0$, while $s_0 \xrightarrow{\text{P1\_enter}} s_2$ exists in the graph, yet the scheduler always picks $(s_0 s_1)^\omega$—a ***liveness*** violation that requires **fairness** [38].

```mermaid
flowchart LR
    P["Linear Property P"] -->|"Alpern-Schneider Theorem"| DEC["P = P_safe ∩ P_live"]
    DEC --> SAFE["P_safe: Violated by Finite Bad Prefix"]
    DEC --> LIVE["P_live: Violated only by Infinite Lasso"]
    SAFE --> BFS["Algorithm: Reachability (BFS / DFS)"]
    LIVE --> NDFS["Algorithm: Cycle Detection + Fairness"]
```

---

## 2. Why *Fairness* Exists — and the Difference Between Weak and Strong

Let us return to the **two-process binary semaphore** system ($y \in \{0, 1\}$) from Module 01:
* $P_0$ alternates `noncrit0` $\xrightarrow{\text{req}_0\,(y>0)}$ `crit0` $\xrightarrow{\text{rel}_0}$ `noncrit0`.
* $P_1$ alternates `noncrit1` $\xrightarrow{\text{req}_1\,(y>0)}$ `crit1` $\xrightarrow{\text{rel}_1}$ `noncrit1`.

We want to prove the *liveness* property *"If $P_1$ wants to enter, eventually $P_1$ enters."* In an unconstrained model without fairness, the checker explores the following perfectly valid **lasso** in the transition graph:
$$(\text{noncrit}_0, \text{noncrit}_1, y=1) \xrightarrow{\text{req}_0} (\text{crit}_0, \text{noncrit}_1, y=0) \xrightarrow{\text{rel}_0} (\text{noncrit}_0, \text{noncrit}_1, y=1) \xrightarrow{\text{req}_0} \dots$$

In this infinite cycle, $P_0$ acquires and releases the semaphore infinitely many times, while $P_1$ is **never** picked by the scheduler! This violates starvation freedom, yet on a real machine with a reasonable scheduler we do not expect a ready process to be ignored eternally. To filter out such pathological paths, we define fairness rules [38]:

### 2.1 Comparison of the Three Fairness Levels

| Level | Formula over Action $a$ | Plain-English Reading | What It Requires in Practice |
| :--- | :--- | :--- | :--- |
| **Unconditional** | $\Box \Diamond \, \text{taken}(a)$ | *"Always eventually action $a$ is executed"* | $a$ happens infinitely often, even if blocked (rare) |
| **Weak Fairness (WF)** | $\Diamond \Box \, \text{enabled}(a) \to \Box \Diamond \, \text{taken}(a)$ | *"If $a$ remains **always** enabled from some point on, then it is executed infinitely often"* | Forbids ignoring a process that never loses its ability to run (e.g., Peterson) [38] |
| **Strong Fairness (SF)** | $\Box \Diamond \, \text{enabled}(a) \to \Box \Diamond \, \text{taken}(a)$ | *"If $a$ becomes enabled **infinitely often** (even intermittently), then it is executed infinitely often"* | Needed for contended resources such as semaphores and queues [38] |

Observe the strict implication hierarchy among them:
$$\text{Unconditional} \implies \text{Strong Fairness (SF)} \implies \text{Weak Fairness (WF)}$$
*(Every strongly fair execution is also weakly fair, whereas the converse is false!)*

### 2.2 Step by Step: Why *Weak Fairness* Fails on the Semaphore

Let us examine the **exact lasso** of the semaphore above step by step, recording at each time $t = 0, 1, 2, 3, \dots$ the system state, whether action $\text{req}_1$ is enabled (`enabled`), and whether it was executed (`taken`):

| Step $t$ | State `(l0, l1, y)` | Action Executed | `enabled(req_1)`? | `taken(req_1)`? | What Happens to $P_1$? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0** | `(noncrit0, noncrit1, y=1)` | $\text{req}_0$ | **Yes** (`y == 1`) | No | $P_1$ could enter, but scheduler chose $P_0$ |
| **1** | `(crit0, noncrit1, y=0)` | $\text{rel}_0$ | **No** (`y == 0`) | No | Semaphore busy: $\text{req}_1$ was **disabled**! |
| **2** | `(noncrit0, noncrit1, y=1)` | $\text{req}_0$ | **Yes** (`y == 1`) | No | $P_0$ releases and immediately re-acquires before $P_1$! |
| **3** | `(crit0, noncrit1, y=0)` | $\text{rel}_0$ | **No** (`y == 0`) | No | Disabled again! |
| **$\dots$** | *(infinite cycle $0 \leftrightarrow 1$)* | $\text{req}_0, \text{rel}_0, \dots$ | **Oscillates `T, F, T, F...`** | **Always `F`!** | $P_1$ suffers **eternal starvation** |

Now ask both definitions about this infinite table:
* **Does this cycle violate Weak Fairness (WF) for $\text{req}_1$?** **NO!** The premise of WF is $\Diamond \Box \, \text{enabled}(\text{req}_1)$ ("from some step $t$ onward, `enabled(req_1)` is always `T` without interruption"). Because `enabled(req_1)` drops to `F` at every odd step ($t=1, 3, 5, \dots$), the premise of WF is **false**, and the implication `F -> ...` holds vacuously! Therefore, even with WF enabled, the model checker still reports starvation for $P_1$ [38].
* **Does this cycle violate Strong Fairness (SF) for $\text{req}_1$?** **YES!** The premise of SF is $\Box \Diamond \, \text{enabled}(\text{req}_1)$ ("`enabled(req_1)` becomes `T` infinitely often"). Since it is `T` at every even step ($t=0, 2, 4, \dots$), the premise is **true**, and SF requires `taken(req_1)` to be `T` infinitely often. Because `taken(req_1)` is always `F`, this execution **violates SF**—so the checker discards this unrealistic *lasso* and proves that $P_1$ enters! [38]

---

## 3. The Golden Rule: Fairness Never Fixes *Safety*

A fundamental theorem in Baier & Katoen [38] guarantees that **realizable fairness assumptions (such as WF and SF) do not change the truth value of any *safety* property**:

$$TS \models_{\text{WF/SF}} P_{\text{safe}} \iff TS \models P_{\text{safe}}$$

**Why?** Because if a system violates a *safety* property, it possesses a **finite bad prefix** $\hat{\sigma}$ reachable in finitely many steps. After committing the error in that finite prefix, the system can continue executing completely fairly for the rest of eternity ($\hat{\sigma}\sigma_{\text{fair}}$), and that fair path will still violate *safety* [38]!

> [!IMPORTANT]
> **Practical rule:** If a *safety* property (such as mutual exclusion or a data invariant) fails, **never** try to "fix" it by adding *fairness*—that will either fail to help or indicate you wrote a contradictory fairness assumption (*vacuity*). *Fairness* exists exclusively for *liveness* properties [38].

### 3.1 Quick Classification Guide (Mental Checklist)
To classify any English requirement in practice, ask two questions in order:
1. **"Is there some finite instant at which I can already slam the gavel and say 'too late, this can never be repaired'?"**
   * If **YES** $\implies$ it has a ***Safety*** component (or is pure *safety*, e.g., fixed deadlines like `<= 3 steps`, invariants, deadlock freedom).
2. **"If the system postpones the requirement for 1 million steps, can it still satisfy it at step 1 million and one?"**
   * If **YES for every valid finite history** $\implies$ it is pure ***Liveness*** (e.g., `eventually responds`, `occurs infinitely often`).
   * If it mixes both (e.g., *"never crashes AND eventually responds"*), apply Alpern–Schneider and split into $P_{\text{safe}} \land P_{\text{live}}$ [38]!

---

## 4. Critical Pitfalls

1. **Unrealistic Strong Fairness:** Proving starvation freedom by assuming SF for a spinlock or queue where real hardware provides no fairness across cores (one core closer to L3 cache can win 100% of races!) creates a false sense of security. Use SF only when the real scheduler or arbiter guarantees tie-breaking or FIFO queuing.
2. **Vacuity from Impossible Fairness:** If you write unconditional fairness $\Box\Diamond a$ for an action $a$ that only executes at initialization, no $TS$ path satisfies fairness ($\text{FairPaths} = \emptyset$), and **every** *liveness* property passes as "true" vacuously! [38]
3. **Classifying Fixed Deadlines as *Liveness*:** As seen in Section 1, *"ack occurs within at most $K$ steps"* is *safety* (it has a bad prefix of length $K+1$); *"ack occurs at some future time with no upper bound"* is *liveness* [38].

---

## 5. Lab Guide (Week 13 — Part 2)

Complete the Week 13 classification exercise [14, 38]:

1. **Classification of 10 Natural-Language Specifications:**
   * Consider these 10 requirements from concurrent systems and protocols:
     1. *Two processes are never in the critical section at the same time.*
     2. *A process waiting on a contended semaphore eventually enters.*
     3. *The system never reaches a state with no outgoing transitions.*
     4. *If the send button is clicked, the message is delivered at some future point.*
     5. *No message is delivered without having been sent previously.*
     6. *A process in an uncontended retry loop eventually leaves the wait state.*
     7. *The packet is acknowledged within at most 3 clock cycles after sending.*
     8. *The system never crashes and always returns to the home page after each request.*
     9. *The semaphore counter never becomes negative.*
     10. *Every process receives access infinitely often as long as it wants to enter.*
   * For each item, write: (a) *safety*, *liveness*, or composite (decomposing via Alpern–Schneider); (b) if it has a *safety* component, give an explicit example of a bad prefix; (c) if it is *liveness*, state whether it requires WF or SF.
2. **Semaphore Trace:**
   * Draw on paper the 2-state *lasso* in the binary semaphore from Section 2.2 and mark in each state whether `enabled(req_1)` is `T` or `F`, proving why WF fails and SF resolves it [38].

---

## References

* **[14]** Principles of Model Checking - Wikipedia.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 3: *Linear-Time Properties*).

---

## Navigation

* **Top:** [Stage 07 Index](./README.md)
* **Previous:** [01 — Transition Systems & Concurrency Models](./01-transition-systems-and-concurrency.md)
* **Next:** [03 — Temporal Logics: LTL, CTL & CTL*](./03-ltl-and-ctl-temporal-logics.md)
