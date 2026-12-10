# 02 — 合一算法与最一般合一子（MGU）

[关卡目录](./README.md) | [上一篇：01 — 一阶逻辑、等词与语义解释](./01-first-order-logic-and-interpretations.md) | [下一篇：03 — 纯函数式编程与 Curry–Howard 同构](./03-functional-programming-and-curry-howard.md)

---

当你在 Rust 或 TypeScript 中编写泛型函数 `primeiro<T>(lista: List<T>) -> T` 并传入 `List<Int>` 调用它时，编译器是如何自己推导出 `T` 必须是 `Int` 的？又或者在形式化验证中，当证明器已知 $\forall x.\, \text{Seguro}(\text{dobro}(x))$ 且需要检验 $\neg \text{Seguro}(y)$ 时，它是如何发现只需令 $y = \text{dobro}(x)$ 就能产生矛盾的？

在命题逻辑中，归结规则要求两个文字必须一字不差地完全匹配（$p$ 与 $\neg p$）。在一阶逻辑中，我们需要一个算法来自动寻找能够让两个表达式变得一模一样的“变量填充方案”——例如把 $f(x, g(x))$ 与 $f(h(z), y)$ 配对。这个算法就是**一阶合一（First-Order Unification）** [19]。

---

## 核心概念与术语

* **语法恒等（$s \equiv t$）：** 表示两个项 $s$ 与 $t$ 是**逐字符完全相同的符号树**（例如 $f(a) \equiv f(a)$，但 $x \not\equiv f(a)$，即便 $x$ 在代换之后可以变成 $f(a)$）。
* **代换（$\theta = \{x_1 \mapsto t_1, \dots, x_n \mapsto t_n\}$）：** 一个有限映射字典，指定将互不相同的变量 $x_i$ 替换为项 $t_i$（要求 $x_i \not\equiv t_i$，不含 $x \mapsto x$ 这类无用映射）。记号 $t\theta$ 表示“将 $\theta$ **同时**应用到 $t$ 内部出现的所有变量上”。
  * *注意：* “同时”意味着若 $\theta = \{x \mapsto y,\; y \mapsto a\}$，则 $(f(x, y))\theta = f(y, a)$，而**不是** $f(a, a)$！
* **代换的复合（$\sigma \circ \theta$）：** 先应用 $\theta$，再对结果应用 $\sigma$：$t(\sigma \circ \theta) \triangleq (t\theta)\sigma$。
* **合一子（Unifier）：** 能使两个项 $s$ 与 $t$ 在代换后达成语法恒等的代换 $\theta$，即满足 $s\theta \equiv t\theta$。
* **最一般合一子（MGU，*Most General Unifier*）：** “最克制、最完美”的合一子——它只执行**绝对必要的最小代换**，绝不凭空编造多余的常量。形式化地，若对于任意其他合一子 $\sigma$，都存在一个补充代换 $\lambda$ 使得 $\sigma = \lambda \circ \theta$，则称 $\theta$ 是 $(s, t)$ 的 MGU [19]。
* **合一等式（$s \stackrel{?}{=} t$）：** 一个待求解问题，要求“找出一个使 $s\theta \equiv t\theta$ 成立的代换 $\theta$”。
* **$\text{vars}(t)$：** 项 $t$ 内部出现的所有变量的集合（例如 $\text{vars}(f(x, g(z))) = \{x, z\}$）。
* ***Clash*（符号冲突）：** 当试图合一两个名称不同的函数（如 $f(x) \stackrel{?}{=} g(x)$）或元数不同的函数（如 $f(x) \stackrel{?}{=} f(x, y)$）时发生的不可恢复错误。
* ***Occurs Check*（出现检查）：** 一项安全检查，用于拒绝诸如 $x \stackrel{?}{=} f(x)$ 这样 $x \in \text{vars}(f(x))$（“$x$ 出现在右侧项内部”）的等式。

---

## 1. 为什么最一般合一子（MGU）如此重要？

考虑项对 $P(x, f(y))$ 与 $P(g(z), w)$：
* 代换 $\sigma = \{x \mapsto g(a),\; w \mapsto f(b),\; z \mapsto a,\; y \mapsto b\}$ 是一个合法的合一子（两者都变为 $P(g(a), f(b))$），**但它过度特化了！** 它擅自猜了两个没人要求的常量 $a$ 和 $b$，从而丢掉了 $z$ 和 $y$ 本可以取 `0`、`1`、`h(k)` 等的所有其他解。
* 而 $\theta = \{x \mapsto g(z),\; w \mapsto f(y)\}$ 才是**最一般合一子（MGU）**：应用 $\theta$ 后，两个项都变成 $P(g(z), f(y))$。任何其他合一子 $\sigma$ 都可以通过在 $\theta$ 之后复合 $\lambda = \{z \mapsto a, y \mapsto b\}$ 得到。

在自动定理证明器（Vampire、E）与类型系统（OCaml、Haskell、Rust、Lean）中，保持 MGU 保证了算法**既不会漏掉合法证明，也不会误拒正确程序** [19]。此外，MGU 在变量重命名意义下是**唯一**的。

---

## 2. Martelli–Montanari 算法（基于 6 条规则的合一）

1982 年，Martelli 与 Montanari 将合一算法清晰地表述为有限等式集合 $E = \{s_1 \stackrel{?}{=} t_1, \dots, s_k \stackrel{?}{=} t_k\}$ 上的重写系统：

```mermaid
flowchart TD
    Eq["等式集合 E"] --> Check{"选取等式 s ?= t"}
    Check -->|"1. f(s1..sn) ?= f(t1..tn)"| Decomp["分解：替换为 {s1 ?= t1, ..., sn ?= tn}"]
    Check -->|"2. f(...) ?= g(...) 且 f ≠ g 或元数不等"| Fail["失败：符号冲突 Clash"]
    Check -->|"3. x ?= x"| Del["平凡消去：删除该等式"]
    Check -->|"4. t ?= x (t 非变量)"| Swap["定向：反转为 x ?= t"]
    Check -->|"5. x ?= t 且 x ∈ vars(t) 且 x ≠ t"| Occ["失败：Occurs Check！"]
    Check -->|"6. x ?= t 且 x ∉ vars(t) 且 x 出现在 E 中"| Elim["消元：将 {x ↦ t} 应用到 E 的其余等式"]
    Decomp --> Eq
    Del --> Eq
    Swap --> Eq
    Elim --> Eq
```

**如何用通俗语言理解这 6 条规则：**
1. **分解（Decompose）：** 若等式两边以*相同*的函数 $f$ 开头，则它们的对应参数必须逐位匹配。（特例：对于两个相同常量 $a \stackrel{?}{=} a$，由于有 0 个参数，该等式直接消失！）
2. **符号冲突（Clash）：** 若一边以 $f$ 开头而另一边以 $g \neq f$ 开头，绝不可能相等 $\to$ **失败**。
3. **平凡消去（Delete）：** $x \stackrel{?}{=} x$ 恒成立 $\to$ 直接删掉。
4. **定向（Orient）：** 我们希望变量始终位于左侧（`x ?= t`），因此将 `t ?= x` 调换方向。
5. **出现检查（Occurs Check）：** 若 `x` 出现在 `t` 内部（且 `t` 不只是 `x` 自己），没有任何有限语法树能满足 `x = ...x...` $\to$ **失败**。
6. **消元（Eliminate）：** 若 `x ?= t` 干净无环（$x \notin \text{vars}(t)$）且 $x$ 还出现在 $E$ 的*其他*等式中，则把其余所有等式里的 $x$ 替换为 $t$（同时将 `x ?= t` 作为最终解的一部分保留下来）。

当没有任何规则可再应用时，$E$ 便处于**已解形式** $\{x_1 \stackrel{?}{=} t_1, \dots, x_m \stackrel{?}{=} t_m\}$，从而直接给出 MGU $\theta = \{x_1 \mapsto t_1, \dots, x_m \mapsto t_m\}$！

---

## 3. 三个完整手工演算示例（分步追踪）

### 示例 1 —— 成功（求得 MGU）
合一 $E_0 = \{\; f(x, g(x)) \stackrel{?}{=} f(h(z), y) \;\}$.

| 步骤 | 选中的等式 | 应用的规则 | $E$ 的当前状态 |
| :-: | :--- | :--- | :--- |
| **1** | $f(x, g(x)) \stackrel{?}{=} f(h(z), y)$ | **分解（$f$）** | $\{x \stackrel{?}{=} h(z),\; g(x) \stackrel{?}{=} y\}$ |
| **2** | $x \stackrel{?}{=} h(z)$ | **消元（$x \mapsto h(z)$）** | $\{x \stackrel{?}{=} h(z),\; g(h(z)) \stackrel{?}{=} y\}$ |
| **3** | $g(h(z)) \stackrel{?}{=} y$ | **定向** | $\{x \stackrel{?}{=} h(z),\; y \stackrel{?}{=} g(h(z))\}$ |

已达已解形式！**MGU：** $\theta = \{x \mapsto h(z),\; y \mapsto g(h(z))\}$。
*校验：* $f(x, g(x))\theta = f(h(z), g(h(z))) = f(h(z), y)\theta$。

```mermaid
flowchart LR
    T1["项 1: f(x, g(x))"] -->|"应用 θ = {x ↦ h(z), y ↦ g(h(z))}"| Res["完全相同的语法树: f(h(z), g(h(z)))"]
    T2["项 2: f(h(z), y)"] -->|"应用 θ"| Res
```

### 示例 1B —— 带变量链与多次消元的成功情形
为了看清 `solved` 如何同步更新已记录的代换，追踪 $p(a, x, h(g(z))) \stackrel{?}{=} p(z, h(y), h(y))$：

| 步骤 | 选中的等式 | 应用的规则 | 结果状态（$E$ + $\text{solved}$） |
| :-: | :--- | :--- | :--- |
| **1** | $p(a, x, h(g(z))) \stackrel{?}{=} p(z, h(y), h(y))$ | **分解（$p$）** | $\{a \stackrel{?}{=} z,\; x \stackrel{?}{=} h(y),\; h(g(z)) \stackrel{?}{=} h(y)\}$ |
| **2** | $a \stackrel{?}{=} z$ | **定向** | $\{z \stackrel{?}{=} a,\; x \stackrel{?}{=} h(y),\; h(g(z)) \stackrel{?}{=} h(y)\}$ |
| **3** | $z \stackrel{?}{=} a$ | **消元（$z \mapsto a$）** | $\{x \stackrel{?}{=} h(y),\; h(g(a)) \stackrel{?}{=} h(y)\}$；`solved={z↦a}` |
| **4** | $h(g(a)) \stackrel{?}{=} h(y)$ | **分解（$h$）** | $\{x \stackrel{?}{=} h(y),\; g(a) \stackrel{?}{=} y\}$ |
| **5** | $x \stackrel{?}{=} h(y)$ | **消元（$x \mapsto h(y)$）** | $\{g(a) \stackrel{?}{=} y\}$；`solved={z↦a, x↦h(y)}` |
| **6** | $g(a) \stackrel{?}{=} y$ | **定向** | $\{y \stackrel{?}{=} g(a)\}$ |
| **7** | $y \stackrel{?}{=} g(a)$ | **消元（$y \mapsto g(a)$）** | **`solved = {z↦a, x↦h(g(a)), y↦g(a)}`** *（注意 `x` 也被同步更新了！）* |

### 示例 2 —— 因 *Clash* 失败（符号不兼容）
合一 $E_0 = \{\; p(a, k(x), h(z)) \stackrel{?}{=} p(z, h(y), h(y)) \;\}$.

| 步骤 | 选中的等式 | 应用的规则 | $E$ 的当前状态 |
| :-: | :--- | :--- | :--- |
| **1** | $p(a, k(x), h(z)) \stackrel{?}{=} p(z, h(y), h(y))$ | **分解（$p$）** | $\{a \stackrel{?}{=} z,\; k(x) \stackrel{?}{=} h(y),\; h(z) \stackrel{?}{=} h(y)\}$ |
| **2** | $a \stackrel{?}{=} z$ | **定向** | $\{z \stackrel{?}{=} a,\; k(x) \stackrel{?}{=} h(y),\; h(z) \stackrel{?}{=} h(y)\}$ |
| **3** | $z \stackrel{?}{=} a$ | **消元（$z \mapsto a$）** | $\{z \stackrel{?}{=} a,\; k(x) \stackrel{?}{=} h(y),\; h(a) \stackrel{?}{=} h(y)\}$ |
| **4** | $k(x) \stackrel{?}{=} h(y)$ | **CLASH（`k` $\neq$ `h`）** | **失败（`ClashError`）！** |

无论给 `x` 或 `y` 代换什么，都无法把根符号 `k` 变成 `h`。

### 示例 3 —— 因 *Occurs Check* 失败及其省略后的悖论
合一 $E_0 = \{\; f(x, g(x)) \stackrel{?}{=} f(g(y), y) \;\}$.

| 步骤 | 选中的等式 | 应用的规则 | $E$ 的当前状态 |
| :-: | :--- | :--- | :--- |
| **1** | $f(x, g(x)) \stackrel{?}{=} f(g(y), y)$ | **分解（$f$）** | $\{x \stackrel{?}{=} g(y),\; g(x) \stackrel{?}{=} y\}$ |
| **2** | $x \stackrel{?}{=} g(y)$ | **消元（$x \mapsto g(y)$）** | $\{x \stackrel{?}{=} g(y),\; g(g(y)) \stackrel{?}{=} y\}$ |
| **3** | $g(g(y)) \stackrel{?}{=} y$ | **定向** | $\{x \stackrel{?}{=} g(y),\; y \stackrel{?}{=} g(g(y))\}$ |
| **4** | $y \stackrel{?}{=} g(g(y))$ | **OCCURS CHECK（$y \in \text{vars}(g(g(y)))$）** | **失败（`OccursCheckError`）！** |

**为什么省去 *occurs check* 会摧毁逻辑一致性？**
假设一个有缺陷的验证器接受了 $y = g(g(y))$（构造出无限循环项 $g(g(g(\dots)))$）。在一阶逻辑中，哪怕我们只拥有完全一致的公理 $\forall u.\, \text{Menor}(u, g(u))$（*“每个数都小于它的下一个数”*）和 $\forall v.\, \neg \text{Menor}(v, v)$（*“没有任何数小于它自己”*），缺少 *occurs check* 的证明器也会把 $v \stackrel{?}{=} u$ 与 $v \stackrel{?}{=} g(u)$ 合一，从而推导出虚假矛盾！因此，所有正规的形式化验证器与类型推导器（Vampire、Z3、Lean、Rocq、Rust、OCaml）都**强制执行** *occurs check* [19]。

---

## 4. 合一算法在真实世界中的应用

1. **一阶归结（ATP）：** 下面展示一个基于 MGU 的完整分步反驳证明，由子句 $\{C_1: (\neg \text{Humano}(x) \lor \text{Mortal}(x)),\; C_2: (\text{Humano}(\text{socrates})),\; C_3: (\neg \text{Mortal}(\text{socrates}))\}$ 证明苏格拉底必死：
   * **第 1 步：** 文字 $\neg \text{Humano}(x)$ 与 $\text{Humano}(\text{socrates})$ 并非完全相同，但我们对 $\text{Humano}(x) \stackrel{?}{=} \text{Humano}(\text{socrates})$ 执行合一，求得 MGU $\theta_1 = \{x \mapsto \text{socrates}\}$。
   * **第 2 步：** 将 $\theta_1$ 应用到 $C_1$ 得到 $(\neg \text{Humano}(\text{socrates}) \lor \text{Mortal}(\text{socrates}))$，并与 $C_2$ 归结，推导出 $R_1: (\text{Mortal}(\text{socrates}))$ [19]。
   * **第 3 步：** 将 $R_1$ 与 $C_3: (\neg \text{Mortal}(\text{socrates}))$ 归结（空 MGU $\theta_2 = \{\}$），推导出 **$\square$**！
2. **编译器类型推导（Hindley–Milner）：** 在检查 Rust、Haskell 或 OCaml 中的泛型表达式时，编译器会求解诸如 $\text{List}(\text{Pair}(A, \text{Int})) \stackrel{?}{=} \text{List}(\text{Pair}(\text{Bool}, B))$ 的方程，直接得出 MGU $\{A \mapsto \text{Bool},\; B \mapsto \text{Int}\}$——而 *occurs check* 则阻止了诸如 `T = List<T>`（未包裹在 `struct`/`enum` 中）的非法无限递归类型！

*（效率说明：反复复制整棵树在包含共享子项时可能呈现指数开销；工业级实现使用基于 DAG 的并查集（Union-Find）表示项，从而达到近线性时间复杂度 $O(n)$ —— Paterson–Wegman 算法。）*

### 从零实现合一算法的 4 个常见陷阱
1. **忘记同步更新 `solved` 字典：** 应用规则 6（`x ↦ t`）时，必须把 `x` 替换为 `t` **既**应用到剩余等式 `eqs`，**也**应用到 `solved` 中已存的值！否则 `solved` 最终可能残留 `{x ↦ y, y ↦ a}` 这样未展开的链条，而不是 `{x ↦ a, y ↦ a}`。
2. **顺序应用而非同时应用代换：** 将 `{x ↦ y, y ↦ a}` 应用到 `f(x, y)` 时，每个原始变量只能在叶子节点 `Var` 处查表*一次*——因此下方 `apply_subst` 中使用 `sub.get(t.name, t)` 而不对返回值继续递归。
3. **函数名相同时忘记检查元数（arity）：** `f(x)` 与 `f(x, y)` 拥有相同的名称 `"f"`，但元数分别为 `1` 和 `2`——必须在调用 `zip(s.args, t.args)` 之前抛出 `ClashError`（在 Python 中 `zip` 会默默按较短列表截断！）。
4. **在 *occurs check* 之前遗漏 `s == t` 判断：** 若对平凡等式 `x ?= x` 检查 `x ∈ vars(t)`，会错误触发 `OccursCheckError`！规则 3（`s == t -> continue`）必须始终排在前面。

---

## 5. 完整 Python 实现（约 75 行）

下面是可直接运行的 Martelli–Montanari 完整 Python 实现，覆盖了上述全部三个示例：

```python
from dataclasses import dataclass
from typing import Union

@dataclass(frozen=True)
class Var:
    name: str
    def __repr__(self) -> str: return self.name

@dataclass(frozen=True)
class App:
    fn: str
    args: tuple["Term", ...] = ()
    def __repr__(self) -> str:
        return self.fn if not self.args else f"{self.fn}({', '.join(map(repr, self.args))})"

Term = Union[Var, App]
class ClashError(Exception): pass
class OccursCheckError(Exception): pass

def free_vars(t: Term) -> set[str]:
    if isinstance(t, Var):
        return {t.name}
    return set().union(*(free_vars(a) for a in t.args))

def apply_subst(t: Term, sub: dict[str, Term]) -> Term:
    if isinstance(t, Var):
        return sub.get(t.name, t)
    return App(t.fn, tuple(apply_subst(a, sub) for a in t.args))

def unify(equations: list[tuple[Term, Term]]) -> dict[str, Term]:
    eqs = list(equations)
    solved: dict[str, Term] = {}
    while eqs:
        s, t = eqs.pop(0)
        if s == t:
            continue  # 规则 3：平凡消去（x ?= x 或 c ?= c）
        if isinstance(s, App) and isinstance(t, App):
            if s.fn != t.fn or len(s.args) != len(t.args):
                raise ClashError(f"{s} 与 {t} 发生符号冲突")  # 规则 2
            eqs = list(zip(s.args, t.args)) + eqs  # 规则 1：分解
        elif isinstance(t, Var):
            eqs.insert(0, (t, s))  # 规则 4：定向（变量置于左侧）
        elif isinstance(s, Var):
            if s.name in free_vars(t):
                raise OccursCheckError(f"Occurs check: {s} 出现在 {t} 中")  # 规则 5
            step = {s.name: t}
            # 规则 6：将 {s -> t} 同时应用到剩余等式与已解映射中
            eqs = [(apply_subst(a, step), apply_subst(b, step)) for a, b in eqs]
            solved = {k: apply_subst(v, step) for k, v in solved.items()}
            solved[s.name] = t
    return solved

if __name__ == "__main__":
    x, y, z = Var("x"), Var("y"), Var("z")
    a = App("a")
    f = lambda *xs: App("f", xs); g = lambda *xs: App("g", xs)
    h = lambda *xs: App("h", xs); k = lambda *xs: App("k", xs); p = lambda *xs: App("p", xs)
    print("示例 1 MGU:", unify([(f(x, g(x)), f(h(z), y))]))
    try:
        unify([(p(a, k(x), h(z)), p(z, h(y), h(y)))])
    except ClashError as e:
        print("示例 2 Clash:", e)
    try:
        unify([(f(x, g(x)), f(g(y), y))])
    except OccursCheckError as e:
        print("示例 3 Occurs Check:", e)
```

---

## 实验指导

1. 用分步表格手工追踪 Martelli–Montanari 算法对以下项对的处理过程：
   * (a) $p(a, x, h(g(z))) \stackrel{?}{=} p(z, h(y), h(y))$ *（将你的表格与示例 1B 对照！）*
   * (b) $\text{add}(x, \text{mul}(y, z)) \stackrel{?}{=} \text{add}(\text{mul}(z, w), w)$
   * (c) $\text{pair}(x, f(y)) \stackrel{?}{=} \text{pair}(y, x)$
2. 构造一对因**元数冲突**（函数名相同但参数个数不同）而触发 *clash* 的项，以及另一对触发涉及 2 个变量的**间接 *occurs check*** 的项（$x \stackrel{?}{=} f(y)$ 与 $y \stackrel{?}{=} g(x)$）。
3. 运行上述 Python 脚本并测试上述所有项对，确认在成功情形下 `apply_subst` 能使两边完全相等，而在非法情形下抛出预期的异常（`ClashError` 或 `OccursCheckError`）。

---

## 参考文献

* **[19]** Laura Kovács & Andrei Voronkov — *First-Order Theorem Proving and VAMPIRE*.