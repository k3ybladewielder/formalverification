# 01 — CEGAR Loop, Lazy Abstraction & Craig Interpolation (CPAchecker)

[Stage 10 Index](./README.md) | [Next: 02 — Timed Automata, Zone Matrices (DBMs) & UPPAAL](./02-timed-automata-and-uppaal.md)

---

In Stage 09, **CBMC** verified C code by unrolling loops up to a fixed bound `--unwind N`. Now imagine a C server or OS driver with a loop `while (nondet()) { ... }` whose iteration count has **no known upper bound**: it might run 3 times, 1 million times, or infinitely many times! If you run CBMC with `--unwind 10`, it only proves safety up to 10 iterations; if you pass `--unwinding-assertions`, CBMC simply fails saying *"the loop may exceed 10 iterations!"*

How can we verify a C program whose state space is **infinite** completely automatically? The breakthrough solution used by tools such as **SLAM** (Microsoft), **BLAST**, and **CPAchecker** (a perennial SV-COMP champion) is called **CEGAR** (*Counterexample-Guided Abstraction Refinement*): we start with a **tiny, drastically simplified Boolean version** of the program and, whenever that simplification produces a false alarm, we use mathematical logic (**Craig Interpolation**) to automatically learn *only* the missing detail [1, 5].

---

## Concepts and Terminology

### 1. Boolean Abstraction and Spurious Counterexamples
* **Predicate Abstraction:** Instead of tracking exact 32-bit integers (4 billion possible values per variable!), we track only a small set of true/false questions called **predicates**, such as $P = \{ \text{lock == 1}, \; \text{x >= 0} \}$ [1]. With $m$ predicates, there are at most $2^m$ abstract states per line of code!
* **Sound Over-Approximation:** When a needed predicate is not yet in $P$ (for example, $P = \emptyset$ initially), the abstraction treats `if (...)` branches as **nondeterministic choices** ("either branch may be taken!"). Consequently, the abstract model contains **all** real behaviors of the program *plus some extra impossible paths*. The golden payoff: if `ERROR` is unreachable in the abstract model, it is **100% impossible** in the real C program (*soundness*) [1]!
* **Spurious Counterexample:** A path to `ERROR` found by the checker in the abstract model that **could never actually execute** in the real C code because it violates value relationships ignored by the abstraction [1].

### 2. Refinement, Craig Interpolation, and *Lazy Abstraction*
* **CEGAR Loop:** Four automated steps in a cycle: **(1) Abstract** using current predicates $\to$ **(2) Model Check** the abstract model $\to$ **(3) Validate** the counterexample path in an SMT solver $\to$ **(4) Refine** predicates if the path is spurious [1].
* **Craig Interpolant:** Classical theorem of logic (William Craig, 1957): if two formulas $A$ and $B$ are mutually inconsistent ($A \land B$ is **UNSAT**), there necessarily exists an intermediate formula $I$ (the **interpolant**) mentioning **only variables common to both $A$ and $B$** such that $A \models I$ and $I \land B \models \bot$ [1].
  * *Plain-English reading:* **"$I$ is a concise summary of the past $A$ that is already strong enough to prove the future to the error ($B$) impossible, while forgetting stale temporary variables!"**
* **Lazy Abstraction and ARG:** Rather than rebuilding the entire abstract graph from scratch on every CEGAR iteration, tools like **BLAST** and **CPAchecker** maintain an **Abstract Reachability Graph (ARG)** and attach the new predicates from $I$ **locally**, only along nodes of the spurious path [1, 5].

---

## 1. The Complete CEGAR Loop Traced Step by Step (10-Line C Program)

Let us execute the entire CEGAR loop by hand on a real C program with a potentially unbounded loop:

```c
/* safe_loop.c — 10 lines of code with an unbounded loop */
int main(void) {
    int x = 1;
    int y = 0;
    while (__VERIFIER_nondet_int()) {
        y = x + 1;
        x = y;
    }
    if (x <= 0) {
        reach_error(); /* Line 10: We want to prove this is NEVER reached! */
    }
    return 0;
}
```
Notice why fixed *unwinding* fails here: the `while` loop can run $0, 1, 2, \dots, 10^{9}$ times! Let us see how **CPAchecker** proves safety in 2 rounds using CEGAR and Craig Interpolation:

```mermaid
flowchart TD
    P["C Program + Initial Precision P = {}"] --> ABS["1. Abstraction: Build ARG with current predicates"]
    ABS --> MC["2. Model Check: Is reach_error() reachable in ARG?"]
    MC -->|"No"| SAFE["TRUE: Program 100% Safe!"]
    MC -->|"Yes: Path π"| SMT["3. SMT Validation: Is SSA formula of π SAT?"]
    SMT -->|"SAT"| BUG["FALSE: Real Bug with Concrete Inputs!"]
    SMT -->|"UNSAT (Spurious!)"| CRAIG["4. Craig Interpolation: Compute I between A and B"]
    CRAIG -->|"Local Refinement on ARG"| ABS
```

### Round 1: Initial Abstraction ($P = \emptyset$) $\to$ Spurious Counterexample
1. **Abstract:** We start with zero predicates ($P = \emptyset$, initial abstract state is simply `true`). Knowing nothing about `x` and `y`, the checker treats `if (x <= 0)` as a free choice ("may be true or false!").
2. **Model Check on ARG:** The checker immediately finds a short path (0 `while` iterations) straight to the error:
   $$\pi_1 : \quad \ell_3\text{ (`x = 1`)} \longrightarrow \ell_4\text{ (`y = 0`)} \longrightarrow \text{exit while} \longrightarrow \ell_9\text{ assume(`x <= 0`)} \longrightarrow \text{reach\_error()}$$
3. **Validate $\pi_1$ in SMT:** Translate $\pi_1$ into SSA form (just as in Stage 09):
   $$\underbrace{(x_0 = 1) \land (y_0 = 0)}_{A \text{ (prefix before if)}} \;\land\; \underbrace{(x_0 \le 0)}_{B \text{ (suffix to error)}}$$
   * Is it satisfiable? **UNSAT!** (`1 <= 0` is false!). Thus $\pi_1$ is a **spurious counterexample**!
4. **Refine with Craig Interpolant:**
   * We have $A \equiv (x_0 = 1 \land y_0 = 0)$ and $B \equiv (x_0 \le 0)$.
   * What is the shared variable intersection? $\text{Vars}(A) \cap \text{Vars}(B) = \{x_0\}$ (notice $y_0$ does **not** appear in $B$, so the interpolant cannot mention $y_0$!).
   * We compute interpolant $I_1$: **`x_0 >= 1`** (or `x > 0` in the original variable).
   * Let us verify Craig's 3 laws [1]:
     1. $A \models I_1$: $(x_0 = 1 \land y_0 = 0) \implies x_0 \ge 1$? **Yes!**
     2. $I_1 \land B \models \bot$: $(x_0 \ge 1) \land (x_0 \le 0)$ is UNSAT? **Yes!**
     3. $\text{Vars}(I_1) \subseteq \{x_0\}$? **Yes!**
   * **Local ARG Refinement:** CPAchecker adds predicate **`x >= 1`** only to nodes along the branch from the start up to $\ell_9$! Now, taking 0 iterations directly from the start, `x >= 1` blocks `x <= 0`!

### Round 2: New Path Through the `while` Loop $\to$ Second Interpolant $\to$ Complete Proof!
1. **Model Check on ARG:** With `x >= 1` before the `while`, taking 0 iterations can no longer reach the error. But what about entering the `while` **1 time**? Inside the `while` body (`y = x + 1; x = y;`), the inner nodes still had empty precision, so the abstract model loses track of `x` after `x = y` and proposes path $\pi_2$ with 1 iteration:
   $$\pi_2 : \quad x_0 = 1 \to y_1 = x_0 + 1 \to x_1 = y_1 \to \text{assume}(x_1 \le 0) \to \text{reach\_error()}$$
2. **Validate $\pi_2$ in SMT:**
   * Split after `y_1 = x_0 + 1`:
     $A' \equiv (x_0 = 1 \land y_1 = x_0 + 1)$ and $B' \equiv (x_1 = y_1 \land x_1 \le 0)$.
   * $A' \land B'$ is **UNSAT**! Common boundary variable: $\text{Vars}(A') \cap \text{Vars}(B') = \{y_1\}$.
   * **Interpolant at the boundary after `y = x + 1`:** **`y_1 >= 1`** (or `y >= 1`, since $x_0 = 1 \implies y_1 = 2 \ge 1$, and `y_1 >= 1` contradicts $x_1 = y_1 \land x_1 \le 0$!).
   * At the next step (`x = y`), the interpolant is once again **`x >= 1`**!
3. **Fixed Point in ARG (*Covering*):**
   * On the next check, after `x = 1`, the node entering the `while` has abstract state `x >= 1`.
   * Traversing one iteration of the `while` brings us back to the loop header with abstract state **`x >= 1`**!
   * Because the new node at the loop back-edge (`x >= 1`) is **subsumed/covered** by the earlier loop-header node (`x >= 1`), CPAchecker **closes the loop in the ARG** (*covering*) and **stops unrolling** forever!
   * `reach_error()` becomes completely unreachable $\implies$ **`Verification result: TRUE`** for **infinitely many iterations** of `while`!

---

## 2. Real CPAchecker Example (SV-COMP Convention: `lock_protocol.c`)

In the annual **SV-COMP** competition, C benchmarks use `__VERIFIER_nondet_int()` for symbolic inputs and `reach_error()` for failures. Consider the classic locking protocol from **SLAM / BLAST / CPAchecker** [1, 5]:

```c
/* lock_protocol.c — SLAM / BLAST / CPAchecker style locking protocol */
extern int __VERIFIER_nondet_int(void);
extern void abort(void);
void reach_error() { abort(); }

int main(void) {
    int lock = 0;
    int new_val = __VERIFIER_nondet_int();
    int old_val;

    do {
        if (lock != 0) {
            reach_error(); /* Bug: double-lock! */
        }
        lock = 1;
        old_val = new_val;

        if (__VERIFIER_nondet_int()) {
            lock = 0;
            new_val++;
        }
    } while (new_val != old_val);

    /* Postcondition: upon exiting the loop, lock MUST be 1! */
    if (lock != 1) {
        reach_error();
    }
    return 0;
}
```

Run in the terminal:
```bash
cpachecker --predicateAnalysis lock_protocol.c
```
Within a few CEGAR iterations, Craig interpolants automatically synthesize the two key predicates `(lock == 1)` and `(new_val == old_val)`—capturing the invariant *"I only exit the loop when `new_val == old_val`, which only happens when `lock` stayed `1`"*—and return **`Verification result: TRUE`**! If we comment out `new_val++;`, the SMT validator finds a satisfiable path (exiting the loop with `lock == 0`) and returns **`Verification result: FALSE`** along with `Counterexample.1.txt`.

---

## 3. Critical Pitfalls

1. **Predicate Divergence:** Because verifying general C programs is undecidable (Phase 1), CEGAR is not guaranteed to terminate! On a loop `while (x < 1000) x++;`, a naive interpolator may discover `x != 0`, then `x != 1`, `x != 2`, ..., unrolling the loop a thousand times until timeout! Remedy: combine predicate analysis with numerical domains like intervals or octagons (Phase 4) [1, 5].
2. **Forgetting Which Specification Is Active in CPAchecker:** By default (`unreach-call.prp`), `--predicateAnalysis` checks **only** whether `reach_error()` is reachable—it does **not** automatically report signed integer overflows or invalid pointers unless you pass `no-overflow.prp` or `valid-memsafety.prp`!
3. **Oversimplified Pointer *Aliasing*:** If a program mutates memory through pointers (`*p = 0`), the path formula requires array theory or precise *points-to* analysis to avoid unsound or spurious results.

---

## 4. Lab Guide (Week 19)

Based on the Week 19 lab guide [1, 5]:

1. **Running CPAchecker:**
   * Install **CPAchecker** (requires Java 17+) and run `cpachecker --predicateAnalysis lock_protocol.c` and `cpachecker --predicateAnalysis safe_loop.c`.
2. **Inspecting the ARG and Interpolants:**
   * Open the `output/` directory and examine the report (`Report.html` or `ARG.dot` rendered with Graphviz).
   * Record: (a) how many CEGAR refinements occurred; (b) which spurious path appeared in Round 1; (c) which predicates were added at each ARG region [1].
3. **Real Bug Injection:**
   * Comment out `new_val++;` in `lock_protocol.c`, re-run CPAchecker, and read `output/Counterexample.1.txt` step by step confirming the real *bug*.

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[5]** hohieuai/awesome-formal-verification - GitHub.

---

## Navigation

* **Top:** [Stage 10 Index](./README.md)
* **Next:** [02 — Timed Automata, Zone Matrices (DBMs) & UPPAAL](./02-timed-automata-and-uppaal.md)
