# 01 — Propositional Syntax, Semantics & CNF (Tseitin)

[Stage Index](./README.md) | [Next: 02 — Propositional Modeling of Circuits & Control](./02-circuits-and-control-modeling.md)

---

Imagine you wrote the access-control rule for a banking system:

> *"If the user is an administrator (`admin`), OR if they have a valid token (`token`) AND their IP is allowlisted (`ip_ok`), then access is granted (`access`). However, if the account is blocked (`blocked`), access must never be granted."*

In rushed code, someone wrote:
```python
access = admin or token and ip_ok and not blocked
```
Because `and` has higher precedence than `or` in Python, if `admin` is `True` and `blocked` is also `True`, **`access` still evaluates to `True`**! How can we automatically check—across **all** possible combinations of those 4 variables—whether the implemented rule violates the security specification?

To answer this mechanically, we need two things: (1) an exact mathematical language for writing Boolean rules (**Propositional Logic** [4]) and (2) a standardized normal form for feeding them to an automated decision engine (**Conjunctive Normal Form — CNF** via the **Tseitin transformation**).

---

## Concepts & Terminology

Before any formula, review the exact meaning of every symbol and term used in this module:

* **Propositional Atom ($p \in \mathcal{P}$):** an indivisible Boolean variable (such as `admin` or `x1`) that can take only two values: $\top$ (true / `1`) or $\bot$ (false / `0`). The symbol $\mathcal{P}$ denotes the set of all available atoms, and $\in$ is read "belongs to".
* **Logical Connectives:** operators that combine atoms into larger formulas:
  * $\neg p$ ("not $p$"): flips the truth value of $p$.
  * $p \land q$ ("$p$ and $q$"): true only if both are $\top$.
  * $p \lor q$ ("$p$ or $q$"): true if at least one is $\top$.
  * $p \rightarrow q$ ("if $p$, then $q$"): false only when $p = \top$ and $q = \bot$.
  * $p \leftrightarrow q$ ("$p$ if and only if $q$"): true when $p$ and $q$ have the same value.
  * $p \oplus q$ ("$p$ exclusive-or $q$"): true when $p$ and $q$ have opposite values.
* **Literal ($l$):** the simplest unit used in verification algorithms—either a positive atom ($p$) or a negated atom ($\neg p$).
* **Clause:** a disjunction ($\lor$) of literals, for example $(p \lor \neg q \lor r)$. It is satisfied if **at least one** of its literals is true.
* **AST (Abstract Syntax Tree):** a syntax tree representing the parenthesized operator structure of a formula (for instance, the root is $\lor$, with children $p$ and $\land$).
* **Truth Table:** an exhaustive table listing all $2^n$ combinations of `0` and `1` for $n$ variables and computing the formula's final result in each row.
* **Valuation ($\nu : \mathcal{P} \to \{\top, \bot\}$):** a function that chooses a fixed value ($\top$ or $\bot$) for every atom—that is, **one specific row** of the truth table.
* **Satisfiable (SAT):** we write $\nu \models \varphi$ ("$\nu$ satisfies $\varphi$") when formula $\varphi$ evaluates to $\top$ under $\nu$. We say $\varphi$ is **SAT** if there exists **at least one** valuation $\nu$ with $\nu \models \varphi$.
* **Unsatisfiable (UNSAT):** no valuation satisfies $\varphi$ (the final column of the truth table is all $\bot$). Formally: $\forall \nu, \nu \not\models \varphi$ ("for every valuation $\nu$, $\nu$ does not satisfy $\varphi$").
* **Tautology / Validity ($\models \varphi$):** every possible valuation satisfies $\varphi$ (the final column of the truth table is all $\top$).
* **Logical Equivalence ($\varphi \equiv \psi$):** $\varphi$ and $\psi$ produce the exact same truth value ($\top$ or $\bot$) in all $2^n$ rows of the truth table.
* **Equisatisfiability ($\varphi \equiv_{\text{sat}} \psi$):** $\varphi$ is SAT if and only if $\psi$ is SAT. Unlike $\equiv$, formula $\psi$ may introduce fresh auxiliary variables and have truth tables of different sizes, as long as the final "does a solution exist?" answer is identical.

---

## 1. Truth Tables and the Duality Between Validity and Refutation

Rather than relying on memory, check the basic truth table of the connectives for two atoms $p$ and $q$:

| $p$ | $q$ | $\neg p$ | $p \land q$ | $p \lor q$ | $p \oplus q$ | $p \rightarrow q$ | $p \leftrightarrow q$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $\bot$ | $\bot$ | $\top$ | $\bot$ | $\bot$ | $\bot$ | $\top$ | $\top$ |
| $\bot$ | $\top$ | $\top$ | $\bot$ | $\top$ | $\top$ | $\top$ | $\bot$ |
| $\top$ | $\bot$ | $\bot$ | $\bot$ | $\top$ | $\top$ | $\bot$ | $\bot$ |
| $\top$ | $\top$ | $\bot$ | $\top$ | $\top$ | $\bot$ | $\top$ | $\top$ |

Look at row 3 of $p \rightarrow q$ ($p = \top, q = \bot$): it is the **only** case where implication fails. If you promised *"if it rains ($p$), I'll bring an umbrella ($q$)"*, you only break the promise if it rains and you don't bring one.

In formal verification, we want to prove that a property $P$ holds **whenever** system $S$ runs—that is, that $S \rightarrow P$ is a tautology ($\models S \rightarrow P$). Building a truth table for 100 variables would require $2^{100}$ rows—physically impossible. Instead, verifiers use **reduction by refutation**:

$$\models (S \rightarrow P) \quad \Longleftrightarrow \quad (S \land \neg P) \text{ is UNSAT}$$

**How to read this in plain English:** "Property $P$ always holds in system $S$ if and only if it is **impossible** for a situation to exist in which system $S$ holds and property $P$ is false at the same time."

**Concrete example (the access-control bug):**
Let $S$ be the implemented rule (`access` $\leftrightarrow (\text{admin} \lor (\text{token} \land \text{ip\_ok} \land \neg \text{blocked}))$) and $P$ be the security policy (`blocked` $\rightarrow \neg \text{access}$). We test $S \land \neg P$:
* $\neg P$ is $\neg(\text{blocked} \rightarrow \neg \text{access}) \equiv (\text{blocked} \land \text{access})$.
* Choosing valuation $\nu = \{\text{admin}=\top, \text{blocked}=\top, \text{token}=\bot, \text{ip\_ok}=\bot, \text{access}=\top\}$, we get $S = \top$ and $\neg P = \top$!
* Thus $S \land \neg P$ is **SAT**—and $\nu$ is precisely the **counterexample** (the test case proving the bug) [1]. If we fix the code to `(admin or (token and ip_ok)) and not blocked`, the solver returns **UNSAT**, proving correctness across all 16 combinations [1, 4].

---

## 2. Normal Forms: NNF and Naive CNF vs. Exponential Blowup

Industrial SAT solvers (MiniSat, Kissat, CaDiCaL) do not accept arbitrary syntax trees with $\rightarrow$, $\leftrightarrow$, and nested parentheses; they require every formula to be in **Conjunctive Normal Form (CNF)**: a large `AND` ($\bigwedge$) of clauses, where each clause is an `OR` ($\bigvee$) of literals:

$$\bigwedge_{i=1}^{m} \left( \bigvee_{j=1}^{k_i} l_{i,j} \right)$$

**How to read this in plain English:** "The entire formula is a list of $m$ constraints (clauses) that must all be satisfied simultaneously ($\bigwedge$), and each constraint $i$ offers $k_i$ alternatives joined by 'OR' ($\bigvee$)."

### Converting While Preserving Exact Equivalence (Naive Method)

1. **Eliminate $\leftrightarrow$ and $\rightarrow$:**
   * $(A \leftrightarrow B) \equiv (\neg A \lor B) \land (\neg B \lor A)$
   * $(A \rightarrow B) \equiv (\neg A \lor B)$
2. **Convert to NNF (Negation Normal Form):** push every negation $\neg$ down to the atoms using De Morgan's laws and double negation:
   * $\neg(A \land B) \equiv \neg A \lor \neg B$
   * $\neg(A \lor B) \equiv \neg A \land \neg B$
   * $\neg\neg A \equiv A$
3. **Distribute $\lor$ over $\land$:** apply $(A \land B) \lor C \equiv (A \lor C) \land (B \lor C)$ repeatedly until no $\lor$ appears above any $\land$.

### Full Step-by-Step Walkthrough: NNF $\to$ Naive CNF on a Real Formula

Consider the formula $\varphi = \neg\big((p \rightarrow q) \land (r \lor s)\big) \lor (p \land t)$. Let us convert it step by step:

1. **Eliminate $\rightarrow$:** replace $(p \rightarrow q)$ with $(\neg p \lor q)$:
   $$\varphi_1 = \neg\big((\neg p \lor q) \land (r \lor s)\big) \lor (p \land t)$$
2. **Obtain NNF (push $\neg$ inward):** apply $\neg(A \land B) \equiv \neg A \lor \neg B$ on the left block:
   $$\varphi_2 = \big(\neg(\neg p \lor q) \lor \neg(r \lor s)\big) \lor (p \land t)$$
   Apply De Morgan again to $\neg(\neg p \lor q) \equiv (\neg\neg p \land \neg q) \equiv (p \land \neg q)$ and to $\neg(r \lor s) \equiv (\neg r \land \neg s)$:
   $$\varphi_{\text{NNF}} = \big((p \land \neg q) \lor (\neg r \land \neg s)\big) \lor (p \land t)$$
   *(We reached NNF: all negations sit directly on the atoms $q, r, s$.)*
3. **Distribute $\lor$ over $\land$ (the bottleneck!):**
   * First distribute $(p \land \neg q) \lor (\neg r \land \neg s)$:
     $$((p \land \neg q) \lor \neg r) \land ((p \land \neg q) \lor \neg s) \equiv (p \lor \neg r) \land (\neg q \lor \neg r) \land (p \lor \neg s) \land (\neg q \lor \neg s)$$
   * Now we have 4 clauses and must distribute the remaining $\lor (p \land t)$ across **each** of the 4 clauses! Since $(C \lor (p \land t)) \equiv (C \lor p) \land (C \lor t)$, the 4 clauses double to **8 clauses**:
     $$(p \lor \neg r \lor p) \land (p \lor \neg r \lor t) \land (\neg q \lor \neg r \lor p) \land (\neg q \lor \neg r \lor t) \land \dots$$

See the danger? Every time an `OR` meets an `AND`, the clause count **multiplies**. On the family $\varphi_n = (x_1 \land y_1) \lor (x_2 \land y_2) \lor \dots \lor (x_n \land y_n)$, which takes only $O(n)$ characters in memory, distribution generates **$2^n$ clauses**! For $n = 30$, that is over 1 billion clauses.

---

## 3. The Tseitin Transformation (Linear CNF)

In 1968, **G. S. Tseitin** showed how to bypass this blowup [4, 25]: instead of distributing $\lor$ over $\land$, we assign a **fresh (auxiliary) variable name** $t_i$ to each internal node of the formula's AST and add small local clauses stating *"the value of $t_i$ equals the result of that subformula"*.

This does not preserve logical equivalence (because there are now variables $t_i$ that did not exist before), but it preserves **equisatisfiability** ($\varphi \equiv_{\text{sat}} \psi_{\text{Tseitin}}$) with strictly **linear** growth $O(|\varphi|)$ [4].

### Local Translation Table by Operator

| Operator / Subformula | Auxiliary Wire Definition | Equivalent CNF Clauses (why?) |
| :--- | :--- | :--- |
| **NOT** | $t \leftrightarrow \neg a$ | $(\neg t \lor \neg a) \land (t \lor a)$ *(if $t=1 \Rightarrow a=0$; if $t=0 \Rightarrow a=1$)* |
| **AND** | $t \leftrightarrow (a \land b)$ | $(\neg t \lor a) \land (\neg t \lor b) \land (t \lor \neg a \lor \neg b)$ |
| **OR** | $t \leftrightarrow (a \lor b)$ | $(t \lor \neg a) \land (t \lor \neg b) \land (\neg t \lor a \lor b)$ |
| **IMPLIES** | $t \leftrightarrow (a \rightarrow b)$ | $(t \lor a) \land (t \lor \neg b) \land (\neg t \lor \neg a \lor b)$ |
| **XOR** | $t \leftrightarrow (a \oplus b)$ | $(\neg t \lor \neg a \lor \neg b) \land (\neg t \lor a \lor b) \land (t \lor \neg a \lor b) \land (t \lor a \lor \neg b)$ |

### Tseitin Walkthrough on the Same Formula $\varphi$

Let us apply Tseitin to $\varphi = \neg\big((p \rightarrow q) \land (r \lor s)\big) \lor (p \land t)$ without any distributivity! We name each subexpression bottom-up:
* $v_1 \leftrightarrow (p \rightarrow q)$ $\implies (v_1 \lor p) \land (v_1 \lor \neg q) \land (\neg v_1 \lor \neg p \lor q)$ *(3 clauses)*
* $v_2 \leftrightarrow (r \lor s)$ $\implies (v_2 \lor \neg r) \land (v_2 \lor \neg s) \land (\neg v_2 \lor r \lor s)$ *(3 clauses)*
* $v_3 \leftrightarrow (v_1 \land v_2)$ $\implies (\neg v_3 \lor v_1) \land (\neg v_3 \lor v_2) \land (v_3 \lor \neg v_1 \lor \neg v_2)$ *(3 clauses)*
* $v_4 \leftrightarrow \neg v_3$ $\implies (\neg v_4 \lor \neg v_3) \land (v_4 \lor v_3)$ *(2 clauses)*
* $v_5 \leftrightarrow (p \land t)$ $\implies (\neg v_5 \lor p) \land (\neg v_5 \lor t) \land (v_5 \lor \neg p \lor \neg t)$ *(3 clauses)*
* $v_6 \leftrightarrow (v_4 \lor v_5)$ $\implies (v_6 \lor \neg v_4) \land (v_6 \lor \neg v_5) \land (\neg v_6 \lor v_4 \lor v_5)$ *(3 clauses)*
* **Root assertion:** $(v_6)$ *(1 unit clause requiring the whole formula to be true).*

```mermaid
flowchart TD
    V6["v6 ↔ (v4 ∨ v5) — Root"] --> V4["v4 ↔ ¬v3"]
    V6 --> V5["v5 ↔ (p ∧ t)"]
    V4 --> V3["v3 ↔ (v1 ∧ v2)"]
    V3 --> V1["v1 ↔ (p → q)"]
    V3 --> V2["v2 ↔ (r ∨ s)"]
    V6 -.->|"Unit clause"| Root["(v6) = True"]
```

Total: only **18** small clauses! And if the formula had 20 `AND` blocks joined by `OR`, Tseitin would generate around **61 clauses** instead of $2^{20} = 1{,}048{,}576$. *(Note: the **Plaisted–Greenbaum** optimization observes that if a subformula only appears positively, $t \rightarrow (a \circ b)$ suffices instead of $\leftrightarrow$, cutting nearly half the clauses.)*

---

## 4. DIMACS CNF Format and Tseitin Encoder in Python

SAT solvers use the plain-text **DIMACS CNF** format: variables are positive integers (`1, 2, 3...`), negations are negative integers (`-1, -2`), each clause ends with `0`, and the header line is `p cnf <num_vars> <num_clauses>`.

Below is a complete, runnable Tseitin encoder in Python (supporting `Var`, `Not`, `And`, `Or`, `Implies`, `Xor`) with direct DIMACS output:

```python
from dataclasses import dataclass
from typing import Union

@dataclass(frozen=True)
class Var: name: str
@dataclass(frozen=True)
class Not: child: "Expr"
@dataclass(frozen=True)
class And: left: "Expr"; right: "Expr"
@dataclass(frozen=True)
class Or: left: "Expr"; right: "Expr"
@dataclass(frozen=True)
class Implies: left: "Expr"; right: "Expr"
@dataclass(frozen=True)
class Xor: left: "Expr"; right: "Expr"

Expr = Union[Var, Not, And, Or, Implies, Xor]

class TseitinEncoder:
    def __init__(self) -> None:
        self.var_ids: dict[str, int] = {}
        self.memo: dict[Expr, int] = {}
        self.next_id: int = 1
        self.clauses: list[list[int]] = []

    def _fresh(self) -> int:
        vid = self.next_id
        self.next_id += 1
        return vid

    def _encode_node(self, expr: Expr) -> int:
        if isinstance(expr, Var):
            if expr.name not in self.var_ids:
                self.var_ids[expr.name] = self._fresh()
            return self.var_ids[expr.name]
        if expr in self.memo:  # Reuse repeated subformulas (DAG sharing)
            return self.memo[expr]
        t = self._fresh()
        if isinstance(expr, Not):
            a = self._encode_node(expr.child)
            self.clauses.extend([[-t, -a], [t, a]])
        elif isinstance(expr, And):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[-t, a], [-t, b], [t, -a, -b]])
        elif isinstance(expr, Or):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[t, -a], [t, -b], [-t, a, b]])
        elif isinstance(expr, Implies):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[t, a], [t, -b], [-t, -a, b]])
        elif isinstance(expr, Xor):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[-t, -a, -b], [-t, a, b], [t, -a, b], [t, a, -b]])
        self.memo[expr] = t
        return t

    def to_dimacs(self, expr: Expr, assert_true: bool = True) -> str:
        root = self._encode_node(expr)
        self.clauses.append([root if assert_true else -root])
        lines = [f"c Original variables: {self.var_ids}",
                 f"p cnf {self.next_id - 1} {len(self.clauses)}"]
        lines.extend(" ".join(map(str, cl)) + " 0" for cl in self.clauses)
        return "\n".join(lines)

if __name__ == "__main__":
    # Test DNF with 20 pairs: (x0 ∧ y0) ∨ ... ∨ (x19 ∧ y19)
    dnf_20: Expr = And(Var("x0"), Var("y0"))
    for i in range(1, 20):
        dnf_20 = Or(dnf_20, And(Var(f"x{i}"), Var(f"y{i}")))
    enc = TseitinEncoder()
    dimacs = enc.to_dimacs(dnf_20)
    print(f"Tseitin generated {len(enc.clauses)} clauses (vs 2^20 = 1,048,576 in naive CNF)!")
    print("\n".join(dimacs.splitlines()[:8]))
```

---

## Lab Guide

1. Convert $(p \rightarrow q) \land (q \rightarrow r) \rightarrow (p \rightarrow r)$ to negated CNF by hand and verify via truth table or substitution that no valuation makes it true (proving transitivity of implication is a tautology).
2. Save the Python encoder above to `tseitin.py`, run it, and compare the number of clauses generated for $\varphi_{20}$ (118 clauses!) against the exponential bound of distributed CNF ($1{,}048{,}576$ clauses).
3. Add an `Iff` ($a \leftrightarrow b$) case to `TseitinEncoder` using equivalence with `Not(Xor(a, b))` or expanding its 4 clauses directly, and encode the access-control bug from the introduction while inspecting the DIMACS output.

---

## References

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[4]** John Harrison — *Formal verification* (University of Cambridge).
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis* (*bit-blasting* and Boolean encodings).
