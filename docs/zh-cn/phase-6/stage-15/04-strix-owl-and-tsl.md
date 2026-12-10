# 04 — 现代通用 LTL 综合：Strix（Owl）与 TSL

[关卡 15 索引](./README.md) | [上一篇：03 — GR(1) 片段、$\mu$-演算与 Spectra 规约实战](./03-gr1-synthesis-and-spectra.md) | [下一关卡：关卡 16 →](../stage-16/README.md)

---

GR(1) 片段（模块 03）出色地以 $O(mn|S|^2)$ 求解了 $\varphi^E \rightarrow \varphi^S$ 类型的规约 [40, 55]。然而，许多自然的时序需求超出了纯 GR(1) 的直接语法：例如**稳定（stabilization）**性质（$\Diamond\Box p$，*“从某一点开始，$p$ 永不再失败”*）、多条假设与保证之间的任意布尔组合，或自由嵌套的时序算子 [57, 58]。几十年来，人们一直认为 **2EXPTIME 完全**复杂度使通用 LTL 综合毫无实用价值 [40, 57]。本模块从零剖析现代工具——尤其是基于 **Owl** 库构建并多次蝉联 **SYNTCOMP** 冠军的 **Strix**——如何拆分 LTL 公式并**即时（*on-the-fly*）并发**求解奇偶博弈，并介绍面向无穷数据域的扩展 **TSL** [5, 57, 58, 63]。

## 核心概念与基础术语

### 1. Strix 架构与 Owl 库
* **Strix：** 面向通用 LTL 的反应式综合工具（由慕尼黑工业大学 TU Munich 开发），多次赢得国际反应式综合竞赛 **SYNTCOMP**（*Reactive Synthesis Competition*）冠军 [5, 57, 58]。
* **Owl：** 将 LTL 公式翻译为确定性 $\omega$-自动机（如 DPA）的 Java 库。**Owl** 不再盲目先生成庞大的 NBA 再套用 Safra 构造，而是利用非对称语义构造直接从公式结构生成紧凑得多的 DPA [57, 58]。
* **LTL 公式分解：** Strix 将大公式 $\varphi = \varphi_1 \land \varphi_2 \land \dots$ 拆分为多个独立子公式（分离纯 *safety*、*co-safety* 或简单 *liveness* 片段），从而生成若干小型确定性自动机，而非单一庞大的单体自动机 [57]。
* **即时（*On-the-Fly*）与并发求解：** Strix 不在求解前于内存中预先构建整张博弈图（*eager* 方式），而是按需扩展可达顶点，同时让**多个线程并发竞争**：一条线程试图证明系统获胜（**可实现**），另一条则试图证明环境获胜（**不可实现**）[57]。

### 2. 工业标准格式与无穷数据综合
* **TLSF（*Temporal Logic Synthesis Format*，时序逻辑综合格式）：** SYNTCOMP 竞赛的标准化格式，采用可读的分块（`INFO`、`MAIN`、`INPUTS`、`OUTPUTS`、`ASSUMPTIONS`、`GUARANTEES`）描述反应式综合问题 [58]。
* **AIGER（`.aag` / `.aig`）：** 时序电路的标准格式（由 `AND` 门、反相器与 1 比特寄存器/*latches* 构成的与非图 *And-Inverter Graphs*），硬件综合器可导出该格式用于仿真或编译至 Verilog [57, 58]。
* **TSL（*Temporal Stream Logic*，时序流逻辑）：** 模理论反应式综合扩展，将 LTL 的时序控制与**无穷数据域变量**（数学整数、向量、未解释外部函数）相结合，把*何时*行动（LTL）与对数据执行*何种计算*（SMT 理论）清晰分离 [5, 63]。

---

## 1. Strix 与 Owl 如何在实践中攻克 2EXPTIME 壁垒

朴素实现 $\text{LTL} \to \text{NBA} \to \text{DPA} \to \text{奇偶博弈}$ 链条，哪怕面对仅有 4、5 条需求的规约也会彻底崩溃，因为它在迈出第一步之前就把所有子句乘成了一张巨大的 DPA。**Strix** 用一套智能的四阶段流水线取代了这一单体瓶颈 [57, 58]：

```mermaid
flowchart LR
    In["LTL 公式或 TLSF 文件"] --> Decomp["1. 子公式化简与分解"]
    Decomp --> Owl["2. Owl 库：非对称翻译为紧凑 DPA"]
    Owl --> Game["3. 按需即时扩展（On-the-Fly）的复合竞技场"]
    Game -->|"线程 A：系统吸引子"| Solve["4. 并发奇偶博弈求解"]
    Game -->|"线程 B：环境吸引子"| Solve
    Solve -->|"REALIZABLE"| Extract["提取 + 最小化（BDD/SAT）Mealy 变换器"]
    Extract --> Out["输出：AIGER (.aag/.aig) 或图形 (.dot)"]
    Solve -->|"UNREALIZABLE"| Fail["不可实现性证明"]
```

1. **子公式分解（*Safety* vs. *Liveness*）：** 若一条规约包含五条安全性规则（$\Box \psi_1 \land \dots \land \Box \psi_5$）和两条活性规则（$\Diamond \Box \alpha$），将它们全部塞进 Safra 构造毫无意义！Strix 先拆分各子公式，并在符号组合前用代价最低的自动机类型分别翻译每一块（简单安全性自动机仅有 1 种颜色！）[57]。
2. **经由 Owl 直接翻译：** **Owl** 库能识别 LTL 语法树中的非对称模式，只要公式存在结构捷径，就直接构造 DPA，避开盲目 Safra 的最坏情况 [57]。
3. **吸引子引导的即时（*On-the-Fly*）扩展：** 无需物化整张奇偶博弈图。算法从初始状态出发按需探索邻居。通常系统存在致胜策略（或环境存在快速陷阱），仅用到理论状态总数不到 1% 的状态——一旦吸引子在初始状态确认胜负，Strix **立即停机** [57]。
4. **并发执行与最小化：** 由于事先不知规约是否可实现，同时并发搜索系统策略与环境反策略可保证较容易判定的一侧迅速结束进程；随后在生成 AIGER 或 DOT 前对 Mealy 变换器进行状态最小化 [57, 58]。

---

## 2. LTL、TLSF 与 Strix CLI 实战案例

### 示例 1：超出纯 GR(1) 的通用 LTL 稳定性质

考虑一个关键传感器的初始化模块，输入为 `req, err`（$\mathcal{X}$），输出为 `ack, boot_ok`（$\mathcal{Y}$）：

$$\varphi_{\text{boot}} \equiv \Box(\text{req} \rightarrow \Diamond \text{ack}) \;\land\; \bigl(\Diamond\Box \neg \text{err} \rightarrow \Diamond\Box \text{boot\_ok}\bigr)$$

**如何用通俗语言阅读：**
*“每当出现请求 `req` 时，系统必须在未来某个时刻以 `ack` 响应；此外，**如果**从某个时刻起错误永久停止（$\Diamond\Box \neg\text{err}$），**那么**从某个时刻起信号 `boot_ok` 必须永久稳定为真（$\Diamond\Box \text{boot\_ok}$）。”*

**具体轨迹示例：** 如果 `err` 在周期 $t=0, 1, 2$ 出现、从 $t=3$ 起不再发生，控制器可在初期错误期间保持 `boot_ok = false`，随后自 $t=3$ 起永久拉高（`true, true, true, ...`），从而满足 $\Diamond\Box \text{boot\_ok}$！由于假设和保证中均出现了 $\Diamond\Box$（`F(G(...))`），该公式**不属于**纯 GR(1) 语法——但 Strix 可通过命令行直接综合：

```bash
# 在 Strix 中直接综合 LTL 公式并生成 DOT 格式变换器图
strix -f "G(req -> F(ack)) && (F(G(!err)) -> F(G(boot_ok)))" \
      --ins="req,err" \
      --outs="ack,boot_ok" \
      --dot
```

若输出为 `REALIZABLE`，Strix 会以 Graphviz `.dot` 格式打印 Mealy 机，其中每个节点代表一个记忆状态，每条边标注 `输入条件 / 输出取值`（例如 `req & !err / ack, boot_ok`）[57, 58]。

### 示例 2：TLSF 格式的带强假设仲裁器（`arbiter.tlsf`）

**TLSF** 格式为工程项目与 SYNTCOMP 竞赛清晰地组织大型规约：

```text
INFO {
  TITLE:       "带公平释放的 2 客户端仲裁器"
  DESCRIPTION: "用于 Strix 综合的 TLSF 规约"
  SEMANTICS:   Mealy
  TARGET:      Mealy
}

MAIN {
  INPUTS {
    r0;
    r1;
  }

  OUTPUTS {
    g0;
    g1;
  }

  ASSUMPTIONS {
    // 只要 r0 发起请求且尚未获批，就持续保持请求有效（强 Until）
    G (r0 -> (r0 U g0));
  }

  GUARANTEES {
    // 安全性：严格互斥（绝不同时开启 g0 与 g1）
    G !(g0 && g1);
    // 安全性：仅向当前周期正在请求的客户端授权
    G (g0 -> r0);
    G (g1 -> r1);
    // 进展（Liveness）：r0 与 r1 的每次请求最终都会得到响应
    G (r0 -> F g0);
    G (r1 -> F g1);
  }
}
```

**如何用通俗语言阅读假设 `G (r0 -> (r0 U g0))`：** *“每当 `r0` 处于请求状态时，`r0` 会逐周期保持为真，**直到**系统授予 `g0`（且保证 `g0` 必定发生）。”*

**综合 AIGER 电路与可视化 DOT 图的命令：**

```bash
# 1. 综合 AIGER（.aag ASCII）标准时序逻辑电路
strix --tlsf arbiter.tlsf -o arbiter.aag

# 2. 导出最小化后的 DOT 格式 Mealy 变换器并渲染为 PNG（Graphviz）
strix --tlsf arbiter.tlsf --dot > arbiter_mealy.dot
dot -Tpng arbiter_mealy.dot -o arbiter_mealy.png
```

**如何阅读生成的 `arbiter.aag`（AIGER）文件：** 首行包含头部 `aag M I L O A`（$M$ = 最大变量索引，$I$ = 输入数 $\mathcal{X}$，$L$ = 状态寄存器/*latches* 数，$O$ = 输出数 $\mathcal{Y}$，$A$ = `AND` 门数）。一个 2 客户端仲裁器通常仅需 $L = 1$ 个寄存器（1 比特记忆在客户端 0 与客户端 1 之间轮换优先级！）。

### 解读综合出的 Mealy 变换器（`--dot`）

对于 `arbiter.tlsf`，**Strix** 生成的 Mealy 变换器通常包含 2 个状态（$q_0$：“轮到客户端 0” 与 $q_1$：“轮到客户端 1”），以确保双方同时请求时能够公平交替：

```mermaid
stateDiagram-v2
    direction LR
    [*] --> q0
    q0 --> q1: "r0=1, r1=* / g0=1, g1=0（服务 0 并将轮次交给 1）"
    q0 --> q0: "r0=0, r1=1 / g0=0, g1=1（0 未请求；服务 1）"
    q0 --> q0: "r0=0, r1=0 / g0=0, g1=0"
    q1 --> q0: "r0=*, r1=1 / g0=0, g1=1（服务 1 并将轮次交给 0）"
    q1 --> q1: "r0=1, r1=0 / g0=1, g1=0（1 未请求；服务 0）"
    q1 --> q1: "r0=0, r1=0 / g0=0, g1=0"
```

最大竞争场景（所有周期均为 `r0=1, r1=1`）下的逐步推演轨迹：
* **$t=0$（$q_0$）：** 读入 `(1, 1)` $\implies$ 输出 `(g0=1, g1=0)` 并转移至 $q_1$。
* **$t=1$（$q_1$）：** 读入 `(1, 1)` $\implies$ 输出 `(g0=0, g1=1)` 并返回 $q_0$。
* **$t=2$（$q_0$）：** 读入 `(1, 1)` $\implies$ 输出 `(g0=1, g1=0)` 并转移至 $q_1$。互斥性与公平性按构造直接成立！

---

## 3. 当代前沿：无穷数据综合与 TSL（*Temporal Stream Logic*）

Spectra（GR(1)）与 Strix（LTL）都仅在**有限布尔变量**（`true`/`false`）上工作。然而，真实程序处理的是**无穷数据流**：64 位计数器、连续温度值、网络数据包或 API 函数调用。我们不可能在 Strix 中创建 $2^{64}$ 个布尔变量！

为解决此问题，**TSL（*Temporal Stream Logic*）**——即模理论反应式综合——应运而生 [5, 63]：
* **时序控制 $\times$ 数据流分离：** 在 TSL 中，LTL 公式基于对数据的**布尔谓词**（`gt(in, threshold)`）决定**何时**更新输出变量（`[out <- add(in, 1)]` 或 `[out <- in]`），而 LTL 综合器无需在内部理解整个整数域！

$$\varphi_{\text{TSL}} \equiv \Box\Bigl(\text{gt}(x, \text{lim}) \rightarrow [y \leftarrow \text{clamp}(x, \text{lim})]\Bigr) \;\land\; \Box\Bigl(\neg\text{gt}(x, \text{lim}) \rightarrow [y \leftarrow x]\Bigr)$$

**如何用通俗语言阅读：** *“在所有周期中，如果输入数值 $x$ 超过阈值 `lim`，则通过应用函数 `clamp(x, lim)` 更新输出 $y$；否则，将 $x$ 直接透传给 $y$。”*

**TSL 是如何综合的（Strix + SMT 桥梁）：**
1. 综合器将每个谓词 `gt(x, lim)` 与每次更新 `[y <- ...]` 抽象为纯布尔变量，生成纯 LTL 规约并发送给诸如 **Strix** 的博弈引擎 [5, 63]。
2. 若 Strix 找到控制器，**SMT 预言机**会验证关于这些谓词的假设在数据理论中是否自洽（例如 `gt(x, 10)` 与 `gt(x, 20)` 并非相互独立——若 `gt(x, 20)` 为真，则 `gt(x, 10)` 也必为真！）。倘若 Strix 中的布尔环境利用了在实数/整数中不可能出现的组合，TSL 规约就会注入一条 SMT 引理进行精化并重新综合（*Counterexample-Guided TSL Synthesis*，反例制导 TSL 综合）[63]。

**TSL 中的 SMT 精化示例：**
假设一条 TSL 规约使用了谓词 $p_1 \equiv \text{gt}(x, 20)$ 和 $p_2 \equiv \text{gt}(x, 10)$：
* 在第 1 轮布尔博弈中，Strix 将 $p_1$ 和 $p_2$ 视为互相独立的布尔变量，使得环境能选择 $(p_1 = \top, p_2 = \bot)$ 来击败系统！
* SMT 预言机检验 $x > 20 \land \neg(x > 10)$，得到 **`UNSAT`**（在 $\mathbb{Z}$ 中不可能成立！），于是自动向发往 Strix 的 LTL 规约中注入假设 $\Box(p_1 \rightarrow p_2)$，从而消除了环境的虚假攻击 [63]。

```mermaid
flowchart LR
    TSL["TSL 规约（LTL + 谓词 + 数据更新）"] --> Abs["谓词与项的布尔抽象"]
    Abs --> Strix["LTL 引擎（Strix）"]
    Strix -->|"策略或反策略"| CheckSMT["SMT 预言机（谓词理论一致性）"]
    CheckSMT -->|"环境使用了不可能的组合"| Refine["注入 SMT 引理（如 p1 -> p2）"]
    Refine --> Strix
    CheckSMT -->|"在理论中一致"| Code["带数据的反应式程序（C / Haskell / FPGA）"]
```

### 关卡 15 终极对比总表

| 对比维度 | GR(1)（`Spectra`） | 通用 LTL（`Strix` + `Owl`） | 模理论综合（`TSL`） |
| :--- | :--- | :--- | :--- |
| **表达能力** | $\varphi^E \rightarrow \varphi^S$（$\theta, \Box\rho, \Box\Diamond$）+ 监视器 [40, 53] | 完整 LTL（$\Diamond\Box$、自由嵌套）[57, 58] | LTL + 无穷数据与符号函数 [5, 63] |
| **算法引擎** | 基于 BDD 的符号 $\mu$-演算 [40, 55] | 分解 + DPA（Owl）+ 即时（*on-the-fly*）博弈 [57] | 时序归约（Strix）+ SMT 预言机 [63] |
| **复杂度** | $O(mn|S|^2)$ 符号步 [40, 55] | 最坏情况 2EXPTIME 完全 [40, 57] | 一般不可判定（基于精化的半算法）[63] |
| **典型输出** | BDD / C / Java 控制器 [56] | AIGER 电路（`.aag`） / Mealy `.dot` [57, 58] | C / Haskell / FPGA 代码中的控制流 + 赋值 [63] |

---

## 4. 实践路线图（第 30 周）

1. 在本地运行 **Strix**（二进制程序、Docker 或官方网页界面）[57, 58]。
2. 综合 `arbiter.tlsf` 示例以及含稳定性质的公式 `F(G(!err)) -> F(G(boot_ok))`，分别导出 `--dot` 与 `-o arbiter.aag`。
3. 检查 `.dot` 文件并手工追踪 4 个输入/输出周期，确认生成的 Mealy 机无需单独验证器即可满足所有规则 [57, 58]。
4. 对比同一个 2 客户端仲裁器在 **Spectra**（模块 03）与 **Strix**（模块 04）中的表现，记录不可实现时的表达能力及诊断信息差异。

---

## 参考文献

* **[5]** `hohieuai/awesome-formal-verification` — [GitHub](https://github.com/hohieuai/awesome-formal-verification)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[53]** *GR(1) synthesis for LTL specification patterns* — [ResearchGate](https://www.researchgate.net/publication/299909728_GR1_synthesis_for_LTL_specification_patterns)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)
* **[57]** *Practical Synthesis of Reactive Systems from LTL Specifications via Parity Games* — [arXiv:1903.12576](https://arxiv.org/abs/1903.12576)
* **[58]** *Strix | Tool for reactive LTL synthesis* — [strix.model.in.tum.de](https://strix.model.in.tum.de/)
* **[63]** *Reactive Synthesis Modulo Theories* — [arXiv:2108.00090](https://arxiv.org/html/2108.00090v1)

---

## 导航

* **上级：** [关卡 15：反应式综合](./README.md)
* **上一篇：** [03 — GR(1) 片段、$\mu$-演算与 Spectra 规约实战](./03-gr1-synthesis-and-spectra.md)
* **下一关卡：** [关卡 16：程序综合（SyGuS）与最终综合项目 →](../stage-16/README.md)
