# 04 — TPTP Format & Axiom Sanity Checks

[Stage Index](./README.md) | [Previous: 03 — Given Clause Algorithm, Vampire (AVATAR/ALASCA) & E Prover](./03-given-clause-vampire-e-prover.md) | [Next Stage: 05 — Deductive Program Verification (*Auto-Active*) →](../stage-05/README.md)

---

Imagine this catastrophic production scenario: you formalize 15 access-control rules for your company in TPTP (`admin`, `guest`, `can_write`, `can_delete`) and submit to Vampire the conjecture *"no guest can delete the production database"*. Vampire replies **`SZS status Theorem`** in **2 milliseconds**! You celebrate—until you discover that two of your axioms fell into a hidden contradiction (`admin(root)` alongside `guest(root)`), making the entire specification inconsistent.

In classical logic, an inconsistent axiom base proves **absolutely anything**—including `1 = 0` or that your system is secure when it is not (*Principle of Explosion*) [31]. Worse still, there is a subtler failure called **domain collapse**, where the axioms do *not* contradict each other, yet force a tiny universe with **1 single element** where everything equals everything! That is why writing professional **TPTP** files always requires running a mandatory battery of **sanity checks** with Vampire and **Mace4** [31].

---

## Core Concepts & Terminology

* **TPTP (*Thousands of Problems for Theorem Provers*):** The international standard input/output format for ATPs, with three main dialects [17, 19, 31]:
  * `cnf`: Pure Clausal Normal Form (no explicit quantifiers; every uppercase variable is $\forall$).
  * `fof`: Untyped *First-Order Form* (`!` $\forall$, `?` $\exists$, `&` $\land$, `|` $\lor$, `~` $\neg$, `=>` $\rightarrow$, `<=>` $\leftrightarrow$, `!=` $\neq$).
  * `tff`: *Typed First-Order Form* with explicit sorts (`$tType`, `$o`, `$int`, `$real` and arithmetic `$sum`, `$difference`, `$less`, `$greatereq`).
* **Uppercase/Lowercase Rule in TPTP:** Strict Prolog-style syntactic convention! Identifiers starting with **UPPERCASE** (`X`, `User`, `U`) are **variables**; identifiers starting with **lowercase** (`alice`, `root`, `zero`) are **constants, functions, or predicates**.
* **SZS Ontology:** Standardized prover verdicts [17]:
  * `Theorem`: $S_0 = \Gamma \cup \{\neg C\}$ was refuted ($\Gamma \models C$).
  * `CounterSatisfiable`: axioms $\Gamma$ hold in some model where conjecture $C$ is **false** ($C$ is invalid!).
  * `Satisfiable` / `Unsatisfiable`: verdict when there is no `conjecture` (or in `cnf` files).
* **Principle of Explosion (*Ex Falso Quodlibet*):** Law of classical logic stating that from a contradiction ($\bot$) any proposition $C$ follows:

  $$\bot \;\models\; C \quad \text{for every formula } C$$

  * **How to read in plain English:** If the axioms imply falsehood ($\bot$), then any statement $C$—whether true or absurd—is automatically a logical consequence of those axioms.
  * **Concrete example:** If we have both `can_write(root)` and `~can_write(root)`, we can prove `2 + 2 = 5` or `alice = bob` by immediate binary resolution!
* **Domain Collapse:** A subtle modeling error where the axioms do **not** prove `$false`, yet force the domain to have cardinality $|D| = 1$ (every object in the universe equals every other: $\forall x, y.\, x = y$) [31].
* **Finite Model Finder (`Mace4` / `vampire --mode casc_sat`):** A tool that searches for concrete finite structures ($|D| = 1, 2, 3, \dots$) satisfying the axioms—used both to find counterexamples and to **prove that your axioms admit a genuine model with $|D| \ge 2$** [5, 31].

---

## 1. TPTP Syntax Quick Reference (`cnf`, `fof`, `tff`)

| Construct | Math | `fof` / `tff` Syntax | `cnf` Syntax |
| :--- | :--- | :--- | :--- |
| For all / Exists | $\forall x,\; \exists y$ | `![X]: (...)`, `?[Y]: (...)` | Implicit `X` variables ($\forall$) |
| And / Or / Not | $\land,\; \lor,\; \neg$ | `&`, `\|`, `~` | Separate clauses / `\|` / `~` |
| Implies / Iff | $\rightarrow,\; \leftrightarrow$ | `=>`, `<=>` | *(Not present; already clausified)* |
| Equal / Not equal | $=,\; \neq$ | `=`, `!=` | `=`, `!=` |
| `tff` sorts | Boolean / Integer | `$o`, `$int`, `$tType` | *(Untyped)* |
| `tff` arithmetic | $+,\; <,\; \ge$ | `$sum(A,B)`, `$less(A,B)`, `$greatereq(A,B)` | *(Not applicable)* |

### Executable `tff` and `cnf` Examples
Save as `rbac_tff.p`:
```prolog
tff(user_type, type, user: $tType).
tff(alice_decl, type, alice: user).
tff(bob_decl, type, bob: user).
tff(level_decl, type, level: user > $int).
tff(can_delete_decl, type, can_delete: user > $o).

tff(ax_distinct, axiom, alice != bob).
tff(ax_alice, axiom, level(alice) = 10).
tff(ax_bob, axiom, level(bob) = 2).
tff(ax_policy, axiom, ![U: user]: (can_delete(U) <=> $greatereq(level(U), 5))).

tff(conj_policy, conjecture, can_delete(alice) & ~can_delete(bob)).
```
And the direct `cnf` equivalent (`socrates_cnf.p`—already negating the conjecture as `negated_conjecture`):
```prolog
cnf(ax_rule, axiom, ~human(X) | mortal(X)).
cnf(ax_fact, axiom, human(socrates)).
cnf(conj_neg, negated_conjecture, ~mortal(socrates)).
```
Prover output:
```bash
$ vampire --mode casc -t 5 rbac_tff.p
% SZS status Theorem for rbac_tff

$ eprover --auto socrates_cnf.p
% SZS status Unsatisfiable for socrates_cnf
```

---

## 2. Four-Test Protocol for Axiom Sanity Checks

Before accepting any theorem over a new axiom set $\Gamma$, always run these 4 checks [31]:

```mermaid
flowchart TD
    AX["Axiom Base Gamma"] --> T1["Test 1: Conjecture $false (Explosion)"]
    T1 -->|"SZS status Theorem"| ERR1["CRITICAL: Inconsistent Axioms! Fix Gamma"]
    T1 -->|"Timeout / CounterSatisfiable"| T2["Test 2: Absurd Conjecture (e.g., a = b)"]
    T2 -->|"SZS status Theorem"| ERR2["WARNING: Contradiction or Domain Collapse (|D|=1)!"]
    T2 -->|"Not proved"| T3["Test 3: Find Finite Model (Mace4 / casc_sat with |D| >= 2)"]
    T3 -->|"Model found"| T4["Test 4: Prove Real Conjectures"]
    T3 -->|"No finite model"| WARN["Verify whether Gamma requires infinite domain (e.g., Peano)"]
    T4 --> OK(["Audited and Trustworthy SZS status Theorem"])
```

---

## 3. Real Test 1: Catching Axiom Explosion (`$false`)

Save `policy_explosion.p` with a hidden conflict between access roles:

```prolog
% policy_explosion.p — Contains a hidden contradiction!
fof(ax1, axiom, ![U]: (admin(U) => can_write(U))).
fof(ax2, axiom, ![U]: (guest(U) => ~can_write(U))).
fof(ax3, axiom, admin(root)).
fof(ax4, axiom, ![U]: (guest(U) | admin(U))).
% Accidental bug: root was also granted the guest role!
fof(ax5, axiom, guest(root)).

% Sanity test 1: ask whether the axioms prove absurdity ($false)
fof(sanity_false, conjecture, $false).
```
Annotated Vampire output:
```bash
$ vampire --mode casc -t 5 policy_explosion.p
% SZS status Theorem for policy_explosion
% ...
% cnf: admin(root), ~admin(X) | can_write(X), guest(root), ~guest(X) | ~can_write(X) -> $false
```
**CRITICAL FAILURE!** The axioms proved `$false`. Any absurd conjecture (`alice = bob` or `~can_write(alice)`) would falsely return `Theorem` by *Ex Falso Quodlibet*! Removing `ax5` (and setting `guest(bob)` instead of `guest(root)`) causes Test 1 to stop proving `$false` and return `CounterSatisfiable` / `Timeout`.

---

## 4. Real Test 2: Catching Domain Collapse ($|D| = 1$) in Mace4 & Vampire

Now consider `queue_collapse.p`, which **passes** Test 1 (it does not prove `$false`!), yet forces every object to collapse to `nil`:

```prolog
% queue_collapse.p — Passes the $false test, but only admits a model with |D| = 1!
fof(ax_nil, axiom, ![X]: head(X) = nil).
fof(ax_inj, axiom, ![X, Y]: (head(X) = head(Y) => X = Y)).

% Test 3: require at least 2 distinct elements in the domain
fof(at_least_two, axiom, ?[X, Y]: X != Y).
```
Running `--mode casc_sat` in Vampire:
```bash
$ vampire --mode casc_sat -t 5 queue_collapse.p
% SZS status Unsatisfiable for queue_collapse
```
And running the same model in **Mace4** (`queue_test.in`):
```prolog
formulas(assumptions).
  all x (head(x) = nil).
  all x all y (head(x) = head(y) -> x = y).
end_of_list.
```
```bash
$ mace4 -n 1 -N 4 -f queue_test.in
============================== MODEL =================================
interpretation( 1, [number=1, seconds=0], [
    function(nil, [ 0 ]),
    function(head(_), [ 0 ])
]).
============================== end of model ==========================

$ mace4 -n 2 -f queue_test.in
Exiting with failure (SEARCH FAILED)
```
**Diagnosis:** A model exists only for `|D| = 1`! Once we fix `ax_nil` (for example, allowing elements other than `nil` and removing the global constancy axiom `head(X) = nil`), Mace4 immediately finds a healthy model with $|D| = 2$:
```text
============================== MODEL =================================
interpretation( 2, [number=1, seconds=0], [
    function(nil, [ 0 ]),
    function(head(_), [ 0, 1 ])
]).
============================== end of model ==========================
```
That concrete model irrefutably proves your axioms are consistent **and** support multiple distinct objects [31]!

---

## Common Pitfalls

1. **Swapping uppercase and lowercase in TPTP:** Writing `admin(Alice)` in `fof` turns `Alice` into a **universal variable** ($\forall \text{Alice}.\, \text{admin}(\text{Alice})$—"every entity in the universe is an admin"!) instead of the constant `alice`! Always use lowercase for constants/functions/predicates and uppercase only for quantified variables.
2. **Forgetting the trailing period `.` on TPTP lines:** *Parse* errors in Vampire or E Prover typically point to the line *after* the formula missing its period.
3. **Thinking no finite model always means an error:** If the axioms model infinite natural numbers (Peano: `s(X) != zero` and `s(X) = s(Y) => X = Y`), no finite model exists at all—Mace4 will fail for every $n$, which is expected. Yet for access policies or finite state machines, no model in Mace4 flags an immediate bug [31].

---

## Lab Guide (Week 8 — Part 2)

1. Write a TPTP file (`fof` or `tff`) modeling your own domain (RBAC access control, acyclic dependency graph, or business rules) [31].
2. Execute the complete **4-test sanity battery**:
   * *(1)* Conjecture `$false` in Vampire (confirm it does **not** return `Theorem`).
   * *(2)* Known absurd conjecture (e.g., `alice = bob`).
   * *(3)* Finite model search with **Mace4** (`mace4 -n 2`) or **Vampire** (`--mode casc_sat` with `?[X, Y]: X != Y`), saving the resulting `interpretation(2, ...)` [31].
   * *(4)* Proof of true conjectures returning `SZS status Theorem`.
3. Translate the problem to `tff` using `$int` and test quantified numeric rules in Vampire [6, 17].

---

## References

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notes](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
