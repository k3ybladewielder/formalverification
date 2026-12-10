# 03 — Lógicas Temporais LTL, CTL e CTL*

[Índice do Estágio 07](./README.md) | [Anterior: 02 — Propriedades de Safety, Liveness e Justiça](./02-safety-liveness-and-fairness.md) | [Próximo: 04 — Autómatos de Büchi e Verificação LTL](./04-buchi-automata-and-ltl-checking.md)

---

Em português, frases como *"quando o pedido chega, o servidor sempre responde eventualmente, ou reinicia se houver erro"* são cheias de ambiguidades. "Sempre" refere-se a todos os momentos de uma execução, ou a todas as execuções possíveis? "Reinicia" significa que o sistema *tem de* reiniciar, ou apenas que *pode* reiniciar a partir de qualquer ponto? Para entregar um requisito a um verificador automático sem margens para interpretação, precisamos de uma linguagem matemática rigorosa sobre o tempo: as **Lógicas Temporais** [8, 38].

Na década de 1970 e início dos anos 1980, nasceram duas grandes tradições: a **LTL (*Linear Temporal Logic*, Amir Pnueli, 1977)**, que enxerga o tempo como uma linha reta por execução, e a **CTL (*Computation Tree Logic*, Edmund Clarke e E. Allen Emerson, 1981)**, que enxerga o tempo como uma árvore infinita de futuros que se ramificam [8, 38]. Ao contrário do que muitos iniciantes supõem, nenhuma delas engloba a outra: existem requisitos expressáveis em LTL que não existem em CTL, e vice-versa — e ambas são fragmentos de uma lógica unificadora chamada **CTL\*** [38].

---

## Conceitos e Terminologia

### 1. Duas Formas de Enxergar o Futuro: Linha vs. Árvore
* **Tempo Linear (LTL):** Avalia uma fórmula sobre **um único traço infinito** $\sigma = A_0 A_1 A_2 \dots \in (2^{AP})^\omega$. Um sistema $TS$ satisfaz a fórmula ($TS \models \varphi$) se e somente se **todos** os traços possíveis do sistema satisfazem $\varphi$ (ou seja, existe um "para todo caminho" implícito e invisível na frente da fórmula) [8, 38].
* **Tempo Ramificado (CTL):** Desenrola o grafo do $TS$ a partir do estado inicial numa **árvore infinita de computação** e permite escolher explicitamente, em qualquer ponto da fórmula, se queremos falar de **todos** os ramos futuros ($A$) ou de **pelo menos um** ramo futuro ($E$) [8, 38].
* **Fórmula de Estado ($\Phi$) vs. Fórmula de Caminho ($\varphi$):** Em CTL e CTL*, uma **fórmula de estado** é avaliada como Verdadeira ou Falsa num estado isolado $s$ (por exemplo, `EX p`), enquanto uma **fórmula de caminho** é avaliada ao longo de uma sequência de estados $\pi = s_0 s_1 s_2 \dots$ (por exemplo, `X p` ou `p U q`) [38].

### 2. Todos os Operadores Temporais Explicados do Zero
Considere um caminho infinito $\pi = s_0 s_1 s_2 \dots$ com rótulos $A_i = L(s_i)$.

* **Next ($\bigcirc \varphi$ ou `X` $\varphi$):**
  * *Como ler em português:* **"No próximo passo, vale $\varphi$."**
  * *Definição exata:* $\varphi$ é verdadeiro começando no estado $s_1$ (o sucessor imediato de $s_0$) [8, 38].
  * *Exemplo:* No traço $\{a\}, \{b\}, \{a\}, \dots$, a fórmula `X b` vale em $s_0$ porque $b \in L(s_1)$.
* **Until forte ($\varphi \, U \, \psi$):**
  * *Como ler em português:* **"$\varphi$ vale em todos os passos até que $\psi$ ocorra — e $\psi$ tem mesmo de ocorrer!"**
  * *Definição exata:* Existe um índice $j \ge 0$ tal que $\psi$ vale em $s_j$, e $\varphi$ vale em todos os estados anteriores $s_0, s_1, \dots, s_{j-1}$ [8, 38]. (Se $\psi$ já valer em $s_0$, ou seja $j=0$, a fórmula já é satisfeita imediatamente!)
  * *Exemplo:* `wait U crit` vale se o processo fica em `wait` por 0, 1, 2... passos e depois entra em `crit`. Se ficar em `wait` para sempre sem nunca entrar em `crit`, `wait U crit` é **FALSO**.
* **Weak Until ($\varphi \, W \, \psi$):**
  * *Como ler em português:* **"$\varphi$ vale até que $\psi$ ocorra — ou então $\varphi$ vale para sempre caso $\psi$ nunca ocorra."**
  * *Definição exata:* $\varphi \, W \, \psi \equiv (\varphi \, U \, \psi) \lor \Box \varphi$ [38]. É uma propriedade de *safety* quando $\varphi$ e $\psi$ são proposições simples!
  * *Exemplo:* `porta_fechada W trem_passou` ("a porta fica fechada até o trem passar, ou para sempre se nenhum trem vier").
* **Release ($\varphi \, R \, \psi$):**
  * *Como ler em português:* **"$\varphi$ liberta $\psi$: $\psi$ tem de se manter verdadeiro até ao instante (inclusive!) em que $\varphi$ acontece — ou para sempre se $\varphi$ nunca acontecer."**
  * *Definição exata:* É o dual lógico do *Until*: $\varphi \, R \, \psi \equiv \neg(\neg\varphi \, U \, \neg\psi)$ [38].
  * *Exemplo:* `reset R safe` ("o sistema mantém `safe` continuamente até que `reset` ocorra, inclusive no estado de `reset`").
* **Eventually / Finally ($\Diamond \varphi$ ou `F` $\varphi$):**
  * *Como ler em português:* **"Eventualmente (agora ou em algum passo futuro), valerá $\varphi$."**
  * *Definição exata:* Abreviação de $\top \, U \, \varphi$ (existe $j \ge 0$ tal que $\varphi$ vale em $s_j$) [8, 38].
  * *Exemplo:* $\Diamond \text{ack}$ vale no traço $\emptyset, \emptyset, \{\text{ack}\}, \dots$ (em $j=2$).
* **Always / Globally ($\Box \varphi$ ou `G` $\varphi$):**
  * *Como ler em português:* **"Sempre (agora e em todos os passos futuros), vale $\varphi$."**
  * *Definição exata:* Abreviação de $\neg \Diamond \neg \varphi$ (para todo $j \ge 0$, $\varphi$ vale em $s_j$) [8, 38].
  * *Exemplo:* $\Box \neg(\text{crit}_0 \land \text{crit}_1)$ garante exclusão mútua em todos os instantes.
* **Quantificadores de Caminho (exclusivos de CTL e CTL\*):**
  * **`A` (*All paths*):** *"Para **todos** os caminhos que saem do estado atual..."* [38]
  * **`E` (*Exists path*):** *"Existe **pelo menos um** caminho saindo do estado atual onde..."* [38]

---

## 1. Lógica Temporal Linear (LTL)

### 1.1 Gramática e Semântica Passo a Passo

Dado um conjunto de proposições $AP$, toda fórmula LTL é construída pela gramática [38]:

$$\varphi ::= \top \mid a \mid \neg \varphi \mid \varphi_1 \land \varphi_2 \mid \bigcirc \varphi \mid \varphi_1 \, U \, \varphi_2 \qquad (a \in AP)$$

Se $\sigma = A_0 A_1 A_2 \dots$ é um traço e $\sigma[i..] = A_i A_{i+1} \dots$ é o sufixo começando no passo $i$:
* $\sigma \models a \iff a \in A_0$
* $\sigma \models \bigcirc \varphi \iff \sigma[1..] \models \varphi$
* $\sigma \models \varphi_1 \, U \, \varphi_2 \iff \exists j \ge 0.\; \big(\sigma[j..] \models \varphi_2 \;\land\; \forall 0 \le k < j.\; \sigma[k..] \models \varphi_1\big)$

**Exemplo concreto de avaliação:** Seja o traço $\sigma = \{p\}, \{p, q\}, \{q\}, \{q\}, \dots$:
* $\sigma \models p \, U \, q$? **Sim** ($j=1$ tem $q$, e $k=0$ tem $p$; na verdade $q$ ocorre em $j=1$ enquanto $p$ valeu em $0$).
* $\sigma \models \Box q$? **Não**, porque em $A_0 = \{p\}$, $q \notin A_0$!
* $\sigma \models \bigcirc \Box q$? **Sim**, porque a partir de $\sigma[1..] = \{p, q\}, \{q\}, \{q\}, \dots$, $q$ vale em todas as posições $j \ge 1$!

### 1.2 Padrões Idiomáticos Essenciais em LTL

| Fórmula LTL | Como ler em português | Significado prático | Exemplo real |
| :--- | :--- | :--- | :--- |
| $\Box p$ (`G p`) | *"Sempre vale $p$"* | Invariante de *safety* | $\Box (\text{sem} \ge 0)$ [38] |
| $\Diamond p$ (`F p`) | *"Algum dia valerá $p$"* | Alcançabilidade inevitável | $\Diamond \text{boot\_completo}$ |
| $\Box(p \to \Diamond q)$ | *"Sempre que $p$ ocorrer, eventualmente $q$ ocorrerá"* | **Resposta garantida** (*liveness*) | $\Box(\text{req} \to \Diamond \text{ack})$ [8, 38] |
| $\Box\Diamond p$ (`G F p`) | *"Para todo instante, existe um instante futuro com $p$"* $\equiv$ **"$p$ ocorre infinitas vezes"** | **Recorrência** / progresso contínuo | $\Box\Diamond \text{heartbeat}$ [38] |
| $\Diamond\Box p$ (`F G p`) | *"Existe um instante a partir do qual $p$ vale para sempre"* | **Estabilização / persistência** | $\Diamond\Box \text{lider\_eleito}$ [38] |
| $\Box\Diamond en \to \Box\Diamond ex$ | *"Se habilitada infinitas vezes, executada infinitas vezes"* | **Justiça Forte (SF)** em LTL! | Semáforo justo [38] |

> [!TIP]
> **Leis de Expansão (Desenrolamento Temporal):**
> Os operadores temporais obedecem a equações recursivas que separam "agora" de "no próximo passo" — a base tanto do BMC (Estágio 09) quanto dos Autómatos de Büchi (Módulo 04) [38]:
> $$\Box \varphi \equiv \varphi \land \bigcirc \Box \varphi, \qquad \Diamond \varphi \equiv \varphi \lor \bigcirc \Diamond \varphi, \qquad \varphi_1 \, U \, \varphi_2 \equiv \varphi_2 \lor \big(\varphi_1 \land \bigcirc(\varphi_1 \, U \, \varphi_2)\big)$$

---

## 2. Lógica de Árvore de Computação (CTL)

Na **CTL**, existe uma regra sintática rígida: **nenhum operador temporal ($X, U, G, F$) pode aparecer sozinho** — ele tem de ser imediatamente precedido por `A` ou `E` [8, 38]. Isso produz os oito operadores clássicos da CTL:

| Operador CTL | Como ler em português | Equivalência mínima |
| :--- | :--- | :--- |
| **`EX` $\Phi$** | *"Existe um próximo estado onde vale $\Phi$"* | Primitivo |
| **`AX` $\Phi$** | *"Em todos os próximos estados vale $\Phi$"* | $\neg \text{EX} \neg \Phi$ |
| **`EF` $\Phi$** | *"Existe algum caminho que eventualmente chega a $\Phi$"* ("É possível alcançar $\Phi$") | $\text{E}[\top \, U \, \Phi]$ |
| **`AF` $\Phi$** | *"Em todo caminho, eventualmente chega a $\Phi$"* ("É inevitável alcançar $\Phi$") | $\neg \text{EG} \neg \Phi$ |
| **`EG` $\Phi$** | *"Existe algum caminho onde $\Phi$ vale sempre"* | Primitivo |
| **`AG` $\Phi$** | *"Em todo caminho e em todo estado, vale $\Phi$"* ("Invariante global") | $\neg \text{EF} \neg \Phi$ |
| **`E[`$\Phi \, U \, \Psi$`]`** | *"Existe um caminho onde $\Phi$ vale até $\Psi$ ocorrer"* | Primitivo |
| **`A[`$\Phi \, U \, \Psi$`]`** | *"Em todo caminho, $\Phi$ vale até $\Psi$ ocorrer"* | $\neg\text{E}[\neg\Psi \, U \, (\neg\Phi \land \neg\Psi)] \land \neg\text{EG}\neg\Psi$ [38] |

Observe o truque que torna a verificação CTL simbólica (Estágio 09) tão rápida: os 8 operadores reduzem-se a apenas **três** (`EX`, `EG`, `E[· U ·]`), permitindo verificar qualquer fórmula CTL em tempo **linear** $O(|TS| \cdot |\Phi|)$ [38]!

```mermaid
flowchart TD
    S0(("s0")) --> S1(("s1: p"))
    S0 --> S2(("s2: ¬p"))
    S1 --> S1
    S2 --> S2
    N1["AG p : FALSO (o ramo s0 -> s2^ω viola p)"]
    N2["EF p : VERDADEIRO (o ramo s0 -> s1 alcança p)"]
    N3["AF p : FALSO (o ramo s0 -> s2^ω nunca alcança p)"]
    N4["AG EF p : FALSO (em s2, não dá mais para alcançar p)"]
```

---

## 3. Tradução Bidirecional e Prova da Incomparabilidade LTL vs. CTL

### 3.1 Tabela Ampliada de Tradução: Português $\leftrightarrow$ LTL $\leftrightarrow$ CTL

| Requisito em Português | Fórmula LTL | Fórmula CTL | Observação de Expressividade |
| :--- | :--- | :--- | :--- |
| *"Nunca dois processos na secção crítica"* | $\Box \neg(\text{crit}_0 \land \text{crit}_1)$ | `AG !(crit0 & crit1)` | Equivalentes (invariante simples) |
| *"Todo pedido recebe resposta algum dia"* | $\Box(\text{req} \to \Diamond \text{ack})$ | `AG (req -> AF ack)` | Equivalentes neste padrão reativo |
| *"No próximo passo, `ready` é verdadeiro"* | $\bigcirc \text{ready}$ | `AX ready` | Equivalentes (passo imediato universal) |
| *"`busy` permanece verdadeiro até `done` ocorrer"* | $\text{busy} \, U \, \text{done}$ | `A[busy U done]` | Exige que `done` ocorra em todo caminho |
| *"Não há erro até `reset` acontecer (ou nunca)"* | $\neg\text{err} \, W \, \text{reset}$ | `A[!err W reset]` (ou `!(E[!reset U (err & !reset)])`) | *Weak Until* (segurança) |
| *"É possível atingir o estado de erro"* | *(Só por negação de $\Box\neg\text{error}$)* | `EF error` | LTL não expressa existência direta (`E`) |
| *"De qualquer estado, é sempre possível reiniciar"* | **Não existe em LTL!** | **`AG EF reset`** | **Exclusiva de CTL** [38] |
| *"A partir de todo estado, há próximo com `p` e outro com `¬p`"* | **Não existe em LTL!** | **`AG (EX p & EX !p)`** | **Exclusiva de CTL** (ramificação) |
| *"Em toda execução, $p$ eventualmente estabiliza para sempre"* | **`◊ □ p`** ($\Diamond \Box p$) | **Não existe em CTL!** | **Exclusiva de LTL** [38] |
| *"Se `en` ocorre infinitas vezes, `ex` também"* | **$\Box\Diamond en \to \Box\Diamond ex$** | **Não existe em CTL puro!** | **Exclusiva de LTL** (exige *Fair CTL*) [38] |

### 3.2 Prova Concreta 1: Por que `◊ □ p` ($\Diamond\Box p$) NÃO existe em CTL

Muitos estudantes tentam traduzir $\Diamond\Box p$ ("eventualmente $p$ se torna permanente") como **`AF AG p`** em CTL. Vamos construir um pequeno Sistema de Transição de 3 estados que prova que **`AF AG p` é FALSO onde $\Diamond\Box p$ é VERDADEIRO** [38]!

Considere o seguinte $TS$ com estado inicial $s_0$:
* $s_0$ (rótulo $\{p\}$) tem duas transições: $s_0 \to s_0$ e $s_0 \to s_1$.
* $s_1$ (rótulo $\emptyset$, ou seja $\neg p$) tem apenas uma transição: $s_1 \to s_2$.
* $s_2$ (rótulo $\{p\}$) tem apenas um laço para si próprio: $s_2 \to s_2$.

```mermaid
flowchart LR
    S0(("s0: {p}")) --> S0
    S0 --> S1(("s1: {¬p}"))
    S1 --> S2(("s2: {p}"))
    S2 --> S2
```

Vamos avaliar estado por estado no papel:

| Estado | `AG p` vale neste estado? | `AF AG p` vale neste estado? | Todos os traços a partir daqui satisfazem $\Diamond\Box p$? |
| :--- | :--- | :--- | :--- |
| **$s_2$** | **Sim** (só vai para $s_2$, onde $p$ vale) | **Sim** (`AG p` já vale em $s_2$!) | **Sim** ($\{p\}^\omega \models \Diamond\Box p$) |
| **$s_1$** | **Não** ($p$ é falso em $s_1$) | **Sim** (único sucessor é $s_2$, onde `AG p` vale!) | **Sim** ($\emptyset \{p\}^\omega \models \Diamond\Box p$) |
| **$s_0$** | **Não** (existe ramo $s_0 \to s_1$) | **NÃO!** (o caminho $s_0^\omega$ nunca visita $s_1$ nem $s_2$, passando infinitas vezes apenas por $s_0$ onde `AG p` é Falso!) | **SIM!** (tanto $s_0^\omega$ quanto $s_0^k s_1 s_2^\omega$ terminam em $\{p\}^\omega$!) |

Portanto, em $s_0$: $TS \models_{\text{LTL}} \Diamond\Box p$ é **VERDADEIRO**, mas $s_0 \models_{\text{CTL}} \text{AF AG } p$ é **FALSO**! Teorema formal de Baier & Katoen [38] mostra que nenhuma fórmula CTL consegue expressar $\Diamond\Box p$.

### 3.3 Prova Concreta 2: Por que `AG EF p` NÃO existe em LTL

Considere dois Sistemas de Transição $TS_A$ e $TS_B$ com estados iniciais $s_0$ e $t_0$ e $AP = \{p\}$:
* **$TS_A$:** $s_0(\emptyset) \to s_0(\emptyset)$ e $s_0(\emptyset) \to s_1(\{p\}) \to s_1(\{p\})$.
* **$TS_B$:** $t_0(\emptyset) \to t_0(\emptyset)$, $t_0(\emptyset) \to t_1(\{p\}) \to t_1(\{p\})$, **e também** $t_0(\emptyset) \to t_2(\emptyset) \to t_2(\emptyset)$ (onde $t_2$ é um "beco sem saída" que nunca mais alcança $p$!).

Compare os dois sistemas passo a passo:
1. **Quais são os traços de $TS_A$?** Ou fica em $\emptyset$ para sempre ($\emptyset^\omega$), ou fica em $\emptyset$ um tempo finito e depois vai para $\{p\}$ para sempre ($\emptyset^k \{p\}^\omega$ com $k \ge 1$).
2. **Quais são os traços de $TS_B$?** Os caminhos via $t_1$ geram $\emptyset^k \{p\}^\omega$; o caminho via $t_0^\omega$ gera $\emptyset^\omega$; e o caminho via $t_2$ gera $\emptyset \emptyset^\omega = \emptyset^\omega$! Logo **$\text{Traces}(TS_A) = \text{Traces}(TS_B)$ exatamente!**
3. **Consequência para LTL:** Como LTL avalia apenas o conjunto $\text{Traces}(TS)$, **toda fórmula LTL tem exatamente o mesmo valor (V ou F) em $TS_A$ e em $TS_B$!** Nenhuma fórmula LTL consegue distinguir $TS_A$ de $TS_B$.
4. **Consequência para CTL:**
   * Em $TS_A$: em $s_0$, sempre existe saída para $s_1(\{p\})$; em $s_1$, $p$ já vale $\implies$ **$TS_A \models \text{AG EF } p$ (VERDADEIRO)**!
   * Em $TS_B$: de $t_0$ podemos cair em $t_2(\emptyset)$, e de $t_2$ **não existe mais caminho** até $\{p\}$ (`EF p` falha em $t_2$) $\implies$ **$TS_B \not\models \text{AG EF } p$ (FALSO)**!

Logo, `AG EF p` distingue dois sistemas que são indistinguíveis para qualquer fórmula LTL — provando que `AG EF p` não existe em LTL [38]!

### 3.4 Resumo Comparativo: LTL vs. CTL vs. CTL\*

| Critério | LTL | CTL | CTL\* |
| :--- | :--- | :--- | :--- |
| **Visão de tempo** | Linear (por traço) | Ramificada (árvore de caminhos) | Híbrida (combina ambas) |
| **Expressa $\Diamond\Box p$ (estabilização)?** | Sim | Não | Sim ($A \Diamond \Box p$) |
| **Expressa `AG EF p` (reiniciabilidade)?** | Não | Sim | Sim |
| **Expressa justiça na fórmula?** | Sim ($\Box\Diamond a \to \Box\Diamond b$) | Não (exige *Fair CTL*) | Sim |
| **Complexidade** | $O(|TS| \cdot 2^{O(|\varphi|)})$ (PSPACE) [38] | **$O(|TS| \cdot |\Phi|)$ (linear!)** [38] | $O(|TS| \cdot 2^{O(|\varphi|)})$ |

**CTL\*** unifica ambas removendo a regra de pareamento obrigatório de `A/E` com `X/U/G/F` ($\text{LTL} \subset \text{CTL}^* \supset \text{CTL}$) [38].

---

## 4. Armadilhas Críticas

1. **Traduzir $\Box\Diamond p$ como `AG AF p` ou $\Diamond\Box p$ como `AF AG p`:** Como provado acima, são semanticamente distintas! Use LTL quando precisar de estabilização ($\Diamond\Box p$) ou justiça nativa; use CTL quando precisar de reiniciabilidade (`AG EF reset`) e checagem rápida com BDDs [38].
2. **Vacuidade em `AG(req -> AF ack)`:** Se um bug no modelo impedir `req` de alguma vez se tornar verdadeiro, `req -> AF ack` torna-se `F -> ...`, que é sempre `V`! Adicione sempre uma consulta de sanidade `EF req` (ou $\Diamond \text{req}$ como falha esperada) para confirmar que `req` realmente acontece [38].
3. **Justiça como Conjunção em vez de Implicação:** A fórmula certa sob justiça $\varphi_{\text{fair}}$ é $\varphi_{\text{fair}} \to \varphi_{\text{prop}}$ (*"para todo caminho que é justo, a propriedade vale"*), **nunca** $\varphi_{\text{fair}} \land \varphi_{\text{prop}}$!

---

## 5. Roteiro de Laboratório (Semana 14 — Parte 1)

Baseado no roteiro da Semana 14 [8, 38]:

1. **Tradução dos 10 Requisitos da Semana 13:**
   * Escreva cada um dos 10 requisitos em **LTL** e, quando existir, em **CTL**.
   * Inclua obrigatoriamente: exclusão mútua, resposta garantida ($\Box(\text{req} \to \Diamond \text{grant})$), reiniciabilidade (`AG EF idle` — explicando por que falta em LTL), estabilização ($\Diamond\Box \text{elected}$ — explicando por que falta em CTL), e *"após erro e recuperação, o erro não volta"* ($\Box(\text{err} \to \Diamond(\text{rec} \land \bigcirc\Box\neg\text{err}))$).
2. **Verificação no Papel das Provas de Incomparabilidade:**
   * Desenhe os grafos $TS_A$ e $TS_B$ da Secção 3.3 e confira que $\text{Traces}(TS_A) = \text{Traces}(TS_B)$, mas `AG EF p` vale apenas num deles.

---

## Referências

* **[8]** GR(1) synthesis for LTL specification patterns - SciSpace.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 5: *Linear Temporal Logic* e Cap. 6: *Computation Tree Logic*).

---

## Navegação

* **Topo:** [Índice do Estágio 07](./README.md)
* **Anterior:** [02 — Propriedades de Safety, Liveness e Justiça](./02-safety-liveness-and-fairness.md)
* **Próximo:** [04 — Autómatos de Büchi e Verificação LTL Baseada em Autómatos](./04-buchi-automata-and-ltl-checking.md)
