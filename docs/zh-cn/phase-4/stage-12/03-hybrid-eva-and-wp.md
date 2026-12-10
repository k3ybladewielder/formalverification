# 03 — 混合协同：Eva + WP 消除残留告警

[关卡 12 索引](./README.md) | [上一篇：02 — CLI 工作流、ACSL 桩函数、RTE 插件与 Eva 调优](./02-eva-cli-rte-and-tuning.md) | [下一篇：04 — 大规模工业分析器：Meta Infer、CodeContracts 与 NASA IKOS](./04-industrial-analyzers-infer-ikos.md)

---

在上一模块中，我们通过调优 `-eva-slevel`、`-eva-partition-history` 以及关系型抽象域 `equality`、`gauges` 与 `octagon`，在 Frama-C/Eva 中消除了假阳性告警。然而，即便经过最精细的调优，某些告警依然可能停留在 **`Unknown`** 状态 [11, 50]。

这是因为自动数值抽象域存在一条清晰的表达力边界：它们看不见**非线性关系**（例如 $x \cdot (10 - x) \le 25$ 或 $x^2 + y^2$），也无法直接表达**针对数组元素的全称量词**（$\forall k.\; 0 \le k < n \implies a[k] \ge 0$）。反过来，如果在一个 10 万行 C 项目中仅使用演绎验证（**WP**），工程师就不得不在成百上千个循环上手工编写 `loop invariant` 与 `assigns`！Frama-C 的工业级解法是将两个世界结合起来：让 **Eva** 自动扫清约 95–99% 的 RTE，而仅针对**残留告警**与功能性契约启动 **WP**——同时严格保证证明之间**不存在循环依赖** [11, 50]。

---

## 核心概念与术语

### 1. 抽象解释与演绎证明的分界线

* **残留告警（Residual Alarm）：**
  经过 Eva 调优后状态仍为 `Unknown` 的 RTE 或 ACSL 断言，其成立原因往往需要非线性代数、全称量词或超出区间/八角形域能力的符号推理 [11, 50]。
* **WP 插件（*Weakest Precondition*）：**
  Frama-C 的 *auto-active* 演绎验证引擎（已在第二阶段关卡 05 中学习）[5, 11, 35, 50]。与 Eva（无需人工循环不变式即可前向传播数值集合）不同，WP 会将 C 函数及其 ACSL 契约翻译为一阶逻辑公式（经由 **Why3** 平台），并询问 SMT 求解器（**Alt-Ergo**、**Z3**、**cvc5**）目标性质的否定式是否不可满足。
* **性质状态汇总（*Property Status Consolidation*）：**
  Frama-C 内核中的核心机制，将多个插件的验证裁决合并到一张统一表格中 [50]。如果 Eva 证明了 48 条 RTE 断言为 `Valid` 而留下 2 条 `Unknown`，随后 WP 恰好将这 2 条证明为 `Valid`，那么最终汇总报告便显示 **50/50 `Valid`**！
* **循环依赖（*Circular Dependency*）：**
  一种严重的逻辑错误：插件 A 对性质 $P_1$ 的证明假设了 $P_2$ 为真，而插件 B 对性质 $P_2$ 的证明又反过来假设了 $P_1$。由于“A 证明 B 且 B 证明 A”可以证明任何谬论（$P \implies P$ 是重言式！），Frama-C 内核会维护一张有向依赖图，并拒绝或标记此类无基础循环（*unfounded cycles*）[50]。

---

## 1. 为何单靠 Eva 或单靠 WP 都不够？

| 评判维度 | 仅 Frama-C/Eva（抽象解释） | 仅 Frama-C/WP（演绎 / SMT） | 混合协同（Eva $\rightarrow$ WP） |
| :--- | :--- | :--- | :--- |
| **人工注解工作量** | 极低（仅需外部函数 *stubs*） | 很高（**每个**函数与循环均需 `requires`、`ensures`、`assigns`、`loop invariant`） | 仅聚焦于存在残留告警或功能性契约的函数 |
| **遗留 C 代码（强转、全局量、字节操作）** | 极佳（基于位级内存 `cvalue` 与过程间传播） | 受限于全局别名、联合体 `union` 与跨类型指针强转 | 由 Eva 验证底层代码；WP 专注于干净的算法函数 |
| **非线性算术 / 量词** | 较弱（遇到 `x * y` 或 `\forall k` 易报 `Unknown`） | 极强（SMT 求解器擅长多项式代数与量化数组推理） | WP 负责闭合那 1–5% 逃逸出 Eva 能力边界的复杂证明义务 [11, 50] |
| **10 万行级可扩展性** | 高（借助 `slevel` 与变量分组自动扩展） | 若无专门证明团队则难以扩展 | **最佳平衡：** ~95–99% 由 Eva 全自动完成 + 定点调用 WP 补全 |

---

## 2. 完整分步示例：非线性残留告警 + WP 消解

为了看清 Eva 究竟停在哪里、WP 又是如何在无循环依赖的前提下接力完成证明的，考虑如下 C 程序（`src/hybrid_demo.c`）：一个查找表 `LUT[26]`，其索引由二次表达式 `x * (10 - x)` 计算得出（整数 `x` 在 `[0, 10]` 之间）。

从数学上看，在 $[0, 10]$ 上，抛物线 $f(x) = x(10 - x) = 10x - x^2$ 在两端（$x=0$ 或 $x=10$）取得最小值 $0$，并在正中（$x = 5 \implies 5 \times 5 = 25$）取得**最大值 $25$**。因此，针对 `int lut[26]` 访问 `lut[idx]` **100% 安全**！

```c
// src/hybrid_demo.c
#include <stdint.h>

static int LUT[26];

/*@
  assigns LUT[0..25];
  ensures \forall integer k; 0 <= k < 26 ==> 0 <= LUT[k] <= 1000;
*/
void init_lut(void) {
    for (int k = 0; k < 26; k++) {
        LUT[k] = k * 40;
    }
}

/*@
  requires 0 <= x <= 10;
  assigns \nothing;
  ensures 0 <= \result <= 1000;
*/
int lookup_parabola(int x) {
    int y = 10 - x;

    // 1. Eva 可轻松证明的证据断言（用于说明 Eva -> WP 传递）：
    /*@ assert eva_x_range: 0 <= x <= 10; */

    // 2. 非线性表达式（两个相关变量的乘积）：
    int idx = x * y;

    // 3. 依赖于该非线性界限 (x * (10 - x) <= 25) 的安全访问：
    return LUT[idx];
}

int main(void) {
    init_lut();
    int total = 0;
    for (int s = 0; s <= 10; s++) {
        total += lookup_parabola(s);
    }
    return total;
}
```

### 第 1 步：运行 RTE + Eva（`-eva-domains octagon`）

```bash
frama-c src/hybrid_demo.c -rte \
  -then -eva -eva-slevel 16 -eva-domains equality,octagon \
  -save out/after_eva.sav
```

**Eva 能证明什么，又不能证明什么？**
1. 在 `init_lut()` 中，借助 `-eva-slevel 16` 或 `octagon`（若 `slevel >= 26` 则可全展开），Eva 将所有 `LUT[k]` 访问与溢出检查均证为 **`Valid`**。但它**无法**证明量化后置条件 `ensures \forall integer k; 0 <= k < 26 ==> ...`（在 Eva 中仍为 `Unknown`！）。
2. 在 `lookup_parabola(int x)` 中（或当 `x` 来自外部而无法逐点全展开时）：
   * Eva 将 `eva_x_range: 0 <= x <= 10` 证为 **`Valid`**，算出 `y in [0, 10]`，且八角形域也完全知道 `x + y == 10`！
   * 然而，当两个变量相乘 `idx = x * y` 时，**无论是区间域还是八角形域都不知道二次不等式** $x(10-x) \le 25$！区间乘法直接给出 $[0, 10] \times^\sharp [0, 10] = [0, 100]$！
   * 于是，面对 RTE 注入的断言 `/*@ assert rte: index_bound: idx < 26; */`，Eva 看到 `idx in [0, 100]`，遂发出**残留告警 `Unknown`**！

### 第 2 步：利用 WP 消解残留告警与后置条件

无需为 WP 重写 `main`，我们直接加载 `out/after_eva.sav` 并仅在目标函数上启动 `-wp` [11, 50]：

```bash
frama-c -load out/after_eva.sav \
  -wp \
  -wp-fct init_lut,lookup_parabola \
  -wp-prover alt-ergo,z3,cvc5 \
  -wp-timeout 10 \
  -save out/after_eva_wp.sav \
  -then -report
```

**WP 如何在毫秒内解决该问题？**
* 对于 `lookup_parabola`，WP 生成如下 SMT 证明义务：
  $$(0 \le x \le 10 \land y = 10 - x \land idx = x \cdot y) \implies 0 \le idx < 26$$
  SMT 证明器（**Alt-Ergo** / **Z3**）能够轻松验证整数区间 $[0, 10]$ 上 $x(10-x)$ 的最大值为 $25 < 26$，从而将 `index_bound: idx < 26` 标记为 **`Valid`**！
* 对于 `init_lut`（加上 `loop invariant 0 <= k <= 26; loop invariant \forall integer j; 0 <= j < k ==> LUT[j] == j * 40; loop assigns k, LUT[0..25];`），WP 证明了量化后置条件 `\forall integer k`，并将该保证传回 `lookup_parabola` 的调用处，顺带将 `ensures 0 <= \result <= 1000` 也闭合为 **`Valid`**！
* 最后，**`-report`** 将**两个插件**的验证结果汇总到一起（`main` 由 Eva 验证 + `init_lut`/`lookup_parabola` 由 WP 闭合），呈现 **100% `Valid`**！

### 第 3 步：剖析 WP 在示例中生成的证明义务（VCs）

对于尚未深入了解 WP 内部原理的读者 [35, 50]，添加 `loop invariant` 与 `loop assigns` 之后，WP 会将 `init_lut` 翻译为**三条相互独立的证明义务（Verification Conditions, VCs）**并发送给 Alt-Ergo / Z3：
1. **循环初始化（`k = 0`）：** $(k = 0) \implies (0 \le k \le 26 \land \forall j.\; 0 \le j < 0 \implies \dots)$——由于前件为空范围，平凡成立（vacuously true）！
2. **归纳保持（`k -> k + 1`）：** 假设 $0 \le k < 26$ 且 `LUT[0..k-1]` 已存有 `j * 40`，在执行赋值 `LUT[k] = k * 40` 后，对于所有 $j < k + 1$，要么 $j < k$（由前一轮不变式保证，因为 `LUT[j]` 未被修改！），要么 $j = k$（由当前赋值直接保证！）。
3. **循环退出（`k >= 26`）：** $(0 \le k \le 26 \land k \ge 26) \implies k = 26$，于是全称不变式正好等价于后置条件 `ensures \forall integer k; 0 <= k < 26 ==> 0 <= LUT[k] <= 1000`！

与此同时，`main` 中的所有常规循环与函数调用仍旧由 Eva **零人工注解**自动完成验证！

---

## 3. 无循环依赖的证据传递（Eva $\to$ WP）

Frama-C 文献中描述了一种非常强大的工程模式：在不引入循环依赖的前提下，让 **Eva 协助 WP** [50]。

假设函数 `process(int i)` 接收一个由复杂硬件底层模块计算出的值（WP 难以直接穿透分析该底层模块），但 **Eva** 从 `main` 追踪全局数据流后，已经确信到达该点时恒有 `0 <= x <= 100`。
1. 我们在中间位置写下断言：`/*@ assert eva_bound: 0 <= x <= 100; */`。
2. **第 1 步（Eva）：** Eva 仅凭前方代码就将 `eva_bound` 证为 **`Valid`**（完全不依赖 WP 证明的任何结论！）。
3. **第 2 步（WP）：** 当分析函数的后半部分时，WP 看到 `eva_bound` 已被 Eva 标记为 `Valid`，便可安全地将其作为**已知前提假设**来消解后续的非线性公式！

```mermaid
flowchart LR
    Code["代码 + Stubs + Assert eva_bound"] -->|"第 1 步: -eva"| Eva["Eva 证明: eva_bound = Valid (不依赖 WP)"]
    Eva -->|"无环有向边 (Eva -> WP)"| WP["WP 将 eva_bound 作为假设, 证出 index_bound 与 ensures = Valid"]
    WP -->|"第 3 步: -report"| Report["有向无环图 (DAG): 100% Valid 且无循环依赖"]
```

**严禁的循环依赖反例（切勿这样做）：**
设想两条性质 $P_A$ 与 $P_B$：
* 在 `helper()` 的契约中写下 `ensures P_B: \result <= 10;`。
* **Eva** 信任该 `ensures P_B`，进而证明了调用方中的一条断言 `assert P_A`。
* 然而在用 **WP** 证明 `helper()` 时，我们却依赖了一项仅因 Eva 使用了 `P_B` 才在调用方成立的 `requires P_A;`！
这就形成了环路 $P_B \xrightarrow{\text{Eva}} P_A \xrightarrow{\text{WP}} P_B$：**双方都没有独立地把根基证出来**！Frama-C 内核会追踪依赖有向图，并将此类环路标记为未巩固（*unfounded cycles*），阻止虚假的 `Valid` 汇总 [50]。黄金法则是严格保持单向流动：**Eva 证明底层数值与内存事实 $\rightarrow$ WP 将这些事实作为前提去闭合非线性与功能性契约**。

---

## 4. Eva + WP 协同中的关键 CLI 选项

* **`-wp-fct fn1,fn2`：** 将 WP 的运行范围限制在存在残留告警或功能性契约的函数上，避免在已经被 Eva 证明干净的函数上浪费数分钟的 SMT 求解时间 [11, 50]。
* **`-wp-prop="<tag>"`：** 精确筛选交由 WP 求解的证明义务（例如 `-wp-prop="rte"` 仅聚焦 RTE 注入的告警，或 `-wp-prop="-@valid"` 跳过已经 `Valid` 的性质）。
* **`-wp-model Typed+var` / `-wp-rte`：** 设置 WP 的内存模型（默认为 `Typed`）；如果先前已经运行过 `-rte`，请避免再叠用 `-wp-rte`，以免重复生成相同断言。
* **`-then -report`：** 按函数与全局输出最终汇总报告，清晰列出多少性质由 Eva 证明、多少由 WP 证明，以及是否仍存在 `Unknown` 或 `Valid under hypotheses` [50]。

### 汇总报告输出示例（`-report`）

在 `src/hybrid_demo.c` 上依次执行第 1 步（Eva）与第 2 步（WP）后，汇总报告呈现出如下可审计摘要：

```text
[report] Computing properties status...
--------------------------------------------------------------------------------
--- Properties of Function 'init_lut'
--------------------------------------------------------------------------------
[  Valid  ] Post-condition (file src/hybrid_demo.c, line 8)
            by Wp.typed.
[  Valid  ] Assigns (file src/hybrid_demo.c, line 7)
            by Wp.typed.
[  Valid  ] Assertion 'rte,signed_overflow' (line 12)
            by Eva.
--------------------------------------------------------------------------------
--- Properties of Function 'lookup_parabola'
--------------------------------------------------------------------------------
[  Valid  ] Assertion 'eva_x_range' (line 23)
            by Eva.
[  Valid  ] Assertion 'rte,index_bound' (line 29)
            by Wp.typed.
[  Valid  ] Post-condition (file src/hybrid_demo.c, line 18)
            by Wp.typed.
--------------------------------------------------------------------------------
[report] Summary: 6 proved (Eva: 2, Wp.typed: 4), 0 unknown, 0 invalid.
```

可以看到每条性质的证明归属极其清晰：**Eva** 负责数值范围与常规访问检查（`by Eva`），而 **WP** 精准闭合非线性与全称量化义务（`by Wp.typed`），最终无任何冗余地达到 `0 unknown` 与 `0 invalid` [50]。

---

## 5. 常见陷阱与工程误区

* **调用 WP 时遗漏 `assigns` 与 `loop assigns`：** 当拥有源码时，Eva 会在内部自动推断函数与循环修改了哪些内存。而 **WP** 是严格模块化的：如果 `-wp-fct` 内的循环缺少 `loop assigns`，或者被调函数缺少 `assigns`，WP 会假设整个内存都遭到破坏，从而导致所有证明全部失败 [35, 50]！
* **内存模型冲突（`cvalue` vs. `Typed`）：** Eva（`cvalue`）按原始字节/比特建模内存，支持 `memcpy` 与 `uint8_t*` 对 `struct` 的强转。WP 默认采用 `Typed` 模型，要求强类型假设且不支持随意的 *type punning* [11, 48, 50]。请将底层驱动/序列化代码隔离在 **Eva** 专属范围内，而将强类型的数学与算法函数交由 **WP** 验证！
* **阅读 `-report` 时忽视 `Valid under hypotheses`：** 务必检查报告中是否存在 `Valid under hypotheses`（例如依赖于未在 `main` 中证出的 `requires` 或缺失 `loop assigns`）。只有当依赖图的所有根节点都已巩固闭合时，混合验证链才算真正完成 [50]。

---

## 6. 实践实验（第 24 周 — 第 1 部分）

1. **复现非线性残留告警：** 使用 `-rte -then -eva -eva-slevel 16 -eva-domains equality,octagon` 在 Frama-C 中运行 `src/hybrid_demo.c`，确认 `index_bound: idx < 26` 在 Eva 中（即使启用八角形域！）仍处于 `Unknown` 状态。
2. **WP 消解与 `-report` 审计：** 为 `init_lut` 补充循环不变式注解，运行 `-load out/after_eva.sav -wp -wp-fct init_lut,lookup_parabola -wp-prover alt-ergo,z3 -then -report`，确认所有性质转为 100% `Valid` 且无任何循环依赖警告 [11, 50]。
3. **按 Tag 过滤义务：** 测试 `-wp-prop="rte"` 或 `-wp-prop="-@valid"`，仅将 Eva 尚未解决的断言派发给 WP，测量发送至 SMT 求解器的证明义务数量减少了多少。

---

## 参考文献

> * **[5]** hohieuai/awesome-formal-verification — GitHub ([Link](https://github.com/hohieuai/awesome-formal-verification))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[35]** Introduction to C program proof with Frama-C and its WP plugin — Allan Blanchard ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))

---

## 导航

* **上一篇：** [02 — CLI 工作流、ACSL 桩函数、RTE 插件与 Eva 调优](./02-eva-cli-rte-and-tuning.md)
* **返回上级：** [关卡 12 索引](./README.md)
* **下一篇：** [04 — 大规模工业分析器：Meta Infer、CodeContracts 与 NASA IKOS](./04-industrial-analyzers-infer-ikos.md)
