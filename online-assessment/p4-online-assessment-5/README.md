# Online Assessment 5

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Online assessment | ★☆☆☆☆ | Medium | SWE | bfs, grid, connected-components, sliding-window | 2 independent parts |
<!-- meta:end -->

## Problem

Two independent problems, each auto-graded against hidden tests; neither builds on the other. Solve each as a
function with the stated signature.

### Part 1 — Exactly Matching Objects

An image has `rows x cols` pixels, and a *mask* of the image is a matrix in which `mask[r][c]` is 1 if pixel
`(r, c)` is foreground and 0 if it is background. Two pixels are *adjacent* when they share an edge, so a pixel has
at most four adjacent pixels; pixels that touch only at a corner are not adjacent. An *object* of a mask is a
maximal set of foreground pixels in which every two pixels are joined by a chain of adjacent foreground pixels.

Two masks of the same image are given, `truth` and `pred`. Return the number of objects of `truth` that are also
objects of `pred`. Only the set of pixels decides: `pred` must have an object made of exactly the same pixels, so an
object that `pred` enlarges, shrinks, splits, merges with another object or shifts does not count.

```py
def exact_objects(truth: list[list[int]], pred: list[list[int]]) -> int:
    """1 <= len(truth), len(truth[0]) <= 500, rows have equal length, pred has the same shape as truth,
    every entry is 0 or 1. Returns the number of objects of truth that are also objects of pred."""
```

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

### Part 2 — Safe Batches

Reagents numbered `1` to `n` stand in a rack in this order. Each pair `(u, v)` in `reactions` says that reagents
`u` and `v` react with each other. A *batch* `lo..hi`, where `1 <= lo <= hi <= n`, takes the consecutive reagents
`lo, lo + 1, ..., hi` from the rack. A batch is *safe* if it holds no two reagents that react, that is, if no pair
of `reactions` has both of its reagents in the batch; a batch of one reagent is always safe. Return the number of
safe batches.

```py
def safe_batches(n: int, reactions: list[tuple[int, int]]) -> int:
    """1 <= n <= 10**5, 0 <= len(reactions) <= 2 * 10**5; every pair (u, v) has u != v and 1 <= u, v <= n,
    pairs may repeat and come in either order. Returns the number of batches lo..hi without a reacting pair."""
```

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

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding, part by part:

- Part 1: that pixels touching only at a corner belong to different objects, and that an object counts only when
  `pred` has exactly the same pixels, not a superset, a subset or a shifted copy.
- Part 2: that a batch of one reagent counts, and that the two reagents of a pair may come in either order.

### Part 1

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

### Part 2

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

### Follow-ups

- Part 1 with objects joined through corners too (8-connectivity): eight directions in the search, and the test on
  the neighbours covers the four diagonal ones as well.
- Part 1 counting the objects of `truth` that `pred` covers, possibly as part of a larger object: keep the test on
  the pixels of the object and drop the test on its neighbours.
- Part 2 returning the length of the longest safe batch: the largest `hi - block(hi)`.
- Part 2 with the reagents in the rack in any order, given as a list: replace every reagent in `reactions` by its
  position in the list, and the count stays the same.

<details>
<summary>Checks (runnable)</summary>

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
