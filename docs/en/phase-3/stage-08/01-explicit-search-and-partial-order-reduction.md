# 01 — Explicit Search & Partial-Order Reduction (POR)

[Stage 08 Index](./README.md) | [Next: 02 — Temporal Logic of Actions in TLA+ & TLC Model Checker](./02-tla-plus-and-tlc.md)

---

Imagine 10 *threads* initializing their own private local variables (each executes only 3 independent steps before reaching a shared barrier). How many interleaved execution sequences can the scheduler form before the barrier? The combinatorial formula is $\frac{(10 \times 3)!}{(3!)^{10}} \approx \mathbf{2.3 \times 10^{24}}$ sequences—and the cube of intermediate states has $4^{10} = \mathbf{1{,}048{,}576}$ distinct states! For just 20 *threads* with 1 local step each, there are already $2^{20} = 1{,}048{,}576$ states and $20! \approx 2.4 \times 10^{18}$ paths—all for instructions that **do not interact with one another**!

A naive explicit checker that stores every state in a hash table in RAM quickly drowns in this combinatorial explosion. To make explicit-state verification practical for real systems, tools such as **SPIN** and **TLC** combine smart graph-traversal strategies (BFS, DFS, *on-the-fly*) with mathematical techniques that prune redundant paths without missing any bugs: **Partial-Order Reduction (POR)**, **symmetry reduction**, and **Bitstate Hashing** [1, 13, 38].

---

## Concepts and Terminology

### 1. State-Graph Traversal Strategies
* **Breadth-First Search (BFS):** Explores the graph in waves by distance from $I$ (all states 1 step away, then 2 steps, then 3...). It offers a huge debugging advantage: it guarantees finding the **shortest possible counterexample** for any *safety* violation (invariants and *deadlocks*) [1, 38]. Its drawback is having to keep the entire current frontier queue in RAM.
* **Depth-First Search (DFS):** Dives deep along a single path until hitting an already-visited state or a sink, only then backtracking. It can produce long counterexamples for *safety*, yet it is mandatory for checking **LTL / *liveness*** via the **NDFS** algorithm (Stage 07, Module 04) [1, 38].
* **On-the-Fly Verification:** Instead of building and storing the entire multi-million-state graph before checking the property, the checker generates successors **on demand** during the search itself. If a bug exists 7 steps from the initial state, the checker stops at step 7 in milliseconds, even if the full system would have billions of states [1, 38].

### 2. State-Space Reduction Techniques
* **Enabled Actions ($\text{enabled}(s)$):** The set of all actions executable from state $s$.
* **Partial-Order Reduction (POR):** Rather than expanding *every* action in $\text{enabled}(s)$, POR selects only a safe subset called an ***ample set*** ($\text{ample}(s) \subseteq \text{enabled}(s)$) and temporarily postpones the remaining independent concurrent actions [13, 38].
* **Independence of Actions:** Two actions $\alpha$ and $\beta$ are independent when: (1) executing $\alpha$ never enables nor disables $\beta$ (and vice versa); and (2) executing $\alpha;\beta$ or $\beta;\alpha$ from the same state leads to **the exact same target state** (commutativity) [38].
* **Invisibility (*Stuttering*):** An action $\alpha$ is **invisible** with respect to the property's atomic propositions $AP$ when, for every transition $s \xrightarrow{\alpha} s'$, the state labels are identical: $L(s) = L(s')$ [38]. (Consecutive steps with the same label are called *stuttering*.)
* **Symmetry Reduction:** When we have $N$ identical replicas (e.g., servers `{s1, s2, s3}` in a protocol), permuting the names `s1` and `s2` produces equivalent states. Symmetry reduction maps all permutations to a single **canonical state**, shrinking the graph by up to $N!$ [1, 13].
* **Bitstate Hashing (*Supertrace*):** Gerard Holzmann's idea in SPIN for when RAM runs out: instead of storing the full state vector (hundreds of bytes) in a hash table, it sets just 2 bits in a massive bit array (like a Bloom filter). It can explore hundreds of millions of states in fixed memory, though it is **not 100% complete** if hash collisions occur [1].

---

## 1. BFS vs. DFS in Tool Practice

| Property Type | Strategy Used | What the Checker Returns on Failure | Where It Appears |
| :--- | :--- | :--- | :--- |
| **Invariants and *Deadlock*** (*Safety*) | **BFS** | **Shortest possible counterexample** in step count [1, 38] | Default in **TLC**; optional `-DBFS` in **SPIN** |
| **General LTL Formulas** (*Liveness*) | **DFS + NDFS** | A **lasso** (prefix + cycle), not necessarily minimal [38] | Default in **SPIN** (`./pan -a`); TLC uses an SCC-based algorithm |
| **Systems Larger Than RAM** | **Bitstate / Hash-Compact** | Error trace if found; no proof if it passes | `-DBITSTATE` mode in **SPIN** [1] |

### 1.1 Concrete Example: Why BFS Finds 2 Steps Where DFS May Return 100 Steps
Consider a graph where initial state $s_0$ has two branches:
* **Branch A (left):** enters a long chain $s_0 \to a_1 \to a_2 \to \dots \to a_{99} \to \text{error}$ (100 steps!).
* **Branch B (right):** reaches the same error in just 2 steps: $s_0 \to b_1 \to \text{error}$.

If we run **DFS** (which happens to explore Branch A first), the checker dives 100 levels deep and prints a giant **100-step** counterexample—hard to read! By contrast, **BFS** expands all neighbors at distance 1 ($\{a_1, b_1\}$), then all at distance 2 ($\{a_2, \text{error}\}$), and immediately returns the minimal counterexample **`s0 -> b1 -> error` (2 steps)**! On the other hand, if depth 10 holds 5 million wide states with no error and you need to hunt for infinite LTL cycles, DFS + NDFS uses far less stack RAM [1, 38].

---

## 2. Step-by-Step Demonstration: How POR Avoids $2^n$ Interleavings

Consider $n$ concurrent processes $P_1, P_2, \dots, P_n$, where each process $P_i$ executes a single local action `inc_i` incrementing its private variable $x_i := x_i + 1$ (initially $x_1 = \dots = x_n = 0$), and at the end we only check a property over the sum or final state once all finish (e.g., `AG (all_done -> x_1 + ... + x_n == n)`).

### Step 1: Without POR ($2^n$ Explosion)
Let us compute the exact counts for **$n = 3$** processes ($x_1, x_2, x_3 \in \{0, 1\}$):
* **Level 0 (initial):** 1 state `(0, 0, 0)`.
* **Level 1:** any of the 3 can run $\implies$ 3 states: `(1,0,0)`, `(0,1,0)`, `(0,0,1)`.
* **Level 2:** each pair can complete in two orders $\implies$ 3 states: `(1,1,0)`, `(1,0,1)`, `(0,1,1)`.
* **Level 3 (final):** 1 state `(1,1,1)`.
* **Total states:** $1 + 3 + 3 + 1 = \mathbf{2^3 = 8}$ states, and $3! = \mathbf{6}$ distinct paths all reaching `(1,1,1)`!
* For $n = 20$ independent processes, that becomes **$2^{20} = 1{,}048{,}576$ states** and **$20! \approx 2.43 \times 10^{18}$ paths**!

### Step 2: Applying POR with *Ample Sets*
Examine the three actions `inc_1`, `inc_2`, `inc_3`:
1. **Are they independent?** Yes! `inc_1` reads/writes only `x_1` and `pc_1`; it neither enables nor disables `inc_2`, and executing `inc_1; inc_2` or `inc_2; inc_1` yields the exact same state `(1, 1, 0)`.
2. **Are they invisible?** For the proposition `all_done` (or any property that ignores intermediate values of `x_1` before everyone finishes), while `inc_1` and `inc_2` run, the state label stays identical!
3. **Checking Peled's C0–C3 conditions at state `(0, 0, 0)`:**
   * **C0:** $\text{ample} = \{\text{inc\_1}\} \neq \emptyset$ (ok!).
   * **C1:** No action in other processes (`inc_2`, `inc_3`) modifies `x_1` or `pc_1` before `inc_1` runs (ok!).
   * **C2:** `inc_1` does not change `all_done` (invisible, ok!).
   * **C3:** `inc_1` advances to `(1, 0, 0)`, closing no cycle (ok!).
4. **Reduced expansion with POR:**
   * At `(0,0,0)`: pick $\text{ample} = \{\text{inc\_1}\}$ $\implies$ generates only `(1,0,0)`!
   * At `(1,0,0)`: pick $\text{ample} = \{\text{inc\_2}\}$ $\implies$ generates only `(1,1,0)`!
   * At `(1,1,0)`: pick $\text{ample} = \{\text{inc\_3}\}$ $\implies$ generates only `(1,1,1)`!
* **Total states with POR:** $n + 1 = \mathbf{4}$ states (for $n = 20$: just **21 states** instead of **1,048,576**!) and **1 single path**!

### Step 3: When POR CANNOT Prune (Shared-Variable Counterexample)
Now suppose `P_1` sets `x := 1` and `P_2` sets `x := 2` on the **same shared variable `x`** (and we want to verify that `x == 1` is never true at the end).
* Here `P_1` and `P_2` **do not commute**: `P_1; P_2` ends with `x = 2`, whereas `P_2; P_1` ends with `x = 1`!
* Condition **C1** detects that `P_2` is *dependent* on `P_1` (both write `x`), forbids pruning `P_2`, and forces the checker to explore both orders, guaranteeing the race on `x` is never hidden!

```mermaid
flowchart TD
    S000["(0, 0, 0)"] -->|"inc_1 [AMPLE]"| S100["(1, 0, 0)"]
    S000 -.->|"inc_2 (POR pruned)"| S010["(0, 1, 0)"]
    S000 -.->|"inc_3 (POR pruned)"| S001["(0, 0, 1)"]
    S100 -->|"inc_2 [AMPLE]"| S110["(1, 1, 0)"]
    S100 -.->|"inc_3 (POR pruned)"| S101["(1, 0, 1)"]
    S010 -.-> S110
    S010 -.-> S011["(0, 1, 1)"]
    S001 -.-> S101
    S001 -.-> S011
    S110 -->|"inc_3 [AMPLE]"| S111["(1, 1, 1)"]
    S101 -.-> S111
    S011 -.-> S111
```

---

## 3. Peled's 4 Conditions (C0–C3) — Why Is POR Sound?

We cannot simply pick an arbitrary subset $\text{ample}(s)$ at random, or we might prune away the exact path containing the bug! Doron Peled proved that if $\text{ample}(s) \subseteq \text{enabled}(s)$ satisfies **four conditions (C0–C3)**, the reduced graph preserves **100% of $\text{LTL}_{\setminus \bigcirc}$ properties** (that is, every LTL formula without the `X` *Next* operator) [38]:

1. **C0 (Non-Emptiness):** $\text{ample}(s) = \emptyset \iff \text{enabled}(s) = \emptyset$.
   * *Why?* So we never fabricate a false *deadlock* in a state that still had enabled actions.
2. **C1 (Dependency):** On any future path in the full graph starting at $s$, no action dependent on any action in $\text{ample}(s)$ can occur before an action from $\text{ample}(s)$ executes.
   * *Why?* If Process 2 could interfere with the variable used by $\text{ample}(s)$ before $\text{ample}(s)$ runs, then order matters and we **cannot** postpone Process 2!
3. **C2 (Invisibility):** If $\text{ample}(s) \subsetneq \text{enabled}(s)$ (reduction took place), then every action in $\text{ample}(s)$ is **invisible** ($L(s) = L(s')$).
   * *Why?* If $\alpha$ and $\beta$ changed different visible labels ($p$ and $q$), order $\alpha;\beta$ would observe $\{p\}$ before $\{p,q\}$, whereas $\beta;\alpha$ would observe $\{q\}$ before $\{p,q\}$—altering formulas like `p U q`!
4. **C3 (Cycle Condition — *Ignoration Problem*):** Along any cycle in the reduced graph, there cannot be an action $\beta$ that remained enabled throughout the cycle yet was never selected!
   * *Concrete example of why C3 is vital:* Suppose $P_1$ is in a local infinite loop `while(true) { skip; }` (action `loop_1`, invisible and independent of $P_2$) while $P_2$ is ready to execute `error := true` (visible). If at $s_0$ we picked $\text{ample}(s_0) = \{\text{loop\_1}\}$, transition `loop_1` would return directly to $s_0$! The reduced graph would get stuck in $s_0 \to s_0$ and **never expand $P_2$**, hiding the `error := true` bug! Condition C3 forbids closing a cycle on the active DFS stack while postponed actions remain—forcing full expansion of `enabled(s0)` and exposing `error := true` [38].

> [!NOTE]
> **Why does the `X` (*Next*) operator break POR?** Because `X p` counts exact 1-step distances along a path, repeated invisible steps (*stuttering*) shift the index at which $p$ occurs. That is why **SPIN** warns and automatically disables POR if it detects `X` in your LTL formula [1, 38].

---

## 4. Symmetry Reduction and *Bitstate Hashing* (*Supertrace*)

### 4.1 Concrete Example of Symmetry Reduction ($3! = 6\times$ Smaller)
Suppose 3 identical replica nodes $\{n_1, n_2, n_3\}$ run a leader-election protocol where each node is in state `Idle`, `Candidate`, or `Leader`. Consider two distinct global states in memory:
* State $A$: `(n1 = Leader, n2 = Idle, n3 = Candidate)`
* State $B$: `(n1 = Candidate, n2 = Leader, n3 = Idle)`

Because the nodes are completely symmetric in the protocol, $B$ is merely a **name permutation** of $A$ ($n_1 \mapsto n_2, n_2 \mapsto n_3, n_3 \mapsto n_1$). For $N$ symmetric nodes there are up to $N!$ equivalent permutations ($3! = 6$; for $N=5$, $5! = 120$!). Symmetry reduction maps all permutations to a single sorted **canonical representative** (e.g., storing only the sorted state tuple), collapsing 6 states into 1—and combines cleanly with POR [1, 13]!

### 4.2 When RAM Runs Out: *Bitstate Hashing* (*Supertrace*)
For massive models where neither POR nor symmetry fits in available RAM, **SPIN** offers `-DBITSTATE`:
* **Default exact mode:** stores the complete state vector (e.g., 100 bytes/state $\implies$ 10 GB holds $\sim 10^8$ states).
* **Bitstate mode:** uses two independent hash functions $(h_1(s), h_2(s))$ to flip just **2 bits** in a giant bit array (e.g., 1 GB = $8 \times 10^9$ bits!). If $s$ hashes to 2 bits already set to `1`, it is assumed visited. This increases reachability coverage by ~400x in fixed RAM, at the cost of potentially skipping states on hash collisions (an *over-approximation* of visited states $\implies$ **incomplete search**) [1].

---

## 5. Critical Pitfalls

1. **Using `X` (Next) in LTL with POR:** Always prefer stuttering-invariant patterns (`G`, `F`, `U`, `W`) over `X`, so you do not disable POR and blow up the checker [38].
2. **Blindly trusting *Bitstate Hashing*:** If `./pan` compiled with `-DBITSTATE` reports `errors: 0` while the hash factor is low (many likely collisions), you only ran a partial bug hunt, **not** a complete proof [1].
3. **Breaking Symmetry in TLC:** When declaring `SYMMETRY` in TLC over a set of nodes, never use operators that impose a hidden name-dependent asymmetric order (such as comparing IDs with `<` or converting to strings), as that invalidates the reduction.

---

## 6. Lab Guide (Week 15 — Part 1)

1. **Explosion vs. POR Calculation:**
   * Consider 4 processes each executing 2 independent local private instructions (`a_i`, `b_i`) followed by a synchronous barrier. Compute: (a) how many full interleaving sequences exist before the barrier ($\frac{8!}{(2!)^4}$); (b) how many distinct states exist before the barrier ($3^4$); and (c) how many states are explored under ideal POR ($1 + 4 \times 2 = 9$).
2. **Mental Test of Rule C3:**
   * Draw the full graph and the reduced graph of the $P_1 \parallel P_2$ system from Section 3 (`loop_1` vs. `error := true`) and mark the exact state where the DFS-stack cycle check triggers full expansion under rule C3 [38].

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[13]** Principles of model checking - Semantic Scholar (Baier & Katoen).
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 8: *Partial Order Reduction*).

---

## Navigation

* **Top:** [Stage 08 Index](./README.md)
* **Next:** [02 — Temporal Logic of Actions in TLA+ & TLC Model Checker](./02-tla-plus-and-tlc.md)
