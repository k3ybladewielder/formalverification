# 04 — 通往软件验证的桥梁：从布尔等式到语义精化

[返回关卡 13 目录](./README.md) | [上一节：03 — 时序等价性（SEC）与工具链边界](./03-sequential-equivalence-concepts.md) | [下一关：关卡 14 — 翻译验证与经验证编译器（Alive2 与 CompCert） →](../stage-14/README.md)

---

当从数字硬件电路验证（CEC/SEC）跨越到软件编译器优化验证（例如 GCC、Clang/LLVM 或 `rustc`）时，人们很容易产生一个直觉上的诱惑：*“如果我把程序 $P_{\text{src}}$ 编译为优化后的版本 $P_{\text{tgt}}$，那只需用一个 miter 证明对所有输入都有 $P_{\text{tgt}} \Leftrightarrow P_{\text{src}}$ 不就行了吗？”*[4, 15]。

**绝对不行！** 如果验证器对以 `-O2` 编译的 C 代码或 LLVM IR 强行要求对称的布尔相等（$P_{\text{tgt}} \Leftrightarrow P_{\text{src}}$），现代编译器中几乎所有合法优化都会被误判为漏洞（*false positives*）[15, 16]！本模块将从零解释这一现象的根本原因——逐步剖析 `x * 2` 变为 `x << 1` 以及 `(x + 1) > x` 变为 `1` 的经典案例——并构建适用于软件验证的正确数学概念：**非对称语义精化（*asymmetric semantic refinement*，$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$）**[15, 16]。

---

## 核心概念与术语表

### 1. 编译器优化与可观测行为
* **窥孔优化（*Peephole Optimization*）：** 编译器检查中间表示（IR）中一小段连续指令窗口，并将其替换为更短或更快序列的局部优化——例如把 `x * 2` 替换为 `x << 1`（强度削减，*strength reduction*）、把 `x - x` 化简为 `0`，或者消除不可达代码[15, 16]。
* **中间表示（IR / SSA）：** 位于源代码（C、Rust）与机器汇编之间的编译器内部语言。在 **SSA（*Static Single Assignment*，静态单赋值）**形式下，每个虚拟变量仅在唯一一处被定义，从而极大简化了代数分析。
* **可观测行为（*Observable Behavior*）：** 与芯片上固定物理引脚不同，两个程序既不需要执行相同条数的指令，也不需要在栈上保存相同的中间值；它们只需在外部可见的维度保持一致：返回值、最终可观测内存状态、外部调用 / I/O、`volatile` 访问以及终止性与发散（不终止）[15]。

### 2. 未定义行为（UB）、非确定性与精化
* **未定义行为（*Undefined Behavior* — UB）：** 语言标准（C/C++ 或 LLVM IR）对执行结果**不作任何约束**的情形——例如除以零、越界访问或**有符号整数溢出（*signed integer overflow*）**[15, 16]。一旦源程序触发 UB，编译器就被完全授权假设这种情况永远不会发生，并生成任意行为[15, 16]。
* **非确定性（*Nondeterminism*）：** 源程序允许**不止一种**合法结果的情形（例如读取标记为 `undef` 的未初始化变量，或 `malloc` 返回的指针地址）[15, 16]。
* **语义精化（*Semantic Refinement*，$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$）：** 一种**非对称**关系，要求目标程序 $P_{\text{tgt}}$ 的每一种可能可观测行为都被源程序 $P_{\text{src}}$ 所允许[15, 16]。目标程序可以**缩小**非确定性选择范围，也可以**具体化**源程序中的 UB 情形，但**绝不能**凭空捏造源程序不允许的结果，也**绝不能**引入新的 UB[15, 16]。

---

## 1. 为何 `x * 2` $\rightsquigarrow$ `x << 1` 不是简单的布尔相等

每个程序员都学过：在二进制中把整数乘以 2 等价于将所有比特向左移动 1 位（`x << 1`）。那么为什么在 C 语言中验证这一替换，远比搭建一个 32 位布尔 *miter* 复杂得多？

考察 ISO C99/C11 标准下使用 32 位有符号 `int`（`INT_MIN = -2147483648`，`INT_MAX = 2147483647`）的两个 C 函数：

```c
int dobra_mul(int x) {
    return x * 2;
}

int dobra_shift(int x) {
    return x << 1;
}
```

分析输入 `x` 在**四个**不同区间内的行为：

| `x` 的区间（32 位有符号） | 示例 | C 中的 `x * 2` | C99/C11 中的 `x << 1` | 布尔等式（`BitVec`）vs. 真实 C 语义 |
| :--- | :--- | :--- | :--- | :--- |
| **安全正数**（$0 \le x \le 2^{30}-1$） | `x = 5` | `10`（良定义） | `10`（良定义） | 比特位与 C 语义完全一致 |
| **正溢出**（$x \ge 2^{30}$） | `x = INT_MAX` | **UB**（有符号溢出） | **UB**（有符号溢出） | 在 `BitVec(32)` 中两者均得 `-2`，但在 C 中编译器可假设其永不发生并自由优化！ |
| **安全负数**（$-2^{30} \le x < 0$） | **`x = -3`** | **`-6`（100% 良定义！）** | **C99/C11 中的 UB！**（对负数左移！） | **陷阱！** 在 `BitVec(32)` 中两者均得 `-6`，但在 C99/C11 语义下 `(-3) << 1` 引入了非法 UB！ |
| **负溢出**（$x < -2^{30}$） | `x = INT_MIN` | **UB** | **UB** | 在 `BitVec(32)` 中两者均得 `0`，但在 C 中均为 UB |

看出这种双重反差了吗？
1. 在 **C 语言层面方向**，如果不检查符号就将 `x * 2` 替换为 `x << 1`，会在 `x = -3` 时引入 UB（而 `x * 2` 在此处本来是完全良定义的）！
2. 在 **LLVM IR 层面方向**，按补码进行的位级左移是良定义的，编译器使用 **`nsw`**（*no signed wrap*，无有符号回绕）标志位来区分溢出语义。若源程序是 `mul nsw i32 %x, 2`，目标程序是 `shl i32 %x, 1`（不带 `nsw`），则目标程序在溢出情形下更有定义，从而**精化**了源程序；但如果源程序是 `mul i32 %x, 2`（模算术，无 `nsw`）而目标程序加上了 `shl nsw i32 %x, 1`，那么目标程序就在原本无错的地方引入了延迟错误！

### 第二个经典示例：`(x + 1) > x` $\rightsquigarrow$ `1`
再来看另一个 `-O2` 下的经典优化[15, 16]：

```c
// 源程序 P_src
int maior_que_si(int x) {
    return (x + 1) > x;
}

// Clang/GCC -O2 变换后的程序 P_tgt
int maior_que_si_opt(int x) {
    return 1;
}
```

如果我们像硬件 *miter* 那样检验**严格布尔相等**（$P_{\text{tgt}} \Leftrightarrow P_{\text{src}}$）[4]：
* 当 $x = \text{INT\_MAX}$（`0x7fffffff`）时：在补码模算术下，`INT_MAX + 1` 回绕为 `INT_MIN`（`0x80000000`）。于是 `(x + 1) > x` 的结果是 **`0`（`false`）**，而 $P_{\text{tgt}}$ 却返回 **`1`（`true`）**！
* 硬件 *miter* 会报出反例 $x = \text{INT\_MAX}$，从而拒绝 GCC/Clang 最基础的优化之一！

为什么 `return 1` 是正确的？因为在 $x = \text{INT\_MAX}$ 时，`int` 类型的 `x + 1` 触发了**有符号溢出（UB）**——而一旦 $P_{\text{src}}$ 触发 UB，编译器就可以返回 `1`[15, 16]。那么为什么反向变换（`return 1` $\rightsquigarrow$ `return (x + 1) > x`）是**非法的**？因为 `return 1` 在 `x = INT_MAX` 时本来是良定义的，反向替换引入了新的 UB！

**核心教训：** 硬件中的等价性是**对称的**（$P_n \Leftrightarrow P_0$）；编译器中的等价性是**非对称的**——即一种**精化（*refinement*）**关系[15, 16]：

$$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$$

---

## 2. 形式化语义精化（$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$）

记 $\llbracket P \rrbracket(\sigma)$ 为程序 $P$ 从初始状态 $\sigma$ 出发所有可能的可观测行为集合，其中包含一个特殊元素 $\text{UB}$，表示*“程序触发了未定义行为，因此任何结果均被允许”*[15, 16]：

$$P_{\text{tgt}} \sqsubseteq P_{\text{src}} \iff \forall \sigma: \quad \text{UB} \in \llbracket P_{\text{src}} \rrbracket(\sigma) \;\lor\; \Big( \text{UB} \notin \llbracket P_{\text{tgt}} \rrbracket(\sigma) \;\land\; \llbracket P_{\text{tgt}} \rrbracket(\sigma) \subseteq \llbracket P_{\text{src}} \rrbracket(\sigma) \Big)$$

> **如何用通俗语言阅读：** “优化后的程序 $P_{\text{tgt}}$ 精化源程序 $P_{\text{src}}$，当且仅当对于**每一个**可能输入 $\sigma$：**要么**源程序 $P_{\text{src}}$ 已经触发了 UB（此时编译器可以做任何事情），**要么**目标程序 $P_{\text{tgt}}$ **不**触发 UB，且 $P_{\text{tgt}}$ 的所有可能结果都包含在 $P_{\text{src}}$ 所允许的结果集合之中。”
> * **具体示例：** 在 `(x + 1) > x` 中，对 $\sigma = (x = 10)$，$P_{\text{src}}$ 无 UB 且返回 $\{1\}$，因此 $P_{\text{tgt}}$ 必须无 UB 地返回 $\{1\}$。对 $\sigma = (x = \text{INT\_MAX})$，$\text{UB} \in \llbracket P_{\text{src}} \rrbracket(\sigma)$，这使得即使 $P_{\text{tgt}}$ 返回 $\{1\}$，整个公式依然为真。

| $P_{\text{src}}(\sigma)$ 的状态 | $P_{\text{tgt}}(\sigma)$ 维持 $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ 的允许动作 | 示例 |
| :--- | :--- | :--- |
| **1. $P_{\text{src}}$ 触发 UB** | **任意行为：** 返回常量、中止或保留 UB | `(INT_MAX + 1) > INT_MAX` $\rightsquigarrow$ `1` |
| **2. $P_{\text{src}}$ 良定义且非确定** | 无 UB，且返回其**非空子集** | `add i32 undef, 0`（$\mathbb{Z}_{2^{32}}$）$\rightsquigarrow$ `0` |
| **3. $P_{\text{src}}$ 良定义且确定**（$v, M$） | 无 UB，返回**精确的** $v$ 与相同的内存 $M$ | `x * 2`（当 $x = 5$）$\rightsquigarrow$ `10` |

```mermaid
flowchart TD
    In["输入状态 Sigma"] --> CheckSrc{"P_src(Sigma) 是否触发 UB?"}
    CheckSrc -->|"是"| ValidUB["精化成立: P_tgt 可取任意值"]
    CheckSrc -->|"否（良定义）"| CheckTgtUB{"P_tgt(Sigma) 是否引入新的 UB?"}
    CheckTgtUB -->|"是"| FailUB["错误编译 (MISCOMPILATION): P_tgt 引入了非法 UB!"]
    CheckTgtUB -->|"否"| CheckVal{"P_tgt 的结果 / 内存是否包含于 P_src?"}
    CheckVal -->|"是"| ValidEq["精化成立: Ptgt <= Psrc"]
    CheckVal -->|"否"| FailVal["错误编译 (MISCOMPILATION): 返回值或内存状态出现分歧!"]
```

---

## 3. Python + Z3 可执行演示：对称相等 vs. 语义精化

为了在实践中直观看到为什么硬件对称 *miter* 会否决真实的编译器优化，下面这段脚本在 Z3 中用**两种**判据比对 `(x + 1) > x` vs. `1`（32 位有符号）：
1. **对称判据（硬件 *Miter*）：** 要求 `src_res == tgt_res` 恒成立 $\to$ 在 `x = 2147483647`（`INT_MAX`）处失败！
2. **非对称判据（带 UB 的精化）：** 要求 `Implies(Not(src_ub), And(Not(tgt_ub), src_res == tgt_res))` $\to$ 证明 `UNSAT`（合法！），并且还能拒绝反向变换（`1` $\rightsquigarrow$ `(x + 1) > x`）！

```python
from z3 import BitVec, BitVecVal, BoolVal, And, Not, Implies, If, Solver, unsat, sat

def check_compiler_equiv():
    x = BitVec("x", 32)
    INT_MAX = BitVecVal(0x7FFFFFFF, 32)
    one = BitVecVal(1, 32)

    # P_src: C 中的 (x + 1) > x（当 x == INT_MAX 时发生有符号溢出 -> UB!）
    src_ub = (x == INT_MAX)
    src_res = If(x + one > x, BitVecVal(1, 32), BitVecVal(0, 32))

    # P_tgt: return 1（永不触发 UB）
    tgt_ub = BoolVal(False)
    tgt_res = one

    # 1. 对称 Miter（硬件）：在 INT_MAX 处失败！
    s_sym = Solver()
    s_sym.add(src_res != tgt_res)
    res_sym = s_sym.check()
    print("1. 对称 Miter ((x+1)>x == 1):", res_sym, "| 反例:", s_sym.model() if res_sym == sat else "-")

    # 2. 语义精化 (P_tgt <= P_src)：合法！
    s_ref = Solver()
    refinement_ok = Implies(Not(src_ub), And(Not(tgt_ub), src_res == tgt_res))
    s_ref.add(Not(refinement_ok))
    print("2. 精化 (1 <= (x+1)>x):", "UNSAT (优化合法!)" if s_ref.check() == unsat else "SAT")

    # 3. 反向变换（在原本 return 1 处引入 (x+1)>x）：非法！
    s_inv = Solver()
    inverse_ok = Implies(Not(tgt_ub), And(Not(src_ub), tgt_res == src_res))
    s_inv.add(Not(inverse_ok))
    res_inv = s_inv.check()
    print("3. 反向 ((x+1)>x <= 1):", res_inv, "| 反例:", s_inv.model() if res_inv == sat else "-")

if __name__ == "__main__":
    check_compiler_equiv()
```

运行该脚本并观察精确的非对称性：`(x + 1) > x` $\rightsquigarrow$ `1` 方向返回 `UNSAT`（接受），而相反方向返回 `SAT` 并给出 `x = 2147483647`（因引入 UB 而被拒绝！）。

> **使用 `x * 2` vs. `x << 1` 的拓展实验：** 如果你用同样的脚本，把 `src_ub` 替换为 `x * 2` 的溢出条件（`Or(x > 0x3fffffff, x < -0x40000000)`），把 `tgt_ub` 替换为 C99 下 `x << 1` 的 UB 条件（`Or(x < 0, x > 0x3fffffff)`），Z3 会立刻返回 **`SAT` 并给出反例 `x = -1`**（`tgt_ub = True`，`src_ub = False`）——证明 C99 下的 `x << 1` 不能精化负数上的 `x * 2`！
>
> **那反过来呢（以 `x << 1` 为源、以 `x * 2` 为目标）？** 此时对于 `x = -1`，`src_ub` 在 C99 中已然为真，于是目标程序被允许返回 `-2`。由于对于所有不溢出的非负数两者结果相同，所以 `x * 2` 精化了 `x << 1`，但 `x << 1` **并不**精化 `x * 2`！这一组对比完美诠释了何为“非对称关系”。

### 第三个案例：解引用之后消除空指针检查
C 中另一个著名的 UB 效应发生在程序员写出如下代码时：
```c
int usa_ponteiro(int *p) {
    int v = *p;              // 第 1 行：若 p == NULL，此处已触发 UB！
    if (p == NULL) return 0; // 第 2 行：检查为时已晚！
    return v;
}
```
现代编译器会直接删掉整条第 2 行（`if (p == NULL) return 0;`）。为什么？因为一旦 `p == NULL`，第 1 行就已经触发了 **UB**（$\text{UB} \in \llbracket P_{\text{src}} \rrbracket(\text{NULL})$），于是编译器对 `p == NULL` 不负任何义务；而当 `p != NULL` 时，第 2 行本来就永远不会执行！这一行为只能在**非对称语义精化**框架下得到合法化验证[15, 16]。

---

## 4. 对比总表：硬件 vs. 软件

| 维度 | 硬件（CEC / STE / SEC）[4] | 编译器（CompCert / Alive2）[15, 16] |
| :--- | :--- | :--- |
| **数学关系** | 对称（$P_n \Leftrightarrow P_0$）或互模拟（$R$） | 非对称——**语义精化**（$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$） |
| **值域** | 比特 $\{0, 1\}$ 与三值抽象 $\{0, 1, X\}$ | 整数（`BitVec`）、指针、内存、`undef`、`poison`、UB |
| **不确定性的角色** | `X` 对被忽略的物理信号作过近似（单调） | `undef` / `poison` / UB 刻画编译器被允许的优化自由度 |
| **状态与内存** | 组合逻辑或有限同步触发器 | 栈、动态 *heap*、指针别名（*aliasing*） |
| **周期 / 控制流** | 按时钟周期展开 | 有界展开（Alive2 中的 *bounded*）或模拟证明（CompCert） |
| **自动验证引擎** | *Miter* $\to$ SAT / AIG *fraiging* | 精化公式 $\to$ `alive-tv` 中的 SMT（Z3） |

---

## 5. 从硬件过渡到软件时的常见陷阱

1. **仅将 C 整数建模为无 UB 的 `BitVec(32)`：** 忽略 UB 会让合法优化（`(x + 1) > x` $\rightsquigarrow$ `1`）看起来像 bug，同时却掩盖危险的错误编译（*miscompilations*），例如编译器将除法或指针解引用外提到 `if` 分支之外[15, 16]。
2. **把 `undef` 和 `poison` 当作 Kleene 的 `X`：** 在硬件中，`X` 始终是保守且单调的。而在 LLVM IR 中，`undef` 与 `poison` 具有各自独特的非确定性与延迟传播（直至可观测点才触发 UB）规则——弄清这些区别正是**关卡 14** 的核心[15, 16]。
3. **忽略内存、别名（*Aliasing*）与外部调用：** 与芯片上固定的导线不同，C 函数接收的指针 `int *p, int *q` 可能指向同一地址（*aliasing*）。重排 `*p = 1; return *q;` 的优化仅当能证明 `p` 与 `q` 永不重叠（或存在 `restrict` 限定）时才合法——这正是 CompCert 与 Alive2 的内存模型所验证的内容[15]。

---

## 关卡 13 收官交付物（第 26 周）

在进入 CompCert 与 Alive2 之前，完成关卡 13 的收官任务[4, 15]：
1. 撰写一份**对比技术分析报告**（1–2 页），对照以下三类实例：
   * 一个通过对称 *miter*（$P_n \Leftrightarrow P_0$）验证的组合电路实例，阐明 `UNSAT` 的作用[4]；
   * 一个采用三值抽象 `{0, 1, X}` 的实例，说明单调性与 *X-pessimism*[4]；
   * 一个软件实例（`x * 2` $\rightsquigarrow$ `x << 1` 或 `(x + 1) > x` $\rightsquigarrow$ `1`），论证为何精化关系 $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ 必须是非对称的且需显式建模 UB[15, 16]。
   * 附上一张总结表，归纳公式 $\text{UB} \in \llbracket P_{\text{src}} \rrbracket(\sigma) \lor (\dots)$ 何时接受或拒绝某项优化[15, 16]。

---

## 参考文献

* **[4]** John Harrison, *Formal Verification*（剑桥讲义 —— CEC、符号仿真与时序等价性）。
* **[15]** Nuno P. Lopes et al., *Alive2: Bounded Translation Validation for LLVM*（精化模型 $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$）。
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides*（UB、`undef`、`poison` 与错误编译）。

---

## 导航

* **返回上级：** [关卡 13 目录](./README.md)
* **上一节：** [03 — 时序等价性（SEC）与工具链边界](./03-sequential-equivalence-concepts.md)
* **下一关：** [关卡 14：翻译验证与经验证编译器（Alive2 与 CompCert） →](../stage-14/README.md)
