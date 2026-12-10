# 03 — 纯函数式编程与 Curry–Howard 同构

[关卡目录](./README.md) | [上一篇：02 — 合一算法与最一般合一子（MGU）](./02-unification-and-mgu.md) | [下一篇：04 — Lean 4 与 Rocq 实践基础](./04-lean4-and-rocq-foundations.md)

---

假设你写了一个函数 `ordenar(xs)`，并希望证明它绝不会丢失或重复任何元素。在传统模式中，你先用 C 或 Python 写出 `ordenar`，随后必须在另一个外部逻辑工具中用另一种语言手工重新翻译该函数——这带来了逻辑翻译与真实代码并不一致的风险！

而在 **Lean 4** 与 **Rocq** 等工具所采用的范式中，**同一门语言**既可以表达可执行算法，又可以表达数学证明 [20, 24]！函数、二元组和 `match` 怎么可能直接就是逻辑定理？其中的钥匙就是 **Curry–Howard 同构**：**命题即类型（Propositions as Types）**，而**证明即栖居于这些类型中的纯全函数程序（Proofs as Programs）** [20]。

---

## 核心概念与术语

* **纯函数（Pure Function）：** 没有副作用（不修改全局变量、不写文件、不读网络）且满足**引用透明性**的函数：以相同参数调用时总返回相同的值，从而在任意表达式中都可用其返回值直接替换函数调用。
* **全函数（Total Function）：** 对于其输入类型的*每一个*合法输入，都**总能在有限步内终止**的纯函数（无 `while True`、无无限递归、无异常抛出）。
* **归纳类型（Inductive Type）：** 通过详尽列出所有**构造子（Constructors）**（构造该类型值的唯一合法方式）来定义的类型。例如：`Nat` 有两个构造子：`zero`（零）与 `succ (k : Nat)`（后继 $k + 1$）。
* **结构递归（Structural Recursion）：** 一种递归风格，要求每次递归调用都作用于从某构造子拆解出的严格更小的子结构上（例如在 `succ k` 分支中调用 `f k`，或在 `x :: xs` 分支中调用 `f xs`）。由于所有有限数据都具有有限深度，结构递归**必然终止**。
* **穷尽覆盖与严格正性（Exhaustiveness & Strict Positivity）：** 每个 `match` 必须覆盖该类型的**所有**构造子，且任何归纳类型都不能将自身置于负位置（如 `inductive Bad | mk : (Bad → False) → Bad`），从而避免逻辑悖论。
* **依赖类型（Dependent Type）：** 可以由具体**值**（而不仅仅由另一个类型）参数化的类型。例如：`Vec α n` 是长度**恰好**为 `n : Nat` 的向量类型。
* **$\Pi$ 类型（依赖积，Dependent Product）：** 在 Lean 中写作 `(x : A) → B x`，在 Rocq 中写作 `forall x : A, B x`。它是其返回类型 `B x` 依赖于传入值 `x` 的函数类型——对应于 $\forall x : A.\, B(x)$ [20]。
* **$\Sigma$ 类型（依赖和，Dependent Sum）：** 写作 `Σ x : A, B x`（或 `{ x : A // B x }`）。它是携带一个见证对象 `w : A` 连同关于 `w` 的证明 `hw : B w` 的依赖二元组 `⟨w, hw⟩`——对应于 $\exists x : A.\, B(x)$ [20]。

---

## 1. 为什么必须要求纯洁性与全函数性？（死循环悖论）

在把逻辑映射到类型之前，先看看如果我们试图把普通编程语言（如 Python、Java 或允许无限递归的 Haskell）当作定理证明器会发生什么：

```text
-- 如果一门逻辑语言允许不带终止性证明的递归：
def prova_falsa () : False :=
  prova_falsa ()   -- 永不终止，却满足了返回类型 "False"！
```

如果验证器把 `prova_falsa` 接纳为类型 `False`（$\bot$，即谬误/矛盾）的一个合法值，那么宇宙间任何假命题（`1 == 2`、“不存在溢出”）都将变成“可证明的”！此外，若变量能在证明的第 1 行和第 2 行之间发生全局突变，第 1 行已经证明的前提到了第 2 行就可能不再为真！

因此，Lean 4 与 Rocq 的可信逻辑核（*kernel*）严格强制执行以下三项铁律 [20, 24]：
1. **不可变性与纯洁性**（值不会发生改变）；
2. **终止性检查**（所有递归必须在结构上或依良基测度严格递减）；
3. **穷尽模式覆盖**（`match` 中绝不能遗漏任何分支）。

---

## 2. 从零构建 Curry–Howard 对应（逐个联结词剖析）

可以这样理解：**命题 $P$ 是一份契约（一个类型）；证明 $P$ 就是构造并向编译器提交一个类型恰好为 $P$ 的合法对象**。如果根本无法构造出该类型的任何对象（该类型是*空*的），那么这个命题就不可证明！

### 1. 蕴含（$A \rightarrow B$）= 函数（`A → B`）
什么能证明*“如果 $A$，则 $B$”*？一个接收任意 `A` 的证明 `ha : A` 作为输入、并构造出 `B` 的证明作为输出的**函数**！
```lean
-- 肯定前件式（Modus Ponens）：如果你有 (A -> B) 且有 A，那么你就拥有 B
def modus_ponens (A B : Prop) (f : A → B) (ha : A) : B :=
  f ha

-- 传递性：若 A -> B 且 B -> C，则 A -> C（即函数复合！）
def impl_trans (A B C : Prop) (f : A → B) (g : B → C) : A → C :=
  fun ha => g (f ha)
```
**如何用通俗语言阅读：** “为证明 $A \rightarrow C$，假设我们收到了 $A$ 的一个证明 `ha`；先应用 `f` 得到 $B$，再应用 `g` 返回 $C$。”

### 2. 合取（$A \land B$）= 二元组 / 积类型（`And A B` 或 `Prod A B`）
要证明“$A$ **且** $B$”，你需要交付一个包含两份证明的**二元组** `⟨ha, hb⟩`！而要*使用*一个假设 `h : A ∧ B`，只需提取 `h.left : A` 或 `h.right : B`：
```lean
-- 逻辑柯里化：证明 (A ∧ B → C) → (A → B → C)
def curry_logic (A B C : Prop) (f : A ∧ B → C) : A → B → C :=
  fun ha hb => f ⟨ha, hb⟩
```
**类型检查器验证 `curry_logic` 的分步过程：**
1. 接收 `f : A ∧ B → C` 后，待构造目标的类型为 `A → (B → C)`。
2. `fun ha => ...` 引入 `ha : A`，将目标化简为 `B → C`。
3. `fun hb => ...` 引入 `hb : B`，将目标化简为 `C`。
4. `⟨ha, hb⟩` 构造了一个类型为 `A ∧ B` 的二元组；将 `f` 应用于该二元组，正好得到类型 `C`。类型校验通过！

在 **Rocq** 中，同样的思想使用 `fun` 与 `conj`（用 `conj ha hb` 代替 `⟨ha, hb⟩`）：
```coq
Definition curry_logic (A B C : Prop) (f : A /\ B -> C) : A -> B -> C :=
  fun ha hb => f (conj ha hb).
```

### 3. 析取（$A \lor B$）= 和类型 / `Either`（`Or A B`）
要证明“$A$ **或** $B$”，我们选定其中一侧并打上标签：`Or.inl ha`（来自左侧）或 `Or.inr hb`（来自右侧）。要*使用*假设 `h : A ∨ B`，则通过 `match` 分别处理两个分支：
```lean
-- 析取交换律：若已知 (A ∨ B)，则返回 (B ∨ A)
def or_swap (A B : Prop) (h : A ∨ B) : B ∨ A :=
  match h with
  | Or.inl ha => Or.inr ha   -- 若 A 来自左侧，将其放到 (B ∨ A) 的右侧
  | Or.inr hb => Or.inl hb   -- 若 B 来自右侧，将其放到 (B ∨ A) 的左侧
```

### 4. 真（$\top$）、假（$\bot$）与否定（$\neg A$）
* **$\top$（`True` / `Unit`）：** 只有 **1 个构造子**（`True.intro` / `()`）的类型。永远有值栖居。
* **$\bot$（`False` / `Empty`）：** 拥有 **0 个构造子**的 `enum`！没有任何办法凭空构造出一个 `False` 类型的值。然而，如果有人交给你一个不可能存在的 `h : False`，`False.elim h`（或 0 个分支的 `match h with`！）就能生成任意类型 `C`（*爆炸原理 / Ex Falso Quodlibet*）。
* **否定（$\neg A \triangleq A \rightarrow \text{False}$）：** 断言“非 $A$”，就是提供一个函数，它能把任何假想的 $A$ 之证明转化为矛盾 `False`！
```lean
-- 无矛盾律：P ∧ ¬P → False
def absurd_pair (P : Prop) (h : P ∧ (P → False)) : False :=
  h.right h.left   -- 将函数 (P -> False) 应用于 P 的证明！
```

### 5. 量词（$\forall$ 与 $\exists$）= $\Pi$ 类型与 $\Sigma$ 类型
* **全称量词（$\forall x : A, P(x)$）$\equiv$ $\Pi$ 类型（`(x : A) → P x`）：** 对于*任意*值 `x : A`，都能构造出 `P x` 之具体证明的函数。
* **存在量词（$\exists x : A, P(x)$）$\equiv$ $\Sigma$ 类型（`Σ x : A, P x` / `Exists`）：** 包含具体**见证者** `w` 与 `P w` 之证明的二元组。例如，要证明 $\exists x : \mathbb{N}.\; x + 3 = 5$，只需交付二元组 `⟨2, rfl⟩`！
  ```lean
  -- Sigma 类型（构造性存在量词）的具体示例：
  def existe_solucao : ∃ x : Nat, x + 3 = 5 := ⟨2, rfl⟩

  -- 要使用存在性假设 h : ∃ x, P x，可用 match/let 拆开见证者：
  def usar_existe {α : Type} {P Q : α → Prop}
      (h : ∃ x, P x) (f : ∀ x, P x → ∃ y, Q y) : ∃ y, Q y :=
    let ⟨w, hw⟩ := h
    f w hw
  ```

| 数理逻辑 | 依赖类型论 | 证明项 / 构造示例 |
| :--- | :--- | :--- |
| 命题 $P$ | 类型 $P$（位于 `Prop` 或 `Type`） | 任意良类型项 `h : P` |
| 真（$\top$） / 假（$\bot$） | `True`（1 个构造子） / `False`（0 个构造子） | `True.intro` / 0 分支消去 |
| $A \rightarrow B$ 与 $\neg A$ | `A → B` 与 `A → False` | `fun ha => ...` |
| $A \land B$ 与 $A \lor B$ | `And A B`（二元组）与 `Or A B`（`Either`） | `⟨ha, hb⟩` 与 `Or.inl ha` / `Or.inr hb` |
| $\forall x : A, P(x)$ / $\exists x : A, P(x)$ | $\Pi$ 类型：`(x : A) → P x` / $\Sigma$ 类型：`⟨w, hw⟩` | 依赖函数 /（见证者, 证明）二元组 |

### 构造性德摩根律：在没有排中律时哪些命题成立？
在经典逻辑中，$\neg\neg A \rightarrow A$（双重否定消去）和 $A \lor \neg A$（排中律）总是被接受的。但在纯 Curry–Howard（**构造性逻辑**）中，要栖居于 `A ∨ (A → False)`，你必须交出**要么**一份真正的 `A` 的证明，**要么**一份真正的 `¬A` 的证明——你不能对一个尚未解决的开放问题“凭空猜对错”！看看哪些定律可以通过纯证明项构造性地证出：
* **$\neg(A \lor B) \rightarrow (\neg A \land \neg B)$（成立！）：** 若假设 `A ∨ B` 会导出 `False`，那么仅假设 `A`（包装成 `Or.inl`）同样会导出 `False`，对 `B` 亦然：
  ```lean
  def de_morgan_1 (A B : Prop) (h : (A ∨ B) → False) : (A → False) ∧ (B → False) :=
    ⟨fun ha => h (Or.inl ha), fun hb => h (Or.inr hb)⟩
  ```
* **$(\neg A \lor \neg B) \rightarrow \neg(A \land B)$（成立！）：** 如果你已经知道 `A` 为假或 `B` 为假，那么两者绝不可能同时为真：
  ```lean
  def de_morgan_2 (A B : Prop) (h : (A → False) ∨ (B → False)) : (A ∧ B) → False :=
    fun ⟨ha, hb⟩ => match h with
      | Or.inl hna => hna ha
      | Or.inr hnb => hnb hb
  ```
* **但请注意：** 逆命题 $\neg(A \land B) \rightarrow (\neg A \lor \neg B)$ 以及双重否定消去 $\neg\neg A \rightarrow A$ **没有**纯构造性证明项（在 Lean/Rocq 中，它们必须引入经典公理 `Classical.em`！）。

```mermaid
flowchart LR
    Code["纯函数式代码 + 归纳类型"] -->|"同一类型 = 同一命题"| Prop["逻辑定理（Π, Σ, →, ∧, ∨）"]
    Proof["全函数 / 结构递归"] -->|"类型检查器（Kernel）"| Valid["经过机器验证的数学证明！"]
```

---

## 3. 实践中的依赖类型与“归纳即递归”

### 在编译期预防缓冲区溢出（`Vec α n`）
在 C 或 Python 中，数组只携带指针或数据，长度 `n` 散落在另一个独立的整数变量里——只要出现一个下标差一错误（`off-by-one`），就会在生产环境读取内存垃圾或抛出 `IndexError`。在依赖类型论中，我们可以定义由自然数精确索引长度的向量类型 **`Vec α n`**：

```lean
-- Vec α n 仅有两个构造子：
--   nil  : 长度恰好为 0 的空向量
--   cons : 将一个元素 (a : α) 拼接到 (Vec α k) 前端，生成 (Vec α (k + 1))
inductive Vec (α : Type) : Nat → Type where
  | nil  : Vec α 0
  | cons : {k : Nat} → α → Vec α k → Vec α (k + 1)

-- 函数 safeHead 仅接受长度 >= 1 (n + 1) 的向量！
def safeHead {α : Type} {n : Nat} : Vec α (n + 1) → α
  | Vec.cons x _ => x   -- Vec.nil 分支在此处绝无可能；编译器甚至不会要求处理它！
```

如果有人试图调用 `safeHead Vec.nil`，代码在生成任何可执行文件之前就会**在编译期被直接拒绝**！完全不需要在运行时写 `if (len == 0) throw ...`。

### 自然数上的数学归纳法 = 依赖递归
我们如何针对**无穷多个**自然数 `Nat` 证明性质？根据 Curry–Howard 同构，**数学归纳法从字面意义上讲就是依赖结构递归** [20, 24]！请并排对比对自然数求和的递归函数与针对 `Nat` 的归纳证明：

```lean
-- A 侧：计算两个自然数之和的普通递归函数（返回 Nat）
def myAdd : Nat → Nat → Nat
  | 0, m => m
  | k + 1, m => (myAdd k m) + 1

-- B 侧：归纳证明 (myAdd n 0 = n) 本质上是关于 n 的依赖递归函数！
theorem myAdd_zero (n : Nat) : myAdd n 0 = n :=
  match n with
  | 0 => rfl                                -- 基础情况：类型为 (myAdd 0 0 = 0)
  | k + 1 =>                                -- 归纳步：
      let ih : myAdd k 0 = k := myAdd_zero k -- 对 k 的递归调用 = 归纳假设！
      congrArg Nat.succ ih                   -- 若 (myAdd k 0 = k)，则 (myAdd k 0 + 1 = k + 1)
```

看看 `let ih := myAdd_zero k`：中学数学里的“归纳假设”，实际上**就是证明函数在更小的自然数 `k` 上的递归调用**！由于 `k` 严格小于 `k + 1`，编译器知道递归必将终止，从而为无穷多个自然数全部确认了定理的成立 [20, 24]。

### 列表（`List α`）上的归纳法 = 对 `nil` 与 `cons` 的结构递归
完全相同的原则可以推广到**任何**归纳数据结构（列表、二叉树、编译器 AST）！下面请看列表长度函数及其对应性质 `myLength (myAppend xs ys) = myLength xs + myLength ys` 的证明：

```lean
def myAppend {α : Type} : List α → List α → List α
  | [], ys => ys
  | x :: xs, ys => x :: myAppend xs ys

def myLength {α : Type} : List α → Nat
  | [] => 0
  | _ :: xs => myLength xs + 1

-- 纯函数式证明（不使用策略）：与 [] / x :: xs 拥有完全相同的 match 结构！
theorem myLength_append {α : Type} (xs ys : List α) :
    myLength (myAppend xs ys) = myLength xs + myLength ys :=
  match xs with
  | [] =>
      -- myLength (myAppend [] ys) = myLength ys = 0 + myLength ys
      (Nat.zero_add (myLength ys)).symm
  | _ :: xs' =>
      -- 对尾部 xs' 的递归调用生成归纳假设 ih！
      let ih := myLength_append xs' ys
      -- 两边同时 +1 并调整算术结合律
      Eq.trans (congrArg Nat.succ ih) (Nat.succ_add (myLength xs') (myLength ys)).symm
```

亲手写出这些纯证明项能让你彻底看清“底层究竟发生了什么”：其中没有任何魔法。然而，手动调整 `Nat.succ_add` 和 `.symm` 等算术细节很快就会变得繁琐——这正是我们在**模块 04** 中转向**策略模式（Tactic Mode）**（`induction`、`simp`、`rw`）的原因，让证明助手自动为我们构造这些庞大的 $\lambda$ 项！

---

## 实验指导

1. 仅使用函数 `fun` 与二元组 `⟨..., ...⟩`（不使用策略），手写以下命题的证明项：
   * `(A → B) → (B → C) → (A → C)`
   * `(A → B → C) → (A ∧ B → C)` *（反柯里化，uncurrying）*
   * `P ∨ Q → (P → R) → (Q → R) → R` *（析取消去）*
2. 用一段话解释为什么 `def loop : False := loop` 这样的函数会摧毁证明助手的逻辑一致性，以及为什么结合结构递归的 `match` 能够彻底杜绝这一问题。

---

## 参考文献

* **[20]** *Theorem Proving in Lean 4*（第 2、3 章：*Dependent Type Theory* 与 *Propositions and Proofs*）。
* **[24]** Benjamin C. Pierce et al. — *Software Foundations*, Vol. 1: *Logical Foundations*。
* **[36]** David Thrane Christiansen — *Functional Programming in Lean*。