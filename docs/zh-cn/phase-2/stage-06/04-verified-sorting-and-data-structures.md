# 04 — 实践里程碑：经验证排序算法与数据结构

[关卡目录](./README.md) | [上一篇：03 — 策略语言、内嵌自动化与 ATP/SMT 桥梁](./03-tactics-and-automation-bridges.md) | [下一阶段：关卡 07 — 迁移系统与时序逻辑 →](../../phase-3/stage-07/README.md)

---

假设你实现了 `sort(xs)` 并形式化证明了 `Sorted (sort xs)`（“返回的列表按非递减序排列”）。工程主管在评审你的代码时却发现了一个既荒诞又灾难性的漏洞：一个完全错误的空实现 `def sort_fake (xs : List Nat) := []` **竟然能 100% 满足定理 `Sorted []`**！

为了保证排序算法真正有效——既不丢弃元素、不复制数字，也不凭空捏造数据——我们需要由**两条独立性质构成的完整规约**：`Sorted` **与** `Permutation` [24]。这正是**第二阶段最终里程碑（第 12 周）**：在 **Lean 4** 或 **Rocq** 中，不使用任何 `sorry` / `Admitted` 或额外公理，完成一个排序算法（*插入排序*或*归并排序*）或一棵二叉搜索树（BST）的完整形式化正确性证明 [24]。

---

## 核心概念与术语

* **排序的完整规约（`Sorted` + `Permutation`）：** 对任意 `sort : List Nat → List Nat` 与任意输入列表 `xs`：
  1. **有序性（`Sorted (sort xs)`）：** 每一对相邻元素均满足非递减序（$x \le y$）。
  2. **排列保持（`Perm xs (sort xs)`）：** 输出包含与输入 `xs` 完全相同的元素及完全相同的重数（多重集保持不变）[24]。
* **归纳谓词（`inductive` / `Inductive`）：** 与其用塞满 `if` 语句的布尔函数定义“已排序”，不如通过列出其逻辑构造规则（`nil`、`single`、`cons`）来定义该性质。这能解锁**基于证明推导的归纳**（*rule induction*），使分情况讨论变得异常清晰 [20, 24]。
* **表示不变式（*Representation Invariant*）：** 定义数据结构何时合法的内部结构性质（例如在 BST 中，左子树的所有键均小于根节点且右子树的所有键均大于根节点），每个公开操作必须在入口处假设它、并在出口处保持它 [24]。
* **良基归纳（`termination_by`）：** *插入排序*按构造子 `x :: xs` 进行结构递归（每次严格缩短 1 个元素），而像*归并排序*这样对半切分的算法则需要通过显式递减度量（`xs.length`）来证明终止性。

---

## 1. `Sorted` 与 `Perm` 的形式化解剖

遵循 *Software Foundations* 第 3 卷 *Verified Functional Algorithms* [24]，我们用三条规则定义 `Sorted`：

$$\frac{}{\text{Sorted}([])} \qquad \frac{}{\text{Sorted}([x])} \qquad \frac{x \le y \qquad \text{Sorted}(y :: l)}{\text{Sorted}(x :: y :: l)}$$

* **通俗读法：**
  1. 空列表 `[]` 是有序的。
  2. 任意单元素列表 `[x]` 是有序的。
  3. 若 $x \le y$ **且**列表 `y :: l` 已经有序，则将 `x` 放到最前面得到的 `x :: y :: l` 也是有序的。
* **具体示例：** 对于 `[1, 3, 5]`：`[5]` 是 `Sorted.single 5`；因 $3 \le 5$，`[3, 5]` 是 `Sorted.cons`；因 $1 \le 3$，`[1, 3, 5]` 是 `Sorted.cons`！

再用四条规则定义 `Perm`（$\approx$，“是……的排列”）：

$$\frac{}{[] \approx []} \qquad \frac{l_1 \approx l_2}{x :: l_1 \approx x :: l_2} \qquad \frac{}{x :: y :: l \approx y :: x :: l} \qquad \frac{l_1 \approx l_2 \quad l_2 \approx l_3}{l_1 \approx l_3}$$

* **通俗读法：**
  1. `[]` 是 `[]` 的排列。
  2. 若 `l₁` 是 `l₂` 的排列，在两者头部同时添加相同的 `x` 仍保持排列关系（`skip`）。
  3. 交换头部前两个相邻元素 `x` 与 `y` 保持排列关系（`swap`）。
  4. 传递性（`trans`）：若 `l₁ ≈ l₂` 且 `l₂ ≈ l₃`，则 `l₁ ≈ l₃`。
* **具体示例：** `[3, 1, 2]` $\approx$ `[1, 3, 2]`（由头部 `swap`），且 `[1, 3, 2]` $\approx$ `[1, 2, 3]`（由 `skip 1` 接 `swap 3 2`）；因此由 `trans` 得 `[3, 1, 2] ≈ [1, 2, 3]`！

```mermaid
flowchart LR
    IN["输入列表 xs"] --> SORT["插入排序（insert + isort）"]
    SORT --> OUT["输出列表（isort xs）"]
    OUT --> P1["定理 1：Sorted (isort xs)"]
    IN & OUT --> P2["定理 2：Perm xs (isort xs)"]
    P1 & P2 -->|"零 sorry / 零 Admitted"| THM["完整功能正确性（isort_correct）"]
```

---

## 2. 带注释的分步证明：Lean 4 中的*插入排序*（零 `sorry`）

下面是**自包含**的完整 **Lean 4** 模块（无需任何外部包即可直接编译！）[20]。请逐步阅读注释——尤其是 `insert_sorted` 中的关键分支，那里我们需要判断当 `x > y` 时 `insert x (y :: z :: ys)` 的新表头究竟是谁：

```lean
-- Predicado indutivo: lista ordenada em ordem nao-decrescente
inductive Sorted : List Nat → Prop where
  | nil : Sorted []
  | single (x : Nat) : Sorted [x]
  | cons {x y : Nat} {xs : List Nat} : x ≤ y → Sorted (y :: xs) → Sorted (x :: y :: xs)

-- Relacao indutiva de permutacao
inductive Perm : List Nat → List Nat → Prop where
  | nil : Perm [] []
  | skip (x : Nat) {l l' : List Nat} : Perm l l' → Perm (x :: l) (x :: l')
  | swap (x y : Nat) (l : List Nat) : Perm (x :: y :: l) (y :: x :: l)
  | trans {l₁ l₂ l₃ : List Nat} : Perm l₁ l₂ → Perm l₂ l₃ → Perm l₁ l₃

-- Lema basico: toda lista e permutacao de si mesma (reflexividade)
theorem perm_refl (l : List Nat) : Perm l l := by
  induction l with
  | nil => exact Perm.nil
  | cons x xs ih => exact Perm.skip x ih

-- Implementacao pura do Insertion Sort
def insert (x : Nat) : List Nat → List Nat
  | [] => [x]
  | y :: ys => if x ≤ y then x :: y :: ys else y :: insert x ys

def isort : List Nat → List Nat
  | [] => []
  | x :: xs => insert x (isort xs)

-- Lema 1: Inserir x numa lista ja ordenada preserva a ordenacao
theorem insert_sorted (x : Nat) {xs : List Nat} (h : Sorted xs) :
    Sorted (insert x xs) := by
  -- Inducao na DERIVACAO de Sorted (rule induction!)
  induction h with
  | nil =>
    -- insert x [] = [x], que e Sorted.single x
    exact Sorted.single x
  | single y =>
    simp [insert]
    split
    · next hxy => exact Sorted.cons hxy (Sorted.single y)        -- Caso x <= y: [x, y]
    · next hxy =>
      have hyx : y ≤ x := Nat.le_of_not_ge hxy                  -- Caso x > y: y <= x -> [y, x]
      exact Sorted.cons hyx (Sorted.single x)
  | @cons y z ys hyz hsorted ih =>
    simp [insert]
    split
    · next hxy =>
      -- x <= y e (y :: z :: ys) ja esta ordenada -> x :: y :: z :: ys esta ordenada!
      exact Sorted.cons hxy (Sorted.cons hyz hsorted)
    · next hxy =>
      -- x > y: insert x entra recursivamente em (z :: ys), gerando y :: insert x (z :: ys).
      -- Precisamos saber quem e a nova cabeca de insert x (z :: ys): x ou z?
      have hyx : y ≤ x := Nat.le_of_not_ge hxy
      cases ys with
      | nil =>
        -- Aqui insert x [z] produz [x, z] (se x <= z) ou [z, x] (se x > z)
        simp [insert] at ih ⊢
        split at ih <;> split
        · next hxz _ => exact Sorted.cons hyx ih     -- cabeca e x, e sabemos y <= x
        · contradiction
        · contradiction
        · next _ _ => exact Sorted.cons hyz ih       -- cabeca e z, e sabemos y <= z
      | cons w ws =>
        -- Aqui insert x (z :: w :: ws) produz (x :: ...) ou (z :: ...), ambos com y <= cabeca
        simp [insert] at ih ⊢
        split
        · exact Sorted.cons hyx ih
        · exact Sorted.cons hyz ih

-- Teorema 1: isort sempre devolve uma lista ordenada
theorem isort_sorted (xs : List Nat) : Sorted (isort xs) := by
  induction xs with
  | nil => exact Sorted.nil
  | cons x xs ih => exact insert_sorted x ih

-- Lema 2: insert x xs e uma permutacao de (x :: xs)
theorem insert_perm (x : Nat) (xs : List Nat) : Perm (x :: xs) (insert x xs) := by
  induction xs with
  | nil => exact perm_refl [x]
  | cons y ys ih =>
    simp [insert]
    split
    · exact perm_refl (x :: y :: ys)                  -- Se x <= y, nao moveu nada!
    · -- Se x > y, trocamos x e y na cabeca (swap) e aplicamos skip y com a HI!
      apply Perm.trans (Perm.swap x y ys)
      exact Perm.skip y ih

-- Teorema 2: isort sempre devolve uma permutacao exata da entrada
theorem isort_perm (xs : List Nat) : Perm xs (isort xs) := by
  induction xs with
  | nil => exact Perm.nil
  | cons x xs ih =>
    simp [isort]
    -- Passo 1: x :: xs ~ x :: isort xs (via skip x ih)
    -- Passo 2: x :: isort xs ~ insert x (isort xs) (via insert_perm)
    apply Perm.trans (Perm.skip x ih)
    exact insert_perm x (isort xs)

-- Marco Final: Especificacao Conjunta Completa
theorem isort_correct (xs : List Nat) :
    Sorted (isort xs) ∧ Perm xs (isort xs) :=
  ⟨isort_sorted xs, isort_perm xs⟩

-- Auditoria de TCB: deve confirmar zero sorryAx e zero axiomas customizados!
#print axioms isort_correct
```

运行 `lean insertion_sort.lean` 的预期输出：
```text
'isort_correct' does not depend on any axioms
```

---

## 3. Rocq 中的完整等价证明（*Software Foundations* 第 3 卷）

在 Rocq 中，使用 `Coq.Sorting.Permutation` 与 `lia` [24]：

```coq
Require Import Coq.Lists.List Coq.Sorting.Permutation Coq.Arith.PeanoNat Coq.micromega.Lia.
Import ListNotations.

Inductive sorted : list nat -> Prop :=
  | sorted_nil : sorted []
  | sorted_1 : forall x, sorted [x]
  | sorted_cons : forall x y l, x <= y -> sorted (y :: l) -> sorted (x :: y :: l).

Fixpoint insert (i : nat) (l : list nat) : list nat :=
  match l with
  | [] => [i]
  | h :: t => if i <=? h then i :: h :: t else h :: insert i t
  end.

Fixpoint sort (l : list nat) : list nat :=
  match l with
  | [] => []
  | h :: t => insert h (sort t)
  end.

Lemma insert_sorted : forall a l, sorted l -> sorted (insert a l).
Proof.
  intros a l H. induction H; simpl.
  - constructor.
  - destruct (Nat.leb_spec a x); constructor; try lia; constructor.
  - destruct (Nat.leb_spec a x).
    + constructor; [lia | constructor; assumption].
    + destruct l as [| z l']; simpl in *.
      * destruct (Nat.leb_spec a y); constructor; try lia; assumption.
      * destruct (Nat.leb_spec a y); constructor; try lia; assumption.
Qed.

Theorem sort_sorted : forall l, sorted (sort l).
Proof.
  induction l; simpl; [constructor | apply insert_sorted; assumption].
Qed.

Lemma insert_perm : forall x l, Permutation (x :: l) (insert x l).
Proof.
  intros x l. induction l as [| y ys IH]; simpl.
  - apply Permutation_refl.
  - destruct (x <=? y).
    + apply Permutation_refl.
    + eapply perm_trans; [apply perm_swap | apply perm_skip; exact IH].
Qed.

Theorem sort_perm : forall l, Permutation l (sort l).
Proof.
  induction l as [| x xs IH]; simpl.
  - apply Permutation_refl.
  - eapply perm_trans; [apply perm_skip; exact IH | apply insert_perm].
Qed.

Theorem insertion_sort_correct : forall l,
  sorted (sort l) /\ Permutation l (sort l).
Proof.
  intro l. split; [apply sort_sorted | apply sort_perm].
Qed.

Print Assumptions insertion_sort_correct.
(* Saída esperada: Closed under the global context *)
```

---

## 4. 替代里程碑路线：经验证的二叉搜索树（BST）

如果你选择**函数式数据结构**路线（*Software Foundations* 第 3 卷中的 *SearchTree.v* [24]）：
1. 定义 `Tree V := leaf | node (left : Tree V) (k : Nat) (v : V) (right : Tree V)`。
2. 定义**表示不变式** `BST : Tree V → Prop`：每个节点 `node l k v r` 满足 `ForallT (fun k' _ => k' < k) l`、`ForallT (fun k' _ => k < k') r`、`BST l` 与 `BST r`。
3. 实现 `lookup`、`insert` 与 `elements`（中序遍历 *in-order*）。
4. 在不使用 `sorry`/`Admitted` 的前提下证明：
   * `insert_BST`：`BST t → BST (insert k v t)`。
   * `lookup_insert_eq` 与 `lookup_insert_neq`：`BST t → lookup k (insert k v t) = some v`，且对 `k' ≠ k` 保持原值。
   * `elements_sorted`：`BST t → Sorted (keys (elements t))`。

---

## 常见陷阱

1. **只证 `Sorted` 而忘记 `Permutation`：** 没有 `Perm`，一个直接丢弃所有输入元素的函数也能通过全部证明 [24]！
2. **过早将 `Sorted` 定义为布尔函数 `is_sorted : List Nat → Bool`：** 在 ITP 中，归纳定义（`nil`/`single`/`cons`）让基于证明推导的归纳远比在证明里拆解 `if ... && ...` 表达式自然得多（尽管之后你可以通过布尔反射证明 `is_sorted xs = true ↔ Sorted xs`！）。
3. **在某条引理里留下隐藏的 `sorry`/`Admitted`：** 编辑器此时不会报红错，但 `#print axioms` 会暴露出 `sorryAx`。交付前务必在命令行用 `lean` 或 `coqc` 审计最终文件。
4. **不写 `termination_by` 就尝试验证 `Merge Sort`：** 与*插入排序*不同，`mergeSort` 并不是对尾部 `xs` 做结构递归——它需要定义显式度量函数（Lean 4 中的 `termination_by xs.length`），并证明 `split` 严格缩短列表长度。

---

## 实验指导（第 12 周 — 第二阶段最终里程碑）

1. 在零缺口（`sorry`/`Admitted`）且零额外公理的前提下完成以下任一选项 [24]：
   * **选项 A：** *插入排序*（或*归并排序*），同时证明 `Sorted` + `Permutation`。
   * **选项 B：** 二叉搜索树（`BST`），证明 `insert_BST`、`lookup_insert_eq/neq` 与 `elements_sorted`。
2. 在命令行验证编译通过（`lean insertion_sort.lean` / `lake build` 或 `coqc insertion_sort.v`），并通过 `#print axioms` / `Print Assumptions` 确认 TCB 纯净 [20, 24]。
3. **通往第三阶段的桥梁：** 撰写一段简明综述，对比**第二阶段**的四个层次（SAT/SMT $\to$ ATP $\to$ *Auto-Active* $\to$ ITP），并指出哪类系统（异步并发与分布式协议）更适合在**第三阶段（关卡 07）**中采用**模型检测（Model Checking）**进行全自动验证 [1, 5]。

---

## 参考文献

* **[1]** IA159 Formal Verification Methods - Introduction - IS MUNI ([PDF](https://is.muni.cz/el/fi/jaro2018/IA159/um/01_intro.pdf?stahnout=1;dk%3DeqQQqZ1V))
* **[5]** hohieuai/awesome-formal-verification - GitHub ([Repo](https://github.com/hohieuai/awesome-formal-verification))
* **[20]** Theorem Proving in Lean 4 ([Livro](https://leanprover.github.io/theorem_proving_in_lean4/))
* **[24]** Software Foundations (Pierce et al.) ([Série](https://softwarefoundations.cis.upenn.edu/))
* **[36]** Next Steps - Functional Programming in Lean ([Livro](https://lean-lang.org/functional_programming_in_lean/Next-Steps/))
* **[37]** Rocq Books ([Lista](https://rocq-prover.org/books))
