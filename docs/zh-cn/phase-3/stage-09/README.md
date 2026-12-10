# 关卡 09：符号化模型检测（BDD 与 BMC）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)

---

## 为什么本关卡至关重要

关卡 08 中的显式状态验证器（TLC 与 SPIN）通过将每个已访问的状态单独存入内存哈希表来工作。这对于数十万状态的抽象协议非常有效，但在面对真实硬件或生产代码时却会撞上一堵物理高墙：一个仅包含 64 个触发器（1 位寄存器）的数字电路就拥有 $2^{64} \approx 1.8 \times 10^{19}$ 个可能状态！逐一枚举状态绝无可能。

20 世纪 90 年代，Edmund Clarke、Ken McMillan 等学者掀起了一场彻底改变半导体与软件工业的革命：**符号化模型检测（Symbolic Model Checking）** [1, 38]。其核心思想是不再逐个列举状态，而是将**由数百万个状态构成的整个集合同时作为高度压缩的逻辑公式来操纵**——起初借助**约简有序二元决策图（ROBDD）**，随后进一步结合 SAT/SMT 求解器发展出**有界模型检测（BMC）**与 **$k$-归纳法** [1, 5, 38]。

**关卡 09（第 17–18 周）**将这一理论直接带入真实代码与硬件工程：你将手工构建 ROBDD 并使用 **NuSMV/nuXmv**，针对 C/C++（**CBMC**）、Java（**JBMC**）与 Rust（**Kani**）编写 BMC 展开验证，借助 Z3 扩展 TLA+ 规约规模（**Apalache**），并形式化证明 Verilog RTL 电路（**SymbiYosys**）[1, 5, 38]。

---

## 先修知识与符号速查表

本关卡建立在命题/SMT 逻辑（第一阶段）与 LTL/CTL 时序逻辑（关卡 07）的基础之上。请使用下表查阅新记号：

| 符号 / 术语 | 名称 | 中文读法 | 工程含义 |
| :--- | :--- | :--- | :--- |
| $\chi_A(\vec{x})$ | 特征函数 | “仅对集合 $A$ 中的状态取值为 1 的布尔公式” | 用单一逻辑表达式表示庞大的状态集合 [38] |
| $\Delta(\vec{x}, \vec{x}')$ | 符号化迁移关系 | “关联当前状态 $\vec{x}$ 与下一状态 $\vec{x}'$ 的方程” | 将系统的全部迁移编码为一条布尔公式 [38] |
| ROBDD | 约简有序二元决策图 | “固定变量序的压缩布尔图” | 压缩表示布尔函数的规范有向无环图（DAG）[38] |
| $\text{Pre}_\exists(Z)$ | 存在前像（Existential Pre-image） | “1 步内能到达 $Z$ 的状态集” | `EX` 与 CTL 不动点计算的符号化基础 [38] |
| $\Phi_k$ | 步数为 $k$ 的 BMC 公式 | “至多 $k$ 步内违反 $P$ 的执行” | 提交给 SAT/SMT 搜索长度 $\le k$ 缺陷的公式 [38] |
| $\mathcal{CT}$ | 完备性阈值（*Completeness Threshold*） | “完备深度阈值” | 超过该深度后不再存在新缺陷的最大深度 [38] |
| CTI | 归纳反例（*Counterexample to Induction*） | “对归纳步的反例” | 导致 $k=1$ 归纳步失败的不可达状态 [5] |
| SSA | 静态单赋值（*Static Single Assignment*） | “每个变量仅被赋值一次” | 将 `x` 重命名为 `x_1, x_2...` 从而把 C/Rust 转为逻辑公式 [5] |
| `--unwinding-assertions` | 循环展开断言 | “若循环需要超过 $N$ 轮则报错” | 防止在 CBMC 中截断循环导致静默假阳性 [5] |

---

## 本关卡概念流程

```mermaid
flowchart LR
    BDD["01 — 规范 ROBDD 与符号化 CTL (NuSMV / nuXmv / IC3)"] -->|"当 BDD 在算术电路上爆炸时"| BMC["02 — 有界模型检测 (Φ_k) 与 k-归纳法"]
    BMC -->|"直接应用于编译期源码"| CODE["03 — CBMC (C/C++), JBMC (Java) 与 Kani (Rust MIR)"]
    BMC -->|"符号化 TLA+ 与硬件 RTL"| EXT["04 — Apalache (基于 Z3 的 TLA+) 与 SymbiYosys (Verilog SVA)"]
```

---

## 专题索引

| # | 文档 | 理论与算法重点 | 对模型检测的影响 |
| :--- | :--- | :--- | :--- |
| **01** | [规范 ROBDD 与符号化 CTL 检测（NuSMV/nuXmv）](./01-robdds-and-symbolic-ctl.md) | Shannon 展开 $\to$ 逐步约简为 ROBDD（2 条规则）、恶劣变量序的灾难性影响、$\text{Pre}_\exists$、CTL 不动点、`arbiter.smv` 与 **IC3/PDR** | 将 $10^{20}+$ 个状态压缩至规范 DAG 中，并实现 $O(1)$ 等价性判定 [1, 38] |
| **02** | [有界模型检测（BMC）与 k-归纳法](./02-bounded-model-checking-and-k-induction.md) | $k=0, 1, 2$ 的显式展开 $\Phi_k$、$\mathcal{CT}$、未加强不变式下 $k$-归纳法的失败（CTI）与简单路径约束 | 借助 SAT/SMT 高速猎杀深层缺陷，并将 BMC 升华为无界证明 [1, 5, 38] |
| **03** | [源码级 BMC：CBMC、JBMC 与 Kani](./03-cbmc-jbmc-and-kani.md) | CFG/GOTO、逐步 SSA 转换、*bit-blasting*、C 中危险的 `--unwind` vs. `--unwinding-assertions`，以及 Rust `kani::any()` 验证 *harness* | 直接在真实源码中捕获数组越界、整数溢出与 `unsafe` 错误 [5] |
| **04** | [Apalache（符号化 TLA+）与硬件边界 SymbiYosys](./04-apalache-and-symbiyosys.md) | **Apalache** 中的 `@type:` 标注（Snowcat）与 Z3 对比 TLC；**SymbiYosys** 结合 SVA、`prove` 与 `cover` 验证 Verilog/SystemVerilog RTL | 使 TLA+ 能够扩展到大整数值域，并完成同步数字电路的机器证明 [5] |

---

## 每周学习计划（第 17–18 周）

* **第 17 周 — BDD 与 NuSMV / nuXmv 符号化验证：**
  * 结合 Baier & Katoen 第 6 章精读模块 **01** [1, 38]。
  * 在纸上画出 $f = (x_1 \land x_2) \lor x_3$ 的 Shannon 决策树并逐步约简为 ROBDD；随后在 $(x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2)$ 上对比交错变量序与分组变量序的节点数目。
  * 安装 **NuSMV** 或 **nuXmv**，针对 $N=3, 6, 10$ 个客户端运行 `arbiter.smv`，并测量 `-dynamic` 选项对所分配 BDD 节点数量的影响。
* **第 18 周 — BMC、$k$-归纳法、CBMC、Kani 与 Apalache/SymbiYosys：**
  * 精读模块 **02**、**03** 与 **04** [5, 38]。
  * 安装 **CBMC** 与 **Kani**（`cargo kani`），先在*不带* `--unwinding-assertions` 的情况下用不足的 `--unwind` 测试 `packet_parser.c`（亲眼目睹假阳性！），再启用 `--unwinding-assertions` 重测；同时在 Rust 中编写验证 `unsafe` 的 *proof harness*。
  * *（选做）* 在 **Apalache** 中测试带 `@type:` 的 TLA+ 规约，和/或在 **SymbiYosys** 中运行 `counter_fifo.sv`。

---

## 符号化工具快速选型表

| 工具 | 输入目标 | 核心引擎 | 核心优势 |
| :--- | :--- | :--- | :--- |
| **NuSMV / nuXmv** | `.smv` 模型 | ROBDD + SAT/IC3 [1, 38] | 针对控制系统提供完备的 CTL/LTL 证明 |
| **CBMC / JBMC** | C/C++ 与 Java 字节码 | SSA + SAT/SMT（*bit-blasting*）[5] | 捕获整数溢出、空指针解引用与数组越界 |
| **Kani** | Rust 代码（经由 MIR） | CBMC 引擎 [5] | 验证 `unsafe` 代码块与无 `panic!` 保证 |
| **Apalache / sby** | TLA+ / Verilog RTL | SMT（Z3）+ $k$-归纳法 [5] | 扩展大整数值域并证明硬件电路 |

---

## 交付物自检清单

完成本关卡后，请确认你已完成以下全部条目 [1, 5, 38]：

- [ ] 应用两条约简规则手工构建了一个 ROBDD，并证明了变量排序造成的指数级规模差异。
- [ ] 在 NuSMV/nuXmv 中建模并验证了一个可扩展仲裁器/控制器的 CTL/LTL 公式，并实测了 `-dynamic` 的效果。
- [ ] 显式写出 $\Phi_0, \Phi_1, \Phi_2$ 及一个归纳反例（CTI），阐明为何 $k$-归纳法需要不变式加强或简单路径约束。
- [ ] 使用 **CBMC** 验证 C 代码（展示了遗漏 `--unwinding-assertions` 的危害），并使用 **Kani** 结合 `kani::any()` 验证 Rust 代码。

---

## 导航

* **顶部：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)
* **上一关卡：** [← 关卡 08：显式状态模型检测（TLA+ 与 SPIN）](../stage-08/README.md)
* **开始阅读：** [01 — 规范 ROBDD 与符号化 CTL 检测（NuSMV/nuXmv）](./01-robdds-and-symbolic-ctl.md)
* **下一关卡：** [关卡 10：软件模型检测（CEGAR）、实时、混成与随机系统 →](../stage-10/README.md)
