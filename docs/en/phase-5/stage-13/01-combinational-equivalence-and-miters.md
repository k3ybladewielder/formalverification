# 01 — Combinational Equivalence Checking (CEC) & Miter Construction

[Stage 13 Index](./README.md) | [Next: 02 — Symbolic Simulation & Ternary Abstraction `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md)

---

Imagine you have designed the arithmetic circuit of a processor in a clear, easy-to-audit description (let us call it $P_0$). Before fabricating the chip in silicon, a **logic synthesis** tool automatically rewrites this circuit into a very different network of electronic gates ($P_n$): it regroups terms, applies algebraic laws, shares subexpressions, and swaps slow gates for fast gates to reduce area, delay, and power consumption [4].

A critical question arises immediately: **how can we be 100% certain that $P_n$ still computes the exact same function as $P_0$?** Brute-force testing of every case is impossible for real circuits: a 64-bit multiplier receives two 64-bit numbers—that is, $k = 128$ input wires—totaling $2^{128} \approx 3.4 \times 10^{38}$ possible combinations. Even testing one trillion vectors per second, the universe would end before the test finished [4].

**Combinational Equivalence Checking (CEC)** solves this problem without needing to write a giant functional specification from scratch: it suffices to compare $P_n$ directly against the original version $P_0$ using an elegant structural trick called a **miter circuit** and a SAT/SMT solver [4]. The same principle will reappear, adapted, when we validate software compiler optimizations in Stage 14 [15].

---

## Concepts & Terminology

### 1. Why Comparing Two Versions Avoids a Full Specification
* **Vertical Verification (Implementation vs. Specification):** Requires a human to write in formal logic *what* the entire system ought to do (for example, "the output is the exact two's-complement product of all inputs, respecting rounding and flags"). Writing that specification for an entire chip or compiler is expensive and error-prone.
* **Horizontal Verification ($P_0$ vs. $P_n$ Equivalence):** Instead of formalizing the end goal from scratch, we take a readable reference version $P_0$ and prove that the optimized version $P_n$ has the exact same input/output behavior [4]. If $P_0$ is correct and $P_n \Leftrightarrow P_0$, then $P_n$ automatically inherits all the correctness of $P_0$.

### 2. Combinational Circuits and Boolean Functions
* **Combinational Circuit:** A **memoryless** digital circuit (no *flip-flops* or registers storing values from past cycles). The value on the output wires depends *exclusively* on the values currently present on the input wires $\vec{x} = (x_1, \dots, x_k) \in \{0, 1\}^k$ at that instant [4].
* **Vector Boolean Function ($P_0$ and $P_n$):** A circuit with $k$ input wires and $m$ output wires computes a function $P_i : \{0, 1\}^k \to \{0, 1\}^m$, where each output bit $j \in \{1, \dots, m\}$ is a scalar Boolean function $f_j(\vec{x})$ (in $P_0$) or $g_j(\vec{x})$ (in $P_n$) [4].
* **Equivalence Tautology ($P_n \Leftrightarrow P_0$):** The mathematical condition requiring that, for *every* bit vector $\vec{x} \in \{0, 1\}^k$ and *every* output wire $j$, $f_j(\vec{x}) = g_j(\vec{x})$ [4].

### 3. Miter Circuit, UNSAT, and Counterexample
* **Miter Circuit ($M(\vec{x})$):** An auxiliary circuit built by connecting the **same inputs** $\vec{x}$ in parallel to both circuits $P_0$ and $P_n$. Each corresponding pair of output wires $(f_j, g_j)$ passes through an **`XOR`** ($\oplus$) gate (which evaluates to `1` if and only if the two bits differ), and all outputs of those `XOR` gates are combined into a single global **`OR`** gate [4].
* **Unsatisfiability (UNSAT) as Proof:** The *miter* outputs `1` if and only if there exists at least one input combination $\vec{x}^*$ that makes $P_0$ and $P_n$ disagree on at least one output bit. Therefore, proving that the two circuits are equivalent is **exactly identical** to proving that the equation $M(\vec{x}) = 1$ has no solution whatsoever (**UNSAT**) [4].
* **Concrete Counterexample:** If a SAT/SMT solver returns **SAT** for $M(\vec{x}) = 1$, it returns the concrete `0` and `1` values assigned to $\vec{x}^*$ that cause the divergence—a concrete, reproducible test case that immediately exposes the bug [4].

### 4. Acceleration Structures for Industrial Circuits
* **Tseitin Encoding:** A linear-time algorithm that converts any circuit into Conjunctive Normal Form (CNF) without exponential clause blowup by creating one auxiliary Boolean variable for each internal wire in the circuit (seen in Stage 1) [4, 25].
* **AIG (And-Inverter Graph):** A compact circuit representation as a directed acyclic graph where **all nodes are strictly 2-input `AND` gates** and edges may carry an inversion bubble (`NOT`). Since any Boolean function can be written using only `AND` and `NOT` (by De Morgan's law, $a \lor b = \neg(\neg a \land \neg b)$), the AIG normalizes the entire circuit to a single gate type, facilitating structural sharing and optimization.
* **Fraiging (Functionally Reduced AIG):** A hybrid technique that accelerates the *miter* on huge circuits. It alternates between: (1) fast simulation of thousands of random vectors using 64-bit CPU bitwise operations to discover internal wire pairs $(u \in P_0,\; v \in P_n)$ that appear to behave identically; and (2) local mini-SAT queries ($u \oplus v$) to prove that $u$ and $v$ really are equivalent, merging them into a single node (*cutpoint*). Thus, the entire *miter* shrinks even before the final SAT query.

---

## 1. Mathematical Formulation of Combinational Equivalence

Let $P_0(\vec{x}) = (f_1(\vec{x}), \dots, f_m(\vec{x}))$ and $P_n(\vec{x}) = (g_1(\vec{x}), \dots, g_m(\vec{x}))$ be two combinational circuits with $k$ inputs $\vec{x} \in \{0, 1\}^k$ and $m$ outputs. We want to prove:

$$\forall \vec{x} \in \{0, 1\}^k, \quad \bigwedge_{j=1}^{m} \Big( f_j(\vec{x}) \Leftrightarrow g_j(\vec{x}) \Big)$$

> **How to read this in plain English:** "For **every** possible combination $\vec{x}$ of `0`s and `1`s on the inputs, the 1st output bit of $P_0$ equals the 1st output bit of $P_n$, **AND** the 2nd bit of $P_0$ equals the 2nd bit of $P_n$, **AND** so on up to the $m$-th bit."
> * **Concrete example:** In a 4-bit adder ($m = 5$ outputs: 4 sum bits + 1 *carry-out* bit), none of the 5 output wires may disagree for any input combination.

Because a SAT solver searches for **one** assignment that makes a formula true (rather than checking "for all $\vec{x}$" directly), we invert the question using classical logic: a statement holds for **all** cases if and only if there exists **no** counterexample that makes it false [4]. Negating the formula above via De Morgan's laws—and recalling that the negation of "equal" ($\neg(a \Leftrightarrow b)$) is precisely the "not equal" gate ($a \oplus b$, i.e., `XOR`)—we obtain the formula of the *miter* circuit $M(\vec{x})$:

$$M(\vec{x}) \triangleq \neg \left( \bigwedge_{j=1}^{m} \big(f_j(\vec{x}) \Leftrightarrow g_j(\vec{x})\big) \right) \equiv \bigvee_{j=1}^{m} \big(f_j(\vec{x}) \oplus g_j(\vec{x})\big)$$

> **How to read this in plain English:** "The *miter* $M(\vec{x})$ equals `1` if output 1 of $P_0$ differs from output 1 of $P_n$, **OR** output 2 differs, **OR** ..., **OR** output $m$ differs. If the solver proves that $M(\vec{x}) = 1$ is **UNSAT** (impossible), then $P_0$ and $P_n$ are 100% equivalent."
> * **Concrete example:** If bit 3 of $P_0$ yields `1` and bit 3 of $P_n$ yields `0`, then $f_3 \oplus g_3 = 1 \oplus 0 = 1$, so the global `OR` returns $M(\vec{x}) = 1$ (SAT).

```mermaid
flowchart LR
    X["Primary Inputs x = (x1, ..., xk)"] --> P0["Reference Circuit P0"]
    X --> Pn["Optimized Circuit Pn"]
    P0 -->|"f1(x)"| XOR1["XOR 1"]
    Pn -->|"g1(x)"| XOR1
    P0 -->|"fm(x)"| XORm["XOR m"]
    Pn -->|"gm(x)"| XORm
    XOR1 --> OR["Global OR"]
    XORm --> OR
    OR -->|"M(x)"| SAT["SAT / SMT Solver"]
    SAT -->|"UNSAT"| OK["Proof: Pn <=> P0 for all x"]
    SAT -->|"SAT (model x*)"| Bug["Counterexample x* where P0(x*) != Pn(x*)"]
```

---

## 2. Step-by-Step Worked Example: Equivalence vs. Subtle Bug

Before moving to an 8-bit adder, let us build a *miter* entirely by hand for two Boolean inputs $(a, b) \in \{0, 1\}^2$ and one output ($m = 1$).

### Case A: Two Equivalent Expressions (De Morgan's Law)
Suppose the original circuit is a `NAND` gate:
$$P_0(a, b) = \neg (a \land b)$$
And the synthesizer replaced it with input inverters followed by an `OR` gate:
$$P_n(a, b) = (\neg a) \lor (\neg b)$$

We construct the *miter*:
$$M(a, b) = P_0(a, b) \oplus P_n(a, b) = \big(\neg(a \land b)\big) \oplus \big(\neg a \lor \neg b\big)$$

Evaluating every possible row of the truth table:

| $a$ | $b$ | $P_0 = \neg(a \land b)$ | $P_n = \neg a \lor \neg b$ | $M(a, b) = P_0 \oplus P_n$ |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `1` | `1` | **`0`** |
| `0` | `1` | `1` | `1` | **`0`** |
| `1` | `0` | `1` | `1` | **`0`** |
| `1` | `1` | `0` | `0` | **`0`** |

Because the last column is always `0`, the constraint $M(a, b) = 1$ can never be satisfied (**UNSAT**). Therefore, $P_n \Leftrightarrow P_0$ is proved for all inputs.

### Case B: A Subtle Bug (Swapping `OR` for `AND`)
Now suppose an engineer (or a faulty pass) forgot to flip the connective when applying De Morgan's law and wrote:
$$P_{\text{bug}}(a, b) = (\neg a) \land (\neg b)$$

We build the new *miter* $M_{\text{bug}}(a, b) = P_0(a, b) \oplus P_{\text{bug}}(a, b)$:

| $a$ | $b$ | $P_0 = \neg(a \land b)$ | $P_{\text{bug}} = \neg a \land \neg b$ | $M_{\text{bug}}(a, b) = P_0 \oplus P_{\text{bug}}$ |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `1` | `1` | `0` |
| **`0`** | **`1`** | **`1`** | **`0`** | **`1` (SAT!)** |
| **`1`** | **`0`** | **`1`** | **`0`** | **`1` (SAT!)** |
| `1` | `1` | `0` | `0` | `0` |

Notice that on $50\%$ of random tests—precisely at the extremes `(0, 0)` and `(1, 1)`—the buggy circuit passes! However, when asking the SAT solver to satisfy $M_{\text{bug}}(a, b) = 1$, it immediately returns the **counterexample vector** $(a = 0,\; b = 1)$, where $P_0(0, 1) = 1$ yet $P_{\text{bug}}(0, 1) = 0$.

---

## 3. How to Scale: Tseitin, AIG, and *Fraiging*

In industry, a circuit has tens of thousands of gates. If we converted $M(\vec{x})$ to CNF by applying algebraic distributivity ($A \lor (B \land C) = (A \lor B) \land (A \lor C)$), the formula would grow exponentially. As seen in Stage 1, the **Tseitin transformation** solves this in linear size by introducing a fresh variable $w$ for each internal wire [4, 25]:
* For a gate $w = \text{AND}(a, b)$, only 3 short clauses are generated:
  $$(\neg w \lor a) \land (\neg w \lor b) \land (w \lor \neg a \lor \neg b)$$
* For each comparator $d_j = f_j \oplus g_j$ of the *miter*, 4 clauses are generated:
  $$(\neg d_j \lor \neg f_j \lor \neg g_j) \land (\neg d_j \lor f_j \lor g_j) \land (d_j \lor \neg f_j \lor g_j) \land (d_j \lor f_j \lor \neg g_j)$$
* And the unit difference clause $(d_1 \lor d_2 \lor \dots \lor d_m)$ is added.

### Why AIG and *Fraiging* Speed Up the Proof
Even with linear Tseitin encoding, comparing two very large circuits solely at the final outputs can leave the SAT solver lost along deep paths. The ***fraiging*** (*Functionally Reduced AIG*) algorithm divides and conquers:
1. Convert $P_0$ and $P_n$ into a unified **AIG** graph (only `AND` gates and inverted edges).
2. Run thousands of fast simulations in 64-bit CPU words to discover internal nodes $(u \in P_0,\; v \in P_n)$ whose 64-bit signatures always match.
3. Run incremental mini-SAT queries for $u \oplus v$. Whenever the result is `UNSAT`, $u$ and $v$ are merged into a single internal node (*cutpoint*), radically simplifying the rest of the *miter* above them.

---

## 4. Practical Example in Python + Z3: *Ripple-Carry* vs. *Carry-Lookahead* Adder

Below is a complete, runnable Python program with `z3-solver` comparing two classic $n$-bit adder architectures:
* **$P_0$ (*Ripple-Carry Adder*):** Computes each sum bit $s_i = a_i \oplus b_i \oplus c_i$ and passes the *carry* sequentially to the next bit—simple and compact, but slow in hardware because bit 7 must wait for the *carry* to ripple through bits $0 \to 1 \to \dots \to 6$.
* **$P_n$ (*Carry-Lookahead Adder*):** Computes all *carries* in parallel using local *Generate* ($G_i = a_i \land b_i$, "this bit generates a *carry* on its own") and *Propagate* ($P_i = a_i \oplus b_i$, "this bit forwards an incoming *carry*") signals—much faster in silicon, though with significantly more entangled Boolean logic.

```python
from z3 import Bool, Bools, And, Or, Xor, Solver, unsat, sat


def ripple_carry_adder(a_bits, b_bits, cin):
    """P0: N-bit Ripple-Carry Adder (simple sequential reference)."""
    n = len(a_bits)
    s_bits = []
    c = cin
    for i in range(n):
        p_i = Xor(a_bits[i], b_bits[i])
        g_i = And(a_bits[i], b_bits[i])
        s_i = Xor(p_i, c)
        c_next = Or(g_i, And(c, p_i))
        s_bits.append(s_i)
        c = c_next
    return s_bits, c


def carry_lookahead_adder(a_bits, b_bits, cin, inject_bug=False):
    """Pn: N-bit Carry-Lookahead Adder (parallel carry computation)."""
    n = len(a_bits)
    g = [And(a_bits[i], b_bits[i]) for i in range(n)]
    p = [Xor(a_bits[i], b_bits[i]) for i in range(n)]

    carries = [cin]
    for i in range(n):
        # c_{i+1} = g_i OR (p_i AND g_{i-1}) OR ... OR (p_i AND ... AND p_0 AND cin)
        terms = [g[i]]
        prefix_p = p[i]
        for j in range(i - 1, -1, -1):
            terms.append(And(prefix_p, g[j]))
            prefix_p = And(prefix_p, p[j])
        terms.append(And(prefix_p, cin))
        c_next = Or(*terms)
        if inject_bug and i == 4:
            # Subtle fault: replaces the correct combination with And on bit 4's carry
            c_next = And(g[i], prefix_p)
        carries.append(c_next)

    s_bits = [Xor(p[i], carries[i]) for i in range(n)]
    return s_bits, carries[n]


def build_miter_and_check(n=8, inject_bug=False):
    a = Bools(" ".join(f"a{i}" for i in range(n)))
    b = Bools(" ".join(f"b{i}" for i in range(n)))
    cin = Bool("cin")

    s0, cout0 = ripple_carry_adder(a, b, cin)
    sn, coutn = carry_lookahead_adder(a, b, cin, inject_bug=inject_bug)

    # Miter M(x) = OR_{i=0..n-1} (s0[i] XOR sn[i]) OR (cout0 XOR coutn)
    diffs = [Xor(s0[i], sn[i]) for i in range(n)] + [Xor(cout0, coutn)]
    miter = Or(*diffs)

    solver = Solver()
    solver.add(miter)

    res = solver.check()
    if res == unsat:
        print(f"[UNSAT] Equivalence proved ({n} bits): Pn <=> P0 for all 2^{2*n+1} inputs.")
    elif res == sat:
        m = solver.model()
        a_val = sum((1 << i) for i in range(n) if bool(m.evaluate(a[i], model_completion=True)))
        b_val = sum((1 << i) for i in range(n) if bool(m.evaluate(b[i], model_completion=True)))
        cin_val = 1 if bool(m.evaluate(cin, model_completion=True)) else 0
        sum_p0 = a_val + b_val + cin_val
        sn_val = sum((1 << i) for i in range(n) if bool(m.evaluate(sn[i], model_completion=True)))
        coutn_val = 1 if bool(m.evaluate(coutn, model_completion=True)) else 0
        sum_pn = sn_val + (coutn_val << n)
        print(
            f"[SAT] Divergence detected! Counterexample: a={a_val}, b={b_val}, cin={cin_val} "
            f"| P0={sum_p0} vs Pn={sum_pn}"
        )


if __name__ == "__main__":
    build_miter_and_check(n=8, inject_bug=False)
    build_miter_and_check(n=8, inject_bug=True)
```

When running `python3 miter_adders.py`:
* With no fault (`inject_bug=False`), Z3 verifies in a few milliseconds that the *miter* is `unsat`, proving $P_n \Leftrightarrow P_0$ for all $2^{17} = 131,072$ possible combinations (and scales smoothly to 16 or 32 bits).
* With the fault at bit 4 (`inject_bug=True`), Z3 returns `sat` and immediately prints a concrete triple `(a, b, cin)` alongside the two diverging results `P0` vs. `Pn`.

---

## 5. Common Pitfalls in CEC

1. **Incorrect Pin Mapping (*Pin Mapping*):** If port names, bit orderings (LSB vs. MSB), or polarities (active-high vs. active-low) differ between $P_0$ and $P_n$, the *miter* will report spurious counterexamples—or worse, a double inversion in the arguments can mask a real bug.
2. **Unconstrained External *Don't Care* Inputs:** Synthesis optimizations often assume environment constraints (for example, a `one-hot` selector where only one bit out of four is `1` at a time). Without explicitly adding that assumption to the *miter* (`solver.add(env_assumption)`), the SAT solver will find a mathematically valid counterexample for the *miter* that is physically impossible in the real system.
3. **Large Multipliers Without *Cutpoints*:** Adders and control logic are solved in milliseconds by SAT + Tseitin. By contrast, full 64-bit multipliers with distinct architectures (e.g., Wallace Tree vs. Booth) without *fraiging* or hierarchical decomposition cause blowup in pure CDCL—requiring algebraic polynomial methods over $\mathbb{Z}_{2^n}$ (Gröbner bases) or module-by-module verification.

---

## Lab (Week 25)

Following Week 25 of the schedule [4]:
1. ***Miter* Builder:** Run and extend the Python + `z3-solver` script above to accept arbitrary Boolean expressions or export the *miter* in DIMACS CNF format (via Tseitin) for the **CaDiCaL** solver [4, 25].
2. **Proof and Counterexample:** Confirm the `UNSAT` proof for the correct *carry-lookahead* adder ($P_n \Leftrightarrow P_0$) and introduce a different subtle defect (for example, swapping an `Xor` for `Or` when generating $p_i$, or omitting `cin` in the last term), recording the counterexample found by SAT [4].
3. **Scaling Experiment:** Measure execution time for $n = 8, 16, 32, 64$ bits comparing bit-by-bit modeling (`Bool`) against the bit-vector theory (`BitVec(n)`) in Z3.

---

## References

* **[4]** John Harrison, *Formal Verification* (Cambridge Notes — Combinational Equivalence, *Miter* Construction, and Symbolic Simulation).
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis* (Tseitin Transformation and SAT/SMT Solvers).

---

## Navigation

* **Up:** [Stage 13 Index](./README.md)
* **Next:** [02 — Symbolic Simulation & Ternary Abstraction `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md)
