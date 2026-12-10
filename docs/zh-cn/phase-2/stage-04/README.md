# 关卡 04：自动定理证明器（ATP）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)

---

## 为什么本关卡至关重要

在关卡 03 中，我们看到了 SMT 求解器的边界：一旦规约依赖于串联在数学公理、抽象代数或领域逻辑规则中的**任意量词**（$\forall$ 与 $\exists$），*E-matching* 这类启发式算法就会变得不完备并返回 `unknown` [6]。**自动定理证明器（ATP — *Automated Theorem Provers*）**正是为了解决这一问题而生：它们直接工作在**带等词的完整一阶逻辑（FOL）**之上，提供**反驳完备（*refutationally complete*）**的演算系统——只要猜想确实是公理的逻辑推论，ATP 就必然能在有限步内找到证明（仅受时间与内存限制）[17, 19]。

掌握 ATP 还能让你免受形式化建模中最危险的错误之一侵害：从相互矛盾的公理推导出“任意结论”（*Ex Falso Quodlibet*，爆炸原理），或者使模型退化为单元素平凡域（域坍缩 *domain collapse*）[31]。此外，理解叠加演算（Superposition）与 *splitting* 也能为你操作 Isabelle 中的 **Sledgehammer** 等自动化桥梁（关卡 06）打下基础 [5]。

## 概览

**关卡 04**（第二阶段第 7–8 周）深入剖析现代自动定理证明器的内部架构 [5, 6, 17, 19, 31]：
1. **子句化与反驳证明：** 如何通过 NNF、*miniscoping*、**Skolem 化**与 CNF 将 $\Gamma \cup \{\neg C\}$ 转化为子句集合，并将 Herbrand 定理与基于 **MGU** 的归结饱和过程连接起来 [17, 18, 19]。
2. **有序归结与叠加演算（Superposition）：** 如何内建支持等词，并借助 **KBO/LPO** 项序与**解调重写（*demodulation*）**定向重写方向，从而避免显式同余公理引发的组合爆炸 [6, 17, 19]。
3. **Given Clause、Vampire（AVATAR/ALASCA）与 E Prover：** *Active* 与 *Passive* 集合在 **Otter** 与 **Discount** 循环中的演化方式，**AVATAR** 如何耦合 SAT/SMT 引擎来拆分（*split*）子句，以及 **ALASCA** 如何整合量化算术 [5, 6, 17, 19, 28]。
4. **TPTP 格式与公理健全性检查：** `cnf`/`fof`/`tff` 语法、**SZS** 状态本体，以及利用 **Mace4** / `--mode casc_sat` 防范矛盾与域坍缩的 4 步检查协议 [31]。

---

## 前置基础与符号速查指南

请确保回顾**第一阶段（关卡 02）**中的合一（Unification）、最一般合一子（MGU）与 Skolem 化。阅读本关卡时，可将下表作为速查字典：

| 符号 / 记法 | 名称 | 通俗读法 | 速览示例 |
| :--- | :--- | :--- | :--- |
| $\Gamma \models C$ | 语义蕴含 | “从公理 $\Gamma$ 必然推出猜想 $C$” | $\Gamma \cup \{\neg C\}$ 为 `UNSAT` |
| $\square$ 或 $\bot$ | 空子句 | “显式矛盾 / 反驳终点” | 将 $P(a)$ 与 $\neg P(a)$ 归结得到 $\square$ |
| $sk(x)$ | Skolem 函数 | “依赖于 $x$ 的存在见证（witness）” | $\forall x \exists y.\, R(x,y) \leadsto R(x, sk(x))$ |
| $\theta = \text{mgu}(s, t)$ | 最一般合一子 | “使 $s$ 与 $t$ 完全相同的最小代换” | $\text{mgu}(P(x, a), P(b, y)) = \{x \mapsto b, y \mapsto a\}$ |
| $H_U$ / $H_B$ | Herbrand 域与 Herbrand 基 | “所有可构造的无变量项 / 无变量原子” | 由 `0`、`s(_)` 构成：$H_U = \{0, s(0), s(s(0)), \dots\}$ |
| $l \succ r$ | 项序（Term Ordering） | “在 KBO/LPO 下 $l$ 严格大于 $r$” | `m(m(x,y),z) > m(x,m(y,z))` |
| `![X]:` / `?[X]:` | TPTP 量词 | “对所有 `X`”（$\forall$）/ “存在 `X`”（$\exists$） | 变量**首字母大写**；常量**首字母小写** |
| `$o`, `$int`, `$tType` | `tff` 基础类型 | “布尔型、整型与新抽象类型” | `user: $tType`, `level: user > $int` |

---

## 关卡 04 架构图

```mermaid
flowchart LR
    TPTP["TPTP 问题（fof / tff / cnf）：公理 Gamma + 猜想 C"] --> NEG["否定猜想：S0 = Gamma U {NOT C}"]
    NEG --> CLAUS["子句化（NNF -> Skolem -> PNF -> CNF）（模块 01）"]
    CLAUS --> GC["Given Clause 算法：Active 对比 Passive（模块 03）"]
    GC --> SUP["有序归结与 KBO/LPO 叠加演算（模块 02）"]
    SUP -->|"解调重写与子句包含（Subsumption）"| GC
    GC <-->|"AVATAR：不共享变量分量的 Splitting"| AVA["内嵌 SAT / SMT 引擎"]
    GC -->|"推导出空子句"| THM["SZS status Theorem（执行健全性检查！模块 04）"]
    GC -->|"已饱和 / Mace4"| SAT["有限反例（模型大小 |D| >= 2）"]
```

---

## 主题索引

| # | 文档 | 核心技术焦点 | 对验证的直接影响 |
| :--- | :--- | :--- | :--- |
| **01** | [子句化与反驳饱和证明](./01-clausification-and-refutation.md) | NNF $\to$ *miniscoping* $\to$ Skolem $\to$ PNF $\to$ CNF 流水线、Herbrand 域与基、基于 MGU 的提升（*lifting*）、饱和与冗余消除 | 理解为何否定猜想并搜寻 $\square$ 能够避免穷举无穷模型 |
| **02** | [有序归结与叠加演算（Superposition）](./02-ordered-resolution-and-superposition.md) | 简化序（**KBO**、**LPO**）、极大文字、左/右叠加规则、因子化（Factorization）、*Demodulation* 与 *Subsumption* | 消除代数证明中显式等词与同余公理带来的组合爆炸 |
| **03** | [Given Clause 算法、Vampire（AVATAR/ALASCA）与 E Prover](./03-given-clause-vampire-e-prover.md) | *Active*/*Passive* 演化、公平性（权重 vs. 年龄）、Otter 对比 Discount 循环、**AVATAR**、**ALASCA** 与归纳、E Prover、Prover9/Mace4 | 驾驭 CASC 顶尖 ATP，理解它们如何结合叠加演算、SAT/SMT 与算术 |
| **04** | [TPTP 格式与公理一致性健全性检查](./04-tptp-and-axiom-sanity-checks.md) | `cnf`/`fof`/`tff` 语法、SZS 本体、爆炸原理（*Ex Falso Quodlibet*）、域坍缩（$|D|=1$）与 **Mace4** / `casc_sat` | 确保证明成功不是源自相互矛盾的公理或退化模型 |

---

## 周学习计划（第 7–8 周）

* **第 7 周 — 子句化、叠加演算与首批 TPTP 定理（模块 01、02、03）：**
  * *理论（4–5 小时）：* 手工执行包含 Skolem 化的完整子句化流程，计算 **KBO** 与 **LPO** 的权重与优先级，追踪叠加演算步骤及 *Given Clause* 循环 [17, 19]。
  * *实践（5–6 小时）：* 安装 **Vampire**、**E Prover** 与 **Prover9 / Mace4** [5]。用 TPTP `fof` 编写经典问题（群论公理：单位元与逆元的唯一性及 $(a \cdot b)^{-1} = b^{-1} \cdot a^{-1}$；偏序集与格）。
  * *调试（2–3 小时）：* 检视推导日志（Vampire 中用 `--proof tptp`；E Prover 中用 `--tstp-format`），定位其中的 Skolem 化、叠加与解调步骤 [17, 19]。
* **第 8 周 — AVATAR/ALASCA、TFF 与健全性检查（模块 03、04）：**
  * *理论（4–5 小时）：* 学习 **AVATAR** 拆分、面向带量词算术的 **ALASCA**，以及公理化中的常见陷阱（*Ex Falso Quodlibet* 与域坍缩）[6, 17, 31]。
  * *实践（5–6 小时）：* 在 Vampire 中使用 `tff` 对带类型和算术的问题建模，对比 `-av on` 与 `-av off` [6]；编码自定义领域（RBAC / 业务规则）并运行完整的 4 项健全性检查套件 [31]。
  * *调试（2–3 小时）：* 使用 **Mace4** 与 `vampire --mode casc_sat` 构造非平凡有限模型（$|D| \ge 2$），并调试人为注入的公理缺陷 [5, 31]。

---

## 学习交付物检查清单

- [ ] **纸上子句化与叠加演算：** 分步转换为带正确 Skolem 化的 CNF，并手工追踪受 KBO/LPO 定向的叠加推导。
- [ ] **经验证的 TPTP 证明：** 在 Vampire 与 E Prover 上均返回 `% SZS status Theorem` 的 `.p` 文件（群论与格论）。
- [ ] **AVATAR / 策略对比实验：** 记录 Vampire 在 `-av on` 对比 `-av off` 以及 `discount` 对比 `otter` 模式下的耗时与生成子句数。
- [ ] **公理健全性检查报告：** 对自定义公理集运行全部 4 项检查（`$false` 猜想、荒谬断言、Mace4 / `casc_sat` 构造 $|D| \ge 2$ 模型，以及真实定理证明）。

---

## 导航

* **返回上层：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)
* **上一关卡：** [← 关卡 03：SAT 与 SMT 求解器](../stage-03/README.md)
* **开始阅读：** [01 — 子句化与反驳饱和证明](./01-clausification-and-refutation.md)
* **下一关卡：** [关卡 05：演绎式程序验证（*Auto-Active*） →](../stage-05/README.md)

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[18]** Automated Reasoning - Stanford Encyclopedia of Philosophy ([Artigo](https://plato.stanford.edu/archives/fall2016/entries/reasoning-automated/))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[28]** Experiments with Strategy Learning for E Prover ([PDF](https://lat.inf.tu-dresden.de/tcs-auth/proceedings/IJCAR12/proceedings/107512.pdf))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notas](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
