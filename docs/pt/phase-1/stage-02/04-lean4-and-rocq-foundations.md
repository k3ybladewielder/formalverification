# 04 — Fundamentos Práticos em Lean 4 e Rocq

[Índice do Estágio](./README.md) | [Anterior: 03 — Programação Funcional e Curry–Howard](./03-functional-programming-and-curry-howard.md) | [Próxima Fase: Estágio 03 — Solucionadores SAT e SMT →](../../phase-2/stage-03/README.md)

---

No Módulo 03 vimos que provar teoremas pelo Isomorfismo de Curry–Howard significa construir funções tipadas puros-sangue. Para teoremas pequenos como `(A → B) → A → B`, escrever o termo `fun f ha => f ha` à mão é fácil. Mas tente escrever manualmente, sem ajuda interativa, o termo $\lambda$ bruto que prova `reverse (reverse xs) = xs` para qualquer lista! Ele teria dezenas de eliminadores de igualdade e recursões aninhadas ilegíveis.

É por isso que assistentes de prova modernos (**Lean 4** e **Rocq Prover**) oferecem o **Modo de Táticas**: em vez de escrever o termo-prova inteiro de cabeça, você conversa passo a passo com o verificador — olhando para o que você *tem* (hipóteses) e o que falta *provar* (objetivo / *goal*) — enquanto o assistente constrói o termo $\lambda$ gigante nos bastidores e o valida no núcleo confiável [20, 24].

---

## Conceitos e Terminologia

* **Lean 4:** linguagem funcional pura e assistente de provas moderno baseado em teoria de tipos dependentes, gerenciado por **`elan`** (instalador de versões do compilador) e **`lake`** (ferramenta de build de projetos), com integração em tempo real no VS Code (`leanprover.lean4`) [20, 36].
* **Rocq Prover (ex-Coq):** assistente de provas clássico baseado no Cálculo de Construções Indutivas (CIC), base da famosa série *Software Foundations* [24, 37].
* **Igualdade Definicional vs. Proposicional (`=`):**
  * **Definicional:** dois termos são iguais simplesmente executando/reduzindo definições (ex.: `2 + 2` e `4`, ou `myAppend [] ys` e `ys`). A tática `rfl` (Lean) ou `reflexivity` (Rocq) fecha isso instantaneamente!
  * **Proposicional (`a = b`):** igualdade que exige prova por passos lógicos ou indução (ex.: `n + 0 = n` quando `n` é uma variável simbólica desconhecida).
* **Modo de Táticas (`by` em Lean 4 / `Proof. ... Qed.` em Rocq):** modo interativo onde comandos chamados **táticas** transformam ou dividem o objetivo atual até não restar nenhum sub-objetivo aberto (`No goals`).
* **Infoview / Goal Buffer:** painel lateral do editor que mostra, exatamente na linha onde seu cursor está, suas hipóteses atuais e o objetivo (`⊢`) que falta provar.
* **`sorry` (Lean) / `Admitted` (Rocq):** comando "trapaça" que finge que um teorema foi provado, permitindo continuar compilando o arquivo com um aviso amarelo. **Estritamente proibido** em entregas finais verificadas!

---

## 1. Instalação Passo a Passo (Lean 4 ou Rocq)

Escolha **um** ecossistema principal para toda a trilha (os conceitos transferem 1-para-1 entre ambos) [20, 24, 36]:

### Via A — Lean 4 (Recomendada para automação moderna)
1. **Instale o `elan` (Linux/macOS):**
   ```bash
   curl https://raw.githubusercontent.com/leanprover/elan/master/elan-init.sh -sSf | sh
   ```
   *(No Windows, baixe e execute `elan-init.exe` no site oficial `lean-lang.org`.)*
2. **Instale a extensão no VS Code:** abra o VS Code, procure por **`lean4`** (`leanprover.lean4`) e instale.
3. **Crie seu projeto da Fase 1:**
   ```bash
   lake new fase1_lean
   cd fase1_lean
   code .
   ```
   Abra `Main.lean` (ou crie `Fase1.lean`). Clique em `Ctrl+Shift+P` $\to$ `Lean 4: Toggle InfoView` para fixar o painel direito.

### Via B — Rocq Prover (Referência clássica de *Software Foundations*)
1. **Instale via `opam` (gerenciador OCaml):**
   ```bash
   opam install coq coqide
   ```
   Ou instale a extensão **VsCoq** no VS Code.
2. **Baixe *Software Foundations* Vol. 1 (*Logical Foundations*) [24]:**
   Extraia os arquivos (`Basics.v`, `Induction.v`, `Lists.v`, `Logic.v`) e rode `make` no terminal para gerar os `.vo` iniciais.

---

## 2. Como Ler a *Infoview* e Dominar as 7 Táticas Essenciais

Quando você posiciona o cursor dentro de uma prova, a **Infoview** (ou *Goal buffer* no Rocq) tem exatamente esta cara:

```text
1 goal                  <-- Quantos casos ainda faltam provar
α : Type                <-- Hipótese: um tipo genérico α
xs ys zs : List α       <-- Hipóteses: três listas disponíveis no contexto
ih : myAppend xs ys = ... <-- Hipótese indutiva (no passo recursivo)
⊢ myAppend (xs ++ ys) zs = myAppend xs (ys ++ zs)   <-- O OBJETIVO (depois de ⊢)
```

Tudo que está **acima** do símbolo `⊢` (*turnstile*, leia "falta provar") são ferramentas já disponíveis na sua mão; tudo que está **abaixo/à direita** de `⊢` é o alvo que você precisa transformar ou fechar.

### Guia Exato das 7 Táticas Básicas

| Tática (Lean 4 / Rocq) | O que faz na *Infoview* / *Goal buffer* | Quando usar |
| :--- | :--- | :--- |
| **`intro x` / `intros x`** | Move uma hipótese `A → ...` ou quantificador `∀ x, ...` do alvo (`⊢`) para cima da linha (como variável local). | Sempre que o alvo começar com `∀` ou `→`. |
| **`rfl` / `reflexivity`** | Fecha o alvo `a = b` se ambos os lados forem iguais após redução definicional. | Quando os dois lados de `=` já são idênticos (`x = x`, `0 + n = n`). |
| **`exact h` / `exact h`** | Fecha o alvo imediatamente se você já tiver uma hipótese `h` com o tipo exato pedido abaixo de `⊢`. | Quando a resposta pronta já está nas hipóteses. |
| **`cases h` / `destruct h`** | Quebra um valor ou hipótese nos seus construtores (`A ∧ B` vira `ha` e `hb`; `A ∨ B` abre 2 sub-objetivos). | Para abrir `∧`, `∨`, `∃`, `Bool` ou `Option`. |
| **`induction xs` / `induction xs`** | Abre 2 sub-objetivos (caso base `[]` e passo `x :: xs'` com hipótese `ih` pronta acima de `⊢`). | Quando `rfl`/`simp` trava por causa de variável no argumento recursivo. |
| **`rw [h]` / `rewrite h`** | Se `h : A = B`, substitui todo `A` no alvo por `B` (use `rw [← h]` ou `rewrite <- h` para substituir `B` por `A`). | Para aplicar igualdades conhecidas ou a hipótese indutiva `ih`. |
| **`simp [fn]` / `simpl`** | Executa/simplifica chamadas de funções recursivas e aplica lemas básicos automaticamente (`simp` fecha o alvo se ficar trivial). | Para expandir definições (`myAppend`, `add`) e limpar equações. |

---

## 3. Diagnóstico dos 4 Erros Mais Comuns de Iniciantes

1. **`type mismatch: expected n + 0 = n, got ...` ou `rfl` falha em `add n 0 = n`:**
   * *Causa:* se `add` faz recursão no **1.º argumento** (`match x with | 0 => y | k+1 => ...`), então `add 0 n` reduz para `n` imediatamente por `rfl`, mas `add n 0` **não** reduz porque `n` é simbólico!
   * *Solução:* use `induction n` sobre o argumento em que a função faz `match`.
2. **Erro de `induction` deixando outras variáveis presas (`generalizing`):**
   * *Causa:* ao tentar provar `add n m = add m n`, se você fez `intro n m` antes de chamar `induction` em um teorema onde `m` precisava variar dentro da hipótese indutiva, `ih` fica presa ao `m` antigo.
   * *Solução:* declare um lema auxiliar `add_succ : add n (m + 1) = (add n m) + 1` primeiro, ou use `induction n generalizing m` no Lean (`generalize dependent m` no Rocq).
3. **`rw` não encontra o padrão (`tactic 'rewrite' failed, did not find instance of pattern`):**
   * *Causa:* você tem `h : a = b`, mas no objetivo aparece `b`, e não `a`!
   * *Solução:* inverta a direção da reescrita com `rw [← h]` (Lean: digite `\l` + espaço para `←`) ou `rewrite <- h` (Rocq).
4. **Esquecer lema auxiliar em `reverse (reverse xs) = xs`:**
   * *Causa:* ao fazer indução em `xs = x :: xs'`, você chega em `reverse (reverse xs' ++ [x]) = x :: xs'`. Nenhuma tática básica sabe distribuir `reverse` sobre `++`!
   * *Solução:* prove antes o lema `reverse_append : reverse (xs ++ ys) = reverse ys ++ reverse xs`.

---

## 4. Soluções Verificadas do Marco Prático da Fase 1

Abaixo estão **todas** as provas pedidas no Marco da Fase 1 implementadas em **Lean 4** (sem nenhum `sorry`) e a equivalência chave em **Rocq** para você conferir e testar no seu ambiente [20, 24]:

### Solução Completa em Lean 4 (`Fase1.lean`)
```lean
-- 1. Teoremas Proposicionais e de Primeira Ordem
theorem and_comm_prop (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  cases h with
  | intro hp hq => exact ⟨hq, hp⟩

theorem or_comm_prop (P Q : Prop) : P ∨ Q → Q ∨ P := by
  intro h
  cases h with
  | inl hp => exact Or.inr hp
  | inr hq => exact Or.inl hq

theorem contrapositive (P Q : Prop) : (P → Q) → (¬Q → ¬P) := by
  intro hpq hnq hp
  exact hnq (hpq hp)

theorem forall_and_dist {α : Type} (P Q : α → Prop) :
    (∀ x, P x ∧ Q x) ↔ (∀ x, P x) ∧ (∀ x, Q x) := by
  constructor
  · intro h
    exact ⟨fun x => (h x).left, fun x => (h x).right⟩
  · intro h x
    exact ⟨h.left x, h.right x⟩

-- 2. Funções Puras sobre Naturais (Nat)
def myAdd : Nat → Nat → Nat
  | 0, m => m
  | n + 1, m => (myAdd n m) + 1

theorem myAdd_zero (n : Nat) : myAdd n 0 = n := by
  induction n with
  | zero => rfl
  | succ k ih => simp [myAdd, ih]

theorem myAdd_succ (n m : Nat) : myAdd n (m + 1) = (myAdd n m) + 1 := by
  induction n with
  | zero => rfl
  | succ k ih => simp [myAdd, ih]

theorem myAdd_comm (n m : Nat) : myAdd n m = myAdd m n := by
  induction n with
  | zero => simp [myAdd, myAdd_zero]
  | succ k ih => simp [myAdd, ih, myAdd_succ]

-- 3. Funções Puras sobre Listas (List)
def myAppend {α : Type} : List α → List α → List α
  | [], ys => ys
  | x :: xs, ys => x :: myAppend xs ys

def myLength {α : Type} : List α → Nat
  | [] => 0
  | _ :: xs => myLength xs + 1

def myReverse {α : Type} : List α → List α
  | [] => []
  | x :: xs => myAppend (myReverse xs) [x]

theorem myAppend_nil {α : Type} (xs : List α) : myAppend xs [] = xs := by
  induction xs with
  | nil => rfl
  | cons x xs ih => simp [myAppend, ih]

theorem myAppend_assoc {α : Type} (xs ys zs : List α) :
    myAppend (myAppend xs ys) zs = myAppend xs (myAppend ys zs) := by
  induction xs with
  | nil => rfl
  | cons x xs ih => simp [myAppend, ih]

theorem myLength_append {α : Type} (xs ys : List α) :
    myLength (myAppend xs ys) = myLength xs + myLength ys := by
  induction xs with
  | nil => simp [myAppend, myLength]
  | cons x xs ih => simp [myAppend, myLength, ih]; omega

theorem myReverse_append {α : Type} (xs ys : List α) :
    myReverse (myAppend xs ys) = myAppend (myReverse ys) (myReverse xs) := by
  induction xs with
  | nil => simp [myAppend, myReverse, myAppend_nil]
  | cons x xs ih => simp [myAppend, myReverse, ih, myAppend_assoc]

theorem myReverse_reverse {α : Type} (xs : List α) :
    myReverse (myReverse xs) = xs := by
  induction xs with
  | nil => rfl
  | cons x xs ih => simp [myReverse, myReverse_append, ih, myAppend]
```

### Equivalente Chave em Rocq (`fase1.v`)
```coq
Require Import Coq.Lists.List.
Import ListNotations.

Fixpoint my_app {A : Type} (xs ys : list A) : list A :=
  match xs with
  | [] => ys
  | x :: xs' => x :: (my_app xs' ys)
  end.

Fixpoint my_rev {A : Type} (xs : list A) : list A :=
  match xs with
  | [] => []
  | x :: xs' => my_app (my_rev xs') [x]
  end.

Lemma my_app_nil : forall A (xs : list A), my_app xs [] = xs.
Proof.
  intros A xs. induction xs as [| x xs' IH].
  - reflexivity.
  - simpl. rewrite IH. reflexivity.
Qed.

Lemma my_app_assoc : forall A (xs ys zs : list A),
  my_app (my_app xs ys) zs = my_app xs (my_app ys zs).
Proof.
  intros A xs ys zs. induction xs as [| x xs' IH].
  - reflexivity.
  - simpl. rewrite IH. reflexivity.
Qed.

Lemma my_rev_app : forall A (xs ys : list A),
  my_rev (my_app xs ys) = my_app (my_rev ys) (my_rev xs).
Proof.
  intros A xs ys. induction xs as [| x xs' IH].
  - simpl. rewrite my_app_nil. reflexivity.
  - simpl. rewrite IH. rewrite my_app_assoc. reflexivity.
Qed.

Theorem my_rev_rev : forall A (xs : list A), my_rev (my_rev xs) = xs.
Proof.
  intros A xs. induction xs as [| x xs' IH].
  - reflexivity.
  - simpl. rewrite my_rev_app. simpl. rewrite IH. reflexivity.
Qed.
```

---

## Marco Prático da Fase 1 (Checklist Final)

Antes de avançar para o Estágio 03 (Solucionadores SAT e SMT), confirme que você completou de forma independente:
1. Ambiente Lean 4 ou Rocq instalado e rodando sem avisos de `sorry` ou `Admitted`;
2. Todos os teoremas proposicionais e FOL (`and_comm`, `or_comm`, `contrapositive`, `forall_and_dist`) digitados e verificados entendendo cada mudança na *Infoview*;
3. As provas sobre `Nat` (`myAdd_zero`, `myAdd_comm`) e sobre `List` (`myAppend_assoc`, `myLength_append`, `myReverse_reverse`) compilando limpas;
4. Leitura inicial dos capítulos introdutórios de *Theorem Proving in Lean 4* [20] / *Functional Programming in Lean* [36] ou *Logical Foundations* [24].

---

## Referências

* **[20]** *Theorem Proving in Lean 4*.
* **[21]** *Theorem Proving in Lean 4* (PDF Print).
* **[24]** Benjamin C. Pierce et al. — *Software Foundations*.
* **[36]** David Thrane Christiansen — *Functional Programming in Lean* — Next Steps.
* **[37]** *Rocq Books*.
