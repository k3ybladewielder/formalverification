# 02 — LLVM IR 语义：UB、`undef`、`poison` 与精化

[返回关卡 14 目录](./README.md) | [上一节：01 — 经验证编译：CompCert 与 CertiCoq 架构](./01-certified-compilers-compcert-certicoq.md) | [下一节：03 — Alive2：有界翻译验证实战](./03-alive2-bounded-translation-validation.md)

---

如果去问一位现代编译器（如 LLVM）的开发者，它最难排查的漏洞（*miscompilations*）从何而来，答案很少是简单的算术加减写错了。绝大多数漏洞都源自 **LLVM IR** 中三大机制之间微妙的相互作用：**立即未定义行为（立即 UB）**、非确定性值（**`undef`**）以及延迟错误值（**`poison`**）[15, 16, 52]。

一条在纸面上看起来显而易见的代数改写——例如把 `select c, a, false` 换成 `and c, a`，或把 `2 * x` 换成 `x + x`——如果破坏了 `undef` 与 `poison` 精确的传播规则，在数学上就可能是**完全非法的**[15, 16]。本模块从零剖析 **SSA 形式的 LLVM IR**，并逐行构建 **Alive2** 用来捕获这类缺陷的完整语义模型[15, 16, 52]。

---

## 核心概念与术语表

### 1. LLVM IR 与 SSA 基础
* **LLVM IR（*Intermediate Representation*，中间表示）：** LLVM 生态（编译 C/C++ 的 Clang、编译 Rust 的 `rustc`、Swift、Zig）共同使用的带类型中间语言。它介于高级语言与机器汇编之间，就像一种“拥有无穷多个虚拟寄存器的可移植汇编语言”。
* **SSA 形式（*Static Single Assignment*，静态单赋值）：** LLVM IR 的核心结构特性，要求**程序文本中的每一个虚拟寄存器（`%x`、`%r`、`%tmp`）在且仅在唯一一条指令中被赋值**。我们绝不会写 `%x = %x + 1`，而是写 `%x1 = add i32 %x0, 1`。当 `if/else` 的两条路径汇合时，一条名为 **`phi`** 的特殊指令会根据控制流来源块选择对应的寄存器。
* **整数类型（`i1`、`i32`、`i64`）：** `i1` 表示 1 比特布尔值（`true`/`1` 或 `false`/`0`）；`i32` 表示 32 位补码机器字（类型本身不区分有符号或无符号——决定符号语义的是指令本身，例如有符号除法 `sdiv` vs. 无符号除法 `udiv`）。

### 2. LLVM IR 中的三级未定义性 + `freeze`
* **立即 UB（*Immediate Undefined Behavior*）：** 一旦执行便立即取消对整个程序其余部分任何约束的行为（例如除以零 `sdiv i32 %x, 0`、读写空指针/非法指针，或以 `poison` 为条件跳转 `br i1 poison, ...`）[15, 16]。只要 $P_{\text{src}}$ 到达了立即 UB，任意 $P_{\text{tgt}}$ 都合法[15, 16]。
* **`undef`（独立非确定值）：** 建模该类型下的一组任意比特（例如栈上尚未初始化的局部变量的未知内容）。**致命陷阱：** 同一个 `undef` 寄存器或常量在**每一次独立读取时都可能返回不同的数值**！[15, 16]
* **`poison`（延迟错误值）：** 当一条指令违反了某项优化标志（如 `nsw`、`nuw`、`exact` 或移位量 $\ge$ 位宽）但**尚未触发立即 UB** 时产生的特殊值[15, 16]。`poison` 不会当场让程序崩溃，而是安静地待在虚拟寄存器中，沿着算术/逻辑运算**向后传播**，直到抵达某个可观测操作（如 `br`、除法或访存），在那一刻才引爆为**立即 UB**[15, 16]。
* **`freeze %x`（值冻结指令）：** LLVM 专门引入用于驯服 `undef` 与 `poison` 的指令。若 `%x` 是普通整数 `5`，`freeze %x` 返回 `5`；若 `%x` 是 `poison` 或 `undef`，`freeze %x` 会选取**某一个任意但确定的具体值**（例如 `42`）并将其**锁定**供该寄存器后续所有读取使用，从而消除 `poison` 并杜绝同一变量多次读取不一致的问题[15, 16]。
* **`nsw`、`nuw`、`exact` 标志：**
  * `nsw`（*No Signed Wrap*）：承诺运算不发生有符号溢出；若溢出，结果变为 **`poison`**。
  * `nuw`（*No Unsigned Wrap*）：承诺运算不发生无符号溢出；若溢出，结果变为 **`poison`**。
  * `exact`：用于除法（`sdiv exact`）或右移（`lshr exact`），承诺余数为零或被移出的比特全为零；若违背，结果变为 **`poison`**。

---

## 1. 逐行拆解：立即 UB vs. `undef` vs. `poison` vs. `freeze`

为了彻底不再混淆这四个概念，请逐行分析下面四个带注释的示例。

### 示例 1：为什么 `poison` 不直接触发立即 UB（投机执行 / LICM 案例）
考察下面这段位于循环或条件分支内的 C 代码：

```c
int exemplo_licm(int cond, int x) {
    int y = 0;
    if (cond) {
        y = x + 1; // 在 C 中，仅当 cond != 0 时有符号溢出才是 UB
    }
    return cond ? y : 0;
}
```

下面是编译器应用**投机代码外提（*LICM / Hoisting*）**优化后生成的 LLVM IR——它将 `add nsw` 加法提到了分支跳转 `br` *之前*[16]：

```llvm
define i32 @exemplo_spec(i1 %cond, i32 %x) {
entry:
  %inc = add nsw i32 %x, 1               ; 第 1 行：无条件执行！若 x = INT_MAX，%inc = poison（并非 UB！）
  br i1 %cond, label %then, label %else  ; 第 2 行：检查 %cond（不依赖 %inc）
then:
  ret i32 %inc                           ; 第 3 行：若 %cond = true，使用 %inc（此时在源程序中 x 也不可能是 INT_MAX）
else:
  ret i32 0                              ; 第 4 行：若 %cond = false，%inc 被丢弃！完全无 UB！
}
```

逐步追踪两组可能输入：
* **输入 1（`%cond = true`, `%x = 10`）：** 第 1 行算出 `%inc = 11`；第 2 行跳往 `%then`；第 3 行返回 `11`。一切良定义。
* **输入 2（`%cond = false`, `%x = INT_MAX`）：** 在原始 C 代码中，`if (cond)` 为假，因此 `x + 1` 从未执行（**零 UB！**）。在优化后的 LLVM IR 中，第 1 行*在 `if` 之前执行*并带着 `nsw` 计算了 `INT_MAX + 1`。如果 `add nsw` 直接触发**立即 UB**，这项优化就会在原本无错的地方凭空制造 UB！正因为 `add nsw` 只产生 **`poison`**（静默停留在 `%inc` 中的延迟错误），第 2 行得以跳往 `%else`，第 4 行返回 `0`，`poison` 在从未触及 `br`、`sdiv`、`store` 或 `ret` 的情况下安全消亡[15, 16]！

### 示例 2：多次读取 `undef` 的危险（`2 * x` vs. `x + x` 与 `x ^ x` vs. `0`）
看以下两个 LLVM IR 函数[15, 16]：

```llvm
; P_src: 将 %x 乘以 2
define i32 @mul2(i32 %x) {
  %r = mul i32 %x, 2               ; 仅读取 %x 一次并乘 2 -> 结果永远是偶数！
  ret i32 %r
}

; P_tgt: 试图把乘法“优化”成自加
define i32 @add_self(i32 %x) {
  %r = add i32 %x, %x              ; 读取了 %x 两次！
  ret i32 %r
}
```

对任意普通整数（`%x = 5`），两者都返回 `10`。现在传入 **`%x = undef`**：
* 在 `@mul2(undef)` 中：`undef` 仅被读取一次（比如取到 `3`），于是 `3 * 2 = 6`。**所有可能结果必定都是偶数！**
* 在 `@add_self(undef)` 中：由于每次使用 `undef` 都是独立的，第一次读取 `%x` 可能拿到 `1`，而第二次读取 `%x` 可能拿到 `2`！结果：`1 + 2 = 3`（**奇数！**）。
* 因为 `@add_self(undef)` 可能返回 `3`，而 `@mul2(undef)` 绝无可能返回 `3`，所以 **`@add_self` 不能精化 `@mul2`**！（反之，`add %x, %x` $\rightsquigarrow$ `mul %x, 2` **则是合法的**，因为 $\{\text{偶数}\} \subseteq \mathbb{Z}_{2^{32}}$！）
* **同样的道理也适用于 `xor i32 %x, %x` $\rightsquigarrow$ `0` 与其逆变换：** 若 `@src` 返回 `0` 而 `@tgt` 计算 `xor i32 %x, %x`，当 `%x = undef` 时，第一次读取可能得 `0x00000001`、第二次得 `0x00000002`，最终返回 `3` 而非 `0`！
* **如何用 `freeze` 修复？** 只要写成 `%xf = freeze i32 %x; %r = add i32 %xf, %xf`，`freeze` 会在两次读取前把 `%xf` 锁定为同一个具体数值，从而保证结果恒为偶数（且 `xor %xf, %xf` 恒为 `0`）！

### 示例 3：`poison` 传播直至触发 UB vs. `select`（以及 `freeze` 如何挽救）
比较下面几条操作 `i1` 布尔值的 LLVM IR 指令：

```llvm
; P_src: 使用 select（不会从未被选中的分支传播 poison）
define i1 @usa_select(i1 %c, i1 %a) {
  %r = select i1 %c, i1 %a, i1 false  ; 第 1 行：若 %c = false 且 %a = poison，返回干净的 false！
  ret i1 %r                           ; 第 2 行：返回 false
}

; P_tgt_bug: 试图化简为按位 AND
define i1 @usa_and(i1 %c, i1 %a) {
  %r = and i1 %c, %a                  ; 第 1 行：若 %c = false 且 %a = poison，返回 POISON！
  ret i1 %r                           ; 第 2 行：返回 poison（比源程序更“毒”！）
}

; P_tgt_ok: 在 AND 之前先冻结 %a
define i1 @usa_and_freeze(i1 %c, i1 %a) {
  %af = freeze i1 %a                  ; 第 1 行：若 %a = poison，将其锁定为某个固定比特（0 或 1）
  %r = and i1 %c, %af                 ; 第 2 行：and false, (0 或 1) 恒等于 false！
  ret i1 %r                           ; 第 3 行：返回 false（100% 等价！）
}
```

现在设想调用方在拿到返回值后紧接着执行 `br i1 %r, label %A, label %B`：
* 对于 `@usa_select(false, poison)`：`%r` 为 `false`，程序干净地跳转至 `%B`。
* 对于 `@usa_and(false, poison)`：`%r` 为 **`poison`**，于是 `br i1 poison` 立即引爆为 **立即 UB**[15, 16]！
* 对于 `@usa_and_freeze(false, poison)`：`freeze` 阻断了 `poison` 穿过 `and`，保证返回 `false` 并维持精化关系 $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$！

### 示例 4：实践中 `undef` 与 `poison` 的本质区别
假设我们想把 `select i1 %c, i32 %x, i32 undef` 优化为 `%x`（即*“如果在 `false` 分支上值原本是未定义的，我能不能干脆直接永远返回 `%x`？”*）：
* 如果 `%x` 是 `5` 且 `%c = false`，`undef` 原本就可以选出 `5`——看起来似乎没问题！
* 但如果 `%x = poison` 且 `%c = false` 呢？此时 `select false, poison, undef` 返回的是 **`undef`**，而直接返回 `%x` 返回的却是 **`poison`**！由于 `poison` 比 `undef` *更加未定义*，**`poison` 不能精化 `undef`**！正是这类微妙缺陷促使 LLVM 社区耗时多年逐步将 `undef` 迁移至 `poison` + `freeze`[15, 16]。

---

## 2. `poison` 传播流程图与完整精化规则表

```mermaid
flowchart TD
    Op["违反标志（例如 add nsw INT_MAX, 1）"] -->|"生成"| Poison["poison 值"]
    Poison -->|"算术 / 位运算 / icmp (add, and, xor)"| Prop["向输出传播 poison"]
    Poison -->|"select cond, a, b 指令"| Sel{"poison 位于何处?"}
    Sel -->|"cond = poison"| Prop
    Sel -->|"cond = true, b = poison"| Clean["返回 a（不会传播 b 的 poison！）"]
    Poison -->|"freeze %x 指令"| Frozen["冻结为任意具体比特（不含 poison）"]
    Poison -->|"可观测点（br、除以 0/poison、poison 指针访存）"| UB["触发立即 UB"]
```

下表总结了 Alive2 形式化模型中的值与指令精化规则[15, 16, 52]：

| $P_{\text{src}}$ 中的值 / 情形 | $P_{\text{tgt}}$ 中合法的取值（满足 $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$） | 原因 |
| :--- | :--- | :--- |
| $v_{\text{src}} = \text{立即 UB}$ | **任意行为**（具体值、`undef`、`poison` 或 UB） | 源程序出现 UB 赋予编译器完全自由 |
| $v_{\text{src}} = \text{poison}$ | **不引入新 UB 的任意值**（任意整数、`undef` 或 `poison`） | `poison` 是值未定义性的顶元素 |
| $v_{\text{src}} = \text{undef}$ | 任意具体整数（如 `0`、`42`）或 `undef`（**不能**是 `poison`！） | `poison` 比 `undef` 更未定义，故不能精化 `undef` |
| $v_{\text{src}} = 7$（具体值） | **必须精确等于 `7`**（且无新 UB） | 确定值要求比特级精确相等 |
| `add nsw` $\rightsquigarrow$ `add` | **合法！** | 移除了一处生成 `poison` 的可能，使目标程序更有定义 |
| `add` $\rightsquigarrow$ `add nsw` | **非法！**（除非已证明无溢出） | 在原本良定义的模加法中引入了 `poison` |
| `select c, a, false` $\rightsquigarrow$ `and c, a` | **非法！** | 当 `c = false` 且 `a = poison` 时，`select` 得 `false`，而 `and` 得 `poison` |
| `select c, a, false` $\rightsquigarrow$ `and c, (freeze a)` | **合法！** | `freeze` 阻断了 `poison` 泄漏 |

---

## 3. Alive2 在 Z3 中的精化公式

在 Alive2 的 SMT 引擎中[15, 52]，每一个 $w$ 位整数值都被编码为一个二元组 `(val, np)`：
* `val`：长度为 $w$ 的位向量 `BitVec(w)`（例如 32 位）；
* `np`：一个布尔变量（*not poison*），当值为良定义时为 `true`，当值为 `poison` 时为 `false`。

此外，每个函数还维护一个布尔条件 `src_ub` 与 `tgt_ub`，表示执行流是否抵达了任何**立即 UB** 指令。Alive2 向 Z3 询问：对于**所有**输入 $\vec{x}$、初始内存 $M$ 与非确定性选择，以下条件是否恒成立[15, 52]：

$$\neg \text{src\_ub} \implies \Big( \neg \text{tgt\_ub} \;\land\; \text{mem\_eq}(M_{\text{src}}, M_{\text{tgt}}) \;\land\; \big(\text{src\_np} \implies (\text{tgt\_np} \land \text{src\_val} = \text{tgt\_val})\big) \Big)$$

> **如何用通俗语言阅读：** “如果源函数**没有**触发立即 UB（$\neg \text{src\_ub}$），那么：(1) 目标函数**也不得**触发立即 UB（$\neg \text{tgt\_ub}$），**并且** (2) 两者的最终可观测内存必须完全一致，**并且** (3) 如果源函数的返回值**不是** `poison`（$\text{src\_np}$），那么目标函数的返回值**也不能**是 `poison`（$\text{tgt\_np}$），且两者的比特值必须相等（$\text{src\_val} = \text{tgt\_val}$）。”
> * **具体示例：** 在 `@usa_select` vs. `@usa_and` 中取 `%c = false, %a = poison`：此时 $\text{src\_ub} = \text{false}$，$\text{src\_np} = \text{true}$（因为 `select` 返回 `false`），但 $\text{tgt\_np} = \text{false}$（因为 `and` 返回 `poison`）！蕴含式失效，Z3 立即揪出错误编译！

### Python + Z3 原型：Alive2 的 `(val, np)` 编码
为了让上述公式触手可及，下面这个小型脚本在 Z3 中实现了 1 比特 `(val, np)` 值编码，精准复现了 `select` $\rightsquigarrow$ `and` 缺陷的捕获以及通过 `freeze` 完成的修复：

```python
from z3 import Bool, And, Or, Not, Implies, If, Solver, unsat, sat

def verify_select_to_and(use_freeze=False):
    # 输入 %c 与 %a 表示为 1 比特的 (val, np) 对 + 用于 freeze 的自由比特
    c_val, c_np = Bool("c_val"), Bool("c_np")
    a_val, a_np = Bool("a_val"), Bool("a_np")
    freeze_choice = Bool("freeze_choice")

    # P_src: select i1 %c, i1 %a, false
    # 若 %c 为 poison (not c_np)，结果为 poison；若 c_val=True 则复制 a；否则为 (False, True)
    src_np = And(c_np, If(c_val, a_np, True))
    src_val = If(c_val, a_val, False)

    # P_tgt: and i1 %c, (%a 或 freeze(%a))
    if use_freeze:
        eff_a_val = If(a_np, a_val, freeze_choice)
        eff_a_np = True
    else:
        eff_a_val, eff_a_np = a_val, a_np

    # 在 LLVM IR 中，and 会从任意操作数传播 poison！
    tgt_np = And(c_np, eff_a_np)
    tgt_val = And(c_val, eff_a_val)

    # 精化条件：若 src 不是 poison，则 tgt 也不能是 poison 且比特值必须相等
    ref_ok = Implies(src_np, And(tgt_np, src_val == tgt_val))

    s = Solver()
    s.add(Not(ref_ok))
    res = s.check()
    print(f"use_freeze={use_freeze}:", "UNSAT (合法!)" if res == unsat else f"SAT (缺陷!): {s.model()}")

if __name__ == "__main__":
    verify_select_to_and(use_freeze=False)
    verify_select_to_and(use_freeze=True)
```

---

## 4. 阅读 LLVM IR 时的常见陷阱

1. **误以为无标志的 `add` 会有溢出 UB：** 与 C 语言不同，LLVM IR 中**不带** `nsw`/`nuw` 的 `add i32 %a, %b` 永远是模算术（在 $2^{32}$ 上静默回绕，既不产生 `poison` 也不产生 UB）。只有 `nsw`/`nuw` 才会生成 `poison`；而无标志的 `sdiv` 在除数为 `0` 或发生 `INT_MIN / -1` 时就已经直接触发**立即 UB**[15, 16]。
2. **忘记 `ret poison` 本身不触发 UB 但会破坏精化：** 返回 `poison` 在函数内部本身并不是立即 UB；但如果源函数返回 `0`（`src_np = true`）而目标函数返回 `poison`（`tgt_np = false`），目标函数就会因 *more poisonous than source* 而被判定非法。
3. **混淆函数参数中的 `undef` 与 `freeze`：** 若 `%x` 可能是 `undef`，在 `xor i32 %x, %x` 中连续两次使用同一个变量 `%x` 并不能保证结果为 `0`！在现代 LLVM 中，`undef` 正在逐步被 `poison` + `freeze` 取代，正是为了彻底消灭这一历史漏洞根源[15, 16]。

---

## 实验练习（第 27 周 — 第 1 部分）

1. 编写两个小巧的 LLVM IR（`.ll`）文件：
   * 测试对 A：`select i1 %c, i1 %a, i1 false` $\rightsquigarrow$ `and i1 %c, %a`（因 `poison` 泄漏而非法）[15, 16]；
   * 测试对 B：`select i1 %c, i1 %a, i1 false` $\rightsquigarrow$ `%af = freeze i1 %a; and i1 %c, %af`（合法！）。
2. 手工在公式 $\neg \text{src\_ub} \implies (\dots)$ 上推演 `(%c, %a)` 的哪组取值会导致测试对 A 出现 `src_np = true` 且 `tgt_np = false`，以及为什么 `freeze` 能在测试对 B 中保证 `tgt_np = true`[15, 52]。

---

## 参考文献

* **[15]** Nuno P. Lopes et al., *Alive2: Bounded Translation Validation for LLVM*.
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides*（`undef`、`poison`、UB、`freeze` 与精化）。
* **[52]** Nuno P. Lopes et al., *Alive2: Bounded translation validation for LLVM*（里斯本大学论文版）。

---

## 导航

* **返回上级：** [关卡 14 目录](./README.md)
* **上一节：** [01 — 经验证编译：CompCert 与 CertiCoq 架构](./01-certified-compilers-compcert-certicoq.md)
* **下一节：** [03 — Alive2：有界翻译验证实战](./03-alive2-bounded-translation-validation.md)
