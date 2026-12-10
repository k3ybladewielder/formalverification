# 02 — 有序归结与叠加演算（Superposition）

[关卡目录](./README.md) | [上一篇：01 — 子句化与反驳饱和证明](./01-clausification-and-refutation.md) | [下一篇：03 — Given Clause 算法、Vampire（AVATAR/ALASCA）与 E Prover](./03-given-clause-vampire-e-prover.md)

---

试想一个纯归结证明器（模块 01）如何去证明代数或代码中的一条简单等式：*“若 $a = b$ 且 $b = c$，又有 $f(g(a)) = d$，请证明 $f(g(c)) = d$”*。若没有对等词（`=`）的专门支持，你必须显式地向子句库中添加全套等词公理：
* 自反性：$x = x$
* 对称性：$x = y \rightarrow y = x$
* 传递性：$x = y \land y = z \rightarrow x = z$
* 针对**每一个**函数和谓词的同余性：$x = y \rightarrow f(x) = f(y)$、$x = y \rightarrow g(x) = g(y)$ 等。

其后果是灾难性的：对称性公理会变成镜像等式的无穷生成器（$a = b \leadsto b = a \leadsto a = b$），而传递性公理会把数据库中的*任意*一对等式强行组合，在几秒钟内就用数百万条子句淹没证明器！由 Bachmair 与 Ganzinger 在 20 世纪 90 年代提出的**叠加演算（Superposition Calculus）**彻底解决了这一瓶颈：它将等词直接内建进引擎推理规则，并利用**项序（KBO 与 LPO）**强迫所有重写始终沿严格递减的单一方向推进——同时完整保留反驳完备性 [6, 17, 19]。

---

## 核心概念与术语

* **有序归结（*Ordered Resolution*）：** 对二元归结的精化，为每条子句中的文字施加序关系：仅允许在子句的**极大文字（maximal literal）**上（或被**选择函数 `sel`** 显式标记的负文字上）执行归结 [17, 19]。
* **简化序（Simplification Ordering，$\succ$）：** 一种用于比较两个项的严格规则（判断 $s \succ t$，即“项 $s$ 比 $t$ 严格更复杂/更大”），须满足 4 条数学性质 [17, 19]：
  1. **良基性（Well-founded）：** 不存在无穷降链 $t_1 \succ t_2 \succ t_3 \succ \dots$（保证化简必然终止！）。
  2. **上下文单调性：** 若 $s \succ t$，则 $f(\dots, s, \dots) \succ f(\dots, t, \dots)$。
  3. **代换稳定性：** 对任意代换 $\sigma$，若 $s \succ t$，则 $s\sigma \succ t\sigma$。
  4. **子项性质（Subterm property）：** 任何复合项都严格大于其任意真子项（例如 $f(x) \succ x$）。此外，在无变量项（*ground* terms）上，$\succ$ 是**全序**（任意两个不同项均可比较）。
* **KBO（*Knuth–Bendix Ordering*）：** 基于为每个符号和变量分配正数值**权重**（$w(f), w(x) \ge w_0 > 0$）及符号优先级（precedence）的简化序。它首先比较两项的总权重；若权重相等（且每个变量在左端出现的次数不少于右端），则比较根符号优先级，再从左到右按字典序逐个比较子项 [17, 19]。
* **LPO（*Lexicographic Path Ordering*）：** **不带权重**的简化序，仅依赖函数符号间的**优先级层次**（例如 $\text{inv} \succ m \succ e$）以及在子项上的结构递归 [17, 19]。当一侧复制变量（如分配律）时尤为有效。
* **叠加规则（Superposition / 有序调解 Paramodulation）：** 处理等词的核心规则：利用定向等式（$l = r$ 且 $l\theta \succ r\theta$），在另一条子句的较大一侧的非变量子项位置上**将 $l$ 替换为 $r$** [17, 19]。
* **解调重写（*Demodulation*）：** **破坏性简化**规则（直接删掉旧子句！）。若存在可定向的单位等式 $l = r$（$l\sigma \succ r\sigma$），则将其他子句中出现的任意 $l\sigma$ 就地重写为 $r\sigma$，用更小的新子句替代旧子句 [17, 19]。

---

## 1. 叠加演算的推理规则（原理与示例）

我们将任意谓词 $P(\vec{t})$ 视作布尔等式 $P(\vec{t}) = \top$，因此每个正文字均形如 $s = t$，每个负文字均形如 $s \neq t$ [17, 19]。记号 $s[u]$ 表示“在特定位置包含子项 $u$ 的项 $s$”，而 $s[r]$ 表示将该处的 $u$ 替换为 $r$ 后的结果。

### A. 叠加规则（右叠加与左叠加）
$$\frac{C \lor l = r \qquad D \lor s[u] \bowtie t}{(C \lor D \lor s[r] \bowtie t)\theta} \qquad \text{其中 } \bowtie \in \{=, \neq\},\; u \notin \mathcal{V},\; \theta = \text{mgu}(l, u)$$

* **通俗读法：** 若第一条子句断言“$C$ 或 $l = r$”，第二条子句断言“$D$ 或 $s$（包含一个**不是**自由变量的子项 $u$）与 $t$ 具有关系 $\bowtie$”，且存在 MGU $\theta$ 将 $l$ 与 $u$ 合一，则可将 $u$ 替换为 $r$ 推导出新子句——**前提是**遵守三条排序锁：
  1. $l\theta \not\preceq r\theta$（仅从**较大**的一侧 $l$ 向**较小**的一侧 $r$ 重写，绝不反向！）。
  2. $s[u]\theta \not\preceq t\theta$（仅在第二个等式较大的一侧实施重写）。
  3. 参与推理的文字必须是各自子句中的**极大文字**（或被选中的负文字）。
* **为何禁止 $u$ 是变量（$u \notin \mathcal{V}$）？** 考虑规则 $x \cdot e = x$。若允许在变量 $x$ 内部匹配 $l = r$，就可以在变量自身内部无限次嵌套应用该规则（`((x * e) * e) * e ...`）而原地踏步！禁止在变量上叠加可直接切断组合爆炸，并保持反驳完备性 [17, 19]。

### B. 有序归结与有序因子化
$$\frac{C \lor A \qquad D \lor \neg B}{(C \lor D)\theta} \quad (\theta = \text{mgu}(A, B)) \qquad\qquad \frac{C \lor A_1 \lor A_2}{(C \lor A_1)\theta} \quad (\theta = \text{mgu}(A_1, A_2))$$

* **通俗读法：**
  * *有序归结：* 仅当应用 $\theta$ 后 $A$ 与 $\neg B$ 均为极大（或被选中）文字时，才将两条子句归结。
  * *有序因子化：* 若一条子句包含两个同号且可合一的文字，则将两者合并为单一文字。
* **具体示例（为何必须有因子化）：** 考虑 $\{P(x) \lor P(y),\; \neg P(u) \lor \neg P(v)\}$。若仅使用二元归结，组合两条子句只会永远生成 $P(y) \lor \neg P(v)$（依然有 2 个文字！），永远无法得到 $\square$！对 $P(x) \lor P(y)$ 应用因子化（$\theta = \{y \mapsto x\}$）得到 $P(x)$；对第二条应用因子化得到 $\neg P(u)$；随后归结两者即得 $\square$！

### C. 等词反射消去（Equality Resolution）
$$\frac{C \lor s \neq t}{C\theta} \quad (\theta = \text{mgu}(s, t))$$

* **通俗读法：** 若某子句含有一条自相矛盾的不等式 $s \neq t$，且 $s$ 与 $t$ 可通过 $\theta$ 合一，则该不等式在 $\theta$ 下必为假，可从子句中消去，仅保留 $C\theta$。
* **具体示例：** 对于 $P(a) \lor f(x) \neq f(b)$ 无法合一；但对于 $P(a) \lor f(x) \neq f(a)$，在 $\theta = \{x \mapsto a\}$ 下消去不等式后仅剩 $P(a)$！

---

## 2. KBO 对比 LPO 实战：具体计算表

下面使用一致权重 $w = 1$ 的 **KBO** 以及优先级 $\text{ack} \succ \text{mult} \succ \text{add} \succ \text{inv} \succ m \succ e$ 来检验 4 组经典等式：

| 等式（$L = R$） | **KBO** 分析（权重均为 1） | **LPO** 分析（$\text{inv} \succ m$, $\text{mult} \succ \text{add}$） | 哪一个定向更优？ |
| :--- | :--- | :--- | :--- |
| `m(m(x,y),z) = m(x,m(y,z))` | 权重 5 vs 5；变量相同；第 1 参数 `m(x,y)` (3) > `x` (1) $\implies L \succ R$ | 根相同（`m`）；第 1 参数 `m(x,y)` $\succ x$（子项性质）$\implies L \succ R$ | 平手：两者均定向为 $L \to R$ |
| `inv(m(x,y)) = m(inv(y),inv(x))` | 权重 4 vs 5 $\implies$ **反向定向（$R \to L$）**！ | 根 `inv` $\succ$ `m` 且 `inv(m(x,y))` $\succ$ `inv(y), inv(x)` $\implies L \succ R$ | **LPO** 将 `inv` 向叶节点下推！ |
| `mult(x, add(y,z)) = add(mult(x,y), mult(x,z))` | 变量 `x` 在 $L$ 中出现 **1 次**、在 $R$ 中出现 **2 次** $\implies$ **KBO 失败**（不可比）！ | 根 `mult` $\succ$ `add` 且 $L \succ \text{mult}(x,y), \text{mult}(x,z)$ $\implies L \succ R$ | 在分配律上 **LPO** 不可或缺！ |
| `ack(s(m), 0) = ack(m, s(0))` | 权重相等；字典序比较第 1 参数 `s(m) > m` $\implies L \succ R$ | 根相同；第 1 参数 `s(m)` $\succ m$ $\implies L \succ R$ | 两者均定向为 $L \to R$ |

*（关于 KBO 的说明：在 `inv(m(x, y))` 一例中，KBO 只有在将优先级最高的一元符号权重设为 $w(\text{inv}) = 0$ 时才能定向 $L \succ R$，这在 KBO 定义中是允许的 [17, 19]。）*

---

## 3. 叠加演算完整分步推演：证明 `m(x, e) = x`

假设一个群仅由**左公理**刻画：
* **(A1)** 结合律：$m(m(x_1, y_1), z_1) = m(x_1, m(y_1, z_1))$
* **(A2)** 左单位元：$m(e, x_2) = x_2$
* **(A3)** 左逆元：$m(\text{inv}(x_3), x_3) = e$

我们要证明右单位元**猜想**：$\forall x.\; m(x, e) = x$。
否定该猜想（$\exists x.\, m(x,e) \neq x$）并用新鲜常量 $c$ 进行 Skolem 化：
* **(N1)** $m(c, e) \neq c$

在 KBO（权重 1，$\text{inv} \succ m \succ e \succ c$）下，(A1)、(A2)、(A3) 全部从**左向右**定向！请追踪直至 $\square$ 的精确 6 步推导：

1. **(A3) 对 (A1) 叠加：**
   * 在 (A1) 较大一侧中，子项 $u = m(x_1, y_1)$ 通过 $\theta_1 = \{x_1 \mapsto \text{inv}(x_3),\; y_1 \mapsto x_3\}$ 匹配 $l = m(\text{inv}(x_3), x_3)$。
   * 将 $u$ 替换为 $r = e$：$m(e, z_1) = m(\text{inv}(x_3), m(x_3, z_1))$。
   * **用 (A2) 解调**（$m(e, z_1) \to z_1$）并按 $l \succ r$ 重定向：
     $$\mathbf{(C1)}\quad m(\text{inv}(x_3), m(x_3, z_1)) = z_1$$

2. **(A3) 在 (C1) 内部叠加：**
   * 在 (C1) 中，子项 $u = m(x_3, z_1)$ 通过 $\theta_2 = \{x_3 \mapsto \text{inv}(x_4),\; z_1 \mapsto x_4\}$ 匹配 (A3) $m(\text{inv}(x_4), x_4) = e$。
   * 将 $u$ 替换为 $e$：
     $$\mathbf{(C2)}\quad m(\text{inv}(\text{inv}(x_4)), e) = x_4$$

3. **(C2) 在 (C1) 内部叠加并消去双重逆元：**
   * 将 (C1) 重命名为 $m(\text{inv}(x_5), m(x_5, z_5)) = z_5$，用 (C2) 的较大一侧 $m(\text{inv}(\text{inv}(x_4)), e) = x_4$ 通过 $\theta_3 = \{x_5 \mapsto \text{inv}(\text{inv}(x_4)),\; z_5 \mapsto e\}$ 匹配子项 $u = m(x_5, z_5)$：
     $$\mathbf{(C3)}\quad m(\text{inv}(\text{inv}(\text{inv}(x_4))), x_4) = e$$
   * 随后在 Vampire 的实际推导链中，再次利用 (C1) 与 (A3)（令 $x_3 \mapsto \text{inv}(\text{inv}(x_4))$ 等结合消去）即可直接导出双重逆元消去律 $\text{inv}(\text{inv}(x)) = x$（**C4**）！
4. **用 (C4)（$\text{inv}(\text{inv}(x)) \to x$）解调 (C2)：**
   * 在 (C2) $m(\text{inv}(\text{inv}(x_4)), e) = x_4$ 中将 $\text{inv}(\text{inv}(x_4))$ 重写为 $x_4$，得到：
     $$\mathbf{(C5)}\quad m(x_4, e) = x_4$$
5. **用 (C5) 解调 (N1)：**
   * 将 $m(c, e) \neq c$ 重写为：$c \neq c$。
6. **等词反射消去：**
   * 消去 $c \neq c$，直接推导出 **$\square$**！

```mermaid
flowchart LR
    EQ["等式：inv(mult(x,y)) = mult(inv(y), inv(x))"] --> ORD{"通过 KBO / LPO 比较两侧"}
    ORD -->|"LPO：inv >> mult"| DIR1["定向：inv(mult(x,y)) -> mult(inv(y), inv(x))"]
    ORD -->|"KBO 等权重"| DIR2["定向：mult(inv(y), inv(x)) -> inv(mult(x,y))"]
    DIR1 & DIR2 --> DEMOD["解调重写并删除较大子句"]
```

---

## 4. 生成规则对比简化规则

每个基于叠加演算的 ATP 都严格把推理规则划分为两大类 [17, 19]：
1. **生成规则（*Generating*）：** 叠加（Superposition）、有序归结、因子化、反射消去。它们在保留原有子句的同时产生**新**子句。
2. **简化规则（*Simplifying*）：** 解调重写（*Demodulation*，利用单位等式重写）、*Subsumption*、重言式删除。它们用按序 $\succ$ 严格更小的版本**替换或删除**旧子句！

---

## 常见陷阱

1. **交换律公理 $x \cdot y = y \cdot x$：** 没有任何 KBO 或 LPO 能够对所有变量定向 $x \cdot y \succ y \cdot x$，因为互换 $x$ 与 $y$ 会反转结果！演算本身依然完备（*有序重写*对于不同的 *ground* 项依然有效，例如 $b \cdot a \succ a \cdot b$），但不能用简单解调删除 $x \cdot y = y \cdot x$。
2. **允许在变量上执行叠加（$u \in \mathcal{V}$）：** 这会制造无穷无尽的无用推理，却不会带来任何完备性收益。
3. **LPO 优先级倒置：** 把基础构造符（如 `s` 或 `+`）排在递归函数（如 `mult` 或 `ack`）之上，会使递归定义反向定向——导致项无限展开而非化简归约。

---

## 实验指导

1. 在 KBO 对比 LPO 表中验证：为何在 KBO 下设置 $w(\text{inv}) = 0$（并将 $\text{inv}$ 置于最高优先级）能够定向 $\text{inv}(m(x, y)) \succ_{\text{KBO}} m(\text{inv}(y), \text{inv}(x))$，同时不违反良基性条件。
2. 结合 **(A3)**、**(C1)** 与 **(C2)** 显式写出推导出 $\text{inv}(\text{inv}(x)) = x$ 的完整叠加步骤。
3. 在群论问题上对比运行 `vampire --proof tptp -to kbo` 与 `-to lpo`，统计两种项序下各自生成的子句数量。

---

## 参考文献

* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
