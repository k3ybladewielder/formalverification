# 01 — 命题语法、语义与合取范式 CNF（Tseitin 变换）

[关卡目录](./README.md) | [下一篇：02 — 电路与控制流的命题逻辑建模](./02-circuits-and-control-modeling.md)

---

想象一下，你为一个银行系统编写了如下访问控制规则：

> *“如果用户是管理员（`admin`），或者持有有效令牌（`token`）且 IP 在白名单中（`ip_ok`），则允许访问（`acesso`）。但如果账户处于锁定状态（`bloqueado`），则绝不允许访问。”*

某人匆忙写下了这样的代码：
```python
acesso = admin or token and ip_ok and not bloqueado
```
由于 Python 中 `and` 的优先级高于 `or`，当 `admin` 为 `True` 且 `bloqueado` 也为 `True` 时，**`acesso` 的结果依然是 `True`**！如何针对这 4 个变量的**所有**可能取值组合，自动检测出该实现是否违反了安全规约？

为了以机械方式回答这个问题，我们需要两件工具：(1) 一套用于精确书写布尔规则的数学语言（**命题逻辑** [4]）；(2) 一种将其提交给自动判定引擎的标准化表示形式（借助 **Tseitin 变换**得到的**合取范式 — CNF**）。

---

## 核心概念与术语

在接触任何公式之前，先明确本模块中每个符号与术语的准确含义：

* **原子命题（$p \in \mathcal{P}$）：** 不可再分的布尔变量（如 `admin` 或 `x1`），仅能取两个值：$\top$（真 / `1`）或 $\bot$（假 / `0`）。符号 $\mathcal{P}$ 表示所有可用原子命题的集合，$\in$ 读作“属于”。
* **逻辑联结词：** 将原子命题组合为更大公式的运算符：
  * $\neg p$（“非 $p$”）：将 $p$ 的值取反。
  * $p \land q$（“$p$ 且 $q$”）：仅当两者均为 $\top$ 时为真。
  * $p \lor q$（“$p$ 或 $q$”）：至少有一个为 $\top$ 时为真。
  * $p \rightarrow q$（“若 $p$，则 $q$”）：仅当 $p = \top$ 且 $q = \bot$ 时为假。
  * $p \leftrightarrow q$（“$p$ 当且仅当 $q$”）：当 $p$ 与 $q$ 取值相同时为真。
  * $p \oplus q$（“$p$ 异或 $q$”）：当 $p$ 与 $q$ 取值相反时为真。
* **文字（Literal，$l$）：** 验证算法使用的最基本单元——要么是正原子命题（$p$），要么是否定原子命题（$\neg p$）。
* **子句（Clause）：** 若干文字的析取（$\lor$），例如 $(p \lor \neg q \lor r)$。只要其中**至少有一个**文字为真，该子句即被满足。
* **AST（抽象语法树，*Abstract Syntax Tree*）：** 表示公式括号与运算符层次关系的语法树（例如根节点为 $\lor$，子节点为 $p$ 和 $\land$）。
* **真值表（Truth Table）：** 穷举 $n$ 个变量全部 $2^n$ 种 `0` 和 `1` 组合，并逐行计算公式最终结果的表格。
* **真值赋值（$\nu : \mathcal{P} \to \{\top, \bot\}$）：** 为每个原子命题指定一个固定值（$\top$ 或 $\bot$）的函数——换言之，就是真值表中的**某一行**。
* **可满足（SAT）：** 若公式 $\varphi$ 在赋值 $\nu$ 下求值为 $\top$，记作 $\nu \models \varphi$（“$\nu$ 满足 $\varphi$”）。若存在**至少一个**赋值 $\nu$ 使得 $\nu \models \varphi$，则称 $\varphi$ 是 **SAT**（可满足的）。
* **不可满足（UNSAT）：** 没有任何赋值能够满足 $\varphi$（真值表最后一列全为 $\bot$）。形式化地记为：$\forall \nu, \nu \not\models \varphi$（“对所有赋值 $\nu$，$\nu$ 都不满足 $\varphi$”）。
* **重言式 / 永真式（$\models \varphi$）：** 所有可能赋值都满足 $\varphi$（真值表最后一列全为 $\top$）。
* **逻辑等价（$\varphi \equiv \psi$）：** $\varphi$ 与 $\psi$ 在全部 $2^n$ 行真值表上产生完全相同的真值（$\top$ 或 $\bot$）。
* **等可满足性（$\varphi \equiv_{\text{sat}} \psi$）：** $\varphi$ 为 SAT 当且仅当 $\psi$ 为 SAT。与 $\equiv$ 不同，$\psi$ 可以引入新的辅助变量，因而两者的真值表规模可以不同，只要“是否有解”的最终结论完全一致即可。

---

## 1. 真值表与“有效性—反驳”对偶关系

为免依赖死记硬背，下表列出了两个原子命题 $p$ 与 $q$ 的基本联结词真值表：

| $p$ | $q$ | $\neg p$ | $p \land q$ | $p \lor q$ | $p \oplus q$ | $p \rightarrow q$ | $p \leftrightarrow q$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $\bot$ | $\bot$ | $\top$ | $\bot$ | $\bot$ | $\bot$ | $\top$ | $\top$ |
| $\bot$ | $\top$ | $\top$ | $\bot$ | $\top$ | $\top$ | $\top$ | $\bot$ |
| $\top$ | $\bot$ | $\bot$ | $\bot$ | $\top$ | $\top$ | $\bot$ | $\bot$ |
| $\top$ | $\top$ | $\bot$ | $\top$ | $\top$ | $\bot$ | $\top$ | $\top$ |

请留意 $p \rightarrow q$ 的第 3 行（$p = \top, q = \bot$）：这是蕴含式成立失败的**唯一**情形。如果你承诺*“如果下雨（$p$），我就带伞（$q$）”*，只有当下雨且你没带伞时才算违背承诺。

在形式化验证中，我们希望证明系统 $S$ 在**任何**执行情况下都满足性质 $P$，即 $S \rightarrow P$ 是重言式（$\models S \rightarrow P$）。为 100 个变量构建真值表需要 $2^{100}$ 行——这在物理上是不可能的。因此，验证器采用**反驳归约（Reduction by Refutation）**：

$$\models (S \rightarrow P) \quad \Longleftrightarrow \quad (S \land \neg P) \text{ 是 UNSAT}$$

**如何用通俗语言阅读：** “性质 $P$ 在系统 $S$ 中恒成立，当且仅当**不可能**出现系统 $S$ 正常运行的同时性质 $P$ 为假的情形。”

**具体示例（访问控制缺陷）：**
设 $S$ 为实现规则（`acesso` $\leftrightarrow (\text{admin} \lor (\text{token} \land \text{ip\_ok} \land \neg \text{bloqueado}))$），$P$ 为安全策略（`bloqueado` $\rightarrow \neg \text{acesso}$）。我们检验 $S \land \neg P$：
* $\neg P$ 即 $\neg(\text{bloqueado} \rightarrow \neg \text{acesso}) \equiv (\text{bloqueado} \land \text{acesso})$。
* 取赋值 $\nu = \{\text{admin}=\top, \text{bloqueado}=\top, \text{token}=\bot, \text{ip\_ok}=\bot, \text{acesso}=\top\}$，此时 $S = \top$ 且 $\neg P = \top$！
* 因此 $S \land \neg P$ 为 **SAT**——而 $\nu$ 正是**反例**（证明存在缺陷的测试用例）[1]。若将代码修正为 `(admin or (token and ip_ok)) and not bloqueado`，求解器将返回 **UNSAT**，从而针对全部 16 种组合证明其正确性 [1, 4]。

---

## 2. 范式：NNF、朴素 CNF 与指数爆炸

工业级 SAT 求解器（MiniSat、Kissat、CaDiCaL）并不接受带有 $\rightarrow$、$\leftrightarrow$ 及多层嵌套括号的任意语法树；它们要求所有公式均采用**合取范式（CNF）**：由子句构成的一个大 `AND`（$\bigwedge$），其中每个子句又是由文字构成的 `OR`（$\bigvee$）：

$$\bigwedge_{i=1}^{m} \left( \bigvee_{j=1}^{k_i} l_{i,j} \right)$$

**如何用通俗语言阅读：** “整个公式是由 $m$ 条必须同时满足（$\bigwedge$）的约束（子句）组成的列表，而每条约束 $i$ 提供 $k_i$ 个由‘或’（$\bigvee$）连接的备选文字。”

### 保持严格等价的转换步骤（朴素方法）

1. **消去 $\leftrightarrow$ 与 $\rightarrow$：**
   * $(A \leftrightarrow B) \equiv (\neg A \lor B) \land (\neg B \lor A)$
   * $(A \rightarrow B) \equiv (\neg A \lor B)$
2. **转换为 NNF（否定范式，*Negation Normal Form*）：** 利用德摩根律与双重否定律，将所有否定符号 $\neg$ 下推至紧贴原子命题：
   * $\neg(A \land B) \equiv \neg A \lor \neg B$
   * $\neg(A \lor B) \equiv \neg A \land \neg B$
   * $\neg\neg A \equiv A$
3. **将 $\lor$ 分配到 $\land$ 上：** 反复应用 $(A \land B) \lor C \equiv (A \lor C) \land (B \lor C)$，直到没有任何 $\lor$ 位于 $\land$ 上方。

### 完整分步演算：对真实公式执行 NNF $\to$ 朴素 CNF

考虑公式 $\varphi = \neg\big((p \rightarrow q) \land (r \lor s)\big) \lor (p \land t)$，我们逐步转换如下：

1. **消去 $\rightarrow$：** 将 $(p \rightarrow q)$ 替换为 $(\neg p \lor q)$：
   $$\varphi_1 = \neg\big((\neg p \lor q) \land (r \lor s)\big) \lor (p \land t)$$
2. **化为 NNF（将 $\neg$ 向内下推）：** 对左侧块应用 $\neg(A \land B) \equiv \neg A \lor \neg B$：
   $$\varphi_2 = \big(\neg(\neg p \lor q) \lor \neg(r \lor s)\big) \lor (p \land t)$$
   再次对 $\neg(\neg p \lor q) \equiv (\neg\neg p \land \neg q) \equiv (p \land \neg q)$ 以及 $\neg(r \lor s) \equiv (\neg r \land \neg s)$ 应用德摩根律：
   $$\varphi_{\text{NNF}} = \big((p \land \neg q) \lor (\neg r \land \neg s)\big) \lor (p \land t)$$
   *（已到达 NNF：所有否定都直接贴在原子命题 $q, r, s$ 上。）*
3. **将 $\lor$ 分配到 $\land$ 上（瓶颈所在！）：**
   * 首先分配 $(p \land \neg q) \lor (\neg r \land \neg s)$：
     $$((p \land \neg q) \lor \neg r) \land ((p \land \neg q) \lor \neg s) \equiv (p \lor \neg r) \land (\neg q \lor \neg r) \land (p \lor \neg s) \land (\neg q \lor \neg s)$$
   * 现在我们得到 4 条子句，必须把剩余项 $\lor (p \land t)$ 分配到这 4 条子句中的**每一条**上！由于 $(C \lor (p \land t)) \equiv (C \lor p) \land (C \lor t)$，4 条子句瞬间翻倍为 **8 条子句**：
     $$(p \lor \neg r \lor p) \land (p \lor \neg r \lor t) \land (\neg q \lor \neg r \lor p) \land (\neg q \lor \neg r \lor t) \land \dots$$

看清其中的危险了吗？每当一个 `OR` 遇到一个 `AND`，子句数量就会**成倍相乘**。对于公式族 $\varphi_n = (x_1 \land y_1) \lor (x_2 \land y_2) \lor \dots \lor (x_n \land y_n)$，它在内存中仅占 $O(n)$ 个字符，但分配律会生成 **$2^n$ 条子句**！当 $n = 30$ 时，子句数将超过 10 亿条。

---

## 3. Tseitin 变换（线性规模 CNF）

1968 年，**G. S. Tseitin** 展示了如何绕开这一指数爆炸 [4, 25]：不再将 $\lor$ 分配到 $\land$ 上，而是为公式 AST 中的每个内部节点命名一个**新（辅助）变量** $t_i$，并添加一组简短的局部子句，声明*“$t_i$ 的值等于该子公式的运算结果”*。

这一变换不再保持严格逻辑等价（因为引入了原先不存在的 $t_i$ 变量），但它保持了**等可满足性**（$\varphi \equiv_{\text{sat}} \psi_{\text{Tseitin}}$），且公式规模严格呈**线性增长** $O(|\varphi|)$ [4]。

### 按运算符划分的局部翻译表

| 运算符 / 子公式 | 辅助导线定义 | 等价 CNF 子句（为什么？） |
| :--- | :--- | :--- |
| **NOT** | $t \leftrightarrow \neg a$ | $(\neg t \lor \neg a) \land (t \lor a)$ *（若 $t=1 \Rightarrow a=0$；若 $t=0 \Rightarrow a=1$）* |
| **AND** | $t \leftrightarrow (a \land b)$ | $(\neg t \lor a) \land (\neg t \lor b) \land (t \lor \neg a \lor \neg b)$ |
| **OR** | $t \leftrightarrow (a \lor b)$ | $(t \lor \neg a) \land (t \lor \neg b) \land (\neg t \lor a \lor b)$ |
| **IMPLIES** | $t \leftrightarrow (a \rightarrow b)$ | $(t \lor a) \land (t \lor \neg b) \land (\neg t \lor \neg a \lor b)$ |
| **XOR** | $t \leftrightarrow (a \oplus b)$ | $(\neg t \lor \neg a \lor \neg b) \land (\neg t \lor a \lor b) \land (t \lor \neg a \lor b) \land (t \lor a \lor \neg b)$ |

### 对同一公式 $\varphi$ 分步执行 Tseitin 变换

现在我们对 $\varphi = \neg\big((p \rightarrow q) \land (r \lor s)\big) \lor (p \land t)$ 应用 Tseitin 变换，全程无需任何分配律！自底向上为每个子表达式命名：
* $v_1 \leftrightarrow (p \rightarrow q)$ $\implies (v_1 \lor p) \land (v_1 \lor \neg q) \land (\neg v_1 \lor \neg p \lor q)$ *（3 条子句）*
* $v_2 \leftrightarrow (r \lor s)$ $\implies (v_2 \lor \neg r) \land (v_2 \lor \neg s) \land (\neg v_2 \lor r \lor s)$ *（3 条子句）*
* $v_3 \leftrightarrow (v_1 \land v_2)$ $\implies (\neg v_3 \lor v_1) \land (\neg v_3 \lor v_2) \land (v_3 \lor \neg v_1 \lor \neg v_2)$ *（3 条子句）*
* $v_4 \leftrightarrow \neg v_3$ $\implies (\neg v_4 \lor \neg v_3) \land (v_4 \lor v_3)$ *（2 条子句）*
* $v_5 \leftrightarrow (p \land t)$ $\implies (\neg v_5 \lor p) \land (\neg v_5 \lor t) \land (v_5 \lor \neg p \lor \neg t)$ *（3 条子句）*
* $v_6 \leftrightarrow (v_4 \lor v_5)$ $\implies (v_6 \lor \neg v_4) \land (v_6 \lor \neg v_5) \land (\neg v_6 \lor v_4 \lor v_5)$ *（3 条子句）*
* **根节点断言：** $(v_6)$ *（1 条单位子句，强制要求整个公式为真）*。

```mermaid
flowchart TD
    V6["v6 ↔ (v4 ∨ v5) — 根节点"] --> V4["v4 ↔ ¬v3"]
    V6 --> V5["v5 ↔ (p ∧ t)"]
    V4 --> V3["v3 ↔ (v1 ∧ v2)"]
    V3 --> V1["v1 ↔ (p → q)"]
    V3 --> V2["v2 ↔ (r ∨ s)"]
    V6 -.->|"单位子句"| Root["(v6) = 真"]
```

总计仅需 **18 条**短子句！如果公式由 20 个用 `OR` 连接的 `AND` 块组成，Tseitin 变换只会生成约 **61 条子句**，而朴素方法则需要 $2^{20} = 1\,048\,576$ 条。*（注：**Plaisted–Greenbaum** 优化进一步指出：若某个子公式仅以正极性出现，只需编码单向蕴含 $t \rightarrow (a \circ b)$ 即可代替双向等价 $\leftrightarrow$，从而省去近一半子句。）*

---

## 4. DIMACS CNF 格式与 Python Tseitin 编码器

SAT 求解器采用 **DIMACS CNF** 文本格式：变量用正整数表示（`1, 2, 3...`），否定用负整数表示（`-1, -2`），每条子句以 `0` 结尾，文件头为 `p cnf <num_vars> <num_clauses>`。

下面是一个完整可执行的 Python Tseitin 编码器（支持 `Var`、`Not`、`And`、`Or`、`Implies`、`Xor`），可直接输出 DIMACS 格式：

```python
from dataclasses import dataclass
from typing import Union

@dataclass(frozen=True)
class Var: name: str
@dataclass(frozen=True)
class Not: child: "Expr"
@dataclass(frozen=True)
class And: left: "Expr"; right: "Expr"
@dataclass(frozen=True)
class Or: left: "Expr"; right: "Expr"
@dataclass(frozen=True)
class Implies: left: "Expr"; right: "Expr"
@dataclass(frozen=True)
class Xor: left: "Expr"; right: "Expr"

Expr = Union[Var, Not, And, Or, Implies, Xor]

class TseitinEncoder:
    def __init__(self) -> None:
        self.var_ids: dict[str, int] = {}
        self.memo: dict[Expr, int] = {}
        self.next_id: int = 1
        self.clauses: list[list[int]] = []

    def _fresh(self) -> int:
        vid = self.next_id
        self.next_id += 1
        return vid

    def _encode_node(self, expr: Expr) -> int:
        if isinstance(expr, Var):
            if expr.name not in self.var_ids:
                self.var_ids[expr.name] = self._fresh()
            return self.var_ids[expr.name]
        if expr in self.memo:  # 复用重复出现的子公式（DAG 共享）
            return self.memo[expr]
        t = self._fresh()
        if isinstance(expr, Not):
            a = self._encode_node(expr.child)
            self.clauses.extend([[-t, -a], [t, a]])
        elif isinstance(expr, And):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[-t, a], [-t, b], [t, -a, -b]])
        elif isinstance(expr, Or):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[t, -a], [t, -b], [-t, a, b]])
        elif isinstance(expr, Implies):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[t, a], [t, -b], [-t, -a, b]])
        elif isinstance(expr, Xor):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[-t, -a, -b], [-t, a, b], [t, -a, b], [t, a, -b]])
        self.memo[expr] = t
        return t

    def to_dimacs(self, expr: Expr, assert_true: bool = True) -> str:
        root = self._encode_node(expr)
        self.clauses.append([root if assert_true else -root])
        lines = [f"c 原始变量映射: {self.var_ids}",
                 f"p cnf {self.next_id - 1} {len(self.clauses)}"]
        lines.extend(" ".join(map(str, cl)) + " 0" for cl in self.clauses)
        return "\n".join(lines)

if __name__ == "__main__":
    # 测试包含 20 个合取对的 DNF：(x0 ∧ y0) ∨ ... ∨ (x19 ∧ y19)
    dnf_20: Expr = And(Var("x0"), Var("y0"))
    for i in range(1, 20):
        dnf_20 = Or(dnf_20, And(Var(f"x{i}"), Var(f"y{i}")))
    enc = TseitinEncoder()
    dimacs = enc.to_dimacs(dnf_20)
    print(f"Tseitin 生成了 {len(enc.clauses)} 条子句（对比朴素 CNF 的 2^20 = 1,048,576 条）！")
    print("\n".join(dimacs.splitlines()[:8]))
```

---

## 实验指导

1. 手工将 $(p \rightarrow q) \land (q \rightarrow r) \rightarrow (p \rightarrow r)$ 的否定式转换为 CNF，并通过真值表或代换验证不存在使其为真的赋值（从而证明蕴含传递性是一个重言式）。
2. 将上述 Python 编码器保存为 `tseitin.py` 并运行，对比为 $\varphi_{20}$ 生成的子句数（118 条！）与分配律展开所得 CNF 的指数级上限（$1\,048\,576$ 条子句）。
3. 为 `TseitinEncoder` 增加 `Iff`（$a \leftrightarrow b$）分支——可以等价改写为 `Not(Xor(a, b))`，也可以直接展开其 4 条子句——并编码导言中的访问控制缺陷，检查输出的 DIMACS 内容。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[4]** John Harrison — *Formal verification* (University of Cambridge).
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis*（*bit-blasting* 与布尔编码）。