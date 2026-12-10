# 03 — 源码级 BMC：CBMC、JBMC 与 Kani

[返回关卡 09 目录](./README.md) | [上一节：02 — 有界模型检测（BMC）与 k-归纳法](./02-bounded-model-checking-and-k-induction.md) | [下一节：04 — Apalache（符号化 TLA+）与硬件边界 SymbiYosys](./04-apalache-and-symbiyosys.md)

---

在 TLA+ 或 NuSMV 中验证数学模型能够证明*设计*本身无误，但仍留下一个令人寝食难安的问题：*“真正上线生产的 C、Java 或 Rust 代码——有没有指针错误、整数溢出或者数组越界？”* 即便高层协议完美无瑕，一个 C 语言网络数据包解析器中 16 位整数溢出的小疏忽，就足以打开致命的远程代码执行漏洞！

现代代码级验证工具——**CBMC**（面向 C/C++）、**JBMC**（面向 Java）与 **Kani**（面向 Rust）——通过将**有界模型检测（BMC）**直接应用于编译后的程序代码，填补了这一鸿沟 [5]。它们无需你把程序重写为另一门建模语言，而是直接把你的源码转换成**比特级精确（bit-accurate）**的逻辑方程，并调用 SAT/SMT 求解器一次性测试**所有**可能输入 [5]。

---

## 核心概念与术语

### 1. 命令式代码如何变成 SAT/SMT 公式（从零解析）
* **控制流图（CFG / GOTO-program）：** CBMC 的第一步是将 C 代码（`if`、`for`、`while`、函数调用）翻译成由基本块和跳转指令（`GOTO`）构成的简单图结构，并在每处危险操作前自动插入隐式检查（例如在读取 `buf[idx]` 前插入 `assert(idx < len)`）[5]。
* **循环展开（*Loop Unwinding* — `--unwind N`）：** SAT/SMT 求解器要求公式**不含环路**。因此，`for` 或 `while` 循环会被顺序复制展开至多 $N$ 次（`if (cond) { body; if (cond) { body; ... } }`）[5]。
* **展开断言（`--unwinding-assertions`）：** 插入在第 $N$ 份循环拷贝*之后*的关键检查，询问：*“在第 $N+1$ 轮迭代时循环条件是否仍然为真？”* 若为真，则**显式失败**并警告 `--unwind N` 设得太小！若不加此选项，CBMC 会静默截断路径，极具欺骗性！
* **静态单赋值形式（SSA — *Static Single Assignment*）：** 在 C 程序中，同一个变量 `x` 会被多次改写（`x = x + 1; x = x * 2;`）。而在数学方程里 `x = x + 1` 是不成立的！**SSA** 形式通过为每次写入创建带编号的新版本来解决该问题：`x_1 = x_0 + 1; x_2 = x_1 * 2;`。至此一切化为纯粹的逻辑代数 [5]。
* **比特级精确编码与 *Bit-Blasting*：** 在 C/Rust 中，`uint16_t` 并不是无穷数学整数（$\mathbb{Z}$）：`65535 + 1` 会回绕（*wraparound*）变成 **`0`**！CBMC 将每个变量建模为精确的 8、16、32 或 64 位向量（*bit-vectors*），并把加法、移位和二进制补码运算展开成布尔逻辑门提交给 SAT（*bit-blasting*）[5]。

### 2. CProver 与 Rust 生态体系
* **CBMC（*C Bounded Model Checker*）：** 工业级 C/C++ 验证器，内置对数组边界（`--bounds-check`）、指针有效性（`--pointer-check`）、有符号/无符号整数溢出（`--signed-overflow-check`、`--unsigned-overflow-check`）、除零错误以及内存泄漏的自动检查 [5]。
* **JBMC（*Java Bounded Model Checker*）：** 将同一套 CProver 引擎应用于 JVM 字节码，捕获 `NullPointerException`、`ArrayIndexOutOfBoundsException` 及 Java 断言违例 [5]。
* **Kani（AWS / Rust）：** 将 Rust 代码编译为 `rustc` 编译器的中间表示 **MIR** 并送入 CBMC 引擎，证明无 `panic!`、无整数溢出以及 `unsafe` 代码块内不存在未定义行为 [5]。

---

## 1. 逐步实战：从 C 代码到 SSA 与 SAT 公式

来看看 4 行带条件分支的 C 代码如何在 CBMC 内部转化为 SSA 方程：

```c
int x = nondet_int();
if (x > 0) {
    x = x - 1;
}
assert(x >= 0);
```

1. **SSA 重命名（引入守卫变量 `cond_1`）：**
   * `x_0 = nondet`（自由符号输入：一次性代表全部 $2^{32}$ 个 `int32` 整数！）
   * `cond_1 = (x_0 > 0)`
   * `x_1 = x_0 - 1`
   * `x_2 = cond_1 ? x_1 : x_0` *（汇合 `if` 两条分支的 $\phi$ 函数 / 多路选择器！）*
2. **对断言取反提交给 SAT（$\text{Program} \land \neg \text{Assert}$）：**
   $$\Phi \equiv (\text{cond}_1 \leftrightarrow (x_0 > 0)) \land (x_1 = x_0 - 1) \land (x_2 = \text{ite}(\text{cond}_1, x_1, x_0)) \land \neg(x_2 \ge 0)$$
   * *SAT/SMT 结果：* **SAT！** 求解器给出 `x_0 = -1`（因为 `cond_1 = false`，于是 `x_2 = -1`，违反 `x_2 >= 0`）！如果我们在开头加上 `__CPROVER_assume(x >= 0);`，$\Phi$ 在毫秒内即变为 **UNSAT**（`VERIFICATION SUCCESSFUL`），一次性覆盖全部 $2^{31}$ 个非负整数！

```mermaid
flowchart LR
    C["C 源码 + assume / assert"] -->|"前端编译"| CFG["GOTO-Program + 隐式检查"]
    CFG -->|"--unwind N (+ --unwinding-assertions)"| UNW["展开后的无环控制流图"]
    UNW -->|"静态单赋值 (x_0, x_1...)"| SSA["SSA 方程 (C ∧ ¬P)"]
    SSA -->|"位向量 / Bit-Blasting"| SAT["SAT / SMT 求解器"]
    SAT -->|"SAT"| CE["具体反例 (变量值 + 逐行轨迹)"]
    SAT -->|"UNSAT"| OK["VERIFICATION SUCCESSFUL"]
```

---

## 2. 极具误导性的 `--unwind` vs. `--unwinding-assertions` 的真实危害

在测试真实解析器之前，先在一段 10 行的 C 程序中见识一下 CBMC 最危险的陷阱：

```c
/* loop_trap.c — Bug escondido na iteração 4! */
#include <assert.h>

int main(void) {
    int sum = 0;
    for (int i = 0; i < 5; i++) {
        sum += i;
        if (i == 4) {
            assert(0); /* BUG REAL na iteração i = 4! */
        }
    }
    return 0;
}
```

使用较小的限制 `--unwind 3` 运行，且**不加** `--unwinding-assertions`：
```bash
cbmc loop_trap.c --unwind 3
```
**具有欺骗性的 CBMC 输出：**
```text
** Results:
[main.assertion.1] line 9 assertion 0: SUCCESS

** 0 of 1 failed (1 iterations)
VERIFICATION SUCCESSFUL
```
**为什么明明有个显眼的 `assert(0)` 它却报告 `VERIFICATION SUCCESSFUL`？！** 因为指定 `--unwind 3` 时，CBMC 只展开了 `i = 0, 1, 2`。当执行到 `i = 3 < 5` 时，由于没有第 4 份循环拷贝且未开启 `--unwinding-assertions`，CBMC 对超出第 3 轮之后的路径静默施加了 `assume(false)`——**直接截断并无视了 `i = 4` 处的缺陷**！

现在**加上 `--unwinding-assertions`** 重新运行：
```bash
cbmc loop_trap.c --unwind 3 --unwinding-assertions
```
**安全的 CBMC 输出：**
```text
** Results:
[main.assertion.1] line 9 assertion 0: SUCCESS
[main.unwind.0] line 6 unwinding assertion loop 0: FAILURE

VERIFICATION FAILED
```
展开断言（`unwinding assertion`）**立刻报错失败**，警告 `--unwind 3` 深度不足！将参数提升至 `--unwind 6 --unwinding-assertions` 后，循环会在达到上限前自然结束，CBMC 随即精准揪出真实缺陷 `[main.assertion.1] ... FAILURE`！

---

## 3. CBMC 实战示例：带有整数溢出与越界访问的数据包解析器

```c
/* packet_parser.c */
#include <stdint.h>
#include <stddef.h>

uint16_t nondet_uint16(void);
uint8_t  nondet_uint8(void);
void __CPROVER_assume(int cond);

#define MAX_BUF 16

int parse_packet(const uint8_t *buf, size_t len) {
    if (len < 4) return -1;

    /* Lê payload_len em big-endian (2 primeiros bytes) */
    uint16_t payload_len = ((uint16_t)buf[0] << 8) | buf[1];
    uint16_t header_len  = 4;

    /* BUG SUTIL: Em uint16_t, se payload_len = 65532 (0xFFFC),
       65532 + 4 sofre wraparound para 0! */
    uint16_t total_len = payload_len + header_len;

    if (total_len > len) return -1; /* Passa porque 0 <= len! */

    uint32_t checksum = 0;
    for (size_t i = 0; i < payload_len; i++) {
        checksum += buf[header_len + i]; /* Lê muito além de MAX_BUF! */
    }
    return (int)checksum;
}

int main(void) {
    uint8_t buf[MAX_BUF];
    size_t len = nondet_uint8();
    __CPROVER_assume(len <= MAX_BUF);

    for (size_t i = 0; i < MAX_BUF; i++) {
        buf[i] = nondet_uint8();
    }

    parse_packet(buf, len);
    return 0;
}
```

开启全部检查选项运行 CBMC：
```bash
cbmc packet_parser.c \
  --bounds-check --pointer-check --signed-overflow-check \
  --unsigned-overflow-check --unwind 17 --unwinding-assertions
```
CBMC 在几秒钟内就找到了手工测试几乎不可能命中的精确组合：
* `buf[0] = 0xFF, buf[1] = 0xFC`（`payload_len = 65532`），`len = 4`：`65532 + 4` 发生 `uint16_t` 溢出回绕为 `0 <= 4`，触发 `--unsigned-overflow-check` 失败、`buf[header_len + i]` 处的 `--bounds-check` 失败，以及循环的 *unwinding assertion* 失败！
* **修复方案：** 在确认 `len >= header_len` 后用安全减法替代危险加法：`if (payload_len > len - header_len) return -1;`——随后 CBMC 即可证明对所有不超过 `MAX_BUF` 的输入均为 `VERIFICATION SUCCESSFUL`！

---

## 4. Kani（Rust）与 JBMC（Java）

尽管 Rust 在安全代码中保证了内存安全，但 Rust 程序依然可能触发 `panic!`（非法索引、`unwrap()` 或 debug 模式下的整数溢出），并且包含编译器信任程序员的 **`unsafe`** 裸指针代码块。

**Kani**（由 AWS 维护，用于验证 Firecracker 虚拟机监控器与 Rust 标准库等项目）直接将 Rust 的 **MIR** 翻译送入 CBMC 引擎 [5]：

```rust
// src/lib.rs — Proof Harness no Kani com entradas simbólicas e bloco unsafe
#[cfg(kani)]
mod verification {
    unsafe fn read_unaligned_byte(ptr: *const u8, idx: usize) -> u8 {
        *ptr.add(idx)
    }

    #[kani::proof]
    #[kani::unwind(9)]
    fn verify_safe_buffer_read() {
        let len: usize = kani::any();     // Qualquer usize de 64 bits!
        kani::assume(len <= 8);           // Restringe ao tamanho do buffer

        let buf: [u8; 8] = kani::any();   // Todos os 2^64 conteúdos possíveis
        let idx: usize = kani::any();

        if idx < len {
            let val = unsafe { read_unaligned_byte(buf.as_ptr(), idx) };
            assert!(val == buf[idx]);
        }
    }
}
```

运行 `cargo kani`（在 Kani 中，`#[kani::unwind(N)]` 默认已自动开启 *unwinding assertions*！）。如果去掉 `if idx < len`，Kani 会立即指明 `unsafe` 代码块内部的越界访问故障！而在 JVM 生态中，**JBMC** 直接读取 `.class` 或 `.jar` 文件，利用完全相同的 GOTO $\to$ SSA $\to$ SAT 流水线检测运行时异常 [5]。

---

## 5. 关键陷阱

1. **运行 CBMC 时未加 `--unwinding-assertions`：** 除非你已经手工证明循环绝不会超过 `N` 次迭代，否则绝不要轻信未开启 `--unwinding-assertions` 时 CBMC 给出的 `VERIFICATION SUCCESSFUL` [5]。
2. **意外假设了 `false`（`__CPROVER_assume` / `kani::assume`）：** 若写下 `kani::assume(x > 10); kani::assume(x < 5);`，合法执行集合将变为**空集**，此时任意 `assert!` 都会因空洞满足而通过！务必配合 CBMC 的 `--cover location` 或 Kani 的 `kani::cover!` 确保 `assume` 之后的代码确实可达。
3. **密码学/乘法中的 *Bit-Blasting* 爆炸：** 在 SSA 中对两个 64 位符号整数做乘法或运行 SHA-256 会生成数百万条 SAT 子句。在验证控制流逻辑时，应使用符号桩函数（*stubs*）隔离这类计算密集型函数。

---

## 6. 实验指导（第 18 周 — 第二部分）

基于第 18 周实验安排 [5]：

1. **C 语言上的 CBMC：**
   * 编译并使用 `--unwind 3` 测试 `loop_trap.c`（分别测试不带和带有 `--unwinding-assertions`），亲身验证静默截断与安全报错的区别。
   * 对 `packet_parser.c` 运行 CBMC，阅读生成的反例（`buf[0]=255, buf[1]=252`），改用 `payload_len > len - header_len` 修复并获得 `VERIFICATION SUCCESSFUL`。
2. **Rust 上的 Kani：**
   * 安装 Kani（`cargo install --locked kani-verifier && cargo kani setup`）。
   * 对带有 `kani::any()` 和 `unsafe` 的 *harness* 运行 `cargo kani`；随后移除守卫 `if idx < len`，观察 Kani 如何在 `unsafe` 代码中捕获 *dereference failure* / *out-of-bounds* 错误 [5]。

---

## 参考文献

* **[5]** hohieuai/awesome-formal-verification - GitHub（CBMC、JBMC 与 Kani 相关文档与生态资料）。

---

## 导航

* **顶部：** [返回关卡 09 目录](./README.md)
* **上一节：** [02 — 有界模型检测（BMC）与 k-归纳法](./02-bounded-model-checking-and-k-induction.md)
* **下一节：** [04 — Apalache（符号化 TLA+）与硬件边界 SymbiYosys](./04-apalache-and-symbiyosys.md)
