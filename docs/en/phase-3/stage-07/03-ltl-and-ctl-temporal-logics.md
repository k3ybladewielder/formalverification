# 03 — Temporal Logics: LTL, CTL & CTL*

[Stage 07 Index](./README.md) | [Previous: 02 — Safety, Liveness & Fairness Properties](./02-safety-liveness-and-fairness.md) | [Next: 04 — Büchi Automata & Automata-Based LTL Model Checking](./04-buchi-automata-and-ltl-checking.md)

---

In natural language, sentences like *"when a request arrives, the server always responds eventually, or resets if an error occurs"* are full of ambiguities. Does "always" refer to every moment within a single run, or to every possible execution? Does "resets" mean the system *must* reset, or merely that it *can* reset from any point? To hand a requirement to an automated checker with zero room for misinterpretation, we need a rigorous mathematical language about time: **Temporal Logics** [8, 38].

In the late 1970s and early 1980s, two major traditions emerged: **LTL (*Linear Temporal Logic*, Amir Pnueli, 1977)**, which views time as a straight line per execution, and **CTL (*Computation Tree Logic*, Edmund Clarke and E. Allen Emerson, 1981)**, which views time as an infinite branching tree of possible futures [8, 38]. Contrary to what many beginners assume, neither subsumes the other: there are requirements expressible in LTL that cannot be expressed in CTL, and vice versa—and both are fragments of a unifying logic called **CTL\*** [38].

---

## Concepts and Terminology

### 1. Two Ways of Viewing the Future: Line vs. Tree
* **Linear Time (LTL):** Evaluates a formula over **a single infinite trace** $\sigma = A_0 A_1 A_2 \dots \in (2^{AP})^\omega$. A system $TS$ satisfies the formula ($TS \models \varphi$) if and only if **all** possible traces of the system satisfy $\varphi$ (meaning there is an implicit, invisible "for all paths" in front of the formula) [8, 38].
* **Branching Time (CTL):** Unwinds the $TS$ graph from the initial state into an **infinite computation tree** and lets you explicitly choose, at any point in the formula, whether to quantify over **all** future branches ($A$) or **at least one** future branch ($E$) [8, 38].
* **State Formula ($\Phi$) vs. Path Formula ($\varphi$):** In CTL and CTL*, a **state formula** evaluates to True or False at an isolated state $s$ (for example, `EX p`), whereas a **path formula** evaluates along a sequence of states $\pi = s_0 s_1 s_2 \dots$ (for example, `X p` or `p U q`) [38].

### 2. All Temporal Operators Explained from Scratch
Consider an infinite path $\pi = s_0 s_1 s_2 \dots$ with labels $A_i = L(s_i)$.

* **Next ($\bigcirc \varphi$ or `X` $\varphi$):**
  * *Plain-English reading:* **"In the next step, $\varphi$ holds."**
  * *Exact definition:* $\varphi$ is true starting at state $s_1$ (the immediate successor of $s_0$) [8, 38].
  * *Example:* On trace $\{a\}, \{b\}, \{a\}, \dots$, the formula `X b` holds at $s_0$ because $b \in L(s_1)$.
* **Strong Until ($\varphi \, U \, \psi$):**
  * *Plain-English reading:* **"$\varphi$ holds at every step until $\psi$ occurs—and $\psi$ must actually occur!"**
  * *Exact definition:* There exists an index $j \ge 0$ such that $\psi$ holds at $s_j$, and $\varphi$ holds at all prior states $s_0, s_1, \dots, s_{j-1}$ [8, 38]. (If $\psi$ already holds at $s_0$, i.e., $j=0$, the formula is satisfied immediately!)
  * *Example:* `wait U crit` holds if the process stays in `wait` for 0, 1, 2... steps and then enters `crit`. If it stays in `wait` forever without ever entering `crit`, `wait U crit` is **FALSE**.
* **Weak Until ($\varphi \, W \, \psi$):**
  * *Plain-English reading:* **"$\varphi$ holds until $\psi$ occurs—or else $\varphi$ holds forever if $\psi$ never occurs."**
  * *Exact definition:* $\varphi \, W \, \psi \equiv (\varphi \, U \, \psi) \lor \Box \varphi$ [38]. It is a *safety* property when $\varphi$ and $\psi$ are simple propositions!
  * *Example:* `gate_closed W train_passed` ("the gate stays closed until the train passes, or forever if no train comes").
* **Release ($\varphi \, R \, \psi$):**
  * *Plain-English reading:* **"$\varphi$ releases $\psi$: $\psi$ must remain true up to (and including!) the moment $\varphi$ occurs—or forever if $\varphi$ never occurs."**
  * *Exact definition:* The logical dual of *Until*: $\varphi \, R \, \psi \equiv \neg(\neg\varphi \, U \, \neg\psi)$ [38].
  * *Example:* `reset R safe` ("the system maintains `safe` continuously until `reset` occurs, including at the `reset` state").
* **Eventually / Finally ($\Diamond \varphi$ or `F` $\varphi$):**
  * *Plain-English reading:* **"Eventually (now or at some future step), $\varphi$ will hold."**
  * *Exact definition:* Shorthand for $\top \, U \, \varphi$ (there exists $j \ge 0$ such that $\varphi$ holds at $s_j$) [8, 38].
  * *Example:* $\Diamond \text{ack}$ holds on trace $\emptyset, \emptyset, \{\text{ack}\}, \dots$ (at $j=2$).
* **Always / Globally ($\Box \varphi$ or `G` $\varphi$):**
  * *Plain-English reading:* **"Always (now and at all future steps), $\varphi$ holds."**
  * *Exact definition:* Shorthand for $\neg \Diamond \neg \varphi$ (for all $j \ge 0$, $\varphi$ holds at $s_j$) [8, 38].
  * *Example:* $\Box \neg(\text{crit}_0 \land \text{crit}_1)$ enforces mutual exclusion at all times.
* **Path Quantifiers (exclusive to CTL and CTL\*):**
  * **`A` (*All paths*):** *"For **all** paths leaving the current state..."* [38]
  * **`E` (*Exists path*):** *"There exists **at least one** path leaving the current state where..."* [38]

---

## 1. Linear Temporal Logic (LTL)

### 1.1 Grammar and Step-by-Step Semantics

Given a set of propositions $AP$, every LTL formula is generated by the grammar [38]:

$$\varphi ::= \top \mid a \mid \neg \varphi \mid \varphi_1 \land \varphi_2 \mid \bigcirc \varphi \mid \varphi_1 \, U \, \varphi_2 \qquad (a \in AP)$$

If $\sigma = A_0 A_1 A_2 \dots$ is a trace and $\sigma[i..] = A_i A_{i+1} \dots$ is its suffix starting at step $i$:
* $\sigma \models a \iff a \in A_0$
* $\sigma \models \bigcirc \varphi \iff \sigma[1..] \models \varphi$
* $\sigma \models \varphi_1 \, U \, \varphi_2 \iff \exists j \ge 0.\; \big(\sigma[j..] \models \varphi_2 \;\land\; \forall 0 \le k < j.\; \sigma[k..] \models \varphi_1\big)$

**Concrete evaluation example:** Let $\sigma = \{p\}, \{p, q\}, \{q\}, \{q\}, \dots$:
* $\sigma \models p \, U \, q$? **Yes** ($j=1$ has $q$, and $k=0$ has $p$; $q$ occurs at $j=1$ while $p$ held at $0$).
* $\sigma \models \Box q$? **No**, because in $A_0 = \{p\}$, $q \notin A_0$!
* $\sigma \models \bigcirc \Box q$? **Yes**, because starting from $\sigma[1..] = \{p, q\}, \{q\}, \{q\}, \dots$, $q$ holds at every position $j \ge 1$!

### 1.2 Essential Idiomatic Patterns in LTL

| LTL Formula | Plain-English Reading | Practical Meaning | Real-World Example |
| :--- | :--- | :--- | :--- |
| $\Box p$ (`G p`) | *"Always $p$ holds"* | *Safety* invariant | $\Box (\text{sem} \ge 0)$ [38] |
| $\Diamond p$ (`F p`) | *"Someday $p$ will hold"* | Inevitable reachability | $\Diamond \text{boot\_complete}$ |
| $\Box(p \to \Diamond q)$ | *"Whenever $p$ occurs, eventually $q$ will occur"* | **Guaranteed response** (*liveness*) | $\Box(\text{req} \to \Diamond \text{ack})$ [8, 38] |
| $\Box\Diamond p$ (`G F p`) | *"At every instant, there is a future instant with $p$"* $\equiv$ **"$p$ occurs infinitely often"** | **Recurrence** / continuous progress | $\Box\Diamond \text{heartbeat}$ [38] |
| $\Diamond\Box p$ (`F G p`) | *"There exists an instant from which $p$ holds forever"* | **Stabilization / persistence** | $\Diamond\Box \text{leader\_elected}$ [38] |
| $\Box\Diamond en \to \Box\Diamond ex$ | *"If enabled infinitely often, executed infinitely often"* | **Strong Fairness (SF)** in LTL! | Fair semaphore [38] |

> [!TIP]
> **Expansion Laws (Temporal Unwinding):**
> Temporal operators obey recursive identities separating "now" from "next step"—the foundation of both BMC (Stage 09) and Büchi Automata (Module 04) [38]:
> $$\Box \varphi \equiv \varphi \land \bigcirc \Box \varphi, \qquad \Diamond \varphi \equiv \varphi \lor \bigcirc \Diamond \varphi, \qquad \varphi_1 \, U \, \varphi_2 \equiv \varphi_2 \lor \big(\varphi_1 \land \bigcirc(\varphi_1 \, U \, \varphi_2)\big)$$

---

## 2. Computation Tree Logic (CTL)

In **CTL**, there is a strict syntactic rule: **no temporal operator ($X, U, G, F$) can appear alone**—it must be immediately preceded by `A` or `E` [8, 38]. This yields the eight classic CTL operators:

| CTL Operator | Plain-English Reading | Minimal Equivalence |
| :--- | :--- | :--- |
| **`EX` $\Phi$** | *"There exists a next state where $\Phi$ holds"* | Primitive |
| **`AX` $\Phi$** | *"In all next states $\Phi$ holds"* | $\neg \text{EX} \neg \Phi$ |
| **`EF` $\Phi$** | *"There exists some path that eventually reaches $\Phi$"* ("It is possible to reach $\Phi$") | $\text{E}[\top \, U \, \Phi]$ |
| **`AF` $\Phi$** | *"On every path, $\Phi$ is eventually reached"* ("It is inevitable to reach $\Phi$") | $\neg \text{EG} \neg \Phi$ |
| **`EG` $\Phi$** | *"There exists some path where $\Phi$ holds always"* | Primitive |
| **`AG` $\Phi$** | *"On every path and in every state, $\Phi$ holds"* ("Global invariant") | $\neg \text{EF} \neg \Phi$ |
| **`E[`$\Phi \, U \, \Psi$`]`** | *"There exists a path where $\Phi$ holds until $\Psi$ occurs"* | Primitive |
| **`A[`$\Phi \, U \, \Psi$`]`** | *"On every path, $\Phi$ holds until $\Psi$ occurs"* | $\neg\text{E}[\neg\Psi \, U \, (\neg\Phi \land \neg\Psi)] \land \neg\text{EG}\neg\Psi$ [38] |

Notice the trick that makes symbolic CTL checking (Stage 09) so fast: all 8 operators reduce to just **three** (`EX`, `EG`, `E[· U ·]`), allowing any CTL formula to be checked in **linear** time $O(|TS| \cdot |\Phi|)$ [38]!

```mermaid
flowchart TD
    S0(("s0")) --> S1(("s1: p"))
    S0 --> S2(("s2: ¬p"))
    S1 --> S1
    S2 --> S2
    N1["AG p : FALSE (branch s0 -> s2^ω violates p)"]
    N2["EF p : TRUE (branch s0 -> s1 reaches p)"]
    N3["AF p : FALSE (branch s0 -> s2^ω never reaches p)"]
    N4["AG EF p : FALSE (from s2, p is no longer reachable)"]
```

---

## 3. Bidirectional Translation and Proof of LTL vs. CTL Incomparability

### 3.1 Extended Translation Table: English $\leftrightarrow$ LTL $\leftrightarrow$ CTL

| English Requirement | LTL Formula | CTL Formula | Expressiveness Note |
| :--- | :--- | :--- | :--- |
| *"Never two processes in critical section"* | $\Box \neg(\text{crit}_0 \land \text{crit}_1)$ | `AG !(crit0 & crit1)` | Equivalent (simple invariant) |
| *"Every request receives a response someday"* | $\Box(\text{req} \to \Diamond \text{ack})$ | `AG (req -> AF ack)` | Equivalent in this reactive pattern |
| *"In the next step, `ready` is true"* | $\bigcirc \text{ready}$ | `AX ready` | Equivalent (universal immediate step) |
| *"`busy` remains true until `done` occurs"* | $\text{busy} \, U \, \text{done}$ | `A[busy U done]` | Requires `done` to occur on every path |
| *"No error until `reset` occurs (or never)"* | $\neg\text{err} \, W \, \text{reset}$ | `A[!err W reset]` (or `!(E[!reset U (err & !reset)])`) | *Weak Until* (safety) |
| *"It is possible to reach the error state"* | *(Only via negation of $\Box\neg\text{error}$)* | `EF error` | LTL cannot directly express existential (`E`) |
| *"From any state, it is always possible to reset"* | **Does not exist in LTL!** | **`AG EF reset`** | **Exclusive to CTL** [38] |
| *"From every state, one next state has `p` and another has `¬p`"* | **Does not exist in LTL!** | **`AG (EX p & EX !p)`** | **Exclusive to CTL** (branching) |
| *"On every run, $p$ eventually stabilizes forever"* | **`◊ □ p`** ($\Diamond \Box p$) | **Does not exist in CTL!** | **Exclusive to LTL** [38] |
| *"If `en` occurs infinitely often, `ex` does too"* | **$\Box\Diamond en \to \Box\Diamond ex$** | **Does not exist in pure CTL!** | **Exclusive to LTL** (requires *Fair CTL*) [38] |

### 3.2 Concrete Proof 1: Why `◊ □ p` ($\Diamond\Box p$) Does NOT Exist in CTL

Many students try to translate $\Diamond\Box p$ ("eventually $p$ becomes permanent") as **`AF AG p`** in CTL. Let us build a tiny 3-state Transition System proving that **`AF AG p` is FALSE where $\Diamond\Box p$ is TRUE** [38]!

Consider the following $TS$ with initial state $s_0$:
* $s_0$ (label $\{p\}$) has two transitions: $s_0 \to s_0$ and $s_0 \to s_1$.
* $s_1$ (label $\emptyset$, meaning $\neg p$) has only one transition: $s_1 \to s_2$.
* $s_2$ (label $\{p\}$) has only a self-loop: $s_2 \to s_2$.

```mermaid
flowchart LR
    S0(("s0: {p}")) --> S0
    S0 --> S1(("s1: {¬p}"))
    S1 --> S2(("s2: {p}"))
    S2 --> S2
```

Let us evaluate state by state on paper:

| State | Does `AG p` hold here? | Does `AF AG p` hold here? | Do all traces from here satisfy $\Diamond\Box p$? |
| :--- | :--- | :--- | :--- |
| **$s_2$** | **Yes** (only moves to $s_2$, where $p$ holds) | **Yes** (`AG p` already holds at $s_2$!) | **Yes** ($\{p\}^\omega \models \Diamond\Box p$) |
| **$s_1$** | **No** ($p$ is false at $s_1$) | **Yes** (sole successor is $s_2$, where `AG p` holds!) | **Yes** ($\emptyset \{p\}^\omega \models \Diamond\Box p$) |
| **$s_0$** | **No** (branch $s_0 \to s_1$ exists) | **NO!** (path $s_0^\omega$ never visits $s_1$ or $s_2$, staying infinitely often only at $s_0$ where `AG p` is False!) | **YES!** (both $s_0^\omega$ and $s_0^k s_1 s_2^\omega$ end in $\{p\}^\omega$!) |

Therefore, at $s_0$: $TS \models_{\text{LTL}} \Diamond\Box p$ is **TRUE**, while $s_0 \models_{\text{CTL}} \text{AF AG } p$ is **FALSE**! A formal theorem in Baier & Katoen [38] proves that no CTL formula can express $\Diamond\Box p$.

### 3.3 Concrete Proof 2: Why `AG EF p` Does NOT Exist in LTL

Consider two Transition Systems $TS_A$ and $TS_B$ with initial states $s_0$ and $t_0$ and $AP = \{p\}$:
* **$TS_A$:** $s_0(\emptyset) \to s_0(\emptyset)$ and $s_0(\emptyset) \to s_1(\{p\}) \to s_1(\{p\})$.
* **$TS_B$:** $t_0(\emptyset) \to t_0(\emptyset)$, $t_0(\emptyset) \to t_1(\{p\}) \to t_1(\{p\})$, **and also** $t_0(\emptyset) \to t_2(\emptyset) \to t_2(\emptyset)$ (where $t_2$ is a "dead end" that can never reach $p$ again!).

Compare both systems step by step:
1. **What are the traces of $TS_A$?** Either it stays in $\emptyset$ forever ($\emptyset^\omega$), or it stays in $\emptyset$ for a finite time and then enters $\{p\}$ forever ($\emptyset^k \{p\}^\omega$ with $k \ge 1$).
2. **What are the traces of $TS_B$?** Paths through $t_1$ yield $\emptyset^k \{p\}^\omega$; path $t_0^\omega$ yields $\emptyset^\omega$; and the path through $t_2$ yields $\emptyset \emptyset^\omega = \emptyset^\omega$! Hence **$\text{Traces}(TS_A) = \text{Traces}(TS_B)$ identically!**
3. **Consequence for LTL:** Because LTL evaluates only the set $\text{Traces}(TS)$, **every LTL formula has the exact same truth value (T or F) on $TS_A$ and on $TS_B$!** No LTL formula can distinguish $TS_A$ from $TS_B$.
4. **Consequence for CTL:**
   * In $TS_A$: at $s_0$, an exit to $s_1(\{p\})$ always exists; at $s_1$, $p$ already holds $\implies$ **$TS_A \models \text{AG EF } p$ (TRUE)**!
   * In $TS_B$: from $t_0$ we can fall into $t_2(\emptyset)$, and from $t_2$ **no path exists** to $\{p\}$ (`EF p` fails at $t_2$) $\implies$ **$TS_B \not\models \text{AG EF } p$ (FALSE)**!

Thus `AG EF p` distinguishes two systems that are indistinguishable to every LTL formula—proving that `AG EF p` does not exist in LTL [38]!

### 3.4 Comparative Summary: LTL vs. CTL vs. CTL\*

| Criterion | LTL | CTL | CTL\* |
| :--- | :--- | :--- | :--- |
| **View of time** | Linear (per trace) | Branching (computation tree) | Hybrid (combines both) |
| **Expresses $\Diamond\Box p$ (stabilization)?** | Yes | No | Yes ($A \Diamond \Box p$) |
| **Expresses `AG EF p` (resetability)?** | No | Yes | Yes |
| **Expresses fairness in-formula?** | Yes ($\Box\Diamond a \to \Box\Diamond b$) | No (requires *Fair CTL*) | Yes |
| **Complexity** | $O(|TS| \cdot 2^{O(|\varphi|)})$ (PSPACE) [38] | **$O(|TS| \cdot |\Phi|)$ (linear!)** [38] | $O(|TS| \cdot 2^{O(|\varphi|)})$ |

**CTL\*** unifies both by lifting the mandatory pairing rule of `A/E` with `X/U/G/F` ($\text{LTL} \subset \text{CTL}^* \supset \text{CTL}$) [38].

---

## 4. Critical Pitfalls

1. **Translating $\Box\Diamond p$ as `AG AF p` or $\Diamond\Box p$ as `AF AG p`:** As proved above, they are semantically distinct! Use LTL when you need stabilization ($\Diamond\Box p$) or native fairness; use CTL when you need resetability (`AG EF reset`) and fast BDD-based checking [38].
2. **Vacuity in `AG(req -> AF ack)`:** If a bug in the model prevents `req` from ever becoming true, `req -> AF ack` becomes `F -> ...`, which is always `T`! Always add a sanity query `EF req` (or $\Diamond \text{req}$ as an expected failure) to confirm `req` actually occurs [38].
3. **Fairness as Conjunction Instead of Implication:** The right formula under fairness $\varphi_{\text{fair}}$ is $\varphi_{\text{fair}} \to \varphi_{\text{prop}}$ (*"for every path that is fair, the property holds"*), **never** $\varphi_{\text{fair}} \land \varphi_{\text{prop}}$!

---

## 5. Lab Guide (Week 14 — Part 1)

Based on the Week 14 lab guide [8, 38]:

1. **Translation of the 10 Week-13 Requirements:**
   * Write each of the 10 requirements in **LTL** and, when it exists, in **CTL**.
   * Be sure to include: mutual exclusion, guaranteed response ($\Box(\text{req} \to \Diamond \text{grant})$), resetability (`AG EF idle`—explaining why it is missing in LTL), stabilization ($\Diamond\Box \text{elected}$—explaining why it is missing in CTL), and *"after an error and recovery, the error never returns"* ($\Box(\text{err} \to \Diamond(\text{rec} \land \bigcirc\Box\neg\text{err}))$).
2. **On-Paper Verification of Incomparability Proofs:**
   * Draw the graphs $TS_A$ and $TS_B$ from Section 3.3 and check that $\text{Traces}(TS_A) = \text{Traces}(TS_B)$, yet `AG EF p` holds in only one of them.

---

## References

* **[8]** GR(1) synthesis for LTL specification patterns - SciSpace.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 5: *Linear Temporal Logic* and Ch. 6: *Computation Tree Logic*).

---

## Navigation

* **Top:** [Stage 07 Index](./README.md)
* **Previous:** [02 — Safety, Liveness & Fairness Properties](./02-safety-liveness-and-fairness.md)
* **Next:** [04 — Büchi Automata & Automata-Based LTL Model Checking](./04-buchi-automata-and-ltl-checking.md)
