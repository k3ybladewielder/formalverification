# 02 — Fluxo CLI, Stubs ACSL, Plugin RTE e Afinação do Eva

[Índice do Estágio 12](./README.md) | [Anterior: 01 — Contexto Aeronáutico e Arquitetura do Frama-C/Eva](./01-frama-c-eva-architecture.md) | [Próximo: 03 — Sinergia Híbrida: Eva + WP para Alarmes Residuais](./03-hybrid-eva-and-wp.md)

---

Aplicar o **Frama-C/Eva** a código C realista — com múltiplos cabeçalhos (`.h`), macros de pré-processador, chamadas a *drivers* de *hardware* cujo código-fonte não está presente e laços sobre *arrays* — exige um fluxo reprodutível na **linha de comandos (CLI)** [11, 49]. Abrir a interface gráfica logo no início esconde parâmetros de compilação e impede a automação em CI/CD.

Este módulo apresenta um **tutorial completo passo a passo** sobre um módulo controlador C real com ponteiro externo e laço circular, demonstrando exatamente como configurar `-cpp-extra-args`, escrever **stubs ACSL**, gravar sessões (`-save`), inspecionar as asserções exatas geradas pelo **`-rte`**, e comparar a execução do **`-eva` antes e depois** de afinar `-eva-slevel`, `-eva-partition-history` e `-eva-domains` (`equality`, `gauges`, `octagon`) [11, 48, 49].

---

## Conceitos Fundamentais e Terminologia

### 1. Preparação de Código C Real e *Stubs* ACSL

* **`-cpp-extra-args="..."`:**
  Antes de analisar qualquer linha de C, o Frama-C executa o pré-processador (`cpp` / `gcc -E`) para expandir `#include` e `#define`. O parâmetro `-cpp-extra-args` repassa *flags* de compilação (`-I./include`, `-DSENSOR_MODE=1`) exatamente como no `Makefile` do projeto [49].
* ***Stub* ACSL (Contrato Substituto):**
  Quando o programa chama uma função externa sem corpo disponível (ex.: `read_adc(&ok)` num *driver* binário ou registrador de placa), o analisador não pode adivinhar o que a função faz. Um **stub ACSL** é um comentário especial `/*@ ... */` colocado logo acima da declaração no arquivo `.h` que informa ao Eva [49]:
  * `requires <cond>;` — o que o chamador garante antes de chamar (ex.: `\valid(ok)` = "o ponteiro `ok` aponta para memória gravável válida").
  * `assigns <regiões>;` — **únicas** posições de memória que a função externa tem permissão para modificar (ex.: `assigns *ok;` ou `assigns \nothing;`).
  * `ensures <cond>;` — o que o retorno (`\result`) e a memória modificada garantem na volta (ex.: `0 <= \result <= 4095`).
* **`-save <arquivo.sav>` e `-load <arquivo.sav>`:**
  Salva o estado completo da sessão (AST normalizada em CIL, contratos e resultados do Eva) num arquivo binário `.sav`, permitindo encadear etapas ou abrir a inspeção visual apenas depois [49].

### 2. Geração de Asserções RTE e Alavancas do Eva

* **Plugin RTE (`-rte`):**
  Transforma implicitamente cada operação perigosa do C numa asserção ACSL explícita (`/*@ assert rte: ...; */`) inserida na AST imediatamente antes da instrução [11].
* **`-eva-slevel N` (Particionamento Semântico):**
  Orçamento que autoriza o Eva a manter até $N$ estados abstratos separados por ponto de programa antes de fundi-los via $\sqcup^\sharp$. Permite desenrolar laços curtos automaticamente e evitar *joins* prematuros [11, 49].
* **`-eva-partition-history K`:**
  Separa estados abstratos lembrando os últimos $K$ desvios (`if/else`) percorridos, mantendo correlações do tipo `if (ok) *p = 1;` [11].
* **`-eva-domains <lista>`:**
  Liga domínios relacionais ao lado do `cvalue` base: `equality` (igualdades `y == x`), `gauges` (relações afins de ponteiros/contadores em laços) e `octagon` ($\pm x \pm y \le c$) [11].

---

## 1. Tutorial Passo a Passo com Código C Real

Considere um módulo embarcado dividido em dois arquivos: um cabeçalho de sensor externo (`include/sensor.h`) e um controlador com *buffer* circular e laço (`src/ring_filter.c`).

### Passo 1: Escrevendo o *Stub* ACSL (`include/sensor.h`)

```c
// include/sensor.h
#ifndef SENSOR_H
#define SENSOR_H
#include <stdint.h>

#define WIN_SIZE 8

/*@
  requires \valid(status_ok);
  assigns *status_ok;
  ensures *status_ok == 0 || *status_ok == 1;
  ensures 0 <= \result <= 4095;
*/
uint16_t read_adc_sample(int *status_ok);

#endif
```

**Por que cada linha do *stub* é vital para *soundness*?**
* Se omitíssemos `requires \valid(status_ok);` e `assigns *status_ok;`, o Eva não saberia se `read_adc_sample` escreve em `*status_ok`, em variáveis globais ou em lugar nenhum — gerando avisos críticos de especificação ausente e assumindo resultados `Top` [49].
* **Cuidado de TCB (*Trusted Computing Base*):** Se na placa real `read_adc_sample` pudesse retornar `5000` em caso de falha elétrica, escrever `ensures 0 <= \result <= 4095;` tornaria a análise **unsound**! O *stub* precisa refletir os limites reais garantidos pelo *hardware* ou *driver*.

### Passo 2: O Módulo Controlador em C (`src/ring_filter.c`)

```c
// src/ring_filter.c
#include "sensor.h"

int filter_window(int n_cycles, int scale_div) {
    int buf[WIN_SIZE];
    int head = 0;
    int count = 0;
    int i;

    if (n_cycles < 1 || n_cycles > 20) return -1;
    if (scale_div < 1 || scale_div > 10) return -1;

    for (i = 0; i < n_cycles; i++) {
        int ok = 0;
        uint16_t raw = read_adc_sample(&ok);
        if (ok) {
            buf[head] = (int)raw;
            head = (head + 1) % WIN_SIZE;
            if (count < WIN_SIZE) {
                count = count + 1;
            }
        }
    }

    if (count == 0) {
        return 0;
    }

    int sum = 0;
    for (i = 0; i < count; i++) {
        sum = sum + buf[i];
    }
    return (sum / count) / scale_div;
}
```

### Passo 3: Normalização, Pré-processamento e `-save`

Executamos o Frama-C apenas para pré-processar (`-cpp-extra-args`), fixar a arquitetura (`-machdep x86_64`), definir a função inicial (`-main filter_window`) e salvar a sessão normalizada:

```bash
frama-c \
  -cpp-extra-args="-I./include" \
  -machdep x86_64 \
  -main filter_window \
  src/ring_filter.c \
  -save parsed.sav
```

*(Observação: para microcontroladores ARM de 32 bits, troque `-machdep x86_64` por `-machdep gcc_arm_eabi` ou equivalente listado em `frama-c -machdep help`.)*

### Passo 4: Injetando e Listando as Asserções Exatas do `-rte`

Agora carregamos `parsed.sav`, rodamos `-rte` e imprimimos o código anotado com `-then -print` [11]:

```bash
frama-c -load parsed.sav -rte -then -print
```

Veja as **asserções ACSL exatas** que o *plugin* RTE injeta automaticamente na AST antes das operações críticas de `src/ring_filter.c`:

```c
/* Dentro do primeiro laco: */
/*@ assert rte: index_bound: 0 <= head; */
/*@ assert rte: index_bound: head < 8; */
buf[head] = (int)raw;

/*@ assert rte: signed_overflow: head + 1 <= 2147483647; */
head = (head + 1) % 8;

/*@ assert rte: signed_overflow: count + 1 <= 2147483647; */
count = count + 1;

/*@ assert rte: signed_overflow: i + 1 <= 2147483647; */
i ++;

/* Dentro do segundo laco: */
/*@ assert rte: index_bound: 0 <= i; */
/*@ assert rte: index_bound: i < 8; */
/*@ assert rte: initialization: \initialized(&buf[i]); */
/*@ assert rte: signed_overflow: sum + buf[i] <= 2147483647; */
/*@ assert rte: signed_overflow: -2147483648 <= sum + buf[i]; */
sum = sum + buf[i];

/* Na expressao de retorno: */
/*@ assert rte: division_by_zero: count != 0; */
/*@ assert rte: signed_overflow: sum / count <= 2147483647; */
/*@ assert rte: division_by_zero: scale_div != 0; */
/*@ assert rte: signed_overflow: (int)(sum / count) / scale_div <= 2147483647; */
return (sum / count) / scale_div;
```

*(Nota: o Frama-C/Eva moderno verifica alarmes equivalentes internamente durante `-eva`, mas executar `-rte` antes de `-eva` materializa cada obrigação na AST — indispensável para auditar linha por linha e encaminhar alarmes residuais para o WP [11, 50].)*

---

## 2. Executando o Eva: Antes vs. Depois da Afinação

```mermaid
flowchart LR
    Base["Baseline: -eva -eva-slevel 0"] -->|"Alarmes Unknown em buf[i] e sum"| Diag["Diagnostico: Joins prematuros no laco"]
    Diag --> Tune1["Alavanca 1: -eva-slevel 32"]
    Tune1 --> Tune2["Alavanca 2: -eva-partition-history 2"]
    Tune2 --> Tune3["Alavanca 3: -eva-domains equality,gauges,octagon"]
    Tune3 --> Clean["Resultado: 100% Valid (0 Unknown)"]
```

### Rodada 1 — *Baseline* (Sem Afinação: `-eva-slevel 0`)

```bash
frama-c -load parsed.sav -rte -then -eva -eva-slevel 0 -save eva_base.sav
```

**O que acontece nesta rodada *baseline*?**
Com `-eva-slevel 0`, o Eva aplica o *join* $\sqcup^\sharp$ **já na 1.ª volta** de ambos os laços e dentro do `if (ok)`. Consequência direta nos alarmes:
1. **`Unknown` em `\initialized(&buf[i])`:** Na 1.ª volta (`head = 0`), só `buf[0]` é inicializado. Quando ocorre o *join* no cabeçalho do laço, o Eva enxerga `head in [0, 7]` e `count in [0, 8]`, sabendo apenas que algumas posições de `buf` podem ou não ter sido escritas ainda. Como o 2.º laço lê `buf[0..count-1]` sem um domínio relacional sabendo que todas as posições até `count - 1` foram preenchidas antes de `count` crescer, o Eva emite **`Unknown: initialization: \initialized(&buf[i])`**!
2. **`Unknown` em `signed_overflow: sum + buf[i]` (dependendo do *widening*):** Se o 2.º laço sofrer *widening* prematuro antes de estabilizar `count <= 8`, `sum` pode ir para `[0, +inf]` antes do *narrowing* ou acumular imprecisão se `buf[i]` tiver `UNINITIALIZED` misturado!
3. **`Valid` em `division_by_zero: count != 0` e `scale_div != 0`:** As guardas anteriores (`if (count == 0) return 0;` e `if (scale_div < 1 ...) return -1;`) já são suficientes para o `cvalue` provar que ambos são estritamente positivos (`count in [1, 8]`, `scale_div in [1, 10]`).

### Rodada 2 — Afinada (`-eva-slevel`, `-eva-partition-history`, `-eva-domains`)

Agora aplicamos sistematicamente as alavancas de precisão do Eva [11, 49]:

```bash
frama-c -load parsed.sav -rte \
  -then -eva \
  -eva-slevel 32 \
  -eva-partition-history 2 \
  -eva-domains equality,gauges,octagon \
  -eva-split-return auto \
  -save eva_tuned.sav
```

**Como cada parâmetro resolve os alarmes sem perder *soundness*?**
1. **`-eva-slevel 32`:** Autoriza o Eva a manter até 32 estados separados por ponto. Como `n_cycles <= 20` e `count <= 8`, o 1.º e o 2.º laços são analisados mantendo cada par exato `(count, quais posições de buf[0..count-1] já foram escritas)` separado antes de fundir — eliminando o alarme de `\initialized(&buf[i])`!
2. **`-eva-partition-history 2`:** Mantém separados os ramos `ok == 0` e `ok == 1` durante os desvios seguintes, impedindo que uma leitura falhada do ADC (`ok == 0`) contamine o estado em que `buf[head]` foi escrito [11].
3. **`-eva-domains equality,gauges,octagon`:**
   * `octagon` garante $\pm i \pm \text{count} \le c$ (provando `i < count <= 8` e `0 <= head < 8` relacionalmente mesmo quando o orçamento de `slevel` se esgotar em laços maiores).
   * `gauges` acompanha contadores e ponteiros que avançam linearmente por iteração sem custo cúbico.
   * `equality` preserva igualdades simbólicas entre temporários gerados pelo CIL (`raw` e `(int)raw`).
4. **`-eva-split-return auto`:** Mantém separados os retornos `-1`, `0` e o valor filtrado para funções chamadoras que testem `if (ret >= 0)`.

### Passo 5: Inspeção Visual Pós-Análise

Para inspecionar os intervalos exatos em cada linha (por exemplo, confirmar que `sum` está em `[0, 32760]` = $8 \times 4095$, muito longe de `2147483647`), carregue a sessão salva na GUI [49]:

```bash
frama-c-gui -load eva_tuned.sav
# Ou na interface web moderna do Frama-C:
ivette eva_tuned.sav
```

Clicando em qualquer expressão na aba *Values*, você visualiza o estado abstrato **antes** e **depois** da instrução, identificando exatamente onde um falso alarme começou caso algum `Unknown` ainda persista.

---

## 3. Armadilhas Comuns e Erros de Engenharia

* **Jogar `-eva-slevel 100000` Globalmente:** Desenrolar cegamente todo laço do projeto explode tempo e RAM exponencialmente [11, 49]. Mantenha `-eva-slevel` moderado globalmente (ex.: `16`–`50`), use `-eva-slevel-function <fn>:<N>` apenas na função crítica, ou prefira domínios relacionais (`gauges`, `octagon`) para laços longos!
* **Alterar *Stubs* Para "Fazer o Alarme Sumir":** Nunca restrinja um `ensures` de um *stub* ACSL além do que o hardware/biblioteca realmente garante. Um *stub* otimista demais corrompe toda a *Trusted Computing Base* [49].
* **Esquecer `volatile` em Registradores de Hardware (MMIO):** Se o código lê `*(volatile uint32_t *)0x40020000`, duas leituras seguidas podem devolver valores diferentes. Declare ponteiros de registradores como `volatile` (e configure contratos/especificações adequadas no Frama-C) para evitar que o analisador assuma leitura idêntica.
* **Diferenças entre Versões do Frama-C:** Algumas opções auxiliares de relatório ou nomes curtos variam entre séries recentes (Frama-C 27/28/29+); confirme sempre com `frama-c -eva-help`.

---

## 4. Laboratório Prático (Semana 23 — Parte 2)

1. Crie `include/sensor.h` e `src/ring_filter.c` com o código acima.
2. Execute a **Rodada 1 (*baseline*)** com `-eva-slevel 0` e registre todos os alarmes `Unknown` no terminal.
3. Execute a **Rodada 2 (afinada)** ativando `-eva-slevel 32`, `-eva-partition-history 2` e `-eva-domains equality,gauges,octagon` e documente a passagem de `Unknown` $\to$ `Valid`.
4. **Experimento Extra de *Widening Delay*:** Aumente `n_cycles <= 20` para `n_cycles <= 1000` (ultrapassando `-eva-slevel 32`!) e observe como `octagon` + `gauges` e `-eva-widening-delay` seguram `head in [0, 7]` e `count in [0, 8]` mesmo quando o laço não cabe mais no `slevel`!

---

## Referências

> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[49]** A simple Eva tutorial, part 1 — Frama-C Blog ([Link](https://www.frama-c.com/2017/03/07/A-simple-Eva-tutorial-part-1.html))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))

---

## Navegação

* **Anterior:** [01 — Contexto Aeronáutico e Arquitetura do Frama-C/Eva](./01-frama-c-eva-architecture.md)
* **Acima:** [Índice do Estágio 12](./README.md)
* **Próximo:** [03 — Sinergia Híbrida: Eva + WP para Alarmes Residuais](./03-hybrid-eva-and-wp.md)
