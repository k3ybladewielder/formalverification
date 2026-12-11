# Estágio 05: Verificação Dedutiva de Programas (*Auto-Active*)

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## Por que este estágio importa

Escrever manualmente centenas de linhas em SMT-LIB v2 (Estágio 03) ou cláusulas TPTP (Estágio 04) para cada função de um programa real em C, Rust ou Dafny seria completamente inviável. Precisamos de ferramentas que leiam **diretamente o código-fonte** e gerem as fórmulas matemáticas para o Z3 ou Alt-Ergo nos bastidores [5, 32].

Esse é o papel da **Verificação Dedutiva *Auto-Active***. Em vez de construir provas manuais tática por tática (como num assistente interativo), o engenheiro anota o próprio código com contratos (`requires`, `ensures`, `assigns`, `invariant`, `decreases`) e o verificador traduz cada comando imperativo — atribuições, desvios `if/else`, ciclos `while` e chamadas de função — para obrigações lógicas verificáveis automaticamente [5, 26, 32]. Aprender esse estágio capacita você a provar **ausência de bugs de memória, *overflows* e correção funcional** sobre todas as entradas possíveis em código de sistemas real [33, 35].

## Visão Geral

O **Estágio 05** (Semanas 9 e 10 da Fase 2) aplica o raciocínio de **Theorem Proving** diretamente ao código imperativo, gerando obrigações de prova automaticamente para motores SMT/ATP [5, 32, 33, 35]:
1. **Lógica de Hoare e Cálculo $wp$ / VCGen:** como triplos $\{P\}\, S \,\{Q\}$ e o transformador *Weakest Precondition* convertem código com `if` e `while` em Condições de Verificação (VCs) enviadas ao SMT, e por que *aliasing* de ponteiros exige modelos de memória explícitos [5, 32].
2. **Invariantes Indutivos, Framing e Terminação:** técnicas sistemáticas para construir invariantes de ciclo do zero, evitar amnésia de memória com cláusulas `modifies`/`assigns`/`\separated` e provar terminação com `decreases` [32, 33, 35].
3. **Ecossistema *Auto-Active* na Prática:** verificação completa de busca binária em **Dafny** (erros comuns vs. código corrigido), ponteiros e *arrays* em **C com Frama-C/WP + ACSL** (`-wp-rte`), e contraste arquitetural com **Why3**, **KeY (Java)** e **Verus/Creusot (Rust)** [5, 11, 33, 35].
4. **Engenharia e Estabilização de Provas:** como diagnosticar *timeouts* no SMT usando bisseção por `assert`, lemas auxiliares, escopos `assert ... by { ... }`, `{:opaque}`/`reveal` e orçamentos determinísticos (`rlimit`) [26].

---

## Pré-requisitos e Guia Rápido de Símbolos

Este estágio assume domínio da lógica de primeira ordem (`forall`, `exists`), implicação e uso básico de SMT (`sat` vs. `unsat`) vistos nos Estágios 02 e 03.

| Símbolo / Palavra-chave | Significado | Como ler em português | Exemplo rápido |
| :--- | :--- | :--- | :--- |
| $\{P\}\, S \,\{Q\}$ | Triplo de Hoare (parcial) | "Se $P$ vale antes e $S$ termina, $Q$ vale depois" | $\{x = 1\}\; x := x + 1 \;\{x = 2\}$ |
| $[P]\, S \,[Q]$ | Correção total | "Se $P$ vale, $S$ **sempre termina** e vale $Q$" | Exige variante `decreases` bem-fundada |
| $Q[x \mapsto E]$ | Substituição sintática | "A fórmula $Q$ trocando toda variável $x$ por $E$" | $(x > 5)[x \mapsto y + 1] \equiv (y + 1 > 5)$ |
| $wp(S, Q)$ | *Weakest Precondition* | "Condição mínima antes de $S$ para garantir $Q$ após $S$" | $wp(x := x + 1,\; x > 5) = (x + 1 > 5)$ |
| `requires` / `ensures` | Pré-condição / Pós-condição | "O que o chamador garante" / "o que a função promete" | `requires n >= 0; ensures r >= 0;` |
| `assigns` / `modifies` | Cláusula de *framing* | "Apenas estas posições de memória podem ser alteradas" | `assigns dst[0..n-1];` ou `assigns \nothing;` |
| `\valid(p)` / `\separated(p,q)` | Predicados ACSL (C) | "`p` aponta para memória alocada" / "`p` e `q` não se sobrepõem" | Evita *aliasing* e *segmentation fault* |
| `old(e)` / `\old(e)` | Valor na entrada | "O valor que a expressão `e` tinha **antes** da função" | `ensures *a == \old(*b)` |
| `ghost` / `{:opaque}` | Código só de prova / Opaco | "Existe só para o verificador (apagado na compilação)" / "escondido do SMT" | `ghost function Sum(...)`; `reveal P();` |

---

## Diagrama de Arquitetura do Estágio 05

```mermaid
flowchart LR
    CODE["Código Anotado (Dafny / C+ACSL / Rust+Verus)"] -->|"requires, ensures, invariant, assigns"| VCGEN["Motor VCGen: Cálculo wp / Hoare (Módulo 01)"]
    VCGEN -->|"Forma Passiva / VCs (FOL)"| BACK["Orquestrador (Boogie / Why3 / VIR)"]
    BACK --> SMT["Solucionadores SMT / ATP (Z3, cvc5, Alt-Ergo)"]
    SMT -->|"Todas as VCs UNSAT"| OK["Programa Verificado!"]
    SMT -->|"VC Falhou ou Timeout"| DIAG{"Diagnóstico (Módulos 02 & 04)"}
    DIAG -->|"Invariante fraco / Framing ausente"| INV["Reforçar Invariante / assigns / \separated"]
    DIAG -->|"Explosão de contexto SMT"| LEM["Extrair Lemas + assert by + {:opaque}"]
    INV & LEM --> CODE
```

---

## Índice de Tópicos

| # | Documento | Foco Técnico Central | Impacto Direto na Verificação |
| :--- | :--- | :--- | :--- |
| **01** | [Lógica de Hoare, Weakest Precondition e VCGen](./01-hoare-logic-and-wp-vcgen.md) | Triplos de Hoare (parcial vs. total), *aliasing* de ponteiros, cálculo linha-a-linha de $wp$ em `if` e `while`, forma passiva (DSA) e Boogie `--bprint` | Compreender exatamente como código imperativo vira fórmulas lógicas enviadas ao Z3/cvc5 |
| **02** | [Invariantes de Ciclo Indutivos, Framing e Terminação](./02-loop-invariants-and-framing.md) | As 3 obrigações do invariante, técnica de construção do zero (enfraquecer pós-condição / prefixo), *framing* (`modifies`/`assigns`/`\separated`), `ghost` e `decreases` | Evitar invariantes fracos demais e preservar garantias sobre memória não modificada |
| **03** | [Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus e Creusot](./03-dafny-and-systems-verifiers.md) | Busca binária em Dafny (com bug vs. corrigida), `swap` e busca em C com Frama-C/WP (`-wp-rte`), contraste com Rust (Verus/Creusot), Why3 e KeY | Comparar na prática como o modelo de memória da linguagem reduz ou aumenta o esforço de especificação |
| **04** | [Engenharia e Estabilização de Provas por Lemas](./04-proof-stabilization-and-lemmas.md) | Poluição de contexto SMT, bisseção por `assert`, extração de `lemma`, escopos `assert ... by { ... }`, `{:opaque}`/`reveal`, `rlimit` e `-wp-split` | Resolver *timeouts* e fragilidade de provas grandes sem relaxar a especificação |

---

## Plano Semanal (Semanas 9 e 10)

* **Semana 9 — Lógica de Hoare, $wp$ e Dafny (Módulos 01, 02 e 03):**
  * *Teoria (4–5 h):* Derivar manualmente $wp$ para condicionais e ciclos `while`, praticar a técnica de construção de invariantes (substituição de constante por variável) e estudar variantes `decreases` [32, 33].
  * *Prática (5–6 h):* Instalar o **Dafny** e seguir *Program Proofs* [33]: verificar busca binária (`BinarySearch`) completa, partição de *arrays* (estilo Quicksort / *Dutch National Flag*) e `PrefixSums` com `fresh` e `decreases`.
  * *Depuração (2–3 h):* Inspecionar código Boogie intermediário (`dafny verify --bprint`) e diagnosticar erros propositais de invariante fraco.
* **Semana 10 — Sistemas Reais (Frama-C/WP, Rust) e Estabilização (Módulos 03 e 04):**
  * *Teoria (4–5 h):* Estudar modelos de memória C em ACSL (`\valid`, `\separated`, `assigns`, `-wp-rte`), contraste com *borrowing* em Rust (Verus/Creusot) e técnicas de estabilização por lemas e `{:opaque}` [5, 26, 35].
  * *Prática (5–6 h):* Instalar **Frama-C** + Why3 + Alt-Ergo/Z3; verificar em C com `-wp -wp-rte` as funções `swap`, inversão de *array* e busca linear/binária; opcionalmente portar `swap` para Why3 ou Verus/Creusot [5, 35].
  * *Depuração (2–3 h):* Provocar intencionalmente um *timeout* ou falha por contexto poluído e estabilizar a prova com lema auxiliar, `{:opaque}` e `--resource-limit` [26].

---

## Checklist do Entregável

- [ ] **Derivação $wp$ no papel:** Cálculo linha-a-linha de $wp$ para um `if/else` e um ciclo `while` (mostrando Inicialização, Preservação e Saída).
- [ ] **Suíte Dafny verificada (0 erros):** `BinarySearch`, partição de *array* e `PrefixSums` com invariantes completos e `decreases` [33].
- [ ] **Módulo C verificado no Frama-C/WP + ACSL:** `swap` (com `\separated`) e busca/inversão de *array* passando em `-wp -wp-rte` sem alertas de *overflow* ou ponteiro inválido [11, 35].
- [ ] **Relatório de Estabilização:** Antes e depois documentado (métrica `--resource-limit` / tempo) aplicando lema auxiliar ou `{:opaque}`/`reveal` para eliminar um gargalo SMT [26].

---

## Navegação

* **Acima:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Estágio Anterior:** [← Estágio 04: Provadores Automáticos de Teoremas (ATP)](../stage-04/README.md)
* **Começar Leitura:** [01 — Lógica de Hoare, Weakest Precondition e VCGen](./01-hoare-logic-and-wp-vcgen.md)
* **Próximo Estágio:** [Estágio 06: Provadores Interativos de Teoremas (ITP) →](../stage-06/README.md)

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[11]** A gentle introduction to C code verification using the Frama-C platform ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
* **[32]** Deductive Software Verification — The KeY Book (Chapter 16 Tutorial) ([PDF](https://formal.kastel.kit.edu/pschmitt/Chapter-16-Tutorial.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
