# Estágio 03: Solucionadores SAT e SMT

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## Por que este estágio importa

Quase toda ferramenta moderna de verificação automática — de verificadores de contratos em C e Rust (Frama-C, Kani, Verus) até verificadores *auto-active* (Dafny), *model checkers* simbólicos (CBMC, Apalache) e táticas de assistentes interativos (Lean 4 `bv_decide`, Isabelle `Sledgehammer`) — termina delegando a mesma pergunta fundamental a um motor de decisão [1, 5]: *"Existe alguma atribuição de valores às variáveis do programa que satisfaz as hipóteses e viola a propriedade desejada?"*

Se você usar essas ferramentas como caixas pretas, qualquer `unknown` ou *timeout* parecerá aleatório e impossível de depurar. Ao abrir o capô dos solucionadores **SAT** (lógica booleana) e **SMT** (*Satisfiability Modulo Theories*), você aprende como eles podam espaços de busca exponenciais, por que estruturas como *bit-vectors* e *arrays* são rápidas sem quantificadores, e exatamente por que um único quantificador `forall` mal formulado pode transformar milissegundos em *timeout* [1, 5, 6, 25].

## Visão Geral

O **Estágio 03** (Semanas 5 e 6 da Fase 2) constrói a infraestrutura algorítmica na base da pirâmide de **Theorem Proving** e verificação dedutiva moderna [1, 5]:
1. **Núcleo Booleano (CDCL):** como o algoritmo *Conflict-Driven Clause Learning*, os literais vigiados (*Two-Watched Literals*), o corte **1-UIP** e os certificados **DRAT/LRAT** resolvem fórmulas proposicionais com milhões de cláusulas [5, 25].
2. **Arquitetura DPLL($T$) e Teorias:** como combinar o núcleo SAT com teorias matemáticas decidíveis (`EUF`, `LIA`/`LRA`, `BV`, `Arrays`, `Strings`, `FP`) usando o coordenador de **Nelson–Oppen** sem destruir a estrutura algébrica [1, 5].
3. **Prática em SMT-LIB v2, Z3, cvc5 e Bitwuzla:** modelagem de invariantes, detecção de *overflows* em complemento de 2, extração de contraexemplos (`get-model`) e diagnóstico de especificações contraditórias (`unsat_core`) [5].
4. **Quantificadores e Instabilidade:** a fronteira entre fragmentos *ground* decidíveis e fórmulas quantificadas guiadas por *E-matching*, *triggers* e **MBQI**, explicando o *efeito borboleta* (*solver instability*) [6, 26].

---

## Pré-requisitos e Guia Rápido de Símbolos

Antes de iniciar, certifique-se de dominar o conteúdo da **Fase 1** (CNF, transformação de Tseitin, resolução proposicional e quantificadores em FOL). Use esta tabela como consulta rápida ao longo do estágio:

| Símbolo / Notação | Nome | Como ler em português | Exemplo rápido |
| :--- | :--- | :--- | :--- |
| $\top$ / $\bot$ | Verdadeiro / Falso (ou cláusula vazia) | "Topo" (verdadeiro) / "Fundo" (falso ou contradição) | $p \lor \neg p \equiv \top$; derivar $\bot$ prova `UNSAT` |
| $\overline{l}$ ou $\neg l$ | Literal negado (complemento) | "Negação de $l$" | Se $l = x_1$, então $\overline{l} = \neg x_1$ |
| $l^d@k$ | Literal decidido no nível $k$ | "Decisão $l$ no nível de decisão $k$" | $x_1^d@1$ indica escolha heurística no nível 1 |
| $\kappa$ | Nó/cláusula de conflito | "Conflito kappa" | Cláusula cujos literais ficaram todos falsos |
| $\models$ / $\equiv_{\text{sat}}$ | Consequência / Equisatisfatibilidade | "Satisfaz/implica" / "tem a mesma satisfatibilidade que" | $P \models Q$; CNF de Tseitin $\equiv_{\text{sat}} \varphi$ |
| $\mathbb{Z}$ / $\mathbb{R}$ | Inteiros / Reais matemáticos | "Conjunto dos inteiros / reais sem limite de bits" | `Int` em SMT-LIB modela $\mathbb{Z}$ (sem *overflow*) |
| $\mathbb{Z} / 2^w \mathbb{Z}$ | Aritmética modular de $w$ bits | "Inteiros módulo $2^w$ (largura fixa de máquina)" | `(_ BitVec 32)` com *wraparound* em $2^{32}$ |
| $\sim$ | Equivalência em `EUF` | "Está na mesma classe de equivalência de" | $a \sim b \implies f(a) \sim f(b)$ |
| $\text{select}(a, i)$ / $\text{store}(a, i, v)$ | Leitura e escrita em *array* | "Valor de $a$ no índice $i$" / "novo *array* $a$ com $i \mapsto v$" | $\text{select}(\text{store}(a, 2, 9), 2) = 9$ |

---

## Diagrama de Arquitetura do Estágio 03

```mermaid
flowchart LR
    DIMACS["DIMACS CNF (Módulo 01)"] --> CDCL["Núcleo SAT: CDCL (2WL, 1-UIP, Backjumping)"]
    SMTLIB["SMT-LIB v2 / Python Z3 & cvc5 (Módulo 03)"] --> DPLLT["Arquitetura DPLL(T) / CDCL(T) (Módulo 02)"]
    CDCL -->|"SAT / UNSAT + DRAT/LRAT"| OUT1["Modelo Booleano ou Prova Auditável"]
    DPLLT -->|"Abstração Booleana e(phi)"| CDCL
    DPLLT -->|"Purificação & Nelson-Oppen"| TS["Theory Solvers (EUF, LIA/LRA, BV, Arrays)"]
    TS -->|"Theory Propagation & Theory Lemmas"| DPLLT
    DPLLT -->|"Fórmulas com forall / exists (Módulo 04)"| QI["Instanciação (E-matching / Triggers / MBQI)"]
    QI -.->|"Novas Instâncias Ground (risco de Matching Loop)"| DPLLT
    DPLLT --> OUT2["sat (+ get-model) / unsat (+ unsat-core) / unknown"]
```

---

## Índice de Tópicos

| # | Documento | Foco Técnico Central | Impacto Direto na Verificação |
| :--- | :--- | :--- | :--- |
| **01** | [Algoritmo CDCL e Solucionadores SAT Modernos](./01-cdcl-and-modern-sat-solvers.md) | DPLL vs. CDCL, *Two-Watched Literals*, grafo de implicação, 1-UIP, *backjumping* não-cronológico, VSIDS/LRB, reinícios, certificados DRAT/LRAT, MiniSat, Kissat, CaDiCaL | Entender por que problemas $NP$-completos com milhões de cláusulas resolvem-se na prática e como auditar provas `UNSAT` |
| **02** | [Arquitetura DPLL(T) e Teorias SMT Fundamentais](./02-dpll-t-and-smt-theories.md) | Fecho de congruência (`EUF`), Simplex dual (`LRA`/`LIA`), *bit-vectors* em complemento de 2 (`BV`), axiomas de McCarthy (`Arrays`), `Strings`/`FP`, Nelson–Oppen | Preservar estrutura algébrica de inteiros, ponteiros e memória sem explodir fórmulas por *bit-blasting* prematuro |
| **03** | [Padrão SMT-LIB, Z3, cvc5 e Bitwuzla na Prática](./03-smt-lib-z3-cvc5-bitwuzla.md) | Lógicas (`QF_LIA`, `QF_BV`, `QF_ALIA`, `QF_ABV`), semântica modular 32/64 bits, API Python do Z3 e cvc5, `model()`, `unsat_core()`, `push`/`pop` | Modelar invariantes de código, capturar *integer overflows* reais e extrair contraexemplos ou núcleos de contradição |
| **04** | [Instanciação de Quantificadores e Fragilidade de Escala](./04-quantifier-instantiation-and-stability.md) | Fórmulas *ground* vs. quantificadas ($\forall$/$\exists$), *E-matching*, *triggers*, *matching loops*, MBQI, `unknown` e efeito borboleta | Diagnosticar *timeouts* e instabilidade em verificadores *auto-active* antes de alterar especificações às cegas |

---

## Plano Semanal (Semanas 5 e 6)

* **Semana 5 — Núcleo SAT e Codificações Combinatórias (Módulo 01):**
  * *Teoria (4–5 h):* Estudar transição DPLL $\rightarrow$ CDCL, *Two-Watched Literals*, traço manual do grafo de implicação com derivação de cláusula **1-UIP** e certificados DRAT/LRAT [5, 25].
  * *Prática (5–6 h):* Implementar um gerador Python para formato DIMACS CNF resolvendo $k$-coloração de grafos ou *N-Queens*, comparar codificação direta vs. Tseitin [4] no **CaDiCaL** / **MiniSat** [5] e validar uma refutação `UNSAT` com `drat-trim`.
  * *Depuração (2–3 h):* Medir impacto de quebra de simetria no número de conflitos e propagações por segundo.
* **Semana 6 — Teorias SMT, Ferramental e Quantificadores (Módulos 02, 03 e 04):**
  * *Teoria (4–5 h):* Traçar manualmente fecho de congruência (`EUF`), Simplex dual (`LRA`), axiomas de *arrays* e combinação de Nelson–Oppen; estudar *E-matching* vs. MBQI [1, 5, 6].
  * *Prática (5–6 h):* Escrever scripts `.smt2` para `QF_LIA`, `QF_BV` (busca binária com *overflow* de 32 bits) e `QF_ALIA` executando em **Z3**, **cvc5** e **Bitwuzla**; construir modelos em Python (`z3-solver`) com `model()` e `unsat_core()` [5].
  * *Depuração (2–3 h):* Introduzir quantificadores $\forall$ sobre *arrays*, provocar um *matching loop* controlado e registar o efeito nas estatísticas (`quant-instantiations`) [6].

---

## Checklist do Entregável

- [ ] **Traço CDCL no papel:** Grafo de implicação completo com derivação da cláusula 1-UIP e salto não-cronológico (*backjumping*).
- [ ] **Gerador DIMACS CNF + CaDiCaL/MiniSat:** Problema combinatório codificado em Python (comparando Tseitin vs. direta) e certificado DRAT validado em instância `UNSAT`.
- [ ] **Bateria SMT-LIB v2 (`.smt2`):** Scripts testados em Z3, cvc5 e Bitwuzla cobrindo `QF_LIA`, `QF_BV` (bug `(lo + hi) / 2` e correção) e `QF_ALIA` (troca em *array*).
- [ ] **Diagnóstico em Python (`z3-solver`):** Extração de contraexemplo concreto (`model()`), isolamento de pré-condições contraditórias (`unsat_core()`) e experimento documentado de *matching loop* / efeito borboleta.

---

## Navegação

* **Acima:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Estágio Anterior:** [← Estágio 02: Lógica de Primeira Ordem, Programação Funcional e Tipos Dependentes](../../phase-1/stage-02/README.md)
* **Começar Leitura:** [01 — Algoritmo CDCL e Solucionadores SAT Modernos](./01-cdcl-and-modern-sat-solvers.md)
* **Próximo Estágio:** [Estágio 04: Provadores Automáticos de Teoremas (ATP) →](../stage-04/README.md)

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[4]** Formal verification - University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Texto](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
