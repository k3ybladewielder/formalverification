# Engenharia de Verificação Formal — Syllabus Completo

[Voltar para Visão Geral](./README.md) | [Cronograma de 32 Semanas](./schedule.md)

Este syllabus unifica **16 estágios teórico-laboratoriais** organizados em **6 Fases Macro**, cobrindo do zero em lógica matemática até à síntese automática de sistemas e ao Projeto Integrador Final (*Capstone*), tendo como base documental [Cronograma de Verificação Formal](../../.docs/Cronograma%20de%20Verificação%20Formal.md).

---

## Fase 1: Fundamentos Lógicos, Decidibilidade e Tipos Dependentes *(Semanas 1–4)*

*Foco: Estabelecer o vocabulário lógico-matemático comum a todas as cinco áreas da verificação formal e compreender os limites fundamentais de decidibilidade.*

### Estágio 01: Lógica Proposicional, Circuitos e Limites de Decidibilidade

* **Módulos:**
  * [`01` — Sintaxe, Semântica Proposicional e CNF (Tseitin)](./phase-1/stage-01/01-propositional-syntax-semantics-and-cnf.md)
  * [`02` — Modelagem Proposicional de Circuitos e Controlo](./phase-1/stage-01/02-circuits-and-control-modeling.md)
  * [`03` — Cálculo de Resolução Proposicional](./phase-1/stage-01/03-propositional-resolution.md)
  * [`04` — Fronteira de Decidibilidade e Espectro da Verificação](./phase-1/stage-01/04-decidability-and-verification-spectrum.md)
* **Entregável de Estudo:** Codificar um circuito combinacional pequeno em CNF (via Tseitin), derivar provas manuais por resolução e produzir uma matriz classificando problemas finitos e infinitos segundo decidibilidade e paradigma aplicável.

### Estágio 02: Lógica de Primeira Ordem, Programação Funcional e Tipos Dependentes

* **Módulos:**
  * [`01` — Lógica de Primeira Ordem, Igualdade e Interpretações](./phase-1/stage-02/01-first-order-logic-and-interpretations.md)
  * [`02` — Algoritmo de Unificação e Unificador Mais Geral (MGU)](./phase-1/stage-02/02-unification-and-mgu.md)
  * [`03` — Programação Funcional Pura e Isomorfismo de Curry–Howard](./phase-1/stage-02/03-functional-programming-and-curry-howard.md)
  * [`04` — Fundamentos Práticos em Lean 4 e Rocq](./phase-1/stage-02/04-lean4-and-rocq-foundations.md)
* **Entregável de Estudo:** Módulo verificado em **Lean 4** ou **Rocq** contendo teoremas lógicos básicos e propriedades indutivas de funções puras sobre naturais e listas (sem `sorry` / `Admitted`).

---

## Fase 2: Theorem Proving — Métodos Dedutivos e Prova de Teoremas *(Semanas 5–12)*

*Foco: Dominar o espectro completo de Theorem Proving e verificação dedutiva — dos motores SAT/SMT na base aos provadores automáticos (ATP), verificadores auto-active de código e assistentes interativos (ITP).*

### Estágio 03: Solucionadores SAT e SMT

* **Módulos:**
  * [`01` — Algoritmo CDCL e Solucionadores SAT Modernos](./phase-2/stage-03/01-cdcl-and-modern-sat-solvers.md)
  * [`02` — Arquitetura DPLL(T) e Teorias SMT Fundamentais](./phase-2/stage-03/02-dpll-t-and-smt-theories.md)
  * [`03` — Padrão SMT-LIB, Z3, cvc5 e Bitwuzla na Prática](./phase-2/stage-03/03-smt-lib-z3-cvc5-bitwuzla.md)
  * [`04` — Instanciação de Quantificadores e Fragilidade de Escala](./phase-2/stage-03/04-quantifier-instantiation-and-stability.md)
* **Entregável de Estudo:** Codificar um problema combinatório em CNF para **CaDiCaL/MiniSat**, verificar invariantes de aritmética, *bit-vectors* (32 bits) e *arrays* em **SMT-LIB** com **Z3** e **cvc5**, e gerar contraexemplos automáticos via API Python.

### Estágio 04: Automated Theorem Proving (ATP) — Provadores Automáticos de Teoremas

* **Módulos:**
  * [`01` — Clausificação e Prova por Refutação e Saturação](./phase-2/stage-04/01-clausification-and-refutation.md)
  * [`02` — Resolução Ordenada e Cálculo de Superposição](./phase-2/stage-04/02-ordered-resolution-and-superposition.md)
  * [`03` — Algoritmo Given Clause, Vampire (AVATAR/ALASCA) e E Prover](./phase-2/stage-04/03-given-clause-vampire-e-prover.md)
  * [`04` — Formato TPTP e Testes de Sanidade sobre Axiomas](./phase-2/stage-04/04-tptp-and-axiom-sanity-checks.md)
* **Entregável de Estudo:** Formalizar e provar teoremas algébricos em **TPTP** no **Vampire** e **E Prover**, executando testes explícitos de sanidade (ausência de derivação de `$false` e verificação de modelos não-triviais com **Mace4**).

### Estágio 05: Verificação Dedutiva de Programas (*Auto-Active*)

* **Módulos:**
  * [`01` — Lógica de Hoare, Weakest Precondition e VCGen](./phase-2/stage-05/01-hoare-logic-and-wp-vcgen.md)
  * [`02` — Invariantes de Ciclo Indutivos, Framing e Terminação](./phase-2/stage-05/02-loop-invariants-and-framing.md)
  * [`03` — Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus e Creusot](./phase-2/stage-05/03-dafny-and-systems-verifiers.md)
  * [`04` — Engenharia e Estabilização de Provas por Lemas](./phase-2/stage-05/04-proof-stabilization-and-lemmas.md)
* **Entregável de Estudo:** Verificar algoritmos completos sobre *arrays* (busca binária, partição) em **Dafny** e funções sobre ponteiros/memória em C com **Frama-C/WP + ACSL** (ou Rust com **Verus/Creusot**).

### Estágio 06: Interactive Theorem Proving (ITP) — Provadores Interativos de Teoremas

* **Módulos:**
  * [`01` — Arquitetura LCF e Núcleo Confiável Pequeno](./phase-2/stage-06/01-trusted-kernel-and-lcf-architecture.md)
  * [`02` — Cálculo de Construções Indutivas (Rocq/Lean 4) vs. HOL e Agda](./phase-2/stage-06/02-cic-vs-hol-type-theories.md)
  * [`03` — Táticas, Automação Embarcada e Pontes ATP/SMT](./phase-2/stage-06/03-tactics-and-automation-bridges.md)
  * [`04` — Marco Prático: Ordenação e Estruturas de Dados Verificadas](./phase-2/stage-06/04-verified-sorting-and-data-structures.md)
* **Entregável de Estudo:** Prova indutiva completa em **Rocq** ou **Lean 4** demonstrando a correção funcional (`Sorted` + `Permutation`) de um algoritmo de ordenação ou estrutura de dados funcional.

---

## Fase 3: Model Checking — Verificação de Modelos *(Semanas 13–20)*

*Foco: Explorar verificação automática baseada em modelos de estados, lógicas temporais e depuração por contraexemplos em sistemas concorrentes, de código e de tempo real.*

### Estágio 07: Sistemas de Transição e Lógicas Temporais (LTL e CTL)

* **Módulos:**
  * [`01` — Sistemas de Transição e Modelos de Concorrência](./phase-3/stage-07/01-transition-systems-and-concurrency.md)
  * [`02` — Propriedades de Safety, Liveness e Justiça (Fairness)](./phase-3/stage-07/02-safety-liveness-and-fairness.md)
  * [`03` — Lógicas Temporais LTL, CTL e CTL*](./phase-3/stage-07/03-ltl-and-ctl-temporal-logics.md)
  * [`04` — Autómatos de Büchi e Verificação LTL Baseada em Autómatos](./phase-3/stage-07/04-buchi-automata-and-ltl-checking.md)
* **Entregável de Estudo:** Modelagem manual de um protocolo de exclusão mútua como Sistema de Transição, tradução de requisitos para LTL/CTL e construção de produto com autómato de Büchi para deteção de ciclos de aceitação.

### Estágio 08: Explicit-State Model Checking (TLA+ e SPIN)

* **Módulos:**
  * [`01` — Busca Explícita e Redução por Ordem Parcial (POR)](./phase-3/stage-08/01-explicit-search-and-partial-order-reduction.md)
  * [`02` — Especificação Temporal de Ações em TLA+ e Verificador TLC](./phase-3/stage-08/02-tla-plus-and-tlc.md)
  * [`03` — Estudo de Caso Industrial: Sistemas Distribuídos na AWS](./phase-3/stage-08/03-aws-distributed-systems-case-study.md)
  * [`04` — SPIN, Promela e Depuração por Contraexemplos](./phase-3/stage-08/04-spin-promela-and-debugging.md)
* **Entregável de Estudo:** Especificação de um protocolo distribuído/concorrente em **TLA+ (TLC)** e de um protocolo de exclusão mútua ou eleição de líder em **SPIN (Promela)** com injeção e correção de falha via contraexemplo.

### Estágio 09: Symbolic Model Checking (BDDs e BMC)

* **Módulos:**
  * [`01` — ROBDDs Canónicos e Verificação CTL Simbólica (NuSMV/nuXmv)](./phase-3/stage-09/01-robdds-and-symbolic-ctl.md)
  * [`02` — Bounded Model Checking (BMC) e Indução-k](./phase-3/stage-09/02-bounded-model-checking-and-k-induction.md)
  * [`03` — BMC Direto em Código: CBMC, JBMC e Kani](./phase-3/stage-09/03-cbmc-jbmc-and-kani.md)
  * [`04` — Apalache (TLA+ Simbólico) e Fronteira RTL com SymbiYosys](./phase-3/stage-09/04-apalache-and-symbiyosys.md)
* **Entregável de Estudo:** Verificação simbólica de invariantes CTL/LTL no **NuSMV/nuXmv** e deteção automática de erros de memória/*overflow*/*panics* em código C e Rust usando **CBMC** e **Kani**.

### Estágio 10: Model Checking de Software (CEGAR), Tempo Real, Híbrido e Estocástico

* **Módulos:**
  * [`01` — Ciclo CEGAR, Lazy Abstraction e Interpolação de Craig (CPAchecker)](./phase-3/stage-10/01-cegar-and-craig-interpolation.md)
  * [`02` — Autómatos Temporizados, Matrizes de Zonas (DBM) e UPPAAL](./phase-3/stage-10/02-timed-automata-and-uppaal.md)
  * [`03` — Autómatos Híbridos e Hibridização Conservativa](./phase-3/stage-10/03-hybrid-automata-and-conservatism.md)
  * [`04` — Sistemas Probabilísticos e Statistical Model Checking (SMC)](./phase-3/stage-10/04-probabilistic-and-statistical-mc.md)
* **Entregável de Estudo:** Verificação de programas C via **CPAchecker** inspecionando refinamentos por interpolação, e verificação de protocolo de tempo real com relógios no **UPPAAL**.

---

## Fase 4: Interpretação Abstrata e Análise Estática Escalável *(Semanas 21–24)*

*Foco: Compreender a teoria matemática das aproximações semânticas sound e operar analisadores estáticos industriais livres de falsos negativos dentro das suas hipóteses.*

### Estágio 11: Teoria das Aproximações Semânticas e Domínios Abstratos

* **Módulos:**
  * [`01` — Reticulados Completos, Pontos Fixos e Semântica Coletora](./phase-4/stage-11/01-complete-lattices-and-fixed-points.md)
  * [`02` — Conexões de Galois e Teorema de Soundness](./phase-4/stage-11/02-galois-connections-and-soundness.md)
  * [`03` — Espectro de Domínios Abstratos: Não-Relacionais e Relacionais](./phase-4/stage-11/03-abstract-domains-spectrum.md)
  * [`04` — Widening, Narrowing, Particionamento e Subaproximação](./phase-4/stage-11/04-widening-narrowing-and-underapproximation.md)
* **Entregável de Estudo:** Implementação em Python de um analisador estático didático sobre o domínio de Intervalos com *widening* e *narrowing*, demonstrando terminação e recuperação de precisão em ciclos.

### Estágio 12: Ferramentas Industriais de Análise Estática (Frama-C/Eva, Infer e IKOS)

* **Módulos:**
  * [`01` — Contexto Aeronáutico e Arquitetura do Frama-C/Eva](./phase-4/stage-12/01-frama-c-eva-architecture.md)
  * [`02` — Fluxo CLI, Stubs ACSL, Plugin RTE e Afinação do Eva](./phase-4/stage-12/02-eva-cli-rte-and-tuning.md)
  * [`03` — Sinergia Híbrida: Eva + WP para Alarmes Residuais](./phase-4/stage-12/03-hybrid-eva-and-wp.md)
  * [`04` — Análise em Grande Escala: Meta Infer, CodeContracts e NASA IKOS](./phase-4/stage-12/04-industrial-analyzers-infer-ikos.md)
* **Entregável de Estudo:** Análise livre de falsos negativos (dentro das assunções declaradas) de um módulo C crítico usando **Frama-C (Eva + RTE + WP)** e exploração prática do **Infer** ou **IKOS**.

---

## Fase 5: Verificação de Equivalência *(Semanas 25–28)*

*Foco: Provar preservação comportamental entre duas representações de um sistema ou programa — de circuitos combinacionais a compiladores industriais.*

### Estágio 13: Equivalência Combinacional, Simulação Simbólica e Transição para Software

* **Módulos:**
  * [`01` — Equivalência Combinacional (CEC) e Construção Miter](./phase-5/stage-13/01-combinational-equivalence-and-miters.md)
  * [`02` — Simulação Simbólica e Abstração Ternária {0, 1, X}](./phase-5/stage-13/02-symbolic-simulation-ternary-abstraction.md)
  * [`03` — Equivalência Sequencial (SEC) e Fronteiras de Ferramental](./phase-5/stage-13/03-sequential-equivalence-concepts.md)
  * [`04` — Ponte para Software: De Igualdade Booleana a Refinamento](./phase-5/stage-13/04-bridge-to-compiler-equivalence.md)
* **Entregável de Estudo:** Verificador de equivalência combinacional (*miter*) em Python + Z3/CaDiCaL e protótipo de simulador simbólico ternário `{0, 1, X}`.

### Estágio 14: *Translation Validation* e Compiladores Verificados (Alive2 e CompCert)

* **Módulos:**
  * [`01` — Compilação Certificada: Arquitetura do CompCert e CertiCoq](./phase-5/stage-14/01-certified-compilers-compcert-certicoq.md)
  * [`02` — Semântica do LLVM IR: UB, undef, poison e Refinamento](./phase-5/stage-14/02-llvm-ir-ub-undef-poison.md)
  * [`03` — Alive2: Bounded Translation Validation na Prática](./phase-5/stage-14/03-alive2-bounded-translation-validation.md)
  * [`04` — Fronteiras: Kernels de GPU e Transpilações Assistidas por LLMs](./phase-5/stage-14/04-gpu-kernels-and-llm-transpilation.md)
* **Entregável de Estudo:** Validação automática de passes de otimização em LLVM IR com **`alive-tv`**, `opt -tv` e `clang -tv`, incluindo reprodução de *miscompilations* documentadas.

---

## Fase 6: Síntese Formal e Projeto Integrador Final *(Semanas 29–32)*

*Foco: Inverter o fluxo tradicional gerando controladores reativos e rotinas de código corretos por construção, culminando num projeto integrador multi-paradigma.*

### Estágio 15: Síntese Reativa (LTL, GR(1) e Strix)

* **Módulos:**
  * [`01` — Jogos Infinitos de Dois Jogadores e Realizabilidade](./phase-6/stage-15/01-reactive-games-and-realizability.md)
  * [`02` — Complexidade LTL Geral (2EXPTIME) e Jogos de Paridade](./phase-6/stage-15/02-ltl-synthesis-complexity-and-parity-games.md)
  * [`03` — Fragmento GR(1), Cálculo-μ e Especificação no Spectra](./phase-6/stage-15/03-gr1-synthesis-and-spectra.md)
  * [`04` — Síntese LTL Geral Moderna no Strix (Owl) e TSL](./phase-6/stage-15/04-strix-owl-and-tsl.md)
* **Entregável de Estudo:** Síntese de um controlador reativo *assume-guarantee* no **Spectra** (incluindo diagnóstico de irrealizabilidade) e síntese de especificação LTL geral via **Strix**.

### Estágio 16: Síntese de Programas (SyGuS) e Projeto Integrador Final (*Capstone*)

* **Módulos:**
  * [`01` — Formulação SyGuS: Lógica de 2.ª Ordem e Gramáticas (CFG)](./phase-6/stage-16/01-sygus-formulation-and-cfgs.md)
  * [`02` — Ciclo Indutivo CEGIS e Solution Fitting](./phase-6/stage-16/02-cegis-and-solution-fitting.md)
  * [`03` — cvc5 (SyGuS-IF), Rosette e Impacto da Formulação (#10578)](./phase-6/stage-16/03-cvc5-sygus-and-rosette-sketching.md)
  * [`04` — Projeto Integrador Final (Capstone): Pipeline Multi-Paradigma](./phase-6/stage-16/04-capstone-multi-paradigm-verification.md)
* **Entregável de Estudo / Capstone:** Síntese de rotinas via **cvc5 (SyGuS-IF)** e **Rosette**, seguida do **Projeto Integrador Final** (Semana 32) unindo especificação concorrente (TLA+), verificação de código C/Rust (Frama-C + CBMC ou Kani + Verus/Creusot), validação de equivalência (Alive2) ou síntese auxiliar, e relatório completo de assunções (*Assurance Case*).
