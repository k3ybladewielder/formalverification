# 03 — Dafny、Frama-C/WP（ACSL）、Why3、KeY、Verus 与 Creusot

[关卡目录](./README.md) | [上一篇：02 — 归纳循环不变式、帧条件与终止性](./02-loop-invariants-and-framing.md) | [下一篇：04 — 证明工程与引理稳定性控制](./04-proof-stabilization-and-lemmas.md)

---

尽管 **Dafny**、**Frama-C/WP**、**Why3**、**KeY**、**Verus** 与 **Creusot** 在底层共享相同的逻辑引擎（霍尔逻辑 + $wp$ + SMT），但只要尝试在它们上面各自验证一个简单的交换函数（`swap`）或查找函数，就会立刻揭示一个巨大差异：**目标语言的内存模型决定了你一半的证明工作量！** [5, 32, 33, 35]

在 **Dafny** 中，数学整数不会溢出，引用则遵循带有显式 *framing* 的干净规则。在 **C（Frama-C/WP）**中，两个指针可能指向同一位置（*aliasing*），地址可能越界指向未分配内存（*dangling pointer*），任何加法都可能因有符号溢出引发未定义行为（UB）！而在 **Rust（Verus/Creusot）**中，编译器自身就保证了独占所有权（`&mut`），从而省去了几十行手工内存标注 [5]。

---

## 核心概念与术语

* **Dafny：** 端到端专为演绎验证设计的语言（K. Rustan M. Leino）。它将代码与契约编译为 **Boogie IR** $\to$ **Z3**，并将可执行代码（剥离 `ghost` 部分）转译为 C#、Go、Java、Python 或 JS [5, 33]。
* **Frama-C / WP 与 ACSL：** 用于分析**真实 ISO C 代码**的开源工业平台。规约写在特殊注释 `/*@ ... */` 中，采用 **ACSL**（*ANSI/ISO C Specification Language*）语言。**WP** 插件通过 **Why3** 为 Alt-Ergo、Z3 与 cvc5 生成 VC [5, 35]。
* **WP 内存模型（`Typed`、`Hoare`）与 ACSL 谓词：**
  * `\valid(p)` / `\valid_read(p)`：指针 `p` 指向一块合法分配、可写/可读的内存块（非 `NULL` 且不越界）。
  * `\separated(p, q)`：`p` 与 `q` 所指向的内存块在 RAM 中物理不相交（零 *aliasing*）。
  * `assigns`：可修改内存位置列表（`assigns \nothing;` 表示无内存副作用的纯函数）[35]。
  * `-wp-rte`：开启自动生成 **运行时错误（RTE）** 证明义务——确保无有符号整数溢出、除零错误、非法移位及越界访问 [11, 35]。
* **Why3 与 WhyML：** 中间多证明器平台，拥有自身的函数式/命令式语言（**WhyML**）。它能将同一批 VC 并行发往多个求解器（Z3、cvc5、Alt-Ergo、Vampire、E 乃至 Rocq/Isabelle），并作为 Frama-C/WP 与 Creusot 的后端 [5]。
* **KeY（Java + JML）：** 面向 **Java** 与 **JML**（*Java Modeling Language*）契约的验证器，采用 Java 动态逻辑（Java Dynamic Logic）对对象、继承与异常进行建模 [5, 32]。
* **Verus 与 Creusot（Rust）：** 面向 **Rust** 的演绎验证器，利用 `rustc` 的所有权（*ownership*）与借用（*borrowing*）系统自动证明可变内存的分离性 [5]。

---

## 1. *Auto-Active* 生态架构对比

```mermaid
flowchart LR
    DAF["Dafny (.dfy)"] --> BOO["Boogie IR"] --> Z3A["Z3"]
    FC["C + ACSL (.c)"] --> WP["Frama-C / WP（Typed Heap + RTE）"] --> WHY["Why3 多证明器平台"]
    CRE["Rust (.rs) - Creusot"] --> WHY
    WHYM["WhyML (.mlw)"] --> WHY
    WHY --> ALT["Alt-Ergo / Z3 / cvc5 / Vampire / Rocq"]
    VER["Rust (.rs) - Verus"] --> VIR["Verus IR（感知所有权）"] --> Z3B["Z3"]
    KEY["Java + JML (.java)"] --> DL["KeY（Java 动态逻辑）"] --> SMT["Z3 / CVC / Taclets"]
```

| 工具 | 目标语言 | 规约语言 | 指针 / *Aliasing* 处理方式 | 核心推理引擎 |
| :--- | :--- | :--- | :--- | :--- |
| **Dafny** [5, 33] | Dafny（编译为 C#/Go/Py/JS） | 原生（`requires`/`ensures`/`modifies`） | 受管引用 + `modifies`/`fresh` | Boogie $\to$ Z3 |
| **Frama-C / WP** [5, 35] | **ISO C** | **ACSL**（`/*@ ... */`） | 显式标注：`\valid`、`\separated`、`assigns`、`-wp-rte` | Why3 $\to$ Alt-Ergo、Z3、cvc5 |
| **Why3** [5] | WhyML | 原生（WhyML） | 受控的函数式/可变区域 | Z3、cvc5、Alt-Ergo、Vampire、Rocq |
| **KeY** [5, 32] | **Java** | **JML**（`/*@ ... @*/`） | 基于 Java 堆的 *Dynamic Frames* | 规则/Taclets + Z3 |
| **Verus / Creusot** [5] | **Rust** | Rust 属性/宏 | **按构造保证：** `&mut` 在编译期禁止 *aliasing* | Z3（Verus）/ Why3（Creusot） |

---

## 2. Dafny 完整示例：二分查找（常见错误对比修正版）

下面看看在 Dafny 中验证二分查找时，如果犯了初学者最常犯的两个错误会发生什么，以及如何修正它们 [33]。

### 版本 A — 包含两个常见错误（被 Dafny 拒绝！）
```dafny
predicate Sorted(a: array<int>)
  reads a
{
  forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
}

method BinarySearchBuggy(a: array<int>, key: int) returns (idx: int)
  requires Sorted(a)
  ensures 0 <= idx < a.Length ==> a[idx] == key
  ensures idx == -1 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var lo := 0;
  var hi := a.Length;
  while lo < hi
    invariant 0 <= lo <= hi <= a.Length
    // ERRO 1: esqueceu de dizer que key nao esta em [0..lo) nem em [hi..a.Length)!
  {
    var mid := (lo + hi) / 2;
    if a[mid] < key {
      lo := mid; // ERRO 2 (off-by-one!): se hi = lo + 1, mid == lo -> loop infinito!
    } else if a[mid] > key {
      hi := mid;
    } else {
      return mid;
    }
  }
  return -1;
}
```
尝试验证 `BinarySearchBuggy` 时 Dafny 的输出：
```text
binary_search_buggy.dfy(14,2): Error: cannot prove termination; try supplying a decreases clause
binary_search_buggy.dfy(27,2): Error: a postcondition could not be proved on this return path
binary_search_buggy.dfy(9,2): Related location: this is the postcondition that could not be proved
```
*Dafny 当场抓住了两个真实缺陷：*（1）不加 `+ 1` 的 `lo := mid` 在 `lo = 0, hi = 1` 时会陷入**死循环**（`mid = 0`，因此 `hi - lo` 永不减小！）；（2）在 `return -1` 退出时，由于没有关于已排除区间的不变式，Z3 无法证明数组中确实不存在 `key`！

### 版本 B — 完整且通过验证的二分查找
```dafny
predicate Sorted(a: array<int>)
  reads a
{
  forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
}

method BinarySearch(a: array<int>, key: int) returns (idx: int)
  requires Sorted(a)
  ensures 0 <= idx < a.Length ==> a[idx] == key
  ensures idx == -1 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
  ensures idx >= 0 || idx == -1
{
  var lo := 0;
  var hi := a.Length;
  while lo < hi
    invariant 0 <= lo <= hi <= a.Length
    // Técnica da fatia processada: tudo fora de [lo..hi) ja foi descartado!
    invariant forall k :: 0 <= k < lo || hi <= k < a.Length ==> a[k] != key
    decreases hi - lo
  {
    var mid := lo + (hi - lo) / 2;
    if a[mid] < key {
      // Como a esta ordenado e a[mid] < key, nenhum k <= mid pode ser igual a key
      lo := mid + 1;
    } else if a[mid] > key {
      hi := mid;
    } else {
      return mid;
    }
  }
  return -1;
}
```
运行与预期输出：
```bash
$ dafny verify binary_search.dfy
Dafny program verifier finished with 2 verified, 0 errors
```

---

## 3. 使用 Frama-C WP 验证 C / ACSL 完整示例（`\valid`、`\separated`、`assigns`、`-wp-rte`）

现在我们把验证带入没有垃圾回收器也没有安全数组的**真实 C 语言** [35]：

```c
#include <limits.h>

/*@
  requires \valid(a) && \valid(b);
  requires \separated(a, b);
  assigns *a, *b;
  ensures *a == \old(*b) && *b == \old(*a);
*/
void swap(int* a, int* b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

/*@
  requires n >= 0;
  requires \valid_read(arr + (0 .. n - 1));
  assigns \nothing;
  behavior found:
    assumes \exists integer k; 0 <= k < n && arr[k] == key;
    ensures 0 <= \result < n && arr[\result] == key;
  behavior not_found:
    assumes \forall integer k; 0 <= k < n ==> arr[k] != key;
    ensures \result == -1;
  complete behaviors;
  disjoint behaviors;
*/
int linear_search(const int* arr, int n, int key) {
    /*@
      loop invariant 0 <= i <= n;
      loop invariant \forall integer k; 0 <= k < i ==> arr[k] != key;
      loop assigns i;
      loop variant n - i;
    */
    for (int i = 0; i < n; i++) {
        if (arr[i] == key) {
            return i;
        }
    }
    return -1;
}
```

开启 `-wp-rte` 运行（检查有符号溢出、除零以及指针合法性！）[11, 35]：
```bash
$ frama-c -wp -wp-rte -wp-prover alt-ergo,z3 search_and_swap.c
[kernel] Parsing search_and_swap.c (with preprocessing)
[rte:annot] annotating function swap
[rte:annot] annotating function linear_search
[wp] 18 goals scheduled
[wp] Proved goals:   18 / 18
  Qed:               7
  Alt-Ergo:         11
```
*`Proved goals: 18 / 18` 意味着什么？* 无论是功能契约（`ensures`、`complete/disjoint behaviors`、不变式、`loop variant`），还是 RTE 注入的**每一条**断言（`i + 1 <= INT_MAX`、`arr[i]`、`*a`、`*b` 的合法性），全部在没有任何隐藏假设的前提下获得了数学证明！

---

## 4. 直接对比：C/ACSL 对比 Rust（Verus 与 Creusot）

观察用 **Verus**（Rust）与 **Creusot**（Rust）编写的同一个 `swap` 函数 [5]：

```rust
// Em Verus (Rust): sem \valid e sem \separated!
fn swap(a: &mut i32, b: &mut i32)
    ensures
        *a == *old(b),
        *b == *old(a),
{
    let tmp = *a;
    *a = *b;
    *b = tmp;
}
```
```rust
// Em Creusot (Rust): usa profecias de memoria (final values ^a)
#[ensures(^a == *b && ^b == *a)]
fn swap(a: &mut i32, b: &mut i32) {
    let tmp = *a;
    *a = *b;
    *b = tmp;
}
```
**与上面的 C 代码对比：**
* 在 C 中，我们需要 `\valid(a) && \valid(b)`、`\separated(a, b)` 以及 `assigns *a, *b;`（光指针卫生标注就占了 4 行！）。
* 在 Rust 中，`&mut i32` 在编译期就保证了指针合法、非空，且**绝不指向同一地址**（*aliasing* 在语法上不可能出现！）。函数体像 Dafny 一样干净，却能直接编译为无垃圾回收器的原生系统级代码 [5]！

---

## 常见陷阱

1. **在 Frama-C/WP 中忘记 `-wp-rte`：** 不启用 `-wp-rte` 时，WP 会乐观地假定 C 算术运算永不溢出，且未显式检查的指针均安全——从而放过真实的未定义行为（UB）[11, 35]！
2. **在 ACSL 中遗漏 `complete behaviors;` / `disjoint behaviors;`：** 使用多个 `behavior` 块却不证明它们覆盖了所有情形（`complete`），可能会让某个边界情况彻底逃脱后置条件校验。
3. **处理多个指针时忘记 `\separated`：** 即使单独的带 `tmp` 的 `swap` 在没有 `\separated` 时看似能通过，只要换成接收两个数组的函数（如 `merge(a, b, out)`），一旦 `out` 可能与 `a` 或 `b` 重叠就会立刻失败 [35]。

---

## 实验指导（第 9–10 周）

1. **第 9 周（Dafny）：** 验证 `BinarySearch`（修正版），并实现三色分区算法（荷兰国旗问题 *Dutch National Flag*），同时证明分区有序性以及通过 `multiset(a[..]) == old(multiset(a[..]))` 证明元素保持不变 [33]。
2. **第 10 周（Frama-C/WP + 横向对比）：**
   * 安装 **Frama-C** + Why3 + Alt-Ergo/Z3 [5, 35]。
   * 在 C 中使用 `-wp -wp-rte` 验证 `swap`、`linear_search` 以及一个带有精确 `\separated` 与 `assigns` 的 `reverse_array` 函数 [35]。
   * 将 `swap` 或 `linear_search` 移植到 **Why3**（WhyML）、**Verus/Creusot**（Rust）或 **KeY**（Java/JML），记录语言类型系统为你省去了多少行内存标注 [5]。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[11]** A gentle introduction to C code verification using the Frama-C platform ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
