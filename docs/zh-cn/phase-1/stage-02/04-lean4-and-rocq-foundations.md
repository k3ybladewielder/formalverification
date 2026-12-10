# 04 — Lean 4 与 Rocq 实践基础

[关卡目录](./README.md) | [上一篇：03 — 纯函数式编程与 Curry–Howard 同构](./03-functional-programming-and-curry-howard.md) | [下一阶段：关卡 03 — SAT 与 SMT 求解器 →](../../phase-2/stage-03/README.md)

---

在模块 03 中我们看到，按 Curry–Howard 同构证明定理意味着构造货真价实的良类型函数。对于 `(A → B) → A → B` 这样的小定理，手写证明项 `fun f ha => f ha` 轻而易举。但试着不借助交互辅助、全凭脑力去手写证明任意列表 `reverse (reverse xs) = xs` 的原始 $\lambda$ 项！它将包含数十个等词消去子与嵌套递归，几乎不可阅读。

正因如此，现代交互式证明助手（**Lean 4** 与 **Rocq Prover**）提供了**策略模式（Tactic Mode）**：你无需一口气把整段证明项背出来，而是可以与验证器展开逐步对话——一边查看你当前*拥有*什么（前提/假设），一边查看还缺什么*待证*（目标 / *goal*）——而证明助手则在幕后为你自动拼装出庞大的 $\lambda$ 证明项，并交由可信核校验 [20, 24]。

---

## 核心概念与术语

* **Lean 4：** 基于依赖类型论的现代纯函数式编程语言与定理证明器，由 **`elan`**（工具链版本管理器）与 **`lake`**（项目构建工具）管理，并在 VS Code 中拥有实时交互插件（`leanprover.lean4`）[20, 36]。
* **Rocq Prover（原名 Coq）：** 基于归纳构造演算（CIC）的经典定理证明器，也是著名教材系列 *Software Foundations* 的基础 [24, 37]。
* **定义性相等（Definitional Equality）vs. 命题相等（Propositional Equality，`=`）：**
  * **定义性相等：** 两个项仅仅通过展开或归约定义就完全相等（例如 `2 + 2` 与 `4`，或 `myAppend [] ys` 与 `ys`）。策略 `rfl`（Lean）或 `reflexivity`（Rocq）可瞬间关闭此类目标！
  * **命题相等（`a = b`）：** 需要通过逻辑推理步骤或数学归纳才能证明的等式（例如当 `n` 是未知符号变量时的 `n + 0 = n`）。
* **策略模式（Lean 4 中的 `by` / Rocq 中的 `Proof. ... Qed.`）：** 一种交互式模式，其中被称为**策略（tactics）**的命令会不断变换或拆解当前待证目标，直到没有任何剩余子目标（`No goals`）。
* **Infoview / 目标缓冲区（Goal Buffer）：** 编辑器侧边栏面板，实时显示光标所在行处你当前拥有的全部前提假设，以及尚待证明的目标（`⊢`）。
* **`sorry`（Lean）/ `Admitted`（Rocq）：** 一种“作弊”占位命令，假装某条定理已经证毕，从而允许文件在弹出黄色警告的前提下继续编译。在最终交付的经验证代码中**严禁使用**！

---

## 1. 分步安装指南（Lean 4 或 Rocq）

整条学习路径选择**一个**主攻生态即可（所有核心概念在两者之间均可 1:1 迁移）[20, 24, 36]：

### 路线 A —— Lean 4（因现代自动化生态而优先推荐）
1. **安装 `elan`（Linux/macOS）：**
   ```bash
   curl https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh -sSf | sh
   ```
   *（Windows 用户请前往官方网站 `lean-lang.org` 下载并运行 `elan-init.exe`。）*
2. **安装 VS Code 插件：** 打开 VS Code，搜索 **`lean4`**（`leanprover.lean4`）并安装。
3. **创建第一阶段项目：**
   ```bash
   lake new fase1_lean
   cd fase1_lean
   code .
   ```
   打开 `Main.lean`（或新建 `Fase1.lean`）。按 `Ctrl+Shift+P` $\to$ 输入 `Lean 4: Toggle InfoView` 将右侧面板固定打开。

### 路线 B —— Rocq Prover（*Software Foundations* 经典基准环境）
1. **通过 `opam`（OCaml 包管理器）安装：**
   ```bash
   opam install coq coqide
   ```
   或者在 VS Code 中安装 **VsCoq** 插件。
2. **下载 *Software Foundations* 第 1 卷（*Logical Foundations*）[24]：**
   解压课程文件（`Basics.v`、`Induction.v`、`Lists.v`、`Logic.v`），并在终端运行 `make` 生成初始的 `.vo` 编译文件。

---

## 2. 如何读懂 *Infoview* 并掌握 7 个核心策略

当你把光标放进一段证明内部时，**Infoview**（或 Rocq 中的 *Goal buffer*）大致呈现如下界面：

```text
1 goal                  <-- 还剩多少个子目标需要证明
α : Type                <-- 前提假设：一个泛型类型 α
xs ys zs : List α       <-- 前提假设：上下文中可用的三个列表
ih : myAppend xs ys = ... <-- 归纳假设（在递归归纳步中出现）
⊢ myAppend (xs ++ ys) zs = myAppend xs (ys ++ zs)   <-- 待证目标（位于 ⊢ 之后）
```

位于符号 `⊢`（*turnstile*，读作“尚待证明”）**上方**的一切，都是你手头已经拥有的可用工具；而位于 `⊢` **下方/右侧**的，则是你需要变换或关闭的证明目标。

### 7 个基础策略精准指南

| 策略（Lean 4 / Rocq） | 在 *Infoview* / *Goal buffer* 中的作用 | 何时使用 |
| :--- | :--- | :--- |
| **`intro x` / `intros x`** | 将目标（`⊢`）开头的前提 `A → ...` 或量词 `∀ x, ...` 移到横线上方（变为局部变量/前提）。 | 每当目标以 `∀` 或 `→` 开头时。 |
| **`rfl` / `reflexivity`** | 若等号两边经定义性归约后完全相同，直接关闭目标 `a = b`。 | 当 `=` 两侧已经完全一致（`x = x`、`0 + n = n`）时。 |
| **`exact h` / `exact h`** | 如果前提中已经存在类型与 `⊢` 下方目标完全匹配的 `h`，立即关闭目标。 | 当现成的答案已经躺在假设列表里时。 |
| **`cases h` / `destruct h`** | 将值或假设按其构造子拆开（`A ∧ B` 拆成 `ha` 与 `hb`；`A ∨ B` 裂变为 2 个子目标）。 | 用于拆解 `∧`、`∨`、`∃`、`Bool` 或 `Option`。 |
| **`induction xs` / `induction xs`** | 打开 2 个子目标（基础情况 `[]` 以及在 `⊢` 上方已备好归纳假设 `ih` 的归纳步 `x :: xs'`）。 | 当递归参数是符号变量导致 `rfl`/`simp` 卡住时。 |
| **`rw [h]` / `rewrite h`** | 若 `h : A = B`，把目标中所有 `A` 改写为 `B`（用 `rw [← h]` 或 `rewrite <- h` 反向把 `B` 改写为 `A`）。 | 用于应用已知等式或归纳假设 `ih`。 |
| **`simp [fn]` / `simpl`** | 自动展开/简化递归函数调用并应用基础引理（若目标化简后平凡成立，`simp` 会直接关闭它）。 | 用于展开函数定义（`myAppend`、`add`）并清理等式。 |

---

## 3. 初学者最常见的 4 个报错诊断

1. **`type mismatch: expected n + 0 = n, got ...` 或 `rfl` 在 `add n 0 = n` 上失败：**
   * *原因：* 如果 `add` 是对**第 1 个参数**做递归（`match x with | 0 => y | k+1 => ...`），那么 `add 0 n` 通过 `rfl` 瞬间就能归约为 `n`，但 `add n 0` **无法**归约，因为 `n` 是一个未知符号变量！
   * *解决方案：* 针对函数内部 `match` 所匹配的那个参数执行 `induction n`。
2. **`induction` 导致其他变量被锁死（`generalizing` 问题）：**
   * *原因：* 试图证明 `add n m = add m n` 时，如果你在调用 `induction` 之前就 `intro n m`，而在证明过程中归纳假设里的 `m` 需要保持任意变化，那么 `ih` 就会被死死绑在旧的 `m` 上。
   * *解决方案：* 先单独证明辅助引理 `add_succ : add n (m + 1) = (add n m) + 1`，或者在 Lean 中使用 `induction n generalizing m`（在 Rocq 中使用 `generalize dependent m`）。
3. **`rw` 找不到匹配模式（`tactic 'rewrite' failed, did not find instance of pattern`）：**
   * *原因：* 你手里有 `h : a = b`，但目标里出现的却是 `b`，而不是 `a`！
   * *解决方案：* 使用 `rw [← h]`（在 Lean 中输入 `\l` + 空格即可打出 `←`）或 `rewrite <- h`（Rocq）来反转改写方向。
4. **证明 `reverse (reverse xs) = xs` 时忘记辅助引理：**
   * *原因：* 对 `xs = x :: xs'` 做归纳后，目标会变成 `reverse (reverse xs' ++ [x]) = x :: xs'`。没有任何基础策略知道如何把 `reverse` 分配到 `++` 上！
   * *解决方案：* 务必先证明辅助引理 `reverse_append : reverse (xs ++ ys) = reverse ys ++ reverse xs`。

---

## 4. 第一阶段实践里程碑的经验证参考解答

下面给出了第一阶段里程碑要求完成的**全部**证明的 **Lean 4** 完整实现（绝对不含任何 `sorry`）以及 **Rocq** 的核心对应代码，供你在本地环境中核对与运行测试 [20, 24]：

### Lean 4 完整解答（`Fase1.lean`）
```lean
-- 1. 命题逻辑与一阶逻辑定理
theorem and_comm_prop (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  cases h with
  | intro hp hq => exact ⟨hq, hp⟩

theorem or_comm_prop (P Q : Prop) : P ∨ Q → Q ∨ P := by
  intro h
  cases h with
  | inl hp => exact Or.inr hp
  | inr hq => exact Or.inl hq

theorem contrapositive (P Q : Prop) : (P → Q) → (¬Q → ¬P) := by
  intro hpq hnq hp
  exact hnq (hpq hp)

theorem forall_and_dist {α : Type} (P Q : α → Prop) :
    (∀ x, P x ∧ Q x) ↔ (∀ x, P x) ∧ (∀ x, Q x) := by
  constructor
  · intro h
    exact ⟨fun x => (h x).left, fun x => (h x).right⟩
  · intro h x
    exact ⟨h.left x, h.right x⟩

-- 2. 自然数（Nat）上的纯函数
def myAdd : Nat → Nat → Nat
  | 0, m => m
  | n + 1, m => (myAdd n m) + 1

theorem myAdd_zero (n : Nat) : myAdd n 0 = n := by
  induction n with
  | zero => rfl
  | succ k ih => simp [myAdd, ih]

theorem myAdd_succ (n m : Nat) : myAdd n (m + 1) = (myAdd n m) + 1 := by
  induction n with
  | zero => rfl
  | succ k ih => simp [myAdd, ih]

theorem myAdd_comm (n m : Nat) : myAdd n m = myAdd m n := by
  induction n with
  | zero => simp [myAdd, myAdd_zero]
  | succ k ih => simp [myAdd, ih, myAdd_succ]

-- 3. 列表（List）上的纯函数
def myAppend {α : Type} : List α → List α → List α
  | [], ys => ys
  | x :: xs, ys => x :: myAppend xs ys

def myLength {α : Type} : List α → Nat
  | [] => 0
  | _ :: xs => myLength xs + 1

def myReverse {α : Type} : List α → List α
  | [] => []
  | x :: xs => myAppend (myReverse xs) [x]

theorem myAppend_nil {α : Type} (xs : List α) : myAppend xs [] = xs := by
  induction xs with
  | nil => rfl
  | cons x xs ih => simp [myAppend, ih]

theorem myAppend_assoc {α : Type} (xs ys zs : List α) :
    myAppend (myAppend xs ys) zs = myAppend xs (myAppend ys zs) := by
  induction xs with
  | nil => rfl
  | cons x xs ih => simp [myAppend, ih]

theorem myLength_append {α : Type} (xs ys : List α) :
    myLength (myAppend xs ys) = myLength xs + myLength ys := by
  induction xs with
  | nil => simp [myAppend, myLength]
  | cons x xs ih => simp [myAppend, myLength, ih]; omega

theorem myReverse_append {α : Type} (xs ys : List α) :
    myReverse (myAppend xs ys) = myAppend (myReverse ys) (myReverse xs) := by
  induction xs with
  | nil => simp [myAppend, myReverse, myAppend_nil]
  | cons x xs ih => simp [myAppend, myReverse, ih, myAppend_assoc]

theorem myReverse_reverse {α : Type} (xs : List α) :
    myReverse (myReverse xs) = xs := by
  induction xs with
  | nil => rfl
  | cons x xs ih => simp [myReverse, myReverse_append, ih, myAppend]
```

### Rocq 核心等价代码（`fase1.v`）
```coq
Require Import Coq.Lists.List.
Import ListNotations.

Fixpoint my_app {A : Type} (xs ys : list A) : list A :=
  match xs with
  | [] => ys
  | x :: xs' => x :: (my_app xs' ys)
  end.

Fixpoint my_rev {A : Type} (xs : list A) : list A :=
  match xs with
  | [] => []
  | x :: xs' => my_app (my_rev xs') [x]
  end.

Lemma my_app_nil : forall A (xs : list A), my_app xs [] = xs.
Proof.
  intros A xs. induction xs as [| x xs' IH].
  - reflexivity.
  - simpl. rewrite IH. reflexivity.
Qed.

Lemma my_app_assoc : forall A (xs ys zs : list A),
  my_app (my_app xs ys) zs = my_app xs (my_app ys zs).
Proof.
  intros A xs ys zs. induction xs as [| x xs' IH].
  - reflexivity.
  - simpl. rewrite IH. reflexivity.
Qed.

Lemma my_rev_app : forall A (xs ys : list A),
  my_rev (my_app xs ys) = my_app (my_rev ys) (my_rev xs).
Proof.
  intros A xs ys. induction xs as [| x xs' IH].
  - simpl. rewrite my_app_nil. reflexivity.
  - simpl. rewrite IH. rewrite my_app_assoc. reflexivity.
Qed.

Theorem my_rev_rev : forall A (xs : list A), my_rev (my_rev xs) = xs.
Proof.
  intros A xs. induction xs as [| x xs' IH].
  - reflexivity.
  - simpl. rewrite my_rev_app. simpl. rewrite IH. reflexivity.
Qed.
```

---

## 第一阶段实践里程碑（最终检查清单）

在进入关卡 03（SAT 与 SMT 求解器）之前，请确认你已独立完成以下全部事项：
1. 已安装 Lean 4 或 Rocq 环境，且代码无任何 `sorry` 或 `Admitted` 警告地通过编译；
2. 亲手输入并验证了全部命题逻辑与 FOL 定理（`and_comm`、`or_comm`、`contrapositive`、`forall_and_dist`），并理解 *Infoview* 中的每一步上下文与目标变化；
3. 关于 `Nat` 的证明（`myAdd_zero`、`myAdd_comm`）和关于 `List` 的证明（`myAppend_assoc`、`myLength_append`、`myReverse_reverse`）全部编译通过；
4. 完成了 *Theorem Proving in Lean 4* [20] / *Functional Programming in Lean* [36] 或 *Logical Foundations* [24] 入门章节的初步阅读。

---

## 参考文献

* **[20]** *Theorem Proving in Lean 4*。
* **[21]** *Theorem Proving in Lean 4* (PDF Print)。
* **[24]** Benjamin C. Pierce et al. — *Software Foundations*。
* **[36]** David Thrane Christiansen — *Functional Programming in Lean* — Next Steps。
* **[37]** *Rocq Books*。