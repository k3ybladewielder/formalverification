# 04 — SPIN、Promela 与反例调试

[返回关卡 08 目录](./README.md) | [上一节：03 — 工业案例剖析：AWS 分布式系统实战](./03-aws-distributed-systems-case-study.md) | [下一关卡：关卡 09 →](../stage-09/README.md)

---

**TLA+** 擅长刻画以集合数学描述的分布式协议，而许多工程师更需要用接近 C 语言的命令式语法来建模**并发进程、驱动程序、消息队列以及点对点网络协议**。针对这一领域，贝尔实验室的 Gerard Holzmann 开发了 **SPIN**（*Simple Promela Interpreter*），该工具荣获了 ACM 软件系统奖 [1, 38]。

SPIN 所使用的建模语言名为 **Promela**（*Process Meta Language*）。与依赖操作系统调度器运气的普通 C 程序测试不同，SPIN 会将你的 Promela 模型**编译**为一个高度定制的 C 验证器（`pan.c`），自动应用**偏序约简（POR）**与 **NDFS**（关卡 07，模块 04），并在发现任何故障时保存一条可复现轨迹，供你使用 `spin -t -p` 逐指令调试 [1, 38]。

---

## 核心概念与术语

### 1. 从零掌握 Promela 语言原语
* **`proctype` 与 `active`：** `proctype Name() { ... }` 声明一个进程模板（类似于线程函数）。加上 `active` 或 `active [2] proctype ...` 会在启动时自动创建 1 个或 2 个实例；也可以在 `init { run Name(); }` 中动态启动 [1]。
* **`mtype` 与 `bit` / `byte`：** `mtype = { MSG, ACK };` 定义易读的符号常量（类似 C 中的 `enum`）。`bit` 仅存储 `0` 或 `1`；`byte` 存储 `0..255`（请务必保持变量值域紧凑，以免引爆状态空间！）。
* **信道（`chan`）：** 进程间的强类型通信队列：
  * **带容量为 $N$ 缓冲区的异步信道：** `chan q = [2] of { mtype, bit };`（发送 `q ! MSG, 0` 将消息入队，仅在队列已有 2 项时阻塞；接收 `q ? type, s` 从队首取出，仅在队列为空时阻塞）。
  * **同步 / 汇合（*Rendezvous*）信道（`[0]`）：** `chan q = [0] of { byte };` 没有缓冲区；发送方与接收方必须在**同一步**同时就绪（*handshaking*，关卡 07，模块 01）[1, 38]。
* **阻塞式守卫（Blocking Guards）：** 在 Promela 中，一条独立的布尔表达式（如 `(turn == 0);`）**不会**在为假时继续向下执行——它会**阻塞该进程**，直到 `turn == 0` 变为真！这省去了人为编写忙等待循环的麻烦。
* **非确定性分支（`if :: ... fi` 与 `do :: ... od`）：** 每个分支以 `:: guard -> statements` 开头。当**多个**守卫同时为真时，SPIN 会**探索所有可能分支**！在 `do ... od` 中循环无限重复，直到执行 `break` [1]。
* **`atomic { ... }` 与 `d_step { ... }`：** 在不让其他进程穿插其中的情况下执行一段语句块。（`atomic` 在内部语句阻塞时会让出控制权；`d_step` 要求代码完全确定且无阻塞，并将其合并为单一迁移以节省内存。）

### 2. SPIN 中的验证与调试
* **`assert(cond)`：** 局部不变式：若在任意交错调度下 `cond` 为假，SPIN 立即停止并写出 `.trail` 错误轨迹 [1]。
* **`invalid end state`：** SPIN 自动检测**死锁**的机制！任何没有停在右花括号 `}`（或以 `end:` 命名的标签）处的进程都处于非法终态——若所有进程在结束前全部卡死，SPIN 就会报告 `invalid end state` [1]。
* **`ltl name { ... }` / `never claim`：** 使用 `[]`（$\Box$）、`<>`（$\Diamond$）、`&&`、`||`、`!`、`->`、`U` 编写的 LTL 公式。运行 `spin -a` 时，SPIN 会自动把否定公式 $\neg\varphi$ 翻译为一段被称为 `never claim` 的 Promela Büchi 自动机代码 [1, 38]。

---

## 1. SPIN 完整工作流

```mermaid
flowchart LR
    PML["Promela 模型 + ltl (model.pml)"] -->|"1. spin -a model.pml"| PANC["生成 C 验证器 (pan.c + never claim)"]
    PANC -->|"2. gcc -O2 -o pan pan.c"| BIN["可执行文件 ./pan"]
    BIN -->|"3. ./pan -a -f"| RES{"发现错误?"}
    RES -->|"errors: 0"| OK["模型验证通过!"]
    RES -->|"assert / deadlock / LTL"| TRAIL["保存 model.pml.trail"]
    TRAIL -->|"4. spin -t -p -g -l model.pml"| DBG["逐步骤输出反例"]
```

`./pan` 验证器的核心运行参数：
* `-a`：启用基于 NDFS 的接受环搜索（用于检查 LTL 公式对应的 `never claims`）！*（若不加 `-a`，`pan` 会直接忽略 LTL！）*
* `-f`：在活跃进程间启用**弱公平性（*Weak Fairness*）**，防止调度器永远忽略已就绪的进程！
* `-i`：迭代搜索最短反例。

---

## 2. 逐步实战：注入缺陷的模型、`pan` 验证与 `spin -t -p` 调试

下面我们构建一个完整、自包含的 Promela 模型（`peterson_bug.pml`），模拟两个进程争抢临界区，**故意在 `P0` 中注入经典顺序错误**（在设置 `flag[0] = 1` **之前**先执行 `turn = 1`），并完整追踪工具的真实输出！

```promela
/* peterson_bug.pml — Exclusão mútua de Peterson com BUG INJETADO em P0 */
bool flag[2] = { false, false };
byte turn = 0;
byte in_cs = 0;   /* Quantos processos estão simultaneamente na secção crítica */

active proctype P0() {
    do
    :: /* BUG INJETADO: P0 cede a vez ANTES de anunciar flag[0] = true! */
       turn = 1;
       flag[0] = true;

       !(flag[1] && turn == 1);   /* Espera ocupada bloqueante (guarda) */

       in_cs++;
       assert(in_cs <= 1);        /* Propriedade de Safety: exclusão mútua */
       in_cs--;

       flag[0] = false
    od
}

active proctype P1() {
    do
    :: flag[1] = true;            /* P1 segue a ordem correta */
       turn = 0;

       !(flag[0] && turn == 0);

       in_cs++;
       assert(in_cs <= 1);
       in_cs--;

       flag[1] = false
    od
}

/* Propriedade LTL de Liveness: se P0 quer entrar, eventualmente entra */
ltl no_starvation_p0 { [] (flag[0] -> <> (in_cs > 0)) }
```

### 第 1、2 步：生成 `pan.c` 并编译验证器 `pan`
```bash
spin -a peterson_bug.pml
gcc -O2 -o pan pan.c
./pan
```
*（注：不带 `-a` 运行 `./pan` 时，它会立即验证 `assert` 与死锁！）*

### 第 3 步：解读 `./pan` 的错误输出
```text
pan:1: assertion violated (in_cs<=1) (at depth 11)
pan: wrote peterson_bug.pml.trail

(Spin Version 6.5.2 -- 6 December 2019)
Warning: Search not completed
	+ Partial Order Reduction

Full statespace search for:
	never claim         	- (not selected)
	assertion violations	+
	cycle checks       	- (disabled by -DSAFETY)
	invalid end states	+

State-vector 28 byte, depth reached 11, errors: 1
```
SPIN 在搜索深度 11 处捕获了 `assert(in_cs <= 1)` 违例，并将轨迹写入了 `peterson_bug.pml.trail`！

### 第 4 步：使用 `spin -t -p -g -l` 检查反例
```bash
spin -t -p -g -l peterson_bug.pml
```
以下带注释的输出精确展示了两个进程如何同时闯入临界区：
```text
  1:	proc  0 (P0:1) peterson_bug.pml:9 (state 1)	[turn = 1]
		turn = 1
  2:	proc  1 (P1:1) peterson_bug.pml:23 (state 1)	[flag[1] = 1]
		flag[1] = 1
  3:	proc  1 (P1:1) peterson_bug.pml:24 (state 2)	[turn = 0]
		turn = 0
  4:	proc  1 (P1:1) peterson_bug.pml:26 (state 3)	[((!(flag[0])||(turn!=0)))]
  5:	proc  1 (P1:1) peterson_bug.pml:28 (state 4)	[in_cs = (in_cs+1)]
		in_cs = 1
  6:	proc  0 (P0:1) peterson_bug.pml:10 (state 2)	[flag[0] = 1]
		flag[0] = 1
  7:	proc  0 (P0:1) peterson_bug.pml:12 (state 3)	[((!(flag[1])||(turn!=1)))]
  8:	proc  0 (P0:1) peterson_bug.pml:14 (state 4)	[in_cs = (in_cs+1)]
		in_cs = 2
  9:	proc  0 (P0:1) peterson_bug.pml:15 (state 5)	[assert((in_cs<=1))]
spin: peterson_bug.pml:15, Error: assertion violated
spin: text of failed assertion: assert((in_cs<=1))
```
**清晰读出竞态过程：**
* 第 1 步：`P0` 在设置 `flag[0]` **之前**先执行 `turn = 1`。
* 第 2–5 步：`P1` 执行，在第 26 行看到 `flag[0] == 0`，于是**进入临界区**（`in_cs = 1`）！
* 第 6–8 步：`P0` 恢复执行，设置 `flag[0] = 1`，检查第 12 行的守卫条件（此时 `turn` 已被 `P1` 在第 3 步改成了 `0 != 1`！），于是**也进入临界区**（`in_cs = 2`），在第 9 步触发 `assert(in_cs <= 1)` 失败！

### 第 5 步：修复缺陷并使用 `-a` 与 `-f` 验证 LTL
我们修改 `P0`，把 `flag[0] = true;` 放回 `turn = 1;` **之前**。随后在不加 `-DSAFETY` 的情况下重新编译（如上文 `gcc -O2 -o pan pan.c`），并先**不带** `-f` 运行 LTL 验证：
```bash
spin -a peterson_fix.pml
gcc -O2 -o pan pan.c
./pan -a
```
不带 `-f` 时，`./pan -a` 可能会报告一条违反 `ltl` 的 **lasso**，因为在没有公平性限制时 `P1` 可以独自无限运行而把 `P0` 晾在一边（或 `P0` 等待的恰是尚未进入的临界区点）。运行 `spin -t -p -g -l peterson_fix.pml` 时，留意输出中的这一标志：
```text
  ...
  <<<<<START OF CYCLE>>>>>
  ... (passos que se repetem infinitamente no ciclo do lasso!)
```
`<<<<<START OF CYCLE>>>>>` 上方是有限前缀；下方则是违反 LTL 承诺的无穷重复环！加上弱公平性参数 **`./pan -a -f`**（或将 LTL 公式精准绑定到等待状态与 `crit0`）后，SPIN 会检验所有公平环并输出期望结果：
```text
(Spin Version 6.5.2 -- 6 December 2019)
	+ Partial Order Reduction

Full statespace search for:
	never claim         	+ (no_starvation_p0)
	assertion violations	+ (if within scope of claim)
	acceptance   cycles 	+ (fairness enabled)
	invalid end states	- (disabled by never claim)

State-vector 36 byte, depth reached 24, errors: 0
```
`errors: 0` 证明了互斥性与弱公平性下的 LTL 活性性质均已通过穷举验证！

### 2.1 Promela 信道操作速查表
由于 SPIN 中的网络协议大量依赖信道，请牢记这张速查表：

| Promela 语句 | 含义 | 是否阻塞？ |
| :--- | :--- | :--- |
| `ch ! val1, val2` | 向 FIFO 队列尾部发送消息 | 若信道已满则阻塞（对于 `[0]`，若无接收方就绪则阻塞） |
| `ch ? var1, var2` | 取出队首消息并写入 `var1, var2` | 若信道为空则阻塞 |
| `ch ? MSG, var2` | 仅当队首第一个字段精确匹配 `MSG` 时才取出 | 若为空或队首不匹配则阻塞 |
| `len(ch)` / `full(ch)` / `empty(ch)` | 在不消费消息的前提下检查队列状态 | 永不阻塞（立即返回布尔值或整数） |

---

## 3. 关键陷阱

1. **验证 `ltl` 性质时忘记加 `-a`：** 若不带 `-a` 运行 `./pan`，验证器只会检查 `assert` 与死锁，即便 LTL 存在反例也会报告 `errors: 0`，**根本不会执行 LTL 的 `never claim`** [1]！
2. **验证 *liveness* 性质时忘记加 `-f`：** 若不加 `-f`，SPIN 调度器可能只无限执行其中一个进程，制造出虚假饥饿 *lasso*。同时请牢记：SPIN 的 `-f` 仅实现了**弱公平性（WF）**；如果模型中的信号量需要**强公平性（SF）**（关卡 07，模块 02），必须把 SF 直接写进 `ltl` 公式本身（`([]<> enabled -> []<> taken) -> prop`）[38]！
3. **误以为 Promela 中的 `timeout` 测量真实秒数：** Promela 的关键字 `timeout` 仅表示*“当前整个系统中没有任何语句处于可执行状态”*（死锁逃生口）！如果某个对抗进程正卡在 `do :: skip od` 空循环里，`timeout` **永远不会**触发。若需要毫秒级真实时间约束，请使用 **UPPAAL**（关卡 10）[12]。
4. **运行 `./pan -a` 会禁用 `invalid end states` 检查：** 如上面输出所示（`invalid end states - (disabled by never claim)`），当激活 `never claim` 时，务必另行单独运行不带 `-a`（或使用 `-DSAFETY` 编译）的 `./pan` 来检查死锁！

---

## 4. 实验指导（第 16 周）

完全基于第 16 周实验安排 [1]：

1. **安装与首次验证：**
   * 安装 **SPIN** 与 `gcc`，编写 `peterson_bug.pml`，运行 `spin -a`，编译 `pan.c`，并使用 `spin -t -p -g -l` 复现 `assert(in_cs <= 1)` 失败轨迹。
2. **带信道的完整协议模型（*Alternating Bit Protocol* 或环形选主）：**
   * 使用信道 `chan to_recv = [2] of { mtype, bit, byte };` 与一个会丢包的 `LossyDaemon` 进程建模 **ABP**。
   * **实验 1（死锁）：** 移除重传分支以人为制造死锁（`invalid end state`），运行不带 `-a` 的 `./pan` 观察死锁报告。
   * **实验 2（活性）：** 添加 `ltl progress { []<> (recv_ok) }` 并运行 `./pan -a -f`。当 `LossyDaemon` 无限丢包时检查 `<<<<<START OF CYCLE>>>>>`，随后对信道施加公平性约束直到达到 `errors: 0` [1, 38]。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press（第 5 章与第 8 章）。

---

## 导航

* **顶部：** [返回关卡 08 目录](./README.md)
* **上一节：** [03 — 工业案例剖析：AWS 分布式系统实战](./03-aws-distributed-systems-case-study.md)
* **下一关卡：** [关卡 09：符号化模型检测（BDD 与 BMC） →](../stage-09/README.md)
