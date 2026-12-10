# 04 — Marco Prático: Ordenação e Estruturas de Dados Verificadas

[Índice do Estágio](./README.md) | [Anterior: 03 — Táticas, Automação Embarcada e Pontes ATP/SMT](./03-tactics-and-automation-bridges.md) | [Próxima Fase: Estágio 07 — Sistemas de Transição e Lógicas Temporais →](../../phase-3/stage-07/README.md)

---

Suponha que você implementou `sort(xs)` e provou formalmente `Sorted (sort xs)` ("a lista devolvida está em ordem crescente"). O chefe de engenharia revisa o seu código e descobre um problema hilário e catastrófico: uma função bugada `def sort_fake (xs : List Nat) := []` **satisfaz 100% o teorema `Sorted []`**!

Para garantir que um algoritmo de ordenação realmente funciona — sem apagar elementos, duplicar números nem inventar dados —, precisamos de uma **especificação completa por duas propriedades independentes**: `Sorted` **e** `Permutation` [24]. Este é o **Marco Final da Fase 2 (Semana 12)**: entregar em **Lean 4** ou **Rocq**, sem nenhum `sorry` / `Admitted` nem axiomas extras, a prova formal completa de um algoritmo de ordenação (*Insertion Sort* ou *Merge Sort*) ou de uma Árvore Binária de Busca (BST) [24].

---

## Conceitos Fundamentais e Terminologia

* **Especificação Completa de Ordenação (`Sorted` + `Permutation`):** Para qualquer `sort : List Nat → List Nat` e toda lista de entrada `xs`:
  1. **Ordenação (`Sorted (sort xs)`):** Todo par consecutivo está em ordem não-decrescente ($x \le y$).
  2. **Permutação (`Perm xs (sort xs)`):** A saída contém exatamente os mesmos elementos com as mesmas quantidades (multiconjunto preservado) que a entrada `xs` [24].
* **Predicado Indutivo (`inductive` / `Inductive`):** Em vez de definir "estar ordenado" por uma função booleana cheia de `if`s, definimos a propriedade listando suas regras lógicas de construção (`nil`, `single`, `cons`). Isso libera **indução sobre a derivação da prova** (*rule induction*), deixando os casos muito mais limpos [20, 24].
* **Invariante de Representação (*Representation Invariant*):** Propriedade estrutural interna que define quando uma estrutura de dados é válida (por exemplo, numa BST, todas as chaves à esquerda são menores que a raiz e todas à direita são maiores) e que precisa ser assumida na entrada e preservada na saída de toda operação pública [24].
* **Indução Bem-Fundada (`termination_by`):** Enquanto *Insertion Sort* faz recursão estrutural no construtor `x :: xs` (sempre encurta 1 elemento), algoritmos que dividem ao meio como *Merge Sort* exigem provar terminação por uma métrica decrescente explícita (`xs.length`).

---

## 1. Anatomia Formal de `Sorted` e `Perm` (Traduzida para Português)

Seguindo *Software Foundations Vol. 3: Verified Functional Algorithms* [24], definimos `Sorted` por três regras:

$$\frac{}{\text{Sorted}([])} \qquad \frac{}{\text{Sorted}([x])} \qquad \frac{x \le y \qquad \text{Sorted}(y :: l)}{\text{Sorted}(x :: y :: l)}$$

* **Como ler em português:**
  1. A lista vazia `[]` está ordenada.
  2. Qualquer lista de 1 único elemento `[x]` está ordenada.
  3. Se $x \le y$ **e** a lista `y :: l` já está ordenada, então colocar `x` na frente (`x :: y :: l`) produz uma lista ordenada.
* **Exemplo concreto:** Para `[1, 3, 5]`: `[5]` é `Sorted.single 5`; como $3 \le 5$, `[3, 5]` é `Sorted.cons`; como $1 \le 3$, `[1, 3, 5]` é `Sorted.cons`!

E definimos `Perm` ($\approx$, "é permutação de") por quatro regras:

$$\frac{}{[] \approx []} \qquad \frac{l_1 \approx l_2}{x :: l_1 \approx x :: l_2} \qquad \frac{}{x :: y :: l \approx y :: x :: l} \qquad \frac{l_1 \approx l_2 \quad l_2 \approx l_3}{l_1 \approx l_3}$$

* **Como ler em português:**
  1. `[]` é permutação de `[]`.
  2. Se `l₁` é permutação de `l₂`, adicionar o mesmo `x` na cabeça de ambas preserva a permutação (`skip`).
  3. Trocar os dois primeiros elementos adjacentes `x` e `y` preserva a permutação (`swap`).
  4. Transitividade (`trans`): se `l₁ ≈ l₂` e `l₂ ≈ l₃`, então `l₁ ≈ l₃`.
* **Exemplo concreto:** `[3, 1, 2]` $\approx$ `[1, 3, 2]` (por `swap` na cabeça) e `[1, 3, 2]` $\approx$ `[1, 2, 3]` (por `skip 1` seguido de `swap 3 2`); logo por `trans`, `[3, 1, 2] ≈ [1, 2, 3]`!

```mermaid
flowchart LR
    IN["Lista de Entrada xs"] --> SORT["Insertion Sort (insert + isort)"]
    SORT --> OUT["Lista de Saída (isort xs)"]
    OUT --> P1["Teorema 1: Sorted (isort xs)"]
    IN & OUT --> P2["Teorema 2: Perm xs (isort xs)"]
    P1 & P2 -->|"Zero sorry / Zero Admitted"| THM["Correção Funcional Completa (isort_correct)"]
```

---

## 2. Prova Passo a Passo Comentada: *Insertion Sort* em Lean 4 (Zero `sorry`)

Abaixo está o módulo **auto-contido** completo em **Lean 4** (compila direto sem pacotes externos!) [20]. Leia os comentários passo a passo — especialmente o caso crítico em `insert_sorted` onde precisamos saber o que `insert x (y :: z :: ys)` produz quando `x > y`:

```lean
-- Predicado indutivo: lista ordenada em ordem nao-decrescente
inductive Sorted : List Nat → Prop where
  | nil : Sorted []
  | single (x : Nat) : Sorted [x]
  | cons {x y : Nat} {xs : List Nat} : x ≤ y → Sorted (y :: xs) → Sorted (x :: y :: xs)

-- Relacao indutiva de permutacao
inductive Perm : List Nat → List Nat → Prop where
  | nil : Perm [] []
  | skip (x : Nat) {l l' : List Nat} : Perm l l' → Perm (x :: l) (x :: l')
  | swap (x y : Nat) (l : List Nat) : Perm (x :: y :: l) (y :: x :: l)
  | trans {l₁ l₂ l₃ : List Nat} : Perm l₁ l₂ → Perm l₂ l₃ → Perm l₁ l₃

-- Lema basico: toda lista e permutacao de si mesma (reflexividade)
theorem perm_refl (l : List Nat) : Perm l l := by
  induction l with
  | nil => exact Perm.nil
  | cons x xs ih => exact Perm.skip x ih

-- Implementacao pura do Insertion Sort
def insert (x : Nat) : List Nat → List Nat
  | [] => [x]
  | y :: ys => if x ≤ y then x :: y :: ys else y :: insert x ys

def isort : List Nat → List Nat
  | [] => []
  | x :: xs => insert x (isort xs)

-- Lema 1: Inserir x numa lista ja ordenada preserva a ordenacao
theorem insert_sorted (x : Nat) {xs : List Nat} (h : Sorted xs) :
    Sorted (insert x xs) := by
  -- Inducao na DERIVACAO de Sorted (rule induction!)
  induction h with
  | nil =>
    -- insert x [] = [x], que e Sorted.single x
    exact Sorted.single x
  | single y =>
    simp [insert]
    split
    · next hxy => exact Sorted.cons hxy (Sorted.single y)        -- Caso x <= y: [x, y]
    · next hxy =>
      have hyx : y ≤ x := Nat.le_of_not_ge hxy                  -- Caso x > y: y <= x -> [y, x]
      exact Sorted.cons hyx (Sorted.single x)
  | @cons y z ys hyz hsorted ih =>
    simp [insert]
    split
    · next hxy =>
      -- x <= y e (y :: z :: ys) ja esta ordenada -> x :: y :: z :: ys esta ordenada!
      exact Sorted.cons hxy (Sorted.cons hyz hsorted)
    · next hxy =>
      -- x > y: insert x entra recursivamente em (z :: ys), gerando y :: insert x (z :: ys).
      -- Precisamos saber quem e a nova cabeca de insert x (z :: ys): x ou z?
      have hyx : y ≤ x := Nat.le_of_not_ge hxy
      cases ys with
      | nil =>
        -- Aqui insert x [z] produz [x, z] (se x <= z) ou [z, x] (se x > z)
        simp [insert] at ih ⊢
        split at ih <;> split
        · next hxz _ => exact Sorted.cons hyx ih     -- cabeca e x, e sabemos y <= x
        · contradiction
        · contradiction
        · next _ _ => exact Sorted.cons hyz ih       -- cabeca e z, e sabemos y <= z
      | cons w ws =>
        -- Aqui insert x (z :: w :: ws) produz (x :: ...) ou (z :: ...), ambos com y <= cabeca
        simp [insert] at ih ⊢
        split
        · exact Sorted.cons hyx ih
        · exact Sorted.cons hyz ih

-- Teorema 1: isort sempre devolve uma lista ordenada
theorem isort_sorted (xs : List Nat) : Sorted (isort xs) := by
  induction xs with
  | nil => exact Sorted.nil
  | cons x xs ih => exact insert_sorted x ih

-- Lema 2: insert x xs e uma permutacao de (x :: xs)
theorem insert_perm (x : Nat) (xs : List Nat) : Perm (x :: xs) (insert x xs) := by
  induction xs with
  | nil => exact perm_refl [x]
  | cons y ys ih =>
    simp [insert]
    split
    · exact perm_refl (x :: y :: ys)                  -- Se x <= y, nao moveu nada!
    · -- Se x > y, trocamos x e y na cabeca (swap) e aplicamos skip y com a HI!
      apply Perm.trans (Perm.swap x y ys)
      exact Perm.skip y ih

-- Teorema 2: isort sempre devolve uma permutacao exata da entrada
theorem isort_perm (xs : List Nat) : Perm xs (isort xs) := by
  induction xs with
  | nil => exact Perm.nil
  | cons x xs ih =>
    simp [isort]
    -- Passo 1: x :: xs ~ x :: isort xs (via skip x ih)
    -- Passo 2: x :: isort xs ~ insert x (isort xs) (via insert_perm)
    apply Perm.trans (Perm.skip x ih)
    exact insert_perm x (isort xs)

-- Marco Final: Especificacao Conjunta Completa
theorem isort_correct (xs : List Nat) :
    Sorted (isort xs) ∧ Perm xs (isort xs) :=
  ⟨isort_sorted xs, isort_perm xs⟩

-- Auditoria de TCB: deve confirmar zero sorryAx e zero axiomas customizados!
#print axioms isort_correct
```

Saída esperada ao rodar `lean insertion_sort.lean`:
```text
'isort_correct' does not depend on any axioms
```

---

## 3. Prova Equivalente Completa em Rocq (*Software Foundations Vol. 3*)

No Rocq, usando `Coq.Sorting.Permutation` e `lia` [24]:

```coq
Require Import Coq.Lists.List Coq.Sorting.Permutation Coq.Arith.PeanoNat Coq.micromega.Lia.
Import ListNotations.

Inductive sorted : list nat -> Prop :=
  | sorted_nil : sorted []
  | sorted_1 : forall x, sorted [x]
  | sorted_cons : forall x y l, x <= y -> sorted (y :: l) -> sorted (x :: y :: l).

Fixpoint insert (i : nat) (l : list nat) : list nat :=
  match l with
  | [] => [i]
  | h :: t => if i <=? h then i :: h :: t else h :: insert i t
  end.

Fixpoint sort (l : list nat) : list nat :=
  match l with
  | [] => []
  | h :: t => insert h (sort t)
  end.

Lemma insert_sorted : forall a l, sorted l -> sorted (insert a l).
Proof.
  intros a l H. induction H; simpl.
  - constructor.
  - destruct (Nat.leb_spec a x); constructor; try lia; constructor.
  - destruct (Nat.leb_spec a x).
    + constructor; [lia | constructor; assumption].
    + destruct l as [| z l']; simpl in *.
      * destruct (Nat.leb_spec a y); constructor; try lia; assumption.
      * destruct (Nat.leb_spec a y); constructor; try lia; assumption.
Qed.

Theorem sort_sorted : forall l, sorted (sort l).
Proof.
  induction l; simpl; [constructor | apply insert_sorted; assumption].
Qed.

Lemma insert_perm : forall x l, Permutation (x :: l) (insert x l).
Proof.
  intros x l. induction l as [| y ys IH]; simpl.
  - apply Permutation_refl.
  - destruct (x <=? y).
    + apply Permutation_refl.
    + eapply perm_trans; [apply perm_swap | apply perm_skip; exact IH].
Qed.

Theorem sort_perm : forall l, Permutation l (sort l).
Proof.
  induction l as [| x xs IH]; simpl.
  - apply Permutation_refl.
  - eapply perm_trans; [apply perm_skip; exact IH | apply insert_perm].
Qed.

Theorem insertion_sort_correct : forall l,
  sorted (sort l) /\ Permutation l (sort l).
Proof.
  intro l. split; [apply sort_sorted | apply sort_perm].
Qed.

Print Assumptions insertion_sort_correct.
(* Saída esperada: Closed under the global context *)
```

---

## 4. Alternativa de Marco: Árvore Binária de Busca (BST) Verificada

Caso opte pela trilha de **estrutura de dados funcional** (*SearchTree.v* em *Software Foundations Vol. 3* [24]):
1. Defina `Tree V := leaf | node (left : Tree V) (k : Nat) (v : V) (right : Tree V)`.
2. Defina o **invariante de representação** `BST : Tree V → Prop`: todo nó `node l k v r` satisfaz `ForallT (fun k' _ => k' < k) l`, `ForallT (fun k' _ => k < k') r`, `BST l` e `BST r`.
3. Implemente `lookup`, `insert` e `elements` (travessia *in-order*).
4. Prove sem `sorry`/`Admitted`:
   * `insert_BST`: `BST t → BST (insert k v t)`.
   * `lookup_insert_eq` e `lookup_insert_neq`: `BST t → lookup k (insert k v t) = some v` e preservação para `k' ≠ k`.
   * `elements_sorted`: `BST t → Sorted (keys (elements t))`.

---

## Armadilhas Comuns

1. **Provar apenas `Sorted` e esquecer `Permutation`:** Sem `Perm`, uma função que descarta a entrada inteira passa na prova [24]!
2. **Definir `Sorted` como função booleana `is_sorted : List Nat → Bool` cedo demais:** Em ITPs, definições indutivas (`nil`/`single`/`cons`) tornam a indução na derivação muito mais natural do que desenrolar expressões `if ... && ...` dentro de provas (embora depois você possa provar `is_sorted xs = true ↔ Sorted xs` por reflexão booleana!).
3. **Deixar `sorry`/`Admitted` oculto num lema:** O editor compila sem erro vermelho, mas `#print axioms` acusa `sorryAx`. Audite sempre o arquivo final na linha de comandos (`lean` ou `coqc`).
4. **Tentar `Merge Sort` sem `termination_by`:** Diferente do *Insertion Sort*, `mergeSort` não é estruturalmente recursivo na cauda `xs` — exige definir função de medida (`termination_by xs.length` em Lean 4) e provar que `split` reduz estritamente o comprimento.

---

## Roteiro de Laboratório (Semana 12 — Marco Final da Fase 2)

1. Complete sem lacunas (`sorry`/`Admitted`) nem axiomas extras [24]:
   * **Opção A:** *Insertion Sort* (ou *Merge Sort*) provando `Sorted` + `Permutation`.
   * **Opção B:** Árvore Binária de Busca (`BST`) provando `insert_BST`, `lookup_insert_eq/neq` e `elements_sorted`.
2. Valide na CLI (`lean insertion_sort.lean` / `lake build` ou `coqc insertion_sort.v`) confirmando TCB limpa via `#print axioms` / `Print Assumptions` [20, 24].
3. **Ponte para a Fase 3:** Escreva uma breve síntese comparando os quatro níveis da **Fase 2** (SAT/SMT $\to$ ATP $\to$ *Auto-Active* $\to$ ITP) e identifique quais tipos de sistemas (protocolos concorrentes assíncronos e distribuídos) são mais bem atacados automaticamente via **Model Checking** na **Fase 3 (Estágio 07)** [1, 5].

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
* **[36]** Next Steps - Functional Programming in Lean ([Livro](https://lean-lang.org/functional_programming_in_lean/Next-Steps/))
* **[37]** Rocq Books ([Lista](https://rocq-prover.org/books))
