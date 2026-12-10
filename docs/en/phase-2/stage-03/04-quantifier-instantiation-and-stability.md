# 04 — Quantifier Instantiation & Scaling Fragility

[Stage Index](./README.md) | [Previous: 03 — SMT-LIB Standard, Z3, cvc5 & Bitwuzla in Practice](./03-smt-lib-z3-cvc5-bitwuzla.md) | [Next Stage: 04 — Automated Theorem Provers (ATP) →](../stage-04/README.md)

---

Imagine a real and notorious scene among engineers using verifiers such as Dafny, Verus, or Frama-C: you write a function verified by Z3 that passes in **80 milliseconds**. The next day, you simply **rename a variable** from `idx` to `pos`—or add one extra `assert` in another function in the file—and without changing a comma of logic, Z3 hangs for **60 seconds** and returns `unknown`!

This bizarre phenomenon is called **solver instability** or the **butterfly effect** [6, 26]. It happens precisely at the boundary where we leave quantifier-free formulas (`QF_*`, decidable and predictable) and introduce **universal quantifiers** (`forall` / $\forall$), such as *"every element of the array of length $n$ is sorted"*—where SMT comes to rely on fragile instantiation heuristics such as **E-matching** [6].

---

## Core Concepts & Terminology

* ***Ground* vs. Quantified Formula:** A *ground* formula contains neither $\forall$ nor $\exists$ (free variables in a `SAT` query act as "there exists at least one value breaking the rule"). A quantified formula $\forall i.\, P(i)$ requires $P(i)$ to hold for **infinitely many** values of $i$ simultaneously.
* **E-graph (Equivalence Graph):** Internal data structure maintained by congruence closure storing all concrete (*ground*) terms known so far and which ones are equal to one another.
* **E-matching:** A heuristic invented in the Simplify verifier and adopted by Z3 and cvc5 to handle $\forall \vec{x}.\, \varphi(\vec{x})$. Instead of guessing random numbers ($0, 1, 2, \dots$) for $\vec{x}$, the solver looks for terms already present in the **E-graph** that match syntactically (modulo known equalities) against a chosen **pattern (*trigger*)** inside the quantifier body [6].
* **Trigger / Pattern (`:pattern`):** A subterm (or set of subterms, called a *multi-pattern*) containing all variables bound by $\forall$ that acts as an activation trigger. For instance, in $\forall i.\; 0 \le i < n \rightarrow \text{select}(a, i) > 0$, `select(a, i)` is a good *trigger*: whenever the program mentions `select(a, k)` for some `k`, the SMT solver substitutes `i := k` and adds the fact `0 <= k < n -> select(a, k) > 0`.
* **Matching Loop:** A vicious cycle where instantiating a quantifier creates **new terms** that fire the same *trigger* again and again ($f(0) \to f(1) \to f(2) \to \dots$), flooding solver memory with thousands of useless clauses until hitting a timeout or instance cap (`qi.max_instances`) [6].
* **MBQI (*Model-Based Quantifier Instantiation*):** A semantic alternative to *E-matching*. The solver first builds a candidate model $M$ satisfying only the *ground* part, then asks a sub-solver whether there exists some $\vec{x}$ where $\forall \vec{x}.\, \varphi(\vec{x})$ fails in $M$. If such a counterexample $c$ exists, it adds instance $\varphi(c)$ and retries; if not, $M$ holds across the entire domain (`sat`) [6].
* **`unknown` Result:** An honest answer from SMT saying *"I exhausted my budget or heuristics without proving `unsat` or guaranteeing `sat`"*—it must never be interpreted as verification success or a real program bug.

---

## 1. Why Quantifiers + Theories Break Decidability

Consider formalizing "the *array* `a` of length `n` is sorted":

$$\text{Sorted}(a, n) \triangleq \forall i, j \in \mathbb{Z}.\; (0 \le i < j < n) \longrightarrow \text{select}(a, i) \le \text{select}(a, j)$$

* **How to read in plain English:** We define `Sorted(a, n)` as: for any two integer indices $i$ and $j$, if $0 \le i < j < n$, then the element at `a[i]` is less than or equal to the element at `a[j]`.
* **Why does this make the problem undecidable?** By combining arithmetic (`LIA`), *arrays* (`Arrays`), and arbitrary quantifiers over indices, an *array* can encode the tape or registers of a Turing machine over time! By the Incompleteness / Halting Theorem, **no** algorithm can simultaneously be always sound, complete, and terminating for arbitrary `AUFLIA`.

---

## 2. *E-matching* vs. *MBQI*: How the Solver Decides What to Instantiate

```mermaid
flowchart TD
    F["Quantified Formula: forall x. P(x) + Ground Part"] --> SPLIT{"Instantiation Strategy"}
    SPLIT -->|"Syntactic: E-matching"| EGRAPH["Query E-graph for Triggers (:pattern)"]
    EGRAPH -->|"Term t matches modulo equality"| INST1["Generate ground instance P(t)"]
    INST1 -->|"If P(t) creates a new matching term!"| EGRAPH
    SPLIT -->|"Semantic: MBQI"| MODEL["Build Candidate Model M from Ground Part"]
    MODEL --> CHECK["Check in M: exists x such that NOT P(x)?"]
    CHECK -->|"UNSAT"| SAT(["SAT! M satisfies all x"])
    CHECK -->|"SAT with counterexample c"| INST2["Add instance P(c) and refine"]
    INST2 --> MODEL
```

### Anatomy of a *Matching Loop*
Suppose we write the strict monotonicity axiom:

$$\forall i : \mathbb{Z}.\; f(i) < f(i + 1)$$

* **How to read in plain English:** For every integer $i$, the value of $f(i)$ is strictly less than $f(i + 1)$.
* **Loop trace when the *trigger* is `f(i)` and `f(0)` is in the E-graph:**
  1. Generation 0: Term `f(0)` is in the E-graph and matches pattern `f(i)` with $i \mapsto 0$. Z3 instantiates `f(0) < f(0 + 1)`, creating the term **`f(1)`** in the E-graph!
  2. Generation 1: Now `f(1)` is in the E-graph and matches `f(i)` with $i \mapsto 1$. Z3 instantiates `f(1) < f(2)`, creating **`f(2)`**!
  3. Generation 2, 3, ..., $N$: The cycle repeats indefinitely until reaching `smt.qi.max_instances`, suffocating the CDCL core with thousands of useless clauses [6].

*Incompleteness note:* Besides looping, *E-matching* can also **fail to fire**! If you need to instantiate `i = k + 1` to close a proof, yet only `f(k)` exists in the E-graph (and never `f(k + 1)`), *E-matching* never generates the right instance and returns `unknown` even when the formula is valid!

---

## 3. Practical Example of the *Butterfly Effect* with E-matching

Why does renaming a variable or reordering two assertions turn Z3 from 20 ms into a *timeout*?

Consider two equivalent formulas over an axiom with **two possible triggers** (`P(x)` and `Q(x)`), or with equivalent terms in the E-graph:
* Every E-graph vertex carries an internal identifier (*AST ID*) derived from creation order and symbol-name hash tables.
* When Z3 is not given an explicit `:pattern`, it heuristically selects an automatic *trigger*—and when multiple terms match in the E-graph, it traverses them in an order tied to internal IDs and heuristic scores (*relevance / generation*).
* **Concrete scenario:** Suppose we have `forall x. (g(x) == 0 => h(x) == 1)` alongside a noisy quantifier `forall i. f(i) < f(i + 1)` and a chain `a0 = a1`, `f(a0) = 10`.
  * **Run 1 (variable `x`):** The *hash* / creation order causes E-matching to process the first quantifier before hitting `qi.max_instances`, finding the contradiction in **15 ms** (`unsat`).
  * **Run 2 (variable renamed to `z_idx` + one extra assertion):** The processing order in the E-graph shifts! The looping quantifier `f(i) < f(i + 1)` consumes the entire instantiation budget (`max_instances`) first, starving the second quantifier from firing in time—result: **`unknown` after *timeout***!

In real Dafny/Frama-C projects, this butterfly effect is mitigated by: (1) supplying clean `:pattern`s (without `+`, `*` operators), (2) limiting definition scope with `{:opaque}`, and (3) replacing long quantifier chains with **lemmas** (covered in Stage 05) [6, 26].

---

## 4. Practical Experiments in Python Z3 & SMT-LIB with Statistics

The script below compares: (1) an instant *ground* proof, (2) a quantified proof over *arrays*, (3) a controlled *matching loop*, and (4) the effect of toggling **MBQI** and instantiation limits [5, 6]:

```python
from z3 import (
    And, Array, ForAll, Function, Implies, Int, IntSort,
    Not, Select, Solver, sat, unknown, unsat
)


def ground_sorted_check() -> None:
    """Fragment QF_ALIA (quantifier-free): always decidable and instant."""
    s = Solver()
    a = Array("a", IntSort(), IntSort())
    for idx in range(3):
        s.add(Select(a, idx) <= Select(a, idx + 1))

    s.add(Not(Select(a, 0) <= Select(a, 3)))
    print("1) Ground check:", s.check())


def quantified_sorted_experiment() -> None:
    """Fragment AUFLIA (quantified): tests transitivity under scaling."""
    s = Solver()
    s.set("timeout", 2000)

    a = Array("a", IntSort(), IntSort())
    b = Array("b", IntSort(), IntSort())
    n = Int("n")
    i, j, k = Int("i"), Int("j"), Int("k")

    sorted_a = ForAll(
        [i, j],
        Implies(And(0 <= i, i < j, j < n), Select(a, i) <= Select(a, j)),
    )
    map_double = ForAll(
        [k],
        Implies(And(0 <= k, k < n), Select(b, k) == 2 * Select(a, k)),
    )
    sorted_b = ForAll(
        [i, j],
        Implies(And(0 <= i, i < j, j < n), Select(b, i) <= Select(b, j)),
    )

    s.add(n >= 0, sorted_a, map_double, Not(sorted_b))
    res = s.check()
    print("2) Quantified check:", res)
    if res == unknown:
        print("   Reason:", s.reason_unknown())


def matching_loop_and_butterfly_demo(mbqi_enabled: bool, max_inst: int) -> None:
    """Demonstrates instance explosion when trigger f(i) generates f(i+1)."""
    s = Solver()
    s.set("smt.mbqi", mbqi_enabled)
    s.set("smt.qi.max_instances", max_inst)

    f = Function("f", IntSort(), IntSort())
    i, x = Int("i"), Int("x")

    # Axiom creating f(i+1) from f(i) -> classic matching loop
    s.add(ForAll([i], f(i) < f(i + 1), patterns=[f(i)]))
    # Actual contradiction 2 steps away at x + 2: requires 2 instantiation steps
    s.add(f(x) == 10, f(x + 2) == 5)

    res = s.check()
    stats = s.statistics()
    qi = stats.get_key_value("quant instantiations") if "quant instantiations" in stats.keys() else 0
    print(f"3) mbqi={mbqi_enabled}, max_inst={max_inst} -> {res} (quant_instantiations={qi})")


if __name__ == "__main__":
    ground_sorted_check()
    quantified_sorted_experiment()
    matching_loop_and_butterfly_demo(mbqi_enabled=False, max_inst=1)
    matching_loop_and_butterfly_demo(mbqi_enabled=False, max_inst=50)
    matching_loop_and_butterfly_demo(mbqi_enabled=True, max_inst=50)
```

### Annotated Expected Output
```text
1) Ground check: unsat
2) Quantified check: unsat
3) mbqi=False, max_inst=1 -> unknown (quant_instantiations=1)
3) mbqi=False, max_inst=50 -> unsat (quant_instantiations=4)
3) mbqi=True, max_inst=50 -> unsat (quant_instantiations=3)
```
*Notice the critical lesson:* With `max_inst=1`, E-matching managed to instantiate $i = x$ (obtaining $f(x) < f(x+1)$), but lacked the budget for the second step $i = x + 1$ ($f(x+1) < f(x+2)$), returning **`unknown`** on a formula that is actually `unsat`! If another looping quantifier consumed that budget first (the *butterfly effect*), the exact same proof would fail silently.

### SMT-LIB v2 Equivalent with Explicit `:pattern`
```smt2
(set-logic AUFLIA)
(declare-fun f (Int) Int)
(declare-const x Int)

; Explicit trigger on f(i): every instantiation creates f(+ i 1) in the E-graph!
(assert (forall ((i Int))
  (! (< (f i) (f (+ i 1)))
     :pattern ((f i)))))

(assert (= (f x) 10))
(assert (= (f (+ x 2)) 5))
(check-sat)
```
Running with statistics on the command line:
```bash
z3 -st loop_demo.smt2
cvc5 --stats loop_demo.smt2
```
In the trailing statistics blocks (`:quant-instantiations` in Z3 or `instantiations` in cvc5), inspect how many times each quantifier fired before the answer was produced.

---

## Common Pitfalls

1. **A trigger that does not cover all bound variables:** In `(forall ((i Int) (j Int)) ... :pattern ((f i)))`, variable `j` is missing from the pattern! Z3 rejects or ignores the invalid pattern and falls back to an unpredictable heuristic trigger.
2. **Arithmetic inside *triggers* (`:pattern ((f (+ i 1)))`):** Never place `+`, `-`, or `*` inside a *trigger*. If the E-graph only contains `f(k)` (and `k = i + 1`), syntactic E-matching often fails to match `f(i + 1)`! Write `forall i, j. j == i + 1 => ...` with `:pattern ((f j))`, or use a clean `f(i)`.
3. **Treating `unknown` as `unsat` or `sat`:** `unknown` only means *inconclusive*. In critical systems, `unknown` is a verification failure until resolved.
4. **Insisting on SMT for purely quantified reasoning:** When a problem involves rich first-order axiom chains with $\forall/\exists$ (abstract algebra, domain logics, ontologies), superposition-based **Automated Theorem Provers (ATPs)** (Stage 04) outperform *E-matching* because they are **refutationally complete** for FOL [6, 17, 19].

---

## Lab Guide (Week 6 — Part 3)

1. Run the *ground* vs. quantified experiments in Python Z3 (`z3-solver`) and SMT-LIB (`AUFLIA`) [5, 6].
2. Enable `-st` (Z3) and `--stats` (cvc5) and measure `quant-instantiations` while varying `smt.qi.max_instances` and `smt.mbqi` (`true` vs. `false`).
3. Build an example with two competing quantifiers and try reproducing the *butterfly effect* by adding an auxiliary looping axiom (`g(i) == g(i + 1) + 1`) or capping `qi.max_instances`.
4. Write a short technical note summarizing: (a) when to stay in `QF_*`, (b) when to tune `:pattern` / enable MBQI, and (c) when to move to ATPs (Stage 04) or *auto-active* lemmas (Stage 05) [6, 26].

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
