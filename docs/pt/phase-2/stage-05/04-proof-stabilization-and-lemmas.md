# 04 — Engenharia e Estabilização de Provas por Lemas

[Índice do Estágio](./README.md) | [Anterior: 03 — Dafny, Frama-C/WP (ACSL), Why3, KeY, Verus e Creusot](./03-dafny-and-systems-verifiers.md) | [Próximo Estágio: 06 — Provadores Interativos de Teoremas (ITP) →](../stage-06/README.md)

---

No início de um projeto em Dafny, Verus ou Frama-C/WP, funções pequenas de 20 linhas verificam em menos de 1 segundo. Mas quando o projeto cresce para 500 ou 2.000 linhas com 15 predicados recursivos e invariantes aninhados, surge o maior pesadelo da verificação *auto-active*: **provas matematicamente corretas começam a dar *timeout* no Z3** [26]!

Pior: se um colega de equipe rodar o mesmo código num laptop mais lento ou num servidor de CI diferente, a prova pode passar na sua máquina e falhar no CI (*proof brittleness*). Isso acontece porque todo predicado aberto e todo quantificador no arquivo entra na **mesma** Condição de Verificação (VC), poluindo o *E-graph* do solucionador SMT com milhares de instanciações irrelevantes [6, 26]. Este módulo sistematiza técnicas práticas para transformar provas frágeis em provas modulares e determinísticas.

---

## Conceitos Fundamentais e Terminologia

* **Explosão / Poluição de Contexto SMT:** Acúmulo de definições de funções abertas, axiomas e quantificadores não relacionados dentro da mesma VC. Quanto maior o contexto, mais termos o *E-matching* tenta casar em cascata, disparando o tempo de busca exponencialmente [6, 26].
* **Lema (`lemma`):** Função ou método puramente *ghost* com pré-condições (`requires`) e pós-condições (`ensures`) que demonstra uma propriedade matemática auxiliar de forma isolada. Quando o código principal chama o lema, o SMT enxerga **apenas** a conclusão compacta do `ensures` — ignorando todos os passos e quantificadores usados lá dentro [26, 33].
* ***Stepping Stones* (`assert` Intermediários):** Pequenas afirmações colocadas no meio de um método para quebrar um salto lógico grande em dois saltos pequenos, fornecendo exatamente os termos que o *E-graph* precisa para disparar o próximo passo.
* **Escopo Local `assert P by { ... }`:** Bloco em que dicas temporárias (`reveal`, chamadas de lemas, `assert`s auxiliares) ficam **presas dentro das chaves `{ ... }`**; apenas o fato provado `P` vaza para o restante do método [26].
* **Cálculo Equacional (`calc`):** Bloco estruturado do Dafny que encadeia igualdades/desigualdades passo a passo ($A == B == C$), justificando cada transição em escopo isolado [33].
* **Opacidade (`opaque` / `{:opaque}` e `reveal`):** Recurso de Dafny e Verus que fecha o corpo de um predicado ou função recursiva como uma "caixa preta" (símbolo não interpretado) para o SMT. A definição interna só é exposta onde você escrever explicitamente `reveal Nome();` [26].
* **Orçamento de Recursos (`rlimit` / `--resource-limit`):** Medida determinística de "passos computacionais" internos do Z3 (em vez de segundos de relógio!). Garante que uma prova passe ou falhe exatamente igual em qualquer CPU, tornando o CI reprodutível.
* **`-wp-split` (Frama-C):** Opção que quebra uma pós-condição grande formada por `A && B && C` em VCs separadas (`goal 1`, `goal 2`, `goal 3`), permitindo que Z3 resolva uma parte e Alt-Ergo resolva outra [35].

---

## 1. Fluxo de Diagnóstico: Bug Real vs. Falha de Automação

Quando o verificador falha ou estoura o tempo, **não** chute `assert`s aleatórios nem saia dobrando o `--verification-time-limit`. Siga a árvore de decisão abaixo [26]:

```mermaid
flowchart TD
    FAIL["Verificação Falhou ou Deu Timeout"] --> Q1{"O SMT reportou Timeout / rlimit?"}
    Q1 -->|"Sim"| POL["Poluição de Contexto / Matching Loop"]
    Q1 -->|"Não (Erro explícito em assert/ensures)"| Q2["Bisseção por assert intermediários"]
    Q2 -->|"assert falha mesmo com caso concreto"| BUG["Bug Real no Código ou Contrato Errado!"]
    Q2 -->|"Sub-passos passam, mas passo final falha"| GAP["Lacuna Indutiva ou Fato Oculto -> Extrair Lema"]
    POL --> FIX["Aplicar opaque/reveal + assert by + dividir função"]
    GAP --> FIX
```

### Bisseção Lógica por `assert` (Passo a Passo)
Suponha que um método tem pós-condição $A \land B \land C$ e falha no `ensures` sem deixar claro o porquê:
1. Antes do `return`, insira:
   ```dafny
   assert A;
   assert B;
   assert C;
   ```
2. Se `assert A` passa e `assert B` falha, o problema foi isolado em $B$.
3. Teste um caso concreto logo acima (ou cheque uma premissa intermediária com `assert`) para distinguir se $B$ é falso (bug no código!) ou se o SMT apenas perdeu a conexão lógica.
4. Se $A$, $B$ e $C$ passam separadamente ou demoram demais juntos, você tem poluição de contexto — hora de aplicar **lemas**, **`calc`** e **opacidade** [26].

---

## 2. Caso Prático Passo a Passo: Estabilizando Provas com Lemas, `calc` e `opaque`

Considere uma fila ordenada de prioridades onde precisamos provar que concatenar dois blocos ordenados `a` e `b` (com `a[|a|-1] <= b[0]`) mantém a ordenação e o invariante `ValidState`.

### Problema Original: Contexto Poluído
Se `ValidState`, `SortedSeq` e 3 outros predicados estiverem todos abertos no método principal `AppendBlock`, o Z3 expande todos os `forall` ao mesmo tempo em cada operação de fatiamento (`a + b`), podendo estourar o `rlimit` com milhões de instanciações espúrias!

### Passo 1 — Isolar o Raciocínio de Sequências num `lemma` Dedicado
Extraímos a prova de concatenação para `LemmaConcatSorted` [26, 33]:

```dafny
predicate SortedSeq(s: seq<int>)
{
  forall i, j :: 0 <= i < j < |s| ==> s[i] <= s[j]
}

// Lema isolado: o metodo chamador NAO enxerga o 'forall' interno nem os if/else!
lemma LemmaConcatSorted(a: seq<int>, b: seq<int>)
  requires SortedSeq(a) && SortedSeq(b)
  requires |a| == 0 || |b| == 0 || a[|a|-1] <= b[0]
  ensures SortedSeq(a + b)
{
  var c := a + b;
  forall i, j | 0 <= i < j < |c|
    ensures c[i] <= c[j]
  {
    if j < |a| {
      assert c[i] == a[i] && c[j] == a[j];
    } else if i >= |a| {
      assert c[i] == b[i - |a|] && c[j] == b[j - |a|];
    } else {
      // Passo explícito em cadeia conectando a[i] <= a[ultimo] <= b[0] <= b[j - |a|]
      calc <= {
        c[i];
        == a[i];
        <= a[|a|-1];
        <= b[0];
        <= b[j - |a|];
        == c[j];
      }
    }
  }
}
```
Note o uso do bloco **`calc <=`** acima: ele guia o SMT passo a passo na cadeia de desigualdades, evitando que o Z3 tente combinar todos os índices de `a` e `b` às cegas!

### Passo 2 — Esconder Predicados Pesados com `opaque` e Escopar com `assert ... by { ... }`
Marcamos `ValidState` como **`opaque`** (em versões antigas do Dafny: `{:opaque}`) e só revelamos sua definição dentro de um escopo local `by { ... }` [26]:

```dafny
opaque predicate ValidState(s: seq<int>, limit: int)
{
  |s| <= limit && SortedSeq(s) && (forall i :: 0 <= i < |s| ==> s[i] >= 0)
}

method AppendBlock(s: seq<int>, tail: seq<int>, limit: int) returns (res: seq<int>)
  requires ValidState(s, limit) && ValidState(tail, limit)
  requires |s| + |tail| <= limit
  requires |s| == 0 || |tail| == 0 || s[|s|-1] <= tail[0]
  ensures ValidState(res, limit)
{
  res := s + tail;
  // Tudo dentro de "by { ... }" morre ao fechar as chaves: o resto do metodo fica limpo!
  assert ValidState(res, limit) by {
    reveal ValidState();
    LemmaConcatSorted(s, tail);
  }
}
```

---

## 3. Estabilização no Frama-C / WP (C + ACSL) e Medição com `rlimit`

A mesma filosofia aplica-se ao **Frama-C/WP** usando **`lemma`** em ACSL e divisão de objetivos **`-wp-split`** [35]:

```c
/*@
  lemma sum_step:
    \forall integer n; n >= 0 ==> ((n + 1) * (n + 2)) / 2 == (n * (n + 1)) / 2 + (n + 1);
*/
```
```bash
# Dafny: limitar recurso deterministico e exportar consumo por VC em CSV
dafny verify --resource-limit 1000000 --log-format csv append_block.dfy

# Frama-C/WP: dividir conjuncoes grandes em sub-goals e rodar multiplos provadores
frama-c -wp -wp-split -wp-timeout 5 -wp-prover alt-ergo,z3,cvc5 modulo.c
```

Comparação típica de consumo de recursos antes vs. depois da refatoração modular [26]:
```text
# Antes (1 metodo monolitico com predicados abertos):
AppendAndValidate: TIMEOUT (resource count > 10,000,000)

# Depois (ValidState opaque + LemmaConcatSorted + calc + assert by):
LemmaConcatSorted: verified (resource count: 14,200)
AppendBlock:       verified (resource count:  9,850)
```
O custo cai em mais de **400x**, eliminando oscilações aleatórias no CI [26]!

---

## Armadilhas Comuns

1. **Aumentar o *timeout* global como solução padrão:** Passar `--verification-time-limit 120` apenas mascara um problema de contexto poluído; basta renomear uma variável para a prova ultrapassar 120 s também (*butterfly effect*) [6, 26].
2. **Esquecer um `assume` temporário dentro de `by { ... }`:** Durante a depuração por bisseção, alguns engenheiros usam `assume` para pular um trecho. Audite sempre o código buscando `assume` antes de fechar qualquer entrega!
3. **Funções monolíticas de 150 linhas:** Se uma função tem 4 ciclos em sequência, extraia cada fase para um método auxiliar com `requires`/`ensures` limpos.

---

## Roteiro de Laboratório (Semana 10 — Parte Final)

1. Pegue uma função verificada da Semana 9/10 (por exemplo, `BinarySearch`, partição ou mesclagem de sequências ordenadas) e **provoque deliberadamente** instabilidade ou lentidão aninhando 3–4 predicados abertos com quantificadores [26].
2. Aplique em sequência:
   * Bisseção por `assert` para identificar exatamente qual sub-objetivo consome mais orçamento;
   * Extração de um **lema auxiliar** (`lemma`) com bloco `calc` e `assert ... by { ... }` [26, 33];
   * Marcação de predicados pesados com `opaque` / `reveal` (ou `-wp-split` no Frama-C/WP) [26, 35].
3. Compare o `resource count` (via `--log-format csv`) antes e depois da refatoração e registre o ganho de estabilidade.

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
* **[33]** Book Review: Program Proofs - Formal Methods Europe ([Link](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/))
* **[35]** Introduction to C program proof with Frama-C and its WP plugin (Allan Blanchard) ([PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf))
