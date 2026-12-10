# 03 — Padrão SMT-LIB, Z3, cvc5 e Bitwuzla na Prática

[Índice do Estágio](./README.md) | [Anterior: 02 — Arquitetura DPLL(T) e Teorias SMT Fundamentais](./02-dpll-t-and-smt-theories.md) | [Próximo: 04 — Instanciação de Quantificadores e Fragilidade de Escala](./04-quantifier-instantiation-and-stability.md)

---

Em 2006, Joshua Bloch revelou um bug famoso que sobreviveu por **nove anos** na biblioteca padrão do Java (`java.util.Arrays.binarySearch`) e em quase todo livro-texto de C: a linha que calculava o meio do intervalo como `int mid = (lo + hi) / 2;`. Em testes unitários comuns (com vetores de 10 ou 10.000 elementos), `lo + hi` nunca falha. Mas se o vetor tiver mais de $2^{30}$ elementos e `lo + hi` ultrapassar $2^{31} - 1$, a soma sofre **overflow com sinal** e vira negativa — causando índice negativo em tempo de execução!

Testar manualmente $2^{64}$ pares `(lo, hi)` é impossível. Porém, escrevendo 10 linhas em **SMT-LIB v2** (ou Python com **Z3/cvc5**), um solucionador SMT inspeciona simbolicamente **todos os $2^{64}$ casos de uma só vez** e cospe um contraexemplo concreto em menos de 10 milissegundos [1, 5].

---

## Conceitos Fundamentais e Terminologia

* **SMT-LIB v2 (`.smt2`):** Linguagem textual padrão mundial para conversar com qualquer solucionador SMT. Usa sintaxe pré-fixada em parênteses (S-expressões, estilo Lisp): em vez de `x + y <= 10`, escrevemos `(<= (+ x y) 10)`.
* **Comandos Principais do SMT-LIB:**
  * `(set-logic <L>)`: informa quais teorias serão usadas.
  * `(declare-const x Int)` / `(declare-fun f (Int) Int)`: declara constantes ou funções.
  * `(define-fun nome (...) Tipo corpo)`: cria um atalho (macro) reutilizável.
  * `(assert <expr>)`: adiciona uma restrição ao contexto atual.
  * `(check-sat)`: pergunta se existe atribuição satisfazendo todas as asserções (`sat`, `unsat` ou `unknown`).
  * `(get-model)` / `(get-unsat-core)`: extrai o contraexemplo (quando `sat`) ou o conjunto mínimo de restrições conflitantes (quando `unsat`).
  * `(push)` / `(pop)`: cria e desfaz marcos incrementais para testar variações sem perder o estado já aprendido.
* **Lógicas `QF_*` (*Quantifier-Free*):** Prefixar com `QF_` garante ao solucionador que **não há quantificadores** (`forall`/`exists`), mantendo a busca decidível:
  * `QF_LIA`: inteiros matemáticos lineares ($\mathbb{Z}$).
  * `QF_BV`: vetores de bits de largura fixa (*bit-vectors*).
  * `QF_ALIA` / `QF_ABV`: *arrays* combinados com inteiros ou com *bit-vectors*.
* **Z3 (Microsoft Research):** Solucionador SMT de uso geral e *backend* padrão do Dafny, Alive2, Rosette e diversos verificadores industriais; possui API Python madura (`z3-solver`) [5].
* **cvc5:** Sucessor do CVC4 (Stanford / UIowa), fortemente modular, referência em *strings*, quantificadores, certificados de prova e síntese SyGuS [5, 7].
* **Bitwuzla:** Motor altamente especializado em *bit-vectors* (`BV`), *arrays* (`ABV`) e ponto flutuante (`FP`), líder recorrente nessas categorias na competição **SMT-COMP** [5].
* **Contraexemplo (`get-model`) vs. Núcleo Insatisfatível (`get-unsat-core`):** Como verificamos propriedades negando-as, `sat` indica **bug encontrado** (e `get-model` dá o caso de teste exato!), enquanto `unsat` indica **propriedade provada** (e `get-unsat-core` ajuda a confirmar que não há contradição escondida nas hipóteses).

---

## 1. A Regra de Ouro da Verificação via SMT

Para provar que uma pré-condição $P$ garante sempre uma pós-condição $Q$, nunca perguntamos se $P \rightarrow Q$ é satisfatível (pois isso daria `sat` mesmo se $P \rightarrow Q$ falhasse para outras entradas!). Verificamos se a **negação** da implicação é impossível:

$$\text{Válido}(P \rightarrow Q) \;\iff\; \text{UNSAT}(P \land \neg Q)$$

* **Como ler em português:** A regra "$P$ sempre implica $Q$" é válida para todas as entradas se e somente se não existe nenhuma entrada (`UNSAT`) onde $P$ seja verdadeiro e $Q$ seja falso ao mesmo tempo.
* **Exemplo concreto:** Queremos provar que "se $x \ge 5$, então $x > 0$". Enviamos `x >= 5` **e** `NOT (x > 0)` (isto é, `x <= 0`). Não existe nenhum número $\ge 5$ e $\le 0$ $\implies$ `unsat` $\implies$ regra provada!

```mermaid
flowchart LR
    SPEC["Propriedade P -> Q"] -->|"Negar: assert P AND (NOT Q)"| SMT2["Script SMT-LIB (.smt2) / Python API"]
    SMT2 --> Z3["Z3"]
    SMT2 --> CVC5["cvc5"]
    SMT2 --> BW["Bitwuzla (BV / ABV / FP)"]
    Z3 & CVC5 & BW --> RES{"check-sat"}
    RES -->|"unsat"| PROOF["Propriedade Provada (+ get-unsat-core)"]
    RES -->|"sat"| CEX["Bug Encontrado! (get-model -> Contraexemplo)"]
    RES -->|"unknown"| UNK["Timeout / Teoria Indecidível"]
```

---

## 2. Scripts Completos SMT-LIB v2 (`.smt2`) com Saída Comentada

### Exemplo A: Invariante Aritmético em `QF_LIA`
Queremos provar que se $x \ge 0$, $y \ge 0$ e $x + y \le 10$, então $2x + y \le 20$. Negamos a conclusão no arquivo `arith_inv.smt2`:

```smt2
(set-logic QF_LIA)
(declare-const x Int)
(declare-const y Int)

; Hipoteses (P)
(assert (>= x 0))
(assert (>= y 0))
(assert (<= (+ x y) 10))

; Negacao da conclusao (NOT Q): queremos que seja impossivel!
(assert (not (<= (+ (* 2 x) y) 20)))

(check-sat)
```

Execução e saída nos dois motores:
```bash
$ z3 arith_inv.smt2
unsat

$ cvc5 --lang smt2 arith_inv.smt2
unsat
```
*Interpretação:* `unsat` prova matematicamente que não existe nenhum par de inteiros $(x, y) \in \mathbb{Z}^2$ satisfazendo as hipóteses e violando $2x + y \le 20$.

---

### Exemplo B: Capturando o Bug de *Overflow* na Busca Binária (`QF_BV`)
Agora modelamos inteiros com sinal de 32 bits (`(_ BitVec 32)`). Note o prefixo `s` nas operações com sinal: `bvsle` (*signed less-or-equal*) e `bvsdiv` (*signed division*), pois em complemento de 2 `#x80000000` é negativo ($-2^{31}$), enquanto sem sinal seria positivo ($+2^{31}$)!

Salve como `binary_search_overflow.smt2`:

```smt2
(set-logic QF_BV)
(declare-const lo (_ BitVec 32))
(declare-const hi (_ BitVec 32))

; Pre-condicao: 0 <= lo <= hi (comparacao COM sinal: bvsle)
(assert (bvsle #x00000000 lo))
(assert (bvsle lo hi))

; Formula com bug: mid = (lo + hi) / 2
(define-fun mid_bug () (_ BitVec 32)
  (bvsdiv (bvadd lo hi) #x00000002))

; Negacao da propriedade esperada: queremos achar algum caso onde mid_bug saia de [lo, hi]
(assert (not (and (bvsle lo mid_bug) (bvsle mid_bug hi))))

(check-sat)
(get-model)
```

Execução no **Z3**, **cvc5** e **Bitwuzla**:
```bash
$ z3 binary_search_overflow.smt2
sat
(
  (define-fun hi () (_ BitVec 32) #x40000000)
  (define-fun lo () (_ BitVec 32) #x40000000)
)

$ bitwuzla binary_search_overflow.smt2
sat
(
  (define-fun lo () (_ BitVec 32) #b01000000000000000000000000000000)
  (define-fun hi () (_ BitVec 32) #b01000000000000000000000000000000)
)
```
*Como ler a saída:*
* `#x40000000` em hexadecimal é $2^{30} = 1\,073\,741\,824$.
* Tanto `lo` quanto `hi` receberam $2^{30}$ (`0 <= lo <= hi` é verdadeiro!).
* Porém `bvadd lo hi` produz `#x80000000`, que em complemento de 2 de 32 bits vale **$-2\,147\,483\,648$**. Dividido por 2 (`bvsdiv`), `mid_bug` dá `#xc0000000` (**$-1\,073\,741\,824$**), que é negativo e viola `lo <= mid_bug`!
* Se trocarmos `mid_bug` pela fórmula segura `(bvadd lo (bvsdiv (bvsub hi lo) #x00000002))`, Z3, cvc5 e Bitwuzla devolvem imediatamente **`unsat`** — provando segurança absoluta sobre todos os $2^{64}$ pares `(lo, hi)` [5].

---

### Exemplo C: Preservação de *Array* Após Troca (`QF_ALIA`)
Modelamos a troca dos elementos nas posições `i` e `j` de um *array* `a` e verificamos se os valores foram trocados e se qualquer outro índice `k` ($k \neq i, k \neq j$) permaneceu intacto:

```smt2
(set-logic QF_ALIA)
(declare-const a (Array Int Int))
(declare-const i Int)
(declare-const j Int)
(declare-const k Int)

; Troca funcional: a1 = store(a, i, a[j]); a_swapped = store(a1, j, a[i])
(define-fun a_swapped () (Array Int Int)
  (store (store a i (select a j)) j (select a i)))

; Negacao das 3 propriedades esperadas apos a troca
(assert (not (and
  (= (select a_swapped i) (select a j))
  (= (select a_swapped j) (select a i))
  (=> (and (distinct k i) (distinct k j))
      (= (select a_swapped k) (select a k)))
)))

(check-sat)
```
Saída esperada em Z3 e cvc5:
```text
unsat
```
Mesmo quando `i = j`, a expressão funciona perfeitamente (observe: o `store` interno grava `a[i]` na posição `i` e o externo grava o valor original `a[i]` lido antes).

---

## 3. Scripts Completos em Python: Z3 (`z3-solver`) e cvc5 (`cvc5`)

Na engenharia de verificação, escrevemos geradores de consultas em Python para integrar SMT a *pipelines* de análise. Abaixo está um script completo com **Z3** demonstrando: (1) busca de modelo e prova incremental com `push()`/`pop()`, e (2) diagnóstico de hipóteses conflitantes com `unsat_core()` [5]:

```python
from z3 import (
    And, BitVec, BitVecVal, Int, Not, Solver, sat, unsat
)


def check_midpoint_safe() -> None:
    s = Solver()
    lo = BitVec("lo", 32)
    hi = BitVec("hi", 32)
    zero = BitVecVal(0, 32)
    two = BitVecVal(2, 32)

    # Em Z3 Python, <= e / sobre BitVec sao SIGNED (com sinal) por padrao!
    s.add(zero <= lo, lo <= hi)

    # 1. Testar formula com bug: (lo + hi) / 2 dentro de um escopo incremental
    mid_bug = (lo + hi) / two
    s.push()
    s.add(Not(And(lo <= mid_bug, mid_bug <= hi)))
    if s.check() == sat:
        m = s.model()
        print("BUG encontrado em (lo + hi) / 2! Contraexemplo:")
        print(f"  lo = {m[lo].as_signed_long()}, hi = {m[hi].as_signed_long()}")
        print(f"  mid_bug = {m.eval(mid_bug).as_signed_long()}")
    s.pop()  # Remove apenas a assercao de bug, preservando (0 <= lo <= hi)

    # 2. Testar formula segura: lo + (hi - lo) / 2
    mid_safe = lo + (hi - lo) / two
    s.push()
    s.add(Not(And(lo <= mid_safe, mid_safe <= hi)))
    print("Formula segura lo + (hi - lo) / 2:", s.check())
    s.pop()


def diagnose_contradictory_spec() -> None:
    """Usa assert_and_track e unsat_core() para isolar pre-condicoes impossíveis."""
    s = Solver()
    x, y = Int("x"), Int("y")

    s.assert_and_track(x > 10, "req_x_min")
    s.assert_and_track(y >= 0, "req_y_nonneg")
    s.assert_and_track(x + y < 5, "req_sum_bound")
    s.assert_and_track(y == 2 * x, "req_unused_relation")

    if s.check() == unsat:
        print("Especificacao inconsistente! Unsat core:", s.unsat_core())


if __name__ == "__main__":
    check_midpoint_safe()
    diagnose_contradictory_spec()
```

### Saída Real Comentada do Script Z3
```text
BUG encontrado em (lo + hi) / 2! Contraexemplo:
  lo = 1073741824, hi = 1073741824
  mid_bug = -1073741824
Formula segura lo + (hi - lo) / 2: unsat
Especificacao inconsistente! Unsat core: [req_x_min, req_y_nonneg, req_sum_bound]
```
Note que `req_unused_relation` (`y == 2 * x`) **não** entrou no `unsat_core()`, pois apenas as três primeiras restrições já bastam para gerar contradição! Isso é vital para não celebrar uma prova `unsat` vazia por acidente.

### Equivalente na API Python do **cvc5** (`pip install cvc5`)
```python
import cvc5
from cvc5 import Kind

solver = cvc5.Solver()
solver.setLogic("QF_BV")
solver.setOption("produce-models", "true")

bv32 = solver.mkBitVectorSort(32)
lo = solver.mkConst(bv32, "lo")
hi = solver.mkConst(bv32, "hi")
zero = solver.mkBitVector(32, 0)
two = solver.mkBitVector(32, 2)

solver.assertFormula(solver.mkTerm(Kind.BITVECTOR_SLE, zero, lo))
solver.assertFormula(solver.mkTerm(Kind.BITVECTOR_SLE, lo, hi))

mid_bug = solver.mkTerm(Kind.BITVECTOR_SDIV, solver.mkTerm(Kind.BITVECTOR_ADD, lo, hi), two)
ok = solver.mkTerm(
    Kind.AND,
    solver.mkTerm(Kind.BITVECTOR_SLE, lo, mid_bug),
    solver.mkTerm(Kind.BITVECTOR_SLE, mid_bug, hi),
)
solver.assertFormula(solver.mkTerm(Kind.NOT, ok))

print("cvc5 result:", solver.checkSat())
print("lo =", solver.getValue(lo), "hi =", solver.getValue(hi))
```
Saída esperada no **cvc5**:
```text
cvc5 result: sat
lo = #b01000000000000000000000000000000 hi = #b01000000000000000000000000000000
```

---

## Armadilhas Comuns

1. **Misturar operadores com sinal (`signed`) e sem sinal (`unsigned`) em Bit-Vectors:** Em SMT-LIB v2, a distinção é explícita (`bvsle`/`bvsdiv` vs. `bvule`/`bvudiv`). No Z3 Python, `<`, `<=`, `/`, `>>` sobre `BitVec` são **com sinal**; se você modelar índices `size_t` ou endereços de memória, precisa usar `ULT`, `ULE`, `UDiv` e `LShR` explicitamente!
2. **Provar por acidente porque as pré-condições já são `UNSAT`:** Se suas premissas de entrada tiverem `x > 10` e `x < 5`, qualquer propriedade `Q` negada dará `unsat` (*Ex Falso Quodlibet*). Sempre rode uma checagem prévia sem `Not(Q)` para confirmar que as hipóteses admitem ao menos um estado válido (`sat`).
3. **Esquecer `:produce-unsat-cores` em SMT-LIB:** Na linha de comandos, `get-unsat-core` exige `(set-option :produce-unsat-cores true)` no topo e rótulos `(! expr :named meu_nome)` em cada asserção.
4. **Converter `BitVec` para `Int` (`bv2int`) sem necessidade:** Misturar `BV` e `LIA` impede a atuação pura do Bitwuzla e cria restrições não-lineares ou exponenciais entre bits e inteiros.

---

## Roteiro de Laboratório (Semana 6 — Partes 1 e 2)

1. Instale **Z3** (`z3` CLI + `pip install z3-solver`), **cvc5** e **Bitwuzla** [5].
2. Execute os três scripts `.smt2` (`QF_LIA`, `QF_BV`, `QF_ALIA`) nos motores correspondentes e compare os tempos e formatos de saída.
3. Modifique o script `QF_BV` para testar outro bug clássico de C: para `int32_t x`, quando `abs(x) < 0`? (Dica: `INT_MIN = -2^31` não tem oposto positivo em 32 bits!)
4. Em Python (`z3-solver`), modele regras de alocação de recursos ou controle de acesso, use `solver.model()` para inspecionar falhas e `assert_and_track` + `unsat_core()` para diagnosticar uma contradição injetada [5].

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[7]** A Procedure for SyGuS Solution Fitting via Matching and Rewrite ([PDF](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf))
* **[25]** Appendix: Essential Tools & Resources — Program Synthesis ([Texto](https://leanpub.com/read/neural-symbolic/appendix-essential-tools--resources))
