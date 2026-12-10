# 01 — Contexto Aeronáutico e Arquitetura do Frama-C/Eva

[Índice do Estágio 12](./README.md) | [Anterior: Estágio 11 — 04: Widening, Narrowing e Subaproximação ←](../stage-11/04-widening-narrowing-and-underapproximation.md) | [Próximo: 02 — Fluxo CLI, Stubs ACSL, Plugin RTE e Afinação do Eva](./02-eva-cli-rte-and-tuning.md)

---

No Estágio 11, analisamos pequenos programas sobre inteiros matemáticos ideais $\mathbb{Z}$. Mas quando um engenheiro verifica código C embarcado real — como o *software* de controlo de voo primário da aviação civil ou firmware aeroespacial —, o analisador enfrenta um mundo muito mais hostil [4, 11, 48]: variáveis têm largura fixa (8, 16, 32 ou 64 bits), ponteiros apontam para endereços numéricos e deslocamentos em bytes, `struct` e `union` compartilham os mesmos bits na RAM, e certas operações disparam **Comportamento Indefinido (*Undefined Behavior*)** no padrão ISO C (permitindo que o compilador gere código imprevisível).

Este módulo explica do zero como a teoria da Interpretação Abstrata se adapta à **ABI (*Application Binary Interface*)** real da linguagem C, contextualiza a história industrial da **Airbus (A380)** e do **Astrée** (explicitando a lacuna documental dessa ferramenta proprietária), e disseca a arquitetura interna do motor aberto **Frama-C/Eva** [4, 11, 47, 48, 49].

---

## Conceitos Fundamentais e Terminologia

### 1. Semântica Real de C, ABI e Segurança de Execução

* **ABI C (*Application Binary Interface*) e `-machdep`:**
  Conjunto de regras binárias do processador e compilador alvo que determinam quantos bytes ocupa um `int` (4 bytes em x86_64/ARM32, mas 2 bytes em microcontroladores AVR de 16 bits), o tamanho de um ponteiro (4 ou 8 bytes), o alinhamento exigido em memória e a ordenação de bytes (*little-endian* vs. *big-endian*). Como um analisador C *sound* precisa modelar *overflows* e deslocamentos de ponteiros exatos, o Frama-C exige saber a máquina alvo via `-machdep` [11, 48].
* **Erro em Tempo de Execução (*Runtime Error* — RTE / *Undefined Behavior*):**
  Operação ilegal segundo o padrão ISO C cuja ocorrência invalida qualquer garantia sobre o restante da execução do programa [11, 48]. Os 5 principais RTEs verificados em análise estática são:
  1. **Divisão por zero:** `a / b` ou `a % b` com `b == 0`.
  2. **Overflow de inteiro com sinal (*signed overflow*):** por exemplo, somar `1` a `INT_MAX` (`2147483647` em 32 bits) em `int` com sinal (diferente de `unsigned int`, que faz *wraparound* modular bem definido!).
  3. **Deslocamento de bits inválido (*invalid bit-shift*):** `x << k` onde `k < 0` ou `k >= largura_em_bits(x)`.
  4. **Desreferenciação de ponteiro inválido:** ler ou escrever `*p` quando `p == NULL`, aponta para memória já libertada ou fora de um bloco alocado.
  5. **Acesso fora dos limites de *array* (*out-of-bounds*):** ler `buf[i]` com `i < 0` ou `i >= N`.
* **Astrée (Contexto Histórico e Lacuna Documental Explícita):**
  Analisador estático comercial criado na École Normale Supérieure (Cousot, Blanchet, Feret, Mauborgne, Miné, Rival) e célebre por provar **ausência total de RTE** no código C de controlo de voo primário da família **Airbus A380** [4].
  *(Calibração documental explícita: as fontes consultadas para este currículo documentam os fundamentos matemáticos do Astrée e seu impacto aeronáutico, mas não contêm manuais operacionais nem flags CLI dessa ferramenta proprietária [4, 11]. Por isso, toda a prática laboratorial deste estágio utiliza o equivalente aberto com a mesma base matemática: o **Frama-C/Eva** [11, 48]).*

### 2. Arquitetura do Frama-C e do Motor Eva

* **Frama-C (*Framework for Modular Analysis of C programs*):**
  Plataforma aberta em OCaml desenvolvida pelo CEA List. Em vez de um analisador monolítico, ela funciona como um núcleo central que traduz o código C para uma representação normalizada chamada **CIL (*C Intermediate Language*)**, anexa contratos em **ACSL (*ANSI/ISO C Specification Language*)** e coordena múltiplos *plugins* especializados (**RTE**, **Eva**, **WP**) por meio de uma tabela compartilhada de propriedades (*Property Status Consolidation*) [11, 48, 50].
* **Eva (*Evolved Value Analysis*):**
  O *plugin* principal de interpretação abstrata do Frama-C [11, 47, 48, 49]. Executa uma análise de fluxo de dados para a frente (**forward dataflow**) *sound*, propagando conjuntos abstratos de valores e endereços do ponto de entrada (`main` ou `-main <fn>`) até todas as instruções alcançáveis.
* **Análise Sensível ao Contexto (*Context-Sensitive*):**
  Ao analisar uma função `f(x)` chamada em dois lugares distintos — uma vez com `x = 4` e outra com `x = 0` —, o Eva **não** mistura `4` e `0` num único estado global antes de analisar `f`. Ele analisa `f` separadamente para cada contexto de chamada (com *memoization* para reutilizar resultados se o mesmo contexto se repetir) [11, 47].
* **Análise Sensível ao Caminho (*Path-Sensitive*):**
  Em desvios `if/else` ou laços, o Eva pode manter vários estados abstratos separados em lista (em vez de fundi-los imediatamente com $\sqcup^\sharp$) até atingir o limite configurado por `-eva-slevel` [11, 49].
* **Poda Automática de Ramos Mortos (*Dead Code Pruning*):**
  Se uma guarda condicional `if (cond)` produz $\bot$ após o *meet* $\sqcap^\sharp$, o Eva conclui que aquele ramo nunca é atingido naquele contexto e interrompe a análise dentro dele, evitando falsos alarmes em código inalcançável [11, 48].

---

## 1. Da Aviação Crítica (Airbus A380) ao Frama-C/Eva

Por que a indústria aeronáutica adotou a interpretação abstrata antes de praticamente qualquer outro setor? Nos computadores de controlo de voo da **Airbus (A380)**, o código C embarcado — centenas de milhares de linhas geradas a partir de diagramas de controlo síncrono (SCADE/Lustre) ou escritas sob regras estritas — possui características favoráveis à verificação estática [4, 48]:
* **Zero alocação dinâmica em voo:** não há `malloc`/`free` após a inicialização (toda a memória é estática e conhecida em tempo de compilação).
* **Zero recursão arbitrária:** a profundidade máxima da pilha de chamadas é fixa.
* **Laços limitados e filtros digitais periódicos:** o programa executa um grande laço de controlo de amostragem que lê sensores, aplica filtros lineares/saturações e envia comandos aos atuadores.

Testes dinâmicos cobrem apenas uma gota no oceano das combinações possíveis de leituras de sensores ao longo de milhares de ciclos de voo. O **Astrée** combinou Intervalos, Octógonos, domínios especializados de filtros digitais lineares, relógios e particionamento de traços para provar a **ausência completa de RTE** em centenas de milhares de linhas de C aeronáutico (como no **Airbus A380**) em poucas horas de CPU, reduzindo centenas de potenciais alarmes a zero [4].

A tabela abaixo resume o paralelo entre o predecessor histórico **Astrée** e o **Frama-C/Eva** utilizado na prática aberta deste currículo [4, 11, 48]:

| Dimensão | Astrée *(Referência Histórica / Proprietário)* | Frama-C/Eva *(Prática Aberta do Currículo)* |
| :--- | :--- | :--- |
| **Aplicação emblemática** | Controlo primário de voo Airbus A340 / A380 [4] | *Software* espacial, embarcado e sistemas críticos C [11, 48] |
| **Motor matemático** | Interpretação Abstrata *sound* (Cousot, Blanchet, Miné, Rival) | Interpretação Abstrata *sound* (`cvalue`, `ival`, `octagon`, `gauges`) |
| **Domínios especializados** | Filtros digitais IIR/FIR, relógios, aritmética de ponto flutuante e octógonos | Intervalos+congruências (`ival`), `equality`, `gauges`, `octagon`, `symbolic-locations` |
| **Integração dedutiva** | Ferramenta focada puramente em interpretação abstrata | Integração nativa com **RTE** e provador SMT **WP** na mesma AST CIL [50] |
| **Documentação operacional** | Proprietária (sem manuais/flags nas fontes consultadas) [4] | Aberta, com CLI e GUI reprodutíveis (`frama-c`, `ivette`) [11, 49] |

O **Frama-C/Eva** traz essa mesma engenharia para o ecossistema aberto, validada inclusive em estudos documentados de *software* espacial [11, 48]:

```mermaid
flowchart TD
    Src["Codigo C Real + Headers + Contratos ACSL"] --> Kernel["Nucleo Frama-C: Normalizacao CIL + Tabela de Propriedades"]
    Kernel --> RTE["Plugin RTE: Injeta asserts explicitos de Undefined Behavior"]
    RTE --> Eva["Motor Eva: Analise Forward Sensivel a Contexto e Caminho"]
    Eva --> Dom1["Dominio Base cvalue: Enderecos (base, offset) + ival"]
    Eva --> Dom2["Dominios Opcionais: equality, gauges, octagon, symbolic-locations"]
    Eva -->|"Meet com guarda = bot"| Prune["Poda Automatica de Codigo Morto"]
    Eva -->|"Consolidacao de Propriedades"| Status{"Valid / Unknown / Invalid"}
    Status -->|"Unknown restante"| WP["Plugin Dedutivo WP (Alt-Ergo / Z3 / cvc5)"]
```

---

## 2. Anatomia Interna do Motor Eva

### 2.1 Modelo de Memória (`cvalue`), ABI C e Valores Escalares (`ival`)

Antes de analisar qualquer ponteiro, o Frama-C precisa conhecer as regras binárias (**ABI C**) da plataforma alvo via `-machdep` [11, 48]. Por que isso muda a verificação?
* **Tamanhos de tipos (`sizeof`):** Num microcontrolador de 16 bits (`avr_16`), `int` tem 2 bytes (`[-32768, 32767]`), logo `30000 + 10000` é **`Invalid` (*signed overflow*)**! Em `x86_64`, `int` tem 4 bytes (`[-2147483648, 2147483647]`), logo a mesma soma é **`Valid`**.
* **Sinalização e *Wraparound*:** Em C padrão, estourar um `unsigned int` faz *wraparound* modular bem definido (`0xFFFFFFFFu + 1u == 0u`), enquanto estourar um `int` com sinal é **Comportamento Indefinido (UB)** — o compilador assume que nunca acontece e pode até apagar checagens de segurança (`if (x + 1 < x)`)!
* ***Endianness* (ordenação de bytes):** Em `x86_64` (*little-endian*), o inteiro de 32 bits `0x12345678` é gravado na RAM com o byte menos significativo primeiro (`78 56 34 12`). Num processador *big-endian* (como certos PowerPC aeronáuticos), grava-se `12 34 56 78`.

Para modelar C real sem ser enganado por *casts* ou ponteiros, o domínio padrão **`cvalue`** do Eva enxerga a memória não como "variáveis matemáticas", mas como um mapa de **blocos de memória (bases)** indexados por **deslocamentos em bits/bytes (`offsets`)** [11, 47, 48]:

1. **Representação de Ponteiros `(base, offset)`:**
   Um ponteiro abstrato é um conjunto de pares `(base, offset)`, onde `base` identifica o objeto de memória (uma variável global, local, literal de *string* ou `NULL`), e `offset` é o deslocamento em bytes/bits desde o início daquele bloco, armazenado no tipo **`ival`**.
   * **Exemplo passo a passo:** Considere `int buf[10];` (40 bytes em `x86_64`, índices `0..9`, logo offsets de byte `0, 4, 8, ..., 36`).
     Se um índice `i` está no intervalo `[0, 9]`, o ponteiro `p = &buf[0] + i` em C avança `4 * i` bytes! O `ival` representa exatamente o **produto reduzido** de intervalo com congruência (Estágio 11, Módulo 03):
     $$p \mapsto \big(\text{base} = \texttt{buf},\; \text{offset} = [0, 36] \text{ bytes com } \text{offset} \equiv 0 \pmod 4\big)$$
     Ao executar `*p` (leitura de 4 bytes = 32 bits), o Eva verifica que os bytes acessados vão de `0` até `36 + 3 = 39`, cabendo inteiramente dentro dos `40` bytes de `buf` — provando o acesso **`Valid`** e garantindo ainda que o ponteiro está alinhado de 4 em 4 bytes!

2. **Representação de Escalares (`ival`):**
   O tipo `ival` usa **três representações internas** conforme a necessidade [11, 48]:
   * **Conjunto pequeno explícito:** até ~8 valores exatos (ex.: `{0, 4, 8}` para *flags* ou `enum`), sem preencher buracos intermediários!
   * **Intervalo + Congruência:** quando o conjunto cresce, muda automaticamente para $[l, u]$ acompanhado de $(a \bmod m)$.
   * **Ponto flutuante IEEE-754:** intervalos contínuos `[min_float, max_float]` mais *flags* explícitas rastreando se `NaN`, `+inf` ou `-inf` podem ocorrer [48].

3. **Memória por Bits, `union` e *Type Punning*:**
   Como cada `base` guarda seus conteúdos indexados por intervalo de **bits** (`[0..31]`), o Eva modela de forma *sound* acessos via `union`, cópias byte a byte (`memcpy`) ou *casts* de `uint8_t*` sobre um `uint32_t` [48]:
   ```c
   union Frame { uint32_t word; uint8_t bytes[4]; };
   union Frame f;
   f.word = 0x12345678u; // Em little-endian x86_64:
   // Mapa cvalue de f:
   //   bits [0..7]   (bytes[0]) -> {0x78}
   //   bits [8..15]  (bytes[1]) -> {0x56}
   //   bits [16..23] (bytes[2]) -> {0x34}
   //   bits [24..31] (bytes[3]) -> {0x12}
   uint8_t low = f.bytes[0]; // Eva deduz exatamente low == {0x78} (120)!
   ```
   Se `f.word` recebesse apenas `[0, 255]`, o Eva saberia que os bits `[8..31]` são exatamente `{0}` enquanto os bits `[0..7]` ficam em `[0, 255]`.
   Da mesma forma, numa `struct Sensor { uint16_t id; uint32_t reading; };`, o Eva armazena `id` nos bits `[0..15]`, o *padding* de alinhamento nos bits `[16..31]` (marcado como não inicializado até ser escrito) e `reading` nos bits `[32..63]` — permitindo que um `memcpy` entre *structs* ou *buffers* de rede seja analisado com exatidão binária sem falsos alarmes!

4. **Ponteiros Incertos (`NULL` + Bloco Válido) e *Join* de Endereços:**
   Se um ramo faz `p = &a;` e o ramo `else` faz `p = NULL;`, após o *join* no `cvalue` temos:
   $$p \mapsto \{ (\texttt{NULL}, [0, 0]),\; (\texttt{a}, [0, 0]) \}$$
   Na próxima linha, ao executar `*p = 5;`:
   * O Eva detecta a presença de `NULL` no conjunto de bases e emite o alarme **`Unknown: mem_access: \valid(p)`**!
   * Porém — e isso é vital — para continuar analisando as linhas seguintes *supondo que o programa não travou* (*alarm reduction*), o Eva **reduz** o estado de `p` para conter apenas os endereços válidos `{ (a, [0, 0]) }` após o acesso! Assim, um único ponteiro suspeito não dispara 50 alarmes em cascata nas linhas seguintes!

### 2.2 Sensibilidade ao Contexto, Sensibilidade ao Caminho e Poda de Ramos

Como o Eva evita falsos alarmes entre chamadas e desvios sem precisar de anotações manuais? [11, 47, 48]

* **Sensibilidade ao Contexto (Inlining Abstrato + *Memoization*):** Cada chamada de função cria um contexto de execução próprio na pilha de chamadas. Se duas chamadas distintas passarem exatamente os mesmos valores abstratos para os argumentos e globais relevantes, o Eva reaproveita o resultado memorizado (*memoization*), evitando reanalisar o corpo.
* **Sensibilidade ao Caminho (`-eva-slevel`):** Ao longo de desvios `if/else` ou das primeiras voltas de um laço, o Eva mantém estados abstratos separados numa lista de trabalho em vez de colapsá-los imediatamente via $\sqcup^\sharp$.

Veja um exemplo completo (`demo_eva.c`) mostrando a propagação passo a passo:

```c
// demo_eva.c
int divide_seguro(int x) {
    if (x != 0) {
        return 100 / x;
    }
    return 0;
}

int main(void) {
    int a = divide_seguro(4);
    int b = divide_seguro(0);
    return a + b;
}
```

Ao rodar `frama-c -rte -then -eva demo_eva.c`, o Eva constrói o seguinte rastro:
* **Contexto 1 (`main -> divide_seguro(4)`):** Na entrada da função, `x == {4}`. A guarda `x != 0` mantém `{4}` no ramo verdadeiro e devolve $\bot$ no ramo falso. A divisão `100 / x` é avaliada com `x == {4}` (`division_by_zero: Valid`, `signed_overflow: Valid`) e retorna `{25}` para `a`.
* **Contexto 2 (`main -> divide_seguro(0)`):** Na entrada, `x == {0}`. Na guarda `if (x != 0)`, o *meet* $\{0\} \sqcap \{z \neq 0\}$ resulta em **$\bot$**! O Eva **poda o ramo verdadeiro** (`100 / x` é marcado como inalcançável neste contexto!), executa apenas `return 0;` e devolve `{0}` para `b`.
* **Final de `main`:** `a == {25}`, `b == {0}`, logo `a + b == {25}` (`Valid`). Se um analisador fosse *context-insensitive*, teria fundido `4 ⊔ 0 = {0, 4}` logo na entrada de `divide_seguro`; e se não podasse o ramo falso no Contexto 2, dispararia um falso alarme na divisão por zero!

### 2.3 Os Estados de Propriedade no Frama-C

Toda asserção ACSL ou RTE recebe um veredito na tabela central do Frama-C [11, 47, 49]:

| Estado | Significado Matemático ($\gamma(a)$) | Como o Engenheiro Deve Agir |
| :--- | :--- | :--- |
| **`Valid`** (Verde) | **Todos** os estados em $\gamma(a)$ cumprem a asserção | **Provado livre de erro!** (Garantia *sound* sob as hipóteses/ABI do modelo). |
| **`Unknown`** (Amarelo/Laranja) | Alguns estados em $\gamma(a)$ cumprem e outros violam | **Alarme:** investigar se é um **bug real** ou um **falso alarme** por perda de precisão (afinar Eva ou usar WP). |
| **`Invalid`** (Vermelho) | **Nenhum** estado em $\gamma(a)$ em pelo menos uma trilha alcançável cumpre a asserção | **Defeito garantido!** Há uma execução concreta que dispara erro naquele ponto (ou pré-condição violada). |
| **`Invalid (dead)` / Inalcançável** | O estado abstrato que chega ao ponto é $\bot$ | Código morto sob as entradas fornecidas. |

---

## 3. Armadilhas Comuns e Erros de Engenharia

* **Procurar Flags do Astrée em Tutoriais do Frama-C:** Conforme explicitado no cronograma, o Astrée é proprietário e suas opções de CLI não estão nas fontes abertas deste curso [4, 11]. Ao praticar, use os nomes e *plugins* do **Frama-C/Eva** (`-eva`, `-rte`, `-wp`).
* **Confundir `Valid` no Eva com Correção Funcional Completa:** Por padrão, o Eva foca em provar ausência de **RTE / Undefined Behavior** e limites numéricos simples. Ele não prova automaticamente pós-condições funcionais ricas (ex.: *"a saída está ordenada"*), que exigem o *plugin* dedutivo **WP** [11, 50].
* **Esquecer `-machdep` ou Analisar Funções Isoladas Sem Pré-Condições:** Se você analisar `divide_seguro` diretamente como `-main divide_seguro` sem `requires` ACSL, o Eva assume corretamente que o argumento desconhecido `x` é `Top` (`[-2147483648, 2147483647]`). Em arquiteturas de 16 ou 32 bits, omitir `-machdep` faz o Frama-C usar o padrão do *host* (`x86_64`), podendo mascarar *overflows* de `long` ou tamanhos de ponteiro!
* **Confundir Inicialização Padrão de Globais vs. Locais (Pilha):** Em C padrão, variáveis globais e `static` começam zeradas (`{0}`), enquanto variáveis locais na pilha começam com lixo (**`UNINITIALIZED`** no Eva). Por padrão a partir de `main`, o Eva inicializa globais com seus valores iniciais; se você ativar `-lib-entry` (para analisar uma função de biblioteca assumindo que globais já podem ter sido modificadas antes), o Eva coloca as globais como `Top` (ou dentro de seus tipos), o que frequentemente gera novos alarmes caso não haja contratos ACSL adequados [11, 49].
* **Ignorar Mensagens de `UNINITIALIZED` em Vetores Parciais:** Quando um vetor local `int buf[16]` é preenchido parcialmente num laço e lido logo depois, a mistura de `UNINITIALIZED` com números válidos no `cvalue` dispara `Unknown: initialization` — sinal clássico de que é preciso aumentar `-eva-slevel` ou ligar um domínio relacional (próximo módulo).

---

## 4. Laboratório Prático (Semana 23 — Parte 1)

1. **Inspeção do Ambiente Frama-C:** Verifique sua instalação e liste os *plugins* instalados:
   ```bash
   frama-c -version
   frama-c -plugins | grep -E "eva|rte|wp"
   frama-c -machdep help
   ```
2. **Experimento com `demo_eva.c`, `INT_MIN` e ABI (`-machdep`):**
   * Execute `frama-c -rte -then -eva demo_eva.c` e observe os dois contextos de `divide_seguro` e a poda do ramo `if (x != 0)` quando `x == 0`.
   * Em seguida, rode `frama-c -main divide_seguro -rte -then -eva demo_eva.c` (sem `main`) e observe que `100 / x` continua `Valid` graças à guarda `if (x != 0)`, mas troque `100 / x` por `-x` ou `x / (-1)` e observe o surgimento exato do alarme `signed_overflow` quando `x == INT_MIN` (`-2147483648`).
   * Por fim, compare o impacto da ABI C trocando `-machdep` (por exemplo, `x86_64` vs. uma arquitetura de 16 bits listada em `frama-c -machdep help`): confirme como uma soma aparentemente inocente (`30000 + 10000`) passa de `Valid` em 32 bits para `Invalid` (*signed overflow*) em 16 bits!
3. **Inspeção de `union` no `cvalue`:** Execute `frama-c -eva` no trecho `union Frame` da Seção 2.1 e confirme no console/GUI que `low` é avaliado exatamente como `{120}` (`0x78`), demonstrando o rastreio em nível de bits do Eva [48].

---

## Referências

> * **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[47]** On-the-fly Abstract Debugging for Frama-C/Eva — HAL ([PDF](https://cea.hal.science/cea-05673292/document))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[49]** A simple Eva tutorial, part 1 — Frama-C Blog ([Link](https://www.frama-c.com/2017/03/07/A-simple-Eva-tutorial-part-1.html))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))

---

## Navegação

* **Anterior:** [Estágio 11 — 04: Widening, Narrowing, Particionamento e Subaproximação ←](../stage-11/04-widening-narrowing-and-underapproximation.md)
* **Acima:** [Índice do Estágio 12](./README.md)
* **Próximo:** [02 — Fluxo CLI, Stubs ACSL, Plugin RTE e Afinação do Eva](./02-eva-cli-rte-and-tuning.md)
