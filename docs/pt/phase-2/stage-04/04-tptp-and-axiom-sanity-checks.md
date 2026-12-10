# 04 — Formato TPTP e Testes de Sanidade sobre Axiomas

[Índice do Estágio](./README.md) | [Anterior: 03 — Algoritmo Given Clause, Vampire (AVATAR/ALASCA) e E Prover](./03-given-clause-vampire-e-prover.md) | [Próximo Estágio: 05 — Verificação Dedutiva de Programas (*Auto-Active*) →](../stage-05/README.md)

---

Imagine este cenário catastrófico em produção: você formaliza 15 regras de controle de acesso da sua empresa em TPTP (`admin`, `guest`, `can_write`, `can_delete`) e submete ao Vampire a conjetura *"nenhum convidado pode apagar o banco de produção"*. O Vampire responde **`SZS status Theorem`** em **2 milissegundos**! Você comemora — até descobrir que dois dos seus axiomas entraram em contradição oculta (`admin(root)` junto com `guest(root)`), tornando o sistema inteiro inconsistente.

Na lógica clássica, uma base de axiomas inconsistente prova **absolutamente qualquer coisa** — inclusive que `1 = 0` ou que seu sistema é seguro quando não é (*Princípio da Explosão*) [31]. Pior ainda: existe uma falha mais sutil chamada **colapso de domínio (*domain collapse*)**, em que os axiomas *não* se contradizem, mas só admitem um universo minúsculo com **1 único elemento** onde tudo é igual a tudo! Por isso, escrever arquivos **TPTP** profissionais exige rodar sempre uma bateria obrigatória de **testes de sanidade** com Vampire e **Mace4** [31].

---

## Conceitos Fundamentais e Terminologia

* **TPTP (*Thousands of Problems for Theorem Provers*):** Formato padrão internacional de entrada e saída para ATPs, com três dialetos principais [17, 19, 31]:
  * `cnf`: Forma Normal Clausal pura (sem quantificadores escritos; toda variável em maiúscula é $\forall$).
  * `fof`: *First-Order Form* não tipada (`!` $\forall$, `?` $\exists$, `&` $\land$, `|` $\lor$, `~` $\neg$, `=>` $\rightarrow$, `<=>` $\leftrightarrow$, `!=` $\neq$).
  * `tff`: *Typed First-Order Form* com tipos explícitos (`$tType`, `$o`, `$int`, `$real` e aritmética `$sum`, `$difference`, `$less`, `$greatereq`).
* **Regra de Maiúsculas/Minúsculas em TPTP:** Convenção sintática rígida estilo Prolog! Nomes iniciando com **MAIÚSCULA** (`X`, `User`, `U`) são **variáveis**; nomes iniciando com **minúscula** (`alice`, `root`, `zero`) são **constantes, funções ou predicados**.
* **Ontologia SZS:** Padronização dos vereditos dos provadores [17]:
  * `Theorem`: $S_0 = \Gamma \cup \{\neg C\}$ foi refutado ($\Gamma \models C$).
  * `CounterSatisfiable`: os axiomas $\Gamma$ são verdadeiros em algum modelo onde a conjetura $C$ é **falsa** ($C$ é inválida!).
  * `Satisfiable` / `Unsatisfiable`: veredito quando não há `conjecture` (ou em arquivos `cnf`).
* **Princípio da Explosão (*Ex Falso Quodlibet*):** Lei da lógica clássica segundo a qual de uma contradição ($\bot$) segue qualquer proposição $C$:

  $$\bot \;\models\; C \quad \text{para toda fórmula } C$$

  * **Como ler em português:** Se os axiomas implicam falsidade ($\bot$), então qualquer afirmação $C$ — verdadeira ou absurda — é automaticamente consequência lógica desses axiomas.
  * **Exemplo concreto:** Se temos `can_write(root)` e `~can_write(root)`, podemos provar que `2 + 2 = 5` ou `alice = bob` por resolução binária imediata!
* **Colapso de Domínio (*Domain Collapse*):** Erro sutil de modelagem onde os axiomas **não** provam `$false`, mas obrigam o domínio a ter tamanho $|D| = 1$ (todos os objetos do universo são iguais entre si: $\forall x, y.\, x = y$) [31].
* **Buscador de Modelos Finitos (`Mace4` / `vampire --mode casc_sat`):** Ferramenta que busca estruturas concretas finitas ($|D| = 1, 2, 3, \dots$) onde os axiomas são verdadeiros — usada tanto para achar contraexemplos quanto para **provar que seus axiomas admitem um modelo real com $|D| \ge 2$** [5, 31].

---

## 1. Guia Rápido de Sintaxe TPTP (`cnf`, `fof`, `tff`)

| Construção | Matemática | Sintaxe `fof` / `tff` | Sintaxe `cnf` |
| :--- | :--- | :--- | :--- |
| Para todo / Existe | $\forall x,\; \exists y$ | `![X]: (...)`, `?[Y]: (...)` | Variáveis `X` implícitas ($\forall$) |
| E / Ou / Não | $\land,\; \lor,\; \neg$ | `&`, `\|`, `~` | Cláusulas separadas / `\|` / `~` |
| Implica / Equiv | $\rightarrow,\; \leftrightarrow$ | `=>`, `<=>` | *(Não existe; já clausificado)* |
| Igual / Diferente | $=,\; \neq$ | `=`, `!=` | `=`, `!=` |
| Tipos `tff` | Booleano / Inteiro | `$o`, `$int`, `$tType` | *(Não tipado)* |
| Aritmética `tff` | $+,\; <,\; \ge$ | `$sum(A,B)`, `$less(A,B)`, `$greatereq(A,B)` | *(Não aplicável)* |

### Exemplo Executável `tff` e `cnf`
Salve como `rbac_tff.p`:
```prolog
tff(user_type, type, user: $tType).
tff(alice_decl, type, alice: user).
tff(bob_decl, type, bob: user).
tff(level_decl, type, level: user > $int).
tff(can_delete_decl, type, can_delete: user > $o).

tff(ax_distinct, axiom, alice != bob).
tff(ax_alice, axiom, level(alice) = 10).
tff(ax_bob, axiom, level(bob) = 2).
tff(ax_policy, axiom, ![U: user]: (can_delete(U) <=> $greatereq(level(U), 5))).

tff(conj_policy, conjecture, can_delete(alice) & ~can_delete(bob)).
```
E o equivalente direto em `cnf` (`socrates_cnf.p` — já negando a conjetura como `negated_conjecture`):
```prolog
cnf(ax_rule, axiom, ~human(X) | mortal(X)).
cnf(ax_fact, axiom, human(socrates)).
cnf(conj_neg, negated_conjecture, ~mortal(socrates)).
```
Saída nos provadores:
```bash
$ vampire --mode casc -t 5 rbac_tff.p
% SZS status Theorem for rbac_tff

$ eprover --auto socrates_cnf.p
% SZS status Unsatisfiable for socrates_cnf
```

---

## 2. Protocolo de 4 Testes de Sanidade sobre Axiomas

Antes de aceitar qualquer teorema sobre um conjunto novo de axiomas $\Gamma$, execute sempre estes 4 testes [31]:

```mermaid
flowchart TD
    AX["Base de Axiomas Gamma"] --> T1["Teste 1: Conjetura $false (Explosão)"]
    T1 -->|"SZS status Theorem"| ERR1["CRÍTICO: Axiomas Inconsistentes! Corrigir Gamma"]
    T1 -->|"Timeout / CounterSatisfiable"| T2["Teste 2: Conjetura Absurda (ex: a = b)"]
    T2 -->|"SZS status Theorem"| ERR2["ALERTA: Contradição ou Colapso de Domínio (|D|=1)!"]
    T2 -->|"Não provou"| T3["Teste 3: Buscar Modelo Finito (Mace4 / casc_sat com |D| >= 2)"]
    T3 -->|"Modelo encontrado"| T4["Teste 4: Provar Conjeturas Reais"]
    T3 -->|"Sem modelo finito"| WARN["Confirmar se Gamma exige domínio infinito (ex: Peano)"]
    T4 --> OK(["SZS status Theorem Auditado e Confiável"])
```

---

## 3. Teste Real 1: Detectando Explosão de Axiomas (`$false`)

Salve `policy_explosion.p` com um conflito oculto entre papéis de acesso:

```prolog
% policy_explosion.p — Contem contradicao oculta!
fof(ax1, axiom, ![U]: (admin(U) => can_write(U))).
fof(ax2, axiom, ![U]: (guest(U) => ~can_write(U))).
fof(ax3, axiom, admin(root)).
fof(ax4, axiom, ![U]: (guest(U) | admin(U))).
% Bug acidental: root recebeu tambem o papel guest!
fof(ax5, axiom, guest(root)).

% Teste de sanidade 1: perguntar se os axiomas provam absurdo ($false)
fof(sanity_false, conjecture, $false).
```
Saída comentada do Vampire:
```bash
$ vampire --mode casc -t 5 policy_explosion.p
% SZS status Theorem for policy_explosion
% ...
% cnf: admin(root), ~admin(X) | can_write(X), guest(root), ~guest(X) | ~can_write(X) -> $false
```
**FALHA CRÍTICA!** Os axiomas provaram `$false`. Qualquer conjetura absurda (`alice = bob` ou `~can_write(alice)`) daria `Theorem` falsamente por *Ex Falso Quodlibet*! Removendo `ax5` (e definindo `guest(bob)` em vez de `guest(root)`), o Teste 1 deixa de provar `$false` e retorna `CounterSatisfiable` / `Timeout`.

---

## 4. Teste Real 2: Detectando Colapso de Domínio ($|D| = 1$) no Mace4 e Vampire

Suponha agora `queue_collapse.p`, que **passa** no Teste 1 (não prova `$false`!), mas obriga todo objeto a colapsar em `nil`:

```prolog
% queue_collapse.p — Passa no teste $false, mas só admite modelo com |D| = 1!
fof(ax_nil, axiom, ![X]: head(X) = nil).
fof(ax_inj, axiom, ![X, Y]: (head(X) = head(Y) => X = Y)).

% Teste 3: exigir pelo menos 2 elementos distintos no domínio
fof(at_least_two, axiom, ?[X, Y]: X != Y).
```
Executando `--mode casc_sat` no Vampire:
```bash
$ vampire --mode casc_sat -t 5 queue_collapse.p
% SZS status Unsatisfiable for queue_collapse
```
E executando o mesmo modelo no **Mace4** (`queue_test.in`):
```prolog
formulas(assumptions).
  all x (head(x) = nil).
  all x all y (head(x) = head(y) -> x = y).
end_of_list.
```
```bash
$ mace4 -n 1 -N 4 -f queue_test.in
============================== MODEL =================================
interpretation( 1, [number=1, seconds=0], [
    function(nil, [ 0 ]),
    function(head(_), [ 0 ])
]).
============================== end of model ==========================

$ mace4 -n 2 -f queue_test.in
Exiting with failure (SEARCH FAILED)
```
**Diagnóstico:** Só existe modelo para `|D| = 1`! Ao corrigir `ax_nil` (por exemplo, permitindo elementos além de `nil` e removendo a constância global `head(X) = nil`), o Mace4 encontra imediatamente um modelo saudável com $|D| = 2$:
```text
============================== MODEL =================================
interpretation( 2, [number=1, seconds=0], [
    function(nil, [ 0 ]),
    function(head(_), [ 0, 1 ])
]).
============================== end of model ==========================
```
Esse modelo concreto prova de forma irrefutável que seus axiomas são consistentes **e** suportam múltiplos objetos distintos [31]!

---

## Armadilhas Comuns

1. **Trocar maiúscula por minúscula em TPTP:** Escrever `admin(Alice)` em `fof` transforma `Alice` numa **variável universal** ($\forall \text{Alice}.\, \text{admin}(\text{Alice})$ — "todo ser do universo é admin"!) em vez da constante `alice`! Sempre use minúsculas para constantes/funções/predicados e maiúsculas apenas para variáveis quantificadas.
2. **Esquecer o ponto final `.` nas linhas TPTP:** Erros de *parse* no Vampire ou E Prover geralmente apontam para a linha *seguinte* à fórmula sem ponto final.
3. **Achar que ausência de modelo finito sempre indica erro:** Se os axiomas modelam os números naturais infinitos (Peano: `s(X) != zero` e `s(X) = s(Y) => X = Y`), não existe modelo finito algum — o Mace4 falhará para todo $n$, o que é esperado. Mas para políticas de acesso ou máquinas finitas, ausência de modelo no Mace4 denuncia bug imediato [31].

---

## Roteiro de Laboratório (Semana 8 — Parte 2)

1. Escreva um arquivo TPTP (`fof` ou `tff`) modelando um domínio próprio (controle de acesso RBAC, grafo acíclico de dependências ou regras de negócio) [31].
2. Execute a bateria completa dos **4 testes de sanidade**:
   * *(1)* Conjetura `$false` no Vampire (confirmar que **não** dá `Theorem`).
   * *(2)* Conjetura absurda conhecida (ex.: `alice = bob`).
   * *(3)* Busca de modelo finito com **Mace4** (`mace4 -n 2`) ou **Vampire** (`--mode casc_sat` com `?[X, Y]: X != Y`), salvando o `interpretation(2, ...)` obtido [31].
   * *(4)* Prova das conjeturas reais com `SZS status Theorem`.
3. Traduza o problema para `tff` usando `$int` e teste regras numéricas quantificadas no Vampire [6, 17].

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notas](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
