# 03 — 命题归结演算（Resolution Calculus）

[关卡目录](./README.md) | [上一篇：02 — 电路与控制流的命题逻辑建模](./02-circuits-and-control-modeling.md) | [下一篇：04 — 可判定性边界与形式化验证谱系](./04-decidability-and-verification-spectrum.md)

---

在模块 01 中我们看到，若通过构造完整真值表来检验一个含 100 个变量的公式是否为 UNSAT，需要检测 $2^{100}$ 行——比地球上的原子总数还要多。然而，只要一个子句集包含 `p`、`¬p ∨ q` 和 `¬q`，人类只需瞄一眼就能在 2 秒钟内发现矛盾，根本无需检验其余 98 个变量！

如何教会机器仅通过操纵**语法**（子句中的符号）来洞察矛盾，而无需枚举真值表的每一行？经典答案就是**归结规则（Resolution Rule）**（Robinson, 1965；基于 Davis–Putnam, 1960），它既是现代 SAT 求解器（CDCL）也是自动一阶定理证明器背后的推理引擎 [18]。

---

## 核心概念与术语

* **子句（$C$）：** 文字的析取（逻辑或），在实践中视为无重复元素的集合：例如 $\{p, \neg q, r\}$ 表示 $(p \lor \neg q \lor r)$。
* **单位子句（*Unit Clause*）：** 仅含**一个**文字的子句，如 $(p)$ 或 $(\neg q)$。如果它是问题的一部分，我们就必须强制该文字为真！
* **空子句（$\square$ 或 $\bot$）：** 不含任何文字（`0` 个文字）的子句。由于析取式为真要求*至少有一个*文字为真，零个文字的析取**恒为假**（$\bot$）。推导出 $\square$ 意味着证明了绝对矛盾。
* **互补文字（Complementary Literals）：** 正原子命题 $p$ 及其否定 $\neg p$。两者绝不可能同时为真。
* **归结式（Resolvent）：** 当我们合并两条父子句并消去一对互补文字后产生的新子句。
* **语法推导（$S \vdash C$）：** 读作“从子句集 $S$ 出发，可以通过应用机械推理步骤推导出子句 $C$”。注意它与 $S \models C$（“每当 $S$ 在真值表语义下为真时，$C$ 也必然为真”）的区别。
* **健全性（*Soundness*）：** 保证推理规则不会凭空编造谬误：若 $S \vdash C$，则必有 $S \models C$。
* **反驳完备性（Refutational Completeness）：** 保证该方法不会遗漏任何矛盾：若 $S$ 不可满足（$S \models \bot$），则必然存在有限步推导能够到达空子句（$S \vdash \square$）。
* **重言式子句：** 同时包含 $p$ 与 $\neg p$ 的子句（如 $p \lor \neg p \lor q$）。由于它在任何赋值下恒为真，不提供任何约束力，可以直接丢弃。
* **子句包含（*Subsumption*）：** 如果我们已经拥有更短的子句 $(p)$ 且同时存在 $(p \lor q)$，那么 $(p \lor q)$ 是冗余的（既然 $p$ 已经必须为真，“$p$ 或 $q$”自然自动成立），可以将其删除。
* **纯文字消除（Pure Literal Elimination）：** 若某个原子 $x$ 在整个子句集中仅以正文字形式出现（从未出现过 $\neg x$），我们可以安全地令 $x = \top$，并删除所有包含 $x$ 的子句。

---

## 1. 归结规则及其语义合理性

给定两条分别包含互补对 $p$ 与 $\neg p$ 的子句，我们用分式形式写出推理规则（横线上方为前提，下方为结论）：

$$\frac{C_1 \lor p \qquad C_2 \lor \neg p}{C_1 \lor C_2} \quad (\text{对 } p \text{ 归结})$$

**如何用通俗语言阅读：** “如果我们知道（$C_1$ 或 $p$）为真，同时还知道（$C_2$ 或非-$p$）为真，那么（$C_1$ 或 $C_2$）必定为真。”

**小型具体示例：**
若已知 $(\neg \text{下雨} \lor \text{湿滑})$ 和 $(\text{下雨} \lor \text{寒冷})$，我们对 `下雨`（第 1 条中为负、第 2 条中为正）执行归结，得出 $(\text{湿滑} \lor \text{寒冷})$。

### 为什么该规则是 *Sound*（绝不说谎）的？
取任意一个同时满足两条前提的赋值 $\nu$：
* **情况 1：** 若 $\nu(p) = \top$，则 $\nu(\neg p) = \bot$。为了使第二条前提 $(C_2 \lor \neg p)$ 为真，$C_2$ **必须**为真！
* **情况 2：** 若 $\nu(p) = \bot$，则为了使第一条前提 $(C_1 \lor p)$ 为真，$C_1$ **必须**为真！
无论 $p$ 取这两种可能中的哪一种，$C_1$ 和 $C_2$ 至少有一个为真——因此 $(C_1 \lor C_2)$ 恒为真。

### 致命错误：为什么绝不能一次性归结 2 个文字！
考虑两条子句 $A = (p \lor q)$ 与 $B = (\neg p \lor \neg q)$。初学者非常容易犯的一个错误是同时看到 $p / \neg p$ 和 $q / \neg q$，便试图**一次性消去两对互补文字**从而直接得出空子句 $\square$！

这是**完全非法**的：子句集 $\{(p \lor q), (\neg p \lor \neg q)\}$ 显然是 **SAT**（只需取 $p = \top$ 且 $q = \bot$，两条子句就同时为真！）。归结规则规定每步**只能消去恰好一对**互补文字：
* 若对 $p$ 归结，剩下 $(q \lor \neg q)$——一条毫无用处的重言式！
* 若对 $q$ 归结，剩下 $(p \lor \neg p)$——另一条毫无用处的重言式！
我们永远推不出 $\square$，这恰恰符合语义事实。

---

## 2. 多组完整分步推导示例

### 示例 A：线性反驳（安全策略 / 蕴含链）
假设我们要证明从前提 $\{p \rightarrow q,\; q \rightarrow r,\; p\}$ 必然能推出 $r$。我们将待证结论取反（$\neg r$），并全部化为 CNF：
* $C_1: (\neg p \lor q)$
* $C_2: (\neg q \lor r)$
* $C_3: (p)$
* $C_4: (\neg r)$ *（待证结论的否定）*

归结步骤：
1. 将 $C_1: (\neg p \lor q)$ 与 $C_3: (p)$ 对 $p$ 归结 $\implies R_1: (q)$。
2. 将 $R_1: (q)$ 与 $C_2: (\neg q \lor r)$ 对 $q$ 归结 $\implies R_2: (r)$。
3. 将 $R_2: (r)$ 与 $C_4: (\neg r)$ 对 $r$ 归结 $\implies \square$ *（空子句！）*。

```mermaid
flowchart TD
    C1["C1: ¬p ∨ q"] --> R1["R1: q (对 p 归结)"]
    C3["C3: p"] --> R1
    R1 --> R2["R2: r (对 q 归结)"]
    C2["C2: ¬q ∨ r"] --> R2
    R2 --> Bot["⊥ 空子句 (对 r 归结)"]
    C4["C4: ¬r"] --> Bot
```

抵达 $\square$ 证明了 $\{C_1, C_2, C_3, C_4\}$ 是 UNSAT，因而 $\{p \rightarrow q, q \rightarrow r, p\} \models r$ [18]。

### 示例 B：单位归结失败但一般归结胜出的情形
**单位归结（Unit Resolution）** 要求两条父子句中至少有一条是单位子句（长度为 1）。它速度极快（构成了 SAT 引擎中*布尔约束传播* / BCP 的基础），但**并不完备**。请看下面这个不含任何单位子句的经典公式：

$$S = \big\{\; C_1: (p \lor q),\quad C_2: (p \lor \neg q),\quad C_3: (\neg p \lor q),\quad C_4: (\neg p \lor \neg q) \;\big\}$$

| 步骤 | 父子句 | 归结原子 | 生成的归结式 | 备注 |
| :---: | :--- | :---: | :--- | :--- |
| **1** | $C_1: (p \lor q)$ 与 $C_2: (p \lor \neg q)$ | $q$ | $R_1: (p)$ | 单位归结**无法**迈出这一步！ |
| **2** | $C_3: (\neg p \lor q)$ 与 $C_4: (\neg p \lor \neg q)$ | $q$ | $R_2: (\neg p)$ | 合并重复文字（$\neg p \lor \neg p = \neg p$） |
| **3** | $R_1: (p)$ 与 $R_2: (\neg p)$ | $p$ | **$\square$（空子句）** | 完全矛盾：$S$ 为 UNSAT！ |

### 示例 C：CDCL 如何利用归结学习子句
为了把理论与现代 SAT 求解器的真实运行机制（关卡 03）联系起来，假设一个 CDCL 引擎正在分析以下子句：
* $C_1: (\neg a \lor \neg b \lor c)$
* $C_2: (\neg c \lor d)$
* $C_3: (\neg c \lor \neg d)$

当求解器尝试猜测 $a = \top$ 且 $b = \top$ 时，它沿约束链级联推导出 $c = \top$（由 $C_1$）、$d = \top$（由 $C_2$），随即与 $C_3$（$\neg d$）发生冲突！CDCL 如何确保不再重犯这个错误？它沿着冲突路径**逆向执行归结**：
1. 将 $C_2: (\neg c \lor d)$ 与 $C_3: (\neg c \lor \neg d)$ 对 $d$ 归结 $\implies R_1: (\neg c)$。
2. 将 $C_1: (\neg a \lor \neg b \lor c)$ 与 $R_1: (\neg c)$ 对 $c$ 归结 $\implies R_2: (\neg a \lor \neg b)$。
这条新子句 $(\neg a \lor \neg b)$ 就是**学习子句（*learned clause*）**：它为后续整个搜索过程记录了“$a$ 和 $b$ 绝不能同时为真”这一约束 [18]！

### 示例 D：用反驳证明验证防火墙策略
设想一条包含 4 条子句的路由器规则：
1. $F_1: (\neg \text{外部} \lor \neg \text{端口22} \lor \text{拦截})$ *（来自外部且访问 22 端口的流量必须拦截）*
2. $F_2: (\neg \text{拦截} \lor \neg \text{放行})$ *（被拦截的数据包绝不被放行）*
3. $F_3: (\text{外部})$ *（数据包来自外部）*
4. $F_4: (\text{端口22})$ *（数据包请求 22 端口）*
我们要证明 `¬放行` 必然成立，于是加入其否定 $F_5: (\text{放行})$ 并归结：
* 第 1 步：$F_1$ 与 $F_3$（对 `外部`）$\implies R_1: (\neg \text{端口22} \lor \text{拦截})$。
* 第 2 步：$R_1$ 与 $F_4$（对 `端口22`）$\implies R_2: (\text{拦截})$。
* 第 3 步：$R_2$ 与 $F_2$（对 `拦截`）$\implies R_3: (\neg \text{放行})$。
* 第 4 步：$R_3$ 与 $F_5$（对 `放行`）$\implies \square$！策略**得证**！

### 证明证书（DRAT / LRAT）——如何信任 SAT 求解器？
如果一个复杂的 SAT 求解器（包含数万行高度优化的 C++ 代码）对航空电子关键电路输出了 `UNSAT`，我们如何确认求解器本身没有 bug？现代求解器能够输出一份**证明证书（Proof Certificate）**（**DRAT** 或 **LRAT** 格式），它本质上就是逐步记录的归结链与冗余子句删除日志！一个结构简单、独立的小型程序（证书校验器）可以在多项式时间内逐行核查整条推导链直至 $\square$ [18]。

---

## 3. 搜索优化：重言式消除与 *Subsumption*

如果盲目地对所有子句对执行归结，子句数量会失控暴涨。两条剪枝规则可以在**不损失完备性**的前提下保持子句集精简：
1. **重言式丢弃：** 如果一条归结式同时包含 $x$ 与 $\neg x$（如 $p \lor \neg p \lor q$），它恒为真，对推导 $\square$ 毫无帮助——立即丢弃。
2. **子句包含（*Subsumption*）：** 若已存在 $C = (p)$ 和 $D = (p \lor q)$，记作 $C \subseteq D$（“$C$ 包含 $D$”）。任何满足 $C$ 的赋值都必然自动满足 $D$，因此可以从内存中直接删掉 $D$！在证明意义上，$C$ 更强，能更快产生更短的归结式。
   * *具体示例：* 假设子句库中有 $\{(p),\; (p \lor q \lor r),\; (\neg p \lor s)\}$。若无 *subsumption*，引擎会浪费时间把 $(p \lor q \lor r)$ 和 $(\neg p \lor s)$ 归结生成无用的 $(q \lor r \lor s)$！启用 *subsumption* 后，$(p)$ 会当场删去 $(p \lor q \lor r)$，仅剩 $(p)$ 与 $(\neg p \lor s)$，一步直接得出 $(s)$。
3. **纯文字消除：** 若变量 $z$ 在整个子句集中仅以正文字形式出现（从未出现 $\neg z$），所有含 $z$ 的子句只需简单令 $z = \top$ 即可同时满足，从而直接移除这些子句而不影响剩余公式的可满足性。

---

## 4. 鸽巢原理（$PHP_2^3$）分步推演 + Python 实现

尽管归结演算在命题逻辑中是**反驳完备**的，但 **Haken (1985)** 证明了存在一类极其简单的公式，其最短归结证明也具有指数级长度：这就是**鸽巢原理（Pigeonhole Principle）**（$PHP_n^{n+1}$），它断言*“不可能将 $n+1$ 只鸽子放进 $n$ 个鸽巢而不让至少两只鸽子共处一巢”*。

对于 **$PHP_2^3$**（3 只鸽子 $0, 1, 2$ 放进 2 个鸽巢 $0, 1$），我们引入变量 $p_{i,j}$ 表示*“鸽子 $i$ 在鸽巢 $j$ 中”*（共 6 个变量）：
1. **每只鸽子 $i$ 都有巢**（3 条子句）：
   $A_0: (p_{0,0} \lor p_{0,1}),\quad A_1: (p_{1,0} \lor p_{1,1}),\quad A_2: (p_{2,0} \lor p_{2,1})$
2. **任何鸽巢 $j$ 都不容纳两只鸽子**（6 条子句）：
   $B_{01,0}: (\neg p_{0,0} \lor \neg p_{1,0}),\quad B_{02,0}: (\neg p_{0,0} \lor \neg p_{2,0}),\quad B_{12,0}: (\neg p_{1,0} \lor \neg p_{2,0})$
   $B_{01,1}: (\neg p_{0,1} \lor \neg p_{1,1}),\quad B_{02,1}: (\neg p_{0,1} \lor \neg p_{2,1}),\quad B_{12,1}: (\neg p_{1,1} \lor \neg p_{2,1})$

以下是将这 3 只鸽子逐步归约为矛盾的前几步具体推演：
* 第 1 步：$A_0$ 与 $B_{01,0}$（对 $p_{0,0}$）$\implies R_1: (p_{0,1} \lor \neg p_{1,0})$ *“要么鸽子 0 在巢 1，要么鸽子 1 不在巢 0”*。
* 第 2 步：$A_1$ 与 $B_{01,1}$（对 $p_{1,1}$）$\implies R_2: (p_{1,0} \lor \neg p_{0,1})$。
* 第 3 步：$R_1$ 与 $B_{02,1}$（对 $p_{0,1}$）$\implies R_3: (\neg p_{1,0} \lor \neg p_{2,1})$。
* 第 4 步：$A_2$ 与 $B_{12,0}$（对 $p_{2,0}$）$\implies R_4: (p_{2,1} \lor \neg p_{1,0})$。
* 第 5 步：$R_3$ 与 $R_4$（对 $p_{2,1}$）$\implies R_5: (\neg p_{1,0})$ *（迫使鸽子 1 离开巢 0！）*。将 $(\neg p_{1,0})$ 与 $A_1$ 结合立得 $(p_{1,1})$——由此引发级联冲突，鸽子 0 与鸽子 2 最终在巢 1 相撞，推导出 $\square$！

### 为什么同一规则在 SMT 中极快？（归结 vs. 算术）
对比证明 $N+1$ 只鸽子放不进 $N$ 个鸽巢随着 $N$ 增大时的计算开销：

| 实例 | 布尔变量数 | CNF 子句数 | 纯归结演算步数 | SMT 步数（线性计数） |
| :--- | :---: | :---: | :---: | :---: |
| **$PHP_2^3$** | 6 | 9 | 数百步（约测试 400 次） | 1（$1+1+1 \le 2 \Rightarrow \bot$） |
| **$PHP_3^4$** | 12 | 22 | 数千步 | 1（$1+1+1+1 \le 3 \Rightarrow \bot$） |
| **$PHP_{15}^{16}$** | 240 | 1,816 | **指数级**（卡死数小时！） | **毫秒级** |

这张表精准揭示了纯命题逻辑的边界：当问题涉及**计数或整数算术**时，命题归结不得不通过比特组合“手工重新发明算术”——这正是第二阶段跃迁至 SMT 理论的直接动因 [4, 18]。

下面是一个完整的 Python 命题归结求解器（带有重言式消除与 *subsumption*），可自动反驳 $PHP_2^3$：

```python
from itertools import combinations

Clause = frozenset[int]  # DIMACS 风格整数文字：p > 0, ¬p < 0

def is_tautology(c: Clause) -> bool:
    return any(-lit in c for lit in c)

def resolve_pair(c1: Clause, c2: Clause) -> list[Clause]:
    resolvents: list[Clause] = []
    for lit in c1:
        if -lit in c2:
            # 每次仅消去恰好一对互补文字
            res = (c1 - {lit}) | (c2 - {-lit})
            if not is_tautology(res):
                resolvents.append(frozenset(res))
    return resolvents

def add_with_subsumption(clauses: set[Clause], new_c: Clause) -> bool:
    if any(existing <= new_c for existing in clauses):
        return False  # 已存在更强的子句（其真子集或相等）
    clauses -= {existing for existing in clauses if new_c < existing}
    clauses.add(new_c)
    return True

def resolution_refute(initial: list[Clause]) -> tuple[bool, int]:
    clauses: set[Clause] = set()
    for c in initial:
        if not is_tautology(c):
            add_with_subsumption(clauses, c)
    steps = 0
    while True:
        new_resolvents: set[Clause] = set()
        current = sorted(clauses, key=len)  # 优先处理短子句
        for c1, c2 in combinations(current, 2):
            for res in resolve_pair(c1, c2):
                steps += 1
                if len(res) == 0:  # 推导出空子句！
                    return True, steps
                new_resolvents.add(res)
        added = sum(add_with_subsumption(clauses, r) for r in new_resolvents)
        if added == 0:
            return False, steps  # 无矛盾饱和 -> SAT

def build_php(pigeons: int, holes: int) -> list[Clause]:
    var = lambda p, h: p * holes + h + 1
    cls = [frozenset(var(p, h) for h in range(holes)) for p in range(pigeons)]
    for h in range(holes):
        for p1, p2 in combinations(range(pigeons), 2):
            cls.append(frozenset({-var(p1, h), -var(p2, h)}))
    return cls

if __name__ == "__main__":
    unsat_ex, s1 = resolution_refute([
        frozenset({1, 2}), frozenset({1, -2}),
        frozenset({-1, 2}), frozenset({-1, -2}),
    ])
    print(f"示例 B（无单位子句）: UNSAT={unsat_ex}, 测试归结式数量={s1}")
    unsat_php, s2 = resolution_refute(build_php(pigeons=3, holes=2))
    print(f"PHP_2^3（3 只鸽子进 2 个巢）: UNSAT={unsat_php}, 测试归结式数量={s2}")
```

如果你尝试在这个纯广度饱和算法上运行 `build_php(5, 4)`，就会迅速看到子句数量暴涨——这再次说明了为什么我们需要冲突驱动子句学习（CDCL）以及 SMT 中的算术理论（在 SMT 中 $5 > 4$ 可在 $O(1)$ 内判定）[4, 18]。

---

## 实验指导

1. 在纸上画出示例 B $\{(p \lor q), (p \lor \neg q), (\neg p \lor q), (\neg p \lor \neg q)\}$ 完整反驳证明的有向无环图（DAG）。
2. 手工验证在示例 B 中仅使用**单位归结**时究竟卡在哪一步，并与一般归结进行对比。
3. 针对 $PHP_2^3$ 与 $PHP_3^4$ 运行上述 Python 代码，记录在找到 $\square$ 之前共生成并测试了多少条归结式。
4. 临时禁用 `add_with_subsumption`（将其替换为直接 `clauses.add`），观察在 $PHP_2^3$ 找到 $\square$ 之前多测试了多少条子句。
5. 扩展 `resolution_refute` 函数，使其同时返回**证明轨迹**（一个字典 `parent[res] = (c1, c2)`），并仅回溯重构出抵达空子句 $\square$ 所需的必要推导步骤。

---

## 参考文献

* **[4]** John Harrison — *Formal verification* (University of Cambridge).
* **[18]** *Automated Reasoning* — Stanford Encyclopedia of Philosophy（归结演算与自动推理）。