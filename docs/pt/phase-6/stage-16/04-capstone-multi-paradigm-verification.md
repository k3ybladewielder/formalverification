# 04 — Projeto Integrador Final (*Capstone*): Pipeline Multi-Paradigma

[Índice do Estágio 16](./README.md) | [Anterior: 03 — cvc5 (SyGuS-IF), Rosette e Impacto da Formulação (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md)

---

Na Semana 32, todas as cinco grandes áreas estudadas ao longo do currículo — **Métodos Dedutivos** (Fase 2), **Model Checking** (Fase 3), **Interpretação Abstrata** (Fase 4), **Verificação de Equivalência** (Fase 5) e **Síntese Formal** (Fase 6) — convergem num **Projeto Integrador Final (*Capstone*)** [41]. Nenhum paradigma isolado prova um sistema real de ponta a ponta: *model checkers* verificam protocolos concorrentes abstratos, analisadores estáticos eliminam falhas de memória no código real, verificadores de equivalência protegem a compilação e a síntese gera rotinas críticas sem erros humanos [1, 5, 41]. Este guia fornece uma arquitetura completa e passo a passo para executar o *Capstone*, construir seu ***Assurance Case*** e **TCB**, e planejar sua especialização pós-Semana 32.

## Conceitos e Terminologia Fundamentais

### 1. Integração, Caso de Garantia e Base Confiável (TCB)
* **Verificação Multi-Paradigma:** Encadeamento disciplinado de ferramentas formais distintas sobre o **mesmo componente crítico**, onde a saída de uma etapa (ex.: invariante de protocolo) informa os contratos da etapa seguinte (ex.: pré/pós-condições no código C ou Rust) [1, 5, 41].
* ***Assurance Case* (Caso de Garantia):** Relatório técnico auditável que liga explicitamente cada requisito crítico afirmado às evidências formais produzidas (arquivos, comandos exatos e logs limpos), às assunções adotadas (*stubs*, limites de desenrolamento `--unwind`) e aos limites da prova [41].
* **Base Confiável (*Trusted Computing Base* — TCB):** O conjunto mínimo de componentes em que você **precisa acreditar sem ter provado** dentro do projeto — por exemplo, a correção dos próprios solvers/verificadores (Z3, cvc5, Frama-C), o modelo formal da memória C/Rust, o compilador (quando não validado por CompCert ou Alive2), o sistema operativo e o hardware físico [5, 15]. Quanto menor e mais explícita a TCB, mais confiável é a engenharia!

---

## 1. Alvos Recomendados e Arquitetura do Exemplo Guia (*Ring Buffer* SPSC)

Seguindo o formato de projetos integradores avançados [41], escolha **um único componente crítico bem delimitado**:
1. **Opção (a) — *Ring Buffer* SPSC (*Single-Producer Single-Consumer*) ou Protocolo *Lock-Free* Embarcado:** índices modulares sem *overflow*, invariante `count <= CAP` e ausência de *deadlock* / corrida.
2. **Opção (b) — Validador / *Parser* Seguro de Pacotes Binários em Rede:** leitura segura de cabeçalhos sem *out-of-bounds* nem *integer overflow*.
3. **Opção (c) — Estrutura de Dados Segura (Alocador de Bloco Fixo ou Árvore Balanceada):** integridade de ponteiros/*ownership* e preservação de capacidade.

Para tornar este guia 100% auto-suficiente, percorremos abaixo todas as **4 etapas** aplicadas a um exemplo concreto da Opção (a): um ***Ring Buffer* SPSC de capacidade potência de 2 (`CAP = 8`)**.

```mermaid
flowchart TD
    Target["Alvo: Ring Buffer SPSC (CAP = 8) ou Validador de Pacotes"] --> S1["Etapa 1 - Protocolo (Fase 3): TLA+ (TLC/Apalache) ou UPPAAL"]
    S1 -->|"Invariantes e Sem Deadlock Provados"| Choice{"Linguagem da Etapa 2?"}

    Choice -->|"Trilha C"| C1["Frama-C/Eva + RTE (Ausência de UB/Overflow)"]
    C1 --> C2["Frama-C/WP (Correção Funcional ACSL)"]
    C2 --> C3["CBMC --unwinding-assertions (Bit-blasting)"]

    Choice -->|"Trilha Rust"| R1["Kani (Ausência de panics e unsafe UB)"]
    R1 --> R2["Verus ou Creusot (Prova Dedutiva Funcional)"]

    C3 --> S3{"Etapa 3 - Equivalência ou Síntese"}
    R2 --> S3

    S3 -->|"Equivalência (Fase 5)"| A2["Alive2 (alive-tv): Ptgt <= Psrc em LLVM IR"]
    S3 -->|"Síntese (Fase 6)"| Syn["cvc5 (SyGuS-IF): Rotina Branchless de Índice"]

    A2 --> S4["Etapa 4 - Assurance Case e Inventário da TCB"]
    Syn --> S4
```

---

## 2. Guia Passo a Passo das 4 Etapas (Exemplo: *Ring Buffer* SPSC)

### Etapa 1: Especificação de Alto Nível em TLA+ (Fase 3)
Antes de escrever código C ou Rust, modelamos os ponteiros `head`, `tail` e a fila lógica `q` em `RingBuffer.tla` para garantir que produtor e consumidor nunca corrompem os limites da fila (`0 <= Len(q) <= CAP`) e não entram em *deadlock* [5]:

```tla
---- MODULE RingBuffer ----
EXTENDS Integers, Sequences
CONSTANT CAP \* Ex.: 8 no arquivo RingBuffer.cfg

VARIABLES head, tail, q
vars == <<head, tail, q>>

TypeOK ==
  /\ head \in 0..(CAP - 1)
  /\ tail \in 0..(CAP - 1)
  /\ q \in Seq(0..255)
  /\ Len(q) <= CAP

Init == head = 0 /\ tail = 0 /\ q = <<>>

Push(v) ==
  /\ Len(q) < CAP
  /\ q' = Append(q, v)
  /\ tail' = (tail + 1) % CAP
  /\ head' = head

Pop ==
  /\ Len(q) > 0
  /\ q' = Tail(q)
  /\ head' = (head + 1) % CAP
  /\ tail' = tail

Next == (\E v \in 0..255 : Push(v)) \/ Pop
Spec == Init /\ [][Next]_vars
====
```

No `RingBuffer.cfg`, verificamos `INVARIANT TypeOK` via **TLC** (`tlc2.TLC RingBuffer.tla`) ou **Apalache**, confirmando zero violações e ausência de estados inesperados. *(Se o alvo envolver prazos em tempo real com relógios contínuos, substitua TLA+ por **UPPAAL** [12]).*

---

### Etapa 2: Verificação ao Nível do Código (Fases 2 e 4)

Escolha **Trilha C** ou **Trilha Rust** para implementar o componente seguindo o modelo da Etapa 1:

#### Trilha C (`ring_buffer.c` com Frama-C/Eva + WP + CBMC)
Escrevemos a estrutura em C com contratos **ACSL** que espelham `TypeOK` e `Push`/`Pop`:

```c
#include <stdint.h>
#include <stdbool.h>

#define CAP 8U
#define MASK (CAP - 1U)

typedef struct {
    uint8_t buf[CAP];
    uint32_t head;
    uint32_t tail;
    uint32_t count;
} RingBuffer;

/*@ predicate valid_rb(RingBuffer *rb) =
      \valid(rb) && rb->head < CAP && rb->tail < CAP && rb->count <= CAP;
*/

/*@ requires valid_rb(rb);
    assigns rb->buf[rb->tail], rb->tail, rb->count;
    ensures valid_rb(rb);
    ensures \old(rb->count) == CAP ==> (!\result && rb->count == CAP);
    ensures \old(rb->count) < CAP  ==> (\result && rb->count == \old(rb->count) + 1);
*/
bool rb_push(RingBuffer *rb, uint8_t val) {
    if (rb->count >= CAP) return false;
    rb->buf[rb->tail] = val;
    rb->tail = (rb->tail + 1U) & MASK; // Índice modular branchless!
    rb->count++;
    return true;
}
```

Executamos as três camadas complementares da Trilha C [5, 11, 35]:
```bash
# 1. Interpretação Abstrata (Fase 4): prova ausência de RTE (overflow, out-of-bounds, ponteiro nulo)
frama-c -rte -eva -eva-slevel 16 ring_buffer.c

# 2. Métodos Dedutivos (Fase 2): prova o contrato funcional ACSL (valid_rb e contagem exata)
frama-c -wp -wp-rte ring_buffer.c

# 3. Bounded Model Checking em nível de bits (Fase 3): valida driver de teste com asserções de desenrolamento
cbmc ring_buffer.c --function harness_rb --unwind 16 --unwinding-assertions --bounds-check --unsigned-overflow-check
```

#### Trilha Rust (`ring_buffer.rs` com Kani + Verus)
Se optar por Rust, crie um *proof harness* para o **Kani** (que verifica ausência de `panic!`, *overflow* e UB em blocos `unsafe` com entradas simbólicas `kani::any()`) e prove a correção funcional dedutiva no **Verus** (ou **Creusot**) [5]:
```rust
#[cfg(kani)]
#[kani::proof]
fn verify_push_preserves_invariant() {
    let mut rb = RingBuffer { buf: [0; 8], head: kani::any(), tail: kani::any(), count: kani::any() };
    kani::assume(rb.head < 8 && rb.tail < 8 && rb.count <= 8);
    let old_count = rb.count;
    let ok = rb.push(kani::any());
    assert!(rb.head < 8 && rb.tail < 8 && rb.count <= 8);
    assert!((old_count == 8) == !ok);
}
```
Comando: `cargo kani --harness verify_push_preserves_invariant` (e `verus ring_buffer.rs` para a prova dedutiva sem limite de passos).

---

### Etapa 3: Equivalência no Compilador (Fase 5) ou Síntese Auxiliar (Fase 6)

* **Via Equivalência (`alive-tv` / Alive2):** Validamos que a substituição do operador caro de módulo `% 8` por máscara de bits `& 7` na atualização de `tail` em LLVM IR é um refinamento exato ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) sem introduzir `poison` ou `UB` [15, 16]:
  ```llvm
  ; Salvar como wrap_opt.ll e executar: alive-tv wrap_opt.ll
  define i32 @src(i32 %tail) {
    %masked_in = and i32 %tail, 7
    %next = add nuw nsw i32 %masked_in, 1
    %res = urem i32 %next, 8
    ret i32 %res
  }
  define i32 @tgt(i32 %tail) {
    %masked_in = and i32 %tail, 7
    %next = add nuw nsw i32 %masked_in, 1
    %res = and i32 %next, 7
    ret i32 %res
  }
  ```
  Rodando `alive-tv wrap_opt.ll`, o Z3 confirma `Transformation seems to be correct!` ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) [15, 16].
* **Via Síntese (`cvc5 --lang=sygus2` / Rosette):** Alternativamente, usamos o `cvc5` para **sintetizar** a rotina *branchless* `next_idx(idx)` a partir da especificação relacional em `BV` (`(=> (bvult idx #x08) (= (next_idx idx) (bvurem (bvadd idx #x01) #x08)))` restrita a `bvadd` e `bvand`), incorporando a expressão sintetizada `(bvand (bvadd idx #x01) #x07)` no código C/Rust [7, 59]!

---

### Etapa 4: Modelo Completo de *Assurance Case* e TCB

Documente o projeto final preenchendo as quatro seções obrigatórias abaixo [15, 41]:

1. **Mapa Propriedade $\to$ Evidência Formal (O que foi provado?):**
   * *Invariante de capacidade (`0 <= count <= 8`) e ausência de deadlock:* Provado exaustivamente no modelo abstrato por **TLC** (`RingBuffer.tla`, $N$ estados distintos explorados, 0 erros).
   * *Ausência de UB / overflows / acessos fora do array:* Provado em C por **Frama-C/Eva** (`-rte -eva`, 0 alarmes) e em bits finitos por **CBMC** (`--unwinding-assertions` passou até 16 operações).
   * *Correção funcional de `rb_push`:* Provado dedutivamente por **Frama-C/WP** (todas as obrigações de prova descarregadas via Alt-Ergo/Z3).
   * *Equivalência `% 8` $\leftrightarrow$ `& 7`:* Provada por **Alive2** (`alive-tv`, refinamento válido sem `poison`).
2. **Assunções e Limites Explícitos:**
   * Modelo TLA+ assume sequência atômica de operações SPSC (sem reordenação de memória *lock-free* multi-core sem barreiras de memória C11).
   * CBMC cobriu sequências de até `16` operações (`--unwind 16`); Frama-C/WP assumiu ponteiro `rb` válido na pré-condição (`\valid(rb)`).
3. **Ligação Modelo Abstrato $\leftrightarrow$ Código:**
   * A variável `Len(q)` de `RingBuffer.tla` corresponde diretamente a `rb->count` em `ring_buffer.c`; as ações `Push` e `Pop` correspondem às funções `rb_push` e `rb_pop`.
4. **Inventário da *Trusted Computing Base* (TCB):**
   * Permanecem confiados sem prova neste projeto: o compilador C final (`gcc`/`clang` na geração de código de máquina, fora do trecho checado pelo Alive2), a semântica de hardware x86/ARM, os próprios binários das ferramentas (TLC, Frama-C, Alt-Ergo, Z3, CBMC, Alive2) e as pré-condições impostas ao chamador de `rb_push`.

---

## 3. Trilhos de Especialização Pós-Semana 32

Concluído o *Capstone*, a tabela seguinte orienta seu próximo passo profissional ou acadêmico em cada uma das cinco áreas [5]:

| Grande Área | Automação Típica | Natureza da Garantia e Limites | Trilho de Especialização Pós-Semana 32 |
| :--- | :--- | :--- | :--- |
| **Métodos Dedutivos** | Semi-automática (*auto-active* / interativa) | Correção funcional profunda; exige invariantes, lemas ou táticas humanas [1] | Rust verificado (**Verus**, **Creusot**, **Aeneas**), *smart contracts* (**Certora**, **Kontrol**) ou provas em **Lean 4** / **Rocq** [5] |
| **Model Checking** | Totalmente automática | Contraexemplos exatos; limitada por explosão de estados ou limite $k$ no BMC [1] | Sistemas distribuídos (**TLA+** + **Apalache**), verificação em CI/CD C/Rust (**CBMC**, **Kani**, **CPAchecker**) [5] |
| **Interpretação Abstrata** | Totalmente automática | *Sound* (zero falsos negativos no modelo); aceita falsos positivos por sobreaproximação [2] | Desenvolvimento de analisadores sobre LLVM/OCaml (**Frama-C**, **IKOS**) e domínios relacionais avançados [3] |
| **Verificação de Equivalência** | Automática (CEC/Alive2) a interativa (CompCert) | Garante preservação comportamental ou refinamento sem exigir spec funcional completa [4] | Otimizadores de compiladores (**Alive2**), compilação certificada (**CompCert**), *kernels* de GPU e transpilações [15] |
| **Síntese Formal** | Automática (spec + gramática/sketch) | Código ou controlador correto por construção; limitada pela explosão combinatória [7] | Síntese reativa com dados (**TSL** / **Strix**), *sketching* (**Rosette** / **cvc5**) e oráculos para código gerado por LLMs [5] |

---

## 4. Conferências, Competições e a Fronteira com IA

Para permanecer atualizado no estado da arte após o currículo [5]:
* **Conferências Internacionais:** **CAV** (*Computer Aided Verification*), **TACAS** (*Tools and Algorithms for the Construction and Analysis of Systems*), **FM** (*Formal Methods*), **NFM** (*NASA Formal Methods*), **ITP** (*Interactive Theorem Proving*), **CPP** (*Certified Programs and Proofs*), **CADE** / **SAT** e **FMCAD** (*Formal Methods in Computer-Aided Design*).
* **Competições Anuais (para benchmarks e ferramentas líderes):** **SV-COMP** (verificação de software), **SMT-COMP** (`Z3`, `cvc5`, `Bitwuzla`), **SAT Competition** (`Kissat`, `CaDiCaL`), **CASC** (`Vampire`, `E Prover`) e **SYNTCOMP** (`Strix`, síntese reativa).
* **A Fronteira IA + Raciocínio Simbólico:** Projetos como **AlphaProof** em **Lean 4** (busca neural filtrada por um núcleo formal que nunca aceita uma prova falsa) e o uso de **verificação formal / *translation validation* como oráculo determinístico** para código gerado ou transpilado por LLMs (e.g., C $\to$ Rust validado por Kani/Alive2) mostram que dominar essas cinco áreas é hoje uma das competências mais duradouras da computação crítica [5, 15, 23].

---

## Referências

* **[1]** *IA159 Formal Verification Methods - Introduction* — IS MUNI — [PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V)
* **[2]** *CS5232: Formal Specification and Design Techniques* (Ilya Sergey) — [Slides PDF](https://ilyasergey.net/CS5232/_static/slides/01-Intro.pdf)
* **[3]** *Theoretical Advances and Emerging Applications in Abstract Interpretation (Dagstuhl Report 23281)* — [PDF](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume13/issue07/23281/DagRep.13.7.66/DagRep.13.7.66.pdf)
* **[4]** *Formal verification* (University of Cambridge / John Harrison) — [PDF](https://www.cl.cam.ac.uk/~jrh13/papers/mark10.pdf)
* **[5]** `hohieuai/awesome-formal-verification` — [GitHub](https://github.com/hohieuai/awesome-formal-verification)
* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[11]** *A gentle introduction to C code verification using the Frama-C platform* — [PDF](https://baptiste-pollien.fr/uploads/frama-c_verification_process.pdf)
* **[12]** *UPPAAL Lec 02 1 Timed Automata* — [YouTube](https://www.youtube.com/watch?v=D2CbYaHjplY)
* **[15]** *Alive2: bounded translation validation for LLVM* — [ResearchGate](https://www.researchgate.net/publication/352535806_Alive2_bounded_translation_validation_for_LLVM)
* **[16]** *Alive2 - LLVM Dev Meeting Slides* (Lopes & Regehr) — [PDF](https://llvm.org/devmtg/2019-10/slides/Lopes-Regehr-Alive2.pdf)
* **[23]** *Lean 4 & Proof Assistants 2026 — mathlib / Rocq* — [Artigo](https://ttlab.hopto.org/blog/culture/2026-05-16-lean-4-proof-assistants-2026-mathlib-rocq-agda-isabelle-fstar-alphaproof-aimo-deep-dive?lang=en)
* **[33]** *Book Review: Program Proofs* (K. Rustan M. Leino / Dafny) — [Formal Methods Europe](https://www.fmeurope.org/2023/11/16/book-review-program-proofs/)
* **[35]** *Introduction to C program proof with Frama-C and its WP plugin* (Allan Blanchard) — [PDF](https://allan-blanchard.fr/publis/frama-c-wp-tutorial-master-en.pdf)
* **[41]** *CS615: Formal Specification and Verification of Programs* (IIT Bombay) — [Curso](https://www.cse.iitb.ac.in/~supratik/courses/cs615/)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)

---

## Navegação

* **Subir:** [Estágio 16: Síntese de Programas e Capstone](./README.md)
* **Anterior:** [03 — cvc5 (SyGuS-IF), Rosette e Impacto da Formulação (`#10578`)](./03-cvc5-sygus-and-rosette-sketching.md)
* **Encerramento do Currículo:** [Syllabus Completo](../../syllabus.md) | [Visão Geral](../../README.md) | [Cronograma de 32 Semanas](../../schedule.md)
