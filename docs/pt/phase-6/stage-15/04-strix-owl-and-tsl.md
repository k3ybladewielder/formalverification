# 04 — Síntese LTL Geral Moderna no Strix (Owl) e TSL

[Índice do Estágio 15](./README.md) | [Anterior: 03 — Fragmento GR(1), Cálculo-$\mu$ e Especificação no Spectra](./03-gr1-synthesis-and-spectra.md) | [Próximo Estágio: Estágio 16 →](../stage-16/README.md)

---

O fragmento GR(1) (Módulo 03) resolve com brilho especificações do tipo $\varphi^E \rightarrow \varphi^S$ em $O(mn|S|^2)$ [40, 55]. Contudo, muitos requisitos temporais naturais escapam da sintaxe direta do GR(1): propriedades de **estabilização** ($\Diamond\Box p$, *"a partir de certo ponto, $p$ nunca mais falha"*), combinações booleanas arbitrárias entre múltiplas assunções e garantias, ou operadores temporais livremente aninhados [57, 58]. Durante décadas acreditou-se que a complexidade **2EXPTIME-completa** tornava a síntese LTL geral impraticável [40, 57]. Este módulo explica do zero como ferramentas modernas — com destaque para o **Strix** (construído sobre a biblioteca **Owl** e multicampeão do **SYNTCOMP**) — quebram a fórmula LTL e resolvem jogos de paridade ***on-the-fly* em paralelo**, e apresenta a extensão para dados infinitos via **TSL** [5, 57, 58, 63].

## Conceitos e Terminologia Fundamentais

### 1. Arquitetura do Strix e Biblioteca Owl
* **Strix:** Ferramenta de síntese reativa para LTL geral (desenvolvida na TU Munich) que venceu múltiplas edições da competição internacional **SYNTCOMP** (*Reactive Synthesis Competition*) [5, 57, 58].
* **Owl:** Biblioteca em Java para tradução de fórmulas LTL para $\omega$-autómatos determinísticos (como DPAs). Em vez de gerar um NBA gigante e aplicar Safra cegamente, o **Owl** usa construções semânticas assimétricas que geram DPAs muito menores diretamente da estrutura da fórmula [57, 58].
* **Decomposição de Fórmulas LTL:** Estratégia em que o Strix divide uma fórmula grande $\varphi = \varphi_1 \land \varphi_2 \land \dots$ em subfórmulas independentes (separando fragmentos de *safety* pura, *co-safety* ou *liveness* simples), gerando vários autómatos determinísticos pequenos em vez de um único autómato monolítico gigantesco [57].
* **Resolução *On-the-Fly* e Concorrente:** Em vez de construir todo o grafo do jogo de paridade na memória antes de começar a resolver (abordagem *eager*), o Strix expande apenas os vértices alcançáveis sob demanda, enquanto **múltiplas *threads* competem em paralelo**: uma tentando provar que o Sistema vence (**realizável**) e outra tentando provar que o Ambiente vence (**irrealizável**) [57].

### 2. Formatos Industriais e Síntese com Dados Infinitos
* **TLSF (*Temporal Logic Synthesis Format*):** Formato padronizado da competição SYNTCOMP para descrever problemas de síntese reativa em blocos legíveis (`INFO`, `MAIN`, `INPUTS`, `OUTPUTS`, `ASSUMPTIONS`, `GUARANTEES`) [58].
* **AIGER (`.aag` / `.aig`):** Formato padrão para circuitos sequenciais (*And-Inverter Graphs* com portas `AND`, inversores e registradores/*latches* de 1 bit), exportado pelos sintetizadores de hardware para simular ou compilar em Verilog [57, 58].
* **TSL (*Temporal Stream Logic*):** Extensão da síntese reativa que combina o controlo temporal da LTL com **variáveis de dados de domínios infinitos** (inteiros matemáticos, vetores, funções externas não interpretadas), separando *quando* agir (LTL) de *qual cálculo* aplicar nos dados (teorias SMT) [5, 63].

---

## 1. Como o Strix e a Owl Vencem na Prática a Barreira 2EXPTIME

Uma implementação ingénua da cadeia $\text{LTL} \to \text{NBA} \to \text{DPA} \to \text{Jogo de Paridade}$ falha mesmo em especificações de 4 ou 5 requisitos porque multiplica tudo num único DPA gigante antes de dar o primeiro passo. O **Strix** substitui esse funil monolítico por um *pipeline* em quatro estágios inteligentes [57, 58]:

```mermaid
flowchart LR
    In["Fórmula LTL ou Arquivo TLSF"] --> Decomp["1. Simplificação e Decomposição de Subfórmulas"]
    Decomp --> Owl["2. Biblioteca Owl: Tradução Assimétrica para DPAs Compactos"]
    Owl --> Game["3. Arena Composta Expandida On-the-Fly (Sob Demanda)"]
    Game -->|"Thread A: Atrator do Sistema"| Solve["4. Resolução Concorrente de Paridade"]
    Game -->|"Thread B: Atrator do Ambiente"| Solve
    Solve -->|"REALIZABLE"| Extract["Extração + Minimização (BDD/SAT) do Transdutor de Mealy"]
    Extract --> Out["Saída: AIGER (.aag/.aig) ou Grafo (.dot)"]
    Solve -->|"UNREALIZABLE"| Fail["Prova de Irrealizabilidade"]
```

1. **Decomposição em Subfórmulas (*Safety* vs. *Liveness*):** Se uma especificação tem cinco regras de segurança ($\Box \psi_1 \land \dots \land \Box \psi_5$) e duas de justiça ($\Diamond \Box \alpha$), não faz sentido misturá-las todas na construção de Safra! O Strix separa as subfórmulas e traduz cada peça com o tipo de autómato mais barato possível (autómatos de segurança simples têm apenas 1 cor!) antes de compor simbolicamente [57].
2. **Tradução Direta via Owl:** A biblioteca **Owl** identifica padrões assimétricos na árvore sintática da fórmula LTL e constrói DPAs diretamente sem passar pelo pior caso cego de Safra sempre que a fórmula permite atalhos estruturais [57].
3. **Expansão *On-the-Fly* Guiada por Atratores:** O jogo de paridade não é materializado inteiro. O algoritmo parte do estado inicial e vai descobrindo estados vizinhos sob demanda. Frequentemente, o Sistema possui uma estratégia vencedora (ou o Ambiente possui uma armadilha rápida) que usa menos de 1% dos estados teóricos possíveis — assim que o atrator confirma a vitória no estado inicial, o Strix **para imediatamente** [57].
4. **Execução Concorrente e Minimização:** Como nunca sabemos de antemão se uma spec é realizável ou irrealizável, rodar em paralelo a busca de estratégia do Sistema e a busca de contraestratégia do Ambiente garante que o caso mais fácil encerre o processo rapidamente; depois, o transdutor de Mealy é minimizado antes de gerar AIGER ou DOT [57, 58].

---

## 2. Exemplos Reais em LTL, TLSF e CLI do Strix

### Exemplo 1: Estabilização em LTL Geral Fora de GR(1) Puro

Considere um módulo de inicialização de sensor crítico com entradas `req, err` ($\mathcal{X}$) e saídas `ack, boot_ok` ($\mathcal{Y}$):

$$\varphi_{\text{boot}} \equiv \Box(\text{req} \rightarrow \Diamond \text{ack}) \;\land\; \bigl(\Diamond\Box \neg \text{err} \rightarrow \Diamond\Box \text{boot\_ok}\bigr)$$

**Como ler em português:**
*"Sempre que houver um pedido `req`, o sistema deve responder com `ack` em algum instante futuro; além disso, **se** a partir de algum momento os erros cessarem para sempre ($\Diamond\Box \neg\text{err}$), **então** a partir de algum momento o sinal `boot_ok` deve estabilizar permanentemente em verdadeiro ($\Diamond\Box \text{boot\_ok}$)."*

**Exemplo concreto de traço:** Se `err` acontecer nos ciclos $t=0, 1, 2$ e nunca mais ocorrer de $t=3$ em diante, o controlador pode manter `boot_ok = false` durante os erros iniciais e ligá-lo definitivamente a partir de $t=3$ (`true, true, true, ...`), cumprindo $\Diamond\Box \text{boot\_ok}$! Como usa $\Diamond\Box$ (`F(G(...))`) tanto na assunção quanto na garantia, essa fórmula **não** pertence à sintaxe pura do GR(1) — mas o Strix a sintetiza diretamente via CLI:

```bash
# Síntese direta de fórmula LTL no Strix gerando o grafo do transdutor em DOT
strix -f "G(req -> F(ack)) && (F(G(!err)) -> F(G(boot_ok)))" \
      --ins="req,err" \
      --outs="ack,boot_ok" \
      --dot
```

Se a saída for `REALIZABLE`, o Strix imprime a máquina de Mealy em formato Graphviz `.dot`, onde cada nó é um estado de memória e cada aresta mostra `condição_de_entrada / valores_de_saída` (por exemplo, `req & !err / ack, boot_ok`) [57, 58].

### Exemplo 2: Árbitro com Assunção Forte em Formato TLSF (`arbiter.tlsf`)

O formato **TLSF** organiza especificações maiores de forma limpa para projetos e para a competição SYNTCOMP:

```text
INFO {
  TITLE:       "Árbitro de 2 Clientes com Liberação Justa"
  DESCRIPTION: "Especificação TLSF para síntese no Strix"
  SEMANTICS:   Mealy
  TARGET:      Mealy
}

MAIN {
  INPUTS {
    r0;
    r1;
  }

  OUTPUTS {
    g0;
    g1;
  }

  ASSUMPTIONS {
    // Enquanto r0 pediu e não foi atendido, ele mantém o pedido ativo (Until forte/fraco)
    G (r0 -> (r0 U g0));
  }

  GUARANTEES {
    // Segurança: exclusão mútua estrita (nunca g0 e g1 ligados juntos)
    G !(g0 && g1);
    // Segurança: só concede a quem está pedindo no ciclo atual
    G (g0 -> r0);
    G (g1 -> r1);
    // Progresso (Liveness): todo pedido de r0 e de r1 recebe resposta futura
    G (r0 -> F g0);
    G (r1 -> F g1);
  }
}
```

**Como ler a assunção `G (r0 -> (r0 U g0))` em português:** *"Sempre que `r0` estiver pedindo, `r0` permanece verdadeiro ciclo após ciclo **até que** o sistema conceda `g0` (e garante que `g0` ocorre)."*

**Comandos para sintetizar circuito AIGER e grafo visual DOT:**

```bash
# 1. Sintetizar circuito lógico sequencial no padrão AIGER (.aag ASCII)
strix --tlsf arbiter.tlsf -o arbiter.aag

# 2. Exportar o transdutor de Mealy minimizado em formato DOT e renderizar em PNG (Graphviz)
strix --tlsf arbiter.tlsf --dot > arbiter_mealy.dot
dot -Tpng arbiter_mealy.dot -o arbiter_mealy.png
```

**Como ler o arquivo `arbiter.aag` (AIGER) gerado:** A primeira linha traz o cabeçalho `aag M I L O A` ($M$ = máximo índice de variável, $I$ = número de entradas $\mathcal{X}$, $L$ = registradores/*latches* de estado, $O$ = número de saídas $\mathcal{Y}$, $A$ = número de portas `AND`). Um árbitro de 2 clientes costuma precisar de apenas $L = 1$ registrador (1 bit de memória alternando a prioridade entre cliente 0 e cliente 1!).

### Interpretando o Transdutor de Mealy Sintetizado (`--dot`)

Para `arbiter.tlsf`, o transdutor de Mealy gerado pelo **Strix** possui tipicamente 2 estados ($q_0$: "vez do cliente 0" e $q_1$: "vez do cliente 1") para garantir alternância justa quando ambos pedem ao mesmo tempo:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> q0
    q0 --> q1: "r0=1, r1=* / g0=1, g1=0 (atende 0 e passa vez para 1)"
    q0 --> q0: "r0=0, r1=1 / g0=0, g1=1 (0 não pediu; atende 1)"
    q0 --> q0: "r0=0, r1=0 / g0=0, g1=0"
    q1 --> q0: "r0=*, r1=1 / g0=0, g1=1 (atende 1 e passa vez para 0)"
    q1 --> q1: "r0=1, r1=0 / g0=1, g1=0 (1 não pediu; atende 0)"
    q1 --> q1: "r0=0, r1=0 / g0=0, g1=0"
```

Traço passo a passo sob contenda máxima (`r0=1, r1=1` em todos os ciclos):
* **$t=0$ ($q_0$):** lê `(1, 1)` $\implies$ emite `(g0=1, g1=0)` e muda para $q_1$.
* **$t=1$ ($q_1$):** lê `(1, 1)` $\implies$ emite `(g0=0, g1=1)` e volta para $q_0$.
* **$t=2$ ($q_0$):** lê `(1, 1)` $\implies$ emite `(g0=1, g1=0)` e muda para $q_1$. Exclusão mútua e justiça provadas por construção!

---

## 3. Fronteira Atual: Síntese com Dados Infinitos e TSL (*Temporal Stream Logic*)

Tanto o Spectra (GR(1)) quanto o Strix (LTL) trabalham exclusivamente sobre **variáveis booleanas finitas** (`true`/`false`). Porém, programas reais manipulam **fluxos de dados infinitos**: contadores de 64 bits, temperaturas contínuas, pacotes de rede ou chamadas a funções de API. Não podemos criar $2^{64}$ variáveis booleanas no Strix!

Para resolver esse problema surgiu a **TSL (*Temporal Stream Logic*)** — síntese reativa módulo teorias [5, 63]:
* **Separação Controlo Temporal $\times$ Fluxo de Dados:** Em TSL, a fórmula LTL decide **quando** atualizar uma variável de saída (`[out <- add(in, 1)]` ou `[out <- in]`) com base em **predicados booleanos** sobre os dados (`gt(in, threshold)`), sem que o sintetizador LTL precise conhecer o domínio inteiro por dentro!

$$\varphi_{\text{TSL}} \equiv \Box\Bigl(\text{gt}(x, \text{lim}) \rightarrow [y \leftarrow \text{clamp}(x, \text{lim})]\Bigr) \;\land\; \Box\Bigl(\neg\text{gt}(x, \text{lim}) \rightarrow [y \leftarrow x]\Bigr)$$

**Como ler em português:** *"Em todos os ciclos, se o valor numérico de entrada $x$ ultrapassar o limite `lim`, atualize a saída $y$ aplicando a função `clamp(x, lim)`; caso contrário, repasse $x$ diretamente para $y$."*

**Como a TSL é sintetizada (ponte Strix + SMT):**
1. O sintetizador transforma cada predicado `gt(x, lim)` e cada atualização `[y <- ...]` em variáveis booleanas abstratas, gerando uma especificação LTL pura enviada para um motor de jogos como o **Strix** [5, 63].
2. Se o Strix acha um controlador, um **oráculo SMT** verifica se as suposições sobre os predicados são consistentes na teoria dos dados (ex.: `gt(x, 10)` e `gt(x, 20)` não são independentes — se `gt(x, 20)` é verdade, `gt(x, 10)` também tem que ser!). Caso o Ambiente booleano no Strix tenha explorado uma combinação impossível nos números reais, a especificação TSL é refinada com um lema SMT e re-sintetizada (*Counterexample-Guided TSL Synthesis*) [63].

**Exemplo de Refinamento SMT na TSL:**
Suponha que uma spec TSL use os predicados $p_1 \equiv \text{gt}(x, 20)$ e $p_2 \equiv \text{gt}(x, 10)$:
* Na 1.ª rodada booleana, o Strix vê $p_1$ e $p_2$ como booleanos independentes, permitindo que o Ambiente escolha $(p_1 = \top, p_2 = \bot)$ para derrotar o Sistema!
* O oráculo SMT testa $x > 20 \land \neg(x > 10)$, obtém **`UNSAT`** (impossível em $\mathbb{Z}$!) e injeta automaticamente a assunção $\Box(p_1 \rightarrow p_2)$ na especificação LTL enviada ao Strix, eliminando o ataque espúrio do Ambiente [63].

**Exemplo de Refinamento SMT na TSL:**
Suponha que uma spec TSL use os predicados $p_1 \equiv \text{gt}(x, 20)$ e $p_2 \equiv \text{gt}(x, 10)$:
* Na 1.ª rodada booleana, o Strix vê $p_1$ e $p_2$ como booleanos independentes, permitindo que o Ambiente escolha $(p_1 = \top, p_2 = \bot)$ para derrotar o Sistema!
* O oráculo SMT testa $x > 20 \land \neg(x > 10)$, obtém **`UNSAT`** (impossível em $\mathbb{Z}$!) e injeta automaticamente a assunção $\Box(p_1 \rightarrow p_2)$ na especificação LTL enviada ao Strix, eliminando o ataque espúrio do Ambiente [63].

```mermaid
flowchart LR
    TSL["Especificação TSL (LTL + Predicados + Atualizações de Dados)"] --> Abs["Abstração Booleana de Predicados e Termos"]
    Abs --> Strix["Motor LTL (Strix)"]
    Strix -->|"Estratégia ou Contraestratégia"| CheckSMT["Oráculo SMT (Consistência dos Predicados)"]
    CheckSMT -->|"Ambiente usou combinação impossível"| Refine["Injeta Lema SMT (ex: p1 -> p2)"]
    Refine --> Strix
    CheckSMT -->|"Consistente na Teoria"| Code["Programa Reativo com Dados (C / Haskell / FPGA)"]
```

### Quadro Comparativo Final do Estágio 15

| Dimensão | GR(1) (`Spectra`) | LTL Geral (`Strix` + `Owl`) | Síntese Módulo Teorias (`TSL`) |
| :--- | :--- | :--- | :--- |
| **Expressividade** | $\varphi^E \rightarrow \varphi^S$ ($\theta, \Box\rho, \Box\Diamond$) + monitores [40, 53] | LTL completa ($\Diamond\Box$, aninhamentos livres) [57, 58] | LTL + dados infinitos e funções simbólicas [5, 63] |
| **Motor Algorítmico** | $\mu$-cálculo simbólico sobre BDDs [40, 55] | Decomposição + DPA (Owl) + Jogos *on-the-fly* [57] | Redução temporal (Strix) + oráculo SMT [63] |
| **Complexidade** | $O(mn|S|^2)$ passos simbólicos [40, 55] | 2EXPTIME-completa no pior caso [40, 57] | Indecidível em geral (semi-algoritmo por refinamento) [63] |
| **Saída Típica** | Controlador BDD / C / Java [56] | Circuito AIGER (`.aag`) / Mealy `.dot` [57, 58] | Fluxo de controlo + atribuições em código C/Haskell/FPGA [63] |

---

## 4. Roteiro Prático (Semana 30)

1. Executar o **Strix** localmente (binário, Docker ou interface web oficial) [57, 58].
2. Sintetizar o exemplo `arbiter.tlsf` e a fórmula com estabilização `F(G(!err)) -> F(G(boot_ok))`, exportando `--dot` e `-o arbiter.aag`.
3. Inspecionar o arquivo `.dot` e traçar na mão 4 ciclos de entrada/saída para confirmar que a máquina de Mealy gerada respeita todas as regras sem precisar de um verificador separado [57, 58].
4. Comparar o comportamento de um mesmo árbitro de 2 clientes no **Spectra** (Módulo 03) vs. **Strix** (Módulo 04), anotando diferenças de expressividade e diagnóstico quando houver irrealizabilidade.

---

## Referências

* **[5]** `hohieuai/awesome-formal-verification` — [GitHub](https://github.com/hohieuai/awesome-formal-verification)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[53]** *GR(1) synthesis for LTL specification patterns* — [ResearchGate](https://www.researchgate.net/publication/299909728_GR1_synthesis_for_LTL_specification_patterns)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)
* **[57]** *Practical Synthesis of Reactive Systems from LTL Specifications via Parity Games* — [arXiv:1903.12576](https://arxiv.org/abs/1903.12576)
* **[58]** *Strix | Tool for reactive LTL synthesis* — [strix.model.in.tum.de](https://strix.model.in.tum.de/)
* **[63]** *Reactive Synthesis Modulo Theories* — [arXiv:2108.00090](https://arxiv.org/html/2108.00090v1)

---

## Navegação

* **Subir:** [Estágio 15: Síntese Reativa](./README.md)
* **Anterior:** [03 — Fragmento GR(1), Cálculo-$\mu$ e Especificação no Spectra](./03-gr1-synthesis-and-spectra.md)
* **Próximo Estágio:** [Estágio 16: Síntese de Programas (SyGuS) e Projeto Integrador Final →](../stage-16/README.md)
