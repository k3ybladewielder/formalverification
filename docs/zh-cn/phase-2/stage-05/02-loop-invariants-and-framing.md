# 02 — 归纳循环不变式、帧条件与终止性

[关卡目录](./README.md) | [上一篇：01 — 霍尔逻辑、最弱前置条件与 VCGen](./01-hoare-logic-and-wp-vcgen.md) | [下一篇：03 — Dafny、Frama-C/WP（ACSL）、Why3、KeY、Verus 与 Creusot](./03-dafny-and-systems-verifiers.md)

---

每一位演绎验证的初学者在第一周都会遭遇相同的挫败感：你写了一个完全正确的 `while` 循环，运行 Dafny 或 Frama-C，验证器却报错 **`postcondition might not hold`**。你盯着代码心想：*“循环结束时数组明明已经求和完毕，这还不够明显吗！”*

被拒绝的原因其实很简单：SMT 求解器**并不会真的去执行**你的循环——它对循环内部发生的一切都患有**刻意失忆症**，它**只记得**你显式写在 `invariant` 子句里的内容！同样地，如果你调用了 `copy_array(src, dst, n)`，除非你声明一个**帧公理（frame axiom）**（`modifies` / `assigns`）来精确指明哪些内存区域允许变化，否则验证器就会忘掉它原本知道的关于 `src` 的一切信息 [5, 32, 35]。

---

## 核心概念与术语

* **循环不变式（$I$）：** 在每次测试 `while B` 条件**之前瞬间**求值的逻辑公式——因此它必须在第 1 次迭代前、每次迭代结束时以及循环终止的那一刻全都成立。
* **不变式的三项证明义务：** 要从循环前状态 $P$ 证明后置条件 $Q$，$I$ 必须满足 [32]：
  1. **初始化（基础情形）：** $P \longrightarrow I$（在循环开始之前成立）。
  2. **保持性（归纳步骤）：** $\{I \land B\}\; \text{循环体} \;\{I\}$（若在迭代开始时成立且进入循环体，则在迭代结束时依然成立）。
  3. **有用性（退出条件）：** $(I \land \neg B) \longrightarrow Q$（当循环退出时，$I$ 与守卫条件的否定联合起来足以推出我们想证的性质！）。
* **帧公理与帧条件（*Framing*，`modifies` / `assigns`）：** 在形式化验证中，**帧问题（frame problem）**是指弄清楚一次操作之后什么*没有*改变。`modifies`（Dafny）与 `assigns`（ACSL/Frama-C）子句显式列出函数或循环有权修改的字段或内存地址——从而按构造保证**其余所有内存保持不变**（`x == old(x)`）[5, 35]。
* **幽灵变量（*Ghost* Variable，`ghost var` / `ghost function`）：** **仅为了辅助规约与证明**而存在的变量、参数或纯函数（例如记录辅助累加和或原始元素的多重集）。在编译为可执行代码时，所有 `ghost` 成分会被**完全擦除**，运行时零开销 [33]。
* **终止变体（`decreases` / `loop variant`）：** 将循环状态映射到某个**良基集**（典型为非负整数 $\ge 0$ 或字典序元组）的表达式，每次迭代都**严格递减**，从而证明程序绝不会陷入死循环 [32, 33]。
* **`fresh(p)`：** 保证对象或数组 `p` 是在当前方法内新近分配的谓词——因此绝不会与任何输入参数发生 *aliasing*。

---

## 1. 如何从零构造循环不变式（两种系统化技巧）

```mermaid
flowchart TD
    PRE["循环前状态（P）"] -->|"1. 初始化：P => I"| ENTRY{"循环条件 B？"}
    ENTRY -->|"为真（I AND B）"| BODY["循环体 + Decreases 是否递减？"]
    BODY -->|"2. 保持性：循环体维持 I"| ENTRY
    ENTRY -->|"为假（I AND NOT B）"| EXIT["3. 有用性：(I AND NOT B) => Q"]
```

### 技巧 A — 弱化后置条件（用变量替换常量）
拿起最终的后置条件 $Q$（它描述整个数组 `0..a.Length`），将其中的终止上界 `a.Length` 替换为循环当前计数器 `i`！

**完整示例 1：求非空数组 `a` 的最大值 `m`**（`requires a.Length > 0`、`ensures forall k :: 0 <= k < a.Length ==> m >= a[k]` 且 `exists k :: 0 <= k < a.Length && m == a[k]`）：

* **尝试 1（经典错误 — 不变式过弱）：**
  ```dafny
  var m := a[0];
  var i := 1;
  while i < a.Length
    invariant 1 <= i <= a.Length
  {
    if a[i] > m { m := a[i]; }
    i := i + 1;
  }
  ```
  * 诊断：通过了初始化（`1 <= 1 <= a.Length`）与保持性，**却在有用性上失败**！退出循环时，Z3 只知道 `i == a.Length`——完全忘记了 `m` 是谁！
* **尝试 2（应用技巧 A — 将 `a.Length` 替换为 `i`）：**
  ```dafny
  invariant 1 <= i <= a.Length
  invariant forall k :: 0 <= k < i ==> m >= a[k]
  invariant exists k :: 0 <= k < i && m == a[k]
  ```
  * 逐步检查 3 项义务：
    1. **初始化（`i = 1`，`m = a[0]`）：** 对 `0 <= k < 1`，唯一索引是 `k = 0`，且 `m == a[0] >= a[0]` $\implies$ **通过！**
    2. **保持性（`i < a.Length`）：** 若 `a[i] > m`，令 `m := a[i]`（由传递性 `m` 仍大于等于 `a[0..i]` 且等于 `a[i]`）。递增 `i := i + 1` 后，区间 `0 <= k < i + 1` 被完整覆盖 $\implies$ **通过！**
    3. **有用性（`!(i < a.Length)` + `i <= a.Length`）：** 迫使 `i == a.Length`，将 `0 <= k < i` 精确还原为后置条件 `0 <= k < a.Length` $\implies$ **通过！**

### 技巧 B — 分离“已处理前缀”与“剩余后缀”
当算法扫描数组、写入前缀并保持后缀不动（或从两端向中间收缩 `[0..lo)` 与 `[hi..n)`）时：
* **完整示例 2：线性查找（`0..i` 已检验，`i..n` 待检验）：**
  * 若未找到 `key` 而退出循环，后置条件为 `forall k :: 0 <= k < a.Length ==> a[k] != key`。
  * 我们进行切分：**已处理前缀** `0 <= k < i` 不含 `key`（`forall k :: 0 <= k < i ==> a[k] != key`），而**剩余部分** `i <= k < a.Length` 尚未检查！
  * 当以 `i == a.Length` 退出时，剩余部分收缩为空，已处理前缀就变成了整个数组！

---

## 2. 帧问题：`modifies`（Dafny）对比 `assigns` + `\separated`（C/ACSL）

先看 **Dafny** 中一个将数组 `dst` 清零的方法：
```dafny
method ZeroArray(dst: array<int>)
  modifies dst // <--- AXIOMA DE FRAME: apenas dst pode mudar; nenhum outro objeto muda!
  ensures forall k :: 0 <= k < dst.Length ==> dst[k] == 0
```
如果调用方还有另一个满足 `src[0] == 42` 的数组 `src` 并调用 `ZeroArray(dst)`（且 `src != dst`），凭借 `modifies dst` 子句，Dafny 在调用后**自动保留** `src[0] == 42`！如果没有 `modifies`，Dafny 甚至根本不允许在函数体中修改 `dst[i] := 0`。

再看 **C 与 Frama-C / WP + ACSL** 中的同一场景 [35]：
```c
/*@
  requires n >= 0;
  requires \valid_read(src + (0..n-1)) && \valid(dst + (0..n-1));
  requires \separated(src + (0..n-1), dst + (0..n-1));
  assigns dst[0..n-1];
  ensures \forall integer k; 0 <= k < n ==> dst[k] == src[k];
*/
void copy_array(const int* src, int* dst, int n);
```
为什么在 C 中 `assigns` 与 `\separated` 两者缺一不可 [35]？
1. **缺少 `assigns dst[0..n-1];`：** 调用方会丢失对程序中所有全局变量及其他数组的一切性质保证（全局 *havoc*）。
2. **缺少 `\separated(src + (0..n-1), dst + (0..n-1))`：** 在 C 中 `dst` 完全可能指向 `src + 1`，导致复制操作在读取 `src[1]` 之前先覆盖它！`\separated` 禁止内存块之间发生 *aliasing*。
3. **在 Rust（Verus/Creusot）中：** `&mut [i32]` 在编译期就保证了独占分离性——直接省去了 `\valid` 与 `\separated` [5]！

---

## 3. 终止变体（`decreases`）与幽灵变量（*Ghost*）

为了证明**完全正确性**（$[P]\, S \,[Q]$），每个循环都需要一个向零递减的度量 [33]：
* **递增循环：** `while i < a.Length decreases a.Length - i`。
* **双指针夹逼：** `while lo < hi decreases hi - lo`。
* **字典序元组：** `decreases m, n`（要么 `m` 减小，要么 `m` 不变而 `n` 减小）。
* **Frama-C / ACSL：** `/*@ loop variant n - i; */` [35]。

而当我们需要把终态与程序并未在内存中实际保存的量（例如理论数学和或元素的历史备份）作对比时，就使用 **`ghost` 变量与函数**——它们负责引导 SMT，并在编译时彻底消失！

---

## 4. Dafny 完整示例：带 `ghost`、`fresh` 与 `decreases` 的 `PrefixSums`

```dafny
// Funcao ghost pura: existe apenas para especificar a soma matematica (apagada em runtime!)
ghost function Sum(s: seq<int>): int
{
  if |s| == 0 then 0 else Sum(s[..|s|-1]) + s[|s|-1]
}

method PrefixSums(a: array<int>) returns (p: array<int>)
  ensures p.Length == a.Length + 1
  ensures fresh(p) // Garante que p foi recem-alocado e nao faz aliasing com a
  ensures forall k :: 0 <= k <= a.Length ==> p[k] == Sum(a[..k])
{
  p := new int[a.Length + 1];
  p[0] := 0;
  var i := 0;
  // Variavel ghost opcional para ilustrar rastreamento apenas em tempo de prova
  ghost var processed := [];

  while i < a.Length
    invariant 0 <= i <= a.Length
    invariant processed == a[..i]
    invariant forall k :: 0 <= k <= i ==> p[k] == Sum(a[..k])
    decreases a.Length - i
  {
    // Stepping stone: ajuda o Z3 a expandir Sum(a[..i+1]) a partir de Sum(a[..i])
    assert a[..i+1][..i] == a[..i];
    p[i + 1] := p[i] + a[i];
    processed := processed + [a[i]];
    i := i + 1;
  }
}
```
运行与预期输出：
```bash
$ dafny verify prefix_sums.dfy
Dafny program verifier finished with 2 verified, 0 errors
```

---

## 常见陷阱

1. **在不变式中漏写边界 `0 <= i <= a.Length`：** 没有 `0 <= i <= a.Length`，Dafny 会在循环内拒绝访问 `a[i]`，且退出时 `!(i < a.Length)` 只能推出 `i >= a.Length`（推不出 `i == a.Length`！）。
2. **在 C/ACSL 的 `loop assigns` 中漏写循环计数器：** 只写 `loop assigns dst[0..n-1];` 而忘写 `i`（应为 `loop assigns i, dst[0..n-1];`）会导致 Frama-C/WP 立即报错失败 [35]。
3. **忽略边界情况 `a.Length == 0`：** 每个不变式都必须在第 1 次迭代前成立，并且即使循环体执行 0 次也必须能推出后置条件。

---

## 实验指导

1. 在 **Dafny** 中实现并验证带 `fresh(p)` 与 `decreases` 的 `FindMax(a: array<int>)` 和 `PrefixSums(a: array<int>)` [33]。
2. 刻意破坏 `FindMax`：先删去 `0 <= i <= a.Length`，再删去 `exists k`，观察 `loop invariant might not be maintained` 与 `postcondition might not hold` 报错信息的区别。
3. 在 **Frama-C/WP** 中使用 **ACSL** 实现 C 函数 `copy_array`，先后移除 `assigns` 与 `\separated`，精确观察哪些证明义务会失败 [35]。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
