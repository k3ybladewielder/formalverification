# 01 — Busca Explícita e Redução por Ordem Parcial (POR)

[Índice do Estágio 08](./README.md) | [Próximo: 02 — Especificação Temporal de Ações em TLA+ e TLC](./02-tla-plus-and-tlc.md)

---

Imagine 10 *threads* a inicializar as suas próprias variáveis privadas locais (cada uma executa apenas 3 passos independentes antes de entrar numa barreira partilhada). Quantas sequências de execução intercaladas o escalonador pode formar antes da barreira? A fórmula combinatória é $\frac{(10 \times 3)!}{(3!)^{10}} \approx \mathbf{2,3 \times 10^{24}}$ sequências — e o cubo de estados intermediários tem $4^{10} = \mathbf{1.048.576}$ estados diferentes! Para apenas 20 *threads* com 1 passo local cada, já são $2^{20} = 1.048.576$ estados e $20! \approx 2,4 \times 10^{18}$ caminhos — tudo isso para instruções que **não interagem entre si**!

Um verificador explícito ingénuo que guarda cada estado numa tabela *hash* em RAM afoga-se rapidamente nessa explosão combinatória. Para tornar a verificação explícita prática em sistemas reais, ferramentas como **SPIN** e **TLC** combinam algoritmos inteligentes de busca (BFS, DFS, *on-the-fly*) com técnicas matemáticas que cortam caminhos redundantes sem perder nenhum erro: a **Redução por Ordem Parcial (POR)**, a **redução por simetria** e o **Bitstate Hashing** [1, 13, 38].

---

## Conceitos e Terminologia

### 1. Estratégias de Travessia no Grafo de Estados
* **Busca em Largura (BFS — *Breadth-First Search*):** Explora o grafo em ondas por distância a partir de $I$ (todos os estados a 1 passo, depois 2 passos, depois 3...). Tem uma vantagem enorme para depuração: garante encontrar o **contraexemplo mais curto possível** para qualquer violação de *safety* (invariantes e *deadlocks*) [1, 38]. A desvantagem é precisar guardar toda a "fronteira" atual na fila em memória RAM.
* **Busca em Profundidade (DFS — *Depth-First Search*):** Mergulha fundo num caminho até bater num estado já visitado ou sem saída, só então retrocedendo. Pode gerar contraexemplos longos para *safety*, mas é obrigatória para verificar **LTL / *liveness*** via algoritmo **NDFS** (Estágio 07, Módulo 04) [1, 38].
* **Verificação *On-the-Fly*:** Em vez de construir e gravar o grafo inteiro de milhões de estados antes de começar a checar a propriedade, o verificador gera os sucessores **sob demanda** durante a própria busca. Se existir um bug a 7 passos da origem, o verificador para no 7.º passo em milissegundos, mesmo que o sistema total tivesse bilhões de estados [1, 38].

### 2. Técnicas de Redução do Espaço de Estados
* **Ações Habilitadas ($\text{enabled}(s)$):** O conjunto de todas as ações possíveis a partir do estado $s$.
* **Redução por Ordem Parcial (POR — *Partial Order Reduction*):** Em vez de expandir *todas* as ações de $\text{enabled}(s)$, a POR escolhe apenas um subconjunto seguro chamado ***ample set*** ($\text{ample}(s) \subseteq \text{enabled}(s)$) e adia temporariamente as restantes ações concorrentes independentes [13, 38].
* **Independência de Ações:** Duas ações $\alpha$ e $\beta$ são independentes quando: (1) executar $\alpha$ nunca habilita nem desabilita $\beta$ (e vice-versa); e (2) executar $\alpha;\beta$ ou $\beta;\alpha$ a partir do mesmo estado leva **exatamente ao mesmo estado destino** (comutatividade) [38].
* **Invisibilidade (*Stuttering*):** Uma ação $\alpha$ é **invisível** em relação às proposições atómicas $AP$ da propriedade quando, para toda transição $s \xrightarrow{\alpha} s'$, os rótulos são idênticos: $L(s) = L(s')$ [38]. (Passos consecutivos com o mesmo rótulo chamam-se *stuttering*, ou "gaguejo".)
* **Redução por Simetria:** Quando temos $N$ réplicas idênticas (por exemplo, servidores `{s1, s2, s3}` num protocolo), trocar os nomes de `s1` e `s2` produz estados equivalentes. A redução por simetria mapeia todas as permutações para um único **estado canónico**, dividindo o grafo por até $N!$ [1, 13].
* **Bitstate Hashing (*Supertrace*):** Ideia de Gerard Holzmann no SPIN para quando a RAM acaba: em vez de armazenar o estado inteiro (centenas de bytes) na tabela *hash*, marca apenas 2 bits num enorme *array* de bits (como um filtro de Bloom). Permite explorar centenas de milhões de estados em memória fixa, porém **não é 100% completa** se houver colisões de *hash* [1].

---

## 1. BFS vs. DFS na Prática das Ferramentas

| Tipo de Propriedade | Estratégia Usada | O que o verificador devolve em caso de erro | Onde aparece |
| :--- | :--- | :--- | :--- |
| **Invariantes e *Deadlock*** (*Safety*) | **BFS** | **Menor contraexemplo possível** em número de passos [1, 38] | Padrão no **TLC**; opcional `-DBFS` no **SPIN** |
| **Fórmulas LTL Gerais** (*Liveness*) | **DFS + NDFS** | Um **lasso** (prefixo + ciclo), não necessariamente mínimo [38] | Padrão no **SPIN** (`./pan -a`); o TLC usa algoritmo baseado em SCCs |
| **Sistemas maiores que a RAM** | **Bitstate / Hash-Compact** | Traço de erro se encontrado; sem prova se passar | Modo `-DBITSTATE` no **SPIN** [1] |

### 1.1 Exemplo Concreto: Por que BFS Encontra 2 Passos Onde DFS Pode Retornar 100 Passos
Considere um grafo onde o estado inicial $s_0$ tem duas saídas:
* **Ramo A (esquerda):** entra numa cadeia longa $s_0 \to a_1 \to a_2 \to \dots \to a_{99} \to \text{erro}$ (100 passos!).
* **Ramo B (direita):** vai direto para o mesmo erro em apenas 2 passos: $s_0 \to b_1 \to \text{erro}$.

Se rodarmos **DFS** (que por acaso explore o Ramo A primeiro), o verificador mergulha 100 níveis fundo e imprime um contraexemplo gigante de **100 passos** — difícil de ler! Já a **BFS** expande todos os vizinhos à distância 1 ($\{a_1, b_1\}$), depois todos à distância 2 ($\{a_2, \text{erro}\}$), e encontra imediatamente o contraexemplo mínimo **`s0 -> b1 -> erro` (2 passos)**! Por outro lado, se a profundidade 10 tiver 5 milhões de estados largos sem erro e você quiser procurar ciclos infinitos LTL, o DFS + NDFS gasta muito menos RAM por pilha [1, 38].

---

## 2. Demonstração Passo a Passo: Como a POR Evita $2^n$ Intercalações

Considere $n$ processos concorrentes $P_1, P_2, \dots, P_n$, onde cada processo $P_i$ executa uma única ação local `inc_i` que incrementa a sua variável privada $x_i := x_i + 1$ (inicialmente $x_1 = \dots = x_n = 0$), e no fim queremos apenas verificar a propriedade sobre a soma ou estado final após todos terminarem (por exemplo, `AG (all_done -> x_1 + ... + x_n == n)`).

### Passo 1: Sem POR (Explosão $2^n$)
Vamos fazer a conta concreta para **$n = 3$** processos ($x_1, x_2, x_3 \in \{0, 1\}$):
* **Nível 0 (inicial):** 1 estado `(0, 0, 0)`.
* **Nível 1:** qualquer um dos 3 pode rodar $\implies$ 3 estados: `(1,0,0)`, `(0,1,0)`, `(0,0,1)`.
* **Nível 2:** cada par pode completar em duas ordens $\implies$ 3 estados: `(1,1,0)`, `(1,0,1)`, `(0,1,1)`.
* **Nível 3 (final):** 1 estado `(1,1,1)`.
* **Total de estados:** $1 + 3 + 3 + 1 = \mathbf{2^3 = 8}$ estados, e $3! = \mathbf{6}$ caminhos distintos levando todos ao mesmo `(1,1,1)`!
* Para $n = 20$ processos independentes, são **$2^{20} = 1.048.576$ estados** e **$20! \approx 2,43 \times 10^{18}$ caminhos**!

### Passo 2: Aplicando POR com *Ample Sets*
Observe as três ações `inc_1`, `inc_2`, `inc_3`:
1. **São independentes?** Sim! `inc_1` lê/escreve apenas `x_1` e `pc_1`; não habilita nem desabilita `inc_2`, e executar `inc_1; inc_2` ou `inc_2; inc_1` leva ao exato mesmo estado `(1, 1, 0)`.
2. **São invisíveis?** Para a proposição `all_done` (ou qualquer propriedade que não olhe para os valores intermediários de `x_1` enquanto ainda nem todos terminaram), enquanto `inc_1` e `inc_2` correm, o rótulo de estado permanece idêntico!
3. **Verificação das condições C0–C3 no estado `(0, 0, 0)`:**
   * **C0:** $\text{ample} = \{\text{inc\_1}\} \neq \emptyset$ (ok!).
   * **C1:** Nenhuma ação nos outros processos (`inc_2`, `inc_3`) altera `x_1` ou `pc_1` antes de `inc_1` rodar (ok!).
   * **C2:** `inc_1` não muda `all_done` (invisível, ok!).
   * **C3:** `inc_1` avança para `(1, 0, 0)`, não fecha nenhum ciclo (ok!).
4. **Expansão reduzida com POR:**
   * Em `(0,0,0)`: escolhemos $\text{ample} = \{\text{inc\_1}\}$ $\implies$ gera apenas `(1,0,0)`!
   * Em `(1,0,0)`: escolhemos $\text{ample} = \{\text{inc\_2}\}$ $\implies$ gera apenas `(1,1,0)`!
   * Em `(1,1,0)`: escolhemos $\text{ample} = \{\text{inc\_3}\}$ $\implies$ gera apenas `(1,1,1)`!
* **Total de estados com POR:** $n + 1 = \mathbf{4}$ estados (para $n = 20$: apenas **21 estados** em vez de **1.048.576**!) e **1 único caminho**!

### Passo 3: Quando a POR NÃO Pode Podar (Contraexemplo com Variável Compartilhada)
Suponha agora que `P_1` faz `x := 1` e `P_2` faz `x := 2` na **mesma variável compartilhada `x`** (e queremos verificar se `x == 1` é sempre falso no fim).
* Aqui `P_1` e `P_2` **não comutam**: `P_1; P_2` termina com `x = 2`, mas `P_2; P_1` termina com `x = 1`!
* A condição **C1** deteta que `P_2` é *dependente* de `P_1` (ambos escrevem em `x`), proíbe podar `P_2` e obriga o verificador a explorar as duas ordens, garantindo que a corrida em `x` nunca seja escondida!

```mermaid
flowchart TD
    S000["(0, 0, 0)"] -->|"inc_1 [AMPLE]"| S100["(1, 0, 0)"]
    S000 -.->|"inc_2 (poda POR)"| S010["(0, 1, 0)"]
    S000 -.->|"inc_3 (poda POR)"| S001["(0, 0, 1)"]
    S100 -->|"inc_2 [AMPLE]"| S110["(1, 1, 0)"]
    S100 -.->|"inc_3 (poda POR)"| S101["(1, 0, 1)"]
    S010 -.-> S110
    S010 -.-> S011["(0, 1, 1)"]
    S001 -.-> S101
    S001 -.-> S011
    S110 -->|"inc_3 [AMPLE]"| S111["(1, 1, 1)"]
    S101 -.-> S111
    S011 -.-> S111
```

---

## 3. As 4 Condições de Peled (C0–C3) — Por que a POR é Segura?

Não podemos simplesmente escolher um subconjunto qualquer $\text{ample}(s)$ ao acaso, senão poderíamos podar exatamente o caminho que contém o bug! Doron Peled provou que, se $\text{ample}(s) \subseteq \text{enabled}(s)$ respeitar **quatro condições (C0–C3)**, o grafo reduzido preserva **100% das propriedades $\text{LTL}_{\setminus \bigcirc}$** (isto é, toda fórmula LTL sem o operador `X` *Next*) [38]:

1. **C0 (Não-Vazio):** $\text{ample}(s) = \emptyset \iff \text{enabled}(s) = \emptyset$.
   * *Por quê?* Para nunca inventar um *deadlock* falso num estado que ainda tinha ações habilitadas.
2. **C1 (Dependência):** Em qualquer caminho futuro no grafo completo partindo de $s$, nenhuma ação dependente de alguma ação em $\text{ample}(s)$ pode acontecer antes que uma ação de $\text{ample}(s)$ aconteça.
   * *Por quê?* Se o Processo 2 puder interferir na variável usada por $\text{ample}(s)$ antes de $\text{ample}(s)$ rodar, então a ordem importa e **não** podemos adiar o Processo 2!
3. **C2 (Invisibilidade):** Se $\text{ample}(s) \subsetneq \text{enabled}(s)$ (houve redução), então toda ação em $\text{ample}(s)$ é **invisível** ($L(s) = L(s')$).
   * *Por quê?* Se $\alpha$ e $\beta$ mudassem rótulos visíveis diferentes ($p$ e $q$), a ordem $\alpha;\beta$ observaria $\{p\}$ antes de $\{p,q\}$, enquanto $\beta;\alpha$ observaria $\{q\}$ antes de $\{p,q\}$ — alterando fórmulas como `p U q`!
4. **C3 (Condição de Ciclo — *Ignoration Problem*):** Em qualquer ciclo do grafo reduzido, não pode haver uma ação $\beta$ que permaneceu habilitada em todo o ciclo mas nunca foi escolhida!
   * *Exemplo concreto de por que C3 é vital:* Suponha $P_1$ num laço infinito local `while(true) { skip; }` (ação `loop_1`, invisível e independente de $P_2$) e $P_2$ pronto para executar `error := true` (visível). Se em $s_0$ escolhêssemos $\text{ample}(s_0) = \{\text{loop\_1}\}$, a transição `loop_1` voltaria diretamente para $s_0$! O grafo reduzido ficaria preso em $s_0 \to s_0$ e **nunca expandiria $P_2$**, escondendo o bug `error := true`! A condição C3 proíbe fechar um ciclo na pilha ativa da DFS se ainda houver ações adiadas — forçando a expansão completa de `enabled(s0)` e revelando `error := true` [38].

> [!NOTE]
> **Por que o operador `X` (*Next*) quebra POR?** Como `X p` conta exatamente 1 passo de distância no caminho, passos invisíveis repetidos (*stuttering*) mudam em que índice $p$ ocorre. Por isso o **SPIN** emite aviso e desativa POR automaticamente se detectar `X` na sua fórmula LTL [1, 38].

---

## 4. Redução por Simetria e *Bitstate Hashing* (*Supertrace*)

### 4.1 Exemplo Concreto de Redução por Simetria ($3! = 6\times$ menor)
Suponha 3 nós réplicas idênticos $\{n_1, n_2, n_3\}$ num protocolo de eleição de líder onde cada nó está no estado `Idle`, `Candidate` ou `Leader`. Considere estes dois estados globais diferentes na memória:
* Estado $A$: `(n1 = Leader, n2 = Idle, n3 = Candidate)`
* Estado $B$: `(n1 = Candidate, n2 = Leader, n3 = Idle)`

Como os nós são completamente simétricos no protocolo, $B$ é apenas uma **permutação dos nomes** de $A$ ($n_1 \mapsto n_2, n_2 \mapsto n_3, n_3 \mapsto n_1$). Para $N$ nós simétricos existem até $N!$ permutações equivalentes ($3! = 6$; para $N=5$, $5! = 120$!). A redução por simetria mapeia todas as permutações para uma única **representação canónica** ordenada (ex.: guardando apenas a tupla ordenada por estado), colapsando 6 estados num só — e combina-se perfeitamente com POR [1, 13]!

### 4.2 Quando a RAM Acaba: *Bitstate Hashing* (*Supertrace*)
Em modelos enormes onde nem POR nem simetria cabem na RAM disponível, o **SPIN** oferece o modo `-DBITSTATE`:
* **Modo exato padrão:** armazena o vetor de estado completo (ex.: 100 bytes/estado $\implies$ 10 GB cabem $\sim 10^8$ estados).
* **Modo *Bitstate*:** usa duas funções de *hash* independentes $(h_1(s), h_2(s))$ para marcar apenas **2 bits** num vetor gigante de bits (ex.: 1 GB = $8 \times 10^9$ bits!). Se $s$ cair em 2 bits já marcados como `1`, assume-se visitado. Isso aumenta em ~400x o alcance em RAM fixa, ao custo de poder ignorar estados em caso de colisão (*over-approximation* de visitados $\implies$ **busca incompleta**) [1].

---

## 5. Armadilhas Críticas

1. **Usar `X` (Next) em LTL com POR:** Sempre prefira padrões invariantes a *stuttering* (`G`, `F`, `U`, `W`) em vez de `X`, para não desabilitar a POR e explodir o verificador [38].
2. **Confiar cegamente em *Bitstate Hashing*:** Se `./pan` compilado com `-DBITSTATE` retornar `errors: 0` mas o fator de *hash* (*hash factor*) estiver baixo (muitas colisões possíveis), você executou apenas uma busca parcial de bugs, **não** uma prova completa [1].
3. **Quebrar Simetria no TLC:** Ao declarar `SYMMETRY` no TLC sobre um conjunto de nós, nunca use operadores que imponham uma ordem assimétrica oculta dependente de nomes (como comparar identidades com `<` ou converter para string), pois isso invalida a redução.

---

## 5. Roteiro de Laboratório (Semana 15 — Parte 1)

1. **Cálculo de Explosão vs. POR:**
   * Considere 4 processos executando cada um 2 instruções locais privadas (`a_i`, `b_i`) independentes seguidas de uma barreira síncrona. Calcule: (a) quantas sequências de intercalação completas existem antes da barreira ($\frac{8!}{(2!)^4}$); (b) quantos estados distintos existem antes da barreira ($3^4$); e (c) quantos estados são explorados com POR ideal ($1 + 4 \times 2 = 9$).
2. **Teste Mental da Regra C3:**
   * Desenhe o grafo completo e o grafo reduzido do sistema $P_1 \parallel P_2$ da Secção 3 (`loop_1` vs `error := true`) e marque exatamente em qual estado a verificação de ciclo na pilha DFS dispara a expansão total pela regra C3 [38].

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[13]** Principles of model checking - Semantic Scholar (Baier & Katoen).
* **[38]** Christel Baier & Joost-Pieter Katoen, *Principles of Model Checking*, MIT Press (Cap. 8: *Partial Order Reduction*).

---

## Navegação

* **Topo:** [Índice do Estágio 08](./README.md)
* **Próximo:** [02 — Especificação Temporal de Ações em TLA+ e Verificador TLC](./02-tla-plus-and-tlc.md)
