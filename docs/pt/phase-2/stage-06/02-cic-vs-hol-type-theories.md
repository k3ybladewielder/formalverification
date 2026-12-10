# 02 — Cálculo de Construções Indutivas (Rocq/Lean 4) vs. HOL e Agda

[Índice do Estágio](./README.md) | [Anterior: 01 — Arquitetura LCF e Núcleo Confiável Pequeno](./01-trusted-kernel-and-lcf-architecture.md) | [Próximo: 03 — Táticas, Automação Embarcada e Pontes ATP/SMT](./03-tactics-and-automation-bridges.md)

---

Ao entrar no mundo dos assistentes interativos de provas, você descobre quatro gigantes — **Rocq**, **Lean 4**, **Isabelle/HOL** e **Agda** — e uma dúvida imediata aparece: *"Se todos são provadores interativos, por que o Lean 4 e o Rocq permitem criar tipos que dependem de números (como um vetor `Vec α n` de tamanho exato `n`), enquanto o Isabelle/HOL proíbe isso — e ainda assim o Isabelle/HOL verificou o microkernel de sistema operacional **seL4** inteiro?"*

A resposta está na **fundação matemática** escolhida por cada família: o **Cálculo de Construções Indutivas (CIC)** versus a **Lógica de Ordem Superior simples (HOL)** [5, 20, 23].

---

## Conceitos Fundamentais e Terminologia

* **Cálculo de Construções Indutivas (CIC):** Teoria de tipos dependentes usada pelo **Rocq** e pelo **Lean 4**. Une programação funcional e lógica num só idioma usando três pilares [5, 20]:
  1. **Tipos Dependentes ($\Pi$ e $\Sigma$):**
     * **Tipo $\Pi$ (`(x : A) → P x`):** função cujo tipo de retorno `P x` depende do **valor** do argumento `x` (em linguagens comuns com *generics*, o retorno só pode depender de outro tipo `T`, nunca de um número `n`!).
     * **Tipo $\Sigma$ (`Σ x : A, P x` ou `{ x : A // P x }`):** par dependente carregando um valor `x` **junto** com uma prova de que `x` satisfaz `P x`.
  2. **Tipos Indutivos:** Tipos definidos pelos seus construtores válidos (`Nat`, `List`, `Even`).
  3. **Hierarquia Cumulativa de Universos (`Type 0 : Type 1 : Type 2 ...`):** Se existisse `Type : Type`, surgiria uma contradição lógica (Paradoxo de Girard, análogo ao Paradoxo de Russell: o conjunto de todos os conjuntos que não pertencem a si mesmos). Por isso cada universo vive um degrau abaixo do próximo:

     $$\text{Nat} : \text{Type}_0, \qquad \text{List } \text{Nat} : \text{Type}_0, \qquad \text{List } \text{Type}_0 : \text{Type}_1, \qquad \text{Type}_u : \text{Type}_{u+1}$$

     * **Como ler em português:** `Nat` e `List Nat` moram no nível 0 (`Type 0`); uma lista de tipos (`List Type 0`) precisa morar no nível 1 (`Type 1`); todo universo nível $u$ mora no nível $u + 1$, bloqueando ciclos auto-referenciais.
* **`Prop` vs. `Type` (`Set`):** No Rocq e no Lean 4, afirmações lógicas (`2 + 2 = 4`, `Sorted xs`) moram no universo especial **`Prop`**, enquanto dados executáveis (`Nat`, `List Nat`) moram em **`Type`** (ou `Set` no Rocq) [5, 20]. Na compilação ou extração de código, **tudo em `Prop` é apagado** (zero custo em tempo de execução!).
* ***Proof Irrelevance* (Irrelevância de Prova):** Princípio segundo o qual **como** você provou `P : Prop` não importa — quaisquer duas provas `h1 h2 : P` são idênticas:

  $$\forall (P : \text{Prop})\, (h_1\, h_2 : P).\; h_1 = h_2$$

  * **Como ler em português:** Para toda proposição $P$ em `Prop`, duas demonstrações diferentes $h_1$ e $h_2$ de $P$ são consideradas iguais.
  * **Diferença Lean 4 vs. Rocq:** No **Lean 4**, *proof irrelevance* é nativa e definicional no núcleo (`rfl` prova `h1 = h2`!). No **Rocq**, ela não é definicional no `Prop` clássico (exigindo axioma opcional ou o universo `SProp`) [5, 20, 23].
* ***Large Elimination* (Restrição `Prop` $\to$ `Type`):** Como `Prop` é apagado em execução e duas provas são indistinguíveis, o CIC **proíbe** abrir uma prova `∃ x, P x` (em `Prop`) para extrair um número `Nat` (em `Type`). Para isso usamos subtipos `{ x : Nat // P x }` em `Type`.
* **HOL (*Higher-Order Logic* / Teoria de Tipos Simples de Church):** Fundação clássica do **Isabelle/HOL**. Não possui tipos dependentes nem universos infinitos; oferece tipos simples polimórficos (`'a list`), funções totais clássicas e **classes de tipos** (*type classes*) [5].
* **Isar (*Intelligible Semi-Automated Reasoning*):** Linguagem declarativa do Isabelle/HOL pensada para ler como demonstração matemática estruturada (`assume ... have ... show ...`) [5].
* **Agda:** Assistente construtivo baseado na Teoria de Tipos de Martin-Löf (MLTT), sem linguagem separada de táticas: o usuário escreve diretamente funções recursivas com ***pattern matching* dependente** [5].

---

## 1. Comparação Técnica dos Quatro Grandes Ecossistemas ITP

| Dimensão | Rocq Prover (ex-Coq) | Lean 4 | Isabelle / HOL | Agda |
| :--- | :--- | :--- | :--- | :--- |
| **Fundação Lógica** | CIC (Intuicionista por padrão; clássica opcional) [5, 24] | CIC + *proof irrelevance* nativa em `Prop` + `Classical.choice` [20, 23] | **HOL** (Lógica clássica de ordem superior + tipos simples + *locales*) [5] | Teoria de Tipos de Martin-Löf (Intuicionista; *pattern matching* dependente) [5] |
| **Estilo Principal** | Táticas imperativas (`Ltac`/`Ltac2`) + *SSReflect* [24, 37] | Táticas estruturadas + metaprogramação higiênica [20, 23] | Declarativo (**Isar**) + táticas + **Sledgehammer** [5] | Termos diretos com *holes* interativos (`?`), sem táticas [5] |
| **Extração / Compilação** | Extração para OCaml / Haskell / Scheme | Linguagem própria compilada para C nativo (*self-hosted*) [23, 36] | Geração de código para SML, OCaml, Haskell, Scala | Compila via GHC (Haskell) ou JS |
| **Livros de Referência** | *Software Foundations* Vols. 1–6 [24, 37] | *Theorem Proving in Lean 4*, *Functional Programming in Lean* [20, 21, 36] | *Concrete Semantics* (Nipkow & Klein) | *Programming Language Foundations in Agda (PLFA)* [5] |
| **Marcos Industriais** | Compilador **CompCert**, lógica concorrente **Iris** (*RustBelt*) [5, 24] | **`mathlib`**, **SymM** e **Anneal** (Google p/ Rust `unsafe`), **AlphaProof** [5, 23, 27] | Microkernel **seL4**, verificação de protocolos e hardware [5] | Teoria das linguagens, Cubical Agda [5] |

---

## 2. Exemplos de Código Lado a Lado: CIC (Rocq / Lean 4) vs. HOL (Isabelle) vs. Agda

### Exemplo A: Prova Indutiva $n + 0 = n$ nos 4 Sistemas

* **Em Rocq (CIC — Táticas `Ltac`):**
  ```coq
  Theorem add_n_0 : forall n : nat, n + 0 = n.
  Proof.
    intros n. induction n as [| n' IH].
    - reflexivity.
    - simpl. rewrite IH. reflexivity.
  Qed.
  ```
* **Em Lean 4 (CIC — Táticas + `simp`):**
  ```lean
  theorem add_n_0 (n : Nat) : n + 0 = n := by
    induction n with
    | zero => rfl
    | succ n' ih => simp [Nat.add_succ, ih]
  ```
* **Em Isabelle/HOL (HOL — Estilo Declarativo Isar):**
  ```isabelle
  lemma add_n_0: "(n::nat) + 0 = n"
  proof (induction n)
    case 0
    then show ?case by simp
  next
    case (Suc n)
    then show ?case by simp
  qed
  ```
* **Em Agda (MLTT — *Pattern Matching* Dependente Direto):**
  ```agda
  add-n-0 : ∀ (n : ℕ) → n + 0 ≡ n
  add-n-0 zero    = refl
  add-n-0 (suc n) = cong suc (add-n-0 n)
  ```

### Exemplo B: *Proof Irrelevance* e `Prop` vs. `Type` no Lean 4
Veja na prática a diferença entre `Prop` e `Type` (subtipos):
```lean
-- 1. Proof irrelevance nativa em Prop: quaisquer duas provas sao identicas para o kernel!
theorem two_proofs_equal (P : Prop) (h1 h2 : P) : h1 = h2 := rfl

-- 2. ERRO (Large Elimination): tentar extrair Nat (Type) de Exists (Prop) falha!
-- def bad_extract (h : ∃ n : Nat, n > 5) : Nat := match h with | ⟨n, _⟩ => n

-- 3. CORRETO: usar Subtype { n : Nat // n > 5 } (que mora em Type, carregando o dado + prova!)
def safe_extract (x : { n : Nat // n > 5 }) : Nat := x.val
```
Quando compilado para código nativo em C, `x.val` é um simples `Nat`, e a prova `x.property : n > 5` é **100% apagada**!

---

## 3. O Compromisso de Design: `Vec α n` (CIC) vs. `'a list` + Hipótese (HOL)

No CIC (Lean 4 / Rocq / Agda), podemos colocar o comprimento dentro do tipo:
```lean
inductive Vec (α : Type) : Nat → Type where
  | nil  : Vec α 0
  | cons : α → Vec α n → Vec α (n + 1)

def safeHead {α : Type} {n : Nat} : Vec α (n + 1) → α
  | .cons x _ => x   -- Nao precisa de caso nil: Vec α 0 e impossivel aqui!
```
Já no **Isabelle/HOL**, tipos dependentes não existem — escrevemos `hd :: "'a list ⇒ 'a"` junto com a pré-condição lógica `xs ≠ []` (ou `length xs > 0`).
* **Por que HOL escolheu não ter `Vec α n`?** Sem tipos dependentes, traduzir metas HOL para Lógica de Primeira Ordem é direto e limpo, tornando o **Sledgehammer** absurdamente eficaz com Vampire, E Prover e Z3 [5].
* **Por que até usuários de Lean 4 e Rocq evitam `Vec α n` em algoritmos grandes?** Em *Software Foundations Vol. 3* [24], listas indexadas (`Vec α (n + m)` vs. `Vec α (m + n)`) exigem reescrever provas dentro dos tipos (*heterogeneous equality* / `HEq`). Separar `List α` (em `Type`) de `xs.length = n` (em `Prop`) costuma dar 10x menos atrito!

---

## 4. Adoção Industrial Contemporânea em Escala

* **Rocq (CompCert & Iris):** Compilador C otimizador verificado ponta a ponta (**CompCert**) e verificação de bibliotecas concorrentes de Rust (**Iris / RustBelt**) [5, 24].
* **Isabelle/HOL (seL4):** Microkernel de sistema operacional provado funcionalmente correto até o binário [5].
* **Lean 4 (`mathlib`, SymM, Anneal, AlphaProof):** Biblioteca matemática `mathlib`, ferramentas industriais da Google (**SymM** e **Anneal** para verificar código **`unsafe` em Rust**) e sistemas neuro-simbólicos como o **AlphaProof** [5, 23, 27].

---

## Armadilhas Comuns

1. **Tentar retornar dados (`Type`) abrindo uma prova (`Prop`):** Use subtipos `{ x : A // P x }` (Sigma em `Type`) quando precisar do valor em runtime [20].
2. **Ignorar qual argumento dirige a recursão (`0 + n` vs. `n + 0`):** Um lado fecha por `rfl`, o outro exige `induction`!
3. **Abusar de `Vec α n` cedo demais:** Comece com `List α` + predicados em `Prop` sempre que o comprimento variar dinamicamente [24].

---

## Roteiro de Laboratório

1. Escolha o ecossistema principal para as Semanas 11 e 12 (**Lean 4** ou **Rocq**) [36].
2. Em **Lean 4**: complete os capítulos de táticas, tipos indutivos e indução em *Theorem Proving in Lean 4* [20] e exercícios de *Mathematics in Lean* [23, 36]. Em **Rocq**: complete `IndProp.v`, `Maps.v` e `Imp.v` / início do Vol. 3 em *Software Foundations* [24, 37].
3. Implemente `safeHead` e `append` usando `Vec α n` vs. `List α` + `xs.length > 0` e observe na prática o custo de igualdade dependente (`n + m = m + n`).

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[21]** Theorem Proving in Lean 4 (PDF Print) ([PDF](http://anggtwu.net/snarf/https/lean-lang.org/theorem_proving_in_lean4/print.pdf))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Artigo](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
* **[27]** Theorem Proving in Industry with Lean ([Apresentação](https://lean-lang.org/presentations/20260604_DFMD/))
* **[36]** Next Steps - Functional Programming in Lean ([Livro](https://lean-lang.org/functional_programming_in_lean/Next-Steps/))
* **[37]** Rocq Books ([Lista](https://rocq-prover.org/books))
