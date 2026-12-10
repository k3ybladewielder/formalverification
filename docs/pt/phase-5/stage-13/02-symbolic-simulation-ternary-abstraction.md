# 02 — Simulação Simbólica e Abstração Ternária `{0, 1, X}`

[Índice do Estágio 13](./README.md) | [Anterior: 01 — Equivalência Combinacional (CEC) e Construção *Miter*](./01-combinational-equivalence-and-miters.md) | [Próximo: 03 — Equivalência Sequencial (SEC) e Fronteiras de Ferramental](./03-sequential-equivalence-concepts.md)

---

No módulo anterior, provamos equivalência tratando todos os fios do circuito como variáveis booleanas exatas (`0` ou `1`). Porém, quando verificamos grandes unidades de um processador — como um banco com 32 registradores de 64 bits (2.048 bits de estado) ou uma memória cache inteira — enfrentamos dois extremos opostos [4]:

1. **Simulação concreta** (colocar `0`s e `1`s específicos em cada fio) exige testar $2^k$ combinações. Para $k = 2.048$, é fisicamente impossível [4].
2. **Simulação simbólica pura** (colocar uma variável booleana simbólica diferente $a_1, a_2, \dots, a_{2048}$ em cada fio) evita rodar $2^{2048}$ testes, mas constrói fórmulas booleanas gigantescas até para os milhares de bits que **nem sequer influenciam a operação atual** [4].

A solução clássica da verificação formal de hardware — que deu origem ao método industrial **STE (*Symbolic Trajectory Evaluation*)** — é combinar **variáveis simbólicas booleanas** nos fios de interesse com um terceiro valor abstrato **`X`** ("desconhecido" / *don't care*) nos fios irrelevantes, operando sobre a **álgebra ternária de Kleene** $\{0, 1, X\}$ [4].

---

## Conceitos e Terminologia

### 1. Simulação Concreta vs. Simulação Simbólica
* **Simulação Concreta (Binária):** Executa o circuito atribuindo constantes fixas `0` ou `1` a cada entrada. Cada execução testa apenas **um único ponto** no universo de $2^k$ entradas possíveis [4].
* **Simulação Simbólica:** Em vez de passar `0` ou `1`, atribui **variáveis simbólicas** ($a, b, s, \dots$) às entradas e propaga expressões algébricas/lógicas pelas portas. Uma única passagem simbólica representa simultaneamente bilhões ou trilhões de execuções concretas [4].

### 2. Abstração Ternária, Álgebra de Kleene e STE
* **Abstração Ternária ($\mathcal{T} = \{0, 1, X\}$):** Extensão do conjunto booleano $\{0, 1\}$ com um terceiro valor **`X`** (*unknown*), que significa "este fio pode valer `0` ou `1` no hardware real, e não queremos rastrear qual dos dois é" [4].
* **Ordem Parcial de Informação ($\sqsubseteq_i$):** Relação que ordena os três valores pelo grau de certeza que temos sobre o fio: `X` tem menos informação do que `0` e menos informação do que `1` ($X \sqsubseteq_i 0$ e $X \sqsubseteq_i 1$), enquanto `0` e `1` são incomparáveis (ambos representam conhecimento completo).
* **Álgebra Ternária de Kleene (Lógica Trivalente Forte):** Definição exata de como as portas `NOT`, `AND`, `OR`, `XOR` e `MUX` respondem quando recebem `X` na entrada, garantindo a propriedade matemática de **monotonicidade** (substituir `X` por `0` ou `1` nunca contradiz uma saída que já havia resultado em `0` ou `1`) [4].
* **Perda de Correlação (*X-Pessimism*):** Fenômeno em que a abstração ternária pura trata duas ocorrências do mesmo `X` como independentes (por exemplo, $X \oplus X = X$ em vez de `0`), gerando resultados conservadores demais (`X`) onde o circuito real sempre daria uma constante [4].
* **Codificação *Dual-Rail*:** Técnica para representar $\{0, 1, X\}$ e símbolos booleanos juntos dentro de um solucionador SAT/SMT usando **dois bits booleanos por fio**: `(can_be_1, can_be_0)` [4].
* **STE (*Symbolic Trajectory Evaluation*):** Técnica formal criada por Bryant e Seger (usada amplamente na Intel, IBM e Arm) que mistura valores simbólicos booleanos e `X` ao longo de janelas finitas de ciclos de relógio para verificar caches, memórias e unidades aritméticas inteiras [4].

---

## 1. Simulação Simbólica: De Constantes a Expressões

Considere um multiplexador $2:1$ com um bit seletor $s$ e dois barramentos de 64 bits $\vec{A}$ e $\vec{B}$:

$$Y = \text{MUX}(s, \vec{A}, \vec{B}) = (\neg s \land \vec{A}) \lor (s \land \vec{B})$$

> **Como ler em português:** "Se o seletor $s$ for `0` ($\neg s = 1$), a saída $Y$ copia $\vec{A}$; se o seletor $s$ for `1`, a saída $Y$ copia $\vec{B}$."
> * **Exemplo concreto:** Se $s = 0$, $\vec{A} = \text{0xFF}$ e $\vec{B} = \text{0x12}$, então $Y = (1 \land \text{0xFF}) \lor (0 \land \text{0x12}) = \text{0xFF}$.

Na simulação concreta, testar todas as combinações de $(s, \vec{A}, \vec{B})$ exigiria $2^{1 + 64 + 64} = 2^{129}$ execuções. Na **simulação simbólica** [4]:
1. Atribuímos variáveis simbólicas $\vec{a} = (a_0, \dots, a_{63})$ a $\vec{A}$ e $\vec{b} = (b_0, \dots, b_{63})$ a $\vec{B}$.
2. Fixamos o seletor $s = 0$ e propagamos as expressões: $\neg 0 \land a_i = 1 \land a_i = a_i$, enquanto $0 \land b_i = 0$.
3. Logo, $Y = \vec{a} \lor 0 = \vec{a}$. Com **uma única execução simbólica**, provamos que $\text{MUX}(0, \vec{A}, \vec{B}) = \vec{A}$ vale para todos os $2^{128}$ pares de palavras de 64 bits!

Mas note o desperdício: se $\vec{B}$ vier da saída de um multiplicador gigante de 64 bits antes de chegar ao multiplexador, a simulação simbólica pura vai construir toda a fórmula gigante do multiplicador em $\vec{b}$ só para multiplicá-la por `0` no final [4]. Se colocarmos $\vec{B} = X$, a propagação pula completamente o multiplicador!

---

## 2. Tabelas-Verdade Completas da Álgebra Ternária de Kleene (`{0, 1, X}`)

Na álgebra trivalente forte de Kleene, uma porta só devolve `0` ou `1` quando **todas** as possíveis substituições concretas de `X` por `{0, 1}` produzem exatamente aquele mesmo bit. Caso contrário, a porta devolve `X` [4].

Abaixo estão as tabelas completas para os cinco operadores fundamentais: `NOT`, `AND`, `OR`, `XOR` e `MUX`.

### `NOT` ($\neg a$)
| $a$ | $\neg a$ | Justificativa |
| :---: | :---: | :--- |
| `0` | `1` | Negação clássica |
| `1` | `0` | Negação clássica |
| `X` | **`X`** | Se `X` for `0` vira `1`; se `X` for `1` vira `0` |

### `AND` ($a \land b$)
| `AND` | `0` | `1` | `X` |
| :---: | :---: | :---: | :---: |
| **`0`** | `0` | `0` | **`0`** |
| **`1`** | `0` | `1` | `X` |
| **`X`** | **`0`** | `X` | `X` |

> **Por que `0 AND X = 0`?** Porque `0 AND 0 = 0` e `0 AND 1 = 0`. Não importa qual bit real esteja escondido atrás de `X`, o resultado sempre será `0`! Dizemos que `0` **absorve** o `X` [4].

### `OR` ($a \lor b$)
| `OR` | `0` | `1` | `X` |
| :---: | :---: | :---: | :---: |
| **`0`** | `0` | `1` | `X` |
| **`1`** | `1` | `1` | **`1`** |
| **`X`** | `X` | **`1`** | `X` |

> **Por que `1 OR X = 1`?** Porque `1 OR 0 = 1` e `1 OR 1 = 1`: o `1` domina a porta `OR` e absorve `X` [4].

### `XOR` ($a \oplus b$)
| `XOR` | `0` | `1` | `X` |
| :---: | :---: | :---: | :---: |
| **`0`** | `0` | `1` | `X` |
| **`1`** | `1` | `0` | `X` |
| **`X`** | `X` | `X` | **`X`** |

> **Por que `X XOR X = X` (e não `0`)?** Como a álgebra ternária pura não guarda identidade entre ocorrências distintas do símbolo `X`, o primeiro `X` pode representar um fio `p` e o segundo `X` pode representar outro fio `q`. Para `(p=0, q=1)`, `0 XOR 1 = 1`; para `(p=0, q=0)`, `0 XOR 0 = 0`. Como ambos são possíveis, a tabela devolve `X`.

### `MUX(sel, d0, d1)` (Seletor `sel` escolhe `d0` quando `0` e `d1` quando `1`)
| `sel` | `d0` | `d1` | `MUX(sel, d0, d1)` | Justificativa |
| :---: | :---: | :---: | :---: | :--- |
| `0` | `v` | `X` | **`v`** | `0` absorve o ramo `d1` inativo (`v` pode ser `0`, `1` ou `X`) |
| `1` | `X` | `v` | **`v`** | `1` absorve o ramo `d0` inativo |
| `X` | `0` | `0` | **`0`** (ideal) / `X` (via portas) | Ambos os ramos dão `0` (ver Seção 4 sobre *X-pessimism*!) |
| `X` | `1` | `1` | **`1`** (ideal) / `X` (via portas) | Ambos os ramos dão `1` |
| `X` | `0` | `1` | **`X`** | Depende de `sel` ser `0` ou `1` |

---

## 3. O Teorema da Monotonicidade (*Soundness* da Abstração)

Definimos a ordem de informação $\sqsubseteq_i$ em $\mathcal{T} = \{0, 1, X\}$ por:

$$X \sqsubseteq_i 0, \quad X \sqsubseteq_i 1, \quad \forall v \in \mathcal{T}.\; v \sqsubseteq_i v$$

> **Como ler em português:** "`X` é menos informativo que `0` e menos informativo que `1`; qualquer valor é ao menos tão informativo quanto ele próprio."

Todos os operadores da álgebra de Kleene são **monótonos** relativamente a $\sqsubseteq_i$:

$$\vec{u} \sqsubseteq_i \vec{v} \implies f^{\mathcal{T}}(\vec{u}) \sqsubseteq_i f^{\mathcal{T}}(\vec{v})$$

> **Como ler em português:** "Se trocarmos entradas `X` por valores concretos `0` ou `1` (aumentando a informação de $\vec{u}$ para $\vec{v}$), a saída também só pode ficar igual ou mais precisa — **nunca** pode mudar de `0` para `1` nem de `1` para `0`."
> * **Exemplo concreto:** Com $\vec{u} = (0, X)$, `AND(0, X) = 0`. Refinando $X \to 1$ ($\vec{v} = (0, 1)$), `AND(0, 1) = 0`, que satisfaz $0 \sqsubseteq_i 0$.

```mermaid
flowchart TD
    In1["Entrada Ativa A = simb(a) em {0, 1}"] --> Gate1["Logica do Caminho Selecionado"]
    In2["Registradores Inativos B = X"] -->|"Propagacao Ternaria"| Gate2["Circuito Secundario -> X"]
    Gate1 --> MUX["MUX(sel=0, In1, In2)"]
    Gate2 --> MUX
    MUX -->|"0 AND X = 0 (Absorcao)"| Out["Saida Y = simb(a) (Livre de X!)"]
    Out -->|"Teorema da Monotonicidade"| Proof["Prova Sound para Qualquer Valor Concreto em B"]
```

Consequência direta para engenharia [4]: se você atribuir `X` a 99% dos registradores não lidos e mantiver apenas os fios do caminho ativo como símbolos booleanos, e a saída observada resultar **livre de `X`**, então **por monotonicidade**, a prova é matematicamente válida (*sound*) para todas as $2^{2000}$ combinações possíveis nos registradores ignorados!

---

## 4. Perda de Correlação (*X-Pessimism*) vs. Simulação Simbólica

Embora a álgebra ternária pura nunca minta quando devolve `0` ou `1` (*soundness*), ela é **incompleta**: às vezes devolve `X` mesmo quando o circuito real sempre produziria uma constante fixa [4].

Veja dois exemplos clássicos de **perda de correlação (*X-pessimism*)**:
1. **`p XOR p` (ou `p OR ~p`):**
   * Na **abstração ternária pura**, se colocarmos $p = X$, perdemos a informação de que os dois lados são o *mesmo* fio! Logo $X \oplus X = X$ e $X \lor \neg X = X \lor X = X$.
   * Na **simulação simbólica**, atribuímos o símbolo booleano $p$ ao fio. Então $p \oplus p$ simplifica para `0`, e $p \lor \neg p$ simplifica para `1`!
2. **`MUX(X, 1, 1)` decomposto em portas:**
   * Se construirmos `MUX(s, d0, d1)` como `(~s & d0) | (s & d1)` e passarmos `s = X, d0 = 1, d1 = 1`, a álgebra ternária calcula `(~X & 1) | (X & 1) = X | X = X`, esquecendo que `s` e `~s` nunca podem ser ambos `0` ao mesmo tempo!

**Como a indústria (STE) resolve isso [4]?** Usando a **codificação *dual-rail***: cada fio carrega um par de expressões booleanas `(c1, c0)` ("pode ser 1?", "pode ser 0?"). Com isso, os fios de dados inativos ficam em `X = (True, True)`, enquanto qualquer fio que cause reconvergência correlacionada (como `sel` ou `p`) é promovido seletivamente para um símbolo booleano `(p, Not(p))`!

---

## 5. Exemplo Prático: Simulador *Dual-Rail* Simbólico-Ternário em Python + Z3

O código abaixo implementa um simulador completo em Python + `z3-solver` com `NOT`, `AND`, `OR`, `XOR` e `MUX` sobre a codificação *dual-rail* `(c1, c0)` [4]. Ele demonstra:
1. Leitura simbólica correta num banco de 4 registradores de 4 bits quando os 3 registradores não endereçados estão em `X`;
2. Perda de correlação (`X ^ X` dando `X-PESSIMISM`) na abstração ternária pura e sua resolução instantânea ao promover o fio para símbolo booleano `p`.

```python
from z3 import Bool, And, Or, Not, Solver, unsat


class TernaryVal:
    """
    Codificacao Dual-Rail Simbolica de {0, 1, X}:
    Cada fio e um par booleano (can_be_1, can_be_0):
      - '0' concreto : (False, True)
      - '1' concreto : (True,  False)
      - 'X' abstrato : (True,  True)   -> pode assumir 1 ou 0
      - Simbolo b    : (b, Not(b))     -> booleano simbolico exato
    """
    def __init__(self, can_1, can_0):
        self.c1 = can_1
        self.c0 = can_0

    @staticmethod
    def const0():
        return TernaryVal(False, True)

    @staticmethod
    def const1():
        return TernaryVal(True, False)

    @staticmethod
    def unknown_x():
        return TernaryVal(True, True)

    @staticmethod
    def symbolic_bool(name):
        b = Bool(name)
        return TernaryVal(b, Not(b))

    def __invert__(self):
        return TernaryVal(self.c0, self.c1)

    def __and__(self, other):
        # Pode ser 1 sse ambos puderem ser 1; pode ser 0 sse algum puder ser 0
        return TernaryVal(And(self.c1, other.c1), Or(self.c0, other.c0))

    def __or__(self, other):
        # Pode ser 1 sse algum puder ser 1; pode ser 0 sse ambos puderem ser 0
        return TernaryVal(Or(self.c1, other.c1), And(self.c0, other.c0))

    def __xor__(self, other):
        # Pode ser 1 sse (A=1 e B=0) ou (A=0 e B=1); pode ser 0 sse (A=1 e B=1) ou (A=0 e B=0)
        can_1 = Or(And(self.c1, other.c0), And(self.c0, other.c1))
        can_0 = Or(And(self.c1, other.c1), And(self.c0, other.c0))
        return TernaryVal(can_1, can_0)


def mux2(sel, d0, d1):
    """MUX(sel, d0, d1) = (~sel & d0) | (sel & d1)."""
    return ((~sel) & d0) | (sel & d1)


def mux4_word(addr_bits, words):
    """Seleciona uma palavra (lista de TernaryVal) entre 4 usando addr=[a1, a0]."""
    w01 = [mux2(addr_bits[0], words[0][i], words[1][i]) for i in range(len(words[0]))]
    w23 = [mux2(addr_bits[0], words[2][i], words[3][i]) for i in range(len(words[0]))]
    return [mux2(addr_bits[1], w01[i], w23[i]) for i in range(len(words[0]))]


def prove_word_equals(word_a, word_b, desc):
    """Prova via Z3 que word_a == word_b e nenhum bit contem ambiguidade X."""
    s = Solver()
    disagrees = [
        Or(And(a.c1, b.c0), And(a.c0, b.c1))
        for a, b in zip(word_a, word_b)
    ]
    s.add(Or(*disagrees))
    res = s.check()
    print(f"{desc}: {'PROVED (UNSAT)' if res == unsat else 'FAILED / X-PESSIMISM (SAT)'}")


if __name__ == "__main__":
    # 1. Banco de 4 registradores de 4 bits: queremos ler o registo 1 (addr = [1, 0])
    # Apenas reg1 tem simbolos; reg0, reg2 e reg3 sao completamente abstratos (X)!
    reg1 = [TernaryVal.symbolic_bool(f"r1_{i}") for i in range(4)]
    reg_x = [TernaryVal.unknown_x() for _ in range(4)]
    regs = [reg_x, reg1, reg_x, reg_x]

    addr = [TernaryVal.const1(), TernaryVal.const0()]  # bit0=1, bit1=0 -> indice 1
    out_word = mux4_word(addr, regs)
    prove_word_equals(out_word, reg1, "Caso 1 (Leitura reg1 com reg0, reg2, reg3 = X)")

    # 2. Perda de correlacao (X-pessimism) em X ^ X == 0
    x_val = TernaryVal.unknown_x()
    prove_word_equals([x_val ^ x_val], [TernaryVal.const0()], "Caso 2a (X ^ X == 0 com X puro)")

    # 3. Promover o fio para simbolo booleano p recupera a correlacao exata
    p_sym = TernaryVal.symbolic_bool("p")
    prove_word_equals([p_sym ^ p_sym], [TernaryVal.const0()], "Caso 2b (p ^ p == 0 com p simbolico)")
```

Note a elegância dessa construção: `Case 1` prova a leitura exata para todas as combinações de `reg1` e de todos os registradores abstraídos para `X`; `Case 2a` falha por *X-pessimism* porque `X` perdeu correlação consigo mesmo; e `Case 2b` prova `UNSAT` imediatamente ao promover `p` para símbolo booleano.

---

## 6. Armadilhas Comuns em Simulação Simbólica Ternária

1. **Confundir o `X` de Kleene com o `x` do Verilog RTL:** Em simulação padrão de Verilog, `if (x)` ou `case (x)` frequentemente assume o ramo `else`/`default` de forma *otimista*, podendo esconder bugs reais do silício. Na **álgebra ternária de Kleene**, `X` é uma sobreaproximação conservadora (*sound*): ele nunca esconde um bug real; no máximo produz um falso alarme por *X-pessimism*.
2. **Abstrair Sinais de Controle para `X`:** Colocar *clock enable*, *reset* ou bits de endereço em `X` propaga `X` pela árvore inteira de multiplexadores. A regra prática do STE é manter sinais de **controle** simbólicos ou fixos por caso e abstrair para `X` apenas **caminhos de dados** não selecionados [4].

---

## Laboratório (Semana 26 — Parte 1)

1. Executar o simulador *dual-rail* acima e ampliar o banco de registradores para 4 palavras de 8 bits com operação `XOR` condicional na saída [4].
2. Provar simbolicamente que, ao selecionar o endereço `[0, 1]`, a saída coincide com a palavra no registrador 2 mesmo com os 24 bits dos registradores 0, 1 e 3 em `X` [4].
3. Testar `mux2(TernaryVal.unknown_x(), TernaryVal.const1(), TernaryVal.const1())` e verificar por que ele sofre *X-pessimism*, implementando uma regra de normalização no `mux2` ou promovendo `sel` para símbolo booleano.

---

## Referências

* **[4]** John Harrison, *Formal Verification* (Notas de Cambridge — Simulação Simbólica, Álgebra Ternária `{0, 1, X}` e *Symbolic Trajectory Evaluation*).

---

## Navegação

* **Acima:** [Índice do Estágio 13](./README.md)
* **Anterior:** [01 — Equivalência Combinacional (CEC) e Construção *Miter*](./01-combinational-equivalence-and-miters.md)
* **Próximo:** [03 — Equivalência Sequencial (SEC) e Fronteiras de Ferramental](./03-sequential-equivalence-concepts.md)
