# 04 — Proof Engineering & Stabilization via Lemmas

[Stage Index](./README.md) | [Previous: 03 — Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus & Creusot](./03-dafny-and-systems-verifiers.md) | [Next Stage: 06 — Interactive Theorem Provers (ITP) →](../stage-06/README.md)

---

Early in a Dafny, Verus, or Frama-C/WP project, small 20-line functions verify in under 1 second. Yet as the codebase grows to 500 or 2,000 lines with 15 recursive predicates and nested invariants, the biggest nightmare of *auto-active* verification hits: **mathematically valid proofs start timing out in Z3** [26]!

Worse still: if a teammate runs the same code on a slower laptop or a different CI runner, the proof may pass on your machine and fail in CI (*proof brittleness*). That happens because every open predicate and every quantifier in the file enters the **same** Verification Condition (VC), polluting the SMT solver's *E-graph* with thousands of irrelevant instantiations [6, 26]. This module systematizes practical techniques to turn fragile proofs into modular, deterministic ones.

---

## Core Concepts & Terminology

* **SMT Context Pollution / Explosion:** Accumulation of open function definitions, axioms, and unrelated quantifiers inside the same VC. The larger the context, the more terms *E-matching* tries to match in a cascade, causing search time to spike exponentially [6, 26].
* **Lemma (`lemma`):** A purely *ghost* function or method with preconditions (`requires`) and postconditions (`ensures`) that proves an auxiliary mathematical property in isolation. When the main code calls the lemma, the SMT solver sees **only** the compact `ensures` conclusion—ignoring all intermediate steps and quantifiers used inside [26, 33].
* ***Stepping Stones* (Intermediate `assert`s):** Small assertions placed mid-method to split one large logical leap into two small hops, supplying the exact terms the *E-graph* needs to fire the next step.
* **Local Scope `assert P by { ... }`:** A block in which temporary hints (`reveal`, lemma calls, helper `assert`s) stay **confined inside the braces `{ ... }`**; only the proved fact `P` leaks to the rest of the method [26].
* **Equational Calculation (`calc`):** A structured Dafny block chaining equalities/inequalities step by step ($A == B == C$), justifying each transition in an isolated scope [33].
* **Opacity (`opaque` / `{:opaque}` and `reveal`):** A Dafny and Verus feature that seals the body of a predicate or recursive function as a "black box" (uninterpreted symbol) to the SMT solver. Its internal definition is exposed only where you explicitly write `reveal Name();` [26].
* **Resource Budget (`rlimit` / `--resource-limit`):** A deterministic count of internal Z3 "computational steps" (instead of wall-clock seconds!). It ensures a proof passes or fails identically on any CPU, making CI reproducible.
* **`-wp-split` (Frama-C):** Option that splits a large postcondition formed by `A && B && C` into separate VCs (`goal 1`, `goal 2`, `goal 3`), allowing Z3 to solve one part and Alt-Ergo another [35].

---

## 1. Diagnostic Workflow: Real Bug vs. Automation Failure

When the verifier fails or times out, **do not** guess random `assert`s or start doubling `--verification-time-limit`. Follow the decision tree below [26]:

```mermaid
flowchart TD
    FAIL["Verification Failed or Timed Out"] --> Q1{"Did SMT report Timeout / rlimit?"}
    Q1 -->|"Yes"| POL["Context Pollution / Matching Loop"]
    Q1 -->|"No (Explicit assert/ensures error)"| Q2["Bisection via intermediate assert"]
    Q2 -->|"assert fails even on concrete case"| BUG["Real Bug in Code or Wrong Contract!"]
    Q2 -->|"Sub-steps pass, final step fails"| GAP["Inductive Gap or Hidden Fact -> Extract Lemma"]
    POL --> FIX["Apply opaque/reveal + assert by + split function"]
    GAP --> FIX
```

### Logical Bisection via `assert` (Step by Step)
Suppose a method has postcondition $A \land B \land C$ and fails on `ensures` without clearly showing why:
1. Right before `return`, insert:
   ```dafny
   assert A;
   assert B;
   assert C;
   ```
2. If `assert A` passes and `assert B` fails, the issue is isolated to $B$.
3. Test a concrete case right above (or check an intermediate premise with `assert`) to distinguish whether $B$ is false (code bug!) or the SMT solver merely lost the logical bridge.
4. If $A$, $B$, and $C$ pass individually yet time out together, you have context pollution—time to apply **lemmas**, **`calc`**, and **opacity** [26].

---

## 2. Step-by-Step Case Study: Stabilizing Proofs with Lemmas, `calc`, and `opaque`

Consider a sorted priority queue where we must prove that concatenating two sorted blocks `a` and `b` (with `a[|a|-1] <= b[0]`) preserves sortedness and the invariant `ValidState`.

### Original Problem: Polluted Context
If `ValidState`, `SortedSeq`, and 3 other predicates are all open in the main method `AppendBlock`, Z3 unfolds every `forall` simultaneously at every slice operation (`a + b`), easily blowing past `rlimit` with millions of spurious instantiations!

### Step 1 — Isolate Sequence Reasoning in a Dedicated `lemma`
We extract the concatenation proof into `LemmaConcatSorted` [26, 33]:

```dafny
predicate SortedSeq(s: seq<int>)
{
  forall i, j :: 0 <= i < j < |s| ==> s[i] <= s[j]
}

// Isolated lemma: caller does NOT see the internal 'forall' or if/else branches!
lemma LemmaConcatSorted(a: seq<int>, b: seq<int>)
  requires SortedSeq(a) && SortedSeq(b)
  requires |a| == 0 || |b| == 0 || a[|a|-1] <= b[0]
  ensures SortedSeq(a + b)
{
  var c := a + b;
  forall i, j | 0 <= i < j < |c|
    ensures c[i] <= c[j]
  {
    if j < |a| {
      assert c[i] == a[i] && c[j] == a[j];
    } else if i >= |a| {
      assert c[i] == b[i - |a|] && c[j] == b[j - |a|];
    } else {
      // Explicit chained step connecting a[i] <= a[last] <= b[0] <= b[j - |a|]
      calc <= {
        c[i];
        == a[i];
        <= a[|a|-1];
        <= b[0];
        <= b[j - |a|];
        == c[j];
      }
    }
  }
}
```
Notice the **`calc <=`** block above: it guides the SMT solver step by step through the inequality chain, preventing Z3 from blindly pairing all indices of `a` and `b`!

### Step 2 — Hide Heavy Predicates with `opaque` & Scope with `assert ... by { ... }`
We mark `ValidState` as **`opaque`** (in older Dafny versions: `{:opaque}`) and reveal its definition only inside a local `by { ... }` scope [26]:

```dafny
opaque predicate ValidState(s: seq<int>, limit: int)
{
  |s| <= limit && SortedSeq(s) && (forall i :: 0 <= i < |s| ==> s[i] >= 0)
}

method AppendBlock(s: seq<int>, tail: seq<int>, limit: int) returns (res: seq<int>)
  requires ValidState(s, limit) && ValidState(tail, limit)
  requires |s| + |tail| <= limit
  requires |s| == 0 || |tail| == 0 || s[|s|-1] <= tail[0]
  ensures ValidState(res, limit)
{
  res := s + tail;
  // Everything inside "by { ... }" stays local to the braces: the rest of the method stays clean!
  assert ValidState(res, limit) by {
    reveal ValidState();
    LemmaConcatSorted(s, tail);
  }
}
```

---

## 3. Stabilization in Frama-C / WP (C + ACSL) & Measuring with `rlimit`

The exact same philosophy applies to **Frama-C/WP** using ACSL **`lemma`** declarations and **`-wp-split`** goal splitting [35]:

```c
/*@
  lemma sum_step:
    \forall integer n; n >= 0 ==> ((n + 1) * (n + 2)) / 2 == (n * (n + 1)) / 2 + (n + 1);
*/
```
```bash
# Dafny: set deterministic resource budget and export per-VC consumption to CSV
dafny verify --resource-limit 1000000 --log-format csv append_block.dfy

# Frama-C/WP: split large conjunctions into sub-goals and run multiple provers
frama-c -wp -wp-split -wp-timeout 5 -wp-prover alt-ergo,z3,cvc5 module.c
```

Typical resource consumption before vs. after modular refactoring [26]:
```text
# Before (1 monolithic method with open predicates):
AppendAndValidate: TIMEOUT (resource count > 10,000,000)

# After (ValidState opaque + LemmaConcatSorted + calc + assert by):
LemmaConcatSorted: verified (resource count: 14,200)
AppendBlock:       verified (resource count:  9,850)
```
The cost drops by over **400x**, eliminating random CI flakiness [26]!

---

## Common Pitfalls

1. **Raising the global *timeout* as the default fix:** Passing `--verification-time-limit 120` only masks context pollution; renaming one variable can push the proof past 120 s as well (*butterfly effect*) [6, 26].
2. **Leaving a temporary `assume` inside `by { ... }`:** During bisection debugging, some engineers insert `assume` to skip a block. Always audit the codebase for `assume` before finalizing any deliverable!
3. **Monolithic 150-line functions:** If a function has 4 sequential loops, extract each phase into a helper method with clean `requires`/`ensures` contracts.

---

## Lab Guide (Week 10 — Final Part)

1. Take a verified function from Week 9/10 (e.g., `BinarySearch`, partition, or merging sorted sequences) and **deliberately provoke** instability or slowdown by nesting 3–4 open predicates with quantifiers [26].
2. Apply in order:
   * `assert` bisection to pinpoint which sub-goal consumes the largest budget;
   * Extraction of a helper **lemma** (`lemma`) with a `calc` block and `assert ... by { ... }` [26, 33];
   * Marking heavy predicates with `opaque` / `reveal` (or `-wp-split` in Frama-C/WP) [26, 35].
3. Compare `resource count` (via `--log-format csv`) before and after refactoring and record the stability gain.

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
