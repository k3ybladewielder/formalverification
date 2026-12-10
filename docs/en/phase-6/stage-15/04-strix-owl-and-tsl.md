# 04 — Modern General LTL Synthesis in Strix (Owl) and TSL

[Stage 15 Index](./README.md) | [Previous: 03 — GR(1) Fragment, $\mu$-Calculus, and Spectra Specifications](./03-gr1-synthesis-and-spectra.md) | [Next Stage: Stage 16 →](../stage-16/README.md)

---

The GR(1) fragment (Module 03) brilliantly solves specifications of the form $\varphi^E \rightarrow \varphi^S$ in $O(mn|S|^2)$ [40, 55]. However, many natural temporal requirements escape pure GR(1) syntax: **stabilization** properties ($\Diamond\Box p$, *"from some point onward, $p$ never fails again"*), arbitrary Boolean combinations across multiple assumptions and guarantees, or freely nested temporal operators [57, 58]. For decades it was believed that **2EXPTIME-complete** complexity rendered general LTL synthesis impractical [40, 57]. This module explains from scratch how modern tools—led by **Strix** (built on the **Owl** library and multi-time **SYNTCOMP** champion)—decompose the LTL formula and solve parity games ***on-the-fly* in parallel**, and introduces the extension to infinite data via **TSL** [5, 57, 58, 63].

## Core Concepts and Terminology

### 1. Strix Architecture and the Owl Library
* **Strix:** General LTL reactive synthesis tool (developed at TU Munich) that has won multiple editions of the international **SYNTCOMP** (*Reactive Synthesis Competition*) [5, 57, 58].
* **Owl:** Java library for translating LTL formulas into deterministic $\omega$-automata (such as DPAs). Instead of generating a giant NBA and blindly applying Safra's construction, **Owl** uses asymmetric semantic constructions that yield much smaller DPAs directly from the formula's structure [57, 58].
* **LTL Formula Decomposition:** Strategy in which Strix splits a large formula $\varphi = \varphi_1 \land \varphi_2 \land \dots$ into independent subformulas (separating pure *safety*, *co-safety*, or simple *liveness* fragments), generating several small deterministic automata instead of one giant monolithic automaton [57].
* ***On-the-Fly* Concurrent Solving:** Instead of building the entire parity game graph in memory before starting to solve it (the *eager* approach), Strix expands only reachable vertices on demand, while **multiple threads compete in parallel**: one trying to prove the System wins (**realizable**) and another trying to prove the Environment wins (**unrealizable**) [57].

### 2. Industrial Formats and Infinite-Data Synthesis
* **TLSF (*Temporal Logic Synthesis Format*):** Standardized format of the SYNTCOMP competition for describing reactive synthesis problems in readable blocks (`INFO`, `MAIN`, `INPUTS`, `OUTPUTS`, `ASSUMPTIONS`, `GUARANTEES`) [58].
* **AIGER (`.aag` / `.aig`):** Standard format for sequential circuits (*And-Inverter Graphs* with `AND` gates, inverters, and 1-bit registers/*latches*), exported by hardware synthesizers to simulate or compile to Verilog [57, 58].
* **TSL (*Temporal Stream Logic*):** Extension of reactive synthesis combining LTL temporal control with **infinite-domain data variables** (mathematical integers, arrays, uninterpreted external functions), separating *when* to act (LTL) from *what computation* to apply to data (SMT theories) [5, 63].

---

## 1. How Strix and Owl Beat the 2EXPTIME Barrier in Practice

A naive implementation of the $\text{LTL} \to \text{NBA} \to \text{DPA} \to \text{Parity Game}$ chain fails even on specifications with 4 or 5 requirements because it multiplies everything into a single giant DPA before taking the first step. **Strix** replaces that monolithic bottleneck with an intelligent four-stage pipeline [57, 58]:

```mermaid
flowchart LR
    In["LTL Formula or TLSF File"] --> Decomp["1. Subformula Simplification and Decomposition"]
    Decomp --> Owl["2. Owl Library: Asymmetric Translation to Compact DPAs"]
    Owl --> Game["3. Composed Arena Expanded On-the-Fly (On Demand)"]
    Game -->|"Thread A: System Attractor"| Solve["4. Concurrent Parity Solving"]
    Game -->|"Thread B: Environment Attractor"| Solve
    Solve -->|"REALIZABLE"| Extract["Extraction + Minimization (BDD/SAT) of Mealy Transducer"]
    Extract --> Out["Output: AIGER (.aag/.aig) or Graph (.dot)"]
    Solve -->|"UNREALIZABLE"| Fail["Proof of Unrealizability"]
```

1. **Subformula Decomposition (*Safety* vs. *Liveness*):** If a specification has five safety rules ($\Box \psi_1 \land \dots \land \Box \psi_5$) and two liveness rules ($\Diamond \Box \alpha$), there is no sense feeding them all into Safra's construction together! Strix separates the subformulas and translates each piece using the cheapest possible automaton type (simple safety automata have only 1 color!) before composing symbolically [57].
2. **Direct Translation via Owl:** The **Owl** library identifies asymmetric patterns in the LTL syntax tree and builds DPAs directly without going through Safra's blind worst case whenever the formula allows structural shortcuts [57].
3. **Attractor-Guided *On-the-Fly* Expansion:** The parity game is never materialized in full. The algorithm starts at the initial state and discovers neighboring states on demand. Often, the System has a winning strategy (or the Environment has a quick trap) using less than 1% of the theoretical state space—as soon as the attractor confirms victory at the initial state, Strix **halts immediately** [57].
4. **Concurrent Execution and Minimization:** Since we never know beforehand whether a spec is realizable or unrealizable, running the search for a System strategy and the search for an Environment counterstrategy in parallel ensures the easier case terminates quickly; afterward, the Mealy transducer is minimized before emitting AIGER or DOT [57, 58].

---

## 2. Real Examples in LTL, TLSF, and Strix CLI

### Example 1: Stabilization in General LTL Outside Pure GR(1)

Consider a critical sensor initialization module with inputs `req, err` ($\mathcal{X}$) and outputs `ack, boot_ok` ($\mathcal{Y}$):

$$\varphi_{\text{boot}} \equiv \Box(\text{req} \rightarrow \Diamond \text{ack}) \;\land\; \bigl(\Diamond\Box \neg \text{err} \rightarrow \Diamond\Box \text{boot\_ok}\bigr)$$

**How to read this in plain English:**
*"Whenever there is a `req`, the system must respond with `ack` at some future time; furthermore, **if** from some point onward errors cease forever ($\Diamond\Box \neg\text{err}$), **then** from some point onward the `boot_ok` signal must permanently stabilize to true ($\Diamond\Box \text{boot\_ok}$)."*

**Concrete trace example:** If `err` occurs in cycles $t=0, 1, 2$ and never again from $t=3$ onward, the controller may keep `boot_ok = false` during the initial errors and turn it on permanently from $t=3$ (`true, true, true, ...`), fulfilling $\Diamond\Box \text{boot\_ok}$! Because it uses $\Diamond\Box$ (`F(G(...))`) in both the assumption and the guarantee, this formula is **not** in pure GR(1) syntax—yet Strix synthesizes it directly from the CLI:

```bash
# Direct LTL formula synthesis in Strix emitting the transducer graph in DOT
strix -f "G(req -> F(ack)) && (F(G(!err)) -> F(G(boot_ok)))" \
      --ins="req,err" \
      --outs="ack,boot_ok" \
      --dot
```

If the output is `REALIZABLE`, Strix prints the Mealy machine in Graphviz `.dot` format, where each node is a memory state and each edge shows `input_condition / output_values` (for example, `req & !err / ack, boot_ok`) [57, 58].

### Example 2: Arbiter with Strong Assumption in TLSF Format (`arbiter.tlsf`)

The **TLSF** format organizes larger specifications cleanly for projects and for the SYNTCOMP competition:

```text
INFO {
  TITLE:       "2-Client Arbiter with Fair Release"
  DESCRIPTION: "TLSF specification for synthesis in Strix"
  SEMANTICS:   Mealy
  TARGET:      Mealy
}

MAIN {
  INPUTS {
    r0;
    r1;
  }

  OUTPUTS {
    g0;
    g1;
  }

  ASSUMPTIONS {
    // While r0 has requested and not been served, it keeps the request active (strong/weak Until)
    G (r0 -> (r0 U g0));
  }

  GUARANTEES {
    // Safety: strict mutual exclusion (never g0 and g1 active together)
    G !(g0 && g1);
    // Safety: only grant to whoever is requesting in the current cycle
    G (g0 -> r0);
    G (g1 -> r1);
    // Progress (Liveness): every request on r0 and r1 receives a future response
    G (r0 -> F g0);
    G (r1 -> F g1);
  }
}
```

**How to read the assumption `G (r0 -> (r0 U g0))` in plain English:** *"Whenever `r0` is requesting, `r0` remains true cycle after cycle **until** the system grants `g0` (and guarantees that `g0` occurs)."*

**Commands to synthesize an AIGER circuit and a visual DOT graph:**

```bash
# 1. Synthesize a sequential logic circuit in AIGER (.aag ASCII) format
strix --tlsf arbiter.tlsf -o arbiter.aag

# 2. Export the minimized Mealy transducer in DOT format and render to PNG (Graphviz)
strix --tlsf arbiter.tlsf --dot > arbiter_mealy.dot
dot -Tpng arbiter_mealy.dot -o arbiter_mealy.png
```

**How to read the generated `arbiter.aag` (AIGER) file:** The first line has the header `aag M I L O A` ($M$ = maximum variable index, $I$ = number of inputs $\mathcal{X}$, $L$ = state registers/*latches*, $O$ = number of outputs $\mathcal{Y}$, $A$ = number of `AND` gates). A 2-client arbiter typically needs only $L = 1$ register (1 bit of memory alternating priority between client 0 and client 1!).

### Interpreting the Synthesized Mealy Transducer (`--dot`)

For `arbiter.tlsf`, the Mealy transducer generated by **Strix** typically has 2 states ($q_0$: "client 0's turn" and $q_1$: "client 1's turn") to guarantee fair alternation when both request simultaneously:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> q0
    q0 --> q1: "r0=1, r1=* / g0=1, g1=0 (serves 0 and passes turn to 1)"
    q0 --> q0: "r0=0, r1=1 / g0=0, g1=1 (0 did not request; serves 1)"
    q0 --> q0: "r0=0, r1=0 / g0=0, g1=0"
    q1 --> q0: "r0=*, r1=1 / g0=0, g1=1 (serves 1 and passes turn to 0)"
    q1 --> q1: "r0=1, r1=0 / g0=1, g1=0 (1 did not request; serves 0)"
    q1 --> q1: "r0=0, r1=0 / g0=0, g1=0"
```

Step-by-step trace under maximum contention (`r0=1, r1=1` in every cycle):
* **$t=0$ ($q_0$):** reads `(1, 1)` $\implies$ emits `(g0=1, g1=0)` and transitions to $q_1$.
* **$t=1$ ($q_1$):** reads `(1, 1)` $\implies$ emits `(g0=0, g1=1)` and returns to $q_0$.
* **$t=2$ ($q_0$):** reads `(1, 1)` $\implies$ emits `(g0=1, g1=0)` and transitions to $q_1$. Mutual exclusion and fairness are proven by construction!

---

## 3. Current Frontier: Infinite-Data Synthesis and TSL (*Temporal Stream Logic*)

Both Spectra (GR(1)) and Strix (LTL) operate exclusively over **finite Boolean variables** (`true`/`false`). However, real programs manipulate **infinite data streams**: 64-bit counters, continuous temperatures, network packets, or API function calls. We cannot create $2^{64}$ Boolean variables in Strix!

To solve this problem, **TSL (*Temporal Stream Logic*)** was introduced—reactive synthesis modulo theories [5, 63]:
* **Separation of Temporal Control $\times$ Data Flow:** In TSL, the LTL formula decides **when** to update an output variable (`[out <- add(in, 1)]` or `[out <- in]`) based on **Boolean predicates** over data (`gt(in, threshold)`), without the LTL synthesizer needing to understand the integer domain internally!

$$\varphi_{\text{TSL}} \equiv \Box\Bigl(\text{gt}(x, \text{lim}) \rightarrow [y \leftarrow \text{clamp}(x, \text{lim})]\Bigr) \;\land\; \Box\Bigl(\neg\text{gt}(x, \text{lim}) \rightarrow [y \leftarrow x]\Bigr)$$

**How to read this in plain English:** *"In every cycle, if the numeric input $x$ exceeds the limit `lim`, update output $y$ by applying the function `clamp(x, lim)`; otherwise, pass $x$ directly to $y$."*

**How TSL is synthesized (Strix + SMT bridge):**
1. The synthesizer turns each predicate `gt(x, lim)` and each update `[y <- ...]` into abstract Boolean variables, yielding a pure LTL specification sent to a game engine such as **Strix** [5, 63].
2. If Strix finds a controller, an **SMT oracle** checks whether the assumptions over the predicates are consistent in the data theory (e.g., `gt(x, 10)` and `gt(x, 20)` are not independent—if `gt(x, 20)` is true, `gt(x, 10)` must be true as well!). If the Boolean Environment in Strix exploited an impossible combination over the real/integer numbers, the TSL specification is refined with an SMT lemma and re-synthesized (*Counterexample-Guided TSL Synthesis*) [63].

**Example of SMT Refinement in TSL:**
Suppose a TSL spec uses predicates $p_1 \equiv \text{gt}(x, 20)$ and $p_2 \equiv \text{gt}(x, 10)$:
* In the 1st Boolean round, Strix sees $p_1$ and $p_2$ as independent Booleans, letting the Environment pick $(p_1 = \top, p_2 = \bot)$ to defeat the System!
* The SMT oracle tests $x > 20 \land \neg(x > 10)$, obtains **`UNSAT`** (impossible in $\mathbb{Z}$!), and automatically injects the assumption $\Box(p_1 \rightarrow p_2)$ into the LTL specification sent to Strix, eliminating the spurious Environment attack [63].

```mermaid
flowchart LR
    TSL["TSL Specification (LTL + Predicates + Data Updates)"] --> Abs["Boolean Abstraction of Predicates and Terms"]
    Abs --> Strix["LTL Engine (Strix)"]
    Strix -->|"Strategy or Counterstrategy"| CheckSMT["SMT Oracle (Predicate Consistency)"]
    CheckSMT -->|"Environment used impossible combination"| Refine["Inject SMT Lemma (e.g., p1 -> p2)"]
    Refine --> Strix
    CheckSMT -->|"Consistent in Theory"| Code["Reactive Program with Data (C / Haskell / FPGA)"]
```

### Stage 15 Final Comparison Table

| Dimension | GR(1) (`Spectra`) | General LTL (`Strix` + `Owl`) | Synthesis Modulo Theories (`TSL`) |
| :--- | :--- | :--- | :--- |
| **Expressiveness** | $\varphi^E \rightarrow \varphi^S$ ($\theta, \Box\rho, \Box\Diamond$) + monitors [40, 53] | Full LTL ($\Diamond\Box$, arbitrary nesting) [57, 58] | LTL + infinite data and symbolic functions [5, 63] |
| **Algorithmic Engine** | Symbolic $\mu$-calculus over BDDs [40, 55] | Decomposition + DPA (Owl) + *on-the-fly* games [57] | Temporal reduction (Strix) + SMT oracle [63] |
| **Complexity** | $O(mn|S|^2)$ symbolic steps [40, 55] | 2EXPTIME-complete in worst case [40, 57] | Undecidable in general (refinement semi-algorithm) [63] |
| **Typical Output** | BDD / C / Java controller [56] | AIGER circuit (`.aag`) / Mealy `.dot` [57, 58] | Control flow + assignments in C/Haskell/FPGA code [63] |

---

## 4. Practical Roadmap (Week 30)

1. Run **Strix** locally (binary, Docker, or official web interface) [57, 58].
2. Synthesize the `arbiter.tlsf` example and the stabilization formula `F(G(!err)) -> F(G(boot_ok))`, exporting `--dot` and `-o arbiter.aag`.
3. Inspect the `.dot` file and trace 4 input/output cycles by hand to confirm that the generated Mealy machine obeys all rules without needing a separate verifier [57, 58].
4. Compare the behavior of the same 2-client arbiter in **Spectra** (Module 03) vs. **Strix** (Module 04), noting differences in expressiveness and diagnostics under unrealizability.

---

## References

* **[5]** `hohieuai/awesome-formal-verification` — [GitHub](https://github.com/hohieuai/awesome-formal-verification)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[53]** *GR(1) synthesis for LTL specification patterns* — [ResearchGate](https://www.researchgate.net/publication/299909728_GR1_synthesis_for_LTL_specification_patterns)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)
* **[57]** *Practical Synthesis of Reactive Systems from LTL Specifications via Parity Games* — [arXiv:1903.12576](https://arxiv.org/abs/1903.12576)
* **[58]** *Strix | Tool for reactive LTL synthesis* — [strix.model.in.tum.de](https://strix.model.in.tum.de/)
* **[63]** *Reactive Synthesis Modulo Theories* — [arXiv:2108.00090](https://arxiv.org/html/2108.00090v1)

---

## Navigation

* **Up:** [Stage 15: Reactive Synthesis](./README.md)
* **Previous:** [03 — GR(1) Fragment, $\mu$-Calculus, and Spectra Specifications](./03-gr1-synthesis-and-spectra.md)
* **Next Stage:** [Stage 16: Program Synthesis (SyGuS) and Final Capstone Project →](../stage-16/README.md)
