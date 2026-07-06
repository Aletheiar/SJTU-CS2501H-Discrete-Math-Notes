# 集合论复习总结 Set Theory Review

依据：`Notes 5.18.pdf`, `Notes 5.20.pdf`, `Notes 5.25.pdf`, `Notes 6.1.pdf`, `Notes 6.3.pdf`, `Notes 6.8.pdf`, `Notes 6.15.pdf`, `Notes 6.17.pdf`。

目标：英文表述 + 中文翻译 + 常见证明过程。考试时优先背英文定义和证明模板，中文用于理解。

## 1. 总体提纲 Outline

### English

The set theory part mainly covers:

1. Naive set theory: membership, equality, subsets, union, intersection, difference, empty set, power set, general union, Cartesian product.
2. Proof techniques for sets: proving subset relations and proving equality by two inclusions.
3. Binary relations: relation from `A` to `B`, relation on `A`, inverse relation, composition.
4. Properties of relations: reflexive, symmetric, antisymmetric, transitive.
5. Equivalence relations: equivalence classes and partitions.
6. Transitive closures and reflexive transitive closures.
7. Functions as special relations: domain, codomain, composition, injection, surjection, bijection.
8. Equinumerosity and countability: Schroeder-Bernstein Theorem, countable sets, uncountable sets.
9. Cantor's Theorem and diagonal argument.
10. Set theory as a foundation: ordered pairs as sets, natural numbers as sets, Russell's paradox, and restricted set construction.

### 中文

集合论部分不仅是集合运算，还包括“关系、函数、等势、可数不可数”这些内容。考试重点通常是：会写定义、会证明集合相等、会证明关系性质、会解释等价关系和划分的对应、会写 Cantor 对角线证明。

## 2. Naive Set Theory 朴素集合论

### Membership 属于关系

**English:** `x in A` means that `x` is an element of the set `A`.

**中文：** `x in A` 表示 `x` 是集合 `A` 的元素。

常用英文句：

```text
Let x be an arbitrary element of A.
Suppose x is in A.
By the definition of membership, ...
```

中文：

```text
任取 x 是 A 的一个元素。
假设 x 属于 A。
由属于关系的定义，……
```

### Equality of Sets 集合相等

**English:** Two sets `A` and `B` are equal if and only if they have exactly the same elements:

```text
A = B iff for every x, x in A iff x in B.
```

**中文：** 两个集合相等，当且仅当它们有完全相同的元素。

### Subset 子集

**English:** `A` is a subset of `B`, written `A subset B`, if every element of `A` is also an element of `B`.

```text
A subset B iff for every x, if x in A then x in B.
```

**中文：** `A subset B` 表示 `A` 中每个元素都属于 `B`。

### Equality by Two Inclusions 双向包含证明相等

**English:** To prove `A = B`, it suffices to prove `A subset B` and `B subset A`.

**中文：** 证明两个集合相等，通常分别证明 `A subset B` 和 `B subset A`。

### Proof Template 证明模板

**English proof:**

```text
We prove A = B by proving two inclusions.

First, we prove A subset B.
Let x be an arbitrary element of A.
Then ...
Therefore, x is in B.
Hence, A subset B.

Conversely, we prove B subset A.
Let x be an arbitrary element of B.
Then ...
Therefore, x is in A.
Hence, B subset A.

Therefore, A = B.
```

**中文翻译：**

```text
我们通过证明双向包含来证明 A = B。

首先证明 A subset B。
任取 x in A。
于是……
所以 x in B。
因此 A subset B。

反过来证明 B subset A。
任取 x in B。
于是……
所以 x in A。
因此 B subset A。

所以 A = B。
```

## 3. Basic Set Operations 基本集合运算

### Union 并集

**English:** `x in A union B` if and only if `x in A` or `x in B`.

**中文：** `x` 属于 `A union B`，当且仅当 `x` 属于 `A` 或 `x` 属于 `B`。

### Intersection 交集

**English:** `x in A cap B` if and only if `x in A` and `x in B`.

**中文：** `x` 属于 `A cap B`，当且仅当 `x` 同时属于 `A` 和 `B`。

### Difference 差集

**English:** `x in A \ B` if and only if `x in A` and `x notin B`.

**中文：** `x` 属于 `A \ B`，当且仅当 `x` 属于 `A` 且不属于 `B`。

### Empty Set 空集

**English:** The empty set has no elements.

```text
For every x, x notin empty set.
```

**中文：** 空集没有任何元素。

### Power Set 幂集

**English:** The power set `P(A)` is the set of all subsets of `A`.

```text
X in P(A) iff X subset A.
```

**中文：** `P(A)` 是 `A` 的所有子集组成的集合。

### General Union 一般并

**English:** `x in union A` if and only if there exists some `Y in A` such that `x in Y`.

**中文：** `x` 属于 `union A`，当且仅当存在某个 `Y in A`，使得 `x in Y`。

### Indexed Union and Intersection 指标并与指标交

**English:**

```text
x in union_{i in I} A_i iff there exists i in I such that x in A_i.
x in intersection_{i in I} A_i iff for every i in I, x in A_i.
```

**中文：**

```text
x 属于指标并，当且仅当存在某个指标 i，使得 x 属于 A_i。
x 属于指标交，当且仅当对每个指标 i，x 都属于 A_i。
```

### Cartesian Product 笛卡尔积

**English:** The Cartesian product `A x B` is the set of all ordered pairs `(a,b)` such that `a in A` and `b in B`.

```text
A x B = { (a,b) | a in A and b in B }.
```

**中文：** `A x B` 是所有第一坐标来自 `A`、第二坐标来自 `B` 的有序对组成的集合。

## 4. Common Set Proofs 常见集合证明

### Theorem 1

**English:** If `A subset B`, then `P(A) subset P(B)`.

**中文：** 如果 `A` 是 `B` 的子集，那么 `A` 的幂集是 `B` 的幂集的子集。

**Proof in English:**

```text
Let X be an arbitrary element of P(A).
By the definition of power set, X subset A.
Since A subset B, it follows that X subset B.
Therefore, X is an element of P(B).
Hence, P(A) subset P(B).
```

**中文翻译：**

```text
任取 X in P(A)。
由幂集定义，X subset A。
因为 A subset B，所以 X subset B。
因此 X in P(B)。
所以 P(A) subset P(B)。
```

### Theorem 2

**English:** If `A subset B`, then `union A subset union B`.

**中文：** 如果 `A subset B`，那么 `union A subset union B`。注意这里 `A` 和 `B` 本身是“集合的集合”。

**Proof in English:**

```text
Let x be an arbitrary element of union A.
By the definition of general union, there exists Y in A such that x in Y.
Since A subset B, we have Y in B.
Therefore, x is in union B.
Hence, union A subset union B.
```

**中文翻译：**

```text
任取 x in union A。
由一般并的定义，存在 Y in A，使得 x in Y。
因为 A subset B，所以 Y in B。
因此 x in union B。
所以 union A subset union B。
```

### Theorem 3

**English:** `A = union P(A)`.

**中文：** 一个集合等于它的幂集的一般并。

**Proof in English:**

```text
We prove both inclusions.

First, let x be in A.
Then {x} is a subset of A, so {x} is in P(A).
Since x is in {x}, we have x in union P(A).
Therefore, A subset union P(A).

Conversely, let x be in union P(A).
Then there exists Y in P(A) such that x is in Y.
Since Y is in P(A), we have Y subset A.
Therefore, x is in A.
Hence, union P(A) subset A.

Thus, A = union P(A).
```

**中文翻译：**

```text
证明双向包含。

首先，设 x in A。
则单元素集合 {x} 是 A 的子集，所以 {x} in P(A)。
又因为 x in {x}，所以 x in union P(A)。
因此 A subset union P(A)。

反过来，设 x in union P(A)。
则存在 Y in P(A)，使得 x in Y。
因为 Y in P(A)，所以 Y subset A。
因此 x in A。
所以 union P(A) subset A。

因此 A = union P(A)。
```

### Theorem 4

**English:** `P(A) cap P(B) = P(A cap B)`.

**中文：** `A` 的幂集和 `B` 的幂集的交，等于 `A cap B` 的幂集。

**Proof in English:**

```text
First, let X be in P(A) cap P(B).
Then X is in P(A) and X is in P(B).
So X subset A and X subset B.
Hence, X subset A cap B.
Therefore, X is in P(A cap B).

Conversely, let X be in P(A cap B).
Then X subset A cap B.
Thus, X subset A and X subset B.
So X is in P(A) and X is in P(B).
Therefore, X is in P(A) cap P(B).

Hence, P(A) cap P(B) = P(A cap B).
```

**中文翻译：**

```text
先取 X in P(A) cap P(B)。
则 X in P(A) 且 X in P(B)。
所以 X subset A 且 X subset B。
于是 X subset A cap B。
因此 X in P(A cap B)。

反过来，取 X in P(A cap B)。
则 X subset A cap B。
所以 X subset A 且 X subset B。
因此 X in P(A) 且 X in P(B)。
所以 X in P(A) cap P(B)。

因此两集合相等。
```

## 5. Binary Relations 二元关系

### Definition

**English:** A binary relation from `A` to `B` is a subset of `A x B`. A binary relation on `A` is a subset of `A x A`.

**中文：** 从 `A` 到 `B` 的二元关系是 `A x B` 的子集；`A` 上的二元关系是 `A x A` 的子集。

### Notation

**English:** We write `aRb` for `(a,b) in R`.

**中文：** `aRb` 表示 `(a,b) in R`。

### Properties of Relations 关系的性质

**Reflexive 自反**

**English:** `R` is reflexive on `A` if for every `a in A`, `aRa`.

**中文：** 对每个 `a in A`，都有 `aRa`。

**Symmetric 对称**

**English:** `R` is symmetric if whenever `aRb`, we have `bRa`.

**中文：** 如果 `aRb`，就有 `bRa`。

**Antisymmetric 反对称**

**English:** `R` is antisymmetric if whenever `aRb` and `bRa`, we have `a = b`.

**中文：** 如果 `aRb` 且 `bRa`，则必须 `a = b`。

**Transitive 传递**

**English:** `R` is transitive if whenever `aRb` and `bRc`, we have `aRc`.

**中文：** 如果 `aRb` 且 `bRc`，则 `aRc`。

### Proof Templates for Relation Properties

```text
To prove reflexivity:
Let a be an arbitrary element of A.
We need to show that aRa.
...
Therefore, R is reflexive.

To prove symmetry:
Suppose aRb.
We need to show that bRa.
...
Therefore, R is symmetric.

To prove antisymmetry:
Suppose aRb and bRa.
We need to show that a = b.
...
Therefore, R is antisymmetric.

To prove transitivity:
Suppose aRb and bRc.
We need to show that aRc.
...
Therefore, R is transitive.
```

中文：

```text
证明自反：任取 a in A，证明 aRa。
证明对称：假设 aRb，证明 bRa。
证明反对称：假设 aRb 且 bRa，证明 a = b。
证明传递：假设 aRb 且 bRc，证明 aRc。
```

## 6. Inverse and Composition of Relations 逆关系与关系复合

### Inverse Relation

**English:** If `R subset A x B`, then the inverse relation `R^{-1}` is defined by

```text
R^{-1} = { (x,y) in B x A | yRx }.
```

**中文：** 逆关系就是把关系中每个有序对反过来。

### Composition

**English:** If `R subset A x B` and `S subset B x C`, then the composite relation `S o R` is defined by

```text
S o R = { (x,z) in A x C | exists y, xRy and ySz }.
```

**中文：** `S o R` 表示先走 `R`，再走 `S`。如果存在中间元素 `y`，使得 `xRy` 且 `ySz`，那么 `x(S o R)z`。

### Important Facts

**English:**

```text
(R^{-1})^{-1} = R.
(S o R)^{-1} = R^{-1} o S^{-1}.
R o (S o T) = (R o S) o T.
R is reflexive iff I_A subset R.
R is symmetric iff R = R^{-1}.
R is transitive iff R o R subset R.
R is antisymmetric iff R cap R^{-1} subset I_A.
```

**中文：**

```text
逆关系的逆关系是原关系。
复合关系取逆时顺序反过来。
关系复合满足结合律。
自反等价于恒等关系 I_A 包含于 R。
对称等价于 R = R^{-1}。
传递等价于 R o R subset R。
反对称等价于 R cap R^{-1} subset I_A。
```

## 7. Equivalence Relations 等价关系

### Definition

**English:** A relation `R subset A x A` is an equivalence relation on `A` if it is reflexive, symmetric, and transitive.

**中文：** `A` 上的关系 `R` 若同时满足自反、对称、传递，则称为等价关系。

### Equivalence Class

**English:** Given an equivalence relation `R` on `A` and an element `a in A`, the equivalence class of `a` is

```text
[a]_R = { b in A | aRb }.
```

The element `a` is called a representative of `[a]_R`.

**中文：** `[a]_R` 是所有与 `a` 等价的元素组成的集合。`a` 称为这个等价类的代表元。

### Theorem 1

**English:** If `R` is an equivalence relation on `A`, then

```text
aRb iff [a]_R = [b]_R.
```

**中文：** 两个元素等价，当且仅当它们的等价类相等。

**Proof in English:**

```text
First, suppose aRb.
We prove [a]_R = [b]_R.
Let c be in [a]_R.
Then aRc.
Since aRb, by symmetry we have bRa.
Since bRa and aRc, by transitivity we have bRc.
Thus, c is in [b]_R.
So [a]_R subset [b]_R.
Similarly, [b]_R subset [a]_R.
Therefore, [a]_R = [b]_R.

Conversely, suppose [a]_R = [b]_R.
Since R is reflexive, bRb.
Thus, b is in [b]_R.
Since [a]_R = [b]_R, b is in [a]_R.
Therefore, aRb.
```

**中文翻译：**

```text
先假设 aRb。
证明 [a]_R = [b]_R。
任取 c in [a]_R。
则 aRc。
由于 aRb，由对称性得 bRa。
由 bRa 和 aRc，再由传递性得 bRc。
所以 c in [b]_R。
因此 [a]_R subset [b]_R。
同理可证 [b]_R subset [a]_R。
所以 [a]_R = [b]_R。

反过来，假设 [a]_R = [b]_R。
因为 R 自反，所以 bRb。
因此 b in [b]_R。
由于 [a]_R = [b]_R，所以 b in [a]_R。
于是 aRb。
```

### Theorem 2

**English:** If `R` is an equivalence relation on `A`, then

```text
aRb iff [a]_R cap [b]_R is nonempty.
```

**中文：** 两个元素等价，当且仅当它们的等价类有非空交集。

**Proof Idea in English:**

```text
If aRb, then [a]_R = [b]_R, so their intersection is nonempty.
Conversely, if their intersection is nonempty, choose c in [a]_R cap [b]_R.
Then aRc and bRc.
Using symmetry and transitivity, we get aRb.
```

**中文翻译：**

```text
如果 aRb，则 [a]_R = [b]_R，因此交集非空。
反过来，如果交集非空，取 c in [a]_R cap [b]_R。
则 aRc 且 bRc。
利用对称性和传递性可得 aRb。
```

## 8. Partitions 划分

### Definition

**English:** A partition of a set `A` is a collection of disjoint nonempty subsets of `A` whose union is `A`.

Formally, `P subset P(A)` is a partition of `A` if:

```text
1. For every B in P, B is nonempty.
2. For every B, B' in P, if B != B', then B cap B' = empty set.
3. union P = A.
```

**中文：** `A` 的划分是一组非空、两两不交、并起来等于 `A` 的子集。

### Equivalence Relations Give Partitions

**English:** If `R` is an equivalence relation on `A`, then the set of all equivalence classes

```text
{ [a]_R | a in A }
```

is a partition of `A`.

**中文：** 一个等价关系会把集合分成若干个等价类，这些等价类构成 `A` 的一个划分。

**Proof in English:**

```text
First, every equivalence class is nonempty, because a is in [a]_R by reflexivity.

Second, any two equivalence classes are either disjoint or equal.
Indeed, if [a]_R cap [b]_R is nonempty, then aRb, and hence [a]_R = [b]_R.

Third, their union is A.
For every a in A, a is in [a]_R, so every element of A belongs to some equivalence class.

Therefore, the equivalence classes form a partition of A.
```

**中文翻译：**

```text
首先，每个等价类非空，因为由自反性可知 a in [a]_R。

其次，任意两个等价类要么不交，要么相等。
如果 [a]_R cap [b]_R 非空，则 aRb，因此 [a]_R = [b]_R。

第三，所有等价类的并是 A。
对任意 a in A，都有 a in [a]_R，所以 A 中每个元素都属于某个等价类。

因此，所有等价类构成 A 的划分。
```

### Partitions Give Equivalence Relations

**English:** If `P` is a partition of `A`, define a relation `R` on `A` by

```text
aRb iff there exists B in P such that a in B and b in B.
```

Then `R` is an equivalence relation, and `P` is exactly the collection of equivalence classes of `R`.

**中文：** 如果 `P` 是 `A` 的一个划分，定义两个元素等价当且仅当它们在同一个划分块中，则得到一个等价关系，并且原划分正好是它的等价类集合。

**Proof of Reflexive, Symmetric, Transitive in English:**

```text
Reflexive:
Let a be in A. Since union P = A, there exists B in P such that a is in B.
Thus, a and a are in the same block B, so aRa.

Symmetric:
Suppose aRb. Then there exists B in P such that a in B and b in B.
Clearly, b in B and a in B, so bRa.

Transitive:
Suppose aRb and bRc.
Then there exist B1, B2 in P such that a,b in B1 and b,c in B2.
Since b is in both B1 and B2, and blocks of a partition are disjoint unless equal, we have B1 = B2.
Therefore, a and c are in the same block, so aRc.
```

**中文翻译：**

```text
自反：
任取 a in A。因为 union P = A，存在 B in P，使得 a in B。
所以 a 和 a 在同一个块 B 中，因此 aRa。

对称：
假设 aRb。则存在 B in P，使得 a in B 且 b in B。
显然 b 和 a 也在同一个 B 中，所以 bRa。

传递：
假设 aRb 且 bRc。
则存在 B1, B2 in P，使得 a,b in B1 且 b,c in B2。
因为 b 同时属于 B1 和 B2，而划分的不同块两两不交，所以 B1 = B2。
因此 a 和 c 在同一个块中，所以 aRc。
```

## 9. Transitive Closure and Reflexive Transitive Closure

### Transitive Closure

**English:** The transitive closure `R+` of a relation `R` on `A` is the least transitive relation containing `R`.

It can be defined by:

```text
R^1 = R
R^{n+1} = R^n o R
R+ = union_{n in Z+} R^n
```

**中文：** `R+` 是包含 `R` 的最小传递关系。直观上，`a R+ b` 表示从 `a` 到 `b` 可以经过一步或多步 `R`。

### Proof That `R+` Is Transitive

**English proof:**

```text
Suppose a R+ b and b R+ c.
Then there exist positive integers n and m such that a R^n b and b R^m c.
By the definition of composition, a R^{n+m} c.
Since n + m is positive, R^{n+m} is contained in R+.
Therefore, a R+ c.
Hence, R+ is transitive.
```

**中文翻译：**

```text
假设 a R+ b 且 b R+ c。
则存在正整数 n 和 m，使得 a R^n b 且 b R^m c。
由关系复合定义，a R^{n+m} c。
因为 n + m 是正整数，所以 R^{n+m} 包含于 R+。
因此 a R+ c。
所以 R+ 是传递的。
```

### Minimality of `R+`

**English:** If `T` is transitive and `R subset T`, then `R+ subset T`.

**Proof idea:** Prove by induction that `R^n subset T` for every positive integer `n`; then their union is also a subset of `T`.

**中文：** 如果 `T` 是传递关系且包含 `R`，那么 `R+` 必然包含于 `T`。证明思路是先归纳证明每个 `R^n subset T`，再推出它们的并也包含于 `T`。

### Reflexive Transitive Closure

**English:** The reflexive transitive closure `R*` is the least relation containing `R` that is both reflexive and transitive.

```text
R^0 = I_A
R* = union_{n in N} R^n
```

**中文：** `R*` 是包含 `R` 的最小自反传递关系。直观上，`a R* b` 表示从 `a` 到 `b` 可以经过零步或多步 `R`。

Important distinction:

```text
R+ means one or more steps.
R* means zero or more steps.
```

中文：

```text
R+ 表示一步或多步。
R* 表示零步或多步。
```

## 10. Functions as Relations 函数作为关系

### Definition

**English:** A function from `A` into `B` is a relation `F subset A x B` such that for every `x in A`, there is a unique `y in B` such that `xFy`.

**中文：** 从 `A` 到 `B` 的函数是 `A x B` 的一个关系，并且对每个 `x in A`，存在唯一的 `y in B` 与它对应。

### Domain and Codomain

**English:** `A` is called the domain of `F`, and `B` is called the codomain of `F`.

**中文：** `A` 是定义域，`B` 是陪域。

### Notation

**English:** If `F` is a function from `A` into `B`, we write `F: A -> B`.

**中文：** 若 `F` 是从 `A` 到 `B` 的函数，记为 `F: A -> B`。

### Equality of Functions

**English:** Suppose `F, G: A -> B`. Then `F = G` if and only if for all `x in A`, `F(x) = G(x)`.

**中文：** 两个同定义域和陪域的函数相等，当且仅当它们在每个输入上的函数值都相等。

### Composition

**English:** Suppose `F: B -> C` and `G: A -> B`. Then `F o G` is a function from `A` to `C`, and

```text
(F o G)(x) = F(G(x)).
```

**中文：** 先作用 `G`，再作用 `F`，得到复合函数。

### Injection, Surjection, Bijection

**Injection**

**English:** A function `f: A -> B` is injective, or one-to-one, if

```text
for all a, a' in A, if f(a) = f(a'), then a = a'.
```

**中文：** 单射：不同输入不会有相同输出。等价写法是输出相同则输入相同。

**Surjection**

**English:** A function `f: A -> B` is surjective, or onto, if

```text
for every b in B, there exists a in A such that f(a) = b.
```

**中文：** 满射：陪域中每个元素都能被某个定义域元素映到。

**Bijection**

**English:** A function is bijective if it is both injective and surjective.

**中文：** 双射：既是单射又是满射。

### Useful Proof Templates

```text
To prove f is injective:
Suppose f(a) = f(a').
We need to prove a = a'.
...
Therefore, f is injective.

To prove f is surjective:
Let b be an arbitrary element of B.
We need to find a in A such that f(a) = b.
Choose a = ...
Then f(a) = b.
Therefore, f is surjective.

To prove f is bijective:
We prove that f is both injective and surjective.
```

中文：

```text
证明单射：假设 f(a) = f(a')，推出 a = a'。
证明满射：任取 b in B，构造 a in A，使得 f(a) = b。
证明双射：分别证明单射和满射。
```

## 11. Equinumerosity 等势

### Definition

**English:** Two sets `A` and `B` are equinumerous, written `A ~ B`, if there exists a bijection from `A` to `B`.

**中文：** 如果 `A` 和 `B` 之间存在双射，则称它们等势，记为 `A ~ B`。

### Comparison by Injection

**English:** We write `A <= B` if there exists an injection from `A` into `B`.

**中文：** 如果存在从 `A` 到 `B` 的单射，则可以说 `A` 的大小不超过 `B`。

### Schroeder-Bernstein Theorem

**English:** If there is an injection from `A` into `B` and an injection from `B` into `A`, then there is a bijection from `A` to `B`.

**中文：** 如果 `A` 能单射到 `B`，`B` 也能单射到 `A`，那么 `A` 和 `B` 等势。

### Properties of Equinumerosity

**English:**

```text
A ~ A.
If A ~ B, then B ~ A.
If A ~ B and B ~ C, then A ~ C.
```

**中文：** 等势关系满足自反、对称、传递。

### Important Examples

```text
N ~ N x N.
Q is countable.
N x N x N ~ N.
[0,1] ~ [0,1).
```

中文：

```text
自然数集和自然数有序对集合等势。
有理数集可数。
三元自然数组集合仍然可数。
闭区间 [0,1] 与半开区间 [0,1) 等势。
```

## 12. Countable Sets 可数集

### Definition

**English:** A set `A` is countable if `A` is equinumerous to `N`.

**中文：** 如果集合 `A` 与自然数集 `N` 等势，则 `A` 是可数集。

### Countable Examples

**English:** The following sets are countable:

```text
N, Z+, Z, the set of even natural numbers, N x N, N x N x N, Q.
The set of finite sequences of natural numbers.
The set of finite strings.
The set of integer arithmetic expressions.
The set of polynomials with integer coefficients.
The set of algebraic numbers.
```

**中文：** 以下集合可数：

```text
自然数集、正整数集、整数集、偶自然数集、N x N、N x N x N、有理数集。
有限长自然数序列集合。
有限字符串集合。
整数算术表达式集合。
整系数多项式集合。
代数数集合。
```

### Typical Proof Idea

**English:** To prove a set is countable, construct a bijection with `N`, or show that it can be encoded by finite sequences of natural numbers.

**中文：** 证明一个集合可数，通常构造它与 `N` 的双射，或者说明它可以被有限自然数序列编码。

## 13. Function Sets and Power Sets 函数集合与幂集

### Important Equinumerosity Results

**English:**

```text
(A x B -> C) ~ (A -> (B -> C)).
(A -> B x C) ~ (A -> B) x (A -> C).
({0,1} -> A) ~ A x A.
(A -> {0,1}) ~ P(A).
If A ~ B, then P(A) ~ P(B).
```

**中文：**

```text
从 A x B 到 C 的函数，等价于从 A 到“B 到 C 的函数”的函数。
从 A 到 B x C 的函数，等价于一对函数：A 到 B 和 A 到 C。
从 {0,1} 到 A 的函数等价于 A 中有序对。
从 A 到 {0,1} 的函数等价于 A 的子集，也就是 P(A)。
如果 A 和 B 等势，那么它们的幂集也等势。
```

### Proof of `(A -> {0,1}) ~ P(A)`

**English proof:**

```text
Define F from the set of functions A -> {0,1} to P(A) by
F(f) = { a in A | f(a) = 1 }.

We prove that F is injective.
Suppose F(f_1) = F(f_2).
For any a in A, a is in F(f_1) iff a is in F(f_2).
Thus, f_1(a) = 1 iff f_2(a) = 1.
Since the only possible values are 0 and 1, f_1(a) = f_2(a) for every a.
Therefore, f_1 = f_2.

We prove that F is surjective.
Let X be an arbitrary subset of A.
Define f: A -> {0,1} by f(a) = 1 if a in X, and f(a) = 0 if a notin X.
Then F(f) = X.
Therefore, F is surjective.

Hence, F is a bijection.
```

**中文翻译：**

```text
定义从函数集合 A -> {0,1} 到 P(A) 的映射 F：
F(f) = { a in A | f(a) = 1 }。

证明 F 单射。
假设 F(f_1) = F(f_2)。
对任意 a in A，a in F(f_1) 当且仅当 a in F(f_2)。
所以 f_1(a) = 1 当且仅当 f_2(a) = 1。
由于函数值只能是 0 或 1，所以对所有 a 都有 f_1(a) = f_2(a)。
因此 f_1 = f_2。

证明 F 满射。
任取 X subset A。
定义 f: A -> {0,1}：若 a in X，则 f(a) = 1；若 a notin X，则 f(a) = 0。
于是 F(f) = X。
因此 F 满射。

所以 F 是双射。
```

## 14. Uncountable Sets and Cantor's Theorem 不可数集与 Cantor 定理

### Cantor's Theorem

**English:** For any set `X`, there is no bijection from `X` to `P(X)`.

Equivalently, `X` is not equinumerous with `P(X)`.

**中文：** 对任意集合 `X`，不存在从 `X` 到 `P(X)` 的双射。也就是说，集合不可能和自己的幂集等势。

### Cantor Diagonal Argument

**English proof:**

```text
Assume, for contradiction, that there is a bijection phi: X -> P(X).
Define
Y = { x in X | x notin phi(x) }.

Since Y is a subset of X, we have Y in P(X).
Since phi is surjective, there exists y in X such that phi(y) = Y.

Now consider whether y is in Y.

If y is in Y, then by the definition of Y, y is not in phi(y).
But phi(y) = Y, so y is not in Y, a contradiction.

If y is not in Y, then by the definition of Y, y is in phi(y).
But phi(y) = Y, so y is in Y, a contradiction.

In both cases we get a contradiction.
Therefore, no such bijection exists.
```

**中文翻译：**

```text
反设存在双射 phi: X -> P(X)。
定义
Y = { x in X | x notin phi(x) }。

因为 Y 是 X 的子集，所以 Y in P(X)。
又因为 phi 是满射，所以存在 y in X，使得 phi(y) = Y。

现在讨论 y 是否属于 Y。

如果 y in Y，那么由 Y 的定义，y notin phi(y)。
但 phi(y) = Y，所以 y notin Y，矛盾。

如果 y notin Y，那么由 Y 的定义，y in phi(y)。
但 phi(y) = Y，所以 y in Y，矛盾。

两种情况都矛盾。
因此不存在这样的双射。
```

### Consequences 推论

**English:**

```text
P(N) is uncountable.
The set of infinite sequences of natural numbers is uncountable.
R ~ 2^N.
(0,1) ~ [0,1] ~ 2^N.
The set of continuous functions from R to R is equinumerous with R.
```

**中文：**

```text
自然数集的幂集不可数。
无限自然数序列集合不可数。
实数集与 2^N 等势。
(0,1)、[0,1]、2^N 彼此等势。
从 R 到 R 的连续函数集合与 R 等势。
```

## 15. Set Theory as a Foundation 集合论作为数学基础

### Slogan

**English:** Everything is a set.

**中文：** 一切数学对象都可以用集合来构造。

### Ordered Pairs as Sets

**English:** The ordered pair `(x,y)` can be encoded as

```text
(x,y) = {{x}, {x,y}}.
```

This encoding is valid because if `(x,y) = (u,v)`, then `x = u` and `y = v`.

**中文：** 有序对可以编码成集合 `{{x}, {x,y}}`。这个定义合理，因为它能保证有序对相等时对应坐标相等。

### Natural Numbers as Sets

**English:**

```text
0 = empty set
1 = {0}
2 = {0,1}
3 = {0,1,2}
```

In general, each natural number is the set of all smaller natural numbers.

**中文：** 自然数可以用集合构造：`0` 是空集，`1` 是 `{0}`，`2` 是 `{0,1}`，以此类推。每个自然数都是所有比它小的自然数组成的集合。

### Inductive Set

**English:** A set `x` is inductive if the empty set is in `x`, and whenever `y in x`, we also have `y union {y} in x`.

**中文：** 一个集合是 inductive set，如果它包含空集，并且每当它包含 `y`，也包含 `y union {y}`。

### Definition of N

**English:** The set of natural numbers `N` is defined as the smallest inductive set.

**中文：** 自然数集 `N` 被定义为最小的归纳集合。

### Defining Z, Q, R

**English:** Integers, rational numbers, and real numbers can be constructed from natural numbers using set-theoretic encodings.

**中文：** 整数、有理数、实数都可以在自然数的基础上，通过集合编码构造出来。

### Dedekind Cuts

**English:** A real number can be represented by a Dedekind cut of rational numbers.

**中文：** 实数可以用有理数的 Dedekind 分割来表示。

### Cauchy Sequences

**English:** Real numbers can also be constructed as equivalence classes of Cauchy sequences of rational numbers.

**中文：** 实数也可以定义为有理数 Cauchy 序列的等价类。

## 16. Russell's Paradox and Restricted Set Construction

### Russell's Paradox

**English:** Consider the collection

```text
A = { a | a notin a }.
```

Then

```text
A in A iff A notin A,
```

which is a contradiction.

**中文：** 考虑“所有不属于自身的集合”组成的对象 `A`。如果 `A in A`，则按定义 `A notin A`；如果 `A notin A`，则按定义 `A in A`。这产生矛盾。

### Fixing Naive Set Theory

**English:** For any set `A` and any property `P`, the collection

```text
{ a in A | P(a) }
```

is a set. However, for an arbitrary property `P`, the collection

```text
{ a | P(a) }
```

is not guaranteed to be a set.

**中文：** 修正朴素集合论的关键是：只能在已有集合 `A` 内根据性质筛选元素，得到 `{a in A | P(a)}`。不能随便说“所有满足某性质的对象”一定构成集合。

### Primitive Constructions

**English:** The course mentions primitive constructions such as the empty set, pair sets, union, power set, and separation.

**中文：** 老师讲义中提到的基本构造包括空集、配对集合、并集、幂集和分离原则。

## 17. Common Exam Questions 常见考法

### Definition Questions

```text
Define the power set of a set A.
Define the Cartesian product A x B.
Define a binary relation from A to B.
Define an equivalence relation.
Define the equivalence class of an element.
Define a partition of a set.
Define the transitive closure of a relation.
Define a function from A into B.
Define injection, surjection and bijection.
Define countability.
State Cantor's Theorem.
```

中文：

```text
定义幂集。
定义笛卡尔积。
定义从 A 到 B 的二元关系。
定义等价关系。
定义元素的等价类。
定义集合的划分。
定义关系的传递闭包。
定义从 A 到 B 的函数。
定义单射、满射、双射。
定义可数性。
陈述 Cantor 定理。
```

### Proof Questions

```text
Prove that if A subset B, then P(A) subset P(B).
Prove that A = union P(A).
Prove that P(A) cap P(B) = P(A cap B).
Prove that a relation is an equivalence relation.
Prove that equivalence classes form a partition.
Prove that a partition induces an equivalence relation.
Prove that R+ is transitive.
Prove that A -> {0,1} is equinumerous with P(A).
Prove Cantor's Theorem.
Prove that P(N) is uncountable.
```

中文：

```text
证明 A subset B 推出 P(A) subset P(B)。
证明 A = union P(A)。
证明 P(A) cap P(B) = P(A cap B)。
证明某关系是等价关系。
证明等价类构成划分。
证明划分诱导等价关系。
证明 R+ 是传递关系。
证明 A 到 {0,1} 的函数集合与 P(A) 等势。
证明 Cantor 定理。
证明 P(N) 不可数。
```

## 18. High-Frequency English Sentences 高频英文句式

### Set Proofs

```text
Let x be an arbitrary element of A.
By the definition of subset, it suffices to show that x is in B.
By the definition of power set, X subset A.
By the definition of general union, there exists Y in A such that x is in Y.
We prove the equality by proving two inclusions.
The reverse inclusion is proved similarly.
```

### Relation Proofs

```text
We first prove that R is reflexive.
Suppose aRb. We need to show bRa.
Suppose aRb and bRc. We need to show aRc.
Thus, R is reflexive, symmetric and transitive, so R is an equivalence relation.
```

### Function Proofs

```text
We prove that f is injective.
Suppose f(a) = f(a').
We prove that f is surjective.
Let b be an arbitrary element of B.
Choose a = ...
Then f(a) = b.
```

### Cardinality Proofs

```text
We construct a bijection from A to B.
It remains to prove that this map is injective and surjective.
By Schroeder-Bernstein's Theorem, it suffices to construct injections in both directions.
Assume, for contradiction, that there exists a bijection phi: X -> P(X).
Define Y = { x in X | x notin phi(x) }.
This leads to a contradiction.
Therefore, no such bijection exists.
```

## 19. 最后背诵清单 Must-Memorize

```text
A subset B iff every element of A is an element of B.
A = B iff A subset B and B subset A.
P(A) is the set of all subsets of A.
A x B is the set of all ordered pairs (a,b) with a in A and b in B.
A binary relation from A to B is a subset of A x B.
An equivalence relation is a relation that is reflexive, symmetric and transitive.
[a]_R = { b in A | aRb }.
A partition of A is a collection of disjoint nonempty subsets of A whose union is A.
The transitive closure R+ is the least transitive relation containing R.
A function from A into B is a relation assigning each x in A a unique y in B.
A set A is countable if A is equinumerous to N.
Two sets are equinumerous if there exists a bijection between them.
For any set X, there is no bijection from X to P(X).
```

中文：

```text
A 是 B 的子集，当且仅当 A 中每个元素都属于 B。
A = B 当且仅当 A subset B 且 B subset A。
P(A) 是 A 的所有子集组成的集合。
A x B 是所有 (a,b) 组成的集合，其中 a in A 且 b in B。
从 A 到 B 的二元关系是 A x B 的子集。
等价关系是自反、对称、传递的关系。
[a]_R = { b in A | aRb }。
A 的划分是一组两两不交、非空、并起来等于 A 的子集。
传递闭包 R+ 是包含 R 的最小传递关系。
从 A 到 B 的函数是把每个 x in A 对应到唯一 y in B 的关系。
A 可数，当且仅当 A 与 N 等势。
两个集合等势，当且仅当它们之间存在双射。
对任意集合 X，不存在从 X 到 P(X) 的双射。
```

## 20. 复习优先级

### 第一优先级

1. 集合相等的双向包含证明。
2. `P(A) subset P(B)`、`A = union P(A)`、`P(A) cap P(B) = P(A cap B)`。
3. 等价关系的三条性质。
4. 等价类与划分的相互对应。
5. 函数、单射、满射、双射定义。
6. Cantor's Theorem 的对角线证明。

### 第二优先级

1. 关系的逆、复合及性质。
2. 传递闭包 `R+` 和自反传递闭包 `R*`。
3. 等势、可数、Schroeder-Bernstein Theorem。
4. `(A -> {0,1}) ~ P(A)` 的证明。
5. `P(N)` 不可数、`Q` 可数。

### 第三优先级

1. 自然数作为集合的构造。
2. Dedekind cuts 和 Cauchy sequences 构造实数。
3. Russell's paradox 和分离原则。

