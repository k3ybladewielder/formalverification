# 关卡 14：翻译验证与经验证编译器（Alive2 与 CompCert）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md) | [32 周执行计划](../../schedule.md)

---

## 为什么这一关卡至关重要

假设你已经在 Dafny、Frama-C 或 Rocq 中形式化证明了一段关键算法绝不存在缓冲区溢出或逻辑错误（第 2–4 阶段）。此时，你的**可信计算基（*Trusted Computing Base* — TCB）**中仍潜伏着一处静默漏洞：**编译器本身**[15]。现代工业级编译器（如 GCC 与 LLVM）包含数百万行 C++ 代码以及数百个由人工编写的优化 Pass——它们不可避免地会积累错误编译（*miscompilations*）漏洞，把一份 100% 正确的源代码变成行为错误的机器码[15, 16]。

由于我们无法从零为“任意经过优化的 C 程序应当做什么”编写一份简洁的功能规约，因此我们通过比较编译前后的程序（$P_{\text{src}} \rightsquigarrow P_{\text{tgt}}$）在精化关系 $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ 下的行为来验证编译器[15]。本关卡系统掌握现代工程中的两条互补路径：**经验证编译（Certified Compilation）**（在 Rocq 中完成证明的 **CompCert** 与 **CertiCoq**）与**自动翻译验证（*Translation Validation*）**（面向 **LLVM IR** 的 **Alive2**），并在最后延伸至并行 GPU 内核（*kernels*）与大模型（LLM）转译代码的确定性验证[5, 15, 16, 52]。

---

## 前置基础与符号速查指南

本关卡建立在[关卡 13 模块 04](../stage-13/04-bridge-to-compiler-equivalence.md)引入的语义精化概念（$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$），以及 Z3（关卡 3）和 Rocq（关卡 2、6）的基础之上。所有关于 LLVM IR、SSA 与编译器架构的术语均从零展开。

| 符号 / 术语 | 名称 | 如何用通俗语言理解 |
| :--- | :--- | :--- |
| $P_{\text{src}} \rightsquigarrow P_{\text{tgt}}$ | 编译 / 优化步骤 | “编译器将源程序 $P_{\text{src}}$ 变换为目标程序 $P_{\text{tgt}}$” |
| $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | 语义精化 | “目标程序 $P_{\text{tgt}}$ 的每一种可能行为都被源程序 $P_{\text{src}}$ 所允许（且 $P_{\text{tgt}}$ 不引入新的 UB）” |
| `(val, np)` | Alive2 的值编码 | “由比特值 `val` 与布尔标志 `np`（`true` 表示非 `poison`）组成的二元组” |
| `nsw` / `nuw` / `exact` | LLVM 优化标志 | “承诺无有符号溢出、无无符号溢出或无余数的标注；一旦违背即生成 `poison`” |
| `undef` / `poison` | 非确定值 / 延迟错误 | “`undef` 每次读取都可能选出不同比特；`poison` 将错误沿运算传播，直到在可观测点触发 UB” |
| `freeze %x` | 值冻结指令 | “将 `undef` 或 `poison` 固定为某个任意但唯一的确定值” |
| $\mathcal{R}$ | 耦合 / 模拟关系 | “在每一步上将源 IR 状态与目标 IR 状态关联起来的不变式” |

---

## 关卡总览与学习流向

```mermaid
flowchart TD
    Src["源程序 P_src（C / Gallina / LLVM IR）"] --> Strat{"验证保障策略"}
    Strat -->|"对编译器作静态证明（一劳永逸）"| Cert["经验证编译器: CompCert / CertiCoq（Rocq）"]
    Cert -->|"Clight -> Cminor -> RTL -> Assembly"| Bin1["有形式化保障的目标代码（x86 / ARM / RISC-V / Wasm）"]
    Strat -->|"按 Pass 运行时事后验证（A Posteriori）"| Opt["工业级编译器: LLVM / Clang (-O2)"]
    Opt -->|"P_src ~> P_tgt"| TV["Alive2 (alive-tv / opt -tv / clang -tv)"]
    TV -->|"在 Z3 中检验有界精化 Ptgt <= Psrc"| Res{"是否对所有状态成立?"}
    Res -->|"UNSAT"| Valid["Transformation seems to be correct!"]
    Res -->|"SAT"| CEX["具体错误编译反例"]
```

---

## 模块索引

| # | 文档 | 核心重点 | 实践意义与交付物 |
| :--- | :--- | :--- | :--- |
| **01** | [经验证编译：CompCert 与 CertiCoq 架构](./01-certified-compilers-compcert-certicoq.md) | **CompCert** 各阶段（*Clight* $\to$ *Cminor* $\to$ *RTL* $\to$ *Assembly*）、模拟图（*forward/backward*）、**CertiCoq**，以及为何无法用 Rocq 重写 LLVM | CompCert、CertiCoq 与 LLVM + Alive2 的架构决策矩阵[15] |
| **02** | [LLVM IR 语义：UB、`undef`、`poison` 与精化](./02-llvm-ir-ub-undef-poison.md) | LLVM IR 的 SSA 形式、**立即 UB**、`undef`、`poison` 与 `freeze` 的逐行差异，以及完整精化规则表 | 严谨阅读 `.ll` 文件，精准识别新引入的 UB 与 `poison` 泄漏[15, 16, 52] |
| **03** | [Alive2：有界翻译验证实战](./03-alive2-bounded-translation-validation.md) | 有限内存编码、有界展开与 Z3 精化求解；4 个可直接用 `alive-tv` 运行的 `.ll` 文件，以及 `opt -tv` 与 `clang -tv` | 复现真实错误编译（`nsw`、`select`/`and`、投机除法）并审计 `-O2` Pass[15, 16, 52] |
| **04** | [前沿扩展：GPU 内核与 LLM 辅助转译](./04-gpu-kernels-and-llm-transpilation.md) | GPU 上的 SIMT 执行、屏障（`__syncthreads()`）、*shared memory* 与数据竞争；将翻译验证作为 LLM 进行 C $\to$ Rust 转译的确定性神谕 | LLM + Alive2 神经符号闭环架构与第 5 阶段总结合集[5, 15] |

---

## 双周学习计划（第 27–28 周）

* **第 27 周 — LLVM IR 语义与 Alive2 实战：**
  * **第 1–2 天：** 从零阅读模块 `02` 与 `03`；手工追踪 C/LLVM IR 示例中 `undef`、`poison` 与 `freeze` 的传播路径，并逐行核对 Z3 中的精化公式[15, 16, 52]。
  * **第 3–4 天：** 安装/运行 `alive-tv`，验证模块 `03` 中的 4 个 `.ll` 文件（合法优化、`nsw` 缺陷、`select`/`and` 缺陷及其 `freeze` 修复、投机除法），深入分析 Z3 返回的反例[15, 16]。
  * **第 5 天：** 对配合 `-Xclang -disable-O0-optnone` 编译的小型 C 函数运行 `opt -load-pass-plugin=... -passes="tv<instcombine>"` 与 `default<O2>`，检查生成的报告[15]。
* **第 28 周 — CompCert、CertiCoq 与前沿应用：**
  * **第 1–2 天：** 阅读模块 `01`；追踪完整的降级流程 *Clight* $\to$ *Cminor* $\to$ *RTL* $\to$ *LTL* $\to$ *Assembly*，手工绘制常量传播的模拟图，理解为何不能用 Rocq 重写整个 LLVM[15]。
  * **第 3–4 天：** 复现 Lopes & Regehr 文献中的 2 个历史错误编译案例[15, 16]，并研读模块 `04` 中关于 GPU 内核屏障/数据竞争以及 LLM 生成的 C $\to$ Rust 转译确定性验证的内容[5, 15]。
  * **第 5 天：** 整理对比矩阵（CompCert vs. CertiCoq vs. LLVM + Alive2）与错误编译分析报告。

---

## 如何衔接模块阅读

1. **如果你从未读过 LLVM IR 或 SSA：** 请先耐心读完模块 `02`，再去运行模块 `03` 中的 `alive-tv`；彻底分清 `poison` 与 `undef` 可以避免看 Z3 反例时 90% 的困惑。
2. **如何贯通理论与工业实践：** 模块 `01` 讲解*事前*最高级别的形式化保障（CompCert/CertiCoq），而模块 `02`–`04` 展示当下在 LLVM、GPU 与 LLM 上实际落地的务实验证方案[5, 15]。

---

## 本关卡常用命令速查

```bash
# 在单个 .ll 文件中验证 @src/@tgt 函数对
alive-tv arquivo.ll

# 从 C 生成可继续优化的 LLVM IR（去掉 optnone 锁）
clang -O0 -Xclang -disable-O0-optnone -emit-llvm -S exemplo.c -o exemplo.ll

# 使用 tv.so 插件验证真实的 LLVM Pass
opt -load-pass-plugin=/caminho/para/tv.so -passes="tv<instcombine>" exemplo.ll -o /dev/null
```

---

## 交付物清单

- [ ] 使用 `alive-tv` 运行并评注合法优化与错误编译案例，涵盖 `nsw`/`poison`、`select`/`and`（含 `freeze` 修复）与投机除法[15, 16]。
- [ ] 通过 `opt -tv` / `clang -tv` 对 C 函数上的真实 LLVM Pass（`instcombine` 与 `-O2`）完成翻译验证[15]。
- [ ] 撰写包含 2 个错误编译案例分析的报告，以及对比 **CompCert**、**CertiCoq** 与 **LLVM + Alive2** 的工程选型表[15, 16]。

---

## 导航

* **上一关：** [关卡 13：组合等价性、符号仿真与向软件验证的过渡 ←](../stage-13/README.md)
* **返回上级：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)
* **开始阅读：** [01 — 经验证编译：CompCert 与 CertiCoq 架构](./01-certified-compilers-compcert-certicoq.md)
* **下一阶段：** [关卡 15：反应式综合（LTL、GR(1) 与 Strix） →](../../phase-6/stage-15/README.md)
