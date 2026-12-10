# 03 — Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus e Creusot

[Índice do Estágio](./README.md) | [Anterior: 02 — Invariantes de Ciclo Indutivos, Framing e Terminação](./02-loop-invariants-and-framing.md) | [Próximo: 04 — Engenharia e Estabilização de Provas por Lemas](./04-proof-stabilization-and-lemmas.md)

---

Embora **Dafny**, **Frama-C/WP**, **Why3**, **KeY**, **Verus** e **Creusot** compartilhem o mesmo motor lógico por baixo (Lógica de Hoare + $wp$ + SMT), tentar verificar uma função simples de troca (`swap`) ou busca em cada um deles revela uma diferença dramática: **o modelo de memória da linguagem-alvo define metade do seu trabalho de prova!** [5, 32, 33, 35].

Em **Dafny**, inteiros não dão *overflow* e referências seguem regras limpas com *framing* explícito. Em **C (Frama-C/WP)**, dois ponteiros podem apontar para o mesmo lugar (*aliasing*), um endereço pode estar fora da memória alocada (*dangling pointer*) e qualquer soma pode causar Comportamento Indefinido (UB) por *signed overflow*! Já em **Rust (Verus/Creusot)**, o próprio compilador garante posse exclusiva (`&mut`), eliminando dezenas de anotações manuais de memória [5].

---

## Conceitos Fundamentais e Terminologia

* **Dafny:** Linguagem projetada de ponta a ponta para verificação dedutiva (K. Rustan M. Leino). Compila código + contratos para **Boogie IR** $\to$ **Z3**, e transpila o código executável (sem partes `ghost`) para C#, Go, Java, Python ou JS [5, 33].
* **Frama-C / WP e ACSL:** Plataforma aberta industrial para analisar código **ISO C real**. As especificações são escritas dentro de comentários especiais `/*@ ... */` na linguagem **ACSL** (*ANSI/ISO C Specification Language*). O *plugin* **WP** gera VCs via **Why3** para Alt-Ergo, Z3 e cvc5 [5, 35].
* **Modelos de Memória do WP (`Typed`, `Hoare`) e Predicados ACSL:**
  * `\valid(p)` / `\valid_read(p)`: o ponteiro `p` aponta para um bloco de memória legitimamente alocado para escrita/leitura (não é `NULL` nem fora dos limites).
  * `\separated(p, q)`: os blocos apontados por `p` e `q` são fisicamente disjuntos na RAM (zero *aliasing*).
  * `assigns`: lista de locais modificáveis (`assigns \nothing;` indica função pura sem efeitos colaterais de memória) [35].
  * `-wp-rte`: ativa a geração automática de obrigações para **Runtime Errors (RTE)** — garantindo ausência de *signed integer overflow*, divisão por zero, *shifts* inválidos e acesso fora de limites [11, 35].
* **Why3 e WhyML:** Plataforma multi-provador intermediária com linguagem funcional/imperativa própria (**WhyML**). Envia as mesmas VCs para múltiplos solucionadores em paralelo (Z3, cvc5, Alt-Ergo, Vampire, E e até Rocq/Isabelle) e serve de *backend* para Frama-C/WP e Creusot [5].
* **KeY (Java + JML):** Verificador para **Java** com contratos **JML** (*Java Modeling Language*), usando Lógica Dinâmica de Java para modelar objetos, herança e exceções [5, 32].
* **Verus e Creusot (Rust):** Verificadores dedutivos para **Rust** que usam o sistema de *ownership* e *borrowing* do `rustc` para provar separação de memória mutável automaticamente [5].

---

## 1. Arquitetura Comparativa do Ecossistema *Auto-Active*

```mermaid
flowchart LR
    DAF["Dafny (.dfy)"] --> BOO["Boogie IR"] --> Z3A["Z3"]
    FC["C + ACSL (.c)"] --> WP["Frama-C / WP (Typed Heap + RTE)"] --> WHY["Why3 Multi-Prover"]
    CRE["Rust (.rs) - Creusot"] --> WHY
    WHYM["WhyML (.mlw)"] --> WHY
    WHY --> ALT["Alt-Ergo / Z3 / cvc5 / Vampire / Rocq"]
    VER["Rust (.rs) - Verus"] --> VIR["Verus IR (Ownership-aware)"] --> Z3B["Z3"]
    KEY["Java + JML (.java)"] --> DL["KeY (Java Dynamic Logic)"] --> SMT["Z3 / CVC / Taclets"]
```

| Ferramenta | Linguagem Alvo | Especificação | Tratamento de Ponteiros / *Aliasing* | Motores Principais |
| :--- | :--- | :--- | :--- | :--- |
| **Dafny** [5, 33] | Dafny (compila p/ C#/Go/Py/JS) | Nativa (`requires`/`ensures`/`modifies`) | Referências gerenciadas + `modifies`/`fresh` | Boogie $\to$ Z3 |
| **Frama-C / WP** [5, 35] | **ISO C** | **ACSL** (`/*@ ... */`) | Explícito: `\valid`, `\separated`, `assigns`, `-wp-rte` | Why3 $\to$ Alt-Ergo, Z3, cvc5 |
| **Why3** [5] | WhyML | Nativa (WhyML) | Regiões funcionais/mutáveis controladas | Z3, cvc5, Alt-Ergo, Vampire, Rocq |
| **KeY** [5, 32] | **Java** | **JML** (`/*@ ... @*/`) | *Dynamic Frames* sobre *heap* Java | Regras/Taclets + Z3 |
| **Verus / Creusot** [5] | **Rust** | Atributos/macros Rust | **Por construção:** `&mut` proíbe *aliasing* em compilação | Z3 (Verus) / Why3 (Creusot) |

---

## 2. Exemplo Completo Dafny: Busca Binária (Erro Comum vs. Corrigida)

Vamos ver na prática o que acontece quando tentamos verificar a Busca Binária em Dafny cometendo os dois erros mais comuns de iniciantes, e depois como corrigi-los [33].

### Versão A — Com Dois Erros Comuns (Rejeitada pelo Dafny!)
```dafny
predicate Sorted(a: array<int>)
  reads a
{
  forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
}

method BinarySearchBuggy(a: array<int>, key: int) returns (idx: int)
  requires Sorted(a)
  ensures 0 <= idx < a.Length ==> a[idx] == key
  ensures idx == -1 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var lo := 0;
  var hi := a.Length;
  while lo < hi
    invariant 0 <= lo <= hi <= a.Length
    // ERRO 1: esqueceu de dizer que key nao esta em [0..lo) nem em [hi..a.Length)!
  {
    var mid := (lo + hi) / 2;
    if a[mid] < key {
      lo := mid; // ERRO 2 (off-by-one!): se hi = lo + 1, mid == lo -> loop infinito!
    } else if a[mid] > key {
      hi := mid;
    } else {
      return mid;
    }
  }
  return -1;
}
```
Saída do Dafny ao tentar verificar `BinarySearchBuggy`:
```text
binary_search_buggy.dfy(14,2): Error: cannot prove termination; try supplying a decreases clause
binary_search_buggy.dfy(27,2): Error: a postcondition could not be proved on this return path
binary_search_buggy.dfy(9,2): Related location: this is the postcondition that could not be proved
```
*O Dafny pegou dois bugs reais na hora:* (1) `lo := mid` sem `+ 1` entra em **loop infinito** quando `lo = 0, hi = 1` (`mid = 0`, então `hi - lo` não diminui!); e (2) ao sair em `return -1`, sem o invariante sobre os trechos descartados, o Z3 não consegue provar que `key` não estava no array!

### Versão B — Busca Binária Completa e Verificada
```dafny
predicate Sorted(a: array<int>)
  reads a
{
  forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
}

method BinarySearch(a: array<int>, key: int) returns (idx: int)
  requires Sorted(a)
  ensures 0 <= idx < a.Length ==> a[idx] == key
  ensures idx == -1 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
  ensures idx >= 0 || idx == -1
{
  var lo := 0;
  var hi := a.Length;
  while lo < hi
    invariant 0 <= lo <= hi <= a.Length
    // Técnica da fatia processada: tudo fora de [lo..hi) ja foi descartado!
    invariant forall k :: 0 <= k < lo || hi <= k < a.Length ==> a[k] != key
    decreases hi - lo
  {
    var mid := lo + (hi - lo) / 2;
    if a[mid] < key {
      // Como a esta ordenado e a[mid] < key, nenhum k <= mid pode ser igual a key
      lo := mid + 1;
    } else if a[mid] > key {
      hi := mid;
    } else {
      return mid;
    }
  }
  return -1;
}
```
Execução e saída esperada:
```bash
$ dafny verify binary_search.dfy
Dafny program verifier finished with 2 verified, 0 errors
```

---

## 3. Exemplo Completo em C / ACSL com Frama-C WP (`\valid`, `\separated`, `assigns`, `-wp-rte`)

Agora levamos a verificação para **C real**, onde não há *garbage collector* nem arrays seguros [35]:

```c
#include <limits.h>

/*@
  requires \valid(a) && \valid(b);
  requires \separated(a, b);
  assigns *a, *b;
  ensures *a == \old(*b) && *b == \old(*a);
*/
void swap(int* a, int* b) {
    int tmp = *a;
    *a = *b;
    *b = tmp;
}

/*@
  requires n >= 0;
  requires \valid_read(arr + (0 .. n - 1));
  assigns \nothing;
  behavior found:
    assumes \exists integer k; 0 <= k < n && arr[k] == key;
    ensures 0 <= \result < n && arr[\result] == key;
  behavior not_found:
    assumes \forall integer k; 0 <= k < n ==> arr[k] != key;
    ensures \result == -1;
  complete behaviors;
  disjoint behaviors;
*/
int linear_search(const int* arr, int n, int key) {
    /*@
      loop invariant 0 <= i <= n;
      loop invariant \forall integer k; 0 <= k < i ==> arr[k] != key;
      loop assigns i;
      loop variant n - i;
    */
    for (int i = 0; i < n; i++) {
        if (arr[i] == key) {
            return i;
        }
    }
    return -1;
}
```

Execução com `-wp-rte` (checa *signed overflow*, divisão por zero e ponteiros!) [11, 35]:
```bash
$ frama-c -wp -wp-rte -wp-prover alt-ergo,z3 search_and_swap.c
[kernel] Parsing search_and_swap.c (with preprocessing)
[rte:annot] annotating function swap
[rte:annot] annotating function linear_search
[wp] 18 goals scheduled
[wp] Proved goals:   18 / 18
  Qed:               7
  Alt-Ergo:         11
```
*O que `Proved goals: 18 / 18` significa?* Tanto os contratos funcionais (`ensures`, `complete/disjoint behaviors`, invariantes, `loop variant`) quanto **todas** as asserções injetadas pelo RTE (`i + 1 <= INT_MAX`, validade de `arr[i]`, `*a`, `*b`) foram matematicamente provados sem nenhuma hipótese oculta!

---

## 4. Comparação Direta: C/ACSL vs. Rust (Verus e Creusot)

Observe a mesma função `swap` escrita em **Verus** (Rust) e **Creusot** (Rust) [5]:

```rust
// Em Verus (Rust): sem \valid e sem \separated!
fn swap(a: &mut i32, b: &mut i32)
    ensures
        *a == *old(b),
        *b == *old(a),
{
    let tmp = *a;
    *a = *b;
    *b = tmp;
}
```
```rust
// Em Creusot (Rust): usa profecias de memoria (final values ^a)
#[ensures(^a == *b && ^b == *a)]
fn swap(a: &mut i32, b: &mut i32) {
    let tmp = *a;
    *a = *b;
    *b = tmp;
}
```
**Compare com o C acima:**
* Em C, precisávamos de `\valid(a) && \valid(b)`, `\separated(a, b)` e `assigns *a, *b;` (4 linhas só de higiene de ponteiros!).
* Em Rust, `&mut i32` garante em tempo de compilação que os ponteiros são válidos, não são nulos, e **nunca apontam para o mesmo endereço** (*aliasing* impossível!). A função fica tão limpa quanto em Dafny, mas compila direto para código de sistemas nativo sem *garbage collector* [5]!

---

## Armadilhas Comuns

1. **Esquecer `-wp-rte` no Frama-C/WP:** Sem `-wp-rte`, o WP assume otimisticamente que operações aritméticas em C nunca sofrem *overflow* e que ponteiros são seguros onde não há checagem explícita — deixando passar *Undefined Behavior* real [11, 35]!
2. **Omitir `complete behaviors;` / `disjoint behaviors;` em ACSL:** Usar blocos `behavior` sem provar que eles cobrem todos os casos (`complete`) pode deixar um caso de borda sem nenhuma verificação de pós-condição.
3. **Omitir `\separated` ao manipular múltiplos ponteiros:** Mesmo que um `swap` com `tmp` pareça funcionar sem `\separated` isoladamente, qualquer algoritmo que receba dois arrays (ex.: `merge(a, b, out)`) falha imediatamente se `out` puder se sobrepor a `a` ou `b` [35].

---

## Roteiro de Laboratório (Semanas 9 e 10)

1. **Semana 9 (Dafny):** Verifique `BinarySearch` (versão corrigida) e implemente o algoritmo de partição de 3 cores (*Dutch National Flag*) provando ordenação por regiões e preservação de elementos via `multiset(a[..]) == old(multiset(a[..]))` [33].
2. **Semana 10 (Frama-C/WP + Comparação):**
   * Instale **Frama-C** + Why3 + Alt-Ergo/Z3 [5, 35].
   * Verifique em C com `-wp -wp-rte`: `swap`, `linear_search` e uma função `reverse_array` com `\separated` e `assigns` exatos [35].
   * Porte `swap` ou `linear_search` para **Why3** (WhyML), **Verus/Creusot** (Rust) ou **KeY** (Java/JML) e registe quantas linhas de anotação de memória foram eliminadas pelo sistema de tipos da linguagem [5].

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[11]** A gentle introduction to C code verification using the Frama-C platform ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
