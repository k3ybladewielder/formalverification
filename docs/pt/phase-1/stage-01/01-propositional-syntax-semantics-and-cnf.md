# 01 — Sintaxe, Semântica Proposicional e CNF (Tseitin)

[Índice do Estágio](./README.md) | [Próximo: 02 — Modelagem de Circuitos e Controlo](./02-circuits-and-control-modeling.md)

---

Imagine que você escreveu a regra de controle de acesso de um sistema bancário:

> *"Se o usuário é administrador (`admin`), OU se possui token válido (`token`) E o IP está na lista branca (`ip_ok`), então o acesso é liberado (`acesso`). Mas se a conta estiver bloqueada (`bloqueado`), o acesso nunca pode ser liberado."*

Em código apressado, alguém escreveu:
```python
acesso = admin or token and ip_ok and not bloqueado
```
Por causa da precedência de `and` sobre `or` em Python, se `admin` for `True` e `bloqueado` também for `True`, **`acesso` continua dando `True`**! Como descobrir automaticamente — para **todas** as combinações possíveis dessas 4 variáveis — se a regra implementada viola a especificação de segurança?

Para responder a isso de forma mecânica, precisamos de duas coisas: (1) uma linguagem matemática exata para escrever regras booleanas (**Lógica Proposicional** [4]) e (2) uma forma padronizada para entregá-las a um motor automático de decisão (**Forma Normal Conjuntiva — CNF** via **transformação de Tseitin**).

---

## Conceitos e Terminologia

Antes de qualquer fórmula, veja o significado exato de cada símbolo e termo utilizado neste módulo:

* **Átomo Proposicional ($p \in \mathcal{P}$):** uma variável booleana indivisível (como `admin` ou `x1`), que só pode assumir dois valores: $\top$ (verdadeiro / `1`) ou $\bot$ (falso / `0`). O símbolo $\mathcal{P}$ representa o conjunto de todos os átomos disponíveis e $\in$ lê-se "pertence a".
* **Conectivos Lógicos:** operadores que combinam átomos para formar fórmulas maiores:
  * $\neg p$ ("não $p$"): inverte o valor de $p$.
  * $p \land q$ ("$p$ e $q$"): verdadeiro somente se ambos forem $\top$.
  * $p \lor q$ ("$p$ ou $q$"): verdadeiro se pelo menos um for $\top$.
  * $p \rightarrow q$ ("se $p$, então $q$"): falso apenas quando $p = \top$ e $q = \bot$.
  * $p \leftrightarrow q$ ("$p$ se e somente se $q$"): verdadeiro quando $p$ e $q$ têm o mesmo valor.
  * $p \oplus q$ ("$p$ ou-exclusivo $q$"): verdadeiro quando $p$ e $q$ têm valores opostos.
* **Literal ($l$):** a unidade mais simples usada em algoritmos de verificação — é um átomo positivo ($p$) ou um átomo negado ($\neg p$).
* **Cláusula:** uma disjunção ($\lor$) de literais, por exemplo $(p \lor \neg q \lor r)$. Ela é satisfeita se **pelo menos um** de seus literais for verdadeiro.
* **AST (*Abstract Syntax Tree*):** árvore sintática que representa a estrutura de parênteses e operadores de uma fórmula (por exemplo, a raiz é $\lor$, com filhos $p$ e $\land$).
* **Tabela-Verdade:** tabela exaustiva que lista todas as $2^n$ combinações de `0` e `1` para $n$ variáveis e calcula o resultado final da fórmula em cada linha.
* **Valoração ($\nu : \mathcal{P} \to \{\top, \bot\}$):** uma função que escolhe um valor fixo ($\top$ ou $\bot$) para cada átomo — ou seja, **uma linha específica** da tabela-verdade.
* **Satisfatível (SAT):** escreve-se $\nu \models \varphi$ ("$\nu$ satisfaz $\varphi$") quando a fórmula $\varphi$ avalia para $\top$ sob $\nu$. Dizemos que $\varphi$ é **SAT** se existe **pelo menos uma** valoração $\nu$ com $\nu \models \varphi$.
* **Insatisfatível (UNSAT):** nenhuma valoração satisfaz $\varphi$ (a coluna final da tabela-verdade é só $\bot$). Formalmente: $\forall \nu, \nu \not\models \varphi$ ("para toda valoração $\nu$, $\nu$ não satisfaz $\varphi$").
* **Tautologia / Validade ($\models \varphi$):** toda valoração possível satisfaz $\varphi$ (a coluna final da tabela-verdade é só $\top$).
* **Equivalência Lógica ($\varphi \equiv \psi$):** $\varphi$ e $\psi$ produzem exatamente o mesmo valor ($\top$ ou $\bot$) em todas as $2^n$ linhas da tabela-verdade.
* **Equisatisfatibilidade ($\varphi \equiv_{\text{sat}} \psi$):** $\varphi$ é SAT se e somente se $\psi$ é SAT. Diferente de $\equiv$, a fórmula $\psi$ pode introduzir variáveis auxiliares novas e ter tabelas-verdade de tamanhos diferentes, desde que a resposta final "tem solução ou não tem?" seja idêntica.

---

## 1. Tabela-Verdade e a Dualidade entre Validade e Refutação

Para não depender de memória, confira a tabela-verdade básica dos conectivos para dois átomos $p$ e $q$:

| $p$ | $q$ | $\neg p$ | $p \land q$ | $p \lor q$ | $p \oplus q$ | $p \rightarrow q$ | $p \leftrightarrow q$ |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| $\bot$ | $\bot$ | $\top$ | $\bot$ | $\bot$ | $\bot$ | $\top$ | $\top$ |
| $\bot$ | $\top$ | $\top$ | $\bot$ | $\top$ | $\top$ | $\top$ | $\bot$ |
| $\top$ | $\bot$ | $\bot$ | $\bot$ | $\top$ | $\top$ | $\bot$ | $\bot$ |
| $\top$ | $\top$ | $\bot$ | $\top$ | $\top$ | $\bot$ | $\top$ | $\top$ |

Observe a linha 3 de $p \rightarrow q$ ($p = \top, q = \bot$): é o **único** caso em que a implicação falha. Se você prometeu *"se chover ($p$), levo guarda-chuva ($q$)"*, você só quebra a promessa se chover e você não levar.

Em verificação formal, queremos provar que uma propriedade $P$ vale **sempre** que o sistema $S$ executa, ou seja, que $S \rightarrow P$ é uma tautologia ($\models S \rightarrow P$). Construir uma tabela-verdade para 100 variáveis exigiria $2^{100}$ linhas — impossível fisicamente. Em vez disso, os verificadores usam a **redução por refutação**:

$$\models (S \rightarrow P) \quad \Longleftrightarrow \quad (S \land \neg P) \text{ é UNSAT}$$

**Como ler em português:** "A propriedade $P$ é sempre verdadeira no sistema $S$ se e somente se é **impossível** existir uma situação em que o sistema $S$ funcione e a propriedade $P$ seja falsa ao mesmo tempo."

**Exemplo concreto (o bug do controle de acesso):**
Seja $S$ a regra implementada (`acesso` $\leftrightarrow (\text{admin} \lor (\text{token} \land \text{ip\_ok} \land \neg \text{bloqueado}))$) e $P$ a política de segurança (`bloqueado` $\rightarrow \neg \text{acesso}$). Testamos $S \land \neg P$:
* $\neg P$ é $\neg(\text{bloqueado} \rightarrow \neg \text{acesso}) \equiv (\text{bloqueado} \land \text{acesso})$.
* Escolhendo a valoração $\nu = \{\text{admin}=\top, \text{bloqueado}=\top, \text{token}=\bot, \text{ip\_ok}=\bot, \text{acesso}=\top\}$, temos $S = \top$ e $\neg P = \top$!
* Logo $S \land \neg P$ é **SAT** — e $\nu$ é exatamente o **contraexemplo** (o caso de teste que prova o bug) [1]. Se corrigirmos o código para `(admin or (token and ip_ok)) and not bloqueado`, o motor responde **UNSAT**, provando a correção para todas as 16 combinações [1, 4].

---

## 2. Formas Normais: NNF e CNF Ingênua vs. Explosão Exponencial

Os solucionadores SAT industriais (MiniSat, Kissat, CaDiCaL) não aceitam árvores arbitrárias com $\rightarrow$, $\leftrightarrow$ e parênteses aninhados; eles exigem que toda fórmula esteja na **Forma Normal Conjuntiva (CNF)**: um grande `AND` ($\bigwedge$) de cláusulas, onde cada cláusula é um `OR` ($\bigvee$) de literais:

$$\bigwedge_{i=1}^{m} \left( \bigvee_{j=1}^{k_i} l_{i,j} \right)$$

**Como ler em português:** "A fórmula inteira é uma lista de $m$ restrições (cláusulas) que precisam ser satisfeitas simultaneamente ($\bigwedge$), e cada restrição $i$ oferece $k_i$ alternativas ligadas por 'OU' ($\bigvee$)."

### Como converter mantendo equivalência exata (Método Ingênuo)

1. **Eliminar $\leftrightarrow$ e $\rightarrow$:**
   * $(A \leftrightarrow B) \equiv (\neg A \lor B) \land (\neg B \lor A)$
   * $(A \rightarrow B) \equiv (\neg A \lor B)$
2. **Converter para NNF (*Negation Normal Form*):** empurrar toda negação $\neg$ para junto dos átomos usando De Morgan e dupla negação:
   * $\neg(A \land B) \equiv \neg A \lor \neg B$
   * $\neg(A \lor B) \equiv \neg A \land \neg B$
   * $\neg\neg A \equiv A$
3. **Distribuir $\lor$ sobre $\land$:** usar $(A \land B) \lor C \equiv (A \lor C) \land (B \lor C)$ repetidamente até nenhum $\lor$ estar acima de um $\land$.

### Passo a Passo Completo: NNF $\to$ CNF Ingênua em uma Fórmula Real

Considere a fórmula $\varphi = \neg\big((p \rightarrow q) \land (r \lor s)\big) \lor (p \land t)$. Vamos convertê-la passo a passo:

1. **Eliminar $\rightarrow$:** trocamos $(p \rightarrow q)$ por $(\neg p \lor q)$:
   $$\varphi_1 = \neg\big((\neg p \lor q) \land (r \lor s)\big) \lor (p \land t)$$
2. **Obter a NNF (empurrar $\neg$ para dentro):** aplicamos $\neg(A \land B) \equiv \neg A \lor \neg B$ no bloco esquerdo:
   $$\varphi_2 = \big(\neg(\neg p \lor q) \lor \neg(r \lor s)\big) \lor (p \land t)$$
   Aplicamos novamente De Morgan em $\neg(\neg p \lor q) \equiv (\neg\neg p \land \neg q) \equiv (p \land \neg q)$ e em $\neg(r \lor s) \equiv (\neg r \land \neg s)$:
   $$\varphi_{\text{NNF}} = \big((p \land \neg q) \lor (\neg r \land \neg s)\big) \lor (p \land t)$$
   *(Chegamos à NNF: todas as negações estão coladas diretamente aos átomos $q, r, s$.)*
3. **Distribuir $\lor$ sobre $\land$ (o gargalo!):**
   * Primeiro distribuímos $(p \land \neg q) \lor (\neg r \land \neg s)$:
     $$((p \land \neg q) \lor \neg r) \land ((p \land \neg q) \lor \neg s) \equiv (p \lor \neg r) \land (\neg q \lor \neg r) \land (p \lor \neg s) \land (\neg q \lor \neg s)$$
   * Agora temos 4 cláusulas e precisamos distribuir o termo restante $\lor (p \land t)$ sobre **cada uma** das 4 cláusulas! Como $(C \lor (p \land t)) \equiv (C \lor p) \land (C \lor t)$, as 4 cláusulas dobram para **8 cláusulas**:
     $$(p \lor \neg r \lor p) \land (p \lor \neg r \lor t) \land (\neg q \lor \neg r \lor p) \land (\neg q \lor \neg r \lor t) \land \dots$$

Percebeu o perigo? Cada vez que um `OR` encontra um `AND`, o número de cláusulas **multiplica**. Na família $\varphi_n = (x_1 \land y_1) \lor (x_2 \land y_2) \lor \dots \lor (x_n \land y_n)$, que ocupa apenas $O(n)$ caracteres na memória, a distribuição gera **$2^n$ cláusulas**! Para $n = 30$, são mais de 1 bilhão de cláusulas.

---

## 3. A Transformação de Tseitin (CNF Linear)

Em 1968, **G. S. Tseitin** mostrou como contornar essa explosão [4, 25]: em vez de distribuir $\lor$ sobre $\land$, damos um **nome de variável nova (auxiliar)** $t_i$ para cada nó interno da AST da fórmula e adicionamos pequenas cláusulas locais que dizem *"o valor de $t_i$ é igual ao resultado daquela subfórmula"*.

Isso não preserva equivalência lógica (porque agora existem variáveis $t_i$ que não existiam antes), mas preserva **equisatisfatibilidade** ($\varphi \equiv_{\text{sat}} \psi_{\text{Tseitin}}$) com crescimento estritamente **linear** $O(|\varphi|)$ [4].

### Tabela de Tradução Local por Operador

| Operador / Subfórmula | Definição do Fio Auxiliar | Cláusulas CNF Equivalentes (por quê?) |
| :--- | :--- | :--- |
| **NOT** | $t \leftrightarrow \neg a$ | $(\neg t \lor \neg a) \land (t \lor a)$ *(se $t=1 \Rightarrow a=0$; se $t=0 \Rightarrow a=1$)* |
| **AND** | $t \leftrightarrow (a \land b)$ | $(\neg t \lor a) \land (\neg t \lor b) \land (t \lor \neg a \lor \neg b)$ |
| **OR** | $t \leftrightarrow (a \lor b)$ | $(t \lor \neg a) \land (t \lor \neg b) \land (\neg t \lor a \lor b)$ |
| **IMPLIES** | $t \leftrightarrow (a \rightarrow b)$ | $(t \lor a) \land (t \lor \neg b) \land (\neg t \lor \neg a \lor b)$ |
| **XOR** | $t \leftrightarrow (a \oplus b)$ | $(\neg t \lor \neg a \lor \neg b) \land (\neg t \lor a \lor b) \land (t \lor \neg a \lor b) \land (t \lor a \lor \neg b)$ |

### Passo a Passo de Tseitin na Mesma Fórmula $\varphi$

Vamos aplicar Tseitin sobre $\varphi = \neg\big((p \rightarrow q) \land (r \lor s)\big) \lor (p \land t)$ sem fazer nenhuma distributividade! Nomeamos cada subexpressão de baixo para cima:
* $v_1 \leftrightarrow (p \rightarrow q)$ $\implies (v_1 \lor p) \land (v_1 \lor \neg q) \land (\neg v_1 \lor \neg p \lor q)$ *(3 cláusulas)*
* $v_2 \leftrightarrow (r \lor s)$ $\implies (v_2 \lor \neg r) \land (v_2 \lor \neg s) \land (\neg v_2 \lor r \lor s)$ *(3 cláusulas)*
* $v_3 \leftrightarrow (v_1 \land v_2)$ $\implies (\neg v_3 \lor v_1) \land (\neg v_3 \lor v_2) \land (v_3 \lor \neg v_1 \lor \neg v_2)$ *(3 cláusulas)*
* $v_4 \leftrightarrow \neg v_3$ $\implies (\neg v_4 \lor \neg v_3) \land (v_4 \lor v_3)$ *(2 cláusulas)*
* $v_5 \leftrightarrow (p \land t)$ $\implies (\neg v_5 \lor p) \land (\neg v_5 \lor t) \land (v_5 \lor \neg p \lor \neg t)$ *(3 cláusulas)*
* $v_6 \leftrightarrow (v_4 \lor v_5)$ $\implies (v_6 \lor \neg v_4) \land (v_6 \lor \neg v_5) \land (\neg v_6 \lor v_4 \lor v_5)$ *(3 cláusulas)*
* **Asserção raiz:** $(v_6)$ *(1 cláusula unitária exigindo que a fórmula toda seja verdadeira).*

```mermaid
flowchart TD
    V6["v6 ↔ (v4 ∨ v5) — Raiz"] --> V4["v4 ↔ ¬v3"]
    V6 --> V5["v5 ↔ (p ∧ t)"]
    V4 --> V3["v3 ↔ (v1 ∧ v2)"]
    V3 --> V1["v1 ↔ (p → q)"]
    V3 --> V2["v2 ↔ (r ∨ s)"]
    V6 -.->|"Cláusula unitária"| Root["(v6) = Verdadeiro"]
```

Total: apenas **18 cláusulas** pequenas! E se a fórmula tivesse 20 blocos `AND` ligados por `OR`, Tseitin geraria cerca de **61 cláusulas** em vez de $2^{20} = 1\,048\,576$. *(Nota: a otimização de **Plaisted–Greenbaum** observa que se uma subfórmula só aparece positivamente, basta $t \rightarrow (a \circ b)$ em vez de $\leftrightarrow$, cortando quase metade das cláusulas.)*

---

## 4. Formato DIMACS CNF e Codificador Tseitin em Python

Solucionadores SAT usam o formato texto **DIMACS CNF**: variáveis são inteiros (`1, 2, 3...`), negações são negativos (`-1, -2`), cada cláusula termina com `0`, e o cabeçalho é `p cnf <num_vars> <num_clauses>`.

Abaixo está um codificador Tseitin completo e executável em Python (suportando `Var`, `Not`, `And`, `Or`, `Implies`, `Xor`) com saída direta em DIMACS:

```python
from dataclasses import dataclass
from typing import Union

@dataclass(frozen=True)
class Var: name: str
@dataclass(frozen=True)
class Not: child: "Expr"
@dataclass(frozen=True)
class And: left: "Expr"; right: "Expr"
@dataclass(frozen=True)
class Or: left: "Expr"; right: "Expr"
@dataclass(frozen=True)
class Implies: left: "Expr"; right: "Expr"
@dataclass(frozen=True)
class Xor: left: "Expr"; right: "Expr"

Expr = Union[Var, Not, And, Or, Implies, Xor]

class TseitinEncoder:
    def __init__(self) -> None:
        self.var_ids: dict[str, int] = {}
        self.memo: dict[Expr, int] = {}
        self.next_id: int = 1
        self.clauses: list[list[int]] = []

    def _fresh(self) -> int:
        vid = self.next_id
        self.next_id += 1
        return vid

    def _encode_node(self, expr: Expr) -> int:
        if isinstance(expr, Var):
            if expr.name not in self.var_ids:
                self.var_ids[expr.name] = self._fresh()
            return self.var_ids[expr.name]
        if expr in self.memo:  # Reaproveita subfórmulas repetidas (DAG sharing)
            return self.memo[expr]
        t = self._fresh()
        if isinstance(expr, Not):
            a = self._encode_node(expr.child)
            self.clauses.extend([[-t, -a], [t, a]])
        elif isinstance(expr, And):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[-t, a], [-t, b], [t, -a, -b]])
        elif isinstance(expr, Or):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[t, -a], [t, -b], [-t, a, b]])
        elif isinstance(expr, Implies):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[t, a], [t, -b], [-t, -a, b]])
        elif isinstance(expr, Xor):
            a, b = self._encode_node(expr.left), self._encode_node(expr.right)
            self.clauses.extend([[-t, -a, -b], [-t, a, b], [t, -a, b], [t, a, -b]])
        self.memo[expr] = t
        return t

    def to_dimacs(self, expr: Expr, assert_true: bool = True) -> str:
        root = self._encode_node(expr)
        self.clauses.append([root if assert_true else -root])
        lines = [f"c Variaveis originais: {self.var_ids}",
                 f"p cnf {self.next_id - 1} {len(self.clauses)}"]
        lines.extend(" ".join(map(str, cl)) + " 0" for cl in self.clauses)
        return "\n".join(lines)

if __name__ == "__main__":
    # Testa DNF com 20 pares: (x0 ∧ y0) ∨ ... ∨ (x19 ∧ y19)
    dnf_20: Expr = And(Var("x0"), Var("y0"))
    for i in range(1, 20):
        dnf_20 = Or(dnf_20, And(Var(f"x{i}"), Var(f"y{i}")))
    enc = TseitinEncoder()
    dimacs = enc.to_dimacs(dnf_20)
    print(f"Tseitin gerou {len(enc.clauses)} clausulas (vs 2^20 = 1.048.576 na CNF ingenua)!")
    print("\n".join(dimacs.splitlines()[:8]))
```

---

## Roteiro de Laboratório

1. Converta $(p \rightarrow q) \land (q \rightarrow r) \rightarrow (p \rightarrow r)$ para CNF negada manualmente e verifique via tabela-verdade ou substituição que não existe valoração que a torne verdadeira (provando que a transitividade da implicação é uma tautologia).
2. Salve o codificador Python acima em `tseitin.py`, execute-o e compare o número de cláusulas gerado para $\varphi_{20}$ (118 cláusulas!) com o limite exponencial da CNF distribuída ($1\,048\,576$ cláusulas).
3. Adicione ao `TseitinEncoder` o caso `Iff` ($a \leftrightarrow b$) usando equivalência com `Not(Xor(a, b))` ou expandindo suas 4 cláusulas diretamente, e codifique o bug do controle de acesso da introdução verificando a saída DIMACS.

---

## Referências

* **[1]** IA159 Formal Verification Methods — Introduction (IS MUNI).
* **[4]** John Harrison — *Formal verification* (University of Cambridge).
* **[25]** *Appendix: Essential Tools & Resources — Program Synthesis* (*bit-blasting* e codificações booleanas).
