# 01 — Equivalência Combinacional (CEC) e Construção *Miter*

[Índice do Estágio 13](./README.md) | [Próximo: 02 — Simulação Simbólica e Abstração Ternária `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md)

---

Imagine que você projetou o circuito aritmético de um processador em uma descrição clara e fácil de auditar (vamos chamá-la de $P_0$). Antes de fabricar o chip em silício, uma ferramenta de **síntese lógica** reescreve automaticamente esse circuito em uma rede de portas eletrônicas muito diferente ($P_n$): ela agrupa termos, aplica leis algébricas, compartilha subexpressões e troca portas lentas por portas rápidas para reduzir área, atraso e consumo de energia [4].

Uma pergunta crítica surge imediatamente: **como ter certeza absoluta de que $P_n$ ainda calcula exatamente a mesma função que $P_0$?** Testar todos os casos na força bruta é impossível para circuitos reais: um multiplicador de 64 bits recebe dois números de 64 bits, ou seja, $k = 128$ fios de entrada, totalizando $2^{128} \approx 3{,}4 \times 10^{38}$ combinações possíveis — mesmo testando um trilhão de vetores por segundo, o universo acabaria antes do teste [4].

A **Equivalência Combinacional (*Combinational Equivalence Checking* — CEC)** resolve esse problema sem precisar escrever uma especificação funcional gigante do zero: basta comparar $P_n$ diretamente contra a versão original $P_0$ usando um truque estrutural elegante chamado **circuito *miter*** e um solucionador SAT/SMT [4]. O mesmo princípio reaparecerá, adaptado, quando validarmos otimizações de compiladores de software no Estágio 14 [15].

---

## Conceitos e Terminologia

### 1. Por que Comparar Duas Versões Dispensa Especificação Completa
* **Verificação Vertical (Implementação vs. Especificação):** Exige que um humano escreva em lógica formal *o que* o sistema inteiro deveria fazer (por exemplo, "a saída é o produto exato em complemento a 2 de todas as entradas, respeitando arredondamento e flags"). Escrever essa especificação para um chip ou compilador inteiro é caro e sujeito a erros.
* **Verificação Horizontal (Equivalência $P_0$ vs. $P_n$):** Em vez de formalizar o objetivo final do zero, tomamos uma versão legível de referência $P_0$ e provamos que a versão otimizada $P_n$ tem exatamente o mesmo comportamento de entrada/saída [4]. Se $P_0$ está correta e $P_n \Leftrightarrow P_0$, então $P_n$ herda toda a correção de $P_0$ automaticamente.

### 2. Circuitos Combinacionais e Funções Booleanas
* **Circuito Combinacional:** Circuito digital **sem memória** (sem *flip-flops* nem registradores guardando valores de ciclos passados). O valor nos fios de saída depende *exclusivamente* dos valores presentes nos fios de entrada $\vec{x} = (x_1, \dots, x_k) \in \{0, 1\}^k$ naquele instante [4].
* **Função Booleana Vetorial ($P_0$ e $P_n$):** Um circuito com $k$ fios de entrada e $m$ fios de saída calcula uma função $P_i : \{0, 1\}^k \to \{0, 1\}^m$, onde cada bit de saída $j \in \{1, \dots, m\}$ é uma função booleana escalar $f_j(\vec{x})$ (em $P_0$) ou $g_j(\vec{x})$ (em $P_n$) [4].
* **Tautologia de Equivalência ($P_n \Leftrightarrow P_0$):** Condição matemática que exige que, para *todo* vetor de bits $\vec{x} \in \{0, 1\}^k$ e *todo* fio de saída $j$, $f_j(\vec{x}) = g_j(\vec{x})$ [4].

### 3. Circuito *Miter*, UNSAT e Contraexemplo
* **Circuito *Miter* ($M(\vec{x})$):** Um circuito auxiliar construído ligando as **mesmas entradas** $\vec{x}$ em paralelo aos dois circuitos $P_0$ e $P_n$. Cada par correspondente de fios de saída $(f_j, g_j)$ passa por uma porta **`XOR`** ($\oplus$, que vale `1` se e só se os dois bits forem diferentes), e todas as saídas dessas portas `XOR` são reunidas numa única porta **`OR`** global [4].
* **Insatisfatibilidade (UNSAT) como Prova:** O *miter* produz saída `1` se e somente se existir pelo menos uma combinação de entrada $\vec{x}^*$ que faça $P_0$ e $P_n$ discordarem em pelo menos um bit de saída. Portanto, provar que os dois circuitos são equivalentes é **exatamente igual** a provar que a equação $M(\vec{x}) = 1$ não tem solução alguma (**UNSAT**) [4].
* **Contraexemplo Concreto:** Se um solucionador SAT/SMT responder **SAT** para $M(\vec{x}) = 1$, ele devolve os valores de `0` e `1` atribuídos a $\vec{x}^*$ que causam a divergência — um caso de teste concreto e reproduzível que expõe o bug imediatamente [4].

### 4. Estruturas de Aceleração para Circuitos Industriais
* **Codificação de Tseitin:** Algoritmo de tempo linear que converte qualquer circuito em Forma Normal Conjuntiva (CNF) sem explosão exponencial de cláusulas, criando uma variável booleana auxiliar para cada fio interno do circuito (vista no Estágio 1) [4, 25].
* **AIG (*And-Inverter Graph*):** Representação compacta de circuitos em forma de grafo acíclico dirigido onde **todos os nós são apenas portas `AND` de 2 entradas** e as arestas podem carregar uma bolinha de inversão (`NOT`). Como qualquer função booleana pode ser escrita só com `AND` e `NOT` (pela lei de De Morgan, $a \lor b = \neg(\neg a \land \neg b)$), o AIG normaliza o circuito inteiro para um único tipo de porta, facilitando compartilhamento estrutural e otimização.
* ***Fraiging* (*Functionally Reduced AIG*):** Técnica híbrida que acelera o *miter* em circuitos gigantes. Ela alterna: (1) simulação rápida de milhares de vetores aleatórios usando operações bit a bit de 64 bits da CPU para descobrir pares de fios internos $(u \in P_0,\; v \in P_n)$ que parecem ter o mesmo comportamento; e (2) mini-consultas SAT locais ($u \oplus v$) para provar que $u$ e $v$ são mesmo equivalentes, fundindo-os num único nó (*cutpoint*). Assim, o *miter* inteiro encolhe antes mesmo da consulta SAT final.

---

## 1. Formulação Matemática da Equivalência Combinacional

Sejam $P_0(\vec{x}) = (f_1(\vec{x}), \dots, f_m(\vec{x}))$ e $P_n(\vec{x}) = (g_1(\vec{x}), \dots, g_m(\vec{x}))$ dois circuitos combinacionais com $k$ entradas $\vec{x} \in \{0, 1\}^k$ e $m$ saídas. Queremos provar:

$$\forall \vec{x} \in \{0, 1\}^k, \quad \bigwedge_{j=1}^{m} \Big( f_j(\vec{x}) \Leftrightarrow g_j(\vec{x}) \Big)$$

> **Como ler em português:** "Para **toda** combinação possível $\vec{x}$ de `0`s e `1`s nas entradas, o 1.º bit de saída de $P_0$ é igual ao 1.º bit de saída de $P_n$, **E** o 2.º bit de $P_0$ é igual ao 2.º bit de $P_n$, **E** assim por diante até o $m$-ésimo bit."
> * **Exemplo concreto:** Num somador de 4 bits ($m = 5$ saídas: 4 bits de soma + 1 bit de *carry-out*), nenhum dos 5 fios de saída pode discordar para nenhuma das combinações de entrada.

Como um solucionador SAT procura **uma** atribuição que torne uma fórmula verdadeira (e não verifica diretamente "para todo $\vec{x}$"), invertemos a pergunta usando lógica clássica: uma afirmação vale para **todos** os casos se e somente se não existir **nenhum** contraexemplo que a torne falsa [4]. Negando a fórmula acima pelas leis de De Morgan — e lembrando que a negação de "iguais" ($\neg(a \Leftrightarrow b)$) é justamente a porta "diferentes" ($a \oplus b$, o `XOR`) — obtemos a fórmula do circuito *miter* $M(\vec{x})$:

$$M(\vec{x}) \triangleq \neg \left( \bigwedge_{j=1}^{m} \big(f_j(\vec{x}) \Leftrightarrow g_j(\vec{x})\big) \right) \equiv \bigvee_{j=1}^{m} \big(f_j(\vec{x}) \oplus g_j(\vec{x})\big)$$

> **Como ler em português:** "O *miter* $M(\vec{x})$ vale `1` se a saída 1 de $P_0$ for diferente da saída 1 de $P_n$, **OU** a saída 2 for diferente, **OU** ..., **OU** a saída $m$ for diferente. Se o solucionador provar que $M(\vec{x}) = 1$ é **UNSAT** (impossível), então $P_0$ e $P_n$ são 100% equivalentes."
> * **Exemplo concreto:** Se o bit 3 de $P_0$ der `1` e o bit 3 de $P_n$ der `0`, então $f_3 \oplus g_3 = 1 \oplus 0 = 1$, logo o `OR` global devolve $M(\vec{x}) = 1$ (SAT).

```mermaid
flowchart LR
    X["Entradas Primarias x = (x1, ..., xk)"] --> P0["Circuito de Referencia P0"]
    X --> Pn["Circuito Otimizado Pn"]
    P0 -->|"f1(x)"| XOR1["XOR 1"]
    Pn -->|"g1(x)"| XOR1
    P0 -->|"fm(x)"| XORm["XOR m"]
    Pn -->|"gm(x)"| XORm
    XOR1 --> OR["OR Global"]
    XORm --> OR
    OR -->|"M(x)"| SAT["Solucionador SAT / SMT"]
    SAT -->|"UNSAT"| OK["Prova: Pn <=> P0 para todo x"]
    SAT -->|"SAT (modelo x*)"| Bug["Contraexemplo x* onde P0(x*) != Pn(x*)"]
```

---

## 2. Exemplo Trabalhado Passo a Passo: Equivalência vs. Bug Sutil

Antes de ir para um somador de 8 bits, vamos construir um *miter* inteiramente à mão para duas entradas booleanas $(a, b) \in \{0, 1\}^2$ e uma saída ($m = 1$).

### Caso A: Duas Expressões Equivalentes (Lei de De Morgan)
Suponha que o circuito original é uma porta `NAND`:
$$P_0(a, b) = \neg (a \land b)$$
E o sintetizador a substituiu por portas inversoras na entrada seguidas de um `OR`:
$$P_n(a, b) = (\neg a) \lor (\neg b)$$

Construímos o *miter*:
$$M(a, b) = P_0(a, b) \oplus P_n(a, b) = \big(\neg(a \land b)\big) \oplus \big(\neg a \lor \neg b\big)$$

Avaliando cada linha possível da tabela-verdade:

| $a$ | $b$ | $P_0 = \neg(a \land b)$ | $P_n = \neg a \lor \neg b$ | $M(a, b) = P_0 \oplus P_n$ |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `1` | `1` | **`0`** |
| `0` | `1` | `1` | `1` | **`0`** |
| `1` | `0` | `1` | `1` | **`0`** |
| `1` | `1` | `0` | `0` | **`0`** |

Como a última coluna é sempre `0`, a restrição $M(a, b) = 1$ nunca pode ser satisfeita (**UNSAT**). Logo, $P_n \Leftrightarrow P_0$ está provada para todas as entradas.

### Caso B: Um Bug Sutil (Troca de `OR` por `AND`)
Agora suponha que um engenheiro (ou passe defeituoso) esqueceu de inverter o conectivo ao aplicar De Morgan e escreveu:
$$P_{\text{bug}}(a, b) = (\neg a) \land (\neg b)$$

Construímos o novo *miter* $M_{\text{bug}}(a, b) = P_0(a, b) \oplus P_{\text{bug}}(a, b)$:

| $a$ | $b$ | $P_0 = \neg(a \land b)$ | $P_{\text{bug}} = \neg a \land \neg b$ | $M_{\text{bug}}(a, b) = P_0 \oplus P_{\text{bug}}$ |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `0` | `1` | `1` | `0` |
| **`0`** | **`1`** | **`1`** | **`0`** | **`1` (SAT!)** |
| **`1`** | **`0`** | **`1`** | **`0`** | **`1` (SAT!)** |
| `1` | `1` | `0` | `0` | `0` |

Note que em $50\%$ dos testes aleatórios — justamente nos extremos `(0, 0)` e `(1, 1)` — o circuito bugado passa! Porém, ao pedir ao solucionador SAT que satisfaça $M_{\text{bug}}(a, b) = 1$, ele devolve imediatamente o **vetor contraexemplo** $(a = 0,\; b = 1)$, onde $P_0(0, 1) = 1$ mas $P_{\text{bug}}(0, 1) = 0$.

---

## 3. Como Escalar: Tseitin, AIG e *Fraiging*

Na indústria, um circuito tem dezenas de milhares de portas. Se convertêssemos $M(\vec{x})$ para CNF aplicando distributividade algébrica ($A \lor (B \land C) = (A \lor B) \land (A \lor C)$), a fórmula cresceria exponencialmente. Como vimos no Estágio 1, a **transformação de Tseitin** resolve isso em tamanho linear introduzindo uma variável fresca $w$ para cada fio interno [4, 25]:
* Para uma porta $w = \text{AND}(a, b)$, geram-se apenas 3 cláusulas curtas:
  $$(\neg w \lor a) \land (\neg w \lor b) \land (w \lor \neg a \lor \neg b)$$
* Para cada comparador $d_j = f_j \oplus g_j$ do *miter*, geram-se 4 cláusulas:
  $$(\neg d_j \lor \neg f_j \lor \neg g_j) \land (\neg d_j \lor f_j \lor g_j) \land (d_j \lor \neg f_j \lor g_j) \land (d_j \lor f_j \lor \neg g_j)$$
* E adiciona-se a cláusula unitária de diferença $(d_1 \lor d_2 \lor \dots \lor d_m)$.

### Por que AIG e *Fraiging* Aceleram a Prova
Mesmo com Tseitin linear, comparar dois circuitos muito grandes apenas nas saídas finais pode deixar o solucionador SAT perdido em caminhos longos. O algoritmo de ***fraiging*** (*Functionally Reduced AIG*) divide para conquistar:
1. Converte $P_0$ e $P_n$ para um grafo unificado **AIG** (só portas `AND` e arestas invertidas).
2. Executa milhares de simulações rápidas em palavras de 64 bits da CPU para descobrir nós internos $(u \in P_0,\; v \in P_n)$ cujas assinaturas de 64 bits coincidem sempre.
3. Roda mini-consultas SAT incrementais para $u \oplus v$. Quando dá `UNSAT`, $u$ e $v$ são fundidos num mesmo nó interno (*cutpoint*), simplificando radicalmente o restante do *miter* acima deles.

---

## 4. Exemplo Prático em Python + Z3: Somador *Ripple-Carry* vs. *Carry-Lookahead*

Abaixo está um programa Python completo e executável com `z3-solver` comparando duas arquiteturas clássicas de somador de $n$ bits:
* **$P_0$ (*Ripple-Carry Adder*):** Calcula cada bit de soma $s_i = a_i \oplus b_i \oplus c_i$ e passa o *carry* sequencialmente para o bit seguinte — simples e compacto, mas lento em hardware porque o bit 7 precisa esperar o *carry* atravessar os bits $0 \to 1 \to \dots \to 6$.
* **$P_n$ (*Carry-Lookahead Adder*):** Calcula todos os *carries* em paralelo usando sinais locais *Generate* ($G_i = a_i \land b_i$, "este bit gera um *carry* sozinho") e *Propagate* ($P_i = a_i \oplus b_i$, "este bit repassa um *carry* anterior") — muito mais rápido em silício, porém com lógica booleana bem mais emaranhada.

```python
from z3 import Bool, Bools, And, Or, Xor, Solver, unsat, sat


def ripple_carry_adder(a_bits, b_bits, cin):
    """P0: Somador Ripple-Carry de N bits (referencia sequencial simples)."""
    n = len(a_bits)
    s_bits = []
    c = cin
    for i in range(n):
        p_i = Xor(a_bits[i], b_bits[i])
        g_i = And(a_bits[i], b_bits[i])
        s_i = Xor(p_i, c)
        c_next = Or(g_i, And(c, p_i))
        s_bits.append(s_i)
        c = c_next
    return s_bits, c


def carry_lookahead_adder(a_bits, b_bits, cin, inject_bug=False):
    """Pn: Somador Carry-Lookahead de N bits (calculo paralelo de carries)."""
    n = len(a_bits)
    g = [And(a_bits[i], b_bits[i]) for i in range(n)]
    p = [Xor(a_bits[i], b_bits[i]) for i in range(n)]

    carries = [cin]
    for i in range(n):
        # c_{i+1} = g_i OR (p_i AND g_{i-1}) OR ... OR (p_i AND ... AND p_0 AND cin)
        terms = [g[i]]
        prefix_p = p[i]
        for j in range(i - 1, -1, -1):
            terms.append(And(prefix_p, g[j]))
            prefix_p = And(prefix_p, p[j])
        terms.append(And(prefix_p, cin))
        c_next = Or(*terms)
        if inject_bug and i == 4:
            # Defeito sutil: troca a combinacao correta por And no carry do bit 4
            c_next = And(g[i], prefix_p)
        carries.append(c_next)

    s_bits = [Xor(p[i], carries[i]) for i in range(n)]
    return s_bits, carries[n]


def build_miter_and_check(n=8, inject_bug=False):
    a = Bools(" ".join(f"a{i}" for i in range(n)))
    b = Bools(" ".join(f"b{i}" for i in range(n)))
    cin = Bool("cin")

    s0, cout0 = ripple_carry_adder(a, b, cin)
    sn, coutn = carry_lookahead_adder(a, b, cin, inject_bug=inject_bug)

    # Miter M(x) = OR_{i=0..n-1} (s0[i] XOR sn[i]) OR (cout0 XOR coutn)
    diffs = [Xor(s0[i], sn[i]) for i in range(n)] + [Xor(cout0, coutn)]
    miter = Or(*diffs)

    solver = Solver()
    solver.add(miter)

    res = solver.check()
    if res == unsat:
        print(f"[UNSAT] Equivalencia provada ({n} bits): Pn <=> P0 para todas as 2^{2*n+1} entradas.")
    elif res == sat:
        m = solver.model()
        a_val = sum((1 << i) for i in range(n) if bool(m.evaluate(a[i], model_completion=True)))
        b_val = sum((1 << i) for i in range(n) if bool(m.evaluate(b[i], model_completion=True)))
        cin_val = 1 if bool(m.evaluate(cin, model_completion=True)) else 0
        soma_p0 = a_val + b_val + cin_val
        sn_val = sum((1 << i) for i in range(n) if bool(m.evaluate(sn[i], model_completion=True)))
        coutn_val = 1 if bool(m.evaluate(coutn, model_completion=True)) else 0
        soma_pn = sn_val + (coutn_val << n)
        print(
            f"[SAT] Divergencia detectada! Contraexemplo: a={a_val}, b={b_val}, cin={cin_val} "
            f"| P0={soma_p0} vs Pn={soma_pn}"
        )


if __name__ == "__main__":
    build_miter_and_check(n=8, inject_bug=False)
    build_miter_and_check(n=8, inject_bug=True)
```

Ao executar `python3 miter_adders.py`:
* Sem defeito (`inject_bug=False`), o Z3 verifica em poucos milissegundos que o *miter* é `unsat`, provando $P_n \Leftrightarrow P_0$ para todas as $2^{17} = 131.072$ combinações possíveis (e escala tranquilamente para 16 ou 32 bits).
* Com o defeito no bit 4 (`inject_bug=True`), o Z3 devolve `sat` e imprime imediatamente um triplo concreto `(a, b, cin)` junto com os dois resultados divergentes `P0` vs. `Pn`.

---

## 5. Armadilhas Comuns em CEC

1. **Mapeamento Incorreto de Pinos (*Pin Mapping*):** Se os nomes, ordens de bits (LSB vs. MSB) ou polaridades (ativo-alto vs. ativo-baixo) das entradas ou saídas diferirem entre $P_0$ e $P_n$, o *miter* acusará falsos contraexemplos ou — pior ainda — uma inversão dupla nos argumentos pode esconder um erro real.
2. **Entradas *Don't Care* Externas Não Restringidas:** Otimizações de síntese frequentemente assumem restrições do ambiente (por exemplo, um seletor `one-hot` em que apenas um bit entre quatro vale `1` por vez). Sem adicionar explicitamente essa premissa ao *miter* (`solver.add(env_assumption)`), o solucionador SAT encontrará um contraexemplo matematicamente válido para o *miter*, mas fisicamente impossível no sistema real.
3. **Multiplicadores Grandes Sem *Cutpoints*:** Somadores e lógica de controle são resolvidos em milissegundos por SAT + Tseitin. Já multiplicadores de 64 bits inteiros com arquiteturas distintas (ex.: Wallace Tree vs. Booth) sem *fraiging* ou decomposição hierárquica causam explosão no CDCL puro — exigindo métodos algébricos de polinômios sobre $\mathbb{Z}_{2^n}$ (bases de Gröbner) ou verificação módulo a módulo.

---

## Laboratório (Semana 25)

Seguindo o roteiro da Semana 25 do cronograma [4]:
1. **Construtor de *Miter*:** Executar e estender o script Python + `z3-solver` acima para aceitar expressões booleanas arbitrárias ou exportar o *miter* em formato DIMACS CNF (via Tseitin) para o solucionador **CaDiCaL** [4, 25].
2. **Prova e Contraexemplo:** Confirmar a prova `UNSAT` para o somador *carry-lookahead* correto ($P_n \Leftrightarrow P_0$) e introduzir um defeito sutil diferente (por exemplo, trocar um `Xor` por `Or` na geração de $p_i$, ou omitir `cin` no último termo), registrando o contraexemplo encontrado pelo SAT [4].
3. **Experimento de Escala:** Medir o tempo de execução para $n = 8, 16, 32, 64$ bits comparando a modelagem bit a bit (`Bool`) com a teoria de vetores de bits (`BitVec(n)`) no Z3.

---

## Referências

* **[4]** John Harrison, *Formal Verification* (Notas de Cambridge — Equivalência Combinacional, Construção *Miter* e Simulação Simbólica).
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis* (Transformação de Tseitin e Solucionadores SAT/SMT).

---

## Navegação

* **Acima:** [Índice do Estágio 13](./README.md)
* **Próximo:** [02 — Simulação Simbólica e Abstração Ternária `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md)
