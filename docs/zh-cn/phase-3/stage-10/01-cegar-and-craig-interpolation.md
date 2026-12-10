# 01 — CEGAR 循环、惰性抽象与 Craig 插值（CPAchecker）

[返回关卡 10 目录](./README.md) | [下一节：02 — 时间自动机、差分约束矩阵（DBM）与 UPPAAL](./02-timed-automata-and-uppaal.md)

---

在关卡 09 中，**CBMC** 通过将循环展开至固定上限 `--unwind N` 来验证 C 代码。但试想一个包含 `while (nondet()) { ... }` 的 C 语言服务器或操作系统驱动程序，其循环次数**没有已知上界**：它可能运行 3 次、100 万次甚至无穷次！如果你运行 `cbmc --unwind 10`，它至多只能证明前 10 轮；而如果加上 `--unwinding-assertions`，CBMC 只会直接失败并报告*“循环可能超过 10 轮！”*

如何全自动地验证一个拥有**无穷**状态空间的 C 程序？包括 **SLAM**（微软）、**BLAST** 以及 **CPAchecker**（SV-COMP 竞赛的常胜冠军）在内的工具给出的革命性方案被称为 **CEGAR**（*Counterexample-Guided Abstraction Refinement*，反例引导的抽象精化）：我们先构造一个极小且高度简化的**布尔抽象**程序，每当该简化版本产生误报时，就利用数理逻辑（**Craig 插值**）自动学习*恰好*缺失的那条关键事实 [1, 5]。

---

## 核心概念与术语

### 1. 布尔抽象与虚假反例
* **谓词抽象（*Predicate Abstraction*）：** 不再追踪 32 位整数的精确数值（每个变量有 40 亿种取值！），而只跟踪一组有限的真/假判定问题，称为**谓词（predicates）**，例如 $P = \{ \text{lock == 1}, \; \text{x >= 0} \}$ [1]。若有 $m$ 个谓词，每行代码最多只有 $2^m$ 个抽象状态！
* **无漏报过近似（*Sound Over-Approximation*）：** 当某个必要谓词尚未加入 $P$ 时（例如最初 $P = \emptyset$），抽象模型会把 `if (...)` 条件视为**非确定性选择**（“两条分支都可能走！”）。因此，抽象模型包含了真实程序的**所有**行为，*外加一些实际不可能发生的额外路径*。由此带来黄金推论：若 `ERROR` 在抽象模型中不可达，它在真实 C 程序中也 **100% 不可能到达**（*soundness*）[1]！
* **虚假反例（*Spurious Counterexample*）：** 验证器在抽象模型中找到的一条通往 `ERROR` 的路径，但由于它违背了被抽象掉的变量数值约束，在真实 C 代码中**绝不可能执行** [1]。

### 2. 精化、Craig 插值与惰性抽象
* **CEGAR 循环：** 四个自动迭代的阶段：**（1）抽象**（基于当前谓词构建模型）$\to$ **（2）检测**（在抽象模型上搜索）$\to$ **（3）验证**（用 SMT 求解器检验找到的路径）$\to$ **（4）精化**（若路径虚假，则补充新谓词）[1]。
* **Craig 插值公式（Craig Interpolant）：** 经典数理逻辑定理（William Craig，1957）：若两条公式 $A$ 与 $B$ 合起来不可满足（$A \land B$ 为 **UNSAT**），则必然存在一条中间公式 $I$（即**插值公式**），它**仅使用同时出现在 $A$ 与 $B$ 中的公共变量**，且满足 $A \models I$ 与 $I \land B \models \bot$ [1]。
  * *自然语言读法：* **“$I$ 是对过去历史 $A$ 的完美摘要——它已经足够证明通往错误的未来 $B$ 是不可能的，同时又自动遗忘了过时的临时变量！”**
* **惰性抽象（*Lazy Abstraction*）与 ARG：** 与每轮 CEGAR 都推倒重来重新构建整张抽象图不同，**BLAST** 与 **CPAchecker** 等工具维护一张**抽象可达图（ARG）**，仅沿着虚假反例路径上的节点**局部**添加由 $I$ 提炼出的新谓词 [1, 5]。

---

## 1. 逐步推演完整 CEGAR 循环（10 行 C 程序示例）

让我们手工在一个带有潜在无界循环的真实 C 程序上完整运行一遍 CEGAR 循环：

```c
/* safe_loop.c — 10 linhas de código com ciclo não-limitado */
int main(void) {
    int x = 1;
    int y = 0;
    while (__VERIFIER_nondet_int()) {
        y = x + 1;
        x = y;
    }
    if (x <= 0) {
        reach_error(); /* Linha 10: Queremos provar que NUNCA chega aqui! */
    }
    return 0;
}
```
请留意为何固定步数的 *unwinding* 在此束手无策：`while` 可以执行 $0, 1, 2, \dots, 10^{9}$ 次！看看 **CPAchecker** 如何借助 CEGAR 与 Craig 插值在 2 轮内证明安全：

```mermaid
flowchart TD
    P["C 程序 + 初始精度 P = {}"] --> ABS["1. 抽象: 使用当前谓词构建 ARG"]
    ABS --> MC["2. 检测: reach_error() 在 ARG 中可达吗?"]
    MC -->|"否"| SAFE["TRUE: 程序 100% 安全!"]
    MC -->|"是: 得到路径 π"| SMT["3. SMT 验证: π 的 SSA 公式是否 SAT?"]
    SMT -->|"SAT"| BUG["FALSE: 发现附带具体输入的真实缺陷!"]
    SMT -->|"UNSAT (虚假反例!)"| CRAIG["4. Craig 插值: 在 A 与 B 间计算 I"]
    CRAIG -->|"ARG 局部精化"| ABS
```

### 第 1 轮：初始抽象（$P = \emptyset$）$\to$ 虚假反例
1. **抽象：** 从零谓词起步（$P = \emptyset$，初始抽象状态仅为 `true`）。由于对 `x` 和 `y` 一无所知，验证器把 `if (x <= 0)` 当成自由选择（“可真可假！”）。
2. **在 ARG 中检测：** 验证器立刻找到一条捷径（进入 `while` 0 次）直达错误：
   $$\pi_1 : \quad \ell_3\text{（`x = 1`）} \longrightarrow \ell_4\text{（`y = 0`）} \longrightarrow \text{退出 while} \longrightarrow \ell_9\text{ assume(`x <= 0`)} \longrightarrow \text{reach\_error()}$$
3. **在 SMT 中验证 $\pi_1$：** 按关卡 09 的方式将 $\pi_1$ 转为 SSA 形式：
   $$\underbrace{(x_0 = 1) \land (y_0 = 0)}_{A\text{（if 之前的前缀）}} \;\land\; \underbrace{(x_0 \le 0)}_{B\text{（直至错误的后缀）}}$$
   * 可满足吗？**UNSAT！**（`1 <= 0` 为假！）。因此 $\pi_1$ 是一条**虚假反例**！
4. **使用 Craig 插值精化：**
   * 我们有 $A \equiv (x_0 = 1 \land y_0 = 0)$ 与 $B \equiv (x_0 \le 0)$。
   * 公共变量交集是什么？$\text{Vars}(A) \cap \text{Vars}(B) = \{x_0\}$（注意 $y_0$ **并未**出现在 $B$ 中，因此插值公式禁止提及 $y_0$！）。
   * 计算出插值公式 $I_1$：**`x_0 >= 1`**（对应原变量 `x > 0`）。
   * 核对 Craig 三条定理 [1]：
     1. $A \models I_1$：$(x_0 = 1 \land y_0 = 0) \implies x_0 \ge 1$？**成立！**
     2. $I_1 \land B \models \bot$：$(x_0 \ge 1) \land (x_0 \le 0)$ 是 UNSAT？**成立！**
     3. $\text{Vars}(I_1) \subseteq \{x_0\}$？**成立！**
   * **ARG 局部精化：** CPAchecker 仅向从入口通往 $\ell_9$ 的这条分支节点局部添加谓词 **`x >= 1`**！现在，如果从入口直接跳过循环（0 轮），`x >= 1` 就会拦截掉 `x <= 0`！

### 第 2 轮：穿过 `while` 的新路径 $\to$ 第二个插值 $\to$ 完备证明！
1. **在 ARG 中检测：** 虽然进入 `while` 之前有了 `x >= 1`，但如果在 `while` 里转 **1 圈**呢？循环体内部（`y = x + 1; x = y;`）的节点此时精度仍为空，因此抽象模型在 `x = y` 之后丢失了关于 `x` 的信息，再次提出经过 1 轮循环的路径 $\pi_2$：
   $$\pi_2 : \quad x_0 = 1 \to y_1 = x_0 + 1 \to x_1 = y_1 \to \text{assume}(x_1 \le 0) \to \text{reach\_error()}$$
2. **在 SMT 中验证 $\pi_2$：**
   * 在 `y_1 = x_0 + 1` 之后切分公式：
     $A' \equiv (x_0 = 1 \land y_1 = x_0 + 1)$ 与 $B' \equiv (x_1 = y_1 \land x_1 \le 0)$。
   * $A' \land B'$ 为 **UNSAT**！切分边界处的公共变量为 $\text{Vars}(A') \cap \text{Vars}(B') = \{y_1\}$。
   * **`y = x + 1` 之后的边界插值：** **`y_1 >= 1`**（即 `y >= 1`，因为 $x_0 = 1 \implies y_1 = 2 \ge 1$，且 `y_1 >= 1` 与 $x_1 = y_1 \land x_1 \le 0$ 矛盾！）。
   * 在紧接着的下一步（`x = y`），插值再次回归为 **`x >= 1`**！
3. **ARG 中的不动点（覆盖 — *Covering*）：**
   * 在下一轮搜索中，执行 `x = 1` 后，位于 `while` 入口之前的节点具有抽象状态 `x >= 1`。
   * 穿过一轮 `while` 循环体回到 `while` 头部时，新节点的抽象状态依然是 **`x >= 1`**！
   * 由于绕回来的新节点状态（`x >= 1`）被循环头部的旧节点（`x >= 1`）**包含/覆盖（covered）**，CPAchecker 直接**在 ARG 中闭合环路**（*covering*）并**永久停止继续展开**！
   * `reach_error()` 彻底不可达 $\implies$ 针对 `while` 的**无穷多轮迭代**得出 **`Verification result: TRUE`**！

---

## 2. CPAchecker 实战示例（SV-COMP 规范：`lock_protocol.c`）

在年度软件验证竞赛 **SV-COMP** 中，C 程序约定使用 `__VERIFIER_nondet_int()` 表示符号化输入，并用 `reach_error()` 标记错误点。下面是 **SLAM / BLAST / CPAchecker** 最经典的锁协议基准案例 [1, 5]：

```c
/* lock_protocol.c — Protocolo de trava estilo SLAM / BLAST / CPAchecker */
extern int __VERIFIER_nondet_int(void);
extern void abort(void);
void reach_error() { abort(); }

int main(void) {
    int lock = 0;
    int new_val = __VERIFIER_nondet_int();
    int old_val;

    do {
        if (lock != 0) {
            reach_error(); /* Bug: double-lock! */
        }
        lock = 1;
        old_val = new_val;

        if (__VERIFIER_nondet_int()) {
            lock = 0;
            new_val++;
        }
    } while (new_val != old_val);

    /* Pós-condição: ao sair do ciclo, lock DEVE ser 1! */
    if (lock != 1) {
        reach_error();
    }
    return 0;
}
```

在终端运行：
```bash
cpachecker --predicateAnalysis lock_protocol.c
```
只需短短几轮 CEGAR 迭代，Craig 插值便会自动综合出两个核心谓词 `(lock == 1)` 与 `(new_val == old_val)`——精准捕捉到*“唯有 `new_val == old_val` 时才会退出循环，而这只发生在 `lock` 保持为 `1` 的分支上”*这一关联关系——最终返回 **`Verification result: TRUE`**！若将 `new_val++;` 注释掉，SMT 验证器会立即找到一条可满足路径（在 `lock == 0` 时退出循环），返回 **`Verification result: FALSE`** 并生成 `Counterexample.1.txt`。

---

## 3. 关键陷阱

1. **谓词发散（*Predicate Divergence*）：** 由于验证通用 C 程序是不可判定的（第一阶段），CEGAR 并不保证一定终止！在类似 `while (x < 1000) x++;` 的循环中，天真的插值器可能会不断学出 `x != 0`、`x != 1`、`x != 2`……把循环展开一千次直到超时！解法：将谓词分析与区间/八边形数值抽象域结合（第四阶段）[1, 5]。
2. **忘记 CPAchecker 当前激活的规约：** 默认情况下（`unreach-call.prp`），`--predicateAnalysis` **仅**检查 `reach_error()` 是否可达——除非你显式传入 `no-overflow.prp` 或 `valid-memsafety.prp` 规约文件，否则它**不会**自动报告有符号整数溢出或非法指针！
3. **简化的指针别名（*Aliasing*）建模：** 若程序通过指针修改内存（`*p = 0`），路径公式必须借助数组理论或精确的指针指向分析（*points-to analysis*），否则会产生错误结果。

---

## 4. 实验指导（第 19 周）

基于第 19 周实验安排 [1, 5]：

1. **运行 CPAchecker：**
   * 安装 **CPAchecker**（需 Java 17+），分别执行 `cpachecker --predicateAnalysis lock_protocol.c` 与 `cpachecker --predicateAnalysis safe_loop.c`。
2. **检查 ARG 与插值公式：**
   * 打开 `output/` 目录，查看报告（`Report.html` 或用 Graphviz 渲染的 `ARG.dot`）。
   * 记录：(a) 共发生了多少次 CEGAR 精化；(b) 第 1 轮出现了哪条虚假路径；(c) ARG 的各个区域分别添加了哪些谓词 [1]。
3. **注入真实缺陷：**
   * 在 `lock_protocol.c` 中注释掉 `new_val++;`，重新运行 CPAchecker 并逐行阅读 `output/Counterexample.1.txt` 以确认真实缺陷轨迹。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[5]** hohieuai/awesome-formal-verification - GitHub.

---

## 导航

* **顶部：** [返回关卡 10 目录](./README.md)
* **下一节：** [02 — 时间自动机、差分约束矩阵（DBM）与 UPPAAL](./02-timed-automata-and-uppaal.md)
