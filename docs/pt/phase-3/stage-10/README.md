# Estágio 10: Model Checking de Software (CEGAR), Tempo Real, Híbrido e Estocástico

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## Por que este estágio importa

Até ao Estágio 09, quase tudo o que verificámos tinha fronteiras rígidas e discretas: modelos finitos em TLA+/SPIN, circuitos digitais em NuSMV/SymbiYosys ou código C/Rust desenrolado até um número fixo `--unwind N` no CBMC/Kani. Mas o mundo real quebra essas fronteiras em **quatro direções**:

1. **Software com ciclos infinitos ou não-limitados:** um *driver* ou servidor em C corre um `while` cujo número de voltas depende de entradas externas — nenhum `--unwind N` fixo prova segurança total.
2. **Tempo físico contínuo ($\mathbb{R}_{\ge 0}$):** num protocolo de travagem ou rede industrial, não basta responder "eventualmente" — é preciso responder *em menos de 5 milissegundos*!
3. **Dinâmica física contínua ($\dot{x} = f(x)$):** drones, aviões e termostatos evoluem segundo equações diferenciais contínuas acopladas a saltos de software.
4. **Aleatoriedade e falhas estocásticas:** quando pacotes se perdem com probabilidade $0{,}05$, queremos saber se a fiabilidade excede $99{,}9\%$, não apenas se uma falha de probabilidade zero existe no grafo.

O **Estágio 10 (Semanas 19 e 20)** encerra a Fase 3 mostrando como o *Model Checking* conquista esses quatro territórios: **CEGAR com Interpolação de Craig** no **CPAchecker**, **Autómatos Temporizados e DBMs** no **UPPAAL**, **Autómatos Híbridos (hibridização conservativa)** e **Cadeias de Markov / Statistical Model Checking (SMC)** — respeitando explicitamente as lacunas documentais do plano de estudos relativamente a **SpaceEx** e **UPPAAL SMC** [1, 4, 9, 12, 13].

---

## Pré-requisitos e Guia de Símbolos

Este estágio baseia-se em BMC/SSA (Estágio 09), SMT (Fase 1) e lógicas temporais (Estágio 07). Consulte os símbolos novos abaixo:

| Símbolo / Termo | Nome | Como ler em português | Significado prático |
| :--- | :--- | :--- | :--- |
| CEGAR | *Counterexample-Guided Abstraction Refinement* | "Refinamento de abstração guiado por contraexemplos" | Ciclo automático: abstrair $\to$ checar $\to$ validar SMT $\to$ refinar [1] |
| ARG | *Abstract Reachability Graph* | "Grafo de alcançabilidade abstrata" | Árvore/grafo de estados abstratos construído pelo CPAchecker [1, 5] |
| $A \models I$, $I \land B \models \bot$ | Interpolante de Craig $I$ | "$A$ implica $I$, e $I$ contradiz $B$" | Explica *por que* um caminho espúrio é impossível só com variáveis vivas [1] |
| $c \in C$, $\dot{c} = 1$ | Relógio contínuo real | "Relógio que avança à velocidade exata do tempo ($1$ s/s)" | Variável real não-negativa usada em Autómatos Temporizados [9, 12] |
| DBM | *Difference Bound Matrix* | "Matriz de limites de diferenças ($c_i - c_j \le b_{ij}$)" | Estrutura matricial compacta que representa infinitos instantes no UPPAAL [12] |
| $\dot{x} = f(x)$ | Equação Diferencial (EDO) | "Taxa de variação instantânea de $x$ no tempo" | Modela física contínua (velocidade, temperatura) em Autómatos Híbridos [4, 9] |
| DTMC / CTMC / MDP | Modelos de Markov | "Cadeia Discreta / Contínua / Processo de Decisão" | Modelos com probabilidades, taxas exponenciais ou escolhas concorrentes [13, 38] |
| $\mathbb{P}_{\ge p}[\varphi]$ | Operador PCTL | "A probabilidade de $\varphi$ valer é pelo menos $p$" | Substitui `A` e `E` da CTL por limiares quantitativos [13, 38] |
| SPRT | Teste Sequencial de Wald | "Razão de verossimilhança sequencial" | Decide hipótese estatística parando assim que tiver confiança $(\alpha, \beta)$ [13] |

---

## Fluxo Conceitual do Estágio

```mermaid
flowchart LR
    CEGAR["01 — Software Infinito: CEGAR, Craig e ARG (CPAchecker)"] -->|"Adiciona Relógios Reais (c_dot = 1)"| TIMED["02 — Tempo Real: Autómatos Temporizados e DBMs (UPPAAL)"]
    TIMED -->|"Generaliza para Dinâmica x_dot = f(x)"| HYB["03 — Autómatos Híbridos e Hibridização Conservativa"]
    TIMED -->|"Adiciona Transições Aleatórias"| PROB["04 — Cadeias de Markov, PCTL e SMC (Monte Carlo + SPRT)"]
```

---

## Índice de Tópicos

| # | Documento | Foco Teórico e Algorítmico | Impacto em Verificação de Modelos |
| :--- | :--- | :--- | :--- |
| **01** | [Ciclo CEGAR, Lazy Abstraction e Interpolação de Craig (CPAchecker)](./01-cegar-and-craig-interpolation.md) | Por que `while` infinito precisa de abstração, ciclo completo CEGAR passo a passo em C, cálculo explícito do interpolante de Craig, refinamento local na ARG e `lock_protocol.c` | Prova programas C sem *unwind* fixo aprendendo invariantes automaticamente [1, 5] |
| **02** | [Autómatos Temporizados, Matrizes de Zonas (DBM) e UPPAAL](./02-timed-automata-and-uppaal.md) | Relógios $\dot{c}=1$, guardas, invariantes, matriz **DBM** $3\times 3$ passo a passo, **Protocolo de Fischer** completo e consultas TCTL no **UPPAAL** | Verifica prazos contínuos exatos sobre $\mathbb{R}_{\ge 0}$ de forma decidível [9, 12] |
| **03** | [Autómatos Híbridos e Hibridização Conservativa](./03-hybrid-automata-and-conservatism.md) | Fluxos $\dot{x}=f(x)$, fenómeno de **Zenão**, indecidibilidade, **hibridização conservativa**, poliedros/zonotopos/conjuntos polinomiais e **alerta documental do SpaceEx** | Sustenta verificação *sound* de sistemas ciberfísicos respeitando lacuna #1 [4, 9, 11] |
| **04** | [Sistemas Probabilísticos e Statistical Model Checking (SMC)](./04-probabilistic-and-statistical-mc.md) | DTMC, CTMC, MDP, PCTL, cálculo passo a passo de alcançabilidade, Monte Carlo + SPRT numérico e **alerta documental do UPPAAL SMC** | Analisa confiabilidade quantitativa respeitando lacuna #2 via Baier & Katoen [12, 13, 38] |

---

## Plano Semanal (Semanas 19 e 20)

* **Semana 19 — Software Model Checking com CEGAR (CPAchecker):**
  * Leia o módulo **01** [1, 5].
  * Rastreie à mão o ciclo CEGAR no programa C de 10 linhas e confirme as 3 propriedades do interpolante de Craig calculado.
  * Instale o **CPAchecker** (Java 17+), execute `--predicateAnalysis` em `lock_protocol.c`, inspecione `output/ARG.dot` / `Report.html` e depois injete o bug comentando `new_val++`.
* **Semana 20 — Tempo Real no UPPAAL + Estudo Híbrido e Estocástico:**
  * Leia os módulos **02**, **03** e **04** [4, 9, 12, 13, 38].
  * Instale o **UPPAAL**, modele o **Protocolo de Fischer** com $A=2, B=3$ (seguro) e depois quebre para $A=3, B=2$ ou $x \ge B$, analisando o traço temporizado no *Simulator*.
  * Resolva manualmente as equações lineares de alcançabilidade da DTMC de 4 estados (Módulo 04) e redija a nota comparativa final (DBMs exatos vs. hibridização conservativa vs. SMC).

---

## Calibração Documental do Estágio

| Área | Status Prático no Roteiro | Referências Base |
| :--- | :--- | :--- |
| **CEGAR em Software C** | Laboratório executável completo no **CPAchecker** | [1, 5] |
| **Tempo Real ($\dot{c}=1$)** | Laboratório executável completo no **UPPAAL** | [9, 12] |
| **Sistemas Híbridos** | Estudo teórico/comparativo (lacuna documental #1: sem guiões de **SpaceEx**) | [4, 9, 11] |
| **Probabilístico / SMC** | Estudo teórico/quantitativo (lacuna documental #2: sem guiões de **UPPAAL SMC**) | [13, 38] |

---

## Checklist do Entregável

Ao concluir este estágio, verifique se completou os itens abaixo [1, 9, 12, 13]:

- [ ] Tracei um ciclo CEGAR completo calculando manualmente o interpolante de Craig $I$ e executei o **CPAchecker** em C estilo SV-COMP inspecionando a ARG.
- [ ] Modelei e verifiquei o protocolo de Fischer no **UPPAAL** (`A[] not deadlock`, `A[] not (P1.CS and P2.CS)`), capturando um traço temporizado ao violar a relação $A < B$.
- [ ] Entendo por que o fenómeno de Zenão e taxas diferentes tornam autómatos híbridos indecidíveis e como a hibridização mantém *soundness* (e conheço a lacuna documental do SpaceEx).
- [ ] Calculei a probabilidade de alcançabilidade numa DTMC pequena, tracei um passo do SPRT e concluí a nota comparativa (respeitando a lacuna documental do UPPAAL SMC).

---

## Navegação

* **Topo:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Estágio Anterior:** [← Estágio 09: Symbolic Model Checking (BDDs e BMC)](../stage-09/README.md)
* **Começar Leitura:** [01 — Ciclo CEGAR, Lazy Abstraction e Interpolação de Craig](./01-cegar-and-craig-interpolation.md)
* **Próxima Fase / Estágio:** [Fase 4 — Estágio 11: Teoria das Aproximações Semânticas e Domínios Abstratos →](../../phase-4/stage-11/README.md)
