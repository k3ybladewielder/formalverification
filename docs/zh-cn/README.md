# 形式化验证工程（Formal Verification Engineering）

本项目是一个结构化的 **32 周课程体系**（包含 6 个宏观阶段和 16 个学习关卡），专注于**软件应用级形式化验证**——从数理逻辑与可判定性的零基础出发，一直进阶到正确性按构造保证（Correct-by-Construction）的控制器与程序自动综合。

课程目标是将严格的数学理论（数理逻辑、类型论、公理语义、自动机、格论与无穷博弈）与学术界和工业界最成熟开源工具的实验实践相结合（`CaDiCaL`、`Z3`、`cvc5`、`Vampire`、`Dafny`、`Frama-C`、`Rocq`、`Lean 4`、`TLA+`、`SPIN`、`NuSMV/nuXmv`、`CBMC`、`Kani`、`CPAchecker`、`UPPAAL`、`Infer`、`IKOS`、`Alive2`、`Spectra`、`Strix` 和 `Rosette`）。

## 交互式学习网站与进度追踪

* **交互式总览页（`../../index.html`）：** 按阶段与关卡浏览课程、实时搜索主题、按状态筛选（`全部`、`待完成`、`已完成`）、顶部阅读进度条与圆点导航、支持三语切换（`PT | EN | 简体中文`），并通过浏览器 `localStorage` 在主页、阶段页和关卡页之间实时同步学习进度。
* **渲染版学习指南（`../../pages/`）：** 采用 *Algebrica* 极简编辑风格的 HTML 页面，完整渲染数学公式（KaTeX）与架构/执行流程图（Mermaid）。

## 文档结构

* [**完整教学大纲 (`syllabus.md`)**](./syllabus.md) — 涵盖全部 6 个阶段、16 个关卡、核心技术专题、实验交付物以及最终综合毕业项目（Capstone）。
* [**32 周执行计划 (`schedule.md`)**](./schedule.md) — 每周学习安排（每周 10–15 小时）、验收里程碑、3 项经文献校准的实验边界说明以及参考文献索引。

### 分阶段与分关卡学习模块

* **`phase-1/` — 逻辑基础、可判定性与依赖类型** *（第 1–4 周）*
  * [关卡 01：命题逻辑、电路建模与可判定性边界](./phase-1/stage-01/README.md)
  * [关卡 02：一阶逻辑、函数式编程与依赖类型](./phase-1/stage-02/README.md)
* **`phase-2/` — 定理证明（Theorem Proving）与演绎验证方法** *（第 5–12 周）*
  * [关卡 03：SAT 与 SMT 求解器](./phase-2/stage-03/README.md)
  * [关卡 04：自动定理证明器（ATP）](./phase-2/stage-04/README.md)
  * [关卡 05：演绎式程序验证（*Auto-Active* 自动交互模式）](./phase-2/stage-05/README.md)
  * [关卡 06：交互式定理证明器（ITP）](./phase-2/stage-06/README.md)
* **`phase-3/` — 模型检测（Model Checking）** *（第 13–20 周）*
  * [关卡 07：迁移系统与时序逻辑（LTL 与 CTL）](./phase-3/stage-07/README.md)
  * [关卡 08：显式状态模型检测（TLA+ 与 SPIN）](./phase-3/stage-08/README.md)
  * [关卡 09：符号化模型检测（BDD 与 BMC）](./phase-3/stage-09/README.md)
  * [关卡 10：软件模型检测（CEGAR）、实时、混成与随机系统](./phase-3/stage-10/README.md)
* **`phase-4/` — 抽象解释与可扩展静态分析** *（第 21–24 周）*
  * [关卡 11：语义近似理论与抽象域](./phase-4/stage-11/README.md)
  * [关卡 12：工业级静态分析工具（Frama-C/Eva、Infer 与 IKOS）](./phase-4/stage-12/README.md)
* **`phase-5/` — 等价性验证** *（第 25–28 周）*
  * [关卡 13：组合等价性、符号仿真与向软件验证的过渡](./phase-5/stage-13/README.md)
  * [关卡 14：翻译验证与经验证编译器（Alive2 与 CompCert）](./phase-5/stage-14/README.md)
* **`phase-6/` — 形式化综合与最终综合项目** *（第 29–32 周）*
  * [关卡 15：反应式综合（LTL、GR(1) 与 Strix）](./phase-6/stage-15/README.md)
  * [关卡 16：程序综合（SyGuS）与最终综合项目（Capstone）](./phase-6/stage-16/README.md)

## 形式化验证五大支柱

1. **定理证明与演绎方法（Theorem Proving）：** SAT/SMT 决策引擎、一阶逻辑 ATP、基于霍尔逻辑的 *auto-active* 验证器以及交互式证明助手（Rocq/Lean 4）。
2. **模型检测：** 对并发、实时与概率系统进行全自动验证，并在发现缺陷时生成精确反例轨迹。
3. **抽象解释：** 基于完备格、伽罗瓦连接与抽象域，对大规模代码库实施保证无漏报（*sound*）的静态分析。
4. **等价性验证：** 在数字电路之间及优化编译器转换前后（LLVM/Alive2）进行严格的行为一致性证明。
5. **形式化综合：** 直接从数学规约与上下文无关文法自动生成按构造保证正确的反应式控制器与代码片段。
