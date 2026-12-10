# 02 — DPLL(T) 架构与核心 SMT 理论

[关卡目录](./README.md) | [上一篇：01 — CDCL 算法与现代 SAT 求解器](./01-cdcl-and-modern-sat-solvers.md) | [下一篇：03 — SMT-LIB 标准与 Z3、cvc5、Bitwuzla 实战](./03-smt-lib-z3-cvc5-bitwuzla.md)

---

想象一下验证现实代码中的这样一条简单条件：
`if (x <= y && y <= x && f(x) != f(y))`
（例如，`f` 是一个纯哈希函数或查表函数）。任何程序员都能在瞬间看出：如果 `x <= y` 且 `y <= x`，那么 `x == y`，因此 `f(x)` **必然**等于 `f(y)`——这个 `if` 分支根本不可能执行！

现在试着把这个问题直接丢给一个纯布尔 SAT 求解器：
1. 如果 `x` 和 `y` 是无界数学整数（$\mathbb{Z}$），则**根本不可能**用有限个比特来表示它们！
2. 即使它们是 64 位整数，把 `+`、`<=` 和 `f(...)` 展开成数百万个逻辑门（*bit-blasting*，位爆破）也会摧毁高层次的数学结构：证明 `a + b == b + a` 这样显而易见的事实都会变成在 64 位加法器电路上的苦战 [25]。

**SMT（*Satisfiability Modulo Theories*，可满足性模理论）**求解器通过保留原始数学结构来化解这一困境：它们保留 SAT 核心（CDCL）来处理 `AND`/`OR`/`NOT`，并在其上耦合针对特定理论的**专用推理引擎**（*Theory Solvers*），使其能够直接对等词、线性算术、位向量和数组进行推理 [1, 5]。

---

## 核心概念与术语

### 1. SAT 与理论之间的桥梁：DPLL($T$) / CDCL($T$)
* **布尔骨架（$e(\varphi)$）：** 一种双射翻译，将每个不同的理论原子（例如 $x \le y$ 或 $f(x) = f(y)$）替换为一个新鲜的布尔变量（$p_1, p_2$）。CDCL 核心只能看见 $p_1, p_2$，完全不知道 $+$、$\le$ 或 $f$ 的含义。
* **理论求解器（$T$-Solver）：** 针对特定数学理论 $T$（如算术或等词）的专用算法。它接收 SAT 核心迄今为止假设为真的理论文字列表，并回答：“这些事实在理论 $T$ 下是否一致，还是存在矛盾？” [1, 5]。
* **理论传播（*Theory Propagation*）：** 当 $T$-Solver 发现已假设的文字在理论 $T$ 中会强制推导出公式里的另一个原子 $q$ 为真（或为假）——例如 $x = y$ 且 $y = z$ 必然推出 $x = z$——它会提前通知 SAT 核心，从而避免错误决策。
* **理论引理（*Theory Lemma* / 解释子句）：** 当 $T$-Solver 发现最小文字集合 $\{l_1, \dots, l_k\}$ 在理论 $T$ 中不可能同时成立时，它会向 CDCL 核心发送子句 $(\neg l_1 \lor \dots \lor \neg l_k)$。由于该子句在 $T$ 中恒真，CDCL 可以像处理普通子句一样用它来进行 **1-UIP** 冲突分析与 *backjumping*！

### 2. 软件验证中的核心理论
* **`EUF`（*Equality with Uninterpreted Functions*，带未解释函数的等词理论）：** 包含等词（$=$）与内部实现被忽略（视为确定性“黑箱”）的函数的理论。其唯一法则是**同余性（congruence）**：相等的输入产生相等的输出（$x = y \rightarrow f(x) = f(y)$）[1, 5]。
* **同余闭包（*Congruence Closure*）与 *E-graph*：** 时间复杂度为 $\mathcal{O}(n \log n)$ 的 `EUF` 决策算法，利用并查集（**Union-Find**）数据结构将等价表达式归并到同一个项图（**E-graph**）中。
* **`LRA` 与 `LIA`（线性实数 / 线性整数算术）：** 形如 $\sum a_i x_i \bowtie c$ 的线性不等式（其中 $\bowtie$ 为 $\le, <, =, \ge, >$，且变量之间不相乘）。
  * `LRA`（实数域 $\mathbb{R}$）采用增量版的**对偶单纯形法（Dual Simplex）**（引入松弛变量，将不等式转化为带有简单上下界 $l_i \le x_i \le u_i$ 的等式组 $A\vec{x} = \vec{0}$）。
  * `LIA`（整数域 $\mathbb{Z}$）以单纯形法为基础，叠加**割平面（Gomory 割）**与**分支定界（*branch-and-bound*）**（当实数解出现小数时进行分支，例如 $x = 2.5 \implies x \le 2 \lor x \ge 3$）。
* **`NIA` 与 `NRA`（非线性算术）：** 包含变量间乘积（$x \cdot y$、$x^2$）的表达式。`NRA`（实数）可通过 **CAD**（柱面代数分解，具有双指数级复杂度）判定，但根据 Matiyasevich 定理（希尔伯特第十问题），`NIA`（整数）是**不可判定的**。
* **二进制补码位向量（`BV`）：** 建模真实机器上的 $w$ 位寄存器（$\mathbb{Z} / 2^w \mathbb{Z}$）。一个 $w$ 位向量 $b_{w-1}\dots b_0$ 可表示 $[0, 2^w - 1]$ 上的无符号整数，或表示 $[-2^{w-1}, 2^{w-1} - 1]$ 上的**二进制补码有符号整数**，其中最高有效位 $b_{w-1}$ 具有负权重 $-2^{w-1}$ [5]。
* **`Arrays`（McCarthy 数组理论）：** 通过两个纯操作建模不可变内存或数组：`select(a, i)`（读取索引 `i`）与 `store(a, i, v)`（返回一个与 `a` 相同、仅在 `i` 处值为 `v` 的新数组）[1, 5]。
* **`Strings` 与 `FP`：** 文本与正则表达式理论，以及精确的 IEEE-754 浮点算术理论（准确处理 `NaN`、`+0.0`/`-0.0` 与舍入模式）[5]。

### 3. 理论组合：Nelson–Oppen
* **不相交签名（$\Sigma_1 \cap \Sigma_2 = \emptyset$）：** 两个理论仅共享变量与等号 `=`。
* **纯化（*Purification*）：** 通过引入中间变量来拆分混合项（如 `f(x + 1) = x`）的步骤（在 `LIA` 理论中记 `v = x + 1`，在 `EUF` 理论中记 `f(v) = x`）。
* **等式共享（凸理论 vs. 非凸理论）：** 各个 *T-Solver* 交换围绕共享变量推导出的等式。**凸理论**（`EUF`、`LRA`）总是只需传播单一等式（$x = y$）；**非凸理论**（`LIA`、`BV`）则可能需要传播析取等式（$x = 1 \lor x = 2$）。

---

## 1. 分步推演：`x = y ∧ f(x) != f(y)` 上的同余闭包（`EUF`）与 DPLL($T$)

对于任意函数 $f$，**同余律**声明：

$$\forall x, y.\; x = y \;\longrightarrow\; f(x) = f(y)$$

* **通俗读法：** 对任意两个值 $x$ 与 $y$，若 $x$ 等于 $y$，则对两者应用同一个纯函数 $f$ 必然得到相等的结果。
* **基础冲突 `x = y ∧ f(x) != f(y)` 的 DPLL($T$) 追踪：**
  1. **布尔抽象：** CDCL 核心创建 $p_1 \leftrightarrow (x = y)$ 与 $p_2 \leftrightarrow (f(x) = f(y))$，并接收公式 $(p_1) \land (\neg p_2)$。
  2. **BCP（第 0 层）：** SAT 强制令 $p_1 = \top$、$p_2 = \bot$，并将 $\{x = y,\; f(x) \neq f(y)\}$ 发送给 `EUF` *Theory Solver*。
  3. **E-graph 初始化（*Union-Find*）：** 每个子项最初自成一类：$\{x\}$、$\{y\}$、$\{f(x)\}$、$\{f(y)\}$。
  4. **处理 $x = y$：** 将 $\{x\}$ 与 $\{y\}$ 合并为 $\{x, y\}$。
  5. **同余传播：** 由于 $f(x)$ 与 $f(y)$ 拥有相同的函数符号 $f$ 且实参处于同一等价类（$x \sim y$），算法自动合并 $\{f(x), f(y)\}$，并记录一条将 $f(x) = f(y)$ 关联到 $x = y$ 的证明边。
  6. **检查 $f(x) \neq f(y)$：** 两者已处于同一等价类 $\{f(x), f(y)\}$ 中！在 $\mathcal{O}(n \log n)$ 时间内检测出**冲突**。
  7. **向 CDCL 返回 Theory Lemma：** 返回 $(\neg p_1 \lor p_2)$，即 $(x \neq y \lor f(x) = f(y))$。CDCL 在第 0 层完成归结并返回 **`UNSAT`**。

---

## 2. DPLL($T$) + Nelson–Oppen（`LIA` + `EUF`）完整分步推演

现在考虑一个**没有任何单个理论能够独立察觉**的冲突：

$$\varphi \;\equiv\; (x \le y) \;\land\; (y \le x) \;\land\; (f(x) \neq f(y))$$

`LIA` 不理解 `f`，而 `EUF` 不理解 `<=`。请看 **DPLL($T$)** + **Nelson–Oppen** 如何协调两者：

```mermaid
sequenceDiagram
    autonumber
    participant SAT as "SAT 核心（CDCL）"
    participant NO as "Nelson-Oppen 协调器"
    participant LIA as "LIA 理论求解器"
    participant EUF as "EUF 理论求解器"

    Note over SAT: 单位子句强制 p1、p2 为真且 p3 为假
    SAT->>NO: 激活文字：(x <= y)、(y <= x)、(f(x) != f(y))
    NO->>LIA: 检查一致性：x <= y 与 y <= x
    LIA-->>NO: 一致，但推导出共享等式：x = y
    NO->>EUF: 传播接口等式：x = y
    EUF->>EUF: 同余闭包：x ~ y 蕴含 f(x) ~ f(y)
    EUF-->>NO: 冲突！f(x) = f(y) 与 f(x) != f(y) 矛盾
    NO-->>SAT: 返回 Theory Lemma：NOT(p1) OR NOT(p2) OR p3
    SAT->>SAT: 第 0 层发生冲突 -> UNSAT！
```

1. CDCL 赋值 $p_1 : (x \le y)$、$p_2 : (y \le x)$ 以及 $\neg p_3 : (f(x) \neq f(y))$。
2. `LIA` 检查 $x \le y \land y \le x$：它自身是一致的（例如 $x=0, y=0$），**但推导出了接口等式 $x = y$**。
3. **Nelson–Oppen** 协调器将 $x = y$ 发送给 `EUF`。
4. `EUF` 应用同余闭包（$\{x, y\} \implies \{f(x), f(y)\}$），并检测到与 $f(x) \neq f(y)$ 发生矛盾。
5. 协调器合并两个引擎的解释，向 CDCL 返回 *Theory Lemma*：$(\neg(x \le y) \lor \neg(y \le x) \lor f(x) = f(y))$，以 **`UNSAT`** 结束证明！

### 为什么 `LIA` 需要析取传播（非凸性）？
若在 `LIA` + `EUF` 中遇到 $(1 \le x \le 2) \land f(x) \neq f(1) \land f(x) \neq f(2)$：`LIA` 既不能单独断言 $x = 1$，也不能单独断言 $x = 2$，但它知道 $(x = 1 \lor x = 2)$！在像 `LIA` 这样的**非凸**理论中，协调器将情况分拆子句 $(x = 1 \lor x = 2)$ 发回 CDCL，由 CDCL 先尝试 $x = 1$（与 $f(x) \neq f(1)$ 冲突），再尝试 $x = 2$（与 $f(x) \neq f(2)$ 冲突）$\implies$ `UNSAT`！

---

## 3. `LRA`/`LIA`、`BV` 与 `Arrays` 的分步工作原理

### A. 增量式对偶单纯形法（`LRA` / `LIA`）
在 `LRA` 中，每个线性求和都变为固定矩阵 $A\vec{x} = \vec{0}$ 中的一个**松弛变量** $s_j$，并附带简单边界 $l_i \le x_i \le u_i$：
* **具体示例：** 考虑 $x \ge 2$、$y \ge 3$ 与 $x + y \le 4$。
  1. 创建松弛变量 $s = x + y$，即固定方程 $x + y - s = 0$。
  2. 各个文字施加如下边界：$x \in [2, +\infty)$、$y \in [3, +\infty)$、$s \in (-\infty, 4]$。
  3. 从满足该方程的初始赋值开始：$x = 2, y = 3 \implies s = 5$。
  4. 但 $s = 5$ **违反**了上界 $s \le 4$！对偶单纯形法尝试沿着行 $s = x + y$ 减小 $x$ 或 $y$ 来降低 $s$。然而 $x = 2$ 与 $y = 3$ 均已被死死顶在其各自的下界上（$l_x = 2, l_y = 3$）！
  5. **立即触发冲突**，并直接从单纯形表该行读出最小解释子句：$(\neg(x \ge 2) \lor \neg(y \ge 3) \lor \neg(x + y \le 4))$。当 CDCL 执行 *backjump* 时，矩阵 $A$ 保持原封不动——只需放宽对应边界即可！

### B. 二进制补码位向量（`BV`）
在宽度为 $w$ 比特的寄存器中，位向量 $b = (b_{w-1}, \dots, b_0)$ 的有符号（*signed*）值为：

$$\text{signed}(b) = -b_{w-1} \cdot 2^{w-1} + \sum_{i=0}^{w-2} b_i \cdot 2^i$$

* **通俗读法：** 最左边的比特（$b_{w-1}$）若为 `1` 则代表 $-2^{w-1}$；其余所有比特均加上 2 的正幂。
* **4 位具体对照表（$w = 4$）：**

| 比特串 | 无符号（*unsigned*，`bvule`） | 有符号（*signed*，`bvsle`） | 关键现象 |
| :--- | :--- | :--- | :--- |
| `0111` | `7` | `+7` | 4 位最大有符号正整数 |
| `1000` | `8` | **`-8`** | `0111 + 0001 = 1000`（从 `+7` 跳变为 `-8`！） |
| `1111` | `15` | **`-1`** | 有符号下 `1111 < 0000`（`bvsle`），无符号下 `1111 > 0000`（`bvule`）！ |

### C. 数组理论公理（McCarthy）
对任意数组 $a$、索引 $i, j$ 与值 $v$：

$$\text{select}(\text{store}(a, i, v), i) = v \qquad\qquad i \neq j \;\longrightarrow\; \text{select}(\text{store}(a, i, v), j) = \text{select}(a, j)$$
$$\bigl(\forall i.\; \text{select}(a, i) = \text{select}(b, i)\bigr) \;\longrightarrow\; a = b$$

* **通俗读法：** （1）在刚刚写入 $v$ 的索引 $i$ 处读取会返回 $v$；（2）在另一个不同索引 $j \neq i$ 处读取会返回原来在 $a$ 中的值；（3）在所有索引处都相等的两个数组是同一个数组。
* **具体示例：** 设 $a' = \text{store}(a, i, 10)$ 且 $a'' = \text{store}(a', j, 20)$。我们想知道 $\text{select}(a'', i) = 10$ 是否恒成立。*T-Solver* 仅在索引 $\{i, j\}$ 上实例化公理：
  * 若 $i \neq j$，则 $\text{select}(a'', i) = \text{select}(a', i) = 10$（成立！）。
  * 若 $i = j$，则 $\text{select}(a'', i) = \text{select}(a'', j) = 20 \neq 10$（**找到反例：`i = j`**）！

---

## 4. SMT-LIB 核心理论对比表

| 理论 | 典型定义域 | 核心算法 | 可判定性（无量词 *Quantifier-Free*） | 典型工程代价 |
| :--- | :--- | :--- | :--- | :--- |
| `EUF` | 未解释函数、等词 | 同余闭包 + *proof forest* | 可判定 | $\mathcal{O}(n \log n)$ — 极快 |
| `LRA` | 线性实数 / 有理数（$\mathbb{R}$） | 增量对偶单纯形法 | 可判定 | 实践中呈多项式时间 |
| `LIA` | 线性整数（$\mathbb{Z}$） | 单纯形法 + 割平面 + 分支定界 | 可判定 | $NP$ 完全（在代码验证中扩展性很好） |
| `NIA` | 非线性整数（$x \cdot y$） | 局部线性化、区间分析、启发式 CAD | **不可判定** | 频繁出现 `unknown` / 超时 |
| `BV` | 固定位宽整数（$2^{32}, 2^{64}$） | 代数重写 + CDCL *bit-blasting* | 可判定 | $NP$ 完全（64 位乘法开销高） |
| `Arrays` | 内存 / 函数式数组 | McCarthy 公理惰性实例化 | 可判定 | 链式连续多次 `store` 会引发分支爆炸 |

---

## 常见陷阱

1. **在代码建模时不知不觉掉入 `NIA`：** 在程序模型中把两个变量相乘（`x * y`）会将问题从可判定的 `QF_LIA` 推入不可判定的 `QF_NIA`！当处理固定字宽（32/64 位）并需要机器运算时，应优先使用 `QF_BV` 或用引理隔离乘积。
2. **混淆 `Int`（`LIA`）与 C 语言中的 `int32_t`（`BV`）：** 在 `LIA` 中，`x + 1 > x` 恒成立。而在 C/Java（32 位 `BV`）中，当 `x = 2147483647`（`INT_MAX`）时，`x + 1` 会发生溢出！用 `LIA` 证明 C 代码而不检查位宽边界会产生虚假的安全结论 [5]。
3. **长链条件 `store`：** 结合 `ite`（*if-then-else*）写出 50 个嵌套 `store` 会在 McCarthy 的 $i \neq j$ 规则下制造 $2^{50}$ 条潜在路径。

---

## 实验指导

1. 在纸上逐步追踪以下公式的同余闭包：$f(f(a)) = a \;\land\; f(a) = b \;\land\; f(b) \neq a$。列出每一步后的 *Union-Find* 等价类以及最终的 *Theory Lemma*。
2. 在纸上使用松弛变量 $s = x + y$ 执行对偶单纯形步骤，证明 $x \ge 2$、$y \ge 3$ 与 $x + y \le 4$ 之间的冲突。
3. 通过纯化（$v = x + 1$），手工追踪 $(x + 1 \le y) \land (y \le x + 1) \land (f(y) \neq f(x + 1))$ 的 **Nelson–Oppen** 组合推理过程。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Texto](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
