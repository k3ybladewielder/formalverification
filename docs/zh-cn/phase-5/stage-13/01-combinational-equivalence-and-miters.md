# 01 — 组合等价性验证（CEC）与 Miter 构造

[返回关卡 13 目录](./README.md) | [下一节：02 — 符号仿真与三值抽象 `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md)

---

想象一下，你在一份结构清晰、易于审计的描述中设计好了处理器的算术电路（我们称之为 $P_0$）。在把芯片流片制造为硅片之前，**逻辑综合（logic synthesis）**工具会自动将这个电路改写成一个截然不同的电子逻辑门网络（$P_n$）：它会合并项、应用代数定律、共享公共子表达式，并用更快的门替换较慢的门，以减少芯片面积、延迟与功耗 [4]。

一个关键问题随之而来：**我们如何百分之百确定 $P_n$ 计算出的函数与 $P_0$ 完全一致？** 对真实电路进行穷举暴力测试是不可能的：一个 64 位乘法器接收两个 64 位整数，即 $k = 128$ 根输入信号线，总计有 $2^{128} \approx 3.4 \times 10^{38}$ 种可能的输入组合——即使每秒测试一万亿组向量，宇宙毁灭时测试也远未结束 [4]。

**组合等价性验证（*Combinational Equivalence Checking* — CEC）**无需从零编写庞大的功能规约就能解决这一难题：只需利用一个名为 ***miter* 电路**的精巧结构技巧配合 SAT/SMT 求解器，将 $P_n$ 直接与原始版本 $P_0$ 进行比对即可 [4]。这一相同原理经过适当改造后，将在关卡 14 中用于验证软件编译器的优化正确性 [15]。

---

## 核心概念与术语表

### 1. 为什么直接比对两个版本可以省去编写完整规约
* **纵向验证（实现 vs. 规约）：** 要求人类用形式逻辑写出整个系统*应该*做什么（例如，“输出必须是所有输入按二进制补码的精确乘积，并遵守舍入与标志位规则”）。为整颗芯片或编译器编写此类规约代价极高且极易出错。
* **横向验证（等价性 $P_0$ vs. $P_n$）：** 我们不必从零形式化最终目标，而是取一个可读性高的参考版本 $P_0$，并证明优化后的版本 $P_n$ 具有完全相同的输入/输出行为 [4]。只要 $P_0$ 是正确的且 $P_n \Leftrightarrow P_0$ 成立，那么 $P_n$ 便自动继承 $P_0$ 的全部正确性。

### 2. 组合电路与布尔函数
* **组合电路（Combinational Circuit）：** **无记忆**的数字电路（不包含存储过去时钟周期数值的触发器或寄存器）。输出线上的值*完全且唯一地*取决于当前时刻输入线 $\vec{x} = (x_1, \dots, x_k) \in \{0, 1\}^k$ 上的信号值 [4]。
* **向量布尔函数（$P_0$ 与 $P_n$）：** 一个具有 $k$ 根输入线和 $m$ 根输出线的电路计算一个函数 $P_i : \{0, 1\}^k \to \{0, 1\}^m$，其中每一个输出比特 $j \in \{1, \dots, m\}$ 都是一个标量布尔函数 $f_j(\vec{x})$（属于 $P_0$）或 $g_j(\vec{x})$（属于 $P_n$）[4]。
* **等价重言式（$P_n \Leftrightarrow P_0$）：** 一种数学条件，要求对于*每一个*比特向量 $\vec{x} \in \{0, 1\}^k$ 以及*每一根*输出线 $j$，都满足 $f_j(\vec{x}) = g_j(\vec{x})$ [4]。

### 3. *Miter* 电路、UNSAT 与反例
* ***Miter* 电路（$M(\vec{x})$）：** 一种辅助电路，将**同一组输入** $\vec{x}$ 并行接入两个待比对电路 $P_0$ 和 $P_n$。每一对对应的输出线 $(f_j, g_j)$ 接入一个 **`XOR`** 门（$\oplus$，当且仅当两比特不相同时输出 `1`），随后所有 `XOR` 门的输出汇聚到一个全局 **`OR`** 门中 [4]。
* **将不可满足性（UNSAT）作为证明：** *Miter* 输出 `1` 当且仅当存在至少一组输入组合 $\vec{x}^*$ 使得 $P_0$ 与 $P_n$ 在至少一个输出比特上产生分歧。因此，证明两电路等价**完全等价于**证明方程 $M(\vec{x}) = 1$ 没有任何解（**UNSAT**）[4]。
* **具体反例：** 如果 SAT/SMT 求解器对 $M(\vec{x}) = 1$ 返回 **SAT**，它会给出导致分歧的具体 `0`/`1` 输入赋值 $\vec{x}^*$——这是一个可直接复现的测试用例，立刻暴露出缺陷所在 [4]。

### 4. 面向工业级电路的加速结构
* **Tseitin 编码：** 一种线性时间算法，为电路中的每根内部连线引入一个辅助布尔变量，从而将任意电路转换为合取范式（CNF），而不会引发子句数量的指数级爆炸（见关卡 1）[4, 25]。
* **AIG（*And-Inverter Graph*，与非图）：** 一种紧凑的有向无环图电路表示法，其中**所有节点都只是 2 输入 `AND` 门**，而有向边上可以附加一个取反圆点（`NOT`）。由于任意布尔函数均可仅由 `AND` 与 `NOT` 表达（根据 De Morgan 定律，$a \lor b = \neg(\neg a \land \neg b)$），AIG 将整个电路规范化为单一门类型，极大方便了结构共享与优化。
* ***Fraiging*（*Functionally Reduced AIG*，功能约简 AIG）：** 一种用于加速超大规模电路 *miter* 求解的混合技术。它交替执行：(1) 利用 CPU 64 位按位并行指令对数千组随机向量进行极速仿真，寻找行为看似相同的内部连线对 $(u \in P_0,\; v \in P_n)$；以及 (2) 发起局部微型 SAT 查询（$u \oplus v$）以证明 $u$ 和 $v$ 确实等价，然后将它们合并为单个节点（*cutpoint*，切点）。由此，在进入最终的全局 SAT 查询之前，整个 *miter* 已经大幅缩减。

---

## 1. 组合等价性的数学形式化

设 $P_0(\vec{x}) = (f_1(\vec{x}), \dots, f_m(\vec{x}))$ 与 $P_n(\vec{x}) = (g_1(\vec{x}), \dots, g_m(\vec{x}))$ 为两个具有 $k$ 个输入 $\vec{x} \in \{0, 1\}^k$ 和 $m$ 个输出的组合电路。我们需要证明：

$$\forall \vec{x} \in \{0, 1\}^k, \quad \bigwedge_{j=1}^{m} \Big( f_j(\vec{x}) \Leftrightarrow g_j(\vec{x}) \Big)$$

> **如何用通俗语言阅读公式：** “对于输入端所有可能的 `0` 和 `1` 组合 $\vec{x}$，$P_0$ 的第 1 个输出比特等于 $P_n$ 的第 1 个输出比特，**并且** $P_0$ 的第 2 个输出比特等于 $P_n$ 的第 2 个输出比特，**并且**依此类推直到第 $m$ 个比特。”
> * **具体示例：** 在一个 4 位加法器中（$m = 5$ 个输出：4 个和比特 + 1 个进位输出 *carry-out*），对于任何输入组合，这 5 根输出线都不能出现分歧。

由于 SAT 求解器寻找的是使公式为真的**一组**赋值（而不能直接检验“对所有 $\vec{x}$”），我们利用经典逻辑将问题反转：一个命题对**所有**情形都成立，当且仅当不存在**任何**使其为假的反例 [4]。依据 De Morgan 定律对上述公式取反——并注意到“相等”的否定（$\neg(a \Leftrightarrow b)$）正是“不同”逻辑门（$a \oplus b$，即 `XOR`）——我们便得到了 *miter* 电路公式 $M(\vec{x})$：

$$M(\vec{x}) \triangleq \neg \left( \bigwedge_{j=1}^{m} \big(f_j(\vec{x}) \Leftrightarrow g_j(\vec{x})\big) \right) \equiv \bigvee_{j=1}^{m} \big(f_j(\vec{x}) \oplus g_j(\vec{x})\big)$$

> **如何用通俗语言阅读公式：** “当 $P_0$ 的输出 1 与 $P_n$ 的输出 1 不相等，**或者**输出 2 不相等，**或者**……**或者**输出 $m$ 不相等时，*miter* $M(\vec{x})$ 的值为 `1`。如果求解器证明 $M(\vec{x}) = 1$ 为 **UNSAT**（不可能成立），则 $P_0$ 与 $P_n$ 100% 等价。”
> * **具体示例：** 如果 $P_0$ 的第 3 位输出 `1` 而 $P_n$ 的第 3 位输出 `0`，则 $f_3 \oplus g_3 = 1 \oplus 0 = 1$，从而全局 `OR` 门输出 $M(\vec{x}) = 1$（SAT）。

```mermaid
flowchart LR
    X["主输入 x = (x1, ..., xk)"] --> P0["参考电路 P0"]
    X --> Pn["优化后电路 Pn"]
    P0 -->|"f1(x)"| XOR1["XOR 1"]
    Pn -->|"g1(x)"| XOR1
    P0 -->|"fm(x)"| XORm["XOR m"]
    Pn -->|"gm(x)"| XORm
    XOR1 --> OR["全局 OR 门"]
    XORm --> OR
    OR -->|"M(x)"| SAT["SAT / SMT 求解器"]
    SAT -->|"UNSAT"| OK["证明成立: 对所有 x 均有 Pn <=> P0"]
    SAT -->|"SAT (模型 x*)"| Bug["反例 x*: P0(x*) != Pn(x*)"]
```

---

## 2. 手工分步演算示例：严格等价 vs. 微妙缺陷

在进入 8 位加法器之前，我们先完全手工为一个两输入 $(a, b) \in \{0, 1\}^2$、单输出（$m = 1$）的电路构造 *miter*。

### 情形 A：两个等价表达式（De Morgan 定律）
假设原始电路是一个 `NAND` 门：
$$P_0(a, b) = \neg (a \land b)$$
综合工具将其替换为输入端加反相器后接一个 `OR` 门：
$$P_n(a, b) = (\neg a) \lor (\neg b)$$

构造 *miter*：
$$M(a, b) = P_0(a, b) \oplus P_n(a, b) = \big(\neg(a \land b)\big) \oplus \big(\neg a \lor \neg b\big)$$

逐行计算真值表：

| $a$ | $b$ | $P_0 = \neg(a \land b)$ | $P_n = \neg a \lor \neg b$ | $M(a, b) = P_0 \oplus P_n$ |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `1` | `1` | **`0`** |
| `0` | `1` | `1` | `1` | **`0`** |
| `1` | `0` | `1` | `1` | **`0`** |
| `1` | `1` | `0` | `0` | **`0`** |

由于最后一列恒为 `0`，约束 $M(a, b) = 1$ 永远无法被满足（**UNSAT**）。由此，$P_n \Leftrightarrow P_0$ 对所有输入均得证。

### 情形 B：微妙缺陷（误将 `OR` 写为 `AND`）
现在假设某位工程师（或存在缺陷的优化 Pass）在应用 De Morgan 定律时忘记翻转连接词，写成了：
$$P_{\text{bug}}(a, b) = (\neg a) \land (\neg b)$$

构造新的 *miter* $M_{\text{bug}}(a, b) = P_0(a, b) \oplus P_{\text{bug}}(a, b)$：

| $a$ | $b$ | $P_0 = \neg(a \land b)$ | $P_{\text{bug}} = \neg a \land \neg b$ | $M_{\text{bug}}(a, b) = P_0 \oplus P_{\text{bug}}$ |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `1` | `1` | `0` |
| **`0`** | **`1`** | **`1`** | **`0`** | **`1` (SAT!)** |
| **`1`** | **`0`** | **`1`** | **`0`** | **`1` (SAT!)** |
| `1` | `1` | `0` | `0` | `0` |

请注意，在 $50\%$ 的随机测试中——正好在两个边界情况 `(0, 0)` 与 `(1, 1)` 上——有缺陷的电路依然能通过测试！然而，只要要求 SAT 求解器满足 $M_{\text{bug}}(a, b) = 1$，它就会立刻返回**反例向量** $(a = 0,\; b = 1)$，此时 $P_0(0, 1) = 1$ 而 $P_{\text{bug}}(0, 1) = 0$。

---

## 3. 如何实现大规模扩展：Tseitin、AIG 与 *Fraiging*

在工业界，一个电路动辄包含数万个逻辑门。如果直接应用分配律（$A \lor (B \land C) = (A \lor B) \land (A \lor C)$）将 $M(\vec{x})$ 转换为 CNF，公式规模将呈指数级膨胀。正如我们在关卡 1 所见，**Tseitin 变换**通过为每个内部连线引入一个新变量 $w$，以线性规模解决了这一问题 [4, 25]：
* 对于逻辑门 $w = \text{AND}(a, b)$，仅生成 3 个短子句：
  $$(\neg w \lor a) \land (\neg w \lor b) \land (w \lor \neg a \lor \neg b)$$
* 对于 *miter* 中的每个比较器 $d_j = f_j \oplus g_j$，生成 4 个子句：
  $$(\neg d_j \lor \neg f_j \lor \neg g_j) \land (\neg d_j \lor f_j \lor g_j) \land (d_j \lor \neg f_j \lor g_j) \land (d_j \lor f_j \lor \neg g_j)$$
* 最后添加差异单位子句 $(d_1 \lor d_2 \lor \dots \lor d_m)$。

### 为什么 AIG 与 *Fraiging* 能加速证明
即便采用了线性规模的 Tseitin 编码，若仅在最终输出端比对两个极大型电路，SAT 求解器依然可能在冗长的逻辑路径中迷失。***Fraiging***（*Functionally Reduced AIG*）算法采用分而治之的策略：
1. 将 $P_0$ 与 $P_n$ 统一转换为 **AIG** 图（仅含 `AND` 门与反相边）。
2. 利用 CPU 的 64 位字长并行执行数千次高速仿真，筛选出 64 位仿真签名完全一致的内部节点对 $(u \in P_0,\; v \in P_n)$。
3. 对 $u \oplus v$ 运行增量式微型 SAT 查询。一旦返回 `UNSAT`，就将 $u$ 与 $v$ 合并为同一个内部节点（*cutpoint*），从而大幅简化其上游剩余的 *miter* 结构。

---

## 4. Python + Z3 实战示例：*波纹进位加法器* vs. *超前进位加法器*

下面给出一段完整可执行的 Python + `z3-solver` 程序，用于比对两种经典的 $n$ 位加法器架构：
* **$P_0$（*Ripple-Carry Adder*，波纹进位加法器）：** 逐位计算和比特 $s_i = a_i \oplus b_i \oplus c_i$ 并将进位依次传递给下一位——结构简洁紧凑，但在硬件中速度较慢，因为第 7 位必须等待进位逐级穿过第 $0 \to 1 \to \dots \to 6$ 位。
* **$P_n$（*Carry-Lookahead Adder*，超前进位加法器）：** 利用局部*进位生成信号（Generate）* $G_i = a_i \land b_i$（“该位独立产生进位”）与*进位传递信号（Propagate）* $P_i = a_i \oplus b_i$（“该位透传来自前一位的进位”）并行计算所有进位——在硅片上运行速度快得多，但布尔逻辑也更加复杂交错。

```python
from z3 import Bool, Bools, And, Or, Xor, Solver, unsat, sat


def ripple_carry_adder(a_bits, b_bits, cin):
    """P0: N 位波纹进位加法器（简洁的顺序参考实现）。"""
    n = len(a_bits)
    s_bits = []
    c = cin
    for i in range(n):
        p_i = Xor(a_bits[i], b_bits[i])
        g_i = And(a_bits[i], b_bits[i])
        s_i = Xor(p_i, c)
        c_next = Or(g_i, And(c, p_i))
        s_bits.append(s_i)
        c = c_next
    return s_bits, c


def carry_lookahead_adder(a_bits, b_bits, cin, inject_bug=False):
    """Pn: N 位超前进位加法器（并行计算所有进位）。"""
    n = len(a_bits)
    g = [And(a_bits[i], b_bits[i]) for i in range(n)]
    p = [Xor(a_bits[i], b_bits[i]) for i in range(n)]

    carries = [cin]
    for i in range(n):
        # c_{i+1} = g_i OR (p_i AND g_{i-1}) OR ... OR (p_i AND ... AND p_0 AND cin)
        terms = [g[i]]
        prefix_p = p[i]
        for j in range(i - 1, -1, -1):
            terms.append(And(prefix_p, g[j]))
            prefix_p = And(prefix_p, p[j])
        terms.append(And(prefix_p, cin))
        c_next = Or(*terms)
        if inject_bug and i == 4:
            # 微妙缺陷：在第 4 位进位计算中误将正确的组合替换成 And
            c_next = And(g[i], prefix_p)
        carries.append(c_next)

    s_bits = [Xor(p[i], carries[i]) for i in range(n)]
    return s_bits, carries[n]


def build_miter_and_check(n=8, inject_bug=False):
    a = Bools(" ".join(f"a{i}" for i in range(n)))
    b = Bools(" ".join(f"b{i}" for i in range(n)))
    cin = Bool("cin")

    s0, cout0 = ripple_carry_adder(a, b, cin)
    sn, coutn = carry_lookahead_adder(a, b, cin, inject_bug=inject_bug)

    # Miter M(x) = OR_{i=0..n-1} (s0[i] XOR sn[i]) OR (cout0 XOR coutn)
    diffs = [Xor(s0[i], sn[i]) for i in range(n)] + [Xor(cout0, coutn)]
    miter = Or(*diffs)

    solver = Solver()
    solver.add(miter)

    res = solver.check()
    if res == unsat:
        print(f"[UNSAT] 等价性已证明（{n} 位）：Pn <=> P0 对全部 2^{2*n+1} 种输入成立。")
    elif res == sat:
        m = solver.model()
        a_val = sum((1 << i) for i in range(n) if bool(m.evaluate(a[i], model_completion=True)))
        b_val = sum((1 << i) for i in range(n) if bool(m.evaluate(b[i], model_completion=True)))
        cin_val = 1 if bool(m.evaluate(cin, model_completion=True)) else 0
        soma_p0 = a_val + b_val + cin_val
        sn_val = sum((1 << i) for i in range(n) if bool(m.evaluate(sn[i], model_completion=True)))
        coutn_val = 1 if bool(m.evaluate(coutn, model_completion=True)) else 0
        soma_pn = sn_val + (coutn_val << n)
        print(
            f"[SAT] 检测到分歧！反例：a={a_val}, b={b_val}, cin={cin_val} "
            f"| P0={soma_p0} vs Pn={soma_pn}"
        )


if __name__ == "__main__":
    build_miter_and_check(n=8, inject_bug=False)
    build_miter_and_check(n=8, inject_bug=True)
```

运行 `python3 miter_adders.py` 时：
* 无缺陷情形下（`inject_bug=False`），Z3 会在几毫秒内确认 *miter* 为 `unsat`，证明 $P_n \Leftrightarrow P_0$ 对全部 $2^{17} = 131,072$ 种组合成立（且可轻松扩展到 16 或 32 位）。
* 第 4 位存在缺陷时（`inject_bug=True`），Z3 返回 `sat` 并立刻打印出具体的三元组 `(a, b, cin)` 及两者分歧的输出结果 `P0` vs. `Pn`。

---

## 5. CEC 中的常见陷阱

1. **引脚映射错误（*Pin Mapping*）：** 如果 $P_0$ 与 $P_n$ 的输入/输出名称、位序（LSB vs. MSB）或极性（高有效 vs. 低有效）不一致，*miter* 将报告虚假反例——或者更糟，参数上的双重反转可能会掩盖真实存在的错误。
2. **未加约束的外部无关输入（*Don't Care*）：** 综合优化常常依赖环境约束（例如 `one-hot` 独热选择信号，要求 4 个比特中每次仅有 1 个为 `1`）。若未显式向 *miter* 添加该前提（`solver.add(env_assumption)`），SAT 求解器就会找到一个数学上满足 *miter*、但在物理系统中不可能发生的反例。
3. **缺少切点（*Cutpoints*）的大型乘法器：** 加法器与控制逻辑可在数毫秒内通过 SAT + Tseitin 求解。但结构迥异的 64 位整数乘法器（例如 Wallace Tree vs. Booth）若缺乏 *fraiging* 或层次化分解，会使纯 CDCL 求解产生指数爆炸——此时需要借助 $\mathbb{Z}_{2^n}$ 上的多项式代数方法（Gröbner 基）或分模块验证。

---

## 实验练习（第 25 周）

遵循第 25 周执行计划 [4]：
1. **构建 *Miter*：** 运行并扩展上述 Python + `z3-solver` 脚本，使其能够接受任意布尔表达式，或者通过 Tseitin 编码将 *miter* 导出为 DIMACS CNF 格式交由 **CaDiCaL** 求解器运行 [4, 25]。
2. **证明与反例：** 确认正确版*超前进位加法器*的 `UNSAT` 证明（$P_n \Leftrightarrow P_0$），并引入另一处微妙缺陷（例如在生成 $p_i$ 时将 `Xor` 替换为 `Or`，或在最后一项遗漏 `cin`），记录 SAT 找到的反例 [4]。
3. **规模扩展实验：** 测量 $n = 8, 16, 32, 64$ 位时的运行时间，对比 Z3 中逐位布尔建模（`Bool`）与位向量理论（`BitVec(n)`）的性能差异。

---

## 参考文献

* **[4]** John Harrison, *Formal Verification*（剑桥讲义 —— 组合等价性、Miter 构造与符号仿真）。
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis*（Tseitin 变换与 SAT/SMT 求解器）。

---

## 导航

* **返回上级：** [关卡 13 目录](./README.md)
* **下一节：** [02 — 符号仿真与三值抽象 `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md)
