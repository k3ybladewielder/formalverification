# 04 — Análise em Grande Escala: Meta Infer, CodeContracts e NASA IKOS

[Índice do Estágio 12](./README.md) | [Anterior: 03 — Sinergia Híbrida: Eva + WP para Alarmes Residuais](./03-hybrid-eva-and-wp.md) | [Próxima Fase: Estágio 13 — Equivalência Combinacional →](../../phase-5/stage-13/README.md)

---

Ferramentas como **Astrée** e **Frama-C/Eva** nasceram para análise de programa inteiro (*whole-program analysis*) em sistemas críticos embarcados: partem de `main`, mantêm sensibilidade ao contexto e ao caminho e produzem garantias *sound* após minutos ou horas de computação e afinação [4, 11, 48].

Contudo, empresas como **Meta (Facebook), Google, Amazon, Microsoft, Spotify e Uber** mantêm repositórios com **dezenas de milhões de linhas** recebendo milhares de *commits* por dia [51]. Um engenheiro que abre um *pull request* não pode esperar 4 horas por uma análise global nem escrever *stubs* ACSL manualmente para 5.000 funções. Para rodar em segundos no CI/CD, a indústria adotou analisadores **composicionais e incrementais** (como **Meta Infer** e **Microsoft CodeContracts/Clousot**), enquanto a **NASA** criou o **IKOS** para aplicar interpretação abstrata modular sobre **LLVM IR** em código aeroespacial moderno em C e C++ [41, 51].

---

## Conceitos Fundamentais e Terminologia

### 1. Análise de Programa Inteiro vs. Composicional e Incremental

* **Análise de Programa Inteiro (*Whole-Program Analysis*):**
  Exige o código completo ligado a partir de `main`. Alcança precisão máxima ao propagar estados exatos através das chamadas (como no Frama-C/Eva), mas mudar uma linha numa função folha pode exigir reanalisar grandes porções do programa [11, 48].
* **Análise Composicional (*Summary-Based / Bottom-Up*):**
  Analisa cada função $f$ **isoladamente** (de baixo para cima no grafo de chamadas) e grava um **sumário abstrato** compacto no formato `(Pré-condição descoberta) -> (Pós-condição garantida)` [51]. Quando uma função chamadora `g()` invoca `f()`, o analisador **não entra novamente no corpo de `f`** — ele apenas aplica o sumário já calculado!
* **Análise Incremental:**
  Num *pull request* que modifica apenas 3 funções num projeto de 30 milhões de linhas, o analisador recalcula apenas os sumários dessas 3 funções e dos seus dependentes diretos cujos sumários mudaram, respondendo em segundos [51].

### 2. Técnicas Centrais: *Bi-Abduction*, Clousot e LLVM IR

* **Lógica de Separação (*Separation Logic*):**
  Lógica para raciocinar sobre ponteiros e *heap* (`malloc`/`free`). Usa dois símbolos fundamentais:
  * $p \mapsto v$ (*"points-to"*): *"O ponteiro $p$ é válido (não-nulo) e aponta para uma célula contendo $v$."*
  * $A * B$ (**conjunção separadora**): *"A memória divide-se em **duas regiões completamente disjuntas** (sem aliasing): a região $A$ e a região $B$."*
* **Bi-abdução (*Bi-Abduction*):**
  Técnica criada por Calcagno, Distefano, O'Hearn & Yang (base do **Meta Infer**) que sintetiza contratos de memória **automaticamente, sem nenhuma anotação humana**, resolvendo em simultâneo duas perguntas a cada instrução [51]:
  1. **Abdução (*Anti-frame*):** *"O que falta na entrada da função para que esta instrução de ponteiro seja segura?"*
  2. **Inferência de Moldura (*Frame Inference*):** *"Que pedaços da memória recebida não foram tocados e continuam intactos na saída?"*
* **CodeContracts / Clousot (Microsoft):**
  Verificador estático modular para **.NET (C#, MSIL/CIL)** usando interpretação abstrata sobre domínios numéricos rápidos (Intervalos, **Pentágonos** $x < y$, Subpoliedros) e contratos escritos na própria linguagem (`Contract.Requires`, `Contract.Ensures`) [51].
* **NASA IKOS (*Inference Kernel for Open Static Analyzers*):**
  Plataforma aberta em C++ desenvolvida pela NASA Ames que analisa **LLVM IR** (gerado por Clang a partir de **C e C++**) usando uma biblioteca modular de domínios numéricos e de memória (**Intervalos**, **Congruências**, **DBMs**, **Gauges**) [41].

---

## 1. Como a *Bi-Abduction* Funciona Passo a Passo (Meta Infer)

Para entender como o **Meta Infer** descobre contratos sem ler `main` e sem comentários `/*@ requires ... */`, acompanhe a análise isolada desta função C sem nenhuma anotação:

```c
struct Node { int val; };

void zera_duas_coisas(struct Node *p, struct Node *q) {
    p->val = 0;
    q->val = 1;
}
```

O Infer aplica a equação da **bi-abdução**:
$$\text{Estado Atual} \;\;*\;\; \mathbf{?AntiFrame} \;\;\vdash\;\; \text{Pré-condição da Instrução} \;\;*\;\; \mathbf{?Frame}$$

* **Como ler em português:** *"O que eu preciso **pedir emprestado** ao chamador (`?AntiFrame`) para juntar ao meu estado atual e satisfazer a pré-condição desta linha — e o que sobra intacto (`?Frame`) depois dela?"*

**Execução passo a passo:**
1. **Início da função:** Não sabemos nada sobre `p` e `q` ($\text{Estado}_0 = \text{emp}$, *heap* vazio).
2. **Linha 1 (`p->val = 0;`):** Esta escrita exige que `p` aponte para uma célula válida (`p |-> _`). Como nosso estado está vazio:
   * *Abdução* descobre que faltava **`p |-> _`** (adiciona à pré-condição exigida da função!).
   * Após escrever `0`, o novo estado pós-linha 1 é **`p |-> 0`**.
3. **Linha 2 (`q->val = 1;`):** Exige **`q |-> _`**. Olhamos nosso estado atual (`p |-> 0`): como `p` e `q` podem ser ponteiros diferentes, falta `q |-> _`!
   * *Abdução* pede emprestado **`q |-> _`** (adicionando à pré-condição exigida da função, separada por `*`!).
   * *Frame inference* nota que `p |-> 0` não é tocado pela escrita em `q`, logo sobrevive como moldura (`Frame`)!
   * Estado final após a linha 2: **`(p |-> 0) * (q |-> 1)`**.
4. **Sumário sintetizado automaticamente pelo Infer:**
   $$\{ (p \mapsto \_) * (q \mapsto \_) \} \quad \texttt{zera\_duas\_coisas}(p, q) \quad \{ (p \mapsto 0) * (q \mapsto 1) \}$$

Agora, se um chamador escrever `zera_duas_coisas(NULL, &b);`, o Infer nem sequer reanalisa o corpo de `zera_duas_coisas`: ele confronta o sumário e deteta imediatamente que `p = NULL` viola `p |-> _` (**Null Pointer Dereference**)!

```mermaid
flowchart LR
    PR["Pull Request (C, C++, Java, Obj-C)"] --> SIL["Traducao para IR do Infer (SIL)"]
    SIL --> BottomUp["Analise Bottom-Up por Funcao (Paralela e Incremental)"]
    BottomUp --> BiAbd["Bi-abducao + Logica de Separacao / Motor Pulse"]
    BiAbd --> Summaries["Banco de Sumarios (Pre/Pos-condicoes Inferidas)"]
    Summaries --> Report["Alertas Acionaveis: Null Dereference, Memory/Resource Leak, Data Race"]
```

**Evolução para o Motor *Pulse* (Subaproximação):** Nas versões modernas do Infer, o motor **Pulse** combina *bi-abduction* com **Incorrectness Logic** (Estágio 11, Módulo 04), mantendo apenas caminhos de erro provadamente alcançáveis para reduzir quase a zero os falsos positivos em revisão de código [3, 51].

---

## 2. Exemplos Práticos Reais: `infer run` e `ikos`

### 2.1 Executando o Meta Infer (`infer run`) com Defeitos Interprocedurais

Considere um arquivo C real `src/pkt_manager.c` contendo propositalmente **dois defeitos clássicos através de múltiplas funções**:
1. Um *null pointer dereference* interprocedural (`alloc_pkt` $\to$ `init_pkt` $\to$ `send_pkt`).
2. Um *memory leak* num caminho condicional de erro.

```c
// src/pkt_manager.c
#include <stdlib.h>

struct Packet {
    int id;
    int len;
};

struct Packet *alloc_pkt(int valid) {
    if (!valid) return NULL;
    return (struct Packet *)malloc(sizeof(struct Packet));
}

void send_pkt(struct Packet *p, int flag) {
    if (flag < 0) {
        // BUG 2 (Memory Leak): se p != NULL e flag < 0, sai sem chamar free(p)!
        return;
    }
    // BUG 1 (Null Dereference): p pode ser NULL se alloc_pkt(0) foi chamado!
    p->id = 42;
    free(p);
}

void process_request(int ok, int flag) {
    struct Packet *pkt = alloc_pkt(ok);
    send_pkt(pkt, flag);
}
```

O Infer intercepta o próprio comando de compilação (`gcc`, `make`, `cmake`, `javac`) sem alterar uma única linha do código [51]:

```bash
# Interceptando compilacao direta com gcc (ou `infer run -- make -j4`):
infer run -- gcc -c src/pkt_manager.c -o /tmp/pkt_manager.o

# Inspecionar relatorio completo gerado:
cat infer-out/report.txt
```

**O que o Infer reporta em `infer-out/report.txt`?**
* **`NULLPTR_DEREFERENCE` (ou `NULL_DEREFERENCE`)** em `send_pkt`: mostra a trilha exata entre funções: `process_request(0, ...)` $\to$ `alloc_pkt(0)` retorna `NULL` $\to$ `send_pkt(pkt, flag)` com `flag >= 0` desreferencia `p->id`!
* **`MEMORY_LEAK`** em `send_pkt`: mostra que quando `alloc_pkt(1)` aloca memória e `flag < 0`, `send_pkt` retorna deixando o ponteiro alocado inacessível sem `free(p)`!

*(Tudo isso descoberto **sem nenhum comentário ACSL**, usando apenas os sumários sintetizados por bi-abdução / Pulse!)*

### 2.2 Executando o NASA IKOS (`ikos`) sobre LLVM IR

Enquanto o Frama-C/Eva só aceita C (via AST CIL), sistemas espaciais e robóticos modernos misturam **C e C++**. O **NASA IKOS** resolve isso analisando a representação intermediária **LLVM IR** gerada pelo Clang [41].

Considere um controlador de telemetria `src/telemetry.c`:

```c
// src/telemetry.c
#include <stdint.h>

int compute_gain(int idx, int divisor) {
    int gains[8] = {10, 20, 30, 40, 50, 60, 70, 80};
    if (idx >= 0 && idx < 8 && divisor > 0) {
        return gains[idx] / divisor;
    }
    return 0;
}
```

Comandos reais do IKOS selecionando as análises (`boa` = *buffer overflow*, `dbz` = *division by zero*, `null` = *null pointer*) e o domínio abstrato [41]:

```bash
# 1. Analise basica com dominio de Intervalos:
ikos --analyses=boa,dbz,null --domain=interval src/telemetry.c -o output_int.db

# 2. Analise com dominio composto Gauges + Intervalos + Congruencias:
ikos --analyses=boa,dbz,null --domain=gauge-interval-congruence src/telemetry.c -o output_gauge.db

# 3. Exibir relatorio por linha e status (safe / warning / error / unreachable):
ikos-report output_gauge.db
```

Note como a flag `--domain=` do IKOS espelha diretamente o Estágio 11: trocar `interval` por `dbm` ou `gauge-interval-congruence` em laços com contadores reduz os avisos `warning` (equivalentes ao `Unknown` do Eva), promovendo mais instruções a `safe` (`Valid`) [41].

### 2.3 Microsoft CodeContracts / Clousot (.NET)

No ecossistema **.NET** (C#, F#, VB.NET), o **CodeContracts** com o motor **Clousot** mostrou como levar interpretação abstrata modular para desenvolvedores corporativos sem exigir linguagens externas [51]:
* Os contratos são escritos em C# padrão (`Contract.Requires(n > 0);`, `Contract.Ensures(Contract.Result<int>() >= 0);`) e compilados diretamente para metadados do *bytecode* **MSIL/CIL**.
* O **Clousot** analisa cada método individualmente sobre o CIL usando domínios numéricos rápidos — notadamente o domínio dos **Pentágonos** (que combina Intervalos $l \le x \le u$ com desigualdades estritas $x < y$, capturando acessos `i < a.Length` em custo sub-cúbico!) e **Subpoliedros** — além de domínios de nulidade e *heap* de objetos [51].

---

## 3. Matriz Comparativa dos Analisadores Industriais

| Ferramenta | Origem / Ecossistema | Alvo / IR | Motor Matemático | Escopo | Compromisso *Soundness* vs. Escala |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Astrée** *(ref. teórica)* [4] | ENS / AbsInt (Comercial) | C crítico (aviação) | Intervalos, Octógonos, Filtros, Relógios | *Whole-program* | **100% *sound*** (zero RTE no A380; proprietário) |
| **Frama-C / Eva (+ WP)** [11, 48, 50] | CEA List (Aberto) | C (CIL) + ACSL | `cvalue`, `equality`, `gauges`, `octagon` + SMT (`WP`) | *Whole-program* (Eva) + Modular (WP) | **Sound** sob hipóteses/*stubs*; altíssima precisão |
| **NASA IKOS** [41] | NASA Ames (Aberto) | C / C++ (**LLVM IR**) | Intervalos, Congruências, DBMs, Gauges em C++ | *Whole-program* / Interprocedural | **Sound** dentro do modelo de memória LLVM |
| **Meta Infer** [3, 51] | Meta (Aberto) | C, C++, Java, Obj-C (SIL) | Lógica de Separação + **Bi-abdução** + *Pulse* | **Composicional e incremental** | Escala para **dezenas de milhões de LOC**; quase 0 falsos positivos (pode ter falsos negativos) |
| **CodeContracts / Clousot** [51] | Microsoft Research | .NET / C# (MSIL/CIL) | Intervalos, Pentágonos, Subpoliedros, *Heap* | Modular por método | Equilíbrio entre contratos em C# e escala .NET |

---

## 4. Armadilhas Comuns e Erros de Engenharia

* **Usar Meta Infer Esperando Prova de Ausência Total de Bugs (*Soundness*):** Como o Infer foca em análise composicional e motores de subaproximação (*Pulse*) para evitar ruído em CI/CD [3, 51], **0 alertas no Infer não certifica ausência de RTEs**. Para certificação crítica (DO-178C / espaço), use **Frama-C/Eva (+ WP)** ou **IKOS**.
* **Passar Bitcode Otimizado (`-O2`/`-O3`) para o IKOS:** Se você compilar C/C++ com `clang -O2 -emit-llvm`, o otimizador pode já ter **apagado** verificações defensivas por considerá-las mortas sob *Undefined Behavior* (ex.: `if (x + 1 < x)` removido por *signed overflow* ser UB!). Analise sempre código não otimizado (`-O0` ou passando `.c`/`.cpp` direto ao `ikos`).
* **Falsos Alarmes em Funções Externas Sem Modelo:** Tanto no Infer quanto no IKOS, chamadas a bibliotecas externas sem código-fonte (ou *syscalls* específicas) dependem dos modelos internos da ferramenta; confira se a função externa tem modelo padrão antes de interpretar o alerta.

---

## 5. Laboratório Prático (Semana 24 — Parte 2 / Marco da Fase 4)

1. **Consolidação do Frama-C (Eva + RTE + WP):** Garanta que o módulo C da Semana 23/24 possui relatório `-report` consolidado sem `Unknown` injustificados e documente a *Trusted Computing Base* (*stubs* ACSL, `-machdep`, modelo de memória).
2. **Prática com Meta Infer e/ou NASA IKOS:**
   * Rode `infer run -- gcc -c src/pkt_manager.c` sobre o exemplo da Seção 2.1 (via pacote nativo ou container Docker oficial do Infer) e inspecione `infer-out/report.txt`, verificando a trilha interprocedural do *null dereference* e do *memory leak* detectados sem nenhuma anotação humana [51].
   * Em paralelo (ou alternativa via Docker do IKOS), rode `ikos --analyses=boa,dbz,null --domain=gauge-interval-congruence src/telemetry.c` e compare o relatório `ikos-report` com a saída do Frama-C/Eva [11, 41].

---

## Referências

> * **[3]** Theoretical Advances and Emerging Applications in Abstract Interpretation — Dagstuhl Report 23281 ([PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf))
> * **[4]** Formal verification — University of Cambridge / John Harrison ([PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf))
> * **[11]** A gentle introduction to C code verification using the Frama-C platform — Baptiste Pollien ([PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf))
> * **[41]** CS615: Formal Specification and Verification of Programs — IIT Bombay ([Link](https://www.cse.iitb.ac.in/~supratik/courses/cs615/))
> * **[48]** Exploring Frama-C Resources by Verifying Space Software — INESC TEC ([PDF](https://repositorio.inesctec.pt/bitstreams/3d8ad557-7cf0-4772-8ca9-e72b70a622e8/download))
> * **[50]** Combined Static and Dynamic Analyses in Frama-C: An Overview — Nikolai Kosmatov ([PDF](https://nikolai-kosmatov.eu/publications/tutorial_2018_03_20_costrv2018.pdf))
> * **[51]** NYU, CIMS, CSCI-GA.3140-001, Spring 2019, Abstract Interpretation — Patrick Cousot ([Link](https://cs.nyu.edu/~pcousot/courses/spring19/CSCI-GA.3140-001/))

---

## Navegação

* **Anterior:** [03 — Sinergia Híbrida: Eva + WP para Alarmes Residuais](./03-hybrid-eva-and-wp.md)
* **Acima:** [Índice do Estágio 12](./README.md)
* **Próxima Fase:** [Fase 5 — Estágio 13: Equivalência Combinacional, Simulação Simbólica e Transição para Software →](../../phase-5/stage-13/README.md)
