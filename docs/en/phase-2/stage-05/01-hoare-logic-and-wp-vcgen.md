# 01 — Hoare Logic, Weakest Precondition & VCGen

[Stage Index](./README.md) | [Next: 02 — Inductive Loop Invariants, Framing & Termination](./02-loop-invariants-and-framing.md)

---

If you try verifying an ordinary function containing a loop `for (int i = 0; i < n; i++)` using a naive symbolic executor that unrolls every possible path, the verifier **freezes immediately**: if `n` is an unknown symbolic parameter, the loop can execute 0, 1, 2, ..., or 2 billion times—creating infinitely many paths!

Furthermore, systems code hides a second treacherous trap: consider two innocent lines in C, `*p = 10; *q = 20;`. If someone asks *"what is the value of `*p` after these two lines?"*, you might answer `10`—and be wrong! If `p` and `q` point to the same memory address (**aliasing**), writing through `*q` silently overwrites `*p` to `20`!

To reason about **all** possible execution paths (even with unbounded loops) without path explosion or being fooled by pointers, we need two mathematical tools: **Hoare Logic (1969)** and **Weakest Precondition calculus ($wp$, Dijkstra 1975)**, operationalized in modern **VCGens** (*Verification Condition Generators*) [5, 32].

---

## Core Concepts & Terminology

* **Hoare Triple ($\{P\}\, S \,\{Q\}$):** A formal contract around a code block $S$, consisting of a **precondition $P$** (what holds before) and a **postcondition $Q$** (what must hold after) [5, 32].
* **Partial vs. Total Correctness:**
  * **Partial Correctness ($\{P\}\, S \,\{Q\}$):** *"If $P$ holds before executing $S$, **and if $S$ terminates**, then $Q$ holds in the final state."* Caution: an infinite loop `while (true) {}` trivially satisfies any postcondition $Q$ under partial correctness, because it never reaches the end!
  * **Total Correctness ($[P]\, S \,[Q]$):** Requires partial correctness **plus a guarantee of termination** (proved by attaching a numeric expression to the loop/recursion that strictly decreases and never becomes negative) [32].
* **Pointer *Aliasing*:** The situation where two distinct names or pointers (`p` and `q`, or `arr[i]` and `arr[j]` when `i == j`) refer to the **same** physical RAM cell. In languages like C, *aliasing* breaks the naive syntactic substitution of the assignment rule [35].
* **Weakest Precondition ($wp(S, Q)$):** A function that takes code $S$ and final goal $Q$, and computes backward the **least restrictive** logical condition that must hold *before* $S$ starts in order to guarantee that $S$ ends in a state satisfying $Q$ [32].
* **VCGen (*Verification Condition Generator*):** The verifier component that applies $wp$ systematically from the last line up to the first line of a function, eliminating imperative instructions (`:=`, `if`, `while`) and emitting pure first-order logic formulas (**VCs — *Verification Conditions***) dispatched to SMT solvers (Z3, cvc5, Alt-Ergo) [5, 32].
* **Havoc:** A symbolic operation used to "forget" the current values of a set of variables modified by a loop or external call, assigning them arbitrary fresh symbolic values constrained only by the invariant or postcondition.
* **Passive Form (DSA — *Dynamic Single Assignment*):** A technique (Flanagan–Saxe, used in Boogie/Why3) that renames each new assignment to a variable (`x0`, `x1`, `x2`) and joins `if/else` branches without duplicating postcondition $Q$, preventing quadratic or exponential blowup in VC size.
* ***Auto-Active* Paradigm:** A verification style (Dafny, Frama-C/WP, Verus) where the programmer guides the VCGen and SMT solver by annotating source code with `requires`, `ensures`, `invariant`, `assert`, and `lemma` [5, 26].

---

## 1. Hoare Logic Rules & How C *Aliasing* Breaks Assignment

Assuming initially local variables with no *aliasing*, these five rules define compositional reasoning [32]:

1. **Assignment (backward rule):**
   $$\frac{}{\{Q[x \mapsto E]\}\; x := E \;\{Q\}}$$
   * **How to read in plain English:** For $Q$ to hold **after** `x := E`, it suffices that $Q$—with every free occurrence of `x` replaced by `E`—holds **before**.
   * **Concrete example:** To guarantee $x > 10$ after `x := x + 3`, we need $(x + 3 > 10)$, i.e., $x > 7$ before the assignment!
2. **Sequential Composition (`S1; S2`):**
   $$\frac{\{P\}\, S_1 \,\{R\} \qquad \{R\}\, S_2 \,\{Q\}}{\{P\}\, S_1;\, S_2 \,\{Q\}}$$
   * **How to read in plain English:** If $S_1$ takes $P$ to an intermediate state $R$ and $S_2$ takes $R$ to $Q$, then running $S_1$ followed by $S_2$ takes $P$ to $Q$.
3. **Conditional (`if B then S1 else S2`):**
   $$\frac{\{P \land B\}\, S_1 \,\{Q\} \qquad \{P \land \neg B\}\, S_2 \,\{Q\}}{\{P\}\, \text{if } B \text{ then } S_1 \text{ else } S_2 \,\{Q\}}$$
   * **How to read in plain English:** An `if` guarantees $Q$ at the end if $S_1$ guarantees $Q$ assuming $B$ is true **and** $S_2$ guarantees $Q$ assuming $B$ is false.
4. **`while` Loop:**
   $$\frac{\{I \land B\}\, S \,\{I\}}{\{I\}\; \text{while } B \text{ do } S \;\{I \land \neg B\}}$$
   * **How to read in plain English:** If every iteration executed under $I \land B$ preserves $I$, then upon exiting the loop $I \land \neg B$ holds [32].
5. **Rule of Consequence:**
   $$\frac{P' \models P \qquad \{P\}\, S \,\{Q\} \qquad Q \models Q'}{\{P'\}\, S \,\{Q'\}}$$
   * **How to read in plain English:** We can always require a stronger precondition ($P' \implies P$) and deliver a weaker postcondition ($Q \implies Q'$).

### Why Pointer *Aliasing* in C Breaks `Q[x ↦ E]`
Consider in C: `*p = 1; *q = 2;`. If we applied naive syntactic substitution to test whether `*p == 1` holds at the end, the expression `*p == 1` does not mention `q`, so the rule would wrongly conclude `*p == 1` always holds!
To fix this, C verifiers (such as **Frama-C/WP**) model heap memory as a functional map `Mem` (McCarthy's *Array* theory!):
* `*p = 1` becomes `Mem := store(Mem, p, 1)`.
* `*q = 2` becomes `Mem := store(Mem, q, 2)`.
* Computing $wp(*q := 2,\; \text{select}(\text{Mem}, p) = 1)$:
  $$\text{select}(\text{store}(\text{Mem}, q, 2),\; p) = 1 \;\Longleftrightarrow\; (p = q \rightarrow 2 = 1) \land (p \neq q \rightarrow \text{select}(\text{Mem}, p) = 1)$$
* Now the logic explicitly demands **$p \neq q$** (or `\separated(p, q)`) for `*p == 1` to survive [35]!

---

## 2. Weakest Precondition ($wp$) Calculus & Line-by-Line Derivation

The **$wp(S, Q)$** transformer computes the minimal requirement backward [32]:

$$wp(x := E,\; Q) = Q[x \mapsto E] \qquad\qquad wp(S_1;\, S_2,\; Q) = wp(S_1,\; wp(S_2, Q))$$
$$wp(\text{if } B \text{ then } S_1 \text{ else } S_2,\; Q) = (B \rightarrow wp(S_1, Q)) \;\land\; (\neg B \rightarrow wp(S_2, Q))$$
$$wp(\text{assert } A,\; Q) = A \land Q \qquad\qquad wp(\text{assume } A,\; Q) = A \rightarrow Q$$

To verify a function with precondition $P$, body $S$, and postcondition $Q$, we check whether the **VC** $\bigl(P \rightarrow wp(S, Q)\bigr)$ is valid (i.e., its negation is `UNSAT` in SMT).

```mermaid
flowchart TD
    POST["Postcondition Q"] -->|"Assignment: substitute x with E"| WP2["wp(S2, Q)"]
    WP2 -->|"If / Assert / Loop Havoc"| WP1["wp(S1; S2, Q)"]
    PRE["Precondition P"] --> IMPL["Generate VC: P => wp(Body, Q)"]
    WP1 --> IMPL
    IMPL -->|"Negate VC and send to SMT"| SMT["Z3 / cvc5 / Alt-Ergo"]
    SMT -->|"UNSAT"| VALID(["Function Proved!"])
    SMT -->|"SAT"| BUG(["Initial-State Counterexample"])
```

### Line-by-Line Derivation 1: Sequential Composition (`swap` without a temporary variable)
We want to prove that $S \equiv (x := x + y;\; y := x - y;\; x := x - y)$ satisfies $P \equiv (x = X_0 \land y = Y_0)$ and $Q \equiv (x = Y_0 \land y = X_0)$:
1. **Last line ($x := x - y$):**
   $$R_2 = wp(x := x - y,\; x = Y_0 \land y = X_0) \equiv (x - y = Y_0 \;\land\; y = X_0)$$
2. **Second line ($y := x - y$):**
   $$R_1 = wp(y := x - y,\; R_2) \equiv (x - (x - y) = Y_0 \;\land\; x - y = X_0) \equiv (y = Y_0 \;\land\; x - y = X_0)$$
3. **First line ($x := x + y$):**
   $$R_0 = wp(x := x + y,\; R_1) \equiv (y = Y_0 \;\land\; (x + y) - y = X_0) \equiv (y = Y_0 \;\land\; x = X_0)$$
4. **Final VC:** $(x = X_0 \land y = Y_0) \rightarrow (y = Y_0 \land x = X_0)$ $\equiv \top$!

### Line-by-Line Derivation 2: $wp$ over `if / else` (`Max(a, b)`)
With $P \equiv \top$ and $Q \equiv (m \ge a \land m \ge b \land (m = a \lor m = b))$ for `if (a >= b) { m := a; } else { m := b; }`:
1. **`then` branch:** $wp(m := a,\; Q) = (a \ge a \land a \ge b \land (a = a \lor a = b)) \equiv (a \ge b)$.
2. **`else` branch:** $wp(m := b,\; Q) = (b \ge a \land b \ge b \land (b = a \lor b = b)) \equiv (b \ge a)$.
3. **Conditional:** $(a \ge b \rightarrow a \ge b) \land (\neg(a \ge b) \rightarrow b \ge a) \equiv \top \land \top \equiv \top$.
4. **Final VC:** $\top \rightarrow \top \equiv \top$ (`UNSAT` upon negation $\implies$ **Proved!**).

### Line-by-Line Derivation 3: $wp$ over a Complete `while` Loop
To cut loops of unknown bound, VCGen replaces the `while` loop using invariant $I$:

$$wp(\text{while } B \text{ invariant } I \text{ do } S,\; Q) \;=\; I \;\land\; \forall \vec{v}.\,\Bigl((I \land B \rightarrow wp(S, I)) \;\land\; (I \land \neg B \rightarrow Q)\Bigr)$$

* **How to read in plain English:** Simultaneously requires three facts: (1) $I$ holds on loop entry (**Initialization**); (2) after forgetting the old values of modified variables $\vec{v}$ (*havoc*), whenever $I \land B$ holds, body $S$ restores $I$ (**Preservation**); and (3) whenever $I \land \neg B$ holds on exit, $Q$ holds (**Utility**).

Tracing line by line for `i := 0; while (i < n) invariant 0 <= i <= n { i := i + 1; }` with $P \equiv (n \ge 0)$ and $Q \equiv (i = n)$:
1. **Body:** $wp(i := i + 1,\; 0 \le i \le n) = (0 \le i + 1 \le n)$.
2. **Loop (`havoc` on $i'$):**
   $$W = (0 \le i \le n) \;\land\; \forall i'.\,\Bigl(\bigl((0 \le i' \le n \land i' < n) \rightarrow (0 \le i'+1 \le n)\bigr) \;\land\; \bigl((0 \le i' \le n \land i' \ge n) \rightarrow i' = n\bigr)\Bigr)$$
3. **Propagating `i := 0` at entry:** Substitutes only the $i$ outside $\forall i'$, yielding $(0 \le 0 \le n)$ (true under $n \ge 0$). Both implications inside $\forall i'$ hold for all $i'$—so **all iterations up to $n$ are proved in one shot!**

---

## 3. Inspecting Real VCs in Dafny (`--bprint`) & Avoiding Blowup via DSA

```dafny
method CountToN(n: int) returns (i: int)
  requires n >= 0
  ensures i == n
{
  i := 0;
  while i < n
    invariant 0 <= i <= n
  {
    i := i + 1;
  }
}
```
```bash
$ dafny verify count.dfy
Dafny program verifier finished with 1 verified, 0 errors

$ dafny verify --bprint count.bpl count.dfy
```
If there are 20 `if/else` blocks in sequence, applying $(B \rightarrow wp(S_1, Q)) \land (\neg B \rightarrow wp(S_2, Q))$ directly would duplicate $Q$ $2^{20}$ times! That is why Boogie translates the program into **passive form (DSA)** using Boolean control variables and `assume` statements along branches, keeping VC size **linear** $\mathcal{O}(|S|)$ and emitting clean `havoc` / `assert` / `assume` blocks in the `.bpl` file [5, 33].

---

## Common Pitfalls

1. **Assuming naive `if` rules scale:** Without DSA / passive variables, chains of `if` statements blow up exponentially before Z3 even runs.
2. **Abusing `assume` instead of `assert`:** `assert A` creates a proof obligation ($A \land Q$); `assume A` accepts $A$ without proof ($A \rightarrow Q$). A single `assume false;` voids every check that follows!
3. **Forgetting that partial correctness does not prove termination:** In critical systems, always supply `decreases` to achieve total correctness $[P]\, S \,[Q]$ [32, 33].

---

## Lab Guide

1. Check in `QF_BV` (32-bit) whether arithmetic swap `x := x + y; y := x - y; x := x - y;` works when `x + y` suffers *signed overflow* in C (`int32_t`) vs. pure mathematics (`int` in Dafny).
2. Manually compute $wp$ step by step for `s := 0; i := 0; while (i < n) invariant 0 <= i <= n && 2 * s == i * (i - 1) { s := s + i; i := i + 1; }` up to $Q \equiv (2 \cdot s = n \cdot (n - 1))$.
3. Run `dafny verify --bprint count.bpl count.dfy` and locate the generated `havoc`, `assume`, and `assert` lines for the `while` loop [5, 33].

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
