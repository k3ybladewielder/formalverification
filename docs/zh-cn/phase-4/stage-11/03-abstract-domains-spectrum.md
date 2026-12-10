# 03 — 抽象域谱系：非关系型与关系型抽象域

[关卡 11 索引](./README.md) | [上一篇：02 — 伽罗瓦连接与 Soundness 基本定理](./02-galois-connections-and-soundness.md) | [下一篇：04 — 拓宽（Widening）、窄化（Narrowing）、状态划分与下近似](./04-widening-narrowing-and-underapproximation.md)

---

在上一模块中，我们看到任何通过 $(\alpha, \gamma)$（或仅通过 $\gamma$）连接且具备局部 *sound* 转移算子的抽象域都能保证无漏报（无假阴性）。但一个紧随其后的工程问题是：**我们应该选择哪一种抽象摘要？**

如果选择过于粗糙的摘要（如符号域），分析在几毫秒内即可完成，却会触发数百条**假阳性告警**。如果选择极为精细的摘要（如凸多面体），几乎可以消除所有误报，但分析在面对几十个变量的函数时就可能耗尽内存并卡死 [3, 43]。本模块将系统梳理数值抽象域的完整谱系——从零推导**区间算术**——精准展示非关系型域在何处失效，并在 $(x, y)$ 平面上从几何角度阐明**区域（Zones）**、**八角形（Octagons）**、**多面体（Polyhedra）**以及**约简乘积（Reduced Product）**如何解决这些失效 [3, 43]。

---

## 核心概念与术语

### 1. 非关系型抽象域（每个变量各自为盒）

* **非关系型抽象（$E : \text{Var} \to A_{\text{val}}$）：**
  为程序中的每个变量**独立、分开**地存储一个抽象值（就像一张表格 `{"x": [0, 10], "y": [0, 10]}`）[3, 43]。它从不记录 `x` 与 `y` 之间的关系公式。由于每个变量都是孤立更新的，操作复杂度为 $O(n)$（随变量数 $n$ 线性增长）。
* **符号域（Sign Domain）：**
  由 8 个元素 $\{\bot, <0, =0, >0, \le 0, \ge 0, \neq 0, \top\}$ 构成的有限格 [43]。
* **区间域（Interval Domain，Cousot & Cousot, 1977）：**
  为每个变量关联一个闭区间 $[l, u]$，其中 $l \in \mathbb{Z} \cup \{-\infty\}$、$u \in \mathbb{Z} \cup \{+\infty\}$（$l \le u$）[3, 43]。它是 Frama-C/Eva 等工业工具检测数组越界与除零错误的中流砥柱。
* **同余域（Congruence Domain，Granger）：**
  表示等步长间隔分布的整数集合：$x \equiv a \pmod m$，其中余数 $a \in \mathbb{Z}$，步长 $m \in \mathbb{N}$ [43]。
  * **通俗读法：** $x \equiv a \pmod m$ 读作*“$x$ 模 $m$ 同余于 $a$”*，即所有可能取值均形如 $a + k \cdot m$（$k \in \mathbb{Z}$）。
  * **直接数值示例：** $x \equiv 0 \pmod 4$ 表示 4 的倍数 $\{\dots, -4, 0, 4, 8, 12, \dots\}$（这对证明 `int*` 指针按 4 字节对齐至关重要！）。特例：$m = 0$ 表示精确常量（$x \equiv 5 \pmod 0 \iff x = 5$）。

### 2. 关系型抽象域（记录变量之间的关联）

* **关系型抽象（Relational Abstraction）：**
  不再为每个变量维护孤立的矩形盒，而是存储同时关联两个或多个变量的**联合不等式** [3, 43]。
* **区域 / 差分约束矩阵（Zones / *Difference Bound Matrices* — DBMs）：**
  存储形如 $x - y \le c$ 的约束（并借助人为引入的零变量 $v_0 = 0$ 表示单个变量边界 $x \le c$、$-x \le c$）[43]。借助最短路径算法（Floyd–Warshall），复杂度为 $O(n^3)$。
* **八角形域（Octagons，Miné）：**
  将区域推广至所有符号组合 $\pm x \pm y \le c$ [3, 43]。在 $(x, y)$ 平面上，它们构成最多 8 条边的多边形（倾角为 $0^\circ, 90^\circ, +45^\circ, -45^\circ$）。复杂度为 $O(n^3)$（编码为 $2n \times 2n$ 规模的 DBM）。
* **凸多面体（Convex Polyhedra，Cousot & Halbwachs, 1978）：**
  存储带有**任意**整数/有理数系数的线性不等式合取：$\sum_{i=1}^n a_i x_i \le c$（例如 $2x + 3y - z \le 12$）[3, 43]。可捕获任意精确线性关系，但最坏情况下时间与内存开销均为指数级。

### 3. 协同组合

* **约简乘积（*Reduced Product*, $A_1 \times_\rho A_2$）：**
  将两个互补域（例如区间域与同余域）结合起来，并通过一个**约简算子 $\rho$** 让两个域相互“对话”并互相收紧边界 [43]。

---

## 1. 区间域与完整区间算术表

在区间格 $\mathcal{I} = \{\bot\} \cup \{ [l, u] \mid l \in \mathbb{Z} \cup \{-\infty\},\; u \in \mathbb{Z} \cup \{+\infty\},\; l \le u \}$ 中：

* **偏序关系：** $[l_1, u_1] \sqsubseteq^\sharp [l_2, u_2] \iff l_2 \le l_1 \land u_1 \le u_2$（*“区间 $[l_1, u_1]$ 落入 $[l_2, u_2]$ 内部”*）。如 $[2, 4] \sqsubseteq^\sharp [0, 10]$。
* **上确界（*Join*, $\sqcup^\sharp$）：** $[l_1, u_1] \sqcup^\sharp [l_2, u_2] = [\min(l_1, l_2),\; \max(u_1, u_2)]$。
  * *通俗读法：* *“取更小的下界和更大的上界。”* 如 $[1, 3] \sqcup^\sharp [7, 9] = [1, 9]$。
* **下确界（*Meet*, $\sqcap^\sharp$）：** $[l_1, u_1] \sqcap^\sharp [l_2, u_2] = [\max(l_1, l_2),\; \min(u_1, u_2)]$（若 $\max(l_1, l_2) > \min(u_1, u_2)$ 则返回 $\bot$）。
  * *通俗读法：* *“取两个区间的重叠部分。”* 如 $[0, 10] \sqcap^\sharp [4, 20] = [4, 10]$。

### 完整区间算术表（包含带零除法！）

设 $X = [a, b]$ 与 $Y = [c, d]$ 为非空整数区间。下表每条规则的设计均满足 *soundness* 条件（$F(\gamma(X), \gamma(Y)) \subseteq \gamma(X \text{ op}^\sharp Y)$）：

| 运算 | 抽象公式 | 通俗读法 | 数值示例 |
| :--- | :--- | :--- | :--- |
| **加法（$+^\sharp$）** | $[a + c,\; b + d]$ | 下界加下界，上界加上界 | $[1, 4] +^\sharp [-2, 5] = [-1, 9]$ |
| **减法（$-^\sharp$）** | $[a - d,\; b - c]$ | 最小差值出现在 $a$ 最小而 $d$ 最大时；最大差值出现在 $b$ 最大而 $c$ 最小时！ | $[1, 4] -^\sharp [2, 10] = [1-10,\; 4-2] = [-9, 2]$ |
| **乘法（$\times^\sharp$）** | $[\min(P),\; \max(P)]$，其中 $P = \{ac, ad, bc, bd\}$ | 将 4 对端点两两相乘（因为负号会反转大小顺序！）并取最小与最大者 | $[-2, 3] \times^\sharp [-4, 5] = [\min(8, -10, -12, 15),\; \max(\dots)] = [-12, 15]$ |
| **除法（$/^\sharp$），$0 \notin [c, d]$** | $[\min(Q),\; \max(Q)]$，其中 $Q = \{\text{trunc}(a/c), \text{trunc}(a/d), \text{trunc}(b/c), \text{trunc}(b/d)\}$ | 因为 $0$ 不在除数中，对 4 对端点做除法（C 语言向零截断） | $[10, 20] /^\sharp [2, 5] = [10/5,\; 20/2] = [2, 10]$ |
| **除法（$/^\sharp$），$[c, d] = [0, 0]$** | **必然告警**（`Invalid`）；后续正常控制流 = $\bot$ | 除数必为零：每次执行都会发生除零！ | $[10, 20] /^\sharp [0, 0] \implies \text{告警!} \to \bot$ |
| **除法（$/^\sharp$），$0 \in [c, d]$ 且 $[c, d] \neq [0, 0]$** | **发出可能除零告警**；在幸存的正常控制流中，将 $Y \setminus \{0\}$ 拆分为 $[c, -1]$ 与 $[1, d]$ 分别相除再做 $\sqcup^\sharp$！ | 除数*可能*为零（触发告警），但在*未*崩溃的执行中除数要么 $\le -1$ 要么 $\ge 1$ | 见下方分步计算！ |

**除数包含零的分步除法计算：**
假设计算 $[10, 20] /^\sharp [-2, 5]$（采用 C 语言的向零截断整数除法）：
1. 因为 $0 \in [-2, 5]$，分析器**发出告警**（`Unknown: possible division by zero`）。
2. 为了继续分析除法*之后*的代码（假设程序未中止），我们从除数中剔除 `0`：$[-2, 5] \setminus \{0\} = [-2, -1] \cup [1, 5]$。
3. 分别计算两个子情况：
   * $[10, 20] /^\sharp [-2, -1] = [20 / (-1),\; 10 / (-2)] = [-20, -5]$
   * $[10, 20] /^\sharp [1, 5] = [10 / 5,\; 20 / 1] = [2, 20]$
4. 用 $\sqcup^\sharp$ 合并幸存结果：
   $$[-20, -5] \sqcup^\sharp [2, 20] = [-20, 20]$$
*(警惕经典错误：如果你不剔除 `0` 而直接只用端点 $-2$ 和 $5$ 相除，会得到 $[-10, 4]$——漏掉了 $20 / 1 = 20$ 与 $20 / (-1) = -20$，这是严重的 **unsound** 错误！)* 若除数的 `0` 位于端点，例如 $[0, 5]$，正子集为 $[1, 5]$，结果为 $[2, 20]$；若为 $[-2, 0]$，负子集为 $[-2, -1]$，结果为 $[-20, -5]$。

---

## 2. 区间域的盲区：两个分步示例

由于将每个变量放在孤立的盒子中，非关系型抽象域会丢失不同变量之间的所有关联 [3, 43]。

### 示例 1：相互抵消的相等变量（`y = x; z = x - y;`）

```c
void f(int x) {
    // 假设我们只知道 x in [0, 10]
    int y = x;
    int z = x - y;
    int r = 100 / (z + 1); // 具体而言，z == 0 且 z + 1 == 1（100% 安全！）
}
```

在**区间域**中逐行执行：
1. 入口：$x \mapsto [0, 10]$。
2. `int y = x;`：分析器将 `x` 的区间复制到 `y`：$x \mapsto [0, 10],\; y \mapsto [0, 10]$。**但它忘了 `y == x`！**
3. `int z = x - y;`：应用区间减法：
   $$z \mapsto [0, 10] -^\sharp [0, 10] = [0 - 10,\; 10 - 0] = [-10, 10]$$
4. `z + 1`：$[-10, 10] +^\sharp [1, 1] = [-9, 11]$。
5. `100 / (z + 1)`：因为 **`0` 落在 `[-9, 11]` 内**，分析器触发除零**假阳性告警**——尽管数学上恒有 $z = x - x = 0$！

### 示例 2：带符号界限的数组访问（`if (i < n) a[i]`）

```c
void acessa(int *a, int n, int i) {
    // 我们只知道：a 指向长度为 n 的数组，
    // n in [1, 100] 且 i in [0, 100]。
    if (i < n) {
        a[i] = 42; // 现实中安全吗？是的（0 <= i < n）！
    }
}
```

在**区间域**中执行 `if (i < n)` 分支内部：
1. `if` 之前：$n \mapsto [1, 100],\; i \mapsto [0, 100]$。
2. 用守卫 `i < n`（即 $i \le n - 1$）过滤：
   * 已知 $n \le 100$，则 `i` 的最大可能值是多少？$i \le 99 \implies i \mapsto [0, 99]$。
   * 已知 $i \ge 0$，则 `n` 的最小可能值是多少？$n \ge 1 \implies n \mapsto [1, 100]$。
3. 因此，`if` 内部的区间状态为：
   $$i \mapsto [0, 99], \qquad n \mapsto [1, 100]$$
4. 随后分析器检查访问 `a[i]` 的安全条件：它需要证明矩形盒 $[0, 99] \times [1, 100]$ 中的**所有**点对 $(i, n)$ 都满足 $i < n$。但点对 $(i = 99, n = 1)$ 落在这个矩形盒内部——且在该点处 $99 < 1$ 为**假**！因此，区间域发出了越界访问（*out-of-bounds*）的**假阳性告警**！

---

## 3. $(x, y)$ 平面上的几何视角：矩形盒、区域、八角形与多面体

为什么区间域恰好会在上述两个例子中失效？把变量 $(x, y)$（或 $(i, n)$）画在二维笛卡尔平面上，答案便一目了然 [3, 43]：

```text
平面 (i, n) 对应：0 <= i < n <= 10  (真实合法状态的三角形区域)

  n ^
 10 | * * * * * * * * * *      区间域 (矩形盒 [0,9] x [1,10]):
    | . * * * * * * * * *      覆盖了整个矩形（包含右下角
    | . . * * * * * * * *      不可能出现的角落 i=9, n=1！）
    | . . . * * * * * * *
    | . . . . * * * * * *      区域 / 八角形 (i - n <= -1):
  1 | . . . . . . . . . *      沿 45 度对角线斜切平面，
    +---------------------> i  彻底排除了所有 i >= n 的点！
      0 1 2 3 4 5 6 7 8 9
      (* = 满足 i < n 的真实点;  . = 被矩形盒额外包含的非法角落)
```

每一类数值抽象域都对应着一种允许用来包围真实点的几何形状 [3, 43]：

```mermaid
flowchart TD
    Signs["符号域: O(n) — 仅区分坐标轴正负半轴"] -->|"沿坐标轴细化为上下界"| Intervals["区间域 [l, u]: O(n) — 轴对齐矩形 (Boxes)"]
    Intervals -->|"增加 +45 度斜切: x - y <= c"| Zones["区域 / DBMs: O(n^3) — 0, 90, +45 度边构成的多边形"]
    Zones -->|"增加 -45 度斜切: x + y <= c 与 -x - y <= c"| Octagons["八角形域: O(n^3) — 最多 8 条边的多边形"]
    Octagons -->|"增加任意斜率 sum(a_i * x_i) <= c"| Polyhedra["凸多面体: 指数级 — 任意凸多边形"]
    Cong["同余域: x = a mod m"] -->|"约简乘积"| Intervals
```

### 技术对比以及区域/八角形/多面体如何化解上述案例

| 抽象域 | 约束形式 | 复杂度 | 如何处理 `y = x` 与 `if (i < n)` | 无法表达的关系 |
| :--- | :--- | :--- | :--- | :--- |
| **区间域（Intervals）** | $l \le x \le u$ | $O(n)$ | 二者均失效（只能生成矩形盒） | 任意两个变量之间的关联 |
| **同余域（Congruences）** | $x \equiv a \pmod m$ | $O(n)$ | 不捕获大小顺序（$<$）；捕获奇偶性与对齐 | 不等式或上下界 |
| **区域（Zones / DBMs）** | $x - y \le c$，$\pm x \le c$ | $O(n^3)$ | **两者都能解决！** `y = x` 变为 $x - y \le 0 \land y - x \le 0$；`i < n` 变为 $i - n \le -1$ | 求和约束 `x + y <= 10`（$-45^\circ$ 倾角） |
| **八角形（Octagons）** | $\pm x \pm y \le c$ | $O(n^3)$ | **两者都能解决**，且能捕获 `i + j <= 10`（注：若 `n` 是第 3 个变量则无法表达 `i + j == n`） | 非 $\pm 1$ 的系数，如 `y == 2 * x` |
| **凸多面体（Convex Polyhedra）** | $\sum_i a_i x_i \le c$ | 指数级 | 解决上述两者**以及** `y == 2 * x`、`2i + j <= 3n` 等 | 非线性约束，如 $x^2 + y^2 \le 1$ 或 $x \cdot y \le 10$ |

**八角形（或区域）如何逐步解决 `y = x; z = x - y` [3, 43]：**
1. 之前：$0 \le x \le 10$。
2. `y = x`：该域记录 $x - y \le 0$ 与 $y - x \le 0$。
3. `z = x - y`：通过代入与差分图上的传递闭包（结合不等式推出 $z - x + y = 0$），立即推导出 $0 \le z \le 0$，即**精确值 $z = 0$**！`100 / (z + 1)` 处的假阳性告警彻底消失！

**如何将 $O(n^3)$ 的八角形域扩展至数千个变量？** 工业级分析器（如 Astrée 与 Frama-C/Eva）绝不会为程序中的全部 5,000 个变量创建一张巨大的单一矩阵（$5000^3$ 根本不可行）。它们采用**变量分组（*variable packing*）**：自动识别在同一循环或表达式中共同出现的小规模变量簇（例如每组 4 到 15 个变量），并仅在每个包内部单独运行八角形分析 [11, 48]。

---

## 4. 约简乘积（*Reduced Product*）：区间 + 同余

考虑一个仅在 `[0, 10]` 内的奇数索引处访问的内存缓冲区：
* **区间域**告诉我们：$x \in [0, 10]$。
* **同余域**告诉我们：$x \equiv 1 \pmod 2$（即 $x$ 为奇数：$\{\dots, -1, 1, 3, 5, 7, 9, 11, \dots\}$）。

如果两个域彼此孤立（没有相互约简），假设代码随后测试 `if (x <= 0)`：
* 区间域计算 $[0, 10] \sqcap^\sharp (-\infty, 0] = [0, 0]$。
* 同余域仍然知道 $x$ 是奇数。
* 如果没有通信，两者都无法发现该分支**不可能到达**（不存在既等于 `0` 又是奇数的整数！）。

**约简乘积** $\mathcal{I} \times_\rho \mathcal{C}$ 施加如下约简算子 $\rho$ [43]：

$$\rho\big([l, u],\; a \bmod m\big) = \big([l', u'],\; a \bmod m\big)$$

其中 $l' = \min \{ k \ge l \mid k \equiv a \pmod m \}$ 且 $u' = \max \{ k \le u \mid k \equiv a \pmod m \}$（若 $l' > u'$ 则返回 $\bot$）。
* **通俗读法：** *“将左端点 $l$ 向上收缩到第一个满足同余 $a \bmod m$ 的数，并将右端点 $u$ 向下收缩到最后一个满足同余 $a \bmod m$ 的数。如果两端交叉（$l' > u'$），则状态为空（$\bot$）。”*
* **直接数值示例：**
  * $\rho([0, 10],\; 1 \bmod 2) = ([1, 9],\; 1 \bmod 2)$（0 与 10 是偶数，因此被削去！）。
  * 在 `if (x <= 0)` 之后：$\rho([0, 0],\; 1 \bmod 2)$ 算出 $l' = 1$（首个 $\ge 0$ 的奇数）与 $u' = -1$（末个 $\le 0$ 的奇数）。由于 $1 > -1$，返回 **$\bot$**——从而证明 `if (x <= 0)` 分支是死代码！

在 **Frama-C/Eva** 中，基础抽象域（`cvalue`）在内部类型 `ival` 中原生实现了区间与同余之间的这种协同机制，用于精确追踪指针的字节对齐与 `struct` 偏移量 [11, 48]。

---

## 5. 常见陷阱与工程误区

* **实现区间除法时未绕零拆分：** 当 $0 \in [c, d]$ 时试图直接使用 $[a/d, b/c]$，或者忽略 $c = -1, d = 1$ 的情况，会生成小于真实值的区间——这是一种隐蔽的 *unsoundness* 缺陷。务必检查是否有 $0 \in [c, d]$，并在合并前分别处理 $[-c', -1]$ 与 $[1, d']$。
* **不加 *Packing* 全局开启凸多面体：** 在包含 100 个变量的 C 模块上直接启用凸多面体可能会生成数百万个顶点或约束并耗尽内存 [3, 43]。请优先使用带有 *packing* 的 `gauges` 或 `octagon`，仅在极少数高度关键的小函数上启用多面体。
* **指望八角形能解决 `y == 2 * x`：** 八角形只能表达系数为 $\pm 1$ 的关系（$\pm x \pm y \le c$）。带比例因子的关系（`y == 2 * x`）需要**多面体**、**Gauges** 域（在 Eva/IKOS 中用于循环计数器），或借助 **WP** 进行演绎验证 [11, 41, 43]。

---

## 6. 实践实验（第 22 周 — 第 1 部分）

1. **区间域 vs. 八角形域技术对比 [43]：**
   分析下方 C 代码片段，逐步说明为何区间域会在 `a[i]` 处触发假阳性告警（假设符号上界 `n in [1, 1000]`），以及 $\{i, n\}$ 上的八角形域如何在循环内保持 $0 \le i$ 与 $i - n \le -1$：
   ```c
   int busca_segura(int *a, int n, int target) {
       int i = 0;
       while (i < n) {
           if (a[i] == target) return i;
           i++;
       }
       return -1;
   }
   ```
2. **用 Python 实现约简算子：** 编写 `reduce_interval_congruence(l, u, a, m)`，正确处理 $m = 0$（常量 $x = a$）、$l = -\infty$、$u = +\infty$ 以及 $l' > u'$ 时返回 `None`（$\bot$）。使用 `([0, 10], 1, 2)` $\to$ `([1, 9], 1, 2)` 与 `([0, 0], 1, 2)` $\to$ `None` 进行测试。

---

## 参考文献

> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation — 以及基础教材 *Static Program Analysis* (Møller & Schwartzbach) 与 *Principles of Abstract Interpretation* (P. Cousot) ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))

---

## 导航

* **上一篇：** [02 — 伽罗瓦连接与 Soundness 基本定理](./02-galois-connections-and-soundness.md)
* **返回上级：** [关卡 11 索引](./README.md)
* **下一篇：** [04 — 拓宽（Widening）、窄化（Narrowing）、状态划分与下近似](./04-widening-narrowing-and-underapproximation.md)
