# 03 — cvc5 (SyGuS-IF), Rosette e Impacto da Formulação (`#10578`)

[Índice do Estágio 16](./README.md) | [Anterior: 02 — Ciclo Indutivo CEGIS e *Solution Fitting*](./02-cegis-and-solution-fitting.md) | [Próximo: 04 — Projeto Integrador Final (*Capstone*)](./04-capstone-multi-paradigm-verification.md)

---

Nos módulos 01 e 02 aprendemos a teoria do SyGuS e do ciclo CEGIS. Agora colocamos a mão na massa com as duas principais ferramentas práticas do ecossistema: o motor SyGuS do solucionador SMT **cvc5** (usando arquivos `.sy` com `--lang=sygus2`) [59, 60] e a linguagem de programação auxiliada por solver **Rosette** (`#lang rosette`, embutida em Racket) [7, 61]. Além de apresentar exemplos executáveis comentados em ambas, explicamos do zero um resultado empírico famoso documentado na discussão **`#10578`** do repositório do **cvc5**: por que a mesma tarefa de **rotação de 1 bit** levou **~2 segundos no Rosette** contra **1,5 horas no SyGuS direto**, mesmo usando o **mesmo `cvc5`** como solucionador por baixo dos panos [62]!

## Conceitos e Terminologia Fundamentais

### 1. *Solver-Aided Programming*, *Sketching* e Execução Simbólica
* **cvc5 (`--lang=sygus2`):** Solucionador SMT de código aberto referência na competição SyGuS. Lê diretamente arquivos `.sy` em formato **SyGuS-IF**, executando CEGIS enumerativo, unificação e *solution fitting* [5, 59].
* ***Sketching* (Armando Solar-Lezama):** Paradigma de síntese em que o programador **não** pede ao solver para inventar o algoritmo do zero a partir de uma gramática aberta; em vez disso, o programador escreve o **esqueleto (*sketch*)** da estrutura conhecida do programa e deixa apenas pequenas lacunas — chamadas de **"buracos"** (`??`, `choose`, constantes simbólicas) — junto de asserções (`assert`) [7, 61].
* **Rosette (`#lang rosette`):** Linguagem de programação *solver-aided* embutida em **Racket** (desenvolvida por Emina Torlak et al.) que oferece primitivas nativas para verificação (`verify`), síntese (`synthesize`) e *sketching* (`choose`, `define-symbolic`), compilando o programa para consultas SMT enviadas ao **Z3** ou ao **cvc5** [7, 61].
* **Execução Simbólica Parcial (*Symbolic Evaluation*):** Técnica usada pelo Rosette para executar o código do esqueleto passo a passo com valores simbólicos *antes* de chamar o solver: toda parte fixa do programa (laços com limites conhecidos, estruturas de dados, conexões entre funções) é simplificada algebricamente pelo próprio Racket, gerando uma fórmula SMT enxuta contendo apenas os bits de decisão dos buracos [7, 61, 62].

---

## 1. Exemplos Executáveis no `cvc5` (`--lang=sygus2`)

Para executar problemas SyGuS-IF no **cvc5** moderno, passamos explicitamente a flag `--lang=sygus2`:

```bash
# Sintaxe recomendada para arquivos SyGuS-IF v2 no cvc5
cvc5 --lang=sygus2 problema.sy

# Opcional: testar modo de unificação ou CEGIS enumerativo rápido
cvc5 --lang=sygus2 --sygus-si=all problema.sy
```

### Exemplo A: Função por Partes em Aritmética Linear (`max3.sy`)

```lisp
(set-logic LIA)

; Síntese de max3(x, y, z) usando comparações e ite
(synth-fun max3 ((x Int) (y Int) (z Int)) Int
  ((Start Int) (StartBool Bool))
  ((Start Int (x y z 0 1
               (+ Start Start)
               (- Start Start)
               (ite StartBool Start Start)))
   (StartBool Bool ((<= Start Start)
                    (= Start Start)
                    (and StartBool StartBool)
                    (or StartBool StartBool)
                    (not StartBool)))))

(declare-var x Int)
(declare-var y Int)
(declare-var z Int)

(constraint (>= (max3 x y z) x))
(constraint (>= (max3 x y z) y))
(constraint (>= (max3 x y z) z))
(constraint (or (= (max3 x y z) x)
                (or (= (max3 x y z) y)
                    (= (max3 x y z) z))))

(check-synth)
```

Ao executar `cvc5 --lang=sygus2 max3.sy`, o solver imprime rapidamente algo equivalente a `(define-fun max3 ((x Int) (y Int) (z Int)) Int (ite (<= x y) (ite (<= y z) z y) (ite (<= x z) z x)))`.

### Exemplo B: Síntese Automática de Invariante de Laço (`loop_inv.sy`)

Considere o laço imperativo: `x = 0; y = 10; while (x < 10) { x++; y--; } assert(y == 0);`. Em vez de adivinhar o invariante manualmente (Estágio 5), pedimos ao `cvc5` via `synth-inv`:

```lisp
(set-logic LIA)

(synth-inv inv-f ((x Int) (y Int)))

; Pré-condição: x = 0 e y = 10
(define-fun pre-f ((x Int) (y Int)) Bool
  (and (= x 0) (= y 10)))

; Corpo do laço: enquanto x < 10, x' = x + 1 e y' = y - 1
(define-fun trans-f ((x Int) (y Int) (x! Int) (y! Int)) Bool
  (and (< x 10) (= x! (+ x 1)) (= y! (- y 1))))

; Pós-condição: ao sair do laço (x >= 10), y deve ser 0
(define-fun post-f ((x Int) (y Int)) Bool
  (not (and (>= x 10) (not (= y 0)))))

(inv-constraint inv-f pre-f trans-f post-f)
(check-synth)
```

Executando `cvc5 --lang=sygus2 loop_inv.sy`, o motor sintetiza `(define-fun inv-f ((x Int) (y Int)) Bool (= (+ x y) 10))` — descobrindo a relação linear $x + y = 10$ que prova o laço [59]!

---

## 2. Exemplos Executáveis em Rosette (`#lang rosette`)

No **Rosette**, você escreve um programa funcional quase normal em Racket, injeta variáveis simbólicas (`define-symbolic`) e buracos de escolha (`choose`), e chama `(synthesize #:forall ... #:guarantee ...)` [7, 61].

### Exemplo 1: Mínimo Sem Desvios (*Branchless Min*) em Vetores de 32 Bits

```racket
#lang rosette

(require rosette/lib/synthax) ; Habilita choose e print-forms

; Opcional: escolher cvc5 como backend SMT em vez do Z3 padrão
; (require rosette/solver/smt/cvc5)
; (current-solver (cvc5))

; Declara entradas simbólicas de 32 bits (quantificadas universalmente em #:forall)
(define-symbolic x y (bitvector 32))

; Esqueleto (sketch): sabemos que a técnica usa máscara de comparação + XOR,
; mas não lembramos se a comparação é < ou <=, nem a ordem dos operandos no XOR
(define (fast-min-mask a b)
  (define c (choose (bvult a b) (bvule a b) (bvugt a b)))
  (define mask (bvneg (bool->bitvector c (bitvector 32))))
  (define inner (choose (bvxor a b) (bvand a b)))
  (bvxor (choose a b) (bvand inner mask)))

; Síntese: encontre escolhas para os 3 'choose' tais que para TODO x, y de 32 bits
; fast-min-mask(x, y) seja idêntico ao mínimo sem sinal padrão
(define sol
  (synthesize
   #:forall (list x y)
   #:guarantee (assert (bveq (fast-min-mask x y)
                             (if (bvult x y) x y)))))

; Imprime o código Racket concretizado com os buracos preenchidos!
(print-forms sol)
```

Ao executar `racket fast_min.rkt`, o Rosette executa simbolicamente `fast-min-mask`, reduz os 3 `choose` a apenas 4–5 bits booleanos de escolha, envia uma fórmula `QF_BV` minúscula ao solver (Z3 ou cvc5), e imprime em menos de 1 segundo o código concreto sem ramificações!

---

## 3. O Caso `#10578`: Por Que o Rosette Levou ~2s e o SyGuS Direto 1,5h?

Um dos estudos empíricos mais instrutivos de toda a engenharia de síntese formal está registrado na discussão oficial **`#10578`** do repositório do **cvc5** [62]:

* **O Problema Alvo:** Sintetizar uma operação simples de **rotação de 1 bit** (*1-bit rotation*) sobre vetores de bits (por exemplo, rotacionar todos os bits para a esquerda/direita usando deslocamentos e máscaras, ou expressões equivalentes de manipulação de bits) [62].
* **A Comparação Documentada:**
  * Formulado como um *sketch* em **Rosette**, o problema foi resolvido em **~2 segundos** [62].
  * Formulado diretamente em **SyGuS-IF** (`.sy`), o mesmo problema demorou **~1,5 horas** (~5.400 segundos) — **mesmo usando exatamente o mesmo solucionador `cvc5` por baixo em ambos os casos!** [62]

```mermaid
flowchart TD
    Prob["Problema Alvo: Rotação de 1 Bit (Bit-Vectors)"] --> PathA["Via A: SyGuS-IF Direto (.sy)"]
    Prob --> PathB["Via B: Sketching no Rosette (#lang rosette)"]

    PathA --> SearchA["Busca Aberta em Gramática CFG (Milhares de Árvores Redundantes + CEGIS)"]
    SearchA --> TimeA["cvc5 (SyGuS): ~1,5 horas"]

    PathB --> EvalB["Execução Simbólica Parcial no Racket (Fixa Esqueleto e Simplifica Constantes)"]
    EvalB --> QueryB["Fórmula SMT Compacta (Apenas Bits de Seleção dos Buracos)"]
    QueryB --> TimeB["cvc5 (Backend SMT): ~2 segundos"]
```

### Anatomia Técnica da Diferença de ~2.700×

Por que o *mesmo* motor `cvc5` foi **~2.700 vezes mais rápido** quando acionado pelo Rosette? Vamos comparar os dois fluxos usando um *sketch* concreto de rotação de 1 bit à esquerda em 8 bits (`rotl1(x) = (x << 1) | (x >> 7)`):

```racket
#lang rosette
(require rosette/lib/synthax)

(define-symbolic x (bitvector 8))

; Sketch em Rosette: sabemos que uma rotação combina dois deslocamentos com OR/XOR,
; mas não sabemos as direções nem as quantidades de shift (k1, k2)
(define (rotl1-sketch v)
  (define shift1 (choose bvshl bvlshr bvashr))
  (define shift2 (choose bvshl bvlshr bvashr))
  (define k1 (choose (bv 1 8) (bv 2 8) (bv 7 8)))
  (define k2 (choose (bv 1 8) (bv 2 8) (bv 7 8)))
  (bvor (shift1 v k1) (shift2 v k2)))

(define sol
  (synthesize
   #:forall (list x)
   #:guarantee (assert (bveq (rotl1-sketch x)
                             (concat (extract 6 0 x) (extract 7 7 x))))))
(print-forms sol)
```

Compare o que o `cvc5` precisa fazer nos dois cenários:

1. **No SyGuS-IF direto (1,5 horas):**
   * Sem esqueleto fixo, a CFG precisa permitir `bvshl`, `bvlshr`, `bvor`, `bvand`, constantes (`0..7` ou `#x01`), etc., em **qualquer profundidade e ordem**.
   * Quantas árvores de profundidade 4 existem numa CFG com 6 operadores binários e 4 folhas? **Centenas de milhares**, sendo que 99,9% são variações inúteis ou semanticamente idênticas (`(bvor (bvshl x #x00) x)`, `(bvor a b)` vs. `(bvor b a)`).
   * Além disso, em vetores de bits largos (32 ou 64 bits), constantes de deslocamento como `31` ou `63` podem não estar isoladas na folha da gramática, forçando o CEGIS a sintetizá-las somando `1 + 1 + ...` ou testando centenas de candidatos inúteis em dezenas de iterações!
2. **No Rosette (~2 segundos):**
   * **Árvore de busca finita e estruturada:** O *sketch* já fixou a forma `(bvor (shift1 v k1) (shift2 v k2))`! Os únicos graus de liberdade são **4 variáveis de escolha finitas** (`shift1`, `shift2`, `k1`, `k2` $\implies$ apenas $3 \times 3 \times 3 \times 3 = 81$ combinações estruturais!).
   * **Execução simbólica parcial + simplificação antes do SMT:** Antes de chamar o `cvc5`, o Rosette expande a árvore fixa com seletores booleanos $b_1, b_2, \dots$ e simplifica constantes. O `cvc5` recebe uma única consulta SMT limpa e não precisa enumerar gramática nenhuma — o próprio algoritmo **CDCL($T$) + bit-blasting** resolve os 4 seletores instantaneamente [7, 61, 62]!

**Lição de Engenharia:**
* Use **SyGuS-IF direto (`cvc5`)** quando você **não sabe** a estrutura do algoritmo e quer descobrir identidades surpreendentes (ou invariantes `synth-inv`) a partir de uma gramática pequena [59, 60].
* Use ***sketching* no Rosette** quando você **conhece a arquitetura geral** da rotina (ex.: "dois shifts combinados", "um laço com máscara e passo") e quer preencher detalhes sutis, constantes mágicas ou condições de borda em segundos [7, 61, 62].

---

## 4. Roteiro Prático (Semana 31)

1. Instalar **`cvc5`** (verificando `cvc5 --version`) e **Racket + Rosette** (`raco pkg install rosette`) [7, 59, 61].
2. Executar os arquivos `max3.sy`, `loop_inv.sy` e `isolate_lsb.sy` (do Módulo 01) com `cvc5 --lang=sygus2`, medindo o tempo e inspecionando a saída `(define-fun ...)`.
3. Criar o arquivo `rotl1.rkt` em `#lang rosette` (acima) e uma versão equivalente em SyGuS-IF (`rotl1.sy` com CFG aberta de operadores `BV` e constantes `#x00..#x07`), comparando o tempo de execução na prática para reproduzir o efeito documentado em **`#10578`** [62].

---

## Referências

* **[5]** `hohieuai/awesome-formal-verification` — [GitHub](https://github.com/hohieuai/awesome-formal-verification)
* **[7]** *A Procedure for SyGuS Solution Fitting via Matching and Rewrite* — [TU Wien Repositum](https://repositum.tuwien.at/bitstream/20.500.12708/188826/1/Mohamed-2023-A%20Procedure%20for%20SyGuS%20Solution%20Fitting%20via%20Matching%20and%20Rewr...-vor.pdf)
* **[59]** *Syntax-Guided Synthesis in an SMT Solver* (Andrew Reynolds) — [Slides PDF](http://homepage.divms.uiowa.edu/~ajreynol/pres-sygus2023.pdf)
* **[60]** *Search-based Program Synthesis* (Alur et al., CACM 2018) — [PDF](https://www.cis.upenn.edu/~alur/CACM18.pdf)
* **[61]** *Lecture 7: Synthesis with constraints* — MIT CSAIL (Armando Solar-Lezama) — [MIT](https://people.csail.mit.edu/asolar/SynthesisCourse/Lecture7.htm)
* **[62]** *SyGuS vs. Rosette performance #10578* — cvc5 — [GitHub Discussions](https://github.com/cvc5/cvc5/discussions/10578)

---

## Navegação

* **Subir:** [Estágio 16: Síntese de Programas e Capstone](./README.md)
* **Anterior:** [02 — Ciclo Indutivo CEGIS e *Solution Fitting*](./02-cegis-and-solution-fitting.md)
* **Próximo:** [04 — Projeto Integrador Final (*Capstone*): Pipeline Multi-Paradigma](./04-capstone-multi-paradigm-verification.md)
