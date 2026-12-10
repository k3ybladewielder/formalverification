# 02 — 安全性（Safety）、活性（Liveness）与公平性（Fairness）

[返回关卡 07 目录](./README.md) | [上一节：01 — 迁移系统与并发建模](./01-transition-systems-and-concurrency.md) | [下一节：03 — 时序逻辑 LTL、CTL 与 CTL*](./03-ltl-and-ctl-temporal-logics.md)

---

假设你已经构建了并发系统的迁移系统 $TS$。现在你需要回答：**系统“正确工作”究竟意味着什么？** 在工程实践中，当工程师说“系统卡死了”时，往往混淆了三种截然不同的故障：
* ***Deadlock*（死锁）：** 没有任何一方能继续推进——例如 *Thread A* 持有 *Lock 1* 并等待 *Lock 2*，而 *Thread B* 持有 *Lock 2* 并等待 *Lock 1*。系统冻结在一个无出边的状态（$\text{Post}(s) = \emptyset$）。
* ***Livelock*（活锁）：** 进程仍在持续执行指令（CPU 占用率高达 100%！），却在原地兜圈子而毫无有效进展——就像走廊里迎面走来的两个人反复向同一侧让路，始终无法错身通过。
* ***Starvation*（饥饿）：** 系统整体仍在向前推进（其他进程可以正常进出临界区），但某个特定进程却始终得不到调度机会，只能无限期等待下去。

这些故障对应着两类基本的数学性质：**安全性（Safety）**（“坏事永不发生”，在有限时间内即可被破坏，如死锁）和**活性（Liveness）**（“好事终将发生”，仅在无穷执行中才会失败，如活锁与饥饿）。更重要的是：在基于交错并发的模型中，如果不通过**公平性（*fairness*）**排除荒谬的调度器，几乎所有活性性质都会被人为证伪 [38]。

| 故障类型 | $TS$ 行为特征 | 时序分类 | 两进程最小示例 |
| :--- | :--- | :--- | :--- |
| ***Deadlock*** | 到达没有任何出边的终止状态（$\text{Post}(s) = \emptyset$）[38] | ***Safety***（到达停滞点的有限坏前缀） | $P_0$ 持 $L_1$ 等 $L_2$；$P_1$ 持 $L_2$ 等 $L_1$ |
| ***Livelock*** | 系统持续在环中迁移，但无任何进程取得有效进展 | ***Liveness***（在无效循环中的无穷执行） | $P_0$ 与 $P_1$ 获取 $L_1$/$L_2$ 后发现冲突、同时释放并无限重试 |
| ***Starvation*** | 某进程正常推进，而另一进程被永久遗忘 | ***Liveness***（忽略某进程的无穷 *lasso*） | $P_0$ 无穷次进出信号量；$P_1$ 从未被调度 [38] |

---

## 核心概念与术语

### 1. 线性时间性质、*Safety* 与 *Liveness*
* **线性时间性质（$P \subseteq (2^{AP})^\omega$）：** 包含所有被认为“正确”或可接受的无穷轨迹的集合。当系统产生的**每一条**可能轨迹都落在 $P$ 内时，即 $\text{Traces}(TS) \subseteq P$，称系统满足该性质（$TS \models P$）[38]。
* **不变式（$\Phi$）：** 最简单也最常见的 *safety* 性质：一个必须在系统**所有**可达状态中均为真的布尔条件 $\Phi$（例如 `!(crit_0 && crit_1)`）[38]。
* **安全性性质（*Safety*）：** “坏事永不发生”（*nothing bad ever happens*）。其数学特征是：一旦某条轨迹违反该性质，违规必然已在**有限时间**内不可挽回地发生 [38]。
* **坏前缀（*Bad Prefix*, $\hat{\sigma}$）：** 一段有限观测序列 $\hat{\sigma} \in (2^{AP})^+$，它已经无可挽回地破坏了某条 *safety* 性质，使得**没有任何未来延续**能够补救这次执行 [38]。
* **活性性质（*Liveness*）：** “好事终将发生”（*something good eventually happens*）。这意味着无论已经历了多么漫长的有限历史，系统在未来**依然有可能**兑现承诺 [38]。
* **Lasso（套索/环状路径）：** 有限 $TS$ 中任何无穷反例的标准形态：由通往某状态的**有限前缀** $\hat{\sigma}_1$，接上一个无限重复的**环** $\hat{\sigma}_2$ 构成（$\hat{\sigma}_1 (\hat{\sigma}_2)^\omega$）[38]。由于有限 $TS$ 仅含有限个状态，任何永不兑现承诺的无穷轨迹必然会重复经过某些状态从而形成 *lasso*！

### 2. 公平性（*Fairness*）
* **虚假饥饿（*Spurious Starvation*）：** 当模型允许调度器永远只运行进程 0、而完全无视已就绪的进程 1 时，验证器所报出的虚假告警 [38]。
* **无条件公平性（*Unconditional Fairness*）：** 要求特定动作无论当前是否被使能都必须无穷次执行（若进程可能在信号量处合法阻塞，此条件过于严苛）[38]。
* **弱公平性（*Weak Fairness* / *Justice*）：** *“一直处于就绪状态的进程不能被永远忽视。”* 若某个动作自某一时刻起**持续保持使能**而不中断，则它必须被无穷次执行 [38]。
* **强公平性（*Strong Fairness* / *Compassion*）：** *“反复获得机会的进程终将得以推进。”* 若某个动作被**无穷次使能**（即使在两次机会之间失去使能），则它必须被无穷次执行 [38]。

---

## 1. 形式化分类学：*Safety* vs. *Liveness*

非形式化的描述容易产生误导：例如，*“服务器最多在 5 秒内响应”* 听起来像“好事发生”（*liveness*），但它实际上是 **safety**！为什么？因为如果到了第 6 秒仍无响应，该性质就已经**永远被破坏了**——这段 6 秒的有限历史就是一个不可逆转的坏前缀！因此我们需要 Baier & Katoen 的严谨形式化定义 [38]：

### 1.1 *Safety* 的形式化定义

$$P \text{ 是 } \textit{safety} \iff \forall \sigma \notin P,\; \exists \hat{\sigma} \in \text{pref}(\sigma) \text{ 有限，使得 } \forall \sigma' \in (2^{AP})^\omega,\; \hat{\sigma}\sigma' \notin P$$

**自然语言读法：** *“性质 $P$ 是安全性（safety）性质，当且仅当对于每条不满足 $P$ 的坏轨迹 $\sigma$，都存在一个有限初始片段 $\hat{\sigma}$（坏前缀），使得无论之后发生什么（$\sigma'$），没有任何无穷扩展 $\hat{\sigma}\sigma'$ 能够属于 $P$。”*

**坏前缀的具体例子：**
* **互斥性**（“永不同时处于临界区”）：若在第 4 步出现 $\{\text{crit}_0, \text{crit}_1\}$，截至第 4 步的有限前缀就已经是坏前缀；哪怕第 5 步两者都退出，错误也已既成事实。
* **无死锁**：在第 $k$ 步到达无出边的状态，即构成长度为 $k$ 的坏前缀。
* **带固定期限的请求-响应协议**：若第 1 步出现 `req`，而第 2、3、4 步均无 `ack`，则这 4 步前缀已破坏“最多 3 步内响应”的约束。

### 1.2 *Liveness* 的形式化定义

$$P \text{ 是 } \textit{liveness} \iff \forall \hat{\sigma} \in (2^{AP})^*,\; \exists \sigma' \in (2^{AP})^\omega \text{ 使得 } \hat{\sigma}\sigma' \in P$$

**自然语言读法：** *“性质 $P$ 是活性（liveness）性质，当且仅当对于系统迄今为止经历过的任意有限历史 $\hat{\sigma}$，总是存在某种合法的无穷延续 $\sigma'$ 仍能满足 $P$。”*

直接推论：任何 *liveness* 性质**都不存在坏前缀**（$\text{BadPref}(P) = \emptyset$）。你永远不能指着第 1000 步说“它在这里失败了”，因为在 第 1001 步时承诺仍有可能兑现！因此，证明 *liveness* 失败的唯一方式是给出一条**完整的无穷执行**——在有限 $TS$ 中即一条 **lasso** [38]。

### 1.3 Alpern 与 Schneider 分解定理（1985）

那么混合规约呢？例如 *“临界区永不冲突**且**每个请求最终都会收到响应”*。Alpern 与 Schneider 证明了一个令人惊叹的定理：**每一条**线性时间性质都可以精确拆解为两块——一条 *safety* 性质与一条 *liveness* 性质 [38]：

$$P = P_{\text{safe}} \cap P_{\text{live}}$$

**自然语言读法：** *“任何线性时间性质 $P$ 都精确等于某条安全性性质 $P_{\text{safe}}$ 与某条活性性质 $P_{\text{live}}$ 的交集。”*

#### 分解定理实战示例
考虑复合需求 $P$：*“永不发生冲突（`!(crit0 && crit1)`）**且**每个请求（`req`）最终都会得到确认（`ack`）。”*
1. **$P_{\text{safe}}$ 部分是什么？** 所有在任何状态中都不出现 `{crit0, crit1}` 的轨迹。若在第 5 步发生冲突，我们就得到了一个**长度为 5 的坏前缀**。
2. **$P_{\text{live}}$ 部分是什么？** 若直接定义为*“每个 `req` 都收到 `ack`”*，在需要联合保证不变式时还需借助拓扑构造：我们将 $P_{\text{live}}$ 定义为*“要么整条轨迹完整满足 $P$，要么它已经在某个有限前缀中违反了 $P_{\text{safe}}$”*（即 $\text{closure}(P) = P_{\text{safe}}$，且 $P_{\text{live}} = P \cup ((2^{AP})^\omega \setminus P_{\text{safe}})$）[38]！
   * 看看为何 $P_{\text{live}}$ 是纯粹的 *liveness*：给定任意有限前缀 $\hat{\sigma}$，要么它已经破坏了 `!(crit0 && crit1)`（那么任意无穷延续都落入 $(2^{AP})^\omega \setminus P_{\text{safe}} \subseteq P_{\text{live}}$！），要么它尚未破坏（那么我们总能将其延续下去，在不发生冲突的前提下用 `ack` 回复所有挂起的 `req`）！
3. **在工具工程实践中的意义：** 所有模型检测器都将算法划分为两大家族——用于检查 $P_{\text{safe}}$ 的可达性搜索（BFS/DFS），以及用于检查 $P_{\text{live}}$ 的环路搜索（*lassos*）[38]。

### 1.4 在状态图中区分 *Deadlock*、*Livelock* 与 *Starvation*
观察这三种故障在极小迁移图中的表现形式：
* **死锁（无出边状态）：** $s_0 \xrightarrow{\text{lock}_A} s_1 \xrightarrow{\text{lock}_B\text{?}} \emptyset$。在 $s_1$ 处 $\text{Post}(s_1) = \emptyset$。这是一个 ***safety*** 违规：前缀 $[s_0, s_1]$ 已使执行彻底失败。
* **活锁（无进展环）：** $s_0 \xrightarrow{\text{try}} s_1 \xrightarrow{\text{conflict\_backoff}} s_0$。系统在 $s_0$ 与 $s_1$ 间以 100% CPU 来回震荡，但环 $(s_0 s_1)^\omega$ 中从未发生 `progress`——这是 ***liveness*** 违规。
* **饥饿（仅一方推进的环）：** $s_0 \xrightarrow{\text{P0\_enter}} s_1 \xrightarrow{\text{P0\_exit}} s_0$，尽管图中还存在分支 $s_0 \xrightarrow{\text{P1\_enter}} s_2$，但调度器永远选择 $(s_0 s_1)^\omega$——这是需要 **fairness** 约束才能解决的 ***liveness*** 违规 [38]。

```mermaid
flowchart LR
    P["线性时间性质 P"] -->|"Alpern-Schneider 定理"| DEC["P = P_safe ∩ P_live"]
    DEC --> SAFE["P_safe: 由有限坏前缀证伪"]
    DEC --> LIVE["P_live: 仅能由无穷 Lasso 证伪"]
    SAFE --> BFS["算法: 可达性搜索 (BFS / DFS)"]
    LIVE --> NDFS["算法: 环路检测 + 公平性"]
```

---

## 2. 为何存在 *Fairness*——以及弱公平与强公平的区别

回到模块 01 的**双进程二元信号量**系统（$y \in \{0, 1\}$）：
* $P_0$ 循环执行 `noncrit0` $\xrightarrow{\text{req}_0\,(y>0)}$ `crit0` $\xrightarrow{\text{rel}_0}$ `noncrit0`。
* $P_1$ 循环执行 `noncrit1` $\xrightarrow{\text{req}_1\,(y>0)}$ `crit1` $\xrightarrow{\text{rel}_1}$ `noncrit1`。

我们希望证明 *liveness* 性质 *“若 $P_1$ 想要进入，最终 $P_1$ 能够进入”*。在没有任何公平性限制的模型中，验证器可以在迁移图中找到下面这条完全合法的 **lasso**：
$$(\text{noncrit}_0, \text{noncrit}_1, y=1) \xrightarrow{\text{req}_0} (\text{crit}_0, \text{noncrit}_1, y=0) \xrightarrow{\text{rel}_0} (\text{noncrit}_0, \text{noncrit}_1, y=1) \xrightarrow{\text{req}_0} \dots$$

在这个无穷循环中，$P_0$ 无穷次获取并释放信号量，而 $P_1$ **从未**被调度器选中！这虽然在形式上破坏了无饥饿性，但在拥有合理调度器的真实机器上，一个已就绪的进程不太可能被永远忽略。为了过滤这类病态路径，我们引入公平性规则 [38]：

### 2.1 三级公平性对比

| 级别 | 关于动作 $a$ 的公式 | 中文读法 | 实践中的约束效果 |
| :--- | :--- | :--- | :--- |
| **无条件公平性** | $\Box \Diamond \, \text{taken}(a)$ | *“动作 $a$ 始终最终被执行”* | $a$ 发生无穷多次，即便被阻塞亦然（少见） |
| **弱公平性（WF）** | $\Diamond \Box \, \text{enabled}(a) \to \Box \Diamond \, \text{taken}(a)$ | *“若 $a$ 自某时刻起**始终**保持使能，则它被执行无穷多次”* | 禁止永远忽略从未失去执行资格的进程（如 Peterson 算法）[38] |
| **强公平性（SF）** | $\Box \Diamond \, \text{enabled}(a) \to \Box \Diamond \, \text{taken}(a)$ | *“若 $a$ 被**无穷次**使能（哪怕间断使能），则它被执行无穷多次”* | 在信号量、队列等竞争资源场景中不可或缺 [38] |

三者之间存在严格的蕴涵关系：
$$\text{无条件公平性} \implies \text{强公平性（SF）} \implies \text{弱公平性（WF）}$$
*（每条强公平执行也必然是弱公平的，反之则不成立！）*

### 2.2 逐步剖析：为何 *Weak Fairness* 在信号量场景下失效？

让我们逐拍分析上述信号量示例中的**精确 lasso**，记录每个时刻 $t = 0, 1, 2, 3, \dots$ 的系统状态、动作 $\text{req}_1$ 是否被使能（`enabled`）以及是否被执行（`taken`）：

| 步骤 $t$ | 状态 `(l0, l1, y)` | 执行的动作 | `enabled(req_1)`? | `taken(req_1)`? | $P_1$ 发生了什么？ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0** | `(noncrit0, noncrit1, y=1)` | $\text{req}_0$ | **是**（`y == 1`） | 否 | $P_1$ 本可以进入，但调度器选择了 $P_0$ |
| **1** | `(crit0, noncrit1, y=0)` | $\text{rel}_0$ | **否**（`y == 0`） | 否 | 信号量被占用：$\text{req}_1$ 被**禁用**！ |
| **2** | `(noncrit0, noncrit1, y=1)` | $\text{req}_0$ | **是**（`y == 1`） | 否 | $P_0$ 释放后又抢先在 $P_1$ 之前重新获取！ |
| **3** | `(crit0, noncrit1, y=0)` | $\text{rel}_0$ | **否**（`y == 0`） | 否 | 再次被禁用！ |
| **$\dots$** | *（无穷循环 $0 \leftrightarrow 1$）* | $\text{req}_0, \text{rel}_0, \dots$ | **在 `T, F, T, F...` 间震荡** | **始终为 `F`！** | $P_1$ 遭受**永久饥饿** |

现在分别用两条公平性定义来检验这张无穷表：
* **该循环违反了对 $\text{req}_1$ 的弱公平性（WF）吗？** **没有！** WF 的前件是 $\Diamond \Box \, \text{enabled}(\text{req}_1)$（“自某步 $t$ 起，`enabled(req_1)` 连续不断地保持为真”）。由于 `enabled(req_1)` 在所有奇数步（$t=1, 3, 5, \dots$）都会跌回 `F`，WF 的前件为**假**，蕴涵式 `F -> ...` 空真通过！因此即便开启了 WF，模型检测器依然会报出 $P_1$ 饥饿的反例 [38]。
* **该循环违反了对 $\text{req}_1$ 的强公平性（SF）吗？** **是的！** SF 的前件是 $\Box \Diamond \, \text{enabled}(\text{req}_1)$（“`enabled(req_1)` 无穷次重新变为真”）。由于它在所有偶数步（$t=0, 2, 4, \dots$）均为 `T`，前件为**真**，于是 SF 要求 `taken(req_1)` 也必须无穷次为 `T`。而表中 `taken(req_1)` 始终为 `F`，因此该执行**违反了 SF**——验证器从而剔除这条虚假的 *lasso*，证明 $P_1$ 必定能进入临界区！[38]

---

## 3. 黄金法则：公平性永不修复 *Safety*

Baier & Katoen 的一项基本定理保证了**可实现的公平性假设（如 WF 与 SF）不会改变任何 *safety* 性质的真假** [38]：

$$TS \models_{\text{WF/SF}} P_{\text{safe}} \iff TS \models P_{\text{safe}}$$

**原因何在？** 因为如果系统违反了一条 *safety* 性质，它就拥有一个可在少数几步内到达的**有限坏前缀** $\hat{\sigma}$。在通过该有限前缀犯下错误之后，系统完全可以在接下来的无穷时间内以完美公平的方式继续运行（$\hat{\sigma}\sigma_{\text{fair}}$），而这条公平路径依然违反了该 *safety* 性质 [38]！

> [!IMPORTANT]
> **工程准则：** 若某条 *safety* 性质（如互斥性或数据不变式）失败了，**切勿**试图通过添加 *fairness* 来“修复”它——这既无效，也可能暴露出你构造了一条自相矛盾的公平性假设（*vacuity*，空洞满足）。*Fairness* 仅服务于 *liveness* 性质 [38]。

### 3.1 快速分类指南（心智核对清单）
在实际工程中对任意自然语言需求进行分类时，按顺序问以下两个问题：
1. **“是否存在某个有限时刻，使得我当时就能一锤定音地说‘完了，无论后面发生什么都补救不了了’？”**
   * 若为**是** $\implies$ 包含 ***Safety*** 成分（或本身就是纯 *safety*，如固定期限 `<= 3 步`、不变式、无死锁）。
2. **“即便系统把该需求推迟 100 万步，在第 100 万零 1 步时它还能满足吗？”**
   * 若**对任意合法有限历史均为是** $\implies$ 为纯 ***Liveness***（如 `最终响应`、`无穷次发生`）。
   * 若两者兼有（如 *“永不崩溃且最终响应”*），则运用 Alpern–Schneider 分解为 $P_{\text{safe}} \land P_{\text{live}}$ [38]！

---

## 4. 关键陷阱

1. **不切实际的强公平性：** 若底层硬件实际上并不保证多核之间的公平仲裁（比如更靠近 L3 缓存的核心可能 100% 赢得争抢），却在验证 *spinlock* 或无锁队列的无饥饿性时假设 SF，就会制造虚假的安全感。仅当真实调度器或仲裁器提供轮转保证或 FIFO 队列时才可使用 SF。
2. **不可能公平性导致的空洞满足（*Vacuity*）：** 若你为仅在初始化阶段执行一次的动作 $a$ 写了无条件公平性 $\Box\Diamond a$，那么 $TS$ 中没有任何路径满足该公平性（$\text{FairPaths} = \emptyset$），导致**所有** *liveness* 性质都会空洞地通过为“真”！[38]
3. **把固定期限错判为 *Liveness*：** 如第 1 节所述，*“ack 在发送后至多 $K$ 步内到达”* 是 *safety*（存在长度为 $K+1$ 的坏前缀）；*“ack 在未来某个无上限时刻到达”* 才是 *liveness* [38]。

---

## 5. 实验指导（第 13 周 — 第二部分）

完成第 13 周分类练习 [14, 38]：

1. **10 条自然语言规约分类：**
   * 考虑以下 10 条并发系统与协议需求：
     1. *两个进程永远不会同时处于临界区。*
     2. *在竞争信号量上等待的进程最终能够进入。*
     3. *系统永远不会到达没有任何出边迁移的状态。*
     4. *若点击了发送按钮，消息将在未来某一时刻被送达。*
     5. *没有任何消息会在尚未被发送前就被送达。*
     6. *处于无竞争重试循环中的进程最终会退出等待。*
     7. *数据包在发送后至多 3 个时钟周期内得到确认。*
     8. *系统永不崩溃，且每次请求后总会返回主页。*
     9. *信号量计数器永远不会变为负数。*
     10. *只要进程希望进入，它就能无穷次获得访问权限。*
   * 对每一条写出：(a) 属于 *safety*、*liveness* 还是复合性质（若复合，按 Alpern–Schneider 分解）；(b) 若含 *safety* 成分，给出一个显式的坏前缀例子；(c) 若属于 *liveness*，说明它需要 WF 还是 SF。
2. **信号量路径追踪：**
   * 在纸上画出第 2.2 节中二元信号量的 2 状态 *lasso*，并在每个状态标明 `enabled(req_1)` 为 `T` 还是 `F`，从而论证为何 WF 失效而 SF 奏效 [38]。

---

## 参考文献

* **[14]** Principles of Model Checking - Wikipedia.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press（第 3 章：*Linear-Time Properties*）。

---

## 导航

* **顶部：** [返回关卡 07 目录](./README.md)
* **上一节：** [01 — 迁移系统与并发建模](./01-transition-systems-and-concurrency.md)
* **下一节：** [03 — 时序逻辑 LTL、CTL 与 CTL*](./03-ltl-and-ctl-temporal-logics.md)
