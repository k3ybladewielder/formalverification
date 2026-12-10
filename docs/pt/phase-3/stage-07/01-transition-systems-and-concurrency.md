# 01 — Sistemas de Transição e Modelos de Concorrência

[Índice do Estágio 07](./README.md) | [Próximo: 02 — Propriedades de Safety, Liveness e Justiça](./02-safety-liveness-and-fairness.md)

---

Imagine dois programas simples (duas *threads*) a correr no mesmo servidor e a incrementar um contador compartilhado `x`, inicialmente `0`: ambos executam uma única linha de C ou Python, `x = x + 1;`. Intuitivamente, após os dois terminarem, esperaríamos que `x` valesse `2`. Contudo, sob concorrência real numa CPU multicore, se você rodar esse código 1.000 vezes em testes unitários, quase sempre verá `x == 2` — até que, uma vez em produção, sob carga, obtém **`x == 1`**! Esse erro clássico chama-se **lost update** (*atualização perdida*).

Por que os testes tradicionais falham em apanhá-lo? Porque `x = x + 1` **não é um passo único**: o processador divide-o em três instruções separadas (`ler x`, `somar 1`, `gravar x`), e o sistema operativo pode alternar (*intercalar*) as duas *threads* em qualquer fronteira entre instruções. Para raciocinar matematicamente sobre **todas** essas alternâncias possíveis — sem depender da sorte de um teste aleatório — precisamos traduzir programas concorrentes e protocolos num objeto matemático preciso: o **Sistema de Transição (*Transition System*, $TS$)** [1, 14, 38].

---

## Conceitos e Terminologia

### 1. Os Blocos Básicos de um Sistema de Transição
* **Estado ($s \in S$):** Uma "fotografia instantânea" completa do sistema num dado momento. Num programa concorrente, o estado contém o valor de todas as variáveis globais e locais **mais** a linha atual (*program counter*, `pc`) em que cada processo se encontra [38].
* **Ação ($\alpha \in Act$):** Um nome/rótulo que identifica um passo atómico de computação (por exemplo, `load_0`, `store_1`, `send_msg`, ou uma ação interna silenciosa $\tau$, pronunciada "tau"). Ações permitem saber *qual* processo ou componente deu o passo e modelar sincronizações [38].
* **Relação de Transição ($\to \subseteq S \times Act \times S$):** O conjunto de setas $s \xrightarrow{\alpha} s'$ que descrevem de que estado $s$ o sistema pode ir para o estado seguinte $s'$ ao executar a ação $\alpha$ [38]. Se não há seta de $s$ com $\alpha$, essa ação não está habilitada em $s$.
* **Estados Iniciais ($I \subseteq S$):** Os estados em que o sistema pode começar a sua execução. Frequentemente há apenas um estado inicial ($|I| = 1$), mas quando o sistema começa com parâmetros desconhecidos, $|I|$ pode ser maior [38].
* **Proposições Atómicas ($AP$):** Um conjunto finito de perguntas booleanas (verdadeiro/falso) que nos interessam observar sobre os estados. Por exemplo, $AP = \{\text{crit}_0, \text{crit}_1, \text{x\_eq\_1}\}$ [38].
* **Função de Rotulagem ($L : S \to 2^{AP}$):** Uma tabela que associa a cada estado $s$ o subconjunto exato de proposições atómicas que são verdadeiras naquele estado. O símbolo $2^{AP}$ lê-se "o conjunto de todos os subconjuntos de $AP$" (conjunto das partes). As propriedades temporais observam **apenas** os rótulos $L(s)$ [38].
* **Não-Determinismo:** Ocorre quando, a partir de um único estado $s$, existem **duas ou mais transições possíveis** (por exemplo, o Processo 0 pode dar um passo *ou* o Processo 1 pode dar um passo; ou um pacote de rede pode ser entregue *ou* perdido). Em verificação formal, não-determinismo **não** significa aleatoriedade com probabilidades — significa *"qualquer um dos caminhos pode acontecer e o verificador tem de checar todos"* [38].

### 2. Execuções, Caminhos e Traços
* **Sucessores e Predecessores ($\text{Post}(s)$ e $\text{Pre}(s)$):** $\text{Post}(s)$ é o conjunto de todos os estados alcançáveis num único passo a partir de $s$; $\text{Pre}(s)$ é o conjunto de estados que conseguem chegar a $s$ num passo [38].
* **Estado Terminal (*Deadlock* / *Sink*):** Um estado $s$ sem nenhuma transição de saída ($\text{Post}(s) = \emptyset$). Num programa sequencial que termina `return 0`, parar é normal; num servidor ou protocolo que deve funcionar continuamente, cair num estado terminal inesperado é um erro grave de **deadlock** [38].
* **Caminho (*Path*, $\pi$):** Uma sequência maximal de estados $s_0 s_1 s_2 \dots$ começando num estado inicial $s_0 \in I$, ligada por transições válidas ($s_{i+1} \in \text{Post}(s_i)$), que ou continua infinitamente ou para num estado terminal [38].
* **Traço (*Trace*, $\text{trace}(\pi)$):** A sequência das proposições observadas ao longo de um caminho $\pi = s_0 s_1 s_2 \dots$, isto é, $\text{trace}(\pi) = L(s_0) L(s_1) L(s_2) \dots$ [38]. Se $\pi$ é infinito, $\text{trace}(\pi)$ pertence a $(2^{AP})^\omega$ — o conjunto de sequências infinitas ($\omega$-palavras) de subconjuntos de $AP$ [38].

### 3. Concorrência e Comunicação
* **Intercalação (*Interleaving*, $TS_1 \parallel TS_2$):** O modelo matemático padrão para concorrência assíncrona numa ou várias CPUs: em cada passo discreto, **apenas um** processo executa uma instrução atómica, mas a ordem de escolha entre processos é totalmente arbitrária [38]. (Mesmo quando dois núcleos executam fisicamente no mesmo ciclo de relógio, instruções sem sincronização produzem o mesmo efeito observável que alguma ordem intercalada de passos atómicos.)
* **Variáveis Partilhadas (*Shared Variables*):** Memória comum lida e escrita por múltiplos processos (como `x`, `turn`, ou `lock`).
* **Sincronização por Ações (*Handshaking* / *Rendezvous*):** Comunicação síncrona em que dois processos executam uma ação conjunta $\alpha \in H$ **no exato mesmo passo** (por exemplo, um envia e o outro recebe simultaneamente, sem *buffer* intermediário) [38].
* **Explosão de Estados (*State-Space Explosion*):** O maior obstáculo do *model checking*: ao compor $n$ processos, o número de estados combinados cresce multiplicativamente (exponencialmente em $n$) [1, 38].

---

## 1. Definição Formal de Sistema de Transição

Segundo Baier e Katoen [38], um **Sistema de Transição** é definido por seis componentes:

$$TS = (S, Act, \to, I, AP, L)$$

**Como ler em português:** *"Um sistema de transição $TS$ é composto por um conjunto de estados $S$, um conjunto de ações $Act$, uma relação de transição $\to$ que liga estados por ações, um subconjunto de estados iniciais $I$, um conjunto de proposições atómicas observáveis $AP$, e uma função $L$ que diz quais proposições valem em cada estado."*

Formalmente [38]:
1. $S$ é um conjunto de estados (dizemos que $TS$ é **finito** quando $S$, $Act$ e $AP$ são finitos).
2. $Act$ é um conjunto de ações.
3. $\to \subseteq S \times Act \times S$ é a relação de transição (escrevemos $s \xrightarrow{\alpha} s'$ para $(s, \alpha, s') \in \to$).
4. $I \subseteq S$ é o conjunto de estados iniciais.
5. $AP$ é um conjunto de proposições atómicas.
6. $L : S \to 2^{AP}$ é a função de rotulagem.

### 1.1 Por que Caminho $\neq$ Traço (e Por que Completamos Estados Terminais)?

Considere dois estados diferentes $s_1$ e $s_2$ que têm exatamente o mesmo rótulo $L(s_1) = L(s_2) = \{\text{wait}_0\}$. Embora sejam estados distintos na memória (por exemplo, com contadores internos diferentes), um observador externo que só enxerga $AP$ vê o **mesmo traço**! Além disso, para que as fórmulas das lógicas temporais (LTL e CTL) nunca precisem lidar com caminhos que "acabam no meio", costuma-se eliminar estados terminais legítimos adicionando uma autotransição artificial silenciosa (*stuttering*) $s_{\text{done}} \xrightarrow{\tau} s_{\text{done}}$ [38]. Assim, todo caminho maximal é infinito:

$$\text{Traces}(TS) = \{ L(s_0) L(s_1) L(s_2) \dots \mid s_0 \in I \text{ e } \forall i \ge 0.\; s_i \to s_{i+1} \} \subseteq (2^{AP})^\omega$$

**Como ler em português:** *"O conjunto de traços de $TS$ é formado por todas as sequências infinitas de rótulos $L(s_0) L(s_1) \dots$ geradas pelos caminhos que começam num estado inicial e seguem transições válidas para sempre."*

---

## 2. Exemplo Trabalhado Passo a Passo: Construindo o $TS$ de um *Lost Update*

Vamos construir **do zero**, estado por estado, o Sistema de Transição do problema que abriu este módulo: dois processos $P_0$ e $P_1$ incrementando `x` (inicialmente `0`) sem trava (*mutex*).

Em nível de instrução atómica, cada processo $P_i$ ($i \in \{0, 1\}$) possui um registrador local privado $r_i$ e executa três passos, passando pelas localizações (*program counters*) `l0`, `l1`, `l2`, `done`:
* `l0 -> l1`: ação `load_i`, faz $r_i := x$ (lê a memória compartilhada para o registrador).
* `l1 -> l2`: ação `add_i`, faz $r_i := r_i + 1$ (soma no registrador privado).
* `l2 -> done`: ação `store_i`, faz $x := r_i$ (grava o resultado de volta na memória).
* `done -> done`: ação silenciosa $\tau$ (permanece terminado).

### Passo 1: Definir o formato de um estado
Um estado precisa capturar tudo o que afeta o futuro: `s = (pc0, pc1, x, r0, r1)`.
* Inicialmente, `x = 0`, `r0 = 0`, `r1 = 0`, e ambos os processos estão em `l0`.
* Portanto, $I = \{ s_0 \}$, onde $s_0 = (\text{l0}, \text{l0}, x=0, r_0=0, r_1=0)$.

### Passo 2: Definir $AP$ e $L$
Queremos verificar se, quando ambos terminam, `x == 2`. Logo escolhemos:
$$AP = \{ \text{both\_done}, \text{x\_is\_2} \}$$
Por exemplo:
* Em $s_0 = (\text{l0}, \text{l0}, 0, 0, 0)$: nenhum terminou e $x=0$, logo $L(s_0) = \emptyset$.
* Num estado final bom $(\text{done}, \text{done}, 2, 1, 2)$: ambos terminaram e $x=2$, logo $L(s) = \{\text{both\_done}, \text{x\_is\_2}\}$.
* Num estado final com erro $(\text{done}, \text{done}, 1, 1, 1)$: ambos terminaram e $x=1$, logo $L(s) = \{\text{both\_done}\}$.

### Passo 3: Explorar as transições por intercalação
A partir de $s_0 = (\text{l0}, \text{l0}, 0, 0, 0)$, dois passos estão habilitados: `load_0` (de $P_0$) ou `load_1` (de $P_1$). Vamos traçar dois caminhos diferentes na mesma estrutura:

1. **Execução Sequencial (sem problema — parece funcionar nos testes!):**
   * $s_0 = (\text{l0}, \text{l0}, 0, 0, 0) \xrightarrow{\text{load\_0}} (\text{l1}, \text{l0}, 0, 1\text{? não, } r_0=0, 0)$
   * $\xrightarrow{\text{add\_0}} (\text{l2}, \text{l0}, 0, 1, 0) \xrightarrow{\text{store\_0}} (\text{done}, \text{l0}, x=1, 1, 0)$
   * $\xrightarrow{\text{load\_1}} (\text{done}, \text{l1}, 1, 1, r_1=1) \xrightarrow{\text{add\_1}} (\text{done}, \text{l2}, 1, 1, 2) \xrightarrow{\text{store\_1}} s_{\text{ok}} = (\text{done}, \text{done}, x=2, 1, 2)$.
   * Rótulo final: $L(s_{\text{ok}}) = \{\text{both\_done}, \text{x\_is\_2}\}$. Tudo certo aqui!

2. **Execução Intercalada Adversária (*Lost Update*!):**
   * $s_0 = (\text{l0}, \text{l0}, 0, 0, 0) \xrightarrow{\text{load\_0}} s_1 = (\text{l1}, \text{l0}, 0, 0, 0)$ ($P_0$ leu $x=0$).
   * **O escalonador troca para $P_1$!** $s_1 \xrightarrow{\text{load\_1}} s_2 = (\text{l1}, \text{l1}, 0, 0, 0)$ ($P_1$ também leu $x=0$!).
   * $s_2 \xrightarrow{\text{add\_0}} s_3 = (\text{l2}, \text{l1}, 0, 1, 0)$ ($P_0$ calcula $r_0=1$).
   * $s_3 \xrightarrow{\text{add\_1}} s_4 = (\text{l2}, \text{l2}, 0, 1, 1)$ ($P_1$ calcula $r_1=1$).
   * $s_4 \xrightarrow{\text{store\_0}} s_5 = (\text{done}, \text{l2}, x=1, 1, 1)$ ($P_0$ grava `1`).
   * $s_5 \xrightarrow{\text{store\_1}} s_{\text{bug}} = (\text{done}, \text{done}, x=1, 1, 1)$ ($P_1$ sobrescreve `x` com `1`!).
   * Rótulo final: $L(s_{\text{bug}}) = \{\text{both\_done}\}$ — **`x_is_2` é FALSO!**

Quantas combinações de ordem existem ao todo? Com 3 passos em $P_0$ e 3 passos em $P_1$, existem $\binom{6}{3} = \frac{6!}{3!3!} = 20$ intercalações completas possíveis. O *model checker* constrói o grafo completo e encontra imediatamente o caminho de 6 passos até $s_{\text{bug}}$.

---

## 3. Regras Formais de Composição Paralela ($TS_1 \parallel TS_2$)

Quando dois processos $TS_1$ e $TS_2$ sincronizam num conjunto de ações partilhadas $H \subseteq Act_1 \cap Act_2$ (por exemplo, $H = \{\text{enviar\_msg}\}$ onde um envia e outro recebe no mesmo instante), o produto $TS_1 \parallel_H TS_2$ segue três regras operacionais (chamadas regras SOS — *Structural Operational Semantics*) [38]:

1. **Passo independente de $TS_1$** (quando $\alpha \notin H$):
   $$\frac{s_1 \xrightarrow{\alpha}_1 s_1'}{\langle s_1, s_2 \rangle \xrightarrow{\alpha} \langle s_1', s_2 \rangle}$$
   *(Leia: se $TS_1$ pode ir de $s_1$ para $s_1'$ sem precisar de sincronizar, o sistema composto avança apenas a componente $s_1$, mantendo $s_2$ parada.)*
2. **Passo independente de $TS_2$** (quando $\alpha \notin H$):
   $$\frac{s_2 \xrightarrow{\alpha}_2 s_2'}{\langle s_1, s_2 \rangle \xrightarrow{\alpha} \langle s_1, s_2' \rangle}$$
3. **Sincronização (*Handshaking*)** (quando $\alpha \in H$):
   $$\frac{s_1 \xrightarrow{\alpha}_1 s_1' \quad \land \quad s_2 \xrightarrow{\alpha}_2 s_2'}{\langle s_1, s_2 \rangle \xrightarrow{\alpha} \langle s_1', s_2' \rangle}$$
   *(Leia: se $\alpha$ é uma ação de sincronização, os dois processos têm de estar ambos prontos para executar $\alpha$ juntos; caso contrário, o que chegou primeiro espera bloqueado pelo outro.)*

Quando os processos comunicam por **variáveis partilhadas** em vez de canais síncronos ($H = \emptyset$), cada processo é descrito por um **Grafo de Programa ($PG$)** com guardas booleanas (como `y > 0`) e efeitos sobre variáveis (`y := y - 1`). O estado composto tem a forma $\langle \ell_1, \ell_2, \eta \rangle$, onde $\eta$ é o valor atual das variáveis [38].

```mermaid
flowchart TD
    subgraph P1 ["Processo 1 (Semáforo Binário)"]
        N1["noncrit1"] -->|"req1: y > 0 / y := y - 1"| C1["crit1"]
        C1 -->|"rel1 / y := y + 1"| N1
    end
    subgraph P2 ["Processo 2 (Semáforo Binário)"]
        N2["noncrit2"] -->|"req2: y > 0 / y := y - 1"| C2["crit2"]
        C2 -->|"rel2 / y := y + 1"| N2
    end
    subgraph TS ["TS Alcançável (Estado = (l1, l2, y))"]
        S0["(noncrit1, noncrit2, y=1)"]
        S1["(crit1, noncrit2, y=0)"]
        S2["(noncrit1, crit2, y=0)"]
        S0 -->|"req1"| S1
        S0 -->|"req2"| S2
        S1 -->|"rel1"| S0
        S2 -->|"rel2"| S0
    end
```

Observe na figura acima: o produto cartesiano teórico tem $2 \times 2 \times 2 = 8$ combinações possíveis para `(l1, l2, y)` (incluindo `(crit1, crit2, y=0)`), mas **apenas 3 estados são alcançáveis** a partir de `(noncrit1, noncrit2, y=1)`! Vamos escrever a 6-tupla formal completa $TS_{\text{sem}} = (S, Act, \to, I, AP, L)$ deste semáforo binário passo a passo [38]:

* **$S$:** $\{ s_0 = (\text{noncrit}_1, \text{noncrit}_2, 1),\; s_1 = (\text{crit}_1, \text{noncrit}_2, 0),\; s_2 = (\text{noncrit}_1, \text{crit}_2, 0) \}$ (ou todos os 8 vetores, sendo 5 inalcançáveis).
* **$Act$:** $\{ \text{req}_1, \text{rel}_1, \text{req}_2, \text{rel}_2 \}$.
* **$\to$:** $\{ (s_0, \text{req}_1, s_1),\; (s_1, \text{rel}_1, s_0),\; (s_0, \text{req}_2, s_2),\; (s_2, \text{rel}_2, s_0) \}$.
* **$I$:** $\{ s_0 \}$ (o semáforo começa livre, $y = 1$).
* **$AP$:** $\{ \text{crit}_1, \text{crit}_2 \}$.
* **$L$:** $L(s_0) = \emptyset$, $L(s_1) = \{\text{crit}_1\}$, $L(s_2) = \{\text{crit}_2\}$.

Como em nenhum estado alcançável $\{ \text{crit}_1, \text{crit}_2 \} \subseteq L(s)$, provamos por inspeção exaustiva que a exclusão mútua vale [38]!

---

## 4. O Algoritmo de Peterson e o Impacto da Granularidade

No algoritmo de **Peterson** para dois processos $P_0$ e $P_1$, não há instrução de semáforo fornecida pelo hardware; os processos usam apenas leituras e escritas normais em três variáveis partilhadas: `b[0]`, `b[1]` (booleanos inicialmente `false` indicando "quero entrar") e `turn` ($\in \{0, 1\}$, indicando "cedência de vez") [38]. Cada processo $P_i$ ($j = 1 - i$) executa:

1. `noncrit_i`: trabalho normal $\to$ `b[i] := true` (anuncia interesse) $\to$ `turn := j` (cede a vez educadamente).
2. `wait_i`: espera enquanto `b[j] == true && turn == j`.
3. `crit_i`: secção crítica (onde $crit_i \in L(s)$).
4. Saída: `b[i] := false` $\to$ volta a `noncrit_i`.

### 4.1 Rastreio Passo a Passo de Como a Ordem Invertida Quebra Peterson
Suponha que um programador inverta a ordem das duas primeiras instruções para `turn := j` **antes** de `b[i] := true`, usando estados `(pc0, pc1, b0, b1, turn)`:

| Passo | Processo / Ação | Estado resultante `(pc0, pc1, b0, b1, turn)` | O que aconteceu? |
| :--- | :--- | :--- | :--- |
| **0** | Inicial $s_0$ | `(noncrit, noncrit, F, F, 0)` | Ambos fora da secção crítica |
| **1** | $P_0$: `turn := 1` | `(set_b0, noncrit, F, F, 1)` | $P_0$ cedeu a vez, mas ainda **não** ligou `b0`! |
| **2** | $P_1$: `turn := 0` | `(set_b0, set_b1, F, F, 0)` | $P_1$ também ainda não ligou `b1` |
| **3** | $P_1$: `b[1] := true` | `(set_b0, wait, F, T, 0)` | $P_1$ chega em `wait` vendo `b0 == F`! |
| **4** | $P_1$: testa guarda | `(set_b0, crit, F, T, 0)` | `b0 == F`, logo $P_1$ **entra em `crit`!** |
| **5** | $P_0$: `b[0] := true` | `(wait, crit, T, T, 0)` | $P_0$ liga `b0` e testa guarda; mas **`turn == 0`!** |
| **6** | $P_0$: testa guarda | **`(crit, crit, T, T, 0)`** | `turn != 1`, logo $P_0$ **também entra em `crit`!** |

Em apenas 6 passos atómicos de intercalação, os dois processos invadem a secção crítica juntos — um erro impossível de perceber se alguém modelasse `turn := j; b[i] := true` como um único passo atómico artificial!

Observe como a escolha de **granularidade atómica** muda tudo na modelagem:

| Decisão de Modelagem | Efeito no Espaço de Estados | Consequência Prática |
| :--- | :--- | :--- |
| **Granularidade Fina:** `b[i] := true` e `turn := j` em **dois passos separados** | Cria mais estados intermediários | Fiel à CPU real; se alguém inverter a ordem (`turn := j` antes de `b[i] := true`), o $TS$ descobre o bug onde ambos entram juntos em `crit_0` e `crit_1`! [38] |
| **Granularidade Grossa Artificial:** juntar `b[i] := true; turn := j;` num único passo atómico | Menos estados, verificação mais rápida | **Esconde bugs reais!** Mascararia o erro da ordem invertida se a CPU não tiver operação atómica composta |
| **Domínios de Variáveis Grandes:** usar `int32` em vez de `0..2` | $2^{32}$ valores por variável | Explosão imediata de estados; exige abstração ou métodos simbólicos (Estágios 09–10) [1, 38] |
| **Escala em Processos ($N$):** passar de 2 para 10 processos | Cresce como $O(|S_1|^N)$ | Intercalação ingénua explode; exige POR e simetria (Estágio 08) [1, 38] |

---

## 5. Armadilhas Críticas

1. **Confundir $S_1 \times S_2$ com Estados Alcançáveis:** Ter o estado `(crit1, crit2)` na tabela teórica de combinações não significa erro — só é erro se existir um caminho a partir de $I$ até ele [38].
2. **Esquecer Estados Terminais (*Deadlocks* Silenciosos):** Antes de verificar propriedades temporais sobre traços infinitos, confirme sempre se nenhum estado indesejado tem $\text{Post}(s) = \emptyset$. Caso contrário, a extensão artificial $s \xrightarrow{\tau} s$ pode mascarar um bloqueio grave [38].
3. **Atomicidade Otimista Demais:** Se você modelar `x := x + 1` como uma única transição indivisível num modelo de memória partilhada sem *locks*, o verificador dirá "seguro" enquanto o programa em C/Rust perde atualizações em produção.

---

## 6. Roteiro de Laboratório (Semana 13 — Parte 1)

Baseado no roteiro da Semana 13 [14, 38]:

1. **Construção Manual de $TS$:**
   * Escolha o algoritmo de **Peterson** (com `b[i] := true` e `turn := 1 - i` como passos separados) ou o **semáforo binário** da Secção 3.
   * Escreva explicitamente a 6-tupla $TS = (S, Act, \to, I, AP, L)$ usando $AP = \{\text{wait}_0, \text{crit}_0, \text{wait}_1, \text{crit}_1\}$.
2. **Exploração em Largura (BFS) no Papel:**
   * A partir de $I$, liste camada por camada (distância 0, 1, 2, ...) todos os estados alcançáveis até nenhum estado novo aparecer, desenhando o grafo resultante.
   * Confirme que em nenhum estado alcançável $\{\text{crit}_0, \text{crit}_1\} \subseteq L(s)$.
3. **Injeção de Bug de Ordem:**
   * Troque a ordem em Peterson para `turn := 1 - i` antes de `b[i] := true` e escreva o caminho exato $s_0 \to s_1 \to \dots \to s_{\text{erro}}$ onde ambos os processos ficam simultaneamente na secção crítica [38].

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[14]** Principles of Model Checking - Wikipedia.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 2: *Modelling Concurrent Systems*).

---

## Navegação

* **Topo:** [Índice do Estágio 07](./README.md)
* **Próximo:** [02 — Propriedades de Safety, Liveness e Justiça (Fairness)](./02-safety-liveness-and-fairness.md)
