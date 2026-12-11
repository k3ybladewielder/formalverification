# Cronograma de Execução em 32 Semanas (10–15 h/semana)

[Voltar para Visão Geral](./README.md) | [Syllabus Completo](./syllabus.md)

Este cronograma distribui os **16 Estágios** e as **6 Fases** ao longo de **32 semanas** (ritmo padrão de 10 a 15 horas semanais; ajustável para 16 semanas a tempo inteiro ou 64 semanas em regime ligeiro).

## Cadência Semanal Recomendada

* **Bloco 1 — Fundamentos Teóricos (35–40% | ~4–5 h):** Leitura das referências primárias, estudo das definições formais e resolução manual de exemplos pequenos.
* **Bloco 2 — Laboratório e Especificação (40–45% | ~4–6 h):** Escrita de fórmulas (SMT-LIB, TPTP), contratos (Dafny, ACSL), provas (Lean 4/Rocq), modelos (TLA+, Promela, UPPAAL) ou código verificado.
* **Bloco 3 — Depuração, Sanidade e Documentação (20% | ~2–4 h):** Inspeção de contraexemplos, testes de consistência de axiomas, afinação de alarmes e registo das hipóteses da *Trusted Computing Base* (TCB).

---

## Calibração Laboratorial (Lacunas Documentais Explícitas)

1. **Astrée e SpaceEx:** As fontes base não incluem guiões operacionais dessas ferramentas proprietárias/especializadas; a prática usa equivalentes abertos com a mesma fundamentação matemática (**Frama-C/Eva** e **UPPAAL**) [4, 11].
2. **UPPAAL SMC e Monte Carlo:** As fontes cobrem a teoria de sistemas estocásticos temporizados e cadeias de Markov sem documentar o módulo UPPAAL SMC; o estudo é conduzido conceptualmente via Baier & Katoen [13].
3. **Equivalência Sequencial (SEC) em Hardware:** Como o material detalha equivalência combinacional e simulação simbólica [4], a prática concentra-se em **Translation Validation** em compiladores (**Alive2**) [15].

---

## Fase 1: Fundamentos Lógicos, Decidibilidade e Tipos Dependentes (Semanas 1–4)

| Semana | Estágio | Foco Teórico e Laboratorial | Entregável & Validação |
| :--- | :--- | :--- | :--- |
| **Sem 1** | **Estágio 01 (Parte 1)** | Lógica proposicional, conectivos, tautologias, NNF/CNF, transformação de Tseitin e cálculo de resolução proposicional [4, 18]. | Reduções CNF/Tseitin e provas manuais por refutação em problemas combinatórios pequenos. |
| **Sem 2** | **Estágio 01 (Parte 2)** | Codificação booleana de circuitos/controlo e fronteira teórica entre sistemas finitos (decidíveis) e infinitos (indecidíveis) [1, 4]. | Circuito combinacional em CNF e matriz classificando problemas no espectro da verificação. |
| **Sem 3** | **Estágio 02 (Parte 1)** | FOL com igualdade, símbolos interpretados vs. não interpretados, Skolemização, algoritmo de unificação (MGU) e configuração Lean 4 / Rocq [19, 20]. | Traço manual de unificação com *occurs check* e ambiente Lean 4 ou Rocq operacional. |
| **Sem 4** | **Estágio 02 (Parte 2)** | Programação funcional pura, tipos indutivos, isomorfismo de Curry–Howard ($\Pi$/$\Sigma$) e capítulos iniciais de *FP in Lean* / *SF Vol. 1* [20, 24, 36]. | **Marco da Fase 1:** Teoremas lógicos e funções puras sobre naturais e listas provadas sem `sorry`/`Admitted`. |

---

## Fase 2: Theorem Proving — Métodos Dedutivos e Prova de Teoremas (Semanas 5–12)

| Semana | Estágio | Foco Teórico e Laboratorial | Entregável & Validação |
| :--- | :--- | :--- | :--- |
| **Sem 5** | **Estágio 03 (Parte 1)** | Algoritmo CDCL (*two-watched literals*, 1-UIP, *backjumping*, VSIDS) e resolução em **MiniSat**, **Kissat** e **CaDiCaL** [5, 25]. | Problema combinatório (coloração/escalonamento) codificado em DIMACS CNF e resolvido no CaDiCaL/MiniSat. |
| **Sem 6** | **Estágio 03 (Parte 2)** | Arquitetura DPLL($T$), teorias SMT, **SMT-LIB**, APIs Python do **Z3** e **cvc5**, **Bitwuzla** e fragilidade com quantificadores [1, 5, 6]. | Scripts SMT-LIB (aritmética, *bit-vectors* 32-bit, *arrays*) e extração de contraexemplos via Z3 Python. |
| **Sem 7** | **Estágio 04 (Parte 1)** | ATP por refutação e saturação, resolução ordenada, superposição (KBO/LPO) e algoritmo *Given Clause* no **Vampire** e **E Prover** [5, 17, 19]. | Provas de teoremas algébricos em TPTP inspecionando clausificação e derivações. |
| **Sem 8** | **Estágio 04 (Parte 2)** | Arquitetura AVATAR e ALASCA no Vampire, busca de modelos finitos no **Mace4** e testes de sanidade sobre axiomas [6, 17, 31]. | Bateria de testes de sanidade (consistência contra `$false` e modelo não-trivial $|D| \ge 2$). |
| **Sem 9** | **Estágio 05 (Parte 1)** | Lógica de Hoare, cálculo $wp$/VCGen, paradigma *auto-active*, invariantes de ciclo e especificação em **Dafny** (*Program Proofs*) [5, 32, 33]. | Algoritmos clássicos (busca binária, partição) verificados com correção total em Dafny. |
| **Sem 10** | **Estágio 05 (Parte 2)** | Verificação em sistemas reais (**Frama-C/WP + ACSL**, **Why3**, **KeY**, **Verus/Creusot**) e estabilização via lemas [5, 26, 35]. | Funções C sobre ponteiros/arrays provadas no Frama-C/WP (ou Rust no Verus/Creusot). |
| **Sem 11** | **Estágio 06 (Parte 1)** | Núcleo lógico confiável (LCF/CIC/HOL), táticas em **Rocq** (*SF* Vols. 1–3) ou **Lean 4** (*TPiL*, *Mathematics in Lean*), **Isabelle/Sledgehammer** e **Agda** [5, 20, 24]. | Provas interativas de propriedades de linguagens/estruturas sem lacunas. |
| **Sem 12** | **Estágio 06 (Parte 2)** | Indução estrutural avançada e infraestrutura de verificação de software em escala (e.g., SymM, Anneal) [5, 24, 27]. | **Marco da Fase 2:** Prova formal completa de ordenação (`Sorted` + `Permutation`) ou BST em Rocq/Lean 4. |

---

## Fase 3: Model Checking — Verificação de Modelos (Semanas 13–20)

| Semana | Estágio | Foco Teórico e Laboratorial | Entregável & Validação |
| :--- | :--- | :--- | :--- |
| **Sem 13** | **Estágio 07 (Parte 1)** | Sistemas de Transição, concorrência por intercalação, *safety* vs. *liveness* (Alpern–Schneider) e justiça (*fairness*) fraca/forte [14, 38]. | Modelo $TS$ de exclusão mútua e classificação formal de 10 requisitos temporais. |
| **Sem 14** | **Estágio 07 (Parte 2)** | Lógicas temporais **LTL** ($X, U, \Box/G, \Diamond/F$) e **CTL**, Autómatos de Büchi e busca de ciclos de aceitação (*Nested DFS*) [8, 38]. | Construção manual de NBA $\mathcal{A}_{\neg\varphi}$ e produto $TS \otimes \mathcal{A}_{\neg\varphi}$ com contraexemplo. |
| **Sem 15** | **Estágio 08 (Parte 1)** | Busca explícita, Redução por Ordem Parcial (POR), linguagem **TLA+**, verificador **TLC** e estudo de caso industrial da **AWS** [5, 13, 38]. | Protocolo concorrente/distribuído modelado em TLA+ e verificado no TLC sob justiça. |
| **Sem 16** | **Estágio 08 (Parte 2)** | Modelagem de protocolos em **Promela** e verificação LTL/*deadlock* no **SPIN** com análise de contraexemplos [1]. | Protocolo com falha injetada detetada e corrigida no SPIN via trilha de contraexemplo. |
| **Sem 17** | **Estágio 09 (Parte 1)** | ROBDDs canónicos, ordenamento de variáveis e verificação simbólica CTL/LTL/IC3 em **NuSMV / nuXmv** [1, 38]. | Modelo parametrizado escalável verificado no NuSMV/nuXmv comparando custo de BDDs. |
| **Sem 18** | **Estágio 09 (Parte 2)** | **Bounded Model Checking (BMC)** (Biere et al., 1999), indução-$k$, **CBMC**, **JBMC**, **Kani**, **Apalache** e **SymbiYosys** [5, 38]. | Verificação direta de código C e Rust com CBMC (`--unwinding-assertions`) e Kani. |
| **Sem 19** | **Estágio 10 (Parte 1)** | Abstração de predicados, ciclo **CEGAR**, *Lazy Abstraction*, **Interpolação de Craig**, **BLAST** e **CPAchecker** [1]. | Verificação de programas C (estilo SV-COMP) no CPAchecker analisando refinamento da ARG. |
| **Sem 20** | **Estágio 10 (Parte 2)** | **Timed Model Checking** (**UPPAAL** / DBMs), **Hybrid MC** (hibridização conservativa) e **SMC** (cadeias de Markov) [4, 9, 12, 13]. | Modelo de tempo real (e.g., Fischer) verificado no UPPAAL + nota comparativa Híbrido/SMC. |

---

## Fase 4: Interpretação Abstrata e Análise Estática Escalável (Semanas 21–24)

| Semana | Estágio | Foco Teórico e Laboratorial | Entregável & Validação |
| :--- | :--- | :--- | :--- |
| **Sem 21** | **Estágio 11 (Parte 1)** | Cousot & Cousot (1977), reticulados completos, pontos fixos (Knaster–Tarski/Kleene), Conexões de Galois e *soundness* [3, 43]. | Analisador estático didático em Python sobre o domínio de Intervalos. |
| **Sem 22** | **Estágio 11 (Parte 2)** | Domínios não-relacionais vs. relacionais (Zonas, Octógonos, Poliedros), *widening*, *narrowing*, particionamento e subaproximação [1, 3, 43]. | Demonstração empírica de terminação com *widening* e ganho de precisão via *narrowing*. |
| **Sem 23** | **Estágio 12 (Parte 1)** | Contexto aeronáutico/Airbus e fluxo CLI do **Frama-C/Eva**: `-cpp-extra-args`, *stubs* ACSL, `-save`, **RTE** e afinação de precisão [4, 11, 48, 49]. | Relatório de redução de alarmes RTE em módulo C crítico usando Eva + GUI para inspeção. |
| **Sem 24** | **Estágio 12 (Parte 2)** | Sinergia **Eva + WP** para alarmes residuais e analisadores industriais de escala (**Meta Infer**, **CodeContracts**, **NASA IKOS**) [11, 41, 50, 51]. | **Marco da Fase 4:** Código C provado livre de RTE com Eva+WP e execução prática do Infer/IKOS. |

---

## Fase 5: Verificação de Equivalência (Semanas 25–28)

| Semana | Estágio | Foco Teórico e Laboratorial | Entregável & Validação |
| :--- | :--- | :--- | :--- |
| **Sem 25** | **Estágio 13 (Parte 1)** | Equivalência Combinacional (CEC), prova de tautologia $P_n \Leftrightarrow P_0$ e construção de circuitos *miter* [4]. | Verificador *miter* em Python + SAT/SMT para circuitos combinacionais otimizados. |
| **Sem 26** | **Estágio 13 (Parte 2)** | Simulação simbólica com abstração ternária (`0, 1, X`), conceitos de SEC e transição para equivalência em compiladores [4, 15]. | Simulador simbólico-ternário simples e nota técnica ligando CEC/STE a compiladores. |
| **Sem 27** | **Estágio 14 (Parte 1)** | Compiladores certificados (**CompCert**, **CertiCoq**) vs. *Translation Validation*; semântica do LLVM IR (UB, `undef`, `poison`) e **Alive2** [15, 16, 52]. | Validação de transformações LLVM IR com `alive-tv`, `opt -tv` e `clang -tv`. |
| **Sem 28** | **Estágio 14 (Parte 2)** | Estudos de caso reais de *miscompilations* no LLVM, arquitetura do CompCert e equivalência em *kernels* de GPU / transpilações LLM [15, 16]. | **Marco da Fase 5:** Reprodução e análise de *miscompilations* reais detetadas pelo Alive2. |

---

## Fase 6: Síntese Formal e Projeto Integrador Final (Semanas 29–32)

| Semana | Estágio | Foco Teórico e Laboratorial | Entregável & Validação |
| :--- | :--- | :--- | :--- |
| **Sem 29** | **Estágio 15 (Parte 1)** | Síntese reativa como jogo infinito de 2 jogadores, realizabilidade e fragmento **GR(1)** ($\mu$-cálculo $O(mn|S|^2)$) no **Spectra** [8, 40, 55, 56]. | Controlador reativo sintetizado no Spectra e diagnóstico de especificação irrealizável. |
| **Sem 30** | **Estágio 15 (Parte 2)** | Síntese LTL geral (2EXPTIME-completa), jogos de paridade concorrentes no **Strix (Owl)** e síntese com dados (**TSL**) [5, 57, 58, 63]. | Controlador LTL sintetizado via Strix a partir de padrões fora de GR(1). |
| **Sem 31** | **Estágio 16 (Parte 1)** | **SyGuS** ($\exists f \forall \vec{x}. P[f, \vec{x}]$ + CFG), ciclo **CEGIS**, *solution fitting* no **cvc5** e *sketching* no **Rosette** (`#10578`) [7, 25, 59, 61, 62]. | Síntese em `SyGuS-IF` (cvc5) e Rosette comparando tempo de execução por formulação. |
| **Sem 32** | **Estágio 16 (Parte 2)** | **Projeto Integrador Final (*Capstone*):** integração multi-paradigma num componente crítico real e documentação de garantias [41]. | **Marco Final:** TLA+ + Frama-C/CBMC (ou Kani/Verus) + Alive2/SyGuS + *Assurance Case* documentado. |
