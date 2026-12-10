# 02 — Semântica do LLVM IR: UB, `undef`, `poison` e Refinamento

[Índice do Estágio 14](./README.md) | [Anterior: 01 — Compilação Certificada: Arquitetura do CompCert e CertiCoq](./01-certified-compilers-compcert-certicoq.md) | [Próximo: 03 — Alive2: *Bounded Translation Validation* na Prática](./03-alive2-bounded-translation-validation.md)

---

Se perguntarmos a um compilador moderno como o LLVM onde nascem seus bugs mais difíceis de achar (*miscompilations*), a resposta raramente está em uma conta aritmética errada. A maioria nasce da interação sutil entre três mecanismos da **LLVM IR**: **Comportamento Indefinido imediato (UB)**, valores não-determinísticos (**`undef`**) e valores de erro diferido (**`poison`**) [15, 16, 52].

Uma reescrita algébrica que parece óbvia no papel — como trocar `select c, a, false` por `and c, a`, ou trocar `2 * x` por `x + x` — pode ser **matematicamente inválida** se quebrar as regras exatas de propagação de `undef` e `poison` [15, 16]. Este módulo explica do zero a **LLVM IR em formato SSA** e constrói, linha por linha, a semântica completa que o **Alive2** utiliza para capturar esses bugs [15, 16, 52].

---

## Conceitos e Terminologia

### 1. Fundamentos de LLVM IR e SSA
* **LLVM IR (*Intermediate Representation*):** Linguagem intermediária tipada usada pelo ecossistema LLVM (Clang para C/C++, `rustc` para Rust, Swift, Zig). Ela fica no meio do caminho entre linguagens de alto nível e código assembly de máquina, parecendo um "assembly portátil com infinitos registradores virtuais".
* **Formato SSA (*Static Single Assignment*):** Propriedade estrutural da LLVM IR em que **cada registrador virtual (`%x`, `%r`, `%tmp`) recebe um valor em exatamente uma única instrução no texto do programa**. Nunca escrevemos `%x = %x + 1`; escrevemos `%x1 = add i32 %x0, 1`. Quando dois caminhos de um `if/else` convergem, uma instrução especial chamada **`phi`** escolhe qual registrador usar conforme o bloco de origem.
* **Tipos Inteiros (`i1`, `i32`, `i64`):** `i1` representa um booleano de 1 bit (`true`/`1` ou `false`/`0`); `i32` representa uma palavra de 32 bits em complemento a 2 (sem distinção de tipo entre com sinal e sem sinal — quem define o sinal é a instrução, ex.: `sdiv` com sinal vs. `udiv` sem sinal).

### 2. Os Três Níveis de Indefinição no LLVM IR + `freeze`
* **UB Imediato (*Immediate Undefined Behavior*):** Ação cuja própria execução anula qualquer obrigação sobre o comportamento do programa inteiro (ex.: divisão por zero `sdiv i32 %x, 0`, leitura/escrita em ponteiro nulo ou inválido, ou desvio condicional `br i1 poison, ...`) [15, 16]. Se $P_{\text{src}}$ atinge UB imediato, qualquer $P_{\text{tgt}}$ é válido [15, 16].
* **`undef` (Valor Não-Determinístico Independente):** Modela um conjunto arbitrário de bits do tipo (por exemplo, o conteúdo desconhecido de uma variável local na pilha ainda não inicializada). **Armadilha crucial:** um mesmo registrador ou constante `undef` **pode devolver um número diferente em cada leitura independente**! [15, 16]
* **`poison` (Valor de Erro Diferido):** Valor especial criado quando uma instrução viola uma flag de otimização (como `nsw`, `nuw`, `exact` ou deslocamento $\ge$ largura de bits) **sem disparar UB imediato** [15, 16]. Em vez de travar o programa na hora, o `poison` fica quieto no registrador virtual e **viaja** através de contas aritméticas/lógicas até chegar a uma operação observável (como `br`, divisão ou acesso à memória), momento em que explode em **UB imediato** [15, 16].
* **`freeze %x` (Congelamento de Valor):** Instrução introduzida especificamente no LLVM para domar `undef` e `poison`. Se `%x` for um inteiro normal `5`, `freeze %x` devolve `5`; se `%x` for `poison` ou `undef`, `freeze %x` escolhe **um único valor concreto arbitrário** (ex.: `42`) e **trava** esse valor para todas as leituras futuras daquele registrador, eliminando o `poison` e impedindo leituras inconsistentes [15, 16].
* **Flags `nsw`, `nuw`, `exact`:**
  * `nsw` (*No Signed Wrap*): promete que a operação não teve *overflow* com sinal; se tiver, o resultado vira **`poison`**.
  * `nuw` (*No Unsigned Wrap*): promete ausência de *overflow* sem sinal; se tiver, vira **`poison`**.
  * `exact`: em divisões (`sdiv exact`) ou deslocamentos à direita (`lshr exact`), promete resto zero / apenas bits zero descartados; se violado, vira **`poison`**.

---

## 1. Passo a Passo: UB Imediato vs. `undef` vs. `poison` vs. `freeze`

Para nunca mais confundir esses quatro conceitos, analise os exemplos comentados linha a linha abaixo.

### Exemplo 1: Por que `poison` NÃO causa UB imediato (O Caso da Especulação / LICM)
Suponha este código C dentro de um laço ou condicional:

```c
int exemplo_licm(int cond, int x) {
    int y = 0;
    if (cond) {
        y = x + 1; // em C, signed overflow aqui seria UB se cond != 0
    }
    return cond ? y : 0;
}
```

Abaixo, vemos o LLVM IR **após** o compilador otimizar usando **movimentação especulativa de código (*LICM / Hoisting*)**, puxando a soma `add nsw` para *antes* do desvio `br` [16]:

```llvm
define i32 @exemplo_spec(i1 %cond, i32 %x) {
entry:
  %inc = add nsw i32 %x, 1               ; Linha 1: executa SEMPRE! Se x = INT_MAX, %inc = poison (NAO UB!)
  br i1 %cond, label %then, label %else  ; Linha 2: testa %cond (NAO depende de %inc)
then:
  ret i32 %inc                           ; Linha 3: se %cond = true, usa %inc (aqui x nao podia ser INT_MAX no fonte)
else:
  ret i32 0                              ; Linha 4: se %cond = false, %inc e DESCARTADO! Sem UB!
}
```

Rastreando duas entradas possíveis passo a passo:
* **Entrada 1 (`%cond = true`, `%x = 10`):** Linha 1 calcula `%inc = 11`; Linha 2 desvia para `%then`; Linha 3 retorna `11`. Tudo bem definido.
* **Entrada 2 (`%cond = false`, `%x = INT_MAX`):** No código C original, `if (cond)` era falso, então `x + 1` nunca executava (**zero UB!**). Na versão otimizada em LLVM IR, a Linha 1 *executa antes do `if`* e calcula `INT_MAX + 1` com `nsw`. Se `add nsw` disparasse **UB imediato**, a otimização teria inventado UB onde não havia! Como `add nsw` produz apenas **`poison`** (um erro diferido silencioso dentro de `%inc`), a Linha 2 desvia para `%else`, a Linha 4 retorna `0` e o `poison` morre sem nunca tocar em `br`, `sdiv`, `store` ou `ret` [15, 16]!

### Exemplo 2: O Perigo das Múltiplas Leituras de `undef` (`2 * x` vs. `x + x` e `x ^ x` vs. `0`)
Veja estas funções em LLVM IR [15, 16]:

```llvm
; P_src: multiplica %x por 2
define i32 @mul2(i32 %x) {
  %r = mul i32 %x, 2               ; Le %x UMA unica vez e multiplica por 2 -> resultado SEMPRE PAR!
  ret i32 %r
}

; P_tgt: tenta "otimizar" trocando multiplicacao por soma
define i32 @add_self(i32 %x) {
  %r = add i32 %x, %x              ; Le %x DUAS vezes!
  ret i32 %r
}
```

Para qualquer inteiro comum (`%x = 5`), ambas retornam `10`. Agora passe **`%x = undef`**:
* Em `@mul2(undef)`: `undef` é lido uma única vez (digamos `3`), logo `3 * 2 = 6`. **Todo resultado possível é par!**
* Em `@add_self(undef)`: como cada uso de `undef` é independente, a primeira leitura de `%x` pode devolver `1` e a segunda leitura pode devolver `2`! Resultado: `1 + 2 = 3` (**ímpar!**).
* Como `@add_self(undef)` pode retornar `3` e `@mul2(undef)` nunca pode retornar `3`, **`@add_self` NÃO refina `@mul2`**! (Já a transformação oposta, `add %x, %x` $\rightsquigarrow$ `mul %x, 2`, **é válida**, pois $\{\text{pares}\} \subseteq \mathbb{Z}_{2^{32}}$!)
* **O mesmo vale para `xor i32 %x, %x` $\rightsquigarrow$ `0` vs. o inverso:** Se `@src` retorna `0` e `@tgt` calcula `xor i32 %x, %x`, quando `%x = undef` a primeira leitura pode dar `0x00000001` e a segunda `0x00000002`, retornando `3` em vez de `0`!
* **Como corrigir com `freeze`?** Se escrevermos `%xf = freeze i32 %x; %r = add i32 %xf, %xf`, o `freeze` fixa um único valor concreto para `%xf` antes das duas leituras, garantindo resultado sempre par (e `xor %xf, %xf` sempre `0`)!

### Exemplo 3: Quando `poison` Viaja até Virar UB vs. `select` (e Como `freeze` Salva)
Compare duas instruções em LLVM IR sobre o booleano `i1`:

```llvm
; P_src: usa select (nao propaga poison do ramo nao escolhido)
define i1 @usa_select(i1 %c, i1 %a) {
  %r = select i1 %c, i1 %a, i1 false  ; Linha 1: se %c = false e %a = poison, retorna false (limpo!)
  ret i1 %r                           ; Linha 2: retorna false
}

; P_tgt_bug: tenta simplificar para AND bit a bit
define i1 @usa_and(i1 %c, i1 %a) {
  %r = and i1 %c, %a                  ; Linha 1: se %c = false e %a = poison, retorna POISON!
  ret i1 %r                           ; Linha 2: retorna poison (mais venenoso que a fonte!)
}

; P_tgt_ok: congela %a antes do AND
define i1 @usa_and_freeze(i1 %c, i1 %a) {
  %af = freeze i1 %a                  ; Linha 1: se %a = poison, trava num bit fixo (0 ou 1)
  %r = and i1 %c, %af                 ; Linha 2: and false, (0 ou 1) = false sempre!
  ret i1 %r                           ; Linha 3: retorna false (100% equivalente!)
}
```

Agora imagine que o chamador faz `br i1 %r, label %A, label %B` logo após chamar essa função:
* No `@usa_select(false, poison)`: `%r` vale `false`, logo o programa desvia limpo para `%B`.
* No `@usa_and(false, poison)`: `%r` vale **`poison`**, logo `br i1 poison` dispara **UB imediato** [15, 16]!
* No `@usa_and_freeze(false, poison)`: `freeze` impede que `poison` atravesse o `and`, garantindo retorno `false` e preservando o refinamento $P_{\text{tgt}} \sqsubseteq P_{\text{src}}$!

### Exemplo 4: Diferença Final Entre `undef` e `poison` na Prática
Suponha que queremos otimizar `select i1 %c, i32 %x, i32 undef` $\rightsquigarrow$ `%x` (isto é, *"se no ramo `false` o valor era indefinido, posso simplesmente retornar `%x` sempre?"*):
* Se `%x` for `5` e `%c = false`, `undef` podia escolher `5` mesmo — então parece certo!
* E se `%x = poison` e `%c = false`? Aí `select false, poison, undef` retorna **`undef`**, enquanto retornar `%x` direto devolve **`poison`**! Como `poison` é *mais indefinido* que `undef`, **`poison` NÃO refina `undef`**! Esse bug sutil explica por que a comunidade LLVM passou anos migrando `undef` para `poison` + `freeze` [15, 16].

---

## 2. Fluxo de Propagação de `poison` e Tabela Completa de Refinamento

```mermaid
flowchart TD
    Op["Violacao de Flag (ex: add nsw INT_MAX, 1)"] -->|"Gera"| Poison["Valor poison"]
    Poison -->|"Aritmetica / Bitwise / icmp (add, and, xor)"| Prop["Propaga poison na saida"]
    Poison -->|"Instrucao select cond, a, b"| Sel{"Onde esta o poison?"}
    Sel -->|"cond = poison"| Prop
    Sel -->|"cond = true, b = poison"| Clean["Retorna a (NAO propaga poison de b!)"]
    Poison -->|"Instrucao freeze %x"| Frozen["Congela em bit concreto arbitrario (sem poison)"]
    Poison -->|"Ponto Observavel (br, sdiv por 0/poison, store/load ponteiro poison)"| UB["Dispara UB Imediato"]
```

A tabela abaixo resume as regras de refinamento de valores e instruções no modelo formal do Alive2 [15, 16, 52]:

| Valor / Caso em $P_{\text{src}}$ | O que é válido em $P_{\text{tgt}}$ ($P_{\text{tgt}} \sqsubseteq P_{\text{src}}$)? | Por quê? |
| :--- | :--- | :--- |
| $v_{\text{src}} = \text{UB imediato}$ | **Qualquer coisa** (valor concreto, `undef`, `poison` ou UB) | UB na fonte dá licença total ao compilador |
| $v_{\text{src}} = \text{poison}$ | **Qualquer coisa sem UB novo** (qualquer inteiro, `undef` ou `poison`) | `poison` é o elemento máximo de indefinição de valor |
| $v_{\text{src}} = \text{undef}$ | Qualquer inteiro concreto (ex.: `0`, `42`) ou `undef` (**NÃO** `poison`!) | `poison` é *mais indefinido* que `undef`, logo não refina `undef` |
| $v_{\text{src}} = 7$ (concreto) | **Exatamente `7`** (e sem UB novo) | Valores definidos exigem igualdade exata |
| `add nsw` $\rightsquigarrow$ `add` | **Válido!** | Remove uma possibilidade de `poison`, tornando o alvo mais definido |
| `add` $\rightsquigarrow$ `add nsw` | **Inválido!** (sem provar ausência de *overflow*) | Introduz `poison` onde antes havia soma modular definida |
| `select c, a, false` $\rightsquigarrow$ `and c, a` | **Inválido!** | Quando `c = false` e `a = poison`, `select` dá `false` mas `and` dá `poison` |
| `select c, a, false` $\rightsquigarrow$ `and c, (freeze a)` | **Válido!** | `freeze` impede o vazamento de `poison` |

---

## 3. A Fórmula de Refinamento em Z3 no Alive2

No motor SMT do Alive2 [15, 52], todo valor inteiro de $w$ bits é codificado como um par `(val, np)`:
* `val`: um vetor de bits `BitVec(w)` (ex.: 32 bits);
* `np`: um booleano (*not poison*) que vale `true` se o valor for definido e `false` se o valor for `poison`.

Além disso, cada função acumula uma condição booleana `src_ub` e `tgt_ub` indicando se o fluxo atingiu alguma instrução de **UB imediato**. O Alive2 pergunta ao Z3 se a seguinte condição é válida para **toda** entrada $\vec{x}$, memória inicial $M$ e escolhas não-determinísticas [15, 52]:

$$\neg \text{src\_ub} \implies \Big( \neg \text{tgt\_ub} \;\land\; \text{mem\_eq}(M_{\text{src}}, M_{\text{tgt}}) \;\land\; \big(\text{src\_np} \implies (\text{tgt\_np} \land \text{src\_val} = \text{tgt\_val})\big) \Big)$$

> **Como ler em português:** "Se a função fonte **não** disparou UB imediato ($\neg \text{src\_ub}$), então: (1) a função alvo **também não** pode disparar UB imediato ($\neg \text{tgt\_ub}$), **E** (2) a memória final observável das duas deve coincidir, **E** (3) se a saída da fonte **não** era `poison` ($\text{src\_np}$), então a saída do alvo também **não** pode ser `poison` ($\text{tgt\_np}$) e os dois valores em bits têm de ser iguais ($\text{src\_val} = \text{tgt\_val}$)."
> * **Exemplo concreto:** No caso `@usa_select` vs. `@usa_and` com `%c = false, %a = poison`: $\text{src\_ub} = \text{false}$, $\text{src\_np} = \text{true}$ (pois `select` retornou `false`), mas $\text{tgt\_np} = \text{false}$ (pois `and` retornou `poison`)! A implicação falha, e o Z3 denuncia a *miscompilation*!

### Protótipo em Python + Z3 da Codificação `(val, np)` do Alive2
Para tornar essa fórmula palpável, o pequeno script abaixo implementa valores `(val, np)` de 1 bit no Z3 e reproduz exatamente a detecção do bug `select` $\rightsquigarrow$ `and` e sua correção com `freeze`:

```python
from z3 import Bool, And, Or, Not, Implies, If, Solver, unsat, sat

def verify_select_to_and(use_freeze=False):
    # Entrada %c e %a como pares (val, np) de 1 bit + bit livre para freeze
    c_val, c_np = Bool("c_val"), Bool("c_np")
    a_val, a_np = Bool("a_val"), Bool("a_np")
    freeze_choice = Bool("freeze_choice")

    # P_src: select i1 %c, i1 %a, false
    # Se %c for poison (not c_np), resultado e poison; se c_val=True, copia a; senao, (False, True)
    src_np = And(c_np, If(c_val, a_np, True))
    src_val = If(c_val, a_val, False)

    # P_tgt: and i1 %c, (%a ou freeze(%a))
    if use_freeze:
        eff_a_val = If(a_np, a_val, freeze_choice)
        eff_a_np = True
    else:
        eff_a_val, eff_a_np = a_val, a_np

    # No LLVM IR, 'and' propaga poison de qualquer operando!
    tgt_np = And(c_np, eff_a_np)
    tgt_val = And(c_val, eff_a_val)

    # Refinamento: se src nao e poison, tgt nao pode ser poison e valores devem bater
    ref_ok = Implies(src_np, And(tgt_np, src_val == tgt_val))

    s = Solver()
    s.add(Not(ref_ok))
    res = s.check()
    print(f"use_freeze={use_freeze}:", "UNSAT (Valido!)" if res == unsat else f"SAT (Bug!): {s.model()}")

if __name__ == "__main__":
    verify_select_to_and(use_freeze=False)
    verify_select_to_and(use_freeze=True)
```

---

## 4. Armadilhas Comuns na Leitura de LLVM IR

1. **Achar que `add` sem flags tem UB de *overflow*:** Diferente de C, em LLVM IR `add i32 %a, %b` **sem** `nsw`/`nuw` é sempre aritmética modular (faz *wrap* silencioso em $2^{32}$ sem gerar `poison` nem UB). Só `nsw`/`nuw` criam `poison`; já `sdiv` sem flags já dispara **UB imediato** quando o divisor é `0` ou no caso `INT_MIN / -1` [15, 16].
2. **Esquecer que `ret poison` Não Dispara UB Sozinho, Mas Falha Refinamento:** Retornar `poison` não é UB imediato dentro da função, mas se a função fonte retornou `0` (`src_np = true`) e o alvo retornou `poison` (`tgt_np = false`), o alvo é rejeitado por ser *more poisonous than source*.
3. **Confundir `undef` Passado em Argumento vs. `freeze`:** Usar a mesma variável `%x` duas vezes em `xor i32 %x, %x` não garante `0` se `%x` puder ser `undef`! No LLVM moderno, o `undef` vem sendo gradualmente substituído por `poison` + `freeze` exatamente para eliminar essa fonte histórica de bugs [15, 16].

---

## Laboratório (Semana 27 — Parte 1)

1. Escrever dois pequenos ficheiros `.ll` em LLVM IR contendo:
   * Par A: `select i1 %c, i1 %a, i1 false` $\rightsquigarrow$ `and i1 %c, %a` (inválido por vazamento de `poison`) [15, 16];
   * Par B: `select i1 %c, i1 %a, i1 false` $\rightsquigarrow$ `%af = freeze i1 %a; and i1 %c, %af` (válido!).
2. Traçar à mão na fórmula $\neg \text{src\_ub} \implies (\dots)$ qual atribuição de `(%c, %a)` torna `src_np = true` e `tgt_np = false` no Par A, e por que o `freeze` garante `tgt_np = true` no Par B [15, 52].

---

## Referências

* **[15]** Nuno P. Lopes et al., *Alive2: Bounded Translation Validation for LLVM*.
* **[16]** Nuno P. Lopes & John Regehr, *Alive2 — LLVM Dev Meeting Slides* (`undef`, `poison`, UB, `freeze` e refinamento).
* **[52]** Nuno P. Lopes et al., *Alive2: Bounded translation validation for LLVM* (Publicação Universidade de Lisboa).

---

## Navegação

* **Acima:** [Índice do Estágio 14](./README.md)
* **Anterior:** [01 — Compilação Certificada: Arquitetura do CompCert e CertiCoq](./01-certified-compilers-compcert-certicoq.md)
* **Próximo:** [03 — Alive2: *Bounded Translation Validation* na Prática](./03-alive2-bounded-translation-validation.md)
