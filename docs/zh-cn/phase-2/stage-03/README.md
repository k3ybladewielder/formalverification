# 关卡 03：SAT 与 SMT 求解器

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)

---

## 为什么本关卡至关重要

几乎所有现代自动验证工具——从 C 与 Rust 契约验证器（Frama-C、Kani、Verus）到 *auto-active* 验证器（Dafny）、符号模型检测器（CBMC、Apalache）以及交互式定理证明助手的策略（Lean 4 `bv_decide`、Isabelle `Sledgehammer`）——最终都会将同一个核心问题委托给决策引擎 [1, 5]：*“是否存在一组程序变量赋值，既满足前置假设，又违反待证性质？”*

如果你把这些工具当作黑箱使用，任何 `unknown` 或超时（*timeout*）都会显得随机而难以调试。掀开 **SAT**（布尔逻辑）与 **SMT**（*Satisfiability Modulo Theories*，可满足性模理论）求解器的引擎盖后，你将理解它们如何剪枝指数级搜索空间、为什么无量词的位向量（*bit-vectors*）与数组（*arrays*）如此高效，以及为什么仅仅一个构造不当的 `forall` 量词就足以让毫秒级求解退化为超时 [1, 5, 6, 25]。

## 概览

**关卡 03**（第二阶段第 5–6 周）构建现代**定理证明（Theorem Proving）**与演绎验证体系最底层的决策引擎基础 [1, 5]：
1. **布尔核心（CDCL）：** *Conflict-Driven Clause Learning*（冲突驱动子句学习）算法、监听文字（*Two-Watched Literals*）、**1-UIP** 割以及 **DRAT/LRAT** 证明证书如何求解包含数百万子句的命题公式 [5, 25]。
2. **DPLL($T$) 架构与理论：** 如何借助 **Nelson–Oppen** 理论组合协调器，在不破坏代数结构的前提下将 SAT 核心与可判定数学理论（`EUF`、`LIA`/`LRA`、`BV`、`Arrays`、`Strings`、`FP`）耦合起来 [1, 5]。
3. **SMT-LIB v2、Z3、cvc5 与 Bitwuzla 实战：** 不变式建模、二进制补码溢出（*overflow*）检测、反例提取（`get-model`）以及矛盾规约诊断（`unsat_core`）[5]。
4. **量词与不稳定性：** 可判定的 *ground* 片段与基于 *E-matching*、触发模式（*triggers*）及 **MBQI** 的量化公式之间的边界，并解释“蝴蝶效应”（求解器不稳定性 *solver instability*）[6, 26]。

---

## 前置基础与符号速查指南

在开始本关卡之前，请确保已掌握**第一阶段**的内容（CNF、Tseitin 变换、命题归结以及一阶逻辑中的量词）。阅读本关卡时，可将下表作为速查字典：

| 符号 / 记法 | 名称 | 通俗读法 | 速览示例 |
| :--- | :--- | :--- | :--- |
| $\top$ / $\bot$ | 真 / 假（或空子句） | “真（Top）” / “假（Bottom 或矛盾）” | $p \lor \neg p \equiv \top$；推导出 $\bot$ 即证明 `UNSAT` |
| $\overline{l}$ 或 $\neg l$ | 否定文字（互补文字） | “$l$ 的否定” | 若 $l = x_1$，则 $\overline{l} = \neg x_1$ |
| $l^d@k$ | 在决策层 $k$ 决定的文字 | “决策层 $k$ 上的决策 $l$” | $x_1^d@1$ 表示在决策层 1 进行的启发式选择 |
| $\kappa$ | 冲突节点 / 冲突子句 | “冲突 $\kappa$” | 所有文字均已变为假的子句 |
| $\models$ / $\equiv_{\text{sat}}$ | 逻辑蕴含 / 等可满足 | “满足 / 蕴含” / “与……具有相同的可满足性” | $P \models Q$；Tseitin CNF $\equiv_{\text{sat}} \varphi$ |
| $\mathbb{Z}$ / $\mathbb{R}$ | 数学整数 / 实数 | “无位宽限制的整数 / 实数集合” | SMT-LIB 中的 `Int` 建模 $\mathbb{Z}$（无 *overflow*） |
| $\mathbb{Z} / 2^w \mathbb{Z}$ | $w$ 位模算术 | “模 $2^w$ 整数（固定机器字宽）” | 带 $2^{32}$ 回绕（*wraparound*）的 `(_ BitVec 32)` |
| $\sim$ | `EUF` 中的等价关系 | “与……处于同一等价类” | $a \sim b \implies f(a) \sim f(b)$ |
| $\text{select}(a, i)$ / $\text{store}(a, i, v)$ | 数组读取与写入 | “数组 $a$ 在索引 $i$ 处的值” / “将 $i \mapsto v$ 更新后的新数组 $a$” | $\text{select}(\text{store}(a, 2, 9), 2) = 9$ |

---

## 关卡 03 架构图

```mermaid
flowchart LR
    DIMACS["DIMACS CNF（模块 01）"] --> CDCL["SAT 核心：CDCL（2WL、1-UIP、Backjumping）"]
    SMTLIB["SMT-LIB v2 / Python Z3 & cvc5（模块 03）"] --> DPLLT["DPLL(T) / CDCL(T) 架构（模块 02）"]
    CDCL -->|"SAT / UNSAT + DRAT/LRAT"| OUT1["布尔模型或可审计证明"]
    DPLLT -->|"布尔抽象 e(phi)"| CDCL
    DPLLT -->|"纯化与 Nelson-Oppen 理论组合"| TS["理论求解器（EUF、LIA/LRA、BV、Arrays）"]
    TS -->|"理论传播与 Theory Lemmas"| DPLLT
    DPLLT -->|"含 forall / exists 的公式（模块 04）"| QI["量词实例化（E-matching / Triggers / MBQI）"]
    QI -.->|"新增 Ground 实例（存在 Matching Loop 风险）"| DPLLT
    DPLLT --> OUT2["sat（+ get-model）/ unsat（+ unsat-core）/ unknown"]
```

---

## 主题索引

| # | 文档 | 核心技术焦点 | 对验证的直接影响 |
| :--- | :--- | :--- | :--- |
| **01** | [CDCL 算法与现代 SAT 求解器](./01-cdcl-and-modern-sat-solvers.md) | DPLL 对比 CDCL、*Two-Watched Literals*、蕴含图、1-UIP、非按时序回跳（*backjumping*）、VSIDS/LRB、重启策略、DRAT/LRAT 证明证书、MiniSat、Kissat、CaDiCaL | 理解为何具有数百万子句的 $NP$ 完全问题在实践中能够高效求解，以及如何独立审计 `UNSAT` 证明证书 |
| **02** | [DPLL(T) 架构与核心 SMT 理论](./02-dpll-t-and-smt-theories.md) | 同余闭包（`EUF`）、对偶单纯形法（`LRA`/`LIA`）、二进制补码位向量（`BV`）、McCarthy 公理（`Arrays`）、`Strings`/`FP`、Nelson–Oppen 组合机制 | 在不因过早位爆破（*bit-blasting*）而引爆公式规模的前提下，保留整数、指针与内存的代数结构 |
| **03** | [SMT-LIB 标准与 Z3、cvc5、Bitwuzla 实战](./03-smt-lib-z3-cvc5-bitwuzla.md) | 逻辑片段（`QF_LIA`、`QF_BV`、`QF_ALIA`、`QF_ABV`）、32/64 位模运算语义、Z3 与 cvc5 Python API、`model()`、`unsat_core()`、`push`/`pop` | 对代码不变式进行建模、捕获真实的整数溢出缺陷，并提取反例或最小矛盾核 |
| **04** | [量词实例化与规模扩展脆弱性](./04-quantifier-instantiation-and-stability.md) | *Ground* 公式对比量化公式（$\forall$/$\exists$）、*E-matching*、触发模式（*triggers*）、*matching loops*、MBQI、`unknown` 与蝴蝶效应 | 在盲目修改规约之前，准确定位 *auto-active* 验证器中的超时与求解器不稳定性根因 |

---

## 周学习计划（第 5–6 周）

* **第 5 周 — SAT 核心与组合编码（模块 01）：**
  * *理论（4–5 小时）：* 学习 DPLL $\rightarrow$ CDCL 的演进、*Two-Watched Literals*、手工追踪蕴含图并推导 **1-UIP** 学习子句以及 DRAT/LRAT 证明证书 [5, 25]。
  * *实践（5–6 小时）：* 用 Python 实现 DIMACS CNF 生成器来求解图 $k$-着色或 *N-Queens* 问题，对比直接编码与 Tseitin 编码 [4] 在 **CaDiCaL** / **MiniSat** [5] 上的表现，并使用 `drat-trim` 验证一次 `UNSAT` 反驳证明。
  * *调试（2–3 小时）：* 度量对称性破缺（*symmetry breaking*）对冲突次数与每秒传播次数的影响。
* **第 6 周 — SMT 理论、工具链与量词（模块 02、03、04）：**
  * *理论（4–5 小时）：* 手工追踪同余闭包（`EUF`）、对偶单纯形法（`LRA`）、数组公理与 **Nelson–Oppen** 组合机制；学习 *E-matching* 对比 MBQI [1, 5, 6]。
  * *实践（5–6 小时）：* 编写 `QF_LIA`、`QF_BV`（32 位溢出二分查找）与 `QF_ALIA` 的 `.smt2` 脚本并在 **Z3**、**cvc5** 与 **Bitwuzla** 中运行；在 Python（`z3-solver`）中使用 `model()` 与 `unsat_core()` 构建验证模型 [5]。
  * *调试（2–3 小时）：* 在数组上引入 $\forall$ 量词，触发受控的 *matching loop*，并记录统计信息（`quant-instantiations`）的变化 [6]。

---

## 学习交付物检查清单

- [ ] **纸上 CDCL 追踪：** 完整绘制蕴含图，推导 1-UIP 学习子句并完成非按时序回跳（*backjumping*）。
- [ ] **DIMACS CNF 生成器 + CaDiCaL/MiniSat：** 用 Python 编码组合优化问题（对比 Tseitin 编码与直接编码），并对 `UNSAT` 实例完成 DRAT 证书校验。
- [ ] **SMT-LIB v2（`.smt2`）测试套件：** 在 Z3、cvc5 与 Bitwuzla 上测试覆盖 `QF_LIA`、`QF_BV`（`(lo + hi) / 2` 缺陷与修复）及 `QF_ALIA`（数组元素交换）的脚本。
- [ ] **Python（`z3-solver`）诊断：** 提取具体反例（`model()`）、隔离矛盾前置条件（`unsat_core()`），并记录 *matching loop* / 蝴蝶效应复现实验。

---

## 导航

* **返回上层：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)
* **上一关卡：** [← 关卡 02：一阶逻辑、函数式编程与依赖类型](../../phase-1/stage-02/README.md)
* **开始阅读：** [01 — CDCL 算法与现代 SAT 求解器](./01-cdcl-and-modern-sat-solvers.md)
* **下一关卡：** [关卡 04：自动定理证明器（ATP） →](../stage-04/README.md)

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[4]** Formal verification - University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Texto](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
