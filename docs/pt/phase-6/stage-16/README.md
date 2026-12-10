# Estágio 16: Síntese de Programas (SyGuS) e Projeto Integrador Final (*Capstone*)

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma](../../schedule.md)

---

## Por Que Este Estágio Importa

Enquanto o Estágio 15 sintetizou **controladores reativos** sobre sequências temporais infinitas, o **Estágio 16 (Semanas 31–32)** aplica a síntese formal diretamente ao **código de programas** — gerando funções aritméticas, invariantes de laços e rotinas *branchless* de alta performance (*bit-twiddling*, *superoptimization*) provadamente corretas para **todas** as entradas possíveis [7, 41, 59, 60] — e encerra as 32 semanas do currículo com o **Projeto Integrador Final (*Capstone*)** [41].

Na **Semana 31**, estudamos o paradigma **SyGuS (*Syntax-Guided Synthesis*)**, que combina uma especificação matemática em lógica de segunda ordem ($\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$) com uma restrição estrutural dada por uma **Gramática Livre de Contexto (CFG)** $G$ [7, 59, 60]. Vemos como o ciclo **CEGIS**, o ***solution fitting*** no **cvc5** e o ***sketching*** no **Rosette** resolvem esse problema — e por que a escolha da formulação pode reduzir o tempo de síntese de **1,5 horas para ~2 segundos** (caso `#10578`) [7, 61, 62]. Na **Semana 32**, o **Capstone** integra todas as cinco grandes áreas do curso num único componente crítico documentado por um ***Assurance Case*** e uma **TCB** auditável [5, 11, 15, 41].

| Abordagem | O Que o Engenheiro Escreve | Motor / Algoritmo | Melhor Caso de Uso |
| :--- | :--- | :--- | :--- |
| **SyGuS (`cvc5`)** | Spec $\forall \vec{x}.\, P[f, \vec{x}]$ + Gramática CFG $G$ | CEGIS + Unificação + *Solution Fitting* [7, 59] | Truques de bits, invariantes (`synth-inv`), funções aritméticas |
| ***Sketching* (`Rosette`)** | Esqueleto em Racket + buracos `choose` + `assert` | Execução simbólica parcial + solver SMT [61] | Rotinas com estrutura conhecida mas constantes/ramos incertos [62] |
| **Capstone (Semana 32)** | TLA+ + C/Rust verificado + Alive2/SyGuS | Pipeline multi-paradigma + *Assurance Case* [41] | Componentes críticos reais de ponta a ponta [5, 41] |

---

## Pré-requisitos e Guia Rápido de Símbolos

Este estágio conecta a lógica SMT (Estágio 3), os invariantes de Hoare (Estágio 5), o *model checking* em TLA+/CBMC/Kani (Fases 3–4) e a equivalência no Alive2 (Estágio 14). A tabela abaixo resume os símbolos e conceitos-chave:

| Símbolo / Termo | Leitura em Português | Papel no Estágio 16 |
| :--- | :--- | :--- |
| $\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$ | "Existe função $f$ tal que para toda entrada $\vec{x}$ vale $P$" | Consulta de síntese em **lógica de 2.ª ordem** [7, 60] |
| $G$ e $L(G)$ | Gramática Livre de Contexto ($G$) e sua linguagem ($L(G)$) | Define os blocos sintáticos permitidos para construir $f$ [7, 60] |
| **CEGIS** | *Counter-Example Guided Inductive Synthesis* | Ciclo alternado entre *Learner* (propõe $f_t$) e *Verifier* (acha $\vec{x}^*$) [25, 61] |
| $E_t$ e $\vec{x}^*$ | Conjunto finito de exemplos ($E_t$) e contraexemplo ($\vec{x}^*$) | Pontos de teste acumulados até o *Verifier* retornar `UNSAT` [25, 61] |
| `choose` / `??` | Buracos simbólicos de escolha (*sketching*) | Lacunas num esqueleto de programa preenchidas pelo **Rosette** [7, 61] |
| $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Programa alvo refina programa fonte | Critério do **Alive2** na Etapa 3 do *Capstone* [15, 16] |
| **TCB** | *Trusted Computing Base* (Base Confiável) | Conjunto mínimo de componentes cuja correção é *assumida* sem prova [5, 15] |

```mermaid
flowchart LR
    SyGuS["Formulação SyGuS (Spec Semântica + CFG)"] --> CEGIS["Ciclo CEGIS (Learner <-> Verifier SMT)"]
    Rosette["Rosette Sketching (define-symbolic / choose)"] --> SMT["Solver Subjacente (Z3 / cvc5)"]
    CEGIS --> CodeSynth["Rotina Sintetizada Correta por Construção"]
    SMT --> CodeSynth
    TLA["Etapa 1: TLA+ / UPPAAL (Protocolo)"] --> CodeVer["Etapa 2: Frama-C + CBMC ou Kani + Verus"]
    CodeSynth -.->|"Sub-rotina Branchless"| CodeVer
    CodeVer --> Equiv["Etapa 3: Alive2 (alive-tv) ou Síntese"]
    Equiv --> Cap["Etapa 4: Assurance Case e TCB (Semana 32)"]
```

---

## Índice de Tópicos

| # | Documento | Foco Teórico e Algorítmico | Impacto Prático e Ferramental |
| :--- | :--- | :--- | :--- |
| **01** | [Formulação SyGuS: Lógica de 2.ª Ordem e Gramáticas (CFG)](./01-sygus-formulation-and-cfgs.md) | $\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$, teoria $T$, papel da CFG $G$ e $L(G)$, combate a *overfitting* | Escrita de problemas completos em **SyGuS-IF** (`synth-fun`, `synth-inv`, `constraint`) para `LIA` e `BV` [7, 54, 59, 60] |
| **02** | [Ciclo Indutivo CEGIS e *Solution Fitting*](./02-cegis-and-solution-fitting.md) | Eliminação de $\exists\forall$ via *Learner* + *Verifier* SMT, traçado de 4 iterações, unificação e ***solution fitting*** | Como o **cvc5** encontra candidatos em $L(G)$ e prova correção universal via `UNSAT` [7, 25, 59, 61] |
| **03** | [cvc5 (SyGuS-IF), Rosette e Impacto da Formulação (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md) | *Solver-aided programming* e *sketching* (`choose`), execução simbólica e análise do caso **`#10578`** | Exemplos executáveis em **cvc5 (`--lang=sygus2`)** e **Rosette** (~2 s vs. 1,5 h) [7, 59, 61, 62] |
| **04** | [Projeto Integrador Final (*Capstone*): Pipeline Multi-Paradigma](./04-capstone-multi-paradigm-verification.md) | Arquitetura completa de *Ring Buffer* em 4 etapas (TLA+, Frama-C/CBMC ou Kani/Verus, Alive2/SyGuS, **TCB**) | Guia passo a passo da Semana 32 (*Assurance Case*), trilhos pós-curso e conferências [5, 15, 23, 41] |

---

## Plano Semanal (Semanas 31 e 32)

* **Semana 31 — Síntese de Programas (SyGuS, CEGIS e Rosette):**
  * Ler os módulos **01**, **02** e **03**, compreendendo por que a CFG $G$ evita tabelas *lookup* gigantes e acompanhando passo a passo o ciclo CEGIS até `UNSAT` [7, 60].
  * Instalar e executar **`cvc5`** (`--lang=sygus2`) e **Racket + Rosette** (`#lang rosette`) em problemas de `LIA`, invariantes (`synth-inv`) e *bit-twiddling* (`BV`), reproduzindo a diferença de formulação discutida em `#10578` [59, 62].
* **Semana 32 — Projeto Integrador Final (*Capstone*):**
  * Ler o módulo **04** e escolher um alvo único bem delimitado (ex.: *ring buffer* SPSC ou validador de pacotes binários) [41].
  * Executar as 4 etapas encadeadas (TLA+ $\to$ Frama-C/CBMC ou Kani/Verus $\to$ Alive2/SyGuS) e redigir o relatório ***Assurance Case*** com inventário explícito da **TCB** [5, 15, 41].

---

## Checklist do Entregável

- [ ] Escrever e executar 3 problemas `.sy` no **cvc5** (`--lang=sygus2`): uma função `LIA`, um `synth-inv` de laço e uma rotina `BV` livre de desvios [59, 60].
- [ ] Implementar um *sketch* em **Rosette** (`#lang rosette`) e comparar empiricamente o tempo de execução contra uma formulação SyGuS direta [61, 62].
- [ ] Concluir o **Capstone da Semana 32** com artefatos reproduzíveis das Etapas 1, 2 e 3 para o mesmo componente [41].
- [ ] Entregar o ***Assurance Case*** completo respondendo às 4 perguntas de auditoria (provado, assunções, correspondência modelo-código, **TCB**) [15, 41].

---

## Recomendações Práticas para Concluir o Currículo

1. **Mantenha a gramática CFG enxuta no SyGuS:** Sempre que um arquivo `.sy` sofrer *timeout*, corte operadores desnecessários ou migre para um *sketch* estrutural no **Rosette** [59, 62].
2. **Não pule a Etapa 4 do *Capstone*:** O valor de engenharia de um projeto multi-paradigma está na clareza com que você separa o que foi provado do que ficou na **TCB** [15, 41].
3. **Preserve todos os comandos e logs reproduzíveis:** Um *Assurance Case* profissional registra exatamente as versões das ferramentas (`cvc5`, `frama-c`, `cbmc`, `kani`, `alive-tv`) e as flags exatas usadas em cada etapa [41].

### Visão de Encerramento das 32 Semanas
Ao completar o Estágio 16, você terá percorrido todo o espectro da verificação formal moderna — da lógica proposicional (Estágio 1) e prova dedutiva/SMT (Estágios 2–6), passando por *Model Checking* e Interpretação Abstrata (Estágios 7–12) e equivalência de hardware/compiladores (Estágios 13–14), até chegar à síntese reativa, síntese de programas e integração multi-paradigma (Estágios 15–16). Esse repertório permite escolher o motor exato — ou combinar vários deles num mesmo *Assurance Case* — para qualquer sistema crítico real [1, 5, 41].

> [!NOTE]
> **Dica para o Capstone:** Comece escrevendo um modelo mínimo em TLA+ com apenas 2 ou 3 invariantes bem definidos, depois traduza o mesmo invariante para ACSL/Kani antes de adicionar otimizações ou rotinas sintetizadas [41].
> * **Ordem sugerida de execução:** (1) Feche a prova no TLC/Apalache $\to$ (2) Verifique o código em Frama-C/CBMC ou Kani/Verus $\to$ (3) Adicione a rotina sintetizada ou validação no Alive2 $\to$ (4) Preencha o *Assurance Case* e a TCB [5, 15, 41].

---

## Navegação

* **Subir:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma](../../schedule.md)
* **Começar a Ler:** [01 — Formulação SyGuS: Lógica de 2.ª Ordem e Gramáticas (CFG)](./01-sygus-formulation-and-cfgs.md)
* **Estágio Anterior:** [← Estágio 15: Síntese Reativa (LTL, GR(1) e Strix)](../stage-15/README.md)
* **Conclusão do Currículo:** [Syllabus Completo (Visão Integrada) →](../../syllabus.md)
