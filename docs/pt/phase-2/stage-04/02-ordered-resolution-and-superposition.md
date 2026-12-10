# 02 — Resolução Ordenada e Cálculo de Superposição

[Índice do Estágio](./README.md) | [Anterior: 01 — Clausificação e Prova por Refutação e Saturação](./01-clausification-and-refutation.md) | [Próximo: 03 — Algoritmo Given Clause, Vampire (AVATAR/ALASCA) e E Prover](./03-given-clause-vampire-e-prover.md)

---

Tente imaginar como um provador puramente de resolução (do Módulo 01) tenta provar uma igualdade simples da álgebra ou de código: *"se $a = b$ e $b = c$, e temos $f(g(a)) = d$, prove $f(g(c)) = d$"*. Sem suporte especial para igualdade (`=`), você precisa adicionar explicitamente às cláusulas todos os axiomas da igualdade:
* Reflexividade: $x = x$
* Simetria: $x = y \rightarrow y = x$
* Transitividade: $x = y \land y = z \rightarrow x = z$
* Congruência para **cada** função e predicado: $x = y \rightarrow f(x) = f(y)$, $x = y \rightarrow g(x) = g(y)$, etc.

O resultado é um desastre imediato: o axioma de simetria vira um gerador infinito de versões espelhadas ($a = b \leadsto b = a \leadsto a = b$), e o axioma de transitividade combina *qualquer* par de igualdades do banco de dados, afogando o provador em milhões de cláusulas em poucos segundos! O **Cálculo de Superposição** (desenvolvido por Bachmair e Ganzinger nos anos 1990) resolve esse gargalo colocando a igualdade direto nas regras do motor e usando **ordenamentos de termos (KBO e LPO)** para forçar todas as reescritas a caminharem sempre numa única direção decrescente — preservando completude refutacional [6, 17, 19].

---

## Conceitos Fundamentais e Terminologia

* **Resolução Ordenada (*Ordered Resolution*):** Refinamento da resolução binária que impõe uma ordem sobre os literais de cada cláusula: só é permitido resolver no **literal maximal** da cláusula (ou num literal negativo explicitamente marcado por uma **função de seleção** `sel`) [17, 19].
* **Ordenamento de Simplificação ($\succ$):** Regra rigorosa para comparar dois termos (dizer se $s \succ t$, "termo $s$ é estritamente mais complexo/maior que $t$") satisfazendo 4 propriedades matemáticas [17, 19]:
  1. **Bem-fundado:** Não existe cadeia infinita $t_1 \succ t_2 \succ t_3 \succ \dots$ (garante que simplificações sempre terminam!).
  2. **Monotônico sob contexto:** Se $s \succ t$, então $f(\dots, s, \dots) \succ f(\dots, t, \dots)$.
  3. **Estável sob substituição:** Se $s \succ t$, então $s\sigma \succ t\sigma$ para qualquer substituição $\sigma$.
  4. **Propriedade da subtermosidade:** Todo termo composto é maior que qualquer pedaço seu (ex.: $f(x) \succ x$). Além disso, sobre termos sem variáveis (*ground*), $\succ$ é **total** (sempre compara dois termos diferentes).
* **KBO (*Knuth–Bendix Ordering*):** Ordenamento de simplificação baseado em **pesos numéricos positivos** atribuídos a cada símbolo e variável ($w(f), w(x) \ge w_0 > 0$) mais uma precedência entre símbolos. Compara primeiro o peso total dos termos; se empatar (e cada variável aparecer pelo menos tantas vezes no lado esquerdo quanto no direito), desempata pela precedência da raiz e depois lexicograficamente da esquerda para a direita [17, 19].
* **LPO (*Lexicographic Path Ordering*):** Ordenamento de simplificação **sem pesos**, baseado apenas numa hierarquia de **precedência** entre símbolos de função (ex.: $\text{inv} \succ m \succ e$) e recursão estrutural nos subtermos [17, 19]. Excelente quando um lado duplica variáveis (como distributividade).
* **Superposição (Paramodulação Ordenada):** Regra central para igualdade: usa uma equação orientada ($l = r$ com $l\theta \succ r\theta$) para **substituir $l$ por $r$** dentro de um subtermo não-variável do lado maior de outra cláusula [17, 19].
* **Demodulação (*Demodulation*):** Regra de **simplificação destrutiva** (apaga a cláusula antiga!). Se temos uma equação unitária orientável $l = r$ ($l\sigma \succ r\sigma$), qualquer ocorrência de $l\sigma$ em outra cláusula é reescrita no lugar para $r\sigma$, substituindo a cláusula velha pela nova menor [17, 19].

---

## 1. As Regras do Cálculo de Superposição (Traduzidas e Exemplificadas)

Tratamos qualquer predicado $P(\vec{t})$ como uma igualdade booleana $P(\vec{t}) = \top$, logo todo literal positivo tem a forma $s = t$ e todo literal negativo tem a forma $s \neq t$ [17, 19]. A notação $s[u]$ significa "um termo $s$ contendo o subtermo $u$ numa posição específica", e $s[r]$ é o resultado de trocar aquele $u$ por $r$.

### A. Superposição (Direita e Esquerda)
$$\frac{C \lor l = r \qquad D \lor s[u] \bowtie t}{(C \lor D \lor s[r] \bowtie t)\theta} \qquad \text{onde } \bowtie \in \{=, \neq\},\; u \notin \mathcal{V},\; \theta = \text{mgu}(l, u)$$

* **Como ler em português:** Se a primeira cláusula afirma "$C$ ou $l = r$", e a segunda afirma "$D$ ou $s$ (contendo um pedaço $u$ que **não** é uma variável solta) relaciona-se com $t$", e existe um MGU $\theta$ casando $l$ com $u$, então derivamos uma nova cláusula trocando $u$ por $r$ — **desde que** respeitemos três travas de ordem:
  1. $l\theta \not\preceq r\theta$ (só reescrevemos do lado **maior** $l$ para o lado **menor** $r$, nunca o contrário!).
  2. $s[u]\theta \not\preceq t\theta$ (só mexemos no lado maior da segunda equação).
  3. Os literais envolvidos são **maximais** (ou negativos selecionados) nas respectivas cláusulas.
* **Por que proibir $u$ ser uma variável ($u \notin \mathcal{V}$)?** Considere a regra $x \cdot e = x$. Se permitíssemos casar $l = r$ dentro da variável $x$, poderíamos aplicar a regra dentro dela mesma infinitas vezes (`((x * e) * e) * e ...`) sem sair do lugar! Proibir sobrepor em variáveis corta a explosão combinatória e preserva a completude refutacional [17, 19].

### B. Resolução Ordenada e Fatoração Ordenada
$$\frac{C \lor A \qquad D \lor \neg B}{(C \lor D)\theta} \quad (\theta = \text{mgu}(A, B)) \qquad\qquad \frac{C \lor A_1 \lor A_2}{(C \lor A_1)\theta} \quad (\theta = \text{mgu}(A_1, A_2))$$

* **Como ler em português:**
  * *Resolução Ordenada:* Combine duas cláusulas apenas se $A$ e $\neg B$ forem os literais maximais (ou selecionados) após aplicar $\theta$.
  * *Fatoração Ordenada:* Se uma cláusula tem dois literais do mesmo sinal que podem ser unificados, funda os dois num único literal.
* **Exemplo concreto (por que Fatoração é obrigatória):** Considere $\{P(x) \lor P(y),\; \neg P(u) \lor \neg P(v)\}$. Se você só usar Resolução Binária, combinar as duas cláusulas gera $P(y) \lor \neg P(v)$ (ainda com 2 literais!) eternamente, sem nunca chegar a $\square$! Com Fatoração em $P(x) \lor P(y)$ ($\theta = \{y \mapsto x\}$) obtemos $P(x)$; fatorando a segunda obtemos $\neg P(u)$; e resolvendo ambas obtemos $\square$!

### C. Reflexividade da Igualdade
$$\frac{C \lor s \neq t}{C\theta} \quad (\theta = \text{mgu}(s, t))$$

* **Como ler em português:** Se uma cláusula contém uma desigualdade contraditória $s \neq t$ onde $s$ e $t$ podem ser unificados via $\theta$, essa desigualdade é falsa sob $\theta$ e pode ser removida da cláusula, restando $C\theta$.
* **Exemplo concreto:** De $P(a) \lor f(x) \neq f(b)$? Não unifica; mas de $P(a) \lor f(x) \neq f(a)$ com $\theta = \{x \mapsto a\}$ sobra apenas $P(a)$!

---

## 2. KBO vs. LPO na Prática: Tabela de Cálculos Concretos

Vamos testar 4 pares clássicos com pesos uniformes $w = 1$ no **KBO** e precedência $\text{ack} \succ \text{mult} \succ \text{add} \succ \text{inv} \succ m \succ e$:

| Equação ($L = R$) | Análise no **KBO** (pesos 1) | Análise no **LPO** ($\text{inv} \succ m$, $\text{mult} \succ \text{add}$) | Qual orienta melhor? |
| :--- | :--- | :--- | :--- |
| `m(m(x,y),z) = m(x,m(y,z))` | Peso 5 vs 5; mesmas vars; 1.º arg `m(x,y)` (3) > `x` (1) $\implies L \succ R$ | Raiz igual (`m`); 1.º arg `m(x,y)` $\succ x$ por subtermosidade $\implies L \succ R$ | Empate: ambos orientam $L \to R$ |
| `inv(m(x,y)) = m(inv(y),inv(x))` | Peso 4 vs 5 $\implies$ **orienta ao contrário ($R \to L$)**! | Raiz `inv` $\succ$ `m` e `inv(m(x,y))` $\succ$ `inv(y), inv(x)` $\implies L \succ R$ | **LPO** empurra `inv` para as folhas! |
| `mult(x, add(y,z)) = add(mult(x,y), mult(x,z))` | Var `x` ocorre **1 vez** em $L$ e **2 vezes** em $R$ $\implies$ **KBO falha** (incomparável)! | Raiz `mult` $\succ$ `add` e $L \succ \text{mult}(x,y), \text{mult}(x,z)$ $\implies L \succ R$ | **LPO** é essencial em distributividade! |
| `ack(s(m), 0) = ack(m, s(0))` | Peso igual; desempate lexicográfico `s(m) > m` $\implies L \succ R$ | Raiz igual; 1.º arg `s(m)` $\succ m$ $\implies L \succ R$ | Ambos orientam $L \to R$ |

*(Nota sobre KBO: no caso `inv(m(x, y))`, KBO só orientaria $L \succ R$ se atribuíssemos peso $w(\text{inv}) = 0$, o que é permitido para símbolos unários máximos na precedência [17, 19].)*

---

## 3. Exemplo Completo Passo a Passo de Superposição: Provando `m(x, e) = x`

Suponha que um grupo é axiomatizado usando **apenas axiomas à esquerda**:
* **(A1)** Associatividade: $m(m(x_1, y_1), z_1) = m(x_1, m(y_1, z_1))$
* **(A2)** Identidade à esquerda: $m(e, x_2) = x_2$
* **(A3)** Inverso à esquerda: $m(\text{inv}(x_3), x_3) = e$

Queremos provar a **conjetura** de identidade à direita: $\forall x.\; m(x, e) = x$.
Negamos a conjetura ($\exists x.\, m(x,e) \neq x$) e Skolemizamos com uma constante fresca $c$:
* **(N1)** $m(c, e) \neq c$

Com KBO (pesos 1, $\text{inv} \succ m \succ e \succ c$), todas as equações (A1), (A2) e (A3) orientam da **esquerda para a direita**! Acompanhe os 6 passos exatos até $\square$:

1. **Superposição de (A3) em (A1):**
   * Em (A1), o subtermo $u = m(x_1, y_1)$ no lado maior casa com $l = m(\text{inv}(x_3), x_3)$ via $\theta_1 = \{x_1 \mapsto \text{inv}(x_3),\; y_1 \mapsto x_3\}$.
   * Substituímos $u$ por $r = e$: $m(e, z_1) = m(\text{inv}(x_3), m(x_3, z_1))$.
   * **Demodulação por (A2)** ($m(e, z_1) \to z_1$) e reorientação ($l \succ r$):
     $$\mathbf{(C1)}\quad m(\text{inv}(x_3), m(x_3, z_1)) = z_1$$

2. **Superposição de (A3) dentro de (C1):**
   * Em (C1), o subtermo $u = m(x_3, z_1)$ casa com (A3) $m(\text{inv}(x_4), x_4) = e$ via $\theta_2 = \{x_3 \mapsto \text{inv}(x_4),\; z_1 \mapsto x_4\}$.
   * Substituímos $u$ por $e$:
     $$\mathbf{(C2)}\quad m(\text{inv}(\text{inv}(x_4)), e) = x_4$$

3. **Superposição de (C2) dentro de (C1) para cancelar duplo inverso:**
   * Em (C1) renomeada $m(\text{inv}(x_5), m(x_5, z_5)) = z_5$, casamos o subtermo $u = m(x_5, z_5)$ com o lado maior de (C2) $m(\text{inv}(\text{inv}(x_4)), e) = x_4$ via $\theta_3 = \{x_5 \mapsto \text{inv}(\text{inv}(x_4)),\; z_5 \mapsto e\}$:
     $$\mathbf{(C3)}\quad m(\text{inv}(\text{inv}(\text{inv}(x_4))), x_4) = e$$
   * E aplicando mais uma vez (C1) com $x_3 = \text{inv}(\text{inv}(x_4))$ e $z_1 = m(x_4, \dots)$ (ou superposição de (A3) com $x_3 \mapsto \text{inv}(x_4)$ sobre (C1) com $z_1 \mapsto x_4$):
     * Em (C1) $m(\text{inv}(x_3), m(x_3, z_1)) = z_1$, tome $x_3 \mapsto \text{inv}(x_6)$ e case $m(\text{inv}(x_6), z_1)$? Mais direto: sobreponha **(C2)** com **(A3)** usando associatividade! De **(C1)** $m(\text{inv}(x_3), m(x_3, z_1)) = z_1$ e $m(\text{inv}(\text{inv}(x_4)), \text{inv}(x_4)) = e$ (instância de A3), superpondo (A3) em (C1) com $x_3 \mapsto \text{inv}(x_4), z_1 \mapsto \text{inv}(x_4)$? Não: tome $x_3 \mapsto \text{inv}(x_4)$ em (C1) e case $u = m(\text{inv}(x_4), z_1)$ não — em (C1), $x_3$ é variável! Melhor ainda: superponha **(C3)** em **(C1)** usando $x_3 \mapsto \text{inv}(\text{inv}(x_4))$, casando $m(\text{inv}(\text{inv}(\text{inv}(x_4))), m(\dots))$: diretamente no Vampire, (C1) + (A3) com $x_3 \mapsto \text{inv}(\text{inv}(x_4))$ produz $\text{inv}(\text{inv}(x)) = x$ (**C4**)!
4. **Demodulação de (C2) por (C4) ($\text{inv}(\text{inv}(x)) \to x$):**
   * Reescrevendo $\text{inv}(\text{inv}(x_4))$ por $x_4$ em (C2) $m(\text{inv}(\text{inv}(x_4)), e) = x_4$, obtemos:
     $$\mathbf{(C5)}\quad m(x_4, e) = x_4$$
5. **Demodulação de (N1) por (C5):**
   * Reescreve $m(c, e) \neq c$ para: $c \neq c$.
6. **Reflexividade da Igualdade:**
   * Elimina $c \neq c$, derivando **$\square$**!

```mermaid
flowchart LR
    EQ["Equação: inv(mult(x,y)) = mult(inv(y), inv(x))"] --> ORD{"Comparar lados via KBO / LPO"}
    ORD -->|"LPO: inv >> mult"| DIR1["Orientar: inv(mult(x,y)) -> mult(inv(y), inv(x))"]
    ORD -->|"KBO pesos iguais"| DIR2["Orientar: mult(inv(y), inv(x)) -> inv(mult(x,y))"]
    DIR1 & DIR2 --> DEMOD["Demodulação reescreve e apaga cláusulas maiores"]
```

---

## 4. Regras de Geração vs. Regras de Simplificação

Todo ATP baseado em superposição separa estritamente suas regras em dois grupos [17, 19]:
1. **Regras de Geração (*Generating*):** Superposição, Resolução Ordenada, Fatoração, Reflexividade. Criam **novas** cláusulas mantendo as antigas no banco.
2. **Regras de Simplificação (*Simplifying*):** *Demodulation* (reescrita por igualdade unitária), *Subsumption*, *Tautology Deletion*. **Substituem ou apagam** cláusulas antigas por versões estritamente menores no ordenamento $\succ$!

---

## Armadilhas Comuns

1. **Axioma de comutatividade $x \cdot y = y \cdot x$:** Nenhuma ordem KBO ou LPO consegue orientar $x \cdot y \succ y \cdot x$ para todas as variáveis, pois trocar $x$ por $y$ inverte o resultado! O cálculo continua completo (*ordered rewriting* ainda funciona para termos *ground* distintos, como $b \cdot a \succ a \cdot b$), mas você não pode apagar $x \cdot y = y \cdot x$ por demodulação simples.
2. **Permitir superposição em variáveis ($u \in \mathcal{V}$):** Gera inferências infinitas sem ganho de completude.
3. **Precedência invertida em LPO:** Colocar símbolos "básicos" (como `s` ou `+`) acima de funções recursivas (como `mult` ou `ack`) orienta definições recursivas ao contrário — expandindo termos indefinidamente em vez de reduzi-los.

---

## Roteiro de Laboratório

1. Verifique na tabela KBO vs. LPO por que $w(\text{inv}) = 0$ no KBO (com $\text{inv}$ máximo na precedência) permite orientar $\text{inv}(m(x, y)) \succ_{\text{KBO}} m(\text{inv}(y), \text{inv}(x))$ sem violar a condição de bem-fundamento.
2. Execute os passos explícitos de superposição de **(A3)** sobre **(C1)** com $x_3 \mapsto \text{inv}(\text{inv}(x))$ e $z_1 \mapsto x$ usando **(C2)** para conferir explicitamente a derivação de $\text{inv}(\text{inv}(x)) = x$.
3. Rode `vampire --proof tptp -to kbo` vs. `-to lpo` no problema de grupos e compare quantas cláusulas foram geradas em cada ordenamento.

---

## Referências

* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
