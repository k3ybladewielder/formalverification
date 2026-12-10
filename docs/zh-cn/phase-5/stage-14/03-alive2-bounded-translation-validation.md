# 03 — Alive2：有界翻译验证实战

[返回关卡 14 目录](./README.md) | [上一节：02 — LLVM IR 语义：UB、`undef`、`poison` 与精化](./02-llvm-ir-ub-undef-poison.md) | [下一节：04 — 前沿扩展：GPU 内核与 LLM 辅助转译](./04-gpu-kernels-and-llm-transpilation.md)

---

在模块 `02` 中我们看到，LLVM IR 的真实语义（`UB`、`undef`、`poison`、`freeze`）遍布陷阱，连经验丰富的 C++ 程序员也极易失手。单元测试无法解决这一问题，因为编译器漏洞往往只在极少数特定输入组合（例如 `%x = INT_MAX` 或 `%b = poison`）下才会触发[15, 16]。

由 Nuno Lopes、John Regehr 及其合作者开发的 **Alive2** 将这套形式化语义封装成了一款一键式自动验证器[15, 16, 52]。Alive2 不尝试用 Rocq 去证明整个 LLVM 的 C++ 源代码，而是执行**有界翻译验证（*Bounded Translation Validation*）**：读取原始函数（`@src`）与优化后函数（`@tgt`），将可能存在的循环展开到有限步数，把内存与精化关系编码进 **Z3**，并在数秒之内给出结果——要么证明在界内等价成立，要么打印出直接击穿编译的精确反例[15, 16, 52]。

---

## 核心概念与术语表

### 1. Alive2 的运行模式
* **`alive-tv`（独立翻译验证器）：** 命令行工具，接收两个 LLVM IR 文件（`src.ll` 与 `tgt.ll`），或单个包含 `@src` 与 `@tgt` 函数的 `.ll` 文件，自动验证 $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$[15, 16]。
* **`opt -tv`（`opt -load-pass-plugin=... -passes=tv`）：** 将 Alive2 作为插件加载进 LLVM 官方优化器 `opt` 中，实时拦截每一个 Pass（如 `instcombine`、`gvn` 或完整 `-O2` 流水线）并逐一校验（优化前、优化后）[15]。
* **`clang -tv`：** 直接集成到 Clang 编译器中的模式（通过封装脚本或 `-fpass-plugin`），用于审计真实 C/C++ 项目的编译过程[15]。

### 2. 有界范围与内存模型
* **有界循环展开（*Bounded Unrolling*）：** 由于对任意无界次迭代的 `for`/`while` 循环判定等价性在一般情形下不可判定，Alive2 会将每个循环展开为可配置的有限次数（通过 `--src-unroll=N` 与 `--tgt-unroll=N` 参数），思想与有界模型检测（关卡 9）一脉相承[15, 52]。
* **Alive2 的有限内存模型：** 真实的编译器优化会消除冗余的 `load`/`store` 并进行指针提升。为了验证这类优化，Alive2 建模了一组有限的逻辑内存块（全局变量、栈上 `alloca` 分配以及堆上 `malloc`），在 SMT 数组中按字节追踪**指针来源（*pointer provenance*——该指针属于哪块内存）**、块大小、存活/已释放状态（`free`）、对齐要求与逐字节内容[15, 52]。

---

## 1. Alive2 如何将内存、循环与精化编码进 Z3

当我们运行 `alive-tv` 时，其引擎分四个步骤将 `@src` / `@tgt` 函数对翻译为 SMT 公式[15, 16, 52]：

```mermaid
flowchart LR
    IR["LLVM IR: @src 与 @tgt (.ll)"] --> Unroll["1. 循环有界展开 (Bounded)"]
    Unroll --> Sym["2. 编码: (val, np) + UB + 内存块"]
    Sym --> Ref["3. 精化条件取反: neg(Ptgt <= Psrc)"]
    Ref --> Z3["4. SMT 求解器 (Z3)"]
    Z3 -->|"UNSAT"| OK["Transformation seems to be correct!"]
    Z3 -->|"SAT"| Bug["反例: 输入 + 内存状态 + poison / UB"]
```

1. **有界循环展开：** 若函数含循环，Alive2 将循环体复制 $k$ 次，并假定超过 $k$ 次迭代的路径被边界条件阻断（即在界 $k$ 内未失效）。
2. **值与有限内存编码：** 每个寄存器被编码为 `(val, np)`；每个指针被编码为 `(bid, offset)`（内存块编号 + 偏移量），从而使 Z3 能够精确检查 `load`/`store` 是否越界或在 `free` 之后访问（进而触发 `src_ub` / `tgt_ub`）。
3. **构造精化公式：** Alive2 构造出我们在模块 `02` 中推导的公式：

$$\Phi_{\text{ref}} \triangleq \neg \text{src\_ub} \implies \Big( \neg \text{tgt\_ub} \;\land\; \text{mem\_eq}(M_{\text{src}}, M_{\text{tgt}}) \;\land\; \big(\text{src\_np} \implies (\text{tgt\_np} \land \text{src\_val} = \text{tgt\_val})\big) \Big)$$

> **如何用通俗语言阅读：** “对于所有输入向量与初始内存状态，只要源版本不触发立即 UB，那么目标版本也不得触发 UB、最终内存必须一致，且当源返回值不是 `poison` 时目标返回值也必须与之相等。”
> * **具体示例：** 若 `@src` 向地址 `%p` 写入 `5` 并返回 `5`，而 `@tgt` 消除了冗余读取直接返回 `5`，那么 `mem_eq` 仍然要求向 `%p` 执行 `store 5` 的副作用出现在 `@tgt` 中，而 `src_val = tgt_val` 则确认两者返回值同为 `5`。

4. **送入 Z3 取反求解（$\neg \Phi_{\text{ref}}$）：** 正如关卡 13 中的 *miter* 电路一样，Alive2 请求 Z3 尝试满足 $\Phi_{\text{ref}}$ 的**否定**：
   * 若为 **UNSAT**：在界内不存在任何破坏精化的状态 $\to$ 输出 `Transformation seems to be correct!`
   * 若为 **SAT**：Z3 找到了一个推翻优化的具体模型，Alive2 随即将该模型反译为可读的 LLVM IR 值！

---

## 2. 四个可直接用 `alive-tv` 运行的完整 `.ll` 实例

以下提供 **4 个完整示例**，可直接保存为 `.ll` 文件并运行 `alive-tv`：包含 1 个合法优化与 3 个经典错误编译（含 `freeze` 修复版本）[15, 16]。

### 案例 1：合法优化（带 `nsw` 的强度削减 *Strength Reduction*）
保存为 `valid_strength.ll`：

```llvm
; valid_strength.ll — 将带 nsw 的 (x * 2) 替换为带 nsw 的 (x << 1) 是合法的
define i32 @src(i32 %x) {
  %r = mul nsw i32 %x, 2
  ret i32 %r
}

define i32 @tgt(i32 %x) {
  %r = shl nsw i32 %x, 1
  ret i32 %r
}
```

运行命令与输出解析：
```bash
alive-tv valid_strength.ll
```
```text
----------------------------------------
define i32 @src(i32 %x) {
  %r = mul nsw i32 %x, 2
  ret i32 %r
}
=>
define i32 @tgt(i32 %x) {
  %r = shl nsw i32 %x, 1
  ret i32 %r
}
Transformation seems to be correct!
```
**为什么通过验证？** 对于补码表示的所有 `i32` 整数，左移 1 位在数值上精确等价于乘以 2，并且发生有符号溢出的情形（`x > INT_MAX/2` 或 `x < INT_MIN/2`）在**两条**指令中均产生 `poison`。

---

### 案例 2：不当引入 `nsw` 导致的错误编译（`poison`）
保存为 `check_nsw.ll`：

```llvm
; check_nsw.ll — 在原本按模回绕的代码上擅自添加 nsw 是非法的
define i32 @src(i32 %x) {
  %r = add i32 %x, 1
  ret i32 %r
}

define i32 @tgt(i32 %x) {
  %r = add nsw i32 %x, 1
  ret i32 %r
}
```

运行命令与输出解析：
```bash
alive-tv check_nsw.ll
```
```text
ERROR: Target is more poisonous than source

Example:
i32 %x = #x7fffffff (2147483647)

Source value: #x80000000 (-2147483648)
Target value: poison
```
**输出解读：** Z3 选中了 `%x = 0x7fffffff`（`INT_MAX`）。在 `@src` 中，不带 `nsw` 的 `add` 执行模运算，返回 `INT_MIN`（`-2147483648`，`src_np = true`）。而在 `@tgt` 中，`add nsw` 发生有符号溢出并返回 `poison`（`tgt_np = false`），直接违反了精化条件！

---

### 案例 3：涉及 `select` 与 `and` 的经典错误编译（及 `freeze` 修复）
保存为 `select_to_and.ll`：

```llvm
; select_to_and.ll — LLVM 将 select 化简为 and 时出现的真实历史缺陷
define i1 @src(i1 %a, i1 %b) {
  %r = select i1 %a, i1 %b, i1 false
  ret i1 %r
}

define i1 @tgt(i1 %a, i1 %b) {
  %r = and i1 %a, %b
  ret i1 %r
}
```

运行命令与输出解析：
```bash
alive-tv select_to_and.ll
```
```text
ERROR: Target is more poisonous than source

Example:
i1 %a = #x0 (0)
i1 %b = poison

Source value: #x0 (0)
Target value: poison
```
**输出解读：** 当 `%a = 0 (false)` 且 `%b = poison` 时，`select` 直接丢弃 `%b` 并返回 `0`；而 `and` 会传播来自 `%b` 的 `poison`，最终返回 `poison`！
要修复该问题，请创建 `select_to_and_fixed.ll`，在执行 `and` 之前先冻结 `%b`：

```llvm
; select_to_and_fixed.ll — 使用 freeze 完成修复
define i1 @src(i1 %a, i1 %b) {
  %r = select i1 %a, i1 %b, i1 false
  ret i1 %r
}

define i1 @tgt(i1 %a, i1 %b) {
  %bf = freeze i1 %b
  %r = and i1 %a, %bf
  ret i1 %r
}
```
运行 `alive-tv select_to_and_fixed.ll` 后，Z3 返回 `Transformation seems to be correct!`。

---

### 案例 4：投机除法导致的错误编译（引入立即 UB）
保存为 `hoist_div.ll`：

```llvm
; hoist_div.ll — 将 sdiv 外提到条件保护之外会引入立即 UB
define i32 @src(i1 %cond, i32 %a, i32 %b) {
entry:
  br i1 %cond, label %then, label %else
then:
  %d = sdiv i32 %a, %b
  ret i32 %d
else:
  ret i32 0
}

define i32 @tgt(i1 %cond, i32 %a, i32 %b) {
entry:
  %d = sdiv i32 %a, %b
  %r = select i1 %cond, i32 %d, i32 0
  ret i32 %r
}
```

运行命令与输出解析：
```bash
alive-tv hoist_div.ll
```
```text
ERROR: Target is more undefined than source

Example:
i1 %cond = #x0 (0)
i32 %a = #x00000000 (0)
i32 %b = #x00000000 (0)

Source value: #x00000000 (0)
Target value: UB triggered!
```
**输出解读：** 当 `%cond = 0` 且 `%b = 0` 时，`@src` 跳转至 `%else` 并直接返回 `0`，自始至终未执行除以零（`src_ub = false`）。而 `@tgt` 在 `select` 之前就先执行了 `sdiv i32 %a, 0`，立刻触发了**立即 UB**（`tgt_ub = true`）！

---

## 3. 验证真实的 LLVM Pass：`opt -tv` 与 `clang -tv`

除了比对手写 `.ll` 文件外，还可以将 Alive2 直接挂载到官方 LLVM 工具（`opt` 与 `clang`）内部，审计真实 C 代码上的优化行为[15]：

```bash
# 1. 将 C 编译为未优化的 LLVM IR，但避免加上阻止后续优化的 optnone 锁
clang -O0 -Xclang -disable-O0-optnone -emit-llvm -S exemplo.c -o exemplo.ll

# 2. 在 opt 中使用 Alive2 插件验证 InstCombine Pass
opt -load-pass-plugin=/caminho/para/tv.so -passes="tv<instcombine>" exemplo.ll -o /dev/null

# 3. 验证完整 -O2 流水线中的每一个 Pass，并将失败报告保存至目录
opt -load-pass-plugin=/caminho/para/tv.so -passes="default<O2>" -tv-report-dir=./relatorios exemplo.ll -o exemplo_opt.ll

# 4. 在 Clang 编译期间直接集成（视构建方式使用 clang-tv 封装或 -fpass-plugin）
clang -O2 -fpass-plugin=/caminho/para/tv.so exemplo.c -c -o exemplo.o
```

一旦 `-O2` 流水线中的任意 Pass 引入语义分歧，插件 `tv.so` 就会捕获该 Pass 前后的 IR 对（Pass 前 IR，Pass 后 IR），调用 Z3 求解，并将一份可复现的 `.ll` 文件写入 `./relatorios` 目录，供你直接用 `alive-tv` 检查[15]。

---

## 4. 使用 Alive2 时的常见实践陷阱

1. **忘记循环验证的*有界性（Bounded）*：** 当 `alive-tv` 对包含 `for`/`while` 循环的函数返回 `Transformation seems to be correct!` 时，该证明仅在默认展开步数（例如不设 `--src-unroll`/`--tgt-unroll` 时仅展开 1 步或数步）内有效。若某个缺陷在第 10 次迭代才出现，就必须显式提高 `--src-unroll=10 --tgt-unroll=10`[15, 52]。
2. **将 Z3 超时误判为验证通过：** 面对 64 位乘法或复杂内存函数时，Z3 可能触及超时限制（`--smt-to=...`），此时 `alive-tv` 会打印 `Unknown / Timeout`。*Timeout* 的含义是**“未知”**，绝不是等价性已获证明！
3. **用 `clang -O0` 编译时遗漏 `-disable-O0-optnone`：** 默认情况下，`clang -O0` 会给 `.ll` 中的函数加上 `optnone` 属性。当你把这样的 `.ll` 交给 `opt` 时，LLVM 会跳过全部优化，导致 Alive2 只是在验证 `@src` 与它自己的一份一模一样的拷贝[15]。

---

## 实验练习（第 27–28 周 — 第 1 部分）

按照第 27–28 周的学习路径[15, 16]：
1. **运行 `alive-tv`：** 安装或编译 Alive2（或使用官方 Docker 镜像），运行上述全部 `.ll` 文件（`valid_strength.ll`、`check_nsw.ll`、`select_to_and.ll`、`select_to_and_fixed.ll`、`hoist_div.ll`），核对 Z3 给出的每一个反例[15, 16]。
2. **使用 `opt -tv` / `clang -tv` 审计 C 代码 Pass：** 编写两个小型 C 函数（含位运算移位以及带溢出保护的加法），使用 `-Xclang -disable-O0-optnone` 生成 `.ll`，并用 `tv.so` 验证 `instcombine` 与 `-O2`[15]。
3. **错误编译案例研究：** 从 Lopes & Regehr 的论文与幻灯片[15, 16]中挑选至少 2 个历史真实错误编译案例，在 `.ll` 中复现，并记录其失效根因与修复方案。

---

## 参考文献

* **[15]** Nuno P. Lopes, Juneyoung Lee, Chung-Kil Hur, Zhengyang Liu, John Regehr, *Alive2: Bounded Translation Validation for LLVM*.
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides*（`alive-tv` 示例与真实 LLVM 错误编译案例）。
* **[52]** Nuno P. Lopes et al., *Alive2: Bounded translation validation for LLVM*（里斯本大学论文版）。

---

## 导航

* **返回上级：** [关卡 14 目录](./README.md)
* **上一节：** [02 — LLVM IR 语义：UB、`undef`、`poison` 与精化](./02-llvm-ir-ub-undef-poison.md)
* **下一节：** [04 — 前沿扩展：GPU 内核与 LLM 辅助转译](./04-gpu-kernels-and-llm-transpilation.md)
