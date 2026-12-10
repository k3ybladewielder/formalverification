# Formal Verification Engineering — Study Roadmap

**English (Default)** · [Português](./README.pt.md) · [简体中文](./README.zh-cn.md)

Documentary and curriculum base for **Applied Software Formal Verification (32 Weeks · 6 Phases · 16 Stages · 64 Modules)**, designed to guide students and engineers from absolute zero in mathematical logic and decidability through deductive proving, model checking, abstract interpretation, equivalence/compiler validation, and formal synthesis.

Open the [**Interactive Roadmap (`index.html`)**](../index.html) to browse phases visually and track your study progress directly in the browser.

## Available Languages

* **English (`en/`, default):** [Overview](./en/README.md) · [Complete Syllabus](./en/syllabus.md) · [32-Week Schedule](./en/schedule.md)
* **Português (`pt/`):** [Visão Geral](./pt/README.md) · [Syllabus Completo](./pt/syllabus.md) · [Cronograma de 32 Semanas](./pt/schedule.md)
* **简体中文 (`zh-cn/`):** [课程概览](./zh-cn/README.md) · [完整教学大纲](./zh-cn/syllabus.md) · [32周学习计划](./zh-cn/schedule.md)

---

## How to Study Iteratively Using the Site

The roadmap is structured as a continuous, iterative study loop combining the interactive landing page ([`index.html`](../index.html)), HTML stage workbooks (`pages/`), and zero-assumption Markdown study modules (`docs/`).

1. **Launch the main roadmap and configure your workspace**
   * Open [`../index.html`](../index.html) directly in a browser or serve the repository root locally (`python3 -m http.server`).
   * Select your preferred language (`PT`, `EN`, or `简体中文`) in the top bar and toggle light/dark mode as needed. Language choice is persisted in `localStorage` (`fv_lang_v1`) across all pages.

2. **Target each study iteration with filters and search**
   * On the landing page, use the status chips (`All`, `Pending`, `Completed`) to isolate remaining work and the search box to locate specific concepts or tools (e.g., `Z3`, `TLA+`, `Lean`, `Alive2`).
   * If starting from scratch, follow **Phases 1 through 6** sequentially, as each stage builds directly on the logic, automata, and specification foundations established earlier.

3. **Work through the stage page and modular guides**
   * Open any phase overview (e.g., [Phase 1](../pages/en/phase-1/index.html)) or jump straight into a stage page (e.g., [Stage 01](../pages/en/phase-1/stage-01.html)) to inspect the full stage guide (`.stage-guide`), prerequisites, conceptual roadmap, lab deliverable, and interactive task checklist.
   * Study the **4 detailed modules per stage** under `pages/docs/` (with KaTeX mathematical typesetting, Mermaid diagrams, and a top scroll-reading progress bar) or read the source Markdown files in `docs/<lang>/`.

4. **Complete hands-on labs before marking completion**
   * Only check off stage tasks and mark a stage completed after implementing and verifying its practical deliverable (proof scripts, formal models, or static analysis checks).
   * Completion state is saved locally in `localStorage` (`formal_verification_roadmap_v1`) and stays synchronized across the main roadmap, phase pages, stage pages, and all three languages.

5. **Review in a spiral before advancing**
   * Before starting a new phase, switch the filter to `Completed` to revisit key definitions, symbol tables, and invariants from previous phases—especially **Phases 1 and 2**, which anchor the rest of the curriculum.
   * Follow the recommended **10–15 hours/week** cadence over 32 weeks outlined in the [32-Week Schedule](./en/schedule.md), or use `Reset progress` whenever you want to run a fresh study cycle.

---

## Directory Layout

```text
formalverification/
├── .github/
│   └── pull_request_template.md      # Standard PR template for contributions
├── index.html                        # Interactive landing page (PT / EN / ZH-CN)
├── docs/
│   ├── README.md                     # Documentation hub (English default)
│   ├── README.pt.md                  # Documentation hub in Portuguese
│   ├── README.zh-cn.md               # Documentation hub in Simplified Chinese
│   ├── en/                           # Complete English curriculum
│   │   ├── README.md · syllabus.md · schedule.md
│   │   └── phase-1/ .. phase-6/      # 16 stages · 64 study modules
│   ├── pt/                           # Complete Portuguese curriculum
│   │   ├── README.md · syllabus.md · schedule.md
│   │   └── phase-1/ .. phase-6/
│   └── zh-cn/                        # Complete Simplified Chinese curriculum
│       ├── README.md · syllabus.md · schedule.md
│       └── phase-1/ .. phase-6/
└── pages/
    ├── en/ · pt/ · zh-cn/            # HTML phase and stage pages with checklists
    └── docs/                         # Rendered HTML documentation pages
```

---

## Contributing

This roadmap is an open, living curriculum and **welcomes contributions** from the community. Any improvement that makes Formal Verification clearer, more accurate, or more practical is encouraged.

### Ways to Contribute

* **Technical accuracy and clarity:** typo fixes, clearer step-by-step proofs, KaTeX formula corrections, symbol tables, or Mermaid diagrams.
* **Exercises and reproducible labs:** annotated counterexamples, proofs, or mini-projects using tools such as `Z3`, `cvc5`, `Lean 4`, `Rocq`, `Dafny`, `TLA+`, `SPIN`, `CBMC`, `Kani`, `Frama-C`, `Alive2`, `Rosette`, and `Strix`.
* **Trilingual alignment:** translation refinements and terminology consistency across `docs/en/`, `docs/pt/`, `docs/zh-cn/`, and the root hub READMEs (`README.md`, `README.pt.md`, `README.zh-cn.md`).
* **Static web interface improvements:** accessibility, navigation, search ergonomics, and responsive layout enhancements.

### Pull Request Guidelines

All Pull Requests **must follow the repository template at [`.github/pull_request_template.md`](../.github/pull_request_template.md)**.

1. Create a dedicated feature or fix branch from an up-to-date `main` branch (never commit directly to `main`).
2. Keep commits atomic and scoped to logical units; when updating curriculum content, keep `en/`, `pt/`, and `zh-cn/` aligned.
3. Verify all internal links, LaTeX math blocks, Mermaid diagrams, and static HTML builds before submitting.
4. Open your Pull Request using [`.github/pull_request_template.md`](../.github/pull_request_template.md), completing **What Changed**, **Why It Changed**, **Results**, and **Tests Performed** (including the Mandatory Skills Checklist and any applicable verification notes).
5. Leave the PR open for human review—never self-merge.
