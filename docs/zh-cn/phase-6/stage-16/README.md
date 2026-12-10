# 关卡 16：程序综合（SyGuS）与最终综合项目（Capstone）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md) | [32 周执行计划](../../schedule.md)

---

## 为什么这一关卡至关重要

关卡 15 针对无穷时序序列综合出了**反应式控制器**；而**关卡 16（第 31–32 周）**则将形式化综合直接应用于**程序代码本身**——自动生成对**所有**可能输入均保证正确的算术函数、循环不变式以及高性能无分支（*branchless*）例程（位技巧 *bit-twiddling*、超优化 *superoptimization*）[7, 41, 59, 60]——并以贯穿全课程的**最终综合项目（*Capstone*）**为 32 周学习画上句号[41]。

在**第 31 周**，我们学习 **SyGuS（*Syntax-Guided Synthesis*，语法制导综合）**范式：它将二阶逻辑下的数学规约（$\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$）与**上下文无关文法（CFG）** $G$ 给出的结构约束结合在一起[7, 59, 60]。我们将深入 **CEGIS** 循环、**cvc5** 中的 ***solution fitting*** 以及 **Rosette** 中的**草图综合（*sketching*）**如何求解这一问题——并剖析为何表述方式的选择能让同一任务的综合时间从 **1.5 小时骤降至约 2 秒**（案例 `#10578`）[7, 61, 62]。在**第 32 周**，**Capstone** 将把本课程全部五大领域汇集到同一个关键组件中，形成附带详尽**保证论证（*Assurance Case*）**与可审计**可信计算基（TCB）**的完整交付物[5, 11, 15, 41]。

| 方法 | 工程师需要编写什么 | 引擎 / 算法 | 最佳适用场景 |
| :--- | :--- | :--- | :--- |
| **SyGuS（`cvc5`）** | 规约 $\forall \vec{x}.\, P[f, \vec{x}]$ + 文法 CFG $G$ | CEGIS + 合一（Unification）+ *Solution Fitting* [7, 59] | 位技巧、循环不变式（`synth-inv`）、算术函数 |
| **草图综合（`Rosette`）** | Racket 代码骨架 + 空洞 `choose` + `assert` | 部分符号执行 + 底层 SMT 求解器[61] | 整体结构已知但常量或分支选择未定的例程[62] |
| **Capstone（第 32 周）** | TLA+ 模型 + 经验证 C/Rust 代码 + Alive2/SyGuS | 多范式流水线 + *Assurance Case* [41] | 端到端真实关键系统组件[5, 41] |

---

## 前置基础与符号速查指南

本关卡衔接了 SMT 逻辑（关卡 3）、霍尔逻辑不变式（关卡 5）、TLA+/CBMC/Kani 模型检测（第 3–4 阶段）以及 Alive2 等价性验证（关卡 14）。下表总结了核心符号与概念：

| 符号 / 术语 | 通俗读法 | 在关卡 16 中的作用 |
| :--- | :--- | :--- |
| $\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$ | “存在函数 $f$，使得对所有输入 $\vec{x}$ 均有 $P$ 成立” | **二阶逻辑**形式化的程序综合查询[7, 60] |
| $G$ 与 $L(G)$ | 上下文无关文法（$G$）及其生成语言（$L(G)$） | 规定构造 $f$ 时允许使用的语法积木块[7, 60] |
| **CEGIS** | *Counter-Example Guided Inductive Synthesis*（反例制导归纳综合） | 在*学习器（Learner）*（提出 $f_t$）与*验证器（Verifier）*（寻找 $\vec{x}^*$）之间交替迭代的闭环[25, 61] |
| $E_t$ 与 $\vec{x}^*$ | 有限示例集（$E_t$）与反例（$\vec{x}^*$） | 不断累积的测试点集合，直至 *Verifier* 返回 `UNSAT`[25, 61] |
| `choose` / `??` | 符号选择空洞（*sketching*） | 程序骨架中由 **Rosette** 自动填补的缺失片段[7, 61] |
| $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | 目标程序精化源程序 | *Capstone* 第 3 阶段中 **Alive2** 的校验准则[15, 16] |
| **TCB** | *Trusted Computing Base*（可信计算基） | 未经形式化证明而必须*假定*其正确性的最小组件集合[5, 15] |

```mermaid
flowchart LR
    SyGuS["SyGuS 建模（语义规约 + CFG 文法）"] --> CEGIS["CEGIS 循环（Learner <-> SMT Verifier）"]
    Rosette["Rosette 草图综合（define-symbolic / choose）"] --> SMT["底层求解器（Z3 / cvc5）"]
    CEGIS --> CodeSynth["按构造保证正确的综合例程"]
    SMT --> CodeSynth
    TLA["第 1 步: TLA+ / UPPAAL（协议建模）"] --> CodeVer["第 2 步: Frama-C + CBMC 或 Kani + Verus"]
    CodeSynth -.->|"无分支子例程"| CodeVer
    CodeVer --> Equiv["第 3 步: Alive2 (alive-tv) 或程序综合"]
    Equiv --> Cap["第 4 步: Assurance Case 与 TCB（第 32 周）"]
```

---

## 模块索引

| # | 文档 | 理论与算法重点 | 工程实践与工具链影响 |
| :--- | :--- | :--- | :--- |
| **01** | [SyGuS 形式化建模：二阶逻辑与上下文无关文法（CFG）](./01-sygus-formulation-and-cfgs.md) | $\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$、背景理论 $T$、CFG $G$ 与 $L(G)$ 的作用、防止过拟合 | 在 `LIA` 与 `BV` 上编写完整的 **SyGuS-IF** 问题（`synth-fun`、`synth-inv`、`constraint`）[7, 54, 59, 60] |
| **02** | [CEGIS 归纳循环与 *Solution Fitting*](./02-cegis-and-solution-fitting.md) | 通过 *Learner* + SMT *Verifier* 消去 $\exists\forall$ 交替、4 轮完整推演、合一与 ***solution fitting*** | 剖析 **cvc5** 如何在 $L(G)$ 内发现候选程序并通过 `UNSAT` 证毕全局正确性[7, 25, 59, 61] |
| **03** | [cvc5（SyGuS-IF）、Rosette 与问题建模对性能的影响（`#10578`）](./03-cvc5-sygus-and-rosette-sketching.md) | 求解器辅助编程与 *sketching*（`choose`）、符号执行以及 **`#10578`** 案例解析 | **cvc5（`--lang=sygus2`）**与 **Rosette** 可运行实例（约 2 秒 vs. 1.5 小时）[7, 59, 61, 62] |
| **04** | [最终综合项目（Capstone）：多范式验证流水线](./04-capstone-multi-paradigm-verification.md) | 贯穿 4 个阶段的 *Ring Buffer* 完整架构（TLA+、Frama-C/CBMC 或 Kani/Verus、Alive2/SyGuS、**TCB**） | 第 32 周 *Assurance Case* 实战指南、课后进阶方向与学术会议索引[5, 15, 23, 41] |

---

## 双周学习计划（第 31–32 周）

* **第 31 周 — 程序综合（SyGuS、CEGIS 与 Rosette）：**
  * 阅读模块 **01**、**02** 与 **03**，理解为何 CFG $G$ 能防止生成庞大查找表，并逐轮手工推演 CEGIS 直至 `UNSAT`[7, 60]。
  * 安装并运行 **`cvc5`**（`--lang=sygus2`）与 **Racket + Rosette**（`#lang rosette`），完成 `LIA` 函数、循环不变式（`synth-inv`）与位运算技巧（`BV`）任务，并复现 `#10578` 所讨论的建模性能差异[59, 62]。
* **第 32 周 — 最终综合项目（Capstone）：**
  * 阅读模块 **04** 并选定一个边界清晰的单一目标（如 SPSC *ring buffer* 或二进制数据包校验器）[41]。
  * 串联执行全部 4 个阶段（TLA+ $\to$ Frama-C/CBMC 或 Kani/Verus $\to$ Alive2/SyGuS），并撰写包含显式 **TCB** 清单的 ***Assurance Case*** 报告[5, 15, 41]。

---

## 交付物清单

- [ ] 使用 **cvc5**（`--lang=sygus2`）编写并运行 3 个 `.sy` 问题：一个 `LIA` 函数、一个循环 `synth-inv` 与一个无分支 `BV` 例程[59, 60]。
- [ ] 使用 **Rosette**（`#lang rosette`）实现一个 *sketch*，并在实验上对比其与直接 SyGuS 建模的运行耗时[61, 62]。
- [ ] 完成第 32 周 **Capstone**，针对同一组件交付第 1、2、3 阶段的可复现验证产物[41]。
- [ ] 提交完整的 ***Assurance Case***，回答四项核心审计问题（已证明性质、假设与边界、模型-代码对应关系、**TCB**）[15, 41]。

---

## 完成课程的实用工程建议

1. **保持 SyGuS 中的 CFG 文法精简克制：** 每当 `.sy` 文件出现超时，果断裁剪冗余算子，或切换为 **Rosette** 中的结构化 *sketch*[59, 62]。
2. **切勿跳过 *Capstone* 第 4 阶段：** 多范式验证项目的工程价值，很大程度上体现在你能否清晰界定“哪些已被证明、哪些仍留在 **TCB** 中”[15, 41]。
3. **保留全部可复现命令与日志：** 一份专业级 *Assurance Case* 必须精确记录每一步使用的工具版本（`cvc5`、`frama-c`、`cbmc`、`kani`、`alive-tv`）与完整命令行参数[41]。

### 32 周课程收官展望
完成关卡 16 后，你已系统走过现代形式化验证的全景版图——从命题逻辑（关卡 1）和演绎/SMT 证明（关卡 2–6），到模型检测与抽象解释（关卡 7–12）、硬件与编译器等价性验证（关卡 13–14），直至反应式综合、程序综合与多范式集成（关卡 15–16）。这套工具箱将使你能够为任何真实高可靠关键系统精准挑选验证引擎——或将多种引擎协同纳入同一份 *Assurance Case* 之中[1, 5, 41]。

> [!NOTE]
> **Capstone 起步提示：** 先编写一个仅包含 2–3 条清晰不变式的最小 TLA+ 模型，随后再把同一不变式翻译为 ACSL/Kani 契约，最后再叠加性能优化或综合生成的子例程[41]。
> * **推荐执行顺序：** (1) 在 TLC/Apalache 中完成模型证明 $\to$ (2) 用 Frama-C/CBMC 或 Kani/Verus 验证代码 $\to$ (3) 加入综合例程或 Alive2 翻译验证 $\to$ (4) 撰写 *Assurance Case* 与 TCB 清单[5, 15, 41]。

---

## 导航

* **返回上级：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md) | [32 周执行计划](../../schedule.md)
* **开始阅读：** [01 — SyGuS 形式化建模：二阶逻辑与上下文无关文法（CFG）](./01-sygus-formulation-and-cfgs.md)
* **上一关：** [← 关卡 15：反应式综合（LTL、GR(1) 与 Strix）](../stage-15/README.md)
* **课程总览：** [完整教学大纲（整体视图） →](../../syllabus.md)
