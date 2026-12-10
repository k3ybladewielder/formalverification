# 01 — SyGuS Formulation: 2nd-Order Logic & Grammars (CFGs)

[Stage 16 Index](./README.md) | [Next: 02 — CEGIS Inductive Loop & *Solution Fitting*](./02-cegis-and-solution-fitting.md)

---

In Stage 15 we synthesized reactive state machines that run forever. Now we shift focus to **Program Synthesis**: automatically generating mathematical functions, loop invariants, and fast code routines (for instance, `if`-free bit-manipulation tricks) from a declarative specification [7, 54, 60]. Formalized by Rajeev Alur, Armando Solar-Lezama, and colleagues, the **SyGuS (*Syntax-Guided Synthesis*)** paradigm solves a fatal limitation of purely logical synthesis by requiring two ingredients together: **what** the program must do (2nd-order logic) and **how** it may be written (a CFG grammar) [7, 54, 60]. This module explains every piece from scratch.

## Core Concepts & Terminology

### 1. First-Order Logic vs. Second-Order Logic and Theories
* **Verification vs. Program Synthesis:** In verification (e.g., SMT in Stage 3), you have already written function `f(x)` and ask the solver whether any input `x` breaks the rule (*"does this program I wrote satisfy the spec?"*). In synthesis, you **have not written `f`**—you ask the solver: *"generate the body of function `f` so that it satisfies the spec on all possible inputs!"* [7, 60].
* **First-Order Logic ($\exists \vec{x}$ or $\forall \vec{x}$):** Quantifiers range only over data **values** (integers `x = 5`, bit-vectors `0xFF`). That is the standard world of SMT queries [59].
* **Second-Order Logic ($\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$):** The existential quantifier $\exists f$ searches for an **entire unknown function** $f$ (a piece of code or formula!) such that property $P[f, \vec{x}]$ holds for **every** possible value of inputs $\vec{x}$ [7, 54, 60].
* **Background Theory ($T$):** The mathematical universe in which operations are evaluated—for example, `LIA` (*Linear Integer Arithmetic*, integers with `+`, `-`, `<=`), `BV` (*Bit-Vectors*, fixed-width machine integers such as 8, 32, or 64 bits with bitwise operations), `Arrays`, or `Strings` [59, 60].

### 2. Context-Free Grammars (CFGs), *Overfitting*, and SyGuS-IF
* **Context-Free Grammar (CFG $G = (N, \Sigma, R, S)$):** Set of syntactic rules defining which "Lego blocks" (variables, constants, operators such as `+`, `bvand`, `ite`) may be combined to assemble the code of $f$ [7, 60]:
  * $N$: **non-terminal** symbols (categories such as `Start` for integer expressions or `StartBool` for boolean conditions);
  * $\Sigma$: **terminal** symbols (input variables `x`, constants `0`, operators `+`, `bvand`);
  * $R$: production rules (such as `Start -> (+ Start Start)`);
  * $S$: start symbol of the grammar.
* **Generated Language ($L(G)$):** The set of all abstract syntax trees (valid programs) that can be built following the rules of $G$ [7, 60].
* ***Overfitting* (Lookup Table Memorization):** A serious defect that occurs when a synthesizer, guided only by a finite set of test examples and without an adequate syntactic constraint, outputs a giant `if-then-else` cascade memorizing the examples one by one—passing on tests, yet failing badly on unseen inputs (or producing unreadable, slow code) [7, 60].
* **SyGuS-IF (*SyGuS Input Format*):** Standard S-expression format (`.sy` extension, sibling of SMT-LIB v2) used by tools such as **cvc5** via commands `set-logic`, `synth-fun`, `declare-var`, `constraint`, and `check-synth` [59, 60].

---

## 1. The Semantics $\times$ Syntax Duality in SyGuS

Every **SyGuS** problem is defined by three components $\langle T, \psi, G \rangle$ [7, 54, 60]:

1. **What the code must do (Semantic Specification $\psi$):**
   $$\exists f \, \forall \vec{x}. \;\; T \models P[f, \vec{x}]$$
2. **Which building blocks it may use (Syntactic Restriction $G$):**
   $$f \in L(G)$$

Putting both together, the synthesizer must solve:

$$\text{Find } f \in L(G) \quad \text{such that} \quad \forall \vec{x}. \;\; T \models P[f, \vec{x}]$$

**How to read this in plain English:** *"Within background theory $T$ (such as integers or bit-vectors), find a function $f$ built exclusively from the pieces permitted by grammar $G$ such that, for absolutely every possible input $\vec{x}$, property $P[f, \vec{x}]$ holds."* [7, 60]

**Concrete example:** *"Find an expression `f(x)` built only from `x`, `1`, subtraction `-`, and bitwise `&` ($L(G)$) such that, for every 8-bit unsigned integer `x`, `f(x)` returns `0` if and only if `x` is a power of 2 or zero."* (Expected answer: `x & (x - 1)`).

```mermaid
flowchart LR
    Spec["Semantic Spec: exists f forall x . P(f, x)"] --> Synth["SyGuS Engine (cvc5)"]
    Theory["Background Theory T (LIA, BV, Strings)"] --> Synth
    CFG["Syntactic Restriction: CFG Grammar G -> L(G)"] --> Synth
    Synth -->|"Solution found"| Sol["Function f in L(G) Provably Correct"]
    Synth -->|"No tree in L(G) works"| Infeas["Result: infeasible"]
```

---

## 2. Why Without a CFG Grammar the Synthesizer Can Fail or *Overfit*

A beginner often asks: *"If I already wrote the perfect mathematical contract $P[f, \vec{x}]$, why do I also need to provide a grammar $G$? Wouldn't it be enough to let the solver generate any expression in the language?"*

Let us see **step by step** what happens without a restrictive CFG, using the task of synthesizing a *branchless* (no `if` branches) routine to compute `abs(x)` or `max2(x, y)` on 8-bit integers:

1. **Scenario 1 — No operator restriction (unrestricted grammar with `ite` and constants):**
   Suppose the synthesizer works in iterative rounds testing candidates against finite examples (as we will see with CEGIS in Module 02), starting from examples $E = \{(2, 5), (7, 1), (-3, 4)\}$ for `max2(x, y)`.
   * If `ite` and arbitrary constants are unrestricted without structural bounds, a naive learner can generate a **giant lookup table**:
     ```lisp
     (ite (and (= x 2) (= y 5)) 5
       (ite (and (= x 7) (= y 1)) 7
         (ite (and (= x -3) (= y 4)) 4 0)))
     ```
   * That expression passes 100% of current examples, yet suffers from **pure *overfitting***: on any other input `(10, 20)` it is wrong! Worse still, over an 8-bit domain (`BitVec 8`), there are $256 \times 256 = 65{,}536$ pairs—the `ite` tree blows up before capturing the general rule!
2. **Scenario 2 — Hardware/security requirements (*branchless* / *constant-time* code):**
   In cryptography or embedded targets without a hardware multiplier, you **forbid** `ite` (to prevent branch-timing side channels) or forbid multiplication `*`.
   * If the grammar allows `ite`, the solver returns `(ite (bvslt x #x00) (bvneg x) x)`, which **violates** the constant-time requirement!
   * By removing `ite` from grammar $G$ and keeping only arithmetic shift `bvashr`, `bvxor`, and `bvsub`, you **force** the synthesizer to discover the branchless algebraic identity: `(x ^ mask) - mask` where `mask = x >> 31`!

In summary, CFG $G$ plays three vital roles: (1) **expressing real architectural constraints** (permitted instructions), (2) **pruning the search space**, and (3) **forcing algebraic generalization** instead of memorized tables [7, 60].

### Step-by-Step Derivation in a CFG Grammar

To visualize how a grammar $G = (N, \Sigma, R, S)$ generates exactly the set $L(G)$, trace the derivation of `(bvand x (bvneg x))`:
1. Start at start symbol **`Start`**.
2. Apply production `Start -> (bvand Start Start)` $\implies$ **`(bvand Start Start)`**.
3. On the first `Start`, apply terminal rule `Start -> x` $\implies$ **`(bvand x Start)`**.
4. On the second `Start`, apply `Start -> (bvneg Start)` and then `Start -> x` $\implies$ **`(bvand x (bvneg x))`**!

Because the grammar contains neither `ite` nor `bvmul`, it is **syntactically impossible** for the synthesizer to cheat by generating a lookup table or using multiplication!

---

## 3. Complete Anatomy of the SyGuS-IF Standard (`.sy`)

Files in the **SyGuS-IF** standard (`.sy`) use the same parenthesized syntax (*S-expressions*) as SMT-LIB v2 [59, 60]:

* `(set-logic <THEORY>)`: selects the background theory (`LIA`, `BV`, `SLIA`, etc.).
* `(synth-fun <name> (<params>) <return_type> (<non-terminals>) (<CFG_productions>))`: declares the unknown function $f$ and specifies grammar $G$ in full.
* `(declare-var <x> <type>)`: declares universally quantified variables ($\forall \vec{x}$).
* `(constraint <formula>)`: enforces a boolean condition $P[f, \vec{x}]$ that must hold for **every** combination of values of the declared variables.
* `(check-synth)`: triggers synthesis. If successful, prints `(define-fun ...)`; if no tree in $L(G)$ satisfies the constraints, prints `infeasible`.

### Annotated Example 1: `max2.sy` in Linear Arithmetic (`LIA`)

```lisp
; 1. Set background theory: Linear Integer Arithmetic (no variable-variable multiplication)
(set-logic LIA)

; 2. Declare unknown function max2(x, y) -> Int and its CFG grammar G
(synth-fun max2 ((x Int) (y Int)) Int
  ; List of non-terminal symbols N and their sorts:
  ((Start Int) (StartBool Bool))
  ; Production rules R for each non-terminal:
  ((Start Int (x y 0 1
               (+ Start Start)
               (- Start Start)
               (ite StartBool Start Start)))
   (StartBool Bool ((and StartBool StartBool)
                    (or StartBool StartBool)
                    (not StartBool)
                    (<= Start Start)
                    (= Start Start)
                    (>= Start Start)))))

; 3. Declare universally quantified variables (for all integer x, y)
(declare-var x Int)
(declare-var y Int)

; 4. Semantic specification P[max2, x, y]:
;    (a) max2(x, y) is greater than or equal to x
(constraint (>= (max2 x y) x))
;    (b) max2(x, y) is greater than or equal to y
(constraint (>= (max2 x y) y))
;    (c) max2(x, y) must equal one of the two arguments (prevents returning x + y + 100!)
(constraint (or (= (max2 x y) x) (= (max2 x y) y)))

; 5. Invoke the synthesizer
(check-synth)
```

Notice the third constraint: without `(constraint (or (= (max2 x y) x) (= (max2 x y) y)))`, a nonsense function such as `(+ (ite (<= x 0) 0 x) (ite (<= y 0) 0 y))` or `(+ (+ x y) 1)` could satisfy `>= x` and `>= y` for positive integers, yet would not be the maximum! Running `cvc5 --lang=sygus2 max2.sy`, the engine outputs `(define-fun max2 ((x Int) (y Int)) Int (ite (<= x y) y x))` [59].

### Annotated Example 2: *Branchless* Bit-Vector Trick (`isolate_lsb.sy` in `BV`)

A classic use of SyGuS is **superoptimization / *bit-twiddling***: given an 8-bit byte `x` (`(_ BitVec 8)`), we want to **isolate only the least-significant `1` bit** (rightmost `1`) of `x` (returning `#x00` if `x == #x00`). For example, for `x = 0b01011000`, the output must be `0b00001000`—**without using any `ite` or loop**!

```lisp
(set-logic BV)

; Deterministic helper function used only in the spec to check
; whether v has at most 1 set bit: v & (v - 1) == 0
(define-fun is-power-of-two-or-zero ((v (_ BitVec 8))) Bool
  (= (bvand v (bvsub v #x01)) #x00))

; Strictly branchless grammar (no ite!) to guarantee branchless code
(synth-fun isolate-lsb ((x (_ BitVec 8))) (_ BitVec 8)
  ((Start (_ BitVec 8)))
  ((Start (_ BitVec 8) (x #x00 #x01
                        (bvnot Start)
                        (bvneg Start)
                        (bvand Start Start)
                        (bvor Start Start)
                        (bvxor Start Start)
                        (bvadd Start Start)
                        (bvsub Start Start)))))

(declare-var x (_ BitVec 8))

; 1. Zero in -> zero out; non-zero in -> output cannot be zero
(constraint (= (= x #x00) (= (isolate-lsb x) #x00)))
; 2. The set bit in the output must originally be set in x
(constraint (= (bvand (isolate-lsb x) x) (isolate-lsb x)))
; 3. Output has at most 1 set bit
(constraint (is-power-of-two-or-zero (isolate-lsb x)))
; 4. No bit of x further right (lower weight) lies below the isolated bit
(constraint (= (bvand (bvsub (isolate-lsb x) #x01) x) #x00))

(check-synth)
```

Running `cvc5 --lang=sygus2 isolate_lsb.sy`, the synthesizer automatically discovers the classic two's-complement idiom: `(bvand x (bvneg x))` (in C: `x & (-x)`), proved valid for all $2^8 = 256$ possible bit-vectors! [59, 60]

---

## 4. Loop Invariant Synthesis (`synth-inv`)

Beyond functions, **SyGuS-IF** connects directly to **Hoare Logic** (Stage 5) through automatic loop invariant synthesis (`synth-inv` + `inv-constraint`) [59, 60]:
* You supply three predicates: precondition `pre(x)`, loop-body transition relation `trans(x, x')`, and postcondition `post(x)`.
* The synthesizer searches for an invariant $I(x)$ satisfying all three Hoare obligations at once: (1) `pre(x) => I(x)`, (2) `I(x) /\ trans(x, x') => I(x')`, and (3) `I(x) => post(x)`—automating the hardest step of deductive verification!

Consider proving that a countdown starting at $x = 10$ never goes negative upon exiting `while (x > 0) { x--; }`:

```lisp
(set-logic LIA)
(synth-inv inv-loop ((x Int)))

(define-fun pre-f ((x Int)) Bool (= x 10))
(define-fun trans-f ((x Int) (x! Int)) Bool (and (> x 0) (= x! (- x 1))))
(define-fun post-f ((x Int)) Bool (not (and (<= x 0) (< x 0)))) ; i.e., on exit, x == 0 (>= 0)

(inv-constraint inv-loop pre-f trans-f post-f)
(check-synth)
```

The engine automatically checks all 3 conditions on candidate $I(x) \equiv (x \ge 0)$:
1. **Initialization:** $x = 10 \implies 10 \ge 0$ (true!);
2. **Preservation:** $x \ge 0 \land x > 0 \land x' = x - 1 \implies x' \ge 0$ (true!);
3. **Exit Usefulness:** $x \ge 0 \land x \le 0 \implies x = 0$ (true!).

---

### Practical Exercise (Week 31)
1. Modify `isolate_lsb.sy` to synthesize the sibling operation **`clear_lsb(x)`** ("clear the least-significant `1` bit of `x`," whose expected answer is `x & (x - 1)`), testing it with `cvc5 --lang=sygus2`.
2. Remove `ite` from `max2.sy` in `LIA`, keeping only `+`, `-`, `x`, `y`, `0`, `1`, and run `cvc5 --lang=sygus2 max2.sy`: observe the synthesizer return **`infeasible`** because `max2` cannot be represented by a single affine linear function without `ite`!

---

## References

* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[54]** *Program Synthesis (Oregon Programming Languages Summer School Notes)* — [PDF](https://www.cs.uoregon.edu/research/summerschool/summer23/_lectures/Program_Synthesis_notes.pdf)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)
* **[60]** *Search-based Program Synthesis* (Alur et al., CACM 2018) — [PDF](https://www.cis.upenn.edu/~alur/CACM18.pdf)

---

## Navigation

* **Up:** [Stage 16: Program Synthesis & Capstone](./README.md)
* **Next:** [02 — CEGIS Inductive Loop & *Solution Fitting*](./02-cegis-and-solution-fitting.md)
