# 04 — SPIN, Promela & Counterexample Debugging

[Stage 08 Index](./README.md) | [Previous: 03 — Industrial Case Study: Distributed Systems at AWS](./03-aws-distributed-systems-case-study.md) | [Next Stage: Stage 09 →](../stage-09/README.md)

---

While **TLA+** shines on distributed protocols expressed in set theory, many engineers need to model **imperative concurrent processes, drivers, message queues, and point-to-point network protocols** using C-like syntax. For that domain there is **SPIN** (*Simple Promela Interpreter*), created by Gerard Holzmann at Bell Labs and winner of the ACM Software System Award [1, 38].

SPIN's modeling language is **Promela** (*Process Meta Language*). Unlike running tests on an ordinary C program (which depends on OS scheduler luck), SPIN **compiles** your Promela model into a specialized C verifier (`pan.c`), automatically applies **Partial-Order Reduction (POR)** and **NDFS** (Stage 07, Module 04), and upon finding any failure writes a reproducible trace for instruction-by-instruction debugging with `spin -t -p` [1, 38].

---

## Concepts and Terminology

### 1. Promela Language Primitives (From Scratch)
* **`proctype` and `active`:** `proctype Name() { ... }` declares a process template (like a thread function). Prefixing `active` or `active [2] proctype ...` spawns 1 or 2 instances automatically at startup; processes can also be launched dynamically inside `init { run Name(); }` [1].
* **`mtype` and `bit` / `byte`:** `mtype = { MSG, ACK };` defines readable symbolic constants (like a C `enum`). `bit` stores only `0` or `1`; `byte` stores `0..255` (keep domains small so you do not blow up the state space!).
* **Channels (`chan`):** Typed communication queues between processes:
  * **Asynchronous with capacity $N$:** `chan q = [2] of { mtype, bit };` (sending `q ! MSG, 0` enqueues and blocks only if 2 items are already queued; receiving `q ? kind, s` dequeues from the head and blocks if empty).
  * **Synchronous / *Rendezvous* (`[0]`):** `chan q = [0] of { byte };` has zero buffer; sender and receiver must be ready at the **same step** (*handshaking*, Stage 07, Module 01) [1, 38].
* **Blocking Guards:** In Promela, a bare Boolean expression such as `(turn == 0);` does **not** evaluate to false and fall through—it **blocks the process** until `turn == 0` becomes true! This eliminates artificial busy-wait loops.
* **Nondeterministic Choice (`if :: ... fi` and `do :: ... od`):** Each branch begins with `:: guard -> statements`. If **more than one** guard is true at the same time, SPIN **explores every enabled branch**! Inside `do ... od`, the loop repeats indefinitely until `break` executes [1].
* **`atomic { ... }` and `d_step { ... }`:** Execute a block of statements without letting other processes interleave in between. (`atomic` yields control if an internal statement blocks; `d_step` requires deterministic non-blocking code and merges everything into a single transition to save RAM.)

### 2. Verification and Debugging in SPIN
* **`assert(cond)`:** Local invariant: if `cond` evaluates to false under any interleaving, SPIN halts and writes an error `.trail` file [1].
* **`invalid end state`:** How SPIN detects **deadlocks** automatically! Any process not halted at its closing brace `}` (or at a label prefixed `end:`) is in an invalid terminal state—if all processes stall before finishing, SPIN flags `invalid end state` [1].
* **`ltl name { ... }` / `never claim`:** LTL formulas written with `[]` ($\Box$), `<>` ($\Diamond$), `&&`, `||`, `!`, `->`, `U`. When you run `spin -a`, SPIN automatically compiles the negation $\neg\varphi$ into a Promela Büchi automaton called a `never claim` [1, 38].

---

## 1. Complete SPIN Workflow

```mermaid
flowchart LR
    PML["Promela Model + ltl (model.pml)"] -->|"1. spin -a model.pml"| PANC["Generates C verifier (pan.c + never claim)"]
    PANC -->|"2. gcc -O2 -o pan pan.c"| BIN["Binary ./pan"]
    BIN -->|"3. ./pan -a -f"| RES{"Errors found?"}
    RES -->|"errors: 0"| OK["Model Verified!"]
    RES -->|"assert / deadlock / LTL"| TRAIL["Writes model.pml.trail"]
    TRAIL -->|"4. spin -t -p -g -l model.pml"| DBG["Displays step-by-step counterexample"]
```

Essential flags for the `./pan` verifier:
* `-a`: enables acceptance-cycle checking (`never claims` for `ltl` formulas) using NDFS! *(Without `-a`, `pan` ignores LTL!)*
* `-f`: enables **Weak Fairness** across active processes so the scheduler cannot ignore a ready process forever!
* `-i`: iterative search for the shortest counterexample.

---

## 2. Step-by-Step Worked Example: Injected-Bug Model, `pan`, and `spin -t -p`

Let us build a complete, self-contained Promela model of two processes entering a critical section (`peterson_bug.pml`), **deliberately injecting a classic bug** (swapping the order in `P0`: writing `turn = 1` **before** `flag[0] = 1`), and inspect the real tool output!

```promela
/* peterson_bug.pml — Peterson mutual exclusion with INJECTED BUG in P0 */
bool flag[2] = { false, false };
byte turn = 0;
byte in_cs = 0;   /* Number of processes simultaneously in the critical section */

active proctype P0() {
    do
    :: /* INJECTED BUG: P0 yields the turn BEFORE setting flag[0] = true! */
       turn = 1;
       flag[0] = true;

       !(flag[1] && turn == 1);   /* Blocking busy-wait guard */

       in_cs++;
       assert(in_cs <= 1);        /* Safety property: mutual exclusion */
       in_cs--;

       flag[0] = false
    od
}

active proctype P1() {
    do
    :: flag[1] = true;            /* P1 follows the correct order */
       turn = 0;

       !(flag[0] && turn == 0);

       in_cs++;
       assert(in_cs <= 1);
       in_cs--;

       flag[1] = false
    od
}

/* LTL Liveness Property: if P0 wants to enter, it eventually enters */
ltl no_starvation_p0 { [] (flag[0] -> <> (in_cs > 0)) }
```

### Steps 1 & 2: Generate `pan.c` and compile the `pan` verifier
```bash
spin -a peterson_bug.pml
gcc -O2 -o pan pan.c
./pan
```
*(Note: even without `-a`, `./pan` immediately checks `assert` and *deadlocks*!)*

### Step 3: Read the error output from `./pan`
```text
pan:1: assertion violated (in_cs<=1) (at depth 11)
pan: wrote peterson_bug.pml.trail

(Spin Version 6.5.2 -- 6 December 2019)
Warning: Search not completed
	+ Partial Order Reduction

Full statespace search for:
	never claim         	- (not selected)
	assertion violations	+
	cycle checks       	- (disabled by -DSAFETY)
	invalid end states	+

State-vector 28 byte, depth reached 11, errors: 1
```
SPIN caught the violation of `assert(in_cs <= 1)` at depth 11 and wrote `peterson_bug.pml.trail`!

### Step 4: Inspect the counterexample with `spin -t -p -g -l`
```bash
spin -t -p -g -l peterson_bug.pml
```
Annotated output showing exactly how both processes enter the critical section together:
```text
  1:	proc  0 (P0:1) peterson_bug.pml:9 (state 1)	[turn = 1]
		turn = 1
  2:	proc  1 (P1:1) peterson_bug.pml:23 (state 1)	[flag[1] = 1]
		flag[1] = 1
  3:	proc  1 (P1:1) peterson_bug.pml:24 (state 2)	[turn = 0]
		turn = 0
  4:	proc  1 (P1:1) peterson_bug.pml:26 (state 3)	[((!(flag[0])||(turn!=0)))]
  5:	proc  1 (P1:1) peterson_bug.pml:28 (state 4)	[in_cs = (in_cs+1)]
		in_cs = 1
  6:	proc  0 (P0:1) peterson_bug.pml:10 (state 2)	[flag[0] = 1]
		flag[0] = 1
  7:	proc  0 (P0:1) peterson_bug.pml:12 (state 3)	[((!(flag[1])||(turn!=1)))]
  8:	proc  0 (P0:1) peterson_bug.pml:14 (state 4)	[in_cs = (in_cs+1)]
		in_cs = 2
  9:	proc  0 (P0:1) peterson_bug.pml:15 (state 5)	[assert((in_cs<=1))]
spin: peterson_bug.pml:15, Error: assertion violated
spin: text of failed assertion: assert((in_cs<=1))
```
**Clear reading of the race condition:**
* Step 1: `P0` sets `turn = 1` **before** setting `flag[0]`.
* Steps 2–5: `P1` runs, sees `flag[0] == 0` at line 26, and **enters the critical section** (`in_cs = 1`)!
* Steps 6–8: `P0` resumes, sets `flag[0] = 1`, evaluates the guard at line 12 (`turn` is now `0 != 1`, changed by `P1` in step 3!) and **also enters** (`in_cs = 2`), breaking `assert(in_cs <= 1)` at step 9!

### Step 5: Fix the bug and test LTL with `-a` and `-f`
We fix `P0` by placing `flag[0] = true;` **before** `turn = 1;`. Next, we recompile without `-DSAFETY` (as done above with `gcc -O2 -o pan pan.c`) and run LTL verification **without** `-f`:
```bash
spin -a peterson_fix.pml
gcc -O2 -o pan pan.c
./pan -a
```
Without `-f`, `./pan -a` can flag an `ltl` violation **lasso** if `P0` waits while `P1` loops alone (or if `P1` starves `P0` before `flag[0]` is served). When running `spin -t -p -g -l peterson_fix.pml`, look for the marker:
```text
  ...
  <<<<<START OF CYCLE>>>>>
  ... (steps repeating infinitely in the lasso cycle!)
```
Everything above `<<<<<START OF CYCLE>>>>>` is the finite prefix; everything below is the infinite cycle violating the LTL promise! Adding the Weak Fairness flag **`./pan -a -f`** (or tying the LTL formula directly to `crit0` waiting) causes SPIN to check only fair cycles and print the desired result:
```text
(Spin Version 6.5.2 -- 6 December 2019)
	+ Partial Order Reduction

Full statespace search for:
	never claim         	+ (no_starvation_p0)
	assertion violations	+ (if within scope of claim)
	acceptance   cycles 	+ (fairness enabled)
	invalid end states	- (disabled by never claim)

State-vector 36 byte, depth reached 24, errors: 0
```
`errors: 0` confirms that both mutual exclusion and the LTL property under weak fairness were exhaustively verified!

### 2.1 Quick Reference for Promela Channel Operations
Because network protocols in SPIN rely heavily on channels, keep this cheat sheet handy:

| Promela Statement | Meaning | Blocks? |
| :--- | :--- | :--- |
| `ch ! val1, val2` | Appends message to the tail of FIFO queue | Yes, if channel is full (or `[0]` with no ready receiver) |
| `ch ? var1, var2` | Pops head message and stores into `var1, var2` | Yes, if channel is empty |
| `ch ? MSG, var2` | Pops only if the head's first field matches `MSG` | Yes, if empty or head does not match |
| `len(ch)` / `full(ch)` / `empty(ch)` | Inspects queue occupancy without consuming | Never blocks (immediate Boolean/integer evaluation) |

---

## 3. Critical Pitfalls

1. **Forgetting `-a` when checking `ltl` properties:** Running `./pan` without `-a` only checks `assert` and *deadlocks*, reporting `errors: 0` **without even executing the LTL `never claim`** [1]!
2. **Forgetting `-f` on *liveness* properties:** Without `-f`, SPIN's scheduler can run one process forever and emit a spurious starvation *lasso*. Also remember `-f` in SPIN enforces only **Weak Fairness (WF)**; if your model uses a semaphore requiring **Strong Fairness (SF)** (Stage 07, Module 02), encode SF inside the `ltl` formula (`([]<> enabled -> []<> taken) -> prop`) [38]!
3. **Thinking `timeout` in Promela measures real seconds:** Promela's `timeout` keyword means strictly *"no statement is executable anywhere in the entire system right now"* (a deadlock escape)! If an adversarial process is in a `do :: skip od` loop, `timeout` will **never** fire. For real millisecond deadlines, use **UPPAAL** (Stage 10) [12].
4. **Running `./pan -a` disables `invalid end states`:** As seen in the output above (`invalid end states - (disabled by never claim)`), whenever a `never claim` is active, check *deadlocks* separately by running `./pan` without `-a` (or compiled with `-DSAFETY`)!

---

## 4. Lab Guide (Week 16)

Based fully on the Week 16 lab guide [1]:

1. **Setup and First Run:**
   * Install **SPIN** and `gcc`, create `peterson_bug.pml`, run `spin -a`, compile `pan.c`, and reproduce the exact `assert(in_cs <= 1)` failure with `spin -t -p -g -l`.
2. **Full Channel Model (*Alternating Bit Protocol* or Ring Election):**
   * Model **ABP** with channels `chan to_recv = [2] of { mtype, bit, byte };` and a `LossyDaemon` process that can drop packets.
   * **Experiment 1 (*Deadlock*):** Induce a deadlock (`invalid end state`) by removing the retransmission branch and run `./pan` (without `-a`) to observe the *deadlock*.
   * **Experiment 2 (*Liveness*):** Add `ltl progress { []<> (recv_ok) }` and run `./pan -a -f`. Inspect `<<<<<START OF CYCLE>>>>>` when `LossyDaemon` drops packets forever, then fix it by imposing channel fairness until reaching `errors: 0` [1, 38].

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 5 and Ch. 8).

---

## Navigation

* **Top:** [Stage 08 Index](./README.md)
* **Previous:** [03 — Industrial Case Study: Distributed Systems at AWS](./03-aws-distributed-systems-case-study.md)
* **Next Stage:** [Stage 09: Symbolic Model Checking (BDDs & BMC) →](../stage-09/README.md)
