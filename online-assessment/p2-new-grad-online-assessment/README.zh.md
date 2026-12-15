# 应届生在线测评（OA）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★★★☆☆ | 简单 | SWE | graph, counting, simulation, dp | 4 个独立部分 |
<!-- meta:end -->

## 题目

本题包含四道相互独立的子题，每道题均由系统通过隐藏测试用例自动评分，各部分之间互不依赖。请按给定的函数签名逐一实现。

<details>
<summary>English Original</summary>

Four independent problems, each auto-graded against hidden tests; no part builds on another. Solve each as a
function with the stated signature.

</details>

### Part 1 —— 函数图上游走的终点

给定一张*有向图*（directed graph），节点以整数标识（不一定连续，可为负数），*边*（edge）`u -> v` 是有向的；允许 `u = v`，此类边称为*自环*（self-loop）。图中每个节点至多只有一条出边，因此所有边由两个等长列表给出（长度不超过 `2 * 10**5`）：第 `i` 条边从 `from_ids[i]` 指向 `to_ids[i]`，且 `from_ids` 中的元素两两不同。仅出现在 `to_ids` 中、或两个列表中均未出现的节点没有出边。

从节点 `start` 出发的*游走*（walk）是一个节点序列 `w_0 = start, w_1, w_2, ...`，其中 `w_{t+1}` 是 `w_t` 唯一出边指向的节点。游走在首次满足以下任一条件的 `w_t` 处停止：

- `w_t` 没有出边；
- `w_t` 出边指向的节点 `w` 已经出现在 `w_0, ..., w_t` 中。

请返回这个终止节点 `w_t`。在第二种情况下，返回的是游走即将闭合成环前的最后一个节点，而非环的入口节点。自环视为长度为 1 的环：当游走到达一个唯一出边为自环的节点时，游走直接停在该节点。

```py
def walk_end(from_ids: list[int], to_ids: list[int], start: int) -> int:
    """len(from_ids) == len(to_ids) <= 2 * 10**5; from_ids are distinct."""
```

示例：边为 `7 -> 12`、`12 -> 40`、`40 -> 3`、`3 -> 12`、`90 -> 7`、`8 -> 8`。

```text
walk_end(..., 90) -> 3    游走：90, 7, 12, 40, 3；3 的出边指回已访问过的 12
walk_end(..., 3)  -> 40   游走：3, 12, 40；40 的出边指回 3
walk_end(..., 8)  -> 8    8 的唯一出边是自环
walk_end(..., 55) -> 55   节点 55 没有出边
```

<details>
<summary>English Original</summary>

A *directed graph* has nodes identified by integers (not necessarily consecutive, possibly negative) and
directed *edges* `u -> v`, where `u = v` is allowed (a *self-loop*). In this graph every node has at most one
outgoing edge, so the edges are given as two parallel lists: the `i`-th edge goes from `from_ids[i]` to
`to_ids[i]`, and the values in `from_ids` are pairwise distinct. A node that appears only in `to_ids`, or in
neither list, has no outgoing edge.

The *walk* from a node `start` is the sequence of nodes `w_0 = start, w_1, w_2, ...` where `w_{t+1}` is the
head of the unique edge leaving `w_t`. The walk stops at the first `w_t` for which either

- `w_t` has no outgoing edge, or
- the head `w` of the edge leaving `w_t` already occurs among `w_0, ..., w_t`.

Return that last node `w_t`. In the second case this is the node just before the walk would close a cycle,
not the node where the cycle begins. A self-loop is a cycle of length one: a walk that reaches a node whose only
edge is a self-loop stops at that node.

Example: edges `7 -> 12`, `12 -> 40`, `40 -> 3`, `3 -> 12`, `90 -> 7`, `8 -> 8`.

```text
walk_end(..., 90) -> 3    walk: 90, 7, 12, 40, 3; the edge from 3 leads back to 12, already visited
walk_end(..., 3)  -> 40   walk: 3, 12, 40; the edge from 40 leads back to 3
walk_end(..., 8)  -> 8    the only edge from 8 is a self-loop
walk_end(..., 55) -> 55   node 55 has no outgoing edge
```

</details>

### Part 2 —— 覆盖四种类型的四点路径

给定一张无向简单图（无自环、无重边），节点编号为 `0, ..., n - 1`（`1 <= n <= 50`），边表 `edges` 包含至多 250 条无序点对。每个节点 `v` 带有一种*类型*（type）`types[v]`，取值为 `{0, 1, 2, 3}` 之一。

*4 点路径*（4-path）是由四个两两不同的节点组成的有序序列 `(v_1, v_2, v_3, v_4)`，其中对 `i = 1, 2, 3`，`v_i` 与 `v_{i+1}` 相邻。若 `types[v_1], ..., types[v_4]` 恰好是 `0, 1, 2, 3` 的一个排列（每种类型各出现一次），则称该路径*覆盖全部类型*（covering）。路径是有序的：`(v_1, v_2, v_3, v_4)` 与其反向序列 `(v_4, v_3, v_2, v_1)` 计为两条不同的 4 点路径。请返回覆盖全部类型的 4 点路径总数。

```py
def count_typed_paths(n: int, edges: list[tuple[int, int]], types: list[int]) -> int:
    """1 <= n <= 50, len(edges) <= 250, types[v] in {0, 1, 2, 3}. Returns the number of ordered
    4-node paths whose four nodes have four different types."""
```

示例：`n = 6`，`types = [0, 1, 2, 3, 0, 3]`，`edges = [(0,1), (1,2), (2,3), (3,4), (2,5), (4,1)]`。答案为 `14`：不区分方向时共有七条覆盖全部类型的 4 点路径，分别是 `(0,1,2,3)`、`(0,1,2,5)`、`(4,1,2,3)`、`(4,1,2,5)`、`(1,2,3,4)`、`(2,1,4,3)` 和 `(2,3,4,1)`，每条路径连同其反向序列各计一次。序列 `(0,1,4,3)` 不满足条件，因为节点 `4` 与节点 `0` 的类型相同。

<details>
<summary>English Original</summary>

An undirected simple graph (no loops, no repeated edges) has nodes `0, ..., n - 1` and an edge list `edges`
of unordered pairs. Node `v` carries a *type* `types[v]` in `{0, 1, 2, 3}`.

A *4-path* is a sequence `(v_1, v_2, v_3, v_4)` of four pairwise distinct nodes such that `v_i` and `v_{i+1}`
are adjacent for `i = 1, 2, 3`. It is *covering* if `types[v_1], ..., types[v_4]` are the numbers `0, 1, 2, 3`
in some order, each exactly once. Sequences are ordered: `(v_1, v_2, v_3, v_4)` and its reverse
`(v_4, v_3, v_2, v_1)` are two different 4-paths. Return the number of covering 4-paths.

Example: `n = 6`, `types = [0, 1, 2, 3, 0, 3]`, `edges = [(0,1), (1,2), (2,3), (3,4), (2,5), (4,1)]`.
The answer is `14`: there are seven covering 4-paths up to reversal, namely
`(0,1,2,3)`, `(0,1,2,5)`, `(4,1,2,3)`, `(4,1,2,5)`, `(1,2,3,4)`, `(2,1,4,3)` and `(2,3,4,1)`, and each is counted
together with its reverse. The sequence `(0,1,4,3)` is not covering because `4` has the same type as `0`.

</details>

### Part 3 —— 直线上的邻居吞食

`families` 是由字母组成的字符串，`sizes` 是与其等长的正整数列表，长度 `m` 满足 `1 <= m <= 20`。所有生物排成一列，从左到右按 0 开始编号：第 `i` 个生物属于家族 `families[i]`，大小为 `sizes[i]`。模拟按*轮*（round）进行，每一轮均基于该轮开始时的队列状态以及那一刻的大小快照。

每一轮按 `i = 0, 1, ..., m - 1` 的顺序依次处理各位置。每个生物处于*空闲*（free）或*已参与*（used）两种状态之一：本轮开始时所有生物均为空闲；一旦吞食其他生物或被吞食，即变为已参与。处理位置 `i` 时：

1. 若生物 `i` 已参与，则什么也不做。
2. 否则检查生物 `i` 的邻居 `j`（`j = i - 1` 或 `j = i + 1`，若存在）：当 `j` 处于空闲状态、与生物 `i` 属于不同家族、且大小严格小于生物 `i` 时，称 `j` 为*可吞食的*（edible）。
3. 若左邻居可吞食，生物 `i` 吞食左邻居；否则若右邻居可吞食，生物 `i` 吞食右邻居；否则什么也不做。一旦 `i` 吞食 `j`，两者均标记为已参与，且 `j` 将在本轮结束时被移除。

一轮结束时，所有被吞食的生物都会从队列中移除，每个吞食者的大小都会加上被它吞食的那个生物的大小。若本轮至少发生了一次吞食，则在更新后的队列上开始下一轮；否则模拟终止。

模拟结束后，以 `"<family> <size>"` 格式返回最大生物的家族与大小；若有多个生物并列最大，取最左侧的那个。

```py
def last_standing(families: str, sizes: list[int]) -> str:
    """1 <= len(families) == len(sizes) <= 20, families are letters, sizes are positive integers.
    Returns "<family> <size>" of the largest organism once no eating event can occur."""
```

示例：`families = "ABABBCA"`，`sizes = [4, 2, 5, 3, 1, 6, 2]`。

```text
第 1 轮   队列：A4 B2 A5 B3 B1 C6 A2
  i=0  A4：没有左邻居；右邻居 B2 空闲、家族不同、更小        -> A4 吞食 B2
  i=1  B2：已参与
  i=2  A5：左邻居 B2 已参与；右邻居 B3 空闲、家族不同、更小  -> A5 吞食 B3
  i=3  B3：已参与
  i=4  B1：左邻居 B3 已参与；右邻居 C6 更大                  -> 什么也不做
  i=5  C6：左邻居 B1 空闲、家族不同、更小                    -> C6 吞食 B1
  i=6  A2：左邻居 C6 已参与；没有右邻居                      -> 什么也不做
  新队列：A6 A8 C7 A2   （A2 对 C6 来说也是可吞食的，但左邻居优先）
第 2 轮   队列：A6 A8 C7 A2
  i=0  A6：右邻居 A8 家族相同                                -> 什么也不做
  i=1  A8：左邻居家族相同；右邻居 C7 空闲、家族不同、更小    -> A8 吞食 C7
  i=2  C7：已参与
  i=3  A2：左邻居 C7 已参与                                  -> 什么也不做
  新队列：A6 A15 A2
第 3 轮   没有发生吞食，模拟结束。
last_standing("ABABBCA", [4, 2, 5, 3, 1, 6, 2]) == "A 15"
```

<details>
<summary>English Original</summary>

`families` is a string and `sizes` a list of positive integers of the same length `m <= 20`. Organism `i`
(0-indexed, left to right) belongs to the family `families[i]` and has size `sizes[i]`. The simulation runs in
*rounds*; a round is defined on the line of organisms as it stands at the start of the round, with sizes taken
as they are at that moment.

In a round, positions `i = 0, 1, ..., m - 1` are processed in this order. Each organism is either *free* or
*used*; all start free, and an organism becomes used when it eats or is eaten. When position `i` is processed:

1. If organism `i` is used, nothing happens.
2. Otherwise, call a neighbour `j` (`j = i - 1` or `j = i + 1`, if it exists) *edible* if it is free, belongs
   to a different family, and is strictly smaller than organism `i`.
3. If the left neighbour is edible, organism `i` eats it. Otherwise, if the right neighbour is edible, organism
   `i` eats that one. Otherwise nothing happens. When `i` eats `j`, both become used, and `j` will be removed.

At the end of the round, every eaten organism is removed from the line and every eater's size is increased
by the size of the organism it ate. If the round had at least one eating event, another round starts on the
new line; otherwise the simulation stops. Return the family and size of the largest organism as
`"<family> <size>"`; if several share the largest size, take the leftmost.

Example: `families = "ABABBCA"`, `sizes = [4, 2, 5, 3, 1, 6, 2]`.

```text
Round 1   line: A4 B2 A5 B3 B1 C6 A2
  i=0  A4: no left neighbour; right B2 is free, other family, smaller      -> A4 eats B2
  i=1  B2: used
  i=2  A5: left B2 is used; right B3 is free, other family, smaller         -> A5 eats B3
  i=3  B3: used
  i=4  B1: left B3 is used; right C6 is larger                             -> nothing
  i=5  C6: left B1 is free, other family, smaller -> C6 eats B1
  i=6  A2: left C6 is used; no right neighbour                             -> nothing
  new line: A6 A8 C7 A2           (A2 was also edible for C6, but the left neighbour has priority)
Round 2   line: A6 A8 C7 A2
  i=0  A6: right A8 is the same family                                     -> nothing
  i=1  A8: left is the same family; right C7 is free, other family, smaller -> A8 eats C7
  i=2  C7: used
  i=3  A2: left C7 is used                                                 -> nothing
  new line: A6 A15 A2
Round 3   no event; stop.
last_standing("ABABBCA", [4, 2, 5, 3, 1, 6, 2]) == "A 15"
```

</details>

### Part 4 —— 最便宜的配色计划

一家商店连续 `n` 天（`1 <= n <= 10**5`）每天悬挂一条横幅，颜色可选青（cyan，`C`）、品红（magenta，`M`）或黄（yellow，`Y`）。三个长度为 `n` 的列表 `cyan`、`magenta`、`yellow` 分别给出对应颜色在每天的价格（每个价格均在 `1` 到 `10**9` 之间）：第 `d` 天三种颜色的价格依次为 `cyan[d]`、`magenta[d]`、`yellow[d]`。相邻两天不能悬挂同一种颜色。

一个*计划*（plan）为每一天指定一种颜色，其*总价*（price）为各天价格之和。请返回总价最小的计划，表示为长度为 `n` 的字符串（第 `d` 个字符为第 `d` 天的颜色）。若有多个计划同为最小总价，返回字典序（lexicographic order）最小的那个（从第 0 天起逐天比较，`C < M < Y`）。

```py
def cheapest_colours(cyan: list[int], magenta: list[int], yellow: list[int]) -> str:
    """len(cyan) == len(magenta) == len(yellow) == n, 1 <= n <= 10**5, 1 <= each price <= 10**9. Returns the plan
    of minimum total price as a string over C, M, Y; among equal prices, the alphabetically smallest string."""
```

示例：`cyan = [1, 5, 6, 9]`，`magenta = [5, 8, 5, 5]`，`yellow = [6, 3, 1, 8]` 的答案为 `"CMYM"`，总价为 `1 + 8 + 1 + 5 = 15`。计划 `"CYCM"` 的总价同样为 `1 + 3 + 6 + 5 = 15`，没有更便宜的计划，而 `"CMYM"` 字典序更小。

<details>
<summary>English Original</summary>

A shop hangs one banner each day for `n` days. A banner is cyan (`C`), magenta (`M`) or yellow (`Y`), and the three
price lists `cyan`, `magenta` and `yellow` give the price of a banner of that colour on each day: on day `d` a cyan
banner costs `cyan[d]`, a magenta one `magenta[d]` and a yellow one `yellow[d]`. The same colour may not be hung on
two consecutive days. A *plan* picks one colour for every day, and its *price* is the sum of the daily prices.
Return a plan of minimum price as a string of `n` letters, the `d`-th letter being the colour of day `d`. If several
plans have the minimum price, return the one that comes first alphabetically (compare day by day from the first
day; `C < M < Y`).

Example: `cyan = [1, 5, 6, 9]`, `magenta = [5, 8, 5, 5]`, `yellow = [6, 3, 1, 8]` gives `"CMYM"`. Its price is
`1 + 8 + 1 + 5 = 15`; the plan `"CYCM"` also costs `1 + 3 + 6 + 5 = 15`, no plan is cheaper, and `"CMYM"` comes
first alphabetically.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码前，值得逐部分确认以下边界与细节：

- **Part 1**：游走遇到已访问节点时返回哪一个（返回当前节点，而非重复访问的那个）；`start` 本身可能没有出边；自环会使游走直接停在自身节点。
- **Part 2**：一条路径与其反向序列分别计数。
- **Part 3**：按每轮开始时的大小比较，且左邻居优先。实际上，被吞食的生物立即移除还是在本轮结束时统一移除结果完全等价——因为吞食者与被吞食者均已标记为已参与，本轮不会再参与任何比较。
- **Part 4**：多个最小总价计划并列时，从第一天起按字典序打破并列。

<details>
<summary>English Original</summary>

Worth confirming before coding, part by part: in Part 1, which node is returned when the walk meets a visited
node (the current one, not the repeated one), that `start` itself may have no outgoing edge and that a
self-loop ends the walk at its own node; in Part 2, that a path and its reverse are counted separately; in
Part 3, that sizes are compared at the start of the round and that the left neighbour has priority (removing
an eaten organism at once instead of at the end of the round gives the same result, because an organism that
has eaten or been eaten takes no further part in that round); in Part 4, that ties between cheapest plans are
broken alphabetically from the first day on.

</details>

### Part 1

用哈希表（字典）按起点索引所有出边，随后模拟游走，并用集合记录已访问节点。每个节点至多加入集合一次，时间复杂度为 $O(E)$。

```python
def walk_end(from_ids: list[int], to_ids: list[int], start: int) -> int:
    """len(from_ids) == len(to_ids) <= 2 * 10**5; from_ids are distinct."""
    next_of = dict(zip(from_ids, to_ids))  # warning: ids are arbitrary integers, so a dict, not a list indexed by id
    visited = {start}
    current = start
    while current in next_of:  # no outgoing edge: the walk ends here
        following = next_of[current]
        if following in visited:  # warning: return `current`, the node before the repeat, not `following`
            return current
        visited.add(following)
        current = following
    return current  # warning: also covers a start node that has no outgoing edge
```

<details>
<summary>English Original</summary>

Index the edges by tail in a dictionary and simulate the walk, keeping the set of visited nodes. Each node is
added once, so the time is O(E).

</details>

### Part 2

固定路径中间的那条边 `(b, c)`（两个方向均需枚举）。两个端点必须补足 `b` 和 `c` 缺少的另外两种类型，记这两种缺失类型为 `x`、`y`：要么首节点类型为 `x` 且尾节点类型为 `y`，要么反过来。记 `nbr_count[v][t]` 为节点 `v` 的邻居中类型为 `t` 的数量，则以有向边 `(b, c)` 为中间边的合法路径数为：

```text
nbr_count[b][x] * nbr_count[c][y] + nbr_count[b][y] * nbr_count[c][x]
```

由于四个节点的类型两两不同，两个端点既不会彼此重合，也不会与 `b`、`c` 重合，无需做任何容斥或去重扣减。对每条边的两个方向累加，总时间复杂度为 $O(n + E)$。在 $n = 50$ 的数据范围下，直接暴力枚举全部 $n^4$ 个四元组（约 600 万）也可行，另一种标准解法是对“已使用类型集合”做状态压缩动态规划（dynamic programming）；但上述枚举中间边的公式最为简洁。

```python
def count_typed_paths(n: int, edges: list[tuple[int, int]], types: list[int]) -> int:
    """1 <= n <= 50, len(edges) <= 250, types[v] in {0, 1, 2, 3}. Returns the number of ordered
    4-node paths whose four nodes have four different types."""
    # we fix the middle edge (b, c); the two end nodes must have the two types x, y that b and c miss
    # so the count is nbr_count[b][x] * nbr_count[c][y] + nbr_count[b][y] * nbr_count[c][x]
    # first count, for every node, its neighbours of each type
    nbr_count = [[0] * 4 for _ in range(n)]  # (n, 4), nbr_count[v][t]: number of neighbours of v whose type is t
    for u, v in edges:
        nbr_count[u][types[v]] += 1
        nbr_count[v][types[u]] += 1

    # then sum over every middle edge
    n_paths = 0
    for u, v in edges:
        # warning: both orientations of the middle edge; reversed paths count separately
        for b, c in ((u, v), (v, u)):
            if types[b] == types[c]:
                continue
            x, y = [t for t in range(4) if t != types[b] and t != types[c]]
            # warning: end nodes need no "distinct from b, c" test: their types differ from types[b] and types[c]
            n_paths += nbr_count[b][x] * nbr_count[c][y] + nbr_count[b][y] * nbr_count[c][x]
    return n_paths
```

示例追踪（`types = [0, 1, 2, 3, 0, 3]`）：中间边 `{1, 2}` 的端点类型为 1 和 2，缺少类型 0 和 3。节点 1 有两个类型为 0 的邻居（0 和 4）、零个类型为 3 的邻居；节点 2 有两个类型为 3 的邻居（3 和 5）、零个类型为 0 的邻居。因此每个方向贡献 `2*2 + 0*0 = 4`，双向合计 8。中间边 `{2, 3}`、`{1, 4}`、`{3, 4}` 各贡献 2，`{0, 1}` 和 `{2, 5}` 各贡献 0，总计 14。

<details>
<summary>English Original</summary>

Fix the middle edge `(b, c)` of the path, in both orientations. The two end nodes must supply the two types
that `b` and `c` do not have, so only the types matter: let `x`, `y` be those two missing types. Either the
first node has type `x` and the last has type `y`, or the other way round. With `nbr_count[v][t]` the number of
neighbours of `v` of type `t`, the number of such paths with middle `(b, c)` is

```text
nbr_count[b][x] * nbr_count[c][y] + nbr_count[b][y] * nbr_count[c][x]
```

The end nodes cannot coincide with each other or with `b`, `c`, because the four types are different, so no
subtraction is needed. Summing over both orientations of every edge costs O(n + E). A brute force over all
n^4 tuples is already feasible at n = 50 (about 6 million tuples), and a dynamic programme over the
set of types used so far is the other standard route; the formula above is the shortest.

Trace of the example (`types = [0, 1, 2, 3, 0, 3]`): the middle edge `{1, 2}`, with types 1 and 2, misses
types 0 and 3. Node 1 has two type-0 neighbours (0 and 4) and no type-3 neighbour, node 2 has two type-3
neighbours (3 and 5) and no type-0 neighbour, so each orientation contributes `2*2 + 0*0 = 4`, for 8
in total. The middle edges `{2, 3}`, `{1, 4}` and `{3, 4}` contribute 2 each, and `{0, 1}`, `{2, 5}`
contribute 0; the sum is 14.

</details>

### Part 3

输入至多包含 20 个生物，而每轮只要发生吞食就会至少移除一个生物，因此有效轮数不超过 19 轮，每轮耗时 $O(m)$，直接按规则模拟即可。代码用 `taken` 布尔数组标记本轮已参与的生物；由于每个变大的吞食者都已被标记为 `taken`，按本轮开始时的大小比较与按实时大小比较完全等价，大小增长统一留到本轮结束后再结算即可。

```python
def last_standing(families: str, sizes: list[int]) -> str:
    """1 <= len(families) == len(sizes) <= 20, families are letters, sizes are positive integers.
    Returns "<family> <size>" of the largest organism once no eating event can occur."""
    # we simulate round by round: at most 19 eventful rounds of O(n) work
    family, size = list(families), list(sizes)  # we copy the inputs
    while True:
        n_alive = len(family)
        taken = [False] * n_alive  # has taken part in an eating event this round
        gain = [0] * n_alive
        eaten = [False] * n_alive
        any_event = False
        # first find this round's eating events
        for i in range(n_alive):
            if taken[i]:
                continue
            # warning: left neighbour is tried first; `taken` already reflects events earlier in this same round
            for j in (i - 1, i + 1):
                if 0 <= j < n_alive and not taken[j] and family[j] != family[i] and size[j] < size[i]:
                    taken[i] = taken[j] = True
                    gain[i] = size[j]
                    eaten[j] = True
                    any_event = True
                    break
        if not any_event:
            break
        # then apply them
        # warning: sizes change only here, after the round; a grown eater is `taken`, so nobody compared against it
        family, size = (
            [family[i] for i in range(n_alive) if not eaten[i]],
            [size[i] + gain[i] for i in range(n_alive) if not eaten[i]],
        )
    best = max(range(len(family)), key=lambda i: (size[i], -i))  # warning: -i makes the leftmost win a tie
    return f"{family[best]} {size[best]}"
```

<details>
<summary>English Original</summary>

The input has at most 20 organisms and every round with an event removes at least one, so there are at most
19 eventful rounds of O(m) work: direct simulation is enough. The rule is implemented literally with a
`taken` flag array; because every organism that grew is `taken`, comparing sizes at the start of the round is
the same as comparing current sizes, and the growth can be applied when the round ends.

</details>

### Part 4

给三种颜色编号 `C = 0, M = 1, Y = 2`，定义后缀动态规划表 `tail[d][c]` 为第 `d` 天选择颜色 `c` 时，第 `d..n-1` 天的最小总价。最后一天之后无需再付费，因此边界行 `tail[n]` 全为 0；对 `d < n`，状态转移方程为：

```text
tail[d][c] = price(c, d) + min(tail[d+1][q] for q != c)
```

其中 `price(c, d)` 为颜色 `c` 在第 `d` 天的价格，整个计划的最小总价即为 `min(tail[0][c])`。

为了在所有最优计划中取出字典序最小的一个，只需从第 0 天起正向贪心构造：假设前 `d` 天已固定为某个最优计划的前缀，那么与前一天不同的颜色 `q` 能够保持总价最优，当且仅当 `tail[d][q]` 在允许的颜色中最小；在这些颜色中取字典序最靠前的即可得到全局字典序最小的字符串（所有计划等长，字典序由首个不同位置决定）。时间和空间复杂度均为 $O(n)$。

```python
COLOURS = "CMY"


def cheapest_colours(cyan: list[int], magenta: list[int], yellow: list[int]) -> str:
    """len(cyan) == len(magenta) == len(yellow) == n, 1 <= n <= 10**5, 1 <= each price <= 10**9. Returns the plan
    of minimum total price as a string over C, M, Y; among equal prices, the alphabetically smallest string."""
    # tail[d][c] = prices[c][d] + min(tail[d+1][q] for q != c), with an all-zero row after the last day
    # we walk forward and, on each day, take the alphabetically first colour that keeps the plan optimal
    prices = [cyan, magenta, yellow]  # (3, n_days), prices[c][d]: price of colour c on day d
    n_days = len(cyan)
    # first the table, from the last day backwards
    # warning: the table runs from the back so that ties can be broken from the first day on
    tail = [[0] * 3 for _ in range(n_days + 1)]  # (n_days + 1, 3), cheapest price of days d.. if day d shows c
    for d in range(n_days - 1, -1, -1):
        for c in range(3):
            tail[d][c] = prices[c][d] + min(tail[d + 1][q] for q in range(3) if q != c)
    # then the plan, from the first day forwards
    plan = []
    yesterday = -1
    for d in range(n_days):
        # warning: min keeps the first of equal values, and the colours are tried in alphabetical order
        c = min((q for q in range(3) if q != yesterday), key=lambda q: tail[d][q])
        plan.append(COLOURS[c])
        yesterday = c
    return "".join(plan)
```

<details>
<summary>English Original</summary>

Number the colours `C = 0, M = 1, Y = 2` and let `tail[d][c]` be the minimum price of days `d..n-1` when day `d`
shows colour `c`. After the last day nothing is left to pay, so row `n` of `tail` is all zeros, and for `d < n`

```text
tail[d][c] = price(c, d) + min(tail[d+1][q] for q != c)
```

where `price(c, d)` is the entry of colour `c`'s list on day `d`. The minimum price of a plan is the smallest
`tail[0][c]`. To get the alphabetically first plan among the cheapest, walk forwards. Suppose the first `d` days are
already fixed as the start of some cheapest plan. A colour `q` different from the previous day's keeps the plan
cheapest exactly when `tail[d][q]` is the smallest among the allowed colours, and the alphabetically first such
colour gives the smallest string, because all plans have the same length and strings are compared at their first
difference. Time and space are O(n).

</details>

### 追问

- **Part 1（同图多起点查询）**：沿游走路径做记忆化（memoization），使每个节点的答案只计算一次。
- **Part 2（推广到 `k` 种类型、`k` 个节点的路径）**：对二元组 `(当前节点, 已用类型集合)` 做动态规划。
- **Part 3（改为右邻居优先）**：若将吞食优先级改为右邻居优先，哪些输入的结果会发生变化？
- **Part 4（推广到 `m` 种颜色）**：每一步只维护后一天最小和次小的两个状态值，时间复杂度仍可保持在 $O(nm)$。

<details>
<summary>English Original</summary>

- Part 1 for many starts on the same graph: compute each node's answer once with memoisation along the walk.
- Part 2 with `k` types and paths of `k` nodes: dynamic programme over (node, set of types used).
- Part 3 with the eating order reversed (right neighbour first): which inputs change their result?
- Part 4 with `m` colours, still O(nm) by keeping the two smallest values of the following day.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random
from itertools import permutations, product

# Examples from the statement
assert walk_end([7, 12, 40, 3, 90, 8], [12, 40, 3, 12, 7, 8], 90) == 3
assert walk_end([7, 12, 40, 3, 90, 8], [12, 40, 3, 12, 7, 8], 7) == 3
assert walk_end([7, 12, 40, 3, 90, 8], [12, 40, 3, 12, 7, 8], 12) == 3
assert walk_end([7, 12, 40, 3, 90, 8], [12, 40, 3, 12, 7, 8], 3) == 40
assert walk_end([7, 12, 40, 3, 90, 8], [12, 40, 3, 12, 7, 8], 8) == 8
assert walk_end([7, 12, 40, 3, 90, 8], [12, 40, 3, 12, 7, 8], 55) == 55
assert walk_end([], [], 0) == 0
assert walk_end([5, 8], [8, -2], 5) == -2
assert walk_end([5, 8], [5, 8], 5) == 5
assert walk_end([5, 8], [8, 8], 5) == 8

ex_types = [0, 1, 2, 3, 0, 3]
ex_edges = [(0, 1), (1, 2), (2, 3), (3, 4), (2, 5), (4, 1)]
assert count_typed_paths(6, ex_edges, ex_types) == 14
assert count_typed_paths(1, [], [0]) == 0

assert last_standing("ABABBCA", [4, 2, 5, 3, 1, 6, 2]) == "A 15"
assert last_standing("XYXY", [3, 3, 3, 3]) == "X 3"
assert last_standing("PQP", [5, 2, 4]) == "P 7"
assert last_standing("Q", [9]) == "Q 9"

assert cheapest_colours([1, 5, 6, 9], [5, 8, 5, 5], [6, 3, 1, 8]) == "CMYM"
assert cheapest_colours([4], [2], [3]) == "M"
assert cheapest_colours([1, 1], [1, 1], [1, 1]) == "CM"

random.seed(0)


# Part 1: brute force follows the walk with a list
def walk_brute(from_ids, to_ids, start):
    path = [start]
    while True:
        outs = [t for f, t in zip(from_ids, to_ids) if f == path[-1]]
        if not outs or outs[0] in path:
            return path[-1]
        path.append(outs[0])


for _ in range(2000):
    k = random.randint(1, 8)
    ids = random.sample(range(-20, 20), k + 1)
    sources = ids[:k]
    targets = [random.choice(ids) for _ in sources]  # a target may equal its source: self-loops
    start = random.choice(ids + [100])
    assert walk_end(sources, targets, start) == walk_brute(sources, targets, start)
# a long chain: 2 * 10**5 nodes
big = 200000
assert walk_end(list(range(big)), list(range(1, big + 1)), 0) == big
assert walk_end(list(range(big)), list(range(1, big)) + [0], 0) == big - 1


# Part 2: enumerate all 4-tuples of nodes
def paths_brute(n, edges, types):
    adj = [[False] * n for _ in range(n)]
    for u, v in edges:
        adj[u][v] = adj[v][u] = True
    count = 0
    for seq in permutations(range(n), 4):
        if all(adj[seq[i]][seq[i + 1]] for i in range(3)) and sorted(types[v] for v in seq) == [0, 1, 2, 3]:
            count += 1
    return count


for _ in range(300):
    n = random.randint(1, 8)
    pairs = [(u, v) for u in range(n) for v in range(u + 1, n)]
    edges = [e for e in pairs if random.random() < random.choice([0.3, 0.6, 0.9])]
    edges = [e if random.random() < 0.5 else (e[1], e[0]) for e in edges]
    types = [random.randrange(4) for _ in range(n)]
    assert count_typed_paths(n, edges, types) == paths_brute(n, edges, types)
n = 50
all_pairs = [(u, v) for u in range(n) for v in range(u + 1, n)]
random.shuffle(all_pairs)
count_typed_paths(n, all_pairs[:250], [random.randrange(4) for _ in range(n)])


# Part 3: re-implemented from the statement, with sizes read from the start of the round
def eat_brute(families, sizes):
    orgs = [[f, s] for f, s in zip(families, sizes)]
    while True:
        snapshot = [tuple(o) for o in orgs]
        used = set()
        eats = {}
        for i in range(len(snapshot)):
            if i in used:
                continue
            for j in (i - 1, i + 1):
                if 0 <= j < len(snapshot) and j not in used and snapshot[j][0] != snapshot[i][0] \
                        and snapshot[j][1] < snapshot[i][1]:
                    used.update({i, j})
                    eats[i] = j
                    break
        if not eats:
            break
        gone = set(eats.values())
        for i, j in eats.items():
            orgs[i][1] += snapshot[j][1]
        orgs = [o for k, o in enumerate(orgs) if k not in gone]
    top = max(o[1] for o in orgs)
    first = next(o for o in orgs if o[1] == top)
    return f"{first[0]} {first[1]}"


# Part 3, second reading: an eaten organism is removed at once and the line closes up
def eat_live_brute(families, sizes):
    line = [[f, s, False] for f, s in zip(families, sizes)]  # family, size, has taken part this round
    while True:
        for org in line:
            org[2] = False
        any_event = False
        for org in list(line):
            if org[2]:
                continue
            i = next(k for k, other in enumerate(line) if other is org)
            for j in (i - 1, i + 1):
                if 0 <= j < len(line) and not line[j][2] and line[j][0] != org[0] and line[j][1] < org[1]:
                    org[1] += line[j][1]
                    org[2] = line[j][2] = True
                    del line[j]
                    any_event = True
                    break
        if not any_event:
            break
    top = max(org[1] for org in line)
    first = next(org for org in line if org[1] == top)
    return f"{first[0]} {first[1]}"


for _ in range(3000):
    m = random.randint(1, 12)
    fams = "".join(random.choice("ABC") for _ in range(m))
    szs = [random.randint(1, 9) for _ in range(m)]
    assert last_standing(fams, szs) == eat_brute(fams, szs) == eat_live_brute(fams, szs)


# Part 4: try every colour string without equal neighbours and keep the smallest (price, string)
def plan_brute(prices):
    n = len(prices[0])
    scored = []
    for seq in product(range(3), repeat=n):
        if all(seq[d] != seq[d + 1] for d in range(n - 1)):
            scored.append((sum(prices[seq[d]][d] for d in range(n)), "".join("CMY"[c] for c in seq)))
    return min(scored)[1]


for _ in range(1500):
    n = random.randint(1, 8)
    top = 10 ** random.choice([0, 1, 3, 9])  # top = 1 makes every plan tie
    prices = [[random.randint(1, top) for _ in range(n)] for _ in range(3)]
    assert cheapest_colours(*prices) == plan_brute(prices)
big_plan = cheapest_colours(*[[random.randint(1, 10 ** 9) for _ in range(10 ** 5)] for _ in range(3)])
assert len(big_plan) == 10 ** 5 and all(a != b for a, b in zip(big_plan, big_plan[1:]))
```

</details>

</details>
