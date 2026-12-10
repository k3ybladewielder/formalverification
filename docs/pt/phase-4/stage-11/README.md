# Estágio 11: Teoria das Aproximações Semânticas e Domínios Abstratos

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma](../../schedule.md)

---

## Por que este estágio importa

Testes de software executam um programa para **algumas dezenas ou milhares de entradas** escolhidas por humanos ou geradores aleatórios — mas um programa real com variáveis inteiras de 32 ou 64 bits admite triliões ou infinitas entradas possíveis [1]. Por outro lado, o *model checking* (Fase 3) procura explorar exatamente o espaço de estados, arriscando esgotar a memória ou nunca terminar quando o programa manipula inteiros ilimitados ou laços longos [1, 3].

A **Interpretação Abstrata**, formulada por Patrick e Radhia Cousot em 1977, resolve esse impasse substituindo **valores individuais** por **conjuntos abstratos compactos** (como sinais, intervalos $[l, u]$ ou restrições lineares $\pm x \pm y \le c$) e executando o programa diretamente sobre esses conjuntos [3, 43]. Ao sacrificar deliberadamente a completude (aceitando ocasionais **falsos alarmes**), ela entrega análises **100% automáticas, sempre terminantes e *sound*** — ou seja, **livres de falsos negativos** dentro das hipóteses do modelo, escalando para bases de código industriais de milhões de linhas [1, 3, 4].

**Estágio 11 (Semanas 21 e 22)** constrói do zero absoluto toda a base matemática dessa teoria: teoria da ordem, reticulados completos, pontos fixos, Conexões de Galois, espectro de domínios numéricos, aceleração por *widening*/*narrowing* e a dualidade moderna com lógicas de subaproximação (*Incorrectness Logic*) [3, 43].

---

## Pré-requisitos e Guia de Símbolos

Não é necessário conhecimento prévio de teoria da ordem ou álgebra abstrata: cada módulo define todos os símbolos passo a passo com exemplos numéricos. Basta familiaridade básica com grafos de fluxo de controlo (`if/else`, `while`) e notação elementar de conjuntos ($\in, \subseteq, \cup, \cap, \emptyset, \mathbb{Z}$).

| Símbolo | Nome Técnico | Como ler em português | Significado Prático na Análise Estática |
| :--- | :--- | :--- | :--- |
| $\mathcal{P}(\Sigma)$ | Conjunto das partes de $\Sigma$ | "Conjunto de todos os subconjuntos de estados" | Todos os grupos possíveis de estados de memória num ponto do código [3, 43] |
| $\sqsubseteq$ / $\sqsubseteq^\sharp$ | Ordem parcial (concreta / abstrata) | "É mais preciso que" / "está contido em" | Compara precisão: $[1, 2] \sqsubseteq^\sharp [0, 5]$ (mais restrito = mais preciso) |
| $\sqcup$ / $\sqcup^\sharp$ | Supremo (*join*) | "Fusão" ou "união conservativa" | Combina dois caminhos após um `if/else`: $[1, 2] \sqcup^\sharp [5, 7] = [1, 7]$ |
| $\sqcap$ / $\sqcap^\sharp$ | Ínfimo (*meet*) | "Interseção" ou "filtro de restrições" | Filtra um estado por uma guarda `x < 5`: $[0, 10] \sqcap^\sharp (-\infty, 4] = [0, 4]$ |
| $\bot$ / $\bot^\sharp$ | *Bottom* (mínimo) | "Estado vazio" / "código inalcançável" | Nenhum estado concreto satisfaz este ponto (ramo morto) |
| $\top$ / $\top^\sharp$ | *Top* (máximo) | "Qualquer valor possível" / "sem informação" | O analisador não sabe restringir a variável (ex.: $[-\infty, +\infty]$) |
| $\alpha(c)$ | Função de abstração | "Melhor resumo abstrato do conjunto $c$" | Converte estados reais em representação compacta: $\alpha(\{-3, 2, 7\}) = [-3, 7]$ |
| $\gamma(a)$ | Função de concretização | "Todos os valores reais que $a$ representa" | Expande um resumo abstrato nos estados concretos: $\gamma([1, 3]) = \{1, 2, 3\}$ |
| $F$ / $F^\sharp$ | Transformador (concreto / abstrato) | "Passo de execução sobre estados" | Atualiza os valores antes $\to$ depois de instruções e desvios |
| $\nabla$ | *Widening* (alargamento) | "Salto acelerado para garantir terminação" | Extrapola limites instáveis de laços (ex.: $[0,0] \nabla [0,1] = [0, +\infty)$) |
| $\triangle$ | *Narrowing* (estreitamento) | "Refinamento descendente pós-ponto fixo" | Usa guardas do laço para recuperar limites perdidos (ex.: $[0, +\infty) \triangle [0, 10] = [0, 10]$) |

---

## Diagrama de Arquitetura Conceitual

```mermaid
flowchart LR
    Concrete["Semantica Coletora Concreta C = P(Sigma)"] -->|"Abstracao alpha"| Abstract["Dominio Abstrato A (Sinais, Intervalos, Octogonos, Poliedros)"]
    Abstract -->|"Concretizacao gamma"| Concrete
    Abstract -->|"Transformador Abstrato F#"| Fixpoint["Iteracao de Ponto Fixo em Reticulado"]
    Fixpoint -->|"Cadeias Infinitas -> Widening (nabla)"| Widened["Pos-Ponto Fixo Sound (lfp F <= gamma(a))"]
    Widened -->|"Narrowing (triangle) + Particionamento"| Refined["Alarmes Reduzidos (Menos Falsos Positivos)"]
    Under["Logicas de Subaproximacao (Incorrectness Logic)"] -.->|"Complemento: 0 Falsos Positivos"| Refined
```

---

## Índice de Tópicos

| # | Documento | Foco Teórico e Matemático | Impacto Prático na Análise Estática |
| :--- | :--- | :--- | :--- |
| **01** | [Reticulados Completos, Pontos Fixos e Semântica Coletora](./01-complete-lattices-and-fixed-points.md) | Construção do zero do reticulado de Sinais (diagrama de Hasse), ordens parciais, $\sqcup, \sqcap, \bot, \top$, semântica coletora $\mathcal{P}(\Sigma)$, Knaster–Tarski e iteração manual de Kleene | Formaliza o que significa "executar sobre conjuntos de valores" e demonstra por que o cálculo exato é impossível em geral [1, 3, 43] |
| **02** | [Conexões de Galois e Teorema de Soundness](./02-galois-connections-and-soundness.md) | Par $(\alpha, \gamma)$ entre $\mathcal{P}(\mathbb{Z})$ e Intervalos com verificação numérica explícita, transformadores *sound* vs. *unsound*, Teorema Fundamental de Aproximação | Garante matematicamente que qualquer pós-ponto fixo abstrato cobre 100% dos estados reais, eliminando falsos negativos [3, 43] |
| **03** | [Espectro de Domínios Abstratos: Não-Relacionais e Relacionais](./03-abstract-domains-spectrum.md) | Tabela completa de aritmética intervalar ($+, -, \times, /$ com $0$ no intervalo), falhas em `y = x` e `if (i < n) a[i]`, geometria $(x, y)$ de Zonas/Octógonos/Poliedros e Produto Reduzido | Explica o compromisso custo-precisão ($O(n)$ vs. $O(n^3)$ vs. exponencial) e como domínios relacionais eliminam falsos alarmes [3, 43] |
| **04** | [Widening, Narrowing, Particionamento e Subaproximação](./04-widening-narrowing-and-underapproximation.md) | Traço linha a linha de `while (i < 10) i++` (sem $\nabla$, com $\nabla$ em 2 passos, e com $\triangle$), analisador completo em Python e *Incorrectness Logic* | Garante terminação finita em laços reais, recupera limites exatos e contrasta provas *sound* com detetores sem falsos positivos [1, 3, 43] |

---

## Plano Semanal (Semanas 21 e 22)

* **Semana 21 — Fundamentos Algébricos, Galois e Motor Intervalar [43]:**
  * Ler os Módulos **01** e **02** junto aos capítulos iniciais de *Static Program Analysis* (Møller & Schwartzbach) e notas de *Principles of Abstract Interpretation* (Cousot) [43].
  * Derivar no papel o diagrama de Hasse do domínio de Sinais e verificar manualmente a condição de adjunção $\alpha(c) \sqsubseteq^\sharp a \iff c \sqsubseteq \gamma(a)$ em exemplos concretos.
  * Implementar o núcleo da classe `Interval` em Python (`join`, `meet`, `add`, `sub`, `mul`, `div` com tratamento seguro do zero).
* **Semana 22 — Domínios Relacionais, *Widening*/*Narrowing* e Entregável [3, 43]:**
  * Ler os Módulos **03** e **04**, reproduzindo geometricamente no plano $(x, y)$ a diferença entre Caixas (Intervalos), Zonas, Octógonos e Poliedros.
  * Integrar `widen` ($\nabla$) e `narrow` ($\triangle$) ao interpretador abstrato de grafo de fluxo de controlo (CFG) em Python para a mini-linguagem `while`.
  * Executar os experimentos comparativos (`while (i < 10)` e `while (i < 100)`) e redigir o documento técnico comparando Intervalos vs. Octógonos em `if (i < n) a[i]`.

---

## Checklist do Entregável

Ao finalizar o Estágio 11, confirme que você possui:
- [ ] Diagrama de Hasse manual do reticulado de Sinais e tabela de verificação da Conexão de Galois para Intervalos;
- [ ] Analisador estático didático em Python (`Interval` + interpretador de CFG com atribuições, `assume` e laços `while`) funcional e testado;
- [ ] Log de execução demonstrando: (1) iteração sem *widening* passo a passo; (2) convergência acelerada com *widening* ($\nabla$) para $[0, +\infty)$; e (3) recuperação exata do limite via *narrowing* ($\triangle$);
- [ ] Nota técnica curta demonstrando passo a passo por que Intervalos geram falso alarme em `if (i < n) a[i]` e como Octógonos ($i - n \le -1$) eliminam o alarme;
- [ ] Quadro resumo contrastando Sobreaproximação (Cousot & Cousot) e Subaproximação (*Incorrectness Logic* de O'Hearn).

---

## Referências

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation — e textos base *Static Program Analysis* (Møller & Schwartzbach) e *Principles of Abstract Interpretation* (P. Cousot) ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))

---

## Navegação

* **Anterior:** [Estágio 10: Model Checking de Software (CEGAR), Tempo Real, Híbrido e Estocástico ←](../../phase-3/stage-10/README.md)
* **Acima:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma](../../schedule.md)
* **Começar Leitura:** [01 — Reticulados Completos, Pontos Fixos e Semântica Coletora](./01-complete-lattices-and-fixed-points.md)
* **Próximo Estágio:** [Estágio 12: Ferramentas Industriais de Análise Estática (Frama-C/Eva, Infer e IKOS) →](../stage-12/README.md)
