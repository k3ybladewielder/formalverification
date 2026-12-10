# 02 — 有界模型检测（BMC）与 k-归纳法

[返回关卡 09 目录](./README.md) | [上一节：01 — 规范 ROBDD 与符号化 CTL 检测](./01-robdds-and-symbolic-ctl.md) | [下一节：03 — 源码级 BMC：CBMC、JBMC 与 Kani](./03-cbmc-jbmc-and-kani.md)

---

尽管 ROBDD 在数字控制器领域取得了巨大成功，但到了 20 世纪 90 年代末期，人们清楚地认识到它在面对算术电路（乘法器、宽位比较器、哈希函数）时会彻底失效——无论采用何种变量排序，BDD 规模都会呈指数爆炸。与此同时，现代 **SAT** 求解器（CDCL）与 **SMT** 求解器（如 Z3）已经能够在数秒内求解包含数十万个变量的公式。

1999 年，Armin Biere、Alessandro Cimatti、Edmund Clarke 与 Yunshan Zhu 提出了一个极其务实的范式转向：**有界模型检测（Bounded Model Checking, BMC）** [5, 38]。BMC 不再试图一口气构建通往无穷远的所有可达状态，而是向 SAT/SMT 求解器提出一个高度聚焦的问题：*“将系统从初始状态起展开恰好 $k$ 步，是否存在一条破坏性质的执行？”* 而为了重新获得**针对无穷多步证明安全性**的能力，我们将 BMC 与 **$k$-归纳法（$k$-Induction）** 结合起来 [5, 38]。

---

## 核心概念与术语

### 1. 有界验证（*Bounded*）
* **展开至深度 $k$（*Unrolling*）：** 创建 $k+1$ 份独立的状态变量拷贝——$s_0, s_1, s_2, \dots, s_k$——并通过迁移关系 $T(s_i, s_{i+1})$ 逐拍串联起来 [38]。
* **BMC 公式（$\Phi_k$）：** 一条完全不含时序算子的单一逻辑公式，其可满足性（SAT）精确等价于*“存在一条长度不超过 $k$ 步的反例”* [38]。
* **有界不完备性：** 若 $\Phi_k$ 为 **SAT**，求解器会直接给出 $s_0, \dots, s_k$ 的精确赋值，缺陷 **100% 真实存在**。但若 $\Phi_k$ 为 **UNSAT**，我们仅证明了*前 $k$ 步内没有错误*——在第 $k+1$ 步才触发的缺陷依然可能存在！[1, 38]

### 2. 从缺陷猎杀走向无界证明
* **完备性阈值（*Completeness Threshold*, $\mathcal{CT}$）：** 一个临界数字 $M$（例如有限图的**递推直径**——即不重复状态的最长简单路径长度），只要直至 $k = \mathcal{CT}$ 都未发现故障，那么在任何深度下都不存在故障 [38]。（但在实际中，计算精确的 $\mathcal{CT}$ 往往和验证整个系统一样困难！）
* **$k$-归纳法（*$k$-Induction*，Sheeran et al., 2000）：** 将 BMC 转化为面向**所有**步数（$t \ge 0$）完备证明的实用技术：把证明拆分为一个**基础步（Base Case）**（$k$ 步 BMC）和一个跨任意 $k$ 步的**归纳步（Inductive Step）** [5, 38]。
* **归纳反例（CTI — *Counterexample to Induction*）：** 一个本身不可达的状态，它能在连续 $k$ 步内满足性质 $P$ 却在下一步违反 $P$，从而导致即便真实系统完全安全、归纳步仍会失败！
* **简单路径约束（*Simple Path Constraint*）：** 额外施加限制，要求 $s_0, s_1, \dots, s_k$ 彼此互不相同（$s_i \neq s_j$），防止不可达环路在有限系统中欺骗 $k$-归纳法 [38]。

---

## 1. 数学形式化与 $k = 0, 1, 2$ 的显式展开

给定由初始谓词 $I(s)$、迁移关系 $T(s, s')$ 与目标安全不变式 $P(s)$ 描述的系统，深度为 $k$ 的 BMC 公式为 [38]：

$$\Phi_k \triangleq I(s_0) \;\land\; \left(\bigwedge_{i=0}^{k-1} T(s_i, s_{i+1})\right) \;\land\; \left(\bigvee_{i=0}^{k} \neg P(s_i)\right)$$

**自然语言读法：** *“系统从合法初始状态 $s_0$ 出发，连续走过 $k$ 步合法迁移（$s_0 \to s_1 \to \dots \to s_k$），**并且**在这些状态中的至少一个（$s_0$ 或 $s_1$ 或 $\dots$ 或 $s_k$）上性质 $P$ 不成立（$\neg P$）。”*

### 1.1 逐步实战示例：$\Phi_0, \Phi_1, \Phi_2$

考虑一个 2 比特计数器（$x \in \{0, 1, 2, 3\}$），其中：
* 初始状态：$I(x) \triangleq (x = 0)$
* 迁移关系（带缺陷的递增）：$T(x, x') \triangleq \big(x < 2 \to x' = x + 1\big) \land \big(x = 2 \to x' = 3\big) \land \big(x = 3 \to x' = 3\big)$（或简单记为 $x' = (x + 1) \bmod 4$）
* 期望性质：$P(x) \triangleq (x \neq 2)$，即 $\neg P(x) \triangleq (x = 2)$。

我们显式展开 $k = 0, 1, 2$ 的 $\Phi_k$：

1. **当 $k = 0$（0 步——仅检查初始状态）：**
   $$\Phi_0 \equiv I(x_0) \land \neg P(x_0) \equiv (x_0 = 0) \land (x_0 = 2)$$
   * SAT/SMT 结果：**UNSAT**！（$x_0$ 不可能同时等于 `0` 和 `2`。）

2. **当 $k = 1$（1 步）：**
   $$\Phi_1 \equiv I(x_0) \land T(x_0, x_1) \land \big(\neg P(x_0) \lor \neg P(x_1)\big)$$
   代入 $T(x_0, x_1) \equiv (x_1 = (x_0 + 1) \bmod 4)$：
   $$\Phi_1 \equiv (x_0 = 0) \land (x_1 = 1) \land (x_0 = 2 \lor x_1 = 2)$$
   * SAT/SMT 结果：**UNSAT**！（1 步内只能到达 $x_1 = 1 \neq 2$。）

3. **当 $k = 2$（2 步）：**
   $$\Phi_2 \equiv I(x_0) \land T(x_0, x_1) \land T(x_1, x_2) \land \big(\neg P(x_0) \lor \neg P(x_1) \lor \neg P(x_2)\big)$$
   代入：$x_0 = 0 \implies x_1 = 1 \implies x_2 = 2$，恰好满足 $\neg P(x_2)$！
   * SAT/SMT 结果：**SAT！** 求解器返回具体赋值 **`x_0 = 0, x_1 = 1, x_2 = 2`**，这正是**最短反例**（长度为 2）！[38]

### 1.2 BMC 如何利用 *Loop-Back* 编码 *Liveness*（LTL）
如果我们想用 BMC 检验像 $\Box\Diamond p$ 这样的无穷性质（即搜寻一条违反它的、满足 $\Diamond\Box\neg p$ 的 *lasso*）该怎么办？只需额外要求最后一个状态 $s_k$ 回到某个先前的状态 $s_l$（$0 \le l \le k$）：

$$\text{Loop}_k \triangleq \bigvee_{l=0}^{k} (s_k = s_l)$$

例如当 $k = 3$ 时，我们寻找路径 $s_0 \to s_1 \to s_2 \to s_3$ 使得 $s_3 = s_1$（从而闭合环路 $s_1 \to s_2 \to s_1 \to \dots$），且环内**所有**状态（$s_1, s_2$）都满足 $\neg p$。如果 Z3 判定该公式为 SAT，求解器就会直接交出精确的 *lasso* $s_0 \to (s_1 \to s_2)^\omega$ [38]！

### 1.3 可运行的 Python 原型（`z3-solver`）
看看整套 BMC（$\Phi_k$）与 $k$-归纳法（$\text{Step}_k$）公式如何在 Z3 中浓缩为 20 行 Python 代码：

```python
from z3 import Int, And, Or, Not, Solver, sat

def trans(x, x_next):
    # Contador seguro 0 -> 1 -> 2 -> 0, mais componente inalcançável 4 -> 5 -> 6 -> 7
    return Or(
        And(x == 0, x_next == 1), And(x == 1, x_next == 2), And(x == 2, x_next == 0),
        And(x == 4, x_next == 5), And(x == 5, x_next == 6), And(x == 6, x_next == 7),
        And(x == 7, x_next == 7),
    )

def prop(x):
    return x != 7

# Indução-k com caminhos simples para k = 1..5
for k in range(1, 6):
    s = Solver()
    xs = [Int(f"x_{i}") for i in range(k + 1)]
    for x in xs:
        s.add(x >= 0, x <= 7)
    for i in range(k):
        s.add(prop(xs[i]), trans(xs[i], xs[i + 1]))
    # Restrição de caminhos simples (todos os estados distintos!)
    for i in range(k + 1):
        for j in range(i + 1, k + 1):
            s.add(xs[i] != xs[j])
    s.add(Not(prop(xs[k])))
    print(f"Step_{k}:", "SAT (CTI)" if s.check() == sat else "UNSAT (PROVADO!)")
```
运行该脚本时，你会看到 `Step_1`、`Step_2` 与 `Step_3` 均返回 `SAT (CTI)`（对应 `4->5->6->7`），而恰好在 **`Step_4`** 返回 **`UNSAT (PROVADO!)`**，从而证明 `x != 7` 对无穷多步均成立！

---

## 2. $k$-归纳法：如何无步数上限地证明安全性

现在假设上例中的计数器修正为仅计数 **`0 -> 1 -> 2 -> 0`**（在 2 比特状态机的迁移表中虽然存在 `3 -> 3` 的迁移，但状态 `3` 从 `0` 出发永远不可达——让我们选用一个更加直观清晰的例子！）。

考虑具有如下定义的 2 比特状态机（$x \in \{0, 1, 2, 3\}$）：
* 初始状态：$I(x) \triangleq (x = 0)$
* 迁移关系：`0 -> 1`，`1 -> 0`，`2 -> 3`，`3 -> 3`（请注意：连通分量 `{2, 3}` 从 `0` 出发完全**不可达**！）。
* 待证不变式：$P(x) \triangleq (x \neq 3)$。

就算我们把 BMC 跑到 $k = 100$，$\Phi_k$ 永远都是 **UNSAT**——但纯 BMC 永远无法保证第 $k = 101$ 步！让我们应用 **$k$-归纳法** [5, 38]：

```mermaid
flowchart TD
    START["不变式 P, 系统 (I, T), 从 k = 1 开始"] --> BASE["1. 基础步 (BMC): I(s0) ∧ T(s0..sk-1) ∧ ¬(P(s0) ∧ ... ∧ P(sk-1))"]
    BASE -->|"SAT"| BUG["发现真实反例!"]
    BASE -->|"UNSAT"| STEP["2. 归纳步: (∧ P(si) ∧ T(si,si+1)) ∧ SimplePaths ∧ ¬P(sk)"]
    STEP -->|"UNSAT"| PROVED["证明完成: 对所有 t >= 0, P 均成立!"]
    STEP -->|"SAT (发现 CTI!)"| INC["递增 k <- k + 1 (或加强不变式 P)"]
```

### 2.1 为何 $k = 1$ 在未加强不变式时会失败（CTI 逐步拆解！）

在 $k = 1$ 时，我们检验两条公式：
1. **基础步（$\text{Base}_1$）：** $I(x_0) \land \neg P(x_0) \equiv (x_0 = 0) \land (x_0 = 3) \implies$ **UNSAT**（通过！）。
2. **归纳步（$\text{Step}_1$）：** *“从**任意**满足 $P(x_0)$ 的状态 $x_0$ 出发（不要求满足 $I(x_0)$！），能否走 1 步到达 $x_1$ 并破坏 $P(x_1)$？”*
   $$\text{Step}_1 \equiv P(x_0) \land T(x_0, x_1) \land \neg P(x_1) \equiv (x_0 \neq 3) \land T(x_0, x_1) \land (x_1 = 3)$$
   * **SMT 求解器回答什么？** **SAT！** 它选出了 **`x_0 = 2`** 与 **`x_1 = 3`**！
   * 仔细看：`x_0 = 2` 满足 $P(2)$（$2 \neq 3$），存在合法迁移 `2 -> 3`，且 `x_1 = 3` 违反了 $P(3)$！因此 `x_0 = 2` 就是一个**归纳反例（CTI）**！它**并不是**系统的真实缺陷（因为 `2` 从 `0` 出发不可达），但 $k=1$ 的归纳步并不知情！

### 2.2 如何解决 $k$-归纳法的失败？

有三条经典途径：
1. **结合简单路径约束（*Simple Paths*）增大 $k$：**
   * 我们在此例中尝试 **$k = 2$**！现在要求连续 2 步中 $P$ 在 $x_0$ 与 $x_1$ 上均成立，所有状态 $x_0, x_1, x_2$ 互不相同（$x_0 \neq x_1 \land x_0 \neq x_2 \land x_1 \neq x_2$），且 $x_2 = 3$。
   * 哪些状态能到达 `3`？只有 `2 -> 3` 或 `3 -> 3`。由于 $P(x_1)$ 禁止了 $x_1 = 3$，必须有 $x_1 = 2$。然而**没有任何**不同于 `2` 和 `3` 的状态能迁移到 `2`！因此不存在合法的 $x_0$ 能前往 $x_1 = 2$！
   * $\text{Step}_2$ 的结果：**UNSAT！** 性质 $P(x) \triangleq (x \neq 3)$ 在无穷多步上获得 **100% 证明**！
2. **手工加强不变式：** 如果我们不直接证明偏弱的 $x \neq 3$，而是把它加强为 $P'(x) \triangleq (x = 0 \lor x = 1)$（这是一个**归纳不变式**！），那么在 $k = 1$ 时就能直接成功，因为无论 `2` 还是 `3` 都不满足 $P'(x_0)$！
3. **IC3 / PDR（自动加强不变式）：** 在更大型的系统中，把 $k$ 增大到最长简单路径可能会发生爆炸；**IC3/PDR** 算法（见模块 01）能够自动发现类似 `x != 2` 的引理来阻塞 CTI，从而将归纳深度保持在 $k = 1$ [1]。

---

## 3. 对比：BDD vs. BMC vs. $k$-归纳法 / IC3

| 维度 | BDD（NuSMV） | 纯 BMC（SAT/SMT） | $k$-归纳法 / IC3 |
| :--- | :--- | :--- | :--- |
| **核心优势** | 针对控制模型提供完备 CTL 与 *liveness* 证明 [38] | 即便含算术逻辑也能超高速捕获深层缺陷 [5, 38] | 无需 BDD 即可提供无穷深度的完备 *safety* 证明 [1, 5] |
| **主要短板** | 对变量序敏感；在乘法器上爆炸 [38] | 仅验证至第 $k$ 步（单独使用不完备！）[1, 38] | 未加强不变式时，$k$-归纳可能需要极大的 $k$ |
| **代表工具** | NuSMV、nuXmv | CBMC、JBMC、Kani、Apalache [5] | SymbiYosys、nuXmv（`ic3`）[1, 5] |

---

## 4. 关键陷阱

1. **在没有完备性阈值的情况下看到 BMC 返回 UNSAT 就宣布“代码安全”：** `BMC UNSAT at k=15` **并不是**无缺陷证明——它仅意味着前 15 步内没有故障 [1, 38]。唯有当 $k \ge \mathcal{CT}$ 或通过归纳步时才构成完备证明！
2. **遗漏简单路径约束（$\bigwedge_{i<j} s_i \neq s_j$）：** 试想在上例中不可达状态 `2` 除了 `2 -> 3` 外还有一条自环 `2 -> 2`。如果没有简单路径约束，求解器就可以对*任意* $k = 1, 2, 3, \dots, 1000$ 不断重复 `2 -> 2 -> ... -> 2 -> 3`，导致即便只有 4 个状态的系统，$k$-归纳法也**永远无法终止**！
3. **混淆模型的 $k$ 步与高层调用次数：** 如果一个分布式算法光交换一条消息就需要 5 个内部步骤，那么 $k=10$ 实际上只覆盖了 2 条消息！

---

## 5. 实验指导（第 18 周 — 第一部分）

直接使用 Python 与 `z3-solver` 动手实验 [5, 38]：

1. **在 Z3 中实现 BMC（$\Phi_0, \Phi_1, \Phi_2$）原型：**
   * 建模计数器 `0 -> 1 -> 2 -> 0` 以及不可达分量 `4 -> 5 -> 6 -> 7`（3 比特，$x \in 0..7$），目标性质 $P(x) \triangleq (x \neq 7)$。
   * 在 Z3 中运行 $k = 0, 1, \dots, 6$ 的 BMC 循环，确认 $\Phi_k$ 始终为 UNSAT。
2. **在 $k$-归纳法中测试 CTI 与简单路径约束：**
   * 在 Z3 中实现**不带** $x_i \neq x_j$ 的 $\text{Step}_k$（并在不可达子图中加入 `4 -> 4`），观察 CTI 如何无限重复状态 `4`。
   * 启用简单路径约束（对所有 $i < j$ 添加 $x_i \neq x_j$），确认精确在 $k = 4$ 时 $\text{Step}_k$ 变为 **UNSAT**，从而永久证明 $x \neq 7$！

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[5]** hohieuai/awesome-formal-verification - GitHub.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press（第 6 章 — *Bounded Model Checking*）。

---

## 导航

* **顶部：** [返回关卡 09 目录](./README.md)
* **上一节：** [01 — 规范 ROBDD 与符号化 CTL 检测（NuSMV/nuXmv）](./01-robdds-and-symbolic-ctl.md)
* **下一节：** [03 — 源码级 BMC：CBMC、JBMC 与 Kani](./03-cbmc-jbmc-and-kani.md)
