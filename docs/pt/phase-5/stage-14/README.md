# Estágio 14: *Translation Validation* e Compiladores Verificados (Alive2 e CompCert)

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma de 32 Semanas](../../schedule.md)

---

## Por que este estágio importa

Suponha que você provou formalmente em Dafny, Frama-C ou Rocq que um algoritmo crítico não tem estouros de *buffer* nem erros lógicos (Fases 2–4). Resta uma vulnerabilidade silenciosa na sua *Trusted Computing Base* (TCB): **o compilador** [15]. Compiladores industriais modernos como GCC e LLVM contêm milhões de linhas de C++ com centenas de passes de otimização escritos por humanos — e acumulam bugs de compilação (*miscompilations*) em que um código-fonte 100% correto é transformado num binário com comportamento errado [15, 16].

Como não existe uma especificação funcional simples do zero para "o que um programa C arbitrário otimizado faz", verificamos compiladores comparando o programa antes e depois da compilação ($P_{\text{src}} \rightsquigarrow P_{\text{tgt}}$) sob a relação de refinamento $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ [15]. Este estágio domina os dois caminhos complementares da engenharia moderna: **Compilação Certificada** (**CompCert** e **CertiCoq**, provados em Rocq) e ***Translation Validation* Automática** (**Alive2** sobre **LLVM IR**), fechando o ciclo com *kernels* paralelos de GPU e certificação de código traduzido por LLMs [5, 15, 16, 52].

---

## Pré-requisitos e Guia de Símbolos

Este estágio baseia-se no conceito de refinamento semântico ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) introduzido no [módulo 04 do Estágio 13](../stage-13/04-bridge-to-compiler-equivalence.md) e nos fundamentos de Z3 (Estágio 3) e Rocq (Estágios 2 e 6). Todo o vocabulário de LLVM IR, SSA e arquitetura de compiladores é explicado do zero.

| Símbolo / Termo | Nome | Como ler em português |
| :--- | :--- | :--- |
| $P_{\text{src}} \rightsquigarrow P_{\text{tgt}}$ | Passo de compilação / otimização | "O compilador transforma o programa fonte $P_{\text{src}}$ no programa alvo $P_{\text{tgt}}$" |
| $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Refinamento semântico | "Todo comportamento possível de $P_{\text{tgt}}$ é permitido por $P_{\text{src}}$ (e $P_{\text{tgt}}$ não cria UB novo)" |
| `(val, np)` | Codificação de valor no Alive2 | "Par formado pelo valor em bits `val` e pelo booleano `np` (`true` = não é `poison`)" |
| `nsw` / `nuw` / `exact` | Flags de otimização LLVM | "Anotações que prometem ausência de *overflow* com sinal, sem sinal ou resto; violá-las gera `poison`" |
| `undef` / `poison` | Indeterminação / Erro diferido | "`undef` escolhe bits novos a cada leitura; `poison` propaga erro até ser observado e virar UB" |
| `freeze %x` | Congelamento de valor | "Transforma `undef`/`poison` num único valor concreto arbitrário, porém fixo" |
| $\mathcal{R}$ | Relação de acoplamento / simulação | "Invariante que liga o estado da IR fonte ao estado da IR alvo a cada passo" |

---

## Visão Geral e Fluxo do Estágio

```mermaid
flowchart TD
    Src["Programa Fonte P_src (C / Gallina / LLVM IR)"] --> Strat{"Estrategia de Garantia"}
    Strat -->|"Prova Estatica do Compilador (Uma Vez por Todas)"| Cert["Compilador Certificado: CompCert / CertiCoq (Rocq)"]
    Cert -->|"Clight -> Cminor -> RTL -> Assembly"| Bin1["Codigo Alvo Garantido (x86 / ARM / RISC-V / Wasm)"]
    Strat -->|"Validacao por Execucao de Passe (A Posteriori)"| Opt["Compilador Industrial: LLVM / Clang (-O2)"]
    Opt -->|"P_src ~> P_tgt"| TV["Alive2 (alive-tv / opt -tv / clang -tv)"]
    TV -->|"Refinamento Ptgt <= Psrc em Z3 (Bounded)"| Res{"Valido para Todo Estado?"}
    Res -->|"UNSAT"| Valid["Transformation seems to be correct!"]
    Res -->|"SAT"| CEX["Contraexemplo Concreto de Miscompilation"]
```

---

## Índice de Tópicos

| # | Documento | Foco Central | Impacto Prático e Entregável |
| :--- | :--- | :--- | :--- |
| **01** | [Compilação Certificada: Arquitetura do CompCert e CertiCoq](./01-certified-compilers-compcert-certicoq.md) | Estágios do **CompCert** (*Clight* $\to$ *Cminor* $\to$ *RTL* $\to$ *Assembly*), diagramas de simulação (*forward/backward*), **CertiCoq** e por que o LLVM não pode ser reescrito em Rocq | Matriz de decisão entre CompCert, CertiCoq e LLVM + Alive2 [15] |
| **02** | [Semântica do LLVM IR: UB, `undef`, `poison` e Refinamento](./02-llvm-ir-ub-undef-poison.md) | Formato SSA do LLVM IR, diferença linha a linha entre **UB imediato**, `undef`, `poison` e `freeze`, e tabela completa de refinamento | Leitura rigorosa de `.ll` detetando introdução de UB e vazamento de `poison` [15, 16, 52] |
| **03** | [Alive2: *Bounded Translation Validation* na Prática](./03-alive2-bounded-translation-validation.md) | Codificação de memória finita, *bounded unrolling* e refinamento em Z3; 4 arquivos `.ll` executáveis no `alive-tv`, mais `opt -tv` e `clang -tv` | Reprodução de *miscompilations* reais (`nsw`, `select`/`and`, divisão especulativa) e inspeção de `-O2` [15, 16, 52] |
| **04** | [Fronteiras: *Kernels* de GPU e Transpilações Assistidas por LLMs](./04-gpu-kernels-and-llm-transpilation.md) | Execução SIMT, barreiras (`__syncthreads()`), *shared memory* e *data races* em GPU; *translation validation* como oráculo determinístico para transpilações C $\to$ Rust por LLMs | Arquitetura neuro-simbólica LLM + Alive2 e síntese final da Fase 5 [5, 15] |

---

## Plano Semanal (Semanas 27 e 28)

* **Semana 27 — Semântica do LLVM IR e Alive2 na Prática:**
  * **Dias 1–2:** Ler os módulos `02` e `03` do zero; traçar à mão a propagação de `undef`, `poison` e `freeze` nos exemplos em C/LLVM IR e verificar cada linha da fórmula de refinamento no Z3 [15, 16, 52].
  * **Dias 3–4:** Instalar/executar `alive-tv` nos 4 arquivos `.ll` do módulo `03` (otimização válida, bug de `nsw`, bug de `select`/`and` com correção por `freeze` e divisão especulativa) analisando os contraexemplos retornados pelo Z3 [15, 16].
  * **Dia 5:** Rodar `opt -load-pass-plugin=... -passes="tv<instcombine>"` e `default<O2>` em funções C pequenas compiladas com `-Xclang -disable-O0-optnone`, inspecionando os relatórios gerados [15].
* **Semana 28 — CompCert, CertiCoq e Fronteiras Modernas:**
  * **Dias 1–2:** Ler o módulo `01`; acompanhar o rebaixamento completo *Clight* $\to$ *Cminor* $\to$ *RTL* $\to$ *LTL* $\to$ *Assembly*, traçar um diagrama de simulação manual para propagação de constantes e entender por que o LLVM não pode ser reescrito em Rocq [15].
  * **Dias 3–4:** Reproduzir 2 estudos de caso históricos de *miscompilations* de Lopes & Regehr [15, 16] e estudar o módulo `04` sobre barreiras/*data races* em *kernels* GPU e validação determinística de transpilações C $\to$ Rust geradas por LLMs [5, 15].
  * **Dia 5:** Consolidar a matriz comparativa (CompCert vs. CertiCoq vs. LLVM + Alive2) e o relatório de *miscompilations*.

---

## Como Navegar Entre Os Módulos

1. **Se você nunca leu LLVM IR ou SSA:** Leia o módulo `02` com calma antes de rodar o `alive-tv` no módulo `03`; entender `poison` vs. `undef` evita 90% da confusão nos contraexemplos do Z3.
2. **Para conectar teoria e prática industrial:** O módulo `01` explica a garantia máxima *a priori* (CompCert/CertiCoq), enquanto os módulos `02`–`04` mostram a verificação pragmática usada hoje sobre LLVM, GPUs e LLMs [5, 15].

---

## Resumo Rápido de Comandos do Estágio

```bash
# Validar um par @src/@tgt num arquivo .ll isolado
alive-tv arquivo.ll

# Gerar LLVM IR otimizavel a partir de C (sem a trava optnone)
clang -O0 -Xclang -disable-O0-optnone -emit-llvm -S exemplo.c -o exemplo.ll

# Validar passes reais do LLVM usando o plugin tv.so
opt -load-pass-plugin=/caminho/para/tv.so -passes="tv<instcombine>" exemplo.ll -o /dev/null
```

---

## Checklist do Entregável

- [ ] Execução e análise comentada no `alive-tv` de otimizações válidas e *miscompilations* envolvendo `nsw`/`poison`, `select`/`and` (com correção via `freeze`) e divisão especulativa [15, 16].
- [ ] Validação de passes reais do LLVM (`instcombine` e `-O2`) via `opt -tv` / `clang -tv` em funções C [15].
- [ ] Relatório de 2 *miscompilations* documentadas e quadro comparativo de engenharia entre **CompCert**, **CertiCoq** e **LLVM + Alive2** [15, 16].

---

## Navegação

* **Anterior:** [Estágio 13: Equivalência Combinacional, Simulação Simbólica e Transição para Software ←](../stage-13/README.md)
* **Acima:** [Visão Geral do Roadmap](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Começar Leitura:** [01 — Compilação Certificada: Arquitetura do CompCert e CertiCoq](./01-certified-compilers-compcert-certicoq.md)
* **Próxima Fase:** [Estágio 15: Síntese Reativa (LTL, GR(1) e Strix) →](../../phase-6/stage-15/README.md)
