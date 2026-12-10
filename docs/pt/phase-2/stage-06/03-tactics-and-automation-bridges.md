# 03 — Táticas, Automação Embarcada e Pontes ATP/SMT

[Índice do Estágio](./README.md) | [Anterior: 02 — Cálculo de Construções Indutivas (Rocq/Lean 4) vs. HOL e Agda](./02-cic-vs-hol-type-theories.md) | [Próximo: 04 — Marco Prático: Ordenação e Estruturas de Dados Verificadas](./04-verified-sorting-and-data-structures.md)

---

Escrever termos $\lambda$ puros à mão para demonstrar a correção de um algoritmo de ordenação seria tão impraticável quanto programar um servidor web em código de máquina hexadecimal. Além disso, ninguém quer gastar 20 linhas provando na mão uma desigualdade óbvia como `i < j → j + 1 ≤ k → i + 1 < k`, ou expandindo um registrador de 32 bits em milhões de passos elementares.

É exatamente para isso que existem as **linguagens de táticas** e as **pontes de automação certificadas**: elas manipulam o estado de prova interativamente, resolvem aritmética linear (`omega`/`lia`) e busca (`aesop`/`auto`), e até terceirizam problemas pesados para solucionadores SAT/ATP externos (**CaDiCaL** via `bv_decide`, **Vampire/Z3** via **Sledgehammer**) — **reconstruindo e verificando tudo dentro do núcleo confiável** [5, 20, 23, 24].

---

## Conceitos Fundamentais e Terminologia

* **Estado de Prova (`Γ ⊢ G`):** Quadro exibido pelo editor do Lean 4 / Rocq a cada passo. Acima da barra `⊢` está o **contexto local** ($\Gamma$: variáveis e hipóteses disponíveis); abaixo está o **alvo (*goal*)** $G$ que precisa ser provado.
* **Táticas Essenciais de Manipulação:**
  * `intro` / `intros`: move premissas de implicação (`A → B`) ou quantificadores universais (`∀ x`) de baixo da barra para o contexto acima.
  * `exact`: fecha o alvo entregando exatamente uma hipótese ou termo do tipo certo.
  * `apply`: aplica um lema `L : H₁ → H₂ → G` de trás para a frente — substitui o alvo `G` pelos novos sub-objetivos `H₁` e `H₂`.
  * `cases` / `destruct`: divide uma hipótese indutiva (`Bool`, `A ∨ B`, `Nat`, `List`) em todos os seus construtores.
  * `induction`: igual a `cases`, mas gera automaticamente uma **Hipótese de Indução (`ih`)** nos ramos recursivos.
  * `rw` / `rewrite`: substitui usando uma igualdade `h : a = b` (`rw [h]` troca `a` por `b`; `rw [← h]` ou `rewrite <- H.` faz o sentido inverso).
  * `simpl` / `simp`: `simpl` (Rocq) reduz definições recursivas por cálculo direto; `simp` (Lean 4) aplica repetidamente uma base de lemas marcados `@[simp]` até atingir forma normal confluente [20, 24].
* **Decisores Lineares (`lia` no Rocq / `omega` no Lean 4):** Algoritmos completos de decisão para **Aritmética Linear Inteira** (Aritmética de Presburger, via teste de Omega / eliminação de Fourier–Motzkin), gerando automaticamente os passos válidos no núcleo para sistemas de inequações em `Nat` e `Int` [20, 24].
* **Busca Automática (`auto` / `eauto` no Rocq; `aesop` no Lean 4):** Motores de busca em árvore sobre bancos configuráveis de regras (`Hint Resolve` / `@[aesop]`).
* **Pontes Certificadas (`Sledgehammer` e `bv_decide`):**
  * **Sledgehammer (Isabelle/HOL):** Traduz a meta atual + lemas da biblioteca para TPTP/SMT-LIB, chama Vampire, E Prover, Z3 e cvc5 em paralelo, descobre os poucos lemas usados e reconstrói uma prova LCF interna via `metis`/`meson`/`smt` [5].
  * **`bv_decide` (Lean 4):** Converte expressões em `BitVec 32`/`64` ou `Bool` para DIMACS CNF, chama o solucionador SAT **CaDiCaL** para obter um certificado **LRAT**, e verifica o certificado LRAT por reflexão diretamente no núcleo do Lean 4 [5, 23]!

---

## 1. Traço Completo Passo a Passo de um Estado de Prova (`Γ ⊢ G`)

Acompanhe como cada linha de tática transforma o quadro `Γ ⊢ G` no Lean 4 ao provar `(P → Q) → (Q → R) → P → R`:

```lean
theorem imp_trans (P Q R : Prop) : (P → Q) → (Q → R) → P → R := by
  intro hpq
  intro hqr
  intro hp
  apply hqr
  apply hpq
  exact hp
```

| Linha Executada | Estado de Prova Resultante (`Γ ⊢ G`) | O que aconteceu |
| :--- | :--- | :--- |
| *(Início)* | `P Q R : Prop ⊢ (P → Q) → (Q → R) → P → R` | Alvo inicial |
| `intro hpq` | `..., hpq : P → Q ⊢ (Q → R) → P → R` | Move `P → Q` para o contexto |
| `intro hqr` | `..., hpq : P → Q, hqr : Q → R ⊢ P → R` | Move `Q → R` para o contexto |
| `intro hp` | `..., hpq : P → Q, hqr : Q → R, hp : P ⊢ R` | Move `P` para o contexto; falta provar `R` |
| `apply hqr` | `..., hpq : P → Q, hqr : Q → R, hp : P ⊢ Q` | Como `hqr : Q → R`, para provar `R` basta provar `Q`! |
| `apply hpq` | `..., hpq : P → Q, hqr : Q → R, hp : P ⊢ P` | Como `hpq : P → Q`, para provar `Q` basta provar `P`! |
| `exact hp` | *(No goals)* | `hp : P` fecha o alvo! |

### Tabela Rápida de Equivalência: Rocq vs. Lean 4

| Ação na Prova | Rocq (`Ltac`) | Lean 4 |
| :--- | :--- | :--- |
| Introduzir variáveis/hipóteses | `intros x H.` | `intro x h` (ou `rintro`) |
| Fechar alvo com termo exato | `exact H.` | `exact h` |
| Aplicar lema de trás para frente | `apply L.` | `apply l` |
| Igualdade por cálculo direto | `reflexivity.` | `rfl` |
| Análise de casos mantendo equação | `destruct x eqn:E.` | `cases h : x with \| ...` |
| Indução estrutural | `induction l as [\| x xs IH].` | `induction l with \| nil => ... \| cons x xs ih => ...` |
| Reescrita por igualdade | `rewrite H.` / `rewrite <- H.` | `rw [h]` / `rw [← h]` |
| Redução / Simplificação | `simpl.` / `autorewrite` | `dsimp` / `simp [defs]` |
| Aritmética linear inteira | `lia.` | `omega` |
| Busca automática | `auto.` / `eauto.` | `aesop` |
| *Bit-blasting* certificado | *(via SMTCoq)* | `bv_decide` |

---

## 2. Exemplos Lado a Lado: Táticas, `omega`/`lia` e `bv_decide`

### Em Lean 4 (`induction` + `simp` + `omega` + `bv_decide`)
```lean
import Std.Tactic.BVDecide

-- 1. Propriedade de listas combinando indução, simp e omega
theorem length_append_rev {α : Type} (xs ys : List α) :
    (xs ++ ys).reverse.length = xs.length + ys.length := by
  induction xs with
  | nil => simp
  | cons x xs ih =>
    simp [List.reverse_cons, ih]
    omega

-- 2. Truque clássico de troca por XOR em 32 bits verificado via CaDiCaL + LRAT!
theorem bv_swap_xor (x y : BitVec 32) :
    let x1 := x ^^^ y
    let y1 := x1 ^^^ y
    let x2 := x1 ^^^ y1
    x2 = y ∧ y1 = x := by
  bv_decide

-- 3. Identidade bit-twiddling (x &&& (x - 1) == 0 quando x e potencia de 2):
theorem bv_pow2_mask (x : BitVec 32) (h : x = 16#32) :
    (x &&& (x - 1#32)) = 0#32 := by
  bv_decide
```

### Em Rocq (`induction` + `simpl` + `lia`)
```coq
Require Import Coq.Lists.List Coq.Arith.PeanoNat Coq.micromega.Lia.
Import ListNotations.

Theorem length_app_rev : forall (A : Type) (xs ys : list A),
  length (rev (xs ++ ys)) = length xs + length ys.
Proof.
  intros A xs ys.
  induction xs as [| x xs' IH].
  - simpl. rewrite length_rev. reflexivity.
  - simpl. rewrite length_app, IH. simpl. lia.
Qed.
```
Observe o ganho da automação linear: sem `lia` / `omega`, o passo final exigiria invocar manualmente `Nat.add_succ` e associatividade da soma; com `lia`/`omega`, o decisor linear gera o termo de prova válido aceito pelo núcleo [20, 24].

---

## 3. Como `Sledgehammer` e `bv_decide` Funcionam Sem Violar o Kernel

```mermaid
sequenceDiagram
    autonumber
    participant User as "Prova em Lean 4 / Isabelle"
    participant Bridge as "Ponte (bv_decide / Sledgehammer)"
    participant Ext as "Motor Externo (CaDiCaL / Vampire / Z3)"
    participant Kernel as "Núcleo Lógico (Lean / LCF)"

    User->>Bridge: Meta difícil (ex: BitVec 32 ou FOL)
    Bridge->>Ext: Traduz meta negada para DIMACS CNF ou TPTP
    Ext-->>Bridge: Retorna Certificado (Prova LRAT ou Lista de Lemas)
    Bridge->>Kernel: Verifica LRAT / reconstrói prova LCF interna (metis)
    Kernel-->>User: Meta fechada mantendo 100% da garantia na TCB mínima!
```

* **Por que isso é revolucionário?** O CaDiCaL tem dezenas de milhares de linhas de C++ otimizado; o Vampire e o Z3 têm centenas de milhares. Mas nenhum deles entra na TCB!
  * No **`bv_decide`** do Lean 4, um pequeno verificador provado correto *dentro do próprio Lean* confere se o certificado **LRAT** devolvido pelo CaDiCaL realmente deriva a cláusula vazia a partir da fórmula em `BitVec`. Se o CaDiCaL tivesse um bug, o verificador LRAT rejeitaria o certificado na hora [5, 23]!
  * No **Sledgehammer** do Isabelle, o Z3/Vampire devolve *apenas os nomes dos 3 ou 4 lemas* usados; o Isabelle então chama provadores internos LCF (`metis`, `meson`, `blast`) passando só aqueles poucos lemas para gerar uma derivação `thm` genuína dentro do núcleo [5].

---

## 4. A Armadilha Nº 1 em Indução: Esquecer de Generalizar (`revert` / `generalize dependent`)

Considere uma função rápida de inverter lista usando um acumulador `acc`:
```lean
def revAcc {α : Type} : List α → List α → List α
  | [], acc => acc
  | x :: xs, acc => revAcc xs (x :: acc)
```
Se você tentar provar `revAcc xs acc = xs.reverse ++ acc` chamando **`induction xs` diretamente** com `acc` fixo no contexto, a Hipótese de Indução (`ih`) fica presa ao mesmo `acc` (`revAcc xs acc = xs.reverse ++ acc`)! Porém, na chamada recursiva, o argumento muda para `(x :: acc)` — então `ih` não casa!

**A solução obrigatória:** generalize `acc` (`revert acc` ou `induction xs generalizing acc` no Lean 4; `generalize dependent acc.` no Rocq) **antes** da indução:
```lean
theorem revAcc_eq {α : Type} (xs acc : List α) :
    revAcc xs acc = xs.reverse ++ acc := by
  induction xs generalizing acc with
  | nil => simp [revAcc]
  | cons x xs ih =>
    simp [revAcc, ih (x :: acc)]  -- Agora ih vale para QUALQUER acumulador, inclusive (x :: acc)!
```

---

## Armadilhas Comuns

1. **Usar `simp [*]` indiscriminadamente em contextos grandes:** Simplificar com *todas* as hipóteses locais pode gerar loops infinitos de reescrita se houver uma igualdade do tipo `h : x = f x`. Prefira `simp [lema1, lema2]` ou `simp only [...]` para manter provas rápidas e estáveis.
2. **Esquecer `generalizing` / `generalize dependent` antes de `induction`:** Sempre generalize acumuladores, índices variáveis ou estados que mudam nas chamadas recursivas [20, 24].
3. **Confundir `rfl` / `reflexivity` com reescrita lógica:** `rfl` só funciona quando os dois lados reduzem computacionalmente à mesma forma; igualdades vindas de hipóteses `h : a = b` exigem `rw [h]` ou `omega`.

---

## Roteiro de Laboratório

1. Em **Lean 4** ou **Rocq**, demonstre `app_assoc`, `rev_involutive` e `revAcc_eq` usando `induction ... generalizing` / `generalize dependent` [20, 24].
2. Pegue uma desigualdade aritmética com 4 variáveis inteiras e compare o esforço de prová-la manualmente com lemas da biblioteca padrão vs. uma única chamada a `omega` (Lean 4) ou `lia` (Rocq).
3. Em Lean 4, importe `Std.Tactic.BVDecide` e prove duas identidades de *bit-twiddling* de 32 ou 64 bits, rodando `#print axioms` ao final para comprovar que `bv_decide` manteve a TCB limpa [5, 23].

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Artigo](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
