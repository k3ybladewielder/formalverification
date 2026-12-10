# 04 — Apalache (Symbolic TLA+) & RTL Frontier with SymbiYosys

[Stage 09 Index](./README.md) | [Previous: 03 — Direct Code BMC: CBMC, JBMC & Kani](./03-cbmc-jbmc-and-kani.md) | [Next Stage: Stage 10 →](../stage-10/README.md)

---

We saw in the previous modules how **Bounded Model Checking (BMC)** and **$k$-Induction** verify C, Java, and Rust code. That same SAT/SMT engine also solves two crucial frontiers sitting above and below application code:
1. **Above code (Protocols and Architecture in TLA+):** In Stage 08, the **TLC** checker enumerated every state individually. But what if your TLA+ specification picks an initial batch size or epoch `pending \in 0..1000000`? TLC stalls enumerating one million initial states before taking even the first step! **Apalache** solves this by translating TLA+ into **SMT formulas in Z3** [5].
2. **Below code (RTL Digital Hardware):** Synchronous circuits in **Verilog / SystemVerilog** are literally finite Transition Systems driven by a clock (`posedge clk`). **SymbiYosys (`sby`)** applies BMC and $k$-induction directly to RTL using open-source engines such as Z3 and ABC [5].

---

## Concepts and Terminology

### 1. Apalache: Symbolic TLA+ via SMT
* **Apalache:** A symbolic model checker for TLA+ (created at TU Wien and maintained by Informal Systems) that translates TLA+ specifications into **SMT** constraints for the **Z3** solver, performing **BMC** and **inductive checking** [5].
* **Snowcat Typechecker (`\* @type:`):** Recall that classical TLA+ has no static types (everything is a ZFC set). Z3, by contrast, is *many-sorted* (it needs to know whether a variable is `Int`, `Bool`, `Set(Int)`, or a function). Apalache therefore requires structured comments `\* @type: ...;` statically checked by **Snowcat**.
* **Symbolic Action Partitioning:** Apalache does not enumerate each concrete value of `x \in 0..1000000`; it encodes the choice as a single symbolic integer variable $x$ with constraint $0 \le x \le 1000000$ in Z3—keeping cost nearly independent of interval size!

### 2. SymbiYosys: Formal Verification of RTL Hardware
* **RTL (*Register-Transfer Level*):** Description of synchronous digital circuits in **Verilog** or **SystemVerilog** specifying registers (`always_ff @(posedge clk)`) and combinational logic between clock cycles.
* **SymbiYosys (`sby`):** Open-source orchestrator built atop Yosys that translates RTL circuits and **SVA** (*SystemVerilog Assertions*) for formal engines such as `smtbmc` (Z3, Yices, Bitwuzla) and `abc` (PDR/IC3) [5].
* **SVA Clauses (`assert`, `assume`, `cover`):**
  * `assume(cond)`: constrains valid environment input signals (e.g., reset is asserted at cycle 0).
  * `assert(cond)`: safety property that must never fail.
  * `cover(cond)`: checks whether an interesting state (e.g., queue 100% full) is actually reachable—preventing vacuous proofs!

---

## 1. Explicit TLC vs. Symbolic Apalache on TLA+

```mermaid
flowchart LR
    TLA["TLA+ Spec (+ @type: annotations)"] -->|"Explicit Checking"| TLC["TLC: BFS/DFS Enumeration in RAM"]
    TLA -->|"Snowcat Typechecker"| APA["Apalache: Symbolic Translation to SMT (Z3)"]
    APA -->|"--length=k"| BMC["Symbolic BMC (Large Integers & Sets)"]
    APA -->|"--length=0 --init=Inv --inv=Inv"| IND["Unbounded Inductive Proof"]
```

| Dimension | TLC (Stage 08) | Apalache (Stage 09) |
| :--- | :--- | :--- |
| **Engine** | Explicit hash table in memory [5] | **Z3** SMT solver (BMC + inductive invariants) [5] |
| **Large Domains (`0..10^6`)** | Explodes enumerating $10^6$ states | Solves in $O(1)$ symbolic integer variables |
| **Depth** | Explores the full finite-model graph | Bounded by `--length=k` in BMC, or **infinite** in inductive mode! |
| **LTL with Fairness (`WF`/`SF`)** | Full native support | Focused on *safety* invariants (liveness via bounded reductions) |
| **Types** | Untyped (dynamic via `TypeOK`) | Requires `@type:` annotations checked by **Snowcat** |

### 1.1 Complete Apalache Example (`BatchCounter.tla`)

Consider a batch manager where `pending` starts with any integer between `0` and `1,000,000`, and at each step a batch of size `1..1000` is processed until no balance remains:

```tla
---------------------------- MODULE BatchCounter ----------------------------
EXTENDS Integers

VARIABLES
    \* @type: Int;
    pending,
    \* @type: Int;
    committed

Init ==
    /\ pending \in 0..1000000
    /\ committed = 0

CommitSome ==
    \E k \in 1..1000 :
        /\ k <= pending
        /\ pending' = pending - k
        /\ committed' = committed + k

Next == CommitSome \/ UNCHANGED <<pending, committed>>

\* Safety invariant (also an inductive invariant!)
NonNegative == pending >= 0 /\ committed >= 0
=============================================================================
```

**Why does TLC stall here while Apalache flies?**
* In **TLC**, merely evaluating `Init` would require creating **1,000,001 initial states** and, for each one, branching over 1,000 choices of `k`!
* In **Apalache**, we typecheck and run both BMC and a **complete inductive proof for infinitely many steps**:

```bash
# 1. Statically validate types with Snowcat
apalache-mc typecheck BatchCounter.tla

# 2. Symbolic BMC up to 10 steps (instant even with pending up to 1,000,000!)
apalache-mc check --length=10 --inv=NonNegative BatchCounter.tla

# 3. Unbounded Inductive Proof (checks Init => NonNegative and NonNegative /\ Next => NonNegative')
apalache-mc check --length=0 --init=NonNegative --inv=NonNegative BatchCounter.tla
```

In command 3 (`--length=0 --init=NonNegative --inv=NonNegative`), Apalache proves via Z3 that starting from **any** state satisfying `NonNegative`, taking 1 step in `Next` preserves `NonNegative'`—proving safety for **infinitely many steps** and all values up to `1,000,000` in seconds!

### 1.2 Inside Apalache: How `BatchCounter` Becomes SMT Constraints
To see why Apalache does not blow up on `pending \in 0..1000000`, look at the exact constraints it sends to Z3 at step 0 and step 1:
* **Step 0 (`Init`):** creates integer variables `pending_0` and `committed_0` in Z3 and asserts:
  $$(0 \le \text{pending}_0 \le 1\,000\,000) \;\land\; (\text{committed}_0 = 0)$$
* **Step 1 (`Next` with action partitioning):** creates `pending_1`, `committed_1`, and a symbolic integer `k_0` (for `\E k \in 1..1000`), asserting:
  $$\big((1 \le k_0 \le 1000) \land (k_0 \le \text{pending}_0) \land (\text{pending}_1 = \text{pending}_0 - k_0) \land (\text{committed}_1 = \text{committed}_0 + k_0)\big) \;\lor\; (\text{pending}_1 = \text{pending}_0 \land \text{committed}_1 = \text{committed}_0)$$
* **Invariant Check:** asks Z3 whether `¬NonNegative(pending_1, committed_1)` is satisfiable. Since `pending_0 - k_0 >= 0` and `committed_0 + k_0 >= 0`, Z3 proves `UNSAT` instantaneously via linear integer arithmetic (LIA) without ever enumerating the 1 million values one by one!

---

## 2. Hardware Frontier: SymbiYosys on Verilog / SystemVerilog

Formal verification was born in the chip industry (a silicon bug in a fabricated CPU costs millions of dollars in recalls). With **SymbiYosys (`sby`)**, you prove formal properties of open-source RTL modules combining BMC and $k$-Induction [5].

```systemverilog
// counter_fifo.sv — Synchronous counter/FIFO with formal SVA assertions
module counter_fifo #(parameter MAX = 8) (
    input  logic       clk,
    input  logic       rst,
    input  logic       push,
    input  logic       pop,
    output logic [3:0] count
);
    always_ff @(posedge clk) begin
        if (rst)
            count <= 4'd0;
        else if (push && !pop && count < MAX)
            count <= count + 4'd1;
        else if (pop && !push && count > 0)
            count <= count - 4'd1;
    end

`ifdef FORMAL
    // Ensures the circuit starts in reset at cycle 0
    initial assume(rst);

    always @(posedge clk) begin
        // Safety: queue never exceeds MAX (even if push=1 when full!)
        assert(count <= MAX);

        // Cover: is it actually possible to fill the queue up to MAX?
        cover(count == MAX);
    end
`endif
endmodule
```

To run `sby`, create the recipe file `counter_fifo.sby`:
```ini
[tasks]
prove
cover

[options]
prove: mode prove
prove: depth 20
cover: mode cover
cover: depth 20

[engines]
smtbmc z3

[script]
read -formal counter_fifo.sv
prep -top counter_fifo

[files]
counter_fifo.sv
```

When running `sby -f counter_fifo.sby`:
1. **`prove` task:** First runs BMC up to depth 20 (base case) and then **$k$-induction** (inductive step), proving mathematically that `count <= MAX` holds on **every clock cycle forever**, for any arbitrary sequence of `push`, `pop`, and `rst` signals! If we inject a bug (e.g., removing `&& count < MAX`), `sby` fails and generates a `.vcd` waveform file you can inspect in **GTKWave** to see the exact clock cycle where `count` became `9`!
2. **`cover` task:** Asks Z3 to find an input sequence reaching `count == MAX` (arriving there in 9 cycles with `rst=1` followed by 8 cycles of `push=1`), proving the assertion did not pass vacuously!

---

## 3. Critical Pitfalls

1. **Wrong `@type:` Annotations in Apalache:** Confusing a function (`Int -> Str`) with a record (`{ a: Int, b: Str }`) or a sequence (`Seq(Int)`) with a set (`Set(Int)`) causes Snowcat to reject the file. Always run `apalache-mc typecheck` before checking.
2. **Using `assume` to Hide Bugs in SymbiYosys:** Writing `assume(!(push && count == MAX));` forbids the external world from sending `push` when the buffer is full instead of verifying that the hardware guards against overflow! Use `assume` only for valid bus protocol rules or initial reset.
3. **Forgetting `cover` in RTL:** An accidental `assume(0)` or a state machine stuck in reset makes every `assert(...)` pass in `mode prove`! Always pair `prove` with `cover` on key states.

---

## 4. Lab Guide (Week 18 — Part 3)

Wrap up Stage 09 by connecting distributed specifications and RTL [5]:

1. **Explicit TLA+ (TLC) vs. Symbolic (Apalache):**
   * Create `BatchCounter.tla`, run `apalache-mc typecheck BatchCounter.tla`, run BMC (`--length=10`), and then the inductive proof (`--length=0 --init=NonNegative --inv=NonNegative`).
   * Also annotate `TwoPhase.tla` from Stage 08 with `@type:` comments and test `apalache-mc check --length=8 --inv=Consistent TwoPhase.tla` [5].
2. **RTL Hardware Exploration (SymbiYosys):**
   * If you have the open-source OSS CAD Suite (`sby` + `yosys` + `z3`), run `sby -f counter_fifo.sby`, observe both `prove` and `cover` passing, then remove `&& count < MAX` in `counter_fifo.sv` and inspect the `.vcd` counterexample trace.

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub (Apalache and SymbiYosys tools).

---

## Navigation

* **Top:** [Stage 09 Index](./README.md)
* **Previous:** [03 — Direct Code BMC: CBMC, JBMC & Kani](./03-cbmc-jbmc-and-kani.md)
* **Next Stage:** [Stage 10: Software Model Checking (CEGAR), Real-Time, Hybrid & Stochastic Systems →](../stage-10/README.md)
