# 03 — 时序逻辑 LTL、CTL 与 CTL*

[返回关卡 07 目录](./README.md) | [上一节：02 — 安全性（Safety）、活性（Liveness）与公平性（Fairness）](./02-safety-liveness-and-fairness.md) | [下一节：04 — Büchi 自动机与基于自动机的 LTL 检测](./04-buchi-automata-and-ltl-checking.md)

---

在自然语言中，诸如 *“当请求到达时，服务器总是最终响应，或者在出错时重启”* 这样的句子充满了歧义。“总是”是指一条执行中的每个时刻，还是指所有可能的执行？“重启”是指系统*必须*重启，还是仅指从任意状态出发都*有可能*重启？为了把需求毫无歧义地交给自动验证器，我们需要一种严谨的关于时间的数学语言：**时序逻辑（Temporal Logics）** [8, 38]。

20 世纪 70 年代末至 80 年代初，诞生了两大主流分支：**LTL（线性时序逻辑 *Linear Temporal Logic*，Amir Pnueli，1977）**，将每条执行的时间视为一条笔直的线；以及 **CTL（计算树逻辑 *Computation Tree Logic*，Edmund Clarke 与 E. Allen Emerson，1981）**，将时间视为一棵不断分叉的无穷未来树 [8, 38]。与许多初学者的直觉相反，两者并非谁包含谁：存在可以在 LTL 中表达却无法在 CTL 中表达的需求，反之亦然——而两者都是统一逻辑 **CTL\*** 的真子集 [38]。

---

## 核心概念与术语

### 1. 观察未来的两种视角：线性 vs. 分支树
* **线性时间（LTL）：** 在**单条无穷轨迹** $\sigma = A_0 A_1 A_2 \dots \in (2^{AP})^\omega$ 上求值。当且仅当系统的**所有**可能轨迹均满足 $\varphi$ 时，称系统 $TS$ 满足该公式（$TS \models \varphi$）（即公式最前方隐含了一个全称“对所有路径”量词）[8, 38]。
* **分支时间（CTL）：** 从初始状态出发将 $TS$ 展开为一棵**无穷计算树**，并允许在公式的任意位置显式指定讨论的是**所有**未来分支（$A$）还是**至少一条**未来分支（$E$）[8, 38]。
* **状态公式（$\Phi$）与路径公式（$\varphi$）：** 在 CTL 与 CTL* 中，**状态公式**在单个状态 $s$ 上求值为真或假（例如 `EX p`），而**路径公式**沿一条状态序列 $\pi = s_0 s_1 s_2 \dots$ 求值（例如 `X p` 或 `p U q`）[38]。

### 2. 从零解析全部时序算子
考虑无穷路径 $\pi = s_0 s_1 s_2 \dots$，其状态标注为 $A_i = L(s_i)$。

* **Next（$\bigcirc \varphi$ 或 `X` $\varphi$）：**
  * *自然语言读法：* **“在下一步，成立 $\varphi$。”**
  * *精确定义：* $\varphi$ 从状态 $s_1$（$s_0$ 的直接后继）起成立 [8, 38]。
  * *示例：* 在轨迹 $\{a\}, \{b\}, \{a\}, \dots$ 上，公式 `X b` 在 $s_0$ 成立，因为 $b \in L(s_1)$。
* **强 Until（$\varphi \, U \, \psi$）：**
  * *自然语言读法：* **“$\varphi$ 在每一步都成立，直到 $\psi$ 发生——且 $\psi$ 必须真正发生！”**
  * *精确定义：* 存在下标 $j \ge 0$ 使得 $\psi$ 在 $s_j$ 成立，且 $\varphi$ 在此前的所有状态 $s_0, s_1, \dots, s_{j-1}$ 中均成立 [8, 38]。（若 $\psi$ 在 $s_0$ 就已成立，即 $j=0$，该公式立即为真！）
  * *示例：* 若进程在 `wait` 停留 0、1、2... 步后进入 `crit`，则 `wait U crit` 成立；若永远停在 `wait` 而永不进入 `crit`，则 `wait U crit` 为**假**。
* **Weak Until（$\varphi \, W \, \psi$）：**
  * *自然语言读法：* **“$\varphi$ 保持成立直到 $\psi$ 发生——或者当 $\psi$ 永不发生时，$\varphi$ 永远成立。”**
  * *精确定义：* $\varphi \, W \, \psi \equiv (\varphi \, U \, \psi) \lor \Box \varphi$ [38]。当 $\varphi$ 和 $\psi$ 为简单命题时，这是一条 *safety* 性质！
  * *示例：* `gate_closed W train_passed`（“道口栏杆保持关闭直到火车通过，若无火车经过则一直关闭”）。
* **Release（$\varphi \, R \, \psi$）：**
  * *自然语言读法：* **“$\varphi$ 释放 $\psi$：$\psi$ 必须持续保持为真，直到（并包括！）$\varphi$ 发生的时刻——若 $\varphi$ 永不发生，则 $\psi$ 永远保持为真。”**
  * *精确定义：* 它是 *Until* 的逻辑对偶：$\varphi \, R \, \psi \equiv \neg(\neg\varphi \, U \, \neg\psi)$ [38]。
  * *示例：* `reset R safe`（“系统持续保持 `safe`，直至 `reset` 发生，包括发生 `reset` 的那一刻”）。
* **Eventually / Finally（$\Diamond \varphi$ 或 `F` $\varphi$）：**
  * *自然语言读法：* **“最终（现在或在未来某一步），将成立 $\varphi$。”**
  * *精确定义：* $\top \, U \, \varphi$ 的简写（存在 $j \ge 0$ 使得 $\varphi$ 在 $s_j$ 成立）[8, 38]。
  * *示例：* $\Diamond \text{ack}$ 在轨迹 $\emptyset, \emptyset, \{\text{ack}\}, \dots$ 上成立（于 $j=2$）。
* **Always / Globally（$\Box \varphi$ 或 `G` $\varphi$）：**
  * *自然语言读法：* **“始终（现在及所有未来步骤），都成立 $\varphi$。”**
  * *精确定义：* $\neg \Diamond \neg \varphi$ 的简写（对所有 $j \ge 0$，$\varphi$ 在 $s_j$ 成立）[8, 38]。
  * *示例：* $\Box \neg(\text{crit}_0 \land \text{crit}_1)$ 保证所有时刻都满足互斥性。
* **路径量词（CTL 与 CTL\* 专属）：**
  * **`A`（*All paths*）：** *“对从当前状态出发的**所有**路径而言……”* [38]
  * **`E`（*Exists path*）：** *“从当前状态出发**存在至少一条**路径，使得……”* [38]

---

## 1. 线性时序逻辑（LTL）

### 1.1 语法与逐步语义

给定原子命题集 $AP$，任意 LTL 公式由以下文法生成 [38]：

$$\varphi ::= \top \mid a \mid \neg \varphi \mid \varphi_1 \land \varphi_2 \mid \bigcirc \varphi \mid \varphi_1 \, U \, \varphi_2 \qquad (a \in AP)$$

设 $\sigma = A_0 A_1 A_2 \dots$ 为一条轨迹，$\sigma[i..] = A_i A_{i+1} \dots$ 为从第 $i$ 步开始的后缀：
* $\sigma \models a \iff a \in A_0$
* $\sigma \models \bigcirc \varphi \iff \sigma[1..] \models \varphi$
* $\sigma \models \varphi_1 \, U \, \varphi_2 \iff \exists j \ge 0.\; \big(\sigma[j..] \models \varphi_2 \;\land\; \forall 0 \le k < j.\; \sigma[k..] \models \varphi_1\big)$

**具体求值示例：** 考虑轨迹 $\sigma = \{p\}, \{p, q\}, \{q\}, \{q\}, \dots$：
* $\sigma \models p \, U \, q$ 吗？**是**（$j=1$ 时有 $q$，且 $k=0$ 时有 $p$）。
* $\sigma \models \Box q$ 吗？**否**，因为在 $A_0 = \{p\}$ 时 $q \notin A_0$！
* $\sigma \models \bigcirc \Box q$ 吗？**是**，因为从 $\sigma[1..] = \{p, q\}, \{q\}, \{q\}, \dots$ 起，$q$ 在所有位置 $j \ge 1$ 均成立！

### 1.2 LTL 核心惯用模式

| LTL 公式 | 自然语言读法 | 工程含义 | 典型示例 |
| :--- | :--- | :--- | :--- |
| $\Box p$ (`G p`) | *“始终成立 $p$”* | *Safety* 不变式 | $\Box (\text{sem} \ge 0)$ [38] |
| $\Diamond p$ (`F p`) | *“终有一天成立 $p$”* | 必然可达性 | $\Diamond \text{boot\_complete}$ |
| $\Box(p \to \Diamond q)$ | *“每当 $p$ 发生，最终必然发生 $q$”* | **响应保证**（*liveness*） | $\Box(\text{req} \to \Diamond \text{ack})$ [8, 38] |
| $\Box\Diamond p$ (`G F p`) | *“对每个时刻，未来总有成立 $p$ 的时刻”* $\equiv$ **“$p$ 无穷次发生”** | **往复性（Recurrence）** / 持续进展 | $\Box\Diamond \text{heartbeat}$ [38] |
| $\Diamond\Box p$ (`F G p`) | *“存在某个时刻，自该时刻起 $p$ 永远成立”* | **稳定化 / 持久性（Persistence）** | $\Diamond\Box \text{leader\_elected}$ [38] |
| $\Box\Diamond en \to \Box\Diamond ex$ | *“若被无穷次使能，则被无穷次执行”* | LTL 中的**强公平性（SF）**！ | 公平信号量 [38] |

> [!TIP]
> **展开恒等式（时序展开，Temporal Unrolling）：**
> 时序算子满足将“当前时刻”与“下一时刻”分离的递归方程——这既是 BMC（关卡 09）也是 Büchi 自动机（模块 04）的理论基石 [38]：
> $$\Box \varphi \equiv \varphi \land \bigcirc \Box \varphi, \qquad \Diamond \varphi \equiv \varphi \lor \bigcirc \Diamond \varphi, \qquad \varphi_1 \, U \, \varphi_2 \equiv \varphi_2 \lor \big(\varphi_1 \land \bigcirc(\varphi_1 \, U \, \varphi_2)\big)$$

---

## 2. 计算树逻辑（CTL）

**CTL** 有一条严格的句法规则：**任何时序算子（$X, U, G, F$）都不能单独出现**——它前面必须紧跟着 `A` 或 `E` [8, 38]。由此构成 CTL 的八个经典算子：

| CTL 算子 | 自然语言读法 | 最小完备基等价式 |
| :--- | :--- | :--- |
| **`EX` $\Phi$** | *“存在至少一个后继状态满足 $\Phi$”* | 基本算子 |
| **`AX` $\Phi$** | *“在所有后继状态中均满足 $\Phi$”* | $\neg \text{EX} \neg \Phi$ |
| **`EF` $\Phi$** | *“存在某条路径最终到达 $\Phi$”*（“可能达到 $\Phi$”） | $\text{E}[\top \, U \, \Phi]$ |
| **`AF` $\Phi$** | *“在所有路径上都最终到达 $\Phi$”*（“必然达到 $\Phi$”） | $\neg \text{EG} \neg \Phi$ |
| **`EG` $\Phi$** | *“存在某条路径使得 $\Phi$ 始终成立”* | 基本算子 |
| **`AG` $\Phi$** | *“在所有路径的所有状态上，$\Phi$ 始终成立”*（“全局不变式”） | $\neg \text{EF} \neg \Phi$ |
| **`E[`$\Phi \, U \, \Psi$`]`** | *“存在某条路径，其中 $\Phi$ 一直成立直到 $\Psi$ 发生”* | 基本算子 |
| **`A[`$\Phi \, U \, \Psi$`]`** | *“在所有路径上，$\Phi$ 一直成立直到 $\Psi$ 发生”* | $\neg\text{E}[\neg\Psi \, U \, (\neg\Phi \land \neg\Psi)] \land \neg\text{EG}\neg\Psi$ [38] |

请注意使符号化 CTL 验证（关卡 09）如此高效的奥妙：这 8 个算子可以全部归约为仅**三个**基本算子（`EX`、`EG`、`E[· U ·]`），从而能够以**线性时间**复杂度 $O(|TS| \cdot |\Phi|)$ 验证任意 CTL 公式 [38]！

```mermaid
flowchart TD
    S0(("s0")) --> S1(("s1: p"))
    S0 --> S2(("s2: ¬p"))
    S1 --> S1
    S2 --> S2
    N1["AG p : 假 (分支 s0 -> s2^ω 违反 p)"]
    N2["EF p : 真 (分支 s0 -> s1 到达 p)"]
    N3["AF p : 假 (分支 s0 -> s2^ω 永不到达 p)"]
    N4["AG EF p : 假 (在 s2 处已无法再到达 p)"]
```

---

## 3. 双向翻译与 LTL vs. CTL 不可比性证明

### 3.1 扩展对照翻译表：自然语言 $\leftrightarrow$ LTL $\leftrightarrow$ CTL

| 自然语言需求 | LTL 公式 | CTL 公式 | 表达能力说明 |
| :--- | :--- | :--- | :--- |
| *“两个进程永不同时处于临界区”* | $\Box \neg(\text{crit}_0 \land \text{crit}_1)$ | `AG !(crit0 & crit1)` | 等价（简单不变式） |
| *“每个请求最终都会得到响应”* | $\Box(\text{req} \to \Diamond \text{ack})$ | `AG (req -> AF ack)` | 在此反应式模式下等价 |
| *“在下一步，`ready` 为真”* | $\bigcirc \text{ready}$ | `AX ready` | 等价（全称直接后继） |
| *“`busy` 持续为真直到 `done` 发生”* | $\text{busy} \, U \, \text{done}$ | `A[busy U done]` | 要求所有路径上 `done` 均发生 |
| *“在 `reset` 发生前（或永远）无错误”* | $\neg\text{err} \, W \, \text{reset}$ | `A[!err W reset]`（或 `!(E[!reset U (err & !reset)])`） | *Weak Until*（安全性） |
| *“存在到达错误状态的可能”* | *（仅可通过否定 $\Box\neg\text{error}$ 表达）* | `EF error` | LTL 无法直接表达存在量词（`E`） |
| *“从任意状态出发，总是能够重启”* | **LTL 中不存在！** | **`AG EF reset`** | **CTL 独有** [38] |
| *“从每个状态出发，总有一步能到 `p` 且另一步到 `¬p`”* | **LTL 中不存在！** | **`AG (EX p & EX !p)`** | **CTL 独有**（分支能力） |
| *“在每条执行中，$p$ 最终稳定并永久成立”* | **`◊ □ p`**（$\Diamond \Box p$） | **CTL 中不存在！** | **LTL 独有** [38] |
| *“若 `en` 无穷次发生，则 `ex` 也无穷次发生”* | **$\Box\Diamond en \to \Box\Diamond ex$** | **纯 CTL 中不存在！** | **LTL 独有**（需借助 *Fair CTL*）[38] |

### 3.2 具体证明 1：为什么 `◊ □ p`（$\Diamond\Box p$）在 CTL 中不存在

许多学生试图将 $\Diamond\Box p$（“$p$ 最终变为永久成立”）在 CTL 中翻译为 **`AF AG p`**。我们来构造一个仅 3 个状态的迁移系统，证明 **`AF AG p` 在 $\Diamond\Box p$ 为真的系统上反而为假** [38]！

考虑以 $s_0$ 为初始状态的 $TS$：
* $s_0$（标注 $\{p\}$）有两条迁移：$s_0 \to s_0$ 与 $s_0 \to s_1$。
* $s_1$（标注 $\emptyset$，即 $\neg p$）仅有一条迁移：$s_1 \to s_2$。
* $s_2$（标注 $\{p\}$）仅有一个指向自身的自环：$s_2 \to s_2$。

```mermaid
flowchart LR
    S0(("s0: {p}")) --> S0
    S0 --> S1(("s1: {¬p}"))
    S1 --> S2(("s2: {p}"))
    S2 --> S2
```

我们在纸上逐状态求值：

| 状态 | `AG p` 在此状态成立吗？ | `AF AG p` 在此状态成立吗？ | 从此出发的所有轨迹都满足 $\Diamond\Box p$ 吗？ |
| :--- | :--- | :--- | :--- |
| **$s_2$** | **是**（仅转移至 $s_2$，其中 $p$ 成立） | **是**（`AG p` 在 $s_2$ 已成立！） | **是**（$\{p\}^\omega \models \Diamond\Box p$） |
| **$s_1$** | **否**（$p$ 在 $s_1$ 为假） | **是**（唯一后继是 $s_2$，而在 $s_2$ 中 `AG p` 成立！） | **是**（$\emptyset \{p\}^\omega \models \Diamond\Box p$） |
| **$s_0$** | **否**（存在分支 $s_0 \to s_1$） | **否！**（路径 $s_0^\omega$ 永不访问 $s_1$ 或 $s_2$，它无穷次经过 $s_0$，而 `AG p` 在 $s_0$ 为假！） | **是！**（无论 $s_0^\omega$ 还是 $s_0^k s_1 s_2^\omega$ 最终都进入 $\{p\}^\omega$！） |

因此，在 $s_0$ 处：$TS \models_{\text{LTL}} \Diamond\Box p$ 为**真**，而 $s_0 \models_{\text{CTL}} \text{AF AG } p$ 为**假**！Baier & Katoen 的形式化定理进一步表明，没有任何 CTL 公式能够表达 $\Diamond\Box p$ [38]。

### 3.3 具体证明 2：为什么 `AG EF p` 在 LTL 中不存在

考虑两个分别以 $s_0$ 和 $t_0$ 为初始状态的迁移系统 $TS_A$ 与 $TS_B$，原子命题 $AP = \{p\}$：
* **$TS_A$：** $s_0(\emptyset) \to s_0(\emptyset)$ 且 $s_0(\emptyset) \to s_1(\{p\}) \to s_1(\{p\})$。
* **$TS_B$：** $t_0(\emptyset) \to t_0(\emptyset)$，$t_0(\emptyset) \to t_1(\{p\}) \to t_1(\{p\})$，**并且还有** $t_0(\emptyset) \to t_2(\emptyset) \to t_2(\emptyset)$（其中 $t_2$ 是一个永远无法到达 $p$ 的“死胡同”！）。

逐步对比这两个系统：
1. **$TS_A$ 的轨迹集合是什么？** 要么永远停留在 $\emptyset$（$\emptyset^\omega$），要么在 $\emptyset$ 停留有限步后永远进入 $\{p\}$（$\emptyset^k \{p\}^\omega$，其中 $k \ge 1$）。
2. **$TS_B$ 的轨迹集合是什么？** 经由 $t_1$ 的路径生成 $\emptyset^k \{p\}^\omega$；路径 $t_0^\omega$ 生成 $\emptyset^\omega$；经由 $t_2$ 的路径生成 $\emptyset \emptyset^\omega = \emptyset^\omega$！因此 **$\text{Traces}(TS_A) = \text{Traces}(TS_B)$ 完全相等！**
3. **对 LTL 的影响：** 因为 LTL 仅依据集合 $\text{Traces}(TS)$ 求值，**任意 LTL 公式在 $TS_A$ 和 $TS_B$ 上必然具有完全相同的真值（全真或全假）！** 没有任何 LTL 公式能够区分 $TS_A$ 与 $TS_B$。
4. **对 CTL 的影响：**
   * 在 $TS_A$ 中：在 $s_0$ 总存在通向 $s_1(\{p\})$ 的出口；而在 $s_1$ 处 $p$ 已成立 $\implies$ **$TS_A \models \text{AG EF } p$（真）**！
   * 在 $TS_B$ 中：从 $t_0$ 可能落入 $t_2(\emptyset)$，而从 $t_2$ 出发**不再存在通往 $\{p\}$ 的路径**（`EF p` 在 $t_2$ 失败）$\implies$ **$TS_B \not\models \text{AG EF } p$（假）**！

由此可见，`AG EF p` 区分开了两个在任何 LTL 公式下都不可分辨的系统——这就证明了 `AG EF p` 在 LTL 中不存在等价公式 [38]！

### 3.4 总结对比：LTL vs. CTL vs. CTL\*

| 对比维度 | LTL | CTL | CTL\* |
| :--- | :--- | :--- | :--- |
| **时间观** | 线性（按轨迹） | 分支（计算树） | 混合（兼具两者） |
| **能否表达 $\Diamond\Box p$（稳定化）？** | 能 | 不能 | 能（$A \Diamond \Box p$） |
| **能否表达 `AG EF p`（可重置性）？** | 不能 | 能 | 能 |
| **能否直接在公式中表达公平性？** | 能（$\Box\Diamond a \to \Box\Diamond b$） | 不能（需 *Fair CTL*） | 能 |
| **时间复杂度** | $O(|TS| \cdot 2^{O(|\varphi|)})$（PSPACE）[38] | **$O(|TS| \cdot |\Phi|)$（线性！）** [38] | $O(|TS| \cdot 2^{O(|\varphi|)})$ |

**CTL\*** 通过移除 `A/E` 必须与 `X/U/G/F` 成对出现的语法限制，将两者统一起来（$\text{LTL} \subset \text{CTL}^* \supset \text{CTL}$）[38]。

---

## 4. 关键陷阱

1. **把 $\Box\Diamond p$ 译为 `AG AF p` 或把 $\Diamond\Box p$ 译为 `AF AG p`：** 如前所述，它们在语义上是不同的！需要稳定化性质（$\Diamond\Box p$）或原生公平性时请用 LTL；需要可重置性（`AG EF reset`）以及基于 BDD 的快速验证时请用 CTL [38]。
2. **`AG(req -> AF ack)` 中的空洞满足（*Vacuity*）：** 如果模型中的某个缺陷使得 `req` 永远无法为真，那么 `req -> AF ack` 就退化为 `F -> ...`，恒为 `真`！务必补充一个健全性检查 `EF req`（或将 $\Diamond \text{req}$ 设为预期失败的性质）以确认 `req` 确实能够发生 [38]。
3. **把公平性写成合取而非蕴涵：** 在公平性假设 $\varphi_{\text{fair}}$ 下正确的公式是 $\varphi_{\text{fair}} \to \varphi_{\text{prop}}$（*“对所有公平路径，性质均成立”*），**绝不能**写成 $\varphi_{\text{fair}} \land \varphi_{\text{prop}}$！

---

## 5. 实验指导（第 14 周 — 第一部分）

基于第 14 周实验安排 [8, 38]：

1. **翻译第 13 周的 10 条需求：**
   * 将 10 条需求逐一翻译为 **LTL**，并在可行时写出对应的 **CTL** 公式。
   * 必须涵盖：互斥性、响应保证（$\Box(\text{req} \to \Diamond \text{grant})$）、可重置性（`AG EF idle`——说明为何 LTL 无法表达）、稳定化（$\Diamond\Box \text{elected}$——说明为何 CTL 无法表达），以及*“故障并恢复后，错误不再重现”*（$\Box(\text{err} \to \Diamond(\text{rec} \land \bigcirc\Box\neg\text{err}))$）。
2. **纸面验证不可比性证明：**
   * 绘制第 3.3 节中的 $TS_A$ 与 $TS_B$ 状态图，核对 $\text{Traces}(TS_A) = \text{Traces}(TS_B)$ 成立，而 `AG EF p` 仅在其中之一成立。

---

## 参考文献

* **[8]** GR(1) synthesis for LTL specification patterns - SciSpace.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press（第 5 章：*Linear Temporal Logic* 与第 6 章：*Computation Tree Logic*）。

---

## 导航

* **顶部：** [返回关卡 07 目录](./README.md)
* **上一节：** [02 — 安全性（Safety）、活性（Liveness）与公平性（Fairness）](./02-safety-liveness-and-fairness.md)
* **下一节：** [04 — Büchi 自动机与基于自动机的 LTL 检测](./04-buchi-automata-and-ltl-checking.md)
