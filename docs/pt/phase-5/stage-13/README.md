# Estágio 13: Equivalência Combinacional, Simulação Simbólica e Transição para Software

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md) | [Cronograma de 32 Semanas](../../schedule.md)

---

## Por que este estágio importa

Nas Fases 1 a 4 deste currículo, a pergunta central da verificação formal foi sempre **vertical**: *"este circuito ou programa satisfaz uma especificação lógica separada (um contrato de Hoare, uma fórmula LTL/CTL ou um invariante abstrato)?"* [4]. Porém, no dia a dia da engenharia de hardware e compiladores, escrever uma especificação matemática completa do zero para cada módulo pode ser tão trabalhoso — e tão sujeito a erros — quanto escrever o próprio código [4].

A **Verificação de Equivalência** responde a uma pergunta **horizontal**: *"após otimizar, sintetizar ou reescrever um sistema $P_0$ numa nova versão $P_n$, as duas versões ainda fazem exatamente a mesma coisa?"* [4]. Em vez de exigir uma especificação abstrata completa, usamos a própria versão original (mais simples, legível e confiável) como referência viva. Este estágio constrói os alicerces dessa ideia em circuitos digitais combinacionais, escala a verificação com simulação simbólica e abstração ternária (`{0, 1, X}`), delimita o papel do tempo/memória em máquinas sequenciais e mostra por que, ao cruzar a fronteira para compiladores de software, igualdade estrita precisa evoluir para **refinamento semântico assimétrico** [4, 15].

---

## Pré-requisitos e Guia de Símbolos

Este estágio assume apenas lógica proposicional básica (Estágio 1) e familiaridade introdutória com Z3 em Python (Estágio 3). Nenhuma experiência prévia com síntese de hardware ou design de compiladores é necessária — cada termo é construído do zero.

| Símbolo / Notação | Nome | Como ler em português |
| :--- | :--- | :--- |
| $P_0(\vec{x}),\; P_n(\vec{x})$ | Versão de referência e versão otimizada | "Saída do circuito original $P_0$ e do circuito transformado $P_n$ para a entrada $\vec{x}$" |
| $P_n \Leftrightarrow P_0$ | Bi-implicação / Equivalência lógica | "$P_n$ retorna `1` se e somente se $P_0$ retorna `1` para toda entrada" |
| $a \oplus b$ | Porta `XOR` (Disjunção exclusiva) | "`1` quando $a$ e $b$ são diferentes; `0` quando são iguais" |
| $M(\vec{x})$ | Circuito *Miter* | "Detector de diferença: vale `1` se existir ao menos um bit de saída divergente" |
| $\mathcal{T} = \{0, 1, X\}$ | Domínio ternário de Kleene | "Bit `0`, bit `1`, ou valor desconhecido/indeterminado `X`" |
| $\sqsubseteq_i$ | Ordem parcial de informação | "$X \sqsubseteq_i 0$ e $X \sqsubseteq_i 1$: `X` contém menos informação que `0` ou `1`" |
| $M_0 \times M_n$ | Máquina produto | "Sistema que roda $M_0$ e $M_n$ em paralelo passo a passo com a mesma entrada" |
| $\Box \varphi$ | Operador temporal *Always* (LTL) | "Em todos os ciclos de relógio futuros, a propriedade $\varphi$ permanece verdadeira" |
| $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Refinamento semântico | "Todo comportamento observável do alvo $P_{\text{tgt}}$ é permitido pela fonte $P_{\text{src}}$" |

---

## Visão Geral e Fluxo do Estágio

```mermaid
flowchart LR
    P0["Versao Original P0 (Referencia / RTL)"] --> Miter["Circuito Miter: M(x) = P0(x) XOR Pn(x)"]
    Pn["Versao Otimizada Pn (Portas / AIG)"] --> Miter
    Miter -->|"Tseitin + SAT / Fraiging"| Check{"M(x) = 1 e UNSAT?"}
    Check -->|"Sim (UNSAT)"| Eq["Equivalencia Combinacional Provada: Pn <=> P0"]
    Check -->|"Nao (SAT)"| CEX["Contraexemplo Concreto x*"]
    P0 -->|"Entradas Simbolicas + X"| STE["Simulacao Simbolica Ternaria {0, 1, X}"]
    STE -->|"Saida livre de X"| Sound["Prova Sound para Todo Bit Concreto em X"]
    Eq -->|"Adicao de Flip-Flops e Tempo"| SEC["Equivalencia Sequencial: Maquina Produto + Bissimulacao"]
    SEC -->|"Ponte para Compiladores e UB"| Bridge["Refinamento Assimetrico em Software (Ptgt <= Psrc)"]
```

---

## Índice de Tópicos

| # | Documento | Foco Central | Impacto Prático e Entregável |
| :--- | :--- | :--- | :--- |
| **01** | [Equivalência Combinacional (CEC) e Construção *Miter*](./01-combinational-equivalence-and-miters.md) | Funções booleanas, prova da tautologia $P_n \Leftrightarrow P_0$, construção passo a passo do *miter* $M(\vec{x})$, redução a UNSAT, Tseitin, AIGs e *fraiging* | Verificador *miter* em Python + Z3 comparando somadores (*ripple-carry* vs. *carry-lookahead*) e extraindo contraexemplos [4] |
| **02** | [Simulação Simbólica e Abstração Ternária `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md) | Explosão de testes $2^k$, simulação simbólica, tabelas completas de Kleene (`NOT`, `AND`, `OR`, `XOR`, `MUX`), monotonicidade, *X-pessimism* e STE | Simulador simbólico-ternário *dual-rail* em Python + Z3 provando leitura de registradores com dados em `X` [4] |
| **03** | [Equivalência Sequencial (SEC) e Fronteiras de Ferramental](./03-sequential-equivalence-concepts.md) | Circuitos com *flip-flops* ($q_t$), *retiming*, máquina produto $M_0 \times M_n$, relação de bissimulação e delimitação explícita de ferramentas RTL | Fronteira clara entre CEC, SEC e *Model Checking*, preservando a calibração documental das fontes [4] |
| **04** | [Ponte para Software: De Igualdade Booleana a Refinamento](./04-bridge-to-compiler-equivalence.md) | Por que `x * 2` $\rightsquigarrow$ `x << 1` e `(x + 1) > x` $\rightsquigarrow$ `1` falham sob igualdade booleana por causa de *signed overflow* (UB), e formalização de $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | Nota técnica comparativa preparando o terreno para *Translation Validation* (Alive2) e compilação certificada (CompCert) [4, 15, 16] |

---

## Calibração Documental do Estágio

> [!NOTE]
> **Lacuna Documental Explícita (Equivalência Sequencial em Hardware):** As fontes-base do currículo detalham com rigor a equivalência combinacional (CEC) e a simulação simbólica ternária [4], sem incluir manuais operacionais de ferramentas industriais dedicadas de SEC sobre RTL. Por esse motivo, o módulo `03` consolida a teoria de *flip-flops*, *retiming*, máquina produto e bissimulação com rigor matemático, enquanto a prática de engenharia deste pilar consolida a equivalência combinacional/simbólica (Semanas 25–26) e direciona a verificação industrial para o seu equivalente mais ativo em software: a **validação de tradução em compiladores (*Translation Validation*)** no Estágio 14 [4, 15].

---

## Plano Semanal (Semanas 25 e 26)

* **Semana 25 — Equivalência Combinacional (CEC) e Circuitos *Miter*:**
  * **Dias 1–2:** Ler o módulo `01` do zero; construir manualmente a tabela-verdade de um *miter* para expressões equivalentes (Leis de De Morgan) e para uma versão com bug sutil, observando como o `XOR` e o `OR` isolam o bit divergente.
  * **Dias 3–4:** Implementar e executar em Python + Z3 o comparador *miter* entre o somador *ripple-carry* e o somador *carry-lookahead* (8, 16 e 32 bits), injetar um defeito no circuito e inspecionar o vetor contraexemplo retornado pelo Z3 [4].
  * **Dia 5:** Experimentar a diferença entre modelagem por bits (`Bool` / Tseitin) e vetores de bits (`BitVec`) no Z3, anotando tempos e memória [4, 25].
* **Semana 26 — Simulação Simbólica Ternária, SEC e Ponte para Software:**
  * **Dias 1–2:** Ler o módulo `02`; preencher manualmente saídas das tabelas de Kleene (`0 AND X`, `X XOR X`, `MUX(X, 1, 1)`) e executar o simulador *dual-rail* em Python + Z3 para provar leitura em banco de registradores com entradas inativas em `X` [4].
  * **Dias 3–4:** Ler os módulos `03` e `04`; traçar a tabela ciclo a ciclo de um circuito com *retiming* na máquina produto (e verificar o invariante de bissimulação em Python + Z3) e entender por que `x * 2` vs. `x << 1` em C exige refinamento assimétrico sob *Undefined Behavior* [4, 15, 16].
  * **Dia 5:** Redigir a nota técnica comparativa finalizando o entregável do estágio.

---

## Como Navegar Entre Este Estágio e o Próximo

1. **Se você nunca viu circuitos digitais:** Comece pelo módulo `01` sem pular a seção *Conceitos e Terminologia*; os exemplos de portas lógicas e somadores são autossuficientes.
2. **Para conectar hardware e compiladores:** Ao terminar o módulo `03`, leia o módulo `04` com foco na tabela comparativa — ela mostra exatamente como o `X` de Kleene dá lugar a `undef`/`poison`/UB no Estágio 14 [4, 15, 16].

---

## Checklist do Entregável

- [ ] Verificador *miter* em Python + Z3 provando `UNSAT` para somador *ripple-carry* vs. *carry-lookahead* e gerando contraexemplo `SAT` para variante com bug [4].
- [ ] Simulador simbólico-ternário *dual-rail* em Python + Z3 operando sobre `NOT`, `AND`, `OR`, `XOR` e `MUX`, demonstrando absorção segura de `X` e resolução de *X-pessimism* [4].
- [ ] Análise escrita (1–2 páginas) contrastando equivalência simétrica de hardware ($P_n \Leftrightarrow P_0$), equivalência sequencial por bissimulação sobre máquina produto e refinamento assimétrico em compiladores ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) [4, 15, 16].

---

## Navegação

* **Anterior:** [Estágio 12: Ferramentas Industriais de Análise Estática (Frama-C/Eva, Infer e IKOS) ←](../../phase-4/stage-12/README.md)
* **Acima:** [Visão Geral do Roadmap](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Começar Leitura:** [01 — Equivalência Combinacional (CEC) e Construção *Miter*](./01-combinational-equivalence-and-miters.md)
* **Próximo Estágio:** [Estágio 14: *Translation Validation* e Compiladores Verificados (Alive2 e CompCert) →](../stage-14/README.md)
