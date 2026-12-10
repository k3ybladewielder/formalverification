# 02 — Complexidade LTL Geral (2EXPTIME) e Jogos de Paridade

[Índice do Estágio 15](./README.md) | [Anterior: 01 — Jogos Infinitos e Realizabilidade](./01-reactive-games-and-realizability.md) | [Próximo: 03 — Fragmento GR(1) e Spectra](./03-gr1-synthesis-and-spectra.md)

---

No Estágio 7 vimos que o *Model Checking* LTL tem complexidade **PSPACE-completa** — exigindo apenas "uma" explosão exponencial para transformar $\neg\varphi$ num **Autómato de Büchi Não-Determinístico (NBA)** [8, 38]. Então, por que a **síntese LTL geral** salta para uma classe monstruosamente mais cara, **2EXPTIME-completa** [40, 57]? Neste módulo, explicamos do zero por que o não-determinismo funciona no *model checking* mas quebra completamente num jogo reativo, como a **determinização** (Safra/Piterman) gera uma segunda explosão exponencial, e como funciona passo a passo um **Jogo de Paridade** [40, 57].

## Conceitos e Terminologia Fundamentais

### 1. Autómatos sobre Palavras Infinitas ($\omega$-Autómatos)
* **$\omega$-Palavra (Execução Infinita):** Uma sequência sem fim de símbolos $w = a_0 a_1 a_2 \dots \in \Sigma^\omega$ (onde cada $a_t = \vec{x}_t \cup \vec{y}_t$ é a combinação de entradas e saídas no ciclo $t$).
* **Autómato de Büchi Não-Determinístico (NBA):** Máquina de estados com possíveis escolhas múltiplas de próximo estado (não-determinismo) que aceita uma palavra infinita se existir *pelo menos uma* corrida infinita que visite o conjunto de estados de aceitação $F$ infinitas vezes ($\text{Inf}(\rho) \cap F \neq \emptyset$) [8, 38]. Toda fórmula LTL $\varphi$ vira um NBA de tamanho $2^{O(|\varphi|)}$.
* **Autómato de Büchi Determinístico (DBA):** Versão determinística do NBA (para cada estado e entrada, há **exatamente um** próximo estado). Diferente dos autómatos sobre palavras finitas (NFA $\equiv$ DFA), **DBAs são estritamente menos expressivos que NBAs**: existem fórmulas LTL simples (como $\Diamond\Box p$) que nenhum DBA consegue reconhecer!
* **Condição de Paridade e DPA (*Deterministic Parity Automaton*):** Autómato determinístico onde cada estado (ou transição) recebe uma cor/prioridade inteira $c \in \{0, 1, \dots, d\}$. Sob a convenção **max-even** (ou **min-even**, conforme a ferramenta), a palavra infinita é aceita se e somente se a **maior** (ou menor) cor visitada infinitas vezes for **par** [57]. DPAs são totalmente determinísticos **e** possuem o mesmo poder expressivo completo dos NBAs.
* **Construção de Safra / Piterman:** Algoritmo que converte um NBA de $N$ estados num DPA equivalente mantendo árvores de subconjuntos ordenadas (*Safra trees*) para não perder nenhum ramo de aceitação, ao custo de $2^{O(N \log N)}$ estados [40, 57].

### 2. Jogos de Paridade e Complexidade
* **Arena de Jogo de Paridade:** Tupla $G = (V_0, V_1, E, c)$, onde $V_0$ são vértices do Ambiente, $V_1$ vértices do Sistema, $E$ as transições e $c : V \to \{0, \dots, d\}$ atribui uma cor inteira a cada vértice [57].
* **Estratégia Posicional (*Memoryless*):** Estratégia $\sigma : V_1 \to V$ que decide a jogada olhando **apenas** para o vértice atual da arena, sem memória extra. O Teorema da Determinação Posicional garante que, em todo jogo de paridade, um dos jogadores possui uma estratégia vencedora puramente posicional [57].
* **2EXPTIME-Completude:** Teorema de Pnueli & Rosner (1989) provando que decidir a realizabilidade de uma fórmula LTL arbitrária requer, no pior caso, tempo proporcional a uma torre de duas exponenciais no tamanho da fórmula: $2^{2^{O(|\varphi|)}}$ [40, 57].

---

## 1. Por que um NBA Funciona no *Model Checking*, mas Falha na Síntese

Esta é a dúvida mais importante de todo o Estágio 15. A resposta intuitiva resume-se a uma frase: **no *model checking* o verificador pode "adivinhar o futuro" sobre um traço já existente; na síntese, o controlador precisa jogar no presente sem saber o que o Ambiente fará amanhã.**

### O Papel do Não-Determinismo no *Model Checking*
No *Model Checking* LTL (Estágio 7), temos um sistema fechado $TS$ já construído e queremos checar se existe algum traço que viole $\varphi$, procurando um caminho aceito em $TS \otimes \mathcal{A}_{\neg\varphi}$ [8, 38]. O NBA $\mathcal{A}_{\neg\varphi}$ pode fazer uma escolha "mágica" num ramo não-determinístico porque o algoritmo de busca em grafo explora **todos** os caminhos possíveis *a posteriori*: se pelo menos um ramo mágico acabar acertando o futuro e visitando $F$ infinitas vezes, o bug foi encontrado!

### O Dilema Fatal em Jogos Reativos
Imagine agora que tentamos usar um NBA diretamente como tabuleiro de um jogo de síntese entre Ambiente ($\mathcal{X} = \{p\}$) e Sistema ($\mathcal{Y} = \{g\}$) para a fórmula de estabilização:

$$\varphi_{\text{estab}} \equiv \Diamond \Box p \quad \text{("A partir de algum instante no futuro, } p \text{ fica verdadeiro para sempre.")}$$

Um NBA pequeno de apenas 2 estados ($q_0$ inicial e $q_1 \in F$ aceitador) reconhece $\Diamond \Box p$ facilmente:
* Em $q_0$, para qualquer entrada, ele pode ficar em $q_0$ **ou** dar um "palpite não-determinístico" e pular para $q_1$ (apostando que *a partir de agora* $p$ nunca mais será falso).
* Em $q_1 \in F$, se $p = 1$, fica em $q_1$; se $p = 0$, morre (trava).

Tente colocar esse NBA dentro de um jogo em tempo real!
* No instante $t=0$, o Ambiente envia $p = 1$. Se o Sistema tiver que decidir no NBA se pula de $q_0$ para $q_1$ ou se fica em $q_0$:
  * Se ele **pular para $q_1$** apostando que $p$ estabilizou, o Ambiente maliciosamente envia $p = 0$ no passo $t=1$, e o autómato trava — o Sistema perde mesmo que o Ambiente viesse a estabilizar $p=1$ a partir de $t=2$!
  * Se ele **ficar em $q_0$ para sempre** com medo de errar o palpite, nunca visita $q_1 \in F$ — e perde também!

**Conclusão:** Um autómato não-determinístico exige que o jogador escolha *agora* qual palpite futuro seguir [40, 57]. Por isso, o jogo de síntese exige um autómato **100% determinístico** que acompanhe todas as possibilidades simultaneamente sem nunca pedir palpites. E como vimos com $\Diamond\Box p$, um DBA determinístico simples não consegue expressar "a partir de certo ponto, sempre $p$" (porque um DBA não pode reiniciar infinitamente um palpite finito sem aceitar falsamente entradas onde $p=0$ volta a ocorrer infinitas vezes)!

> [!IMPORTANT]
> **Por que DPAs resolvem $\Diamond \Box p$ deterministicamente?**
> Num **DPA** de 2 estados para $\Diamond\Box p$ (usando convenção **max-even** ou **min-even**; aqui mostraremos **max-even**, onde o vencedor precisa que a **maior** cor infinita seja **par**):
> * Estado único determinístico $q$: sempre que lê $p = 1$, passa por uma transição/estado de cor **2 (par)**; sempre que lê $p = 0$, passa por uma transição/estado de cor **3 (ímpar)**!
> * **Como ler em português:** Se $p = 0$ acontecer *infinitas vezes*, a cor **3 (ímpar)** aparece infinitas vezes e supera a cor 2 $\implies$ maior cor infinita é ímpar (rejeita!). Se $p = 0$ acontecer só um número *finito* de vezes e depois $p = 1$ estabilizar para sempre, a cor 3 para de aparecer e a maior cor infinita passa a ser **2 (par)** $\implies$ aceita! Tudo isso de forma 100% determinística!

### Comparação Passo a Passo num Traço Concreto

Veja na tabela abaixo a diferença entre o **NBA** (que tenta adivinhar) e o **DPA** (determinístico por cores) sobre o traço $p = 1, 0, 1, 1, 1, \dots$ (que satisfaz $\Diamond \Box p$ pois estabiliza em $1$ a partir de $t=2$):

| Passo $t$ | Entrada $p_t$ | NBA (Se pular cedo para $q_1$) | NBA (Se esperar em $q_0$) | DPA (Determinístico, cores max-even) |
| :--- | :--- | :--- | :--- | :--- |
| **$t = 0$** | $p_0 = 1$ | Pula para $q_1 \in F$ (palpite prematuro!) | Fica em $q_0$ (aguardando) | Emite cor **2 (par)**, sem palpites |
| **$t = 1$** | $p_1 = 0$ | **MORRE!** ($q_1$ trava ao ver $p=0$) | Fica em $q_0$ | Emite cor **3 (ímpar)**, continua vivo |
| **$t = 2$** | $p_2 = 1$ | Já está morto | Pula para $q_1 \in F$ (agora acerta) | Emite cor **2 (par)** |
| **$t \ge 3$** | $p_t = 1$ | Morto | Fica em $q_1 \in F$ para sempre | Emite cor **2 (par)** para sempre! |
| **Veredito** | $\Diamond\Box p$ vale | **Falso negativo** no jogo em tempo real! | Precisava saber em $t=1$ que $t=2$ estabilizaria | Maior cor infinita = **2 (par) $\implies$ ACEITA!** |

---

## 2. Da Fórmula LTL ao Jogo de Paridade: A Explosão Duplamente Exponencial

A tradução clássica completa de uma fórmula LTL $\varphi$ de tamanho $|\varphi|$ para um controlador passa por duas etapas exponenciais encadeadas [40, 57]:

1. **1.ª Exponencial ($\text{LTL} \to \text{NBA}$):** Tradução padrão da lógica temporal para um Autómato de Büchi Não-Determinístico com até $N = 2^{O(|\varphi|)}$ estados.
2. **2.ª Exponencial ($\text{NBA} \to \text{DPA}$):** Determinização de Safra (1988) ou Piterman (2006), que expande os $N$ estados do NBA num DPA com até $N^{O(N)} = 2^{O(N \log N)}$ estados e $O(N)$ cores [40, 57]. Substituindo $N = 2^{O(|\varphi|)}$:

$$|\mathcal{D}_\varphi| \approx 2^{O\bigl(2^{|\varphi|} \cdot |\varphi|\bigr)} = 2^{2^{O(|\varphi|)}}$$

**Como ler em português:** *"Se a fórmula cresce em $1$ operador, o NBA pode dobrar de tamanho ($2^n$); ao determinizar esse NBA já gigante, o DPA resultante pode ter tamanho exponencial sobre o tamanho do NBA — ou seja, uma torre de duas exponenciais ($2^{2^n}$)."*
**Exemplo concreto:** Uma fórmula pequena com $|\varphi| = 10$ operadores pode ter um NBA com $\sim 10^3$ estados e, no pior caso teórico da construção de Safra, um DPA com mais de $2^{1000}$ estados — completamente impossível de caber na memória de qualquer computador do universo!

### Por que a Construção de Safra (ou Piterman) Custa $2^{O(N \log N)}$?

Para entender a intuição sem entrar em provas pesadas: quando fazemos determinização de um NFA clássico (palavras *finitas*), basta manter o **subconjunto de estados ativos** ($2^N$ estados no DFA). Num NBA (palavras *infinitas*), porém, manter apenas o subconjunto de estados ativos não basta — porque não sabemos se o estado aceitador $F$ foi visitado ao longo de *um único caminho contínuo* ou se os ramos estão morrendo e nascendo sem nunca completar um ciclo em $F$!
* A ideia genial de Safra (1988) foi manter, em vez de um subconjunto simples, uma **árvore de subconjuntos ordenados** (*Safra tree*) com no máximo $N$ nós [40, 57].
* Sempre que alguns ramos visitam $F$, a árvore cria um **nó filho novo** para monitorar separadamente aqueles ramos; quando todos os ramos de um nó atingem $F$ simultaneamente, o nó pisca **verde** (cor par!) e seus filhos são absorvidos; quando um ramo morre, ele é removido (cor ímpar!).
* Como há até $N$ nós que podem ser ordenados e agrupados em árvore de cerca de $N! \approx 2^{O(N \log N)}$ maneiras distintas, o DPA final atinge até $2^{O(N \log N)}$ estados — e como $N = 2^{O(|\varphi|)}$, chegamos exatamente a $2^{2^{O(|\varphi|)}}$ [40, 57].

```mermaid
flowchart LR
    LTL["Fórmula LTL phi (tamanho |phi|)"] -->|"1a Exponencial: 2^O(|phi|)"| NBA["Autómato de Büchi Não-Determinístico (NBA)"]
    NBA -->|"2a Exponencial: Safra / Piterman"| DPA["Autómato de Paridade Determinístico (DPA, 2^2^O(|phi|))"]
    DPA -->|"Divide cada transição em X (V_0) e Y (V_1)"| PG["Arena de Jogo de Paridade (V_0, V_1, E, c)"]
    PG -->|"Zielonka / Tangle / Strategy Iteration"| Win{"Sistema vence do estado inicial?"}
    Win -->|"Sim (Estratégia Posicional)"| Mealy["Transdutor de Mealy (Extração + Minimização)"]
    Win -->|"Não"| Unreal["Especificação Irrealizável (Contraestratégia do Ambiente)"]
```

---

## 3. Exemplo Trabalhado Passo a Passo: Resolvendo um Jogo de Paridade (Algoritmo de Zielonka)

Vamos resolver à mão um **Jogo de Paridade** completo sob a convenção **max-even** (*o Jogador 1 / Sistema vence se a maior cor visitada infinitas vezes for par; o Jogador 0 / Ambiente vence se for ímpar*) [57].

*(Nota sobre convenções: alguns livros usam **min-even** ou **max-even**; aqui adotamos **max-even** porque é a convenção clássica usada no algoritmo de Zielonka e fácil de ler visualmente — basta procurar o maior número visitado infinitas vezes! Se quiser checar outra ferramenta, confira sempre no manual se ela usa `min` ou `max` e se `0` favorece o Sistema ou o Ambiente.)*

Antes de iniciar os cálculos, lembre como funciona formalmente o **Atrator ($\text{Attr}_i(U)$)** de um jogador $i \in \{0, 1\}$ em direção a um conjunto alvo $U$:
* **Base:** todo vértice em $U$ já está em $\text{Attr}_i(U)$.
* **Passo indutivo:** um vértice $v$ entra em $\text{Attr}_i(U)$ se:
  * $v \in V_i$ (é a vez do jogador $i$) e **pelo menos uma** aresta saindo de $v$ entra no conjunto já conquistado; **ou**
  * $v \in V_{1-i}$ (é a vez do adversário) e **todas** as arestas saindo de $v$ (com ao menos uma existente) entram no conjunto já conquistado.

Considere a arena $G = (V_0, V_1, E, c)$ com 5 vértices e cores $\{0, 1, 2\}$:
* **Vértices do Ambiente ($V_0$):** $A$ (cor `1`), $C$ (cor `0`).
* **Vértices do Sistema ($V_1$):** $B$ (cor `2`), $D$ (cor `1`), $E_{\text{loop}}$ (cor `1`).
* **Arestas ($E$):**
  * De $A \in V_0$: o Ambiente escolhe ir para $B$ **ou** para $D$.
  * De $B \in V_1$: o Sistema só pode voltar para $A$.
  * De $D \in V_1$: o Sistema escolhe ir para $C$ **ou** para $E_{\text{loop}}$.
  * De $C \in V_0$: o Ambiente só pode ir para $A$.
  * De $E_{\text{loop}} \in V_1$: auto-laço infinito para $E_{\text{loop}}$.

```mermaid
flowchart LR
    A["A (Ambiente V0, cor 1)"] -->|"escolha Env"| B["B (Sistema V1, cor 2)"]
    B --> A
    A -->|"escolha Env"| D["D (Sistema V1, cor 1)"]
    D -->|"escolha Sys"| C["C (Ambiente V0, cor 0)"]
    C --> A
    D -->|"escolha Sys"| E["E_loop (Sistema V1, cor 1)"]
    E --> E
```

**Como ler a condição de vitória em português:**
* Ciclo $A \to B \to A$: cores vistas infinitas vezes são $\{1, 2\}$. A maior é **2 (par)** $\implies$ **Sistema vence!**
* Ciclo $A \to D \to C \to A$: cores vistas infinitas vezes são $\{1, 1, 0\}$. A maior é **1 (ímpar)** $\implies$ **Ambiente vence!**
* Auto-laço em $E_{\text{loop}}$: única cor infinita é **1 (ímpar)** $\implies$ **Ambiente vence!**

Vamos aplicar o **Algoritmo Recursivo de Zielonka** passo a passo para encontrar a região vencedora do Sistema ($W_1$) e do Ambiente ($W_0$):

1. **Passo 1 — Isolar a maior prioridade da arena ($d = 2$, par $\implies$ favorece o Sistema / Jogador 1):**
   * Conjunto dos vértices de maior cor: $U_2 = \{v \in V \mid c(v) = 2\} = \{B\}$.
   * Calculamos o **Atrator do Sistema** $\text{Attr}_1(\{B\})$ — de quais vértices o Sistema consegue forçar a chegada a $B$?
     * $B \in \text{Attr}_1(\{B\})$.
     * $A \in V_0$ pertence ao Ambiente e tem uma saída para $D \notin \{B\}$, logo o Ambiente foge para $D$. Nenhum outro vértice entra!
     * Assim, $\text{Attr}_1(\{B\}) = \{B\}$.

2. **Passo 2 — Remover $\text{Attr}_1(\{B\})$ e resolver o subjogo restante $G' = G \setminus \{B\}$:**
   * Agora $G'$ tem vértices $\{A, C, D, E_{\text{loop}}\}$, com cores $\{0, 1\}$.
   * Note que em $G'$, o vértice $A \in V_0$ só tem uma saída restante: $D$!
   * Maior cor em $G'$ é $d' = 1$ (ímpar $\implies$ favorece o **Ambiente / Jogador 0**).
   * Conjunto dos vértices de cor $1$: $U_1 = \{A, D, E_{\text{loop}}\}$.
   * Calculamos $\text{Attr}_0(U_1)$: o único vértice fora de $U_1$ é $C \in V_0$, cuja única aresta vai para $A \in U_1$. Logo, **todos** os vértices de $G'$ estão em $\text{Attr}_0(U_1) = \{A, C, D, E_{\text{loop}}\}$!
   * O subjogo $G' \setminus \text{Attr}_0(U_1)$ é vazio; portanto, em $G'$, o **Ambiente vence de todos os vértices** ($W'_0 = \{A, C, D, E_{\text{loop}}\}$, $W'_1 = \emptyset$).

3. **Passo 3 — Combinar resultado do subjogo com a cor $d=2$:**
   * Como $W'_0 \neq \emptyset$, verificamos se o Ambiente consegue forçar a entrada na sua região vencedora $W'_0$ dentro da arena inteira $G$ (calculando $\text{Attr}_0(W'_0)$ em $G$):
     * $W'_0 = \{A, C, D, E_{\text{loop}}\}$ já contém $A$.
     * O único vértice restante é $B \in V_1$, cuja única aresta vai para $A \in W'_0$!
     * Logo $\text{Attr}_0(W'_0) = \{A, B, C, D, E_{\text{loop}}\} = V$!

**Resultado Final do Jogo:** $W_0 = \{A, B, C, D, E_{\text{loop}}\}$ e $W_1 = \emptyset$! Mesmo partindo de $B$ (cor 2 par!), o Sistema visita $A$, onde o Ambiente escolhe $D$ e aprisiona o jogo para sempre nas cores $\{0, 1\}$, onde a maior cor infinita é $1$ (ímpar). O Ambiente possui estratégia posicional vencedora em toda a arena!

### E Se Invertêssemos a Propriedade do Vértice $A$ (Agora $A \in V_1$)?

Para ver o **Sistema vencer** pelo mesmo algoritmo de Zielonka, basta imaginar que o **Sistema controla $A$** ($A \in V_1$) em vez do Ambiente:
1. No Passo 1 ($d = 2$, par $\implies$ Sistema): $U_2 = \{B\}$. Agora $A \in V_1$ possui uma aresta para $B \in U_2$! Como $A$ pertence ao Sistema, ele escolhe ir para $B$, então $A \in \text{Attr}_1(\{B\})$.
2. Em seguida, $C \in V_0$ só tem saída para $A \in \text{Attr}_1(\{B\})$, logo $C$ entra em $\text{Attr}_1(\{B\})$.
3. E $D \in V_1$ tem uma saída para $C \in \text{Attr}_1(\{B\})$, logo $D$ também entra!
4. Apenas $E_{\text{loop}}$ fica de fora ($\text{Attr}_1(\{B\}) = \{A, B, C, D\}$). O subjogo restante é só $\{E_{\text{loop}}\}$ (cor `1`, ímpar $\implies$ Ambiente vence em $E_{\text{loop}}$).
5. **Resultado:** $W_1 = \{A, B, C, D\}$ (com estratégia posicional $\sigma(A) = B$, $\sigma(D) = C$) e $W_0 = \{E_{\text{loop}}\}$!

| Vértice | Dono (Jogo Original vs. Invertido) | Cor $c(v)$ | Região Vencedora (Original) | Região Vencedora ($A \in V_1$) | Estratégia Posicional (quando $A \in V_1$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $A$ | $V_0$ vs. $V_1$ | `1` (ímpar) | $W_0$ (Ambiente escolhe $D$) | **$W_1$** | $\sigma(A) = B$ |
| $B$ | $V_1$ | `2` (par) | $W_0$ | **$W_1$** | Única saída $\to A$ |
| $C$ | $V_0$ | `0` (par) | $W_0$ | **$W_1$** | Única saída $\to A$ |
| $D$ | $V_1$ | `1` (ímpar) | $W_0$ | **$W_1$** | $\sigma(D) = C$ |
| $E_{\text{loop}}$ | $V_1$ | `1` (ímpar) | $W_0$ | $W_0$ (armadilha) | Auto-laço perpétuo |

---

## 4. As Duas Saídas Práticas Diante da Barreira 2EXPTIME

Como construir um DPA de $2^{2^{O(|\varphi|)}}$ estados de forma monolítica é inviável para especificações grandes, a engenharia de síntese reativa dividiu-se em **duas vias práticas complementares** que serão dominadas nos módulos 03 e 04:

| Via Prática | Estratégia Algorítmica | Complexidade / Escalabilidade | Ferramenta |
| :--- | :--- | :--- | :--- |
| **1. Restrição Estruturada (Módulo 03)** | Restringe a lógica ao fragmento **GR(1)** ($\varphi^E \rightarrow \varphi^S$), eliminando totalmente a determinização de Safra [40, 55] | **Polinomial no espaço de estados** ($O(mn|S|^2)$ passos simbólicos via $\mu$-cálculo e BDDs) [40, 55] | **Spectra** [56] |
| **2. Decomposição + Busca *On-the-Fly* (Módulo 04)** | Mantém **LTL Geral** completa, mas decompõe subfórmulas e constrói o jogo de paridade sob demanda em paralelo [57, 58] | 2EXPTIME no pior caso teórico, mas resolve especificações industriais em segundos na prática [57] | **Strix** + **Owl** [57, 58] |

---

### Exercício Guiado (Semana 30) — Solução Passo a Passo

1. Considere um jogo de paridade (convenção **max-even**) com 4 vértices: $V_0 = \{P, R\}$ com $c(P)=0, c(R)=2$, e $V_1 = \{Q, S\}$ com $c(Q)=1, c(S)=3$. Arestas: $P \to \{Q, R\}$, $R \to \{P\}$, $Q \to \{P, S\}$, $S \to \{S\}$.
2. Aplique manualmente os passos de Zielonka:
   * **Passo 1:** Isole a maior cor ($d = 3$, ímpar $\implies$ Ambiente) em $U_3 = \{S\}$;
   * **Passo 2:** Calcule $\text{Attr}_0(\{S\}) = \{S\}$ (observe que $Q \in V_1$ tem saída para $P$, então o Sistema foge de $S$ indo para $P$!);
   * **Passo 3:** Resolva o subjogo restante $\{P, Q, R\}$ (maior cor $d' = 2$ em $R$, par $\implies$ Sistema): $\text{Attr}_1(\{R\}) = \{R\}$ (porque $P \in V_0$ pertence ao Ambiente e prefere ir para $Q$!).
   * **Passo 4:** No subjogo $\{P, Q\}$ (maior cor $d'' = 1$ em $Q$, ímpar $\implies$ Ambiente), o ciclo $P \to Q \to P$ tem maior cor $1$ (ímpar!), logo $W''_0 = \{P, Q\}$.
   * **Passo 5:** Voltando a $\{P, Q, R\}$, $\text{Attr}_0(\{P, Q\}) = \{P, Q, R\}$ (pois a única saída de $R$ vai para $P$!). Logo todo o grafo pertence a **$W_0 = \{P, Q, R, S\}$**!

---

## Referências

* **[8]** *GR(1) synthesis for LTL specification patterns* — [SciSpace](https://scispace.com/pdf/gr-1-synthesis-for-ltl-specification-patterns-1r7liy8k96.pdf)
* **[38]** *Principles of Model Checking* (Baier & Katoen) — [PDF](https://is.ifmo.ru/books/_principles_of_model_checking.pdf)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[55]** *GR(1) Reactive Synthesis* — [Emergent Mind](https://www.emergentmind.com/topics/generalized-reactivity-of-rank-1-gr-1)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)
* **[57]** *Practical Synthesis of Reactive Systems from LTL Specifications via Parity Games* — [arXiv:1903.12576](https://arxiv.org/abs/1903.12576)
* **[58]** *Strix | Tool for reactive LTL synthesis* — [strix.model.in.tum.de](https://strix.model.in.tum.de/)

---

## Navegação

* **Subir:** [Estágio 15: Síntese Reativa](./README.md)
* **Anterior:** [01 — Jogos Infinitos de Dois Jogadores e Realizabilidade](./01-reactive-games-and-realizability.md)
* **Próximo:** [03 — Fragmento GR(1), Cálculo-$\mu$ e Especificação no Spectra](./03-gr1-synthesis-and-spectra.md)
