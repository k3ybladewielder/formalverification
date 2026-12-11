# Engenharia de Verificação Formal de Software

Este projeto é um currículo estruturado de **32 semanas** (6 Fases Macro e 16 Estágios) focado em **Verificação Formal Aplicada ao Software** — partindo do zero absoluto em lógica matemática e decidibilidade até à síntese automática de controladores e programas corretos por construção.

O seu objetivo é unir rigor matemático (lógicas formais, teoria de tipos, semântica axiomática, autómatos, reticulados e jogos infinitos) à prática laboratorial com as ferramentas abertas mais consolidadas na academia e na indústria (`CaDiCaL`, `Z3`, `cvc5`, `Vampire`, `Dafny`, `Frama-C`, `Rocq`, `Lean 4`, `TLA+`, `SPIN`, `NuSMV/nuXmv`, `CBMC`, `Kani`, `CPAchecker`, `UPPAAL`, `Infer`, `IKOS`, `Alive2`, `Spectra`, `Strix` e `Rosette`).

## Site Interativo e Acompanhamento de Progresso

* **Portal Interativo (`../../index.html`):** Navegação por fases e estágios, busca em tempo real, filtros (`Todos`, `Pendentes`, `Concluídos`), barra de leitura no topo, navegação por pontos (*dot navigation*) e persistência sincronizada via `localStorage` entre a página principal, páginas de fase e páginas de estágio.
* **Guias Renderizados (`../../pages/`):** Páginas HTML no estilo editorial *Algebrica* com equações matemáticas (KaTeX) e diagramas de arquitetura/execução (Mermaid).

## Estrutura da Documentação

* [**Syllabus Completo (`syllabus.md`)**](./syllabus.md) — Currículo integral cobrindo todas as 6 Fases, 16 Estágios, tópicos técnicos, entregáveis laboratoriais e o Projeto Integrador Final (*Capstone*).
* [**Cronograma de 32 Semanas (`schedule.md`)**](./schedule.md) — Plano semana a semana (10–15 h/semana), marcos de validação, as 3 lacunas documentais calibradas e referências bibliográficas.

### Módulos por Fase e Estágio

* **`phase-1/` — Fundamentos Lógicos, Decidibilidade e Tipos Dependentes** *(Semanas 1–4)*
  * [Estágio 01: Lógica Proposicional, Circuitos e Limites de Decidibilidade](./phase-1/stage-01/README.md)
  * [Estágio 02: Lógica de Primeira Ordem, Programação Funcional e Tipos Dependentes](./phase-1/stage-02/README.md)
* **`phase-2/` — Theorem Proving — Métodos Dedutivos e Prova de Teoremas** *(Semanas 5–12)*
  * [Estágio 03: Solucionadores SAT e SMT](./phase-2/stage-03/README.md)
  * [Estágio 04: Automated Theorem Proving (ATP) — Provadores Automáticos de Teoremas](./phase-2/stage-04/README.md)
  * [Estágio 05: Verificação Dedutiva de Programas (*Auto-Active*)](./phase-2/stage-05/README.md)
  * [Estágio 06: Interactive Theorem Proving (ITP) — Provadores Interativos de Teoremas](./phase-2/stage-06/README.md)
* **`phase-3/` — Model Checking: Verificação de Modelos** *(Semanas 13–20)*
  * [Estágio 07: Sistemas de Transição e Lógicas Temporais (LTL e CTL)](./phase-3/stage-07/README.md)
  * [Estágio 08: Explicit-State Model Checking (TLA+ e SPIN)](./phase-3/stage-08/README.md)
  * [Estágio 09: Symbolic Model Checking (BDDs e BMC)](./phase-3/stage-09/README.md)
  * [Estágio 10: Model Checking de Software (CEGAR), Tempo Real, Híbrido e Estocástico](./phase-3/stage-10/README.md)
* **`phase-4/` — Interpretação Abstrata e Análise Estática Escalável** *(Semanas 21–24)*
  * [Estágio 11: Teoria das Aproximações Semânticas e Domínios Abstratos](./phase-4/stage-11/README.md)
  * [Estágio 12: Ferramentas Industriais de Análise Estática (Frama-C/Eva, Infer e IKOS)](./phase-4/stage-12/README.md)
* **`phase-5/` — Verificação de Equivalência** *(Semanas 25–28)*
  * [Estágio 13: Equivalência Combinacional, Simulação Simbólica e Transição para Software](./phase-5/stage-13/README.md)
  * [Estágio 14: *Translation Validation* e Compiladores Verificados (Alive2 e CompCert)](./phase-5/stage-14/README.md)
* **`phase-6/` — Síntese Formal e Projeto Integrador Final** *(Semanas 29–32)*
  * [Estágio 15: Síntese Reativa (LTL, GR(1) e Strix)](./phase-6/stage-15/README.md)
  * [Estágio 16: Síntese de Programas (SyGuS) e Projeto Integrador Final (*Capstone*)](./phase-6/stage-16/README.md)

## Cinco Pilares da Verificação Formal

1. **Theorem Proving e Métodos Dedutivos:** Motores SAT/SMT, provadores ATP em primeira ordem, verificadores *auto-active* em Lógica de Hoare e assistentes interativos de prova (Rocq/Lean 4).
2. **Model Checking:** Verificação automática de sistemas concorrentes, temporizados e probabilísticos com geração exata de contraexemplos.
3. **Interpretação Abstrata:** Análise estática *sound* sobre grandes bases de código por meio de reticulados, conexões de Galois e domínios abstratos.
4. **Verificação de Equivalência:** Comparação funcional rigorosa entre circuitos e validação de tradução em compiladores otimizadores (LLVM/Alive2).
5. **Síntese Formal:** Geração automática de controladores reativos e rotinas de código corretas por construção a partir de especificações lógicas e gramáticas.
