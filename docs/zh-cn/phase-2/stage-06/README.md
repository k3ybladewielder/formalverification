# 关卡 06：交互式定理证明器（ITP）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)

---

## 为什么本关卡至关重要

*Auto-active* 验证器（关卡 05）在问题处于 SMT 求解器的启发式预算范围内时表现非常出色。然而，在系统工程与形式化数学的前沿，存在许多任何 SMT 都无法独自解决的性质：**嵌套结构归纳**、操纵**指针链接结构**（链表、平衡树、基于**分离逻辑**的并发图），以及**编译器与编程语言的元理论**（例如 **CompCert** 中证明整个编译器对任意 C 程序都保持语义等价）[5, 24]。

此外，还存在一个信任问题：*如果一个验证器本身有数十万行复杂代码，我们凭什么相信它给出的证明？* **交互式定理证明器（ITP — *Interactive Theorem Provers*）**同时解决了这两个问题：它们提供几乎无限的数学表达力，并通过一个**极小的可信证明核（*trusted kernel*）**来校验每一步推导，从而即便在使用复杂策略、外部 ATP 或人工智能的情况下依然确保绝对可靠（soundness）[5, 20, 23]。

## 概览

**关卡 06**（第二阶段第 11–12 周）站在表达能力阶梯的顶端，为**定理证明（Theorem Proving）**专题画上句号 [5, 20, 24]：
1. **LCF 架构与最小可信证明核：** **De Bruijn 准则**与 **LCF 架构**中的抽象类型 `thm` 如何将可信计算基（*Trusted Computing Base*，TCB）隔离在区区几千行可人工审计的代码之内 [5, 20]。
2. **CIC 对比 HOL 与 Agda：** 实践层面对比**归纳构造演算**（**Rocq** 与 **Lean 4** — `Prop` 对比 `Type` 宇宙、证明无关性 *proof irrelevance*、依赖类型）、**高阶逻辑**（**Isabelle/HOL** — 简单类型、Isar、*seL4*）以及 **Agda** [5, 20, 23, 27]。
3. **策略语言、内嵌自动化与认证桥梁：** 证明状态操作（`intro`、`apply`、`cases`/`destruct`、`induction`、`rw`、`simp`）、线性算术决策器（`lia`/`omega`）、自动搜索（`auto`/`aesop`）以及通往 SAT/ATP 的安全桥梁（带 LRAT 证书的 `bv_decide` 与 **Sledgehammer**）[5, 20, 23, 24]。
4. **第二阶段实践里程碑：** 在严禁使用 `sorry`/`Admitted` 或额外公理的前提下，完整验证**插入排序**（`Sorted` + `Permutation`）或**二叉搜索树（BST）**的功能正确性 [24]。

---

## 前置基础与符号速查指南

本关卡建立在**第一阶段（关卡 02）**的 Curry–Howard 同构以及 Lean 4 / Rocq 入门知识之上。

| 符号 / 术语 | 名称 | 通俗读法 | 速览示例 |
| :--- | :--- | :--- | :--- |
| $\Gamma \vdash G$ | 证明状态（*Goal*） | “在局部假设 $\Gamma$ 下，我们需要证明目标 $G$” | `x : Nat, h : x > 0 ⊢ x + 1 > 1` |
| `Prop` 对比 `Type` | CIC 中的宇宙 | “逻辑命题宇宙”对比“可计算数据宇宙” | `2 + 2 = 4 : Prop`; `Nat : Type` |
| `(x : A) -> P x` | 依赖 $\Pi$ 类型 | “对任意类型为 `A` 的 `x`，返回类型为 `P x` 的证明或值” | 返回类型取决于 `x` 的具体取值 |
| `thm`（LCF） | 定理抽象类型 | “只有证明核才能构造的认证对象” | 策略无法伪造一个 `thm` |
| `IH` | 归纳假设 | “自动获得的定理对更小子结构成立的假设” | 在 `x :: xs` 中，`IH` 对 `xs` 成立 |
| `rfl` / `reflexivity` | 定义等价（Definitional Equality） | “两侧经计算化简为完全相同的范式” | `2 + 3 = 5` 可直接用 `rfl` 闭合 |
| `rw` / `rewrite` | 等式重写 | “利用等式 `h` 将左侧替换为右侧” | `rw [h]` 或 `rw [← h]`（反向重写） |
| `sorry` / `Admitted` | 证明缺口 | “跳过证明的临时魔法公理（交付时严禁出现！）” | `#print axioms` 会暴露 `sorryAx` |
| `Sorted` + `Perm` | 排序完整规约 | “输出有序**且**与输入包含完全相同的元素” | 返回 `[]` 满足 `Sorted`，但无法通过 `Perm` |

---

## 关卡 06 架构图

```mermaid
flowchart LR
    USER["工程师 / 数学家"] -->|"策略脚本（intro、induction、rw、simp）"| TAC["策略引擎（非可信 — 模块 03）"]
    TAC <-->|"ATP / SAT 桥梁"| BRIDGE["Sledgehammer（Isabelle）/ bv_decide CaDiCaL（Lean 4）"]
    TAC -->|"带类型 Lambda 项或 LCF 推导"| KERNEL["最小逻辑证明核（Trusted Kernel — 模块 01）"]
    KERNEL -->|"De Bruijn / LCF：原始类型规则（CIC / HOL — 模块 02）"| VER{"项 / thm 合法？"}
    VER -->|"是 + TCB 干净"| QED["认证定理：插入排序 / BST（模块 04）"]
    VER -->|"否"| ERR["被证明核拒绝！"]
```

---

## 主题索引

| # | 文档 | 核心技术焦点 | 对验证的直接影响 |
| :--- | :--- | :--- | :--- |
| **01** | [LCF 架构与最小可信证明核](./01-trusted-kernel-and-lcf-architecture.md) | *Auto-active* 的边界、分离逻辑（Iris）、可信计算基（TCB）、De Bruijn 准则、**LCF** 架构与 `#print` / `#print axioms` | 理解为什么复杂策略、外部 SAT 或 AI 中的缺陷绝不可能让错误定理通过校验 |
| **02** | [归纳构造演算（Rocq/Lean 4）对比 HOL 与 Agda](./02-cic-vs-hol-type-theories.md) | **CIC**（`Prop` 对比 `Type`、*proof irrelevance*、宇宙、*large elimination*）对比 **HOL**（Isabelle/Isar、seL4）对比 **Agda**、并列代码及工业应用（SymM、Anneal、AlphaProof） | 在形式化数学、经验证编译器与系统代码之间选择最合适的逻辑基础 |
| **03** | [策略语言、内嵌自动化与 ATP/SMT 桥梁](./03-tactics-and-automation-bridges.md) | 证明状态演化（`intro`、`apply`、`cases`、`induction`、`rw`、`simp`）、`lia`/`omega`、`auto`/`aesop`、**Sledgehammer** 与 **`bv_decide`**（LRAT） | 在不扩大 TCB 的前提下，将交互式严谨性与算术决策及经验证 *bit-blasting* 结合 |
| **04** | [实践里程碑：经验证排序算法与数据结构](./04-verified-sorting-and-data-structures.md) | 双重规约（`Sorted` + `Permutation`）、Lean 4 与 Rocq 中带注释的*插入排序*分步证明，以及 BST 替代路线 | 无 `sorry`/`Admitted` 交付第二阶段最终里程碑，并衔接到第三阶段（模型检测） |

---

## 周学习计划（第 11–12 周）

* **第 11 周 — LCF 证明核、CIC/HOL 与策略熟练度（模块 01、02、03）：**
  * *理论（4–5 小时）：* 学习 LCF 架构对比 De Bruijn 准则、CIC（`Prop`/`Type`、*proof irrelevance*）与 HOL 的区别，以及认证桥梁（`bv_decide`、Sledgehammer）的工作机制 [5, 20, 23]。
  * *实践（5–6 小时）：* 选定主力生态（**Lean 4** 或 **Rocq**）[36]：
    * *选择 Lean 4：* 完成 *Theorem Proving in Lean 4* [20] 中的策略、归纳类型与归纳法章节，以及 *Mathematics in Lean* 的练习。
    * *选择 Rocq：* 完成 *Software Foundations* [24, 37] 第 2 卷的 `IndProp.v`、`Maps.v` 与 `Imp.v`（或第 3 卷 *Verified Functional Algorithms* 开头部分）。
  * *调试（2–3 小时）：* 在带累加器的证明（`rev_acc`）中练习 `revert`/`generalize dependent`，使用 `#print`/`Print` 检查证明项，并用 `#print axioms`/`Print Assumptions` 审计 TCB。
* **第 12 周 — 第二阶段最终里程碑（模块 04）：**
  * *开发（6–8 小时）：* 完整形式化并证明——**零 `sorry` / `Admitted` 且零额外公理**——*插入排序*（或带良基终止证明的*归并排序*）同时满足 `Sorted` **与** `Permutation`，**或者**证明二叉搜索树（`BST`）在 `insert` 下保持不变式且 `lookup` 正确 [24]。
  * *审计与总结（3–4 小时）：* 在命令行编译（`lake build`/`lean` 或 `coqc`），运行 `#print axioms` / `Print Assumptions`，并撰写一份综合对比报告，串联第二阶段的四个关卡（SAT/SMT $\to$ ATP $\to$ *Auto-Active* $\to$ ITP）[1, 5]。

---

## 学习交付物检查清单

- [ ] **TCB 与证明项审计：** 使用策略证明基础定理，用 `#print` / `Print` 查看证明项，并通过 `#print axioms` / `Print Assumptions` 验证不含 `sorryAx`。
- [ ] **策略与自动化熟练运用：** 在列表与 `BitVec` 上熟练使用 `induction`、`revert`/`generalize dependent`、`omega`/`lia` 以及（在 Lean 4 中）`bv_decide`。
- [ ] **第二阶段最终里程碑（零缺口）：** 在命令行成功编译 Lean 4 或 Rocq 源文件，证明 `Sorted (sort xs) ∧ Perm xs (sort xs)`（或完整 `BST` 不变式），且 `#print axioms` / `Print Assumptions` 输出干净 [20, 24]。

---

## 导航

* **返回上层：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)
* **上一关卡：** [← 关卡 05：演绎式程序验证（*Auto-Active*）](../stage-05/README.md)
* **开始阅读：** [01 — LCF 架构与最小可信证明核](./01-trusted-kernel-and-lcf-architecture.md)
* **下一阶段 / 关卡：** [关卡 07：迁移系统与时序逻辑（LTL 与 CTL） →](../../phase-3/stage-07/README.md)

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Artigo](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
* **[27]** Theorem Proving in Industry with Lean ([Apresentação](https://lean-lang.org/presentations/20260604_DFMD/))
* **[36]** Next Steps - Functional Programming in Lean ([Livro](https://lean-lang.org/functional_programming_in_lean/Next-Steps/))
* **[37]** Rocq Books ([Lista](https://rocq-prover.org/books))
