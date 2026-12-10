# 04 — Autómatos de Büchi e Verificação LTL Baseada em Autómatos

[Índice do Estágio 07](./README.md) | [Anterior: 03 — Lógicas Temporais LTL, CTL e CTL*](./03-ltl-and-ctl-temporal-logics.md) | [Próximo Estágio: Estágio 08 →](../stage-08/README.md)

---

Em compiladores, você já conhece autómatos finitos (NFA/DFA) que leem uma palavra **finita** (como `"if"` ou `"123"`) e respondem se aceitam ao chegar ao fim da string. Mas um protocolo de rede ou sistema operativo **nunca chega ao fim** — os seus traços são palavras **infinitas** ($\omega$-palavras)! Como pode um algoritmo, rodando em tempo finito e memória finita, verificar se *nenhum* traço infinito de um Sistema de Transição $TS$ viola uma fórmula LTL $\varphi$?

A solução elegante — criada por Moshe Vardi e Pierre Wolper em 1986 e usada no coração de verificadores industriais como **SPIN** e **NuSMV** — transforma lógica temporal em teoria de grafos em três movimentos: (1) **nega** a propriedade ($\neg\varphi$, procurando um bug); (2) traduz $\neg\varphi$ num **Autómato de Büchi Não-Determinístico (NBA)** que aceita exatamente os traços que violam $\varphi$; e (3) cruza o sistema $TS$ com esse autómato procurando um **ciclo alcançável (lasso)** que passe por um estado de aceitação [8, 38].

---

## Conceitos e Terminologia

### 1. Palavras Infinitas e Autómatos de Büchi
* **$\omega$-Palavra (Palavra Infinita):** Uma sequência infinita $w = A_0 A_1 A_2 \dots \in \Sigma^\omega$ sobre um alfabeto finito $\Sigma$ (em verificação de modelos, o alfabeto é $\Sigma = 2^{AP}$, ou seja, os possíveis rótulos $L(s)$ dos estados) [38]. O símbolo grego $\omega$ ("ómega") representa o primeiro infinito enumerável ($\mathbb{N}$).
* **Autómato de Büchi Não-Determinístico (NBA):** Uma 5-tupla $\mathcal{A} = (Q, \Sigma, \delta, Q_0, F)$ idêntica na estrutura a um NFA clássico ($Q$ = estados, $\Sigma$ = alfabeto, $\delta$ = função de transição, $Q_0$ = iniciais, $F$ = aceitação), diferindo **apenas na regra do que significa aceitar uma palavra infinita** [38].
* **Condição de Aceitação de Büchi:** Como uma $\omega$-palavra nunca termina, não existe "último estado". Em vez disso, uma execução infinita $\rho = q_0 q_1 q_2 \dots$ é **aceite** se e somente se visita algum estado de $F$ **infinitas vezes** ($\text{Inf}(\rho) \cap F \neq \emptyset$) [38]. *(Cuidado: visitar $F$ uma vez ou cem vezes e depois sair de $F$ para sempre **não** aceita!)*
* **Autómato de Büchi Generalizado (GNBA):** Variante com vários conjuntos de aceitação $\mathcal{F} = \{F_1, F_2, \dots, F_k\}$, onde uma execução precisa visitar **cada** $F_i$ infinitas vezes. Facilita a tradução automática de fórmulas LTL grandes e converte-se num NBA comum usando um contador cíclico de $1$ a $k$ [38].

### 2. Produto e Algoritmos de Busca de Ciclos
* **Produto Síncrono ($TS \otimes \mathcal{A}_{\neg\varphi}$):** Um grafo combinado cujos estados são pares $\langle s, q \rangle$ (estado atual do sistema + estado atual do autómato observando o rótulo $L(s)$), que avançam **juntos no mesmo passo** [38].
* **Teste de Vazio (*Emptiness Check*):** Perguntar se o produto aceita alguma palavra. Se o conjunto de palavras aceitas for **vazio**, nenhum traço do sistema viola $\varphi$ ($TS \models \varphi$); se não for vazio, o algoritmo devolve um **lasso** contraexemplo [38].
* **Nested Depth-First Search (NDFS):** Algoritmo engenhoso de Courcoubetis et al. que encontra ciclos de aceitação usando duas buscas em profundidade (azul e vermelha) e apenas 2 bits extras de memória por estado [38].
* **Componentes Fortemente Conexas (SCCs) / Tarjan:** Algoritmo alternativo que particiona o grafo em subgrafos onde todo nó alcança todo nó, procurando uma SCC não-trivial que contenha um estado de aceitação [38].

---

## 1. O Pipeline Completo de Verificação LTL

Queremos provar $TS \models \varphi$, isto é, $\text{Traces}(TS) \subseteq \text{Words}(\varphi)$. Pela teoria de conjuntos, isso equivale a provar que a interseção entre os traços do sistema e os traços que **violam** $\varphi$ é vazia:

$$TS \models \varphi \iff \text{Traces}(TS) \cap \text{Words}(\neg\varphi) = \emptyset$$

**Como ler em português:** *"O sistema $TS$ satisfaz a fórmula $\varphi$ se e somente se não existe nenhum traço do sistema que seja também um traço da negação $\neg\varphi$."*

```mermaid
flowchart LR
    PHI["Fórmula LTL φ"] -->|"Nega"| NEG["¬φ (O que queremos provar impossível)"]
    NEG -->|"Vardi-Wolper / Tableau"| NBA["Autómato de Büchi A_¬φ"]
    TS["Sistema de Transição TS"] --> PROD["Produto Síncrono TS ⊗ A_¬φ"]
    NBA --> PROD
    PROD -->|"NDFS ou Tarjan SCC"| CHECK{"Existe ciclo alcançável passando por F?"}
    CHECK -->|"Não (Linguagem Vazia)"| OK["TS |= φ (Verificado!)"]
    CHECK -->|"Sim"| LASSO["Contraexemplo: Prefixo + Ciclo (Lasso)"]
```

### 1.1 Como Funciona a Tradução Automática de LTL para NBA (Vardi–Wolper / GPVW)?
Quando o SPIN ou o NuSMV traduzem uma fórmula LTL arbitrária $\psi = \neg\varphi$ para um autómato, eles não adivinham estados no olho — usam um algoritmo sistemático em 3 passos [8, 38]:
1. **Forma Normal Negativa (NNF):** Empurram todas as negações `¬` para dentro até ficarem apenas na frente das proposições atómicas (`¬p`), usando $\neg\Box p \equiv \Diamond\neg p$, $\neg\Diamond p \equiv \Box\neg p$ e $\neg(p \, U \, q) \equiv \neg q \, R \, \neg p$.
2. **Expansão Temporal (Presente vs. Próximo):** Aplicam as identidades $p \, U \, q \equiv q \lor (p \land \bigcirc(p \, U \, q))$ e $p \, R \, q \equiv q \land (p \lor \bigcirc(p \, R \, q))$ para dividir cada estado do **GNBA** em dois conjuntos: o que tem de valer **agora** ($L(s)$) e as promessas $\bigcirc(\dots)$ que têm de valer no **próximo passo**.
3. **Conjunto de Aceitação Anti-Adiamento:** Considere o perigo da fórmula $\Diamond q \equiv \top \, U \, q$ ("$q$ acontece eventualmente"): pela expansão $\Diamond q \equiv q \lor \bigcirc(\Diamond q)$, um autómato burro poderia ficar escolhendo o ramo $\bigcirc(\Diamond q)$ para sempre ($q_0 \to q_0 \to q_0 \dots$) adiando $q$ eternamente sem nunca cumpri-lo! Para proibir essa trapaça, o algoritmo cria um conjunto de aceitação de Büchi $F_{\psi_1 U \psi_2}$ contendo apenas os estados onde **ou** $\psi_1 \, U \, \psi_2$ não é exigida **ou** $\psi_2$ já foi satisfeita naquele passo — forçando o ciclo a realmente cumprir toda promessa `Until` infinitas vezes [38]!

---

## 2. Passo a Passo: Construindo o NBA para $\neg(\Box\Diamond p) \equiv \Diamond\Box\neg p$

Suponha que queremos verificar a propriedade de recorrência $\varphi = \Box \Diamond p$ (*"sempre eventualmente $p$ ocorre"*, isto é, "$p$ acontece infinitas vezes").
1. **Negar a fórmula:**
   $$\neg\varphi = \neg(\Box \Diamond p) \equiv \Diamond \Box \neg p$$
   **Como ler em português:** *"A partir de algum instante futuro, $p$ nunca mais volta a ser verdadeiro."*
2. **Construir o NBA $\mathcal{A}_{\Diamond\Box\neg p}$:**
   * Alfabeto: $\Sigma = 2^{\{p\}} = \{ \emptyset, \{p\} \}$ (onde $\emptyset$ significa $\neg p$ e $\{p\}$ significa $p$).
   * Estados: $Q = \{q_0, q_1\}$, inicial $Q_0 = \{q_0\}$, aceitação $F = \{q_1\}$ (desenhado com círculo duplo).
   * Transições:
     * $q_0 \xrightarrow{\top} q_0$ (aceita qualquer letra, `{p}` ou `∅`): *"Ainda estou na fase inicial antes de $\neg p$ estabilizar; fico esperando em $q_0$."*
     * $q_0 \xrightarrow{\neg p} q_1$ (só com `∅`): *"Adivinho não-deterministicamente que $\Box\neg p$ começou AGORA! Salto para $q_1$."*
     * $q_1 \xrightarrow{\neg p} q_1$ (só com `∅`): *"Continuo em $q_1 \in F$ enquanto $p$ continuar falso. Se $p$ aparecer, morro (sem saída)!"*

```mermaid
flowchart LR
    INIT((" ")) --> Q0(("q0"))
    Q0 -->|"qualquer (p ou ¬p)"| Q0
    Q0 -->|"¬p"| Q1((("q1 ∈ F")))
    Q1 -->|"¬p"| Q1
```

**Por que o não-determinismo em $q_0$ é obrigatório?** Se uma palavra começa com $\neg p$, o autómato não consegue saber olhando só o primeiro passo se aquele $\neg p$ já é o começo definitivo de $\Box\neg p$ ou se ainda haverá um $p$ lá na frente! Por isso $q_0$ tem duas escolhas para $\neg p$: permanecer em $q_0$ ou arriscar ir para $q_1$. Sabe-se que nenhum Autómato de Büchi *Determinístico* (DBA) consegue reconhecer $\Diamond\Box\neg p$ [38]!

---

## 3. Passo a Passo: Produto Síncrono $TS \otimes \mathcal{A}_{\neg\varphi}$ e Deteção do *Lasso*

Agora vamos executar o algoritmo inteiro na mão sobre um sistema concreto de 3 estados!

### Passo 1: Definir o $TS$ de 3 estados
Considere $TS$ com $S = \{s_0, s_1, s_2\}$, estado inicial $I = \{s_0\}$, proposição $AP = \{p\}$:
* Rótulos: $L(s_0) = \{p\}$ (vale $p$), $L(s_1) = \emptyset$ (vale $\neg p$), $L(s_2) = \emptyset$ (vale $\neg p$).
* Transições de $TS$: $s_0 \to s_1$, $s_1 \to s_0$, $s_1 \to s_2$, e $s_2 \to s_2$.

Intuitivamente, $TS \models \Box\Diamond p$ é verdadeiro? **Não!** Porque embora exista o caminho bom $(s_0 s_1)^\omega$ onde $p$ ocorre infinitas vezes, existe também o caminho mau $s_0 \to s_1 \to s_2 \to s_2 \to \dots$, onde $p$ nunca mais acontece!

### Passo 2: Regras formais do Produto Síncrono $TS \otimes \mathcal{A}$
Usando a convenção padrão de Baier & Katoen [38] (onde a transição do autómato consome o rótulo do estado que está entrando no sistema):
* **Estados iniciais do produto:** Um par $\langle s_0, q \rangle$ é inicial se $s_0 \in I$ e existe $q_{\text{init}} \in Q_0$ tal que $q_{\text{init}} \xrightarrow{L(s_0)} q$.
  * Como $s_0 \in I$ tem $L(s_0) = \{p\}$ e $Q_0 = \{q_0\}$, a única transição de $q_0$ que aceita $\{p\}$ é $q_0 \xrightarrow{\top} q_0$.
  * Logo, o único estado inicial do produto é **`<s0, q0>`**.
* **Transições do produto:** $\langle s, q \rangle \to \langle s', q' \rangle$ se $s \to s'$ em $TS$ **e** $q \xrightarrow{L(s')} q'$ em $\mathcal{A}$.
* **Estados de aceitação do produto:** $F_\otimes = \{ \langle s, q \rangle \mid q \in F \} = \{ \langle s, q_1 \rangle \mid s \in S \}$.

### Passo 3: Tabela Completa do Produto Alcançável $TS \otimes \mathcal{A}_{\Diamond\Box\neg p}$

| Estado do Produto | Inicial? | Aceitação ($\in F_\otimes$)? | Sucessores válidos ($s \to s'$ e $q \xrightarrow{L(s')} q'$) | Observação |
| :--- | :--- | :--- | :--- | :--- |
| **`<s0, q0>`** | **Sim** | Não | `<s1, q0>`, `<s1, q1>` | `s1` tem $\neg p$, logo `q0` pode ficar em `q0` ou apostar em `q1` |
| **`<s1, q0>`** | Não | Não | `<s0, q0>`, `<s2, q0>`, `<s2, q1>` | `s0` ($p$) só mantém `q0`; `s2` ($\neg p$) vai a `q0` ou `q1` |
| **`<s1, q1>`** | Não | **Sim ($q_1 \in F$)** | `<s2, q1>` *(ramo para `s0` morre!)* | `q1` exige $\neg p$; `s0` tem $p$, logo transição `<s1, q1> -> <s0, ...>` não existe! |
| **`<s2, q0>`** | Não | Não | `<s2, q0>`, `<s2, q1>` | `s2` ($\neg p$) fica preso em `s2` |
| **`<s2, q1>`** | Não | **Sim ($q_1 \in F$)** | **`<s2, q1>`** | **Autolaço de aceitação!** |

### Passo 4: Executar o Nested DFS (NDFS) Passo a Passo
Como o algoritmo NDFS encontra automaticamente esse ciclo de aceitação sem enumerar caminhos infinitos [38]? Acompanhe o estado das cores (`blue` = visitado na 1.ª DFS, `red` = visitado na 2.ª DFS) e da pilha ativa:

| Etapa | Ação do NDFS | Pilha Azul Ativa | Estado de Aceitação Disparado? | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| **1** | Entra em `<s0, q0>` (`blue`), depois `<s1, q0>` (`blue`) | `[<s0,q0>, <s1,q0>]` | Não | Vê `<s0,q0>` já `blue` (ignora), segue para `<s2, q0>` |
| **2** | Entra em `<s2, q0>` (`blue`), segue para `<s2, q1>` (`blue`) | `[..., <s2,q0>, <s2,q1>]` | — | `<s2, q1>` só tem sucessor `<s2, q1>` (já `blue` e na pilha!) |
| **3** | **Fecha `<s2, q1>` em pós-ordem!** Como `<s2, q1>` $\in F_\otimes$, inicia **DFS Vermelha** a partir de `<s2, q1>` | `[..., <s2,q0>]` | **Sim (`<s2, q1>` $\in F_\otimes$)!** | DFS Vermelha explora `<s2, q1> -> <s2, q1>` e reencontra a origem `<s2, q1>`! |
| **4** | **Ciclo de Aceitação Confirmado!** | — | — | Para imediatamente e reconstrói o **lasso**: `s0 -> s1 -> (s2)^ω` |

* **Contraexemplo (*Lasso*) Devolvido:**
  * **Prefixo finito:** `s0` $\to$ `s1` $\to$ `s2`
  * **Ciclo infinito:** `(` `s2` $)^\omega$
  * Traço violador: $\{p\}, \emptyset, \emptyset, \emptyset, \dots \models \Diamond\Box\neg p$, provando que $TS \not\models \Box\Diamond p$!

### 3.1 Segundo Exemplo Prático: NBA para $\neg\Box(\text{req} \to \Diamond\text{ack})$
No laboratório, você precisará também do NBA da negação de resposta garantida:
$$\neg\Box(\text{req} \to \Diamond\text{ack}) \equiv \Diamond(\text{req} \land \Box\neg\text{ack})$$
* **Como ler em português:** *"Em algum momento acontece `req`, e a partir desse exato estado `ack` nunca mais acontece para sempre!"*
* **NBA com 2 estados:** $Q = \{q_0, q_1\}$, $Q_0 = \{q_0\}$, $F = \{q_1\}$:
  * $q_0 \xrightarrow{\top} q_0$ (espera até o `req` que ficará sem resposta).
  * $q_0 \xrightarrow{\text{req} \land \neg\text{ack}} q_1$ (`req` ocorreu e `ack` não ocorreu neste passo — dispara o erro!).
  * $q_1 \xrightarrow{\neg\text{ack}} q_1$ (permanece aceitando em $q_1 \in F$ enquanto `ack` nunca aparecer!). Note que se `req` e `ack` ocorrerem juntos no mesmo estado, a seta $q_0 \to q_1$ não dispara porque `req -> <>ack` foi satisfeita imediatamente!

---

## 4. Comparação: NDFS vs. Algoritmo de Tarjan (SCCs)

| Critério | Nested DFS (NDFS) | Tarjan (Componentes Fortemente Conexas) |
| :--- | :--- | :--- |
| **Memória extra por estado** | Apenas 2 bits (`blue`, `red`) [38] | Requer dois inteiros (`index`, `lowlink`) + pilha de SCCs |
| **Execução *On-the-Fly*** | Excelente: constrói estados sob demanda e para no primeiro *lasso* (base do **SPIN**) [1, 38] | Também *on-the-fly*, especialmente bom em GNBAs |
| **Justiça Múltipla ($F_1, \dots, F_k$)** | Exige contador cíclico multiplicando estados por $k$ | Verifica diretamente se uma SCC não-trivial intersecta todos os $F_i$! |

---

## 5. Armadilhas Críticas

1. **Explosão da Fórmula LTL ($2^{O(|\varphi|)}$):** O tamanho do NBA $\mathcal{A}_{\neg\varphi}$ pode crescer exponencialmente com o número de operadores da fórmula [38]. Colocar 20 cláusulas de *fairness* dentro da fórmula LTL em vez de usar o suporte nativo de justiça do verificador pode explodir a tradução antes mesmo da busca começar!
2. **Misturar Convenções de Rótulo no Produto:** Na convenção de Baier & Katoen [38], $\mathcal{A}$ lê $L(s')$ ao entrar no estado de destino; em *never claims* do SPIN, lê $L(s)$ no estado de origem. Misturar as duas desloca o operador `X` (*Next*) em um passo!
3. **Achar que Todo Ciclo no Produto é um Bug:** O ciclo `<s0, q0>` $\to$ `<s1, q0>` $\to$ `<s0, q0>` existe no nosso exemplo acima, mas **não** passa por nenhum estado com $q_1 \in F$. Esse ciclo representa justamente uma execução boa (`(s0 s1)^ω`) que **não** viola $\Box\Diamond p$!

---

## 6. Roteiro de Laboratório (Semana 14 — Parte 2)

Implemente no papel (e opcionalmente em Python) o entregável final do Estágio 07 [8, 38]:

1. **Construção de NBAs:**
   * Reproduza passo a passo o NBA $\mathcal{A}_{\Diamond\Box\neg p}$ e construa também o NBA para a negação de resposta garantida: $\neg \Box(\text{req} \to \Diamond \text{ack}) \equiv \Diamond(\text{req} \land \Box \neg \text{ack})$.
2. **Produto e Rastreio NDFS:**
   * Refaça a tabela de transições do produto $TS \otimes \mathcal{A}_{\Diamond\Box\neg p}$ usando a convenção de Baier & Katoen e trace a pilha das buscas Azul e Vermelha do NDFS passo a passo até imprimir o *lasso* $s_0 \to s_1 \to (s_2)^\omega$ [38].

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[8]** GR(1) synthesis for LTL specification patterns - SciSpace.
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 4: *Regular Properties* e Cap. 5: *Linear Temporal Logic*).

---

## Navegação

* **Topo:** [Índice do Estágio 07](./README.md)
* **Anterior:** [03 — Lógicas Temporais LTL, CTL e CTL*](./03-ltl-and-ctl-temporal-logics.md)
* **Próximo Estágio:** [Estágio 08: Explicit-State Model Checking (TLA+ e SPIN) →](../stage-08/README.md)
