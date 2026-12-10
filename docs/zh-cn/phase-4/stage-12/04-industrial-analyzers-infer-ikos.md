# 04 — 大规模工业分析器：Meta Infer、CodeContracts 与 NASA IKOS

[关卡 12 索引](./README.md) | [上一篇：03 — 混合协同：Eva + WP 消除残留告警](./03-hybrid-eva-and-wp.md) | [下一阶段：关卡 13 — 组合等价性 →](../../phase-5/stage-13/README.md)

---

**Astrée** 与 **Frama-C/Eva** 这类工具生来面向关键嵌入式系统的**全程序分析（*whole-program analysis*）**：它们从 `main` 出发，保持上下文敏感与路径敏感，经过数分钟乃至数小时的计算和调优后提供 *sound* 保证 [4, 11, 48]。

然而，**Meta（Facebook）、Google、Amazon、Microsoft、Spotify 和 Uber** 等企业维护着**数千万行规模**的代码仓库，每天涌入数千次 *commit* [51]。一名提交 *pull request* 的工程师不可能为了一个变更等上 4 小时的全局分析，也不可能为 5,000 个函数手写 ACSL *stubs*。为了在 CI/CD 中以秒级速度响应，工业界采用了**组合式与增量式**分析器（如 **Meta Infer** 与 **Microsoft CodeContracts/Clousot**），而 **NASA** 则开发了 **IKOS**，将模块化抽象解释直接应用于现代航天 C/C++ 代码的 **LLVM IR** 上 [41, 51]。

---

## 核心概念与术语

### 1. 全程序分析 vs. 组合式与增量式分析

* **全程序分析（*Whole-Program Analysis*）：**
  需要从 `main` 起链接完整代码。它能够通过跨调用传播精确状态达到最高精度（如 Frama-C/Eva），但修改叶子函数中的一行代码就可能需要重新分析很大一部分程序 [11, 48]。
* **组合式分析（*Summary-Based / Bottom-Up*）：**
  在调用图上**自底向上**地孤立分析每个函数 $f$，并保存一份紧凑的**抽象摘要（summary）**，格式为 `(推断出的前置条件) -> (保证的后置条件)` [51]。当调用方 `g()` 调用 `f()` 时，分析器**不再重新进入 `f` 的函数体**——而是直接套用已经算好的摘要！
* **增量式分析（Incremental Analysis）：**
  在一个 3,000 万行代码的项目中，如果一个 *pull request* 仅修改了 3 个函数，分析器只需重新计算这 3 个函数及其摘要发生变化的直接调用者的摘要，数秒内即可给出反馈 [51]。

### 2. 核心技术：*Bi-Abduction*、Clousot 与 LLVM IR

* **分离逻辑（*Separation Logic*）：**
  用于推理指针与堆内存（`malloc`/`free`）的逻辑。它使用两个基础符号：
  * $p \mapsto v$（*“points-to”*）：*“指针 $p$ 有效（非空）且指向存放值 $v$ 的内存单元。”*
  * $A * B$（**分离合取**）：*“内存被划分为**两块完全互不相交的区域**（无别名 *aliasing*）：区域 $A$ 与区域 $B$。”*
* **双向溯因（*Bi-Abduction*）：**
  由 Calcagno, Distefano, O'Hearn & Yang 提出的技术（**Meta Infer** 的基石），**无需任何人工注解即可自动合成**内存契约，它在每条指令处同时求解两个问题 [51]：
  1. **溯因推理（Abduction / *Anti-frame*）：** *“函数入口处还缺少什么前置内存条件，才能使当前指针操作安全？”*
  2. **框架推断（*Frame Inference*）：** *“传入的内存中哪些部分未被触及，并在指令执行后保持原样？”*
* **CodeContracts / Clousot（Microsoft）：**
  面向 **.NET（C#、MSIL/CIL）** 的模块化静态验证器，基于快速数值抽象域（区间域、**五边形域 Pentagons** $x < y$、子多面体域）以及直接用编程语言书写的契约（`Contract.Requires`、`Contract.Ensures`）执行抽象解释 [51]。
* **NASA IKOS（*Inference Kernel for Open Static Analyzers*）：**
  NASA Ames 实验室开发的开源 C++ 平台，面向由 Clang 从 **C 与 C++** 生成的 **LLVM IR**，提供一套模块化的数值与内存抽象域库（**区间**、**同余**、**DBM**、**Gauges**）[41]。

---

## 1. *Bi-Abduction* 的分步工作原理（Meta Infer）

为了理解 **Meta Infer** 如何既不读取 `main` 也不依赖 `/*@ requires ... */` 注释就自动发现契约，我们来跟踪它对下面这个毫无注解的 C 函数的孤立分析过程：

```c
struct Node { int val; };

void zera_duas_coisas(struct Node *p, struct Node *q) {
    p->val = 0;
    q->val = 1;
}
```

Infer 在每一步求解**双向溯因方程**：
$$\text{当前状态} \;\;*\;\; \mathbf{?AntiFrame} \;\;\vdash\;\; \text{指令前置条件} \;\;*\;\; \mathbf{?Frame}$$

* **通俗读法：** *“为了和当前状态拼在一起满足这行代码的前置条件，我需要向调用方**借用**什么（`?AntiFrame`）——并且在这行代码之后哪些部分原封不动地留了下来（`?Frame`）？”*

**分步执行过程：**
1. **函数开始：** 我们对 `p` 和 `q` 一无所知（$\text{State}_0 = \text{emp}$，空堆）。
2. **第 1 行（`p->val = 0;`）：** 这次写入要求 `p` 指向一个有效单元（`p |-> _`）。由于当前状态为空：
   * *Abduction* 发现缺少 **`p |-> _`**（将其加入函数所需的前置条件！）。
   * 写入 `0` 后，第 1 行结束时的新状态为 **`p |-> 0`**。
3. **第 2 行（`q->val = 1;`）：** 要求 **`q |-> _`**。查看当前状态（`p |-> 0`）：由于 `p` 与 `q` 可能是不同指针，因此缺少 `q |-> _`！
   * *Abduction* 向外借用 **`q |-> _`**（用分离合取 `*` 拼入函数前置条件！）。
   * *Frame inference* 注意到 `p |-> 0` 未被写入 `q` 的操作触及，因此作为框架（`Frame`）完整保留下来！
   * 第 2 行结束时的最终状态：**`(p |-> 0) * (q |-> 1)`**。
4. **Infer 自动合成的函数摘要：**
   $$\{ (p \mapsto \_) * (q \mapsto \_) \} \quad \texttt{zera\_duas\_coisas}(p, q) \quad \{ (p \mapsto 0) * (q \mapsto 1) \}$$

此后，如果某个调用方写了 `zera_duas_coisas(NULL, &b);`，Infer 甚至根本不需要重新分析 `zera_duas_coisas` 的函数体：它直接比对摘要，立即检出 `p = NULL` 违背 `p |-> _`（**空指针解引用 *Null Pointer Dereference***）！

```mermaid
flowchart LR
    PR["Pull Request (C, C++, Java, Obj-C)"] --> SIL["翻译为 Infer 中间表示 (SIL)"]
    SIL --> BottomUp["按函数自底向上分析 (并行且增量)"]
    BottomUp --> BiAbd["双向溯因 + 分离逻辑 / Pulse 引擎"]
    BiAbd --> Summaries["摘要数据库 (自动推断的前/后置条件)"]
    Summaries --> Report["可行动告警: 空指针解引用, 内存/资源泄漏, 数据竞争"]
```

**向 *Pulse* 引擎（下近似）的演进：** 在现代 Infer 版本中，**Pulse** 引擎将 *bi-abduction* 与 **Incorrectness Logic**（关卡 11，模块 04）结合起来，仅追踪被证明确实可达的错误路径，从而在代码审查中将假阳性误报降到接近于零 [3, 51]。

---

## 2. 真实实践示例：`infer run` 与 `ikos`

### 2.1 运行 Meta Infer（`infer run`）检出过程间缺陷

考虑一个真实 C 文件 `src/pkt_manager.c`，其中故意埋入了**两个跨越多个函数的经典缺陷**：
1. 一个过程间空指针解引用（`alloc_pkt` $\to$ `send_pkt`）。
2. 一个条件错误分支上的内存泄漏。

```c
// src/pkt_manager.c
#include <stdlib.h>

struct Packet {
    int id;
    int len;
};

struct Packet *alloc_pkt(int valid) {
    if (!valid) return NULL;
    return (struct Packet *)malloc(sizeof(struct Packet));
}

void send_pkt(struct Packet *p, int flag) {
    if (flag < 0) {
        // BUG 2 (内存泄漏): 若 p != NULL 且 flag < 0，未调用 free(p) 即返回！
        return;
    }
    // BUG 1 (空指针解引用): 若先前调用了 alloc_pkt(0)，p 可能为 NULL！
    p->id = 42;
    free(p);
}

void process_request(int ok, int flag) {
    struct Packet *pkt = alloc_pkt(ok);
    send_pkt(pkt, flag);
}
```

Infer 无需改动一行代码，直接拦截编译命令（`gcc`、`make`、`cmake`、`javac`）[51]：

```bash
# 直接拦截 gcc 编译（或使用 `infer run -- make -j4`）：
infer run -- gcc -c src/pkt_manager.c -o /tmp/pkt_manager.o

# 查看生成的完整报告：
cat infer-out/report.txt
```

**Infer 在 `infer-out/report.txt` 中报告了什么？**
* **`NULLPTR_DEREFERENCE`（或 `NULL_DEREFERENCE`）** 位于 `send_pkt`：精确展示跨函数调用轨迹：`process_request(0, ...)` $\to$ `alloc_pkt(0)` 返回 `NULL` $\to$ `send_pkt(pkt, flag)` 在 `flag >= 0` 时解引用 `p->id`！
* **`MEMORY_LEAK`** 位于 `send_pkt`：展示当 `alloc_pkt(1)` 分配内存且 `flag < 0` 时，`send_pkt` 直接返回导致已分配指针脱离作用域而未调用 `free(p)`！

*（以上全部无需任何 ACSL 注释，仅凭双向溯因 / Pulse 合成的摘要即自动发现！）*

### 2.2 在 LLVM IR 上运行 NASA IKOS（`ikos`）

Frama-C/Eva 仅支持 C 语言（经由 CIL AST），而现代航天与机器人系统往往混编 **C 与 C++**。**NASA IKOS** 通过分析由 Clang 生成的 **LLVM IR** 中间表示解决了这一限制 [41]。

考虑一个遥测控制器 `src/telemetry.c`：

```c
// src/telemetry.c
#include <stdint.h>

int compute_gain(int idx, int divisor) {
    int gains[8] = {10, 20, 30, 40, 50, 60, 70, 80};
    if (idx >= 0 && idx < 8 && divisor > 0) {
        return gains[idx] / divisor;
    }
    return 0;
}
```

下面是选择分析器（`boa` = 缓冲区溢出，`dbz` = 除零，`null` = 空指针）与抽象域的真实 IKOS 命令 [41]：

```bash
# 1. 使用区间域进行基础分析：
ikos --analyses=boa,dbz,null --domain=interval src/telemetry.c -o output_int.db

# 2. 使用复合域 Gauges + 区间 + 同余进行分析：
ikos --analyses=boa,dbz,null --domain=gauge-interval-congruence src/telemetry.c -o output_gauge.db

# 3. 按行查看报告与状态 (safe / warning / error / unreachable)：
ikos-report output_gauge.db
```

可以看到 IKOS 的 `--domain=` 参数直接对应关卡 11 的理论：在带有计数器的循环中将 `interval` 切换为 `dbm` 或 `gauge-interval-congruence`，能够减少 `warning`（等价于 Eva 中的 `Unknown`），将更多指令提升为 `safe`（`Valid`）[41]。

### 2.3 Microsoft CodeContracts / Clousot（.NET）

在 **.NET** 生态（C#、F#、VB.NET）中，**CodeContracts** 及其引擎 **Clousot** 展示了如何在不引入外部规约语言的前提下将模块化抽象解释带给企业开发者 [51]：
* 契约直接使用标准 C# 编写（`Contract.Requires(n > 0);`、`Contract.Ensures(Contract.Result<int>() >= 0);`），并直接编译进 **MSIL/CIL** 字节码的元数据中。
* **Clousot** 借助快速数值抽象域——尤其是**五边形域（Pentagons）**（结合区间 $l \le x \le u$ 与严格不等式 $x < y$，以低于三次方的复杂度捕获 `i < a.Length` 访问！）和**子多面体（Subpolyhedra）**——以及对象空值域与堆域，在 CIL 上逐方法独立完成分析 [51]。

---

## 3. 工业级分析器对比矩阵

| 工具 | 来源 / 生态 | 目标语言 / IR | 数学引擎 | 分析范围 | *Soundness* vs. 规模化权衡 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Astrée** *（理论参考）* [4] | ENS / AbsInt（商业） | 关键 C（航空） | 区间、八角形、滤波器、时钟 | 全程序（*Whole-program*） | **100% *sound***（A380 零 RTE；专有软件） |
| **Frama-C / Eva (+ WP)** [11, 48, 50] | CEA List（开源） | C (CIL) + ACSL | `cvalue`、`equality`、`gauges`、`octagon` + SMT (`WP`) | 全程序 (Eva) + 模块化 (WP) | 在假设/*stubs* 下 **sound**；极高精度 |
| **NASA IKOS** [41] | NASA Ames（开源） | C / C++ (**LLVM IR**) | 基于 C++ 的区间、同余、DBM、Gauges | 全程序 / 过程间 | 在 LLVM 内存模型内 **sound** |
| **Meta Infer** [3, 51] | Meta（开源） | C, C++, Java, Obj-C (SIL) | 分离逻辑 + **双向溯因** + *Pulse* | **组合式与增量式** | 可扩展至**数千万行代码**；几乎零误报（可能存在漏报） |
| **CodeContracts / Clousot** [51] | Microsoft Research | .NET / C# (MSIL/CIL) | 区间、五边形、子多面体、堆域 | 按方法模块化分析 | 在 C# 契约与 .NET 规模化之间取得平衡 |

---

## 4. 常见陷阱与工程误区

* **指望 Meta Infer 提供完全无 Bug（*Soundness*）证明：** 为了消除 CI/CD 中的告警噪音，Infer 侧重于组合式分析与下近似引擎（*Pulse*）[3, 51]，因此 **Infer 零告警并不等同于认证无 RTE**。对于安全关键认证（DO-178C / 航天），必须使用 **Frama-C/Eva (+ WP)** 或 **IKOS**。
* **向 IKOS 传入经优化的 Bitcode（`-O2`/`-O3`）：** 如果使用 `clang -O2 -emit-llvm` 编译 C/C++，优化器可能已经以*未定义行为*为由**删掉了**防御性检查（例如因有符号溢出属于 UB 而删除 `if (x + 1 < x)`！）。务必分析未优化代码（`-O0` 或直接将 `.c`/`.cpp` 传给 `ikos`）。
* **无建模外部函数导致的误报：** 无论是 Infer 还是 IKOS，调用无源码的外部库（或特定系统调用 *syscalls*）均依赖工具内置的库模型；在解读告警前，请先确认对应外部函数是否具备默认模型。

---

## 5. 实践实验（第 24 周 — 第 2 部分 / 第四阶段里程碑）

1. **Frama-C（Eva + RTE + WP）收官整合：** 确保第 23/24 周的关键 C 模块拥有无未解释 `Unknown` 的 `-report` 汇总报告，并记录完整的可信计算基（ACSL *stubs*、`-machdep`、内存模型）。
2. **Meta Infer 与/或 NASA IKOS 实战：**
   * 在第 2.1 节的 `src/pkt_manager.c` 示例上运行 `infer run -- gcc -c src/pkt_manager.c`（通过原生包或 Infer 官方 Docker 容器），检查 `infer-out/report.txt`，验证无需任何人工注解即可检出过程间空指针解引用与内存泄漏的完整调用轨迹 [51]。
   * 同时（或通过 IKOS Docker 镜像）运行 `ikos --analyses=boa,dbz,null --domain=gauge-interval-congruence src/telemetry.c`，对比 `ikos-report` 与 Frama-C/Eva 的输出差异 [11, 41]。

---

## 参考文献

> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[41]** CS615: Formal Specification and Verification of Programs — IIT Bombay ([Link](https://www.cse.iitb.ac.in/~supratik/courses/cs615/))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))
> * **[51]** NYU, CIMS, CSCI-GA.3140-001, Spring 2019, Abstract Interpretation — Patrick Cousot ([Link](https://cs.nyu.edu/~pcousot/courses/spring19/CSCI-GA.3140-001/))

---

## 导航

* **上一篇：** [03 — 混合协同：Eva + WP 消除残留告警](./03-hybrid-eva-and-wp.md)
* **返回上级：** [关卡 12 索引](./README.md)
* **下一阶段：** [第五阶段 — 关卡 13：组合等价性、符号仿真与向软件验证的过渡 →](../../phase-5/stage-13/README.md)
