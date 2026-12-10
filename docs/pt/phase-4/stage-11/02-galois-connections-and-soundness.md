# 02 — Conexões de Galois e Teorema de Soundness

[Índice do Estágio 11](./README.md) | [Anterior: 01 — Reticulados Completos, Pontos Fixos e Semântica Coletora](./01-complete-lattices-and-fixed-points.md) | [Próximo: 03 — Espectro de Domínios Abstratos](./03-abstract-domains-spectrum.md)

---

No módulo anterior, concluímos que a semântica coletora concreta $\mathcal{C} = \mathcal{P}(\Sigma)$ é perfeita em teoria, mas incomputável na prática: conjuntos concretos podem ter milhões ou infinitos estados, e a iteração de Kleene pode nunca parar [1, 3]. Para tornar a análise viável, precisamos trocar conjuntos concretos gigantescos por **descrições abstratas compactas** — por exemplo, trocar o conjunto $\{ -3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7 \}$ pelo simples par de números $[-3, 7]$.

Mas uma pergunta imediata surge: se o analisador executa instruções sobre $[-3, 7]$ em vez de executar sobre os valores reais do programa, **como temos certeza matemática de que não "esquecemos" nenhum caso real de erro?** A resposta de Patrick e Radhia Cousot (1977) é a **Conexão de Galois**: uma ponte formal de ida e volta entre o mundo concreto e o mundo abstrato que transforma a garantia contra falsos negativos (*soundness*) em um teorema algébrico demonstrável uma única vez [3, 43].

---

## Conceitos Fundamentais e Terminologia

### 1. O Mundo Abstrato e a Ponte $(\alpha, \gamma)$

* **Domínio Abstrato $(A, \sqsubseteq^\sharp, \sqcup^\sharp, \sqcap^\sharp, \bot^\sharp, \top^\sharp)$:**
  Um reticulado (ou pré-ordem com operadores equivalentes) cujos elementos representam famílias inteiras de estados concretos de forma compacta no computador [3, 43]. O sobrescrito $\sharp$ (*sharp*) serve apenas para lembrar que estamos operando no **mundo abstrato**, e não sobre conjuntos concretos.
  * **Como ler em português:** $\sqsubseteq^\sharp$ lê-se *"é abstratamente mais preciso que"*; $\sqcup^\sharp$ é o *join* abstrato; $\sqcap^\sharp$ é o *meet* abstrato.
  * **Exemplo numérico imediato:** No domínio de intervalos, $[1, 4] \sqsubseteq^\sharp [0, 10]$, $[1, 2] \sqcup^\sharp [8, 9] = [1, 9]$, e $[0, 5] \sqcap^\sharp [3, 8] = [3, 5]$.

* **Função de Abstração ($\alpha : C \to A$):**
  Pega um conjunto concreto $c \in C$ e devolve o **melhor (menor / mais apertado)** resumo abstrato em $A$ que cobre todo $c$ [3, 43].
  * **Como ler em português:** $\alpha(c)$ lê-se *"a abstração ótima do conjunto concreto $c$"*.
  * **Exemplo numérico imediato:** Para o conjunto concreto $c = \{-3, 2, 7\}$, o menor intervalo inteiro que contém todos os três números é $\alpha(\{-3, 2, 7\}) = [-3, 7]$.

* **Função de Concretização ($\gamma : A \to C$):**
  Pega um elemento abstrato $a \in A$ e devolve o **conjunto exato de todos os estados concretos** que aquele resumo representa [3, 43].
  * **Como ler em português:** $\gamma(a)$ lê-se *"a concretização (significado real) de $a$"*.
  * **Exemplo numérico imediato:** $\gamma([-3, 7]) = \{-3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7\}$. Note que $\gamma(\alpha(\{-3, 2, 7\}))$ ganhou os números $\{-2, -1, 0, 1, 3, 4, 5, 6\}$ que não estavam no conjunto original!

* **Conexão de Galois $(C, \sqsubseteq) \underset{\alpha}{\overset{\gamma}{\rightleftarrows}} (A, \sqsubseteq^\sharp)$:**
  Um par de funções monótonas $(\alpha, \gamma)$ que liga o mundo concreto $C$ ao mundo abstrato $A$ satisfazendo a **condição de adjunção** [3, 43]:
  $$\forall c \in C,\; \forall a \in A : \quad \alpha(c) \sqsubseteq^\sharp a \iff c \sqsubseteq \gamma(a)$$
  * **Como ler em português:** *"Dizer que o resumo ótimo de $c$ cabe dentro do elemento abstrato $a$ ($\alpha(c) \sqsubseteq^\sharp a$) é **exatamente equivalente** a dizer que todos os elementos reais de $c$ pertencem ao significado concreto de $a$ ($c \sqsubseteq \gamma(a)$)."*

* **Inserção de Galois:**
  Caso especial de Conexão de Galois em que $\alpha(\gamma(a)) = a$ para todo $a \in A$ (ou seja, não há dois elementos abstratos diferentes com a mesma concretização — sem "sinónimos" redundantes no domínio abstrato). Exemplo: em intervalos inteiros, $\alpha(\gamma([2, 5])) = \alpha(\{2, 3, 4, 5\}) = [2, 5]$.

### 2. Transformadores, *Soundness* e Completude

* **Transformador Abstrato ($F^\sharp : A \to A$):**
  O algoritmo escrito dentro do analisador estático que simula uma instrução (como `+`, `*`, `if`) operando diretamente sobre elementos abstratos $a \in A$, sem nunca expandir $\gamma(a)$ [3, 43].

* **Melhor Transformador Abstrato ($\alpha \circ F \circ \gamma$):**
  O transformador ideal que concretiza $a$ via $\gamma(a)$, aplica o transformador exato $F$ a todos os elementos e reabstrai o resultado com $\alpha$ [3, 43].
  * **Como ler em português:** $(\alpha \circ F \circ \gamma)(a) = \alpha(F(\gamma(a)))$ lê-se *"expanda $a$ nos valores reais, execute o programa real sobre eles e faça o resumo ótimo da saída"*. Como $\gamma(a)$ pode ser infinito, implementamos regras diretas $F^\sharp$ que sobreaproximam esse ideal.

* ***Soundness* (Correção Conservativa / Zero Falsos Negativos):**
  Garantia matemática de que o resultado abstrato final cobre **100% dos estados reais alcançáveis**: $\text{lfp } F \sqsubseteq \gamma(\text{lfp } F^\sharp)$ [1, 3, 43]. Se o analisador diz que não há erro, é matematicamente impossível ocorrer um erro numa execução real (dentro das hipóteses do modelo).

* **Falso Alarme (Falso Positivo):**
  Quando o analisador alerta para um possível erro porque $\gamma(a)$ contém um valor proibido (ex.: $0$ como divisor), mas esse valor é apenas um "estado fantasma" criado pela aproximação e nunca ocorre na execução real $\text{lfp } F$.

* **Completude (Precisão Exata):**
  Ausência total de perda de precisão relativa à abstração: $\alpha(F(c)) = F^\sharp(\alpha(c))$ (*completude backward*) ou $F(\gamma(a)) = \gamma(F^\sharp(a))$ (*completude forward*). Na prática, por causa de limites computacionais e do Teorema de Rice, analisadores estáticos gerais **abrem mão da completude para garantir *soundness* e terminação** [1, 3].

---

## 1. Anatomia Numérica da Conexão de Galois (Passo a Passo)

Vamos validar concretamente a definição da Conexão de Galois entre o domínio concreto $C = (\mathcal{P}(\mathbb{Z}), \subseteq)$ e o domínio abstrato de Intervalos $A = \{\bot^\sharp\} \cup \{ [l, u] \mid l \in \mathbb{Z} \cup \{-\infty\},\; u \in \mathbb{Z} \cup \{+\infty\},\; l \le u \}$:

* **Abstração:** $\alpha(\emptyset) = \bot^\sharp$; para $S \neq \emptyset$, $\alpha(S) = [\inf S,\; \sup S]$.
* **Concretização:** $\gamma(\bot^\sharp) = \emptyset$; para $[l, u]$, $\gamma([l, u]) = \{ z \in \mathbb{Z} \mid l \le z \le u \}$.

### Verificação Passo a Passo da Adjunção: $\alpha(c) \sqsubseteq^\sharp a \iff c \sqsubseteq \gamma(a)$

Tomemos o conjunto concreto **$c = \{-3, 2, 7\}$**.
1. Calculamos a abstração ótima:
   $$\alpha(\{-3, 2, 7\}) = [\min\{-3, 2, 7\},\; \max\{-3, 2, 7\}] = [-3, 7]$$
2. Calculamos a concretização desse intervalo:
   $$\gamma([-3, 7]) = \{-3, -2, -1, 0, 1, 2, 3, 4, 5, 6, 7\}$$

Agora testamos a equivalência $\alpha(c) \sqsubseteq^\sharp a \iff c \subseteq \gamma(a)$ em **dois candidatos** para $a$:

* **Teste 1 (Caso Verdadeiro): $a = [-5, 10]$**
  * *Lado Esquerdo ($\alpha(c) \sqsubseteq^\sharp a$):* $[-3, 7] \sqsubseteq^\sharp [-5, 10]$? Verificamos os extremos: $-5 \le -3$ (verdadeiro) e $7 \le 10$ (verdadeiro) $\implies$ **Verdadeiro**.
  * *Lado Direito ($c \subseteq \gamma(a)$):* $\{-3, 2, 7\} \subseteq \{-5, -4, \dots, 10\}$? Todos os três números estão entre $-5$ e $10$ $\implies$ **Verdadeiro**.
  * *Resultado:* Verdadeiro $\iff$ Verdadeiro!

* **Teste 2 (Caso Falso): $a = [0, 7]$**
  * *Lado Esquerdo ($\alpha(c) \sqsubseteq^\sharp a$):* $[-3, 7] \sqsubseteq^\sharp [0, 7]$? Verificamos: $0 \le -3$ é **Falso**!
  * *Lado Direito ($c \subseteq \gamma(a)$):* $\{-3, 2, 7\} \subseteq \{0, 1, \dots, 7\}$? Como $-3 \notin \{0, \dots, 7\}$, é **Falso**!
  * *Resultado:* Falso $\iff$ Falso!

### O que a Adjunção Nos Dá Automaticamente?

A partir dessa única equivalência, derivam-se imediatamente quatro propriedades fundamentais [3, 43]:
1. **Extensividade ($\forall c.\; c \subseteq \gamma(\alpha(c))$):** Escolha $a = \alpha(c)$ na adjunção; como $\alpha(c) \sqsubseteq^\sharp \alpha(c)$ vale sempre, segue que $c \subseteq \gamma(\alpha(c))$. No nosso exemplo: $\{-3, 2, 7\} \subseteq \{-3, -2, \dots, 7\}$. **Abstrair nunca perde estados reais!**
2. **Redutividade ($\forall a.\; \alpha(\gamma(a)) \sqsubseteq^\sharp a$):** Em intervalos inteiros, vale inclusive a igualdade $\alpha(\gamma(a)) = a$ (Inserção de Galois).
3. **Unicidade do adjunto:** Dada $\gamma$, existe **uma única** função ótima $\alpha(c) = \bigsqcap^\sharp \{ a \in A \mid c \subseteq \gamma(a) \}$.
4. **O *Join* Abstrato Introduz Estados Espúrios:** Se $a_1 = [1, 2]$ ($\{1, 2\}$) e $a_2 = [10, 11]$ ($\{10, 11\}$), então:
   $$a_1 \sqcup^\sharp a_2 = [1, 11] \implies \gamma([1, 11]) = \{1, 2, \mathbf{3, 4, 5, 6, 7, 8, 9}, 10, 11\} \supsetneq \gamma(a_1) \cup \gamma(a_2)$$
   Os inteiros $\{3, \dots, 9\}$ são **estados espúrios**: se após o *join* houver `100 / (x - 5)`, o analisador verá `5` dentro de `[1, 11]` e emitirá um **falso alarme** — preservando *soundness* ao preço da completude!

---

## 2. O Teorema Fundamental de Aproximação (*Soundness*)

Como garantimos que rodar uma sequência arbitrária de instruções e laços no domínio abstrato $A$ com $F^\sharp$ produz um resultado seguro em relação ao programa real $F$? [3, 43]

```mermaid
flowchart LR
    A1["a (Estado Abstrato)"] -->|"F# (Passo Abstrato)"| A2["F#(a) (Saida Abstrata)"]
    A1 -->|"gamma"| C1["gamma(a) (Estados Reais)"]
    C1 -->|"F (Passo Concreto)"| C2["F(gamma(a)) (Saida Concreta)"]
    A2 -->|"gamma"| C3["gamma(F#(a)) (Concretizacao da Saida)"]
    C2 -.->|"Deve ser subconjunto <= (Soundness Local)"| C3
```

### 2.1 Condição Local de *Soundness*

Um transformador abstrato $F^\sharp : A \to A$ é **localmente *sound*** em relação a $F : C \to C$ se e somente se satisfizer uma de duas desigualdades equivalentes [3, 43]:

$$\alpha(F(\gamma(a))) \sqsubseteq^\sharp F^\sharp(a) \quad \Longleftrightarrow \quad F(\gamma(a)) \subseteq \gamma(F^\sharp(a)) \qquad (\forall a \in A)$$

* **Como ler em português:** *"Se você pegar qualquer resumo abstrato $a$, expandir todos os estados concretos $\gamma(a)$, executar o comando real $F$ neles e depois olhar onde o transformador abstrato $F^\sharp(a)$ pousou, **todos os resultados reais têm de caber dentro de $\gamma(F^\sharp(a))$**."*

### 2.2 Exemplo Explícito: Transformador *Sound* vs. Transformador *Unsound*

**Caso A — Operação `x = x + 1` no Domínio de Sinais $S$:**
Suponha que antes da instrução sabemos que $x$ é negativo ($a = \text{<0}$, logo $\gamma(\text{<0}) = \{\dots, -3, -2, -1\}$).
O resultado concreto após `x + 1` é:
$$F_{\text{+1}}(\gamma(\text{<0})) = \{\dots, -2, -1, \mathbf{0}\}$$
* **Transformador *Unsound* (Bug no Analisador):** Um programador descuidado escreve a regra *"negativo mais um continua negativo"*: $F^\sharp_{\text{bug}}(\text{<0}) = \text{<0}$.
  * Testando a condição: $F_{\text{+1}}(\gamma(\text{<0})) = \{\dots, -2, -1, \mathbf{0}\} \not\subseteq \{\dots, -2, -1\} = \gamma(\text{<0})$!
  * O valor **`0` escapou!** Se a próxima linha for `10 / x`, o analisador dirá que o programa é seguro e **deixará passar uma divisão por zero real (Falso Negativo)**!
* **Transformador *Sound* (Correto):** Como o resultado concreto contém números negativos e também `0`, o menor resumo em $S$ é $\alpha(\{\dots, -2, -1, 0\}) = \text{<=0}$. Logo, $F^\sharp_{\text{sound}}(\text{<0}) = \text{<=0}$, e $F_{\text{+1}}(\gamma(\text{<0})) \subseteq \gamma(\text{<=0})$ vale perfeitamente!

**Caso B — Guarda de Desigualdade `assume(x != 5)` em Intervalos:**
Suponha $x \in [0, 10]$ e o programa testa `if (x != 5)`. Concretamente, sobram $\{0, 1, 2, 3, 4, 6, 7, 8, 9, 10\}$.
* **Transformador *Unsound*:** Escolher apenas $[0, 4]$ (perde $\{6, \dots, 10\}$) ou $[6, 10]$ (perde $\{0, \dots, 4\}$).
* **Transformador *Sound* (Correto):** Como o domínio de intervalos não consegue fazer um "buraco" no meio de $[0, 10]$, a única resposta *sound* é devolver $[0, 10]$ intacto ($\alpha(\{0..4, 6..10\}) = [0, 10]$)!

**Caso C — Aritmética de Máquina em 8 bits (`unsigned char x = x + 1`):**
Suponha que `x` é um inteiro sem sinal de 8 bits (`uint8_t`, faixa $[0, 255]$) e está no intervalo $a = [250, 255]$, logo $\gamma(a) = \{250, 251, 252, 253, 254, 255\}$. Em C, somar `1` a `255` faz *wraparound* para `0`, logo a saída concreta exata é:
$$F_{\text{+1}}(\gamma(a)) = \{251, 252, 253, 254, 255, \mathbf{0}\}$$
* **Transformador *Unsound*:** Usar aritmética matemática sem checar estouro dá $[251, 256]$, ou truncar em $255$ dá $[251, 255]$. Em ambos os casos, **`0` não está lá** (se o código testar `if (x == 0)`, o analisador pensará que o ramo é código morto!).
* **Transformador *Sound*:** Ao detetar que $b + 1 = 256 > 255$, o analisador faz a abstração ótima de $\{0, 251..255\}$, devolvendo $[0, 255]$ (ou mantendo a união de dois intervalos $[0, 0] \sqcup^\sharp [251, 255] = [0, 255]$).

### 2.3 Conexão de Galois vs. Inserção de Galois (Exemplo Prático)

Quando uma abstração possui **dois elementos diferentes que representam exatamente os mesmos números reais**, temos uma Conexão de Galois que **não** é Inserção de Galois.
* **Exemplo:** No domínio de Intervalos sobre pares (`2k`) ou no domínio de intervalos estendido com "positivo/negativo redundante", suponha um conjunto onde $[1, 2]$ e $\{1, 2\}$ existam separados, ou intervalos sobre inteiros pares onde $[1, 3]$ e $[2, 2]$ representem o mesmo conjunto $\{2\}$ de inteiros pares!
* Para $[1, 3]$ restrito a pares: $\gamma([1, 3]) = \{2\}$, mas $\alpha(\gamma([1, 3])) = \alpha(\{2\}) = [2, 2] \neq [1, 3]$! Note que $[2, 2] \sqsubseteq^\sharp [1, 3]$ (redutividade), embora não haja igualdade.
* Já para intervalos inteiros padrão $\mathbb{Z}$, $\alpha(\gamma([l, u])) = [l, u]$ sempre vale — formando uma **Inserção de Galois** limpa sem elementos redundantes.

### 2.4 Teorema de *Soundness* Global (Ponto Fixo)

Sejam $(C, \sqsubseteq) \underset{\alpha}{\overset{\gamma}{\rightleftarrows}} (A, \sqsubseteq^\sharp)$ uma Conexão de Galois, $F : C \to C$ e $F^\sharp : A \to A$ funções monótonas tais que $F \circ \gamma \sqsubseteq \gamma \circ F^\sharp$. Então [3, 43]:

1. **Para qualquer pós-ponto fixo abstrato $a \in A$ ($F^\sharp(a) \sqsubseteq^\sharp a$):**
   $$\text{lfp } F \sqsubseteq \gamma(a)$$
2. **Em particular, para o menor ponto fixo abstrato:**
   $$\alpha(\text{lfp } F) \sqsubseteq^\sharp \text{lfp } F^\sharp \quad \text{e} \quad \text{lfp } F \sqsubseteq \gamma(\text{lfp } F^\sharp)$$

* **Como ler em português:** *"Se cada instrução abstrata $F^\sharp_{op}$ é localmente sound e o analisador encontrou um estado estabilizado $a$ (um pós-ponto fixo onde aplicar mais um passo não sai de $a$), então **todo estado real alcançável do programa ($\text{lfp } F$) está garantidamente dentro de $\gamma(a)$**."*

**Demonstração em 3 passos (via Knaster–Tarski):**
Suponha que o analisador encontrou um pós-ponto fixo $a$ satisfazendo $F^\sharp(a) \sqsubseteq^\sharp a$.
1. Como $\gamma$ é monótona, aplicar $\gamma$ nos dois lados preserva a ordem: $\gamma(F^\sharp(a)) \sqsubseteq \gamma(a)$.
2. Pela condição local de *soundness*, $F(\gamma(a)) \sqsubseteq \gamma(F^\sharp(a))$. Juntando (1) e (2) por transitividade:
   $$F(\gamma(a)) \sqsubseteq \gamma(a)$$
3. Isso significa exatamente que $\gamma(a)$ é um **pós-ponto fixo de $F$** no domínio concreto! Pelo Teorema de Knaster–Tarski ($\text{lfp } F$ é menor ou igual a todo pós-ponto fixo de $F$), concluímos $\text{lfp } F \sqsubseteq \gamma(a)$ [3, 43]. $\blacksquare$

**Exemplo numérico da composição modular (`if/else`):**
Considere $x \in [0, 10]$ antes de `if (x < 4) y = x + 10; else y = x - 2;`.
* Ramo verdadeiro: guarda `x < 4` filtra $[0, 10] \sqcap^\sharp (-\infty, 3] = [0, 3]$; soma $+10$ dá $y \in [10, 13]$.
* Ramo falso: guarda `x >= 4` filtra $[0, 10] \sqcap^\sharp [4, +\infty) = [4, 10]$; subtração $-2$ dá $y \in [2, 8]$.
* Junção após o `if/else`: $y \in [10, 13] \sqcup^\sharp [2, 8] = [2, 13]$.
* Conferência *sound*: concretamente, se $x \in \{0,1,2,3\}$ então $y \in \{10,11,12,13\}$; se $x \in \{4..10\}$ então $y \in \{2..8\}$. Logo os valores reais são $\{2..8, 10..13\}$, que estão 100% contidos em $\gamma([2, 13])$ (com apenas `9` como estado espúrio gerado pelo *join*)!

> [!IMPORTANT]
> **Por que esta prova sustenta toda a indústria:** Nunca precisamos provar a correção de um programa inteiro na hora da análise. Provamos **uma única vez**, no código do analisador (como Frama-C/Eva ou IKOS), que cada operador elementar (`+`, `*`, `assume`) é localmente *sound*. A composição em laços e chamadas de função herda *soundness* automaticamente pelo teorema acima!

---

## 3. E Quando Não Existe Conexão de Galois? (Poliedros Convexos)

Um resultado sutil, porém importante, é que **alguns domínios abstratos muito úteis não possuem função de abstração $\alpha$** [3, 43].

Considere o domínio dos **Poliedros Convexos** (interseções finitas de semiplanos lineares, como polígonos no plano 2D) e o conjunto concreto de pontos dentro do círculo unitário:
$$c = \{ (x, y) \in \mathbb{R}^2 \mid x^2 + y^2 \le 1 \}$$
Todo poliedro possui um número **finito** de lados retos. Um octógono circunscrito ao círculo é mais preciso que um quadrado; um polígono de 16 lados é mais preciso que o octógono; um de 1000 lados é ainda mais preciso — **não existe um único poliedro mínimo que contenha o círculo**, logo $\alpha(c)$ não existe!

**Como manter *soundness* sem $\alpha$?** Cousot & Cousot (1992) demonstraram que a prova em 3 linhas da Seção 2.3 usa **apenas $\gamma$ (monótona)** e a condição $F(\gamma(a)) \sqsubseteq \gamma(F^\sharp(a))$! Não precisamos de $\alpha$ para garantir *soundness* ($\text{lfp } F \sqsubseteq \gamma(a)$). Apenas perdemos a noção única de "melhor transformador abstrato" $\alpha \circ F \circ \gamma$, exigindo que o autor do domínio defina regras $F^\sharp$ boas o suficiente na prática.

---

## 4. Armadilhas Comuns e Erros de Engenharia

* **Violação de *Soundness* por Aritmética de Máquina (*Wraparound* de 32 bits):**
  Em C, uma variável `unsigned int x` de 32 bits com $x \in [0, 2^{32}-1]$ faz *wraparound* módulo $2^{32}$ ao somar `1`. Se o analisador usar aritmética matemática em $\mathbb{Z}$ e devolver $[1, 2^{32}]$ sem modular para $[0, 2^{32}-1]$, o resultado real $0$ (quando $x = 2^{32}-1$) fica de fora! A concretização $\gamma$ tem de modelar exatamente a semântica binária de máquina da linguagem-alvo (largura de bits, sinalização e Comportamento Indefinido) [11, 43].
* **Esquecer que *Soundness* Depende das Hipóteses (*Assumptions*):**
  A garantia $\text{lfp } F \sqsubseteq \gamma(a)$ assume que o modelo concreto $F$ reflete o sistema real [1, 11]. Se um *stub* ACSL prometer `ensures \result >= 0;` para uma função C externa que na realidade pode devolver `-1` em erro, o analisador está *sound* em relação ao *stub*, mas *unsound* em relação ao programa real!
* **Quebrar a Monotonicidade em Regras Especiais:**
  Se $a_1 \sqsubseteq^\sharp a_2$ (por exemplo $[5, 5] \sqsubseteq^\sharp [0, 10]$), qualquer regra especial para constantes deve satisfazer $F^\sharp([5, 5]) \sqsubseteq^\sharp F^\sharp([0, 10])$. Tratar casos especiais de forma ad-hoc sem checar monotonicidade gera regressões sutis em iterações de ponto fixo.

---

## 5. Laboratório Prático (Semana 21 — Parte 2)

1. **Verificação Completa de Adjunção em Sinais:** Para $S = \{\bot, <0, =0, >0, \le 0, \ge 0, \neq 0, \top\}$ e $C = \mathcal{P}(\mathbb{Z})$:
   * Escreva a definição explícita de $\alpha(X)$ e $\gamma(s)$.
   * Verifique para $c = \{-4, -1\}$ e $s \in \{<0, \le 0, \neq 0, >0\}$ que $\alpha(c) \sqsubseteq^\sharp s \iff c \subseteq \gamma(s)$.
   * Construa a tabela completa $8 \times 8$ da soma abstrata $+^\sharp$ em Sinais (e.g., $(<0) +^\sharp (>0) = \top$) e verifique $F_{+}(\gamma(s_1), \gamma(s_2)) \subseteq \gamma(s_1 +^\sharp s_2)$.
2. **Teste Empírico de Galois em Python:** Implemente `alpha(S)` e `gamma(interval)` sobre conjuntos finitos no intervalo $[-20, 20]$ e valide com asserções automáticas que `S <= gamma(alpha(S))` e `gamma(a) | gamma(b) <= gamma(join(a, b))` valem para pares gerados aleatoriamente, imprimindo os estados espúrios adicionados pelo `join`.

---

## Referências

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))

---

## Navegação

* **Anterior:** [01 — Reticulados Completos, Pontos Fixos e Semântica Coletora](./01-complete-lattices-and-fixed-points.md)
* **Acima:** [Índice do Estágio 11](./README.md)
* **Próximo:** [03 — Espectro de Domínios Abstratos: Não-Relacionais e Relacionais](./03-abstract-domains-spectrum.md)
