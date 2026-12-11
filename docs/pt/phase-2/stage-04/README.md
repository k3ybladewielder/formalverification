# Estágio 04: Automated Theorem Proving (ATP) — Provadores Automáticos de Teoremas

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## Por que este estágio importa

No Estágio 03 vimos o limite dos solucionadores SMT: assim que uma especificação depende de **quantificadores arbitrários** ($\forall$ e $\exists$) encadeados em axiomas matemáticos, álgebra abstrata ou regras lógicas de domínio, heurísticas como o *E-matching* tornam-se incompletas e respondem `unknown` [6]. Os **Provadores Automáticos de Teoremas (ATP — *Automated Theorem Provers*)** atacam exatamente esse problema: eles operam sobre a **Lógica de Primeira Ordem (FOL) completa com igualdade**, oferecendo cálculos **refutacionalmente completos** — se a conjetura é consequência lógica dos axiomas, o ATP garantidamente encontrará a prova em um número finito de passos (limitado apenas por tempo e RAM) [17, 19].

Dominar ATPs também protege você de um dos erros mais perigosos da modelagem formal: provar "qualquer coisa" a partir de axiomas contraditórios (*Ex Falso Quodlibet*) ou triviais (colapso de domínio para 1 elemento) [31]. Além disso, entender superposição e *splitting* prepara você para operar pontes como o **Sledgehammer** no Isabelle (Estágio 06) [5].

## Visão Geral

O **Estágio 04** (Semanas 7 e 8 da Fase 2) disseca a arquitetura interna dos provadores automáticos modernos [5, 6, 17, 19, 31]:
1. **Clausificação e Refutação:** como transformar $\Gamma \cup \{\neg C\}$ em cláusulas via NNF, *miniscoping*, **Skolemização** e CNF, conectando o Teorema de Herbrand à saturação por resolução com **MGU** [17, 18, 19].
2. **Resolução Ordenada e Superposição:** como incorporar igualdade nativamente e orientar reescritas com ordenamentos de termos **KBO/LPO** e **demodulação**, evitando a explosão dos axiomas explícitos de congruência [6, 17, 19].
3. **Given Clause, Vampire (AVATAR/ALASCA) e E Prover:** como os repositórios *Active* e *Passive* evoluem nos laços **Otter** e **Discount**, como **AVATAR** acopla um motor SAT/SMT para dividir cláusulas e como **ALASCA** integra aritmética quantificada [5, 6, 17, 19, 28].
4. **TPTP e Sanidade de Axiomas:** sintaxe `cnf`/`fof`/`tff`, ontologia **SZS** e protocolo de 4 testes com **Mace4** / `--mode casc_sat` contra contradições e colapso de domínio [31].

---

## Pré-requisitos e Guia Rápido de Símbolos

Certifique-se de revisar unificação, MGU e Skolemização da **Fase 1 (Estágio 02)**. Use esta tabela como guia rápido:

| Símbolo / Notação | Nome | Como ler em português | Exemplo rápido |
| :--- | :--- | :--- | :--- |
| $\Gamma \models C$ | Consequência semântica | "Dos axiomas $\Gamma$ segue sempre a conjetura $C$" | $\Gamma \cup \{\neg C\}$ é `UNSAT` |
| $\square$ ou $\bot$ | Cláusula vazia | "Contradição explícita / fim da refutação" | Resolver $P(a)$ com $\neg P(a)$ gera $\square$ |
| $sk(x)$ | Função de Skolem | "Testemunha existencial dependente de $x$" | $\forall x \exists y.\, R(x,y) \leadsto R(x, sk(x))$ |
| $\theta = \text{mgu}(s, t)$ | Unificador Mais Geral | "Substituição mínima que torna $s$ e $t$ idênticos" | $\text{mgu}(P(x, a), P(b, y)) = \{x \mapsto b, y \mapsto a\}$ |
| $H_U$ / $H_B$ | Universo e Base de Herbrand | "Todos os termos / átomos sem variáveis formáveis" | Com `0`, `s(_)`: $H_U = \{0, s(0), s(s(0)), \dots\}$ |
| $l \succ r$ | Ordenamento de termos | "$l$ é estritamente maior que $r$ em KBO/LPO" | `m(m(x,y),z) > m(x,m(y,z))` |
| `![X]:` / `?[X]:` | Quantificadores TPTP | "Para todo `X`" ($\forall$) / "Existe `X`" ($\exists$) | Variáveis em **maiúscula**; constantes em **minúscula** |
| `$o`, `$int`, `$tType` | Tipos básicos em `tff` | "Booleano, inteiro e novo tipo abstrato" | `user: $tType`, `level: user > $int` |

---

## Diagrama de Arquitetura do Estágio 04

```mermaid
flowchart LR
    TPTP["Problema TPTP (fof / tff / cnf): Axiomas Gamma + Conjetura C"] --> NEG["Negar Conjetura: S0 = Gamma U {NOT C}"]
    NEG --> CLAUS["Clausificação (NNF -> Skolem -> PNF -> CNF) (Módulo 01)"]
    CLAUS --> GC["Algoritmo Given Clause: Active vs. Passive (Módulo 03)"]
    GC --> SUP["Resolução Ordenada & Superposição KBO/LPO (Módulo 02)"]
    SUP -->|"Demodulation & Subsumption"| GC
    GC <-->|"AVATAR: Splitting de componentes disjuntas"| AVA["Motor SAT / SMT Embutido"]
    GC -->|"Deriva cláusula vazia"| THM["SZS status Theorem (Checar Sanidade! Módulo 04)"]
    GC -->|"Saturado / Mace4"| SAT["Contraexemplo Finito (Modelo |D| >= 2)"]
```

---

## Índice de Tópicos

| # | Documento | Foco Técnico Central | Impacto Direto na Verificação |
| :--- | :--- | :--- | :--- |
| **01** | [Clausificação e Prova por Refutação e Saturação](./01-clausification-and-refutation.md) | Pipeline NNF $\to$ *miniscoping* $\to$ Skolem $\to$ PNF $\to$ CNF, Universo/Base de Herbrand, *lifting* com MGU, saturação e eliminação de redundância | Entender por que negar a conjetura e buscar $\square$ evita testar modelos infinitos |
| **02** | [Resolução Ordenada e Cálculo de Superposição](./02-ordered-resolution-and-superposition.md) | Ordenamentos de simplificação (**KBO**, **LPO**), literais maximais, Superposição esquerda/direita, Fatoração, *Demodulation* e *Subsumption* | Eliminar a explosão combinatória dos axiomas explícitos de igualdade e congruência em provas algébricas |
| **03** | [Algoritmo Given Clause, Vampire (AVATAR/ALASCA) e E Prover](./03-given-clause-vampire-e-prover.md) | Evolução *Active*/*Passive*, justiça (peso vs. idade), laço Otter vs. Discount, **AVATAR**, **ALASCA** e indução, E Prover, Prover9/Mace4 | Operar os ATPs líderes da CASC e entender como combinam superposição, SAT/SMT e aritmética |
| **04** | [Formato TPTP e Testes de Sanidade sobre Axiomas](./04-tptp-and-axiom-sanity-checks.md) | Sintaxe `cnf`/`fof`/`tff`, ontologia SZS, Princípio da Explosão (*Ex Falso Quodlibet*), colapso de domínio ($|D|=1$) e **Mace4** / `casc_sat` | Garantir que uma prova bem-sucedida não decorre de axiomas contraditórios ou modelos degenerados |

---

## Plano Semanal (Semanas 7 e 8)

* **Semana 7 — Clausificação, Superposição e Primeiros Teoremas TPTP (Módulos 01, 02 e 03):**
  * *Teoria (4–5 h):* Executar manualmente a clausificação completa com Skolemização, calcular pesos/precedências **KBO** e **LPO**, traçar passos de superposição e o loop *Given Clause* [17, 19].
  * *Prática (5–6 h):* Instalar **Vampire**, **E Prover** e **Prover9 / Mace4** [5]. Escrever problemas clássicos em TPTP `fof` (axiomas de grupos: unicidade da identidade/inverso e $(a \cdot b)^{-1} = b^{-1} \cdot a^{-1}$; ordens parciais e reticulados).
  * *Depuração (2–3 h):* Inspecionar derivações (`--proof tptp` no Vampire; `--tstp-format` no E Prover) localizando etapas de Skolemização, superposição e demodulação [17, 19].
* **Semana 8 — AVATAR/ALASCA, TFF e Testes de Sanidade (Módulos 03 e 04):**
  * *Teoria (4–5 h):* Estudar o *splitting* **AVATAR**, **ALASCA** para aritmética quantificada e armadilhas de axiomatização (*Ex Falso Quodlibet* e colapso de domínio) [6, 17, 31].
  * *Prática (5–6 h):* Modelar um problema com tipos e aritmética em `tff` no Vampire comparando `-av on` vs. `-av off` [6]; codificar um domínio próprio (RBAC / regras de negócio) e executar a bateria completa de 4 testes de sanidade [31].
  * *Depuração (2–3 h):* Usar **Mace4** e `vampire --mode casc_sat` para construir modelos finitos não-triviais ($|D| \ge 2$) e depurar falhas injetadas [5, 31].

---

## Checklist do Entregável

- [ ] **Clausificação & Superposição no papel:** Conversão passo a passo para CNF com Skolemização correta e traço manual de superposição orientada por KBO/LPO.
- [ ] **Provas TPTP verificadas:** Arquivos `.p` (teoria de grupos e reticulados) retornando `% SZS status Theorem` no Vampire e no E Prover.
- [ ] **Comparativo AVATAR / Estratégias:** Registo de tempo e cláusulas geradas no Vampire com `-av on` vs. `-av off` e modo `discount` vs. `otter`.
- [ ] **Relatório de Sanidade de Axiomas:** Conjunto próprio de axiomas submetido aos 4 testes (conjetura `$false`, afirmação absurda, modelo $|D| \ge 2$ no Mace4 / `casc_sat`, e teoremas reais).

---

## Navegação

* **Acima:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Estágio Anterior:** [← Estágio 03: Solucionadores SAT e SMT](../stage-03/README.md)
* **Começar Leitura:** [01 — Clausificação e Prova por Refutação e Saturação](./01-clausification-and-refutation.md)
* **Próximo Estágio:** [Estágio 05: Verificação Dedutiva de Programas (*Auto-Active*) →](../stage-05/README.md)

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[18]** Automated Reasoning - Stanford Encyclopedia of Philosophy ([Artigo](https://plato.stanford.edu/archives/fall2016/entries/reasoning-automated/))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[28]** Experiments with Strategy Learning for E Prover ([PDF](https://lat.inf.tu-dresden.de/tcs-auth/proceedings/IJCAR12/proceedings/107512.pdf))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notas](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
