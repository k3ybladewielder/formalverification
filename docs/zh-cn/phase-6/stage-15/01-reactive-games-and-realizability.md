# 01 — 双方无穷博弈与可实现性

[关卡 15 索引](./README.md) | [下一篇：02 — 通用 LTL 综合复杂度与奇偶博弈](./02-ltl-synthesis-complexity-and-parity-games.md)

---

截至本课程的这一阶段，所有问题都遵循一个基本提问：*“给定我已经写好的程序或电路，它是否满足规约？”* 本文正式开启**反应式综合（Reactive Synthesis）**，彻底反转这一逻辑 [40]：我们不再手工编写控制器再事后验证，而是**只写出契约的数学规则**，要求算法**自动构造控制器**——或者证明根本不存在任何可行的控制器 [7, 40]。我们将从零开始讲解每个概念，手工构建一个双方博弈竞技场，并演示不可实现性是如何产生的。

## 核心概念与基础术语

### 1. 验证 vs. 综合，以及开放系统 vs. 封闭系统
* **验证（模型检测 / 演绎证明）：** 传统工作流，工程师实现具体系统 $M$ 后询问验证器 $M \models \varphi$ 是否成立（“我写的这个程序满足规约吗？”）[1, 40]。
* **形式化综合（Synthesis）：** 反向工作流，工程师仅提供规约 $\varphi$ 并要求：“请生成一个程序或控制器 $M$，使其**按构造保证（*correct-by-construction*）**对所有可能输入均满足 $\varphi$！” [7, 40]
* **封闭系统（Closed System）：** 行为完全由单一状态图内部非确定性选择独自演化的系统，不区分谁发送输入、谁作出响应（常见于基础模型检测，关卡 7）。
* **开放反应式系统（Open Reactive System）：** 与外部不可控世界保持持续且潜在无穷交互的系统——例如 CPU 总线仲裁器、带传感器的十字路口交通灯，或电梯控制器 [40]。
* **变量划分（$\mathcal{X} \uplus \mathcal{Y}$）：** 规约布尔变量的不相交划分（$AP = \mathcal{X} \uplus \mathcal{Y}$）。**环境（Environment）**控制输入 $\vec{x} \in 2^{\mathcal{X}}$（如客户端按下的请求按钮），**系统（System）**控制输出 $\vec{y} \in 2^{\mathcal{Y}}$（如控制器点亮的绿灯）[40]。

### 2. 无穷博弈、竞技场与策略
* **Church 问题（1957/1962）：** 由逻辑学家 Alonzo Church 提出的奠基性问题：给定关于输入与输出无穷序列的逻辑规约，是否存在算法判定是否有有限状态电路能永远战胜环境——并自动构造该电路 [40]？
* **博弈竞技场（$G = (V_0, V_1, E)$）：** 用有向二分图表示的数学棋盘，其中顶点划分为**玩家 0 / 环境**的顶点（$V_0$）与**玩家 1 / 系统**的顶点（$V_1$），由合法走法边 $E$ 相连 [40, 57]。
* **系统策略（$f$）与致胜策略：** 策略是一份指令手册 $f : (2^{\mathcal{X}})^+ \to 2^{\mathcal{Y}}$，它**仅**查看过去与当前的历史输入 $\vec{x}_0, \vec{x}_1, \dots, \vec{x}_t$（绝不能猜测未来的 $\vec{x}_{t+1}$！），并给出系统应发出的输出 $\vec{y}_t$。若无论环境采取*何种*无穷走法序列，产生的无穷轨迹都能满足 $\varphi$，则称该策略为**致胜策略** [40]。
* **可实现性 vs. 综合 vs. 可满足性：**
  * **可满足性（$\text{SAT}$）：** 询问是否*至少存在一种*合作情景，使系统与环境配合走法以共同满足 $\varphi$。
  * **可实现性（Realizability）：** 判定问题（*是* 或 *否*），询问对抗完全对抗性环境时**是否存在因果致胜策略** $f$ [40]。
  * **综合（Synthesis）：** 比可实现性更进一步——当答案为 *是* 时，实际提取出实现 $f$ 的可执行代码或有限状态机 [40, 57]。
* **环境反策略（Counterstrategy）：** 当 $\varphi$ **不可实现**时，环境存在策略 $g$ 能够将任何可能的控制器逼入绝境并迫使 $\varphi$ 被违反——从而揭示需求中隐藏的矛盾 [40, 56]。

### 3. 提取出的状态机：Mealy 与 Moore
* **Mealy 变换器（Mealy Transducer）：** 确定性有限状态机，其输出同时取决于**当前状态和当前输入**（$\lambda : Q \times 2^{\mathcal{X}} \to 2^{\mathcal{Y}}$）。在同一时钟周期内，环境给出 $\vec{x}_t$ 后，系统立即以 $\vec{y}_t$ 响应 [57]。
* **Moore 机（Moore Machine）：** 有限状态机，其输出**仅取决于当前状态**（$\lambda : Q \to 2^{\mathcal{Y}}$）。系统在看到 $\vec{x}_t$ 之前就输出 $\vec{y}_t$（响应至少延迟 1 个周期）。

---

## 1. 从验证到综合：工作流的反转

为体会验证与综合在工程实践中的差异，设想为两个争抢同一条内存总线的 CPU 核心设计访问仲裁器：

1. **在验证中（关卡 4–11）：** 你手写 150 行 C、Verilog 或 TLA+ 实现队列或优先级轮转。然后运行 CBMC 或 NuSMV 询问：*“我写的这段代码 $M$ 是否满足互斥性与公平性？”* 若边界情况存在微妙错误，你会收到一个反例，手工修改代码，然后重新验证一遍。
2. **在反应式综合中（关卡 15）：** 你**根本不写仲裁器代码** [40]。你只需用时序逻辑写出期望规则（$\varphi$：“绝不同时向两者授权；每个有效请求都必须获得授权”）并运行综合器。只要规则在对抗环境下自洽，综合器就会**直接返回现成且经数学证明正确的仲裁器状态机** [40, 57]。

从数学上，我们用以下公式对比这两个问题：

$$\text{验证:} \quad M \models \varphi \qquad \text{vs.} \qquad \text{综合:} \quad \exists M.\; \bigl(M \text{ 为因果机} \land \forall \vec{x} \in (2^{\mathcal{X}})^\omega.\; \text{play}(M, \vec{x}) \models \varphi\bigr)$$

**如何用通俗语言阅读：**
* **验证：** *“给定我已经构造好的具体系统 $M$，它是否遵守规则 $\varphi$？”*
* **综合：** *“是否存在某个因果机器 $M$，使得对于环境在未来可能发送的绝对任意无穷输入序列 $\vec{x}$，所产生的执行轨迹 $\text{play}(M, \vec{x})$ 都遵守 $\varphi$？”* [40]
* **具体示例：** 若 $\varphi$ 规定*“当按钮 `req` 被按下时，指示灯 `ack` 必须在同一周期或下一周期点亮”*，验证检查的是接好线的电路；而综合则是自动发明出能对任意无穷 `req` 按压序列都保证该响应的状态与转移。

---

## 2. 回合制无穷博弈与因果性

在反应式系统中，博弈绝不会在一次计算后结束；它在离散时间 $t = 0, 1, 2, \dots$ 的无穷循环中持续进行 [40]：

```mermaid
flowchart TD
    Start(["博弈开始（t = 0）"]) --> Env["环境回合（V_0）：选择属于 2^X 的输入 x_t"]
    Env --> Sys["系统回合（V_1）：选择输出 y_t = f(x_0..x_t) 属于 2^Y"]
    Sys --> Emit["将序对 (x_t, y_t) 记录到无穷轨迹 pi 中"]
    Emit --> Next["推进至第 t + 1 步"]
    Next --> Env
    Emit -.->|"评估整条无穷轨迹 pi"| Cond{"pi 是否满足 phi？"}
    Cond -->|"对所有无穷序列 x_0 x_1 ... 均成立"| WinSys["系统获胜（致胜策略 f -> Mealy 变换器）"]
    Cond -->|"存在环境反策略 g"| WinEnv["环境获胜（规约不可实现）"]
```

形式上，规约 $\varphi$ 的可实现性条件写成严格量词交替的博弈公式 [40]：

$$\exists f : (2^{\mathcal{X}})^+ \to 2^{\mathcal{Y}} \;\; \forall \vec{x}_0 \vec{x}_1 \vec{x}_2 \dots \in (2^{\mathcal{X}})^\omega. \quad (\vec{x}_0 \cup f(\vec{x}_0))(\vec{x}_1 \cup f(\vec{x}_0\vec{x}_1))\dots \models \varphi$$

**如何用通俗语言阅读：**
*“存在一个仅查看截至时刻 $t$ 的输入历史（$\vec{x}_0 \dots \vec{x}_t$）的选择函数 $f$，使得对于环境为了破坏系统而选出的任何未来无穷输入序列 $\vec{x}_0 \vec{x}_1 \dots$，由输入与响应 $\vec{y}_t = f(\vec{x}_0 \dots \vec{x}_t)$ 组合而成的序列始终服从公式 $\varphi$。”*

**因果性具体反例（Mealy 机 vs. 不可能实现的预言机）：**
假设一位经验不足的工程师针对输入 `req`（$\mathcal{X}$）和输出 `ack`（$\mathcal{Y}$）写出了如下规约：

$$\varphi_{\text{预言机}} \equiv \Box\bigl(\text{ack} \leftrightarrow X\,\text{req}\bigr)$$

**如何用通俗语言阅读：** *“在所有周期 $t$，当前的输出 `ack` 为真，当且仅当输入 `req` 将在下一个周期（$t+1$）变为真。”*

1. **它可满足（$\text{SAT}$）吗？** **是的！** 如果环境与系统是“好朋友”，在开局前就约定好：*“咱们永远保持 `req = false` 且 `ack = false`”*，那么这一条轨迹就满足 $\varphi_{\text{预言机}}$。
2. **它在开放博弈中可实现吗？** **不！** 在 $t=0$ 步，轮到系统输出 `ack_0`，但环境尚未选择 `req_1`。若策略 $f$ 输出 `ack_0 = true`，环境就在下一步选 `req_1 = false` 并立刻获胜；若 $f$ 输出 `ack_0 = false`，环境就选 `req_1 = true` 照样获胜！没有任何因果机器能赢 [40]。

| 对比维度 | 可满足性（$\text{SAT}$） | 可实现性（综合） |
| :--- | :--- | :--- |
| **环境（$\mathcal{X}$）角色** | 合作方（只要存在*一条*好轨迹即可） | 对抗方（全称量化 $\forall$） |
| **因果性** | 无要求（可依赖未来） | 严格因果（$\vec{y}_t$ 仅能看到 $\vec{x}_0 \dots \vec{x}_t$） |
| **复杂度（LTL）** | **PSPACE 完全** | **2EXPTIME 完全** [40, 57] |
| **失败含义** | “即便互相配合，规则也自相矛盾” | “在对抗环境下无法保证遵守规则” [40] |

---

## 3. 逐步实战案例：构建博弈竞技场与吸引子集合

让我们跳出抽象概念，**从零开始**为一个简化的**单按钮安全门控制器**构建双人博弈竞技场，亲眼看看算法如何求解博弈，以及一个细微矛盾如何制造出环境的致胜反策略。

### 3.1 情景 A（可实现）：带开关请求的安全门控制器

考虑一个安全门控制器，具有：
* **环境输入（$\mathcal{X}$）：** `req` $\in \{0, 1\}$（开门请求按钮）。
* **系统输出（$\mathcal{Y}$）：** `open` $\in \{0, 1\}$（门体执行器）。
* **安全性 + 即时响应规则：**
  1. 若按钮未按下（`req = 0`），门**绝不能**打开（`open = 0`），防止误开。
  2. 若按钮被按下（`req = 1`），系统**必须**开门（`open = 1`）。规约写为：
     $$\varphi_{\text{seg}} \equiv \Box\bigl((\neg \text{req} \rightarrow \neg \text{open}) \land (\text{req} \rightarrow \text{open})\bigr)$$

我们构建以基础状态 $q_0$ 为起点的**显式竞技场**：
1. 在 $q_0 \in V_0$（环境回合），环境有 2 种走法：
   * 选择 `req = 0`，到达系统决策顶点 $v_{\text{req}=0} \in V_1$。
   * 选择 `req = 1`，到达系统决策顶点 $v_{\text{req}=1} \in V_1$。
2. 在顶点 $V_1$（系统回合），系统选择 `open = 0` 或 `open = 1`：
   * 从 $v_{\text{req}=0}$：选 `open = 0` 回到 $q_0$（合法！）；选 `open = 1` 落入错误顶点 `ERR`（环境陷阱，系统落败）。
   * 从 $v_{\text{req}=1}$：选 `open = 1` 回到 $q_0$（合法！）；选 `open = 0` 落入 `ERR`。

**算法如何利用吸引子找到致胜区域？**
在安全性博弈中，我们首先计算**环境（玩家 0）**能强行迫使系统进入错误集合 $U_0 = \{\text{ERR}\}$ 的状态集合——即**环境的吸引子集合** $\text{Attr}_0(\{\text{ERR}\})$ [57]：
* **第 0 步：** $A^{(0)} = \{\text{ERR}\}$。
* **第 1 步：** 哪些顶点能在 1 步内被强行推入 $A^{(0)}$？
  * 对 $v \in V_0$（环境行动）：只要**存在**一条边通往 $A^{(0)}$ 即可。在 $q_0$ 处，两条出边分别去往 $v_{\text{req}=0}$ 和 $v_{\text{req}=1}$（均未直接去 `ERR`）。因此 $q_0 \notin A^{(1)}$。
  * 对 $v \in V_1$（系统行动）：只有当系统的**所有**出边都通往 $A^{(0)}$ 时，环境才能强行推入 $A^{(0)}$。在 $v_{\text{req}=0}$，边 `open = 0` 逃回 $q_0$；在 $v_{\text{req}=1}$，边 `open = 1` 逃回 $q_0$。因此二者均不进入 $A^{(1)}$。
* **到达不动点：** $A^{(1)} = A^{(0)} = \{\text{ERR}\}$。

于是，**系统的致胜区域**即为补集 $W_1 = V \setminus \text{Attr}_0(\{\text{ERR}\}) = \{q_0, v_{\text{req}=0}, v_{\text{req}=1}\}$！致胜策略直接提取那些**不**进入 $\text{Attr}_0$ 的边：
* 在 $v_{\text{req}=0} \implies \text{open} = 0$；在 $v_{\text{req}=1} \implies \text{open} = 1$。

### 3.2 情景 B（不可实现！）：加入一个微妙的时序矛盾

现在设想架构师在同一个控制器上添加了一条贴近物理实际的执行器约束：*“门一旦打开，不能瞬间关闭——如果上一周期 `open` 为 1，当前周期必须保持为 1”*：

$$\varphi_{\text{冲突}} \equiv \Box(\neg \text{req} \rightarrow \neg \text{open}) \;\land\; \Box\bigl(\text{req} \rightarrow \text{open}\bigr) \;\land\; \Box\bigl(\text{open} \rightarrow X\,\text{open}\bigr)$$

**如何用通俗语言阅读：** *“每当没有请求时门必须关闭；每当有请求时门必须打开；并且如果门现在开了，下一个周期也必须继续开着。”*

观察在记录前值 $(q_{\text{prev\_open}})$ 的扩展竞技场中，从 $q_0$（`prev_open = 0`）出发会发生什么：
1. **第 1 轮（$t=0$）：** 环境选择 `req = 1`（进入 $v_{0, \text{req}=1} \in V_1$）。为了不因 $\text{req} \rightarrow \text{open}$ 掉入 `ERR`，系统被迫选择 `open = 1`，转移到状态 $q_1$（`prev_open = 1`）。
2. **第 2 轮（$t=1$，位于 $q_1 \in V_0$）：** 此时环境选择 `req = 0`，进入 $v_{1, \text{req}=0} \in V_1$！
   * 若系统选 `open = 0`，违反 $\text{open} \rightarrow X\,\text{open}$ $\implies$ 落入 `ERR`！
   * 若系统选 `open = 1`，违反 $\neg \text{req} \rightarrow \neg \text{open}$ $\implies$ 落入 `ERR`！

现在我们逐步重新计算**环境吸引子 $\text{Attr}_0(\{\text{ERR}\})$**：
* **第 0 步：** $A^{(0)} = \{\text{ERR}\}$。
* **第 1 步：** 在 $v_{1, \text{req}=0} \in V_1$，**所有**选择（`open = 0` 和 `open = 1`）都通往 `ERR`。故 $v_{1, \text{req}=0} \in A^{(1)}$。
* **第 2 步：** 在 $q_1 \in V_0$（环境回合），**存在**走法（`req = 0`）通往 $v_{1, \text{req}=0} \in A^{(1)}$。由于环境控制 $q_1$，它会果断选这条边！故 $q_1 \in A^{(2)}$。
* **第 3 步：** 在 $v_{0, \text{req}=1} \in V_1$，唯一没有立刻掉进 `ERR` 的走法（`open = 1`）通往 $q_1 \in A^{(2)}$。于是 $v_{0, \text{req}=1}$ 的**所有**选择都落入 $A^{(2)}$，故 $v_{0, \text{req}=1} \in A^{(3)}$。
* **第 4 步：** 在 $q_0 \in V_0$（初始状态！），**存在**环境走法（`req = 1`）通往 $v_{0, \text{req}=1} \in A^{(3)}$。因此 **$q_0 \in A^{(4)} = \text{Attr}_0(\{\text{ERR}\})$**！

初始状态 $q_0$ 落入了环境的吸引子中！该规约是**不可实现的**，而吸引子计算本身自动交付了**环境的致胜反策略** [40, 56]：
> *环境反策略 $g$：* 在 $t=0$ 周期发送 `req = 1`；在 $t=1$ 周期立刻关闭请求为 `req = 0`。在写下任何一行代码之前，系统在数学上就已经被彻底将死了！

---

## 4. 状态机提取中的 Mealy 变换器 vs. Moore 机

当初始状态保持在系统失败区域之外时，综合器会提取出实现致胜策略 $f$ 的有限状态机 [40, 57]。两种主要约定在读取输入 $\vec{x}_t$ 的时机上有所不同：

| 属性 | Mealy 变换器（$\lambda : Q \times 2^{\mathcal{X}} \to 2^{\mathcal{Y}}$） | Moore 机（$\lambda : Q \to 2^{\mathcal{Y}}$） |
| :--- | :--- | :--- |
| **周期 $t$ 内的顺序** | 环境先选 $\vec{x}_t$ $\to$ 系统在同一周期以 $\vec{y}_t$ 响应 | 系统先输出 $\vec{y}_t$ $\to$ 环境再选 $\vec{x}_t$ |
| **表达能力** | 更强：可在同周期响应 $\vec{x}_t$（如 $\Box(r \rightarrow g)$） | 强制 1 周期延迟（仅能保证 $\Box(r \rightarrow X\, g)$） |
| **硬件风险** | 两个 Mealy 模块不经寄存器直连可能形成组合逻辑环 | 无组合逻辑环（输出经寄存器打拍） |

考虑简单规约 $\varphi_3 \equiv \Box(r \rightarrow (g \lor X\,g))$（“每当有请求 `r` 时，现在或下一周期授予 `g`”），其中 $\mathcal{X}=\{r\}$ 且 $\mathcal{Y}=\{g\}$：
* 在 **1 状态的 Mealy 变换器** $q_0$ 中，只需组合函数 $g = r$：收到 $r=1$ 时立即响应 $g=1$ 并停在 $q_0$；收到 $r=0$ 时响应 $g=0$ 并停在 $q_0$。
* 在 **Moore 机**中，由于 $g$ 在看到 $r$ 前就仅由状态决定，它需要 **2 个状态**：$q_{\text{idle}}$（输出 $g=0$；若 $r=1$ 则前往 $q_{\text{grant}}$）与 $q_{\text{grant}}$（输出 $g=1$；若 $r=0$ 回到 $q_{\text{idle}}$，若 $r=1$ 留在 $q_{\text{grant}}$）。

```mermaid
stateDiagram-v2
    direction LR
    [*] --> q_idle
    q_idle --> q_grant: "r = 1（当前周期输出 g = 0）"
    q_idle --> q_idle: "r = 0（输出 g = 0）"
    q_grant --> q_grant: "r = 1（当前周期输出 g = 1）"
    q_grant --> q_idle: "r = 0（输出 g = 1 以满足上一周期请求）"
```

通过下表逐步观察 2 状态的 **Moore 机**如何在不知晓未来 `r` 值的情况下仍满足 $\varphi_3 \equiv \Box(r \rightarrow (g \lor X\,g))$：

| 周期 $t$ | 当前状态 | Moore 输出（$g_t$） | 环境输入（$r_t$） | 下一状态 | 验证 $r_t \rightarrow (g_t \lor g_{t+1})$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$t = 0$** | $q_{\text{idle}}$ | $g_0 = 0$ | $r_0 = 1$（请求！） | $q_{\text{grant}}$ | $g_0 = 0$，但下一周期 $g_1$ 必为 $1$！ |
| **$t = 1$** | $q_{\text{grant}}$ | $g_1 = 1$ | $r_1 = 0$ | $q_{\text{idle}}$ | $t=0$ 的请求由 $X\,g$ 满足；$t=1$ 无请求 |
| **$t = 2$** | $q_{\text{idle}}$ | $g_2 = 0$ | $r_2 = 1$（请求！） | $q_{\text{grant}}$ | $g_2 = 0$，下一周期 $g_3$ 必为 $1$！ |
| **$t = 3$** | $q_{\text{grant}}$ | $g_3 = 1$ | $r_3 = 1$（新请求！） | $q_{\text{grant}}$ | 既服务了 $r_2$，又用 $g_3 = 1$ 立即响应了 $r_3$！ |

---

## 5. 工程收益与第 29 周练习

在关键系统工程中，反应式综合的最大收益不仅在于生成代码，更在于**于规约阶段揪出不可能实现或不完整的需求** [40, 56]。当规约失败时，环境反策略会精准指出遗漏了哪条物理或协议假设（例如在情景 B 中，遗漏了假设 $\Box(\text{open} \rightarrow X\,\text{req})$，即门开着时请求必须保持有效）。

### 预备练习
1. **分类练习（可满足性 vs. 可实现性）：** 对 $\mathcal{X} = \{r\}$ 与 $\mathcal{Y} = \{g\}$，将以下每条公式分类为*不可满足*、*可满足但不可实现*或*可实现*，并用轨迹或反策略说明理由：
   * $\varphi_1 \equiv \Box(r \rightarrow \Diamond g) \land \Box \neg g$
   * $\varphi_2 \equiv \Box(g \leftrightarrow X\, r)$
   * $\varphi_3 \equiv \Box(r \rightarrow (g \lor X\, g))$
2. **吸引子计算：** 在第 3.2 节的情景 B 中，加入环境假设*“若 `open` 当前开启，下一周期 `req` 不能关闭”*（$\Box(\text{open} \rightarrow X\,\text{req})$）。重绘从 $q_1$ 出发的转移，并证明 $q_0$ 脱离了 $\text{Attr}_0(\{\text{ERR}\})$。

> [!TIP]
> **快速自测答案（练习 1）：**
> * $\varphi_1$：**可满足**（合作选取始终 $r=0, g=0$），但**不可实现**（环境反策略：发送 $r_0 = 1$ 迫使 $\Diamond g$，与 $\Box \neg g$ 冲突）。
> * $\varphi_2$：**可满足**（始终 $r=0, g=0$），但**不可实现**（要求在周期 $t$ 预知 $r_{t+1}$）。
> * $\varphi_3$：**可实现**（上文的 1 状态 Mealy 机与 2 状态 Moore 机均可实现）。

---

## 参考文献

* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[8]** *GR(1) synthesis for LTL specification patterns* — [SciSpace](https://scispace.com/pdf/gr-1-synthesis-for-ltl-specification-patterns-1r7liy8k96.pdf)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[55]** *GR(1) Reactive Synthesis* — [Emergent Mind](https://www.emergentmind.com/topics/generalized-reactivity-of-rank-1-gr-1)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)
* **[57]** *Practical Synthesis of Reactive Systems from LTL Specifications via Parity Games* — [arXiv:1903.12576](https://arxiv.org/abs/1903.12576)

---

## 导航

* **上级：** [关卡 15：反应式综合](./README.md)
* **下一篇：** [02 — 通用 LTL 综合复杂度（2EXPTIME）与奇偶博弈](./02-ltl-synthesis-complexity-and-parity-games.md)
