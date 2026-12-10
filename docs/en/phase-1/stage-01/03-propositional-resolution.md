# 03 — Propositional Resolution Calculus

[Stage Index](./README.md) | [Previous: 02 — Propositional Modeling of Circuits & Control](./02-circuits-and-control-modeling.md) | [Next: 04 — Decidability Boundary & Verification Spectrum](./04-decidability-and-verification-spectrum.md)

---

In Module 01 we saw that checking whether a 100-variable formula is UNSAT by building its entire truth table would require testing $2^{100}$ rows—more than the number of atoms on Earth. Yet if a clause set contains `p`, `¬p ∨ q`, and `¬q`, a human glances at it and spots the contradiction in 2 seconds without testing the other 98 variables!

How do we teach a machine to spot contradictions by manipulating only **syntax** (symbols inside clauses), without enumerating truth-table rows? The classic answer is the **Resolution Rule** (Robinson, 1965; building on Davis–Putnam, 1960), the inferential engine underlying both modern SAT solvers (CDCL) and first-order automated theorem provers [18].

---

## Concepts & Terminology

* **Clause ($C$):** a disjunction (logical OR) of literals, treated in practice as a duplicate-free set: for example, $\{p, \neg q, r\}$ represents $(p \lor \neg q \lor r)$.
* **Unit Clause:** a clause containing exactly **one** literal, such as $(p)$ or $(\neg q)$. If it belongs to the problem, we are forced to make that literal true!
* **Empty Clause ($\square$ or $\bot$):** a clause with zero literals (`0` literals). Because a disjunction is true if *at least one* of its literals is true, a disjunction of zero literals is **always false** ($\bot$). Deriving $\square$ means we have proved an absolute contradiction.
* **Complementary Literals:** a positive atom $p$ and its negation $\neg p$. They can never be true at the same time.
* **Resolvent:** the new clause produced when we combine two parent clauses by eliminating one pair of complementary literals.
* **Syntactic Deduction ($S \vdash C$):** read "from clause set $S$, it is possible to derive clause $C$ by applying mechanical inference steps". Contrast this with $S \models C$ ("whenever $S$ is semantically true in the truth table, $C$ is also true").
* **Soundness:** the guarantee that the rule never fabricates falsehoods: if $S \vdash C$, then $S \models C$.
* **Refutation Completeness:** the guarantee that the method never misses a contradiction: if $S$ is unsatisfiable ($S \models \bot$), then there exists a finite sequence of steps reaching the empty clause ($S \vdash \square$).
* **Clausal Tautology:** a clause containing both $p$ and $\neg p$ (such as $p \lor \neg p \lor q$). Since it is always true under every valuation, it constrains nothing and can be discarded.
* **Subsumption:** if we already have the smaller clause $(p)$ and also have $(p \lor q)$, then $(p \lor q)$ is redundant (if $p$ is already forced true, "$p$ or $q$" is automatically true) and can be deleted.
* **Pure Literal Elimination:** if an atom $x$ appears only positively throughout the entire clause set (never as $\neg x$), we can safely assign $x = \top$ and delete all clauses containing $x$.

---

## 1. The Resolution Rule and Its Semantic Justification

Given two clauses that contain a complementary pair $p$ and $\neg p$, we write the inference rule as a fraction (premises above the bar, conclusion below):

$$\frac{C_1 \lor p \qquad C_2 \lor \neg p}{C_1 \lor C_2} \quad (\text{Resolution on } p)$$

**How to read this in plain English:** "If we know that ($C_1$ or $p$) is true, and we also know that ($C_2$ or not-$p$) is true, then ($C_1$ or $C_2$) must necessarily be true."

**Small concrete example:**
If we have $(\neg \text{rain} \lor \text{wet})$ and $(\text{rain} \lor \text{cold})$, we resolve on `rain` (negated in the 1st clause and positive in the 2nd) and conclude $(\text{wet} \lor \text{cold})$.

### Why Is the Rule Sound (Never Lies)?
Take any valuation $\nu$ that satisfies both premises:
* **Case 1:** if $\nu(p) = \top$, then $\nu(\neg p) = \bot$. For the second premise $(C_2 \lor \neg p)$ to be true, $C_2$ **must** be true!
* **Case 2:** if $\nu(p) = \bot$, then for the first premise $(C_1 \lor p)$ to be true, $C_1$ **must** be true!
In either of the two possible cases for $p$, at least $C_1$ or $C_2$ is true—so $(C_1 \lor C_2)$ is always true.

### Fatal Error: Why You Must NEVER Resolve 2 Literals at Once!
Consider the two clauses $A = (p \lor q)$ and $B = (\neg p \lor \neg q)$. A very common beginner mistake is to see $p / \neg p$ and $q / \neg q$ and try to cancel **both pairs together** to conclude the empty clause $\square$!

That is **invalid**: the set $\{(p \lor q), (\neg p \lor \neg q)\}$ is clearly **SAT** (just set $p = \top$ and $q = \bot$, making both true!). The rule permits eliminating **exactly one** complementary pair per step:
* If we resolve on $p$, we get $(q \lor \neg q)$—a useless tautology!
* If we resolve on $q$, we get $(p \lor \neg p)$—another useless tautology!
We never derive $\square$, exactly as it should be.

---

## 2. Multiple Step-by-Step Derivations

### Example A: Linear Refutation (Security Policy / Implications)
We want to prove that from hypotheses $\{p \rightarrow q,\; q \rightarrow r,\; p\}$, $r$ necessarily follows. We negate the conclusion ($\neg r$) and convert everything to CNF:
* $C_1: (\neg p \lor q)$
* $C_2: (\neg q \lor r)$
* $C_3: (p)$
* $C_4: (\neg r)$ *(negation of what we want to prove)*

Resolution steps:
1. Resolve $C_1: (\neg p \lor q)$ with $C_3: (p)$ on $p \implies R_1: (q)$.
2. Resolve $R_1: (q)$ with $C_2: (\neg q \lor r)$ on $q \implies R_2: (r)$.
3. Resolve $R_2: (r)$ with $C_4: (\neg r)$ on $r \implies \square$ *(Empty Clause!)*.

```mermaid
flowchart TD
    C1["C1: ¬p ∨ q"] --> R1["R1: q (on p)"]
    C3["C3: p"] --> R1
    R1 --> R2["R2: r (on q)"]
    C2["C2: ¬q ∨ r"] --> R2
    R2 --> Bot["⊥ Empty Clause (on r)"]
    C4["C4: ¬r"] --> Bot
```

Reaching $\square$ proves that $\{C_1, C_2, C_3, C_4\}$ is UNSAT, therefore $\{p \rightarrow q, q \rightarrow r, p\} \models r$ [18].

### Example B: Where Unit Resolution Fails (and General Resolution Wins)
**Unit Resolution** requires that at least one of the two parent clauses be a unit clause (size 1). It is very fast (the basis of *Boolean Constraint Propagation* / BCP in SAT engines), but it is **not complete**. Inspect this classic formula with zero unit clauses:

$$S = \big\{\; C_1: (p \lor q),\quad C_2: (p \lor \neg q),\quad C_3: (\neg p \lor q),\quad C_4: (\neg p \lor \neg q) \;\big\}$$

| Step | Parent Clauses | Resolved Atom | Generated Resolvent | Note |
| :---: | :--- | :---: | :--- | :--- |
| **1** | $C_1: (p \lor q)$ and $C_2: (p \lor \neg q)$ | $q$ | $R_1: (p)$ | Unit resolution **could not** take this step! |
| **2** | $C_3: (\neg p \lor q)$ and $C_4: (\neg p \lor \neg q)$ | $q$ | $R_2: (\neg p)$ | Eliminates duplicates ($\neg p \lor \neg p = \neg p$) |
| **3** | $R_1: (p)$ and $R_2: (\neg p)$ | $p$ | **$\square$ (Empty)** | Full contradiction: $S$ is UNSAT! |

### Example C: How CDCL Learns Clauses Using Resolution
To connect theory to how modern SAT solvers work (Stage 03), suppose a CDCL engine is analyzing the clauses:
* $C_1: (\neg a \lor \neg b \lor c)$
* $C_2: (\neg c \lor d)$
* $C_3: (\neg c \lor \neg d)$

When guessing $a = \top$ and $b = \top$, the engine cascades $c = \top$ (via $C_1$), then $d = \top$ (via $C_2$), and hits a conflict with $C_3$ ($\neg d$)! What does CDCL do so it never repeats that mistake? It applies **backward resolution** on the conflict:
1. Resolve $C_2: (\neg c \lor d)$ with $C_3: (\neg c \lor \neg d)$ on $d \implies R_1: (\neg c)$.
2. Resolve $C_1: (\neg a \lor \neg b \lor c)$ with $R_1: (\neg c)$ on $c \implies R_2: (\neg a \lor \neg b)$.
This new clause $(\neg a \lor \neg b)$ is the **learned clause**: it records for the rest of the search that "$a$ and $b$ can never both be true at the same time" [18]!

### Example D: Verifying a Firewall Policy by Refutation
Imagine a 4-clause router rule:
1. $F_1: (\neg \text{external} \lor \neg \text{port\_22} \lor \text{blocked})$ *(external traffic on port 22 must be blocked)*
2. $F_2: (\neg \text{blocked} \lor \neg \text{accepted})$ *(a blocked packet is never accepted)*
3. $F_3: (\text{external})$ *(the packet came from outside)*
4. $F_4: (\text{port\_22})$ *(the packet requests port 22)*
We want to prove `¬accepted` is mandatory, so we add its negation $F_5: (\text{accepted})$ and resolve:
* Step 1: $F_1$ with $F_3$ (on `external`) $\implies R_1: (\neg \text{port\_22} \lor \text{blocked})$.
* Step 2: $R_1$ with $F_4$ (on `port_22`) $\implies R_2: (\text{blocked})$.
* Step 3: $R_2$ with $F_2$ (on `blocked`) $\implies R_3: (\neg \text{accepted})$.
* Step 4: $R_3$ with $F_5$ (on `accepted`) $\implies \square$! Policy **proved**!

### Proof Certificates (DRAT / LRAT) — How Can We Trust a SAT Solver?
If a complex SAT solver (tens of thousands of lines of C++) returns `UNSAT` for a safety-critical avionics circuit, how do we know there wasn't a bug in the solver itself? Modern solvers emit a **proof certificate** (**DRAT** or **LRAT** format), which is simply a step-by-step log of the resolution chain and redundant-clause deletions! A small, simple independent program (proof checker) verifies every step down to $\square$ in polynomial time [18].

---

## 3. Search Optimizations: Tautologies and Subsumption

If we blindly apply resolution to all pairs of clauses, the clause count explodes uncontrollably. Two pruning rules keep the set clean **without losing completeness**:
1. **Tautology Deletion:** if a resolvent contains both $x$ and $\neg x$ (like $p \lor \neg p \lor q$), it is always true and never helps derive $\square$—discard it immediately.
2. **Subsumption:** if we have $C = (p)$ and $D = (p \lor q)$, we say $C \subseteq D$ ("$C$ subsumes $D$"). Any valuation satisfying $C$ automatically satisfies $D$, so we can delete $D$ from memory! In proof terms, $C$ is stronger and produces smaller resolvents faster.
   * *Concrete example:* suppose your clause base has $\{(p),\; (p \lor q \lor r),\; (\neg p \lor s)\}$. Without subsumption, the solver would waste time resolving $(p \lor q \lor r)$ with $(\neg p \lor s)$ to generate $(q \lor r \lor s)$—which is useless! With subsumption, $(p)$ immediately deletes $(p \lor q \lor r)$, leaving only $(p)$ and $(\neg p \lor s)$, which derive $(s)$ in 1 step.
3. **Pure Literal Elimination:** if variable $z$ appears only positively (never as $\neg z$) across the entire clause set, every clause containing $z$ can be satisfied simply by fixing $z = \top$, removing those clauses without affecting the satisfiability of the rest.

---

## 4. Pigeonhole Principle ($PHP_2^3$) Step by Step + Python

Although resolution is **refutationally complete** in propositional logic, **Haken (1985)** proved that there exist simple formulas whose shortest resolution proof has exponential size: the **Pigeonhole Principle** ($PHP_n^{n+1}$), which states *"it is impossible to place $n+1$ pigeons into $n$ holes without two pigeons sharing a hole"*.

For **$PHP_2^3$** (3 pigeons $0, 1, 2$ in 2 holes $0, 1$), we introduce variables $p_{i,j}$ meaning *"pigeon $i$ is in hole $j$"* (6 variables total):
1. **Every pigeon $i$ has a hole** (3 clauses):
   $A_0: (p_{0,0} \lor p_{0,1}),\quad A_1: (p_{1,0} \lor p_{1,1}),\quad A_2: (p_{2,0} \lor p_{2,1})$
2. **No hole $j$ holds two pigeons** (6 clauses):
   $B_{01,0}: (\neg p_{0,0} \lor \neg p_{1,0}),\quad B_{02,0}: (\neg p_{0,0} \lor \neg p_{2,0}),\quad B_{12,0}: (\neg p_{1,0} \lor \neg p_{2,0})$
   $B_{01,1}: (\neg p_{0,1} \lor \neg p_{1,1}),\quad B_{02,1}: (\neg p_{0,1} \lor \neg p_{2,1}),\quad B_{12,1}: (\neg p_{1,1} \lor \neg p_{2,1})$

Trace the first concrete steps reducing the 3 pigeons to contradiction:
* Step 1: $A_0$ with $B_{01,0}$ (on $p_{0,0}$) $\implies R_1: (p_{0,1} \lor \neg p_{1,0})$ *"either pigeon 0 is in hole 1, or pigeon 1 is not in hole 0"*.
* Step 2: $A_1$ with $B_{01,1}$ (on $p_{1,1}$) $\implies R_2: (p_{1,0} \lor \neg p_{0,1})$.
* Step 3: $R_1$ with $B_{02,1}$ (on $p_{0,1}$) $\implies R_3: (\neg p_{1,0} \lor \neg p_{2,1})$.
* Step 4: $A_2$ with $B_{12,0}$ (on $p_{2,0}$) $\implies R_4: (p_{2,1} \lor \neg p_{1,0})$.
* Step 5: $R_3$ with $R_4$ (on $p_{2,1}$) $\implies R_5: (\neg p_{1,0})$ *(forces pigeon 1 out of hole 0!)*. Combining $(\neg p_{1,0})$ with $A_1$ yields $(p_{1,1})$—and from there, pigeons 0 and 2 collide in hole 1 until $\square$ is derived!

### Why Does the Same Rule Become Fast in SMT? (Resolution vs. Arithmetic)
Compare the cost of proving that $N+1$ pigeons do not fit into $N$ holes as $N$ grows:

| Instance | Boolean Variables | CNF Clauses | Steps in Pure Resolution | Steps in SMT (Linear Counting) |
| :--- | :---: | :---: | :---: | :---: |
| **$PHP_2^3$** | 6 | 9 | Hundreds (~400 checked) | 1 ($1+1+1 \le 2 \Rightarrow \bot$) |
| **$PHP_3^4$** | 12 | 22 | Thousands | 1 ($1+1+1+1 \le 3 \Rightarrow \bot$) |
| **$PHP_{15}^{16}$** | 240 | 1,816 | **Exponential** (stalls for hours!) | **Milliseconds** |

This table reveals the exact boundary of pure propositional logic: when a problem involves **counting or integer arithmetic**, propositional resolution has to rediscover arithmetic the hard way via bit combinations—motivating the leap to SMT theories in Phase 2 [4, 18].

Below is a complete propositional resolution solver in Python (with tautology removal and subsumption) that automatically refutes $PHP_2^3$:

```python
from itertools import combinations

Clause = frozenset[int]  # DIMACS-style integer literals: p > 0, ¬p < 0

def is_tautology(c: Clause) -> bool:
    return any(-lit in c for lit in c)

def resolve_pair(c1: Clause, c2: Clause) -> list[Clause]:
    resolvents: list[Clause] = []
    for lit in c1:
        if -lit in c2:
            # Remove only ONE complementary pair at a time
            res = (c1 - {lit}) | (c2 - {-lit})
            if not is_tautology(res):
                resolvents.append(frozenset(res))
    return resolvents

def add_with_subsumption(clauses: set[Clause], new_c: Clause) -> bool:
    if any(existing <= new_c for existing in clauses):
        return False  # A stronger clause (subset) already exists
    clauses -= {existing for existing in clauses if new_c < existing}
    clauses.add(new_c)
    return True

def resolution_refute(initial: list[Clause]) -> tuple[bool, int]:
    clauses: set[Clause] = set()
    for c in initial:
        if not is_tautology(c):
            add_with_subsumption(clauses, c)
    steps = 0
    while True:
        new_resolvents: set[Clause] = set()
        current = sorted(clauses, key=len)  # Prioritize short clauses
        for c1, c2 in combinations(current, 2):
            for res in resolve_pair(c1, c2):
                steps += 1
                if len(res) == 0:  # Derived empty clause!
                    return True, steps
                new_resolvents.add(res)
        added = sum(add_with_subsumption(clauses, r) for r in new_resolvents)
        if added == 0:
            return False, steps  # Saturation without contradiction -> SAT

def build_php(pigeons: int, holes: int) -> list[Clause]:
    var = lambda p, h: p * holes + h + 1
    cls = [frozenset(var(p, h) for h in range(holes)) for p in range(pigeons)]
    for h in range(holes):
        for p1, p2 in combinations(range(pigeons), 2):
            cls.append(frozenset({-var(p1, h), -var(p2, h)}))
    return cls

if __name__ == "__main__":
    unsat_ex, s1 = resolution_refute([
        frozenset({1, 2}), frozenset({1, -2}),
        frozenset({-1, 2}), frozenset({-1, -2}),
    ])
    print(f"Example B (no unit clauses): UNSAT={unsat_ex}, resolvents checked={s1}")
    unsat_php, s2 = resolution_refute(build_php(pigeons=3, holes=2))
    print(f"PHP_2^3 (3 pigeons in 2 holes): UNSAT={unsat_php}, resolvents checked={s2}")
```

If you try running `build_php(5, 4)` on this pure breadth-first saturation algorithm, you will quickly watch the clause count explode—motivating both conflict-driven clause learning (CDCL) and arithmetic theories in SMT (where $5 > 4$ is solved in $O(1)$) [4, 18].

---

## Lab Guide

1. Draw on paper the full refutation DAG for Example B: $\{(p \lor q), (p \lor \neg q), (\neg p \lor q), (\neg p \lor \neg q)\}$.
2. Verify manually which step fails when attempting to apply **unit resolution only** on Example B, and contrast it with general resolution.
3. Run the Python code above for $PHP_2^3$ and $PHP_3^4$, recording how many resolvents were generated before reaching $\square$.
4. Temporarily disable `add_with_subsumption` (replacing it with `clauses.add`) and observe how many more clauses are checked before finding $\square$ in $PHP_2^3$.
5. Extend `resolution_refute` to also return the **proof trace** (a dictionary `parent[res] = (c1, c2)`) and reconstruct only the steps needed to reach the empty clause $\square$.

---

## References

* **[4]** John Harrison — *Formal verification* (University of Cambridge).
* **[18]** *Automated Reasoning* — Stanford Encyclopedia of Philosophy (resolution and automated deduction).
