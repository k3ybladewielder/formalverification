# 02 — 符号仿真与三值抽象 `{0, 1, X}`

[返回关卡 13 目录](./README.md) | [上一节：01 — 组合等价性验证（CEC）与 Miter 构造](./01-combinational-equivalence-and-miters.md) | [下一节：03 — 时序等价性（SEC）与工具链边界](./03-sequential-equivalence-concepts.md)

---

在上一模块中，我们把电路的每一根信号线都视为精确的布尔变量（`0` 或 `1`）来证明等价性。然而，当我们需要验证处理器中的大型部件时——例如拥有 32 个 64 位寄存器的寄存器堆（共 2,048 比特状态）或一整块高速缓存（cache）——我们会面临两个极端困境 [4]：

1. **具体仿真（Concrete Simulation）**（给每根线赋具体的 `0` 或 `1`）需要测试 $2^k$ 种组合。当 $k = 2,048$ 时，这在物理上完全不可能 [4]。
2. **纯符号仿真（Pure Symbolic Simulation）**（给每根线赋不同的符号布尔变量 $a_1, a_2, \dots, a_{2048}$）虽然避免了运行 $2^{2048}$ 次测试，但会为成千上万个**根本不影响当前操作**的比特构造出庞大无比的布尔公式 [4]。

硬件形式化验证的经典解法——并由此催生了工业级方法 **STE（*Symbolic Trajectory Evaluation*，符号轨迹求值）**——是将感兴趣的信号线上的**布尔符号变量**与无关信号线上的第三个抽象值 **`X`**（“未知” / *don't care*）结合起来，并在 **Kleene 三值代数** $\{0, 1, X\}$ 上进行运算 [4]。

---

## 核心概念与术语表

### 1. 具体仿真 vs. 符号仿真
* **具体仿真（二进制仿真）：** 通过为每个输入指定固定的常数 `0` 或 `1` 来运行电路。每次执行仅能测试 $2^k$ 个可能输入空间中的**一个孤立点** [4]。
* **符号仿真（Symbolic Simulation）：** 不再传入具体的 `0` 或 `1`，而是将**符号变量**（$a, b, s, \dots$）赋予输入端，并沿着逻辑门传播代数/逻辑表达式。单次符号仿真即可同时等价代表数十亿乃至数万亿次具体执行 [4]。

### 2. 三值抽象、Kleene 代数与 STE
* **三值抽象（$\mathcal{T} = \{0, 1, X\}$）：** 在布尔集合 $\{0, 1\}$ 的基础上扩展第三个值 **`X`**（*unknown*），含义为“这根线在真实硬件中可能是 `0` 也可能是 `1`，而我们不想追踪它到底是哪一个” [4]。
* **信息偏序（$\sqsubseteq_i$）：** 根据我们对信号线确定程度的高低对三个值进行排序：`X` 蕴含的信息少于 `0` 也少于 `1`（$X \sqsubseteq_i 0$ 且 $X \sqsubseteq_i 1$），而 `0` 与 `1` 之间不可比较（两者均代表完全确定的信息）。
* **Kleene 三值代数（强三值逻辑）：** 精确规定了 `NOT`、`AND`、`OR`、`XOR` 与 `MUX` 门在输入端遇到 `X` 时的响应方式，并保证满足**单调性（monotonicity）**数学性质（将 `X` 替换为 `0` 或 `1` 绝不会推翻此前已经算出的 `0` 或 `1` 输出）[4]。
* **相关性丢失（*X-Pessimism*）：** 纯三值抽象将同一 `X` 的两次出现视为相互独立的现象（例如 $X \oplus X = X$ 而非 `0`），导致真实电路本应恒定输出常数的场合下却保守地给出了 `X` [4]。
* ***双轨（Dual-Rail）*编码：** 在 SAT/SMT 求解器中同时表达 $\{0, 1, X\}$ 与布尔符号的技术，方法是用**每根线两个布尔比特**来编码：`(can_be_1, can_be_0)` [4]。
* **STE（*Symbolic Trajectory Evaluation*，符号轨迹求值）：** 由 Bryant 与 Seger 提出（在 Intel、IBM 与 Arm 广泛使用）的形式化技术，在有限时钟周期窗口内混合使用布尔符号值与 `X`，用于验证高速缓存、存储器与完整算术单元 [4]。

---

## 1. 符号仿真：从具体常数到代数表达式

考虑一个带 1 位选择信号 $s$ 与两条 64 位数据总线 $\vec{A}$、$\vec{B}$ 的 $2:1$ 多路选择器（MUX）：

$$Y = \text{MUX}(s, \vec{A}, \vec{B}) = (\neg s \land \vec{A}) \lor (s \land \vec{B})$$

> **如何用通俗语言阅读公式：** “如果选择信号 $s$ 为 `0`（即 $\neg s = 1$），输出 $Y$ 复制 $\vec{A}$；如果 $s$ 为 `1`，输出 $Y$ 复制 $\vec{B}$。”
> * **具体示例：** 若 $s = 0$，$\vec{A} = \text{0xFF}$ 且 $\vec{B} = \text{0x12}$，则 $Y = (1 \land \text{0xFF}) \lor (0 \land \text{0x12}) = \text{0xFF}$。

在具体仿真中，测试 $(s, \vec{A}, \vec{B})$ 的所有组合需要 $2^{1 + 64 + 64} = 2^{129}$ 次运行。而在**符号仿真**中 [4]：
1. 我们为 $\vec{A}$ 赋予符号变量 $\vec{a} = (a_0, \dots, a_{63})$，为 $\vec{B}$ 赋予 $\vec{b} = (b_0, \dots, b_{63})$。
2. 固定选择信号 $s = 0$ 并传播表达式：$\neg 0 \land a_i = 1 \land a_i = a_i$，而 $0 \land b_i = 0$。
3. 于是 $Y = \vec{a} \lor 0 = \vec{a}$。仅需**一次符号执行**，我们就证明了 $\text{MUX}(0, \vec{A}, \vec{B}) = \vec{A}$ 对全部 $2^{128}$ 对 64 位字长输入成立！

但请注意其中的浪费：如果 $\vec{B}$ 来自一个 64 位巨型乘法器的输出，再接入多路选择器，那么纯符号仿真仍然会在 $\vec{b}$ 上构建出整个乘法器的庞大公式，仅仅为了在最后把它乘以 `0` 丢弃 [4]。如果我们直接置 $\vec{B} = X$，传播过程就会完全跳过那个乘法器！

---

## 2. Kleene 三值代数（`{0, 1, X}`）完整真值表

在 Kleene 强三值代数中，仅当把 `X` 替换为 `{0, 1}` 的**所有**可能组合都得出完全相同的比特结果时，逻辑门才返回 `0` 或 `1`；否则返回 `X` [4]。

以下是五个基本算子的完整真值表：`NOT`、`AND`、`OR`、`XOR` 与 `MUX`。

### `NOT`（$\neg a$）
| $a$ | $\neg a$ | 原因说明 |
| :---: | :---: | :--- |
| `0` | `1` | 经典逻辑非 |
| `1` | `0` | 经典逻辑非 |
| `X` | **`X`** | 若 `X` 为 `0` 则得 `1`；若 `X` 为 `1` 则得 `0` |

### `AND`（$a \land b$）
| `AND` | `0` | `1` | `X` |
| :---: | :---: | :---: | :---: |
| **`0`** | `0` | `0` | **`0`** |
| **`1`** | `0` | `1` | `X` |
| **`X`** | **`0`** | `X` | `X` |

> **为什么 `0 AND X = 0`？** 因为 `0 AND 0 = 0` 且 `0 AND 1 = 0`。无论 `X` 背后隐藏的真实比特是什么，结果永远是 `0`！我们称 `0` **吸收（absorbs）**了 `X` [4]。

### `OR`（$a \lor b$）
| `OR` | `0` | `1` | `X` |
| :---: | :---: | :---: | :---: |
| **`0`** | `0` | `1` | `X` |
| **`1`** | `1` | `1` | **`1`** |
| **`X`** | `X` | **`1`** | `X` |

> **为什么 `1 OR X = 1`？** 因为 `1 OR 0 = 1` 且 `1 OR 1 = 1`：`1` 主导了 `OR` 门并吸收了 `X` [4]。

### `XOR`（$a \oplus b$）
| `XOR` | `0` | `1` | `X` |
| :---: | :---: | :---: | :---: |
| **`0`** | `0` | `1` | `X` |
| **`1`** | `1` | `0` | `X` |
| **`X`** | `X` | `X` | **`X`** |

> **为什么 `X XOR X = X`（而不是 `0`）？** 因为纯三值代数不记录不同位置出现的 `X` 是否来自同一源头：第一个 `X` 可能代表信号线 `p`，第二个 `X` 可能代表另一根信号线 `q`。当 `(p=0, q=1)` 时 `0 XOR 1 = 1`；当 `(p=0, q=0)` 时 `0 XOR 0 = 0`。由于两种结果均有可能，真值表只能返回 `X`。

### `MUX(sel, d0, d1)`（选择信号 `sel` 为 `0` 时选 `d0`，为 `1` 时选 `d1`）
| `sel` | `d0` | `d1` | `MUX(sel, d0, d1)` | 原因说明 |
| :---: | :---: | :---: | :---: | :--- |
| `0` | `v` | `X` | **`v`** | `0` 吸收了未激活的 `d1` 分支（`v` 可为 `0`、`1` 或 `X`） |
| `1` | `X` | `v` | **`v`** | `1` 吸收了未激活的 `d0` 分支 |
| `X` | `0` | `0` | **`0`**（理想）/ `X`（由门电路分解） | 两个分支结果均为 `0`（见第 4 节关于 *X-pessimism* 的讨论！） |
| `X` | `1` | `1` | **`1`**（理想）/ `X`（由门电路分解） | 两个分支结果均为 `1` |
| `X` | `0` | `1` | **`X`** | 取决于 `sel` 是 `0` 还是 `1` |

---

## 3. 单调性定理（抽象的 *Soundness* 可靠性保障）

我们在 $\mathcal{T} = \{0, 1, X\}$ 上定义信息偏序 $\sqsubseteq_i$：

$$X \sqsubseteq_i 0, \quad X \sqsubseteq_i 1, \quad \forall v \in \mathcal{T}.\; v \sqsubseteq_i v$$

> **如何用通俗语言阅读公式：** “`X` 比 `0` 包含更少的信息，也比 `1` 包含更少的信息；任何值都至少和它自身一样具有确定性。”

Kleene 代数中的所有算子关于 $\sqsubseteq_i$ 都是**单调的（monotone）**：

$$\vec{u} \sqsubseteq_i \vec{v} \implies f^{\mathcal{T}}(\vec{u}) \sqsubseteq_i f^{\mathcal{T}}(\vec{v})$$

> **如何用通俗语言阅读公式：** “如果我们把输入的 `X` 替换为具体的 `0` 或 `1`（从而将信息量从 $\vec{u}$ 提升到 $\vec{v}$），那么输出最多只能保持不变或变得更精确——**绝不可能**从 `0` 变成 `1`，也不可能从 `1` 变成 `0`。”
> * **具体示例：** 取 $\vec{u} = (0, X)$，有 `AND(0, X) = 0`。当把 $X$ 精化为 $1$（即 $\vec{v} = (0, 1)$）时，`AND(0, 1) = 0`，满足 $0 \sqsubseteq_i 0$。

```mermaid
flowchart TD
    In1["激活输入 A = 符号变量 simb(a) 属于 {0, 1}"] --> Gate1["被选中路径的逻辑"]
    In2["未激活寄存器 B = X"] -->|"三值抽象传播"| Gate2["次级旁路电路 -> X"]
    Gate1 --> MUX["MUX(sel=0, In1, In2)"]
    Gate2 --> MUX
    MUX -->|"0 AND X = 0 (吸收)"| Out["输出 Y = simb(a) (不含 X!)"]
    Out -->|"单调性定理"| Proof["对 B 取任意具体值均成立的可靠证明"]
```

这一性质给工程实践带来了直接红利 [4]：如果你把 99% 未被读取的寄存器设为 `X`，仅对激活路径上的信号线保留布尔符号，而最终观测到的输出**完全不含 `X`**，那么**根据单调性定理**，这一证明在数学上对被忽略寄存器全部 $2^{2000}$ 种可能取值组合都严格有效（*sound*）！

---

## 4. 相关性丢失（*X-Pessimism*）vs. 符号仿真

虽然纯三值代数只要返回 `0` 或 `1` 就绝不会撒谎（*soundness*），但它是**不完备的（incomplete）**：有时即使真实电路必定输出固定常数，它也会保守地返回 `X` [4]。

请看两个**相关性丢失（*X-pessimism*）**的经典例子：
1. **`p XOR p`（或 `p OR ~p`）：**
   * 在**纯三值抽象**中，如果令 $p = X$，我们就丢失了左右两边来自*同一根*信号线的信息！因此 $X \oplus X = X$，且 $X \lor \neg X = X \lor X = X$。
   * 在**符号仿真**中，我们把布尔符号 $p$ 赋给该信号线。此时 $p \oplus p$ 自动化简为 `0`，而 $p \lor \neg p$ 化简为 `1`！
2. **拆解为逻辑门的 `MUX(X, 1, 1)`：**
   * 如果将 `MUX(s, d0, d1)` 实现为 `(~s & d0) | (s & d1)` 并传入 `s = X, d0 = 1, d1 = 1`，三值代数会算出 `(~X & 1) | (X & 1) = X | X = X`，因为它忘了 `s` 与 `~s` 不可能同时为 `0`！

**工业界（STE）如何解决这一问题 [4]？** 采用***双轨（dual-rail）*编码**：每根信号线携带一对布尔表达式 `(c1, c0)`（分别表示“能为 1 吗？”、“能为 0 吗？”）。这样一来，未激活的数据线保持为 `X = (True, True)`，而任何会引发相关重汇聚（reconvergence）的信号线（如 `sel` 或 `p`）都会被选择性地提升为布尔符号 `(p, Not(p))`！

---

## 5. 实战案例：基于 Python + Z3 的*双轨*三值符号仿真器

下面的代码实现了一个完整的 Python + `z3-solver` 仿真器，在*双轨*编码 `(c1, c0)` 上支持 `NOT`、`AND`、`OR`、`XOR` 与 `MUX` [4]。它演示了：
1. 当 4 个 4 位寄存器中的 3 个未寻址寄存器全为 `X` 时，正确完成符号化寄存器读取；
2. 纯三值抽象在 `X ^ X` 上出现的相关性丢失（给出 `X-PESSIMISM`），以及将该信号线提升为布尔符号 `p` 后问题的瞬间消解。

```python
from z3 import Bool, And, Or, Not, Solver, unsat


class TernaryVal:
    """
    {0, 1, X} 的符号化双轨（Dual-Rail）编码：
    每根信号线是一个布尔序对 (can_be_1, can_be_0)：
      - 具体 '0'   : (False, True)
      - 具体 '1'   : (True,  False)
      - 抽象 'X'   : (True,  True)   -> 既可取 1 也可取 0
      - 符号 b     : (b, Not(b))     -> 精确的符号布尔值
    """
    def __init__(self, can_1, can_0):
        self.c1 = can_1
        self.c0 = can_0

    @staticmethod
    def const0():
        return TernaryVal(False, True)

    @staticmethod
    def const1():
        return TernaryVal(True, False)

    @staticmethod
    def unknown_x():
        return TernaryVal(True, True)

    @staticmethod
    def symbolic_bool(name):
        b = Bool(name)
        return TernaryVal(b, Not(b))

    def __invert__(self):
        return TernaryVal(self.c0, self.c1)

    def __and__(self, other):
        # 能为 1 当且仅当两者皆能为 1；能为 0 当且仅当任一能为 0
        return TernaryVal(And(self.c1, other.c1), Or(self.c0, other.c0))

    def __or__(self, other):
        # 能为 1 当且仅当任一能为 1；能为 0 当且仅当两者皆能为 0
        return TernaryVal(Or(self.c1, other.c1), And(self.c0, other.c0))

    def __xor__(self, other):
        # 能为 1 当且仅当 (A=1 且 B=0) 或 (A=0 且 B=1)；能为 0 当且仅当 (A=1 且 B=1) 或 (A=0 且 B=0)
        can_1 = Or(And(self.c1, other.c0), And(self.c0, other.c1))
        can_0 = Or(And(self.c1, other.c1), And(self.c0, other.c0))
        return TernaryVal(can_1, can_0)


def mux2(sel, d0, d1):
    """MUX(sel, d0, d1) = (~sel & d0) | (sel & d1)."""
    return ((~sel) & d0) | (sel & d1)


def mux4_word(addr_bits, words):
    """使用 addr=[a1, a0] 从 4 个字（TernaryVal 列表）中选择一个。"""
    w01 = [mux2(addr_bits[0], words[0][i], words[1][i]) for i in range(len(words[0]))]
    w23 = [mux2(addr_bits[0], words[2][i], words[3][i]) for i in range(len(words[0]))]
    return [mux2(addr_bits[1], w01[i], w23[i]) for i in range(len(words[0]))]


def prove_word_equals(word_a, word_b, desc):
    """通过 Z3 证明 word_a == word_b 且没有任何比特包含 X 歧义。"""
    s = Solver()
    disagrees = [
        Or(And(a.c1, b.c0), And(a.c0, b.c1))
        for a, b in zip(word_a, word_b)
    ]
    s.add(Or(*disagrees))
    res = s.check()
    print(f"{desc}: {'PROVED (UNSAT)' if res == unsat else 'FAILED / X-PESSIMISM (SAT)'}")


if __name__ == "__main__":
    # 1. 由 4 个 4 位寄存器构成的寄存器堆：需要读取寄存器 1 (addr = [1, 0])
    # 只有 reg1 持有符号变量；reg0、reg2 与 reg3 完全抽象为 X！
    reg1 = [TernaryVal.symbolic_bool(f"r1_{i}") for i in range(4)]
    reg_x = [TernaryVal.unknown_x() for _ in range(4)]
    regs = [reg_x, reg1, reg_x, reg_x]

    addr = [TernaryVal.const1(), TernaryVal.const0()]  # bit0=1, bit1=0 -> 索引 1
    out_word = mux4_word(addr, regs)
    prove_word_equals(out_word, reg1, "Case 1 (reg0, reg2, reg3 = X 时读取 reg1)")

    # 2. X ^ X == 0 中的相关性丢失 (X-pessimism)
    x_val = TernaryVal.unknown_x()
    prove_word_equals([x_val ^ x_val], [TernaryVal.const0()], "Case 2a (纯 X 下的 X ^ X == 0)")

    # 3. 将信号线提升为布尔符号 p 即可恢复精确的相关性
    p_sym = TernaryVal.symbolic_bool("p")
    prove_word_equals([p_sym ^ p_sym], [TernaryVal.const0()], "Case 2b (符号化 p 下的 p ^ p == 0)")
```

这一构造何其精妙：`Case 1` 针对 `reg1` 的所有取值组合以及被抽象为 `X` 的所有寄存器完成了精确读取证明；`Case 2a` 因 `X` 丢失与自身的相关性而触发 *X-pessimism* 失败；而 `Case 2b` 在将 `p` 提升为布尔符号后立刻证明 `UNSAT`。

---

## 6. 三值符号仿真中的常见陷阱

1. **将 Kleene 的 `X` 与 Verilog RTL 的 `x` 混淆：** 在标准 Verilog 仿真中，`if (x)` 或 `case (x)` 往往*乐观地（optimistically）*走入 `else`/`default` 分支，从而掩盖芯片中的真实缺陷。而在 **Kleene 三值代数**中，`X` 是一种保守的过近似（*sound*）：它绝不会漏掉真实缺陷，最多只会在 *X-pessimism* 时发出误报。
2. **将控制信号抽象为 `X`：** 把时钟使能（*clock enable*）、复位（*reset*）或地址位设为 `X` 会导致 `X` 沿整个多路选择器树传播。STE 的实践准则是：让**控制信号**保持符号化或按情形固定，仅将未选中的**数据通路**抽象为 `X` [4]。

---

## 实验练习（第 26 周 — 第 1 部分）

1. 运行上述*双轨*仿真器，并将寄存器堆扩展为 4 个 8 位字，同时在输出端增加条件 `XOR` 运算 [4]。
2. 在符号层面证明：当选中地址 `[0, 1]` 时，即便寄存器 0、1 与 3 的全部 24 个比特均处于 `X` 状态，输出仍与寄存器 2 中的字完全一致 [4]。
3. 测试 `mux2(TernaryVal.unknown_x(), TernaryVal.const1(), TernaryVal.const1())`，检验其为何会遭遇 *X-pessimism*，并在 `mux2` 中实现一条归一化规则或将 `sel` 提升为布尔符号来解决它。

---

## 参考文献

* **[4]** John Harrison, *Formal Verification*（剑桥讲义 —— 符号仿真、三值代数 `{0, 1, X}` 与符号轨迹求值 *Symbolic Trajectory Evaluation*）。

---

## 导航

* **返回上级：** [关卡 13 目录](./README.md)
* **上一节：** [01 — 组合等价性验证（CEC）与 Miter 构造](./01-combinational-equivalence-and-miters.md)
* **下一节：** [03 — 时序等价性（SEC）与工具链边界](./03-sequential-equivalence-concepts.md)
