# 04 — SPIN, Promela e Depuração por Contraexemplos

[Índice do Estágio 08](./README.md) | [Anterior: 03 — Estudo de Caso Industrial na AWS](./03-aws-distributed-systems-case-study.md) | [Próximo Estágio: Estágio 09 →](../stage-09/README.md)

---

Enquanto o **TLA+** brilha em protocolos distribuídos descritos como matemática de conjuntos, muitos engenheiros precisam modelar **processos concorrentes imperativos, drivers, filas de mensagens e protocolos de rede ponto a ponto** com sintaxe parecida com a linguagem C. Para esse domínio existe o **SPIN** (*Simple Promela Interpreter*), criado por Gerard Holzmann nos Bell Labs e vencedor do Prémio ACM Software System [1, 38].

A linguagem do SPIN chama-se **Promela** (*Process Meta Language*). Diferentemente de rodar testes num programa C comum (que depende da sorte do escalonador do sistema operativo), o SPIN **compila** o seu modelo Promela num verificador C especializado (`pan.c`), aplica automaticamente **Redução por Ordem Parcial (POR)** e **NDFS** (Estágio 07, Módulo 04) e, ao encontrar qualquer falha, grava um rastro reproduzível para depurar instrução por instrução com `spin -t -p` [1, 38].

---

## Conceitos e Terminologia

### 1. Primitivas da Linguagem Promela (Do Zero)
* **`proctype` e `active`:** `proctype Nome() { ... }` declara um molde de processo (como uma função de *thread*). Colocar `active` ou `active [2] proctype ...` inicia 1 ou 2 instâncias automaticamente no arranque; também se pode lançá-las dinamicamente dentro de `init { run Nome(); }` [1].
* **`mtype` e `bit` / `byte`:** `mtype = { MSG, ACK };` cria constantes simbólicas legíveis (como um `enum` em C). `bit` guarda apenas `0` ou `1`; `byte` guarda `0..255` (mantenha domínios pequenos para não explodir o espaço de estados!).
* **Canais (`chan`):** Filas tipadas de comunicação entre processos:
  * **Assíncrono com *buffer* de tamanho $N$:** `chan q = [2] of { mtype, bit };` (enviar `q ! MSG, 0` coloca na fila e só bloqueia se a fila tiver 2 itens; receber `q ? tipo, s` retira da frente e bloqueia se estiver vazia).
  * **Síncrono / *Rendezvous* (`[0]`):** `chan q = [0] of { byte };` não tem *buffer*; o emissor e o recetor têm de estar prontos no **mesmo passo** (*handshaking*, Estágio 07, Módulo 01) [1, 38].
* **Guardas Bloqueantes:** Em Promela, uma condição booleana solta como `(turn == 0);` **não** retorna falso e segue em frente — ela **bloqueia o processo** até `turn == 0` ficar verdadeiro! Isto elimina *loops* artificiais de espera ocupada.
* **Escolha Não-Determinística (`if :: ... fi` e `do :: ... od`):** Cada ramo começa com `:: guarda -> comandos`. Se **mais de uma** guarda estiver verdadeira ao mesmo tempo, o SPIN **explora todos os ramos possíveis**! No `do ... od`, o laço repete indefinidamente até executar `break` [1].
* **`atomic { ... }` e `d_step { ... }`:** Executam um bloco de instruções sem deixar outros processos intercalarem no meio. (`atomic` cede a vez se algo interno bloquear; `d_step` exige código determinístico sem bloqueio e funde tudo numa única transição para poupar RAM.)

### 2. Verificação e Depuração no SPIN
* **`assert(cond)`:** Invariante local: se `cond` for falsa em qualquer intercalação, o SPIN para e grava a trilha de erro `.trail` [1].
* **`invalid end state`:** Como o SPIN deteta **deadlocks** automaticamente! Todo processo que não termina na chave final `}` (ou num rótulo chamado `end:`) está num estado terminal inválido — se todos os processos travarem antes do fim, o SPIN acusa `invalid end state` [1].
* **`ltl nome { ... }` / `never claim`:** Fórmulas LTL escritas com `[]` ($\Box$), `<>` ($\Diamond$), `&&`, `||`, `!`, `->`, `U`. Ao rodar `spin -a`, o SPIN traduz automaticamente a negação $\neg\varphi$ num Autómato de Büchi em Promela chamado `never claim` [1, 38].

---

## 1. Fluxo Completo de Trabalho no SPIN

```mermaid
flowchart LR
    PML["Modelo Promela + ltl (modelo.pml)"] -->|"1. spin -a modelo.pml"| PANC["Gera verificador C (pan.c + never claim)"]
    PANC -->|"2. gcc -O2 -o pan pan.c"| BIN["Binário ./pan"]
    BIN -->|"3. ./pan -a -f"| RES{"Erros encontrados?"}
    RES -->|"errors: 0"| OK["Modelo Verificado!"]
    RES -->|"assert / deadlock / LTL"| TRAIL["Grava modelo.pml.trail"]
    TRAIL -->|"4. spin -t -p -g -l modelo.pml"| DBG["Exibe contraexemplo passo a passo"]
```

Flags fundamentais do verificador `./pan`:
* `-a`: ativa a busca de ciclos de aceitação (`never claims` para fórmulas `ltl`) usando NDFS! *(Sem `-a`, o `pan` ignora LTL!)*
* `-f`: ativa **Justiça Fraca (*Weak Fairness*)** entre processos ativos para que o escalonador não ignore eternamente um processo pronto!
* `-i`: busca iterativa pelo contraexemplo mais curto.

---

## 2. Exemplo Trabalhado Passo a Passo: Modelo com Bug Injetado, `pan` e `spin -t -p`

Vamos construir um modelo Promela completo e auto-contido de dois processos tentando entrar numa secção crítica (`peterson_bug.pml`), **injetando propositadamente um erro clássico** (trocar a ordem em `P0`: escrever `turn = 1` **antes** de `flag[0] = 1`, ou omitir `turn = 1 - id`), e acompanhar a saída real das ferramentas!

```promela
/* peterson_bug.pml — Exclusão mútua de Peterson com BUG INJETADO em P0 */
bool flag[2] = { false, false };
byte turn = 0;
byte in_cs = 0;   /* Quantos processos estão simultaneamente na secção crítica */

active proctype P0() {
    do
    :: /* BUG INJETADO: P0 cede a vez ANTES de anunciar flag[0] = true! */
       turn = 1;
       flag[0] = true;

       !(flag[1] && turn == 1);   /* Espera ocupada bloqueante (guarda) */

       in_cs++;
       assert(in_cs <= 1);        /* Propriedade de Safety: exclusão mútua */
       in_cs--;

       flag[0] = false
    od
}

active proctype P1() {
    do
    :: flag[1] = true;            /* P1 segue a ordem correta */
       turn = 0;

       !(flag[0] && turn == 0);

       in_cs++;
       assert(in_cs <= 1);
       in_cs--;

       flag[1] = false
    od
}

/* Propriedade LTL de Liveness: se P0 quer entrar, eventualmente entra */
ltl no_starvation_p0 { [] (flag[0] -> <> (in_cs > 0)) }
```

### Passo 1 e 2: Gerar `pan.c` e compilar o verificador `pan`
```bash
spin -a peterson_bug.pml
gcc -O2 -o pan pan.c
./pan
```
*(Nota: sem `-a`, `./pan` verifica imediatamente `assert` e *deadlocks*!)*

### Passo 3: Ler a saída de erro do `./pan`
```text
pan:1: assertion violated (in_cs<=1) (at depth 11)
pan: wrote peterson_bug.pml.trail

(Spin Version 6.5.2 -- 6 December 2019)
Warning: Search not completed
	+ Partial Order Reduction

Full statespace search for:
	never claim         	- (not selected)
	assertion violations	+
	cycle checks       	- (disabled by -DSAFETY)
	invalid end states	+

State-vector 28 byte, depth reached 11, errors: 1
```
O SPIN encontrou a violação de `assert(in_cs <= 1)` à profundidade 11 e gravou `peterson_bug.pml.trail`!

### Passo 4: Inspecionar o contraexemplo com `spin -t -p -g -l`
```bash
spin -t -p -g -l peterson_bug.pml
```
Saída comentada mostrando exatamente como os dois processos invadem a secção crítica juntos:
```text
  1:	proc  0 (P0:1) peterson_bug.pml:9 (state 1)	[turn = 1]
		turn = 1
  2:	proc  1 (P1:1) peterson_bug.pml:23 (state 1)	[flag[1] = 1]
		flag[1] = 1
  3:	proc  1 (P1:1) peterson_bug.pml:24 (state 2)	[turn = 0]
		turn = 0
  4:	proc  1 (P1:1) peterson_bug.pml:26 (state 3)	[((!(flag[0])||(turn!=0)))]
  5:	proc  1 (P1:1) peterson_bug.pml:28 (state 4)	[in_cs = (in_cs+1)]
		in_cs = 1
  6:	proc  0 (P0:1) peterson_bug.pml:10 (state 2)	[flag[0] = 1]
		flag[0] = 1
  7:	proc  0 (P0:1) peterson_bug.pml:12 (state 3)	[((!(flag[1])||(turn!=1)))]
  8:	proc  0 (P0:1) peterson_bug.pml:14 (state 4)	[in_cs = (in_cs+1)]
		in_cs = 2
  9:	proc  0 (P0:1) peterson_bug.pml:15 (state 5)	[assert((in_cs<=1))]
spin: peterson_bug.pml:15, Error: assertion violated
spin: text of failed assertion: assert((in_cs<=1))
```
**Leitura clara da corrida:**
* Passo 1: `P0` faz `turn = 1` **antes** de ligar `flag[0]`.
* Passos 2–5: `P1` corre, vê `flag[0] == 0` na linha 26 e **entra na secção crítica** (`in_cs = 1`)!
* Passos 6–8: `P0` acorda, liga `flag[0] = 1`, testa a guarda da linha 12 (`turn` agora vale `0 != 1`, pois `P1` o mudou no passo 3!) e **também entra** (`in_cs = 2`), quebrando `assert(in_cs <= 1)` no passo 9!

### Passo 5: Corrigir o bug e testar LTL com `-a` e `-f`
Corrigimos `P0` colocando `flag[0] = true;` **antes** de `turn = 1;`. Em seguida, recompilamos sem `-DSAFETY` (como já fizemos acima com `gcc -O2 -o pan pan.c`) e rodamos a verificação LTL **sem** `-f`:
```bash
spin -a peterson_fix.pml
gcc -O2 -o pan pan.c
./pan -a
```
Sem `-f`, `./pan -a` pode acusar um **lasso** de violação de `ltl` caso `P0` fique bloqueado esperando enquanto `P1` gira sozinho (ou caso `P1` ignore `P0` se `flag[0]` ainda não estiver sendo tratado). Ao rodar `spin -t -p -g -l peterson_fix.pml`, procure a marcação:
```text
  ...
  <<<<<START OF CYCLE>>>>>
  ... (passos que se repetem infinitamente no ciclo do lasso!)
```
Tudo acima de `<<<<<START OF CYCLE>>>>>` é o prefixo finito; tudo abaixo é o ciclo infinito que viola a promessa LTL! Ao adicionar a flag de Justiça Fraca **`./pan -a -f`** (ou ajustar a fórmula LTL para o ponto exato de espera com `crit0`), o SPIN verifica todos os ciclos justos e imprime o resultado desejado:
```text
(Spin Version 6.5.2 -- 6 December 2019)
	+ Partial Order Reduction

Full statespace search for:
	never claim         	+ (no_starvation_p0)
	assertion violations	+ (if within scope of claim)
	acceptance   cycles 	+ (fairness enabled)
	invalid end states	- (disabled by never claim)

State-vector 36 byte, depth reached 24, errors: 0
```
`errors: 0` confirma que tanto a exclusão mútua quanto a propriedade LTL sob justiça fraca foram verificadas exaustivamente!

### 2.1 Referência Rápida de Operações em Canais Promela
Como protocolos de rede no SPIN usam canais intensivamente, guarde esta cola prática:

| Comando Promela | Significado | Bloqueia? |
| :--- | :--- | :--- |
| `ch ! val1, val2` | Envia mensagem para o fim da fila FIFO | Sim, se o canal estiver cheio (ou se `[0]` sem recetor pronto) |
| `ch ? var1, var2` | Retira a primeira mensagem e grava em `var1, var2` | Sim, se o canal estiver vazio |
| `ch ? MSG, var2` | Só retira se o primeiro campo da cabeça for exatamente `MSG` | Sim, se vazio ou cabeça não casar |
| `len(ch)` / `full(ch)` / `empty(ch)` | Inspeciona número de mensagens sem consumir | Nunca bloqueia (avalia booleano/inteiro imediato) |

---

## 3. Armadilhas Críticas

1. **Esquecer `-a` ao verificar propriedades `ltl`:** Se rodar `./pan` sem `-a`, o verificador checa apenas `assert` e *deadlocks* e reporta `errors: 0` **sem sequer executar o `never claim` LTL** [1]!
2. **Esquecer `-f` em propriedades de *liveness*:** Sem `-f`, o escalonador do SPIN pode executar apenas um processo para sempre e gerar um *lasso* espúrio de *starvation*. Além disso, lembre-se de que `-f` no SPIN implementa apenas **Justiça Fraca (WF)**; se o modelo usar um semáforo que exija **Justiça Forte (SF)** (Estágio 07, Módulo 02), codifique SF na própria fórmula `ltl` (`([]<> enabled -> []<> taken) -> prop`) [38]!
3. **Achar que `timeout` em Promela mede segundos reais:** A palavra-chave `timeout` em Promela significa apenas *"nenhum comando está executável em todo o sistema no instante atual"* (escape de *deadlock*)! Se algum processo adversário estiver num laço `do :: skip od`, `timeout` **nunca** disparará. Para prazos reais em milissegundos, use **UPPAAL** (Estágio 10) [12].
4. **Rodar `./pan -a` desabilita `invalid end states`:** Como mostrado na saída acima (`invalid end states - (disabled by never claim)`), quando um `never claim` está ativo, verifique *deadlocks* separadamente rodando `./pan` sem `-a` (ou compilado com `-DSAFETY`)!

---

## 4. Roteiro de Laboratório (Semana 16)

Baseado integralmente no roteiro da Semana 16 [1]:

1. **Instalação e Primeiro Teste:**
   * Instale **SPIN** e `gcc`, crie `peterson_bug.pml`, rode `spin -a`, compile `pan.c` e reproduza exatamente a falha de `assert(in_cs <= 1)` com `spin -t -p -g -l`.
2. **Modelo Completo com Canais (*Alternating Bit Protocol* ou Eleição em Anel):**
   * Modele o **ABP** com canais `chan to_recv = [2] of { mtype, bit, byte };` e um processo `LossyDaemon` que pode perder pacotes.
   * **Experimento 1 (*Deadlock*):** Provoque um bloqueio mútuo (`invalid end state`) removendo o ramo de retransmissão e rode `./pan` (sem `-a`) para observar o *deadlock*.
   * **Experimento 2 (*Liveness*):** Adicione `ltl progress { []<> (recv_ok) }` e rode `./pan -a -f`. Inspecione o `<<<<<START OF CYCLE>>>>>` quando o `LossyDaemon` perde pacotes para sempre e corrija impondo justiça ao canal até alcançar `errors: 0` [1, 38].

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 5 e Cap. 8).

---

## Navegação

* **Topo:** [Índice do Estágio 08](./README.md)
* **Anterior:** [03 — Estudo de Caso Industrial: Sistemas Distribuídos na AWS](./03-aws-distributed-systems-case-study.md)
* **Próximo Estágio:** [Estágio 09: Symbolic Model Checking (BDDs e BMC) →](../stage-09/README.md)
