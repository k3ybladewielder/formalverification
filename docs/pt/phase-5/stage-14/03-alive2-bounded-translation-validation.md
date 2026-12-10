# 03 — Alive2: *Bounded Translation Validation* na Prática

[Índice do Estágio 14](./README.md) | [Anterior: 02 — Semântica do LLVM IR: UB, `undef`, `poison` e Refinamento](./02-llvm-ir-ub-undef-poison.md) | [Próximo: 04 — Fronteiras: *Kernels* de GPU e Transpilações Assistidas por LLMs](./04-gpu-kernels-and-llm-transpilation.md)

---

Vimos no módulo `02` que a semântica real do LLVM IR (`UB`, `undef`, `poison`, `freeze`) é cheia de armadilhas que enganam facilmente programadores experientes de C++. Fazer testes unitários não resolve, porque bugs de compilador muitas vezes só aparecem para uma única combinação de entrada (como `%x = INT_MAX` ou `%b = poison`) [15, 16].

Desenvolvido por Nuno Lopes, John Regehr e colaboradores, o **Alive2** transforma essa semântica formal num verificador automático de botão único [15, 16, 52]. Em vez de provar o código C++ do LLVM inteiro em Rocq, o Alive2 realiza ***Bounded Translation Validation***: lê a função original (`@src`) e a otimizada (`@tgt`), desenrola eventuais laços até um limite finito, codifica memória e refinamento em **Z3** e — em segundos — ou prova que o par é válido dentro do limite, ou imprime o contraexemplo exato que quebra a compilação [15, 16, 52].

---

## Conceitos e Terminologia

### 1. Modos de Operação do Alive2
* **`alive-tv` (*Standalone Translation Validator*):** Ferramenta de linha de comando que recebe dois arquivos LLVM IR (`src.ll` e `tgt.ll`), ou um único arquivo `.ll` contendo as funções `@src` e `@tgt`, e verifica automaticamente $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$ [15, 16].
* **`opt -tv` (`opt -load-pass-plugin=... -passes=tv`):** Carrega o Alive2 como *plugin* dentro do otimizador oficial do LLVM (`opt`), interceptando cada passe (como `instcombine`, `gvn` ou toda a cadeia `-O2`) e validando `(antes, depois)` em tempo real [15].
* **`clang -tv`:** Modo integrado ao compilador Clang (via wrapper ou `-fpass-plugin`) para auditar compilações reais de programas em C/C++ [15].

### 2. Escopo *Bounded* e Modelo de Memória
* **Desenrolamento Limitado (*Bounded Unrolling*):** Como verificar equivalência para laços `for`/`while` de iterações ilimitadas é indecidível no caso geral, o Alive2 desenrola cada ciclo um número finito configurável de vezes (flags `--src-unroll=N` e `--tgt-unroll=N`), análogo ao *Bounded Model Checking* (Estágio 9) [15, 52].
* **Modelo de Memória Finita do Alive2:** Otimizações reais eliminam `load`/`store` redundantes e promovem ponteiros. Para validá-las, o Alive2 modela um conjunto finito de blocos de memória lógicos (variáveis globais, alocações `alloca` na pilha e `malloc` no *heap*), rastreando **proveniência do ponteiro** (*pointer provenance* — a qual bloco aquele ponteiro pertence), tamanho do bloco, estado vivo/liberado (`free`), alinhamento e conteúdo byte a byte em arranjos SMT [15, 52].

---

## 1. Como o Alive2 Codifica Memória, Ciclos e Refinamento no Z3

Quando executamos `alive-tv`, o motor traduz o par `@src` / `@tgt` para uma fórmula SMT em quatro etapas [15, 16, 52]:

```mermaid
flowchart LR
    IR["LLVM IR: @src e @tgt (.ll)"] --> Unroll["1. Desenrolamento Limitado de Lacos (Bounded)"]
    Unroll --> Sym["2. Codificacao: (val, np) + UB + Blocos de Memoria"]
    Sym --> Ref["3. Negacao do Refinamento: neg(Ptgt <= Psrc)"]
    Ref --> Z3["4. Solucionador SMT (Z3)"]
    Z3 -->|"UNSAT"| OK["Transformation seems to be correct!"]
    Z3 -->|"SAT"| Bug["Contraexemplo: Entradas + Memoria + poison / UB"]
```

1. **Desenrolamento Limitado:** Se houver laços, o Alive2 replica o corpo do laço $k$ vezes e assume que caminhos que ultrapassem $k$ iterações são bloqueados pela condição de contorno (não falham dentro do limite $k$).
2. **Codificação de Valores e Memória Finita:** Cada registrador vira `(val, np)`. Cada ponteiro vira um par `(bid, offset)` (identificador do bloco de memória + deslocamento), permitindo ao Z3 checar com exatidão se um `load`/`store` acessou fora dos limites ou após `free` (disparando `src_ub` / `tgt_ub`).
3. **Montagem da Fórmula de Refinamento:** O Alive2 constrói a fórmula que vimos no módulo `02`:

$$\Phi_{\text{ref}} \triangleq \neg \text{src\_ub} \implies \Big( \neg \text{tgt\_ub} \;\land\; \text{mem\_eq}(M_{\text{src}}, M_{\text{tgt}}) \;\land\; \big(\text{src\_np} \implies (\text{tgt\_np} \land \text{src\_val} = \text{tgt\_val})\big) \Big)$$

> **Como ler em português:** "Para todo vetor de entrada e estado inicial de memória, se a versão fonte não disparar UB imediato, então a versão alvo também não dispara UB, deixa a memória idêntica e devolve um valor equivalente sempre que a fonte não era `poison`."
> * **Exemplo concreto:** Se `@src` grava `5` no endereço `%p` e retorna `5`, e `@tgt` elimina a leitura redundante retornando `5` direto, `mem_eq` exige que o `store 5` em `%p` ainda aconteça em `@tgt`, e `src_val = tgt_val` confirma que ambos retornam `5`.

4. **Negação para Z3 ($\neg \Phi_{\text{ref}}$):** Assim como no circuito *miter* do Estágio 13, o Alive2 pede ao Z3 para tentar satisfazer **a negação** de $\Phi_{\text{ref}}$:
   * Se **UNSAT**: não existe nenhum estado que quebre o refinamento dentro do limite $\to$ `Transformation seems to be correct!`
   * Se **SAT**: o Z3 encontrou um modelo concreto que refuta a otimização e o Alive2 traduz esse modelo de volta para valores LLVM IR legíveis!

---

## 2. Quatro Arquivos `.ll` Completos e Executáveis no `alive-tv`

Abaixo estão **4 exemplos completos** prontos para salvar em arquivos `.ll` e rodar com `alive-tv`: 1 otimização válida e 3 *miscompilations* clássicas (incluindo correção com `freeze`) [15, 16].

### Caso 1: Otimização Válida (*Strength Reduction* com `nsw`)
Salve como `valid_strength.ll`:

```llvm
; valid_strength.ll — Substituir (x * 2) com nsw por (x << 1) com nsw e valido
define i32 @src(i32 %x) {
  %r = mul nsw i32 %x, 2
  ret i32 %r
}

define i32 @tgt(i32 %x) {
  %r = shl nsw i32 %x, 1
  ret i32 %r
}
```

Execução e saída explicada:
```bash
alive-tv valid_strength.ll
```
```text
----------------------------------------
define i32 @src(i32 %x) {
  %r = mul nsw i32 %x, 2
  ret i32 %r
}
=>
define i32 @tgt(i32 %x) {
  %r = shl nsw i32 %x, 1
  ret i32 %r
}
Transformation seems to be correct!
```
**Por que passou?** Para todo `i32` em complemento a 2, deslocar 1 bit à esquerda equivale exatamente a multiplicar por 2, e os casos de *overflow* com sinal (`x > INT_MAX/2` ou `x < INT_MIN/2`) produzem `poison` em **ambas** as instruções.

---

### Caso 2: *Miscompilation* por Introdução Indevida de `nsw` (`poison`)
Salve como `check_nsw.ll`:

```llvm
; check_nsw.ll — Adicionar nsw onde o codigo original fazia wrap modular e ilegal
define i32 @src(i32 %x) {
  %r = add i32 %x, 1
  ret i32 %r
}

define i32 @tgt(i32 %x) {
  %r = add nsw i32 %x, 1
  ret i32 %r
}
```

Execução e saída explicada:
```bash
alive-tv check_nsw.ll
```
```text
ERROR: Target is more poisonous than source

Example:
i32 %x = #x7fffffff (2147483647)

Source value: #x80000000 (-2147483648)
Target value: poison
```
**Entendendo a saída:** O Z3 escolheu `%x = 0x7fffffff` (`INT_MAX`). Em `@src`, `add` sem `nsw` é modular e retorna `INT_MIN` (`-2147483648`, `src_np = true`). Em `@tgt`, `add nsw` sofre *signed overflow* e retorna `poison` (`tgt_np = false`), violando o refinamento!

---

### Caso 3: *Miscompilation* Clássica Envolvendo `select` e `and` (e Correção com `freeze`)
Salve como `select_to_and.ll`:

```llvm
; select_to_and.ll — Bug historico real do LLVM ao simplificar select para and
define i1 @src(i1 %a, i1 %b) {
  %r = select i1 %a, i1 %b, i1 false
  ret i1 %r
}

define i1 @tgt(i1 %a, i1 %b) {
  %r = and i1 %a, %b
  ret i1 %r
}
```

Execução e saída explicada:
```bash
alive-tv select_to_and.ll
```
```text
ERROR: Target is more poisonous than source

Example:
i1 %a = #x0 (0)
i1 %b = poison

Source value: #x0 (0)
Target value: poison
```
**Entendendo a saída:** Quando `%a = 0 (false)` e `%b = poison`, `select` descarta `%b` e retorna `0`. Já `and` propaga `poison` de `%b`, retornando `poison`!
Para corrigir, crie `select_to_and_fixed.ll` congelando `%b` antes do `and`:

```llvm
; select_to_and_fixed.ll — Correcao usando freeze
define i1 @src(i1 %a, i1 %b) {
  %r = select i1 %a, i1 %b, i1 false
  ret i1 %r
}

define i1 @tgt(i1 %a, i1 %b) {
  %bf = freeze i1 %b
  %r = and i1 %a, %bf
  ret i1 %r
}
```
Ao rodar `alive-tv select_to_and_fixed.ll`, o Z3 devolve `Transformation seems to be correct!`.

---

### Caso 4: *Miscompilation* por Divisão Especulativa (Introdução de UB Imediato)
Salve como `hoist_div.ll`:

```llvm
; hoist_div.ll — Mover sdiv para fora de uma guarda condicional introduz UB imediato
define i32 @src(i1 %cond, i32 %a, i32 %b) {
entry:
  br i1 %cond, label %then, label %else
then:
  %d = sdiv i32 %a, %b
  ret i32 %d
else:
  ret i32 0
}

define i32 @tgt(i1 %cond, i32 %a, i32 %b) {
entry:
  %d = sdiv i32 %a, %b
  %r = select i1 %cond, i32 %d, i32 0
  ret i32 %r
}
```

Execução e saída explicada:
```bash
alive-tv hoist_div.ll
```
```text
ERROR: Target is more undefined than source

Example:
i1 %cond = #x0 (0)
i32 %a = #x00000000 (0)
i32 %b = #x00000000 (0)

Source value: #x00000000 (0)
Target value: UB triggered!
```
**Entendendo a saída:** Com `%cond = 0` e `%b = 0`, `@src` desvia para `%else` e retorna `0` sem nunca dividir por zero (`src_ub = false`). Já `@tgt` executa `sdiv i32 %a, 0` antes do `select`, disparando **UB imediato** (`tgt_ub = true`)!

---

## 3. Validando Passes Reais do LLVM: `opt -tv` e `clang -tv`

Além de comparar arquivos `.ll` escritos à mão, você pode acoplar o Alive2 diretamente dentro das ferramentas oficiais do LLVM (`opt` e `clang`) para auditar otimizações reais em código C [15]:

```bash
# 1. Compilar C para LLVM IR sem otimizacoes, MAS sem bloquear futuras otimizacoes (remove optnone)
clang -O0 -Xclang -disable-O0-optnone -emit-llvm -S exemplo.c -o exemplo.ll

# 2. Validar o passe InstCombine usando o plugin do Alive2 no opt
opt -load-pass-plugin=/caminho/para/tv.so -passes="tv<instcombine>" exemplo.ll -o /dev/null

# 3. Validar cada passe de um pipeline -O2 completo e salvar relatorios de falha
opt -load-pass-plugin=/caminho/para/tv.so -passes="default<O2>" -tv-report-dir=./relatorios exemplo.ll -o exemplo_opt.ll

# 4. Integracao direta durante a compilacao no Clang (ou wrapper clang-tv / clang -tv conforme o build)
clang -O2 -fpass-plugin=/caminho/para/tv.so exemplo.c -c -o exemplo.o
```

Sempre que qualquer passe no meio do `-O2` introduz uma divergência semântica, o plugin `tv.so` captura o par `(IR antes do passe, IR depois do passe)`, invoca o Z3 e grava um arquivo `.ll` reproduzível na pasta `./relatorios` para inspeção direta no `alive-tv` [15].

---

## 4. Armadilhas Práticas ao Operar o Alive2

1. **Esquecer o Caráter *Bounded* em Laços:** Quando `alive-tv` retorna `Transformation seems to be correct!` numa função com `for`/`while`, a prova vale apenas até o limite padrão de desenrolamento (ex.: 1 ou poucos passos se `--src-unroll`/`--tgt-unroll` não forem ajustados). Um erro que só aparece na 10.ª iteração exige aumentar `--src-unroll=10 --tgt-unroll=10` [15, 52].
2. **Interpretar *Timeout* do Z3 como Prova:** Em multiplicações de 64 bits ou funções grandes de memória, o Z3 pode atingir o limite de tempo (`--smt-to=...`), fazendo `alive-tv` imprimir `Unknown / Timeout`. *Timeout* significa **"não sei"**, nunca equivalência provada!
3. **Compilar com `clang -O0` Sem `-disable-O0-optnone`:** Por padrão, `clang -O0` adiciona o atributo `optnone` às funções no `.ll`. Quando você passa esse arquivo ao `opt`, o LLVM pula todas as otimizações e o Alive2 valida apenas uma cópia idêntica de `@src` para `@tgt` [15].

---

## Laboratório (Semanas 27 e 28 — Parte 1)

Seguindo o roteiro das Semanas 27 e 28 [15, 16]:
1. **Execução no `alive-tv`:** Instalar/compilar o Alive2 (ou usar imagem Docker oficial) e rodar os quatro arquivos `.ll` acima (`valid_strength.ll`, `check_nsw.ll`, `select_to_and.ll`, `select_to_and_fixed.ll`, `hoist_div.ll`), conferindo cada contraexemplo do Z3 [15, 16].
2. **Auditoria de Passes C com `opt -tv` / `clang -tv`:** Escrever duas funções C pequenas (manipulação de bits com deslocamentos e soma protegida contra *overflow*), gerar `.ll` com `-Xclang -disable-O0-optnone` e validar `instcombine` e `-O2` usando `tv.so` [15].
3. **Estudo de Caso de *Miscompilations*:** Selecionar pelo menos 2 *miscompilations* históricas dos slides/artigo de Lopes & Regehr [15, 16], reproduzir em `.ll` e documentar o porquê da falha e sua correção.

---

## Referências

* **[15]** Nuno P. Lopes, Juneyoung Lee, Chung-Kil Hur, Zhengyang Liu, John Regehr, *Alive2: Bounded Translation Validation for LLVM*.
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides* (Exemplos de `alive-tv` e *miscompilations* reais no LLVM).
* **[52]** Nuno P. Lopes et al., *Alive2: Bounded translation validation for LLVM* (University of Lisbon).

---

## Navegação

* **Acima:** [Índice do Estágio 14](./README.md)
* **Anterior:** [02 — Semântica do LLVM IR: UB, `undef`, `poison` e Refinamento](./02-llvm-ir-ub-undef-poison.md)
* **Próximo:** [04 — Fronteiras: *Kernels* de GPU e Transpilações Assistidas por LLMs](./04-gpu-kernels-and-llm-transpilation.md)
