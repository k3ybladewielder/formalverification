# 03 — GR(1) 片段、$\mu$-演算与 Spectra 规约实战

[关卡 15 索引](./README.md) | [上一篇：02 — 通用 LTL 综合复杂度与奇偶博弈](./02-ltl-synthesis-complexity-and-parity-games.md) | [下一篇：04 — 现代通用 LTL 综合：Strix（Owl）与 TSL](./04-strix-owl-and-tsl.md)

---

在上一模块中，我们看到综合任意 LTL 公式因 Safra 确定化而需要 **2EXPTIME** 的代价 [40, 57]。2006 年，Nir Piterman、Amir Pnueli 与 Yaniv Sa'ar 发现了一个非凡的工程甜蜜点：**GR(1)**（*Generalized Reactivity of Rank 1*，1 阶广义反应性）片段 [40, 55]。通过将规约组织为严谨的 ***assume-guarantee*（假设-保证）契约**（$\varphi^E \rightarrow \varphi^S$），GR(1) **彻底消除了 Safra 确定化**，并在 **$\mu$-演算** 中仅用 **$O(mn|S|^2)$** 符号步即可求解博弈——这使得在 **Spectra** 中综合真实控制器成为现实 [40, 55, 56]。

## 核心概念与基础术语

### 1. *Assume-Guarantee* 契约与 GR(1) 解剖
* ***Assume-Guarantee* 契约（$\varphi^E \rightarrow \varphi^S$）：** 将对**环境**的要求（假设 $\varphi^E$，Spectra 中的 `asm`）与**系统**承诺交付的行为（保证 $\varphi^S$，Spectra 中的 `gar`）分离的逻辑结构。系统仅在环境遵守 $\varphi^E$ 的**前提下**才必须履行 $\varphi^S$ [40, 55]。
* **初始条件（$\theta^E, \theta^S$）：** 不含时序算子的布尔公式，约束初始时刻 $t = 0$ 允许的取值（Spectra 中的 `ini`）[40, 55]。
* **安全性 / 转移不变式（$\Box \rho^E, \Box \rho^S$）：** 在所有周期成立、关联当前状态与下一状态（`next(...)`）的规则，决定每一步的合法动作（Spectra 中的 `alw`）[40, 55]。
* **公平性 / 循环活性目标（$\Box\Diamond A_i, \Box\Diamond G_j$）：** 在整条执行轨迹上必须**无穷多次**满足的条件——环境需满足 $A_1, \dots, A_m$，系统需满足 $G_1, \dots, G_n$（Spectra 中的 `alwEv`）[40, 55]。

### 2. $\mu$-演算（*Mu-Calculus*）与监视器
* **$\mu$-演算（$\mu Z$ 与 $\nu Z$）：** 通过连续迭代直至稳定（不动点）来计算状态集合的语言 [40, 55]：
  * **最小不动点（$\mu Z.\, F(Z)$）：** 从**空集**（$Z_0 = \emptyset$）开始，不断加入能在 $1, 2, 3, \dots$ 个有限步内到达目标的状态。刻画**可达性 / 有限进展**。
  * **最大不动点（$\nu Z.\, F(Z)$）：** 从**全体状态**（$Z_0 = S$）开始，不断剔除坏状态，直到只剩下系统能无限期维持的安全区域。刻画**不变性 / 无穷安全性**。
* **可控前驱（$\text{CPre}(Z)$）：** 当前状态的集合，满足系统存在合法输出动作 $\vec{y}'$（遵守 $\rho^S$），使得无论环境发出**任何**合法输入 $\vec{x}'$（遵守 $\rho^E$），下一状态必定落入 $Z$ 中。
* **确定性观察器（Dwyer 等人的模式）：** 记忆过去事件的辅助状态变量（例如 *“是否已收到 `req` 但尚未收到 `ack`？”*），用于将 Dwyer 等人总结的 55 种工业级 LTL 模式自动翻译成纯 GR(1) 形式 [8, 53]。
* **不可实现核心（*Unrealizable Core*）：** 导致规约无法满足的最小冲突 `gar` 子集，由 **Spectra** 自动隔离以辅助调试 [56]。

---

## 1. 剖析 GR(1) 规约的每一个组成部分

在 GR(1) 中，状态空间 $S = 2^{\mathcal{X} \cup \mathcal{Y}}$ 上的规约始终由蕴含符号连接两个对称部分 [40, 55]：

$$\varphi = \varphi^E \rightarrow \varphi^S$$

其中每一半均由三个固定层次构成：

$$\varphi^E \triangleq \theta^E \land \Box \rho^E \land \bigwedge_{i=1}^{m} \Box \Diamond A_i \qquad\qquad \varphi^S \triangleq \theta^S \land \Box \rho^S \land \bigwedge_{j=1}^{n} \Box \Diamond G_j$$

**如何用通俗语言阅读：**
*“如果在起点（$t=0$）环境处于合法状态 $\theta^E$，且每一步都遵守转移规则 $\rho^E$，并且随时间推移无穷多次访问所有公平性假设 $A_1, \dots, A_m$，**那么**系统将从 $\theta^S$ 起步，始终遵守其转移规则 $\rho^S$，并无穷多次访问其所有目标 $G_1, \dots, G_n$。”* [40, 55]

**具体示例（2 客户端仲裁器）：**
* $\theta^E$：`req0 = 0 & req1 = 0`（“初始时没有客户端请求总线”）。
* $\theta^S$：`gnt0 = 0 & gnt1 = 0`（“初始时没有任何授权生效”）。
* $\Box \rho^E$：$\Box\bigl((\text{req}_0 \land \neg \text{gnt}_0) \rightarrow X\,\text{req}_0\bigr)$（“提出请求但尚未获批的客户端在下一周期保持请求”）。
* $\Box \rho^S$：$\Box\neg(\text{gnt}_0 \land \text{gnt}_1)$（“仲裁器绝不在同一周期向两个客户端同时授权”）。
* $\Box \Diamond A_1$：$\Box\Diamond(\neg \text{req}_0 \lor \text{gnt}_0)$ 或 $\Box\Diamond(\text{env\_ready})$（“环境不会永久阻塞特定条件”）。
* $\Box \Diamond G_1, \Box\Diamond G_2$：$\Box\Diamond(\text{req}_0 \rightarrow \text{gnt}_0)$ 与 $\Box\Diamond(\text{req}_1 \rightarrow \text{gnt}_1)$（“每个发起请求的客户端都能无穷多次获得授权”）。

> [!WARNING]
> **空虚满足（Vacuous Satisfaction）陷阱：** 在经典逻辑中，只要 $F$ 为假，蕴含式 $F \rightarrow G$ 就恒为**真**！因此，如果系统找到某种狡猾的方式去*阻止*环境满足 $\theta^E$ 或 $\rho^E$，或者环境自身可以轻易违反 $\Box\Diamond A_i$，系统就会不做任何有益工作而“空虚地”获胜 [40, 56]。为此，严格的博弈语义禁止系统阻塞 $\rho^E$（博弈要求只要环境维持 $\theta^E \land \Box\rho^E$，系统就必须在安全性部分维持 $\theta^S \land \Box\rho^S$），而工程师也必须检查假设 $A_i$ 本身并非不可能满足！

---

## 2. 理解 $\mu$-演算与 $O(mn|S|^2)$ 算法

在审视完整的 GR(1) 公式前，先在一个有限状态集 $S = \{s_0, s_1, s_2\}$ 上从零观察 $\text{CPre}$、$\mu$ 与 $\nu$ 是如何运作的：

* **实战中的 $\text{CPre}(Z)$：** 设 $Z = \{s_2\}$。要检验 $s_1 \in \text{CPre}(Z)$ 是否成立，我们问：*“如果当前位于 $s_1$，系统是否存在某个输出 $\vec{y}'$，使得对环境的所有合法输入 $\vec{x}'$，下一状态都必定落入 $\{s_2\}$？”* 若是，则 $s_1 \in \text{CPre}(Z)$。
* **$\mu Y$ 如何自底向上迭代：** 从 $Y_0 = \emptyset$ 出发，重复计算 $Y_{k+1} = T \cup \text{CPre}(Y_k)$ 直至 $Y_{k+1} = Y_k$。在 $Y_1$ 中的状态可在 $\le 1$ 步到达 $T$；在 $Y_2$ 中的可在 $\le 2$ 步到达；由于最多只有 $|S|$ 个状态，迭代至多 $|S|$ 步即稳定！
* **$\nu Z$ 如何自顶向下迭代：** 从 $Z_0 = S$（全体状态）出发，通过 $Z_{k+1} = \text{Cond}(Z_k)$ 不断剪除坏状态。留在不动点内的状态便永远不会丢失该不变性！

### GR(1) 的三重交替不动点公式

无需经过 Safra 确定化或通用奇偶博弈，Piterman、Pnueli 与 Sa'ar 证明 GR(1) 博弈的整个致胜区域 $W$ 可由以下 $\mu$-演算公式直接给出 [40, 55]：

$$W = \nu Z. \bigwedge_{j=1}^{n} \mu Y. \left( \bigvee_{i=1}^{m} \nu X. \Bigl( \bigl(G_j \land \text{CPre}(Z)\bigr) \;\lor\; \text{CPre}(Y) \;\lor\; \bigl(\neg A_i \land \text{CPre}(X)\bigr) \Bigr) \right)$$

**如何用通俗语言阅读（由外向内）：**
1. **$\nu Z$（最外层 —— 无穷循环）：** *“保持在一个安全的状态集合 $Z$ 中，从该集合出发，系统能够按轮转依次满足**所有**目标 $G_1, G_2, \dots, G_n$，并在完成后仍能回到 $Z$ 内部以无限重启循环。”*
2. **$\mu Y$（中间层 —— 抵达 $G_j$）：** *“针对当前目标 $G_j$，找出系统能在有限步内抵达目标 $(G_j \land \text{CPre}(Z))$ 的状态——即达成 $G_j$ 并落回致胜区域 $Z$，以便继续追逐下一个目标 $G_{j+1}$。”*
3. **$\nu X$（最内层 —— 因环境违约而胜）：** *“即便永远不抵达 $G_j$，系统还有其他获胜方式吗？有：只要系统能强迫对局永远停留在某个集合 $X$ 内，使得其中**某个环境假设 $A_i$ 永远保持为假**（$\neg A_i$）。此时环境违背了 $\Box\Diamond A_i$，契约 $\varphi^E \rightarrow \varphi^S$ 直接判系统获胜！”* [40, 55]

**为什么复杂度是 $O(mn|S|^2)$？**
* 最外层合取 $\bigwedge_{j=1}^n$ 遍历 $n$ 个目标（$n$ 次迭代）；
* 尽管 $\nu Z$、$\mu Y$ 和 $\nu X$ 各自在状态空间上最多迭代 $|S|$ 次，但 $\nu X$ 的值可以单调复用，且对每对 $(i, j)$ 而言 $\nu Z$（大小 $\le |S|$）与 $\mu Y$（大小 $\le |S|$）之间的有效重算嵌套次数受限，因此对 $\text{CPre}$ 的符号调用总次数（在 **ROBDD** 上高效执行，无需显式枚举状态！）上限为 **$O(mn|S|^2)$** [40, 55]。
* 此外，提取出的策略只是一个从 $1$ 到 $n$ 的简单计数器（*当前我正在追逐哪个目标 $G_j$？*），完全避免了任何 Safra 树！

### 3 状态上 $\mu Y$ 与 $\nu Z$ 的微型数值推演

设一个小系统有 $S = \{s_0, s_1, s_2\}$，无额外假设（$A_1 = \top$），单一目标 $G_1 = \{s_2\}$，可控转移如下：从 $s_2$ 系统可返回 $s_0$；从 $s_1$ 系统可 1 步强行进入 $s_2$；从 $s_0$ 系统可强行进入 $s_1$。
* **$\mu Y$ 迭代（从 $Z_0 = \{s_0, s_1, s_2\}$ 出发）：**
  1. $Y_0 = \emptyset$；
  2. $Y_1$：$G_1 \cap \text{CPre}(Z_0) = \{s_2\}$ 中的状态（因为从 $s_2$ 可前往 $s_0 \in Z_0$）；
  3. $Y_2$：加入 $\text{CPre}(Y_1) = \{s_1\}$，于是 $Y_2 = \{s_1, s_2\}$；
  4. $Y_3$：加入 $\text{CPre}(Y_2) = \{s_0\}$，于是 $Y_3 = \{s_0, s_1, s_2\}$（3 步稳定！）。
* 若存在一个系统永远无法到达 $G_1$ 的“陷阱”状态 $s_{\text{dead}}$，它就绝不会进入 $Y$，从而在外层 $\nu Z$ 迭代中从 $Z_1$ 被剔除，随后 $\mu Y$ 在 $Z_1$ 上重新运行直至 $Z$ 稳定！

---

## 3. 利用观察器将 Dwyer 等人的模式编码到 GR(1)

针对 GR(1) 的常见质疑是：*“但我的保证涉及‘在请求 `req` 之后、`ack` 出现前绝不出错’这类规则，这并不是 $\Box\Diamond G_j$ 的形式啊！”*
在工业实践中，**Dwyer 等人的 55 种 LTL 规约模式**几乎全部可以通过在 $\theta^S$ 与 $\rho^S$ 中引入**确定性观察器辅助变量**（1 或 2 比特的小型监视器）自动翻译为 GR(1) [8, 53]。

**逐步示例：翻译强制响应（“每个 `req` 最终都必须产生 `ack`”）**
在纯 LTL 中，我们写作 $\Box(\text{req} \rightarrow \Diamond \text{ack})$。由于 $\Diamond\text{ack}$ 嵌套在 $\Box$ 内部，该公式*不属于* $\Box\Diamond G_j$ 语法形式。如何用辅助布尔观察器 `pend`（“存在待处理请求”）解决？
1. **初始状态（$\theta^S$）：** `pend = req & !ack`（若一开始就有请求且未响应，则标记为待处理）。
2. **监视器的确定性转移（$\rho^S$）：**
   $$\text{next}(\text{pend}) \leftrightarrow \bigl(\text{next}(\text{req}) \lor (\text{pend} \land \neg \text{ack})\bigr) \land \neg \text{next}(\text{ack})$$
   *（若此前存在未响应的待处理请求，或下一拍来了新请求，且下一拍仍未用 `ack` 响应，则 `pend` 继续保持为真）。*
3. **纯公平性目标（$\Box\Diamond G_j$）：** $\Box\Diamond(\neg \text{pend})$！

**为什么它有效？** 一旦 `pend` 在某一步变为真，只有当 `ack` 发生时它才能回到假！要求 $\neg\text{pend}$ *无穷多次*发生（$\Box\Diamond \neg\text{pend}$），就保证了没有任何请求会永远处于挂起状态！**Spectra** 通过 `pRespondsToS` 和 `PREV(...)` 等原语原生实现了这些模式 [53, 56]。

下表展示了观察器 `pend` 在 4 个具体周期中的运行情况：

| 周期 $t$ | 输入（`req`） | 输出（`ack`） | 监视器状态（`pend`） | 说明 |
| :--- | :--- | :--- | :--- | :--- |
| **$t = 0$** | `1` | `0` | **`1`**（`req & !ack`） | 请求到达且尚未响应 |
| **$t = 1$** | `0` | `0` | **`1`**（`pend & !ack`） | 即使 `req = 0`，`pend` 仍牢记欠下的响应！ |
| **$t = 2$** | `0` | `1` | **`0`**（`!next(ack)` 不成立） | 系统响应 `ack = 1`；欠账结清（`!pend`）！ |
| **$t = 3$** | `1` | `1` | **`0`**（当拍即时响应） | 请求在同一周期获批（`ack = 1`） $\implies$ 无待处理债务 |

---

## 4. Spectra 实战实验室（`Arbiter2.spectra`）

**Spectra** 工具 [56] 提供了直观的声明块：`env`（输入 $\mathcal{X}$）、`sys`（输出 $\mathcal{Y}$）、`asm ini`/`asm alw`/`asm alwEv`（假设 $\theta^E, \rho^E, A_i$）以及 `gar ini`/`gar alw`/`gar alwEv`（保证 $\theta^S, \rho^S, G_j$）。

```mermaid
flowchart TD
    Write["编写 .spectra（env, sys, asm, gar）"] --> Check["Spectra：基于 BDD 的 mu-演算不动点（O(mn|S|^2)）"]
    Check -->|"可实现"| Synth["综合 Mealy 控制器（BDD / Java / C）"]
    Check -->|"不可实现"| Core["提取不可实现核心（Unrealizable Core）"]
    Core --> Contra["生成具体环境反策略"]
    Contra --> Fix["调整假设（asm）或修正保证（gar）"]
    Fix --> Check
```

### 规约 1：可实现的资源仲裁器（`Arbiter2.spectra`）

```text
spec Arbiter2

// 由环境（客户端）控制的变量
env boolean req0;
env boolean req1;

// 由系统（仲裁器）控制的变量
sys boolean gnt0;
sys boolean gnt1;

// 系统初始条件 (theta^S)：第 0 周期无任何授权
gar ini !gnt0 & !gnt1;

// 安全性 1 (rho^S)：严格互斥（绝不同时授予两者）
gar alw !(gnt0 & gnt1);

// 安全性 2 (rho^S)：仅向当前确实发起请求的客户端授权
gar alw gnt0 -> req0;
gar alw gnt1 -> req1;

// 公平性 / 活性 (G_1 与 G_2)：每个请求最终都会得到响应
// （或者客户端停止请求）
gar alwEv req0 -> gnt0;
gar alwEv req1 -> gnt1;
```

**逐步分析：**
* 该文件是**可实现的**：如果客户端 0 请求（`req0 = true`）且客户端 1 也请求（`req1 = true`），仲裁器只需交替授权（偶数步 `gnt0 = true`，奇数步 `gnt1 = true`），即可同时遵守互斥性并无穷多次访问 `req0 -> gnt0` 与 `req1 -> gnt1`！

### 规约 2：制造不可实现性、阅读核心与修复

现在添加一条贴近实际总线的需求：*“一旦开始授权，客户端至少需要连续 2 个周期的访问权（`gnt0` 在下一周期必须保持开启）”*：

```text
// 添加后会引发不可实现性的规则：
gar alw (gnt0 & !PREV(gnt0)) -> next(gnt0);
```

在 **Spectra** 中运行可实现性检查与 *unrealizable core* 分析（通过 CLI 或 Eclipse IDE 运行 `spectra-tutorial` [56]）：
1. **判定结果：** `Result: Specification is UNREALIZABLE`。
2. **不可实现核心（*Unrealizable Core*）：** Spectra 精准高亮产生冲突的最小规则子集：
   * `gar alw gnt0 -> req0;`
   * `gar alw (gnt0 & !PREV(gnt0)) -> next(gnt0);`
3. **提取出的环境反策略：**
   * 第 $t=0$ 步：环境发送 `req0 = true`。系统可以等待或授权；为满足 `alwEv req0 -> gnt0`，系统最终必须响应 `gnt0 = true`（此时 `PREV(gnt0) = false`）。
   * 第 $t+1$ 步：系统刚拉高 `gnt0 = true`，环境便恶意拉低 `req0 = false`！
   * 致命冲突：持续时间规则要求 `next(gnt0) = true`，而 `gnt0 -> req0` 在 `req0 = false` 时禁止 `gnt0 = true`！
4. **修复方案（*Assume-Guarantee*）：** 以**环境假设**（`asm`）的形式明确写明客户端应遵守的协议：
   ```text
   // 假设：若客户端刚获得访问授权，在完成最小周期前不会撤销请求：
   asm alw (gnt0 & !PREV(gnt0)) -> next(req0);
   ```
   加上这条 `asm` 后，规约重新变为**可实现的**，Spectra 即可生成完整的 BDD/C/Java 控制器 [56]。

---

## 5. 实践路线图（第 29 周）

1. 克隆并配置 **`spectra-tutorial`** 仓库 [56]。
2. 编写并综合完整的 `Arbiter2.spectra`，增加辅助变量或响应模式（`pRespondsToS`）以确保即便请求闪烁也能保证不漏响应。
3. 故意诱发第 4 节中的冲突，检查生成的 *unrealizable core* 与反策略，然后通过添加恰当的 `asm` 假设恢复可实现性 [40, 56]。

### Spectra 快速调试清单
* **一上来就报不可实现？** 检查是否遗漏了关于环境输入的持久性 `asm`（例如请求在被满足前不能消失），或者两条 `gar alw` 在同一周期内自相矛盾。
* **综合瞬间完成，但控制器什么正事都不做？** 怀疑存在**空虚满足**——系统设法破坏了某条 `asm alwEv`，或该 `asm alwEv` 本身就与 `asm alw` 冲突 [40, 56]。
* **公式超过几十个布尔变量导致膨胀？** 缩小整型变量范围（`Int(0..N)`），并使用辅助谓词（`define`）保持 BDD 紧凑 [56]。

### Spectra 关键字与 GR(1) 公式对照汇总

| Spectra 语法结构 | GR(1) 数学分量 | 工程含义 |
| :--- | :--- | :--- |
| `env boolean x;` / `sys boolean y;` | $\mathcal{X}$ / $\mathcal{Y}$ | 声明环境输入与系统输出 |
| `asm ini ...;` / `gar ini ...;` | $\theta^E$ / $\theta^S$ | 约束初始周期 $t=0$ |
| `asm alw ...;` / `gar alw ...;` | $\Box \rho^E$ / $\Box \rho^S$ | 始终成立的不变式与 `next(...)` 转移 |
| `asm alwEv ...;` / `gar alwEv ...;` | $\Box\Diamond A_i$ / $\Box\Diamond G_j$ | 无穷多次成立的循环公平性 |

---

## 参考文献

* **[8]** *GR(1) synthesis for LTL specification patterns* — [SciSpace](https://scispace.com/pdf/gr-1-synthesis-for-ltl-specification-patterns-1r7liy8k96.pdf)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[53]** *GR(1) synthesis for LTL specification patterns* — [ResearchGate](https://www.researchgate.net/publication/299909728_GR1_synthesis_for_LTL_specification_patterns)
* **[55]** *GR(1) Reactive Synthesis* — [Emergent Mind](https://www.emergentmind.com/topics/generalized-reactivity-of-rank-1-gr-1)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)

---

## 导航

* **上级：** [关卡 15：反应式综合](./README.md)
* **上一篇：** [02 — 通用 LTL 综合复杂度（2EXPTIME）与奇偶博弈](./02-ltl-synthesis-complexity-and-parity-games.md)
* **下一篇：** [04 — 现代通用 LTL 综合：Strix（Owl）与 TSL](./04-strix-owl-and-tsl.md)
