# 形式化验证工程 — 完整教学大纲

[返回课程概览](./README.md) | [32周执行计划](./schedule.md)

本教学大纲将 **16 个理论与实验关卡**整合为 **6 个宏观阶段**，以[形式化验证课程规划](../../.docs/Cronograma%20de%20Verificação%20Formal.md)为理论基准，系统覆盖从数理逻辑零基础到自动系统综合与最终综合毕业项目（Capstone）的全过程。

---

## 第一阶段：逻辑基础、可判定性与依赖类型 *（第 1–4 周）*

*核心目标：建立五大形式化验证领域通用的数理逻辑语言体系，并深刻理解可判定性的理论边界。*

### 关卡 01：命题逻辑、电路建模与可判定性边界

* **学习模块：**
  * [`01` — 命题语法、语义与合取范式 CNF（Tseitin 变换）](./phase-1/stage-01/01-propositional-syntax-semantics-and-cnf.md)
  * [`02` — 电路与控制流的命题逻辑建模](./phase-1/stage-01/02-circuits-and-control-modeling.md)
  * [`03` — 命题归结演算（Resolution Calculus）](./phase-1/stage-01/03-propositional-resolution.md)
  * [`04` — 可判定性边界与形式化验证谱系](./phase-1/stage-01/04-decidability-and-verification-spectrum.md)
* **学习交付物：** 通过 Tseitin 变换将小型组合电路编码为 CNF，手工推导归结反驳证明，并编制一份按空间有限性、可判定性与适用验证范式分类的对比矩阵。

### 关卡 02：一阶逻辑、函数式编程与依赖类型

* **学习模块：**
  * [`01` — 一阶逻辑、等词与语义解释](./phase-1/stage-02/01-first-order-logic-and-interpretations.md)
  * [`02` — 合一算法与最一般合一子（MGU）](./phase-1/stage-02/02-unification-and-mgu.md)
  * [`03` — 纯函数式编程与 Curry–Howard 同构](./phase-1/stage-02/03-functional-programming-and-curry-howard.md)
  * [`04` — Lean 4 与 Rocq 实践基础](./phase-1/stage-02/04-lean4-and-rocq-foundations.md)
* **学习交付物：** 在 **Lean 4** 或 **Rocq** 中完成一个经机器验证的模块，包含基础逻辑定理以及自然数与列表纯函数的归纳性质证明（严禁使用 `sorry` / `Admitted`）。

---

## 第二阶段：定理证明（Theorem Proving）与演绎验证方法 *（第 5–12 周）*

*核心目标：掌握定理证明（Theorem Proving）与演绎验证的完整技术栈——从底层 SAT/SMT 引擎到自动定理证明器（ATP）、auto-active 程序验证器与交互式证明助手（ITP）。*

### 关卡 03：SAT 与 SMT 求解器

* **学习模块：**
  * [`01` — CDCL 算法与现代 SAT 求解器](./phase-2/stage-03/01-cdcl-and-modern-sat-solvers.md)
  * [`02` — DPLL(T) 架构与核心 SMT 理论](./phase-2/stage-03/02-dpll-t-and-smt-theories.md)
  * [`03` — SMT-LIB 标准与 Z3、cvc5、Bitwuzla 实战](./phase-2/stage-03/03-smt-lib-z3-cvc5-bitwuzla.md)
  * [`04` — 量词实例化与规模扩展脆弱性](./phase-2/stage-03/04-quantifier-instantiation-and-stability.md)
* **学习交付物：** 将组合优化问题编码为 CNF 交由 **CaDiCaL/MiniSat** 求解；使用 **SMT-LIB** 在 **Z3** 与 **cvc5** 中验证算术、32 位位向量与数组不变式，并通过 Python API 自动提取反例。

### 关卡 04：自动定理证明器（ATP）

* **学习模块：**
  * [`01` — 子句化与反驳饱和证明](./phase-2/stage-04/01-clausification-and-refutation.md)
  * [`02` — 有序归结与叠加演算（Superposition）](./phase-2/stage-04/02-ordered-resolution-and-superposition.md)
  * [`03` — Given Clause 算法、Vampire（AVATAR/ALASCA）与 E Prover](./phase-2/stage-04/03-given-clause-vampire-e-prover.md)
  * [`04` — TPTP 格式与公理一致性健全性检查](./phase-2/stage-04/04-tptp-and-axiom-sanity-checks.md)
* **学习交付物：** 使用 **TPTP** 格式在 **Vampire** 和 **E Prover** 中形式化并证明代数定理，并执行显式公理健全性检查（验证无法推导出 `$false`，并结合 **Mace4** 确认非平凡有限模型存在）。

### 关卡 05：演绎式程序验证（*Auto-Active*）

* **学习模块：**
  * [`01` — 霍尔逻辑、最弱前置条件与 VCGen](./phase-2/stage-05/01-hoare-logic-and-wp-vcgen.md)
  * [`02` — 归纳循环不变式、帧条件与终止性](./phase-2/stage-05/02-loop-invariants-and-framing.md)
  * [`03` — Dafny、Frama-C/WP（ACSL）、Why3、KeY、Verus 与 Creusot](./phase-2/stage-05/03-dafny-and-systems-verifiers.md)
  * [`04` — 证明工程与引理稳定性控制](./phase-2/stage-05/04-proof-stabilization-and-lemmas.md)
* **学习交付物：** 在 **Dafny** 中验证完整的数组算法（二分查找、分区），并在 **Frama-C/WP + ACSL** 中验证带指针与内存操作的 C 函数（或使用 **Verus/Creusot** 验证 Rust 代码）。

### 关卡 06：交互式定理证明器（ITP）

* **学习模块：**
  * [`01` — LCF 架构与最小可信证明核](./phase-2/stage-06/01-trusted-kernel-and-lcf-architecture.md)
  * [`02` — 归纳构造演算（Rocq/Lean 4）对比 HOL 与 Agda](./phase-2/stage-06/02-cic-vs-hol-type-theories.md)
  * [`03` — 策略语言、内嵌自动化与 ATP/SMT 桥梁](./phase-2/stage-06/03-tactics-and-automation-bridges.md)
  * [`04` — 实践里程碑：经验证排序算法与数据结构](./phase-2/stage-06/04-verified-sorting-and-data-structures.md)
* **学习交付物：** 在 **Rocq** 或 **Lean 4** 中完成经典排序算法或函数式数据结构的完整归纳正确性证明（同时证明有序性 `Sorted` 与排列保持 `Permutation`）。

---

## 第三阶段：模型检测（Model Checking） *（第 13–20 周）*

*核心目标：掌握基于状态模型的全自动验证技术、时序逻辑规约，以及针对并发协议、源码与实时系统的反例驱动调试方法。*

### 关卡 07：迁移系统与时序逻辑（LTL 与 CTL）

* **学习模块：**
  * [`01` — 迁移系统与并发建模](./phase-3/stage-07/01-transition-systems-and-concurrency.md)
  * [`02` — 安全性（Safety）、活性（Liveness）与公平性（Fairness）](./phase-3/stage-07/02-safety-liveness-and-fairness.md)
  * [`03` — 时序逻辑 LTL、CTL 与 CTL*](./phase-3/stage-07/03-ltl-and-ctl-temporal-logics.md)
  * [`04` — Büchi 自动机与基于自动机的 LTL 检测](./phase-3/stage-07/04-buchi-automata-and-ltl-checking.md)
* **学习交付物：** 手工将互斥协议建模为迁移系统，将自然语言需求翻译为 LTL/CTL 公式，并构造与 Büchi 自动机的乘积图以定位接受环。

### 关卡 08：显式状态模型检测（TLA+ 与 SPIN）

* **学习模块：**
  * [`01` — 显式状态搜索与偏序约简（POR）](./phase-3/stage-08/01-explicit-search-and-partial-order-reduction.md)
  * [`02` — TLA+ 时序行动逻辑与 TLC 验证器](./phase-3/stage-08/02-tla-plus-and-tlc.md)
  * [`03` — 工业案例剖析：AWS 分布式系统实战](./phase-3/stage-08/03-aws-distributed-systems-case-study.md)
  * [`04` — SPIN、Promela 与反例调试](./phase-3/stage-08/04-spin-promela-and-debugging.md)
* **学习交付物：** 使用 **TLA+ (TLC)** 规约分布式/并发协议，并在 **SPIN (Promela)** 中建模互斥或选主协议，通过注入缺陷并利用反例轨迹完成修复。

### 关卡 09：符号化模型检测（BDD 与 BMC）

* **学习模块：**
  * [`01` — 规范 ROBDD 与符号化 CTL 检测（NuSMV/nuXmv）](./phase-3/stage-09/01-robdds-and-symbolic-ctl.md)
  * [`02` — 有界模型检测（BMC）与 k-归纳法](./phase-3/stage-09/02-bounded-model-checking-and-k-induction.md)
  * [`03` — 源码级 BMC：CBMC、JBMC 与 Kani](./phase-3/stage-09/03-cbmc-jbmc-and-kani.md)
  * [`04` — Apalache（符号化 TLA+）与硬件边界 SymbiYosys](./phase-3/stage-09/04-apalache-and-symbiyosys.md)
* **学习交付物：** 在 **NuSMV/nuXmv** 中符号化验证 CTL/LTL 不变式，并使用 **CBMC** 和 **Kani** 直接检测 C 与 Rust 代码中的内存越界、整数溢出及 panic。

### 关卡 10：软件模型检测（CEGAR）、实时、混成与随机系统

* **学习模块：**
  * [`01` — CEGAR 循环、惰性抽象与 Craig 插值（CPAchecker）](./phase-3/stage-10/01-cegar-and-craig-interpolation.md)
  * [`02` — 时间自动机、差分约束矩阵（DBM）与 UPPAAL](./phase-3/stage-10/02-timed-automata-and-uppaal.md)
  * [`03` — 混成自动机与保守混成化近似](./phase-3/stage-10/03-hybrid-automata-and-conservatism.md)
  * [`04` — 概率系统与统计模型检测（SMC）](./phase-3/stage-10/04-probabilistic-and-statistical-mc.md)
* **学习交付物：** 使用 **CPAchecker** 验证 C 程序并分析基于插值的抽象精化过程，以及在 **UPPAAL** 中验证带连续时钟的实时协议。

---

## 第四阶段：抽象解释与可扩展静态分析 *（第 21–24 周）*

*核心目标：掌握保证无漏报（sound）语义近似的数学理论，并操作工业级静态分析器在工程假设内消除运行时错误。*

### 关卡 11：语义近似理论与抽象域

* **学习模块：**
  * [`01` — 完备格、不动点定理与收集语义](./phase-4/stage-11/01-complete-lattices-and-fixed-points.md)
  * [`02` — 伽罗瓦连接与 Soundness 基本定理](./phase-4/stage-11/02-galois-connections-and-soundness.md)
  * [`03` — 抽象域谱系：非关系型与关系型抽象域](./phase-4/stage-11/03-abstract-domains-spectrum.md)
  * [`04` — 拓宽（Widening）、窄化（Narrowing）、状态划分与下近似](./phase-4/stage-11/04-widening-narrowing-and-underapproximation.md)
* **学习交付物：** 用 Python 实现一个基于区间抽象域的教学静态分析器（含 *widening* 与 *narrowing*），验证循环分析的终止性与精度恢复。

### 关卡 12：工业级静态分析工具（Frama-C/Eva、Infer 与 IKOS）

* **学习模块：**
  * [`01` — 航空航天背景与 Frama-C/Eva 架构](./phase-4/stage-12/01-frama-c-eva-architecture.md)
  * [`02` — CLI 工作流、ACSL 桩函数、RTE 插件与 Eva 调优](./phase-4/stage-12/02-eva-cli-rte-and-tuning.md)
  * [`03` — 混合协同：Eva + WP 消除残留告警](./phase-4/stage-12/03-hybrid-eva-and-wp.md)
  * [`04` — 大规模工业分析器：Meta Infer、CodeContracts 与 NASA IKOS](./phase-4/stage-12/04-industrial-analyzers-infer-ikos.md)
* **学习交付物：** 使用 **Frama-C（Eva + RTE + WP）** 对关键 C 模块完成在显式假设下无漏报的静态验证，并实操体验 **Infer** 或 **IKOS**。

---

## 第五阶段：等价性验证 *（第 25–28 周）*

*核心目标：证明系统或程序两个不同表示之间的行为等价或语义精化关系——从组合数字电路到现代优化编译器。*

### 关卡 13：组合等价性、符号仿真与向软件验证的过渡

* **学习模块：**
  * [`01` — 组合等价性验证（CEC）与 Miter 构造](./phase-5/stage-13/01-combinational-equivalence-and-miters.md)
  * [`02` — 符号仿真与三值抽象 {0, 1, X}](./phase-5/stage-13/02-symbolic-simulation-ternary-abstraction.md)
  * [`03` — 时序等价性（SEC）概念与工具链边界](./phase-5/stage-13/03-sequential-equivalence-concepts.md)
  * [`04` — 通往软件验证的桥梁：从布尔等式到语义精化](./phase-5/stage-13/04-bridge-to-compiler-equivalence.md)
* **学习交付物：** 使用 Python + Z3/CaDiCaL 构建组合电路 Miter 等价性验证器，并实现一个支持 `{0, 1, X}` 的三值符号仿真原型。

### 关卡 14：翻译验证与经验证编译器（Alive2 与 CompCert）

* **学习模块：**
  * [`01` — 经验证编译：CompCert 与 CertiCoq 架构](./phase-5/stage-14/01-certified-compilers-compcert-certicoq.md)
  * [`02` — LLVM IR 形式语义：UB、undef、poison 与精化](./phase-5/stage-14/02-llvm-ir-ub-undef-poison.md)
  * [`03` — Alive2：有界翻译验证实战](./phase-5/stage-14/03-alive2-bounded-translation-validation.md)
  * [`04` — 前沿拓展：GPU 内核等价性与 LLM 辅助转译验证](./phase-5/stage-14/04-gpu-kernels-and-llm-transpilation.md)
* **学习交付物：** 使用 **`alive-tv`**、`opt -tv` 和 `clang -tv` 自动验证 LLVM IR 优化 Pass，并复现分析已记录的编译器错误编译（*miscompilation*）案例。

---

## 第六阶段：形式化综合与最终综合项目 *（第 29–32 周）*

*核心目标：反转传统开发流程，直接根据数学规约自动生成按构造保证正确的反应式控制器与代码，并完成多范式融合的毕业项目。*

### 关卡 15：反应式综合（LTL、GR(1) 与 Strix）

* **学习模块：**
  * [`01` — 双方无穷博弈与可实现性（Realizability）](./phase-6/stage-15/01-reactive-games-and-realizability.md)
  * [`02` — 通用 LTL 综合复杂度（2EXPTIME）与奇偶博弈](./phase-6/stage-15/02-ltl-synthesis-complexity-and-parity-games.md)
  * [`03` — GR(1) 片段、μ-演算与 Spectra 规约实战](./phase-6/stage-15/03-gr1-synthesis-and-spectra.md)
  * [`04` — 现代通用 LTL 综合：Strix（Owl）与 TSL](./phase-6/stage-15/04-strix-owl-and-tsl.md)
* **学习交付物：** 在 **Spectra** 中综合 *assume-guarantee* 反应式控制器（包含不可实现性诊断），并在 **Strix** 中完成通用 LTL 规约综合。

### 关卡 16：程序综合（SyGuS）与最终综合项目（Capstone）

* **学习模块：**
  * [`01` — SyGuS 形式化：二阶逻辑与上下文无关文法（CFG）](./phase-6/stage-16/01-sygus-formulation-and-cfgs.md)
  * [`02` — CEGIS 反例归纳综合循环与 Solution Fitting](./phase-6/stage-16/02-cegis-and-solution-fitting.md)
  * [`03` — cvc5（SyGuS-IF）、Rosette 与建模表达的影响（#10578）](./phase-6/stage-16/03-cvc5-sygus-and-rosette-sketching.md)
  * [`04` — 最终综合项目（Capstone）：多范式联合验证流水线](./phase-6/stage-16/04-capstone-multi-paradigm-verification.md)
* **学习交付物 / Capstone：** 通过 **cvc5（SyGuS-IF）** 和 **Rosette** 完成程序片段综合，随后在第 32 周完成**最终综合项目**：融合并发规约（TLA+）、C/Rust 源码验证（Frama-C + CBMC 或 Kani + Verus/Creusot）、等价性校验（Alive2）或辅助程序综合，并输出完整的保证案例报告（Assurance Case）。
