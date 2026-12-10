# 03 — 策略语言、内嵌自动化与 ATP/SMT 桥梁

[关卡目录](./README.md) | [上一篇：02 — 归纳构造演算（Rocq/Lean 4）对比 HOL 与 Agda](./02-cic-vs-hol-type-theories.md) | [下一篇：04 — 实践里程碑：经验证排序算法与数据结构](./04-verified-sorting-and-data-structures.md)

---

手工编写纯粹的 $\lambda$ 项来证明一个排序算法的正确性，就像用十六进制机器码去编写 Web 服务器一样不切实际。同样地，也没有人愿意花 20 行去手工证明诸如 `i < j → j + 1 ≤ k → i + 1 < k` 这样显而易见的不等式，或者把一个 32 位寄存器展开成数百万步基础推导。

这正是**策略语言（Tactic Languages）**与**经认证的自动化桥梁（Certified Automation Bridges）**存在的意义：它们能够交互式地操纵证明状态、自动求解线性算术（`omega`/`lia`）和自动搜索（`aesop`/`auto`），甚至把繁重问题外包给外部 SAT/ATP 求解器（通过 `bv_decide` 调用 **CaDiCaL**、通过 **Sledgehammer** 调用 **Vampire/Z3**）——并**在可信证明核内部完成全部重构与校验** [5, 20, 23, 24]。

---

## 核心概念与术语

* **证明状态（`Γ ⊢ G`）：** Lean 4 / Rocq 编辑器每一步展示的交互面板。转门符号 `⊢` 上方（或左侧）是**局部上下文**（$\Gamma$：可用的变量与假设）；下方（或右侧）是当前待证的**目标（*goal*）** $G$。
* **核心操作策略：**
  * `intro` / `intros`：将蕴含式的前提（`A → B`）或全称量词（`∀ x`）从目标移动到上方上下文中。
  * `exact`：提交一个与目标类型完全匹配的局部假设或证明项以直接闭合目标。
  * `apply`：反向应用引理 `L : H₁ → H₂ → G`——将原目标 `G` 替换为新的子目标 `H₁` 与 `H₂`。
  * `cases` / `destruct`：按所有构造子对归纳类型假设（`Bool`、`A ∨ B`、`Nat`、`List`）进行分情况讨论。
  * `induction`：与 `cases` 类似，但在递归分支中额外自动生成**归纳假设（`ih`）**。
  * `rw` / `rewrite`：利用等式 `h : a = b` 执行替换（`rw [h]` 将 `a` 替换为 `b`；`rw [← h]` 或 `rewrite <- H.` 执行反向替换）。
  * `simpl` / `simp`：`simpl`（Rocq）按计算规则化简递归定义；`simp`（Lean 4）反复应用带有 `@[simp]` 标记的引理库，直至达到合流范式 [20, 24]。
* **线性算术决策器（Rocq 中的 `lia` / Lean 4 中的 `omega`）：** 针对**线性整数算术**（Presburger 算术，基于 Omega 测试 / Fourier–Motzkin 消元法）的完备决策算法，能够为 `Nat` 与 `Int` 上的不等式系统自动生成被证明核接受的合法证明步骤 [20, 24]。
* **自动搜索（Rocq 中的 `auto`/`eauto`；Lean 4 中的 `aesop`）：** 在可配置规则库（`Hint Resolve` / `@[aesop]`）上执行的树搜索证明引擎。
* **认证桥梁（`Sledgehammer` 与 `bv_decide`）：**
  * **Sledgehammer（Isabelle/HOL）：** 将当前目标与库中引理翻译为 TPTP/SMT-LIB，并行调用 Vampire、E Prover、Z3 与 cvc5，筛选出证明真正用到的少数几条引理，随后在内部通过 LCF 证明器（`metis`/`meson`/`smt`）重构出核内证明 [5]。
  * **`bv_decide`（Lean 4）：** 将 `BitVec 32`/`64` 或 `Bool` 表达式转换为 DIMACS CNF，调用 SAT 求解器 **CaDiCaL** 获取 **LRAT** 证书，并在 Lean 4 证明核内部通过反射直接校验该 LRAT 证书 [5, 23]！

---

## 1. 证明状态（`Γ ⊢ G`）完整分步追踪

追踪 Lean 4 中证明 `(P → Q) → (Q → R) → P → R` 时，每一行策略如何变换面板 `Γ ⊢ G`：

```lean
theorem imp_trans (P Q R : Prop) : (P → Q) → (Q → R) → P → R := by
  intro hpq
  intro hqr
  intro hp
  apply hqr
  apply hpq
  exact hp
```

| 执行的策略行 | 产生的证明状态（`Γ ⊢ G`） | 发生了什么 |
| :--- | :--- | :--- |
| *（初始）* | `P Q R : Prop ⊢ (P → Q) → (Q → R) → P → R` | 初始目标 |
| `intro hpq` | `..., hpq : P → Q ⊢ (Q → R) → P → R` | 将 `P → Q` 移入上下文 |
| `intro hqr` | `..., hpq : P → Q, hqr : Q → R ⊢ P → R` | 将 `Q → R` 移入上下文 |
| `intro hp` | `..., hpq : P → Q, hqr : Q → R, hp : P ⊢ R` | 将 `P` 移入上下文；还需证明 `R` |
| `apply hqr` | `..., hpq : P → Q, hqr : Q → R, hp : P ⊢ Q` | 因为 `hqr : Q → R`，要证 `R` 只需证明 `Q`！ |
| `apply hpq` | `..., hpq : P → Q, hqr : Q → R, hp : P ⊢ P` | 因为 `hpq : P → Q`，要证 `Q` 只需证明 `P`！ |
| `exact hp` | *（No goals）* | `hp : P` 直接闭合目标！ |

### Rocq 与 Lean 4 常用策略速查对照表

| 证明动作 | Rocq（`Ltac`） | Lean 4 |
| :--- | :--- | :--- |
| 引入变量/假设 | `intros x H.` | `intro x h`（或 `rintro`） |
| 用精确证明项闭合目标 | `exact H.` | `exact h` |
| 反向应用引理 | `apply L.` | `apply l` |
| 直接计算归约相等 | `reflexivity.` | `rfl` |
| 保留等式的情景分拆 | `destruct x eqn:E.` | `cases h : x with \| ...` |
| 结构归纳 | `induction l as [\| x xs IH].` | `induction l with \| nil => ... \| cons x xs ih => ...` |
| 按等式重写 | `rewrite H.` / `rewrite <- H.` | `rw [h]` / `rw [← h]` |
| 计算化简 | `simpl.` / `autorewrite` | `dsimp` / `simp [defs]` |
| 线性整数算术 | `lia.` | `omega` |
| 自动搜索 | `auto.` / `eauto.` | `aesop` |
| 认证 *bit-blasting* | *（经由 SMTCoq）* | `bv_decide` |

---

## 2. 并列示例：策略、`omega`/`lia` 与 `bv_decide`

### Lean 4 示例（`induction` + `simp` + `omega` + `bv_decide`）
```lean
import Std.Tactic.BVDecide

-- 1. Propriedade de listas combinando indução, simp e omega
theorem length_append_rev {α : Type} (xs ys : List α) :
    (xs ++ ys).reverse.length = xs.length + ys.length := by
  induction xs with
  | nil => simp
  | cons x xs ih =>
    simp [List.reverse_cons, ih]
    omega

-- 2. Truque clássico de troca por XOR em 32 bits verificado via CaDiCaL + LRAT!
theorem bv_swap_xor (x y : BitVec 32) :
    let x1 := x ^^^ y
    let y1 := x1 ^^^ y
    let x2 := x1 ^^^ y1
    x2 = y ∧ y1 = x := by
  bv_decide

-- 3. Identidade bit-twiddling (x &&& (x - 1) == 0 quando x e potencia de 2):
theorem bv_pow2_mask (x : BitVec 32) (h : x = 16#32) :
    (x &&& (x - 1#32)) = 0#32 := by
  bv_decide
```

### Rocq 示例（`induction` + `simpl` + `lia`）
```coq
Require Import Coq.Lists.List Coq.Arith.PeanoNat Coq.micromega.Lia.
Import ListNotations.

Theorem length_app_rev : forall (A : Type) (xs ys : list A),
  length (rev (xs ++ ys)) = length xs + length ys.
Proof.
  intros A xs ys.
  induction xs as [| x xs' IH].
  - simpl. rewrite length_rev. reflexivity.
  - simpl. rewrite length_app, IH. simpl. lia.
Qed.
```
请注意线性算术自动化的巨大收益：如果没有 `lia` / `omega`，最后一步需要手工调用 `Nat.add_succ` 与加法结合律；而借助 `lia`/`omega`，决策器会自动生成被证明核认可的合法证明项 [20, 24]。

---

## 3. `Sledgehammer` 与 `bv_decide` 如何在不污染证明核的情况下工作

```mermaid
sequenceDiagram
    autonumber
    participant User as "Lean 4 / Isabelle 证明脚本"
    participant Bridge as "认证桥梁（bv_decide / Sledgehammer）"
    participant Ext as "外部引擎（CaDiCaL / Vampire / Z3）"
    participant Kernel as "逻辑证明核（Lean / LCF）"

    User->>Bridge: 棘手目标（如 BitVec 32 或 FOL）
    Bridge->>Ext: 将取反目标翻译为 DIMACS CNF 或 TPTP
    Ext-->>Bridge: 返回证书（LRAT 证明或引理列表）
    Bridge->>Kernel: 校验 LRAT / 重构内部 LCF 证明（metis）
    Kernel-->>User: 目标闭合，同时 100% 维持最小 TCB 保证！
```

* **为什么这是一项革命性突破？** CaDiCaL 拥有数万行高度优化的 C++ 代码；Vampire 与 Z3 更是长达数十万行。但它们**全都不在 TCB 之内**！
  * 在 Lean 4 的 **`bv_decide`** 中，一个*在 Lean 自身内部被证明正确*的微型校验器会检查 CaDiCaL 返回的 **LRAT** 证书是否真正从 `BitVec` 公式推导出了空子句。哪怕 CaDiCaL 存在漏洞，LRAT 校验器也会当场拒绝该证书 [5, 23]！
  * 在 Isabelle 的 **Sledgehammer** 中，Z3/Vampire *仅返回实际用到的 3 到 4 条引理名称*；随后 Isabelle 仅把这几条引理交给内部 LCF 证明器（`metis`、`meson`、`blast`），在证明核内部重构出货真价实的 `thm` 推导 [5]。

---

## 4. 归纳法第一大陷阱：忘记泛化（`revert` / `generalize dependent`）

考虑一个使用累加器 `acc` 的快速列表反转函数：
```lean
def revAcc {α : Type} : List α → List α → List α
  | [], acc => acc
  | x :: xs, acc => revAcc xs (x :: acc)
```
如果你在上下文固定 `acc` 的情况下直接调用 **`induction xs`** 来证明 `revAcc xs acc = xs.reverse ++ acc`，那么归纳假设（`ih`）就会被死死绑在同一个 `acc` 上（`revAcc xs acc = xs.reverse ++ acc`）！然而在递归调用中，第二个参数变成了 `(x :: acc)`——导致 `ih` 根本无法匹配！

**强制性解法：** 在执行归纳**之前**泛化 `acc`（Lean 4 中使用 `revert acc` 或 `induction xs generalizing acc`；Rocq 中使用 `generalize dependent acc.`）：
```lean
theorem revAcc_eq {α : Type} (xs acc : List α) :
    revAcc xs acc = xs.reverse ++ acc := by
  induction xs generalizing acc with
  | nil => simp [revAcc]
  | cons x xs ih =>
    simp [revAcc, ih (x :: acc)]  -- Agora ih vale para QUALQUER acumulador, inclusive (x :: acc)!
```

---

## 常见陷阱

1. **在大型上下文中滥用 `simp [*]`：** 用*所有*局部假设进行化简时，一旦存在形如 `h : x = f x` 的等式就会引发无限重写循环。请优先使用 `simp [lema1, lema2]` 或 `simp only [...]` 以保持证明快速且稳定。
2. **在 `induction` 前忘记 `generalizing` / `generalize dependent`：** 凡是在递归调用中发生变化的累加器、可变索引或状态，务必提前泛化 [20, 24]。
3. **混淆 `rfl` / `reflexivity` 与逻辑等式重写：** `rfl` 仅在两侧经计算归约完全一致时生效；来自假设 `h : a = b` 的等式需要用 `rw [h]` 或 `omega`。

---

## 实验指导

1. 在 **Lean 4** 或 **Rocq** 中，使用 `induction ... generalizing` / `generalize dependent` 证明 `app_assoc`、`rev_involutive` 与 `revAcc_eq` [20, 24]。
2. 找一条包含 4 个整数变量的算术不等式，对比使用标准库引理手工证明与单行调用 `omega`（Lean 4）或 `lia`（Rocq）的工作量差异。
3. 在 Lean 4 中导入 `Std.Tactic.BVDecide`，证明两条 32 位或 64 位的位操作恒等式（*bit-twiddling*），并在末尾运行 `#print axioms` 确认 `bv_decide` 保持了 TCB 的纯净 [5, 23]。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Artigo](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
