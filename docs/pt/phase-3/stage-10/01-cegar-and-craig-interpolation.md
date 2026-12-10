# 01 — Ciclo CEGAR, Lazy Abstraction e Interpolação de Craig (CPAchecker)

[Índice do Estágio 10](./README.md) | [Próximo: 02 — Autómatos Temporizados, Matrizes de Zonas (DBM) e UPPAAL](./02-timed-automata-and-uppaal.md)

---

No Estágio 09, o **CBMC** verificou código C desenrolando ciclos até um limite fixo `--unwind N`. Mas imagine agora um servidor ou *driver* de sistema operativo em C que tem um ciclo `while (nondet()) { ... }` cuja quantidade de voltas **não tem limite conhecido**: pode rodar 3 vezes, 1 milhão de vezes ou infinitas vezes! Se você rodar CBMC com `--unwind 10`, ele só prova até 10 voltas; se rodar com `--unwinding-assertions`, o CBMC simplesmente falha dizendo *"o laço pode passar de 10 voltas!"*.

Como verificar um programa em C cujo espaço de estados é **infinito** de forma totalmente automática? A solução revolucionária usada por ferramentas como **SLAM** (Microsoft), **BLAST** e **CPAchecker** (campeão recorrente da competição SV-COMP) chama-se **CEGAR** (*Counterexample-Guided Abstraction Refinement*): começamos com uma versão **booleana minúscula e super-simplificada** do programa e, toda vez que a simplificação gerar um falso alarme, usamos a lógica matemática (**Interpolação de Craig**) para aprender automaticamente *apenas* o detalhe que faltava [1, 5].

---

## Conceitos e Terminologia

### 1. Abstração Booleana e Contraexemplos Espúrios
* **Abstração de Predicados (*Predicate Abstraction*):** Em vez de guardar o valor exato de inteiros de 32 bits (4 bilhões de valores possíveis por variável!), mantemos apenas um pequeno conjunto de perguntas verdadeiro/falso chamadas **predicados**, como $P = \{ \text{lock == 1}, \; \text{x >= 0} \}$ [1]. Se temos $m$ predicados, existem no máximo $2^m$ estados abstratos por linha de código!
* **Sobreaproximação (*Sound Over-Approximation*):** Quando um predicado necessário ainda não está em $P$ (por exemplo, $P = \emptyset$ no início), a abstração trata as condições `if (...)` como **escolhas não-determinísticas** ("pode ir para qualquer ramo!"). Por isso, o modelo abstrato contém **todos** os comportamentos reais do programa *e mais alguns caminhos extras impossíveis*. Consequência de ouro: se `ERROR` for inalcançável no modelo abstrato, ele é **100% impossível** no programa C real (*soundness*) [1]!
* **Contraexemplo Espúrio (*Spurious Counterexample*):** Um caminho até `ERROR` que o verificador encontrou no modelo abstrato, mas que **nunca poderia acontecer** no código C real porque depende de valores ignorados pela abstração [1].

### 2. Refinamento, Craig e *Lazy Abstraction*
* **Ciclo CEGAR:** Quatro etapas automáticas em laço: **(1) Abstrair** com os predicados atuais $\to$ **(2) Verificar** no modelo abstrato $\to$ **(3) Validar** o caminho encontrado num solucionador SMT $\to$ **(4) Refinar** os predicados se o caminho for espúrio [1].
* **Interpolante de Craig:** Teorema clássico da lógica (William Craig, 1957): se duas fórmulas $A$ e $B$ são incompatíveis juntas ($A \land B$ é **UNSAT**), existe obrigatoriamente uma fórmula intermediária $I$ (o **interpolante**) usando **apenas variáveis que aparecem em ambos $A$ e $B$** tal que $A \models I$ e $I \land B \models \bot$ [1].
  * *Como ler em português:* **"$I$ é um resumo perfeito do passado $A$ que já é suficiente para provar que o futuro até ao erro ($B$) é impossível, esquecendo variáveis temporárias antigas!"**
* **Abstração Preguiçosa (*Lazy Abstraction*) e ARG:** Em vez de reconstruir o grafo abstrato inteiro do zero a cada rodada do CEGAR, ferramentas como **BLAST** e **CPAchecker** mantêm um **Grafo de Alcançabilidade Abstrata (ARG)** e adicionam os novos predicados de $I$ **localmente**, apenas nos nós do caminho espúrio [1, 5].

---

## 1. O Ciclo CEGAR Completo Traçado Passo a Passo (Programa C de 10 Linhas)

Vamos executar o ciclo CEGAR inteiro na mão num programa C real com laço potencialmente infinito:

```c
/* safe_loop.c — 10 linhas de código com ciclo não-limitado */
int main(void) {
    int x = 1;
    int y = 0;
    while (__VERIFIER_nondet_int()) {
        y = x + 1;
        x = y;
    }
    if (x <= 0) {
        reach_error(); /* Linha 10: Queremos provar que NUNCA chega aqui! */
    }
    return 0;
}
```
Note por que um *unwinding* fixo falharia: o `while` pode dar $0, 1, 2, \dots, 10^{9}$ voltas! Vamos ver como o **CPAchecker** prova segurança em 2 rodadas usando CEGAR e Interpolação de Craig:

```mermaid
flowchart TD
    P["Programa C + Precisão Inicial P = {}"] --> ABS["1. Abstração: Constrói ARG com predicados atuais"]
    ABS --> MC["2. Verificação: reach_error() é alcançável na ARG?"]
    MC -->|"Não"| SAFE["TRUE: Programa 100% Seguro!"]
    MC -->|"Sim: Caminho π"| SMT["3. Validação SMT: Fórmula SSA de π é SAT?"]
    SMT -->|"SAT"| BUG["FALSE: Bug Real com Entradas Concretas!"]
    SMT -->|"UNSAT (Espúrio!)"| CRAIG["4. Interpolação de Craig: Calcula I entre A e B"]
    CRAIG -->|"Refinamento Local na ARG"| ABS
```

### Rodada 1: Abstração Inicial ($P = \emptyset$) $\to$ Contraexemplo Espúrio
1. **Abstrair:** Começamos sem nenhum predicado ($P = \emptyset$, estado inicial abstrato é simplesmente `true`). Sem saber nada sobre `x` e `y`, o verificador vê `if (x <= 0)` como escolha livre ("pode ser verdadeiro ou falso!").
2. **Verificar na ARG:** O verificador encontra imediatamente um caminho curto (0 voltas no `while`) direto para o erro:
   $$\pi_1 : \quad \ell_3\text{ (`x = 1`)} \longrightarrow \ell_4\text{ (`y = 0`)} \longrightarrow \text{sai do while} \longrightarrow \ell_9\text{ assume(`x <= 0`)} \longrightarrow \text{reach\_error()}$$
3. **Validar $\pi_1$ no SMT:** Traduzimos $\pi_1$ para forma SSA (como no Estágio 09):
   $$\underbrace{(x_0 = 1) \land (y_0 = 0)}_{A \text{ (prefixo antes do if)}} \;\land\; \underbrace{(x_0 \le 0)}_{B \text{ (sufixo até ao erro)}}$$
   * É satisfatível? **UNSAT!** (`1 <= 0` é falso!). Logo $\pi_1$ é um **contraexemplo espúrio**!
4. **Refinar com Interpolante de Craig:**
   * Temos $A \equiv (x_0 = 1 \land y_0 = 0)$ e $B \equiv (x_0 \le 0)$.
   * Qual é a interseção de variáveis? $\text{Vars}(A) \cap \text{Vars}(B) = \{x_0\}$ (repare que $y_0$ **não** aparece em $B$, então o interpolante não pode mencionar $y_0$!).
   * Calculamos o interpolante $I_1$: **`x_0 >= 1`** (ou `x > 0` na variável original).
   * Vamos checar as 3 leis de Craig [1]:
     1. $A \models I_1$: $(x_0 = 1 \land y_0 = 0) \implies x_0 \ge 1$? **Sim!**
     2. $I_1 \land B \models \bot$: $(x_0 \ge 1) \land (x_0 \le 0)$ é UNSAT? **Sim!**
     3. $\text{Vars}(I_1) \subseteq \{x_0\}$? **Sim!**
   * **Refinamento Local na ARG:** O CPAchecker adiciona o predicado **`x >= 1`** apenas aos nós do ramo após o início até $\ell_9$! Agora, saindo direto do início com 0 voltas, `x >= 1` bloqueia `x <= 0`!

### Rodada 2: Novo Caminho Passando Pelo `while` $\to$ Segundo Interpolante $\to$ Prova Completa!
1. **Verificar na ARG:** Com `x >= 1` antes do `while`, entrar 0 vezes não vai mais para o erro. Porém, e se entrar **1 vez** no `while`? No corpo do `while` (`y = x + 1; x = y;`), os nós internos ainda tinham precisão vazia, então o modelo abstrato perde a informação sobre `x` após `x = y` e propõe o caminho $\pi_2$ com 1 volta:
   $$\pi_2 : \quad x_0 = 1 \to y_1 = x_0 + 1 \to x_1 = y_1 \to \text{assume}(x_1 \le 0) \to \text{reach\_error()}$$
2. **Validar $\pi_2$ no SMT:**
   * Quebramos após `y_1 = x_0 + 1`:
     $A' \equiv (x_0 = 1 \land y_1 = x_0 + 1)$ e $B' \equiv (x_1 = y_1 \land x_1 \le 0)$.
   * $A' \land B'$ é **UNSAT**! Variável comum na fronteira: $\text{Vars}(A') \cap \text{Vars}(B') = \{y_1\}$.
   * **Interpolante na fronteira após `y = x + 1`:** **`y_1 >= 1`** (ou `y >= 1`, pois $x_0 = 1 \implies y_1 = 2 \ge 1$, e `y_1 >= 1` contradiz $x_1 = y_1 \land x_1 \le 0$!).
   * No passo seguinte (`x = y`), o interpolante é novamente **`x >= 1`**!
3. **Ponto Fixo na ARG (Cobertura — *Covering*):**
   * Na próxima rodada, ao executar `x = 1`, o nó antes do `while` tem estado abstrato `x >= 1`.
   * Ao percorrer uma volta do `while`, chegamos de volta ao cabeçalho do `while` com o estado abstrato **`x >= 1`**!
   * Como o novo nó na volta do laço (`x >= 1`) está **contido/coberto** pelo nó anterior do cabeçalho (`x >= 1`), o CPAchecker **fecha o ciclo na ARG** (*covering*) e **para de desenrolar** para sempre!
   * `reach_error()` fica completamente inalcançável $\implies$ **`Verification result: TRUE`** para **infinitas iterações** do `while`!

---

## 2. Exemplo Real no CPAchecker (Convenção SV-COMP: `lock_protocol.c`)

Na competição anual **SV-COMP**, programas C usam `__VERIFIER_nondet_int()` para entradas simbólicas e `reach_error()` para falhas. Veja o clássico protocolo de trava do **SLAM / BLAST / CPAchecker** [1, 5]:

```c
/* lock_protocol.c — Protocolo de trava estilo SLAM / BLAST / CPAchecker */
extern int __VERIFIER_nondet_int(void);
extern void abort(void);
void reach_error() { abort(); }

int main(void) {
    int lock = 0;
    int new_val = __VERIFIER_nondet_int();
    int old_val;

    do {
        if (lock != 0) {
            reach_error(); /* Bug: double-lock! */
        }
        lock = 1;
        old_val = new_val;

        if (__VERIFIER_nondet_int()) {
            lock = 0;
            new_val++;
        }
    } while (new_val != old_val);

    /* Pós-condição: ao sair do ciclo, lock DEVE ser 1! */
    if (lock != 1) {
        reach_error();
    }
    return 0;
}
```

Execute no terminal:
```bash
cpachecker --predicateAnalysis lock_protocol.c
```
Em poucas iterações de CEGAR, os interpolantes de Craig sintetizam automaticamente os dois predicados-chave `(lock == 1)` e `(new_val == old_val)` — capturando a correlação *"só saio do ciclo quando `new_val == old_val`, que só ocorre quando `lock` permaneceu `1`"* — e retornam **`Verification result: TRUE`**! Se comentarmos `new_val++;`, o validador SMT encontra um caminho satisfatível (saindo do ciclo com `lock == 0`) e devolve **`Verification result: FALSE`** junto com `Counterexample.1.txt`.

---

## 3. Armadilhas Críticas

1. **Divergência de Predicados (*Predicate Divergence*):** Como verificar programas C gerais é indecidível (Fase 1), o CEGAR não tem garantia de sempre terminar! Num laço `while (x < 1000) x++;`, um interpolador ingénuo pode descobrir `x != 0`, depois `x != 1`, `x != 2`, ..., desenrolando o ciclo mil vezes até esgotar o tempo! Solução: combinar análise de predicados com domínios numéricos de intervalos/octógonos (Fase 4) [1, 5].
2. **Esquecer Qual Especificação Está Ativa no CPAchecker:** Por padrão (`unreach-call.prp`), `--predicateAnalysis` verifica **apenas** se `reach_error()` é alcançável — ele **não** reporta automaticamente *signed integer overflow* ou ponteiro inválido a menos que passe a especificação `no-overflow.prp` ou `valid-memsafety.prp`!
3. **Modelagem Simplificada de *Aliasing* de Ponteiros:** Se o programa modificar memória via ponteiros (`*p = 0`), a fórmula de caminho precisa de teoria de *arrays* ou análise de *points-to* precisa para não gerar falsos resultados.

---

## 4. Roteiro de Laboratório (Semana 19)

Baseado no roteiro da Semana 19 [1, 5]:

1. **Execução do CPAchecker:**
   * Instale o **CPAchecker** (requer Java 17+) e execute `cpachecker --predicateAnalysis lock_protocol.c` e `cpachecker --predicateAnalysis safe_loop.c`.
2. **Inspeção da ARG e dos Interpolantes:**
   * Abra a pasta `output/` e examine o relatório (`Report.html` ou `ARG.dot` renderizado com Graphviz).
   * Registe: (a) quantos refinamentos CEGAR ocorreram; (b) qual caminho espúrio surgiu na 1.ª rodada; (c) quais predicados foram adicionados em cada região da ARG [1].
3. **Injeção de Erro Real:**
   * Comente `new_val++;` em `lock_protocol.c`, reexecute o CPAchecker e leia passo a passo o arquivo `output/Counterexample.1.txt` comprovando o *bug* real.

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI.
* **[5]** hohieuai/awesome-formal-verification - GitHub.

---

## Navegação

* **Topo:** [Índice do Estágio 10](./README.md)
* **Próximo:** [02 — Autómatos Temporizados, Matrizes de Zonas (DBM) e UPPAAL](./02-timed-automata-and-uppaal.md)
