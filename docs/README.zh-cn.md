# Formal Verification Engineering — Study Roadmap

[English (Default)](./README.md) · [Português](./README.pt.md) · **简体中文**

本仓库提供**应用软件形式化验证（32 周 · 6 个阶段 · 16 个关卡 · 64 个学习模块）**的完整课程体系与文档基础，面向零基础学习者与工程师，从数理逻辑与可判定性出发，循序深入定理证明（Theorem Proving）、模型检测、抽象解释、等价性/编译器验证以及形式化综合。

您也可以直接打开[**交互式学习路线图（`index.html`）**](../index.html)，在浏览器中直观浏览各阶段内容并同步记录学习进度。

## 可用语言

* **English（`en/`，默认）：** [Overview](./en/README.md) · [Complete Syllabus](./en/syllabus.md) · [32-Week Schedule](./en/schedule.md)
* **Português（`pt/`）：** [Visão Geral](./pt/README.md) · [Syllabus Completo](./pt/syllabus.md) · [Cronograma de 32 Semanas](./pt/schedule.md)
* **简体中文（`zh-cn/`）：** [课程概览](./zh-cn/README.md) · [完整教学大纲](./zh-cn/syllabus.md) · [32周学习计划](./zh-cn/schedule.md)

---

## 如何利用页面进行迭代式学习

本路线图围绕“主页规划 → 关卡实操 → 模块精读 → 检验打卡 → 螺旋复习”的闭环设计，将交互式主页（[`index.html`](../index.html)）、HTML 关卡指南（`pages/`）与零前置假设 Markdown 模块（`docs/`）融为一体。

1. **打开交互式主页并完成基础设置**
   * 在浏览器中直接打开 [`../index.html`](../index.html)，或在仓库根目录启动本地静态服务（`python3 -m http.server`）。
   * 在顶部导航栏切换语言（`PT`、`EN` 或 `简体中文`）并选择浅色/深色阅读主题。语言偏好保存在浏览器的 `localStorage`（`fv_lang_v1`）中，并在所有页面间保持同步。

2. **使用状态筛选与搜索锁定本轮学习目标**
   * 在主页使用状态筛选按钮（`全部`、`待学习`、`已完成`）聚焦未完成内容，并使用搜索框按关键词快速检索工具或概念（例如 `Z3`、`TLA+`、`Lean`、`Alive2`）。
   * 若从零基础开始，建议按**第 1 至第 6 阶段**顺序推进，因为后续关卡直接建立在前期逻辑、自动机与规约基础之上。

3. **结合关卡页面与详细模块进行深度研读**
   * 进入对应阶段页面（例如[第一阶段中文页面](../pages/zh-cn/phase-1/index.html)）或直接打开关卡页面（例如[关卡 01](../pages/zh-cn/phase-1/stage-01.html)），查看完整的关卡导学（`.stage-guide`）、先修条件、理论路径、实践交付物及任务清单。
   * 随后在 `pages/docs/` 中阅读该关卡的 **4 个详细模块**（支持 KaTeX 数学公式渲染、Mermaid 架构/流程图以及顶部阅读进度条），或直接查阅 `docs/<lang>/` 下的 Markdown 原文。

4. **完成实验验证后再勾选进度**
   * 只有在实际完成理论消化并运行验证实验交付物（证明脚本、形式化模型或静态分析检查）后，才在关卡页面勾选任务清单并标记关卡完成。
   * 完成状态保存在本地 `localStorage`（`formal_verification_roadmap_v1`）中，并在主页、阶段页、关卡页以及三种语言版本之间自动同步。

5. **螺旋式回顾与巩固基础**
   * 开启新阶段前，可点击 `已完成` 筛选器快速回顾先前阶段的定义、符号表与不变式——尤其是支撑全课程核心方法的**第 1 和第 2 阶段**。
   * 建议按照[32 周学习计划](./zh-cn/schedule.md)保持每周 **10–15 小时** 的稳定节奏；如需重新开始新一轮学习，可随时点击 `重置进度`。

---

## 目录结构

```text
formalverification/
├── .github/
│   └── pull_request_template.md      # 贡献者标准 Pull Request 模板
├── index.html                        # 交互式路线图主页（PT / EN / ZH-CN）
├── docs/
│   ├── README.md                     # 文档总览（英文默认版）
│   ├── README.pt.md                  # 葡萄牙语文档总览
│   ├── README.zh-cn.md               # 简体中文文档总览
│   ├── en/                           # 英文完整课程
│   │   ├── README.md · syllabus.md · schedule.md
│   │   └── phase-1/ .. phase-6/      # 16 个关卡 · 64 个理论模块
│   ├── pt/                           # 葡萄牙语完整课程
│   │   ├── README.md · syllabus.md · schedule.md
│   │   └── phase-1/ .. phase-6/
│   └── zh-cn/                        # 简体中文完整课程
│       ├── README.md · syllabus.md · schedule.md
│       └── phase-1/ .. phase-6/
└── pages/
    ├── en/ · pt/ · zh-cn/            # 带任务清单的阶段与关卡 HTML 页面
    └── docs/                         # 由 Markdown 渲染生成的 HTML 文档页面
```

---

## 贡献指南

本学习路线图是一个持续演进的开放项目，**欢迎社区贡献**。任何有助于提升形式化验证学习清晰度、严谨性与实践性的改进都备受鼓励。

### 您可以贡献的方向

* **内容纠错与讲解优化：** 错别字修正、分步推导补充、KaTeX 公式校准、符号表完善或 Mermaid 图表优化。
* **实验练习与可复现案例：** 基于 `Z3`、`cvc5`、`Lean 4`、`Rocq`、`Dafny`、`TLA+`、`SPIN`、`CBMC`、`Kani`、`Frama-C`、`Alive2`、`Rosette` 与 `Strix` 的带注释反例、证明示例或小型实战项目。
* **三语同步与术语一致：** 改进 `docs/en/`、`docs/pt/`、`docs/zh-cn/` 以及总览文档（`README.md`、`README.pt.md`、`README.zh-cn.md`）之间的翻译质量与术语一致性。
* **静态网页体验增强：** 无障碍访问、模块导航、检索体验与响应式界面改进。

### 提交 Pull Request 规范

所有 Pull Request **必须遵循仓库模板 [`.github/pull_request_template.md`](../.github/pull_request_template.md)**：

1. 从最新的 `main` 分支切出专用分支（切勿直接向 `main` 提交更改）。
2. 保持原子化提交（Atomic Commits）；修改课程内容时，请保持 `en/`、`pt/` 与 `zh-cn/` 的结构与语义一致。
3. 提交前校验内部链接、LaTeX 公式与 Mermaid 图表，并在涉及文档页面更新时重新构建静态 HTML。
4. 严格按照 [`.github/pull_request_template.md`](../.github/pull_request_template.md) 填写 Pull Request 描述，完整包含 **What Changed**、**Why It Changed**、**Results** 与 **Tests Performed**（含 Mandatory Skills Checklist 及相关验证说明）。
5. 保持 PR 处于待人工审阅状态，切勿自行合并。
