# Estágio 02: Lógica de Primeira Ordem, Programação Funcional e Tipos Dependentes

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## 1. Por que este estágio importa

No Estágio 01, trabalhamos com variáveis booleanas individuais ($p, q, r$). Porém, quase nenhum contrato real de software cabe em bits soltos: como escrever *"para **todo** usuário $u$ no banco de dados, se $u$ está ativo, então existe um token válido associado a $u$"* ou *"a função `reverse(reverse(xs))` devolve a lista original `xs` para **toda** lista de tamanho arbitrário"*?

Para falar de objetos, funções, relações e quantificadores ("para todo", "existe"), precisamos subir um degrau na expressividade matemática [1, 19]. O **Estágio 02 (Semanas 3 e 4)** constrói essa segunda metade da fundação em duas frentes complementares que convergem nas ferramentas modernas:
1. **Lógica de Primeira Ordem (FOL) e Unificação:** a língua franca de contratos de programas (Dafny, Frama-C/ACSL), solucionadores SMT e provadores automáticos (Vampire) [1, 19];
2. **Programação Funcional Pura, Curry–Howard e Assistentes de Prova:** como programas puros e demonstrações matemáticas são literalmente a mesma coisa vista por dois ângulos — culminando na instalação e nos primeiros teoremas provados em máquina com **Lean 4** ou **Rocq** [20, 24, 36].

### A Ponte entre as Duas Metades do Estágio 02
* Nos **Módulos 01 e 02**, estudamos a **lógica clássica automatizável** (FOL, Skolemização, Unificação), que alimenta provadores automáticos e motores SMT.
* Nos **Módulos 03 e 04**, descobrimos a **lógica construtiva tipada** (Curry–Howard, Tipos Dependentes, Lean 4 / Rocq), onde humanos e compiladores colaboram para provar propriedades sobre estruturas infinitas como números naturais, listas e compiladores inteiros.

---

## 2. Pré-requisitos e Nivelamento Rápido (Guia de Símbolos)

Além dos conectivos proposicionais do Estágio 01 ($\neg, \land, \lor, \rightarrow, \leftrightarrow, \top, \bot$), este estágio introduz a notação de objetos, conjuntos, quantificadores e tipos. Consulte este guia sempre que encontrar um símbolo novo:

| Símbolo / Termo | Como ler em português | Significado prático em computação |
| :--- | :--- | :--- |
| $\forall x.\, P(x)$ | "Para todo $x$, vale $P(x)$" | Quantificador universal: equivalente a um `assert` válido para **qualquer** entrada `x`. |
| $\exists x.\, P(x)$ | "Existe pelo menos um $x$ tal que $P(x)$" | Quantificador existencial: afirma que há uma "testemunha" `x` satisfazendo `P(x)`. |
| $x \in D$ e $A \subseteq B$ | "$x$ pertence a $D$" e "$A$ é subconjunto de $B$" | Elementos dentro de um conjunto domínio $D$ (como `D = {1, 2, 3}` ou `Int`). |
| $\mathcal{M} = (D, \mathcal{I})$ | Estrutura / Interpretação de Tarski | Um universo de valores $D$ somado a um dicionário $\mathcal{I}$ que diz o que cada símbolo significa. |
| $\{x \mapsto t\}$ | "Substitua $x$ por $t$" | Mapa de substituição sintática (como renomear ou preencher parâmetros de uma função). |
| $\sigma \circ \theta$ | "Composição: $\theta$ e depois $\sigma$" | Aplica primeiro a substituição $\theta$ e, sobre o resultado, aplica $\sigma$. |
| $\Pi$ (`(x : A) -> B x`) | Produto dependente (Tipo Pi) | Função cujo **tipo de saída** depende do **valor** da entrada `x` (equivale a $\forall$). |
| $\Sigma$ (`Σ x : A, B x`) | Soma dependente (Tipo Sigma) | Par `(x, prova)` carregando um valor `x` e uma prova sobre `x` (equivale a $\exists$). |
| `⊢` (na *Infoview*) | "Falta provar" (*turnstile*) | Separa suas hipóteses disponíveis (acima) do objetivo atual (abaixo/à direita). |
| `:=` vs. `:` | "É definido como" vs. "Tem tipo" | `x : Nat := 3` lê-se "`x` tem tipo `Nat` e é definido como `3`". |
| `[]` e `x :: xs` | "Lista vazia" e "`x` seguido de `xs`" | Os dois construtores indutivos de qualquer lista (`nil` e `cons`). |
| `match x with` | "Analise os casos de `x`" | Desmonta um tipo indutivo nos seus construtores de forma exaustiva. |
| **Recursão Estrutural** | Recursão sobre sub-peças menores | Função que só chama a si mesma em partes estritamente menores (ex.: cauda `xs` de `x :: xs`), garantindo terminação. |

---

## 3. Fluxo Conceitual do Estágio 02

```mermaid
flowchart LR
    FOL["Lógica de Primeira Ordem + Igualdade (Módulo 01)"] -->|"EUF vs. Teorias (LIA)"| SMT["Base para Contratos e SMT"]
    FOL -->|"PNF + Skolemização + MGU (Módulo 02)"| ATP["Base para ATP (Resolução / Superposição)"]
    FP["Programação Funcional Pura e Total (Módulo 03)"] -->|"Isomorfismo de Curry–Howard"| DTT["Tipos Dependentes (Π, Σ, =)"]
    DTT -->|"Assistentes Interativos (Módulo 04)"| ITP["Lean 4 / Rocq: Código + Provas Verificadas"]
```

---

## 4. Índice de Tópicos

| # | Módulo | Foco Conceptual | Impacto na Verificação Formal |
| :--- | :--- | :--- | :--- |
| **01** | [Lógica de Primeira Ordem e Interpretações](./01-first-order-logic-and-interpretations.md) | Termos, $\forall/\exists$, semântica de Tarski, EUF vs. LIA, captura de variáveis, PNF e Skolemização | Base semântica de especificações (ACSL/Dafny), SMT-LIB e provadores automáticos |
| **02** | [Algoritmo de Unificação e MGU](./02-unification-and-mgu.md) | Substituições, Martelli–Montanari, *clash*, *occurs check* e implementação Python | Operação nuclear de provadores ATP e da inferência de tipos (Rust/OCaml/Lean) |
| **03** | [Programação Funcional e Curry–Howard](./03-functional-programming-and-curry-howard.md) | Totalidade, tipos indutivos, Proposições como Tipos ($\to, \land, \lor, \bot, \Pi, \Sigma$) e indução | Explica como um único verificador de tipos checa código e provas matemáticas |
| **04** | [Fundamentos Práticos em Lean 4 e Rocq](./04-lean4-and-rocq-foundations.md) | Instalação (`elan`/Rocq), leitura da *Infoview*, táticas, diagnóstico de erros e soluções da Fase 1 | Ambiente prático verificado para toda a camada interativa do currículo |

---

## 5. O Que Você Precisa Preparar Antes da Semana 4

* **Para a Semana 3 (Módulos 01 e 02):** apenas papel, caneta e Python 3.10+ para rodar e modificar o algoritmo de unificação de Martelli–Montanari.
* **Para a Semana 4 (Módulos 03 e 04):** escolha **Lean 4** (instalando via `elan` + extensão `lean4` no VS Code — recomendada pela ergonomia da *Infoview* e ecossistema moderno) **ou** **Rocq Prover** (via `opam` + VsCoq/CoqIDE, acompanhando *Software Foundations* [24]). A instalação detalhada está no Módulo 04.
* **Dica de Leitura:** sempre que uma fórmula tiver quantificadores aninhados ($\forall x \, \exists y$), teste mentalmente em um conjunto de 3 números ($D = \{1, 2, 3\}$) antes de seguir para as regras sintáticas. Assim você nunca confunde a ordem dos quantificadores!
* **Conexão com a Fase 2:** tudo o que você aprender aqui — especialmente termos não interpretados (EUF), MGU e táticas `intro`/`induction`/`rw` — será usado diretamente nos Estágios 03, 04 e 06.

---

## 6. Plano Semanal Passo a Passo (Semanas 3 e 4)

* **Semana 3 — Primeira Ordem, Skolemização e Unificação (10–12 h):**
  1. **Dias 1–3:** Leia o **Módulo 01**, avalie manualmente fórmulas com $\forall/\exists$ no domínio $D = \{1, 2, 3\}$ e pratique a conversão PNF + Skolemização passo a passo.
  2. **Dias 4–6:** Leia o **Módulo 02**, trace o algoritmo de Martelli–Montanari nos casos de sucesso, *clash* e *occurs check*, e implemente/execute o unificador Python (~75 linhas).
* **Semana 4 — Curry–Howard e Primeiros Teoremas em Lean 4 / Rocq (12–15 h):**
  1. **Dias 1–2:** Leia o **Módulo 03**, construa os termos $\lambda$ que provam implicações, conjunções e disjunções sem usar táticas ainda, e entenda por que recursão infinita quebraria a lógica.
  2. **Dias 3–6:** Siga o guia de instalação do **Módulo 04** (Lean 4 via `elan` + VS Code ou Rocq via `opam`), domine as táticas `intro`, `cases`, `induction`, `simp`, `rw`, `exact` e `rfl`, e complete todos os exercícios do **Marco da Fase 1** sem `sorry` nem `Admitted` [20, 24, 36].

---

## 7. Checklist do Entregável (Semanas 3 e 4 — Marco da Fase 1)

- [ ] **Semântica e Skolemização:** Avaliei fórmulas quantificadas sobre domínio finito $D = \{1,2,3\}$ e converti fórmulas aninhadas para PNF + forma de Skolem [19].
- [ ] **Unificação (Martelli–Montanari):** Tracei à mão e rodei em Python pares com sucesso (MGU), erro de *clash* e erro de *occurs check*.
- [ ] **Ambiente Lean 4 ou Rocq Ativo:** Toolchain instalado e rodando no VS Code com *Infoview* / *Goal buffer* funcionando sem erros.
- [ ] **Marco Prático da Fase 1 Verificado (Zero `sorry`/`Admitted`):** Provei teoremas proposicionais/FOL, propriedades aritméticas em `Nat` e propriedades indutivas em `List` (incluindo `reverse (reverse xs) = xs` com lema auxiliar) [20, 24, 36].

---

## Navegação

* **Estágio Anterior:** [← Estágio 01: Lógica Proposicional, Circuitos e Limites de Decidibilidade](../stage-01/README.md)
* **Subir:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Começar Leitura:** [01 — Lógica de Primeira Ordem e Interpretações](./01-first-order-logic-and-interpretations.md)
* **Próxima Fase:** [Estágio 03: Solucionadores SAT e SMT →](../../phase-2/stage-03/README.md)
