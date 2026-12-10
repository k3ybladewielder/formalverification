# 01 — CDCL Algorithm & Modern SAT Solvers

[Stage Index](./README.md) | [Next: 02 — DPLL(T) Architecture & Core SMT Theories](./02-dpll-t-and-smt-theories.md)

---

Imagine an everyday engineering problem: you manage **60 Boolean *feature flags*** on a production server, governed by hundreds of dependency and conflict rules ("if `flag_cache` is enabled and `flag_strict_auth` is disabled, `flag_audit` must be enabled", etc.). If you try brute-forcing all combinations, there are $2^{60} \approx 1.15 \times 10^{18}$ configurations—which would take centuries even on a supercomputer. A naive recursive trial-and-error algorithm (classical *backtracking*) also stalls frequently because, if a real conflict depends on two flags chosen near the top of the search tree, it wastes exponential time trying millions of combinations of 40 unrelated flags in the middle (*thrashing*).

Yet a modern SAT solver like **CaDiCaL** or **Kissat** solves verification instances with **millions** of clauses and hundreds of thousands of variables in seconds [1, 5, 25]. That revolution came from transitioning from classical **DPLL** to **CDCL (*Conflict-Driven Clause Learning*)**, combined with data structures designed to avoid touching memory unnecessarily (*Two-Watched Literals*) and independent proof certificates (`DRAT`/`LRAT`) [5, 25].

---

## Core Concepts & Terminology

Before tracing the algorithm step by step, every term and symbol used in this module is defined from scratch below:

### 1. Basic Vocabulary of Boolean Search
* **Boolean Atom ($x_i$) and Literal ($l$):** An atom is a variable that can only evaluate to true ($\top$ / `1`) or false ($\bot$ / `0`). A **literal** is a positive atom ($x_i$) or its negation ($\neg x_i$, also written $\overline{x_i}$).
* **Clause ($C$) and CNF:** A **clause** is a logical "OR" ($\lor$) of literals, for example $(x_1 \lor \neg x_2 \lor x_3)$. A formula is in **CNF** (*Conjunctive Normal Form*) when it is a logical "AND" ($\land$) of clauses—every clause must hold simultaneously.
* **Partial Assignment ($M$):** An ordered list (a chronological trail/stack) of literals assumed true so far. For instance, $M = [x_1^d@1, \neg x_2@1]$ means $x_1$ was chosen as true at level 1 and $x_2$ was deduced false at the same level.
* **Decision Level (`dl`):** An integer counter of how many heuristic choices ("controlled guesses") are currently active on trail $M$.
  * **Level `0`** contains only literals forced to be true from the very start (original unit clauses), with no guesses.
  * Each new decision increments `dl` by 1 (`dl + 1`). We write $l^d@k$ for a literal **decided** at level $k$, and $l@k$ for a literal **propagated** (forced by deduction) at level $k$.
* **Unit Clause & BCP (*Boolean Constraint Propagation*):** Given a partial assignment $M$, a clause $(l_1 \lor l_2 \lor \dots \lor l_m)$ is **unit** when $m - 1$ of its literals are already false under $M$, and the single remaining literal $l_i$ is still unassigned. For the whole formula not to fail, $l_i$ **must** be true—so the solver assigns $l_i = \top$ automatically. Repeating this deduction in a cascade until no unit clauses remain is called **BCP** [5, 18].
* **Two-Watched Literals (2WL):** A data structure invented in the Chaff solver and popularized by MiniSat [5, 25]. Instead of counting how many false literals exist in every clause, the solver picks **only two literals** per clause to "watch". As long as neither watched literal becomes false, it is mathematically impossible for the clause to have $m-1$ false literals—so the solver **does not even look** at that clause during assignments or undoing (*backjumping*) [25].

### 2. Conflict Analysis & Learning
* **Conflict ($\kappa$) & Conflicting Clause:** Occurs when *all* literals of some clause in the formula become false under the current assignment $M$.
* **Implication Graph:** A directed acyclic graph (DAG) recording the "family tree" of each deduction:
  * Each vertex is an assigned literal $l@dl$.
  * Decisions ($l^d@dl$) have no incoming edges.
  * For each propagated literal $l@dl$ forced by an antecedent / reason clause $C = (\overline{a_1} \lor \dots \lor \overline{a_r} \lor l)$, there are edges entering $l@dl$ from vertices $a_1, \dots, a_r$ (whose assignments made the other literals of $C$ false).
  * The final node $\kappa$ receives incoming edges from the negations of all literals in the conflicting clause.
* **UIP & 1-UIP (*First Unique Implication Point*):** In the implication graph, look at the vertices at the current decision level (`dl`). A **UIP** is any vertex that acts as a "mandatory bottleneck": **every** path starting at the latest decision $l^d@dl$ and reaching conflict $\kappa$ passes through it. The decision $l^d@dl$ itself is always a (trivial) UIP; the **1-UIP** is the UIP closest to conflict $\kappa$ (the first one encountered when walking backward from $\kappa$) [5, 25].
* **Learned Clause & Asserting Clause:** A new clause derived by applying resolution steps starting from the conflicting clause until **exactly one** literal from the current decision level remains (the complement of the 1-UIP). Because it contains only one literal from the current level and all others are false at strictly lower levels, it is called an *asserting clause*: immediately after backtracking, it becomes unit!
* **Non-Chronological *Backjumping* & Assertion Level:** Unlike DPLL (which only steps back from `dl` to `dl - 1`), CDCL jumps directly to the **second-highest decision level** present in the learned clause (the *assertion level*; or level `0` if the learned clause is unit). Everything decided between the *assertion level* and `dl` is discarded in one shot [5, 25].

### 3. Heuristics, Restarts & Certificates
* **VSIDS (*Variable State Independent Decaying Sum*) & LRB:** Heuristics that score each variable according to how frequently it appears in recent conflicts (periodically applying exponential decay to older scores). Thus, the engine prioritizes variables involved in the current "bottleneck" of the problem [5].
* **LBD (*Literal Block Distance*) & Restarts:** **LBD** measures how many distinct decision levels appear in a learned clause (the smaller the LBD, the more "compact" and valuable the clause; LBD = 2 is a *glue clause*). **Restarting** clears trail $M$ back to level `0` **while keeping all learned clauses**, preventing bad early choices from trapping the search (using Luby sequences or Glucose-style adaptive triggers).
* **Clause Deletion:** Keeping millions of learned clauses slows down BCP. Periodically, the solver deletes rarely used clauses with high LBD.
* **DRAT / LRAT Certificates:** Audit files emitted when the result is `UNSAT`. They record step by step which clauses were derived (and deleted) so a tiny, independent checker (`drat-trim` or `cake_lpr`) can verify the solver had no bugs [5].
* **MiniSat, Kissat & CaDiCaL:** **MiniSat** is the classic educational solver (~1,500 lines of C++) that popularized CDCL; **Kissat** is a heavily optimized C solver built for competitions; **CaDiCaL** is a modern, clean, incremental engine used, among other places, inside Lean 4's `bv_decide` tactic [5].

---

## 1. From Classical DPLL to the CDCL Transition System

In **classical DPLL (1962)**, the algorithm maintains a chronological binary tree: it picks a variable $p$, propagates unit clauses, and on conflict undoes only the very last choice made. If the true cause of failure was $x_1 = \top$ at level 1, while $x_2, x_3, \dots, x_{40}$ were decided afterward, DPLL tests all $2^{39}$ combinations of those 39 irrelevant variables before returning to level 1!

**CDCL** replaces that rigid tree with a state transition system $(M, F)$, where $M$ is the trail of assigned literals and $F$ is the clause database (original $\cup$ learned):

$$\text{Decide}: \quad (M, F) \;\Longrightarrow\; (M \, l^d, F) \quad \text{if } l \notin M \text{ and } \overline{l} \notin M$$

* **How to read in plain English:** If neither literal $l$ nor its negation $\overline{l}$ appears in the current assignment $M$, the solver chooses $l$ as true, appends $l^d$ to the end of $M$, and increments the decision level (`dl`).
* **Concrete example:** With $F = \{(x_1 \lor x_2), (\neg x_1 \lor x_3)\}$ and $M = []$, we decide $x_1 = \top$, yielding $M = [x_1^d@1]$.

$$\text{Propagate}: \quad (M, F) \;\Longrightarrow\; (M \, l_C, F) \quad \text{if } (C \lor l) \in F \text{ and } \overline{C} \subseteq M \text{ and } l, \overline{l} \notin M$$

* **How to read in plain English:** If there is a clause $(C \lor l)$ in $F$ such that the negations of all literals in $C$ are already in $M$ (meaning all of $C$ is false) and $l$ is still unassigned, then $l$ is forced to be true and recorded in $M$ with a link to reason clause $C$.
* **Concrete example:** With $M = [x_1^d@1]$ and clause $(\neg x_1 \lor x_3)$, the negation of $\neg x_1$ is $x_1 \in M$, so $x_3$ is propagated at level 1: $M = [x_1^d@1, x_3@1]$.

$$\text{Learn \& Backjump}: \quad (M_{\le k} \, M_{> k}, F) \;\Longrightarrow\; (M_{\le k} \, l'_{D \lor l'}, F \cup \{D \lor l'\})$$

* **How to read in plain English:** Upon detecting a conflict, we derive learned clause $(D \lor l')$ via the **1-UIP** cut, where $l'$ is the only literal at the current level and all literals in $D$ became false at level $\le k$ (*assertion level* $k$). We add $(D \lor l')$ to $F$, erase everything above level $k$ from the trail ($M_{>k}$), and immediately propagate $l'$ at level $k$!
* **Concrete example:** If we are at level 5 and learn $(\neg x_1 \lor \neg x_4)$ where $x_1$ was assigned at level 1 and $x_4$ at level 5, the second-highest level is $k = 1$. We jump straight from level 5 to level 1 (discarding levels 2, 3, 4, and 5!) and propagate $\neg x_4@1$.

---

## 2. Why *Two-Watched Literals* (2WL) Avoids Visiting Clauses

Consider a 5-literal clause: $C = (x_1 \lor \neg x_2 \lor x_3 \lor x_4 \lor \neg x_5)$. Suppose we have 1 million such clauses and the solver decides $x_3 = \bot$ and later backjumps, undoing $x_3$. If we used a `num_false` counter per clause, we would have to visit every clause containing $x_3$ both when assigning and when undoing!

With **Two-Watched Literals**:
1. We pick only 2 watched literals, say $w_1 = x_1$ and $w_2 = \neg x_2$. We register $C$ only on the lists `watch[¬x1]` and `watch[x2]` (triggered when $w_1$ or $w_2$ becomes false).
2. **Core invariant:** As long as neither $w_1$ nor $w_2$ is false, there are at least 2 literals in $C$ that *are not false*—so $C$ cannot possibly be unit or conflicting!
3. If $x_3$ becomes false, **nobody visits $C$**!
4. If $w_1 = x_1$ becomes false ($x_1 = \bot$):
   * We check the other watched literal $w_2 = \neg x_2$. If $\neg x_2$ is already true, $C$ is already satisfied—we do nothing.
   * Otherwise, we scan $C$ for another literal that is not false (for example, $x_4$). If found, we **move the pointer** from $w_1$ to $x_4$ and stop.
   * If **no** other literal is non-false, then all literals except $w_2$ are false! If $w_2$ is unassigned, we **propagate $w_2$**; if $w_2$ is also false, we have a **conflict**!
5. **Backjumping bonus:** When jumping back to an earlier level and popping values from trail $M$, **we do not touch the 2WL pointers**! Undoing assignments only turns false literals back into unassigned ones, automatically preserving the invariant that the 2 watched literals are not false.

---

## 3. Complete Manual CDCL Trace: Implication Graph & 1-UIP Derivation

Let us walk **step by step** through a complete example with multiple decision levels to see the implication graph, the 1-UIP cut, and non-chronological *backjumping* working together.

Consider the clause set $F$:
* $C_1 = (\neg x_1 \lor x_2)$
* $C_2 = (\neg x_1 \lor x_3)$
* $C_3 = (\neg x_4 \lor \neg x_2 \lor x_5)$
* $C_4 = (\neg x_4 \lor x_6)$
* $C_5 = (\neg x_5 \lor \neg x_6 \lor x_7)$
* $C_6 = (\neg x_5 \lor \neg x_7)$

### Step-by-step execution:
1. **Level 1 — Decision:** We pick $x_1 = \top$, i.e., $x_1^d@1$.
   * **BCP:** $C_1 = (\neg x_1 \lor x_2)$ becomes unit $\implies$ propagates $x_2@1$ (reason $C_1$).
   * **BCP:** $C_2 = (\neg x_1 \lor x_3)$ becomes unit $\implies$ propagates $x_3@1$ (reason $C_2$).
   * No unit clauses remain. Trail: $M = [x_1^d@1, x_2@1, x_3@1]$.
2. **Level 2 — Decision:** We pick $x_8 = \top$, i.e., $x_8^d@2$ (a variable irrelevant to the upcoming conflict!). No propagation occurs.
3. **Level 3 — Decision:** We pick $x_4 = \top$, i.e., $x_4^d@3$.
   * **BCP on $C_3$:** Since $x_4@3$ and $x_2@1$ are true, $C_3 = (\neg x_4 \lor \neg x_2 \lor x_5)$ propagates $x_5@3$ (reason $C_3$).
   * **BCP on $C_4$:** $C_4 = (\neg x_4 \lor x_6)$ propagates $x_6@3$ (reason $C_4$).
   * **BCP on $C_5$:** $C_5 = (\neg x_5 \lor \neg x_6 \lor x_7)$ propagates $x_7@3$ (reason $C_5$).
   * **Conflict on $C_6$:** In $C_6 = (\neg x_5 \lor \neg x_7)$, both $x_5@3$ and $x_7@3$ are true—both literals in $C_6$ became false! Conflict $\kappa$ at level `dl = 3`.

### Implication Graph at Conflict

```mermaid
flowchart LR
    X1["x1^d @1"] -->|"C1"| X2["x2 @1"]
    X1 -->|"C2"| X3["x3 @1"]
    X8["x8^d @2"]
    X4["x4^d @3"] -->|"C3"| X5["x5 @3 (1-UIP!)"]
    X2 -->|"C3"| X5
    X4 -->|"C4"| X6["x6 @3"]
    X5 -->|"C5"| X7["x7 @3"]
    X6 -->|"C5"| X7
    X5 -->|"C6"| K(("Conflict κ"))
    X7 -->|"C6"| K
```

Look at the nodes at the current level (`dl = 3`): $x_4^d@3$, $x_5@3$, $x_6@3$, $x_7@3$.
* **Which node is the 1-UIP?** Notice that all paths from $x_4^d@3$ to $\kappa$ pass through $x_4^d@3$, whereas two paths leave $x_4^d@3$: one via $x_5@3 \to \kappa$ and another via $x_6@3 \to x_7@3 \to \kappa$. Therefore, $x_5@3$ is **not** on the path through $x_6@3$! The only mandatory bottleneck at level 3 for all paths to $\kappa$ is $x_4^d@3$ (which here coincides with the level-3 decision—let us run the backward resolution algorithm to confirm!).

### Deriving the Learned Clause via Backward Resolution

We start from the conflicting clause $C_{\text{conf}} = C_6 = (\neg x_5 \lor \neg x_7)$, which has **two** level-3 literals ($\neg x_5$ and $\neg x_7$). As long as more than one literal belongs to level 3, we resolve on the literal assigned most recently in trail $M$:
1. In trail $M = [\dots, x_4^d@3, x_5@3, x_6@3, x_7@3]$, the most recently assigned literal appearing in $C_{\text{conf}}$ is $x_7@3$ (reason $C_5 = \neg x_5 \lor \neg x_6 \lor x_7$).
   * Resolving $(\neg x_5 \lor \neg x_7)$ with $(\neg x_5 \lor \neg x_6 \lor x_7)$ eliminates $x_7$:
     $$\text{Resolvent}_1 = (\neg x_5 \lor \neg x_6)$$
   * How many level-3 literals remain? Two ($x_5@3$ and $x_6@3$). Keep going!
2. The most recently assigned remaining literal is $x_6@3$ (reason $C_4 = \neg x_4 \lor x_6$).
   * Resolving $(\neg x_5 \lor \neg x_6)$ with $(\neg x_4 \lor x_6)$ eliminates $x_6$:
     $$\text{Resolvent}_2 = (\neg x_4 \lor \neg x_5)$$
   * Still two level-3 literals ($x_4@3$ and $x_5@3$). Keep going!
3. The most recently assigned remaining literal is $x_5@3$ (reason $C_3 = \neg x_4 \lor \neg x_2 \lor x_5$).
   * Resolving $(\neg x_4 \lor \neg x_5)$ with $(\neg x_4 \lor \neg x_2 \lor x_5)$ eliminates $x_5$:
     $$C_{\text{learned}} = (\neg x_2 \lor \neg x_4)$$
4. **Stop!** How many level-3 literals are in $C_{\text{learned}} = (\neg x_2 \lor \neg x_4)$? **Exactly one:** $\neg x_4$ (level 3), while $\neg x_2$ belongs to level **1**!

*(Note: if $x_6$ did not exist in the previous step and $C_5$ were simply $(\neg x_5 \lor x_7)$, step 1's resolution would yield $(\neg x_5)$, which already has 1 literal from level 3—proving $x_5$ would be the 1-UIP and stopping before reaching $x_4$!)*

### Non-Chronological *Backjumping*
* The learned clause is $C_7 = (\neg x_2 \lor \neg x_4)$.
* The highest level in $C_7$ is `3` ($\neg x_4$), and the **second-highest level** (*assertion level*) is **`1`** ($\neg x_2$).
* CDCL **jumps directly from level 3 to level 1**, erasing both decision $x_4^d@3$ and the irrelevant decision $x_8^d@2$!
* At level 1, $x_2@1$ is already true, so $C_7 = (\neg x_2 \lor \neg x_4)$ becomes **immediately unit** and propagates $\neg x_4@1$! Everything depending on $(x_2 \land x_4)$ has been pruned in one shot for the rest of the search.

---

## 4. Complete CDCL Loop (Flowchart)

```mermaid
flowchart TD
    START(["Start: Level 0 + Initial BCP"]) --> DEC{"All variables assigned?"}
    DEC -->|"Yes"| SAT(["Return SAT + Model"])
    DEC -->|"No"| PICK["Decide: Pick literal via VSIDS / LRB (dl + 1)"]
    PICK --> BCP["BCP via Two-Watched Literals"]
    BCP --> CONF{"Conflict κ detected?"}
    CONF -->|"No"| DEC
    CONF -->|"Yes"| DL0{"Decision level == 0?"}
    DL0 -->|"Yes"| UNSAT(["Return UNSAT + DRAT/LRAT Proof"])
    DL0 -->|"No"| ANALYZE["Analyze Implication Graph (1-UIP)"]
    ANALYZE --> LEARN["Add Learned Clause + Backjump to Assertion Level"]
    LEARN --> RESTART{"Restart / Cleanup criterion?"}
    RESTART -->|"Yes"| DO_RST["Restart (keep learned) / Delete high-LBD clauses"]
    DO_RST --> BCP
    RESTART -->|"No"| BCP
```

---

## 5. DIMACS CNF Format & Practice with CaDiCaL / MiniSat

SAT solvers read the textual **DIMACS CNF** format. The first non-comment line is `p cnf <num_vars> <num_clauses>`, and each following line lists space-separated integers terminated by `0` (positive integers denote $x_i$, negative denote $\neg x_i$):

```text
c Simple example: (x1 OR x2) AND (NOT x1 OR x3) AND (NOT x2 OR NOT x3)
p cnf 3 3
1 2 0
-1 3 0
-2 -3 0
```

### Complete Python Generator: Graph Coloring + Tseitin + Symmetry Breaking

The program below generates two DIMACS instances for the complete graph $K_4$ (4 mutually connected vertices): with $k=3$ colors it is impossible (`UNSAT`), and with $k=4$ it is satisfiable (`SAT`). It also includes a linear **Tseitin** encoding example for a chained `XOR` circuit, avoiding exponential blowup [4, 25]:

```python
def encode_k_coloring(
    num_vertices: int,
    edges: list[tuple[int, int]],
    k: int,
    path: str,
    break_symmetry: bool = True,
) -> None:
    """Encodes graph k-coloring in DIMACS CNF with optional symmetry breaking."""
    def var(v: int, c: int) -> int:
        return v * k + c + 1  # Variables 1 .. num_vertices * k

    clauses: list[list[int]] = []

    # 1. At-Least-One: each vertex v has at least one color
    for v in range(num_vertices):
        clauses.append([var(v, c) for c in range(k)])

    # 2. At-Most-One (pairwise): each vertex v has at most one color
    for v in range(num_vertices):
        for c1 in range(k):
            for c2 in range(c1 + 1, k):
                clauses.append([-var(v, c1), -var(v, c2)])

    # 3. Edge constraint: adjacent u and v cannot share the same color
    for u, v in edges:
        for c in range(k):
            clauses.append([-var(u, c), -var(v, c)])

    # 4. Symmetry breaking: fix vertex 0 to color 0 (prunes k! permutations)
    if break_symmetry and num_vertices > 0 and k > 0:
        clauses.append([var(0, 0)])

    num_vars = num_vertices * k
    with open(path, "w", encoding="utf-8") as f:
        f.write(f"c {k}-coloring V={num_vertices} E={len(edges)}\n")
        f.write(f"p cnf {num_vars} {len(clauses)}\n")
        for cl in clauses:
            f.write(" ".join(map(str, cl)) + " 0\n")


def encode_tseitin_xor(a: int, b: int, out: int) -> list[list[int]]:
    """Tseitin clauses for out <-> (a XOR b): only 4 linear clauses."""
    return [
        [-out, -a, -b],
        [-out, a, b],
        [out, -a, b],
        [out, a, -b],
    ]


if __name__ == "__main__":
    k4_edges = [(0, 1), (0, 2), (0, 3), (1, 2), (1, 3), (2, 3)]
    encode_k_coloring(4, k4_edges, 3, "k4_3col.cnf")
    encode_k_coloring(4, k4_edges, 4, "k4_4col.cnf")
    print("Generated k4_3col.cnf (UNSAT) and k4_4col.cnf (SAT).")
```

### Commands & Annotated Expected Output

```bash
python3 gen_coloring.py
cadical k4_4col.cnf
cadical k4_3col.cnf k4_3col.drat
drat-trim k4_3col.cnf k4_3col.drat
```

Typical annotated output from **CaDiCaL**:
```text
c --- [ resolving ] ----------------------------------------------------------
s SATISFIABLE
v 1 -2 -3 -4 -5 6 -7 -8 -9 -10 11 -12 -13 -14 -15 16 0
c conflicts:                 0   (    0.00 /sec)
c propagations:             16   ( 16000.0 /sec)
```
* How to read `v 1 -2 -3 -4 ... 16 0`: every positive integer is a variable set to true in the model found! Here `1` ($v_0$ color 0), `6` ($v_1$ color 1), `11` ($v_2$ color 2), and `16` ($v_3$ color 3) are true, forming a valid 4-coloring of $K_4$.
* For `k4_3col.cnf`, CaDiCaL prints `s UNSATISFIABLE` and writes the proof certificate to `k4_3col.drat`. Then `drat-trim` audits every derivation step and prints `s VERIFIED`, guaranteeing impossibility is mathematically true even if there were a bug in CaDiCaL's heuristics [5].

---

## Common Pitfalls

1. **Naive distributivity instead of Tseitin:** Expanding $(a_1 \land b_1) \lor \dots \lor (a_n \land b_n)$ by distributivity creates $2^n$ clauses before the solver even begins. Always use **Tseitin** (introducing one auxiliary variable per subexpression) to keep formula size linear [4, 25].
2. **Quadratic *At-Most-One* encoding for large domains:** Generating pairwise $-\!x_i \lor -\!x_j$ clauses for $N = 10\,000$ values produces $\approx 5 \times 10^7$ clauses. Above $N \approx 20$, use sequential-counter or binary encodings in $\mathcal{O}(N)$ clauses.
3. **Forgetting symmetry breaking in combinatorial problems:** If colors $\{0, 1, 2, 3\}$ or servers $\{S_1, \dots, S_k\}$ are interchangeable, the solver may explore $k!$ identical variations of the same failure. Fixing the first element (`var(0, 0)`) cuts orders of magnitude off the conflict count.
4. **Trusting `UNSAT` without a certificate in critical systems:** Aggressive inprocessing passes have occasionally suffered rare bugs in competitions. Require **DRAT/LRAT** certificate generation and verification in critical pipelines [5].

---

## Lab Guide (Week 5)

1. Install **CaDiCaL** (or **MiniSat**) and `drat-trim` [5].
2. Adapt the Python script above to solve *N-Queens* ($N = 8, 12, 20$) or dependency-constrained task scheduling in DIMACS CNF.
3. Compare conflict counts and runtime in CaDiCaL with and without symmetry breaking, and compare a 15-`XOR` expression encoded via distributivity vs. Tseitin [4, 5].
4. Generate the DRAT certificate for `k4_3col.cnf` (or a *Pigeonhole Principle* $PHP_{n}^{n+1}$ instance) and verify it with `drat-trim`.

---

## References

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[4]** Formal verification - University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[18]** Automated Reasoning - Stanford Encyclopedia of Philosophy ([Article](https://plato.stanford.edu/archives/fall2016/entries/reasoning-automated/))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Text](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
