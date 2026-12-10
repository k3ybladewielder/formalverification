# 01 — 经验证编译：CompCert 与 CertiCoq 架构

[返回关卡 14 目录](./README.md) | [下一节：02 — LLVM IR 语义：UB、`undef`、`poison` 与精化](./02-llvm-ir-ub-undef-poison.md)

---

设想一支航空航天团队使用 Frama-C/Eva 与 Rocq，从数学上严格证明了某颗卫星飞行控制器的 C 代码或函数式代码永远不会发生除以零，也绝不会越界访问内存。随后，该团队调用 `gcc -O2` 或 `clang -O2` 将代码编译成机器二进制文件。此时一个令人不安的问题浮现出来：**如果编译器本身存在一个静默缺陷（*miscompilation*），那么在源代码上投入的全部形式化验证努力都会付诸东流——因为最终的可执行文件干的事情与你证明过的源码根本不同！**[15, 16]。

由于我们并不希望让工程师为每个程序的二进制输出行为再单独手写一套数学规约，我们采用等价性验证：证明编译后的二进制代码保持源代码的行为（$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$）[15]。为达成这一目标，计算机科学演化出两条互补路线：**经验证编译器（*Certified Compilers*）**（在 Rocq 中一劳永逸完成证明的 **CompCert** 与 **CertiCoq**），以及**翻译验证（*Translation Validation*）**（对每次具体编译自动进行验证的 **Alive2**）[15]。

---

## 核心概念与术语表

### 1. 保障策略与可信计算基（TCB）
* **可信计算基（*Trusted Computing Base* — TCB）：** 我们不得不在没有内部机械证明的情况下直接予以信任的最小工具集合与前提假设。对于普通编译器而言，整个编译器（数百万行 C++ 代码）都属于 TCB。缩减 TCB 意味着把编译器从“必须盲目信任的清单”中剔除出去。
* **经验证编译（*Certified Compilation*）：** 在交互式定理证明器（如 **Rocq**，旧称 Coq）内部直接编写并从数学上证明编译器本身的策略[15]。它*一劳永逸地*证明如下定理：*“对于任意不含未定义行为的合法源程序 $P_{\text{src}}$，编译器生成的目标代码 $P_{\text{tgt}}$ 保留 $P_{\text{src}}$ 的全部可观测语义”*[15]。
* **翻译验证（*Translation Validation*）：** 编译器本身仍然使用未经证明的 C++ 编写（以保留极高编译速度与数百种激进优化），但对其在具体某次编译中产出的每一对 $(P_{\text{src}}, P_{\text{tgt}})$，都由一个基于 SMT 的自动验证器（如 **Alive2**）进行*事后*检验[15]。

### 2. CompCert、中间语言与模拟证明
* **CompCert：** 面向 **ISO C99** 广大子集的经验证优化编译器，由 Xavier Leroy 及其团队在 **Coq/Rocq** 中设计与证明[15]。
* **CompCert 的中间表示（IRs）：** 编译器不会一步从 C 跳到处理器指令（x86/ARM），而是经由一系列越来越接近硬件的中间语言逐步降级。在 CompCert 中，最核心的阶段依次为 **Clight**、**Cminor** 与 **RTL**（*Register Transfer Language*，寄存器传输语言），最终才生成 **Assembly**[15]。
* **模拟图（*Forward / Backward Simulation*）：** 一种用于证明两门语言之间单个 Pass $T_i$（$L_i \rightsquigarrow L_{i+1}$）逐步保持行为不变的归纳数学技术，无需一次性比对整个完整程序[15]。
* **CertiCoq：** 在 **Rocq** 中经验证的函数式编译器，将使用 **Gallina**（Rocq 自身的语言）编写的纯函数式程序直接编译为 **C** 或 **WebAssembly（Wasm）**，从而把在定理证明器中完成的证明一路保持到可执行代码[15]。

---

## 1. CompCert 的分阶段架构（*Clight* $\to$ *Cminor* $\to$ *RTL* $\to$ *Assembly*）

为什么 CompCert 要拆分成大约 20 个小 Pass，而不直接一举证明“C 等价于 x86”？因为要在同一个证明里同时处理复杂的 C 表达式、栈帧布局、代数优化和 CPU 物理寄存器，在人类智力上几乎是不可能的。每一层中间语言只剥离**一类**复杂度[15]：

```mermaid
flowchart LR
    C["ISO C99 (CompCert C)"] -->|"消除表达式中的副作用"| Clight["Clight（规整的带类型 C AST）"]
    Clight -->|"栈帧与内存显式布局"| Cminor["Cminor（无 C 类型，显式内存访问）"]
    Cminor -->|"树结构转为控制流图"| RTL["RTL（CFG 图 + 伪寄存器）"]
    RTL -->|"CSE、常量传播、死代码消除、寄存器分配"| LTL["LTL / Linear / Mach（物理寄存器）"]
    LTL -->|"最终代码发射"| ASM["Assembly: x86 / ARM / RISC-V / PowerPC"]
```

下面通过一小段具体的 C 代码，观察每个阶段究竟发生了什么变化：

```c
// CompCert C 原始代码
int ajusta(int x) {
    int y = 0;
    if (x > 0) {
        y = (x++) + 1;
    }
    return y;
}
```

1. **CompCert C $\to$ Clight：** 在普通 C 语言中，表达式 `(x++) + 1` 把算术计算与隐蔽的副作用（`x++`）混杂在一起，并且依赖微妙的求值顺序规则（*sequence points*）。**Clight** 将其改写为结构清晰的规范形式：所有表达式都是纯的，副作用被拆成独立且显式的语句（`tmp = x; x = x + 1; y = tmp + 1`）。
2. **Clight $\to$ Cminor：** **Cminor** 去掉了 C 语言的高级类型（`struct`、`union`、复杂签名），并将任何被取过地址的局部变量（`&x`）转换为**栈帧内存块（*stack frame*）**中的显式数值偏移。表达式开始直接操作整数机器字、指针以及显式的内存读写指令。
3. **Cminor $\to$ RTL（*Register Transfer Language*）：** 结构化控制语句（`if`、`while`）被转化为由带编号节点构成的**控制流图（CFG）**，每个节点只包含简单的三地址指令，操作无穷多个虚拟**伪寄存器（*pseudo-registers*）**：
   * 节点 `L1`：若 `r1 > 0` 则跳至 `L2`，否则跳至 `L3`；
   * 节点 `L2`：`r2 = r1 + 1` $\to$ 跳至 `L4`；
   * 节点 `L3`：`r2 = 0` $\to$ 跳至 `L4`；
   * 节点 `L4`：`return r2`。
   正是在 **RTL** 层面上，CompCert 执行其经典优化：常量传播、公共子表达式消除（CSE）、死代码消除（DCE）以及函数内联（*inlining*）。
4. **RTL $\to$ LTL / Linear / Mach $\to$ Assembly：** 无穷多个伪寄存器被映射到处理器实际拥有的少量物理寄存器上（例如 x86 上的 `EAX`、`RBX`——当活跃变量多于物理寄存器时执行栈溢出 *spilling*），控制流图被拉平为带条件跳转的线性指令列表，最后发射出面向 x86、ARM、RISC-V 或 PowerPC 的真实 **Assembly** 代码[15]。

### 为什么每一个箭头都要单独证明？
因为证明 `CompCert C` 与 `Clight` 等价，只需要推理表达式中的副作用（无需操心 x86 寄存器）；而证明 `RTL` $\to$ `LTL` 时，只需要推理寄存器分配（无需操心 C 的 `if/while` 语法）。通过传递性将约 20 个小型模块化定理首尾相连，CompCert 最终构建出从 C 源码到最终汇编的完整形式化证明[15]！

| CompCert 阶段 / IR | 代表含义 | 已证明的核心变换 |
| :--- | :--- | :--- |
| **CompCert C** | 形式化的 ISO C99 子集 | 含非确定表达式求值顺序的操作语义 |
| **Clight** | 不含表达式副作用的 C AST | 将内嵌赋值（`x++`）拆分为清晰的顺序语句 |
| **Cminor** | 无 C 类型系统的命令式语言 | 将 `struct` 与被取址变量转化为显式栈偏移 |
| **RTL** | 控制流图（CFG）+ 无穷伪寄存器 | 优化执行层（CSE、常量传播、DCE、内联） |
| **LTL / Linear / Mach** | 线性控制流 + 真实物理寄存器 | 寄存器分配（*spilling*）、调用序言/尾声（ABI） |
| **Assembly** | 原生 x86、ARM、RISC-V、PowerPC 指令 | 最终发射，保持端到端语义保持性[15] |

### CompCert 如何在跨阶段中建模内存（通往 Alive2 的桥梁）
使 CompCert 极具影响力（并直接启发了模块 `03` 中 Alive2 内存模型）的一个关键设计是其**基于块的内存模型（*block-based memory model*）**：
* CompCert 不把 RAM 看作一个巨大的扁平字节数组，而是将每次分配（全局变量、栈上数组或 `malloc`）表示为由二元组 `(block_id, offset)` 标识的**独立逻辑内存块**。
* 属于不同块的指针绝不会因意外的地址算术而混同，而向 `[0, block_size)` 范围之外写入则是未定义的。
* 在 **Clight $\to$ Cminor** 阶段，只有被取过地址（`&x`）的变量才会在栈上分配独立的块；普通局部变量保留在虚拟伪寄存器中，从而大幅减轻了后续优化 Pass 中的别名（*aliasing*）证明负担！

---

## 2. 模拟图（*Forward* 与 *Backward Simulation*）

如何在 Rocq 中证明每一条变换箭头 $T_i : L_i \to L_{i+1}$ 不改变程序行为？CompCert 采用**模拟图（*simulation diagrams*）**[15]。这一思想正是我们在关卡 13 模块 `03` 中见到的**互模拟**在编译器领域的版本！

```mermaid
flowchart LR
    S0["源状态 s_i"] -->|"源程序单步（事件轨迹 t）"| S1["下一源状态 s'_i"]
    S0 ---|"耦合不变式 R(s_i, s_{i+1})"| T0["目标状态 s_{i+1}"]
    T0 -->|"目标程序零步或多步（相同事件轨迹 t）"| T1["下一目标状态 s'_{i+1}"]
    S1 ---|"耦合不变式 R(s'_i, s'_{i+1})"| T1
```

形式化而言，我们定义一个耦合不变式 $\mathcal{R}(s_i, s_{i+1})$，将 Pass 前（$L_i$）的程序状态与 Pass 后（$L_{i+1}$）的程序状态关联起来：

$$\forall s_i, s'_i, s_{i+1}, t:\quad \Big( \mathcal{R}(s_i, s_{i+1}) \;\land\; s_i \xrightarrow{t}_{L_i} s'_i \Big) \implies \exists s'_{i+1}:\; \Big( s_{i+1} \xrightarrow{t}^*_{L_{i+1}} s'_{i+1} \;\land\; \mathcal{R}(s'_i, s'_{i+1}) \Big)$$

> **如何用通俗语言阅读：** “每当优化前后的状态满足耦合不变式 $\mathcal{R}$，且源程序向前迈出一步并产生外部事件 $t$（例如一次 I/O 调用，或者无外部事件 $\varepsilon$），目标程序就一定能迈出零步或多步，产生**完全相同**的外部事件 $t$，并到达一对仍然满足 $\mathcal{R}$ 的新状态！”
> * **具体示例（RTL 上的常量传播）：** 假设某 Pass 将 `x := 3; y := x + 2; return y` 替换为 `x := 3; y := 5; return y`。
>   * **不变式 $\mathcal{R}$：** *“目标中的寄存器 `x` 恒为 `3`，其余所有活跃寄存器与源程序取值相同，且内存完全一致”*。
>   * **第 1 步（`x := 3`）：** 双方都将 `3` 存入 `x`；$\mathcal{R}$ 继续成立。
>   * **第 2 步（`y := x + 2` vs. `y := 5`）：** 在源程序中由 $\mathcal{R}$ 知 `x` 为 `3`，故 `y` 得到 `3 + 2 = 5`；在目标程序中 `y` 直接得到 `5`。两个状态依然由 $\mathcal{R}$ 保持对齐！
>   * **第 3 步（`return y`）：** 双方产生相同的可观测返回事件 `5`。

### *Forward* vs. *Backward Simulation* 与可信计算基（TCB）
* **前向模拟（*Forward Simulation*）：** 给定**源程序** $P_{\text{src}}$ 的一步，在**目标程序** $P_{\text{tgt}}$ 中存在对应的演化（即上图）。在 Rocq 中手工证明前向模拟要自然得多，因为证明可以直接沿着源程序的语法结构推进。
* **后向模拟（*Backward Simulation*）：** 给定**目标程序** $P_{\text{tgt}}$ 的任意可能演化步骤，要么源程序早已陷入 UB，要么源程序能够复现这一步。这恰好就是**语义精化（$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$）**的精确定义！CompCert 在 Rocq 中证明了一条通用定理：只要目标语言（汇编）是确定性的且源程序无 UB，任何*前向模拟*都可以自动转换为*后向模拟*[15]。
* **谨防静默循环（*Stuttering*）：** 当某项优化删除死代码导致目标程序走 **0 步**（$s_{i+1} = s'_{i+1}$）时，必须提供一个良基递减度量（$\mu(s'_i) < \mu(s_i)$），以防止将源程序的无限步映射为目标程序的零步——从而确保循环既不会被凭空消灭，也不会被凭空捏造！
* **CompCert 的 TCB 中还剩下什么？** 即使在经验证编译器中也不存在“零信任”：我们仍然需要信任用 Rocq 编写的 C 语言与目标 ISA（x86/ARM）形式化语义的准确性、Rocq 小巧的证明检验内核，以及将文本汇编转为可执行 ELF 二进制文件的外部汇编器/链接器。

### 带 *Stuttering* 的模拟图逐行推演（死代码消除）
考虑死代码消除 Pass（*Dead Code Elimination* — DCE）：
* **源程序（$P_{\text{src}}$）：** `(1) x := 10;` $\to$ `(2) tmp := x + 5;` $\to$ `(3) return x;`
* **目标程序（$P_{\text{tgt}}$）：** `(1) x := 10;` $\to$ `(2) return x;`

这里 `tmp` 从未被读取。我们定义耦合不变式 $\mathcal{R}(s_{\text{src}}, s_{\text{tgt}})$ 为：*“变量 `x` 与相关程序计数器一致（忽略 `tmp`）”*，并将度量 $\mu$ 定义为源程序中剩余的指令条数。
1. 在第 `(1) x := 10` 步，源与目标各走 1 步，双方都将 `x` 更新为 `10` 并保持 $\mathcal{R}$。
2. 在源程序的第 `(2) tmp := x + 5` 步，目标程序走 **0 步**（*stuttering*！）。由于 $\mathcal{R}$ 忽略 `tmp`，$\mathcal{R}$ 依然成立，且 $\mu$ 从 `2` 降至 `1`——证明目标程序不可能永远停滞不前！
3. 在第 `(3) return x` 步，双方都发出可观测的返回值 `10`。

> [!NOTE]
> **CompCert 内部的混合验证策略：** 即便在 CompCert 内部，也有一些算法（例如基于图着色的寄存器分配或指令调度 *instruction scheduling*）用 OCaml 编写非常快速容易，但直接在 Rocq 中证明算法正确性却极为繁琐。对于这类 Pass，CompCert 内部也采用了*翻译验证*：由 OCaml 算法先提出一个分配方案，再由一个用 Rocq 证明过的小型检验器在采纳前核对本次具体分配是否保留了所有活跃变量！

---

## 3. CertiCoq：将 Gallina 证明一路带到 C 与 WebAssembly

CompCert 聚焦于命令式 **C** 代码；而对于直接在 **Rocq**（关卡 6）中开发并证明系统或算法的开发者而言，存在另一个瓶颈：Rocq 默认向 OCaml 或 Haskell 的代码提取（extraction）**并未经过形式化验证**，而且提取后的代码还必须依赖这些语言未经验证的运行时与垃圾回收器[15]。

**CertiCoq** 通过在 Rocq 中为 **Gallina** 编写的函数式程序构建经验证编译器，彻底解决了这一问题[15]：

```mermaid
flowchart LR
    Gallina["Gallina（Rocq 中的代码与证明）"] -->|"MetaRocq 具体化（Reification）"| AST["Rocq 中形式化的 AST"]
    AST -->|"擦除（Erasure）"| Clean["移除依赖类型与证明项"]
    Clean -->|"ANF / CPS + 闭包转换"| Low["底层函数式 IR + 经验证 GC"]
    Low -->|"代码生成"| Out["C（可交由 CompCert 编译）或 WebAssembly (Wasm)"]
```

1. **具体化（*Reification*，经由 MetaRocq）：** 将 Gallina 项（例如一个递归函数 `soma_lista : list nat -> nat` 及其保持某不变式的证明）转化为 Rocq 内部的一棵形式化抽象语法树。
2. **擦除（*Erasure*）：** 移除仅用于静态验证、在运行时不影响计算结果的依赖类型与证明项（例如“索引未越界”的证明在编译后的代码中会完全消失）。
3. **ANF/CPS 变换与闭包转换（*Closure Conversion*）：** 将高阶函数（`map`、`fold`）、模式匹配与递归转换为显式的底层表示，并配备经过证明的垃圾回收（*garbage collection*）支持。
4. **生成 C 或 WebAssembly：** 输出 **C** 代码（它甚至可以继续送入 CompCert 本身，生成端到端经验证汇编！）或可在浏览器/隔离运行时中执行的 **WebAssembly（Wasm）**，其语义保持定理全部在 Rocq 中证毕[15]。

于是，将 **Rocq + CertiCoq + CompCert** 串联起来，在 Gallina 函数式结构上证明的一条定理就可以贯穿整条编译链直达 x86/ARM 机器码，而无需依赖任何未经验证的 OCaml/Haskell 编译器！

### 流程对比：传统代码提取 vs. CertiCoq + CompCert
| 编译链阶段 | Rocq 标准流程 | 经验证流程（**CertiCoq + CompCert**）[15] |
| :--- | :--- | :--- |
| **逻辑证明** | 由 Rocq 内核验证 | 由 Rocq 内核验证 |
| **Gallina 翻译** | 未经验证地提取为 OCaml/Haskell | **CertiCoq**（在 Rocq 中证毕直至 C） |
| **原生编译** | `ocamlopt` / GHC（未验证） | **CompCert**（在 Rocq 中证毕直至 x86/ARM） |
| **运行时 / GC** | 复杂的 OCaml/Haskell 运行时 | 经验证垃圾回收器 + 极简 C 代码 |

可以看到，在标准流程中，提取器或 OCaml 编译器中的一个缺陷仍可能破坏在 Gallina 中证毕的性质；而在 **CertiCoq + CompCert** 链路中，每一个环节都有形式化证明并通过复合衔接在一起[15]。

---

## 4. 为什么 LLVM 这样的传统编译器需要 Alive2（而不能用 Rocq 重写）

面对 CompCert 的优雅，一个显而易见的问题随之而来：**为什么不直接用 Rocq 把整个 LLVM 重写一遍，一劳永逸地消灭所有编译器 bug？** 这里有四个决定性的工程原因[15]：

1. **规模与演进速度：** LLVM 拥有数千万行 C++ 代码、数百个优化 Pass（`InstCombine`、`GVN`、`LoopVectorize` 等），每周都会收到数百次代码提交。在 Rocq 中证明一个新的优化 Pass 可能需要耗费一名博士生数个月的精力；工业界无法为新一代 CPU 的每一项新向量化优化等待数月之久。
2. **多语言与多架构支持：** CompCert 编译的是 ISO C99 的一个干净子集。而 LLVM 必须同时支撑 C、C++23、Rust、Swift、Julia、Zig、CUDA 以及数十种硬件后端。
3. **极限性能（`-O3`）：** 为了压榨数值内核与现代系统中最后 15–30% 的性能，LLVM 大量采用跨过程分析、激进的别名分析与复杂启发式策略，把它们全部纳入交互式定理证明的代价极其高昂。
4. **证明成本 vs. SMT 自动化：** 这正是 **Alive2** 作为 CompCert 最佳拍档大放异彩的原因[15]：Alive2 不试图一劳永逸地证明整个 LLVM 的 C++ 源码，而是利用 Z3 自动验证 LLVM 每个 Pass 产出的**具体输出**（`P_src ~> P_tgt`），在几秒钟内就能直接在主线 LLVM 中捕获真实缺陷！

| 对比维度 | 经验证编译（**CompCert** / **CertiCoq**）[15] | 翻译验证（LLVM 上的 **Alive2**）[15, 16] |
| :--- | :--- | :--- |
| **证明对象** | **整个编译器**（对*所有*可能输入程序均成立） | **每次具体编译/Pass**（$P_{\text{src}} \rightsquigarrow P_{\text{tgt}}$） |
| **证明引擎** | 交互式定理证明器（**Rocq**）；模拟图 | 自动 SMT 求解器（**Z3**）；精化公式 |
| **循环覆盖能力** | **无界 / 完备**（借助归纳不变式） | **有界（*Bounded*）**（将循环展开至有限步数 $k$） |
| **演进速度** | 慢（证明新优化需在 Rocq 中投入数周至数月） | 极快（与主线 LLVM 每日迭代同步） |
| **生态与性能** | ISO C99（CompCert）或 Gallina（CertiCoq）；性能良好 | C、C++、Rust、Swift、Julia、Zig；极限 `-O2`/`-O3` 性能 |
| **残余 TCB** | 形式化语义 + Rocq 逻辑内核 + 汇编器 | Alive2 编码 + Z3 + 循环展开上界 |

### 实用选型指南：何时使用哪一种？
* **选择 CompCert：** 当你编写**高安全关键认证 C 代码**（航空电子 DO-178C、轨道交通、医疗设备、核能），能够将代码约束在规整的 ISO C99 子集内，并希望彻底把编译器从*任何*可能输入的故障源中移除时[15]。
* **选择 CertiCoq：** 当你已经在 **Rocq/Gallina** 中形式化了关键算法或验证器，且需要将其编译为 **C** 或 **WebAssembly** 可执行产物而又不愿信任未经验证的 OCaml 提取流程时[15]。
* **选择 LLVM + Alive2：** 当你需要**极致性能（`-O2`/`-O3`）**、使用 **C++ / Rust / Swift / Julia** 开发，或者你作为编译器开发者/审计人员需要验证新 Pass 或猎捕 LLVM 流水线中的错误编译时[15, 16]。

---

## 5. 理解经验证编译器时的常见误区

1. **误以为 CompCert 证明了你的 C 代码本身：** CompCert 仅在**源程序本身不含未定义行为（UB）的前提下**保持源码语义[15]。如果你的 C 程序存在数组越界或有符号溢出，CompCert 完全有权生成任意行为的机器码。因此，CompCert 与 **Frama-C/Eva + WP** 或事前的 Rocq 证明是互补而非替代关系。
2. **忽略 FFI、内联汇编与链接器：** CompCert 的证明仅覆盖在其形式化语义内由它自己编译的代码；外部 C/汇编库以及最终的链接器仍然属于 TCB 或需要公理化契约。
3. **把经验证优化等同于 LLVM `-O3`：** 在分秒必争的代码中（如向量化密码学或 LLM 推理），CompCert 并未包含 LLVM 的全部前沿优化——这使得 **LLVM + Alive2** 成为当今占主导地位的务实组合[15]。

---

## 概念实验（第 28 周 — 第 2 部分）

1. 构建一份**架构选型决策矩阵**，为以下三个项目论证应当采用哪种方案（**CompCert**、**CertiCoq** 还是 **LLVM + Alive2**）[15]：
   * *(a)* 用于铁路信号控制的关键 ISO C99 嵌入式固件；
   * *(b)* 基于 Rust 并通过 LLVM 进行 SIMD 向量化的高性能密码学库；
   * *(c)* 用 Rocq 编写、需通过 WebAssembly 在浏览器中运行的函数式验证器。
2. 手工为死代码消除 Pass（`a := 1; b := a + 2; return a` $\rightsquigarrow$ `a := 1; return a`）绘制一张完整的模拟图，明确写出耦合不变式 $\mathcal{R}$ 以及用于静默步（*stuttering*）的递减度量函数 $\mu$。
3. 对比 **CertiCoq + GCC** 与 **CertiCoq + CompCert** 各自的残余 TCB，说明后一种组合消除了哪一环信任链[15]。

---

## 参考文献

* **[15]** Nuno P. Lopes, Juneyoung Lee, Chung-Kil Hur, Zhengyang Liu, John Regehr, *Alive2: Bounded Translation Validation for LLVM*（CompCert、CertiCoq 及其与翻译验证的对比）。
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides*。

---

## 导航

* **返回上级：** [关卡 14 目录](./README.md)
* **下一节：** [02 — LLVM IR 语义：UB、`undef`、`poison` 与精化](./02-llvm-ir-ub-undef-poison.md)
