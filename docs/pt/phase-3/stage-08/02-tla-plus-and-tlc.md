# 02 — Especificação Temporal de Ações em TLA+ e Verificador TLC

[Índice do Estágio 08](./README.md) | [Anterior: 01 — Busca Explícita e Redução por Ordem Parcial](./01-explicit-search-and-partial-order-reduction.md) | [Próximo: 03 — Estudo de Caso Industrial na AWS](./03-aws-distributed-systems-case-study.md)

---

Quando projetamos um algoritmo distribuído — como replicação de dados entre servidores, eleição de líder ou transações em múltiplos bancos — escrever o protocolo diretamente em Java, Go ou C++ mistura a lógica matemática essencial do algoritmo com milhares de linhas de *sockets*, JSON, *threads* e *timeouts*. Se houver uma falha sutil de projeto (por exemplo, um nó que reinicia e lê uma mensagem atrasada de antes da queda), o erro fica enterrado no código e só aparece em produção.

**TLA+** (*Temporal Logic of Actions*), criada por Leslie Lamport, resolve isso separando o **desenho matemático do algoritmo** da sua implementação [5]. Em vez de programar com ponteiros e filas imperativas, você escreve fórmulas simples sobre conjuntos e funções matemáticas — e o verificador explícito **TLC** explora todas as execuções possíveis de uma instância finita, entregando uma trilha passo a passo se qualquer invariante ou promessa de progresso falhar [5].

---

## Conceitos e Terminologia

### 1. Notação e Semântica do TLA+ Explicadas do Zero
* **Variáveis (`VARIABLES x, y`):** Os nomes que compõem o estado do sistema. Como TLA+ é baseado em teoria dos conjuntos (ZFC) e **não tem tipos estáticos** (uma variável pode guardar um inteiro num passo e um conjunto noutro, se você não restringir), escrevemos sempre um invariante de tipo chamado `TypeOK` [5].
* **Variável sem plica (`x`) vs. com plica (`x'`):** Numa fórmula de transição (chamada **Ação**), `x` significa **"o valor de `x` no estado atual"**, enquanto `x'` (*x prime*) significa **"o valor de `x` no próximo estado"** [5].
  * *Como ler `x' = x + 1` em português:* **"O novo valor de `x` no próximo passo será igual ao valor atual de `x` mais 1."** (Atenção: isto é uma equação matemática `==`, *não* uma atribuição imperativa!)
* **`UNCHANGED <<v1, v2>>`:** Significa exatamente `v1' = v1 /\ v2' = v2`. Em TLA+, se uma ação não disser o que acontece com `v2'`, a lógica permite que `v2'` vire *qualquer coisa do universo* (um elefante ou `-999`)! Por isso toda ação explicita `UNCHANGED` para as variáveis que não modificou [5].
* **Operadores Lógicos e de Conjuntos em TLA+:**
  * `/\` significa **E** ($\land$); `\/` significa **OU** ($\lor$); `~` significa **NÃO** ($\neg$).
  * `\A r \in RM : P(r)` lê-se **"Para todo `r` pertencente ao conjunto `RM`, vale `P(r)`"** ($\forall$).
  * `\E r \in RM : P(r)` lê-se **"Existe pelo menos um `r` em `RM` tal que `P(r)`"** ($\exists$).
  * `[r \in RM |-> "working"]` define uma **função/dicionário** que mapeia cada chave `r` de `RM` para `"working"`.
  * `[rmState EXCEPT ![r] = "prepared"]` significa **"uma nova função idêntica a `rmState`, exceto na chave `r`, que agora vale `"prepared"`"** [5].
* **Passo de Gaguejo (*Stuttering Step*) e `[Next]_vars`:** A expressão `[Next]_vars` é definida como `Next \/ (vars' = vars)`, ou seja: *"ou acontece uma ação válida de `Next`, ou todas as variáveis ficam paradas (`vars' = vars`)"* [5]. Permitir que o sistema dê passos "sem fazer nada" parece estranho à primeira vista, mas é o segredo que permite comparar uma especificação abstrata de 50 linhas com uma implementação detalhada de 500 linhas (**refinamento**): passos internos da implementação são vistos no nível abstrato como passos de *stuttering*!
* **Forma Canónica (`Spec`):** Toda especificação TLA+ segue a receita:
  $$\text{Spec} \triangleq \text{Init} \land \Box[\text{Next}]_{\text{vars}} \land \text{Fairness}$$
  *Como ler em português:* **"O sistema começa num estado satisfazendo `Init`, e em todos os passos futuros ($\Box$) ou executa `Next` ou fica parado (`vars' = vars`), respeitando as regras de justiça `Fairness`."** [5]

### 2. Verificação no TLC
* **`INVARIANT`:** Condição de estado (sem `'`) que deve valer em **todos** os estados alcançáveis ($\Box I$) — usada para *safety* e `TypeOK` [5].
* **`PROPERTY`:** Fórmula temporal completa (como `<>P`, "eventualmente `P`", ou `P ~> Q`, "sempre que `P`, eventualmente `Q`") ou outra especificação TLA+ para provar **refinamento** [5].

---

## 1. Especificação Completa e Comentada Linha a Linha: *Two-Phase Commit* (2PC)

O protocolo **Two-Phase Commit (2PC)** coordena vários bancos de dados (*Resource Managers*, `RM`) através de um Coordenador (*Transaction Manager*, `TM`) para que uma transação distribuída ou **confirme (`committed`) em todos** os bancos, ou **aborte (`aborted`) em todos** — nunca metade confirmado e metade abortado!

```tla
---------------------------- MODULE TwoPhase ----------------------------
EXTENDS Integers, FiniteSets   \* Importa aritmética inteira e conjuntos finitos

CONSTANT RM                    \* Conjunto de nós, ex: {r1, r2, r3} (definido no .cfg)
VARIABLES rmState, tmState, tmPrepared, msgs

vars == <<rmState, tmState, tmPrepared, msgs>>   \* Tupla com todas as variáveis

\* Conjunto de todas as mensagens possíveis que podem circular na rede
Message ==
    [type : {"Prepared"}, rm : RM] \cup [type : {"Commit", "Abort"}]

\* Invariante de Tipos: garante que nenhuma variável recebe lixo
TypeOK ==
    /\ rmState \in [RM -> {"working", "prepared", "committed", "aborted"}]
    /\ tmState \in {"init", "done"}
    /\ tmPrepared \subseteq RM
    /\ msgs \subseteq Message

\* Estado Inicial: todos os RMs trabalhando, TM no início, rede vazia
Init ==
    /\ rmState = [r \in RM |-> "working"]
    /\ tmState = "init"
    /\ tmPrepared = {}
    /\ msgs = {}

\* Ação 1: TM recebe voto "Prepared" de um nó r e regista r em tmPrepared
TMRcvPrepared(r) ==
    /\ tmState = "init"                              \* Pré-condição: TM ainda não decidiu
    /\ [type |-> "Prepared", rm |-> r] \in msgs      \* Mensagem já chegou à rede
    /\ tmPrepared' = tmPrepared \cup {r}             \* Adiciona r ao conjunto de preparados
    /\ UNCHANGED <<rmState, tmState, msgs>>          \* Outras variáveis não mudam

\* Ação 2: TM decide confirmar (só quando TODOS os RMs em RM prepararam!)
TMCommit ==
    /\ tmState = "init"
    /\ tmPrepared = RM                               \* GUARDA CRÍTICA: todos votaram sim
    /\ tmState' = "done"
    /\ msgs' = msgs \cup {[type |-> "Commit"]}       \* Difunde "Commit" na rede
    /\ UNCHANGED <<rmState, tmPrepared>>

\* Ação 3: TM pode abortar a qualquer momento antes de decidir
TMAbort ==
    /\ tmState = "init"
    /\ tmState' = "done"
    /\ msgs' = msgs \cup {[type |-> "Abort"]}        \* Difunde "Abort" na rede
    /\ UNCHANGED <<rmState, tmPrepared>>

\* Ação 4: RM r prepara localmente e envia mensagem "Prepared"
RMPrepare(r) ==
    /\ rmState[r] = "working"
    /\ rmState' = [rmState EXCEPT ![r] = "prepared"]
    /\ msgs' = msgs \cup {[type |-> "Prepared", rm |-> r]}
    /\ UNCHANGED <<tmState, tmPrepared>>

\* Ação 5: RM r decide abortar espontaneamente ANTES de preparar
RMChooseToAbort(r) ==
    /\ rmState[r] = "working"
    /\ rmState' = [rmState EXCEPT ![r] = "aborted"]
    /\ UNCHANGED <<tmState, tmPrepared, msgs>>

\* Ação 6 e 7: RM r recebe decisão final da rede ("Commit" ou "Abort")
RMRcvCommitMsg(r) ==
    /\ [type |-> "Commit"] \in msgs
    /\ rmState' = [rmState EXCEPT ![r] = "committed"]
    /\ UNCHANGED <<tmState, tmPrepared, msgs>>

RMRcvAbortMsg(r) ==
    /\ [type |-> "Abort"] \in msgs
    /\ rmState' = [rmState EXCEPT ![r] = "aborted"]
    /\ UNCHANGED <<tmState, tmPrepared, msgs>>

\* Passo de transição geral: ou TM age, ou algum RM age
Next ==
    \/ TMCommit \/ TMAbort
    \/ \E r \in RM :
        TMRcvPrepared(r) \/ RMPrepare(r) \/ RMChooseToAbort(r)
        \/ RMRcvCommitMsg(r) \/ RMRcvAbortMsg(r)

\* INCONSCIÊNCIA ZERO: Nunca um RM está committed e outro aborted!
Consistent ==
    \A r1, r2 \in RM :
        ~(rmState[r1] = "committed" /\ rmState[r2] = "aborted")

\* Justiça Fraca nas ações de progresso (necessária para liveness, não para Consistent)
Fairness ==
    /\ WF_vars(TMCommit)
    /\ \A r \in RM : WF_vars(TMRcvPrepared(r)) /\ WF_vars(RMRcvCommitMsg(r))

Spec == Init /\ [][Next]_vars /\ Fairness
=========================================================================
```

Repare num truque poderoso de modelagem na linha 12–13 e 40: em TLA+, a rede `msgs` é um **conjunto matemático crescente**. Como um conjunto não tem ordem nem limite, modelar `msgs' = msgs \cup {m}` e testar `m \in msgs` captura **automaticamente** mensagens fora de ordem, atrasos arbitrários e entrega duplicada — em 3 linhas de matemática!

---

## 2. Configurando o TLC e Lendo uma Saída Real de Contraexemplo

O verificador **TLC** precisa de valores concretos e finitos para `CONSTANT RM`, informados no arquivo `TwoPhase.cfg`:

```text
SPECIFICATION Spec
CONSTANTS
    RM = {r1, r2}
INVARIANT
    TypeOK
    Consistent
```

### 2.1 Injetando um Bug e Lendo a Trilha de Erro do TLC
Suponha que um engenheiro distraído comete um erro na linha 36 e remove a guarda `tmPrepared = RM` de `TMCommit` (ou altera `RMChooseToAbort` para permitir abortar mesmo quando `rmState[r] = "prepared"`). Ao rodar `tlc2.TLC -deadlock TwoPhase.tla`, o TLC faz uma busca BFS e imprime **exatamente a sequência mínima de estados até ao bug**:

```text
Error: Invariant Consistent is violated.
Error: The behavior up to this point is:
State 1: <Initial predicate>
/\ rmState = (r1 :> "working" @@ r2 :> "working")
/\ tmState = "init"
/\ tmPrepared = {}
/\ msgs = {}

State 2: <RMPrepare(r1) line 43, col 5 to line 46, col 42 of module TwoPhase>
/\ rmState = (r1 :> "prepared" @@ r2 :> "working")
/\ tmState = "init"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1]}

State 3: <RMChooseToAbort(r2) line 49, col 5 to line 51, col 48 of module TwoPhase>
/\ rmState = (r1 :> "prepared" @@ r2 :> "aborted")
/\ tmState = "init"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1]}

State 4: <TMCommit line 35, col 5 to line 39, col 40 of module TwoPhase>
/\ rmState = (r1 :> "prepared" @@ r2 :> "aborted")
/\ tmState = "done"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1], [type |-> "Commit"]}

State 5: <RMRcvCommitMsg(r1) line 54, col 5 to line 56, col 48 of module TwoPhase>
/\ rmState = (r1 :> "committed" @@ r2 :> "aborted")
/\ tmState = "done"
/\ tmPrepared = {}
/\ msgs = {[type |-> "Prepared", rm |-> r1], [type |-> "Commit"]}
```

**Como ler essa saída:**
1. **`State 1` (`Init`):** ambos `r1` e `r2` começam em `"working"`.
2. **`State 2` (`RMPrepare(r1)`):** `r1` prepara e envia `"Prepared"`.
3. **`State 3` (`RMChooseToAbort(r2)`):** `r2` decide abortar unilateralmente enquanto ainda estava `"working"`.
4. **`State 4` (`TMCommit` sem a guarda!):** O coordenador falha em checar `tmPrepared = RM` e envia `"Commit"` mesmo sem `r2` ter preparado!
5. **`State 5` (`RMRcvCommitMsg(r1)`):** `r1` torna-se `"committed"` enquanto `r2` já está `"aborted"`, violando `Consistent` em 5 passos!

Ao restaurar `tmPrepared = RM` em `TMCommit` (e usar `-deadlock` pois quando todos chegam em `"committed"`/`"aborted"` a transação terminou legitimamente), o TLC explora todos os estados alcançáveis para `RM = {r1, r2, r3}` e reporta: `Model checking completed. No error has been found.`

---

## 3. PlusCal e Verificação de Refinamento

* **PlusCal:** Para algoritmos com memória partilhada e ponteiros de execução (`while`, `await`, `process`), escrever fluxos de controle manualmente com `pc` em TLA+ puro é verboso. O **PlusCal** oferece sintaxe parecida com código imperativo que o compilador traduz automaticamente para `Init` e `Next` em TLA+ puro [5].
* **Refinamento (`INSTANCE`):** Se você tiver uma especificação simples e atómica de transação (`TCommit.tla`, onde todos mudam juntos num único passo sem rede nem coordenador), pode adicionar `TC == INSTANCE TCommit` em `TwoPhase.tla` e pedir ao TLC `PROPERTY TC!Spec`. O TLC provará que **todo** traço do 2PC com mensagens é um comportamento válido de `TCommit` [5]!

---

## 4. Armadilhas Críticas

1. **Esquecer `UNCHANGED` numa ação:** Toda variável omitida numa ação fica livre para assumir qualquer valor, causando erros do TLC (`Successor state is not completely specified`) ou comportamentos absurdos.
2. **Alarme Falso de `Deadlock reached` em Protocolos que Terminam:** Por padrão, o TLC assume que o sistema deve rodar para sempre. Quando uma transação 2PC termina legitimamente, nenhuma ação está mais habilitada e o TLC acusa *deadlock*. Use `-deadlock` apenas depois de confirmar que parar naquele estado é o esperado, ou adicione uma ação explícita `Terminating == (\A r \in RM : rmState[r] \in {"committed", "aborted"}) /\ UNCHANGED vars`!
3. **Escrever `WF_vars(Next)` em vez de `WF_vars(Acao)`:** Aplicar justiça fraca sobre toda a disjunção `Next` exige apenas que *alguma* ação ocorra, permitindo que um nó gire em falso enquanto outro morre de inanição. Sempre coloque `WF`/`SF` por ação individual [5, 38].
4. **Omitir `TypeOK`:** Sem `TypeOK` na lista de `INVARIANT`, um erro de digitação como `"commited"` (com um `t`) nunca dispara erro de tipo em TLA+ e faz invariantes passarem silenciosamente!

---

## 5. Roteiro de Laboratório (Semana 15 — Parte 2)

Baseado no roteiro da Semana 15 [5]:

1. **Ambiente TLA+:**
   * Instale a extensão oficial **TLA+** no VS Code (ou TLA+ Toolbox) junto com Java JDK 11+.
2. **Verificação e Injeção de Falhas no `TwoPhase.tla`:**
   * Crie `TwoPhase.tla` e `TwoPhase.cfg` com `RM = {r1, r2, r3}`.
   * Rode o TLC primeiro **sem** `-deadlock` para observar o alerta quando a transação conclui; depois adicione a ação `Terminating` (ou `-deadlock`) e confirme `0 errors`.
   * **Experimento 1 (Safety):** Remova `tmPrepared = RM` de `TMCommit` e leia cada estado do contraexemplo impresso pelo TLC.
   * **Experimento 2 (Liveness):** Adicione a propriedade `AllCommitIfNoAbort == (\A r \in RM : rmState[r] # "aborted") ~> (\A r \in RM : rmState[r] = "committed")` e compare o resultado com e sem o bloco `Fairness`.

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub (recursos de TLA+, TLC e *Specifying Systems* de Leslie Lamport).
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 3: *Fairness*).

---

## Navegação

* **Topo:** [Índice do Estágio 08](./README.md)
* **Anterior:** [01 — Busca Explícita e Redução por Ordem Parcial (POR)](./01-explicit-search-and-partial-order-reduction.md)
* **Próximo:** [03 — Estudo de Caso Industrial: Sistemas Distribuídos na AWS](./03-aws-distributed-systems-case-study.md)
