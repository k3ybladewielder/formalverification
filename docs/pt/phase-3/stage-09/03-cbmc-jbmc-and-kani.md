# 03 — BMC Direto em Código: CBMC, JBMC e Kani

[Índice do Estágio 09](./README.md) | [Anterior: 02 — Bounded Model Checking e Indução-k](./02-bounded-model-checking-and-k-induction.md) | [Próximo: 04 — Apalache e SymbiYosys](./04-apalache-and-symbiyosys.md)

---

Verificar um modelo matemático em TLA+ ou NuSMV prova que o *desenho* está certo, mas deixa sempre uma pergunta angustiante: *"E o código real em C, Java ou Rust que vai para produção — tem algum erro de ponteiro, estoiro de inteiro ou acesso fora dos limites do array?"* Um único *integer overflow* em 16 bits num *parser* de pacotes de rede em C pode abrir uma vulnerabilidade crítica de execução remota de código mesmo que o protocolo de alto nível seja perfeito!

Ferramentas modernas de verificação de código — **CBMC** (para C/C++), **JBMC** (para Java) e **Kani** (para Rust) — fecham essa lacuna aplicando **Bounded Model Checking (BMC)** diretamente sobre o código compilado [5]. Em vez de exigir que você reescreva o programa em outra linguagem, elas transformam o seu código em equações lógicas **bit a bit exatas** e usam solucionadores SAT/SMT para testar **todas** as entradas possíveis de uma só vez [5].

---

## Conceitos e Terminologia

### 1. Como Código Imperativo Vira Fórmulas SAT/SMT (Do Zero)
* **Grafo de Fluxo de Controlo (CFG / GOTO-program):** O primeiro passo do CBMC é traduzir o código C (`if`, `for`, `while`, chamadas de função) num grafo simples de blocos básicos e saltos (`GOTO`), inserindo automaticamente checagens ocultas antes de cada operação arriscada (como `assert(idx < len)` antes de ler `buf[idx]`) [5].
* **Desenrolamento de Ciclos (*Loop Unwinding* — `--unwind N`):** Solucionadores SAT/SMT exigem fórmulas **sem ciclos**. Portanto, um laço `for` ou `while` é copiado sequencialmente até $N$ vezes (`if (cond) { corpo; if (cond) { corpo; ... } }`) [5].
* **Asserção de Desenrolamento (`--unwinding-assertions`):** Uma verificação crítica inserida *depois* da $N$-ésima cópia do laço perguntando: *"A condição do laço ainda é verdadeira na iteração $N+1$?"* Se sim, **falha explicitamente** avisando que `--unwind N` foi pequeno demais! Sem esta flag, o CBMC corta o caminho silenciosamente e pode enganar você!
* **Forma SSA (*Static Single Assignment*):** Num programa C, a mesma variável `x` muda de valor várias vezes (`x = x + 1; x = x * 2;`). Na matemática, `x = x + 1` é impossível! A forma **SSA** resolve isso criando uma nova versão numerada a cada escrita: `x_1 = x_0 + 1; x_2 = x_1 * 2;`. Agora tudo vira pura álgebra lógica [5].
* **Codificação *Bit-Accurate* e *Bit-Blasting*:** Em C/Rust, um `uint16_t` não é um inteiro matemático infinito ($\mathbb{Z}$): `65535 + 1` dá **`0`** (*wraparound*)! O CBMC modela cada variável como um vetor exato de 8, 16, 32 ou 64 bits (*bit-vectors*), convertendo somas, *shifts* e complemento para dois em portas lógicas para o SAT (*bit-blasting*) [5].

### 2. O Ecossistema CProver e Rust
* **CBMC (*C Bounded Model Checker*):** Verificador industrial para C/C++ com checagens automáticas para limites de *arrays* (`--bounds-check`), ponteiros (`--pointer-check`), *overflows* com e sem sinal (`--signed-overflow-check`, `--unsigned-overflow-check`), divisão por zero e vazamentos de memória [5].
* **JBMC (*Java Bounded Model Checker*):** Aplica o mesmo motor CProver ao *bytecode* JVM para caçar `NullPointerException`, `ArrayIndexOutOfBoundsException` e violações de asserções Java [5].
* **Kani (AWS / Rust):** Compila o código Rust para a representação intermediária **MIR** do compilador `rustc` e envia para o motor do CBMC, provando ausência de `panic!`, *overflows* e comportamento indefinido dentro de blocos `unsafe` [5].

---

## 1. Passo a Passo: De Código C para SSA e Fórmula SAT

Veja como 4 linhas de C com desvio condicional se transformam em equações SSA dentro do CBMC:

```c
int x = nondet_int();
if (x > 0) {
    x = x - 1;
}
assert(x >= 0);
```

1. **Renomeação SSA (com variável de guarda `cond_1`):**
   * `x_0 = nondet` (entrada simbólica livre: representa todos os $2^{32}$ inteiros `int32` de uma vez!)
   * `cond_1 = (x_0 > 0)`
   * `x_1 = x_0 - 1`
   * `x_2 = cond_1 ? x_1 : x_0` *(função $\phi$ / multiplexador que junta os dois ramos do `if`!)*
2. **Negação da Asserção para o SAT ($\text{Programa} \land \neg \text{Assert}$):**
   $$\Phi \equiv (\text{cond}_1 \leftrightarrow (x_0 > 0)) \land (x_1 = x_0 - 1) \land (x_2 = \text{ite}(\text{cond}_1, x_1, x_0)) \land \neg(x_2 \ge 0)$$
   * *Resultado no SAT/SMT:* **SAT!** O solucionador encontra `x_0 = -1` (pois `cond_1 = false`, logo `x_2 = -1`, violando `x_2 >= 0`)! Se adicionarmos `__CPROVER_assume(x >= 0);` no início, $\Phi$ vira **UNSAT** (`VERIFICATION SUCCESSFUL`) para **todos** os $2^{31}$ inteiros não-negativos em milissegundos!

```mermaid
flowchart LR
    C["Código C + assume / assert"] -->|"Front-end"| CFG["GOTO-Program + Checks Implícitos"]
    CFG -->|"--unwind N (+ --unwinding-assertions)"| UNW["Grafo Acíclico Desenrolado"]
    UNW -->|"Static Single Assignment (x_0, x_1...)"| SSA["Equações SSA (C ∧ ¬P)"]
    SSA -->|"Bit-Vectors / Bit-Blasting"| SAT["Solucionador SAT / SMT"]
    SAT -->|"SAT"| CE["Contraexemplo Concreto (Valores + Linha a Linha)"]
    SAT -->|"UNSAT"| OK["VERIFICATION SUCCESSFUL"]
```

---

## 2. O Perigo Real de `--unwind` Enganoso vs. `--unwinding-assertions`

Antes de testar um *parser* real, veja a armadilha mais perigosa do CBMC num programa C de 10 linhas:

```c
/* loop_trap.c — Bug escondido na iteração 4! */
#include <assert.h>

int main(void) {
    int sum = 0;
    for (int i = 0; i < 5; i++) {
        sum += i;
        if (i == 4) {
            assert(0); /* BUG REAL na iteração i = 4! */
        }
    }
    return 0;
}
```

Execute **sem** `--unwinding-assertions` usando um limite pequeno `--unwind 3`:
```bash
cbmc loop_trap.c --unwind 3
```
**Saída enganosa do CBMC:**
```text
** Results:
[main.assertion.1] line 9 assertion 0: SUCCESS

** 0 of 1 failed (1 iterations)
VERIFICATION SUCCESSFUL
```
**Por que disse `VERIFICATION SUCCESSFUL` tendo um `assert(0)` óbvio?!** Porque com `--unwind 3`, o CBMC desenrolou apenas `i = 0, 1, 2`. Ao chegar em `i = 3 < 5`, como não havia mais cópias do laço e `--unwinding-assertions` estava desligado, o CBMC assumiu silenciosamente `assume(false)` para qualquer caminho além da 3.ª volta — **cortando e ignorando o bug em `i = 4`**!

Agora execute **com `--unwinding-assertions`**:
```bash
cbmc loop_trap.c --unwind 3 --unwinding-assertions
```
**Saída segura do CBMC:**
```text
** Results:
[main.assertion.1] line 9 assertion 0: SUCCESS
[main.unwind.0] line 6 unwinding assertion loop 0: FAILURE

VERIFICATION FAILED
```
A asserção de desenrolamento (`unwinding assertion`) **falhou imediatamente**, avisando que `--unwind 3` foi insuficiente! Aumentando para `--unwind 6 --unwinding-assertions`, o laço termina naturalmente antes do limite e o CBMC revela o bug real `[main.assertion.1] ... FAILURE`!

---

## 3. Exemplo Real no CBMC: *Parser* de Pacotes com *Integer Overflow* e *Out-of-Bounds*

```c
/* packet_parser.c */
#include <stdint.h>
#include <stddef.h>

uint16_t nondet_uint16(void);
uint8_t  nondet_uint8(void);
void __CPROVER_assume(int cond);

#define MAX_BUF 16

int parse_packet(const uint8_t *buf, size_t len) {
    if (len < 4) return -1;

    /* Lê payload_len em big-endian (2 primeiros bytes) */
    uint16_t payload_len = ((uint16_t)buf[0] << 8) | buf[1];
    uint16_t header_len  = 4;

    /* BUG SUTIL: Em uint16_t, se payload_len = 65532 (0xFFFC),
       65532 + 4 sofre wraparound para 0! */
    uint16_t total_len = payload_len + header_len;

    if (total_len > len) return -1; /* Passa porque 0 <= len! */

    uint32_t checksum = 0;
    for (size_t i = 0; i < payload_len; i++) {
        checksum += buf[header_len + i]; /* Lê muito além de MAX_BUF! */
    }
    return (int)checksum;
}

int main(void) {
    uint8_t buf[MAX_BUF];
    size_t len = nondet_uint8();
    __CPROVER_assume(len <= MAX_BUF);

    for (size_t i = 0; i < MAX_BUF; i++) {
        buf[i] = nondet_uint8();
    }

    parse_packet(buf, len);
    return 0;
}
```

Executando com todas as checagens ativas:
```bash
cbmc packet_parser.c \
  --bounds-check --pointer-check --signed-overflow-check \
  --unsigned-overflow-check --unwind 17 --unwinding-assertions
```
O CBMC encontra em segundos exatamente a combinação que testes manuais quase nunca acertam:
* `buf[0] = 0xFF, buf[1] = 0xFC` (`payload_len = 65532`), `len = 4`: `65532 + 4` estoura `uint16_t` virando `0 <= 4`, falhando `--unsigned-overflow-check`, `--bounds-check` em `buf[header_len + i]` e a *unwinding assertion* do laço!
* **Correção:** substituir a soma perigosa por uma subtração segura após checar `len >= header_len`: `if (payload_len > len - header_len) return -1;` — após o que o CBMC prova `VERIFICATION SUCCESSFUL` para todas as entradas até `MAX_BUF`!

---

## 4. Kani (Rust) e JBMC (Java)

Embora Rust garanta segurança de memória no código seguro, código Rust ainda pode sofrer `panic!` (índice inválido, `unwrap()` ou *overflow* em debug) e contém blocos **`unsafe`** com ponteiros brutos onde o compilador confia no programador.

O **Kani** (mantido pela AWS para verificar projetos como o *hypervisor* Firecracker e a biblioteca padrão do Rust) traduz o **MIR** de Rust diretamente para o motor do CBMC [5]:

```rust
// src/lib.rs — Proof Harness no Kani com entradas simbólicas e bloco unsafe
#[cfg(kani)]
mod verification {
    unsafe fn read_unaligned_byte(ptr: *const u8, idx: usize) -> u8 {
        *ptr.add(idx)
    }

    #[kani::proof]
    #[kani::unwind(9)]
    fn verify_safe_buffer_read() {
        let len: usize = kani::any();     // Qualquer usize de 64 bits!
        kani::assume(len <= 8);           // Restringe ao tamanho do buffer

        let buf: [u8; 8] = kani::any();   // Todos os 2^64 conteúdos possíveis
        let idx: usize = kani::any();

        if idx < len {
            let val = unsafe { read_unaligned_byte(buf.as_ptr(), idx) };
            assert!(val == buf[idx]);
        }
    }
}
```

Execute com `cargo kani` (no Kani, `#[kani::unwind(N)]` já habilita automaticamente *unwinding assertions* por padrão!). Se removermos o `if idx < len`, o Kani aponta imediatamente a falha de acesso fora dos limites dentro do bloco `unsafe`! Já no ecossistema JVM, o **JBMC** lê `.class` ou `.jar` diretamente e checa exceções em runtime usando exatamente o mesmo fluxo GOTO $\to$ SSA $\to$ SAT [5].

---

## 5. Armadilhas Críticas

1. **Rodar CBMC sem `--unwinding-assertions`:** Nunca confie num `VERIFICATION SUCCESSFUL` do CBMC sem `--unwinding-assertions` ativo (a menos que tenha provado manualmente que o laço nunca excede `N` iterações) [5].
2. **Assumir `false` por acidente (`__CPROVER_assume` / `kani::assume`):** Se você escrever `kani::assume(x > 10); kani::assume(x < 5);`, o conjunto de execuções válidas fica **vazio** e qualquer `assert!` passa por vacuidade! Use `--cover location` no CBMC ou `kani::cover!` no Kani para garantir que o código após os `assume`s é realmente alcançável.
3. **Explosão de *Bit-Blasting* em Criptografia/Multiplicação:** Multiplicar dois inteiros simbólicos de 64 bits ou rodar SHA-256 em SSA gera milhões de cláusulas SAT. Isole essas funções com *stubs* simbólicos durante a verificação de fluxo de controlo.

---

## 6. Roteiro de Laboratório (Semana 18 — Parte 2)

Baseado no roteiro da Semana 18 [5]:

1. **CBMC em C:**
   * Compile e teste `loop_trap.c` com `--unwind 3` (sem e com `--unwinding-assertions`) para comprovar na prática a diferença entre truncamento silencioso e falha segura.
   * Rode `packet_parser.c` no CBMC, leia o contraexemplo gerado (`buf[0]=255, buf[1]=252`), corrija usando `payload_len > len - header_len` e alcance `VERIFICATION SUCCESSFUL`.
2. **Kani em Rust:**
   * Instale o Kani (`cargo install --locked kani-verifier && cargo kani setup`).
   * Execute `cargo kani` no *harness* com `kani::any()` e `unsafe`; em seguida remova a guarda `if idx < len` para observar o Kani detetar *dereference failure* / *out-of-bounds* em código `unsafe` [5].

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub (documentação e ecossistema CBMC, JBMC e Kani).

---

## Navegação

* **Topo:** [Índice do Estágio 09](./README.md)
* **Anterior:** [02 — Bounded Model Checking e Indução-k](./02-bounded-model-checking-and-k-induction.md)
* **Próximo:** [04 — Apalache (TLA+ Simbólico) e Fronteira RTL com SymbiYosys](./04-apalache-and-symbiyosys.md)
