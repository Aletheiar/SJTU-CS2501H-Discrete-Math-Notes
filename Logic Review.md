# 逻辑复习总结 Logic Review

依据：`Notes 3.30.pdf`, `Notes 4.13.pdf`, `Notes 4.20.pdf`, `Notes 4.22.pdf`, `Notes 4.27.pdf`, `Notes 5.6.pdf`, `Notes 5.9.pdf`, `Notes 5.11.pdf`。

目标：英文叙述 + 中文翻译 + 常见证明过程。考试时优先背英文规则名称和形式证明模板。

## 1. 总体提纲 Outline

### English

The logic part mainly covers:

1. Translating natural language propositions into first-order logic expressions.
2. Interpreting informal mathematical proofs using formal logic rules.
3. Propositional logic: assumption, weakening, substitution, conjunction, disjunction, negation, contradiction, excluded middle, implication, modus ponens.
4. Logical equivalences: commutativity, associativity, distributivity, absorption, idempotence, double negation, contraposition, de Morgan's laws.
5. First-order logic syntax: variables, constants, function symbols, predicate symbols, terms, propositions.
6. Free and bound occurrences, open and closed propositions.
7. Quantifier rules: universal introduction/elimination and existential introduction/elimination.
8. Properties of nested, negated, restricted, and unrelated quantifiers.

### 中文

逻辑部分的核心是：把自然语言翻译成符号表达，并用老师给出的推导规则写出形式证明。期末可能考翻译、判断 FOL term/proposition、证明某个 derivation、补全证明步骤、解释每一步用了什么 rule。

## 2. From Natural Language to Logic Expressions 自然语言形式化

### Universal Statements 全称命题

**English:** A sentence of the form "Every A is B" is usually translated as

```text
forall x. A(x) -> B(x)
```

**中文：** “每个 A 都是 B”通常翻译为：对任意 `x`，如果 `x` 是 A，那么 `x` 是 B。

Example:

```text
Every student in this class has studied calculus.
forall x. S(x) -> C(x)
```

中文：

```text
这门课中每个学生都学过微积分。
对任意 x，如果 x 是这门课的学生，则 x 学过微积分。
```

### Existential Statements 存在命题

**English:** A sentence of the form "Some A is B" is usually translated as

```text
exists x. A(x) and B(x)
```

**中文：** “有些 A 是 B”通常翻译为：存在 `x`，使得 `x` 是 A 且 `x` 是 B。

Example:

```text
Some US students in this class have visited Mexico.
exists x. U(x) and M(x)
```

中文：

```text
这门课中有些美国学生去过墨西哥。
存在 x，使得 x 是这门课中的美国学生，且 x 去过墨西哥。
```

### Existence Depending on a Universal Quantifier 全称中的存在

**English:** "For every student, there exists a mentor" is translated as

```text
forall x. S(x) -> exists y. M(x,y)
```

**中文：** “每个学生都有一个导师”表示每个学生可以对应不同导师，所以是 `forall x` 后面跟 `exists y`。

### Unique Existence 唯一存在

**English:** "There is a unique student who got full marks" can be translated as

```text
exists x. ((S(x) and F(x)) and forall y. ((S(y) and F(y)) -> y = x))
```

**中文：** 唯一存在要表达两件事：存在这样一个 `x`；任何满足同样性质的 `y` 都等于 `x`。

### Injective and Surjective Functions 函数单射与满射

**English:**

```text
f is injective:
forall x forall y. f(x) = f(y) -> x = y

f is surjective:
forall y exists x. f(x) = y
```

**中文：**

```text
f 单射：如果两个输入的函数值相同，则两个输入相同。
f 满射：陪域中每个 y 都存在某个 x 映到它。
```

## 3. Derivation Notation 推导记号

### Definition

**English:** If `Phi` is a set of propositions and `psi` is one proposition, we write

```text
Phi |- psi
```

to mean that `psi` can be derived from the assumptions in `Phi`.

**中文：** `Phi |- psi` 表示：从假设集合 `Phi` 可以推出结论 `psi`。

### Useful Phrases

```text
From the assumptions Phi, we can derive psi.
It suffices to prove Phi |- psi.
The derivation follows from assumption, weakening and substitution.
```

中文：

```text
从假设 Phi 可以推出 psi。
只需证明 Phi |- psi。
这个推导由 assumption、weakening 和 substitution 得到。
```

## 4. Basic Proof Rules 基本推导规则

### Assumption

**English:** If `phi in Phi`, then

```text
Phi |- phi.
```

**中文：** 如果 `phi` 本来就是假设之一，则可以直接推出 `phi`。

### Weakening

**English:** If `Phi subset Phi'` and `Phi |- psi`, then

```text
Phi' |- psi.
```

**中文：** 增加假设不会破坏已经能推出的结论。

### Substitution

**English:** If `Phi |- psi` and `Phi, psi |- chi`, then

```text
Phi |- chi.
```

**中文：** 如果从 `Phi` 能推出 `psi`，且在 `Phi` 加上 `psi` 后能推出 `chi`，那么从 `Phi` 就能推出 `chi`。

### Example: Transitivity of Derivation

**English proof:**

```text
Suppose phi |- psi and psi |- chi.
(1) phi |- psi                         hypothesis
(2) psi |- chi                         hypothesis
(3) phi, psi |- chi                    weakening from (2)
(4) phi |- chi                         substitution using (1) and (3)
```

**中文翻译：**

```text
假设 phi 能推出 psi，且 psi 能推出 chi。
(1) phi |- psi                         假设
(2) psi |- chi                         假设
(3) phi, psi |- chi                    由 (2) weakening
(4) phi |- chi                         由 (1)(3) substitution
```

## 5. Conjunction 合取 and

### Rules

**English:**

```text
and-intro:  phi, psi |- phi and psi
and-elim1:  phi and psi |- phi
and-elim2:  phi and psi |- psi
```

**中文：**

```text
and-intro：有 phi 和 psi，可以推出 phi and psi。
and-elim1：从 phi and psi 可以推出 phi。
and-elim2：从 phi and psi 可以推出 psi。
```

### Derived Rule: and-R

**English:** If `Phi |- psi` and `Phi |- chi`, then

```text
Phi |- psi and chi.
```

**中文：** 如果同一组假设下能分别推出 `psi` 和 `chi`，则能推出它们的合取。

### Proof in English

```text
(1) Phi |- psi                         hypothesis
(2) Phi |- chi                         hypothesis
(3) psi, chi |- psi and chi            and-intro
(4) Phi, psi, chi |- psi and chi       weakening from (3)
(5) Phi, psi |- psi and chi            substitution using (2) and (4)
(6) Phi |- psi and chi                 substitution using (1) and (5)
```

### 中文翻译

```text
(1) Phi |- psi                         假设
(2) Phi |- chi                         假设
(3) psi, chi |- psi and chi            and-intro
(4) Phi, psi, chi |- psi and chi       由 (3) weakening
(5) Phi, psi |- psi and chi            用 (2)(4) substitution
(6) Phi |- psi and chi                 用 (1)(5) substitution
```

### Important Equivalences

**English:**

```text
phi and psi  iff  psi and phi                 and-comm
(phi and psi) and chi  iff  phi and (psi and chi)   and-assoc
phi and phi  iff  phi                         idempotence
phi and (phi or psi)  iff  phi                absorption
```

**中文：**

```text
合取交换律：phi and psi 等价于 psi and phi。
合取结合律：括号位置不影响合取。
幂等律：phi and phi 等价于 phi。
吸收律：phi and (phi or psi) 等价于 phi。
```

## 6. Disjunction 析取 or

### Rules

**English:**

```text
or-intro1:  phi |- phi or psi
or-intro2:  psi |- phi or psi
or-elim:    if Phi, phi |- chi and Phi, psi |- chi,
            then Phi, phi or psi |- chi.
```

**中文：**

```text
or-intro1：从 phi 可推出 phi or psi。
or-intro2：从 psi 可推出 phi or psi。
or-elim：如果分情况讨论 phi 和 psi 两种情况都能推出 chi，则从 phi or psi 能推出 chi。
```

### Derived Rule: or-R1

**English:** If `Phi |- psi`, then

```text
Phi |- psi or chi.
```

**Proof:**

```text
(1) Phi |- psi                         hypothesis
(2) psi |- psi or chi                  or-intro1
(3) Phi, psi |- psi or chi             weakening from (2)
(4) Phi |- psi or chi                  substitution using (1) and (3)
```

**中文翻译：**

```text
如果 Phi 能推出 psi，则 Phi 能推出 psi or chi。
(1) Phi |- psi                         假设
(2) psi |- psi or chi                  or-intro1
(3) Phi, psi |- psi or chi             由 (2) weakening
(4) Phi |- psi or chi                  由 (1)(3) substitution
```

### Important Equivalences

**English:**

```text
phi or psi  iff  psi or phi
(phi or psi) or chi  iff  phi or (psi or chi)
phi or phi  iff  phi
phi or (phi and psi)  iff  phi
```

**中文：** 析取也满足交换律、结合律、幂等律和吸收律。

## 7. Distributive Laws 分配律

### English

```text
phi and (psi or chi)  iff  (phi and psi) or (phi and chi)
phi or (psi and chi)  iff  (phi or psi) and (phi or chi)
```

### 中文

```text
and 对 or 分配。
or 对 and 分配。
```

考试中看到复杂逻辑式化简，分配律、结合律、交换律、吸收律经常一起用。

## 8. Negation, Contradiction and Classical Rules 否定、矛盾与经典规则

### Contradiction

**English:** If `Phi |- psi` and `Phi |- not psi`, then

```text
Phi |- chi.
```

**中文：** 如果同一组假设能推出一个命题及其否定，则可以推出任意结论。这是爆炸原则。

### Excluded Middle

**English:**

```text
|- phi or not phi.
```

**中文：** 排中律：任意命题 `phi`，要么真，要么非真。

### Double Negation

**English:**

```text
phi iff not not phi.
```

**中文：** 双重否定律：`phi` 与 `not not phi` 等价。

### Case Analysis

**English:** If both cases `phi` and `not phi` lead to the same conclusion `psi`, then `psi` follows.

```text
If Phi, phi |- psi and Phi, not phi |- psi, then Phi |- psi.
```

**中文：** 分情况讨论：若 `phi` 成立能推出 `psi`，`not phi` 成立也能推出 `psi`，则无论如何 `psi` 成立。

### De Morgan's Laws

**English:**

```text
not (phi and psi)  iff  not phi or not psi
not (phi or psi)   iff  not phi and not psi
```

**中文：**

```text
非合取等价于否定后的析取。
非析取等价于否定后的合取。
```

## 9. Implication 蕴含

### Rules

**English:**

```text
implies-intro:
If Phi, phi |- psi, then Phi |- phi -> psi.

modus ponens:
phi -> psi, phi |- psi.
```

**中文：**

```text
蕴含引入：如果在额外假设 phi 的情况下能推出 psi，则可推出 phi -> psi。
肯定前件：如果有 phi -> psi 且有 phi，则推出 psi。
```

### Example: Prove `|- phi -> phi`

**English proof:**

```text
(1) phi |- phi                         assumption
(2) |- phi -> phi                      implies-intro from (1)
```

**中文翻译：**

```text
(1) phi |- phi                         assumption
(2) |- phi -> phi                      由 (1) implies-intro
```

### Example: Transitivity of Implication

**English theorem:**

```text
phi -> psi, psi -> chi |- phi -> chi.
```

**English proof:**

```text
(1) phi -> psi, phi |- psi                         modus ponens
(2) phi -> psi, psi -> chi, phi |- psi             weakening from (1)
(3) psi -> chi, psi |- chi                         modus ponens
(4) phi -> psi, psi -> chi, phi, psi |- chi        weakening from (3)
(5) phi -> psi, psi -> chi, phi |- chi             substitution using (2) and (4)
(6) phi -> psi, psi -> chi |- phi -> chi           implies-intro from (5)
```

**中文翻译：**

```text
(1) 由 phi -> psi 和 phi 推出 psi。                         modus ponens
(2) 加上额外假设 psi -> chi 后仍能推出 psi。                 weakening
(3) 由 psi -> chi 和 psi 推出 chi。                         modus ponens
(4) 加上其他假设后仍能推出 chi。                            weakening
(5) 用 (2) 得到的 psi 代入 (4)，推出 chi。                  substitution
(6) 因为在假设 phi 下可推出 chi，所以推出 phi -> chi。       implies-intro
```

### Important Equivalences

**English:**

```text
(phi and psi) -> chi  iff  phi -> (psi -> chi)
(phi or psi) -> chi   iff  (phi -> chi) and (psi -> chi)
phi -> psi            iff  not psi -> not phi
```

**中文：**

```text
第一个是 currying：两个条件合起来推出 chi，等价于先假设 phi 再推出 psi -> chi。
第二个是对析取前提做分类讨论。
第三个是逆否命题等价。
```

## 10. Interpreting Informal Proofs 解释非形式证明

### English

In informal mathematical proofs, phrases such as "let", "suppose", "there exists", "it suffices to prove", and "therefore" correspond to formal logic rules.

### 中文

非形式数学证明中的很多句子其实对应形式逻辑规则。例如：

```text
Let x be arbitrary.
```

通常对应 universal introduction 的准备：任取一个一般的 `x`。

```text
Suppose P.
```

通常是在证明 implication 时临时加入假设 `P`。

```text
It suffices to prove Q.
```

表示原目标可由 `Q` 推出，接下来证明 `Q` 即可。

```text
There exists x such that P(x).
```

使用存在量词，可以选择一个 witness 继续证明，但要注意变量不能污染最终结论。

## 11. Syntax of First-Order Logic 一阶逻辑语法

### Symbols

**English:** First-order logic contains:

```text
variable symbols: x, y, z, ...
constant symbols: c_1, c_2, ...
function symbols: f, g, h, ...
predicate symbols: P, Q, R, ...
```

**中文：** 一阶逻辑包含变量符号、常量符号、函数符号、谓词符号。

### Terms

**English:** Terms are built from variables, constants, and function symbols applied to terms.

Examples:

```text
x
c
f(x)
g(f(x), c)
```

**中文：** term 是能表示“对象”的表达式。变量、常量、函数作用在 term 上仍是 term。

### Propositions

**English:** Propositions are built from predicate symbols applied to terms, together with logical connectives and quantifiers.

Examples:

```text
P(x)
Q(f(c))
R(x,y) and R(y,x)
forall x exists y. R(x,y)
```

**中文：** proposition 是能表达真假判断的公式。谓词作用在 term 上得到原子命题，再用逻辑连接词和量词构造复杂命题。

### Important Distinction

```text
f(x) is a term.
P(f(x)) is a proposition.
```

中文：

```text
f(x) 是对象表达式。
P(f(x)) 是命题表达式。
```

## 12. Free and Bound Occurrences 自由出现与约束出现

### Definition

**English:** In `forall x. phi` and `exists x. phi`, occurrences of `x` inside the scope of the quantifier are bound occurrences. Other occurrences are free occurrences.

**中文：** 在 `forall x. phi` 和 `exists x. phi` 中，被量词管辖的 `x` 是 bound occurrence；没有被量词绑定的变量出现是 free occurrence。

### Open and Closed Propositions

**English:** A proposition is open if it contains at least one free occurrence of a variable. Otherwise, it is closed.

**中文：** 如果命题中有自由变量，它是 open proposition；没有自由变量则是 closed proposition。

### Examples

```text
L(x, f(x)) is open, because x is free.
forall x. L(x, f(x)) is closed, because x is bound.
exists y. L(x,y) is open, because x is free.
forall x exists y. L(x,y) is closed.
```

中文：

```text
L(x, f(x)) 是开放命题，因为 x 自由出现。
forall x. L(x, f(x)) 是闭命题，因为 x 被绑定。
exists y. L(x,y) 仍是开放命题，因为 x 自由出现。
forall x exists y. L(x,y) 是闭命题。
```

## 13. Universal Quantifier 全称量词

### Rules

**English:**

```text
forall-intro:
If Phi |- psi and x does not freely occur in Phi, then Phi |- forall x. psi.

forall-elim:
forall x. phi(x) |- phi(t).
```

**中文：**

```text
全称引入：如果 x 不自由出现在假设 Phi 中，且 Phi 能推出 psi，则 Phi 能推出 forall x. psi。
全称消去：从 forall x. phi(x) 可以推出 phi(t)。
```

### Why the Side Condition Matters

**English:** In universal introduction, `x` must be arbitrary. If `x` appears freely in the assumptions, then `x` may depend on a special assumption and cannot be generalized.

**中文：** 全称引入要求 `x` 是任意的。如果 `x` 已经自由出现在假设中，它可能是被假设特殊限制的变量，不能推广成“对所有 x”。

### Example: Universal Modus Ponens

**Theorem:**

```text
forall x. (phi(x) -> psi(x)), forall x. phi(x) |- forall x. psi(x)
```

**English proof:**

```text
(1) forall x. phi(x) |- phi(x)                                      forall-elim
(2) forall x. (phi(x) -> psi(x)), forall x. phi(x) |- phi(x)        weakening from (1)
(3) forall x. (phi(x) -> psi(x)) |- phi(x) -> psi(x)                forall-elim
(4) forall x. (phi(x) -> psi(x)), forall x. phi(x), phi(x)
    |- phi(x) -> psi(x)                                             weakening from (3)
(5) phi(x) -> psi(x), phi(x) |- psi(x)                              modus ponens
(6) forall x. (phi(x) -> psi(x)), forall x. phi(x),
    phi(x) -> psi(x), phi(x) |- psi(x)                              weakening from (5)
(7) forall x. (phi(x) -> psi(x)), forall x. phi(x), phi(x)
    |- psi(x)                                                       substitution using (4) and (6)
(8) forall x. (phi(x) -> psi(x)), forall x. phi(x) |- psi(x)        substitution using (2) and (7)
(9) forall x. (phi(x) -> psi(x)), forall x. phi(x)
    |- forall x. psi(x)                                             forall-intro from (8)
```

**中文翻译：**

```text
(1) 从 forall x. phi(x) 得到 phi(x)。                               forall-elim
(2) 加上另一个全称假设后仍能得到 phi(x)。                            weakening
(3) 从 forall x. (phi(x) -> psi(x)) 得到 phi(x) -> psi(x)。          forall-elim
(4) 在更多假设下仍能得到 phi(x) -> psi(x)。                          weakening
(5) 由 phi(x) -> psi(x) 和 phi(x) 推出 psi(x)。                      modus ponens
(6) 在大假设集合下仍能推出 psi(x)。                                  weakening
(7) 用 (4) 提供的蕴含代入 (6)，得到 psi(x)。                         substitution
(8) 用 (2) 提供的 phi(x) 继续代入，得到 psi(x)。                     substitution
(9) 因为 x 对假设是任意的，推出 forall x. psi(x)。                   forall-intro
```

## 14. Existential Quantifier 存在量词

### Rules

**English:**

```text
exists-intro:
phi(t) |- exists x. phi(x).

exists-elim:
If Phi, psi(x) |- chi and x does not freely occur in Phi or chi,
then Phi, exists x. psi(x) |- chi.
```

**中文：**

```text
存在引入：如果某个具体 t 满足 phi，则存在 x 满足 phi。
存在消去：如果从一个任意 witness x 满足 psi(x) 可以推出 chi，且 x 不污染假设和结论，则从 exists x. psi(x) 可以推出 chi。
```

### Example

**Theorem:**

```text
exists x. phi(x), forall x. (phi(x) -> psi(x)) |- exists x. psi(x)
```

**English proof:**

```text
(1) forall x. (phi(x) -> psi(x)) |- phi(x) -> psi(x)                forall-elim
(2) phi(x), forall x. (phi(x) -> psi(x)) |- phi(x) -> psi(x)        weakening from (1)
(3) phi(x) -> psi(x), phi(x) |- psi(x)                              modus ponens
(4) phi(x), forall x. (phi(x) -> psi(x)), phi(x) -> psi(x)
    |- psi(x)                                                       weakening from (3)
(5) phi(x), forall x. (phi(x) -> psi(x)) |- psi(x)                  substitution using (2) and (4)
(6) psi(x) |- exists x. psi(x)                                      exists-intro
(7) phi(x), forall x. (phi(x) -> psi(x)), psi(x)
    |- exists x. psi(x)                                             weakening from (6)
(8) phi(x), forall x. (phi(x) -> psi(x)) |- exists x. psi(x)        substitution using (5) and (7)
(9) exists x. phi(x), forall x. (phi(x) -> psi(x))
    |- exists x. psi(x)                                             exists-elim from (8)
```

**中文翻译：**

```text
(1) 从全称蕴含得到 phi(x) -> psi(x)。                               forall-elim
(2) 加上 phi(x) 假设后仍得到该蕴含。                                 weakening
(3) 用 modus ponens 从 phi(x) 和 phi(x)->psi(x) 得到 psi(x)。
(4) 在完整假设下仍能得到 psi(x)。                                    weakening
(5) 合并 (2)(4)，从 phi(x) 和全称蕴含推出 psi(x)。                   substitution
(6) 从 psi(x) 推出 exists x. psi(x)。                                exists-intro
(7) 在更多假设下仍能推出 exists x. psi(x)。                          weakening
(8) 从 phi(x) 和全称蕴含推出 exists x. psi(x)。                      substitution
(9) 用 exists-elim 把 phi(x) 的 witness 转化为 exists x. phi(x)。     exists-elim
```

## 15. Nested Quantifiers 嵌套量词

### Valid Equivalences

**English:**

```text
forall x forall y. phi(x,y)  iff  forall y forall x. phi(x,y)
exists x exists y. phi(x,y)  iff  exists y exists x. phi(x,y)
```

**中文：** 同类量词可以交换顺序：两个全称可以交换，两个存在可以交换。

### One-Way Implication

**English:**

```text
exists x forall y. phi(x,y)  implies  forall y exists x. phi(x,y)
```

**中文：** 如果存在一个统一的 `x` 对所有 `y` 都成立，那么当然对每个 `y` 都存在某个 `x` 成立。但反过来不一定，因为每个 `y` 对应的 `x` 可能不同。

### Warning

```text
forall y exists x. phi(x,y) does not generally imply exists x forall y. phi(x,y).
```

中文：

```text
“每个 y 都能找到一个 x”一般不能推出“存在一个 x 对所有 y 都有效”。
```

## 16. Negated Quantifiers 否定量词

### English

```text
not forall x. phi(x)  iff  exists x. not phi(x)
not exists x. phi(x)  iff  forall x. not phi(x)
```

### 中文

```text
并非所有 x 都满足 phi，等价于存在某个 x 不满足 phi。
不存在 x 满足 phi，等价于所有 x 都不满足 phi。
```

### Useful English Sentences

```text
To disprove a universal statement, it suffices to give a counterexample.
To prove that no element satisfies phi, prove that every element satisfies not phi.
```

中文：

```text
要否定全称命题，只需给出反例。
要证明不存在满足 phi 的元素，可以证明所有元素都不满足 phi。
```

## 17. Restricted Domains 限定范围量词

### Universal Restricted Domain

**English:** "For every `x` satisfying `A(x)`, `B(x)` holds" is written as

```text
forall x. A(x) -> B(x)
```

**中文：** 限定范围的全称命题用 implication。

### Existential Restricted Domain

**English:** "There exists an `x` satisfying `A(x)` and `B(x)`" is written as

```text
exists x. A(x) and B(x)
```

**中文：** 限定范围的存在命题用 conjunction。

### Important Distribution Rules

**English:**

```text
forall x. A(x) -> (B(x) and C(x))
iff
(forall x. A(x) -> B(x)) and (forall x. A(x) -> C(x))

exists x. A(x) and (B(x) or C(x))
iff
(exists x. A(x) and B(x)) or (exists x. A(x) and C(x))
```

**中文：**

```text
所有满足 A 的 x 都满足 B 且 C，等价于所有满足 A 的 x 都满足 B，并且所有满足 A 的 x 都满足 C。
存在满足 A 且满足 B 或 C 的 x，等价于存在满足 A 且 B 的 x，或存在满足 A 且 C 的 x。
```

## 18. Quantifiers with Unrelated Propositions 与变量无关的命题

### English

If `phi` is irrelevant with `x`, then:

```text
phi and forall x. psi(x)  iff  forall x. (phi and psi(x))
phi or forall x. psi(x)   iff  forall x. (phi or psi(x))
phi and exists x. psi(x)  iff  exists x. (phi and psi(x))
phi or exists x. psi(x)   iff  exists x. (phi or psi(x))
phi -> forall x. psi(x)   iff  forall x. (phi -> psi(x))
```

### 中文

如果 `phi` 和变量 `x` 无关，那么它可以在量词内外移动。关键条件是：`x` 不能自由出现在 `phi` 中。

## 19. Special Domain Cases 特殊定义域情况

### English

If the restricted domain is empty, universal statements over it are vacuously true, and existential statements over it are false.

### 中文

如果限定范围为空，那么“所有这个范围里的元素都……”是真命题，因为没有反例；“存在这个范围里的元素……”是假命题，因为没有元素。

Example:

```text
forall x. false -> phi(x) is true.
exists x. false and phi(x) is false.
```

中文：

```text
空范围上的全称命题为真。
空范围上的存在命题为假。
```

## 20. Common Exam Questions 常见考法

### Translation Questions

```text
Translate the following sentence into first-order logic.
Every student in this class has studied calculus.
Some US students in this class have visited Mexico.
There is a unique student who got full marks.
The function f is injective.
The function f is surjective.
```

中文：

```text
把自然语言翻译成一阶逻辑。
每个学生都学过微积分。
有些美国学生去过墨西哥。
存在唯一一个满分学生。
函数 f 是单射。
函数 f 是满射。
```

### Syntax Questions

```text
Which of the following are first-order logic terms?
Which of the following are first-order logic propositions?
Which variables occur freely in this proposition?
Is the proposition open or closed?
```

中文：

```text
哪些是一阶逻辑 term？
哪些是一阶逻辑 proposition？
哪些变量自由出现？
这个命题是 open 还是 closed？
```

### Derivation Questions

```text
Prove the following derivation using assumption, weakening and substitution.
Prove the derivation using and-intro and and-elim.
Prove the derivation using or-elim.
Prove |- phi -> phi.
Prove phi -> psi, psi -> chi |- phi -> chi.
Prove forall x. (phi(x) -> psi(x)), forall x. phi(x) |- forall x. psi(x).
Prove exists x. phi(x), forall x. (phi(x) -> psi(x)) |- exists x. psi(x).
```

中文：

```text
用 assumption、weakening、substitution 证明推导。
用合取规则证明推导。
用析取消去证明推导。
证明 |- phi -> phi。
证明蕴含传递性。
证明全称版本的 modus ponens。
证明存在量词版本的 modus ponens。
```

## 21. High-Frequency English Sentences 高频英文句式

### For Formal Proofs

```text
By assumption, ...
By weakening from line (1), ...
By substitution using lines (1) and (3), ...
By and-introduction, ...
By and-elimination, ...
By or-introduction, ...
By or-elimination, ...
By modus ponens, ...
By implication introduction, ...
By contradiction, ...
By excluded middle, ...
By double negation, ...
By contraposition, ...
By de Morgan's law, ...
```

### For Quantifiers

```text
By universal elimination, ...
By universal introduction, since x does not freely occur in the assumptions, ...
By existential introduction, ...
By existential elimination, let x be a witness such that ...
The variable x is arbitrary.
The variable x does not occur freely in the conclusion.
```

### 中文

```text
由 assumption，……
由 weakening，……
由 substitution，……
由 and-introduction / and-elimination，……
由 or-introduction / or-elimination，……
由 modus ponens，……
由 implication introduction，……
由 contradiction，……
由 excluded middle，……
由 double negation，……
由 contraposition，……
由 de Morgan's law，……
由 universal elimination / introduction，……
由 existential introduction / elimination，……
```

## 22. Must-Memorize Rules 最后背诵清单

```text
assumption: if phi in Phi, then Phi |- phi.
weakening: if Phi subset Phi' and Phi |- psi, then Phi' |- psi.
substitution: if Phi |- psi and Phi, psi |- chi, then Phi |- chi.

and-intro: phi, psi |- phi and psi.
and-elim1: phi and psi |- phi.
and-elim2: phi and psi |- psi.

or-intro1: phi |- phi or psi.
or-intro2: psi |- phi or psi.
or-elim: if Phi, phi |- chi and Phi, psi |- chi, then Phi, phi or psi |- chi.

implies-intro: if Phi, phi |- psi, then Phi |- phi -> psi.
modus ponens: phi -> psi, phi |- psi.

forall-intro: if Phi |- psi and x is not free in Phi, then Phi |- forall x. psi.
forall-elim: forall x. phi(x) |- phi(t).

exists-intro: phi(t) |- exists x. phi(x).
exists-elim: if Phi, psi(x) |- chi and x is not free in Phi or chi,
then Phi, exists x. psi(x) |- chi.
```

中文：

```text
assumption：假设中有 phi，就能推出 phi。
weakening：增加假设不影响已有推导。
substitution：如果能推出中间命题，再由中间命题推出结论，则可直接推出结论。

and-intro：分别有两个命题，可推出它们的合取。
and-elim：从合取中取出任一部分。

or-intro：有一个命题即可推出它与任意命题的析取。
or-elim：分情况讨论。

implies-intro：临时假设前件，若能推出后件，则推出蕴含。
modus ponens：由蕴含和前件推出后件。

forall-intro：变量任意时可推广到全称。
forall-elim：从全称命题可代入任意项。

exists-intro：有具体例子即可推出存在。
exists-elim：从存在命题取 witness 证明结论，但 witness 不能污染假设和结论。
```

## 23. 复习优先级

### 第一优先级

1. 自然语言到一阶逻辑，尤其 every/some/unique/injective/surjective。
2. assumption, weakening, substitution。
3. and/or/implies 的 introduction 和 elimination。
4. modus ponens 和 implication transitivity。
5. forall-intro/forall-elim，exists-intro/exists-elim。
6. 两个典型量词证明：
   - `forall x. (phi(x)->psi(x)), forall x. phi(x) |- forall x. psi(x)`
   - `exists x. phi(x), forall x. (phi(x)->psi(x)) |- exists x. psi(x)`

### 第二优先级

1. FOL syntax: term/proposition 判断。
2. free occurrence / bound occurrence。
3. open proposition / closed proposition。
4. negated quantifiers。
5. nested quantifiers 中哪些能交换，哪些只能单向推出。

### 第三优先级

1. distributive laws, absorption, idempotence。
2. contradiction, excluded middle, double negation。
3. quantifier with unrelated proposition。
4. special empty-domain cases。

