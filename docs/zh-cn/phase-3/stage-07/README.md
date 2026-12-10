# 关卡 07：迁移系统与时序逻辑（LTL 与 CTL）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)

---

## 为什么本关卡至关重要

单元测试与集成测试**仅能执行程序员挑选的寥寥几个场景**。在顺序代码中这就已经会留下盲区；而在并发系统中——共享内存的线程、网络协议或分布式服务——调度器可以按几乎无穷多种方式交错执行指令。一个仅当 *Thread B* 恰好在 *Thread A* 读取与写入计数器之间打断它时才会触发的竞态条件（*race condition*），可能在 100% 的 CI 测试中全部通过，却在生产环境中每千万次执行失败一次。

与第二阶段中要求人工编写循环不变式或在 Rocq/Lean 4 等证明助手中手工构造证明的演绎方法不同，**模型检测（Model Checking）**是一种**全自动**验证技术 [1, 14, 38]：你将系统描述为一个严谨的操作模型——**迁移系统（$TS$）**——并用**时序逻辑**（**LTL** 或 **CTL**）写出随时间演化的需求规约。验证器会系统地探索*所有*可能的交错路径；一旦某条性质被破坏，它便会返回一条具体的**反例（Counterexample）**，逐步展示如何复现该错误 [1, 38]。

**关卡 07（第 13–14 周）**从零开始构建所有模型检测的数学根基：如何将并发进程转化为迁移系统，如何区分安全性（*safety*）、活性（*liveness*）与公平性（*fairness*）性质，如何毫无歧义地读写 LTL 与 CTL 公式，以及基于无穷字自动机（**Büchi 自动机**）的算法如何将时序性质的验证完全自动化 [8, 14, 38]。

---

## 先修知识与符号速查表

学习本关卡无需模态逻辑或无穷自动机的前置背景，只需具备集合论与布尔逻辑基础（第一阶段）。下表可作为贯穿本关卡的快速参考：

| 符号 / 术语 | 名称 | 中文读法 | 直观含义 |
| :--- | :--- | :--- | :--- |
| $TS$ | 迁移系统 | “状态与迁移模型” | 形式化图结构 $(S, Act, \to, I, AP, L)$，刻画系统能够执行的全部行为 [38] |
| $s \xrightarrow{\alpha} s'$ | 带标号迁移 | “从状态 $s$ 经动作 $\alpha$ 迁移到 $s'$” | 一个原子计算步骤 [38] |
| $AP$ 与 $L(s)$ | 原子命题与标注 | “在状态 $s$ 中为真的事实” | 可观测性质（如 `crit_0`、`lock == 1`）[38] |
| $\Sigma^\omega$ / $(2^{AP})^\omega$ | 无穷字（$\omega$-字） | “永不终止的序列” | 反应式系统或通信协议的持续运行轨迹 [38] |
| $TS_1 \parallel TS_2$ | 交错并发（*Interleaving*） | “$TS_1$ 与 $TS_2$ 异步并行” | 每次仅由一个进程推进单步，调度顺序任意 [38] |
| $\Box \varphi$ / `G p` | *Always* / *Globally* | “**始终**成立 $\varphi$（在所有未来时刻）” | 贯穿整条执行轨迹的不变式 [8, 38] |
| $\Diamond \varphi$ / `F p` | *Eventually* / *Finally* | “**最终**将成立 $\varphi$（终有一刻）” | 某件事终将发生的活性承诺 [8, 38] |
| $\bigcirc \varphi$ / `X p` | *Next* | “在**下一**状态成立 $\varphi$” | 精确指代紧邻的下一个状态 [38] |
| $\varphi \, U \, \psi$ | 强 *Until* | “$\varphi$ 保持成立**直到** $\psi$ 发生（且 $\psi$ 必须发生）” | 既保证 $\varphi$ 的持续性，又强制要求 $\psi$ 最终出现 [38] |
| $\varphi \, W \, \psi$ | 弱 *Until*（*Weak Until*） | “$\varphi$ 保持成立**直到** $\psi$ 发生（或永远保持）” | 与 `U` 类似，但不强制要求 $\psi$ 必须发生 [38] |
| $\varphi \, R \, \psi$ | *Release* | “$\varphi$ **释放** $\psi$” | $\psi$ 必须保持成立直至（并包含）$\varphi$ 发生的时刻 [38] |
| $A$ / $E$ | 路径量词 | “**对所有**路径” / “**存在**一条路径” | 用于 CTL，以描述未来分支计算树 [38] |

---

## 本关卡概念流程

```mermaid
flowchart LR
    TS["01 — 迁移系统与交错并发 (TS = (S, Act, ->, I, AP, L))"] -->|"生成无穷路径与轨迹"| SLF["02 — 安全性、活性与公平性 (坏前缀, Lasso, WF / SF)"]
    SLF -->|"无歧义形式化需求"| TEMP["03 — 时序逻辑 (LTL, CTL 与 CTL*)"]
    TEMP -->|"对 LTL 公式取反 (¬φ)"| NBA["04 — Büchi 自动机与乘积图 (TS x A_¬φ + NDFS)"]
    NBA -.->|"返回反例 (Lasso 环)"| TS
```

---

## 专题索引

| # | 文档 | 理论与算法重点 | 对模型检测的影响 |
| :--- | :--- | :--- | :--- |
| **01** | [迁移系统与并发建模](./01-transition-systems-and-concurrency.md) | 六元组 $TS = (S, Act, \to, I, AP, L)$、原子步、共享计数器的 *lost update*、交错组合（$TS_1 \parallel TS_2$）与 *handshaking* | 为将并发代码与协议翻译为可验证的状态图提供操作语义基础 [38] |
| **02** | [安全性（Safety）、活性（Liveness）与公平性（Fairness）](./02-safety-liveness-and-fairness.md) | *Deadlock* vs. *livelock* vs. *starvation*、坏前缀（*safety*）、*lasso*（*liveness*）、Alpern–Schneider 分解定理与弱/强公平性 | 避免由不切实际的调度器引起的虚假饥饿反例 [38] |
| **03** | [时序逻辑 LTL、CTL 与 CTL*](./03-ltl-and-ctl-temporal-logics.md) | 算子 $X, U, W, R, \Box/G, \Diamond/F$、量词 $A, E$、自然语言 $\leftrightarrow$ 公式双向翻译，以及表达能力不可比性证明（$\Diamond\Box p$ vs. `AG EF p`） | 支撑编写精确规约并在 LTL 与 CTL 引擎间做出正确选型 [8, 38] |
| **04** | [Büchi 自动机与基于自动机的 LTL 检测](./04-buchi-automata-and-ltl-checking.md) | $\omega$-字、NBA、手工翻译 $\neg\varphi \mapsto \mathcal{A}_{\neg\varphi}$、同步乘积 $TS \otimes \mathcal{A}_{\neg\varphi}$ 与嵌套深度优先搜索（NDFS） | 逐步阐明 SPIN 与 NuSMV 等工具如何定位 *lasso* 反例 [8, 38] |

---

## 每周学习计划（第 13–14 周）

* **第 13 周 — 操作语义基础与性质分类：**
  * 结合 Baier & Katoen 第 2、3 章精读模块 **01** 与 **02** [14, 38]。
  * 在纸上构造带有 *lost update* 缺陷的并发计数器 $TS$，随后构建 **Peterson** 算法或双进程**二元信号量**系统的完整 $TS$。
  * 完成 10 条自然语言需求在 *safety*、*liveness*、*weak fairness* 与 *strong fairness* 之间的分类练习，并标出坏前缀与 *lasso*。
* **第 14 周 — 时序逻辑与 Büchi 自动机：**
  * 结合 Baier & Katoen 第 4、5、6 章精读模块 **03** 与 **04** [8, 38]。
  * 将第 13 周的 10 条需求分别翻译为 LTL 与 CTL 公式，并论证仅在其中一种逻辑中可表达的情形（$\Diamond\Box p$ 与 `AG EF p`）。
  * 手工构造 $\neg(\Box\Diamond p) \equiv \Diamond\Box\neg p$ 的 Büchi 自动机，与 3 状态 $TS$ 做同步乘积，并逐步推演 NDFS 算法直至找到反例 *lasso*。

---

## 本关卡初学者常见误区

1. **把非确定性与概率混为一谈：** 在经典 $TS$ 中，一个状态有两条出边意味着*“验证器必须同时检查这两条分支”*，而不是*“各占 50% 概率”*。
2. **企图用 *fairness* “修补” *safety* 错误：** 公平性（WF/SF）仅过滤满足 *liveness* 的无穷循环；它永远无法消除有限的坏前缀 [38]。
3. **把 $\Diamond\Box p$ 误译为 `AF AG p`：** 在 CTL 中，`AF AG p` 严格更强，会在带有可延迟稳定环的系统中错误地判为失败 [38]。

---

## 交付物自检清单

完成本关卡后，请确认你已掌握并交付以下全部内容 [8, 14, 38]：

- [ ] 构建了 Peterson 算法或二元信号量系统的完整六元组 $TS = (S, Act, \to, I, AP, L)$（包含每个状态的 $L(s)$），并绘制出完整可达状态图。
- [ ] 能结合具体例子清晰解释 *deadlock*、*livelock* 与 *starvation* 的区别，并说明为何 *Weak Fairness* 无法消除竞争信号量中的饥饿现象。
- [ ] 将 10 条自然语言需求翻译为 LTL 与 CTL，并通过反例证明为何 $\Diamond\Box p$ 在 CTL 中无等价公式，而 `AG EF p` 在 LTL 中无等价公式。
- [ ] 手工构造了 NBA $\mathcal{A}_{\Diamond\Box\neg p}$，计算了同步乘积 $TS \otimes \mathcal{A}_{\Diamond\Box\neg p}$，并完整推演 NDFS 展示所接受的 *lasso*。

---

## 导航

* **顶部：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)
* **上一关卡：** [← 关卡 06：交互式定理证明器（ITP）](../../phase-2/stage-06/README.md)
* **开始阅读：** [01 — 迁移系统与并发建模](./01-transition-systems-and-concurrency.md)
* **下一关卡：** [关卡 08：显式状态模型检测（TLA+ 与 SPIN） →](../stage-08/README.md)
