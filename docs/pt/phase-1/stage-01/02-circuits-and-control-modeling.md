# 02 — Modelagem Proposicional de Circuitos e Controlo

[Índice do Estágio](./README.md) | [Anterior: 01 — Sintaxe, Semântica e CNF](./01-propositional-syntax-semantics-and-cnf.md) | [Próximo: 03 — Cálculo de Resolução Proposicional](./03-propositional-resolution.md)

---

Em 1994, a Intel descobriu o famoso **bug FDIV do Pentium**: para algumas combinações muito raras de dois números de ponto flutuante, o circuito divisor do processador devolvia um resultado errado na quinta casa decimal. Testes aleatórios de milhões de divisões podiam passar sem esbarrar nesses pares exatos — e o recall custou à Intel US$ 475 milhões.

Como garantir que **nenhuma** das bilhões de entradas possíveis produza uma saída errada em um circuito ou em uma função crítica? O segredo é perceber que um circuito sem memória — ou um trecho de código sem laços infinitos — é, na verdade, uma **fórmula lógica disfarçada** [4]. Se conseguirmos traduzi-lo para lógica proposicional, podemos pedir a um verificador que *inverta* o circuito e procure automaticamente por qualquer entrada que dispare o bug [4].

---

## Conceitos e Terminologia

* **Circuito Combinacional:** circuito digital sem memória interna (sem *flip-flops*, registradores ou ciclos de realimentação). A saída em qualquer instante depende **apenas** dos valores presentes nas entradas naquele momento.
* **Fio (*Wire*) $\leftrightarrow$ Átomo Proposicional:** cada fio elétrico de 1 bit no diagrama do circuito vira uma variável booleana (como $a, b, s_1, c_{\text{out}}$) que vale `1` ($\top$, tensão alta) ou `0` ($\bot$, tensão baixa) [4].
* **Porta Lógica $\leftrightarrow$ Restrição Relacional:** em programação imperativa, `z = x && y` tem direção fixa (calcula `z` a partir de `x` e `y`). Em lógica, escrevemos a relação simétrica $z \leftrightarrow (x \land y)$ ("$z$ é verdadeiro se e somente se $x$ e $y$ forem verdadeiros"). Isso permite raciocinar **para a frente** (simulando entradas) e **para trás** (fixando um erro na saída e descobrindo qual entrada o causou!).
* **Notação $\triangleq$ ("definido como"):** usada quando criamos uma abreviação ou definição nova. Por exemplo, $\text{mux}(s, a, b) \triangleq (s \land a) \lor (\neg s \land b)$ significa "o nome $\text{mux}(s,a,b)$ é definido pela fórmula à direita".
* **Multiplexador (`MUX` / `ite`):** componente eletrônico (ou operador lógico) que funciona como um interruptor condicional: dado um bit seletor $s$ e duas entradas $a$ e $b$, se $s = 1$ ele repassa $a$; se $s = 0$ ele repassa $b$. Em verificação de software chama-se `ite` (*if-then-else*).
* **Grafo Acíclico Dirigido (DAG):** rede de nós ligados por setas sem nenhum caminho fechado que volte ao mesmo nó — exatamente a topologia de um circuito combinacional ou do fluxo de dados de um código sem `while`.
* **Forma SSA (*Static Single Assignment*):** técnica clássica de compiladores onde **cada variável só recebe atribuição uma única vez**. Se o código reescreve `y` duas vezes, criamos versões `y_1` e `y_2`, eliminando mutação de estado e permitindo traduzir código C/Rust diretamente para equações lógicas.
* ***Bit-blasting*:** técnica de explodir operações sobre inteiros de $k$ bits (como `uint8` ou `int32`) em $k$ fios booleanos ligados por portas lógicas individuais [4, 25].
* ***Framing* (Preservação de Estado):** regra que exige copiar explicitamente `x_novo = x_antigo` nos caminhos `if/else` que não modificam `x`.

---

## 1. Passo a Passo: Do *Half-Adder* ao *Full-Adder*

Para somar dois bits em hardware, começamos pelo **Meio-Somador (*Half-Adder*)**, que soma dois bits $a$ e $b$ e produz dois fios de saída: o bit de soma $s$ e o bit de "vai-um" (*carry*) $c$.

### Tabela-Verdade e Portas do Half-Adder

| $a$ | $b$ | Soma binária ($a + b$) | Bit *carry* ($c = a \land b$) | Bit soma ($s = a \oplus b$) |
| :-: | :-: | :---: | :-: | :-: |
| `0` | `0` | `00` (0) | `0` | `0` |
| `0` | `1` | `01` (1) | `0` | `1` |
| `1` | `0` | `01` (1) | `0` | `1` |
| `1` | `1` | `10` (2) | `1` | `0` |

Note como a aritmética binária vira pura lógica booleana:
* $s \leftrightarrow (a \oplus b)$ — **Como ler em português:** "O bit de soma $s$ vale 1 se e somente se $a$ e $b$ forem diferentes (um `1` e um `0`)."
* $c \leftrightarrow (a \land b)$ — **Como ler em português:** "O bit de vai-um $c$ vale 1 se e somente se ambos $a$ e $b$ valerem 1."

### Encadeando um Full-Adder (Porta por Porta e Tabela Completa)

Quando somamos números de vários bits (como um somador de 2 ou 64 bits), cada coluna precisa somar $a$, $b$ **e** o *carry* vindo da coluna anterior ($c_{\text{in}}$). Ligamos **dois Half-Adders** e uma porta `OR`:

```mermaid
flowchart LR
    A["Entrada a"] --> XOR1["XOR 1"]
    B["Entrada b"] --> XOR1
    XOR1 -->|"fio s1 = a ⊕ b"| XOR2["XOR 2"]
    Cin["Entrada c_in"] --> XOR2
    XOR2 --> Sum["Saída sum"]
    A --> AND1["AND 1"]
    B --> AND1
    Cin --> AND2["AND 2"]
    XOR1 --> AND2
    AND1 -->|"fio g1 = a ∧ b"| OR1["OR 1"]
    AND2 -->|"fio g2 = s1 ∧ c_in"| OR1
    OR1 --> Cout["Saída c_out"]
```

Veja todas as 8 combinações possíveis na tabela-verdade do Full-Adder, acompanhando os fios internos ($s_1, g_1, g_2$):

| $a$ | $b$ | $c_{\text{in}}$ | $s_1 = a \oplus b$ | $g_1 = a \land b$ | $g_2 = s_1 \land c_{\text{in}}$ | $\text{sum} = s_1 \oplus c_{\text{in}}$ | $c_{\text{out}} = g_1 \lor g_2$ | Soma $a+b+c_{\text{in}}$ |
| :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| `0` | `0` | `0` | `0` | `0` | `0` | **`0`** | **`0`** | `00` (0) |
| `0` | `0` | `1` | `0` | `0` | `0` | **`1`** | **`0`** | `01` (1) |
| `0` | `1` | `0` | `1` | `0` | `0` | **`1`** | **`0`** | `01` (1) |
| `0` | `1` | `1` | `1` | `0` | `1` | **`0`** | **`1`** | `10` (2) |
| `1` | `0` | `0` | `1` | `0` | `0` | **`1`** | **`0`** | `01` (1) |
| `1` | `0` | `1` | `1` | `0` | `1` | **`0`** | **`1`** | `10` (2) |
| `1` | `1` | `0` | `0` | `1` | `0` | **`0`** | **`1`** | `10` (2) |
| `1` | `1` | `1` | `0` | `1` | `0` | **`1`** | **`1`** | `11` (3) |

Todas as 5 equações relacionais do circuito formam uma única conjunção lógica $\Phi_{\text{FA}}$:

$$\Phi_{\text{FA}} \triangleq \big(s_1 \leftrightarrow (a \oplus b)\big) \land \big(\text{sum} \leftrightarrow (s_1 \oplus c_{\text{in}})\big) \land \big(g_1 \leftrightarrow (a \land b)\big) \land \big(g_2 \leftrightarrow (s_1 \land c_{\text{in}})\big) \land \big(c_{\text{out}} \leftrightarrow (g_1 \lor g_2)\big)$$

**Como ler em português:** "Um conjunto de valores nos fios $(a, b, c_{\text{in}}, s_1, g_1, g_2, \text{sum}, c_{\text{out}})$ só é fisicamente possível neste circuito se respeitar simultaneamente as 5 restrições de porta acima."

### Invertendo o Circuito (Propriedade vs. Contraexemplo)
Em vez de simular de trás para frente na mão, podemos perguntar ao motor lógico:
$$\Phi_{\text{FA}} \land (a = 1) \land (\text{sum} = 0) \land (c_{\text{out}} = 0)$$
Essa consulta pede: *"existe alguma entrada com $a = 1$ que faça a soma total dar `00` (zero)?"*
* Pela restrição $c_{\text{out}} = 0$ na porta `OR 1`, temos $g_1 = 0$ e $g_2 = 0$.
* Como $a = 1$ e $g_1 = (a \land b) = 0$, somos forçados a ter $b = 0$.
* Logo $s_1 = (1 \oplus 0) = 1$.
* Mas $g_2 = (s_1 \land c_{\text{in}}) = 0$ com $s_1 = 1$ força $c_{\text{in}} = 0$.
* Então $\text{sum} = (s_1 \oplus c_{\text{in}}) = (1 \oplus 0) = 1$, o que **contradiz** $\text{sum} = 0$!
Logo a fórmula é **UNSAT** — provando matematicamente que é impossível somar 1 com bits não negativos e obter 0 [4].

### Exemplo Extra: Comparador de Igualdade de 2 Bits (Passo a Passo)
Como verificamos em hardware se dois números de 2 bits $A = (a_1, a_0)$ e $B = (b_1, b_0)$ são idênticos?
* Dois bits $x$ e $y$ são iguais se e somente se $\neg(x \oplus y)$ (porta **XNOR**, ou seja, $(x \leftrightarrow y)$).
* Logo, para 2 bits, construímos os fios auxiliares:
  $$e_0 \leftrightarrow \neg(a_0 \oplus b_0), \qquad e_1 \leftrightarrow \neg(a_1 \oplus b_1), \qquad \text{eq} \leftrightarrow (e_0 \land e_1)$$
* **Teste 1 ($A = 10_2, B = 10_2$):** $a_1=1, a_0=0, b_1=1, b_0=0 \implies e_0 = \neg(0 \oplus 0) = 1$, $e_1 = \neg(1 \oplus 1) = 1$, $\text{eq} = 1 \land 1 = \mathbf{1}$.
* **Teste 2 ($A = 10_2, B = 11_2$):** $a_0=0, b_0=1 \implies e_0 = \neg(0 \oplus 1) = 0$, $\text{eq} = 0 \land 1 = \mathbf{0}$.
* Esse mesmo padrão escala para comparadores de 64 bits em CPUs reais usando exatamente $3 \times 64$ portas básicas!
* **Contagem de cláusulas em Tseitin:** expandindo pela tabela do Módulo 01, cada porta `XOR` gera 4 cláusulas, cada `NOT` gera 2 cláusulas e a porta `AND` final gera 3 cláusulas — logo o comparador de 2 bits inteiro cabe em apenas $2 \times (4 + 2) + 3 = \mathbf{15\text{ cláusulas}}$, sem nenhuma explosão exponencial!

### Por que "Inverter o Circuito" Funciona em Circuitos Reais?
Note uma propriedade contraintuitiva da lógica proposicional: quando escrevemos $\Phi_{\text{FA}}$ e fixamos $c_{\text{out}} = 1, \text{sum} = 0$, não existe um "laço de execução" indo da esquerda para a direita. Todas as cláusulas são restrições simultâneas. Isso significa que o mesmo arquivo DIMACS CNF serve para **três tarefas diferentes** apenas mudando as cláusulas unitárias da raiz:
1. **Simulação:** fixe as entradas $(a, b, c_{\text{in}})$ $\to$ o motor deduz $(c_{\text{out}}, \text{sum})$.
2. **Busca de Erro (Inversão):** fixe a saída proibida $\to$ o motor descobre se existe alguma entrada que a cause.
3. **Verificação de Equivalência:** ligue dois circuitos diferentes às mesmas entradas $A, B$ e adicione $\text{saída}_1 \neq \text{saída}_2$ $\to$ se for **UNSAT**, os circuitos são 100% equivalentes!

---

## 2. Condições de Controlo em Software (Codificação SSA com `ite`)

O mesmo raciocínio funciona para programas imperativos sem ciclos infinitos [4]. Considere este trecho em C sobre variáveis booleanas (`0` ou `1`):

```c
// Versão 1 (com bug sutil!)
bool y;
if (cond) {
    y = a && b;
} else {
    y = a || b;
}
assert(y || !a);
```

Em C, a variável `y` sofre mutação em dois ramos diferentes. Para transformar isso em lógica (onde valores são imutáveis), convertemos para **SSA (*Static Single Assignment*)**, dando um nome novo a cada escrita e juntando os dois caminhos com um multiplexador `ite(cond, r1, r2)`:

```mermaid
flowchart TD
    In["Entradas: cond, a, b"] --> Branch{"cond == true?"}
    Branch -->|"Sim (then)"| Y1["y1 ↔ (a ∧ b)"]
    Branch -->|"Não (else)"| Y2["y2 ↔ (a ∨ b)"]
    Y1 --> Merge["y_final ↔ ite(cond, y1, y2)"]
    Y2 --> Merge
    Merge --> Assert["assert(y_final ∨ ¬a)"]
```

$$\text{ite}(s, x, y) \triangleq (s \land x) \lor (\neg s \land y)$$

**Como ler em português:** "Se o seletor $s$ for verdadeiro, o valor do `ite` é $x$; caso contrário ($s$ falso), o valor é $y$."

Aplicando ao código C acima, obtemos as equações do programa $S_{\text{prog}}$:
1. $y_1 \leftrightarrow (a \land b)$ *(valor de `y` no ramo `then`)*
2. $y_2 \leftrightarrow (a \lor b)$ *(valor de `y` no ramo `else`)*
3. $y_{\text{final}} \leftrightarrow \text{ite}(\text{cond}, y_1, y_2)$ *(valor final após o `if/else`)*

E a propriedade exigida pelo `assert` é $P \triangleq (y_{\text{final}} \lor \neg a)$, cuja negação é $\neg P \equiv (\neg y_{\text{final}} \land a)$.

### Caso SAT (Encontrando o Contraexemplo Passo a Passo)
Queremos saber se existe alguma entrada $(\text{cond}, a, b)$ onde $S_{\text{prog}} \land \neg P$ seja verdadeiro:
1. Para satisfazer $\neg P = (\neg y_{\text{final}} \land a)$, o verificador é obrigado a escolher **$a = 1$** e **$y_{\text{final}} = 0$**.
2. Com $a = 1$, calculamos o ramo `else`: $y_2 = (1 \lor b) = \mathbf{1}$.
3. Como $y_{\text{final}}$ precisa ser `0`, o seletor `cond` **não** pode escolher $y_2$ (que vale `1`). Logo $\text{cond}$ precisa ser **`1`**, escolhendo $y_1$!
4. Para que $y_{\text{final}} = y_1 = 0$ com $a = 1$, a equação $y_1 \leftrightarrow (1 \land b)$ obriga **$b = 0$**.

Portanto, a fórmula $S_{\text{prog}} \land \neg P$ é **SAT**, e o único modelo retornado é **$(\text{cond}=1, a=1, b=0)$**: exatamente o caso de teste que faz o `assert` explodir em produção!

### Caso UNSAT (Provando a Correção após o Conserto)
Suponha que o desenvolvedor corrija o bug trocando `y = a && b` por `y = a`. Agora testamos $S_{\text{corrigido}} \land \neg P$:
1. Temos $y_1 \leftrightarrow a$ e $y_2 \leftrightarrow (a \lor b)$.
2. Para satisfazer $\neg P = (\neg y_{\text{final}} \land a)$, novamente precisamos de **$a = 1$** e **$y_{\text{final}} = 0$**.
3. Porém, com $a = 1$, temos **$y_1 = 1$** e **$y_2 = (1 \lor b) = 1$**!
4. Independente de `cond` ser `0` ou `1`, $\text{ite}(\text{cond}, 1, 1)$ vale sempre **`1`**, o que contradiz $y_{\text{final}} = 0$!

Não existe **nenhuma** combinação das 8 entradas possíveis que satisfaça $S_{\text{corrigido}} \land \neg P$. A resposta é **UNSAT**, provando matematicamente que o `assert` nunca falha [1, 4].

---

## 3. Verificação em Python: Somador de 2 bits e Injeção de Defeito

Para tornar concreto como somadores de múltiplos bits são modelados como circuitos combinacionais, veja o verificador exaustivo em Python abaixo: ele modela um somador de 2 bits (*Half-Adder* no bit 0 + *Full-Adder* no bit 1) e prova a comutatividade $\text{add}(A, B) = \text{add}(B, A)$ para todas as 16 entradas, além de expor o contraexemplo quando trocamos uma porta por defeito:

```python
def full_adder(a: int, b: int, cin: int, buggy_xor: bool = False) -> tuple[int, int]:
    s1 = (a | b) if buggy_xor else (a ^ b)   # Defeito: OR no lugar de XOR!
    sum_bit = s1 ^ cin
    cout = (a & b) | (s1 & cin)
    return sum_bit, cout

def add_2bit(a: tuple[int, int], b: tuple[int, int], buggy: bool = False) -> tuple[int, int, int]:
    # a = (a1, a0), b = (b1, b0) -> retorna (cout, s1, s0)
    s0, c0 = a[0] ^ b[0], a[0] & b[0]               # Half-Adder no bit menos significativo
    s1, cout = full_adder(a[1], b[1], c0, buggy)    # Full-Adder no bit 1
    return cout, s1, s0

def check_commutativity(buggy: bool) -> None:
    for bits in range(16):
        a = ((bits >> 3) & 1, (bits >> 2) & 1)
        b = ((bits >> 1) & 1, bits & 1)
        if add_2bit(a, b, buggy=False) != add_2bit(b, a, buggy=buggy):
            print(f"SAT (bug={buggy}) -> Contraexemplo: A={a}, B={b}!")
            return
    print(f"UNSAT (bug={buggy}) -> Comutatividade provada para todos os 16 pares!")

if __name__ == "__main__":
    check_commutativity(buggy=False)
    check_commutativity(buggy=True)
```

---

## 4. Armadilhas Clássicas na Modelagem Booleana

1. **Esquecer o *framing* em ramos `else`:** considere o código:
   ```c
   if (cond) { x = true; }
   assert(x || !cond);
   ```
   Aqui não existe bloco `else`. Vamos comparar a tradução **errada** (sem *framing*) com a **correta**:
   * **Errada (sem `x_else ↔ x_0`):** geramos $x_1 \leftrightarrow \top$ e $x_{\text{final}} \leftrightarrow \text{ite}(\text{cond}, x_1, x_2)$ e testamos $S \land \neg(x_{\text{final}} \lor \neg \text{cond})$. O motor tenta satisfazer $\neg x_{\text{final}} \land \text{cond}$: se `cond = 1`, `ite` escolhe $x_1 = 1$, então esse trecho ainda dá UNSAT — **mas** se o `assert` fosse `assert(x || !x_inicial)` (exigindo que `x` só muda no `if`), o verificador escolheria `cond = 0, x_0 = 1, x_2 = 0`, gerando um **falso alarme impossível** porque `x_2` ficou livre!
   * **Correta (com *framing*):** adicionamos explicitamente a equação de cópia $x_2 \leftrightarrow x_0$ ("no ramo `else`, o valor de `x` permanece igual ao da entrada $x_0$"). Agora `x_2` nunca pode divergir de `x_0`.

2. **Explosão por *bit-blasting* em multiplicação:** modelar somadores e comparadores de 2 a 32 bits em lógica proposicional pura funciona bem, mas multiplicar dois inteiros de 64 bits gera milhares de portas `AND`/`XOR` entrelaçadas (onde SAT sofre exponencialmente). Por isso, na **Fase 2**, uniremos SAT com teorias algébricas de palavra inteira via **SMT** [1, 25].
3. **Laços sem cota (*loops* `while`):** portas combinacionais e SSA lidam apenas com DAGs (sem ciclos). Para modelar laços ou circuitos sequenciais com memória, precisamos desenrolar o código por $k$ passos (*Bounded Model Checking*) ou provar invariantes por indução [1, 4].

### Tabela Resumo: Hardware / C $\leftrightarrow$ Lógica Proposicional

| Construto de Hardware ou Código | Equivalente em Lógica Proposicional |
| :--- | :--- |
| Fio de 1 bit / variável booleana SSA `v_k` | Átomo proposicional $v_k \in \mathcal{P}$ |
| Porta `AND` / `OR` / `NOT` / `XOR` | Restrição relacional $z \leftrightarrow (x \land y)$, etc. |
| `if (c) { y = A; } else { y = B; }` | $y_1 \leftrightarrow A,\; y_2 \leftrightarrow B,\; y_{\text{f}} \leftrightarrow (c \land y_1) \lor (\neg c \land y_2)$ |
| `if (c) { x = A; }` *(sem `else`)* | $x_1 \leftrightarrow A,\; x_2 \leftrightarrow x_0,\; x_{\text{f}} \leftrightarrow \text{ite}(c, x_1, x_2)$ |
| `assert(P)` no final do bloco | Testar se $(\text{Sistema} \land \neg P)$ é **UNSAT** |

---

## Roteiro de Laboratório

1. **Comparador de Igualdade de 2 bits:** Modele dois números de 2 bits $A = (a_1, a_0)$ e $B = (b_1, b_0)$. A saída `eq` deve valer `1` se e somente se $\neg(a_1 \oplus b_1) \land \neg(a_0 \oplus b_0)$. Traduza para Tseitin usando o `TseitinEncoder` do Módulo 01.
2. **Somador de 2 bits em Tseitin:** Converta a função `add_2bit` acima para AST proposicional do Módulo 01 e gere o arquivo `.cnf` provando que `add(A, B) == add(B, A)` é **UNSAT** quando negada [4].
3. **Exercício SSA:** Traduza à mão para SSA com `ite` o trecho `if (p) { x = !q; } else { y = p; } assert(x || y);` cuidando explicitamente do *framing* tanto de `x` (no `else`) quanto de `y` (no `if`), e ache manualmente se o `assert` pode falhar.

---

## Referências

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[4]** John Harrison — *Formal verification* (University of Cambridge).
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis*.
