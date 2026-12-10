# 04 — Büchi 自动机与基于自动机的 LTL 检测

[返回关卡 07 目录](./README.md) | [上一节：03 — 时序逻辑 LTL、CTL 与 CTL*](./03-ltl-and-ctl-temporal-logics.md) | [下一关卡：关卡 08 →](../stage-08/README.md)

---

在编译原理中，你已经熟悉了读取**有限**字符串（如 `"if"` 或 `"123"`）并在字符串结束时给出接受或拒绝判断的有限自动机（NFA/DFA）。然而，网络协议或操作系统**永远不会结束**——它们的运行轨迹是**无穷**字（$\omega$-字）！一个运行在有限时间和有限内存中的算法，究竟如何验证迁移系统 $TS$ 的*所有*无穷轨迹都不违反一条 LTL 公式 $\varphi$ 呢？

这个优雅的解决方案由 Moshe Vardi 与 Pierre Wolper 于 1986 年提出，如今仍是 **SPIN** 和 **NuSMV** 等工业级验证器的核心引擎。它通过三步将时序逻辑转化为图论问题：(1) 对性质**取反**（$\neg\varphi$，专门寻找缺陷）；(2) 将 $\neg\varphi$ 翻译成一个**非确定性 Büchi 自动机（NBA）**，它精确接受所有违反 $\varphi$ 的轨迹；(3) 将系统 $TS$ 与该自动机做乘积，寻找一条经过接受状态的可达**环路（lasso）** [8, 38]。

---

## 核心概念与术语

### 1. 无穷字与 Büchi 自动机
* **$\omega$-字（无穷字）：** 有限字母表 $\Sigma$ 上的无穷序列 $w = A_0 A_1 A_2 \dots \in \Sigma^\omega$（在模型检测中，字母表为 $\Sigma = 2^{AP}$，即状态可能具有的标注 $L(s)$）[38]。希腊字母 $\omega$（“omega”）表示第一个可数无穷序数（$\mathbb{N}$）。
* **非确定性 Büchi 自动机（NBA）：** 一个五元组 $\mathcal{A} = (Q, \Sigma, \delta, Q_0, F)$，其结构与经典 NFA 完全相同（$Q$ = 状态集，$\Sigma$ = 字母表，$\delta$ = 迁移函数，$Q_0$ = 初始状态集，$F$ = 接受状态集），**唯一的区别在于何时接受一条无穷字的判定规则** [38]。
* **Büchi 接受条件：** 因为 $\omega$-字永不结束，不存在“最后一个状态”。一条无穷运行 $\rho = q_0 q_1 q_2 \dots$ 被**接受**，当且仅当它**无穷多次**访问 $F$ 中的某个状态（$\text{Inf}(\rho) \cap F \neq \emptyset$）[38]。*（注意：仅访问 $F$ 一次或一百次，随后永远离开 $F$ **并不**构成接受！）*
* **广义 Büchi 自动机（GNBA）：** 带有多个接受状态集 $\mathcal{F} = \{F_1, F_2, \dots, F_k\}$ 的变体，要求一次运行必须无穷次访问**每一个** $F_i$。它便于将大型 LTL 公式自动翻译为自动机，并可通过一个 $1$ 到 $k$ 的循环计数器转换为普通 NBA [38]。

### 2. 乘积图与环检测算法
* **同步乘积（$TS \otimes \mathcal{A}_{\neg\varphi}$）：** 组合状态图，其状态为序偶 $\langle s, q \rangle$（系统当前状态 + 正在观测标注 $L(s)$ 的自动机当前状态），两者在**同一步中同步推进** [38]。
* **判空检验（*Emptiness Check*）：** 询问乘积自动机是否接受任何无穷字。若其接受语言为**空**，则系统中没有任何轨迹违反 $\varphi$（$TS \models \varphi$）；若非空，算法将返回一条 **lasso** 反例 [38]。
* **嵌套深度优先搜索（Nested DFS, NDFS）：** Courcoubetis 等人设计的精巧算法，仅需两趟深度优先搜索（蓝色与红色）和每个状态仅 2 个额外比特的内存开销，即可找到接受环 [38]。
* **强连通分量（SCC）/ Tarjan 算法：** 另一种替代算法，将图划分为任意两点互相可达的子图，并检查是否存在包含接受状态的非平凡 SCC [38]。

---

## 1. LTL 模型检测完整流水线

我们希望证明 $TS \models \varphi$，即 $\text{Traces}(TS) \subseteq \text{Words}(\varphi)$。由集合论可知，这等价于证明系统轨迹与**违反** $\varphi$ 的轨迹的交集为空：

$$TS \models \varphi \iff \text{Traces}(TS) \cap \text{Words}(\neg\varphi) = \emptyset$$

**自然语言读法：** *“系统 $TS$ 满足公式 $\varphi$，当且仅当不存在任何系统轨迹同时也是否定公式 $\neg\varphi$ 所刻画的轨迹。”*

```mermaid
flowchart LR
    PHI["LTL 公式 φ"] -->|"取反"| NEG["¬φ (期望证明不存在的行为)"]
    NEG -->|"Vardi-Wolper / Tableau"| NBA["Büchi 自动机 A_¬φ"]
    TS["迁移系统 TS"] --> PROD["同步乘积 TS ⊗ A_¬φ"]
    NBA --> PROD
    PROD -->|"NDFS 或 Tarjan SCC"| CHECK{"是否存在经过 F 的可达环?"}
    CHECK -->|"否 (语言为空)"| OK["TS |= φ (验证通过!)"]
    CHECK -->|"是"| LASSO["反例: 前缀 + 环 (Lasso)"]
```

### 1.1 自动将 LTL 翻译为 NBA（Vardi–Wolper / GPVW）是如何工作的？
当 SPIN 或 NuSMV 将任意 LTL 公式 $\psi = \neg\varphi$ 转换为自动机时，它们并非凭空猜测状态，而是遵循一个系统的三步算法 [8, 38]：
1. **否定范式（NNF）：** 利用 $\neg\Box p \equiv \Diamond\neg p$、$\neg\Diamond p \equiv \Box\neg p$ 与 $\neg(p \, U \, q) \equiv \neg q \, R \, \neg p$，将所有否定符号 `¬` 向内下推，直到它们只出现在原子命题之前（`¬p`）。
2. **时序展开（当前 vs. 下一时刻）：** 应用恒等式 $p \, U \, q \equiv q \lor (p \land \bigcirc(p \, U \, q))$ 与 $p \, R \, q \equiv q \land (p \lor \bigcirc(p \, R \, q))$，将 **GNBA** 的每个状态划分为两部分：**当前**必须成立的条件（$L(s)$）和**下一步**必须兑现的承诺 $\bigcirc(\dots)$。
3. **反拖延接受集：** 考虑公式 $\Diamond q \equiv \top \, U \, q$（“$q$ 最终发生”）带来的隐患：根据展开式 $\Diamond q \equiv q \lor \bigcirc(\Diamond q)$，一个天真的自动机可能会永远选择分支 $\bigcirc(\Diamond q)$（$q_0 \to q_0 \to q_0 \dots$），无限期拖延 $q$ 而不兑现！为封堵这种作弊路径，算法会创建一个 Büchi 接受集 $F_{\psi_1 U \psi_2}$，其中只包含**要么**不需要满足 $\psi_1 \, U \, \psi_2$、**要么**在该步已经满足了 $\psi_2$ 的状态——从而迫使任何接受环都必须无穷次兑现所有 `Until` 承诺 [38]！

---

## 2. 逐步实战：为 $\neg(\Box\Diamond p) \equiv \Diamond\Box\neg p$ 构建 NBA

假设我们要验证往复性性质 $\varphi = \Box \Diamond p$（*“总是最终出现 $p$”*，即“$p$ 无穷次发生”）。
1. **对公式取反：**
   $$\neg\varphi = \neg(\Box \Diamond p) \equiv \Diamond \Box \neg p$$
   **自然语言读法：** *“从未来的某一时刻起，$p$ 永远不再为真。”*
2. **构造 NBA $\mathcal{A}_{\Diamond\Box\neg p}$：**
   * 字母表：$\Sigma = 2^{\{p\}} = \{ \emptyset, \{p\} \}$（其中 $\emptyset$ 表示 $\neg p$，$\{p\}$ 表示 $p$）。
   * 状态集：$Q = \{q_0, q_1\}$，初始状态 $Q_0 = \{q_0\}$，接受状态集 $F = \{q_1\}$（通常用双圈表示）。
   * 迁移：
     * $q_0 \xrightarrow{\top} q_0$（接受任意字符 `{p}` 或 `∅`）：*“我仍处于 $\neg p$ 稳定之前的初始阶段；先留在 $q_0$ 等待。”*
     * $q_0 \xrightarrow{\neg p} q_1$（仅在 `∅` 下触发）：*“非确定性地猜测 $\Box\neg p$ **从现在**开始！跳转至 $q_1$。”*
     * $q_1 \xrightarrow{\neg p} q_1$（仅在 `∅` 下触发）：*“只要 $p$ 一直为假，就留在 $q_1 \in F$。一旦 $p$ 出现，此路即死（无后继）！”*

```mermaid
flowchart LR
    INIT((" ")) --> Q0(("q0"))
    Q0 -->|"任意 (p 或 ¬p)"| Q0
    Q0 -->|"¬p"| Q1((("q1 ∈ F")))
    Q1 -->|"¬p"| Q1
```

**为什么 $q_0$ 的非确定性是必需的？** 如果一条字以 $\neg p$ 开头，自动机仅仅看第一步，无法判断这个 $\neg p$ 是否已经是永久 $\Box\neg p$ 的起点，还是后面还会再出现 $p$！因此 $q_0$ 在读入 $\neg p$ 时必须拥有两种选择：留在 $q_0$ 或冒险跳入 $q_1$。事实上，没有任何*确定性* Büchi 自动机（DBA）能够识别 $\Diamond\Box\neg p$ [38]！

---

## 3. 逐步实战：同步乘积 $TS \otimes \mathcal{A}_{\neg\varphi}$ 与 *Lasso* 检测

现在我们在一个具体的 3 状态系统上手工执行整个算法！

### 第 1 步：定义 3 状态 $TS$
考虑 $TS$，其中 $S = \{s_0, s_1, s_2\}$，初始状态 $I = \{s_0\}$，原子命题 $AP = \{p\}$：
* 标注：$L(s_0) = \{p\}$（$p$ 成立），$L(s_1) = \emptyset$（$\neg p$ 成立），$L(s_2) = \emptyset$（$\neg p$ 成立）。
* $TS$ 的迁移：$s_0 \to s_1$，$s_1 \to s_0$，$s_1 \to s_2$，以及 $s_2 \to s_2$。

直觉上，$TS \models \Box\Diamond p$ 为真吗？**不是！** 因为尽管存在 $p$ 无穷次发生的合法路径 $(s_0 s_1)^\omega$，但还存在另一条坏路径 $s_0 \to s_1 \to s_2 \to s_2 \to \dots$，在这条路径上 $p$ 再也不会出现！

### 第 2 步：同步乘积 $TS \otimes \mathcal{A}$ 的形式化规则
采用 Baier & Katoen 的标准约定 [38]（自动机迁移读取系统**进入**的目标状态的标注）：
* **乘积的初始状态：** 当 $s_0 \in I$ 且存在 $q_{\text{init}} \in Q_0$ 满足 $q_{\text{init}} \xrightarrow{L(s_0)} q$ 时，序偶 $\langle s_0, q \rangle$ 是初始状态。
  * 由于 $s_0 \in I$ 具有 $L(s_0) = \{p\}$ 且 $Q_0 = \{q_0\}$，从 $q_0$ 出发唯一能接受 $\{p\}$ 的迁移是 $q_0 \xrightarrow{\top} q_0$。
  * 因此，乘积的唯一初始状态是 **`<s0, q0>`**。
* **乘积的迁移：** 若在 $TS$ 中有 $s \to s'$ **且**在 $\mathcal{A}$ 中有 $q \xrightarrow{L(s')} q'$，则有 $\langle s, q \rangle \to \langle s', q' \rangle$。
* **乘积的接受状态：** $F_\otimes = \{ \langle s, q \rangle \mid q \in F \} = \{ \langle s, q_1 \rangle \mid s \in S \}$。

### 第 3 步：可达乘积 $TS \otimes \mathcal{A}_{\Diamond\Box\neg p}$ 的完整迁移表

| 乘积状态 | 是否初始？ | 是否接受（$\in F_\otimes$）？ | 合法后继（$s \to s'$ 且 $q \xrightarrow{L(s')} q'$） | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| **`<s0, q0>`** | **是** | 否 | `<s1, q0>`, `<s1, q1>` | `s1` 满足 $\neg p$，故 `q0` 可留在 `q0` 或押注跳至 `q1` |
| **`<s1, q0>`** | 否 | 否 | `<s0, q0>`, `<s2, q0>`, `<s2, q1>` | `s0`（$p$）只能维持 `q0`；`s2`（$\neg p$）可去 `q0` 或 `q1` |
| **`<s1, q1>`** | 否 | **是（$q_1 \in F$）** | `<s2, q1>` *（通往 `s0` 的分支死掉！）* | `q1` 要求 $\neg p$；`s0` 含 $p$，故不存在 `<s1, q1> -> <s0, ...>`！ |
| **`<s2, q0>`** | 否 | 否 | `<s2, q0>`, `<s2, q1>` | `s2`（$\neg p$）困在 `s2` 中 |
| **`<s2, q1>`** | 否 | **是（$q_1 \in F$）** | **`<s2, q1>`** | **接受自环！** |

### 第 4 步：逐步推演嵌套深度优先搜索（NDFS）
NDFS 算法如何在不枚举无穷路径的情况下自动发现这个接受环 [38]？请跟踪标记颜色（`blue` = 第一趟 DFS 已访问，`red` = 第二趟 DFS 已访问）与活动栈的变化：

| 阶段 | NDFS 动作 | 蓝色活动栈 | 是否触发接受状态？ | 结果 |
| :--- | :--- | :--- | :--- | :--- |
| **1** | 访问 `<s0, q0>`（`blue`），然后进入 `<s1, q0>`（`blue`） | `[<s0,q0>, <s1,q0>]` | 否 | 看到 `<s0,q0>` 已是 `blue`（跳过），转入 `<s2, q0>` |
| **2** | 访问 `<s2, q0>`（`blue`），继续进入 `<s2, q1>`（`blue`） | `[..., <s2,q0>, <s2,q1>]` | — | `<s2, q1>` 仅有后继 `<s2, q1>`（已标 `blue` 且在栈中！） |
| **3** | **后序回溯关闭 `<s2, q1>`！** 因 `<s2, q1>` $\in F_\otimes$，从 `<s2, q1>` 启动**红色 DFS** | `[..., <s2,q0>]` | **是（`<s2, q1>` $\in F_\otimes$）！** | 红色 DFS 探索 `<s2, q1> -> <s2, q1>` 并重新遇到起点 `<s2, q1>`！ |
| **4** | **确认找到接受环！** | — | — | 立即停止并重建 **lasso**：`s0 -> s1 -> (s2)^ω` |

* **返回的反例（*Lasso*）：**
  * **有限前缀：** `s0` $\to$ `s1` $\to$ `s2`
  * **无穷环：** `(` `s2` $)^\omega$
  * 违例轨迹：$\{p\}, \emptyset, \emptyset, \emptyset, \dots \models \Diamond\Box\neg p$，证明了 $TS \not\models \Box\Diamond p$！

### 3.1 第二个实战例子：$\neg\Box(\text{req} \to \Diamond\text{ack})$ 的 NBA
在实验中，你还需要构建“保证响应”性质取反后的 NBA：
$$\neg\Box(\text{req} \to \Diamond\text{ack}) \equiv \Diamond(\text{req} \land \Box\neg\text{ack})$$
* **自然语言读法：** *“在某一时刻发生了 `req`，并且从那个确切状态起，`ack` 永远不再发生！”*
* **2 状态 NBA：** $Q = \{q_0, q_1\}$，$Q_0 = \{q_0\}$，$F = \{q_1\}$：
  * $q_0 \xrightarrow{\top} q_0$（等待那个将得不到响应的 `req`）。
  * $q_0 \xrightarrow{\text{req} \land \neg\text{ack}} q_1$（`req` 发生且该步未发生 `ack`——触发错误模式！）。
  * $q_1 \xrightarrow{\neg\text{ack}} q_1$（只要 `ack` 一直不出现，就保持在接受状态 $q_1 \in F$！注意：如果 `req` 与 `ack` 在同一状态同时发生，边 $q_0 \to q_1$ 不会触发，因为 `req -> <>ack` 在当步就已满足！）。

---

## 4. 对比：NDFS vs. Tarjan 算法（SCC）

| 对比维度 | 嵌套深度优先搜索（NDFS） | Tarjan（强连通分量） |
| :--- | :--- | :--- |
| **每状态额外内存** | 仅 2 比特（`blue`, `red`）[38] | 需要两个整数（`index`, `lowlink`）+ SCC 栈 |
| ***On-the-Fly* 按需执行** | 极佳：按需动态构建状态并在首个 *lasso* 处即刻停止（**SPIN** 的基石）[1, 38] | 同样支持 *on-the-fly*，尤其适合 GNBA |
| **多重公平性（$F_1, \dots, F_k$）** | 需要引入循环计数器，使状态数乘以 $k$ | 直接检查非平凡 SCC 是否与所有 $F_i$ 相交！ |

---

## 5. 关键陷阱

1. **LTL 公式规模爆炸（$2^{O(|\varphi|)}$）：** NBA $\mathcal{A}_{\neg\varphi}$ 的大小可能随公式中算子的数量呈指数级增长 [38]。把 20 条公平性约束硬塞进 LTL 公式里，而不使用验证器原生的公平性机制，往往在搜索开始前就把翻译器撑爆了！
2. **混用乘积的标注约定：** 在 Baier & Katoen 的约定中 [38]，$\mathcal{A}$ 在进入目标状态时读取 $L(s')$；而在 SPIN 的 *never claims* 中，它在源状态读取 $L(s)$。混用这两种约定会导致 `X`（*Next*）算子偏移一步！
3. **误以为乘积图中的每个环都是缺陷：** 在上面的例子中也存在环 `<s0, q0>` $\to$ `<s1, q0>` $\to$ `<s0, q0>`，但它**不经过**任何满足 $q_1 \in F$ 的状态。这个环恰好代表一条**不违反** $\Box\Diamond p$ 的正常执行（`(s0 s1)^ω`）！

---

## 6. 实验指导（第 14 周 — 第二部分）

在纸上（可选用 Python）完成关卡 07 的最终交付物 [8, 38]：

1. **构建 NBA：**
   * 逐步复现 NBA $\mathcal{A}_{\Diamond\Box\neg p}$，并独立构造“保证响应”取反公式 $\neg \Box(\text{req} \to \Diamond \text{ack}) \equiv \Diamond(\text{req} \land \Box \neg \text{ack})$ 的 NBA。
2. **同步乘积与 NDFS 追踪：**
   * 采用 Baier & Katoen 约定重新计算同步乘积 $TS \otimes \mathcal{A}_{\Diamond\Box\neg p}$ 的迁移表，并逐步追踪 NDFS 蓝色与红色搜索栈，直到输出 *lasso* $s_0 \to s_1 \to (s_2)^\omega$ [38]。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[8]** GR(1) synthesis for LTL specification patterns - SciSpace.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press（第 4 章：*Regular Properties* 与第 5 章：*Linear Temporal Logic*）。

---

## 导航

* **顶部：** [返回关卡 07 目录](./README.md)
* **上一节：** [03 — 时序逻辑 LTL、CTL 与 CTL*](./03-ltl-and-ctl-temporal-logics.md)
* **下一关卡：** [关卡 08：显式状态模型检测（TLA+ 与 SPIN） →](../stage-08/README.md)
