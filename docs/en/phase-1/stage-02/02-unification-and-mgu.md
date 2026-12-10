# 02 — Unification Algorithm & Most General Unifier (MGU)

[Stage Index](./README.md) | [Previous: 01 — First-Order Logic, Equality & Interpretations](./01-first-order-logic-and-interpretations.md) | [Next: 03 — Pure Functional Programming & Curry–Howard Isomorphism](./03-functional-programming-and-curry-howard.md)

---

When you write a generic function `first<T>(list: List<T>) -> T` in Rust or TypeScript and call it with `List<Int>`, how does the compiler automatically deduce that `T` must be `Int`? Or, in formal verification, if a prover knows $\forall x.\, \text{Safe}(\text{double}(x))$ and needs to check $\neg \text{Safe}(y)$, how does it discover that setting $y = \text{double}(x)$ produces a contradiction?

In propositional logic, two literals matched in the resolution rule only when they were letter-for-letter identical ($p$ and $\neg p$). In First-Order Logic, we need an algorithm that automatically finds the "variable instantiation" that makes two expressions identical—such as matching $f(x, g(x))$ with $f(h(z), y)$. That algorithm is **First-Order Unification** [19].

---

## Concepts & Terminology

* **Syntactic Identity ($s \equiv t$):** indicates that terms $s$ and $t$ are **the exact same symbol tree** character by character (for example, $f(a) \equiv f(a)$, whereas $x \not\equiv f(a)$ even though $x$ could become $f(a)$ after substitution).
* **Substitution ($\theta = \{x_1 \mapsto t_1, \dots, x_n \mapsto t_n\}$):** a finite mapping that replaces distinct variables $x_i$ with terms $t_i$ (requiring $x_i \not\equiv t_i$, no trivial $x \mapsto x$ bindings). The notation $t\theta$ means "apply $\theta$ simultaneously to all variables inside $t$".
  * *Careful:* "simultaneous" means that if $\theta = \{x \mapsto y,\; y \mapsto a\}$, then $(f(x, y))\theta = f(y, a)$, **not** $f(a, a)$!
* **Substitution Composition ($\sigma \circ \theta$):** apply $\theta$ first and then $\sigma$ to the result: $t(\sigma \circ \theta) \triangleq (t\theta)\sigma$.
* **Unifier:** a substitution $\theta$ that makes two terms $s$ and $t$ syntactically identical after application, i.e., $s\theta \equiv t\theta$.
* **Most General Unifier (MGU):** the "best" possible unifier—one that performs **only the strictly necessary substitutions**, without inventing arbitrary constants. Formally, $\theta$ is an MGU of $(s, t)$ if for any other unifier $\sigma$, there exists a complementary substitution $\lambda$ such that $\sigma = \lambda \circ \theta$ [19].
* **Unification Equation ($s \stackrel{?}{=} t$):** an open problem asking "find a substitution $\theta$ that makes $s\theta \equiv t\theta$".
* **$\text{vars}(t)$:** the set of all variables occurring inside term $t$ (for example, $\text{vars}(f(x, g(z))) = \{x, z\}$).
* **Clash (Symbol Conflict):** unrecoverable error when attempting to unify two functions with different names (e.g., $f(x) \stackrel{?}{=} g(x)$) or different arities (e.g., $f(x) \stackrel{?}{=} f(x, y)$).
* **Occurs Check:** safety check that rejects equations of the form $x \stackrel{?}{=} f(x)$, where $x \in \text{vars}(f(x))$ ("$x$ occurs inside the term on the right").

---

## 1. Why Does the Most General Unifier (MGU) Matter?

Consider the pair of terms $P(x, f(y))$ and $P(g(z), w)$:
* The substitution $\sigma = \{x \mapsto g(a),\; w \mapsto f(b),\; z \mapsto a,\; y \mapsto b\}$ is a valid unifier (both become $P(g(a), f(b))$), **but it over-specializes!** It guessed constants $a$ and $b$ that nobody asked for, losing all other solutions where $z$ and $y$ could be `0`, `1`, `h(k)`, etc.
* By contrast, $\theta = \{x \mapsto g(z),\; w \mapsto f(y)\}$ is the **Most General Unifier (MGU)**: applying $\theta$, both terms become $P(g(z), f(y))$. Any other unifier $\sigma$ can be recovered from $\theta$ by composing $\lambda = \{z \mapsto a, y \mapsto b\}$.

In automated theorem provers (Vampire, E) and type systems (OCaml, Haskell, Rust, Lean), preserving the MGU ensures the algorithm **never misses valid proofs or rejects well-typed programs** [19]. Moreover, the MGU is **unique** up to variable renaming.

---

## 2. Martelli–Montanari Algorithm (Unification in 6 Rules)

In 1982, Martelli and Montanari formulated unification cleanly as a rewrite system over a finite set of equations $E = \{s_1 \stackrel{?}{=} t_1, \dots, s_k \stackrel{?}{=} t_k\}$:

```mermaid
flowchart TD
    Eq["Set of Equations E"] --> Check{"Select equation s ?= t"}
    Check -->|"1. f(s1..sn) ?= f(t1..tn)"| Decomp["Decomposition: replace with {s1 ?= t1, ..., sn ?= tn}"]
    Check -->|"2. f(...) ?= g(...) with f ≠ g or arities ≠"| Fail["FAIL: Symbol Clash"]
    Check -->|"3. x ?= x"| Del["Trivial Removal: delete equation"]
    Check -->|"4. t ?= x (t is not a variable)"| Swap["Orientation: flip to x ?= t"]
    Check -->|"5. x ?= t with x ∈ vars(t) and x ≠ t"| Occ["FAIL: Occurs Check!"]
    Check -->|"6. x ?= t with x ∉ vars(t) and x occurs in E"| Elim["Elimination: apply {x ↦ t} to remaining equations in E"]
    Decomp --> Eq
    Del --> Eq
    Swap --> Eq
    Elim --> Eq
```

**How to read the rules in plain English:**
1. **Decomposition:** if both sides start with the *same* function $f$, their arguments must match position by position. (Special case: for two matching constants $a \stackrel{?}{=} a$, with 0 arguments, the equation simply disappears!)
2. **Clash:** if one side starts with $f$ and the other with $g \neq f$, they can never match $\to$ **FAIL**.
3. **Trivial Removal:** $x \stackrel{?}{=} x$ is already always true $\to$ delete it.
4. **Orientation:** we want variables on the left (`x ?= t`), so we flip `t ?= x`.
5. **Occurs Check:** if `x` appears inside `t` (and `t` is not simply `x`), no finite tree solves `x = ...x...` $\to$ **FAIL**.
6. **Elimination:** if `x ?= t` is clean ($x \notin \text{vars}(t)$) and $x$ still appears in *other* equations of $E$, we substitute $x$ with $t$ in all other equations (keeping `x ?= t` saved as part of the final solution).

When no more rules apply, $E$ is in **solved form** $\{x_1 \stackrel{?}{=} t_1, \dots, x_m \stackrel{?}{=} t_m\}$ and directly defines the MGU $\theta = \{x_1 \mapsto t_1, \dots, x_m \mapsto t_m\}$!

---

## 3. Three Worked Examples by Hand (Step by Step)

### Example 1 — Success (Finding the MGU)
Unify $E_0 = \{\; f(x, g(x)) \stackrel{?}{=} f(h(z), y) \;\}$.

| Step | Selected Equation | Applied Rule | Resulting State of $E$ |
| :-: | :--- | :--- | :--- |
| **1** | $f(x, g(x)) \stackrel{?}{=} f(h(z), y)$ | **Decomposition ($f$)** | $\{x \stackrel{?}{=} h(z),\; g(x) \stackrel{?}{=} y\}$ |
| **2** | $x \stackrel{?}{=} h(z)$ | **Elimination ($x \mapsto h(z)$)** | $\{x \stackrel{?}{=} h(z),\; g(h(z)) \stackrel{?}{=} y\}$ |
| **3** | $g(h(z)) \stackrel{?}{=} y$ | **Orientation** | $\{x \stackrel{?}{=} h(z),\; y \stackrel{?}{=} g(h(z))\}$ |

Solved form reached! **MGU:** $\theta = \{x \mapsto h(z),\; y \mapsto g(h(z))\}$.
*Check:* $f(x, g(x))\theta = f(h(z), g(h(z))) = f(h(z), y)\theta$.

```mermaid
flowchart LR
    T1["Term 1: f(x, g(x))"] -->|"Apply θ = {x ↦ h(z), y ↦ g(h(z))}"| Res["Identical Tree: f(h(z), g(h(z)))"]
    T2["Term 2: f(h(z), y)"] -->|"Apply θ"| Res
```

### Example 1B — Success with Variable Chaining and Multiple Eliminations
To see how `solved` updates already-recorded substitutions, trace $p(a, x, h(g(z))) \stackrel{?}{=} p(z, h(y), h(y))$:

| Step | Selected Equation | Applied Rule | Resulting State ($E$ + $\text{solved}$) |
| :-: | :--- | :--- | :--- |
| **1** | $p(a, x, h(g(z))) \stackrel{?}{=} p(z, h(y), h(y))$ | **Decomposition ($p$)** | $\{a \stackrel{?}{=} z,\; x \stackrel{?}{=} h(y),\; h(g(z)) \stackrel{?}{=} h(y)\}$ |
| **2** | $a \stackrel{?}{=} z$ | **Orientation** | $\{z \stackrel{?}{=} a,\; x \stackrel{?}{=} h(y),\; h(g(z)) \stackrel{?}{=} h(y)\}$ |
| **3** | $z \stackrel{?}{=} a$ | **Elimination ($z \mapsto a$)** | $\{x \stackrel{?}{=} h(y),\; h(g(a)) \stackrel{?}{=} h(y)\}$; `solved={z↦a}` |
| **4** | $h(g(a)) \stackrel{?}{=} h(y)$ | **Decomposition ($h$)** | $\{x \stackrel{?}{=} h(y),\; g(a) \stackrel{?}{=} y\}$ |
| **5** | $x \stackrel{?}{=} h(y)$ | **Elimination ($x \mapsto h(y)$)** | $\{g(a) \stackrel{?}{=} y\}$; `solved={z↦a, x↦h(y)}` |
| **6** | $g(a) \stackrel{?}{=} y$ | **Orientation** | $\{y \stackrel{?}{=} g(a)\}$ |
| **7** | $y \stackrel{?}{=} g(a)$ | **Elimination ($y \mapsto g(a)$)** | **`solved = {z↦a, x↦h(g(a)), y↦g(a)}`** *(note `x` was updated!)* |

### Example 2 — Failure by *Clash* (Incompatible Symbols)
Unify $E_0 = \{\; p(a, k(x), h(z)) \stackrel{?}{=} p(z, h(y), h(y)) \;\}$.

| Step | Selected Equation | Applied Rule | Resulting State of $E$ |
| :-: | :--- | :--- | :--- |
| **1** | $p(a, k(x), h(z)) \stackrel{?}{=} p(z, h(y), h(y))$ | **Decomposition ($p$)** | $\{a \stackrel{?}{=} z,\; k(x) \stackrel{?}{=} h(y),\; h(z) \stackrel{?}{=} h(y)\}$ |
| **2** | $a \stackrel{?}{=} z$ | **Orientation** | $\{z \stackrel{?}{=} a,\; k(x) \stackrel{?}{=} h(y),\; h(z) \stackrel{?}{=} h(y)\}$ |
| **3** | $z \stackrel{?}{=} a$ | **Elimination ($z \mapsto a$)** | $\{z \stackrel{?}{=} a,\; k(x) \stackrel{?}{=} h(y),\; h(a) \stackrel{?}{=} h(y)\}$ |
| **4** | $k(x) \stackrel{?}{=} h(y)$ | **CLASH (`k` $\neq$ `h`)** | **FAIL (`ClashError`)!** |

No substitution for `x` or `y` can change root symbol `k` into `h`.

### Example 3 — Failure by *Occurs Check* and the Paradox if Omitted
Unify $E_0 = \{\; f(x, g(x)) \stackrel{?}{=} f(g(y), y) \;\}$.

| Step | Selected Equation | Applied Rule | Resulting State of $E$ |
| :-: | :--- | :--- | :--- |
| **1** | $f(x, g(x)) \stackrel{?}{=} f(g(y), y)$ | **Decomposition ($f$)** | $\{x \stackrel{?}{=} g(y),\; g(x) \stackrel{?}{=} y\}$ |
| **2** | $x \stackrel{?}{=} g(y)$ | **Elimination ($x \mapsto g(y)$)** | $\{x \stackrel{?}{=} g(y),\; g(g(y)) \stackrel{?}{=} y\}$ |
| **3** | $g(g(y)) \stackrel{?}{=} y$ | **Orientation** | $\{x \stackrel{?}{=} g(y),\; y \stackrel{?}{=} g(g(y))\}$ |
| **4** | $y \stackrel{?}{=} g(g(y))$ | **OCCURS CHECK ($y \in \text{vars}(g(g(y)))$)** | **FAIL (`OccursCheckError`)!** |

**Why does omitting the occurs check destroy logic?**
Suppose a buggy verifier accepts $y = g(g(y))$ (creating a circular infinite term $g(g(g(\dots)))$). In First-Order Logic, if we have the completely consistent axioms $\forall u.\, \text{Less}(u, g(u))$ (*"every number is less than its next"*) and $\forall v.\, \neg \text{Less}(v, v)$ (*"nothing is less than itself"*), a prover without the occurs check unifies $v \stackrel{?}{=} u$ and $v \stackrel{?}{=} g(u)$, deriving a bogus contradiction! Every formal verifier and type checker (Vampire, Z3, Lean, Rocq, Rust, OCaml) **enforces** the occurs check [19].

---

## 4. Where Unification Appears in the Real World

1. **First-Order Resolution (ATP):** Trace a complete step-by-step refutation using MGU to prove Socrates is mortal from clauses $\{C_1: (\neg \text{Human}(x) \lor \text{Mortal}(x)),\; C_2: (\text{Human}(\text{socrates})),\; C_3: (\neg \text{Mortal}(\text{socrates}))\}$:
   * **Step 1:** Literals $\neg \text{Human}(x)$ and $\text{Human}(\text{socrates})$ are not identical, but we unify $\text{Human}(x) \stackrel{?}{=} \text{Human}(\text{socrates})$, obtaining MGU $\theta_1 = \{x \mapsto \text{socrates}\}$.
   * **Step 2:** Apply $\theta_1$ to $C_1$ to get $(\neg \text{Human}(\text{socrates}) \lor \text{Mortal}(\text{socrates}))$ and resolve with $C_2$, deriving $R_1: (\text{Mortal}(\text{socrates}))$ [19].
   * **Step 3:** Resolve $R_1$ with $C_3: (\neg \text{Mortal}(\text{socrates}))$ (empty MGU $\theta_2 = \{\}$), deriving **$\square$**!
2. **Type Inference in Compilers (Hindley–Milner):** When type-checking a generic expression in Rust, Haskell, or OCaml, the compiler solves equations like $\text{List}(\text{Pair}(A, \text{Int})) \stackrel{?}{=} \text{List}(\text{Pair}(\text{Bool}, B))$, directly obtaining MGU $\{A \mapsto \text{Bool},\; B \mapsto \text{Int}\}$—and the occurs check prevents illegal infinite recursive types like `T = List<T>` without a `struct`/`enum`!

*(Efficiency note: repeatedly substituting entire trees can take exponential time on shared terms; in production, terms are represented as DAGs with Union-Find, achieving nearly linear $O(n)$ time—the Paterson–Wegman algorithm.)*

### 4 Common Pitfalls When Implementing Unification from Scratch
1. **Forgetting to update the `solved` dictionary:** when applying Rule 6 (`x ↦ t`), we must substitute `t` for `x` **both** in the remaining equations `eqs` **and** in the values already stored in `solved`! Otherwise, `solved` can end with unexpanded chains like `{x ↦ y, y ↦ a}` instead of `{x ↦ a, y ↦ a}`.
2. **Applying substitutions sequentially instead of simultaneously:** when applying `{x ↦ y, y ↦ a}` to `f(x, y)`, each original variable must be looked up *once* at the leaf `Var` node—which is why `apply_subst` below calls `sub.get(t.name, t)` without recursing into the returned term.
3. **Forgetting to check arity when function names match:** `f(x)` and `f(x, y)` share the name `"f"`, yet have distinct arities `1` and `2`—they must raise `ClashError` before calling `zip(s.args, t.args)` (in Python, `zip` silently truncates to the shorter list!).
4. **Skipping the `s == t` check before the occurs check:** if we checked `x ∈ vars(t)` on the trivial equation `x ?= x`, we would raise a spurious `OccursCheckError`! Rule 3 (`s == t -> continue`) must always come first.

---

## 5. Complete Python Implementation (~75 lines)

Below is the complete Martelli–Montanari algorithm in Python, ready to run on all three examples above:

```python
from dataclasses import dataclass
from typing import Union

@dataclass(frozen=True)
class Var:
    name: str
    def __repr__(self) -> str: return self.name

@dataclass(frozen=True)
class App:
    fn: str
    args: tuple["Term", ...] = ()
    def __repr__(self) -> str:
        return self.fn if not self.args else f"{self.fn}({', '.join(map(repr, self.args))})"

Term = Union[Var, App]
class ClashError(Exception): pass
class OccursCheckError(Exception): pass

def free_vars(t: Term) -> set[str]:
    if isinstance(t, Var):
        return {t.name}
    return set().union(*(free_vars(a) for a in t.args))

def apply_subst(t: Term, sub: dict[str, Term]) -> Term:
    if isinstance(t, Var):
        return sub.get(t.name, t)
    return App(t.fn, tuple(apply_subst(a, sub) for a in t.args))

def unify(equations: list[tuple[Term, Term]]) -> dict[str, Term]:
    eqs = list(equations)
    solved: dict[str, Term] = {}
    while eqs:
        s, t = eqs.pop(0)
        if s == t:
            continue  # Rule 3: Trivial removal (x ?= x or c ?= c)
        if isinstance(s, App) and isinstance(t, App):
            if s.fn != t.fn or len(s.args) != len(t.args):
                raise ClashError(f"Clash between {s} and {t}")  # Rule 2
            eqs = list(zip(s.args, t.args)) + eqs  # Rule 1: Decomposition
        elif isinstance(t, Var):
            eqs.insert(0, (t, s))  # Rule 4: Orientation (variable on the left)
        elif isinstance(s, Var):
            if s.name in free_vars(t):
                raise OccursCheckError(f"Occurs check: {s} occurs in {t}")  # Rule 5
            step = {s.name: t}
            # Rule 6: Apply {s -> t} to remaining equations and already solved bindings
            eqs = [(apply_subst(a, step), apply_subst(b, step)) for a, b in eqs]
            solved = {k: apply_subst(v, step) for k, v in solved.items()}
            solved[s.name] = t
    return solved

if __name__ == "__main__":
    x, y, z = Var("x"), Var("y"), Var("z")
    a = App("a")
    f = lambda *xs: App("f", xs); g = lambda *xs: App("g", xs)
    h = lambda *xs: App("h", xs); k = lambda *xs: App("k", xs); p = lambda *xs: App("p", xs)
    print("Ex1 MGU:", unify([(f(x, g(x)), f(h(z), y))]))
    try:
        unify([(p(a, k(x), h(z)), p(z, h(y), h(y)))])
    except ClashError as e:
        print("Ex2 Clash:", e)
    try:
        unify([(f(x, g(x)), f(g(y), y))])
    except OccursCheckError as e:
        print("Ex3 Occurs Check:", e)
```

---

## Lab Guide

1. Manually trace the Martelli–Montanari algorithm in a step-by-step table for the pairs:
   * (a) $p(a, x, h(g(z))) \stackrel{?}{=} p(z, h(y), h(y))$ *(check your table against Example 1B!)*
   * (b) $\text{add}(x, \text{mul}(y, z)) \stackrel{?}{=} \text{add}(\text{mul}(z, w), w)$
   * (c) $\text{pair}(x, f(y)) \stackrel{?}{=} \text{pair}(y, x)$
2. Construct a pair of terms that fails due to **arity** *clash* (same function name, different number of arguments) and another that fails due to an indirect *occurs check* involving 2 variables ($x \stackrel{?}{=} f(y)$ and $y \stackrel{?}{=} g(x)$).
3. Run the Python script above and test all these pairs, confirming that in success cases `apply_subst` makes both sides equal and in invalid cases it raises the expected exception (`ClashError` vs. `OccursCheckError`).

---

## References

* **[19]** Laura Kovács & Andrei Voronkov — *First-Order Theorem Proving and VAMPIRE*.
