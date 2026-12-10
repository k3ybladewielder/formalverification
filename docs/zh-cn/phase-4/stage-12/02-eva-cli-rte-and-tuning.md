# 02 — CLI 工作流、ACSL 桩函数、RTE 插件与 Eva 调优

[关卡 12 索引](./README.md) | [上一篇：01 — 航空航天背景与 Frama-C/Eva 架构](./01-frama-c-eva-architecture.md) | [下一篇：03 — 混合协同：Eva + WP 消除残留告警](./03-hybrid-eva-and-wp.md)

---

将 **Frama-C/Eva** 应用于真实世界的 C 代码——包含多个头文件（`.h`）、预处理器宏、调用无可用源码的硬件驱动，以及遍历数组的循环——需要一套可复现的**命令行（CLI）工作流** [11, 49]。一开始就打开图形界面会隐藏编译参数，并阻碍 CI/CD 自动化集成。

本模块通过一个包含外部指针与环形缓冲区的真实 C 控制器模块，提供**完整分步教程**，精确演示如何配置 `-cpp-extra-args`、编写 **ACSL 桩函数（stubs）**、保存分析会话（`-save`）、检查 **`-rte`** 生成的精确断言，并对比调优 `-eva-slevel`、`-eva-partition-history` 与 `-eva-domains`（`equality`、`gauges`、`octagon`）前后的 **`-eva`** 运行结果 [11, 48, 49]。

---

## 核心概念与术语

### 1. 真实 C 代码准备与 ACSL 桩函数

* **`-cpp-extra-args="..."`：**
  在分析任何 C 代码之前，Frama-C 会先运行预处理器（`cpp` / `gcc -E`）来展开 `#include` 与 `#define`。参数 `-cpp-extra-args` 用于完全复现项目 `Makefile` 中的编译选项（如 `-I./include`、`-DSENSOR_MODE=1`）[49]。
* **ACSL 桩函数（替代契约）：**
  当程序调用一个没有函数体源码的外部函数（例如二进制驱动或板级寄存器接口 `read_adc(&ok)`）时，分析器无法凭空猜测该函数的行为。**ACSL *stub*** 是直接写在 `.h` 声明正上方的特殊注释 `/*@ ... */`，用来告知 Eva [49]：
  * `requires <cond>;` — 调用方在调用前必须保证的条件（例如 `\valid(ok)` = “指针 `ok` 指向有效的可写内存”）。
  * `assigns <regions>;` — 外部函数被允许修改的**唯一**内存位置（例如 `assigns *ok;` 或 `assigns \nothing;`）。
  * `ensures <cond>;` — 返回值（`\result`）与被修改的内存在函数返回时所满足的保证（例如 `0 <= \result <= 4095`）。
* **`-save <file.sav>` 与 `-load <file.sav>`：**
  将完整的会话状态（CIL 标准化 AST、契约与 Eva 结果）保存至二进制文件 `.sav`，从而支持串联多个分析阶段或稍后再加载到可视化界面中进行审查 [49]。

### 2. RTE 断言生成与 Eva 调优杠杆

* **RTE 插件（`-rte`）：**
  将 C 语言中每处隐含危险的操作显式转换为一条 ACSL 断言（`/*@ assert rte: ...; */`），并直接插入 AST 中对应指令的前方 [11]。
* **`-eva-slevel N`（语义状态划分）：**
  允许 Eva 在通过 $\sqcup^\sharp$ 合并状态前，于每个程序点最多保留 $N$ 个相互分离的抽象状态。它可以自动展开短循环并防止过早 *join* [11, 49]。
* **`-eva-partition-history K`：**
  通过记住最近经过的 $K$ 个分支（`if/else`）来分离抽象状态，从而保持诸如 `if (ok) *p = 1;` 之类的路径相关性 [11]。
* **`-eva-domains <list>`：**
  在基础 `cvalue` 域旁启用关系型抽象域：`equality`（等式 `y == x`）、`gauges`（循环中指针与计数器的仿射关系）以及 `octagon`（$\pm x \pm y \le c$）[11]。

---

## 1. 真实 C 代码分步教程

考虑一个由两个文件组成的嵌入式模块：外部传感器头文件（`include/sensor.h`）以及包含环形缓冲区与循环的控制器（`src/ring_filter.c`）。

### 第 1 步：编写 ACSL 桩函数（`include/sensor.h`）

```c
// include/sensor.h
#ifndef SENSOR_H
#define SENSOR_H
#include <stdint.h>

#define WIN_SIZE 8

/*@
  requires \valid(status_ok);
  assigns *status_ok;
  ensures *status_ok == 0 || *status_ok == 1;
  ensures 0 <= \result <= 4095;
*/
uint16_t read_adc_sample(int *status_ok);

#endif
```

**为何 *stub* 的每一行都对 *soundness* 至关重要？**
* 如果省略 `requires \valid(status_ok);` 与 `assigns *status_ok;`，Eva 将无从得知 `read_adc_sample` 究竟修改了 `*status_ok`、全局变量还是毫无修改——从而发出关键的“规约缺失”警告并假设结果为 `Top` [49]。
* **TCB（可信计算基 *Trusted Computing Base*）警示：** 如果真实硬件板卡在电气故障时可能让 `read_adc_sample` 返回 `5000`，那么写下 `ensures 0 <= \result <= 4095;` 就会使整场分析变为 **unsound**！*Stub* 必须忠实反映硬件或驱动所保证的真实界限。

### 第 2 步：C 控制器模块（`src/ring_filter.c`）

```c
// src/ring_filter.c
#include "sensor.h"

int filter_window(int n_cycles, int scale_div) {
    int buf[WIN_SIZE];
    int head = 0;
    int count = 0;
    int i;

    if (n_cycles < 1 || n_cycles > 20) return -1;
    if (scale_div < 1 || scale_div > 10) return -1;

    for (i = 0; i < n_cycles; i++) {
        int ok = 0;
        uint16_t raw = read_adc_sample(&ok);
        if (ok) {
            buf[head] = (int)raw;
            head = (head + 1) % WIN_SIZE;
            if (count < WIN_SIZE) {
                count = count + 1;
            }
        }
    }

    if (count == 0) {
        return 0;
    }

    int sum = 0;
    for (i = 0; i < count; i++) {
        sum = sum + buf[i];
    }
    return (sum / count) / scale_div;
}
```

### 第 3 步：标准化、预处理与 `-save`

运行 Frama-C 进行预处理（`-cpp-extra-args`）、固定目标架构（`-machdep x86_64`）、指定入口函数（`-main filter_window`）并保存标准化会话：

```bash
frama-c \
  -cpp-extra-args="-I./include" \
  -machdep x86_64 \
  -main filter_window \
  src/ring_filter.c \
  -save parsed.sav
```

*（注：针对 32 位 ARM 微控制器，请将 `-machdep x86_64` 替换为 `-machdep gcc_arm_eabi` 或 `frama-c -machdep help` 中列出的对应架构。）*

### 第 4 步：注入并打印 `-rte` 生成的精确断言

加载 `parsed.sav`，运行 `-rte` 并通过 `-then -print` 打印已注解代码 [11]：

```bash
frama-c -load parsed.sav -rte -then -print
```

下面是 RTE 插件自动注入 `src/ring_filter.c` 关键操作前方的**精确 ACSL 断言**：

```c
/* 第一个循环内部： */
/*@ assert rte: index_bound: 0 <= head; */
/*@ assert rte: index_bound: head < 8; */
buf[head] = (int)raw;

/*@ assert rte: signed_overflow: head + 1 <= 2147483647; */
head = (head + 1) % 8;

/*@ assert rte: signed_overflow: count + 1 <= 2147483647; */
count = count + 1;

/*@ assert rte: signed_overflow: i + 1 <= 2147483647; */
i ++;

/* 第二个循环内部： */
/*@ assert rte: index_bound: 0 <= i; */
/*@ assert rte: index_bound: i < 8; */
/*@ assert rte: initialization: \initialized(&buf[i]); */
/*@ assert rte: signed_overflow: sum + buf[i] <= 2147483647; */
/*@ assert rte: signed_overflow: -2147483648 <= sum + buf[i]; */
sum = sum + buf[i];

/* 返回表达式处： */
/*@ assert rte: division_by_zero: count != 0; */
/*@ assert rte: signed_overflow: sum / count <= 2147483647; */
/*@ assert rte: division_by_zero: scale_div != 0; */
/*@ assert rte: signed_overflow: (int)(sum / count) / scale_div <= 2147483647; */
return (sum / count) / scale_div;
```

*（说明：现代 Frama-C/Eva 在 `-eva` 运行期间也会在内部检查等价的运行时告警，但在 `-eva` 之前执行 `-rte` 能将每一项证明义务显式物化到 AST 中——这对于逐行审计以及将残留告警移交 WP 至关重要 [11, 50]。）*

---

## 2. 运行 Eva：调优前 vs. 调优后

```mermaid
flowchart LR
    Base["基线运行: -eva -eva-slevel 0"] -->|"buf[i] 与 sum 出现 Unknown 告警"| Diag["诊断: 循环内过早发生 join"]
    Diag --> Tune1["调优杠杆 1: -eva-slevel 32"]
    Tune1 --> Tune2["调优杠杆 2: -eva-partition-history 2"]
    Tune2 --> Tune3["调优杠杆 3: -eva-domains equality,gauges,octagon"]
    Tune3 --> Clean["最终结果: 100% Valid (0 Unknown)"]
```

### 第 1 轮 — 基线运行（无调优：`-eva-slevel 0`）

```bash
frama-c -load parsed.sav -rte -then -eva -eva-slevel 0 -save eva_base.sav
```

**基线轮次发生了什么？**
在 `-eva-slevel 0` 下，Eva 在两个循环的**第 1 轮迭代**以及 `if (ok)` 内部就立即执行 *join* $\sqcup^\sharp$。这在告警上直接导致：
1. **`\initialized(&buf[i])` 报 `Unknown`：** 在第 1 轮（`head = 0`）时仅初始化了 `buf[0]`。当在循环头发生 *join* 时，Eva 看到 `head in [0, 7]` 与 `count in [0, 8]`，但只知道 `buf` 的某些位置可能尚未写入。由于第二个循环读取 `buf[0..count-1]` 时缺少能够表明“在 `count` 增长前直到 `count - 1` 的位置都已写满”的精确关联，Eva 发出 **`Unknown: initialization: \initialized(&buf[i])`**！
2. **`signed_overflow: sum + buf[i]` 报 `Unknown`（取决于 *widening*）：** 如果第二个循环在 `count <= 8` 稳定前过早触发 *widening*，`sum` 可能在 *narrowing* 之前跃升至 `[0, +inf]`，或者在 `buf[i]` 混入 `UNINITIALIZED` 时累积不精确性！
3. **`division_by_zero: count != 0` 与 `scale_div != 0` 为 `Valid`：** 前面的守卫（`if (count == 0) return 0;` 与 `if (scale_div < 1 ...) return -1;`）已经足够让 `cvalue` 证明两者严格为正（`count in [1, 8]`、`scale_div in [1, 10]`）。

### 第 2 轮 — 调优后（`-eva-slevel`、`-eva-partition-history`、`-eva-domains`）

现在我们系统性地施加 Eva 的精度调优杠杆 [11, 49]：

```bash
frama-c -load parsed.sav -rte \
  -then -eva \
  -eva-slevel 32 \
  -eva-partition-history 2 \
  -eva-domains equality,gauges,octagon \
  -eva-split-return auto \
  -save eva_tuned.sav
```

**每个参数如何在不破坏 *soundness* 的前提下消除告警？**
1. **`-eva-slevel 32`：** 授权 Eva 在每个程序点最多保留 32 个分离状态。由于 `n_cycles <= 20` 且 `count <= 8`，第一和第二个循环在合并前都能分别跟踪精确的 `(count, buf[0..count-1] 中哪些位置已写入)` 状态对——彻底消除了 `\initialized(&buf[i])` 告警！
2. **`-eva-partition-history 2`：** 在后续分支中保持 `ok == 0` 与 `ok == 1` 两条路径分离，防止一次失败的 ADC 读取（`ok == 0`）污染已写入 `buf[head]` 的状态 [11]。
3. **`-eva-domains equality,gauges,octagon`：**
   * `octagon` 维护 $\pm i \pm \text{count} \le c$（即使在更大循环中耗尽 `slevel` 预算，也能以关系型方式证明 `i < count <= 8` 与 `0 <= head < 8`）。
   * `gauges` 以低于三次方的代价跟踪随循环迭代线性推进的计数器与指针。
   * `equality` 保留 CIL 生成的临时变量之间的符号相等关系（如 `raw` 与 `(int)raw`）。
4. **`-eva-split-return auto`：** 将返回值 `-1`、`0` 与滤波结果分开维护，以便调用方在执行 `if (ret >= 0)` 时保持高精度。

### 第 5 步：分析后可视化审查

为了检查每一行代码处的精确区间（例如确认 `sum` 处于 `[0, 32760]` = $8 \times 4095$，远小于 `2147483647`），可在 GUI 中加载已保存的会话 [49]：

```bash
frama-c-gui -load eva_tuned.sav
# 或者使用现代化的 Frama-C Web 界面：
ivette eva_tuned.sav
```

点击 *Values* 选项卡中的任意表达式，即可查看指令**执行前**与**执行后**的抽象状态；若仍有 `Unknown` 残留，也能精确定位误报最初是在哪一行产生的。

---

## 3. 常见陷阱与工程误区

* **全局粗暴设置 `-eva-slevel 100000`：** 盲目展开整个项目中的所有循环会导致时间与内存开销指数级爆炸 [11, 49]。请将全局 `-eva-slevel` 保持在适中范围（如 `16`–`50`），仅对关键函数使用 `-eva-slevel-function <fn>:<N>`，或对长循环优先启用关系型抽象域（`gauges`、`octagon`）！
* **为了“消除告警”而篡改 *Stubs*：** 绝不能把 ACSL *stub* 的 `ensures` 收紧到超出硬件或底层库真实保证的范围。过于乐观的 *stub* 会从根基上破坏整个可信计算基（TCB）[49]。
* **忘记给硬件寄存器（MMIO）加上 `volatile`：** 如果代码读取 `*(volatile uint32_t *)0x40020000`，连续两次读取可能返回不同值。请务必将寄存器指针声明为 `volatile`（并在 Frama-C 中配置对应的外部契约/规约），以防分析器误以为两次读值必然相等。
* **Frama-C 不同版本间的参数差异：** 部分辅助报告参数或短选项名在近期版本（Frama-C 27/28/29+）中可能略有变化；请始终通过 `frama-c -eva-help` 核对当前版本支持的选项。

---

## 4. 实践实验（第 23 周 — 第 2 部分）

1. 使用上述代码创建 `include/sensor.h` 与 `src/ring_filter.c`。
2. 使用 `-eva-slevel 0` 运行**第 1 轮（基线）**，在终端记录所有 `Unknown` 告警。
3. 启用 `-eva-slevel 32`、`-eva-partition-history 2` 与 `-eva-domains equality,gauges,octagon` 运行**第 2 轮（调优）**，记录性质从 `Unknown` $\to$ `Valid` 的转变过程。
4. ***Widening Delay* 拓展实验：** 将 `n_cycles <= 20` 扩大到 `n_cycles <= 1000`（超过 `-eva-slevel 32` 的预算！），观察 `octagon` + `gauges` 与 `-eva-widening-delay` 如何在循环无法完全依赖 `slevel` 展开时依然稳稳锁住 `head in [0, 7]` 与 `count in [0, 8]`！

---

## 参考文献

> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[49]** A simple Eva tutorial, part 1 — Frama-C Blog ([Link](https://www.frama-c.com/2017/03/07/A-simple-Eva-tutorial-part-1.html))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))

---

## 导航

* **上一篇：** [01 — 航空航天背景与 Frama-C/Eva 架构](./01-frama-c-eva-architecture.md)
* **返回上级：** [关卡 12 索引](./README.md)
* **下一篇：** [03 — 混合协同：Eva + WP 消除残留告警](./03-hybrid-eva-and-wp.md)
