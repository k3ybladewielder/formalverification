# Estágio 08: Explicit-State Model Checking (TLA+ e SPIN)

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## Por que este estágio importa

No Estágio 07 aprendemos a modelar sistemas no papel como Sistemas de Transição e a verificar propriedades LTL usando Autómatos de Büchi. Porém, fazer isso à mão para um sistema real de 10.000 ou 10.000.000 de estados é impossível. Precisamos de ferramentas automáticas que construam o grafo de estados em memória RAM e encontrem bugs em segundos.

Esta é a missão do **Explicit-State Model Checking** (*verificação de estados explícitos*): o verificador guarda cada estado alcançado individualmente numa tabela *hash* e percorre as transições por busca em largura (**BFS**) ou em profundidade (**DFS**) [1, 13, 38]. Para impedir que processos concorrentes afoguem a memória com milhões de ordens redundantes, essas ferramentas aplicam **Redução por Ordem Parcial (POR)**, redução por **simetria** e *bitstate hashing* [1, 13, 38].

O **Estágio 08 (Semanas 15 e 16)** coloca nas suas mãos as duas ferramentas explícitas mais influentes da engenharia de software e protocolos: **TLA+ / TLC**, a linguagem matemática criada por Leslie Lamport que encontrou bugs críticos de 35 passos no DynamoDB e no S3 da **AWS** [5], e **SPIN / Promela**, o verificador clássico da Bell Labs que compila modelos concorrentes em código C otimizado e depura falhas passo a passo com `spin -t -p` [1, 38].

---

## Pré-requisitos e Guia de Símbolos

Este estágio assume apenas o domínio de Sistemas de Transição ($TS$), *safety*/*liveness*, justiça (WF/SF) e LTL do Estágio 07. Consulte os símbolos novos abaixo:

| Símbolo / Termo | Nome | Como ler em português | Significado prático |
| :--- | :--- | :--- | :--- |
| $\text{ample}(s)$ | *Ample set* | "Subconjunto suficiente de ações em $s$" | Ações escolhidas pela POR em vez de expandir todo $\text{enabled}(s)$ [38] |
| $\text{LTL}_{\setminus \bigcirc}$ | LTL sem operador *Next* | "LTL sem contar passos individuais" | Fragmento invariante a *stuttering* preservado pela POR [38] |
| $x$ e $x'$ | Variável atual e *prime* | "$x$ agora e $x'$ no próximo estado" | Notação do TLA+ para relacionar antes e depois numa ação [5] |
| `[Next]_vars` | Ação ou gaguejo | "Ou `Next` ocorre, ou `vars` não muda" | Permite passos de *stuttering* (`vars' = vars`) em TLA+ [5] |
| `UNCHANGED <<v1, v2>>` | Variáveis inalteradas | "`v1' = v1` e `v2' = v2`" | Evita que variáveis não citadas mudem arbitrariamente em TLA+ [5] |
| `WF_vars(A)` / `SF_vars(A)` | Justiça em TLA+ | "Justiça Fraca / Forte sobre a ação `A`" | Garante que a ação `A` progride conforme WF/SF do Estágio 07 [5, 38] |
| `proctype` / `chan` | Processo e canal Promela | "Definição de processo / fila FIFO" | Primitivas do SPIN para modelar threads e troca de mensagens [1] |
| `never claim` | Reivindicação de erro | "Autómato de Büchi de $\neg\varphi$ no SPIN" | Código Promela gerado automaticamente a partir de `ltl` [1, 38] |

---

## Fluxo Conceitual do Estágio

```mermaid
flowchart LR
    ALG["01 — Busca Explícita (BFS / DFS) e POR (Ample Sets, Simetria)"] -->|"Sustenta Motores Explícitos"| TLA["02 — TLA+ e Verificador TLC (Init ∧ □[Next]_vars ∧ Fairness)"]
    TLA -->|"Caso Real na Nuvem"| AWS["03 — Estudo de Caso AWS (S3, DynamoDB, EBS, Locks)"]
    ALG -->|"Motor NDFS + Never Claims"| SPIN["04 — SPIN, Promela e Depuração (spin -a, ./pan, spin -t -p)"]
```

---

## Índice de Tópicos

| # | Documento | Foco Teórico e Algorítmico | Impacto em Verificação de Modelos |
| :--- | :--- | :--- | :--- |
| **01** | [Busca Explícita e Redução por Ordem Parcial (POR)](./01-explicit-search-and-partial-order-reduction.md) | BFS vs. DFS, busca *on-the-fly*, POR evitando $2^n$ intercalações passo a passo, regras C0–C3 de Peled, simetria e *Bitstate Hashing* | Impede que ações independentes multipliquem exponencialmente o espaço de estados [1, 13, 38] |
| **02** | [Especificação Temporal de Ações em TLA+ e Verificador TLC](./02-tla-plus-and-tlc.md) | Variáveis $x/x'$, `UNCHANGED`, `EXCEPT`, `TwoPhase.tla` comentado linha a linha, saída real de contraexemplo do TLC, `WF`/`SF` e refinamento | Permite projetar e depurar algoritmos distribuídos antes de escrever código [5] |
| **03** | [Estudo de Caso Industrial: Sistemas Distribuídos na AWS](./03-aws-distributed-systems-case-study.md) | Lições concretas de Newcombe et al. (2015): DynamoDB (bug de 35 passos), S3, EBS, *locks*, *Small Scope Hypothesis* e lacuna modelo–código | Mostra o retorno prático de modelagem formal na engenharia de nuvem [5] |
| **04** | [SPIN, Promela e Depuração por Contraexemplos](./04-spin-promela-and-debugging.md) | `proctype`, canais `[0]` e `[N]`, `atomic`/`d_step`, modelo completo com bug injetado, `spin -a`, compilação `pan` e leitura de `spin -t -p` | Fluxo completo de caça a *race conditions*, *deadlocks* e violações LTL [1, 38] |

---

## Plano Semanal (Semanas 15 e 16)

* **Semana 15 — Busca Explícita, POR e TLA+ / TLC:**
  * Leia os módulos **01**, **02** e **03** junto ao artigo da AWS (Newcombe et al., 2015) e capítulos selecionados de *Specifying Systems* [5, 13, 38].
  * Faça o cálculo manual de redução por ordem parcial ($2^n \to n+1$) e verifique o caso do ciclo C3.
  * Instale a extensão **TLA+** no VS Code (ou TLA+ Toolbox) + JDK 11+, escreva `TwoPhase.tla`, injete a falha em `TMCommit`, leia a trilha de erro do TLC e depois corrija e adicione `WF_vars(...)`.
* **Semana 16 — SPIN, Promela e Depuração de Protocolos:**
  * Leia o módulo **04** e o Capítulo 8 de Baier & Katoen [1, 38].
  * Instale **SPIN** e `gcc`, implemente em Promela o algoritmo de Peterson ou o *Alternating Bit Protocol* (ABP), execute `spin -a`, compile `pan.c` e rode `./pan -a -f`.
  * Injete uma condição de corrida (`assert` falho), um *deadlock* (`invalid end state`) e uma omissão de `-f` (*lasso* LTL), depurando cada trilha com `spin -t -p -g -l` até obter `errors: 0`.

---

## Guia Rápido: Quando Usar TLA+ vs. SPIN

| Critério | TLA+ / TLC | SPIN / Promela |
| :--- | :--- | :--- |
| **Melhor para** | Algoritmos distribuídos, consenso, replicação, conjuntos e mapas [5] | Protocolos de rede ponto a ponto, canais FIFO, drivers e *locks* estilo C [1] |
| **Representação de rede** | Conjuntos matemáticos (`msgs' = msgs \cup {m}`) | Canais explícitos tipados (`chan q = [N] of { ... }`) |
| **Otimizações nativas** | Simetria (`SYMMETRY`), BFS multi-thread | POR (*Ample Sets*), NDFS, *Bitstate Hashing* [1, 38] |

---

## Checklist do Entregável

Ao concluir este estágio, verifique se completou os itens abaixo [1, 5, 38]:

- [ ] Demonstrei por que POR reduz $2^n$ estados intermediários de ações independentes sem perder bugs de $\text{LTL}_{\setminus \bigcirc}$ e o papel da regra C3 contra ciclos infinitos.
- [ ] Modelei e verifiquei uma especificação TLA+ no TLC (`INVARIANT` e `PROPERTY` sob `WF`/`SF`), capturando pelo menos um contraexemplo real após injetar um bug.
- [ ] Listei as lições do estudo da AWS (Newcombe et al., 2015) explicando por que testes e revisões falham em sequências longas de falhas assíncronas.
- [ ] Compilei e rodei um modelo Promela no SPIN (`spin -a` + `gcc` + `./pan -a -f`), li a saída de `spin -t -p -g -l` (incluindo `<<<<<START OF CYCLE>>>>>`) e atingi `errors: 0`.

---

## Navegação

* **Topo:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Estágio Anterior:** [← Estágio 07: Sistemas de Transição e Lógicas Temporais](../stage-07/README.md)
* **Começar Leitura:** [01 — Busca Explícita e Redução por Ordem Parcial (POR)](./01-explicit-search-and-partial-order-reduction.md)
* **Próximo Estágio:** [Estágio 09: Symbolic Model Checking (BDDs e BMC) →](../stage-09/README.md)
