# 03 — Equivalência Sequencial (SEC) e Fronteiras de Ferramental

[Índice do Estágio 13](./README.md) | [Anterior: 02 — Simulação Simbólica e Abstração Ternária `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md) | [Próximo: 04 — Ponte para Software: De Igualdade Booleana a Refinamento](./04-bridge-to-compiler-equivalence.md)

---

Nos módulos `01` e `02`, os circuitos avaliados não tinham memória: a saída no instante atual dependia só da entrada no instante atual. Contudo, quase todo sistema digital útil — contadores, controladores de semáforo, *pipelines* e processadores completos — possui **memória interna** na forma de ***flip-flops* (registradores síncronos)** [4].

Quando a saída no ciclo de relógio $t$ depende do estado acumulado $q_t$ nos *flip-flops* — e uma otimização altera o número ou a posição desses *flip-flops* (por exemplo, aplicando ***retiming*** ou mudando a codificação dos estados) —, a Equivalência Combinacional (CEC) deixa de funcionar. Entramos então no domínio da **Equivalência Sequencial (*Sequential Equivalence Checking* — SEC)** [4].

> [!IMPORTANT]
> **Calibração Documental Explícita (Lacuna #3 do Cronograma):** Conforme explicitado em `Cronograma de Verificação Formal.md`, as fontes-base deste currículo detalham com rigor a equivalência combinacional e a simulação simbólica [4], **sem incluir manuais operacionais de ferramentas industriais dedicadas de SEC sobre RTL**. Este módulo consolida, portanto, a fundamentação matemática (máquinas sequenciais, *retiming*, máquina produto e bissimulação) derivada das fontes [4] sem extrapolar sobre ferramentas ausentes, preparando a transição prática para a validação de equivalência em compiladores de software no Estágio 14 [4, 15].

---

## Conceitos e Terminologia

### 1. Circuitos Sequenciais, *Flip-Flops* e *Retiming*
* ***Flip-Flop* (Registrador Síncrono de 1 bit):** Elemento básico de memória em hardware digital. Ele armazena 1 bit de estado interno $q_t \in \{0, 1\}$. A cada batida do sinal de relógio (*clock edge*), o *flip-flop* captura o valor que estava na sua entrada $d_t$ e passa a exibi-lo na saída no ciclo seguinte: $q_{t+1} = d_t$.
* **Circuito Sequencial (Máquina de Mealy / Moore):** Sistema síncrono definido formalmente pela tupla $M = (S, s_{\text{init}}, I, O, \delta, \lambda)$, onde:
  * $S$ é o conjunto de todos os estados possíveis dos *flip-flops* (se há $r$ *flip-flops*, $S = \{0, 1\}^r$);
  * $s_{\text{init}} \in S$ é o estado inicial logo após o pulso de *reset*;
  * $I$ e $O$ são os conjuntos de entradas e saídas primárias;
  * $\delta : S \times I \to S$ é a função de próximo estado ($q_{t+1} = \delta(q_t, i_t)$);
  * $\lambda : S \times I \to O$ é a função de saída ($y_t = \lambda(q_t, i_t)$) [4]. *(Numa máquina de **Moore**, $\lambda(q_t)$ depende apenas do estado atual; numa máquina de **Mealy**, $\lambda(q_t, i_t)$ pode depender também da entrada atual.)*
* ***Retiming*:** Otimização clássica de síntese física que **move *flip-flops* para frente ou para trás através de portas combinacionais** para equilibrar o atraso máximo entre estágios e aumentar a frequência máxima de relógio (*clock*) sem alterar o comportamento entrada-saída ciclo a ciclo [4].
* **Correspondência de Registradores (*Register Correspondence*):** Caso favorável em que $P_0$ e $P_n$ possuem exatamente os mesmos *flip-flops* nas mesmas posições (mesma codificação de estado e sem *retiming* entre eles). Quando há correspondência 1-para-1, podemos tratar as saídas dos registradores como entradas extras e reduzir a verificação novamente para **CEC** [4].

### 2. Máquina Produto e Bissimulação
* **Máquina Produto ($M_1 \times M_2$):** Construção síncrona que coloca duas máquinas sequenciais $M_1$ e $M_2$ lado a lado. A máquina produto recebe **uma única entrada $i_t$** por ciclo, envia essa entrada simultaneamente para $M_1$ e $M_2$, evolui ambos os estados em paralelo e testa se as saídas coincidem ($\lambda_1(s_1, i) = \lambda_2(s_2, i)$) [4].
* **Relação de Bissimulação ($R \subseteq S_1 \times S_2$):** Relação matemática entre pares de estados de $M_1$ e $M_2$ que garante que estados emparelhados $(s_1, s_2) \in R$ são externamente indistinguíveis: para toda entrada possível, produzem a mesma saída e evoluem para um novo par de estados que permanece em $R$ [4].

---

## 1. Por que a CEC Falha Quando Há Estado e *Retiming*

Considere duas implementações de um circuito simples com duas entradas booleanas $(x_t, c_t)$ a cada ciclo de relógio $t = 0, 1, 2, \dots$:

* **Versão Original ($M_1$):** Primeiro calcula $x_t \land c_t$ e depois guarda o resultado em **1 *flip-flop*** $r$, cuja saída é $y_1(t) = r_t$:
  * Estado inicial (*reset*): $r_0 = 0$.
  * Próximo estado: $r_{t+1} = x_t \land c_t$.
  * Saída: $y_1(t) = r_t$.

* **Versão com *Retiming* ($M_2$):** Move o *flip-flop* para trás da porta `AND`, colocando **2 *flip-flops*** $r_x$ e $r_c$ diretamente nas entradas e executando a porta `AND` após os registradores:
  * Estado inicial (*reset*): $(r_{x,0},\; r_{c,0}) = (0, 0)$.
  * Próximo estado: $r_{x,t+1} = x_t$ e $r_{c,t+1} = c_t$.
  * Saída: $y_2(t) = r_{x,t} \land r_{c,t}$.

```mermaid
flowchart LR
    subgraph M1 ["M1 (1 Flip-Flop na Saida)"]
        X1["xt, ct"] --> AND1["AND"] --> FF1["Flip-Flop r (q0=0)"] --> Y1["y1(t) = r_t"]
    end
    subgraph M2 ["M2 (Retiming: 2 Flip-Flops na Entrada)"]
        X2["xt, ct"] --> FF2["Flip-Flops rx, rc (0,0)"] --> AND2["AND"] --> Y2["y2(t) = rx_t AND rc_t"]
    end
    Y1 --> CMP["Comparador: y1(t) == y2(t) em todo ciclo t"]
    Y2 --> CMP
```

**Por que um *miter* combinacional (CEC) falha aqui?** Porque $M_1$ tem **1 registrador** ($r$) e $M_2$ tem **2 registradores** ($r_x, r_c$)! Não existe correspondência 1-para-1 entre os *flip-flops*! Se tentássemos comparar apenas o bloco combinacional de próximo estado, um lado calcula `x & c` (1 bit) e o outro copia `x` e `c` (2 bits).

Ainda assim, trace passo a passo os 5 primeiros ciclos para uma sequência de entradas $(x_t, c_t)$:

| Ciclo $t$ | Entrada $(x_t, c_t)$ | Estado de $M_1$ ($r_t$) | Saída $y_1(t)$ | Estado de $M_2$ $(r_{x,t}, r_{c,t})$ | Saída $y_2(t) = r_{x,t} \land r_{c,t}$ | Iguais? |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $t = 0$ | `(1, 0)` | `0` (*reset*) | **`0`** | `(0, 0)` (*reset*) | `0 & 0 =` **`0`** | Sim |
| $t = 1$ | `(1, 1)` | `1 & 0 = 0` | **`0`** | `(1, 0)` | `1 & 0 =` **`0`** | Sim |
| $t = 2$ | `(0, 1)` | `1 & 1 = 1` | **`1`** | `(1, 1)` | `1 & 1 =` **`1`** | Sim |
| $t = 3$ | `(1, 1)` | `0 & 1 = 0` | **`0`** | `(0, 1)` | `0 & 1 =` **`0`** | Sim |
| $t = 4$ | `(0, 0)` | `1 & 1 = 1` | **`1`** | `(1, 1)` | `1 & 1 =` **`1`** | Sim |

Mesmo com quantidades diferentes de *flip-flops*, as saídas $y_1(t)$ e $y_2(t)$ são idênticas para **toda sequência finita ou infinita de entradas**!

### Segundo Exemplo: Mudança de Codificação de Estado (Binário vs. *One-Hot*)
Outro caso clássico em que a CEC falha e a SEC é indispensável ocorre na **recodificação de máquinas de estados finitas (FSMs)**:
* **$M_A$ (Codificação Binária — 2 *flip-flops*):** Um controlador cíclico de 3 fases (`VERDE -> AMARELO -> VERMELHO -> VERDE`) usa 2 bits: `00` = Verde, `01` = Amarelo, `10` = Vermelho (note que o código `11` nunca deve ser alcançado).
* **$M_B$ (Codificação *One-Hot* — 3 *flip-flops*):** A síntese converte a máquina para 3 *flip-flops* (um bit por fase) porque em FPGAs isso reduz a lógica combinacional entre registradores: `100` = Verde, `010` = Amarelo, `001` = Vermelho.

Mais uma vez, $M_A$ tem **2 *flip-flops*** e $M_B$ tem **3 *flip-flops***. Além disso, o estado `11` em $M_A$ (e os estados `000`, `110`, etc., em $M_B$) nunca ocorrem a partir do *reset*. A relação de equivalência precisa emparelhar apenas os **estados alcançáveis**:

$$R_{\text{FSM}} = \big\{ (\text{00}, \text{100}),\; (\text{01}, \text{010}),\; (\text{10}, \text{001}) \big\}$$

Se você tentar provar equivalência partindo de um par arbitrário fora de $R_{\text{FSM}}$ (como `11` vs. `000`), um verificador ingênuo acusará falso contraexemplo! Somente provando que $(s_{A,\text{init}}, s_{B,\text{init}}) \in R_{\text{FSM}}$ e que as transições nunca saem de $R_{\text{FSM}}$ obtemos a prova correta.

---

## 2. Máquina Produto e Prova por Bissimulação

Para provar formalmente que $M_1$ e $M_2$ coincidem em todos os ciclos futuros, construímos a **máquina produto** $M_1 \times M_2$ e verificamos uma propriedade de segurança (*safety*) ao longo do tempo [4]:

$$\text{SEC}(M_1, M_2) \iff (M_1 \times M_2) \models \Box \big( \lambda_1(s_1, i) = \lambda_2(s_2, i) \big)$$

> **Como ler em português:** "$M_1$ e $M_2$ são sequencialmente equivalentes se e somente se, na máquina produto $M_1 \times M_2$ iniciada em $(s_{1,\text{init}}, s_{2,\text{init}})$, **sempre** ($\Box$) ao longo de todos os ciclos de relógio a saída de $M_1$ for igual à saída de $M_2$ para qualquer entrada $i$."
> * **Exemplo concreto:** No circuito acima, partindo de $r_0 = 0$ e $(r_{x,0}, r_{c,0}) = (0, 0)$, o par de saídas $(y_1(t), y_2(t))$ nunca pode assumir `(0, 1)` nem `(1, 0)` em nenhum ciclo $t \ge 0$.

Formalmente, a máquina produto $M_\times = M_1 \times M_2$ possui:
* **Espaço de estados:** $S_\times = S_1 \times S_2$ (pares de estados $(s_1, s_2)$);
* **Estado inicial:** $(s_{1,\text{init}}, s_{2,\text{init}})$;
* **Transição conjunta:** $\delta_\times((s_1, s_2), i) = (\delta_1(s_1, i),\; \delta_2(s_2, i))$;
* **Condição de erro (*Sequential Miter*):** $\text{err}(s_1, s_2, i) \iff \lambda_1(s_1, i) \neq \lambda_2(s_2, i)$.

### Provando para Tempo Infinito: Relação de Bissimulação $R$
Como testar ciclos até $t = \infty$ é impossível, buscamos uma **relação de bissimulação** (invariante relacional de equivalência) $R \subseteq S_1 \times S_2$ que satisfaça três condições [4]:
1. **Inicialização:** $(s_{1,\text{init}}, s_{2,\text{init}}) \in R$.
2. **Acordo de Saídas:** $\forall (s_1, s_2) \in R,\; \forall i \in I.\; \lambda_1(s_1, i) = \lambda_2(s_2, i)$.
3. **Preservação Indutiva:** $\forall (s_1, s_2) \in R,\; \forall i \in I.\; \big(\delta_1(s_1, i),\; \delta_2(s_2, i)\big) \in R$.

> **Como ler em português:** "Se os estados iniciais estão relacionados por $R$ (1), todo par em $R$ produz saídas iguais (2) e toda transição leva pares de $R$ novamente para dentro de $R$ (3), então por indução matemática nenhum erro é alcançável em tempo finito ou infinito."
> * **Exemplo concreto (*Retiming*):** Definimos a relação:
>   $$R = \big\{ \big(r,\; (r_x, r_c)\big) \;\big|\; r = (r_x \land r_c) \big\}$$
>   1. *Inicialização:* $0 = (0 \land 0)$ é verdadeiro.
>   2. *Acordo de saídas:* $y_1 = r = r_x \land r_c = y_2$ vale diretamente pela definição de $R$.
>   3. *Preservação:* Após qualquer entrada $(x, c)$, o próximo estado é $r' = x \land c$ e $(r'_x, r'_c) = (x, c)$, satisfazendo $r' = r'_x \land r'_c$. Prova completa para infinitos ciclos!

---

## 3. Verificação Indutiva da Máquina Produto em Python + Z3

Podemos checar os 3 axiomas da bissimulação $R$ automaticamente em poucos segundos usando o Z3 — exatamente como um verificador indutivo faz sobre a máquina produto — e também testar o que ocorre quando injetamos um bug sutil em $M_2$ (por exemplo, inicializando `rc` em `True` no *reset* ou usando `Or` em vez de `And`):

```python
from z3 import Bool, And, Or, Implies, Not, Solver, unsat, sat

def check_retiming_bisimulation(buggy_reset=False):
    r, rx, rc, x, c = Bool("r"), Bool("rx"), Bool("rc"), Bool("x"), Bool("c")

    # Relacao de bissimulacao candidata R(r, rx, rc)
    def R(st_r, st_rx, st_rc):
        return st_r == And(st_rx, st_rc)

    # Condicao inicial: M1 comeca com r=0; M2 comeca com (0,0) ou bug (0,1)
    init_r, init_rx, init_rc = False, False, buggy_reset
    init_ok = R(init_r, init_rx, init_rc)

    # Acordo de saidas: R => (y1 == y2)
    out_ok = Implies(R(r, rx, rc), r == And(rx, rc))

    # Preservacao sob transicao: R(atual) => R(proximo)
    r_next, rx_next, rc_next = And(x, c), x, c
    step_ok = Implies(R(r, rx, rc), R(r_next, rx_next, rc_next))

    s = Solver()
    # Negamos a validade dos 3 axiomas (para algum estado atual e entrada)
    s.add(Not(And(init_ok, out_ok, step_ok)))
    res = s.check()
    if res == unsat:
        print(f"[UNSAT] Bissimulacao R provada para todo ciclo t >= 0 (buggy_reset={buggy_reset}).")
    elif res == sat:
        print(f"[SAT] Axioma de bissimulacao violado! Contraexemplo/estado: {s.model()}")

if __name__ == "__main__":
    check_retiming_bisimulation(buggy_reset=False)
    check_retiming_bisimulation(buggy_reset=True)
```

Note que, se colocarmos `rc = 1` no *reset* (`buggy_reset=True`), quando `x = 1, c = 0` no ciclo `t = 0`, `M1` tem `r = 0`, `M2` tem `(0, 1)` (ainda dá `0 & 1 = 0`), mas se `rx` e `rc` começarem ambos em `1`, já no ciclo `0` as saídas divergem (`y1 = 0` vs. `y2 = 1`) — e o Z3 aponta a violação na hora!

---

## 4. Ligação com a Fase 3 e Calibração da Lacuna Documental

Como $\text{SEC}(M_1, M_2)$ reduz equivalência temporal a *safety checking* $\Box(\lambda_1 = \lambda_2)$ sobre $M_1 \times M_2$, os algoritmos simbólicos do **Estágio 9** conectam-se diretamente aqui [4]:
* **BMC (*Bounded Model Checking*):** Desenrola $M_1 \times M_2$ por $k$ ciclos de relógio ($k$-*step sequential miter*) para caçar defeitos perto do *reset*.
* **Indução-$k$ e IC3/PDR:** Tentam sintetizar o invariante relacional $R$ automaticamente sem desenrolar o sistema para sempre.

### Equivalência Ciclo a Ciclo vs. *Pipelining* (Latência Deslocada)
Considere uma otimização comum em processadores e aceleradores de IA: dividir um cálculo lento (ex.: multiplicador de 1 ciclo $M_{\text{1-ciclo}}$) em **2 estágios de *pipeline*** ($M_{\text{2-ciclos}}$) para dobrar a frequência de relógio.
* No ciclo $t$, $M_{\text{1-ciclo}}$ entrega a resposta no ciclo $t+1$;
* Já $M_{\text{2-ciclos}}$ entrega a mesma resposta apenas no ciclo $t+2$!

| Ciclo $t$ | Entrada $x_t$ | Saída $M_{\text{1-ciclo}}$ | Saída $M_{\text{2-ciclos}}$ | Comparação Direta ($\lambda_1(t) = \lambda_2(t)$) |
| :---: | :---: | :---: | :---: | :---: |
| `0` | `5` | `0` (reset) | `0` (reset) | Sim |
| `1` | `8` | **`25`** ($5^2$) | **`0`** (ainda no estágio 1) | **Falha ingênua!** |
| `2` | `3` | **`64`** ($8^2$) | **`25`** ($5^2$ saiu agora!) | **Falha ingênua!** |

Se compararmos as duas máquinas diretamente no mesmo ciclo $t$, a máquina produto acusa divergência no ciclo `1`! Para verificar *pipelining*, precisamos **alinhar a referência** inserindo um registrador de atraso artificial na saída de $M_{\text{1-ciclo}}$ (ou comparar transações completas via sinal `valid`), transformando o problema novamente numa bissimulação síncrona!

Contudo, retomando a **Calibração Documental #3** destacada no início:
* Em **hardware RTL**, ferramentas comerciais de SEC empregam heurísticas proprietárias avançadas (alinhamento de *pipeline*, detecção de *clock-gating* e *reset*) que não integram as referências deste currículo [4].
* Em **software**, o problema equivalente — comparar duas versões de um programa com estados internos diferentes (variáveis movidas da pilha para registradores, instruções reordenadas, laços desenrolados) — conta com ferramental aberto de ponta e documentação exaustiva nas fontes: **CompCert** e **Alive2** [4, 15]. É para essa transição que avançamos no módulo `04`.

---

## 5. Armadilhas Conceituais em Equivalência Sequencial

1. **Aplicar CEC Onde Houve *Retiming*:** Comparar diretamente registradores por nome em um *miter* combinacional quando um *flip-flop* mudou de posição gera falsos contraexemplos imediatos [4].
2. **Ignorar Registradores Sem *Reset*:** Se alguns *flip-flops* iniciam em valor indeterminado antes de uma sequência de inicialização, começar a máquina produto em estados arbitrários acusa divergências espúrias pré-inicialização.
3. **Confundir Equivalência Ciclo a Ciclo com Equivalência Transacional:** Otimizações de *pipelining* deslocam a saída em $+1$ ou mais ciclos; nesses casos, igualdade ciclo a ciclo ($\lambda_1(t) = \lambda_2(t)$) falha e deve ser substituída por alinhamento transacional ou protocolo *valid/ready*.

---

## Resumo de Transição (Semana 26 — Parte 2)

| Critério | CEC (Módulos 01–02) | SEC (Este Módulo) | Model Checking Geral (Fase 3) |
| :--- | :--- | :--- | :--- |
| **Memória / Estado** | Nenhuma (sem *flip-flops*) | Finita (*flip-flops* em $M_1 \times M_2$) | Finita ou infinita (sistemas arbitrários) |
| **Alvo da Prova** | Igualdade booleana $P_n \Leftrightarrow P_0$ | Segurança temporal $\Box(\lambda_1 = \lambda_2)$ | Propriedades gerais LTL / CTL ($\Box, \Diamond$) |
| **Especificação** | Circuito de referência $P_0$ | Máquina de referência $M_1$ | Fórmulas escritas do zero pelo engenheiro |

1. **CEC ($P_n \Leftrightarrow P_0$)** decide equivalência sem memória via *miter* e SAT/SMT [4].
2. **SEC** transforma equivalência temporal em segurança $\Box(\lambda_1 = \lambda_2)$ sobre a máquina produto $M_1 \times M_2$, caracterizada por uma relação de bissimulação $R$ [4].
3. **Em software**, essa relação de bissimulação evolui para **diagramas de simulação** (no CompCert) e **refinamento semântico assimétrico ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)** (no Alive2) [4, 15].

### Exercício Rápido de Fixação
Antes de avançar para o módulo `04`:
1. Altere no script `check_retiming_bisimulation` o valor de `r_next` para `Or(x, c)` mantendo `M2` com `And(rx, rc)` e execute para observar o contraexemplo gerado pelo Z3.
2. Verifique à mão por que a máquina de 3 estados `VERDE -> AMARELO -> VERMELHO` em codificação *one-hot* preserva $R_{\text{FSM}}$ em todos os passos a partir de `(00, 100)`.

---

## Referências

* **[4]** John Harrison, *Formal Verification* (Notas de Cambridge — Equivalência Combinacional, Máquinas de Estados e Simulação Simbólica).
* **[15]** Nuno P. Lopes, Juneyoung Lee, Chung-Kil Hur, Zhengyang Liu, John Regehr, *Alive2: Bounded Translation Validation for LLVM* (Transição para verificação de equivalência em compiladores).

---

## Navegação

* **Acima:** [Índice do Estágio 13](./README.md)
* **Anterior:** [02 — Simulação Simbólica e Abstração Ternária `{0, 1, X}`](./02-symbolic-simulation-ternary-abstraction.md)
* **Próximo:** [04 — Ponte para Software: De Igualdade Booleana a Refinamento](./04-bridge-to-compiler-equivalence.md)
