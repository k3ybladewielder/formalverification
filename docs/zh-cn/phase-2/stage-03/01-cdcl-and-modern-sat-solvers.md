# 01 — CDCL 算法与现代 SAT 求解器

[关卡目录](./README.md) | [下一篇：02 — DPLL(T) 架构与核心 SMT 理论](./02-dpll-t-and-smt-theories.md)

---

设想一个日常工程问题：你在生产服务器上管理 **60 个布尔功能开关（*feature flags*）**，它们之间存在数百条依赖与冲突规则（例如“如果 `flag_cache` 开启且 `flag_strict_auth` 关闭，则 `flag_audit` 必须开启”等）。若尝试暴力枚举所有组合，共有 $2^{60} \approx 1.15 \times 10^{18}$ 种配置——即便在超级计算机上也要耗费数个世纪。而简单的递归试错算法（经典回溯 *backtracking*）也常常陷入停滞：如果真正的冲突仅取决于搜索树顶部选择的两个开关，它却会在中间浪费指数级时间去尝试 40 个无关开关的数百万种组合（即 *thrashing*，颠簸）。

然而，诸如 **CaDiCaL** 或 **Kissat** 这样的现代 SAT 求解器却能在数秒内求解包含**数百万**子句和数十万变量的验证实例 [1, 5, 25]。这场突破源于从经典 **DPLL** 算法向 **CDCL（*Conflict-Driven Clause Learning*，冲突驱动子句学习）**的演进，并结合了避免不必要内存访问的底层数据结构（*Two-Watched Literals*）以及独立可审计的证明证书（`DRAT`/`LRAT`）[5, 25]。

---

## 核心概念与术语

在逐步追踪算法之前，下面从零定义本模块使用的每个术语与符号：

### 1. 布尔搜索基础词汇
* **布尔原子（$x_i$）与文字（$l$）：** 原子是一个只能取真（$\top$ / `1`）或假（$\bot$ / `0`）的变量。**文字**是正原子（$x_i$）或其否定（$\neg x_i$，也写作 $\overline{x_i}$）。
* **子句（$C$）与 CNF：** **子句**是若干文字的逻辑“或”（$\lor$），例如 $(x_1 \lor \neg x_2 \lor x_3)$。当公式是若干子句的逻辑“与”（$\land$）时，称为处于 **CNF（合取范式）**——所有子句必须同时为真。
* **部分赋值（$M$）：** 按时间顺序记录迄今为止假设为真的文字列表（一个按时间序排列的栈）。例如，$M = [x_1^d@1, \neg x_2@1]$ 表示 $x_1$ 在决策层 1 被选为真，而 $x_2$ 在同一决策层被推导为假。
* **决策层（*Decision Level* — `dl`）：** 记录当前栈 $M$ 中处于激活状态的启发式选择（受控“猜测”）数量。
  * **第 `0` 层**仅包含从一开始就必然为真的文字（原始单文字子句），没有任何选择。
  * 每次新决策都会使 `dl` 加 1（`dl + 1`）。我们用 $l^d@k$ 表示在决策层 $k$ **决定**的文字，用 $l@k$ 表示在决策层 $k$ **传播**（被强制推导）的文字。
* **单位子句（Unit Clause）与 BCP（*Boolean Constraint Propagation*，布尔约束传播）：** 给定部分赋值 $M$，当子句 $(l_1 \lor l_2 \lor \dots \lor l_m)$ 中已有 $m - 1$ 个文字在 $M$ 下为假，且唯一剩下的文字 $l_i$ 尚未赋值时，该子句称为**单位子句**。为避免整个公式失败，$l_i$ **必须**为真——因此求解器自动赋值 $l_i = \top$。级联重复这一推导直至不再出现单位子句的过程称为 **BCP** [5, 18]。
* **监听文字 / *Two-Watched Literals*（2WL）：** 由 Chaff 求解器首创并在 MiniSat 中定型的数据结构 [5, 25]。求解器不再统计每条子句中有多少个假文字，而是为每条子句仅挑选**两个文字**进行“监听”。只要这两个被监听文字均未变为假，子句在数学上就不可能拥有 $m-1$ 个假文字——因此求解器在赋值或回退（*backjumping*）时**根本不会访问**该子句 [25]。

### 2. 冲突分析与学习
* **冲突（$\kappa$）与冲突子句：** 当公式中某条子句的*所有*文字在当前赋值 $M$ 下都变为假时发生。
* **蕴含图（*Implication Graph*）：** 记录每次推导“谱系”的有向无环图（DAG）：
  * 每个顶点是一个已赋值文字 $l@dl$。
  * 决策节点（$l^d@dl$）没有入边。
  * 对于由原因子句（*antecedent / reason clause*）$C = (\overline{a_1} \lor \dots \lor \overline{a_r} \lor l)$ 强制推得的传播文字 $l@dl$，存在来自顶点 $a_1, \dots, a_r$（它们的赋值使 $C$ 中其余文字为假）指向 $l@dl$ 的有向边。
  * 终点节点 $\kappa$ 接收来自冲突子句中所有文字之否定的入边。
* **UIP 与 1-UIP（*First Unique Implication Point*，第一唯一蕴含点）：** 在蕴含图中观察当前决策层（`dl`）的顶点。**UIP** 是任何充当“必经瓶颈”的顶点：从最后一次决策 $l^d@dl$ 出发到达冲突 $\kappa$ 的**所有**路径都必须经过它。决策节点 $l^d@dl$ 本身总是（平凡的）UIP；**1-UIP** 是距离冲突 $\kappa$ 最近的 UIP（从 $\kappa$ 反向回溯时遇到的第一个 UIP）[5, 25]。
* **学习子句（*Learned Clause*）与断言子句（*Asserting Clause*）：** 从冲突子句出发反复应用归结步骤直至仅剩**恰好一个**当前决策层的文字（即 1-UIP 的补文字）所推导出的新子句。由于它只包含一个当前层文字，而其余文字均在严格更低的决策层中为假，因此它被称为 *asserting clause*（断言子句）：一旦回退，它会立即变为单位子句！
* **非按时序回跳（*Non-chronological Backjumping*）与断言层（*Assertion Level*）：** 与仅从 `dl` 回退到 `dl - 1` 的 DPLL 不同，CDCL 直接跳转回学习子句中出现的**第二高决策层**（称为 *assertion level*；若学习子句为单文字子句，则跳回第 `0` 层）。断言层与 `dl` 之间的所有决策将被一次性丢弃 [5, 25]。

### 3. 启发式、重启与证明证书
* **VSIDS（*Variable State Independent Decaying Sum*）与 LRB：** 根据变量在近期冲突中出现的频率为其打分的启发式策略（对历史分数周期性施加指数衰减）。借此，引擎优先选择位于当前问题“瓶颈”处的变量 [5]。
* **LBD（*Literal Block Distance*）与重启（*Restarts*）：** **LBD** 度量学习子句中出现了多少个不同的决策层（LBD 越小，子句越“紧凑”且越有价值；LBD = 2 的子句称为“胶水子句” / *glue clause*）。**重启**会清空整个赋值栈 $M$ 并回到第 `0` 层，**但保留所有学习子句**，从而防止早期糟糕的选择锁死搜索（通常采用 Luby 序列或 Glucose 风格的自适应触发器）。
* **子句遗忘（*Clause Deletion*）：** 保留数百万条学习子句会拖慢 BCP。求解器会定期删除很少使用且 LBD 较高的子句。
* **DRAT / LRAT 证明证书：** 当求解结果为 `UNSAT` 时输出的审计文件。它们逐步记录推导（与删除）的子句，使一个极小且独立的验证器（如 `drat-trim` 或 `cake_lpr`）能够确认求解器本身没有缺陷 [5]。
* **MiniSat、Kissat 与 CaDiCaL：** **MiniSat** 是普及 CDCL 的经典教学实现（约 1500 行 C++）；**Kissat** 是面向竞赛高度优化的 C 语言引擎；**CaDiCaL** 是一个现代、整洁且支持增量求解的引擎，例如被 Lean 4 的 `bv_decide` 策略用作底层引擎 [5]。

---

## 1. 从经典 DPLL 到 CDCL 迁移系统

在**经典 DPLL（1962）**中，算法维护一棵按时间顺序展开的二叉树：选择一个变量 $p$，传播单位子句；若发生冲突，则仅撤销最近一次选择。如果真正导致失败的是第 1 层的 $x_1 = \top$，而之后又决定了 $x_2, x_3, \dots, x_{40}$，DPLL 在回退到第 1 层之前会先穷举这 39 个无关变量的全部 $2^{39}$ 种组合！

**CDCL** 用状态迁移系统 $(M, F)$ 取代僵化的搜索树，其中 $M$ 为已赋值文字轨迹，$F$ 为子句库（原始子句 $\cup$ 学习子句）：

$$\text{Decide}: \quad (M, F) \;\Longrightarrow\; (M \, l^d, F) \quad \text{若 } l \notin M \text{ 且 } \overline{l} \notin M$$

* **通俗读法：** 若文字 $l$ 及其否定 $\overline{l}$ 均未出现在当前赋值 $M$ 中，求解器选择 $l$ 为真，将 $l^d$ 追加到 $M$ 末尾，并递增决策层（`dl`）。
* **具体示例：** 设 $F = \{(x_1 \lor x_2), (\neg x_1 \lor x_3)\}$ 且 $M = []$，决定 $x_1 = \top$ 后得到 $M = [x_1^d@1]$。

$$\text{Propagate}: \quad (M, F) \;\Longrightarrow\; (M \, l_C, F) \quad \text{若 } (C \lor l) \in F \text{ 且 } \overline{C} \subseteq M \text{ 且 } l, \overline{l} \notin M$$

* **通俗读法：** 若 $F$ 中存在子句 $(C \lor l)$，使得 $C$ 中所有文字的否定均已在 $M$ 中（即 $C$ 部分全为假）且 $l$ 仍未赋值，则 $l$ 被强制赋值为真，并连同原因子句引用 $C$ 一并记入 $M$。
* **具体示例：** 设 $M = [x_1^d@1]$ 与子句 $(\neg x_1 \lor x_3)$，$\neg x_1$ 的否定为 $x_1 \in M$，因此 $x_3$ 在第 1 层被传播：$M = [x_1^d@1, x_3@1]$。

$$\text{Learn \& Backjump}: \quad (M_{\le k} \, M_{> k}, F) \;\Longrightarrow\; (M_{\le k} \, l'_{D \lor l'}, F \cup \{D \lor l'\})$$

* **通俗读法：** 检测到冲突后，通过 **1-UIP** 割推导出学习子句 $(D \lor l')$，其中 $l'$ 是唯一属于当前层的文字，而 $D$ 中所有文字均在第 $\le k$ 层（断言层 $k$）变为假。将 $(D \lor l')$ 加入 $F$，从栈中擦除第 $k$ 层以上的所有内容（$M_{>k}$），并立即在第 $k$ 层传播 $l'$！
* **具体示例：** 若当前处于第 5 层，学习到 $(\neg x_1 \lor \neg x_4)$，其中 $x_1$ 在第 1 层赋值而 $x_4$ 在第 5 层赋值，则第二高决策层为 $k = 1$。求解器直接从第 5 层跳回第 1 层（一次性丢弃第 2、3、4、5 层！），并在第 1 层传播 $\neg x_4@1$。

---

## 2. 为什么 *Two-Watched Literals*（2WL）能避免遍历子句？

考虑一条包含 5 个文字的子句：$C = (x_1 \lor \neg x_2 \lor x_3 \lor x_4 \lor \neg x_5)$。设想存在 100 万条此类子句，求解器先决定 $x_3 = \bot$，随后又通过 *backjump* 撤销 $x_3$。若为每条子句维护一个 `num_false` 计数器，那么无论是赋值还是撤销，都必须访问所有包含 $x_3$ 的子句！

采用 **Two-Watched Literals** 后：
1. 我们只挑选 2 个被监听文字，例如 $w_1 = x_1$ 与 $w_2 = \neg x_2$。仅将 $C$ 注册到链表 `watch[¬x1]` 与 `watch[x2]` 中（仅当 $w_1$ 或 $w_2$ 变为假时触发）。
2. **核心不变式：** 只要 $w_1$ 和 $w_2$ 都不为假，就至少存在 2 个在 $C$ 中*不为假*的文字——因此 $C$ 不可能是单位子句或冲突子句！
3. 如果 $x_3$ 变为假，**没有任何机制会访问 $C$**！
4. 如果 $w_1 = x_1$ 变为假（$x_1 = \bot$）：
   * 检查另一个被监听文字 $w_2 = \neg x_2$。若 $\neg x_2$ 已经为真，则 $C$ 已被满足——无需任何操作。
   * 否则，扫描 $C$ 寻找另一个不为假的文字（例如 $x_4$）。若找到，则将 $w_1$ 的**指针移动**到 $x_4$ 并退出。
   * 若**不存在**其他非假文字，说明除 $w_2$ 外其余文字全为假！此时若 $w_2$ 未赋值，则**传播 $w_2$**；若 $w_2$ 也为假，则触发**冲突**！
5. ***Backjumping* 的额外红利：** 当回退到更早的决策层并从栈 $M$ 中删除赋值时，**完全无需修改 2WL 指针**！撤销赋值只会将假文字变回未定态，从而自动保持“两个被监听文字均不为假”的不变式。

---

## 3. CDCL 完整手工追踪：蕴含图与 1-UIP 推导

下面我们**逐步追踪**一个包含多个决策层的完整示例，观察蕴含图、1-UIP 割与非按时序回跳是如何协同工作的。

考虑子句集合 $F$：
* $C_1 = (\neg x_1 \lor x_2)$
* $C_2 = (\neg x_1 \lor x_3)$
* $C_3 = (\neg x_4 \lor \neg x_2 \lor x_5)$
* $C_4 = (\neg x_4 \lor x_6)$
* $C_5 = (\neg x_5 \lor \neg x_6 \lor x_7)$
* $C_6 = (\neg x_5 \lor \neg x_7)$

### 逐步执行过程：
1. **第 1 层 — 决策：** 选择 $x_1 = \top$，即 $x_1^d@1$。
   * **BCP：** $C_1 = (\neg x_1 \lor x_2)$ 变为单位子句 $\implies$ 传播 $x_2@1$（原因 $C_1$）。
   * **BCP：** $C_2 = (\neg x_1 \lor x_3)$ 变为单位子句 $\implies$ 传播 $x_3@1$（原因 $C_2$）。
   * 不再有单位子句。栈：$M = [x_1^d@1, x_2@1, x_3@1]$。
2. **第 2 层 — 决策：** 选择 $x_8 = \top$，即 $x_8^d@2$（一个与即将发生的冲突完全无关的变量！）。未发生传播。
3. **第 3 层 — 决策：** 选择 $x_4 = \top$，即 $x_4^d@3$。
   * **$C_3$ 上的 BCP：** 由于 $x_4@3$ 与 $x_2@1$ 均为真，$C_3 = (\neg x_4 \lor \neg x_2 \lor x_5)$ 传播 $x_5@3$（原因 $C_3$）。
   * **$C_4$ 上的 BCP：** $C_4 = (\neg x_4 \lor x_6)$ 传播 $x_6@3$（原因 $C_4$）。
   * **$C_5$ 上的 BCP：** $C_5 = (\neg x_5 \lor \neg x_6 \lor x_7)$ 传播 $x_7@3$（原因 $C_5$）。
   * **$C_6$ 发生冲突：** 在 $C_6 = (\neg x_5 \lor \neg x_7)$ 中，$x_5@3$ 与 $x_7@3$ 均为真——$C_6$ 的两个文字全为假！在决策层 `dl = 3` 发生冲突 $\kappa$。

### 冲突时的蕴含图

```mermaid
flowchart LR
    X1["x1^d @1"] -->|"C1"| X2["x2 @1"]
    X1 -->|"C2"| X3["x3 @1"]
    X8["x8^d @2"]
    X4["x4^d @3"] -->|"C3"| X5["x5 @3（1-UIP！）"]
    X2 -->|"C3"| X5
    X4 -->|"C4"| X6["x6 @3"]
    X5 -->|"C5"| X7["x7 @3"]
    X6 -->|"C5"| X7
    X5 -->|"C6"| K(("冲突 κ"))
    X7 -->|"C6"| K
```

观察当前层（`dl = 3`）的节点：$x_4^d@3$、$x_5@3$、$x_6@3$、$x_7@3$。
* **哪个节点是 1-UIP？** 注意所有从 $x_4^d@3$ 到 $\kappa$ 的路径都经过 $x_4^d@3$，但从 $x_4^d@3$ 出发有两条分支：经由 $x_5@3 \to \kappa$ 与经由 $x_6@3 \to x_7@3 \to \kappa$。因此 $x_5@3$ **并未**出现在经由 $x_6@3$ 的路径上！第 3 层中对所有通往 $\kappa$ 的路径都必经的唯一瓶颈只有 $x_4^d@3$（此处恰好与第 3 层的决策节点重合——下面我们用逆向归结算法来验证这一结果！）。

### 通过逆向归结推导学习子句

我们从冲突子句 $C_{\text{conf}} = C_6 = (\neg x_5 \lor \neg x_7)$ 开始，它包含**两个**第 3 层文字（$\neg x_5$ 与 $\neg x_7$）。只要当前仍存在超过一个第 3 层文字，就按栈 $M$ 中最后赋值的那个文字执行归结：
1. 在栈 $M = [\dots, x_4^d@3, x_5@3, x_6@3, x_7@3]$ 中，出现在 $C_{\text{conf}}$ 里且最后被赋值的是 $x_7@3$（原因子句 $C_5 = \neg x_5 \lor \neg x_6 \lor x_7$）。
   * 将 $(\neg x_5 \lor \neg x_7)$ 与 $(\neg x_5 \lor \neg x_6 \lor x_7)$ 归结以消去 $x_7$：
     $$\text{Resolvente}_1 = (\neg x_5 \lor \neg x_6)$$
   * 当前还剩多少个第 3 层文字？两个（$x_5@3$ 与 $x_6@3$）。继续！
2. 现在最后赋值的第 3 层文字是 $x_6@3$（原因子句 $C_4 = \neg x_4 \lor x_6$）。
   * 将 $(\neg x_5 \lor \neg x_6)$ 与 $(\neg x_4 \lor x_6)$ 归结以消去 $x_6$：
     $$\text{Resolvente}_2 = (\neg x_4 \lor \neg x_5)$$
   * 仍有两个第 3 层文字（$x_4@3$ 与 $x_5@3$）。继续！
3. 现在最后赋值的第 3 层文字是 $x_5@3$（原因子句 $C_3 = \neg x_4 \lor \neg x_2 \lor x_5$）。
   * 将 $(\neg x_4 \lor \neg x_5)$ 与 $(\neg x_4 \lor \neg x_2 \lor x_5)$ 归结以消去 $x_5$：
     $$C_{\text{learned}} = (\neg x_2 \lor \neg x_4)$$
4. **停止！** $C_{\text{learned}} = (\neg x_2 \lor \neg x_4)$ 中有多少个第 3 层文字？**恰好一个：** $\neg x_4$（第 3 层），而 $\neg x_2$ 属于第 **1** 层！

*（注：如果在上述第 1 步中不存在 $x_6$，且 $C_5$ 仅为 $(\neg x_5 \lor x_7)$，那么第 1 步归结就会直接得到仅含 1 个第 3 层文字的 $(\neg x_5)$——这表明 $x_5$ 会成为 1-UIP，从而无需继续回溯到 $x_4$！）*

### 非按时序回跳（*Backjumping*）
* 学习子句为 $C_7 = (\neg x_2 \lor \neg x_4)$。
* $C_7$ 中的最高层为 `3`（$\neg x_4$），而**第二高决策层**（*assertion level*）为 **`1`**（$\neg x_2$）。
* CDCL **直接从第 3 层跳回第 1 层**，同时擦除决策 $x_4^d@3$ 以及无关决策 $x_8^d@2$！
* 在第 1 层中，$x_2@1$ 已经为真，因此 $C_7 = (\neg x_2 \lor \neg x_4)$ **立即变为单位子句**并传播 $\neg x_4@1$！所有依赖 $(x_2 \land x_4)$ 的分支在后续搜索中被一次性剪除。

---

## 4. CDCL 完整循环（流程图）

```mermaid
flowchart TD
    START(["开始：第 0 层 + 初始 BCP"]) --> DEC{"所有变量均已赋值？"}
    DEC -->|"是"| SAT(["返回 SAT + 模型"])
    DEC -->|"否"| PICK["Decide：通过 VSIDS / LRB 选择文字（dl + 1）"]
    PICK --> BCP["基于 Two-Watched Literals 执行 BCP"]
    BCP --> CONF{"检测到冲突 κ？"}
    CONF -->|"否"| DEC
    CONF -->|"是"| DL0{"决策层 == 0？"}
    DL0 -->|"是"| UNSAT(["返回 UNSAT + DRAT/LRAT 证明"])
    DL0 -->|"否"| ANALYZE["分析蕴含图（1-UIP）"]
    ANALYZE --> LEARN["添加学习子句 + Backjump 至 Assertion Level"]
    LEARN --> RESTART{"触发重启 / 清理条件？"}
    RESTART -->|"是"| DO_RST["Restart（保留学习子句）/ 缩减高 LBD 子句"]
    DO_RST --> BCP
    RESTART -->|"否"| BCP
```

---

## 5. DIMACS CNF 格式与 CaDiCaL / MiniSat 实战

SAT 求解器读取文本格式的 **DIMACS CNF**。第一条非注释行为 `p cnf <num_vars> <num_clauses>`，随后的每一行以空格分隔整数并以 `0` 结尾（正数表示 $x_i$，负数表示 $\neg x_i$）：

```text
c Exemplo simples: (x1 OR x2) AND (NOT x1 OR x3) AND (NOT x2 OR NOT x3)
p cnf 3 3
1 2 0
-1 3 0
-2 -3 0
```

### 完整 Python 生成器：图着色 + Tseitin 编码 + 对称性破缺

下面的程序为完全图 $K_4$（4 个两两相连的顶点）生成两个 DIMACS 实例：$k=3$ 种颜色时无解（`UNSAT`），$k=4$ 种颜色时有解（`SAT`）。同时还包含链式 `XOR` 电路的线性 **Tseitin** 编码示例，以避免指数爆炸 [4, 25]：

```python
def encode_k_coloring(
    num_vertices: int,
    edges: list[tuple[int, int]],
    k: int,
    path: str,
    break_symmetry: bool = True,
) -> None:
    """Codifica k-coloracao de grafo em DIMACS CNF com quebra opcional de simetria."""
    def var(v: int, c: int) -> int:
        return v * k + c + 1  # Variaveis 1 .. num_vertices * k

    clauses: list[list[int]] = []

    # 1. At-Least-One: cada vertice v tem pelo menos uma cor
    for v in range(num_vertices):
        clauses.append([var(v, c) for c in range(k)])

    # 2. At-Most-One (pares): cada vertice v tem no maximo uma cor
    for v in range(num_vertices):
        for c1 in range(k):
            for c2 in range(c1 + 1, k):
                clauses.append([-var(v, c1), -var(v, c2)])

    # 3. Restricao de aresta: u e v adjacentes nao podem ter a mesma cor
    for u, v in edges:
        for c in range(k):
            clauses.append([-var(u, c), -var(v, c)])

    # 4. Quebra de simetria: fixa vertice 0 na cor 0 (corta k! permutacoes)
    if break_symmetry and num_vertices > 0 and k > 0:
        clauses.append([var(0, 0)])

    num_vars = num_vertices * k
    with open(path, "w", encoding="utf-8") as f:
        f.write(f"c {k}-coloring V={num_vertices} E={len(edges)}\n")
        f.write(f"p cnf {num_vars} {len(clauses)}\n")
        for cl in clauses:
            f.write(" ".join(map(str, cl)) + " 0\n")


def encode_tseitin_xor(a: int, b: int, out: int) -> list[list[int]]:
    """Clausulas de Tseitin para out <-> (a XOR b): apenas 4 clausulas lineares."""
    return [
        [-out, -a, -b],
        [-out, a, b],
        [out, -a, b],
        [out, a, -b],
    ]


if __name__ == "__main__":
    k4_edges = [(0, 1), (0, 2), (0, 3), (1, 2), (1, 3), (2, 3)]
    encode_k_coloring(4, k4_edges, 3, "k4_3col.cnf")
    encode_k_coloring(4, k4_edges, 4, "k4_4col.cnf")
    print("Gerados k4_3col.cnf (UNSAT) e k4_4col.cnf (SAT).")
```

### 命令与带注释的预期输出

```bash
python3 gen_coloring.py
cadical k4_4col.cnf
cadical k4_3col.cnf k4_3col.drat
drat-trim k4_3col.cnf k4_3col.drat
```

**CaDiCaL** 的典型输出示例：
```text
c --- [ resolving ] ----------------------------------------------------------
s SATISFIABLE
v 1 -2 -3 -4 -5 6 -7 -8 -9 -10 11 -12 -13 -14 -15 16 0
c conflicts:                 0   (    0.00 /sec)
c propagations:             16   ( 16000.0 /sec)
```
* 如何解读 `v 1 -2 -3 -4 ... 16 0`：每个正整数都是在找到的模型中取真的变量！此处 `1`（$v_0$ 取颜色 0）、`6`（$v_1$ 取颜色 1）、`11`（$v_2$ 取颜色 2）与 `16`（$v_3$ 取颜色 3）为真，构成了 $K_4$ 的一个合法 4-着色方案。
* 对于 `k4_3col.cnf`，CaDiCaL 输出 `s UNSATISFIABLE` 并将证明证书写入文件 `k4_3col.drat`。随后 `drat-trim` 审计每一步推导并输出 `s VERIFIED`，即便 CaDiCaL 的启发式存在缺陷，也能从数学上确保不可满足性真实成立 [5]。

---

## 常见陷阱

1. **使用朴素分配律而非 Tseitin 变换：** 直接利用分配律展开 $(a_1 \land b_1) \lor \dots \lor (a_n \land b_n)$ 会在求解器尚未开始工作前就制造出 $2^n$ 条子句。务必使用 **Tseitin 变换**（为每个子表达式引入一个辅助变量）以保持线性规模 [4, 25]。
2. **对大定义域使用二次规模的 *At-Most-One* 编码：** 为 $N = 10\,000$ 个取值生成两两互斥对 $-\!x_i \lor -\!x_j$ 会产生约 $5 \times 10^7$ 条子句。当 $N \approx 20$ 以上时，应改用 $\mathcal{O}(N)$ 规模的顺序计数器（*sequential counter*）或二进制编码。
3. **在组合问题中忘记对称性破缺：** 如果颜色 $\{0, 1, 2, 3\}$ 或服务器 $\{S_1, \dots, S_k\}$ 之间可互换，求解器可能会探索同一次失败的 $k!$ 个等价变体。固定第一个元素的取值（`var(0, 0)`）可将冲突次数降低数个数量级。
4. **在关键系统中不经证书校验就轻信 `UNSAT`：** 激进的预处理/中处理（*inprocessing*）技术在竞赛中偶有罕见缺陷。在关键流水线中应要求生成并校验 **DRAT/LRAT** 证明证书 [5]。

---

## 实验指导（第 5 周）

1. 安装 **CaDiCaL**（或 **MiniSat**）以及 `drat-trim` [5]。
2. 修改上面的 Python 脚本，以 DIMACS CNF 形式求解 *N-Queens*（$N = 8, 12, 20$）或带依赖关系的任务调度问题。
3. 在 CaDiCaL 上对比启用与禁用对称性破缺时的冲突数与耗时，并对比包含 15 个 `XOR` 的表达式分别采用分配律编码与 Tseitin 编码的差异 [4, 5]。
4. 为 `k4_3col.cnf`（或鸽巢原理实例 $PHP_{n}^{n+1}$）生成 DRAT 证明证书，并使用 `drat-trim` 完成校验。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[4]** Formal verification - University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[18]** Automated Reasoning - Stanford Encyclopedia of Philosophy ([Artigo](https://plato.stanford.edu/archives/fall2016/entries/reasoning-automated/))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Texto](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
