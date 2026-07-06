# 图论复习总结 
依据：`Notes 3.2.pdf`, `Notes 3.9.pdf`, `Notes 3.10.pdf`, `Notes 3.16.pdf`, `Notes 3.23.pdf`, `Notes 3.25.pdf`，以及 `Notes 4.13.pdf` 中 Prim 算法证明相关内容。

目标：每个核心知识点先给英文表述，再给中文解释。考试时可以优先背英文句子，中文帮助理解。

## 1. 总体提纲 Outline

### English

The graph theory part of this course mainly covers:

1. Basic definitions of graphs: vertices, edges, endpoints, directed and undirected graphs, loops, multiple edges.
2. Degree theory: adjacency, incidence, neighbourhood, degree, in-degree, out-degree, and the Handshaking Theorem.
3. Paths and circuits: path, simple path, circuit, simple circuit.
4. Connectivity: connected graph, connected component, induced subgraph, reachability, strongly connected component.
5. Trees: equivalent characterizations of trees, leaves, cut edges, unique simple paths.
6. Spanning trees and minimum spanning trees: Prim's algorithm and Kruskal's algorithm.
7. Rooted trees: root, level, height, parent, child, ancestor, descendant, subtree, m-ary tree.
8. Depth-first search: DFS process, tree edges, back edges, DFS spanning tree, bridge-finding by Tarjan's algorithm.

### 中文

图论部分主要考“定义是否清楚、性质是否会证明、算法正确性是否能讲出核心逻辑”。尤其要会用英文写：树的定义和等价刻画、连通块、生成树、最小生成树算法、DFS 相关性质。

## 2. Basic Definitions of Graphs 图的基本定义

### Graph

**English:** A graph is an ordered pair `G = (V, E)`, where `V` is a set of vertices and `E` is a set of edges. Every edge has two vertices associated with it, called its endpoints.

**中文：** 图是一个有序对 `G = (V, E)`，其中 `V` 是顶点集合，`E` 是边集合。每条边都有两个关联的顶点，称为端点。

### Directed and Undirected Graphs

**English:** In an undirected graph, an edge connects two endpoints without direction. In a directed graph, an edge has an initial vertex and a terminal vertex.

**中文：** 无向图的边没有方向；有向图的边有起点和终点。

### Loops and Multiple Edges

**English:** A loop is an edge whose two endpoints are identical. Multiple edges, also called parallel edges, are different edges with the same endpoints.

**中文：** loop 是两个端点相同的边，也就是自环。multiple edges 或 parallel edges 是端点相同但彼此不同的多条边。

### Exam Wording

```text
Let G = (V, E) be a graph.
Let u and v be vertices of G.
Let e be an edge whose endpoints are u and v.
```

中文意思：

```text
设 G = (V, E) 是一个图。
设 u 和 v 是 G 的顶点。
设 e 是一条以 u 和 v 为端点的边。
```

## 3. Adjacency, Incidence, Neighbourhood, Degree

### Adjacency and Incidence

**English:** In an undirected graph, two vertices `u` and `v` are adjacent, or neighbours, if there is an edge whose endpoints are `u` and `v`. If the endpoints of an edge `e` are `u` and `v`, then `e` is incident with `u` and `v`.

**中文：** 如果有一条边连接 `u` 和 `v`，则 `u` 和 `v` 相邻，是 neighbours。如果边 `e` 的端点是 `u` 和 `v`，则 `e` incident with `u` and `v`，即这条边与这两个点关联。

### Neighbourhood

**English:** The neighbourhood `N(v)` is the set of all neighbours of `v`.

**中文：** `N(v)` 表示 `v` 的所有邻居顶点组成的集合。

### Degree

**English:** The degree of a vertex `v`, denoted by `deg(v)`, is the number of edges incident with `v`. A loop contributes twice to the degree.

**中文：** `deg(v)` 是与 `v` 关联的边数。注意：自环对度数贡献 2。

### Directed Degrees

**English:** In a directed graph, the in-degree `deg^-(v)` is the number of edges ending at `v`, and the out-degree `deg^+(v)` is the number of edges starting from `v`.

**中文：** 在有向图中，入度是指向 `v` 的边数，出度是从 `v` 出发的边数。

## 4. Handshaking Theorem 握手定理

### Theorem

**English:** If `G = (V, E)` is a finite undirected graph, then

```text
sum_{v in V} deg(v) = 2|E|.
```

**中文：** 有限无向图中，所有顶点度数之和等于边数的两倍。

### Corollary

**English:** An undirected graph has an even number of vertices of odd degree.

**中文：** 无向图中，奇数度顶点的个数一定是偶数。

### Proof Idea

**English:** Each edge contributes exactly two to the total degree count, because it has two endpoints. Therefore the total sum of degrees is twice the number of edges.

**中文：** 每条边会给总度数贡献 2：普通边给两个端点各贡献 1，自环给同一个端点贡献 2。因此总度数是 `2|E|`。

### Useful English Sentences

```text
Each edge is counted exactly twice in the sum of degrees.
Therefore, the sum of all degrees is equal to 2|E|.
Since the sum of degrees is even, the number of vertices of odd degree must be even.
```

中文：

```text
每条边在度数和中恰好被计算两次。
因此，所有度数之和等于 2|E|。
由于度数和是偶数，奇数度顶点的个数必须是偶数。
```

## 5. Paths and Circuits 路径与回路

### Path in an Undirected Graph

**English:** A path of length `n` from `u` to `v` is a finite sequence of edges `e_1, ..., e_n` such that there exists a sequence of vertices

```text
u = x_0, x_1, ..., x_n = v
```

where each `e_i` has endpoints `x_{i-1}` and `x_i`.

**中文：** 从 `u` 到 `v` 的长度为 `n` 的 path 是一串边 `e_1, ..., e_n`，并且存在顶点序列 `u = x_0, x_1, ..., x_n = v`，使得每条 `e_i` 连接 `x_{i-1}` 和 `x_i`。

### Simple Path

**English:** A path is simple if it does not contain duplicate edges.

**中文：** 老师讲义中 simple path 的定义是“不含重复边”。考试按老师笔记写。

### Circuit

**English:** A circuit is a path of positive length from a vertex to itself. A circuit is simple if it does not contain duplicate edges.

**中文：** circuit 是从某个点出发又回到该点的正长度路径。simple circuit 没有重复边。

### Directed Path and Directed Circuit

**English:** In a directed graph, each edge in a path must go from `x_{i-1}` to `x_i`.

**中文：** 有向图中的路径必须沿着边的方向走。

## 6. Connectivity 连通性

### Connected Vertices

**English:** Two vertices `u` and `v` in an undirected graph are connected if there is a path from `u` to `v`.

**中文：** 在无向图中，如果存在从 `u` 到 `v` 的路径，则称 `u` 和 `v` 连通。

### Properties of Connectedness

**English:** In an undirected graph, connectedness between vertices is reflexive, symmetric, and transitive.

**中文：** 无向图中，“两个点连通”这个关系满足自反、对称、传递：

- 自反：每个点和自己连通。
- 对称：`u` 到 `v` 连通，则 `v` 到 `u` 连通。
- 传递：`u` 到 `v` 连通，`v` 到 `w` 连通，则 `u` 到 `w` 连通。

### Connected Graph

**English:** An undirected graph `G = (V, E)` is connected if every pair of vertices in `V` is connected. Otherwise it is disconnected.

**中文：** 如果图中任意两个顶点都连通，则图是 connected graph；否则是 disconnected。

### Subgraph

**English:** A subgraph of `G = (V, E)` is a graph `G' = (V', E')` such that `V'` is a subset of `V` and `E'` is a subset of `E`.

**中文：** 子图的顶点集合和边集合分别是原图顶点集合和边集合的子集。

### Induced Subgraph

**English:** Given a subset `W` of vertices, the subgraph induced by `W` consists of all vertices in `W` and all edges of `G` whose endpoints both lie in `W`.

**中文：** 由顶点集合 `W` 诱导出的子图包含 `W` 中所有顶点，以及原图中所有两个端点都在 `W` 中的边。

### Connected Component

**English:** A connected component of an undirected graph is a connected subgraph that is not a proper subgraph of any larger connected subgraph.

**中文：** connected component 是极大的连通子图。也就是说，它本身连通，而且不能再加入更多顶点或边保持连通。

### Theorem on Connected Components

**English:** If `G` is a nonempty undirected graph, then its connected components are induced subgraphs on vertex sets of the form

```text
{ v in V | v is connected to u }
```

for some `u in V`.

**中文：** 非空无向图的每个连通块，都可以写成“与某个顶点 `u` 连通的所有顶点”所诱导出的子图。

### Useful Proof Sentences

```text
Since G is connected, there is a path between any two vertices.
Since u is connected to v and v is connected to w, u is connected to w.
This shows that the subgraph is connected.
It is maximal among connected subgraphs, so it is a connected component.
```

中文：

```text
因为 G 连通，任意两个顶点之间都有路径。
因为 u 与 v 连通，v 与 w 连通，所以 u 与 w 连通。
这说明该子图是连通的。
它是极大的连通子图，因此是一个连通块。
```

## 7. Directed Reachability 有向图可达性

### Reachability

**English:** In a directed graph, a vertex `v` is reachable from `u` if there is a directed path from `u` to `v`.

**中文：** 有向图中，如果存在从 `u` 到 `v` 的有向路径，则称 `v` reachable from `u`。

### Mutual Reachability

**English:** Two vertices `u` and `v` are mutually reachable if there is a path from `u` to `v` and a path from `v` to `u`.

**中文：** 两点互相可达，意思是 `u` 能到 `v`，`v` 也能到 `u`。

### Strongly Connected Directed Graph

**English:** A directed graph is strongly connected if every pair of vertices is mutually reachable.

**中文：** 如果有向图中任意两个顶点都互相可达，则它是 strongly connected。

### Strongly Connected Component

**English:** A strongly connected component is a strongly connected subgraph that is not a proper subgraph of a larger strongly connected subgraph.

**中文：** 强连通分量是极大的强连通子图。

### Theorem

**English:** In a nonempty directed graph, strongly connected components are induced subgraphs on vertex sets of the form

```text
{ v in V | v is mutually reachable from u }.
```

**中文：** 非空有向图的强连通分量可以由“和某个顶点 `u` 互相可达的所有顶点”诱导出来。

## 8. Connectivity Under Adding an Edge 加边对连通性的影响

### Theorem

**English:** Suppose `G = (V, E)` and `G' = (V, E union {e_0})`, where `e_0` connects `u` and `v`. If two vertices are connected in `G`, then they are still connected in `G'`.

**中文：** 加边不会破坏原来的连通性。原来连通的点，在新图中仍然连通。

### If the Endpoints Were Already Connected

**English:** If `u` is connected to `v` in `G`, then for any vertices `x` and `y`, `x` and `y` are connected in `G` if and only if they are connected in `G'`.

**中文：** 如果新增边的两个端点本来就在同一个连通块中，那么加这条边不会改变任何连通块，只可能产生回路。

### If the Endpoints Were Not Connected

**English:** If `u` is not connected to `v` in `G`, then adding the edge connecting `u` and `v` merges the connected component of `u` and the connected component of `v`.

**中文：** 如果新增边连接了两个原本不连通的点，则它会把两个连通块合并。

## 9. Trees 树

### Definition

**English:** A tree is a connected nonempty undirected graph without simple circuits.

**中文：** 树是一个非空、连通、无 simple circuit 的无向图。

这是图论部分最重要的定义之一，建议原句背下来。

### Leaf in an Unrooted Tree

**English:** A vertex is a leaf in an unrooted tree if its degree is 1.

**中文：** 无根树中，度数为 1 的顶点叫 leaf。

### Basic Theorems

**English:**

```text
If adding an edge to a tree, the new graph will have a simple circuit.
If removing an edge from a tree, the new graph will be disconnected.
If a tree has at least two vertices, then it has at least two leaves.
A tree with n vertices has n - 1 edges.
```

**中文：**

```text
给树加一条边，一定产生 simple circuit。
从树中删一条边，一定使图不连通。
至少两个顶点的树至少有两个叶子。
n 个顶点的树有 n - 1 条边。
```

### Equivalent Characterizations of Trees 树的等价刻画

**English:** For an undirected graph `G = (V, E)`, the following statements are equivalent:

1. `G` is a tree, that is, `G` is connected and contains no simple circuits.
2. `G` is connected and `|E| = |V| - 1`.
3. `G` contains no simple circuits and `|E| = |V| - 1`.
4. `G` is connected, and every edge in `E` is a cut edge.
5. `G` contains no simple circuits, and adding any edge to `G` creates a simple circuit.
6. There is a unique simple path between any two vertices of `G`.

**中文：** 对无向图 `G = (V, E)`，以下说法等价：

1. `G` 是树，即连通且无 simple circuit。
2. `G` 连通且边数等于顶点数减一。
3. `G` 无 simple circuit 且边数等于顶点数减一。
4. `G` 连通，而且每条边都是割边。
5. `G` 无 simple circuit，而且任意加一条边都会产生 simple circuit。
6. 任意两个顶点之间有唯一的 simple path。

### Key Proof Ideas

**English:** To prove a graph is a tree, it is often enough to prove one of the equivalent conditions above.

**中文：** 证明一个图是树，不一定非要直接证明“连通且无回路”，也可以证明等价条件，比如“连通且有 `n - 1` 条边”或“任意两点之间有唯一 simple path”。

### Useful English Sentences

```text
Since T is a tree, it is connected and contains no simple circuits.
If there were two different simple paths between u and v, their union would contain a simple circuit.
This contradicts the fact that T is a tree.
Therefore, there is a unique simple path between u and v.
```

中文：

```text
因为 T 是树，所以它连通且不含 simple circuit。
如果 u 和 v 之间存在两条不同的 simple path，它们的并会包含一个 simple circuit。
这与 T 是树矛盾。
因此，u 和 v 之间有唯一的 simple path。
```

## 10. Spanning Trees 生成树

### Definition

**English:** Suppose `G` is an undirected graph. A spanning tree of `G` is a subgraph of `G` that is a tree containing every vertex of `G`.

**中文：** `G` 的生成树是 `G` 的一个子图，它本身是一棵树，并且包含 `G` 的所有顶点。

### Theorem

**English:** An undirected graph is connected if and only if it has a spanning tree.

**中文：** 无向图连通，当且仅当它有生成树。

### Proof: If Direction

**English:** If a spanning tree exists, then there is a path in the spanning tree between any two vertices. Therefore, the original graph is connected.

**中文：** 如果有生成树，生成树包含所有顶点，而且树中任意两点之间有路径。因此原图也连通。

### Proof: Only If Direction

**English:** Suppose `G` is connected. If `G` contains a simple circuit, remove one edge from the circuit. The graph remains connected. Repeat this process until no simple circuit remains. The resulting graph is connected and contains no simple circuits, so it is a tree containing all vertices of `G`.

**中文：** 如果原图连通，但有 simple circuit，就从回路中删一条边，连通性不会被破坏。不断删回路中的边，直到没有 simple circuit。最后得到的图仍然连通且无回路，所以是包含所有顶点的树，也就是生成树。

### Useful English Sentences

```text
Removing one edge from a simple circuit does not destroy connectivity.
Repeating this process, we eventually obtain a connected graph with no simple circuits.
Hence, the resulting subgraph is a spanning tree.
```

## 11. Weighted Graphs and Minimum Spanning Trees

### Weighted Graph

**English:** A weighted undirected graph is a graph `G = (V, E)` together with a function assigning a real number to each edge.

**中文：** 加权无向图是在无向图的基础上，给每条边分配一个实数权重。

### Minimum Spanning Tree

**English:** A minimum spanning tree of a connected weighted graph is a spanning tree whose total edge weight is minimum among all spanning trees.

**中文：** 最小生成树是在所有生成树中，总边权最小的生成树。

### Prim's Algorithm

**English:**

1. Start with an arbitrary singleton vertex and no edges.
2. At each step, add a minimum-weight edge that connects a vertex already in the current tree to a vertex outside the current tree.
3. Continue until the tree contains all vertices.

**中文：**

1. 从任意一个单独顶点开始。
2. 每一步选择一条最小权重边，它连接当前树内的点和树外的点。
3. 直到包含所有顶点，得到最小生成树。

### Prim Correctness: Core Idea

**English:** At every step, there exists a minimum spanning tree containing the current partial tree. When we add the chosen edge, if it is not in a given minimum spanning tree, we can replace another edge on the corresponding path without increasing the total weight.

**中文：** Prim 正确性的核心是：每一步都能保证存在某棵最小生成树包含当前已选的部分树。加入新边后，如果这条边不在某棵最小生成树里，就用它替换掉路径上的某条边，且总权重不会增加。

### Prim Proof Sentences

```text
We prove by induction on n that there exists a minimum spanning tree containing the current tree T_n.
Choose a minimum spanning tree T* containing T_n.
If the chosen edge e is already in T*, we are done.
Otherwise, since T* is a spanning tree, there is a path in T* between the endpoints of e.
On this path, there must be an edge e' leaving the current vertex set.
By the choice of e, w(e) <= w(e').
Replacing e' by e gives another minimum spanning tree containing T_{n+1}.
```

中文：

```text
我们对 n 归纳证明：存在一棵最小生成树包含当前部分树 T_n。
取一棵包含 T_n 的最小生成树 T*。
如果新选的边 e 已经在 T* 中，则完成。
否则，因为 T* 是生成树，e 的两个端点之间在 T* 中有路径。
这条路径上必有一条边 e' 离开当前顶点集合。
由 e 的选择可知 w(e) <= w(e')。
用 e 替换 e'，得到另一棵包含 T_{n+1} 的最小生成树。
```

### Kruskal's Algorithm

**English:**

1. Start with all vertices and no edges.
2. At each step, add a minimum-weight remaining edge whose addition does not create a simple circuit.
3. Continue until `|V| - 1` edges have been chosen.

**中文：**

1. 从所有顶点和空边集开始。
2. 每一步选一条当前剩余边中权重最小、且加入后不产生 simple circuit 的边。
3. 直到选出 `|V| - 1` 条边。

### Kruskal Correctness: Core Idea

**English:** The chosen edge is necessary in the sense that smaller edges are not enough to connect its endpoints. Otherwise, adding it would create a simple circuit.

**中文：** Kruskal 的关键直觉是：每次选到的边是“必要的”。如果更小的边已经能连通它的两个端点，那么加入这条边就会形成回路，所以它不会被选中。

## 12. Rooted Trees 有根树

### Definition

**English:** A rooted tree is a tree with a designated vertex, called the root.

**中文：** 有根树是在树中指定一个特殊顶点作为 root。

### Level and Height

**English:** The level of a vertex `v` is the length of the unique simple path from the root to `v`. The height of the tree is the maximum level of its vertices.

**中文：** 顶点 `v` 的 level 是 root 到 `v` 的唯一路径长度。树的 height 是所有顶点 level 的最大值。

### Parent and Child

**English:** If `v` is not the root, the parent of `v` is the unique vertex immediately preceding `v` on the simple path from the root to `v`. Then `v` is called a child of its parent.

**中文：** 非根顶点 `v` 的 parent 是 root 到 `v` 的路径上紧挨着 `v` 的前一个顶点。反过来，`v` 是它 parent 的 child。

### Siblings

**English:** Two vertices are siblings if they have the same parent.

**中文：** 两个顶点有同一个父节点，则它们是 siblings。

### Ancestors and Descendants

**English:** The ancestors of a vertex `v` are the vertices on the simple path from the root to `v`, excluding `v` and including the root. The descendants of `v` are the vertices that have `v` as an ancestor.

**中文：** `v` 的 ancestors 是 root 到 `v` 路径上的顶点，不包括 `v`，包括 root。`v` 的 descendants 是所有把 `v` 当作 ancestor 的顶点。

### Transitivity

**English:** If `u` is an ancestor of `v` and `v` is an ancestor of `w`, then `u` is an ancestor of `w`.

**中文：** ancestor 关系有传递性：`u` 是 `v` 的祖先，`v` 是 `w` 的祖先，则 `u` 是 `w` 的祖先。

### Leaf and Internal Vertex in a Rooted Tree

**English:** In a rooted tree, a vertex is a leaf if it has no children. Otherwise, it is an internal vertex.

**中文：** 有根树中，没有孩子的点是 leaf；有孩子的点是 internal vertex。

### Subtree

**English:** The subtree at a vertex `v` is the induced subgraph on the set consisting of `v` and all descendants of `v`, with `v` as its root.

**中文：** 以 `v` 为根的子树，是由 `v` 和它所有 descendants 诱导出的子图，并把 `v` 作为 root。

### m-ary Tree

**English:** A rooted tree is `m`-ary if every internal vertex has at most `m` children. A binary tree is a `2`-ary tree.

**中文：** 如果每个内部顶点最多有 `m` 个孩子，则是 `m` 叉树。二叉树就是 `2` 叉树。

### Theorem

**English:** An `m`-ary tree of height `h` has at most `m^h` leaves.

**中文：** 高度为 `h` 的 `m` 叉树最多有 `m^h` 个叶子。

## 13. Depth-First Search DFS 深度优先搜索

### DFS Process

**English:** A DFS process starts from an arbitrary vertex, keeps extending a simple path whenever possible, and traces back to the deepest vertex from which an unused edge is still augmentable.

**中文：** DFS 从一个起点开始，只要能继续向未访问顶点走，就不断向深处走；走不动时，回溯到还能继续扩展的最深顶点。

### Forward Step and Backward Step

**English:** A forward step moves to a previously unvisited vertex. A backward step traces back along a previously used tree edge.

**中文：** forward step 是走向未访问过的顶点；backward step 是沿着之前的 tree edge 回溯。

### Tree Edge and Back Edge

**English:** In a DFS process, an edge used in a forward move is called a tree edge. Otherwise, it is called a back edge.

**中文：** DFS 中被 forward move 使用的边叫 tree edge；其他边叫 back edge。

### DFS Spanning Tree Theorem

**English:** All tree edges of a DFS process of a connected undirected graph form a spanning tree of the graph.

**中文：** 对一个连通无向图做 DFS，所有 tree edges 构成原图的一棵生成树。

### Proof Idea

**English:** Every vertex appears in the DFS process because the graph is connected. The subgraph formed by tree edges is connected and contains no simple circuits, so it is a tree containing every vertex.

**中文：** 因为原图连通，DFS 会访问所有顶点。tree edges 形成的子图连通且无 simple circuit，所以它是包含所有顶点的树，即生成树。

### Important Corollaries

**English:**

```text
Every vertex except the starting vertex appears as the terminal vertex of exactly one forward step.
Every vertex except the starting vertex appears as the starting vertex of exactly one backward step.
A DFS process of a connected graph with n vertices contains n - 1 forward steps and n - 1 backward steps.
A back edge is always from a vertex to one of its ancestors, one of its descendants, or itself.
```

**中文：**

```text
除起点外，每个顶点恰好作为一次 forward step 的终点。
除起点外，每个顶点恰好作为一次 backward step 的起点。
n 个顶点的连通图中，DFS 有 n - 1 次 forward steps 和 n - 1 次 backward steps。
back edge 总是连接某个顶点与它的 ancestor、descendant 或自身。
```

## 14. Tarjan's Algorithm for Bridges 桥的 Tarjan 算法

### Bridge

**English:** A bridge is an edge whose removal disconnects the graph.

**中文：** bridge，也叫 cut edge，是删掉后会使图不连通的边。

### Variables

**English:** In Tarjan's algorithm, `dfn(u)` is the discovery time of `u`, and `low(u)` is the smallest discovery time reachable from `u` through the DFS subtree and back edges.

**中文：** `dfn(u)` 是 DFS 第一次访问 `u` 的时间；`low(u)` 是从 `u` 的 DFS 子树通过树边和回边能到达的最小发现时间。

### Bridge Criterion

**English:** If `v` is discovered from `u` by a tree edge and `low(v) = dfn(v)`, then the edge connecting `u` and `v` is a bridge.

**中文：** 如果 `v` 是通过从 `u` 出发的 tree edge 访问到的，并且 `low(v) = dfn(v)`，则边 `uv` 是桥。

### Intuition

**English:** The condition `low(v) = dfn(v)` means that the subtree rooted at `v` cannot reach any ancestor of `v` by a back edge. Therefore, removing the edge between `u` and `v` separates that subtree from the rest of the graph.

**中文：** `low(v) = dfn(v)` 表示以 `v` 为根的 DFS 子树无法通过 back edge 回到 `v` 的祖先。因此删掉 `u-v` 这条边后，该子树会和图的其余部分断开。

## 15. Common Exam Questions 常见考法

### Definition Questions

```text
Define a tree.
Define a connected component.
Define a spanning tree.
Define a minimum spanning tree.
Define a rooted tree.
Define a strongly connected component.
```

中文：

```text
定义树。
定义连通分量。
定义生成树。
定义最小生成树。
定义有根树。
定义强连通分量。
```

### Prove or Show Questions

```text
Prove that a tree with n vertices has n - 1 edges.
Show that adding an edge to a tree creates a simple circuit.
Show that removing an edge from a tree disconnects the graph.
Prove that an undirected graph is connected if and only if it has a spanning tree.
Prove that all tree edges of a DFS process form a spanning tree.
Prove that the connected components of a graph are induced subgraphs.
```

中文：

```text
证明 n 个顶点的树有 n - 1 条边。
证明给树加一条边会产生 simple circuit。
证明从树中删一条边会使图不连通。
证明无向图连通当且仅当它有生成树。
证明 DFS 的 tree edges 构成生成树。
证明图的连通块是诱导子图。
```

### Algorithm Questions

```text
Describe Prim's algorithm.
Describe Kruskal's algorithm.
Explain why Prim's algorithm is correct.
Explain why Kruskal's algorithm is correct.
Run DFS on the following graph and identify tree edges and back edges.
Use Tarjan's algorithm to find all bridges.
```

中文：

```text
描述 Prim 算法。
描述 Kruskal 算法。
解释 Prim 算法为什么正确。
解释 Kruskal 算法为什么正确。
对给定图运行 DFS，并指出 tree edges 和 back edges。
用 Tarjan 算法找出所有桥。
```

## 16. High-Frequency English Proof Templates 高频英文证明模板

### Proving Connectivity

```text
Let x and y be arbitrary vertices of G.
Since G is connected, there exists a path from x to y.
Therefore, x and y are connected.
Since x and y were arbitrary, G is connected.
```

中文：

```text
任取 G 中两个顶点 x 和 y。
因为 G 连通，存在从 x 到 y 的路径。
所以 x 和 y 连通。
由于 x 和 y 任意，G 连通。
```

### Proving a Graph Is a Tree

```text
We show that G is connected and contains no simple circuits.
First, ...
Second, ...
Therefore, by the definition of a tree, G is a tree.
```

中文：

```text
我们证明 G 连通且不含 simple circuits。
首先，……
其次，……
因此，由树的定义，G 是一棵树。
```

### Proving by Contradiction

```text
Assume, for contradiction, that ...
Then ...
This contradicts the fact that ...
Therefore, ...
```

中文：

```text
反设……
那么……
这与……矛盾。
因此……
```

### Proving Uniqueness of a Simple Path in a Tree

```text
Suppose there are two different simple paths between u and v.
Then their union contains a simple circuit.
This contradicts the assumption that T is a tree.
Hence, there is a unique simple path between u and v.
```

中文：

```text
假设 u 和 v 之间有两条不同的 simple path。
则它们的并会包含一个 simple circuit。
这与 T 是树矛盾。
所以 u 和 v 之间有唯一的 simple path。
```

### Proving an Edge Is a Bridge

```text
After removing the edge e, there is no path between its two endpoints.
Therefore, the graph becomes disconnected.
Hence, e is a bridge.
```

中文：

```text
删去边 e 后，它的两个端点之间不存在路径。
因此，图变得不连通。
所以 e 是桥。
```

## 17. 最后背诵清单 Must-Memorize Sentences

```text
A graph is an ordered pair G = (V, E), where V is a set of vertices and E is a set of edges.
A tree is a connected nonempty undirected graph without simple circuits.
A spanning tree of G is a subgraph of G that is a tree containing every vertex of G.
An undirected graph is connected if and only if it has a spanning tree.
A minimum spanning tree is a spanning tree whose total weight is minimum among all spanning trees.
A rooted tree is a tree with a designated vertex called the root.
The level of a vertex is the length of the unique simple path from the root to that vertex.
All tree edges of a DFS process of a connected undirected graph form a spanning tree.
A bridge is an edge whose removal disconnects the graph.
```

对应中文：

```text
图是有序对 G = (V, E)，其中 V 是顶点集合，E 是边集合。
树是非空、连通、无 simple circuit 的无向图。
G 的生成树是 G 的一个子图，它是一棵树并包含 G 的所有顶点。
无向图连通，当且仅当它有生成树。
最小生成树是在所有生成树中总边权最小的生成树。
有根树是一棵指定了 root 的树。
顶点的 level 是 root 到该顶点的唯一 simple path 的长度。
连通无向图 DFS 过程中的所有 tree edges 构成一棵生成树。
桥是删去后会使图不连通的边。
```

## 18. 复习优先级

### 第一优先级

1. Tree 的定义和 6 条等价刻画。
2. Spanning tree 存在当且仅当 graph connected。
3. Prim 算法正确性的 exchange argument。
4. DFS tree edges form a spanning tree。
5. connected component 和 strongly connected component 的定义。

### 第二优先级

1. Handshaking Theorem 和奇数度顶点个数为偶数。
2. path, simple path, circuit, simple circuit。
3. rooted tree 中 root, level, height, parent, child, ancestor, descendant, subtree。
4. Kruskal 算法流程和核心正确性直觉。
5. Tarjan bridge algorithm 中 `dfn` 和 `low` 的含义。

### 第三优先级

1. 加边对连通块的影响。
2. m-ary tree leaves 上界 `m^h`。
3. directed graph 中 reachability 的细节定理。

