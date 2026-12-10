# 03 — Autómatos Híbridos e Hibridização Conservativa

[Índice do Estágio 10](./README.md) | [Anterior: 02 — Autómatos Temporizados, Matrizes de Zonas (DBM) e UPPAAL](./02-timed-automata-and-uppaal.md) | [Próximo: 04 — Sistemas Probabilísticos e Statistical Model Checking](./04-probabilistic-and-statistical-mc.md)

---

No Módulo 02, todos os relógios tinham uma regra rígida e confortável: avançavam sempre à taxa exata $\dot{c} = 1$. Mas o mundo físico real raramente obedece a cronómetros simples! Num veículo autónomo, num controlador de temperatura ou num avião, um computador discreto (software com modos `Acelerar`, `Travar`, `Ligado`, `Desligado`) controla variáveis físicas contínuas — posição $x$, velocidade $v$, ângulo $\theta$, temperatura $T$ — que evoluem segundo **Equações Diferenciais Ordinárias (EDOs)** como $\dot{x} = v$ ou $\dot{v} = -g$ [4, 9].

Um sistema que mistura **saltos discretos de software** com **evolução contínua por equações diferenciais** chama-se **Sistema Híbrido**, modelado formalmente por um **Autómato Híbrido** [4, 9]. Diferentemente dos autómatos temporizados, verificar se um autómato híbrido atinge um estado de colisão é **matematicamente indecidível** — o que obriga os algoritmos modernos a usar **sobreaproximações conservativas** e **hibridização** [9].

> [!NOTE]
> **Alerta Explícito de Lacuna Documental (SpaceEx):** Conforme estabelecido na introdução do cronograma (*Cronograma de Verificação Formal*, lacuna documental #1), embora o verificador híbrido **SpaceEx** integre a hierarquia de referência teórica desta área, as fontes base consultadas **não contêm documentação operacional nem guiões práticos específicos para o SpaceEx**, cobrindo apenas os princípios matemáticos subjacentes (hibridização conservativa e conjuntos alcançáveis não-convexos) [4, 9]. Por isso, este módulo foca-se integralmente no rigor conceitual e algorítmico da análise de alcançabilidade conservativa, enquanto a prática laboratorial desta quinzena utiliza o equivalente aberto documentado para sistemas temporizados (**UPPAAL**) [11, 12].

---

## Conceitos e Terminologia

### 1. Anatomia de um Autómato Híbrido
* **Equação Diferencial Ordinária (EDO — $\dot{x} = f(x)$):** A notação $\dot{x}$ ("x ponto") significa a derivada $\frac{dx}{dt}$, isto é, **a velocidade instantânea com que a variável contínua $x$ muda no tempo** [9].
  * *Como ler $\dot{T} = -0{,}1(T - 20)$ em português:* **"A taxa de variação da temperatura $T$ é proporcional à diferença entre $T$ e a temperatura ambiente $20^\circ\text{C}$ (arrefecimento contínuo)."**
* **Autómato Híbrido ($HA$):** Máquina com localizações discretas $q \in Q$ (modos de operação), variáveis contínuas $\vec{x} \in \mathbb{R}^n$, e para cada localização:
  1. Um **Fluxo (*Flow*):** EDO $\dot{\vec{x}} = f_q(\vec{x})$ (ou inclusão diferencial $\dot{\vec{x}} \in F_q(\vec{x})$ quando há incerteza nos parâmetros) [9].
  2. Um **Invariante de Domínio ($\text{Inv}(q)$):** região onde o sistema tem permissão de continuar fluindo (ex.: $T \ge 18$).
  3. **Saltos Discretos (*Jumps*):** setas com **Guarda** (quando pode saltar, ex.: $T \le 18$) e **Mapa de Reset** (como $\vec{x}$ muda instantaneamente no salto, ex.: $v' := -0{,}8 v$) [9].
* **Trajetória Híbrida:** Alternância entre **fluir continuamente** ao longo das curvas da EDO dentro de $\text{Inv}(q)$ por um tempo $\Delta t$ e dar um **salto discreto instantâneo** quando uma guarda é atingida [9].
* **Fenómeno de Zenão (*Zeno Behavior*):** Quando um autómato híbrido executa **infinitos saltos discretos num intervalo de tempo físico finito** — paralisando o relógio físico! (Ver exemplo concreto na Secção 1.1.)

### 2. Indecidibilidade, Hibridização e Geometria
* **Conjunto Alcançável ($\text{Reach}(HA)$):** Todos os estados $(q, \vec{x})$ que o sistema físico pode atingir a partir dos estados iniciais $X_0$ [9].
* **Sobreaproximação Conservativa ($\widehat{\text{Reach}} \supseteq \text{Reach}(HA)$):** Como não podemos calcular o conjunto exato $\text{Reach}(HA)$ para EDOs gerais, calculamos uma "casca geométrica" garantidamente **maior ou igual** ao conjunto real (*sound*) [4, 9]. Se essa casca não tocar a zona de perigo (`Unsafe`), o sistema real **garantidamente nunca colide**; se tocar, pode ser bug real ou folga da aproximação!
* **Hibridização (*Hybridization*):** Técnica que divide o espaço contínuo em pequenas células e, dentro de cada célula, troca uma EDO não-linear difícil ($\dot{x} = \sin(x) + x^2$) por uma **EDO linear/polinomial simples + um erro máximo rigoroso** ($\dot{x} \in A_i x + b_i \oplus [-\varepsilon, +\varepsilon]$) que engloba 100% da dinâmica real [9].
* **Efeito de Embrulho (*Wrapping Effect*):** Crescimento artificial e explosivo da folga geométrica quando envolvemos um conjunto inclinado ou curvo dentro de uma caixa retangular alinhada aos eixos repetidas vezes passo após passo [9].

---

## 1. Exemplos Intuitivos: Termostato, Bola Quicando e o Fenómeno de Zenão

### 1.1 Exemplo 1: Bola Quicando (*Bouncing Ball*) e Zenão
Considere uma bola solta da altura $x = 10\text{ m}$ com velocidade $v = 0\text{ m/s}$ sob gravidade $g = 9{,}8\text{ m/s}^2$ e coeficiente de restituição $r = 0{,}5$:
* **Modo Único (`Caindo`):** Invariante $x \ge 0$; Fluxo contínuo $\dot{x} = v$ e $\dot{v} = -9{,}8$.
* **Salto de Quique (`Caindo -> Caindo`):** Guarda $x = 0 \land v < 0$; Reset $v' := -0{,}5\, v$ (inverte a velocidade perdendo 50% a cada batida).

```mermaid
flowchart LR
    Q0["Modo: Caindo (x >= 0) | Fluxo: x_dot = v, v_dot = -9.8"] -->|"Guarda: x == 0 ∧ v < 0 / Reset: v' := -0.5*v"| Q0
```

Agora calcule quanto tempo leva cada quique!
* Queda inicial: $t_0 = \sqrt{20/9{,}8} \approx 1{,}43\text{ s}$.
* 1.º quique (sobe e desce): $t_1 = 0{,}5 \times (2 t_0) = 1{,}43\text{ s}$.
* 2.º quique: $t_2 = 0{,}5\, t_1 = 0{,}715\text{ s}$.
* $k$-ésimo quique: $t_k = (0{,}5)^k (2 t_0)$.

Qual é o tempo total após **infinitos** quiques? É uma série geométrica convergente:
$$T_{\text{total}} = t_0 + \sum_{k=1}^{\infty} (0{,}5)^k (2 t_0) = 3 t_0 \approx \mathbf{4{,}29\text{ segundos}}!$$
O modelo ideal executa **infinitos saltos discretos antes de $t = 4{,}3\text{ s}$** e nunca chega a $t = 5\text{ s}$! Isso é o **fenómeno de Zenão**. Numa verificação realista, precisamos adicionar um modo `Repouso` ($\dot{x}=0, \dot{v}=0$) quando $|v|$ cair abaixo de um limiar mínimo $\epsilon$ [9].

### 1.2 Por que Autómatos Híbridos são Indecidíveis?
Nos autómatos temporizados (Módulo 02), todos os relógios têm derivada $\dot{c} = 1$, logo as diferenças $c_i - c_j$ ficam constantes durante o fluxo e só há um número finito de regiões de equivalência. Assim que permitimos duas velocidades diferentes ($\dot{x} = 1$ e $\dot{y} = 2$) ou equações não-lineares, a razão entre variáveis permite simular dois contadores inteiros arbitrários (**Máquina de Minsky**) — que equivale a máquinas de Turing e torna o Problema da Parada / alcançabilidade **matematicamente indecidível** [9]!

---

## 2. Como Funciona a Hibridização Conservativa Passo a Passo

Como o problema exato é indecidível e simulações numéricas comuns (como Euler ou Runge-Kutta RK4) testam apenas **um ponto inicial isolado** (esquecendo incertezas de sensores e arredondamento), precisamos da **análise de alcançabilidade conservativa (*flowpipe computation*)** [4, 9]:

```mermaid
flowchart LR
    NL["EDO Não-Linear Real (x_dot = f(x))"] -->|"1. Particionar espaço + erro garantido"| HYB["2. Hibridização Conservativa (f(x) ∈ A_i x + b_i ⊕ E_i)"]
    HYB -->|"3. Propagar por passo δ (Zonotopos / Taylor Models)"| FLOW["Tubo de Fluxo (Reach_hat ⊇ Reach)"]
    FLOW --> CHK{"Reach_hat ∩ Unsafe == ∅ ?"}
    CHK -->|"Sim"| SAFE["Garantia Sound: Sistema Seguro!"]
    CHK -->|"Não"| REF["Refinar passo δ / partição ou checar bug real"]
```

### Passo a Passo numa EDO Não-Linear ($\dot{x} = x^2$)
Suponha que um sistema evolui segundo $\dot{x} = x^2$ partindo de $x(0) \in [0{,}9, \; 1{,}1]$ e queremos verificar o conjunto alcançável no domínio local $\Omega = [0{,}8, \; 1{,}3]$:
1. **Linearização/Polinomialização Local:** No ponto médio $x_0 = 1$, a reta tangente a $f(x) = x^2$ é $\tilde{f}(x) = 1 + 2(x - 1) = 2x - 1$.
2. **Calcular o Erro Conservativo Garantido ($\varepsilon$):** Qual é a diferença máxima $|f(x) - \tilde{f}(x)| = |x^2 - (2x - 1)| = (x - 1)^2$ dentro de $\Omega = [0{,}8, \; 1{,}3]$?
   * O máximo ocorre em $x = 1{,}3$: $(1{,}3 - 1)^2 = \mathbf{0{,}09}$!
3. **Substituir pela Inclusão Híbrida Conservativa:**
   $$\dot{x} \in (2x - 1) + [0, \; 0{,}09] \qquad \text{(para todo } x \in [0{,}8, \; 1{,}3]\text{)}$$
   Agora temos uma **dinâmica linear afim simples** com ruído limitado $[0, 0{,}09]$! Toda trajetória real de $\dot{x} = x^2$ está **garantidamente contida** dentro das trajetórias desta equação linear, preservando *soundness* total!

### Escolha do Domínio Geométrico do *Flowpipe*

| Representação Geométrica | Definição Intuitiva | Vantagem vs. Limitação |
| :--- | :--- | :--- |
| **Caixas / Intervalos** | Retângulos alinhados aos eixos ($l_i \le x_i \le u_i$) | Muito rápidos ($O(n)$), mas sofrem **wrapping effect** catastrófico em qualquer rotação [9] |
| **Zonotopos** | Centro + soma ponderada de vetores geradores ($c + \sum \beta_i g_i$) | Excelentes para EDOs lineares (sem *wrapping effect* na rotação!), mas difíceis de intersectar com guardas lineares |
| **Poliedros Convexos** | Interseção de semi-espaços ($A\vec{x} \le \vec{b}$) | Intersectam perfeitamente com guardas lineares, porém custo explode com a dimensão $n$ |
| **Conjuntos Polinomiais Não-Convexos / *Taylor Models*** | Polinómio de ordem alta $p(\vec{x})$ + resto intervalar $I$ | Capturam **curvatura não-linear** sem inflar a casca, evitando falsos alarmes em fluxos curvos (*conservative polynomialization*) [9] |

---

## 3. Armadilhas Críticas

1. **Confundir Simulação RK4 com Verificação Formal:** Rodar 10.000 simulações numéricas mostra pontos isolados e **não** prova ausência de colisão entre os pontos amostrados nem sob erros de sensor. Apenas métodos conservativos garantem *soundness* [4, 9].
2. **Ignorar o *Wrapping Effect*:** Usar caixas simples em trajetórias rotacionais faz a envoltória explodir para $[-\infty, +\infty]$ em poucos segundos simulados, tornando impossível provar segurança [9].
3. **Esquecer a Lacuna Documental do SpaceEx:** Não tente inventar comandos ou arquivos de configuração do SpaceEx fora da documentação oficial; no roteiro deste plano de estudos, os laboratórios executáveis de tempo contínuo são feitos com **UPPAAL** (Módulo 02), e o estudo híbrido é estritamente teórico/comparativo [4, 9, 11].

---

## 4. Roteiro de Estudo Conceitual (Semana 20 — Parte 2)

Respeitando explicitamente a **lacuna documental #1** sobre o SpaceEx [4, 9, 11]:

1. **Leitura Teórica Dirigida:**
   * Estude a técnica de **polinomialização/hibridização conservativa com conjuntos não-convexos** na referência [9] e a síntese de sistemas híbridos nas notas de Cambridge [4].
2. **Seção da Nota Comparativa (Entregável da Semana 20):**
   * Responda por escrito com clareza:
     1. Por que $\dot{c} = 1$ mantém o UPPAAL decidível via DBMs enquanto $\dot{x} = f(x)$ leva à indecidibilidade?
     2. Como a hibridização no exemplo $\dot{x} = x^2$ garante que nenhuma trajetória real escapa do conjunto aproximado $\widehat{\text{Reach}}$?
     3. Por que conjuntos polinomiais não-convexos vencem caixas e poliedros quando a dinâmica é curva e não-linear [9]?

---

## Referências

* **[4]** Formal verification - Department of Computer Science and Technology (University of Cambridge / John Harrison).
* **[9]** Reachability Analysis of Nonlinear Systems using Conservative Polynomialization and Non-Convex Sets.
* **[11]** A gentle introduction to C code verification using the Frama-C platform (referência cruzada de calibração laboratorial).
* **[12]** UPPAAL Lec 02 1 Timed Automata - YouTube.

---

## Navegação

* **Topo:** [Índice do Estágio 10](./README.md)
* **Anterior:** [02 — Autómatos Temporizados, Matrizes de Zonas (DBM) e UPPAAL](./02-timed-automata-and-uppaal.md)
* **Próximo:** [04 — Sistemas Probabilísticos e Statistical Model Checking (SMC)](./04-probabilistic-and-statistical-mc.md)
