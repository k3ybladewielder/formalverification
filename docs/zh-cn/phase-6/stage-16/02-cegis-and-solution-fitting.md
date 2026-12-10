# 02 — CEGIS 归纳循环与 *Solution Fitting*

[返回关卡 16 目录](./README.md) | [上一节：01 — SyGuS 形式化建模与上下文无关文法（CFG）](./01-sygus-formulation-and-cfgs.md) | [下一节：03 — cvc5（SyGuS-IF）、Rosette 与问题建模对性能的影响（`#10578`）](./03-cvc5-sygus-and-rosette-sketching.md)

---

在上一模块中，我们将 SyGuS 问题形式化为 $\exists f \in L(G) \, \forall \vec{x}. \; P[f, \vec{x}]$。尽管该公式十分优雅，但常规 SMT 求解器（例如标准模式下的 Z3 与 cvc5）擅长的是求解无量词交替的**一阶逻辑**公式，一旦需要直接一次性求解 $\exists f \, \forall \vec{x}$ 便会陷入停滞[7, 25, 61]。真正让 SyGuS 走向实用的核心算法名为 **CEGIS**（*Counter-Example Guided Inductive Synthesis*，反例制导归纳综合），而在 **cvc5** 中它又进一步与枚举剪枝、合一（unification）以及 ***solution fitting*** 策略相结合[7, 25, 59, 61]。本模块从零阐明 CEGIS，并逐步推演 **4 轮完整迭代**。

## 核心概念与基础术语

### 1. CEGIS 的两大角色
* **CEGIS（反例制导归纳综合）：** 一种乒乓交替架构，将棘手的 $\exists f \, \forall \vec{x}$ 交替量化拆解为两个简单得多、循环交替执行的子问题[7, 25, 59, 61]：
  * **学习器 / 综合器（*Learner*）：** 在 $L(G)$ 中提出一个**仅**在当前有限测试集 $E_t$ 上通过的具体候选程序 $f_t \in L(G)$（完全不含 $\forall \vec{x}$！）。
  * **验证器 / SMT 神谕（*Verifier*）：** 接收具体候选程序 $f_t$（消去了 $\exists f$！），并向 SMT 求解器查询在整个论域中是否存在**任何**使 $f_t$ 失效的输入 $\vec{x}^*$。
* **示例集（$E_t$）：** 第 $t$ 轮迭代时已知的具体输入集合（例如 $E_2 = \{(0,0), (1,0)\}$）。
* **反例（$\vec{x}^*$）：** 当 $\exists \vec{x}. \; \neg P[f_t, \vec{x}]$ 为 **SAT** 时由 *Verifier* 返回的具体输入，证明候选程序 $f_t$ 仍有缺陷，并将 $\vec{x}^*$ 扩充进 $E_{t+1}$[25, 61]。

### 2. *Learner* 的内部加速技术
* **枚举式综合（*Bottom-Up* / *Top-Down*）：** 按照语法树节点数递增的顺序（1 节点、2 节点、3 节点……）逐步构建文法 $G$ 下的表达式[59, 60]。
* **观测等价性剪枝（*Observational Equivalence*）：** 枚举过程中的智能剪枝：如果两个不同子表达式（如 `x + 0` 与 `x`）在当前所有测试点 $E_t$ 上产生的输出向量**完全相同**，*Learner* 就会直接丢弃较庞大者，仅保留较短者[59, 60]。
* **基于合一的综合（*Unification-Based / Divide-and-Conquer*）：** 先学出分别在 $E_t$ 的不同子集上有效的简单代码片段，再综合出 `if`（`ite`）条件将这些片段拼接成决策树[59]。
* **基于匹配与重写的 *Solution Fitting*：** **cvc5** 的一项前沿技术——引擎先*忽略*繁琐的文法约束 $G$ 找到一个数学上正确的语义解 $f_{\text{sem}}$，随后利用理论 $T$ 下的模式匹配（*matching*）与等价重写规则将其改写，直至完全落入 $L(G)$ 之内[7, 59]。

---

## 1. CEGIS 如何打破 $\exists f \, \forall \vec{x}$ 量词交替

不妨将 **CEGIS** 与 **CEGAR**（关卡 10）作一对比：在 CEGAR 中，我们通过剔除伪路径来精化对系统的一层*抽象*；而在 **CEGIS** 中，我们通过不断累积 SMT 验证器发现的真实边界输入，来精化*正在被构造的候选程序* $f_t \in L(G)$[7, 25, 61]。

| 维度 | **CEGAR**（关卡 10 — 验证） | **CEGIS**（关卡 16 — 综合） |
| :--- | :--- | :--- |
| **精化对象** | 对*已写好*程序的抽象模型 | 正在*被创造*的候选程序 $f_t \in L(G)$ [61] |
| **反例的作用** | 伪路径 $\implies$ 补充抽象谓词 | 具体输入 $\vec{x}^* \implies$ 加入示例集 $E_{t+1}$ [25] |
| **终止条件（`OK`）** | 抽象模型无法到达错误状态 | *Verifier* 对 $\exists \vec{x}.\, \neg P[f_t, \vec{x}]$ 返回 **UNSAT** [7] |

在第 $t = 1, 2, \dots$ 轮迭代中：

1. ***Learner* 步（归纳搜索 —— 不含 $\forall$）：** 寻找满足以下条件的 $f_t \in L(G)$：
   $$\bigwedge_{\vec{x}_i \in E_t} P[f_t, \vec{x}_i]$$
   **如何用通俗语言阅读：** *“在文法 $G$ 中找出任意一个能通过我们目前已在 $E_t$ 中收集到的**全部**测试用例的紧凑表达式。”* 若不存在任何此类表达式，则直接判定问题 **`infeasible`**。
2. ***Verifier* 步（演绎检验 —— 不含 $\exists f$）：** 将 $f$ 替换为具体的 $f_t$ 代码，询问 SMT 求解器：
   $$\exists \vec{x}. \;\; \neg P[f_t, \vec{x}]$$
   **如何用通俗语言阅读：** *“在整个数学论域内，是否存在任何一个输入 $\vec{x}$ 会让这个候选程序 $f_t$ 违背规约？”*
   * **若返回 `SAT`：** 求解器交出一个具体反例 $\vec{x}^*$。我们令 $E_{t+1} = E_t \cup \{\vec{x}^*\}$，返回 *Learner*！
   * **若返回 `UNSAT`：** 在整个宇宙中不存在任何失效输入！由此 $\forall \vec{x}. \, P[f_t, \vec{x}]$ 获得**数学证明**，算法返回 $f_t$[7, 61]。

*（为什么这一机制在实践中如此高效？因为针对一个已固定的程序 $f_t$ 检验 $\exists \vec{x}. \, \neg P[f_t, \vec{x}]$ 只是一条标准的**一阶** SMT 查询，现代求解器如 `cvc5` 与 `Z3` 毫秒级即可求解；而仅在少量的 $E_t$ 点上搜索 $f_t$ 则让综合器避开了全称量词 $\forall \vec{x}$！）*

### 当 $E_t$ 起初为空（$E_0 = \emptyset$）时会怎样？
第一轮开始时若尚未有任何示例（$E_0 = \emptyset$），*Learner* 直接选取文法 $G$ 中语法最简单的表达式（例如常量 `0` 或第一个变量 `x`）发往 *Verifier*，接着 *Verifier* 便会自动生成首个反例 $\vec{x}_1^*$——完全不需要程序员手工准备初始测试！

```mermaid
sequenceDiagram
    autonumber
    participant L as "Learner（在 L(G) 中搜索 f_t）"
    participant E as "示例集 E_t"
    participant V as "Verifier（SMT 神谕）"

    Note over L,V: 从 E_1 = {(0, 0)}（或初始示例）启动
    L->>E: 读取当前示例集 E_t
    L->>L: 找出在 E_t 全对的最小 f_t in L(G)
    alt L(G) 中无任何 f_t 满足 E_t
        L-->>V: 终止: INFEASIBLE
    else 找到候选程序 f_t
        L->>V: 发送具体候选程序 f_t
        V->>V: 求解 exists x . not P[f_t, x]
        alt UNSAT（整个论域内无反例！）
            V-->>L: 证明完成 -> 返回 f_t
        else SAT（发现反例 x*）
            V-->>E: 将 x* 加入 E_{t+1} = E_t U {x*}
            Note over L,V: 下一轮迭代: f_t 绝不会再被重复提出！
        end
    end
```

---

## 2. 逐步推演示例：CEGIS 的 4 轮完整迭代

下面我们手工推演在 `LIA` 上综合 `max2(x, y)`（见模块 01）的 **4 轮真实 CEGIS 迭代**，其中规约为：

$$P[f, x, y] \;\equiv\; (f(x, y) \ge x) \;\land\; (f(x, y) \ge y) \;\land\; \bigl(f(x, y) = x \lor f(x, y) = y\bigr)$$

文法 $G$ 允许 `x`、`y`、`0`、`(+ Start Start)` 与 `(ite (<= Start Start) Start Start)`，按语法树节点规模从小到大依次枚举（1 节点 $\to$ 3 节点 $\to$ 5 节点……）。

| 迭代 $t$ | 示例集 $E_t$ | *Learner* 提出的候选（$f_t$） | *Verifier* 查询（$\exists x, y.\; \neg P[f_t, x, y]$） | 反例 $\vec{x}^*$ / 判定结果 |
| :--- | :--- | :--- | :--- | :--- |
| **$t = 1$** | $\{(0, 0)\}$ | **`0`**（规模 1；在 $(0,0)$ 处为 $0$，满足 $0 \ge 0$ 与 $0=0$） | 检查 $f_1(x, y) = 0$：是否存在 $(x, y)$ 使得 $0 < x$ 或 $0 < y$？ | **SAT！** 反例 **$(1, 0)$**（因 $0 \ge 1$ 为假） |
| **$t = 2$** | $\{(0, 0), (1, 0)\}$ | **`x`**（规模 1；`0` 在 $(1,0)$ 失败；`y` 得 $0 < 1$；**`x`** 得 $0$ 与 $1$——两点全过！） | 检查 $f_2(x, y) = x$：是否存在 $(x, y)$ 使得 $x < y$？ | **SAT！** 反例 **$(0, 1)$**（因 $0 \ge 1$ 为假） |
| **$t = 3$** | $\{(0, 0), (1, 0), (0, 1)\}$ | **`(+ x y)`**（规模 3；规模 1 的全失败；`(+ x y)` 在这 3 点输出 $0, 1, 1$——过拟合！） | 检查 $f_3(x, y) = x + y$：是否存在 $(x, y)$ 使得 $x+y \neq x$ 且 $x+y \neq y$？ | **SAT！** 反例 **$(1, 1)$**（因 $1+1 = 2 \notin \{1\}$） |
| **$t = 4$** | $\{(0, 0), (1, 0), (0, 1), (1, 1)\}$ | **`(ite (<= x y) y x)`**（`(+ x y)` 在 $(1,1)$ 失败；在这 4 点上 `ite` 输出 $0, 1, 1, 1$） | 在整个整数平面 $\mathbb{Z}^2$ 上检验 $f_4(x, y) = \text{ite}(x \le y, y, x)$ | **UNSAT！** 任何失效均不存在。**解答证毕！** |

**这张表格揭示的最核心洞见是什么？**
1. 在 **第 3 轮**，伪解 `(+ x y)` 在初始的 3 个测试点上全部完美通过——这是**归纳假阳性（*overfitting*）**的绝佳写照！如果没有 SMT *Verifier* 生成 $(1, 1)$，仅靠这 3 个测试用例永远抓不出这个错误。
2. 在 **第 4 轮**，当 *Verifier* 返回 **UNSAT** 时，我们得到了一条对无穷集合 $\mathbb{Z}^2$ 中所有 $(x, y)$ 都成立的**演绎数学证明**——证明力度与霍尔逻辑完全等同[7, 61]。
3. **在有限候选集上的单调收敛保证：** 由于每个反例 $\vec{x}^*$ 都被保留在 $E_{t+1}$ 中，任何曾出错的候选程序 $f_t$ 在后续迭代中都绝不可能再次被 *Learner* 提出——与 $E_t$ 一致的候选空间在每一步都会严格缩小！

### 逐步可视化 CEGIS 的推进过程

```mermaid
flowchart LR
    S1["E1 = {(0,0)} -> f1 = 0"] -->|"Verifier: 在 (1,0) 处失败"| S2["E2 = {..,(1,0)} -> f2 = x"]
    S2 -->|"Verifier: 在 (0,1) 处失败"| S3["E3 = {..,(0,1)} -> f3 = x+y（过拟合!）"]
    S3 -->|"Verifier: 在 (1,1) 处失败"| S4["E4 = {..,(1,1)} -> f4 = ite(x<=y,y,x)"]
    S4 -->|"Verifier: UNSAT!"| OK["对 Z^2 中所有 (x, y) 均成立的已证解"]
```

---

## 3. `cvc5` 的 *Learner* 如何实现规模化：剪枝、合一与 *Solution Fitting*

在真实问题中，位向量或整数文法下的小型表达式多达数百万个。**cvc5** 结合了三大核心技术，确保 *Learner* 不会沦为盲目暴力搜索[7, 59]：

### 3.1 观测等价性与对称性破除
假设 $E_2 = \{(0, 0), (1, 0)\}$，且 *Learner* 已经求值了项 `x`（它在 $E_2$ 上的输出签名为 `[0, 1]`）。随后在构造规模为 3 的表达式时：
* 项 `(+ x 0)` 在 $E_2$ 上的求值结果同样是 `[0 + 0, 1 + 0] = [0, 1]`！
* 根据**观测等价性（*observational equivalence*）**原理，任何包含 `(+ x 0)` 的更大表达式在 $E_2$ 上产生的值都与直接把这部分换成 `x` 完全一致。因此，`(+ x 0)` 会被立即丢弃，绝不会再以其为子节点扩展出更大的语法树[59, 60]。
* 借助**对称性破除（*symmetry breaking*）**，诸如 `(+ a b)` 与 `(+ b a)` 或 `bvand a a` 等交换律/幂等对称项在求值之前就会被语法过滤器直接拦截[59]。以下是 `cvc5` 中的主要剪枝规则：
  * **交换律（`+`、`*`、`bvand`、`bvor`、`bvxor`、`=`）：** 仅当 $\text{id}(a) \le \text{id}(b)$ 时才生成 `op(a, b)`（直接砍掉一半二叉树！）。
  * **幂等与吸收律：** 屏蔽 `(bvand a a)`、`(bvor a a)`、`(ite c t t)` 与 `(- a a)`。
  * **单位元消除：** 屏蔽 `(+ a 0)`、`(bvand a #xFF)` 与 `(bvor a #x00)`。

下表展示了自底向上（*bottom-up*）枚举期间在 $E_2 = \{(0,0), (1,0)\}$ 上的**观测等价性剪枝**：

| 生成项 | 规模（节点数） | 在 $E_2$ 上的输出签名 | *Learner* 决策 | 原因 |
| :--- | :--- | :--- | :--- | :--- |
| `0` | 1 | `[0, 0]` | **保留** | `[0, 0]` 签名的首个代表元 |
| `x` | 1 | `[0, 1]` | **保留** | `[0, 1]` 签名的首个代表元 |
| `y` | 1 | `[0, 0]` | **剪枝！** | 在 $E_2$ 上与 `0` 具有相同输出 `[0, 0]`（注：若后续 $E_3$ 需要 `y`，它会重新入列！） |
| `(+ x 0)` | 3 | `[0, 1]` | **剪枝！** | 与 `x` 冗余 |
| `(+ x x)` | 3 | `[0, 2]` | **保留** | 全新的可观测行为 `[0, 2]` |

*（关于完备性的重要说明：* 当 $E_2$ 扩充为 $E_3 = \{(0,0), (1,0), (0,1)\}$ 时，`y` 的输出签名变为 `[0, 0, 1]`，与 `0` 的 `[0, 0, 0]` 区分开来！因此，观测等价性表会在每轮 CEGIS 迭代中重新计算，只要 `y` 在观测上变得可区分，它就会立刻重新生效！）

### 3.2 基于合一的综合（分治 *Divide-and-Conquer*）
如果我们想综合 `max3(x, y, z)` 或一个 5 档累进税率计算函数，指望枚举搜索一次性拼出 4 层嵌套 `ite` 树是不现实的。基于**合一（*unification*）**的算法（受 *EUSolver* 启发）将问题拆成速度极快、互相衔接的两步[59]：
1. **寻找纯条件项积木：** 针对 $E_t$ 的不同子集，*Learner* 分别找出在对应子集上正确的无 `ite` 小表达式（例如：`x` 在 $x$ 最大时正确，`y` 在 $y$ 最大时正确，`z` 在 $z$ 最大时正确）。
2. **经由决策树（`ite`）合一：** 利用 `StartBool` 中的布尔谓词（如 `(<= x y)`），决策树学习算法找出能够分隔各个子集的最紧凑条件，把这些积木块缝合成 `(ite (<= x y) (ite (<= y z) z y) (ite (<= x z) z x))`[59]。

**在 $E_4 = \{(0,0), (1,0), (0,1), (1,1)\}$ 上合一综合 `max2` 的具体示例：**
* **项 `x` 覆盖：** $\{(0,0), (1,0), (1,1)\}$（覆盖 4 个示例中的 3 个！）；
* **项 `y` 覆盖：** $\{(0,0), (0,1), (1,1)\}$（覆盖 4 个示例中的 3 个！）；
* **学出的分隔谓词：** `(<= x y)` 在 $(1,0)$（仅有 `x` 有效）上为**假**，而在 $(0,1)$（仅有 `y` 有效）上为**真**！
* **决策树直接产出结果：** `(ite (<= x y) y x)`——无需枚举规模 7 以上的庞大语法树即可直接拼出！

### 3.3 `cvc5` 中基于匹配与重写的 *Solution Fitting*
**cvc5** 近年来最具威力的创新之一名为 ***Solution Fitting***[7, 59]：很多时候，一旦我们暂时忽略文法 $G$，SMT 求解器就能**极快地**直接解出 $\exists f \, \forall \vec{x}. \, P[f, \vec{x}]$，得到一个不受限制的语义解 $f_{\text{sem}}$——只是这个 $f_{\text{sem}}$ 用到了被 $G$ 禁止的算子！

```mermaid
flowchart LR
    Prob["SyGuS 问题（规约 P + 受限文法 G）"] --> Free["1. 忽略 G 约束求解规约 -> 自由解 f_sem"]
    Free --> Check{"f_sem 是否已属于 L(G)?"}
    Check -->|"是"| Done["直接返回 f_sem!"]
    Check -->|"否（使用了被禁止算子）"| Match["2. 模式匹配 + 理论 T 下的重写规则"]
    Match --> Fit["将子项改写适配进 G 的产生式"]
    Fit --> Done2["落入 L(G) 且经证明等价的最终解 f"]
```

**线性算术（`LIA`）下的 *Solution Fitting* 示例 1：**
* 假设文法 $G$ 仅允许 `x`、`0`、`1` 与加法 `+`（`Start -> x | 0 | 1 | (+ Start Start)`），**禁止**使用乘法 `*` 与大于 `1` 的常量。
* 规约要求 $f(x) = 3x + 2$。忽略 $G$ 后，量词消去或 SMT 合一很快求得 $f_{\text{sem}}(x) = 3 \cdot x + 2$——它在语义上完美无缺，但在 $L(G)$ 中却是**非法的**，因为它用到了 `*`、`3` 与 `2`！
* 此时 ***solution fitting*** 引擎介入，在理论 `LIA` 下应用**模式匹配（*matching*）与代数重写**[7]：
  1. 将 `3 * x` 重写为 `x + x + x`（仅使用属于 $G$ 的 `+`！）；
  2. 将常量 `2` 重写为 `1 + 1`（仅使用属于 $G$ 的 `1` 与 `+`！）；
  3. 最终得到 `(+ (+ x x) (+ x (+ 1 1)))`，它 100% 属于 $L(G)$——整个过程仅耗时数毫秒，彻底省去了盲目枚举成千上万棵语法树的开销！

**位向量（`BV`）下的 *Solution Fitting* 示例 2：**
假设我们想将一个字节 `x` 翻倍（`f(x) = 2 * x mod 256`），但文法 $G$ 仅允许左移 `bvshl` 与常量 `#x01`（禁止 `bvmul` 与 `bvadd`）。
1. 无约束 SMT 求解器首先找到 $f_{\text{sem}}(x) = \text{bvmul}(x, \text{#x02})$。
2. 匹配算法在 `BV` 理论中识别出模式 $\text{bvmul}(t, 2^k)$，并应用精确重写规则 $\text{bvmul}(t, 2^k) \leadsto \text{bvshl}(t, k)$（其中 $k = 1$）[7]。
3. 完美契合 $L(G)$ 的结果诞生：`(bvshl x #x01)`！

**为什么 `cvc5` 要同时结合 CEGIS、合一与 *Solution Fitting*？**
没有任何单一引擎能在所有背景理论上独自胜出：
* 对于充满分支情况（`LIA` 上多层 `ite` 嵌套）的函数，**合一（Unification）**优势巨大；
* 对于文法施加了严格代数限制的问题（例如禁用 `*` 或只许用 `bvshl`），基于匹配与重写的 ***Solution Fitting*** 能避免语法搜索爆炸[7, 59]；
* 对于简短的无分支位操作技巧，**带观测等价性剪枝的自底向上枚举**能在毫秒级发现极为紧凑的恒等式[59, 60]。

在 `cvc5` 命令行中，可以直接观察与对比这些策略：
```bash
# 默认模式（综合运用智能枚举、合一与 solution fitting）
cvc5 --lang=sygus2 problema.sy
# 强制使用快速枚举模式或显式合一模式以便对比研究
cvc5 --lang=sygus2 --sygus-enum=fast problema.sy
```

---

## 4. CEGIS 的工程局限与 `infeasible` 判定

尽管 CEGIS 巧妙地解决了 $\exists\forall$ 交替难题，它在综合工程实践中仍面临三项真实挑战[7, 59, 60]：
1. **反例质量问题：** 如果验证器依次只给出信息量很低的反例（`x = 0`、`x = 1`、`x = 2`……），CEGIS 可能需要数十轮迭代（不过 `cvc5` 会使用反例泛化等启发式策略来缓解这一点）[59]。
2. **无穷域上的不可行性（`infeasible`）：** 当 $L(G)$ 是**有限集**（深度受限）时，或已经在有限点集 $E_t$ 上发现 $L(G)$ 中没有任何项能满足 $\bigwedge_{\vec{x}_i \in E_t} P[f_t, \vec{x}_i]$（例如试图仅用常量 `0` 的文法综合一个严格递增函数）时，*Learner* 会立刻证明 `infeasible`。相反，若 $L(G)$ 与输入域（`Int`）同时无穷，搜索可能会持续发散而无法察觉无解。
3. **对建模表述极其敏感：** 问题如何编码（纯 SyGuS vs. 结构化 *sketching*）会使搜索耗时相差多个数量级——这正是模块 03（`#10578`）聚焦的主题[62]。

### 推演练习（第 31 周）
手工模拟在 `LIA` 中综合绝对值函数 $f(x) = |x|$（规约为 $P[f, x] \equiv (f(x) \ge x) \land (f(x) \ge -x) \land (f(x) = x \lor f(x) = -x)$）的最初 **3 轮 CEGIS 迭代**：从 $E_1 = \{0\}$ 出发，候选按规模依次为 `0`、`x`、`(- x)`、`(ite (<= 0 x) x (- x))`。填写完整推演表（迭代 $t$、$E_t$、候选 $f_t$、反例 $x^*$），验证为何 `(ite (<= 0 x) x (- x))` 在第 3 轮即闭合为 **UNSAT**！

| 迭代轮次 | $E_t$ | 候选 $f_t$ | SMT *Verifier* 结果 |
| :--- | :--- | :--- | :--- |
| **$t = 1$** | $\{0\}$ | `0` | **SAT**（$x^* = 1$，因为 $0 \ge 1$ 不成立） |
| **$t = 2$** | $\{0, 1\}$ | `x` | **SAT**（$x^* = -1$，因为 $-1 \ge 1$ 不成立） |
| **$t = 3$** | $\{0, 1, -1\}$ | **`(ite (<= 0 x) x (- x))`** | **UNSAT！** 对所有 $x \in \mathbb{Z}$ 证毕！ |

> [!TIP]
> **为什么 `(- x)` 在 $t = 3$ 时没有通过？** 因为在 $E_3 = \{0, 1, -1\}$ 上，`(- x)` 对 $x = 1$ 返回 `-1`，违背了条件 $f(1) \ge 1$！于是 *Learner* 直接跨过它并选中条件表达式，而 *Verifier* 随即在第 3 轮便以 **UNSAT** 收官！

---

## 参考文献

* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis* — [Leanpub](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)
* **[60]** *Search-based Program Synthesis* (Alur et al., CACM 2018) — [PDF](https://www.cis.upenn.edu/~alur/CACM18.pdf)
* **[61]** *Lecture 7: Synthesis with constraints* — MIT CSAIL (Armando Solar-Lezama) — [MIT](https://people.csail.mit.edu/asolar/SynthesisCourse/Lecture7.htm)
* **[62]** *SyGuS vs. Rosette performance #10578* — cvc5 — [GitHub Discussions](https://github.com/cvc5/cvc5/discussions/10578)

---

## 导航

* **返回上级：** [关卡 16：程序综合与 Capstone](./README.md)
* **上一节：** [01 — SyGuS 形式化建模：二阶逻辑与上下文无关文法（CFG）](./01-sygus-formulation-and-cfgs.md)
* **下一节：** [03 — cvc5（SyGuS-IF）、Rosette 与问题建模对性能的影响（`#10578`）](./03-cvc5-sygus-and-rosette-sketching.md)
