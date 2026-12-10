# 04 — Fronteiras: *Kernels* de GPU e Transpilações Assistidas por LLMs

[Índice do Estágio 14](./README.md) | [Anterior: 03 — Alive2: *Bounded Translation Validation* na Prática](./03-alive2-bounded-translation-validation.md) | [Próxima Fase: Estágio 15 — Síntese Reativa (LTL, GR(1) e Strix) →](../../phase-6/stage-15/README.md)

---

Até aqui, aplicamos a verificação de equivalência a circuitos digitais combinacionais (Estágio 13) e a otimizações escalares de compiladores de CPU como CompCert e Alive2 (Estágio 14). Hoje, porém, duas fronteiras destacadas no currículo [5, 15] estão levando *translation validation* e equivalência semântica muito além dos compiladores tradicionais:

1. **Equivalência estática para *kernels* paralelos de GPU (SIMT/SIMD):** provar que um *kernel* CUDA/Triton altamente paralelizado calcula exatamente a mesma função que um laço sequencial simples em Python ou C [15].
2. **Oráculo determinístico para transpilações geradas por LLMs:** usar verificadores de equivalência e *translation validation* para certificar automaticamente código traduzido por Grandes Modelos de Linguagem (por exemplo, migrar código legado em **C** para **Rust**) [5, 15].

---

## Conceitos e Terminologia

### 1. Modelo de Execução e Memória em GPUs
* **SIMT (*Single Instruction, Multiple Threads*):** Paradigma de execução usado por GPUs modernas em que **milhares de *threads* executam exatamente o mesmo código de função (*kernel*) ao mesmo tempo**, diferenciando-se apenas pelas suas coordenadas de índice (`threadIdx`, `blockIdx`) [15]. Na prática do hardware, as *threads* são agrupadas em conjuntos de 32 (chamados ***warps*** na NVIDIA) que marcham em conjunto.
* **Memória Hierárquica de GPU:** Ao contrário da RAM plana vista pelo C sequencial básico, uma GPU divide a memória em camadas de velocidade e escopo distintos: **registradores privados** (visíveis só por 1 *thread*), ***shared memory*** (memória SRAM ultrarrápida compartilhada apenas entre *threads* do mesmo bloco) e **memória global** (VRAM grande, lenta e visível a todo o grid) [15].
* **Barreira de Sincronização (`__syncthreads()`):** Ponto de parada obrigatório onde todas as *threads* de um bloco esperam umas pelas outras antes de prosseguir, garantindo que escritas feitas na *shared memory* antes da barreira estejam visíveis para leituras após a barreira.
* ***Data Race* (Condição de Corrida):** Erro de concorrência em que duas *threads* diferentes acessam exatamente o mesmo endereço de *shared* ou *global memory* sem uma barreira (`__syncthreads()`) ou operação atômica separando os acessos, e **pelo menos um dos acessos é uma escrita**. Em GPU, *data races* tornam o resultado dependente da ordem imprevisível em que os *warps* são escalonados pelo hardware.

### 2. Transpilação por LLMs e Oráculos Determinísticos
* **Transpilação Assistida por LLMs:** Uso de modelos de linguagem (LLMs) para traduzir ou modernizar código entre linguagens — por exemplo, converter uma base legada em **C** para **Rust**, ou reescrever um algoritmo sequencial em **CUDA/LLVM IR** otimizado [5, 15].
* **Oráculo Formal Determinístico:** Como LLMs são modelos probabilísticos, eles podem produzir traduções que **compilam sem erros e passam nos testes unitários**, mas escondem bugs sutis em casos extremos (`INT_MIN`, vetores de tamanho 0, *aliasing* de ponteiros ou *overflow*). Um verificador de equivalência (ou *translation validation* via Alive2/SMT) atua como juiz matemático determinístico: ou prova $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$, ou devolve um contraexemplo concreto ao LLM [5, 15].

---

## 1. Desafios de Equivalência em *Kernels* de GPU vs. Código Sequencial

Considere uma operação central em computação científica e inferência de IA: somar os elementos de um vetor em árvore (**redução paralela**) ou multiplicar matrizes usando blocos (*tiling*) em *shared memory*.

Em **C sequencial ($P_{\text{seq}}$)**, escreveríamos apenas um laço simples sobre 256 elementos:
```c
// Referencia sequencial simples e facil de auditar
int seq_sum(const int* in) {
    int acc = 0;
    for (int i = 0; i < 256; i++) {
        acc += in[i];
    }
    return acc;
}
```

Agora compare com a versão paralela em **CUDA/SIMT ($P_{\text{gpu}}$)** rodando 256 *threads* simultâneas dentro de um mesmo bloco usando *shared memory*:

```c
// Reducao paralela em GPU com Shared Memory e barreiras
__global__ void gpu_sum(const int* in, int* out) {
    __shared__ int sdata[256];
    int tid = threadIdx.x;        // Cada thread (0..255) recebe seu indice proprio
    sdata[tid] = in[tid];         // Carga paralela para a SRAM compartilhada
    __syncthreads();              // BARREIRA 1: todas as 256 threads devem terminar a carga!

    // Passo de reducao em arvore (stride = 128, 64, 32, ..., 1)
    for (int stride = 128; stride > 0; stride >>= 1) {
        if (tid < stride) {
            sdata[tid] += sdata[tid + stride];
        }
        __syncthreads();          // BARREIRA 2: evita data race entre iteracoes da arvore!
    }

    if (tid == 0) out[0] = sdata[0];
}
```

Por que um verificador escalar de CPU (como o Alive2 padrão) **não** consegue provar sozinho que `gpu_sum` equivale a `seq_sum`? Há **quatro desafios estruturais** [15]:

1. **Ausência de *Data Races* como Pré-Requisito Obrigatório:** Trace passo a passo o que acontece na redução acima se um programador esquecer a **Barreira 1** (`__syncthreads()`) logo após `sdata[tid] = in[tid];`, supondo `in[0] = 10` e `in[128] = 20`:

| Passo | Execução A (Sortuda — Sem Race Visível) | Execução B (Bug Silencioso em Produção) |
| :---: | :--- | :--- |
| **1** | `tid = 128` grava `sdata[128] = 20` | `tid = 0` grava `sdata[0] = 10` |
| **2** | `tid = 0` grava `sdata[0] = 10` | `tid = 0` **lê `sdata[128]`** (ainda tem lixo `999`!) |
| **3** | `tid = 0` lê `sdata[128]` (`20`) e soma `10 + 20 = 30` | `tid = 128` grava `sdata[128] = 20` (tarde demais!) |
| **Resultado** | `30` (teste unitário passa!) | **`1009` (corrupção silenciosa!)** |

   Por isso, um verificador formal de GPU precisa **primeiro provar ausência de *data races*** entre cada par de barreiras para todo escalonamento possível!
2. **Mapeamento Espacial vs. Temporal:** Em `seq_sum`, uma única *thread* executa `i = 0, 1, ..., 255` no tempo. Em `gpu_sum`, 256 *threads* executam em paralelo e combinam pares em árvore binária. A prova de equivalência precisa relacionar invariantes de memória nas barreiras, em vez de comparar linha por linha.
3. **Semântica de Memória Hierárquica e *Barrier Divergence*:** O modelo formal precisa separar espaços de endereçamento (`global`, `shared`, `local` privado) e garantir ainda que nenhuma barreira `__syncthreads()` fique dentro de um `if` que algumas *threads* do bloco executam e outras pulam (o que causaria *deadlock* no hardware!).
4. **Não-Associatividade de Ponto Flutuante:** Se trocarmos `int` por `float`/`bf16` (comum em *kernels* de ML), a soma em árvore paralela `(a+b)+(c+d)` produz arredondamentos IEEE-754 ligeiramente diferentes da soma sequencial `((a+b)+c)+d`, exigindo equivalência módulo tolerância numérica ou reescrita para aritmética exata.

```mermaid
flowchart LR
    Seq["Especificacao Sequencial P_seq (Lacos Simples)"] --> EqCheck["Verificador de Equivalencia GPU"]
    Kernel["Kernel GPU P_gpu (SIMT + Shared Mem + Barreiras)"] --> RaceCheck{"Livre de Data Races e Divergencia de Barreira?"}
    RaceCheck -->|"Nao"| RaceCEX["Contraexemplo: Threads t1 e t2 colidem no mesmo endereco"]
    RaceCheck -->|"Sim"| EqCheck
    EqCheck -->|"Mapeia Iteracoes <-> ThreadIdx em SMT"| Verdict{"Equivalente para todo Grid e Entrada?"}
    Verdict -->|"UNSAT (Provado)"| Ok["Kernel Certificado contra P_seq"]
    Verdict -->|"SAT (Contraexemplo)"| Bug["Erro de Indice / Borda / Barreira Ausente"]
```

---

## 2. *Translation Validation* como Oráculo Determinístico para Transpilações C $\to$ Rust via LLMs

Imagine uma equipe modernizando um módulo crítico legado de **C** (com ponteiros crus e risco de *buffer overflows*) para **Rust** usando um LLM [5, 15]. O LLM lê a função C, gera código Rust idiomático, o `rustc` compila sem *warnings* e os 15 testes unitários da suíte passam. **Podemos enviar para produção?** Não! LLMs são modelos probabilísticos e erram exatamente nos casos de borda que testes manuais esquecem:
* Em C, *signed overflow* é UB; em Rust, `a + b` faz *panic* em *debug* e *wrapping* modular em *release* (`wrapping_add` vs. `checked_add`);
* Um deslocamento `x >> (32 - n)` com `n = 0` é UB em C, *panic* em Rust *debug* e mascarado em Rust *release*;
* Um laço `for (i = 0; i <= n; i++)` em C vira facilmente `0..n` (erro *off-by-one*!) quando o LLM transcreve rápido.

### O Ciclo Neuro-Simbólico (*LLM + Translation Validation*)
Como **tanto o Clang (C/C++) quanto o `rustc` (Rust) compilam para a mesma representação intermediária — LLVM IR** [15] —, podemos acoplar o LLM a um validador de equivalência em ciclo fechado (arquitetura neuro-simbólica) [5, 15]:

```mermaid
flowchart TD
    Src["Codigo Legado P_src (C)"] --> LLM["LLM Tradutor (C -> Rust)"]
    LLM --> Cand["Candidato P_tgt (Rust)"]
    Src --> ClangIR["Clang -> LLVM IR (@src)"]
    Cand --> RustcIR["rustc -> LLVM IR (@tgt)"]
    ClangIR --> TV["Oraculo Deterministico (Alive2 / SMT)"]
    RustcIR --> TV
    TV -->|"Refinamento Provado (UNSAT)"| Accept["Traducao Certificada e Aceita!"]
    TV -->|"Contraexemplo Concreto (SAT)"| Feedback["Envia contraexemplo exato ao LLM (ex: n = 0 ou x = INT_MIN)"]
    Feedback --> LLM
```

### Exemplo Passo a Passo 1: Erro de Deslocamento em Rotação C $\to$ Rust
Suponha que o código legado em C calcula a rotação de bits à esquerda:

```c
// C original (P_src)
uint32_t rotl32(uint32_t x, uint32_t n) {
    return (x << n) | (x >> (32 - n));
}
```
Um LLM traduz literalmente para Rust:
```rust
// Traducao candidata gerada pelo LLM (P_tgt)
pub fn rotl32(x: u32, n: u32) -> u32 {
    (x << n) | (x >> (32 - n))
}
```
Veja o que o oráculo determinístico (LLVM IR + Alive2/SMT) descobre imediatamente:
1. Para `n = 0`: em C/LLVM IR, `32 - 0 = 32` e `lshr i32 %x, 32` gera **`poison`** (pois deslocar $\ge$ 32 bits em `i32` é inválido em LLVM IR). Em Rust compilado com verificações de *overflow*, `x >> 32` gera *panic* (*trap*).
2. Se o contrato desejado era suportar `n = 0` retornando `x` (ou restringir `0 < n < 32`), o oráculo retorna ao LLM o contraexemplo concreto **`n = 0`**!
3. O LLM corrige na iteração seguinte usando o método nativo seguro de Rust:
```rust
pub fn rotl32(x: u32, n: u32) -> u32 {
    x.rotate_left(n)
}
```
Em seguida, o `rustc` baixa `x.rotate_left(n)` para o intrínseco `@llvm.fshl.i32` no LLVM IR, e o oráculo verifica o refinamento para todo `(x, n)` dentro da pré-condição em milissegundos, aceitando a tradução com garantia matemática [5, 15]!

### Exemplo Passo a Passo 2: A Armadilha de `INT_MIN` em `abs(int x)`
Considere outro caso clássico em transpilações C $\to$ Rust:
* **Em C:** `int abs_val(int x) { return x < 0 ? -x : x; }`. Quando `x = INT_MIN` (`-2147483648`), `-x` não cabe em `int32` positivo (`2147483648 > INT_MAX`) e dispara **UB** em C.
* **Em Rust:** Se o LLM traduzir como `x.abs()`, em modo *debug* ocorre *panic* para `x = i32::MIN`, mas em modo *release* retorna `i32::MIN` (com *wrap*); já `x.wrapping_abs()` retorna sempre `i32::MIN` sem *panic*; e `x.checked_abs()` retorna `Option<i32>`.
* Ao validar a transpilação via SMT/`alive-tv`, o oráculo explicita se a pré-condição `x != INT_MIN` precisa ser adicionada à assinatura Rust (ou se o comportamento de retorno em `INT_MIN` refina o UB de C), impedindo que uma diferença silenciosa entre *debug* e *release* passe despercebida!

### Roteiro Prático de Integração em Pipeline (LLM + Oráculo Formal)
Ao montar um fluxo automatizado de migração C $\to$ Rust assistido por LLMs [5, 15], quatro regras garantem confiabilidade:
1. **Decomposição por Função Pura / Bloco Limitado:** Extraia funções pequenas ou laços com limite fixo para que o verificador SMT/Alive2 responda em segundos sem *timeout*.
2. **Alinhamento Explícito de Contratos de Linguagem:** Documente pré-condições de *overflow* e *aliasing* (em Rust, `&mut` garante ausência de *aliasing*; em C, ponteiros podem sobrepor sem `restrict`).
3. **Retroalimentação com Contraexemplos Reais:** Nunca peça ao LLM *"tente de novo porque falhou"*; entregue exatamente o vetor contraexemplo encontrado pelo Z3 (`n = 0`, `x = -2147483648`).
4. **Escalonamento para Verificadores Dedutivos quando Houver Laços Ilimitados:** Se uma função possui laços de tamanho arbitrário ou estruturas dinâmicas fora do escopo *bounded*, combine a validação com provas dedutivas da Fase 2 (como **Verus** ou **Creusot** em Rust) [5].

---

## 3. Limitações Atuais e Rigor Científico

Para manter clareza sobre o estado da arte atual sem exageros [5, 15]:
1. **Diferenças de Semântica de Front-End (C vs. Rust):** Como C trata *signed overflow* como UB e Rust trata como *panic* (*debug*) ou *wrap* (*release*), comparar LLVM IR de C contra LLVM IR de Rust exige alinhar explicitamente essas pré-condições (por exemplo, assumindo ausência de *overflow* na entrada de C ou usando operações explícitas em Rust).
2. **Laços Não-Limitados e Ponteiros Complexos:** Assim como no Alive2 padrão, validação *bounded* não prova equivalência para laços de tamanho arbitrário sem invariantes relacionais (onde métodos dedutivos da Fase 2 — como Verus, Creusot ou Rocq — complementam o fluxo) [5, 15].
3. **Ponto Flutuante em GPUs:** Em *kernels* numéricos, provar igualdade exata bit a bit quando há reordenação paralela de `float`/`bf16` nem sempre é possível devido ao arredondamento IEEE-754 — exigindo verificação módulo tolerância numérica ou reescrita para aritmética inteira/fixa quando aplicável.
4. **Erros de Borda em *Tiling* (Exemplo Prático):** Numa multiplicação de matrizes com blocos $16 \times 16$, se a matriz tem dimensão $N = 30$ (não múltipla de 16), *threads* da borda (`tid >= 30`) acessam fora do vetor se faltarem guardas `if (idx < N)`. Como testes de demonstração costumam usar potências de 2 ($N = 32, 64, 1024$), apenas verificação simbólica paramétrica em $N$ captura esses erros antes de ir à produção [15].

---

## Síntese e Fecho da Fase 5 (Semana 28)

| Pilar da Fase 5 | Relação Verificada | Motor / Ferramenta Central | O Que Garante |
| :--- | :--- | :--- | :--- |
| **CEC e Simulação Ternária (Estágio 13)** | $P_n \Leftrightarrow P_0$ | *Miter* $\to$ SAT / AIG *fraiging* / STE `{0, 1, X}` | Equivalência exata de circuitos combinacionais [4] |
| **SEC (Estágio 13)** | $\Box(\lambda_1 = \lambda_2)$ | Máquina produto $M_1 \times M_2$ e bissimulação $R$ | Base teórica para circuitos com *flip-flops* [4] |
| **Compilação Certificada (Estágio 14)** | Diagramas de simulação | **CompCert** e **CertiCoq** (Rocq) | Prova universal para *todo* programa válido [15] |
| ***Translation Validation* (Estágio 14)** | Refinamento $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ | **Alive2** (`alive-tv`, `opt -tv`, `clang -tv`) + Z3 | Auditoria automática de passes LLVM, GPUs e LLMs [5, 15, 16] |

Com este módulo, você concluiu integralmente o pilar de **Verificação de Equivalência** [4, 15]:
* Em **hardware combinacional (Estágio 13)**, a equivalência é simétrica ($P_n \Leftrightarrow P_0$), decidível via circuito *miter* + SAT/AIG *fraiging* e escalável via simulação simbólica ternária $\{0, 1, X\}$ e STE [4].
* Em **hardware sequencial (Estágio 13)**, a equivalência com *flip-flops* e *retiming* vira segurança ($\Box(\lambda_1 = \lambda_2)$) sobre a máquina produto $M_1 \times M_2$ e relação de bissimulação $R$ — respeitando a calibração documental que direciona a engenharia prática para compiladores [4, 15].
* Em **software e fronteiras modernas (Estágio 14)**, igualdade booleana evolui para **refinamento assimétrico ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)** para acomodar UB, `undef`, `poison` e `freeze` — garantida *a priori* por compiladores certificados (**CompCert**, **CertiCoq**) ou verificada automaticamente por passe em SMT no **Alive2** (`alive-tv`, `opt -tv`, `clang -tv`), fundamentando hoje a certificação de *kernels* de GPU e transpilações geradas por LLMs [5, 15, 16, 52].

---

## Laboratório Conceitual de Fecho (Semana 28 — Parte 3)

1. **Auditoria de *Race* em GPU:** Identificar no código `gpu_sum` apresentado na Seção 1 o que ocorre se a **Barreira 2** (dentro do laço `for`) for removida enquanto a Barreira 1 permanece. Construir uma tabela de escalonamento com duas *threads* (`tid = 0` e `tid = 64`) mostrando como a leitura da iteração `stride = 64` pode colidir com a escrita da iteração `stride = 128`.
2. **Prototipagem do Ciclo C $\to$ Rust com `alive-tv`:** Escrever uma função C pequena de saturação/rotação de bits (`clamp` ou `rotl32`), compilar para `.ll` com `clang -O1 -emit-llvm -S`, fazer o mesmo com uma tradução Rust via `rustc --emit=llvm-ir`, e comparar os dois pares de função (alinhando assinaturas e pré-condições de *overflow*) no `alive-tv` para inspecionar na prática um fluxo neuro-simbólico determinístico [5, 15].
3. **Revisão Global da Fase 5:** Verificar se todos os itens do checklist dos Estágios 13 e 14 foram concluídos antes de iniciar a **Fase 6 (Síntese Formal e Projeto Integrador)**.
   * *Checklist rápido:* Você consegue explicar do zero a diferença entre *miter* combinacional (`UNSAT`), abstração ternária (`{0, 1, X}`), bissimulação sequencial ($M_1 \times M_2$), refinamento assimétrico ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$), `undef` vs. `poison` vs. `freeze` e diagramas de simulação do CompCert?
   * *Próximo salto:* Na Fase 6, em vez de comparar duas versões existentes ($P_0$ e $P_n$), aprenderemos como **gerar código ou controladores automaticamente a partir da especificação** (Síntese Reativa e SyGuS), fechando o ciclo completo da verificação formal!

---

## Referências

* **[4]** John Harrison, *Formal Verification* (Notas de Cambridge).
* **[5]** `hohieuai/awesome-formal-verification` (Panorama de ferramentas e convergência neuro-simbólica).
* **[15]** Nuno P. Lopes et al., *Alive2: Bounded Translation Validation for LLVM* (CompCert, CertiCoq, equivalência de *kernels* de GPU e validação de transpilações).
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides*.

---

## Navegação

* **Acima:** [Índice do Estágio 14](./README.md)
* **Anterior:** [03 — Alive2: *Bounded Translation Validation* na Prática](./03-alive2-bounded-translation-validation.md)
* **Próxima Fase:** [Estágio 15: Síntese Reativa (LTL, GR(1) e Strix) →](../../phase-6/stage-15/README.md)
