# Estágio 07: Sistemas de Transição e Lógicas Temporais (LTL e CTL)

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## Por que este estágio importa

Testes unitários e de integração executam **apenas um punhado de cenários escolhidos pelo programador**. Em código sequencial isso já deixa lacunas; em sistemas concorrentes — *threads* partilhando memória, protocolos de rede ou serviços distribuídos — o escalonador pode alternar instruções de maneiras praticamente infinitas. Uma condição de corrida (*race condition*) que só ocorre quando a *Thread B* interrompe a *Thread A* exatamente entre a leitura e a escrita de um contador pode falhar uma vez em dez milhões de execuções em produção e passar em 100% dos testes de CI.

Diferentemente dos métodos dedutivos da Fase 2 (que exigem que o humano escreva invariantes de laço ou provas em assistentes como Rocq/Lean 4), o **Model Checking** é uma técnica **totalmente automática** [1, 14, 38]: você descreve o sistema como um modelo operacional rigoroso — um **Sistema de Transição ($TS$)** — e escreve os requisitos ao longo do tempo numa **Lógica Temporal** (**LTL** ou **CTL**). O verificador explora sistematicamente *todas* as intercalações possíveis e, se algo falhar, entrega um **contraexemplo concreto** mostrando passo a passo como reproduzir o erro [1, 38].

O **Estágio 07 (Semanas 13 e 14)** constrói do zero absoluto a base matemática de todo *model checking*: como transformar processos concorrentes em Sistemas de Transição, como distinguir propriedades de segurança (*safety*), progresso (*liveness*) e justiça (*fairness*), como ler e escrever fórmulas em LTL e CTL sem armadilhas, e como autómatos sobre palavras infinitas (**Autómatos de Büchi**) automatizam a verificação de propriedades temporais [8, 14, 38].

---

## Pré-requisitos e Guia de Símbolos

Não é necessário conhecimento prévio de lógicas modais ou autómatos infinitos; basta familiaridade básica com conjuntos e lógica booleana (Fase 1). Use esta tabela como referência rápida ao longo do estágio:

| Símbolo / Termo | Nome | Como ler em português | Significado intuitivo |
| :--- | :--- | :--- | :--- |
| $TS$ | Sistema de Transição | "Modelo de estados e transições" | Grafo formal $(S, Act, \to, I, AP, L)$ que descreve tudo o que o sistema pode fazer [38] |
| $s \xrightarrow{\alpha} s'$ | Transição rotulada | "Do estado $s$, pela ação $\alpha$, vai para $s'$" | Um passo atómico de computação [38] |
| $AP$ e $L(s)$ | Proposições atómicas e rótulo | "Factos verdadeiros no estado $s$" | Propriedades observáveis (ex.: `crit_0`, `lock == 1`) [38] |
| $\Sigma^\omega$ / $(2^{AP})^\omega$ | Palavras infinitas ($\omega$-palavras) | "Sequências que nunca terminam" | Execuções contínuas de sistemas reativos ou protocolos [38] |
| $TS_1 \parallel TS_2$ | Intercalação (*Interleaving*) | "$TS_1$ em paralelo assíncrono com $TS_2$" | Um passo de cada processo por vez, em ordem arbitrária [38] |
| $\Box \varphi$ / `G p` | *Always* / *Globally* | "**Sempre** vale $\varphi$ (em todo o futuro)" | Invariante ao longo de toda a execução [8, 38] |
| $\Diamond \varphi$ / `F p` | *Eventually* / *Finally* | "**Eventualmente** valerá $\varphi$ (algum dia)" | Promessa de que algo acabará por acontecer [8, 38] |
| $\bigcirc \varphi$ / `X p` | *Next* | "No **próximo** estado vale $\varphi$" | Refere-se exatamente ao estado imediatamente seguinte [38] |
| $\varphi \, U \, \psi$ | *Until* (forte) | "$\varphi$ vale **até que** $\psi$ ocorra (e $\psi$ ocorre)" | Garante continuidade de $\varphi$ e ocorrência obrigatória de $\psi$ [38] |
| $\varphi \, W \, \psi$ | *Weak Until* | "$\varphi$ vale **até que** $\psi$ ocorra (ou para sempre)" | Como `U`, mas $\psi$ não é obrigado a acontecer [38] |
| $\varphi \, R \, \psi$ | *Release* | "$\varphi$ **liberta** $\psi$" | $\psi$ vale até (e inclusive) ao momento em que $\varphi$ ocorre [38] |
| $A$ / $E$ | Quantificadores de caminho | "**Para todo** caminho" / "**Existe** um caminho" | Usados em CTL para falar da árvore de futuros possíveis [38] |

---

## Fluxo Conceitual do Estágio

```mermaid
flowchart LR
    TS["01 — Sistemas de Transição e Intercalação (TS = (S, Act, ->, I, AP, L))"] -->|"Gera Caminhos e Traços Infinitos"| SLF["02 — Safety, Liveness e Fairness (Bad Prefix, Lasso, WF / SF)"]
    SLF -->|"Formaliza Requisitos Sem Ambiguidade"| TEMP["03 — Lógicas Temporais (LTL, CTL e CTL*)"]
    TEMP -->|"Nega a Fórmula LTL (¬φ)"| NBA["04 — Autómatos de Büchi e Produto (TS x A_¬φ + NDFS)"]
    NBA -.->|"Devolve Contraexemplo (Lasso)"| TS
```

---

## Índice de Tópicos

| # | Documento | Foco Teórico e Algorítmico | Impacto em Verificação de Modelos |
| :--- | :--- | :--- | :--- |
| **01** | [Sistemas de Transição e Modelos de Concorrência](./01-transition-systems-and-concurrency.md) | Tupla $TS = (S, Act, \to, I, AP, L)$, passo atómico, *lost update* em contador compartilhado, intercalação ($TS_1 \parallel TS_2$) e *handshaking* | Base operacional para traduzir código concorrente e protocolos em grafos verificáveis [38] |
| **02** | [Propriedades de Safety, Liveness e Justiça (Fairness)](./02-safety-liveness-and-fairness.md) | *Deadlock* vs. *livelock* vs. *starvation*, prefixos maus (*safety*), *lassos* (*liveness*), Teorema de Alpern–Schneider e *Weak* vs. *Strong Fairness* | Evita contraexemplos falsos de inanição causados por escalonadores irreais [38] |
| **03** | [Lógicas Temporais LTL, CTL e CTL*](./03-ltl-and-ctl-temporal-logics.md) | Operadores $X, U, W, R, \Box/G, \Diamond/F$, quantificadores $A, E$, tradução português $\leftrightarrow$ fórmula e prova de incomparabilidade ($\Diamond\Box p$ vs. `AG EF p`) | Permite escrever especificações precisas e escolher entre motores LTL ou CTL [8, 38] |
| **04** | [Autómatos de Büchi e Verificação LTL Baseada em Autómatos](./04-buchi-automata-and-ltl-checking.md) | $\omega$-palavras, NBA, tradução manual $\neg\varphi \mapsto \mathcal{A}_{\neg\varphi}$, produto síncrono $TS \otimes \mathcal{A}_{\neg\varphi}$ e busca *Nested DFS* (NDFS) | Explica passo a passo como ferramentas como SPIN e NuSMV encontram *lassos* [8, 38] |

---

## Plano Semanal (Semanas 13 e 14)

* **Semana 13 — Fundamentos Operacionais e Classificação de Propriedades:**
  * Leia os módulos **01** e **02** junto aos Capítulos 2 e 3 de Baier & Katoen [14, 38].
  * Construa no papel o $TS$ de um contador concorrente com *lost update* e depois o $TS$ completo do algoritmo de **Peterson** ou de dois processos com **semáforo binário**.
  * Resolva o exercício de classificação de 10 requisitos naturais entre *safety*, *liveness*, *weak fairness* e *strong fairness*, identificando prefixos maus e *lassos*.
* **Semana 14 — Lógicas Temporais e Autómatos de Büchi:**
  * Leia os módulos **03** e **04** junto aos Capítulos 4, 5 e 6 de Baier & Katoen [8, 38].
  * Traduza os 10 requisitos da Semana 13 para LTL e CTL, justificando os casos que só existem numa das duas lógicas ($\Diamond\Box p$ e `AG EF p`).
  * Construa manualmente o Autómato de Büchi para $\neg(\Box\Diamond p) \equiv \Diamond\Box\neg p$, faça o produto com o $TS$ de 3 estados e execute o algoritmo NDFS passo a passo até encontrar o *lasso* contraexemplo.

---

## Erros Comuns de Iniciantes Neste Estágio

1. **Confundir não-determinismo com probabilidade:** Em $TS$ clássicos, duas saídas de um estado significam *"o verificador precisa testar as duas"*, não *"50% cada"*.
2. **Tentar "consertar" um erro de *safety* com *fairness*:** Justiça (WF/SF) só filtra ciclos infinitos de *liveness*; nunca elimina um prefixo mau finito [38].
3. **Traduzir $\Diamond\Box p$ como `AF AG p`:** Em CTL, `AF AG p` é estritamente mais forte e falha em sistemas com laços que podem atrasar a estabilização [38].

---

## Checklist do Entregável

Ao concluir este estágio, verifique se domina e entregou todos os itens abaixo [8, 14, 38]:

- [ ] Construí a tupla $TS = (S, Act, \to, I, AP, L)$ completa (incluindo $L(s)$ para cada estado) de Peterson ou semáforo binário e mapeei o grafo alcançável.
- [ ] Consigo explicar com um exemplo concreto a diferença entre *deadlock*, *livelock* e *starvation*, e por que *Weak Fairness* não evita *starvation* num semáforo disputado.
- [ ] Traduzi 10 requisitos em português para LTL e CTL, provando por contraexemplo por que $\Diamond\Box p$ não tem equivalente em CTL e `AG EF p` não tem equivalente em LTL.
- [ ] Construí o NBA $\mathcal{A}_{\Diamond\Box\neg p}$, calculei o produto $TS \otimes \mathcal{A}_{\Diamond\Box\neg p}$ e tracei o NDFS exibindo o *lasso* aceito.

---

## Navegação

* **Topo:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Estágio Anterior:** [← Estágio 06: Provadores Interativos de Teoremas (ITP)](../../phase-2/stage-06/README.md)
* **Começar Leitura:** [01 — Sistemas de Transição e Modelos de Concorrência](./01-transition-systems-and-concurrency.md)
* **Próximo Estágio:** [Estágio 08: Explicit-State Model Checking (TLA+ e SPIN) →](../stage-08/README.md)
