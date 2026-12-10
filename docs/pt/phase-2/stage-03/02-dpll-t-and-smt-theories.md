# 02 — Arquitetura DPLL(T) e Teorias SMT Fundamentais

[Índice do Estágio](./README.md) | [Anterior: 01 — Algoritmo CDCL e Solucionadores SAT Modernos](./01-cdcl-and-modern-sat-solvers.md) | [Próximo: 03 — Padrão SMT-LIB, Z3, cvc5 e Bitwuzla na Prática](./03-smt-lib-z3-cvc5-bitwuzla.md)

---

Imagine verificar esta condição simples de um código real:
`if (x <= y && y <= x && f(x) != f(y))`
(por exemplo, `f` é uma função pura de *hash* ou leitura de tabela). Qualquer programador vê em um segundo que, se `x <= y` e `y <= x`, então `x == y`, logo `f(x)` **tem** de ser igual a `f(y)` — o ramo `if` é impossível!

Agora tente jogar isso diretamente para um solucionador SAT booleano:
1. Se `x` e `y` forem inteiros matemáticos ilimitados ($\mathbb{Z}$), é **impossível** representá-los em um número finito de bits!
2. Mesmo se forem inteiros de 64 bits, converter `+`, `<=` e `f(...)` em milhões de portas lógicas (*bit-blasting*) destrói a matemática de alto nível: provar algo óbvio como `a + b == b + a` vira uma batalha pesada sobre circuitos somadores de 64 bits [25].

Os solucionadores **SMT (*Satisfiability Modulo Theories*)** resolvem esse dilema preservando a matemática original: eles mantêm o núcleo SAT (CDCL) para gerenciar `AND`/`OR`/`NOT` e acoplam a ele **motores especializados por teoria** (*Theory Solvers*) capazes de raciocinar diretamente sobre igualdade, aritmética linear, vetores de bits e *arrays* [1, 5].

---

## Conceitos Fundamentais e Terminologia

### 1. A Ponte entre SAT e Teorias: DPLL($T$) / CDCL($T$)
* **Esqueleto Booleano ($e(\varphi)$):** Tradução bijetiva que substitui cada átomo de teoria distinto (por exemplo, $x \le y$ ou $f(x) = f(y)$) por uma variável booleana fresca ($p_1, p_2$). O núcleo CDCL só enxerga $p_1, p_2$ e não faz ideia do que significam $+, \le$ ou $f$.
* **Theory Solver ($T$-Solver):** Algoritmo especializado numa teoria matemática $T$ (como aritmética ou igualdade). Ele recebe a lista de literais de teoria que o núcleo SAT assumiu verdadeiros até o momento e responde: "Esses fatos são consistentes em $T$, ou existe contradição?" [1, 5].
* **Theory Propagation:** Quando o $T$-Solver percebe que os literais já assumidos forçam outro átomo $q$ da fórmula a ser verdadeiro (ou falso) — por exemplo, $x = y$ e $y = z$ forçam $x = z$ —, ele avisa o núcleo SAT antecipadamente, evitando decisões erradas.
* **Theory Lemma (Cláusula de Explicação):** Quando o $T$-Solver descobre que um conjunto mínimo de literais $\{l_1, \dots, l_k\}$ é impossível na teoria $T$, ele envia ao núcleo CDCL a cláusula $(\neg l_1 \lor \dots \lor \neg l_k)$. Como essa cláusula é sempre verdadeira em $T$, o CDCL pode usá-la normalmente para análise de conflito **1-UIP** e *backjumping*!

### 2. Teorias Centrais em Verificação de Software
* **`EUF` (*Equality with Uninterpreted Functions*):** Teoria da igualdade ($=$) com funções cujo código interno ignoramos ("caixas pretas" determinísticas). A única lei é a **congruência**: entradas iguais produzem saídas iguais ($x = y \rightarrow f(x) = f(y)$) [1, 5].
* **Fecho de Congruência (*Congruence Closure*) e *E-graph*:** Algoritmo em $\mathcal{O}(n \log n)$ que decide `EUF` agrupando expressões equivalentes num grafo de termos (**E-graph**) usando uma estrutura **Union-Find** (conjuntos disjuntos).
* **`LRA` e `LIA` (*Linear Real / Integer Arithmetic*):** Inequações lineares $\sum a_i x_i \bowtie c$ (onde $\bowtie$ é $\le, <, =, \ge, >$, sem multiplicar variáveis entre si).
  * `LRA` (sobre reais $\mathbb{R}$) usa uma versão incremental do **Simplex dual** (introduzindo variáveis de folga para transformar inequações em igualdades $A\vec{x} = \vec{0}$ com limites simples $l_i \le x_i \le u_i$).
  * `LIA` (sobre inteiros $\mathbb{Z}$) usa o Simplex como base e acrescenta **planos de corte** (cortes de Gomory) e ***branch-and-bound*** (dividir casos quando a solução real dá fracionária, como $x = 2{,}5 \implies x \le 2 \lor x \ge 3$).
* **`NIA` e `NRA` (*Nonlinear Arithmetic*):** Expressões com produtos entre variáveis ($x \cdot y$, $x^2$). `NRA` (reais) é decidível por **CAD** (*Cylindrical Algebraic Decomposition*, custo duplamente exponencial), mas `NIA` (inteiros) é **indecidível** pelo Teorema de Matiyasevich (10.º Problema de Hilbert).
* **Bit-Vector (`BV`) em Complemento de 2:** Modela registradores reais de máquina de $w$ bits ($\mathbb{Z} / 2^w \mathbb{Z}$). Um vetor de $w$ bits $b_{w-1}\dots b_0$ representa inteiros sem sinal em $[0, 2^w - 1]$ ou **com sinal em complemento de 2** em $[-2^{w-1}, 2^{w-1} - 1]$, onde o bit mais significativo $b_{w-1}$ tem peso negativo $-2^{w-1}$ [5].
* **`Arrays` (Teoria de McCarthy):** Modela memória/vetores imutáveis com duas operações puras: `select(a, i)` (lê índice `i`) e `store(a, i, v)` (retorna um novo *array* igual a `a`, exceto em `i` onde vale `v`) [1, 5].
* **`Strings` e `FP`:** Teoria de texto + expressões regulares e aritmética exata de ponto flutuante IEEE-754 (tratando `NaN`, `+0.0`/`-0.0` e modos de arredondamento) [5].

### 3. Combinação de Teorias: Nelson–Oppen
* **Assinaturas Disjuntas ($\Sigma_1 \cap \Sigma_2 = \emptyset$):** Duas teorias só compartilham variáveis e o símbolo `=`.
* **Purificação:** Passo que separa termos mistos (como `f(x + 1) = x`) criando variáveis intermediárias (`v = x + 1` na teoria `LIA` e `f(v) = x` na teoria `EUF`).
* **Partilha de Igualdades (Convexa vs. Não-Convexa):** Os *T-Solvers* trocam igualdades deduzidas sobre as variáveis compartilhadas. Teorias **convexas** (`EUF`, `LRA`) sempre propagam igualdades simples ($x = y$); teorias **não-convexas** (`LIA`, `BV`) podem exigir propagar disjunções ($x = 1 \lor x = 2$).

---

## 1. Passo a Passo: Fecho de Congruência (`EUF`) e DPLL($T$) em `x = y ∧ f(x) != f(y)`

Para toda função $f$, a lei da **congruência** afirma:

$$\forall x, y.\; x = y \;\longrightarrow\; f(x) = f(y)$$

* **Como ler em português:** Para quaisquer dois valores $x$ e $y$, se $x$ é igual a $y$, então aplicar a mesma função pura $f$ a ambos gera obrigatoriamente resultados iguais.
* **Traço DPLL($T$) no conflito básico `x = y ∧ f(x) != f(y)`:**
  1. **Abstração Booleana:** O núcleo CDCL cria $p_1 \leftrightarrow (x = y)$ e $p_2 \leftrightarrow (f(x) = f(y))$, recebendo $(p_1) \land (\neg p_2)$.
  2. **BCP (Nível 0):** O SAT força $p_1 = \top$ e $p_2 = \bot$, e envia $\{x = y,\; f(x) \neq f(y)\}$ ao *Theory Solver* `EUF`.
  3. **Inicialização do E-graph (*Union-Find*):** Cada subtermo começa em sua própria classe: $\{x\}$, $\{y\}$, $\{f(x)\}$, $\{f(y)\}$.
  4. **Processa $x = y$:** Funde $\{x\}$ e $\{y\}$ em $\{x, y\}$.
  5. **Propagação de Congruência:** Como $f(x)$ e $f(y)$ têm o mesmo símbolo $f$ e argumentos na mesma classe ($x \sim y$), o algoritmo funde automaticamente $\{f(x), f(y)\}$ e grava uma aresta de prova ligando $f(x) = f(y)$ a $x = y$.
  6. **Checa $f(x) \neq f(y)$:** Ambos estão na mesma classe $\{f(x), f(y)\}$! **Conflito** em $\mathcal{O}(n \log n)$.
  7. **Theory Lemma devolvido ao CDCL:** $(\neg p_1 \lor p_2)$, isto é, $(x \neq y \lor f(x) = f(y))$. O CDCL resolve no nível 0 e devolve **`UNSAT`**.

---

## 2. Passo a Passo Completo de DPLL($T$) + Nelson–Oppen (`LIA` + `EUF`)

Agora considere um conflito que **nenhuma teoria sozinha consegue ver**:

$$\varphi \;\equiv\; (x \le y) \;\land\; (y \le x) \;\land\; (f(x) \neq f(y))$$

`LIA` não entende `f`, e `EUF` não entende `<=`. Veja como o **DPLL($T$)** + **Nelson–Oppen** coordena os dois:

```mermaid
sequenceDiagram
    autonumber
    participant SAT as "Núcleo SAT (CDCL)"
    participant NO as "Coordenador Nelson-Oppen"
    participant LIA as "Theory Solver LIA"
    participant EUF as "Theory Solver EUF"

    Note over SAT: Cláusulas unitárias forçam p1, p2 verdadeiros e p3 falso
    SAT->>NO: Literais ativos: (x <= y), (y <= x), (f(x) != f(y))
    NO->>LIA: Verifica consistência: x <= y e y <= x
    LIA-->>NO: Consistente, mas deduz igualdade partilhada: x = y
    NO->>EUF: Propaga igualdade de interface: x = y
    EUF->>EUF: Fecho de congruência: x ~ y implica f(x) ~ f(y)
    EUF-->>NO: Conflito! f(x) = f(y) contradiz f(x) != f(y)
    NO-->>SAT: Devolve Theory Lemma: NOT(p1) OR NOT(p2) OR p3
    SAT->>SAT: Conflito no nível 0 -> UNSAT!
```

1. O CDCL atribui $p_1 : (x \le y)$, $p_2 : (y \le x)$ e $\neg p_3 : (f(x) \neq f(y))$.
2. `LIA` checa $x \le y \land y \le x$: é consistente (ex.: $x=0, y=0$), **mas deduz a igualdade de interface $x = y$**.
3. O coordenador **Nelson–Oppen** envia $x = y$ ao `EUF`.
4. O `EUF` aplica fecho de congruência ($\{x, y\} \implies \{f(x), f(y)\}$) e detecta choque com $f(x) \neq f(y)$.
5. O coordenador combina as explicações dos dois motores e devolve ao CDCL o *Theory Lemma*: $(\neg(x \le y) \lor \neg(y \le x) \lor f(x) = f(y))$, fechando a prova com **`UNSAT`**!

### Por que `LIA` Precisa de Disjunções (Não-Convexidade)?
Se tivermos $(1 \le x \le 2) \land f(x) \neq f(1) \land f(x) \neq f(2)$ em `LIA` + `EUF`: `LIA` não pode afirmar $x = 1$ nem $x = 2$ isoladamente, mas sabe que $(x = 1 \lor x = 2)$! Numa teoria **não-convexa** como `LIA`, o coordenador envia a cláusula de divisão de casos $(x = 1 \lor x = 2)$ de volta ao CDCL, que testa primeiro $x = 1$ (conflito com $f(x) \neq f(1)$) e depois $x = 2$ (conflito com $f(x) \neq f(2)$) $\implies$ `UNSAT`!

---

## 3. Como Funcionam `LRA`/`LIA`, `BV` e `Arrays` Passo a Passo

### A. Simplex Dual Incremental (`LRA` / `LIA`)
Em `LRA`, cada soma linear vira uma **variável de folga** $s_j$ na matriz fixa $A\vec{x} = \vec{0}$ com limites simples $l_i \le x_i \le u_i$:
* **Exemplo concreto:** Considere $x \ge 2$, $y \ge 3$ e $x + y \le 4$.
  1. Criamos a variável de folga $s = x + y$, ou seja, a equação fixa $x + y - s = 0$.
  2. Os literais impõem os limites: $x \in [2, +\infty)$, $y \in [3, +\infty)$, $s \in (-\infty, 4]$.
  3. Começamos com a atribuição inicial satisfazendo a equação: $x = 2, y = 3 \implies s = 5$.
  4. Mas $s = 5$ **viola** o limite superior $s \le 4$! O Simplex dual tenta diminuir $s$ reduzindo $x$ ou $y$ na linha $s = x + y$. Porém tanto $x = 2$ quanto $y = 3$ já estão presos nos seus limites mínimos ($l_x = 2, l_y = 3$)!
  5. **Conflito imediato** + explicação mínima lida direto da linha do tableau: $(\neg(x \ge 2) \lor \neg(y \ge 3) \lor \neg(x + y \le 4))$. Quando o CDCL faz *backjump*, a matriz $A$ fica intacta — apenas relaxamos os limites!

### B. Bit-Vectors (`BV`) em Complemento de 2
Em um registrador de largura $w$ bits, o valor com sinal (*signed*) de um vetor $b = (b_{w-1}, \dots, b_0)$ é:

$$\text{signed}(b) = -b_{w-1} \cdot 2^{w-1} + \sum_{i=0}^{w-2} b_i \cdot 2^i$$

* **Como ler em português:** O bit mais à esquerda ($b_{w-1}$) vale $-2^{w-1}$ se for `1`; todos os outros bits somam potências positivas de 2.
* **Tabela concreta em 4 bits ($w = 4$):**

| Bits | Sem sinal (*unsigned*, `bvule`) | Com sinal (*signed*, `bvsle`) | Fenômeno importante |
| :--- | :--- | :--- | :--- |
| `0111` | `7` | `+7` | Maior inteiro positivo com sinal em 4 bits |
| `1000` | `8` | **`-8`** | `0111 + 0001 = 1000` (salta de `+7` para `-8`!) |
| `1111` | `15` | **`-1`** | `1111 < 0000` com sinal (`bvsle`), mas `1111 > 0000` sem sinal (`bvule`)! |

### C. Axiomas da Teoria de *Arrays* (McCarthy)
Para todo *array* $a$, índices $i, j$ e valor $v$:

$$\text{select}(\text{store}(a, i, v), i) = v \qquad\qquad i \neq j \;\longrightarrow\; \text{select}(\text{store}(a, i, v), j) = \text{select}(a, j)$$
$$\bigl(\forall i.\; \text{select}(a, i) = \text{select}(b, i)\bigr) \;\longrightarrow\; a = b$$

* **Como ler em português:** (1) Ler no índice $i$ onde acabou de gravar $v$ devolve $v$; (2) ler num índice diferente $j \neq i$ devolve o que já estava em $a$; (3) dois *arrays* iguais em todos os índices são o mesmo *array*.
* **Exemplo concreto:** Seja $a' = \text{store}(a, i, 10)$ e $a'' = \text{store}(a', j, 20)$. Queremos saber se $\text{select}(a'', i) = 10$ vale sempre. O *T-Solver* instancia os axiomas apenas nos índices $\{i, j\}$:
  * Se $i \neq j$, $\text{select}(a'', i) = \text{select}(a', i) = 10$ (verdadeiro!).
  * Se $i = j$, $\text{select}(a'', i) = \text{select}(a'', j) = 20 \neq 10$ (**contraexemplo encontrado: `i = j`**)!

---

## 4. Tabela Comparativa das Teorias SMT-LIB

| Teoria | Domínio Típico | Algoritmo Principal | Decidibilidade (*Quantifier-Free*) | Custo Prático Típico |
| :--- | :--- | :--- | :--- | :--- |
| `EUF` | Funções não interpretadas, igualdade | Fecho de congruência + *proof forest* | Decidível | $\mathcal{O}(n \log n)$ — muito rápido |
| `LRA` | Reais/racionais ($\mathbb{R}$) lineares | Simplex dual incremental | Decidível | Polinomial na prática |
| `LIA` | Inteiros ($\mathbb{Z}$) lineares | Simplex + planos de corte + *branch-and-bound* | Decidível | $NP$-completo (muito escalável em código) |
| `NIA` | Inteiros não-lineares ($x \cdot y$) | Linearização parcial, intervalos, CAD heurístico | **Indecidível** | Frequente `unknown` / *timeout* |
| `BV` | Inteiros de largura fixa ($2^{32}, 2^{64}$) | Reescrita algébrica + *bit-blasting* CDCL | Decidível | $NP$-completo (multiplicação 64 bits é cara) |
| `Arrays` | Memória / vetores funcionais | Instanciação preguiçosa de McCarthy | Decidível | Explosão de casos com muitos `store` em cadeia |

---

## Armadilhas Comuns

1. **Cair sem perceber em `NIA` ao modelar código:** Multiplicar duas variáveis (`x * y`) em modelos de programas tira o problema de `QF_LIA` (decidível) e joga em `QF_NIA` (indecidível!). Quando trabalhar com largura fixa (32/64 bits) e precisar de operações de máquina, prefira `QF_BV` ou isole o produto com lemas.
2. **Confundir `Int` (`LIA`) com `int32_t` do C (`BV`):** Em `LIA`, `x + 1 > x` é sempre verdadeiro. Em C/Java (`BV` de 32 bits), quando `x = 2147483647` (`INT_MAX`), `x + 1` dá *overflow*! Usar `LIA` para provar código C sem checar limites de largura gera falsos positivos de segurança [5].
3. **Cadeias longas de `store` condicionais:** Escrever 50 `store`s encadeados com `ite` (*if-then-else*) cria $2^{50}$ caminhos potenciais na regra $i \neq j$ de McCarthy.

---

## Roteiro de Laboratório

1. Trace no papel o fecho de congruência passo a passo para: $f(f(a)) = a \;\land\; f(a) = b \;\land\; f(b) \neq a$. Liste as classes do *Union-Find* após cada passo e o *Theory Lemma* final.
2. Execute no papel o passo Simplex dual com variável de folga $s = x + y$ para provar conflito entre $x \ge 2$, $y \ge 3$ e $x + y \le 4$.
3. Trace a combinação de **Nelson–Oppen** para $(x + 1 \le y) \land (y \le x + 1) \land (f(y) \neq f(x + 1))$ aplicando purificação ($v = x + 1$).

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Texto](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
