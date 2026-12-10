# 02 — Autómatos Temporizados, Matrizes de Zonas (DBM) e UPPAAL

[Índice do Estágio 10](./README.md) | [Anterior: 01 — Ciclo CEGAR, Lazy Abstraction e Interpolação de Craig](./01-cegar-and-craig-interpolation.md) | [Próximo: 03 — Autómatos Híbridos e Hibridização Conservativa](./03-hybrid-automata-and-conservatism.md)

---

No Estágio 08, vimos que o `timeout` do Promela **não mede tempo físico real**: ele só dispara quando mais nenhum processo consegue dar um passo. Mas em sistemas embarcados reais — um *airbag* automóvel, uma cancela ferroviária ou um protocolo de rede sem fios — a segurança depende de **prazos contínuos exatos** (*"a cancela tem de fechar em no máximo 10,0 segundos após o comboio passar no sensor; se o ACK não chegar em 5,0 ms, retransmita"*).

Como o tempo físico é contínuo ($\mathbb{R}_{\ge 0}$, com infinitos números reais entre `1.0` e `1.1`, como `1.0001`, `1.00001`...), um protocolo com relógios possui **infinitos não-enumeráveis estados**! Ainda assim, em 1994, Rajeev Alur e David Dill provaram um resultado extraordinário: os **Autómatos Temporizados** mantêm a alcançabilidade **100% decidível** — permitindo criar o verificador industrial **UPPAAL** [9, 12].

---

## Conceitos e Terminologia

### 1. Autómatos Temporizados (Alur & Dill, 1994)
* **Relógios Reais Contínuos ($c \in C$):** Cronómetros especiais de valor real não-negativo ($\mathbb{R}_{\ge 0}$). Enquanto o sistema espera numa localização, **todos os relógios avançam juntos exatamente à mesma velocidade unitária ($\dot{c} = 1$, isto é, 1 segundo por segundo)** [9, 12].
* **Localização (*Location*, $\ell$):** Um estado discreto de controlo do autómato (como `Idle`, `Req`, `Wait`, `CS`). O estado completo do sistema é o par $(\ell, v)$, onde $v$ dá o valor real atual de cada relógio [12].
* **Guarda de Transição (*Guard*):** Condição sobre relógios escrita numa seta, da forma $c \bowtie k$ ou $c_1 - c_2 \bowtie k$ (com $k \in \mathbb{N}$ e $\bowtie \in \{<, \le, =, \ge, >\}$). **O que faz:** *habilita* a transição — a seta só pode ser atravessada quando a guarda for verdadeira [12].
* **Invariante de Localização (*Location Invariant*):** Restrição de relógio colocada **dentro** de uma localização (geralmente um limite superior como `x <= 5`). **O que faz:** *obriga* o sistema a sair daquela localização antes que o relógio ultrapasse o limite! Sem invariantes, o sistema poderia ficar parado numa localização por 10 milhões de anos sem disparar nenhuma seta [12].
* **Reset de Relógio ($c := 0$):** Ação executada instantaneamente ao cruzar uma seta, zerando um ou mais cronómetros para recomeçar a contagem [9, 12].
* **`urgent` e `committed` (UPPAAL):** Localizações especiais onde o tempo **não pode passar** ($\Delta t = 0$): `urgent` obriga a sair no mesmo instante de tempo; `committed` vai além e exige que o próximo passo do sistema inteiro parta de uma localização comprometida (útil para difusão atómica de mensagens).

### 2. Regiões e Matrizes de Limites de Diferenças (DBM)
* **Regiões de Equivalência (*Clock Regions*):** Partição teórica finita de $\mathbb{R}_{\ge 0}^{|C|}$ que agrupa valores contínuos de relógios que satisfazem as mesmas guardas e têm a mesma ordem das partes fracionárias — provando que o problema é decidível [9, 12].
* **Zonas Convexas e DBM (*Difference Bound Matrix*):** Em vez de quebrar o espaço em milhões de regiões minúsculas, o **UPPAAL** agrupa conjuntos inteiros de instantes contínuos numa **zona convexa** descrita por diferenças entre pares de relógios ($c_i - c_j \le b_{ij}$), guardada numa pequena matriz quadrada $(|C|+1) \times (|C|+1)$ chamada **DBM** [9, 12].

---

## 1. Como uma DBM Guarda Infinitos Instantes Reais numa Matriz Finita

Adicionamos um relógio fictício fixo $c_0 \equiv 0$ (o "zero") para conseguir escrever limites absolutos como diferenças:
* $x \le 4$ vira $x - c_0 \le 4$;
* $x \ge 1$ (ou seja, $-x \le -1$) vira $c_0 - x \le -1$.

Cada entrada $D_{ij} = (m_{ij}, \prec_{ij})$ na matriz armazena a desigualdade $c_i - c_j \prec_{ij} m_{ij}$ (onde $\prec_{ij}$ é $\le$ ou $<$, e $\infty$ significa sem limite) [12].

### 1.1 Exemplo Concreto de DBM $3 \times 3$ (2 Relógios $x, y$ + $c_0$)
Suponha que o sistema acabou de entrar numa localização onde sabemos que $1 \le x \le 4$, $0 \le y \le 3$ e $x - y < 2$. A matriz DBM sobre $(c_0, x, y)$ é:

| $c_i \setminus c_j$ | **$c_0$ ($0$)** | **$x$** | **$y$** | Significado da linha |
| :--- | :--- | :--- | :--- | :--- |
| **$c_0$** | $(0, \le)$ | $(-1, \le)$ | $(0, \le)$ | $c_0 - x \le -1 \iff x \ge 1$; $y \ge 0$ |
| **$x$** | $(4, \le)$ | $(0, \le)$ | $(2, <)$ | $x \le 4$; $x - y < 2$ |
| **$y$** | $(3, \le)$ | $(\infty, <)$ | $(0, \le)$ | $y \le 3$ |

Observe como o UPPAAL executa duas operações fundamentais sobre essa matriz em microssegundos:
1. **Passagem Contínua do Tempo (`up`):** Quando deixamos o tempo avançar livremente, ambos $x$ e $y$ crescem pelo mesmo $\Delta t$, logo **as diferenças $x - y$ nunca mudam**! Basta trocar a coluna 0 (limites superiores $x \le 4, y \le 3$) por $(\infty, <)$ e depois intersectar com o invariante da localização atual!
2. **Forma Canónica Fechada (Floyd–Warshall em $O(|C|^3)$):** Na tabela acima, como $x \le 4$ e $c_0 - x \le -1$, podemos deduzir o limite mais apertado $y - x \le \dots$ combinando $y - c_0 \le 3$ e $c_0 - x \le -1 \implies y - x \le 2$! O algoritmo de caminhos mais curtos de **Floyd–Warshall** aperta todas as entradas da matriz de uma vez. Se aparecer um número negativo na diagonal principal ($D_{ii} < 0$, como $x - x < 0$), significa que a zona ficou **vazia** (aquela transição é impossível sob os prazos atuais)!

---

## 2. Exemplo Completo no UPPAAL: Protocolo de Exclusão Mútua de Fischer

O **Protocolo de Fischer** garante que dois ou mais processos nunca entrem juntos na secção crítica (`CS`), usando apenas uma variável inteira partilhada `id` (inicialmente `0`, indicando livre) e um relógio local `x` por processo com constantes de tempo $A$ e $B$ [12]:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Req : "id == 0 / x := 0"
    Req --> Wait : "x <= A / id := pid, x := 0"
    Wait --> Idle : "x > B && id != pid"
    Wait --> CS : "x > B && id == pid"
    CS --> Idle : "id := 0"
```

**Regras de localização (invariantes) e transição:**
* **`Idle`:** Sem invariante (o processo pode descansar o tempo que quiser). Se vir `id == 0`, zera o relógio (`x := 0`) e avança para `Req`.
* **`Req` (Invariante `x <= A`!):** O processo compromete-se a escrever a sua identidade `id := pid` **em no máximo $A$ unidades de tempo**, zerando novamente `x := 0` ao entrar em `Wait`.
* **`Wait`:** O processo espera **estritamente mais do que $B$** unidades de tempo (`x > B`). Se ainda vir `id == pid`, entra em `CS`; se outro processo tiver sobrescrito `id`, volta para `Idle`.

### 2.1 Por que a Desigualdade $A < B$ Decide Tudo?

1. **Caso Seguro ($A = 2, B = 3$, ou seja $A < B$):**
   * Suponha que $P_1$ lê `id == 0` no instante $t = 0$ e vai para `Req`. Logo antes dele escrever, $P_2$ também lê `id == 0` no instante $t = 0{,}5$ e vai para `Req`.
   * $P_1$ escreve `id := 1` no máximo até $t = 2$ e entra em `Wait` (zera $x_1$). Para entrar em `CS`, $P_1$ terá de esperar até pelo menos $t_{\text{CS}} > 2 + 3 = 5$ (se escreveu em 2) — ou em geral, se escreveu em $t_1 \le 2$, só testa `x_1 > 3` depois de $t_1 + 3$.
   * Como $P_2$ entrou em `Req` antes de $P_1$ ter escrito `id := 1`, $P_2$ começou em `Req` antes de $t_1$, e pelo invariante `x_2 <= 2`, $P_2$ **obrigatoriamente** escreverá `id := 2` até $t_1 + 2 < t_1 + 3$ — ou seja, **antes** de $P_1$ sair de `Wait`! Ao terminar a espera `x_1 > 3`, $P_1$ vê `id == 2 != 1` e recua para `Idle`, evitando a colisão!
2. **Caso com Bug de Timeout ($A = 3, B = 2$, ou seja $A \ge B$):**
   * $t = 0{,}0$: $P_1$ lê `id == 0` $\to$ `Req` ($x_1 = 0$).
   * $t = 0{,}1$: $P_2$ lê `id == 0` $\to$ `Req` ($x_2 = 0$).
   * $t = 0{,}2$: $P_1$ escreve `id := 1` $\to$ `Wait` ($x_1 = 0$).
   * $t = 2{,}3$: $x_1 = 2{,}1 > B (2)$! $P_1$ vê `id == 1` e **entra em `CS`**!
   * $t = 2{,}5$: $P_2$ (cujo invariante em `Req` é $x_2 \le 3$, portanto ainda tem folga!) escreve `id := 2` $\to$ `Wait` ($x_2 = 0$).
   * $t = 4{,}6$: $x_2 = 2{,}1 > B (2)$! $P_2$ vê `id == 2` e **também entra em `CS`** — violação da exclusão mútua!

### 2.2 Consultas de Verificação (Subconjunto TCTL do UPPAAL)

| Consulta UPPAAL | Como ler em português | Resultado ($A=2, B=3$) | Resultado ($A=3, B=2$) |
| :--- | :--- | :--- | :--- |
| `A[] not (P1.CS and P2.CS)` | *"Sempre, em todos os caminhos, P1 e P2 não estão juntos em CS"* | **Satisfied** | **NOT satisfied** (mostra traço acima!) |
| `A[] not deadlock` | *"Nunca ocorre deadlock (nem timelock)"* | **Satisfied** | **Satisfied** |
| `E<> P1.CS` | *"Existe algum caminho onde P1 chega a CS"* (sanidade!) | **Satisfied** | **Satisfied** |
| `P1.Req --> P1.CS` | *"Sempre que P1 entra em Req, eventualmente entra em CS"* | **NOT satisfied** (sem justiça, P2 pode vencer sempre) | **NOT satisfied** |

---

## 3. Armadilhas Críticas

1. **Esquecer o Invariante `x <= A` na Localização `Req`:** Sem o invariante dentro de `Req`, `P2` poderia esperar 100 segundos em `Req` antes de escrever `id := 2`, quebrando a exclusão mútua para qualquer $B$! [12]
2. **Deadlock Temporal (*Timelock*) e Comportamento de Zenão:** Se uma localização tem invariante `x <= 5` e a única seta de saída exige `x >= 6`, o sistema congela no instante $t = 5$ sem o tempo poder avançar — erro detetado por `A[] not deadlock`. Já o **comportamento de Zenão** ocorre quando um laço de transições dispara infinitas vezes em 0 segundos (`x == 0 / x := 0`), impedindo o tempo real de avançar! [12]
3. **Confundir `>` com `>=` na Fronteira ($A = 2, B = 2$ com `x >= 2`):** Com `x <= 2` em `Req` e `x >= 2` em `Wait -> CS`, ambos podem disparar **exatamente** em $t = 2{,}0$ e invadir `CS` juntos! As DBMs do UPPAAL distinguem `<` de `<=` exatamente para apanhar erros de fronteira [12].

---

## 4. Roteiro de Laboratório (Semana 20 — Parte 1)

Baseado no roteiro da Semana 20 [12]:

1. **Construção Manual de DBM:**
   * Escreva a matriz DBM $3 \times 3$ para $x \in [2, 5]$, $y \in [1, 4]$ e $x - y \le 2$, aplique Floyd–Warshall para encontrar o limite apertado implícito de $y - x$, e depois simule o operador `up` (passagem de tempo).
2. **Protocolo de Fischer no UPPAAL:**
   * Instale o **UPPAAL** e modele o *template* `Process(const int[1,N] pid)` com `A = 2, B = 3`.
   * Execute as 4 consultas da Secção 2.2. Em seguida, mude para `A = 3, B = 2` (e teste também `A = 2, B = 2` com `x >= B`), reproduzindo o traço temporizado concreto com os valores de `x` no **Simulator** [12].

---

## Referências

* **[9]** Reachability Analysis of Nonlinear Systems using Conservative Polynomialization and Non-Convex Sets.
* **[12]** UPPAAL Lec 02 1 Timed Automata - YouTube.

---

## Navegação

* **Topo:** [Índice do Estágio 10](./README.md)
* **Anterior:** [01 — Ciclo CEGAR, Lazy Abstraction e Interpolação de Craig](./01-cegar-and-craig-interpolation.md)
* **Próximo:** [03 — Autómatos Híbridos e Hibridização Conservativa](./03-hybrid-automata-and-conservatism.md)
