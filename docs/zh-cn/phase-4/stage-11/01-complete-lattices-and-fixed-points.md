# 01 — 完备格、不动点定理与收集语义

[关卡 11 索引](./README.md) | [下一篇：02 — 伽罗瓦连接与 Soundness 基本定理](./02-galois-connections-and-soundness.md)

---

设想你收到一个仅有 `int a, b` 两个参数的 C 函数，需要保证它**绝不会**除以零或越界访问数组。为什么编译器或静态分析器不能直接“针对所有输入运行一遍程序”并观察结果呢？

这里有三个直接原因：
1. **组合爆炸：** 哪怕只是两个 32 位 `int` 变量，也有 $2^{32} \times 2^{32} = 2^{64} \approx 1.84 \times 10^{19}$ 个输入组合。即便每秒运行 10 亿次测试，测完这一个平凡函数也需要 **584 年以上**！
2. **潜在无限的输入与循环：** 如果程序读取网络数据流、连续传感器，或者包含 `while (cond())`，可能的执行路径数量就是无限的。
3. **单次执行每次只走一条路径：** 使用 `a = 5, b = 2` 运行程序只验证了单个数据点；它无法说明 `a = -1, b = 0` 会发生什么。

**抽象解释（Abstract Interpretation）**[3, 43] 的核心思想，是将问题从*“这次具体执行会发生什么？”*替换为*“当我们在**值的抽象集合**上执行程序时会发生什么？”*。分析器不再计算 `x = 2 + 3 = 5`，而是计算诸如 `x ∈ (>0) + (>0) = (>0)` 或 `x ∈ [1, 5] + [2, 10] = [3, 15]`，从而将**无穷多个具体值浓缩为一个有限表示**。为了使这种基于集合的推理毫无矛盾，并在面对分支（`if/else`）与循环（`while`）时总能给出良定义的答案，我们需要精确的数学结构：**完备格（Complete Lattice）**与**不动点定理（Fixed-Point Theorems）**[1, 3, 43]。

---

## 核心概念与术语

### 1. 序关系、哈斯图与格

* **偏序关系（$\sqsubseteq$）与偏序集（*Poset*, $(L, \sqsubseteq)$）：**
  集合 $L$ 上的一个二元关系 $\sqsubseteq$，用于比较元素之间的“精度”或“包含关系”[3, 43]。
  * **通俗读法：** $x \sqsubseteq y$ 读作*“$x$ 包含于 $y$”*或*“$x$ 至少与 $y$ 一样精确（约束更紧）”*（即*“$y$ 过近似 $x$”*）。
  * 要成为偏序关系，$\sqsubseteq$ 必须满足三条公理：
    1. **自反性：** $\forall x \in L.\; x \sqsubseteq x$（*“任何元素都包含于其自身”*；如 $[2, 5] \sqsubseteq [2, 5]$）。
    2. **反对称性：** $\forall x, y \in L.\; (x \sqsubseteq y \land y \sqsubseteq x) \implies x = y$（*“若 $x$ 包含于 $y$ 且 $y$ 包含于 $x$，则二者相等”*）。
    3. **传递性：** $\forall x, y, z \in L.\; (x \sqsubseteq y \land y \sqsubseteq z) \implies x \sqsubseteq z$（*“若 $[2,3] \sqsubseteq [1,4]$ 且 $[1,4] \sqsubseteq [0,10]$，则 $[2,3] \sqsubseteq [0,10]$”*）。
  * 之所以称为*偏*序，是因为并非所有元素对都可比较：例如 $[1, 3]$ 与 $[2, 5]$ 之间不存在 $\sqsubseteq$ 关系（谁也不包含谁）。

* **哈斯图（Hasse Diagram）：** 一种表示有限偏序集的图形，将较小的元素放在下方、较大的元素放在上方，并且仅在直接相邻的元素之间连线（省去自反边和传递边以保持图形简洁）。

* **上界与上确界（*Join*, $\sqcup$）：**
  给定子集 $S \subseteq L$，若 $\forall s \in S.\; s \sqsubseteq u$（*“覆盖 $S$ 中的所有元素”*），则称 $u \in L$ 为 $S$ 的**上界**。**上确界**（最小上界，记作 $\bigsqcup S$，二元形式记作 $x \sqcup y$）是**最小**（最精确）的那个上界。
  * **通俗读法：** $x \sqcup y$ 读作*“$x$ join $y$”*——它是同时覆盖 $x$ 与 $y$ 的**最精确合并**（用于 `if/else` 两条路径重新汇合之时）。
  * **直接数值示例：** 在整数区间中，$[1, 3] \sqcup [5, 7] = [1, 7]$（注意 $[0, 10]$ 也覆盖了二者，但 $[1, 7]$ 才是*最小*上界）。

* **下界与下确界（*Meet*, $\sqcap$）：**
  给定 $S \subseteq L$，若 $\forall s \in S.\; l \sqsubseteq s$，则称 $l \in L$ 为**下界**。**下确界**（最大下界，记作 $\bigsqcap S$，二元形式记作 $x \sqcap y$）是**最大**的那个下界。
  * **通俗读法：** $x \sqcap y$ 读作*“$x$ meet $y$”*——它是 $x$ 与 $y$ 约束的**交集 / 组合过滤**（用于根据布尔守卫如 `if (x < 5)` 过滤状态）。
  * **直接数值示例：** $[0, 10] \sqcap [4, 20] = [4, 10]$；而 $[0, 3] \sqcap [5, 10] = \bot$（没有公共数字）。

* **Bottom（$\bot$）与 Top（$\top$）：**
  * **$\bot$（*Bottom* / 最小元）：** 代表具体状态的空集（$\emptyset$）——即**不可达代码**或逻辑矛盾（如在 `if (x > 5 && x < 2)` 之后）。对所有 $x \in L$ 均有 $\bot \sqsubseteq x$。
  * **$\top$（*Top* / 最大元）：** 代表全集（$\Sigma$）——即**完全没有约束信息**（“变量可以取*任何可能值*”）。对所有 $x \in L$ 均有 $x \sqsubseteq \top$。

* **完备格（Complete Lattice，$(L, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$）：**
  一个偏序集，其中**任意**子集 $S \subseteq L$（无论有限还是无限，包括 $S = \emptyset$ 与 $S = L$）在 $L$ 内都存在上确界 $\bigsqcup S$ 与下确界 $\bigsqcap S$ [3, 43]。特别地，任何完备格都自动拥有 $\bot = \bigsqcup \emptyset = \bigsqcap L$ 与 $\top = \bigsqcap \emptyset = \bigsqcup L$。

* **升链条件（ACC）：**
  如果一个格中任意递增链 $x_0 \sqsubseteq x_1 \sqsubseteq x_2 \sqsubseteq \dots$ 都在有限步后停止增长（$\exists k.\; x_k = x_{k+1} = \dots$），则称该格满足 ACC。有限格必定满足 ACC；而整数区间格 $\mathbb{Z}$ **不满足** ACC（$[0,0] \sqsubset [0,1] \sqsubset [0,2] \sqsubset \dots$ 会无限增长）。

### 2. 收集语义、单调性与不动点

* **具体状态（$\sigma \in \Sigma$）与控制流图（CFG）：**
  一个**具体状态** $\sigma : \text{Var} \to \mathbb{V}$ 是内存的瞬时快照（如 $\sigma = \{ x \mapsto 2, y \mapsto -5 \}$）。**CFG** 将程序表示为节点 $p_0, p_1, \dots, p_k$（程序点，或称 *locations* $\text{Loc}$），节点之间通过标注了指令（`x := x + 1`）或守卫条件（`assume(x < 3)`）的有向边相连。

* **具体收集语义（$\mathcal{C} = \mathcal{P}(\Sigma)$）：**
  不同于追踪单次执行，收集语义为 CFG 中的每个点 $p$ 关联从某个合法初始输入出发**在 $p$ 处所有可达具体状态的集合** [3, 43]。符号 $\mathcal{P}(\Sigma)$ 表示 $\Sigma$ 的所有子集构成的集合（按 $\subseteq$ 排序，且 $\sqcup = \cup$、$\sqcap = \cap$、$\bot = \emptyset$、$\top = \Sigma$）。

* **单调函数（$F : L \to L$）：**
  保持序关系的函数：
  $$\forall x, y \in L.\quad x \sqsubseteq y \implies F(x) \sqsubseteq F(y)$$
  * **通俗读法：** *“如果给指令 $F$ 输入更大（或更不精确）的集合，那么 $F$ 的输出也会更大（或更不精确）——绝不会变小！”*
  * **直接数值示例：** 对于 $F_{\text{+1}}(S) = \{ v + 1 \mid v \in S \}$，若 $S_1 = \{1, 2\} \subseteq S_2 = \{1, 2, 5\}$，则 $F_{\text{+1}}(S_1) = \{2, 3\} \subseteq \{2, 3, 6\} = F_{\text{+1}}(S_2)$。

* **Scott 连续性：**
  若 $F$ 保持递增链的上确界：$F\big(\bigsqcup_{n \ge 0} x_n\big) = \bigsqcup_{n \ge 0} F(x_n)$，则称 $F$ 是 Scott 连续的。对于确定性或有限非确定性普通程序指令在 $\mathcal{P}(\Sigma)$ 上的行为，这一性质总是成立。

* **前不动点、不动点与后不动点：**
  * **不动点：** $F(x) = x$（*“再执行一轮程序迭代不会发现任何新状态”*）。
  * **前不动点：** $x \sqsubseteq F(x)$（*“下一轮迭代仍会覆盖或扩张 $x$”*）。
  * **后不动点：** $F(x) \sqsubseteq x$（*“在 $x$ 上执行一轮迭代的结果依然落回 $x$ 内部”*——也就是说，**$x$ 是一个封闭的归纳不变式！**）[3, 43]。

---

## 1. 从零构造一个格：符号域（Sign Lattice）

为了走出纯抽象理论并亲眼看到一个格的结构，我们来为整型变量 $x \in \mathbb{Z}$ 构造**符号格** $S$。我们希望回答诸如*“这个变量可能为零吗？”*或*“这个变量一定非负吗？”*等简单问题。

我们从三个互不相交的基本符号开始：
* **`<0`**（严格为负：$\{\dots, -3, -2, -1\}$）
* **`=0`**（恰好为零：$\{0\}$）
* **`>0`**（严格为正：$\{1, 2, 3, \dots\}$）

问题在于：如果合并 `if/else` 的两条路径，其中一条分支上 $x$ 为 `<0`，另一条分支上 $x$ 为 `=0`，会发生什么？如果只有这三个标签，我们将被迫直接跳到 $\top$（“任意整数”），从而丢失 $x$ 绝不为正的信息！为了能够精确表示这三个原子块的组合，我们加入它们的部分并集以及空元素，形成 **8 个元素**：

$$S = \{\bot,\; <0,\; =0,\; >0,\; \le 0,\; \ge 0,\; \neq 0,\; \top\}$$

其中每个元素对应如下具体整数集合：
* $\bot \leftrightarrow \emptyset$（无值 / 不可达）
* `<0` $\leftrightarrow \{z \in \mathbb{Z} \mid z < 0\}$
* `=0` $\leftrightarrow \{0\}$
* `>0` $\leftrightarrow \{z \in \mathbb{Z} \mid z > 0\}$
* `<=0` $\leftrightarrow \{z \in \mathbb{Z} \mid z \le 0\} = (<0) \cup (=0)$
* `>=0` $\leftrightarrow \{z \in \mathbb{Z} \mid z \ge 0\} = (>0) \cup (=0)$
* `!=0` $\leftrightarrow \{z \in \mathbb{Z} \mid z \neq 0\} = (<0) \cup (>0)$
* $\top \leftrightarrow \mathbb{Z}$（全体整数）

### 符号格的哈斯图

偏序关系 $a \sqsubseteq b$ 的含义非常简单，就是 $a$ 所代表的集合包含于 $b$ 所代表的集合。自底（$\bot$）向上（$\top$）绘制，我们得到一个三维立方体（因为由 3 个原子 `{<0, =0, >0}` 可以组成 $2^3 = 8$ 个子集）：

```mermaid
flowchart BT
    Bot["bot (空集)"] --> Neg["<0"]
    Bot --> Zero["=0"]
    Bot --> Pos[" >0"]
    Neg --> Le0["<=0"]
    Zero --> Le0
    Zero --> Ge0[">=0"]
    Neg --> Ne0["!=0"]
    Pos --> Ne0
    Pos --> Ge0
    Le0 --> Top["top (任意整数 Z)"]
    Ne0 --> Top
    Ge0 --> Top
```

### 在哈斯图上计算 $\sqcup$（*Join*）与 $\sqcap$（*Meet*）

在哈斯图中，求 $x \sqcup y$ 意味着从 $x$ 和 $y$ 出发向上走，直到它们上方**第一个公共节点**；求 $x \sqcap y$ 意味着向下走，直到它们下方**第一个公共节点**：

* **$(<0) \sqcup (=0)$：** 从 `<0` 与 `=0` 向上走，第一个公共祖先是 **`<=0`**。
* **$(<0) \sqcup (>0)$：** `<0` 与 `>0` 上方的第一个公共祖先是 **`!=0`**。
* **$(<=0) \sqcup (>0)$：** 由于 `<=0` 已包含 `<0` 和 `=0`，再与 `>0` 合并便覆盖全体整数，上升至 **$\top$**。
* **$(<=0) \sqcap (>=0)$：** 从 `<=0` 与 `>=0` 向下走，下方最大的公共元素是 **`=0`**（唯一同时满足 $\le 0$ 与 $\ge 0$ 的数就是 $0$）。
* **$(<0) \sqcap (>0)$：** 从 `<0` 与 `>0` 向下走，除了 **$\bot$** 之外没有任何公共元素（矛盾：没有数能同时为负又为正）。

由于集合 $S$ 只有 8 个元素，且任意元素对（进而是任意子集）都存在 $\sqcup$ 与 $\sqcap$，$(S, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$ 是一个**完备格**，并平凡地满足 **ACC**（任何严格递增链最多只有 4 个台阶：$\bot \sqsubset (<0) \sqsubset (\le 0) \sqsubset \top$）[43]。

---

## 2. 从 CFG 程序到不动点方程

考虑一个由控制流图（CFG）表示的命令式程序，其节点为 $V = \{p_0, p_1, \dots, p_k\}$（$p_0$ 为入口），边由基本指令或守卫条件标记（`x := x + 1`、`assume(x < 3)`）。

在程序的单个点 $p$ 上，**具体收集语义**位于布尔完备格中：

$$(\mathcal{P}(\Sigma), \subseteq, \cup, \cap, \emptyset, \Sigma)$$

对于包含 $k+1$ 个程序点的整个程序，具体域为**逐点笛卡尔积** $C = (\text{Loc} \to \mathcal{P}(\Sigma)) \cong \mathcal{P}(\Sigma)^{k+1}$，我们通过逐点检查来比较两个状态映射：$X \sqsubseteq Y \iff \forall p \in \text{Loc}.\; X(p) \subseteq Y(p)$ [43]。

每条边 $e = (q \xrightarrow{op} p)$ 定义了一个具体转移算子 $\llbracket op \rrbracket : \mathcal{P}(\Sigma) \to \mathcal{P}(\Sigma)$：
* **赋值：** $\llbracket x := E \rrbracket(S) = \{ \sigma[x \mapsto \llbracket E \rrbracket\sigma] \mid \sigma \in S \}$。
  * **通俗读法：** *“对于 $S$ 中的每一个可能状态 $\sigma$，求表达式 $E$ 的值，并生成一个除变量 $x$ 已更新外其余均与 $\sigma$ 相同的新状态。”*
  * **直接数值示例：** 若 $S = \{\{x \mapsto 0\}, \{x \mapsto 1\}\}$，则 $\llbracket x := x + 1 \rrbracket(S) = \{\{x \mapsto 1\}, \{x \mapsto 2\}\}$。
* **条件守卫：** $\llbracket \text{assume}(B) \rrbracket(S) = \{ \sigma \in S \mid \llbracket B \rrbracket\sigma = \text{true} \}$。
  * **通俗读法：** *“仅保留 $S$ 中使布尔条件 $B$ 为真的状态；丢弃其余状态。”*
  * **直接数值示例：** 若 $S = \{\{x \mapsto 2\}, \{x \mapsto 3\}\}$，则 $\llbracket \text{assume}(x < 3) \rrbracket(S) = \{\{x \mapsto 2\}\}$。

汇集到达每个点 $p$ 的所有入边，精确的可达状态向量 $X \in C$ 必须满足联立方程组：

$$X(p_0) = \Sigma_{\text{init}} \cup \bigcup_{(q \xrightarrow{op} p_0) \in E} \llbracket op \rrbracket(X(q)) \qquad\text{且}\qquad X(p_j) = \bigcup_{(q \xrightarrow{op} p_j) \in E} \llbracket op \rrbracket(X(q)) \quad (j \neq 0)$$

* **通俗读法：** *“点 $p_j$ 处的可达状态，等于所有通过入边到达 $p_j$ 的状态经过各自边上指令转换后的并集。”*

将 CFG 的全部方程打包为一个全局算子 $F : C \to C$，在 $0, 1, 2, \dots$ 步内从 $\Sigma_{\text{init}}$ 出发的所有精确可达状态集合，正是 $X = F(X)$ 的最小解——即**最小不动点** $\text{lfp } F$ [3, 43]。

---

## 3. Knaster–Tarski 定理与 Kleene 定理

我们如何确定 $\text{lfp } F$ 总是存在，又该如何求出它？两个经典定理给出了答案 [3, 43]。

### 3.1 Knaster–Tarski 不动点定理（1928 / 1955）

设 $(L, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$ 为**完备格**，$F : L \to L$ 为**单调**函数。那么：
1. $F$ 的不动点集合 $\text{Fix}(F) = \{ x \in L \mid F(x) = x \}$ 非空。
2. **最小不动点**存在，且等于所有**后不动点**的下确界：

$$\text{lfp } F = \bigsqcap \{ x \in L \mid F(x) \sqsubseteq x \}$$

* **通俗读法：** *“如果你收集所有在程序一步执行下保持封闭的候选解 $x$（$F(x) \sqsubseteq x$，即对 $x$ 运行一步程序不会产生 $x$ 之外的状态），那么它们全体之交（下确界）恰好就是最小解 $\text{lfp } F$。”*
* **直接数值示例：** 在格 $(L = \{0, 1, 2, 3, 4\}, \le)$ 上，设 $F(x) = \max(1, x)$（当 $x < 3$ 时）且 $F(x) = x$（当 $x \ge 3$ 时，该函数单调！）。后不动点（$F(x) \le x$）为 $\{1, 2, 3, 4\}$，因为 $F(0)=1 \not\le 0$，但 $F(1)=1 \le 1$，$F(2)=2 \le 2$ 等。$\{1, 2, 3, 4\}$ 的下确界（最小值）为 $1$，因此 $\text{lfp } F = 1$。

> [!NOTE]
> **为何 Knaster–Tarski 是验证的支柱：** 由于 $\text{lfp } F$ 是所有后不动点的*下确界*（最小者），**任意**后不动点 $x$（$F(x) \sqsubseteq x$）都会自动满足 $\text{lfp } F \sqsubseteq x$！在实践中，只要静态分析器找到了*某个*不包含除零错误的后不动点 $x$，那么真实状态集 $\text{lfp } F$ 也绝不会包含除零错误——哪怕分析器并没有求出精确的最小不动点 [3, 43]。

### 3.2 Kleene 迭代定理

Knaster–Tarski 定理证明了 $\text{lfp } F$ 的存在性，但没有说明如何一步步计算它。如果 $F : L \to L$ 还额外满足 **Scott 连续性**，则 Kleene 定理给出了从空元素 $\bot$ 出发的构造性迭代公式 [3, 43]：

$$\bot \sqsubseteq F(\bot) \sqsubseteq F^2(\bot) \sqsubseteq \dots \sqsubseteq F^n(\bot) \sqsubseteq \dots \qquad \text{且} \qquad \text{lfp } F = \bigsqcup_{n \ge 0} F^n(\bot)$$

* **通俗读法：** *“从全空（$\bot$）开始。反复施加程序算子 $F$：$F^1(\bot), F^2(\bot), F^3(\bot), \dots$。这一序列永不缩小（单调递增），所有步骤之并收敛到最小不动点 $\text{lfp } F$。”*

---

## 4. 完整分步示例：CFG 上的手工 Kleene 迭代

考虑如下 C 程序及其包含 4 个程序点（$p_0, p_1, p_2, p_3$）的控制流图：

```c
// p0: 入口 (假设初始状态 Sigma_init = { x |-> v : v in Z })
int x = 0;
// p1: 循环头
while (x < 3) {
    // p2: 循环体
    x = x + 1;
}
// p3: 循环出口
```

```mermaid
flowchart TD
    P0["p0 (入口)"] -->|"x := 0"| P1["p1 (循环头)"]
    P1 -->|"assume(x < 3)"| P2["p2 (循环体)"]
    P2 -->|"x := x + 1"| P1
    P1 -->|"assume(x >= 3)"| P3["p3 (出口)"]
```

我们写出 $(p_0, p_1, p_2, p_3)$ 上 `x` 的取值集合对应的全局算子 $F(X)$：
* $X_{\text{new}}(p_0) = \mathbb{Z}$（函数入口处可能传入任意初始状态）
* $X_{\text{new}}(p_1) = \{0 \mid X(p_0) \neq \emptyset\} \cup \{v + 1 \mid v \in X(p_2)\}$
* $X_{\text{new}}(p_2) = \{v \in X(p_1) \mid v < 3\}$
* $X_{\text{new}}(p_3) = \{v \in X(p_1) \mid v \ge 3\}$

现在我们**手工**逐轮执行 Kleene 迭代 $X_0 = \bot = (\emptyset, \emptyset, \emptyset, \emptyset)$ 与 $X_{n+1} = F(X_n)$：

| 迭代 $n$ | $p_0$（入口） | $p_1$（循环头） | $p_2$（循环体 `x < 3`） | $p_3$（出口 `x >= 3`） | 本步发生了什么？ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $n = 0$ ($F^0(\bot)$) | $\emptyset$ | $\emptyset$ | $\emptyset$ | $\emptyset$ | 所有程序点初始为空 |
| $n = 1$ ($F^1(\bot)$) | $\mathbb{Z}$ | $\emptyset$ | $\emptyset$ | $\emptyset$ | $\Sigma_{\text{init}}$ 进入 $p_0$ |
| $n = 2$ ($F^2(\bot)$) | $\mathbb{Z}$ | $\{0\}$ | $\emptyset$ | $\emptyset$ | 边 `x := 0` 将状态从 $p_0$ 传播到 $p_1$ |
| $n = 3$ ($F^3(\bot)$) | $\mathbb{Z}$ | $\{0\}$ | $\{0\}$ | $\emptyset$ | 在 $p_1$，`0 < 3` 为真 $\to$ 进入 $p_2$；`0 >= 3` 为假 |
| $n = 4$ ($F^4(\bot)$) | $\mathbb{Z}$ | $\{0, 1\}$ | $\{0\}$ | $\emptyset$ | 循环体 `x := x + 1` 将 $\{1\}$ 送回 $p_1$（$\{0\} \cup \{1\}$） |
| $n = 5$ ($F^5(\bot)$) | $\mathbb{Z}$ | $\{0, 1\}$ | $\{0, 1\}$ | $\emptyset$ | `1 < 3` 为真 $\to$ 进入 $p_2$ |
| $n = 6$ ($F^6(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2\}$ | $\{0, 1\}$ | $\emptyset$ | `x := x + 1` 将 $\{2\}$ 送回 $p_1$ |
| $n = 7$ ($F^7(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2\}$ | $\{0, 1, 2\}$ | $\emptyset$ | `2 < 3` 为真 $\to$ 进入 $p_2$ |
| $n = 8$ ($F^8(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2, 3\}$ | $\{0, 1, 2\}$ | $\emptyset$ | `x := x + 1` 将 $\{3\}$ 送回 $p_1$ |
| $n = 9$ ($F^9(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2, 3\}$ | $\{0, 1, 2\}$ | $\{3\}$ | 在 $p_1$，`3 < 3` 为假（不进入 $p_2$），而 `3 >= 3` 到达 $p_3$！ |
| $n = 10$ ($F^{10}(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2, 3\}$ | $\{0, 1, 2\}$ | $\{3\}$ | **$F^{10}(\bot) = F^9(\bot)$：已稳定！求得 $\text{lfp } F$！** |

可以看到，迭代精确地推导出：在出口 $p_3$ 处 $x \in \{3\}$，在循环体 $p_2$ 处 $x \in \{0, 1, 2\}$，在循环头 $p_1$ 处 $x \in \{0, 1, 2, 3\}$。

---

## 5. 为什么具体收集语义是不可计算的？

既然在 $\mathcal{P}(\Sigma)$ 上的 Kleene 迭代对 `while (x < 3)` 表现如此出色，为什么静态分析器不在真实代码上直接使用它呢？存在**两道无法逾越的障碍** [1, 3, 43]：

1. **无限升链（$\mathcal{P}(\Sigma)$ 不满足 ACC）：**
   只要把守卫 `x < 3` 换成依赖输入的循环（`while (x < n)`）或事件循环（`while (1) { x = x + 1; }`），具体迭代就会生成：
   $$F^2(\bot)(p_1) = \{0\} \subset \{0, 1\} \subset \{0, 1, 2\} \subset \dots \subset \{0, 1, \dots, k\} \subset \dots$$
   具体域上的 Kleene 迭代**永远不会终止**！即使是有界循环 `while (x < 1000000000)`，它也仅仅为了计数 `x` 就需要耗费数十亿步与数 GB 内存。
2. **根本不可判定性（停机问题与 Rice 定理）：**
   如果存在一种算法能对任意程序精确计算 $\text{lfp } F(p)$，那么我们就可以询问退出点 $p_{\text{exit}}$ 是否满足 $\text{lfp } F(p_{\text{exit}}) \neq \emptyset$——从而精确判定图灵的**停机问题** [1]。根据 **Rice 定理**，**任意程序关于其行为的任何非平凡语义性质都是不可判定的** [1]。

正因如此，我们必须放弃在 $\mathcal{P}(\Sigma)$ 中进行精确计算，转而在一个通过**伽罗瓦连接（Galois Connection）**与具体世界相连的**抽象域** $(A, \sqsubseteq^\sharp)$ 中计算**近似后不动点**——这正是下一模块的主题 [3, 43]。

---

## 6. 常见陷阱与工程误区

* **混淆“最小不动点”与“最大不动点”（$\text{gfp } F$）：** 在前向分析（计算可达状态）中，我们从 $\bot$（空集）出发以求得**最小**不动点（$\text{lfp } F$）。如果从 $\top$（“一切皆有可能”）出发自上而下应用 $F$，得到的则是*最大*不动点（$\text{gfp } F$），它会保留自维持死循环中不可达的幽灵状态（例如 `if (false) { while (true) x = x; }` 会使 `x = top` 一直保留！）[3, 43]。
* **编写非单调转移算子：** 如果分析器代码实现了一个启发式规则，使得扩大输入集合反而导致分析器输出*更小*的集合（违反 $x \sqsubseteq y \implies F(x) \sqsubseteq F(y)$），则 Knaster–Tarski 与 Kleene 定理全部失效，进而引发无限振荡或破坏 *soundness*。
* **误以为必须求出精确的 $\text{lfp } F$：** 根据 Knaster–Tarski 定理，**任何**后不动点 $x$（$F(x) \sqsubseteq x$）就已经是 $\text{lfp } F$ 的一个 *sound* 过近似。后续的精化与 *narrowing* 工作只是为了减少误报，而非使证明成立 [3, 43]。

---

## 7. 实践实验（第 21 周 — 第 1 部分）

作为第 21 周 Python 分析器实验的准备 [43]：
1. **符号格的构造与代数性质：** 利用第 1 节中的哈斯图，填写完整的 $8 \times 8$ 运算表以列出所有 $x \sqcup y$ 与 $x \sqcap y$，验证二者均满足结合律、交换律与幂等律（$x \sqcup x = x$）。
2. **用 Python 模拟 Kleene 迭代：** 编写一个短脚本，使用整数 `frozenset` 表示第 4 节中 CFG 四个点 $(p_0, p_1, p_2, p_3)$ 上的 `while (x < 5)` 状态，逐轮打印 $F^n(\bot)$ 直至稳定。随后移除条件 `x < 5`（改为 `while (1)`），观察升链无限发散的现象。

---

## 参考文献

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation — 以及基础教材 *Static Program Analysis* (Møller & Schwartzbach) 与 *Principles of Abstract Interpretation* (P. Cousot) ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))

---

## 导航

* **返回上级：** [关卡 11 索引](./README.md)
* **下一篇：** [02 — 伽罗瓦连接与 Soundness 基本定理](./02-galois-connections-and-soundness.md)
