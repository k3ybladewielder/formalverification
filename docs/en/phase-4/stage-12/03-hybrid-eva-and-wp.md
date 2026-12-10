# 03 — Hybrid Synergy: Eva + WP for Residual Alarms

[Stage 12 Index](./README.md) | [Previous: 02 — CLI Workflow, ACSL Stubs, RTE Plugin & Eva Tuning](./02-eva-cli-rte-and-tuning.md) | [Next: 04 — Large-Scale Analysis: Meta Infer, CodeContracts & NASA IKOS](./04-industrial-analyzers-infer-ikos.md)

---

In the previous module, we eliminated false alarms in Frama-C/Eva by tuning `-eva-slevel`, `-eva-partition-history`, and the relational domains `equality`, `gauges`, and `octagon`. Yet even after the best possible tuning, some alarms remain **`Unknown`** [11, 50].

This happens because automatic numerical domains have a clear expressive boundary: they cannot see **non-linear relations** (such as $x \cdot (10 - x) \le 25$ or $x^2 + y^2$) or **universal quantifiers over array elements** ($\forall k.\; 0 \le k < n \implies a[k] \ge 0$). Conversely, using deductive verification (**WP**) alone on a 100k-line C project would require writing `loop invariant` and `assigns` annotations manually on hundreds of loops! Frama-C's industrial solution combines both worlds: let **Eva** automatically clear ~95–99% of RTEs and invoke **WP** solely on **residual alarms** and functional contracts—strictly guaranteeing **absence of circular dependencies** in proofs [11, 50].

---

## Core Concepts & Terminology

### 1. Boundary Between Abstract Interpretation and Deductive Proof

* **Residual Alarm:**
  An RTE or ACSL assertion that remains `Unknown` after Eva tuning because the reason it holds requires non-linear algebra, quantifiers, or symbolic reasoning beyond intervals/octagons [11, 50].
* **WP (*Weakest Precondition*) Plugin:**
  Frama-C's *auto-active* deductive verification engine (studied in Phase 2, Stage 5) [5, 11, 35, 50]. Unlike Eva (which propagates numerical sets forward without human-written loop invariants), WP translates the C function and its ACSL contracts into First-Order Logic formulas (via the **Why3** platform) and asks SMT solvers (**Alt-Ergo**, **Z3**, **cvc5**) whether the negation of the property is unsatisfiable.
* **Property Status Consolidation:**
  The central Frama-C kernel mechanism that combines verdicts from multiple *plugins* into a single table [50]. If Eva proved 48 RTE assertions `Valid` and left 2 as `Unknown`, and WP proves those exact 2 `Valid`, the consolidated final report marks **50/50 `Valid`**!
* **Circular Dependency:**
  A severe logical flaw where proving property $P_1$ (by plugin A) assumes property $P_2$ as true, while proving $P_2$ (by plugin B) assumes $P_1$. Because "A proves B and B proves A" lets you prove any falsehood ($P \implies P$ is a tautology!), the Frama-C kernel maintains a directed dependency graph and rejects/flags *unfounded cycles* [50].

---

## 1. Why Neither Eva Nor WP Alone Suffices

| Criterion | Frama-C/Eva Alone (Abstract Interpretation) | Frama-C/WP Alone (Deductive / SMT) | Hybrid Synergy (Eva $\rightarrow$ WP) |
| :--- | :--- | :--- | :--- |
| **Human annotation effort** | Minimal (external *stubs* only) | High (`requires`, `ensures`, `assigns`, `loop invariant` on **every** function and loop) | Focused **only** on functions with residual alarms or functional contracts |
| **Legacy C code (*casts*, globals, bytes)** | Excellent via `cvalue` (bit-level memory) and interprocedural propagation | Struggles with global aliasing, `union`, and pointer-type *casts* | Eva verifies low-level code; WP focuses on clean algorithmic functions |
| **Non-linear arithmetic / Quantifiers** | Weak (tends to `Unknown` on `x * y` or `\forall k`) | Strong (SMTs decide/prove polynomial algebra and quantified arrays) | WP closes the ~1–5% of complex obligations that escape Eva [11, 50] |
| **Scalability on 100k lines** | High (automatic with `slevel` and packing) | Low without a dedicated verification team | **Optimal:** ~95–99% automatic in Eva + targeted proof in WP |

---

## 2. Step-by-Step Worked Example: Non-Linear Residual Alarm + WP Discharge

To see exactly where Eva stops and how WP takes over without circularity, consider the C function below (`src/hybrid_demo.c`): a lookup table `LUT[26]` whose index is computed by the quadratic expression `x * (10 - x)` for integer `x` in `[0, 10]`.

Mathematically, on $[0, 10]$, the parabola $f(x) = x(10 - x) = 10x - x^2$ attains its minimum $0$ at the endpoints ($x=0$ or $x=10$) and its **maximum value $25$** right at the midpoint ($x = 5 \implies 5 \times 5 = 25$). Hence, `LUT[idx]` with `int LUT[26]` is **100% safe**!

```c
// src/hybrid_demo.c
#include <stdint.h>

static int LUT[26];

/*@
  assigns LUT[0..25];
  ensures \forall integer k; 0 <= k < 26 ==> 0 <= LUT[k] <= 1000;
*/
void init_lut(void) {
    for (int k = 0; k < 26; k++) {
        LUT[k] = k * 40;
    }
}

/*@
  requires 0 <= x <= 10;
  assigns \nothing;
  ensures 0 <= \result <= 1000;
*/
int lookup_parabola(int x) {
    int y = 10 - x;

    // 1. Witness easily proved by Eva (optional, to illustrate Eva -> WP):
    /*@ assert eva_x_range: 0 <= x <= 10; */

    // 2. Non-linear expression (product of two correlated variables):
    int idx = x * y;

    // 3. Safe access relying on non-linearity (x * (10 - x) <= 25):
    return LUT[idx];
}

int main(void) {
    init_lut();
    int total = 0;
    for (int s = 0; s <= 10; s++) {
        total += lookup_parabola(s);
    }
    return total;
}
```

### Step 1: Running RTE + Eva (`-eva-domains octagon`)

```bash
frama-c src/hybrid_demo.c -rte \
  -then -eva -eva-slevel 16 -eva-domains equality,octagon \
  -save out/after_eva.sav
```

**What can Eva prove and what can it NOT prove?**
1. In `init_lut()`, with `-eva-slevel 16` or `octagon` (if `slevel >= 26`, it unrolls completely), Eva proves all `LUT[k]` accesses and overflows **`Valid`**. However, it does **not** prove the quantified postcondition `ensures \forall integer k; 0 <= k < 26 ==> ...` (which stays `Unknown` in Eva!).
2. In `lookup_parabola(int x)` (or when `x` comes from outside without per-point unrolling):
   * Eva proves `eva_x_range: 0 <= x <= 10` **`Valid`**, computes `y in [0, 10]`, and Octagon knows perfectly that `x + y == 10`!
   * Yet when multiplying two variables `idx = x * y`, **neither Intervals nor Octagons know the quadratic inequality** $x(10-x) \le 25$! Interval multiplication returns $[0, 10] \times^\sharp [0, 10] = [0, 100]$!
   * Consequently, on the RTE-injected assertion `/*@ assert rte: index_bound: idx < 26; */`, Eva sees `idx in [0, 100]` and emits the **residual alarm `Unknown`**!

### Step 2: Discharging the Residual Alarm and Postconditions in WP

Without rewriting `main` for WP, we load `out/after_eva.sav` and invoke `-wp` specifically on the target functions [11, 50]:

```bash
frama-c -load out/after_eva.sav \
  -wp \
  -wp-fct init_lut,lookup_parabola \
  -wp-prover alt-ergo,z3,cvc5 \
  -wp-timeout 10 \
  -save out/after_eva_wp.sav \
  -then -report
```

**How does WP solve it in milliseconds?**
* For `lookup_parabola`, WP generates the SMT proof obligation:
  $$(0 \le x \le 10 \land y = 10 - x \land idx = x \cdot y) \implies 0 \le idx < 26$$
  The SMT provers (**Alt-Ergo** / **Z3**) readily verify that the maximum of $x(10-x)$ over integers $[0, 10]$ is $25 < 26$, marking `index_bound: idx < 26` as **`Valid`**!
* For `init_lut` (with `loop invariant 0 <= k <= 26; loop invariant \forall integer j; 0 <= j < k ==> LUT[j] == j * 40; loop assigns k, LUT[0..25];`), WP proves the quantified postcondition `\forall integer k` and passes that guarantee back to the call in `lookup_parabola`, also closing `ensures 0 <= \result <= 1000` as **`Valid`**!
* At the end, **`-report`** consolidates the results from **both *plugins*** (`main` verified by Eva + `init_lut`/`lookup_parabola` closed by WP), reporting **100% `Valid`**!

### Step 3: Understanding the Proof Obligations (VCs) Generated by WP

For readers who have not looked under the hood of WP [35, 50], the *plugin* translates `init_lut` (after adding `loop invariant` and `loop assigns`) into **three independent proof obligations** dispatched to Alt-Ergo / Z3:
1. **Loop initialization (`k = 0`):** $(k = 0) \implies (0 \le k \le 26 \land \forall j.\; 0 \le j < 0 \implies \dots)$—trivially true vacuously!
2. **Inductive preservation (`k -> k + 1`):** Assuming $0 \le k < 26$ and that `LUT[0..k-1]` already holds `j * 40`, upon writing `LUT[k] = k * 40`, for every $j < k + 1$, either $j < k$ (holds by the prior invariant since `LUT[j]` was untouched!) or $j = k$ (holds by the assignment!).
3. **Loop exit (`k >= 26`):** $(0 \le k \le 26 \land k \ge 26) \implies k = 26$, so the universal invariant becomes precisely the postcondition `ensures \forall integer k; 0 <= k < 26 ==> 0 <= LUT[k] <= 1000`!

Meanwhile, all simple loops and calls in `main` continue to be verified **with zero lines of annotation** by Eva!

---

## 3. Acyclic Eva $\to$ WP Witness Handoff

A powerful advanced pattern described in the Frama-C literature [50] is using **Eva to assist WP** without introducing circular dependencies.

Suppose a function `process(int i)` receives a value computed by a complex hardware module (where WP cannot enter), yet **Eva** tracked the global dataflow from `main` and knows that at that point `0 <= x <= 100` always holds.
1. At the intermediate point we write: `/*@ assert eva_bound: 0 <= x <= 100; */`.
2. **Step 1 (Eva):** Eva proves `eva_bound` **`Valid`** using only the preceding code (without relying on anything proved by WP!).
3. **Step 2 (WP):** When analyzing the second half of the function, WP sees that `eva_bound` already has status `Valid` from Eva and can use it as a **hypothesis** to discharge a subsequent non-linear formula!

```mermaid
flowchart LR
    Code["Code + Stubs + Assert eva_bound"] -->|"Step 1: -eva"| Eva["Eva proves: eva_bound = Valid (independent of WP)"]
    Eva -->|"Acyclic edge (Eva -> WP)"| WP["WP uses eva_bound as hypothesis to prove index_bound and ensures = Valid"]
    WP -->|"Step 3: -report"| Report["Acyclic Graph (DAG): 100% Valid Without Circularity"]
```

**Explicit example of forbidden circularity (what NOT to do):**
Imagine two properties $P_A$ and $P_B$:
* In the contract of `helper()`, we write `ensures P_B: \result <= 10;`.
* **Eva** trusts that `ensures P_B` to prove an assertion `assert P_A` in the caller.
* Yet when trying to prove `helper()` in **WP**, we put a `requires P_A;` that was only accepted in the caller because Eva relied on `P_B`!
We now have the cycle $P_B \xrightarrow{\text{Eva}} P_A \xrightarrow{\text{WP}} P_B$: **neither proved the base without assuming the other**! The Frama-C kernel tracks the directed dependency graph and flags such cycles as *unfounded cycles*, preventing a false `Valid` proof [50]. The golden rule is to keep flow strictly one-way: **Eva proves low-level numerical/memory facts $\rightarrow$ WP consumes those facts as hypotheses to close non-linear/functional properties**.

---

## 4. Essential CLI Options in the Eva + WP Synergy

* **`-wp-fct fn1,fn2`:** Restricts WP execution solely to functions that had residual alarms or functional contracts, saving minutes of SMT calls on functions already cleared by Eva [11, 50].
* **`-wp-prop="<tag>"`:** Filters exactly which obligations WP should target (for example, `-wp-prop="rte"` to focus only on RTE-injected alarms, or `-wp-prop="-@valid"` to skip everything already `Valid`).
* **`-wp-model Typed+var` / `-wp-rte`:** Selects WP's memory model (`Typed` by default); avoid mixing `-wp-rte` with `-rte` already executed earlier so identical assertions are not duplicated.
* **`-then -report`:** Prints the final consolidation per function and globally, breaking down how many properties were proved by Eva, how many by WP, and whether any `Unknown` or `Valid under hypotheses` remains [50].

### Example Consolidated Output (`-report`)

After running Step 1 (Eva) followed by Step 2 (WP) on `src/hybrid_demo.c`, the consolidated report prints an auditable summary similar to:

```text
[report] Computing properties status...
--------------------------------------------------------------------------------
--- Properties of Function 'init_lut'
--------------------------------------------------------------------------------
[  Valid  ] Post-condition (file src/hybrid_demo.c, line 8)
            by Wp.typed.
[  Valid  ] Assigns (file src/hybrid_demo.c, line 7)
            by Wp.typed.
[  Valid  ] Assertion 'rte,signed_overflow' (line 12)
            by Eva.
--------------------------------------------------------------------------------
--- Properties of Function 'lookup_parabola'
--------------------------------------------------------------------------------
[  Valid  ] Assertion 'eva_x_range' (line 23)
            by Eva.
[  Valid  ] Assertion 'rte,index_bound' (line 29)
            by Wp.typed.
[  Valid  ] Post-condition (file src/hybrid_demo.c, line 18)
            by Wp.typed.
--------------------------------------------------------------------------------
[report] Summary: 6 proved (Eva: 2, Wp.typed: 4), 0 unknown, 0 invalid.
```

Observe how responsibility is clearly traced per property: **Eva** proves the numerical and direct-access obligations (`by Eva`), while **WP** closes precisely the non-linear and quantified alarms (`by Wp.typed`), yielding `0 unknown` and `0 invalid` without redundancy [50].

---

## 5. Common Pitfalls & Engineering Mistakes

* **Forgetting `assigns` and `loop assigns` When Invoking WP:** Eva infers internally what each function and loop modifies whenever it sees the source code. **WP**, by contrast, is strictly modular: if `loop assigns` is missing on a loop inside `-wp-fct` or `assigns` is missing on a called function, WP assumes all of memory was clobbered and fails every proof [35, 50]!
* **Memory-Model Conflict (`cvalue` vs. `Typed`):** Eva (`cvalue`) models memory in raw bytes/bits, accepting `memcpy` and `uint8_t*` *casts* over `struct`s. WP defaults to the `Typed` model, which assumes strict typing without arbitrary *type punning* [11, 48, 50]. Isolate *drivers*/serialization inside **Eva**'s scope, and typed mathematical/algorithmic functions inside **WP**'s scope!
* **Reading `-report` Without Checking `Valid under hypotheses`:** Always verify whether any properties are marked `Valid under hypotheses` (e.g., dependent on unproved `requires` in `main` or missing `loop assigns`). A hybrid chain is closed only when every root in the report is consolidated [50].

---

## 6. Hands-On Lab (Week 24 — Part 1)

1. **Reproducing the Non-Linear Residual Alarm:** Run Frama-C on `src/hybrid_demo.c` with `-rte -then -eva -eva-slevel 16 -eva-domains equality,octagon` and confirm that `index_bound: idx < 26` receives `Unknown` in Eva (even with Octagons!).
2. **WP Discharge and `-report` Audit:** Add the loop annotations to `init_lut`, run `-load out/after_eva.sav -wp -wp-fct init_lut,lookup_parabola -wp-prover alt-ergo,z3 -then -report`, and confirm the transition to 100% `Valid` with no circular-dependency warnings [11, 50].
3. **Selective Tag Filtering:** Test `-wp-prop="rte"` or `-wp-prop="-@valid"` to dispatch to WP **only** the assertions still unresolved by Eva, measuring the drop in proof obligations sent to the SMT solver.

---

## References

> * **[5]** hohieuai/awesome-formal-verification — GitHub ([Link](https://github.com/hohieuai/awesome-formal-verification))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[35]** Introduction to C program proof with Frama-C and its WP plugin — Allan Blanchard ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))

---

## Navigation

* **Previous:** [02 — CLI Workflow, ACSL Stubs, RTE Plugin & Eva Tuning](./02-eva-cli-rte-and-tuning.md)
* **Up:** [Stage 12 Index](./README.md)
* **Next:** [04 — Large-Scale Analysis: Meta Infer, CodeContracts & NASA IKOS](./04-industrial-analyzers-infer-ikos.md)
