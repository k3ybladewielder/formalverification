# 04 — Widening, Narrowing, Particionamento e Subaproximação

[Índice do Estágio 11](./README.md) | [Anterior: 03 — Espectro de Domínios Abstratos](./03-abstract-domains-spectrum.md) | [Próximo Estágio: 01 — Arquitetura do Frama-C/Eva →](../stage-12/01-frama-c-eva-architecture.md)

---

No módulo anterior, vimos que o domínio de **Intervalos** representa conjuntos infinitos de inteiros usando apenas dois números $[l, u]$. Porém, esse poder traz um perigo operacional sério: **o reticulado de Intervalos não satisfaz a Condição de Cadeia Ascendente (ACC)** [3, 43]. Podemos construir cadeias crescentes infinitas:

$$[0, 0] \sqsubset^\sharp [0, 1] \sqsubset^\sharp [0, 2] \sqsubset^\sharp [0, 3] \sqsubset^\sharp \dots$$

Num programa com um laço `while`, o analisador não pode esperar milhões de passos — ou para sempre — até a cadeia estabilizar. Precisamos de um mecanismo que **acelere a convergência e garanta terminação em tempo finito** sem perder *soundness*, e depois de outro mecanismo que **recupere a precisão perdida** nessa aceleração [3, 43]. Por fim, contrastamos essa abordagem clássica de **sobreaproximação** (Cousot & Cousot) com o paradigma moderno de **subaproximação** (*Incorrectness Logic* de O'Hearn) [3].

---

## Conceitos Fundamentais e Terminologia

### 1. Aceleração e Refinamento de Pontos Fixos

* **Operador de Alargamento (*Widening*, $\nabla : A \times A \to A$):**
  Um operador binário que compara o estado da iteração anterior ($x$) com o novo estado candidato ($y$) e **extrapola diretamente para o infinito** (ou para um teto finito pré-selecionado) qualquer limite que tenha crescido, forçando o laço a estabilizar em pouquíssimos passos [3, 43].
  * **Como ler em português:** $x \nabla y$ lê-se *"$x$ alargado por $y$"* — *"mantenha o que não mudou entre $x$ e $y$, e jogue para $\pm\infty$ a ponta que se moveu!"*
  * **Exemplo numérico imediato:** $[0, 0] \nabla [0, 1] = [0, +\infty)$ (o piso $0$ ficou parado, mas o teto subiu de $0$ para $1$, então salta para $+\infty$).

* **Operador de Estreitamento (*Narrowing*, $\triangle : A \times A \to A$):**
  Um operador aplicado **somente após** o *widening* ter convergido para um pós-ponto fixo *sound*. Ele conduz uma iteração descendente finita que usa as guardas do laço para substituir limites $\pm\infty$ excessivos pelos valores reais permitidos pelo código [3, 43].
  * **Como ler em português:** $x \triangle y$ lê-se *"$x$ estreitado por $y$"* — *"se alguma ponta de $x$ ainda estiver no infinito ($\pm\infty$), troque-a pela ponta finita que $y$ descobriu."*
  * **Exemplo numérico imediato:** $[0, +\infty) \triangle [0, 10] = [0, 10]$.

* **Iteração Retardada (*Delayed Widening*) e Limiares (*Thresholds*):**
  Heurísticas práticas usadas em analisadores reais: em vez de ligar $\nabla$ na 1.ª volta do laço, o analisador faz $k$ iterações normais com $\sqcup^\sharp$ (para laços curtos de 3 ou 4 voltas terminarem com precisão exata), ou salta o teto primeiro para constantes extraídas do código (ex.: tamanho de *array* `16` ou `256`) antes de saltar para $+\infty$.

* **Particionamento de Estados / Traços (*State / Trace Partitioning*):**
  Técnica que mantém vários estados abstratos separados por ponto do programa (ex.: separando a 1.ª iteração do laço das iterações seguintes) em vez de fundir tudo num único `join` prematuro [3, 43].

### 2. Sobreaproximação vs. Subaproximação

* **Sobreaproximação (*Over-Approximation* — Cousot & Cousot, 1977):**
  Garante $\text{Estados Reais} \subseteq \gamma(a)$ [1, 3]. Prova **ausência de bugs** (zero falsos negativos = *sound*), mas aceita **falsos positivos** (falsos alarmes).
* **Subaproximação (*Under-Approximation* / *Incorrectness Logic* — O'Hearn, 2019+):**
  Garante $\gamma(a) \subseteq \text{Estados Reais}$ [3]. Prova **presença de bugs** com **zero falsos positivos** (todo bug reportado é alcançável na prática), mas aceita **falsos negativos** (pode ignorar caminhos complexos).

---

## 1. Traço Completo Linha a Linha: Sem *Widening*, Com *Widening* e Com *Narrowing*

Vamos analisar o mesmo programa em C sob três regimes diferentes no domínio de **Intervalos**:

```c
int i = 0;        // p0 -> p1 (entrada)
while (i < 10) {  // p1 (cabecalho do laco)
    i = i + 1;    // p2 (corpo: i < 10)
}
// p3 (saida: i >= 10)
```

Em cada passo, a equação no cabeçalho $p_1$ junta a entrada inicial $[0, 0]$ com o retorno do corpo:
$$F^\sharp_{\text{cab}}(I) = [0, 0] \;\sqcup^\sharp\; \Big(\big(I \sqcap^\sharp (-\infty, 9]\big) +^\sharp [1, 1]\Big)$$

### Cenário A: Iteração Padrão de Kleene (Sem *Widening*)

Partindo de $I_0 = [0, 0]$ no cabeçalho após a atribuição `i = 0`:
1. $I_0 = [0, 0]$. Corpo ($I_0 \sqcap^\sharp (-\infty, 9]$) = $[0, 0]$. Após `i++`: $[1, 1]$. $I_1 = [0, 0] \sqcup^\sharp [1, 1] = [0, 1]$.
2. $I_1 = [0, 1]$. Corpo = $[0, 1]$. Após `i++`: $[1, 2]$. $I_2 = [0, 0] \sqcup^\sharp [1, 2] = [0, 2]$.
3. $I_2 = [0, 2] \implies I_3 = [0, 3]$.
4. $\dots$ cresce 1 unidade por iteração: $[0, 4], [0, 5], [0, 6], [0, 7], [0, 8], [0, 9] \dots$
5. **Passo 10:** $I_{10} = [0, 10]$. Corpo ($[0, 10] \sqcap^\sharp (-\infty, 9]$) = $[0, 9]$. Após `i++`: $[1, 10]$. $I_{11} = [0, 0] \sqcup^\sharp [1, 10] = [0, 10] = I_{10}$!

Levou **11 iterações** para `while (i < 10)`. Se o limite fosse `while (i < 1000000)`, levaria **1.000.001 iterações**; e se fosse `while (i < n)` (com `n` desconhecido) ou `while (le_sensor() > 0) i++`, **não terminaria jamais!**

### Cenário B: Iteração com *Widening* ($\nabla$) — Convergência em 2 Passos!

A definição formal de um operador de *widening* válido $\nabla : A \times A \to A$ exige [3, 43]:
1. **Cobertura:** $\forall x, y.\; x \sqsubseteq^\sharp x \nabla y \;\land\; y \sqsubseteq^\sharp x \nabla y$.
2. **Estabilização finita:** Toda sequência $x_{n+1} = x_n \nabla y_{n+1}$ estabiliza em um número finito de passos.

Em Intervalos, o *widening* clássico de Cousot & Cousot é:
$$[a, b] \nabla [c, d] = \big[\; \text{se } c < a \text{ então } -\infty \text{ senão } a,\quad \text{se } d > b \text{ então } +\infty \text{ senão } b \;\big]$$
*(e $\bot \nabla y = y$, $x \nabla \bot = x$).*

Executando linha a linha em `while (i < 10) { i = i + 1; }`:
* **Início ($I_0$):** $[0, 0]$.
* **Passo 1:**
  * Corpo: $I_0 \sqcap^\sharp (-\infty, 9] = [0, 0]$.
  * Após `i = i + 1`: $[0, 0] +^\sharp [1, 1] = [1, 1]$.
  * Candidato pelo *join*: $Y_1 = [0, 0] \sqcup^\sharp [1, 1] = [0, 1]$.
  * Aplicando $\nabla$: $I_1 = I_0 \nabla Y_1 = [0, 0] \nabla [0, 1]$. Como $0 \not< 0$ (piso estável) e $1 > 0$ (teto cresceu!), o teto salta para $+\infty$:
    $$I_1 = \mathbf{[0, +\infty)}$$
* **Passo 2:**
  * Corpo: $[0, +\infty) \sqcap^\sharp (-\infty, 9] = [0, 9]$.
  * Após `i = i + 1`: $[0, 9] +^\sharp [1, 1] = [1, 10]$.
  * Candidato pelo *join*: $Y_2 = [0, 0] \sqcup^\sharp [1, 10] = [0, 10]$.
  * Aplicando $\nabla$: $I_2 = I_1 \nabla Y_2 = [0, +\infty) \nabla [0, 10]$. Como $0 \not< 0$ e $10 \not> +\infty$:
    $$I_2 = [0, +\infty) = I_1 \quad \textbf{(Ponto fixo atingido em 2 passos!)}$$
* **Saída do laço (`i >= 10`):**
  $$I_{\text{saída}} = [0, +\infty) \sqcap^\sharp [10, +\infty) = \mathbf{[10, +\infty)}$$

**Observe o ganho e o custo:** Terminou em **2 passos** (e funcionaria em 2 passos mesmo se fosse `i < 1000000000`!). E $[0, +\infty)$ é garantidamente um **pós-ponto fixo *sound*** ($F^\sharp([0, +\infty)) = [0, 10] \sqsubseteq^\sharp [0, +\infty)$). Porém, na saída obtivemos $i \in [10, +\infty)$ em vez de $[10, 10]$ — se o programa fizesse `buf[i] = 0` com `buf[11]` após o laço, teríamos um **falso alarme**!

### Cenário C: Fase Descendente com *Narrowing* ($\triangle$) — Recuperando `[0, 10]` e `[10, 10]`!

Como $I_{\text{wid}} = [0, +\infty)$ já é um pós-ponto fixo confirmado ($F^\sharp(I_{\text{wid}}) \sqsubseteq^\sharp I_{\text{wid}}$), podemos aplicar o **estreitamento (*narrowing*, $\triangle$)** para apertar limites infinitos sem jamais cruzar abaixo da semântica real [3, 43].

Um *narrowing* válido satisfaz: (1) $y \sqsubseteq^\sharp x \implies y \sqsubseteq^\sharp (x \triangle y) \sqsubseteq^\sharp x$, e (2) toda sequência descendente estabiliza em passos finitos. Em Intervalos:

$$[a, b] \triangle [c, d] = \big[\; \text{se } a = -\infty \text{ então } c \text{ senão } a,\quad \text{se } b = +\infty \text{ então } d \text{ senão } b \;\big]$$

Executando linha a linha a partir de $J_0 = I_{\text{wid}} = [0, +\infty)$:
* **Passo 1 de Narrowing:**
  * Calculamos $F^\sharp(J_0)$:
    * Corpo: $[0, +\infty) \sqcap^\sharp (-\infty, 9] = [0, 9]$.
    * Após `i = i + 1`: $[1, 10]$.
    * *Join* com entrada $[0, 0]$: $F^\sharp(J_0) = [0, 10]$.
  * Aplicamos $\triangle$:
    $$J_1 = J_0 \triangle F^\sharp(J_0) = [0, +\infty) \triangle [0, 10] = \mathbf{[0, 10]}$$
    *(Porque $a = 0 \neq -\infty$ manteve $0$, e $b = +\infty$ foi substituído por $d = 10$!)*
* **Passo 2 de Narrowing (verificação):**
  * $F^\sharp([0, 10]) = [0, 0] \sqcup^\sharp (([0, 10] \sqcap^\sharp (-\infty, 9]) +^\sharp [1, 1]) = [0, 10]$.
  * $J_2 = [0, 10] \triangle [0, 10] = [0, 10] = J_1$ (estabilizou!).
* **Saída do laço (`i >= 10`):**
  $$J_{\text{saída}} = [0, 10] \sqcap^\sharp [10, +\infty) = \mathbf{[10, 10]} \quad \text{(Valor exato } i = 10\text{!)}$$

```mermaid
flowchart LR
    Init["Cabecalho inicial I_0 = [0, 0]"] -->|"Ascendente + Widening (2 passos)"| Wid["Pos-Ponto Fixo Sound [0, +inf)"]
    Wid -->|"Descendente + Narrowing (1 passo)"| Nar["Refinado [0, 10] -> Saida [10, 10]"]
    Part["Particionamento de Estados"] -.->|"Evita joins prematuros em flags/if"| Wid
```

> [!WARNING]
> **Armadilha de *Soundness*:** Nunca aplique *narrowing* antes de a fase com *widening* ter convergido para um pós-ponto fixo real ($F^\sharp(x) \sqsubseteq^\sharp x$). Se você interromper o *widening* no meio por limite de iterações e aplicar $\triangle$, o resultado pode cair **abaixo** de $\text{lfp } F$ e perder *soundness* [3, 43]! Além disso, lembre-se de que $\nabla$ não é comutativo nem monótono, e só deve ser aplicado em **pontos de corte de ciclos** (cabeçalhos de laços), nunca em junções simples de `if/else` [43].

---

## 2. Código Completo em Python: Analisador Estático de Intervalos

O script completo abaixo implementa o domínio `Interval` (tratando $\bot$, $\pm\infty$, `0 * inf` seguro, `join`, `meet`, `widen`, `narrow` e aritmética) e executa o laço `i = 0; while (i < 10) { i = i + 1; }` nos três regimes:

```python
import math

INF = math.inf

def safe_mul(x, y):
    return 0 if x == 0 or y == 0 else x * y

class Interval:
    def __init__(self, lo, hi):
        self.lo = lo
        self.hi = hi
        self.is_bot = (lo > hi)

    @staticmethod
    def bot():
        return Interval(1, 0)

    @staticmethod
    def top():
        return Interval(-INF, INF)

    def __eq__(self, other):
        if self.is_bot and other.is_bot:
            return True
        return (not self.is_bot and not other.is_bot and
                self.lo == other.lo and self.hi == other.hi)

    def __repr__(self):
        if self.is_bot:
            return "bot"
        lo_s = "-inf" if self.lo == -INF else str(int(self.lo))
        hi_s = "+inf" if self.hi == INF else str(int(self.hi))
        return f"[{lo_s}, {hi_s}]"

    def join(self, other):
        if self.is_bot: return other
        if other.is_bot: return self
        return Interval(min(self.lo, other.lo), max(self.hi, other.hi))

    def meet(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        return Interval(max(self.lo, other.lo), min(self.hi, other.hi))

    def widen(self, other):
        if self.is_bot: return other
        if other.is_bot: return self
        lo = -INF if other.lo < self.lo else self.lo
        hi = INF if other.hi > self.hi else self.hi
        return Interval(lo, hi)

    def narrow(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        lo = other.lo if self.lo == -INF else self.lo
        hi = other.hi if self.hi == INF else self.hi
        return Interval(lo, hi)

    def add(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        return Interval(self.lo + other.lo, self.hi + other.hi)

    def sub(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        return Interval(self.lo - other.hi, self.hi - other.lo)

    def mul(self, other):
        if self.is_bot or other.is_bot: return Interval.bot()
        pts = [safe_mul(a, b) for a in (self.lo, self.hi) for b in (other.lo, other.hi)]
        return Interval(min(pts), max(pts))

def loop_step(header, limit=10):
    entry = Interval(0, 0)
    body_in = header.meet(Interval(-INF, limit - 1))
    body_out = body_in.add(Interval(1, 1))
    return entry.join(body_out), body_in

def analyze_loop(limit=10, use_widen=True, use_narrow=True):
    h = Interval(0, 0)
    step = 0
    while True:
        step += 1
        cand, body = loop_step(h, limit)
        nxt = h.widen(cand) if use_widen else cand
        if nxt == h:
            break
        h = nxt
    out_exit = h.meet(Interval(limit, INF))
    print(f"Ascendente ({'widening' if use_widen else 'kleene'}): "
          f"cabecalho={h}, corpo={body}, saida={out_exit} ({step} passos)")
    if use_narrow:
        for _ in range(5):
            cand, body = loop_step(h, limit)
            nxt = h.narrow(cand)
            if nxt == h:
                break
            h = nxt
        _, body = loop_step(h, limit)
        out_exit = h.meet(Interval(limit, INF))
        print(f"Apos narrowing: cabecalho={h}, corpo={body}, saida={out_exit}")

if __name__ == "__main__":
    analyze_loop(10, use_widen=False, use_narrow=False)
    analyze_loop(10, use_widen=True, use_narrow=False)
    analyze_loop(10, use_widen=True, use_narrow=True)
```

Saída exata ao executar o script:
```text
Ascendente (kleene): cabecalho=[0, 10], corpo=[0, 9], saida=[10, 10] (11 passos)
Ascendente (widening): cabecalho=[0, +inf], corpo=[0, 9], saida=[10, +inf] (2 passos)
Ascendente (widening): cabecalho=[0, +inf], corpo=[0, 9], saida=[10, +inf] (2 passos)
Apos narrowing: cabecalho=[0, 10], corpo=[0, 9], saida=[10, 10]
```

---

## 3. Particionamento de Estados e *Incorrectness Logic* (Subaproximação)

### 3.1 Particionamento de Traços: Evitando *Joins* Prematuros

Considere uma variável `init` que marca se um *buffer* foi preenchido na 1.ª iteração:

```c
int init = 0, buf[10], acc = 0;
for (int k = 0; k < 10; k++) {
    if (init == 0) { buf[0] = 5; init = 1; }
    acc += buf[0];
}
```

Se juntarmos imediatamente `init = 0` (entrada) com `init = 1` (fim da 1.ª volta), teremos `init in [0, 1]` e `buf[0]` parecerá `UNINITIALIZED` em todas as voltas! Com **particionamento de traços** (ex.: `-eva-slevel` no Frama-C/Eva), o analisador separa a 1.ª iteração (`init == 0`, que inicializa `buf[0]`) das iterações seguintes (`init == 1`, onde `buf[0] == 5` já é garantido) [11, 43].

### 3.2 Sobreaproximação (Cousot) vs. Subaproximação (*Incorrectness Logic*)

Mesmo com *narrowing* e particionamento, analisadores por sobreaproximação ainda podem emitir falsos positivos em códigos comerciais gigantescos (levando à **fadiga de alarmes**: engenheiros ignoram ferramentas que dão 90% de alertas falsos) [1, 3]. Para resolver esse problema, Peter O'Hearn (2019+) formalizou a **Lógica de Incorreção (*Incorrectness Logic*)**, que inverte o sentido da aproximação [3]:

Considere o código:
```c
int *p = maybe_null(); // pode retornar NULL ou ponteiro valido
if (complex_hash(x) == 42) {
    // caminho complexo dificil de analisar estaticamente
}
*p = 10; // bug se p == NULL!
```
* **Analisador por Sobreaproximação (Cousot):** Precisa cobrir **todos** os caminhos ($\text{Real} \subseteq \gamma(a)$). Mesmo que `maybe_null()` só retornasse `NULL` dentro de uma condição impossível que o domínio não entendeu, o analisador mantém `NULL` no conjunto abstrato e reporta um possível falso alarme. Em contrapartida, se reportar **0 alarmes**, prova ausência total de *null dereference*.
* **Analisador por Subaproximação (*Incorrectness Logic* / Meta Pulse):** Mantém apenas conjuntos de estados **provadamente alcançáveis** ($\gamma(a) \subseteq \text{Real}$). Ao encontrar um ramo complexo (`complex_hash(x) == 42`) cujo efeito é caro demais, ele **pode descartar esse ramo com segurança** e focar apenas no caminho mais curto onde provou `p == NULL`! Se encontrar um bug ali, há uma entrada real garantida (**0 falsos positivos**); se não encontrar nenhum bug, não prova que o código é seguro (pode haver bugs nos ramos descartados) [3, 51].

| Dimensão | Sobreaproximação (Cousot & Cousot, 1977) | Subaproximação / *Incorrectness Logic* (O'Hearn, 2019+) |
| :--- | :--- | :--- |
| **Inclusão semântica** | $\text{Semântica Real} \subseteq \gamma(a)$ | $\gamma(a) \subseteq \text{Semântica Real}$ |
| **Objetivo** | Provar **ausência de bugs** (certificação) | Provar **presença de bugs reais** (CI/CD sem ruído) |
| **Falsos Negativos** | **Zero** (dentro das hipóteses — *sound*) | Possíveis (caminhos difíceis são podados) |
| **Falsos Positivos** | Possíveis (de *joins*, *widening*, caixas) | **Zero** (todo alerta possui trilha real reproduzível) |
| **Ferramentas típicas** | Astrée, Frama-C/Eva, NASA IKOS [4, 11, 41, 48] | Meta Infer (motor *Pulse*) [3, 51] |

---

## 4. Laboratório Prático (Semanas 21 e 22 — Entregável do Estágio 11)

1. **Estenda o Analisador Python:** Adicione à classe `Interval` da Seção 2 o método `div(self, other)` tratando os 3 casos de divisão com zero (Seção 1 do Módulo 03) e execute o analisador sobre `while (i < 100) { i = i + 1; }`, confirmando `widening` $\to$ `[0, +inf]` e `narrowing` $\to$ `[0, 100]` (saída `[100, 100]`).
2. **Teste de Limite Simbólico:** Adapte o código para simular `i = 0; while (i < n)` onde `n` entra como `[1, 100]`, observando por que um analisador puramente intervalar gera alarme em `a[i]` e exigindo Octógonos para fechar a prova [43].

---

## Referências

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[41]** CS615: Formal Specification and Verification of Programs — IIT Bombay ([Link](https://www.cse.iitb.ac.in/~supratik/courses/cs615/))
> * **[43]** The Compiler Science Behind Abstract Interpretation ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[51]** NYU, CIMS, CSCI-GA.3140-001, Spring 2019, Abstract Interpretation — Patrick Cousot ([Link](https://cs.nyu.edu/~pcousot/courses/spring19/CSCI-GA.3140-001/))

---

## Navegação

* **Anterior:** [03 — Espectro de Domínios Abstratos: Não-Relacionais e Relacionais](./03-abstract-domains-spectrum.md)
* **Acima:** [Índice do Estágio 11](./README.md)
* **Próximo Estágio:** [Estágio 12 — 01: Contexto Aeronáutico e Arquitetura do Frama-C/Eva →](../stage-12/01-frama-c-eva-architecture.md)
