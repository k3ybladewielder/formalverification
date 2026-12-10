# 关卡 08：显式状态模型检测（TLA+ 与 SPIN）

[返回课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)

---

## 为什么本关卡至关重要

在关卡 07 中，我们学会了在纸上将系统建模为迁移系统，并使用 Büchi 自动机验证 LTL 性质。然而，对于包含 10,000 甚至 10,000,000 个状态的真实系统，手工演算绝无可能。我们需要能够在内存中自动构建状态图并在数秒内发现缺陷的自动化工具。

这正是**显式状态模型检测（Explicit-State Model Checking）**的使命：验证器将每个已到达的状态单独存入哈希表，并通过广度优先搜索（**BFS**）或深度优先搜索（**DFS**）遍历迁移关系 [1, 13, 38]。为了防止并发进程用数百万种冗余执行顺序耗尽内存，这些工具结合了**偏序约简（POR）**、**对称性约简**以及 *bitstate hashing* [1, 13, 38]。

**关卡 08（第 15–16 周）**将把软件与协议工程领域最具影响力的两款显式验证工具交到你手中：由 Leslie Lamport 创建、曾在 **AWS** 的 DynamoDB 与 S3 中捕获 35 步关键缺陷的数学规约语言 **TLA+ / TLC** [5]；以及贝尔实验室的经典验证器 **SPIN / Promela**，它能将并发模型编译为高度优化的 C 代码，并通过 `spin -t -p` 逐步调试故障 [1, 38]。

---

## 先修知识与符号速查表

本关卡仅要求掌握关卡 07 中的迁移系统（$TS$）、*safety*/*liveness*、公平性（WF/SF）及 LTL 知识。新符号对照如下：

| 符号 / 术语 | 名称 | 中文读法 | 工程含义 |
| :--- | :--- | :--- | :--- |
| $\text{ample}(s)$ | *Ample set*（充分集） | “状态 $s$ 处充分的动作子集” | POR 选取用来替代展开全部 $\text{enabled}(s)$ 的动作集 [38] |
| $\text{LTL}_{\setminus \bigcirc}$ | 不含 *Next* 算子的 LTL | “不计较单步数目的 LTL” | POR 所保持的 *stuttering* 不变片段 [38] |
| $x$ 与 $x'$ | 当前变量与 *prime* 变量 | “当前的 $x$ 与下一状态的 $x'$” | TLA+ 中关联动作执行前后状态的记号 [5] |
| `[Next]_vars` | 动作或空转（stuttering） | “要么发生 `Next`，要么 `vars` 不变” | 在 TLA+ 中允许 *stuttering* 步（`vars' = vars`）[5] |
| `UNCHANGED <<v1, v2>>` | 未改变变量 | “`v1' = v1` 且 `v2' = v2`” | 防止未提及的变量在 TLA+ 中任意变化 [5] |
| `WF_vars(A)` / `SF_vars(A)` | TLA+ 中的公平性 | “对动作 `A` 的弱公平性 / 强公平性” | 按照关卡 07 定义的 WF/SF 保证动作 `A` 推进 [5, 38] |
| `proctype` / `chan` | Promela 进程与信道 | “进程定义 / FIFO 队列” | SPIN 中用于建模线程与消息传递的原语 [1] |
| `never claim` | 永不声明 | “SPIN 中 $\neg\varphi$ 对应的 Büchi 自动机” | 由 `ltl` 公式自动生成的 Promela 代码 [1, 38] |

---

## 本关卡概念流程

```mermaid
flowchart LR
    ALG["01 — 显式搜索 (BFS / DFS) 与偏序约简 (Ample Sets, 对称性)"] -->|"支撑显式状态引擎"| TLA["02 — TLA+ 与 TLC 验证器 (Init ∧ □[Next]_vars ∧ Fairness)"]
    TLA -->|"云原生工业案例"| AWS["03 — AWS 工业案例剖析 (S3, DynamoDB, EBS, 分布式锁)"]
    ALG -->|"NDFS 引擎 + Never Claims"| SPIN["04 — SPIN、Promela 与调试 (spin -a, ./pan, spin -t -p)"]
```

---

## 专题索引

| # | 文档 | 理论与算法重点 | 对模型检测的影响 |
| :--- | :--- | :--- | :--- |
| **01** | [显式状态搜索与偏序约简（POR）](./01-explicit-search-and-partial-order-reduction.md) | BFS vs. DFS、*on-the-fly* 按需搜索、POR 逐步消除 $2^n$ 交错、Peled 条件 C0–C3、对称性约简与 *Bitstate Hashing* | 防止独立动作组合导致状态空间呈指数级爆炸 [1, 13, 38] |
| **02** | [TLA+ 时序行动逻辑与 TLC 验证器](./02-tla-plus-and-tlc.md) | 变量 $x/x'$、`UNCHANGED`、`EXCEPT`、`TwoPhase.tla` 逐行解析、真实 TLC 反例输出、`WF`/`SF` 与精化验证 | 在编写实现代码之前即可完成分布式算法的设计与排错 [5] |
| **03** | [工业案例剖析：AWS 分布式系统实战](./03-aws-distributed-systems-case-study.md) | Newcombe 等人（2015）实战经验：DynamoDB（35 步缺陷）、S3、EBS、分布式锁、*Small Scope Hypothesis* 与模型–代码鸿沟 | 展现形式化建模在云基础设施工程中的实际回报 [5] |
| **04** | [SPIN、Promela 与反例调试](./04-spin-promela-and-debugging.md) | `proctype`、`[0]` 与 `[N]` 信道、`atomic`/`d_step`、含注入缺陷的完整模型、`spin -a`、编译 `pan` 与解读 `spin -t -p` | 形成定位竞态条件、死锁与 LTL 违例的完整工程闭环 [1, 38] |

---

## 每周学习计划（第 15–16 周）

* **第 15 周 — 显式状态搜索、POR 与 TLA+ / TLC：**
  * 结合 AWS 论文（Newcombe et al., 2015）与 *Specifying Systems* 选读章节，学习模块 **01**、**02** 与 **03** [5, 13, 38]。
  * 手工演算偏序约简规模缩减（$2^n \to n+1$），并验证 C3 环路条件的反例情形。
  * 安装 VS Code 的 **TLA+** 扩展（或 TLA+ Toolbox）与 JDK 11+，编写 `TwoPhase.tla`，在 `TMCommit` 中注入缺陷，阅读 TLC 的错误轨迹，随后修复缺陷并加入 `WF_vars(...)`。
* **第 16 周 — SPIN、Promela 与协议调试：**
  * 结合 Baier & Katoen 第 8 章学习模块 **04** [1, 38]。
  * 安装 **SPIN** 与 `gcc`，用 Promela 实现 Peterson 算法或交替比特协议（*Alternating Bit Protocol*, ABP），执行 `spin -a`，编译 `pan.c` 并运行 `./pan -a -f`。
  * 依次注入竞态条件（`assert` 失败）、死锁（`invalid end state`）以及漏掉 `-f` 参数导致的 LTL *lasso*，利用 `spin -t -p -g -l` 逐条调试直至达成 `errors: 0`。

---

## 快速选型指南：何时使用 TLA+ vs. SPIN

| 对比维度 | TLA+ / TLC | SPIN / Promela |
| :--- | :--- | :--- |
| **最适用场景** | 分布式算法、共识协议、副本复制、集合与映射抽象 [5] | 点对点网络协议、FIFO 信道、驱动程序与类 C 风格的锁 [1] |
| **网络建模方式** | 数学集合（`msgs' = msgs \cup {m}`） | 显式强类型信道（`chan q = [N] of { ... }`） |
| **原生优化技术** | 对称性约简（`SYMMETRY`）、多线程 BFS | POR（*Ample Sets*）、NDFS、*Bitstate Hashing* [1, 38] |

---

## 交付物自检清单

完成本关卡后，请确认你已达成以下各项要求 [1, 5, 38]：

- [ ] 论证了 POR 如何在不遗漏 $\text{LTL}_{\setminus \bigcirc}$ 缺陷的前提下将独立动作的 $2^n$ 中间状态约简，并阐明 C3 规则对防止无穷循环遗漏的作用。
- [ ] 在 TLC 中建模并验证了一个 TLA+ 规约（在 `WF`/`SF` 下检查 `INVARIANT` 与 `PROPERTY`），并在注入缺陷后成功捕获至少一条真实反例。
- [ ] 总结了 AWS 案例（Newcombe et al., 2015）的工程教训，说明为何传统测试与代码审查难以发现长序列异步故障。
- [ ] 使用 SPIN 完成 Promela 模型的编译与运行（`spin -a` + `gcc` + `./pan -a -f`），读懂了 `spin -t -p -g -l` 输出（包括 `<<<<<START OF CYCLE>>>>>`），并最终达到 `errors: 0`。

---

## 导航

* **顶部：** [课程概览](../../README.md) | [完整教学大纲](../../syllabus.md)
* **上一关卡：** [← 关卡 07：迁移系统与时序逻辑](../stage-07/README.md)
* **开始阅读：** [01 — 显式状态搜索与偏序约简（POR）](./01-explicit-search-and-partial-order-reduction.md)
* **下一关卡：** [关卡 09：符号化模型检测（BDD 与 BMC） →](../stage-09/README.md)
