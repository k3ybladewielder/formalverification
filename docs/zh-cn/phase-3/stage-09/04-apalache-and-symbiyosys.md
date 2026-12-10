# 04 — Apalache（符号化 TLA+）与硬件边界 SymbiYosys

[返回关卡 09 目录](./README.md) | [上一节：03 — 源码级 BMC：CBMC、JBMC 与 Kani](./03-cbmc-jbmc-and-kani.md) | [下一关卡：关卡 10 →](../stage-10/README.md)

---

我们在前几节看到了**有界模型检测（BMC）**与 **$k$-归纳法**如何验证 C、Java 与 Rust 代码。然而，同一套 SAT/SMT 引擎也解决了位于应用代码“之上”与“之下”的两道关键边界：
1. **代码之上（TLA+ 协议与架构）：** 在关卡 08 中，**TLC** 需要逐一枚举每个状态。但如果你的 TLA+ 规约里要挑选一个初始批大小或纪元 `pending \in 0..1000000` 呢？TLC 甚至在走出第一步之前就会因为枚举一百万个初始状态而卡死！**Apalache** 通过将 TLA+ 翻译为 **Z3 中的 SMT 公式**解决了这一瓶颈 [5]。
2. **代码之下（RTL 数字硬件）：** 用 **Verilog / SystemVerilog** 编写的同步数字电路本质上就是由时钟（`posedge clk`）驱动的有限迁移系统。**SymbiYosys（`sby`）** 利用 Z3 与 ABC 等开源引擎，将 BMC 与 $k$-归纳法直接应用于 RTL 电路 [5]。

---

## 核心概念与术语

### 1. Apalache：基于 SMT 的符号化 TLA+
* **Apalache：** 面向 TLA+ 的符号化模型检测器（诞生于维也纳工业大学 TU Wien，现由 Informal Systems 维护），它将 TLA+ 规约转换为面向 **Z3** 求解器的 **SMT** 约束，从而执行 **BMC** 与**归纳检查** [5]。
* ***Snowcat* 类型检查器（`\* @type:`）：** 还记得经典 TLA+ 没有静态类型（一切皆为 ZFC 集合）吗？而 Z3 是多类属（*many-sorted*）逻辑求解器（必须明确变量是 `Int`、`Bool`、`Set(Int)` 还是函数）。因此，Apalache 要求使用结构化注释 `\* @type: ...;`，并由静态类型检查器 **Snowcat** 加以校验。
* **动作符号化划分：** Apalache 不会为 `x \in 0..1000000` 展开一百万个具体取值；它会将该选择翻译为 Z3 中的单个符号整数变量 $x$ 及约束 $0 \le x \le 1000000$——使求解开销几乎与区间大小无关！

### 2. SymbiYosys：RTL 硬件的形式化验证
* **RTL（*Register-Transfer Level*，寄存器传输级）：** 使用 **Verilog** 或 **SystemVerilog** 对同步数字电路的描述，刻画了时钟边沿触发的寄存器（`always_ff @(posedge clk)`）以及时钟周期之间的组合逻辑。
* **SymbiYosys（`sby`）：** 基于 Yosys 工具链的开源形式化验证编排器，将 RTL 电路与 **SVA**（*SystemVerilog Assertions*）断言转换为 `smtbmc`（Z3、Yices、Bitwuzla）与 `abc`（PDR/IC3）等形式化引擎的输入 [5]。
* **SVA 原语（`assert`、`assume`、`cover`）：**
  * `assume(cond)`：约束合法的外部环境输入信号（例如：第 0 周期时 *reset* 信号处于拉高状态）。
  * `assert(cond)`：绝对不允许失败的安全性属性。
  * `cover(cond)`：检查某个关键状态（例如队列 100% 满载）是否确实可达——防止验证因空洞满足而通过！

---

## 1. TLA+ 中的显式 TLC vs. 符号化 Apalache

```mermaid
flowchart LR
    TLA["TLA+ 规约 (+ @type: 注释)"] -->|"显式状态检测"| TLC["TLC: 内存中的 BFS/DFS 状态枚举"]
    TLA -->|"Snowcat 类型检查"| APA["Apalache: 符号化翻译为 SMT (Z3)"]
    APA -->|"--length=k"| BMC["符号化 BMC (大整数与大集合)"]
    APA -->|"--length=0 --init=Inv --inv=Inv"| IND["无界归纳证明"]
```

| 对比维度 | TLC（关卡 08） | Apalache（关卡 09） |
| :--- | :--- | :--- |
| **核心引擎** | 内存显式哈希表 [5] | **Z3** SMT 求解器（BMC + 归纳不变式）[5] |
| **大值域（`0..10^6`）** | 枚举 $10^6$ 个状态导致爆炸 | 用 $O(1)$ 个符号整数变量直接求解 |
| **验证深度** | 探索有限模型的完整状态图 | 在 BMC 中受 `--length=k` 限制，或在归纳模式下达**无穷深度**！ |
| **带公平性（`WF`/`SF`）的 LTL** | 原生完整支持 | 聚焦于 *safety* 不变式（*liveness* 通过有界归约处理） |
| **类型系统** | 无静态类型（依靠运行时 `TypeOK`） | 要求由 **Snowcat** 检查的 `@type:` 注释 |

### 1.1 Apalache 完整实例（`BatchCounter.tla`）

考虑一个批处理计数器，其中 `pending` 初始可取 `0` 到 `1,000,000` 之间的任意整数，每步处理一个大小为 `1..1000` 的批次，直至余额归零：

```tla
---------------------------- MODULE BatchCounter ----------------------------
EXTENDS Integers

VARIABLES
    \* @type: Int;
    pending,
    \* @type: Int;
    committed

Init ==
    /\ pending \in 0..1000000
    /\ committed = 0

CommitSome ==
    \E k \in 1..1000 :
        /\ k <= pending
        /\ pending' = pending - k
        /\ committed' = committed + k

Next == CommitSome \/ UNCHANGED <<pending, committed>>

\* Invariante de segurança (também é um invariante indutivo!)
NonNegative == pending >= 0 /\ committed >= 0
=============================================================================
```

**为何 TLC 在此崩溃而 Apalache 却能瞬间完成？**
* 在 **TLC** 中，光是求值 `Init` 就需要生成 **1,000,001 个初始状态**，并且对每个状态还要分支出 1,000 种 `k` 的选择！
* 在 **Apalache** 中，我们先检查类型，随后即可同时运行 BMC 与**面向无穷步数的完整归纳证明**：

```bash
# 1. Validar tipos estaticamente com o Snowcat
apalache-mc typecheck BatchCounter.tla

# 2. BMC simbólico até 10 passos (instantâneo mesmo com pending até 1.000.000!)
apalache-mc check --length=10 --inv=NonNegative BatchCounter.tla

# 3. Prova Indutiva Ilimitada (checa Init => NonNegative e NonNegative /\ Next => NonNegative')
apalache-mc check --length=0 --init=NonNegative --inv=NonNegative BatchCounter.tla
```

在命令 3（`--length=0 --init=NonNegative --inv=NonNegative`）中，Apalache 通过 Z3 证明：从**任意**满足 `NonNegative` 的状态出发沿 `Next` 走 1 步后 `NonNegative'` 依然成立——从而在数秒内证明了该性质对**无穷多步**以及高达 `1,000,000` 的所有取值全部安全！

### 1.2 深入 Apalache 内部：`BatchCounter` 如何转化为 SMT 约束
为了理解 Apalache 为何不会在 `pending \in 0..1000000` 上爆炸，下面列出它在第 0 步与第 1 步发给 Z3 的精确约束：
* **第 0 步（`Init`）：** 在 Z3 中创建整数变量 `pending_0` 与 `committed_0` 并断言：
  $$(0 \le \text{pending}_0 \le 1\,000\,000) \;\land\; (\text{committed}_0 = 0)$$
* **第 1 步（经动作划分的 `Next`）：** 创建 `pending_1`、`committed_1` 与一个符号整数 `k_0`（对应 `\E k \in 1..1000`），并断言：
  $$\big((1 \le k_0 \le 1000) \land (k_0 \le \text{pending}_0) \land (\text{pending}_1 = \text{pending}_0 - k_0) \land (\text{committed}_1 = \text{committed}_0 + k_0)\big) \;\lor\; (\text{pending}_1 = \text{pending}_0 \land \text{committed}_1 = \text{committed}_0)$$
* **不变式检查：** 询问 Z3 公式 `¬NonNegative(pending_1, committed_1)` 是否可满足。由于 `pending_0 - k_0 >= 0` 且 `committed_0 + k_0 >= 0`，Z3 直接利用线性整数算术（LIA）瞬间判定为 `UNSAT`，全程无需逐个尝试那 100 万个数值！

---

## 2. 硬件边界：面向 Verilog / SystemVerilog 的 SymbiYosys

形式化验证诞生于芯片工业（一颗流片制造后的 CPU 缺陷会带来数百万美元的召回损失）。借助 **SymbiYosys（`sby`）**，你可以结合 BMC 与 $k$-归纳法证明开源 RTL 模块的形式化性质 [5]：

```systemverilog
// counter_fifo.sv — Contador/FIFO síncrono com asserções SVA formais
module counter_fifo #(parameter MAX = 8) (
    input  logic       clk,
    input  logic       rst,
    input  logic       push,
    input  logic       pop,
    output logic [3:0] count
);
    always_ff @(posedge clk) begin
        if (rst)
            count <= 4'd0;
        else if (push && !pop && count < MAX)
            count <= count + 4'd1;
        else if (pop && !push && count > 0)
            count <= count - 4'd1;
    end

`ifdef FORMAL
    // Garante que o circuito inicia em reset no ciclo 0
    initial assume(rst);

    always @(posedge clk) begin
        // Safety: a fila nunca ultrapassa MAX (mesmo se push=1 quando cheia!)
        assert(count <= MAX);

        // Cobertura: é realmente possível encher a fila até MAX?
        cover(count == MAX);
    end
`endif
endmodule
```

为了运行 `sby`，我们编写配置脚本 `counter_fifo.sby`：
```ini
[tasks]
prove
cover

[options]
prove: mode prove
prove: depth 20
cover: mode cover
cover: depth 20

[engines]
smtbmc z3

[script]
read -formal counter_fifo.sv
prep -top counter_fifo

[files]
counter_fifo.sv
```

执行 `sby -f counter_fifo.sby` 时：
1. **`prove` 任务：** 先执行深度为 20 的 BMC（基础步），再执行 **$k$-归纳法**（归纳步），从数学上证明对于任意 `push`、`pop` 和 `rst` 信号序列，`count <= MAX` 在**所有未来时钟周期永远成立**！若我们注入一个缺陷（例如删掉 `&& count < MAX`），`sby` 就会失败并生成 `.vcd` 波形文件，可用 **GTKWave** 打开直观查看 `count` 究竟在第几个时钟周期变成了 `9`！
2. **`cover` 任务：** 让 Z3 寻找一组能够达到 `count == MAX` 的输入序列（例如在第 0 周期 `rst=1` 后连续 8 个周期输入 `push=1`，共 9 个周期到达），以证明上述断言并非因空洞满足而通过！

---

## 3. 关键陷阱

1. **Apalache 中的 `@type:` 注释错误：** 把函数（`Int -> Str`）与记录（`{ a: Int, b: Str }`），或者把序列（`Seq(Int)`）与集合（`Set(Int)`）混用，会导致 Snowcat 拒绝通过。在验证前务必先运行 `apalache-mc typecheck`。
2. **在 SymbiYosys 中滥用 `assume` 掩盖缺陷：** 如果你写下 `assume(!(push && count == MAX));`，你是在强行禁止外部环境在缓冲区满时发送 `push`，而不是验证硬件自身能否防溢出！`assume` 只能用于合法的总线协议约束或初始 *reset*。
3. **在 RTL 中忘记添加 `cover`：** 一个误写的 `assume(0)` 或卡死在 *reset* 状态的状态机会让 `mode prove` 下的所有 `assert(...)` 全部通过！务必为关键状态配合编写 `cover`。

---

## 4. 实验指导（第 18 周 — 第三部分）

通过串联分布式规约与 RTL 硬件来收官关卡 09 [5]：

1. **显式 TLA+（TLC）vs. 符号化（Apalache）：**
   * 创建 `BatchCounter.tla`，执行 `apalache-mc typecheck BatchCounter.tla`，运行 BMC（`--length=10`）以及归纳证明（`--length=0 --init=NonNegative --inv=NonNegative`）。
   * 为关卡 08 的 `TwoPhase.tla` 补全 `@type:` 注释，并测试 `apalache-mc check --length=8 --inv=Consistent TwoPhase.tla` [5]。
2. **RTL 硬件验证探索（SymbiYosys）：**
   * 若已安装开源 OSS CAD Suite（`sby` + `yosys` + `z3`），运行 `sby -f counter_fifo.sby`，观察 `prove` 与 `cover` 通过；随后删除 `counter_fifo.sv` 中的 `&& count < MAX`，并用波形查看器检查生成的 `.vcd` 反例轨迹。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub（Apalache 与 SymbiYosys 工具资料）。

---

## 导航

* **顶部：** [返回关卡 09 目录](./README.md)
* **上一节：** [03 — 源码级 BMC：CBMC、JBMC 与 Kani](./03-cbmc-jbmc-and-kani.md)
* **下一关卡：** [关卡 10：软件模型检测（CEGAR）、实时、混成与随机系统 →](../stage-10/README.md)
