# 02 — 归纳构造演算（Rocq/Lean 4）对比 HOL 与 Agda

[关卡目录](./README.md) | [上一篇：01 — LCF 架构与最小可信证明核](./01-trusted-kernel-and-lcf-architecture.md) | [下一篇：03 — 策略语言、内嵌自动化与 ATP/SMT 桥梁](./03-tactics-and-automation-bridges.md)

---

踏入交互式定理证明助手的世界时，你会遇到四大巨头——**Rocq**、**Lean 4**、**Isabelle/HOL** 与 **Agda**——并立刻产生一个疑问：*“既然它们都是交互式证明器，为什么 Lean 4 和 Rocq 允许构造依赖于数字的类型（例如精确长度为 `n` 的向量 `Vec α n`），而 Isabelle/HOL 却禁止这样做——但 Isabelle/HOL 依然成功验证了整个 **seL4** 操作系统微内核？”*

答案在于各自选择的**数学基础**：**归纳构造演算（CIC）**对比**简单高阶逻辑（HOL）** [5, 20, 23]。

---

## 核心概念与术语

* **归纳构造演算（CIC — *Calculus of Inductive Constructions*）：** **Rocq** 与 **Lean 4** 所采用的依赖类型理论，借助三大支柱将函数式编程与数理逻辑统一在同一门语言中 [5, 20]：
  1. **依赖类型（$\Pi$ 与 $\Sigma$）：**
     * **$\Pi$ 类型（`(x : A) → P x`）：** 返回类型 `P x` 可以依赖于参数 `x` 的**值**（在普通语言的泛型中，返回类型只能依赖于另一个类型 `T`，绝不能依赖于数值 `n`！）。
     * **$\Sigma$ 类型（`Σ x : A, P x` 或 `{ x : A // P x }`）：** 依赖序对，将值 `x` 与一条证明 `x` 满足 `P x` 的证明对象**绑定在一起**。
  2. **归纳类型（Inductive Types）：** 由其合法构造子定义的类型（`Nat`、`List`、`Even`）。
  3. **累积宇宙层次（`Type 0 : Type 1 : Type 2 ...`）：** 若允许 `Type : Type`，就会触发逻辑悖论（Girard 悖论，类似于罗素悖论：所有不包含自身的集合所组成的集合）。因此每个宇宙都必须居住在更高一级宇宙中：

     $$\text{Nat} : \text{Type}_0, \qquad \text{List } \text{Nat} : \text{Type}_0, \qquad \text{List } \text{Type}_0 : \text{Type}_1, \qquad \text{Type}_u : \text{Type}_{u+1}$$

     * **通俗读法：** `Nat` 与 `List Nat` 位于第 0 层（`Type 0`）；而以类型为元素的列表（`List Type 0`）必须位于第 1 层（`Type 1`）；任意层级 $u$ 的宇宙位于 $u + 1$ 层，从而彻底封死自指循环。
* **`Prop` 对比 `Type`（`Set`）：** 在 Rocq 与 Lean 4 中，逻辑断言（`2 + 2 = 4`、`Sorted xs`）居住在特殊宇宙 **`Prop`** 中，而可执行数据（`Nat`、`List Nat`）居住在 **`Type`**（在 Rocq 中亦为 `Set`）中 [5, 20]。在编译或代码提取时，**`Prop` 中的一切都会被擦除**（运行时零开销！）。
* **证明无关性（*Proof Irrelevance*）：** 认为你*如何*证明 `P : Prop` 并不重要——任意两个证明 `h1 h2 : P` 都是等价的：

  $$\forall (P : \text{Prop})\, (h_1\, h_2 : P).\; h_1 = h_2$$

  * **通俗读法：** 对 `Prop` 中的任意命题 $P$，关于 $P$ 的两个不同证明 $h_1$ 与 $h_2$ 被视为相等。
  * **Lean 4 与 Rocq 的差异：** 在 **Lean 4** 中，*proof irrelevance* 是证明核原生支持且按定义成立的（`rfl` 可直接证出 `h1 = h2`！）。而在 **Rocq** 的经典 `Prop` 中并非按定义成立（需要可选公理或使用 `SProp` 宇宙）[5, 20, 23]。
* **大消去限制（*Large Elimination*，`Prop` $\to$ `Type`）：** 正因为 `Prop` 在运行时会被擦除且两个证明彼此不可区分，CIC **禁止**拆开 `Prop` 中的存在证明 `∃ x, P x` 来提取出 `Type` 中的数字 `Nat`。若需提取数据，必须使用居住在 `Type` 中的子类型 `{ x : Nat // P x }`。
* **HOL（*Higher-Order Logic* / Church 简单类型论）：** **Isabelle/HOL** 的经典逻辑基础。它没有依赖类型也没有无穷宇宙层次；提供多态简单类型（`'a list`）、经典全函数以及**类型类**（*type classes*）[5]。
* **Isar（*Intelligible Semi-Automated Reasoning*）：** Isabelle/HOL 的声明式证明语言，旨在让证明脚本读起来像结构化的数学论文（`assume ... have ... show ...`）[5]。
* **Agda：** 基于 Martin-Löf 类型论（MLTT）的构造性证明助手，没有独立的策略语言：用户直接通过**依赖模式匹配（*dependent pattern matching*）**编写递归函数 [5]。

---

## 1. 四大 ITP 生态技术对比

| 维度 | Rocq Prover（原 Coq） | Lean 4 | Isabelle / HOL | Agda |
| :--- | :--- | :--- | :--- | :--- |
| **逻辑基础** | CIC（默认直觉主义；经典逻辑可选）[5, 24] | CIC + 原生 `Prop` 证明无关性 + `Classical.choice` [20, 23] | **HOL**（经典高阶逻辑 + 简单类型 + *locales*）[5] | Martin-Löf 类型论（直觉主义；依赖模式匹配）[5] |
| **主要证明风格** | 命令式策略（`Ltac`/`Ltac2`）+ *SSReflect* [24, 37] | 结构化策略 + 卫生宏/元编程 [20, 23] | 声明式（**Isar**）+ 策略 + **Sledgehammer** [5] | 带交互式空洞（`?`）的直接证明项，无策略语言 [5] |
| **代码提取 / 编译** | 提取为 OCaml / Haskell / Scheme | 自举编译为原生 C 代码（*self-hosted*）[23, 36] | 生成 SML、OCaml、Haskell、Scala 代码 | 通过 GHC（Haskell）或 JS 编译 |
| **权威参考教材** | *Software Foundations* 第 1–6 卷 [24, 37] | *Theorem Proving in Lean 4*、*Functional Programming in Lean* [20, 21, 36] | *Concrete Semantics*（Nipkow & Klein） | *Programming Language Foundations in Agda (PLFA)* [5] |
| **工业级里程碑** | **CompCert** 编译器、并发分离逻辑 **Iris**（*RustBelt*）[5, 24] | **`mathlib`**、Google 的 **SymM** 与 **Anneal**（面向 Rust `unsafe`）、**AlphaProof** [5, 23, 27] | **seL4** 微内核、协议与硬件验证 [5] | 编程语言理论、Cubical Agda [5] |

---

## 2. 并列代码示例：CIC（Rocq / Lean 4）对比 HOL（Isabelle）与 Agda

### 示例 A：四大系统中 $n + 0 = n$ 的归纳证明

* **Rocq（CIC — `Ltac` 策略）：**
  ```coq
  Theorem add_n_0 : forall n : nat, n + 0 = n.
  Proof.
    intros n. induction n as [| n' IH].
    - reflexivity.
    - simpl. rewrite IH. reflexivity.
  Qed.
  ```
* **Lean 4（CIC — 策略 + `simp`）：**
  ```lean
  theorem add_n_0 (n : Nat) : n + 0 = n := by
    induction n with
    | zero => rfl
    | succ n' ih => simp [Nat.add_succ, ih]
  ```
* **Isabelle/HOL（HOL — Isar 声明式风格）：**
  ```isabelle
  lemma add_n_0: "(n::nat) + 0 = n"
  proof (induction n)
    case 0
    then show ?case by simp
  next
    case (Suc n)
    then show ?case by simp
  qed
  ```
* **Agda（MLTT — 直接依赖模式匹配）：**
  ```agda
  add-n-0 : ∀ (n : ℕ) → n + 0 ≡ n
  add-n-0 zero    = refl
  add-n-0 (suc n) = cong suc (add-n-0 n)
  ```

### 示例 B：Lean 4 中的 *Proof Irrelevance* 与 `Prop` 对比 `Type`
在实践中体会 `Prop` 与 `Type`（子类型）的区别：
```lean
-- 1. Proof irrelevance nativa em Prop: quaisquer duas provas sao identicas para o kernel!
theorem two_proofs_equal (P : Prop) (h1 h2 : P) : h1 = h2 := rfl

-- 2. ERRO (Large Elimination): tentar extrair Nat (Type) de Exists (Prop) falha!
-- def bad_extract (h : ∃ n : Nat, n > 5) : Nat := match h with | ⟨n, _⟩ => n

-- 3. CORRETO: usar Subtype { n : Nat // n > 5 } (que mora em Type, carregando o dado + prova!)
def safe_extract (x : { n : Nat // n > 5 }) : Nat := x.val
```
编译为原生 C 代码时，`x.val` 就是一个普通的 `Nat`，而证明字段 `x.property : n > 5` 则被 **100% 擦除**！

---

## 3. 设计权衡：`Vec α n`（CIC）对比 `'a list` + 前置条件（HOL）

在 CIC（Lean 4 / Rocq / Agda）中，我们可以把长度直接编码进类型里：
```lean
inductive Vec (α : Type) : Nat → Type where
  | nil  : Vec α 0
  | cons : α → Vec α n → Vec α (n + 1)

def safeHead {α : Type} {n : Nat} : Vec α (n + 1) → α
  | .cons x _ => x   -- Nao precisa de caso nil: Vec α 0 e impossivel aqui!
```
而在 **Isabelle/HOL** 中不存在依赖类型——我们只需写 `hd :: "'a list ⇒ 'a"` 并搭配逻辑前置条件 `xs ≠ []`（或 `length xs > 0`）。
* **为什么 HOL 选择放弃 `Vec α n`？** 没有依赖类型，把 HOL 目标翻译为一阶逻辑就变得极其直接干净，这使得 **Sledgehammer** 配合 Vampire、E Prover 与 Z3 时展现出惊人的自动化威力 [5]。
* **为什么连 Lean 4 和 Rocq 用户在大型算法中也常回避 `Vec α n`？** 如 *Software Foundations* 第 3 卷 [24] 所述，带索引列表（`Vec α (n + m)` 对比 `Vec α (m + n)`）会迫使你在类型层面重写等式（*heterogeneous equality* / `HEq`）。将 `List α`（位于 `Type`）与 `xs.length = n`（位于 `Prop`）分离，通常能减少 10 倍以上的工程摩擦！

---

## 4. 当代大规模工业应用

* **Rocq（CompCert 与 Iris）：** 端到端经验证的优化 C 编译器（**CompCert**）以及对并发 Rust 库的验证（**Iris / RustBelt**）[5, 24]。
* **Isabelle/HOL（seL4）：** 从功能规约一路验证至二进制代码的操作系统微内核 [5]。
* **Lean 4（`mathlib`、SymM、Anneal、AlphaProof）：** 形式化数学库 `mathlib`、Google 用于验证 **`unsafe` Rust 代码**的工业工具（**SymM** 与 **Anneal**），以及 **AlphaProof** 等神经符号系统 [5, 23, 27]。

---

## 常见陷阱

1. **试图拆开 `Prop` 证明来返回 `Type` 数据：** 当运行时确实需要用到该值时，请使用子类型 `{ x : A // P x }`（位于 `Type` 中的 $\Sigma$ 类型）[20]。
2. **忽略究竟是哪个参数驱动了递归（`0 + n` 对比 `n + 0`）：** 一侧可以直接用 `rfl` 闭合，另一侧则必须做 `induction`！
3. **过早滥用 `Vec α n`：** 每当长度会动态变化时，请先从 `List α` + `Prop` 谓词入手 [24]。

---

## 实验指导

1. 为第 11–12 周选定你的主力生态（**Lean 4** 或 **Rocq**）[36]。
2. 在 **Lean 4** 中：完成 *Theorem Proving in Lean 4* [20] 的策略、归纳类型与归纳法章节以及 *Mathematics in Lean* 的练习 [23, 36]。在 **Rocq** 中：完成 *Software Foundations* [24, 37] 的 `IndProp.v`、`Maps.v` 与 `Imp.v` / 第 3 卷开头部分。
3. 分别使用 `Vec α n` 与 `List α` + `xs.length > 0` 实现 `safeHead` 和 `append`，亲身对比依赖类型等式（`n + m = m + n`）带来的额外代价。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[21]** Theorem Proving in Lean 4 (PDF Print) ([PDF](http://anggtwu.net/snarf/https/lean-lang.org/theorem_proving_in_lean4/print.pdf))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Artigo](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
* **[27]** Theorem Proving in Industry with Lean ([Apresentação](https://lean-lang.org/presentations/20260604_DFMD/))
* **[36]** Next Steps - Functional Programming in Lean ([Livro](https://lean-lang.org/functional_programming_in_lean/Next-Steps/))
* **[37]** Rocq Books ([Lista](https://rocq-prover.org/books))
