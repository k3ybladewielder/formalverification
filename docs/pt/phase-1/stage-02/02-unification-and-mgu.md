# 02 — Algoritmo de Unificação e Unificador Mais Geral (MGU)

[Índice do Estágio](./README.md) | [Anterior: 01 — Lógica de Primeira Ordem e Interpretações](./01-first-order-logic-and-interpretations.md) | [Próximo: 03 — Programação Funcional e Curry–Howard](./03-functional-programming-and-curry-howard.md)

---

Quando você escreve em Rust ou TypeScript uma função genérica `primeiro<T>(lista: List<T>) -> T` e a chama passando `List<Int>`, como o compilador descobre sozinho que `T` precisa ser `Int`? Ou, na verificação formal, se o provador sabe que $\forall x.\, \text{Seguro}(\text{dobro}(x))$ e precisa checar $\neg \text{Seguro}(y)$, como ele descobre que basta escolher $y = \text{dobro}(x)$ para produzir uma contradição?

Na lógica proposicional, dois literais só casavam na regra de resolução se fossem idênticos letra por letra ($p$ e $\neg p$). Na Lógica de Primeira Ordem, precisamos de um algoritmo que encontre automaticamente o "preenchimento de variáveis" que torna duas expressões idênticas — como casar $f(x, g(x))$ com $f(h(z), y)$. Esse algoritmo é a **Unificação de Primeira Ordem** [19].

---

## Conceitos e Terminologia

* **Identidade Sintática ($s \equiv t$):** indica que os termos $s$ e $t$ são **exatamente a mesma árvore de símbolos** caractere por caractere (por exemplo, $f(a) \equiv f(a)$, mas $x \not\equiv f(a)$ ainda que $x$ possa valer $f(a)$ depois de substituído).
* **Substituição ($\theta = \{x_1 \mapsto t_1, \dots, x_n \mapsto t_n\}$):** um dicionário finito que manda trocar variáveis distintas $x_i$ por termos $t_i$ (exigindo $x_i \not\equiv t_i$, sem trocas inúteis do tipo $x \mapsto x$). A notação $t\theta$ significa "aplique $\theta$ simultaneamente sobre todas as variáveis dentro de $t$".
  * *Cuidado:* "simultâneo" significa que se $\theta = \{x \mapsto y,\; y \mapsto a\}$, então $(f(x, y))\theta = f(y, a)$, **não** $f(a, a)$!
* **Composição de Substituições ($\sigma \circ \theta$):** aplicar primeiro $\theta$ e depois $\sigma$ ao resultado: $t(\sigma \circ \theta) \triangleq (t\theta)\sigma$.
* **Unificador:** uma substituição $\theta$ que torna dois termos $s$ e $t$ sintaticamente idênticos após aplicada, isto é, $s\theta \equiv t\theta$.
* **Unificador Mais Geral (MGU — *Most General Unifier*):** o "melhor" unificador possível — aquele que faz **apenas as substituições estritamente necessárias**, sem inventar constantes arbitrárias. Formalmente, $\theta$ é MGU de $(s, t)$ se para qualquer outro unificador $\sigma$, existe uma substituição complementar $\lambda$ tal que $\sigma = \lambda \circ \theta$ [19].
* **Equação de Unificação ($s \stackrel{?}{=} t$):** um problema em aberto pedindo "encontre uma substituição $\theta$ que torne $s\theta \equiv t\theta$".
* **$\text{vars}(t)$:** o conjunto de todas as variáveis que aparecem dentro do termo $t$ (por exemplo, $\text{vars}(f(x, g(z))) = \{x, z\}$).
* ***Clash* (Conflito de Símbolos):** erro irrecuperável quando tentamos unificar duas funções com nomes diferentes (ex.: $f(x) \stackrel{?}{=} g(x)$) ou aridades diferentes (ex.: $f(x) \stackrel{?}{=} f(x, y)$).
* ***Occurs Check*:** verificação de segurança que rejeita equações do tipo $x \stackrel{?}{=} f(x)$, onde $x \in \text{vars}(f(x))$ ("$x$ ocorre dentro do termo à direita").

---

## 1. Por que o Unificador Mais Geral (MGU) Importa?

Considere o par de termos $P(x, f(y))$ e $P(g(z), w)$:
* A substituição $\sigma = \{x \mapsto g(a),\; w \mapsto f(b),\; z \mapsto a,\; y \mapsto b\}$ é um unificador válido (ambos viram $P(g(a), f(b))$), **mas ela especializa demais!** Ela chutou constantes $a$ e $b$ que ninguém pediu, perdendo todas as outras soluções onde $z$ e $y$ poderiam ser `0`, `1`, `h(k)` etc.
* Já $\theta = \{x \mapsto g(z),\; w \mapsto f(y)\}$ é o **Unificador Mais Geral (MGU)**: aplicando $\theta$, ambos os termos viram $P(g(z), f(y))$. Qualquer outro unificador $\sigma$ pode ser obtido a partir de $\theta$ compondo $\lambda = \{z \mapsto a, y \mapsto b\}$.

Em provadores automáticos (Vampire, E) e em sistemas de tipos (OCaml, Haskell, Rust, Lean), manter o MGU garante que o algoritmo **nunca perde provas válidas nem rejeita programas corretos** [19]. Além disso, o MGU é **único** a menos de renomeação de variáveis.

---

## 2. Algoritmo de Martelli–Montanari (Unificação por 6 Regras)

Em 1982, Martelli e Montanari formularam a unificação de forma cristalina como um sistema de reescrita sobre um conjunto finito de equações $E = \{s_1 \stackrel{?}{=} t_1, \dots, s_k \stackrel{?}{=} t_k\}$:

```mermaid
flowchart TD
    Eq["Conjunto de Equações E"] --> Check{"Selecionar equação s ?= t"}
    Check -->|"1. f(s1..sn) ?= f(t1..tn)"| Decomp["Decomposição: trocar por {s1 ?= t1, ..., sn ?= tn}"]
    Check -->|"2. f(...) ?= g(...) com f ≠ g ou aridades ≠"| Fail["FALHA: Clash de símbolos"]
    Check -->|"3. x ?= x"| Del["Remoção Trivial: apagar equação"]
    Check -->|"4. t ?= x (t não é variável)"| Swap["Orientação: inverter para x ?= t"]
    Check -->|"5. x ?= t com x ∈ vars(t) e x ≠ t"| Occ["FALHA: Occurs Check!"]
    Check -->|"6. x ?= t com x ∉ vars(t) e x aparece em E"| Elim["Eliminação: aplicar {x ↦ t} nas demais equações de E"]
    Decomp --> Eq
    Del --> Eq
    Swap --> Eq
    Elim --> Eq
```

**Como ler as regras em português:**
1. **Decomposição:** se ambos os lados começam com a *mesma* função $f$, os argumentos precisam casar posição por posição. (Caso particular: para duas constantes iguais $a \stackrel{?}{=} a$, com 0 argumentos, a equação simplesmente desaparece!)
2. **Clash:** se um lado começa com $f$ e o outro com $g \neq f$, é impossível igualá-los $\to$ **FALHA**.
3. **Remoção Trivial:** $x \stackrel{?}{=} x$ já é sempre verdade $\to$ apague.
4. **Orientação:** queremos variáveis sempre à esquerda (`x ?= t`), então invertemos `t ?= x`.
5. **Occurs Check:** se `x` aparece dentro de `t` (e `t` não é apenas `x`), nenhuma árvore finita resolve `x = ...x...` $\to$ **FALHA**.
6. **Eliminação:** se `x ?= t` está limpa ($x \notin \text{vars}(t)$) e $x$ ainda aparece em *outras* equações de $E$, substituímos $x$ por $t$ em todas as outras equações (mantendo `x ?= t` guardada como parte da solução final).

Quando nenhuma regra se aplica mais, $E$ está na **forma resolvida** $\{x_1 \stackrel{?}{=} t_1, \dots, x_m \stackrel{?}{=} t_m\}$ e define diretamente o MGU $\theta = \{x_1 \mapsto t_1, \dots, x_m \mapsto t_m\}$!

---

## 3. Três Exemplos Trabalhados na Mão (Passo a Passo)

### Exemplo 1 — Sucesso (Encontrando o MGU)
Unificar $E_0 = \{\; f(x, g(x)) \stackrel{?}{=} f(h(z), y) \;\}$.

| Passo | Equação Selecionada | Regra Aplicada | Estado Resultante de $E$ |
| :-: | :--- | :--- | :--- |
| **1** | $f(x, g(x)) \stackrel{?}{=} f(h(z), y)$ | **Decomposição ($f$)** | $\{x \stackrel{?}{=} h(z),\; g(x) \stackrel{?}{=} y\}$ |
| **2** | $x \stackrel{?}{=} h(z)$ | **Eliminação ($x \mapsto h(z)$)** | $\{x \stackrel{?}{=} h(z),\; g(h(z)) \stackrel{?}{=} y\}$ |
| **3** | $g(h(z)) \stackrel{?}{=} y$ | **Orientação** | $\{x \stackrel{?}{=} h(z),\; y \stackrel{?}{=} g(h(z))\}$ |

Forma resolvida atingida! **MGU:** $\theta = \{x \mapsto h(z),\; y \mapsto g(h(z))\}$.
*Conferência:* $f(x, g(x))\theta = f(h(z), g(h(z))) = f(h(z), y)\theta$.

```mermaid
flowchart LR
    T1["Termo 1: f(x, g(x))"] -->|"Aplica θ = {x ↦ h(z), y ↦ g(h(z))}"| Res["Árvore Idêntica: f(h(z), g(h(z)))"]
    T2["Termo 2: f(h(z), y)"] -->|"Aplica θ"| Res
```

### Exemplo 1B — Sucesso com Cadeia de Variáveis e Múltiplas Eliminações
Para ver como `solved` atualiza substituições já gravadas, trace $p(a, x, h(g(z))) \stackrel{?}{=} p(z, h(y), h(y))$:

| Passo | Equação Selecionada | Regra Aplicada | Estado Resultante ($E$ + $\text{solved}$) |
| :-: | :--- | :--- | :--- |
| **1** | $p(a, x, h(g(z))) \stackrel{?}{=} p(z, h(y), h(y))$ | **Decomposição ($p$)** | $\{a \stackrel{?}{=} z,\; x \stackrel{?}{=} h(y),\; h(g(z)) \stackrel{?}{=} h(y)\}$ |
| **2** | $a \stackrel{?}{=} z$ | **Orientação** | $\{z \stackrel{?}{=} a,\; x \stackrel{?}{=} h(y),\; h(g(z)) \stackrel{?}{=} h(y)\}$ |
| **3** | $z \stackrel{?}{=} a$ | **Eliminação ($z \mapsto a$)** | $\{x \stackrel{?}{=} h(y),\; h(g(a)) \stackrel{?}{=} h(y)\}$; `solved={z↦a}` |
| **4** | $h(g(a)) \stackrel{?}{=} h(y)$ | **Decomposição ($h$)** | $\{x \stackrel{?}{=} h(y),\; g(a) \stackrel{?}{=} y\}$ |
| **5** | $x \stackrel{?}{=} h(y)$ | **Eliminação ($x \mapsto h(y)$)** | $\{g(a) \stackrel{?}{=} y\}$; `solved={z↦a, x↦h(y)}` |
| **6** | $g(a) \stackrel{?}{=} y$ | **Orientação** | $\{y \stackrel{?}{=} g(a)\}$ |
| **7** | $y \stackrel{?}{=} g(a)$ | **Eliminação ($y \mapsto g(a)$)** | **`solved = {z↦a, x↦h(g(a)), y↦g(a)}`** *(note que `x` foi atualizado!)* |

### Exemplo 2 — Falha por *Clash* (Símbolos Incompatíveis)
Unificar $E_0 = \{\; p(a, k(x), h(z)) \stackrel{?}{=} p(z, h(y), h(y)) \;\}$.

| Passo | Equação Selecionada | Regra Aplicada | Estado Resultante de $E$ |
| :-: | :--- | :--- | :--- |
| **1** | $p(a, k(x), h(z)) \stackrel{?}{=} p(z, h(y), h(y))$ | **Decomposição ($p$)** | $\{a \stackrel{?}{=} z,\; k(x) \stackrel{?}{=} h(y),\; h(z) \stackrel{?}{=} h(y)\}$ |
| **2** | $a \stackrel{?}{=} z$ | **Orientação** | $\{z \stackrel{?}{=} a,\; k(x) \stackrel{?}{=} h(y),\; h(z) \stackrel{?}{=} h(y)\}$ |
| **3** | $z \stackrel{?}{=} a$ | **Eliminação ($z \mapsto a$)** | $\{z \stackrel{?}{=} a,\; k(x) \stackrel{?}{=} h(y),\; h(a) \stackrel{?}{=} h(y)\}$ |
| **4** | $k(x) \stackrel{?}{=} h(y)$ | **CLASH (`k` $\neq$ `h`)** | **FALHA (`ClashError`)!** |

Nenhuma substituição para `x` ou `y` consegue mudar o símbolo raiz `k` para `h`.

### Exemplo 3 — Falha por *Occurs Check* e o Paradoxo se Omitido
Unificar $E_0 = \{\; f(x, g(x)) \stackrel{?}{=} f(g(y), y) \;\}$.

| Passo | Equação Selecionada | Regra Aplicada | Estado Resultante de $E$ |
| :-: | :--- | :--- | :--- |
| **1** | $f(x, g(x)) \stackrel{?}{=} f(g(y), y)$ | **Decomposição ($f$)** | $\{x \stackrel{?}{=} g(y),\; g(x) \stackrel{?}{=} y\}$ |
| **2** | $x \stackrel{?}{=} g(y)$ | **Eliminação ($x \mapsto g(y)$)** | $\{x \stackrel{?}{=} g(y),\; g(g(y)) \stackrel{?}{=} y\}$ |
| **3** | $g(g(y)) \stackrel{?}{=} y$ | **Orientação** | $\{x \stackrel{?}{=} g(y),\; y \stackrel{?}{=} g(g(y))\}$ |
| **4** | $y \stackrel{?}{=} g(g(y))$ | **OCCURS CHECK ($y \in \text{vars}(g(g(y)))$)** | **FALHA (`OccursCheckError`)!** |

**Por que omitir o *occurs check* destrói a lógica?**
Suponha que um verificador bugado aceite $y = g(g(y))$ (criando um termo infinito circular $g(g(g(\dots)))$). Em Lógica de Primeira Ordem, se tivermos os axiomas perfeitamente consistentes $\forall u.\, \text{Menor}(u, g(u))$ (*"todo número é menor que seu próximo"*) e $\forall v.\, \neg \text{Menor}(v, v)$ (*"ninguém é menor que si mesmo"*), o provador sem *occurs check* unifica $v \stackrel{?}{=} u$ e $v \stackrel{?}{=} g(u)$, derivando uma contradição falsa! Todo verificador formal e inferidor de tipos (Vampire, Z3, Lean, Rocq, Rust, OCaml) **exige** o *occurs check* [19].

---

## 4. Onde a Unificação Aparece no Mundo Real

1. **Resolução de Primeira Ordem (ATP):** Veja uma refutação completa passo a passo usando MGU para provar que Sócrates é mortal a partir das cláusulas $\{C_1: (\neg \text{Humano}(x) \lor \text{Mortal}(x)),\; C_2: (\text{Humano}(\text{socrates})),\; C_3: (\neg \text{Mortal}(\text{socrates}))\}$:
   * **Passo 1:** Os literais $\neg \text{Humano}(x)$ e $\text{Humano}(\text{socrates})$ não são idênticos, mas unificamos $\text{Humano}(x) \stackrel{?}{=} \text{Humano}(\text{socrates})$, obtendo o MGU $\theta_1 = \{x \mapsto \text{socrates}\}$.
   * **Passo 2:** Aplicamos $\theta_1$ em $C_1$ para virar $(\neg \text{Humano}(\text{socrates}) \lor \text{Mortal}(\text{socrates}))$ e resolvemos com $C_2$, derivando $R_1: (\text{Mortal}(\text{socrates}))$ [19].
   * **Passo 3:** Resolvemos $R_1$ com $C_3: (\neg \text{Mortal}(\text{socrates}))$ (MGU vazio $\theta_2 = \{\}$), derivando **$\square$**!
2. **Inferência de Tipos em Compiladores (Hindley–Milner):** Ao checar uma expressão genérica em Rust, Haskell ou OCaml, o compilador resolve equações como $\text{List}(\text{Pair}(A, \text{Int})) \stackrel{?}{=} \text{List}(\text{Pair}(\text{Bool}, B))$, obtendo diretamente o MGU $\{A \mapsto \text{Bool},\; B \mapsto \text{Int}\}$ — e o *occurs check* impede tipos recursivos infinitos ilegais do tipo `T = List<T>` sem `struct`/`enum`!

*(Nota de eficiência: substituir árvores inteiras repetidamente pode custar exponencialmente em termos compartilhados; em produção, representa-se o termo como DAG com Union-Find, atingindo tempo quase linear $O(n)$ — algoritmo de Paterson–Wegman.)*

### 4 Armadilhas Comuns ao Implementar Unificação do Zero
1. **Esquecer de atualizar o dicionário `solved`:** quando aplicamos a Regra 6 (`x ↦ t`), devemos substituir `x` por `t` **tanto** nas equações restantes `eqs` **quanto** nos valores já armazenados em `solved`! Caso contrário, `solved` pode terminar com cadeias não expandidas como `{x ↦ y, y ↦ a}` em vez de `{x ↦ a, y ↦ a}`.
2. **Aplicar substituições sequencialmente em vez de simultaneamente:** ao aplicar `{x ↦ y, y ↦ a}` em `f(x, y)`, cada variável original deve ser consultada no dicionário *uma única vez* no nó folha `Var` — por isso na função `apply_subst` abaixo fazemos `sub.get(t.name, t)` sem chamar recursão no valor retornado.
3. **Esquecer de checar a aridade quando os nomes de função batem:** `f(x)` e `f(x, y)` têm o mesmo nome `"f"`, mas aridades `1` e `2` distintas — precisam disparar `ClashError` antes de rodar `zip(s.args, t.args)` (em Python, `zip` corta silenciosamente pela lista menor!).
4. **Omitir a verificação `s == t` antes do *occurs check*:** se tentarmos checar `x ∈ vars(t)` para a equação trivial `x ?= x`, dispararíamos um falso `OccursCheckError`! A Regra 3 (`s == t -> continue`) precisa vir sempre antes.

---

## 5. Implementação Completa em Python (~75 linhas)

Abaixo está o algoritmo completo de Martelli–Montanari em Python, pronto para rodar nos três exemplos acima:

```python
from dataclasses import dataclass
from typing import Union

@dataclass(frozen=True)
class Var:
    name: str
    def __repr__(self) -> str: return self.name

@dataclass(frozen=True)
class App:
    fn: str
    args: tuple["Term", ...] = ()
    def __repr__(self) -> str:
        return self.fn if not self.args else f"{self.fn}({', '.join(map(repr, self.args))})"

Term = Union[Var, App]
class ClashError(Exception): pass
class OccursCheckError(Exception): pass

def free_vars(t: Term) -> set[str]:
    if isinstance(t, Var):
        return {t.name}
    return set().union(*(free_vars(a) for a in t.args))

def apply_subst(t: Term, sub: dict[str, Term]) -> Term:
    if isinstance(t, Var):
        return sub.get(t.name, t)
    return App(t.fn, tuple(apply_subst(a, sub) for a in t.args))

def unify(equations: list[tuple[Term, Term]]) -> dict[str, Term]:
    eqs = list(equations)
    solved: dict[str, Term] = {}
    while eqs:
        s, t = eqs.pop(0)
        if s == t:
            continue  # Regra 3: Remocao trivial (x ?= x ou c ?= c)
        if isinstance(s, App) and isinstance(t, App):
            if s.fn != t.fn or len(s.args) != len(t.args):
                raise ClashError(f"Clash entre {s} e {t}")  # Regra 2
            eqs = list(zip(s.args, t.args)) + eqs  # Regra 1: Decomposicao
        elif isinstance(t, Var):
            eqs.insert(0, (t, s))  # Regra 4: Orientacao (variavel a esquerda)
        elif isinstance(s, Var):
            if s.name in free_vars(t):
                raise OccursCheckError(f"Occurs check: {s} ocorre em {t}")  # Regra 5
            step = {s.name: t}
            # Regra 6: Aplica {s -> t} nas equacoes restantes e nas ja resolvidas
            eqs = [(apply_subst(a, step), apply_subst(b, step)) for a, b in eqs]
            solved = {k: apply_subst(v, step) for k, v in solved.items()}
            solved[s.name] = t
    return solved

if __name__ == "__main__":
    x, y, z = Var("x"), Var("y"), Var("z")
    a = App("a")
    f = lambda *xs: App("f", xs); g = lambda *xs: App("g", xs)
    h = lambda *xs: App("h", xs); k = lambda *xs: App("k", xs); p = lambda *xs: App("p", xs)
    print("Ex1 MGU:", unify([(f(x, g(x)), f(h(z), y))]))
    try:
        unify([(p(a, k(x), h(z)), p(z, h(y), h(y)))])
    except ClashError as e:
        print("Ex2 Clash:", e)
    try:
        unify([(f(x, g(x)), f(g(y), y))])
    except OccursCheckError as e:
        print("Ex3 Occurs Check:", e)
```

---

## Roteiro de Laboratório

1. Trace manualmente o algoritmo de Martelli–Montanari em tabela passo a passo para os pares:
   * (a) $p(a, x, h(g(z))) \stackrel{?}{=} p(z, h(y), h(y))$ *(confira sua tabela contra o Exemplo 1B!)*
   * (b) $\text{add}(x, \text{mul}(y, z)) \stackrel{?}{=} \text{add}(\text{mul}(z, w), w)$
   * (c) $\text{pair}(x, f(y)) \stackrel{?}{=} \text{pair}(y, x)$
2. Invente um par de termos que falhe por *clash* de **aridade** (mesmo nome de função, número diferente de argumentos) e outro que falhe por *occurs check* indireto envolvendo 2 variáveis ($x \stackrel{?}{=} f(y)$ e $y \stackrel{?}{=} g(x)$).
3. Execute o script Python acima e teste todos esses pares, conferindo que nos casos de sucesso `apply_subst` iguala ambos os lados e nos casos inválidos dispara a exceção esperada (`ClashError` vs `OccursCheckError`).

---

## Referências

* **[19]** Laura Kovács & Andrei Voronkov — *First-Order Theorem Proving and VAMPIRE*.
