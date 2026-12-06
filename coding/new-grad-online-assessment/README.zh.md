# 应届生在线测评（OA）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★★★☆☆ | 简单 | SWE | graph, counting, simulation, dp | 4 个独立部分 |
<!-- meta:end -->

## 题目

四道相互独立的题目，由系统自动评测，隐藏测试用例；各部分之间没有依赖。每部分都按给定签名实现为一个函数。

### Part 1 —— 函数图上游走的终点

一个*有向图*（directed graph）的节点用整数标识（不一定连续，可以为负），*边*（edge）`u -> v` 是有向的，允许 `u = v`（*自环*，self-loop）。
图中每个节点至多有一条出边，所以边用两个等长列表给出：第 `i` 条边从 `from_ids[i]` 指向 `to_ids[i]`，
`from_ids` 中的值两两不同。只出现在 `to_ids` 中、或两个列表都没出现的节点没有出边。

从节点 `start` 出发的*游走*（walk）是节点序列 `w_0 = start, w_1, w_2, ...`，其中 `w_{t+1}` 是离开 `w_t` 的
那条唯一边的终点。游走在第一个满足下列任一条件的 `w_t` 处停止：

- `w_t` 没有出边；
- 离开 `w_t` 的边的终点 `w` 已经出现在 `w_0, ..., w_t` 中。

返回这个最后的节点 `w_t`。第二种情形下，它是游走即将闭合成环之前的那个节点，而不是环的入口。自环算作长度为 1 的环：游走走到唯一的出边是自环的节点时，就停在该节点。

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

一个无向简单图（没有自环，没有重边）的节点为 `0, ..., n - 1`，边表 `edges` 由无序点对组成。
节点 `v` 带有一个*类型*（type）`types[v]`，取值于 `{0, 1, 2, 3}`。

*4 点路径*（4-path）是由四个两两不同的节点组成的序列 `(v_1, v_2, v_3, v_4)`，并且对 `i = 1, 2, 3`，
`v_i` 与 `v_{i+1}` 相邻。如果 `types[v_1], ..., types[v_4]` 恰好是 `0, 1, 2, 3` 的一个排列（每个数各出现一次），
就称它*覆盖*（covering）全部类型。序列是有序的：`(v_1, v_2, v_3, v_4)` 与它的反向序列 `(v_4, v_3, v_2, v_1)`
算作两条不同的 4 点路径。返回覆盖全部类型的 4 点路径的条数。

```py
def count_typed_paths(n: int, edges: list[tuple[int, int]], types: list[int]) -> int:
    """1 <= n <= 50, len(edges) <= 250, types[v] in {0, 1, 2, 3}. Returns the number of ordered
    4-node paths whose four nodes have four different types."""
```

例子：`n = 6`，`types = [0, 1, 2, 3, 0, 3]`，`edges = [(0,1), (1,2), (2,3), (3,4), (2,5), (4,1)]`。
答案是 `14`：不计方向共有七条覆盖路径，即 `(0,1,2,3)`、`(0,1,2,5)`、`(4,1,2,3)`、`(4,1,2,5)`、`(1,2,3,4)`、
`(2,1,4,3)`、`(2,3,4,1)`，每条连同它的反向序列各算一次。序列 `(0,1,4,3)` 不覆盖，因为 `4` 与 `0` 类型相同。

### Part 3 —— 直线上的邻居吞食

`families` 是一个字符串，`sizes` 是等长（`m <= 20`）的正整数列表。第 `i` 个生物（从 0 开始，自左向右）属于
家族 `families[i]`，大小为 `sizes[i]`。模拟按*轮*（round）进行；每一轮都基于该轮开始时的队列，大小取该时刻的值。

在一轮中，按 `i = 0, 1, ..., m - 1` 的顺序依次处理各位置。每个生物要么是*空闲*（free）的，要么是*已参与*（used）的；
开始时全部空闲，一个生物在吞食他人或被吞食时变为已参与。处理位置 `i` 时：

1. 若生物 `i` 已参与，什么也不做。
2. 否则，称一个邻居 `j`（`j = i - 1` 或 `j = i + 1`，若存在）是*可吞食的*（edible），当且仅当它空闲、
   与生物 `i` 属于不同家族，并且大小严格小于生物 `i`。
3. 若左邻居可吞食，生物 `i` 吞食它；否则若右邻居可吞食，生物 `i` 吞食右邻居；否则什么也不做。
   `i` 吞食 `j` 后，两者都变为已参与，`j` 将被移除。

一轮结束时，把所有被吞食的生物从队列中移除，每个吞食者的大小增加它所吞食生物的大小。若这一轮至少发生了
一次吞食，就在新队列上开始下一轮；否则模拟结束。以 `"<family> <size>"` 的形式返回最大生物的家族与大小；
若有多个生物并列最大，取最左边的。

```py
def last_standing(families: str, sizes: list[int]) -> str:
    """1 <= len(families) == len(sizes) <= 20, families are letters, sizes are positive integers.
    Returns "<family> <size>" of the largest organism once no eating event can occur."""
```

例子：`families = "ABABBCA"`，`sizes = [4, 2, 5, 3, 1, 6, 2]`。

```text
Round 1   line: A4 B2 A5 B3 B1 C6 A2
  i=0  A4: no left neighbour; right B2 is free, other family, smaller      -> A4 eats B2
  i=1  B2: used
  i=2  A5: left B2 is used; right B3 is free, other family, smaller         -> A5 eats B3
  i=3  B3: used
  i=4  B1: left B3 is used; right C6 is larger                             -> nothing
  i=5  C6: left B1 is free, other family, smaller                          -> C6 eats B1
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

### Part 4 —— 最便宜的配色计划

一家店连续 `n` 天每天挂出一条横幅。横幅的颜色是青（cyan，`C`）、品红（magenta，`M`）或黄（yellow，`Y`）之一，
三个价格列表 `cyan`、`magenta`、`yellow` 分别给出该颜色的横幅在每一天的价格：第 `d` 天挂青色横幅的价格是 `cyan[d]`，
品红是 `magenta[d]`，黄色是 `yellow[d]`。连续两天不能挂同一种颜色。一个*计划*（plan）为每一天选定一种颜色，
它的*总价*是各天价格之和。返回总价最小的计划，用长为 `n` 的字符串表示，第 `d` 个字符是第 `d` 天的颜色。
若有多个计划总价同为最小，返回字典序（lexicographic order）最小的那个字符串（从第一天起逐天比较，`C < M < Y`）。

```py
def cheapest_colours(cyan: list[int], magenta: list[int], yellow: list[int]) -> str:
    """len(cyan) == len(magenta) == len(yellow) == n, 1 <= n <= 10**5, 1 <= each price <= 10**9. Returns the plan
    of minimum total price as a string over C, M, Y; among equal prices, the alphabetically smallest string."""
```

例子：`cyan = [1, 5, 6, 9]`，`magenta = [5, 8, 5, 5]`，`yellow = [6, 3, 1, 8]` 的答案是 `"CMYM"`，总价
`1 + 8 + 1 + 5 = 15`；计划 `"CYCM"` 的总价也是 `1 + 3 + 6 + 5 = 15`，没有更便宜的计划，而 `"CMYM"` 的字典序更小。

## 参考解答

<details>
<summary>展开参考解答</summary>

编码前分部分值得确认的点：Part 1 中游走遇到已访问节点时返回哪个节点（返回当前节点，而不是重复出现的那个）、
`start` 本身可能没有出边，以及自环会让游走停在它自己的节点上；Part 2 中一条路径与它的反向序列分别计数；
Part 3 中大小在每轮开始时比较、左邻居优先（被吞食的生物是立即移除还是在一轮结束时移除，结果相同，因为吞食过或被吞食过的
生物在这一轮里不再参与）；Part 4 中几个最便宜的计划并列时，从第一天起按字典序决定。

### Part 1

用字典按起点索引各条边，模拟游走并记录已访问节点集合。每个节点至多加入一次，所以时间是 O(E)。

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

固定路径中间的那条边 `(b, c)`，两个方向都要考虑。两个端点必须提供 `b` 和 `c` 所没有的那两种类型，所以只有类型
重要：设 `x`、`y` 是缺少的两种类型。要么第一个节点类型为 `x`、最后一个类型为 `y`，要么相反。记 `nbr_count[v][t]`
为 `v` 的类型为 `t` 的邻居个数，则以 `(b, c)` 为中间边的这类路径条数为

```text
nbr_count[b][x] * nbr_count[c][y] + nbr_count[b][y] * nbr_count[c][x]
```

四种类型互不相同，所以两个端点既不会彼此重合，也不会与 `b`、`c` 重合，无需做减法。对每条边的两个方向求和，
总时间 O(n + E)。对全部 n^4 个四元组暴力枚举在 n = 50 时（约 600 万个四元组）也是可行的；对“已用类型集合”做
动态规划是另一种标准做法，上面的公式最短。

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

例子的计算过程（`types = [0, 1, 2, 3, 0, 3]`）：中间边 `{1, 2}` 的类型是 1 和 2，缺少类型 0 和 3。节点 1 有两个
类型为 0 的邻居（0 和 4），没有类型为 3 的邻居；节点 2 有两个类型为 3 的邻居（3 和 5），没有类型为 0 的邻居，
所以每个方向贡献 `2*2 + 0*0 = 4`，合计 8。中间边 `{2, 3}`、`{1, 4}`、`{3, 4}` 各贡献 2，`{0, 1}`、`{2, 5}` 贡献 0，
总和为 14。

### Part 3

最多 20 个生物，且有吞食事件的每一轮至少移除一个生物，所以至多 19 轮有事件的轮次，每轮 O(m) 工作量：
直接模拟就够了。规则用 `taken` 标记数组逐字实现；由于每个变大的生物都已参与（`taken`），在每轮开始时比较大小
与比较当前大小等价，增长可以在该轮结束时再应用。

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

给颜色编号 `C = 0, M = 1, Y = 2`，设 `tail[d][c]` 是第 `d..n-1` 天的最小总价，条件是第 `d` 天挂颜色 `c`。
最后一天之后无需再付钱，所以 `tail` 的第 `n` 行全为 0，对 `d < n`

```text
tail[d][c] = price(c, d) + min(tail[d+1][q] for q != c)
```

其中 `price(c, d)` 是颜色 `c` 的价格列表在第 `d` 天的值。计划的最小总价就是 `tail[0][c]` 中最小的那个。
要在最便宜的计划中取字典序最小的，就从前往后走。假设前 `d` 天已经确定为某个最便宜计划的开头。与前一天不同的颜色 `q`
能让计划保持最便宜，当且仅当 `tail[d][q]` 在允许的颜色中最小；其中字典序最小的颜色给出最小的字符串，
因为所有计划等长，字符串在第一个不同的位置比较。时间与空间都是 O(n)。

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
- Part 4 有 `m` 种颜色，仍是 O(nm)：保留后一天最小的两个值。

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
