# Estágio 12: Ferramentas Industriais de Análise Estática (Frama-C/Eva, Infer e IKOS)

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma](../../schedule.md)

---

## Por que este estágio importa

No Estágio 11, construímos a matemática dos reticulados completos, Conexões de Galois, domínios numéricos e *widening*/*narrowing* sobre variáveis matemáticas ideais [3, 43]. Mas código **C e C++ real** não opera sobre inteiros matemáticos infinitos $\mathbb{Z}$: ele manipula bytes em memória, ponteiros, aritmética de largura fixa (32/64 bits com *overflow* indefinido), *casts*, *unions*, bibliotecas externas sem código-fonte e milhões de linhas espalhadas por dezenas de cabeçalhos [11, 48].

Em sistemas críticos como os controladores de voo da **Airbus (A380)** e *software* espacial, um único erro em tempo de execução (*Runtime Error* — RTE) pode ser catastrófico [4, 48]. O analisador comercial **Astrée** provou que a interpretação abstrata escala a centenas de milhares de linhas em aviação; como as fontes deste currículo não incluem manuais operacionais dessa ferramenta proprietária, este estágio adota a plataforma aberta equivalente **Frama-C/Eva** [4, 11], integrando-a ao provador dedutivo **WP** [50] e contrastando-a com motores industriais em escala corporativa e aeroespacial (**Meta Infer**, **CodeContracts/Clousot** e **NASA IKOS**) [41, 51].

---

## Pré-requisitos e Guia de Símbolos

Pressupõe-se domínio dos conceitos do Estágio 11 (sobreaproximação, *join* $\sqcup^\sharp$, *meet* $\sqcap^\sharp$, *widening* $\nabla$, *narrowing* $\triangle$, Octógonos) e noções básicas de compilação em C (`gcc`, `#include`, ponteiros e `struct`). Todos os termos de ABI, ACSL e análise industrial são explicados do zero nos módulos abaixo:

| Termo / Símbolo | Significado Técnico | Como ler / Interpretar na Prática |
| :--- | :--- | :--- |
| **ABI C / `-machdep`** | *Application Binary Interface* / arquitetura alvo | Define quantos bytes têm `int`, `long` e ponteiros (ex.: `x86_64` vs. `arm_eabi`) e *endianness* |
| **RTE (*Runtime Error*)** | Erro em tempo de execução / *Undefined Behavior* | Divisão por zero, *signed overflow*, ponteiro inválido, acesso fora de *array*, *shift* inválido [11, 48] |
| **`cvalue` / `ival`** | Domínio base do Eva (região + deslocamento) | Representa cada ponteiro como `(base, offset)` onde `offset` é intervalo + congruência (`ival`) [11] |
| ***Stub* ACSL** | Contrato substituto `/*@ requires; assigns; ensures; */` | Descreve memória modificada e retorno de funções externas sem código-fonte disponível [49] |
| **`-eva-slevel N`** | Orçamento de particionamento de estados | Mantém até $N$ estados abstratos separados por ponto antes de fundi-los com $\sqcup^\sharp$ [11, 49] |
| **`Valid` / `Unknown` / `Invalid`** | Estados de propriedade no Frama-C | `Valid` = provado seguro; `Unknown` = alarme (bug ou falso alarme); `Invalid` = erro certo [11] |
| **WP (*Weakest Precondition*)** | Motor dedutivo SMT do Frama-C (via Why3) | Descarrega alarmes residuais não-lineares ou quantificados ($\forall k$) usando Alt-Ergo/Z3 [11, 50] |
| **Bi-abdução (*Bi-Abduction*)** | Abdução + *Frame Inference* (Meta Infer) | Infere automaticamente pré-condição de *heap* necessária e memória restante intacta, sem anotações [51] |

---

## Diagrama de Arquitetura e Fluxo Operacional

```mermaid
flowchart LR
    CodeC["Codigo C Critico + Headers"] -->|"1. CLI Prep (-cpp-extra-args, -machdep, Stubs ACSL, -save)"| Session["Sessao Normalizada (.sav)"]
    Session -->|"2. Plugin RTE (-rte)"| Asserts["Assercoes ACSL de Seguranca (Div0, Overflow, Ponteiros, Arrays)"]
    Asserts -->|"3. Eva (-eva, -eva-slevel, Octagon/Gauges)"| Status{"Estado das Propriedades"}
    Status -->|"Valid (~95-99%)"| Safe["Provado Livre de RTE (Sound)"]
    Status -->|"Invalid"| Bug["Erro Real Encontrado"]
    Status -->|"Unknown (Alarme Residual)"| WP["4. Plugin Dedutivo WP (Alt-Ergo / Z3 / cvc5)"]
    WP -->|"Descarrega Obrigacoes sem Circularidade"| Safe
    Scale["Escala Corporativa e Aeroespacial C++/Java/.NET"] -.->|"Alternativas Arquiteturais"| Tools["Meta Infer (Bi-abducao) / CodeContracts / NASA IKOS (LLVM IR)"]
```

---

## Índice de Tópicos

| # | Documento | Foco Ferramental e Arquitetural | Impacto na Engenharia Crítica e em Escala |
| :--- | :--- | :--- | :--- |
| **01** | [Contexto Aeronáutico e Arquitetura do Frama-C/Eva](./01-frama-c-eva-architecture.md) | Airbus A380, lacuna explícita do **Astrée**, ABI C, `cvalue`/`ival` (base + offset em bits), sensibilidade ao contexto/caminho e poda de ramos mortos | Mostra como a teoria do Estágio 11 é adaptada para ponteiros, `struct`, *casts* e semântica binária real do C [4, 11, 47, 48] |
| **02** | [Fluxo CLI, Stubs ACSL, Plugin RTE e Afinação do Eva](./02-eva-cli-rte-and-tuning.md) | Tutorial completo com código C real: `-cpp-extra-args`, escrita de *stub* ACSL, `-save`, asserções exatas do `-rte`, `-eva` antes vs. depois de `-eva-slevel` e `octagon,gauges` | Pipeline reprodutível passo a passo para isolar código embarcado e eliminar falsos alarmes mantendo *soundness* [11, 48, 49] |
| **03** | [Sinergia Híbrida: Eva + WP para Alarmes Residuais](./03-hybrid-eva-and-wp.md) | Limites dos domínios numéricos, passagem de testemunhos Eva $\to$ WP sem circularidade, `-report` consolidado e ponte de modelos de memória (`cvalue` vs. `Typed`) | Combina automação de ~95–99% do Eva com força lógica SMT do WP para fechar 100% das propriedades críticas [11, 35, 50] |
| **04** | [Análise em Grande Escala: Meta Infer, CodeContracts e NASA IKOS](./04-industrial-analyzers-infer-ikos.md) | Análise composicional e incremental, **bi-abdução** passo a passo em Lógica de Separação, exemplos reais de `infer run` e `ikos` (LLVM IR), e CodeContracts/Clousot | Contrasta verificação *whole-program* aeronáutica com análises em segundos para CI/CD de dezenas de milhões de linhas [3, 41, 51] |

---

## Plano Semanal (Semanas 23 e 24)

* **Semana 23 — Domínio Operacional do Frama-C/Eva [11, 48, 49]:**
  * Ler os Módulos **01** e **02** e verificar a instalação local do Frama-C (`eva`, `rtegen`, `wp`).
  * Selecionar ou criar o módulo C embarcado (controlador/filtro com *ring buffer* e ponteiro de entrada) e escrever *stubs* ACSL conservadores em arquivo `.h`.
  * Executar o fluxo completo em CLI: `-cpp-extra-args` $\to$ `-save` $\to$ `-rte` $\to$ `-eva` *baseline* (catalogando alarmes `Unknown`) $\to$ afinação (`-eva-slevel`, `-eva-partition-history`, `-eva-domains equality,gauges,octagon`) e inspeção em `frama-c-gui` / `ivette`.
* **Semana 24 — Sinergia Eva + WP e Escala Industrial (Infer / IKOS) [11, 41, 50, 51]:**
  * Ler os Módulos **03** e **04**.
  * Adicionar ao módulo C uma propriedade não-linear ou quantificada (`\forall integer k`), descarregar o alarme residual com `-wp` sem dependências circulares e auditar `-report`.
  * Executar `infer run` (ou `ikos`) num pequeno projeto C com defeitos interprocedurais (*null dereference* e *resource leak*) e comparar esforço de anotação vs. força da garantia.

---

## Checklist do Entregável

Ao concluir a **Fase 4 (Estágio 12)**, confirme que você possui:
- [ ] Módulo C crítico com *stubs* ACSL auditados e script CLI reprodutível (`-cpp-extra-args`, `-machdep`, `-rte`, `-eva`, `-save`);
- [ ] Comparativo documentado de alarmes antes vs. depois da afinação do Eva (`-eva-slevel`, `gauges`, `octagon`);
- [ ] Relatório consolidado (`-report`) combinando **Eva + WP** com 0 alarmes `Unknown` não justificados e sem dependências circulares;
- [ ] Registro prático de execução do **Meta Infer** (ou **NASA IKOS**) detetando automaticamente falhas interprocedurais sem anotações manuais;
- [ ] Lista explícita da *Trusted Computing Base* (TCB) e das hipóteses assumidas (*stubs*, modelo de memória e arquitetura).

---

## Referências

> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[35]** Introduction to C program proof with Frama-C and its WP plugin — Allan Blanchard ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
> * **[41]** CS615: Formal Specification and Verification of Programs — IIT Bombay ([Link](https://www.cse.iitb.ac.in/~supratik/courses/cs615/))
> * **[43]** The Compiler Science Behind Abstract Interpretation ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))
> * **[47]** On-the-fly Abstract Debugging for Frama-C/Eva — HAL ([PDF](https://cea.hal.science/cea-05673292/document))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[49]** A simple Eva tutorial, part 1 — Frama-C Blog ([Link](https://www.frama-c.com/2017/03/07/A-simple-Eva-tutorial-part-1.html))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))
> * **[51]** NYU, CIMS, CSCI-GA.3140-001, Spring 2019, Abstract Interpretation — Patrick Cousot ([Link](https://cs.nyu.edu/~pcousot/courses/spring19/CSCI-GA.3140-001/))

---

## Navegação

* **Anterior:** [Estágio 11: Teoria das Aproximações Semânticas e Domínios Abstratos ←](../stage-11/README.md)
* **Acima:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma](../../schedule.md)
* **Começar Leitura:** [01 — Contexto Aeronáutico e Arquitetura do Frama-C/Eva](./01-frama-c-eva-architecture.md)
* **Próxima Fase:** [Fase 5 — Estágio 13: Equivalência Combinacional, Simulação Simbólica e Transição para Software →](../../phase-5/stage-13/README.md)
