# 01 — Jogos Infinitos de Dois Jogadores e Realizabilidade

[Índice do Estágio 15](./README.md) | [Próximo: 02 — Complexidade LTL Geral e Jogos de Paridade](./02-ltl-synthesis-complexity-and-parity-games.md)

---

Até aqui no currículo, todo problema seguia uma pergunta fundamental: *"Dado um programa ou circuito que eu já escrevi, ele satisfaz a especificação?"* Este documento inaugura a **Síntese Reativa**, que inverte essa lógica [40]: em vez de escrever o controlador manualmente e verificá-lo depois, escrevemos **apenas as regras matemáticas do contrato** e pedimos ao algoritmo que **construa o controlador automaticamente** — ou prove que nenhum controlador possível existe [7, 40]. Explicamos cada conceito do zero absoluto, construindo manualmente uma arena de jogo de dois jogadores e demonstrando como surge a irrealizabilidade.

## Conceitos e Terminologia Fundamentais

### 1. Verificar vs. Sintetizar e Sistemas Abertos vs. Fechados
* **Verificação (*Model Checking* / Prova Dedutiva):** Fluxo tradicional em que o engenheiro implementa um sistema concreto $M$ e pergunta ao verificador se $M \models \varphi$ ("este programa que eu escrevi satisfaz a spec?") [1, 40].
* **Síntese Formal (*Synthesis*):** Fluxo inverso em que o engenheiro fornece apenas a especificação $\varphi$ e pergunta: "gere um programa ou controlador $M$ que satisfaça $\varphi$ **por construção** (*correct-by-construction*), para todas as entradas possíveis!" [7, 40].
* **Sistema Fechado (*Closed System*):** Sistema cujo comportamento evolui sozinho a partir de escolhas internas não-determinísticas modeladas dentro de um único grafo de estados, sem distinção entre quem envia entradas e quem responde (típico em *Model Checking* básico, Estágio 7).
* **Sistema Reativo Aberto (*Open Reactive System*):** Sistema que mantém uma interação contínua e potencialmente infinita com um mundo externo fora do seu controlo — como um árbitro de barramento de CPU, um semáforo de cruzamento com sensores ou um controlador de elevador [40].
* **Partição de Variáveis ($\mathcal{X} \uplus \mathcal{Y}$):** Divisão disjunta das variáveis booleanas da especificação ($AP = \mathcal{X} \uplus \mathcal{Y}$). O **Ambiente** controla as entradas $\vec{x} \in 2^{\mathcal{X}}$ (ex.: botões apertados pelos clientes) e o **Sistema** controla as saídas $\vec{y} \in 2^{\mathcal{Y}}$ (ex.: luz verde acesa pelo controlador) [40].

### 2. Jogos Infinitos, Arenas e Estratégias
* **Problema de Church (1957/1962):** Problema fundacional formulado pelo lógico Alonzo Church: dada uma especificação lógica sobre sequências infinitas de entradas e saídas, existe um algoritmo que decida se há um circuito finito capaz de vencer sempre o Ambiente — e construa esse circuito automaticamente [40]?
* **Arena de Jogo ($G = (V_0, V_1, E)$):** Tabuleiro matemático representado por um grafo dirigido bipartido onde os vértices se dividem entre vértices do **Jogador 0 / Ambiente** ($V_0$) e vértices do **Jogador 1 / Sistema** ($V_1$), ligados por arestas de jogada válidas $E$ [40, 57].
* **Estratégia do Sistema ($f$) e Estratégia Vencedora:** Uma estratégia é um manual de instruções $f : (2^{\mathcal{X}})^+ \to 2^{\mathcal{Y}}$ que, olhando **apenas** para o histórico passado e atual $\vec{x}_0, \vec{x}_1, \dots, \vec{x}_t$ (sem adivinhar o futuro $\vec{x}_{t+1}$!), diz qual saída $\vec{y}_t$ o Sistema deve emitir. Ela é **vencedora** se o traço infinito resultante satisfaz $\varphi$ contra *qualquer* sequência infinita de jogadas do Ambiente [40].
* **Realizabilidade vs. Síntese vs. Satisfatibilidade:**
  * **Satisfatibilidade ($\text{SAT}$):** Pergunta se existe *pelo menos um* cenário cooperativo onde Sistema e Ambiente combinam jogadas para cumprir $\varphi$.
  * **Realizabilidade:** Problema de decisão (*Sim* ou *Não*) que pergunta se **existe uma estratégia vencedora causal** $f$ do Sistema contra um Ambiente totalmente adversarial [40].
  * **Síntese:** Vai um passo além da realizabilidade — quando a resposta é *Sim*, extrai efetivamente um código ou máquina finita executável que implementa $f$ [40, 57].
* **Contraestratégia do Ambiente:** Quando $\varphi$ é **irrealizável**, existe uma estratégia $g$ para o Ambiente que encurrala qualquer controlador possível e força a violação de $\varphi$ — revelando contradições escondidas nos requisitos [40, 56].

### 3. Máquinas Extraídas: Mealy e Moore
* **Transdutor de Mealy:** Máquina de estados finita determinística cuja saída depende do **estado atual e da entrada atual** ($\lambda : Q \times 2^{\mathcal{X}} \to 2^{\mathcal{Y}}$). Num mesmo ciclo de relógio, o Ambiente apresenta $\vec{x}_t$ e o Sistema reage imediatamente com $\vec{y}_t$ [57].
* **Máquina de Moore:** Máquina de estados finita cuja saída depende **apenas do estado atual** ($\lambda : Q \to 2^{\mathcal{Y}}$). O Sistema emite $\vec{y}_t$ antes de ver $\vec{x}_t$ (atraso mínimo de 1 ciclo de resposta).

---

## 1. Da Verificação à Síntese: A Inversão do Fluxo

Para fixar a diferença prática entre verificar e sintetizar, imagine projetar um árbitro de acesso para dois núcleos de CPU que disputam um único barramento de memória:

1. **Na Verificação (Estágios 4–11):** Você escreve 150 linhas de C, Verilog ou TLA+ implementando uma fila ou rotação de prioridades. Depois roda o CBMC ou NuSMV perguntando: *"Este meu código $M$ satisfaz exclusão mútua e justiça?"* Se houver um erro sutil num caso de borda, você recebe um contraexemplo, edita o código à mão e verifica tudo de novo.
2. **Na Síntese Reativa (Estágio 15):** Você **não escreve o código do árbitro** [40]. Você escreve apenas as regras desejadas em lógica temporal ($\varphi$: "nunca conceda aos dois ao mesmo tempo; todo pedido ativo deve receber concessão") e roda um sintetizador. Se as regras forem consistentes contra um Ambiente adversário, o sintetizador **devolve a máquina de estados do árbitro pronta e matematicamente provada** [40, 57].

Matematicamente, comparamos os dois problemas pelas fórmulas:

$$\text{Verificação:} \quad M \models \varphi \qquad \text{vs.} \qquad \text{Síntese:} \quad \exists M.\; \bigl(M \text{ causal} \land \forall \vec{x} \in (2^{\mathcal{X}})^\omega.\; \text{play}(M, \vec{x}) \models \varphi\bigr)$$

**Como ler em português:**
* **Verificação:** *"Dado este sistema concreto $M$ que já construí, ele cumpre a regra $\varphi$?"*
* **Síntese:** *"Existe alguma máquina causal $M$ tal que, para absolutamente qualquer sequência infinita de entradas $\vec{x}$ que o Ambiente enviar no futuro, a execução resultante $\text{play}(M, \vec{x})$ cumpre $\varphi$?"* [40]
* **Exemplo concreto:** Se $\varphi$ diz *"quando o botão `req` for apertado, a luz `ack` deve acender no mesmo ciclo ou no seguinte"*, a verificação testa uma fiação pronta; a síntese inventa os estados e transições do circuito que garantem essa resposta para toda sequência infinita de apertos em `req`.

---

## 2. O Jogo Infinito em Turnos e a Causalidade

Num sistema reativo, o jogo nunca termina após um único cálculo; ele roda num laço infinito de turnos em tempo discreto $t = 0, 1, 2, \dots$ [40]:

```mermaid
flowchart TD
    Start(["Início do Jogo (t = 0)"]) --> Env["Turno do Ambiente (V_0): escolhe entrada x_t em 2^X"]
    Env --> Sys["Turno do Sistema (V_1): escolhe saída y_t = f(x_0..x_t) em 2^Y"]
    Sys --> Emit["Registra par (x_t, y_t) no traço infinito pi"]
    Emit --> Next["Avança para o passo t + 1"]
    Next --> Env
    Emit -.->|"Avalia todo o traço infinito pi"| Cond{"pi satisfaz phi?"}
    Cond -->|"Para TODO x_0 x_1 ... infinito"| WinSys["Sistema Vence (Estratégia Vencedora f -> Transdutor Mealy)"]
    Cond -->|"Existe contraestratégia g do Ambiente"| WinEnv["Ambiente Vence (Especificação Irrealizável)"]
```

Formalmente, a condição de realizabilidade de uma especificação $\varphi$ é escrita como um jogo com alternância estrita de quantificadores [40]:

$$\exists f : (2^{\mathcal{X}})^+ \to 2^{\mathcal{Y}} \;\; \forall \vec{x}_0 \vec{x}_1 \vec{x}_2 \dots \in (2^{\mathcal{X}})^\omega. \quad (\vec{x}_0 \cup f(\vec{x}_0))(\vec{x}_1 \cup f(\vec{x}_0\vec{x}_1))\dots \models \varphi$$

**Como ler em português:**
*"Existe uma função de escolha $f$ que olha apenas para o histórico de entradas até ao instante $t$ ($\vec{x}_0 \dots \vec{x}_t$), tal que, para toda sequência infinita futura $\vec{x}_0 \vec{x}_1 \dots$ que o Ambiente escolher para sabotar o sistema, a sequência combinada de entradas e respostas $\vec{y}_t = f(\vec{x}_0 \dots \vec{x}_t)$ obedece à fórmula $\varphi$."*

**Exemplo concreto de causalidade (Mealy vs. Oráculo impossível):**
Suponha que um engenheiro inexperiente escreva uma spec com entrada `req` ($\mathcal{X}$) e saída `ack` ($\mathcal{Y}$):

$$\varphi_{\text{oráculo}} \equiv \Box\bigl(\text{ack} \leftrightarrow X\,\text{req}\bigr)$$

**Como ler em português:** *"Em todos os ciclos $t$, a saída `ack` agora deve ser verdadeira se e somente se a entrada `req` vier a ser verdadeira no próximo ciclo ($t+1$)."*

1. **É satisfatível ($\text{SAT}$)?** **Sim!** Se Ambiente e Sistema forem amigos e combinarem antes do jogo: *"vamos deixar `req = false` e `ack = false` para sempre"*, esse traço único satisfaz $\varphi_{\text{oráculo}}$.
2. **É realizável em jogo aberto?** **Não!** No passo $t=0$, é a vez do Sistema emitir `ack_0`, mas o Ambiente ainda não escolheu `req_1`. Se a estratégia $f$ emitir `ack_0 = true`, o Ambiente escolhe `req_1 = false` no passo seguinte e ganha imediatamente. Se $f$ emitir `ack_0 = false`, o Ambiente escolhe `req_1 = true` e também ganha! Nenhuma máquina causal vence [40].

| Critério | Satisfatibilidade ($\text{SAT}$) | Realizabilidade (Síntese) |
| :--- | :--- | :--- |
| **Papel do Ambiente ($\mathcal{X}$)** | Cooperativo (basta existir *um* traço bom) | Adversarial (quantificado universalmente $\forall$) |
| **Causalidade** | Não exigida (pode depender do futuro) | Estrita ($\vec{y}_t$ só vê $\vec{x}_0 \dots \vec{x}_t$) |
| **Complexidade (LTL)** | **PSPACE-completa** | **2EXPTIME-completa** [40, 57] |
| **Significado da Falha** | "Regras autocontraditórias mesmo com ajuda" | "Regras impossíveis de garantir contra um adversário" [40] |

---

## 3. Exemplo Trabalhado Passo a Passo: Construindo uma Arena de Jogo e o Conjunto Atrator

Vamos sair da abstração e construir **do zero** uma pequena arena de jogo de dois jogadores para um **árbitro/controlador de acesso simplificado de 2 clientes** (ou cancela simples), vendo exatamente como o algoritmo resolve o jogo e como uma contradição cria uma contraestratégia vencedora do Ambiente.

### 3.1 Cenário A (Realizável): Semáforo / Árbitro de 1 Botão com Memória de Pedido

Considere um controlador de porta segura com:
* **Entrada do Ambiente ($\mathcal{X}$):** `req` $\in \{0, 1\}$ (botão de pedido de abertura).
* **Saída do Sistema ($\mathcal{Y}$):** `open` $\in \{0, 1\}$ (atuador da porta).
* **Regra de Segurança + Resposta Imediata:**
  1. Se o botão estiver desligado (`req = 0`), a porta **não pode** abrir (`open = 0`), evitando abertura acidental.
  2. Se o botão for pressionado (`req = 1`), o sistema **deve** abrir (`open = 1`) ou manter uma regra consistente sem violar a segurança. Vamos exigir:
     $$\varphi_{\text{seg}} \equiv \Box\bigl((\neg \text{req} \rightarrow \neg \text{open}) \land (\text{req} \rightarrow \text{open})\bigr)$$

Construímos a **arena explícita** de 1 estado base $q_0$:
1. Em $q_0 \in V_0$ (turno do Ambiente), o Ambiente tem 2 jogadas possíveis:
   * Escolher `req = 0`, levando ao vértice de decisão $v_{\text{req}=0} \in V_1$.
   * Escolher `req = 1`, levando ao vértice de decisão $v_{\text{req}=1} \in V_1$.
2. Nos vértices $V_1$ (turno do Sistema), o Sistema escolhe `open = 0` ou `open = 1`:
   * De $v_{\text{req}=0}$: escolher `open = 0` volta para $q_0$ (válido!); escolher `open = 1` cai no vértice de erro `ERR` (armadilha do Ambiente, onde o Sistema perde).
   * De $v_{\text{req}=1}$: escolher `open = 1` volta para $q_0$ (válido!); escolher `open = 0` cai em `ERR`.

**Como o algoritmo encontra a região vencedora usando Atratores?**
Em jogos de segurança, primeiro calculamos os estados de onde o **Ambiente (Jogador 0)** consegue forçar a entrada no conjunto de erro $U_0 = \{\text{ERR}\}$ — isto é, o **conjunto atrator do Ambiente** $\text{Attr}_0(\{\text{ERR}\})$ [57]:
* **Passo 0:** $A^{(0)} = \{\text{ERR}\}$.
* **Passo 1:** Quais vértices podem ser forçados para $A^{(0)}$ em 1 jogada?
  * Para $v \in V_0$ (Ambiente joga): basta **existir** uma aresta para $A^{(0)}$. Em $q_0$, as duas arestas vão para $v_{\text{req}=0}$ e $v_{\text{req}=1}$ (nenhuma vai direto a `ERR`). Logo $q_0 \notin A^{(1)}$.
  * Para $v \in V_1$ (Sistema joga): o Ambiente só força a ida a $A^{(0)}$ se **todas** as arestas de saída do Sistema levarem a $A^{(0)}$. Em $v_{\text{req}=0}$, a aresta `open = 0` escapa para $q_0$; em $v_{\text{req}=1}$, a aresta `open = 1` escapa para $q_0$. Logo nenhum dos dois entra em $A^{(1)}$.
* **Ponto Fixo Alcançado:** $A^{(1)} = A^{(0)} = \{\text{ERR}\}$.

Portanto, a **região vencedora do Sistema** é o complemento $W_1 = V \setminus \text{Attr}_0(\{\text{ERR}\}) = \{q_0, v_{\text{req}=0}, v_{\text{req}=1}\}$! A estratégia vencedora extrai diretamente as arestas que **não** entram em $\text{Attr}_0$:
* Em $v_{\text{req}=0} \implies \text{open} = 0$; em $v_{\text{req}=1} \implies \text{open} = 1$.

### 3.2 Cenário B (Irrealizável!): Adicionando Uma Contradição Temporal Sutil

Agora imagine que, no mesmo controlador, o arquiteto adicione uma restrição física realista de atuador: *"Uma vez aberta a porta, ela não pode fechar instantaneamente — se `open` foi 1 no ciclo anterior, deve permanecer 1 no ciclo atual"*:

$$\varphi_{\text{conflito}} \equiv \Box(\neg \text{req} \rightarrow \neg \text{open}) \;\land\; \Box\bigl(\text{req} \rightarrow \text{open}\bigr) \;\land\; \Box\bigl(\text{open} \rightarrow X\,\text{open}\bigr)$$

**Como ler em português:** *"Sempre que não há pedido, a porta deve estar fechada; sempre que há pedido, deve estar aberta; e se a porta abriu agora, deve continuar aberta no próximo ciclo."*

Veja o que acontece na arena com estado estendido $(q_{\text{prev\_open}})$ a partir de $q_0$ (`prev_open = 0`):
1. **Rodada 1 ($t=0$):** O Ambiente escolhe `req = 1` (vai para $v_{0, \text{req}=1} \in V_1$). Para não cair em `ERR` via $\text{req} \rightarrow \text{open}$, o Sistema é obrigado a escolher `open = 1`, avançando para o estado $q_1$ (`prev_open = 1`).
2. **Rodada 2 ($t=1$, em $q_1 \in V_0$):** Agora o Ambiente escolhe `req = 0`, indo para $v_{1, \text{req}=0} \in V_1$!
   * Se o Sistema escolher `open = 0`, viola $\text{open} \rightarrow X\,\text{open}$ $\implies$ vai para `ERR`!
   * Se o Sistema escolher `open = 1`, viola $\neg \text{req} \rightarrow \neg \text{open}$ $\implies$ vai para `ERR`!

Agora recalculamos o **Atrator do Ambiente $\text{Attr}_0(\{\text{ERR}\})$** passo a passo:
* **Passo 0:** $A^{(0)} = \{\text{ERR}\}$.
* **Passo 1:** Em $v_{1, \text{req}=0} \in V_1$, **todas** as escolhas (`open = 0` e `open = 1`) levam a `ERR`. Logo $v_{1, \text{req}=0} \in A^{(1)}$.
* **Passo 2:** Em $q_1 \in V_0$ (turno do Ambiente), **existe** uma jogada (`req = 0`) que leva para $v_{1, \text{req}=0} \in A^{(1)}$. Como o Ambiente controla $q_1$, ele escolhe essa aresta! Logo $q_1 \in A^{(2)}$.
* **Passo 3:** Em $v_{0, \text{req}=1} \in V_1$, a única jogada que não caía imediatamente em `ERR` (`open = 1`) leva a $q_1 \in A^{(2)}$. Logo **todas** as escolhas de $v_{0, \text{req}=1}$ levam a $A^{(2)}$, então $v_{0, \text{req}=1} \in A^{(3)}$.
* **Passo 4:** Em $q_0 \in V_0$ (estado inicial!), **existe** uma jogada do Ambiente (`req = 1`) que leva a $v_{0, \text{req}=1} \in A^{(3)}$. Logo **$q_0 \in A^{(4)} = \text{Attr}_0(\{\text{ERR}\})$**!

O estado inicial $q_0$ caiu no atrator do Ambiente! A especificação é **irrealizável**, e o próprio cálculo do atrator entregou automaticamente a **contraestratégia vencedora do Ambiente** [40, 56]:
> *Contraestratégia $g$ do Ambiente:* no ciclo $t=0$, enviar `req = 1`; no ciclo $t=1$, desligar imediatamente para `req = 0`. O Sistema é matematicamente encurralado antes mesmo de existir uma única linha de código!

---

## 4. Transdutor de Mealy vs. Máquina de Moore na Extração

Quando o estado inicial permanece fora da região perdedora do Sistema, o sintetizador extrai uma máquina de estados finita que implementa a estratégia vencedora $f$ [40, 57]. As duas convenções principais diferem no momento em que a entrada $\vec{x}_t$ é lida:

| Propriedade | Transdutor de Mealy ($\lambda : Q \times 2^{\mathcal{X}} \to 2^{\mathcal{Y}}$) | Máquina de Moore ($\lambda : Q \to 2^{\mathcal{Y}}$) |
| :--- | :--- | :--- |
| **Ordem no Ciclo $t$** | Ambiente escolhe $\vec{x}_t$ primeiro $\to$ Sistema reage com $\vec{y}_t$ no mesmo ciclo | Sistema emite $\vec{y}_t$ primeiro $\to$ Ambiente escolhe $\vec{x}_t$ |
| **Poder Expressivo** | Mais forte: consegue responder no mesmo ciclo a $\vec{x}_t$ (ex.: $\Box(r \rightarrow g)$) | Exige atraso de 1 ciclo (só garante $\Box(r \rightarrow X\, g)$) |
| **Risco em Hardware** | Pode criar laços combinacionais se dois módulos Mealy se ligarem sem registrador | Livre de laços combinacionais (saída registrada) |

Considere a especificação simples $\varphi_3 \equiv \Box(r \rightarrow (g \lor X\,g))$ ("sempre que houver pedido `r`, conceda `g` agora ou no próximo ciclo") com $\mathcal{X}=\{r\}$ e $\mathcal{Y}=\{g\}$:
* Num **transdutor de Mealy de 1 estado** $q_0$, basta a função combinacional $g = r$: ao receber $r=1$, responde imediatamente $g=1$ e fica em $q_0$; ao receber $r=0$, responde $g=0$ e fica em $q_0$.
* Numa **máquina de Moore**, como $g$ só depende do estado antes de ver $r$, ela precisa de **2 estados**: $q_{\text{idle}}$ (saída $g=0$; se $r=1$ vai para $q_{\text{grant}}$) e $q_{\text{grant}}$ (saída $g=1$; se $r=0$ volta a $q_{\text{idle}}$, se $r=1$ fica em $q_{\text{grant}}$).

```mermaid
stateDiagram-v2
    direction LR
    [*] --> q_idle
    q_idle --> q_grant: "r = 1 (emite g = 0 no ciclo atual)"
    q_idle --> q_idle: "r = 0 (emite g = 0)"
    q_grant --> q_grant: "r = 1 (emite g = 1 no ciclo atual)"
    q_grant --> q_idle: "r = 0 (emite g = 1 para atender pedido anterior)"
```

Observe passo a passo na tabela abaixo como a **Máquina de Moore** de 2 estados atende $\varphi_3 \equiv \Box(r \rightarrow (g \lor X\,g))$ mesmo sem conhecer o valor futuro de `r`:

| Ciclo $t$ | Estado Atual | Saída Moore ($g_t$) | Entrada Ambiente ($r_t$) | Próximo Estado | Verificação de $r_t \rightarrow (g_t \lor g_{t+1})$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **$t = 0$** | $q_{\text{idle}}$ | $g_0 = 0$ | $r_0 = 1$ (pedido!) | $q_{\text{grant}}$ | $g_0 = 0$, mas no próximo ciclo $g_1$ será $1$! |
| **$t = 1$** | $q_{\text{grant}}$ | $g_1 = 1$ | $r_1 = 0$ | $q_{\text{idle}}$ | Pedido de $t=0$ atendido por $X\,g$; em $t=1$ não há pedido |
| **$t = 2$** | $q_{\text{idle}}$ | $g_2 = 0$ | $r_2 = 1$ (pedido!) | $q_{\text{grant}}$ | $g_2 = 0$, próximo ciclo $g_3$ será $1$! |
| **$t = 3$** | $q_{\text{grant}}$ | $g_3 = 1$ | $r_3 = 1$ (novo pedido!) | $q_{\text{grant}}$ | Atende $r_2$ e já responde $r_3$ com $g_3 = 1$! |

---

## 5. Benefício de Engenharia e Exercícios da Semana 29

Em engenharia de sistemas críticos, o maior ganho da síntese reativa não é apenas gerar código, mas **encontrar requisitos impossíveis ou incompletos na fase de especificação** [40, 56]. Quando a spec falha, a contraestratégia do Ambiente mostra qual hipótese física ou de protocolo faltou explicitar (por exemplo, no Cenário B, faltava a assunção $\Box(\text{open} \rightarrow X\,\text{req})$ ou que o pedido permanece ativo enquanto a porta está aberta).

### Exercícios Preparatórios
1. **Classificação (Satisfatibilidade vs. Realizabilidade):** Para $\mathcal{X} = \{r\}$ e $\mathcal{Y} = \{g\}$, classifique cada fórmula abaixo como *insatisfatível*, *satisfatível mas irrealizável*, ou *realizável*, justificando com um traço ou contraestratégia:
   * $\varphi_1 \equiv \Box(r \rightarrow \Diamond g) \land \Box \neg g$
   * $\varphi_2 \equiv \Box(g \leftrightarrow X\, r)$
   * $\varphi_3 \equiv \Box(r \rightarrow (g \lor X\, g))$
2. **Cálculo de Atrator:** No Cenário B da Seção 3.2, adicione a assunção do Ambiente *"se `open` está ligado agora, `req` não pode desligar no próximo ciclo"* ($\Box(\text{open} \rightarrow X\,\text{req})$). Redesenhe as transições a partir de $q_1$ e mostre que $q_0$ sai de $\text{Attr}_0(\{\text{ERR}\})$.

> [!TIP]
> **Gabarito de Verificação Rápida (Exercício 1):**
> * $\varphi_1$: **Satisfatível** (escolha cooperativa $r=0, g=0$ sempre), mas **Irrealizável** (contraestratégia do Ambiente: enviar $r_0 = 1$ força $\Diamond g$, que entra em choque com $\Box \neg g$).
> * $\varphi_2$: **Satisfatível** ($r=0, g=0$ sempre), mas **Irrealizável** (exige prever $r_{t+1}$ no ciclo $t$).
> * $\varphi_3$: **Realizável** (implementada tanto por Mealy de 1 estado quanto por Moore de 2 estados acima).

---

## Referências

* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[8]** *GR(1) synthesis for LTL specification patterns* — [SciSpace](https://scispace.com/pdf/gr-1-synthesis-for-ltl-specification-patterns-1r7liy8k96.pdf)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[55]** *GR(1) Reactive Synthesis* — [Emergent Mind](https://www.emergentmind.com/topics/generalized-reactivity-of-rank-1-gr-1)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)
* **[57]** *Practical Synthesis of Reactive Systems from LTL Specifications via Parity Games* — [arXiv:1903.12576](https://arxiv.org/abs/1903.12576)

---

## Navegação

* **Subir:** [Estágio 15: Síntese Reativa](./README.md)
* **Próximo:** [02 — Complexidade LTL Geral (2EXPTIME) e Jogos de Paridade](./02-ltl-synthesis-complexity-and-parity-games.md)
