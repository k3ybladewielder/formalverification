# 01 — Canonical ROBDDs & Symbolic CTL Checking (NuSMV/nuXmv)

[Stage 09 Index](./README.md) | [Next: 02 — Bounded Model Checking (BMC) & k-Induction](./02-bounded-model-checking-and-k-induction.md)

---

Why can a **Binary Decision Diagram (BDD)** compress **millions or billions of states** into a few kilobytes of memory, where an explicit hash table in SPIN or TLC would crash out of RAM?

Think of a phone book versus a mathematical rule. If a 64-bit circuit has $2^{63}$ states where the most significant bit `b63 == 0` is safe, an explicit checker tries to write $9{,}223{,}372{,}036{,}854{,}775{,}808$ individual entries into RAM! A symbolic representation, by contrast, simply stores the formula **`¬b63`**—**a single node** representing $2^{63}$ states at once! In 1990, Ken McMillan and colleagues showed that by encoding states as bit-vectors and manipulating entire state sets via **ROBDDs** (*Reduced Ordered Binary Decision Diagrams*), one can verify systems with $10^{20}$ to $10^{100}$ states without ever enumerating states individually—giving birth to **SMV**, **NuSMV**, and **nuXmv** [1, 38].

---

## Concepts and Terminology

### 1. Symbolic Representation of Sets and Transitions
* **Boolean Encoding:** If a finite system has up to $2^n$ states, each state $s$ can be represented as an $n$-bit vector $\vec{x} = (x_1, x_2, \dots, x_n) \in \{0, 1\}^n$ [38].
* **Characteristic Function ($\chi_A(\vec{x})$):** A Boolean function returning `1` (true) if and only if state $\vec{x}$ belongs to set $A$ [38].
  * *Concrete example:* With 2 bits $(x_1, x_2)$, the state set $A = \{(0, 1), (1, 1)\}$ is represented by a single formula: $\chi_A(x_1, x_2) = x_2$ (it does not even depend on $x_1$!). Set operations become pure logic: union $A \cup B \mapsto \chi_A \lor \chi_B$; intersection $A \cap B \mapsto \chi_A \land \chi_B$; complement $\bar{A} \mapsto \neg \chi_A$ [38].
* **Symbolic Transition Relation ($\Delta(\vec{x}, \vec{x}')$):** A Boolean function over $2n$ bits—current-state bits $\vec{x}$ and next-state primed bits $\vec{x}'$—that evaluates to `1` exactly when a transition $\vec{x} \to \vec{x}'$ exists [38].

### 2. Shannon Expansion and ROBDDs
* **Shannon Expansion:** The golden rule for decomposing any Boolean function $f$ by branching on a variable $x_i$ [38]:
  $$f = (\neg x_i \land f|_{x_i = 0}) \;\lor\; (x_i \land f|_{x_i = 1})$$
  *Plain-English reading:* **"Either $x_i$ is 0 and we use the simplified function $f|_{x_i=0}$ (dashed `low` branch), or $x_i$ is 1 and we use $f|_{x_i=1}$ (solid `high` branch)."**
* **OBDD (*Ordered Binary Decision Diagram*):** A Directed Acyclic Graph (DAG) with two terminal leaves `0` and `1`, where **every** root-to-leaf path tests variables strictly in the **same fixed order** $\pi = (x_1 < x_2 < \dots < x_n)$ (it never tests $x_2$ before $x_1$ on one branch and $x_1$ before $x_2$ on another!) [38].
* **ROBDD (*Reduced Ordered BDD*):** An OBDD maximally reduced by two simple rules until no further reduction applies [38].
* **Canonicity (Bryant's Theorem, 1986):** Once variable order $\pi$ is fixed, every Boolean function has a **unique** ROBDD! Even if two formulas look completely different syntactically (such as $\neg(a \lor b)$ and $\neg a \land \neg b$), their ROBDD will be **the exact same pointer in memory** [38]!

### 3. Symbolic CTL Verification and Predecessors
* **Existential Pre-Image ($\text{Pre}_\exists(Z)$):** The set of states that can take 1 step into set $Z$ (the semantics of `EX`!) [38].
* **Symbolic Fixed Point:** Computing `EF`, `AF`, `EG`, `AG` by iterating $\text{Pre}_\exists$ over ROBDDs until the set stops changing ($Z_{k+1} = Z_k$) [38].
* **IC3 / PDR (*Property Directed Reachability*):** A modern SAT/SMT-based algorithm available in **nuXmv** that synthesizes inductive invariants frame by frame without building giant ROBDDs or unrolling the system [1].

---

## 1. Step by Step: From Shannon Tree to Canonical ROBDD

Let us construct **step by step** the ROBDD for the Boolean function $f(x_1, x_2, x_3) = (x_1 \land x_2) \lor x_3$ under the fixed order $x_1 < x_2 < x_3$:

### Step 1: Complete Decision Tree (Shannon Expansion)
The full tree for 3 variables has $1 + 2 + 4 = 7$ internal nodes and 8 leaves at the bottom:
* Level 1 (`x1`):
  * If `x1 = 0`, $f$ simplifies to `(0 ∧ x2) ∨ x3 = x3`. In the raw tree we still test `x2`:
    * `x1=0, x2=0`: `x3=0 -> 0`, `x3=1 -> 1`
    * `x1=0, x2=1`: `x3=0 -> 0`, `x3=1 -> 1`
  * If `x1 = 1`, $f$ simplifies to `x2 ∨ x3`:
    * `x1=1, x2=0`: `x3=0 -> 0`, `x3=1 -> 1`
    * `x1=1, x2=1`: `x3=0 -> 1`, `x3=1 -> 1`

### Step 2: Apply the 2 Reduction Rules (Bottom-Up!)
1. **Rule 1 — Redundant Node Elimination:** If a node $v$ has `low(v) == high(v) = w` (meaning testing that variable does not change the outcome!), delete $v$ and redirect its parents straight to $w$ [38].
   * At the `x3` level under `(x1=1, x2=1)`: both `x3=0` and `x3=1` return **`1`**! So that `x3` node is redundant and disappears, pointing directly to leaf **`1`**!
   * The other three `x3` nodes return `0` when `x3=0` and `1` when `x3=1` (non-redundant).
2. **Rule 2 — Isomorphic Subgraph Sharing (*Merging*):** If two nodes test the same variable $x_i$, have the same `low`, and have the same `high`, merge them into a single node [38].
   * The three surviving `x3` nodes all have `low = 0` and `high = 1`! They merge into a **single shared `x3` node**!
3. **Repeat bottom-up at level `x2`:**
   * The left `x2` node (under `x1=0`) had both children pointing to that single `x3` node (`low == high == x3`)! By **Rule 1 (Elimination)**, that `x2` node is redundant and vanishes: the `low` edge of `x1` now points straight to `x3`!
   * The right `x2` node (under `x1=1`) has `low = x3` and `high = 1` (distinct, so it survives).

**Final Result:** From 7 internal nodes + 8 leaves (15 nodes), the ROBDD compressed down to just **3 internal nodes (`x1`, `x2`, `x3`) + 2 terminals (`0`, `1`) = 5 nodes**!

```mermaid
flowchart TD
    subgraph Tree ["1. Raw Decision Tree (7 internal nodes)"]
        A1((x1)) -.->|0| B0((x2))
        A1 -->|1| B1((x2))
        B0 -.->|0| C0((x3))
        B0 -->|1| C1((x3))
        B1 -.->|0| C2((x3))
        B1 -->|1| C3((x3))
    end
    subgraph ROBDD ["2. Reduced ROBDD (3 internal nodes + 2 leaves)"]
        R1((x1)) -.->|"0 (low)"| R3((x3))
        R1 -->|"1 (high)"| R2((x2))
        R2 -.->|"0"| R3
        R2 -->|"1"| T1["1"]
        R3 -.->|"0"| T0["0"]
        R3 -->|"1"| T1
    end
```

### Consequences of Canonicity ($O(1)$!)
Because every ROBDD lives in a single *unique table*:
* **Testing whether $f \equiv g$:** $O(1)$—just check whether the root pointers are equal!
* **Testing whether $f$ is satisfiable ($f \neq \bot$):** $O(1)$—just check that the root is not terminal `0`!
* **Combining two BDDs (`f AND g`, `f OR g`):** memoized recursive `Apply` algorithm in $O(|B_f| \cdot |B_g|)$ [38].

---

## 2. The Catastrophic Effect of a Bad Variable Ordering

Not every ordering $\pi$ yields small BDDs! Consider the equality comparator of two $n$-bit vectors:
$$f(x_1, \dots, x_n, y_1, \dots, y_n) = (x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2) \land \dots \land (x_n \leftrightarrow y_n)$$

Let us compare step by step for **$n = 2$** ($f = (x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2)$) and then generalize:
1. **Good Ordering (Interleaved): $x_1 < y_1 < x_2 < y_2$**
   * `x1` tests whether $x_1 = 0$ or $1$, and immediately afterward `y1` checks if $y_1$ matches $x_1$.
   * If they mismatch ($x_1 \neq y_1$), it drops **immediately to terminal `0`**! If they match ($x_1 = y_1$), both paths merge into the **same** subproblem $(x_2 \leftrightarrow y_2)$!
   * Exact internal node count for $n=2$: 1 `x1` node + 2 `y1` nodes + 1 `x2` node + 2 `y2` nodes = **6 internal nodes** ($3n$ internal nodes for any $n$: **linear $O(n)$** growth!).
2. **Catastrophic Ordering (Grouped): $x_1 < x_2 < y_1 < y_2$**
   * The BDD must read all bits of $\vec{x}$ *before* seeing any bit of $\vec{y}$!
   * Therefore, at the cut between $x_2$ and $y_1$, the graph **cannot merge any paths**: it must "remember" all $2^n$ possible combinations $(00, 01, 10, 11)$ until it starts reading $\vec{y}$!
   * For $n=2$: 1 (`x1`) + 2 (`x2`) + 4 (`y1`) + 4 (`y2`) = **11 internal nodes**; for $n=30$ bits, the good ordering uses **$90$ nodes**, while the bad ordering blows up to **$> 2^{30} \approx 1\text{ billion}$ nodes** (**exponential $O(2^n)$**)! [38]

Worse still: Bryant proved that **binary multiplication** ($z = x \times y$) requires exponential BDD size under **any** variable ordering—the historical reason SAT-based BMC (Module 02) was invented [38].

---

## 3. Symbolic CTL Checking via Fixed Points and NuSMV

To decide a CTL formula using only ROBDDs, the checker computes the state set $\text{Sat}(\Phi)$ (represented by its characteristic function) bottom-up [38]:

* **Existential Pre-Image (`EX`):**
  $$\text{Sat}(\text{EX}\,\Phi) = \text{Pre}_\exists(\text{Sat}(\Phi)) = \{ \vec{x} \mid \exists \vec{x}'.\; \Delta(\vec{x}, \vec{x}') \land \chi_{\text{Sat}(\Phi)}(\vec{x}') \}$$
  *Plain-English reading:* **"The current states $\vec{x}$ for which there exists some next state $\vec{x}'$ reachable via transition $\Delta$ that belongs to $\text{Sat}(\Phi)$."** (Quantifier elimination $\exists v. g$ is computed directly on the BDD via $g|_{v=0} \lor g|_{v=1}$.)
* **Step-by-Step Fixed Point Example for `EF error` ($\text{E}[\top \, U \, \text{error}]$):**
  * Start with states already in error (0 steps): $Z_0 = \text{Sat}(\text{error})$.
  * Iteration 1 (within 1 step of error): $Z_1 = Z_0 \cup \text{Pre}_\exists(Z_0)$.
  * Iteration $k+1$: $Z_{k+1} = Z_k \cup \text{Pre}_\exists(Z_k)$.
  * Once $Z_{k+1} = Z_k$ (tested in **$O(1)$** by comparing ROBDD pointers!), we stop: $Z_k$ holds **all** states that can reach `error`. Simply test in $O(1)$ whether $\chi_{\text{Init}} \land \chi_{Z_k} \equiv \bot$ [38]!

#### Concrete 2-Bit Fixed-Point Trace $(x_1, x_2)$
Consider a small 4-state system $\{00, 01, 10, 11\}$ where `Init = {00}` ($\chi_{\text{Init}} = \neg x_1 \land \neg x_2$), `error = {11}` ($\chi_{\text{error}} = x_1 \land x_2$), and the only transitions are $00 \to 01 \to 11$ and $10 \to 10$:
1. **Encoding $\Delta(\vec{x}, \vec{x}')$:**
   $$\Delta \equiv (\neg x_1 \land \neg x_2 \land \neg x_1' \land x_2') \;\lor\; (\neg x_1 \land x_2 \land x_1' \land x_2') \;\lor\; (x_1 \land \neg x_2 \land x_1' \land \neg x_2')$$
2. **$Z_0 = \text{Sat}(\text{error})$:** $\chi_{Z_0} = x_1 \land x_2$ (set $\{11\}$).
3. **$Z_1 = Z_0 \cup \text{Pre}_\exists(Z_0)$:** Which state goes to $11$? Only $01$! Thus $\chi_{Z_1} = (x_1 \land x_2) \lor (\neg x_1 \land x_2) = x_2$ (notice how the BDD simplifies $\{01, 11\}$ to just bit `x2`!).
4. **$Z_2 = Z_1 \cup \text{Pre}_\exists(Z_1)$:** Which state goes to $\{01, 11\}$? State $00$! Thus $\chi_{Z_2} = x_2 \lor (\neg x_1 \land \neg x_2) = \neg x_1 \lor x_2$ (set $\{00, 01, 11\}$).
5. **$Z_3 = Z_2 \cup \text{Pre}_\exists(Z_2)$:** No new states ($10$ only goes to $10$). Hence **$Z_3 = Z_2$** (fixed point!).
6. **Decision:** $\chi_{\text{Init}} \land \chi_{Z_2} = (\neg x_1 \land \neg x_2) \land (\neg x_1 \lor x_2) \neq \bot$ (`00` is in `EF error`!) $\implies$ **`EF error` is TRUE** (`AG !error` is FALSE)! All without enumerating paths!

### 3.1 Complete NuSMV Example (`arbiter.smv`)

```nusmv
-- arbiter.smv — Synchronous round-robin priority arbiter for 3 clients
MODULE client(grant)
VAR
  state : {idle, requesting, critical};
ASSIGN
  init(state) := idle;
  next(state) := case
    state = idle       : {idle, requesting}; -- Client may request access or stay idle
    state = requesting : grant ? critical : requesting; -- Enters if granted
    state = critical   : {critical, idle};   -- Exits once work completes
  esac;
DEFINE
  req := (state = requesting);               -- Combinational macro

MODULE main
VAR
  token : 0..2;                              -- Rotating priority pointer
  c0 : client(grant0);
  c1 : client(grant1);
  c2 : client(grant2);
DEFINE
  grant0 := (c0.req) & (token = 0 | (!c1.req & !c2.req));
  grant1 := (c1.req) & (token = 1 | (!c0.req & !c2.req));
  grant2 := (c2.req) & (token = 2 | (!c0.req & !c1.req));
ASSIGN
  init(token) := 0;
  next(token) := (token + 1) mod 3;

-- Mutual Exclusion (CTL Safety)
CTLSPEC AG !(c0.state = critical & c1.state = critical)
CTLSPEC AG !(c0.state = critical & c2.state = critical)

-- Liveness: every request eventually enters (depends on rotating token!)
CTLSPEC AG (c0.state = requesting -> AF c0.state = critical)

-- Resetability (exclusive to CTL!)
CTLSPEC AG EF (c0.state = idle & c1.state = idle & c2.state = idle)
```

Run with `NuSMV -dynamic arbiter.smv` (`-dynamic` enables automatic BDD variable reordering via *sifting*). In its modern successor **nuXmv**, when models grow large or use unbounded integers, you can switch from the BDD engine to SAT/SMT using `go_msat` and `check_invar_ic3` via the **IC3/PDR** algorithm [1].

---

## 4. Critical Pitfalls

1. **Monolithic Transition Relation $\Delta$ Blowup:** Even when state sets $Z_k$ are small, building a single giant ROBDD for the entire circuit $\Delta(\vec{x}, \vec{x}')$ can exhaust RAM. NuSMV avoids this by keeping $\Delta$ *conjunctively partitioned* [38].
2. **Assuming LTL in NuSMV Has Linear Cost Like CTL:** NuSMV checks LTL by translating $\neg\varphi$ into a symbolic *tableau* (which can grow up to $2^{O(|\varphi|)}$) and reducing to the fair CTL query `EG TRUE`. For pure CTL, the algorithm is linear in $|\Phi|$ [38].
3. **Cyclic Dependency in `DEFINE`:** `DEFINE` creates instantaneous current-state macros (like combinational wires); defining `a := b;` and `b := !a;` without going through `next()` triggers an immediate combinational-loop error.

---

## 5. Lab Guide (Week 17)

Based on the Week 17 lab guide [1, 38]:

1. **Manual ROBDD Reduction:**
   * Build on paper the ROBDD for $(x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2)$ under the interleaved order $(x_1, y_1, x_2, y_2)$ and under the grouped order $(x_1, x_2, y_1, y_2)$, annotating each application of Rules 1 and 2 and counting the final internal nodes (6 vs. 11) [38].
2. **Scalability in NuSMV / nuXmv:**
   * Install **NuSMV** or **nuXmv** and scale `arbiter.smv` to $N = 3, 6, 10, 14$ clients.
   * Compare runtime and total allocated BDD nodes (using interactive mode `NuSMV -int` and `print_bdd_stats`) with and without `-dynamic` [1].

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Ch. 6: *Symbolic Model Checking*).

---

## Navigation

* **Top:** [Stage 09 Index](./README.md)
* **Next:** [02 — Bounded Model Checking (BMC) & k-Induction](./02-bounded-model-checking-and-k-induction.md)
