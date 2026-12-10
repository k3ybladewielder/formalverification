# 02 — Propositional Modeling of Circuits & Control

[Stage Index](./README.md) | [Previous: 01 — Propositional Syntax, Semantics & CNF](./01-propositional-syntax-semantics-and-cnf.md) | [Next: 03 — Propositional Resolution Calculus](./03-propositional-resolution.md)

---

In 1994, Intel discovered the famous **Pentium FDIV bug**: for certain rare pairs of floating-point numbers, the processor's division circuit returned a wrong answer in the fifth decimal place. Random testing of millions of divisions could pass without hitting those exact pairs—and the recall cost Intel \$475 million.

How can we guarantee that **none** of the billions of possible inputs produce a wrong output in a circuit or critical function? The key insight is that a memoryless circuit—or a code snippet without unbounded loops—is actually a **logical formula in disguise** [4]. Once we translate it into propositional logic, we can ask a verifier to *invert* the circuit and automatically search for any input that triggers the bug [4].

---

## Concepts & Terminology

* **Combinational Circuit:** a digital circuit with no internal memory (no flip-flops, registers, or feedback loops). The output at any instant depends **only** on the values present at the inputs at that moment.
* **Wire $\leftrightarrow$ Propositional Atom:** every 1-bit electrical wire in the circuit diagram becomes a Boolean variable (such as $a, b, s_1, c_{\text{out}}$) holding `1` ($\top$, high voltage) or `0` ($\bot$, low voltage) [4].
* **Logic Gate $\leftrightarrow$ Relational Constraint:** in imperative programming, `z = x && y` has a fixed direction (it computes `z` from `x` and `y`). In logic, we write the symmetric relation $z \leftrightarrow (x \land y)$ ("$z$ is true if and only if $x$ and $y$ are true"). This lets us reason **forward** (simulating inputs) and **backward** (fixing an error at the output and discovering which input caused it!).
* **Notation $\triangleq$ ("defined as"):** used when introducing a new abbreviation or definition. For example, $\text{mux}(s, a, b) \triangleq (s \land a) \lor (\neg s \land b)$ means "the name $\text{mux}(s,a,b)$ is defined by the formula on the right".
* **Multiplexer (`MUX` / `ite`):** an electronic component (or logical operator) acting as a conditional switch: given a selector bit $s$ and two inputs $a$ and $b$, if $s = 1$ it forwards $a$; if $s = 0$ it forwards $b$. In software verification this is called `ite` (*if-then-else*).
* **Directed Acyclic Graph (DAG):** a network of nodes connected by arrows with no closed path returning to the same node—precisely the topology of a combinational circuit or the dataflow of loop-free code.
* **SSA Form (Static Single Assignment):** a classic compiler technique where **every variable is assigned at most once**. If the code overwrites `y` twice, we create versions `y_1` and `y_2`, eliminating state mutation and allowing C/Rust code to be translated directly into logical equations.
* **Bit-blasting:** the technique of expanding operations on $k$-bit integers (such as `uint8` or `int32`) into $k$ Boolean wires connected by individual logic gates [4, 25].
* **Framing (State Preservation):** the rule requiring us to explicitly copy `x_new = x_old` along `if/else` paths that do not modify `x`.

---

## 1. Step by Step: From *Half-Adder* to *Full-Adder*

To add two bits in hardware, we start with the **Half-Adder**, which adds two bits $a$ and $b$ and produces two output wires: the sum bit $s$ and the carry bit $c$.

### Half-Adder Truth Table and Gates

| $a$ | $b$ | Binary sum ($a + b$) | Carry bit ($c = a \land b$) | Sum bit ($s = a \oplus b$) |
| :-: | :-: | :---: | :-: | :-: |
| `0` | `0` | `00` (0) | `0` | `0` |
| `0` | `1` | `01` (1) | `0` | `1` |
| `1` | `0` | `01` (1) | `0` | `1` |
| `1` | `1` | `10` (2) | `1` | `0` |

Notice how binary arithmetic becomes pure Boolean logic:
* $s \leftrightarrow (a \oplus b)$ — **How to read this in plain English:** "The sum bit $s$ equals 1 if and only if $a$ and $b$ differ (one `1` and one `0`)."
* $c \leftrightarrow (a \land b)$ — **How to read this in plain English:** "The carry bit $c$ equals 1 if and only if both $a$ and $b$ equal 1."

### Chaining a Full-Adder (Gate by Gate and Complete Table)

When adding multi-bit numbers (such as a 2-bit or 64-bit adder), each bit column must add $a$, $b$, **and** the carry coming from the previous column ($c_{\text{in}}$). We wire **two Half-Adders** and one `OR` gate:

```mermaid
flowchart LR
    A["Input a"] --> XOR1["XOR 1"]
    B["Input b"] --> XOR1
    XOR1 -->|"wire s1 = a ⊕ b"| XOR2["XOR 2"]
    Cin["Input c_in"] --> XOR2
    XOR2 --> Sum["Output sum"]
    A --> AND1["AND 1"]
    B --> AND1
    Cin --> AND2["AND 2"]
    XOR1 --> AND2
    AND1 -->|"wire g1 = a ∧ b"| OR1["OR 1"]
    AND2 -->|"wire g2 = s1 ∧ c_in"| OR1
    OR1 --> Cout["Output c_out"]
```

Inspect all 8 possible combinations in the Full-Adder truth table, tracking the internal wires ($s_1, g_1, g_2$):

| $a$ | $b$ | $c_{\text{in}}$ | $s_1 = a \oplus b$ | $g_1 = a \land b$ | $g_2 = s_1 \land c_{\text{in}}$ | $\text{sum} = s_1 \oplus c_{\text{in}}$ | $c_{\text{out}} = g_1 \lor g_2$ | Sum $a+b+c_{\text{in}}$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `0` | `0` | `0` | `0` | `0` | `0` | **`0`** | **`0`** | `00` (0) |
| `0` | `0` | `1` | `0` | `0` | `0` | **`1`** | **`0`** | `01` (1) |
| `0` | `1` | `0` | `1` | `0` | `0` | **`1`** | **`0`** | `01` (1) |
| `0` | `1` | `1` | `1` | `0` | `1` | **`0`** | **`1`** | `10` (2) |
| `1` | `0` | `0` | `1` | `0` | `0` | **`1`** | **`0`** | `01` (1) |
| `1` | `0` | `1` | `1` | `0` | `1` | **`0`** | **`1`** | `10` (2) |
| `1` | `1` | `0` | `0` | `1` | `0` | **`0`** | **`1`** | `10` (2) |
| `1` | `1` | `1` | `0` | `1` | `0` | **`1`** | **`1`** | `11` (3) |

All 5 relational equations of the circuit form a single logical conjunction $\Phi_{\text{FA}}$:

$$\Phi_{\text{FA}} \triangleq \big(s_1 \leftrightarrow (a \oplus b)\big) \land \big(\text{sum} \leftrightarrow (s_1 \oplus c_{\text{in}})\big) \land \big(g_1 \leftrightarrow (a \land b)\big) \land \big(g_2 \leftrightarrow (s_1 \land c_{\text{in}})\big) \land \big(c_{\text{out}} \leftrightarrow (g_1 \lor g_2)\big)$$

**How to read this in plain English:** "An assignment of values to the wires $(a, b, c_{\text{in}}, s_1, g_1, g_2, \text{sum}, c_{\text{out}})$ is physically possible in this circuit only if it satisfies all 5 gate constraints simultaneously."

### Inverting the Circuit (Property vs. Counterexample)
Instead of tracing backward by hand, we can ask the logic engine:
$$\Phi_{\text{FA}} \land (a = 1) \land (\text{sum} = 0) \land (c_{\text{out}} = 0)$$
This query asks: *"does there exist any input with $a = 1$ that makes the total sum equal `00` (zero)?"*
* By constraint $c_{\text{out}} = 0$ on gate `OR 1`, we get $g_1 = 0$ and $g_2 = 0$.
* Since $a = 1$ and $g_1 = (a \land b) = 0$, we are forced to have $b = 0$.
* Hence $s_1 = (1 \oplus 0) = 1$.
* But $g_2 = (s_1 \land c_{\text{in}}) = 0$ with $s_1 = 1$ forces $c_{\text{in}} = 0$.
* Then $\text{sum} = (s_1 \oplus c_{\text{in}}) = (1 \oplus 0) = 1$, which **contradicts** $\text{sum} = 0$!
Thus the formula is **UNSAT**—mathematically proving it is impossible to add 1 with non-negative bits and obtain 0 [4].

### Extra Example: 2-Bit Equality Comparator (Step by Step)
How do we check in hardware whether two 2-bit numbers $A = (a_1, a_0)$ and $B = (b_1, b_0)$ are identical?
* Two bits $x$ and $y$ are equal if and only if $\neg(x \oplus y)$ (**XNOR** gate, i.e., $(x \leftrightarrow y)$).
* Thus, for 2 bits, we construct the auxiliary wires:
  $$e_0 \leftrightarrow \neg(a_0 \oplus b_0), \qquad e_1 \leftrightarrow \neg(a_1 \oplus b_1), \qquad \text{eq} \leftrightarrow (e_0 \land e_1)$$
* **Test 1 ($A = 10_2, B = 10_2$):** $a_1=1, a_0=0, b_1=1, b_0=0 \implies e_0 = \neg(0 \oplus 0) = 1$, $e_1 = \neg(1 \oplus 1) = 1$, $\text{eq} = 1 \land 1 = \mathbf{1}$.
* **Test 2 ($A = 10_2, B = 11_2$):** $a_0=0, b_0=1 \implies e_0 = \neg(0 \oplus 1) = 0$, $\text{eq} = 0 \land 1 = \mathbf{0}$.
* This exact same pattern scales to 64-bit comparators in real CPUs using $3 \times 64$ basic gates!
* **Tseitin clause count:** expanding via Module 01's table, each `XOR` gate yields 4 clauses, each `NOT` yields 2 clauses, and the final `AND` gate yields 3 clauses—so the entire 2-bit comparator fits in just $2 \times (4 + 2) + 3 = \mathbf{15\text{ clauses}}$, with zero exponential blowup!

### Why Does "Inverting the Circuit" Work on Real Circuits?
Notice a counterintuitive property of propositional logic: when we write $\Phi_{\text{FA}}$ and fix $c_{\text{out}} = 1, \text{sum} = 0$, there is no "execution loop" running left to right. Every clause is a simultaneous constraint. This means the exact same DIMACS CNF file serves **three different tasks** simply by changing the root unit clauses:
1. **Simulation:** fix inputs $(a, b, c_{\text{in}})$ $\to$ the solver deduces $(c_{\text{out}}, \text{sum})$.
2. **Bug Finding (Inversion):** fix a forbidden output $\to$ the solver discovers whether any input can cause it.
3. **Equivalence Checking:** wire two different circuits to the same inputs $A, B$ and add $\text{output}_1 \neq \text{output}_2$ $\to$ if **UNSAT**, the circuits are 100% equivalent!

---

## 2. Control Flow in Software (SSA Encoding with `ite`)

The same reasoning works for imperative programs without unbounded loops [4]. Consider this C snippet over Boolean variables (`0` or `1`):

```c
// Version 1 (with a subtle bug!)
bool y;
if (cond) {
    y = a && b;
} else {
    y = a || b;
}
assert(y || !a);
```

In C, variable `y` is mutated across two different branches. To convert this into logic (where values are immutable), we translate it to **SSA (Static Single Assignment)**, giving a fresh name to each write and merging the two paths with an `ite(cond, r1, r2)` multiplexer:

```mermaid
flowchart TD
    In["Inputs: cond, a, b"] --> Branch{"cond == true?"}
    Branch -->|"Yes (then)"| Y1["y1 ↔ (a ∧ b)"]
    Branch -->|"No (else)"| Y2["y2 ↔ (a ∨ b)"]
    Y1 --> Merge["y_final ↔ ite(cond, y1, y2)"]
    Y2 --> Merge
    Merge --> Assert["assert(y_final ∨ ¬a)"]
```

$$\text{ite}(s, x, y) \triangleq (s \land x) \lor (\neg s \land y)$$

**How to read this in plain English:** "If selector $s$ is true, the value of `ite` is $x$; otherwise ($s$ is false), the value is $y$."

Applying this to the C code above gives the program equations $S_{\text{prog}}$:
1. $y_1 \leftrightarrow (a \land b)$ *(value of `y` in the `then` branch)*
2. $y_2 \leftrightarrow (a \lor b)$ *(value of `y` in the `else` branch)*
3. $y_{\text{final}} \leftrightarrow \text{ite}(\text{cond}, y_1, y_2)$ *(final value after `if/else`)*

And the property required by `assert` is $P \triangleq (y_{\text{final}} \lor \neg a)$, whose negation is $\neg P \equiv (\neg y_{\text{final}} \land a)$.

### SAT Case (Finding the Counterexample Step by Step)
We want to know if there exists any input $(\text{cond}, a, b)$ where $S_{\text{prog}} \land \neg P$ is true:
1. To satisfy $\neg P = (\neg y_{\text{final}} \land a)$, the verifier must choose **$a = 1$** and **$y_{\text{final}} = 0$**.
2. With $a = 1$, we evaluate the `else` branch: $y_2 = (1 \lor b) = \mathbf{1}$.
3. Since $y_{\text{final}}$ must be `0`, selector `cond` **cannot** pick $y_2$ (which is `1`). Thus $\text{cond}$ must be **`1`**, picking $y_1$!
4. For $y_{\text{final}} = y_1 = 0$ with $a = 1$, equation $y_1 \leftrightarrow (1 \land b)$ forces **$b = 0$**.

Therefore, $S_{\text{prog}} \land \neg P$ is **SAT**, and the unique returned model is **$(\text{cond}=1, a=1, b=0)$**: the exact test case that blows up the `assert` in production!

### UNSAT Case (Proving Correctness After the Fix)
Suppose the developer fixes the bug by changing `y = a && b` to `y = a`. Now we test $S_{\text{fixed}} \land \neg P$:
1. We have $y_1 \leftrightarrow a$ and $y_2 \leftrightarrow (a \lor b)$.
2. To satisfy $\neg P = (\neg y_{\text{final}} \land a)$, we again need **$a = 1$** and **$y_{\text{final}} = 0$**.
3. However, with $a = 1$, we have **$y_1 = 1$** and **$y_2 = (1 \lor b) = 1$**!
4. Regardless of whether `cond` is `0` or `1`, $\text{ite}(\text{cond}, 1, 1)$ is always **`1`**, contradicting $y_{\text{final}} = 0$!

There is **no** combination among the 8 possible inputs that satisfies $S_{\text{fixed}} \land \neg P$. The answer is **UNSAT**, mathematically proving the `assert` never fails [1, 4].

---

## 3. Verification in Python: 2-Bit Adder and Fault Injection

To make concrete how multi-bit adders are modeled as combinational circuits, inspect the exhaustive Python checker below: it models a 2-bit adder (*Half-Adder* on bit 0 + *Full-Adder* on bit 1), proves commutativity $\text{add}(A, B) = \text{add}(B, A)$ across all 16 inputs, and exposes the counterexample when a gate is replaced with a defect:

```python
def full_adder(a: int, b: int, cin: int, buggy_xor: bool = False) -> tuple[int, int]:
    s1 = (a | b) if buggy_xor else (a ^ b)   # Defect: OR instead of XOR!
    sum_bit = s1 ^ cin
    cout = (a & b) | (s1 & cin)
    return sum_bit, cout

def add_2bit(a: tuple[int, int], b: tuple[int, int], buggy: bool = False) -> tuple[int, int, int]:
    # a = (a1, a0), b = (b1, b0) -> returns (cout, s1, s0)
    s0, c0 = a[0] ^ b[0], a[0] & b[0]               # Half-Adder on least significant bit
    s1, cout = full_adder(a[1], b[1], c0, buggy)    # Full-Adder on bit 1
    return cout, s1, s0

def check_commutativity(buggy: bool) -> None:
    for bits in range(16):
        a = ((bits >> 3) & 1, (bits >> 2) & 1)
        b = ((bits >> 1) & 1, bits & 1)
        if add_2bit(a, b, buggy=False) != add_2bit(b, a, buggy=buggy):
            print(f"SAT (bug={buggy}) -> Counterexample: A={a}, B={b}!")
            return
    print(f"UNSAT (bug={buggy}) -> Commutativity proved for all 16 pairs!")

if __name__ == "__main__":
    check_commutativity(buggy=False)
    check_commutativity(buggy=True)
```

---

## 4. Classic Pitfalls in Boolean Modeling

1. **Forgetting *framing* in `else` branches:** consider the code:
   ```c
   if (cond) { x = true; }
   assert(x || !cond);
   ```
   There is no `else` block here. Compare the **wrong** translation (without framing) to the **correct** one:
   * **Wrong (missing `x_else ↔ x_0`):** we emit $x_1 \leftrightarrow \top$ and $x_{\text{final}} \leftrightarrow \text{ite}(\text{cond}, x_1, x_2)$ and test $S \land \neg(x_{\text{final}} \lor \neg \text{cond})$. The engine tries to satisfy $\neg x_{\text{final}} \land \text{cond}$: if `cond = 1`, `ite` selects $x_1 = 1$, so this particular snippet still returns UNSAT—**but** if the `assert` were `assert(x || !x_initial)` (requiring that `x` only changes inside the `if`), the verifier would pick `cond = 0, x_0 = 1, x_2 = 0`, producing an **impossible false alarm** because `x_2` was left unconstrained!
   * **Correct (with framing):** we explicitly add the copy equation $x_2 \leftrightarrow x_0$ ("in the `else` branch, `x` keeps its initial value $x_0$"). Now `x_2` can never diverge from `x_0`.

2. ***Bit-blasting* blowup on multiplication:** modeling 2- to 32-bit adders and comparators in pure propositional logic works well, but multiplying two 64-bit integers creates thousands of entangled `AND`/`XOR` gates (where SAT suffers exponentially). That is why in **Phase 2**, we combine SAT with algebraic machine-word theories via **SMT** [1, 25].
3. **Unbounded loops (`while` loops):** combinational gates and SSA handle only DAGs (no cycles). To model loops or sequential circuits with memory, we must unroll the code for $k$ steps (*Bounded Model Checking*) or prove invariants by induction [1, 4].

### Summary Table: Hardware / C $\leftrightarrow$ Propositional Logic

| Hardware or Code Construct | Propositional Logic Equivalent |
| :--- | :--- |
| 1-bit wire / SSA Boolean variable `v_k` | Propositional atom $v_k \in \mathcal{P}$ |
| `AND` / `OR` / `NOT` / `XOR` gate | Relational constraint $z \leftrightarrow (x \land y)$, etc. |
| `if (c) { y = A; } else { y = B; }` | $y_1 \leftrightarrow A,\; y_2 \leftrightarrow B,\; y_{\text{f}} \leftrightarrow (c \land y_1) \lor (\neg c \land y_2)$ |
| `if (c) { x = A; }` *(no `else`)* | $x_1 \leftrightarrow A,\; x_2 \leftrightarrow x_0,\; x_{\text{f}} \leftrightarrow \text{ite}(c, x_1, x_2)$ |
| `assert(P)` at end of block | Check whether $(\text{System} \land \neg P)$ is **UNSAT** |

---

## Lab Guide

1. **2-Bit Equality Comparator:** Model two 2-bit numbers $A = (a_1, a_0)$ and $B = (b_1, b_0)$. Output `eq` must equal `1` if and only if $\neg(a_1 \oplus b_1) \land \neg(a_0 \oplus b_0)$. Translate to Tseitin using `TseitinEncoder` from Module 01.
2. **2-Bit Adder in Tseitin:** Convert the `add_2bit` function above into Module 01's propositional AST and generate the `.cnf` file proving that `add(A, B) == add(B, A)` is **UNSAT** when negated [4].
3. **SSA Exercise:** Translate by hand into SSA with `ite` the snippet `if (p) { x = !q; } else { y = p; } assert(x || y);`, explicitly handling framing for both `x` (in `else`) and `y` (in `if`), and determine manually whether the `assert` can fail.

---

## References

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[4]** John Harrison — *Formal verification* (University of Cambridge).
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis*.
