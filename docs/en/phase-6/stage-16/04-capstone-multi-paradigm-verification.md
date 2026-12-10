# 04 — Final Capstone Project: Multi-Paradigm Verification Pipeline

[Stage 16 Index](./README.md) | [Previous: 03 — cvc5 (SyGuS-IF), Rosette & Formulation Impact (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md)

---

In Week 32, all five major areas studied across the curriculum—**Deductive Methods** (Phase 2), **Model Checking** (Phase 3), **Abstract Interpretation** (Phase 4), **Equivalence Checking** (Phase 5), and **Formal Synthesis** (Phase 6)—converge in a **Final Capstone Project** [41]. No single paradigm proves a real system end to end: *model checkers* verify abstract concurrent protocols, static analyzers eliminate memory defects in real code, equivalence checkers safeguard compilation, and synthesis generates critical routines free of human errors [1, 5, 41]. This guide provides a complete step-by-step architecture to execute the *Capstone*, build your ***Assurance Case*** and **TCB**, and plan your post-Week 32 specialization.

## Core Concepts & Terminology

### 1. Integration, Assurance Case, and Trusted Computing Base (TCB)
* **Multi-Paradigm Verification:** Disciplined chaining of distinct formal tools over the **same critical component**, where the output of one stage (e.g., protocol invariant) informs the contracts of the next stage (e.g., pre/postconditions in C or Rust) [1, 5, 41].
* ***Assurance Case*:** Auditable technical report explicitly linking every claimed critical requirement to the produced formal evidence (files, exact commands, and clean logs), the adopted assumptions (*stubs*, `--unwind` bounds), and the boundaries of the proof [41].
* **Trusted Computing Base (TCB):** The minimal set of components you **must trust without having proved them** within the project—for example, the correctness of the solvers/verifiers themselves (Z3, cvc5, Frama-C), the formal C/Rust memory model, the compiler (when not validated by CompCert or Alive2), the operating system, and the physical hardware [5, 15]. The smaller and more explicit the TCB, the more trustworthy the engineering!

---

## 1. Recommended Targets & Worked Example Architecture (SPSC *Ring Buffer*)

Following the format of advanced capstone projects [41], select **a single tightly scoped critical component**:
1. **Option (a) — SPSC (*Single-Producer Single-Consumer*) *Ring Buffer* or Embedded *Lock-Free* Protocol:** overflow-free modular indices, invariant `count <= CAP`, and absence of *deadlock* / races.
2. **Option (b) — Safe Binary Network Packet Validator / *Parser*:** safe header reading with zero *out-of-bounds* accesses or *integer overflow*.
3. **Option (c) — Safe Data Structure (Fixed-Block Allocator or Balanced Tree):** pointer/*ownership* integrity and capacity preservation.

To make this guide 100% self-contained, we walk through all **4 steps** applied to a concrete instance of Option (a): an **SPSC *Ring Buffer* of power-of-2 capacity (`CAP = 8`)**.

```mermaid
flowchart TD
    Target["Target: SPSC Ring Buffer (CAP = 8) or Packet Validator"] --> S1["Step 1 - Protocol (Phase 3): TLA+ (TLC/Apalache) or UPPAAL"]
    S1 -->|"Invariants and Deadlock-Freedom Proved"| Choice{"Step 2 Language?"}

    Choice -->|"C Track"| C1["Frama-C/Eva + RTE (Zero UB/Overflow)"]
    C1 --> C2["Frama-C/WP (ACSL Functional Correctness)"]
    C2 --> C3["CBMC --unwinding-assertions (Bit-blasting)"]

    Choice -->|"Rust Track"| R1["Kani (Zero panics and unsafe UB)"]
    R1 --> R2["Verus or Creusot (Deductive Functional Proof)"]

    C3 --> S3{"Step 3 - Equivalence or Synthesis"}
    R2 --> S3

    S3 -->|"Equivalence (Phase 5)"| A2["Alive2 (alive-tv): Ptgt <= Psrc in LLVM IR"]
    S3 -->|"Synthesis (Phase 6)"| Syn["cvc5 (SyGuS-IF): Branchless Index Routine"]

    A2 --> S4["Step 4 - Assurance Case and TCB Inventory"]
    Syn --> S4
```

---

## 2. Step-by-Step Guide to the 4 Stages (Example: SPSC *Ring Buffer*)

### Step 1: High-Level Specification in TLA+ (Phase 3)
Before writing C or Rust code, we model pointers `head`, `tail`, and the logical queue `q` in `RingBuffer.tla` to ensure producer and consumer never corrupt queue bounds (`0 <= Len(q) <= CAP`) and never deadlock [5]:

```tla
---- MODULE RingBuffer ----
EXTENDS Integers, Sequences
CONSTANT CAP \* e.g., 8 in RingBuffer.cfg

VARIABLES head, tail, q
vars == <<head, tail, q>>

TypeOK ==
  /\ head \in 0..(CAP - 1)
  /\ tail \in 0..(CAP - 1)
  /\ q \in Seq(0..255)
  /\ Len(q) <= CAP

Init == head = 0 /\ tail = 0 /\ q = <<>>

Push(v) ==
  /\ Len(q) < CAP
  /\ q' = Append(q, v)
  /\ tail' = (tail + 1) % CAP
  /\ head' = head

Pop ==
  /\ Len(q) > 0
  /\ q' = Tail(q)
  /\ head' = (head + 1) % CAP
  /\ tail' = tail

Next == (\E v \in 0..255 : Push(v)) \/ Pop
Spec == Init /\ [][Next]_vars
====
```

In `RingBuffer.cfg`, we check `INVARIANT TypeOK` via **TLC** (`tlc2.TLC RingBuffer.tla`) or **Apalache**, confirming zero violations and no unexpected states. *(If your target involves real-time deadlines with continuous clocks, replace TLA+ with **UPPAAL** [12]).*

---

### Step 2: Code-Level Verification (Phases 2 and 4)

Choose either the **C Track** or the **Rust Track** to implement the component following the Step 1 model:

#### C Track (`ring_buffer.c` with Frama-C/Eva + WP + CBMC)
We write the C structure with **ACSL** contracts mirroring `TypeOK` and `Push`/`Pop`:

```c
#include <stdint.h>
#include <stdbool.h>

#define CAP 8U
#define MASK (CAP - 1U)

typedef struct {
    uint8_t buf[CAP];
    uint32_t head;
    uint32_t tail;
    uint32_t count;
} RingBuffer;

/*@ predicate valid_rb(RingBuffer *rb) =
      \valid(rb) && rb->head < CAP && rb->tail < CAP && rb->count <= CAP;
*/

/*@ requires valid_rb(rb);
    assigns rb->buf[rb->tail], rb->tail, rb->count;
    ensures valid_rb(rb);
    ensures \old(rb->count) == CAP ==> (!\result && rb->count == CAP);
    ensures \old(rb->count) < CAP  ==> (\result && rb->count == \old(rb->count) + 1);
*/
bool rb_push(RingBuffer *rb, uint8_t val) {
    if (rb->count >= CAP) return false;
    rb->buf[rb->tail] = val;
    rb->tail = (rb->tail + 1U) & MASK; // Branchless modular index!
    rb->count++;
    return true;
}
```

We run the three complementary layers of the C Track [5, 11, 35]:
```bash
# 1. Abstract Interpretation (Phase 4): proves absence of RTE (overflow, out-of-bounds, null ptr)
frama-c -rte -eva -eva-slevel 16 ring_buffer.c

# 2. Deductive Methods (Phase 2): proves the ACSL functional contract (valid_rb and exact count)
frama-c -wp -wp-rte ring_buffer.c

# 3. Bit-level Bounded Model Checking (Phase 3): checks test harness with unwinding assertions
cbmc ring_buffer.c --function harness_rb --unwind 16 --unwinding-assertions --bounds-check --unsigned-overflow-check
```

#### Rust Track (`ring_buffer.rs` with Kani + Verus)
If you choose Rust, write a *proof harness* for **Kani** (checking absence of `panic!`, overflow, and UB inside `unsafe` blocks with symbolic inputs `kani::any()`) and prove functional correctness deductively in **Verus** (or **Creusot**) [5]:
```rust
#[cfg(kani)]
#[kani::proof]
fn verify_push_preserves_invariant() {
    let mut rb = RingBuffer { buf: [0; 8], head: kani::any(), tail: kani::any(), count: kani::any() };
    kani::assume(rb.head < 8 && rb.tail < 8 && rb.count <= 8);
    let old_count = rb.count;
    let ok = rb.push(kani::any());
    assert!(rb.head < 8 && rb.tail < 8 && rb.count <= 8);
    assert!((old_count == 8) == !ok);
}
```
Command: `cargo kani --harness verify_push_preserves_invariant` (and `verus ring_buffer.rs` for an unbounded deductive proof).

---

### Step 3: Compiler Equivalence (Phase 5) or Helper Synthesis (Phase 6)

* **Via Equivalence (`alive-tv` / Alive2):** We validate that replacing the expensive modulo operator `% 8` with bitmasking `& 7` in the LLVM IR update of `tail` is an exact refinement ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) without introducing `poison` or `UB` [15, 16]:
  ```llvm
  ; Save as wrap_opt.ll and run: alive-tv wrap_opt.ll
  define i32 @src(i32 %tail) {
    %masked_in = and i32 %tail, 7
    %next = add nuw nsw i32 %masked_in, 1
    %res = urem i32 %next, 8
    ret i32 %res
  }
  define i32 @tgt(i32 %tail) {
    %masked_in = and i32 %tail, 7
    %next = add nuw nsw i32 %masked_in, 1
    %res = and i32 %next, 7
    ret i32 %res
  }
  ```
  Running `alive-tv wrap_opt.ll`, Z3 confirms `Transformation seems to be correct!` ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) [15, 16].
* **Via Synthesis (`cvc5 --lang=sygus2` / Rosette):** Alternatively, we use `cvc5` to **synthesize** the branchless routine `next_idx(idx)` from its relational specification in `BV` (`(=> (bvult idx #x08) (= (next_idx idx) (bvurem (bvadd idx #x01) #x08)))` restricted to `bvadd` and `bvand`), embedding the synthesized expression `(bvand (bvadd idx #x01) #x07)` into the C/Rust code [7, 59]!

---

### Step 4: Complete *Assurance Case* & TCB Template

Document the final project by filling out the four mandatory sections below [15, 41]:

1. **Property $\to$ Formal Evidence Map (What was proved?):**
   * *Capacity invariant (`0 <= count <= 8`) and deadlock-freedom:* Exhaustively proved in the abstract model by **TLC** (`RingBuffer.tla`, $N$ distinct states explored, 0 errors).
   * *Absence of UB / overflows / out-of-bounds array accesses:* Proved in C by **Frama-C/Eva** (`-rte -eva`, 0 alarms) and at the bit level by **CBMC** (`--unwinding-assertions` passed up to 16 operations).
   * *Functional correctness of `rb_push`:* Proved deductively by **Frama-C/WP** (all proof obligations discharged via Alt-Ergo/Z3).
   * *Equivalence `% 8` $\leftrightarrow$ `& 7`:* Proved by **Alive2** (`alive-tv`, valid refinement without `poison`).
2. **Explicit Assumptions and Bounds:**
   * TLA+ model assumes atomic SPSC execution order (no multi-core lock-free memory reordering without C11 memory barriers).
   * CBMC covered sequences of up to `16` operations (`--unwind 16`); Frama-C/WP assumed a valid `rb` pointer in the precondition (`\valid(rb)`).
3. **Abstract Model $\leftrightarrow$ Code Correspondence:**
   * Variable `Len(q)` in `RingBuffer.tla` corresponds directly to `rb->count` in `ring_buffer.c`; actions `Push` and `Pop` correspond to functions `rb_push` and `rb_pop`.
4. **Trusted Computing Base (TCB) Inventory:**
   * Remaining trusted without proof in this project: the final C compiler (`gcc`/`clang` machine codegen outside the snippet checked by Alive2), x86/ARM hardware semantics, the tool binaries themselves (TLC, Frama-C, Alt-Ergo, Z3, CBMC, Alive2), and caller preconditions on `rb_push`.

---

## 3. Post-Week 32 Specialization Tracks

With the *Capstone* complete, the table below guides your next professional or academic step across each of the five pillars [5]:

| Major Area | Typical Automation | Nature of Assurance & Limits | Post-Week 32 Specialization Track |
| :--- | :--- | :--- | :--- |
| **Deductive Methods** | Semi-automatic (*auto-active* / interactive) | Deep functional correctness; requires human invariants, lemmas, or tactics [1] | Verified Rust (**Verus**, **Creusot**, **Aeneas**), *smart contracts* (**Certora**, **Kontrol**), or proofs in **Lean 4** / **Rocq** [5] |
| **Model Checking** | Fully automatic | Exact counterexamples; limited by state-space explosion or bound $k$ in BMC [1] | Distributed systems (**TLA+** + **Apalache**), C/Rust CI/CD verification (**CBMC**, **Kani**, **CPAchecker**) [5] |
| **Abstract Interpretation** | Fully automatic | *Sound* (zero false negatives in model); accepts false positives from overapproximation [2] | Analyzer development over LLVM/OCaml (**Frama-C**, **IKOS**) and advanced relational domains [3] |
| **Equivalence Checking** | Automatic (CEC/Alive2) to interactive (CompCert) | Guarantees behavioral preservation or refinement without needing a full functional spec [4] | Compiler optimizers (**Alive2**), certified compilation (**CompCert**), GPU kernels, and transpilations [15] |
| **Formal Synthesis** | Automatic (spec + grammar/sketch) | Code or controller correct by construction; limited by combinatorial explosion [7] | Data-aware reactive synthesis (**TSL** / **Strix**), *sketching* (**Rosette** / **cvc5**), and oracles for LLM-generated code [5] |

---

## 4. Conferences, Competitions, and the AI Frontier

To stay current with the state of the art after finishing the curriculum [5]:
* **International Conferences:** **CAV** (*Computer Aided Verification*), **TACAS** (*Tools and Algorithms for the Construction and Analysis of Systems*), **FM** (*Formal Methods*), **NFM** (*NASA Formal Methods*), **ITP** (*Interactive Theorem Proving*), **CPP** (*Certified Programs and Proofs*), **CADE** / **SAT**, and **FMCAD** (*Formal Methods in Computer-Aided Design*).
* **Annual Competitions (for benchmarks and leading tools):** **SV-COMP** (software verification), **SMT-COMP** (`Z3`, `cvc5`, `Bitwuzla`), **SAT Competition** (`Kissat`, `CaDiCaL`), **CASC** (`Vampire`, `E Prover`), and **SYNTCOMP** (`Strix`, reactive synthesis).
* **The AI + Symbolic Reasoning Frontier:** Projects like **AlphaProof** in **Lean 4** (neural search filtered by a formal kernel that never accepts an invalid proof) and the use of **formal verification / *translation validation* as a deterministic oracle** for LLM-generated or transpiled code (e.g., C $\to$ Rust validated by Kani/Alive2) show that mastering these five areas is one of the most durable skills in safety-critical computing today [5, 15, 23].

---

## References

* **[1]** *IA159 Formal Verification Methods - Introduction* — IS MUNI — [PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V)
* **[2]** *CS5232: Formal Specification and Design Techniques* (Ilya Sergey) — [Slides PDF](https://ilyasergey.net/CS5232/_static/slides/01-Intro.pdf)
* **[3]** *Theoretical Advances and Emerging Applications in Abstract Interpretation (Dagstuhl Report 23281)* — [PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf)
* **[4]** *Formal verification* (University of Cambridge / John Harrison) — [PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf)
* **[5]** `hohieuai/awesome-formal-verification` — [GitHub](https://github.com/hohieuai/awesome-formal-verification)
* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[11]** *A gentle introduction to C code verification using the Frama-C platform* — [PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf)
* **[12]** *UPPAAL Lec 02 1 Timed Automata* — [YouTube](https://www.youtube.com/watch?v=D2CbYaHjplY)
* **[15]** *Alive2: bounded translation validation for LLVM* — [ResearchGate](https://www.researchgate.net/publication/352535806_Alive2_bounded_translation_validation_for_LLVM)
* **[16]** *Alive2 - LLVM Dev Meeting Slides* (Lopes & Regehr) — [PDF](https://llvm.org/devmtg/2019-10/slides/Lopes-Regehr-Alive2.pdf)
* **[23]** *Lean 4 & Proof Assistants 2026 — mathlib / Rocq* — [Article](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en)
* **[33]** *Book Review: Program Proofs* (K. Rustan M. Leino / Dafny) — [Formal Methods Europe](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/)
* **[35]** *Introduction to C program proof with Frama-C and its WP plugin* (Allan Blanchard) — [PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf)
* **[41]** *CS615: Formal Specification and Verification of Programs* (IIT Bombay) — [Course](https://www.cse.iitb.ac.in/~supratik/courses/cs615/)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)

---

## Navigation

* **Up:** [Stage 16: Program Synthesis & Capstone](./README.md)
* **Previous:** [03 — cvc5 (SyGuS-IF), Rosette & Formulation Impact (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md)
* **Curriculum Completion:** [Complete Syllabus](../../syllabus.md) | [Overview](../../README.md) | [32-Week Schedule](../../schedule.md)
