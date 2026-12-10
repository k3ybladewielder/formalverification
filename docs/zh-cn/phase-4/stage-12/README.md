# 关卡 12：工业级静态分析工具（Frama-C/Eva、Infer 与 IKOS）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md) | [32 周执行计划](../../schedule.md)

---

## 为什么这一关卡至关重要

在关卡 11 中，我们基于理想数学变量构建了完备格、伽罗瓦连接、数值抽象域以及 *widening*/*narrowing* 的数学理论 [3, 43]。但**真实的 C 与 C++ 代码**并不运行在无限数学整数 $\mathbb{Z}$ 之上：它直接操纵内存中的字节、指针、固定位宽算术（带未定义溢出的 32/64 位整数）、类型强转（*casts*）、`union`、没有源码的外部库，以及分散在几十个头文件中的数百万行代码 [11, 48]。

在**空客（Airbus A380）**飞控系统与航天软件等安全关键领域，哪怕发生一次运行时错误（*Runtime Error* — RTE）都可能是灾难性的 [4, 48]。商业分析器 **Astrée** 已经证明抽象解释能够扩展至航空领域数十万行规模的代码；由于本课程基础文献未包含该专有工具的操作手册，本关卡采用具备相同数学基础的开源等价平台 **Frama-C/Eva** [4, 11]，将其与演绎证明器 **WP** 集成 [50]，并与面向企业级及航空航天大规模代码的分析引擎（**Meta Infer**、**CodeContracts/Clousot** 与 **NASA IKOS**）进行对比 [41, 51]。

---

## 前置基础与符号速查指南

本关卡假定你已掌握关卡 11 的核心概念（过近似、*join* $\sqcup^\sharp$、*meet* $\sqcap^\sharp$、*widening* $\nabla$、*narrowing* $\triangle$、八角形域）以及 C 语言编译基础（`gcc`、`#include`、指针与 `struct`）。所有 ABI、ACSL 与工业分析术语均在下方模块中从零讲解：

| 术语 / 符号 | 技术含义 | 在实践中的判读方式 |
| :--- | :--- | :--- |
| **C ABI / `-machdep`** | 应用程序二进制接口 / 目标架构 | 定义 `int`、`long` 与指针的字节长度（如 `x86_64` vs. `arm_eabi`）以及字节序（*endianness*） |
| **RTE（*Runtime Error*）** | 运行时错误 / 未定义行为（*Undefined Behavior*） | 除零、有符号整数溢出（*signed overflow*）、非法指针、数组越界、非法移位 [11, 48] |
| **`cvalue` / `ival`** | Eva 的基础抽象域（内存基址 + 偏移量） | 将每个指针表示为 `(base, offset)`，其中 `offset` 为“区间 + 同余”组合类型（`ival`）[11] |
| **ACSL 桩函数（*Stub*）** | 替代契约 `/*@ requires; assigns; ensures; */` | 描述无可用源码的外部函数所修改的内存范围及返回值约束 [49] |
| **`-eva-slevel N`** | 状态划分预算 | 在使用 $\sqcup^\sharp$ 合并前，每个程序点最多分别保留 $N$ 个独立的抽象状态 [11, 49] |
| **`Valid` / `Unknown` / `Invalid`** | Frama-C 中的性质验证状态 | `Valid` = 证明安全；`Unknown` = 告警（真实 Bug 或误报）；`Invalid` = 必然出错 [11] |
| **WP（*Weakest Precondition*）** | Frama-C 的演绎 SMT 验证引擎（经由 Why3） | 使用 Alt-Ergo/Z3 消解非线性的或带量词（$\forall k$）的残留告警 [11, 50] |
| **双向溯因（*Bi-Abduction*）** | 溯因推理 + *Frame Inference*（Meta Infer） | 无需人工注解即可自动推断所需的堆前置条件与保持不变的剩余内存 [51] |

---

## 架构与操作流程图

```mermaid
flowchart LR
    CodeC["关键 C 代码 + 头文件"] -->|"1. CLI 预处理 (-cpp-extra-args, -machdep, ACSL 桩, -save)"| Session["标准化会话 (.sav)"]
    Session -->|"2. RTE 插件 (-rte)"| Asserts["ACSL 安全断言 (除零, 溢出, 指针, 数组)"]
    Asserts -->|"3. Eva (-eva, -eva-slevel, Octagon/Gauges)"| Status{"性质验证状态"}
    Status -->|"Valid (~95-99%)"| Safe["已证明无 RTE (Sound)"]
    Status -->|"Invalid"| Bug["发现真实缺陷"]
    Status -->|"Unknown (残留告警)"| WP["4. 演绎插件 WP (Alt-Ergo / Z3 / cvc5)"]
    WP -->|"无循环依赖地消解证明义务"| Safe
    Scale["企业级与航天级 C++/Java/.NET 规模化分析"] -.->|"替代架构路径"| Tools["Meta Infer (双向溯因) / CodeContracts / NASA IKOS (LLVM IR)"]
```

---

## 专题索引

| # | 文档 | 工具链与架构焦点 | 对关键工程与大规模分析的影响 |
| :--- | :--- | :--- | :--- |
| **01** | [航空航天背景与 Frama-C/Eva 架构](./01-frama-c-eva-architecture.md) | Airbus A380、**Astrée** 显式文献边界说明、C ABI、`cvalue`/`ival`（基址 + 位级偏移）、上下文/路径敏感性与死代码分支剪枝 | 展示关卡 11 的理论如何适配真实 C 语言的指针、`struct`、强转与二进制语义 [4, 11, 47, 48] |
| **02** | [CLI 工作流、ACSL 桩函数、RTE 插件与 Eva 调优](./02-eva-cli-rte-and-tuning.md) | 基于真实 C 代码的完整教程：`-cpp-extra-args`、ACSL *stub* 编写、`-save`、`-rte` 生成的精确断言，以及调优 `-eva-slevel` 与 `octagon,gauges` 前后的 `-eva` 对比 | 可复现的分步流水线，用于隔离嵌入式代码并在保持 *soundness* 的前提下消除假阳性告警 [11, 48, 49] |
| **03** | [混合协同：Eva + WP 消除残留告警](./03-hybrid-eva-and-wp.md) | 数值抽象域的能力边界、无循环依赖的 Eva $\to$ WP 证据传递、`-report` 汇总以及内存模型桥接（`cvalue` vs. `Typed`） | 将 Eva ~95–99% 的高自动化与 WP 的 SMT 逻辑威力结合，闭合 100% 关键性质证明 [11, 35, 50] |
| **04** | [大规模工业分析器：Meta Infer、CodeContracts 与 NASA IKOS](./04-industrial-analyzers-infer-ikos.md) | 组合式与增量式分析、分离逻辑上的**双向溯因（*bi-abduction*）**分步推演、`infer run` 与 `ikos`（LLVM IR）真实示例以及 CodeContracts/Clousot | 将航空级全程序验证与面向数千万行代码 CI/CD 的秒级增量分析进行对比 [3, 41, 51] |

---

## 双周学习计划（第 23–24 周）

* **第 23 周 — Frama-C/Eva 操作实战 [11, 48, 49]：**
  * 阅读模块 **01** 与 **02**，检查本地 Frama-C 安装环境（`eva`、`rtegen`、`wp`）。
  * 选定或编写嵌入式 C 模块（带环形缓冲区与输入指针的控制器/滤波器），并在 `.h` 头文件中编写保守的 ACSL *stubs*。
  * 运行完整 CLI 流水线：`-cpp-extra-args` $\to$ `-save` $\to$ `-rte` $\to$ `-eva` 基线（记录所有 `Unknown` 告警）$\to$ 调优（`-eva-slevel`、`-eva-partition-history`、`-eva-domains equality,gauges,octagon`），并在 `frama-c-gui` / `ivette` 中查看状态。
* **第 24 周 — Eva + WP 混合协同与工业级分析（Infer / IKOS）[11, 41, 50, 51]：**
  * 阅读模块 **03** 与 **04**。
  * 向 C 模块添加一个非线性或全称量化性质（`\forall integer k`），在无循环依赖的前提下用 `-wp` 消解残留告警，并审计 `-report` 输出。
  * 在包含过程间缺陷（空指针解引用与资源泄漏）的小型 C 项目上运行 `infer run`（或 `ikos`），对比人工注解工作量与保证强度。

---

## 交付物清单

完成**第四阶段（关卡 12）**时，请确认你已具备：
- [ ] 带经过审计的 ACSL *stubs* 的关键 C 模块及可复现 CLI 脚本（`-cpp-extra-args`、`-machdep`、`-rte`、`-eva`、`-save`）；
- [ ] Eva 调优前后的告警对比文档（`-eva-slevel`、`gauges`、`octagon`）；
- [ ] 结合 **Eva + WP** 的汇总报告（`-report`），包含 0 条未合理消解的 `Unknown` 告警且无循环依赖；
- [ ] **Meta Infer**（或 **NASA IKOS**）实际运行记录，演示无需人工注解自动检出过程间缺陷；
- [ ] 明确列出的可信计算基（*Trusted Computing Base*, TCB）及前提假设（*stubs*、内存模型与目标架构）。

---

## 参考文献

> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[35]** Introduction to C program proof with Frama-C and its WP plugin — Allan Blanchard ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
> * **[41]** CS615: Formal Specification and Verification of Programs — IIT Bombay ([Link](https://www.cse.iitb.ac.in/~supratik/courses/cs615/))
> * **[43]** The Compiler Science Behind Abstract Interpretation ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))
> * **[47]** On-the-fly Abstract Debugging for Frama-C/Eva — HAL ([PDF](https://cea.hal.science/cea-05673292/document))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[49]** A simple Eva tutorial, part 1 — Frama-C Blog ([Link](https://www.frama-c.com/2017/03/07/A-simple-Eva-tutorial-part-1.html))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))
> * **[51]** NYU, CIMS, CSCI-GA.3140-001, Spring 2019, Abstract Interpretation — Patrick Cousot ([Link](https://cs.nyu.edu/~pcousot/courses/spring19/CSCI-GA.3140-001/))

---

## 导航

* **上一关卡：** [关卡 11：语义近似理论与抽象域 ←](../stage-11/README.md)
* **返回上级：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md) | [32 周执行计划](../../schedule.md)
* **开始阅读：** [01 — 航空航天背景与 Frama-C/Eva 架构](./01-frama-c-eva-architecture.md)
* **下一阶段：** [第五阶段 — 关卡 13：组合等价性、符号仿真与向软件验证的过渡 →](../../phase-5/stage-13/README.md)
