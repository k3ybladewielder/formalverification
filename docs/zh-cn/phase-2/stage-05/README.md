# 关卡 05：演绎式程序验证（*Auto-Active*）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)

---

## 为什么本关卡至关重要

为真实 C、Rust 或 Dafny 程序中的每个函数手工编写数百行 SMT-LIB v2（关卡 03）或 TPTP 子句（关卡 04）是完全不切实际的。我们需要能够**直接读取源代码**并在后台为 Z3 或 Alt-Ergo 生成数学公式的工具 [5, 32]。

这正是**演绎式程序验证（*Auto-Active*）**的作用。工程师无需像在交互式定理证明器中那样逐条策略地手工构造证明，而是在源代码本身标注契约（`requires`、`ensures`、`assigns`、`invariant`、`decreases`），由验证器自动将每条命令式语句——赋值、`if/else` 分支、`while` 循环与函数调用——翻译为可自动检验的逻辑义务 [5, 26, 32]。掌握本关卡将使你能够针对所有可能输入，在真实系统级代码中证明**无内存漏洞、无算术溢出以及功能正确性** [33, 35]。

## 概览

**关卡 05**（第二阶段第 9–10 周）将**定理证明（Theorem Proving）**直接引入命令式源代码，将程序契约编译为交由 SMT/ATP 引擎求解的验证条件 [5, 32, 33, 35]：
1. **霍尔逻辑与 $wp$ / VCGen 计算：** 霍尔三元组 $\{P\}\, S \,\{Q\}$ 与最弱前置条件（*Weakest Precondition*）变换器如何将包含 `if` 与 `while` 的代码转化为送入 SMT 的验证条件（VC），以及为什么指针别名（*aliasing*）要求显式内存模型 [5, 32]。
2. **归纳不变式、帧条件（Framing）与终止性：** 从零构造循环不变式的系统方法、使用 `modifies`/`assigns`/`\separated` 子句避免内存“失忆”，以及借助 `decreases` 证明终止性 [32, 33, 35]。
3. ***Auto-Active* 生态实战：** 在 **Dafny** 中完整验证二分查找（常见错误对比修复版）、在 **C（Frama-C/WP + ACSL，` -wp-rte`）** 中验证指针与数组，并与 **Why3**、**KeY（Java）**及 **Verus/Creusot（Rust）**进行架构对比 [5, 11, 33, 35]。
4. **证明工程与稳定性控制：** 如何借助 `assert` 二分排查、辅助引理、`assert ... by { ... }` 局部作用域、`{:opaque}`/`reveal` 以及确定性资源预算（`rlimit`）诊断 SMT 超时问题 [26]。

---

## 前置基础与符号速查指南

本关卡假设你已掌握关卡 02 与 03 中的一阶逻辑（`forall`、`exists`）、蕴含推理以及 SMT 基础用法（`sat` 对比 `unsat`）。

| 符号 / 关键字 | 含义 | 通俗读法 | 速览示例 |
| :--- | :--- | :--- | :--- |
| $\{P\}\, S \,\{Q\}$ | 霍尔三元组（部分正确性） | “若执行前 $P$ 成立且 $S$ 终止，则执行后 $Q$ 成立” | $\{x = 1\}\; x := x + 1 \;\{x = 2\}$ |
| $[P]\, S \,[Q]$ | 完全正确性 | “若 $P$ 成立，则 $S$ **必然终止**且 $Q$ 成立” | 需要良基变体 `decreases` |
| $Q[x \mapsto E]$ | 句法代换 | “将公式 $Q$ 中所有的变量 $x$ 替换为 $E$” | $(x > 5)[x \mapsto y + 1] \equiv (y + 1 > 5)$ |
| $wp(S, Q)$ | *Weakest Precondition* | “在 $S$ 执行前为保证 $S$ 执行后满足 $Q$ 所需的最小条件” | $wp(x := x + 1,\; x > 5) = (x + 1 > 5)$ |
| `requires` / `ensures` | 前置条件 / 后置条件 | “调用方保证什么” / “函数承诺什么” | `requires n >= 0; ensures r >= 0;` |
| `assigns` / `modifies` | 帧条件（*framing*）子句 | “仅允许修改这些内存位置” | `assigns dst[0..n-1];` 或 `assigns \nothing;` |
| `\valid(p)` / `\separated(p,q)` | ACSL 谓词（C） | “`p` 指向合法已分配内存” / “`p` 与 `q` 互不重叠” | 消除 *aliasing* 与段错误风险 |
| `old(e)` / `\old(e)` | 入口处的旧值 | “表达式 `e` 在进入函数**之前**的值” | `ensures *a == \old(*b)` |
| `ghost` / `{:opaque}` | 纯证明代码 / 不透明定义 | “仅存在于验证期（编译时擦除）” / “对 SMT 隐藏内部细节” | `ghost function Sum(...)`; `reveal P();` |

---

## 关卡 05 架构图

```mermaid
flowchart LR
    CODE["带标注代码（Dafny / C+ACSL / Rust+Verus）"] -->|"requires, ensures, invariant, assigns"| VCGEN["VCGen 引擎：wp / 霍尔逻辑计算（模块 01）"]
    VCGEN -->|"被动形式 / 验证条件 VCs（FOL）"| BACK["编排后端（Boogie / Why3 / VIR）"]
    BACK --> SMT["SMT / ATP 求解器（Z3、cvc5、Alt-Ergo）"]
    SMT -->|"所有 VC 均为 UNSAT"| OK["程序验证通过！"]
    SMT -->|"VC 失败或超时"| DIAG{"诊断分析（模块 02 与 04）"}
    DIAG -->|"不变式过弱 / 缺少帧条件"| INV["加强不变式 / assigns / \separated"]
    DIAG -->|"SMT 上下文爆炸"| LEM["提取引理 + assert by + {:opaque}"]
    INV & LEM --> CODE
```

---

## 主题索引

| # | 文档 | 核心技术焦点 | 对验证的直接影响 |
| :--- | :--- | :--- | :--- |
| **01** | [霍尔逻辑、最弱前置条件与 VCGen](./01-hoare-logic-and-wp-vcgen.md) | 霍尔三元组（部分 vs. 完全）、指针别名、面向 `if` 与 `while` 的逐行 $wp$ 推导、被动形式（DSA）与 Boogie `--bprint` | 准确理解命令式代码如何转化为送往 Z3/cvc5 的逻辑公式 |
| **02** | [归纳循环不变式、帧条件与终止性](./02-loop-invariants-and-framing.md) | 不变式的 3 项证明义务、从零构造方法（弱化后置条件 / 前缀切分）、帧条件（`modifies`/`assigns`/`\separated`）、`ghost` 与 `decreases` | 避免不变式过弱，并保留对未修改内存区域的性质保证 |
| **03** | [Dafny、Frama-C/WP（ACSL）、Why3、KeY、Verus 与 Creusot](./03-dafny-and-systems-verifiers.md) | Dafny 二分查找（错误对比修正）、C 与 Frama-C/WP + ACSL（`-wp-rte`）的 `swap` 与查找、对比 Rust（Verus/Creusot）、Why3 与 KeY | 在实践中比较不同语言的内存模型如何增减规约标注工作量 |
| **04** | [证明工程与引理稳定性控制](./04-proof-stabilization-and-lemmas.md) | SMT 上下文污染、`assert` 二分排查、提取 `lemma`、`assert ... by { ... }` 作用域、`{:opaque}`/`reveal`、`rlimit` 与 `-wp-split` | 在不放宽规约的前提下解决大型证明中的超时与脆弱性问题 |

---

## 周学习计划（第 9–10 周）

* **第 9 周 — 霍尔逻辑、$wp$ 与 Dafny（模块 01、02、03）：**
  * *理论（4–5 小时）：* 手工推导条件分支与 `while` 循环的 $wp$，练习循环不变式构造方法（常量替换为变量），学习 `decreases` 终止变体 [32, 33]。
  * *实践（5–6 小时）：* 安装 **Dafny** 并研读 *Program Proofs* [33]：完整验证二分查找（`BinarySearch`）、数组分区（Quicksort 风格 / 荷兰国旗问题 *Dutch National Flag*）以及带 `fresh` 与 `decreases` 的 `PrefixSums`。
  * *调试（2–3 小时）：* 检视中间 Boogie 代码（`dafny verify --bprint`），诊断刻意制造的过弱不变式错误。
* **第 10 周 — 真实系统验证（Frama-C/WP、Rust）与稳定性优化（模块 03、04）：**
  * *理论（4–5 小时）：* 学习 ACSL 中的 C 内存模型（`\valid`、`\separated`、`assigns`、`-wp-rte`），对比 Rust 的借用机制（Verus/Creusot），并掌握基于引理与 `{:opaque}` 的稳定性控制技术 [5, 26, 35]。
  * *实践（5–6 小时）：* 安装 **Frama-C** + Why3 + Alt-Ergo/Z3；在 C 中使用 `-wp -wp-rte` 验证 `swap`、数组反转与线性/二分查找；可选将 `swap` 移植到 Why3 或 Verus/Creusot [5, 35]。
  * *调试（2–3 小时）：* 人为诱发一次超时或上下文污染失败，随后利用辅助引理、`{:opaque}` 与 `--resource-limit` 完成证明稳定化 [26]。

---

## 学习交付物检查清单

- [ ] **纸上 $wp$ 推导：** 针对 `if/else` 与 `while` 循环完成逐行 $wp$ 计算（清晰展示初始化、保持性与退出有用性）。
- [ ] **通过验证的 Dafny 测试套件（0 错误）：** 包含完整不变式与 `decreases` 的 `BinarySearch`、数组分区以及 `PrefixSums` [33]。
- [ ] **在 Frama-C/WP + ACSL 中验证的 C 模块：** `swap`（含 `\separated`）与数组查找/反转在 `-wp -wp-rte` 下全部通过，无溢出或非法指针告警 [11, 35]。
- [ ] **稳定性优化报告：** 记录优化前后的对比数据（`--resource-limit` 步数 / 耗时），展示如何通过辅助引理或 `{:opaque}`/`reveal` 消除 SMT 瓶颈 [26]。

---

## 导航

* **返回上层：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)
* **上一关卡：** [← 关卡 04：自动定理证明器（ATP）](../stage-04/README.md)
* **开始阅读：** [01 — 霍尔逻辑、最弱前置条件与 VCGen](./01-hoare-logic-and-wp-vcgen.md)
* **下一关卡：** [关卡 06：交互式定理证明器（ITP） →](../stage-06/README.md)

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[11]** A gentle introduction to C code verification using the Frama-C platform ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
