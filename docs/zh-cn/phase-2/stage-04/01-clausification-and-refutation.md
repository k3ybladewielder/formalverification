# 01 — 子句化与反驳饱和证明

[关卡目录](./README.md) | [下一篇：02 — 有序归结与叠加演算（Superposition）](./02-ordered-resolution-and-superposition.md)

---

假设你需要自动证明权限系统或数学库中的一条性质：*“每个用户至少拥有一把有效密钥；拥有有效密钥的人能够完成认证；Alice 是一名用户；因此，存在一把可以让 Alice 完成认证的密钥。”*

如果我们试图在无穷域（如字符串或整数）上穷举所有可能的用户和密钥来验证它，暴力算法永远不会终止。另一方面，如果我们把嵌套量词（$\forall$ 与 $\exists$ 混用）直接交给传统 SMT 求解器，*E-matching* 可能会返回 `unknown`，因为它不知道该如何“凭空构造”出正确的存在见证项 [6]。**自动定理证明器（ATP）**通过将所有公式转换为统一的无量词格式（**子句化 / Clausification**），并运行**反驳饱和（*saturation by refutation*）**循环直至推导出显式矛盾（$\square$），从而攻克了这一难题 [17, 19]。

---

## 核心概念与术语

* **反驳证明（$\Gamma \cup \{\neg C\}$）：** 我们不是尝试从公理 $\Gamma$ 直接构造出 $C$ 的证明，而是把公理 $\Gamma$ 与**猜想的否定**（$\neg C$）放在一起，试图证明这个集合是不可能同时成立的（即*不可满足*）。
* **一阶子句（First-Order Clause）：** 正文字或负文字的析取（$\lor$），例如 $\neg \text{User}(X) \lor \text{Auth}(X)$。按惯例，**子句中的所有变量都隐式地受全称量词（$\forall$）约束**，且不同子句之间的变量作用域相互独立。
* **子句化（*Clausification*）：** 将包含 $\rightarrow, \leftrightarrow, \neg, \forall, \exists$ 的任意公式转化为扁平子句集的句法变换序列，同时保持**等可满足性（equisatisfiability）** [17, 19]。
* **Miniscoping：** 在进行 Skolem 化*之前*，将量词（$\forall$ 与 $\exists$）尽可能向公式语法树内部推进的技术，用以缩减 Skolem 函数的元数（参数个数）。
* **Skolem 函数 / Skolem 常量：** 算法为消除存在量词（$\exists y$）而新引入的符号 [19]：
  * 若 $\exists y$ **不**处于任何 $\forall$ 的作用域内，则变为一个固定的 **Skolem 常量**（例如 `sk_c`）。
  * 若 $\exists y$ 处于 $\forall x_1, \dots, x_k$ 的作用域内，则 $y$ 的取值可能取决于 $x_1, \dots, x_k$——因此 $y$ 变为 **Skolem 函数** $sk(x_1, \dots, x_k)$！
* **结构化子句化（FOL 中的 Tseitin 变换）：** 若公式包含大量 `↔`（*当且仅当*）或跨 `∧` 的 `∨`，直接应用分配律会使子句数量呈指数级爆炸。结构化子句化为内部子公式引入辅助谓词 $def(x_1, \dots, x_k)$，使规模保持线性增长 [17, 19]。
* **Herbrand 域（$H_U$）与 Herbrand 基（$H_B$）：**
  * $H_U$ 是利用问题中的常量和函数所能拼接出的**所有无变量项（*ground* terms）**的集合（若初始没有常量，则人为补充一个虚拟常量 $a$）[18, 19]。
  * $H_B$ 是将问题中的谓词应用于 $H_U$ 中的项所能构成的**所有无变量原子**的集合。
* **Herbrand 定理：** 一阶子句集 $S$ 不可满足，当且仅当存在一个**有限的**由 $S$ 的 *ground* 实例（将变量替换为 $H_U$ 中的项）组成的子集在命题逻辑上不可满足 [18, 19]。
* **最一般合一子（MGU）与提升（*Lifting*）：** 合一算法无需从 $H_U$ 中盲猜项，而是找出使两个文字完全相同的最小代换 $\theta$。这一机制将无穷多条 *ground* 证明“提升”（*lifting*）为一条符号化的推理规则 [18, 19]。
* ***Occurs Check* 与变量隔离（*Standardizing Apart*）：** *Standardizing apart* 在合一前对每条子句中的变量重新命名，以防名称冲突；*occurs check* 阻止如 $X \mapsto f(X)$ 这类不可能成立的循环代换。
* **饱和（Saturation）与子句包含（*Subsumption*）：** 在循环中不断应用推理规则，直至推导出 $\square$（**反驳成功**）或再也无法产生新推理（**饱和集合**）。*Subsumption* 会删除那些已被更一般子句覆盖的较弱子句 [17, 19]。

---

## 1. 子句化的数学规则

一阶逻辑（FOL）中反驳证明的基石是：

$$\Gamma \models C \quad \Longleftrightarrow \quad \Gamma \cup \{\neg C\} \text{ 不可满足}$$

* **通俗读法：** 猜想 $C$ 是公理 $\Gamma$ 的必然逻辑推论，当且仅当无法同时满足 $\Gamma$ 中的所有公理以及 $C$ 的否定。
* **具体示例：** 若 $\Gamma = \{\text{Human}(\text{socrates}),\; \forall x.\,(\text{Human}(x) \rightarrow \text{Mortal}(x))\}$ 且 $C = \text{Mortal}(\text{socrates})$，则将 $\neg \text{Mortal}(\text{socrates})$ 与 $\Gamma$ 合并会产生矛盾。

为了将否定符号向内推至原子层面（否定范式 — NNF），我们使用量词对偶恒等式：

$$\neg (\forall x.\, \varphi) \;\equiv\; \exists x.\, (\neg \varphi) \qquad \text{以及} \qquad \neg (\exists x.\, \varphi) \;\equiv\; \forall x.\, (\neg \varphi)$$

* **通俗读法：** 否定“对所有 $x$ 都满足 $\varphi$”，等价于“至少存在一个 $x$ 使 $\varphi$ 为假”；否定“存在一个 $x$ 满足 $\varphi$”，等价于“对所有 $x$ 来说 $\varphi$ 都为假”。
* **具体示例：** 否定猜想“存在一把 Alice 拥有且有效的密钥”（$\neg \exists k.\, (\text{Owns}(\text{alice}, k) \land \text{Valid}(k))$），将变成“对任意密钥 $k$，要么 Alice 不拥有它，要么它无效”（$\forall k.\, (\neg \text{Owns}(\text{alice}, k) \lor \neg \text{Valid}(k))$）。

### Skolem 化中的关键陷阱：$\forall x \exists y$ 对比 $\exists y \forall x$
* **$\forall x.\, \exists y.\, \text{KeyOf}(x, y)$：** *“每个用户 $x$ 都有某把密钥 $y$。”* 不同用户的密钥可以不同！因此 $y$ 依赖于 $x$，化为函数 **$sk(x)$**：$\forall x.\, \text{KeyOf}(x, sk(x))$。
* **$\exists y.\, \forall x.\, \text{MasterKey}(y, x)$：** *“存在同一把万能钥匙 $y$ 能打开所有用户 $x$ 的门。”* 此处 $y$ 在 $x$ 之前选定并对所有人通用！因此 $y$ 化为固定**常量** **$c$**：$\forall x.\, \text{MasterKey}(c, x)$。

---

## 2. 完整实战演练：子句化 + 合一 + 反驳

下面我们用完整的 ATP 流水线来证明本模块开篇引用的性质。

**公理（$\Gamma$）：**
* $A_1$: $\forall x.\, \bigl(\text{User}(x) \rightarrow \exists k.\, (\text{Key}(k) \land \text{Owns}(x, k))\bigr)$
* $A_2$: $\forall k.\, (\text{Key}(k) \rightarrow \text{Valid}(k))$
* $A_3$: $\text{User}(\text{alice})$

**猜想（$C$）：** $\exists k.\, (\text{Owns}(\text{alice}, k) \land \text{Valid}(k))$

### 第 1 步 — 否定猜想（$\neg C$）并重命名变量
构造 $S_0 = \{A_1, A_2, A_3, \neg C\}$，并确保每个量词使用互不相同的变量名：
* $A_1$: $\forall x.\, \bigl(\neg \text{User}(x) \lor \exists k_1.\, (\text{Key}(k_1) \land \text{Owns}(x, k_1))\bigr)$
* $A_2$: $\forall k_2.\, (\neg \text{Key}(k_2) \lor \text{Valid}(k_2))$
* $A_3$: $\text{User}(\text{alice})$
* $\neg C$: $\neg \exists k_3.\, (\text{Owns}(\text{alice}, k_3) \land \text{Valid}(k_3))$

### 第 2 步 — 将 $\neg C$ 化为否定范式（NNF）
利用 $\neg \exists$ 与德摩根律把 $\neg$ 推入 $\neg C$ 内部：
$$\neg C \;\equiv\; \forall k_3.\, (\neg \text{Owns}(\text{alice}, k_3) \lor \neg \text{Valid}(k_3))$$

### 第 3 步 — Skolem 化（配合 *Miniscoping*）
在 $A_1$ 中，$\exists k_1$ 位于 $\forall x$ 的作用域之内。我们用 Skolem 函数 **`sk(x)`** 替换 $k_1$：
* $A_1$: $\forall x.\, \bigl(\neg \text{User}(x) \lor (\text{Key}(sk(x)) \land \text{Owns}(x, sk(x)))\bigr)$
*（注意 $\neg C$ 已变为 $\forall k_3$，因此**不会**生成 Skolem 函数！）*

### 第 4 步 — 前束范式（PNF）、消去 $\forall$ 并分配为 CNF
将 $\forall$ 移至最外层、省略 $\forall$ 前缀，并在 $A_1$ 中对 $\land$ 分配 $\lor$：
* **子句 1**（来自 $A_1$ 左分支）：$\neg \text{User}(x_1) \lor \text{Key}(sk(x_1))$
* **子句 2**（来自 $A_1$ 右分支）：$\neg \text{User}(x_2) \lor \text{Owns}(x_2, sk(x_2))$
* **子句 3**（来自 $A_2$）：$\neg \text{Key}(k_2) \lor \text{Valid}(k_2)$
* **子句 4**（来自 $A_3$）：$\text{User}(\text{alice})$
* **子句 5**（来自 $\neg C$）：$\neg \text{Owns}(\text{alice}, k_3) \lor \neg \text{Valid}(k_3)$

*（注：若 $A_1$ 还包含 10 个带 `↔` 的子公式，ATP 会通过结构化子句化引入辅助谓词 `def(x)` 来避免爆炸：$\neg \text{User}(x) \lor \text{def}(x)$、$\neg \text{def}(x) \lor \text{Key}(sk(x))$、$\neg \text{def}(x) \lor \text{Owns}(x, sk(x))$。）*

### 第 5 步 — 逐步计算合一（Martelli–Montanari）与反驳推导
算法如何求得两个文字的 MGU？看一个合一演示：
* 我们想合一 $P(X, f(a))$ 与 $P(g(Y), f(Y))$：
  1. 分解 $P$：$\{X \stackrel{?}{=} g(Y),\; f(a) \stackrel{?}{=} f(Y)\}$。
  2. 消去 $X$：$\theta = \{X \mapsto g(Y)\}$，剩余 $\{f(a) \stackrel{?}{=} f(Y)\}$。
  3. 分解 $f$：$\{a \stackrel{?}{=} Y\}$。
  4. 定向与消去：$Y \mapsto a$。回代入 $X \mapsto g(Y)$，得 $\theta = \{X \mapsto g(a),\; Y \mapsto a\}$！
  5. *（若遇到 $X \stackrel{?}{=} f(X)$，则 **occurs check** 会立刻报错失败，因为 $X$ 出现在 $f(X)$ 内部。）*

现在对我们的问题应用二元归结 + MGU：
1. 归结**子句 1**与**子句 4**（$\theta_1 = \{x_1 \mapsto \text{alice}\}$）：
   $$\text{子句 6}: \;\text{Key}(sk(\text{alice}))$$
2. 归结**子句 2**与**子句 4**（$\theta_2 = \{x_2 \mapsto \text{alice}\}$）：
   $$\text{子句 7}: \;\text{Owns}(\text{alice}, sk(\text{alice}))$$
3. 归结**子句 3**与**子句 6**（$\theta_3 = \{k_2 \mapsto sk(\text{alice})\}$）：
   $$\text{子句 8}: \;\text{Valid}(sk(\text{alice}))$$
4. 归结**子句 5**与**子句 7**（$\theta_4 = \{k_3 \mapsto sk(\text{alice})\}$）：
   $$\text{子句 9}: \;\neg \text{Valid}(sk(\text{alice}))$$
5. 归结**子句 8**与**子句 9**：
   $$\text{子句 10}: \;\square \quad (\text{空子句！})$$

### 本例的 Herbrand 域 $H_U$ 是什么？
子句签名包含一个常量（`alice`）与一个一元函数（`sk`）。因此 $H_U$ 是无穷集：
$$H_U = \{\text{alice},\; sk(\text{alice}),\; sk(sk(\text{alice})),\; sk(sk(sk(\text{alice}))),\; \dots\}$$
Herbrand 基 $H_B$ 包含将 `User`、`Key`、`Owns`、`Valid` 应用于上述项所形成的所有原子。根据 **Herbrand 定理**，只需实例化 $x_1 = x_2 = \text{alice}$ 且 $k_2 = k_3 = sk(\text{alice})$——即仅用 5 个 *ground* 实例组成的有限集合——就足以产生命题逻辑矛盾 [18, 19]！

---

## 3. 饱和循环与冗余消除

```mermaid
flowchart TD
    S0["S0 = 公理 Gamma U {NOT 猜想 C}"] -->|"重命名 -> NNF -> Skolem -> PNF -> CNF"| CL["初始子句集 S"]
    CL --> LOOP{"饱和循环"}
    LOOP -->|"挑选子句并合一（MGU）"| INF["生成新推理（归结 / 叠加）"]
    INF --> RED["消除冗余（重言式 / Subsumption）"]
    RED --> CHECK{"推导出空子句 □？"}
    CHECK -->|"是"| REF(["UNSAT -> 定理得证！"])
    CHECK -->|"否"| SATCHECK{"是否仍有未生成的非冗余推理？"}
    SATCHECK -->|"是"| LOOP
    SATCHECK -->|"否"| SAT(["子句集已饱和 -> 猜想为假 / 存在模型"])
```

### 实践中的 *Subsumption*（前向 vs. 后向）
| 情形 | 子句库中的子句（$S$） | 新生成的子句（$N$） | 证明器动作 |
| :--- | :--- | :--- | :--- |
| **Forward Subsumption（前向包含）** | $C = \text{User}(x)$ | $N = \text{User}(\text{alice}) \lor \text{Guest}(y)$ | 由于 $\{x \mapsto \text{alice}\}$ 使 $C\sigma \subseteq N$，$N$ 更弱 $\implies$ **丢弃 $N$**！ |
| **Backward Subsumption（后向包含）** | $D = \text{User}(\text{bob}) \lor \text{Admin}(z)$ | $N = \text{User}(x)$ | $N$ 比 $D$ 更强 $\implies$ **删除 $D$** 并保留 $N$！ |
| **重言式消除（Tautology）** | — | $N = \neg \text{Key}(x) \lor \text{Key}(x)$ | 恒真 $\implies$ **立即丢弃 $N$**。 |

---

## 常见陷阱

1. **在否定猜想*之前*进行 Skolem 化：** 否定操作 $\neg C$ 必须在子句化**之前**执行。如果你先把 $C = \exists k.\, P(k)$ Skolem 化为 $P(c)$ 再取反为 $\neg P(c)$，你就把 $\forall k.\,\neg P(k)$ 偷换成了 $\neg P(c)$——这将彻底破坏证明的可靠性（*soundness*）！
2. **忘记变量隔离（*standardizing apart*）：** 若直接用同一个变量名 $x$ 尝试合一 $\neg P(x) \lor Q(x)$ 与 $P(f(x))$，会在 *occurs check* 上失败（$x \stackrel{?}{=} f(x)$），而实际上隔离命名后 $x_1 \mapsto f(x_2)$ 完全可以正常合一！
3. **误以为不终止就是 ATP 的缺陷：** FOL 是**半可判定（semi-decidable）**的（Church–Turing 定理）：若猜想为假且仅存在无穷反例模型，饱和循环就会无限生成子句（$sk(\text{alice}), sk(sk(\text{alice})), \dots$）。因此我们需要并行运行有限模型搜索器（**Mace4**）[5, 31]。

---

## 实验指导

1. 手工将下列公式转换为子句形式（分步展示 NNF、*miniscoping* 与 Skolem 化）：
   * $\forall x.\, (\text{Node}(x) \rightarrow \exists y.\, \text{Edge}(x, y))$
   * $\exists x.\, \forall y.\, \text{Rel}(x, y)$
   * 猜想的否定：$\forall x.\, \exists y.\, (P(x) \rightarrow Q(x, y))$
2. 手工使用二元归结 + MGU 对祖先传递关系问题推导出 $\square$：$\text{Parent}(\text{ana}, \text{bia})$、$\text{Parent}(\text{bia}, \text{caio})$、$\forall x, y.\,(\text{Parent}(x, y) \rightarrow \text{Anc}(x, y))$、$\forall x, y, z.\,(\text{Anc}(x, y) \land \text{Anc}(y, z) \rightarrow \text{Anc}(x, z))$，猜想 $\text{Anc}(\text{ana}, \text{caio})$。
3. 为包含常量 `zero`、一元函数 `s(_)` 与二元函数 `add(_, _)` 的签名构造出 Herbrand 域 $H_U$ 的前 5 个元素。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[18]** Automated Reasoning - Stanford Encyclopedia of Philosophy ([Artigo](https://plato.stanford.edu/archives/fall2016/entries/reasoning-automated/))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notas](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
