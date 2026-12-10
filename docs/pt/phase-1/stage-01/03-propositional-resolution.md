# 03 — Cálculo de Resolução Proposicional

[Índice do Estágio](./README.md) | [Anterior: 02 — Modelagem de Circuitos e Controlo](./02-circuits-and-control-modeling.md) | [Próximo: 04 — Decidibilidade e Espectro da Verificação](./04-decidability-and-verification-spectrum.md)

---

No Módulo 01 vimos que verificar se uma fórmula com 100 variáveis é UNSAT construindo a tabela-verdade inteira exigiria testar $2^{100}$ linhas — mais átomos do que existem na Terra. Contudo, se um conjunto de cláusulas contiver `p`, `¬p ∨ q` e `¬q`, um humano bate o olho e percebe a contradição em 2 segundos sem testar as outras 98 variáveis!

Como ensinar uma máquina a enxergar contradições manipulando apenas **sintaxe** (símbolos em cláusulas), sem enumerar linhas da tabela-verdade? A resposta clássica é a **Regra de Resolução** (Robinson, 1965; baseada em Davis–Putnam, 1960), o motor inferencial que sustenta tanto os solucionadores SAT modernos (CDCL) quanto os provadores automáticos de primeira ordem [18].

---

## Conceitos e Terminologia

* **Cláusula ($C$):** uma disjunção (OU lógico) de literais, tratada na prática como um conjunto sem repetições: por exemplo, $\{p, \neg q, r\}$ representa $(p \lor \neg q \lor r)$.
* **Cláusula Unitária (*Unit Clause*):** cláusula com exatamente **um** literal, como $(p)$ ou $(\neg q)$. Se ela faz parte do problema, somos forçados a tornar aquele literal verdadeiro!
* **Cláusula Vazia ($\square$ ou $\bot$):** cláusula sem nenhum literal (`0` literais). Como uma disjunção é verdadeira se *pelo menos um* de seus literais for verdadeiro, uma disjunção de zero literais é **sempre falsa** ($\bot$). Derivar $\square$ significa ter provado uma contradição absoluta.
* **Literais Complementares:** um átomo positivo $p$ e sua negação $\neg p$. Nunca podem ser verdadeiros ao mesmo tempo.
* **Resolvente:** a nova cláusula produzida quando combinamos duas cláusulas-pai eliminando um par de literais complementares.
* **Dedução Sintática ($S \vdash C$):** lê-se "a partir do conjunto de cláusulas $S$, é possível derivar a cláusula $C$ aplicando passos mecânicos de inferência". Note a diferença para $S \models C$ ("sempre que $S$ é verdadeiro semanticamente na tabela-verdade, $C$ também é verdadeiro").
* ***Soundness* (Correção):** garantia de que a regra não inventa mentiras: se $S \vdash C$, então $S \models C$.
* **Completude Refutacional:** garantia de que o método não perde nenhuma contradição: se $S$ é insatisfatível ($S \models \bot$), então existe uma sequência finita de passos que chega à cláusula vazia ($S \vdash \square$).
* **Tautologia de Cláusula:** cláusula que contém tanto $p$ quanto $\neg p$ (como $p \lor \neg p \lor q$). Como é sempre verdadeira em qualquer valoração, ela não restringe nada e pode ser descartada.
* ***Subsumption* (Subsunção):** se já temos a cláusula menor $(p)$ e também temos $(p \lor q)$, a cláusula $(p \lor q)$ é redundante (se $p$ já é obrigatório, "ou $p$ ou $q$" já é automaticamente verdadeiro) e pode ser apagada.
* **Eliminação de Literal Puro:** se um átomo $x$ só aparece positivo em todo o conjunto de cláusulas (nunca aparece $\neg x$), podemos atribuir $x = \top$ com segurança e apagar todas as cláusulas que contêm $x$.

---

## 1. A Regra de Resolução e sua Justificativa Semântica

Dadas duas cláusulas que possuem um par complementar $p$ e $\neg p$, escrevemos a regra de inferência em forma de fração (acima da barra estão as premissas; abaixo está a conclusão):

$$\frac{C_1 \lor p \qquad C_2 \lor \neg p}{C_1 \lor C_2} \quad (\text{Resolução sobre } p)$$

**Como ler em português:** "Se sabemos que ($C_1$ ou $p$) é verdadeiro, e também sabemos que ($C_2$ ou não-$p$) é verdadeiro, então obrigatoriamente ($C_1$ ou $C_2$) tem que ser verdadeiro."

**Exemplo concreto pequeno:**
Se temos $(\neg \text{chove} \lor \text{molhado})$ e $(\text{chove} \lor \text{frio})$, resolvemos sobre `chove` (que aparece negado na 1.ª e positivo na 2.ª) e concluímos $(\text{molhado} \lor \text{frio})$.

### Por que a regra é *Sound* (nunca mente)?
Tome qualquer valoração $\nu$ que satisfaça ambas as premissas:
* **Caso 1:** se $\nu(p) = \top$, então $\nu(\neg p) = \bot$. Para a segunda premissa $(C_2 \lor \neg p)$ ser verdadeira, $C_2$ **tem** que ser verdadeiro!
* **Caso 2:** se $\nu(p) = \bot$, então para a primeira premissa $(C_1 \lor p)$ ser verdadeira, $C_1$ **tem** que ser verdadeiro!
Em qualquer um dos dois casos possíveis para $p$, pelo menos $C_1$ ou $C_2$ é verdadeiro — logo $(C_1 \lor C_2)$ é sempre verdadeiro.

### Erro Fatal: Por que NUNCA se pode resolver 2 literais de uma vez!
Considere as duas cláusulas $A = (p \lor q)$ e $B = (\neg p \lor \neg q)$. Um erro muito comum de iniciantes é olhar para $p / \neg p$ e $q / \neg q$ e tentar cortar **os dois pares juntos** para concluir a cláusula vazia $\square$!

Isso é **inválido**: o conjunto $\{(p \lor q), (\neg p \lor \neg q)\}$ é claramente **SAT** (basta escolher $p = \top$ e $q = \bot$, que torna ambas verdadeiras!). A regra permite eliminar **exatamente um** par complementar por passo:
* Se resolvermos sobre $p$, sobra $(q \lor \neg q)$ — uma tautologia inútil!
* Se resolvermos sobre $q$, sobra $(p \lor \neg p)$ — outra tautologia inútil!
Nunca derivamos $\square$, exatamente como deveria ser.

---

## 2. Múltiplas Derivações Passo a Passo

### Exemplo A: Refutação Linear (Política de Segurança / Implicações)
Queremos provar que das hipóteses $\{p \rightarrow q,\; q \rightarrow r,\; p\}$ segue necessariamente $r$. Negamos a tese ($\neg r$) e convertemos tudo para CNF:
* $C_1: (\neg p \lor q)$
* $C_2: (\neg q \lor r)$
* $C_3: (p)$
* $C_4: (\neg r)$ *(negação do que queremos provar)*

Passos de resolução:
1. Resolvemos $C_1: (\neg p \lor q)$ com $C_3: (p)$ sobre $p \implies R_1: (q)$.
2. Resolvemos $R_1: (q)$ com $C_2: (\neg q \lor r)$ sobre $q \implies R_2: (r)$.
3. Resolvemos $R_2: (r)$ com $C_4: (\neg r)$ sobre $r \implies \square$ *(Cláusula Vazia!)*.

```mermaid
flowchart TD
    C1["C1: ¬p ∨ q"] --> R1["R1: q (sobre p)"]
    C3["C3: p"] --> R1
    R1 --> R2["R2: r (sobre q)"]
    C2["C2: ¬q ∨ r"] --> R2
    R2 --> Bot["⊥ Cláusula Vazia (sobre r)"]
    C4["C4: ¬r"] --> Bot
```

Atingir $\square$ prova que $\{C_1, C_2, C_3, C_4\}$ é UNSAT, portanto $\{p \rightarrow q, q \rightarrow r, p\} \models r$ [18].

### Exemplo B: Onde a Resolução Unitária Falha (e a Geral Vence)
A **Resolução Unitária** exige que pelo menos uma das duas cláusulas-pai seja unitária (tamanho 1). Ela é muito rápida (base da *Boolean Constraint Propagation* / BCP nos motores SAT), mas **não é completa**. Veja esta fórmula clássica sem nenhuma cláusula unitária:

$$S = \big\{\; C_1: (p \lor q),\quad C_2: (p \lor \neg q),\quad C_3: (\neg p \lor q),\quad C_4: (\neg p \lor \neg q) \;\big\}$$

| Passo | Cláusulas-Pai | Átomo Resolvido | Resolvente Gerada | Observação |
| :---: | :--- | :---: | :--- | :--- |
| **1** | $C_1: (p \lor q)$ e $C_2: (p \lor \neg q)$ | $q$ | $R_1: (p)$ | Resolução unitária **não** podia dar este passo! |
| **2** | $C_3: (\neg p \lor q)$ e $C_4: (\neg p \lor \neg q)$ | $q$ | $R_2: (\neg p)$ | Elimina duplicatas ($\neg p \lor \neg p = \neg p$) |
| **3** | $R_1: (p)$ e $R_2: (\neg p)$ | $p$ | **$\square$ (Vazia)** | Contradição completa: $S$ é UNSAT! |

### Exemplo C: Como o CDCL Aprende Cláusulas usando Resolução
Para conectar a teoria ao funcionamento real de solucionadores SAT modernos (Estágio 03), suponha que um motor CDCL está analisando as cláusulas:
* $C_1: (\neg a \lor \neg b \lor c)$
* $C_2: (\neg c \lor d)$
* $C_3: (\neg c \lor \neg d)$

Ao tentar chutar $a = \top$ e $b = \top$, o motor deduz em cascata $c = \top$ (por $C_1$), depois $d = \top$ (por $C_2$) e bate num conflito com $C_3$ ($\neg d$)! O que o CDCL faz para nunca mais repetir esse erro? Ele aplica **resolução de trás para frente** sobre o conflito:
1. Resolve $C_2: (\neg c \lor d)$ com $C_3: (\neg c \lor \neg d)$ sobre $d \implies R_1: (\neg c)$.
2. Resolve $C_1: (\neg a \lor \neg b \lor c)$ com $R_1: (\neg c)$ sobre $c \implies R_2: (\neg a \lor \neg b)$.
Essa nova cláusula $(\neg a \lor \neg b)$ é a **cláusula aprendida** (*learned clause*): ela registra para o resto da busca que "$a$ e $b$ nunca podem ser ambos verdadeiros ao mesmo tempo" [18]!

### Exemplo D: Verificando uma Política de Firewall por Refutação
Imagine uma regra de roteador com 4 cláusulas:
1. $F_1: (\neg \text{externo} \lor \neg \text{porta\_22} \lor \text{bloqueado})$ *(tráfego externo na porta 22 deve ser bloqueado)*
2. $F_2: (\neg \text{bloqueado} \lor \neg \text{aceito})$ *(pacote bloqueado nunca é aceito)*
3. $F_3: (\text{externo})$ *(pacote veio de fora)*
4. $F_4: (\text{porta\_22})$ *(pacote pede porta 22)*
Queremos provar que `¬aceito` é obrigatório, então adicionamos a negação $F_5: (\text{aceito})$ e resolvemos:
* Passo 1: $F_1$ com $F_3$ (sobre `externo`) $\implies R_1: (\neg \text{porta\_22} \lor \text{bloqueado})$.
* Passo 2: $R_1$ com $F_4$ (sobre `porta_22`) $\implies R_2: (\text{bloqueado})$.
* Passo 3: $R_2$ com $F_2$ (sobre `bloqueado`) $\implies R_3: (\neg \text{aceito})$.
* Passo 4: $R_3$ com $F_5$ (sobre `aceito`) $\implies \square$! Política **provada**!

### Certificados de Prova (DRAT / LRAT) — Como Confiar num Solucionador SAT?
Se um solucionador SAT complexo (com dezenas de milhares de linhas em C++) responde `UNSAT` para um circuito crítico da aviação, como sabemos que não havia um bug no próprio solucionador? Os motores modernos emitem um **certificado de prova** (formato **DRAT** ou **LRAT**), que nada mais é do que o registro passo a passo da cadeia de resoluções e eliminação de cláusulas redundantes! Um pequeno programa independente e simples (verificador de certificados) confere cada passo da cadeia até $\square$ em tempo polinomial [18].

---

## 3. Otimizações de Busca: Tautologias e *Subsumption*

Se aplicarmos a resolução cegamente sobre pares de cláusulas, o número de cláusulas cresce de forma descontrolada. Duas regras de poda mantêm o conjunto limpo **sem perder completude**:
1. **Descarte de Tautologias:** se um resolvente contiver $x$ e $\neg x$ ao mesmo tempo (como $p \lor \neg p \lor q$), ele é sempre verdadeiro e nunca ajuda a derivar $\square$ — descarte imediatamente.
2. ***Subsumption* (Subsunção):** se temos $C = (p)$ e $D = (p \lor q)$, dizemos que $C \subseteq D$ ("$C$ subsume $D$"). Qualquer valoração que satisfaça $C$ já satisfaz $D$ automaticamente, logo podemos apagar $D$ da memória! Em termos de prova, $C$ é mais forte e gera resolventes menores mais rápido.
   * *Exemplo concreto:* imagine que sua base tem $\{(p),\; (p \lor q \lor r),\; (\neg p \lor s)\}$. Sem subsunção, o motor perderia tempo resolvendo $(p \lor q \lor r)$ com $(\neg p \lor s)$ para gerar $(q \lor r \lor s)$ — que é inútil! Com subsunção, $(p)$ apaga $(p \lor q \lor r)$ na hora, sobrando apenas $(p)$ e $(\neg p \lor s)$, que geram $(s)$ em 1 passo.
3. **Eliminação de Literal Puro:** se uma variável $z$ só aparece positiva (nunca aparece $\neg z$) em todo o conjunto de cláusulas, qualquer cláusula contendo $z$ pode ser satisfeita simplesmente fixando $z = \top$, removendo essas cláusulas sem afetar a satisfatibilidade do restante.

---

## 4. Princípio da Casa dos Pombos ($PHP_2^3$) Passo a Passo + Python

Embora a resolução seja **refutacionalmente completa** na lógica proposicional, **Haken (1985)** provou que existem fórmulas simples cuja menor prova por resolução tem tamanho exponencial: o **Princípio da Casa dos Pombos** ($PHP_n^{n+1}$), que afirma *"é impossível colocar $n+1$ pombos em $n$ casas sem que dois pombos dividam uma casa"*.

Para **$PHP_2^3$** (3 pombos $0, 1, 2$ em 2 casas $0, 1$), criamos variáveis $p_{i,j}$ significando *"o pombo $i$ está na casa $j$"* (6 variáveis no total):
1. **Cada pombo $i$ tem casa** (3 cláusulas):
   $A_0: (p_{0,0} \lor p_{0,1}),\quad A_1: (p_{1,0} \lor p_{1,1}),\quad A_2: (p_{2,0} \lor p_{2,1})$
2. **Nenhuma casa $j$ abriga dois pombos** (6 cláusulas):
   $B_{01,0}: (\neg p_{0,0} \lor \neg p_{1,0}),\quad B_{02,0}: (\neg p_{0,0} \lor \neg p_{2,0}),\quad B_{12,0}: (\neg p_{1,0} \lor \neg p_{2,0})$
   $B_{01,1}: (\neg p_{0,1} \lor \neg p_{1,1}),\quad B_{02,1}: (\neg p_{0,1} \lor \neg p_{2,1}),\quad B_{12,1}: (\neg p_{1,1} \lor \neg p_{2,1})$

Veja os primeiros passos concretos reduzindo os 3 pombos à contradição:
* Passo 1: $A_0$ com $B_{01,0}$ (sobre $p_{0,0}$) $\implies R_1: (p_{0,1} \lor \neg p_{1,0})$ *"ou o pombo 0 está na casa 1, ou o pombo 1 não está na casa 0"*.
* Passo 2: $A_1$ com $B_{01,1}$ (sobre $p_{1,1}$) $\implies R_2: (p_{1,0} \lor \neg p_{0,1})$.
* Passo 3: $R_1$ com $B_{02,1}$ (sobre $p_{0,1}$) $\implies R_3: (\neg p_{1,0} \lor \neg p_{2,1})$.
* Passo 4: $A_2$ com $B_{12,0}$ (sobre $p_{2,0}$) $\implies R_4: (p_{2,1} \lor \neg p_{1,0})$.
* Passo 5: $R_3$ com $R_4$ (sobre $p_{2,1}$) $\implies R_5: (\neg p_{1,0})$ *(força o pombo 1 fora da casa 0!)*. Combinando $(\neg p_{1,0})$ com $A_1$ obtemos $(p_{1,1})$ — e daí em cascata os pombos 0 e 2 colidem na casa 1 até derivar $\square$!

### Por que a Mesma Regra Fica Rápida em SMT? (Resolução vs. Aritmética)
Compare o custo de provar que $N+1$ pombos não cabem em $N$ casas conforme $N$ cresce:

| Instância | Variáveis Booleanas | Cláusulas CNF | Passos em Resolução Pura | Passos em SMT (Contagem Linear) |
| :--- | :---: | :---: | :---: | :---: |
| **$PHP_2^3$** | 6 | 9 | Centenas (~400 testados) | 1 ($1+1+1 \le 2 \Rightarrow \bot$) |
| **$PHP_3^4$** | 12 | 22 | Milhares | 1 ($1+1+1+1 \le 3 \Rightarrow \bot$) |
| **$PHP_{15}^{16}$** | 240 | 1.816 | **Exponencial** (trava por horas!) | **Milissegundos** |

Essa tabela mostra o limite exato da lógica proposicional pura: quando o problema envolve **contagem ou aritmética inteira**, resolução proposicional precisa re-descobrir a aritmética no braço usando combinações de bits — motivando o salto para teorias SMT na Fase 2 [4, 18].

Abaixo está um resolvedor proposicional completo em Python (com remoção de tautologias e *subsumption*) que refuta $PHP_2^3$ automaticamente:

```python
from itertools import combinations

Clause = frozenset[int]  # Literais inteiros estilo DIMACS: p > 0, ¬p < 0

def is_tautology(c: Clause) -> bool:
    return any(-lit in c for lit in c)

def resolve_pair(c1: Clause, c2: Clause) -> list[Clause]:
    resolvents: list[Clause] = []
    for lit in c1:
        if -lit in c2:
            # Remove apenas UM par complementar por vez
            res = (c1 - {lit}) | (c2 - {-lit})
            if not is_tautology(res):
                resolvents.append(frozenset(res))
    return resolvents

def add_with_subsumption(clauses: set[Clause], new_c: Clause) -> bool:
    if any(existing <= new_c for existing in clauses):
        return False  # Ja existe clausula mais forte (subconjunto)
    clauses -= {existing for existing in clauses if new_c < existing}
    clauses.add(new_c)
    return True

def resolution_refute(initial: list[Clause]) -> tuple[bool, int]:
    clauses: set[Clause] = set()
    for c in initial:
        if not is_tautology(c):
            add_with_subsumption(clauses, c)
    steps = 0
    while True:
        new_resolvents: set[Clause] = set()
        current = sorted(clauses, key=len)  # Prioriza clausulas curtas
        for c1, c2 in combinations(current, 2):
            for res in resolve_pair(c1, c2):
                steps += 1
                if len(res) == 0:  # Derivou clausula vazia!
                    return True, steps
                new_resolvents.add(res)
        added = sum(add_with_subsumption(clauses, r) for r in new_resolvents)
        if added == 0:
            return False, steps  # Saturacao sem contradicao -> SAT

def build_php(pigeons: int, holes: int) -> list[Clause]:
    var = lambda p, h: p * holes + h + 1
    cls = [frozenset(var(p, h) for h in range(holes)) for p in range(pigeons)]
    for h in range(holes):
        for p1, p2 in combinations(range(pigeons), 2):
            cls.append(frozenset({-var(p1, h), -var(p2, h)}))
    return cls

if __name__ == "__main__":
    unsat_ex, s1 = resolution_refute([
        frozenset({1, 2}), frozenset({1, -2}),
        frozenset({-1, 2}), frozenset({-1, -2}),
    ])
    print(f"Exemplo B (sem unitarias): UNSAT={unsat_ex}, resolventes testados={s1}")
    unsat_php, s2 = resolution_refute(build_php(pigeons=3, holes=2))
    print(f"PHP_2^3 (3 pombos em 2 casas): UNSAT={unsat_php}, resolventes testados={s2}")
```

Se você tentar rodar `build_php(5, 4)` nesse algoritmo puro de saturação em amplitude, verá rapidamente o número de cláusulas explodir — motivando tanto o aprendizado direcionado por conflitos (CDCL) quanto as teorias aritméticas em SMT (onde $5 > 4$ é resolvido em $O(1)$) [4, 18].

---

## Roteiro de Laboratório

1. Desenhe em papel o grafo (DAG) da refutação completa para o Exemplo B: $\{(p \lor q), (p \lor \neg q), (\neg p \lor q), (\neg p \lor \neg q)\}$.
2. Verifique manualmente qual passo falha quando tentamos aplicar **apenas resolução unitária** no Exemplo B, e contraste com a resolução geral.
3. Execute o código Python acima para $PHP_2^3$ e $PHP_3^4$, registrando quantos resolventes foram gerados até encontrar $\square$.
4. Desative temporariamente a chamada `add_with_subsumption` (substituindo por `clauses.add`) e observe quantas cláusulas a mais são testadas antes de achar $\square$ em $PHP_2^3$.
5. Estenda a função `resolution_refute` para devolver também o **rastro da prova** (um dicionário `parent[res] = (c1, c2)`) e reconstrua apenas os passos necessários para chegar à cláusula vazia $\square$.

---

## Referências

* **[4]** John Harrison — *Formal verification* (University of Cambridge).
* **[18]** *Automated Reasoning* — Stanford Encyclopedia of Philosophy (resolução e dedução automática).
