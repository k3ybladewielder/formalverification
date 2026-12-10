# Estágio 01: Lógica Proposicional, Circuitos e Limites de Decidibilidade

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## 1. Por que este estágio importa

Testar software da forma tradicional — executando uma bateria de casos de teste e checando se a saída bate — só prova que o programa funciona para **aquelas entradas específicas**. Um bug de segurança em um controlador de voo, em um protocolo de pagamento ou em um chip de CPU pode se esconder na única combinação de entrada entre $2^{64}$ possibilidades que nenhum teste unitário jamais sorteou.

A **verificação formal** resolve esse limite substituindo a amostragem de casos por **prova matemática exaustiva**: em vez de rodar o programa algumas vezes, traduzimos o sistema e a regra de segurança para fórmulas lógicas e provamos matematicamente que **nenhuma** combinação de entradas consegue violar a regra [1].

Este **Estágio 01 (Semanas 1 e 2)** constrói o alicerce completo a partir do zero absoluto [1, 4, 18]:
* Como traduzir requisitos de negócio, desvios `if/else` e portas de hardware para fórmulas booleanas;
* Como converter qualquer fórmula para **Forma Normal Conjuntiva (CNF)** em tamanho linear (via transformação de Tseitin), o formato padrão exigido pelos solucionadores SAT industriais;
* Como uma máquina deduz automaticamente contradições usando o **Cálculo de Resolução**;
* E onde está a fronteira matemática entre o que pode ser verificado 100% automaticamente (sistemas finitos) e o que é fundamentalmente indecidível (programas arbitrários), explicando por que a área se divide em cinco grandes famílias de ferramentas [1, 4].

---

## 2. Pré-requisitos e Nivelamento Rápido (Guia de Símbolos)

Você **não** precisa ter cursado lógica matemática ou teoria da computação antes de começar. Use a tabela abaixo como dicionário de consulta rápida enquanto lê os quatro módulos:

| Símbolo / Termo | Como ler em português | Significado prático em computação |
| :--- | :--- | :--- |
| $\top$ e $\bot$ (ou $\square$) | "Verdadeiro" (*top*) e "Falso" (*bottom*) | Os dois únicos valores booleanos (`True`/`1` e `False`/`0`); $\square$ indica cláusula vazia (contradição). |
| $\neg p$ | "Não $p$" (negação) | Inverte o bit: se $p = 1$, $\neg p = 0$ (equivale a `!p` em C ou `not p` em Python). |
| $p \land q$ e $\bigwedge$ | "$p$ e $q$" / "E de todos os termos" | Só é verdadeiro quando **todos** os operandos são verdadeiros (`&&` / `all(...)`). |
| $p \lor q$ e $\bigvee$ | "$p$ ou $q$" / "OU de todos os termos" | É verdadeiro quando **pelo menos um** operando é verdadeiro (`\|\|` / `any(...)`). |
| $p \oplus q$ | "$p$ ou-exclusivo $q$" (XOR) | Verdadeiro quando $p$ e $q$ têm valores **diferentes** (`p != q`). |
| $p \rightarrow q$ | "Se $p$, então $q$" (implicação) | Promessa contratual: só falha quando $p$ é verdadeiro e $q$ é falso ($\neg p \lor q$). |
| $p \leftrightarrow q$ | "$p$ se e somente se $q$" | Equivalência: $p$ e $q$ têm exatamente o mesmo valor booleano (`p == q`). |
| $\equiv$ e $\equiv_{\text{sat}}$ | "Equivalente" e "Equisatisfatível" | $\equiv$: mesma tabela-verdade; $\equiv_{\text{sat}}$: ambas são SAT ou ambas UNSAT (mesmo com variáveis extras). |
| $\in$ e $\mathcal{P}$ | "Pertence a" e "Conjunto de átomos" | $p \in \mathcal{P}$ significa "$p$ é uma das variáveis booleanas do problema". |
| $\nu \models \varphi$ | "A atribuição $\nu$ satisfaz $\varphi$" | Se substituirmos cada variável pelo bit escolhido em $\nu$, a fórmula $\varphi$ dá `True`. |
| $S \vdash C$ | "De $S$ deduz-se sintaticamente $C$" | Aplicando regras mecânicas de reescrita sobre as fórmulas de $S$, chegamos em $C$. |
| **AST / DAG** | Árvore / Grafo Acíclico Dirigido | Estrutura de nós sem ciclos usada por compiladores para representar expressões. |

---

## 3. Fluxo Conceitual do Estágio 01

```mermaid
flowchart LR
    Problem["Sistema / Circuito / Código sem Ciclos"] -->|"Modelagem Booleana (Módulo 02)"| Prop["Fórmula Proposicional φ"]
    Prop -->|"NNF + Transformação de Tseitin (Módulo 01)"| CNF["CNF Linear em Formato DIMACS"]
    CNF -->|"Prova por Refutação ¬φ (Módulo 03)"| Res["Resolução → Cláusula Vazia ⊥"]
    Prop -->|"Tamanho do Espaço de Estados (Módulo 04)"| Bound{"Finito vs. Infinito?"}
    Bound -->|"Finito"| Dec["Decidível (NP-completo no caso SAT)"]
    Bound -->|"Infinito (Programas Gerais)"| Undec["Indecidível (Parada / Rice) → Dedutivo, BMC ou Abstrata"]
```

---

## 4. Índice de Tópicos

| # | Módulo | Foco Conceptual | Impacto na Verificação Formal |
| :--- | :--- | :--- | :--- |
| **01** | [Sintaxe, Semântica e CNF (Tseitin)](./01-propositional-syntax-semantics-and-cnf.md) | Conectivos, valorações, refutação, NNF, CNF ingênua vs. Tseitin e formato DIMACS | Base de entrada para todo motor SAT/CDCL e codificador *bit-blasting* |
| **02** | [Modelagem de Circuitos e Controlo](./02-circuits-and-control-modeling.md) | Fios como variáveis, Half/Full-Adder, multiplexadores (`ite`) e forma SSA | Tradução exata de hardware combinacional e trechos sem ciclos para lógica |
| **03** | [Cálculo de Resolução Proposicional](./03-propositional-resolution.md) | Regra de resolução, resolução unitária, *subsumption*, completude e $PHP_n^{n+1}$ | Motor inferencial por trás do aprendizado de cláusulas (CDCL) e ATPs |
| **04** | [Decidibilidade e Espectro da Verificação](./04-decidability-and-verification-spectrum.md) | Sistemas finitos vs. infinitos, Cook–Levin, Parada, Teorema de Rice e trilema | Explica por que existem 5 famílias de ferramentas e quando escolher cada uma |

---

## 5. Como Estudar Este Estágio (Método Prático)

1. **Leia cada fórmula em voz alta:** todo módulo traz uma seção *"Como ler em português"* e um exemplo pequeno logo abaixo de cada fórmula matemática. Nunca pule um símbolo sem conferir seu significado no Guia de Símbolos acima.
2. **Trace no papel antes de rodar código:** faça pelo menos uma conversão NNF $\to$ Tseitin (Módulo 01) e uma derivação de resolução (Módulo 03) à mão — isso fixa a intuição que os motores SAT/SMT automatizam depois.
3. **Execute os scripts Python localmente:** todos os algoritmos apresentados (codificador Tseitin para DIMACS, somador de 2 bits e resolvedor por resolução) são autossuficientes em Python 3 padrão, sem dependências externas.

---

## 6. Plano Semanal Passo a Passo (Semanas 1 e 2)

* **Semana 1 — Linguagem, Circuitos e Codificação (10–12 h):**
  1. **Dias 1–2:** Leia o **Módulo 01**, faça à mão a conversão NNF $\to$ CNF de pelo menos duas fórmulas pequenas e entenda por que a distributividade explode em $2^n$ enquanto Tseitin cresce em $O(n)$.
  2. **Dias 3–4:** Execute o script Python do codificador Tseitin para formato DIMACS presente no Módulo 01; inspecione os arquivos `.cnf` gerados e experimente adicionar `Iff`.
  3. **Dias 5–6:** Leia o **Módulo 02**, desenhe a tabela-verdade completa do *Full-Adder* (8 linhas) e traduza um pequeno código C com `if/else` para equações SSA usando multiplexadores `ite`, identificando o caso SAT vs. UNSAT.
* **Semana 2 — Inferência Mecânica e Fronteiras Teóricas (10–12 h):**
  1. **Dias 1–3:** Leia o **Módulo 03**, trace manualmente derivações por resolução (inclusive o caso em que a resolução unitária trava) e execute o resolvedor Python sobre $PHP_2^3$ e $PHP_3^4$.
  2. **Dias 4–5:** Leia o **Módulo 04**, acompanhe a prova por diagonalização do Problema da Parada passo a passo e escreva sua própria justificativa para cada linha da matriz de 6 problemas.
  3. **Dia 6:** Revise todos os itens do **Checklist do Entregável** abaixo antes de avançar para o Estágio 02.

---

## 7. Checklist do Entregável (Semanas 1 e 2)

Ao concluir este estágio, você deve ser capaz de demonstrar com segurança os quatro marcos abaixo:

- [ ] **Conversão CNF Manual e Automatizada:** Reduzi uma fórmula implicacional e uma fórmula DNF para CNF via Tseitin [4], gerando arquivo `.cnf` válido no formato DIMACS.
- [ ] **Modelagem de Hardware e Software:** Modelei um circuito somador ou comparador de 2 bits e um trecho `if/else` em SSA, identificando exatamente o contraexemplo quando há bug (SAT) e a prova quando o bug é corrigido (UNSAT).
- [ ] **Refutação por Resolução:** Derivei à mão a cláusula vazia $\square$ ($\bot$) em uma prova por refutação [18] e testei o resolvedor Python com eliminação de tautologias e *subsumption*.
- [ ] **Matriz de Decidibilidade:** Classifiquei os 6 problemas concretos de verificação segundo espaço de estados, decidibilidade, complexidade e família de ferramentas aplicável [1].

---

## Navegação

* **Subir:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Começar Leitura:** [01 — Sintaxe, Semântica e CNF (Tseitin)](./01-propositional-syntax-semantics-and-cnf.md)
* **Próximo Estágio:** [Estágio 02: Lógica de Primeira Ordem, Programação Funcional e Tipos Dependentes →](../stage-02/README.md)
