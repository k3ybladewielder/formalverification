# Estágio 15: Síntese Reativa (LTL, GR(1) e Strix)

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma](../../schedule.md)

---

## Por Que Este Estágio Importa

Até ao Estágio 14, todo o nosso trabalho seguiu o fluxo clássico da verificação formal: primeiro o engenheiro escreve o programa ou o modelo de estado, e só depois aciona um verificador para responder *"este código que eu já escrevi satisfaz a especificação?"* [1, 4]. Na **Síntese Formal** (Semanas 29–32), invertemos radicalmente essa pergunta [7, 40]: entregamos apenas a **especificação matemática** do comportamento desejado para que o sintetizador **gere automaticamente** um controlador ou circuito **correto por construção** (*correct-by-construction*).

O **Estágio 15 (Semanas 29–30)** dedica-se à síntese de **sistemas reativos abertos** — sistemas que interagem continuamente com um mundo externo fora do seu controlo (árbitros de barramento, protocolos de comunicação, controladores embarcados e robôs) [40]. Em vez de testar ou model-checkar um código pronto, modelamos o problema como um **jogo infinito de dois jogadores** entre um **Ambiente** adversário e o **Sistema** [40]. Para contornar a barreira teórica de complexidade da LTL geral (**2EXPTIME-completa** [40, 57]), dominamos duas vias complementares da engenharia moderna: o fragmento tratável **GR(1)** em $O(mn|S|^2)$ no **Spectra** [40, 55, 56] e a síntese LTL geral *on-the-fly* no **Strix (Owl)**, avançando até à síntese módulo teorias com dados infinitos em **TSL** [5, 57, 58, 63].

| Paradigma | Pergunta Central | Entrada Principal | Saída Principal |
| :--- | :--- | :--- | :--- |
| **Verificação (Estágios 1–14)** | *"Este programa que eu escrevi satisfaz a spec?"* | Código/Modelo $M$ + Spec $\varphi$ | Prova (`OK`) ou contraexemplo de bug |
| **Síntese Reativa (Estágio 15)** | *"Gere um controlador que satisfaça a spec por construção!"* [40] | Apenas Spec $\varphi$ ($\mathcal{X} \uplus \mathcal{Y}$) | Máquina de Mealy/Moore ou contraestratégia [40] |

---

## Pré-requisitos e Guia Rápido de Símbolos

Antes de iniciar os módulos abaixo, certifique-se de que recorda a lógica temporal linear (**LTL**, Estágio 7: operadores $\Box$, $\Diamond$, $X$, $U$) e as noções básicas de máquinas de estado finito. A tabela abaixo resume os símbolos que serão usados passo a passo em todo o Estágio 15:

| Símbolo / Termo | Leitura em Português | Papel na Síntese Reativa |
| :--- | :--- | :--- |
| $\mathcal{X} \uplus \mathcal{Y}$ | Entradas ($\mathcal{X}$) e Saídas ($\mathcal{Y}$) disjuntas | $\mathcal{X}$ é controlado pelo Ambiente; $\mathcal{Y}$ é controlado pelo Sistema [40] |
| $\Box p$ / `G p` | "Sempre $p$" (*Globally*) | Invariante de segurança válido em todos os passos $t \ge 0$ |
| $\Diamond p$ / `F p` | "Em algum passo futuro, $p$" (*Eventually*) | Progresso ou objetivo que deve acontecer ao menos uma vez no futuro |
| $X\, p$ / `next(p)` | "No próximo ciclo, $p$" (*NeXt*) | Relaciona o estado atual $t$ com o estado imediatamente seguinte $t+1$ |
| $\Box\Diamond p$ / `G(F p)` | "Infinitas vezes $p$" | Condição de justiça (*liveness* recorrente): $p$ nunca para de acontecer |
| $\Diamond\Box p$ / `F(G p)` | "A partir de certo ponto, sempre $p$" | Estabilização definitiva (fora do fragmento GR(1) puro) [57] |
| $\varphi^E \rightarrow \varphi^S$ | "Se o Ambiente cumprir $\varphi^E$, o Sistema garante $\varphi^S$" | Contrato *assume-guarantee* no fragmento GR(1) [40, 55] |
| $\mu Z.\, F(Z)$ / $\nu Z.\, F(Z)$ | Menor ($\mu$) e maior ($\nu$) ponto fixo | $\mu$ calcula alcançabilidade finita; $\nu$ calcula invariância infinita [40] |
| $\text{Attr}_i(T)$ | Conjunto atrator do Jogador $i$ rumo a $T$ | Estados de onde o Jogador $i$ força a chegada em $T$ contra o adversário [57] |

```mermaid
flowchart LR
    Spec["Especificação Reativa (LTL ou GR(1))"] --> Split{"Fragmento Lógico"}
    Split -->|"GR(1): phi_E -> phi_S"| Spectra["Spectra (Pontos Fixos em mu-Cálculo)"]
    Split -->|"LTL Geral (TLSF / LTL)"| Owl["Strix + Owl (Decomposição + DPA)"]
    Spectra -->|"O(mn|S|^2) Simbólico"| Check1{"Realizável?"}
    Owl -->|"Jogos de Paridade On-the-Fly"| Check2{"Realizável?"}
    Check1 -->|"Sim"| Mealy["Controlador Mealy / Moore Correto por Construção"]
    Check2 -->|"Sim"| Mealy
    Check1 -->|"Não"| Counter["Contraestratégia do Ambiente / Núcleo Irrealizável"]
    Check2 -->|"Não"| Counter
    TSL["TSL (Síntese Módulo Teorias)"] -.->|"Controlo Temporal + Dados Infinitos"| Owl
```

---

## Índice de Tópicos

| # | Documento | Foco Teórico e Algorítmico | Impacto Prático e Ferramental |
| :--- | :--- | :--- | :--- |
| **01** | [Jogos Infinitos de Dois Jogadores e Realizabilidade](./01-reactive-games-and-realizability.md) | Verificação vs. síntese, sistema aberto vs. fechado, arena de jogo, atratores, **realizabilidade** vs. satisfatibilidade, Mealy/Moore | Deteção de contradições nos requisitos antes de escrever código via contraestratégia do Ambiente [40] |
| **02** | [Complexidade LTL Geral (2EXPTIME) e Jogos de Paridade](./02-ltl-synthesis-complexity-and-parity-games.md) | Por que NBA falha em jogos, DBA vs. DPA, determinização de Safra/Piterman, **2EXPTIME-completa**, paridade e Zielonka | Compreensão da barreira que motiva fragmentos polinomiais (GR(1)) e motores *on-the-fly* [8, 40, 57] |
| **03** | [Fragmento GR(1), Cálculo-$\mu$ e Especificação no Spectra](./03-gr1-synthesis-and-spectra.md) | Estrutura *assume-guarantee* ($\varphi^E \rightarrow \varphi^S$), pontos fixos ($\mu/\nu$) em $O(mn|S|^2)$, padrões de Dwyer et al. | Síntese e diagnóstico de irrealizabilidade em `.spectra` (`spectra-tutorial`) [8, 40, 53, 55, 56] |
| **04** | [Síntese LTL Geral Moderna no Strix (Owl) e TSL](./04-strix-owl-and-tsl.md) | Decomposição LTL, tradução via **Owl**, jogos concorrentes *on-the-fly*, formato TLSF/AIGER e **TSL** | Síntese LTL geral fora de GR(1) com **Strix** (campeão SYNTCOMP) e síntese com dados [5, 57, 58, 63] |

---

## Plano Semanal (Semanas 29 e 30)

* **Semana 29 — Fundamentos de Jogos e Síntese GR(1) no Spectra:**
  * Ler os módulos **01** e **03** em profundidade, praticando o cálculo manual de atratores numa arena de 2 jogadores e distinguindo satisfatibilidade de realizabilidade [40].
  * Estudar os exemplos do repositório `spectra-tutorial` [56], escrever uma especificação `.spectra` completa (ex.: árbitro de 2–3 clientes ou controlador de semáforo/elevador) e provocar intencionalmente um conflito para inspecionar o *unrealizable core* [56].
* **Semana 30 — Complexidade LTL, Jogos de Paridade e Strix/TSL:**
  * Ler os módulos **02** e **04**, traçando manualmente um jogo de paridade pequeno e compreendendo a passagem $\text{LTL} \to \text{NBA} \to \text{DPA}$ [57].
  * Executar o **Strix** sobre fórmulas com estabilização (`F(G(...))`) e arquivos `.tlsf`, exportando e inspecionando os transdutores gerados em `--dot` e AIGER (`.aag`) [57, 58].

---

## Checklist do Entregável

- [ ] Diferenciar por escrito **satisfatibilidade** de **realizabilidade** com contraexemplo de causalidade (ex.: $\Box(\text{ack} \leftrightarrow X\,\text{req})$).
- [ ] Resolver manualmente um pequeno jogo de paridade ou segurança por cálculo de atratores $\text{Attr}_1(T)$.
- [ ] Sintetizar um controlador funcional em `.spectra` (ex.: árbitro justo com `asm` e `gar`) e documentar um caso **irrealizável** corrigido via diagnóstico de núcleo irrealizável [56].
- [ ] Sintetizar uma especificação LTL fora de GR(1) (contendo `F(G(...))` ou aninhamento livre) via **Strix** (`--tlsf` ou `-f`), gerando e validando visualmente o transdutor de Mealy em `.dot`/`.aag` [57, 58].

---

## Como Estudar Este Estágio Sem Tropeços

1. **Não confunda satisfatibilidade com realizabilidade:** Sempre pergunte *"o Sistema precisa saber a entrada futura do Ambiente para responder agora?"*. Se precisar, a especificação é irrealizável mesmo quando existe um traço cooperativo válido [40].
2. **Escreva assunções (`asm`) com parcimônia no Spectra:** Assunções fortes demais podem permitir que o Sistema vença "por vácuo" ao forçar o Ambiente a quebrar suas próprias regras [40, 56].
3. **Inspecione sempre a máquina extraída:** Ao gerar um arquivo `.dot` ou `.aag` no Strix, simule manualmente 3 ou 4 ciclos de entrada/saída para confirmar que a semântica Mealy corresponde à sua intenção de engenharia [57, 58].
4. **Escolha o motor certo para o problema:** Use **Spectra** quando a especificação couber em $\varphi^E \rightarrow \varphi^S$ (ganho enorme de escala em BDDs e diagnóstico de *unrealizable core*) e use **Strix** quando precisar de $\Diamond\Box$ ou aninhamento LTL livre [40, 57].

### Conexão com o Estágio Seguinte
Ao terminar o Estágio 15, você já sabe sintetizar controladores infinitos baseados em estados booleanos. No [Estágio 16](../stage-16/README.md), aplicamos a síntese para gerar **código funcional e invariantes** sobre inteiros e vetores de bits (**SyGuS**, **cvc5** e **Rosette**) e unimos todas as fases do curso no **Capstone**.

---

## Navegação

* **Subir:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma](../../schedule.md)
* **Começar a Ler:** [01 — Jogos Infinitos de Dois Jogadores e Realizabilidade](./01-reactive-games-and-realizability.md)
* **Estágio Anterior:** [← Estágio 14: Translation Validation e Compiladores Verificados](../../phase-5/stage-14/README.md)
* **Próximo Estágio:** [Estágio 16: Síntese de Programas (SyGuS) e Projeto Integrador Final →](../stage-16/README.md)
