# 02 — 电路与控制流的命题逻辑建模

[关卡目录](./README.md) | [上一篇：01 — 命题语法、语义与合取范式 CNF](./01-propositional-syntax-semantics-and-cnf.md) | [下一篇：03 — 命题归结演算](./03-propositional-resolution.md)

---

1994 年，Intel 曝光了著名的**奔腾 FDIV 浮点除法漏洞**：对于极少数极为罕见的双精度浮点数输入组合，处理器的除法器电路会在小数点后第五位返回错误结果。数百万次随机除法测试全部通过，却恰好未能撞上这些精确的输入对——而此次召回令 Intel 损失了 4.75 亿美元。

如何保证电路或关键函数在**数十亿种**可能输入下**无一**产生错误输出？秘诀在于认识到一个事实：不含存储器的数字电路——或者不含无限循环的代码片段——本质上就是一条**伪装起来的逻辑公式** [4]。只要能将其翻译为命题逻辑，我们就能让验证器*反向求解*该电路，自动搜寻任何足以触发缺陷的输入组合 [4]。

---

## 核心概念与术语

* **组合逻辑电路（Combinational Circuit）：** 不含内部存储器（无触发器 *flip-flops*、寄存器或反馈回路）的数字电路。任意时刻的输出**仅**取决于该时刻输入端呈现的值。
* **导线（*Wire*）$\leftrightarrow$ 原子命题：** 电路图中的每一根 1 位导线都映射为一个布尔变量（如 $a, b, s_1, c_{\text{out}}$），其取值为 `1`（$\top$，高电平）或 `0`（$\bot$，低电平）[4]。
* **逻辑门 $\leftrightarrow$ 关系约束：** 在命令式编程中，`z = x && y` 具有固定方向（由 `x` 和 `y` 计算 `z`）。在逻辑中，我们写出对称关系 $z \leftrightarrow (x \land y)$（“$z$ 为真当且仅当 $x$ 与 $y$ 均为真”）。这使得我们既能**正向**推理（模拟输入），也能**反向**推理（固定错误输出并反推导致该错误的输入！）。
* **记号 $\triangleq$（“定义为”）：** 用于引入新缩写或新定义。例如，$\text{mux}(s, a, b) \triangleq (s \land a) \lor (\neg s \land b)$ 表示“名称 $\text{mux}(s,a,b)$ 由右侧公式定义”。
* **多路复用器（`MUX` / `ite`）：** 一种电子元件（或逻辑算子），相当于条件开关：给定选择位 $s$ 与两路输入 $a, b$，若 $s = 1$ 则输出 $a$；若 $s = 0$ 则输出 $b$。在软件验证中称为 `ite`（*if-then-else*）。
* **有向无环图（DAG）：** 由有向边连接且没有任何闭环回到自身节点的网络——这正是组合电路或不含 `while` 循环代码的数据流拓扑结构。
* **静态单赋值形式（SSA，*Static Single Assignment*）：** 编译器经典技术，要求**每个变量仅被赋值一次**。若代码对 `y` 改写了两次，便创建版本 `y_1` 与 `y_2`，从而消除状态突变，使 C/Rust 代码能够直接翻译为逻辑等式。
* **位爆破（*Bit-blasting*）：** 将 $k$ 位整数（如 `uint8` 或 `int32`）上的算术操作拆解为由单个逻辑门互连的 $k$ 根布尔导线 [4, 25]。
* **帧条件（*Framing*，状态保持）：** 要求在未修改 `x` 的 `if/else` 分支中显式写出复制约束 `x_new = x_old`。

---

## 1. 分步详解：从半加器到全加器

要在硬件中实现两位比特相加，我们从**半加器（*Half-Adder*）**入手：它对两个比特 $a$ 和 $b$ 求和，输出两根导线——和比特 $s$ 与进位比特（*carry*）$c$。

### 半加器的真值表与逻辑门

| $a$ | $b$ | 二进制和（$a + b$） | 进位比特（$c = a \land b$） | 和比特（$s = a \oplus b$） |
| :-: | :-: | :---: | :-: | :-: |
| `0` | `0` | `00` (0) | `0` | `0` |
| `0` | `1` | `01` (1) | `0` | `1` |
| `1` | `0` | `01` (1) | `0` | `1` |
| `1` | `1` | `10` (2) | `1` | `0` |

留意二进制加法如何转化为纯布尔逻辑：
* $s \leftrightarrow (a \oplus b)$ —— **如何用通俗语言阅读：** “和比特 $s$ 为 1，当且仅当 $a$ 与 $b$ 取值不同（一个为 `1`、一个为 `0`）。”
* $c \leftrightarrow (a \land b)$ —— **如何用通俗语言阅读：** “进位比特 $c$ 为 1，当且仅当 $a$ 与 $b$ 同时为 1。”

### 级联全加器（逐门连接与完整真值表）

对多位数字（如 2 位或 64 位加法器）求和时，每一列都需要将 $a$、$b$ **以及**来自前一列的进位（$c_{\text{in}}$）相加。我们将**两个半加器**与一个 `OR` 门连接起来：

```mermaid
flowchart LR
    A["输入 a"] --> XOR1["XOR 1"]
    B["输入 b"] --> XOR1
    XOR1 -->|"导线 s1 = a ⊕ b"| XOR2["XOR 2"]
    Cin["输入 c_in"] --> XOR2
    XOR2 --> Sum["输出 sum"]
    A --> AND1["AND 1"]
    B --> AND1
    Cin --> AND2["AND 2"]
    XOR1 --> AND2
    AND1 -->|"导线 g1 = a ∧ b"| OR1["OR 1"]
    AND2 -->|"导线 g2 = s1 ∧ c_in"| OR1
    OR1 --> Cout["输出 c_out"]
```

在全加器真值表中查看全部 8 种可能组合，同时追踪内部导线（$s_1, g_1, g_2$）：

| $a$ | $b$ | $c_{\text{in}}$ | $s_1 = a \oplus b$ | $g_1 = a \land b$ | $g_2 = s_1 \land c_{\text{in}}$ | $\text{sum} = s_1 \oplus c_{\text{in}}$ | $c_{\text{out}} = g_1 \lor g_2$ | 和 $a+b+c_{\text{in}}$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `0` | `0` | `0` | `0` | `0` | `0` | **`0`** | **`0`** | `00` (0) |
| `0` | `0` | `1` | `0` | `0` | `0` | **`1`** | **`0`** | `01` (1) |
| `0` | `1` | `0` | `1` | `0` | `0` | **`1`** | **`0`** | `01` (1) |
| `0` | `1` | `1` | `1` | `0` | `1` | **`0`** | **`1`** | `10` (2) |
| `1` | `0` | `0` | `1` | `0` | `0` | **`1`** | **`0`** | `01` (1) |
| `1` | `0` | `1` | `1` | `0` | `1` | **`0`** | **`1`** | `10` (2) |
| `1` | `1` | `0` | `0` | `1` | `0` | **`0`** | **`1`** | `10` (2) |
| `1` | `1` | `1` | `0` | `1` | `0` | **`1`** | **`1`** | `11` (3) |

电路的全部 5 条关系方程共同构成单一逻辑合取 $\Phi_{\text{FA}}$：

$$\Phi_{\text{FA}} \triangleq \big(s_1 \leftrightarrow (a \oplus b)\big) \land \big(\text{sum} \leftrightarrow (s_1 \oplus c_{\text{in}})\big) \land \big(g_1 \leftrightarrow (a \land b)\big) \land \big(g_2 \leftrightarrow (s_1 \land c_{\text{in}})\big) \land \big(c_{\text{out}} \leftrightarrow (g_1 \lor g_2)\big)$$

**如何用通俗语言阅读：** “导线 $(a, b, c_{\text{in}}, s_1, g_1, g_2, \text{sum}, c_{\text{out}})$ 上的一组取值在该电路中物理上可行，当且仅当它同时满足上述 5 条逻辑门约束。”

### 反向求解电路（性质 vs. 反例）
我们无需手工反向推演，可以直接向逻辑引擎发出查询：
$$\Phi_{\text{FA}} \land (a = 1) \land (\text{sum} = 0) \land (c_{\text{out}} = 0)$$
这条查询问的是：*“是否存在某个满足 $a = 1$ 的输入，使得总和结果为 `00`（零）？”*
* 由 `OR 1` 门的约束 $c_{\text{out}} = 0$，必有 $g_1 = 0$ 且 $g_2 = 0$。
* 因为 $a = 1$ 且 $g_1 = (a \land b) = 0$，我们被迫令 $b = 0$。
* 于是 $s_1 = (1 \oplus 0) = 1$。
* 然而 $g_2 = (s_1 \land c_{\text{in}}) = 0$ 在 $s_1 = 1$ 时又迫使 $c_{\text{in}} = 0$。
* 最终 $\text{sum} = (s_1 \oplus c_{\text{in}}) = (1 \oplus 0) = 1$，这与 $\text{sum} = 0$ **直接矛盾**！
因此该公式是 **UNSAT**——从数学上证明了 1 与非负比特相加不可能得到 0 [4]。

### 补充示例：2 位相等比较器（分步推导）
如何在硬件中检验两个 2 位数 $A = (a_1, a_0)$ 与 $B = (b_1, b_0)$ 是否完全相等？
* 两个比特 $x$ 与 $y$ 相等，当且仅当 $\neg(x \oplus y)$（即 **XNOR** 同或门，也就是 $(x \leftrightarrow y)$）。
* 因此对于 2 位宽度，我们构造如下辅助导线：
  $$e_0 \leftrightarrow \neg(a_0 \oplus b_0), \qquad e_1 \leftrightarrow \neg(a_1 \oplus b_1), \qquad \text{eq} \leftrightarrow (e_0 \land e_1)$$
* **测试 1（$A = 10_2, B = 10_2$）：** $a_1=1, a_0=0, b_1=1, b_0=0 \implies e_0 = \neg(0 \oplus 0) = 1$，$e_1 = \neg(1 \oplus 1) = 1$，$\text{eq} = 1 \land 1 = \mathbf{1}$。
* **测试 2（$A = 10_2, B = 11_2$）：** $a_0=0, b_0=1 \implies e_0 = \neg(0 \oplus 1) = 0$，$\text{eq} = 0 \land 1 = \mathbf{0}$。
* 同样的模式可直接扩展到真实 CPU 中的 64 位比较器，仅需恰好 $3 \times 64$ 个基本逻辑门！
* **Tseitin 子句计数：** 按模块 01 的翻译表展开，每个 `XOR` 门产生 4 条子句，每个 `NOT` 门产生 2 条子句，最后的 `AND` 门产生 3 条子句——因此整个 2 位比较器仅需 $2 \times (4 + 2) + 3 = \mathbf{15\text{ 条子句}}$，完全没有指数爆炸！

### 为什么“反向求解电路”在真实电路上行得通？
注意命题逻辑的一个反直觉特性：当我们写出 $\Phi_{\text{FA}}$ 并固定 $c_{\text{out}} = 1, \text{sum} = 0$ 时，公式中并不存在从左到右的“执行方向”。所有子句都是同时生效的约束。这意味着同一份 DIMACS CNF 文件只需更改根部的单位子句，就能完成**三种截然不同的任务**：
1. **仿真：** 固定输入 $(a, b, c_{\text{in}})$ $\to$ 引擎推导出 $(c_{\text{out}}, \text{sum})$。
2. **故障搜寻（反向求逆）：** 固定禁止出现的输出 $\to$ 引擎找出是否存在能触发它的输入。
3. **等价性验证：** 将两个不同电路接到相同的输入 $A, B$ 上，并添加 $\text{输出}_1 \neq \text{输出}_2$ $\to$ 若为 **UNSAT**，则两个电路 100% 等价！

---

## 2. 软件中的控制流条件（基于 `ite` 的 SSA 编码）

同样的推理适用于不含无限循环的命令式程序 [4]。考虑下面这段针对布尔变量（`0` 或 `1`）的 C 代码：

```c
// 版本 1（含有一个隐蔽缺陷！）
bool y;
if (cond) {
    y = a && b;
} else {
    y = a || b;
}
assert(y || !a);
```

在 C 语言中，变量 `y` 在两个不同分支里发生了状态改写。为了将其转化为值不可变的逻辑公式，我们转为 **SSA（*Static Single Assignment*）** 形式：为每次写入赋予新变量名，并用多路复用器 `ite(cond, r1, r2)` 汇合两条路径：

```mermaid
flowchart TD
    In["输入: cond, a, b"] --> Branch{"cond == true?"}
    Branch -->|"是 (then)"| Y1["y1 ↔ (a ∧ b)"]
    Branch -->|"否 (else)"| Y2["y2 ↔ (a ∨ b)"]
    Y1 --> Merge["y_final ↔ ite(cond, y1, y2)"]
    Y2 --> Merge
    Merge --> Assert["assert(y_final ∨ ¬a)"]
```

$$\text{ite}(s, x, y) \triangleq (s \land x) \lor (\neg s \land y)$$

**如何用通俗语言阅读：** “如果选择位 $s$ 为真，则 `ite` 的值为 $x$；否则（$s$ 为假），其值为 $y$。”

将其应用到上述 C 代码，我们得到程序方程 $S_{\text{prog}}$：
1. $y_1 \leftrightarrow (a \land b)$ *（`then` 分支中 `y` 的值）*
2. $y_2 \leftrightarrow (a \lor b)$ *（`else` 分支中 `y` 的值）*
3. $y_{\text{final}} \leftrightarrow \text{ite}(\text{cond}, y_1, y_2)$ *（`if/else` 之后的最终值）*

而 `assert` 所要求的性质为 $P \triangleq (y_{\text{final}} \lor \neg a)$，其否定形式为 $\neg P \equiv (\neg y_{\text{final}} \land a)$。

### SAT 情形（分步找出反例）
我们想知道是否存在某组输入 $(\text{cond}, a, b)$ 使得 $S_{\text{prog}} \land \neg P$ 为真：
1. 为满足 $\neg P = (\neg y_{\text{final}} \land a)$，验证器必须选择 **$a = 1$** 且 **$y_{\text{final}} = 0$**。
2. 当 $a = 1$ 时，计算 `else` 分支：$y_2 = (1 \lor b) = \mathbf{1}$。
3. 因为 $y_{\text{final}}$ 必须为 `0`，选择位 `cond` **不能**选到值为 `1` 的 $y_2$。因此 `cond` 必须为 **`1`**，从而选择 $y_1$！
4. 为使 $y_{\text{final}} = y_1 = 0$（且已知 $a = 1$），方程 $y_1 \leftrightarrow (1 \land b)$ 迫使 **$b = 0$**。

于是，公式 $S_{\text{prog}} \land \neg P$ 为 **SAT**，且返回唯一模型 **$(\text{cond}=1, a=1, b=0)$**：这正是生产环境中会触发 `assert` 崩溃的精确测试用例！

### UNSAT 情形（修复缺陷后证明正确性）
假设开发者将 `y = a && b` 修改为 `y = a` 以修复缺陷。现在检验 $S_{\text{corrigido}} \land \neg P$：
1. 此时有 $y_1 \leftrightarrow a$ 与 $y_2 \leftrightarrow (a \lor b)$。
2. 为满足 $\neg P = (\neg y_{\text{final}} \land a)$，同样必须令 **$a = 1$** 且 **$y_{\text{final}} = 0$**。
3. 然而在 $a = 1$ 下，有 **$y_1 = 1$** 且 **$y_2 = (1 \lor b) = 1$**！
4. 无论 `cond` 为 `0` 还是 `1`，$\text{ite}(\text{cond}, 1, 1)$ 的值恒为 **`1`**，这与 $y_{\text{final}} = 0$ 矛盾！

在全部 8 种可能输入组合中，**没有一种**能够满足 $S_{\text{corrigido}} \land \neg P$。判定结果为 **UNSAT**，从数学上证明了该 `assert` 永远不会失败 [1, 4]。

---

## 3. Python 验证实践：2 位加法器与缺陷注入

为了具体展示多位加法器如何被建模为组合逻辑电路，请看下方基于 Python 的穷尽验证器：它构建了一个 2 位加法器（第 0 位用半加器 + 第 1 位用全加器），针对全部 16 组输入证明了加法交换律 $\text{add}(A, B) = \text{add}(B, A)$，并在将其中一个逻辑门替换为错误门时暴露出反例：

```python
def full_adder(a: int, b: int, cin: int, buggy_xor: bool = False) -> tuple[int, int]:
    s1 = (a | b) if buggy_xor else (a ^ b)   # 缺陷：误将 XOR 写成 OR！
    sum_bit = s1 ^ cin
    cout = (a & b) | (s1 & cin)
    return sum_bit, cout

def add_2bit(a: tuple[int, int], b: tuple[int, int], buggy: bool = False) -> tuple[int, int, int]:
    # a = (a1, a0), b = (b1, b0) -> 返回 (cout, s1, s0)
    s0, c0 = a[0] ^ b[0], a[0] & b[0]               # 最低位使用半加器
    s1, cout = full_adder(a[1], b[1], c0, buggy)    # 第 1 位使用全加器
    return cout, s1, s0

def check_commutativity(buggy: bool) -> None:
    for bits in range(16):
        a = ((bits >> 3) & 1, (bits >> 2) & 1)
        b = ((bits >> 1) & 1, bits & 1)
        if add_2bit(a, b, buggy=False) != add_2bit(b, a, buggy=buggy):
            print(f"SAT (bug={buggy}) -> 反例: A={a}, B={b}!")
            return
    print(f"UNSAT (bug={buggy}) -> 针对全部 16 组输入证明交换律成立!")

if __name__ == "__main__":
    check_commutativity(buggy=False)
    check_commutativity(buggy=True)
```

---

## 4. 布尔建模中的经典陷阱

1. **在 `else` 分支遗漏 *framing*（帧条件）：** 考虑如下代码：
   ```c
   if (cond) { x = true; }
   assert(x || !cond);
   ```
   这里没有 `else` 语句块。我们来对比**错误**的翻译（无 *framing*）与**正确**的翻译：
   * **错误（缺少 `x_else ↔ x_0`）：** 我们只生成 $x_1 \leftrightarrow \top$ 和 $x_{\text{final}} \leftrightarrow \text{ite}(\text{cond}, x_1, x_2)$ 并检验 $S \land \neg(x_{\text{final}} \lor \neg \text{cond})$。求解器试图满足 $\neg x_{\text{final}} \land \text{cond}$：当 `cond = 1` 时，`ite` 选择 $x_1 = 1$，这段代码侥幸仍为 UNSAT——**但如果**断言是 `assert(x || !x_inicial)`（要求 `x` 仅在 `if` 中改变），验证器便会自由选取 `cond = 0, x_0 = 1, x_2 = 0`，制造出**根本不可能发生的误报**，因为 `x_2` 未受约束！
   * **正确（包含 *framing*）：** 必须显式添加复制约束 $x_2 \leftrightarrow x_0$（“在 `else` 分支中，`x` 的值保持与初始输入 $x_0$ 相同”）。这样 `x_2` 就绝不可能偏离 $x_0$。

2. **乘法运算的 *bit-blasting* 爆炸：** 在纯命题逻辑中建模 2 至 32 位的加法器和比较器效果很好，但两个 64 位整数的乘法会生成数千个高度交织的 `AND`/`XOR` 门（SAT 求解器在此类结构上会遭遇指数级困难）。因此，在**第二阶段**，我们将通过 **SMT** 把 SAT 与定长位向量及整数代数理论结合起来 [1, 25]。
3. **无界循环（`while` 循环）：** 组合逻辑门与 SSA 只能处理 DAG（无环图）。要建模循环或带记忆的时序电路，必须将代码展开 $k$ 步（*有界模型检测，Bounded Model Checking*），或者借助归纳不变式加以证明 [1, 4]。

### 速查汇总表：硬件 / C 代码 $\leftrightarrow$ 命题逻辑

| 硬件或代码构造 | 命题逻辑等价表示 |
| :--- | :--- |
| 1 位导线 / SSA 布尔变量 `v_k` | 原子命题 $v_k \in \mathcal{P}$ |
| `AND` / `OR` / `NOT` / `XOR` 逻辑门 | 关系约束 $z \leftrightarrow (x \land y)$ 等 |
| `if (c) { y = A; } else { y = B; }` | $y_1 \leftrightarrow A,\; y_2 \leftrightarrow B,\; y_{\text{f}} \leftrightarrow (c \land y_1) \lor (\neg c \land y_2)$ |
| `if (c) { x = A; }` *（无 `else`）* | $x_1 \leftrightarrow A,\; x_2 \leftrightarrow x_0,\; x_{\text{f}} \leftrightarrow \text{ite}(c, x_1, x_2)$ |
| 语句块末尾的 `assert(P)` | 检验 $(\text{系统} \land \neg P)$ 是否为 **UNSAT** |

---

## 实验指导

1. **2 位相等比较器：** 建模两个 2 位数 $A = (a_1, a_0)$ 与 $B = (b_1, b_0)$。输出 `eq` 为 `1` 当且仅当 $\neg(a_1 \oplus b_1) \land \neg(a_0 \oplus b_0)$。使用模块 01 的 `TseitinEncoder` 将其编码为 Tseitin CNF。
2. **Tseitin 编码下的 2 位加法器：** 将上述 `add_2bit` 函数转换为模块 01 的命题 AST，生成 `.cnf` 文件并验证 `add(A, B) == add(B, A)` 的否定式为 **UNSAT** [4]。
3. **SSA 练习：** 手工将代码片段 `if (p) { x = !q; } else { y = p; } assert(x || y);` 翻译为基于 `ite` 的 SSA 方程，显式处理好 `x`（在 `else` 分支）和 `y`（在 `if` 分支）的 *framing*，并手工判断 `assert` 是否可能失败。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[4]** John Harrison — *Formal verification* (University of Cambridge).
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis*.