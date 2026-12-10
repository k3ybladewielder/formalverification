# 01 — Arquitetura LCF e Núcleo Confiável Pequeno

[Índice do Estágio](./README.md) | [Próximo: 02 — Cálculo de Construções Indutivas (Rocq/Lean 4) vs. HOL e Agda](./02-cic-vs-hol-type-theories.md)

---

Faça a si mesmo uma pergunta de engenharia de confiabilidade: **você confiaria a segurança de um satélite ou compilador C a um software de 500.000 linhas de C++ cheio de otimizações heurísticas, ou a um núcleo de 500–4.000 linhas onde cada linha pode ser lida por um auditor humano?**

Solucionadores SMT (Z3, cvc5) e verificadores *auto-active* (Boogie, Dafny) são programas gigantes e complexos — e, como qualquer software grande, já tiveram bugs raros em pré-processadores que responderam `unsat` falsamente! Além disso, eles travam diante de induções estruturais aninhadas ou estruturas ligadas por ponteiros em **Lógica de Separação**. Hoje até modelos de IA (como o **AlphaProof** da Google DeepMind) geram demonstrações matemáticas complexas [5, 23]. Como podemos aproveitar táticas sofisticadas, ATPs e até redes neurais para achar provas sem correr nenhum risco de aceitar um teorema falso? A resposta é a **arquitetura LCF** e o **Critério de De Bruijn** [5, 20, 24].

---

## Conceitos Fundamentais e Terminologia

* **Quando o *Auto-Active*/SMT Não Basta:** Verificadores automáticos falham ou perdem previsibilidade diante de: (1) **induções aninhadas** ou sobre estruturas recursivas mútuas; (2) **testemunhas existenciais complexas**; (3) **invariantes de representação** profundos; (4) **Lógica de Separação** (usada no *framework* **Iris** em Rocq para provar estruturas ligadas por ponteiros concorrentes — listas ligadas, árvores, filas *lock-free* — usando a conjunção separadora $P * Q$); e (5) **metateoria de compiladores** (provas sobre a semântica operacional inteira de uma linguagem, como o CompCert) [5, 24].
* **Lógica de Separação ($P * Q$):** Extensão da Lógica de Hoare para ponteiros no *heap*. Enquanto $P \land Q$ permite que `p` e `q` apontem para o mesmo endereço (*aliasing*), a conjunção separadora **$P * Q$** afirma que $P$ vale numa região do *heap* e $Q$ vale numa região **completamente disjunta** da memória (ex.: `p ↦ 10 * q ↦ 20` garante automaticamente `p ≠ q`!).
* **TCB (*Trusted Computing Base* — Base Confiável):** O menor conjunto possível de código e axiomas no qual precisamos confiar cegamente para acreditar no veredito "provado". Qualquer bug **fora** da TCB pode falhar em achar uma prova, mas **nunca** pode aprovar um teorema falso!
* **Critério de De Bruijn (*De Bruijn Criterion*):** Princípio arquitetural (usado por **Rocq**, **Lean 4** e **Agda**) exigindo que todo passo de prova produza um **objeto de prova explícito** (um termo $\lambda$ tipado segundo o Isomorfismo de Curry–Howard) que é verificado do zero por um **verificador de tipos pequeno e independente** — o *trusted kernel* [5].
* **Kernel LCF (*Logic for Computable Functions*):** Arquitetura inventada por Robin Milner nos anos 1970 (base de **Isabelle/HOL** e **HOL4**). Em vez de guardar árvores gigantes de prova em memória, a linguagem de implementação (ML/OCaml) define um **tipo abstrato de dados `thm`** cujo módulo tranca todos os construtores, expondo apenas os axiomas e regras primitivas da lógica [5].
* **Tática (*Tactic*):** Programa heurístico escrito fora do núcleo (em `Ltac2`/OCaml no Rocq, metaprogramação no Lean 4 ou ML no Isabelle) que desconstrói o objetivo de trás para a frente e tenta gerar um termo válido ou chamadas primitivas LCF [5, 20, 24].
* **Verificador de Terminação e Positividade Estrita:** No CIC, funções sem terminação (`loop x = loop x`) ou tipos indutivos não estritamente positivos permitiriam fabricar uma "prova" falsa de `False` (`⊥`). Por isso, a checagem de terminação e positividade faz parte obrigatória do *kernel* [20].

---

## 1. Arquitetura LCF Explicada do Zero (Impossível Forjar um `thm`)

Por que uma tática bugada ou uma IA alucinando **não consegue** forjar um teorema na arquitetura LCF? Veja o código didático completo em estilo OCaml/ML:

```ocaml
(* ================================================================ *)
(* ARQUIVO 1: kernel.ml (TRUSTED KERNEL — ~500 linhas auditáveis!)  *)
(* ================================================================ *)
module Kernel : sig
  type formula = Var of string | Imp of formula * formula
  type thm  (* <--- TIPO ABSTRATO! Quem está fora NAO vê como thm é representado! *)

  val axiom_k      : formula -> formula -> thm       (* |- A -> (B -> A) *)
  val axiom_s      : formula -> formula -> formula -> thm
  val modus_ponens : thm -> thm -> thm               (* De |- A -> B e |- A, gera |- B *)
  val conclude     : thm -> formula                  (* Apenas lê a fórmula provada *)
end = struct
  type formula = Var of string | Imp of formula * formula
  type thm = formula  (* Só dentro deste módulo sabemos que thm = formula *)

  let axiom_k a b = Imp (a, Imp (b, a))
  let axiom_s a b c = Imp (Imp (a, Imp (b, c)), Imp (Imp (a, b), Imp (a, c)))
  let modus_ponens th_ab th_a =
    match th_ab with
    | Imp (a, b) when a = th_a -> b
    | _ -> failwith "Regra primitiva modus_ponens violada!"
  let conclude th = th
end
```

Agora olhe para o código **não-confiável** (500.000 linhas de táticas, tradutores SMT ou IA):
```ocaml
(* ================================================================ *)
(* ARQUIVO 2: tactics.ml (NÃO CONFIÁVEL — pode conter bugs!)        *)
(* ================================================================ *)
(* Tática derivada: prova |- P -> P combinando apenas regras do Kernel! *)
let prove_imp_refl (p : Kernel.formula) : Kernel.thm =
  let k1 = Kernel.axiom_k p (Imp (p, p)) in          (* |- P -> ((P -> P) -> P) *)
  let k2 = Kernel.axiom_k p p in                     (* |- P -> (P -> P) *)
  let s  = Kernel.axiom_s p (Imp (p, p)) p in
  Kernel.modus_ponens (Kernel.modus_ponens s k1) k2  (* |- P -> P *)

(* E se um bug tentar retornar diretamente "Imp (True, False)" como thm? *)
(* ERRO DE COMPILAÇÃO! O compilador OCaml impede criar qualquer Kernel.thm fora do Kernel! *)
```
**Entendeu o truque genial?** Graças ao sistema de tipos da linguagem hospedeira, é fisicamente impossível existir um objeto `Kernel.thm` na RAM sem que ele tenha sido gerado passando pelas regras primitivas do módulo `Kernel` [5]!

---

## 2. De Bruijn vs. LCF: Duas Formas de Isolar o Núcleo Confiável

```mermaid
flowchart TD
    subgraph DB ["Critério de De Bruijn (Rocq / Lean 4 / Agda)"]
        T1["Motor de Táticas (Ltac / Lean Meta / IA)"] -->|"Constrói"| TERM["Termo Lambda Tipado (Prova Explícita)"]
        TERM -->|"Auditoria independente"| K1["Type-Checker Mínimo (Kernel)"]
        K1 -->|"Bem-tipado?"| OK1["Teorema Aceito (Exportável p/ verificador externo!)"]
    end

    subgraph LCF ["Arquitetura LCF (Isabelle/HOL / HOL4)"]
        T2["Táticas / Sledgehammer (ML)"] -->|"Invocam apenas API do módulo protegido"| K2["Módulo Kernel: Tipo Abstrato thm"]
        K2 -->|"Executa axiomas e regras primitivas"| OK2["Valor thm Certificado em Memória"]
    end
```

*Vantagem extra do Critério de De Bruijn (Lean 4 / Rocq):* Como a prova vira um **termo $\lambda$ explícito exportável**, verificadores externos minúsculos e independentes (como `lean4checker`) podem revalidar todos os teoremas do zero sem confiar nem no compilador principal [5, 23]!

---

## 3. Vendo o Termo de Prova e Entendendo Positividade Estrita

Sob o Isomorfismo de Curry–Howard (Estágio 02), táticas apenas montam um termo funcional tipado entregue ao *kernel* [20, 24]:

```lean
theorem and_comm_tactic (P Q : Prop) : P ∧ Q → Q ∧ P := by
  intro h
  cases h with
  | intro hp hq => exact ⟨hq, hp⟩

#print and_comm_tactic
-- Saída real:
-- fun P Q h => And.casesOn h fun hp hq => ⟨hq, hp⟩
```
No Rocq, `Print and_comm_tactic.` exibe o termo `match H with | conj HP HQ => conj HQ HP end`.

### Por que o Kernel Exige Positividade Estrita em Tipos Indutivos?
Imagine se o *kernel* deixasse você declarar um tipo indutivo onde `Bad` aparece à **esquerda** de uma seta (`->`):
```lean
-- REJEITADO PELO KERNEL (non-positive occurrence of Bad!):
-- inductive Bad : Type where | mk : (Bad → False) → Bad
```
Se isso fosse permitido, poderíamos definir `delta (x : Bad) : False := match x with | .mk f => f x`, e então aplicar `delta (.mk delta)` produziria **uma prova de `False`** — destruindo toda a consistência lógica! Por isso, checar positividade estrita e terminação é parte indispensável do *trusted kernel* [20].

---

## 4. Auditando a TCB na Prática: `#print axioms` e `Print Assumptions`

Mesmo com um *kernel* minúsculo, você pode furar a TCB se declarar um `axiom` errado ou esquecer um `sorry` / `Admitted`:
```lean
#print axioms and_comm_tactic
-- 'and_comm_tactic' does not depend on any axioms
```
Se existir qualquer `sorry` escondido num lema auxiliar, o Lean denuncia `depends on axioms: [sorryAx]`. Em **Rocq**, o comando equivalente é `Print Assumptions meu_teorema.` (`Closed under the global context` indica zero axiomas extras!) [20, 24].

---

## Armadilhas Comuns

1. **Declarar um `Axiom` inconsistente para "adiantar" uma prova:** É a versão ITP do *Ex Falso Quodlibet*. Sempre rode `#print axioms` / `Print Assumptions` para confirmar que apenas axiomas padrão esperados (como `propext`, `Classical.choice`, `Quot.sound` no Lean 4) aparecem.
2. **Achar que `bv_decide` ou `Sledgehammer` colocam o CaDiCaL/Z3 dentro da TCB:** Não colocam! O `bv_decide` roda o CaDiCaL fora da TCB para achar um certificado **LRAT**, e o núcleo do Lean verifica esse certificado LRAT internamente [5, 23].
3. **Confundir prova do modelo matemático com código extraído:** O *kernel* prova que o modelo matemático está correto; se houver erro na extração ou na especificação inicial, o erro reside fora do núcleo.

---

## Roteiro de Laboratório

1. Em **Lean 4** ou **Rocq**, prove três teoremas proposicionais e de primeira ordem usando táticas e inspecione os termos lambda gerados com `#print` / `Print` [20, 24].
2. Reescreva manualmente um dos termos lambda sem usar `by` / `Proof.` para ver diretamente o que o *kernel* valida.
3. Execute `#print axioms` / `Print Assumptions` antes e depois de inserir um `sorry` / `Admitted` num lema auxiliar para observar a auditoria da TCB.

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[23]** Lean 4 & Proof Assistants 2026 — mathlib / Rocq ([Artigo](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
