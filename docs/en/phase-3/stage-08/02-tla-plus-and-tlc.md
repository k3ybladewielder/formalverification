# 02 — Temporal Logic of Actions in TLA+ & TLC Model Checker

[Stage 08 Index](./README.md) | [Previous: 01 — Explicit Search & Partial-Order Reduction (POR)](./01-explicit-search-and-partial-order-reduction.md) | [Next: 03 — Industrial Case Study: Distributed Systems at AWS](./03-aws-distributed-systems-case-study.md)

---

When designing a distributed algorithm—such as cross-server data replication, leader election, or multi-database transactions—writing the protocol directly in Java, Go, or C++ tangles the core mathematical logic with thousands of lines of sockets, JSON, threads, and timeouts. If there is a subtle design flaw (e.g., a node rebooting and reading a stale delayed message from before the crash), the bug gets buried in code and only surfaces in production.

**TLA+** (*Temporal Logic of Actions*), created by Leslie Lamport, solves this by separating the **mathematical design of the algorithm** from its implementation [5]. Instead of programming with pointers and imperative queues, you write clean formulas over mathematical sets and functions—and the explicit-state **TLC** model checker explores all possible executions of a finite instance, returning a step-by-step trace if any invariant or progress promise fails [5].

---

## Concepts and Terminology

### 1. TLA+ Notation and Semantics Explained from Scratch
* **Variables (`VARIABLES x, y`):** The names forming the system state. Because TLA+ is grounded in set theory (ZFC) and has **no static types** (a variable could hold an integer in one step and a set in the next unless constrained), we always write a type invariant called `TypeOK` [5].
* **Unprimed (`x`) vs. Primed (`x'`) Variable:** Inside a transition formula (called an **Action**), `x` means **"the value of `x` in the current state,"** whereas `x'` (*x prime*) means **"the value of `x` in the next state"** [5].
  * *Plain-English reading of `x' = x + 1`:* **"The new value of `x` in the next step equals the current value of `x` plus 1."** (Careful: this is a mathematical equality `=`, *not* an imperative assignment!)
* **`UNCHANGED <<v1, v2>>`:** Means literally `v1' = v1 /\ v2' = v2`. In TLA+, if an action fails to constrain `v2'`, the logic allows `v2'` to become *anything in the universe* (an elephant or `-999`)! Every action must therefore list `UNCHANGED` for all variables it does not modify [5].
* **Logical and Set Operators in TLA+:**
  * `/\` means **AND** ($\land$); `\/` means **OR** ($\lor$); `~` means **NOT** ($\neg$).
  * `\A r \in RM : P(r)` reads **"For all `r` in set `RM`, `P(r)` holds"** ($\forall$).
  * `\E r \in RM : P(r)` reads **"There exists at least one `r` in `RM` such that `P(r)`"** ($\exists$).
  * `[r \in RM |-> "working"]` defines a **function/map** sending every key `r` in `RM` to `"working"`.
  * `[rmState EXCEPT ![r] = "prepared"]` means **"a new function identical to `rmState`, except at key `r`, which now maps to `"prepared"`"** [5].
* **Stuttering Step and `[Next]_vars`:** The expression `[Next]_vars` is defined as `Next \/ (vars' = vars)`, meaning: *"either a valid `Next` action happens, or all variables stay unchanged (`vars' = vars`)"* [5]. Allowing the system to take "no-op" steps looks odd at first, yet it is the secret enabling **refinement**—comparing a 50-line abstract specification against a 500-line detailed implementation: internal implementation steps appear as *stuttering* steps at the abstract level!
* **Canonical Form (`Spec`):** Every TLA+ specification follows the pattern:
  $$\text{Spec} \triangleq \text{Init} \land \Box[\text{Next}]_{\text{vars}} \land \text{Fairness}$$
  *Plain-English reading:* **"The system starts in a state satisfying `Init`, and in all future steps ($\Box$) either executes `Next` or stays idle (`vars' = vars`), while obeying the `Fairness` constraints."** [5]

### 2. Verification in TLC
* **`INVARIANT`:** A state predicate (with no `'`) that must hold in **every** reachable state ($\Box I$)—used for *safety* and `TypeOK` [5].
* **`PROPERTY`:** A full temporal formula (such as `<>P`, "eventually `P`", or `P ~> Q`, "whenever `P`, eventually `Q`") or another TLA+ specification to prove **refinement** [5].

---

## 1. Complete Line-by-Line Annotated Specification: *Two-Phase Commit* (2PC)

The **Two-Phase Commit (2PC)** protocol coordinates multiple databases (*Resource Managers*, `RM`) through a Coordinator (*Transaction Manager*, `TM`) so that a distributed transaction either **commits (`committed`) on all** databases or **aborts (`aborted`) on all**—never half committed and half aborted!

```tla
---------------------------- MODULE TwoPhase ----------------------------
EXTENDS Integers, FiniteSets   \* Import integer arithmetic and finite sets

CONSTANT RM                    \* Set of nodes, e.g. {r1, r2, r3} (set in .cfg)
VARIABLES rmState, tmState, tmPrepared, msgs

vars == <<rmState, tmState, tmPrepared, msgs>>   \* Tuple of all state variables

\* Set of all possible messages that can circulate on the network
Message ==
    [type : {"Prepared"}, rm : RM] \cup [type : {"Commit", "Abort"}]

\* Type Invariant: ensures no variable receives junk values
TypeOK ==
    /\ rmState \in [RM -> {"working", "prepared", "committed", "aborted"}]
    /\ tmState \in {"init", "done"}
    /\ tmPrepared \subseteq RM
    /\ msgs \subseteq Message

\* Initial State: all RMs working, TM in init, empty network
Init ==
    /\ rmState = [r \in RM |-> "working"]
    /\ tmState = "init"
    /\ tmPrepared = {}
    /\ msgs = {}

\* Action 1: TM receives "Prepared" vote from node r and records r in tmPrepared
TMRcvPrepared(r) ==
    /\ tmState = "init"                              \* Precondition: TM has not decided yet
    /\ [type |-> "Prepared", rm |-> r] \in msgs      \* Message has arrived on the network
    /\ tmPrepared' = tmPrepared \cup {r}             \* Add r to the prepared set
    /\ UNCHANGED <<rmState, tmState, msgs>>          \* Other variables stay unchanged

\* Action 2: TM decides to commit (only when ALL RMs in RM have prepared!)
TMCommit ==
    /\ tmState = "init"
    /\ tmPrepared = RM                               \* CRITICAL GUARD: everyone voted yes
    /\ tmState' = "done"
    /\ msgs' = msgs \cup {[type |-> "Commit"]}       \* Broadcast "Commit" on the network
    /\ UNCHANGED <<rmState, tmPrepared>>

\* Action 3: TM may abort at any time before deciding
TMAbort ==
    /\ tmState = "init"
    /\ tmState' = "done"
    /\ msgs' = msgs \cup {[type |-> "Abort"]}        \* Broadcast "Abort" on the network
    /\ UNCHANGED <<rmState, tmPrepared>>

\* Action 4: RM r prepares locally and sends "Prepared" message
RMPrepare(r) ==
    /\ rmState[r] = "working"
    /\ rmState' = [rmState EXCEPT ![r] = "prepared"]
    /\ msgs' = msgs \cup {[type |-> "Prepared", rm |-> r]}
    /\ UNCHANGED <<tmState, tmPrepared>>

\* Action 5: RM r decides to abort spontaneously BEFORE preparing
RMChooseToAbort(r) ==
    /\ rmState[r] = "working"
    /\ rmState' = [rmState EXCEPT ![r] = "aborted"]
    /\ UNCHANGED <<tmState, tmPrepared, msgs>>

\* Actions 6 & 7: RM r receives final decision from the network ("Commit" or "Abort")
RMRcvCommitMsg(r) ==
    /\ [type |-> "Commit"] \in msgs
    /\ rmState' = [rmState EXCEPT ![r] = "committed"]
    /\ UNCHANGED <<tmState, tmPrepared, msgs>>

RMRcvAbortMsg(r) ==
    /\ [type |-> "Abort"] \in msgs
    /\ rmState' = [rmState EXCEPT ![r] = "aborted"]
    /\ UNCHANGED <<tmState, tmPrepared, msgs>>

\* General transition step: either TM acts, or some RM acts
Next ==
    \/ TMCommit \/ TMAbort
    \/ \E r \in RM :
        TMRcvPrepared(r) \/ RMPrepare(r) \/ RMChooseToAbort(r)
        \/ RMRcvCommitMsg(r) \/ RMRcvAbortMsg(r)

\* ZERO INCONSISTENCY: Never is one RM committed while another is aborted!
Consistent ==
    \A r1, r2 \in RM :
        ~(rmState[r1] = "committed" /\ rmState[r2] = "aborted")

\* Weak Fairness on progress actions (needed for liveness, not for Consistent)
Fairness ==
    /\ WF_vars(TMCommit)
    /\ \A r \in RM : WF_vars(TMRcvPrepared(r)) /\ WF_vars(RMRcvCommitMsg(r))

Spec == Init /\ [][Next]_vars /\ Fairness
=========================================================================
```

Notice a powerful modeling trick in `Message` and `msgs`: in TLA+, the network `msgs` is a **monotonically growing mathematical set**. Because a set has no ordering or capacity bound, modeling `msgs' = msgs \cup {m}` and testing `m \in msgs` **automatically** captures out-of-order messages, arbitrary delays, and duplicate delivery—in 3 lines of mathematics!

---

## 2. Configuring TLC and Reading a Real Counterexample Trace

The **TLC** checker needs concrete, finite values for `CONSTANT RM`, supplied in `TwoPhase.cfg`:

```text
SPECIFICATION Spec
CONSTANTS
    RM = {r1, r2}
INVARIANT
    TypeOK
    Consistent
```

### 2.1 Injecting a Bug and Reading TLC's Error Trace
Suppose an inattentive engineer makes a mistake in `TMCommit` and removes the guard `tmPrepared = RM` (or alters `RMChooseToAbort` to allow aborting even when `rmState[r] = "prepared"`). When running `tlc2.TLC -deadlock TwoPhase.tla`, TLC performs a BFS search and prints **the exact minimal state sequence leading to the bug**:

```text
Error: Invariant Consistent is violated.
Error: The behavior up to this point is:
State 1: <Initial predicate>
/\ rmState = (r1 :> "working" @@ r2 :> "working")
/\ tmState = "init"
/\ tmPrepared = {}
/\ msgs = {}

State 2: <RMPrepare(r1) line 43, col 5 to line 46, col 42 of module TwoPhase>
/\ rmState = (r1 :> "prepared" @@ r2 :> "working")
/\ tmState = "init"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1]}

State 3: <RMChooseToAbort(r2) line 49, col 5 to line 51, col 48 of module TwoPhase>
/\ rmState = (r1 :> "prepared" @@ r2 :> "aborted")
/\ tmState = "init"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1]}

State 4: <TMCommit line 35, col 5 to line 39, col 40 of module TwoPhase>
/\ rmState = (r1 :> "prepared" @@ r2 :> "aborted")
/\ tmState = "done"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1], [type |-> "Commit"]}

State 5: <RMRcvCommitMsg(r1) line 54, col 5 to line 56, col 48 of module TwoPhase>
/\ rmState = (r1 :> "committed" @@ r2 :> "aborted")
/\ tmState = "done"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1], [type |-> "Commit"]}
```

**How to read this output:**
1. **`State 1` (`Init`):** both `r1` and `r2` start in `"working"`.
2. **`State 2` (`RMPrepare(r1)`):** `r1` prepares and sends `"Prepared"`.
3. **`State 3` (`RMChooseToAbort(r2)`):** `r2` unilaterally aborts while still `"working"`.
4. **`State 4` (`TMCommit` without the guard!):** The coordinator fails to check `tmPrepared = RM` and broadcasts `"Commit"` even though `r2` never prepared!
5. **`State 5` (`RMRcvCommitMsg(r1)`):** `r1` becomes `"committed"` while `r2` is already `"aborted"`, violating `Consistent` in 5 steps!

Once we restore `tmPrepared = RM` in `TMCommit` (and pass `-deadlock` since when all reach `"committed"`/`"aborted"` the transaction has legitimately terminated), TLC explores all reachable states for `RM = {r1, r2, r3}` and reports: `Model checking completed. No error has been found.`

---

## 3. PlusCal and Refinement Verification

* **PlusCal:** For shared-memory algorithms with execution pointers (`while`, `await`, `process`), manually writing control flow with `pc` in raw TLA+ is verbose. **PlusCal** provides an imperative-like syntax that its translator automatically compiles into `Init` and `Next` in pure TLA+ [5].
* **Refinement (`INSTANCE`):** If you have a simple, atomic transaction specification (`TCommit.tla`, where all nodes transition together in a single step with no network or coordinator), you can add `TC == INSTANCE TCommit` inside `TwoPhase.tla` and ask TLC for `PROPERTY TC!Spec`. TLC will prove that **every** trace of message-passing 2PC is a valid behavior of `TCommit` [5]!

---

## 4. Critical Pitfalls

1. **Forgetting `UNCHANGED` in an action:** Any omitted variable in an action is unconstrained and free to take any value, causing TLC errors (`Successor state is not completely specified`) or nonsensical behaviors.
2. **False-Alarm `Deadlock reached` in Terminating Protocols:** By default, TLC assumes a system must run forever. When a 2PC transaction legitimately finishes, no action remains enabled and TLC flags a *deadlock*. Pass `-deadlock` only after confirming that halting in that state is intended, or add an explicit action `Terminating == (\A r \in RM : rmState[r] \in {"committed", "aborted"}) /\ UNCHANGED vars`!
3. **Writing `WF_vars(Next)` instead of `WF_vars(Action)`:** Applying weak fairness to the entire disjunction `Next` only requires *some* action to happen, letting one node spin idly while another starves. Always attach `WF`/`SF` per individual action [5, 38].
4. **Omitting `TypeOK`:** Without `TypeOK` in `INVARIANT`, a typo such as `"commited"` (one `t`) never triggers a type error in TLA+ and can make invariants pass silently!

---

## 5. Lab Guide (Week 15 — Part 2)

Based on the Week 15 lab guide [5]:

1. **TLA+ Environment:**
   * Install the official **TLA+** VS Code extension (or TLA+ Toolbox) along with Java JDK 11+.
2. **Verification and Fault Injection in `TwoPhase.tla`:**
   * Create `TwoPhase.tla` and `TwoPhase.cfg` with `RM = {r1, r2, r3}`.
   * Run TLC first **without** `-deadlock` to observe the alert when the transaction finishes; then add `Terminating` (or `-deadlock`) and confirm `0 errors`.
   * **Experiment 1 (Safety):** Remove `tmPrepared = RM` from `TMCommit` and read every state of the counterexample printed by TLC.
   * **Experiment 2 (Liveness):** Add `AllCommitIfNoAbort == (\A r \in RM : rmState[r] # "aborted") ~> (\A r \in RM : rmState[r] = "committed")` and compare the outcome with and without the `Fairness` block.

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub (TLA+, TLC, and *Specifying Systems* by Leslie Lamport).
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 3: *Fairness*).

---

## Navigation

* **Top:** [Stage 08 Index](./README.md)
* **Previous:** [01 — Explicit Search & Partial-Order Reduction (POR)](./01-explicit-search-and-partial-order-reduction.md)
* **Next:** [03 — Industrial Case Study: Distributed Systems at AWS](./03-aws-distributed-systems-case-study.md)
