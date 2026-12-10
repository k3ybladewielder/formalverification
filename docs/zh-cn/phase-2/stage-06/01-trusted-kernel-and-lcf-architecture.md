# 01 — LCF 架构与最小可信证明核

[关卡目录](./README.md) | [下一篇：02 — 归纳构造演算（Rocq/Lean 4）对比 HOL 与 Agda](./02-cic-vs-hol-type-theories.md)

---

请问自己一个可靠性工程问题：**你会把一颗卫星或 C 编译器的安全性托付给一个包含 50 万行充满启发式优化的 C++ 软件，还是托付给一个每行代码都可以由人类审计员逐行阅读的 500–4,000 行微小核心？**

SMT 求解器（Z3、cvc5）与 *auto-active* 验证器（Boogie、Dafny）都是庞大且复杂的软件——正如任何大型软件一样，它们的预处理器历史上也曾出现过罕见缺陷，错误地返回 `unsat`！此外，面对嵌套结构归纳或基于**分离逻辑（Separation Logic）**的指针链接结构时，它们也会束手无策。如今甚至连 AI 模型（如 Google DeepMind 的 **AlphaProof**）都能生成复杂的数学证明 [5, 23]。我们究竟如何才能既利用精巧的策略、外部 ATP 乃至神经网络来寻找证明，又绝不冒“接受一个错误定理”的风险？答案就是 **LCF 架构**与 **De Bruijn 准则** [5, 20, 24]。

---

## 核心概念与术语

* **何时 *Auto-Active*/SMT 力所不及：** 在以下场景中，自动验证器往往失败或丧失可预测性：（1）**嵌套归纳**或互递归数据结构上的归纳；（2）**复杂的存在见证构造**；（3）深层**表示不变式**；（4）**分离逻辑**（在 Rocq 的 **Iris** 框架中，使用分离合取 $P * Q$ 验证并发指针数据结构——链表、树、无锁队列）；以及（5）**编译器元理论**（针对整门语言操作语义的证明，如 CompCert）[5, 24]。
* **分离逻辑（$P * Q$）：** 面向堆内存指针的霍尔逻辑扩展。普通合取 $P \land Q$ 允许 `p` 与 `q` 指向同一地址（*aliasing*），而分离合取 **$P * Q$** 断言 $P$ 在堆的一块区域成立、$Q$ 在内存中**完全不相交**的另一块区域成立（例如 `p ↦ 10 * q ↦ 20` 自动保证了 `p ≠ q`！）。
* **TCB（*Trusted Computing Base*，可信计算基）：** 为了相信“已证明”这一裁决结果，我们必须无条件信任的最小代码与公理集合。TCB **之外**的任何缺陷最多导致找不到证明，但**绝不可能**让错误定理蒙混过关！
* **De Bruijn 准则（*De Bruijn Criterion*）：** 被 **Rocq**、**Lean 4** 与 **Agda** 采用的架构原则，要求每一步证明都必须生成一个**显式证明对象**（符合 Curry–Howard 同构的带类型 $\lambda$ 项），并由一个**微小且独立的类型检查器**——即 *trusted kernel*——从头验证 [5]。
* **LCF 证明核（*Logic for Computable Functions*）：** 由 Robin Milner 于 20 世纪 70 年代发明的架构（**Isabelle/HOL** 与 **HOL4** 的基石）。它不在内存中存储庞大的证明树，而是利用实现语言（ML/OCaml）定义一个**抽象数据类型 `thm`**，其所属模块对外封闭所有构造器，仅暴露逻辑的公理与原始推理规则 [5]。
* **策略（*Tactic*）：** 编写在证明核之外的启发式程序（Rocq 中的 `Ltac2`/OCaml、Lean 4 中的元编程或 Isabelle 中的 ML），自顶向下地逆向拆解目标，并尝试生成合法证明项或调用 LCF 原始规则 [5, 20, 24]。
* **终止性检查与严格正性（Strict Positivity）检查：** 在 CIC 中，不终止的函数（`loop x = loop x`）或非严格正性的归纳类型会让人伪造出 `False`（$\bot$）的假“证明”。因此，终止性与正性检查是证明核不可或缺的一部分 [20]。

---

## 1. 从零理解 LCF 架构（不可能伪造 `thm`）

为什么存在缺陷的策略或产生幻觉的 AI **无法**在 LCF 架构中伪造一个定理？请看下面完整的 OCaml/ML 风格教学代码：

```ocaml
(* ================================================================ *)
(* ARQUIVO 1: kernel.ml (TRUSTED KERNEL — ~500 linhas auditáveis!)  *)
(* ================================================================ *)
module Kernel : sig
  type formula = Var of string | Imp of formula * formula
  type thm  (* <--- TIPO ABSTRATO! Quem está fora NAO vê como thm é representado! *)

  val axiom_k      : formula -> formula -> thm       (* |- A -> (B -> A) *)
  val axiom_s      : formula -> formula -> formula -> thm
  val modus_ponens : thm -> thm -> thm               (* De |- A -> B e |- A, gera |- B *)
  val conclude     : thm -> formula                  (* Apenas lê a fórmula provada *)
end = struct
  type formula = Var of string | Imp of formula * formula
  type thm = formula  (* Só dentro deste módulo sabemos que thm = formula *)

  let axiom_k a b = Imp (a, Imp (b, a))
  let axiom_s a b c = Imp (Imp (a, Imp (b, c)), Imp (Imp (a, b), Imp (a, c)))
  let modus_ponens th_ab th_a =
    match th_ab with
    | Imp (a, b) when a = th_a -> b
    | _ -> failwith "Regra primitiva modus_ponens violada!"
  let conclude th = th
end
```

再看**非可信**代码（50 万行策略、SMT 翻译器或 AI）：
```ocaml
(* ================================================================ *)
(* ARQUIVO 2: tactics.ml (NÃO CONFIÁVEL — pode conter bugs!)        *)
(* ================================================================ *)
(* Tática derivada: prova |- P -> P combinando apenas regras do Kernel! *)
let prove_imp_refl (p : Kernel.formula) : Kernel.thm =
  let k1 = Kernel.axiom_k p (Imp (p, p)) in          (* |- P -> ((P -> P) -> P) *)
  let k2 = Kernel.axiom_k p p in                     (* |- P -> (P -> P) *)
  let s  = Kernel.axiom_s p (Imp (p, p)) p in
  Kernel.modus_ponens (Kernel.modus_ponens s k1) k2  (* |- P -> P *)

(* E se um bug tentar retornar diretamente "Imp (True, False)" como thm? *)
(* ERRO DE COMPILAÇÃO! O compilador OCaml impede criar qualquer Kernel.thm fora do Kernel! *)
```
**看懂这个精妙的设计了吗？** 凭借宿主语言的类型系统，内存中物理上不可能存在任何未经 `Kernel` 模块原始规则逐层构造而直接捏造出的 `Kernel.thm` 对象 [5]！

---

## 2. De Bruijn 对比 LCF：隔离可信核的两种方式

```mermaid
flowchart TD
    subgraph DB ["De Bruijn 准则（Rocq / Lean 4 / Agda）"]
        T1["策略引擎（Ltac / Lean Meta / AI）"] -->|"构造"| TERM["带类型 Lambda 项（显式证明对象）"]
        TERM -->|"独立审计"| K1["最小类型检查器（Kernel）"]
        K1 -->|"类型正确？"| OK1["定理被接受（可导出给外部检验器！）"]
    end

    subgraph LCF ["LCF 架构（Isabelle/HOL / HOL4）"]
        T2["策略 / Sledgehammer（ML）"] -->|"仅调用受保护模块的 API"| K2["Kernel 模块：抽象类型 thm"]
        K2 -->|"执行公理与原始推理规则"| OK2["内存中已认证的 thm 值"]
    end
```

*De Bruijn 准则（Lean 4 / Rocq）的额外优势：* 由于证明变成了**可导出的显式 $\lambda$ 项**，极小且独立的外部检查器（如 `lean4checker`）甚至无需信任主编译器就能从头复验所有定理 [5, 23]！

---

## 3. 查看证明项并理解严格正性（Strict Positivity）

在 Curry–Howard 同构（关卡 02）下，策略所做的不过是组装一个提交给证明核的带类型函数式项 [20, 24]：

```lean
theorem and_comm_tactic (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  cases h with
  | intro hp hq => exact ⟨hq, hp⟩

#print and_comm_tactic
-- Saída real:
-- fun P Q h => And.casesOn h fun hp hq => ⟨hq, hp⟩
```
在 Rocq 中，`Print and_comm_tactic.` 会输出证明项 `match H with | conj HP HQ => conj HQ HP end`。

### 为什么证明核要求归纳类型满足严格正性？
设想如果证明核允许你声明一个 `Bad` 出现在箭头（`->`）**左侧**的归纳类型：
```lean
-- REJEITADO PELO KERNEL (non-positive occurrence of Bad!):
-- inductive Bad : Type where | mk : (Bad → False) → Bad
```
如果允许这种定义，我们就能写 `delta (x : Bad) : False := match x with | .mk f => f x`，随后将 `delta (.mk delta)` 应用于自身，便能凭空造出**一个 `False` 的证明**——瞬间摧毁整个逻辑体系的一致性！因此，检查严格正性与终止性是 *trusted kernel* 不可省略的核心职责 [20]。

---

## 4. 在实践中审计 TCB：`#print axioms` 与 `Print Assumptions`

即便拥有微小的证明核，如果你声明了一个错误的 `axiom` 或遗漏了一个 `sorry` / `Admitted`，依然会击穿 TCB：
```lean
#print axioms and_comm_tactic
-- 'and_comm_tactic' does not depend on any axioms
```
如果某个辅助引理中藏有任何 `sorry`，Lean 会立刻报警 `depends on axioms: [sorryAx]`。在 **Rocq** 中，等价命令是 `Print Assumptions meu_teorema.`（返回 `Closed under the global context` 表示零额外公理！）[20, 24]。

---

## 常见陷阱

1. **为了“赶进度”而声明一个不一致的 `Axiom`：** 这是 ITP 版本的 *Ex Falso Quodlibet*。务必运行 `#print axioms` / `Print Assumptions`，确认只依赖预期的标准公理（例如 Lean 4 中的 `propext`、`Classical.choice`、`Quot.sound`）。
2. **误以为 `bv_decide` 或 `Sledgehammer` 把 CaDiCaL/Z3 放进了 TCB：** 并没有！`bv_decide` 在 TCB 之外运行 CaDiCaL 以获取 **LRAT** 证明证书，随后 Lean 证明核在内部亲自校验该 LRAT 证书 [5, 23]。
3. **混淆数学模型证明与提取代码的正确性：** 证明核只保证数学模型本身正确；如果代码提取或初始规约有误，缺陷就位于核外。

---

## 实验指导

1. 在 **Lean 4** 或 **Rocq** 中使用策略证明三个命题逻辑与一阶逻辑定理，并用 `#print` / `Print` 查看生成的 lambda 证明项 [20, 24]。
2. 不使用 `by` / `Proof.`，手工写出其中一个 lambda 证明项，直观体验证明核直接校验的内容。
3. 在一个辅助引理中插入 `sorry` / `Admitted` 前后分别运行 `#print axioms` / `Print Assumptions`，观察 TCB 审计输出的变化。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Artigo](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
