# 01 — Clausificação e Prova por Refutação e Saturação

[Índice do Estágio](./README.md) | [Próximo: 02 — Resolução Ordenada e Cálculo de Superposição](./02-ordered-resolution-and-superposition.md)

---

Suponha que você precisa provar automaticamente uma propriedade sobre um sistema de permissões ou uma biblioteca matemática: *"Todo usuário possui pelo menos uma chave válida; quem possui uma chave válida pode autenticar; Alice é uma usuária; portanto, existe uma chave com a qual Alice pode autenticar."*

Se tentarmos validar isso testando todos os usuários e chaves possíveis em um domínio infinito (como strings ou inteiros), um algoritmo de força bruta nunca terminará. Por outro lado, se enviarmos quantificadores aninhados ($\forall$ junto com $\exists$) para um solucionador SMT tradicional, o *E-matching* pode devolver `unknown` porque não sabe inventar o termo existencial certo [6]. Os **Provadores Automáticos de Teoremas (ATPs)** resolvem esse problema convertendo todas as fórmulas para um formato uniforme sem quantificadores (**clausificação**) e aplicando um ciclo de **saturação por refutação** até derivar uma contradição explícita ($\square$) [17, 19].

---

## Conceitos Fundamentais e Terminologia

* **Prova por Refutação ($\Gamma \cup \{\neg C\}$):** Em vez de tentar construir uma prova direta de $C$ a partir dos axiomas $\Gamma$, assumimos os axiomas $\Gamma$ **junto com a negação da conjetura** ($\neg C$) e tentamos provar que esse conjunto é impossível (*insatisfatível*).
* **Cláusula de Primeira Ordem:** Disjunção ($\lor$) de literais positivos ou negativos (ex.: $\neg \text{User}(X) \lor \text{Auth}(X)$). Por convenção, **todas as variáveis dentro de uma cláusula são implicitamente universais ($\forall$)**, e variáveis de cláusulas diferentes têm escopos independentes.
* **Clausificação:** Sequência sintática de passos que transforma fórmulas arbitrárias com $\rightarrow, \leftrightarrow, \neg, \forall, \exists$ num conjunto plano de cláusulas, preservando **equisatisfatibilidade** [17, 19].
* **Miniscoping:** Técnica de empurrar quantificadores ($\forall$ e $\exists$) o mais para dentro possível da árvore da fórmula *antes* de Skolemizar, reduzindo a aridade (número de argumentos) das funções de Skolem.
* **Função / Constante de Skolem:** Símbolo novo inventado pelo algoritmo para eliminar um quantificador existencial ($\exists y$) [19].
  * Se $\exists y$ **não** está dentro de nenhum $\forall$, vira uma **constante de Skolem** fixa (ex.: `sk_c`).
  * Se $\exists y$ está dentro de $\forall x_1, \dots, x_k$, o valor de $y$ pode depender de quem são $x_1, \dots, x_k$ — então $y$ vira uma **função de Skolem** $sk(x_1, \dots, x_k)$!
* **Clausificação Estrutural (Tseitin em FOL):** Se uma fórmula tem muitos `↔` (*se e somente se*) ou `∨` sobre `∧`, distribuir diretamente explode o número de cláusulas exponencialmente. A clausificação estrutural cria predicados auxiliares $def(x_1, \dots, x_k)$ para subfórmulas internas, mantendo o tamanho linear [17, 19].
* **Universo de Herbrand ($H_U$) e Base de Herbrand ($H_B$):**
  * $H_U$ é o conjunto de **todos os termos sem variáveis** (*ground*) que podem ser montados combinando as constantes e funções do problema (se não houver nenhuma constante inicial, adiciona-se uma constante fictícia $a$) [18, 19].
  * $H_B$ é o conjunto de **todos os átomos sem variáveis** formados aplicando os predicados aos termos de $H_U$.
* **Teorema de Herbrand:** Um conjunto de cláusulas de primeira ordem $S$ é insatisfatível se e somente se existir um subconjunto **finito** de instâncias *ground* de $S$ (obtido trocando variáveis por termos de $H_U$) que é proposicionalmente insatisfatível [18, 19].
* **Unificador Mais Geral (MGU) e *Lifting*:** Em vez de chutar termos de $H_U$, o algoritmo de unificação encontra a substituição mínima $\theta$ que torna dois literais iguais. Isso "levanta" (*lifting*) infinitas provas *ground* para uma única regra simbólica [18, 19].
* ***Occurs Check* e *Standardizing Apart*:** *Standardizing apart* renomeia as variáveis de cada cláusula antes de unificar para evitar colisão de nomes; *occurs check* impede substituições circulares impossíveis como $X \mapsto f(X)$.
* **Saturação e Subsunção (*Subsumption*):** Aplicar regras de inferência em loop até derivar $\square$ (**refutação**) ou não haver inferências novas (**conjunto saturado**). A subsunção apaga cláusulas fracas que já são cobertas por cláusulas mais gerais [17, 19].

---

## 1. As Regras Matemáticas da Clausificação

A base da prova por refutação em FOL é:

$$\Gamma \models C \quad \Longleftrightarrow \quad \Gamma \cup \{\neg C\} \text{ é insatisfatível}$$

* **Como ler em português:** A conjetura $C$ é consequência lógica inevitável dos axiomas $\Gamma$ se e somente se é impossível satisfazer ao mesmo tempo todos os axiomas de $\Gamma$ e a negação de $C$.
* **Exemplo concreto:** Se $\Gamma = \{\text{Human}(\text{socrates}),\; \forall x.\,(\text{Human}(x) \rightarrow \text{Mortal}(x))\}$ e $C = \text{Mortal}(\text{socrates})$, então assumir $\neg \text{Mortal}(\text{socrates})$ junto com $\Gamma$ produz contradição.

Para empurrar a negação para dentro até os átomos (Forma Normal Negativa — NNF), usamos as identidades de dualidade de quantificadores:

$$\neg (\forall x.\, \varphi) \;\equiv\; \exists x.\, (\neg \varphi) \qquad \text{e} \qquad \neg (\exists x.\, \varphi) \;\equiv\; \forall x.\, (\neg \varphi)$$

* **Como ler em português:** Negar que "para todo $x$ vale $\varphi$" equivale a dizer "existe pelo menos um $x$ onde $\varphi$ é falso"; negar que "existe um $x$ onde vale $\varphi$" equivale a dizer "para todo $x$, $\varphi$ é falso".
* **Exemplo concreto:** Negar a conjetura "existe uma chave $k$ que Alice possui e é válida" ($\neg \exists k.\, (\text{Owns}(\text{alice}, k) \land \text{Valid}(k))$) vira "para toda chave $k$, ou Alice não a possui ou ela não é válida" ($\forall k.\, (\neg \text{Owns}(\text{alice}, k) \lor \neg \text{Valid}(k))$).

### Cuidado Vital na Skolemização: $\forall x \exists y$ vs. $\exists y \forall x$
* **$\forall x.\, \exists y.\, \text{KeyOf}(x, y)$:** *"Todo usuário $x$ tem alguma chave $y$."* A chave pode ser diferente para cada usuário! Logo, $y$ depende de $x$ e vira a função **$sk(x)$**: $\forall x.\, \text{KeyOf}(x, sk(x))$.
* **$\exists y.\, \forall x.\, \text{MasterKey}(y, x)$:** *"Existe uma mesma chave mestra $y$ que abre para todo usuário $x$."* Aqui $y$ é escolhido antes de $x$ e vale para todos! Logo, $y$ vira uma **constante** fixa **$c$**: $\forall x.\, \text{MasterKey}(c, x)$.

---

## 2. Exemplo Trabalhado Completo: Clausificação + Unificação + Refutação

Vamos provar a propriedade da abertura do módulo usando o pipeline completo de um ATP.

**Axiomas ($\Gamma$):**
* $A_1$: $\forall x.\, \bigl(\text{User}(x) \rightarrow \exists k.\, (\text{Key}(k) \land \text{Owns}(x, k))\bigr)$
* $A_2$: $\forall k.\, (\text{Key}(k) \rightarrow \text{Valid}(k))$
* $A_3$: $\text{User}(\text{alice})$

**Conjetura ($C$):** $\exists k.\, (\text{Owns}(\text{alice}, k) \land \text{Valid}(k))$

### Etapa 1 — Negar a Conjetura ($\neg C$) e Retificar Variáveis
Formamos $S_0 = \{A_1, A_2, A_3, \neg C\}$ e garantimos nomes distintos em cada quantificador:
* $A_1$: $\forall x.\, \bigl(\neg \text{User}(x) \lor \exists k_1.\, (\text{Key}(k_1) \land \text{Owns}(x, k_1))\bigr)$
* $A_2$: $\forall k_2.\, (\neg \text{Key}(k_2) \lor \text{Valid}(k_2))$
* $A_3$: $\text{User}(\text{alice})$
* $\neg C$: $\neg \exists k_3.\, (\text{Owns}(\text{alice}, k_3) \land \text{Valid}(k_3))$

### Etapa 2 — Forma Normal Negativa (NNF) em $\neg C$
Empurramos $\neg$ para dentro em $\neg C$ usando $\neg \exists$ e De Morgan:
$$\neg C \;\equiv\; \forall k_3.\, (\neg \text{Owns}(\text{alice}, k_3) \lor \neg \text{Valid}(k_3))$$

### Etapa 3 — Skolemização (com *Miniscoping*)
Em $A_1$, $\exists k_1$ está dentro do escopo de $\forall x$. Substituímos $k_1$ pela função de Skolem **`sk(x)`**:
* $A_1$: $\forall x.\, \bigl(\neg \text{User}(x) \lor (\text{Key}(sk(x)) \land \text{Owns}(x, sk(x)))\bigr)$
*(Note que $\neg C$ virou $\forall k_3$, portanto **não** gera função de Skolem!)*

### Etapa 4 — PNF, Remoção de $\forall$ e Distribuição para CNF
Movemos os $\forall$ para fora, omitimos o prefixo $\forall$ e distribuímos $\lor$ sobre $\land$ em $A_1$:
* **Cláusula 1** (de $A_1$, ramo esquerdo): $\neg \text{User}(x_1) \lor \text{Key}(sk(x_1))$
* **Cláusula 2** (de $A_1$, ramo direito): $\neg \text{User}(x_2) \lor \text{Owns}(x_2, sk(x_2))$
* **Cláusula 3** (de $A_2$): $\neg \text{Key}(k_2) \lor \text{Valid}(k_2)$
* **Cláusula 4** (de $A_3$): $\text{User}(\text{alice})$
* **Cláusula 5** (de $\neg C$): $\neg \text{Owns}(\text{alice}, k_3) \lor \neg \text{Valid}(k_3)$

*(Nota: se $A_1$ tivesse mais 10 subfórmulas com `↔`, o ATP evitaria a explosão criando um predicado auxiliar `def(x)` via clausificação estrutural: $\neg \text{User}(x) \lor \text{def}(x)$, $\neg \text{def}(x) \lor \text{Key}(sk(x))$, $\neg \text{def}(x) \lor \text{Owns}(x, sk(x))$.)*

### Etapa 5 — Cálculo Passo a Passo de Unificação (Martelli–Montanari) e Refutação
Como o algoritmo encontra o MGU entre dois literais? Veja num exemplo de unificação:
* Queremos unificar $P(X, f(a))$ com $P(g(Y), f(Y))$:
  1. Decomposição de $P$: $\{X \stackrel{?}{=} g(Y),\; f(a) \stackrel{?}{=} f(Y)\}$.
  2. Eliminação de $X$: $\theta = \{X \mapsto g(Y)\}$, resta $\{f(a) \stackrel{?}{=} f(Y)\}$.
  3. Decomposição de $f$: $\{a \stackrel{?}{=} Y\}$.
  4. Orientação e eliminação: $Y \mapsto a$. Substituindo em $X \mapsto g(Y)$, obtemos $\theta = \{X \mapsto g(a),\; Y \mapsto a\}$!
  5. *(Se tivéssemos $X \stackrel{?}{=} f(X)$, a regra **occurs check** falharia na hora porque $X$ ocorre dentro de $f(X)$.)*

Agora aplicamos resolução binária + MGU no nosso problema:
1. Resolve **Cláusula 1** e **Cláusula 4** ($\theta_1 = \{x_1 \mapsto \text{alice}\}$):
   $$\text{Cláusula 6}: \;\text{Key}(sk(\text{alice}))$$
2. Resolve **Cláusula 2** e **Cláusula 4** ($\theta_2 = \{x_2 \mapsto \text{alice}\}$):
   $$\text{Cláusula 7}: \;\text{Owns}(\text{alice}, sk(\text{alice}))$$
3. Resolve **Cláusula 3** e **Cláusula 6** ($\theta_3 = \{k_2 \mapsto sk(\text{alice})\}$):
   $$\text{Cláusula 8}: \;\text{Valid}(sk(\text{alice}))$$
4. Resolve **Cláusula 5** e **Cláusula 7** ($\theta_4 = \{k_3 \mapsto sk(\text{alice})\}$):
   $$\text{Cláusula 9}: \;\neg \text{Valid}(sk(\text{alice}))$$
5. Resolve **Cláusula 8** e **Cláusula 9**:
   $$\text{Cláusula 10}: \;\square \quad (\text{Cláusula Vazia!})$$

### Qual é o Universo de Herbrand $H_U$ deste Exemplo?
A assinatura clausal tem uma constante (`alice`) e uma função unária (`sk`). Logo, $H_U$ é infinito:
$$H_U = \{\text{alice},\; sk(\text{alice}),\; sk(sk(\text{alice})),\; sk(sk(sk(\text{alice}))),\; \dots\}$$
A Base de Herbrand $H_B$ contém todos os átomos formados com `User`, `Key`, `Owns`, `Valid` aplicados a esses termos. Pelo **Teorema de Herbrand**, bastou instanciar $x_1 = x_2 = \text{alice}$ e $k_2 = k_3 = sk(\text{alice})$ — um conjunto finito de 5 instâncias *ground* — para obter contradição proposicional [18, 19]!

---

## 3. Loop de Saturação e Eliminação de Redundância

```mermaid
flowchart TD
    S0["S0 = Axiomas Gamma U {NOT Conjetura C}"] -->|"Retificar -> NNF -> Skolem -> PNF -> CNF"| CL["Conjunto Inicial de Cláusulas S"]
    CL --> LOOP{"Loop de Saturação"}
    LOOP -->|"Selecionar cláusulas e unificar (MGU)"| INF["Gerar Inferências (Resolução / Superposição)"]
    INF --> RED["Eliminar Redundâncias (Tautologia / Subsumption)"]
    RED --> CHECK{"Derivou cláusula vazia □?"}
    CHECK -->|"Sim"| REF(["UNSAT -> Teorema Provado!"])
    CHECK -->|"Não"| SATCHECK{"Restam novas inferências não-redundantes?"}
    SATCHECK -->|"Sim"| LOOP
    SATCHECK -->|"Não"| SAT(["Conjunto Saturado -> Conjetura Falsa / Modelo Existe"])
```

### Subsunção na Prática (*Forward* vs. *Backward*)
| Situação | Cláusula em Banco ($S$) | Nova Cláusula ($N$) | Ação do Provador |
| :--- | :--- | :--- | :--- |
| **Forward Subsumption** | $C = \text{User}(x)$ | $N = \text{User}(\text{alice}) \lor \text{Guest}(y)$ | Como $\{x \mapsto \text{alice}\}$ faz $C\sigma \subseteq N$, $N$ é mais fraca $\implies$ **descarta $N$**! |
| **Backward Subsumption** | $D = \text{User}(\text{bob}) \lor \text{Admin}(z)$ | $N = \text{User}(x)$ | $N$ é mais forte que $D$ $\implies$ **apaga $D$** e guarda $N$! |
| **Tautologia** | — | $N = \neg \text{Key}(x) \lor \text{Key}(x)$ | Sempre verdadeira $\implies$ **descarta $N$** imediatamente. |

---

## Armadilhas Comuns

1. **Skolemizar *antes* de negar a conjetura:** A negação $\neg C$ deve ser aplicada **antes** de clausificar. Se você Skolemizar $C = \exists k.\, P(k)$ como $P(c)$ e depois negar para $\neg P(c)$, trocou $\forall k.\,\neg P(k)$ por $\neg P(c)$ — destruindo a corretude (*soundness*) da prova!
2. **Esquecer *standardizing apart*:** Tentar unificar $\neg P(x) \lor Q(x)$ com $P(f(x))$ usando o mesmo nome $x$ falha no *occurs check* ($x \stackrel{?}{=} f(x)$) quando na verdade $x_1 \mapsto f(x_2)$ unifica normalmente!
3. **Achar que não terminar significa bug no ATP:** FOL é **semi-decidível** (Teorema de Church–Turing): se a conjetura for falsa e só existirem modelos infinitos, o loop gera cláusulas infinitamente ($sk(\text{alice}), sk(sk(\text{alice})), \dots$). Por isso rodamos buscadores de modelos finitos (**Mace4**) em paralelo [5, 31].

---

## Roteiro de Laboratório

1. Converta manualmente para forma clausal (mostrando NNF, *miniscoping* e Skolemização passo a passo):
   * $\forall x.\, (\text{Node}(x) \rightarrow \exists y.\, \text{Edge}(x, y))$
   * $\exists x.\, \forall y.\, \text{Rel}(x, y)$
   * A negação da conjetura: $\forall x.\, \exists y.\, (P(x) \rightarrow Q(x, y))$
2. Derive manualmente $\square$ por resolução binária + MGU para um problema transitivo de ancestralidade: $\text{Parent}(\text{ana}, \text{bia})$, $\text{Parent}(\text{bia}, \text{caio})$, $\forall x, y.\,(\text{Parent}(x, y) \rightarrow \text{Anc}(x, y))$, $\forall x, y, z.\,(\text{Anc}(x, y) \land \text{Anc}(y, z) \rightarrow \text{Anc}(x, z))$, conjetura $\text{Anc}(\text{ana}, \text{caio})$.
3. Construa os primeiros 5 elementos do Universo de Herbrand $H_U$ para uma assinatura com constante `zero`, função unária `s(_)` e função binária `add(_, _)`.

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[18]** Automated Reasoning - Stanford Encyclopedia of Philosophy ([Artigo](https://plato.stanford.edu/archives/fall2016/entries/reasoning-automated/))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notas](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
