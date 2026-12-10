# 01 — Algoritmo CDCL e Solucionadores SAT Modernos

[Índice do Estágio](./README.md) | [Próximo: 02 — Arquitetura DPLL(T) e Teorias SMT Fundamentais](./02-dpll-t-and-smt-theories.md)

---

Imagine um problema cotidiano de engenharia: você gerencia **60 *feature flags*** booleanas num servidor em produção, com centenas de regras de dependência e conflito ("se `flag_cache` estiver ativa e `flag_strict_auth` estiver desligada, `flag_audit` precisa estar ativa", etc.). Se tentar testar todas as combinações por força bruta, há $2^{60} \approx 1{,}15 \times 10^{18}$ configurações — levaria séculos mesmo num supercomputador. Um algoritmo simples de tentativa e erro recursivo (*backtracking* clássico) também trava frequentemente porque, se um conflito real depende de duas flags escolhidas no topo da árvore, ele desperdiça tempo exponencial testando milhões de combinações de 40 flags irrelevantes no meio (*thrashing*).

No entanto, um solucionador SAT moderno como **CaDiCaL** ou **Kissat** resolve instâncias de verificação com **milhões** de cláusulas e centenas de milhares de variáveis em segundos [1, 5, 25]. Essa revolução veio da transição do algoritmo **DPLL** clássico para o **CDCL (*Conflict-Driven Clause Learning*)**, somada a estruturas de dados pensadas para não tocar na memória sem necessidade (*Two-Watched Literals*) e certificados independentes de prova (`DRAT`/`LRAT`) [5, 25].

---

## Conceitos Fundamentais e Terminologia

Antes de rastrear o algoritmo passo a passo, cada termo e símbolo usado neste módulo é definido do zero abaixo:

### 1. Vocabulário Básico de Busca Booleana
* **Átomo Booleano ($x_i$) e Literal ($l$):** Um átomo é uma variável que só pode valer verdadeiro ($\top$ / `1`) ou falso ($\bot$ / `0`). Um **literal** é um átomo positivo ($x_i$) ou sua negação ($\neg x_i$, também escrita como $\overline{x_i}$).
* **Cláusula ($C$) e CNF:** Uma **cláusula** é um "OU" lógico ($\lor$) de literais, por exemplo $(x_1 \lor \neg x_2 \lor x_3)$. Uma fórmula está em **CNF** (*Forma Normal Conjuntiva*) quando é um "E" lógico ($\land$) de cláusulas — todas as cláusulas precisam ser verdadeiras simultaneamente.
* **Atribuição Parcial ($M$):** Lista ordenada (uma pilha cronológica) dos literais assumidos como verdadeiros até agora. Por exemplo, $M = [x_1^d@1, \neg x_2@1]$ significa que $x_1$ foi escolhido como verdadeiro no nível 1 e $x_2$ foi deduzido como falso no mesmo nível.
* **Nível de Decisão (*Decision Level* — `dl`):** Contador inteiro de quantas escolhas heurísticas ("chutes" controlados) estão ativas na pilha $M$.
  * O **nível `0`** contém apenas literais obrigatoriamente verdadeiros desde o início (cláusulas unitárias originais), sem nenhuma escolha.
  * Cada nova decisão incrementa `dl` em 1 (`dl + 1`). Escrevemos $l^d@k$ para um literal **decidido** no nível $k$, e $l@k$ para um literal **propagado** (deduzido à força) no nível $k$.
* **Cláusula Unitária e BCP (*Boolean Constraint Propagation*):** Dada uma atribuição parcial $M$, uma cláusula $(l_1 \lor l_2 \lor \dots \lor l_m)$ está **unitária** quando $m - 1$ dos seus literais já são falsos segundo $M$, e o único literal restante $l_i$ ainda não recebeu valor. Para que a fórmula inteira não falhe, $l_i$ **tem** de ser verdadeiro — então o solucionador atribui $l_i = \top$ automaticamente. Repetir essa dedução em cascata até não haver mais cláusulas unitárias chama-se **BCP** (propagação booleana de restrições) [5, 18].
* **Literal Vigiado / *Two-Watched Literals* (2WL):** Estrutura de dados inventada no solucionador Chaff e consolidada no MiniSat [5, 25]. Em vez de contar quantos literais falsos existem em cada cláusula, o solucionador escolhe **apenas dois literais** por cláusula para "vigiar". Enquanto nenhum dos dois vigiados virar falso, é matematicamente impossível a cláusula ter $m-1$ literais falsos — logo o solucionador **nem olha** para ela durante atribuições ou desfazimentos (*backjumping*) [25].

### 2. Análise de Conflito e Aprendizagem
* **Conflito ($\kappa$) e Cláusula Conflituosa:** Acontece quando *todos* os literais de alguma cláusula da fórmula se tornam falsos sob a atribuição atual $M$.
* **Grafo de Implicação (*Implication Graph*):** Grafo direcionado acíclico (DAG) que registra a "árvore genealógica" de cada dedução:
  * Cada vértice é um literal atribuído $l@dl$.
  * Decisões ($l^d@dl$) não têm arestas de entrada.
  * Para cada literal propagado $l@dl$ forçado por uma cláusula razão (*antecedent / reason clause*) $C = (\overline{a_1} \lor \dots \lor \overline{a_r} \lor l)$, existem arestas entrando em $l@dl$ vindas dos vértices $a_1, \dots, a_r$ (cujas atribuições tornaram os outros literais de $C$ falsos).
  * O nó final $\kappa$ recebe arestas vindas das negações de todos os literais da cláusula conflituosa.
* **UIP e 1-UIP (*First Unique Implication Point*):** No grafo de implicação, olhe para os vértices do nível de decisão atual (`dl`). Um **UIP** é qualquer vértice que serve de "gargalo obrigatório": **todos** os caminhos que saem da última decisão $l^d@dl$ e chegam ao conflito $\kappa$ passam por ele. A própria decisão $l^d@dl$ é sempre um UIP (trivial); o **1-UIP** é o UIP mais próximo do conflito $\kappa$ (o primeiro encontrado ao caminhar para trás a partir de $\kappa$) [5, 25].
* **Cláusula Aprendida (*Learned Clause*) e Cláusula Asserente (*Asserting Clause*):** Nova cláusula deduzida aplicando passos de resolução a partir da cláusula de conflito até restar **exatamente um** literal do nível de decisão atual (o complemento do 1-UIP). Como ela contém apenas um literal do nível atual e todos os outros são falsos em níveis estritamente menores, ela é chamada de *asserting clause*: imediatamente após voltar atrás, ela torna-se unitária!
* ***Backjumping* Não-Cronológico e *Assertion Level*:** Ao contrário do DPLL (que apenas volta de `dl` para `dl - 1`), o CDCL pula diretamente para o **segundo maior nível de decisão** presente na cláusula aprendida (chamado *assertion level*; ou nível `0` se a cláusula aprendida for unitária). Tudo o que foi decidido entre o *assertion level* e `dl` é descartado de uma só vez [5, 25].

### 3. Heurísticas, Reinícios e Certificados
* **VSIDS (*Variable State Independent Decaying Sum*) e LRB:** Heurísticas que pontuam cada variável conforme a frequência com que aparece em conflitos recentes (aplicando decaimento exponencial periódico às pontuações antigas). Assim, o motor escolhe primeiro as variáveis envolvidas no "gargalo" atual do problema [5].
* **LBD (*Literal Block Distance*) e Reinícios (*Restarts*):** **LBD** mede quantos níveis de decisão distintos aparecem numa cláusula aprendida (quanto menor o LBD, mais "compacta" e valiosa ela é; LBD = 2 é uma cláusula "cola" / *glue clause*). **Reiniciar** descarta toda a pilha $M$ voltando ao nível `0`, **mas mantém todas as cláusulas aprendidas**, impedindo que escolhas iniciais ruins prendam a busca (usando sequências de Luby ou gatilhos adaptativos estilo Glucose).
* **Esquecimento de Cláusulas (*Clause Deletion*):** Guardar milhões de cláusulas aprendidas deixa a BCP lenta. Periodicamente o solucionador apaga cláusulas pouco usadas com LBD alto.
* **Certificados DRAT / LRAT:** Arquivos de auditoria emitidos quando o resultado é `UNSAT`. Registram passo a passo as cláusulas derivadas (e apagadas) para que um verificador minúsculo e independente (`drat-trim` ou `cake_lpr`) confirme que o solucionador não tinha nenhum bug [5].
* **MiniSat, Kissat e CaDiCaL:** **MiniSat** é o código didático clássico (~1.500 linhas em C++) que popularizou o CDCL; **Kissat** é um motor em C altamente otimizado para competições; **CaDiCaL** é um motor moderno, limpo e incremental usado, entre outros, dentro da tática `bv_decide` do Lean 4 [5].

---

## 1. Do DPLL Clássico ao Sistema de Transição do CDCL

No **DPLL clássico (1962)**, o algoritmo mantém uma árvore binária cronológica: escolhe uma variável $p$, propaga cláusulas unitárias, e se der conflito desfaz apenas a última escolha feita. Se o erro real foi causado por $x_1 = \top$ no nível 1, mas $x_2, x_3, \dots, x_{40}$ foram decididos depois, o DPLL testa todas as $2^{39}$ combinações dessas 39 variáveis irrelevantes antes de voltar ao nível 1!

O **CDCL** substitui a árvore rígida por um sistema de estados $(M, F)$, onde $M$ é a trilha de literais atribuídos e $F$ é o banco de cláusulas (originais $\cup$ aprendidas):

$$\text{Decide}: \quad (M, F) \;\Longrightarrow\; (M \, l^d, F) \quad \text{se } l \notin M \text{ e } \overline{l} \notin M$$

* **Como ler em português:** Se nem o literal $l$ nem sua negação $\overline{l}$ aparecem na atribuição atual $M$, o solucionador escolhe $l$ como verdadeiro, acrescenta $l^d$ ao final de $M$ e incrementa o nível de decisão (`dl`).
* **Exemplo concreto:** Com $F = \{(x_1 \lor x_2), (\neg x_1 \lor x_3)\}$ e $M = []$, decidimos $x_1 = \top$, resultando em $M = [x_1^d@1]$.

$$\text{Propagate}: \quad (M, F) \;\Longrightarrow\; (M \, l_C, F) \quad \text{se } (C \lor l) \in F \text{ e } \overline{C} \subseteq M \text{ e } l, \overline{l} \notin M$$

* **Como ler em português:** Se existe uma cláusula $(C \lor l)$ em $F$ tal que as negações de todos os literais de $C$ já estão em $M$ (ou seja, toda a parte $C$ é falsa) e $l$ ainda está livre, então $l$ é forçado a ser verdadeiro e anotado em $M$ com referência à cláusula razão $C$.
* **Exemplo concreto:** Com $M = [x_1^d@1]$ e a cláusula $(\neg x_1 \lor x_3)$, a negação de $\neg x_1$ é $x_1 \in M$, então $x_3$ é propagado no nível 1: $M = [x_1^d@1, x_3@1]$.

$$\text{Learn \& Backjump}: \quad (M_{\le k} \, M_{> k}, F) \;\Longrightarrow\; (M_{\le k} \, l'_{D \lor l'}, F \cup \{D \lor l'\})$$

* **Como ler em português:** Ao detectar um conflito, derivamos a cláusula aprendida $(D \lor l')$ pelo corte **1-UIP**, onde $l'$ é o único literal do nível atual e todos os literais de $D$ ficaram falsos no nível $\le k$ (*assertion level* $k$). Adicionamos $(D \lor l')$ a $F$, apagamos da pilha tudo acima do nível $k$ ($M_{>k}$) e propagamos imediatamente $l'$ no nível $k$!
* **Exemplo concreto:** Se estamos no nível 5 e aprendemos $(\neg x_1 \lor \neg x_4)$ onde $x_1$ foi atribuído no nível 1 e $x_4$ no nível 5, o segundo maior nível é $k = 1$. Saltamos direto do nível 5 para o nível 1 (descartando os níveis 2, 3, 4 e 5!) e propagamos $\neg x_4@1$.

---

## 2. Por que *Two-Watched Literals* (2WL) Evita Visitar Cláusulas?

Considere uma cláusula de 5 literais: $C = (x_1 \lor \neg x_2 \lor x_3 \lor x_4 \lor \neg x_5)$. Imagine que temos 1 milhão de cláusulas desse tipo e o solucionador decide $x_3 = \bot$ e depois faz *backjump* desfazendo $x_3$. Se usássemos um contador `num_false` por cláusula, teríamos que visitar todas as cláusulas contendo $x_3$ tanto ao atribuir quanto ao desfazer!

Com **Two-Watched Literals**:
1. Escolhemos apenas 2 literais vigiados, digamos $w_1 = x_1$ e $w_2 = \neg x_2$. Registramos $C$ apenas nas listas `watch[¬x1]` e `watch[x2]` (disparadas quando $w_1$ ou $w_2$ ficam falsos).
2. **Invariante fundamental:** Enquanto nem $w_1$ nem $w_2$ forem falsos, existem pelo menos 2 literais que *não são falsos* em $C$ — logo é impossível $C$ ser unitária ou conflituosa!
3. Se $x_3$ virar falso, **ninguém visita $C$**!
4. Se $w_1 = x_1$ virar falso ($x_1 = \bot$):
   * Olhamos o outro vigiado $w_2 = \neg x_2$. Se $\neg x_2$ já for verdadeiro, $C$ já está satisfeita — não fazemos nada.
   * Senão, percorremos $C$ procurando algum outro literal que não seja falso (por exemplo, $x_4$). Se acharmos, **movemos o ponteiro** de $w_1$ para $x_4$ e saímos.
   * Se **nenhum** outro literal for não-falso, então todos além de $w_2$ são falsos! Se $w_2$ estiver livre, **propagamos $w_2$**; se $w_2$ também for falso, temos **conflito**!
5. **Bônus no *backjumping*:** Ao voltar para um nível anterior e apagar valores da pilha $M$, **não mexemos nos ponteiros 2WL**! Desfazer atribuições só transforma literais falsos em indefinidos, preservando automaticamente o invariante de que os 2 literais vigiados não são falsos.

---

## 3. Traço Manual Completo de CDCL: Grafo de Implicação e Derivação 1-UIP

Vamos acompanhar **passo a passo** um exemplo completo com 2 níveis de decisão para ver o grafo de implicação, o corte 1-UIP e o *backjumping* não-cronológico funcionando juntos.

Considere o conjunto de cláusulas $F$:
* $C_1 = (\neg x_1 \lor x_2)$
* $C_2 = (\neg x_1 \lor x_3)$
* $C_3 = (\neg x_4 \lor \neg x_2 \lor x_5)$
* $C_4 = (\neg x_4 \lor x_6)$
* $C_5 = (\neg x_5 \lor \neg x_6 \lor x_7)$
* $C_6 = (\neg x_5 \lor \neg x_7)$

### Passo a passo da execução:
1. **Nível 1 — Decisão:** Escolhemos $x_1 = \top$, isto é, $x_1^d@1$.
   * **BCP:** $C_1 = (\neg x_1 \lor x_2)$ fica unitária $\implies$ propaga $x_2@1$ (razão $C_1$).
   * **BCP:** $C_2 = (\neg x_1 \lor x_3)$ fica unitária $\implies$ propaga $x_3@1$ (razão $C_2$).
   * Nenhuma cláusula unitária restante. Pilha: $M = [x_1^d@1, x_2@1, x_3@1]$.
2. **Nível 2 — Decisão:** Escolhemos $x_8 = \top$, isto é, $x_8^d@2$ (variável irrelevante para o conflito que virá!). Nenhuma propagação ocorre.
3. **Nível 3 — Decisão:** Escolhemos $x_4 = \top$, isto é, $x_4^d@3$.
   * **BCP em $C_3$:** Como $x_4@3$ e $x_2@1$ são verdadeiros, $C_3 = (\neg x_4 \lor \neg x_2 \lor x_5)$ propaga $x_5@3$ (razão $C_3$).
   * **BCP em $C_4$:** $C_4 = (\neg x_4 \lor x_6)$ propaga $x_6@3$ (razão $C_4$).
   * **BCP em $C_5$:** $C_5 = (\neg x_5 \lor \neg x_6 \lor x_7)$ propaga $x_7@3$ (razão $C_5$).
   * **Conflito em $C_6$:** Em $C_6 = (\neg x_5 \lor \neg x_7)$, tanto $x_5@3$ quanto $x_7@3$ são verdadeiros — ambos os literais de $C_6$ ficaram falsos! Conflito $\kappa$ no nível `dl = 3`.

### Grafo de Implicação no Conflito

```mermaid
flowchart LR
    X1["x1^d @1"] -->|"C1"| X2["x2 @1"]
    X1 -->|"C2"| X3["x3 @1"]
    X8["x8^d @2"]
    X4["x4^d @3"] -->|"C3"| X5["x5 @3 (1-UIP!)"]
    X2 -->|"C3"| X5
    X4 -->|"C4"| X6["x6 @3"]
    X5 -->|"C5"| X7["x7 @3"]
    X6 -->|"C5"| X7
    X5 -->|"C6"| K(("Conflito κ"))
    X7 -->|"C6"| K
```

Observe os nós do nível atual (`dl = 3`): $x_4^d@3$, $x_5@3$, $x_6@3$, $x_7@3$.
* **Qual é o 1-UIP?** Note que todos os caminhos de $x_4^d@3$ até $\kappa$ passam por $x_4^d@3$, mas há dois caminhos saindo de $x_4^d@3$: via $x_5@3 \to \kappa$ e via $x_6@3 \to x_7@3 \to \kappa$. Portanto, $x_5@3$ **não** está no caminho via $x_6@3$! O único gargalo obrigatório do nível 3 para todos os caminhos até $\kappa$ é $x_4^d@3$ (que aqui coincide com a decisão do nível 3 — mas vamos acompanhar o algoritmo de resolução reversa para confirmar!).

### Derivando a Cláusula Aprendida por Resolução Reversa

Começamos pela cláusula conflituosa $C_{\text{conf}} = C_6 = (\neg x_5 \lor \neg x_7)$, que tem **dois** literais do nível 3 ($\neg x_5$ e $\neg x_7$). Enquanto houver mais de um literal do nível 3, resolvemos pelo literal atribuído por último na pilha $M$:
1. Na pilha $M = [\dots, x_4^d@3, x_5@3, x_6@3, x_7@3]$, o último atribuído presente em $C_{\text{conf}}$ é $x_7@3$ (razão $C_5 = \neg x_5 \lor \neg x_6 \lor x_7$).
   * Resolvendo $(\neg x_5 \lor \neg x_7)$ com $(\neg x_5 \lor \neg x_6 \lor x_7)$ eliminando $x_7$:
     $$\text{Resolvente}_1 = (\neg x_5 \lor \neg x_6)$$
   * Quantos literais do nível 3 ainda restam? Dois ($x_5@3$ e $x_6@3$). Continuamos!
2. O último atribuído agora é $x_6@3$ (razão $C_4 = \neg x_4 \lor x_6$).
   * Resolvendo $(\neg x_5 \lor \neg x_6)$ com $(\neg x_4 \lor x_6)$ eliminando $x_6$:
     $$\text{Resolvente}_2 = (\neg x_4 \lor \neg x_5)$$
   * Ainda há dois literais do nível 3 ($x_4@3$ e $x_5@3$). Continuamos!
3. O último atribuído agora é $x_5@3$ (razão $C_3 = \neg x_4 \lor \neg x_2 \lor x_5$).
   * Resolvendo $(\neg x_4 \lor \neg x_5)$ com $(\neg x_4 \lor \neg x_2 \lor x_5)$ eliminando $x_5$:
     $$C_{\text{learned}} = (\neg x_2 \lor \neg x_4)$$
4. **Parada!** Quantos literais do nível 3 existem em $C_{\text{learned}} = (\neg x_2 \lor \neg x_4)$? **Exatamente um:** $\neg x_4$ (nível 3), enquanto $\neg x_2$ pertence ao nível **1**!

*(Nota: se no passo anterior $x_6$ não existisse e $C_5$ fosse apenas $(\neg x_5 \lor x_7)$, a resolução no passo 1 daria $(\neg x_5)$, que já tem 1 literal do nível 3 — provando que $x_5$ seria o 1-UIP e evitando continuar até $x_4$!)*

### *Backjumping* Não-Cronológico
* A cláusula aprendida é $C_7 = (\neg x_2 \lor \neg x_4)$.
* O maior nível em $C_7$ é `3` ($\neg x_4$), e o **segundo maior nível** (*assertion level*) é **`1`** ($\neg x_2$).
* O CDCL **salta diretamente do nível 3 para o nível 1**, apagando tanto a decisão $x_4^d@3$ quanto a decisão irrelevante $x_8^d@2$!
* No nível 1, $x_2@1$ já é verdadeiro, então $C_7 = (\neg x_2 \lor \neg x_4)$ torna-se **imediatamente unitária** e propaga $\neg x_4@1$! Tudo que dependia de $(x_2 \land x_4)$ foi podado de uma vez só para o resto da busca.

---

## 4. Ciclo Completo do CDCL (Fluxograma)

```mermaid
flowchart TD
    START(["Início: Nível 0 + BCP Inicial"]) --> DEC{"Todas as variáveis atribuídas?"}
    DEC -->|"Sim"| SAT(["Retornar SAT + Modelo"])
    DEC -->|"Não"| PICK["Decide: Escolher literal via VSIDS / LRB (dl + 1)"]
    PICK --> BCP["BCP via Two-Watched Literals"]
    BCP --> CONF{"Conflito κ detetado?"}
    CONF -->|"Não"| DEC
    CONF -->|"Sim"| DL0{"Nível de decisão == 0?"}
    DL0 -->|"Sim"| UNSAT(["Retornar UNSAT + Prova DRAT/LRAT"])
    DL0 -->|"Não"| ANALYZE["Analisar Grafo de Implicação (1-UIP)"]
    ANALYZE --> LEARN["Adicionar Cláusula Aprendida + Backjump ao Assertion Level"]
    LEARN --> RESTART{"Critério de Reinício / Limpeza?"}
    RESTART -->|"Sim"| DO_RST["Restart (mantém aprendidas) / Reduzir cláusulas LBD alto"]
    DO_RST --> BCP
    RESTART -->|"Não"| BCP
```

---

## 5. Formato DIMACS CNF e Prática com CaDiCaL / MiniSat

Solucionadores SAT leem o formato textual **DIMACS CNF**. A primeira linha não comentada tem `p cnf <num_vars> <num_clauses>`, e cada linha seguinte lista inteiros separados por espaço terminados por `0` (positivos são $x_i$, negativos são $\neg x_i$):

```text
c Exemplo simples: (x1 OR x2) AND (NOT x1 OR x3) AND (NOT x2 OR NOT x3)
p cnf 3 3
1 2 0
-1 3 0
-2 -3 0
```

### Gerador Python Completo: Coloração de Grafos + Tseitin + Quebra de Simetria

O programa abaixo gera duas instâncias DIMACS para o grafo completo $K_4$ (4 vértices todos ligados entre si): com $k=3$ cores é impossível (`UNSAT`) e com $k=4$ é possível (`SAT`). Também inclui um exemplo da codificação linear de **Tseitin** para um circuito `XOR` em cadeia, evitando explosão exponencial [4, 25]:

```python
def encode_k_coloring(
    num_vertices: int,
    edges: list[tuple[int, int]],
    k: int,
    path: str,
    break_symmetry: bool = True,
) -> None:
    """Codifica k-coloracao de grafo em DIMACS CNF com quebra opcional de simetria."""
    def var(v: int, c: int) -> int:
        return v * k + c + 1  # Variaveis 1 .. num_vertices * k

    clauses: list[list[int]] = []

    # 1. At-Least-One: cada vertice v tem pelo menos uma cor
    for v in range(num_vertices):
        clauses.append([var(v, c) for c in range(k)])

    # 2. At-Most-One (pares): cada vertice v tem no maximo uma cor
    for v in range(num_vertices):
        for c1 in range(k):
            for c2 in range(c1 + 1, k):
                clauses.append([-var(v, c1), -var(v, c2)])

    # 3. Restricao de aresta: u e v adjacentes nao podem ter a mesma cor
    for u, v in edges:
        for c in range(k):
            clauses.append([-var(u, c), -var(v, c)])

    # 4. Quebra de simetria: fixa vertice 0 na cor 0 (corta k! permutacoes)
    if break_symmetry and num_vertices > 0 and k > 0:
        clauses.append([var(0, 0)])

    num_vars = num_vertices * k
    with open(path, "w", encoding="utf-8") as f:
        f.write(f"c {k}-coloring V={num_vertices} E={len(edges)}\n")
        f.write(f"p cnf {num_vars} {len(clauses)}\n")
        for cl in clauses:
            f.write(" ".join(map(str, cl)) + " 0\n")


def encode_tseitin_xor(a: int, b: int, out: int) -> list[list[int]]:
    """Clausulas de Tseitin para out <-> (a XOR b): apenas 4 clausulas lineares."""
    return [
        [-out, -a, -b],
        [-out, a, b],
        [out, -a, b],
        [out, a, -b],
    ]


if __name__ == "__main__":
    k4_edges = [(0, 1), (0, 2), (0, 3), (1, 2), (1, 3), (2, 3)]
    encode_k_coloring(4, k4_edges, 3, "k4_3col.cnf")
    encode_k_coloring(4, k4_edges, 4, "k4_4col.cnf")
    print("Gerados k4_3col.cnf (UNSAT) e k4_4col.cnf (SAT).")
```

### Comandos e Saída Esperada Comentada

```bash
python3 gen_coloring.py
cadical k4_4col.cnf
cadical k4_3col.cnf k4_3col.drat
drat-trim k4_3col.cnf k4_3col.drat
```

Saída comentada típica do **CaDiCaL**:
```text
c --- [ resolving ] ----------------------------------------------------------
s SATISFIABLE
v 1 -2 -3 -4 -5 6 -7 -8 -9 -10 11 -12 -13 -14 -15 16 0
c conflicts:                 0   (    0.00 /sec)
c propagations:             16   ( 16000.0 /sec)
```
* Como ler `v 1 -2 -3 -4 ... 16 0`: cada inteiro positivo é uma variável verdadeira no modelo encontrado! Aqui `1` ($v_0$ cor 0), `6` ($v_1$ cor 1), `11` ($v_2$ cor 2) e `16` ($v_3$ cor 3) são verdadeiros, formando uma 4-coloração válida de $K_4$.
* Para `k4_3col.cnf`, o CaDiCaL imprime `s UNSATISFIABLE` e escreve o certificado no arquivo `k4_3col.drat`. Em seguida, `drat-trim` audita cada passo da prova e imprime `s VERIFIED`, garantindo que a impossibilidade é matematicamente verdadeira mesmo se houvesse algum bug nas heurísticas do CaDiCaL [5].

---

## Armadilhas Comuns

1. **Distributividade ingênua em vez de Tseitin:** Expandir $(a_1 \land b_1) \lor \dots \lor (a_n \land b_n)$ por distributividade cria $2^n$ cláusulas antes mesmo de o solucionador começar. Sempre use **Tseitin** (introduzindo uma variável auxiliar por subexpressão) para manter o tamanho linear [4, 25].
2. **Codificação *At-Most-One* quadrática para domínios grandes:** Gerar pares $-\!x_i \lor -\!x_j$ para $N = 10\,000$ valores produz $\approx 5 \times 10^7$ cláusulas. Acima de $N \approx 20$, use codificação sequencial (*sequential counter*) ou binária em $\mathcal{O}(N)$ cláusulas.
3. **Esquecer quebra de simetria em problemas combinatórios:** Se as cores $\{0, 1, 2, 3\}$ ou os servidores $\{S_1, \dots, S_k\}$ são intercambiáveis, o solucionador pode explorar $k!$ variações idênticas de um mesmo fracasso. Fixar o primeiro elemento (`var(0, 0)`) reduz ordens de grandeza no número de conflitos.
4. **Confiar em `UNSAT` sem certificado em sistemas críticos:** Pré-processadores agressivos (*inprocessing*) ocasionalmente tiveram bugs raros em competições. Exija emissão e verificação de certificados **DRAT/LRAT** em pipelines críticos [5].

---

## Roteiro de Laboratório (Semana 5)

1. Instale **CaDiCaL** (ou **MiniSat**) e `drat-trim` [5].
2. Adapte o script Python acima para resolver *N-Queens* ($N = 8, 12, 20$) ou escalonamento de tarefas com dependências em DIMACS CNF.
3. Compare o número de conflitos e tempo no CaDiCaL com e sem quebra de simetria, e compare uma expressão de 15 `XOR`s codificada por distributividade vs. Tseitin [4, 5].
4. Gere o certificado DRAT para `k4_3col.cnf` (ou uma instância *Pigeonhole Principle* $PHP_{n}^{n+1}$) e verifique-o com `drat-trim`.

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[4]** Formal verification - University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[18]** Automated Reasoning - Stanford Encyclopedia of Philosophy ([Artigo](https://plato.stanford.edu/archives/fall2016/entries/reasoning-automated/))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Texto](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
