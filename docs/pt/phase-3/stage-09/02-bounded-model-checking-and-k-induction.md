# 02 — Bounded Model Checking (BMC) e Indução-k

[Índice do Estágio 09](./README.md) | [Anterior: 01 — ROBDDs Canónicos e Verificação CTL Simbólica](./01-robdds-and-symbolic-ctl.md) | [Próximo: 03 — BMC Direto em Código: CBMC, JBMC e Kani](./03-cbmc-jbmc-and-kani.md)

---

Apesar do sucesso extraordinário dos ROBDDs em controladores digitais, na segunda metade dos anos 1990 ficou claro que eles falham diante de circuitos aritméticos (multiplicadores, comparadores largos, *hashes*) onde o tamanho do BDD explode exponencialmente independentemente da ordem de variáveis. Ao mesmo tempo, solucionadores **SAT** modernos (CDCL) e **SMT** (como Z3) tornavam-se capazes de resolver fórmulas com centenas de milhares de variáveis em segundos.

Em 1999, Armin Biere, Alessandro Cimatti, Edmund Clarke e Yunshan Zhu propuseram uma viragem pragmática: **Bounded Model Checking (BMC)** [5, 38]. Em vez de tentar construir todos os estados alcançáveis para o infinito de uma vez, o BMC faz uma pergunta muito mais focada a um solucionador SAT/SMT: *"Desenrolando o sistema por exatamente $k$ passos a partir do início, existe alguma execução que quebre a propriedade?"* E para recuperar o poder de **provar segurança para infinitos passos**, combinamos BMC com **Indução-$k$** [5, 38].

---

## Conceitos e Terminologia

### 1. Verificação Limitada (*Bounded*)
* **Desenrolamento (*Unrolling*) até Profundidade $k$:** Criar $k+1$ cópias separadas das variáveis de estado — $s_0, s_1, s_2, \dots, s_k$ — ligadas passo a passo pela relação de transição $T(s_i, s_{i+1})$ [38].
* **Fórmula de BMC ($\Phi_k$):** Uma única fórmula lógica (sem operadores temporais!) cuja satisfatibilidade (SAT) significa exatamente *"existe um contraexemplo de até $k$ passos"* [38].
* **Incompletude Limitada:** Se $\Phi_k$ for **SAT**, o solucionador entrega os valores exatos de $s_0, \dots, s_k$ e o bug é **100% real**. Mas se $\Phi_k$ for **UNSAT**, provamos apenas que *não há erros nos primeiros $k$ passos* — um erro que só aconteça no passo $k+1$ ainda pode existir! [1, 38]

### 2. De *Bug-Hunting* a Prova Ilimitada
* **Limiar de Completude (*Completeness Threshold*, $\mathcal{CT}$):** Um número mágico $M$ (por exemplo, o **diâmetro de recorrência** do grafo finito — o caminho mais longo sem repetir estados) tal que, se não há falhas até $k = \mathcal{CT}$, não há falhas em profundidade nenhuma [38]. (Na prática, calcular $\mathcal{CT}$ exato costuma ser tão difícil quanto verificar o sistema inteiro!)
* **Indução-$k$ (*$k$-Induction*, Sheeran et al., 2000):** Técnica prática que transforma BMC numa prova completa para **todos** os passos ($t \ge 0$), dividindo a prova em um **Caso Base** (BMC de $k$ passos) e um **Passo Indutivo** sobre $k$ passos arbitrários [5, 38].
* **Contraexemplo à Indução (CTI):** Um estado inalcançável que satisfaz a propriedade $P$ por $k$ passos mas viola $P$ no passo seguinte, fazendo o passo indutivo falhar mesmo quando o sistema real é seguro!
* **Caminho Simples (*Simple Path Constraint*):** Restrição extra exigindo que $s_0, s_1, \dots, s_k$ sejam todos distintos entre si ($s_i \neq s_j$), impedindo que ciclos inalcançáveis enganem a indução-$k$ num sistema finito [38].

---

## 1. Formulação Matemática e Desenrolamento Explícito para $k = 0, 1, 2$

Dado um sistema descrito pelo predicado inicial $I(s)$, relação de transição $T(s, s')$ e invariante de segurança desejado $P(s)$, a fórmula de BMC para profundidade $k$ é [38]:

$$\Phi_k \triangleq I(s_0) \;\land\; \left(\bigwedge_{i=0}^{k-1} T(s_i, s_{i+1})\right) \;\land\; \left(\bigvee_{i=0}^{k} \neg P(s_i)\right)$$

**Como ler em português:** *"O sistema começa num estado inicial válido $s_0$, dá $k$ passos válidos consecutivos ($s_0 \to s_1 \to \dots \to s_k$), **e** em pelo menos um desses estados ($s_0$ ou $s_1$ ou $\dots$ ou $s_k$) a propriedade $P$ é falsa ($\neg P$)."*

### 1.1 Exemplo Trabalhado Passo a Passo: $\Phi_0, \Phi_1, \Phi_2$

Considere um contador de 2 bits ($x \in \{0, 1, 2, 3\}$) onde:
* Estado inicial: $I(x) \triangleq (x = 0)$
* Transição (incremento limitado com bug): $T(x, x') \triangleq \big(x < 2 \to x' = x + 1\big) \land \big(x = 2 \to x' = 3\big) \land \big(x = 3 \to x' = 3\big)$ (ou simplesmente $x' = (x + 1) \bmod 4$)
* Propriedade desejada: $P(x) \triangleq (x \neq 2)$, ou seja, $\neg P(x) \triangleq (x = 2)$.

Vamos expandir explicitamente $\Phi_k$ para $k = 0, 1, 2$:

1. **Para $k = 0$ (0 passos — checa apenas o início):**
   $$\Phi_0 \equiv I(x_0) \land \neg P(x_0) \equiv (x_0 = 0) \land (x_0 = 2)$$
   * Resultado no SAT/SMT: **UNSAT**! ($x_0$ não pode ser `0` e `2` ao mesmo tempo.)

2. **Para $k = 1$ (1 passo):**
   $$\Phi_1 \equiv I(x_0) \land T(x_0, x_1) \land \big(\neg P(x_0) \lor \neg P(x_1)\big)$$
   Substituindo $T(x_0, x_1) \equiv (x_1 = (x_0 + 1) \bmod 4)$:
   $$\Phi_1 \equiv (x_0 = 0) \land (x_1 = 1) \land (x_0 = 2 \lor x_1 = 2)$$
   * Resultado no SAT/SMT: **UNSAT**! (Em 1 passo só chegamos a $x_1 = 1 \neq 2$.)

3. **Para $k = 2$ (2 passos):**
   $$\Phi_2 \equiv I(x_0) \land T(x_0, x_1) \land T(x_1, x_2) \land \big(\neg P(x_0) \lor \neg P(x_1) \lor \neg P(x_2)\big)$$
   Substituindo: $x_0 = 0 \implies x_1 = 1 \implies x_2 = 2$, que satisfaz $\neg P(x_2)$!
   * Resultado no SAT/SMT: **SAT!** O solucionador devolve a atribuição concreta **`x_0 = 0, x_1 = 1, x_2 = 2`**, que é exatamente o **contraexemplo mais curto** (comprimento 2)! [38]

### 1.2 Como o BMC Codifica *Liveness* (LTL) com *Loop-Back*
E se quisermos usar BMC para checar uma propriedade infinita como $\Box\Diamond p$ (ou seja, procurar um *lasso* violando-a, onde $\Diamond\Box\neg p$ vale)? Basta exigir que o último estado $s_k$ volte a algum estado anterior $s_l$ ($0 \le l \le k$):

$$\text{Loop}_k \triangleq \bigvee_{l=0}^{k} (s_k = s_l)$$

Por exemplo, para $k = 3$, queremos um caminho $s_0 \to s_1 \to s_2 \to s_3$ onde $s_3 = s_1$ (fechando o ciclo $s_1 \to s_2 \to s_1 \to \dots$) e **todos** os estados dentro do ciclo ($s_1, s_2$) satisfazem $\neg p$. Se essa fórmula for SAT no Z3, o solucionador entrega o *lasso* exato $s_0 \to (s_1 \to s_2)^\omega$ [38]!

### 1.3 Protótipo Executável em Python (`z3-solver`)
Veja como a fórmula inteira de BMC ($\Phi_k$) e Indução-$k$ ($\text{Step}_k$) se traduz em 20 linhas de Python usando Z3:

```python
from z3 import Int, And, Or, Not, Solver, sat

def trans(x, x_next):
    # Contador seguro 0 -> 1 -> 2 -> 0, mais componente inalcançável 4 -> 5 -> 6 -> 7
    return Or(
        And(x == 0, x_next == 1), And(x == 1, x_next == 2), And(x == 2, x_next == 0),
        And(x == 4, x_next == 5), And(x == 5, x_next == 6), And(x == 6, x_next == 7),
        And(x == 7, x_next == 7),
    )

def prop(x):
    return x != 7

# Indução-k com caminhos simples para k = 1..5
for k in range(1, 6):
    s = Solver()
    xs = [Int(f"x_{i}") for i in range(k + 1)]
    for x in xs:
        s.add(x >= 0, x <= 7)
    for i in range(k):
        s.add(prop(xs[i]), trans(xs[i], xs[i + 1]))
    # Restrição de caminhos simples (todos os estados distintos!)
    for i in range(k + 1):
        for j in range(i + 1, k + 1):
            s.add(xs[i] != xs[j])
    s.add(Not(prop(xs[k])))
    print(f"Step_{k}:", "SAT (CTI)" if s.check() == sat else "UNSAT (PROVADO!)")
```
Ao rodar este script, você verá `Step_1`, `Step_2` e `Step_3` retornarem `SAT (CTI)` (`4->5->6->7`), e exatamente em **`Step_4`** retornar **`UNSAT (PROVADO!)`**, provando `x != 7` para infinitos passos!

---

## 2. Indução-$k$: Como Provar Segurança Sem Limite de Passos

Suponha agora que o contador do exemplo seja corrigido para contar apenas **`0 -> 1 -> 2 -> 0`** (o estado `3` nunca é alcançado a partir de `0`, embora na tabela de transição da máquina de 2 bits exista a transição `3 -> 3`, ou `2` errado? Vamos escolher um exemplo cristalino!).

Considere a máquina de 2 bits ($x \in \{0, 1, 2, 3\}$) com:
* Inicial: $I(x) \triangleq (x = 0)$
* Transições: `0 -> 1`, `1 -> 0`, `2 -> 3`, `3 -> 3` (repare que o componente `{2, 3}` é totalmente **inalcançável** a partir de `0`!).
* Invariante que queremos provar: $P(x) \triangleq (x \neq 3)$.

Se rodarmos BMC até $k = 100$, $\Phi_k$ será sempre **UNSAT** — mas o BMC puro nunca pode garantir o passo $k = 101$! Vamos aplicar **Indução-$k$** [5, 38]:

```mermaid
flowchart TD
    START["Invariante P, Sistema (I, T), começar com k = 1"] --> BASE["1. Caso Base (BMC): I(s0) ∧ T(s0..sk-1) ∧ ¬(P(s0) ∧ ... ∧ P(sk-1))"]
    BASE -->|"SAT"| BUG["Contraexemplo Real Encontrado!"]
    BASE -->|"UNSAT"| STEP["2. Passo Indutivo: (∧ P(si) ∧ T(si,si+1)) ∧ SimplePaths ∧ ¬P(sk)"]
    STEP -->|"UNSAT"| PROVED["PROVA COMPLETA: P vale para todo t >= 0!"]
    STEP -->|"SAT (CTI encontrado!)"| INC["Incrementar k <- k + 1 (ou fortalecer P)"]
```

### 2.1 Por que $k = 1$ Falha Sem Fortalecimento (Passo a Passo do CTI!)

No passo $k = 1$, verificamos duas fórmulas:
1. **Caso Base ($\text{Base}_1$):** $I(x_0) \land \neg P(x_0) \equiv (x_0 = 0) \land (x_0 = 3) \implies$ **UNSAT** (passa!).
2. **Passo Indutivo ($\text{Step}_1$):** *"Partindo de **qualquer** estado $x_0$ onde $P(x_0)$ valha (sem exigir $I(x_0)$!), é possível dar 1 passo até $x_1$ e violar $P(x_1)$?"*
   $$\text{Step}_1 \equiv P(x_0) \land T(x_0, x_1) \land \neg P(x_1) \equiv (x_0 \neq 3) \land T(x_0, x_1) \land (x_1 = 3)$$
   * **O que o solucionador SMT responde?** **SAT!** Ele escolhe **`x_0 = 2`** e **`x_1 = 3`**!
   * Observe: `x_0 = 2` satisfaz $P(2)$ ($2 \neq 3$), tem transição válida `2 -> 3`, e `x_1 = 3` viola $P(3)$! Logo `x_0 = 2` é um **Contraexemplo à Indução (CTI)**! Ele **não** é um bug real do sistema (porque `2` é inalcançável a partir de `0`), mas o passo indutivo $k=1$ não sabe disso!

### 2.2 Como Resolver a Falha da Indução-$k$?

Existem três caminhos clássicos:
1. **Aumentar $k$ com Caminhos Simples (*Simple Paths*):**
   * Vamos tentar **$k = 2$** no nosso exemplo! Agora exigimos 2 passos consecutivos onde $P$ vale em $x_0$ e $x_1$, todos os estados $x_0, x_1, x_2$ são distintos ($x_0 \neq x_1 \land x_0 \neq x_2 \land x_1 \neq x_2$), e $x_2 = 3$.
   * Qual estado chega a `3`? Apenas `2 -> 3` ou `3 -> 3`. Como $P(x_1)$ proíbe $x_1 = 3$, temos de ter $x_1 = 2$. Mas **nenhum** estado diferente de `2` e `3` vai para `2`! Logo não existe $x_0$ válido que vá para $x_1 = 2$!
   * Resultado de $\text{Step}_2$: **UNSAT!** A propriedade $P(x) \triangleq (x \neq 3)$ fica **100% provada para infinitos passos**!
2. **Fortalecimento Manual do Invariante:** Se em vez de provar apenas $x \neq 3$, fortalecermos para $P'(x) \triangleq (x = 0 \lor x = 1)$ (que é **indutivo**!), já funciona em $k = 1$ porque nem `2` nem `3` satisfazem $P'(x_0)$!
3. **IC3 / PDR (Automatização do Fortalecimento):** Em sistemas maiores, aumentar $k$ até o caminho simples máximo pode explodir; o algoritmo **IC3/PDR** (visto no Módulo 01) descobre automaticamente lemas que bloqueiam os CTIs como `x != 2` para manter $k = 1$ [1].

---

## 3. Comparação: BDDs vs. BMC vs. Indução-$k$ / IC3

| Dimensão | BDDs (NuSMV) | BMC Puro (SAT/SMT) | Indução-$k$ / IC3 |
| :--- | :--- | :--- | :--- |
| **Força Principal** | Prova completa CTL e *liveness* em modelos de controle [38] | Caça ultrarrápida a bugs profundos mesmo com aritmética [5, 38] | Prova completa de *safety* para profundidade infinita sem BDDs [1, 5] |
| **Fraqueza Principal** | Sensível à ordem de variáveis; explode em multiplicadores [38] | Só prova até $k$ passos (incompleto sozinho!) [1, 38] | Indução-$k$ falha se exigir $k$ enorme sem fortalecimento |
| **Ferramentas** | NuSMV, nuXmv | CBMC, JBMC, Kani, Apalache [5] | SymbiYosys, nuXmv (`ic3`) [1, 5] |

---

## 4. Armadilhas Críticas

1. **Declarar "Código Seguro" após BMC UNSAT sem Limite de Completude:** `BMC UNSAT at k=15` **não** é prova de ausência de bugs — significa apenas que não existe falha em até 15 passos [1, 38]. Só é prova completa se $k \ge \mathcal{CT}$ ou se passar o passo indutivo!
2. **Esquecer a Restrição de Caminhos Simples ($\bigwedge_{i<j} s_i \neq s_j$):** Imagine no nosso exemplo que o estado inalcançável `2` tivesse uma transição para si mesmo (`2 -> 2`) além de `2 -> 3`. Sem a restrição de caminhos simples, o solucionador repetiria `2 -> 2 -> ... -> 2 -> 3` para *qualquer* $k = 1, 2, 3, \dots, 1000$, fazendo a indução-$k$ **nunca terminar** mesmo num sistema de 4 estados!
3. **Confundir $k$ Passos do Modelo com $k$ Chamadas de Alto Nível:** Se um algoritmo distribuído leva 5 passos só para trocar uma mensagem, $k=10$ cobre apenas 2 mensagens!

---

## 5. Roteiro de Laboratório (Semana 18 — Parte 1)

Experimente diretamente em Python com `z3-solver` [5, 38]:

1. **Prototipagem de BMC ($\Phi_0, \Phi_1, \Phi_2$) em Z3:**
   * Modele o contador `0 -> 1 -> 2 -> 0` junto ao componente inalcançável `4 -> 5 -> 6 -> 7` (3 bits, $x \in 0..7$) com propriedade $P(x) \triangleq (x \neq 7)$.
   * Execute o laço de BMC em Z3 para $k = 0, 1, \dots, 6$ e confirme que $\Phi_k$ é sempre UNSAT.
2. **Teste de CTI e Caminhos Simples na Indução-$k$:**
   * Implemente $\text{Step}_k$ em Z3 **sem** $x_i \neq x_j$ (adicionando `4 -> 4` no grafo inalcançável) e observe o CTI repetindo `4` eternamente.
   * Ative a restrição de caminhos simples ($x_i \neq x_j$ para todo $i < j$) e verifique exatamente em qual valor de $k$ ($k = 4$) $\text{Step}_k$ vira **UNSAT**, provando $x \neq 7$ para sempre!

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[5]** hohieuai/awesome-formal-verification - GitHub.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 6 — *Bounded Model Checking*).

---

## Navegação

* **Topo:** [Índice do Estágio 09](./README.md)
* **Anterior:** [01 — ROBDDs Canónicos e Verificação CTL Simbólica](./01-robdds-and-symbolic-ctl.md)
* **Próximo:** [03 — BMC Direto em Código: CBMC, JBMC e Kani](./03-cbmc-jbmc-and-kani.md)
