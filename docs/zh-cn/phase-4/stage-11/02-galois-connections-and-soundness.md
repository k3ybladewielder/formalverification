# 02 — 伽罗瓦连接与 Soundness 基本定理

[关卡 11 索引](./README.md) | [上一篇：01 — 完备格、不动点定理与收集语义](./01-complete-lattices-and-fixed-points.md) | [下一篇：03 — 抽象域谱系：非关系型与关系型抽象域](./03-abstract-domains-spectrum.md)

---

在上一模块中，我们得出结论：具体收集语义 $\mathcal{C} = \mathcal{P}(\Sigma)$ 在理论上堪称完美，但在实践中不可计算——具体集合可能包含数百万乃至无穷多个状态，而且 Kleene 迭代可能永不停止 [1, 3]。为了使分析变得可行，我们必须将庞大的具体集合替换为**紧凑的抽象描述**——例如，把集合 $\{-3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7\}$ 替换为区区一对数字 $[-3, 7]$。

但一个问题随之而来：如果分析器是在 $[-3, 7]$ 上而非程序的真实值上执行指令，**我们如何在数学上确信没有“漏掉”任何真实的错误情况？** Patrick 与 Radhia Cousot（1977）给出的答案是**伽罗瓦连接（Galois Connection）**：一座连接具体世界与抽象世界的双向形式化桥梁，它将防止假阴性（*soundness*）的保证转化为一个只需证明一次的代数定理 [3, 43]。

---

## 核心概念与术语

### 1. 抽象世界与 $(\alpha, \gamma)$ 桥梁

* **抽象域（$(A, \sqsubseteq^\sharp, \sqcup^\sharp, \sqcap^\sharp, \bot^\sharp, \top^\sharp)$）：**
  一个格（或具备对应算子的预序集），其元素在计算机中以紧凑形式表示整族具体状态 [3, 43]。上标 $\sharp$（*sharp*）用于提醒我们当前正处于**抽象世界**中，而非在具体集合上运算。
  * **通俗读法：** $\sqsubseteq^\sharp$ 读作*“在抽象意义下比……更精确”*；$\sqcup^\sharp$ 是抽象 *join*；$\sqcap^\sharp$ 是抽象 *meet*。
  * **直接数值示例：** 在区间域中，$[1, 4] \sqsubseteq^\sharp [0, 10]$，$[1, 2] \sqcup^\sharp [8, 9] = [1, 9]$，且 $[0, 5] \sqcap^\sharp [3, 8] = [3, 5]$。

* **抽象函数（$\alpha : C \to A$）：**
  接收一个具体集合 $c \in C$，并返回 $A$ 中能够覆盖整个 $c$ 的**最优（最小 / 最紧）**抽象摘要 [3, 43]。
  * **通俗读法：** $\alpha(c)$ 读作*“具体集合 $c$ 的最优抽象”*。
  * **直接数值示例：** 对于具体集合 $c = \{-3, 2, 7\}$，包含这三个数的最小整数区间为 $\alpha(\{-3, 2, 7\}) = [-3, 7]$。

* **具体化函数（$\gamma : A \to C$）：**
  接收一个抽象元素 $a \in A$，并返回该摘要所代表的**全部具体状态的精确集合** [3, 43]。
  * **通俗读法：** $\gamma(a)$ 读作*“$a$ 的具体化（真实语义）”*。
  * **直接数值示例：** $\gamma([-3, 7]) = \{-3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7\}$。注意 $\gamma(\alpha(\{-3, 2, 7\}))$ 额外引入了原集合中并不存在的数字 $\{-2, -1, 0, 1, 3, 4, 5, 6\}$！

* **伽罗瓦连接（$(C, \sqsubseteq) \underset{\alpha}{\overset{\gamma}{\rightleftarrows}} (A, \sqsubseteq^\sharp)$）：**
  连接具体世界 $C$ 与抽象世界 $A$ 的一对单调函数 $(\alpha, \gamma)$，满足**伴随条件（adjunction condition）**[3, 43]：
  $$\forall c \in C,\; \forall a \in A : \quad \alpha(c) \sqsubseteq^\sharp a \iff c \sqsubseteq \gamma(a)$$
  * **通俗读法：** *“说 $c$ 的最优摘要能装进抽象元素 $a$（$\alpha(c) \sqsubseteq^\sharp a$），**完全等价于**说 $c$ 中的所有真实元素都属于 $a$ 的具体语义（$c \sqsubseteq \gamma(a)$）。”*

* **伽罗瓦插入（Galois Insertion）：**
  伽罗瓦连接的特例，满足对所有 $a \in A$ 都有 $\alpha(\gamma(a)) = a$（即抽象域中没有两个不同元素对应相同的具体化——不存在冗余的“同义词”）。例如：在整数区间中，$\alpha(\gamma([2, 5])) = \alpha(\{2, 3, 4, 5\}) = [2, 5]$。

### 2. 转移算子、*Soundness* 与完备性

* **抽象转移算子（$F^\sharp : A \to A$）：**
  静态分析器内部编写的算法，直接对抽象元素 $a \in A$ 模拟指令（如 `+`、`*`、`if`），无需展开 $\gamma(a)$ [3, 43]。

* **最优抽象转移算子（$\alpha \circ F \circ \gamma$）：**
  先通过 $\gamma(a)$ 将 $a$ 具体化、对所有元素施加精确转移算子 $F$，再用 $\alpha$ 对结果重新抽象的理想算子 [3, 43]。
  * **通俗读法：** $(\alpha \circ F \circ \gamma)(a) = \alpha(F(\gamma(a)))$ 读作*“将 $a$ 展开为真实值，在其上运行真实程序，然后对输出做最优摘要”*。由于 $\gamma(a)$ 可能是无限的，我们实现直接的抽象规则 $F^\sharp$ 来过近似这一理想算子。

* ***Soundness*（保守正确性 / 零假阴性）：**
  数学上保证最终的抽象结果覆盖 **100% 的真实可达状态**：$\text{lfp } F \sqsubseteq \gamma(\text{lfp } F^\sharp)$ [1, 3, 43]。若分析器报告无错误，则（在模型假设内）真实执行绝不可能出现错误。

* **误报（假阳性 / *False Positive*）：**
  当 $\gamma(a)$ 中包含某个非法值（如除数为 $0$）导致分析器告警，但该值仅仅是近似引入的“幽灵状态”，在真实执行 $\text{lfp } F$ 中从未出现时，即产生假阳性告警。

* **完备性（精确无损）：**
  相对于抽象而言完全没有精度损失：$\alpha(F(c)) = F^\sharp(\alpha(c))$（*后向完备性*）或 $F(\gamma(a)) = \gamma(F^\sharp(a))$（*前向完备性*）。在实践中，受限于计算资源和 Rice 定理，通用静态分析器**放弃完备性以换取 *soundness* 与终止性** [1, 3]。

---

## 1. 伽罗瓦连接的数值剖析（分步验证）

我们来具体验证具体域 $C = (\mathcal{P}(\mathbb{Z}), \subseteq)$ 与区间抽象域 $A = \{\bot^\sharp\} \cup \{ [l, u] \mid l \in \mathbb{Z} \cup \{-\infty\},\; u \in \mathbb{Z} \cup \{+\infty\},\; l \le u \}$ 之间的伽罗瓦连接定义：

* **抽象函数：** $\alpha(\emptyset) = \bot^\sharp$；对于 $S \neq \emptyset$，$\alpha(S) = [\inf S,\; \sup S]$。
* **具体化函数：** $\gamma(\bot^\sharp) = \emptyset$；对于 $[l, u]$，$\gamma([l, u]) = \{ z \in \mathbb{Z} \mid l \le z \le u \}$。

### 伴随条件分步验证：$\alpha(c) \sqsubseteq^\sharp a \iff c \sqsubseteq \gamma(a)$

取具体集合 **$c = \{-3, 2, 7\}$**。
1. 计算最优抽象：
   $$\alpha(\{-3, 2, 7\}) = [\min\{-3, 2, 7\},\; \max\{-3, 2, 7\}] = [-3, 7]$$
2. 计算该区间的具体化：
   $$\gamma([-3, 7]) = \{-3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7\}$$

现在我们在**两个候选值** $a$ 上测试等价关系 $\alpha(c) \sqsubseteq^\sharp a \iff c \subseteq \gamma(a)$：

* **测试 1（为真情况）：$a = [-5, 10]$**
  * *左边（$\alpha(c) \sqsubseteq^\sharp a$）：* $[-3, 7] \sqsubseteq^\sharp [-5, 10]$ 成立吗？检查端点：$-5 \le -3$（真）且 $7 \le 10$（真）$\implies$ **真**。
  * *右边（$c \subseteq \gamma(a)$）：* $\{-3, 2, 7\} \subseteq \{-5, -4, \dots, 10\}$ 成立吗？这三个数都在 $-5$ 到 $10$ 之间 $\implies$ **真**。
  * *结果：* 真 $\iff$ 真！

* **测试 2（为假情况）：$a = [0, 7]$**
  * *左边（$\alpha(c) \sqsubseteq^\sharp a$）：* $[-3, 7] \sqsubseteq^\sharp [0, 7]$ 成立吗？检查：$0 \le -3$ 为**假**！
  * *右边（$c \subseteq \gamma(a)$）：* $\{-3, 2, 7\} \subseteq \{0, 1, \dots, 7\}$ 成立吗？由于 $-3 \notin \{0, \dots, 7\}$，为**假**！
  * *结果：* 假 $\iff$ 假！

### 伴随关系自动赋予我们哪些性质？

由这一条等价条件即可直接推导出四条核心性质 [3, 43]：
1. **扩张性（$\forall c.\; c \subseteq \gamma(\alpha(c))$）：** 在伴随条件中令 $a = \alpha(c)$；由于 $\alpha(c) \sqsubseteq^\sharp \alpha(c)$ 恒成立，必有 $c \subseteq \gamma(\alpha(c))$。在我们的例子中：$\{-3, 2, 7\} \subseteq \{-3, -2, \dots, 7\}$。**抽象绝不会丢失真实状态！**
2. **收缩性（$\forall a.\; \alpha(\gamma(a)) \sqsubseteq^\sharp a$）：** 在整数区间中甚至满足等式 $\alpha(\gamma(a)) = a$（伽罗瓦插入）。
3. **伴随函数的唯一性：** 给定 $\gamma$，存在**唯一的**最优函数 $\alpha(c) = \bigsqcap^\sharp \{ a \in A \mid c \subseteq \gamma(a) \}$。
4. **抽象 *Join* 会引入幽灵状态：** 若 $a_1 = [1, 2]$（$\{1, 2\}$）且 $a_2 = [10, 11]$（$\{10, 11\}$），则：
   $$a_1 \sqcup^\sharp a_2 = [1, 11] \implies \gamma([1, 11]) = \{1, 2, \mathbf{3, 4, 5, 6, 7, 8, 9}, 10, 11\} \supsetneq \gamma(a_1) \cup \gamma(a_2)$$
   整数 $\{3, \dots, 9\}$ 是**幽灵状态**：若在 *join* 之后紧跟 `100 / (x - 5)`，分析器将在 `[1, 11]` 中看到 `5` 并发出**假阳性告警**——以完备性为代价换取 *soundness*！

---

## 2. 近似基本定理（*Soundness*）

我们如何保证在抽象域 $A$ 上用 $F^\sharp$ 运行任意指令序列与循环后，所得到的结果相对于真实程序 $F$ 是安全可靠的？[3, 43]

```mermaid
flowchart LR
    A1["a (抽象状态)"] -->|"F# (抽象转移步)"| A2["F#(a) (抽象输出)"]
    A1 -->|"gamma"| C1["gamma(a) (真实状态)"]
    C1 -->|"F (具体转移步)"| C2["F(gamma(a)) (具体输出)"]
    A2 -->|"gamma"| C3["gamma(F#(a)) (输出的具体化)"]
    C2 -.->|"必须为子集 <= (局部 Soundness)"| C3
```

### 2.1 局部 *Soundness* 条件

抽象转移算子 $F^\sharp : A \to A$ 相对于 $F : C \to C$ 是**局部 *sound*** 的，当且仅当它满足两条等价不等式之一 [3, 43]：

$$\alpha(F(\gamma(a))) \sqsubseteq^\sharp F^\sharp(a) \quad \Longleftrightarrow \quad F(\gamma(a)) \subseteq \gamma(F^\sharp(a)) \qquad (\forall a \in A)$$

* **通俗读法：** *“如果你任取一个抽象摘要 $a$，将其展开为所有具体状态 $\gamma(a)$，在这些状态上执行真实指令 $F$，再查看抽象转移算子 $F^\sharp(a)$ 落在了哪里——**所有真实结果都必须能装进 $\gamma(F^\sharp(a))$ 中**。”*

### 2.2 显式对比：*Sound* 转移算子 vs. *Unsound* 转移算子

**案例 A — 符号域 $S$ 上的 `x = x + 1` 操作：**
假设在指令前我们已知 $x$ 为负（$a = \text{<0}$，故 $\gamma(\text{<0}) = \{\dots, -3, -2, -1\}$）。
执行 `x + 1` 后的具体结果为：
$$F_{\text{+1}}(\gamma(\text{<0})) = \{\dots, -2, -1, \mathbf{0}\}$$
* ***Unsound* 转移算子（分析器缺陷）：** 一位粗心的开发者写下规则*“负数加一仍然为负”*：$F^\sharp_{\text{bug}}(\text{<0}) = \text{<0}$。
  * 验证条件：$F_{\text{+1}}(\gamma(\text{<0})) = \{\dots, -2, -1, \mathbf{0}\} \not\subseteq \{\dots, -2, -1\} = \gamma(\text{<0})$！
  * 值 **`0` 逃逸了！** 如果下一行代码是 `10 / x`，分析器就会声称程序安全，从而**漏掉一个真实的除零错误（假阴性）**！
* ***Sound* 转移算子（正确实现）：** 由于具体结果同时包含负数和 `0`，在 $S$ 中的最小摘要为 $\alpha(\{\dots, -2, -1, 0\}) = \text{<=0}$。因此 $F^\sharp_{\text{sound}}(\text{<0}) = \text{<=0}$，$F_{\text{+1}}(\gamma(\text{<0})) \subseteq \gamma(\text{<=0})$ 完美成立！

**案例 B — 区间域上的不等式守卫 `assume(x != 5)`：**
假设 $x \in [0, 10]$ 且程序判断 `if (x != 5)`。具体而言，剩下 $\{0, 1, 2, 3, 4, 6, 7, 8, 9, 10\}$。
* ***Unsound* 转移算子：** 仅取 $[0, 4]$（丢失 $\{6, \dots, 10\}$）或 $[6, 10]$（丢失 $\{0, \dots, 4\}$）。
* ***Sound* 转移算子（正确实现）：** 由于区间域无法在 $[0, 10]$ 中间“挖洞”，唯一 *sound* 的答案就是原封不动返回 $[0, 10]$（$\alpha(\{0..4, 6..10\}) = [0, 10]$）！

**案例 C — 8 位机器算术（`unsigned char x = x + 1`）：**
假设 `x` 是 8 位无符号整数（`uint8_t`，范围 $[0, 255]$）且位于区间 $a = [250, 255]$，故 $\gamma(a) = \{250, 251, 252, 253, 254, 255\}$。在 C 语言中，`255` 加 `1` 会回绕（*wraparound*）为 `0`，因此精确的具体输出为：
$$F_{\text{+1}}(\gamma(a)) = \{251, 252, 253, 254, 255, \mathbf{0}\}$$
* ***Unsound* 转移算子：** 不检查溢出而直接使用数学算术会得到 $[251, 256]$，或者截断在 $255$ 得到 $[251, 255]$。无论哪种情况，**`0` 都不在其中**（若代码随后测试 `if (x == 0)`，分析器会误认为该分支是死代码！）。
* ***Sound* 转移算子：** 检测到 $b + 1 = 256 > 255$ 时，分析器对 $\{0, 251..255\}$ 取最优抽象，返回 $[0, 255]$（或将两个区间合并：$[0, 0] \sqcup^\sharp [251, 255] = [0, 255]$）。

### 2.3 伽罗瓦连接 vs. 伽罗瓦插入（实践示例）

当某一种抽象存在**两个不同元素恰好表示完全相同的真实数值集合**时，它就是一个**非**伽罗瓦插入的伽罗瓦连接。
* **示例：** 在基于偶数的区间域（`2k`）或带有冗余“正/负”标记的扩展区间域中，假设一个集合允许 $[1, 2]$ 与 $\{1, 2\}$ 分开存在，或在偶数整数上的区间 $[1, 3]$ 与 $[2, 2]$ 都代表同一个偶数集合 $\{2\}$！
* 对于限制在偶数上的 $[1, 3]$：$\gamma([1, 3]) = \{2\}$，但 $\alpha(\gamma([1, 3])) = \alpha(\{2\}) = [2, 2] \neq [1, 3]$！注意尽管没有相等关系，收缩性 $[2, 2] \sqsubseteq^\sharp [1, 3]$ 依然成立。
* 而对于标准整数区间 $\mathbb{Z}$，$\alpha(\gamma([l, u])) = [l, u]$ 恒成立——构成一个无冗余元素的清晰**伽罗瓦插入**。

### 2.4 全局 *Soundness* 定理（不动点定理）

设 $(C, \sqsubseteq) \underset{\alpha}{\overset{\gamma}{\rightleftarrows}} (A, \sqsubseteq^\sharp)$ 为伽罗瓦连接，$F : C \to C$ 与 $F^\sharp : A \to A$ 为单调函数且满足 $F \circ \gamma \sqsubseteq \gamma \circ F^\sharp$。那么 [3, 43]：

1. **对于任意抽象后不动点 $a \in A$（$F^\sharp(a) \sqsubseteq^\sharp a$）：**
   $$\text{lfp } F \sqsubseteq \gamma(a)$$
2. **特别地，对于抽象最小不动点：**
   $$\alpha(\text{lfp } F) \sqsubseteq^\sharp \text{lfp } F^\sharp \quad \text{且} \quad \text{lfp } F \sqsubseteq \gamma(\text{lfp } F^\sharp)$$

* **通俗读法：** *“只要每条抽象指令 $F^\sharp_{op}$ 都是局部 sound 的，并且分析器找到了一个稳定状态 $a$（一个后不动点，即再执行一步也不会超出 $a$），那么**程序的每一个真实可达状态（$\text{lfp } F$）都必定包含在 $\gamma(a)$ 之内**。”*

**3 步证明（借助 Knaster–Tarski 定理）：**
假设分析器找到了满足 $F^\sharp(a) \sqsubseteq^\sharp a$ 的后不动点 $a$。
1. 由于 $\gamma$ 单调，对不等式两边同时应用 $\gamma$ 保持序关系：$\gamma(F^\sharp(a)) \sqsubseteq \gamma(a)$。
2. 根据局部 *soundness* 条件，$F(\gamma(a)) \sqsubseteq \gamma(F^\sharp(a))$。由传递性合并 (1) 与 (2)：
   $$F(\gamma(a)) \sqsubseteq \gamma(a)$$
3. 这正说明 $\gamma(a)$ 是具体域上 **$F$ 的一个后不动点**！根据 Knaster–Tarski 定理（$\text{lfp } F$ 小于或等于 $F$ 的任意后不动点），推得 $\text{lfp } F \sqsubseteq \gamma(a)$ [3, 43]。$\blacksquare$

**模块化组合的数值示例（`if/else`）：**
考虑在 `if (x < 4) y = x + 10; else y = x - 2;` 之前有 $x \in [0, 10]$。
* 真分支：守卫 `x < 4` 过滤出 $[0, 10] \sqcap^\sharp (-\infty, 3] = [0, 3]$；加 $+10$ 得 $y \in [10, 13]$。
* 假分支：守卫 `x >= 4` 过滤出 $[0, 10] \sqcap^\sharp [4, +\infty) = [4, 10]$；减 $-2$ 得 $y \in [2, 8]$。
* `if/else` 后汇合：$y \in [10, 13] \sqcup^\sharp [2, 8] = [2, 13]$。
* *Sound* 检验：具体而言，若 $x \in \{0,1,2,3\}$ 则 $y \in \{10,11,12,13\}$；若 $x \in \{4..10\}$ 则 $y \in \{2..8\}$。因此真实值为 $\{2..8, 10..13\}$，100% 包含在 $\gamma([2, 13])$ 中（仅有 `9` 是由 *join* 产生的幽灵状态）！

> [!IMPORTANT]
> **为何这一证明支撑着整个工业界：** 在分析具体程序时，我们绝不需要在运行期重新证明整个程序的正确性。我们只需在分析器代码（如 Frama-C/Eva 或 IKOS）中**证明一次**每个基本算子（`+`、`*`、`assume`）是局部 *sound* 的。由上述定理可知，它们在循环与函数调用中的组合自动继承 *soundness*！

---

## 3. 如果不存在伽罗瓦连接怎么办？（凸多面体）

一个微妙但重要的结果是：**某些非常实用的抽象域并不存在抽象函数 $\alpha$** [3, 43]。

考虑**凸多面体（Convex Polyhedra）**域（线性半平面的有限交，如二维平面中的多边形）以及单位圆内部点的具体集合：
$$c = \{ (x, y) \in \mathbb{R}^2 \mid x^2 + y^2 \le 1 \}$$
每个多面体都只有**有限**条直边。外切于圆的八边形比正方形更精确；16 边形比八边形更精确；1000 边形则更加精确——**不存在包含该圆的唯一最小多面体**，因此 $\alpha(c)$ 不存在！

**没有 $\alpha$ 时如何保持 *soundness*？** Cousot & Cousot（1992）证明，第 2.4 节的三行证明**仅仅用到了（单调的）$\gamma$** 与条件 $F(\gamma(a)) \sqsubseteq \gamma(F^\sharp(a))$！我们并不需要 $\alpha$ 来保证 *soundness*（$\text{lfp } F \sqsubseteq \gamma(a)$）。我们失去的只是“唯一最优抽象转移算子” $\alpha \circ F \circ \gamma$ 的概念，从而要求域的实现者定义出在实践中足够好的规则 $F^\sharp$。

---

## 4. 常见陷阱与工程误区

* **机器算术（32 位回绕）破坏 *Soundness*：**
  在 C 语言中，取值为 $x \in [0, 2^{32}-1]$ 的 32 位 `unsigned int x` 在加 `1` 时会模 $2^{32}$ 回绕。如果分析器使用 $\mathbb{Z}$ 上的数学算术返回 $[1, 2^{32}]$ 而未取模折回 $[0, 2^{32}-1]$，那么真实结果 $0$（当 $x = 2^{32}-1$ 时）就被遗漏了！具体化函数 $\gamma$ 必须精确建模目标语言的二进制机器语义（位宽、有符号性与未定义行为）[11, 43]。
* **忘记 *Soundness* 依赖于前提假设（*Assumptions*）：**
  $\text{lfp } F \sqsubseteq \gamma(a)$ 的保证假定了具体模型 $F$ 真实反映了实际系统 [1, 11]。如果一个 ACSL *stub* 为外部 C 函数承诺了 `ensures \result >= 0;`，但该函数在出错时实际上可能返回 `-1`，那么分析器相对于该 *stub* 是 *sound* 的，但相对于真实程序则是 *unsound* 的！
* **在特殊规则中破坏单调性：**
  如果 $a_1 \sqsubseteq^\sharp a_2$（例如 $[5, 5] \sqsubseteq^\sharp [0, 10]$），那么针对常量的任何特殊处理规则都必须满足 $F^\sharp([5, 5]) \sqsubseteq^\sharp F^\sharp([0, 10])$。若未经单调性检验就特设处理逻辑，会在不动点迭代中埋下隐蔽的退化缺陷。

---

## 5. 实践实验（第 21 周 — 第 2 部分）

1. **符号域的完整伴随验证：** 针对 $S = \{\bot, <0, =0, >0, \le 0, \ge 0, \neq 0, \top\}$ 与 $C = \mathcal{P}(\mathbb{Z})$：
   * 写出 $\alpha(X)$ 与 $\gamma(s)$ 的显式定义。
   * 针对 $c = \{-4, -1\}$ 与 $s \in \{<0, \le 0, \neq 0, >0\}$，验证 $\alpha(c) \sqsubseteq^\sharp s \iff c \subseteq \gamma(s)$。
   * 构造符号域抽象加法 $+^\sharp$ 的完整 $8 \times 8$ 运算表（如 $(<0) +^\sharp (>0) = \top$），并验证 $F_{+}(\gamma(s_1), \gamma(s_2)) \subseteq \gamma(s_1 +^\sharp s_2)$。
2. **用 Python 对伽罗瓦连接进行实证测试：** 在 $[-20, 20]$ 的有限集合上实现 `alpha(S)` 与 `gamma(interval)`，并用自动断言验证对随机生成的数对恒有 `S <= gamma(alpha(S))` 与 `gamma(a) | gamma(b) <= gamma(join(a, b))`，同时打印由 `join` 引入的幽灵状态。

---

## 参考文献

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))

---

## 导航

* **上一篇：** [01 — 完备格、不动点定理与收集语义](./01-complete-lattices-and-fixed-points.md)
* **返回上级：** [关卡 11 索引](./README.md)
* **下一篇：** [03 — 抽象域谱系：非关系型与关系型抽象域](./03-abstract-domains-spectrum.md)
