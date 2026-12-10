# 03 — Algoritmo Given Clause, Vampire (AVATAR/ALASCA) e E Prover

[Índice do Estágio](./README.md) | [Anterior: 02 — Resolução Ordenada e Cálculo de Superposição](./02-ordered-resolution-and-superposition.md) | [Próximo: 04 — Formato TPTP e Testes de Sanidade sobre Axiomas](./04-tptp-and-axiom-sanity-checks.md)

---

Ter as regras de Superposição (Módulo 02) ainda não diz ao computador **como gerenciar a busca**: após 10 segundos rodando, um provador pode ter gerado **50.000 cláusulas**. Se ele combiná-las aleatoriamente, perde a completude; se combinar primeiro apenas as menores e ignorar para sempre uma cláusula de tamanho 12 que é essencial à prova, trava para sempre; e se receber cláusulas cheias de "OU" desconexos (como $P(x) \lor Q(y) \lor R(z)$) ou desigualdades aritméticas ($\forall x.\, x > 0 \rightarrow f(x) > f(x-1)$), a superposição pura sofre explosão combinatória.

Todos os grandes ATPs modernos — **Vampire**, **E Prover** e **Prover9** — organizam o motor no algoritmo ***Given Clause***, usando indexação de termos para buscar unificações em microsegundos e, no caso do Vampire, potencializando a busca com **AVATAR** e **ALASCA** [5, 6, 17, 19].

---

## Conceitos Fundamentais e Terminologia

* **Algoritmo *Given Clause*:** Loop central de saturação que divide as cláusulas em dois conjuntos disjuntos [17, 19]:
  * ***Passive* (Não Processadas):** Cláusulas iniciais ou recém-geradas esperando sua vez de serem escolhidas.
  * ***Active* (Processadas):** Cláusulas que já foram escolhidas como *given clause* e já fizeram todas as inferências possíveis entre si.
* **Justiça (*Fairness*) — Razão Peso vs. Idade:** Se o algoritmo escolhesse *sempre* a cláusula com menos símbolos (peso sintático), uma cláusula um pouco maior necessária à refutação poderia esperar eternamente (*starvation*). Para garantir completude, os ATPs alternam as escolhas usando uma **razão peso/idade** (ex.: escolhe 5 cláusulas pelo menor peso e obrigatoriamente 1 mais antiga da fila FIFO!) [17, 19].
* **Indexação de Termos (*Term Indexing*):** Estruturas de dados em árvore (como *Discrimination Trees* e *Substitution Trees*) que permitem encontrar todas as cláusulas em *Active* que unificam com um termo dado sem percorrer todas as 100.000 cláusulas uma a uma!
* **Laço Otter vs. Laço Discount:** As duas grandes variantes de engenharia do *Given Clause* [17, 19]:
  * **Laço Otter:** Tanto *Active* quanto *Passive* entram nos índices para simplificar novas cláusulas (*forward/backward demodulation* e *subsumption*). Limpa mais redundâncias cedo, mas gasta muita RAM e CPU indexando milhões de cláusulas em *Passive* que talvez nunca sejam escolhidas.
  * **Laço Discount:** **Apenas *Active*** entra nos índices de simplificação! Cláusulas em *Passive* ficam numa fila compacta sem indexação até serem escolhidas. É muito mais rápido e econômico em problemas grandes (padrão no Vampire e E Prover).
* **Vampire:** Provador automático líder da competição **CASC** por 15 anos, desenvolvido por Andrei Voronkov e Laura Kovács [5, 17, 19].
* **AVATAR (*Advanced Vampire Architecture for Theories and Resolution*):** Integra um solucionador **SAT/SMT** ao loop de superposição para quebrar (*split*) cláusulas com partes que não compartilham variáveis — mantendo cláusulas minúsculas no motor de superposição e delegando escolhas booleanas e teorias *ground* para o SAT/SMT [6, 17].
* **ALASCA e Indução Estrutural:** Cálculo recente integrado no Vampire que combina superposição diretamente com **aritmética linear quantificada** e regras automáticas de **indução estrutural** sobre listas e naturais [6, 17].
* **E Prover:** Provador equacional de código aberto (Stephan Schulz) famoso pela modularidade e por selecionar estratégias automaticamente via aprendizado de máquina (*strategy learning*) [5, 28].
* **Prover9 / Mace4:** Dupla clássica onde o **Prover9** busca provas de primeira ordem e o **Mace4** procura **contraexemplos finitos** (modelos de tamanho $1, 2, 3, \dots$) em paralelo [5].

---

## 1. Como *Active* e *Passive* Evoluem: Laço Otter vs. Laço Discount

```mermaid
flowchart TD
    INIT["Passive = Cláusulas Iniciais; Active = {}"] --> EMPTY{"Passive vazio?"}
    EMPTY -->|"Sim"| SAT(["Saturado: Axiomas são Satisfatíveis!"])
    EMPTY -->|"Não"| PICK["Selecionar Given Clause G de Passive (Peso / Idade)"]
    PICK --> SIMP_G["Forward Simplification em G usando Active"]
    SIMP_G -->|"Redundante / Tautologia"| EMPTY
    SIMP_G -->|"Sobreviveu"| BACK["Backward Simplification em Active usando G"]
    BACK --> MOVE["Mover G para Active (indexar G!)"]
    MOVE --> GEN["Gerar Inferências (Superposição/Resolução) entre G e Active"]
    GEN --> BOT{"Gerou cláusula vazia □?"}
    BOT -->|"Sim"| UNSAT(["Refutação Concluída: Theorem!"])
    BOT -->|"Não"| PUSH["Simplificar novas cláusulas e inserir em Passive"]
    PUSH --> EMPTY
```

### Traço Passo a Passo: *Active* vs. *Passive* em Ação
Considere o conjunto inicial de 5 cláusulas em `Passive`:
* `1`: $P(a)$ (peso 2) | `2`: $\neg P(x) \lor Q(x)$ (peso 4) | `3`: $f(a) = b$ (peso 3)
* `4`: $\neg Q(a) \lor R(f(a))$ (peso 5) | `5`: $\neg R(b)$ (peso 2)

Acompanhe a evolução (selecionando por menor peso; comparando **Discount** vs. **Otter**):

| Iteração | *Given* $G$ | O que acontece no **Discount** | Diferença no **Otter** | `Active` após o passo | `Passive` após o passo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **0 (Início)** | — | Tudo começa sem indexação | Tudo indexado desde já | `{}` | `{1, 5, 3, 2, 4}` |
| **1** | `1: P(a)` | Move `1` para `Active` | Igual | `{1}` | `{5, 3, 2, 4}` |
| **2** | `5: ¬R(b)` | Sem choque com `1` | Igual | `{1, 5}` | `{3, 2, 4}` |
| **3** | `3: f(a) = b` | Move `3` para `Active`; **`4` em `Passive` fica intocada!** | **Otter** usa `3` para reescrever `4` *dentro de `Passive`* para `¬Q(a)∨R(b)` (peso cai de 5 para 4!) | `{1, 5, 3}` | `{2, 4}` (no Otter: `4'` com peso 4) |
| **4** | `2: ¬P(x)∨Q(x)` | Resolve `2` com `1` em `Active` $\implies$ gera **`6: Q(a)`** (peso 2) | Igual | `{1, 5, 3, 2}` | `{6: Q(a), 4}` |
| **5** | `6: Q(a)` | Move `6` para `Active` | Igual | `{1, 5, 3, 2, 6}` | `{4}` |
| **6** | `4: ¬Q(a)∨R(f(a))` | **Forward Demodulation** contra `3` em `Active` reescreve `4` na entrada para `¬Q(a)∨R(b)`, resolve com `6` $\to$ `R(b)`, resolve com `5` $\to$ **$\square$**! | `4'` já estava simplificada; resolve direto $\to$ **$\square$**! | — | **Refutação!** |

Note por que o **Discount** vence em grande escala: quando há 500.000 cláusulas em `Passive`, o Otter gasta 90% da memória e do tempo indexando e reescrevendo cláusulas que nunca serão escolhidas; o Discount adia a simplificação até o exato momento em que a cláusula é promovida [17, 19]!

---

## 2. O Que Exatamente Fazem AVATAR e ALASCA no Vampire

### A. Traço Completo do **AVATAR** (*Splitting* SAT/SMT)
Considere a cláusula com dois ou mais componentes sem variáveis em comum:

$$\forall x, y.\; \bigl(P(x) \lor Q(y) \lor R(a)\bigr) \;\Longleftrightarrow\; \bigl(\forall x.\, P(x)\bigr) \;\lor\; \bigl(\forall y.\, Q(y)\bigr) \;\lor\; R(a)$$

* **Como ler em português:** Dizer que "para todo $x$ e todo $y$, vale $P(x)$ ou $Q(y)$ ou $R(a)$" é logicamente idêntico a dizer que "ou $P(x)$ vale para todo $x$, ou $Q(y)$ vale para todo $y$, ou $R(a)$ é verdadeiro" — porque $x$ e $y$ não se misturam entre os literais!
* **Traço passo a passo de uma prova com AVATAR:**
  Suponha que temos também as cláusulas: $\neg P(c)$, $\neg Q(d) \lor S(d)$, $\neg S(d)$ e $\neg R(a)$.
  1. **Splitting:** AVATAR cria 3 variáveis booleanas no motor SAT interno: $b_1 \leftrightarrow \forall x.\, P(x)$, $b_2 \leftrightarrow \forall y.\, Q(y)$, $b_3 \leftrightarrow R(a)$, e entrega ao SAT a cláusula booleana $(b_1 \lor b_2 \lor b_3)$.
  2. **Ramo 1 do SAT ($b_1 = \top$):** O SAT escolhe $b_1 = \top$. O núcleo de superposição recebe **apenas a cláusula unitária $P(x) \text{ [b1]}$**!
  3. **Contradição no Ramo 1:** Superposição resolve $P(x) \text{ [b1]}$ com $\neg P(c)$ e deriva $\square \text{ [b1]}$. AVATAR envia a cláusula aprendida **`¬b1`** ao motor SAT!
  4. **Ramo 2 do SAT ($b_1 = \bot, b_2 = \top$):** O SAT faz *backjumping*, força $\neg b_1$ e escolhe $b_2 = \top$. Superposição recebe $Q(y) \text{ [b2]}$, resolve com $\neg Q(d) \lor S(d)$ e $\neg S(d)$ $\implies$ $\square \text{ [b2]}$. AVATAR aprende **`¬b2`**!
  5. **Ramo 3 do SAT ($b_3 = \top$):** O SAT propaga $b_3 = \top$ (único restante em $b_1 \lor b_2 \lor b_3$); superposição recebe $R(a) \text{ [b3]}$, choca com $\neg R(a)$ $\implies$ **`¬b3`**!
  6. **Fechamento:** O motor SAT agora tem $(b_1 \lor b_2 \lor b_3) \land \neg b_1 \land \neg b_2 \land \neg b_3 \implies$ **`UNSAT` -> Teorema Provado!** [6, 17].

*(E se for usado **AVATAR Modulo Theories** com Z3, literais ground como `x + 1 < y` ficam direto no Z3 enquanto os quantificadores rodam no Vampire [6]!)*

### B. O Que Faz **ALASCA** + Indução Estrutural no Vampire
Em problemas `tff` combinando quantificadores com aritmética linear (como provar que $\forall x : \text{Int}.\; (x \ge 0 \rightarrow f(x) \ge x)$ dado $f(0) = 0$ e $\forall x.\, f(x + 1) = f(x) + 2$), a superposição tradicional não entende `+` nem `>=`, e o E-matching trava. O módulo **ALASCA** (*Abstraction-based Linear Arithmetic Superposition Calculus*) do Vampire integra **regras de eliminação aritmética linear diretamente na superposição** e dispara automaticamente **esquemas de indução estrutural** sobre inteiros e tipos algébricos (listas, árvores) [6, 17]!

---

## 3. Exemplo Prático Executável: Vampire e E Prover

Salve o arquivo `group_inv.p` em sintaxe TPTP `fof`:

```prolog
% group_inv.p — Inverso do produto em teoria de grupos
fof(assoc, axiom,    ![X, Y, Z]: mult(mult(X, Y), Z) = mult(X, mult(Y, Z))).
fof(left_id, axiom,  ![X]: mult(e, X) = X).
fof(left_inv, axiom, ![X]: mult(inv(X), X) = e).

fof(inv_prod, conjecture, inv(mult(a, b)) = mult(inv(b), inv(a))).
```

Execução nos dois motores:
```bash
# Vampire com prova TPTP e comparativo Discount + AVATAR
vampire --proof tptp -sa discount -av on  -t 10 group_inv.p
vampire --proof tptp -sa discount -av off -t 10 group_inv.p

# E Prover com estrategia automatica e formato TSTP
eprover --auto --tstp-format --cpu-limit=10 group_inv.p
```

Saída esperada comentada do **Vampire** e do **E Prover**:
```text
# Vampire:
% SZS status Theorem for group_inv
% SZS output start Proof for group_inv
...
cnf(c42,plain,( $false ),inference(forward_demodulation,[],[c39,c41])).
% SZS output end Proof for group_inv
% Active clauses: 18 | Generated clauses: 64 | Success in time 0.004 s

# E Prover:
# Proof found!
% SZS status Theorem for group_inv
# Initial clauses    : 4
# Processed clauses  : 22
# Generated clauses  : 71
```

---

## Armadilhas Comuns

1. **Testar um ATP com uma única estratégia fixa:** Em problemas reais, use o modo portfólio (**`vampire --mode casc`** ou **`eprover --auto-schedule`**), que alterna dezenas de combinações de KBO/LPO, Otter/Discount e AVATAR em fatias curtas de tempo [17, 28].
2. **Rodar sem *timeout* (`-t` / `--cpu-limit`):** Se a conjetura for falsa, FOL pode entrar em busca infinita. Sempre defina um limite de tempo e rode **Mace4** ou `vampire --mode casc_sat` em paralelo [5, 31].
3. **Confundir `SZS status Satisfiable` com `Theorem`:** Quando há `conjecture`, o sucesso de prova é **`Theorem`** (ou **`Unsatisfiable`** em arquivos `cnf` puros).

---

## Roteiro de Laboratório (Semana 7 e Semana 8 Parte 1)

1. Instale **Vampire**, **E Prover** e **Prover9 / Mace4** [5].
2. Codifique em `fof` e resolva: unicidade do elemento neutro, unicidade do inverso, $(a \cdot b)^{-1} = b^{-1} \cdot a^{-1}$ e axiomas de reticulados.
3. Compare `Processed/Active clauses` e `Generated clauses` entre `-sa otter` e `-sa discount` no Vampire e `--auto-schedule` no E Prover [17, 19, 28].
4. Em um problema com disjunções multi-componente ou `tff` aritmético, compare o desempenho com `-av on` vs. `-av off` [6, 17].

---

## Referências

* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[6]** AVATAR Modulo Theories - EasyChair ([Paper](https://easychair.org/publications/paper/7/open))
* **[17]** The Vampire Diary - arXiv ([Paper](https://arxiv.org/html/2506.03030v3))
* **[19]** First-Order Theorem Proving and VAMPIRE (Kovács & Voronkov) ([PDF](https://www.fabiomogavero.com/teaching/articles/KV13%20-%20Kovacs,%20Voronkov%20-%20First-Order%20Theorem%20Proving%20and%20Vampire.pdf))
* **[28]** Experiments with Strategy Learning for E Prover ([PDF](https://lat.inf.tu-dresden.de/tcs-auth/proceedings/IJCAR12/proceedings/107512.pdf))
* **[30]** The Vampire Diary - ResearchGate ([Link](https://www.researchgate.net/publication/393948274_The_Vampire_Diary))
* **[31]** Automated Theorem Proving | Hey There Buddo! - Philip Zucker ([Notas](https://www.philipzucker.com/notes/Logic/automated-theorem-proving/))
