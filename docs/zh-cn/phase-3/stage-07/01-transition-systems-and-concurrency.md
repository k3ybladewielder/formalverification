# 01 — 迁移系统与并发建模

[返回关卡 07 目录](./README.md) | [下一节：02 — 安全性（Safety）、活性（Liveness）与公平性（Fairness）](./02-safety-liveness-and-fairness.md)

---

设想两个简单的程序（两条线程）在同一台服务器上运行，并共同对共享计数器 `x`（初值为 `0`）执行自增操作：两者都只执行一行 C 或 Python 代码 `x = x + 1;`。直觉上，两条线程全部结束后，我们期望 `x` 的值为 `2`。然而，在多核 CPU 的真实并发环境下，如果你把这段代码在单元测试中运行 1000 次，几乎每次都会看到 `x == 2`——直到某一次在高负载生产环境中突然出现 **`x == 1`**！这个经典并发缺陷被称为**丢失更新（*lost update*）**。

为什么传统测试难以捕获它？因为 `x = x + 1` **并不是一个不可分割的原子步**：处理器会将其拆分为三条独立指令（`读取 x`、`加 1`、`写回 x`），而操作系统可以在指令之间的任意边界切换（*交错执行*）这两条线程。为了能够从数学上严谨推理**所有**可能的交错顺序——而不依赖随机测试的运气——我们必须把并发程序与通信协议翻译成一个精确的数学对象：**迁移系统（*Transition System*, $TS$）** [1, 14, 38]。

---

## 核心概念与术语

### 1. 迁移系统的基本构件
* **状态（$s \in S$）：** 系统在某一时刻的完整“瞬时快照”。在并发程序中，状态包含所有全局变量与局部变量的值，**加上**每个进程当前所处的指令行号（程序计数器 *program counter*, `pc`）[38]。
* **动作（$\alpha \in Act$）：** 标识一个原子计算步骤的名称/标签（例如 `load_0`、`store_1`、`send_msg`，或静默内部动作 $\tau$，读作 “tau”）。动作用于标明是*哪个*进程或组件迈出了这一步，并用于建模同步 [38]。
* **迁移关系（$\to \subseteq S \times Act \times S$）：** 有向边集合 $s \xrightarrow{\alpha} s'$，描述系统在状态 $s$ 下执行动作 $\alpha$ 后可以进入哪一个后继状态 $s'$ [38]。若从 $s$ 出发没有标注为 $\alpha$ 的边，则动作 $\alpha$ 在 $s$ 中未被使能。
* **初始状态（$I \subseteq S$）：** 系统可以开始执行的起始状态集合。通常仅有一个初始状态（$|I| = 1$），但当系统以未知参数启动时，$|I|$ 可以大于 1 [38]。
* **原子命题（$AP$）：** 我们关心的、关于状态的有限个布尔观测问题（真/假）。例如 $AP = \{\text{crit}_0, \text{crit}_1, \text{x\_eq\_1}\}$ [38]。
* **标注函数（$L : S \to 2^{AP}$）：** 一张映射表，将每个状态 $s$ 关联到在该状态中为真的原子命题精确子集。符号 $2^{AP}$ 读作“$AP$ 的所有子集构成的集合”（幂集）。时序性质**仅仅**观测标注 $L(s)$ [38]。
* **非确定性（Non-Determinism）：** 当从同一个状态 $s$ 出发存在**两条或更多可行迁移**时（例如：进程 0 可以迈出一步，*或者*进程 1 可以迈出一步；又或者网络数据包可能被送达，*或者*丢失），即发生非确定性。在形式化验证中，非确定性**并不**代表带概率分布的随机性——它意味着*“任意一条路径都可能发生，验证器必须检查全部路径”* [38]。

### 2. 执行、路径与轨迹
* **后继与前驱（$\text{Post}(s)$ 与 $\text{Pre}(s)$）：** $\text{Post}(s)$ 是从 $s$ 出发经单步可达的所有状态集合；$\text{Pre}(s)$ 是能经单步到达 $s$ 的所有状态集合 [38]。
* **终止状态（*Deadlock* / *Sink*）：** 没有任何出边迁移的状态 $s$（$\text{Post}(s) = \emptyset$）。对于执行 `return 0` 正常结束的顺序程序，停机是正常的；而对于应持续运行的服务器或协议，落入非预期的终止状态则是严重的**死锁（deadlock）**错误 [38]。
* **路径（*Path*, $\pi$）：** 从初始状态 $s_0 \in I$ 出发的极大状态序列 $s_0 s_1 s_2 \dots$，由合法迁移连接（$s_{i+1} \in \text{Post}(s_i)$），它要么无限延续下去，要么停在某个终止状态 [38]。
* **轨迹（*Trace*, $\text{trace}(\pi)$）：** 沿某条路径 $\pi = s_0 s_1 s_2 \dots$ 所观测到的命题序列，即 $\text{trace}(\pi) = L(s_0) L(s_1) L(s_2) \dots$ [38]。若 $\pi$ 是无穷路径，则 $\text{trace}(\pi)$ 属于 $(2^{AP})^\omega$——由 $AP$ 子集构成的无穷序列（$\omega$-字）集合 [38]。

### 3. 并发与通信
* **交错并发（*Interleaving*, $TS_1 \parallel TS_2$）：** 单核或多核上异步并发的标准数学模型：在每个离散步骤中，**仅有唯一一个**进程执行一条原子指令，但进程间的选择顺序完全任意 [38]。（即使两个核心在同一时钟周期内物理并行，无同步指令产生的可观测效果也等价于某种原子步的交错顺序。）
* **共享变量（*Shared Variables*）：** 多个进程共同读写的公共内存（如 `x`、`turn` 或 `lock`）。
* **动作同步（*Handshaking* / *Rendezvous*）：** 同步通信机制：两个进程**在完全相同的同一步骤中**共同执行某个动作 $\alpha \in H$（例如一方发送、另一方同时接收，中间无缓冲区）[38]。
* **状态空间爆炸（*State-Space Explosion*）：** 模型检测的最大障碍：组合 $n$ 个进程时，联合状态数量呈乘积级增长（即随 $n$ 呈指数爆炸）[1, 38]。

---

## 1. 迁移系统的形式化定义

根据 Baier 与 Katoen 的定义 [38]，一个**迁移系统（Transition System）**由六个组件构成：

$$TS = (S, Act, \to, I, AP, L)$$

**自然语言读法：** *“迁移系统 $TS$ 由状态集合 $S$、动作集合 $Act$、通过动作连接状态的迁移关系 $\to$、初始状态子集 $I$、可观测原子命题集合 $AP$，以及指明每个状态中哪些命题成立的标注函数 $L$ 组成。”*

形式化定义如下 [38]：
1. $S$ 是一个状态集合（当 $S$、$Act$ 与 $AP$ 均为有限集时，称 $TS$ 是**有限的**）。
2. $Act$ 是一个动作集合。
3. $\to \subseteq S \times Act \times S$ 是迁移关系（我们将 $(s, \alpha, s') \in \to$ 简记为 $s \xrightarrow{\alpha} s'$）。
4. $I \subseteq S$ 是初始状态集合。
5. $AP$ 是原子命题集合。
6. $L : S \to 2^{AP}$ 是标注函数。

### 1.1 为什么路径 $\neq$ 轨迹（以及为何补全终止状态）？

设想两个不同的状态 $s_1$ 和 $s_2$ 恰好拥有完全相同的标注 $L(s_1) = L(s_2) = \{\text{wait}_0\}$。尽管它们在内存中是不同的状态（例如内部计数器取值不同），但只能观测 $AP$ 的外部观测者看到的却是**完全相同的轨迹**！此外，为了使时序逻辑公式（LTL 与 CTL）不必处理“中途戛然而止”的路径，通常会对合法结束的终止状态添加一条人工的静默自环迁移（*stuttering*）$s_{\text{done}} \xrightarrow{\tau} s_{\text{done}}$ [38]。由此，每条极大路径都是无穷的：

$$\text{Traces}(TS) = \{ L(s_0) L(s_1) L(s_2) \dots \mid s_0 \in I \text{ 且 } \forall i \ge 0.\; s_i \to s_{i+1} \} \subseteq (2^{AP})^\omega$$

**自然语言读法：** *“$TS$ 的轨迹集合由所有从初始状态出发、沿合法迁移无限延续的路径所产生的标注序列 $L(s_0) L(s_1) \dots$ 构成。”*

---

## 2. 逐步实战示例：构建 *Lost Update* 的 $TS$

我们来**从零开始**、逐个状态地构建本模块开头所提问题的迁移系统：两个进程 $P_0$ 和 $P_1$ 在无锁（*mutex*）保护下同时自增 `x`（初值 `0`）。

在原子指令层面，每个进程 $P_i$（$i \in \{0, 1\}$）拥有一个私有本地寄存器 $r_i$，并经历程序位置（*program counters*）`l0`、`l1`、`l2`、`done` 执行三步：
* `l0 -> l1`：动作 `load_i`，执行 $r_i := x$（将共享内存读入寄存器）。
* `l1 -> l2`：动作 `add_i`，执行 $r_i := r_i + 1$（在私有寄存器内加 1）。
* `l2 -> done`：动作 `store_i`，执行 $x := r_i$（将结果写回共享内存）。
* `done -> done`：静默动作 $\tau$（保持在已完成位置）。

### 第 1 步：定义状态的格式
状态必须囊括决定未来行为的全部信息：`s = (pc0, pc1, x, r0, r1)`。
* 初始时刻，`x = 0`，`r0 = 0`，`r1 = 0`，且两个进程均位于 `l0`。
* 因此，$I = \{ s_0 \}$，其中 $s_0 = (\text{l0}, \text{l0}, x=0, r_0=0, r_1=0)$。

### 第 2 步：定义 $AP$ 与 $L$
我们要验证当两者都结束时是否有 `x == 2`。因此选取：
$$AP = \{ \text{both\_done}, \text{x\_is\_2} \}$$
例如：
* 在 $s_0 = (\text{l0}, \text{l0}, 0, 0, 0)$：两者均未结束且 $x=0$，故 $L(s_0) = \emptyset$。
* 在正确的终态 $(\text{done}, \text{done}, 2, 1, 2)$：两者均已结束且 $x=2$，故 $L(s) = \{\text{both\_done}, \text{x\_is\_2}\}$。
* 在出错的终态 $(\text{done}, \text{done}, 1, 1, 1)$：两者均已结束但 $x=1$，故 $L(s) = \{\text{both\_done}\}$。

### 第 3 步：按交错并发探索迁移
从 $s_0 = (\text{l0}, \text{l0}, 0, 0, 0)$ 出发，有两个动作处于使能状态：`load_0`（属于 $P_0$）或 `load_1`（属于 $P_1$）。我们在同一个结构中追踪两条不同路径：

1. **顺序执行（无问题——测试中看似总能通过！）：**
   * $s_0 = (\text{l0}, \text{l0}, 0, 0, 0) \xrightarrow{\text{load\_0}} (\text{l1}, \text{l0}, 0, r_0=0, 0)$
   * $\xrightarrow{\text{add\_0}} (\text{l2}, \text{l0}, 0, 1, 0) \xrightarrow{\text{store\_0}} (\text{done}, \text{l0}, x=1, 1, 0)$
   * $\xrightarrow{\text{load\_1}} (\text{done}, \text{l1}, 1, 1, r_1=1) \xrightarrow{\text{add\_1}} (\text{done}, \text{l2}, 1, 1, 2) \xrightarrow{\text{store\_1}} s_{\text{ok}} = (\text{done}, \text{done}, x=2, 1, 2)$。
   * 终态标注：$L(s_{\text{ok}}) = \{\text{both\_done}, \text{x\_is\_2}\}$。此路径一切正常！

2. **对抗性交错执行（*Lost Update*！）：**
   * $s_0 = (\text{l0}, \text{l0}, 0, 0, 0) \xrightarrow{\text{load\_0}} s_1 = (\text{l1}, \text{l0}, 0, 0, 0)$（$P_0$ 读到 $x=0$）。
   * **调度器切换至 $P_1$！** $s_1 \xrightarrow{\text{load\_1}} s_2 = (\text{l1}, \text{l1}, 0, 0, 0)$（$P_1$ 也读到了 $x=0$！）。
   * $s_2 \xrightarrow{\text{add\_0}} s_3 = (\text{l2}, \text{l1}, 0, 1, 0)$（$P_0$ 算出 $r_0=1$）。
   * $s_3 \xrightarrow{\text{add\_1}} s_4 = (\text{l2}, \text{l2}, 0, 1, 1)$（$P_1$ 算出 $r_1=1$）。
   * $s_4 \xrightarrow{\text{store\_0}} s_5 = (\text{done}, \text{l2}, x=1, 1, 1)$（$P_0$ 写入 `1`）。
   * $s_5 \xrightarrow{\text{store\_1}} s_{\text{bug}} = (\text{done}, \text{done}, x=1, 1, 1)$（$P_1$ 用 `1` 覆盖了 `x`！）。
   * 终态标注：$L(s_{\text{bug}}) = \{\text{both\_done}\}$ —— **`x_is_2` 为假！**

总共有多少种排序组合？$P_0$ 有 3 步，$P_1$ 有 3 步，共存在 $\binom{6}{3} = \frac{6!}{3!3!} = 20$ 条完整交错路径。模型检测器会构建完整的状态图，并在 6 步之内立即找到通往 $s_{\text{bug}}$ 的路径。

---

## 3. 并行组合的形式化规则（$TS_1 \parallel TS_2$）

当两个进程 $TS_1$ 与 $TS_2$ 在共享动作集 $H \subseteq Act_1 \cap Act_2$ 上同步时（例如 $H = \{\text{send\_msg}\}$，其中一方发送、另一方同时接收），乘积系统 $TS_1 \parallel_H TS_2$ 遵循三条操作规则（称为结构化操作语义 SOS 规则）[38]：

1. **$TS_1$ 的独立步**（当 $\alpha \notin H$）：
   $$\frac{s_1 \xrightarrow{\alpha}_1 s_1'}{\langle s_1, s_2 \rangle \xrightarrow{\alpha} \langle s_1', s_2 \rangle}$$
   *（含义：若 $TS_1$ 无需同步即可从 $s_1$ 迁移到 $s_1'$，则组合系统仅推进 $s_1$ 分量，保持 $s_2$ 不动。）*
2. **$TS_2$ 的独立步**（当 $\alpha \notin H$）：
   $$\frac{s_2 \xrightarrow{\alpha}_2 s_2'}{\langle s_1, s_2 \rangle \xrightarrow{\alpha} \langle s_1, s_2' \rangle}$$
3. **同步步（*Handshaking*）**（当 $\alpha \in H$）：
   $$\frac{s_1 \xrightarrow{\alpha}_1 s_1' \quad \land \quad s_2 \xrightarrow{\alpha}_2 s_2'}{\langle s_1, s_2 \rangle \xrightarrow{\alpha} \langle s_1', s_2' \rangle}$$
   *（含义：若 $\alpha$ 是同步动作，两个进程必须同时准备就绪才能一起执行 $\alpha$；否则，先到达的一方将阻塞等待另一方。）*

当进程通过**共享变量**而非同步信道通信时（$H = \emptyset$），每个进程由带有布尔守卫条件（如 `y > 0`）和变量更新效应（`y := y - 1`）的**程序图（$PG$）**描述。组合状态形如 $\langle \ell_1, \ell_2, \eta \rangle$，其中 $\eta$ 为各变量的当前赋值 [38]。

```mermaid
flowchart TD
    subgraph P1 ["进程 1 (二元信号量)"]
        N1["noncrit1"] -->|"req1: y > 0 / y := y - 1"| C1["crit1"]
        C1 -->|"rel1 / y := y + 1"| N1
    end
    subgraph P2 ["进程 2 (二元信号量)"]
        N2["noncrit2"] -->|"req2: y > 0 / y := y - 1"| C2["crit2"]
        C2 -->|"rel2 / y := y + 1"| N2
    end
    subgraph TS ["可达 TS (状态 = (l1, l2, y))"]
        S0["(noncrit1, noncrit2, y=1)"]
        S1["(crit1, noncrit2, y=0)"]
        S2["(noncrit1, crit2, y=0)"]
        S0 -->|"req1"| S1
        S0 -->|"req2"| S2
        S1 -->|"rel1"| S0
        S2 -->|"rel2"| S0
    end
```

请观察上图：`(l1, l2, y)` 的理论笛卡尔积有 $2 \times 2 \times 2 = 8$ 种组合（包括 `(crit1, crit2, y=0)`），但从 `(noncrit1, noncrit2, y=1)` 出发**仅有 3 个状态是可达的**！我们来逐步写出该二元信号量的完整六元组 $TS_{\text{sem}} = (S, Act, \to, I, AP, L)$ [38]：

* **$S$：** $\{ s_0 = (\text{noncrit}_1, \text{noncrit}_2, 1),\; s_1 = (\text{crit}_1, \text{noncrit}_2, 0),\; s_2 = (\text{noncrit}_1, \text{crit}_2, 0) \}$（或包含全部 8 个向量，其中 5 个不可达）。
* **$Act$：** $\{ \text{req}_1, \text{rel}_1, \text{req}_2, \text{rel}_2 \}$。
* **$\to$：** $\{ (s_0, \text{req}_1, s_1),\; (s_1, \text{rel}_1, s_0),\; (s_0, \text{req}_2, s_2),\; (s_2, \text{rel}_2, s_0) \}$。
* **$I$：** $\{ s_0 \}$（信号量初始空闲，$y = 1$）。
* **$AP$：** $\{ \text{crit}_1, \text{crit}_2 \}$。
* **$L$：** $L(s_0) = \emptyset$，$L(s_1) = \{\text{crit}_1\}$，$L(s_2) = \{\text{crit}_2\}$。

由于在任何可达状态中均不满足 $\{ \text{crit}_1, \text{crit}_2 \} \subseteq L(s)$，我们通过穷举检查便证明了互斥性成立 [38]！

---

## 4. Peterson 算法与原子粒度的影响

在面向两进程 $P_0$ 和 $P_1$ 的 **Peterson** 算法中，硬件并不提供信号量指令；进程仅使用对三个共享变量的普通读写：`b[0]`、`b[1]`（布尔变量，初值为 `false`，表示“希望进入”）和 `turn`（$\in \{0, 1\}$，表示“礼让轮次”）[38]。每个进程 $P_i$（$j = 1 - i$）执行：

1. `noncrit_i`：临界区外计算 $\to$ `b[i] := true`（声明意向）$\to$ `turn := j`（礼貌让出轮次）。
2. `wait_i`：当 `b[j] == true && turn == j` 成立时持续等待。
3. `crit_i`：临界区（其中 $crit_i \in L(s)$）。
4. 退出：`b[i] := false` $\to$ 返回 `noncrit_i`。

### 4.1 逐步追踪：为何颠倒赋值顺序会破坏 Peterson 算法
假设程序员将前两条指令顺序颠倒为先执行 `turn := j` **再执行** `b[i] := true`，状态记为 `(pc0, pc1, b0, b1, turn)`：

| 步骤 | 进程 / 动作 | 结果状态 `(pc0, pc1, b0, b1, turn)` | 发生了什么？ |
| :--- | :--- | :--- | :--- |
| **0** | 初始 $s_0$ | `(noncrit, noncrit, F, F, 0)` | 双方均在临界区外 |
| **1** | $P_0$: `turn := 1` | `(set_b0, noncrit, F, F, 1)` | $P_0$ 让出了轮次，但**尚未**置 `b0` 为真！ |
| **2** | $P_1$: `turn := 0` | `(set_b0, set_b1, F, F, 0)` | $P_1$ 也尚未置 `b1` 为真 |
| **3** | $P_1$: `b[1] := true` | `(set_b0, wait, F, T, 0)` | $P_1$ 到达 `wait` 时看到 `b0 == F`！ |
| **4** | $P_1$: 检查守卫 | `(set_b0, crit, F, T, 0)` | `b0 == F`，因此 $P_1$ **进入 `crit`！** |
| **5** | $P_0$: `b[0] := true` | `(wait, crit, T, T, 0)` | $P_0$ 置位 `b0` 并检查守卫；但此时 **`turn == 0`！** |
| **6** | $P_0$: 检查守卫 | **`(crit, crit, T, T, 0)`** | `turn != 1`，因此 $P_0$ **也进入 `crit`！** |

仅仅在 6 个原子交错步内，两个进程就同时闯入了临界区——若有人把 `turn := j; b[i] := true` 人工合并成一个原子步，这个缺陷将完全无法被发现！

下表总结了**原子粒度**抉择如何彻底改变建模结果：

| 建模决策 | 对状态空间的影响 | 实际后果 |
| :--- | :--- | :--- |
| **细粒度：** 将 `b[i] := true` 与 `turn := j` 拆为**两个独立步骤** | 产生更多中间状态 | 忠实于真实 CPU；若有人颠倒顺序（先 `turn := j` 后 `b[i] := true`），$TS$ 就能捕获双方同时进入 `crit_0` 与 `crit_1` 的缺陷！[38] |
| **人为粗粒度：** 将 `b[i] := true; turn := j;` 合并为单步原子操作 | 状态数更少、验证更快 | **掩盖真实缺陷！** 若 CPU 无对应复合原子指令，就会隐藏顺序颠倒的错误 |
| **大值域变量：** 使用 `int32` 替代 `0..2` | 每个变量 $2^{32}$ 个取值 | 立即引发状态爆炸；需要抽象或符号化方法（关卡 09–10）[1, 38] |
| **进程数规模（$N$）：** 从 2 个进程扩至 10 个进程 | 按 $O(|S_1|^N)$ 增长 | 朴素交错直接爆炸；需要 POR 与对称性约简（关卡 08）[1, 38] |

---

## 5. 关键陷阱

1. **混淆 $S_1 \times S_2$ 与可达状态：** 理论组合表中存在 `(crit1, crit2)` 并不代表有缺陷——仅当存在从 $I$ 出发到达它的路径时才构成错误 [38]。
2. **遗漏终止状态（静默死锁）：** 在验证基于无穷轨迹的时序性质前，务必先确认没有任何非预期状态满足 $\text{Post}(s) = \emptyset$。否则，人工添加的 $s \xrightarrow{\tau} s$ 可能会掩盖严重的阻塞故障 [38]。
3. **过度乐观的原子性假设：** 如果你在无锁共享内存模型中把 `x := x + 1` 建模为单一不可分迁移，验证器会报告“安全”，而生产环境中的 C/Rust 程序却在丢失更新。

---

## 6. 实验指导（第 13 周 — 第一部分）

基于第 13 周实验安排 [14, 38]：

1. **手工构建 $TS$：**
   * 选择 **Peterson** 算法（将 `b[i] := true` 与 `turn := 1 - i` 拆分为独立步骤）或第 3 节中的**二元信号量**模型。
   * 显式写出完整的六元组 $TS = (S, Act, \to, I, AP, L)$，使用原子命题 $AP = \{\text{wait}_0, \text{crit}_0, \text{wait}_1, \text{crit}_1\}$。
2. **纸上广度优先搜索（BFS）：**
   * 从 $I$ 出发，按层级（距离 0, 1, 2, ...）逐层列出所有可达状态，直至不再产生新状态，并绘制出最终状态图。
   * 确认在任意可达状态中均不满足 $\{\text{crit}_0, \text{crit}_1\} \subseteq L(s)$。
3. **注入顺序缺陷：**
   * 将 Peterson 中的顺序调换为先 `turn := 1 - i` 后 `b[i] := true`，写出导致两个进程同时处于临界区的精确路径 $s_0 \to s_1 \to \dots \to s_{\text{err}}$ [38]。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[14]** Principles of Model Checking - Wikipedia.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press（第 2 章：*Modelling Concurrent Systems*）。

---

## 导航

* **顶部：** [返回关卡 07 目录](./README.md)
* **下一节：** [02 — 安全性（Safety）、活性（Liveness）与公平性（Fairness）](./02-safety-liveness-and-fairness.md)
