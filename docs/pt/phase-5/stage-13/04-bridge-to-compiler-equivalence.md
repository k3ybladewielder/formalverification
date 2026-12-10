# 04 — Ponte para Software: De Igualdade Booleana a Refinamento

[Índice do Estágio 13](./README.md) | [Anterior: 03 — Equivalência Sequencial (SEC) e Fronteiras de Ferramental](./03-sequential-equivalence-concepts.md) | [Próximo Estágio: Estágio 14 — *Translation Validation* e Compiladores Verificados →](../stage-14/README.md)

---

Ao passar da verificação de circuitos digitais em hardware (CEC/SEC) para a verificação de otimizações em compiladores de software (como GCC, Clang/LLVM ou `rustc`), surge uma tentação natural: *"se eu compilar um programa $P_{\text{src}}$ para uma versão otimizada $P_{\text{tgt}}$, basta provar com um miter que $P_{\text{tgt}} \Leftrightarrow P_{\text{src}}$ para todas as entradas, certo?"* [4, 15].

**Não!** Se um verificador exigir igualdade booleana simétrica ($P_{\text{tgt}} \Leftrightarrow P_{\text{src}}$) sobre código C ou LLVM IR compilado com `-O2`, quase todas as otimizações legítimas de um compilador moderno serão falsamente rejeitadas como bugs [15, 16]! Este módulo explica do zero por que isso acontece — usando passo a passo os exemplos de `x * 2` virando `x << 1` e `(x + 1) > x` virando `1` — e constrói a noção matemática correta para software: o **refinamento semântico assimétrico ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)** [15, 16].

---

## Conceitos e Terminologia

### 1. Otimizações de Compiladores e Comportamento Observável
* ***Peephole Optimization*:** Otimização local em que o compilador examina uma pequena janela de instruções consecutivas na representação intermediária (IR) e as troca por uma sequência mais curta ou rápida — por exemplo, trocar `x * 2` por `x << 1` (*strength reduction*), simplificar `x - x` para `0`, ou eliminar código inalcançável [15, 16].
* **Representação Intermediária (IR / SSA):** Linguagem interna do compilador situada entre o código-fonte (C, Rust) e o assembly da máquina. Em formato **SSA (*Static Single Assignment*)**, cada variável virtual é definida em apenas um lugar, simplificando análises algébricas.
* **Comportamento Observável (*Observable Behavior*):** Ao contrário de circuitos com pinos físicos fixos, dois programas não precisam executar o mesmo número de instruções nem guardar os mesmos valores intermediários na pilha; precisam concordar apenas no que é visível externamente: valor de retorno, memória observável final, chamadas externas / I/O, acessos `volatile` e terminação vs. divergência [15].

### 2. Comportamento Indefinido (UB), Não-Determinismo e Refinamento
* **Comportamento Indefinido (*Undefined Behavior* — UB):** Situação em que o padrão da linguagem (C/C++ ou LLVM IR) **não impõe nenhuma regra** ao resultado — por exemplo, divisão por zero, acesso fora de limites ou *signed integer overflow* (estouro de inteiro com sinal) [15, 16]. Quando o programa fonte dispara UB, o compilador tem licença total para assumir que esse caso nunca ocorre e gerar qualquer comportamento [15, 16].
* **Não-Determinismo:** Situação em que o programa fonte permite **mais de um** comportamento válido (por exemplo, leitura de variável não inicializada marcada como `undef`, ou ponteiros retornados por `malloc`) [15, 16].
* **Refinamento Semântico ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$):** Relação **assimétrica** que exige que todo comportamento observável possível do programa alvo $P_{\text{tgt}}$ também seja permitido pelo programa fonte $P_{\text{src}}$ [15, 16]. O alvo pode **reduzir** escolhas não-determinísticas e pode **concretizar** casos de UB da fonte, mas **nunca** pode inventar um resultado impossível nem introduzir UB novo [15, 16].

---

## 1. Por que `x * 2` $\rightsquigarrow$ `x << 1` NÃO É Igualdade Booleana Simples

Todo programador aprende que multiplicar um inteiro por 2 equivale em binário a deslocar todos os bits 1 casa para a esquerda (`x << 1`). Então por que verificar essa substituição em C exige muito mais cuidado do que montar um *miter* booleano de 32 bits?

Considere as duas funções em C (padrão ISO C99/C11) com `int` de 32 bits com sinal (`INT_MIN = -2147483648`, `INT_MAX = 2147483647`):

```c
int dobra_mul(int x) {
    return x * 2;
}

int dobra_shift(int x) {
    return x << 1;
}
```

Analise o que acontece em **quatro** faixas distintas da entrada `x`:

| Faixa de `x` (32 bits com sinal) | Exemplo | `x * 2` em C | `x << 1` em C99/C11 | Igualdade Booleana (`BitVec`) vs. C Real |
| :--- | :--- | :--- | :--- | :--- |
| **Positivos seguros** ($0 \le x \le 2^{30}-1$) | `x = 5` | `10` (Definido) | `10` (Definido) | Idênticos em bits e em C |
| ***Overflow* positivo** ($x \ge 2^{30}$) | `x = INT_MAX` | **UB** (*signed overflow*) | **UB** (*signed overflow*) | Em `BitVec(32)` ambos dão `-2`, mas em C o compilador pode otimizar assumindo que nunca ocorre! |
| **Negativos seguros** ($-2^{30} \le x < 0$) | **`x = -3`** | **`-6` (100% Definido!)** | **UB em C99/C11!** (*shift* esquerdo de negativo!) | **Armadilha!** Em `BitVec(32)` ambos dão `-6`, mas na semântica de C99/C11 `(-3) << 1` introduz UB ilegal! |
| ***Overflow* negativo** ($x < -2^{30}$) | `x = INT_MIN` | **UB** | **UB** | Em `BitVec(32)` ambos dão `0`, mas em C são UB |

Viu o contraste duplo?
1. Na **direção do nível C**, trocar `x * 2` por `x << 1` sem checar o sinal introduziria UB para `x = -3` (onde `x * 2` era perfeitamente definido)!
2. Na **direção do LLVM IR**, onde o deslocamento sobre complemento a 2 é definido em bits, o compilador usa a flag **`nsw`** (*no signed wrap*). Se a fonte tem `mul nsw i32 %x, 2` e o alvo tem `shl i32 %x, 1` (sem `nsw`), o alvo é mais definido no caso de *overflow* e **refina** a fonte; mas se a fonte era `mul i32 %x, 2` (modular, sem `nsw`) e o alvo colocou `shl nsw i32 %x, 1`, o alvo introduziu erro diferido onde não havia!

### Segundo Exemplo Clássico: `(x + 1) > x` $\rightsquigarrow$ `1`
Considere agora outro caso clássico de `-O2` [15, 16]:

```c
// Programa fonte P_src
int maior_que_si(int x) {
    return (x + 1) > x;
}

// Programa transformado P_tgt pelo Clang/GCC -O2
int maior_que_si_opt(int x) {
    return 1;
}
```

Se testarmos **igualdade booleana estrita** ($P_{\text{tgt}} \Leftrightarrow P_{\text{src}}$) como num *miter* de hardware [4]:
* Para $x = \text{INT\_MAX}$ (`0x7fffffff`): na aritmética modular de complemento a 2, `INT_MAX + 1` vira `INT_MIN` (`0x80000000`). Então `(x + 1) > x` dá **`0` (`false`)**, enquanto $P_{\text{tgt}}$ retorna **`1` (`true`)**!
* O *miter* acusaria contraexemplo $x = \text{INT\_MAX}$ e rejeitaria uma das otimizações mais básicas do GCC/Clang!

Por que `return 1` está certo? Porque para $x = \text{INT\_MAX}$, `x + 1` em `int` sofre **signed overflow (UB)** — e quando $P_{\text{src}}$ dispara UB, o compilador pode retornar `1` [15, 16]. E por que a transformação inversa (`return 1` $\rightsquigarrow$ `return (x + 1) > x`) é **ILEGAL**? Porque `return 1` era bem definido para `x = INT_MAX`, e a volta introduziria UB novo!

**Lição central:** Equivalência em hardware é **simétrica** ($P_n \Leftrightarrow P_0$); equivalência em compiladores é **assimétrica** — uma relação de **refinamento** [15, 16]:

$$P_{\text{tgt}} \sqsubseteq P_{\text{src}}$$

---

## 2. Formalizando o Refinamento Semântico ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)

Denote por $\llbracket P \rrbracket(\sigma)$ o conjunto de comportamentos observáveis possíveis do programa $P$ a partir do estado inicial $\sigma$, incluindo um elemento especial $\text{UB}$ que representa *"o programa disparou Comportamento Indefinido, logo qualquer resultado é admitido"* [15, 16]:

$$P_{\text{tgt}} \sqsubseteq P_{\text{src}} \iff \forall \sigma: \quad \text{UB} \in \llbracket P_{\text{src}} \rrbracket(\sigma) \;\lor\; \Big( \text{UB} \notin \llbracket P_{\text{tgt}} \rrbracket(\sigma) \;\land\; \llbracket P_{\text{tgt}} \rrbracket(\sigma) \subseteq \llbracket P_{\text{src}} \rrbracket(\sigma) \Big)$$

> **Como ler em português:** "O programa otimizado $P_{\text{tgt}}$ refina o programa fonte $P_{\text{src}}$ se e somente se, para **toda** entrada possível $\sigma$: **OU** o programa fonte $P_{\text{src}}$ já disparava UB (caso em que o compilador pode fazer qualquer coisa), **OU** o alvo $P_{\text{tgt}}$ **não** dispara UB e todo resultado possível de $P_{\text{tgt}}$ está contido nos resultados permitidos por $P_{\text{src}}$."
> * **Exemplo concreto:** Para $\sigma = (x = 10)$ em `(x + 1) > x`, $P_{\text{src}}$ não tem UB e retorna $\{1\}$, logo $P_{\text{tgt}}$ precisa retornar $\{1\}$ sem UB. Para $\sigma = (x = \text{INT\_MAX})$, $\text{UB} \in \llbracket P_{\text{src}} \rrbracket(\sigma)$, tornando a fórmula verdadeira mesmo com $P_{\text{tgt}}$ retornando $\{1\}$.

| Situação de $P_{\text{src}}(\sigma)$ | O que $P_{\text{tgt}}(\sigma)$ pode fazer para manter $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Exemplo |
| :--- | :--- | :--- |
| **1. $P_{\text{src}}$ dispara UB** | **Qualquer coisa:** retornar constante, abortar ou manter UB | `(INT_MAX + 1) > INT_MAX` $\rightsquigarrow$ `1` |
| **2. $P_{\text{src}}$ é bem definido e não-determinístico** | Livre de UB e devolver um **subconjunto não-vazio** | `add i32 undef, 0` ($\mathbb{Z}_{2^{32}}$) $\rightsquigarrow$ `0` |
| **3. $P_{\text{src}}$ é bem definido e determinístico** ($v, M$) | Livre de UB, retornar **exatamente** $v$ e mesma memória $M$ | `x * 2` (para $x = 5$) $\rightsquigarrow$ `10` |

```mermaid
flowchart TD
    In["Estado de Entrada Sigma"] --> CheckSrc{"P_src(Sigma) dispara UB?"}
    CheckSrc -->|"Sim"| ValidUB["Refinamento Satisfeito: P_tgt pode assumir qualquer valor"]
    CheckSrc -->|"Nao (Bem Definido)"| CheckTgtUB{"P_tgt(Sigma) introduziu UB novo?"}
    CheckTgtUB -->|"Sim"| FailUB["MISCOMPILATION: P_tgt introduziu UB ilegal!"]
    CheckTgtUB -->|"Nao"| CheckVal{"Resultados / Memoria de P_tgt subset P_src?"}
    CheckVal -->|"Sim"| ValidEq["Refinamento Satisfeito: Ptgt <= Psrc"]
    CheckVal -->|"Nao"| FailVal["MISCOMPILATION: Divergencia de valor ou memoria!"]
```

---

## 3. Demonstração Executável em Python + Z3: Igualdade Simétrica vs. Refinamento

Para enxergar na prática por que um *miter* simétrico de hardware rejeita otimizações reais de compiladores, o script abaixo compara `(x + 1) > x` vs. `1` (em 32 bits com sinal) sob **dois** critérios no Z3:
1. **Critério Simétrico (*Miter* de Hardware):** exige `src_res == tgt_res` sempre $\to$ falha com `x = 2147483647` (`INT_MAX`)!
2. **Critério Assimétrico (Refinamento com UB):** exige `Implies(Not(src_ub), And(Not(tgt_ub), src_res == tgt_res))` $\to$ prova `UNSAT` (válido!), e ainda rejeita a transformação inversa (`1` $\rightsquigarrow$ `(x + 1) > x`)!

```python
from z3 import BitVec, BitVecVal, BoolVal, And, Not, Implies, If, Solver, unsat, sat

def check_compiler_equiv():
    x = BitVec("x", 32)
    INT_MAX = BitVecVal(0x7FFFFFFF, 32)
    one = BitVecVal(1, 32)

    # P_src: (x + 1) > x em C (signed overflow quando x == INT_MAX -> UB!)
    src_ub = (x == INT_MAX)
    src_res = If(x + one > x, BitVecVal(1, 32), BitVecVal(0, 32))

    # P_tgt: return 1 (nunca tem UB)
    tgt_ub = BoolVal(False)
    tgt_res = one

    # 1. Miter Simetrico (Hardware): falha em INT_MAX!
    s_sym = Solver()
    s_sym.add(src_res != tgt_res)
    res_sym = s_sym.check()
    print("1. Miter Simetrico ((x+1)>x == 1):", res_sym, "| CEX:", s_sym.model() if res_sym == sat else "-")

    # 2. Refinamento (P_tgt <= P_src): valido!
    s_ref = Solver()
    refinement_ok = Implies(Not(src_ub), And(Not(tgt_ub), src_res == tgt_res))
    s_ref.add(Not(refinement_ok))
    print("2. Refinamento (1 <= (x+1)>x):", "UNSAT (Otimizacao Valida!)" if s_ref.check() == unsat else "SAT")

    # 3. Inverso (introduzir (x+1)>x onde antes era return 1): ILEGAL!
    s_inv = Solver()
    inverse_ok = Implies(Not(tgt_ub), And(Not(src_ub), tgt_res == src_res))
    s_inv.add(Not(inverse_ok))
    res_inv = s_inv.check()
    print("3. Inverso ((x+1)>x <= 1):", res_inv, "| CEX:", s_inv.model() if res_inv == sat else "-")

if __name__ == "__main__":
    check_compiler_equiv()
```

Execute e observe a assimetria exata: a direção `(x + 1) > x` $\rightsquigarrow$ `1` devolve `UNSAT` (aceita), enquanto a direção contrária devolve `SAT` com `x = 2147483647` (rejeitada por introduzir UB!).

> **Experimento Extra com `x * 2` vs. `x << 1`:** Se você repetir esse mesmo script trocando `src_ub` pela condição de *overflow* de `x * 2` (`Or(x > 0x3fffffff, x < -0x40000000)`) e `tgt_ub` pela regra de C99 para `x << 1` (`Or(x < 0, x > 0x3fffffff)`), o Z3 devolverá imediatamente **`SAT` com contraexemplo `x = -1`** (`tgt_ub = True`, `src_ub = False`) — provando que `x << 1` em C99 não refina `x * 2` para negativos!
>
> **E no caso oposto (`x << 1` como fonte e `x * 2` como alvo)?** Aí para `x = -1`, `src_ub` já é verdadeiro em C99, logo o alvo tem permissão para retornar `-2`. Como para todos os não-negativos sem *overflow* ambos dão o mesmo resultado, `x * 2` refina `x << 1`, mas `x << 1` **não** refina `x * 2`! Esse par resume perfeitamente o significado de "relação assimétrica".

### Terceiro Caso: Eliminação de Verificação de Ponteiro Nulo Após Desreferência
Outro efeito famoso de UB em C ocorre quando o programador escreve:
```c
int usa_ponteiro(int *p) {
    int v = *p;              // Linha 1: se p == NULL, isto ja dispara UB!
    if (p == NULL) return 0; // Linha 2: verificacao tarde demais!
    return v;
}
```
Um compilador moderno remove toda a Linha 2 (`if (p == NULL) return 0;`). Por quê? Porque se `p == NULL`, a Linha 1 já disparou **UB** ($\text{UB} \in \llbracket P_{\text{src}} \rrbracket(\text{NULL})$), logo o compilador não tem obrigação nenhuma para `p == NULL` — e para `p != NULL`, a Linha 2 nunca era executada! Esse comportamento só pode ser validado sob **refinamento semântico assimétrico** [15, 16].

---

## 4. Quadro Comparativo: Hardware vs. Software

| Dimensão | Hardware (CEC / STE / SEC) [4] | Compiladores (CompCert / Alive2) [15, 16] |
| :--- | :--- | :--- |
| **Relação Matemática** | Simétrica ($P_n \Leftrightarrow P_0$) ou Bissimulação ($R$) | Assimétrica — **Refinamento** ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) |
| **Domínio de Valores** | Bits $\{0, 1\}$ e abstração ternária $\{0, 1, X\}$ | Inteiros (`BitVec`), ponteiros, memória, `undef`, `poison`, UB |
| **Papel da Indeterminação** | `X` sobreaproxima sinais físicos ignorados (monótono) | `undef` / `poison` / UB modelam permissões de otimização |
| **Estado e Memória** | Combinacional ou *flip-flops* síncronos finitos | Pilha, *heap* dinâmico, *aliasing* de ponteiros |
| **Ciclos / Fluxo** | Desenrolamento por ciclos de relógio | Desenrolamento limitado (*bounded* no Alive2) ou simulação (CompCert) |
| **Oráculo Automático** | *Miter* $\to$ SAT / AIG *fraiging* | Fórmula de refinamento $\to$ SMT (Z3) em `alive-tv` |

---

## 5. Armadilhas na Transição de Hardware para Software

1. **Modelar Inteiros de C Apenas como `BitVec(32)` Sem UB:** Ignorar UB faz com que otimizações válidas (`(x + 1) > x` $\rightsquigarrow$ `1`) pareçam bugs e esconde *miscompilations* perigosas em que o compilador move uma divisão ou acesso a ponteiro para fora de um `if` [15, 16].
2. **Tratar `undef` e `poison` como o `X` de Kleene:** Em hardware, `X` é sempre conservador e monótono. No LLVM IR, `undef` e `poison` possuem regras específicas de não-determinismo e propagação adiadas até pontos observáveis — erros nessa distinção estão no centro do **Estágio 14** [15, 16].
3. **Esquecer Memória, *Aliasing* e Chamadas Externas:** Diferente de fios fixos em um chip, funções em C recebem ponteiros `int *p, int *q` que podem apontar para o mesmo endereço (*aliasing*). Uma otimização que reordena `*p = 1; return *q;` só é válida se provar que `p` e `q` nunca se sobrepõem (ou sob restrições `restrict`) — exatamente o que modelos de memória em CompCert e Alive2 verificam [15].

---

## Entregável de Fecho do Estágio 13 (Semana 26)

Para concluir o Estágio 13 antes de entrar no CompCert e no Alive2 [4, 15]:
1. Redigir uma **nota técnica comparativa** (1–2 páginas) contrastando:
   * Um exemplo combinacional verificado por *miter* simétrico ($P_n \Leftrightarrow P_0$), explicando o papel de `UNSAT` [4];
   * Um exemplo com abstração ternária `{0, 1, X}` ilustrando monotonicidade e *X-pessimism* [4];
   * Um exemplo de software (`x * 2` $\rightsquigarrow$ `x << 1` ou `(x + 1) > x` $\rightsquigarrow$ `1`) demonstrando por que o refinamento $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ é assimétrico e exige modelar UB explicitamente [15, 16].
   * Uma tabela resumindo quando uma otimização é aceita vs. rejeitada na fórmula $\text{UB} \in \llbracket P_{\text{src}} \rrbracket(\sigma) \lor (\dots)$ [15, 16].

---

## Referências

* **[4]** John Harrison, *Formal Verification* (Notas de Cambridge — CEC, Simulação Simbólica e Equivalência Sequencial).
* **[15]** Nuno P. Lopes et al., *Alive2: Bounded Translation Validation for LLVM* (Modelo de refinamento $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$).
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides* (UB, `undef`, `poison` e *miscompilations*).

---

## Navegação

* **Acima:** [Índice do Estágio 13](./README.md)
* **Anterior:** [03 — Equivalência Sequencial (SEC) e Fronteiras de Ferramental](./03-sequential-equivalence-concepts.md)
* **Próximo Estágio:** [Estágio 14: *Translation Validation* e Compiladores Verificados (Alive2 e CompCert) →](../stage-14/README.md)
