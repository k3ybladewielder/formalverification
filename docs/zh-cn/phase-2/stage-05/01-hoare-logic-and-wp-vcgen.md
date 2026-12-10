# 01 — 霍尔逻辑、最弱前置条件与 VCGen

[关卡目录](./README.md) | [下一篇：02 — 归纳循环不变式、帧条件与终止性](./02-loop-invariants-and-framing.md)

---

如果你试图用简单展开所有可能路径的符号执行器去验证一个带 `for (int i = 0; i < n; i++)` 循环的普通函数，验证器会**立刻卡死**：只要 `n` 是一个未知的符号参数，循环就可能执行 0、1、2、……乃至 20 亿次——从而产生无穷多条路径！

不仅如此，系统级代码中还潜伏着第二个阴险陷阱：看两行看似无害的 C 代码 `*p = 10; *q = 20;`。如果有人问*“执行这两行之后 `*p` 的值是多少？”*，回答 `10` 就可能出错！只要 `p` 与 `q` 恰好指向同一块内存地址（**指针别名 / aliasing**），向 `*q` 写入就会悄无声息地把 `*p` 覆盖成 `20`！

为了在不陷入路径爆炸、也不被指针别名误导的前提下对**所有**可能执行路径（包括任意迭代次数的循环）进行推理，我们需要两件数学武器：**霍尔逻辑（Hoare Logic，1969）**以及**最弱前置条件演算（*Weakest Precondition* — $wp$，Dijkstra 1975）**——它们在现代 **VCGen（*Verification Condition Generator*，验证条件生成器）**中得到了工程化实现 [5, 32]。

---

## 核心概念与术语

* **霍尔三元组（$\{P\}\, S \,\{Q\}$）：** 包围一段代码 $S$ 的形式化契约，由**前置条件 $P$**（执行前成立的性质）和**后置条件 $Q$**（执行后必须成立的性质）组成 [5, 32]。
* **部分正确性（Partial Correctness）对比完全正确性（Total Correctness）：**
  * **部分正确性（$\{P\}\, S \,\{Q\}$）：** *“若在执行 $S$ 之前 $P$ 为真，**并且若 $S$ 能够终止**，则终态必然满足 $Q$。”* 注意：死循环 `while (true) {}` 在部分正确性下平凡地满足任何后置条件 $Q$，因为它永远不会抵达终点！
  * **完全正确性（$[P]\, S \,[Q]$）：** 在部分正确性之外还要求**终止性保证**（通过为循环/递归关联一个严格递减且非负的数值表达式来证明）[32]。
* **指针别名（*Aliasing*）：** 两个不同的名称或指针（`p` 与 `q`，或者当 `i == j` 时的 `arr[i]` 与 `arr[j]`）引用**同一**物理 RAM 单元的情形。在 C 这类语言中，*aliasing* 会打破赋值规则中的朴素句法代换 [35]。
* **最弱前置条件（$wp(S, Q)$）：** 一个函数，接收代码 $S$ 与目标后置条件 $Q$，自底向上逆推计算出在 $S$ 开始之前必须满足的**最宽松（约束最少）逻辑条件**，以保证 $S$ 终止时进入满足 $Q$ 的状态 [32]。
* **VCGen（验证条件生成器）：** 验证器的核心模块，从函数最后一行逆序向上逐行应用 $wp$，消去命令式指令（`:=`、`if`、`while`），生成纯一阶逻辑公式（**VC — 验证条件**）并派发给 SMT 求解器（Z3、cvc5、Alt-Ergo）[5, 32]。
* **Havoc：** 一种符号操作，用于“遗忘”被循环或外部调用修改的一组变量的当前值，为其赋予仅受循环不变式或后置条件约束的全新任意符号值。
* **被动形式（DSA — *Dynamic Single Assignment*，动态单赋值）：** Flanagan–Saxe 提出的技术（用于 Boogie/Why3），为变量的每次新赋值重命名（`x0`、`x1`、`x2`）并在不复制后置条件 $Q$ 的情况下合并 `if/else` 分支，从而避免 VC 规模出现二次或指数级膨胀。
* ***Auto-Active* 范式：** 一种验证风格（Dafny、Frama-C/WP、Verus），由程序员通过在源代码中标注 `requires`、`ensures`、`invariant`、`assert` 与 `lemma` 来引导 VCGen 和 SMT [5, 26]。

---

## 1. 霍尔逻辑规则与 C 指针别名如何打破赋值规则

先假设局部变量之间不存在 *aliasing*，以下五条规则定义了组合式程序推理 [32]：

1. **赋值规则（逆向代换）：**
   $$\frac{}{\{Q[x \mapsto E]\}\; x := E \;\{Q\}}$$
   * **通俗读法：** 要使执行 `x := E` **之后** $Q$ 成立，只需把 $Q$ 中所有自由出现的 `x` 替换为 `E` 后的公式在**之前**成立即可。
   * **具体示例：** 若要保证执行 `x := x + 3` 后 $x > 10$，则执行前需要 $(x + 3 > 10)$，即 $x > 7$！
2. **顺序组合（`S1; S2`）：**
   $$\frac{\{P\}\, S_1 \,\{R\} \qquad \{R\}\, S_2 \,\{Q\}}{\{P\}\, S_1;\, S_2 \,\{Q\}}$$
   * **通俗读法：** 若 $S_1$ 将状态从 $P$ 推进到中间状态 $R$，且 $S_2$ 将状态从 $R$ 推进到 $Q$，则顺序执行 $S_1; S_2$ 会将状态从 $P$ 推进到 $Q$。
3. **条件分支（`if B then S1 else S2`）：**
   $$\frac{\{P \land B\}\, S_1 \,\{Q\} \qquad \{P \land \neg B\}\, S_2 \,\{Q\}}{\{P\}\, \text{if } B \text{ then } S_1 \text{ else } S_2 \,\{Q\}}$$
   * **通俗读法：** 若在假设 $B$ 为真时 $S_1$ 能保证 $Q$，**且**在假设 $B$ 为假时 $S_2$ 也能保证 $Q$，那么整个 `if` 语句最终保证 $Q$。
4. **`while` 循环：**
   $$\frac{\{I \land B\}\, S \,\{I\}}{\{I\}\; \text{while } B \text{ do } S \;\{I \land \neg B\}}$$
   * **通俗读法：** 如果每次在 $I \land B$ 成立时执行循环体 $S$ 都能保持 $I$ 不被破坏，那么当循环退出时必然满足 $I \land \neg B$ [32]。
5. **推论规则（Consequence Rule）：**
   $$\frac{P' \models P \qquad \{P\}\, S \,\{Q\} \qquad Q \models Q'}{\{P'\}\, S \,\{Q'\}}$$
   * **通俗读法：** 我们随时可以要求一个更强的前置条件（$P' \implies P$），并交付一个更弱的后置条件（$Q \implies Q'$）。

### 为什么 C 指针别名会打破 `Q[x ↦ E]`？
考虑 C 代码：`*p = 1; *q = 2;`。如果我们天真地套用句法代换来检验最终 `*p == 1` 是否成立，由于表达式 `*p == 1` 中压根没有出现 `q`，该规则会错误地断定 `*p == 1` 恒成立！
为修正这一点，C 验证器（如 **Frama-C/WP**）将堆内存建模为一个函数式映射 `Mem`（即 McCarthy 数组理论！）：
* `*p = 1` 变为 `Mem := store(Mem, p, 1)`。
* `*q = 2` 变为 `Mem := store(Mem, q, 2)`。
* 计算 $wp(*q := 2,\; \text{select}(\text{Mem}, p) = 1)$：
  $$\text{select}(\text{store}(\text{Mem}, q, 2),\; p) = 1 \;\Longleftrightarrow\; (p = q \rightarrow 2 = 1) \land (p \neq q \rightarrow \text{select}(\text{Mem}, p) = 1)$$
* 于是逻辑公式自动显式地要求 **$p \neq q$**（或 `\separated(p, q)`），`*p == 1` 才能得以保持 [35]！

---

## 2. 最弱前置条件（$wp$）计算与逐行推导

变换器 **$wp(S, Q)$** 自底向上逆向计算出最低前置要求 [32]：

$$wp(x := E,\; Q) = Q[x \mapsto E] \qquad\qquad wp(S_1;\, S_2,\; Q) = wp(S_1,\; wp(S_2, Q))$$
$$wp(\text{if } B \text{ then } S_1 \text{ else } S_2,\; Q) = (B \rightarrow wp(S_1, Q)) \;\land\; (\neg B \rightarrow wp(S_2, Q))$$
$$wp(\text{assert } A,\; Q) = A \land Q \qquad\qquad wp(\text{assume } A,\; Q) = A \rightarrow Q$$

要证明一个带有前置条件 $P$、函数体 $S$ 与后置条件 $Q$ 的函数，我们只需检验验证条件 **VC** $\bigl(P \rightarrow wp(S, Q)\bigr)$ 是否有效（即其否定在 SMT 中是否为 `UNSAT`）。

```mermaid
flowchart TD
    POST["后置条件 Q"] -->|"赋值：将 x 替换为 E"| WP2["wp(S2, Q)"]
    WP2 -->|"If / Assert / 循环 Havoc"| WP1["wp(S1; S2, Q)"]
    PRE["前置条件 P"] --> IMPL["生成 VC：P => wp(函数体, Q)"]
    WP1 --> IMPL
    IMPL -->|"对 VC 取反并发送给 SMT"| SMT["Z3 / cvc5 / Alt-Ergo"]
    SMT -->|"UNSAT"| VALID(["函数验证通过！"])
    SMT -->|"SAT"| BUG(["给出初始状态反例"])
```

### 逐行推导 1：顺序组合（无临时变量的 `swap`）
我们想证明 $S \equiv (x := x + y;\; y := x - y;\; x := x - y)$ 满足 $P \equiv (x = X_0 \land y = Y_0)$ 与 $Q \equiv (x = Y_0 \land y = X_0)$：
1. **最后一行（$x := x - y$）：**
   $$R_2 = wp(x := x - y,\; x = Y_0 \land y = X_0) \equiv (x - y = Y_0 \;\land\; y = X_0)$$
2. **第二行（$y := x - y$）：**
   $$R_1 = wp(y := x - y,\; R_2) \equiv (x - (x - y) = Y_0 \;\land\; x - y = X_0) \equiv (y = Y_0 \;\land\; x - y = X_0)$$
3. **第一行（$x := x + y$）：**
   $$R_0 = wp(x := x + y,\; R_1) \equiv (y = Y_0 \;\land\; (x + y) - y = X_0) \equiv (y = Y_0 \;\land\; x = X_0)$$
4. **最终 VC：** $(x = X_0 \land y = Y_0) \rightarrow (y = Y_0 \land x = X_0)$ $\equiv \top$！

### 逐行推导 2：`if / else` 上的 $wp$（`Max(a, b)`）
取 $P \equiv \top$ 与 $Q \equiv (m \ge a \land m \ge b \land (m = a \lor m = b))$，代码为 `if (a >= b) { m := a; } else { m := b; }`：
1. **`then` 分支：** $wp(m := a,\; Q) = (a \ge a \land a \ge b \land (a = a \lor a = b)) \equiv (a \ge b)$。
2. **`else` 分支：** $wp(m := b,\; Q) = (b \ge a \land b \ge b \land (b = a \lor b = b)) \equiv (b \ge a)$。
3. **条件合并：** $(a \ge b \rightarrow a \ge b) \land (\neg(a \ge b) \rightarrow b \ge a) \equiv \top \land \top \equiv \top$。
4. **最终 VC：** $\top \rightarrow \top \equiv \top$（取反后为 `UNSAT` $\implies$ **验证通过！**）。

### 逐行推导 3：完整 `while` 循环上的 $wp$
为了切断未知次数的循环，VCGen 使用循环不变式 $I$ 替代循环本身：

$$wp(\text{while } B \text{ invariant } I \text{ do } S,\; Q) \;=\; I \;\land\; \forall \vec{v}.\,\Bigl((I \land B \rightarrow wp(S, I)) \;\land\; (I \land \neg B \rightarrow Q)\Bigr)$$

* **通俗读法：** 同时要求三个条件：（1）进入循环时 $I$ 成立（**初始化**）；（2）在将所有被循环修改的变量 $\vec{v}$ 的旧值遗忘（*havoc*）之后，只要 $I \land B$ 成立，循环体 $S$ 就能恢复 $I$（**保持性**）；（3）退出循环时若 $I \land \neg B$ 成立，则 $Q$ 成立（**有用性**）。

对 `i := 0; while (i < n) invariant 0 <= i <= n { i := i + 1; }` 配合 $P \equiv (n \ge 0)$ 与 $Q \equiv (i = n)$ 进行逐行追踪：
1. **循环体：** $wp(i := i + 1,\; 0 \le i \le n) = (0 \le i + 1 \le n)$。
2. **循环节点（对 $i'$ 执行 `havoc`）：**
   $$W = (0 \le i \le n) \;\land\; \forall i'.\,\Bigl(\bigl((0 \le i' \le n \land i' < n) \rightarrow (0 \le i'+1 \le n)\bigr) \;\land\; \bigl((0 \le i' \le n \land i' \ge n) \rightarrow i' = n\bigr)\Bigr)$$
3. **在入口处传播 `i := 0`：** 仅替换 $\forall i'$ 外部的 $i$，生成 $(0 \le 0 \le n)$（在 $n \ge 0$ 下为真）。$\forall i'$ 内部的两个蕴含式对一切 $i'$ 均成立——因此**直到 $n$ 的所有迭代一次性全部得证！**

---

## 3. 在 Dafny 中检视真实 VC（`--bprint`）并借助 DSA 避免爆炸

```dafny
method CountToN(n: int) returns (i: int)
  requires n >= 0
  ensures i == n
{
  i := 0;
  while i < n
    invariant 0 <= i <= n
  {
    i := i + 1;
  }
}
```
```bash
$ dafny verify count.dfy
Dafny program verifier finished with 1 verified, 0 errors

$ dafny verify --bprint count.bpl count.dfy
```
如果有 20 个顺序排列的 `if/else`，直接应用 $(B \rightarrow wp(S_1, Q)) \land (\neg B \rightarrow wp(S_2, Q))$ 会把 $Q$ 复制 $2^{20}$ 次！为此，Boogie 利用布尔控制变量并在分支上放置 `assume`，将程序转化为**被动形式（DSA）**，从而使 VC 保持 $\mathcal{O}(|S|)$ 的**线性**规模，并在 `.bpl` 文件中输出清晰的 `havoc` / `assert` / `assume` 语句 [5, 33]。

---

## 常见陷阱

1. **误以为朴素的 `if` 规则可以扩展：** 没有 DSA / 被动变量，长链 `if` 语句甚至在 Z3 启动之前就会发生指数级公式膨胀。
2. **滥用 `assume` 代替 `assert`：** `assert A` 会产生一条待证义务（$A \land Q$）；而 `assume A` 则不加证明地直接采信 $A$（$A \rightarrow Q$）。哪怕一句 `assume false;` 都会让后续所有检查形同虚设！
3. **忘记部分正确性并不证明终止性：** 在关键系统中，务必提供 `decreases` 以获得完全正确性 $[P]\, S \,[Q]$ [32, 33]。

---

## 实验指导

1. 在 `QF_BV`（32 位）中检验算术交换 `x := x + y; y := x - y; x := x - y;` 在 C 语言（`int32_t`）遇到有符号溢出时与纯数学（Dafny 的 `int`）下的行为差异。
2. 手工逐行计算 `s := 0; i := 0; while (i < n) invariant 0 <= i <= n && 2 * s == i * (i - 1) { s := s + i; i := i + 1; }` 直至 $Q \equiv (2 \cdot s = n \cdot (n - 1))$ 的 $wp$。
3. 运行 `dafny verify --bprint count.bpl count.dfy`，在生成的中间代码中定位 `while` 循环对应的 `havoc`、`assume` 与 `assert` 语句 [5, 33]。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
