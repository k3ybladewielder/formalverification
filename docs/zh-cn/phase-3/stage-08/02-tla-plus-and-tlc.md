# 02 — TLA+ 时序行动逻辑与 TLC 验证器

[返回关卡 08 目录](./README.md) | [上一节：01 — 显式状态搜索与偏序约简（POR）](./01-explicit-search-and-partial-order-reduction.md) | [下一节：03 — 工业案例剖析：AWS 分布式系统实战](./03-aws-distributed-systems-case-study.md)

---

当我们设计一个分布式算法——例如跨服务器数据复制、选主或跨多数据库事务——若直接用 Java、Go 或 C++ 编写协议，会把算法核心的数学逻辑淹没在成千上万行 *socket*、JSON、线程与超时代码中。一旦存在微妙的设计缺陷（比如节点重启后读到了崩溃前的延迟消息），错误就会深埋在代码里，直到上线生产环境才爆发。

由 Leslie Lamport 创建的 **TLA+**（*Temporal Logic of Actions*，时序行动逻辑）通过将**算法的数学设计**与其实现彻底分离来解决这一难题 [5]。你不再与指针和命令式队列纠缠，而是直接针对数学集合与函数写出简洁的公式——随后显式验证器 **TLC** 会穷举有限实例下的所有可能执行，一旦有任何不变式或进展承诺失效，立即输出一条逐步状态轨迹 [5]。

---

## 核心概念与术语

### 1. 从零理解 TLA+ 的记号与语义
* **变量（`VARIABLES x, y`）：** 构成系统状态的变量名。由于 TLA+ 基于集合论（ZFC）且**没有静态类型**（如果你不加约束，同一个变量这一步可以存整数、下一步可以存集合），我们总是要编写一个名为 `TypeOK` 的类型不变式 [5]。
* **不带撇变量（`x`）与带撇变量（`x'`）：** 在描述迁移的公式（称为**动作 Action**）中，`x` 表示**“`x` 在当前状态的值”**，而 `x'`（*x prime*）表示**“`x` 在下一状态的值”** [5]。
  * *`x' = x + 1` 的自然语言读法：* **“下一步 `x` 的新值等于当前 `x` 的值加 1。”**（切记：这是一条数学等式 `=`，而*不是*命令式赋值语句！）
* **`UNCHANGED <<v1, v2>>`：** 精确等价于 `v1' = v1 /\ v2' = v2`。在 TLA+ 中，如果一个动作没有说明 `v2'` 怎么变，逻辑上允许 `v2'` 变成*宇宙中的任何值*（一头大象或 `-999`）！因此每条动作都必须用 `UNCHANGED` 显式锁定未被修改的变量 [5]。
* **TLA+ 中的逻辑与集合运算符：**
  * `/\` 表示**且**（$\land$）；`\/` 表示**或**（$\lor$）；`~` 表示**非**（$\neg$）。
  * `\A r \in RM : P(r)` 读作**“对集合 `RM` 中的所有 `r`，`P(r)` 成立”**（$\forall$）。
  * `\E r \in RM : P(r)` 读作**“在 `RM` 中存在至少一个 `r`，使得 `P(r)` 成立”**（$\exists$）。
  * `[r \in RM |-> "working"]` 定义了一个将 `RM` 中每个键 `r` 映射到 `"working"` 的**函数/字典**。
  * `[rmState EXCEPT ![r] = "prepared"]` 表示**“一个与 `rmState` 完全相同的新函数，唯独键 `r` 处的值改为 `"prepared"`”** [5]。
* **空转步（*Stuttering Step*）与 `[Next]_vars`：** 表达式 `[Next]_vars` 定义为 `Next \/ (vars' = vars)`，即：*“要么发生 `Next` 中的一条合法动作，要么所有变量保持静止（`vars' = vars`）”* [5]。允许系统走出“什么都不做”的步子起初看似奇怪，但这正是将 50 行抽象规约与 500 行详尽实现进行比对（**精化 Refinement**）的关键所在：实现层中的内部步骤在抽象层看来就是 *stuttering* 步！
* **规范形式（`Spec`）：** 每个 TLA+ 规约都遵循这一标准配方：
  $$\text{Spec} \triangleq \text{Init} \land \Box[\text{Next}]_{\text{vars}} \land \text{Fairness}$$
  *自然语言读法：* **“系统从满足 `Init` 的状态起步，并且在所有未来步骤（$\Box$）中要么执行 `Next` 要么保持静止（`vars' = vars`），同时遵守公平性约束 `Fairness`。”** [5]

### 2. 在 TLC 中进行验证
* **`INVARIANT`：** 状态谓词（不含 `'`），必须在**所有**可达状态中均成立（$\Box I$）——用于检查 *safety* 与 `TypeOK` [5]。
* **`PROPERTY`：** 完整的时序公式（如 `<>P`“最终成立 `P`”，或 `P ~> Q`“每当 `P` 成立，最终必然 `Q`”），或是用于证明**精化**的另一个 TLA+ 规约 [5]。

---

## 1. 完整逐行注释示例：两阶段提交（*Two-Phase Commit*, 2PC）

**两阶段提交（2PC）**协议通过一个协调者（*Transaction Manager*, `TM`）协调多个数据库（*Resource Managers*, `RM`），确保分布式事务要么在**所有**数据库上都**提交（`committed`）**，要么在**所有**数据库上都**中止（`aborted`）**——绝不允许一半提交、一半中止！

```tla
---------------------------- MODULE TwoPhase ----------------------------
EXTENDS Integers, FiniteSets   \* Importa aritmética inteira e conjuntos finitos

CONSTANT RM                    \* Conjunto de nós, ex: {r1, r2, r3} (definido no .cfg)
VARIABLES rmState, tmState, tmPrepared, msgs

vars == <<rmState, tmState, tmPrepared, msgs>>   \* Tupla com todas as variáveis

\* Conjunto de todas as mensagens possíveis que podem circular na rede
Message ==
    [type : {"Prepared"}, rm : RM] \cup [type : {"Commit", "Abort"}]

\* Invariante de Tipos: garante que nenhuma variável recebe lixo
TypeOK ==
    /\ rmState \in [RM -> {"working", "prepared", "committed", "aborted"}]
    /\ tmState \in {"init", "done"}
    /\ tmPrepared \subseteq RM
    /\ msgs \subseteq Message

\* Estado Inicial: todos os RMs trabalhando, TM no início, rede vazia
Init ==
    /\ rmState = [r \in RM |-> "working"]
    /\ tmState = "init"
    /\ tmPrepared = {}
    /\ msgs = {}

\* Ação 1: TM recebe voto "Prepared" de um nó r e regista r em tmPrepared
TMRcvPrepared(r) ==
    /\ tmState = "init"                              \* Pré-condição: TM ainda não decidiu
    /\ [type |-> "Prepared", rm |-> r] \in msgs      \* Mensagem já chegou à rede
    /\ tmPrepared' = tmPrepared \cup {r}             \* Adiciona r ao conjunto de preparados
    /\ UNCHANGED <<rmState, tmState, msgs>>          \* Outras variáveis não mudam

\* Ação 2: TM decide confirmar (só quando TODOS os RMs em RM prepararam!)
TMCommit ==
    /\ tmState = "init"
    /\ tmPrepared = RM                               \* GUARDA CRÍTICA: todos votaram sim
    /\ tmState' = "done"
    /\ msgs' = msgs \cup {[type |-> "Commit"]}       \* Difunde "Commit" na rede
    /\ UNCHANGED <<rmState, tmPrepared>>

\* Ação 3: TM pode abortar a qualquer momento antes de decidir
TMAbort ==
    /\ tmState = "init"
    /\ tmState' = "done"
    /\ msgs' = msgs \cup {[type |-> "Abort"]}        \* Difunde "Abort" na rede
    /\ UNCHANGED <<rmState, tmPrepared>>

\* Ação 4: RM r prepara localmente e envia mensagem "Prepared"
RMPrepare(r) ==
    /\ rmState[r] = "working"
    /\ rmState' = [rmState EXCEPT ![r] = "prepared"]
    /\ msgs' = msgs \cup {[type |-> "Prepared", rm |-> r]}
    /\ UNCHANGED <<tmState, tmPrepared>>

\* Ação 5: RM r decide abortar espontaneamente ANTES de preparar
RMChooseToAbort(r) ==
    /\ rmState[r] = "working"
    /\ rmState' = [rmState EXCEPT ![r] = "aborted"]
    /\ UNCHANGED <<tmState, tmPrepared, msgs>>

\* Ação 6 e 7: RM r recebe decisão final da rede ("Commit" ou "Abort")
RMRcvCommitMsg(r) ==
    /\ [type |-> "Commit"] \in msgs
    /\ rmState' = [rmState EXCEPT ![r] = "committed"]
    /\ UNCHANGED <<tmState, tmPrepared, msgs>>

RMRcvAbortMsg(r) ==
    /\ [type |-> "Abort"] \in msgs
    /\ rmState' = [rmState EXCEPT ![r] = "aborted"]
    /\ UNCHANGED <<tmState, tmPrepared, msgs>>

\* Passo de transição geral: ou TM age, ou algum RM age
Next ==
    \/ TMCommit \/ TMAbort
    \/ \E r \in RM :
        TMRcvPrepared(r) \/ RMPrepare(r) \/ RMChooseToAbort(r)
        \/ RMRcvCommitMsg(r) \/ RMRcvAbortMsg(r)

\* INCONSCIÊNCIA ZERO: Nunca um RM está committed e outro aborted!
Consistent ==
    \A r1, r2 \in RM :
        ~(rmState[r1] = "committed" /\ rmState[r2] = "aborted")

\* Justiça Fraca nas ações de progresso (necessária para liveness, não para Consistent)
Fairness ==
    /\ WF_vars(TMCommit)
    /\ \A r \in RM : WF_vars(TMRcvPrepared(r)) /\ WF_vars(RMRcvCommitMsg(r))

Spec == Init /\ [][Next]_vars /\ Fairness
=========================================================================
```

注意上述代码中一个极其精妙的建模技巧：在 TLA+ 里，网络 `msgs` 被建模为一个**只增不减的数学集合**。由于集合本身无序且无界，仅用 `msgs' = msgs \cup {m}` 和 `m \in msgs` 就能用 3 行数学公式**自动涵盖**消息乱序、任意延迟以及重复投递！

---

## 2. 配置 TLC 并解读真实反例输出

**TLC** 验证器需要为 `CONSTANT RM` 提供具体的有限值，这在配置文件 `TwoPhase.cfg` 中指定：

```text
SPECIFICATION Spec
CONSTANTS
    RM = {r1, r2}
INVARIANT
    TypeOK
    Consistent
```

### 2.1 注入缺陷并解读 TLC 错误轨迹
假设一位粗心的工程师在 `TMCommit` 中漏掉了守卫条件 `tmPrepared = RM`（或者修改 `RMChooseToAbort` 允许在 `rmState[r] = "prepared"` 时中止）。运行 `tlc2.TLC -deadlock TwoPhase.tla` 后，TLC 执行 BFS 并打印出**通往缺陷的最短精确状态序列**：

```text
Error: Invariant Consistent is violated.
Error: The behavior up to this point is:
State 1: <Initial predicate>
/\ rmState = (r1 :> "working" @@ r2 :> "working")
/\ tmState = "init"
/\ tmPrepared = {}
/\ msgs = {}

State 2: <RMPrepare(r1) line 43, col 5 to line 46, col 42 of module TwoPhase>
/\ rmState = (r1 :> "prepared" @@ r2 :> "working")
/\ tmState = "init"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1]}

State 3: <RMChooseToAbort(r2) line 49, col 5 to line 51, col 48 of module TwoPhase>
/\ rmState = (r1 :> "prepared" @@ r2 :> "aborted")
/\ tmState = "init"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1]}

State 4: <TMCommit line 35, col 5 to line 39, col 40 of module TwoPhase>
/\ rmState = (r1 :> "prepared" @@ r2 :> "aborted")
/\ tmState = "done"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1], [type |-> "Commit"]}

State 5: <RMRcvCommitMsg(r1) line 54, col 5 to line 56, col 48 of module TwoPhase>
/\ rmState = (r1 :> "committed" @@ r2 :> "aborted")
/\ tmState = "done"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1], [type |-> "Commit"]}
```

**如何解读这份输出：**
1. **`State 1`（`Init`）：** `r1` 与 `r2` 均处于 `"working"`。
2. **`State 2`（`RMPrepare(r1)`）：** `r1` 完成准备并发送 `"Prepared"`。
3. **`State 3`（`RMChooseToAbort(r2)`）：** `r2` 在仍处于 `"working"` 时单方面决定中止。
4. **`State 4`（缺失守卫的 `TMCommit`！）：** 协调者未能检查 `tmPrepared = RM`，在 `r2` 从未准备的情况下广播了 `"Commit"`！
5. **`State 5`（`RMRcvCommitMsg(r1)`）：** `r1` 变为 `"committed"` 而 `r2` 已经是 `"aborted"`，在 5 步之内违反了 `Consistent`！

恢复 `TMCommit` 中的 `tmPrepared = RM`（并使用 `-deadlock`，因为当所有节点均进入 `"committed"`/`"aborted"` 时事务已合法终止）后，TLC 会探索 `RM = {r1, r2, r3}` 的全部可达状态并报告：`Model checking completed. No error has been found.`

---

## 3. PlusCal 与精化（Refinement）验证

* **PlusCal：** 对于涉及共享内存与执行指针（`while`、`await`、`process`）的算法，在纯 TLA+ 中手动维护 `pc` 控制流略显繁琐。**PlusCal** 提供了类似命令式代码的语法，其转译器会自动将其编译为纯 TLA+ 的 `Init` 与 `Next` [5]。
* **精化验证（`INSTANCE`）：** 如果你有一份简洁的原子事务抽象规约（`TCommit.tla`，其中所有节点在无网络、无协调者的单步中同时变更状态），你可以在 `TwoPhase.tla` 中添加 `TC == INSTANCE TCommit` 并让 TLC 检查 `PROPERTY TC!Spec`。TLC 就会证明：带消息传递的 2PC 所产生的**每一条**轨迹，都是 `TCommit` 的一个合法行为 [5]！

---

## 4. 关键陷阱

1. **在动作中遗漏 `UNCHANGED`：** 动作中漏写的任何变量都会被逻辑允许取任意值，从而引发 TLC 报错（`Successor state is not completely specified`）或荒谬的行为。
2. **可终止协议触发 `Deadlock reached` 误报：** 默认情况下 TLC 假设系统应当永不停止。当一笔 2PC 事务合法结束时，已无任何使能动作，TLC 会报告死锁。请在确认停止符合预期后使用 `-deadlock`，或者显式添加终止动作 `Terminating == (\A r \in RM : rmState[r] \in {"committed", "aborted"}) /\ UNCHANGED vars`！
3. **写成 `WF_vars(Next)` 而非 `WF_vars(Action)`：** 对整个析取式 `Next` 施加弱公平性仅要求*任意*某个动作发生，这将允许某个节点空转而另一个节点饥饿。务必针对单个具体动作施加 `WF`/`SF` [5, 38]。
4. **省略 `TypeOK`：** 若未将 `TypeOK` 列入 `INVARIANT`，像 `"commited"`（少了一个 `t`）这样的拼写错误在无静态类型的 TLA+ 中不会报错，反而可能让不变式悄无声息地通过！

---

## 5. 实验指导（第 15 周 — 第二部分）

基于第 15 周实验安排 [5]：

1. **搭建 TLA+ 环境：**
   * 安装 VS Code 官方 **TLA+** 扩展（或 TLA+ Toolbox）以及 Java JDK 11+。
2. **`TwoPhase.tla` 验证与缺陷注入：**
   * 创建 `TwoPhase.tla` 与 `TwoPhase.cfg`（设 `RM = {r1, r2, r3}`）。
   * 首先**不带** `-deadlock` 运行 TLC，观察事务完成时触发的告警；随后加上 `Terminating` 动作（或 `-deadlock`）并确认 `0 errors`。
   * **实验 1（Safety）：** 从 `TMCommit` 中移除 `tmPrepared = RM`，逐状态阅读 TLC 打印的反例轨迹。
   * **实验 2（Liveness）：** 添加性质 `AllCommitIfNoAbort == (\A r \in RM : rmState[r] # "aborted") ~> (\A r \in RM : rmState[r] = "committed")`，对比开启与关闭 `Fairness` 模块时的验证结果。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub（涵盖 TLA+、TLC 及 Leslie Lamport 著作 *Specifying Systems* 相关资料）。
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press（第 3 章：*Fairness*）。

---

## 导航

* **顶部：** [返回关卡 08 目录](./README.md)
* **上一节：** [01 — 显式状态搜索与偏序约简（POR）](./01-explicit-search-and-partial-order-reduction.md)
* **下一节：** [03 — 工业案例剖析：AWS 分布式系统实战](./03-aws-distributed-systems-case-study.md)
