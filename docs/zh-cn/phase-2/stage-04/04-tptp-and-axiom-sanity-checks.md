# 04 — TPTP 格式与公理一致性健全性检查

[关卡目录](./README.md) | [上一篇：03 — Given Clause 算法、Vampire（AVATAR/ALASCA）与 E Prover](./03-given-clause-vampire-e-prover.md) | [下一关卡：05 — 演绎式程序验证（*Auto-Active*） →](../stage-05/README.md)

---

想象一下生产环境中的这样一场灾难：你用 TPTP 形式化了公司的 15 条访问控制规则（`admin`、`guest`、`can_write`、`can_delete`），并向 Vampire 提交猜想*“任何访客都不能删除生产数据库”*。Vampire 在 **2 毫秒**内返回 **`SZS status Theorem`**！你正准备庆祝——却猛然发现其中两条公理暗中自相矛盾（`admin(root)` 与 `guest(root)` 同时存在），导致整个系统处于不一致状态。

在经典逻辑中，不一致的公理库可以证明**绝对任何命题**——包括 `1 = 0` 或者明明漏洞百出却证明系统绝对安全（*爆炸原理*）[31]。更隐蔽的还有一种名为**域坍缩（*domain collapse*）**的缺陷：公理彼此*并不*矛盾，但它们强迫整个论域只能包含 **1 个孤立元素**，使得宇宙中的一切对象都彼此相等！因此，撰写专业的 **TPTP** 文件时，必须借助 Vampire 与 **Mace4** 执行一套强制性的**公理健全性检查（*sanity checks*）** [31]。

---

## 核心概念与术语

* **TPTP（*Thousands of Problems for Theorem Provers*）：** 面向 ATP 的国际标准输入输出格式，包含三种主要方言 [17, 19, 31]：
  * `cnf`：纯子句范式（不写量词；所有大写开头的变量均隐含 $\forall$）。
  * `fof`：无类型一阶形式（`!` 表 $\forall$，`?` 表 $\exists$，`&` 表 $\land$，`|` 表 $\lor$，`~` 表 $\neg$，`=>` 表 $\rightarrow$，`<=>` 表 $\leftrightarrow$，`!=` 表 $\neq$）。
  * `tff`：带显式类型的一阶形式（支持 `$tType`、`$o`、`$int`、`$real` 以及 `$sum`、`$difference`、`$less`、`$greatereq` 等算术操作）。
* **TPTP 大小写规则：** 类 Prolog 的严格句法约定！以**大写字母**开头的名称（`X`、`User`、`U`）是**变量**；以**小写字母**开头的名称（`alice`、`root`、`zero`）是**常量、函数或谓词**。
* **SZS 本体：** 证明器裁决结果的标准化状态词汇 [17]：
  * `Theorem`：$S_0 = \Gamma \cup \{\neg C\}$ 已被反驳（$\Gamma \models C$）。
  * `CounterSatisfiable`：存在某个模型使公理 $\Gamma$ 为真、而猜想 $C$ 为**假**（$C$ 不成立！）。
  * `Satisfiable` / `Unsatisfiable`：当没有 `conjecture` 时（或在 `cnf` 文件中）的裁决结果。
* **爆炸原理（*Ex Falso Quodlibet*）：** 经典逻辑定律，指从矛盾（$\bot$）可以推出任意命题 $C$：

  $$\bot \;\models\; C \quad \text{对任意公式 } C$$

  * **通俗读法：** 若公理蕴含假（$\bot$），则无论真假还是荒谬的断言 $C$ 都会自动成为这组公理的逻辑推论。
  * **具体示例：** 若公理中同时存在 `can_write(root)` 与 `~can_write(root)`，我们就能通过一次二元归结立刻“证明” `2 + 2 = 5` 或 `alice = bob`！
* **域坍缩（*Domain Collapse*）：** 一种隐蔽的建模错误——公理并**未**推导出 `$false`，却迫使论域大小只能为 $|D| = 1$（宇宙中的所有对象都相等：$\forall x, y.\, x = y$）[31]。
* **有限模型搜索器（`Mace4` / `vampire --mode casc_sat`）：** 寻找使公理为真的具体有限结构（$|D| = 1, 2, 3, \dots$）的工具——既用于寻找反例，也用于**证明你的公理确实允许存在一个 $|D| \ge 2$ 的非平凡真实模型** [5, 31]。

---

## 1. TPTP 语法速查指南（`cnf`、`fof`、`tff`）

| 逻辑构造 | 数学记法 | `fof` / `tff` 语法 | `cnf` 语法 |
| :--- | :--- | :--- | :--- |
| 全称 / 存在 | $\forall x,\; \exists y$ | `![X]: (...)`, `?[Y]: (...)` | 隐式变量 `X`（$\forall$） |
| 与 / 或 / 非 | $\land,\; \lor,\; \neg$ | `&`, `\|`, `~` | 独立子句 / `\|` / `~` |
| 蕴含 / 等价 | $\rightarrow,\; \leftrightarrow$ | `=>`, `<=>` | *（不存在；已完成子句化）* |
| 相等 / 不等 | $=,\; \neq$ | `=`, `!=` | `=`, `!=` |
| `tff` 类型 | 布尔 / 整数 | `$o`, `$int`, `$tType` | *（无类型）* |
| `tff` 算术 | $+,\; <,\; \ge$ | `$sum(A,B)`, `$less(A,B)`, `$greatereq(A,B)` | *（不适用）* |

### 可执行的 `tff` 与 `cnf` 示例
保存为 `rbac_tff.p`：
```prolog
tff(user_type, type, user: $tType).
tff(alice_decl, type, alice: user).
tff(bob_decl, type, bob: user).
tff(level_decl, type, level: user > $int).
tff(can_delete_decl, type, can_delete: user > $o).

tff(ax_distinct, axiom, alice != bob).
tff(ax_alice, axiom, level(alice) = 10).
tff(ax_bob, axiom, level(bob) = 2).
tff(ax_policy, axiom, ![U: user]: (can_delete(U) <=> $greatereq(level(U), 5))).

tff(conj_policy, conjecture, can_delete(alice) & ~can_delete(bob)).
```
对应的直接 `cnf` 等价版本（`socrates_cnf.p` — 已将猜想取反记为 `negated_conjecture`）：
```prolog
cnf(ax_rule, axiom, ~human(X) | mortal(X)).
cnf(ax_fact, axiom, human(socrates)).
cnf(conj_neg, negated_conjecture, ~mortal(socrates)).
```
在证明器中的输出：
```bash
$ vampire --mode casc -t 5 rbac_tff.p
% SZS status Theorem for rbac_tff

$ eprover --auto socrates_cnf.p
% SZS status Unsatisfiable for socrates_cnf
```

---

## 2. 公理健全性检查 4 步协议

在接受基于一组新公理 $\Gamma$ 证明的任何定理之前，务必依次执行这 4 项检查 [31]：

```mermaid
flowchart TD
    AX["公理库 Gamma"] --> T1["测试 1：猜想 $false（爆炸检查）"]
    T1 -->|"SZS status Theorem"| ERR1["严重错误：公理不一致！请修复 Gamma"]
    T1 -->|"Timeout / CounterSatisfiable"| T2["测试 2：荒谬猜想（例如 a = b）"]
    T2 -->|"SZS status Theorem"| ERR2["警报：存在矛盾或域坍缩（|D|=1）！"]
    T2 -->|"未能证明"| T3["测试 3：搜索有限模型（Mace4 / casc_sat 要求 |D| >= 2）"]
    T3 -->|"找到模型"| T4["测试 4：证明真实业务猜想"]
    T3 -->|"无有限模型"| WARN["确认 Gamma 是否本质要求无穷域（如 Peano 算术）"]
    T4 --> OK(["经审计且可信的 SZS status Theorem"])
```

---

## 3. 实战测试 1：用 `$false` 捕获公理爆炸

保存带有隐藏访问角色冲突的 `policy_explosion.p`：

```prolog
% policy_explosion.p — Contem contradicao oculta!
fof(ax1, axiom, ![U]: (admin(U) => can_write(U))).
fof(ax2, axiom, ![U]: (guest(U) => ~can_write(U))).
fof(ax3, axiom, admin(root)).
fof(ax4, axiom, ![U]: (guest(U) | admin(U))).
% Bug acidental: root recebeu tambem o papel guest!
fof(ax5, axiom, guest(root)).

% Teste de sanidade 1: perguntar se os axiomas provam absurdo ($false)
fof(sanity_false, conjecture, $false).
```
Vampire 的带注释输出：
```bash
$ vampire --mode casc -t 5 policy_explosion.p
% SZS status Theorem for policy_explosion
% ...
% cnf: admin(root), ~admin(X) | can_write(X), guest(root), ~guest(X) | ~can_write(X) -> $false
```
**严重故障！** 这组公理直接证明了 `$false`。任何荒谬猜想（`alice = bob` 或 `~can_write(alice)`）都会因为 *Ex Falso Quodlibet* 而虚假地返回 `Theorem`！移除 `ax5`（改为声明 `guest(bob)` 而非 `guest(root)`）后，测试 1 将不再能证明 `$false`，而是返回 `CounterSatisfiable` / `Timeout`。

---

## 4. 实战测试 2：在 Mace4 与 Vampire 中检测域坍缩（$|D| = 1$）

现在来看 `queue_collapse.p`，它**能够通过**测试 1（无法证明 `$false`！），但却强迫所有对象坍缩为 `nil`：

```prolog
% queue_collapse.p — Passa no teste $false, mas só admite modelo com |D| = 1!
fof(ax_nil, axiom, ![X]: head(X) = nil).
fof(ax_inj, axiom, ![X, Y]: (head(X) = head(Y) => X = Y)).

% Teste 3: exigir pelo menos 2 elementos distintos no domínio
fof(at_least_two, axiom, ?[X, Y]: X != Y).
```
在 Vampire 中运行 `--mode casc_sat`：
```bash
$ vampire --mode casc_sat -t 5 queue_collapse.p
% SZS status Unsatisfiable for queue_collapse
```
接着在 **Mace4**（`queue_test.in`）中运行同一模型：
```prolog
formulas(assumptions).
  all x (head(x) = nil).
  all x all y (head(x) = head(y) -> x = y).
end_of_list.
```
```bash
$ mace4 -n 1 -N 4 -f queue_test.in
============================== MODEL =================================
interpretation( 1, [number=1, seconds=0], [
    function(nil, [ 0 ]),
    function(head(_), [ 0 ])
]).
============================== end of model ==========================

$ mace4 -n 2 -f queue_test.in
Exiting with failure (SEARCH FAILED)
```
**诊断结果：** 仅存在 `|D| = 1` 的模型！修正 `ax_nil`（例如移除全局常量约束 `head(X) = nil` 以允许 `nil` 之外的元素）后，Mace4 会立刻找到一个健康的 $|D| = 2$ 模型：
```text
============================== MODEL =================================
interpretation( 2, [number=1, seconds=0], [
    function(nil, [ 0 ]),
    function(head(_), [ 0, 1 ])
]).
============================== end of model ==========================
```
这个具体模型无可辩驳地证明了你的公理不仅一致，**而且**能够容纳多个彼此不同的对象 [31]！

---

## 常见陷阱

1. **在 TPTP 中混用首字母大小写：** 在 `fof` 中把常量写成 `admin(Alice)` 会把 `Alice` 变成一个**全称变量**（$\forall \text{Alice}.\, \text{admin}(\text{Alice})$——即“宇宙中的一切都是管理员”！），而不是常量 `alice`！务必对常量/函数/谓词使用小写开头，仅对受量词约束的变量使用大写开头。
2. **忘记 TPTP 每行末尾的句号 `.`：** Vampire 或 E Prover 的语法解析报错通常指向漏掉句号的下一行。
3. **误以为找不到有限模型就一定是错误：** 如果公理刻画的是无穷自然数（Peano 公理：`s(X) != zero` 与 `s(X) = s(Y) => X = Y`），那么根本不存在有限模型——Mace4 对任意 $n$ 都会失败，这完全符合预期。但对于访问控制策略或有限状态机，Mace4 找不到模型往往立刻暴露出建模缺陷 [31]。

---

## 实验指导（第 8 周 — 第 2 部分）

1. 编写一个 TPTP 文件（`fof` 或 `tff`）来建模自定义领域（RBAC 访问控制、有向无环依赖图或业务规则）[31]。
2. 执行完整的 **4 项健全性检查**：
   * *(1)* 在 Vampire 中测试 `$false` 猜想（确认**不会**返回 `Theorem`）。
   * *(2)* 测试已知荒谬猜想（例如 `alice = bob`）。
   * *(3)* 使用 **Mace4**（`mace4 -n 2`）或 **Vampire**（`--mode casc_sat` 配合 `?[X, Y]: X != Y`）搜索有限模型，并保存输出的 `interpretation(2, ...)` [31]。
   * *(4)* 证明真实猜想并获得 `SZS status Theorem`。
3. 使用 `$int` 将问题翻译为 `tff`，并在 Vampire 中测试量化数值规则 [6, 17]。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notas](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
