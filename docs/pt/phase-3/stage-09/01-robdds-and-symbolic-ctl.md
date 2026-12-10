# 01 — ROBDDs Canónicos e Verificação CTL Simbólica (NuSMV/nuXmv)

[Índice do Estágio 09](./README.md) | [Próximo: 02 — Bounded Model Checking e Indução-k](./02-bounded-model-checking-and-k-induction.md)

---

Por que um **Diagrama de Decisão Binária (BDD)** consegue comprimir **milhões ou bilhões de estados** em poucos quilobytes de memória, onde uma tabela *hash* explícita do SPIN ou TLC travaria por falta de RAM?

Pense numa lista telefónica versus uma regra matemática. Se um circuito de 64 bits tem $2^{63}$ estados onde o bit mais significativo `b63 == 0` é seguro, um verificador explícito tenta gravar $9.223.372.036.854.775.808$ entradas individuais na RAM! Já uma representação simbólica simplesmente guarda a fórmula **`¬b63`** — **um único nó** que descreve $2^{63}$ estados de uma só vez! Em 1990, Ken McMillan e colaboradores mostraram que, codificando estados como vetores de bits e manipulando conjuntos inteiros por **ROBDDs** (*Reduced Ordered Binary Decision Diagrams*), é possível verificar sistemas com $10^{20}$ a $10^{100}$ estados sem jamais enumerar os estados um a um — dando origem ao **SMV**, **NuSMV** e **nuXmv** [1, 38].

---

## Conceitos e Terminologia

### 1. Representação Simbólica de Conjuntos e Transições
* **Codificação Booleana:** Se um sistema finito tem até $2^n$ estados, cada estado $s$ pode ser representado como um vetor de $n$ bits $\vec{x} = (x_1, x_2, \dots, x_n) \in \{0, 1\}^n$ [38].
* **Função Característica ($\chi_A(\vec{x})$):** Uma função booleana que devolve `1` (verdadeiro) se e somente se o estado $\vec{x}$ pertence ao conjunto $A$ [38].
  * *Exemplo concreto:* Com 2 bits $(x_1, x_2)$, o conjunto de estados $A = \{(0, 1), (1, 1)\}$ é representado por uma única fórmula: $\chi_A(x_1, x_2) = x_2$ (nem sequer depende de $x_1$!). Operações de conjuntos viram lógica pura: união $A \cup B \mapsto \chi_A \lor \chi_B$; interseção $A \cap B \mapsto \chi_A \land \chi_B$; complemento $\bar{A} \mapsto \neg \chi_A$ [38].
* **Relação de Transição Simbólica ($\Delta(\vec{x}, \vec{x}')$):** Uma função booleana sobre $2n$ bits — os bits do estado atual $\vec{x}$ e os bits com plica do próximo estado $\vec{x}'$ — que vale `1` exatamente quando existe transição $\vec{x} \to \vec{x}'$ [38].

### 2. Expansão de Shannon e ROBDDs
* **Expansão de Shannon:** Regra de ouro para quebrar qualquer função booleana $f$ escolhendo uma variável $x_i$ [38]:
  $$f = (\neg x_i \land f|_{x_i = 0}) \;\lor\; (x_i \land f|_{x_i = 1})$$
  *Como ler em português:* **"Ou $x_i$ vale 0 e usamos a função simplificada $f|_{x_i=0}$ (ramo `low`, tracejado), ou $x_i$ vale 1 e usamos $f|_{x_i=1}$ (ramo `high`, sólido)."**
* **OBDD (*Ordered Binary Decision Diagram*):** Um Grafo Acíclico Dirigido (DAG) com duas folhas terminais `0` e `1`, onde **todo** caminho da raiz até às folhas testa as variáveis estritamente na **mesma ordem fixa** $\pi = (x_1 < x_2 < \dots < x_n)$ (nunca testa $x_2$ antes de $x_1$ num ramo e $x_1$ antes de $x_2$ noutro!) [38].
* **ROBDD (*Reduced Ordered BDD*):** Um OBDD reduzido ao máximo por duas regras simples até não poder reduzir mais [38].
* **Canonicidade (Teorema de Bryant, 1986):** Fixada a ordem $\pi$ das variáveis, toda função booleana tem **um único** ROBDD! Mesmo que duas fórmulas pareçam totalmente diferentes sintaticamente (como $\neg(a \lor b)$ e $\neg a \land \neg b$), o ROBDD delas será **exatamente o mesmo nó na memória** [38]!

### 3. Verificação CTL Simbólica e Sucessores
* **Pré-Imagem Existencial ($\text{Pre}_\exists(Z)$):** O conjunto de estados que conseguem dar 1 passo para dentro do conjunto $Z$ (semântica de `EX`!) [38].
* **Ponto Fixo Simbólico:** Calcular `EF`, `AF`, `EG`, `AG` repetindo $\text{Pre}_\exists$ sobre ROBDDs até o conjunto parar de crescer ($Z_{k+1} = Z_k$) [38].
* **IC3 / PDR (*Property Directed Reachability*):** Algoritmo moderno baseado em SAT/SMT disponível no **nuXmv** que sintetiza invariantes indutivos quadro a quadro sem construir ROBDDs gigantes nem desenrolar o sistema [1].

---

## 1. Passo a Passo: Da Árvore de Shannon ao ROBDD Canónico

Vamos construir **passo a passo** o ROBDD da função booleana $f(x_1, x_2, x_3) = (x_1 \land x_2) \lor x_3$ com a ordem fixa $x_1 < x_2 < x_3$:

### Passo 1: Árvore de Decisão Completa (Expansão de Shannon)
A árvore completa para 3 variáveis tem $1 + 2 + 4 = 7$ nós internos e 8 folhas na base:
* Nível 1 (`x1`):
  * Se `x1 = 0`, $f$ reduz-se a `(0 ∧ x2) ∨ x3 = x3`. Na árvore bruta ainda testamos `x2`:
    * `x1=0, x2=0`: `x3=0 -> 0`, `x3=1 -> 1`
    * `x1=0, x2=1`: `x3=0 -> 0`, `x3=1 -> 1`
  * Se `x1 = 1`, $f$ reduz-se a `x2 ∨ x3`:
    * `x1=1, x2=0`: `x3=0 -> 0`, `x3=1 -> 1`
    * `x1=1, x2=1`: `x3=0 -> 1`, `x3=1 -> 1`

### Passo 2: Aplicar as 2 Regras de Redução (de baixo para cima!)
1. **Regra 1 — Eliminação de Nós Redundantes:** Se um nó $v$ tem `low(v) == high(v) = w` (ou seja, testar essa variável não muda a resposta!), apague $v$ e ligue os pais diretamente a $w$ [38].
   * No nível `x3` para `(x1=1, x2=1)`: tanto `x3=0` quanto `x3=1` dão **`1`**! Logo esse nó `x3` é redundante e desaparece, apontando direto para a folha **`1`**!
   * Os outros três nós de `x3` dão `0` quando `x3=0` e `1` quando `x3=1` (não são redundantes).
2. **Regra 2 — Partilha de Subgrafos Isomorfos (*Merging*):** Se dois nós testam a mesma variável $x_i$, têm o mesmo `low` e o mesmo `high`, funda-os num único nó [38].
   * Os três nós sobreviventes de `x3` têm todos `low = 0` e `high = 1`! Eles fundem-se num **único nó `x3`** compartilhado!
3. **Repetir de baixo para cima no nível `x2`:**
   * O nó esquerdo `x2` (sob `x1=0`) tinha ambos os filhos apontando para aquele único nó `x3` (`low == high == x3`)! Pela **Regra 1 (Eliminação)**, esse nó `x2` é redundante e desaparece: o ramo `low` de `x1` passa a apontar direto para `x3`!
   * O nó direito `x2` (sob `x1=1`) tem `low = x3` e `high = 1` (diferentes, sobrevive).

**Resultado Final:** De 7 nós internos + 8 folhas (15 nós), o ROBDD comprimiu-se para apenas **3 nós internos (`x1`, `x2`, `x3`) + 2 terminais (`0`, `1`) = 5 nós**!

```mermaid
flowchart TD
    subgraph Arvore ["1. Árvore Bruta (7 nós internos)"]
        A1((x1)) -.->|0| B0((x2))
        A1 -->|1| B1((x2))
        B0 -.->|0| C0((x3))
        B0 -->|1| C1((x3))
        B1 -.->|0| C2((x3))
        B1 -->|1| C3((x3))
    end
    subgraph ROBDD ["2. ROBDD Reduzido (3 nós internos + 2 folhas)"]
        R1((x1)) -.->|"0 (low)"| R3((x3))
        R1 -->|"1 (high)"| R2((x2))
        R2 -.->|"0"| R3
        R2 -->|"1"| T1["1"]
        R3 -.->|"0"| T0["0"]
        R3 -->|"1"| T1
    end
```

### Consequências da Canonicidade ($O(1)$!)
Como todo ROBDD fica numa tabela *hash* única (*unique table*):
* **Testar se $f \equiv g$:** $O(1)$ — basta verificar se os ponteiros das raízes são iguais!
* **Testar se $f$ é satisfatível ($f \neq \bot$):** $O(1)$ — basta verificar se a raiz não é o terminal `0`!
* **Combinar dois BDDs (`f AND g`, `f OR g`):** algoritmo recursivo `Apply` com memoização em $O(|B_f| \cdot |B_g|)$ [38].

---

## 2. O Efeito Catastrófico de uma Má Ordem de Variáveis

Nem toda ordem $\pi$ produz BDDs pequenos! Considere a função comparadora de igualdade de dois vetores de $n$ bits:
$$f(x_1, \dots, x_n, y_1, \dots, y_n) = (x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2) \land \dots \land (x_n \leftrightarrow y_n)$$

Vamos comparar passo a passo para **$n = 2$** ($f = (x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2)$) e depois generalizar:
1. **Ordem Boa (Intercalada): $x_1 < y_1 < x_2 < y_2$**
   * `x1` testa se $x_1 = 0$ ou $1$, e logo em seguida `y1` compara se $y_1$ bate com $x_1$.
   * Se não bater ($x_1 \neq y_1$), cai **imediatamente no terminal `0`**! Se bater ($x_1 = y_1$), os dois caminhos convergem para o **mesmo** subproblema $(x_2 \leftrightarrow y_2)$!
   * Contagem exata de nós internos para $n=2$: 1 nó `x1` + 2 nós `y1` + 1 nó `x2` + 2 nós `y2` = **6 nós internos** ($3n$ nós internos para qualquer $n$: crescimento **linear $O(n)$**!).
2. **Ordem Catastrófica (Agrupada): $x_1 < x_2 < y_1 < y_2$**
   * O BDD precisa ler todos os bits de $\vec{x}$ *antes* de conhecer qualquer bit de $\vec{y}$!
   * Logo, na camada entre $x_2$ e $y_1$, o grafo **não pode fundir nenhum caminho**: ele precisa "decorar" todas as $2^n$ combinações possíveis $(00, 01, 10, 11)$ até começar a ler $\vec{y}$!
   * Para $n=2$: 1 (`x1`) + 2 (`x2`) + 4 (`y1`) + 4 (`y2`) = **11 nós internos**; para $n=30$ bits, a ordem boa usa **$90$ nós**, enquanto a ordem ruim explode para **$> 2^{30} \approx 1\text{ bilhão}$ de nós** (**exponencial $O(2^n)$**)! [38]

Pior ainda: Bryant provou que **multiplicação binária** ($z = x \times y$) exige BDD de tamanho exponencial sob **qualquer** ordem possível de variáveis — razão histórica pela qual nasceu o BMC baseado em SAT (Módulo 02) [38].

---

## 3. Verificação CTL Simbólica por Pontos Fixos e NuSMV

Para decidir uma fórmula CTL usando apenas ROBDDs, o verificador calcula o conjunto de estados $\text{Sat}(\Phi)$ (representado pela sua função característica) de baixo para cima [38]:

* **Pré-imagem Existencial (`EX`):**
  $$\text{Sat}(\text{EX}\,\Phi) = \text{Pre}_\exists(\text{Sat}(\Phi)) = \{ \vec{x} \mid \exists \vec{x}'.\; \Delta(\vec{x}, \vec{x}') \land \chi_{\text{Sat}(\Phi)}(\vec{x}') \}$$
  *Como ler em português:* **"Os estados atuais $\vec{x}$ para os quais existe algum próximo estado $\vec{x}'$ acessível pela transição $\Delta$ que pertence a $\text{Sat}(\Phi)$."** (A eliminação $\exists v. g$ faz-se diretamente no BDD via $g|_{v=0} \lor g|_{v=1}$.)
* **Exemplo Passo a Passo de Ponto Fixo para `EF error` ($\text{E}[\top \, U \, \text{error}]$):**
  * Começamos com os estados que já têm erro agora (0 passos): $Z_0 = \text{Sat}(\text{error})$.
  * Iteração 1 (até 1 passo do erro): $Z_1 = Z_0 \cup \text{Pre}_\exists(Z_0)$.
  * Iteração $k+1$: $Z_{k+1} = Z_k \cup \text{Pre}_\exists(Z_k)$.
  * Quando $Z_{k+1} = Z_k$ (testado em **$O(1)$** comparando ponteiros ROBDD!), paramos: $Z_k$ contém **todos** os estados que podem alcançar `error`. Basta checar em $O(1)$ se $\chi_{\text{Init}} \land \chi_{Z_k} \equiv \bot$ [38]!

#### Rastreio Concreto de Ponto Fixo em 2 Bits $(x_1, x_2)$
Considere um pequeno sistema de 4 estados $\{00, 01, 10, 11\}$ onde `Init = {00}` ($\chi_{\text{Init}} = \neg x_1 \land \neg x_2$), `error = {11}` ($\chi_{\text{error}} = x_1 \land x_2$), e as únicas transições são $00 \to 01 \to 11$ e $10 \to 10$:
1. **Codificação de $\Delta(\vec{x}, \vec{x}')$:**
   $$\Delta \equiv (\neg x_1 \land \neg x_2 \land \neg x_1' \land x_2') \;\lor\; (\neg x_1 \land x_2 \land x_1' \land x_2') \;\lor\; (x_1 \land \neg x_2 \land x_1' \land \neg x_2')$$
2. **$Z_0 = \text{Sat}(\text{error})$:** $\chi_{Z_0} = x_1 \land x_2$ (conjunto $\{11\}$).
3. **$Z_1 = Z_0 \cup \text{Pre}_\exists(Z_0)$:** Qual estado vai para $11$? Apenas $01$! Logo $\chi_{Z_1} = (x_1 \land x_2) \lor (\neg x_1 \land x_2) = x_2$ (note como o BDD simplifica $\{01, 11\}$ para apenas o bit `x2`!).
4. **$Z_2 = Z_1 \cup \text{Pre}_\exists(Z_1)$:** Qual estado vai para $\{01, 11\}$? O estado $00$! Logo $\chi_{Z_2} = x_2 \lor (\neg x_1 \land \neg x_2) = \neg x_1 \lor x_2$ (conjunto $\{00, 01, 11\}$).
5. **$Z_3 = Z_2 \cup \text{Pre}_\exists(Z_2)$:** Nenhum estado novo (10 só vai para 10). Logo **$Z_3 = Z_2$** (ponto fixo!).
6. **Decisão:** $\chi_{\text{Init}} \land \chi_{Z_2} = (\neg x_1 \land \neg x_2) \land (\neg x_1 \lor x_2) \neq \bot$ (`00` está em `EF error`!) $\implies$ **`EF error` é VERDADEIRO** (`AG !error` é FALSO)! Tudo isso sem enumerar caminhos!

### 3.1 Exemplo Completo no NuSMV (`arbiter.smv`)

```nusmv
-- arbiter.smv — Árbitro síncrono de prioridade rotativa para 3 clientes
MODULE client(grant)
VAR
  state : {idle, requesting, critical};
ASSIGN
  init(state) := idle;
  next(state) := case
    state = idle       : {idle, requesting}; -- Cliente pode pedir acesso ou ficar ocioso
    state = requesting : grant ? critical : requesting; -- Entra se receber grant
    state = critical   : {critical, idle};   -- Sai quando terminar trabalho
  esac;
DEFINE
  req := (state = requesting);               -- Macro combinacional

MODULE main
VAR
  token : 0..2;                              -- Ponteiro de prioridade rotativa
  c0 : client(grant0);
  c1 : client(grant1);
  c2 : client(grant2);
DEFINE
  grant0 := (c0.req) & (token = 0 | (!c1.req & !c2.req));
  grant1 := (c1.req) & (token = 1 | (!c0.req & !c2.req));
  grant2 := (c2.req) & (token = 2 | (!c0.req & !c1.req));
ASSIGN
  init(token) := 0;
  next(token) := (token + 1) mod 3;

-- Exclusão Mútua (Safety em CTL)
CTLSPEC AG !(c0.state = critical & c1.state = critical)
CTLSPEC AG !(c0.state = critical & c2.state = critical)

-- Vivacidade: todo pedido eventualmente entra (depende do token rotativo!)
CTLSPEC AG (c0.state = requesting -> AF c0.state = critical)

-- Reiniciabilidade (exclusiva de CTL!)
CTLSPEC AG EF (c0.state = idle & c1.state = idle & c2.state = idle)
```

Execute com `NuSMV -dynamic arbiter.smv` (a flag `-dynamic` ativa a heurística de reordenamento automático *sifting* de variáveis no BDD). No sucessor moderno **nuXmv**, quando o modelo cresce ou usa inteiros ilimitados, você pode trocar de motor BDD para SAT/SMT com `go_msat` e `check_invar_ic3` usando o algoritmo **IC3/PDR** [1].

---

## 4. Armadilhas Críticas

1. **Explosão da Relação de Transição $\Delta$ Monolítica:** Mesmo quando os conjuntos de estados $Z_k$ são pequenos, construir um único ROBDD gigante para todo o circuito $\Delta(\vec{x}, \vec{x}')$ pode esgotar a RAM. O NuSMV evita isso mantendo $\Delta$ particionada conjuntivamente (*conjunctive partitioning*) [38].
2. **Achar que LTL no NuSMV tem Custo Linear como CTL:** O NuSMV verifica LTL traduzindo $\neg\varphi$ num *tableau* simbólico (que cresce até $2^{O(|\varphi|)}$) e reduzindo à fórmula CTL justa `EG TRUE`. Para CTL puro, o algoritmo é linear em $|\Phi|$ [38].
3. **Dependência Cíclica em `DEFINE`:** `DEFINE` cria macros instantâneas do estado atual (como fios combinacionais); definir `a := b;` e `b := !a;` sem passar por `next()` gera erro de ciclo combinacional imediato.

---

## 5. Roteiro de Laboratório (Semana 17)

Baseado no roteiro da Semana 17 [1, 38]:

1. **Redução Manual de ROBDDs:**
   * Reproduza no papel o ROBDD de $(x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2)$ para a ordem intercalada $(x_1, y_1, x_2, y_2)$ e para a ordem agrupada $(x_1, x_2, y_1, y_2)$, anotando a aplicação das Regras 1 e 2 e contando os nós internos finais (6 vs. 11) [38].
2. **Escalabilidade no NuSMV / nuXmv:**
   * Instale **NuSMV** ou **nuXmv** e estenda `arbiter.smv` para $N = 3, 6, 10, 14$ clientes.
   * Compare tempo de execução e total de nós BDD alocados (usando modo interativo `NuSMV -int` e comando `print_bdd_stats`) com e sem `-dynamic` [1].

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 6: *Symbolic Model Checking*).

---

## Navegação

* **Topo:** [Índice do Estágio 09](./README.md)
* **Próximo:** [02 — Bounded Model Checking (BMC) e Indução-k](./02-bounded-model-checking-and-k-induction.md)
