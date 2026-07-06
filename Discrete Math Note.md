# 离散数学期末复习提纲与英文表达

整理依据：`Notes 3.2.pdf` 到 `Notes 6.17.pdf` 的课堂讲义。

## 1. 课程总提纲

这门课的主线不是“计算题大全”，而是“用英文和形式符号写清楚定义、定理和证明”。期末很可能考定义辨析、证明补全、形式化表达、关系/函数/图论性质判断，以及常见定理的证明思路。

### A. 图论 Graph Theory

1. 图的基本概念
   - graph, vertex, edge, endpoint
   - directed / undirected graph
   - loop, multiple edges / parallel edges
   - adjacency, incidence, neighbourhood
   - degree, in-degree, out-degree
   - Handshaking Theorem

2. 路径、回路、连通性
   - path, simple path
   - circuit, simple circuit
   - connected vertices, connected graph
   - subgraph, proper subgraph, induced subgraph
   - connected component
   - directed graph 中的 reachability, mutual reachability, strongly connected component

3. 树 Trees
   - tree: connected undirected graph without simple circuits
   - leaf, cut edge
   - tree 的等价刻画
   - spanning tree
   - weighted graph, minimum spanning tree
   - Prim's algorithm, Kruskal's algorithm

4. 有根树和 DFS
   - rooted tree, root, level, height
   - parent, child, siblings
   - ancestor, descendant
   - subtree
   - m-ary tree, binary tree
   - DFS process
   - tree edge, back edge
   - DFS tree forms a spanning tree
   - Tarjan's algorithm for finding bridges

### B. 命题逻辑和一阶逻辑 Logic

1. 自然语言到逻辑表达
   - universal statement: every / all
   - existential statement: some / there exists
   - unique existence
   - injective / surjective 的一阶表达

2. 形式证明系统
   - derivation notation: Gamma |- phi
   - assumption
   - weakening
   - substitution
   - and-intro, and-elim
   - or-intro, or-elim / case analysis
   - contradiction, excluded middle, double negation
   - contraposition, de Morgan
   - implication introduction, modus ponens

3. 一阶逻辑
   - variables, constants, function symbols, predicate symbols
   - terms and propositions
   - free occurrence, bound occurrence
   - open proposition, closed proposition
   - syntactic replacement
   - forall-intro, forall-elim
   - exists-intro, exists-elim
   - nested quantifiers, negated quantifiers, restricted domains

### C. 集合、关系、函数 Set Theory, Relations and Functions

1. 朴素集合论
   - membership, set equality, subset
   - union, intersection, set difference
   - empty set
   - singleton / finite set notation
   - power set
   - general union, indexed union, indexed intersection
   - ordered pair, Cartesian product

2. 二元关系
   - relation from A to B
   - relation on A
   - inverse relation
   - relation composition
   - reflexive, symmetric, antisymmetric, transitive
   - equivalence relation
   - equivalence class
   - partition
   - equivalence relations and partitions correspond to each other
   - transitive closure and reflexive transitive closure

3. 函数
   - function as a relation
   - domain, codomain
   - composition of functions
   - injection, surjection, bijection
   - inverse of a bijection

### D. 基数和集合论基础 Cardinality and Foundations

1. 等势和可数
   - injection-based comparison A <= B
   - equinumerosity A ~ B
   - Schroeder-Bernstein Theorem
   - N ~ N x N
   - Q is countable
   - finite sequences / strings / integer polynomials are countable

2. 不可数
   - Cantor's Theorem: no bijection X -> P(X)
   - P(N) is uncountable
   - infinite sequences of natural numbers are uncountable
   - R ~ 2^N
   - continuous functions R -> R have cardinality R

3. 集合论作为数学基础
   - ordered pairs encoded as sets
   - natural numbers as sets
   - inductive set and the definition of N
   - defining addition and transitive closure set-theoretically
   - defining Z, Q, R
   - Dedekind cuts, Cauchy sequences
   - Russell's paradox
   - restricted set construction: separation, empty set, pair set, union, power set

## 2. 详细知识点梳理

### 2.1 图的基本定义

图是一个 ordered pair `G = (V, E)`，其中 `V` 是 vertices 的集合，`E` 是 edges 的集合。每条 edge 有两个 endpoints，可以相同，也可以不同。相同端点形成 loop；两点之间多条边叫 multiple edges 或 parallel edges。

无向图中：

- `u` and `v` are adjacent / neighbours：存在一条边连接它们。
- edge `e` is incident with `u` and `v`：`e` 以 `u, v` 为端点。
- `N(v)` 是 `v` 的所有 neighbours。
- `deg(v)` 是 incident with `v` 的边数，loop 对 degree 贡献 2。

握手定理：

```text
For a finite undirected graph G = (V, E),
sum_{v in V} deg(v) = 2|E|.
```

重要推论：

```text
An undirected graph has an even number of vertices of odd degree.
```

有向图中：

- edge from `u` to `v`: `u` is the initial vertex, `v` is the terminal vertex.
- `deg^-(v)` 是 in-degree。
- `deg^+(v)` 是 out-degree。

```text
For a finite directed graph G = (V, E),
|E| = sum deg^+(v) = sum deg^-(v).
```

### 2.2 Path, Circuit and Connectivity

Path of length `n` from `u` to `v` 是边序列 `e_1, ..., e_n`，配套顶点序列：

```text
u = x_0, x_1, ..., x_{n-1}, x_n = v
```

若没有重复边，则为 simple path。注意老师讲义中 simple path 是以“不重复边”为准。

Circuit 是从 `u` 回到 `u` 的 positive length path。Simple circuit 是没有重复边的 circuit。

无向图中 connected 的三个性质：

- reflexive: every vertex is connected to itself.
- symmetric: if `u` is connected to `v`, then `v` is connected to `u`.
- transitive: if `u` is connected to `v` and `v` is connected to `w`, then `u` is connected to `w`.

Connected graph:

```text
An undirected graph is connected if every pair of vertices is connected.
```

Connected component 是 maximal connected subgraph。非空无向图的 connected components 是由如下顶点集合诱导出的 induced subgraphs：

```text
{ v in V | v is connected to u }
```

有向图中：

- reachable from `u`: 从 `u` 有 directed path 到该点。
- mutually reachable: `u` 到 `v`、`v` 到 `u` 都有 path。
- strongly connected: 每对点 mutually reachable。
- strongly connected component: maximal strongly connected subgraph。

### 2.3 树 Trees

定义：

```text
A tree is a connected nonempty undirected graph without simple circuits.
```

核心性质：

- Adding an edge to a tree creates a simple circuit.
- Removing an edge from a tree makes it disconnected.
- A tree with at least two vertices has at least two leaves.
- A tree with `n` vertices has `n - 1` edges.

树的等价刻画，考试很容易考：

```text
For an undirected graph G = (V, E), the following are equivalent:
1. G is a tree.
2. G is connected and |E| = |V| - 1.
3. G contains no simple circuits and |E| = |V| - 1.
4. G is connected and every edge is a cut edge.
5. G contains no simple circuits, and adding any edge creates a simple circuit.
6. There is a unique simple path between any two vertices.
```

复习建议：这 6 条不要只背，要会互相推出。尤其常见证明路线是：

```text
connected + no simple circuits
=> unique simple path
=> removing any edge disconnects
=> |E| = |V| - 1
```

### 2.4 Spanning Tree and Minimum Spanning Tree

Spanning tree:

```text
A spanning tree of G is a subgraph of G that is a tree containing every vertex of G.
```

定理：

```text
An undirected graph is connected if and only if it has a spanning tree.
```

证明思路：

- 如果有 spanning tree，则 tree 中任意两点有 path，所以原图 connected。
- 如果原图 connected，不断从 simple circuit 中删边，连通性保持，最终得到 tree。

Weighted graph:

```text
A weighted graph is a graph together with a function assigning a real number to each edge.
```

Minimum spanning tree:

```text
A minimum spanning tree is a spanning tree whose total weight is minimum among all spanning trees.
```

Prim's algorithm:

1. 从任意 singleton vertex 开始。
2. 每一步选一条最小权重边，连接当前 tree 内外两个顶点，并且加入后仍是 tree。
3. 直到有 `|V| - 1` 条边。

Prim 正确性证明关键词：

- induction
- minimum spanning tree containing the current partial tree
- exchange argument
- replace an edge without increasing total weight

Kruskal's algorithm:

1. 从所有顶点、空边集开始。
2. 按权重从小到大加入边，但不能产生 simple circuit。
3. 最终得到 minimum spanning tree。

Kruskal 正确性关键词：

- selected edge is necessary
- if lighter edges could connect the two endpoints, adding this edge would create a circuit
- induction on the number of chosen edges

### 2.5 Rooted Trees and DFS

Rooted tree 是指定了 root 的 tree。

重要概念：

- level of `v`: root 到 `v` 的 unique simple path length。
- height: 最大 level。
- parent: `v != r` 时，root 到 `v` 的 path 上紧挨着 `v` 的前一个顶点。
- child: parent 的反向关系。
- siblings: same parent。
- ancestor: root 到 `v` 的 path 上，包含 root，不包含 `v`。
- descendant: 以某点为 ancestor 的点。
- leaf in rooted tree: no children。
- internal vertex: has at least one child。
- subtree at `v`: `v` 和所有 descendants 诱导出的子图，以 `v` 为 root。

有根树常用结论：

- ancestor 关系有传递性。
- descendant 关系有传递性。
- subtree at any vertex is a tree。
- An m-ary tree of height `h` has at most `m^h` leaves。

DFS：

- 固定起点。
- 尽量沿未访问点前进。
- 不能前进时回溯。
- forward move 经过的边叫 tree edge。
- 其他边叫 back edge。

DFS 核心定理：

```text
All tree edges of a DFS process of a connected undirected graph form a spanning tree.
```

对于 connected graph，DFS 有：

- `n - 1` forward steps。
- `n - 1` backward steps。
- back edge 总是连向 ancestor, descendant, or itself。

Tarjan bridge algorithm：

- `dfn(u)`: 第一次访问 `u` 的时间。
- `low(u)`: 从 `u` 的 DFS 子树通过 tree/back edges 能回到的最小 `dfn`。
- 若 `low(v) = dfn(v)`，则连接 `u` 与 `v` 的 tree edge 是 bridge。

### 2.6 自然语言与逻辑表达

常见翻译模板：

```text
Every A is B.
@x. A(x) -> B(x)

Some A is B.
exists x. A(x) and B(x)

There is a unique A satisfying B.
exists x. (A(x) and B(x) and forall y. ((A(y) and B(y)) -> y = x))

f is injective.
forall x forall y. f(x) = f(y) -> x = y

f is surjective.
forall y exists x. f(x) = y
```

注意：

- “所有 A 都 B”通常写成 implication。
- “存在 A 且 B”通常写成 conjunction。
- “unique” 必须同时表达 existence 和 uniqueness。

### 2.7 命题逻辑证明规则

记号：

```text
Gamma |- phi
```

意思是：from assumptions `Gamma`, we can derive `phi`。

基础规则：

- assumption: if `phi in Gamma`, then `Gamma |- phi`.
- weakening: if `Gamma subset Gamma'` and `Gamma |- phi`, then `Gamma' |- phi`.
- substitution: if `Gamma |- phi` and `Gamma, phi |- psi`, then `Gamma |- psi`.

合取：

- and-intro: from `phi` and `psi`, derive `phi and psi`。
- and-elim1: from `phi and psi`, derive `phi`。
- and-elim2: from `phi and psi`, derive `psi`。
- and-comm: `phi and psi` iff `psi and phi`。
- and-assoc: `(phi and psi) and theta` iff `phi and (psi and theta)`。

析取：

- or-intro1: from `phi`, derive `phi or psi`。
- or-intro2: from `psi`, derive `phi or psi`。
- or-elim / or-L: if both cases imply the same conclusion, then the disjunction implies it。
- or-comm, or-assoc。

否定和矛盾：

- contradiction: if `Gamma |- phi` and `Gamma |- not phi`, then `Gamma |- psi`。
- excluded-middle: `|- phi or not phi`。
- case-analysis: prove conclusion from `phi` and from `not phi` separately。
- double-negation: `phi` iff `not not phi`。
- de Morgan:
  - `not (phi and psi)` iff `not phi or not psi`
  - `not (phi or psi)` iff `not phi and not psi`

蕴含：

- implies-intro: if `Gamma, phi |- psi`, then `Gamma |- phi -> psi`。
- modus ponens: from `phi -> psi` and `phi`, derive `psi`。
- transitivity: from `phi -> psi` and `psi -> theta`, derive `phi -> theta`。
- contraposition: `phi -> psi` iff `not psi -> not phi`。

### 2.8 一阶逻辑

语法：

- variable symbols: `x, y, z, ...`
- constant symbols: `c_1, c_2, ...`
- function symbols: `f, g, h, ...`
- predicate symbols: `P, Q, R, ...`
- terms: variables, constants, and function applications。
- propositions: predicate applications, conjunction, disjunction, negation, quantifiers 等。

Free and bound occurrence：

- 在 `forall x. phi` 和 `exists x. phi` 中，`x` 的出现是 bound occurrence。
- 没被量词绑定的变量出现是 free occurrence。
- 有 free variable 的 proposition 是 open proposition。
- 没有 free variable 的 proposition 是 closed proposition。

Universal quantifier：

- forall-intro: if `Gamma |- phi(x)` and `x` is irrelevant with `Gamma`, then `Gamma |- forall x. phi(x)`。
- forall-elim: from `forall x. phi(x)`, derive `phi(t)`。

Existential quantifier：

- exists-intro: from `phi(t)`, derive `exists x. phi(x)`。
- exists-elim: if from a generic witness `x` satisfying `phi(x)` one can prove `psi`, and `x` is irrelevant with assumptions/conclusion, then from `exists x. phi(x)` derive `psi`。

常见量词等价：

```text
not forall x. phi(x)  iff  exists x. not phi(x)
not exists x. phi(x)  iff  forall x. not phi(x)

forall x forall y. phi(x,y)  iff  forall y forall x. phi(x,y)
exists x exists y. phi(x,y)  iff  exists y exists x. phi(x,y)
exists x forall y. phi(x,y)  implies  forall y exists x. phi(x,y)
```

注意最后一个通常不能反推。

### 2.9 集合论基本操作

集合相等：

```text
x = y iff for every z, z in x iff z in y.
```

子集：

```text
x subset y iff for every z, if z in x then z in y.
x = y iff x subset y and y subset x.
```

基本操作：

- union: `x union y`
- intersection: `x cap y`
- difference: `x \ y`
- empty set: no element
- power set: `P(x) = { y | y subset x }`
- general union: `union x`
- Cartesian product: `x x y = { (u,v) | u in x and v in y }`

常见证明方法：

- 要证 `A subset B`：取任意 `x in A`，推出 `x in B`。
- 要证 `A = B`：分别证 `A subset B` 和 `B subset A`。
- 要证 `x in union A`：找一个 `Y in A` 且 `x in Y`。
- 要证 `X in P(A)`：证 `X subset A`。

讲义中的例子：

```text
If A subset B, then P(A) subset P(B).
If A subset B, then union A subset union B.
A = union P(A).
P(A) cap P(B) = P(A cap B).
```

### 2.10 二元关系

定义：

```text
A binary relation from A to B is a subset of A x B.
A binary relation on A is a subset of A x A.
```

记号：`aRb` 表示 `(a,b) in R`。

性质：

- reflexive: for all `a in A`, `aRa`。
- symmetric: if `aRb`, then `bRa`。
- antisymmetric: if `aRb` and `bRa`, then `a = b`。
- transitive: if `aRb` and `bRc`, then `aRc`。

关系运算：

- inverse relation: `R^{-1} = { (x,y) in B x A | yRx }`
- composition: `S o R = { (x,z) | exists y. xRy and ySz }`

重要性质：

```text
(R^{-1})^{-1} = R
(S o R)^{-1} = R^{-1} o S^{-1}
R o (S o T) = (R o S) o T
R is reflexive iff I_A subset R
R is symmetric iff R = R^{-1}
R is transitive iff R o R subset R
R is antisymmetric iff R cap R^{-1} subset I_A
```

### 2.11 等价关系和划分

Equivalence relation:

```text
R is an equivalence relation on A iff R is reflexive, symmetric and transitive.
```

Equivalence class:

```text
[a]_R = { b in A | aRb }.
```

核心定理：

```text
aRb iff [a]_R = [b]_R.
aRb iff [a]_R cap [b]_R is nonempty.
```

Partition:

```text
A partition of A is a collection of disjoint nonempty subsets of A whose union is A.
```

等价关系和划分的对应：

- 若 `R` 是 `A` 上的 equivalence relation，则所有 equivalence classes 构成 `A` 的 partition。
- 若 `P` 是 `A` 的 partition，则定义

```text
aRb iff there exists B in P such that a in B and b in B
```

则 `R` 是 equivalence relation，且 `P` 正好是它的所有 equivalence classes。

### 2.12 Transitive Closure and Reflexive Transitive Closure

Transitive closure `R+` 是包含 `R` 的最小 transitive relation。

用关系幂表示：

```text
R^1 = R
R^{n+1} = R^n o R
R+ = union_{n in Z+} R^n
```

关键证明：

- `R subset R+`
- `R+` is transitive
- 若 `R subset T` 且 `T` transitive，则 `R+ subset T`

Reflexive transitive closure `R*` 是包含 `R` 的最小 reflexive and transitive relation。

```text
R^0 = I_A
R* = union_{n in N} R^n
```

直观理解：

- `R+`: one or more steps。
- `R*`: zero or more steps。

### 2.13 Functions

函数是特殊的关系：

```text
F subset A x B is a function from A into B iff
for every x in A, there exists a unique y in B such that xFy.
```

记号：`F: A -> B`，`F(x)` 是唯一满足 `(x, F(x)) in F` 的元素。

函数相等：

```text
F = G iff for all x in A, F(x) = G(x).
```

复合：

```text
If F: B -> C and G: A -> B, then F o G: A -> C
(F o G)(x) = F(G(x)).
```

特殊函数：

- injection / one-to-one: `f(a) = f(a') -> a = a'`。
- surjection / onto: for every `b in B`, exists `a in A` such that `f(a) = b`。
- bijection: both injection and surjection。

复合性质：

- injection o injection is injection。
- surjection o surjection is surjection。
- if `F o G` is injection, then `G` is injection。
- if `F o G` is surjection, then `F` is surjection。
- inverse of a bijection is also a bijection。

### 2.14 Equinumerosity and Countability

记号：

- `A <= B`: there exists an injection from `A` into `B`。
- `A ~ B`: there exists a bijection from `A` into `B`。

Schroeder-Bernstein Theorem:

```text
If there is an injection A -> B and an injection B -> A,
then there is a bijection A -> B.
```

等势的基本性质：

- reflexive: `A ~ A`
- symmetric: if `A ~ B`, then `B ~ A`
- transitive: if `A ~ B` and `B ~ C`, then `A ~ C`

重要结果：

```text
N ~ N x N
N ~ Q
N x N x N ~ N
```

Countable:

```text
A set A is countable if A ~ N.
```

讲义中 countable 的集合：

- `N`
- positive integers
- `Z`
- even natural numbers
- `N x N`
- `N x N x N`
- `Q`
- finite sequences of natural numbers
- finite strings
- integer arithmetic expressions
- polynomials with integer coefficients
- algebraic numbers

### 2.15 Uncountability and Cantor's Theorem

Cantor's Theorem:

```text
For any set X, there is no bijection from X to P(X).
```

证明思路：diagonal argument。

假设有 bijection `phi: X -> P(X)`，定义：

```text
Y = { x in X | x notin phi(x) }.
```

因为 `Y in P(X)`，若 `phi` 是 surjection，则存在 `y` 使得 `phi(y) = Y`。

然后：

- 若 `y in Y`，由 `Y` 定义得 `y notin phi(y) = Y`，矛盾。
- 若 `y notin Y`，由 `Y` 定义得 `y in phi(y) = Y`，矛盾。

所以不存在这样的 bijection。

其他重要结果：

```text
A -> {0,1} is equinumerous with P(A).
P(N) is uncountable.
The set of infinite sequences of natural numbers is uncountable.
R ~ 2^N.
(0,1) ~ [0,1] ~ 2^N.
The set of continuous functions from R into R is equinumerous with R.
```

函数集合的基数常用等价：

```text
(A x B -> C) ~ (A -> (B -> C))
(A -> B x C) ~ (A -> B) x (A -> C)
({0,1} -> A) ~ A x A
(A -> {0,1}) ~ P(A)
```

### 2.16 Set Theory as Foundation

老师最后部分强调：Everything is a set。

Ordered pair 的集合编码：

```text
(x,y) = {{x}, {x,y}}
```

关键性质：

```text
If (x,y) = (u,v), then x = u and y = v.
```

自然数的集合编码：

```text
0 = empty set
1 = {0}
2 = {0,1}
3 = {0,1,2}
```

Inductive set:

```text
A set x is inductive iff empty set in x and
for every y in x, y union {y} is also in x.
```

`N` 是最小 inductive set。

朴素集合论问题：

Russell's paradox:

```text
A = { a | a notin a }
Then A in A iff A notin A.
```

解决思想：不能任意用性质构造全体集合，只能在已有集合内 separation：

```text
For any set A and property P, { a in A | P(a) } is a set.
But { a | P(a) } is not guaranteed to be a set.
```

## 3. 常用英文题目与答题语句

### 3.1 题目常见动词

- Define ...：给出定义。
- Prove that ...：证明。
- Show that ...：证明或说明。
- Suppose / Assume that ...：假设。
- Let ... be ...：设。
- Determine whether ...：判断是否成立。
- Give an example of ...：举例。
- Give a counterexample to ...：给反例。
- Construct ...：构造。
- Find ...：求出。
- Describe ...：描述。
- Explain why ...：解释原因。
- Complete the proof ...：补全证明。
- Translate the following sentence into first-order logic：翻译成一阶逻辑。
- Which of the following are terms/propositions?：判断语法是否合法。

### 3.2 证明开头

```text
Proof.
Let G = (V, E) be an undirected graph.
Suppose that ...
Assume, for contradiction, that ...
We prove the statement by induction on n.
It suffices to prove that ...
We prove both inclusions.
First, we show that A is a subset of B.
Conversely, we show that B is a subset of A.
```

### 3.3 证明集合包含和相等

```text
Let x be an arbitrary element of A.
By the definition of subset, it suffices to show that x is in B.
Since x is in A, ...
Therefore, x is in B.
Hence, A is a subset of B.

To prove A = B, it suffices to prove A subset B and B subset A.
The first inclusion follows from ...
The reverse inclusion is similar / follows from ...
Thus, A = B.
```

### 3.4 证明存在性

```text
We construct such an element as follows.
Let x = ...
Then x satisfies ...
Therefore, there exists an x such that ...
```

### 3.5 证明唯一性

```text
Suppose x and y both satisfy the required property.
We need to show that x = y.
By the assumption, ...
Therefore, x = y.
Hence, the desired element is unique.
```

### 3.6 反证法

```text
Assume, for contradiction, that the statement is false.
Then there exists ...
This contradicts ...
Therefore, our assumption is false.
Hence, the statement is true.
```

### 3.7 归纳法

```text
We prove the statement by induction on n.
Base case: When n = 0, ...
Induction hypothesis: Assume the statement holds for n = k.
Induction step: We prove that it holds for n = k + 1.
By the induction hypothesis, ...
Therefore, the statement holds for k + 1.
By induction, the statement holds for all n.
```

### 3.8 图论证明常用句

```text
Since G is connected, there is a path between any two vertices.
Since G contains no simple circuits, ...
Adding this edge creates a simple circuit.
Removing this edge disconnects the graph.
There is a unique simple path between u and v.
This contradicts the fact that T is a tree.
Therefore, the graph is connected.
Therefore, the graph contains no simple circuit.
Hence, G is a tree.
```

### 3.9 最小生成树证明常用句

```text
Let T be the current partial tree.
Choose an edge e of minimum weight among all eligible edges.
We show that there exists a minimum spanning tree containing T.
If e is already in the minimum spanning tree, we are done.
Otherwise, adding e creates a cycle.
On this cycle, there is an edge e' crossing the same cut.
By the choice of e, w(e) <= w(e').
Replacing e' by e does not increase the total weight.
Thus, we obtain another minimum spanning tree containing the new partial tree.
```

### 3.10 逻辑证明常用句

```text
By assumption, ...
By weakening, ...
By substitution, ...
By and-introduction, ...
By and-elimination, ...
By or-introduction, ...
By or-elimination / case analysis, ...
By modus ponens, ...
By implication introduction, ...
By contradiction, ...
By excluded middle, ...
By double negation, ...
By contraposition, ...
By de Morgan's law, ...
```

### 3.11 量词证明常用句

```text
Let x be arbitrary.
Since x was arbitrary, we have proved the universal statement.
By universal elimination, ...
By universal introduction, ...
By existential introduction, ...
By existential elimination, let x be such that ...
The variable x does not occur freely in the assumptions.
Therefore, the use of forall-introduction is valid.
```

### 3.12 关系证明常用句

```text
We first prove that R is reflexive.
Let a be an arbitrary element of A. Then aRa.
Thus, R is reflexive.

We prove that R is symmetric.
Suppose aRb. We need to show bRa.

We prove that R is antisymmetric.
Suppose aRb and bRa. We need to show a = b.

We prove that R is transitive.
Suppose aRb and bRc. We need to show aRc.
```

### 3.13 等价类和划分常用句

```text
Let [a] denote the equivalence class of a.
By definition, x is in [a] iff aRx.
Since R is transitive, ...
Since R is symmetric, ...
Since R is reflexive, ...
Therefore, [a] = [b].
The equivalence classes are pairwise disjoint.
Their union is A.
Hence, they form a partition of A.
```

### 3.14 函数证明常用句

```text
We show that f is injective.
Suppose f(a) = f(a').
Then ...
Therefore, a = a'.

We show that f is surjective.
Let b be an arbitrary element of B.
We need to find a in A such that f(a) = b.
Choose a = ...
Then f(a) = b.

Since f is both injective and surjective, f is a bijection.
```

### 3.15 可数与不可数证明常用句

```text
We construct a bijection from A to B.
It remains to prove that this map is injective and surjective.
By Schroeder-Bernstein's Theorem, it suffices to construct injections in both directions.

Assume, for contradiction, that there is a bijection phi: X -> P(X).
Define Y = { x in X | x is not in phi(x) }.
Since phi is surjective, there exists y in X such that phi(y) = Y.
If y is in Y, then y is not in phi(y), a contradiction.
If y is not in Y, then y is in phi(y), a contradiction.
Therefore, no such bijection exists.
```

## 4. 期末复习优先级

### 第一优先级：最可能考证明或补全

1. Tree 的等价刻画。
2. Spanning tree 存在当且仅当 graph connected。
3. Prim/Kruskal correctness 的 exchange argument。
4. DFS tree forms a spanning tree。
5. 命题逻辑推导规则。
6. forall / exists 的 introduction 和 elimination。
7. 集合相等证明：双向包含。
8. equivalence relation 与 partition 的对应。
9. transitive closure `R+` 的定义与最小性。
10. Cantor diagonal argument。

### 第二优先级：常考定义和判断

1. graph, path, circuit, connected component。
2. strongly connected component。
3. rooted tree 的 parent/child/ancestor/descendant/subtree。
4. FOL terms/propositions/free variables。
5. reflexive/symmetric/antisymmetric/transitive。
6. injection/surjection/bijection。
7. countable / uncountable。
8. power set, Cartesian product, general union。

### 第三优先级：理解型内容

1. Schroeder-Bernstein Theorem 的构造证明。
2. 函数集合的等势公式。
3. real numbers 的集合论构造。
4. Russell's paradox 和 restricted set construction。

## 5. 最后背诵清单

考前至少能用英文流畅写出：

```text
A tree is a connected nonempty undirected graph without simple circuits.
A spanning tree of G is a subgraph of G that is a tree containing every vertex of G.
An undirected graph is connected if and only if it has a spanning tree.
A relation R on A is an equivalence relation iff it is reflexive, symmetric and transitive.
A partition of A is a collection of pairwise disjoint nonempty subsets of A whose union is A.
A function from A into B is a relation F subset A x B such that every x in A is related to a unique y in B.
The transitive closure R+ is the least transitive relation containing R.
The reflexive transitive closure R* is the least reflexive and transitive relation containing R.
A set A is countable if there is a bijection from N to A.
Two sets A and B are equinumerous if there is a bijection from A to B.
```

最实用的答题句：

```text
It suffices to prove ...
Let x be arbitrary.
By the definition of ...
This contradicts ...
Therefore, ...
Hence, ...
Qed.
```
