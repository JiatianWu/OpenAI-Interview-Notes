# 应届生在线测评（OA）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★★★☆☆ | 简单 | SWE | graph, counting, simulation, dp | 4 个独立部分 |
<!-- meta:end -->

## 题目

本题是四道相互独立的题目，每道都由系统用隐藏的测试用例自动评分，各部分之间没有依赖。每道题都按给出的签名实现成一个函数。

### Part 1 —— 函数图上游走的终点

*有向图*（directed graph）的节点用整数标识（不一定连续，可以是负数），*边*（edge）`u -> v` 是有向的。允许 `u = v`，这样的边叫*自环*（self-loop）。本题的图里每个节点最多有一条出边，所以边用两个等长列表给出，长度不超过 `2 * 10**5`：第 `i` 条边从 `from_ids[i]` 指向 `to_ids[i]`，`from_ids` 里的值两两不同。只出现在 `to_ids` 里、或者两个列表里都没有的节点，没有出边。

从节点 `start` 出发的*游走*（walk）是节点序列 `w_0 = start, w_1, w_2, ...`，其中 `w_{t+1}` 是 `w_t` 唯一一条出边的终点。游走在第一个满足下面任一条件的 `w_t` 处停止：

- `w_t` 没有出边；
- `w_t` 出边的终点 `w` 已经出现在 `w_0, ..., w_t` 中。

返回最后这个节点 `w_t`。在第二种情况下，它是游走闭合成环前的最后一个节点，而不是环的入口。自环算作长度为 1 的环：如果游走走到的节点唯一的出边是自环，游走就停在这个节点。

```py
def walk_end(from_ids: list[int], to_ids: list[int], start: int) -> int:
    """len(from_ids) == len(to_ids) <= 2 * 10**5; from_ids are distinct."""
```

例子：边为 `7 -> 12`、`12 -> 40`、`40 -> 3`、`3 -> 12`、`90 -> 7`、`8 -> 8`。

```text
walk_end(..., 90) -> 3    游走：90, 7, 12, 40, 3；3 的出边指回已访问过的 12
walk_end(..., 3)  -> 40   游走：3, 12, 40；40 的出边指回 3
walk_end(..., 8)  -> 8    8 的唯一出边是自环
walk_end(..., 55) -> 55   节点 55 没有出边
```

### Part 2 —— 覆盖四种类型的四点路径

给定一张无向简单图（没有自环，也没有重边），节点是 `0, ..., n - 1`（`1 <= n <= 50`），边表 `edges` 由无序点对组成，最多有 250 条边。节点 `v` 的*类型*（type）是 `types[v]`，取 `{0, 1, 2, 3}` 中的一个值。

*4 点路径*（4-path）是由四个两两不同的节点组成的序列 `(v_1, v_2, v_3, v_4)`，其中 `v_i` 和 `v_{i+1}` 相邻（`i = 1, 2, 3`）。如果 `types[v_1], ..., types[v_4]` 是 `0, 1, 2, 3` 的一个排列（每个数正好出现一次），就说这条路径*覆盖*（covering）了全部类型。序列是有序的：`(v_1, v_2, v_3, v_4)` 和它的反向序列 `(v_4, v_3, v_2, v_1)` 是两条不同的 4 点路径。返回覆盖全部类型的 4 点路径的条数。

```py
def count_typed_paths(n: int, edges: list[tuple[int, int]], types: list[int]) -> int:
    """1 <= n <= 50, len(edges) <= 250, types[v] in {0, 1, 2, 3}. Returns the number of ordered
    4-node paths whose four nodes have four different types."""
```

例子：`n = 6`，`types = [0, 1, 2, 3, 0, 3]`，`edges = [(0,1), (1,2), (2,3), (3,4), (2,5), (4,1)]`。答案是 `14`：不区分方向时，共有七条覆盖全部类型的 4 点路径，即 `(0,1,2,3)`、`(0,1,2,5)`、`(4,1,2,3)`、`(4,1,2,5)`、`(1,2,3,4)`、`(2,1,4,3)` 和 `(2,3,4,1)`，每条路径和它的反向序列各算一次。序列 `(0,1,4,3)` 没有覆盖全部类型，因为节点 `4` 和节点 `0` 的类型相同。

### Part 3 —— 直线上的邻居吞食

`families` 是由字母组成的字符串，`sizes` 是与它等长的正整数列表，长度 `m` 满足 `1 <= m <= 20`。生物从左到右编号，从 0 开始；第 `i` 个生物属于家族 `families[i]`，大小是 `sizes[i]`。模拟按*轮*（round）进行。每一轮都基于这一轮开始时的那一排生物，大小也取那一刻的值。

每一轮里，按 `i = 0, 1, ..., m - 1` 的顺序依次处理各个位置。每个生物要么*空闲*（free），要么*已参与*（used）。一轮开始时所有生物都空闲；生物吞食别的生物或被吞食后，就变为已参与。处理位置 `i` 时：

1. 如果生物 `i` 已参与，什么也不做。
2. 否则，检查生物 `i` 的邻居 `j`（`j = i - 1` 或 `j = i + 1`，如果存在）。如果 `j` 空闲、和生物 `i` 属于不同家族，并且大小严格小于生物 `i`，就称 `j` 是*可吞食的*（edible）。
3. 如果左邻居可吞食，生物 `i` 吞食左邻居；否则，如果右邻居可吞食，生物 `i` 吞食右邻居；否则什么也不做。`i` 吞食 `j` 后，两者都变为已参与，之后会移除 `j`。

一轮结束时，所有被吞食的生物都从这一排中移除，每个吞食者的大小加上它吞食的那个生物的大小。如果这一轮至少发生了一次吞食，就在新的一排上开始下一轮；否则模拟结束。模拟结束后，以 `"<family> <size>"` 的形式返回最大生物的家族和大小；有多个生物并列最大时，取最左边的那个。

```py
def last_standing(families: str, sizes: list[int]) -> str:
    """1 <= len(families) == len(sizes) <= 20, families are letters, sizes are positive integers.
    Returns "<family> <size>" of the largest organism once no eating event can occur."""
```

例子：`families = "ABABBCA"`，`sizes = [4, 2, 5, 3, 1, 6, 2]`。

```text
第 1 轮   这一排：A4 B2 A5 B3 B1 C6 A2
  i=0  A4：没有左邻居；右邻居 B2 空闲、家族不同、更小        -> A4 吞食 B2
  i=1  B2：已参与
  i=2  A5：左邻居 B2 已参与；右邻居 B3 空闲、家族不同、更小  -> A5 吞食 B3
  i=3  B3：已参与
  i=4  B1：左邻居 B3 已参与；右邻居 C6 更大                  -> 什么也不做
  i=5  C6：左邻居 B1 空闲、家族不同、更小                    -> C6 吞食 B1
  i=6  A2：左邻居 C6 已参与；没有右邻居                      -> 什么也不做
  新的一排：A6 A8 C7 A2   （A2 对 C6 来说也是可吞食的，但左邻居优先）
第 2 轮   这一排：A6 A8 C7 A2
  i=0  A6：右邻居 A8 家族相同                                -> 什么也不做
  i=1  A8：左邻居家族相同；右邻居 C7 空闲、家族不同、更小    -> A8 吞食 C7
  i=2  C7：已参与
  i=3  A2：左邻居 C7 已参与                                  -> 什么也不做
  新的一排：A6 A15 A2
第 3 轮   没有发生吞食，模拟结束。
last_standing("ABABBCA", [4, 2, 5, 3, 1, 6, 2]) == "A 15"
```

### Part 4 —— 最便宜的配色计划

一家店连续 `n` 天（`1 <= n <= 10**5`）每天挂一条横幅。横幅的颜色是青（cyan，`C`）、品红（magenta，`M`）或黄（yellow，`Y`）。三个价格列表 `cyan`、`magenta`、`yellow` 的长度都是 `n`，分别给出对应颜色的横幅每天的价格：第 `d` 天青色横幅的价格是 `cyan[d]`，品红色是 `magenta[d]`，黄色是 `yellow[d]`。每个价格都在 1 到 `10**9` 之间。连续两天不能挂同一种颜色。*计划*（plan）为每一天选定一种颜色，它的*总价*（price）是各天价格之和。返回总价最小的计划，用长度为 `n` 的字符串表示，第 `d` 个字母是第 `d` 天的颜色。如果有多个计划的总价都是最小值，返回字典序（lexicographic order）最小的那个（从第一天起逐天比较，`C < M < Y`）。

```py
def cheapest_colours(cyan: list[int], magenta: list[int], yellow: list[int]) -> str:
    """len(cyan) == len(magenta) == len(yellow) == n, 1 <= n <= 10**5, 1 <= each price <= 10**9. Returns the plan
    of minimum total price as a string over C, M, Y; among equal prices, the alphabetically smallest string."""
```

例子：`cyan = [1, 5, 6, 9]`，`magenta = [5, 8, 5, 5]`，`yellow = [6, 3, 1, 8]` 时，答案是 `"CMYM"`，总价 `1 + 8 + 1 + 5 = 15`。计划 `"CYCM"` 的总价也是 `1 + 3 + 6 + 5 = 15`，没有更便宜的计划，而 `"CMYM"` 的字典序更小。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码前，值得逐个部分确认下面几点：

- Part 1：游走遇到已访问的节点时返回哪个节点（返回当前节点，而不是重复出现的那个）；`start` 本身可能没有出边；自环会让游走停在自环所在的节点。
- Part 2：一条路径和它的反向序列分别计数。
- Part 3：大小按每轮开始时的值比较，并且左邻居优先。被吞食的生物立即移除还是在一轮结束时移除，结果都一样，因为吞食过或被吞食过的生物在这一轮里不再参与。
- Part 4：几个最便宜的计划并列时，从第一天起按字典序决定。

### Part 1

用字典按起点索引所有边，然后模拟游走，同时维护已访问节点的集合。每个节点最多加入一次，所以时间是 O(E)。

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

### Part 2

固定路径中间的那条边 `(b, c)`，两个方向都要考虑。两个端点必须补上 `b` 和 `c` 没有的那两种类型，所以只需要关心类型：设 `x`、`y` 是缺少的两种类型。要么第一个节点的类型是 `x`、最后一个节点的类型是 `y`，要么反过来。记 `nbr_count[v][t]` 为 `v` 的邻居中类型为 `t` 的个数，那么以 `(b, c)` 为中间边的这类路径的条数是：

```text
nbr_count[b][x] * nbr_count[c][y] + nbr_count[b][y] * nbr_count[c][x]
```

四种类型互不相同，所以两个端点既不会彼此重合，也不会和 `b`、`c` 重合，不需要做减法。对每条边的两个方向求和，总时间是 O(n + E)。在 n = 50 时，直接暴力枚举全部 n^4 个四元组也可行（大约 600 万个）；另一种标准做法是对“到目前为止用过的类型集合”做动态规划。上面的公式写起来最短。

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

例子的计算过程（`types = [0, 1, 2, 3, 0, 3]`）：中间边 `{1, 2}` 两端的类型是 1 和 2，缺少类型 0 和 3。节点 1 有两个类型为 0 的邻居（0 和 4），没有类型为 3 的邻居；节点 2 有两个类型为 3 的邻居（3 和 5），没有类型为 0 的邻居。所以每个方向贡献 `2*2 + 0*0 = 4`，两个方向合计 8。中间边 `{2, 3}`、`{1, 4}`、`{3, 4}` 各贡献 2，`{0, 1}` 和 `{2, 5}` 贡献 0，总和是 14。

### Part 3

输入最多有 20 个生物，而每个发生了吞食的轮次至少移除一个生物，所以发生吞食的轮次最多 19 轮，每轮的工作量是 O(m)，直接模拟就够了。规则用 `taken` 标记数组按字面实现。每个变大的生物都已参与（`taken` 为真），所以按每轮开始时的大小比较，和按当前大小比较结果相同，增长可以留到这一轮结束时再加上。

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

### Part 4

给颜色编号 `C = 0, M = 1, Y = 2`。设 `tail[d][c]` 为第 `d` 天挂颜色 `c` 时，第 `d..n-1` 天的最小总价。最后一天之后不用再付钱，所以 `tail` 的第 `n` 行全是 0；对 `d < n`，有

```text
tail[d][c] = price(c, d) + min(tail[d+1][q] for q != c)
```

其中 `price(c, d)` 是颜色 `c` 的价格列表里第 `d` 天的值。计划的最小总价就是 `tail[0][c]` 中最小的那个。要在最便宜的计划里取字典序最小的一个，就从前往后走。假设前 `d` 天已经定好，是某个最便宜计划的开头。与前一天不同的颜色 `q` 能让计划保持最便宜，当且仅当 `tail[d][q]` 在允许的颜色里最小。在满足条件的颜色里取字母顺序最靠前的那个，得到的字符串就最小，因为所有计划长度相同，字符串在第一个不同的位置比较大小。时间和空间都是 O(n)。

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

### 追问

- Part 1 在同一张图上有很多个起点：沿游走路径做记忆化，每个节点的答案只算一次。
- Part 2 推广到 `k` 种类型、`k` 个节点的路径：对（节点，已用类型集合）做动态规划。
- Part 3 把吞食顺序改成右邻居优先：哪些输入的结果会改变？
- Part 4 推广到 `m` 种颜色：保留后一天最小的两个值，时间仍是 O(nm)。

<details>
<summary>检查（可运行）</summary>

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
