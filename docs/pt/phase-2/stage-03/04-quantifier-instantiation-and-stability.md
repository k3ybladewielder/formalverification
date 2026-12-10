# 04 — Instanciação de Quantificadores e Fragilidade de Escala

[Índice do Estágio](./README.md) | [Anterior: 03 — Padrão SMT-LIB, Z3, cvc5 e Bitwuzla na Prática](./03-smt-lib-z3-cvc5-bitwuzla.md) | [Próximo Estágio: 04 — Provadores Automáticos de Teoremas (ATP) →](../stage-04/README.md)

---

Imagine uma cena real e famosa entre engenheiros que usam verificadores como Dafny, Verus ou Frama-C: você escreve uma função verificada pelo Z3 que passa em **80 milissegundos**. No dia seguinte, você apenas **renomeia uma variável** de `idx` para `pos` — ou adiciona um `assert` extra em outra função do arquivo — e, sem mudar uma vírgula da lógica, o Z3 passa a travar por **60 segundos** e devolve `unknown`!

Esse fenômeno bizarro chama-se **instabilidade do solucionador (*solver instability*)** ou **efeito borboleta (*butterfly effect*)** [6, 26]. Ele ocorre exatamente na fronteira onde saímos de fórmulas sem quantificadores (`QF_*`, decidíveis e previsíveis) e introduzimos **quantificadores universais** (`forall` / $\forall$), como *"todos os elementos do vetor de tamanho $n$ estão ordenados"* — onde o SMT passa a depender de heurísticas frágeis de instanciação como **E-matching** [6].

---

## Conceitos Fundamentais e Terminologia

* **Fórmula *Ground* vs. Quantificada:** Uma fórmula *ground* não contém $\forall$ nem $\exists$ (todas as variáveis soltas numa consulta `SAT` funcionam como "existe pelo menos um valor que quebra a regra"). Uma fórmula quantificada com $\forall i.\, P(i)$ exige que $P(i)$ valha para **infinitos** valores de $i$ simultaneamente.
* **E-graph (Grafo de Equivalência):** Estrutura de dados interna mantida pelo fecho de congruência que guarda todos os termos concretos (*ground*) conhecidos até agora e quais deles são iguais entre si.
* **E-matching:** Heurística inventada no verificador Simplify e adotada pelo Z3 e pelo cvc5 para lidar com $\forall \vec{x}.\, \varphi(\vec{x})$. Em vez de testar números aleatórios ($0, 1, 2, \dots$) para $\vec{x}$, o solucionador procura termos já presentes no **E-graph** que casem sintaticamente (módulo igualdades conhecidas) com um **padrão (*trigger*)** escolhido no corpo do quantificador [6].
* **Trigger / Padrão (`:pattern`):** Subtermo (ou conjunto de subtermos, chamado *multi-pattern*) que contém todas as variáveis ligadas pelo $\forall$ e funciona como "gatilho". Por exemplo, em $\forall i.\; 0 \le i < n \rightarrow \text{select}(a, i) > 0$, o termo `select(a, i)` é um bom *trigger*: sempre que o programa mencionar `select(a, k)` para algum `k`, o SMT substitui `i := k` e adiciona o fato `0 <= k < n -> select(a, k) > 0`.
* **Matching Loop:** Ciclo vicioso em que instanciar um quantificador cria **novos termos** que disparam o mesmo *trigger* de novo e de novo ($f(0) \to f(1) \to f(2) \to \dots$), enchendo a memória do solucionador com milhares de cláusulas inúteis até estourar o limite de tempo ou de instâncias (`qi.max_instances`) [6].
* **MBQI (*Model-Based Quantifier Instantiation*):** Estratégia semântica alternativa ao *E-matching*. O solucionador primeiro constrói um modelo candidato $M$ satisfazendo só a parte *ground*; depois pergunta a um sub-solucionador se existe algum $\vec{x}$ onde a regra $\forall \vec{x}.\, \varphi(\vec{x})$ falha em $M$. Se existir tal valor $c$, adiciona a instância $\varphi(c)$ e tenta de novo; se não existir, $M$ vale para todo o domínio (`sat`) [6].
* **Resultado `unknown`:** Resposta honesta do SMT dizendo *"esgotei meu orçamento ou minhas heurísticas sem conseguir provar `unsat` nem garantir `sat`"* — jamais deve ser interpretada como sucesso ou falha real do programa.

---

## 1. Por que Quantificadores + Teorias Quebram a Decidibilidade

Considere formalizar "o *array* `a` de tamanho `n` está ordenado":

$$\text{Sorted}(a, n) \triangleq \forall i, j \in \mathbb{Z}.\; (0 \le i < j < n) \longrightarrow \text{select}(a, i) \le \text{select}(a, j)$$

* **Como ler em português:** Definimos `Sorted(a, n)` como: para quaisquer dois índices inteiros $i$ e $j$, se $0 \le i < j < n$, então o elemento em `a[i]` é menor ou igual ao elemento em `a[j]`.
* **Por que isso torna o problema indecidível?** Ao combinar aritmética (`LIA`), *arrays* (`Arrays`) e quantificadores arbitrários sobre índices, um *array* pode representar a fita ou os registradores de uma Máquina de Turing ao longo do tempo! Pelo Teorema da Incompletude / Parada, **nenhum** algoritmo pode ser ao mesmo tempo sempre correto (*sound*), completo (*complete*) e terminante para `AUFLIA` arbitrário.

---

## 2. *E-matching* vs. *MBQI*: Como o Solucionador Decide o que Instanciar

```mermaid
flowchart TD
    F["Fórmula Quantificada: forall x. P(x) + Parte Ground"] --> SPLIT{"Estratégia de Instanciação"}
    SPLIT -->|"Sintática: E-matching"| EGRAPH["Consultar E-graph por Triggers (:pattern)"]
    EGRAPH -->|"Termo t casa módulo igualdade"| INST1["Gerar instância ground P(t)"]
    INST1 -->|"Se P(t) gera novo termo que casa!"| EGRAPH
    SPLIT -->|"Semântica: MBQI"| MODEL["Construir Modelo Candidato M da Parte Ground"]
    MODEL --> CHECK["Checar em M: existe x tal que NOT P(x)?"]
    CHECK -->|"UNSAT"| SAT(["SAT! M satisfaz todos os x"])
    CHECK -->|"SAT com contraexemplo c"| INST2["Adicionar instância P(c) e refinar"]
    INST2 --> MODEL
```

### Anatomia de um *Matching Loop*
Suponha que escrevemos o axioma de monotonicidade estrita:

$$\forall i : \mathbb{Z}.\; f(i) < f(i + 1)$$

* **Como ler em português:** Para todo inteiro $i$, o valor de $f(i)$ é estritamente menor que $f(i + 1)$.
* **Traço do loop quando o *trigger* é `f(i)` e existe `f(0)` no E-graph:**
  1. Geração 0: O termo `f(0)` está no E-graph e casa com o padrão `f(i)` com $i \mapsto 0$. O Z3 instancia `f(0) < f(0 + 1)`, criando o termo **`f(1)`** no E-graph!
  2. Geração 1: Agora `f(1)` está no E-graph e casa com `f(i)` com $i \mapsto 1$. O Z3 instancia `f(1) < f(2)`, criando **`f(2)`**!
  3. Geração 2, 3, ..., $N$: O ciclo repete-se indefinidamente até atingir `smt.qi.max_instances`, sufocando o núcleo CDCL com milhares de cláusulas inúteis [6].

*Nota de incompletude:* Além de poder entrar em loop, o *E-matching* também pode **deixar de disparar**! Se você precisa instanciar `i = k + 1` para resolver a prova, mas só existe `f(k)` no E-graph (e nunca `f(k + 1)`), o *E-matching* nunca gera a instância certa e retorna `unknown` mesmo sendo verdade!

---

## 3. Exemplo Prático do Efeito Borboleta (*Butterfly Effect*) com E-matching

Por que renomear uma variável ou reordenar duas asserções faz o Z3 passar de 20 ms para *timeout*?

Considere duas fórmulas equivalentes sobre um axioma com **dois possíveis triggers** (`P(x)` e `Q(x)`), ou com termos equivalentes no E-graph:
* Cada vértice do E-graph possui um identificador interno (*AST ID*) baseado na ordem de criação e na tabela *hash* dos nomes de símbolos.
* Quando o Z3 não recebe um `:pattern` explícito, ele escolhe heurísticamente um *trigger* automático — e quando há múltiplos termos casando no E-graph, ele os percorre em ordem ligada aos IDs internos e pontuações heurísticas (*relevance / generation*).
* **Cenário concreto:** Suponha que temos `forall x. (g(x) == 0 => h(x) == 1)` junto de um quantificador ruidoso `forall i. f(i) < f(i + 1)` e uma cadeia `a0 = a1`, `f(a0) = 10`.
  * **Execução 1 (variável `x`):** O *hash* / ordem de criação faz o E-matching processar o primeiro quantificador antes de atingir `qi.max_instances`, encontrando a contradição em **15 ms** (`unsat`).
  * **Execução 2 (variável renomeada para `z_idx` + uma assertiva extra):** A ordem de processamento no E-graph muda! O quantificador em loop `f(i) < f(i + 1)` consome primeiro todo o orçamento de instanciações (`max_instances`), impedindo o segundo quantificador de disparar a tempo — resultado: **`unknown` após *timeout***!

Em projetos reais de Dafny/Frama-C, esse efeito borboleta é mitigado: (1) fornecendo `:pattern` limpos (sem operadores `+`, `*`), (2) limitando escopo de definições com `{:opaque}` e (3) substituindo cadeias longas de quantificadores por **lemas** (tema do Estágio 05) [6, 26].

---

## 4. Experimentos Práticos em Python Z3 e SMT-LIB com Estatísticas

O script abaixo compara: (1) uma prova *ground* instantânea, (2) uma prova quantificada sobre *arrays*, (3) um *matching loop* controlado, e (4) o efeito de ligar/desligar **MBQI** e limites de instanciação [5, 6]:

```python
from z3 import (
    And, Array, ForAll, Function, Implies, Int, IntSort,
    Not, Select, Solver, sat, unknown, unsat
)


def ground_sorted_check() -> None:
    """Fragmento QF_ALIA (sem quantificadores): sempre decidivel e instantaneo."""
    s = Solver()
    a = Array("a", IntSort(), IntSort())
    for idx in range(3):
        s.add(Select(a, idx) <= Select(a, idx + 1))

    s.add(Not(Select(a, 0) <= Select(a, 3)))
    print("1) Ground check:", s.check())


def quantified_sorted_experiment() -> None:
    """Fragmento AUFLIA (com quantificadores): testa transitividade sob escala."""
    s = Solver()
    s.set("timeout", 2000)

    a = Array("a", IntSort(), IntSort())
    b = Array("b", IntSort(), IntSort())
    n = Int("n")
    i, j, k = Int("i"), Int("j"), Int("k")

    sorted_a = ForAll(
        [i, j],
        Implies(And(0 <= i, i < j, j < n), Select(a, i) <= Select(a, j)),
    )
    map_double = ForAll(
        [k],
        Implies(And(0 <= k, k < n), Select(b, k) == 2 * Select(a, k)),
    )
    sorted_b = ForAll(
        [i, j],
        Implies(And(0 <= i, i < j, j < n), Select(b, i) <= Select(b, j)),
    )

    s.add(n >= 0, sorted_a, map_double, Not(sorted_b))
    res = s.check()
    print("2) Quantified check:", res)
    if res == unknown:
        print("   Razao:", s.reason_unknown())


def matching_loop_and_butterfly_demo(mbqi_enabled: bool, max_inst: int) -> None:
    """Demonstra explosao de instancias com trigger f(i) gerando f(i+1)."""
    s = Solver()
    s.set("smt.mbqi", mbqi_enabled)
    s.set("smt.qi.max_instances", max_inst)

    f = Function("f", IntSort(), IntSort())
    i, x = Int("i"), Int("x")

    # Axioma que cria f(i+1) a partir de f(i) -> matching loop classico
    s.add(ForAll([i], f(i) < f(i + 1), patterns=[f(i)]))
    # Contradicao real distante em x + 2: precisa de 2 passos de instanciacao
    s.add(f(x) == 10, f(x + 2) == 5)

    res = s.check()
    stats = s.statistics()
    qi = stats.get_key_value("quant instantiations") if "quant instantiations" in stats.keys() else 0
    print(f"3) mbqi={mbqi_enabled}, max_inst={max_inst} -> {res} (quant_instantiations={qi})")


if __name__ == "__main__":
    ground_sorted_check()
    quantified_sorted_experiment()
    matching_loop_and_butterfly_demo(mbqi_enabled=False, max_inst=1)
    matching_loop_and_butterfly_demo(mbqi_enabled=False, max_inst=50)
    matching_loop_and_butterfly_demo(mbqi_enabled=True, max_inst=50)
```

### Saída Esperada Comentada
```text
1) Ground check: unsat
2) Quantified check: unsat
3) mbqi=False, max_inst=1 -> unknown (quant_instantiations=1)
3) mbqi=False, max_inst=50 -> unsat (quant_instantiations=4)
3) mbqi=True, max_inst=50 -> unsat (quant_instantiations=3)
```
*Observe a lição crítica:* Com `max_inst=1`, o E-matching só conseguiu instanciar $i = x$ (obtendo $f(x) < f(x+1)$), mas não teve orçamento para o segundo passo $i = x + 1$ ($f(x+1) < f(x+2)$), retornando **`unknown`** sobre uma fórmula que na verdade é `unsat`! Se outro quantificador em loop consumisse esse orçamento primeiro (o *butterfly effect*), a mesma prova falharia silenciosamente.

### Equivalente SMT-LIB v2 com `:pattern` Explícito
```smt2
(set-logic AUFLIA)
(declare-fun f (Int) Int)
(declare-const x Int)

; Trigger explicito em f(i): cada instancia cria f(+ i 1) no E-graph!
(assert (forall ((i Int))
  (! (< (f i) (f (+ i 1)))
     :pattern ((f i)))))

(assert (= (f x) 10))
(assert (= (f (+ x 2)) 5))
(check-sat)
```
Executando com estatísticas na linha de comandos:
```bash
z3 -st loop_demo.smt2
cvc5 --stats loop_demo.smt2
```
Nos blocos finais de saída (`:quant-instantiations` no Z3 ou `instantiations` no cvc5), inspecione quantas vezes cada quantificador foi disparado antes da resposta.

---

## Armadilhas Comuns

1. **Trigger que não cobre todas as variáveis ligadas:** Em `(forall ((i Int) (j Int)) ... :pattern ((f i)))`, falta a variável `j` no padrão! O Z3 rejeita ou ignora o padrão inválido e escolhe outro heurístico imprevisível.
2. **Aritmética dentro de *triggers* (`:pattern ((f (+ i 1)))`):** Nunca coloque `+`, `-` ou `*` dentro de um *trigger*. Se no E-graph houver apenas `f(k)` (e `k = i + 1`), o E-matching sintático frequentemente não casa `f(i + 1)`! Escreva `forall i, j. j == i + 1 => ...` com `:pattern ((f j))` ou use `f(i)` limpo.
3. **Tratar `unknown` como `unsat` ou `sat`:** `unknown` significa apenas *sem conclusão*. Em sistemas críticos, `unknown` é falha de verificação até ser resolvido.
4. **Insistir em SMT para raciocínio puramente quantificado:** Quando o problema envolve cadeias ricas de axiomas em primeira ordem com $\forall/\exists$ (álgebra, lógicas de domínio, ontologias), **Provadores Automáticos de Teoremas (ATPs)** por superposição (Estágio 04) superam o *E-matching* porque são **refutacionalmente completos** para FOL [6, 17, 19].

---

## Roteiro de Laboratório (Semana 6 — Parte 3)

1. Execute os experimentos *ground* vs. quantificado em Python Z3 (`z3-solver`) e SMT-LIB (`AUFLIA`) [5, 6].
2. Ative `-st` (Z3) e `--stats` (cvc5) e meça `quant-instantiations` ao variar `smt.qi.max_instances` e `smt.mbqi` (`true` vs. `false`).
3. Crie um exemplo com dois quantificadores concorrentes e tente reproduzir o *butterfly effect* adicionando um axioma auxiliar em loop (`g(i) == g(i + 1) + 1`) ou limitando `qi.max_instances`.
4. Redija uma nota técnica curta resumindo: (a) quando ficar em `QF_*`, (b) quando ajustar `:pattern` / usar MBQI, e (c) quando migrar para ATPs (Estágio 04) ou lemas *auto-active* (Estágio 05) [6, 26].

---

## Referências

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[26]** Proof Engineering in Logika: Synergistically Integrating Automated ([PDF](https://loonwerks.com/publications/pdf/hallerstede2025fmics.pdf))
