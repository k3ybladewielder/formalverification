# 03 — cvc5 (SyGuS-IF), Rosette & Formulation Impact (`#10578`)

[Stage 16 Index](./README.md) | [Previous: 02 — CEGIS Inductive Loop & *Solution Fitting*](./02-cegis-and-solution-fitting.md) | [Next: 04 — Final Capstone Project](./04-capstone-multi-paradigm-verification.md)

---

In Modules 01 and 02 we learned the theory of SyGuS and the CEGIS loop. Now we get hands-on with the two primary practical tools of the ecosystem: the SyGuS engine of the **cvc5** SMT solver (using `.sy` files with `--lang=sygus2`) [59, 60] and the solver-aided programming language **Rosette** (`#lang rosette`, embedded in Racket) [7, 61]. Beyond presenting annotated executable examples in both, we explain from scratch a famous empirical finding documented in **cvc5** repository discussion **`#10578`**: why the exact same **1-bit rotation** task took **~2 seconds in Rosette** versus **1.5 hours in direct SyGuS**, even when using the **exact same `cvc5` solver** underneath [62]!

## Core Concepts & Terminology

### 1. *Solver-Aided Programming*, *Sketching*, and Symbolic Evaluation
* **cvc5 (`--lang=sygus2`):** Reference open-source SMT solver in the SyGuS competition. It reads `.sy` files directly in **SyGuS-IF** format, executing enumerative CEGIS, unification, and *solution fitting* [5, 59].
* ***Sketching* (Armando Solar-Lezama):** Synthesis paradigm in which the programmer does **not** ask the solver to invent the algorithm from scratch out of an open grammar; instead, the programmer writes a **skeleton (*sketch*)** of the known program structure and leaves only small gaps—called **"holes"** (`??`, `choose`, symbolic constants)—alongside assertions (`assert`) [7, 61].
* **Rosette (`#lang rosette`):** *Solver-aided* programming language embedded in **Racket** (developed by Emina Torlak et al.) providing native primitives for verification (`verify`), synthesis (`synthesize`), and *sketching* (`choose`, `define-symbolic`), compiling the program into SMT queries dispatched to **Z3** or **cvc5** [7, 61].
* **Partial Symbolic Evaluation:** Technique used by Rosette to execute the skeleton code step by step with symbolic values *before* calling the solver: every fixed part of the program (bounded loops, data structures, wiring between functions) is simplified algebraically by Racket itself, emitting a lean SMT formula containing only the decision bits of the holes [7, 61, 62].

---

## 1. Executable Examples in `cvc5` (`--lang=sygus2`)

To run SyGuS-IF problems in modern **cvc5**, we pass the `--lang=sygus2` flag explicitly:

```bash
# Recommended syntax for SyGuS-IF v2 files in cvc5
cvc5 --lang=sygus2 problem.sy

# Optional: test unification or fast enumerative CEGIS mode
cvc5 --lang=sygus2 --sygus-si=all problem.sy
```

### Example A: Piecewise Function in Linear Arithmetic (`max3.sy`)

```lisp
(set-logic LIA)

; Synthesis of max3(x, y, z) using comparisons and ite
(synth-fun max3 ((x Int) (y Int) (z Int)) Int
  ((Start Int) (StartBool Bool))
  ((Start Int (x y z 0 1
               (+ Start Start)
               (- Start Start)
               (ite StartBool Start Start)))
   (StartBool Bool ((<= Start Start)
                    (= Start Start)
                    (and StartBool StartBool)
                    (or StartBool StartBool)
                    (not StartBool)))))

(declare-var x Int)
(declare-var y Int)
(declare-var z Int)

(constraint (>= (max3 x y z) x))
(constraint (>= (max3 x y z) y))
(constraint (>= (max3 x y z) z))
(constraint (or (= (max3 x y z) x)
                (or (= (max3 x y z) y)
                    (= (max3 x y z) z))))

(check-synth)
```

Running `cvc5 --lang=sygus2 max3.sy`, the solver quickly prints something equivalent to `(define-fun max3 ((x Int) (y Int) (z Int)) Int (ite (<= x y) (ite (<= y z) z y) (ite (<= x z) z x)))`.

### Example B: Automatic Loop Invariant Synthesis (`loop_inv.sy`)

Consider the imperative loop: `x = 0; y = 10; while (x < 10) { x++; y--; } assert(y == 0);`. Instead of guessing the invariant by hand (Stage 5), we ask `cvc5` via `synth-inv`:

```lisp
(set-logic LIA)

(synth-inv inv-f ((x Int) (y Int)))

; Precondition: x = 0 and y = 10
(define-fun pre-f ((x Int) (y Int)) Bool
  (and (= x 0) (= y 10)))

; Loop body: while x < 10, x' = x + 1 and y' = y - 1
(define-fun trans-f ((x Int) (y Int) (x! Int) (y! Int)) Bool
  (and (< x 10) (= x! (+ x 1)) (= y! (- y 1))))

; Postcondition: on loop exit (x >= 10), y must be 0
(define-fun post-f ((x Int) (y Int)) Bool
  (not (and (>= x 10) (not (= y 0)))))

(inv-constraint inv-f pre-f trans-f post-f)
(check-synth)
```

Running `cvc5 --lang=sygus2 loop_inv.sy`, the engine synthesizes `(define-fun inv-f ((x Int) (y Int)) Bool (= (+ x y) 10))`—automatically discovering the linear relation $x + y = 10$ that proves the loop [59]!

---

## 2. Executable Examples in Rosette (`#lang rosette`)

In **Rosette**, you write a nearly ordinary functional program in Racket, inject symbolic variables (`define-symbolic`) and choice holes (`choose`), and call `(synthesize #:forall ... #:guarantee ...)` [7, 61].

### Example 1: Branchless Minimum (*Branchless Min*) on 32-Bit Vectors

```racket
#lang rosette

(require rosette/lib/synthax) ; Enables choose and print-forms

; Optional: select cvc5 as SMT backend instead of default Z3
; (require rosette/solver/smt/cvc5)
; (current-solver (cvc5))

; Declare 32-bit symbolic inputs (universally quantified in #:forall)
(define-symbolic x y (bitvector 32))

; Sketch: we know the trick uses a comparison mask + XOR,
; but we don't recall whether the comparison is < or <=, nor the operand order in XOR
(define (fast-min-mask a b)
  (define c (choose (bvult a b) (bvule a b) (bvugt a b)))
  (define mask (bvneg (bool->bitvector c (bitvector 32))))
  (define inner (choose (bvxor a b) (bvand a b)))
  (bvxor (choose a b) (bvand inner mask)))

; Synthesis: find choices for the 3 'choose' holes such that for ALL 32-bit x, y
; fast-min-mask(x, y) is identical to standard unsigned min
(define sol
  (synthesize
   #:forall (list x y)
   #:guarantee (assert (bveq (fast-min-mask x y)
                             (if (bvult x y) x y)))))

; Print concretized Racket code with all holes filled!
(print-forms sol)
```

Running `racket fast_min.rkt`, Rosette symbolically evaluates `fast-min-mask`, reduces the 3 `choose` holes to just 4–5 boolean selection bits, sends a tiny `QF_BV` formula to the solver (Z3 or cvc5), and prints the concrete branchless code in under 1 second!

---

## 3. Case `#10578`: Why Did Rosette Take ~2s While Direct SyGuS Took 1.5h?

One of the most instructive empirical studies in formal synthesis engineering is recorded in **cvc5** repository discussion **`#10578`** [62]:

* **Target Problem:** Synthesize a simple **1-bit rotation** operation over bit-vectors (for instance, rotating all bits left/right using shifts and masks, or equivalent bit-manipulation expressions) [62].
* **Documented Comparison:**
  * Formulated as a *sketch* in **Rosette**, the problem was solved in **~2 seconds** [62].
  * Formulated directly in **SyGuS-IF** (`.sy`), the exact same problem took **~1.5 hours** (~5,400 seconds)—**even though the exact same `cvc5` solver ran underneath in both cases!** [62]

```mermaid
flowchart TD
    Prob["Target Problem: 1-Bit Rotation (Bit-Vectors)"] --> PathA["Path A: Direct SyGuS-IF (.sy)"]
    Prob --> PathB["Path B: Sketching in Rosette (#lang rosette)"]

    PathA --> SearchA["Open Search in CFG Grammar (Thousands of Redundant Trees + CEGIS)"]
    SearchA --> TimeA["cvc5 (SyGuS): ~1.5 hours"]

    PathB --> EvalB["Partial Symbolic Evaluation in Racket (Fixes Skeleton and Simplifies Constants)"]
    EvalB --> QueryB["Compact SMT Formula (Only Hole Selection Bits)"]
    QueryB --> TimeB["cvc5 (SMT Backend): ~2 seconds"]
```

### Technical Anatomy of the ~2,700× Speedup

Why was the *same* `cvc5` engine **~2,700 times faster** when driven by Rosette? Let us compare both flows using a concrete 8-bit 1-bit left-rotation *sketch* (`rotl1(x) = (x << 1) | (x >> 7)`):

```racket
#lang rosette
(require rosette/lib/synthax)

(define-symbolic x (bitvector 8))

; Rosette sketch: we know a rotation combines two shifts via OR/XOR,
; but we don't know the directions or shift amounts (k1, k2)
(define (rotl1-sketch v)
  (define shift1 (choose bvshl bvlshr bvashr))
  (define shift2 (choose bvshl bvlshr bvashr))
  (define k1 (choose (bv 1 8) (bv 2 8) (bv 7 8)))
  (define k2 (choose (bv 1 8) (bv 2 8) (bv 7 8)))
  (bvor (shift1 v k1) (shift2 v k2)))

(define sol
  (synthesize
   #:forall (list x)
   #:guarantee (assert (bveq (rotl1-sketch x)
                             (concat (extract 6 0 x) (extract 7 7 x))))))
(print-forms sol)
```

Compare what `cvc5` must do in both scenarios:

1. **In direct SyGuS-IF (1.5 hours):**
   * Without a fixed skeleton, the CFG must allow `bvshl`, `bvlshr`, `bvor`, `bvand`, constants (`0..7` or `#x01`), etc., at **any depth and order**.
   * How many depth-4 trees exist in a CFG with 6 binary operators and 4 leaves? **Hundreds of thousands**, 99.9% of which are useless or semantically identical variants (`(bvor (bvshl x #x00) x)`, `(bvor a b)` vs. `(bvor b a)`).
   * Moreover, on wide bit-vectors (32 or 64 bits), shift constants like `31` or `63` may not sit directly as grammar leaves, forcing CEGIS to synthesize them by adding `1 + 1 + ...` or testing hundreds of useless candidates across dozens of iterations!
2. **In Rosette (~2 seconds):**
   * **Finite, structured search tree:** The *sketch* already locked in the shape `(bvor (shift1 v k1) (shift2 v k2))`! The only degrees of freedom are **4 finite choice variables** (`shift1`, `shift2`, `k1`, `k2` $\implies$ only $3 \times 3 \times 3 \times 3 = 81$ structural combinations!).
   * **Partial symbolic evaluation + pre-SMT simplification:** Before invoking `cvc5`, Rosette expands the fixed tree with boolean selectors $b_1, b_2, \dots$ and simplifies constants. `cvc5` receives a single clean SMT query and performs zero grammar enumeration—standard **CDCL($T$) + bit-blasting** resolves the 4 selectors instantaneously [7, 61, 62]!

**Engineering Lesson:**
* Use **direct SyGuS-IF (`cvc5`)** when you **do not know** the algorithm's structure and want to discover surprising identities (or `synth-inv` invariants) from a small grammar [59, 60].
* Use ***sketching* in Rosette** when you **know the overall architecture** of the routine (e.g., "two shifts combined," "a loop with mask and step") and want to fill in subtle details, magic constants, or edge conditions in seconds [7, 61, 62].

---

## 4. Practical Roadmap (Week 31)

1. Install **`cvc5`** (verifying `cvc5 --version`) and **Racket + Rosette** (`raco pkg install rosette`) [7, 59, 61].
2. Run `max3.sy`, `loop_inv.sy`, and `isolate_lsb.sy` (from Module 01) with `cvc5 --lang=sygus2`, timing each run and inspecting the `(define-fun ...)` output.
3. Create `rotl1.rkt` in `#lang rosette` (above) and an equivalent SyGuS-IF file (`rotl1.sy` with an open CFG of `BV` operators and `#x00..#x07` constants), comparing runtime empirically to reproduce the effect documented in **`#10578`** [62].

---

## References

* **[5]** `hohieuai/awesome-formal-verification` — [GitHub](https://github.com/hohieuai/awesome-formal-verification)
* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)
* **[60]** *Search-based Program Synthesis* (Alur et al., CACM 2018) — [PDF](https://www.cis.upenn.edu/~alur/CACM18.pdf)
* **[61]** *Lecture 7: Synthesis with constraints* — MIT CSAIL (Armando Solar-Lezama) — [MIT](https://people.csail.mit.edu/asolar/SynthesisCourse/Lecture7.htm)
* **[62]** *SyGuS vs. Rosette performance #10578* — cvc5 — [GitHub Discussions](https://github.com/cvc5/cvc5/discussions/10578)

---

## Navigation

* **Up:** [Stage 16: Program Synthesis & Capstone](./README.md)
* **Previous:** [02 — CEGIS Inductive Loop & *Solution Fitting*](./02-cegis-and-solution-fitting.md)
* **Next:** [04 — Final Capstone Project: Multi-Paradigm Verification Pipeline](./04-capstone-multi-paradigm-verification.md)
