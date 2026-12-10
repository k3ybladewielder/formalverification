# 04 — 量词实例化与规模扩展脆弱性

[关卡目录](./README.md) | [上一篇：03 — SMT-LIB 标准与 Z3、cvc5、Bitwuzla 实战](./03-smt-lib-z3-cvc5-bitwuzla.md) | [下一关卡：04 — 自动定理证明器（ATP） →](../stage-04/README.md)

---

在使用 Dafny、Verus 或 Frama-C 的工程师群体中，流传着一个真实且广为人知的现象：你写了一个由 Z3 验证的函数，在 **80 毫秒**内顺利通过。第二天，你仅仅把一个变量从 `idx` **重命名**为 `pos`——或者在同一个文件的另一个函数里多加了一条 `assert`——在逻辑本身一字未改的情况下，Z3 却突然卡死 **60 秒**并返回 `unknown`！

这种诡异的现象被称为**求解器不稳定性（*solver instability*）**或**蝴蝶效应（*butterfly effect*）**[6, 26]。它恰恰发生在我们离开无量词片段（`QF_*`，可判定且行为可预测）并引入**全称量词**（`forall` / $\forall$，例如*“长度为 $n$ 的数组中的所有元素均已排序”*）的边界上——此时 SMT 不得不依赖脆弱的实例化启发式算法，例如 **E-matching** [6]。

---

## 核心概念与术语

* ***Ground* 公式与量化公式：** *Ground* 公式不包含 $\forall$ 或 $\exists$（在 `SAT` 查询中，所有自由变量都等价于“存在至少一个破坏规则的取值”）。而带有 $\forall i.\, P(i)$ 的量化公式则要求 $P(i)$ 对**无穷多个** $i$ 的取值同时成立。
* **E-graph（等价图）：** 由同余闭包维护的内部数据结构，用于保存迄今为止已知的所有具体项（*ground* terms）以及哪些项彼此相等。
* **E-matching：** 最初在 Simplify 验证器中发明、并被 Z3 与 cvc5 采纳的启发式方法，用于处理 $\forall \vec{x}.\, \varphi(\vec{x})$。求解器不再盲目尝试 $0, 1, 2, \dots$ 等随机数字代入 $\vec{x}$，而是在 **E-graph** 中搜寻能够（在已知等式模下）与量词体中所选**触发模式（*trigger*）**发生句法匹配的已有项 [6]。
* **Trigger / 触发模式（`:pattern`）：** 包含所有被 $\forall$ 绑定的约束变量的子项（或一组子项，称为 *multi-pattern*），起“触发器”作用。例如，在 $\forall i.\; 0 \le i < n \rightarrow \text{select}(a, i) > 0$ 中，`select(a, i)` 是一个很好的 *trigger*：每当程序提到某个 `k` 的 `select(a, k)` 时，SMT 就将 `i := k` 代入并生成事实 `0 <= k < n -> select(a, k) > 0`。
* **Matching Loop（匹配循环）：** 一种恶性循环：每次实例化量词都会生成**新项**，而这些新项又反复触发同一个 *trigger*（$f(0) \to f(1) \to f(2) \to \dots$），从而用成千上万条无用子句塞满求解器内存，直至耗尽时间或实例预算（`qi.max_instances`）[6]。
* **MBQI（*Model-Based Quantifier Instantiation*，基于模型的量词实例化）：** 一种替代 *E-matching* 的语义策略。求解器先构造一个仅满足 *ground* 部分的候选模型 $M$；随后询问子求解器在 $M$ 中是否存在使规则 $\forall \vec{x}.\, \varphi(\vec{x})$ 失效的 $\vec{x}$。若存在这样的值 $c$，则加入实例 $\varphi(c)$ 并重新尝试；若不存在，则 $M$ 在整个定义域上成立（`sat`）[6]。
* **`unknown` 结果：** SMT 求解器的诚实回答——*“我已耗尽预算或启发式能力，既无法证明 `unsat` 也无法保证 `sat`”*——绝不能将其曲解为验证成功或程序确有缺陷。

---

## 1. 为什么“量词 + 理论”会打破可判定性

考虑将“长度为 `n` 的数组 `a` 已排序”形式化：

$$\text{Sorted}(a, n) \triangleq \forall i, j \in \mathbb{Z}.\; (0 \le i < j < n) \longrightarrow \text{select}(a, i) \le \text{select}(a, j)$$

* **通俗读法：** 我们将 `Sorted(a, n)` 定义为：对于任意两个整数索引 $i$ 与 $j$，若 $0 \le i < j < n$，则 `a[i]` 处的元素小于或等于 `a[j]` 处的元素。
* **为什么这会导致问题不可判定？** 当把算术（`LIA`）、数组（`Arrays`）和针对索引的任意量词结合起来时，数组就能够编码图灵机随时间演化的纸带或寄存器！根据停机问题 / 不完备性定理，对于任意 `AUFLIA` 公式，**不存在**能够同时做到永远正确（*sound*）、完备（*complete*）且必然终止的算法。

---

## 2. *E-matching* 对比 *MBQI*：求解器如何决定实例化什么

```mermaid
flowchart TD
    F["量化公式：forall x. P(x) + Ground 部分"] --> SPLIT{"实例化策略"}
    SPLIT -->|"句法策略：E-matching"| EGRAPH["在 E-graph 中查询 Triggers（:pattern）"]
    EGRAPH -->|"项 t 在等词模下匹配"| INST1["生成 ground 实例 P(t)"]
    INST1 -->|"若 P(t) 生成了新的可匹配项！"| EGRAPH
    SPLIT -->|"语义策略：MBQI"| MODEL["根据 Ground 部分构造候选模型 M"]
    MODEL --> CHECK["在 M 中检查：是否存在 x 使得 NOT P(x)？"]
    CHECK -->|"UNSAT"| SAT(["SAT！M 满足所有 x"])
    CHECK -->|"SAT 并给出反例 c"| INST2["添加实例 P(c) 并精化"]
    INST2 --> MODEL
```

### *Matching Loop* 的解剖
假设我们写下严格单调性公理：

$$\forall i : \mathbb{Z}.\; f(i) < f(i + 1)$$

* **通俗读法：** 对任意整数 $i$，$f(i)$ 的值严格小于 $f(i + 1)$。
* **当 *trigger* 为 `f(i)` 且 E-graph 中存在 `f(0)` 时的循环轨迹：**
  1. 第 0 代：项 `f(0)` 位于 E-graph 中，并以 $i \mapsto 0$ 匹配模式 `f(i)`。Z3 实例化出 `f(0) < f(0 + 1)`，从而在 E-graph 中创建了新项 **`f(1)`**！
  2. 第 1 代：现在 `f(1)` 位于 E-graph 中，并以 $i \mapsto 1$ 匹配 `f(i)`。Z3 实例化出 `f(1) < f(2)`，创建了 **`f(2)`**！
  3. 第 2、3、……、$N$ 代：该循环无限重复，直至触及 `smt.qi.max_instances`，用成千上万条毫无用处的子句窒息 CDCL 核心 [6]。

*不完备性提示：* 除了可能陷入死循环之外，*E-matching* 还可能**根本不被触发**！如果你需要实例化 `i = k + 1` 才能完成证明，但 E-graph 中只有 `f(k)`（而从未出现 `f(k + 1)`），*E-matching* 永远不会生成正确实例，即便公式为真也会返回 `unknown`！

---

## 3. E-matching 下蝴蝶效应（*Butterfly Effect*）的实际案例

为什么仅仅重命名一个变量或调整两条断言的顺序，就会让 Z3 从 20 毫秒飙升至超时？

考虑两条在公理上等价、但具有**两个候选 trigger**（`P(x)` 与 `Q(x)`）或在 E-graph 中包含等价项的公式：
* E-graph 中的每个顶点都有一个内部标识符（*AST ID*），它取决于创建顺序以及符号名称的哈希表。
* 当 Z3 未收到显式 `:pattern` 时，它会启发式地自动选择一个 *trigger*——而当 E-graph 中有多个项发生匹配时，它会按照与内部 ID 及启发式评分（*relevance / generation*）相关的顺序来遍历它们。
* **具体场景：** 假设我们同时拥有 `forall x. (g(x) == 0 => h(x) == 1)`、一个带有噪声的量词 `forall i. f(i) < f(i + 1)` 以及等式链 `a0 = a1`、`f(a0) = 10`。
  * **第 1 次运行（变量名为 `x`）：** 哈希 / 创建顺序使 E-matching 在耗尽 `qi.max_instances` 之前优先处理了第一个量词，从而在 **15 ms** 内找到矛盾（`unsat`）。
  * **第 2 次运行（变量重命名为 `z_idx` + 多一条无关断言）：** E-graph 中的处理顺序发生变化！处于循环中的量词 `f(i) < f(i + 1)` 抢先耗尽了全部实例化预算（`max_instances`），导致第二个量词未能及时触发——结果：**超时后返回 `unknown`**！

在真实的 Dafny/Frama-C 工程中，缓解蝴蝶效应的方法包括：（1）提供干净的 `:pattern`（不含 `+`、`*` 运算符），（2）用 `{:opaque}` 限制定义的作用域，以及（3）用**引理（lemmas）**替代长链量词（关卡 05 的主题）[6, 26]。

---

## 4. 带统计数据的 Python Z3 与 SMT-LIB 实验

下面的脚本对比了：（1）瞬间完成的 *ground* 证明，（2）带量词的数组证明，（3）受控的 *matching loop*，以及（4）开关 **MBQI** 与实例化上限的效果 [5, 6]：

```python
from z3 import (
    And, Array, ForAll, Function, Implies, Int, IntSort,
    Not, Select, Solver, sat, unknown, unsat
)


def ground_sorted_check() -> None:
    """Fragmento QF_ALIA (sem quantificadores): sempre decidivel e instantaneo."""
    s = Solver()
    a = Array("a", IntSort(), IntSort())
    for idx in range(3):
        s.add(Select(a, idx) <= Select(a, idx + 1))

    s.add(Not(Select(a, 0) <= Select(a, 3)))
    print("1) Ground check:", s.check())


def quantified_sorted_experiment() -> None:
    """Fragmento AUFLIA (com quantificadores): testa transitividade sob escala."""
    s = Solver()
    s.set("timeout", 2000)

    a = Array("a", IntSort(), IntSort())
    b = Array("b", IntSort(), IntSort())
    n = Int("n")
    i, j, k = Int("i"), Int("j"), Int("k")

    sorted_a = ForAll(
        [i, j],
        Implies(And(0 <= i, i < j, j < n), Select(a, i) <= Select(a, j)),
    )
    map_double = ForAll(
        [k],
        Implies(And(0 <= k, k < n), Select(b, k) == 2 * Select(a, k)),
    )
    sorted_b = ForAll(
        [i, j],
        Implies(And(0 <= i, i < j, j < n), Select(b, i) <= Select(b, j)),
    )

    s.add(n >= 0, sorted_a, map_double, Not(sorted_b))
    res = s.check()
    print("2) Quantified check:", res)
    if res == unknown:
        print("   Razao:", s.reason_unknown())


def matching_loop_and_butterfly_demo(mbqi_enabled: bool, max_inst: int) -> None:
    """Demonstra explosao de instancias com trigger f(i) gerando f(i+1)."""
    s = Solver()
    s.set("smt.mbqi", mbqi_enabled)
    s.set("smt.qi.max_instances", max_inst)

    f = Function("f", IntSort(), IntSort())
    i, x = Int("i"), Int("x")

    # Axioma que cria f(i+1) a partir de f(i) -> matching loop classico
    s.add(ForAll([i], f(i) < f(i + 1), patterns=[f(i)]))
    # Contradicao real distante em x + 2: precisa de 2 passos de instanciacao
    s.add(f(x) == 10, f(x + 2) == 5)

    res = s.check()
    stats = s.statistics()
    qi = stats.get_key_value("quant instantiations") if "quant instantiations" in stats.keys() else 0
    print(f"3) mbqi={mbqi_enabled}, max_inst={max_inst} -> {res} (quant_instantiations={qi})")


if __name__ == "__main__":
    ground_sorted_check()
    quantified_sorted_experiment()
    matching_loop_and_butterfly_demo(mbqi_enabled=False, max_inst=1)
    matching_loop_and_butterfly_demo(mbqi_enabled=False, max_inst=50)
    matching_loop_and_butterfly_demo(mbqi_enabled=True, max_inst=50)
```

### 带注释的预期输出
```text
1) Ground check: unsat
2) Quantified check: unsat
3) mbqi=False, max_inst=1 -> unknown (quant_instantiations=1)
3) mbqi=False, max_inst=50 -> unsat (quant_instantiations=4)
3) mbqi=True, max_inst=50 -> unsat (quant_instantiations=3)
```
*关键教训：* 当 `max_inst=1` 时，E-matching 仅来得及实例化 $i = x$（得到 $f(x) < f(x+1)$），却没有足够的预算执行第二步 $i = x + 1$（$f(x+1) < f(x+2)$），最终在一个实际上为 `unsat` 的公式上返回了 **`unknown`**！如果另一个循环量词抢先吃光了预算（蝴蝶效应），同样的证明就会悄然失败。

### 带显式 `:pattern` 的 SMT-LIB v2 等价版本
```smt2
(set-logic AUFLIA)
(declare-fun f (Int) Int)
(declare-const x Int)

; Trigger explicito em f(i): cada instancia cria f(+ i 1) no E-graph!
(assert (forall ((i Int))
  (! (< (f i) (f (+ i 1)))
     :pattern ((f i)))))

(assert (= (f x) 10))
(assert (= (f (+ x 2)) 5))
(check-sat)
```
在命令行下带统计信息运行：
```bash
z3 -st loop_demo.smt2
cvc5 --stats loop_demo.smt2
```
在输出末尾的统计块（Z3 中的 `:quant-instantiations` 或 cvc5 中的 `instantiations`）中，检查求解器在给出结果前每个量词被触发了多少次。

---

## 常见陷阱

1. **Trigger 未覆盖全部约束变量：** 在 `(forall ((i Int) (j Int)) ... :pattern ((f i)))` 中，模式里缺少了变量 `j`！Z3 会拒绝或忽略该无效模式，并转而选择另一个不可预测的启发式触发器。
2. **在 *triggers* 内部写入算术运算符（`:pattern ((f (+ i 1)))`）：** 绝不要在 *trigger* 内放置 `+`、`-` 或 `*`。如果 E-graph 中只有 `f(k)`（以及 `k = i + 1`），句法层面的 E-matching 往往无法匹配 `f(i + 1)`！应改写为 `forall i, j. j == i + 1 => ...` 并配合 `:pattern ((f j))`，或直接使用干净的 `f(i)`。
3. **将 `unknown` 当作 `unsat` 或 `sat`：** `unknown` 仅意味着*无定论*。在关键系统中，只要问题未解决，`unknown` 就必须视为验证失败。
4. **在纯量化推理中执意使用 SMT：** 当问题涉及丰富的一阶公理链与 $\forall/\exists$（如代数结构、领域逻辑、本体）时，基于叠加演算的**自动定理证明器（ATP）**（关卡 04）优于 *E-matching*，因为它们对一阶逻辑（FOL）具有**反驳完备性** [6, 17, 19]。

---

## 实验指导（第 6 周 — 第 3 部分）

1. 在 Python Z3（`z3-solver`）与 SMT-LIB（`AUFLIA`）中运行 *ground* 对比量化公式实验 [5, 6]。
2. 开启 `-st`（Z3）与 `--stats`（cvc5），调节 `smt.qi.max_instances` 与 `smt.mbqi`（`true` 对比 `false`），测量 `quant-instantiations` 的变化。
3. 构造一个包含两个竞争量词的例子，通过添加循环辅助公理（`g(i) == g(i + 1) + 1`）或限制 `qi.max_instances` 来尝试复现蝴蝶效应。
4. 撰写一份简短的技术笔记，总结：（a）何时停留在 `QF_*` 片段，（b）何时调整 `:pattern` / 启用 MBQI，以及（c）何时迁移至 ATP（关卡 04）或 *auto-active* 引理（关卡 05）[6, 26]。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
