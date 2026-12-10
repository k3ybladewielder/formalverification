# 04 — 最终综合项目（Capstone）：多范式验证流水线

[返回关卡 16 目录](./README.md) | [上一节：03 — cvc5（SyGuS-IF）、Rosette 与问题建模对性能的影响（`#10578`）](./03-cvc5-sygus-and-rosette-sketching.md)

---

在第 32 周，我们在整套课程中学到的全部五大领域——**演绎方法**（第 2 阶段）、**模型检测**（第 3 阶段）、**抽象解释**（第 4 阶段）、**等价性验证**（第 5 阶段）与**形式化综合**（第 6 阶段）——将汇流成一个完整的**最终综合项目（*Capstone*）**[41]。没有任何一种单一范式能够独自从头到尾证明一个真实系统：模型检测器负责验证抽象并发协议，静态分析器负责消除真实代码中的内存漏洞，等价性验证器负责守护编译过程，而程序综合则负责无人工差错地生成关键子例程[1, 5, 41]。本指南提供了一套完整的分步架构，带你执行 *Capstone*、编写**保证论证（*Assurance Case*）**与 **TCB** 清单，并规划第 32 周之后的进阶方向。

## 核心概念与基础术语

### 1. 多范式集成、保证论证与可信计算基（TCB）
* **多范式验证（*Multi-Paradigm Verification*）：** 将不同的形式化工具以严谨的顺序串联在**同一个关键组件**上——上一阶段的产出（例如协议不变式）直接转化为下一阶段的契约（例如 C 或 Rust 代码中的前置/后置条件）[1, 5, 41]。
* **保证论证（*Assurance Case*）：** 一份可审计的技术报告，将每一项宣称的关键安全性质显式关联到已产出的形式化证据（具体文件、精确命令与干净日志）、所作假设（桩函数 *stubs*、展开上界 `--unwind`）以及证明的适用边界[41]。
* **可信计算基（*Trusted Computing Base* — TCB）：** 在你的项目中**未经证明而必须予以信任**的最小组件集合——例如求解器/验证器自身（Z3、cvc5、Frama-C）的正确性、C/Rust 内存的形式化模型、编译器（在未经 CompCert 或 Alive2 验证的部分）、操作系统以及物理硬件[5, 15]。TCB 越小且界定越清晰，工程可靠性就越高！

---

## 1. 推荐目标与引导案例架构（SPSC *Ring Buffer*）

参照高阶形式化验证综合项目的设计范式[41]，请选定**一个边界清晰的单一关键组件**：
1. **选项 (a) — SPSC（*Single-Producer Single-Consumer*）*Ring Buffer* 或嵌入式 *Lock-Free* 协议：** 无溢出的取模索引、容量不变式 `count <= CAP` 以及无死锁/无数据竞争。
2. **选项 (b) — 安全的网络二进制数据包校验器 / 解析器：** 无越界读取与无整数溢出的协议头解析。
3. **选项 (c) — 安全数据结构（定长内存块分配器或平衡树）：** 指针/所有权完整性以及容量守恒。

为使本指南完全自给自足，下面以选项 (a) 的一个具体示例——**容量为 2 的幂（`CAP = 8`）的 SPSC *Ring Buffer***——完整走完所有 **4 个阶段**。

```mermaid
flowchart TD
    Target["目标组件: SPSC Ring Buffer (CAP = 8) 或数据包校验器"] --> S1["第 1 步 - 协议建模（第 3 阶段）: TLA+ (TLC/Apalache) 或 UPPAAL"]
    S1 -->|"不变式与无死锁性得证"| Choice{"第 2 步采用哪种语言?"}

    Choice -->|"C 路线"| C1["Frama-C/Eva + RTE（无 UB / 无溢出）"]
    C1 --> C2["Frama-C/WP（ACSL 功能正确性）"]
    C2 --> C3["CBMC --unwinding-assertions（位级检验）"]

    Choice -->|"Rust 路线"| R1["Kani（无 panic 与 unsafe UB）"]
    R1 --> R2["Verus 或 Creusot（演绎功能证明）"]

    C3 --> S3{"第 3 步 - 等价性验证或程序综合"}
    R2 --> S3

    S3 -->|"等价性（第 5 阶段）"| A2["Alive2 (alive-tv): LLVM IR 上的 Ptgt <= Psrc"]
    S3 -->|"综合（第 6 阶段）"| Syn["cvc5 (SyGuS-IF): 无分支索引更新例程"]

    A2 --> S4["第 4 步 - Assurance Case 与 TCB 清单"]
    Syn --> S4
```

---

## 2. 四阶段分步实战指南（示例：SPSC *Ring Buffer*）

### 第 1 步：TLA+ 高层规约建模（第 3 阶段）
在动手编写 C 或 Rust 代码之前，先在 `RingBuffer.tla` 中对指针 `head`、`tail` 与逻辑队列 `q` 建模，确保生产者与消费者绝不会破坏队列边界（`0 <= Len(q) <= CAP`），也不会陷入死锁[5]：

```tla
---- MODULE RingBuffer ----
EXTENDS Integers, Sequences
CONSTANT CAP \* 例如在 RingBuffer.cfg 中设为 8

VARIABLES head, tail, q
vars == <<head, tail, q>>

TypeOK ==
  /\ head \in 0..(CAP - 1)
  /\ tail \in 0..(CAP - 1)
  /\ q \in Seq(0..255)
  /\ Len(q) <= CAP

Init == head = 0 /\ tail = 0 /\ q = <<>>

Push(v) ==
  /\ Len(q) < CAP
  /\ q' = Append(q, v)
  /\ tail' = (tail + 1) % CAP
  /\ head' = head

Pop ==
  /\ Len(q) > 0
  /\ q' = Tail(q)
  /\ head' = (head + 1) % CAP
  /\ tail' = tail

Next == (\E v \in 0..255 : Push(v)) \/ Pop
Spec == Init /\ [][Next]_vars
====
```

在 `RingBuffer.cfg` 中，通过 **TLC**（`tlc2.TLC RingBuffer.tla`）或 **Apalache** 检验 `INVARIANT TypeOK`，确认零违例且不存在意外死锁状态。*（若目标系统涉及带连续物理时钟的实时截止时间，可将 TLA+ 替换为 **UPPAAL**[12]。）*

---

### 第 2 步：代码级形式化验证（第 2、4 阶段）

选择 **C 路线**或 **Rust 路线**，对照第 1 步的模型实现该组件：

#### C 路线（`ring_buffer.c`，使用 Frama-C/Eva + WP + CBMC）
我们用 C 实现该结构，并编写与 `TypeOK`、`Push`/`Pop` 一一对应的 **ACSL** 契约：

```c
#include <stdint.h>
#include <stdbool.h>

#define CAP 8U
#define MASK (CAP - 1U)

typedef struct {
    uint8_t buf[CAP];
    uint32_t head;
    uint32_t tail;
    uint32_t count;
} RingBuffer;

/*@ predicate valid_rb(RingBuffer *rb) =
      \valid(rb) && rb->head < CAP && rb->tail < CAP && rb->count <= CAP;
*/

/*@ requires valid_rb(rb);
    assigns rb->buf[rb->tail], rb->tail, rb->count;
    ensures valid_rb(rb);
    ensures \old(rb->count) == CAP ==> (!\result && rb->count == CAP);
    ensures \old(rb->count) < CAP  ==> (\result && rb->count == \old(rb->count) + 1);
*/
bool rb_push(RingBuffer *rb, uint8_t val) {
    if (rb->count >= CAP) return false;
    rb->buf[rb->tail] = val;
    rb->tail = (rb->tail + 1U) & MASK; // 无分支取模索引更新！
    rb->count++;
    return true;
}
```

依次运行 C 路线的三层互补验证[5, 11, 35]：
```bash
# 1. 抽象解释（第 4 阶段）：证明无运行时错误 RTE（溢出、越界、空指针）
frama-c -rte -eva -eva-slevel 16 ring_buffer.c

# 2. 演绎方法（第 2 阶段）：证明 ACSL 功能契约（valid_rb 与精确计数）
frama-c -wp -wp-rte ring_buffer.c

# 3. 位级有界模型检测（第 3 阶段）：配合展开断言验证测试驱动
cbmc ring_buffer.c --function harness_rb --unwind 16 --unwinding-assertions --bounds-check --unsigned-overflow-check
```

#### Rust 路线（`ring_buffer.rs`，使用 Kani + Verus）
如果选择 Rust，请为 **Kani** 编写 *proof harness*（利用符号输入 `kani::any()` 检验无 `panic!`、无溢出且 `unsafe` 块内无 UB），并在 **Verus**（或 **Creusot**）中完成功能正确性的演绎证明[5]：
```rust
#[cfg(kani)]
#[kani::proof]
fn verify_push_preserves_invariant() {
    let mut rb = RingBuffer { buf: [0; 8], head: kani::any(), tail: kani::any(), count: kani::any() };
    kani::assume(rb.head < 8 && rb.tail < 8 && rb.count <= 8);
    let old_count = rb.count;
    let ok = rb.push(kani::any());
    assert!(rb.head < 8 && rb.tail < 8 && rb.count <= 8);
    assert!((old_count == 8) == !ok);
}
```
运行命令：`cargo kani --harness verify_push_preserves_invariant`（并使用 `verus ring_buffer.rs` 完成无步数上限的演绎证明）。

---

### 第 3 步：编译器等价性验证（第 5 阶段）或辅助代码综合（第 6 阶段）

* **等价性验证路径（`alive-tv` / Alive2）：** 验证在更新 `tail` 时将高开销的取模运算 `% 8` 替换为位掩码 `& 7` 在 LLVM IR 上构成严格精化（$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$），既不引入 `poison` 也不引入 `UB`[15, 16]：
  ```llvm
  ; 保存为 wrap_opt.ll 并运行：alive-tv wrap_opt.ll
  define i32 @src(i32 %tail) {
    %masked_in = and i32 %tail, 7
    %next = add nuw nsw i32 %masked_in, 1
    %res = urem i32 %next, 8
    ret i32 %res
  }
  define i32 @tgt(i32 %tail) {
    %masked_in = and i32 %tail, 7
    %next = add nuw nsw i32 %masked_in, 1
    %res = and i32 %next, 7
    ret i32 %res
  }
  ```
  运行 `alive-tv wrap_opt.ll` 后，Z3 会确认 `Transformation seems to be correct!`（$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$）[15, 16]。
* **程序综合路径（`cvc5 --lang=sygus2` / Rosette）：** 或者使用 `cvc5` 从 `BV` 关系规约（`(=> (bvult idx #x08) (= (next_idx idx) (bvurem (bvadd idx #x01) #x08)))`，文法仅限 `bvadd` 与 `bvand`）出发自动**综合**出无分支例程 `next_idx(idx)`，然后将综合所得表达式 `(bvand (bvadd idx #x01) #x07)` 直接嵌入 C/Rust 代码中[7, 59]！

---

### 第 4 步：完整 *Assurance Case* 与 TCB 清单模板

填写以下四个必填章节，完成最终项目归档[15, 41]：

1. **性质 $\to$ 形式化证据映射表（证明了什么？）：**
   * *容量不变式（`0 <= count <= 8`）与无死锁性：* 由 **TLC** 在抽象模型上穷尽证明（`RingBuffer.tla`，探索了 $N$ 个不同状态，0 错误）。
   * *无 UB / 无溢出 / 无数组越界：* 由 **Frama-C/Eva** 在 C 代码上证明（`-rte -eva`，0 告警）并由 **CBMC** 在有限位宽上检验（`--unwinding-assertions` 覆盖至 16 次操作并全部通过）。
   * *`rb_push` 的功能正确性：* 由 **Frama-C/WP** 演绎证明（全部证明义务均由 Alt-Ergo/Z3 消解）。
   * *`% 8` $\leftrightarrow$ `& 7` 优化等价性：* 由 **Alive2**（`alive-tv`）证明为合法精化，无 `poison`。
2. **显式假设与边界：**
   * TLA+ 模型假定 SPSC 操作以原子顺序执行（不包含无 C11 内存屏障的多核 *lock-free* 乱序访存）。
   * CBMC 仅覆盖最多 `16` 次操作序列（`--unwind 16`）；Frama-C/WP 在前置条件中假定传入的指针 `rb` 有效（`\valid(rb)`）。
3. **抽象模型 $\leftrightarrow$ 实现代码对应关系：**
   * `RingBuffer.tla` 中的变量 `Len(q)` 直接对应 `ring_buffer.c` 中的 `rb->count`；动作 `Push` 与 `Pop` 分别对应函数 `rb_push` 与 `rb_pop`。
4. **可信计算基（TCB）清单：**
   * 本项目中未经证明而予以信任的组件包括：最终生成机器码的 C 编译器（`gcc`/`clang`，Alive2 已校验片段之外的部分）、x86/ARM 硬件语义、各验证工具自身的二进制程序（TLC、Frama-C、Alt-Ergo、Z3、CBMC、Alive2）以及由 `rb_push` 调用方负责满足的前置条件。

---

## 3. 第 32 周之后的专业进阶方向

完成 *Capstone* 后，下表为你指明了五大领域各自的职业或学术深耕路径[5]：

| 五大核心领域 | 典型自动化程度 | 保障性质与理论边界 | 第 32 周后进阶方向 |
| :--- | :--- | :--- | :--- |
| **演绎方法** | 半自动（*auto-active* / 交互式） | 深层功能正确性；需要人工提供不变式、引理或策略[1] | 经验证 Rust（**Verus**、**Creusot**、**Aeneas**）、智能合约（**Certora**、**Kontrol**）或 **Lean 4** / **Rocq** 机械化证明[5] |
| **模型检测** | 全自动 | 可产出精确反例；受限于状态空间爆炸或 BMC 界 $k$[1] | 分布式系统（**TLA+** + **Apalache**）、C/Rust CI/CD 自动化验证（**CBMC**、**Kani**、**CPAchecker**）[5] |
| **抽象解释** | 全自动 | *Sound*（在模型内零漏报）；因过近似可能存在误报[2] | 基于 LLVM/OCaml 的静态分析器研发（**Frama-C**、**IKOS**）与高阶关系抽象域[3] |
| **等价性验证** | 全自动（CEC/Alive2）至交互式（CompCert） | 无需完整功能规约即可保证行为保持或精化[4] | 编译器优化验证（**Alive2**）、经验证编译（**CompCert**）、GPU 内核与代码转译验证[15] |
| **形式化综合** | 全自动（规约 + 文法/草图） | 按构造保证代码或控制器正确；受限于组合搜索爆炸[7] | 带数据域的反应式综合（**TSL** / **Strix**）、*sketching*（**Rosette** / **cvc5**）与 LLM 生成代码的形式化神谕[5] |

---

## 4. 国际顶会、竞赛与 AI 融合前沿

如何在课程结束后持续紧跟学术与工业界最前沿[5]：
* **国际顶会：** **CAV**（*Computer Aided Verification*）、**TACAS**（*Tools and Algorithms for the Construction and Analysis of Systems*）、**FM**（*Formal Methods*）、**NFM**（*NASA Formal Methods*）、**ITP**（*Interactive Theorem Proving*）、**CPP**（*Certified Programs and Proofs*）、**CADE** / **SAT** 以及 **FMCAD**（*Formal Methods in Computer-Aided Design*）。
* **年度权威竞赛（追踪基准测试与领先工具）：** **SV-COMP**（软件验证）、**SMT-COMP**（`Z3`、`cvc5`、`Bitwuzla`）、**SAT Competition**（`Kissat`、`CaDiCaL`）、**CASC**（`Vampire`、`E Prover`）以及 **SYNTCOMP**（`Strix`，反应式综合）。
* **AI + 符号推理融合前沿：** 以 **Lean 4** 上的 **AlphaProof**（将神经网络搜索接入绝不接受错误证明的形式化内核）以及**将形式化验证 / *翻译验证* 用作大语言模型生成或转译代码的确定性神谕**（例如用 Kani/Alive2 验证 LLM 完成的 C $\to$ Rust 迁移）为代表，驾驭这五大形式化支柱的能力，如今已成为高可靠关键计算领域最具持久价值的工程核心竞争力之一[5, 15, 23]。

---

## 参考文献

* **[1]** *IA159 Formal Verification Methods - Introduction* — IS MUNI — [PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V)
* **[2]** *CS5232: Formal Specification and Design Techniques* (Ilya Sergey) — [Slides PDF](https://ilyasergey.net/CS5232/_static/slides/01-Intro.pdf)
* **[3]** *Theoretical Advances and Emerging Applications in Abstract Interpretation (Dagstuhl Report 23281)* — [PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf)
* **[4]** *Formal verification* (University of Cambridge / John Harrison) — [PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf)
* **[5]** `hohieuai/awesome-formal-verification` — [GitHub](https://github.com/hohieuai/awesome-formal-verification)
* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[11]** *A gentle introduction to C code verification using the Frama-C platform* — [PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf)
* **[12]** *UPPAAL Lec 02 1 Timed Automata* — [YouTube](https://www.youtube.com/watch?v=D2CbYaHjplY)
* **[15]** *Alive2: bounded translation validation for LLVM* — [ResearchGate](https://www.researchgate.net/publication/352535806_Alive2_bounded_translation_validation_for_LLVM)
* **[16]** *Alive2 - LLVM Dev Meeting Slides* (Lopes & Regehr) — [PDF](https://llvm.org/devmtg/2019-10/slides/Lopes-Regehr-Alive2.pdf)
* **[23]** *Lean 4 & Proof Assistants 2026 — mathlib / Rocq* — [文章](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en)
* **[33]** *Book Review: Program Proofs* (K. Rustan M. Leino / Dafny) — [Formal Methods Europe](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/)
* **[35]** *Introduction to C program proof with Frama-C and its WP plugin* (Allan Blanchard) — [PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf)
* **[41]** *CS615: Formal Specification and Verification of Programs* (IIT Bombay) — [课程主页](https://www.cse.iitb.ac.in/~supratik/courses/cs615/)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)

---

## 导航

* **返回上级：** [关卡 16：程序综合与 Capstone](./README.md)
* **上一节：** [03 — cvc5（SyGuS-IF）、Rosette 与问题建模对性能的影响（`#10578`）](./03-cvc5-sygus-and-rosette-sketching.md)
* **课程总览：** [完整教学大纲](../../syllabus.md) | [课程概览](../../README.md) | [32 周执行计划](../../schedule.md)
