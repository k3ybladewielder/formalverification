# 01 — Lógica de Hoare, Weakest Precondition e VCGen

[Índice do Estágio](./README.md) | [Próximo: 02 — Invariantes de Ciclo Indutivos, Framing e Terminação](./02-loop-invariants-and-framing.md)

---

Se você tentar verificar uma função comum contendo um ciclo `for (int i = 0; i < n; i++)` usando um executor simbólico simples que desenrola todos os caminhos possíveis, o verificador **trava imediatamente**: se `n` é um parâmetro simbólico desconhecido, o ciclo pode rodar 0, 1, 2, ..., ou 2 bilhões de vezes — gerando caminhos infinitos!

Além disso, existe uma segunda armadilha traiçoeira no código de sistemas: considere duas linhas inocentes em C, `*p = 10; *q = 20;`. Se alguém perguntar *"qual é o valor de `*p` após essas duas linhas?"*, você pode responder `10` — e errar! Se `p` e `q` apontarem para o mesmo endereço de memória (**aliasing**), escrever em `*q` sobrescreveu `*p` silenciosamente para `20`!

Para raciocinar sobre **todos** os caminhos possíveis (mesmo com ciclos de tamanho arbitrário) sem cair em explosão de caminhos nem ser enganado por ponteiros, precisamos de duas ferramentas matemáticas: a **Lógica de Hoare (1969)** e o cálculo de **Pré-condição Mais Fraca (*Weakest Precondition* — $wp$, Dijkstra 1975)**, operacionalizados nos **VCGens** (*Verification Condition Generators*) modernos [5, 32].

---

## Conceitos Fundamentais e Terminologia

* **Triplo de Hoare ($\{P\}\, S \,\{Q\}$):** Contrato formal em torno de um trecho de código $S$, formado por uma **pré-condição $P$** (o que vale antes) e uma **pós-condição $Q$** (o que deve valer depois) [5, 32].
* **Correção Parcial vs. Correção Total:**
  * **Correção Parcial ($\{P\}\, S \,\{Q\}$):** *"Se $P$ for verdadeiro antes de executar $S$, **e se $S$ terminar**, então $Q$ será verdadeiro no estado final."* Atenção: um loop infinito `while (true) {}` satisfaz trivialmente qualquer pós-condição $Q$ em correção parcial, pois nunca chega ao final!
  * **Correção Total ($[P]\, S \,[Q]$):** Exige correção parcial **mais garantia de terminação** (provada associando ao ciclo/recursão uma expressão numérica que decresce estritamente e nunca fica negativa) [32].
* ***Aliasing* de Ponteiros:** Situação em que dois nomes ou ponteiros distintos (`p` e `q`, ou `arr[i]` e `arr[j]` com `i == j`) referem-se à **mesma** célula física de memória RAM. Em linguagens como C, *aliasing* quebra a substituição sintática simples da regra de atribuição [35].
* **Pré-condição Mais Fraca ($wp(S, Q)$):** Função que recebe o código $S$ e o objetivo final $Q$, e calcula de trás para a frente a condição lógica **menos restritiva possível** que precisa ser verdadeira *antes* de $S$ começar para garantir que $S$ termine num estado satisfazendo $Q$ [32].
* **VCGen (*Verification Condition Generator*):** Módulo do verificador que aplica $wp$ sistematicamente da última linha até a primeira linha da função, eliminando instruções imperativas (`:=`, `if`, `while`) e produzindo fórmulas puras de lógica de primeira ordem (**VCs — *Verification Conditions***) despachadas para solucionadores SMT (Z3, cvc5, Alt-Ergo) [5, 32].
* **Havoc:** Operação simbólica usada para "esquecer" os valores atuais de um conjunto de variáveis modificadas por um ciclo ou chamada externa, atribuindo-lhes novos valores simbólicos arbitrários restritos apenas pelo invariante ou pós-condição.
* **Forma Passiva (DSA — *Dynamic Single Assignment*):** Técnica (Flanagan–Saxe, usada em Boogie/Why3) que renomeia cada nova atribuição a uma variável (`x0`, `x1`, `x2`) e une ramos `if/else` sem duplicar a pós-condição $Q$, evitando explosão quadrática ou exponencial do tamanho da VC.
* **Paradigma *Auto-Active*:** Estilo de verificação (Dafny, Frama-C/WP, Verus) em que o programador guia o VCGen e o SMT anotando o código-fonte com `requires`, `ensures`, `invariant`, `assert` e `lemma` [5, 26].

---

## 1. Regras da Lógica de Hoare e Como o *Aliasing* em C Quebra a Atribuição

Assumindo inicialmente variáveis locais sem *aliasing*, estas cinco regras definem o raciocínio composicional [32]:

1. **Atribuição (regra para trás):**
   $$\frac{}{\{Q[x \mapsto E]\}\; x := E \;\{Q\}}$$
   * **Como ler em português:** Para que $Q$ valha **depois** de `x := E`, basta que $Q$ — substituindo toda ocorrência livre de `x` por `E` — valha **antes**.
   * **Exemplo concreto:** Para garantir $x > 10$ após `x := x + 3`, precisamos de $(x + 3 > 10)$, isto é, $x > 7$ antes da atribuição!
2. **Composição Sequencial (`S1; S2`):**
   $$\frac{\{P\}\, S_1 \,\{R\} \qquad \{R\}\, S_2 \,\{Q\}}{\{P\}\, S_1;\, S_2 \,\{Q\}}$$
   * **Como ler em português:** Se $S_1$ leva de $P$ até um estado intermediário $R$ e $S_2$ leva de $R$ até $Q$, então executar $S_1$ seguido de $S_2$ leva de $P$ até $Q$.
3. **Condicional (`if B then S1 else S2`):**
   $$\frac{\{P \land B\}\, S_1 \,\{Q\} \qquad \{P \land \neg B\}\, S_2 \,\{Q\}}{\{P\}\, \text{if } B \text{ then } S_1 \text{ else } S_2 \,\{Q\}}$$
   * **Como ler em português:** Um `if` garante $Q$ no final se $S_1$ garante $Q$ assumindo $B$ verdadeira **e** $S_2$ garante $Q$ assumindo $B$ falsa.
4. **Ciclo `while`:**
   $$\frac{\{I \land B\}\, S \,\{I\}}{\{I\}\; \text{while } B \text{ do } S \;\{I \land \neg B\}}$$
   * **Como ler em português:** Se cada iteração executada com $I \land B$ preserva $I$, então ao sair do ciclo vale $I \land \neg B$ [32].
5. **Regra da Consequência:**
   $$\frac{P' \models P \qquad \{P\}\, S \,\{Q\} \qquad Q \models Q'}{\{P'\}\, S \,\{Q'\}}$$
   * **Como ler em português:** Podemos sempre exigir uma pré-condição mais forte ($P' \implies P$) e entregar uma pós-condição mais fraca ($Q \implies Q'$).

### Por que *Aliasing* de Ponteiros em C Quebra `Q[x ↦ E]`?
Considere em C: `*p = 1; *q = 2;`. Se aplicássemos substituição sintática ingênua para saber se `*p == 1` vale ao final, a expressão `*p == 1` não contém `q`, então a regra erraria dizendo que `*p == 1` sempre vale!
Para corrigir isso, verificadores de C (como **Frama-C/WP**) modelam a memória heap como um mapa funcional `Mem` (teoria de *Arrays* de McCarthy!):
* `*p = 1` vira `Mem := store(Mem, p, 1)`.
* `*q = 2` vira `Mem := store(Mem, q, 2)`.
* Calculando $wp(*q := 2,\; \text{select}(\text{Mem}, p) = 1)$:
  $$\text{select}(\text{store}(\text{Mem}, q, 2),\; p) = 1 \;\Longleftrightarrow\; (p = q \rightarrow 2 = 1) \land (p \neq q \rightarrow \text{select}(\text{Mem}, p) = 1)$$
* Agora a lógica exige explicitamente **$p \neq q$** (ou `\separated(p, q)`) para que `*p == 1` sobreviva [35]!

---

## 2. Cálculo de Pré-condição Mais Fraca ($wp$) e Derivação Linha-a-Linha

O transformador **$wp(S, Q)$** calcula o requisito mínimo de trás para a frente [32]:

$$wp(x := E,\; Q) = Q[x \mapsto E] \qquad\qquad wp(S_1;\, S_2,\; Q) = wp(S_1,\; wp(S_2, Q))$$
$$wp(\text{if } B \text{ then } S_1 \text{ else } S_2,\; Q) = (B \rightarrow wp(S_1, Q)) \;\land\; (\neg B \rightarrow wp(S_2, Q))$$
$$wp(\text{assert } A,\; Q) = A \land Q \qquad\qquad wp(\text{assume } A,\; Q) = A \rightarrow Q$$

Para provar uma função com pré-condição $P$, corpo $S$ e pós-condição $Q$, checamos se a **VC** $\bigl(P \rightarrow wp(S, Q)\bigr)$ é válida (isto é, sua negação é `UNSAT` no SMT).

```mermaid
flowchart TD
    POST["Pós-condição Q"] -->|"Atribuição: substituir x por E"| WP2["wp(S2, Q)"]
    WP2 -->|"If / Assert / Havoc de Ciclo"| WP1["wp(S1; S2, Q)"]
    PRE["Pré-condição P"] --> IMPL["Gerar VC: P => wp(Corpo, Q)"]
    WP1 --> IMPL
    IMPL -->|"Negar VC e enviar ao SMT"| SMT["Z3 / cvc5 / Alt-Ergo"]
    SMT -->|"UNSAT"| VALID(["Função Provada!"])
    SMT -->|"SAT"| BUG(["Contraexemplo de Estado Inicial"])
```

### Derivação Linha-a-Linha 1: Composição Sequencial (`swap` sem variável temporária)
Queremos provar que $S \equiv (x := x + y;\; y := x - y;\; x := x - y)$ satisfaz $P \equiv (x = X_0 \land y = Y_0)$ e $Q \equiv (x = Y_0 \land y = X_0)$:
1. **Última linha ($x := x - y$):**
   $$R_2 = wp(x := x - y,\; x = Y_0 \land y = X_0) \equiv (x - y = Y_0 \;\land\; y = X_0)$$
2. **Segunda linha ($y := x - y$):**
   $$R_1 = wp(y := x - y,\; R_2) \equiv (x - (x - y) = Y_0 \;\land\; x - y = X_0) \equiv (y = Y_0 \;\land\; x - y = X_0)$$
3. **Primeira linha ($x := x + y$):**
   $$R_0 = wp(x := x + y,\; R_1) \equiv (y = Y_0 \;\land\; (x + y) - y = X_0) \equiv (y = Y_0 \;\land\; x = X_0)$$
4. **VC final:** $(x = X_0 \land y = Y_0) \rightarrow (y = Y_0 \land x = X_0)$ $\equiv \top$!

### Derivação Linha-a-Linha 2: $wp$ sobre `if / else` (`Max(a, b)`)
Com $P \equiv \top$ e $Q \equiv (m \ge a \land m \ge b \land (m = a \lor m = b))$ para `if (a >= b) { m := a; } else { m := b; }`:
1. **Ramo `then`:** $wp(m := a,\; Q) = (a \ge a \land a \ge b \land (a = a \lor a = b)) \equiv (a \ge b)$.
2. **Ramo `else`:** $wp(m := b,\; Q) = (b \ge a \land b \ge b \land (b = a \lor b = b)) \equiv (b \ge a)$.
3. **Condicional:** $(a \ge b \rightarrow a \ge b) \land (\neg(a \ge b) \rightarrow b \ge a) \equiv \top \land \top \equiv \top$.
4. **VC final:** $\top \rightarrow \top \equiv \top$ (`UNSAT` ao negar $\implies$ **Provado!**).

### Derivação Linha-a-Linha 3: $wp$ sobre um Ciclo `while` Completo
Para cortar ciclos de tamanho desconhecido, o VCGen substitui o `while` usando o invariante $I$:

$$wp(\text{while } B \text{ invariant } I \text{ do } S,\; Q) \;=\; I \;\land\; \forall \vec{v}.\,\Bigl((I \land B \rightarrow wp(S, I)) \;\land\; (I \land \neg B \rightarrow Q)\Bigr)$$

* **Como ler em português:** Exige simultaneamente três fatos: (1) $I$ vale na entrada do ciclo (**Inicialização**); (2) após esquecer os valores antigos das variáveis modificadas $\vec{v}$ (*havoc*), se $I \land B$ valem, então o corpo $S$ restaura $I$ (**Preservação**); e (3) se $I \land \neg B$ valem na saída, então $Q$ vale (**Utilidade**).

Traçando linha a linha para `i := 0; while (i < n) invariant 0 <= i <= n { i := i + 1; }` com $P \equiv (n \ge 0)$ e $Q \equiv (i = n)$:
1. **Corpo:** $wp(i := i + 1,\; 0 \le i \le n) = (0 \le i + 1 \le n)$.
2. **Loop (`havoc` em $i'$):**
   $$W = (0 \le i \le n) \;\land\; \forall i'.\,\Bigl(\bigl((0 \le i' \le n \land i' < n) \rightarrow (0 \le i'+1 \le n)\bigr) \;\land\; \bigl((0 \le i' \le n \land i' \ge n) \rightarrow i' = n\bigr)\Bigr)$$
3. **Propagando `i := 0` na entrada:** Substitui apenas o $i$ fora de $\forall i'$, gerando $(0 \le 0 \le n)$ (verdadeiro sob $n \ge 0$). As duas implicações dentro de $\forall i'$ valem para todo $i'$ — logo **todas as iterações até $n$ estão provadas de uma só vez!**

---

## 3. Inspecionando VCs Reais no Dafny (`--bprint`) e Evitando Explosão por DSA

```dafny
method CountToN(n: int) returns (i: int)
  requires n >= 0
  ensures i == n
{
  i := 0;
  while i < n
    invariant 0 <= i <= n
  {
    i := i + 1;
  }
}
```
```bash
$ dafny verify count.dfy
Dafny program verifier finished with 1 verified, 0 errors

$ dafny verify --bprint count.bpl count.dfy
```
Se houver 20 `if/else` em sequência, aplicar $(B \rightarrow wp(S_1, Q)) \land (\neg B \rightarrow wp(S_2, Q))$ diretamente duplicaria $Q$ $2^{20}$ vezes! Por isso o Boogie converte o programa para **forma passiva (DSA)** usando variáveis de controle booleanas e `assume`s nos desvios, mantendo a VC em tamanho **linear** $\mathcal{O}(|S|)$ e emitindo `havoc` / `assert` / `assume` limpos no arquivo `.bpl` [5, 33].

---

## Armadilhas Comuns

1. **Achar que a regra do `if` ingênua escala:** Sem DSA / variáveis passivas, cadeias de `if`s explodem exponencialmente antes mesmo de o Z3 rodar.
2. **Abusar de `assume` em vez de `assert`:** `assert A` cria obrigação de prova ($A \land Q$); `assume A` aceita $A$ sem prova ($A \rightarrow Q$). Um `assume false;` anula todas as checagens seguintes!
3. **Esquecer que correção parcial não prova terminação:** Em sistemas críticos, sempre inclua `decreases` para obter correção total $[P]\, S \,[Q]$ [32, 33].

---

## Roteiro de Laboratório

1. Verifique em `QF_BV` (32 bits) se a troca aritmética `x := x + y; y := x - y; x := x - y;` funciona quando `x + y` dá *signed overflow* em C (`int32_t`) vs. em matemática pura (`int` em Dafny).
2. Calcule manualmente $wp$ passo a passo para `s := 0; i := 0; while (i < n) invariant 0 <= i <= n && 2 * s == i * (i - 1) { s := s + i; i := i + 1; }` até $Q \equiv (2 \cdot s = n \cdot (n - 1))$.
3. Rode `dafny verify --bprint count.bpl count.dfy` e localize as linhas `havoc`, `assume` e `assert` geradas para o ciclo `while` [5, 33].

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
