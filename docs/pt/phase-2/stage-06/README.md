# Estágio 06: Interactive Theorem Proving (ITP) — Provadores Interativos de Teoremas

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## Por que este estágio importa

Os verificadores *auto-active* (Estágio 05) são fantásticos quando o problema cabe no orçamento heurístico de um solucionador SMT. Porém, na fronteira da engenharia de sistemas e da matemática formal, existem propriedades que nenhum SMT resolve sozinho: **induções estruturais aninhadas**, manipulação de **estruturas ligadas por ponteiros** (listas, árvores balanceadas, grafos concorrentes em **Lógica de Separação**), e **metateoria de compiladores e linguagens** (como provar que um compilador inteiro preserva a semântica de qualquer programa C, caso do **CompCert**) [5, 24].

Além disso, surge uma questão de confiança: *como acreditar numa prova se o verificador tiver centenas de milhares de linhas de código complexo?* Os **Provadores Interativos de Teoremas (ITPs — *Interactive Theorem Provers*)** resolvem ambos os problemas: oferecem expressividade matemática ilimitada e validam cada passo através de um **núcleo confiável minúsculo (*trusted kernel*)**, garantindo solidez absoluta mesmo quando usamos táticas complexas, ATPs externos ou inteligência artificial [5, 20, 23].

## Visão Geral

O **Estágio 06** (Semanas 11 e 12 da Fase 2) fecha a trilha de **Theorem Proving** no topo da escada de expressividade [5, 20, 24]:
1. **Arquitetura LCF e Núcleo Confiável:** como o **Critério de De Bruijn** e o tipo abstrato `thm` da **arquitetura LCF** isolam a *Trusted Computing Base* (TCB) em poucos milhares de linhas auditáveis [5, 20].
2. **CIC vs. HOL vs. Agda:** comparação prática entre o **Cálculo de Construções Indutivas** (**Rocq** e **Lean 4** — universos `Prop` vs. `Type`, *proof irrelevance*, tipos dependentes), a **Lógica de Ordem Superior** (**Isabelle/HOL** — tipos simples, Isar, *seL4*) e o **Agda** [5, 20, 23, 27].
3. **Táticas e Pontes Certificadas:** manipulação do estado de prova (`intro`, `apply`, `cases`/`destruct`, `induction`, `rw`, `simp`), decisão linear (`lia`/`omega`), busca (`auto`/`aesop`) e pontes seguras para SAT/ATP (`bv_decide` com certificados LRAT e **Sledgehammer**) [5, 20, 23, 24].
4. **Marco Final da Fase 2:** verificação completa, sem `sorry`/`Admitted` nem axiomas extras, da correção funcional de **Insertion Sort** (`Sorted` + `Permutation`) ou de uma **Árvore Binária de Busca (BST)** [24].

---

## Pré-requisitos e Guia Rápido de Símbolos

Este estágio baseia-se no Isomorfismo de Curry–Howard e na introdução a Lean 4 / Rocq da **Fase 1 (Estágio 02)**.

| Símbolo / Termo | Nome | Como ler em português | Exemplo rápido |
| :--- | :--- | :--- | :--- |
| $\Gamma \vdash G$ | Estado de prova (*Goal*) | "Sob as hipóteses $\Gamma$, precisamos provar o alvo $G$" | `x : Nat, h : x > 0 ⊢ x + 1 > 1` |
| `Prop` vs. `Type` | Universos no CIC | "Universo das proposições lógicas" vs. "universo dos dados computáveis" | `2 + 2 = 4 : Prop`; `Nat : Type` |
| `(x : A) -> P x` | Tipo $\Pi$ dependente | "Para todo `x` de tipo `A`, devolve prova/valor de tipo `P x`" | O tipo de retorno depende do valor de `x` |
| `thm` (LCF) | Tipo abstrato de teorema | "Objeto certificado que só o núcleo pode criar" | Táticas não conseguem falsificar um `thm` |
| `IH` | Hipótese de Indução | "Assunção automática de que o teorema vale para o caso menor" | Em `x :: xs`, `IH` vale para `xs` |
| `rfl` / `reflexivity` | Igualdade definicional | "Os dois lados reduzem computacionalmente à mesma forma" | `2 + 3 = 5` fecha direto com `rfl` |
| `rw` / `rewrite` | Reescrita equacional | "Troca o lado esquerdo pelo direito usando uma igualdade `h`" | `rw [h]` ou `rw [← h]` (sentido inverso) |
| `sorry` / `Admitted` | Lacuna de prova | "Axioma mágico temporário que pula a prova (proibido na entrega!)" | `#print axioms` denuncia `sorryAx` |
| `Sorted` + `Perm` | Especificação de ordenação | "Saída ordenada **e** com exatamente os mesmos elementos da entrada" | Retornar `[]` satisfaz `Sorted`, mas falha `Perm` |

---

## Diagrama de Arquitetura do Estágio 06

```mermaid
flowchart LR
    USER["Engenheiro / Matemático"] -->|"Scripts de Táticas (intro, induction, rw, simp)"| TAC["Motor de Táticas (Não-Confiável — Módulo 03)"]
    TAC <-->|"Pontes ATP / SAT"| BRIDGE["Sledgehammer (Isabelle) / bv_decide CaDiCaL (Lean 4)"]
    TAC -->|"Termo Lambda Tipado ou Derivação LCF"| KERNEL["Núcleo Lógico Mínimo (Trusted Kernel — Módulo 01)"]
    KERNEL -->|"De Bruijn / LCF: Regras Primitivas de Tipo (CIC / HOL — Módulo 02)"| VER{"Termo / thm Válido?"}
    VER -->|"Sim + TCB limpa"| QED["Teorema Certificado: Insertion Sort / BST (Módulo 04)"]
    VER -->|"Não"| ERR["Rejeitado pelo Kernel!"]
```

---

## Índice de Tópicos

| # | Documento | Foco Técnico Central | Impacto Direto na Verificação |
| :--- | :--- | :--- | :--- |
| **01** | [Arquitetura LCF e Núcleo Confiável Pequeno](./01-trusted-kernel-and-lcf-architecture.md) | Limites do *auto-active*, Lógica de Separação (Iris), *Trusted Computing Base* (TCB), Critério de De Bruijn, arquitetura **LCF** e `#print` / `#print axioms` | Por que bugs em táticas complexas, SAT externos ou IA não conseguem aprovar teoremas falsos |
| **02** | [Cálculo de Construções Indutivas (Rocq/Lean 4) vs. HOL e Agda](./02-cic-vs-hol-type-theories.md) | **CIC** (`Prop` vs. `Type`, *proof irrelevance*, universos, *large elimination*) vs. **HOL** (Isabelle/Isar, seL4) vs. **Agda**, código lado a lado, adoção industrial (SymM, Anneal, AlphaProof) | Escolher a fundação lógica certa entre matemática formal, compiladores certificados e código de sistemas |
| **03** | [Táticas, Automação Embarcada e Pontes ATP/SMT](./03-tactics-and-automation-bridges.md) | Evolução de estado de prova (`intro`, `apply`, `cases`, `induction`, `rw`, `simp`), `lia`/`omega`, `auto`/`aesop`, **Sledgehammer** e **`bv_decide`** (LRAT) | Combinar rigor interativo com decisão aritmética e *bit-blasting* certificado sem aumentar a TCB |
| **04** | [Marco Prático: Ordenação e Estruturas de Dados Verificadas](./04-verified-sorting-and-data-structures.md) | Especificação dupla (`Sorted` + `Permutation`), prova comentada passo a passo de *Insertion Sort* em Lean 4 e Rocq, e alternativa BST | Entregar o Marco Final da Fase 2 sem `sorry`/`Admitted` e conectar à Fase 3 (*Model Checking*) |

---

## Plano Semanal (Semanas 11 e 12)

* **Semana 11 — Núcleo LCF, CIC/HOL e Fluência em Táticas (Módulos 01, 02 e 03):**
  * *Teoria (4–5 h):* Estudar arquitetura LCF vs. Critério de De Bruijn, diferenças entre CIC (`Prop`/`Type`, *proof irrelevance*) e HOL, e funcionamento de pontes certificadas (`bv_decide`, Sledgehammer) [5, 20, 23].
  * *Prática (5–6 h):* Escolher o ecossistema principal (**Lean 4** ou **Rocq**) [36]:
    * *Em Lean 4:* concluir capítulos de táticas, tipos indutivos e indução em *Theorem Proving in Lean 4* [20] e exercícios em *Mathematics in Lean*.
    * *Em Rocq:* concluir `IndProp.v`, `Maps.v` e `Imp.v` (Vol. 2) ou início do Vol. 3 (*Verified Functional Algorithms*) de *Software Foundations* [24, 37].
  * *Depuração (2–3 h):* Praticar `revert`/`generalize dependent` em provas com acumuladores (`rev_acc`), inspecionar termos com `#print`/`Print` e checar TCB com `#print axioms`/`Print Assumptions`.
* **Semana 12 — Marco Final da Fase 2 (Módulo 04):**
  * *Desenvolvimento (6–8 h):* Formalizar e provar completamente — **zero `sorry` / `Admitted` e zero axiomas extras** — a correção de *Insertion Sort* (ou *Merge Sort* com terminação bem-fundada) provando `Sorted` **e** `Permutation`, **ou** uma Árvore Binária de Busca (`BST`) provando preservação do invariante sob `insert` e correção de `lookup` [24].
  * *Auditoria e Síntese (3–4 h):* Compilar na linha de comandos (`lake build`/`lean` ou `coqc`), rodar `#print axioms` / `Print Assumptions` e redigir síntese comparando os quatro estágios da Fase 2 (SAT/SMT $\to$ ATP $\to$ *Auto-Active* $\to$ ITP) [1, 5].

---

## Checklist do Entregável

- [ ] **Auditoria de TCB e Termos de Prova:** Teoremas básicos provados por táticas inspecionados com `#print` / `Print` e validados sem `sorryAx` via `#print axioms` / `Print Assumptions`.
- [ ] **Domínio de Táticas & Automação:** Provas sobre listas e `BitVec` usando `induction`, `revert`/`generalize dependent`, `omega`/`lia` e (em Lean 4) `bv_decide`.
- [ ] **Marco Final da Fase 2 (Zero Lacunas):** Arquivo Lean 4 ou Rocq compilando na CLI provando `Sorted (sort xs) ∧ Perm xs (sort xs)` (ou invariante completo de `BST`), com saída limpa de `#print axioms` / `Print Assumptions` [20, 24].

---

## Navegação

* **Acima:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Estágio Anterior:** [← Estágio 05: Verificação Dedutiva de Programas (*Auto-Active*)](../stage-05/README.md)
* **Começar Leitura:** [01 — Arquitetura LCF e Núcleo Confiável Pequeno](./01-trusted-kernel-and-lcf-architecture.md)
* **Próxima Fase / Estágio:** [Estágio 07: Sistemas de Transição e Lógicas Temporais (LTL e CTL) →](../../phase-3/stage-07/README.md)

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Artigo](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
* **[27]** Theorem Proving in Industry with Lean ([Apresentação](https://lean-lang.org/presentations/20260604_DFMD/))
* **[36]** Next Steps - Functional Programming in Lean ([Livro](https://lean-lang.org/functional_programming_in_lean/Next-Steps/))
* **[37]** Rocq Books ([Lista](https://rocq-prover.org/books))
