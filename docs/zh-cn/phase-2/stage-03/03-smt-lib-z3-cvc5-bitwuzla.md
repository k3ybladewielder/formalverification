# 03 — SMT-LIB 标准与 Z3、cvc5、Bitwuzla 实战

[关卡目录](./README.md) | [上一篇：02 — DPLL(T) 架构与核心 SMT 理论](./02-dpll-t-and-smt-theories.md) | [下一篇：04 — 量词实例化与规模扩展脆弱性](./04-quantifier-instantiation-and-stability.md)

---

2006 年，Joshua Bloch 披露了一个在 Java 标准库（`java.util.Arrays.binarySearch`）及几乎所有 C 语言教材中潜伏了**九年**的著名缺陷：计算区间中点的代码 `int mid = (lo + hi) / 2;`。在常规单元测试中（数组长度为 10 或 10,000 个元素），`lo + hi` 永远不会出错。但如果数组超过 $2^{30}$ 个元素且 `lo + hi` 超过 $2^{31} - 1$，求和就会发生**有符号溢出（*signed overflow*）**并变为负数——导致运行时出现负数数组索引！

手工测试 $2^{64}$ 对 `(lo, hi)` 是不可能的。然而，只需用 **SMT-LIB v2**（或结合 **Z3/cvc5** 的 Python）编写 10 行代码，SMT 求解器就能在不到 10 毫秒内符号化地检查**全部 $2^{64}$ 种情况**并吐出一个具体反例 [1, 5]。

---

## 核心概念与术语

* **SMT-LIB v2（`.smt2`）：** 与任意 SMT 求解器通信的全球标准文本语言。它采用带括号的前缀语法（S-表达式，Lisp 风格）：不再写 `x + y <= 10`，而是写 `(<= (+ x y) 10)`。
* **核心 SMT-LIB 命令：**
  * `(set-logic <L>)`：声明需要启用的理论组合。
  * `(declare-const x Int)` / `(declare-fun f (Int) Int)`：声明常量或函数。
  * `(define-fun nome (...) Tipo corpo)`：创建可复用的缩写（宏）。
  * `(assert <expr>)`：向当前上下文添加一条约束。
  * `(check-sat)`：询问是否存在满足所有断言的赋值（返回 `sat`、`unsat` 或 `unknown`）。
  * `(get-model)` / `(get-unsat-core)`：提取反例（当结果为 `sat` 时）或最小矛盾约束集（当结果为 `unsat` 时）。
  * `(push)` / `(pop)`：创建并撤销增量检查点，以便在不丢失已学状态的情况下测试变体。
* **`QF_*` 逻辑（*Quantifier-Free*，无量词片段）：** 添加 `QF_` 前缀向求解器保证**不存在量词**（`forall`/`exists`），从而保持搜索的可判定性：
  * `QF_LIA`：线性数学整数（$\mathbb{Z}$）。
  * `QF_BV`：固定位宽的位向量（*bit-vectors*）。
  * `QF_ALIA` / `QF_ABV`：分别与整数或位向量组合的数组（*arrays*）。
* **Z3（Microsoft Research）：** 通用型 SMT 求解器，也是 Dafny、Alive2、Rosette 及众多工业验证器的默认后端；拥有成熟的 Python API（`z3-solver`）[5]。
* **cvc5：** CVC4 的继任者（Stanford / UIowa），高度模块化，在字符串（*strings*）、量词、证明证书与 SyGuS 综合方面处于领先地位 [5, 7]。
* **Bitwuzla：** 高度专注于位向量（`BV`）、数组（`ABV`）与浮点（`FP`）的引擎，在 **SMT-COMP** 竞赛的相应赛道中常年位居榜首 [5]。
* **反例（`get-model`）对比不可满足核（`get-unsat-core`）：** 由于我们通过“取反性质”来验证，因此 `sat` 表示**发现缺陷**（`get-model` 给出精确的测试用例！），而 `unsat` 表示**性质得证**（`get-unsat-core` 有助于确认前置假设本身没有暗藏矛盾）。

---

## 1. 基于 SMT 验证的黄金法则

为了证明前置条件 $P$ 总能保证后置条件 $Q$，我们绝不能询问 $P \rightarrow Q$ 是否可满足（因为只要存在一个使 $P \rightarrow Q$ 为真的输入，即使它在其他输入下失败，求解器也会返回 `sat`！）。我们必须检查该蕴含式的**否定**是否不可能成立：

$$\text{Valid}(P \rightarrow Q) \;\iff\; \text{UNSAT}(P \land \neg Q)$$

* **通俗读法：** “$P$ 总是蕴含 $Q$”这一规则对所有输入成立，当且仅当不存在任何输入（`UNSAT`）同时满足 $P$ 为真且 $Q$ 为假。
* **具体示例：** 我们想证明“若 $x \ge 5$，则 $x > 0$”。我们向求解器发送 `x >= 5` **且** `NOT (x > 0)`（即 `x <= 0`）。不存在既 $\ge 5$ 又 $\le 0$ 的数 $\implies$ `unsat` $\implies$ 规则得证！

```mermaid
flowchart LR
    SPEC["性质 P -> Q"] -->|"取反：assert P AND (NOT Q)"| SMT2["SMT-LIB 脚本（.smt2）/ Python API"]
    SMT2 --> Z3["Z3"]
    SMT2 --> CVC5["cvc5"]
    SMT2 --> BW["Bitwuzla（BV / ABV / FP）"]
    Z3 & CVC5 & BW --> RES{"check-sat"}
    RES -->|"unsat"| PROOF["性质得证（+ get-unsat-core）"]
    RES -->|"sat"| CEX["发现缺陷！（get-model -> 反例）"]
    RES -->|"unknown"| UNK["超时 / 不可判定理论"]
```

---

## 2. 完整 SMT-LIB v2（`.smt2`）脚本与带注释输出

### 示例 A：`QF_LIA` 中的算术不变式
我们想证明：若 $x \ge 0$、$y \ge 0$ 且 $x + y \le 10$，则 $2x + y \le 20$。在文件 `arith_inv.smt2` 中对结论取反：

```smt2
(set-logic QF_LIA)
(declare-const x Int)
(declare-const y Int)

; Hipoteses (P)
(assert (>= x 0))
(assert (>= y 0))
(assert (<= (+ x y) 10))

; Negacao da conclusao (NOT Q): queremos que seja impossivel!
(assert (not (<= (+ (* 2 x) y) 20)))

(check-sat)
```

在两个引擎上的运行与输出：
```bash
$ z3 arith_inv.smt2
unsat

$ cvc5 --lang smt2 arith_inv.smt2
unsat
```
*结果解读：* `unsat` 从数学上证明不存在任何整数对 $(x, y) \in \mathbb{Z}^2$ 在满足前置假设的同时违反 $2x + y \le 20$。

---

### 示例 B：捕获二分查找中的溢出缺陷（`QF_BV`）
现在我们对 32 位有符号整数（`(_ BitVec 32)`）建模。注意有符号操作中的前缀 `s`：`bvsle`（*signed less-or-equal*）与 `bvsdiv`（*signed division*），因为在二进制补码下 `#x80000000` 是负数（$-2^{31}$），而在无符号语义下却是正数（$+2^{31}$）！

保存为 `binary_search_overflow.smt2`：

```smt2
(set-logic QF_BV)
(declare-const lo (_ BitVec 32))
(declare-const hi (_ BitVec 32))

; Pre-condicao: 0 <= lo <= hi (comparacao COM sinal: bvsle)
(assert (bvsle #x00000000 lo))
(assert (bvsle lo hi))

; Formula com bug: mid = (lo + hi) / 2
(define-fun mid_bug () (_ BitVec 32)
  (bvsdiv (bvadd lo hi) #x00000002))

; Negacao da propriedade esperada: queremos achar algum caso onde mid_bug saia de [lo, hi]
(assert (not (and (bvsle lo mid_bug) (bvsle mid_bug hi))))

(check-sat)
(get-model)
```

在 **Z3**、**cvc5** 与 **Bitwuzla** 上运行：
```bash
$ z3 binary_search_overflow.smt2
sat
(
  (define-fun hi () (_ BitVec 32) #x40000000)
  (define-fun lo () (_ BitVec 32) #x40000000)
)

$ bitwuzla binary_search_overflow.smt2
sat
(
  (define-fun lo () (_ BitVec 32) #b01000000000000000000000000000000)
  (define-fun hi () (_ BitVec 32) #b01000000000000000000000000000000)
)
```
*如何解读输出：*
* 十六进制 `#x40000000` 等于 $2^{30} = 1\,073\,741\,824$。
* `lo` 与 `hi` 均被赋值为 $2^{30}$（满足 `0 <= lo <= hi`！）。
* 然而 `bvadd lo hi` 产生 `#x80000000`，在 32 位二进制补码中等于 **$-2\,147\,483\,648$**。除以 2（`bvsdiv`）后，`mid_bug` 变为 `#xc0000000`（**$-1\,073\,741\,824$**），这是一个负数，直接违反 `lo <= mid_bug`！
* 如果将 `mid_bug` 替换为安全公式 `(bvadd lo (bvsdiv (bvsub hi lo) #x00000002))`，Z3、cvc5 与 Bitwuzla 会立刻返回 **`unsat`**——从而对全部 $2^{64}$ 对 `(lo, hi)` 证明绝对安全 [5]。

---

### 示例 C：元素交换后的数组保持性（`QF_ALIA`）
我们对数组 `a` 中位置 `i` 与 `j` 的元素交换建模，并验证这两个位置的值是否已交换，以及任意其他索引 `k`（$k \neq i, k \neq j$）是否保持不变：

```smt2
(set-logic QF_ALIA)
(declare-const a (Array Int Int))
(declare-const i Int)
(declare-const j Int)
(declare-const k Int)

; Troca funcional: a1 = store(a, i, a[j]); a_swapped = store(a1, j, a[i])
(define-fun a_swapped () (Array Int Int)
  (store (store a i (select a j)) j (select a i)))

; Negacao das 3 propriedades esperadas apos a troca
(assert (not (and
  (= (select a_swapped i) (select a j))
  (= (select a_swapped j) (select a i))
  (=> (and (distinct k i) (distinct k j))
      (= (select a_swapped k) (select a k)))
)))

(check-sat)
```
Z3 与 cvc5 上的预期输出：
```text
unsat
```
即使当 `i = j` 时，该表达式依然完全成立（注意：内层 `store` 先在位置 `i` 写入 `a[i]`，外层 `store` 再写入先前读取的原值 `a[i]`）。

---

## 3. 完整 Python 脚本：Z3（`z3-solver`）与 cvc5（`cvc5`）

在验证工程中，我们通常用 Python 编写查询生成器，将 SMT 集成进分析流水线。下面给出一个完整的 **Z3** 脚本，展示：（1）使用 `push()`/`pop()` 进行模型搜索与增量证明；（2）使用 `unsat_core()` 诊断相互冲突的前置假设 [5]：

```python
from z3 import (
    And, BitVec, BitVecVal, Int, Not, Solver, sat, unsat
)


def check_midpoint_safe() -> None:
    s = Solver()
    lo = BitVec("lo", 32)
    hi = BitVec("hi", 32)
    zero = BitVecVal(0, 32)
    two = BitVecVal(2, 32)

    # Em Z3 Python, <= e / sobre BitVec sao SIGNED (com sinal) por padrao!
    s.add(zero <= lo, lo <= hi)

    # 1. Testar formula com bug: (lo + hi) / 2 dentro de um escopo incremental
    mid_bug = (lo + hi) / two
    s.push()
    s.add(Not(And(lo <= mid_bug, mid_bug <= hi)))
    if s.check() == sat:
        m = s.model()
        print("BUG encontrado em (lo + hi) / 2! Contraexemplo:")
        print(f"  lo = {m[lo].as_signed_long()}, hi = {m[hi].as_signed_long()}")
        print(f"  mid_bug = {m.eval(mid_bug).as_signed_long()}")
    s.pop()  # Remove apenas a assercao de bug, preservando (0 <= lo <= hi)

    # 2. Testar formula segura: lo + (hi - lo) / 2
    mid_safe = lo + (hi - lo) / two
    s.push()
    s.add(Not(And(lo <= mid_safe, mid_safe <= hi)))
    print("Formula segura lo + (hi - lo) / 2:", s.check())
    s.pop()


def diagnose_contradictory_spec() -> None:
    """Usa assert_and_track e unsat_core() para isolar pre-condicoes impossíveis."""
    s = Solver()
    x, y = Int("x"), Int("y")

    s.assert_and_track(x > 10, "req_x_min")
    s.assert_and_track(y >= 0, "req_y_nonneg")
    s.assert_and_track(x + y < 5, "req_sum_bound")
    s.assert_and_track(y == 2 * x, "req_unused_relation")

    if s.check() == unsat:
        print("Especificacao inconsistente! Unsat core:", s.unsat_core())


if __name__ == "__main__":
    check_midpoint_safe()
    diagnose_contradictory_spec()
```

### Z3 脚本的带注释真实输出
```text
BUG encontrado em (lo + hi) / 2! Contraexemplo:
  lo = 1073741824, hi = 1073741824
  mid_bug = -1073741824
Formula segura lo + (hi - lo) / 2: unsat
Especificacao inconsistente! Unsat core: [req_x_min, req_y_nonneg, req_sum_bound]
```
注意 `req_unused_relation`（`y == 2 * x`）**并未**进入 `unsat_core()`，因为仅前三条约束就足以引发矛盾！这一点对于防止因空洞假设意外得出 `unsat` 而盲目庆祝至关重要。

### **cvc5** Python API 等价实现（`pip install cvc5`）
```python
import cvc5
from cvc5 import Kind

solver = cvc5.Solver()
solver.setLogic("QF_BV")
solver.setOption("produce-models", "true")

bv32 = solver.mkBitVectorSort(32)
lo = solver.mkConst(bv32, "lo")
hi = solver.mkConst(bv32, "hi")
zero = solver.mkBitVector(32, 0)
two = solver.mkBitVector(32, 2)

solver.assertFormula(solver.mkTerm(Kind.BITVECTOR_SLE, zero, lo))
solver.assertFormula(solver.mkTerm(Kind.BITVECTOR_SLE, lo, hi))

mid_bug = solver.mkTerm(Kind.BITVECTOR_SDIV, solver.mkTerm(Kind.BITVECTOR_ADD, lo, hi), two)
ok = solver.mkTerm(
    Kind.AND,
    solver.mkTerm(Kind.BITVECTOR_SLE, lo, mid_bug),
    solver.mkTerm(Kind.BITVECTOR_SLE, mid_bug, hi),
)
solver.assertFormula(solver.mkTerm(Kind.NOT, ok))

print("cvc5 result:", solver.checkSat())
print("lo =", solver.getValue(lo), "hi =", solver.getValue(hi))
```
**cvc5** 预期输出：
```text
cvc5 result: sat
lo = #b01000000000000000000000000000000 hi = #b01000000000000000000000000000000
```

---

## 常见陷阱

1. **混用位向量的有符号（`signed`）与无符号（`unsigned`）运算符：** 在 SMT-LIB v2 中两者的区分是显式的（`bvsle`/`bvsdiv` 对比 `bvule`/`bvudiv`）。在 Z3 Python 中，`BitVec` 上的 `<`、`<=`、`/`、`>>` 默认均为**有符号**运算；如果要对 `size_t` 索引或内存地址建模，必须显式使用 `ULT`、`ULE`、`UDiv` 与 `LShR`！
2. **因前置条件本身已为 `UNSAT` 而“意外得证”：** 如果输入前提中同时包含 `x > 10` 与 `x < 5`，那么对任何取反后的性质 `Q` 都会返回 `unsat`（即 *Ex Falso Quodlibet*，爆炸原理）。务必先在不加 `Not(Q)` 的情况下做一次预检，确认前置假设至少允许一个合法状态（`sat`）。
3. **在 SMT-LIB 中忘记开启 `:produce-unsat-cores`：** 在命令行模式下，`get-unsat-core` 要求在文件顶部声明 `(set-option :produce-unsat-cores true)` 并为每条断言打上标签 `(! expr :named my_name)`。
4. **无必要地将 `BitVec` 转换为 `Int`（`bv2int`）：** 混用 `BV` 与 `LIA` 会阻碍 Bitwuzla 发挥纯位向量引擎优势，并可能在比特与整数之间引入非线性或指数级约束。

---

## 实验指导（第 6 周 — 第 1 与第 2 部分）

1. 安装 **Z3**（`z3` 命令行 + `pip install z3-solver`）、**cvc5** 与 **Bitwuzla** [5]。
2. 在相应引擎上运行上述三个 `.smt2` 脚本（`QF_LIA`、`QF_BV`、`QF_ALIA`），并对比求解耗时与输出格式。
3. 修改 `QF_BV` 脚本以检验 C 语言中的另一经典缺陷：对于 `int32_t x`，何时会出现 `abs(x) < 0`？（提示：`INT_MIN = -2^31` 在 32 位下没有对应的正数！）
4. 在 Python（`z3-solver`）中对资源分配或访问控制规则建模，使用 `solver.model()` 检查违例反例，并使用 `assert_and_track` + `unsat_core()` 诊断人为注入的矛盾 [5]。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[7]** A Procedure for SyGuS Solution Fitting via Matching and Rewrite ([PDF](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Texto](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
