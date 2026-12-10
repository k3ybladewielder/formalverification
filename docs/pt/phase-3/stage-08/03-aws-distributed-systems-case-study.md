# 03 — Estudo de Caso Industrial: Sistemas Distribuídos na AWS

[Índice do Estágio 08](./README.md) | [Anterior: 02 — Especificação Temporal de Ações em TLA+ e TLC](./02-tla-plus-and-tlc.md) | [Próximo: 04 — SPIN, Promela e Depuração por Contraexemplos](./04-spin-promela-and-debugging.md)

---

Durante décadas, um mito travou a adoção de métodos formais fora da indústria aeroespacial e de microprocessadores: *"Verificação formal exige uma equipa de doutorados, leva anos para provar um único programa e não acompanha o ritmo ágil da engenharia de software."* Em 2015, engenheiros da **Amazon Web Services (AWS)** — Chris Newcombe, Tim Rath, Fan Zhang, Bogdan Munteanu, Marc Brooker e Michael Deardeuff — derrubaram esse mito ao publicar na *Communications of the ACM* o relato *"How Amazon Web Services Uses Formal Methods"* [5].

O artigo mostrou como engenheiros de sistemas distribuídos comuns aprenderam **TLA+ e TLC** e descobriram falhas graves e subtis em serviços fundamentais da nuvem — **S3**, **DynamoDB**, **EBS (*Elastic Block Store*)** e **gerenciadores internos de *locks* distribuídos** — falhas que haviam sobrevivido a revisões rigorosas de especialistas e a extensas baterias de testes automatizados [5].

---

## Conceitos e Terminologia

### 1. Vocabulário de Falhas em Sistemas Distribuídos
* **Falha *Crash-Stop* vs. *Crash-Recovery*:** Em *crash-stop*, um servidor que cai nunca mais volta; em *crash-recovery* (o caso real na nuvem), o servidor reinicia perdendo toda a memória RAM volátil, mantendo apenas o que gravou previamente em disco antes da queda.
* **Partição de Rede (*Network Partition*):** Quando cabos, *switches* ou sobrecargas isolam dois grupos de servidores: o Grupo A acha que o Grupo B morreu, e o Grupo B acha que o Grupo A morreu, embora ambos continuem vivos e atendendo clientes.
* ***Split-Brain* ("Cérebro Dividido"):** O pior pesadelo de armazenamento replicado: durante uma partição ou atraso extremo de mensagens, dois servidores distintos acreditam simultaneamente ser o **líder exclusivo** (ou dono do *lease*) e aceitam escritas conflitantes, corrompendo dados de clientes.
* ***Lease* (Concessão Temporária) e Época (*Epoch* / *Term*):** Um *lease* é uma trava com prazo de validade; uma *época* é um número crescente que identifica gerações de liderança, impedindo que um líder antigo atrasado sobrescreva decisões de um líder mais novo.
* **Hipótese do Modelo Finito (*Small Scope Hypothesis*):** Observação empírica crucial para o uso do TLC: quase todos os bugs lógicos de protocolos distribuídos já aparecem em instâncias minúsculas — por exemplo, 2 a 3 nós, poucas mensagens e 1 ou 2 falhas [5].

---

## 1. Por que Testes e Revisões Falham em Sistemas Distribuídos?

Na AWS, serviços como S3, DynamoDB e EBS executam em dezenas de milhares de máquinas continuamente. Eventos considerados "raros" num laboratório (perda de pacotes, pausa longa de *garbage collection*, reinício durante uma reconfiguração de réplicas) acontecem **todos os dias** em escala global [5]. Nesse cenário, os métodos tradicionais falham por três razões estruturais [5]:

1. **Testes Unitários, de Integração e *Fuzzing*:** Mesmo injetando falhas aleatórias milhões de vezes, um teste aleatório escolhe **uma** sequência entre trilhões de combinações possíveis. Se um bug exigir uma sequência específica de **dezenas de passos concorrentes** numa ordem rara, a probabilidade de um teste aleatório acertar essa sequência é praticamente zero.
2. **Revisão Humana de Código e Design:** Engenheiros humanos raciocinam muito bem sobre o "caminho feliz" e sobre uma falha isolada ("e se o líder cair agora?"). Porém, quando três eventos assíncronos se cruzam — *Nó A sofre atraso de rede + Nó B inicia troca de configuração + Nó C reinicia do disco e lê uma mensagem antiga* — a mente humana perde o rastro das combinações de estado.
3. **O Custo Assimétrico do Erro:** Em infraestrutura de nuvem, um bug de protocolo raramente gera apenas um `HTTP 500` visível; pode causar **perda silenciosa de dados** ou **divergência permanente entre réplicas**, problemas gravíssimos para o negócio [5].

### 1.1 Exemplo Concreto de Como Um Bug de Protocolo Escapa à Revisão

Considere um protocolo simplificado de *lock* distribuído com *leases*, onde apenas o detentor atual pode gravar num volume:
1. O servidor **A** obtém o *lease* na época `e = 1`.
2. **A** sofre uma pausa longa (ou atraso na rede) e acha que o seu *lease* ainda é válido.
3. O coordenador deteta que o *lease* de **A** expirou e concede um novo *lease* na época `e = 2` para o servidor **B**.
4. **B** começa a gravar dados no volume.
5. **Nesse exato instante**, a mensagem de escrita atrasada que **A** havia enviado na época `1` chega ao disco do volume — e se o disco não validar a época `e` dentro de cada operação atómica de escrita (ou se **A** não recarregar a época após um reinício parcial), a escrita velha de **A** sobrescreve a escrita nova de **B**!

Um revisor humano olha para o código de **A**, vê `if (tenho_lease) escreve();`, e aprova! Um teste unitário rápido onde o *lease* não expira a meio da chamada de escrita também passa! Já o **TLC**, modelando explicitamente atraso arbitrário de mensagens (`msgs' = msgs \cup {m}`) e expiração de *lease*, encontra essa intercalação em segundos:

```mermaid
sequenceDiagram
    participant A as "Servidor A (Época 1)"
    participant Coord as "Coordenador de Leases"
    participant B as "Servidor B (Época 2)"
    participant Disco as "Volume de Armazenamento"

    A->>Coord: Adquire lease (época = 1)
    A->>A: Pausa longa / atraso de rede após checar "tenho_lease"
    Note over Coord: Timeout! Coordenador expira lease de A
    Coord->>B: Concede novo lease (época = 2)
    B->>Disco: Grava bloco X (novo valor, época = 2)
    A->>Disco: Chega escrita atrasada de A (época = 1)!
    Note over Disco: Se o disco não validar época = 2, A corrompe bloco X!
```

Se além disso **B** reiniciar (*crash-recovery*) e perder uma variável volátil que guardava a última época conhecida, temos exatamente o tipo de sequência de múltiplos passos assíncronos que testes tradicionais não exercitam [5].

---

## 2. O Que a AWS Descobriu com TLA+ (Newcombe et al., 2015)

O artigo de Newcombe et al. (2015) [5] documentou o uso prático de TLA+ (e PlusCal) + TLC por engenheiros da AWS em múltiplos sistemas centrais:

| Serviço / Componente AWS | O que foi modelado em TLA+ | Descoberta e Impacto Documentado no Artigo |
| :--- | :--- | :--- |
| **S3** | Protocolos internos de gestão de estado, replicação e tolerância a falhas | Descobriu *bugs* subtis em algoritmos novos ainda em fase de projeto; deu segurança para aplicar otimizações agressivas sem quebrar invariantes [5] |
| **DynamoDB** | Protocolo de replicação e associação de grupo (*membership* / consenso multi-réplica) | Encontrou um **bug real com um contraexemplo de 35 passos** envolvendo falhas e reconfigurações simultâneas que já havia passado por todas as revisões de projeto [5]! |
| **EBS (*Elastic Block Store*)** | Gestão de volumes replicados e recuperação após falhas | Identificou falhas em casos extremos de recuperação que levariam meses para surgir em testes ou apareceriam apenas sob carga extrema em produção [5] |
| **Gerenciador Interno de *Locks* Distribuídos** | Protocolo de *leases* e deteção de falhas | Revelou violações de exclusão mútua sob atrasos de mensagens e relógios, orientando correções antes da implantação [5] |

```mermaid
flowchart TD
    DESIGN["Documento de Design e Revisão Humana"] -->|"Formalização em TLA+ (100 a 1000 linhas)"| SPEC["Especificação Matemática + Invariantes"]
    SPEC -->|"Exploração Exaustiva pelo TLC (Modelo Pequeno)"| TLC["Verificador TLC (BFS / DFS)"]
    TLC -->|"Contraexemplo Encontrado (ex: 35 passos no DynamoDB)"| FIX["Correção do Algoritmo Antes de Codificar"]
    FIX --> SPEC
    TLC -->|"0 Erros + Otimizações Validadas"| PROD["Implementação em Produção com Confiança"]
```

### 2.1 Por que Escolheram TLA+ em Vez de Outras Abordagens?

No artigo, os autores explicam que avaliaram provadores interativos de teoremas (como Rocq/Isabelle, vistos no Estágio 06), mas escolheram **TLA+ / TLC** para o projeto de protocolos distribuídos porque [5]:
* Engenheiros de sistemas aprendem TLA+ e escrevem especificações úteis em **cerca de 2 a 3 semanas** de estudo/prática, sem precisar de doutorado em lógica [5].
* Especificações típicas da AWS têm entre **100 e 1.000 linhas**, sendo concisas o bastante para evoluir junto com o projeto [5].
* O retorno de erro do TLC é **imediato e concreto** (uma sequência numerada de estados até ao bug), enquanto provas manuais demoram muito mais sempre que o algoritmo muda.

---

## 3. Quatro Lições de Engenharia do Caso AWS

As conclusões metodológicas de Newcombe et al. (2015) formam o padrão-ouro para aplicar *model checking* na indústria [5]:

1. **Verifique o *Design*, Não Só o Código:** Descobrir um erro de protocolo de 35 passos *antes* de escrever milhares de linhas de código de produção economiza meses de reescrita e evita incidentes graves em produção [5].
2. **Confie na *Small Scope Hypothesis* para Caçar Bugs Lógicos:** O TLC não prova matematicamente o caso $N = 10.000$ servidores, mas o famoso bug de 35 passos do DynamoDB e as falhas do S3 e EBS manifestaram-se em modelos minúsculos (poucos nós e poucas falhas simultâneas) onde o TLC consegue ser exaustivo [5].
3. **Verificação Formal Liberta Otimizações Agressivas:** Este benefício costuma surpreender iniciantes. Sem verificação formal, equipas conservadoras deixam travas lentas e sincronizações redundantes no protocolo por medo de quebrar algo ao otimizar. Com a especificação validada no TLC, os engenheiros da AWS puderam **remover passos e travas desnecessárias** com confiança matemática de que os invariantes continuavam intactos [5].
4. **Atenção à Lacuna Modelo–Código (*Code-to-Model Gap*):** O TLA+ verifica o **algoritmo abstrato**, não o código em C++/Java/Rust nem o compilador ou bugs de memória! Uma implementação fiel exige boas práticas de engenharia para fechar essa lacuna: ligar especificações a testes de validação de traços (*trace validation*) e aplicar verificadores de código como **CBMC / Kani** (Estágio 09) e **Frama-C** (Estágio 12) no código real.

---

## 4. Armadilhas Críticas

1. **Tentar Modelar Detalhes de Implementação em TLA+:** Colocar *parsers* JSON, *sockets* TCP e estruturas de *threads* dentro do modelo TLA+ explode o espaço de estados do TLC em segundos. Modele exclusivamente os **estados lógicos essenciais** (épocas, *quorums*, disco vs. memória volátil, mensagens em trânsito).
2. **Esquecer Ações Adversariais do Ambiente:** Se o seu modelo TLA+ só permite envio e receção perfeitos sem `Crash`, perda, duplicação ou reordenação de mensagens, o TLC aprovará um protocolo frágil que falha no primeiro cabo desconectado em produção.
3. **Achar que TLA+ Substitui Verificação de Código:** Mesmo com um modelo TLA+ perfeito (`0 errors`), o código em C/Rust ainda pode sofrer *buffer overflow*, *integer overflow* ou erro de codificação — exatamente o motivo de estudarmos CBMC, Kani e CPAchecker nos Estágios 09 e 10!

---

## 5. Roteiro de Laboratório (Semana 15 — Parte 3)

Conecte o artigo de Newcombe et al. (2015) [5] diretamente à sua prática no TLC:

1. **Leitura Dirigida:**
   * Leia *"How Amazon Web Services Uses Formal Methods"* (Newcombe et al., CACM 2015, referenciado em [5]) e resuma num parágrafo: (a) como a AWS lidava com a *Small Scope Hypothesis*; (b) como TLA+ habilitou otimizações no S3; e (c) por que a equipe preferiu TLC automático para o *design* inicial.
2. **Experimento de Falha Estilo AWS no `TwoPhase.tla`:**
   * Pegue o `TwoPhase.tla` do Módulo 02 e adicione uma ação realista de falha: `TMCrash == tmState = "init" /\ tmState' = "crashed" /\ UNCHANGED ...` (o coordenador cai antes de enviar `Commit`/`Abort`).
   * Verifique no TLC o que acontece à propriedade de vivacidade (`AllCommitIfNoAbort`): o protocolo **bloqueia indefinidamente** com os RMs presos em `"prepared"`! Isto demonstra na prática exatamente por que sistemas como o DynamoDB precisam de protocolos tolerantes a falhas de coordenador (como Paxos/Raft).

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub (inclui *How Amazon Web Services Uses Formal Methods*, Newcombe et al., *Communications of the ACM*, 2015).

---

## Navegação

* **Topo:** [Índice do Estágio 08](./README.md)
* **Anterior:** [02 — Especificação Temporal de Ações em TLA+ e Verificador TLC](./02-tla-plus-and-tlc.md)
* **Próximo:** [04 — SPIN, Promela e Depuração por Contraexemplos](./04-spin-promela-and-debugging.md)
