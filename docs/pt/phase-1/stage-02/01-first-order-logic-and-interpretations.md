# 01 — Lógica de Primeira Ordem, Igualdade e Interpretações

[Índice do Estágio](./README.md) | [Próximo: 02 — Algoritmo de Unificação e MGU](./02-unification-and-mgu.md)

---

Suponha que você queira especificar um contrato simples para uma função de busca binária ou ordenação de um array `arr` de tamanho `n`:

> *"Para **todo** índice `i` entre `0` e `n - 2`, vale `arr[i] <= arr[i + 1]`."*

Tente escrever essa frase usando apenas a Lógica Proposicional do Estágio 01! Você não consegue — a menos que saiba o valor fixo de `n` de antemão (ex.: `n = 4`) e crie variáveis separadas `arr0_le_arr1`, `arr1_le_arr2`, `arr2_le_arr3`. Se amanhã `n` mudar para `1.000` ou for um parâmetro desconhecido em tempo de compilação, a lógica proposicional trava completamente porque ela não tem noção de **objetos individuais**, **funções** (`arr[i]`, `i + 1`) nem **quantificadores** ("para todo `i`", "existe um `x`").

A **Lógica de Primeira Ordem (FOL — *First-Order Logic*) com Igualdade** resolve exatamente essa limitação [1, 19]. Quase toda linguagem industrial de especificação e prova automática — como SMT-LIB (Z3/cvc5), Dafny, ACSL (Frama-C) e TPTP (Vampire) — é construída sobre FOL ou extensões diretas dela [1, 19].

---

## Conceitos e Terminologia

* **Assinatura $\Sigma = (\mathcal{F}, \mathcal{P}, \text{ar})$:** é o "vocabulário" tipado do problema. $\mathcal{F}$ é o conjunto de símbolos de **função** (como `soma`, `pai_de`, ou constantes como `0` e `pi`, que são funções de aridade 0); $\mathcal{P}$ é o conjunto de símbolos de **predicado/relação** (como `Maior`, `Par`, `Ordenado`); e $\text{ar}$ diz quantos argumentos cada símbolo recebe (sua **aridade**).
* **Termo ($t$) vs. Fórmula ($\varphi$):** distinção gramatical fundamental!
  * Um **Termo** ($t ::= x \mid f(t_1, \dots, t_n)$) representa um **objeto/dado** do domínio (como `x + 1` ou `pai(joao)`). Termos **não** são verdadeiros nem falsos.
  * Uma **Fórmula** representa uma **afirmação booleana** (`True` ou `False`), construída a partir de fórmulas atómicas $P(t_1, \dots, t_n)$ ou $t_1 = t_2$ ligadas por $\neg, \land, \lor, \rightarrow, \forall, \exists$.
  * *Regra de ouro:* você nunca pode escrever `soma(x, P(y))` (misturar fórmula dentro de função) nem `∀ x. x + 1` (o corpo de $\forall$ precisa ser uma afirmação booleana, não um número!).
* **Quantificadores ($\forall$ e $\exists$):**
  * $\forall x.\, \varphi$ ("para todo $x$, vale $\varphi$"): afirma que $\varphi$ é verdadeira para **todos** os objetos do universo.
  * $\exists x.\, \varphi$ ("existe $x$ tal que $\varphi$"): afirma que há **pelo menos um** objeto no universo que torna $\varphi$ verdadeira.
* **Variáveis Livres vs. Ligadas:** uma ocorrência de $x$ dentro do alcance (*escopo*) de $\forall x$ ou $\exists x$ está **ligada** (é apenas um nome local de parâmetro, como o `i` de um laço `for i in ...`). Se não está sob nenhum quantificador de $x$, está **livre** (como uma variável global).
* **Notação de Subconjunto ($A \subseteq B$) e Produto ($D^n$):** $A \subseteq B$ lê-se "$A$ é subconjunto de $B$" (todo elemento de $A$ também está em $B$). $D^n$ é o conjunto de todas as tuplas de $n$ elementos tirados de $D$ (por exemplo, se $D = \{1, 2\}$, então $D^2 = \{(1,1), (1,2), (2,1), (2,2)\}$).
* **$\Sigma$-Estrutura ou Interpretação de Tarski ($\mathcal{M} = (D, \mathcal{I})$):** o "mundo concreto" que dá sentido aos símbolos sintáticos. $D$ é um conjunto não-vazio de objetos (**domínio**), e $\mathcal{I}$ é o mapa que traduz cada função $f$ numa função real $\mathcal{I}(f) : D^n \to D$ e cada predicado $P$ num conjunto de tuplas verdadeiras $\mathcal{I}(P) \subseteq D^n$.
* **Símbolo Não Interpretado:** função ou predicado cujo significado **não** é fixado de antemão (como `f` ou `hash`), obedecendo apenas ao fato de ser uma função matemática determinística [1, 19].
* **Símbolo Interpretado:** função ou predicado com regras fixas impostas por uma teoria (como `+`, `*`, `<` na aritmética inteira) [1].
* **$\alpha$-conversão:** renomeação segura de uma variável ligada (ex.: trocar $\forall y.\, P(y)$ por $\forall z.\, P(z)$), exatamente como renomear o parâmetro local de uma função sem alterar o programa.

---

## 1. Semântica de Tarski na Prática (Domínio Concreto $D = \{1, 2, 3\}$)

Antes de avaliar fórmulas, visualize a diferença entre a árvore sintática (AST) de um **Termo** e a de uma **Fórmula**:

```mermaid
flowchart TD
    F["Fórmula: ∀x. (Maior(soma(x, 1), x))"] --> Q["Quantificador ∀x"]
    Q --> Pred["Predicado Maior(_, _) — devolve Verdadeiro/Falso"]
    Pred --> T1["Termo: soma(x, 1) — devolve Objeto de D"]
    Pred --> T2["Termo: x — devolve Objeto de D"]
    T1 --> X1["Variável x"]
    T1 --> C1["Constante 1 (aridade 0)"]
```

Na Lógica Proposicional, uma valoração atribuía apenas `True` ou `False` para cada letra. Na FOL, uma fórmula como $\forall x \, \exists y.\, R(x, y)$ não é nem verdadeira nem falsa sozinha: depende do **mundo** $\mathcal{M} = (D, \mathcal{I})$ escolhido!

Dada uma estrutura $\mathcal{M} = (D, \mathcal{I})$ e uma atribuição de variáveis livres $\sigma : \mathcal{V} \to D$ (onde $\sigma[x \mapsto d]$ significa "mantenha o resto de $\sigma$, mas troque o valor de $x$ para $d$"):

$$\mathcal{M}, \sigma \models \forall x.\, \varphi \quad \Longleftrightarrow \quad \text{para todo } d \in D,\; \mathcal{M}, \sigma[x \mapsto d] \models \varphi$$
$$\mathcal{M}, \sigma \models \exists x.\, \varphi \quad \Longleftrightarrow \quad \text{existe ao menos um } d \in D \text{ tal que } \mathcal{M}, \sigma[x \mapsto d] \models \varphi$$

**Como ler em português:** "Sob o mundo $\mathcal{M}$ e o ambiente $\sigma$, 'para todo $x$, $\varphi$' é verdadeiro se, testando cada elemento $d$ do domínio $D$ no lugar de $x$, $\varphi$ der verdadeiro em todos os testes. Já 'existe $x$, $\varphi$' vence se pelo menos um $d$ de $D$ passar no teste."

### Exemplo Passo a Passo com $D = \{1, 2, 3\}$
Defina uma assinatura com uma função unária $s(x)$ e um predicado binário $R(x, y)$. Construímos o mundo concreto $\mathcal{M} = (D, \mathcal{I})$:
* **Domínio:** $D = \{1, 2, 3\}$
* **Função $\mathcal{I}(s)$:** $1 \mapsto 2,\; 2 \mapsto 3,\; 3 \mapsto 3$ *(pense em $s(x)$ como "próximo passo limitado a 3")*.
* **Predicado $\mathcal{I}(R)$:** $\{(1, 2),\; (2, 3),\; (3, 3)\}$ *(pense em $R(x, y)$ como "há uma seta $x \to y$")*.
* **Ambiente inicial:** $\sigma = \{z \mapsto 2\}$ *(só para variáveis livres)*.

Vamos avaliar **quatro** fórmulas distintas passo a passo nesse mundo exato:

| Fórmula | Avaliação Passo a Passo em $D = \{1, 2, 3\}$ | Resultado ($\mathcal{M}, \sigma \models \varphi$?) |
| :--- | :--- | :---: |
| **1. $\forall x \, \exists y.\, R(x, y)$** | Para $x=1$, serve $y=2 \in \mathcal{I}(R)$. Para $x=2$, serve $y=3$. Para $x=3$, serve $y=3$. Todos passaram! | **Verdadeiro** ($\top$) |
| **2. $\exists y \, \forall x.\, R(x, y)$** | $y=1$ falha em $(1,1)$; $y=2$ falha em $(2,2)$; $y=3$ falha em $(1,3) \notin \mathcal{I}(R)$. Nenhum $y$ único serve a todos! | **Falso** ($\bot$) |
| **3. $\forall x.\, R(x, s(x))$** | $x=1 \Rightarrow R(1, 2)$ ($\top$); $x=2 \Rightarrow R(2, 3)$ ($\top$); $x=3 \Rightarrow R(3, 3)$ ($\top$). | **Verdadeiro** ($\top$) |
| **4. $\exists x.\, R(z, x) \land (x = z)$** | Como $z$ é **livre**, lemos $\sigma(z) = 2$. Precisamos de $x$ com $(2, x) \in \mathcal{I}(R)$ e $x = 2$, mas $(2, 2) \notin \mathcal{I}(R)$! | **Falso** ($\bot$) |

Compare as linhas 1 e 2: trocar a ordem de $\forall x \, \exists y$ para $\exists y \, \forall x$ transforma uma frase verdadeira numa falsa! Em português: *"todo mundo tem uma mãe"* ($\forall x \, \exists y$) é verdadeiro; *"existe uma única pessoa que é mãe de todo mundo"* ($\exists y \, \forall x$) é falso.

### Captura de Variáveis (Explicada Visualmente)
Ao substituir uma variável livre $x$ por um termo $t$ numa fórmula (escrito $\varphi[x \mapsto t]$), cuidado com a **captura de variáveis**! Considere:

$$\varphi = \exists y.\; (x \neq y) \qquad \text{("para o } x \text{ atual, existe algum elemento } y \text{ diferente dele")}$$

Se tentarmos substituir a variável livre $x$ pelo termo $y$ (outra variável externa):

```text
ERRADO (substituicao ingenua):
  (∃ y. x != y)[x |-> y]  ===>  ∃ y. (y != y)   <-- O 'y' livre foi CAPTURADO pelo ∃y!
                                                    Mudou o significado para FALSO!

CORRETO (alfa-conversao antes):
  1. Renomeie o y ligado para z:   ∃ z. (x != z)
  2. Agora substitua [x |-> y]:    ∃ z. (y != z)  <-- Significado preservado intacto!
```

### Traduzindo Requisitos do Português para FOL (4 Padrões e Armadilhas)
Um dos erros mais frequentes de quem começa a escrever especificações em FOL é misturar $\rightarrow$ e $\land$ dentro de quantificadores:
1. **"Todo estudante cursa cálculo" ($\forall$ usa $\rightarrow$, NUNCA $\land$):**
   * **Correto:** $\forall x.\; (\text{Estudante}(x) \rightarrow \text{CursaCalc}(x))$ *"para todo $x$, **se** $x$ é estudante, então cursa cálculo"*.
   * **Erro fatal:** $\forall x.\; (\text{Estudante}(x) \land \text{CursaCalc}(x))$ afirmaria que **todo objeto do universo** (inclusive pedras e números!) é um estudante!
2. **"Algum estudante cursa cálculo" ($\exists$ usa $\land$, NUNCA $\rightarrow$):**
   * **Correto:** $\exists x.\; (\text{Estudante}(x) \land \text{CursaCalc}(x))$ *"existe pelo menos um $x$ que é estudante **e** cursa cálculo"*.
   * **Erro fatal:** $\exists x.\; (\text{Estudante}(x) \rightarrow \text{CursaCalc}(x))$ ficaria trivialmente verdadeira só porque existe um cachorro que *não* é estudante (premissa falsa torna $\rightarrow$ verdadeiro)!
3. **"Todo elemento distinto tem imagem distinta" (Função Injetora):**
   $$\forall x, y.\; (x \neq y) \rightarrow \big(f(x) \neq f(y)\big) \quad \equiv \quad \forall x, y.\; \big(f(x) = f(y)\big) \rightarrow (x = y)$$
4. **"Existe exatamente um elemento com a propriedade $P$" ($\exists! x.\, P(x)$):**
   $$\exists x.\; \Big(P(x) \;\land\; \forall y.\; \big(P(y) \rightarrow y = x\big)\Big)$$
   *(Existe um $x$ que satisfaz $P$, e qualquer outro $y$ que também satisfaça $P$ é igual a $x$.)*

### Testando o Erro $\forall x.\, (P(x) \rightarrow Q(x))$ vs. $\forall x.\, (P(x) \land Q(x))$ em $D = \{1, 2, 3\}$
Para nunca mais errar, avalie no domínio $D = \{1, 2, 3\}$ com $\mathcal{I}(P) = \{2\}$ (*"apenas o 2 é primo par"*) e $\mathcal{I}(Q) = \{2, 3\}$:
* **Com $\rightarrow$: $\forall x.\, (P(x) \rightarrow Q(x))$**
  * $x = 1$: $1 \notin \mathcal{I}(P)$ (falso $\rightarrow$ qualquer coisa é **verdadeiro por vacuidade**!).
  * $x = 2$: $2 \in \mathcal{I}(P)$ e $2 \in \mathcal{I}(Q)$ (**verdadeiro**!).
  * $x = 3$: $3 \notin \mathcal{I}(P)$ (**verdadeiro por vacuidade**!).
  * **Resultado:** **$\top$** (*"todo $P$ também é $Q$"*).
* **Com $\land$: $\forall x.\, (P(x) \land Q(x))$**
  * Falha imediatamente em $x = 1$ porque $1 \notin \mathcal{I}(P)$! **Resultado:** **$\bot$**.

---

## 2. Igualdade, Símbolos Não Interpretados (EUF) vs. Interpretados (LIA)

A igualdade nativa ($=$) tem um papel especial na FOL: todo mundo $\mathcal{M}$ precisa tratá-la como igualdade real (reflexiva, simétrica, transitiva) e respeitar os **axiomas de congruência** [1, 19]:

$$\forall x, y.\; (x = y) \rightarrow \big(f(\dots, x, \dots) = f(\dots, y, \dots)\big)$$
$$\forall x, y.\; (x = y) \rightarrow \big(P(\dots, x, \dots) \leftrightarrow P(\dots, y, \dots)\big)$$

**Como ler em português:** "Se $x$ e $y$ são o mesmo objeto, então aplicar qualquer função $f$ (ou testar qualquer predicado $P$) em $x$ produz exatamente o mesmo resultado que em $y$ — funções matemáticas puras são determinísticas."

### Diferença Prática: EUF vs. LIA na Engenharia de Verificação
Imagine que você precisa provar duas propriedades de um código real [1]:
1. **Caso EUF (*Equality with Uninterpreted Functions*):**
   `if (a == b) { assert(sha256(a) == sha256(b)); }`
   Precisamos modelar os milhares de rounds bit-a-bit do algoritmo `sha256`? **Não!** A propriedade vale simplesmente porque `sha256` é determinístico: para entradas iguais, devolve saídas iguais. Tratando `sha256` como um **símbolo não interpretado** $f$, a verificação $(a = b) \rightarrow (f(a) = f(b))$ é decidida em microssegundos por congruência pura!
2. **Caso LIA (*Linear Integer Arithmetic*):**
   `if (x > 0) { assert(x + 1 > 1); }`
   Se tratássemos `+` e `>` como símbolos não interpretados, o verificador poderia inventar um mundo maluco onde $1 = 1$, $x = 2$, $\mathcal{I}(+)(2, 1) = 0$ e $\mathcal{I}(>)(0, 1) = \bot$ — devolvendo um falso contraexemplo! Como a prova depende das regras matemáticas reais da soma e da ordem dos inteiros, precisamos de **símbolos interpretados** na teoria LIA [1].

### Prova Passo a Passo por Congruência (EUF)
Suponha que um compilador otimizou duas expressões e queremos provar que a seguinte conjunção de premissas com o bug negado é **UNSAT** sem saber nada sobre o código de `f` e `g`:
$$a = b \quad \land \quad f(a) = c \quad \land \quad g(c) \neq g(f(b))$$
1. Como $a = b$, pelo axioma de congruência de $f$, deduzimos **$f(a) = f(b)$**.
2. Como $f(a) = c$ e a igualdade é simétrica/transitiva, deduzimos **$c = f(b)$**.
3. Aplicando congruência agora sobre $g$, de $c = f(b)$ deduzimos **$g(c) = g(f(b))$**.
4. Isso contradiz diretamente a premissa $g(c) \neq g(f(b))$! Logo é **UNSAT** — validando a otimização independentemente do que `f` e `g` calculam [1, 19].

---

## 3. Forma Normal Prenex (PNF) e Skolemização Passo a Passo

Provadores automáticos de primeira ordem (como Vampire e E Prover) [19] operam por **refutação sobre cláusulas**, assim como vimos no Estágio 01 — mas primeiro precisam eliminar todos os $\forall$ e $\exists$ sem perder equisatisfatibilidade.

```mermaid
flowchart LR
    F["Fórmula FOL Arbitrária"] -->|"1. Eliminar → e ↔; empurrar ¬ (NNF)"| NNF["NNF de 1.ª Ordem"]
    NNF -->|"2. Renomear ligadas (α) e puxar Q's para a esquerda"| PNF["Forma Normal Prenex (PNF)"]
    PNF -->|"3. Trocar ∃y por sk(x1..xr)"| Sk["Forma de Skolem (só ∀)"]
    Sk -->|"4. Remover ∀ implícito e distribuir CNF"| Cl["Cláusulas para Unificação / Resolução"]
```

### Exemplo Passo a Passo 1 (Constante de Skolem)
Converta $\Phi = \neg\big(\forall x.\, (P(x) \rightarrow \exists y.\, Q(x, y))\big)$:
1. **NNF de Primeira Ordem** usando $\neg(\forall x.\, A) \equiv \exists x.\, \neg A$ e $\neg(\exists x.\, A) \equiv \forall x.\, \neg A$:
   * Elimina $\rightarrow$: $\neg\big(\forall x.\, (\neg P(x) \lor \exists y.\, Q(x, y))\big)$
   * Empurra $\neg$ por $\forall x$: $\exists x.\, \neg\big(\neg P(x) \lor \exists y.\, Q(x, y)\big)$
   * De Morgan e empurra $\neg$ por $\exists y$: $\exists x.\, \big(P(x) \land \forall y.\, \neg Q(x, y)\big)$
2. **PNF:** puxamos $\forall y$ para a frente mantendo a ordem relativa:
   $$\Phi_{\text{PNF}} = \exists x \, \forall y.\; \big(P(x) \land \neg Q(x, y)\big)$$
3. **Skolemização:** como $\exists x$ não tem nenhum $\forall$ à sua esquerda ($r = 0$), substituímos $x$ por uma **constante de Skolem** fresca $c_0$:
   $$\Phi_{\text{Skolem}} = \forall y.\; \big(P(c_0) \land \neg Q(c_0, y)\big)$$
4. **Cláusulas (com $\forall y$ implícito):** $\{ P(c_0),\quad \neg Q(c_0, y) \}$.

### Exemplo Passo a Passo 2 (Múltiplas Funções de Skolem Aninhadas)
Veja como o número de argumentos da função de Skolem depende de quantos $\forall$ existem à esquerda de cada $\exists$:
$$\Psi = \forall x.\; \Big( \big(\exists y.\, R(x, y)\big) \;\land\; \forall z \, \exists w.\, S(x, z, w) \Big)$$
1. **PNF** (todas as variáveis já têm nomes distintos, então puxamos os quantificadores mantendo a ordem):
   $$\Psi_{\text{PNF}} = \forall x \, \exists y \, \forall z \, \exists w.\; \big(R(x, y) \land S(x, z, w)\big)$$
2. **Skolemização da esquerda para a direita:**
   * O quantificador $\exists y$ é precedido apenas por $\forall x$. Logo $y$ pode depender de $x$: trocamos $y$ pela **função de Skolem de 1 argumento** $f(x)$!
   * O quantificador $\exists w$ é precedido por $\forall x$ e $\forall z$. Logo $w$ pode depender de ambos: trocamos $w$ pela **função de Skolem de 2 argumentos** $g(x, z)$!
   $$\Psi_{\text{Skolem}} = \forall x \, \forall z.\; \big(R(x, f(x)) \land S(x, z, g(x, z))\big)$$
3. **Cláusulas finais:** $\{ R(x, f(x)),\quad S(x, z, g(x, z)) \}$ [19].

### Exemplo Passo a Passo 3 (O Papel Crítico dos Parênteses na Implicação)
Compare duas fórmulas quase idênticas:
* **Versão A:** $\big(\forall x.\, P(x)\big) \rightarrow Q$ *(o $\forall x$ só vale no lado esquerdo do $\rightarrow$!)*
  1. Eliminamos $\rightarrow$: $\neg(\forall x.\, P(x)) \lor Q$.
  2. Empurramos $\neg$ através de $\forall x$: $(\exists x.\, \neg P(x)) \lor Q$.
  3. Puxamos o quantificador para a frente: **$\exists x.\; (\neg P(x) \lor Q)$**!
  *(Virou **$\exists x$**! Em português: "se todo mundo é mortal implica Q, basta haver um imortal para satisfazer a negação".)*
* **Versão B:** $\forall x.\; \big(P(x) \rightarrow Q\big)$ *(o $\forall x$ abraça a implicação inteira!)*
  Aqui o quantificador já está na frente: $\forall x.\; (\neg P(x) \lor Q)$, que exige **$\forall x$** em vez de $\exists x$! Sempre preste atenção ao alcance exato dos parênteses antes de mover qualquer quantificador para PNF.

### Tabela Resumo: As 4 Regras de Negação e PNF

| Fórmula Original | Forma Equivalente em PNF | Dica de Memória |
| :--- | :--- | :--- |
| $\neg(\forall x.\, \varphi(x))$ | $\exists x.\, \neg \varphi(x)$ | "Nem todo mundo passa" = "Existe alguém que falha" |
| $\neg(\exists x.\, \varphi(x))$ | $\forall x.\, \neg \varphi(x)$ | "Não existe ninguém que passa" = "Todo mundo falha" |
| $(\forall x.\, \varphi(x)) \rightarrow \psi$ *(com $x$ não livre em $\psi$)* | $\exists x.\, (\varphi(x) \rightarrow \psi)$ | Negação implícita no antecedente inverte $\forall$ para $\exists$! |
| $\psi \rightarrow (\forall x.\, \varphi(x))$ *(com $x$ não livre em $\psi$)* | $\forall x.\, (\psi \rightarrow \varphi(x))$ | No consequente (positivo), $\forall$ mantém seu tipo $\forall$ |

### Por que a Skolemização Preserva Apenas Equisatisfatibilidade?
Compare $\varphi = \forall x \, \exists y.\, R(x, y)$ com sua forma skolemizada $\varphi_{\text{Sk}} = \forall x.\, R(x, f(x))$:
* $\varphi$ fala apenas do predicado $R$ (a assinatura original não tem o símbolo $f$). Qualquer modelo $\mathcal{M}$ que satisfaça $\varphi$ pode ser estendido escolhendo para $f(x)$ um dos $y$ que existem para cada $x$, satisfazendo $\varphi_{\text{Sk}}$.
* E se $\varphi_{\text{Sk}}$ for satisfatível, esquecer a função $f$ deixa $\varphi$ satisfeita no mesmo domínio!
* Portanto, $\varphi$ é SAT **se e somente se** $\varphi_{\text{Sk}}$ é SAT ($\varphi \equiv_{\text{sat}} \varphi_{\text{Sk}}$) — exatamente o que um provador por refutação precisa [19].

---

## Roteiro de Laboratório

1. Sobre $D = \{1, 2, 3\}$, invente uma interpretação $\mathcal{I}(R)$ diferente da usada na Seção 1 onde tanto $\forall x \, \exists y.\, R(x, y)$ quanto $\exists y \, \forall x.\, R(x, y)$ sejam **verdadeiras**.
2. Traduza para FOL com igualdade os três axiomas de uma relação de equivalência (reflexiva, simétrica e transitiva).
3. Aplique NNF, PNF, Skolemização e clausificação manual à fórmula $\neg\big(\exists x \, \forall y.\, R(x, y) \rightarrow \forall y \, \exists x.\, R(x, y)\big)$ e compare as constantes/funções de Skolem geradas.
4. Analise `if (x == y && a > 0) { assert(f(x) + a > f(y)); }` e classifique quais símbolos pertencem a EUF (`f`) e quais exigem LIA (`+`, `>`, `0`) [1].

---

## Referências

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[19]** Laura Kovács & Andrei Voronkov — *First-Order Theorem Proving and VAMPIRE*.
