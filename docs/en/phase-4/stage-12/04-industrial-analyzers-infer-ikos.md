# 04 — Large-Scale Analysis: Meta Infer, CodeContracts & NASA IKOS

[Stage 12 Index](./README.md) | [Previous: 03 — Hybrid Synergy: Eva + WP for Residual Alarms](./03-hybrid-eva-and-wp.md) | [Next Phase: Stage 13 — Combinational Equivalence, Symbolic Simulation & Bridge to Software →](../../phase-5/stage-13/README.md)

---

Tools such as **Astrée** and **Frama-C/Eva** were designed for *whole-program analysis* of critical embedded systems: they start from `main`, preserve context and path sensitivity, and produce *sound* guarantees after minutes or hours of computation and tuning [4, 11, 48].

However, companies such as **Meta (Facebook), Google, Amazon, Microsoft, Spotify, and Uber** maintain repositories with **tens of millions of lines** receiving thousands of commits per day [51]. An engineer opening a pull request cannot wait 4 hours for a global analysis or write manual ACSL *stubs* for 5,000 functions. To run in seconds in CI/CD, industry adopted **compositional and incremental** analyzers (such as **Meta Infer** and **Microsoft CodeContracts/Clousot**), while **NASA** built **IKOS** to apply modular abstract interpretation over **LLVM IR** for modern aerospace code in C and C++ [41, 51].

---

## Core Concepts & Terminology

### 1. Whole-Program vs. Compositional and Incremental Analysis

* **Whole-Program Analysis:**
  Requires the full program linked from `main`. Achieves maximum precision by propagating exact states across calls (as in Frama-C/Eva), yet changing one line in a leaf function may require re-analyzing large portions of the program [11, 48].
* **Compositional (*Summary-Based / Bottom-Up*) Analysis:**
  Analyzes each function $f$ **in isolation** (bottom-up on the call graph) and records a compact **abstract summary** of the form `(Discovered Precondition) -> (Guaranteed Postcondition)` [51]. When a caller `g()` invokes `f()`, the analyzer **does not re-enter the body of `f`**—it simply applies the precomputed summary!
* **Incremental Analysis:**
  In a pull request modifying only 3 functions in a 30-million-line project, the analyzer recomputes only the summaries of those 3 functions and of their direct dependents whose summaries changed, responding in seconds [51].

### 2. Core Techniques: *Bi-Abduction*, Clousot, and LLVM IR

* **Separation Logic:**
  A logic for reasoning about pointers and the *heap* (`malloc`/`free`). It uses two fundamental symbols:
  * $p \mapsto v$ (*"points-to"*): *"Pointer $p$ is valid (non-null) and points to a cell holding $v$."*
  * $A * B$ (**separating conjunction**): *"Memory splits into **two completely disjoint regions** (no aliasing): region $A$ and region $B$."*
* **Bi-Abduction:**
  A technique created by Calcagno, Distefano, O'Hearn & Yang (the foundation of **Meta Infer**) that synthesizes memory contracts **automatically, with zero human annotations**, simultaneously solving two questions at every instruction [51]:
  1. **Abduction (*Anti-frame*):** *"What is missing at function entry so that this pointer instruction is safe?"*
  2. **Frame Inference:** *"Which pieces of incoming memory were untouched and remain intact on exit?"*
* **CodeContracts / Clousot (Microsoft):**
  A modular static verifier for **.NET (C#, MSIL/CIL)** using abstract interpretation over fast numerical domains (Intervals, **Pentagons** $x < y$, Subpolyhedra) and contracts written in the host language (`Contract.Requires`, `Contract.Ensures`) [51].
* **NASA IKOS (*Inference Kernel for Open Static Analyzers*):**
  An open-source C++ platform developed at NASA Ames that analyzes **LLVM IR** (compiled by Clang from **C and C++**) using a modular library of numerical and memory domains (**Intervals**, **Congruences**, **DBMs**, **Gauges**) [41].

---

## 1. How *Bi-Abduction* Works Step by Step (Meta Infer)

To see how **Meta Infer** discovers contracts without reading `main` and without `/*@ requires ... */` comments, follow the isolated analysis of this unannotated C function:

```c
struct Node { int val; };

void zero_two_nodes(struct Node *p, struct Node *q) {
    p->val = 0;
    q->val = 1;
}
```

Infer applies the **bi-abduction** equation:
$$\text{Current State} \;\;*\;\; \mathbf{?AntiFrame} \;\;\vdash\;\; \text{Instruction Precondition} \;\;*\;\; \mathbf{?Frame}$$

* **How to read this in plain English:** *"What must I **borrow** from the caller (`?AntiFrame`) to add to my current state and satisfy this line's precondition—and what remains untouched (`?Frame`) afterward?"*

**Step-by-step execution:**
1. **Function entry:** We know nothing about `p` and `q` ($\text{State}_0 = \text{emp}$, empty *heap*).
2. **Line 1 (`p->val = 0;`):** This write requires `p` to point to a valid cell (`p |-> _`). Since our state is empty:
   * *Abduction* discovers **`p |-> _`** was missing (adds it to the function's required precondition!).
   * After writing `0`, the new post-line-1 state is **`p |-> 0`**.
3. **Line 2 (`q->val = 1;`):** Requires **`q |-> _`**. Looking at our current state (`p |-> 0`): because `p` and `q` may be distinct pointers, `q |-> _` is missing!
   * *Abduction* borrows **`q |-> _`** (adding it to the function's required precondition, separated by `*`!).
   * *Frame inference* sees that `p |-> 0` is untouched by writing through `q`, so it survives as the `Frame`!
   * Final state after line 2: **`(p |-> 0) * (q |-> 1)`**.
4. **Summary automatically synthesized by Infer:**
   $$\{ (p \mapsto \_) * (q \mapsto \_) \} \quad \texttt{zero\_two\_nodes}(p, q) \quad \{ (p \mapsto 0) * (q \mapsto 1) \}$$

Now, if a caller writes `zero_two_nodes(NULL, &b);`, Infer does not even re-analyze the body of `zero_two_nodes`: it checks the summary and immediately detects that `p = NULL` violates `p |-> _` (**Null Pointer Dereference**)!

```mermaid
flowchart LR
    PR["Pull Request (C, C++, Java, Obj-C)"] --> SIL["Translate to Infer IR (SIL)"]
    SIL --> BottomUp["Bottom-Up Per-Function Analysis (Parallel & Incremental)"]
    BottomUp --> BiAbd["Bi-Abduction + Separation Logic / Pulse Engine"]
    BiAbd --> Summaries["Summary Store (Inferred Pre/Postconditions)"]
    Summaries --> Report["Actionable Alerts: Null Dereference, Memory/Resource Leak, Data Race"]
```

**Evolution to the *Pulse* Engine (Under-Approximation):** In modern versions of Infer, the **Pulse** engine combines *bi-abduction* with **Incorrectness Logic** (Stage 11, Module 04), retaining only provably reachable error paths to drive false positives close to zero during code review [3, 51].

---

## 2. Real Practical Examples: `infer run` and `ikos`

### 2.1 Running Meta Infer (`infer run`) with Interprocedural Defects

Consider a real C file `src/pkt_manager.c` deliberately containing **two classic defects across multiple functions**:
1. An interprocedural *null pointer dereference* (`alloc_pkt` $\to$ `send_pkt`).
2. A *memory leak* along a conditional error path.

```c
// src/pkt_manager.c
#include <stdlib.h>

struct Packet {
    int id;
    int len;
};

struct Packet *alloc_pkt(int valid) {
    if (!valid) return NULL;
    return (struct Packet *)malloc(sizeof(struct Packet));
}

void send_pkt(struct Packet *p, int flag) {
    if (flag < 0) {
        // BUG 2 (Memory Leak): if p != NULL and flag < 0, returns without calling free(p)!
        return;
    }
    // BUG 1 (Null Dereference): p may be NULL if alloc_pkt(0) was called!
    p->id = 42;
    free(p);
}

void process_request(int ok, int flag) {
    struct Packet *pkt = alloc_pkt(ok);
    send_pkt(pkt, flag);
}
```

Infer intercepts the build command directly (`gcc`, `make`, `cmake`, `javac`) without modifying a single line of code [51]:

```bash
# Intercepting direct gcc compilation (or `infer run -- make -j4`):
infer run -- gcc -c src/pkt_manager.c -o /tmp/pkt_manager.o

# Inspect the generated full report:
cat infer-out/report.txt
```

**What does Infer report in `infer-out/report.txt`?**
* **`NULLPTR_DEREFERENCE` (or `NULL_DEREFERENCE`)** in `send_pkt`: displays the exact interprocedural trace: `process_request(0, ...)` $\to$ `alloc_pkt(0)` returns `NULL` $\to$ `send_pkt(pkt, flag)` with `flag >= 0` dereferences `p->id`!
* **`MEMORY_LEAK`** in `send_pkt`: shows that when `alloc_pkt(1)` allocates memory and `flag < 0`, `send_pkt` returns leaving the allocated pointer unreachable without `free(p)`!

*(All discovered **without a single ACSL comment**, using only summaries synthesized via bi-abduction / Pulse!)*

### 2.2 Running NASA IKOS (`ikos`) over LLVM IR

While Frama-C/Eva accepts only C (via the CIL AST), modern space and robotics systems mix **C and C++**. **NASA IKOS** solves this by analyzing the **LLVM IR** intermediate representation produced by Clang [41].

Consider a telemetry controller `src/telemetry.c`:

```c
// src/telemetry.c
#include <stdint.h>

int compute_gain(int idx, int divisor) {
    int gains[8] = {10, 20, 30, 40, 50, 60, 70, 80};
    if (idx >= 0 && idx < 8 && divisor > 0) {
        return gains[idx] / divisor;
    }
    return 0;
}
```

Real IKOS commands selecting the analyses (`boa` = *buffer overflow*, `dbz` = *division by zero*, `null` = *null pointer*) and the abstract domain [41]:

```bash
# 1. Baseline analysis with the Interval domain:
ikos --analyses=boa,dbz,null --domain=interval src/telemetry.c -o output_int.db

# 2. Analysis with composite Gauges + Intervals + Congruences domain:
ikos --analyses=boa,dbz,null --domain=gauge-interval-congruence src/telemetry.c -o output_gauge.db

# 3. Display line-by-line report and status (safe / warning / error / unreachable):
ikos-report output_gauge.db
```

Notice how IKOS's `--domain=` flag mirrors Stage 11 directly: switching from `interval` to `dbm` or `gauge-interval-congruence` on counter loops reduces `warning` alerts (equivalent to Eva's `Unknown`), promoting more instructions to `safe` (`Valid`) [41].

### 2.3 Microsoft CodeContracts / Clousot (.NET)

In the **.NET** ecosystem (C#, F#, VB.NET), **CodeContracts** with the **Clousot** engine demonstrated how to bring modular abstract interpretation to enterprise developers without requiring external specification languages [51]:
* Contracts are written in standard C# (`Contract.Requires(n > 0);`, `Contract.Ensures(Contract.Result<int>() >= 0);`) and compiled straight into **MSIL/CIL** bytecode metadata.
* **Clousot** analyzes each method individually over CIL using fast numerical domains—most notably the **Pentagons** domain (combining Intervals $l \le x \le u$ with strict inequalities $x < y$, capturing `i < a.Length` accesses at sub-cubic cost!) and **Subpolyhedra**—alongside nullness and object *heap* domains [51].

---

## 3. Comparative Matrix of Industrial Analyzers

| Tool | Origin / Ecosystem | Target / IR | Mathematical Engine | Scope | *Soundness* vs. Scale Trade-off |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Astrée** *(theoretical ref.)* [4] | ENS / AbsInt (Commercial) | Critical C (aviation) | Intervals, Octagons, Filters, Clocks | *Whole-program* | **100% *sound*** (zero RTE on A380; proprietary) |
| **Frama-C / Eva (+ WP)** [11, 48, 50] | CEA List (Open-Source) | C (CIL) + ACSL | `cvalue`, `equality`, `gauges`, `octagon` + SMT (`WP`) | *Whole-program* (Eva) + Modular (WP) | **Sound** under assumptions/*stubs*; very high precision |
| **NASA IKOS** [41] | NASA Ames (Open-Source) | C / C++ (**LLVM IR**) | Intervals, Congruences, DBMs, Gauges in C++ | *Whole-program* / Interprocedural | **Sound** within the LLVM memory model |
| **Meta Infer** [3, 51] | Meta (Open-Source) | C, C++, Java, Obj-C (SIL) | Separation Logic + **Bi-abduction** + *Pulse* | **Compositional and incremental** | Scales to **tens of millions of LOC**; near-zero false positives (may have false negatives) |
| **CodeContracts / Clousot** [51] | Microsoft Research | .NET / C# (MSIL/CIL) | Intervals, Pentagons, Subpolyhedra, *Heap* | Modular per method | Balances C# contracts and .NET scale |

---

## 4. Common Pitfalls & Engineering Mistakes

* **Using Meta Infer Expecting a Proof of Total Bug Absence (*Soundness*):** Because Infer emphasizes compositional analysis and under-approximating engines (*Pulse*) to eliminate noise in CI/CD [3, 51], **0 alerts in Infer does not certify absence of RTEs**. For safety-critical certification (DO-178C / space), use **Frama-C/Eva (+ WP)** or **IKOS**.
* **Passing Optimized Bitcode (`-O2`/`-O3`) to IKOS:** If you compile C/C++ with `clang -O2 -emit-llvm`, the optimizer may already have **deleted** defensive checks as dead code under *Undefined Behavior* (e.g., `if (x + 1 < x)` eliminated because *signed overflow* is UB!). Always analyze unoptimized code (`-O0` or passing `.c`/`.cpp` directly to `ikos`).
* **False Alarms on Unmodeled External Functions:** In both Infer and IKOS, calls to external libraries without source code (or specific *syscalls*) rely on built-in tool models; verify whether an external function has a standard model before interpreting an alert.

---

## 5. Hands-On Lab (Week 24 — Part 2 / Phase 4 Milestone)

1. **Frama-C Consolidation (Eva + RTE + WP):** Ensure that the Week 23/24 C module has a consolidated `-report` with no unjustified `Unknown`s and document its *Trusted Computing Base* (ACSL *stubs*, `-machdep`, memory model).
2. **Practice with Meta Infer and/or NASA IKOS:**
   * Run `infer run -- gcc -c src/pkt_manager.c` on the Section 2.1 example (via native package or Infer's official Docker container) and inspect `infer-out/report.txt`, verifying the interprocedural traces of the *null dereference* and *memory leak* detected without any human annotations [51].
   * In parallel (or alternatively via the IKOS Docker image), run `ikos --analyses=boa,dbz,null --domain=gauge-interval-congruence src/telemetry.c` and compare the `ikos-report` output against Frama-C/Eva [11, 41].

---

## References

> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[41]** CS615: Formal Specification and Verification of Programs — IIT Bombay ([Link](https://www.cse.iitb.ac.in/~supratik/courses/cs615/))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))
> * **[51]** NYU, CIMS, CSCI-GA.3140-001, Spring 2019, Abstract Interpretation — Patrick Cousot ([Link](https://cs.nyu.edu/~pcousot/courses/spring19/CSCI-GA.3140-001/))

---

## Navigation

* **Previous:** [03 — Hybrid Synergy: Eva + WP for Residual Alarms](./03-hybrid-eva-and-wp.md)
* **Up:** [Stage 12 Index](./README.md)
* **Next Phase:** [Phase 5 — Stage 13: Combinational Equivalence, Symbolic Simulation & Bridge to Software →](../../phase-5/stage-13/README.md)
