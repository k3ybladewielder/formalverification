# 02 — Propriedades de Safety, Liveness e Justiça (Fairness)

[Índice do Estágio 07](./README.md) | [Anterior: 01 — Sistemas de Transição e Modelos de Concorrência](./01-transition-systems-and-concurrency.md) | [Próximo: 03 — Lógicas Temporais LTL, CTL e CTL*](./03-ltl-and-ctl-temporal-logics.md)

---

Suponha que já construiu o Sistema de Transição $TS$ do seu sistema concorrente. Agora precisa responder: **o que significa o sistema "funcionar corretamente"?** Na prática, engenheiros misturam três falhas muito diferentes quando dizem "o sistema travou":
* ***Deadlock* (bloqueio mútuo):** ninguém consegue avançar — por exemplo, a *Thread A* segura o *Lock 1* esperando o *Lock 2*, e a *Thread B* segura o *Lock 2* esperando o *Lock 1*. O sistema congelou num estado sem saída ($\text{Post}(s) = \emptyset$).
* ***Livelock* (bloqueio ativo):** os processos continuam a executar instruções (o uso de CPU está em 100%!), mas andam em círculos sem nunca fazer progresso útil — como duas pessoas num corredor que dão o passo para o mesmo lado repetidamente e nunca se cruzam.
* ***Starvation* (inanição):** o sistema como um todo continua a progredir (outros processos entram e saem normalmente da secção crítica), mas um processo específico nunca recebe a vez e fica esperando para sempre.

Estas falhas dividem-se em duas categorias matemáticas fundamentais: **Safety** ("algo mau nunca acontece", violado num instante finito como o *deadlock*) e **Liveness** ("algo bom acaba por acontecer", violado apenas numa execução infinita como *livelock* e *starvation*). Mais importante ainda: em modelos concorrentes por intercalação, se não restringirmos escalonadores absurdos através de **justiça (*fairness*)**, quase toda propriedade de *liveness* falha artificialmente [38].

| Tipo de Falha | Comportamento do $TS$ | Classe Temporal | Exemplo Mínimo em 2 Processos |
| :--- | :--- | :--- | :--- |
| ***Deadlock*** | Atinge um estado terminal sem nenhuma saída ($\text{Post}(s) = \emptyset$) [38] | ***Safety*** (prefixo finito mau até ao travamento) | $P_0$ segura $L_1$ e espera $L_2$; $P_1$ segura $L_2$ e espera $L_1$ |
| ***Livelock*** | O sistema continua a transicionar num ciclo, mas nenhum processo faz progresso útil | ***Liveness*** (execução infinita em ciclo improdutivo) | $P_0$ e $P_1$ pegam $L_1$/$L_2$, veem conflito, soltam ambos e repetem eternamente |
| ***Starvation*** | Um processo progride normalmente enquanto outro fica esquecido para sempre | ***Liveness*** (lasso infinito ignorando um processo) | $P_0$ entra e sai do semáforo infinitas vezes; $P_1$ nunca é escalonado [38] |

---

## Conceitos e Terminologia

### 1. Propriedades Lineares, *Safety* e *Liveness*
* **Propriedade Linear ($P \subseteq (2^{AP})^\omega$):** Um conjunto que contém todos os traços infinitos considerados "bons" ou aceitáveis. Dizemos que o sistema satisfaz a propriedade ($TS \models P$) quando **todo** traço possível do sistema está dentro de $P$: $\text{Traces}(TS) \subseteq P$ [38].
* **Invariante ($\Phi$):** O caso mais simples e comum de *safety*: uma condição booleana $\Phi$ (como `!(crit_0 && crit_1)`) que deve ser verdadeira em **todos** os estados alcançáveis do sistema [38].
* **Propriedade de Segurança (*Safety*):** "Algo mau nunca acontece" (*nothing bad ever happens*). A sua assinatura matemática é: sempre que um traço viola a propriedade, a violação já está consumada num **tempo finito** — não há volta a dar [38].
* **Prefixo Mau (*Bad Prefix*, $\hat{\sigma}$):** Uma sequência finita de observações $\hat{\sigma} \in (2^{AP})^+$ que já violou irremediavelmente uma propriedade de *safety*, de modo que **nenhuma continuação futura** conseguirá consertar a execução [38].
* **Propriedade de Vivacidade (*Liveness*):** "Algo bom acaba por acontecer" (*something good eventually happens*). Significa que, não importa o quão longo seja o histórico finito já percorrido, o sistema **ainda pode** cumprir a promessa no futuro [38].
* **Lasso (Laço):** A forma padrão de qualquer contraexemplo infinito num $TS$ finito: um **prefixo finito** $\hat{\sigma}_1$ que leva até um estado, seguido de um **ciclo** $\hat{\sigma}_2$ que se repete eternamente ($\hat{\sigma}_1 (\hat{\sigma}_2)^\omega$) [38]. Como um $TS$ finito tem número limitado de estados, todo traço infinito que nunca cumpre uma promessa tem obrigatoriamente de repetir estados formando um *lasso*!

### 2. Justiça (*Fairness*)
* **Inanição Espúria (*Spurious Starvation*):** Um falso alarme gerado pelo verificador quando o modelo permite que o escalonador execute apenas o Processo 0 para sempre, ignorando completamente o Processo 1 que estava pronto para correr [38].
* **Justiça Incondicional (*Unconditional Fairness*):** Exige que certas ações ocorram infinitas vezes, quer estejam habilitadas ou não (pouco realista se um processo pode ficar legitimamente bloqueado num semáforo) [38].
* **Justiça Fraca (*Weak Fairness* / *Justice*):** *"Quem fica continuamente pronto para avançar não pode ser ignorado para sempre."* Se uma ação permanece **continuamente habilitada** sem interrupção a partir de algum instante, ela tem de ser executada infinitas vezes [38].
* **Justiça Forte (*Strong Fairness* / *Compassion*):** *"Quem tem oportunidades repetidas acaba por conseguir avançar."* Se uma ação fica habilitada **infinitas vezes** (mesmo que perca a habilitação nos intervalos entre uma oportunidade e outra), ela tem de ser executada infinitas vezes [38].

---

## 1. Taxonomia Formal: *Safety* vs. *Liveness*

Frases informais enganam: por exemplo, *"o servidor responde em no máximo 5 segundos"* parece "algo bom acontecer" (*liveness*), mas na verdade é **safety**! Por quê? Porque se aos 6 segundos ainda não houve resposta, a propriedade **já foi violada para sempre** — esse prefixo de 6 segundos é um prefixo mau irreparável! Por isso precisamos das definições formais de Baier & Katoen [38]:

### 1.1 Definição Formal de *Safety*

$$P \text{ é } \textit{safety} \iff \forall \sigma \notin P,\; \exists \hat{\sigma} \in \text{pref}(\sigma) \text{ finito tal que } \forall \sigma' \in (2^{AP})^\omega,\; \hat{\sigma}\sigma' \notin P$$

**Como ler em português:** *"Uma propriedade $P$ é de segurança (*safety*) quando, para todo traço mau $\sigma$ que falha em $P$, existe um pedaço inicial finito $\hat{\sigma}$ (o prefixo mau) tal que, não importa o que aconteça depois ($\sigma'$), nenhuma extensão infinita $\hat{\sigma}\sigma'$ jamais pertencerá a $P$."*

**Exemplos concretos de prefixo mau:**
* **Exclusão mútua** ("nunca ambos na secção crítica"): se no passo 4 temos $\{\text{crit}_0, \text{crit}_1\}$, o prefixo finito até o passo 4 já é um prefixo mau; mesmo que ambos saiam no passo 5, o erro já aconteceu.
* **Ausência de *deadlock***: atingir um estado sem saídas no passo $k$ é um prefixo mau de comprimento $k$.
* **Protocolo pedido-resposta com prazo fixo**: se `req` ocorreu no passo 1 e os passos 2, 3 e 4 não tiveram `ack`, o prefixo de 4 passos já violou "resposta em até 3 passos".

### 1.2 Definição Formal de *Liveness*

$$P \text{ é } \textit{liveness} \iff \forall \hat{\sigma} \in (2^{AP})^*,\; \exists \sigma' \in (2^{AP})^\omega \text{ tal que } \hat{\sigma}\sigma' \in P$$

**Como ler em português:** *"Uma propriedade $P$ é de vivacidade (*liveness*) quando, para qualquer histórico finito $\hat{\sigma}$ que o sistema tenha percorrido até agora, existe sempre alguma continuação infinita possível $\sigma'$ que ainda consegue satisfazer $P$."*

Consequência direta: uma propriedade de *liveness* **não possui prefixos maus** ($\text{BadPref}(P) = \emptyset$). Você nunca pode apontar para o passo 1.000 e dizer "falhou por aqui", porque no passo 1.001 a promessa ainda poderia ser cumprida! Logo, o único modo de provar que *liveness* falhou é exibir uma **execução infinita inteira** — num $TS$ finito, um **lasso** [38].

### 1.3 Teorema de Decomposição de Alpern e Schneider (1985)

E quanto a especificações mistas, como *"Nunca há dois processos na secção crítica **e** todo pedido eventual recebe resposta"*? Alpern e Schneider provaram um teorema surpreendente: **toda** propriedade linear pode ser quebrada em exatamente duas peças — uma de *safety* e uma de *liveness* [38]:

$$P = P_{\text{safe}} \cap P_{\text{live}}$$

**Como ler em português:** *"Qualquer propriedade linear $P$ é exatamente a interseção de uma propriedade de segurança $P_{\text{safe}}$ com uma propriedade de vivacidade $P_{\text{live}}$."*

#### Exemplo Trabalhado da Decomposição
Considere o requisito composto $P$: *"Nunca ocorre colisão (`!(crit0 && crit1)`) **e** toda requisição (`req`) recebe confirmação (`ack`) eventualmente."*
1. **Qual é a parte $P_{\text{safe}}$?** Todos os traços onde nunca há `{crit0, crit1}` no mesmo estado. Se houver colisão no passo 5, temos um **prefixo mau de tamanho 5**.
2. **Qual é a parte $P_{\text{live}}$?** Se construíssemos apenas *"todo `req` recebe `ack`"*, ela não seria pura *liveness* se exigisse a invariante junto — mas definimos $P_{\text{live}}$ topologicamente como *"ou o traço cumpre $P$ inteiro, ou já violou $P_{\text{safe}}$ num prefixo finito"* ($\text{closure}(P) = P_{\text{safe}}$, e $P_{\text{live}} = P \cup ((2^{AP})^\omega \setminus P_{\text{safe}})$) [38]!
   * Veja por que $P_{\text{live}}$ é pura *liveness*: dado qualquer prefixo finito $\hat{\sigma}$, ou ele já quebrou `!(crit0 && crit1)` (então qualquer extensão cai em $(2^{AP})^\omega \setminus P_{\text{safe}} \subseteq P_{\text{live}}$!), ou ainda não quebrou (então podemos estendê-lo respondendo todos os `req`s pendentes com `ack` sem colidir)!
3. **Na prática das ferramentas:** Todo *model checker* separa os algoritmos em duas famílias — alcançabilidade (BFS/DFS) para checar $P_{\text{safe}}$ e busca de ciclos (*lassos*) para checar $P_{\text{live}}$ [38].

### 1.4 Diferenciando *Deadlock*, *Livelock* e *Starvation* no Grafo de Estados
Veja como os três erros aparecem em grafos de transição minúsculos:
* **Deadlock (estado sem saída):** $s_0 \xrightarrow{\text{lock}_A} s_1 \xrightarrow{\text{lock}_B\text{?}} \emptyset$. Em $s_1$, $\text{Post}(s_1) = \emptyset$. É uma violação de ***safety***: o prefixo $[s_0, s_1]$ já condenou a execução.
* **Livelock (ciclo sem progresso):** $s_0 \xrightarrow{\text{tenta}} s_1 \xrightarrow{\text{colide\_recua}} s_0$. O sistema alterna entre $s_0$ e $s_1$ com CPU em 100%, mas `progresso` nunca ocorre no ciclo $(s_0 s_1)^\omega$ — violação de ***liveness***.
* **Starvation (ciclo onde só um avança):** $s_0 \xrightarrow{\text{P0\_entra}} s_1 \xrightarrow{\text{P0\_sai}} s_0$, enquanto $s_0 \xrightarrow{\text{P1\_entra}} s_2$ existe na árvore, mas o escalonador escolhe sempre $(s_0 s_1)^\omega$ — violação de ***liveness*** que exige **fairness** [38].

```mermaid
flowchart LR
    P["Propriedade Linear P"] -->|"Teorema de Alpern-Schneider"| DEC["P = P_safe ∩ P_live"]
    DEC --> SAFE["P_safe: Violada por Prefixo Finito Mau"]
    DEC --> LIVE["P_live: Violada apenas por Lasso Infinito"]
    SAFE --> BFS["Algoritmo: Alcançabilidade (BFS / DFS)"]
    LIVE --> NDFS["Algoritmo: Deteção de Ciclos + Justiça"]
```

---

## 2. Por que *Fairness* Existe — e a Diferença Entre Fraca e Forte

Voltemos ao sistema de **dois processos com semáforo binário** ($y \in \{0, 1\}$) do Módulo 01:
* $P_0$ alterna `noncrit0` $\xrightarrow{\text{req}_0\,(y>0)}$ `crit0` $\xrightarrow{\text{rel}_0}$ `noncrit0`.
* $P_1$ alterna `noncrit1` $\xrightarrow{\text{req}_1\,(y>0)}$ `crit1` $\xrightarrow{\text{rel}_1}$ `noncrit1`.

Queremos provar a propriedade de *liveness* *"Se $P_1$ quer entrar, eventualmente $P_1$ entra"*. Num modelo sem restrições de justiça, o verificador explora o seguinte **lasso** perfeitamente válido no grafo de transição:
$$(\text{noncrit}_0, \text{noncrit}_1, y=1) \xrightarrow{\text{req}_0} (\text{crit}_0, \text{noncrit}_1, y=0) \xrightarrow{\text{rel}_0} (\text{noncrit}_0, \text{noncrit}_1, y=1) \xrightarrow{\text{req}_0} \dots$$

Neste ciclo infinito, $P_0$ pega e solta o semáforo infinitas vezes, enquanto $P_1$ **nunca** é escolhido pelo escalonador! Isso viola a ausência de inanição, mas numa máquina real com escalonador razoável não esperamos que um processo pronto seja ignorado eternamente. Para filtrar esses caminhos patológicos, definimos regras de justiça [38]:

### 2.1 Comparação dos Três Níveis de Justiça

| Nível | Fórmula sobre a ação $a$ | Como ler em português | O que exige na prática |
| :--- | :--- | :--- | :--- |
| **Incondicional** | $\Box \Diamond \, \text{taken}(a)$ | *"Sempre eventualmente a ação $a$ é executada"* | $a$ acontece infinitas vezes, mesmo se bloqueada (raro) |
| **Justiça Fraca (WF)** | $\Diamond \Box \, \text{enabled}(a) \to \Box \Diamond \, \text{taken}(a)$ | *"Se $a$ ficar **sempre** habilitada a partir de algum ponto, então é executada infinitas vezes"* | Proíbe ignorar um processo que nunca perde a vez de rodar (ex.: Peterson) [38] |
| **Justiça Forte (SF)** | $\Box \Diamond \, \text{enabled}(a) \to \Box \Diamond \, \text{taken}(a)$ | *"Se $a$ ficar habilitada **infinitas vezes** (mesmo intermitentemente), então é executada infinitas vezes"* | Necessária em recursos disputados como semáforos e filas [38] |

Observe a implicação estrita entre elas:
$$\text{Incondicional} \implies \text{Justiça Forte (SF)} \implies \text{Justiça Fraca (WF)}$$
*(Toda execução fortemente justa também é fracamente justa, mas o contrário é falso!)*

### 2.2 Passo a Passo: Por que *Weak Fairness* Falha no Semáforo?

Analisemos o **lasso exato** do semáforo acima passo a passo, anotando em cada instante $t = 0, 1, 2, 3, \dots$ o estado do sistema, se a ação $\text{req}_1$ está habilitada (`enabled`) e se foi executada (`taken`):

| Passo $t$ | Estado `(l0, l1, y)` | Ação executada | `enabled(req_1)`? | `taken(req_1)`? | O que acontece com $P_1$? |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0** | `(noncrit0, noncrit1, y=1)` | $\text{req}_0$ | **Sim** (`y == 1`) | Não | $P_1$ podia entrar, mas escalonador escolheu $P_0$ |
| **1** | `(crit0, noncrit1, y=0)` | $\text{rel}_0$ | **Não** (`y == 0`) | Não | Semáforo ocupado: $\text{req}_1$ foi **desabilitada**! |
| **2** | `(noncrit0, noncrit1, y=1)` | $\text{req}_0$ | **Sim** (`y == 1`) | Não | $P_0$ solta e já pega de novo antes de $P_1$! |
| **3** | `(crit0, noncrit1, y=0)` | $\text{rel}_0$ | **Não** (`y == 0`) | Não | Desabilitada novamente! |
| **$\dots$** | *(ciclo infinito $0 \leftrightarrow 1$)* | $\text{req}_0, \text{rel}_0, \dots$ | **Oscila `V, F, V, F...`** | **Sempre `F`!** | $P_1$ sofre **inanição eterna** |

Pergunte agora às duas definições sobre essa tabela infinita:
* **Esse ciclo viola Justiça Fraca (WF) para $\text{req}_1$?** **NÃO!** A premissa de WF é $\Diamond \Box \, \text{enabled}(\text{req}_1)$ ("a partir de algum passo $t$, `enabled(req_1)` é sempre `V` sem interrupção"). Como `enabled(req_1)` cai para `F` em todo passo ímpar ($t=1, 3, 5, \dots$), a premissa de WF é **falsa** e a implicação `F -> ...` passa vacuamente! Portanto, mesmo com WF ativado, o *model checker* continua reportando *starvation* de $P_1$ [38].
* **Esse ciclo viola Justiça Forte (SF) para $\text{req}_1$?** **SIM!** A premissa de SF é $\Box \Diamond \, \text{enabled}(\text{req}_1)$ ("`enabled(req_1)` volta a ser `V` infinitas vezes"). Como ela vale `V` em todos os passos pares ($t=0, 2, 4, \dots$), a premissa é **verdadeira** e SF exige que `taken(req_1)` seja `V` infinitas vezes. Como `taken(req_1)` é sempre `F`, a tabela **viola SF** — logo o verificador descarta esse *lasso* irreal e prova que $P_1$ entra! [38]

---

## 3. A Regra de Ouro: Justiça Nunca Conserta *Safety*

Um teorema fundamental de Baier & Katoen [38] garante que **pressupostos de justiça realizáveis (como WF e SF) não alteram a validade de nenhuma propriedade de *safety***:

$$TS \models_{\text{WF/SF}} P_{\text{safe}} \iff TS \models P_{\text{safe}}$$

**Por quê?** Porque se um sistema viola uma propriedade de *safety*, ele possui um **prefixo finito mau** $\hat{\sigma}$ alcançável em poucos passos. Depois de cometer o erro nesse prefixo finito, o sistema pode continuar executando de forma perfeitamente justa pelo resto da eternidade ($\hat{\sigma}\sigma_{\text{justo}}$), e esse caminho justo continuará violando *safety* [38]!

> [!IMPORTANT]
> **Regra prática:** Se uma propriedade de *safety* (como exclusão mútua ou invariante de dados) falhar, **jamais** tente "consertá-la" adicionando *fairness* — isso não funcionará ou indicará que você criou uma hipótese de justiça contraditória (*vacuity*). *Fairness* existe exclusivamente para propriedades de *liveness* [38].

### 3.1 Guia Rápido de Classificação (Checklist Mental)
Para classificar qualquer requisito em português na prática, faça duas perguntas em ordem:
1. **"Existe algum instante finito em que eu já possa bater o martelo dizendo 'perdeu, nunca mais dá para consertar'?"**
   * Se **SIM** $\implies$ tem componente de ***Safety*** (ou é pura *safety*, ex.: prazos fixos como `<= 3 passos`, invariantes, ausência de *deadlock*).
2. **"Se o sistema adiar o requisito por 1 milhão de passos, ainda pode cumpri-lo no passo 1 milhão e um?"**
   * Se **SIM para qualquer histórico finito válido** $\implies$ é pura ***Liveness*** (ex.: `eventualmente responde`, `infinitas vezes ocorre`).
   * Se misturar os dois (ex.: *"nunca falha E responde eventualmente"*), use Alpern–Schneider e separe em $P_{\text{safe}} \land P_{\text{live}}$ [38]!

---

## 4. Armadilhas Críticas

1. **Justiça Forte Irrealista:** Provar *starvation freedom* assumindo SF para um *spinlock* ou fila onde o hardware real não garante justiça entre núcleos (um núcleo mais próximo da cache L3 pode vencer 100% das disputas!) dá uma falsa sensação de segurança. Use SF apenas quando o escalonador/árbitro real garantir desempate ou fila FIFO.
2. **Vacuidade por Justiça Impossível:** Se escrever justiça incondicional $\Box\Diamond a$ para uma ação $a$ que só executa na inicialização, nenhum caminho do $TS$ satisfará a justiça ($\text{FairPaths} = \emptyset$), e **toda** propriedade de *liveness* passará como "verdadeira" por vacuidade! [38]
3. **Classificar Prazos Fixos como *Liveness*:** Como vimos na Secção 1, *"ack ocorre em no máximo $K$ passos"* é *safety* (tem prefixo mau de tamanho $K+1$); *"ack ocorre em algum momento futuro sem prazo máximo"* é *liveness* [38].

---

## 5. Roteiro de Laboratório (Semana 13 — Parte 2)

Complete o exercício de classificação da Semana 13 [14, 38]:

1. **Classificação de 10 Especificações Naturais:**
   * Considere estes 10 requisitos de sistemas concorrentes e protocolos:
     1. *Dois processos nunca estão na secção crítica ao mesmo tempo.*
     2. *Um processo esperando num semáforo disputado acaba por entrar.*
     3. *O sistema nunca atinge um estado sem transições de saída.*
     4. *Se o botão de envio for clicado, a mensagem é entregue em algum momento futuro.*
     5. *Nenhuma mensagem é entregue sem ter sido previamente enviada.*
     6. *Um processo num ciclo de retentativa sem disputa eventualmente sai da espera.*
     7. *O pacote é confirmado em no máximo 3 ciclos de relógio após o envio.*
     8. *O sistema nunca falha e sempre retorna à página inicial após cada requisição.*
     9. *O contador do semáforo nunca fica negativo.*
     10. *Todo processo recebe acesso infinitas vezes enquanto quiser entrar.*
   * Para cada item, escreva: (a) *safety*, *liveness* ou composta (decompondo via Alpern–Schneider); (b) se tiver componente *safety*, dê um exemplo explícito de prefixo mau; (c) se for *liveness*, diga se exige WF ou SF.
2. **Rastreio no Semáforo:**
   * Desenhe no papel o *lasso* de 2 estados no semáforo binário da Secção 2.2 e marque em cada estado se `enabled(req_1)` é `V` ou `F`, comprovando por que WF falha e SF resolve [38].

---

## Referências

* **[14]** Principles of Model Checking - Wikipedia.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 3: *Linear-Time Properties*).

---

## Navegação

* **Topo:** [Índice do Estágio 07](./README.md)
* **Anterior:** [01 — Sistemas de Transição e Modelos de Concorrência](./01-transition-systems-and-concurrency.md)
* **Próximo:** [03 — Lógicas Temporais LTL, CTL e CTL*](./03-ltl-and-ctl-temporal-logics.md)
