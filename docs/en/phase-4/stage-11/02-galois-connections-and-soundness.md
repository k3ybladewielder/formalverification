# 02 — Galois Connections & Soundness Theorem

[Stage 11 Index](./README.md) | [Previous: 01 — Complete Lattices, Fixed Points & Collecting Semantics](./01-complete-lattices-and-fixed-points.md) | [Next: 03 — Spectrum of Abstract Domains: Non-Relational & Relational](./03-abstract-domains-spectrum.md)

---

In the previous module, we concluded that concrete collecting semantics $\mathcal{C} = \mathcal{P}(\Sigma)$ is theoretically ideal but uncomputable in practice: concrete sets can hold millions or infinitely many states, and Kleene iteration may never terminate [1, 3]. To make analysis feasible, we must replace huge concrete sets with **compact abstract descriptions**—for example, replacing the set $\{ -3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7 \}$ with the simple pair of numbers $[-3, 7]$.

An immediate question follows: if the analyzer executes instructions over $[-3, 7]$ instead of executing over the program's real values, **how can we be mathematically certain that we have not "missed" any real error case?** Patrick and Radhia Cousot's (1977) answer is the **Galois Connection**: a formal two-way bridge between the concrete world and the abstract world that turns the guarantee against false negatives (*soundness*) into an algebraic theorem proved once and for all [3, 43].

---

## Core Concepts & Terminology

### 1. The Abstract World and the $(\alpha, \gamma)$ Bridge

* **Abstract Domain $(A, \sqsubseteq^\sharp, \sqcup^\sharp, \sqcap^\sharp, \bot^\sharp, \top^\sharp)$:**
  A lattice (or pre-order with equivalent operators) whose elements represent entire families of concrete states compactly on a computer [3, 43]. The superscript $\sharp$ (*sharp*) simply reminds us that we are operating in the **abstract world**, rather than over concrete sets.
  * **How to read this in plain English:** $\sqsubseteq^\sharp$ reads as *"is abstractly more precise than"*; $\sqcup^\sharp$ is the abstract *join*; $\sqcap^\sharp$ is the abstract *meet*.
  * **Immediate numerical example:** In the interval domain, $[1, 4] \sqsubseteq^\sharp [0, 10]$, $[1, 2] \sqcup^\sharp [8, 9] = [1, 9]$, and $[0, 5] \sqcap^\sharp [3, 8] = [3, 5]$.

* **Abstraction Function ($\alpha : C \to A$):**
  Takes a concrete set $c \in C$ and returns the **best (least / tightest)** abstract summary in $A$ that covers all of $c$ [3, 43].
  * **How to read this in plain English:** $\alpha(c)$ reads as *"the optimal abstraction of concrete set $c$"*.
  * **Immediate numerical example:** For the concrete set $c = \{-3, 2, 7\}$, the smallest integer interval containing all three numbers is $\alpha(\{-3, 2, 7\}) = [-3, 7]$.

* **Concretization Function ($\gamma : A \to C$):**
  Takes an abstract element $a \in A$ and returns the **exact set of all concrete states** represented by that summary [3, 43].
  * **How to read this in plain English:** $\gamma(a)$ reads as *"the concretization (real meaning) of $a$"*.
  * **Immediate numerical example:** $\gamma([-3, 7]) = \{-3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7\}$. Note that $\gamma(\alpha(\{-3, 2, 7\}))$ gained the numbers $\{-2, -1, 0, 1, 3, 4, 5, 6\}$ that were not in the original set!

* **Galois Connection $(C, \sqsubseteq) \underset{\alpha}{\overset{\gamma}{\rightleftarrows}} (A, \sqsubseteq^\sharp)$:**
  A pair of monotone functions $(\alpha, \gamma)$ connecting the concrete world $C$ to the abstract world $A$ and satisfying the **adjunction condition** [3, 43]:
  $$\forall c \in C,\; \forall a \in A : \quad \alpha(c) \sqsubseteq^\sharp a \iff c \sqsubseteq \gamma(a)$$
  * **How to read this in plain English:** *"Saying that the optimal summary of $c$ fits inside abstract element $a$ ($\alpha(c) \sqsubseteq^\sharp a$) is **strictly equivalent** to saying that all real elements of $c$ belong to the concrete meaning of $a$ ($c \sqsubseteq \gamma(a)$)."*

* **Galois Insertion:**
  A special case of a Galois Connection in which $\alpha(\gamma(a)) = a$ for all $a \in A$ (i.e., no two distinct abstract elements have the same concretization—no redundant "synonyms" in the abstract domain). Example: for integer intervals, $\alpha(\gamma([2, 5])) = \alpha(\{2, 3, 4, 5\}) = [2, 5]$.

### 2. Transformers, *Soundness*, and Completeness

* **Abstract Transformer ($F^\sharp : A \to A$):**
  The algorithm written inside the static analyzer that simulates an instruction (such as `+`, `*`, `if`) directly over abstract elements $a \in A$, without ever expanding $\gamma(a)$ [3, 43].

* **Best Abstract Transformer ($\alpha \circ F \circ \gamma$):**
  The ideal transformer that concretizes $a$ via $\gamma(a)$, applies the exact transformer $F$ to all elements, and re-abstracts the result with $\alpha$ [3, 43].
  * **How to read this in plain English:** $(\alpha \circ F \circ \gamma)(a) = \alpha(F(\gamma(a)))$ reads as *"expand $a$ into real values, execute the real program over them, and take the optimal summary of the output"*. Since $\gamma(a)$ may be infinite, we implement direct rules $F^\sharp$ that over-approximate this ideal.

* ***Soundness* (Conservative Correctness / Zero False Negatives):**
  Mathematical guarantee that the final abstract result covers **100% of reachable real states**: $\text{lfp } F \sqsubseteq \gamma(\text{lfp } F^\sharp)$ [1, 3, 43]. If the analyzer reports no error, it is mathematically impossible for an error to occur in a real execution (within model assumptions).

* **False Alarm (False Positive):**
  When the analyzer warns of a potential error because $\gamma(a)$ contains a forbidden value (e.g., $0$ as a divisor), yet that value is merely a "ghost state" created by approximation and never occurs in the real execution $\text{lfp } F$.

* **Completeness (Exact Precision):**
  Total absence of precision loss relative to the abstraction: $\alpha(F(c)) = F^\sharp(\alpha(c))$ (*backward completeness*) or $F(\gamma(a)) = \gamma(F^\sharp(a))$ (*forward completeness*). In practice, due to computational limits and Rice's Theorem, general static analyzers **give up completeness to guarantee *soundness* and termination** [1, 3].

---

## 1. Numerical Anatomy of a Galois Connection (Step by Step)

Let us concretely validate the Galois Connection definition between the concrete domain $C = (\mathcal{P}(\mathbb{Z}), \subseteq)$ and the abstract Interval domain $A = \{\bot^\sharp\} \cup \{ [l, u] \mid l \in \mathbb{Z} \cup \{-\infty\},\; u \in \mathbb{Z} \cup \{+\infty\},\; l \le u \}$:

* **Abstraction:** $\alpha(\emptyset) = \bot^\sharp$; for $S \neq \emptyset$, $\alpha(S) = [\inf S,\; \sup S]$.
* **Concretization:** $\gamma(\bot^\sharp) = \emptyset$; for $[l, u]$, $\gamma([l, u]) = \{ z \in \mathbb{Z} \mid l \le z \le u \}$.

### Step-by-Step Verification of the Adjunction: $\alpha(c) \sqsubseteq^\sharp a \iff c \sqsubseteq \gamma(a)$

Take the concrete set **$c = \{-3, 2, 7\}$**.
1. Compute its optimal abstraction:
   $$\alpha(\{-3, 2, 7\}) = [\min\{-3, 2, 7\},\; \max\{-3, 2, 7\}] = [-3, 7]$$
2. Compute the concretization of that interval:
   $$\gamma([-3, 7]) = \{-3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7\}$$

Now test the equivalence $\alpha(c) \sqsubseteq^\sharp a \iff c \subseteq \gamma(a)$ on **two candidates** for $a$:

* **Test 1 (True Case): $a = [-5, 10]$**
  * *Left-Hand Side ($\alpha(c) \sqsubseteq^\sharp a$):* $[-3, 7] \sqsubseteq^\sharp [-5, 10]$? Check endpoints: $-5 \le -3$ (true) and $7 \le 10$ (true) $\implies$ **True**.
  * *Right-Hand Side ($c \subseteq \gamma(a)$):* $\{-3, 2, 7\} \subseteq \{-5, -4, \dots, 10\}$? All three numbers lie between $-5$ and $10$ $\implies$ **True**.
  * *Result:* True $\iff$ True!

* **Test 2 (False Case): $a = [0, 7]$**
  * *Left-Hand Side ($\alpha(c) \sqsubseteq^\sharp a$):* $[-3, 7] \sqsubseteq^\sharp [0, 7]$? Check: $0 \le -3$ is **False**!
  * *Right-Hand Side ($c \subseteq \gamma(a)$):* $\{-3, 2, 7\} \subseteq \{0, 1, \dots, 7\}$? Since $-3 \notin \{0, \dots, 7\}$, this is **False**!
  * *Result:* False $\iff$ False!

### What Does the Adjunction Give Us Automatically?

From this single equivalence, four fundamental properties follow immediately [3, 43]:
1. **Extensiveness ($\forall c.\; c \subseteq \gamma(\alpha(c))$):** Choose $a = \alpha(c)$ in the adjunction; since $\alpha(c) \sqsubseteq^\sharp \alpha(c)$ always holds, it follows that $c \subseteq \gamma(\alpha(c))$. In our example: $\{-3, 2, 7\} \subseteq \{-3, -2, \dots, 7\}$. **Abstracting never loses real states!**
2. **Reductiveness ($\forall a.\; \alpha(\gamma(a)) \sqsubseteq^\sharp a$):** Over integer intervals, equality $\alpha(\gamma(a)) = a$ even holds (Galois Insertion).
3. **Uniqueness of the adjoint:** Given $\gamma$, there exists **a unique** optimal function $\alpha(c) = \bigsqcap^\sharp \{ a \in A \mid c \subseteq \gamma(a) \}$.
4. **Abstract *Join* Introduces Spurious States:** If $a_1 = [1, 2]$ ($\{1, 2\}$) and $a_2 = [10, 11]$ ($\{10, 11\}$), then:
   $$a_1 \sqcup^\sharp a_2 = [1, 11] \implies \gamma([1, 11]) = \{1, 2, \mathbf{3, 4, 5, 6, 7, 8, 9}, 10, 11\} \supsetneq \gamma(a_1) \cup \gamma(a_2)$$
   The integers $\{3, \dots, 9\}$ are **spurious states**: if `100 / (x - 5)` follows the *join*, the analyzer sees `5` inside `[1, 11]` and emits a **false alarm**—preserving *soundness* at the cost of completeness!

---

## 2. The Fundamental Approximation Theorem (*Soundness*)

How do we guarantee that running an arbitrary sequence of instructions and loops in the abstract domain $A$ with $F^\sharp$ yields a safe result with respect to the real program $F$? [3, 43]

```mermaid
flowchart LR
    A1["a (Abstract State)"] -->|"F# (Abstract Step)"| A2["F#(a) (Abstract Output)"]
    A1 -->|"gamma"| C1["gamma(a) (Real States)"]
    C1 -->|"F (Concrete Step)"| C2["F(gamma(a)) (Concrete Output)"]
    A2 -->|"gamma"| C3["gamma(F#(a)) (Output Concretization)"]
    C2 -.->|"Must be subset <= (Local Soundness)"| C3
```

### 2.1 Local *Soundness* Condition

An abstract transformer $F^\sharp : A \to A$ is **locally *sound*** with respect to $F : C \to C$ if and only if it satisfies either of two equivalent inequalities [3, 43]:

$$\alpha(F(\gamma(a))) \sqsubseteq^\sharp F^\sharp(a) \quad \Longleftrightarrow \quad F(\gamma(a)) \subseteq \gamma(F^\sharp(a)) \qquad (\forall a \in A)$$

* **How to read this in plain English:** *"If you take any abstract summary $a$, expand all concrete states $\gamma(a)$, execute the real command $F$ on them, and then look where the abstract transformer $F^\sharp(a)$ landed, **every real outcome must fit inside $\gamma(F^\sharp(a))$**."*

### 2.2 Explicit Example: *Sound* Transformer vs. *Unsound* Transformer

**Case A — Operation `x = x + 1` in the Signs Domain $S$:**
Suppose before the instruction we know that $x$ is negative ($a = \text{<0}$, so $\gamma(\text{<0}) = \{\dots, -3, -2, -1\}$).
The concrete result after `x + 1` is:
$$F_{\text{+1}}(\gamma(\text{<0})) = \{\dots, -2, -1, \mathbf{0}\}$$
* ***Unsound* Transformer (Analyzer Bug):** A careless programmer writes the rule *"negative plus one remains negative"*: $F^\sharp_{\text{bug}}(\text{<0}) = \text{<0}$.
  * Testing the condition: $F_{\text{+1}}(\gamma(\text{<0})) = \{\dots, -2, -1, \mathbf{0}\} \not\subseteq \{\dots, -2, -1\} = \gamma(\text{<0})$!
  * The value **`0` escaped!** If the next line is `10 / x`, the analyzer will report the program safe and **miss a real division by zero (False Negative)**!
* ***Sound* Transformer (Correct):** Since the concrete outcome contains negative numbers and also `0`, the smallest summary in $S$ is $\alpha(\{\dots, -2, -1, 0\}) = \text{<=0}$. Thus, $F^\sharp_{\text{sound}}(\text{<0}) = \text{<=0}$, and $F_{\text{+1}}(\gamma(\text{<0})) \subseteq \gamma(\text{<=0})$ holds cleanly!

**Case B — Disequality Guard `assume(x != 5)` in Intervals:**
Suppose $x \in [0, 10]$ and the program tests `if (x != 5)`. Concretely, $\{0, 1, 2, 3, 4, 6, 7, 8, 9, 10\}$ remain.
* ***Unsound* Transformer:** Picking only $[0, 4]$ (drops $\{6, \dots, 10\}$) or $[6, 10]$ (drops $\{0, \dots, 4\}$).
* ***Sound* Transformer (Correct):** Since the interval domain cannot punch a "hole" in the middle of $[0, 10]$, the only *sound* answer is to return $[0, 10]$ intact ($\alpha(\{0..4, 6..10\}) = [0, 10]$)!

**Case C — 8-Bit Machine Arithmetic (`unsigned char x = x + 1`):**
Suppose `x` is an 8-bit unsigned integer (`uint8_t`, range $[0, 255]$) in the interval $a = [250, 255]$, so $\gamma(a) = \{250, 251, 252, 253, 254, 255\}$. In C, adding `1` to `255` *wraps around* to `0`, so the exact concrete output is:
$$F_{\text{+1}}(\gamma(a)) = \{251, 252, 253, 254, 255, \mathbf{0}\}$$
* ***Unsound* Transformer:** Using mathematical arithmetic without overflow checking yields $[251, 256]$, or clamping at $255$ yields $[251, 255]$. In both cases, **`0` is missing** (if the code tests `if (x == 0)`, the analyzer will think the branch is dead code!).
* ***Sound* Transformer:** Upon detecting $b + 1 = 256 > 255$, the analyzer takes the optimal abstraction of $\{0, 251..255\}$, returning $[0, 255]$ (or taking the join of two intervals $[0, 0] \sqcup^\sharp [251, 255] = [0, 255]$).

### 2.3 Galois Connection vs. Galois Insertion (Practical Example)

When an abstraction has **two different elements representing the exact same real numbers**, we have a Galois Connection that is **not** a Galois Insertion.
* **Example:** In the domain of Intervals over even integers (`2k`), or an interval domain extended with redundant "positive/negative" tags, suppose $[1, 3]$ and $[2, 2]$ both represent the same set $\{2\}$ of even integers!
* For $[1, 3]$ restricted to even numbers: $\gamma([1, 3]) = \{2\}$, yet $\alpha(\gamma([1, 3])) = \alpha(\{2\}) = [2, 2] \neq [1, 3]$! Note that $[2, 2] \sqsubseteq^\sharp [1, 3]$ (reductiveness), even though equality fails.
* For standard integer intervals over $\mathbb{Z}$, $\alpha(\gamma([l, u])) = [l, u]$ always holds—forming a clean **Galois Insertion** with no redundant elements.

### 2.4 Global *Soundness* Theorem (Fixed Point)

Let $(C, \sqsubseteq) \underset{\alpha}{\overset{\gamma}{\rightleftarrows}} (A, \sqsubseteq^\sharp)$ be a Galois Connection, and let $F : C \to C$ and $F^\sharp : A \to A$ be monotone functions such that $F \circ \gamma \sqsubseteq \gamma \circ F^\sharp$. Then [3, 43]:

1. **For any abstract post-fixpoint $a \in A$ ($F^\sharp(a) \sqsubseteq^\sharp a$):**
   $$\text{lfp } F \sqsubseteq \gamma(a)$$
2. **In particular, for the least abstract fixed point:**
   $$\alpha(\text{lfp } F) \sqsubseteq^\sharp \text{lfp } F^\sharp \quad \text{and} \quad \text{lfp } F \sqsubseteq \gamma(\text{lfp } F^\sharp)$$

* **How to read this in plain English:** *"If each abstract instruction $F^\sharp_{op}$ is locally sound and the analyzer finds a stabilized state $a$ (a post-fixpoint where applying one more step stays inside $a$), then **every real reachable state of the program ($\text{lfp } F$) is guaranteed to lie inside $\gamma(a)$**."*

**3-Step Proof (via Knaster–Tarski):**
Suppose the analyzer found a post-fixpoint $a$ satisfying $F^\sharp(a) \sqsubseteq^\sharp a$.
1. Since $\gamma$ is monotone, applying $\gamma$ to both sides preserves the order: $\gamma(F^\sharp(a)) \sqsubseteq \gamma(a)$.
2. By the local *soundness* condition, $F(\gamma(a)) \sqsubseteq \gamma(F^\sharp(a))$. Combining (1) and (2) by transitivity:
   $$F(\gamma(a)) \sqsubseteq \gamma(a)$$
3. This means precisely that $\gamma(a)$ is a **post-fixpoint of $F$** in the concrete domain! By the Knaster–Tarski Theorem ($\text{lfp } F$ is less than or equal to every post-fixpoint of $F$), we conclude $\text{lfp } F \sqsubseteq \gamma(a)$ [3, 43]. $\blacksquare$

**Numerical example of modular composition (`if/else`):**
Consider $x \in [0, 10]$ before `if (x < 4) y = x + 10; else y = x - 2;`.
* True branch: guard `x < 4` filters $[0, 10] \sqcap^\sharp (-\infty, 3] = [0, 3]$; adding $+10$ gives $y \in [10, 13]$.
* False branch: guard `x >= 4` filters $[0, 10] \sqcap^\sharp [4, +\infty) = [4, 10]$; subtracting $-2$ gives $y \in [2, 8]$.
* Join after `if/else`: $y \in [10, 13] \sqcup^\sharp [2, 8] = [2, 13]$.
* *Soundness* check: concretely, if $x \in \{0,1,2,3\}$ then $y \in \{10,11,12,13\}$; if $x \in \{4..10\}$ then $y \in \{2..8\}$. Thus the real values are $\{2..8, 10..13\}$, which are 100% contained in $\gamma([2, 13])$ (with only `9` as a spurious state introduced by the *join*)!

> [!IMPORTANT]
> **Why this proof underpins the entire industry:** We never need to prove the correctness of an entire program at analysis time. We prove **once**, inside the analyzer's implementation (such as Frama-C/Eva or IKOS), that each elementary operator (`+`, `*`, `assume`) is locally *sound*. Composition across loops and function calls inherits *soundness* automatically via the theorem above!

---

## 3. What When No Galois Connection Exists? (Convex Polyhedra)

A subtle yet important result is that **some highly useful abstract domains do not have an abstraction function $\alpha$** [3, 43].

Consider the domain of **Convex Polyhedra** (finite intersections of linear half-spaces, such as polygons in the 2D plane) and the concrete set of points inside the unit disk:
$$c = \{ (x, y) \in \mathbb{R}^2 \mid x^2 + y^2 \le 1 \}$$
Every polyhedron has a **finite** number of straight edges. An octagon circumscribed around the circle is more precise than a square; a 16-sided polygon is more precise than the octagon; a 1000-sided polygon is even more precise—**there is no single minimal polyhedron containing the circle**, so $\alpha(c)$ does not exist!

**How do we maintain *soundness* without $\alpha$?** Cousot & Cousot (1992) showed that the 3-line proof in Section 2.4 uses **only $\gamma$ (monotone)** and the condition $F(\gamma(a)) \sqsubseteq \gamma(F^\sharp(a))$! We do not need $\alpha$ to guarantee *soundness* ($\text{lfp } F \sqsubseteq \gamma(a)$). We merely lose the unique notion of "best abstract transformer" $\alpha \circ F \circ \gamma$, requiring the domain author to define $F^\sharp$ rules that are precise enough in practice.

---

## 4. Common Pitfalls & Engineering Mistakes

* **Violating *Soundness* on Machine Arithmetic (32-Bit *Wraparound*):**
  In C, a 32-bit `unsigned int x` with $x \in [0, 2^{32}-1]$ *wraps around* modulo $2^{32}$ when adding `1`. If the analyzer uses mathematical arithmetic in $\mathbb{Z}$ and returns $[1, 2^{32}]$ without wrapping modulo $2^{32}$ to $[0, 2^{32}-1]$, the real outcome $0$ (when $x = 2^{32}-1$) is left out! The concretization $\gamma$ must model the exact binary machine semantics of the target language (bit width, signedness, and Undefined Behavior) [11, 43].
* **Forgetting That *Soundness* Depends on Assumptions:**
  The guarantee $\text{lfp } F \sqsubseteq \gamma(a)$ assumes that the concrete model $F$ reflects the real system [1, 11]. If an ACSL *stub* promises `ensures \result >= 0;` for an external C function that can actually return `-1` on error, the analyzer is *sound* relative to the *stub*, but *unsound* relative to the real program!
* **Breaking Monotonicity in Special-Case Rules:**
  If $a_1 \sqsubseteq^\sharp a_2$ (for instance $[5, 5] \sqsubseteq^\sharp [0, 10]$), any special rule for constants must satisfy $F^\sharp([5, 5]) \sqsubseteq^\sharp F^\sharp([0, 10])$. Handling special cases ad hoc without checking monotonicity introduces subtle regressions in fixed-point iterations.

---

## 5. Hands-On Lab (Week 21 — Part 2)

1. **Full Adjunction Verification in Signs:** For $S = \{\bot, <0, =0, >0, \le 0, \ge 0, \neq 0, \top\}$ and $C = \mathcal{P}(\mathbb{Z})$:
   * Write the explicit definitions of $\alpha(X)$ and $\gamma(s)$.
   * Verify for $c = \{-4, -1\}$ and $s \in \{<0, \le 0, \neq 0, >0\}$ that $\alpha(c) \sqsubseteq^\sharp s \iff c \subseteq \gamma(s)$.
   * Construct the full $8 \times 8$ table of abstract addition $+^\sharp$ in Signs (e.g., $(<0) +^\sharp (>0) = \top$) and verify $F_{+}(\gamma(s_1), \gamma(s_2)) \subseteq \gamma(s_1 +^\sharp s_2)$.
2. **Empirical Galois Test in Python:** Implement `alpha(S)` and `gamma(interval)` over finite sets in $[-20, 20]$ and validate with automated assertions that `S <= gamma(alpha(S))` and `gamma(a) | gamma(b) <= gamma(join(a, b))` hold for randomly generated pairs, printing the spurious states added by `join`.

---

## References

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))

---

## Navigation

* **Previous:** [01 — Complete Lattices, Fixed Points & Collecting Semantics](./01-complete-lattices-and-fixed-points.md)
* **Up:** [Stage 11 Index](./README.md)
* **Next:** [03 — Spectrum of Abstract Domains: Non-Relational & Relational](./03-abstract-domains-spectrum.md)
