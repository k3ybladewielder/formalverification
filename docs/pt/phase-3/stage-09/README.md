# Estágio 09: Symbolic Model Checking (BDDs e BMC)

[Voltar para Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)

---

## Por que este estágio importa

Os verificadores explícitos do Estágio 08 (TLC e SPIN) funcionam guardando cada estado visitado individualmente numa tabela *hash* em memória RAM. Isso é excelente para protocolos abstratos de centenas de milhares de estados, mas bate numa parede física diante de hardware real ou código de produção: um circuito digital com apenas 64 *flip-flops* (registradores de 1 bit) possui $2^{64} \approx 1,8 \times 10^{19}$ estados possíveis! Enumerar estados um a um é impossível.

Nos anos 1990, Edmund Clarke, Ken McMillan e colaboradores inauguraram uma revolução que mudou a indústria de semicondutores e software: o **Symbolic Model Checking** [1, 38]. A ideia central é parar de listar estados individualmente e passar a manipular **conjuntos inteiros de milhões de estados simultaneamente como fórmulas lógicas comprimidas** — primeiro com **Diagramas de Decisão Binária (ROBDDs)** e depois com solucionadores SAT/SMT através de **Bounded Model Checking (BMC)** e **Indução-$k$** [1, 5, 38].

O **Estágio 09 (Semanas 17 e 18)** leva esta teoria diretamente para código e hardware reais: você construirá ROBDDs na mão e usará **NuSMV/nuXmv**, escreverá desenrolamentos BMC para C/C++ (**CBMC**), Java (**JBMC**) e Rust (**Kani**), escalará especificações TLA+ com Z3 (**Apalache**) e provará circuitos RTL em Verilog (**SymbiYosys**) [1, 5, 38].

---

## Pré-requisitos e Guia de Símbolos

Este estágio baseia-se na lógica proposicional/SMT (Fase 1) e nas lógicas temporais LTL/CTL (Estágio 07). Use este guia de notação:

| Símbolo / Termo | Nome | Como ler em português | Significado prático |
| :--- | :--- | :--- | :--- |
| $\chi_A(\vec{x})$ | Função característica | "Fórmula booleana que vale 1 só para estados em $A$" | Representa um conjunto gigante de estados por uma única expressão lógica [38] |
| $\Delta(\vec{x}, \vec{x}')$ | Relação de transição simbólica | "Equação entre estado atual $\vec{x}$ e próximo $\vec{x}'$" | Codifica todas as transições do sistema numa fórmula booleana [38] |
| ROBDD | *Reduced Ordered BDD* | "Grafo booleano comprimido com ordem fixa" | Estrutura canónica em DAG que comprime funções booleanas [38] |
| $\text{Pre}_\exists(Z)$ | Pré-imagem existencial | "Estados que alcançam $Z$ em 1 passo" | Base simbólica de `EX` e dos pontos fixos CTL [38] |
| $\Phi_k$ | Fórmula BMC até passo $k$ | "Execução de até $k$ passos violando $P$" | Fórmula enviada ao SAT/SMT para caçar bugs de comprimento $\le k$ [38] |
| $\mathcal{CT}$ | *Completeness Threshold* | "Limite de profundidade completa" | Profundidade máxima após a qual não existem novos bugs [38] |
| CTI | *Counterexample to Induction* | "Contraexemplo à indução" | Estado inalcançável que faz o passo indutivo $k=1$ falhar [5] |
| SSA | *Static Single Assignment* | "Cada variável atribuída uma única vez" | Renomeia `x` para `x_1, x_2...` para transformar C/Rust em lógica [5] |
| `--unwinding-assertions` | Asserção de desenrolamento | "Falha se o laço precisar de mais que $N$ voltas" | Evita falsos positivos silenciosos ao limitar loops no CBMC [5] |

---

## Fluxo Conceitual do Estágio

```mermaid
flowchart LR
    BDD["01 — ROBDDs Canónicos e CTL Simbólico (NuSMV / nuXmv / IC3)"] -->|"Quando BDDs Explodem em Aritmética"| BMC["02 — Bounded Model Checking (Φ_k) e Indução-k"]
    BMC -->|"Aplicação Direta em Código Compilado"| CODE["03 — CBMC (C/C++), JBMC (Java) e Kani (Rust MIR)"]
    BMC -->|"TLA+ Simbólico e Hardware RTL"| EXT["04 — Apalache (TLA+ via Z3) e SymbiYosys (Verilog SVA)"]
```

---

## Índice de Tópicos

| # | Documento | Foco Teórico e Algorítmico | Impacto em Verificação de Modelos |
| :--- | :--- | :--- | :--- |
| **01** | [ROBDDs Canónicos e Verificação CTL Simbólica (NuSMV/nuXmv)](./01-robdds-and-symbolic-ctl.md) | Expansão de Shannon $\to$ ROBDD passo a passo (2 regras), efeito catastrófico de má ordem de variáveis, $\text{Pre}_\exists$, pontos fixos CTL, `arbiter.smv` e **IC3/PDR** | Comprime $10^{20}+$ estados num DAG canónico com equivalência $O(1)$ [1, 38] |
| **02** | [Bounded Model Checking (BMC) e Indução-k](./02-bounded-model-checking-and-k-induction.md) | Desenrolamento explícito $\Phi_k$ para $k=0, 1, 2$, $\mathcal{CT}$, falha da indução-$k$ sem fortalecimento (CTI) e caminhos simples | Encontra bugs profundos via SAT/SMT e transforma BMC em prova ilimitada [1, 5, 38] |
| **03** | [BMC Direto em Código: CBMC, JBMC e Kani](./03-cbmc-jbmc-and-kani.md) | CFG/GOTO, conversão SSA passo a passo, *bit-blasting*, `--unwind` enganoso vs. `--unwinding-assertions` em C e *harnesses* `kani::any()` em Rust | Deteta *out-of-bounds*, *overflows* e erros de `unsafe` no código real [5] |
| **04** | [Apalache (TLA+ Simbólico) e Fronteira RTL com SymbiYosys](./04-apalache-and-symbiyosys.md) | Anotações `@type:` (Snowcat) e Z3 no **Apalache** vs. TLC; verificação de RTL Verilog/SystemVerilog com SVA, `prove` e `cover` no **SymbiYosys** | Escala TLA+ para grandes domínios inteiros e prova circuitos síncronos [5] |

---

## Plano Semanal (Semanas 17 e 18)

* **Semana 17 — BDDs e Verificação Simbólica no NuSMV / nuXmv:**
  * Leia o módulo **01** junto ao Capítulo 6 de Baier & Katoen [1, 38].
  * Construa no papel a árvore de Shannon e reduza-a passo a passo para ROBDD para $f = (x_1 \land x_2) \lor x_3$, e depois compare a contagem de nós entre ordem intercalada e agrupada em $(x_1 \leftrightarrow y_1) \land (x_2 \leftrightarrow y_2)$.
  * Instale **NuSMV** ou **nuXmv**, execute `arbiter.smv` para $N=3, 6, 10$ clientes e meça o efeito da opção `-dynamic` no número de nós BDD alocados.
* **Semana 18 — BMC, Indução-$k$, CBMC, Kani e Apalache/SymbiYosys:**
  * Leia os módulos **02**, **03** e **04** [5, 38].
  * Instale **CBMC** e **Kani** (`cargo kani`), teste `packet_parser.c` primeiro com `--unwind` insuficiente *sem* `--unwinding-assertions` (observando o falso positivo!) e depois *com* `--unwinding-assertions`, e escreva um *proof harness* em Rust validando `unsafe`.
  * *(Opcional)* Teste uma especificação TLA+ com `@type:` no **Apalache** e/ou `counter_fifo.sv` no **SymbiYosys**.

---

## Guia Rápido de Ferramentas Simbólicas

| Ferramenta | Alvo de Entrada | Motor Principal | Ponto Forte |
| :--- | :--- | :--- | :--- |
| **NuSMV / nuXmv** | Modelos `.smv` | ROBDDs + SAT/IC3 [1, 38] | Prova CTL/LTL completa em sistemas de controle |
| **CBMC / JBMC** | C/C++ e *bytecode* Java | SSA + SAT/SMT (*bit-blasting*) [5] | Caça *overflows*, ponteiros nulos e *out-of-bounds* |
| **Kani** | Código Rust (via MIR) | Motor CBMC [5] | Verifica blocos `unsafe` e ausência de `panic!` |
| **Apalache / sby** | TLA+ / Verilog RTL | SMT (Z3) + Indução-$k$ [5] | Escala domínios inteiros grandes e prova hardware |

---

## Checklist do Entregável

Ao concluir este estágio, verifique se completou todos os itens [1, 5, 38]:

- [ ] Construí no papel um ROBDD aplicando as duas regras de redução e provei a diferença exponencial de tamanho causada pela ordenação de variáveis.
- [ ] Modelei e verifiquei fórmulas CTL/LTL de um árbitro/controlador escalável no NuSMV/nuXmv medindo o impacto de `-dynamic`.
- [ ] Escrevi explicitamente $\Phi_0, \Phi_1, \Phi_2$ e um contraexemplo à indução (CTI) explicando por que indução-$k$ exige fortalecimento ou caminhos simples.
- [ ] Verifiquei código C no **CBMC** (demonstrando o perigo de omitir `--unwinding-assertions`) e código Rust com `kani::any()` no **Kani**.

---

## Navegação

* **Topo:** [Visão Geral](../../README.md) | [Syllabus Completo](../../syllabus.md)
* **Estágio Anterior:** [← Estágio 08: Explicit-State Model Checking (TLA+ e SPIN)](../stage-08/README.md)
* **Começar Leitura:** [01 — ROBDDs Canónicos e Verificação CTL Simbólica](./01-robdds-and-symbolic-ctl.md)
* **Próximo Estágio:** [Estágio 10: Model Checking de Software (CEGAR), Tempo Real, Híbrido e Estocástico →](../stage-10/README.md)
