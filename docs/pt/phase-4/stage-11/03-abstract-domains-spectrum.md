# 03 — Espectro de Domínios Abstratos: Não-Relacionais e Relacionais

[Índice do Estágio 11](./README.md) | [Anterior: 02 — Conexões de Galois e Teorema de Soundness](./02-galois-connections-and-soundness.md) | [Próximo: 04 — Widening, Narrowing, Particionamento e Subaproximação](./04-widening-narrowing-and-underapproximation.md)

---

No módulo anterior, vimos que qualquer domínio abstrato conectado via $(\alpha, \gamma)$ (ou apenas $\gamma$) com transformadores localmente *sound* garante ausência de falsos negativos. Mas surge uma pergunta prática imediata: **qual resumo abstrato devemos escolher?**

Se escolhermos um resumo muito simples (como Sinais), a análise roda em milissegundos, mas dispara centenas de **falsos alarmes**. Se escolhermos um resumo superdetalhado (como Poliedros Convexos), eliminamos quase todos os falsos alarmes, mas a análise pode consumir gigabytes e travar em funções com dezenas de variáveis [3, 43]. Este módulo percorre o espectro completo de domínios numéricos — começando do zero pela **aritmética intervalar** —, mostra exatamente onde os domínios não-relacionais falham e explica geometricamente no plano $(x, y)$ como **Zonas**, **Octógonos**, **Poliedros** e o **Produto Reduzido** resolvem essas falhas [3, 43].

---

## Conceitos Fundamentais e Terminologia

### 1. Domínios Não-Relacionais (Cada Variável em Sua Caixa)

* **Abstração Não-Relacional ($E : \text{Var} \to A_{\text{val}}$):**
  Armazena um valor abstrato **separado e independente** para cada variável do programa (como uma tabela `{"x": [0, 10], "y": [0, 10]}`) [3, 43]. Nunca guarda fórmulas ligando `x` a `y`. Como cada variável é atualizada isoladamente, as operações custam $O(n)$ (crescem linearmente com o número $n$ de variáveis).
* **Domínio de Sinais:**
  Reticulado finito de 8 elementos $\{\bot, <0, =0, >0, \le 0, \ge 0, \neq 0, \top\}$ [43].
* **Domínio de Intervalos (Cousot & Cousot, 1977):**
  Associa a cada variável um intervalo fechado $[l, u]$ com $l \in \mathbb{Z} \cup \{-\infty\}$ e $u \in \mathbb{Z} \cup \{+\infty\}$ ($l \le u$) [3, 43]. É a espinha dorsal de ferramentas industriais como o Frama-C/Eva para detetar acessos fora de limites e divisão por zero.
* **Domínio de Congruências (Granger):**
  Representa conjuntos de inteiros espaçados regularmente: $x \equiv a \pmod m$, com resto $a \in \mathbb{Z}$ e passo $m \in \mathbb{N}$ [43].
  * **Como ler em português:** $x \equiv a \pmod m$ lê-se *"$x$ é congruente a $a$ módulo $m$"*, ou seja, todos os valores possíveis são da forma $a + k \cdot m$ ($k \in \mathbb{Z}$).
  * **Exemplo numérico imediato:** $x \equiv 0 \pmod 4$ representa os múltiplos de 4: $\{\dots, -4, 0, 4, 8, 12, \dots\}$ (vital para provar que um ponteiro `int*` está alinhado em 4 bytes!). Caso especial: $m = 0$ significa constante exata ($x \equiv 5 \pmod 0 \iff x = 5$).

### 2. Domínios Relacionais (Guardando Vínculos Entre Variáveis)

* **Abstração Relacional:**
  Em vez de manter uma caixa isolada por variável, armazena **desigualdades conjuntas** relacionando duas ou mais variáveis ao mesmo tempo [3, 43].
* **Zonas / Matrizes de Diferenças (*Difference Bound Matrices* — DBMs):**
  Armazenam restrições da forma $x - y \le c$ (e também limites individuais $x \le c$, $-x \le c$ usando uma variável artificial $v_0 = 0$) [43]. Custo: $O(n^3)$ via algoritmo de caminhos mínimos (Floyd–Warshall).
* **Octógonos (Miné):**
  Estendem as Zonas para todas as combinações de sinais $\pm x \pm y \le c$ [3, 43]. No plano $(x, y)$, formam polígonos de até 8 lados (com inclinações $0^\circ, 90^\circ, +45^\circ, -45^\circ$). Custo: $O(n^3)$ (codificado como uma DBM de tamanho $2n \times 2n$).
* **Poliedros Convexos (Cousot & Halbwachs, 1978):**
  Armazenam conjunções de desigualdades lineares com **quaisquer coeficientes** inteiros/racionais: $\sum_{i=1}^n a_i x_i \le c$ (ex.: $2x + 3y - z \le 12$) [3, 43]. Capturam qualquer relação linear exata, porém custam tempo/memória exponencial no pior caso.

### 3. Composição Cooperativa

* **Produto Reduzido (*Reduced Product*, $A_1 \times_\rho A_2$):**
  Une dois domínios complementares (por exemplo, Intervalos e Congruências) com um **operador de redução $\rho$** que faz os dois domínios "conversarem" e apertarem os limites um do outro [43].

---

## 1. Domínio de Intervalos e Tabela Completa de Aritmética Intervalar

No reticulado de intervalos $\mathcal{I} = \{\bot\} \cup \{ [l, u] \mid l \in \mathbb{Z} \cup \{-\infty\},\; u \in \mathbb{Z} \cup \{+\infty\},\; l \le u \}$:

* **Ordem parcial:** $[l_1, u_1] \sqsubseteq^\sharp [l_2, u_2] \iff l_2 \le l_1 \land u_1 \le u_2$ (*"o intervalo $[l_1, u_1]$ cabe dentro de $[l_2, u_2]$"*). Ex.: $[2, 4] \sqsubseteq^\sharp [0, 10]$.
* **Supremo (*Join*, $\sqcup^\sharp$):** $[l_1, u_1] \sqcup^\sharp [l_2, u_2] = [\min(l_1, l_2),\; \max(u_1, u_2)]$.
  * *Como ler em português:* *"Pegue o menor dos pisos e o maior dos tetos."* Ex.: $[1, 3] \sqcup^\sharp [7, 9] = [1, 9]$.
* **Ínfimo (*Meet*, $\sqcap^\sharp$):** $[l_1, u_1] \sqcap^\sharp [l_2, u_2] = [\max(l_1, l_2),\; \min(u_1, u_2)]$ (retorna $\bot$ se $\max(l_1, l_2) > \min(u_1, u_2)$).
  * *Como ler em português:* *"Pegue a faixa onde os dois intervalos se sobrepõem."* Ex.: $[0, 10] \sqcap^\sharp [4, 20] = [4, 10]$.

### Tabela Completa de Aritmética Intervalar (Incluindo Divisão com Zero!)

Sejam $X = [a, b]$ e $Y = [c, d]$ intervalos inteiros não-vazios. Cada regra abaixo é projetada para satisfazer a condição de *soundness* ($F(\gamma(X), \gamma(Y)) \subseteq \gamma(X \text{ op}^\sharp Y)$):

| Operação | Fórmula Abstrata | Como ler em português | Exemplo Numérico |
| :--- | :--- | :--- | :--- |
| **Soma ($+^\sharp$)** | $[a + c,\; b + d]$ | Some mínimo com mínimo e máximo com máximo | $[1, 4] +^\sharp [-2, 5] = [-1, 9]$ |
| **Subtração ($-^\sharp$)** | $[a - d,\; b - c]$ | Menor diferença ocorre com $a$ mínimo e $d$ máximo; maior com $b$ máximo e $c$ mínimo! | $[1, 4] -^\sharp [2, 10] = [1-10,\; 4-2] = [-9, 2]$ |
| **Multiplicação ($\times^\sharp$)** | $[\min(P),\; \max(P)]$, onde $P = \{ac, ad, bc, bd\}$ | Multiplique os 4 pares de extremos (pois sinais negativos invertem a ordem!) e pegue o menor e o maior | $[-2, 3] \times^\sharp [-4, 5] = [\min(8, -10, -12, 15),\; \max(\dots)] = [-12, 15]$ |
| **Divisão ($/^\sharp$) com $0 \notin [c, d]$** | $[\min(Q),\; \max(Q)]$, onde $Q = \{\text{trunc}(a/c), \text{trunc}(a/d), \text{trunc}(b/c), \text{trunc}(b/d)\}$ | Como $0$ não está no divisor, divida os 4 pares de extremos (truncamento de C em direção a zero) | $[10, 20] /^\sharp [2, 5] = [10/5,\; 20/2] = [2, 10]$ |
| **Divisão ($/^\sharp$) com $[c, d] = [0, 0]$** | **Alarme garantido** (`Invalid`); fluxo normal seguinte = $\bot$ | Divisor é certamente zero: divisão por zero ocorre em toda execução! | $[10, 20] /^\sharp [0, 0] \implies \text{Alarme!} \to \bot$ |
| **Divisão ($/^\sharp$) com $0 \in [c, d]$ e $[c, d] \neq [0, 0]$** | **Emite alarme** de possível divisão por zero; no fluxo normal que sobrevive, divide separando $Y \setminus \{0\}$ em $[c, -1]$ e $[1, d]$ e faz $\sqcup^\sharp$! | O divisor *pode* ser zero (gera alarme), mas nas execuções que *não* abortam o divisor é $\le -1$ ou $\ge 1$ | Veja cálculo passo a passo abaixo! |

**Cálculo passo a passo da divisão com zero dentro do divisor:**
Suponha $[10, 20] /^\sharp [-2, 5]$ (em C com divisão inteira truncada):
1. Como $0 \in [-2, 5]$, o analisador **emite um alarme** (`Unknown: possible division by zero`).
2. Para continuar analisando o código *após* a divisão (assumindo que o programa não abortou), removemos o `0` do divisor: $[-2, 5] \setminus \{0\} = [-2, -1] \cup [1, 5]$.
3. Calculamos os dois subcasos isoladamente:
   * $[10, 20] /^\sharp [-2, -1] = [20 / (-1),\; 10 / (-2)] = [-20, -5]$
   * $[10, 20] /^\sharp [1, 5] = [10 / 5,\; 20 / 1] = [2, 20]$
4. Unimos os resultados sobreviventes com $\sqcup^\sharp$:
   $$[-20, -5] \sqcup^\sharp [2, 20] = [-20, 20]$$
*(Atenção ao erro clássico: se você não removesse `0` e tentasse dividir só pelos extremos $-2$ e $5$, obteria $[-10, 4]$ — deixando de fora $20 / 1 = 20$ e $20 / (-1) = -20$, o que seria **unsound**!)* Se o divisor tiver zero numa ponta, como $[0, 5]$, o subconjunto positivo é $[1, 5]$, dando $[2, 20]$; se for $[-2, 0]$, o subconjunto negativo é $[-2, -1]$, dando $[-20, -5]$.

---

## 2. O Ponto Cego dos Intervalos: Dois Exemplos Passo a Passo

Por guardarem cada variável numa caixa isolada, domínios não-relacionais perdem toda relação entre variáveis distintas [3, 43].

### Exemplo 1: Variáveis Iguais que Se Cancelam (`y = x; z = x - y;`)

```c
void f(int x) {
    // Assuma que sabemos apenas x in [0, 10]
    int y = x;
    int z = x - y;
    int r = 100 / (z + 1); // Concretamente, z == 0 e z + 1 == 1 (100% seguro!)
}
```

Executando linha a linha no **domínio de Intervalos**:
1. Entrada: $x \mapsto [0, 10]$.
2. `int y = x;`: O analisador copia o intervalo de `x` para `y`: $x \mapsto [0, 10],\; y \mapsto [0, 10]$. **Mas ele esquece que `y == x`!**
3. `int z = x - y;`: Aplicando subtração intervalar:
   $$z \mapsto [0, 10] -^\sharp [0, 10] = [0 - 10,\; 10 - 0] = [-10, 10]$$
4. `z + 1`: $[-10, 10] +^\sharp [1, 1] = [-9, 11]$.
5. `100 / (z + 1)`: Como **`0` está dentro de `[-9, 11]`**, o analisador dispara um **FALSO ALARME** de divisão por zero — embora matematicamente $z = x - x = 0$ sempre!

### Exemplo 2: Acesso a Array com Limite Simbólico (`if (i < n) a[i]`)

```c
void acessa(int *a, int n, int i) {
    // Sabemos apenas: a aponta para array de tamanho n,
    // n in [1, 100] e i in [0, 100].
    if (i < n) {
        a[i] = 42; // Seguro na realidade? Sim (0 <= i < n)!
    }
}
```

Executando dentro do ramo `if (i < n)` no **domínio de Intervalos**:
1. Antes do `if`: $n \mapsto [1, 100],\; i \mapsto [0, 100]$.
2. Ao filtrar pela guarda `i < n` (ou seja, $i \le n - 1$):
   * Qual o maior valor possível de `i` sabendo que $n \le 100$? $i \le 99 \implies i \mapsto [0, 99]$.
   * Qual o menor valor possível de `n` sabendo que $i \ge 0$? $n \ge 1 \implies n \mapsto [1, 100]$.
3. Logo, o estado intervalar dentro do `if` é:
   $$i \mapsto [0, 99], \qquad n \mapsto [1, 100]$$
4. Agora o analisador verifica a condição de segurança do acesso `a[i]`: precisa provar que $i < n$ para **todos** os pares $(i, n)$ na caixa $[0, 99] \times [1, 100]$. Mas o par $(i = 99, n = 1)$ está dentro dessa caixa retangular — e nele $99 < 1$ é **FALSO**! Portanto, o domínio de intervalos emite um **FALSO ALARME** de *out-of-bounds*!

---

## 3. Visão Geométrica no Plano $(x, y)$: Caixas, Zonas, Octógonos e Poliedros

Por que exatamente os Intervalos falharam nos dois exemplos acima? Desenhando as variáveis $(x, y)$ (ou $(i, n)$) no plano cartesiano 2D, a resposta fica visualmente imediata [3, 43]:

```text
Plano (i, n) para: 0 <= i < n <= 10  (triangulo real de estados validos)

  n ^
 10 | * * * * * * * * * *      Intervalos (Caixa [0,9] x [1,10]):
    | . * * * * * * * * *      Cobre TODO o retangulo (inclui o canto
    | . . * * * * * * * *      impossivel i=9, n=1 em baixo a direita!)
    | . . . * * * * * * *
    | . . . . * * * * * *      Zonas / Octogonos (i - n <= -1):
  1 | . . . . . . . . . *      Cortam o plano na diagonal 45 graus
    +---------------------> i  excluindo todos os pontos com i >= n!
      0 1 2 3 4 5 6 7 8 9
      (* = pontos reais onde i < n;  . = canto invalido incluido pela Caixa)
```

Cada família de domínios numéricos corresponde a um tipo de forma geométrica permitida para cercar os pontos reais [3, 43]:

```mermaid
flowchart TD
    Signs["Sinais: O(n) — Apenas eixos positivo/negativo"] -->|"Refina para faixas por eixo"| Intervals["Intervalos [l, u]: O(n) — Retangulos alinhados aos eixos (Caixas)"]
    Intervals -->|"Adiciona cortes +45 graus: x - y <= c"| Zones["Zonas / DBMs: O(n^3) — Poligonos com lados 0, 90 e +45 graus"]
    Zones -->|"Adiciona cortes -45 graus: x + y <= c e -x - y <= c"| Octagons["Octogonos: O(n^3) — Poligonos de ate 8 lados"]
    Octagons -->|"Adiciona inclinacoes arbitrarias sum(a_i * x_i) <= c"| Polyhedra["Poliedros Convexos: Exponencial — Qualquer poligono convexo"]
    Cong["Congruencias: x = a mod m"] -->|"Produto Reduzido"| Intervals
```

### Comparativo Técnico e Como Zonas/Octógonos/Poliedros Resolvem os Exemplos

| Domínio | Forma das Restrições | Complexidade | Como resolve `y = x` e `if (i < n)` | O que NÃO consegue expressar |
| :--- | :--- | :--- | :--- | :--- |
| **Intervalos** | $l \le x \le u$ | $O(n)$ | Falha em ambos (gera caixas retangulares) | Qualquer correlação entre duas variáveis |
| **Congruências** | $x \equiv a \pmod m$ | $O(n)$ | Não captura ordem ($<$); captura paridade/alinhamento | Desigualdades ou limites superior/inferior |
| **Zonas (DBMs)** | $x - y \le c$, $\pm x \le c$ | $O(n^3)$ | **Resolve ambos!** `y = x` vira $x - y \le 0 \land y - x \le 0$; `i < n` vira $i - n \le -1$ | Somas `x + y <= 10` (inclinação $-45^\circ$) |
| **Octógonos** | $\pm x \pm y \le c$ | $O(n^3)$ | **Resolve ambos** e ainda captura `i + j == n` ($i + j \le n$ não se `n` for 3.ª variável, mas para `i + j <= 10` sim!) | Coeficientes diferentes de $\pm 1$, como `y == 2 * x` |
| **Poliedros Convexos** | $\sum_i a_i x_i \le c$ | Exponencial | Resolve ambos **e** `y == 2 * x`, `2i + j <= 3n`, etc. | Restrições não-lineares como $x^2 + y^2 \le 1$ ou $x \cdot y \le 10$ |

**Como o Octógono (ou Zona) resolve `y = x; z = x - y` passo a passo [3, 43]:**
1. Antes: $0 \le x \le 10$.
2. `y = x`: O domínio grava $x - y \le 0$ e $y - x \le 0$.
3. `z = x - y`: Por substituição e fecho transitivo no grafo de diferenças ($z - x + y = 0$ combinando as desigualdades), deduz imediatamente $0 \le z \le 0$, ou seja, **$z = 0$ exato**! O falso alarme em `100 / (z + 1)` desaparece por completo!

**Como escalar Octógonos de $O(n^3)$ para milhares de variáveis?** Analisadores industriais (como Astrée e Frama-C/Eva) não criam uma única matriz gigante com todas as 5.000 variáveis do programa ($5000^3$ seria inviável). Eles usam **agrupamento em pacotes (*variable packing*)**: identificam pequenos grupos de variáveis que aparecem juntas nos mesmos laços/expressões (e.g., pacotes de 4 a 15 variáveis) e rodam o octógono isoladamente em cada pacote [11, 48].

---

## 4. Produto Reduzido (*Reduced Product*): Intervalos + Congruências

Considere um *buffer* de memória acessado apenas em índices ímpares dentro de `[0, 10]`:
* O domínio de **Intervalos** diz: $x \in [0, 10]$.
* O domínio de **Congruências** diz: $x \equiv 1 \pmod 2$ (isto é, $x$ é ímpar: $\{\dots, -1, 1, 3, 5, 7, 9, 11, \dots\}$).

Se os dois domínios ficarem isolados (sem redução mútua), imagine que o código testa `if (x <= 0)`:
* Intervalos faz $[0, 10] \sqcap^\sharp (-\infty, 0] = [0, 0]$.
* Congruências continua sabendo que $x$ é ímpar.
* Sem comunicação, nenhum dos dois descobre que o ramo é **impossível** (não existe número igual a `0` que seja ímpar!).

O **Produto Reduzido** $\mathcal{I} \times_\rho \mathcal{C}$ aplica o operador de redução $\rho$ [43]:

$$\rho\big([l, u],\; a \bmod m\big) = \big([l', u'],\; a \bmod m\big)$$

onde $l' = \min \{ k \ge l \mid k \equiv a \pmod m \}$ e $u' = \max \{ k \le u \mid k \equiv a \pmod m \}$ (se $l' > u'$, retorna $\bot$).
* **Como ler em português:** *"Encolha a ponta esquerda $l$ para cima até o primeiro número que respeita a congruência $a \bmod m$, e encolha a ponta direita $u$ para baixo até o último número que respeita $a \bmod m$. Se as pontas se cruzarem ($l' > u'$), o estado é vazio ($\bot$)."*
* **Exemplo numérico imediato:**
  * $\rho([0, 10],\; 1 \bmod 2) = ([1, 9],\; 1 \bmod 2)$ (0 e 10 são pares, logo foram cortados fora!).
  * Após `if (x <= 0)`: $\rho([0, 0],\; 1 \bmod 2)$ calcula $l' = 1$ (primeiro ímpar $\ge 0$) e $u' = -1$ (último ímpar $\le 0$). Como $1 > -1$, retorna **$\bot$** — provando que o ramo `if (x <= 0)` é código morto!

No **Frama-C/Eva**, o domínio base (`cvalue`) implementa nativamente exatamente essa cooperação entre intervalos e congruências (no tipo interno `ival`) para rastrear alinhamentos de ponteiros e deslocamentos em *structs* [11, 48].

---

## 5. Armadilhas Comuns e Erros de Engenharia

* **Implementar Divisão Intervalar Sem Cindir em Torno do Zero:** Tentar usar $[a/d, b/c]$ quando $0 \in [c, d]$ ou ignorar o caso $c = -1, d = 1$ gera intervalos menores do que os valores reais — um bug silencioso de *unsoundness*. Sempre verifique se $0 \in [c, d]$ e trate $[-c', -1]$ e $[1, d']$ separadamente antes de unir.
* **Ligar Poliedros Globalmente Sem *Packing*:** Ativar Poliedros Convexos num módulo C com 100 variáveis pode criar milhões de vértices/restrições e esgotar a RAM [3, 43]. Prefira `gauges` ou `octagon` com *packing*, reservando Poliedros para funções pequenas altamente críticas.
* **Esperar que Octógonos Resolvam `y == 2 * x`:** Octógonos só capturam coeficientes $\pm 1$ ($\pm x \pm y \le c$). Relações com escala (`y == 2 * x`) exigem **Poliedros**, o domínio **Gauges** (no Eva/IKOS para contadores de laço) ou verificação dedutiva **WP** [11, 41, 43].

---

## 6. Laboratório Prático (Semana 22 — Parte 1)

1. **Comparação Técnica Intervalos vs. Octógonos [43]:**
   Analise o trecho C abaixo e documente passo a passo por que Intervalos disparam falso alarme em `a[i]` (assumindo `n in [1, 1000]` simbólico) e como o Octógono sobre $\{i, n\}$ mantém $0 \le i$ e $i - n \le -1$ dentro do laço:
   ```c
   int busca_segura(int *a, int n, int target) {
       int i = 0;
       while (i < n) {
           if (a[i] == target) return i;
           i++;
       }
       return -1;
   }
   ```
2. **Operador de Redução em Python:** Implemente `reduce_interval_congruence(l, u, a, m)` tratando $m = 0$ (constante $x = a$), $l = -\infty$, $u = +\infty$ e retorno `None` ($\bot$) quando $l' > u'$. Teste com `([0, 10], 1, 2)` $\to$ `([1, 9], 1, 2)` e `([0, 0], 1, 2)` $\to$ `None`.

---

## Referências

> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[43]** The Compiler Science Behind Abstract Interpretation — e textos base *Static Program Analysis* (Møller & Schwartzbach) e *Principles of Abstract Interpretation* (P. Cousot) ([Link](https://systemscoder.substack.com/p/the-compiler-science-behind-abstract))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))

---

## Navegação

* **Anterior:** [02 — Conexões de Galois e Teorema de Soundness](./02-galois-connections-and-soundness.md)
* **Acima:** [Índice do Estágio 11](./README.md)
* **Próximo:** [04 — Widening, Narrowing, Particionamento e Subaproximação](./04-widening-narrowing-and-underapproximation.md)
