# 03 — Given Clause 算法、Vampire（AVATAR/ALASCA）与 E Prover

[关卡目录](./README.md) | [上一篇：02 — 有序归结与叠加演算（Superposition）](./02-ordered-resolution-and-superposition.md) | [下一篇：04 — TPTP 格式与公理一致性健全性检查](./04-tptp-and-axiom-sanity-checks.md)

---

仅仅拥有叠加演算规则（模块 02）还不足以告诉计算机**如何管理搜索过程**：运行 10 秒后，证明器可能已经生成了 **50,000 条子句**。如果它随机组合这些子句，就会丧失完备性；如果它永远只挑最短的子句而无限期忽略一条对证明至关重要的长度为 12 的子句，就会永远卡死；而如果它收到包含互不连通“或”分量的子句（如 $P(x) \lor Q(y) \lor R(z)$）或算术不等式（$\forall x.\, x > 0 \rightarrow f(x) > f(x-1)$），纯叠加演算就会遭受组合爆炸。

所有主流现代 ATP——**Vampire**、**E Prover** 与 **Prover9**——都围绕 ***Given Clause* 算法**组织搜索核心，利用项索引结构在微秒级查找合一目标；而在 Vampire 中，还进一步借助 **AVATAR** 与 **ALASCA** 极大增强了搜索能力 [5, 6, 17, 19]。

---

## 核心概念与术语

* ***Given Clause* 算法：** 将子句划分为两个不相交集合的核心饱和循环 [17, 19]：
  * ***Passive*（未处理集合）：** 初始子句或新生成、正等待被选中的子句。
  * ***Active*（已处理集合）：** 已经被选为 *given clause*、且彼此之间已完成所有可能推理的子句。
* **公平性（*Fairness*）— 权重与年龄比率：** 如果算法*总是*挑符号最少的子句（句法权重最小），那么反驳证明所需的一条稍大子句可能会被永远饿死（*starvation*）。为保证完备性，ATP 按 **weight/age 比率**交替挑选（例如：每选 5 条权重最小的子句，就强制从 FIFO 队列中选 1 条最老的子句！）[17, 19]。
* **项索引（*Term Indexing*）：** 基于树的专用数据结构（如 *Discrimination Trees* 与 *Substitution Trees*），允许在无需逐条扫描 100,000 条子句的情况下，迅速定位 *Active* 中所有能与给定项合一的子句！
* **Otter 循环对比 Discount 循环：** *Given Clause* 算法的两种主要工程变体 [17, 19]：
  * **Otter 循环：** *Active* 与 *Passive* 都会进入索引以化简新子句（前向/后向解调与 *subsumption*）。它能更早清理冗余，但会耗费大量内存和 CPU 去索引数百万条可能永远不会被选中的 *Passive* 子句。
  * **Discount 循环：** **仅将 *Active*** 放入化简索引！*Passive* 中的子句待在紧凑队列中不做索引，直到被选中为止。它在大型问题上快得多且更省资源（Vampire 与 E Prover 的默认模式）。
* **Vampire：** 由 Andrei Voronkov 与 Laura Kovács 开发、连续 15 年领跑 **CASC** 竞赛的自动定理证明器 [5, 17, 19]。
* **AVATAR（*Advanced Vampire Architecture for Theories and Resolution*）：** 将 **SAT/SMT** 求解器集成到叠加循环中，对不共享变量的各个子句分量执行拆分（*split*）——使叠加引擎只面对极小的子句，并将布尔分支选择与 *ground* 理论交由 SAT/SMT 处理 [6, 17]。
* **ALASCA 与结构归纳：** Vampire 近期集成的演算模块，将叠加演算直接与**量化线性算术**及面向列表/自然数的自动**结构归纳**规则结合起来 [6, 17]。
* **E Prover：** 由 Stephan Schulz 开发的开源等词证明器，以高度模块化及利用机器学习自动选择搜索策略（*strategy learning*）而闻名 [5, 28]。
* **Prover9 / Mace4：** 经典组合工具，其中 **Prover9** 搜索一阶证明，而 **Mace4** 并行搜索**有限反例**（大小为 $1, 2, 3, \dots$ 的模型）[5]。

---

## 1. *Active* 与 *Passive* 的演化：Otter 循环对比 Discount 循环

```mermaid
flowchart TD
    INIT["Passive = 初始子句；Active = {}"] --> EMPTY{"Passive 为空？"}
    EMPTY -->|"是"| SAT(["已饱和：公理可满足！"])
    EMPTY -->|"否"| PICK["从 Passive 挑选 Given Clause G（权重 / 年龄）"]
    PICK --> SIMP_G["使用 Active 对 G 执行前向化简"]
    SIMP_G -->|"冗余 / 重言式"| EMPTY
    SIMP_G -->|"存活"| BACK["使用 G 对 Active 执行后向化简"]
    BACK --> MOVE["将 G 移入 Active（索引 G！）"]
    MOVE --> GEN["在 G 与 Active 之间生成推理（叠加 / 归结）"]
    GEN --> BOT{"是否生成空子句 □？"}
    BOT -->|"是"| UNSAT(["反驳完成：Theorem！"])
    BOT -->|"否"| PUSH["化简新子句并插入 Passive"]
    PUSH --> EMPTY
```

### 分步追踪实战中的 *Active* 对比 *Passive*
考虑 `Passive` 中的 5 条初始子句：
* `1`: $P(a)$（权重 2） | `2`: $\neg P(x) \lor Q(x)$（权重 4） | `3`: $f(a) = b$（权重 3）
* `4`: $\neg Q(a) \lor R(f(a))$（权重 5） | `5`: $\neg R(b)$（权重 2）

追踪其演化过程（按最小权重选取；对比 **Discount** 与 **Otter**）：

| 迭代 | *Given* $G$ | **Discount** 中的动作 | **Otter** 中的差异 | 步后 `Active` | 步后 `Passive` |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0（初始）** | — | 全部未建索引 | 一开始全部建索引 | `{}` | `{1, 5, 3, 2, 4}` |
| **1** | `1: P(a)` | 将 `1` 移入 `Active` | 相同 | `{1}` | `{5, 3, 2, 4}` |
| **2** | `5: ¬R(b)` | 与 `1` 无冲突 | 相同 | `{1, 5}` | `{3, 2, 4}` |
| **3** | `3: f(a) = b` | 将 `3` 移入 `Active`；**`Passive` 中的 `4` 保持原封不动！** | **Otter** 用 `3` 直接重写 *`Passive` 中的* `4` 为 `¬Q(a)∨R(b)`（权重从 5 降至 4！） | `{1, 5, 3}` | `{2, 4}`（Otter 中为权重 4 的 `4'`） |
| **4** | `2: ¬P(x)∨Q(x)` | 将 `2` 与 `Active` 中的 `1` 归结 $\implies$ 生成 **`6: Q(a)`**（权重 2） | 相同 | `{1, 5, 3, 2}` | `{6: Q(a), 4}` |
| **5** | `6: Q(a)` | 将 `6` 移入 `Active` | 相同 | `{1, 5, 3, 2, 6}` | `{4}` |
| **6** | `4: ¬Q(a)∨R(f(a))` | 对照 `Active` 中的 `3` 执行**前向解调**，将入口处的 `4` 重写为 `¬Q(a)∨R(b)`，与 `6` 归结得 `R(b)`，再与 `5` 归结 $\to$ **$\square$**！ | `4'` 早已化简完毕；直接归结 $\to$ **$\square$**！ | — | **反驳成功！** |

由此可见为何 **Discount** 在大规模问题上胜出：当 `Passive` 中堆有 500,000 条子句时，Otter 会把 90% 的内存与时间花在索引和重写那些永远不会被选中的子句上；而 Discount 将化简推迟到子句被正式提升的那一刻 [17, 19]！

---

## 2. AVATAR 与 ALASCA 在 Vampire 中的精确工作原理

### A. **AVATAR**（SAT/SMT *Splitting*）完整推演
考虑包含两个或多个不共享变量的分量的子句：

$$\forall x, y.\; \bigl(P(x) \lor Q(y) \lor R(a)\bigr) \;\Longleftrightarrow\; \bigl(\forall x.\, P(x)\bigr) \;\lor\; \bigl(\forall y.\, Q(y)\bigr) \;\lor\; R(a)$$

* **通俗读法：** “对任意 $x$ 与任意 $y$，$P(x)$ 或 $Q(y)$ 或 $R(a)$ 成立”在逻辑上完全等价于“要么 $P(x)$ 对所有 $x$ 成立，要么 $Q(y)$ 对所有 $y$ 成立，要么 $R(a)$ 为真”——因为 $x$ 与 $y$ 并未混合出现在同一文字中！
* **带 AVATAR 的分步证明轨迹：**
  假设我们同时拥有子句：$\neg P(c)$、$\neg Q(d) \lor S(d)$、$\neg S(d)$ 与 $\neg R(a)$。
  1. **Splitting：** AVATAR 在内部 SAT 引擎中创建 3 个布尔变量：$b_1 \leftrightarrow \forall x.\, P(x)$、$b_2 \leftrightarrow \forall y.\, Q(y)$、$b_3 \leftrightarrow R(a)$，并将布尔子句 $(b_1 \lor b_2 \lor b_3)$ 交给 SAT。
  2. **SAT 分支 1（$b_1 = \top$）：** SAT 选择 $b_1 = \top$。叠加核心**仅收到单位子句 $P(x) \text{ [b1]}$**！
  3. **分支 1 矛盾：** 叠加引擎将 $P(x) \text{ [b1]}$ 与 $\neg P(c)$ 归结并推导出 $\square \text{ [b1]}$。AVATAR 将学习子句 **`¬b1`** 发送回 SAT 引擎！
  4. **SAT 分支 2（$b_1 = \bot, b_2 = \top$）：** SAT 执行 *backjumping*，强制 $\neg b_1$ 并选择 $b_2 = \top$。叠加引擎收到 $Q(y) \text{ [b2]}$，与 $\neg Q(d) \lor S(d)$ 及 $\neg S(d)$ 归结 $\implies$ $\square \text{ [b2]}$。AVATAR 学习 **`¬b2`**！
  5. **SAT 分支 3（$b_3 = \top$）：** SAT 传播 $b_3 = \top$（$b_1 \lor b_2 \lor b_3$ 中唯一剩下的文字）；叠加引擎收到 $R(a) \text{ [b3]}$，与 $\neg R(a)$ 冲突 $\implies$ 学习 **`¬b3`**！
  6. **收尾：** SAT 引擎现在拥有 $(b_1 \lor b_2 \lor b_3) \land \neg b_1 \land \neg b_2 \land \neg b_3 \implies$ **`UNSAT` -> 定理得证！** [6, 17]

*（如果结合 Z3 启用 **AVATAR Modulo Theories**，像 `x + 1 < y` 这样的 *ground* 文字会直接留在 Z3 中，而量化部分则在 Vampire 中运行 [6]！）*

### B. **ALASCA** + 结构归纳在 Vampire 中的作用
在将量词与线性算术结合的 `tff` 问题中（例如已知 $f(0) = 0$ 与 $\forall x.\, f(x + 1) = f(x) + 2$，证明 $\forall x : \text{Int}.\; (x \ge 0 \rightarrow f(x) \ge x)$），传统叠加演算无法理解 `+` 与 `>=`，而 E-matching 也会卡住。Vampire 的 **ALASCA**（*Abstraction-based Linear Arithmetic Superposition Calculus*）模块将**线性算术消元规则直接集成进叠加演算**，并在整数和代数类型（列表、树）上自动触发**结构归纳模式** [6, 17]！

---

## 3. 可运行实战示例：Vampire 与 E Prover

以 TPTP `fof` 语法保存文件 `group_inv.p`：

```prolog
% group_inv.p — Inverso do produto em teoria de grupos
fof(assoc, axiom,    ![X, Y, Z]: mult(mult(X, Y), Z) = mult(X, mult(Y, Z))).
fof(left_id, axiom,  ![X]: mult(e, X) = X).
fof(left_inv, axiom, ![X]: mult(inv(X), X) = e).

fof(inv_prod, conjecture, inv(mult(a, b)) = mult(inv(b), inv(a))).
```

在两个引擎上运行：
```bash
# Vampire com prova TPTP e comparativo Discount + AVATAR
vampire --proof tptp -sa discount -av on  -t 10 group_inv.p
vampire --proof tptp -sa discount -av off -t 10 group_inv.p

# E Prover com estrategia automatica e formato TSTP
eprover --auto --tstp-format --cpu-limit=10 group_inv.p
```

**Vampire** 与 **E Prover** 的带注释预期输出：
```text
# Vampire:
% SZS status Theorem for group_inv
% SZS output start Proof for group_inv
...
cnf(c42,plain,( $false ),inference(forward_demodulation,[],[c39,c41])).
% SZS output end Proof for group_inv
% Active clauses: 18 | Generated clauses: 64 | Success in time 0.004 s

# E Prover:
# Proof found!
% SZS status Theorem for group_inv
# Initial clauses    : 4
# Processed clauses  : 22
# Generated clauses  : 71
```

---

## 常见陷阱

1. **仅用单一固定策略测试 ATP：** 在实际问题中，请使用组合策略模式（**`vampire --mode casc`** 或 **`eprover --auto-schedule`**），它们会在短时间片内自动轮换数十种 KBO/LPO、Otter/Discount 与 AVATAR 组合 [17, 28]。
2. **不设超时（`-t` / `--cpu-limit`）直接运行：** 若猜想为假，FOL 可能陷入无限搜索。务必设置时间上限，并并行运行 **Mace4** 或 `vampire --mode casc_sat` [5, 31]。
3. **混淆 `SZS status Satisfiable` 与 `Theorem`：** 当文件中存在 `conjecture` 时，证明成功的标志是 **`Theorem`**（而在纯 `cnf` 文件中为 **`Unsatisfiable`**）。

---

## 实验指导（第 7 周与第 8 周第 1 部分）

1. 安装 **Vampire**、**E Prover** 与 **Prover9 / Mace4** [5]。
2. 用 `fof` 编码并求解：单位元唯一性、逆元唯一性、$(a \cdot b)^{-1} = b^{-1} \cdot a^{-1}$ 以及格公理。
3. 在 Vampire 中对比 `-sa otter` 与 `-sa discount` 的 `Processed/Active clauses` 与 `Generated clauses`，并在 E Prover 中测试 `--auto-schedule` [17, 19, 28]。
4. 在一个包含多分量析取或算术 `tff` 的问题上，对比 `-av on` 与 `-av off` 的性能表现 [6, 17]。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[28]** Experiments with Strategy Learning for E Prover ([PDF](https://lat.inf.tu-dresden.de/tcs-auth/proceedings/IJCAR12/proceedings/107512.pdf))
* **[30]** The Vampire Diary - ResearchGate ([Link](https://www.researchgate.net/publication/393948274_The_Vampire_Diary))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notas](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
