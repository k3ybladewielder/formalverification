# 04 — 拓宽（Widening）、窄化（Narrowing）、状态划分与下近似

[关卡 11 索引](./README.md) | [上一篇：03 — 抽象域谱系：非关系型与关系型抽象域](./03-abstract-domains-spectrum.md) | [下一关卡：01 — 航空航天背景与 Frama-C/Eva 架构 →](../stage-12/01-frama-c-eva-architecture.md)

---

在上一模块中，我们看到**区间域**仅用两个数字 $[l, u]$ 就能表示无穷多个整数集合。然而，这种表达能力带来了一个严重的操作风险：**区间格不满足升链条件（ACC）**[3, 43]。我们可以构造出无限递增链：

$$[0, 0] \sqsubset^\sharp [0, 1] \sqsubset^\sharp [0, 2] \sqsubset^\sharp [0, 3] \sqsubset^\sharp \dots$$

在带有 `while` 循环的程序中，分析器不能等上数百万步——甚至永远等下去——才让链稳定。我们需要一种机制来**加速收敛并在有限时间内保证终止**，同时不丧失 *soundness*；然后还需要另一种机制来**恢复加速过程中损失的精度** [3, 43]。最后，我们将这一经典的**过近似**范式（Cousot & Cousot）与现代的**下近似**范式（O'Hearn 的 *Incorrectness Logic*）进行对比 [3]。

---

## 核心概念与术语

### 1. 不动点加速与精化

* **拓宽算子（*Widening*, $\nabla : A \times A \to A$）：**
  一个二元算子，将上一轮迭代状态（$x$）与新候选状态（$y$）进行比较，并将任何发生增长的边界**直接外推至无穷大**（或预设的有限阈值），从而迫使循环在极少步数内稳定 [3, 43]。
  * **通俗读法：** $x \nabla y$ 读作*“$x$ 被 $y$ 拓宽”*——*“保持 $x$ 与 $y$ 之间没有变化的一端，把发生移动的那一端直接抛向 $\pm\infty$！”*
  * **直接数值示例：** $[0, 0] \nabla [0, 1] = [0, +\infty)$（下界 $0$ 保持不动，但上界从 $0$ 升到 $1$，于是直接跳至 $+\infty$）。

* **窄化算子（*Narrowing*, $\triangle : A \times A \to A$）：**
  **仅在** *widening* 收敛到一个 *sound* 后不动点**之后**才施加的算子。它引导一轮有限步的下降迭代，利用循环守卫将过宽的 $\pm\infty$ 边界替换为代码允许的真实边界 [3, 43]。
  * **通俗读法：** $x \triangle y$ 读作*“$x$ 被 $y$ 窄化”*——*“如果 $x$ 的某一端还留在无穷大（$\pm\infty$），就用 $y$ 新发现的有限端点替换它。”*
  * **直接数值示例：** $[0, +\infty) \triangle [0, 10] = [0, 10]$。

* **延迟拓宽（*Delayed Widening*）与阈值（*Thresholds*）：**
  真实分析器常用的工程启发式策略：不在循环的第 1 轮就立刻启用 $\nabla$，而是先用 $\sqcup^\sharp$ 做 $k$ 轮常规迭代（使 3–4 轮的短循环以精确结果自然终止），或者先将上界外推到从代码中提取出的常量（如数组大小 `16` 或 `256`），最后才跳向 $+\infty$。

* **状态 / 轨迹划分（*State / Trace Partitioning*）：**
  在每个程序点保留多个相互分离的抽象状态（例如将循环的第 1 轮迭代与后续迭代分开），避免过早用一次 `join` 将所有情况混为一谈 [3, 43]。

### 2. 过近似与下近似

* **过近似（*Over-Approximation* — Cousot & Cousot, 1977）：**
  保证 $\text{真实状态} \subseteq \gamma(a)$ [1, 3]。证明**不存在 Bug**（零假阴性 = *sound*），但可能存在**假阳性**（误报）。
* **下近似（*Under-Approximation* / *Incorrectness Logic* — O'Hearn, 2019+）：**
  保证 $\gamma(a) \subseteq \text{真实状态}$ [3]。以**零假阳性**（报告的每个 Bug 在实际中都可达）证明**存在 Bug**，但接受**假阴性**（可能会漏掉复杂路径）。

---

## 1. 完整逐行追踪：无 *Widening*、有 *Widening* 与有 *Narrowing*

我们在**区间域**的三种不同策略下分析同一段 C 程序：

```c
int i = 0;        // p0 -> p1 (入口)
while (i < 10) {  // p1 (循环头)
    i = i + 1;    // p2 (循环体: i < 10)
}
// p3 (出口: i >= 10)
```

每一步中，循环头 $p_1$ 处的方程都将初始入口 $[0, 0]$ 与循环体回边合并：
$$F^\sharp_{\text{header}}(I) = [0, 0] \;\sqcup^\sharp\; \Big(\big(I \sqcap^\sharp (-\infty, 9]\big) +^\sharp [1, 1]\Big)$$

### 情景 A：标准 Kleene 迭代（无 *Widening*）

从循环头在赋值 `i = 0` 后的状态 $I_0 = [0, 0]$ 出发：
1. $I_0 = [0, 0]$。循环体（$I_0 \sqcap^\sharp (-\infty, 9]$）= $[0, 0]$。执行 `i++` 后：$[1, 1]$。$I_1 = [0, 0] \sqcup^\sharp [1, 1] = [0, 1]$。
2. $I_1 = [0, 1]$。循环体 = $[0, 1]$。执行 `i++` 后：$[1, 2]$。$I_2 = [0, 0] \sqcup^\sharp [1, 2] = [0, 2]$。
3. $I_2 = [0, 2] \implies I_3 = [0, 3]$。
4. $\dots$ 每轮增长 1 个单位：$[0, 4], [0, 5], [0, 6], [0, 7], [0, 8], [0, 9] \dots$
5. **第 10 步：** $I_{10} = [0, 10]$。循环体（$[0, 10] \sqcap^\sharp (-\infty, 9]$）= $[0, 9]$。执行 `i++` 后：$[1, 10]$。$I_{11} = [0, 0] \sqcup^\sharp [1, 10] = [0, 10] = I_{10}$！

对于 `while (i < 10)` 花了 **11 轮迭代**。如果上限是 `while (i < 1000000)`，就需要 **1,000,001 轮迭代**；而如果是 `while (i < n)`（`n` 未知）或 `while (read_sensor() > 0) i++`，则**永远不会终止！**

### 情景 B：带 *Widening*（$\nabla$）的迭代——2 步收敛！

有效 *widening* 算子 $\nabla : A \times A \to A$ 的形式化定义要求 [3, 43]：
1. **覆盖性：** $\forall x, y.\; x \sqsubseteq^\sharp x \nabla y \;\land\; y \sqsubseteq^\sharp x \nabla y$。
2. **有限稳定：** 任意序列 $x_{n+1} = x_n \nabla y_{n+1}$ 必须在有限步内稳定。

在区间域上，Cousot & Cousot 的经典 *widening* 为：
$$[a, b] \nabla [c, d] = \big[\; \text{若 } c < a \text{ 则取 } -\infty \text{ 否则 } a,\quad \text{若 } d > b \text{ 则取 } +\infty \text{ 否则 } b \;\big]$$
*（且 $\bot \nabla y = y$，$x \nabla \bot = x$。）*

在 `while (i < 10) { i = i + 1; }` 上逐行执行：
* **起始（$I_0$）：** $[0, 0]$。
* **第 1 步：**
  * 循环体：$I_0 \sqcap^\sharp (-\infty, 9] = [0, 0]$。
  * 执行 `i = i + 1` 后：$[0, 0] +^\sharp [1, 1] = [1, 1]$。
  * 经 *join* 得候选：$Y_1 = [0, 0] \sqcup^\sharp [1, 1] = [0, 1]$。
  * 施加 $\nabla$：$I_1 = I_0 \nabla Y_1 = [0, 0] \nabla [0, 1]$。因为 $0 \not< 0$（下界稳定）且 $1 > 0$（上界增长！），上界跃迁至 $+\infty$：
    $$I_1 = \mathbf{[0, +\infty)}$$
* **第 2 步：**
  * 循环体：$[0, +\infty) \sqcap^\sharp (-\infty, 9] = [0, 9]$。
  * 执行 `i = i + 1` 后：$[0, 9] +^\sharp [1, 1] = [1, 10]$。
  * 经 *join* 得候选：$Y_2 = [0, 0] \sqcup^\sharp [1, 10] = [0, 10]$。
  * 施加 $\nabla$：$I_2 = I_1 \nabla Y_2 = [0, +\infty) \nabla [0, 10]$。因为 $0 \not< 0$ 且 $10 \not> +\infty$：
    $$I_2 = [0, +\infty) = I_1 \quad \textbf{(2 步即达到不动点！)}$$
* **循环出口（`i >= 10`）：**
  $$I_{\text{exit}} = [0, +\infty) \sqcap^\sharp [10, +\infty) = \mathbf{[10, +\infty)}$$

**观察收益与代价：** 仅用 **2 步**即终止（即使换成 `i < 1000000000` 也同样只需 2 步！）。并且 $[0, +\infty)$ 必定是一个 ***sound* 后不动点**（$F^\sharp([0, +\infty)) = [0, 10] \sqsubseteq^\sharp [0, +\infty)$）。然而在出口处我们得到 $i \in [10, +\infty)$ 而非 $[10, 10]$——若循环后有 `buf[i] = 0` 且数组为 `buf[11]`，就会出现**假阳性告警**！

### 情景 C：带 *Narrowing*（$\triangle$）的下降阶段——恢复 `[0, 10]` 与 `[10, 10]`！

由于 $I_{\text{wid}} = [0, +\infty)$ 已经是确认的 *sound* 后不动点（$F^\sharp(I_{\text{wid}}) \sqsubseteq^\sharp I_{\text{wid}}$），我们可以施加**窄化（*narrowing*, $\triangle$）**来收紧无穷边界，同时绝不跌破真实语义之下 [3, 43]。

有效 *narrowing* 需满足：（1）$y \sqsubseteq^\sharp x \implies y \sqsubseteq^\sharp (x \triangle y) \sqsubseteq^\sharp x$，以及（2）任意下降序列在有限步内稳定。在区间域上：

$$[a, b] \triangle [c, d] = \big[\; \text{若 } a = -\infty \text{ 则取 } c \text{ 否则 } a,\quad \text{若 } b = +\infty \text{ 则取 } d \text{ 否则 } b \;\big]$$

从 $J_0 = I_{\text{wid}} = [0, +\infty)$ 开始逐行执行：
* **Narrowing 第 1 步：**
  * 计算 $F^\sharp(J_0)$：
    * 循环体：$[0, +\infty) \sqcap^\sharp (-\infty, 9] = [0, 9]$。
    * 执行 `i = i + 1` 后：$[1, 10]$。
    * 与入口 $[0, 0]$ 做 *join*：$F^\sharp(J_0) = [0, 10]$。
  * 施加 $\triangle$：
    $$J_1 = J_0 \triangle F^\sharp(J_0) = [0, +\infty) \triangle [0, 10] = \mathbf{[0, 10]}$$
    *（因为 $a = 0 \neq -\infty$ 保留了 $0$，而 $b = +\infty$ 被替换为 $d = 10$！）*
* **Narrowing 第 2 步（检验）：**
  * $F^\sharp([0, 10]) = [0, 0] \sqcup^\sharp (([0, 10] \sqcap^\sharp (-\infty, 9]) +^\sharp [1, 1]) = [0, 10]$。
  * $J_2 = [0, 10] \triangle [0, 10] = [0, 10] = J_1$（已稳定！）。
* **循环出口（`i >= 10`）：**
  $$J_{\text{exit}} = [0, 10] \sqcap^\sharp [10, +\infty) = \mathbf{[10, 10]} \quad \text{（精确值 } i = 10\text{！）}$$

```mermaid
flowchart LR
    Init["初始循环头 I_0 = [0, 0]"] -->|"上升 + Widening (2 步)"| Wid["Sound 后不动点 [0, +inf)"]
    Wid -->|"下降 + Narrowing (1 步)"| Nar["精化后 [0, 10] -> 出口 [10, 10]"]
    Part["状态划分"] -.->|"避免标志位/if 处的过早 join"| Wid
```

> [!WARNING]
> ***Soundness* 陷阱：** 绝不能在 *widening* 阶段真正收敛到一个后不动点（$F^\sharp(x) \sqsubseteq^\sharp x$）之前就施加 *narrowing*！如果因为达到步数上限而强行中断 *widening* 并随即调用 $\triangle$，结果可能会跌到 $\text{lfp } F$ **下方**，从而破坏 *soundness* [3, 43]！此外请牢记，$\nabla$ 既不满足交换律也不单调，并且只应施加在**环路割点**（循环头）上，切勿用于普通的 `if/else` 汇合点 [43]。

---

## 2. 完整 Python 代码：区间静态分析器

下方完整脚本实现了 `Interval` 抽象域（正确处理 $\bot$、$\pm\infty$、安全的 `0 * inf`、`join`、`meet`、`widen`、`narrow` 与算术运算），并在三种策略下运行循环 `i = 0; while (i < 10) { i = i + 1; }`：

```python
import math

INF = math.inf

def safe_mul(x, y):
    return 0 if x == 0 or y == 0 else x * y

class Interval:
    def __init__(self, lo, hi):
        self.lo = lo
        self.hi = hi
        self.is_bot = (lo > hi)

    @staticmethod
    def bot():
        return Interval(1, 0)

    @staticmethod
    def top():
        return Interval(-INF, INF)

    def __eq__(self, other):
        if self.is_bot and other.is_bot:
            return True
        return (not self.is_bot and not other.is_bot and
                self.lo == other.lo and self.hi == other.hi)

    def __repr__(self):
        if self.is_bot:
            return "bot"
        lo_s = "-inf" if self.lo == -INF else str(int(self.lo))
        hi_s = "+inf" if self.hi == INF else str(int(self.hi))
        return f"[{lo_s}, {hi_s}]"

    def join(self, other):
        if self.is_bot: return other
        if other.is_bot: return self
        return Interval(min(self.lo, other.lo), max(self.hi, other.hi))

    def meet(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        return Interval(max(self.lo, other.lo), min(self.hi, other.hi))

    def widen(self, other):
        if self.is_bot: return other
        if other.is_bot: return self
        lo = -INF if other.lo < self.lo else self.lo
        hi = INF if other.hi > self.hi else self.hi
        return Interval(lo, hi)

    def narrow(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        lo = other.lo if self.lo == -INF else self.lo
        hi = other.hi if self.hi == INF else self.hi
        return Interval(lo, hi)

    def add(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        return Interval(self.lo + other.lo, self.hi + other.hi)

    def sub(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        return Interval(self.lo - other.hi, self.hi - other.lo)

    def mul(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        pts = [safe_mul(a, b) for a in (self.lo, self.hi) for b in (other.lo, other.hi)]
        return Interval(min(pts), max(pts))

def loop_step(header, limit=10):
    entry = Interval(0, 0)
    body_in = header.meet(Interval(-INF, limit - 1))
    body_out = body_in.add(Interval(1, 1))
    return entry.join(body_out), body_in

def analyze_loop(limit=10, use_widen=True, use_narrow=True):
    h = Interval(0, 0)
    step = 0
    while True:
        step += 1
        cand, body = loop_step(h, limit)
        nxt = h.widen(cand) if use_widen else cand
        if nxt == h:
            break
        h = nxt
    out_exit = h.meet(Interval(limit, INF))
    print(f"上升阶段 ({'widening' if use_widen else 'kleene'}): "
          f"循环头={h}, 循环体={body}, 出口={out_exit} ({step} 步)")
    if use_narrow:
        for _ in range(5):
            cand, body = loop_step(h, limit)
            nxt = h.narrow(cand)
            if nxt == h:
                break
            h = nxt
        _, body = loop_step(h, limit)
        out_exit = h.meet(Interval(limit, INF))
        print(f"窄化后: 循环头={h}, 循环体={body}, 出口={out_exit}")

if __name__ == "__main__":
    analyze_loop(10, use_widen=False, use_narrow=False)
    analyze_loop(10, use_widen=True, use_narrow=False)
    analyze_loop(10, use_widen=True, use_narrow=True)
```

运行该脚本时的精确输出：
```text
上升阶段 (kleene): 循环头=[0, 10], 循环体=[0, 9], 出口=[10, 10] (11 步)
上升阶段 (widening): 循环头=[0, +inf], 循环体=[0, 9], 出口=[10, +inf] (2 步)
上升阶段 (widening): 循环头=[0, +inf], 循环体=[0, 9], 出口=[10, +inf] (2 步)
窄化后: 循环头=[0, 10], 循环体=[0, 9], 出口=[10, 10]
```

---

## 3. 状态划分与 *Incorrectness Logic*（下近似）

### 3.1 轨迹划分：避免过早 *Join*

考虑一个标志变量 `init`，它用于标记缓冲区是否已在第 1 轮迭代中填充：

```c
int init = 0, buf[10], acc = 0;
for (int k = 0; k < 10; k++) {
    if (init == 0) { buf[0] = 5; init = 1; }
    acc += buf[0];
}
```

如果我们立刻将 `init = 0`（入口）与 `init = 1`（第 1 轮结束）合并，就会得到 `init in [0, 1]`，导致 `buf[0]` 在每一轮看起来都像是 `UNINITIALIZED`！借助**轨迹划分**（例如 Frama-C/Eva 中的 `-eva-slevel`），分析器会将第 1 轮迭代（`init == 0`，负责初始化 `buf[0]`）与后续迭代（`init == 1`，此时必然有 `buf[0] == 5`）分开维护 [11, 43]。

### 3.2 过近似（Cousot）vs. 下近似（*Incorrectness Logic*）

即使结合了 *narrowing* 与状态划分，过近似分析器在超大型商业代码库上仍然可能发出假阳性误报（从而引发**告警疲劳**：工程师会无视误报率高达 90% 的工具）[1, 3]。为解决这一痛点，Peter O'Hearn（2019+）形式化了**不正确性逻辑（*Incorrectness Logic*）**，将近似的方向反转过来 [3]：

考虑如下代码：
```c
int *p = maybe_null(); // 可能返回 NULL 或有效指针
if (complex_hash(x) == 42) {
    // 难以静态分析的复杂路径
}
*p = 10; // 若 p == NULL 则为缺陷！
```
* **过近似分析器（Cousot）：** 必须覆盖**所有**路径（$\text{真实状态} \subseteq \gamma(a)$）。即便 `maybe_null()` 仅在某条抽象域无法理解的不可达条件下才返回 `NULL`，分析器仍会在抽象集合中保留 `NULL` 并报告可能误报。反过来，若它报告 **0 条告警**，则证明完全不存在空指针解引用（*null dereference*）。
* **下近似分析器（*Incorrectness Logic* / Meta Pulse）：** 仅维护**被证明确实可达**的状态集合（$\gamma(a) \subseteq \text{真实状态}$）。当遇到分析代价过高的复杂分支（`complex_hash(x) == 42`）时，它可以**安全地丢弃该分支**，专注于证明了 `p == NULL` 的更短路径！如果在该路径上发现了 Bug，就必然对应一个真实输入（**0 假阳性**）；若未发现任何 Bug，则并不证明代码安全（被丢弃的分支中仍可能潜藏 Bug）[3, 51]。

| 维度 | 过近似（Cousot & Cousot, 1977） | 下近似 / *Incorrectness Logic*（O'Hearn, 2019+） |
| :--- | :--- | :--- |
| **语义包含关系** | $\text{真实语义} \subseteq \gamma(a)$ | $\gamma(a) \subseteq \text{真实语义}$ |
| **核心目标** | 证明**不存在 Bug**（安全认证） | 证明**存在真实 Bug**（无噪音 CI/CD） |
| **假阴性（漏报）** | **零**（在模型假设内——*sound*） | 可能出现（复杂路径会被剪枝） |
| **假阳性（误报）** | 可能出现（源自 *join*、*widening*、矩形盒） | **零**（每条告警都有可复现的真实轨迹） |
| **典型工具** | Astrée、Frama-C/Eva、NASA IKOS [4, 11, 41, 48] | Meta Infer（*Pulse* 引擎）[3, 51] |

---

## 4. 实践实验（第 21–22 周 — 关卡 11 交付物）

1. **扩展 Python 分析器：** 在第 2 节的 `Interval` 类中添加 `div(self, other)` 方法，处理包含零的 3 种除法情况（模块 03 第 1 节），并在 `while (i < 100) { i = i + 1; }` 上运行分析器，验证 `widening` $\to$ `[0, +inf]` 以及 `narrowing` $\to$ `[0, 100]`（出口 `[100, 100]`）。
2. **符号边界测试：** 改写代码以模拟 `i = 0; while (i < n)`（其中 `n` 作为 `[1, 100]` 输入），观察为何纯区间分析器会在 `a[i]` 上发出告警，并需要八角形域才能闭合证明 [43]。

---

## 参考文献

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[41]** CS615: Formal Specification and Verification of Programs — IIT Bombay ([Link](https://www.cse.iitb.ac.in/~supratik/courses/cs615/))
> * **[43]** The Compiler Science Behind Abstract Interpretation ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[51]** NYU, CIMS, CSCI-GA.3140-001, Spring 2019, Abstract Interpretation — Patrick Cousot ([Link](https://cs.nyu.edu/~pcousot/courses/spring19/CSCI-GA.3140-001/))

---

## 导航

* **上一篇：** [03 — 抽象域谱系：非关系型与关系型抽象域](./03-abstract-domains-spectrum.md)
* **返回上级：** [关卡 11 索引](./README.md)
* **下一关卡：** [关卡 12 — 01：航空航天背景与 Frama-C/Eva 架构 →](../stage-12/01-frama-c-eva-architecture.md)
