# 在线测评（OA）5

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★☆☆☆☆ | 中等 | SWE | bfs, grid, connected-components, sliding-window | 2 个独立部分 |
<!-- meta:end -->

## 题目

共两道相互独立的子题，每道题都由隐藏测试用例自动评分，两道题互不依赖。请按给定的函数签名，把每道题实现为一个函数。

<details>
<summary>English Original</summary>

Two independent problems, each auto-graded against hidden tests; neither builds on the other. Solve each as a
function with the stated signature.

</details>

### Part 1 —— 完全一致的目标

一幅图像有 `rows x cols` 个像素。图像的*掩码*（mask）是一个矩阵：像素 `(r, c)` 是前景时，`mask[r][c]` 为 1；是背景时为 0。两个像素有一条公共边时称为*相邻*（adjacent），所以一个像素最多有四个相邻像素；只在角上接触的两个像素不相邻。掩码的一个*目标*（object）是由前景像素组成的极大集合，集合中任意两个像素都能通过一串相邻的前景像素连起来。

给定同一幅图像的两个掩码 `truth` 和 `pred`。返回 `truth` 中有多少个目标同时也是 `pred` 的目标。判断只看像素集合：`pred` 必须有一个由完全相同的像素组成的目标。所以，如果 `pred` 把一个目标扩大、缩小、拆开、与别的目标合并或者平移，这个目标就不算。

数据范围：`truth` 有 1 到 500 行、1 到 500 列，各行长度相同；`pred` 的形状与 `truth` 相同；每个元素都是 0 或 1。

```py
def exact_objects(truth: list[list[int]], pred: list[list[int]]) -> int:
    """1 <= len(truth), len(truth[0]) <= 500, rows have equal length, pred has the same shape as truth,
    every entry is 0 or 1. Returns the number of objects of truth that are also objects of pred."""
```

例如：

```text
truth               pred
1 1 0 0 1 1 0 1     1 1 0 0 1 1 1 1
1 0 0 0 0 0 0 0     1 0 0 0 0 0 0 0
0 0 1 1 1 0 1 1     0 0 1 0 1 0 1 1
0 0 0 0 0 0 0 1     0 0 0 0 0 0 0 1
1 1 0 1 0 0 0 0     0 1 1 0 1 0 0 0

exact_objects(truth, pred) == 2
  {(0, 0), (0, 1), (1, 0)}         在两个掩码中都是一个目标
  {(2, 6), (2, 7), (3, 7)}         在两个掩码中都是一个目标
  {(0, 4), (0, 5)} 和 {(0, 7)}     pred 通过 (0, 6) 把它们连成一个更大的目标
  {(2, 2), (2, 3), (2, 4)}         pred 缺少 (2, 3)，在这里变成两个更小的目标
  {(4, 0), (4, 1)} 和 {(4, 3)}     pred 中的形状相同，但都向东移了一个像素，像素不同
```

<details>
<summary>English Original</summary>

An image has `rows x cols` pixels, and a *mask* of the image is a matrix in which `mask[r][c]` is 1 if pixel
`(r, c)` is foreground and 0 if it is background. Two pixels are *adjacent* when they share an edge, so a pixel has
at most four adjacent pixels; pixels that touch only at a corner are not adjacent. An *object* of a mask is a
maximal set of foreground pixels in which every two pixels are joined by a chain of adjacent foreground pixels.

Two masks of the same image are given, `truth` and `pred`. Return the number of objects of `truth` that are also
objects of `pred`. Only the set of pixels decides: `pred` must have an object made of exactly the same pixels, so an
object that `pred` enlarges, shrinks, splits, merges with another object or shifts does not count.

Example:

```text
truth               pred
1 1 0 0 1 1 0 1     1 1 0 0 1 1 1 1
1 0 0 0 0 0 0 0     1 0 0 0 0 0 0 0
0 0 1 1 1 0 1 1     0 0 1 0 1 0 1 1
0 0 0 0 0 0 0 1     0 0 0 0 0 0 0 1
1 1 0 1 0 0 0 0     0 1 1 0 1 0 0 0

exact_objects(truth, pred) == 2
  {(0, 0), (0, 1), (1, 0)}         an object of both masks
  {(2, 6), (2, 7), (3, 7)}         an object of both masks
  {(0, 4), (0, 5)} and {(0, 7)}    pred joins them through (0, 6) into one larger object
  {(2, 2), (2, 3), (2, 4)}         pred lacks (2, 3) and has two smaller objects there instead
  {(4, 0), (4, 1)} and {(4, 3)}    pred has the same shapes one pixel further east, on other pixels
```

</details>

### Part 2 —— 安全批次

编号为 `1` 到 `n` 的试剂按编号顺序放在一个试剂架上。`reactions` 中的每个数对 `(u, v)` 表示试剂 `u` 和试剂 `v` 会相互反应。设 `1 <= lo <= hi <= n`，*批次*（batch）`lo..hi` 从架上取出连续的试剂 `lo, lo + 1, ..., hi`。如果批次里没有两种会相互反应的试剂，也就是 `reactions` 中没有哪个数对的两种试剂都在这个批次里，这个批次就是*安全的*（safe）。只含一种试剂的批次总是安全的。返回安全批次的个数。

数据范围：`1 <= n <= 10**5`，`0 <= len(reactions) <= 2 * 10**5`；每个数对 `(u, v)` 都满足 `1 <= u, v <= n` 且 `u != v`；同一个数对可以重复出现，两种试剂的先后顺序也不固定。

```py
def safe_batches(n: int, reactions: list[tuple[int, int]]) -> int:
    """1 <= n <= 10**5, 0 <= len(reactions) <= 2 * 10**5; every pair (u, v) has u != v and 1 <= u, v <= n,
    pairs may repeat and come in either order. Returns the number of batches lo..hi without a reacting pair."""
```

例如（按批次的最后一种试剂 `hi` 列出安全批次）：

```text
safe_batches(6, [(2, 5), (4, 3), (6, 5)]) == 10      21 个批次中有 10 个是安全的

hi    以 hi 结尾的安全批次         以 hi 结尾的其他批次为什么不安全
1     1..1
2     1..2  2..2
3     1..3  2..3  3..3
4     4..4                         1..4、2..4 和 3..4 都含有 3 和 4，而它们会反应
5     4..5  5..5                   1..5、2..5 和 3..5 都含有 3 和 4
6     6..6                         更长的批次都含有 5 和 6
```

<details>
<summary>English Original</summary>

Reagents numbered `1` to `n` stand in a rack in this order. Each pair `(u, v)` in `reactions` says that reagents
`u` and `v` react with each other. A *batch* `lo..hi`, where `1 <= lo <= hi <= n`, takes the consecutive reagents
`lo, lo + 1, ..., hi` from the rack. A batch is *safe* if it holds no two reagents that react, that is, if no pair
of `reactions` has both of its reagents in the batch; a batch of one reagent is always safe. Return the number of
safe batches.

Example, with the safe batches listed by their last reagent `hi`:

```text
safe_batches(6, [(2, 5), (4, 3), (6, 5)]) == 10      10 of the 21 batches are safe

hi    safe batches ending at hi    why the other batches ending at hi are not safe
1     1..1
2     1..2  2..2
3     1..3  2..3  3..3
4     4..4                         1..4, 2..4 and 3..4 hold 3 and 4, which react
5     4..5  5..5                   1..5, 2..5 and 3..5 hold 3 and 4
6     6..6                         every longer batch holds 5 and 6
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码之前，值得逐部分和面试官确认以下几点：

- Part 1：只在角上接触的像素属于不同的目标；只有当 `pred` 的像素完全相同时，目标才算数，超集、子集或平移后的副本都不算。
- Part 2：只含一种试剂的批次也要计数；数对中两种试剂的先后顺序不固定。

<details>
<summary>English Original</summary>

Worth confirming before coding, part by part:

- Part 1: that pixels touching only at a corner belong to different objects, and that an object counts only when
  `pred` has exactly the same pixels, not a superset, a subset or a shifted copy.
- Part 2: that a batch of one reagent counts, and that the two reagents of a pair may come in either order.

</details>

### Part 1

设 `O` 是 `truth` 的一个目标。如果 `O` 也是 `pred` 的目标，那么 `pred` 在 `O` 的每个像素上都是 1；又因为目标是极大的，`pred` 在 `O` 之外、与 `O` 相邻的每个像素上都是 0。反过来也成立。假设 `pred` 在 `O` 上都是 1，在与 `O` 相邻的像素上都是 0。把 `O` 连起来的像素链只经过 `O` 的像素，而这些像素在 `pred` 中也是 1，所以 `O` 落在 `pred` 的某一个目标 `P` 之内。如果 `P` 有一个 `O` 之外的像素，`P` 内就有一条从 `O` 通向它的像素链；这条链上第一个不属于 `O` 的像素与 `O` 相邻，并且在 `pred` 中是 1，矛盾。所以 `P = O`。

与 `O` 相邻的像素在 `truth` 中都是 0，这同样来自极大性。所以判定条件就是：`pred` 在 `O` 上、以及在 `O` 周围的像素上，都与 `truth` 一致。这样就不需要给 `pred` 的目标编号。对 `truth` 的每个目标做一次*广度优先搜索*（breadth-first search），检查搜索到的每个像素在 `pred` 中的值，再检查它在 `truth` 中属于背景的相邻像素在 `pred` 中的值。这个判定对两个掩码一视同仁，答案本来也应当如此。每个像素最多进入队列一次，并且只看四个相邻像素，所以时间是 `O(rows * cols)`。

```python
from collections import deque

directions = [(-1, 0), (1, 0), (0, -1), (0, 1)]


def exact_objects(truth: list[list[int]], pred: list[list[int]]) -> int:
    """1 <= len(truth), len(truth[0]) <= 500, rows have equal length, pred has the same shape as truth,
    every entry is 0 or 1. Returns the number of objects of truth that are also objects of pred."""
    # an object O of truth is an object of pred iff pred is 1 on O and 0 on every pixel next to O,
    # and those pixels are 0 in truth, so one search over the objects of truth decides each of them
    rows, cols = len(truth), len(truth[0])
    seen = [[False] * cols for _ in range(rows)]  # (rows, cols)
    ans = 0
    for r0 in range(rows):
        for c0 in range(cols):
            if truth[r0][c0] == 0 or seen[r0][c0]:
                continue
            # we search the object of truth that contains (r0, c0)
            seen[r0][c0] = True
            queue = deque([(r0, c0)])  # warning: a queue, not recursion: one object can cover 250000 pixels
            exact = True
            while queue:
                r, c = queue.popleft()
                if pred[r][c] == 0:  # pred drops a pixel of the object
                    exact = False  # warning: no early exit, the rest of the object would come back as a new one
                for dr, dc in directions:
                    if not (0 <= r+dr < rows and 0 <= c+dc < cols):
                        continue
                    if truth[r+dr][c+dc] == 0:
                        if pred[r+dr][c+dc] == 1:  # the object of pred reaches past the object of truth
                            exact = False
                    elif not seen[r+dr][c+dc]:
                        seen[r+dr][c+dc] = True
                        queue.append((r+dr, c+dc))
            ans += exact
    return ans
```

<details>
<summary>English Original</summary>

Let `O` be an object of `truth`. If `O` is also an object of `pred`, then `pred` is 1 on every pixel of `O` and,
because an object is maximal, 0 on every pixel adjacent to `O` outside it. The converse holds too. Suppose `pred` is
1 on `O` and 0 on the pixels adjacent to `O`. The chains that connect `O` run through pixels of `O`, which are 1 in
`pred`, so `O` lies inside a single object `P` of `pred`. If `P` had a pixel outside `O`, a chain inside `P` would
lead to it from `O`, and the first pixel of that chain outside `O` would be adjacent to `O` and 1 in `pred`. So
`P = O`.

The pixels adjacent to `O` are 0 in `truth`, again by maximality, so the test reads: `pred` agrees with `truth` on
`O` and on the pixels around it. No labelling of `pred` is needed. A *breadth-first search* over each object of
`truth` checks the value in `pred` of every pixel it reaches and of every neighbour that is background in `truth`.
The test treats the two masks alike, as the answer must. Every pixel enters the queue at most once and looks at four
neighbours, so the time is `O(rows * cols)`.

</details>

### Part 2

把每个数对写成 `u < v` 的形式 `(u, v)`。批次 `lo..hi` 同时含有这两种试剂，当且仅当 `lo <= u` 且 `v <= hi`。固定最后一种试剂 `hi`。只有满足 `v <= hi` 的数对才可能落在以 `hi` 结尾的批次里，而这样的数对恰好排除 `lo <= u` 的那些批次。设 `block(hi)` 是所有满足 `v <= hi` 的数对中最大的 `u`，没有这样的数对时为 0。那么批次 `lo..hi` 安全，当且仅当 `lo > block(hi)`，所以以 `hi` 结尾的安全批次有 `hi - block(hi)` 个。答案就是 `hi` 从 1 取到 `n` 时 `hi - block(hi)` 的总和。

设 `nearest[v]` 是比 `v` 小、并且与 `v` 反应的最大试剂编号，那么 `block(hi) = max(block(hi - 1), nearest[hi])`，它是一个累计最大值。在 `hi` 之前结束的数对仍然起作用：在例子里，只看数对 `(2, 5)` 的话，`hi = 5` 时 `lo = 3` 是允许的；但 3 和 4 之间的反应要求 `lo` 大于 3。这就是双指针*滑动窗口*（sliding window）的闭式写法：随着 `hi` 增大，最小的安全 `lo` 不会变小。遍历一次数对、再遍历一次试剂，时间是 `O(n + len(reactions))`。答案最大可达 `n (n + 1) / 2`，约为 `5 * 10**9`，超出了 32 位整数能表示的范围。

```python
def safe_batches(n: int, reactions: list[tuple[int, int]]) -> int:
    """1 <= n <= 10**5, 0 <= len(reactions) <= 2 * 10**5; every pair (u, v) has u != v and 1 <= u, v <= n,
    pairs may repeat and come in either order. Returns the number of batches lo..hi without a reacting pair."""
    # lo..hi holds the pair u < v iff lo <= u and v <= hi, so lo..hi is safe iff lo > block(hi), where
    # block(hi) is the largest u over the pairs u < v with v <= hi; then hi - block(hi) safe batches end at hi
    nearest = [0] * (n + 1)  # (n + 1,), nearest[v]: the largest u < v that reacts with v, 0 if none
    for u, v in reactions:
        u, v = min(u, v), max(u, v)  # warning: a pair may come as (larger, smaller)
        nearest[v] = max(nearest[v], u)
    ans = block = 0
    for hi in range(1, n + 1):
        block = max(block, nearest[hi])  # warning: a running maximum, a pair that ended before hi still blocks
        ans += hi - block
    return ans
```

<details>
<summary>English Original</summary>

Write each pair as `(u, v)` with `u < v`. The batch `lo..hi` holds both reagents exactly when `lo <= u` and
`v <= hi`. Fix the last reagent `hi`. Only the pairs with `v <= hi` can lie inside a batch that ends at `hi`, and
such a pair rules out exactly the batches with `lo <= u`. So with `block(hi)` the largest `u` over the pairs with
`v <= hi`, or 0 if there is none, the batch `lo..hi` is safe exactly when `lo > block(hi)`, and `hi - block(hi)`
safe batches end at `hi`. The answer is the sum of `hi - block(hi)` over `hi = 1, ..., n`.

With `nearest[v]` the largest reagent below `v` that reacts with `v`, `block(hi) = max(block(hi - 1), nearest[hi])`,
a running maximum. A pair that ends before `hi` still blocks: in the example, the pair `(2, 5)` alone would allow
`lo = 3` at `hi = 5`, but the reaction between 3 and 4 keeps `lo` above 3. This is the two-pointer *sliding window*
in closed form, since the smallest safe `lo` never decreases as `hi` grows. One pass over the pairs and one over the
reagents take `O(n + len(reactions))` time. The answer can reach `n (n + 1) / 2`, about `5 * 10**9`, more than a
32-bit integer holds.

</details>

### 追问

- Part 1 改为角上接触也算相连（8 连通）：搜索时用八个方向，对相邻像素的检查也要包括四个对角方向。
- Part 1 改为统计被 `pred` 覆盖的 `truth` 目标，允许它只是 `pred` 中某个更大目标的一部分：保留对目标自身像素的检查，去掉对相邻像素的检查。
- Part 2 改为返回最长安全批次的长度：取 `hi - block(hi)` 的最大值。
- Part 2 中试剂在架上的顺序任意，以列表给出：把 `reactions` 中的每种试剂换成它在列表中的位置，计数结果不变。

<details>
<summary>English Original</summary>

- Part 1 with objects joined through corners too (8-connectivity): eight directions in the search, and the test on
  the neighbours covers the four diagonal ones as well.
- Part 1 counting the objects of `truth` that `pred` covers, possibly as part of a larger object: keep the test on
  the pixels of the object and drop the test on its neighbours.
- Part 2 returning the length of the longest safe batch: the largest `hi - block(hi)`.
- Part 2 with the reagents in the rack in any order, given as a list: replace every reagent in `reactions` by its
  position in the list, and the count stays the same.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random

# Examples from the statement
ex_truth = [[1, 1, 0, 0, 1, 1, 0, 1],
            [1, 0, 0, 0, 0, 0, 0, 0],
            [0, 0, 1, 1, 1, 0, 1, 1],
            [0, 0, 0, 0, 0, 0, 0, 1],
            [1, 1, 0, 1, 0, 0, 0, 0]]
ex_pred = [[1, 1, 0, 0, 1, 1, 1, 1],
           [1, 0, 0, 0, 0, 0, 0, 0],
           [0, 0, 1, 0, 1, 0, 1, 1],
           [0, 0, 0, 0, 0, 0, 0, 1],
           [0, 1, 1, 0, 1, 0, 0, 0]]
ex_truth_copy, ex_pred_copy = [row[:] for row in ex_truth], [row[:] for row in ex_pred]
assert exact_objects(ex_truth, ex_pred) == 2
assert ex_truth == ex_truth_copy and ex_pred == ex_pred_copy  # the inputs are not changed
assert exact_objects(ex_pred, ex_truth) == 2  # the two masks play the same role
assert exact_objects(ex_truth, ex_truth) == 7
assert exact_objects([[0]], [[0]]) == 0 and exact_objects([[1]], [[1]]) == 1 and exact_objects([[1]], [[0]]) == 0
assert exact_objects([[1, 0], [0, 1]], [[1, 0], [0, 1]]) == 2  # corners do not join
assert exact_objects([[1, 0], [0, 1]], [[1, 1], [0, 1]]) == 0  # pred joins both through (0, 1)
assert exact_objects([[1], [1], [1]], [[1], [0], [1]]) == 0  # pred splits the object

assert safe_batches(6, [(2, 5), (4, 3), (6, 5)]) == 10
assert safe_batches(1, []) == 1 and safe_batches(4, []) == 10
assert safe_batches(3, [(1, 3), (3, 1), (1, 3)]) == 5  # one pair, repeated and in both orders
assert safe_batches(4, [(1, 2), (2, 3), (3, 4)]) == 4  # only the batches of one reagent are safe
assert safe_batches(5, [(3, 4), (1, 5)]) == 9  # (1, 5) alone would allow 2..5, but 3 and 4 still react

random.seed(0)


# Part 1: label the objects of each mask with a union-find, then intersect the two sets of objects
def objects_brute(mask):
    parent = {(r, c): (r, c) for r in range(len(mask)) for c in range(len(mask[0])) if mask[r][c] == 1}

    def find(p):
        while parent[p] != p:
            p = parent[p]
        return p

    for r, c in list(parent):
        for q in ((r + 1, c), (r, c + 1)):
            if q in parent:
                parent[find(q)] = find((r, c))
    groups = {}
    for p in parent:
        groups.setdefault(find(p), set()).add(p)
    return {frozenset(group) for group in groups.values()}


n_exact = 0
for _ in range(2000):
    rows, cols = random.randint(1, 6), random.randint(1, 6)
    truth = [[random.randint(0, 1) for _ in range(cols)] for _ in range(rows)]
    pred = [row[:] for row in truth]
    for _ in range(random.randint(0, 3)):  # flip a few pixels, so that many objects survive
        r, c = random.randrange(rows), random.randrange(cols)
        pred[r][c] ^= 1
    expected = len(objects_brute(truth) & objects_brute(pred))
    assert exact_objects(truth, pred) == expected, (truth, pred)
    n_exact += expected
assert 1500 < n_exact < 4000
n = 500
checker = [[(r + c) % 2 for c in range(n)] for r in range(n)]
assert exact_objects(checker, checker) == n * n // 2  # 125000 objects of one pixel
full = [[1] * n for _ in range(n)]
holed = [row[:] for row in full]
holed[250][250] = 0
assert exact_objects(full, full) == 1 and exact_objects(full, holed) == 0 and exact_objects(holed, full) == 0
snake = [[1 if r % 2 == 0 or c == (n - 1 if r % 4 == 1 else 0) else 0 for c in range(n)] for r in range(n)]
assert exact_objects(snake, snake) == 1  # one winding object, a path of more than 10**5 pixels


# Part 2: test every batch against every pair
def batches_brute(n, reactions):
    return sum(1 for lo in range(1, n + 1) for hi in range(lo, n + 1)
               if not any(lo <= u <= hi and lo <= v <= hi for u, v in reactions))


for _ in range(3000):
    n = random.randint(1, 9)
    reactions = [tuple(random.sample(range(1, n + 1), 2)) for _ in range(random.randint(0, 6))] if n > 1 else []
    assert safe_batches(n, reactions) == batches_brute(n, reactions), (n, reactions)
n = 10**5
assert safe_batches(n, []) == n * (n + 1) // 2
assert safe_batches(n, [(i + 1, i) for i in range(1, n)]) == n
assert safe_batches(n, [(n, 1)] * 2 * 10**5) == n * (n + 1) // 2 - 1
pairs = [tuple(random.sample(range(1, n + 1), 2)) for _ in range(2 * 10**5)]
assert safe_batches(n, pairs) == safe_batches(n, [(v, u) for u, v in reversed(pairs)])
```

</details>

</details>
