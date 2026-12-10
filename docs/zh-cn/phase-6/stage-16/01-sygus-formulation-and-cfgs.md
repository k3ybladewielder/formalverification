# 01 — SyGuS 形式化建模：二阶逻辑与上下文无关文法（CFG）

[返回关卡 16 目录](./README.md) | [下一节：02 — CEGIS 归纳循环与 *Solution Fitting*](./02-cegis-and-solution-fitting.md)

---

在关卡 15 中，我们综合出了永不停止运行的反应式状态机。现在我们将目光转向**程序综合（Program Synthesis）**：从声明式规约自动生成数学函数、循环不变式以及高速代码例程（例如不含 `if` 分支的位操作技巧）[7, 54, 60]。由 Rajeev Alur、Armando Solar-Lezama 及其合作者形式化的 **SyGuS（*Syntax-Guided Synthesis*，语法制导综合）**范式通过同时提出两项要求，克服了纯逻辑综合的致命局限：程序**应该做什么**（二阶逻辑规约），以及它**允许如何编写**（上下文无关文法 CFG）[7, 54, 60]。本模块从零剖析其中的每一个核心构件。

## 核心概念与基础术语

### 1. 一阶逻辑 vs. 二阶逻辑与背景理论
* **验证 vs. 程序综合：** 在验证任务中（例如关卡 3 的 SMT 求解），你已经写好了函数 `f(x)`，然后向求解器询问是否存在违背规则的输入 `x`（*“我写的这段程序满足规约吗？”*）。而在综合任务中，你**尚未编写 `f`**——你直接向求解器请求：*“请生成函数 `f` 的函数体，使其在所有可能输入上都满足规约！”*[7, 60]。
* **一阶逻辑（$\exists \vec{x}$ 或 $\forall \vec{x}$）：** 量词仅作用于**数据值**（整数 `x = 5`、位向量 `0xFF`）。这是标准 SMT 查询的世界[59]。
* **二阶逻辑（$\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$）：** 存在量词 $\exists f$ 搜索一个**未知的完整函数** $f$（一段代码或公式！），使得性质 $P[f, \vec{x}]$ 对输入 $\vec{x}$ 的**所有**可能取值都成立[7, 54, 60]。
* **背景理论（$T$）：** 运算求值所处的数学论域——例如 `LIA`（*Linear Integer Arithmetic*，含 `+`、`-`、`<=` 的线性整数算术）、`BV`（*Bit-Vectors*，带按位运算的 8、32 或 64 位定长机器整数）、`Arrays`（数组）或 `Strings`（字符串）[59, 60]。

### 2. 上下文无关文法（CFG）、过拟合与 SyGuS-IF
* **上下文无关文法（CFG $G = (N, \Sigma, R, S)$）：** 一组语法生成规则，限定可以组合哪些“乐高积木”（变量、常量、算子如 `+`、`bvand`、`ite`）来拼装 $f$ 的代码[7, 60]：
  * $N$：**非终结符**集合（例如代表整数表达式的 `Start` 或代表布尔条件的 `StartBool`）；
  * $\Sigma$：**终结符**集合（输入变量 `x`、常量 `0`、算子 `+`、`bvand`）；
  * $R$：产生式规则（如 `Start -> (+ Start Start)`）；
  * $S$：文法的起始符号。
* **生成语言（$L(G)$）：** 遵循文法 $G$ 的规则所能构造出的所有合法抽象语法树（程序）的集合[7, 60]。
* **过拟合（*Overfitting* / 查找表退化）：** 当综合器仅受有限测试示例引导且缺乏恰当语法约束时发生的严重缺陷——它会返回一长串嵌套的 `if-then-else`，把已知示例逐条死记硬背下来，从而在测试点上全对，却在未知输入上彻底失效（或生成臃肿低效的代码）[7, 60]。
* **SyGuS-IF（*SyGuS Input Format*）：** 基于 S-expression 语法的标准文件格式（扩展名 `.sy`，与 SMT-LIB v2 一脉相承），供 **cvc5** 等工具通过 `set-logic`、`synth-fun`、`declare-var`、`constraint` 与 `check-synth` 等指令读取综合问题[59, 60]。

---

## 1. SyGuS 中的语义与语法二元性

每个 **SyGuS** 问题都由三元组 $\langle T, \psi, G \rangle$ 唯一确定[7, 54, 60]：

1. **代码应当实现什么（语义规约 $\psi$）：**
   $$\exists f \, \forall \vec{x}. \;\; T \models P[f, \vec{x}]$$
2. **代码允许由哪些积木搭建（语法约束 $G$）：**
   $$f \in L(G)$$

将二者合二为一，综合器需要求解：

$$\text{寻找 } f \in L(G) \quad \text{使得} \quad \forall \vec{x}. \;\; T \models P[f, \vec{x}]$$

**如何用通俗语言阅读：** *“在数学理论 $T$（如整数或位向量）中，寻找一个仅由文法 $G$ 所允许的部件构造出的函数 $f$，使得对绝对意义上的所有可能输入 $\vec{x}$，性质 $P[f, \vec{x}]$ 均为真。”*[7, 60]

**具体示例：** *“寻找一个仅由 `x`、`1`、减法 `-` 与按位与 `&`（$L(G)$）构成的表达式 `f(x)`，使得对所有 8 位无符号整数 `x`，`f(x)` 返回 `0` 当且仅当 `x` 是 2 的幂或零。”*（预期答案：`x & (x - 1)`）。

```mermaid
flowchart LR
    Spec["语义规约: exists f forall x . P(f, x)"] --> Synth["SyGuS 引擎 (cvc5)"]
    Theory["背景理论 T (LIA, BV, Strings)"] --> Synth
    CFG["语法约束: CFG 文法 G -> L(G)"] --> Synth
    Synth -->|"找到解"| Sol["L(G) 中经证明正确的函数 f"]
    Synth -->|"L(G) 中无任何语法树满足条件"| Infeas["结果: infeasible"]
```

---

## 2. 为什么缺少 CFG 文法会导致综合失败或过拟合？

初学者常会问：*“既然我已经写出了完美无缺的数学契约 $P[f, \vec{x}]$，为什么还要多此一举提供文法 $G$？直接让求解器生成语言里的任意表达式不行吗？”*

让我们通过一个具体目标——为 8 位整数综合一个**无分支（*branchless*，不含 `if`）**的 `abs(x)`（绝对值）或 `max2(x, y)` 例程——**逐步**观察失去受限 CFG 后会发生什么：

1. **情形 1 — 不限制算子（允许任意嵌套 `ite` 与常量的开放文法）：**
   假设综合器采用基于有限示例集的迭代循环（即模块 02 的 CEGIS），起始示例为 $E = \{(2, 5), (7, 1), (-3, 4)\}$ 来综合 `max2(x, y)`。
   * 如果 `ite` 与任意常量不受结构限制，一个朴素的学习器就会直接拼出一条**庞大的查找表**：
     ```lisp
     (ite (and (= x 2) (= y 5)) 5
       (ite (and (= x 7) (= y 1)) 7
         (ite (and (= x -3) (= y 4)) 4 0)))
     ```
   * 这个表达式在当前全部示例上 100% 通过，但却是纯粹的**过拟合（*overfitting*）**：换到任何新输入 `(10, 20)` 就会出错！更糟糕的是，即便在 8 位域 `BitVec 8` 中也有 $256 \times 256 = 65,536$ 个输入对——`ite` 树在归纳出通用规律前就会彻底爆炸！
2. **情形 2 — 硬件与安全约束（无分支 / 恒定时间 *constant-time* 代码）：**
   在密码学实现或无乘法器的嵌入式处理器上，你必须**禁止** `ite`（以消除分支时序侧信道攻击）或禁止乘法 `*`。
   * 若文法允许 `ite`，求解器会直接给出 `(ite (bvslt x #x00) (bvneg x) x)`，这会**违背**恒定时间安全要求！
   * 只有将 `ite` 从文法 $G$ 中剔除，仅保留算术右移 `bvashr`、异或 `bvxor` 与减法 `bvsub`，才能**迫使**综合器发现无分支的代数恒等式：`(x ^ mask) - mask`（其中 `mask = x >> 31`）！

总而言之，CFG 文法 $G$ 承担着三项不可替代的核心职责：(1) **刻画真实硬件/安全架构约束**（允许的指令集），(2) **大幅裁剪搜索空间**，以及 (3) **迫使综合器发现通用代数规律**而非死记硬背查找表[7, 60]。

### CFG 文法的逐步推导示例

为了直观感受文法 $G = (N, \Sigma, R, S)$ 如何精确生成语言 $L(G)$，跟踪以下表达式 `(bvand x (bvneg x))` 的推导过程：
1. 从起始符号 **`Start`** 出发。
2. 应用产生式 `Start -> (bvand Start Start)` $\implies$ **`(bvand Start Start)`**。
3. 对第一个 `Start` 应用终结符规则 `Start -> x` $\implies$ **`(bvand x Start)`**。
4. 对第二个 `Start` 先应用 `Start -> (bvneg Start)` 再应用 `Start -> x` $\implies$ **`(bvand x (bvneg x))`**！

由于文法中压根不包含 `ite` 与 `bvmul`，综合器在**语法层面就绝对不可能**通过拼查找表或使用乘法来“作弊”！

---

## 3. SyGuS-IF 标准格式（`.sy`）完整解剖

**SyGuS-IF** 标准 `.sy` 文件采用与 SMT-LIB v2 相同的括号前缀表达式（*S-expressions*）语法[59, 60]：

* `(set-logic <理论>)`：指定背景理论（如 `LIA`、`BV`、`SLIA` 等）。
* `(synth-fun <名称> (<参数列表>) <返回类型> (<非终结符声明>) (<CFG 产生式>))`：声明待综合的未知函数 $f$ 并精确给出文法 $G$。
* `(declare-var <x> <类型>)`：声明全称量化的输入变量（$\forall \vec{x}$）。
* `(constraint <公式>)`：施加布尔约束 $P[f, \vec{x}]$，要求其对已声明变量的**一切**取值组合均成立。
* `(check-synth)`：触发综合。成功则输出 `(define-fun ...)`；若 $L(G)$ 中没有任何语法树能满足约束，则输出 `infeasible`。

### 带注释示例 1：线性整数算术（`LIA`）下的 `max2.sy`

```lisp
; 1. 指定背景理论：线性整数算术（不允许变量间相乘）
(set-logic LIA)

; 2. 声明未知函数 max2(x, y) -> Int 及其 CFG 文法 G
(synth-fun max2 ((x Int) (y Int)) Int
  ; 非终结符列表 N 及其类型：
  ((Start Int) (StartBool Bool))
  ; 每个非终结符对应的产生式规则 R：
  ((Start Int (x y 0 1
               (+ Start Start)
               (- Start Start)
               (ite StartBool Start Start)))
   (StartBool Bool ((and StartBool StartBool)
                    (or StartBool StartBool)
                    (not StartBool)
                    (<= Start Start)
                    (= Start Start)
                    (>= Start Start)))))

; 3. 声明全称量化变量（对所有整数 x, y）
(declare-var x Int)
(declare-var y Int)

; 4. 语义规约 P[max2, x, y]：
;    (a) max2(x, y) 大于等于 x
(constraint (>= (max2 x y) x))
;    (b) max2(x, y) 大于等于 y
(constraint (>= (max2 x y) y))
;    (c) max2(x, y) 必须等于两个参数之一（防止返回 x + y + 100 之类的荒谬答案！）
(constraint (or (= (max2 x y) x) (= (max2 x y) y)))

; 5. 启动综合器
(check-synth)
```

注意第 3 条约束的作用：如果没有 `(constraint (or (= (max2 x y) x) (= (max2 x y) y)))`，像 `(+ (ite (<= x 0) 0 x) (ite (<= y 0) 0 y))` 或 `(+ (+ x y) 1)` 这样荒唐的函数在正整数上也能满足 `>= x` 与 `>= y`，但它根本不是最大值！运行 `cvc5 --lang=sygus2 max2.sy` 时，引擎会返回 `(define-fun max2 ((x Int) (y Int)) Int (ite (<= x y) y x))`[59]。

### 带注释示例 2：位向量（`BV`）上的无分支位操作技巧（`isolate_lsb.sy`）

SyGuS 的一大经典应用是**超优化 / 位操作技巧（*bit-twiddling*）**：给定一个 8 位字节 `x`（`(_ BitVec 8)`），我们希望**仅保留 `x` 中最低有效（最右侧）的那个 `1` 比特**（若 `x == #x00` 则返回 `#x00`）。例如输入 `x = 0b01011000`，结果应为 `0b00001000`——**且禁止使用任何 `ite` 或循环**！

```lisp
(set-logic BV)

; 仅用于规约中的确定性辅助函数，检查 v 是否至多有 1 个比特为 1：v & (v - 1) == 0
(define-fun is-power-of-two-or-zero ((v (_ BitVec 8))) Bool
  (= (bvand v (bvsub v #x01)) #x00))

; 严格无分支文法（不含 ite！），保证生成 branchless 代码
(synth-fun isolate-lsb ((x (_ BitVec 8))) (_ BitVec 8)
  ((Start (_ BitVec 8)))
  ((Start (_ BitVec 8) (x #x00 #x01
                        (bvnot Start)
                        (bvneg Start)
                        (bvand Start Start)
                        (bvor Start Start)
                        (bvxor Start Start)
                        (bvadd Start Start)
                        (bvsub Start Start)))))

(declare-var x (_ BitVec 8))

; 1. 输入为 0 则输出为 0；输入非 0 则输出非 0
(constraint (= (= x #x00) (= (isolate-lsb x) #x00)))
; 2. 结果中置 1 的比特在原始 x 中也必须为 1
(constraint (= (bvand (isolate-lsb x) x) (isolate-lsb x)))
; 3. 结果中至多有 1 个比特为 1
(constraint (is-power-of-two-or-zero (isolate-lsb x)))
; 4. 在被孤立比特的右侧（更低权位），x 中不能存在任何 1 比特
(constraint (= (bvand (bvsub (isolate-lsb x) #x01) x) #x00))

(check-synth)
```

运行 `cvc5 --lang=sygus2 isolate_lsb.sy` 时，综合器会自动发现经典的补码位技巧：`(bvand x (bvneg x))`（即 C 语言中的 `x & (-x)`），并对其在全部 $2^8 = 256$ 个可能输入向量上的正确性完成证明！[59, 60]

---

## 4. 循环不变式综合（`synth-inv`）

除了综合函数，**SyGuS-IF** 标准还通过自动循环不变式综合（`synth-inv` + `inv-constraint`）直接对接**霍尔逻辑**（关卡 5）[59, 60]：
* 你只需提供三个谓词：前置条件 `pre(x)`、循环体转移关系 `trans(x, x')` 与后置条件 `post(x)`。
* 综合器会自动搜寻一个不变式 $I(x)$，一次性满足全部三条霍尔逻辑验证条件：(1) `pre(x) => I(x)`，(2) `I(x) /\ trans(x, x') => I(x')` 与 (3) `I(x) => post(x)`——从而自动化演绎验证中最棘手的环节！

以证明从 $x = 10$ 开始递减的循环 `while (x > 0) { x--; }` 在退出时永不为负为例：

```lisp
(set-logic LIA)
(synth-inv inv-loop ((x Int)))

(define-fun pre-f ((x Int)) Bool (= x 10))
(define-fun trans-f ((x Int) (x! Int)) Bool (and (> x 0) (= x! (- x 1))))
(define-fun post-f ((x Int)) Bool (not (and (<= x 0) (< x 0)))) ; 即退出循环时 x == 0 (>= 0)

(inv-constraint inv-loop pre-f trans-f post-f)
(check-synth)
```

引擎会自动在候选不变式 $I(x) \equiv (x \ge 0)$ 上核验全部 3 条条件：
1. **初始化：** $x = 10 \implies 10 \ge 0$（为真！）；
2. **归纳保持：** $x \ge 0 \land x > 0 \land x' = x - 1 \implies x' \ge 0$（为真！）；
3. **退出有效性：** $x \ge 0 \land x \le 0 \implies x = 0$（为真！）。

---

### 实践练习（第 31 周）
1. 修改 `isolate_lsb.sy`，改为综合其姊妹操作 **`clear_lsb(x)`**（“将 `x` 最低有效位的 `1` 置零”，预期结果为 `x & (x - 1)`），并用 `cvc5 --lang=sygus2` 运行测试。
2. 在 `LIA` 版 `max2.sy` 中删去 `ite`，仅保留 `+`、`-`、`x`、`y`、`0`、`1`，再次运行 `cvc5 --lang=sygus2 max2.sy`：观察综合器返回 **`infeasible`**，因为 `max2` 无法用不含 `ite` 的单一线性仿射函数表达！

---

## 参考文献

* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[54]** *Program Synthesis (Oregon Programming Languages Summer School Notes)* — [PDF](https://www.cs.uoregon.edu/research/summerschool/summer23/_lectures/Program_Synthesis_notes.pdf)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)
* **[60]** *Search-based Program Synthesis* (Alur et al., CACM 2018) — [PDF](https://www.cis.upenn.edu/~alur/CACM18.pdf)

---

## 导航

* **返回上级：** [关卡 16：程序综合与 Capstone](./README.md)
* **下一节：** [02 — CEGIS 归纳循环与 *Solution Fitting*](./02-cegis-and-solution-fitting.md)
