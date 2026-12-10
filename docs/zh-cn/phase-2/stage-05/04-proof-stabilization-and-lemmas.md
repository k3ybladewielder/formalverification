# 04 — 证明工程与引理稳定性控制

[关卡目录](./README.md) | [上一篇：03 — Dafny、Frama-C/WP（ACSL）、Why3、KeY、Verus 与 Creusot](./03-dafny-and-systems-verifiers.md) | [下一关卡：06 — 交互式定理证明器（ITP） →](../stage-06/README.md)

---

在 Dafny、Verus 或 Frama-C/WP 项目起步阶段，20 行的小函数往往不到 1 秒就能通过验证。但当项目膨胀到 500 或 2000 行、包含 15 个递归谓词和多层嵌套不变式时，*auto-active* 验证最大的噩梦便随之而来：**数学上完全正确的证明开始在 Z3 中超时** [26]！

更糟糕的是，如果团队同事在稍慢的笔记本电脑或不同的 CI 服务器上运行同一份代码，证明可能在你的机器上通过、却在 CI 上失败（即**证明脆弱性 / *proof brittleness***）。这是因为文件中每一个“打开的”谓词和每一个量词都会涌入**同一条**验证条件（VC），用成千上万次无关的实例化污染 SMT 求解器的 *E-graph* [6, 26]。本模块将系统总结把脆弱证明转化为模块化、确定性证明的工程技术。

---

## 核心概念与术语

* **SMT 上下文爆炸 / 污染：** 大量展开的函数定义、公理以及互不相关的量词堆积在同一条 VC 中。上下文越庞大，*E-matching* 级联匹配的项就越多，导致搜索时间呈指数级飙升 [6, 26]。
* **引理（`lemma`）：** 带有前置条件（`requires`）与后置条件（`ensures`）的纯 *ghost* 函数或方法，用于以隔离方式独立证明某条辅助数学性质。当主代码调用该引理时，SMT **只能看见**其紧凑的 `ensures` 结论——完全忽略引理内部使用的所有中间步骤与量词 [26, 33]。
* **垫脚石（*Stepping Stones*，中间 `assert`）：** 在方法体中插入的小型断言，将跨度过大的逻辑跳跃拆分为两步小跳，精确提供 *E-graph* 触发下一步推理所需的项。
* **局部作用域 `assert P by { ... }`：** 一种受限块结构，其中编写的临时提示（`reveal`、引理调用、辅助 `assert`）全部**被封闭在花括号 `{ ... }` 内部**；只有最终证得的事实 `P` 会向外暴露给方法的其余部分 [26]。
* **等式演算块（`calc`）：** Dafny 中的结构化块，逐步串联等式或不等式链（$A == B == C$），并在各自隔离的作用域内证明每一步过渡 [33]。
* **不透明性（`opaque` / `{:opaque}` 与 `reveal`）：** Dafny 与 Verus 的特性，将谓词或递归函数体对 SMT 封闭为“黑箱”（未解释符号）。仅当显式写下 `reveal Nome();` 时，其内部定义才会被展开 [26]。
* **资源预算（`rlimit` / `--resource-limit`）：** Z3 内部“计算步数”的确定性度量（而非挂钟秒数！）。它能确保同一证明在任何 CPU 上要么稳定通过要么稳定失败，从而使 CI 完全可复现。
* **`-wp-split`（Frama-C）：** 将由 `A && B && C` 组成的大型后置条件拆分为独立 VC（`goal 1`、`goal 2`、`goal 3`）的选项，使 Z3 得以解决一部分而 Alt-Ergo 解决另一部分 [35]。

---

## 1. 诊断工作流：真实代码缺陷 vs. 自动化失效

当验证失败或超时时，**切勿**盲目猜测插入随机 `assert`，也不要一味把 `--verification-time-limit` 翻倍。请遵循下方决策树 [26]：

```mermaid
flowchart TD
    FAIL["验证失败或超时"] --> Q1{"SMT 是否报告 Timeout / rlimit？"}
    Q1 -->|"是"| POL["上下文污染 / Matching Loop"]
    Q1 -->|"否（assert/ensures 明确报错）"| Q2["通过中间 assert 进行二分排查"]
    Q2 -->|"即使代入具体用例 assert 仍失败"| BUG["代码存在真实 Bug 或契约本身有误！"]
    Q2 -->|"分步全通过但最后一步失败"| GAP["存在归纳缺口或隐藏事实 -> 提取引理"]
    POL --> FIX["应用 opaque/reveal + assert by + 拆分函数"]
    GAP --> FIX
```

### 按 `assert` 进行逻辑二分排查（分步操作）
假设一个方法的后置条件为 $A \land B \land C$，在 `ensures` 处报错但原因不明：
1. 在 `return` 之前插入：
   ```dafny
   assert A;
   assert B;
   assert C;
   ```
2. 若 `assert A` 通过而 `assert B` 失败，问题就被精确隔离到了 $B$。
3. 在上方紧邻处测试一个具体用例（或用 `assert` 检查中间前提），以区分 $B$ 本身为假（代码有缺陷！）还是 SMT 仅仅丢失了逻辑衔接。
4. 若 $A$、$B$、$C$ 各自单独都能通过，但合在一起就耗时过长，则说明存在上下文污染——此时应动用**引理**、**`calc`** 与**不透明性（`opaque`）** [26]。

---

## 2. 实战案例分步演练：借助引理、`calc` 与 `opaque` 稳定化证明

考虑一个有序优先队列，我们需要证明拼接两个有序块 `a` 与 `b`（且满足 `a[|a|-1] <= b[0]`）后依然保持有序性以及不变式 `ValidState`。

### 原始问题：上下文污染
如果在主方法 `AppendBlock` 中同时敞开 `ValidState`、`SortedSeq` 以及另外 3 个谓词，Z3 会在每次切片拼接（`a + b`）时同时展开所有 `forall`，生成数百万次虚假实例化，从而耗尽 `rlimit`！

### 第 1 步 — 将序列推理隔离进专门的 `lemma`
我们将拼接有序性的证明抽离至 `LemmaConcatSorted` [26, 33]：

```dafny
predicate SortedSeq(s: seq<int>)
{
  forall i, j :: 0 <= i < j < |s| ==> s[i] <= s[j]
}

// Lema isolado: o metodo chamador NAO enxerga o 'forall' interno nem os if/else!
lemma LemmaConcatSorted(a: seq<int>, b: seq<int>)
  requires SortedSeq(a) && SortedSeq(b)
  requires |a| == 0 || |b| == 0 || a[|a|-1] <= b[0]
  ensures SortedSeq(a + b)
{
  var c := a + b;
  forall i, j | 0 <= i < j < |c|
    ensures c[i] <= c[j]
  {
    if j < |a| {
      assert c[i] == a[i] && c[j] == a[j];
    } else if i >= |a| {
      assert c[i] == b[i - |a|] && c[j] == b[j - |a|];
    } else {
      // Passo explícito em cadeia conectando a[i] <= a[ultimo] <= b[0] <= b[j - |a|]
      calc <= {
        c[i];
        == a[i];
        <= a[|a|-1];
        <= b[0];
        <= b[j - |a|];
        == c[j];
      }
    }
  }
}
```
注意上面 **`calc <=`** 块的用法：它一步一步地引导 SMT 沿着不等式链推进，避免了 Z3 盲目尝试组合 `a` 与 `b` 的全部索引！

### 第 2 步 — 用 `opaque` 隐藏繁重谓词，并用 `assert ... by { ... }` 隔离作用域
我们将 `ValidState` 标记为 **`opaque`**（旧版 Dafny 中写作 `{:opaque}`），并仅在局部作用域 `by { ... }` 内揭开其定义 [26]：

```dafny
opaque predicate ValidState(s: seq<int>, limit: int)
{
  |s| <= limit && SortedSeq(s) && (forall i :: 0 <= i < |s| ==> s[i] >= 0)
}

method AppendBlock(s: seq<int>, tail: seq<int>, limit: int) returns (res: seq<int>)
  requires ValidState(s, limit) && ValidState(tail, limit)
  requires |s| + |tail| <= limit
  requires |s| == 0 || |tail| == 0 || s[|s|-1] <= tail[0]
  ensures ValidState(res, limit)
{
  res := s + tail;
  // Tudo dentro de "by { ... }" morre ao fechar as chaves: o resto do metodo fica limpo!
  assert ValidState(res, limit) by {
    reveal ValidState();
    LemmaConcatSorted(s, tail);
  }
}
```

---

## 3. Frama-C / WP（C + ACSL）中的稳定化与 `rlimit` 度量

同样的工程哲学也适用于 **Frama-C/WP**：利用 ACSL 中的 **`lemma`** 以及目标拆分选项 **`-wp-split`** [35]：

```c
/*@
  lemma sum_step:
    \forall integer n; n >= 0 ==> ((n + 1) * (n + 2)) / 2 == (n * (n + 1)) / 2 + (n + 1);
*/
```
```bash
# Dafny: limitar recurso deterministico e exportar consumo por VC em CSV
dafny verify --resource-limit 1000000 --log-format csv append_block.dfy

# Frama-C/WP: dividir conjuncoes grandes em sub-goals e rodar multiplos provadores
frama-c -wp -wp-split -wp-timeout 5 -wp-prover alt-ergo,z3,cvc5 modulo.c
```

模块化重构前后的典型资源消耗对比 [26]：
```text
# Antes (1 metodo monolitico com predicados abertos):
AppendAndValidate: TIMEOUT (resource count > 10,000,000)

# Depois (ValidState opaque + LemmaConcatSorted + calc + assert by):
LemmaConcatSorted: verified (resource count: 14,200)
AppendBlock:       verified (resource count:  9,850)
```
资源消耗下降超过 **400 倍**，彻底消除了 CI 中的随机抖动 [26]！

---

## 常见陷阱

1. **把调大全局超时当作默认解决方案：** 传入 `--verification-time-limit 120` 只是掩盖了上下文污染问题；只需重命名一个变量，证明就可能同样突破 120 秒（蝴蝶效应）[6, 26]。
2. **在 `by { ... }` 内遗留临时 `assume`：** 在二分排查调试时，有些工程师会临时用 `assume` 跳过某一段。每次交付前务必全局审计代码，确保不存在任何 `assume`！
3. **150 行的单体巨型函数：** 如果一个函数包含 4 个顺序循环，请将每个阶段提取为一个带有干净 `requires`/`ensures` 的辅助方法。

---

## 实验指导（第 10 周 — 最终部分）

1. 选取第 9/10 周完成验证的一个函数（例如 `BinarySearch`、分区或有序序列归并），通过嵌套 3–4 个带量词的开放谓词**刻意诱发**不稳定性或缓慢超时 [26]。
2. 依次应用以下步骤：
   * 通过 `assert` 二分排查准确定位消耗最多预算的子目标；
   * 提取包含 `calc` 块与 `assert ... by { ... }` 的**辅助引理（`lemma`）** [26, 33]；
   * 使用 `opaque` / `reveal` 隐藏繁重谓词（或在 Frama-C/WP 中使用 `-wp-split`）[26, 35]。
3. 通过 `--log-format csv` 对比重构前后的 `resource count`，并记录稳定性收益。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
