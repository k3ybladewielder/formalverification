# 04 — Decidability Boundary & Verification Spectrum

[Stage Index](./README.md) | [Previous: 03 — Propositional Resolution Calculus](./03-propositional-resolution.md) | [Next Stage: 02 — FOL and Dependent Types →](../stage-02/README.md)

---

If we already have the Tseitin transformation (Module 01), translation of `if/else` code into logic (Module 02), and a complete resolution calculus (Module 03), every beginner asks the inevitable question: **why isn't there a single magic button in the IDE that analyzes any C, Rust, or Python program, finishes in seconds, and states with 100% certainty "zero bugs" or "there is a bug on line 42"?**

The answer is neither a lack of engineering investment nor a temporary limitation of today's tools. It is an **absolute mathematical barrier** of computation theory, discovered by Alan Turing in 1936 before the first electronic computers even existed [1]. Understanding this boundary is what separates someone who runs formal tools blindly from an engineer who knows which paradigm fits each real-world problem [1, 2, 4].

---

## Concepts & Terminology

* **Decision Problem:** any computational question whose final answer is strictly **"YES"** or **"NO"** (for example: *"is this CNF formula satisfiable?"* or *"does this program enter an infinite loop?"*).
* **Decidability:** a decision problem is **decidable** if there exists an algorithm (Turing machine) that, on **every** possible input, **always terminates** in finite time and returns the right answer (`YES` or `NO`).
* **Undecidability:** a problem is **undecidable** when it is mathematically **impossible** for any algorithm to exist that works on all inputs while always terminating with the correct answer.
* **Semi-Decidability (Recursively Enumerable):** a crucial middle ground! There exists an algorithm that **always terminates** and answers `YES` when the true answer is `YES` (for example: a fuzzer or model checker stepping through executions eventually finds the bug if one exists, or a first-order prover eventually finds a proof if the formula is valid), yet **may run forever** without terminating when the answer is `NO`.
* **Complexity Classes ($P$, $NP$, $\text{co-NP}$, $PSPACE$):** measure the computational cost of problems that *are* decidable:
  * **$P$:** solvable in polynomial time ($O(n^k)$)—considered tractable in theory.
  * **$NP$-complete:** problems where *checking* a candidate solution is fast (polynomial time), but *finding* one seems to require exponential search in the worst case (e.g., SAT).
  * **$\text{co-NP}$-complete:** problems where *refuting* with a counterexample is fast, but proving that *all* cases work (e.g., proving a formula is a tautology or two circuits are equivalent) is exponential in the worst case.
  * **$PSPACE$-complete:** problems that fit in polynomial memory, though they may take exponential time (e.g., checking LTL temporal properties over execution traces).
* **Turing-Complete Language:** a programming language (such as C, Python, Rust, Java) capable of expressing unbounded loops (`while`), arbitrary recursion, and potentially unbounded memory.
* **Non-Trivial Semantic Property:** any question about **what the program does when executed** (not about its syntax, such as "how many lines are in the file?"), and which holds for *some* programs and fails for *others* (e.g., *"returns zero?"*, *"never divides by zero?"*).

---

## 1. The Halting Problem (Diagonalization Proof in Pseudocode)

In 1936, Alan Turing asked a simple question: is it possible to write a function `halts(prog, inp)` that takes the source code of any program `prog` and an `inp`, and always returns `True` if `prog(inp)` eventually halts, or `False` if `prog(inp)` loops forever—**without `halts` itself ever looping forever**?

Think of this as trying to build a **perfect oracle** that never errs and never takes infinite time. Let us prove such an oracle **cannot exist** by crafting a malicious program that forces it to lie (a technique called **diagonalization**):

```python
# Suppose, for contradiction, a genius engineer built the perfect oracle:
# def halts(prog: str, inp: str) -> bool: ...

def paradox(code: str):
    if halts(code, code):      # Asks: does "code" halt when run on itself?
        while True:            # If the oracle says YES -> enter INFINITE LOOP!
            pass
    else:
        return "Halted!"       # If the oracle says NO -> HALT immediately!
```

Now run the fatal test: execute **`paradox(code_of_paradox)`**, passing `paradox`'s own source code as input! Since every valid program has a text representation, this call is completely legal. Witness the inescapable logical paradox:
1. **Case 1:** suppose `paradox(paradox)` **halts**. Because `halts` is perfect, `halts(paradox, paradox)` must return `True`. Entering `if True:`, `paradox` executes `while True: pass` and **loops forever**! Contradiction!
2. **Case 2:** suppose `paradox(paradox)` **loops forever**. Then `halts(paradox, paradox)` must return `False`. Entering `else:`, `paradox` returns `"Halted!"` and **halts**! Contradiction!

Since **both** cases are impossible, our initial assumption was false: **no algorithm `halts(prog, inp)` can exist in any programming language** [1].

### Decidable vs. Semi-Decidable in Practice (Why Bugs Are Found, Yet Proofs Fail)
Notice a fascinating asymmetry that explains half of the tools in industry:
* **Finding a bug (or a proof in FOL) is semi-decidable:** imagine a verifier testing executions of length $1, 2, 3, \dots$ step by step. If the program *has* a reachable bug at step 47, the verifier **will find it and stop**, reporting `"BUG!"`. But if the program *never* has a bug and contains a valid infinite loop (like a web server), this step-by-step search runs forever without ever knowing for sure that step 10 billion won't fail!
* A problem is **decidable** only when termination is guaranteed for **both** `YES` and `NO`.

```text
DECIDABLE Algorithm:
  Input x ---> [ Always runs in finite time ] ---> YES or NO (always halts!)

SEMI-DECIDABLE Algorithm (e.g., hunting a bug in an infinite execution):
  Input x ---> if answer = YES ---> HALTS and returns "YES!"
           \-> if answer = NO  ---> may run FOREVER without answering!
```

---

## 2. From the Halting Problem to Rice's Theorem and Cook–Levin

### Rice's Theorem (1953) — Why *Every* Behavioral Bug Is Undecidable
You might think: *"Fine, I can't always tell if a program halts, but I only want to check whether my C program never divides by zero, or whether two functions compute the same thing!"* **Rice's Theorem** proves that **every** non-trivial semantic question falls into the exact same abyss:

$$\text{Every non-trivial semantic property of Turing-complete programs is undecidable.}$$

**How to read this in plain English:** "Any question about the runtime behavior of an arbitrary program (that isn't trivially 'always yes' or 'always no' for every program in existence) is just as impossible to automate perfectly as the Halting Problem."

**Why? (Reduction 1 — Division by Zero):** If a perfect detector `divides_by_zero(prog)` existed, I could decide whether any program `Q(x)` halts by constructing the mini-program below:
```c
void div_trick(x) {
    Q(x);           // Run Q(x) first (assuming Q does not divide by zero)
    int z = 1 / 0;  // Only reaches this line if Q(x) halts!
}
```
`div_trick` divides by zero **if and only if** `Q(x)` halts! Hence `divides_by_zero(div_trick)` would solve the Halting Problem—impossible [1].

**Why? (Reduction 2 — Function Equivalence):** If `equivalent(P1, P2)` could decide whether two programs compute the same function, it would suffice to compare:
```c
int p1(int x) { Q(x); return 0; }
int p2(int x) { return 0; }
```
`p1` and `p2` are equivalent **if and only if** `Q(x)` always halts! Therefore general program equivalence is also undecidable [1].

### Cook–Levin Theorem (1971) and the Cost of State Explosion
Even when we eliminate infinite memory and unbounded loops—restricting everything to **finite systems** ($n$-bit circuits or loop-free programs)—the problem becomes decidable (in theory we can test all inputs), yet hits a computational complexity wall [1]:

| Complexity Class | Intuitive Meaning | Example in Formal Verification |
| :--- | :--- | :--- |
| **$P$** | Solvable in polynomial time ($n^2, n^3$) | Checking whether a counterexample satisfies a formula; Unit Resolution (BCP); CTL *Model Checking* in explicit graph size. |
| **$NP$-complete** | Checking a solution is in $P$, but finding one seems to require exponential search | Propositional **SAT** (finding an input that triggers a bug in a combinational circuit) [1]. |
| **$\text{co-NP}$-complete** | Refuting with one error is in $P$, but proving *all* cases pass is exponential | Proving a formula is a tautology or that two 64-bit circuits are equivalent. |
| **$PSPACE$-complete** | Fits in polynomial memory, though time may be exponential | **LTL Model Checking** (checking temporal properties over concurrent finite systems) [1]. |

**Practical scale:** a single 64-bit register already has $2^{64} \approx 1.8 \times 10^{19}$ possible states! Enumerating them one by one at 1 billion states per second would take **584 years**. That is why even on decidable finite systems, we need symbolic techniques (SAT, BDDs, SMT) that manipulate huge sets of states without enumerating them individually [1, 4].

---

## 3. The Verification Trilemma and the Five Major Areas

Faced with undecidability (infinite world) and exponential blowup (finite world), it is mathematically **impossible** to build a general software verifier that is simultaneously:
1. **100% Automatic** (always terminates without human guidance),
2. **Sound** (zero false negatives: never lets a real bug escape), and
3. **Complete** (zero false positives: never emits a false alarm).

Each of the **5 major areas** of formal verification chooses a distinct vertex of this trade-off [1, 2, 4]:

```mermaid
flowchart TD
    Problem["General Verification Problem (Undecidable for Arbitrary Software)"]
    Problem -->|"Gives up Full Automation (accepts human guidance)"| Ded["1. Deductive Methods (Dafny / Lean 4 / Rocq / Vampire)"]
    Problem -->|"Gives up Infinity (models finite system or k steps)"| MC["2. Model Checking (TLA+ / SPIN / CBMC / Kani)"]
    Problem -->|"Gives up Completeness (accepts false alarms)"| AI["3. Abstract Interpretation (Frama-C/Eva / Infer / IKOS)"]
    Problem -->|"Compares two versions without full spec"| EQ["4. Equivalence Checking (CEC / Alive2)"]
    Problem -->|"Inverts flow: generates system from rule"| SYN["5. Formal Synthesis (GR(1) / SyGuS)"]
```

| Paradigm | What it sacrifices to overcome the barrier | Resulting strong guarantee | Example tools |
| :--- | :--- | :--- | :--- |
| **Deductive Methods** | Full automation: requires loop invariants, termination measures, or human tactics | Full expressiveness up to infinite systems and metatheory | `Dafny`, `Lean 4`, `Rocq`, `Z3`, `Vampire` |
| **Model Checking (Explicit/BDD)** | Infinite generality: requires a finite model or finite abstraction | Full automation + exact step-by-step counterexample | `TLA+`, `SPIN`, `NuSMV` |
| **Bounded Model Checking (BMC)** | Unbounded proof: verifies only up to depth $k$ | Precise automated hunting of real bugs in C/Rust | `CBMC`, `Kani` |
| **Abstract Interpretation** | Completeness: over-approximates states (accepts false alarms) | Full automation, guaranteed termination, and large-scale soundness | `Frama-C/Eva`, `Infer`, `IKOS` |
| **Equivalence / Synthesis** | Focused scope on comparison (`P1 == P2`) or restricted generation | Validates compiler optimizations or generates correct controllers | `Alive2`, `CompCert`, `Strix` |

### Quick Decision Guide: Which Paradigm to Pick in Real Projects?

```mermaid
flowchart LR
    Start{"Does the system have finite state?"} -->|"Yes (circuit / bounded protocol)"| Fin{"Compare 2 versions or check temporal property?"}
    Fin -->|"Temporal property / deadlock"| UseMC["Use Model Checking (TLA+ / SPIN)"]
    Fin -->|"Compare circuit A vs B"| UseEQ["Use Equivalence Checking (CEC / SAT)"]
    Start -->|"No (software with heap / loops / lists)"| Inf{"Willing to write invariants / proofs?"}
    Inf -->|"Yes (high-assurance critical code)"| UseDed["Use Deductive Methods (Dafny / Lean 4 / Rocq)"]
    Inf -->|"No (500k+ line legacy codebase)"| Leg{"Need zero false negatives or hunt bugs up to k steps?"}
    Leg -->|"Zero false negatives"| UseAI["Use Abstract Interpretation (Frama-C/Eva)"]
    Leg -->|"Hunt concrete bugs up to depth k"| UseBMC["Use BMC (CBMC / Kani)"]
```

---

## 4. Detailed Analysis: The Matrix of 6 Concrete Problems

To lock in this map before Stage 02, study the detailed classification of 6 real-world problems [1, 4]:

| Problem | State Space | Decidable? | Paradigm & Tools |
| :--- | :--- | :--- | :--- |
| **1. Equivalence of two 64-bit combinational adders** | Finite ($2^{128}$ inputs) | **Yes** ($\text{co-NP}$-complete) | Equivalence Checking (CEC via SAT/AIG) |
| **2. Absence of deadlock in a protocol with 3 processes and queues of size 4** | Finite (large, yet bounded) | **Yes** ($PSPACE$) | Explicit/Symbolic *Model Checking* (SPIN / TLA+) |
| **3. Absence of division by zero in 500k lines of embedded C** | Infinite / astronomical | **No** (in general) | Abstract Interpretation (Frama-C/Eva + RTE) |
| **4. Functional correctness of *Merge Sort* for lists of any length** | Infinite ($\mathbb{N}$ / lists) | **No** (in general) | Deductive Methods (Dafny / Lean 4 / Rocq) |
| **5. Out-of-bounds detection in a C parser unrolling loops up to 8 iterations** | Finite (bounded by $k=8$) | **Yes** ($NP$-complete via SAT/SMT) | Software BMC (CBMC / Kani) |
| **6. Termination of every arbitrary C program** | Infinite | **No** (Halting Problem) | Deductive proof with well-founded variant (`decreases`) |

**Detailed justification for each item:**
1. **64-bit adders:** pure combinational circuits (no memory or loops). Inputs total $64 + 64 = 128$ bits, so there are exactly $2^{128}$ inputs. The problem is decidable in principle; because simulating $2^{128}$ cases would take billions of years, CEC tools reduce the comparison to AIG/CNF circuits and prove equivalence structurally or via SAT ($\text{co-NP}$-complete).
2. **Protocol with 3 processes and queues of size 4:** both the process count and buffer capacity (`4`) are fixed finite constants. The complete state graph is finite (though exponential in the number of processes). Thus *Model Checking* explores all reachable states automatically and answers with certainty whether a deadlock exists.
3. **500k lines of embedded C (division by zero):** by Rice's Theorem, deciding division by zero exactly for arbitrary C is undecidable; moreover, annotating manual invariants across 500k lines is infeasible. Abstract Interpretation (Frama-C/Eva) over-approximates numeric intervals (`[min, max]`) automatically: it guarantees zero false negatives (*soundness*) while accepting the need to review occasional false alarms.
4. **Correctness of *Merge Sort* for arbitrary lists:** the domain is infinite (lists of length $0, 1, 2, \dots$ with no cap). A finite model checker would only test lists up to length $k$. Only deductive methods using **structural induction** prove that the output is sorted and preserves all elements for **every** possible length.
5. **C parser up to 8 iterations (Bounded Model Checking):** by cutting all loops at most $k=8$ iterations, every execution has bounded length and bounded memory. The problem becomes finite and decidable again via SSA translation + SAT/SMT (CBMC for C, Kani for Rust), finding real memory bugs with no false positives.
6. **Termination of an arbitrary C program:** literally the Halting Problem! No universal automatic button exists. To prove termination (e.g., in kernel drivers or smart contracts), we use Deductive Methods where the engineer supplies a non-negative integer **variant** (`decreases`) that strictly drops on each loop step.

---

## 5. How Small Scope Changes Shift Decidability

To sharpen your verification engineering intuition, observe how altering **a single detail** in a system's modeling moves a problem between decidable and undecidable:

| Original System (Undecidable) | Practical Restriction Applied | New Status |
| :--- | :--- | :--- |
| C program with unbounded `while` | Fix maximum unrolling of `k = 10` steps (BMC) | **Decidable** (finite via SAT/SMT) |
| Distributed system with infinite queues | Bound each queue to max capacity `4` messages | **Decidable** (finite state graph) |
| Program with mathematical integers ($\mathbb{Z}$) and nonlinear multiplication | Keep only linear addition/subtraction ($\text{LIA}$) or 32-bit bit-vectors | **Decidable** (Presburger arithmetic / bit-vectors) |
| Exact division-by-zero analyzer | Trade exactness for interval over-approximation `[min, max]` | **Always terminates** (but may emit false alarms!) |

### Why Abstract Interpretation Emits False Alarms (Interval Example)
Suppose an automated interval analyzer (`Frama-C/Eva`) evaluates this code without executing all branches separately:
```c
if (x > 0) { y = 1; } else { y = -1; }
int z = 100 / y;   // Is there a division by zero here?
```
In reality, `y` can only be `1` or `-1`—never `0`! However, if the abstract domain tracks only a single contiguous interval `[min, max]` after joining the two `if/else` branches, it merges `{1}` and `{-1}` into the interval **`[-1, 1]`**. Since `0` lies inside `[-1, 1]`, the analyzer raises a **false alarm** warning *"possible division by zero"*! It prefers over-warning (*soundness* = zero hidden bugs) over risking a missed real bug or hanging while trying to solve the Halting Problem [1, 4].

### Practical Summary: What Each Technique Guarantees the Engineer

| If you run... | And the tool says "SAFE / PROVED"... | And the tool says "BUG / ALARM"... |
| :--- | :--- | :--- |
| **Unit Tests / Fuzzing** | Holds only for tested cases (hidden bugs may remain) | Real reproducible bug found! |
| **BMC (CBMC / Kani up to $k$)** | Safe up to $k$ iterations (a bug may lurk at step $k+1$) | Real reproducible bug found! |
| **Finite Model Checking** | 100% safe within the constructed finite model | Exact step-by-step counterexample found! |
| **Abstract Interpretation (Sound)** | **100% free of that error class** (zero false negatives!) | May be a real bug **or** a false alarm from precision loss |
| **Deductive Methods (Dafny / Lean)** | **100% proved for infinite inputs** (provided the spec is right) | Missing an invariant/lemma or there really is a bug in the code |

---

## Lab Guide

1. Re-read the introductory IA159 slides [1] and Cambridge notes [4], writing down the 5 pillars of formal verification.
2. For each of the 6 problems in Section 4's matrix, try to explain without looking at the answer: (a) why the state space is finite or infinite, and (b) which vertex of the trilemma the recommended tool sacrificed.
3. Write a short justification (1 paragraph per tool) explaining why Rice's Theorem does **not** prevent **Frama-C/Eva** (Airbus) or **Dafny** (AWS) from being used successfully in production.
4. Invent 2 additional examples from your own domain (e.g., HTTP protocol, smart contract, or driver) and place each one in the decidability matrix and Section 3's decision tree.

---

## References

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[2]** CS5232: Formal Specification and Design Techniques — Ilya Sergey.
* **[4]** John Harrison — *Formal verification* (University of Cambridge).
