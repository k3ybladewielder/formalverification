# 01 — Aerospace Context & Frama-C/Eva Architecture

[Stage 12 Index](./README.md) | [Previous: Stage 11 — 04: Widening, Narrowing, Partitioning & Under-Approximation ←](../stage-11/04-widening-narrowing-and-underapproximation.md) | [Next: 02 — CLI Workflow, ACSL Stubs, RTE Plugin & Eva Tuning](./02-eva-cli-rte-and-tuning.md)

---

In Stage 11, we analyzed small programs over ideal mathematical integers $\mathbb{Z}$. When an engineer verifies real embedded C code—such as primary flight-control software in civil aviation or aerospace firmware—the analyzer faces a far more hostile environment [4, 11, 48]: variables have fixed bit widths (8, 16, 32, or 64 bits), pointers reference numerical addresses and byte offsets, `struct`s and `union`s share the same bits in RAM, and certain operations trigger **Undefined Behavior (UB)** under the ISO C standard (allowing the compiler to emit unpredictable code).

This module explains from the ground up how Abstract Interpretation theory adapts to the real **C ABI (*Application Binary Interface*)**, contextualizes the industrial history of **Airbus (A380)** and **Astrée** (explicitly noting the documentary gap for that proprietary tool), and dissects the internal architecture of the open-source **Frama-C/Eva** engine [4, 11, 47, 48, 49].

---

## Core Concepts & Terminology

### 1. Real C Semantics, ABI, and Execution Safety

* **C ABI (*Application Binary Interface*) and `-machdep`:**
  The set of binary rules of the target processor and compiler determining how many bytes an `int` occupies (4 bytes on x86_64/ARM32, yet 2 bytes on 16-bit AVR microcontrollers), pointer size (4 or 8 bytes), required memory alignment, and byte ordering (*little-endian* vs. *big-endian*). Because a *sound* C analyzer must model exact overflows and pointer offsets, Frama-C requires knowing the target machine via `-machdep` [11, 48].
* **Runtime Error (RTE / *Undefined Behavior*):**
  An illegal operation under the ISO C standard whose occurrence invalidates any guarantee about the rest of program execution [11, 48]. The 5 primary RTEs checked in static analysis are:
  1. **Division by zero:** `a / b` or `a % b` with `b == 0`.
  2. **Signed integer overflow:** for example, adding `1` to `INT_MAX` (`2147483647` in 32 bits) on a signed `int` (unlike `unsigned int`, which has well-defined modular *wraparound*!).
  3. **Invalid bit-shift:** `x << k` where `k < 0` or `k >= bit_width(x)`.
  4. **Invalid pointer dereference:** reading or writing `*p` when `p == NULL`, points to freed memory, or lies outside an allocated block.
  5. **Out-of-bounds array access:** reading `buf[i]` with `i < 0` or `i >= N`.
* **Astrée (Historical Context and Explicit Documentary Caveat):**
  Commercial static analyzer created at École Normale Supérieure (Cousot, Blanchet, Feret, Mauborgne, Miné, Rival) and renowned for proving **complete absence of RTEs** in the primary flight-control C code of the **Airbus A380** family [4].
  *(Explicit documentary calibration: the sources consulted for this curriculum document the mathematical foundations of Astrée and its aerospace impact, yet contain neither operational manuals nor CLI flags for that proprietary tool [4, 11]. Therefore, all hands-on lab work in this stage uses the open-source equivalent built on the same mathematical foundation: **Frama-C/Eva** [11, 48].)*

### 2. Architecture of Frama-C and the Eva Engine

* **Frama-C (*Framework for Modular Analysis of C programs*):**
  An open-source OCaml platform developed by CEA List. Rather than a monolithic analyzer, it operates as a central kernel that normalizes C code into an intermediate representation called **CIL (*C Intermediate Language*)**, attaches contracts in **ACSL (*ANSI/ISO C Specification Language*)**, and coordinates multiple specialized *plugins* (**RTE**, **Eva**, **WP**) through a shared property status table (*Property Status Consolidation*) [11, 48, 50].
* **Eva (*Evolved Value Analysis*):**
  Frama-C's flagship abstract interpretation *plugin* [11, 47, 48, 49]. It performs a *sound* **forward dataflow** analysis, propagating abstract sets of values and addresses from the entry point (`main` or `-main <fn>`) through every reachable instruction.
* **Context-Sensitive Analysis:**
  When analyzing a function `f(x)` called at two distinct call sites—once with `x = 4` and once with `x = 0`—Eva does **not** merge `4` and `0` into a single global state before analyzing `f`. It analyzes `f` separately for each calling context (with *memoization* to reuse results when the same context recurs) [11, 47].
* **Path-Sensitive Analysis:**
  Across `if/else` branches or loops, Eva can keep multiple separate abstract states in a list (instead of merging them immediately via $\sqcup^\sharp$) up to the budget configured by `-eva-slevel` [11, 49].
* **Automatic Dead-Branch Pruning:**
  If a conditional guard `if (cond)` yields $\bot$ after the *meet* $\sqcap^\sharp$, Eva concludes that the branch is never reached in that context and halts analysis inside it, avoiding false alarms in unreachable code [11, 48].

---

## 1. From Critical Aviation (Airbus A380) to Frama-C/Eva

Why did the aerospace industry adopt abstract interpretation before virtually any other sector? In **Airbus (A380)** flight-control computers, embedded C code—hundreds of thousands of lines generated from synchronous control diagrams (SCADE/Lustre) or written under strict coding rules—exhibits properties highly favorable to static verification [4, 48]:
* **Zero dynamic allocation in flight:** no `malloc`/`free` after initialization (all memory is static and known at compile time).
* **Zero arbitrary recursion:** maximum call-stack depth is fixed.
* **Bounded loops and periodic digital filters:** the program executes a large control sampling loop that reads sensors, applies linear filters/saturations, and drives actuators.

Dynamic testing covers only a drop in the ocean of possible sensor-reading combinations across thousands of flight cycles. **Astrée** combined Intervals, Octagons, specialized linear digital filter domains, clocks, and trace partitioning to prove **complete absence of RTEs** in hundreds of thousands of lines of avionics C (such as on the **Airbus A380**) in a few hours of CPU time, reducing hundreds of potential alarms to zero [4].

The table below summarizes the parallel between the historical predecessor **Astrée** and **Frama-C/Eva**, used in the open hands-on track of this curriculum [4, 11, 48]:

| Dimension | Astrée *(Historical Reference / Proprietary)* | Frama-C/Eva *(Open Curriculum Practice)* |
| :--- | :--- | :--- |
| **Flagship application** | Airbus A340 / A380 primary flight control [4] | Space software, embedded and critical C systems [11, 48] |
| **Mathematical engine** | *Sound* Abstract Interpretation (Cousot, Blanchet, Miné, Rival) | *Sound* Abstract Interpretation (`cvalue`, `ival`, `octagon`, `gauges`) |
| **Specialized domains** | IIR/FIR digital filters, clocks, floating-point arithmetic, and octagons | Intervals+congruences (`ival`), `equality`, `gauges`, `octagon`, `symbolic-locations` |
| **Deductive integration** | Tool focused purely on abstract interpretation | Native integration with **RTE** and SMT prover **WP** over the same CIL AST [50] |
| **Operational documentation** | Proprietary (no manuals/flags in consulted sources) [4] | Open, with reproducible CLI and GUI (`frama-c`, `ivette`) [11, 49] |

**Frama-C/Eva** brings this same engineering into the open-source ecosystem, validated in documented space-software verification studies [11, 48]:

```mermaid
flowchart TD
    Src["Real C Code + Headers + ACSL Contracts"] --> Kernel["Frama-C Kernel: CIL Normalization + Property Table"]
    Kernel --> RTE["RTE Plugin: Injects Explicit Undefined Behavior Asserts"]
    RTE --> Eva["Eva Engine: Context- and Path-Sensitive Forward Analysis"]
    Eva --> Dom1["Base cvalue Domain: Addresses (base, offset) + ival"]
    Eva --> Dom2["Optional Domains: equality, gauges, octagon, symbolic-locations"]
    Eva -->|"Meet with guard = bot"| Prune["Automatic Dead-Code Pruning"]
    Eva -->|"Property Consolidation"| Status{"Valid / Unknown / Invalid"}
    Status -->|"Remaining Unknown"| WP["Deductive WP Plugin (Alt-Ergo / Z3 / cvc5)"]
```

---

## 2. Internal Anatomy of the Eva Engine

### 2.1 Memory Model (`cvalue`), C ABI, and Scalar Values (`ival`)

Before analyzing any pointer, Frama-C must know the binary rules (**C ABI**) of the target platform via `-machdep` [11, 48]. Why does this change verification?
* **Type sizes (`sizeof`):** On a 16-bit microcontroller (`avr_16`), `int` is 2 bytes (`[-32768, 32767]`), so `30000 + 10000` is **`Invalid` (*signed overflow*)**! On `x86_64`, `int` is 4 bytes (`[-2147483648, 2147483647]`), so the same addition is **`Valid`**.
* **Signedness and *Wraparound*:** In standard C, overflowing an `unsigned int` triggers well-defined modular *wraparound* (`0xFFFFFFFFu + 1u == 0u`), whereas overflowing a signed `int` is **Undefined Behavior (UB)**—the compiler assumes it never happens and may even delete safety checks (`if (x + 1 < x)`)!
* ***Endianness* (byte order):** On `x86_64` (*little-endian*), the 32-bit integer `0x12345678` is stored in RAM least-significant byte first (`78 56 34 12`). On a *big-endian* processor (such as certain aerospace PowerPC chips), it is stored as `12 34 56 78`.

To model real C without being fooled by *casts* or pointers, Eva's default **`cvalue`** domain views memory not as "mathematical variables", but as a map from **memory blocks (bases)** indexed by **bit/byte offsets** [11, 47, 48]:

1. **Pointer Representation `(base, offset)`:**
   An abstract pointer is a set of pairs `(base, offset)`, where `base` identifies the memory object (a global variable, local variable, string literal, or `NULL`), and `offset` is the displacement in bytes/bits from the start of that block, stored in the **`ival`** type.
   * **Step-by-step example:** Consider `int buf[10];` (40 bytes on `x86_64`, indices `0..9`, hence byte offsets `0, 4, 8, ..., 36`).
     If an index `i` lies in `[0, 9]`, the pointer `p = &buf[0] + i` in C advances by `4 * i` bytes! `ival` represents the exact **reduced product** of interval and congruence (Stage 11, Module 03):
     $$p \mapsto \big(\text{base} = \texttt{buf},\; \text{offset} = [0, 36] \text{ bytes with } \text{offset} \equiv 0 \pmod 4\big)$$
     When executing `*p` (a 4-byte = 32-bit read), Eva verifies that the accessed bytes span from `0` to `36 + 3 = 39`, fitting entirely inside the `40` bytes of `buf`—proving the access **`Valid`** while also guaranteeing 4-byte pointer alignment!

2. **Scalar Representation (`ival`):**
   The `ival` type uses **three internal representations** as needed [11, 48]:
   * **Small explicit set:** up to ~8 exact values (e.g., `{0, 4, 8}` for *flags* or `enum`s), without filling intermediate gaps!
   * **Interval + Congruence:** when the set grows, it automatically switches to $[l, u]$ paired with $(a \bmod m)$.
   * **IEEE-754 floating point:** continuous intervals `[min_float, max_float]` plus explicit *flags* tracking whether `NaN`, `+inf`, or `-inf` can occur [48].

3. **Bit-Level Memory, `union`, and *Type Punning*:**
   Because each `base` stores its contents indexed by **bit intervals** (`[0..31]`), Eva *soundly* models accesses via `union`, byte-by-byte copies (`memcpy`), or `uint8_t*` *casts* over a `uint32_t` [48]:
   ```c
   union Frame { uint32_t word; uint8_t bytes[4]; };
   union Frame f;
   f.word = 0x12345678u; // On little-endian x86_64:
   // cvalue map of f:
   //   bits [0..7]   (bytes[0]) -> {0x78}
   //   bits [8..15]  (bytes[1]) -> {0x56}
   //   bits [16..23] (bytes[2]) -> {0x34}
   //   bits [24..31] (bytes[3]) -> {0x12}
   uint8_t low = f.bytes[0]; // Eva deduces exact low == {0x78} (120)!
   ```
   If `f.word` received only `[0, 255]`, Eva would know that bits `[8..31]` are exact `{0}` while bits `[0..7]` lie in `[0, 255]`.
   Similarly, in `struct Sensor { uint16_t id; uint32_t reading; };`, Eva stores `id` in bits `[0..15]`, alignment *padding* in bits `[16..31]` (marked uninitialized until written), and `reading` in bits `[32..63]`—allowing a `memcpy` between `struct`s or network buffers to be analyzed with binary precision and no false alarms!

4. **Uncertain Pointers (`NULL` + Valid Block) and Address *Join*:**
   If one branch sets `p = &a;` and the `else` branch sets `p = NULL;`, after the *join* in `cvalue` we have:
   $$p \mapsto \{ (\texttt{NULL}, [0, 0]),\; (\texttt{a}, [0, 0]) \}$$
   On the next line, when executing `*p = 5;`:
   * Eva detects `NULL` in the base set and emits the alarm **`Unknown: mem_access: \valid(p)`**!
   * However—and this is vital—to continue analyzing subsequent lines *assuming the program did not crash* (*alarm reduction*), Eva **reduces** the state of `p` to contain only the valid addresses `{ (a, [0, 0]) }` after the access! Thus, a single suspect pointer does not trigger 50 cascading alarms on the lines that follow!

### 2.2 Context Sensitivity, Path Sensitivity, and Branch Pruning

How does Eva avoid false alarms across function calls and branches without requiring manual annotations? [11, 47, 48]

* **Context Sensitivity (Abstract Inlining + *Memoization*):** Each function call creates its own execution context on the call stack. If two distinct calls pass the exact same abstract values for arguments and relevant globals, Eva reuses the memoized result (*memoization*), avoiding re-analyzing the body.
* **Path Sensitivity (`-eva-slevel`):** Across `if/else` branches or initial loop iterations, Eva keeps separate abstract states in a worklist instead of collapsing them immediately via $\sqcup^\sharp$.

See a complete example (`demo_eva.c`) showing step-by-step propagation:

```c
// demo_eva.c
int safe_divide(int x) {
    if (x != 0) {
        return 100 / x;
    }
    return 0;
}

int main(void) {
    int a = safe_divide(4);
    int b = safe_divide(0);
    return a + b;
}
```

When running `frama-c -rte -then -eva demo_eva.c`, Eva constructs the following trace:
* **Context 1 (`main -> safe_divide(4)`):** At function entry, `x == {4}`. The guard `x != 0` keeps `{4}` on the true branch and yields $\bot$ on the false branch. The division `100 / x` is evaluated with `x == {4}` (`division_by_zero: Valid`, `signed_overflow: Valid`) and returns `{25}` to `a`.
* **Context 2 (`main -> safe_divide(0)`):** At entry, `x == {0}`. At the guard `if (x != 0)`, the *meet* $\{0\} \sqcap \{z \neq 0\}$ yields **$\bot$**! Eva **prunes the true branch** (`100 / x` is marked unreachable in this context!), executes only `return 0;`, and returns `{0}` to `b`.
* **End of `main`:** `a == {25}`, `b == {0}`, hence `a + b == {25}` (`Valid`). If an analyzer were *context-insensitive*, it would have merged `4 ⊔ 0 = {0, 4}` at `safe_divide` entry; and if it did not prune the dead branch in Context 2, it would trigger a false alarm on division by zero!

### 2.3 Property Statuses in Frama-C

Every ACSL or RTE assertion receives a verdict in Frama-C's central property table [11, 47, 49]:

| Status | Mathematical Meaning ($\gamma(a)$) | How the Engineer Should Act |
| :--- | :--- | :--- |
| **`Valid`** (Green) | **Every** state in $\gamma(a)$ satisfies the assertion | **Proved error-free!** (*Sound* guarantee under the model's assumptions/ABI.) |
| **`Unknown`** (Yellow/Orange) | Some states in $\gamma(a)$ satisfy it and others violate it | **Alarm:** investigate whether it is a **real bug** or a **false alarm** due to precision loss (tune Eva or use WP). |
| **`Invalid`** (Red) | **No** state in $\gamma(a)$ along at least one reachable trace satisfies the assertion | **Guaranteed defect!** There is a concrete execution triggering an error at that point (or a violated precondition). |
| **`Invalid (dead)` / Unreachable** | The abstract state reaching the point is $\bot$ | Dead code under the given entry inputs. |

---

## 3. Common Pitfalls & Engineering Mistakes

* **Looking Up Astrée Flags in Frama-C Tutorials:** As explicitly noted in the schedule, Astrée is proprietary and its CLI options are not present in the open sources of this curriculum [4, 11]. When practicing, use the names and *plugins* of **Frama-C/Eva** (`-eva`, `-rte`, `-wp`).
* **Confusing `Valid` in Eva with Full Functional Correctness:** By default, Eva focuses on proving absence of **RTE / Undefined Behavior** and simple numerical bounds. It does not automatically prove rich functional postconditions (e.g., *"the output is sorted"*), which require the deductive **WP** *plugin* [11, 50].
* **Forgetting `-machdep` or Analyzing Isolated Functions Without Preconditions:** If you analyze `safe_divide` directly via `-main safe_divide` without an ACSL `requires`, Eva properly assumes the unknown argument `x` is `Top` (`[-2147483648, 2147483647]`). On 16- or 32-bit architectures, omitting `-machdep` makes Frama-C default to the host (`x86_64`), which can mask `long` overflows or pointer-size differences!
* **Confusing Default Initialization of Globals vs. Locals (Stack):** In standard C, global and `static` variables start zeroed (`{0}`), whereas stack-allocated local variables start with garbage (**`UNINITIALIZED`** in Eva). Starting from `main`, Eva initializes globals with their initializers; if you enable `-lib-entry` (to analyze a library function assuming globals may already have been modified), Eva sets globals to `Top` (within their types), which frequently triggers new alarms unless appropriate ACSL contracts are provided [11, 49].
* **Ignoring `UNINITIALIZED` Messages on Partially Filled Arrays:** When a local array `int buf[16]` is partially populated in a loop and read shortly after, mixing `UNINITIALIZED` with valid numbers in `cvalue` triggers `Unknown: initialization`—a classic sign that `-eva-slevel` must be increased or a relational domain enabled (next module).

---

## 4. Hands-On Lab (Week 23 — Part 1)

1. **Frama-C Environment Inspection:** Verify your installation and list the installed *plugins*:
   ```bash
   frama-c -version
   frama-c -plugins | grep -E "eva|rte|wp"
   frama-c -machdep help
   ```
2. **Experiment with `demo_eva.c`, `INT_MIN`, and ABI (`-machdep`):**
   * Run `frama-c -rte -then -eva demo_eva.c` and observe both calling contexts of `safe_divide` and the pruning of the `if (x != 0)` branch when `x == 0`.
   * Next, run `frama-c -main safe_divide -rte -then -eva demo_eva.c` (without `main`) and verify that `100 / x` stays `Valid` thanks to `if (x != 0)`, then replace `100 / x` with `-x` or `x / (-1)` and observe the exact emergence of the `signed_overflow` alarm when `x == INT_MIN` (`-2147483648`).
   * Finally, compare the impact of the C ABI by switching `-machdep` (e.g., `x86_64` vs. a 16-bit architecture listed in `frama-c -machdep help`): confirm how an apparently harmless addition (`30000 + 10000`) shifts from `Valid` on 32 bits to `Invalid` (*signed overflow*) on 16 bits!
3. **Inspecting `union` in `cvalue`:** Run `frama-c -eva` on the `union Frame` snippet from Section 2.1 and confirm in the console/GUI that `low` evaluates to exact `{120}` (`0x78`), demonstrating Eva's bit-level tracking [48].

---

## References

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[47]** On-the-fly Abstract Debugging for Frama-C/Eva — HAL ([PDF](https://cea.hal.science/cea-05673292/document))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[49]** A simple Eva tutorial, part 1 — Frama-C Blog ([Link](https://www.frama-c.com/2017/03/07/A-simple-Eva-tutorial-part-1.html))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))

---

## Navigation

* **Previous:** [← Stage 11 — 04: Widening, Narrowing, Partitioning & Under-Approximation](../stage-11/04-widening-narrowing-and-underapproximation.md)
* **Up:** [Stage 12 Index](./README.md)
* **Next:** [02 — CLI Workflow, ACSL Stubs, RTE Plugin & Eva Tuning](./02-eva-cli-rte-and-tuning.md)
