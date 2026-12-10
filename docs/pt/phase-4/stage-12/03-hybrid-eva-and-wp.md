# 03 — Sinergia Híbrida: Eva + WP para Alarmes Residuais

[Índice do Estágio 12](./README.md) | [Anterior: 02 — Fluxo CLI, Stubs ACSL, Plugin RTE e Afinação do Eva](./02-eva-cli-rte-and-tuning.md) | [Próximo: 04 — Análise em Grande Escala: Meta Infer, CodeContracts e NASA IKOS](./04-industrial-analyzers-infer-ikos.md)

---

No módulo anterior, eliminamos falsos alarmes no Frama-C/Eva afinando `-eva-slevel`, `-eva-partition-history` e os domínios relacionais `equality`, `gauges` e `octagon`. Porém, mesmo após a melhor afinação possível, alguns alarmes permanecem como **`Unknown`** [11, 50].

Isso ocorre porque domínios numéricos automáticos têm uma fronteira expressiva clara: eles não enxergam **relações não-lineares** (como $x \cdot (10 - x) \le 25$ ou $x^2 + y^2$) nem **quantificadores universais sobre elementos de *arrays*** ($\forall k.\; 0 \le k < n \implies a[k] \ge 0$). Por outro lado, usar apenas verificação dedutiva (**WP**) num projeto C de 100 mil linhas exigiria escrever `loop invariant` e `assigns` manualmente em centenas de laços! A solução industrial do Frama-C é combinar os dois mundos: deixar o **Eva** limpar automaticamente ~95–99% dos RTEs e acionar o **WP** apenas sobre os **alarmes residuais** e contratos funcionais — garantindo estritamente **ausência de circularidade** nas provas [11, 50].

---

## Conceitos Fundamentais e Terminologia

### 1. Fronteira entre Interpretação Abstrata e Prova Dedutiva

* **Alarme Residual:**
  Uma asserção RTE ou ACSL que continua com estado `Unknown` após a afinação do Eva porque a razão pela qual ela é verdadeira exige álgebra não-linear, quantificadores ou raciocínio simbólico fora do alcance de intervalos/octógonos [11, 50].
* **Plugin WP (*Weakest Precondition*):**
  O motor de verificação dedutiva *auto-active* do Frama-C (estudado na Fase 2, Estágio 5) [5, 11, 35, 50]. Diferente do Eva (que propaga conjuntos numéricos para a frente sem precisar de invariantes de laço escritos pelo humano), o WP traduz a função C e os seus contratos ACSL para fórmulas em Lógica de Primeira Ordem (via plataforma **Why3**) e pergunta a solucionadores SMT (**Alt-Ergo**, **Z3**, **cvc5**) se a negação da propriedade é insatisfatível.
* **Consolidação de Propriedades (*Property Status Consolidation*):**
  Sistema central do núcleo do Frama-C que combina os vereditos de múltiplos *plugins* numa única tabela [50]. Se o Eva provou 48 asserções RTE como `Valid` e deixou 2 como `Unknown`, e o WP provar exatamente essas 2 como `Valid`, o relatório consolidado final marca **50/50 `Valid`**!
* **Dependência Circular (*Circular Dependency*):**
  Falha lógica grave onde a prova de uma propriedade $P_1$ (por um *plugin* A) assume como verdadeira uma propriedade $P_2$, enquanto a prova de $P_2$ (por um *plugin* B) assume $P_1$. Como "A prova B e B prova A" permite provar qualquer mentira ($P \implies P$ é tautologia!), o núcleo do Frama-C mantém um grafo dirigido de dependências e rejeita/sinaliza ciclos não-fundados (*unfounded cycles*) [50].

---

## 1. Por que Nem o Eva Nem o WP Sozinhos Bastam?

| Critério | Apenas Frama-C/Eva (Interpretação Abstrata) | Apenas Frama-C/WP (Dedutivo / SMT) | Sinergia Híbrida (Eva $\rightarrow$ WP) |
| :--- | :--- | :--- | :--- |
| **Esforço de anotação humana** | Mínimo (apenas *stubs* externos) | Alto (`requires`, `ensures`, `assigns`, `loop invariant` em **toda** função e laço) | Focado **apenas** nas funções com alarmes residuais ou contratos funcionais |
| **Código legado C (*casts*, globais, bytes)** | Excelente via `cvalue` (memória em bits) e propagação interprocedural | Sofre com *aliasing* global, `union` e *casts* entre tipos de ponteiros | O Eva verifica o código de baixo nível; o WP foca nas funções algorítmicas limpas |
| **Aritmética não-linear / Quantificadores** | Fraco (tende a `Unknown` em `x * y` ou `\forall k`) | Forte (SMTs decidem/provam álgebra polinomial e *arrays* quantificados) | O WP fecha os ~1–5% de obrigações complexas que escapam ao Eva [11, 50] |
| **Escalabilidade em 100k linhas** | Alta (automático com `slevel` e pacotes) | Baixa sem equipe dedicada de prova | **Ótima:** ~95–99% automático no Eva + prova pontual no WP |

---

## 2. Exemplo Trabalhado Passo a Passo: Alarme Residual Não-Linear + Descarga no WP

Para enxergar exatamente onde o Eva trava e como o WP assume sem circularidade, considere a função C abaixo (`src/hybrid_demo.c`): uma tabela de busca `LUT[26]` cujo índice é calculado pela expressão quadrática `x * (10 - x)` para `x` inteiro em `[0, 10]`.

Matematicamente, sobre $[0, 10]$, a parábola $f(x) = x(10 - x) = 10x - x^2$ atinge seu valor mínimo $0$ nas pontas ($x=0$ ou $x=10$) e seu **valor máximo $25$** exatamente no meio ($x = 5 \implies 5 \times 5 = 25$). Logo, `lut[idx]` com `int lut[26]` é **100% seguro**!

```c
// src/hybrid_demo.c
#include <stdint.h>

static int LUT[26];

/*@
  assigns LUT[0..25];
  ensures \forall integer k; 0 <= k < 26 ==> 0 <= LUT[k] <= 1000;
*/
void init_lut(void) {
    for (int k = 0; k < 26; k++) {
        LUT[k] = k * 40;
    }
}

/*@
  requires 0 <= x <= 10;
  assigns \nothing;
  ensures 0 <= \result <= 1000;
*/
int lookup_parabola(int x) {
    int y = 10 - x;

    // 1. Testemunha que o Eva prova facilmente (opcional para ilustrar Eva -> WP):
    /*@ assert eva_x_range: 0 <= x <= 10; */

    // 2. Expressao nao-linear (produto de duas variaveis correlacionadas):
    int idx = x * y;

    // 3. O acesso seguro que depende da nao-linearidade (x * (10 - x) <= 25):
    return LUT[idx];
}

int main(void) {
    init_lut();
    int total = 0;
    for (int s = 0; s <= 10; s++) {
        total += lookup_parabola(s);
    }
    return total;
}
```

### Passo 1: Executando RTE + Eva (`-eva-domains octagon`)

```bash
frama-c src/hybrid_demo.c -rte \
  -then -eva -eva-slevel 16 -eva-domains equality,octagon \
  -save out/after_eva.sav
```

**O que o Eva consegue e o que NÃO consegue provar?**
1. Em `init_lut()`, com `-eva-slevel 16` ou `octagon` (se `slevel >= 26`, desenrola tudo), o Eva prova todos os acessos `LUT[k]` e *overflows* como **`Valid`**. Porém, ele **não** prova a pós-condição quantificada `ensures \forall integer k; 0 <= k < 26 ==> ...` (que fica `Unknown` no Eva!).
2. Em `lookup_parabola(int x)` (ou se `x` vier de fora sem desenrolamento completo por ponto):
   * O Eva prova `eva_x_range: 0 <= x <= 10` como **`Valid`**, calcula `y in [0, 10]` e o Octógono sabe perfeitamente que `x + y == 10`!
   * Porém, ao multiplicar duas variáveis `idx = x * y`, **nem Intervalos nem Octógonos conhecem a desigualdade quadrática** $x(10-x) \le 25$! A multiplicação intervalar retorna $[0, 10] \times^\sharp [0, 10] = [0, 100]$!
   * Consequentemente, na asserção injetada pelo RTE `/*@ assert rte: index_bound: idx < 26; */`, o Eva vê `idx in [0, 100]` e emite o **alarme residual `Unknown`**!

### Passo 2: Descarregando o Alarme Residual e Pós-Condições no WP

Sem reescrever `main` para o WP, carregamos `out/after_eva.sav` e acionamos o `-wp` especificamente nas funções desejadas [11, 50]:

```bash
frama-c -load out/after_eva.sav \
  -wp \
  -wp-fct init_lut,lookup_parabola \
  -wp-prover alt-ergo,z3,cvc5 \
  -wp-timeout 10 \
  -save out/after_eva_wp.sav \
  -then -report
```

**Como o WP resolve em milissegundos?**
* Para `lookup_parabola`, o WP gera a obrigação de prova SMT:
  $$(0 \le x \le 10 \land y = 10 - x \land idx = x \cdot y) \implies 0 \le idx < 26$$
  Os provadores SMT (**Alt-Ergo** / **Z3**) verificam facilmente que o máximo de $x(10-x)$ sobre os inteiros $[0, 10]$ é $25 < 26$, marcando `index_bound: idx < 26` como **`Valid`**!
* Para `init_lut` (com `loop invariant 0 <= k <= 26; loop invariant \forall integer j; 0 <= j < k ==> LUT[j] == j * 40; loop assigns k, LUT[0..25];`), o WP prova a pós-condição quantificada `\forall integer k` e passa essa garantia de volta à chamada em `lookup_parabola`, fechando também `ensures 0 <= \result <= 1000` como **`Valid`**!
* Ao final, **`-report`** consolida os resultados de **ambos os *plugins*** (`main` verificado pelo Eva + `init_lut`/`lookup_parabola` fechados pelo WP) mostrando **100% `Valid`**!

### Passo 3: Entendendo as Obrigações de Prova (VCs) Geradas pelo WP no Exemplo

Para quem nunca abriu os bastidores do WP [35, 50], o *plugin* traduz `init_lut` (após adicionar o `loop invariant` e `loop assigns`) em **três obrigações de prova independentes** despachadas ao Alt-Ergo / Z3:
1. **Inicialização do laço (`k = 0`):** $(k = 0) \implies (0 \le k \le 26 \land \forall j.\; 0 \le j < 0 \implies \dots)$ — trivialmente verdadeira por vacuidade!
2. **Preservação indutiva (`k -> k + 1`):** Assumindo $0 \le k < 26$ e que `LUT[0..k-1]` já guarda `j * 40`, ao escrever `LUT[k] = k * 40`, para todo $j < k + 1$, ou $j < k$ (vale pelo invariante anterior, pois `LUT[j]` não mudou!) ou $j = k$ (vale pela atribuição!).
3. **Saída do laço (`k >= 26`):** $(0 \le k \le 26 \land k \ge 26) \implies k = 26$, portanto o invariante universal vira exatamente a pós-condição `ensures \forall integer k; 0 <= k < 26 ==> 0 <= LUT[k] <= 1000`!

Enquanto isso, todos os laços simples e chamadas em `main` continuam sendo verificados **sem nenhuma linha de anotação** pelo Eva!

---

## 3. Passagem de Testemunhos Eva $\to$ WP Sem Circularidade

Um padrão avançado poderoso descrito na literatura do Frama-C [50] é usar o **Eva para ajudar o WP** sem introduzir dependências circulares.

Suponha que uma função `process(int i)` receba um valor calculado por um módulo complexo de *hardware* (onde o WP não consegue entrar), mas o **Eva** rastreou o fluxo global desde `main` e sabe que naquele ponto sempre vale `0 <= x <= 100`.
1. Escrevemos no ponto intermediário: `/*@ assert eva_bound: 0 <= x <= 100; */`.
2. **Passo 1 (Eva):** O Eva prova `eva_bound` como **`Valid`** usando apenas o código anterior (sem depender de nada provado pelo WP!).
3. **Passo 2 (WP):** Ao analisar a segunda metade da função, o WP vê que `eva_bound` já tem status `Valid` pelo Eva e pode usá-la como **hipótese** para descarregar uma fórmula não-linear seguinte!

```mermaid
flowchart LR
    Code["Codigo + Stubs + Assert eva_bound"] -->|"Passo 1: -eva"| Eva["Eva prova: eva_bound = Valid (sem depender do WP)"]
    Eva -->|"Aresta aciclica (Eva -> WP)"| WP["WP usa eva_bound como hipotese para provar index_bound e ensures = Valid"]
    WP -->|"Passo 3: -report"| Report["Grafo Aciclico (DAG): 100% Valid sem Circularidade"]
```

**Exemplo explícito de circularidade proibida (o que NÃO fazer):**
Imagine duas propriedades $P_A$ e $P_B$:
* No contrato de `helper()`, escrevemos `ensures P_B: \result <= 10;`.
* O **Eva** confia nesse `ensures P_B` para provar uma asserção `assert P_A` no chamador.
* Mas ao tentar provar `helper()` no **WP**, colocamos uma `requires P_A;` que só foi aceita no chamador porque o Eva usou `P_B`!
Temos o ciclo $P_B \xrightarrow{\text{Eva}} P_A \xrightarrow{\text{WP}} P_B$: **nenhum dos dois provou a base sem assumir o outro**! O núcleo do Frama-C rastreia o grafo dirigido de dependências e marca ciclos assim como não-consolidados (*unfounded cycles*), impedindo uma falsa prova de `Valid` [50]. A regra de ouro é manter o fluxo estritamente em sentido único: **Eva prova fatos numéricos/memória de baixo nível $\rightarrow$ WP consome esses fatos como hipóteses para fechar propriedades não-lineares/funcionais**.

---

## 4. Opções Essenciais de CLI na Sinergia Eva + WP

* **`-wp-fct fn1,fn2`:** Restringe a execução do WP apenas às funções que tiveram alarmes residuais ou contratos funcionais, poupando minutos de chamadas SMT em funções já limpas pelo Eva [11, 50].
* **`-wp-prop="<tag>"`:** Filtra exatamente quais obrigações o WP deve atacar (por exemplo, `-wp-prop="rte"` para focar apenas nos alarmes injetados pelo RTE, ou `-wp-prop="-@valid"` para ignorar o que já está `Valid`).
* **`-wp-model Typed+var` / `-wp-rte`:** Define o modelo de memória do WP (padrão `Typed`); evite misturar `-wp-rte` com `-rte` já rodado anteriormente para não duplicar asserções idênticas.
* **`-then -report`:** Imprime a consolidação final por função e global, separando exatamente quantas propriedades foram provadas pelo Eva, quantas pelo WP e se restou alguma `Unknown` ou `Valid under hypotheses` [50].

### Exemplo de Saída Consolidada (`-report`)

Após executar o Passo 1 (Eva) seguido do Passo 2 (WP) em `src/hybrid_demo.c`, o relatório consolidado apresenta um resumo auditável semelhante a:

```text
[report] Computing properties status...
--------------------------------------------------------------------------------
--- Properties of Function 'init_lut'
--------------------------------------------------------------------------------
[  Valid  ] Post-condition (file src/hybrid_demo.c, line 8)
            by Wp.typed.
[  Valid  ] Assigns (file src/hybrid_demo.c, line 7)
            by Wp.typed.
[  Valid  ] Assertion 'rte,signed_overflow' (line 12)
            by Eva.
--------------------------------------------------------------------------------
--- Properties of Function 'lookup_parabola'
--------------------------------------------------------------------------------
[  Valid  ] Assertion 'eva_x_range' (line 23)
            by Eva.
[  Valid  ] Assertion 'rte,index_bound' (line 29)
            by Wp.typed.
[  Valid  ] Post-condition (file src/hybrid_demo.c, line 18)
            by Wp.typed.
--------------------------------------------------------------------------------
[report] Summary: 6 proved (Eva: 2, Wp.typed: 4), 0 unknown, 0 invalid.
```

Observe como a responsabilidade fica claramente rastreada por propriedade: o **Eva** prova as obrigações numéricas e de acesso direto (`by Eva`), enquanto o **WP** fecha exatamente os alarmes não-lineares e quantificados (`by Wp.typed`), resultando em `0 unknown` e `0 invalid` sem redundância [50].

---

## 4. Armadilhas Comuns e Erros de Engenharia

* **Esquecer `assigns` e `loop assigns` ao Invocar o WP:** O Eva infere internamente o que cada função e laço modifica quando vê o código-fonte. Já o **WP** é estritamente modular: se faltar `loop assigns` num laço dentro de `-wp-fct` ou `assigns` numa função chamada, o WP assume que a memória inteira foi corrompida e falha todas as provas [35, 50]!
* **Conflito de Modelo de Memória (`cvalue` vs. `Typed`):** O Eva (`cvalue`) modela memória em bytes/bits brutos, aceitando `memcpy` e *casts* de `uint8_t*` sobre `struct`. O WP usa por padrão o modelo `Typed`, que assume tipagem estrita sem *type punning* arbitrário [11, 48, 50]. Isole *drivers*/serializações no escopo exclusivo do **Eva**, e funções matemáticas/algorítmicas tipadas no escopo do **WP**!
* **Ler `-report` Sem Conferir `Valid under hypotheses`:** Sempre verifique se há propriedades marcadas como `Valid under hypotheses` (ex.: dependentes de `requires` não provadas em `main` ou `loop assigns` ausentes). Uma cadeia híbrida só está fechada quando todas as raízes do relatório estão consolidadas [50].

---

## 5. Laboratório Prático (Semana 24 — Parte 1)

1. **Reprodução do Alarme Residual Não-Linear:** Compile `src/hybrid_demo.c` no Frama-C com `-rte -then -eva -eva-slevel 16 -eva-domains equality,octagon` e confirme que `index_bound: idx < 26` recebe status `Unknown` no Eva (mesmo com Octógonos!).
2. **Descarga no WP e Auditoria do `-report`:** Adicione as anotações de laço em `init_lut`, rode `-load out/after_eva.sav -wp -wp-fct init_lut,lookup_parabola -wp-prover alt-ergo,z3 -then -report` e confirme a transição para 100% `Valid` sem avisos de dependência circular [11, 50].
3. **Filtro Seletivo por Tag:** Teste `-wp-prop="rte"` ou `-wp-prop="-@valid"` para mandar ao WP **somente** as asserções ainda não resolvidas pelo Eva, medindo a redução no número de obrigações enviadas ao SMT.

---

## Referências

> * **[5]** hohieuai/awesome-formal-verification — GitHub ([Link](https://github.com/hohieuai/awesome-formal-verification))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[35]** Introduction to C program proof with Frama-C and its WP plugin — Allan Blanchard ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))

---

## Navegação

* **Anterior:** [02 — Fluxo CLI, Stubs ACSL, Plugin RTE e Afinação do Eva](./02-eva-cli-rte-and-tuning.md)
* **Acima:** [Índice do Estágio 12](./README.md)
* **Próximo:** [04 — Análise em Grande Escala: Meta Infer, CodeContracts e NASA IKOS](./04-industrial-analyzers-infer-ikos.md)
