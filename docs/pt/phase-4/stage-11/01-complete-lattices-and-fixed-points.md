# 01 — Reticulados Completos, Pontos Fixos e Semântica Coletora

[Índice do Estágio 11](./README.md) | [Próximo: 02 — Conexões de Galois e Teorema de Soundness](./02-galois-connections-and-soundness.md)

---

Imagine que você recebeu uma função em C com apenas duas entradas `int a, b` e precisa garantir que ela **nunca** divide por zero nem acessa um vetor fora dos limites. Por que o compilador ou analisador estático não pode simplesmente "executar o programa para todas as entradas" e observar o que acontece?

Há três razões diretas:
1. **Explosão combinatória:** Mesmo duas variáveis `int` de 32 bits possuem $2^{32} \times 2^{32} = 2^{64} \approx 1{,}84 \times 10^{19}$ pares de entrada. A 1 bilhão de testes por segundo, levaria **mais de 584 anos** testar uma única função trivial!
2. **Entradas e laços potencialmente infinitos:** Se o programa lê um *stream* da rede, um sensor contínuo ou um `while (cond())`, o número de caminhos possíveis é infinito.
3. **Execução única só vê um caminho por vez:** Rodar o programa com `a = 5, b = 2` testa um único ponto; não diz nada sobre `a = -1, b = 0`.

A ideia central da **Interpretação Abstrata** [3, 43] é trocar a pergunta *"o que acontece nesta execução concreta?"* por *"o que acontece quando executamos o programa sobre **conjuntos abstratos de valores**?"*. Em vez de calcular `x = 2 + 3 = 5`, o analisador calcula algo como `x ∈ (>0) + (>0) = (>0)` ou `x ∈ [1, 5] + [2, 10] = [3, 15]`, resumindo **infinitos valores concretos em uma única representação finita**. Para que esse raciocínio sobre conjuntos funcione sem contradições e sempre produza uma resposta bem definida para desvios (`if/else`) e laços (`while`), precisamos de uma estrutura matemática precisa: o **reticulado completo** e os **teoremas de ponto fixo** [1, 3, 43].

---

## Conceitos Fundamentais e Terminologia

### 1. Relações de Ordem, Diagramas de Hasse e Reticulados

* **Ordem Parcial ($\sqsubseteq$) e Conjunto Parcialmente Ordenado (*Poset*, $(L, \sqsubseteq)$):**
  Uma relação binária $\sqsubseteq$ sobre um conjunto $L$ que permite comparar elementos quanto à "precisão" ou "inclusão" [3, 43].
  * **Como ler em português:** $x \sqsubseteq y$ lê-se *"$x$ está contido em $y$"* ou *"$x$ é pelo menos tão preciso (restritivo) quanto $y$"* (ou *"$y$ sobreaproxima $x$"*).
  * Para ser ordem parcial, $\sqsubseteq$ deve cumprir três regras:
    1. **Reflexividade:** $\forall x \in L.\; x \sqsubseteq x$ (*"todo elemento está contido em si mesmo"*; ex.: $[2, 5] \sqsubseteq [2, 5]$).
    2. **Antissimetria:** $\forall x, y \in L.\; (x \sqsubseteq y \land y \sqsubseteq x) \implies x = y$ (*"se $x$ está contido em $y$ e $y$ em $x$, eles são iguais"*).
    3. **Transitividades:** $\forall x, y, z \in L.\; (x \sqsubseteq y \land y \sqsubseteq z) \implies x \sqsubseteq z$ (*"se $[2,3] \sqsubseteq [1,4]$ e $[1,4] \sqsubseteq [0,10]$, então $[2,3] \sqsubseteq [0,10]$"*).
  * Chama-se *parcial* porque nem todos os pares são comparáveis: por exemplo, $[1, 3]$ e $[2, 5]$ não têm relação $\sqsubseteq$ entre si (nenhum contém o outro).

* **Diagrama de Hasse:** Um desenho em grafo que representa um *poset* finito colocando elementos menores em baixo e maiores em cima, desenhando setas (ou arestas) apenas entre vizinhos diretos (omitindo setas reflexivas e transitivas para não poluir o desenho).

* **Cota Superior e Supremo (*Join*, $\sqcup$):**
  Dado um subconjunto $S \subseteq L$, um elemento $u \in L$ é uma **cota superior** de $S$ se $\forall s \in S.\; s \sqsubseteq u$ (*"cobre todos os elementos de $S$"*). O **supremo** (menor cota superior, escrito $\bigsqcup S$, ou $x \sqcup y$ para dois elementos) é a **menor** (mais precisa) cota superior possível.
  * **Como ler em português:** $x \sqcup y$ lê-se *"$x$ join $y$"* — é a **fusão mais precisa** que cobre tanto $x$ quanto $y$ (usada quando dois caminhos de um `if/else` se juntam novamente).
  * **Exemplo numérico imediato:** Em intervalos inteiros, $[1, 3] \sqcup [5, 7] = [1, 7]$ (note que $[0, 10]$ também cobre ambos, mas $[1, 7]$ é a *menor* cota superior).

* **Cota Inferior e Ínfimo (*Meet*, $\sqcap$):**
  Dado $S \subseteq L$, um elemento $l \in L$ é uma **cota inferior** se $\forall s \in S.\; l \sqsubseteq s$. O **ínfimo** (maior cota inferior, escrito $\bigsqcup$ invertido $\bigsqcap S$, ou $x \sqcap y$ para dois elementos) é a **maior** cota inferior possível.
  * **Como ler em português:** $x \sqcap y$ lê-se *"$x$ meet $y$"* — é a **interseção / combinação das restrições** de $x$ e $y$ (usada quando filtramos um estado por uma guarda booleana como `if (x < 5)`).
  * **Exemplo numérico imediato:** $[0, 10] \sqcap [4, 20] = [4, 10]$; já $[0, 3] \sqcap [5, 10] = \bot$ (não há nenhum número em comum).

* **Bottom ($\bot$) e Top ($\top$):**
  * **$\bot$ (*Bottom* / elemento mínimo):** Representa o conjunto vazio de estados concretos ($\emptyset$) — isto é, **código inalcançável** ou contradição lógica (ex.: após `if (x > 5 && x < 2)`). Vale $\bot \sqsubseteq x$ para todo $x \in L$.
  * **$\top$ (*Top* / elemento máximo):** Representa o conjunto total ($\Sigma$) — isto é, **ausência total de informação** ("a variável pode assumir *qualquer valor possível*"). Vale $x \sqsubseteq \top$ para todo $x \in L$.

* **Reticulado Completo $(L, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$:**
  Um *poset* onde **todo** subconjunto $S \subseteq L$ (finito ou infinito, inclusive $S = \emptyset$ e $S = L$) possui um supremo $\bigsqcup S$ e um ínfimo $\bigsqcap S$ dentro de $L$ [3, 43]. Em particular, todo reticulado completo possui automaticamente $\bot = \bigsqcup \emptyset = \bigsqcap L$ e $\top = \bigsqcap \emptyset = \bigsqcup L$.

* **Condição de Cadeia Ascendente (ACC):**
  Dizemos que um reticulado satisfaz a ACC se toda cadeia crescente $x_0 \sqsubseteq x_1 \sqsubseteq x_2 \sqsubseteq \dots$ acaba parando de crescer após um número finito de passos ($\exists k.\; x_k = x_{k+1} = \dots$). Reticulados finitos sempre têm ACC; o reticulado de Intervalos $\mathbb{Z}$ **não** tem ACC ($[0,0] \sqsubset [0,1] \sqsubset [0,2] \sqsubset \dots$ cresce para sempre).

### 2. Semântica Coletora, Monotonicidade e Pontos Fixos

* **Estado Concreto ($\sigma \in \Sigma$) e Grafo de Fluxo de Controlo (CFG):**
  Um **estado concreto** $\sigma : \text{Var} \to \mathbb{V}$ é uma fotografia instantânea da memória (ex.: $\sigma = \{ x \mapsto 2, y \mapsto -5 \}$). Um **CFG** representa o programa como nós $p_0, p_1, \dots, p_k$ (pontos do programa, ou *locations* $\text{Loc}$) conectados por arestas rotuladas com instruções (`x := x + 1`) ou guardas (`assume(x < 3)`).

* **Semântica Coletora Concreta ($\mathcal{C} = \mathcal{P}(\Sigma)$):**
  Em vez de seguir uma única execução, associamos a cada ponto $p$ do CFG o **conjunto de todos os estados concretos alcançáveis em $p$** a partir de alguma entrada inicial válida [3, 43]. O símbolo $\mathcal{P}(\Sigma)$ denota o conjunto de todos os subconjuntos de $\Sigma$ (ordenado por $\subseteq$, com $\sqcup = \cup$, $\sqcap = \cap$, $\bot = \emptyset$ e $\top = \Sigma$).

* **Função Monótona ($F : L \to L$):**
  Uma função que preserva a ordem:
  $$\forall x, y \in L.\quad x \sqsubseteq y \implies F(x) \sqsubseteq F(y)$$
  * **Como ler em português:** *"Se eu der um conjunto de entradas maior (ou menos preciso) para a instrução $F$, a saída de $F$ também será maior (ou menos precisa) — nunca menor!"*
  * **Exemplo numérico imediato:** Para $F_{\text{+1}}(S) = \{ v + 1 \mid v \in S \}$, se $S_1 = \{1, 2\} \subseteq S_2 = \{1, 2, 5\}$, então $F_{\text{+1}}(S_1) = \{2, 3\} \subseteq \{2, 3, 6\} = F_{\text{+1}}(S_2)$.

* **Continuidade de Scott:**
  $F$ é Scott-contínua se preserva supremos de cadeias crescentes: $F\big(\bigsqcup_{n \ge 0} x_n\big) = \bigsqcup_{n \ge 0} F(x_n)$. Para instruções comuns de programas determinísticos ou com não-determinismo finito em $\mathcal{P}(\Sigma)$, isso sempre vale.

* **Pré-ponto Fixo, Ponto Fixo e Pós-ponto Fixo:**
  * **Ponto fixo:** $F(x) = x$ (*"aplicar mais uma iteração do programa não descobre nenhum estado novo"*).
  * **Pré-ponto fixo:** $x \sqsubseteq F(x)$ (*"a próxima iteração ainda cobre ou expande $x$"*).
  * **Pós-ponto fixo:** $F(x) \sqsubseteq x$ (*"aplicar uma iteração sobre $x$ cai dentro do próprio $x$"* — isto é, **$x$ é um invariante indutivo fechado!**) [3, 43].

---

## 1. Construindo um Reticulado do Zero: O Domínio de Sinais

Para sair da teoria abstrata e enxergar um reticulado com os próprios olhos, vamos construir o **Reticulado de Sinais** $S$ para uma variável inteira $x \in \mathbb{Z}$. Queremos responder a perguntas simples como *"esta variável pode ser zero?"* ou *"esta variável é garantidamente não-negativa?"*.

Começamos pelos três sinais básicos disjuntos:
* **`<0`** (estritamente negativo: $\{\dots, -3, -2, -1\}$)
* **`=0`** (exatamente zero: $\{0\}$)
* **`>0`** (estritamente positivo: $\{1, 2, 3, \dots\}$)

O problema é: o que acontece quando juntamos dois caminhos de um `if/else`, onde em um ramo $x$ é `<0` e no outro $x$ é `=0`? Se só tivéssemos esses três rótulos, seríamos obrigados a pular direto para $\top$ ("qualquer inteiro"), perdendo a informação de que $x$ nunca é positivo! Para poder representar combinações exatas desses três blocos, adicionamos suas uniões parciais e o elemento vazio, formando **8 elementos**:

$$S = \{\bot,\; <0,\; =0,\; >0,\; \le 0,\; \ge 0,\; \neq 0,\; \top\}$$

Onde cada elemento representa o seguinte conjunto concreto de inteiros:
* $\bot \leftrightarrow \emptyset$ (nenhum valor / inalcançável)
* `<0` $\leftrightarrow \{z \in \mathbb{Z} \mid z < 0\}$
* `=0` $\leftrightarrow \{0\}$
* `>0` $\leftrightarrow \{z \in \mathbb{Z} \mid z > 0\}$
* `<=0` $\leftrightarrow \{z \in \mathbb{Z} \mid z \le 0\} = (<0) \cup (=0)$
* `>=0` $\leftrightarrow \{z \in \mathbb{Z} \mid z \ge 0\} = (>0) \cup (=0)$
* `!=0` $\leftrightarrow \{z \in \mathbb{Z} \mid z \neq 0\} = (<0) \cup (>0)$
* $\top \leftrightarrow \mathbb{Z}$ (todos os inteiros)

### Diagrama de Hasse do Reticulado de Sinais

A ordem parcial $a \sqsubseteq b$ significa simplesmente que o conjunto representado por $a$ está contido no conjunto representado por $b$. Desenhando de baixo ($\bot$) para cima ($\top$), obtemos um cubo tridimensional (pois existem $2^3 = 8$ subconjuntos formados a partir dos 3 átomos `{<0, =0, >0}`):

```mermaid
flowchart BT
    Bot["bot (vazio)"] --> Neg["&lt;0"]
    Bot --> Zero["=0"]
    Bot --> Pos["&gt;0"]
    Neg --> Le0["&lt;=0"]
    Zero --> Le0
    Zero --> Ge0["&gt;=0"]
    Neg --> Ne0["!=0"]
    Pos --> Ne0
    Pos --> Ge0
    Le0 --> Top["top (qualquer Z)"]
    Ne0 --> Top
    Ge0 --> Top
```

### Calculando $\sqcup$ (*Join*) e $\sqcap$ (*Meet*) no Diagrama de Hasse

No diagrama de Hasse, encontrar $x \sqcup y$ significa subir a partir de $x$ e $y$ até o **primeiro nó em comum** acima de ambos; encontrar $x \sqcap y$ significa descer até o **primeiro nó em comum** abaixo de ambos:

* **$(<0) \sqcup (=0)$:** Subindo a partir de `<0` e `=0`, o primeiro ancestral comum é **`<=0`**.
* **$(<0) \sqcup (>0)$:** O primeiro ancestral comum acima de `<0` e `>0` é **`!=0`**.
* **$(<=0) \sqcup (>0)$:** Como `<=0` já inclui `<0` e `=0`, juntá-lo com `>0` cobre todos os inteiros, subindo para **$\top$**.
* **$(<=0) \sqcap (>=0)$:** Descendo de `<=0` e `>=0`, o maior elemento abaixo de ambos é **`=0`** (o único número simultaneamente $\le 0$ e $\ge 0$ é $0$).
* **$(<0) \sqcap (>0)$:** Descendo de `<0` e `>0`, não há nada em comum além de **$\bot$** (contradição: nenhum número é negativo e positivo ao mesmo tempo).

Como o conjunto $S$ tem apenas 8 elementos e possui $\sqcup$ e $\sqcap$ para todos os pares (e logo para qualquer subconjunto), $(S, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$ é um **reticulado completo** e satisfaz trivialmente a **ACC** (qualquer cadeia estritamente crescente tem no máximo 4 degraus: $\bot \sqsubset (<0) \sqsubset (\le 0) \sqsubset \top$) [43].

---

## 2. Do Programa em CFG à Equação de Ponto Fixo

Considere um programa imperativo representado pelo seu Grafo de Fluxo de Controlo (CFG), com nós $V = \{p_0, p_1, \dots, p_k\}$ ($p_0$ é a entrada) e arestas rotuladas por comandos elementares ou guardas (`x := x + 1`, `assume(x < 3)`).

Em um único ponto $p$ do programa, a **semântica coletora concreta** vive no reticulado completo booleano:

$$(\mathcal{P}(\Sigma), \subseteq, \cup, \cap, \emptyset, \Sigma)$$

Para todo o programa com $k+1$ pontos, o domínio concreto é o **produto cartesiano ponto a ponto** $C = (\text{Loc} \to \mathcal{P}(\Sigma)) \cong \mathcal{P}(\Sigma)^{k+1}$, onde comparamos dois mapas de estados verificando ponto a ponto: $X \sqsubseteq Y \iff \forall p \in \text{Loc}.\; X(p) \subseteq Y(p)$ [43].

Cada aresta $e = (q \xrightarrow{op} p)$ define um transformador concreto $\llbracket op \rrbracket : \mathcal{P}(\Sigma) \to \mathcal{P}(\Sigma)$:
* **Atribuição:** $\llbracket x := E \rrbracket(S) = \{ \sigma[x \mapsto \llbracket E \rrbracket\sigma] \mid \sigma \in S \}$.
  * **Como ler em português:** *"Para cada estado possível $\sigma$ em $S$, avalie a expressão $E$ e produza um novo estado idêntico a $\sigma$, exceto pelo valor de $x$ atualizado."*
  * **Exemplo numérico imediato:** Se $S = \{\{x \mapsto 0\}, \{x \mapsto 1\}\}$, então $\llbracket x := x + 1 \rrbracket(S) = \{\{x \mapsto 1\}, \{x \mapsto 2\}\}$.
* **Guarda condicional:** $\llbracket \text{assume}(B) \rrbracket(S) = \{ \sigma \in S \mid \llbracket B \rrbracket\sigma = \text{true} \}$.
  * **Como ler em português:** *"Mantenha apenas os estados de $S$ nos quais a condição booleana $B$ é verdadeira; descarte os demais."*
  * **Exemplo numérico imediato:** Se $S = \{\{x \mapsto 2\}, \{x \mapsto 3\}\}$, então $\llbracket \text{assume}(x < 3) \rrbracket(S) = \{\{x \mapsto 2\}\}$.

Reunindo todas as arestas que chegam em cada ponto $p$, o vetor exato de estados alcançáveis $X \in C$ deve satisfazer o sistema de equações simultâneas:

$$X(p_0) = \Sigma_{\text{init}} \cup \bigcup_{(q \xrightarrow{op} p_0) \in E} \llbracket op \rrbracket(X(q)) \qquad\text{e}\qquad X(p_j) = \bigcup_{(q \xrightarrow{op} p_j) \in E} \llbracket op \rrbracket(X(q)) \quad (j \neq 0)$$

* **Como ler em português:** *"Os estados alcançáveis no ponto $p_j$ são a união de todos os estados que chegam pelas arestas entrantes em $p_j$, após transformar cada conjunto pela instrução da respectiva aresta."*

Agrupando todas as equações do CFG num único operador global $F : C \to C$, o conjunto exato de estados alcançáveis a partir de $\Sigma_{\text{init}}$ em $0, 1, 2, \dots$ passos é exatamente a menor solução de $X = F(X)$ — o **menor ponto fixo** $\text{lfp } F$ [3, 43].

---

## 3. Teoremas de Knaster–Tarski e de Kleene

Como ter certeza de que $\text{lfp } F$ sempre existe e de como podemos encontrá-lo? Dois teoremas clássicos respondem a isso [3, 43].

### 3.1 Teorema do Ponto Fixo de Knaster–Tarski (1928 / 1955)

Seja $(L, \sqsubseteq, \sqcup, \sqcap, \bot, \top)$ um **reticulado completo** e $F : L \to L$ uma função **monótona**. Então:
1. O conjunto dos pontos fixos de $F$, $\text{Fix}(F) = \{ x \in L \mid F(x) = x \}$, é não-vazio.
2. O **menor ponto fixo** existe e é igual ao ínfimo de todos os **pós-pontos fixos**:

$$\text{lfp } F = \bigsqcap \{ x \in L \mid F(x) \sqsubseteq x \}$$

* **Como ler em português:** *"Se você reunir todos os candidatos $x$ que são fechados sob um passo do programa ($F(x) \sqsubseteq x$, ou seja, aplicar o programa em $x$ não gera nada fora de $x$), a interseção (ínfimo) de todos eles é exatamente a menor solução $\text{lfp } F$."*
* **Exemplo numérico imediato:** No reticulado $(L = \{0, 1, 2, 3, 4\}, \le)$, seja $F(x) = \max(1, x)$ quando $x < 3$ e $F(x) = x$ quando $x \ge 3$ (função monótona!). Os pós-pontos fixos ($F(x) \le x$) são $\{1, 2, 3, 4\}$, pois $F(0)=1 \not\le 0$, mas $F(1)=1 \le 1$, $F(2)=2 \le 2$, etc. O ínfimo (mínimo) de $\{1, 2, 3, 4\}$ é $1$, logo $\text{lfp } F = 1$.

> [!NOTE]
> **Por que Knaster–Tarski é o pilar da verificação:** Como $\text{lfp } F$ é o *ínfimo* (menor) de todos os pós-pontos fixos, **qualquer** pós-ponto fixo $x$ ($F(x) \sqsubseteq x$) satisfaz automaticamente $\text{lfp } F \sqsubseteq x$! Na prática, se um analisador estático acha *algum* pós-ponto fixo $x$ que não contém divisão por zero, então o conjunto real $\text{lfp } F$ também não contém divisão por zero — mesmo sem achar o ponto fixo mínimo exato [3, 43].

### 3.2 Teorema de Iteração de Kleene

Knaster–Tarski prova que $\text{lfp } F$ existe, mas não diz como calculá-lo passo a passo. Se $F : L \to L$ for adicionalmente **Scott-contínua**, o Teorema de Kleene fornece a receita iterativa construtiva a partir do elemento vazio $\bot$ [3, 43]:

$$\bot \sqsubseteq F(\bot) \sqsubseteq F^2(\bot) \sqsubseteq \dots \sqsubseteq F^n(\bot) \sqsubseteq \dots \qquad \text{e} \qquad \text{lfp } F = \bigsqcup_{n \ge 0} F^n(\bot)$$

* **Como ler em português:** *"Comece com tudo vazio ($\bot$). Aplique o operador do programa $F$ repetidamente: $F^1(\bot), F^2(\bot), F^3(\bot), \dots$. Essa sequência nunca encolhe (é crescente) e a união de todos os passos converge para o menor ponto fixo $\text{lfp } F$."*

---

## 4. Exemplo Trabalhado Passo a Passo: Iteração Manual de Kleene no CFG

Considere o seguinte programa em C e seu Grafo de Fluxo de Controlo com 4 pontos ($p_0, p_1, p_2, p_3$):

```c
// p0: entrada (suponha estados iniciais Sigma_init = { x |-> v : v em Z })
int x = 0;
// p1: cabecalho do laco
while (x < 3) {
    // p2: corpo do laco
    x = x + 1;
}
// p3: saida do laco
```

```mermaid
flowchart TD
    P0["p0 (Entrada)"] -->|"x := 0"| P1["p1 (Cabecalho do Laco)"]
    P1 -->|"assume(x &lt; 3)"| P2["p2 (Corpo)"]
    P2 -->|"x := x + 1"| P1
    P1 -->|"assume(x &gt;= 3)"| P3["p3 (Saida)"]
```

Escrevemos o operador global $F(X)$ sobre os conjuntos de valores de `x` em $(p_0, p_1, p_2, p_3)$:
* $X_{\text{novo}}(p_0) = \mathbb{Z}$ (estados arbitrários possíveis na entrada da função)
* $X_{\text{novo}}(p_1) = \{0 \mid X(p_0) \neq \emptyset\} \cup \{v + 1 \mid v \in X(p_2)\}$
* $X_{\text{novo}}(p_2) = \{v \in X(p_1) \mid v < 3\}$
* $X_{\text{novo}}(p_3) = \{v \in X(p_1) \mid v \ge 3\}$

Agora executamos **manualmente** a iteração de Kleene $X_0 = \bot = (\emptyset, \emptyset, \emptyset, \emptyset)$ e $X_{n+1} = F(X_n)$ passo a passo:

| Iteração $n$ | $p_0$ (Entrada) | $p_1$ (Cabeçalho) | $p_2$ (Corpo `x < 3`) | $p_3$ (Saída `x >= 3`) | O que aconteceu neste passo? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $n = 0$ ($F^0(\bot)$) | $\emptyset$ | $\emptyset$ | $\emptyset$ | $\emptyset$ | Estado inicial vazio em todos os pontos |
| $n = 1$ ($F^1(\bot)$) | $\mathbb{Z}$ | $\emptyset$ | $\emptyset$ | $\emptyset$ | $\Sigma_{\text{init}}$ entra em $p_0$ |
| $n = 2$ ($F^2(\bot)$) | $\mathbb{Z}$ | $\{0\}$ | $\emptyset$ | $\emptyset$ | Aresta `x := 0` propaga $p_0 \to p_1$ |
| $n = 3$ ($F^3(\bot)$) | $\mathbb{Z}$ | $\{0\}$ | $\{0\}$ | $\emptyset$ | Em $p_1$, `0 < 3` é verdade $\to$ entra em $p_2$; `0 >= 3` é falso |
| $n = 4$ ($F^4(\bot)$) | $\mathbb{Z}$ | $\{0, 1\}$ | $\{0\}$ | $\emptyset$ | Corpo `x := x + 1` envia $\{1\}$ de volta para $p_1$ ($\{0\} \cup \{1\}$) |
| $n = 5$ ($F^5(\bot)$) | $\mathbb{Z}$ | $\{0, 1\}$ | $\{0, 1\}$ | $\emptyset$ | `1 < 3` é verdade $\to$ entra em $p_2$ |
| $n = 6$ ($F^6(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2\}$ | $\{0, 1\}$ | $\emptyset$ | `x := x + 1` envia $\{2\}$ de volta para $p_1$ |
| $n = 7$ ($F^7(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2\}$ | $\{0, 1, 2\}$ | $\emptyset$ | `2 < 3` é verdade $\to$ entra em $p_2$ |
| $n = 8$ ($F^8(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2, 3\}$ | $\{0, 1, 2\}$ | $\emptyset$ | `x := x + 1` envia $\{3\}$ de volta para $p_1$ |
| $n = 9$ ($F^9(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2, 3\}$ | $\{0, 1, 2\}$ | $\{3\}$ | Em $p_1$, `3 < 3` é falso (não entra em $p_2$), mas `3 >= 3` chega a $p_3$! |
| $n = 10$ ($F^{10}(\bot)$) | $\mathbb{Z}$ | $\{0, 1, 2, 3\}$ | $\{0, 1, 2\}$ | $\{3\}$ | **$F^{10}(\bot) = F^9(\bot)$: estabilizou! Encontramos $\text{lfp } F$!** |

Observe como a iteração descobriu rigorosamente que na saída $p_3$ vale $x \in \{3\}$, no corpo $p_2$ vale $x \in \{0, 1, 2\}$ e no cabeçalho $p_1$ vale $x \in \{0, 1, 2, 3\}$.

---

## 5. Por que a Semântica Coletora Concreta é Incomputável?

Se a iteração de Kleene em $\mathcal{P}(\Sigma)$ funcionou tão bem para `while (x < 3)`, por que os analisadores estáticos não a utilizam diretamente em código real? Existem **duas barreiras intransponíveis** [1, 3, 43]:

1. **Cadeias Ascendentes Infinitas ($\mathcal{P}(\Sigma)$ não satisfaz ACC):**
   Troque a guarda `x < 3` por um laço dependente de entrada (`while (x < n)`) ou um laço de eventos (`while (1) { x = x + 1; }`). A iteração concreta gera:
   $$F^2(\bot)(p_1) = \{0\} \subset \{0, 1\} \subset \{0, 1, 2\} \subset \dots \subset \{0, 1, \dots, k\} \subset \dots$$
   A iteração de Kleene no domínio concreto **nunca termina**! Mesmo para um laço limitado por `while (x < 1000000000)`, ela consumiria bilhões de passos e gigabytes de memória apenas para contar `x`.
2. **Indecidibilidade Fundamental (Problema da Parada e Teorema de Rice):**
   Se existisse um algoritmo capaz de computar exatamente $\text{lfp } F(p)$ para qualquer programa, poderíamos perguntar se o ponto de saída $p_{\text{exit}}$ tem $\text{lfp } F(p_{\text{exit}}) \neq \emptyset$ — decidindo exatamente o **Problema da Parada** de Turing [1]. Pelo **Teorema de Rice**, **toda propriedade semântica não-trivial sobre o comportamento de programas arbitrários é indecidível** [1].

É exatamente por isso que abandonamos o cálculo exato em $\mathcal{P}(\Sigma)$ e passamos a calcular um **pós-ponto fixo aproximado** num **domínio abstrato** $(A, \sqsubseteq^\sharp)$ ligado ao mundo concreto por uma **Conexão de Galois** — tema do próximo módulo [3, 43].

---

## 6. Armadilhas Comuns e Erros de Engenharia

* **Confundir "Ponto Fixo" com "Maior Ponto Fixo" ($\text{gfp } F$):** Na análise para a frente (estados alcançáveis), começamos de $\bot$ (vazio) para obter o **menor** ponto fixo ($\text{lfp } F$). Se você começar em $\top$ ("tudo é possível") e aplicar $F$ de cima para baixo, obterá o *maior* ponto fixo ($\text{gfp } F$), que preserva estados inalcançáveis que se autossustentam em laços mortos (ex.: `if (false) { while (true) x = x; }` manteria `x = top`!) [3, 43].
* **Escrever Transformadores Não-Monótonos:** Se o código de um analisador implementar uma heurística onde ampliar o conjunto de entrada faz o analisador devolver um conjunto *menor* na saída (violando $x \sqsubseteq y \implies F(x) \sqsubseteq F(y)$), os Teoremas de Knaster–Tarski e Kleene falham, causando oscilação infinita ou perda de *soundness*.
* **Achar que é Obrigatório Encontrar $\text{lfp } F$ Exato:** Pelo Teorema de Knaster–Tarski, **qualquer** pós-ponto fixo $x$ ($F(x) \sqsubseteq x$) já é uma sobreaproximação *sound* de $\text{lfp } F$. O trabalho de refinamento e *narrowing* serve para reduzir falsos alarmes, não para tornar a prova válida [3, 43].

---

## 7. Laboratório Prático (Semana 21 — Parte 1)

Como preparação prática para o analisador em Python da Semana 21 [43]:
1. **Construção e Álgebra no Reticulado de Sinais:** Usando o diagrama de Hasse da Seção 1, preencha uma tabela $8 \times 8$ completa para $x \sqcup y$ e $x \sqcap y$, verificando que ambos são associativos, comutativos e idempotentes ($x \sqcup x = x$).
2. **Simulação de Kleene em Python:** Escreva um script curto usando `frozenset` de inteiros para os 4 pontos $(p_0, p_1, p_2, p_3)$ do CFG da Seção 4 com `while (x < 5)` e imprima $F^n(\bot)$ passo a passo até estabilizar. Em seguida, remova a condição `x < 5` (`while (1)`) e observe a cadeia crescente divergir indefinidamente.

---

## Referências

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation — e textos base *Static Program Analysis* (Møller & Schwartzbach) e *Principles of Abstract Interpretation* (P. Cousot) ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))

---

## Navegação

* **Acima:** [Índice do Estágio 11](./README.md)
* **Próximo:** [02 — Conexões de Galois e Teorema de Soundness](./02-galois-connections-and-soundness.md)
