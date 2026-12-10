# 01 — 航空航天背景与 Frama-C/Eva 架构

[关卡 12 索引](./README.md) | [上一篇：关卡 11 — 04：拓宽、窄化、状态划分与下近似 ←](../stage-11/04-widening-narrowing-and-underapproximation.md) | [下一篇：02 — CLI 工作流、ACSL 桩函数、RTE 插件与 Eva 调优](./02-eva-cli-rte-and-tuning.md)

---

在关卡 11 中，我们基于理想的数学整数 $\mathbb{Z}$ 分析了小型程序。然而，当工程师需要验证真实的嵌入式 C 代码——例如民航客机的主飞控软件或航天器固件——时，分析器面对的是一个严酷得多的环境 [4, 11, 48]：变量具有固定位宽（8、16、32 或 64 位），指针指向内存地址与字节偏移量，`struct` 与 `union` 在 RAM 中共享同一片比特位，而且某些操作会触发 ISO C 标准中的**未定义行为（*Undefined Behavior*）**（使编译器可能生成不可预测的机器码）。

本模块从零解释抽象解释理论如何适配 C 语言的真实 **ABI（*Application Binary Interface*）**，梳理 **Airbus（A380）** 与 **Astrée** 的工业历史背景（同时明确标出该专有工具的文献边界），并深入剖析开源引擎 **Frama-C/Eva** 的内部架构 [4, 11, 47, 48, 49]。

---

## 核心概念与术语

### 1. C 语言的真实语义、ABI 与执行安全

* **C ABI（*Application Binary Interface*）与 `-machdep`：**
  目标处理器与编译器的二进制规则集合，决定了一个 `int` 占多少字节（x86_64/ARM32 上为 4 字节，而在 16 位 AVR 微控制器上为 2 字节）、指针大小（4 或 8 字节）、内存对齐要求以及字节序（*little-endian* vs. *big-endian*）。由于 *sound* 的 C 分析器必须精确建模整数溢出与指针偏移，Frama-C 要求通过 `-machdep` 指定目标机器平台 [11, 48]。
* **运行时错误（*Runtime Error* — RTE / *Undefined Behavior*）：**
  ISO C 标准规定的非法操作，一旦发生就会使程序后续执行的任何保证全部失效 [11, 48]。静态分析中检查的 5 类核心 RTE 为：
  1. **除零错误：** `b == 0` 时执行 `a / b` 或 `a % b`。
  2. **有符号整数溢出（*signed overflow*）：** 例如对 32 位有符号 `int` 中的 `INT_MAX`（`2147483647`）加 `1`（不同于无符号 `unsigned int` 具有良定义的模回绕行为！）。
  3. **非法位移（*invalid bit-shift*）：** `x << k` 中 `k < 0` 或 `k >= bit_width(x)`。
  4. **非法指针解引用：** 当 `p == NULL`、指向已释放内存或越出已分配块范围时读写 `*p`。
  5. **数组越界访问（*out-of-bounds*）：** 当 `i < 0` 或 `i >= N` 时读取 `buf[i]`。
* **Astrée（历史背景与显式文献边界说明）：**
  由巴黎高等师范学院（Cousot, Blanchet, Feret, Mauborgne, Miné, Rival）创建的商业静态分析器，因在 **Airbus A380** 主飞控 C 代码上证明**完全无 RTE** 而闻名 [4]。
  *（显式文献边界校准：本课程所查阅的基础文献记录了 Astrée 的数学原理及其航空航天工程影响，但未包含这款专有工具的操作手册或 CLI 标志说明 [4, 11]。因此，本关卡的全部实验练习均采用具备相同数学基础的开源等价平台：**Frama-C/Eva** [11, 48]。）*

### 2. Frama-C 与 Eva 引擎的架构

* **Frama-C（*Framework for Modular Analysis of C programs*）：**
  由 CEA List 使用 OCaml 开发的开源平台。它并非单体分析器，而是作为一个中央内核运行：将 C 代码翻译为标准化中间表示 **CIL（*C Intermediate Language*）**，挂载 **ACSL（*ANSI/ISO C Specification Language*）** 契约，并通过共享的性质状态汇总表（*Property Status Consolidation*）协调多个专用插件（**RTE**、**Eva**、**WP**）[11, 48, 50]。
* **Eva（*Evolved Value Analysis*）：**
  Frama-C 的核心抽象解释插件 [11, 47, 48, 49]。它执行 *sound* 的**前向数据流分析（forward dataflow）**，从程序入口（`main` 或 `-main <fn>`）开始将值与地址的抽象集合传播到所有可达指令。
* **上下文敏感分析（*Context-Sensitive*）：**
  当函数 `f(x)` 在两个不同位置被调用——一次传入 `x = 4`，另一次传入 `x = 0`——时，Eva **不会**在分析 `f` 之前把 `4` 和 `0` 混合成单一全局状态。它会针对每个调用上下文分别分析 `f`（并利用记忆化 *memoization* 复用完全相同上下文的结果）[11, 47]。
* **路径敏感分析（*Path-Sensitive*）：**
  在 `if/else` 分支或循环中，Eva 可以在达到 `-eva-slevel` 上限之前，在列表中分别保留多个相互独立的抽象状态（而非立即用 $\sqcup^\sharp$ 将它们合并）[11, 49]。
* **自动死代码分支剪枝（*Dead Code Pruning*）：**
  如果条件守卫 `if (cond)` 在取交集 $\sqcap^\sharp$ 后得到 $\bot$，Eva 会判定该分支在当前上下文中不可达并停止深入分析其内部，从而彻底避免不可达代码上的假阳性告警 [11, 48]。

---

## 1. 从航空关键系统（Airbus A380）到 Frama-C/Eva

为什么航空工业几乎早于所有其他行业率先采用抽象解释？在 **Airbus（A380）** 的飞控计算机中，嵌入式 C 代码——通常有数十万行，由同步控制框图（SCADE/Lustre）自动生成或在严格编码规范下手工编写——具备极有利于静态验证的结构特征 [4, 48]：
* **飞行中零动态内存分配：** 初始化之后不再调用 `malloc`/`free`（所有内存均为静态分配且在编译期确定）。
* **无任意递归：** 调用栈的最大深度固定可知。
* **有界循环与周期性数字滤波器：** 程序执行一个大型周期采样控制循环，读取传感器、应用线性滤波/限幅饱和并将指令发送给作动器。

动态测试所能覆盖的组合在数千次飞行周期的传感器读数空间中不过沧海一粟。**Astrée** 结合区间域、八角形域、针对线性数字滤波器的专用抽象域、时钟域以及轨迹划分技术，在数小时 CPU 时间内便在数十万行航空 C 代码（如 **Airbus A380**）上证明了**完全无 RTE**，将数百个潜在告警一路归零 [4]。

下表总结了历史先驱 **Astrée** 与本课程开源实践平台 **Frama-C/Eva** 之间的对应关系 [4, 11, 48]：

| 维度 | Astrée *（历史参考 / 专有商业工具）* | Frama-C/Eva *（本课程开源实践平台）* |
| :--- | :--- | :--- |
| **代表性应用** | Airbus A340 / A380 主飞控系统 [4] | 航天软件、嵌入式系统与关键 C 代码 [11, 48] |
| **数学引擎** | *Sound* 抽象解释（Cousot, Blanchet, Miné, Rival） | *Sound* 抽象解释（`cvalue`、`ival`、`octagon`、`gauges`） |
| **专用抽象域** | IIR/FIR 数字滤波器、时钟、浮点算术与八角形 | 区间+同余（`ival`）、`equality`、`gauges`、`octagon`、`symbolic-locations` |
| **演绎验证集成** | 专注于纯抽象解释的独立工具 | 在同一 CIL AST 上与 **RTE** 及 SMT 证明器 **WP** 原生集成 [50] |
| **操作文档** | 专有软件（所查基础文献不含操作手册/CLI 参数）[4] | 开源开放，提供可复现的 CLI 与 GUI（`frama-c`、`ivette`）[11, 49] |

**Frama-C/Eva** 将这套工程体系带入开源生态，并已在公开文献记载的航天软件验证案例中得到验证 [11, 48]：

```mermaid
flowchart TD
    Src["真实 C 代码 + 头文件 + ACSL 契约"] --> Kernel["Frama-C 内核: CIL 标准化 + 性质汇总表"]
    Kernel --> RTE["RTE 插件: 显式注入 Undefined Behavior 断言"]
    RTE --> Eva["Eva 引擎: 上下文与路径敏感的前向分析"]
    Eva --> Dom1["基础域 cvalue: 地址 (base, offset) + ival"]
    Eva --> Dom2["可选域: equality, gauges, octagon, symbolic-locations"]
    Eva -->|"与守卫做 meet 得到 bot"| Prune["死代码自动剪枝"]
    Eva -->|"性质状态汇总"| Status{"Valid / Unknown / Invalid"}
    Status -->|"残留 Unknown"| WP["演绎插件 WP (Alt-Ergo / Z3 / cvc5)"]
```

---

## 2. Eva 引擎内部剖析

### 2.1 内存模型（`cvalue`）、C ABI 与标量值（`ival`）

在分析任何指针之前，Frama-C 必须通过 `-machdep` 获知目标平台的二进制规则（**C ABI**）[11, 48]。为何这会改变验证结果？
* **类型大小（`sizeof`）：** 在 16 位微控制器（`avr_16`）上，`int` 仅占 2 字节（`[-32768, 32767]`），因此 `30000 + 10000` 是 **`Invalid`（有符号溢出）**！而在 `x86_64` 上，`int` 占 4 字节（`[-2147483648, 2147483647]`），同一加法则为 **`Valid`**。
* **有符号性与回绕（*Wraparound*）：** 在标准 C 中，`unsigned int` 溢出具有良定义的模回绕行为（`0xFFFFFFFFu + 1u == 0u`），而有符号 `int` 溢出则是**未定义行为（UB）**——编译器可以假定它绝不会发生，甚至直接删掉安全检查（如 `if (x + 1 < x)`）！
* **字节序（*Endianness*）：** 在 `x86_64`（小端序 *little-endian*）中，32 位整数 `0x12345678` 按最低有效字节在前的顺序写入 RAM（`78 56 34 12`）。而在大端序（*big-endian*）处理器（如某些航空 PowerPC）中，写入顺序为 `12 34 56 78`。

为了对真实 C 代码建模而不被类型强转或指针技巧误导，Eva 的默认域 **`cvalue`** 并不把内存看作“数学变量”，而是看作一张按**比特/字节偏移量（`offsets`）**索引的**内存块（bases）映射表** [11, 47, 48]：

1. **指针表示 `(base, offset)`：**
   抽象指针是一个 `(base, offset)` 对的集合，其中 `base` 标识内存对象（全局变量、局部变量、字符串字面量或 `NULL`），`offset` 是自该内存块起始位置起的字节/比特偏移量，存储为 **`ival`** 类型。
   * **分步示例：** 考虑 `int buf[10];`（在 `x86_64` 上占 40 字节，下标 `0..9`，对应字节偏移量 `0, 4, 8, ..., 36`）。
     若下标 `i` 处于区间 `[0, 9]`，C 中的指针算术 `p = &buf[0] + i` 会前进 `4 * i` 个字节！`ival` 精确表示区间与同余的**约简乘积**（关卡 11，模块 03）：
     $$p \mapsto \big(\text{base} = \texttt{buf},\; \text{offset} = [0, 36] \text{ 字节，且 } \text{offset} \equiv 0 \pmod 4\big)$$
     执行 `*p`（读取 4 字节 = 32 位）时，Eva 验证所访问字节范围为 `0` 到 `36 + 3 = 39`，完全落在 `buf` 的 `40` 字节之内——从而证明该访问为 **`Valid`**，并同时保证指针按 4 字节对齐！

2. **标量表示（`ival`）：**
   `ival` 类型按需采用**三种内部表示** [11, 48]：
   * **小规模显式集合：** 最多约 8 个精确值（例如用于标志位或 `enum` 的 `{0, 4, 8}`），不会填充中间空隙！
   * **区间 + 同余：** 当集合增大时，自动切换为 $[l, u]$ 并附带 $(a \bmod m)$。
   * **IEEE-754 浮点数：** 连续区间 `[min_float, max_float]` 外加显式标志位，追踪是否可能出现 `NaN`、`+inf` 或 `-inf` [48]。

3. **位级内存、`union` 与 *Type Punning*：**
   由于每个 `base` 都按**比特区间**（`[0..31]`）索引存储其内容，Eva 能够以 *sound* 的方式精确建模通过 `union`、逐字节拷贝（`memcpy`）或将 `uint8_t*` 强转到 `uint32_t` 进行的访问 [48]：
   ```c
   union Frame { uint32_t word; uint8_t bytes[4]; };
   union Frame f;
   f.word = 0x12345678u; // 在小端序 x86_64 上：
   // f 的 cvalue 内存映射：
   //   bits [0..7]   (bytes[0]) -> {0x78}
   //   bits [8..15]  (bytes[1]) -> {0x56}
   //   bits [16..23] (bytes[2]) -> {0x34}
   //   bits [24..31] (bytes[3]) -> {0x12}
   uint8_t low = f.bytes[0]; // Eva 精确推导出 low == {0x78} (120)！
   ```
   若向 `f.word` 写入 `[0, 255]`，Eva 会知道比特位 `[8..31]` 精确为 `{0}`，而 `[0..7]` 位于 `[0, 255]`。
   同理，对于 `struct Sensor { uint16_t id; uint32_t reading; };`，Eva 将 `id` 存在比特 `[0..15]`，对齐填充字节（*padding*）位于 `[16..31]`（在写入前标记为未初始化），`reading` 位于 `[32..63]`——这使得结构体或网络缓冲区之间的 `memcpy` 得以在二进制级别精确分析而不产生误报！

4. **不确定指针（`NULL` + 有效块）与地址 *Join*：**
   如果一个分支执行 `p = &a;` 而 `else` 分支执行 `p = NULL;`，在 `cvalue` 中合并（*join*）后得到：
   $$p \mapsto \{ (\texttt{NULL}, [0, 0]),\; (\texttt{a}, [0, 0]) \}$$
   在下一行执行 `*p = 5;` 时：
   * Eva 在基址集合中检测到 `NULL`，于是发出告警 **`Unknown: mem_access: \valid(p)`**！
   * 然而——这一点至关重要——为了继续分析后续代码行（*假设程序没有崩溃*，即 *alarm reduction*），Eva 会在此次解引用之后将 `p` 的状态**缩减**为仅剩有效地址 `{ (a, [0, 0]) }`！因此，一个可疑指针不会在后续代码中引发 50 条连锁误报！

### 2.2 上下文敏感性、路径敏感性与分支剪枝

Eva 如何在无需人工注解的情况下，跨越函数调用和分支避免假阳性告警？[11, 47, 48]

* **上下文敏感性（抽象内联 + 记忆化）：** 每次函数调用都会在调用栈上创建专属的执行上下文。如果两次不同调用传入的参数与相关全局变量抽象值完全相同，Eva 会直接复用记忆化结果（*memoization*），避免重复分析函数体。
* **路径敏感性（`-eva-slevel`）：** 在经过 `if/else` 分支或循环的前几轮迭代时，Eva 会将多个抽象状态分开保存在工作列表中，而不是立即用 $\sqcup^\sharp$ 把它们塌缩到一起。

查看下方完整示例（`demo_eva.c`），观察状态是如何逐步传播的：

```c
// demo_eva.c
int divide_seguro(int x) {
    if (x != 0) {
        return 100 / x;
    }
    return 0;
}

int main(void) {
    int a = divide_seguro(4);
    int b = divide_seguro(0);
    return a + b;
}
```

运行 `frama-c -rte -then -eva demo_eva.c` 时，Eva 构建如下追踪过程：
* **上下文 1（`main -> divide_seguro(4)`）：** 函数入口处 `x == {4}`。守卫 `x != 0` 在真分支保留 `{4}`，在假分支返回 $\bot$。除法 `100 / x` 在 `x == {4}` 下求值（`division_by_zero: Valid`，`signed_overflow: Valid`），并向 `a` 返回 `{25}`。
* **上下文 2（`main -> divide_seguro(0)`）：** 入口处 `x == {0}`。在守卫 `if (x != 0)` 处，下确界 $\{0\} \sqcap \{z \neq 0\}$ 得到 **$\bot$**！Eva **剪枝了真分支**（`100 / x` 在此上下文中被标记为不可达！），仅执行 `return 0;` 并向 `b` 返回 `{0}`。
* **`main` 结尾：** `a == {25}`、`b == {0}`，因此 `a + b == {25}`（`Valid`）。若分析器是*上下文不敏感*的，在 `divide_seguro` 入口处就会把状态合并为 `4 ⊔ 0 = {0, 4}`；若不在上下文 2 中剪枝不可达分支，便会在除零处触发假阳性告警！

### 2.3 Frama-C 中的性质验证状态

每条 ACSL 或 RTE 断言都会在 Frama-C 中央汇总表中获得一个裁决状态 [11, 47, 49]：

| 状态 | 数学含义（$\gamma(a)$） | 工程师应如何处置 |
| :--- | :--- | :--- |
| **`Valid`**（绿色） | $\gamma(a)$ 中的**所有**状态均满足断言 | **已证明无错！**（在模型假设/ABI 下具有 *sound* 保证）。 |
| **`Unknown`**（黄/橙色） | $\gamma(a)$ 中部分状态满足、部分状态违背断言 | **告警：** 需排查是**真实 Bug** 还是精度不足引起的**误报**（调优 Eva 或转交 WP）。 |
| **`Invalid`**（红色） | 在至少一条可达路径上，$\gamma(a)$ 中**没有任何**状态满足断言 | **必然缺陷！** 存在某次具体执行会在该点触发错误（或违背前置条件）。 |
| **`Invalid (dead)` / 不可达** | 到达该点的抽象状态为 $\bot$ | 在给定输入下属于死代码。 |

---

## 3. 常见陷阱与工程误区

* **在 Frama-C 教程中寻找 Astrée 的参数标志：** 如课程计划所明示，Astrée 为商业专有软件，其 CLI 选项不在本课程的公开文献范围内 [4, 11]。动手实践时，请使用 **Frama-C/Eva** 的命令与插件（`-eva`、`-rte`、`-wp`）。
* **混淆 Eva 中的 `Valid` 与完整的功能正确性：** 默认情况下，Eva 专注于证明无 **RTE / 未定义行为**以及简单的数值界限。它不会自动证明复杂的功能性后置条件（如*“输出数组已排序”*），这类性质需要演绎插件 **WP** [11, 50]。
* **忘记指定 `-machdep` 或在无前置条件下孤立分析函数：** 如果直接用 `-main divide_seguro` 分析 `divide_seguro` 且未写 ACSL `requires`，Eva 会正确地将未知参数 `x` 设为 `Top`（`[-2147483648, 2147483647]`）。针对 16 位或 32 位架构时若省略 `-machdep`，Frama-C 会默认采用宿主机架构（`x86_64`），可能掩盖 `long` 类型溢出或指针位宽差异！
* **混淆全局变量与局部（栈）变量的默认初始化规则：** 在标准 C 中，全局变量和 `static` 变量默认清零初始化（`{0}`），而栈上的局部变量初始内容为垃圾值（在 Eva 中记为 **`UNINITIALIZED`**）。默认从 `main` 出发时，Eva 会按初始值初始化全局变量；若启用 `-lib-entry`（以库函数入口方式分析，假设全局变量此前可能已被修改），Eva 会将全局变量置于 `Top`（或类型范围内任意值），若缺少恰当的 ACSL 契约，往往会产生大量新告警 [11, 49]。
* **忽视局部写入数组上的 `UNINITIALIZED` 提示：** 当局部数组 `int buf[16]` 在循环中只填充了部分元素随后被读取时，`UNINITIALIZED` 与有效数值在 `cvalue` 中混合会触发 `Unknown: initialization`——这是需要提高 `-eva-slevel` 或启用关系型抽象域的典型信号（见下一模块）。

---

## 4. 实践实验（第 23 周 — 第 1 部分）

1. **检查 Frama-C 环境：** 验证本地安装并列出已安装插件：
   ```bash
   frama-c -version
   frama-c -plugins | grep -E "eva|rte|wp"
   frama-c -machdep help
   ```
2. **`demo_eva.c`、`INT_MIN` 与 ABI（`-machdep`）实验：**
   * 运行 `frama-c -rte -then -eva demo_eva.c`，观察 `divide_seguro` 的两个调用上下文以及 `x == 0` 时对 `if (x != 0)` 分支的剪枝效果。
   * 随后运行 `frama-c -main divide_seguro -rte -then -eva demo_eva.c`（不经过 `main`），观察到依托守卫 `if (x != 0)`，`100 / x` 仍为 `Valid`；但将 `100 / x` 改为 `-x` 或 `x / (-1)`，观察当 `x == INT_MIN`（`-2147483648`）时精确冒出的 `signed_overflow` 告警。
   * 最后，切换 `-machdep` 参数（例如对比 `x86_64` 与 `frama-c -machdep help` 中列出的 16 位架构）验证 C ABI 的影响：确认看似无害的加法 `30000 + 10000` 如何从 32 位下的 `Valid` 变为 16 位下的 `Invalid`（有符号溢出）！
3. **检查 `cvalue` 中的 `union` 语义：** 在第 2.1 节的 `union Frame` 代码段上运行 `frama-c -eva`，在终端或 GUI 中确认 `low` 被精确求值为 `{120}`（`0x78`），验证 Eva 的位级内存追踪能力 [48]。

---

## 参考文献

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[47]** On-the-fly Abstract Debugging for Frama-C/Eva — HAL ([PDF](https://cea.hal.science/cea-05673292/document))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[49]** A simple Eva tutorial, part 1 — Frama-C Blog ([Link](https://www.frama-c.com/2017/03/07/A-simple-Eva-tutorial-part-1.html))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))

---

## 导航

* **上一篇：** [关卡 11 — 04：拓宽、窄化、状态划分与下近似 ←](../stage-11/04-widening-narrowing-and-underapproximation.md)
* **返回上级：** [关卡 12 索引](./README.md)
* **下一篇：** [02 — CLI 工作流、ACSL 桩函数、RTE 插件与 Eva 调优](./02-eva-cli-rte-and-tuning.md)
