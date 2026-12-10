# 02 — Symbolic Simulation & Ternary Abstraction `{0, 1, X}`

[Stage 13 Index](./README.md) | [Previous: 01 — Combinational Equivalence Checking (CEC) & Miter Construction](./01-combinational-equivalence-and-miters.md) | [Next: 03 — Sequential Equivalence (SEC) & Tooling Boundaries](./03-sequential-equivalence-concepts.md)

---

In the previous module, we proved equivalence by treating every wire of the circuit as an exact Boolean variable (`0` or `1`). However, when verifying large units of a processor—such as a 32-register bank of 64-bit registers (2,048 state bits) or an entire cache memory—we face two opposite extremes [4]:

1. **Concrete simulation** (placing specific `0`s and `1`s on each wire) requires testing $2^k$ combinations. For $k = 2,048$, that is physically impossible [4].
2. **Pure symbolic simulation** (placing a distinct symbolic Boolean variable $a_1, a_2, \dots, a_{2048}$ on each wire) avoids running $2^{2048}$ tests, yet constructs gigantic Boolean formulas even for the thousands of bits that **do not even influence the current operation** [4].

The classic hardware formal verification solution—which gave rise to the industrial method **STE (*Symbolic Trajectory Evaluation*)**—is to combine **Boolean symbolic variables** on the wires of interest with a third abstract value **`X`** ("unknown" / *don't care*) on irrelevant wires, operating over **Kleene's ternary algebra** $\{0, 1, X\}$ [4].

---

## Concepts & Terminology

### 1. Concrete Simulation vs. Symbolic Simulation
* **Concrete (Binary) Simulation:** Executes the circuit by assigning fixed constants `0` or `1` to each input. Each run tests only **a single point** in the universe of $2^k$ possible inputs [4].
* **Symbolic Simulation:** Instead of passing `0` or `1`, assigns **symbolic variables** ($a, b, s, \dots$) to the inputs and propagates algebraic/logical expressions through the gates. A single symbolic pass simultaneously represents billions or trillions of concrete executions [4].

### 2. Ternary Abstraction, Kleene Algebra, and STE
* **Ternary Abstraction ($\mathcal{T} = \{0, 1, X\}$):** Extension of the Boolean set $\{0, 1\}$ with a third value **`X`** (*unknown*), meaning "this wire may hold `0` or `1` in real hardware, and we do not wish to track which one it is" [4].
* **Information Partial Order ($\sqsubseteq_i$):** Relation ordering the three values by the degree of certainty we have about the wire: `X` carries less information than `0` and less information than `1` ($X \sqsubseteq_i 0$ and $X \sqsubseteq_i 1$), whereas `0` and `1` are incomparable (both represent complete knowledge).
* **Kleene's Ternary Algebra (Strong Three-Valued Logic):** Exact definition of how `NOT`, `AND`, `OR`, `XOR`, and `MUX` gates respond when given `X` on input, guaranteeing the mathematical property of **monotonicity** (replacing `X` with `0` or `1` never contradicts an output that had already resolved to `0` or `1`) [4].
* **Loss of Correlation (*X-Pessimism*):** Phenomenon in which pure ternary abstraction treats two occurrences of the same `X` as independent (for example, $X \oplus X = X$ instead of `0`), producing overly conservative results (`X`) where the real circuit would always yield a constant [4].
* ***Dual-Rail* Encoding:** Technique for representing $\{0, 1, X\}$ and Boolean symbols together inside a SAT/SMT solver using **two Boolean bits per wire**: `(can_be_1, can_be_0)` [4].
* **STE (*Symbolic Trajectory Evaluation*):** Formal technique created by Bryant and Seger (widely used at Intel, IBM, and Arm) that mixes Boolean symbolic values and `X` over finite windows of clock cycles to verify caches, memories, and entire arithmetic units [4].

---

## 1. Symbolic Simulation: From Constants to Expressions

Consider a $2:1$ multiplexer with a selector bit $s$ and two 64-bit buses $\vec{A}$ and $\vec{B}$:

$$Y = \text{MUX}(s, \vec{A}, \vec{B}) = (\neg s \land \vec{A}) \lor (s \land \vec{B})$$

> **How to read this in plain English:** "If selector $s$ is `0` ($\neg s = 1$), output $Y$ copies $\vec{A}$; if selector $s$ is `1`, output $Y$ copies $\vec{B}$."
> * **Concrete example:** If $s = 0$, $\vec{A} = \text{0xFF}$, and $\vec{B} = \text{0x12}$, then $Y = (1 \land \text{0xFF}) \lor (0 \land \text{0x12}) = \text{0xFF}$.

In concrete simulation, testing all combinations of $(s, \vec{A}, \vec{B})$ would require $2^{1 + 64 + 64} = 2^{129}$ runs. In **symbolic simulation** [4]:
1. We assign symbolic variables $\vec{a} = (a_0, \dots, a_{63})$ to $\vec{A}$ and $\vec{b} = (b_0, \dots, b_{63})$ to $\vec{B}$.
2. We fix selector $s = 0$ and propagate expressions: $\neg 0 \land a_i = 1 \land a_i = a_i$, while $0 \land b_i = 0$.
3. Thus $Y = \vec{a} \lor 0 = \vec{a}$. With **a single symbolic run**, we prove that $\text{MUX}(0, \vec{A}, \vec{B}) = \vec{A}$ holds for all $2^{128}$ pairs of 64-bit words!

Yet notice the waste: if $\vec{B}$ comes from the output of a giant 64-bit multiplier before reaching the multiplexer, pure symbolic simulation will build the entire giant multiplier formula in $\vec{b}$ only to multiply it by `0` at the end [4]. If we set $\vec{B} = X$, propagation skips the multiplier altogether!

---

## 2. Complete Truth Tables of Kleene's Ternary Algebra (`{0, 1, X}`)

In Kleene's strong three-valued algebra, a gate returns `0` or `1` only when **all** possible concrete substitutions of `X` from `{0, 1}` produce that exact same bit. Otherwise, the gate returns `X` [4].

Below are the complete tables for the five fundamental operators: `NOT`, `AND`, `OR`, `XOR`, and `MUX`.

### `NOT` ($\neg a$)
| $a$ | $\neg a$ | Justification |
| :---: | :---: | :--- |
| `0` | `1` | Classical negation |
| `1` | `0` | Classical negation |
| `X` | **`X`** | If `X` is `0` it becomes `1`; if `X` is `1` it becomes `0` |

### `AND` ($a \land b$)
| `AND` | `0` | `1` | `X` |
| :---: | :---: | :---: | :---: |
| **`0`** | `0` | `0` | **`0`** |
| **`1`** | `0` | `1` | `X` |
| **`X`** | **`0`** | `X` | `X` |

> **Why is `0 AND X = 0`?** Because `0 AND 0 = 0` and `0 AND 1 = 0`. No matter what real bit is hidden behind `X`, the result will always be `0`! We say `0` **absorbs** `X` [4].

### `OR` ($a \lor b$)
| `OR` | `0` | `1` | `X` |
| :---: | :---: | :---: | :---: |
| **`0`** | `0` | `1` | `X` |
| **`1`** | `1` | `1` | **`1`** |
| **`X`** | `X` | **`1`** | `X` |

> **Why is `1 OR X = 1`?** Because `1 OR 0 = 1` and `1 OR 1 = 1`: `1` dominates the `OR` gate and absorbs `X` [4].

### `XOR` ($a \oplus b$)
| `XOR` | `0` | `1` | `X` |
| :---: | :---: | :---: | :---: |
| **`0`** | `0` | `1` | `X` |
| **`1`** | `1` | `0` | `X` |
| **`X`** | `X` | `X` | **`X`** |

> **Why is `X XOR X = X` (and not `0`)?** Because pure ternary algebra does not track identity across distinct occurrences of the symbol `X`, the first `X` may represent wire `p` and the second `X` may represent another wire `q`. For `(p=0, q=1)`, `0 XOR 1 = 1`; for `(p=0, q=0)`, `0 XOR 0 = 0`. Since both are possible, the table returns `X`.

### `MUX(sel, d0, d1)` (Selector `sel` picks `d0` when `0` and `d1` when `1`)
| `sel` | `d0` | `d1` | `MUX(sel, d0, d1)` | Justification |
| :---: | :---: | :---: | :---: | :--- |
| `0` | `v` | `X` | **`v`** | `0` absorbs the inactive branch `d1` (`v` can be `0`, `1`, or `X`) |
| `1` | `X` | `v` | **`v`** | `1` absorbs the inactive branch `d0` |
| `X` | `0` | `0` | **`0`** (ideal) / `X` (via gates) | Both branches give `0` (see Section 4 on *X-pessimism*!) |
| `X` | `1` | `1` | **`1`** (ideal) / `X` (via gates) | Both branches give `1` |
| `X` | `0` | `1` | **`X`** | Depends on whether `sel` is `0` or `1` |

---

## 3. The Monotonicity Theorem (*Soundness* of Abstraction)

We define the information order $\sqsubseteq_i$ on $\mathcal{T} = \{0, 1, X\}$ by:

$$X \sqsubseteq_i 0, \quad X \sqsubseteq_i 1, \quad \forall v \in \mathcal{T}.\; v \sqsubseteq_i v$$

> **How to read this in plain English:** "`X` is less informative than `0` and less informative than `1`; any value is at least as informative as itself."

Every operator of Kleene's algebra is **monotonic** with respect to $\sqsubseteq_i$:

$$\vec{u} \sqsubseteq_i \vec{v} \implies f^{\mathcal{T}}(\vec{u}) \sqsubseteq_i f^{\mathcal{T}}(\vec{v})$$

> **How to read this in plain English:** "If we replace `X` inputs with concrete `0` or `1` values (increasing information from $\vec{u}$ to $\vec{v}$), the output can only stay the same or become more precise—it can **never** flip from `0` to `1` or from `1` to `0`."
> * **Concrete example:** With $\vec{u} = (0, X)$, `AND(0, X) = 0`. Refining $X \to 1$ ($\vec{v} = (0, 1)$), `AND(0, 1) = 0`, which satisfies $0 \sqsubseteq_i 0$.

```mermaid
flowchart TD
    In1["Active Input A = sym(a) in {0, 1}"] --> Gate1["Selected Path Logic"]
    In2["Inactive Registers B = X"] -->|"Ternary Propagation"| Gate2["Secondary Circuit -> X"]
    Gate1 --> MUX["MUX(sel=0, In1, In2)"]
    Gate2 --> MUX
    MUX -->|"0 AND X = 0 (Absorption)"| Out["Output Y = sym(a) (X-free!)"]
    Out -->|"Monotonicity Theorem"| Proof["Sound Proof for Any Concrete Value in B"]
```

Direct engineering consequence [4]: if you assign `X` to 99% of the unread registers and keep only the active-path wires as Boolean symbols, and the observed output turns out to be **free of `X`**, then **by monotonicity**, the proof is mathematically valid (*sound*) for all $2^{2000}$ possible combinations in the ignored registers!

---

## 4. Loss of Correlation (*X-Pessimism*) vs. Symbolic Simulation

Although pure ternary algebra never lies when it returns `0` or `1` (*soundness*), it is **incomplete**: sometimes it returns `X` even when the real circuit would always produce a fixed constant [4].

Look at two classic examples of **loss of correlation (*X-pessimism*)**:
1. **`p XOR p` (or `p OR ~p`):**
   * In **pure ternary abstraction**, if we set $p = X$, we lose the information that both sides are the *same* wire! Thus $X \oplus X = X$ and $X \lor \neg X = X \lor X = X$.
   * In **symbolic simulation**, we assign the Boolean symbol $p$ to the wire. Then $p \oplus p$ simplifies to `0`, and $p \lor \neg p$ simplifies to `1`!
2. **`MUX(X, 1, 1)` decomposed into gates:**
   * If we build `MUX(s, d0, d1)` as `(~s & d0) | (s & d1)` and pass `s = X, d0 = 1, d1 = 1`, ternary algebra computes `(~X & 1) | (X & 1) = X | X = X`, forgetting that `s` and `~s` can never both be `0` at the same time!

**How does industry (STE) solve this [4]?** By using ***dual-rail* encoding**: each wire carries a pair of Boolean expressions `(c1, c0)` ("can it be 1?", "can it be 0?"). Inactive data wires stay at `X = (True, True)`, while any wire causing correlated reconvergence (such as `sel` or `p`) is selectively promoted to a Boolean symbol `(p, Not(p))`!

---

## 5. Practical Example: *Dual-Rail* Ternary-Symbolic Simulator in Python + Z3

The code below implements a complete simulator in Python + `z3-solver` with `NOT`, `AND`, `OR`, `XOR`, and `MUX` over *dual-rail* `(c1, c0)` encoding [4]. It demonstrates:
1. Exact symbolic reading in a bank of four 4-bit registers when the 3 unaddressed registers are `X`;
2. Loss of correlation (`X ^ X` yielding `X-PESSIMISM`) in pure ternary abstraction and its immediate resolution when promoting the wire to a Boolean symbol `p`.

```python
from z3 import Bool, And, Or, Not, Solver, unsat


class TernaryVal:
    """
    Symbolic Dual-Rail Encoding of {0, 1, X}:
    Each wire is a Boolean pair (can_be_1, can_be_0):
      - Concrete '0' : (False, True)
      - Concrete '1' : (True,  False)
      - Abstract 'X' : (True,  True)   -> can take 1 or 0
      - Symbol b     : (b, Not(b))     -> exact symbolic Boolean
    """
    def __init__(self, can_1, can_0):
        self.c1 = can_1
        self.c0 = can_0

    @staticmethod
    def const0():
        return TernaryVal(False, True)

    @staticmethod
    def const1():
        return TernaryVal(True, False)

    @staticmethod
    def unknown_x():
        return TernaryVal(True, True)

    @staticmethod
    def symbolic_bool(name):
        b = Bool(name)
        return TernaryVal(b, Not(b))

    def __invert__(self):
        return TernaryVal(self.c0, self.c1)

    def __and__(self, other):
        # Can be 1 iff both can be 1; can be 0 iff either can be 0
        return TernaryVal(And(self.c1, other.c1), Or(self.c0, other.c0))

    def __or__(self, other):
        # Can be 1 iff either can be 1; can be 0 iff both can be 0
        return TernaryVal(Or(self.c1, other.c1), And(self.c0, other.c0))

    def __xor__(self, other):
        # Can be 1 iff (A=1 and B=0) or (A=0 and B=1); can be 0 iff (A=1 and B=1) or (A=0 and B=0)
        can_1 = Or(And(self.c1, other.c0), And(self.c0, other.c1))
        can_0 = Or(And(self.c1, other.c1), And(self.c0, other.c0))
        return TernaryVal(can_1, can_0)


def mux2(sel, d0, d1):
    """MUX(sel, d0, d1) = (~sel & d0) | (sel & d1)."""
    return ((~sel) & d0) | (sel & d1)


def mux4_word(addr_bits, words):
    """Selects one word (list of TernaryVal) among 4 using addr=[a1, a0]."""
    w01 = [mux2(addr_bits[0], words[0][i], words[1][i]) for i in range(len(words[0]))]
    w23 = [mux2(addr_bits[0], words[2][i], words[3][i]) for i in range(len(words[0]))]
    return [mux2(addr_bits[1], w01[i], w23[i]) for i in range(len(words[0]))]


def prove_word_equals(word_a, word_b, desc):
    """Proves via Z3 that word_a == word_b and no bit contains X ambiguity."""
    s = Solver()
    disagrees = [
        Or(And(a.c1, b.c0), And(a.c0, b.c1))
        for a, b in zip(word_a, word_b)
    ]
    s.add(Or(*disagrees))
    res = s.check()
    print(f"{desc}: {'PROVED (UNSAT)' if res == unsat else 'FAILED / X-PESSIMISM (SAT)'}")


if __name__ == "__main__":
    # 1. Bank of four 4-bit registers: we want to read register 1 (addr = [1, 0])
    # Only reg1 has symbols; reg0, reg2, and reg3 are completely abstract (X)!
    reg1 = [TernaryVal.symbolic_bool(f"r1_{i}") for i in range(4)]
    reg_x = [TernaryVal.unknown_x() for _ in range(4)]
    regs = [reg_x, reg1, reg_x, reg_x]

    addr = [TernaryVal.const1(), TernaryVal.const0()]  # bit0=1, bit1=0 -> index 1
    out_word = mux4_word(addr, regs)
    prove_word_equals(out_word, reg1, "Case 1 (Read reg1 with reg0, reg2, reg3 = X)")

    # 2. Loss of correlation (X-pessimism) in X ^ X == 0
    x_val = TernaryVal.unknown_x()
    prove_word_equals([x_val ^ x_val], [TernaryVal.const0()], "Case 2a (X ^ X == 0 with pure X)")

    # 3. Promoting the wire to Boolean symbol p recovers exact correlation
    p_sym = TernaryVal.symbolic_bool("p")
    prove_word_equals([p_sym ^ p_sym], [TernaryVal.const0()], "Case 2b (p ^ p == 0 with symbolic p)")
```

Notice the elegance of this construction: `Case 1` proves exact readout across all combinations of `reg1` and all registers abstracted to `X`; `Case 2a` fails due to *X-pessimism* because `X` lost correlation with itself; and `Case 2b` proves `UNSAT` immediately once `p` is promoted to a Boolean symbol.

---

## 6. Common Pitfalls in Ternary Symbolic Simulation

1. **Confusing Kleene's `X` with Verilog RTL's `x`:** In standard Verilog simulation, `if (x)` or `case (x)` often takes the `else`/`default` branch *optimistically*, which can hide real silicon bugs. In **Kleene's ternary algebra**, `X` is a conservative (*sound*) over-approximation: it never hides a real bug; at worst, it produces a false alarm due to *X-pessimism*.
2. **Abstracting Control Signals to `X`:** Setting *clock enable*, *reset*, or address bits to `X` propagates `X` across the entire multiplexer tree. The practical rule of STE is to keep **control** signals symbolic or fixed per case and abstract only unselected **data paths** to `X` [4].

---

## Lab (Week 26 — Part 1)

1. Run the *dual-rail* simulator above and expand the register bank to 4 words of 8 bits with a conditional `XOR` operation at the output [4].
2. Symbolically prove that when selecting address `[0, 1]`, the output matches the word in register 2 even with all 24 bits of registers 0, 1, and 3 set to `X` [4].
3. Test `mux2(TernaryVal.unknown_x(), TernaryVal.const1(), TernaryVal.const1())` and verify why it suffers from *X-pessimism*, then implement a normalization rule in `mux2` or promote `sel` to a Boolean symbol.

---

## References

* **[4]** John Harrison, *Formal Verification* (Cambridge Notes — Symbolic Simulation, Ternary Algebra `{0, 1, X}`, and *Symbolic Trajectory Evaluation*).

---

## Navigation

* **Up:** [Stage 13 Index](./README.md)
* **Previous:** [01 — Combinational Equivalence Checking (CEC) & Miter Construction](./01-combinational-equivalence-and-miters.md)
* **Next:** [03 — Sequential Equivalence (SEC) & Tooling Boundaries](./03-sequential-equivalence-concepts.md)
