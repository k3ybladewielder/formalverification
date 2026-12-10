# 03 — Programação Funcional Pura e Isomorfismo de Curry–Howard

[Índice do Estágio](./README.md) | [Anterior: 02 — Algoritmo de Unificação e MGU](./02-unification-and-mgu.md) | [Próximo: 04 — Fundamentos Práticos em Lean 4 e Rocq](./04-lean4-and-rocq-foundations.md)

---

Imagine que você escreveu uma função `ordenar(xs)` e quer provar que ela nunca perde nem duplica elementos. No modelo tradicional, você escreve `ordenar` em C ou Python, e depois precisa traduzir a função manualmente para outro idioma em uma ferramenta externa de lógica — correndo o risco de que a tradução lógica não corresponda exatamente ao código real!

Mas existe uma abordagem usada por ferramentas como **Lean 4** e **Rocq** onde **o mesmo idioma** expressa tanto o algoritmo executável quanto a prova matemática [20, 24]! Como é possível que funções, tuplas e `match` sejam literalmente teoremas lógicos? A chave é o **Isomorfismo de Curry–Howard**: **Proposições são Tipos** e **Provas são Programas puros e totais que habitam esses tipos** [20].

---

## Conceitos e Terminologia

* **Função Pura:** função sem efeitos colaterais (não altera variáveis globais, não grava arquivos, não lê rede) e que possui **transparência referencial**: chamada com os mesmos argumentos, devolve sempre o mesmo valor, podendo ser substituída pelo seu resultado em qualquer expressão.
* **Função Total:** função pura que **sempre termina** em passos finitos para *toda* entrada válida do seu tipo (sem `while True`, sem recursão infinita, sem exceções).
* **Tipo Indutivo:** um tipo definido listando exatamente todos os seus **construtores** (as únicas maneiras legais de criar um valor daquele tipo). Exemplo: `Nat` tem dois construtores: `zero` (o zero) e `succ (k : Nat)` (o sucessor $k + 1$).
* **Recursão Estrutural:** estilo de recursão onde toda chamada recursiva opera sobre uma sub-peça estritamente menor extraída de um construtor (por exemplo, chamar `f k` dentro do ramo `succ k`, ou `f xs` dentro de `x :: xs`). Como todo dado finito tem profundidade finita, a recursão estrutural **termina sempre**.
* **Cobertura Exaustiva e Positividade Estrita:** todo `match` deve cobrir **todos** os construtores do tipo, e nenhum tipo indutivo pode receber a si mesmo em posição negativa (como `inductive Bad | mk : (Bad → False) → Bad`), evitando paradoxos lógicos.
* **Tipo Dependente:** um tipo parametrizado por um **valor** concreto (não apenas por outro tipo). Exemplo: `Vec α n` é o tipo das listas de comprimento *exato* `n : Nat`.
* **Tipo $\Pi$ (Produto Dependente):** escrito `(x : A) → B x` em Lean ou `forall x : A, B x` em Rocq. É o tipo das funções cujo tipo de retorno `B x` depende do valor `x` recebido — correspondendo a $\forall x : A.\, B(x)$ [20].
* **Tipo $\Sigma$ (Soma Dependente):** escrito `Σ x : A, B x` (ou `{ x : A // B x }`). É um par dependente `⟨w, hw⟩` contendo um objeto testemunha `w : A` junto com uma prova `hw : B w` — correspondendo a $\exists x : A.\, B(x)$ [20].

---

## 1. Por que Pureza e Totalidade são Obrigatórias? (O Paradoxo do Loop)

Antes de mapear lógica para tipos, veja o que acontece se tentarmos usar uma linguagem comum (como Python, Java ou Haskell com recursão ilimitada) como provador de teoremas:

```text
-- Se uma linguagem logica permitisse recursao sem prova de terminacao:
def prova_falsa () : False :=
  prova_falsa ()   -- Nunca termina, mas satisfaz o tipo de retorno "False"!
```

Se o verificador aceitasse `prova_falsa` como um valor válido do tipo `False` ($\bot$, o absurdo), qualquer afirmação falsa do universo (`1 == 2`, "não há overflow") passaria a ser "provável"! Além disso, se variáveis pudessem sofrer mutação global entre a linha 1 e a linha 2 da prova, uma premissa provada na linha 1 poderia deixar de ser verdade na linha 2!

Por isso, o núcleo (*kernel*) do Lean 4 e do Rocq impõe rigorosamente [20, 24]:
1. **Imutabilidade e Pureza** (valores não mudam);
2. **Verificação de Terminação** (toda recursão decresce estruturalmente ou por medida bem fundada);
3. **Cobertura Exaustiva** (nenhum caso do `match` pode ficar descoberto).

---

## 2. Construindo Curry–Howard do Zero (Conectivo por Conectivo)

Pense assim: **uma proposição $P$ é um contrato (um tipo); provar $P$ é construir e entregar ao compilador um objeto válido cujo tipo seja $P$**. Se é impossível fabricar qualquer objeto desse tipo (o tipo está *vazio*), a proposição não é provável!

### 1. Implicação ($A \rightarrow B$) = Função (`A → B`)
O que prova *"se $A$, então $B$"?* Uma **função** que aceita qualquer prova `ha : A` como entrada e fabrica uma prova de `B` como saída!
```lean
-- Modus Ponens: se voce tem (A -> B) e tem A, entao voce tem B
def modus_ponens (A B : Prop) (f : A → B) (ha : A) : B :=
  f ha

-- Transitividade: se A -> B e B -> C, entao A -> C (composicao de funcoes!)
def impl_trans (A B C : Prop) (f : A → B) (g : B → C) : A → C :=
  fun ha => g (f ha)
```
**Como ler em português:** "Para provar $A \rightarrow C$, assuma que recebemos uma prova `ha` de $A$; aplicamos `f` para obter $B$, e aplicamos `g` para devolver $C$."

### 2. Conjunção ($A \land B$) = Par / Produto (`And A B` ou `Prod A B`)
Para provar "$A$ **e** $B$", você entrega um **par** `⟨ha, hb⟩` contendo as duas provas! E para *consumir* um par `h : A ∧ B`, extrai `h.left : A` ou `h.right : B`:
```lean
-- Currying lógico: provar (A ∧ B → C) → (A → B → C)
def curry_logic (A B C : Prop) (f : A ∧ B → C) : A → B → C :=
  fun ha hb => f ⟨ha, hb⟩
```
**Passo a passo de como o *type-checker* confere `curry_logic`:**
1. O alvo após receber `f : A ∧ B → C` pede um valor de tipo `A → (B → C)`.
2. `fun ha => ...` introduz `ha : A`, reduzindo o alvo para `B → C`.
3. `fun hb => ...` introduz `hb : B`, reduzindo o alvo para `C`.
4. `⟨ha, hb⟩` constrói um par de tipo `A ∧ B`; aplicando `f`, obtemos exatamente `C`. Conferido!

Em **Rocq**, a mesma ideia usa `fun` e `conj` (`conj ha hb` no lugar de `⟨ha, hb⟩`):
```coq
Definition curry_logic (A B C : Prop) (f : A /\ B -> C) : A -> B -> C :=
  fun ha hb => f (conj ha hb).
```

### 3. Disjunção ($A \lor B$) = Tipo Soma / `Either` (`Or A B`)
Para provar "$A$ **ou** $B$", escolhemos um lado e empacotamos com sua etiqueta: `Or.inl ha` (veio da esquerda) ou `Or.inr hb` (veio da direita). Para *usar* uma hipótese `h : A ∨ B`, fazemos um `match` tratando os dois ramos:
```lean
-- Comutatividade de OU: se temos (A ∨ B), devolvemos (B ∨ A)
def or_swap (A B : Prop) (h : A ∨ B) : B ∨ A :=
  match h with
  | Or.inl ha => Or.inr ha   -- Se veio A da esquerda, colocamos na direita de (B ∨ A)
  | Or.inr hb => Or.inl hb   -- Se veio B da direita, colocamos na esquerda de (B ∨ A)
```

### 4. Verdade ($\top$), Falsidade ($\bot$) e Negação ($\neg A$)
* **$\top$ (`True` / `Unit`):** tipo com **1 construtor** (`True.intro` / `()`). Sempre habitado.
* **$\bot$ (`False` / `Empty`):** um `enum` com **0 construtores**! Não existe nenhuma maneira de construir um valor `False` do nada. Porém, se alguém te entregar um `h : False` impossível, `False.elim h` (ou `match h with` com 0 ramos!) produz qualquer tipo `C` (*Ex Falso Quodlibet*).
* **Negação ($\neg A \triangleq A \rightarrow \text{False}$):** dizer "não $A$" é fornecer uma função que transforma qualquer suposta prova de $A$ numa contradição `False`!
```lean
-- Não-contradição: P ∧ ¬P → False
def absurd_pair (P : Prop) (h : P ∧ (P → False)) : False :=
  h.right h.left   -- Aplica a funcao (P -> False) na prova de P!
```

### 5. Quantificadores ($\forall$ e $\exists$) = Tipos $\Pi$ e $\Sigma$
* **Universal ($\forall x : A, P(x)$) $\equiv$ Tipo $\Pi$ (`(x : A) → P x`):** função que para *qualquer* valor `x : A` fabrica uma prova específica de `P x`.
* **Existencial ($\exists x : A, P(x)$) $\equiv$ Tipo $\Sigma$ (`Σ x : A, P x` / `Exists`):** par contendo a **testemunha** concreta `w` e a prova de `P w`. Por exemplo, para provar $\exists x : \mathbb{N}.\; x + 3 = 5$, entregamos o par `⟨2, rfl⟩`!
  ```lean
  -- Exemplo concreto de Tipo Sigma (Existencial construtivo):
  def existe_solucao : ∃ x : Nat, x + 3 = 5 := ⟨2, rfl⟩

  -- E para usar uma prova existencial h : ∃ x, P x, abrimos a testemunha com match/let:
  def usar_existe {α : Type} {P Q : α → Prop}
      (h : ∃ x, P x) (f : ∀ x, P x → ∃ y, Q y) : ∃ y, Q y :=
    let ⟨w, hw⟩ := h
    f w hw
  ```

| Lógica Matemática | Teoria de Tipos Dependentes | Exemplo de Termo / Prova |
| :--- | :--- | :--- |
| Proposição $P$ | Tipo $P$ (em `Prop` ou `Type`) | Qualquer termo bem tipado `h : P` |
| Verdade ($\top$) / Falsidade ($\bot$) | `True` (1 construtor) / `False` (0 construtores) | `True.intro` / eliminação com 0 ramos |
| $A \rightarrow B$ e $\neg A$ | `A → B` e `A → False` | `fun ha => ...` |
| $A \land B$ e $A \lor B$ | `And A B` (par) e `Or A B` (`Either`) | `⟨ha, hb⟩` e `Or.inl ha` / `Or.inr hb` |
| $\forall x : A, P(x)$ / $\exists x : A, P(x)$ | Tipo $\Pi$: `(x : A) → P x` / Tipo $\Sigma$: `⟨w, hw⟩` | Função dependente / Par testemunha + prova |

### Leis de De Morgan Construtivas: O Que Vale Sem Terceiro Excluído?
Na lógica clássica, $\neg\neg A \rightarrow A$ (dupla negação) e $A \lor \neg A$ (terceiro excluído) são sempre aceitos. Já em Curry–Howard puro (**lógica construtiva**), para habitar `A ∨ (A → False)` você precisa entregar **ou** uma prova real de `A`, **ou** uma prova real de `¬A` — ninguém pode "adivinhar" qual dos dois é verdadeiro para um problema em aberto! Veja o que é provável construtivamente com termos puros:
* **$\neg(A \lor B) \rightarrow (\neg A \land \neg B)$ (Válido!):** se assumir `A ∨ B` leva a `False`, então assumir só `A` (empacotando em `Or.inl`) também leva a `False`, e o mesmo para `B`:
  ```lean
  def de_morgan_1 (A B : Prop) (h : (A ∨ B) → False) : (A → False) ∧ (B → False) :=
    ⟨fun ha => h (Or.inl ha), fun hb => h (Or.inr hb)⟩
  ```
* **$(\neg A \lor \neg B) \rightarrow \neg(A \land B)$ (Válido!):** se você sabe que `A` é falso ou `B` é falso, então nunca podem ser verdadeiros juntos:
  ```lean
  def de_morgan_2 (A B : Prop) (h : (A → False) ∨ (B → False)) : (A ∧ B) → False :=
    fun ⟨ha, hb⟩ => match h with
      | Or.inl hna => hna ha
      | Or.inr hnb => hnb hb
  ```
* **Mas atenção:** a volta $\neg(A \land B) \rightarrow (\neg A \lor \neg B)$ e a eliminação da dupla negação $\neg\neg A \rightarrow A$ **não** possuem termo construtivo puro (em Lean/Rocq, elas exigem importar o axioma clássico `Classical.em`!).

```mermaid
flowchart LR
    Code["Código Funcional Puro + Tipos Indutivos"] -->|"Mesmo Tipo = Proposição"| Prop["Teorema Lógico (Π, Σ, →, ∧, ∨)"]
    Proof["Função Total / Recursão Estrutural"] -->|"Verificador de Tipos (Kernel)"| Valid["Prova Matemática Verificada!"]
```

---

## 3. Tipos Dependentes na Prática e Indução como Recursão

### Prevenindo *Buffer Overflow* em Tempo de Compilação (`Vec α n`)
Em C ou Python, um array carrega apenas o ponteiro/dados, e o tamanho `n` fica solto em outra variável inteira — basta um erro de índice (`off-by-one`) para ler lixo de memória ou causar `IndexError` em produção. Em teoria de tipos dependentes, podemos definir o tipo **`Vec α n`** dos vetores de comprimento **exatamente `n`**, indexado por um número natural:

```lean
-- Vec α n só possui dois construtores:
--   nil  : vetor vazio, de comprimento exato 0
--   cons : cola um elemento (a : α) na frente de um (Vec α k), gerando (Vec α (k + 1))
inductive Vec (α : Type) : Nat → Type where
  | nil  : Vec α 0
  | cons : {k : Nat} → α → Vec α k → Vec α (k + 1)

-- A função safeHead SÓ aceita vetores com comprimento >= 1 (n + 1)!
def safeHead {α : Type} {n : Nat} : Vec α (n + 1) → α
  | Vec.cons x _ => x   -- O caso Vec.nil é IMPOSSÍVEL aqui; o compilador nem pede!
```

Se alguém tentar chamar `safeHead Vec.nil`, o código **rejeita na compilação** antes de existir qualquer executável! Não há necessidade de `if (len == 0) throw ...` em tempo de execução.

### Indução Matemática sobre Naturais = Recursão Dependente
Como provamos propriedades sobre **todos** os infinitos naturais `Nat`? Pelo isomorfismo de Curry–Howard, **indução matemática é literalmente recursão estrutural dependente** [20, 24]! Compare lado a lado a função recursiva que soma naturais e a prova por indução sobre `Nat`:

```lean
-- LADO A: Funcao recursiva normal que soma dois naturais (retorna Nat)
def myAdd : Nat → Nat → Nat
  | 0, m => m
  | k + 1, m => (myAdd k m) + 1

-- LADO B: Prova por inducao (myAdd n 0 = n) é uma funcao recursiva dependente em n!
theorem myAdd_zero (n : Nat) : myAdd n 0 = n :=
  match n with
  | 0 => rfl                                -- Caso Base: tipo (myAdd 0 0 = 0)
  | k + 1 =>                                -- Passo Indutivo:
      let ih : myAdd k 0 = k := myAdd_zero k -- Chamada recursiva em k = Hipotese Indutiva!
      congrArg Nat.succ ih                   -- Se (myAdd k 0 = k), entao (myAdd k 0 + 1 = k + 1)
```

Olhe para `let ih := myAdd_zero k`: a "hipótese indutiva" da matemática escolar é, na verdade, **apenas a chamada recursiva da prova no número menor `k`**! E como `k` é menor que `k + 1`, o compilador sabe que a recursão termina e valida o teorema para todos os infinitos naturais [20, 24].

### Indução sobre Listas (`List α`) = Recursão Estrutural em `nil` e `cons`
O mesmo princípio se estende a **qualquer** estrutura de dados indutiva (listas, árvores binárias, ASTs de compiladores)! Veja uma função de comprimento de lista e a prova correspondente de que `myLength (myAppend xs ys) = myLength xs + myLength ys`:

```lean
def myAppend {α : Type} : List α → List α → List α
  | [], ys => ys
  | x :: xs, ys => x :: myAppend xs ys

def myLength {α : Type} : List α → Nat
  | [] => 0
  | _ :: xs => myLength xs + 1

-- Prova funcional pura (sem taticas): mesma estrutura match [] / x :: xs!
theorem myLength_append {α : Type} (xs ys : List α) :
    myLength (myAppend xs ys) = myLength xs + myLength ys :=
  match xs with
  | [] =>
      -- myLength (myAppend [] ys) = myLength ys = 0 + myLength ys
      (Nat.zero_add (myLength ys)).symm
  | _ :: xs' =>
      -- Chamada recursiva na cauda xs' gera a hipotese indutiva ih!
      let ih := myLength_append xs' ys
      -- Soma +1 dos dois lados e ajusta associatividade aritmetica
      Eq.trans (congrArg Nat.succ ih) (Nat.succ_add (myLength xs') (myLength ys)).symm
```

Escrever esses termos puros à mão mostra exatamente o que acontece "por baixo do capô": não há mágica. Porém, ajustar manualmente detalhes aritméticos como `Nat.succ_add` e `.symm` cansa rápido — e é por isso que no **Módulo 04** passaremos a usar o **Modo de Táticas** (`induction`, `simp`, `rw`), deixando o assistente de provas construir esses termos $\lambda$ automaticamente para nós!

---

## Roteiro de Laboratório

1. Escreva à mão (sem táticas, apenas com funções `fun` e pares `⟨..., ...⟩`) termos que provam:
   * `(A → B) → (B → C) → (A → C)`
   * `(A → B → C) → (A ∧ B → C)` *(uncurrying)*
   * `P ∨ Q → (P → R) → (Q → R) → R` *(eliminação da disjunção)*
2. Explique em um parágrafo por que uma função `def loop : False := loop` destruiria a consistência de um assistente de provas e por que `match` com recursão estrutural evita esse problema.

---

## Referências

* **[20]** *Theorem Proving in Lean 4* (Capítulos 2 e 3: *Dependent Type Theory* e *Propositions and Proofs*).
* **[24]** Benjamin C. Pierce et al. — *Software Foundations*, Vol. 1: *Logical Foundations*.
* **[36]** David Thrane Christiansen — *Functional Programming in Lean*.
