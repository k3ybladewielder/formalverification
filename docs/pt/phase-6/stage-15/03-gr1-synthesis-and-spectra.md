# 03 — Fragmento GR(1), Cálculo-$\mu$ e Especificação no Spectra

[Índice do Estágio 15](./README.md) | [Anterior: 02 — Complexidade LTL Geral e Jogos de Paridade](./02-ltl-synthesis-complexity-and-parity-games.md) | [Próximo: 04 — Síntese LTL Geral Moderna no Strix (Owl) e TSL](./04-strix-owl-and-tsl.md)

---

No módulo anterior vimos que sintetizar uma fórmula LTL arbitrária custa **2EXPTIME** por causa da determinização de Safra [40, 57]. Em 2006, Nir Piterman, Amir Pnueli e Yaniv Sa'ar descobriram um ponto de equilíbrio extraordinário: o fragmento **GR(1)** (*Generalized Reactivity of Rank 1*) [40, 55]. Ao organizar a especificação num contrato disciplinado ***assume-guarantee*** ($\varphi^E \rightarrow \varphi^S$), GR(1) **elimina completamente a determinização de Safra** e resolve o jogo simbolicamente em **$\mu$-cálculo** em apenas **$O(mn|S|^2)$** passos — tornando viável sintetizar controladores reais no **Spectra** [40, 55, 56].

## Conceitos e Terminologia Fundamentais

### 1. Contrato *Assume-Guarantee* e Anatomia GR(1)
* **Contrato *Assume-Guarantee* ($\varphi^E \rightarrow \varphi^S$):** Estrutura lógica que separa o que exigimos do **Ambiente** (as assunções $\varphi^E$, `asm` no Spectra) do que prometemos entregar no **Sistema** (as garantias $\varphi^S$, `gar` no Spectra). O Sistema só é obrigado a cumprir $\varphi^S$ **se** o Ambiente respeitar $\varphi^E$ [40, 55].
* **Condições Iniciais ($\theta^E, \theta^S$):** Fórmulas booleanas sem operadores temporais que restringem os valores permitidos no instante inicial $t = 0$ (`ini` no Spectra) [40, 55].
* **Invariantes de Segurança / Transição ($\Box \rho^E, \Box \rho^S$):** Regras válidas em todos os ciclos relacionando o estado atual com o próximo estado (`next(...)`), que determinam quais movimentos são legais em cada passo (`alw` no Spectra) [40, 55].
* **Metas de Justiça / *Liveness* Recorrente ($\Box\Diamond A_i, \Box\Diamond G_j$):** Condições que precisam ser satisfeitas **infinitas vezes** ao longo da execução — $A_1, \dots, A_m$ pelo Ambiente e $G_1, \dots, G_n$ pelo Sistema (`alwEv` no Spectra) [40, 55].

### 2. Cálculo-$\mu$ (*Mu-Calculus*) e Monitores
* **$\mu$-Cálculo ($\mu Z$ e $\nu Z$):** Linguagem para calcular conjuntos de estados por iterações sucessivas até estabilizarem (pontos fixos) [40, 55]:
  * **Menor Ponto Fixo ($\mu Z.\, F(Z)$):** Começa com o conjunto **vazio** ($Z_0 = \emptyset$) e vai adicionando estados que alcançam o alvo em $1, 2, 3, \dots$ passos finitos. Captura **alcançabilidade / progresso finito**.
  * **Maior Ponto Fixo ($\nu Z.\, F(Z)$):** Começa com **todos** os estados ($Z_0 = S$) e vai removendo os estados ruins até sobrar apenas a região onde o Sistema pode permanecer indefinidamente. Captura **invariância / segurança infinita**.
* **Predecessor Controlável ($\text{CPre}(Z)$):** Conjunto dos estados atuais a partir dos quais o Sistema possui uma jogada de saída $\vec{y}'$ (respeitando $\rho^S$) capaz de garantir que o próximo estado caia dentro de $Z$, **para qualquer** entrada legal $\vec{x}'$ do Ambiente (respeitando $\rho^E$).
* **Observadores Determinísticos (Padrões de Dwyer et al.):** Variáveis auxiliares de estado que memorizam eventos passados (ex.: *"já chegou `req` sem `ack`?"*) para traduzir padrões LTL ricos dos 55 padrões industriais de Dwyer et al. para a forma pura de GR(1) [8, 53].
* **Núcleo Irrealizável (*Unrealizable Core*):** Subconjunto mínimo das garantias `gar` em conflito que torna a especificação impossível de satisfazer, isolado automaticamente pelo **Spectra** para depuração [56].

---

## 1. Dissecando Cada Peça de uma Especificação GR(1)

Em GR(1), uma especificação sobre espaço de estados $S = 2^{\mathcal{X} \cup \mathcal{Y}}$ tem sempre duas metades simétricas ligadas por implicação [40, 55]:

$$\varphi = \varphi^E \rightarrow \varphi^S$$

onde cada metade é composta por três camadas fixas:

$$\varphi^E \triangleq \theta^E \land \Box \rho^E \land \bigwedge_{i=1}^{m} \Box \Diamond A_i \qquad\qquad \varphi^S \triangleq \theta^S \land \Box \rho^S \land \bigwedge_{j=1}^{n} \Box \Diamond G_j$$

**Como ler em português:**
*"Se no início ($t=0$) o Ambiente começar num estado válido $\theta^E$, se em todo passo respeitar as regras de transição $\rho^E$, e se ao longo do tempo visitar infinitas vezes todas as suas condições de justiça $A_1, \dots, A_m$, **então** o Sistema começará em $\theta^S$, respeitará sempre suas transições $\rho^S$, e visitará infinitas vezes todas as suas metas $G_1, \dots, G_n$."* [40, 55]

**Exemplo concreto (Árbitro de 2 Clientes):**
* $\theta^E$: `req0 = 0 & req1 = 0` ("no início nenhum cliente está pedindo o barramento").
* $\theta^S$: `gnt0 = 0 & gnt1 = 0` ("no início nenhuma concessão está ativa").
* $\Box \rho^E$: $\Box\bigl((\text{req}_0 \land \neg \text{gnt}_0) \rightarrow X\,\text{req}_0\bigr)$ ("um cliente que pediu e não foi atendido mantém o pedido no próximo ciclo").
* $\Box \rho^S$: $\Box\neg(\text{gnt}_0 \land \text{gnt}_1)$ ("o árbitro nunca concede aos dois clientes no mesmo ciclo").
* $\Box \Diamond A_1$: $\Box\Diamond(\neg \text{req}_0 \lor \text{gnt}_0)$ ou $\Box\Diamond(\text{env\_ready})$ ("o Ambiente não bloqueia eternamente certas condições").
* $\Box \Diamond G_1, \Box\Diamond G_2$: $\Box\Diamond(\text{req}_0 \rightarrow \text{gnt}_0)$ e $\Box\Diamond(\text{req}_1 \rightarrow \text{gnt}_1)$ ("todo cliente que pede acaba recebendo concessão infinitas vezes").

> [!WARNING]
> **Armadilha da Satisfação Vacuosa:** Na lógica clássica, uma implicação $F \rightarrow G$ é **verdadeira** sempre que $F$ for falso! Portanto, se o Sistema encontrar um jeito esperto de *impedir* o Ambiente de cumprir $\theta^E$ ou $\rho^E$, ou se o Ambiente puder violar $\Box\Diamond A_i$ por conta própria, o Sistema vence por "vácuo" sem realizar trabalho útil [40, 56]. Por isso a semântica estrita de jogo proíbe que o Sistema bloqueie $\rho^E$ (o jogo exige que o Sistema só vença o bloco de segurança mantendo $\theta^S \land \Box\rho^S$ enquanto o Ambiente mantém $\theta^E \land \Box\rho^E$) e o engenheiro deve verificar se as assunções $A_i$ não são impossíveis de cumprir!

---

## 2. Entendendo o $\mu$-Cálculo e o Algoritmo em $O(mn|S|^2)$

Antes de olhar a fórmula completa do GR(1), vejamos do zero como $\text{CPre}$, $\mu$ e $\nu$ funcionam num conjunto finito de estados $S = \{s_0, s_1, s_2\}$:

* **$\text{CPre}(Z)$ na prática:** Suponha $Z = \{s_2\}$. Para testar se $s_1 \in \text{CPre}(Z)$, perguntamos: *"Se estamos em $s_1$, existe alguma saída $\vec{y}'$ do Sistema tal que, para todas as entradas válidas $\vec{x}'$ do Ambiente, o próximo estado caia em $\{s_2\}$?"* Se sim, $s_1 \in \text{CPre}(Z)$.
* **Como $\mu Y$ itera (de baixo para cima):** Começamos com $Y_0 = \emptyset$ e repetimos $Y_{k+1} = T \cup \text{CPre}(Y_k)$ até $Y_{k+1} = Y_k$. Quem está em $Y_1$ chega a $T$ em $\le 1$ passo; quem está em $Y_2$ chega em $\le 2$ passos; como há no máximo $|S|$ estados, estabiliza em no máximo $|S|$ passos!
* **Como $\nu Z$ itera (de cima para baixo):** Começamos com $Z_0 = S$ (todos os estados) e vamos podando estados ruins usando $Z_{k+1} = \text{Cond}(Z_k)$. Quem sobrevive ao ponto fixo nunca perde o invariante para sempre!

### A Fórmula de Três Alternâncias do GR(1)

Sem passar por Safra nem por jogos de paridade genéricos, Piterman, Pnueli e Sa'ar mostraram que toda a região vencedora $W$ de um jogo GR(1) é dada diretamente pela fórmula de $\mu$-cálculo [40, 55]:

$$W = \nu Z. \bigwedge_{j=1}^{n} \mu Y. \left( \bigvee_{i=1}^{m} \nu X. \Bigl( \bigl(G_j \land \text{CPre}(Z)\bigr) \;\lor\; \text{CPre}(Y) \;\lor\; \bigl(\neg A_i \land \text{CPre}(X)\bigr) \Bigr) \right)$$

**Como ler em português (de fora para dentro):**
1. **$\nu Z$ (Camada Externa — Ciclo Infinito):** *"Mantenha-se num conjunto seguro de estados $Z$ a partir do qual o Sistema consegue cumprir **todas** as metas $G_1, G_2, \dots, G_n$ em rodízio e ainda voltar para dentro de $Z$ para recomeçar o ciclo para sempre."*
2. **$\mu Y$ (Camada do Meio — Alcançar $G_j$):** *"Para a meta atual $G_j$, encontre os estados de onde o Sistema alcança, em número finito de passos, o objetivo $(G_j \land \text{CPre}(Z))$ — isto é, atinge $G_j$ e cai de volta na região vencedora $Z$ para ir para a próxima meta $G_{j+1}$."*
3. **$\nu X$ (Camada Interna — Vitória por Omissão do Ambiente):** *"Existe alguma outra forma de o Sistema vencer mesmo sem jamais alcançar $G_j$? Sim: se o Sistema conseguir forçar o jogo a permanecer para sempre dentro de um conjunto $X$ onde **alguma assunção $A_i$ do Ambiente fica eternamente falsa** ($\neg A_i$). Nesse caso, o Ambiente descumpriu $\Box\Diamond A_i$ e o contrato $\varphi^E \rightarrow \varphi^S$ dá vitória ao Sistema!"* [40, 55]

**Por que a complexidade é $O(mn|S|^2)$?**
* A conjunção externa $\bigwedge_{j=1}^n$ percorre as $n$ metas ($n$ iterações);
* Cada $\nu Z$ e $\mu Y$ e $\nu X$ itera no máximo $|S|$ vezes sobre o espaço de estados; porém, como os valores de $\nu X$ podem ser reaproveitados monotonicamente e o aninhamento efetivo de reavaliações entre $\nu Z$ (tamanho $\le |S|$) e $\mu Y$ (tamanho $\le |S|$) para cada par $(i, j)$ é limitado, o número total de chamadas simbólicas a $\text{CPre}$ (calculadas rapidamente sobre **ROBDDs**, sem listar estados!) é limitado por **$O(mn|S|^2)$** [40, 55].
* Além disso, a estratégia extraída é um contador simples de $1$ até $n$ (*qual meta $G_j$ estou perseguindo agora?*), evitando qualquer árvore de Safra!

### Exemplo Numérico Miniatura de $\mu Y$ e $\nu Z$ em 3 Estados

Suponha um sistema pequeno com $S = \{s_0, s_1, s_2\}$, sem assunções extras ($A_1 = \top$), uma meta $G_1 = \{s_2\}$ e transições controláveis onde: de $s_2$ o Sistema pode voltar a $s_0$; de $s_1$ o Sistema força a ida a $s_2$ em 1 passo; de $s_0$ o Sistema consegue ir para $s_1$ (mas o Ambiente pode empurrá-lo de volta para $s_0$ no próximo passo se não houver controle, ou neste caso $s_0$ força $s_1$).
* **Iteração de $\mu Y$ (partindo de $Z_0 = \{s_0, s_1, s_2\}$):**
  1. $Y_0 = \emptyset$;
  2. $Y_1$: estados em $G_1 \cap \text{CPre}(Z_0) = \{s_2\}$ (pois de $s_2$ vamos para $s_0 \in Z_0$);
  3. $Y_2$: adiciona $\text{CPre}(Y_1) = \{s_1\}$, logo $Y_2 = \{s_1, s_2\}$;
  4. $Y_3$: adiciona $\text{CPre}(Y_2) = \{s_0\}$, logo $Y_3 = \{s_0, s_1, s_2\}$ (estabilizou em 3 passos!).
* Se houvesse um estado "armadilha" $s_{\text{dead}}$ de onde o Sistema nunca alcança $G_1$, ele nunca entraria em $Y$, seria podado de $Z_1$ na iteração externa $\nu Z$, e $\mu Y$ rodaria de novo sobre $Z_1$ até $Z$ estabilizar!

---

## 3. Codificando Padrões de Dwyer et al. em GR(1) via Observadores

Uma crítica comum ao GR(1) é: *"Mas minhas garantias falam de coisas como 'após um pedido `req`, nunca ocorra falha antes de `ack`', e isso não está na forma $\Box\Diamond G_j$!"*
Na prática industrial, quase todos os **55 padrões de especificação LTL de Dwyer et al.** podem ser traduzidos automaticamente para GR(1) adicionando **variáveis auxiliares de observador determinístico** (pequenos monitores de 1 ou 2 bits) dentro de $\theta^S$ e $\rho^S$ [8, 53].

**Exemplo passo a passo: Traduzindo Resposta Obrigatória ("Todo `req` deve eventualmente gerar `ack`")**
Em LTL pura, escrevemos $\Box(\text{req} \rightarrow \Diamond \text{ack})$. Como o $\Diamond\text{ack}$ fica aninhado dentro do $\Box$, essa fórmula *não* está na forma sintática $\Box\Diamond G_j$. Como resolvemos com um observador booleano auxiliar `pend` ("há pedido pendente")?
1. **Estado inicial ($\theta^S$):** `pend = req & !ack` (se já começou com pedido sem resposta, fica pendente).
2. **Transição determinística do monitor ($\rho^S$):**
   $$\text{next}(\text{pend}) \leftrightarrow \bigl(\text{next}(\text{req}) \lor (\text{pend} \land \neg \text{ack})\bigr) \land \neg \text{next}(\text{ack})$$
   *(Se havia pendência não respondida ou chegou novo pedido no próximo passo, e o próximo passo não respondeu com `ack`, então `pend` continua verdadeiro).*
3. **Meta de justiça pura ($\Box\Diamond G_j$):** $\Box\Diamond(\neg \text{pend})$!

**Por que funciona?** Se `pend` ficar verdadeiro em algum passo, só volta a falso quando `ack` ocorrer! Exigir que $\neg\text{pend}$ aconteça *infinitas vezes* ($\Box\Diamond \neg\text{pend}$) garante que nenhum pedido fique pendente para sempre! O **Spectra** implementa esses padrões nativamente via construções como `pRespondsToS` e `PREV(...)` [53, 56].

A tabela abaixo mostra o observador `pend` em ação durante 4 ciclos concretos:

| Ciclo $t$ | Entrada (`req`) | Saída (`ack`) | Estado do Monitor (`pend`) | Explicação |
| :--- | :--- | :--- | :--- | :--- |
| **$t = 0$** | `1` | `0` | **`1`** (`req & !ack`) | Pedido chegou e ainda não foi atendido |
| **$t = 1$** | `0` | `0` | **`1`** (`pend & !ack`) | Mesmo com `req = 0`, `pend` memoriza a dívida! |
| **$t = 2$** | `0` | `1` | **`0`** (`!next(ack)` falha) | Sistema respondeu `ack = 1`; dívida quitada (`!pend`)! |
| **$t = 3$** | `1` | `1` | **`0`** (respondido no ato) | Pedido respondido no mesmo ciclo (`ack = 1`) $\implies$ sem dívida |

---

## 4. Laboratório Prático no Spectra (`Arbiter2.spectra`)

A ferramenta **Spectra** [56] usa blocos intuitivos: `env` (entradas $\mathcal{X}$), `sys` (saídas $\mathcal{Y}$), `asm ini`/`asm alw`/`asm alwEv` (assunções $\theta^E, \rho^E, A_i$) e `gar ini`/`gar alw`/`gar alwEv` (garantias $\theta^S, \rho^S, G_j$).

```mermaid
flowchart TD
    Write["Escrever .spectra (env, sys, asm, gar)"] --> Check["Spectra: Pontos Fixos mu-Cálculo (O(mn|S|^2) via BDDs)"]
    Check -->|"Realizável"| Synth["Sintetizar Controlador Mealy (BDD / Java / C)"]
    Check -->|"Irrealizável"| Core["Extrair Núcleo Irrealizável (Unrealizable Core)"]
    Core --> Contra["Gerar Contraestratégia Concreta do Ambiente"]
    Contra --> Fix["Ajustar Assunções (asm) ou Corrigir Garantias (gar)"]
    Fix --> Check
```

### Especificação 1: Árbitro de Recursos Realizável (`Arbiter2.spectra`)

```text
spec Arbiter2

// Variáveis controladas pelo Ambiente (clientes)
env boolean req0;
env boolean req1;

// Variáveis controladas pelo Sistema (árbitro)
sys boolean gnt0;
sys boolean gnt1;

// Condição inicial do Sistema (theta^S): nenhuma concessão no ciclo 0
gar ini !gnt0 & !gnt1;

// Segurança 1 (rho^S): exclusão mútua estrita (nunca conceder aos dois juntos)
gar alw !(gnt0 & gnt1);

// Segurança 2 (rho^S): só conceder a um cliente que realmente está pedindo
gar alw gnt0 -> req0;
gar alw gnt1 -> req1;

// Justiça / Liveness (G_1 e G_2): todo pedido é eventualmente atendido
// (ou o cliente deixa de pedir)
gar alwEv req0 -> gnt0;
gar alwEv req1 -> gnt1;
```

**Análise passo a passo:**
* Este arquivo é **realizável**: se o cliente 0 pedir (`req0 = true`) e o cliente 1 também pedir (`req1 = true`), o árbitro alterna a concessão (`gnt0 = true` nos passos pares, `gnt1 = true` nos passos ímpares), respeitando exclusão mútua e visitando infinitas vezes tanto `req0 -> gnt0` quanto `req1 -> gnt1`!

### Especificação 2: Provocando Irrealizabilidade, Lendo o Núcleo e Corrigindo

Agora adicione um requisito realista de barramento: *"quando uma concessão começa, o cliente precisa de pelo menos 2 ciclos seguidos de acesso (`gnt0` deve permanecer ligado no próximo ciclo)"*:

```text
// Regra adicionada que provoca IRREALIZABILIDADE:
gar alw (gnt0 & !PREV(gnt0)) -> next(gnt0);
```

Ao rodar a checagem de realizabilidade e *unrealizable core* no **Spectra** (`spectra-tutorial` via CLI ou Eclipse IDE [56]):
1. **Veredito:** `Result: Specification is UNREALIZABLE`.
2. **Núcleo Irrealizável (*Unrealizable Core*):** O Spectra destaca exatamente o menor conjunto de regras que entra em conflito:
   * `gar alw gnt0 -> req0;`
   * `gar alw (gnt0 & !PREV(gnt0)) -> next(gnt0);`
3. **Contraestratégia do Ambiente extraída:**
   * Passo $t=0$: Ambiente envia `req0 = true`. Sistema pode esperar ou conceder; para cumprir `alwEv req0 -> gnt0`, eventualmente o Sistema precisa responder `gnt0 = true` (com `PREV(gnt0) = false`).
   * Passo $t+1$: Assim que o Sistema levanta `gnt0 = true`, o Ambiente maliciosamente derruba `req0 = false`!
   * Conflito fatal: a regra de duração exige `next(gnt0) = true`, enquanto `gnt0 -> req0` proíbe `gnt0 = true` quando `req0 = false`!
4. **Correção (*Assume-Guarantee*):** Explicitamos o protocolo esperado do cliente na forma de uma **assunção do Ambiente** (`asm`):
   ```text
   // Assunção: se um cliente pediu e ainda não recebeu concessão, ou acabou de iniciar acesso,
   // ele não aborta o pedido antes de completar o ciclo mínimo:
   asm alw (gnt0 & !PREV(gnt0)) -> next(req0);
   ```
   Com essa `asm`, a especificação volta a ser **realizável** e o Spectra gera o controlador completo em BDD/C/Java [56].

---

## 5. Roteiro Prático (Semana 29)

1. Clonar e configurar o repositório **`spectra-tutorial`** [56].
2. Escrever e sintetizar o `Arbiter2.spectra` completo, adicionando uma variável auxiliar ou padrão de resposta (`pRespondsToS`) para garantir que nenhum pedido fique sem resposta mesmo se piscar.
3. Provocar deliberadamente o conflito da Seção 4, inspecionar o *unrealizable core* e a contraestratégia gerada, e restaurar a realizabilidade adicionando a assunção `asm` adequada [40, 56].

### Checklist Rápido de Depuração no Spectra
* **Deu irrealizável logo no início?** Verifique se falta uma `asm` de persistência sobre as entradas do Ambiente (ex.: um pedido não pode desaparecer antes de ser atendido) ou se duas `gar alw` contradizem o mesmo ciclo.
* **Sintetizou rápido demais, mas o controlador não faz nada útil?** Suspeite de **satisfação vacuosa** em alguma `asm alwEv` que o Sistema conseguiu sabotar ou que já era contraditória com `asm alw` [40, 56].
* **A fórmula cresce além de dezenas de booleanos?** Reduza o tamanho das variáveis inteiras (`Int(0..N)`) e use predicados auxiliares (`define`) para manter os BDDs compactos [56].

### Resumo das Palavras-Chave do Spectra $\leftrightarrow$ Fórmulas GR(1)

| Construção Spectra | Componente Matemático GR(1) | Significado Prático |
| :--- | :--- | :--- |
| `env boolean x;` / `sys boolean y;` | $\mathcal{X}$ / $\mathcal{Y}$ | Declara entradas do Ambiente e saídas do Sistema |
| `asm ini ...;` / `gar ini ...;` | $\theta^E$ / $\theta^S$ | Restringe o ciclo inicial $t=0$ |
| `asm alw ...;` / `gar alw ...;` | $\Box \rho^E$ / $\Box \rho^S$ | Invariantes e transições `next(...)` válidos sempre |
| `asm alwEv ...;` / `gar alwEv ...;` | $\Box\Diamond A_i$ / $\Box\Diamond G_j$ | Justiça recorrente infinitas vezes |

---

## Referências

* **[8]** *GR(1) synthesis for LTL specification patterns* — [SciSpace](https://scispace.com/pdf/gr-1-synthesis-for-ltl-specification-patterns-1r7liy8k96.pdf)
* **[40]** *Synthesis of Reactive(1) Designs* (Piterman, Pnueli & Sa'ar) — [Leicester Figshare](https://leicester.figshare.com/articles/journal_contribution/Synthesis_of_Reactive_1_designs/10105898/files/18217004.pdf)
* **[53]** *GR(1) synthesis for LTL specification patterns* — [ResearchGate](https://www.researchgate.net/publication/299909728_GR1_synthesis_for_LTL_specification_patterns)
* **[55]** *GR(1) Reactive Synthesis* — [Emergent Mind](https://www.emergentmind.com/topics/generalized-reactivity-of-rank-1-gr-1)
* **[56]** `jringert/spectra-tutorial` — [GitHub](https://github.com/jringert/spectra-tutorial)

---

## Navegação

* **Subir:** [Estágio 15: Síntese Reativa](./README.md)
* **Anterior:** [02 — Complexidade LTL Geral (2EXPTIME) e Jogos de Paridade](./02-ltl-synthesis-complexity-and-parity-games.md)
* **Próximo:** [04 — Síntese LTL Geral Moderna no Strix (Owl) e TSL](./04-strix-owl-and-tsl.md)
