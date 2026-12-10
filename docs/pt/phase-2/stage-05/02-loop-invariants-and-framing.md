# 02 — Invariantes de Ciclo Indutivos, Framing e Terminação

[Índice do Estágio](./README.md) | [Anterior: 01 — Lógica de Hoare, Weakest Precondition e VCGen](./01-hoare-logic-and-wp-vcgen.md) | [Próximo: 03 — Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus e Creusot](./03-dafny-and-systems-verifiers.md)

---

Todo iniciante em verificação dedutiva passa pela mesma frustração na primeira semana: você escreve um `while` perfeitamente correto, roda o Dafny ou Frama-C, e o verificador recusa dizendo **`postcondition might not hold`**. Você olha para o código e pensa: *"Mas é óbvio que ao final do loop o array está somado!"*

O motivo dessa rejeição é simples: o solucionador SMT **não executa** o seu loop — ele sofre de **amnésia proposital** sobre tudo o que acontece dentro do ciclo, lembrando **apenas** do que você escrever explicitamente na cláusula `invariant`! Da mesma forma, se você chamar `copy_array(src, dst, n)`, o verificador esquece o que sabia sobre `src` a menos que você declare um **axioma de frame** (`modifies` / `assigns`) dizendo exatamente quais regiões de memória podem mudar [5, 32, 35].

---

## Conceitos Fundamentais e Terminologia

* **Invariante de Ciclo ($I$):** Fórmula lógica avaliada **imediatamente antes** de testar a condição do ciclo `while B` — logo precisa valer antes da 1.ª iteração, após o fim de cada iteração e no instante em que o ciclo termina.
* **As Três Obrigações do Invariante:** Para provar a pós-condição $Q$ a partir do estado pré-ciclo $P$, $I$ deve satisfazer [32]:
  1. **Inicialização (Caso Base):** $P \longrightarrow I$ (vale antes de o loop começar).
  2. **Preservação (Passo Indutivo):** $\{I \land B\}\; \text{Corpo} \;\{I\}$ (se valia no início da iteração e entrou no corpo, continua valendo ao fim da iteração).
  3. **Utilidade (Saída):** $(I \land \neg B) \longrightarrow Q$ (quando o loop termina, $I$ junto com a negação da guarda implica o que queríamos provar!).
* **Axioma de Frame e *Framing* (`modifies` / `assigns`):** Em verificação formal, o **problema do frame** é saber o que *não* mudou após uma ação. Cláusulas `modifies` (Dafny) e `assigns` (ACSL/Frama-C) listam explicitamente os campos ou endereços que uma função ou ciclo tem permissão de alterar — garantindo por construção que **todo o resto da memória permanece igual** (`x == old(x)`) [5, 35].
* **Variável *Ghost* (`ghost var` / `ghost function`):** Variável, parâmetro ou função pura que existe **apenas para ajudar na especificação e na prova** (por exemplo, manter um somatório auxiliar ou o multiconjunto original dos elementos). Durante a compilação para código executável, tudo que é `ghost` é **totalmente apagado**, com custo zero em tempo de execução [33].
* **Variante de Terminação (`decreases` / `loop variant`):** Expressão mapeando o estado do ciclo para um conjunto **bem-fundado** (tipicamente inteiros $\ge 0$ ou tuplas lexicográficas) que **diminui estritamente** a cada iteração, provando que o programa nunca entra em loop infinito [32, 33].
* **`fresh(p)`:** Predicado garantindo que o objeto/array `p` foi recém-alocado dentro do método atual — logo não sofre *aliasing* com nenhum parâmetro de entrada.

---

## 1. Como Construir um Invariante de Ciclo do Zero (Duas Técnicas Sistemáticas)

```mermaid
flowchart TD
    PRE["Estado antes do ciclo (P)"] -->|"1. Inicialização: P => I"| ENTRY{"Condição B?"}
    ENTRY -->|"Verdadeira (I AND B)"| BODY["Corpo do Ciclo + Decreases diminui?"]
    BODY -->|"2. Preservação: Corpo mantém I"| ENTRY
    ENTRY -->|"Falsa (I AND NOT B)"| EXIT["3. Utilidade: (I AND NOT B) => Q"]
```

### Técnica A — Enfraquecer a Pós-Condição (Substituir Constante por Variável)
Pegue a pós-condição final $Q$ (que fala do array inteiro `0..a.Length`) e troque o limite final `a.Length` pelo contador corrente `i` do loop!

**Exemplo completo 1: encontrar o valor máximo `m` de um array não-vazio `a`** (`requires a.Length > 0`, `ensures forall k :: 0 <= k < a.Length ==> m >= a[k]` e `exists k :: 0 <= k < a.Length && m == a[k]`):

* **Tentativa 1 (Erro clássico — invariante fraco demais):**
  ```dafny
  var m := a[0];
  var i := 1;
  while i < a.Length
    invariant 1 <= i <= a.Length
  {
    if a[i] > m { m := a[i]; }
    i := i + 1;
  }
  ```
  * Diagnóstico: Passa na Inicialização (`1 <= 1 <= a.Length`) e na Preservação, **mas falha na Utilidade**! Ao sair, o Z3 só sabe `i == a.Length` — esqueceu completamente quem é `m`!
* **Tentativa 2 (Aplicando Técnica A — substituir `a.Length` por `i`):**
  ```dafny
  invariant 1 <= i <= a.Length
  invariant forall k :: 0 <= k < i ==> m >= a[k]
  invariant exists k :: 0 <= k < i && m == a[k]
  ```
  * Checando as 3 obrigações passo a passo:
    1. **Inicialização (`i = 1`, `m = a[0]`):** para `0 <= k < 1`, o único índice é `k = 0`, e `m == a[0] >= a[0]` $\implies$ **OK!**
    2. **Preservação (`i < a.Length`):** se `a[i] > m`, fazemos `m := a[i]` (`m` continua maior ou igual a `a[0..i]` por transitividade e igual a `a[i]`). Ao incrementar `i := i + 1`, a faixa `0 <= k < i + 1` está coberta $\implies$ **OK!**
    3. **Utilidade (`!(i < a.Length)` + `i <= a.Length`):** força `i == a.Length`, transformando `0 <= k < i` na pós-condição exata `0 <= k < a.Length` $\implies$ **OK!**

### Técnica B — Separar o Prefixo Processado do Restante
Quando o algoritmo processa um array ou escreve um prefixo e deixa o sufixo intacto (ou estreita pelas duas pontas `[0..lo)` e `[hi..n)`):
* **Exemplo completo 2: Busca Linear (`0..i` já verificado, `i..n` restante):**
  * Pós-condição se sair do loop sem achar `key`: `forall k :: 0 <= k < a.Length ==> a[k] != key`.
  * Separamos: o **prefixo já processado** `0 <= k < i` não contém `key` (`forall k :: 0 <= k < i ==> a[k] != key`), enquanto o **restante** `i <= k < a.Length` ainda será testado!
  * Ao sair com `i == a.Length`, o restante encolheu para tamanho zero e o prefixo processado virou o array inteiro!

---

## 2. O Problema do *Framing*: `modifies` (Dafny) vs. `assigns` + `\separated` (C/ACSL)

Considere primeiro em **Dafny** um método que zera um array `dst`:
```dafny
method ZeroArray(dst: array<int>)
  modifies dst // <--- AXIOMA DE FRAME: apenas dst pode mudar; nenhum outro objeto muda!
  ensures forall k :: 0 <= k < dst.Length ==> dst[k] == 0
```
Se você tiver outro array `src` com `src[0] == 42` no chamador e chamar `ZeroArray(dst)` (com `src != dst`), graças à cláusula `modifies dst`, o Dafny **preserva automaticamente** `src[0] == 42` após a chamada! Sem `modifies`, o Dafny nem sequer permite escrever em `dst[i] := 0`.

Agora veja o mesmo cenário em **C com Frama-C / WP + ACSL** [35]:
```c
/*@
  requires n >= 0;
  requires \valid_read(src + (0..n-1)) && \valid(dst + (0..n-1));
  requires \separated(src + (0..n-1), dst + (0..n-1));
  assigns dst[0..n-1];
  ensures \forall integer k; 0 <= k < n ==> dst[k] == src[k];
*/
void copy_array(const int* src, int* dst, int n);
```
Por que tanto `assigns` quanto `\separated` são vitais em C [35]?
1. **Sem `assigns dst[0..n-1];`:** O chamador perde qualquer garantia sobre todas as variáveis globais e demais arrays do programa (*havoc* total).
2. **Sem `\separated(src + (0..n-1), dst + (0..n-1))`:** Em C `dst` poderia apontar para `src + 1`, fazendo a cópia sobrescrever `src[1]` antes de lê-lo! `\separated` proíbe *aliasing* entre os blocos.
3. **Em Rust (Verus/Creusot):** `&mut [i32]` garante separação exclusiva em tempo de compilação — eliminando `\valid` e `\separated` [5]!

---

## 3. Variantes de Terminação (`decreases`) e Variáveis *Ghost*

Para provar **correção total** ($[P]\, S \,[Q]$), todo ciclo precisa de uma métrica que cai em direção a zero [33]:
* **Ciclo crescente:** `while i < a.Length decreases a.Length - i`.
* **Duas pontas:** `while lo < hi decreases hi - lo`.
* **Tuplas lexicográficas:** `decreases m, n` (ou `m` diminui, ou `m` fica igual e `n` diminui).
* **Frama-C / ACSL:** `/*@ loop variant n - i; */` [35].

E quando precisamos comparar o estado final com algo que o programa não guarda em memória (como a soma matemática teórica ou uma cópia antiga dos elementos), usamos **variáveis e funções `ghost`** — que guiam o SMT e somem na compilação!

---

## 4. Exemplo Completo em Dafny: `PrefixSums` com `ghost`, `fresh` e `decreases`

```dafny
// Funcao ghost pura: existe apenas para especificar a soma matematica (apagada em runtime!)
ghost function Sum(s: seq<int>): int
{
  if |s| == 0 then 0 else Sum(s[..|s|-1]) + s[|s|-1]
}

method PrefixSums(a: array<int>) returns (p: array<int>)
  ensures p.Length == a.Length + 1
  ensures fresh(p) // Garante que p foi recem-alocado e nao faz aliasing com a
  ensures forall k :: 0 <= k <= a.Length ==> p[k] == Sum(a[..k])
{
  p := new int[a.Length + 1];
  p[0] := 0;
  var i := 0;
  // Variavel ghost opcional para ilustrar rastreamento apenas em tempo de prova
  ghost var processed := [];

  while i < a.Length
    invariant 0 <= i <= a.Length
    invariant processed == a[..i]
    invariant forall k :: 0 <= k <= i ==> p[k] == Sum(a[..k])
    decreases a.Length - i
  {
    // Stepping stone: ajuda o Z3 a expandir Sum(a[..i+1]) a partir de Sum(a[..i])
    assert a[..i+1][..i] == a[..i];
    p[i + 1] := p[i] + a[i];
    processed := processed + [a[i]];
    i := i + 1;
  }
}
```
Execução e saída esperada:
```bash
$ dafny verify prefix_sums.dfy
Dafny program verifier finished with 2 verified, 0 errors
```

---

## Armadilhas Comuns

1. **Esquecer os limites `0 <= i <= a.Length` no invariante:** Sem `0 <= i <= a.Length`, o Dafny rejeita `a[i]` dentro do loop e na saída `!(i < a.Length)` só garante `i >= a.Length` (não `i == a.Length`!).
2. **Esquecer o contador no `loop assigns` em C/ACSL:** Escrever `loop assigns dst[0..n-1];` esquecendo `i` (`loop assigns i, dst[0..n-1];`) faz o Frama-C/WP falhar imediatamente [35].
3. **Ignorar o caso de borda `a.Length == 0`:** Todo invariante precisa valer antes da 1.ª iteração e implicar a pós-condição mesmo se o corpo rodar 0 vezes.

---

## Roteiro de Laboratório

1. Implemente e verifique em **Dafny** `FindMax(a: array<int>)` e `PrefixSums(a: array<int>)` com `fresh(p)` e `decreases` [33].
2. Quebre propositalmente `FindMax` removendo primeiro `0 <= i <= a.Length` e depois `exists k`, observando as mensagens `loop invariant might not be maintained` vs. `postcondition might not hold`.
3. Implemente `copy_array` em C com **ACSL** no **Frama-C/WP**, removendo `assigns` e depois `\separated` para observar exatamente quais obrigações falham [35].

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
