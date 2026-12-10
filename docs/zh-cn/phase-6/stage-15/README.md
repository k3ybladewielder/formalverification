# 关卡 15：反应式综合（LTL、GR(1) 与 Strix）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md) | [32 周执行计划](../../schedule.md)

---

## 为何本关卡至关重要

截至关卡 14，我们所有的工作都遵循形式化验证的经典流程：工程师先编写好程序或状态模型，然后再调用验证器来回答*“我写好的这段代码是否满足规约？”* [1, 4]。而在**形式化综合（Formal Synthesis）**（第 29–32 周）中，我们将这一问题彻底反转 [7, 40]：我们只需提供期望行为的**数学规约**，让综合器**自动生成按构造保证正确（*correct-by-construction*）**的控制器或电路。

**关卡 15（第 29–30 周）**专注于**开放反应式系统（Open Reactive Systems）**的综合——即与外部不可控世界持续交互的系统（如总线仲裁器、通信协议、嵌入式控制器与机器人）[40]。与测试或模型检测已有代码不同，我们将问题建模为对抗性的**环境（Environment）**与**系统（System）**之间的**双方无穷博弈（Two-Player Infinite Game）** [40]。为绕开通用 LTL 综合的理论复杂度壁垒（**2EXPTIME 完全** [40, 57]），我们掌握现代工程中的两条互补路径：在 **Spectra** 中以 $O(mn|S|^2)$ 求解可处理片段 **GR(1)** [40, 55, 56]，以及在 **Strix（Owl）** 中使用即时（*on-the-fly*）求解器进行通用 LTL 综合，并进一步延伸至支持无穷数据域的模理论综合 **TSL** [5, 57, 58, 63]。

| 范式 | 核心问题 | 主要输入 | 主要输出 |
| :--- | :--- | :--- | :--- |
| **验证（关卡 1–14）** | *“我写的这个程序满足规约吗？”* | 代码/模型 $M$ + 规约 $\varphi$ | 证明（`OK`）或缺陷反例 |
| **反应式综合（关卡 15）** | *“请生成一个按构造满足规约的控制器！”* [40] | 仅规约 $\varphi$（$\mathcal{X} \uplus \mathcal{Y}$） | Mealy/Moore 状态机或反策略 [40] |

---

## 先修知识与符号速查表

在开始以下模块前，请确保回顾线性时序逻辑（**LTL**，关卡 7：算子 $\Box$、$\Diamond$、$X$、$U$）以及有限状态机的基本概念。下表总结了整个关卡 15 中将逐步使用的核心符号：

| 符号 / 术语 | 通俗读法 | 在反应式综合中的作用 |
| :--- | :--- | :--- |
| $\mathcal{X} \uplus \mathcal{Y}$ | 不相交的输入（$\mathcal{X}$）与输出（$\mathcal{Y}$） | $\mathcal{X}$ 由环境控制；$\mathcal{Y}$ 由系统控制 [40] |
| $\Box p$ / `G p` | “总是 $p$”（*Globally*） | 在所有时间步 $t \ge 0$ 均成立的安全性不变式 |
| $\Diamond p$ / `F p` | “在未来某一步，$p$”（*Eventually*） | 活性进展或必须在未来至少发生一次的目标 |
| $X\, p$ / `next(p)` | “在下一周期，$p$”（*NeXt*） | 关联当前状态 $t$ 与紧邻的下一状态 $t+1$ |
| $\Box\Diamond p$ / `G(F p)` | “无穷多次 $p$” | 公平性 / 循环活性（*liveness*）条件：$p$ 永不停止发生 |
| $\Diamond\Box p$ / `F(G p)` | “从某一点开始，永远 $p$” | 最终稳定（超出纯 GR(1) 片段）[57] |
| $\varphi^E \rightarrow \varphi^S$ | “若环境满足 $\varphi^E$，则系统保证 $\varphi^S$” | GR(1) 片段中的 *assume-guarantee*（假设-保证）契约 [40, 55] |
| $\mu Z.\, F(Z)$ / $\nu Z.\, F(Z)$ | 最小（$\mu$）与最大（$\nu$）不动点 | $\mu$ 计算有限步可达性；$\nu$ 计算无穷不变性 [40] |
| $\text{Attr}_i(T)$ | 玩家 $i$ 朝向目标 $T$ 的吸引子集合 | 玩家 $i$ 能对抗对手并强行到达 $T$ 的状态集合 [57] |

```mermaid
flowchart LR
    Spec["反应式规约（LTL 或 GR(1)）"] --> Split{"逻辑片段"}
    Split -->|"GR(1): phi_E -> phi_S"| Spectra["Spectra（mu-演算不动点计算）"]
    Split -->|"通用 LTL（TLSF / LTL）"| Owl["Strix + Owl（公式分解 + DPA）"]
    Spectra -->|"O(mn|S|^2) 符号求解"| Check1{"是否可实现？"}
    Owl -->|"即时（On-the-Fly）奇偶博弈"| Check2{"是否可实现？"}
    Check1 -->|"是"| Mealy["按构造保证正确的 Mealy / Moore 控制器"]
    Check2 -->|"是"| Mealy
    Check1 -->|"否"| Counter["环境反策略 / 不可实现核心"]
    Check2 -->|"否"| Counter
    TSL["TSL（模理论综合）"] -.->|"时序控制 + 无穷数据域"| Owl
```

---

## 主题索引

| # | 文档 | 理论与算法重点 | 工程实践与工具链影响 |
| :--- | :--- | :--- | :--- |
| **01** | [双方无穷博弈与可实现性](./01-reactive-games-and-realizability.md) | 验证与综合对比、开放与封闭系统、博弈竞技场、吸引子、**可实现性**与可满足性、Mealy/Moore | 在编写任何代码之前，通过环境反策略检测需求中的逻辑矛盾 [40] |
| **02** | [通用 LTL 综合复杂度（2EXPTIME）与奇偶博弈](./02-ltl-synthesis-complexity-and-parity-games.md) | NBA 为何在博弈中失效、DBA 与 DPA、Safra/Piterman 确定化、**2EXPTIME 完全**、奇偶性与 Zielonka | 理解催生多项式片段（GR(1)）与即时（*on-the-fly*）求解引擎的算法壁垒 [8, 40, 57] |
| **03** | [GR(1) 片段、$\mu$-演算与 Spectra 规约实战](./03-gr1-synthesis-and-spectra.md) | *Assume-guarantee* 结构（$\varphi^E \rightarrow \varphi^S$）、$O(mn|S|^2)$ 下的不动点（$\mu/\nu$）、Dwyer 等人的规约模式 | `.spectra` 规约综合与不可实现性调试（`spectra-tutorial`）[8, 40, 53, 55, 56] |
| **04** | [现代通用 LTL 综合：Strix（Owl）与 TSL](./04-strix-owl-and-tsl.md) | LTL 分解、经由 **Owl** 的翻译、并发与即时奇偶博弈、TLSF/AIGER 格式及 **TSL** | 使用 **Strix**（SYNTCOMP 冠军）求解超出 GR(1) 的通用 LTL 综合及带数据综合 [5, 57, 58, 63] |

---

## 双周学习计划（第 29 与第 30 周）

* **第 29 周 —— 博弈基础与 Spectra 中的 GR(1) 综合：**
  * 深入阅读模块 **01** 与 **03**，手工练习在双方博弈竞技场中计算吸引子，并严格区分可满足性与可实现性 [40]。
  * 学习 `spectra-tutorial` 仓库中的示例 [56]，编写一份完整的 `.spectra` 规约（如 2–3 客户端仲裁器或交通灯/电梯控制器），并故意制造冲突以检查 *unrealizable core*（不可实现核心）[56]。
* **第 30 周 —— LTL 复杂度、奇偶博弈与 Strix/TSL：**
  * 阅读模块 **02** 与 **04**，手工推演一个小型奇偶博弈，并理解 $\text{LTL} \to \text{NBA} \to \text{DPA}$ 的转换过程 [57]。
  * 在包含稳定性质（`F(G(...))`）的公式及 `.tlsf` 文件上运行 **Strix**，导出并检查生成的 `--dot` 与 AIGER（`.aag`）变换器 [57, 58]。

---

## 交付检查清单

- [ ] 书面区分**可满足性（Satisfiability）**与**可实现性（Realizability）**，并给出因果性反例（如 $\Box(\text{ack} \leftrightarrow X\,\text{req})$）。
- [ ] 通过计算吸引子 $\text{Attr}_1(T)$ 手工求解一个小型奇偶博弈或安全性博弈。
- [ ] 综合出一个可工作的 `.spectra` 控制器（如带 `asm` 与 `gar` 的公平仲裁器），并记录通过不可实现核心诊断修复**不可实现**用例的过程 [56]。
- [ ] 使用 **Strix**（`--tlsf` 或 `-f`）综合一条超出 GR(1) 范围的 LTL 规约（包含 `F(G(...))` 或自由嵌套），生成并以可视化方式验证 `.dot`/`.aag` 中的 Mealy 变换器 [57, 58]。

---

## 稳步攻克本关卡的建议

1. **切勿混淆可满足性与可实现性：** 始终自问：*“系统现在响应时是否需要预知环境未来的输入？”* 若需要，则即使存在某条合作的轨迹，该规约也是不可实现的 [40]。
2. **在 Spectra 中审慎编写假设（`asm`）：** 过强的假设会让系统通过迫使环境违背自身规则而“空虚地获胜（*vacuously*）” [40, 56]。
3. **务必检查提取出的状态机：** 在 Strix 中生成 `.dot` 或 `.aag` 文件后，手工模拟 3–4 个输入/输出周期，确认 Mealy 语义符合你的工程意图 [57, 58]。
4. **为问题选择合适的求解引擎：** 当规约能纳入 $\varphi^E \rightarrow \varphi^S$ 时优先用 **Spectra**（在 BDD 上有巨大规模优势且支持 *unrealizable core* 诊断）；需要 $\Diamond\Box$ 或自由 LTL 嵌套时则使用 **Strix** [40, 57]。

### 与下一关卡的衔接
完成关卡 15 后，你已掌握基于布尔状态综合无穷控制器的方法。在[关卡 16](../stage-16/README.md)中，我们将综合技术应用于生成整数与位向量上的**函数代码与循环不变式**（**SyGuS**、**cvc5** 与 **Rosette**），并在 **Capstone 最终综合项目**中汇集全课程五大领域。

---

## 导航

* **上级：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md) | [32 周执行计划](../../schedule.md)
* **开始阅读：** [01 — 双方无穷博弈与可实现性](./01-reactive-games-and-realizability.md)
* **上一关卡：** [← 关卡 14：翻译验证与经验证编译器](../../phase-5/stage-14/README.md)
* **下一关卡：** [关卡 16：程序综合（SyGuS）与最终综合项目 →](../stage-16/README.md)
