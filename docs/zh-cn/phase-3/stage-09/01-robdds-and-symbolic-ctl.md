# 01 — 规范 ROBDD 与符号化 CTL 检测（NuSMV/nuXmv）

[返回关卡 09 目录](./README.md) | [下一节：02 — 有界模型检测（BMC）与 k-归纳法](./02-bounded-model-checking-and-k-induction.md)

---

为什么一个**二元决策图（BDD）**能够将**数百万乃至数十亿个状态**压缩到短短几千字节的内存中，而 SPIN 或 TLC 的显式哈希表却早已耗尽 RAM 崩溃？

不妨对比电话簿与一条数学规则。如果一个 64 位电路拥有 $2^{63}$ 个满足最高位 `b63 == 0` 的安全状态，显式验证器会试图往内存里塞进 $9,223,372,036,854,775,808$ 条独立记录！而符号化表示只需存储公式 **`¬b63`**——**仅仅一个节点**，便一次性刻画了 $2^{63}$ 个状态！1990 年，Ken McMillan 等人证明，只要将状态编码为比特向量并借助 **ROBDD**（*Reduced Ordered Binary Decision Diagrams*，约简有序二元决策图）来操纵整个状态集合，就能在不逐一枚举状态的情况下验证规模高达 $10^{20}$ 至 $10^{100}$ 状态的系统——由此催生了 **SMV**、**NuSMV** 与 **nuXmv** [1, 38]。

---

## 核心概念与术语

### 1. 集合与迁移的符号化表示
* **布尔编码：** 若有限系统至多有 $2^n$ 个状态，则每个状态 $s$ 都可表示为一个 $n$ 比特向量 $\vec{x} = (x_1, x_2, \dots, x_n) \in \{0, 1\}^n$ [38]。
* **特征函数（$\chi_A(\vec{x})$）：** 一个布尔函数，当且仅当状态 $\vec{x}$ 属于集合 $A$ 时返回 `1`（真）[38]。
  * *具体示例：* 在 2 比特系统 $(x_1, x_2)$ 中，状态集合 $A = \{(0, 1), (1, 1)\}$ 只需一条极简公式即可表示：$\chi_A(x_1, x_2) = x_2$（甚至完全不依赖 $x_1$！）。集合运算直接化为纯逻辑运算：并集 $A \cup B \mapsto \chi_A \lor \chi_B$；交集 $A \cap B \mapsto \chi_A \land \chi_B$；补集 $\bar{A} \mapsto \neg \chi_A$ [38]。
* **符号化迁移关系（$\Delta(\vec{x}, \vec{x}')$）：** 一个关于 $2n$ 个比特——当前状态比特 $\vec{x}$ 与带撇下一状态比特 $\vec{x}'$——的布尔函数，当且仅当存在迁移 $\vec{x} \to \vec{x}'$ 时取值为 `1` [38]。

### 2. Shannon 展开与 ROBDD
* **Shannon 展开：** 选取任意变量 $x_i$ 拆解布尔函数 $f$ 的黄金法则 [38]：
  $$f = (\neg x_i \land f|_{x_i = 0}) \;\lor\; (x_i \land f|_{x_i = 1})$$
  *自然语言读法：* **“要么 $x_i$ 取 0，此时使用化简后的函数 $f|_{x_i=0}$（`low` 虚线分支）；要么 $x_i$ 取 1，此时使用 $f|_{x_i=1}$（`high` 实线分支）。”**
* **OBDD（有序二元决策图）：** 带有两个终端叶节点 `0` 和 `1` 的有向无环图（DAG），满足从根节点到叶节点的**每一条**路径都严格按照**同一固定顺序** $\pi = (x_1 < x_2 < \dots < x_n)$ 测试变量（绝不会在一条分支先测 $x_2$ 再测 $x_1$，而在另一条分支先测 $x_1$ 再测 $x_2$！）[38]。
* **ROBDD（约简有序二元决策图）：** 反复应用两条简单规则进行最大化约简直至无法继续约简的 OBDD [38]。
* **规范性（Bryant 定理，1986）：** 一旦固定变量序 $\pi$，任意布尔函数都拥有**唯一一个** ROBDD！即便两条公式在语法上截然不同（例如 $\neg(a \lor b)$ 与 $\neg a \land \neg b$），它们在内存中的 ROBDD 也将指向**完全相同的节点** [38]！

### 3. 符号化 CTL 验证与后继计算
* **存在前像（$\text{Pre}_\exists(Z)$）：** 能够经由单步迁移进入集合 $Z$ 的所有状态集合（对应 `EX` 的语义！）[38]。
* **符号化不动点：** 在 ROBDD 上反复迭代计算 $\text{Pre}_\exists$ 来求取 `EF`、`AF`、`EG`、`AG`，直到集合不再增长（$Z_{k+1} = Z_k$）[38]。
* **IC3 / PDR（*Property Directed Reachability*）：** **nuXmv** 中搭载的现代基于 SAT/SMT 的算法，无需构造庞大的 ROBDD 或展开系统，即可逐帧综合归纳不变式 [1]。

---

## 1. 逐步实战：从 Shannon 决策树到规范 ROBDD

我们来**逐步构建**布尔函数 $f(x_1, x_2, x_3) = (x_1 \land x_2) \lor x_3$ 在固定变量序 $x_1 < x_2 < x_3$ 下的 ROBDD：

### 第 1 步：完整决策树（Shannon 展开）
3 个变量的完整二叉树有 $1 + 2 + 4 = 7$ 个内部节点与底部的 8 个叶节点：
* 第 1 层（`x1`）：
  * 若 `x1 = 0`，则 $f$ 化简为 `(0 ∧ x2) ∨ x3 = x3`。在未约简的树中我们仍测试 `x2`：
    * `x1=0, x2=0`：`x3=0 -> 0`，`x3=1 -> 1`
    * `x1=0, x2=1`：`x3=0 -> 0`，`x3=1 -> 1`
  * 若 `x1 = 1`，则 $f$ 化简为 `x2 ∨ x3`：
    * `x1=1, x2=0`：`x3=0 -> 0`，`x3=1 -> 1`
    * `x1=1, x2=1`：`x3=0 -> 1`，`x3=1 -> 1`

### 第 2 步：自底向上应用 2 条约简规则
1. **规则 1 — 消除冗余节点：** 若某节点 $v$ 满足 `low(v) == high(v) = w`（即测试该变量对结果毫无影响！），则删除 $v$ 并将其所有父节点直接连向 $w$ [38]。
   * 在 `(x1=1, x2=1)` 处的 `x3` 节点：`x3=0` 与 `x3=1` 的结果都是 **`1`**！因此该 `x3` 节点冗余并被消除，父边直接指向终端 **`1`**！
   * `x3` 层的其余三个节点在 `x3=0` 时得 `0`、在 `x3=1` 时得 `1`（均非冗余）。
2. **规则 2 — 合并同构子图（*Merging*）：** 若两个节点测试同一变量 $x_i$，且拥有相同的 `low` 与相同的 `high`，则将它们合并为单个节点 [38]。
   * 幸存的三个 `x3` 节点全部满足 `low = 0` 且 `high = 1`！于是它们合并为一个**共享的 `x3` 节点**！
3. **在 `x2` 层自底向上重复：**
   * 左侧的 `x2` 节点（位于 `x1=0` 之下）的两个子节点如今都指向了同一个 `x3` 节点（`low == high == x3`）！由**规则 1（消除）**，该 `x2` 节点冗余并消失：`x1` 的 `low` 分支直接指向 `x3`！
   * 右侧的 `x2` 节点（位于 `x1=1` 之下）具有 `low = x3` 与 `high = 1`（两者不同，予以保留）。

**最终结果：** 从原本的 7 个内部节点 + 8 个叶节点（共 15 个节点），ROBDD 压缩至仅 **3 个内部节点（`x1`、`x2`、`x3`）+ 2 个终端节点（`0`、`1`）= 5 个节点**！

```mermaid
flowchart TD
    subgraph Tree ["1. 原始决策树 (7 个内部节点)"]
        A1((x1)) -.->|0| B0((x2))
        A1 -->|1| B1((x2))
        B0 -.->|0| C0((x3))
        B0 -->|1| C1((x3))
        B1 -.->|0| C2((x3))
        B1 -->|1| C3((x3))
    end
    subgraph ROBDD ["2. 约简 ROBDD (3 个内部节点 + 2 个叶节点)"]
        R1((x1)) -.->|"0 (low)"| R3((x3))
        R1 -->|"1 (high)"| R2((x2))
        R2 -.->|"0"| R3
        R2 -->|"1"| T1["1"]
        R3 -.->|"0"| T0["0"]
        R3 -->|"1"| T1
    end
```

### 规范性带来的惊人推论（$O(1)$！）
由于每个 ROBDD 都存储在唯一的哈希表（*unique table*）中：
* **判定 $f \equiv g$：** $O(1)$——只需比较两个根节点指针是否相等！
* **判定 $f$ 是否可满足（$f \neq \bot$）：** $O(1)$——只需检查根节点是否不是终端 `0`！
* **组合两个 BDD（`f AND g`、`f OR g`）：** 带记忆化的递归算法 `Apply`，复杂度为 $O(|B_f| \cdot |B_g|)$ [38]。

---

## 2. 恶劣变量排序的灾难性影响

并非所有变量序 $\pi$ 都能生成紧凑的 BDD！考虑 $n$ 位向量相等比较器函数：
$$f(x_1, \dots, x_n, y_1, \dots, y_n) = (x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2) \land \dots \land (x_n \leftrightarrow y_n)$$

我们以 **$n = 2$**（$f = (x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2)$）为例逐步对比，再推广至一般情形：
1. **优良排序（交错序）：$x_1 < y_1 < x_2 < y_2$**
   * `x1` 测试 $x_1 = 0$ 或 $1$，紧接着 `y1` 立即比对 $y_1$ 是否与 $x_1$ 一致。
   * 一旦不匹配（$x_1 \neq y_1$），**立刻跌入终端 `0`**！若匹配（$x_1 = y_1$），两条路径立即汇合到**同一个**子问题 $(x_2 \leftrightarrow y_2)$！
   * $n=2$ 时的精确内部节点数：1 个 `x1` + 2 个 `y1` + 1 个 `x2` + 2 个 `y2` = **6 个内部节点**（对任意 $n$ 仅需 $3n$ 个内部节点：**线性增长 $O(n)$**！）。
2. **灾难性排序（分组序）：$x_1 < x_2 < y_1 < y_2$**
   * BDD 必须在读到 $\vec{y}$ 的任何一位*之前*，先读完 $\vec{x}$ 的全部比特！
   * 因此，在 $x_2$ 与 $y_1$ 之间的层面上，图**无法合并任何路径**：它必须“记住”全部 $2^n$ 种可能组合 $(00, 01, 10, 11)$，直到开始读取 $\vec{y}$！
   * 对于 $n=2$：1（`x1`）+ 2（`x2`）+ 4（`y1`）+ 4（`y2`）= **11 个内部节点**；当 $n=30$ 位时，优良排序仅需 **$90$ 个节点**，而恶劣排序会爆炸至 **$> 2^{30} \approx 10\text{ 亿}$ 个节点**（**指数增长 $O(2^n)$**）！[38]

更严峻的是，Bryant 证明了**二进制乘法**（$z = x \times y$）在**任何**变量排序下都需要指数规模的 BDD——这正是历史上催生基于 SAT 的 BMC（模块 02）的根本原因 [38]。

---

## 3. 基于不动点的符号化 CTL 检测与 NuSMV

为了仅利用 ROBDD 判定一条 CTL 公式，验证器自底向上计算满足集 $\text{Sat}(\Phi)$（以其函数特征表示）[38]：

* **存在前像（`EX`）：**
  $$\text{Sat}(\text{EX}\,\Phi) = \text{Pre}_\exists(\text{Sat}(\Phi)) = \{ \vec{x} \mid \exists \vec{x}'.\; \Delta(\vec{x}, \vec{x}') \land \chi_{\text{Sat}(\Phi)}(\vec{x}') \}$$
  *自然语言读法：* **“所有这样的当前状态 $\vec{x}$：存在至少一个经由迁移关系 $\Delta$ 可达的下一状态 $\vec{x}'$，使得 $\vec{x}'$ 属于 $\text{Sat}(\Phi)$。”**（存在量词消去 $\exists v. g$ 在 BDD 上直接通过 $g|_{v=0} \lor g|_{v=1}$ 完成。）
* **`EF error`（$\text{E}[\top \, U \, \text{error}]$）的逐步不动点计算：**
  * 从当下已经出错的状态出发（0 步）：$Z_0 = \text{Sat}(\text{error})$。
  * 第 1 轮迭代（至多 1 步到错）：$Z_1 = Z_0 \cup \text{Pre}_\exists(Z_0)$。
  * 第 $k+1$ 轮迭代：$Z_{k+1} = Z_k \cup \text{Pre}_\exists(Z_k)$。
  * 当 $Z_{k+1} = Z_k$ 时（通过比较 ROBDD 指针在 **$O(1)$** 时间内判定！），迭代停止：$Z_k$ 包含了**所有**能够到达 `error` 的状态。最后只需在 $O(1)$ 时间内检查 $\chi_{\text{Init}} \land \chi_{Z_k} \equiv \bot$ 即可 [38]！

#### 2 比特系统 $(x_1, x_2)$ 的具体不动点追踪
考虑一个 4 状态小系统 $\{00, 01, 10, 11\}$，其中 `Init = {00}`（$\chi_{\text{Init}} = \neg x_1 \land \neg x_2$），`error = {11}`（$\chi_{\text{error}} = x_1 \land x_2$），仅有的迁移为 $00 \to 01 \to 11$ 与 $10 \to 10$：
1. **$\Delta(\vec{x}, \vec{x}')$ 的编码：**
   $$\Delta \equiv (\neg x_1 \land \neg x_2 \land \neg x_1' \land x_2') \;\lor\; (\neg x_1 \land x_2 \land x_1' \land x_2') \;\lor\; (x_1 \land \neg x_2 \land x_1' \land \neg x_2')$$
2. **$Z_0 = \text{Sat}(\text{error})$：** $\chi_{Z_0} = x_1 \land x_2$（集合 $\{11\}$）。
3. **$Z_1 = Z_0 \cup \text{Pre}_\exists(Z_0)$：** 哪个状态转移到 $11$？只有 $01$！于是 $\chi_{Z_1} = (x_1 \land x_2) \lor (\neg x_1 \land x_2) = x_2$（注意 BDD 自动将 $\{01, 11\}$ 化简成了单个比特 `x2`！）。
4. **$Z_2 = Z_1 \cup \text{Pre}_\exists(Z_1)$：** 哪个状态转移到 $\{01, 11\}$？状态 $00$！于是 $\chi_{Z_2} = x_2 \lor (\neg x_1 \land \neg x_2) = \neg x_1 \lor x_2$（集合 $\{00, 01, 11\}$）。
5. **$Z_3 = Z_2 \cup \text{Pre}_\exists(Z_2)$：** 没有新状态加入（10 只转移到 10）。于是 **$Z_3 = Z_2$**（达到不动点！）。
6. **判定：** $\chi_{\text{Init}} \land \chi_{Z_2} = (\neg x_1 \land \neg x_2) \land (\neg x_1 \lor x_2) \neq \bot$（`00` 在 `EF error` 中！）$\implies$ **`EF error` 为真**（`AG !error` 为假）！全程无需枚举任何路径！

### 3.1 NuSMV 完整实例（`arbiter.smv`）

```nusmv
-- arbiter.smv — Árbitro síncrono de prioridade rotativa para 3 clientes
MODULE client(grant)
VAR
  state : {idle, requesting, critical};
ASSIGN
  init(state) := idle;
  next(state) := case
    state = idle       : {idle, requesting}; -- Cliente pode pedir acesso ou ficar ocioso
    state = requesting : grant ? critical : requesting; -- Entra se receber grant
    state = critical   : {critical, idle};   -- Sai quando terminar trabalho
  esac;
DEFINE
  req := (state = requesting);               -- Macro combinacional

MODULE main
VAR
  token : 0..2;                              -- Ponteiro de prioridade rotativa
  c0 : client(grant0);
  c1 : client(grant1);
  c2 : client(grant2);
DEFINE
  grant0 := (c0.req) & (token = 0 | (!c1.req & !c2.req));
  grant1 := (c1.req) & (token = 1 | (!c0.req & !c2.req));
  grant2 := (c2.req) & (token = 2 | (!c0.req & !c1.req));
ASSIGN
  init(token) := 0;
  next(token) := (token + 1) mod 3;

-- Exclusão Mútua (Safety em CTL)
CTLSPEC AG !(c0.state = critical & c1.state = critical)
CTLSPEC AG !(c0.state = critical & c2.state = critical)

-- Vivacidade: todo pedido eventualmente entra (depende do token rotativo!)
CTLSPEC AG (c0.state = requesting -> AF c0.state = critical)

-- Reiniciabilidade (exclusiva de CTL!)
CTLSPEC AG EF (c0.state = idle & c1.state = idle & c2.state = idle)
```

使用 `NuSMV -dynamic arbiter.smv` 运行（`-dynamic` 参数启用 BDD 变量的自动 *sifting* 动态重排序启发式）。在现代继任工具 **nuXmv** 中，当模型规模继续扩大或包含无界整数时，你可以执行 `go_msat` 和 `check_invar_ic3`，从 BDD 引擎无缝切换至基于 **IC3/PDR** 算法的 SAT/SMT 引擎 [1]。

---

## 4. 关键陷阱

1. **整体迁移关系 $\Delta$ 的爆炸：** 即便状态集合 $Z_k$ 很小，为整个电路构建单一巨大的整体 ROBDD $\Delta(\vec{x}, \vec{x}')$ 也可能耗尽内存。NuSMV 通过对 $\Delta$ 进行合取分块（*conjunctive partitioning*）来规避此问题 [38]。
2. **误以为 NuSMV 中的 LTL 也具有与 CTL 相同的线性开销：** NuSMV 通过将 $\neg\varphi$ 翻译为符号化 *tableau*（规模可达 $2^{O(|\varphi|)}$）并归约为公平 CTL 公式 `EG TRUE` 来验证 LTL。唯有纯 CTL 的算法复杂度才与 $|\Phi|$ 成线性关系 [38]。
3. **`DEFINE` 中的组合环：** `DEFINE` 创建的是当前状态的即时宏（类似组合逻辑导线）；若在未经过 `next()` 的情况下定义 `a := b;` 与 `b := !a;`，会立即触发组合环路错误。

---

## 5. 实验指导（第 17 周）

基于第 17 周实验安排 [1, 38]：

1. **手工约简 ROBDD：**
   * 在纸上分别按交错序 $(x_1, y_1, x_2, y_2)$ 与分组序 $(x_1, x_2, y_1, y_2)$ 推演 $(x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2)$ 的 ROBDD，标出规则 1 与规则 2 的应用位置，并统计最终内部节点数（6 vs. 11）[38]。
2. **NuSMV / nuXmv 可扩展性测试：**
   * 安装 **NuSMV** 或 **nuXmv**，将 `arbiter.smv` 扩展至 $N = 3, 6, 10, 14$ 个客户端。
   * 使用交互模式 `NuSMV -int` 与命令 `print_bdd_stats`，对比开启和关闭 `-dynamic` 时的运行时间与已分配 BDD 节点总数 [1]。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press（第 6 章：*Symbolic Model Checking*）。

---

## 导航

* **顶部：** [返回关卡 09 目录](./README.md)
* **下一节：** [02 — 有界模型检测（BMC）与 k-归纳法](./02-bounded-model-checking-and-k-induction.md)
