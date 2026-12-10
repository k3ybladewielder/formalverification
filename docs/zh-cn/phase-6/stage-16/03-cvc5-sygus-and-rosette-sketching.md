# 03 — cvc5（SyGuS-IF）、Rosette 与问题建模对性能的影响（`#10578`）

[返回关卡 16 目录](./README.md) | [上一节：02 — CEGIS 归纳循环与 *Solution Fitting*](./02-cegis-and-solution-fitting.md) | [下一节：04 — 最终综合项目（Capstone）：多范式验证流水线](./04-capstone-multi-paradigm-verification.md)

---

在模块 01 与 02 中，我们学习了 SyGuS 与 CEGIS 循环的理论基础。现在我们正式上手生态中最核心的两款实用工具：SMT 求解器 **cvc5** 的 SyGuS 引擎（使用带 `--lang=sygus2` 的 `.sy` 文件）[59, 60]，以及嵌入在 Racket 中的求解器辅助编程语言 **Rosette**（`#lang rosette`）[7, 61]。除了提供带注释的可运行示例外，我们还将从零剖析 **cvc5** 仓库官方讨论 **`#10578`** 中记录的一项著名实证结论：为何同一项**1 比特旋转（*1-bit rotation*）**任务在 **Rosette 中仅耗时约 2 秒**，而在**直接 SyGuS 中却耗时 1.5 小时**——尽管两者底层调用的是**完全相同的 `cvc5` 求解器**[62]！

## 核心概念与基础术语

### 1. 求解器辅助编程、*Sketching* 与符号执行
* **cvc5（`--lang=sygus2`）：** SyGuS 国际竞赛中的标杆开源 SMT 求解器。可直接读取 **SyGuS-IF** 格式的 `.sy` 文件，内部结合枚举 CEGIS、合一（unification）与 *solution fitting*[5, 59]。
* **草图综合（*Sketching*，由 Armando Solar-Lezama 提出）：** 一种综合范式——程序员**不**要求求解器从开放文法中凭空发明算法，而是先写出已知整体结构的**代码骨架（*sketch*）**，仅在其中留下少量被称为**“空洞（holes）”**的待定位置（`??`、`choose`、符号常量），再辅以断言（`assert`）[7, 61]。
* **Rosette（`#lang rosette`）：** 嵌入在 **Racket** 中的*求解器辅助（solver-aided）*编程语言（由 Emina Torlak 等人开发），原生提供验证（`verify`）、综合（`synthesize`）与 *sketching*（`choose`、`define-symbolic`）原语，并将程序编译为 SMT 查询交由 **Z3** 或 **cvc5** 求解[7, 61]。
* **部分符号求值（*Symbolic Evaluation*）：** Rosette 在调用求解器*之前*先用符号值逐步执行骨架代码的技术：程序中的所有固定部分（已知上界的循环、数据结构、函数间连线）都由 Racket 本身在求值期代数化简完毕，最终只生成一条仅含空洞选择比特的极简 SMT 公式[7, 61, 62]。

---

## 1. `cvc5`（`--lang=sygus2`）可运行示例

在现代 **cvc5** 中运行 SyGuS-IF 问题时，需显式传入 `--lang=sygus2` 标志：

```bash
# cvc5 运行 SyGuS-IF v2 文件的推荐语法
cvc5 --lang=sygus2 problema.sy

# 可选：测试合一模式或快速枚举 CEGIS 进行对比
cvc5 --lang=sygus2 --sygus-si=all problema.sy
```

### 示例 A：线性算术中的分段函数（`max3.sy`）

```lisp
(set-logic LIA)

; 使用比较运算与 ite 综合 max3(x, y, z)
(synth-fun max3 ((x Int) (y Int) (z Int)) Int
  ((Start Int) (StartBool Bool))
  ((Start Int (x y z 0 1
               (+ Start Start)
               (- Start Start)
               (ite StartBool Start Start)))
   (StartBool Bool ((<= Start Start)
                    (= Start Start)
                    (and StartBool StartBool)
                    (or StartBool StartBool)
                    (not StartBool)))))

(declare-var x Int)
(declare-var y Int)
(declare-var z Int)

(constraint (>= (max3 x y z) x))
(constraint (>= (max3 x y z) y))
(constraint (>= (max3 x y z) z))
(constraint (or (= (max3 x y z) x)
                (or (= (max3 x y z) y)
                    (= (max3 x y z) z))))

(check-synth)
```

运行 `cvc5 --lang=sygus2 max3.sy` 后，求解器会迅速打印出与 `(define-fun max3 ((x Int) (y Int) (z Int)) Int (ite (<= x y) (ite (<= y z) z y) (ite (<= x z) z x)))` 等价的定义。

### 示例 B：自动综合循环不变式（`loop_inv.sy`）

考虑如下命令式循环：`x = 0; y = 10; while (x < 10) { x++; y--; } assert(y == 0);`。我们不必像关卡 5 那样手工猜测循环不变式，而是通过 `synth-inv` 让 `cvc5` 自动发现：

```lisp
(set-logic LIA)

(synth-inv inv-f ((x Int) (y Int)))

; 前置条件：x = 0 且 y = 10
(define-fun pre-f ((x Int) (y Int)) Bool
  (and (= x 0) (= y 10)))

; 循环体转移：当 x < 10 时，x' = x + 1 且 y' = y - 1
(define-fun trans-f ((x Int) (y Int) (x! Int) (y! Int)) Bool
  (and (< x 10) (= x! (+ x 1)) (= y! (- y 1))))

; 后置条件：退出循环（x >= 10）时，y 必须为 0
(define-fun post-f ((x Int) (y Int)) Bool
  (not (and (>= x 10) (not (= y 0)))))

(inv-constraint inv-f pre-f trans-f post-f)
(check-synth)
```

运行 `cvc5 --lang=sygus2 loop_inv.sy`，引擎会直接综合出 `(define-fun inv-f ((x Int) (y Int)) Bool (= (+ x y) 10))`——自动发现了证明该循环所需的线性关系 $x + y = 10$[59]！

---

## 2. Rosette（`#lang rosette`）可运行示例

在 **Rosette** 中，你几乎就像写普通 Racket 函数式程序一样编写骨架，只需注入符号变量（`define-symbolic`）与选择空洞（`choose`），再调用 `(synthesize #:forall ... #:guarantee ...)` 即可[7, 61]。

### 示例 1：32 位位向量上的无分支最小值（*Branchless Min*）

```racket
#lang rosette

(require rosette/lib/synthax) ; 启用 choose 与 print-forms

; 可选：指定使用 cvc5 代替默认的 Z3 作为底层 SMT 求解器
; (require rosette/solver/smt/cvc5)
; (current-solver (cvc5))

; 声明 32 位符号输入（在 #:forall 中被全称量化）
(define-symbolic x y (bitvector 32))

; 骨架（sketch）：我们知道该技巧使用了比较掩码 + XOR，
; 但记不清比较是 < 还是 <=，也不确定 XOR 中操作数的顺序
(define (fast-min-mask a b)
  (define c (choose (bvult a b) (bvule a b) (bvugt a b)))
  (define mask (bvneg (bool->bitvector c (bitvector 32))))
  (define inner (choose (bvxor a b) (bvand a b)))
  (bvxor (choose a b) (bvand inner mask)))

; 综合：寻找 3 个 'choose' 的取值，使得对所有 32 位 x, y，
; fast-min-mask(x, y) 均与标准无符号最小值完全一致
(define sol
  (synthesize
   #:forall (list x y)
   #:guarantee (assert (bveq (fast-min-mask x y)
                             (if (bvult x y) x y)))))

; 打印填入空洞后的具体 Racket 代码！
(print-forms sol)
```

执行 `racket fast_min.rkt` 时，Rosette 对 `fast-min-mask` 执行符号求值，将 3 个 `choose` 压缩为仅 4–5 个布尔选择比特，向求解器（Z3 或 cvc5）发送一条极小的 `QF_BV` 公式，并在不到 1 秒内打印出无分支的具体代码！

---

## 3. `#10578` 案例分析：为什么 Rosette 只需约 2 秒而直接 SyGuS 耗时 1.5 小时？

整个形式化综合工程领域最具启发性的实证研究之一，记录在 **cvc5** 仓库的官方讨论 **`#10578`** 中[62]：

* **目标问题：** 在位向量上综合一个简单的**1 比特旋转（*1-bit rotation*）**操作（例如利用移位与掩码将所有比特向左/向右旋转 1 位，或找出等价的位操作表达式）[62]。
* **实测对比：**
  * 在 **Rosette** 中建模为 *sketch* 时，该问题在**约 2 秒**内求解完成[62]。
  * 直接用 **SyGuS-IF**（`.sy`）建模时，同一问题耗时**约 1.5 小时**（约 5,400 秒）——**尽管两者底层调用的是完全相同的 `cvc5` 求解器！**[62]

```mermaid
flowchart TD
    Prob["目标问题: 1 比特旋转 (Bit-Vectors)"] --> PathA["路径 A: 直接 SyGuS-IF (.sy)"]
    Prob --> PathB["路径 B: Rosette Sketching (#lang rosette)"]

    PathA --> SearchA["在开放 CFG 文法中搜索（成千上万冗余语法树 + CEGIS）"]
    SearchA --> TimeA["cvc5 (SyGuS): 约 1.5 小时"]

    PathB --> EvalB["Racket 中的部分符号执行（固定骨架并化简常量）"]
    EvalB --> QueryB["紧凑 SMT 公式（仅含空洞的选择比特）"]
    QueryB --> TimeB["cvc5 (SMT 后端): 约 2 秒"]
```

### 约 2,700 倍性能差距的技术解剖

为什么*同一个* `cvc5` 引擎在由 Rosette 驱动时竟快了**约 2,700 倍**？让我们用 8 位左旋 1 比特（`rotl1(x) = (x << 1) | (x >> 7)`）的 *sketch* 来对比两条路径：

```racket
#lang rosette
(require rosette/lib/synthax)

(define-symbolic x (bitvector 8))

; Rosette 中的 Sketch：我们知道旋转由两次移位经 OR/XOR 组合而成，
; 但不确定移位方向与移位位数 (k1, k2)
(define (rotl1-sketch v)
  (define shift1 (choose bvshl bvlshr bvashr))
  (define shift2 (choose bvshl bvlshr bvashr))
  (define k1 (choose (bv 1 8) (bv 2 8) (bv 7 8)))
  (define k2 (choose (bv 1 8) (bv 2 8) (bv 7 8)))
  (bvor (shift1 v k1) (shift2 v k2)))

(define sol
  (synthesize
   #:forall (list x)
   #:guarantee (assert (bveq (rotl1-sketch x)
                             (concat (extract 6 0 x) (extract 7 7 x))))))
(print-forms sol)
```

对比 `cvc5` 在两种场景下各自必须完成的工作：

1. **在直接 SyGuS-IF 中（1.5 小时）：**
   * 由于没有固定骨架，CFG 必须允许 `bvshl`、`bvlshr`、`bvor`、`bvand` 以及常量（`0..7` 或 `#x01`）等以**任意深度和任意顺序**组合。
   * 在包含 6 个二元算子与 4 个叶子的 CFG 中，深度为 4 的语法树有多少棵？**数十万棵**，其中 99.9% 都是无意义或语义重复的变体（如 `(bvor (bvshl x #x00) x)`、`(bvor a b)` vs. `(bvor b a)`）。
   * 此外，在较宽的位向量（32 或 64 位）上，诸如 `31` 或 `63` 这样的移位常量往往没有直接列在文法叶节点中，迫使 CEGIS 必须通过反复拼凑 `1 + 1 + ...` 来合成常量，或在几十轮迭代中不断测试大量无用候选！
2. **在 Rosette 中（约 2 秒）：**
   * **有限且结构化的搜索树：** *sketch* 已经把形状固定为 `(bvor (shift1 v k1) (shift2 v k2))`！唯一的自由度只是 **4 个有限选择变量**（`shift1`、`shift2`、`k1`、`k2` $\implies$ 结构组合总数仅有 $3 \times 3 \times 3 \times 3 = 81$ 种！）。
   * **调用 SMT 前的部分符号求值与化简：** 在把公式交给 `cvc5` 之前，Rosette 先用布尔选择比特 $b_1, b_2, \dots$ 展开这棵固定语法树并化简所有常量。`cvc5` 收到的是单一且干净的一阶 SMT 查询，完全无需枚举任何文法——底层 **CDCL($T$) + bit-blasting** 算法瞬间就能解出这 4 个选择器[7, 61, 62]！

**工程实践启示：**
* 当你**不知道**算法的结构形态、希望从小巧文法中发现意想不到的代数恒等式（或自动生成 `synth-inv` 循环不变式）时，使用**直接 SyGuS-IF（`cvc5`）**[59, 60]。
* 当你**已经掌握例程的大体架构**（如“两次移位组合”或“带掩码与步长的循环”）、只想在几秒钟内填出微妙细节、魔数常量或边界条件时，使用 **Rosette *sketching***[7, 61, 62]。

---

## 4. 实战实验路线（第 31 周）

1. 安装 **`cvc5`**（验证 `cvc5 --version`）与 **Racket + Rosette**（`raco pkg install rosette`）[7, 59, 61]。
2. 使用 `cvc5 --lang=sygus2` 运行 `max3.sy`、`loop_inv.sy` 与 `isolate_lsb.sy`（来自模块 01），记录耗时并检查输出的 `(define-fun ...)`。
3. 编写上述 `#lang rosette` 版的 `rotl1.rkt`，并编写一个开放位向量文法（含 `BV` 算子与常量 `#x00..#x07`）的等价 SyGuS-IF 版本 `rotl1.sy`，实际测量并对比两者运行时间，亲手复现 **`#10578`** 所揭示的性能差异[62]。

---

## 参考文献

* **[5]** `hohieuai/awesome-formal-verification` — [GitHub](https://github.com/hohieuai/awesome-formal-verification)
* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)
* **[60]** *Search-based Program Synthesis* (Alur et al., CACM 2018) — [PDF](https://www.cis.upenn.edu/~alur/CACM18.pdf)
* **[61]** *Lecture 7: Synthesis with constraints* — MIT CSAIL (Armando Solar-Lezama) — [MIT](https://people.csail.mit.edu/asolar/SynthesisCourse/Lecture7.htm)
* **[62]** *SyGuS vs. Rosette performance #10578* — cvc5 — [GitHub Discussions](https://github.com/cvc5/cvc5/discussions/10578)

---

## 导航

* **返回上级：** [关卡 16：程序综合与 Capstone](./README.md)
* **上一节：** [02 — CEGIS 归纳循环与 *Solution Fitting*](./02-cegis-and-solution-fitting.md)
* **下一节：** [04 — 最终综合项目（Capstone）：多范式验证流水线](./04-capstone-multi-paradigm-verification.md)
