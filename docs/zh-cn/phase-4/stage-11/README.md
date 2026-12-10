# 关卡 11：语义近似理论与抽象域

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md) | [32 周执行计划](../../schedule.md)

---

## 为什么这一关卡至关重要

软件测试只能针对人工挑选或随机生成器产生的**几十或几千个输入**执行程序——然而，一个包含 32 位或 64 位整型变量的真实程序允许数万亿甚至无限多种可能输入 [1]。另一方面，模型检测（第三阶段）试图精确探索状态空间，当程序处理无界整数或长循环时，极易面临内存耗尽或永不终止的风险 [1, 3]。

由 Patrick Cousot 与 Radhia Cousot 于 1977 年提出的**抽象解释（Abstract Interpretation）**，通过用**紧凑的抽象集合**（例如符号、`[l, u]` 区间或线性约束 $\pm x \pm y \le c$）替代**单个具体值**，并直接在这些集合上执行程序，从而打破了这一僵局 [3, 43]。通过有意识地牺牲完备性（接受偶尔出现的**假阳性误报**），它能够提供**全自动、保证终止且 *sound*** 的分析——即在模型假设范围内**完全无假阴性（零漏报）**，并可扩展至数百万行规模的工业代码库 [1, 3, 4]。

**关卡 11（第 21–22 周）**从零开始系统构建该理论的全部数学基石：序理论、完备格、不动点、伽罗瓦连接、数值抽象域谱系、通过 *widening*/*narrowing* 实现的收敛加速，以及与现代下近似逻辑（*Incorrectness Logic*）之间的对偶关系 [3, 43]。

---

## 前置基础与符号速查指南

本关卡无需预先具备序理论或抽象代数背景：每个模块都会借助数值示例逐步定义所有符号。只需具备基本的控制流图常识（`if/else`、`while`）和基础集合论记号（$\in, \subseteq, \cup, \cap, \emptyset, \mathbb{Z}$）即可。

| 符号 | 技术名称 | 如何用通俗语言理解 | 在静态分析中的实际含义 |
| :--- | :--- | :--- | :--- |
| $\mathcal{P}(\Sigma)$ | $\Sigma$ 的幂集 | “所有状态子集的集合” | 程序某一点处所有可能的内存状态集合 [3, 43] |
| $\sqsubseteq$ / $\sqsubseteq^\sharp$ | 偏序关系（具体 / 抽象） | “比……更精确” / “包含于” | 比较精度：$[1, 2] \sqsubseteq^\sharp [0, 5]$（范围越窄 = 越精确） |
| $\sqcup$ / $\sqcup^\sharp$ | 上确界（*join*） | “合并”或“保守并集” | 合并 `if/else` 后的两条路径：$[1, 2] \sqcup^\sharp [5, 7] = [1, 7]$ |
| $\sqcap$ / $\sqcap^\sharp$ | 下确界（*meet*） | “交集”或“约束过滤” | 用守卫条件 `x < 5` 过滤状态：$[0, 10] \sqcap^\sharp (-\infty, 4] = [0, 4]$ |
| $\bot$ / $\bot^\sharp$ | *Bottom*（最小元） | “空状态” / “不可达代码” | 没有任何具体状态能满足此程序点（死代码分支） |
| $\top$ / $\top^\sharp$ | *Top*（最大元） | “任意可能值” / “无信息” | 分析器无法约束该变量（例如 $[-\infty, +\infty]$） |
| $\alpha(c)$ | 抽象函数 | “集合 $c$ 的最优抽象摘要” | 将真实状态转换为紧凑表示：$\alpha(\{-3, 2, 7\}) = [-3, 7]$ |
| $\gamma(a)$ | 具体化函数 | “$a$ 所代表的全部真实值” | 将抽象摘要展开为具体状态集合：$\gamma([1, 3]) = \{1, 2, 3\}$ |
| $F$ / $F^\sharp$ | 转移算子（具体 / 抽象） | “作用于状态上的执行步” | 将指令或分支前的值更新为执行后的值 |
| $\nabla$ | 拓宽（*Widening*） | “保证终止的加速外推跳跃” | 外推循环中不稳定的边界（如 $[0,0] \nabla [0,1] = [0, +\infty)$） |
| $\triangle$ | 窄化（*Narrowing*） | “后不动点之后的下降精化” | 利用循环守卫恢复丢失的边界（如 $[0, +\infty) \triangle [0, 10] = [0, 10]$） |

---

## 概念架构图

```mermaid
flowchart LR
    Concrete["具体收集语义 C = P(Sigma)"] -->|"抽象函数 alpha"| Abstract["抽象域 A (符号, 区间, 八角形, 多面体)"]
    Abstract -->|"具体化函数 gamma"| Concrete
    Abstract -->|"抽象转移算子 F#"| Fixpoint["格上的不动点迭代"]
    Fixpoint -->|"无限链 -> 拓宽 (nabla)"| Widened["Sound 后不动点 (lfp F <= gamma(a))"]
    Widened -->|"窄化 (triangle) + 状态划分"| Refined["减少告警 (降低假阳性误报)"]
    Under["下近似逻辑 (Incorrectness Logic)"] -.->|"互补范式: 零假阳性"| Refined
```

---

## 专题索引

| # | 文档 | 理论与数学焦点 | 对静态分析工程的实际影响 |
| :--- | :--- | :--- | :--- |
| **01** | [完备格、不动点定理与收集语义](./01-complete-lattices-and-fixed-points.md) | 从零构造符号格（哈斯图）、偏序关系、$\sqcup, \sqcap, \bot, \top$、收集语义 $\mathcal{P}(\Sigma)$、Knaster–Tarski 与手工 Kleene 迭代 | 形式化“在值的集合上执行程序”的含义，并证明为何在一般情况下精确计算不可行 [1, 3, 43] |
| **02** | [伽罗瓦连接与 Soundness 基本定理](./02-galois-connections-and-soundness.md) | $\mathcal{P}(\mathbb{Z})$ 与区间域之间的 $(\alpha, \gamma)$ 对及显式数值检验、*sound* 与 *unsound* 转移算子、近似基本定理 | 从数学上保证任何抽象后不动点 100% 覆盖全部真实状态，彻底消除假阴性（漏报）[3, 43] |
| **03** | [抽象域谱系：非关系型与关系型抽象域](./03-abstract-domains-spectrum.md) | 区间算术完整表（含 $0$ 的 $+, -, \times, /$）、`y = x` 与 `if (i < n) a[i]` 中的失效剖析、$(x, y)$ 平面中区域/八角形/多面体几何及约简乘积 | 阐明精度与复杂度权衡（$O(n)$ vs. $O(n^3)$ vs. 指数级），以及关系型域如何消除误报 [3, 43] |
| **04** | [拓宽（Widening）、窄化（Narrowing）、状态划分与下近似](./04-widening-narrowing-and-underapproximation.md) | `while (i < 10) i++` 逐行追踪（无 $\nabla$、2 步 $\nabla$ 及 $\triangle$）、完整 Python 分析器代码以及 *Incorrectness Logic* | 保证真实循环有限步终止、恢复精确边界，并对比 *sound* 证明与零误报缺陷检测器 [1, 3, 43] |

---

## 双周学习计划（第 21–22 周）

* **第 21 周 — 代数基础、伽罗瓦连接与区间引擎 [43]：**
  * 结合 *Static Program Analysis*（Møller & Schwartzbach）前几章与 *Principles of Abstract Interpretation*（Cousot）讲义阅读模块 **01** 和 **02** [43]。
  * 在纸上手工推导符号域的哈斯图，并在具体示例上手动验证伴随条件 $\alpha(c) \sqsubseteq^\sharp a \iff c \sqsubseteq \gamma(a)$。
  * 在 Python 中实现 `Interval` 类的核心方法（`join`、`meet`、`add`、`sub`、`mul` 以及安全处理除数为零的 `div`）。
* **第 22 周 — 关系型抽象域、*Widening*/*Narrowing* 与交付物 [3, 43]：**
  * 阅读模块 **03** 和 **04**，并在 $(x, y)$ 平面上几何复现矩形框（区间）、区域、八角形与多面体之间的差异。
  * 将 `widen`（$\nabla$）与 `narrow`（$\triangle$）集成到面向微型 `while` 语言的 Python 控制流图（CFG）抽象解释器中。
  * 运行对比实验（`while (i < 10)` 与 `while (i < 100)`），并撰写技术笔记对比区间域与八角形域在 `if (i < n) a[i]` 上的表现。

---

## 交付物清单

完成关卡 11 时，请确认你已具备：
- [ ] 手工绘制的符号格哈斯图以及区间域伽罗瓦连接验证表；
- [ ] 功能完整且经过测试的 Python 教学静态分析器（`Interval` + 支持赋值、`assume` 与 `while` 循环的 CFG 解释器）；
- [ ] 演示以下三项的执行日志：（1）无 *widening* 逐轮迭代；（2）使用 *widening*（$\nabla$）加速收敛至 $[0, +\infty)$；以及（3）通过 *narrowing*（$\triangle$）精确恢复边界；
- [ ] 一份简短技术笔记，逐步说明为何区间域会在 `if (i < n) a[i]` 上触发假阳性告警，以及八角形域（$i - n \le -1$）如何消除该告警；
- [ ] 一张汇总对比表，对照过近似（Cousot & Cousot）与下近似（O'Hearn 的 *Incorrectness Logic*）。

---

## 参考文献

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation — 以及基础教材 *Static Program Analysis* (Møller & Schwartzbach) 与 *Principles of Abstract Interpretation* (P. Cousot) ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))

---

## 导航

* **上一关卡：** [关卡 10：软件模型检测（CEGAR）、实时、混成与随机系统 ←](../../phase-3/stage-10/README.md)
* **返回上级：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md) | [32 周执行计划](../../schedule.md)
* **开始阅读：** [01 — 完备格、不动点定理与收集语义](./01-complete-lattices-and-fixed-points.md)
* **下一关卡：** [关卡 12：工业级静态分析工具（Frama-C/Eva、Infer 与 IKOS）→](../stage-12/README.md)
