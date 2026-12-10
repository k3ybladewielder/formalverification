# 03 — Direct Code BMC: CBMC, JBMC & Kani

[Stage 09 Index](./README.md) | [Previous: 02 — Bounded Model Checking (BMC) & k-Induction](./02-bounded-model-checking-and-k-induction.md) | [Next: 04 — Apalache (Symbolic TLA+) & RTL Frontier with SymbiYosys](./04-apalache-and-symbiyosys.md)

---

Verifying a mathematical model in TLA+ or NuSMV proves the *design* is right, yet always leaves a nagging question: *"What about the actual C, Java, or Rust code going into production—does it have a pointer error, integer overflow, or out-of-bounds array access?"* A single 16-bit *integer overflow* in a C network packet parser can open a critical remote-code-execution vulnerability even when the high-level protocol is flawless!

Modern code-level verification tools—**CBMC** (for C/C++), **JBMC** (for Java), and **Kani** (for Rust)—bridge that gap by applying **Bounded Model Checking (BMC)** directly to compiled code [5]. Instead of forcing you to rewrite the program in another language, they convert your code into **bit-exact** logical equations and use SAT/SMT solvers to check **all** possible inputs at once [5].

---

## Concepts and Terminology

### 1. How Imperative Code Turns into SAT/SMT Formulas (From Scratch)
* **Control-Flow Graph (CFG / GOTO-program):** CBMC's first step translates C code (`if`, `for`, `while`, function calls) into a simple graph of basic blocks and `GOTO` jumps, automatically inserting hidden checks before every risky operation (such as `assert(idx < len)` before reading `buf[idx]`) [5].
* **Loop Unwinding (`--unwind N`):** SAT/SMT solvers require **cycle-free** formulas. Therefore, a `for` or `while` loop is duplicated sequentially up to $N$ times (`if (cond) { body; if (cond) { body; ... } }`) [5].
* **Unwinding Assertions (`--unwinding-assertions`):** A critical check inserted *after* the $N$-th copy of a loop asking: *"Is the loop condition still true on iteration $N+1$?"* If yes, it **explicitly fails**, warning that `--unwind N` was too small! Without this flag, CBMC silently truncates the path and can mislead you!
* **Static Single Assignment (SSA) Form:** In a C program, the same variable `x` gets reassigned multiple times (`x = x + 1; x = x * 2;`). In mathematics, `x = x + 1` is impossible! **SSA** form solves this by creating a fresh numbered version on every write: `x_1 = x_0 + 1; x_2 = x_1 * 2;`. Everything now becomes pure algebraic logic [5].
* **Bit-Accurate Encoding and *Bit-Blasting*:** In C/Rust, a `uint16_t` is not an infinite mathematical integer ($\mathbb{Z}$): `65535 + 1` wraps around to **`0`**! CBMC models each variable as an exact 8-, 16-, 32-, or 64-bit *bit-vector*, lowering additions, shifts, and two's complement into Boolean gates for the SAT solver (*bit-blasting*) [5].

### 2. The CProver and Rust Ecosystem
* **CBMC (*C Bounded Model Checker*):** Industrial C/C++ checker with built-in checks for array bounds (`--bounds-check`), pointers (`--pointer-check`), signed/unsigned overflows (`--signed-overflow-check`, `--unsigned-overflow-check`), division by zero, and memory leaks [5].
* **JBMC (*Java Bounded Model Checker*):** Applies the same CProver engine to JVM *bytecode* to catch `NullPointerException`, `ArrayIndexOutOfBoundsException`, and Java assertion failures [5].
* **Kani (AWS / Rust):** Compiles Rust code to the `rustc` **MIR** intermediate representation and lowers it to the CBMC backend, proving absence of `panic!`, overflows, and undefined behavior inside `unsafe` blocks [5].

---

## 1. Step by Step: From C Code to SSA and SAT Formula

See how 4 lines of C with a conditional branch turn into SSA equations inside CBMC:

```c
int x = nondet_int();
if (x > 0) {
    x = x - 1;
}
assert(x >= 0);
```

1. **SSA Renaming (with guard variable `cond_1`):**
   * `x_0 = nondet` (free symbolic input: represents all $2^{32}$ `int32` integers at once!)
   * `cond_1 = (x_0 > 0)`
   * `x_1 = x_0 - 1`
   * `x_2 = cond_1 ? x_1 : x_0` *($\phi$-function / multiplexer merging both `if` branches!)*
2. **Assertion Negation for SAT ($\text{Program} \land \neg \text{Assert}$):**
   $$\Phi \equiv (\text{cond}_1 \leftrightarrow (x_0 > 0)) \land (x_1 = x_0 - 1) \land (x_2 = \text{ite}(\text{cond}_1, x_1, x_0)) \land \neg(x_2 \ge 0)$$
   * *SAT/SMT outcome:* **SAT!** The solver returns `x_0 = -1` (since `cond_1 = false`, `x_2 = -1`, violating `x_2 >= 0`)! If we add `__CPROVER_assume(x >= 0);` at the start, $\Phi$ turns **UNSAT** (`VERIFICATION SUCCESSFUL`) for **all** $2^{31}$ non-negative integers in milliseconds!

```mermaid
flowchart LR
    C["C Code + assume / assert"] -->|"Front-end"| CFG["GOTO-Program + Implicit Checks"]
    CFG -->|"--unwind N (+ --unwinding-assertions)"| UNW["Unrolled Acyclic Graph"]
    UNW -->|"Static Single Assignment (x_0, x_1...)"| SSA["SSA Equations (C ∧ ¬P)"]
    SSA -->|"Bit-Vectors / Bit-Blasting"| SAT["SAT / SMT Solver"]
    SAT -->|"SAT"| CE["Concrete Counterexample (Values + Line by Line)"]
    SAT -->|"UNSAT"| OK["VERIFICATION SUCCESSFUL"]
```

---

## 2. The Real Danger of Deceptive `--unwind` vs. `--unwinding-assertions`

Before testing a real parser, see CBMC's most dangerous pitfall on a 10-line C program:

```c
/* loop_trap.c — Bug hidden on iteration 4! */
#include <assert.h>

int main(void) {
    int sum = 0;
    for (int i = 0; i < 5; i++) {
        sum += i;
        if (i == 4) {
            assert(0); /* REAL BUG on iteration i = 4! */
        }
    }
    return 0;
}
```

Run **without** `--unwinding-assertions` using a small bound `--unwind 3`:
```bash
cbmc loop_trap.c --unwind 3
```
**Deceptive CBMC output:**
```text
** Results:
[main.assertion.1] line 9 assertion 0: SUCCESS

** 0 of 1 failed (1 iterations)
VERIFICATION SUCCESSFUL
```
**Why did it say `VERIFICATION SUCCESSFUL` despite an obvious `assert(0)`?!** Because with `--unwind 3`, CBMC unrolled only `i = 0, 1, 2`. Upon reaching `i = 3 < 5`, with no loop copies left and `--unwinding-assertions` disabled, CBMC silently inserted `assume(false)` for any path beyond the 3rd iteration—**chopping off and hiding the bug at `i = 4`**!

Now run **with `--unwinding-assertions`**:
```bash
cbmc loop_trap.c --unwind 3 --unwinding-assertions
```
**Safe CBMC output:**
```text
** Results:
[main.assertion.1] line 9 assertion 0: SUCCESS
[main.unwind.0] line 6 unwinding assertion loop 0: FAILURE

VERIFICATION FAILED
```
The unwinding assertion **failed immediately**, warning that `--unwind 3` was too small! Increasing to `--unwind 6 --unwinding-assertions` lets the loop terminate naturally before the bound and exposes the real bug `[main.assertion.1] ... FAILURE`!

---

## 3. Real CBMC Example: Packet Parser with *Integer Overflow* and *Out-of-Bounds*

```c
/* packet_parser.c */
#include <stdint.h>
#include <stddef.h>

uint16_t nondet_uint16(void);
uint8_t  nondet_uint8(void);
void __CPROVER_assume(int cond);

#define MAX_BUF 16

int parse_packet(const uint8_t *buf, size_t len) {
    if (len < 4) return -1;

    /* Reads big-endian payload_len (first 2 bytes) */
    uint16_t payload_len = ((uint16_t)buf[0] << 8) | buf[1];
    uint16_t header_len  = 4;

    /* SUBTLE BUG: In uint16_t, if payload_len = 65532 (0xFFFC),
       65532 + 4 wraps around to 0! */
    uint16_t total_len = payload_len + header_len;

    if (total_len > len) return -1; /* Passes because 0 <= len! */

    uint32_t checksum = 0;
    for (size_t i = 0; i < payload_len; i++) {
        checksum += buf[header_len + i]; /* Reads far past MAX_BUF! */
    }
    return (int)checksum;
}

int main(void) {
    uint8_t buf[MAX_BUF];
    size_t len = nondet_uint8();
    __CPROVER_assume(len <= MAX_BUF);

    for (size_t i = 0; i < MAX_BUF; i++) {
        buf[i] = nondet_uint8();
    }

    parse_packet(buf, len);
    return 0;
}
```

Running with all checks enabled:
```bash
cbmc packet_parser.c \
  --bounds-check --pointer-check --signed-overflow-check \
  --unsigned-overflow-check --unwind 17 --unwinding-assertions
```
Within seconds CBMC discovers the exact combination manual tests almost never hit:
* `buf[0] = 0xFF, buf[1] = 0xFC` (`payload_len = 65532`), `len = 4`: `65532 + 4` overflows `uint16_t` to `0 <= 4`, failing `--unsigned-overflow-check`, `--bounds-check` on `buf[header_len + i]`, and the loop's *unwinding assertion*!
* **Fix:** replace the unsafe addition with a safe subtraction after checking `len >= header_len`: `if (payload_len > len - header_len) return -1;`—after which CBMC proves `VERIFICATION SUCCESSFUL` for all inputs up to `MAX_BUF`!

---

## 4. Kani (Rust) and JBMC (Java)

Even though Rust guarantees memory safety in safe code, Rust code can still `panic!` (out-of-bounds index, `unwrap()`, or debug overflow) and relies on **`unsafe`** blocks with raw pointers where the compiler trusts the programmer.

**Kani** (maintained by AWS to verify projects such as the Firecracker *hypervisor* and the Rust standard library) lowers Rust **MIR** directly to CBMC's backend [5]:

```rust
// src/lib.rs — Kani Proof Harness with symbolic inputs and unsafe block
#[cfg(kani)]
mod verification {
    unsafe fn read_unaligned_byte(ptr: *const u8, idx: usize) -> u8 {
        *ptr.add(idx)
    }

    #[kani::proof]
    #[kani::unwind(9)]
    fn verify_safe_buffer_read() {
        let len: usize = kani::any();     // Any 64-bit usize!
        kani::assume(len <= 8);           // Restrict to buffer size

        let buf: [u8; 8] = kani::any();   // All 2^64 possible contents
        let idx: usize = kani::any();

        if idx < len {
            let val = unsafe { read_unaligned_byte(buf.as_ptr(), idx) };
            assert!(val == buf[idx]);
        }
    }
}
```

Run with `cargo kani` (in Kani, `#[kani::unwind(N)]` automatically enables *unwinding assertions* by default!). Removing `if idx < len` makes Kani immediately flag the out-of-bounds pointer failure inside the `unsafe` block! Meanwhile, in the JVM ecosystem, **JBMC** reads `.class` or `.jar` files directly and checks runtime exceptions using the exact same GOTO $\to$ SSA $\to$ SAT pipeline [5].

---

## 5. Critical Pitfalls

1. **Running CBMC without `--unwinding-assertions`:** Never trust a CBMC `VERIFICATION SUCCESSFUL` result without `--unwinding-assertions` enabled (unless you have manually proved the loop never exceeds `N` iterations) [5].
2. **Accidentally assuming `false` (`__CPROVER_assume` / `kani::assume`):** Writing `kani::assume(x > 10); kani::assume(x < 5);` makes the set of valid executions **empty**, so every `assert!` passes vacuously! Use `--cover location` in CBMC or `kani::cover!` in Kani to verify that code past your `assume`s is actually reachable.
3. **Bit-Blasting Blowup on Cryptography/Multiplication:** Multiplying two symbolic 64-bit integers or running SHA-256 in SSA emits millions of SAT clauses. Isolate such functions with symbolic stubs when verifying control flow.

---

## 6. Lab Guide (Week 18 — Part 2)

Based on the Week 18 lab guide [5]:

1. **CBMC on C:**
   * Compile and test `loop_trap.c` with `--unwind 3` (both without and with `--unwinding-assertions`) to see in practice the difference between silent truncation and safe failure.
   * Run `packet_parser.c` in CBMC, read the generated counterexample (`buf[0]=255, buf[1]=252`), fix it using `payload_len > len - header_len`, and achieve `VERIFICATION SUCCESSFUL`.
2. **Kani on Rust:**
   * Install Kani (`cargo install --locked kani-verifier && cargo kani setup`).
   * Run `cargo kani` on the harness with `kani::any()` and `unsafe`; then remove the `if idx < len` guard to watch Kani catch the *dereference failure* / *out-of-bounds* in `unsafe` code [5].

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub (CBMC, JBMC, and Kani documentation and ecosystem).

---

## Navigation

* **Top:** [Stage 09 Index](./README.md)
* **Previous:** [02 — Bounded Model Checking (BMC) & k-Induction](./02-bounded-model-checking-and-k-induction.md)
* **Next:** [04 — Apalache (Symbolic TLA+) & RTL Frontier with SymbiYosys](./04-apalache-and-symbiyosys.md)
