# 04 — Sistemas Probabilísticos e Statistical Model Checking (SMC)

[Índice do Estágio 10](./README.md) | [Anterior: 03 — Autómatos Híbridos e Hibridização Conservativa](./03-hybrid-automata-and-conservatism.md) | [Próximo: Estágio 11 (Fase 4) →](../../phase-4/stage-11/README.md)

---

Imagine um protocolo de retransmissão numa rede Wi-Fi com interferência: cada pacote enviado tem $80\%$ de probabilidade de chegar ao destino e $20\%$ de se perder no ar. Se modelarmos isso em LTL ou CTL clássicas (Estágio 07), a perda vira uma escolha não-determinística — logo o verificador dirá que **é possível** perder pacotes para sempre e falhar `AF entregue`! Mas na engenharia real, queremos fazer uma pergunta **quantitativa**: *"Qual é a probabilidade exata de o pacote ser entregue em até 3 tentativas? Ela é pelo menos $99\%$?"*

Para responder a perguntas com números, estendemos os Sistemas de Transição com probabilidades (**DTMCs**, **CTMCs** e **MDPs**) e substituímos os quantificadores booleanos `A`/`E` pela lógica probabilística **PCTL** [13, 38]. Quando o modelo fica grande demais para resolver matrizes exatas, o **Statistical Model Checking (SMC)** combina simulações de **Monte Carlo** com testes sequenciais estatísticos (**SPRT de Wald**) para decidir com margem de erro controlada [13].

> [!NOTE]
> **Alerta Explícito de Lacuna Documental (UPPAAL SMC):** Conforme estabelecido na introdução do cronograma (*Cronograma de Verificação Formal*, lacuna documental #2), as fontes base consultadas cobrem a teoria geral de sistemas estocásticos temporizados, autómatos probabilísticos e cadeias de Markov [13, 38], mas **não documentam a interface específica do módulo UPPAAL SMC nem detalham operacionalmente os testes estatísticos de Monte Carlo nessa ferramenta**. Portanto, este módulo conduz o estudo de forma rigorosa e conceptual a partir dos capítulos probabilísticos de Baier & Katoen e da literatura de verificação estatística [13, 38].

---

## Conceitos e Terminologia

### 1. Modelos Probabilísticos (Do Zero)
* **Cadeia de Markov em Tempo Discreto (DTMC):** Um sistema de transição sem não-determinismo onde, de cada estado $s$, as transições de saída têm **probabilidades fixas** $\mathbf{P}(s, s') \in [0, 1]$ cuja soma vale exatamente $1$ ($\sum_{s'} \mathbf{P}(s, s') = 1$) [13, 38]. (A escolha depende apenas do estado atual — propriedade de Markov!)
* **Cadeia de Markov em Tempo Contínuo (CTMC):** Em vez de passos discretos, as setas têm **taxas exponenciais** $\mathbf{R}(s, s') > 0$ (por exemplo, taxa de falha $\lambda = 0{,}01\text{ falhas/hora}$). O tempo que o sistema fica em $s$ segue uma distribuição exponencial com taxa total de saída $E(s) = \sum_{s'} \mathbf{R}(s, s')$, mantendo a propriedade *memoryless* ("sem memória") [13, 38].
* **Processo de Decisão de Markov (MDP / Autómato Probabilístico):** Combina os dois mundos! Num estado $s$, primeiro há uma **escolha não-determinística** entre ações concorrentes (por exemplo, Processo A age ou Processo B age) e, escolhida a ação $\alpha$, o próximo estado é sorteado por uma distribuição $\mathbf{P}(s, \alpha, s')$ [13, 38].
* **Escalonador (*Scheduler* / *Adversary*):** Uma estratégia que resolve todas as escolhas não-determinísticas de um MDP, transformando-o numa DTMC e permitindo calcular o **pior caso** ($\mathbb{P}_{\min}$) e o **melhor caso** ($\mathbb{P}_{\max}$) sobre todos os escalonadores possíveis [13, 38].

### 2. Lógica PCTL e Algoritmos
* **PCTL (*Probabilistic CTL*):** Troca os quantificadores `A` ("todos") e `E` ("existe") da CTL pelo operador probabilístico $\mathbb{P}_{\bowtie p}[\varphi]$, onde $\bowtie \in \{<, \le, \ge, >\}$ e $p \in [0, 1]$ [13, 38].
  * *Como ler $\mathbb{P}_{\ge 0.99}[\Diamond^{\le 3} \text{entregue}]$ em português:* **"A probabilidade de o sistema alcançar `entregue` em no máximo 3 passos é maior ou igual a $0{,}99$ ($99\%$). "**
* **Verificação Numérica Exata:** Calcula as probabilidades resolvendo **sistemas de equações lineares** (em DTMCs/CTMCs) ou iteração de valores / programação linear (em MDPs) [13, 38].
* **Statistical Model Checking (SMC):** Em vez de montar matrizes gigantes na memória, gera centenas ou milhares de execuções aleatórias independentes (**simulações de Monte Carlo**) e usa testes de hipóteses estatísticos (como o **SPRT de Wald**) para decidir $\mathbb{P}(\varphi) \ge \theta$ com erros controlados $(\alpha, \beta)$ [13].

---

## 1. Comparando DTMC, CTMC e MDP — e o Paradoxo de $\mathbb{P}_{=1}[\Diamond p]$ vs. `AF p`

| Formalismo | Tem Não-Determinismo? | Como mede o tempo? | Exemplo típico |
| :--- | :--- | :--- | :--- |
| **DTMC** | **Não** (puramente probabilístico) | Passos discretos ($0, 1, 2, \dots$) | Canal com perda $p=0{,}2$; dado justo |
| **CTMC** | **Não** | Tempo contínuo (exponencial) | Filas $M/M/1$; taxa física de falha de disco |
| **MDP** | **Sim** (ações concorrentes) | Discreto (ou temporizado) | Dois processos jogando moeda + intercalação [13, 38] |

### 1.1 Diferença Sutil: "Quase Certamente" ($\mathbb{P}_{=1}[\Diamond p]$) $\neq$ "Sempre" (`AF p`)
Considere jogar uma moeda honesta ($1/2$ cara, $1/2$ coroa) até sair **coroa** (`p`):
* **Na lógica CTL (`AF p`):** Existe um caminho infinito onde sai **cara para sempre** (`cara, cara, cara, ...`)! Logo `AF p` é **FALSO**!
* **Na lógica PCTL ($\mathbb{P}_{=1}[\Diamond p]$):** Qual é a probabilidade de tirar cara infinitas vezes? $\lim_{n\to\infty} (1/2)^n = \mathbf{0}$! Portanto, a probabilidade de eventualmente sair coroa é $1 - 0 = \mathbf{1}$! Assim, $\mathbb{P}_{=1}[\Diamond p]$ ("alcança $p$ quase certamente") é **VERDADEIRO** mesmo onde `AF p` falha [13, 38]!

---

## 2. Cálculo Passo a Passo de Probabilidade de Alcançabilidade numa DTMC

Vamos resolver na mão uma **DTMC de 4 estados** representando um protocolo de envio com **no máximo 2 tentativas** (se falhar as duas, vai para `fail`), onde cada transmissão tem sucesso com probabilidade **$0{,}8$** e perda com probabilidade **$0{,}2$**:
* Estados: $S = \{ s_0\text{ (tentativa 1)}, \; s_1\text{ (tentativa 2)}, \; s_2\text{ (`done` / sucesso)}, \; s_3\text{ (`fail`)} \}$.
* Transições:
  * De $s_0$: vai para $s_2$ (`done`) com prob. $0{,}8$; vai para $s_1$ com prob. $0{,}2$.
  * De $s_1$: vai para $s_2$ (`done`) com prob. $0{,}8$; vai para $s_3$ (`fail`) com prob. $0{,}2$.
  * De $s_2$ e $s_3$: laços absorventes $s_2 \xrightarrow{1{,}0} s_2$ e $s_3 \xrightarrow{1{,}0} s_3$.

Queremos calcular a probabilidade exata $x_i = \mathbb{P}_{s_i}(\Diamond \, \text{done})$ de alcançar $s_2$ partindo de cada estado $s_i$:
1. **Estados terminais (condições de contorno):**
   * Já estamos em `done`: $x_2 = 1$.
   * Caímos em `fail` sem saída para `done`: $x_3 = 0$.
2. **Equações lineares para os estados intermediários** ($x_i = \sum_{s'} \mathbf{P}(s_i, s') \cdot x_{s'}$) [38]:
   * Para $s_1$: $x_1 = 0{,}8 \cdot x_2 + 0{,}2 \cdot x_3 = 0{,}8(1) + 0{,}2(0) = \mathbf{0{,}80}$.
   * Para $s_0$: $x_0 = 0{,}8 \cdot x_2 + 0{,}2 \cdot x_1 = 0{,}8(1) + 0{,}2(0{,}80) = 0{,}80 + 0{,}16 = \mathbf{0{,}96}$!
3. **Verificação PCTL:**
   * A propriedade $\mathbb{P}_{\ge 0.95}[\Diamond \text{done}]$ em $s_0$ é **VERDADEIRA** ($0{,}96 \ge 0{,}95$)!
   * A propriedade $\mathbb{P}_{\ge 0.99}[\Diamond \text{done}]$ em $s_0$ é **FALSA** ($0{,}96 < 0{,}99$ — exigiria 3 tentativas, dando $1 - 0{,}2^3 = 0{,}992$!).

---

## 3. Como o *Statistical Model Checking* (SMC) Funciona (Monte Carlo + SPRT)

Quando um sistema tem $10^{12}$ estados ou usa distribuições não-exponenciais (como *uniform* ou *Weibull*, quebrando CTMCs), montar o sistema linear acima explode a memória [13]. O **SMC** resolve isso simulando trajetórias uma por uma (**memória $O(1)$** em $|S|$!) [13]:

```mermaid
flowchart LR
    MOD["Modelo Puramente Estocástico (DTMC / CTMC)"] -->|"Gera trajetória aleatória independente i"| SIM["Simulador Monte Carlo (z_i ∈ {0, 1})"]
    SIM -->|"Acumula sucessos d_m em m amostras"| SPRT["Teste Sequencial SPRT de Wald (Razão Λ_m)"]
    SPRT -->|"Zona de Indecisão"| SIM
    SPRT -->|"Λ_m <= β/(1-α)"| H0["Aceita H0: P(φ) >= p0"]
    SPRT -->|"Λ_m >= (1-β)/α"| H1["Aceita H1: P(φ) <= p1"]
```

### 3.1 Exemplo Numérico do Teste Sequencial de Wald (SPRT)

Queremos testar se a probabilidade de entrega é pelo menos $\theta = 0{,}90$ com margem de indiferença $\delta = 0{,}05$ (ou seja, $H_0: p_0 = 0{,}95$ vs. $H_1: p_1 = 0{,}85$) e erros máximos $\alpha = 0{,}05$ (falso negativo) e $\beta = 0{,}05$ (falso positivo) [13]:
* **Limiares de parada do SPRT:**
  * Limiar inferior (aceita $H_0$, sistema bom): $B = \frac{\beta}{1-\alpha} = \frac{0{,}05}{0{,}95} \approx \mathbf{0{,}0526}$.
  * Limiar superior (rejeita $H_0$, aceita $H_1$): $A = \frac{1-\beta}{\alpha} = \frac{0{,}95}{0{,}05} = \mathbf{19{,}0}$.
* **Razão de Verossimilhança após $m$ simulações com $d_m$ sucessos ($z_i = 1$):**
  $$\Lambda_m = \frac{p_1^{d_m} (1 - p_1)^{m - d_m}}{p_0^{d_m} (1 - p_0)^{m - d_m}} = \left(\frac{0{,}85}{0{,}95}\right)^{d_m} \left(\frac{0{,}15}{0{,}05}\right)^{m - d_m} \approx (0{,}8947)^{d_m} \cdot (3{,}0)^{m - d_m}$$
* **Simulando passo a passo:**
  * Suponha que as primeiras $m = 27$ simulações deram **todas sucesso** ($d_{27} = 27$, nenhuma falha):
    $\Lambda_{27} = (0{,}8947)^{27} \approx 0{,}0496 \le 0{,}0526$!
  * O SPRT **para imediatamente na 27.ª simulação** e aceita $H_0$ com confiança controlada! Por outro lado, se ocorrerem 3 falhas logo nas 5 primeiras execuções ($m=5, d_5=2$): $\Lambda_5 = (0{,}8947)^2 \cdot (3{,}0)^3 \approx 21{,}6 \ge 19{,}0$ — o algoritmo **para em apenas 5 simulações** e rejeita a propriedade!

---

## 4. Armadilhas Críticas

1. **Aplicar SMC a um MDP com Não-Determinismo Aberto:** Se o modelo tiver processos concorrentes sem probabilidade definida para quem o escalonador escolhe, o simulador de Monte Carlo sorteia o escalonador ao acaso (uniformemente), **escondendo o pior caso adversarial**! SMC exige modelos puramente estocásticos (*closed*) [13, 38].
2. **Testar Eventos Ultrarraros ($p = 10^{-9}$) com Monte Carlo Simples:** Se uma falha acontece 1 vez em 1 bilhão, precisaria de dezenas de bilhões de simulações para vê-la sequer uma vez. Use verificação numérica exata ou técnicas de *importance sampling*.
3. **Usar Propriedade Sem Limite de Tempo no SMC:** Cada simulação de Monte Carlo precisa terminar num tempo finito para devolver $z_i \in \{0, 1\}$. Avalie sempre propriedades limitadas ($\Diamond^{\le T} \text{goal}$) ou com terminação quase certa.

---

## 5. Roteiro de Estudo Conceptual e Nota Comparativa (Semana 20 — Parte 3)

Respeitando explicitamente a **lacuna documental #2** sobre o UPPAAL SMC [13, 38]:

1. **Exercício Matemático (Baier & Katoen, Cap. 10):**
   * Resolva novamente as equações lineares da DTMC da Secção 2 agora permitindo **retransmissões infinitas** ($s_0 \xrightarrow{0{,}8} \text{done}$, $s_0 \xrightarrow{0{,}2} s_0$) e calcule $\mathbb{P}_{s_0}(\Diamond \text{done})$ comparando com `AF done`.
2. **Nota Comparativa Final do Estágio 10 (Entregável):**
   * Consolide num documento técnico de 1 página a comparação entre **UPPAAL exato (DBMs)** [12], **hibridização conservativa em sistemas híbridos** [9] e **verificação estatística (SMC)** [13] quanto a: (a) decidibilidade, (b) tipo de garantia (*soundness* exata vs. sobreaproximação vs. estatística $(\alpha, \beta)$), (c) não-determinismo e (d) consumo de memória.

---

## Referências

* **[4]** Formal verification - Department of Computer Science and Technology (University of Cambridge / John Harrison).
* **[9]** Reachability Analysis of Nonlinear Systems using Conservative Polynomialization and Non-Convex Sets.
* **[12]** UPPAAL Lec 02 1 Timed Automata - YouTube.
* **[13]** Principles of model checking - Semantic Scholar (Baier & Katoen).
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 10: *Probabilistic Systems*).

---

## Navegação

* **Topo:** [Índice do Estágio 10](./README.md)
* **Anterior:** [03 — Autómatos Híbridos e Hibridização Conservativa](./03-hybrid-automata-and-conservatism.md)
* **Próxima Fase:** [Fase 4 — Estágio 11: Teoria das Aproximações Semânticas e Domínios Abstratos →](../../phase-4/stage-11/README.md)
