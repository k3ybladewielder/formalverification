# 01 — 一阶逻辑、等词与语义解释

[关卡目录](./README.md) | [下一篇：02 — 合一算法与最一般合一子（MGU）](./02-unification-and-mgu.md)

---

假设你想为一个针对长度为 `n` 的数组 `arr` 进行二分查找或排序的函数编写一条简单的契约：

> *“对于 `0` 到 `n - 2` 之间的**每一个**下标 `i`，都有 `arr[i] <= arr[i + 1]`。”*

试着仅用关卡 01 的命题逻辑来写出这句话！你做不到——除非你事先知道 `n` 的固定值（例如 `n = 4`），然后手工创建一堆孤立变量 `arr0_le_arr1`、`arr1_le_arr2`、`arr2_le_arr3`。如果明天 `n` 变成 `1,000`，或者 `n` 是一个编译期未知的参数，命题逻辑就会彻底束手无策，因为它根本没有**个体对象**、**函数**（`arr[i]`、`i + 1`）以及**量词**（“对所有 `i`”、“存在一个 `x`”）的概念。

**带等词的一阶逻辑（FOL，*First-Order Logic*）**正好解决了这一局限 [1, 19]。几乎所有工业级规约语言与自动证明工具——如 SMT-LIB（Z3/cvc5）、Dafny、ACSL（Frama-C）和 TPTP（Vampire）——都构建于 FOL 或其直接扩展之上 [1, 19]。

---

## 核心概念与术语

* **签名 $\Sigma = (\mathcal{F}, \mathcal{P}, \text{ar})$：** 问题的带类型“词汇表”。$\mathcal{F}$ 是**函数**符号集合（如 `soma`、`pai_de`，以及元数为 0 的常量如 `0` 和 `pi`）；$\mathcal{P}$ 是**谓词/关系**符号集合（如 `Maior`、`Par`、`Ordenado`）；$\text{ar}$ 指定每个符号接收多少个参数（即其**元数**）。
* **项（$t$）vs. 公式（$\varphi$）：** 最根本的语法区分！
  * **项（Term）**（$t ::= x \mid f(t_1, \dots, t_n)$）指代论域中的某个**对象/数据**（如 `x + 1` 或 `pai(joao)`）。项**本身没有真假之分**。
  * **公式（Formula）**表示一条**布尔断言**（`True` 或 `False`），由原子公式 $P(t_1, \dots, t_n)$ 或 $t_1 = t_2$ 通过 $\neg, \land, \lor, \rightarrow, \forall, \exists$ 连接而成。
  * *黄金法则：* 绝不能写成 `soma(x, P(y))`（把公式塞进函数参数），也不能写成 `∀ x. x + 1`（$\forall$ 的体部必须是布尔断言，而不能是一个数字！）。
* **量词（$\forall$ 与 $\exists$）：**
  * $\forall x.\, \varphi$（“对所有 $x$，$\varphi$ 成立”）：断言 $\varphi$ 对论域中的**所有**对象都为真。
  * $\exists x.\, \varphi$（“存在 $x$ 使得 $\varphi$ 成立”）：断言论域中至少有**一个**对象能使 $\varphi$ 为真。
* **自由变量 vs. 约束变量：** 处于 $\forall x$ 或 $\exists x$ 作用域（*scope*）内的 $x$ 出现称为**约束变量**（只是局部参数名，就像 `for i in ...` 循环中的 `i`）。未落在任何 $x$ 量词作用域内的出现则为**自由变量**（如同全局变量）。
* **子集记号（$A \subseteq B$）与笛卡尔积（$D^n$）：** $A \subseteq B$ 读作“$A$ 是 $B$ 的子集”（$A$ 中每个元素也都在 $B$ 中）。$D^n$ 是由 $D$ 中元素构成的所有 $n$ 元组的集合（例如，若 $D = \{1, 2\}$，则 $D^2 = \{(1,1), (1,2), (2,1), (2,2)\}$）。
* **$\Sigma$-结构或 Tarski 语义解释（$\mathcal{M} = (D, \mathcal{I})$）：** 赋予语法符号具体意义的“具体世界”。$D$ 是非空对象集合（**论域**），而 $\mathcal{I}$ 是把每个函数符号 $f$ 映射为真实函数 $\mathcal{I}(f) : D^n \to D$、把每个谓词符号 $P$ 映射为成真元组集合 $\mathcal{I}(P) \subseteq D^n$ 的解释映射。
* **未解释符号（Uninterpreted Symbol）：** 语义解释**未**事先固定的函数或谓词（如 `f` 或 `hash`），仅需遵循“作为确定性数学函数”这一条性质 [1, 19]。
* **已解释符号（Interpreted Symbol）：** 遵循某背景理论所强加固定规则的函数或谓词（例如整数算术中的 `+`、`*`、`<`）[1]。
* **$\alpha$-变换（$\alpha$-conversion）：** 对约束变量进行安全重命名（例如将 $\forall y.\, P(y)$ 改为 $\forall z.\, P(z)$），正如在不改变程序语义的前提下重命名函数的局部参数。

---

## 1. 实践中的 Tarski 语义（具体论域 $D = \{1, 2, 3\}$）

在求值公式之前，先直观对比**项**与**公式**在抽象语法树（AST）上的差异：

```mermaid
flowchart TD
    F["公式: ∀x. (Maior(soma(x, 1), x))"] --> Q["量词 ∀x"]
    Q --> Pred["谓词 Maior(_, _) — 返回真/假"]
    Pred --> T1["项: soma(x, 1) — 返回 D 中的对象"]
    Pred --> T2["项: x — 返回 D 中的对象"]
    T1 --> X1["变量 x"]
    T1 --> C1["常量 1 (元数 0)"]
```

在命题逻辑中，真值赋值只给每个字母分配 `True` 或 `False`。而在 FOL 中，像 $\forall x \, \exists y.\, R(x, y)$ 这样的公式脱离上下文既不真也不假：它取决于所选择的**世界** $\mathcal{M} = (D, \mathcal{I})$！

给定结构 $\mathcal{M} = (D, \mathcal{I})$ 与自由变量指派 $\sigma : \mathcal{V} \to D$（其中 $\sigma[x \mapsto d]$ 表示“保持 $\sigma$ 其余映射不变，仅将 $x$ 的值改为 $d$”）：

$$\mathcal{M}, \sigma \models \forall x.\, \varphi \quad \Longleftrightarrow \quad \text{对所有 } d \in D,\; \mathcal{M}, \sigma[x \mapsto d] \models \varphi$$
$$\mathcal{M}, \sigma \models \exists x.\, \varphi \quad \Longleftrightarrow \quad \text{存在至少一个 } d \in D \text{ 使得 } \mathcal{M}, \sigma[x \mapsto d] \models \varphi$$

**如何用通俗语言阅读：** “在世界 $\mathcal{M}$ 和环境 $\sigma$ 下，‘对所有 $x$，$\varphi$’为真，当且仅当把论域 $D$ 里的每一个元素 $d$ 依次代入 $x$ 进行测试，$\varphi$ 全部通过。而‘存在 $x$，$\varphi$’只要在 $D$ 中至少找到一个通过测试的 $d$ 即为真。”

### 在 $D = \{1, 2, 3\}$ 上的分步求值示例
定义一个包含一元函数 $s(x)$ 和二元谓词 $R(x, y)$ 的签名。我们构造如下具体世界 $\mathcal{M} = (D, \mathcal{I})$：
* **论域：** $D = \{1, 2, 3\}$
* **函数 $\mathcal{I}(s)$：** $1 \mapsto 2,\; 2 \mapsto 3,\; 3 \mapsto 3$ *（可把 $s(x)$ 理解为“上限截断为 3 的后继步”）*。
* **谓词 $\mathcal{I}(R)$：** $\{(1, 2),\; (2, 3),\; (3, 3)\}$ *（可把 $R(x, y)$ 理解为“存在有向边 $x \to y$”）*。
* **初始环境：** $\sigma = \{z \mapsto 2\}$ *（仅用于自由变量）*。

让我们在这个精确的世界里逐步求值**四条**不同的公式：

| 公式 | 在 $D = \{1, 2, 3\}$ 上的分步求值 | 结果（$\mathcal{M}, \sigma \models \varphi$？） |
| :--- | :--- | :---: |
| **1. $\forall x \, \exists y.\, R(x, y)$** | 对 $x=1$，可选 $y=2 \in \mathcal{I}(R)$；对 $x=2$，可选 $y=3$；对 $x=3$，可选 $y=3$。全部通过！ | **真**（$\top$） |
| **2. $\exists y \, \forall x.\, R(x, y)$** | $y=1$ 在 $(1,1)$ 失败；$y=2$ 在 $(2,2)$ 失败；$y=3$ 在 $(1,3) \notin \mathcal{I}(R)$ 失败。没有单个 $y$ 能服务所有 $x$！ | **假**（$\bot$） |
| **3. $\forall x.\, R(x, s(x))$** | $x=1 \Rightarrow R(1, 2)$（$\top$）；$x=2 \Rightarrow R(2, 3)$（$\top$）；$x=3 \Rightarrow R(3, 3)$（$\top$）。 | **真**（$\top$） |
| **4. $\exists x.\, R(z, x) \land (x = z)$** | 由于 $z$ 是**自由变量**，读取 $\sigma(z) = 2$。需要找 $x$ 满足 $(2, x) \in \mathcal{I}(R)$ 且 $x = 2$，但 $(2, 2) \notin \mathcal{I}(R)$！ | **假**（$\bot$） |

对比第 1 行与第 2 行：把量词顺序从 $\forall x \, \exists y$ 对调为 $\exists y \, \forall x$，会把一句真话彻底变成假话！用日常语言说：*“每个人都有一位母亲”*（$\forall x \, \exists y$）为真；*“存在唯一一位女性是所有人的母亲”*（$\exists y \, \forall x$）为假。

### 变量捕获（可视化解析）
将公式中的自由变量 $x$ 代换为项 $t$（记作 $\varphi[x \mapsto t]$）时，必须严防**变量捕获（Variable Capture）**！考虑：

$$\varphi = \exists y.\; (x \neq y) \qquad \text{（“对于当前的 } x \text{，存在某个不同于它的元素 } y \text{”）}$$

如果我们试图直接把自由变量 $x$ 替换为项 $y$（另一个外部变量）：

```text
错误（朴素直接代换）：
  (∃ y. x != y)[x |-> y]  ===>  ∃ y. (y != y)   <-- 自由的 'y' 被 ∃y 捕获了！
                                                    含义瞬间篡改为恒假（FALSE）！

正确（先执行 α-变换）：
  1. 将约束变量 y 重命名为 z：   ∃ z. (x != z)
  2. 再执行代换 [x |-> y]：      ∃ z. (y != z)  <-- 原语义完好无损！
```

### 将自然语言需求翻译为 FOL（4 个经典模式与常见陷阱）
初学者编写 FOL 规约时最常犯的错误之一，就是在量词内部混用 $\rightarrow$ 与 $\land$：
1. **“所有学生都修微积分”（$\forall$ 配 $\rightarrow$，绝不配 $\land$）：**
   * **正确：** $\forall x.\; (\text{学生}(x) \rightarrow \text{修微积分}(x))$ *“对所有 $x$，**如果** $x$ 是学生，那么修微积分”*。
   * **致命错误：** $\forall x.\; (\text{学生}(x) \land \text{修微积分}(x))$ 断言了**宇宙里的万物**（包括石头和数字！）全都是学生！
2. **“有学生修微积分”（$\exists$ 配 $\land$，绝不配 $\rightarrow$）：**
   * **正确：** $\exists x.\; (\text{学生}(x) \land \text{修微积分}(x))$ *“存在至少一个 $x$，既是学生**又**修微积分”*。
   * **致命错误：** $\exists x.\; (\text{学生}(x) \rightarrow \text{修微积分}(x))$ 会因为存在一只*不是*学生的小狗而平凡地成立（前件为假导致 $\rightarrow$ 为真）！
3. **“不同元素具有不同像”（单射函数）：**
   $$\forall x, y.\; (x \neq y) \rightarrow \big(f(x) \neq f(y)\big) \quad \equiv \quad \forall x, y.\; \big(f(x) = f(y)\big) \rightarrow (x = y)$$
4. **“存在唯一一个满足性质 $P$ 的元素”（$\exists! x.\, P(x)$）：**
   $$\exists x.\; \Big(P(x) \;\land\; \forall y.\; \big(P(y) \rightarrow y = x\big)\Big)$$
   *（存在一个满足 $P$ 的 $x$，且任何同样满足 $P$ 的 $y$ 都必须等于 $x$。）*

### 在 $D = \{1, 2, 3\}$ 上实测 $\forall x.\, (P(x) \rightarrow Q(x))$ vs. $\forall x.\, (P(x) \land Q(x))$
为了彻底告别混淆，请在 $D = \{1, 2, 3\}$ 上以 $\mathcal{I}(P) = \{2\}$（*“只有 2 是偶素数”*）和 $\mathcal{I}(Q) = \{2, 3\}$ 进行求值：
* **使用 $\rightarrow$：$\forall x.\, (P(x) \rightarrow Q(x))$**
  * $x = 1$：$1 \notin \mathcal{I}(P)$（前件为假 $\rightarrow$ **虚真成立**！）。
  * $x = 2$：$2 \in \mathcal{I}(P)$ 且 $2 \in \mathcal{I}(Q)$（**为真**！）。
  * $x = 3$：$3 \notin \mathcal{I}(P)$（**虚真成立**！）。
  * **结果：** **$\top$**（*“所有 $P$ 也都是 $Q$”*）。
* **使用 $\land$：$\forall x.\, (P(x) \land Q(x))$**
  * 在 $x = 1$ 处立即失败，因为 $1 \notin \mathcal{I}(P)$！**结果：** **$\bot$**。

---

## 2. 等词、未解释符号（EUF）vs. 已解释符号（LIA）

原生等词（$=$）在 FOL 中享有特殊地位：每个世界 $\mathcal{M}$ 都必须将其解释为真正的等价关系（自反、对称、传递），并遵守**同余公理（Congruence Axioms）** [1, 19]：

$$\forall x, y.\; (x = y) \rightarrow \big(f(\dots, x, \dots) = f(\dots, y, \dots)\big)$$
$$\forall x, y.\; (x = y) \rightarrow \big(P(\dots, x, \dots) \leftrightarrow P(\dots, y, \dots)\big)$$

**如何用通俗语言阅读：** “如果 $x$ 和 $y$ 是同一个对象，那么对 $x$ 应用任意函数 $f$（或检验任意谓词 $P$）得到的结果与对 $y$ 完全相同——纯数学函数是确定性的。”

### 工程实战差异：验证工程中的 EUF vs. LIA
假设你需要验证一段真实代码中的两条性质 [1]：
1. **EUF（*Equality with Uninterpreted Functions*，带等词的未解释函数）情形：**
   `if (a == b) { assert(sha256(a) == sha256(b)); }`
   我们需要把 `sha256` 算法成千上万轮的比特运算全部建模出来吗？**完全不需要！** 该性质成立仅仅因为 `sha256` 是确定性的：相同输入必得相同输出。将 `sha256` 视为**未解释符号** $f$ 后，$(a = b) \rightarrow (f(a) = f(b))$ 仅凭同余公理就能在微秒级判定完毕！
2. **LIA（*Linear Integer Arithmetic*，线性整数算术）情形：**
   `if (x > 0) { assert(x + 1 > 1); }`
   如果我们把 `+` 和 `>` 当成未解释符号，验证器就能捏造一个荒诞的世界，其中 $1 = 1$，$x = 2$，$\mathcal{I}(+)(2, 1) = 0$ 且 $\mathcal{I}(>)(0, 1) = \bot$——从而返回一个虚假反例！由于证明依赖于整数加法和大小关系的真实数学定律，我们必须使用 LIA 理论中的**已解释符号** [1]。

### 基于同余性的分步证明（EUF）
假设编译器优化了两个表达式，而我们要在完全不知晓 `f` 和 `g` 具体实现的前提下，证明以下前提与否定缺陷的合取式是 **UNSAT**：
$$a = b \quad \land \quad f(a) = c \quad \land \quad g(c) \neq g(f(b))$$
1. 由 $a = b$ 以及函数 $f$ 的同余公理，推导出 **$f(a) = f(b)$**。
2. 由 $f(a) = c$ 及等词的对称性与传递性，推导出 **$c = f(b)$**。
3. 接着对函数 $g$ 应用同余公理，由 $c = f(b)$ 推导出 **$g(c) = g(f(b))$**。
4. 这与前提 $g(c) \neq g(f(b))$ 直接矛盾！因此为 **UNSAT**——无论 `f` 和 `g` 内部究竟计算什么，该编译器优化都绝对合法 [1, 19]。

---

## 3. 前束范式（PNF）与 Skolem 化分步推演

一阶自动定理证明器（如 Vampire 与 E Prover）[19] 同样采用**基于子句的反驳证明**（正如关卡 01 所示）——但必须先消去所有 $\forall$ 和 $\exists$，同时保持等可满足性。

```mermaid
flowchart LR
    F["任意一阶逻辑公式"] -->|"1. 消去 → 与 ↔；下推 ¬（NNF）"| NNF["一阶否定范式 NNF"]
    NNF -->|"2. α-重命名约束变量并将量词前移"| PNF["前束范式（PNF）"]
    PNF -->|"3. 将 ∃y 替换为 sk(x1..xr)"| Sk["Skolem 范式（仅含 ∀）"]
    Sk -->|"4. 消去隐式 ∀ 并分配为 CNF"| Cl["用于合一 / 归结的子句集"]
```

### 分步示例 1（Skolem 常量）
转换 $\Phi = \neg\big(\forall x.\, (P(x) \rightarrow \exists y.\, Q(x, y))\big)$：
1. **一阶 NNF：** 利用 $\neg(\forall x.\, A) \equiv \exists x.\, \neg A$ 与 $\neg(\exists x.\, A) \equiv \forall x.\, \neg A$：
   * 消去 $\rightarrow$：$\neg\big(\forall x.\, (\neg P(x) \lor \exists y.\, Q(x, y))\big)$
   * 将 $\neg$ 推过 $\forall x$：$\exists x.\, \neg\big(\neg P(x) \lor \exists y.\, Q(x, y)\big)$
   * 应用德摩根律并将 $\neg$ 推过 $\exists y$：$\exists x.\, \big(P(x) \land \forall y.\, \neg Q(x, y)\big)$
2. **PNF：** 保持相对顺序将 $\forall y$ 移至最前端：
   $$\Phi_{\text{PNF}} = \exists x \, \forall y.\; \big(P(x) \land \neg Q(x, y)\big)$$
3. **Skolem 化：** 由于 $\exists x$ 左侧没有任何 $\forall$（$r = 0$），我们用一个新的 **Skolem 常量** $c_0$ 替换 $x$：
   $$\Phi_{\text{Skolem}} = \forall y.\; \big(P(c_0) \land \neg Q(c_0, y)\big)$$
4. **子句集（$\forall y$ 隐式省略）：** $\{ P(c_0),\quad \neg Q(c_0, y) \}$。

### 分步示例 2（多层嵌套 Skolem 函数）
观察 Skolem 函数的参数个数如何取决于每个 $\exists$ 左侧有多少个 $\forall$：
$$\Psi = \forall x.\; \Big( \big(\exists y.\, R(x, y)\big) \;\land\; \forall z \, \exists w.\, S(x, z, w) \Big)$$
1. **PNF**（所有变量名称互不冲突，因此保持原有相对顺序将量词前移）：
   $$\Psi_{\text{PNF}} = \forall x \, \exists y \, \forall z \, \exists w.\; \big(R(x, y) \land S(x, z, w)\big)$$
2. **从左到右执行 Skolem 化：**
   * 量词 $\exists y$ 之前只有 $\forall x$。因此 $y$ 可以依赖于 $x$：将 $y$ 替换为**一元 Skolem 函数** $f(x)$！
   * 量词 $\exists w$ 之前有 $\forall x$ 和 $\forall z$。因此 $w$ 可以同时依赖于两者：将 $w$ 替换为**二元 Skolem 函数** $g(x, z)$！
   $$\Psi_{\text{Skolem}} = \forall x \, \forall z.\; \big(R(x, f(x)) \land S(x, z, g(x, z))\big)$$
3. **最终子句：** $\{ R(x, f(x)),\quad S(x, z, g(x, z)) \}$ [19]。

### 分步示例 3（括号在蕴含中的关键作用）
对比两条几乎一模一样的公式：
* **版本 A：** $\big(\forall x.\, P(x)\big) \rightarrow Q$ *（$\forall x$ 的作用域仅限于 $\rightarrow$ 的左侧！）*
  1. 消去 $\rightarrow$：$\neg(\forall x.\, P(x)) \lor Q$。
  2. 将 $\neg$ 推过 $\forall x$：$(\exists x.\, \neg P(x)) \lor Q$。
  3. 将量词前移：**$\exists x.\; (\neg P(x) \lor Q)$**！
  *（它变成了 **$\exists x$**！通俗地说：“如果‘所有人都会死’能推出 Q，那么只要存在一个不死之人就足以满足其否定前件”。）*
* **版本 B：** $\forall x.\; \big(P(x) \rightarrow Q\big)$ *（$\forall x$ 笼罩了整条蕴含式！）*
  此时量词本来就在最前端：$\forall x.\; (\neg P(x) \lor Q)$，这里要求的是 **$\forall x$** 而不是 $\exists x$！在把任何量词移入 PNF 之前，务必看清括号的精确作用域。

### 速查汇总表：4 条否定与 PNF 规则

| 原始公式 | 等价 PNF 形式 | 记忆口诀 |
| :--- | :--- | :--- |
| $\neg(\forall x.\, \varphi(x))$ | $\exists x.\, \neg \varphi(x)$ | “并非所有人及格” = “存在某个人挂科” |
| $\neg(\exists x.\, \varphi(x))$ | $\forall x.\, \neg \varphi(x)$ | “不存在及格的人” = “所有人都挂科” |
| $(\forall x.\, \varphi(x)) \rightarrow \psi$ *（$x$ 在 $\psi$ 中不自由）* | $\exists x.\, (\varphi(x) \rightarrow \psi)$ | 前件中的隐式否定会把 $\forall$ 翻转为 $\exists$！ |
| $\psi \rightarrow (\forall x.\, \varphi(x))$ *（$x$ 在 $\psi$ 中不自由）* | $\forall x.\, (\psi \rightarrow \varphi(x))$ | 在后件（正位置）中，$\forall$ 保持为 $\forall$ |

### 为什么 Skolem 化仅保持等可满足性？
比较 $\varphi = \forall x \, \exists y.\, R(x, y)$ 与其 Skolem 化形式 $\varphi_{\text{Sk}} = \forall x.\, R(x, f(x))$：
* $\varphi$ 只涉及谓词 $R$（原始签名中并不存在符号 $f$）。任何满足 $\varphi$ 的模型 $\mathcal{M}$，都可以通过为每个 $x$ 挑出一个存在的 $y$ 作为 $f(x)$ 的值而扩展成满足 $\varphi_{\text{Sk}}$ 的模型。
* 反过来，若 $\varphi_{\text{Sk}}$ 可满足，直接忘掉函数 $f$ 后，$\varphi$ 在同一论域上依然满足！
* 因此，$\varphi$ 是 SAT **当且仅当** $\varphi_{\text{Sk}}$ 是 SAT（$\varphi \equiv_{\text{sat}} \varphi_{\text{Sk}}$）——这正是反驳型定理证明器所需要的全部性质 [19]。

---

## 实验指导

1. 在 $D = \{1, 2, 3\}$ 上设计一个不同于第 1 节所用的语义解释 $\mathcal{I}(R)$，使得 $\forall x \, \exists y.\, R(x, y)$ 与 $\exists y \, \forall x.\, R(x, y)$ **同时为真**。
2. 用带等词的一阶逻辑写出等价关系的三大公理（自反性、对称性、传递性）。
3. 对公式 $\neg\big(\exists x \, \forall y.\, R(x, y) \rightarrow \forall y \, \exists x.\, R(x, y)\big)$ 手工执行 NNF、PNF、Skolem 化与子句化，并对比生成出的 Skolem 常量与 Skolem 函数。
4. 分析代码 `if (x == y && a > 0) { assert(f(x) + a > f(y)); }`，分类说明哪些符号属于 EUF（`f`），哪些符号需要 LIA（`+`、`>`、`0`）[1]。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[19]** Laura Kovács & Andrei Voronkov — *First-Order Theorem Proving and VAMPIRE*.