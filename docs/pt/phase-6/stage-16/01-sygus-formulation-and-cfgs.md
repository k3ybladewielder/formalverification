# 01 — Formulação SyGuS: Lógica de 2.ª Ordem e Gramáticas (CFG)

[Índice do Estágio 16](./README.md) | [Próximo: 02 — Ciclo Indutivo CEGIS e *Solution Fitting*](./02-cegis-and-solution-fitting.md)

---

No Estágio 15 sintetizamos máquinas de estado reativas que nunca param. Agora mudamos o foco para a **Síntese de Programas**: gerar automaticamente funções matemáticas, invariantes de laços e rotinas rápidas de código (por exemplo, truques de manipulação de bits livres de `if`) a partir de uma especificação declarativa [7, 54, 60]. Formalizado por Rajeev Alur, Armando Solar-Lezama e colaboradores, o paradigma **SyGuS (*Syntax-Guided Synthesis*)** resolve uma limitação fatal da síntese puramente lógica ao exigir duas coisas juntas: o **que** o programa deve fazer (lógica de 2.ª ordem) e **como** ele pode ser escrito (uma gramática CFG) [7, 54, 60]. Este módulo explica cada peça do zero absoluto.

## Conceitos e Terminologia Fundamentais

### 1. Lógica de 1.ª Ordem vs. Lógica de 2.ª Ordem e Teorias
* **Verificação vs. Síntese de Programas:** Na verificação (ex.: SMT no Estágio 3), você já escreveu a função `f(x)` e pergunta ao solver se existe alguma entrada `x` que quebre a regra (*"este programa que eu escrevi satisfaz a spec?"*). Na síntese, você **não escreveu `f`** — você pede ao solver: *"gere o corpo da função `f` para que ela satisfaça a spec em todas as entradas possíveis!"* [7, 60].
* **Lógica de Primeira Ordem ($\exists \vec{x}$ ou $\forall \vec{x}$):** Os quantificadores variam apenas sobre **valores** de dados (números inteiros `x = 5`, vetores de bits `0xFF`). É o mundo padrão das consultas SMT [59].
* **Lógica de Segunda Ordem ($\exists f \, \forall \vec{x}. \; P[f, \vec{x}]$):** O quantificador existencial $\exists f$ procura uma **função inteira desconhecida** $f$ (um código ou fórmula!) tal que a propriedade $P[f, \vec{x}]$ seja verdadeira para **todo** valor possível das entradas $\vec{x}$ [7, 54, 60].
* **Teoria de Fundo ($T$):** O universo matemático onde as operações são avaliadas — por exemplo, `LIA` (*Linear Integer Arithmetic*, inteiros com `+`, `-`, `<=`), `BV` (*Bit-Vectors*, inteiros de máquina de largura fixa como 8, 32 ou 64 bits com operações *bitwise*), `Arrays` ou `Strings` [59, 60].

### 2. Gramáticas Livres de Contexto (CFG), *Overfitting* e SyGuS-IF
* **Gramática Livre de Contexto (CFG $G = (N, \Sigma, R, S)$):** Conjunto de regras sintáticas que define quais "peças de Lego" (variáveis, constantes, operadores como `+`, `bvand`, `ite`) podem ser combinadas para montar o código de $f$ [7, 60]:
  * $N$: símbolos **não-terminais** (categorias como `Start` para expressões inteiras ou `StartBool` para condições booleanas);
  * $\Sigma$: símbolos **terminais** (variáveis de entrada `x`, constantes `0`, operadores `+`, `bvand`);
  * $R$: regras de produção (como `Start -> (+ Start Start)`);
  * $S$: símbolo inicial da gramática.
* **Linguagem Gerada ($L(G)$):** O conjunto de todas as árvores de sintaxe abstrata (programas válidos) que podem ser construídas seguindo as regras de $G$ [7, 60].
* ***Overfitting* (Sobreajuste / Tabela de *Lookup*):** Defeito grave que ocorre quando um sintetizador, guiado apenas por um conjunto finito de exemplos de teste e sem restrição sintática adequada, devolve uma cascata gigante de `if-then-else` memorizando os exemplos um a um — funcionando nos testes, mas falhando feio em entradas novas (ou gerando código ilegível e lento) [7, 60].
* **SyGuS-IF (*SyGuS Input Format*):** Formato padrão em estilo S-expression (extensão `.sy`, irmão do SMT-LIB v2) usado por ferramentas como o **cvc5** através dos comandos `set-logic`, `synth-fun`, `declare-var`, `constraint` e `check-synth` [59, 60].

---

## 1. A Dualidade Semântica $\times$ Sintaxe no SyGuS

Todo problema **SyGuS** é definido por três componentes $\langle T, \psi, G \rangle$ [7, 54, 60]:

1. **O que o código deve fazer (Especificação Semântica $\psi$):**
   $$\exists f \, \forall \vec{x}. \;\; T \models P[f, \vec{x}]$$
2. **Com quais blocos ele pode ser escrito (Restrição Sintática $G$):**
   $$f \in L(G)$$

Juntando os dois, o sintetizador precisa resolver:

$$\text{Encontrar } f \in L(G) \quad \text{tal que} \quad \forall \vec{x}. \;\; T \models P[f, \vec{x}]$$

**Como ler em português:** *"Dentro da teoria matemática $T$ (como inteiros ou vetores de bits), encontre uma função $f$ construída apenas com as peças permitidas pela gramática $G$ tal que, para absolutamente toda entrada possível $\vec{x}$, a propriedade $P[f, \vec{x}]$ seja verdadeira."* [7, 60]

**Exemplo concreto:** *"Encontre uma expressão `f(x)` construída apenas com `x`, `1`, subtração `-` e `&` bit-a-bit ($L(G)$) tal que, para todo inteiro sem sinal de 8 bits `x`, `f(x)` retorne `0` se e somente se `x` for potência de 2 ou zero."* (Resposta esperada: `x & (x - 1)`).

```mermaid
flowchart LR
    Spec["Especificação Semântica: exists f forall x . P(f, x)"] --> Synth["Motor SyGuS (cvc5)"]
    Theory["Teoria de Fundo T (LIA, BV, Strings)"] --> Synth
    CFG["Restrição Sintática: Gramática CFG G -> L(G)"] --> Synth
    Synth -->|"Solução encontrada"| Sol["Função f em L(G) Provadamente Correta"]
    Synth -->|"Nenhuma árvore em L(G) funciona"| Infeas["Resultado: infeasible"]
```

---

## 2. Por Que Sem Gramática CFG o Sintetizador Pode Falhar ou Fazer *Overfitting*?

Um iniciante costuma perguntar: *"Se eu já escrevi o contrato matemático $P[f, \vec{x}]$ perfeito, por que preciso dar também uma gramática $G$? Não bastaria deixar o solver gerar qualquer expressão da linguagem?"*

Vamos ver **passo a passo** o que acontece sem uma CFG restritiva, usando o exemplo de sintetizar uma rotina *branchless* (sem desvios `if`) para calcular `abs(x)` (valor absoluto) ou `max2(x, y)` em inteiros de 8 bits:

1. **Cenário 1 — Sem restrição de operadores (gramática irrestrita com `ite` e constantes):**
   Suponha que o sintetizador trabalhe em ciclos iterativos testando candidatos contra exemplos finitos (como veremos no CEGIS do Módulo 02), começando pelos exemplos $E = \{(2, 5), (7, 1), (-3, 4)\}$ para `max2(x, y)`.
   * Se `ite` e constantes arbitrárias estiverem livres sem limite estrutural, um aprendiz ingénuo pode gerar uma **tabela de lookup gigante**:
     ```lisp
     (ite (and (= x 2) (= y 5)) 5
       (ite (and (= x 7) (= y 1)) 7
         (ite (and (= x -3) (= y 4)) 4 0)))
     ```
   * Essa expressão passa 100% nos exemplos atuais, mas sofre de ***overfitting* puro**: para qualquer outra entrada `(10, 20)` ela erra! E pior: se o domínio tiver 256 valores (`BitVec 8`), há $256 \times 256 = 65.536$ pares — a árvore de `ite` explode antes de capturar a regra geral!
2. **Cenário 2 — Requisitos de hardware/segurança (código *branchless* / *constant-time*):**
   Em criptografia ou sistemas embarcados sem unidade de multiplicação, você **proíbe** `ite` (para evitar ataques de canal lateral por tempo de desvio) ou proíbe multiplicação `*`.
   * Se a gramática permitir `ite`, o solver devolve `(ite (bvslt x #x00) (bvneg x) x)`, que **viola** o requisito de tempo constante!
   * Ao remover `ite` da gramática $G$ e deixar apenas deslocamento aritmético `bvashr`, `bvxor` e `bvsub`, você **força** o sintetizador a descobrir a identidade algébrica sem desvios: `(x ^ mask) - mask` onde `mask = x >> 31`!

Em resumo, a gramática CFG $G$ cumpre três papéis vitais: (1) **expressar restrições reais de arquitetura** (instruções permitidas), (2) **podar o espaço de busca** e (3) **forçar generalização algébrica** em vez de tabelas decoradas [7, 60].

### Derivação Passo a Passo na Gramática CFG

Para visualizar como uma gramática $G = (N, \Sigma, R, S)$ gera exatamente o conjunto $L(G)$, acompanhe a derivação da expressão `(+ x (ite (<= x y) 0 1))` ou `(bvand x (bvneg x))`:
1. Começamos no símbolo inicial **`Start`**.
2. Aplicamos a regra `Start -> (bvand Start Start)` $\implies$ **`(bvand Start Start)`**.
3. No primeiro `Start`, aplicamos a regra terminal `Start -> x` $\implies$ **`(bvand x Start)`**.
4. No segundo `Start`, aplicamos `Start -> (bvneg Start)` e depois `Start -> x` $\implies$ **`(bvand x (bvneg x))`**!

Como a gramática não contém `ite` nem `bvmul`, é **sintaticamente impossível** o sintetizador trapacear gerando uma tabela de lookup ou usando multiplicação!

---

## 3. Anatomia Completa do Padrão SyGuS-IF (`.sy`)

Os arquivos `.sy` do padrão **SyGuS-IF** usam a mesma sintaxe de parênteses (*S-expressions*) do SMT-LIB v2 [59, 60]:

* `(set-logic <TEORIA>)`: escolhe a teoria de fundo (`LIA`, `BV`, `SLIA`, etc.).
* `(synth-fun <nome> (<parâmetros>) <tipo_retorno> (<não-terminais>) (<produções CFG>))`: declara a função incógnita $f$ e descreve exatamente a gramática $G$.
* `(declare-var <x> <tipo>)`: declara as variáveis universalmente quantificadas ($\forall \vec{x}$).
* `(constraint <fórmula>)`: impõe uma condição booleana $P[f, \vec{x}]$ que deve valer para **todas** as combinações de valores das variáveis declaradas.
* `(check-synth)`: inicia a síntese. Se houver sucesso, imprime `(define-fun ...)`; se nenhuma árvore de $L(G)$ satisfizer as restrições, imprime `infeasible`.

### Exemplo 1 Comentado: `max2.sy` em Aritmética Linear (`LIA`)

```lisp
; 1. Define a teoria de fundo: Aritmética Linear Inteira (sem multiplicação entre variáveis)
(set-logic LIA)

; 2. Declara a função desconhecida max2(x, y) -> Int e sua gramática CFG G
(synth-fun max2 ((x Int) (y Int)) Int
  ; Lista de símbolos não-terminais N e seus tipos:
  ((Start Int) (StartBool Bool))
  ; Regras de produção R para cada não-terminal:
  ((Start Int (x y 0 1
               (+ Start Start)
               (- Start Start)
               (ite StartBool Start Start)))
   (StartBool Bool ((and StartBool StartBool)
                    (or StartBool StartBool)
                    (not StartBool)
                    (<= Start Start)
                    (= Start Start)
                    (>= Start Start)))))

; 3. Declara as variáveis quantificadas universalmente (para todo x, y inteiros)
(declare-var x Int)
(declare-var y Int)

; 4. Especificação semântica P[max2, x, y]:
;    (a) max2(x, y) é maior ou igual a x
(constraint (>= (max2 x y) x))
;    (b) max2(x, y) é maior ou igual a y
(constraint (>= (max2 x y) y))
;    (c) max2(x, y) deve ser igual a um dos dois argumentos (evita retornar x + y + 100!)
(constraint (or (= (max2 x y) x) (= (max2 x y) y)))

; 5. Dispara o sintetizador
(check-synth)
```

Observe a terceira restrição: sem `(constraint (or (= (max2 x y) x) (= (max2 x y) y)))`, uma função absurda como `(+ (ite (<= x 0) 0 x) (ite (<= y 0) 0 y))` ou `(+ (+ x y) 1)` poderia satisfazer `>= x` e `>= y` para inteiros positivos, mas não seria o máximo! Ao executar `cvc5 --lang=sygus2 max2.sy`, o motor devolve `(define-fun max2 ((x Int) (y Int)) Int (ite (<= x y) y x))` [59].

### Exemplo 2 Comentado: Truque *Branchless* em Vetores de Bits (`isolate_lsb.sy` em `BV`)

Um uso clássico de SyGuS é a **superotimização / *bit-twiddling***: dado um byte `x` de 8 bits (`(_ BitVec 8)`), queremos **isolar apenas o bit `1` menos significativo** (mais à direita) de `x` (retornando `#x00` se `x == #x00`). Por exemplo, para `x = 0b01011000`, o resultado deve ser `0b00001000` — **sem usar nenhum `ite` ou laço**!

```lisp
(set-logic BV)

; Função auxiliar determinística usada apenas na especificação para checar
; se v tem no máximo 1 bit ligado: v & (v - 1) == 0
(define-fun is-power-of-two-or-zero ((v (_ BitVec 8))) Bool
  (= (bvand v (bvsub v #x01)) #x00))

; Gramática estritamente sem desvios (sem ite!) para garantir código branchless
(synth-fun isolate-lsb ((x (_ BitVec 8))) (_ BitVec 8)
  ((Start (_ BitVec 8)))
  ((Start (_ BitVec 8) (x #x00 #x01
                        (bvnot Start)
                        (bvneg Start)
                        (bvand Start Start)
                        (bvor Start Start)
                        (bvxor Start Start)
                        (bvadd Start Start)
                        (bvsub Start Start)))))

(declare-var x (_ BitVec 8))

; 1. Zero entra -> zero sai; não-zero entra -> resultado não pode ser zero
(constraint (= (= x #x00) (= (isolate-lsb x) #x00)))
; 2. O bit ligado na resposta deve estar originalmente ligado em x
(constraint (= (bvand (isolate-lsb x) x) (isolate-lsb x)))
; 3. A resposta tem no máximo 1 bit ligado
(constraint (is-power-of-two-or-zero (isolate-lsb x)))
; 4. Nenhum bit de x mais à direita (menor peso) ficou abaixo do bit isolado
(constraint (= (bvand (bvsub (isolate-lsb x) #x01) x) #x00))

(check-synth)
```

Ao rodar `cvc5 --lang=sygus2 isolate_lsb.sy`, o sintetizador descobre automaticamente o clássico idioma de complemento de dois: `(bvand x (bvneg x))` (em C: `x & (-x)`), provado válido para todos os $2^8 = 256$ vetores possíveis! [59, 60]

---

## 4. Síntese de Invariantes de Laço (`synth-inv`)

Além de funções, o padrão **SyGuS-IF** conecta-se diretamente à **Lógica de Hoare** (Estágio 5) por meio da síntese automática de invariantes de ciclo (`synth-inv` + `inv-constraint`) [59, 60]:
* Você fornece três predicados: pré-condição `pre(x)`, relação de transição do corpo do laço `trans(x, x')` e pós-condição `post(x)`.
* O sintetizador busca um invariante $I(x)$ que satisfaça as três obrigações de Hoare de uma vez: (1) `pre(x) => I(x)`, (2) `I(x) /\ trans(x, x') => I(x')` e (3) `I(x) => post(x)` — automatizando a parte mais difícil da verificação dedutiva!

Considere provar que um contador decrescente iniciado em $x = 10$ nunca fica negativo ao sair de um laço `while (x > 0) { x--; }`:

```lisp
(set-logic LIA)
(synth-inv inv-loop ((x Int)))

(define-fun pre-f ((x Int)) Bool (= x 10))
(define-fun trans-f ((x Int) (x! Int)) Bool (and (> x 0) (= x! (- x 1))))
(define-fun post-f ((x Int)) Bool (not (and (<= x 0) (< x 0)))) ; isto é, se saiu, x == 0 (>= 0)

(inv-constraint inv-loop pre-f trans-f post-f)
(check-synth)
```

O motor verifica automaticamente as 3 condições sobre o candidato $I(x) \equiv (x \ge 0)$:
1. **Inicialização:** $x = 10 \implies 10 \ge 0$ (verdadeiro!);
2. **Preservação:** $x \ge 0 \land x > 0 \land x' = x - 1 \implies x' \ge 0$ (verdadeiro!);
3. **Utilidade na Saída:** $x \ge 0 \land x \le 0 \implies x = 0$ (verdadeiro!).

---

### Exercício Prático (Semana 31)
1. Modifique `isolate_lsb.sy` para sintetizar a operação irmã **`clear_lsb(x)`** ("zerar o bit `1` menos significativo de `x`", cuja resposta esperada é `x & (x - 1)`), testando-a no `cvc5 --lang=sygus2`.
2. Remova `ite` de `max2.sy` em `LIA` mantendo apenas `+`, `-`, `x`, `y`, `0`, `1` e execute `cvc5 --lang=sygus2 max2.sy`: observe o sintetizador retornar **`infeasible`** porque `max2` não é representável por uma única função linear afim sem `ite`!

---

## Referências

* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[54]** *Program Synthesis (Oregon Programming Languages Summer School Notes)* — [PDF](https://www.cs.uoregon.edu/research/summerschool/summer23/_lectures/Program_Synthesis_notes.pdf)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)
* **[60]** *Search-based Program Synthesis* (Alur et al., CACM 2018) — [PDF](https://www.cis.upenn.edu/~alur/CACM18.pdf)

---

## Navegação

* **Subir:** [Estágio 16: Síntese de Programas e Capstone](./README.md)
* **Próximo:** [02 — Ciclo Indutivo CEGIS e *Solution Fitting*](./02-cegis-and-solution-fitting.md)
