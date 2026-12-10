# 04 — Apalache (TLA+ Simbólico) e Fronteira RTL com SymbiYosys

[Índice do Estágio 09](./README.md) | [Anterior: 03 — BMC Direto em Código: CBMC, JBMC e Kani](./03-cbmc-jbmc-and-kani.md) | [Próximo Estágio: Estágio 10 →](../stage-10/README.md)

---

Vimos nos módulos anteriores como o **Bounded Model Checking (BMC)** e a **Indução-$k$** verificam código C, Java e Rust. Mas esse mesmo motor SAT/SMT também resolve duas fronteiras cruciais que estão acima e abaixo do código de aplicação:
1. **Acima do código (Protocolos e Arquitetura em TLA+):** No Estágio 08, o verificador **TLC** enumerava cada estado individualmente. Mas e se a sua especificação TLA+ escolher um tamanho de lote ou época inicial `pending \in 0..1000000`? O TLC trava enumerando um milhão de estados iniciais antes mesmo do primeiro passo! O **Apalache** resolve isso traduzindo TLA+ para fórmulas **SMT no Z3** [5].
2. **Abaixo do código (Hardware Digital RTL):** Circuitos síncronos em **Verilog / SystemVerilog** são exatamente Sistemas de Transição finitos guiados por um relógio (`posedge clk`). O **SymbiYosys (`sby`)** aplica BMC e indução-$k$ diretamente ao RTL usando motores abertos como Z3 e ABC [5].

---

## Conceitos e Terminologia

### 1. Apalache: TLA+ Simbólico via SMT
* **Apalache:** Verificador simbólico de modelos para TLA+ (criado na TU Wien e mantido pela Informal Systems) que converte especificações TLA+ em restrições **SMT** para o solucionador **Z3**, executando **BMC** e **checagem indutiva** [5].
* **Verificador de Tipos *Snowcat* (`\* @type:`):** Lembra que o TLA+ clássico não tem tipos estáticos (tudo são conjuntos ZFC)? O Z3, ao contrário, é *many-sorted* (precisa saber se uma variável é `Int`, `Bool`, `Set(Int)` ou função). Por isso, o Apalache exige comentários estruturados `\* @type: ...;` validados estaticamente pelo *typechecker* **Snowcat**.
* **Partição Simbólica de Ações:** O Apalache não expande cada valor concreto de `x \in 0..1000000`; ele traduz a escolha para uma única variável simbólica inteira $x$ com a restrição $0 \le x \le 1000000$ no Z3 — mantendo o custo quase independente do tamanho do intervalo!

### 2. SymbiYosys: Verificação Formal de Hardware RTL
* **RTL (*Register-Transfer Level*):** Descrição de circuitos digitais síncronos em **Verilog** ou **SystemVerilog** mostrando registradores (`always_ff @(posedge clk)`) e lógica combinacional entre ciclos de relógio.
* **SymbiYosys (`sby`):** Orquestrador aberto sobre a suíte Yosys que traduz circuitos RTL e asserções **SVA** (*SystemVerilog Assertions*) para motores formais como `smtbmc` (Z3, Yices, Bitwuzla) e `abc` (PDR/IC3) [5].
* **Cláusulas SVA (`assert`, `assume`, `cover`):**
  * `assume(cond)`: restringe os sinais de entrada válidos do ambiente (ex.: o sinal de *reset* começa ligado no ciclo 0).
  * `assert(cond)`: propriedade de segurança que nunca pode falhar.
  * `cover(cond)`: verifica se um estado interessante (ex.: fila 100% cheia) é realmente alcançável — evitando provas por vacuidade!

---

## 1. TLC Explícito vs. Apalache Simbólico em TLA+

```mermaid
flowchart LR
    TLA["Especificação TLA+ (+ anotações @type:)"] -->|"Verificação Explícita"| TLC["TLC: Enumeração BFS/DFS em RAM"]
    TLA -->|"Snowcat Typechecker"| APA["Apalache: Tradução Simbólica para SMT (Z3)"]
    APA -->|"--length=k"| BMC["BMC Simbólico (Inteiros e Conjuntos Grandes)"]
    APA -->|"--length=0 --init=Inv --inv=Inv"| IND["Prova Indutiva Ilimitada"]
```

| Dimensão | TLC (Estágio 08) | Apalache (Estágio 09) |
| :--- | :--- | :--- |
| **Motor** | Tabela *hash* explícita em memória [5] | Solucionador SMT **Z3** (BMC + invariantes indutivos) [5] |
| **Domínios Grandes (`0..10^6`)** | Explode enumerando $10^6$ estados | Resolve em $O(1)$ variáveis simbólicas inteiras |
| **Profundidade** | Explora o grafo completo do modelo finito | Limitada por `--length=k` no BMC, ou **infinita** no modo indutivo! |
| **LTL com Justiça (`WF`/`SF`)** | Suporte nativo completo | Focado em invariantes de *safety* (liveness via reduções limitadas) |
| **Tipos** | Sem tipos (dinâmico via `TypeOK`) | Exige anotações `@type:` verificadas pelo **Snowcat** |

### 1.1 Exemplo Completo no Apalache (`BatchCounter.tla`)

Considere um gerenciador de lotes onde `pending` começa com qualquer inteiro entre `0` e `1.000.000`, e a cada passo um lote de tamanho `1..1000` é processado até não sobrar saldo:

```tla
---------------------------- MODULE BatchCounter ----------------------------
EXTENDS Integers

VARIABLES
    \* @type: Int;
    pending,
    \* @type: Int;
    committed

Init ==
    /\ pending \in 0..1000000
    /\ committed = 0

CommitSome ==
    \E k \in 1..1000 :
        /\ k <= pending
        /\ pending' = pending - k
        /\ committed' = committed + k

Next == CommitSome \/ UNCHANGED <<pending, committed>>

\* Invariante de segurança (também é um invariante indutivo!)
NonNegative == pending >= 0 /\ committed >= 0
=============================================================================
```

**Por que o TLC falha aqui e o Apalache voa?**
* No **TLC**, apenas avaliar `Init` exigiria criar **1.000.001 estados iniciais** e, para cada um, ramificar 1.000 escolhas de `k`!
* No **Apalache**, validamos os tipos e executamos tanto o BMC quanto a **prova indutiva completa para infinitos passos**:

```bash
# 1. Validar tipos estaticamente com o Snowcat
apalache-mc typecheck BatchCounter.tla

# 2. BMC simbólico até 10 passos (instantâneo mesmo com pending até 1.000.000!)
apalache-mc check --length=10 --inv=NonNegative BatchCounter.tla

# 3. Prova Indutiva Ilimitada (checa Init => NonNegative e NonNegative /\ Next => NonNegative')
apalache-mc check --length=0 --init=NonNegative --inv=NonNegative BatchCounter.tla
```

No comando 3 (`--length=0 --init=NonNegative --inv=NonNegative`), o Apalache prova via Z3 que, a partir de **qualquer** estado que satisfaça `NonNegative`, dar 1 passo em `Next` mantém `NonNegative'` verdadeiro — provando segurança para **infinitos passos** e para todos os valores até `1.000.000` em segundos!

### 1.2 Por Dentro do Apalache: Como `BatchCounter` Vira Restrições SMT
Para entender por que o Apalache não explode com `pending \in 0..1000000`, veja as restrições exatas que ele envia ao Z3 no passo 0 e passo 1:
* **Passo 0 (`Init`):** cria variáveis inteiras `pending_0` e `committed_0` no Z3 e afirma:
  $$(0 \le \text{pending}_0 \le 1\,000\,000) \;\land\; (\text{committed}_0 = 0)$$
* **Passo 1 (`Next` com partição de ações):** cria `pending_1`, `committed_1` e um inteiro simbólico `k_0` (para `\E k \in 1..1000`), afirmando:
  $$\big((1 \le k_0 \le 1000) \land (k_0 \le \text{pending}_0) \land (\text{pending}_1 = \text{pending}_0 - k_0) \land (\text{committed}_1 = \text{committed}_0 + k_0)\big) \;\lor\; (\text{pending}_1 = \text{pending}_0 \land \text{committed}_1 = \text{committed}_0)$$
* **Checagem de Invariante:** pergunta ao Z3 se `¬NonNegative(pending_1, committed_1)` é satisfatível. Como `pending_0 - k_0 >= 0` e `committed_0 + k_0 >= 0`, o Z3 prova `UNSAT` instantaneamente por aritmética linear inteira (LIA) sem nunca testar os 1 milhão de valores um por um!

---

## 2. Fronteira Hardware: SymbiYosys em Verilog / SystemVerilog

A verificação formal nasceu na indústria de chips (um erro numa CPU fabricada em silício custa milhões de dólares em *recall*). Com o **SymbiYosys (`sby`)**, você prova propriedades formais de módulos RTL abertos combinando BMC e Indução-$k$ [5].

```systemverilog
// counter_fifo.sv — Contador/FIFO síncrono com asserções SVA formais
module counter_fifo #(parameter MAX = 8) (
    input  logic       clk,
    input  logic       rst,
    input  logic       push,
    input  logic       pop,
    output logic [3:0] count
);
    always_ff @(posedge clk) begin
        if (rst)
            count <= 4'd0;
        else if (push && !pop && count < MAX)
            count <= count + 4'd1;
        else if (pop && !push && count > 0)
            count <= count - 4'd1;
    end

`ifdef FORMAL
    // Garante que o circuito inicia em reset no ciclo 0
    initial assume(rst);

    always @(posedge clk) begin
        // Safety: a fila nunca ultrapassa MAX (mesmo se push=1 quando cheia!)
        assert(count <= MAX);

        // Cobertura: é realmente possível encher a fila até MAX?
        cover(count == MAX);
    end
`endif
endmodule
```

Para executar o `sby`, criamos o arquivo de receita `counter_fifo.sby`:
```ini
[tasks]
prove
cover

[options]
prove: mode prove
prove: depth 20
cover: mode cover
cover: depth 20

[engines]
smtbmc z3

[script]
read -formal counter_fifo.sv
prep -top counter_fifo

[files]
counter_fifo.sv
```

Ao rodar `sby -f counter_fifo.sby`:
1. **Tarefa `prove`:** Executa primeiro BMC até profundidade 20 (caso base) e depois **indução-$k$** (passo indutivo), provando matematicamente que `count <= MAX` vale em **todos os ciclos de relógio para sempre**, para qualquer sequência arbitrária de sinais `push`, `pop` e `rst`! Se injetarmos um bug (por exemplo, remover `&& count < MAX`), o `sby` falha e gera um arquivo de ondas `.vcd` que pode ser aberto no **GTKWave** para ver exatamente em qual ciclo de clock `count` virou `9`!
2. **Tarefa `cover`:** Pede ao Z3 para encontrar uma sequência de entradas que atinja `count == MAX` (chegando lá em 9 ciclos com `rst=1` seguido de 8 `push=1`), provando que a asserção não passou por vacuidade!

---

## 3. Armadilhas Críticas

1. **Anotações `@type:` Incorretas no Apalache:** Confundir função (`Int -> Str`) com registo (`{ a: Int, b: Str }`) ou sequência (`Seq(Int)`) com conjunto (`Set(Int)`) faz o Snowcat rejeitar o arquivo. Rode sempre `apalache-mc typecheck` antes de verificar.
2. **Usar `assume` para Esconder Bugs no SymbiYosys:** Se você escrever `assume(!(push && count == MAX));`, estará proibindo o mundo externo de enviar `push` quando o buffer está cheio em vez de verificar se o hardware protege contra *overflow*! Use `assume` apenas para regras válidas de protocolo de barramento ou *reset* inicial.
3. **Esquecer `cover` no RTL:** Um `assume(0)` acidental ou uma máquina de estados travada em *reset* faz todo `assert(...)` passar em `mode prove`! Sempre acompanhe `prove` com `cover` de estados-chave.

---

## 4. Roteiro de Laboratório (Semana 18 — Parte 3)

Feche o Estágio 09 conectando especificações distribuídas e RTL [5]:

1. **TLA+ Explícito (TLC) vs. Simbólico (Apalache):**
   * Crie `BatchCounter.tla`, execute `apalache-mc typecheck BatchCounter.tla`, rode o BMC (`--length=10`) e depois a prova indutiva (`--length=0 --init=NonNegative --inv=NonNegative`).
   * Anote também `TwoPhase.tla` do Estágio 08 com comentários `@type:` e teste `apalache-mc check --length=8 --inv=Consistent TwoPhase.tla` [5].
2. **Exploração em Hardware RTL (SymbiYosys):**
   * Se tiver o pacote aberto OSS CAD Suite (`sby` + `yosys` + `z3`), execute `sby -f counter_fifo.sby`, observe a aprovação de `prove` e `cover`, depois remova `&& count < MAX` em `counter_fifo.sv` e inspecione o traço `.vcd` de contraexemplo.

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub (ferramentas Apalache e SymbiYosys).

---

## Navegação

* **Topo:** [Índice do Estágio 09](./README.md)
* **Anterior:** [03 — BMC Direto em Código: CBMC, JBMC e Kani](./03-cbmc-jbmc-and-kani.md)
* **Próximo Estágio:** [Estágio 10: Model Checking de Software (CEGAR), Tempo Real, Híbrido e Estocástico →](../stage-10/README.md)
