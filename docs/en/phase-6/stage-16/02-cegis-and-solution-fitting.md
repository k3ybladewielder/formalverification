# 02 — CEGIS Inductive Loop & *Solution Fitting*

[Stage 16 Index](./README.md) | [Previous: 01 — SyGuS Formulation: 2nd-Order Logic & Grammars (CFGs)](./01-sygus-formulation-and-cfgs.md) | [Next: 03 — cvc5 (SyGuS-IF), Rosette & Formulation Impact (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md)

---

In the previous module we formulated the SyGuS problem as $\exists f \in L(G) \, \forall \vec{x}. \; P[f, \vec{x}]$. Although the formula is elegant, standard SMT solvers (such as Z3 and cvc5 in default mode) excel at solving **first-order** formulas without quantifier alternation, yet stall when asked to solve $\exists f \, \forall \vec{x}$ directly in one shot [7, 25, 61]. The algorithm that made SyGuS practical is **CEGIS** (*Counter-Example Guided Inductive Synthesis*), complemented in **cvc5** by modern enumeration, unification, and ***solution fitting*** strategies [7, 25, 59, 61]. This module explains CEGIS from scratch and traces **4 complete iterations** step by step.

## Core Concepts & Terminology

### 1. The Two Agents of CEGIS
* **CEGIS (*Counter-Example Guided Inductive Synthesis*):** Ping-pong architecture that splits the hard $\exists f \, \forall \vec{x}$ alternation into two much simpler problems run in a loop [7, 25, 59, 61]:
  * **Learner / Synthesizer:** Proposes a concrete candidate program $f_t \in L(G)$ that works **only** on a small finite test set $E_t$ (with zero $\forall \vec{x}$!).
  * **Verifier / SMT Oracle:** Receives the concrete candidate $f_t$ (eliminating $\exists f$!) and asks the SMT solver whether there exists **any** input $\vec{x}^*$ in the entire universe where $f_t$ fails.
* **Example Set ($E_t$):** Finite collection of concrete inputs known at iteration $t$ (e.g., $E_2 = \{(0,0), (1,0)\}$).
* **Counterexample ($\vec{x}^*$):** Concrete input found by the *Verifier* when $\exists \vec{x}. \; \neg P[f_t, \vec{x}]$ is **SAT**, proving candidate $f_t$ still has a bug and adding $\vec{x}^*$ to $E_{t+1}$ [25, 61].

### 2. Internal Learner Techniques
* **Enumerative Synthesis (*Bottom-Up* / *Top-Down*):** Builds expressions from grammar $G$ in increasing order of size (1 node, 2 nodes, 3 nodes, ...) [59, 60].
* **Observational Equivalence:** Smart pruning during enumeration: if two distinct subexpressions (such as `x + 0` and `x`) evaluate to the exact **same** values on every point currently in $E_t$, the *Learner* discards the larger one and keeps only the smaller one [59, 60].
* **Unification-Based Synthesis (*Divide-and-Conquer*):** Learns simple expressions that work on subsets of $E_t$ and then synthesizes `if` (`ite`) conditions separating and unifying those expressions into a decision tree [59].
* ***Solution Fitting* via Matching and Rewriting:** Advanced technique in **cvc5** where the engine first finds a mathematically valid solution $f_{\text{sem}}$ while *ignoring* the awkward syntactic constraints of grammar $G$, and then uses pattern matching and equivalence rules of theory $T$ to rewrite it until it fits inside $L(G)$ [7, 59].

---

## 1. How CEGIS Breaks the $\exists f \, \forall \vec{x}$ Alternation

Compare **CEGIS** with **CEGAR** (Stage 10): in CEGAR we refined an *abstraction* of an existing system by discarding spurious paths; in **CEGIS** we refine a *candidate program* $f_t \in L(G)$ by accumulating real edge cases discovered by the SMT verifier [7, 25, 61].

| Criterion | **CEGAR** (Stage 10 — Verification) | **CEGIS** (Stage 16 — Synthesis) |
| :--- | :--- | :--- |
| **Refined Object** | Abstraction of an *already written* program | Candidate program $f_t \in L(G)$ *being invented* [61] |
| **Role of Counterexample** | Spurious path $\implies$ adds abstraction predicate | Concrete input $\vec{x}^* \implies$ added to $E_{t+1}$ [25] |
| **Termination (`OK`)** | Abstract model cannot reach error | *Verifier* returns **UNSAT** for $\exists \vec{x}.\, \neg P[f_t, \vec{x}]$ [7] |

At each iteration $t = 1, 2, \dots$:

1. **Learner Step (Inductive — no $\forall$):** Search for $f_t \in L(G)$ such that:
   $$\bigwedge_{\vec{x}_i \in E_t} P[f_t, \vec{x}_i]$$
   **How to read this in plain English:** *"Find any small expression in grammar $G$ that gets **every** test case accumulated in $E_t$ right so far."* If none exists, the problem is **`infeasible`**.
2. **Verifier Step (Deductive — no $\exists f$):** Substitute $f$ with the concrete code of $f_t$ and ask the SMT solver:
   $$\exists \vec{x}. \;\; \neg P[f_t, \vec{x}]$$
   **How to read this in plain English:** *"Is there any input $\vec{x}$ anywhere in the mathematical domain for which this candidate $f_t$ violates the specification?"*
   * **If `SAT`:** The solver returns a concrete counterexample $\vec{x}^*$. We update $E_{t+1} = E_t \cup \{\vec{x}^*\}$ and return to the *Learner*!
   * **If `UNSAT`:** No failure exists anywhere in the universe! Hence $\forall \vec{x}. \, P[f_t, \vec{x}]$ is **mathematically proved**, and the algorithm returns $f_t$ [7, 61].

*(Why does this work so well in practice? Because checking $\exists \vec{x}. \, \neg P[f_t, \vec{x}]$ for a fixed program $f_t$ is a standard **1st-order** SMT query solved in milliseconds by `cvc5` and `Z3`, while searching for $f_t$ only over the few points in $E_t$ eliminates universal quantifiers $\forall \vec{x}$ inside the synthesizer!)*

### What Happens When $E_t$ Starts Empty ($E_0 = \emptyset$)?
In the first round, when no examples exist yet ($E_0 = \emptyset$), the *Learner* picks the syntactically simplest expression in grammar $G$ (for example, constant `0` or the first variable `x`), sends it to the *Verifier*, and the *Verifier* itself generates the first counterexample $\vec{x}_1^*$—without requiring the programmer to hand-write seed tests!

```mermaid
sequenceDiagram
    autonumber
    participant L as "Learner (Searches f_t in L(G))"
    participant E as "Example Set E_t"
    participant V as "Verifier (SMT Oracle)"

    Note over L,V: Start with E_1 = {(0, 0)} (or initial seed example)
    L->>E: Reads current examples E_t
    L->>L: Finds smallest f_t in L(G) passing all x in E_t
    alt No f_t in L(G) passes E_t
        L-->>V: Terminates: INFEASIBLE
    else Candidate f_t found
        L->>V: Sends concrete candidate f_t
        V->>V: Solves exists x . not P[f_t, x]
        alt UNSAT (no counterexample in the entire universe!)
            V-->>L: PROOF COMPLETE -> Returns f_t
        else SAT (found counterexample x*)
            V-->>E: Adds x* to E_{t+1} = E_t U {x*}
            Note over L,V: Next iteration: f_t can never be proposed again!
        end
    end
```

---

## 2. Step-by-Step Worked Example: 4 Complete CEGIS Iterations

Let us trace by hand **4 real iterations** of the CEGIS loop to synthesize `max2(x, y)` in `LIA` (from Module 01), where the specification is:

$$P[f, x, y] \;\equiv\; (f(x, y) \ge x) \;\land\; (f(x, y) \ge y) \;\land\; \bigl(f(x, y) = x \lor f(x, y) = y\bigr)$$

and grammar $G$ allows `x`, `y`, `0`, `(+ Start Start)`, and `(ite (<= Start Start) Start Start)`, enumerated by increasing syntax-tree size (1 node $\to$ 3 nodes $\to$ 5 nodes, ...).

| Iteration $t$ | Example Set $E_t$ | Candidate Proposed by *Learner* ($f_t$) | *Verifier* Query ($\exists x, y.\; \neg P[f_t, x, y]$) | Counterexample $\vec{x}^*$ / Verdict |
| :--- | :--- | :--- | :--- | :--- |
| **$t = 1$** | $\{(0, 0)\}$ | **`0`** (size 1; at $(0,0)$ yields $0$, satisfying $0 \ge 0$ and $0=0$) | Checks $f_1(x, y) = 0$: is there $(x, y)$ with $0 < x$ or $0 < y$? | **SAT!** Counterexample **$(1, 0)$** (since $0 \ge 1$ is false) |
| **$t = 2$** | $\{(0, 0), (1, 0)\}$ | **`x`** (size 1; `0` fails on $(1,0)$; `y` gives $0 < 1$; **`x`** gives $0$ and $1$ — passes both!) | Checks $f_2(x, y) = x$: is there $(x, y)$ where $x < y$? | **SAT!** Counterexample **$(0, 1)$** (since $0 \ge 1$ is false) |
| **$t = 3$** | $\{(0, 0), (1, 0), (0, 1)\}$ | **`(+ x y)`** (size 3; all size-1 terms fail; `(+ x y)` yields $0, 1, 1$ on the 3 points — *overfitting*!) | Checks $f_3(x, y) = x + y$: is there $(x, y)$ where $x+y \neq x$ and $x+y \neq y$? | **SAT!** Counterexample **$(1, 1)$** (since $1+1 = 2 \notin \{1\}$) |
| **$t = 4$** | $\{(0, 0), (1, 0), (0, 1), (1, 1)\}$ | **`(ite (<= x y) y x)`** (`(+ x y)` fails on $(1,1)$; on all 4 points, `ite` gives $0, 1, 1, 1$) | Checks $f_4(x, y) = \text{ite}(x \le y, y, x)$ across all of $\mathbb{Z}^2$ | **UNSAT!** No failure exists. **Solution proved!** |

**What are the key takeaways from this table?**
1. At **Iteration 3**, spurious candidate `(+ x y)` passed all 3 initial test points cleanly—a crystal-clear example of an **inductive false positive (*overfitting*)**! Without the SMT *Verifier* to produce $(1, 1)$, tests built solely around those 3 examples would never catch the bug.
2. At **Iteration 4**, when the *Verifier* returns **UNSAT**, we obtain a **deductive mathematical proof** valid for all infinitely many pairs $(x, y) \in \mathbb{Z}^2$—just like a Hoare-logic proof [7, 61].
3. **Guaranteed monotonic progress over finite candidates:** Because every counterexample $\vec{x}^*$ is retained in $E_{t+1}$, no wrong candidate $f_t$ can ever be proposed again by the *Learner* in future iterations—the set of candidates consistent with $E_t$ shrinks strictly at every step!

### Visualizing CEGIS Progress Step by Step

```mermaid
flowchart LR
    S1["E1 = {(0,0)} -> f1 = 0"] -->|"Verifier: fails on (1,0)"| S2["E2 = {..,(1,0)} -> f2 = x"]
    S2 -->|"Verifier: fails on (0,1)"| S3["E3 = {..,(0,1)} -> f3 = x+y (overfit!)"]
    S3 -->|"Verifier: fails on (1,1)"| S4["E4 = {..,(1,1)} -> f4 = ite(x<=y,y,x)"]
    S4 -->|"Verifier: UNSAT!"| OK["Solution Proved for All (x, y) in Z^2"]
```

---

## 3. How `cvc5`'s Learner Scales: Pruning, Unification, and *Solution Fitting*

In practice, bit-vector or integer grammars contain millions of small expressions. **cvc5** combines three techniques so the *Learner* does not get bogged down in brute force [7, 59]:

### 3.1 Observational Equivalence and Symmetry Breaking
Suppose $E_2 = \{(0, 0), (1, 0)\}$ and the *Learner* has already evaluated term `x` (whose output vector on $E_2$ is `[0, 1]`). When constructing size-3 terms:
* Term `(+ x 0)` also evaluates to `[0 + 0, 1 + 0] = [0, 1]` on $E_2$!
* By **observational equivalence**, any larger expression using `(+ x 0)` will produce the exact same values on $E_2$ as simply using `x`. Therefore, `(+ x 0)` is pruned immediately and never spawns child subtrees [59, 60].
* By **symmetry breaking**, commutative expressions like `(+ a b)` and `(+ b a)` or `bvand a a` are filtered syntactically before even being evaluated [59]. Here are the main filters applied in `cvc5`:
  * **Commutativity (`+`, `*`, `bvand`, `bvor`, `bvxor`, `=`):** only emits `op(a, b)` if $\text{id}(a) \le \text{id}(b)$ (eliminates half of all binary trees!).
  * **Idempotence & Absorption:** blocks `(bvand a a)`, `(bvor a a)`, `(ite c t t)`, and `(- a a)`.
  * **Identity Elements:** blocks `(+ a 0)`, `(bvand a #xFF)`, and `(bvor a #x00)`.

The table below illustrates pruning by **observational equivalence** on $E_2 = \{(0,0), (1,0)\}$ during *bottom-up* enumeration:

| Generated Term | Size (Nodes) | Output Signature on $E_2$ | *Learner* Decision | Reason |
| :--- | :--- | :--- | :--- | :--- |
| `0` | 1 | `[0, 0]` | **Kept** | First representative of `[0, 0]` |
| `x` | 1 | `[0, 1]` | **Kept** | First representative of `[0, 1]` |
| `y` | 1 | `[0, 0]` | **Pruned!** | Same output `[0, 0]` as `0` on $E_2$ (note: if `y` is needed later in $E_3$, it re-enters!) |
| `(+ x 0)` | 3 | `[0, 1]` | **Pruned!** | Redundant with `x` |
| `(+ x x)` | 3 | `[0, 2]` | **Kept** | New observable behavior `[0, 2]` |

*(Important note on completeness:* When $E_2$ grows to $E_3 = \{(0,0), (1,0), (0,1)\}$, the signature of `y` changes to `[0, 0, 1]`, which differs from `0`'s signature `[0, 0, 0]`! Thus the observational equivalence table is recomputed per CEGIS iteration, bringing `y` back as soon as it becomes observationally distinct!)*

### 3.2 Unification-Based Synthesis (*Divide-and-Conquer*)
If we want to synthesize `max3(x, y, z)` or a 5-bracket tax function, waiting for enumeration to build a tree with 4 nested `ite`s all at once is infeasible. The **unification**-based algorithm (inspired by *EUSolver*) splits the task into two much faster steps [59]:
1. **Find pure term building blocks:** For each subset of points in $E_t$, the *Learner* discovers small `ite`-free terms that succeed on that subset (e.g., term `x` succeeds when $x$ is largest; `y` succeeds when $y$ is largest; `z` succeeds when $z$ is largest).
2. **Unify via a decision tree (`ite`):** Using boolean predicates from `StartBool` (such as `(<= x y)`), a decision-tree learning procedure finds the most compact condition separating the subsets and stitches the blocks into `(ite (<= x y) (ite (<= y z) z y) (ite (<= x z) z x))` [59].

**Concrete Unification Example on $E_4 = \{(0,0), (1,0), (0,1), (1,1)\}$ (for `max2`):**
* **Term `x` covers:** $\{(0,0), (1,0), (1,1)\}$ (3 of the 4 examples!);
* **Term `y` covers:** $\{(0,0), (0,1), (1,1)\}$ (3 of the 4 examples!);
* **Learned separating predicate:** `(<= x y)` is **false** at $(1,0)$ (where only `x` works) and **true** at $(0,1)$ (where only `y` works)!
* **Immediate decision-tree result:** `(ite (<= x y) y x)`, built directly without enumerating giant trees of size 7+!

### 3.3 *Solution Fitting* via Matching and Rewriting in `cvc5`
One of **cvc5**'s most powerful recent innovations is ***Solution Fitting*** [7, 59]: often the SMT solver can solve $\exists f \, \forall \vec{x}. \, P[f, \vec{x}]$ **very quickly** when we ignore grammar $G$, obtaining an unrestricted semantic solution $f_{\text{sem}}$—except $f_{\text{sem}}$ uses operators forbidden by $G$!

```mermaid
flowchart LR
    Prob["SyGuS Problem (Spec P + Restricted Grammar G)"] --> Free["1. Solves Spec Without G Constraints -> Free Solution f_sem"]
    Free --> Check{"Is f_sem already in L(G)?"}
    Check -->|"Yes"| Done["Returns f_sem Directly!"]
    Check -->|"No (uses forbidden operators)"| Match["2. Pattern Matching + Rewrite Rules in T"]
    Match --> Fit["Adapts Subterms to Fit Productions of G"]
    Fit --> Done2["Final Solution f in L(G) Provably Equivalent"]
```

**Example 1 of *Solution Fitting* in Linear Arithmetic (`LIA`):**
* Suppose grammar $G$ only allows `x`, `0`, `1`, and addition `+` (`Start -> x | 0 | 1 | (+ Start Start)`), **forbidding** multiplication `*` and constants larger than `1`.
* The specification asks for $f(x) = 3x + 2$. Ignoring $G$, quantifier elimination or SMT unification quickly finds $f_{\text{sem}}(x) = 3 \cdot x + 2$, which is semantically perfect yet **illegal** in $L(G)$ because it contains `*`, `3`, and `2`!
* The ***solution fitting*** engine steps in, applying **pattern matching and algebraic rewriting** modulo theory `LIA` [7]:
  1. Rewrites `3 * x` as `x + x + x` (using only `+`, which is in $G$!);
  2. Rewrites constant `2` as `1 + 1` (using `1` and `+`, both in $G$!);
  3. Obtains `(+ (+ x x) (+ x (+ 1 1)))`, which belongs 100% to $L(G)$—in milliseconds, without blindly enumerating thousands of syntax trees!

**Example 2 of *Solution Fitting* in Bit-Vectors (`BV`):**
Suppose we want to double a byte `x` (`f(x) = 2 * x mod 256`), while grammar $G$ permits only shifts `bvshl` and constant `#x01` (forbidding `bvmul` and `bvadd`).
1. The unrestricted SMT solver first finds $f_{\text{sem}}(x) = \text{bvmul}(x, \text{#x02})$.
2. The matching algorithm recognizes pattern $\text{bvmul}(t, 2^k)$ in theory `BV` and applies the exact rewrite rule $\text{bvmul}(t, 2^k) \leadsto \text{bvshl}(t, k)$ with $k = 1$ [7].
3. Result fitted cleanly into $L(G)$: `(bvshl x #x01)`!

**Why does `cvc5` combine CEGIS, Unification, and *Solution Fitting*?**
No single engine wins across all theories alone:
* For piecewise functions (nested `ite`s over `LIA`), **Unification** wins by a wide margin;
* For tight algebraic restrictions in the grammar (such as forbidding `*` or allowing only `bvshl`), ***Solution Fitting*** via matching and rewriting avoids syntactic search blowup [7, 59];
* For short branchless *bit-twiddling* tricks, **bottom-up enumeration with observational equivalence** discovers compact identities in milliseconds [59, 60].

On the `cvc5` command line, these strategies can be observed and compared directly:
```bash
# Default mode (combines smart enumeration, unification, and solution fitting)
cvc5 --lang=sygus2 problem.sy
# Force fast enumeration or explicit unification mode for comparative study
cvc5 --lang=sygus2 --sygus-enum=fast problem.sy
```

---

## 4. Practical Limitations of CEGIS & Detecting `infeasible`

Although CEGIS brilliantly resolves the $\exists\forall$ alternation, it exhibits three real-world synthesis engineering challenges [7, 59, 60]:
1. **Counterexample Quality:** If the oracle returns uninformative counterexamples one after another (`x = 0`, `x = 1`, `x = 2`, ...), CEGIS can require dozens of iterations (though `cvc5` uses heuristics and counterexample generalization to mitigate this) [59].
2. **Infeasibility on Infinite Domains (`infeasible`):** When $L(G)$ is **finite** (bounded depth) or when even on the finite points $E_t$ no term in $L(G)$ can satisfy $\bigwedge_{\vec{x}_i \in E_t} P[f_t, \vec{x}_i]$ (for example, trying to synthesize an increasing function from a grammar containing only constant `0`), the *Learner* immediately proves `infeasible`. Conversely, if both $L(G)$ and the domain (`Int`) are infinite, search may diverge without recognizing that no solution exists.
3. **Extreme Sensitivity to Formulation:** How you write the problem (pure SyGuS vs. structured *sketching*) shifts search times by orders of magnitude—the exact topic of Module 03 (`#10578`) [62].

### Tracing Exercise (Week 31)
Simulate by hand the first **3 CEGIS iterations** to synthesize $f(x) = |x|$ (*absolute value* in `LIA`) with $P[f, x] \equiv (f(x) \ge x) \land (f(x) \ge -x) \land (f(x) = x \lor f(x) = -x)$, starting from $E_1 = \{0\}$ and candidates ordered by size `0`, `x`, `(- x)`, `(ite (<= 0 x) x (- x))`. Build the complete table (Iteration $t$, $E_t$, Candidate $f_t$, Counterexample $x^*$) and verify how `(ite (<= 0 x) x (- x))` closes with **UNSAT**!

| Iteration | $E_t$ | Candidate $f_t$ | SMT *Verifier* Result |
| :--- | :--- | :--- | :--- |
| **$t = 1$** | $\{0\}$ | `0` | **SAT** ($x^* = 1$, since $0 \ge 1$ fails) |
| **$t = 2$** | $\{0, 1\}$ | `x` | **SAT** ($x^* = -1$, since $-1 \ge 1$ fails) |
| **$t = 3$** | $\{0, 1, -1\}$ | **`(ite (<= 0 x) x (- x))`** | **UNSAT!** Proved for all $x \in \mathbb{Z}$! |

> [!TIP]
> **Why didn't `(- x)` pass at $t = 3$?** Because on $E_3 = \{0, 1, -1\}$, `(- x)` returns `-1` for $x = 1$, failing condition $f(1) \ge 1$! Thus the *Learner* jumps straight to the conditional term and the *Verifier* closes with **UNSAT** already on the 3rd iteration!

---

## References

* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis* — [Leanpub](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)
* **[60]** *Search-based Program Synthesis* (Alur et al., CACM 2018) — [PDF](https://www.cis.upenn.edu/~alur/CACM18.pdf)
* **[61]** *Lecture 7: Synthesis with constraints* — MIT CSAIL (Armando Solar-Lezama) — [MIT](https://people.csail.mit.edu/asolar/SynthesisCourse/Lecture7.htm)
* **[62]** *SyGuS vs. Rosette performance #10578* — cvc5 — [GitHub Discussions](https://github.com/cvc5/cvc5/discussions/10578)

---

## Navigation

* **Up:** [Stage 16: Program Synthesis & Capstone](./README.md)
* **Previous:** [01 — SyGuS Formulation: 2nd-Order Logic & Grammars (CFGs)](./01-sygus-formulation-and-cfgs.md)
* **Next:** [03 — cvc5 (SyGuS-IF), Rosette & Formulation Impact (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md)
