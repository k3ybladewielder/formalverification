# 04 — Widening, Narrowing, Partitioning & Under-Approximation

[Stage 11 Index](./README.md) | [Previous: 03 — Spectrum of Abstract Domains: Non-Relational & Relational](./03-abstract-domains-spectrum.md) | [Next Stage: 01 — Aerospace Context & Frama-C/Eva Architecture →](../stage-12/01-frama-c-eva-architecture.md)

---

In the previous module, we saw that the **Intervals** domain represents infinite sets of integers using only two numbers $[l, u]$. However, that expressive power brings a serious operational hazard: **the Interval lattice does not satisfy the Ascending Chain Condition (ACC)** [3, 43]. We can construct infinite strictly ascending chains:

$$[0, 0] \sqsubset^\sharp [0, 1] \sqsubset^\sharp [0, 2] \sqsubset^\sharp [0, 3] \sqsubset^\sharp \dots$$

In a program with a `while` loop, the analyzer cannot wait millions of steps—or forever—for the chain to stabilize. We need a mechanism that **accelerates convergence and guarantees termination in finite time** without losing *soundness*, followed by another mechanism that **recovers the precision lost** during that acceleration [3, 43]. Finally, we contrast this classical **over-approximation** paradigm (Cousot & Cousot) with the modern **under-approximation** paradigm (O'Hearn's *Incorrectness Logic*) [3].

---

## Core Concepts & Terminology

### 1. Fixed-Point Acceleration and Refinement

* **Widening Operator ($\nabla : A \times A \to A$):**
  A binary operator that compares the previous iteration's state ($x$) with the new candidate state ($y$) and **extrapolates straight to infinity** (or to a pre-selected finite threshold) any bound that grew, forcing the loop to stabilize in very few steps [3, 43].
  * **How to read this in plain English:** $x \nabla y$ reads as *"$x$ widened by $y$"*—*"keep whatever did not change between $x$ and $y$, and push to $\pm\infty$ whichever endpoint moved!"*
  * **Immediate numerical example:** $[0, 0] \nabla [0, 1] = [0, +\infty)$ (the lower bound $0$ stayed put, while the upper bound grew from $0$ to $1$, so it jumps to $+\infty$).

* **Narrowing Operator ($\triangle : A \times A \to A$):**
  An operator applied **only after** *widening* has converged to a *sound* post-fixpoint. It conducts a finite descending iteration that uses the loop guards to replace overly broad $\pm\infty$ bounds with the real values allowed by the code [3, 43].
  * **How to read this in plain English:** $x \triangle y$ reads as *"$x$ narrowed by $y$"*—*"if any endpoint of $x$ is still at infinity ($\pm\infty$), replace it with the finite endpoint discovered by $y$."*
  * **Immediate numerical example:** $[0, +\infty) \triangle [0, 10] = [0, 10]$.

* **Delayed Widening and Thresholds:**
  Practical heuristics used in real analyzers: instead of activating $\nabla$ on the 1st loop iteration, the analyzer runs $k$ normal iterations with $\sqcup^\sharp$ (so short 3- or 4-iteration loops terminate with exact precision), or jumps the upper bound first to constants extracted from the code (e.g., array sizes `16` or `256`) before jumping to $+\infty$.

* **State / Trace Partitioning:**
  A technique that keeps multiple separate abstract states per program point (e.g., separating the 1st loop iteration from subsequent iterations) instead of merging everything in a single premature `join` [3, 43].

### 2. Over-Approximation vs. Under-Approximation

* **Over-Approximation (Cousot & Cousot, 1977):**
  Guarantees $\text{Real States} \subseteq \gamma(a)$ [1, 3]. Proves **absence of bugs** (zero false negatives = *sound*), while accepting **false positives** (false alarms).
* **Under-Approximation / *Incorrectness Logic* (O'Hearn, 2019+):**
  Guarantees $\gamma(a) \subseteq \text{Real States}$ [3]. Proves **presence of bugs** with **zero false positives** (every reported bug is practically reachable), while accepting **false negatives** (it may skip complex paths).

---

## 1. Complete Line-by-Line Trace: Without *Widening*, With *Widening*, and With *Narrowing*

Let us analyze the same C program under three different regimes in the **Intervals** domain:

```c
int i = 0;        // p0 -> p1 (entry)
while (i < 10) {  // p1 (loop header)
    i = i + 1;    // p2 (body: i < 10)
}
// p3 (exit: i >= 10)
```

At each step, the equation at header $p_1$ joins the initial entry $[0, 0]$ with the return edge from the loop body:
$$F^\sharp_{\text{hdr}}(I) = [0, 0] \;\sqcup^\sharp\; \Big(\big(I \sqcap^\sharp (-\infty, 9]\big) +^\sharp [1, 1]\Big)$$

### Scenario A: Standard Kleene Iteration (Without *Widening*)

Starting from $I_0 = [0, 0]$ at the header after `i = 0`:
1. $I_0 = [0, 0]$. Body ($I_0 \sqcap^\sharp (-\infty, 9]$) = $[0, 0]$. After `i++`: $[1, 1]$. $I_1 = [0, 0] \sqcup^\sharp [1, 1] = [0, 1]$.
2. $I_1 = [0, 1]$. Body = $[0, 1]$. After `i++`: $[1, 2]$. $I_2 = [0, 0] \sqcup^\sharp [1, 2] = [0, 2]$.
3. $I_2 = [0, 2] \implies I_3 = [0, 3]$.
4. $\dots$ grows by 1 unit per iteration: $[0, 4], [0, 5], [0, 6], [0, 7], [0, 8], [0, 9] \dots$
5. **Step 10:** $I_{10} = [0, 10]$. Body ($[0, 10] \sqcap^\sharp (-\infty, 9]$) = $[0, 9]$. After `i++`: $[1, 10]$. $I_{11} = [0, 0] \sqcup^\sharp [1, 10] = [0, 10] = I_{10}$!

It took **11 iterations** for `while (i < 10)`. If the bound were `while (i < 1000000)`, it would take **1,000,001 iterations**; and if it were `while (i < n)` (with `n` unknown) or `while (read_sensor() > 0) i++`, **it would never terminate!**

### Scenario B: Iteration with *Widening* ($\nabla$) — Convergence in 2 Steps!

The formal definition of a valid *widening* operator $\nabla : A \times A \to A$ requires [3, 43]:
1. **Coverage:** $\forall x, y.\; x \sqsubseteq^\sharp x \nabla y \;\land\; y \sqsubseteq^\sharp x \nabla y$.
2. **Finite stabilization:** Every sequence $x_{n+1} = x_n \nabla y_{n+1}$ stabilizes in finitely many steps.

In Intervals, Cousot & Cousot's classical *widening* is:
$$[a, b] \nabla [c, d] = \big[\; \text{if } c < a \text{ then } -\infty \text{ else } a,\quad \text{if } d > b \text{ then } +\infty \text{ else } b \;\big]$$
*(and $\bot \nabla y = y$, $x \nabla \bot = x$).*

Tracing line by line on `while (i < 10) { i = i + 1; }`:
* **Start ($I_0$):** $[0, 0]$.
* **Step 1:**
  * Body: $I_0 \sqcap^\sharp (-\infty, 9] = [0, 0]$.
  * After `i = i + 1`: $[0, 0] +^\sharp [1, 1] = [1, 1]$.
  * Candidate via *join*: $Y_1 = [0, 0] \sqcup^\sharp [1, 1] = [0, 1]$.
  * Applying $\nabla$: $I_1 = I_0 \nabla Y_1 = [0, 0] \nabla [0, 1]$. Since $0 \not< 0$ (lower bound stable) and $1 > 0$ (upper bound grew!), the upper bound jumps to $+\infty$:
    $$I_1 = \mathbf{[0, +\infty)}$$
* **Step 2:**
  * Body: $[0, +\infty) \sqcap^\sharp (-\infty, 9] = [0, 9]$.
  * After `i = i + 1`: $[0, 9] +^\sharp [1, 1] = [1, 10]$.
  * Candidate via *join*: $Y_2 = [0, 0] \sqcup^\sharp [1, 10] = [0, 10]$.
  * Applying $\nabla$: $I_2 = I_1 \nabla Y_2 = [0, +\infty) \nabla [0, 10]$. Since $0 \not< 0$ and $10 \not> +\infty$:
    $$I_2 = [0, +\infty) = I_1 \quad \textbf{(Fixed point reached in 2 steps!)}$$
* **Loop exit (`i >= 10`):**
  $$I_{\text{exit}} = [0, +\infty) \sqcap^\sharp [10, +\infty) = \mathbf{[10, +\infty)}$$

**Observe the gain and the cost:** It terminated in **2 steps** (and would run in 2 steps even for `i < 1000000000`!). Moreover, $[0, +\infty)$ is guaranteed to be a ***sound* post-fixpoint** ($F^\sharp([0, +\infty)) = [0, 10] \sqsubseteq^\sharp [0, +\infty)$). However, at the exit we obtained $i \in [10, +\infty)$ instead of $[10, 10]$—if the program wrote `buf[i] = 0` with `buf[11]` after the loop, we would get a **false alarm**!

### Scenario C: Descending Phase with *Narrowing* ($\triangle$) — Recovering `[0, 10]` and `[10, 10]`!

Since $I_{\text{wid}} = [0, +\infty)$ is already a confirmed post-fixpoint ($F^\sharp(I_{\text{wid}}) \sqsubseteq^\sharp I_{\text{wid}}$), we can apply **narrowing ($\triangle$)** to tighten infinite bounds without ever crossing below the real semantics [3, 43].

A valid *narrowing* satisfies: (1) $y \sqsubseteq^\sharp x \implies y \sqsubseteq^\sharp (x \triangle y) \sqsubseteq^\sharp x$, and (2) every descending chain stabilizes in finitely many steps. In Intervals:

$$[a, b] \triangle [c, d] = \big[\; \text{if } a = -\infty \text{ then } c \text{ else } a,\quad \text{if } b = +\infty \text{ then } d \text{ else } b \;\big]$$

Tracing line by line starting from $J_0 = I_{\text{wid}} = [0, +\infty)$:
* **Narrowing Step 1:**
  * Compute $F^\sharp(J_0)$:
    * Body: $[0, +\infty) \sqcap^\sharp (-\infty, 9] = [0, 9]$.
    * After `i = i + 1`: $[1, 10]$.
    * *Join* with entry $[0, 0]$: $F^\sharp(J_0) = [0, 10]$.
  * Apply $\triangle$:
    $$J_1 = J_0 \triangle F^\sharp(J_0) = [0, +\infty) \triangle [0, 10] = \mathbf{[0, 10]}$$
    *(Because $a = 0 \neq -\infty$ kept $0$, and $b = +\infty$ was replaced by $d = 10$!)*
* **Narrowing Step 2 (check):**
  * $F^\sharp([0, 10]) = [0, 0] \sqcup^\sharp (([0, 10] \sqcap^\sharp (-\infty, 9]) +^\sharp [1, 1]) = [0, 10]$.
  * $J_2 = [0, 10] \triangle [0, 10] = [0, 10] = J_1$ (stabilized!).
* **Loop exit (`i >= 10`):**
  $$J_{\text{exit}} = [0, 10] \sqcap^\sharp [10, +\infty) = \mathbf{[10, 10]} \quad \text{(Exact value } i = 10\text{!)}$$

```mermaid
flowchart LR
    Init["Initial Header I_0 = [0, 0]"] -->|"Ascending + Widening (2 steps)"| Wid["Sound Post-Fixpoint [0, +inf)"]
    Wid -->|"Descending + Narrowing (1 step)"| Nar["Refined [0, 10] -> Exit [10, 10]"]
    Part["State Partitioning"] -.->|"Avoids premature joins on flags/if"| Wid
```

> [!WARNING]
> ***Soundness* Pitfall:** Never apply *narrowing* before the *widening* phase has converged to a real post-fixpoint ($F^\sharp(x) \sqsubseteq^\sharp x$). If you cut *widening* short after a fixed iteration budget and apply $\triangle$, the result can drop **below** $\text{lfp } F$ and lose *soundness* [3, 43]! Also remember that $\nabla$ is neither commutative nor monotone, and must only be applied at **cycle cut points** (loop headers), never at simple `if/else` joins [43].

---

## 2. Complete Python Code: Interval Static Analyzer

The complete script below implements the `Interval` domain (handling $\bot$, $\pm\infty$, safe `0 * inf`, `join`, `meet`, `widen`, `narrow`, and arithmetic) and executes the loop `i = 0; while (i < 10) { i = i + 1; }` under all three regimes:

```python
import math

INF = math.inf

def safe_mul(x, y):
    return 0 if x == 0 or y == 0 else x * y

class Interval:
    def __init__(self, lo, hi):
        self.lo = lo
        self.hi = hi
        self.is_bot = (lo > hi)

    @staticmethod
    def bot():
        return Interval(1, 0)

    @staticmethod
    def top():
        return Interval(-INF, INF)

    def __eq__(self, other):
        if self.is_bot and other.is_bot:
            return True
        return (not self.is_bot and not other.is_bot and
                self.lo == other.lo and self.hi == other.hi)

    def __repr__(self):
        if self.is_bot:
            return "bot"
        lo_s = "-inf" if self.lo == -INF else str(int(self.lo))
        hi_s = "+inf" if self.hi == INF else str(int(self.hi))
        return f"[{lo_s}, {hi_s}]"

    def join(self, other):
        if self.is_bot: return other
        if other.is_bot: return self
        return Interval(min(self.lo, other.lo), max(self.hi, other.hi))

    def meet(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        return Interval(max(self.lo, other.lo), min(self.hi, other.hi))

    def widen(self, other):
        if self.is_bot: return other
        if other.is_bot: return self
        lo = -INF if other.lo < self.lo else self.lo
        hi = INF if other.hi > self.hi else self.hi
        return Interval(lo, hi)

    def narrow(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        lo = other.lo if self.lo == -INF else self.lo
        hi = other.hi if self.hi == INF else self.hi
        return Interval(lo, hi)

    def add(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        return Interval(self.lo + other.lo, self.hi + other.hi)

    def sub(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        return Interval(self.lo - other.hi, self.hi - other.lo)

    def mul(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        pts = [safe_mul(a, b) for a in (self.lo, self.hi) for b in (other.lo, other.hi)]
        return Interval(min(pts), max(pts))

def loop_step(header, limit=10):
    entry = Interval(0, 0)
    body_in = header.meet(Interval(-INF, limit - 1))
    body_out = body_in.add(Interval(1, 1))
    return entry.join(body_out), body_in

def analyze_loop(limit=10, use_widen=True, use_narrow=True):
    h = Interval(0, 0)
    step = 0
    while True:
        step += 1
        cand, body = loop_step(h, limit)
        nxt = h.widen(cand) if use_widen else cand
        if nxt == h:
            break
        h = nxt
    out_exit = h.meet(Interval(limit, INF))
    print(f"Ascending ({'widening' if use_widen else 'kleene'}): "
          f"header={h}, body={body}, exit={out_exit} ({step} steps)")
    if use_narrow:
        for _ in range(5):
            cand, body = loop_step(h, limit)
            nxt = h.narrow(cand)
            if nxt == h:
                break
            h = nxt
        _, body = loop_step(h, limit)
        out_exit = h.meet(Interval(limit, INF))
        print(f"After narrowing: header={h}, body={body}, exit={out_exit}")

if __name__ == "__main__":
    analyze_loop(10, use_widen=False, use_narrow=False)
    analyze_loop(10, use_widen=True, use_narrow=False)
    analyze_loop(10, use_widen=True, use_narrow=True)
```

Exact output when running the script:
```text
Ascending (kleene): header=[0, 10], body=[0, 9], exit=[10, 10] (11 steps)
Ascending (widening): header=[0, +inf], body=[0, 9], exit=[10, +inf] (2 steps)
Ascending (widening): header=[0, +inf], body=[0, 9], exit=[10, +inf] (2 steps)
After narrowing: header=[0, 10], body=[0, 9], exit=[10, 10]
```

---

## 3. State Partitioning and *Incorrectness Logic* (Under-Approximation)

### 3.1 Trace Partitioning: Avoiding Premature *Joins*

Consider an `init` flag recording whether a buffer was populated on the 1st iteration:

```c
int init = 0, buf[10], acc = 0;
for (int k = 0; k < 10; k++) {
    if (init == 0) { buf[0] = 5; init = 1; }
    acc += buf[0];
}
```

If we immediately join `init = 0` (entry) with `init = 1` (end of the 1st iteration), we get `init in [0, 1]` and `buf[0]` looks `UNINITIALIZED` on every iteration! With **trace partitioning** (e.g., `-eva-slevel` in Frama-C/Eva), the analyzer keeps the 1st iteration (`init == 0`, which initializes `buf[0]`) separate from subsequent iterations (`init == 1`, where `buf[0] == 5` is already guaranteed) [11, 43].

### 3.2 Over-Approximation (Cousot) vs. Under-Approximation (*Incorrectness Logic*)

Even with *narrowing* and partitioning, over-approximating analyzers can still emit false positives in massive commercial codebases (leading to **alarm fatigue**: engineers ignore tools whose alerts are 90% false) [1, 3]. To address this, Peter O'Hearn (2019+) formalized **Incorrectness Logic**, which reverses the direction of approximation [3]:

Consider the code:
```c
int *p = maybe_null(); // may return NULL or a valid pointer
if (complex_hash(x) == 42) {
    // complex path difficult to analyze statically
}
*p = 10; // bug if p == NULL!
```
* **Over-Approximating Analyzer (Cousot):** Must cover **all** paths ($\text{Real} \subseteq \gamma(a)$). Even if `maybe_null()` only returned `NULL` under an impossible condition the domain could not understand, the analyzer keeps `NULL` in the abstract set and reports a possible false alarm. Conversely, if it reports **0 alarms**, it proves total absence of *null dereference*.
* **Under-Approximating Analyzer (*Incorrectness Logic* / Meta Pulse):** Keeps only sets of states that are **provably reachable** ($\gamma(a) \subseteq \text{Real}$). Upon encountering a complex branch (`complex_hash(x) == 42`) whose effect is too costly, it **can safely drop that branch** and focus solely on the shorter path where it proved `p == NULL`! If it finds a bug there, a real witnessing input is guaranteed (**0 false positives**); if it finds no bug, it does not prove the code safe (bugs may lurk in the dropped branches) [3, 51].

| Dimension | Over-Approximation (Cousot & Cousot, 1977) | Under-Approximation / *Incorrectness Logic* (O'Hearn, 2019+) |
| :--- | :--- | :--- |
| **Semantic inclusion** | $\text{Real Semantics} \subseteq \gamma(a)$ | $\gamma(a) \subseteq \text{Real Semantics}$ |
| **Goal** | Prove **absence of bugs** (certification) | Prove **presence of real bugs** (noise-free CI/CD) |
| **False Negatives** | **Zero** (within assumptions — *sound*) | Possible (complex paths may be pruned) |
| **False Positives** | Possible (from *joins*, *widening*, boxes) | **Zero** (every alert has a reproducible real trace) |
| **Representative tools** | Astrée, Frama-C/Eva, NASA IKOS [4, 11, 41, 48] | Meta Infer (*Pulse* engine) [3, 51] |

---

## 4. Hands-On Lab (Weeks 21 and 22 — Stage 11 Deliverable)

1. **Extend the Python Analyzer:** Add a `div(self, other)` method to the `Interval` class from Section 2 handling the 3 division-with-zero cases (Module 03, Section 1) and run the analyzer on `while (i < 100) { i = i + 1; }`, confirming `widening` $\to$ `[0, +inf]` and `narrowing` $\to$ `[0, 100]` (exit `[100, 100]`).
2. **Symbolic Bound Test:** Adapt the code to simulate `i = 0; while (i < n)` where `n` enters as `[1, 100]`, observing why a purely interval analyzer emits an alarm on `a[i]` and requiring Octagons to close the proof [43].

---

## References

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[41]** CS615: Formal Specification and Verification of Programs — IIT Bombay ([Link](https://www.cse.iitb.ac.in/~supratik/courses/cs615/))
> * **[43]** The Compiler Science Behind Abstract Interpretation ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[51]** NYU, CIMS, CSCI-GA.3140-001, Spring 2019, Abstract Interpretation — Patrick Cousot ([Link](https://cs.nyu.edu/~pcousot/courses/spring19/CSCI-GA.3140-001/))

---

## Navigation

* **Previous:** [03 — Spectrum of Abstract Domains: Non-Relational & Relational](./03-abstract-domains-spectrum.md)
* **Up:** [Stage 11 Index](./README.md)
* **Next Stage:** [Stage 12 — 01: Aerospace Context & Frama-C/Eva Architecture →](../stage-12/01-frama-c-eva-architecture.md)
