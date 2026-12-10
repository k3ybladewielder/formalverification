# 01 — Compilação Certificada: Arquitetura do CompCert e CertiCoq

[Índice do Estágio 14](./README.md) | [Próximo: 02 — Semântica do LLVM IR: UB, `undef`, `poison` e Refinamento](./02-llvm-ir-ub-undef-poison.md)

---

Imagine que uma equipe aeroespacial usou o Frama-C/Eva e o Rocq para provar matematicamente que o código C ou funcional do controlador de voo de um satélite nunca sofre divisão por zero nem transborda memória. Depois, essa equipe compila o código com `gcc -O2` ou `clang -O2` para gerar o binário de máquina. Surge uma pergunta desconfortável: **se o compilador tiver um bug silencioso (*miscompilation*), todo o esforço de verificação formal no código-fonte vai por água abaixo — porque o executável final fará algo diferente do código provado!** [15, 16].

Como não queremos exigir que o engenheiro escreva uma especificação matemática separada para o comportamento do binário de cada programa, usamos a verificação de equivalência: provamos que o binário compilado preserva o comportamento do código-fonte ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$) [15]. Para garantir isso, a ciência da computação criou duas estratégias complementares: **Compiladores Certificados** (**CompCert** e **CertiCoq**, provados uma vez por todas em Rocq) e ***Translation Validation*** (**Alive2**, que verifica compilação por compilação automaticamente) [15].

---

## Conceitos e Terminologia

### 1. Estratégias de Garantia e Base Confiável
* **Base Confiável (*Trusted Computing Base* — TCB):** Conjunto mínimo de ferramentas e suposições em que somos obrigados a acreditar sem prova mecânica interna. Num compilador comum, o compilador inteiro (milhões de linhas de C++) faz parte da TCB. Reduzir a TCB significa tirar o compilador da lista de coisas em que precisamos confiar cegamente.
* **Compilação Certificada (*Certified Compilation*):** Estratégia em que o próprio compilador é programado e provado matematicamente dentro de um assistente de provas interativo (como o **Rocq**, anteriormente chamado Coq) [15]. Demonstra-se, *de uma vez por todas*, o teorema: *"para qualquer programa fonte válido $P_{\text{src}}$ que não tenha Comportamento Indefinido, o código alvo $P_{\text{tgt}}$ produzido pelo compilador preserva toda a semântica observável de $P_{\text{src}}$"* [15].
* ***Translation Validation*:** Estratégia em que o compilador continua escrito em C++ não verificado (para manter velocidade e dezenas de otimizações agressivas), mas cada par específico $(P_{\text{src}}, P_{\text{tgt}})$ produzido durante uma compilação é checado *a posteriori* por um verificador automático em SMT (como o **Alive2**) [15].

### 2. CompCert, Linguagens Intermédias e Simulação
* **CompCert:** Compilador otimizador certificado para um amplo subconjunto de **ISO C99**, criado e provado em **Coq/Rocq** por Xavier Leroy e equipe [15].
* **Representações Intermédias (IRs) do CompCert:** Um compilador não pula diretamente de C para instruções de processador (x86/ARM); ele traduz o código passo a passo por linguagens intermediárias cada vez mais próximas do hardware. No CompCert, as principais etapas são **Clight**, **Cminor** e **RTL** (*Register Transfer Language*) antes de virar código **Assembly** [15].
* **Diagrama de Simulação (*Forward / Backward Simulation*):** Técnica matemática indutiva usada para provar que um passe $T_i$ entre duas linguagens ($L_i \rightsquigarrow L_{i+1}$) preserva o comportamento passo a passo sem precisar comparar programas inteiros de uma só vez [15].
* **CertiCoq:** Compilador certificado em **Rocq** que traduz programas funcionais puros escritos em **Gallina** (a própria linguagem do Rocq) diretamente para **C** ou **WebAssembly (Wasm)**, preservando as provas feitas no assistente de provas até o código executável [15].

---

## 1. Arquitetura em Estágios do CompCert (*Clight* $\to$ *Cminor* $\to$ *RTL* $\to$ *Assembly*)

Por que o CompCert usa cerca de 20 passes pequenos em vez de provar "C equivale a x86" de uma só vez? Porque lidar ao mesmo tempo com expressões complexas de C, alocação de pilha, otimizações algébricas e registradores da CPU numa única prova seria humanamente impossível. Cada linguagem intermediária remove **uma** complexidade por vez [15]:

```mermaid
flowchart LR
    C["ISO C99 (CompCert C)"] -->|"Remove efeitos em expr."| Clight["Clight (AST C limpa e tipada)"]
    Clight -->|"Layout de pilha e memoria"| Cminor["Cminor (Sem tipos C, memoria explicita)"]
    Cminor -->|"Converte arvores em grafos"| RTL["RTL (Grafo CFG + Pseudo-Registradores)"]
    RTL -->|"CSE, ConstProp, DeadCode, RegAlloc"| LTL["LTL / Linear / Mach (Registradores fisicos)"]
    LTL -->|"Impressao final"| ASM["Assembly: x86 / ARM / RISC-V / PowerPC"]
```

Veja concretizando com um mini-trecho de C o que acontece em cada estágio:

```c
// Codigo original em C (CompCert C)
int ajusta(int x) {
    int y = 0;
    if (x > 0) {
        y = (x++) + 1;
    }
    return y;
}
```

1. **CompCert C $\to$ Clight:** Em C comum, a expressão `(x++) + 1` mistura cálculo aritmético com um efeito colateral escondido (`x++`) e depende de regras sutis de ordem de avaliação (*sequence points*). **Clight** reescreve isso numa forma estruturada onde expressões são puras e efeitos colaterais viram comandos separados e explícitos (`tmp = x; x = x + 1; y = tmp + 1`).
2. **Clight $\to$ Cminor:** **Cminor** remove tipos de alto nível da linguagem C (`struct`, `union`, assinaturas complexas) e converte qualquer variável local cujo endereço foi tomado (`&x`) em um deslocamento numérico explícito dentro do bloco de **memória na pilha** (*stack frame*). As expressões passam a operar diretamente sobre palavras inteiras, ponteiros e acessos explícitos à memória.
3. **Cminor $\to$ RTL (*Register Transfer Language*):** Os comandos estruturados (`if`, `while`) são transformados num **Grafo de Fluxo de Controle (CFG)** composto por nós numerados com instruções simples de três endereços usando infinitos **pseudo-registradores** virtuais:
   * Nó `L1`: se `r1 > 0` vá para `L2`, senão vá para `L3`;
   * Nó `L2`: `r2 = r1 + 1` $\to$ vá para `L4`;
   * Nó `L3`: `r2 = 0` $\to$ vá para `L4`;
   * Nó `L4`: `return r2`.
   É exatamente sobre **RTL** que o CompCert executa suas otimizações clássicas: propagação de constantes, eliminação de subexpressões comuns (CSE), eliminação de código morto e *inlining*.
4. **RTL $\to$ LTL / Linear / Mach $\to$ Assembly:** Os infinitos pseudo-registradores são mapeados para os poucos registradores físicos reais do processador (ex.: `EAX`, `RBX` no x86 — com *spilling* para a pilha quando há mais variáveis vivas do que registradores físicos), o grafo vira uma lista linear de instruções com saltos condicionais e finalmente gera código **Assembly** real para x86, ARM, RISC-V ou PowerPC [15].

### Por que Cada Seta é Provada Separadamente?
Porque provar a equivalência entre `CompCert C` e `Clight` exige raciocinar apenas sobre efeitos colaterais em expressões (sem se preocupar com registradores x86), enquanto provar `RTL` $\to$ `LTL` exige raciocinar apenas sobre alocação de registradores (sem se preocupar com sintaxe de `if/while` em C). Ao encadear ~20 teoremas modulares pequenos por transitividade, o CompCert produz uma prova formal completa do código C até o Assembly final [15]!

| Estágio / IR do CompCert | O que representa | Principal Transformação Provada |
| :--- | :--- | :--- |
| **CompCert C** | Subconjunto formalizado de ISO C99 | Semântica operacional com avaliação não-determinística de expressões |
| **Clight** | AST de C sem efeitos colaterais em expressões | Separa atribuições embutidas (`x++`) em comandos sequenciais claros |
| **Cminor** | Linguagem imperativa sem tipos C | Converte `struct`s e variáveis endereçadas em deslocamentos explícitos de pilha |
| **RTL** | Grafo de fluxo (CFG) + infinitos pseudo-registradores | Onde rodam otimizações (CSE, propagação de constantes, DCE, *inlining*) |
| **LTL / Linear / Mach** | Fluxo linear + registradores físicos reais | Alocação de registradores (*spilling*), prólogo/epílogo de chamadas (ABI) |
| **Assembly** | Instruções nativas x86, ARM, RISC-V, PowerPC | Emissão final mantendo preservação semântica ponta a ponta [15] |

### Como o CompCert Modela Memória Entre Estágios (Ponte para o Alive2)
Um detalhe crucial que torna o CompCert tão influente (e que inspirou diretamente o modelo de memória do Alive2 no módulo `03`) é seu **modelo de memória baseado em blocos**:
* Em vez de tratar a RAM como um único vetor gigante de bytes, o CompCert representa cada alocação (variável global, *array* na pilha ou `malloc`) como um **bloco lógico separado** identificado por um par `(block_id, offset)`.
* Ponteiros pertencentes a blocos diferentes nunca se confundem por aritmética acidental de endereços, e escrever fora do intervalo `[0, tamanho_do_bloco)` é indefinido.
* Na passagem **Clight $\to$ Cminor**, apenas variáveis cujo endereço é tomado (`&x`) recebem um bloco próprio na pilha; variáveis locais comuns ficam em pseudo-registradores virtuais, reduzindo drasticamente o esforço das provas de *aliasing* nos passes seguintes!

---

## 2. Diagramas de Simulação (*Forward* e *Backward Simulation*)

Como provar em Rocq que cada seta $T_i : L_i \to L_{i+1}$ não altera o comportamento do programa? O CompCert usa **diagramas de simulação** [15]. A ideia é a versão para compiladores da **bissimulação** que vimos no módulo `03` do Estágio 13!

```mermaid
flowchart LR
    S0["Estado Fonte s_i"] -->|"Passo na fonte (traco t)"| S1["Proximo Estado s'_i"]
    S0 ---|"Invariante R(s_i, s_{i+1})"| T0["Estado Alvo s_{i+1}"]
    T0 -->|"0 ou mais passos no alvo (mesmo traco t)"| T1["Proximo Estado s'_{i+1}"]
    S1 ---|"Invariante R(s'_i, s'_{i+1})"| T1
```

Formalmente, definimos um invariante de acoplamento $\mathcal{R}(s_i, s_{i+1})$ relacionando um estado do programa antes do passe ($L_i$) e um estado do programa após o passe ($L_{i+1}$):

$$\forall s_i, s'_i, s_{i+1}, t:\quad \Big( \mathcal{R}(s_i, s_{i+1}) \;\land\; s_i \xrightarrow{t}_{L_i} s'_i \Big) \implies \exists s'_{i+1}:\; \Big( s_{i+1} \xrightarrow{t}^*_{L_{i+1}} s'_{i+1} \;\land\; \mathcal{R}(s'_i, s'_{i+1}) \Big)$$

> **Como ler em português:** "Sempre que os estados antes e depois do passe estiverem alinhados pelo invariante $\mathcal{R}$ e o programa fonte der um passo gerando o evento externo $t$ (por exemplo, uma chamada de I/O ou nenhum evento, $\varepsilon$), então o programa alvo consegue dar zero ou mais passos gerando **exatamente o mesmo** evento externo $t$ e terminando em novos estados que continuam alinhados por $\mathcal{R}$!"
> * **Exemplo concreto (Propagação de Constantes em RTL):** Suponha que o passe substituiu `x := 3; y := x + 2; return y` por `x := 3; y := 5; return y`.
>   * **Invariante $\mathcal{R}$:** *"o registrador `x` no alvo vale sempre `3`, todos os demais registradores em uso têm o mesmo valor que na fonte e a memória coincide"*.
>   * **Passo 1 (`x := 3`):** Ambos colocam `3` em `x`; $\mathcal{R}$ continua valendo.
>   * **Passo 2 (`y := x + 2` vs. `y := 5`):** Na fonte, `x` vale `3` por $\mathcal{R}$, logo `y` recebe `3 + 2 = 5`; no alvo, `y` recebe `5` direto. Os dois estados seguem alinhados por $\mathcal{R}$!
>   * **Passo 3 (`return y`):** Ambos produzem o evento observável de retorno `5`.

### *Forward* vs. *Backward Simulation* e *Trusted Computing Base* (TCB)
* **Simulação para Frente (*Forward Simulation*):** Dado um passo da **fonte** $P_{\text{src}}$, existe um movimento correspondente no **alvo** $P_{\text{tgt}}$ (diagrama acima). É muito mais natural de provar manualmente em Rocq porque a prova segue a estrutura da fonte.
* **Simulação para Trás (*Backward Simulation*):** Dado qualquer passo possível do **alvo** $P_{\text{tgt}}$, ou a fonte entra em UB, ou a fonte consegue reproduzi-lo. É exatamente a definição de **refinamento semântico ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)**! O CompCert prova um teorema geral em Rocq mostrando que, como a linguagem alvo (assembly) é determinística e a fonte não teve UB, toda *forward simulation* converte-se automaticamente numa *backward simulation* [15].
* **Cuidado com laços silenciosos (*Stuttering*):** Quando uma otimização elimina código morto e o alvo dá **0 passos** ($s_{i+1} = s'_{i+1}$), é obrigatório fornecer uma medida decrescente bem-fundada ($\mu(s'_i) < \mu(s_i)$) para impedir que infinitos passos da fonte sejam mapeados em zero passos do alvo, garantindo que laços não sejam destruídos nem inventados!
* **O Que Ainda Fica na TCB do CompCert?** Mesmo num compilador certificado, não existe "confiança zero": ainda confiamos na correção da formalização da semântica de C e da ISA alvo (x86/ARM) escritas em Rocq, no pequeno núcleo verificador de provas do Rocq e no *assembler*/*linker* externos que convertem o assembly textual para binário ELF executável.

### Passo a Passo de um Diagrama de Simulação com *Stuttering* (Código Morto)
Considere o passe de Eliminação de Código Morto (*Dead Code Elimination* — DCE):
* **Fonte ($P_{\text{src}}$):** `(1) x := 10;` $\to$ `(2) tmp := x + 5;` $\to$ `(3) return x;`
* **Alvo ($P_{\text{tgt}}$):** `(1) x := 10;` $\to$ `(2) return x;`

Aqui `tmp` nunca é lido. Definimos o invariante $\mathcal{R}(s_{\text{src}}, s_{\text{tgt}})$ como: *"a variável `x` e o contador de programa relevante coincidem (ignorando `tmp`)"*, e a medida $\mu$ como o número de instruções restantes na fonte.
1. No passo `(1) x := 10`, fonte e alvo dão 1 passo, ambos atualizam `x = 10` e mantêm $\mathcal{R}$.
2. No passo `(2) tmp := x + 5` da fonte, o alvo dá **0 passos** (*stuttering*!). $\mathcal{R}$ continua válido porque $\mathcal{R}$ ignora `tmp`, e $\mu$ cai de `2` para `1` — provando que o alvo não pode ficar parado para sempre!
3. No passo `(3) return x`, ambos emitem o retorno observável `10`.

> [!NOTE]
> **Estratégia Híbrida Dentro do Próprio CompCert:** Mesmo no CompCert, alguns algoritmos (como alocação de registradores por coloração de grafos ou *instruction scheduling*) são fáceis de implementar rápido em OCaml, mas muito trabalhosos de provar diretamente em Rocq. Para eles, o próprio CompCert adota *translation validation* interna: o algoritmo em OCaml propõe uma alocação e um pequeno verificador certificado em Rocq checa se aquela alocação específica preserva as variáveis vivas antes de aceitá-la!

---

## 3. CertiCoq: Levando Provas de Gallina até C e WebAssembly

Enquanto o CompCert foca em código imperativo **C**, quem desenvolve sistemas ou algoritmos provados diretamente em **Rocq** (Estágio 6) enfrenta outro gargalo: a extração padrão do Rocq para OCaml ou Haskell **não é formalmente verificada** e ainda exige o runtime e o coletor de lixo não verificados dessas linguagens [15].

O **CertiCoq** resolve esse problema construindo um compilador certificado em Rocq para programas funcionais escritos em **Gallina** [15]:

```mermaid
flowchart LR
    Gallina["Gallina (Codigo + Provas em Rocq)"] -->|"MetaRocq Reification"| AST["AST Formalizada em Rocq"]
    AST -->|"Erasure"| Clean["Remove Tipos Dependentes e Provas"]
    Clean -->|"ANF / CPS + Closure Conversion"| Low["IR Funcional Baixo Nivel + GC Certificado"]
    Low -->|"Codegen"| Out["C (compilavel pelo CompCert) ou WebAssembly (Wasm)"]
```

1. **Reificação (via MetaRocq):** Converte termos de Gallina (por exemplo, uma função recursiva `soma_lista : list nat -> nat` junto com a prova de que ela preserva certo invariante) para uma árvore sintática formalizada dentro do próprio Rocq.
2. **Apagamento (*Erasure*):** Remove tipos dependentes e termos de prova que existem apenas para verificação estática e não afetam a computação em tempo de execução (ex.: provas de que um índice está dentro dos limites somem no código compilado).
3. **Transformações ANF/CPS e *Closure Conversion*:** Transforma funções de alta ordem (`map`, `fold`), *pattern matching* e recursão em representações de baixo nível explícitas, com suporte certificado a *garbage collection* (coleta de lixo).
4. **Geração de C ou WebAssembly:** Emite código **C** (que pode inclusive ser passado ao próprio CompCert para gerar Assembly certificado ponta a ponta!) ou **WebAssembly (Wasm)** executável em navegadores/runtimes isolados com teorema de preservação semântica provado em Rocq [15].

Assim, combinando **Rocq + CertiCoq + CompCert**, um teorema provado sobre uma estrutura funcional em Gallina atravessa toda a cadeia de compilação até o código de máquina x86/ARM sem depender de compiladores OCaml/Haskell não verificados!

### Comparação de Fluxos: Extração Tradicional vs. CertiCoq + CompCert
| Etapa da Cadeia | Fluxo Padrão do Rocq | Fluxo Certificado (**CertiCoq + CompCert**) [15] |
| :--- | :--- | :--- |
| **Prova da Lógica** | Verificada pelo núcleo do Rocq | Verificada pelo núcleo do Rocq |
| **Tradução de Gallina** | Extração não verificada para OCaml/Haskell | **CertiCoq** (provado em Rocq até C) |
| **Compilação Nativa** | `ocamlopt` / GHC (não verificados) | **CompCert** (provado em Rocq até x86/ARM) |
| **Execução / GC** | Runtime complexo de OCaml/Haskell | Coletor de lixo certificado + código C minimalista |

Note que, no fluxo padrão, um bug no extrator ou no compilador OCaml ainda poderia comprometer a propriedade provada em Gallina; já na cadeia **CertiCoq + CompCert**, cada etapa possui prova formal ligada por composição [15].

---

## 4. Por que um Compilador Tradicional Como o LLVM Precisa do Alive2 (e Não Pode Ser Reescrito em Rocq)

Diante da elegância do CompCert, surge a pergunta óbvia: **por que não reescrevermos o LLVM inteiro em Rocq e acabarmos com todos os bugs de compilador?** Há quatro razões práticas decisivas [15]:

1. **Escala e Velocidade de Evolução:** O LLVM possui dezenas de milhões de linhas de C++, centenas de passes de otimização (`InstCombine`, `GVN`, `LoopVectorize`, etc.) e recebe centenas de *commits* por semana. Provar um novo passe em Rocq pode levar meses de doutorado; a indústria não pode esperar meses por cada nova otimização de vetorização para uma nova geração de CPU.
2. **Múltiplas Linguagens e Arquiteturas:** O CompCert compila um subconjunto limpo de ISO C99. O LLVM precisa suportar C, C++23, Rust, Swift, Julia, Zig, CUDA e dezenas de alvos de hardware.
3. **Desempenho Máximo (`-O3`):** Para extrair os últimos 15–30% de desempenho em kernels numéricos e sistemas modernos, o LLVM usa análises interprocedurais, *aliasing* agressivo e heurísticas complexas que seriam extremamente caras de formalizar em provas interativas.
4. **Custo da Prova vs. Automação SMT:** É exatamente por isso que o **Alive2** brilha como complemento ao CompCert [15]: em vez de provar o código C++ do compilador inteiro uma vez por todas, o Alive2 verifica automaticamente **a saída concreta** de cada passe do LLVM (`P_src ~> P_tgt`) usando o Z3, achando bugs reais no LLVM principal em segundos!

| Critério Comparativo | Compilação Certificada (**CompCert** / **CertiCoq**) [15] | *Translation Validation* (**Alive2** sobre LLVM) [15, 16] |
| :--- | :--- | :--- |
| **O que é provado?** | O **compilador inteiro** (vale para *todo* programa de entrada) | **Cada compilação/passe** individual ($P_{\text{src}} \rightsquigarrow P_{\text{tgt}}$) |
| **Motor de Prova** | Assistente Interativo (**Rocq**); diagramas de simulação | Solucionador SMT automático (**Z3**); fórmula de refinamento |
| **Cobertura de Laços** | **Ilimitada / Completa** (via invariantes indutivos) | ***Bounded*** (desenrola ciclos até um limite finito $k$) |
| **Velocidade de Evolução** | Baixa (provar nova otimização exige semanas/meses em Rocq) | Altíssima (acompanha o LLVM principal no dia a dia) |
| **Ecossistema / Desempenho** | ISO C99 (CompCert) ou Gallina (CertiCoq); bom desempenho | C, C++, Rust, Swift, Julia, Zig; desempenho máximo `-O2`/`-O3` |
| **TCB Residual** | Semântica formal + núcleo lógico do Rocq + *assembler* | Codificação do Alive2 + Z3 + limite de desenrolamento |

### Guia Prático de Escolha: Quando Usar Cada Um?
* **Use CompCert** quando você escreve código **C crítico certificado** (aviônica DO-178C, ferroviário, dispositivos médicos, energia nuclear), pode restringir o código a ISO C99 limpo e quer eliminar o compilador como fonte de bugs para *qualquer* entrada possível [15].
* **Use CertiCoq** quando você já formalizou algoritmos críticos ou verificadores em **Rocq/Gallina** e precisa gerar binário executável via **C** ou **WebAssembly** sem confiar na extração não verificada do OCaml [15].
* **Use LLVM + Alive2** quando você precisa de **desempenho máximo (`-O2`/`-O3`)**, programação em **C++ / Rust / Swift / Julia**, ou quando você é um desenvolvedor/auditor de compiladores validando passes novos ou caçando *miscompilations* no pipeline do LLVM [15, 16].

---

## 5. Armadilhas na Interpretação de Compiladores Certificados

1. **Achar que o CompCert Prova o Seu Código C:** O CompCert preserva a semântica do código-fonte **desde que o código-fonte não tenha Comportamento Indefinido (UB)** [15]. Se seu programa C tiver um acesso fora de índice ou *signed overflow*, o CompCert tem total licença para gerar código arbitrário. Por isso, o CompCert complementa — e não substitui — ferramentas como **Frama-C/Eva + WP** ou provas prévias em Rocq.
2. **Ignorar FFI, *Inline Assembly* e *Linker*:** A prova do CompCert cobre apenas o código compilado por ele dentro da semântica formalizada; bibliotecas externas em C/assembly ou o *linker* final ainda fazem parte da TCB ou exigem contratos axiomatizados.
3. **Confundir Otimização Certificada com `-O3` do LLVM:** Em código onde cada ciclo de CPU conta (ex.: criptografia vetorizada ou inferência de LLMs), o CompCert não oferece todas as otimizações de ponta do LLVM — tornando **LLVM + Alive2** a combinação pragmática dominante [15].

---

## Laboratório Conceitual (Semana 28 — Parte 2)

1. Construir uma **matriz de decisão arquitetural** justificando qual abordagem adotar (**CompCert**, **CertiCoq** ou **LLVM + Alive2**) para três projetos [15]:
   * *(a)* Firmware embarcado crítico em ISO C99 para controle ferroviário;
   * *(b)* Biblioteca criptográfica de alto desempenho em Rust com vetorização SIMD via LLVM;
   * *(c)* Verificador funcional escrito em Rocq que precisa rodar dentro de um navegador via WebAssembly.
2. Desenhar à mão um diagrama de simulação completo para o passe de eliminação de código morto (`a := 1; b := a + 2; return a` $\rightsquigarrow$ `a := 1; return a`), explicitando o invariante de acoplamento $\mathcal{R}$ e a função decrescente $\mu$ para o passo silencioso (*stuttering*).
3. Comparar a TCB resultante de **CertiCoq + GCC** vs. **CertiCoq + CompCert**, explicando qual elo é eliminado na segunda opção [15].

---

## Referências

* **[15]** Nuno P. Lopes, Juneyoung Lee, Chung-Kil Hur, Zhengyang Liu, John Regehr, *Alive2: Bounded Translation Validation for LLVM* (CompCert, CertiCoq e contraste com *Translation Validation*).
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides*.

---

## Navegação

* **Acima:** [Índice do Estágio 14](./README.md)
* **Próximo:** [02 — Semântica do LLVM IR: UB, `undef`, `poison` e Refinamento](./02-llvm-ir-ub-undef-poison.md)
