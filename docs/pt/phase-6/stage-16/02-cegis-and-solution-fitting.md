# 02 — Ciclo Indutivo CEGIS e *Solution Fitting*

[Índice do Estágio 16](./README.md) | [Anterior: 01 — Formulação SyGuS e Gramáticas (CFG)](./01-sygus-formulation-and-cfgs.md) | [Próximo: 03 — cvc5 (SyGuS-IF), Rosette e Impacto da Formulação (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md)

---

No módulo anterior formulamos o problema SyGuS como $\exists f \in L(G) \, \forall \vec{x}. \; P[f, \vec{x}]$. Embora a fórmula seja elegante, solucionadores SMT comuns (como Z3 e cvc5 no modo padrão) são ótimos em resolver fórmulas de **primeira ordem** sem alternância de quantificadores, mas travam quando precisam resolver $\exists f \, \forall \vec{x}$ diretamente de uma só vez [7, 25, 61]. O algoritmo que tornou o SyGuS prático chama-se **CEGIS** (*Counter-Example Guided Inductive Synthesis*), complementado no **cvc5** por estratégias modernas de enumeração, unificação e ***solution fitting*** [7, 25, 59, 61]. Este módulo explica o CEGIS do zero e traça **4 iterações completas** passo a passo.

## Conceitos e Terminologia Fundamentais

### 1. Os Dois Agentes do CEGIS
* **CEGIS (*Counter-Example Guided Inductive Synthesis*):** Arquitetura em ping-pong que quebra a alternância difícil $\exists f \, \forall \vec{x}$ em dois problemas muito mais simples executados em ciclo [7, 25, 59, 61]:
  * **Aprendiz / Sintetizador (*Learner*):** Propõe um programa candidato concreto $f_t \in L(G)$ que funciona **apenas** num pequeno conjunto finito de testes $E_t$ (sem nenhum $\forall \vec{x}$!).
  * **Verificador / Oráculo SMT (*Verifier*):** Recebe o candidato pronto $f_t$ (eliminando $\exists f$!) e pergunta ao solver SMT se existe **alguma** entrada $\vec{x}^*$ no universo inteiro onde $f_t$ falhe.
* **Conjunto de Exemplos ($E_t$):** Coleção finita de entradas concretas conhecidas na iteração $t$ (ex.: $E_2 = \{(0,0), (1,0)\}$).
* **Contraexemplo ($\vec{x}^*$):** Entrada concreta encontrada pelo *Verifier* quando $\exists \vec{x}. \; \neg P[f_t, \vec{x}]$ é **SAT**, provando que o candidato $f_t$ ainda tem bug e acrescentando $\vec{x}^*$ a $E_{t+1}$ [25, 61].

### 2. Técnicas Internas do *Learner*
* **Síntese Enumerativa (*Bottom-Up* / *Top-Down*):** Constrói expressões da gramática $G$ por ordem crescente de tamanho (1 nó, 2 nós, 3 nós...) [59, 60].
* **Equivalência Observacional:** Poda inteligente na enumeração: se duas subexpressões diferentes (como `x + 0` e `x`) produzem exatamente os **mesmos** valores em todos os pontos atuais de $E_t$, o *Learner* descarta a maior e guarda só a menor [59, 60].
* **Síntese Baseada em Unificação (*Divide-and-Conquer*):** Aprende trechos simples que funcionam em subconjuntos de $E_t$ e depois sintetiza condições `if` (`ite`) que separam e unificam esses trechos numa árvore de decisão [59].
* ***Solution Fitting* por *Matching* e Reescrita:** Técnica avançada do **cvc5** em que o motor primeiro acha uma solução matematicamente correta $f_{\text{sem}}$ *ignorando* as restrições chatas da gramática $G$, e depois usa casamento de padrões (*matching*) e regras de equivalência da teoria $T$ para reescrevê-la até caber dentro de $L(G)$ [7, 59].

---

## 1. Como o CEGIS Quebra a Alternância $\exists f \, \forall \vec{x}$

Compare o **CEGIS** com o **CEGAR** (Estágio 10): no CEGAR refinávamos uma *abstração* do sistema descartando caminhos espúrios; no **CEGIS** refinamos um *programa candidato* $f_t \in L(G)$ acumulando casos de borda reais descobertos pelo verificador SMT [7, 25, 61].

| Critério | **CEGAR** (Estágio 10 — Verificação) | **CEGIS** (Estágio 16 — Síntese) |
| :--- | :--- | :--- |
| **Objeto Refinado** | Abstração de um programa *já escrito* | Programa candidato $f_t \in L(G)$ *sendo inventado* [61] |
| **Papel do Contraexemplo** | Caminho espúrio $\implies$ adiciona predicado de abstração | Entrada concreta $\vec{x}^* \implies$ adicionada a $E_{t+1}$ [25] |
| **Condição de Parada (`OK`)** | Modelo abstrato não alcança erro | *Verifier* retorna **UNSAT** para $\exists \vec{x}.\, \neg P[f_t, \vec{x}]$ [7] |

Em cada iteração $t = 1, 2, \dots$:

1. **Passo do *Learner* (Indutivo — sem $\forall$):** Procura $f_t \in L(G)$ tal que:
   $$\bigwedge_{\vec{x}_i \in E_t} P[f_t, \vec{x}_i]$$
   **Como ler em português:** *"Encontre qualquer expressão pequena na gramática $G$ que acerte **todos** os casos de teste que já acumulamos em $E_t$ até agora."* Se não existir nenhuma, o problema é **`infeasible`**.
2. **Passo do *Verifier* (Dedutivo — sem $\exists f$):** Substitui $f$ pelo código concreto de $f_t$ e pergunta ao solver SMT:
   $$\exists \vec{x}. \;\; \neg P[f_t, \vec{x}]$$
   **Como ler em português:** *"Existe alguma entrada $\vec{x}$ em todo o domínio matemático para a qual este candidato $f_t$ viole a especificação?"*
   * **Se `SAT`:** O solver devolve um contraexemplo concreto $\vec{x}^*$. Atualizamos $E_{t+1} = E_t \cup \{\vec{x}^*\}$ e voltamos ao *Learner*!
   * **Se `UNSAT`:** Nenhuma falha existe em todo o universo! Logo $\forall \vec{x}. \, P[f_t, \vec{x}]$ está **matematicamente provado** e o algoritmo retorna $f_t$ [7, 61].

*(Por que isso funciona tão bem na prática? Porque verificar $\exists \vec{x}. \, \neg P[f_t, \vec{x}]$ para um programa $f_t$ já fixo é uma consulta SMT padrão de **1.ª ordem**, que solvers modernos como `cvc5` e `Z3` resolvem em milissegundos, enquanto buscar $f_t$ apenas sobre os poucos pontos de $E_t$ evita quantificadores universais $\forall \vec{x}$ dentro do sintetizador!)*

### O Que Muda Quando $E_t$ Começa Vazio ($E_0 = \emptyset$)?
Na primeira rodada, quando ainda não há nenhum exemplo ($E_0 = \emptyset$), o *Learner* escolhe a expressão sintaticamente mais simples da gramática $G$ (por exemplo, a constante `0` ou a primeira variável `x`), envia-a ao *Verifier*, e o próprio *Verifier* gera o primeiro contraexemplo $\vec{x}_1^*$ — sem precisar que o programador escreva testes iniciais à mão!

```mermaid
sequenceDiagram
    autonumber
    participant L as "Learner (Busca f_t em L(G))"
    participant E as "Conjunto de Exemplos E_t"
    participant V as "Verifier (Oráculo SMT)"

    Note over L,V: Início com E_1 = {(0, 0)} (ou exemplo inicial)
    L->>E: Lê exemplos atuais E_t
    L->>L: Encontra menor f_t em L(G) que passa em todos os x de E_t
    alt Nenhum f_t em L(G) passa em E_t
        L-->>V: Termina: INFEASIBLE
    else Candidato f_t encontrado
        L->>V: Envia candidato concreto f_t
        V->>V: Resolve exists x . not P[f_t, x]
        alt UNSAT (sem contraexemplo no universo inteiro!)
            V-->>L: PROVA COMPLETA -> Retorna f_t
        else SAT (achou contraexemplo x*)
            V-->>E: Adiciona x* a E_{t+1} = E_t U {x*}
            Note over L,V: Próxima iteração: f_t nunca mais será proposto!
        end
    end
```

---

## 2. Exemplo Trabalhado Passo a Passo: 4 Iterações Completas do CEGIS

Vamos traçar na mão **4 iterações reais** do ciclo CEGIS para sintetizar `max2(x, y)` em `LIA` (do Módulo 01), onde a especificação é:

$$P[f, x, y] \;\equiv\; (f(x, y) \ge x) \;\land\; (f(x, y) \ge y) \;\land\; \bigl(f(x, y) = x \lor f(x, y) = y\bigr)$$

e a gramática $G$ permite `x`, `y`, `0`, `(+ Start Start)` e `(ite (<= Start Start) Start Start)`, enumerados por tamanho crescente de árvore sintática (1 nó $\to$ 3 nós $\to$ 5 nós...).

| Iteração $t$ | Conjunto de Exemplos $E_t$ | Candidato Proposto pelo *Learner* ($f_t$) | Consulta do *Verifier* ($\exists x, y.\; \neg P[f_t, x, y]$) | Contraexemplo $\vec{x}^*$ / Veredito |
| :--- | :--- | :--- | :--- | :--- |
| **$t = 1$** | $\{(0, 0)\}$ | **`0`** (tamanho 1; em $(0,0)$ dá $0$, que satisfaz $0 \ge 0$ e $0=0$) | Testa $f_1(x, y) = 0$: existe $(x, y)$ com $0 < x$ ou $0 < y$? | **SAT!** Contraexemplo **$(1, 0)$** (pois $0 \ge 1$ é falso) |
| **$t = 2$** | $\{(0, 0), (1, 0)\}$ | **`x`** (tamanho 1; `0` falha em $(1,0)$; `y` dá $0 < 1$; **`x`** dá $0$ e $1$ — passa nos 2!) | Testa $f_2(x, y) = x$: existe $(x, y)$ onde $x < y$? | **SAT!** Contraexemplo **$(0, 1)$** (pois $0 \ge 1$ é falso) |
| **$t = 3$** | $\{(0, 0), (1, 0), (0, 1)\}$ | **`(+ x y)`** (tamanho 3; todos de tamanho 1 falham; `(+ x y)` dá $0, 1, 1$ nos 3 pontos — *overfitting*!) | Testa $f_3(x, y) = x + y$: existe $(x, y)$ onde $x+y \neq x$ e $x+y \neq y$? | **SAT!** Contraexemplo **$(1, 1)$** (pois $1+1 = 2 \notin \{1\}$) |
| **$t = 4$** | $\{(0, 0), (1, 0), (0, 1), (1, 1)\}$ | **`(ite (<= x y) y x)`** (`(+ x y)` falha em $(1,1)$; nos 4 pontos, `ite` dá $0, 1, 1, 1$) | Testa $f_4(x, y) = \text{ite}(x \le y, y, x)$ contra toda a reta inteira $\mathbb{Z}^2$ | **UNSAT!** Nenhuma falha existe. **Solução provada!** |

**O que essa tabela revela de mais importante?**
1. Na **Iteração 3**, o candidato espúrio `(+ x y)` passou perfeitamente em todos os 3 pontos de teste iniciais — um exemplo cristalino de **falso positivo indutivo (*overfitting*)**! Sem o *Verifier* SMT para gerar $(1, 1)$, testes puramente baseados nos 3 exemplos nunca pegariam o erro.
2. Na **Iteração 4**, quando o *Verifier* retorna **UNSAT**, temos uma **prova matemática dedutiva** válida para todos os infinitos pares $(x, y) \in \mathbb{Z}^2$ — exatamente como uma prova em Lógica de Hoare [7, 61].
3. **Progresso monotônico garantido sobre candidatos finitos:** Como todo contraexemplo $\vec{x}^*$ é guardado em $E_{t+1}$, nenhum candidato errado $f_t$ pode voltar a ser proposto pelo *Learner* nas iterações futuras — o conjunto de candidatos consistentes com $E_t$ encolhe estritamente a cada passo!

### Visualizando o Progresso do CEGIS Passo a Passo

```mermaid
flowchart LR
    S1["E1 = {(0,0)} -> f1 = 0"] -->|"Verifier: falha em (1,0)"| S2["E2 = {..,(1,0)} -> f2 = x"]
    S2 -->|"Verifier: falha em (0,1)"| S3["E3 = {..,(0,1)} -> f3 = x+y (overfit!)"]
    S3 -->|"Verifier: falha em (1,1)"| S4["E4 = {..,(1,1)} -> f4 = ite(x<=y,y,x)"]
    S4 -->|"Verifier: UNSAT!"| OK["Solução Provada para Todo (x, y) em Z^2"]
```

---

## 3. Como o *Learner* do `cvc5` Escala: Poda, Unificação e *Solution Fitting*

Na prática, gramáticas de vetores de bits ou inteiros têm milhões de expressões pequenas. O **cvc5** combina três técnicas para que o *Learner* não fique preso na força bruta [7, 59]:

### 3.1 Equivalência Observacional e Quebra de Simetria
Imagine que $E_2 = \{(0, 0), (1, 0)\}$ e o *Learner* já avaliou o termo `x` (cujo vetor de saídas sobre $E_2$ é `[0, 1]`). Ao montar termos de tamanho 3:
* O termo `(+ x 0)` também avalia para `[0 + 0, 1 + 0] = [0, 1]` sobre $E_2$!
* Pelo princípio de **equivalência observacional**, qualquer expressão maior que use `(+ x 0)` terá exatamente os mesmos valores em $E_2$ que usando apenas `x`. Logo, `(+ x 0)` é descartado imediatamente e nunca gera subárvores filhas [59, 60].
* Pela **quebra de simetria**, operadores comutativos como `(+ a b)` e `(+ b a)` ou `bvand a a` são filtrados sintaticamente antes mesmo de serem avaliados [59]. Veja os principais filtros aplicados no `cvc5`:
  * **Comutatividade (`+`, `*`, `bvand`, `bvor`, `bvxor`, `=`):** só gera `op(a, b)` se $\text{id}(a) \le \text{id}(b)$ (elimina metade das árvores binárias!).
  * **Idempotência e Absorção:** bloqueia `(bvand a a)`, `(bvor a a)`, `(ite c t t)` e `(- a a)`.
  * **Neutralidade:** bloqueia `(+ a 0)`, `(bvand a #xFF)` e `(bvor a #x00)`.

A tabela abaixo ilustra a poda por **equivalência observacional** sobre $E_2 = \{(0,0), (1,0)\}$ durante a enumeração *bottom-up*:

| Termo Gerado | Tamanho (Nós) | Assinatura de Saída em $E_2$ | Decisão do *Learner* | Motivo |
| :--- | :--- | :--- | :--- | :--- |
| `0` | 1 | `[0, 0]` | **Mantido** | Primeiro representante de `[0, 0]` |
| `x` | 1 | `[0, 1]` | **Mantido** | Primeiro representante de `[0, 1]` |
| `y` | 1 | `[0, 0]` | **Podado!** | Mesma saída `[0, 0]` que `0` em $E_2$ (nota: se `y` for necessário depois em $E_3$, entra novamente!) |
| `(+ x 0)` | 3 | `[0, 1]` | **Podado!** | Redundante com `x` |
| `(+ x x)` | 3 | `[0, 2]` | **Mantido** | Novo comportamento observável `[0, 2]` |

*(Nota importante sobre completude:* Quando $E_2$ cresce para $E_3 = \{(0,0), (1,0), (0,1)\}$, a assinatura de `y` muda para `[0, 0, 1]`, que difere da assinatura `[0, 0, 0]` de `0`! Por isso, a tabela de equivalência observacional é recomputada por iteração CEGIS, mantendo `y` disponível assim que ele se torna observacionalmente distinto!)*

### 3.2 Síntese Baseada em Unificação (*Divide-and-Conquer*)
Se quisermos sintetizar `max3(x, y, z)` ou uma função de imposto por 5 faixas de renda, esperar a enumeração montar uma árvore com 4 `ite` aninhados de uma vez é inviável. O algoritmo baseado em **unificação** (inspirado no *EUSolver*) divide o problema em duas etapas muito mais rápidas [59]:
1. **Encontrar blocos de termos puros:** Para cada subconjunto de pontos em $E_t$, o *Learner* descobre termos pequenos sem `ite` que acertam aquele subconjunto (ex.: o termo `x` acerta quando $x$ é o maior; `y` acerta quando $y$ é o maior; `z` acerta quando $z$ é o maior).
2. **Unificar via árvore de decisão (`ite`):** Usando predicados booleanos de `StartBool` (como `(<= x y)`), um algoritmo de aprendizado de árvore de decisão encontra a condição mais compacta que separa os subconjuntos e costura os blocos numa árvore `(ite (<= x y) (ite (<= y z) z y) (ite (<= x z) z x))` [59].

**Exemplo concreto de Unificação sobre $E_4 = \{(0,0), (1,0), (0,1), (1,1)\}$ (para `max2`):**
* **Termo `x` cobre:** $\{(0,0), (1,0), (1,1)\}$ (3 dos 4 exemplos!);
* **Termo `y` cobre:** $\{(0,0), (0,1), (1,1)\}$ (3 dos 4 exemplos!);
* **Predicado separador aprendido:** `(<= x y)` é **falso** em $(1,0)$ (onde só `x` funciona) e **verdadeiro** em $(0,1)$ (onde só `y` funciona)!
* **Resultado imediato por árvore de decisão:** `(ite (<= x y) y x)`, construído diretamente sem enumerar árvores gigantes de tamanho 7+!

### 3.3 *Solution Fitting* via *Matching* e Reescrita no `cvc5`
Uma das inovações recentes mais poderosas do **cvc5** chama-se ***Solution Fitting*** [7, 59]: muitas vezes, o solucionador SMT consegue resolver $\exists f \, \forall \vec{x}. \, P[f, \vec{x}]$ **muito rápido** quando ignoramos a gramática $G$, obtendo uma solução semântica livre $f_{\text{sem}}$ — mas $f_{\text{sem}}$ usa operadores proibidos por $G$!

```mermaid
flowchart LR
    Prob["Problema SyGuS (Spec P + Gramática Restrita G)"] --> Free["1. Resolve Spec Sem Restrições de G -> Solução Livre f_sem"]
    Free --> Check{"f_sem já está em L(G)?"}
    Check -->|"Sim"| Done["Retorna f_sem Diretamente!"]
    Check -->|"Não (usa operadores proibidos)"| Match["2. Pattern Matching + Regras de Reescrita em T"]
    Match --> Fit["Adapta Subtermos para Caber nas Produções de G"]
    Fit --> Done2["Solução Final f em L(G) Provadamente Equivalente"]
```

**Exemplo 1 de *Solution Fitting* em Aritmética Linear (`LIA`):**
* Suponha que a gramática $G$ só permita `x`, `0`, `1` e adição `+` (`Start -> x | 0 | 1 | (+ Start Start)`), **proibindo** multiplicação `*` e constantes maiores que `1`.
* A especificação pede $f(x) = 3x + 2$. Ignorando $G$, a eliminação de quantificadores ou unificação SMT acha rapidamente $f_{\text{sem}}(x) = 3 \cdot x + 2$, que é semanticamente perfeito, mas **ilegal** em $L(G)$ porque contém `*`, `3` e `2`!
* O motor de ***solution fitting*** entra em ação aplicando **casamento de padrões (*matching*) e reescrita algébrica** módulo teoria `LIA` [7]:
  1. Reescreve `3 * x` como `x + x + x` (usando apenas `+`, que está em $G$!);
  2. Reescreve a constante `2` como `1 + 1` (usando `1` e `+`, ambos em $G$!);
  3. Obtém `(+ (+ x x) (+ x (+ 1 1)))`, que pertence 100% a $L(G)$ — em milissegundos, sem precisar enumerar milhares de árvores sintáticas no cego!

**Exemplo 2 de *Solution Fitting* em Vetores de Bits (`BV`):**
Suponha que queremos dobrar um byte `x` (`f(x) = 2 * x mod 256`), mas a gramática $G$ só permite deslocamentos `bvshl` e a constante `#x01` (proibindo `bvmul` e `bvadd`).
1. O solver SMT livre encontra primeiro $f_{\text{sem}}(x) = \text{bvmul}(x, \text{#x02})$.
2. O algoritmo de *matching* reconhece o padrão $\text{bvmul}(t, 2^k)$ na teoria `BV` e aplica a regra de reescrita exata $\text{bvmul}(t, 2^k) \leadsto \text{bvshl}(t, k)$ com $k = 1$ [7].
3. Resultado encaixado perfeitamente em $L(G)$: `(bvshl x #x01)`!

**Por que `cvc5` combina CEGIS, Unificação e *Solution Fitting*?**
Nenhum motor único vence todas as teorias sozinho:
* Para funções cheias de casos (`ite` aninhados sobre `LIA`), a **Unificação** vence por larga margem;
* Para restrições algébricas rígidas na gramática (como proibir `*` ou usar apenas `bvshl`), o ***Solution Fitting*** via *matching* e reescrita evita a explosão da busca sintática [7, 59];
* Para truques curtos de *bit-twiddling* sem desvios, a **enumeração *bottom-up* com equivalência observacional** descobre identidades compactas em milissegundos [59, 60].

Na linha de comando do `cvc5`, essas estratégias podem ser observadas e comparadas diretamente:
```bash
# Modo padrão (combina enumeração inteligente, unificação e solution fitting)
cvc5 --lang=sygus2 problema.sy
# Forçar modo de enumeração rápida ou unificação explícita para estudo comparativo
cvc5 --lang=sygus2 --sygus-enum=fast problema.sy
```

---

## 4. Limitações Práticas do CEGIS e Detecção de `infeasible`

Embora o CEGIS resolva brilhantemente a alternância $\exists\forall$, ele apresenta três desafios reais em engenharia de síntese [7, 59, 60]:
1. **Qualidade dos Contraexemplos:** Se o oráculo devolver contraexemplos pouco informativos em sequência (`x = 0`, `x = 1`, `x = 2`...), o CEGIS pode precisar de dezenas de iterações (embora o `cvc5` use heurísticas e generalização de contraexemplos para evitar isso) [59].
2. **Inviabilidade em Domínios Infinitos (`infeasible`):** Quando $L(G)$ é **finita** (profundidade limitada) ou quando já nos pontos finitos $E_t$ nenhum termo de $L(G)$ consegue satisfazer $\bigwedge_{\vec{x}_i \in E_t} P[f_t, \vec{x}_i]$ (por exemplo, tentar sintetizar uma função crescente usando uma gramática que só tem a constante `0`), o *Learner* prova imediatamente `infeasible`. Por outro lado, se $L(G)$ for infinita e o domínio também (`Int`), a busca pode divergir sem perceber que nenhuma solução existe.
3. **Sensibilidade Extrema à Formulação:** Como escrever o problema (SyGuS puro vs. *sketching* estruturado) muda ordens de grandeza no tempo de busca — exatamente o tema do Módulo 03 (`#10578`) [62].

### Exercício de Rastreamento (Semana 31)
Simule na mão as primeiras **3 iterações CEGIS** para sintetizar $f(x) = |x|$ (*valor absoluto* em `LIA`) com $P[f, x] \equiv (f(x) \ge x) \land (f(x) \ge -x) \land (f(x) = x \lor f(x) = -x)$, começando com $E_1 = \{0\}$ e candidatos ordenados por tamanho `0`, `x`, `(- x)`, `(ite (<= 0 x) x (- x))`. Monte a tabela completa (Iteração $t$, $E_t$, Candidato $f_t$, Contraexemplo $x^*$) e verifique como `(ite (<= 0 x) x (- x))` fecha em **UNSAT** na iteração 4!

| Iteração | $E_t$ | Candidato $f_t$ | Resultado do *Verifier* SMT |
| :--- | :--- | :--- | :--- |
| **$t = 1$** | $\{0\}$ | `0` | **SAT** ($x^* = 1$, pois $0 \ge 1$ falha) |
| **$t = 2$** | $\{0, 1\}$ | `x` | **SAT** ($x^* = -1$, pois $-1 \ge 1$ falha) |
| **$t = 3$** | $\{0, 1, -1\}$ | **`(ite (<= 0 x) x (- x))`** | **UNSAT!** Provado para todo $x \in \mathbb{Z}$! |

> [!TIP]
> **Por que `(- x)` não passou em $t = 3$?** Porque em $E_3 = \{0, 1, -1\}$, `(- x)` retorna `-1` para $x = 1$, falhando na condição $f(1) \ge 1$! Assim o *Learner* avança direto para o termo condicional e o *Verifier* fecha em **UNSAT** já na 3.ª iteração!

---

## Referências

* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis* — [Leanpub](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)
* **[60]** *Search-based Program Synthesis* (Alur et al., CACM 2018) — [PDF](https://www.cis.upenn.edu/~alur/CACM18.pdf)
* **[61]** *Lecture 7: Synthesis with constraints* — MIT CSAIL (Armando Solar-Lezama) — [MIT](https://people.csail.mit.edu/asolar/SynthesisCourse/Lecture7.htm)
* **[62]** *SyGuS vs. Rosette performance #10578* — cvc5 — [GitHub Discussions](https://github.com/cvc5/cvc5/discussions/10578)

---

## Navegação

* **Subir:** [Estágio 16: Síntese de Programas e Capstone](./README.md)
* **Anterior:** [01 — Formulação SyGuS: Lógica de 2.ª Ordem e Gramáticas (CFG)](./01-sygus-formulation-and-cfgs.md)
* **Próximo:** [03 — cvc5 (SyGuS-IF), Rosette e Impacto da Formulação (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md)
