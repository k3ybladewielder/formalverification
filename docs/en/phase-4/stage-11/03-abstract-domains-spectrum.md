# 03 — Spectrum of Abstract Domains: Non-Relational & Relational

[Stage 11 Index](./README.md) | [Previous: 02 — Galois Connections & Soundness Theorem](./02-galois-connections-and-soundness.md) | [Next: 04 — Widening, Narrowing, Partitioning & Under-Approximation](./04-widening-narrowing-and-underapproximation.md)

---

In the previous module, we saw that any abstract domain connected via $(\alpha, \gamma)$ (or $\gamma$ alone) with locally *sound* transformers guarantees the absence of false negatives. An immediate practical question follows: **which abstract summary should we choose?**

If we choose a very coarse summary (such as Signs), the analysis runs in milliseconds, yet triggers hundreds of **false alarms**. If we choose an ultra-detailed summary (such as Convex Polyhedra), we eliminate nearly all false alarms, yet the analysis may consume gigabytes and stall on functions with dozens of variables [3, 43]. This module surveys the full spectrum of numerical domains—starting from scratch with **interval arithmetic**—pinpoints exactly where non-relational domains fail, and explains geometrically in the $(x, y)$ plane how **Zones**, **Octagons**, **Polyhedra**, and the **Reduced Product** resolve those failures [3, 43].

---

## Core Concepts & Terminology

### 1. Non-Relational Domains (Each Variable in Its Own Box)

* **Non-Relational Abstraction ($E : \text{Var} \to A_{\text{val}}$):**
  Stores a **separate, independent** abstract value for each program variable (like a table `{"x": [0, 10], "y": [0, 10]}`) [3, 43]. It never records formulas linking `x` to `y`. Because each variable is updated in isolation, operations cost $O(n)$ (scaling linearly with the number $n$ of variables).
* **Signs Domain:**
  Finite 8-element lattice $\{\bot, <0, =0, >0, \le 0, \ge 0, \neq 0, \top\}$ [43].
* **Interval Domain (Cousot & Cousot, 1977):**
  Associates each variable with a closed interval $[l, u]$ where $l \in \mathbb{Z} \cup \{-\infty\}$ and $u \in \mathbb{Z} \cup \{+\infty\}$ ($l \le u$) [3, 43]. It is the backbone of industrial tools such as Frama-C/Eva for detecting out-of-bounds accesses and division by zero.
* **Congruences Domain (Granger):**
  Represents evenly spaced sets of integers: $x \equiv a \pmod m$, with remainder $a \in \mathbb{Z}$ and stride $m \in \mathbb{N}$ [43].
  * **How to read this in plain English:** $x \equiv a \pmod m$ reads as *"$x$ is congruent to $a$ modulo $m$"*, meaning every possible value has the form $a + k \cdot m$ ($k \in \mathbb{Z}$).
  * **Immediate numerical example:** $x \equiv 0 \pmod 4$ represents multiples of 4: $\{\dots, -4, 0, 4, 8, 12, \dots\}$ (vital for proving that an `int*` pointer is 4-byte aligned!). Special case: $m = 0$ denotes an exact constant ($x \equiv 5 \pmod 0 \iff x = 5$).

### 2. Relational Domains (Tracking Links Between Variables)

* **Relational Abstraction:**
  Instead of maintaining an isolated box per variable, stores **joint inequalities** relating two or more variables simultaneously [3, 43].
* **Zones / Difference Bound Matrices (DBMs):**
  Store constraints of the form $x - y \le c$ (as well as individual bounds $x \le c$, $-x \le c$ using an artificial variable $v_0 = 0$) [43]. Cost: $O(n^3)$ via all-pairs shortest paths (Floyd–Warshall).
* **Octagons (Miné):**
  Extend Zones to all sign combinations $\pm x \pm y \le c$ [3, 43]. In the $(x, y)$ plane, they form polygons of up to 8 sides (with slopes $0^\circ, 90^\circ, +45^\circ, -45^\circ$). Cost: $O(n^3)$ (encoded as a $2n \times 2n$ DBM).
* **Convex Polyhedra (Cousot & Halbwachs, 1978):**
  Store conjunctions of linear inequalities with **arbitrary** integer/rational coefficients: $\sum_{i=1}^n a_i x_i \le c$ (e.g., $2x + 3y - z \le 12$) [3, 43]. They capture any exact linear relation, at exponential worst-case time/memory cost.

### 3. Cooperative Composition

* **Reduced Product ($A_1 \times_\rho A_2$):**
  Combines two complementary domains (for example, Intervals and Congruences) with a **reduction operator $\rho$** that lets the two domains "communicate" and tighten each other's bounds [43].

---

## 1. Interval Domain and Complete Table of Interval Arithmetic

In the interval lattice $\mathcal{I} = \{\bot\} \cup \{ [l, u] \mid l \in \mathbb{Z} \cup \{-\infty\},\; u \in \mathbb{Z} \cup \{+\infty\},\; l \le u \}$:

* **Partial order:** $[l_1, u_1] \sqsubseteq^\sharp [l_2, u_2] \iff l_2 \le l_1 \land u_1 \le u_2$ (*"interval $[l_1, u_1]$ fits inside $[l_2, u_2]$"*). E.g., $[2, 4] \sqsubseteq^\sharp [0, 10]$.
* **Supremum (*Join*, $\sqcup^\sharp$):** $[l_1, u_1] \sqcup^\sharp [l_2, u_2] = [\min(l_1, l_2),\; \max(u_1, u_2)]$.
  * *How to read this in plain English:* *"Take the lower of the two floors and the higher of the two ceilings."* E.g., $[1, 3] \sqcup^\sharp [7, 9] = [1, 9]$.
* **Infimum (*Meet*, $\sqcap^\sharp$):** $[l_1, u_1] \sqcap^\sharp [l_2, u_2] = [\max(l_1, l_2),\; \min(u_1, u_2)]$ (returns $\bot$ if $\max(l_1, l_2) > \min(u_1, u_2)$).
  * *How to read this in plain English:* *"Take the range where the two intervals overlap."* E.g., $[0, 10] \sqcap^\sharp [4, 20] = [4, 10]$.

### Complete Interval Arithmetic Table (Including Division with Zero!)

Let $X = [a, b]$ and $Y = [c, d]$ be non-empty integer intervals. Every rule below is designed to satisfy the *soundness* condition ($F(\gamma(X), \gamma(Y)) \subseteq \gamma(X \text{ op}^\sharp Y)$):

| Operation | Abstract Formula | How to read this in plain English | Numerical Example |
| :--- | :--- | :--- | :--- |
| **Addition ($+^\sharp$)** | $[a + c,\; b + d]$ | Add minimum to minimum and maximum to maximum | $[1, 4] +^\sharp [-2, 5] = [-1, 9]$ |
| **Subtraction ($-^\sharp$)** | $[a - d,\; b - c]$ | Smallest difference occurs with min $a$ and max $d$; largest with max $b$ and min $c$! | $[1, 4] -^\sharp [2, 10] = [1-10,\; 4-2] = [-9, 2]$ |
| **Multiplication ($\times^\sharp$)** | $[\min(P),\; \max(P)]$, where $P = \{ac, ad, bc, bd\}$ | Multiply all 4 endpoint pairs (because negative signs reverse order!) and take min and max | $[-2, 3] \times^\sharp [-4, 5] = [\min(8, -10, -12, 15),\; \max(\dots)] = [-12, 15]$ |
| **Division ($/^\sharp$) with $0 \notin [c, d]$** | $[\min(Q),\; \max(Q)]$, where $Q = \{\text{trunc}(a/c), \text{trunc}(a/d), \text{trunc}(b/c), \text{trunc}(b/d)\}$ | Since $0$ is not in the divisor, divide the 4 endpoint pairs (C truncation toward zero) | $[10, 20] /^\sharp [2, 5] = [10/5,\; 20/2] = [2, 10]$ |
| **Division ($/^\sharp$) with $[c, d] = [0, 0]$** | **Guaranteed alarm** (`Invalid`); surviving normal flow = $\bot$ | Divisor is definitely zero: division by zero happens in every execution! | $[10, 20] /^\sharp [0, 0] \implies \text{Alarm!} \to \bot$ |
| **Division ($/^\sharp$) with $0 \in [c, d]$ and $[c, d] \neq [0, 0]$** | **Emits alarm** for possible division by zero; on the surviving normal path, splits $Y \setminus \{0\}$ into $[c, -1]$ and $[1, d]$ and joins with $\sqcup^\sharp$! | The divisor *may* be zero (triggers alarm), yet on executions that do *not* abort the divisor is $\le -1$ or $\ge 1$ | See step-by-step calculation below! |

**Step-by-step calculation of division when zero lies inside the divisor:**
Suppose $[10, 20] /^\sharp [-2, 5]$ (under C truncated integer division):
1. Since $0 \in [-2, 5]$, the analyzer **emits an alarm** (`Unknown: possible division by zero`).
2. To continue analyzing the code *after* the division (assuming the program did not abort), we remove `0` from the divisor: $[-2, 5] \setminus \{0\} = [-2, -1] \cup [1, 5]$.
3. We compute the two subcases separately:
   * $[10, 20] /^\sharp [-2, -1] = [20 / (-1),\; 10 / (-2)] = [-20, -5]$
   * $[10, 20] /^\sharp [1, 5] = [10 / 5,\; 20 / 1] = [2, 20]$
4. We merge the surviving outcomes with $\sqcup^\sharp$:
   $$[-20, -5] \sqcup^\sharp [2, 20] = [-20, 20]$$
*(Watch out for the classic mistake: if you did not remove `0` and tried dividing only by the endpoints $-2$ and $5$, you would get $[-10, 4]$—omitting $20 / 1 = 20$ and $20 / (-1) = -20$, which would be **unsound**!)* If the divisor has zero at an endpoint, such as $[0, 5]$, the positive subset is $[1, 5]$, yielding $[2, 20]$; if it is $[-2, 0]$, the negative subset is $[-2, -1]$, yielding $[-20, -5]$.

---

## 2. The Blind Spot of Intervals: Two Step-by-Step Examples

Because non-relational domains keep every variable in an isolated box, they lose all relationships between distinct variables [3, 43].

### Example 1: Equal Variables That Cancel Out (`y = x; z = x - y;`)

```c
void f(int x) {
    // Assume we only know x in [0, 10]
    int y = x;
    int z = x - y;
    int r = 100 / (z + 1); // Concretely, z == 0 and z + 1 == 1 (100% safe!)
}
```

Tracing line by line in the **Interval domain**:
1. Entry: $x \mapsto [0, 10]$.
2. `int y = x;`: The analyzer copies `x`'s interval to `y`: $x \mapsto [0, 10],\; y \mapsto [0, 10]$. **Yet it forgets that `y == x`!**
3. `int z = x - y;`: Applying interval subtraction:
   $$z \mapsto [0, 10] -^\sharp [0, 10] = [0 - 10,\; 10 - 0] = [-10, 10]$$
4. `z + 1`: $[-10, 10] +^\sharp [1, 1] = [-9, 11]$.
5. `100 / (z + 1)`: Because **`0` lies inside `[-9, 11]`**, the analyzer triggers a **FALSE ALARM** for division by zero—even though mathematically $z = x - x = 0$ always!

### Example 2: Array Access with a Symbolic Bound (`if (i < n) a[i]`)

```c
void access(int *a, int n, int i) {
    // We only know: a points to an array of length n,
    // n in [1, 100] and i in [0, 100].
    if (i < n) {
        a[i] = 42; // Safe in reality? Yes (0 <= i < n)!
    }
}
```

Tracing inside the `if (i < n)` branch in the **Interval domain**:
1. Before the `if`: $n \mapsto [1, 100],\; i \mapsto [0, 100]$.
2. Filtering by the guard `i < n` (i.e., $i \le n - 1$):
   * What is the largest possible value of `i` given $n \le 100$? $i \le 99 \implies i \mapsto [0, 99]$.
   * What is the smallest possible value of `n` given $i \ge 0$? $n \ge 1 \implies n \mapsto [1, 100]$.
3. Hence, the interval state inside the `if` is:
   $$i \mapsto [0, 99], \qquad n \mapsto [1, 100]$$
4. Now the analyzer checks the safety condition for accessing `a[i]`: it must prove $i < n$ for **all** pairs $(i, n)$ in the box $[0, 99] \times [1, 100]$. Yet the pair $(i = 99, n = 1)$ lies inside that rectangular box—and for it $99 < 1$ is **FALSE**! Therefore, the interval domain emits a **FALSE ALARM** for *out-of-bounds*!

---

## 3. Geometric View in the $(x, y)$ Plane: Boxes, Zones, Octagons, and Polyhedra

Why exactly did Intervals fail in both examples above? Plotting variables $(x, y)$ (or $(i, n)$) in the 2D Cartesian plane makes the answer visually immediate [3, 43]:

```text
(i, n) plane for: 0 <= i < n <= 10  (real triangle of valid states)

  n ^
 10 | * * * * * * * * * *      Intervals (Box [0,9] x [1,10]):
    | . * * * * * * * * *      Covers the ENTIRE rectangle (includes the
    | . . * * * * * * * *      impossible corner i=9, n=1 at bottom right!)
    | . . . * * * * * * *
    | . . . . * * * * * *      Zones / Octagons (i - n <= -1):
  1 | . . . . . . . . . *      Cut the plane along the 45-degree diagonal,
    +---------------------> i  excluding every point with i >= n!
      0 1 2 3 4 5 6 7 8 9
      (* = real points where i < n;  . = invalid corner included by the Box)
```

Each family of numerical domains corresponds to a type of geometric shape allowed to enclose the real points [3, 43]:

```mermaid
flowchart TD
    Signs["Signs: O(n) — Positive/negative axes only"] -->|"Refines to per-axis ranges"| Intervals["Intervals [l, u]: O(n) — Axis-aligned rectangles (Boxes)"]
    Intervals -->|"Adds +45 deg cuts: x - y <= c"| Zones["Zones / DBMs: O(n^3) — Polygons with 0, 90, and +45 deg edges"]
    Zones -->|"Adds -45 deg cuts: x + y <= c and -x - y <= c"| Octagons["Octagons: O(n^3) — Polygons with up to 8 sides"]
    Octagons -->|"Adds arbitrary slopes sum(a_i * x_i) <= c"| Polyhedra["Convex Polyhedra: Exponential — Any convex polygon"]
    Cong["Congruences: x = a mod m"] -->|"Reduced Product"| Intervals
```

### Technical Comparison and How Zones/Octagons/Polyhedra Solve the Examples

| Domain | Constraint Shape | Complexity | How it handles `y = x` and `if (i < n)` | What it CANNOT express |
| :--- | :--- | :--- | :--- | :--- |
| **Intervals** | $l \le x \le u$ | $O(n)$ | Fails on both (produces rectangular boxes) | Any correlation between two variables |
| **Congruences** | $x \equiv a \pmod m$ | $O(n)$ | Does not capture order ($<$); captures parity/alignment | Inequalities or upper/lower bounds |
| **Zones (DBMs)** | $x - y \le c$, $\pm x \le c$ | $O(n^3)$ | **Solves both!** `y = x` becomes $x - y \le 0 \land y - x \le 0$; `i < n` becomes $i - n \le -1$ | Sums `x + y <= 10` ($-45^\circ$ slope) |
| **Octagons** | $\pm x \pm y \le c$ | $O(n^3)$ | **Solves both** and also captures `i + j <= 10` (note `i + j == n` involves 3 variables, which octagons cannot express directly) | Coefficients other than $\pm 1$, such as `y == 2 * x` |
| **Convex Polyhedra** | $\sum_i a_i x_i \le c$ | Exponential | Solves both **and** `y == 2 * x`, `2i + j <= 3n`, etc. | Non-linear constraints such as $x^2 + y^2 \le 1$ or $x \cdot y \le 10$ |

**How an Octagon (or Zone) solves `y = x; z = x - y` step by step [3, 43]:**
1. Before: $0 \le x \le 10$.
2. `y = x`: The domain records $x - y \le 0$ and $y - x \le 0$.
3. `z = x - y`: By substitution and transitive closure in the difference graph ($z - x + y = 0$ combined with the inequalities), it immediately deduces $0 \le z \le 0$—that is, **exact $z = 0$**! The false alarm at `100 / (z + 1)` vanishes completely!

**How to scale $O(n^3)$ Octagons to thousands of variables?** Industrial analyzers (such as Astrée and Frama-C/Eva) do not build a single giant matrix containing all 5,000 program variables ($5000^3$ would be infeasible). Instead, they use **variable packing**: they identify small groups of variables that appear together in the same loops/expressions (e.g., packs of 4 to 15 variables) and run the octagon domain separately on each pack [11, 48].

---

## 4. Reduced Product: Intervals + Congruences

Consider a memory buffer accessed only at odd indices within `[0, 10]`:
* The **Intervals** domain says: $x \in [0, 10]$.
* The **Congruences** domain says: $x \equiv 1 \pmod 2$ (that is, $x$ is odd: $\{\dots, -1, 1, 3, 5, 7, 9, 11, \dots\}$).

If the two domains stay isolated (without mutual reduction), suppose the code tests `if (x <= 0)`:
* Intervals computes $[0, 10] \sqcap^\sharp (-\infty, 0] = [0, 0]$.
* Congruences still only knows that $x$ is odd.
* Without communication, neither discovers that the branch is **impossible** (no number equal to `0` is odd!).

The **Reduced Product** $\mathcal{I} \times_\rho \mathcal{C}$ applies the reduction operator $\rho$ [43]:

$$\rho\big([l, u],\; a \bmod m\big) = \big([l', u'],\; a \bmod m\big)$$

where $l' = \min \{ k \ge l \mid k \equiv a \pmod m \}$ and $u' = \max \{ k \le u \mid k \equiv a \pmod m \}$ (if $l' > u'$, return $\bot$).
* **How to read this in plain English:** *"Shrink the left endpoint $l$ upward to the first number matching congruence $a \bmod m$, and shrink the right endpoint $u$ downward to the last number matching $a \bmod m$. If the endpoints cross ($l' > u'$), the state is empty ($\bot$)."*
* **Immediate numerical example:**
  * $\rho([0, 10],\; 1 \bmod 2) = ([1, 9],\; 1 \bmod 2)$ (0 and 10 are even, so they were trimmed off!).
  * After `if (x <= 0)`: $\rho([0, 0],\; 1 \bmod 2)$ computes $l' = 1$ (first odd $\ge 0$) and $u' = -1$ (last odd $\le 0$). Since $1 > -1$, it returns **$\bot$**—proving that the `if (x <= 0)` branch is dead code!

In **Frama-C/Eva**, the base domain (`cvalue`) natively implements this exact cooperation between intervals and congruences (in the internal `ival` type) to track pointer alignments and offsets in `struct`s [11, 48].

---

## 5. Common Pitfalls & Engineering Mistakes

* **Implementing Interval Division Without Splitting Around Zero:** Attempting to use $[a/d, b/c]$ when $0 \in [c, d]$ or ignoring the case $c = -1, d = 1$ yields intervals smaller than the real values—a silent *unsoundness* bug. Always check whether $0 \in [c, d]$ and handle $[-c', -1]$ and $[1, d']$ separately before joining.
* **Enabling Polyhedra Globally Without Packing:** Turning on Convex Polyhedra for a C module with 100 variables can generate millions of vertices/constraints and exhaust RAM [3, 43]. Prefer `gauges` or `octagon` with packing, reserving Polyhedra for small, highly critical functions.
* **Expecting Octagons to Solve `y == 2 * x`:** Octagons only capture $\pm 1$ coefficients ($\pm x \pm y \le c$). Scaled relations (`y == 2 * x`) require **Polyhedra**, the **Gauges** domain (in Eva/IKOS for loop counters), or deductive **WP** verification [11, 41, 43].

---

## 6. Hands-On Lab (Week 22 — Part 1)

1. **Technical Comparison: Intervals vs. Octagons [43]:**
   Analyze the C snippet below and document step by step why Intervals trigger a false alarm on `a[i]` (assuming symbolic `n in [1, 1000]`) and how an Octagon over $\{i, n\}$ maintains $0 \le i$ and $i - n \le -1$ inside the loop:
   ```c
   int safe_search(int *a, int n, int target) {
       int i = 0;
       while (i < n) {
           if (a[i] == target) return i;
           i++;
       }
       return -1;
   }
   ```
2. **Reduction Operator in Python:** Implement `reduce_interval_congruence(l, u, a, m)` handling $m = 0$ (constant $x = a$), $l = -\infty$, $u = +\infty$, and returning `None` ($\bot$) when $l' > u'$. Test with `([0, 10], 1, 2)` $\to$ `([1, 9], 1, 2)` and `([0, 0], 1, 2)` $\to$ `None`.

---

## References

> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation — and core texts *Static Program Analysis* (Møller & Schwartzbach) and *Principles of Abstract Interpretation* (P. Cousot) ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))

---

## Navigation

* **Previous:** [02 — Galois Connections & Soundness Theorem](./02-galois-connections-and-soundness.md)
* **Up:** [Stage 11 Index](./README.md)
* **Next:** [04 — Widening, Narrowing, Partitioning & Under-Approximation](./04-widening-narrowing-and-underapproximation.md)
