# 04 — Fronteira de Decidibilidade e Espectro da Verificação

[Índice do Estágio](./README.md) | [Anterior: 03 — Cálculo de Resolução Proposicional](./03-propositional-resolution.md) | [Próximo Estágio: 02 — FOL e Tipos Dependentes →](../stage-02/README.md)

---

Se já temos a transformação de Tseitin (Módulo 01), a tradução de código `if/else` para lógica (Módulo 02) e o cálculo de resolução completo (Módulo 03), surge a pergunta inevitável de todo iniciante: **por que não existe um único botão mágico na IDE que analise qualquer programa em C, Rust ou Python, termine em segundos e diga com 100% de certeza "zero bugs" ou "há um bug na linha 42"?**

A resposta não é falta de investimento em engenharia nem limitação temporária das ferramentas atuais. Trata-se de uma **barreira matemática absoluta** da teoria da computação, descoberta por Alan Turing em 1936 antes mesmo da existência dos primeiros computadores eletrônicos [1]. Compreender essa fronteira é o que separa quem usa ferramentas formais às cegas de quem sabe escolher o paradigma certo para cada problema real [1, 2, 4].

---

## Conceitos e Terminologia

* **Problema de Decisão:** qualquer pergunta computacional cuja resposta final é exatamente **"SIM"** ou **"NÃO"** (por exemplo: *"esta fórmula CNF é satisfatível?"* ou *"este programa entra em loop infinito?"*).
* **Decidibilidade:** um problema de decisão é **decidível** se existe um algoritmo (Máquina de Turing) que, para **toda** entrada possível, **sempre termina** em tempo finito e devolve a resposta certa (`SIM` ou `NÃO`).
* **Indecidibilidade:** um problema é **indecidível** quando é matematicamente **impossível** existir qualquer algoritmo que funcione para todas as entradas terminando sempre com a resposta correta.
* **Semi-decidibilidade (Recursivamente Enumerável):** um meio-termo importantíssimo! Existe um algoritmo que **sempre termina** e responde `SIM` quando a resposta verdadeira é `SIM` (por exemplo: um *fuzzer* ou *model checker* rodando passo a passo eventualmente encontra o bug se ele existir, ou um provador de primeira ordem eventualmente acha a prova se a fórmula for válida), mas **pode rodar para sempre** sem nunca terminar quando a resposta é `NÃO`.
* **Classes de Complexidade ($P$, $NP$, $\text{co-NP}$, $PSPACE$):** medem o custo computacional de problemas que *são* decidíveis:
  * **$P$:** resolúvel em tempo polinomial ($O(n^k)$) — considerado tratável na teoria.
  * **$NP$-completo:** problemas onde *conferir* um candidato pronto é rápido (tempo polinomial), mas *encontrar* o candidato parece exigir busca exponencial no pior caso (ex.: SAT).
  * **$\text{co-NP}$-completo:** problemas onde *refutar* com um contraexemplo é rápido, mas provar que *todos* os casos funcionam (ex.: provar que uma fórmula é tautologia ou que dois circuitos são equivalentes) é exponencial no pior caso.
  * **$PSPACE$-completo:** problemas que cabem em memória polinomial, mas podem exigir tempo exponencial (ex.: verificar propriedades temporais LTL ao longo de execuções).
* **Linguagem Turing-Completa:** linguagem de programação (como C, Python, Rust, Java) capaz de expressar laços sem cota fixa (`while`), recursão arbitrária e memória potencialmente ilimitada.
* **Propriedade Semântica Não-Trivial:** qualquer pergunta sobre **o que o programa faz ao rodar** (não sobre sua sintaxe, como "quantas linhas tem o arquivo?"), e que seja verdadeira para *alguns* programas e falsa para *outros* (ex.: *"retorna zero?"*, *"nunca divide por zero?"*).

---

## 1. O Problema da Parada (Prova por Diagonalização em Pseudo-Código)

Em 1936, Alan Turing fez uma pergunta simples: é possível escrever uma função `para(prog, entrada)` que receba o código-fonte de qualquer programa `prog` e uma `entrada`, e devolva sempre `True` se `prog(entrada)` eventualmente parar, ou `False` se `prog(entrada)` entrar em loop infinito — **sem que a própria `para` nunca trave em loop**?

Pense nisso como tentar construir um **oráculo perfeito** que nunca falha e nunca demora infinito. Vamos provar que esse oráculo **não pode existir** criando um programa malicioso que o força a mentir (técnica chamada **diagonalização**):

```python
# Suponha, por absurdo, que um engenheiro genial criou o oraculo perfeito:
# def para(prog: str, entrada: str) -> bool: ...

def paradoxo(codigo: str):
    if para(codigo, codigo):   # Pergunta: "codigo" para se rodar sobre si mesmo?
        while True:            # Se o oraculo disser SIM -> entra em LOOP INFINITO!
            pass
    else:
        return "Parei!"        # Se o oraculo disser NAO -> PARA imediatamente!
```

Agora faça o teste fatal: execute **`paradoxo(codigo_de_paradoxo)`**, passando o próprio código-fonte de `paradoxo` como entrada! Como todo programa válido tem um código-fonte em texto, essa chamada é perfeitamente legal. Veja o paradoxo lógico inescapável:
1. **Caso 1:** suponha que `paradoxo(paradoxo)` **para**. Como `para` é perfeito, `para(paradoxo, paradoxo)` tem de devolver `True`. Mas entrando no `if True:`, `paradoxo` executa `while True: pass` e **entra em loop infinito**! Contradição!
2. **Caso 2:** suponha que `paradoxo(paradoxo)` **entra em loop infinito**. Então `para(paradoxo, paradoxo)` tem de devolver `False`. Mas entrando no `else:`, `paradoxo` retorna `"Parei!"` e **para**! Contradição!

Como **ambos** os casos são impossíveis, nossa suposição inicial era falsa: **nenhum algoritmo `para(prog, entrada)` pode existir em nenhuma linguagem de programação** [1].

### Decidível vs. Semi-decidível na Prática (Por que Bugs São Achados, Mas Provas Falham?)
Note uma assimetria fascinante que explica metade das ferramentas da indústria:
* **Encontrar um bug (ou uma prova em FOL) é semi-decidível:** imagine um verificador que vai testando execuções de tamanho $1, 2, 3, \dots$ passo a passo. Se o programa *tiver* um bug alcançável no passo 47, o verificador **vai encontrá-lo e parar** dizendo `"BUG!"`. Mas se o programa *nunca* tiver bug e tiver um laço infinito válido (como um servidor web), essa busca passo a passo roda para sempre sem nunca ter certeza de que o passo 10 bilhões não vai falhar!
* Um problema só é **decidível** quando existe garantia de terminação **tanto** para `SIM` quanto para `NÃO`.

```text
Algoritmo DECIDIVEL:
  Entrada x ---> [ Executa sempre em tempo finito ] ---> SIM ou NAO (sempre para!)

Algoritmo SEMI-DECIDIVEL (ex.: buscar bug em execucao infinita):
  Entrada x ---> se resposta = SIM  ---> PARA e devolve "SIM!"
             \-> se resposta = NAO  ---> pode rodar PARA SEMPRE sem responder!
```

---

## 2. Do Problema da Parada ao Teorema de Rice e a Cook–Levin

### Teorema de Rice (1953) — Por que *Todo* Bug de Comportamento é Indecidível
Você pode pensar: *"Tudo bem não saber se um programa para, mas eu só quero checar se meu programa C nunca divide por zero, ou se duas funções calculam a mesma coisa!"* O **Teorema de Rice** mostra que **toda** pergunta semântica não-trivial cai no mesmo abismo:

$$\text{Toda propriedade semântica não-trivial de programas Turing-completos é indecidível.}$$

**Como ler em português:** "Qualquer pergunta sobre o comportamento em execução de um programa arbitrário (que não seja trivialmente 'sempre sim' ou 'sempre não' para todo programa do mundo) é tão impossível de automatizar perfeitamente quanto o Problema da Parada."

**Por quê? (Redução 1 — Divisão por Zero):** Se existisse um detector perfeito `divide_por_zero(prog)`, eu poderia descobrir se qualquer programa `Q(x)` para construindo o mini-programa abaixo:
```c
void truque_div(x) {
    Q(x);           // Executa Q(x) primeiro (supondo que Q não divide por zero)
    int z = 1 / 0;  // Só chega nesta linha se Q(x) parar!
}
```
`truque_div` divide por zero **se e somente se** `Q(x)` parar! Logo `divide_por_zero(truque_div)` resolveria o Problema da Parada — impossível [1].

**Por quê? (Redução 2 — Equivalência de Funções):** Se existisse `equivalentes(P1, P2)` decidindo se dois programas calculam a mesma função, bastaria comparar:
```c
int p1(int x) { Q(x); return 0; }
int p2(int x) { return 0; }
```
`p1` e `p2` são equivalentes **se e somente se** `Q(x)` sempre parar! Logo equivalência geral de programas também é indecidível [1].

### Teorema de Cook–Levin (1971) e o Custo da Explosão de Estados
Mesmo quando eliminamos memória infinita e laços sem limite — restringindo tudo a **sistemas finitos** (circuitos ou programas de $n$ bits sem laços) — o problema vira decidível (em tese, podemos testar todas as entradas), mas esbarra na complexidade computacional [1]:

| Classe de Complexidade | Significado Intuitivo | Exemplo em Verificação Formal |
| :--- | :--- | :--- |
| **$P$** | Resolúvel em tempo polinomial ($n^2, n^3$) | Checar se um contraexemplo satisfaz a fórmula; Resolução Unitária (BCP); *Model Checking* CTL no tamanho do grafo explícito. |
| **$NP$-completo** | Conferir uma resposta é $P$, mas achá-la parece exigir busca exponencial | **SAT** proposicional (achar entrada que ativa bug em circuito combinacional) [1]. |
| **$\text{co-NP}$-completo** | Refutar com um erro é $P$, mas provar que *todos* os casos passam é exponencial | Provar que uma fórmula é tautologia ou que dois circuitos de 64 bits são equivalentes. |
| **$PSPACE$-completo** | Cabe em memória polinomial, mas o tempo pode ser exponencial | **Model Checking LTL** (verificar propriedades temporais sobre sistemas finitos concorrentes) [1]. |

**Dimensão prática:** um único registrador de 64 bits já tem $2^{64} \approx 1{,}8 \times 10^{19}$ estados possíveis! Enumerar um por um a 1 bilhão de estados por segundo levaria **584 anos**. Por isso, mesmo em sistemas finitos decidíveis, precisamos de técnicas simbólicas (SAT, BDDs, SMT) que manipulem conjuntos enormes de estados sem enumerá-los um a um [1, 4].

---

## 3. O Trilema da Verificação e as Cinco Grandes Áreas

Diante da indecidibilidade (mundo infinito) e da explosão exponencial (mundo finito), é matematicamente **impossível** construir um verificador de software geral que seja simultaneamente:
1. **100% Automático** (termina sempre sem ajuda humana),
2. ***Sound*** (zero falsos negativos: nunca deixa escapar um bug real), e
3. **Completo** (zero falsos positivos: nunca emite um alarme falso).

Cada uma das **5 grandes áreas** da verificação formal escolhe um vértice distinto desse compromisso [1, 2, 4]:

```mermaid
flowchart TD
    Problem["Problema Geral de Verificação (Indecidível para Software Arbitrário)"]
    Problem -->|"Abre mão da Automação plena (aceita ajuda humana)"| Ded["1. Métodos Dedutivos (Dafny / Lean 4 / Rocq / Vampire)"]
    Problem -->|"Abre mão do Infinito (modela sistema finito ou k passos)"| MC["2. Model Checking (TLA+ / SPIN / CBMC / Kani)"]
    Problem -->|"Abre mão da Completude (aceita falsos alarmes)"| AI["3. Interpretação Abstrata (Frama-C/Eva / Infer / IKOS)"]
    Problem -->|"Compara duas versões sem especificação total"| EQ["4. Verificação de Equivalência (CEC / Alive2)"]
    Problem -->|"Inverte o fluxo: gera sistema a partir da regra"| SYN["5. Síntese Formal (GR(1) / SyGuS)"]
```

| Paradigma | O que sacrifica para vencer a barreira | Garantia forte resultante | Exemplos de ferramentas |
| :--- | :--- | :--- | :--- |
| **Métodos Dedutivos** | Automação plena: exige invariantes de laço, variantes ou táticas humanas | Expressividade total até sistemas infinitos e metateoria | `Dafny`, `Lean 4`, `Rocq`, `Z3`, `Vampire` |
| **Model Checking (Explícito/BDD)** | Generalidade infinita: exige modelo finito ou abstração finita | Automação total + contraexemplo exato passo a passo | `TLA+`, `SPIN`, `NuSMV` |
| **Bounded Model Checking (BMC)** | Prova não-limitada: verifica apenas até profundidade $k$ | Caça automática precisa de bugs reais em C/Rust | `CBMC`, `Kani` |
| **Interpretação Abstrata** | Completude: sobreaproxima estados (aceita falsos alarmes) | Automação total, terminação garantida e *soundness* em grande escala | `Frama-C/Eva`, `Infer`, `IKOS` |
| **Equivalência / Síntese** | Escopo focado em comparação (`P1 == P2`) ou geração restrita | Valida otimizações de compilador ou gera controladores corretos | `Alive2`, `CompCert`, `Strix` |

### Guia Rápido de Decisão: Qual Paradigma Escolher em Projetos Reais?

```mermaid
flowchart LR
    Start{"O sistema tem estado finito?"} -->|"Sim (circuito / protocolo limitado)"| Fin{"Quer comparar 2 versões ou checar propriedade temporal?"}
    Fin -->|"Propriedade temporal / deadlock"| UseMC["Use Model Checking (TLA+ / SPIN)"]
    Fin -->|"Comparar circuito A vs B"| UseEQ["Use Equivalência (CEC / SAT)"]
    Start -->|"Não (software com heap / laços / listas)"| Inf{"Aceita escrever invariantes / provas?"}
    Inf -->|"Sim (código crítico de alto valor)"| UseDed["Use Métodos Dedutivos (Dafny / Lean 4 / Rocq)"]
    Inf -->|"Não (base legada de 500k+ linhas)"| Leg{"Quer zero falsos negativos ou caçar bugs até k passos?"}
    Leg -->|"Zero falsos negativos"| UseAI["Use Interpretação Abstrata (Frama-C/Eva)"]
    Leg -->|"Caçar bugs concretos até profundidade k"| UseBMC["Use BMC (CBMC / Kani)"]
```

---

## 4. Análise Detalhada: A Matriz de 6 Problemas Concretos

Para fixar esse mapa antes do Estágio 02, veja a classificação detalhada de 6 problemas reais [1, 4]:

| Problema | Espaço de Estados | Decidível? | Paradigma e Ferramentas |
| :--- | :--- | :--- | :--- |
| **1. Equivalência de dois somadores combinacionais de 64 bits** | Finito ($2^{128}$ entradas) | **Sim** ($\text{co-NP}$-completo) | Verificação de Equivalência (CEC via SAT/AIG) |
| **2. Ausência de *deadlock* num protocolo com 3 processos e filas de tamanho 4** | Finito (grande, mas limitado) | **Sim** ($PSPACE$) | *Model Checking* explícito/simbólico (SPIN / TLA+) |
| **3. Ausência de divisão por zero em 500k linhas de C embarcado** | Infinito / astronômico | **Não** (em geral) | Interpretação Abstrata (Frama-C/Eva + RTE) |
| **4. Correção funcional do *Merge Sort* para listas de qualquer tamanho** | Infinito ($\mathbb{N}$ / listas) | **Não** (em geral) | Métodos Dedutivos (Dafny / Lean 4 / Rocq) |
| **5. Deteção de *out-of-bounds* em *parser* C desenrolando laços até 8 iterações** | Finito (limitado por $k=8$) | **Sim** ($NP$-completo via SAT/SMT) | BMC de Software (CBMC / Kani) |
| **6. Terminação de todo programa C arbitrário** | Infinito | **Não** (Problema da Parada) | Prova dedutiva com variante bem fundada (`decreases`) |

**Justificativa detalhada de cada item:**
1. **Somadores de 64 bits:** são circuitos combinacionais puros (sem memória nem laços). As entradas somam $64 + 64 = 128$ bits, logo existem exatamente $2^{128}$ entradas. O problema é decidível em princípio; como simular $2^{128}$ casos levaria bilhões de anos, ferramentas CEC reduzem a comparação a circuitos AIG/CNF e provam equivalência estrutural ou via SAT ($\text{co-NP}$-completo).
2. **Protocolo com 3 processos e filas de tamanho 4:** tanto o número de processos quanto o tamanho do buffer (`4`) são constantes fixas finitas. O grafo completo de estados é finito (embora cresça exponencialmente com os processos). Logo, *Model Checking* explora todos os estados alcançáveis automaticamente e responde com certeza se há *deadlock*.
3. **500k linhas de C embarcado (divisão por zero):** pelo Teorema de Rice, decidir exatamente divisão por zero em C arbitrário é indecidível; além disso, é inviável anotar invariantes manuais em 500 mil linhas. A Interpretação Abstrata (Frama-C/Eva) sobreaproxima intervalos numéricos (`[min, max]`) automaticamente: garante zero falsos negativos (*soundness*) aceitando revisar eventuais falsos alarmes.
4. **Correção do *Merge Sort* para listas arbitrárias:** o domínio é infinito (listas de comprimento $0, 1, 2, \dots$ sem teto). Um *model checker* finito só testaria listas até tamanho $k$. Apenas métodos dedutivos com **indução estrutural** provam que a saída está ordenada e conserva os elementos para **todo** tamanho possível.
5. **Parser C até 8 iterações (*Bounded Model Checking*):** ao cortar todos os laços em no máximo $k=8$ iterações, toda execução tem comprimento limitado e memória limitada. O problema volta a ser finito e decidível via tradução SSA + SAT/SMT (CBMC para C, Kani para Rust), encontrando bugs reais de memória sem falsos positivos.
6. **Terminação de programa C arbitrário:** é literalmente o Problema da Parada! Não existe botão automático universal. Para provar terminação (por exemplo em drivers de kernel ou contratos inteligentes), usamos Métodos Dedutivos onde o engenheiro fornece uma **variante** inteira não-negativa (`decreases`) que cai estritamente a cada passo do laço.

---

## 5. Como Pequenas Mudanças de Escopo Mudam a Decidibilidade

Para treinar sua intuição de engenheiro de verificação, observe como alterar **um único detalhe** na modelagem de um sistema move o problema entre decidível e indecidível:

| Sistema Original (Indecidível) | Restrição Prática Aplicada | Novo Status |
| :--- | :--- | :--- |
| Programa C com `while` sem limite | Fixar desenrolamento máximo de `k = 10` passos (BMC) | **Decidível** (finito via SAT/SMT) |
| Sistema distribuído com filas infinitas | Limitar cada fila a capacidade máxima `4` mensagens | **Decidível** (grafo de estados finito) |
| Programa com inteiros matemáticos ($\mathbb{Z}$) e multiplicação não-linear | Manter apenas soma/subtração linear ($\text{LIA}$) ou vetores de 32 bits | **Decidível** (aritmética de Presburger / *bit-vectors*) |
| Analisador exato de divisão por zero | Trocar exatidão por sobreaproximação de intervalos `[min, max]` | **Termina sempre** (mas pode gerar falsos alarmes!) |

### Por que a Interpretação Abstrata Gera Falsos Alarmes (Exemplo de Intervalos)
Suponha que um analisador automático de intervalos (`Frama-C/Eva`) avalia este código sem executar todos os caminhos separados:
```c
if (x > 0) { y = 1; } else { y = -1; }
int z = 100 / y;   // Há divisão por zero aqui?
```
Na realidade, `y` só pode valer `1` ou `-1` — nunca `0`! Porém, se o domínio abstrato guarda apenas um intervalo contínuo `[min, max]` após juntar os dois ramos do `if/else`, ele une `{1}` e `{-1}` no intervalo **`[-1, 1]`**. Como `0` está dentro de `[-1, 1]`, o analisador emite um **alarme falso** avisando *"possível divisão por zero"*! Ele prefere avisar demais (*soundness* = zero bugs escondidos) do que correr o risco de perder um bug real ou travar tentando resolver o Problema da Parada [1, 4].

### Resumo Prático: O Que Cada Técnica Garante ao Engenheiro

| Se você executa... | E a ferramenta diz "SEGURO / PROVADO"... | E a ferramenta diz "BUG / ALARME"... |
| :--- | :--- | :--- |
| **Testes Unitários / Fuzzing** | Vale só para os casos testados (pode haver bugs escondidos) | Bug real reproduzível encontrado! |
| **BMC (CBMC / Kani até $k$)** | Seguro até $k$ iterações (pode haver bug no passo $k+1$) | Bug real reproduzível encontrado! |
| **Model Checking Finito** | 100% seguro no modelo finito construído | Contraexemplo exato passo a passo encontrado! |
| **Interpretação Abstrata (*Sound*)** | **100% livre daquela classe de erro** (zero falsos negativos!) | Pode ser bug real **ou** alarme falso por perda de precisão |
| **Métodos Dedutivos (Dafny / Lean)** | **100% provado para entradas infinitas** (desde que o contrato esteja certo) | Falta um invariante/lema ou há mesmo um erro no código |

---

## Roteiro de Laboratório

1. Releia os slides introdutórios de IA159 [1] e as notas de Cambridge [4], anotando os 5 pilares da verificação formal.
2. Para cada um dos 6 problemas da matriz da Seção 4, tente explicar sem olhar a resposta: (a) por que o espaço de estados é finito ou infinito, e (b) qual vértice do trilema a ferramenta recomendada escolheu sacrificar.
3. Redija uma justificativa curta (1 parágrafo por ferramenta) explicando por que o Teorema de Rice **não** impede o **Frama-C/Eva** (Airbus) nem o **Dafny** (AWS) de serem usados com sucesso em produção.
4. Invente mais 2 exemplos próprios da sua área (ex.: protocolo HTTP, contrato inteligente ou driver) e posicione cada um na matriz de decidibilidade e na árvore de decisão da Seção 3.

---

## Referências

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[2]** CS5232: Formal Specification and Design Techniques — Ilya Sergey.
* **[4]** John Harrison — *Formal verification* (University of Cambridge).
