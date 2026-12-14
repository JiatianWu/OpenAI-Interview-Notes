# Largest Side With No Square Over the Limit

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Online assessment | ★☆☆☆☆ | Medium | SWE | matrix, prefix-sum, binary-search | 2 parts |
<!-- meta:end -->

## Problem

`grid` is a matrix of integers with `rows` rows and `cols` columns, given as a list of rows. For a *side* `k` with
`1 <= k <= min(rows, cols)`, a *k × k square* is the block of entries in `k` consecutive rows and `k` consecutive
columns, and its *sum* is the sum of those `k * k` entries; the grid has `(rows - k + 1) * (cols - k + 1)` squares
of side `k`. Call a side `k` *feasible* for a number `limit` when no k × k square sums to more than `limit`; one
square within the limit is not enough. The *answer* for `limit` is the largest feasible side, or `0` if no side is
feasible.

### Part 1 — Non-negative entries

Every entry is at least `0`. Return the answer for one limit.

```py
def largest_feasible_side(grid: list[list[int]], limit: int) -> int:
    """1 <= rows, cols <= 1000, rows of equal length, 0 <= grid[r][c] <= 10**6, 0 <= limit <= 10**12.
    Returns the largest k such that every k x k square of grid sums to at most limit, or 0 if there is
    no such k."""
```

Example:

```text
grid = [[3, 1, 0, 2, 4],
        [0, 2, 5, 1, 0],
        [1, 4, 2, 0, 3],
        [2, 0, 1, 3, 1]]         # largest square sum: side 1 -> 5, side 2 -> 13, side 3 -> 18, side 4 -> 29

largest_feasible_side(grid, 17) == 2
  side 2: the largest 2 x 2 sum is 13, in rows 1-2 and columns 1-2 (2 + 5 + 4 + 2)
  side 3: four of the six 3 x 3 squares are within 17, but rows 0-2 with columns 0-2 and
          rows 1-3 with columns 1-3 both sum to 18
largest_feasible_side(grid, 18) == 3
largest_feasible_side(grid, 29) == 4        the two 4 x 4 squares sum to 27 and 29
largest_feasible_side(grid, 4) == 0         the 5 in row 1, column 2 is a 1 x 1 square over the limit
```

### Part 2 — Entries of any sign, many limits

Entries may now be negative, and the same grid is asked about many limits. Return the answer for every limit, in
the order of `limits`.

```py
def largest_feasible_sides(grid: list[list[int]], limits: list[int]) -> list[int]:
    """1 <= rows, cols <= 200, rows of equal length, -10**6 <= grid[r][c] <= 10**6; 1 <= len(limits) <= 10**5,
    -10**12 <= limits[i] <= 10**12. Returns ans with ans[i] the largest feasible side for limits[i], or 0 if
    no side is feasible for it."""
```

Example:

```text
grid = [[-2,  8, -1, -6],
        [-2, -2, -3, -7],
        [ 8, -3,  2,  5]]        # largest square sum: side 1 -> 8, side 2 -> 2, side 3 -> 5

largest_feasible_sides(grid, [4, 5, 1, 8]) == [2, 3, 0, 3]
  limit 4: side 2 is feasible; sides 1 and 3 are not (8 > 4, 5 > 4)
  limit 5: sides 2 and 3 are feasible
  limit 1: no side is feasible
  limit 8: every side is feasible
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding: that a side is feasible only if every square of that side is within the limit,
not just one, and that the answer is `0` when no side is; and whether entries can be negative, which decides
between the two parts.

### Part 1

**Prefix sums.** Let `prefix[r][c]` be the sum of the entries above row `r` and left of column `c`. The k × k
square in rows `r - k .. r - 1` and columns `c - k .. c - 1` then sums to
`prefix[r][c] - prefix[r - k][c] - prefix[r][c - k] + prefix[r - k][c - k]`: four lookups after building the
table in `O(rows * cols)`.

**Feasibility only shrinks.** With non-negative entries, a square contains squares of every smaller side, and its
sum is at least theirs. So once some square of side `s` exceeds the limit, every side `k >= s` is infeasible,
because some k × k square contains that one. Every side below the smallest such `s` is feasible, by the choice of
`s`. The answer is therefore `bad - 1`, where `bad` is the smallest side of a square over the limit, or
`min(rows, cols) + 1` if no square is over it.

**Finding `bad` in one pass.** The squares that share a bottom-right corner are nested, so their sums grow with the
side. Scan the corners and keep `bad`, the smallest side over the limit found so far. At a corner only a side below
`bad` can lower it, and if the square of side `bad - 1`, or the largest that fits at the corner, is within the
limit, so is every smaller square there. Each corner thus costs at most one test that passes, plus one test for
every step down of `bad`, and `bad` steps down at most `min(rows, cols)` times in all: `O(rows * cols)` time and
memory. A
binary search over the side, with a test of every square at each step, also works, at a factor
`log min(rows, cols)` more.

```python
def largest_feasible_side(grid: list[list[int]], limit: int) -> int:
    """1 <= rows, cols <= 1000, rows of equal length, 0 <= grid[r][c] <= 10**6, 0 <= limit <= 10**12.
    Returns the largest k such that every k x k square of grid sums to at most limit, or 0 if there is
    no such k."""
    rows, cols = len(grid), len(grid[0])
    # prefix[r][c] = sum of grid[r'][c'] over r' < r and c' < c
    prefix = [[0] * (cols + 1) for _ in range(rows + 1)]  # (rows + 1, cols + 1)
    for r in range(rows):
        for c in range(cols):
            prefix[r+1][c+1] = prefix[r][c+1] + prefix[r+1][c] - prefix[r][c] + grid[r][c]
    # entries >= 0, so a square sums to at least any square inside it: once a square of side s is over the
    # limit, every side >= s is infeasible, and the answer is bad - 1 for the smallest such side bad
    bad = min(rows, cols) + 1  # the smallest side of a square over the limit found so far
    for r in range(1, rows + 1):
        for c in range(1, cols + 1):  # the squares whose last row is r - 1 and last column is c - 1
            k = min(bad - 1, r, c)  # warning: only a side below bad can lower it, and the square has to fit
            # these squares are nested, so once one is within the limit, every smaller one is too
            while k >= 1 and prefix[r][c] - prefix[r-k][c] - prefix[r][c-k] + prefix[r-k][c-k] > limit:
                bad = k
                k -= 1
    return bad - 1
```

### Part 2

**Feasibility no longer shrinks.** With negative entries a square can sum to less than a square inside it. In the
example, side 1 is infeasible for the limit 4 because of an entry 8, while every 2 × 2 square sums to at most 2.
No side rules out another, so every side needs its own test.

**The largest sum of each side.** Side `k` is feasible for `limit` exactly when `best[k] <= limit`, where `best[k]`
is the largest sum of a k × k square. With the prefix table of Part 1 every square costs four lookups, and all
sides together have `sum((rows - k + 1) * (cols - k + 1) for k in 1 .. min(rows, cols))` squares, fewer than
`rows * cols * min(rows, cols)`, about `2.7 * 10**6` for a `200 × 200` grid. The squares of side `k` whose top row
is `r` sum to `strip[c + k] - strip[c]`, where `strip` is `prefix[r + k] - prefix[r]` taken entry by entry, so two
passes of `map` over a strip give a whole row of squares.

**Many limits.** The answer for `limit` is the largest `k` with `best[k] <= limit`. Sort the sides by `best[k]` and
record the largest `k` seen so far along that order: the sides feasible for `limit` are a prefix of the order,
whose length a binary search finds. With `K = min(rows, cols)`, that costs `O(K log K)` once and `O(log K)` per
limit.

```python
from bisect import bisect_right
from itertools import accumulate
from operator import sub


def largest_feasible_sides(grid: list[list[int]], limits: list[int]) -> list[int]:
    """1 <= rows, cols <= 200, rows of equal length, -10**6 <= grid[r][c] <= 10**6; 1 <= len(limits) <= 10**5,
    -10**12 <= limits[i] <= 10**12. Returns ans with ans[i] the largest feasible side for limits[i], or 0 if
    no side is feasible for it."""
    rows, cols = len(grid), len(grid[0])
    prefix = [[0] * (cols + 1) for _ in range(rows + 1)]  # (rows + 1, cols + 1)
    for r in range(rows):
        for c in range(cols):
            prefix[r+1][c+1] = prefix[r][c+1] + prefix[r+1][c] - prefix[r][c] + grid[r][c]

    def largest_sum(k: int) -> int:
        # the k x k squares with top row r sum to strip[c + k] - strip[c], strip = prefix[r + k] - prefix[r]
        strips = (list(map(sub, prefix[r + k], prefix[r])) for r in range(rows - k + 1))  # each (cols + 1,)
        return max(max(map(sub, strip[k:], strip)) for strip in strips)

    # with negative entries a side can be feasible while a smaller one is not, so every side gets its own test:
    # side k is feasible for a limit exactly when its largest square sum is at most the limit
    order = sorted((largest_sum(k), k) for k in range(1, min(rows, cols) + 1))  # (K,), K = min(rows, cols)
    sums = [largest for largest, _ in order]  # (K,), ascending
    top_side = list(accumulate((k for _, k in order), max))  # (K,), the largest side among order[:i + 1]
    ans = []
    for limit in limits:
        n_feasible = bisect_right(sums, limit)  # warning: bisect_right, a largest sum equal to limit is feasible
        ans.append(top_side[n_feasible - 1] if n_feasible else 0)
    return ans
```

### Follow-ups

- At least one square within the limit instead of all of them: with non-negative entries this is also closed under
  smaller sides, and the scan turns around: keep the largest side `good` found so far and test only side
  `good + 1` at each corner, growing `good` while the test passes, `O(rows * cols)`.
- Rectangles: call `(a, b)` feasible if every `a × b` block is within the limit. With non-negative entries the
  largest feasible width can only shrink as the height grows, so a staircase walk finds it for every height with at
  most `rows + cols` tests of every block, `O((rows + cols) * rows * cols)` time.
- One limit with entries of any sign: test the sides from the largest down, stop at the first feasible one, and
  stop testing a side at its first square over the limit; the worst case stays `O(rows * cols * min(rows, cols))`.
- With NumPy, all k × k sums of one side are one expression on the prefix array `P`,
  `P[k:, k:] - P[:-k, k:] - P[k:, :-k] + P[:-k, :-k]`, so Part 2 takes one vectorised step per side.

<details>
<summary>Checks (runnable)</summary>

```python
import random

import numpy as np

# Part 1: the examples of the statement and edge cases
ex_grid = [[3, 1, 0, 2, 4],
           [0, 2, 5, 1, 0],
           [1, 4, 2, 0, 3],
           [2, 0, 1, 3, 1]]
assert largest_feasible_side(ex_grid, 17) == 2 and largest_feasible_side(ex_grid, 18) == 3
assert largest_feasible_side(ex_grid, 29) == 4 and largest_feasible_side(ex_grid, 4) == 0
assert [largest_feasible_side(ex_grid, limit) for limit in (5, 12, 13, 28, 10**12)] == [1, 1, 2, 3, 4]
assert largest_feasible_side([[7]], 7) == 1 and largest_feasible_side([[7]], 6) == 0
assert largest_feasible_side([[0, 0, 0, 0]], 0) == 1  # one row: side 1 only
assert largest_feasible_side([[1], [2]], 2) == 1 and largest_feasible_side([[1], [2]], 1) == 0  # one column
assert ex_grid == [[3, 1, 0, 2, 4], [0, 2, 5, 1, 0], [1, 4, 2, 0, 3], [2, 0, 1, 3, 1]]  # the input is not changed

# Part 2: the examples of the statement and edge cases
ex_signed = [[-2, 8, -1, -6],
             [-2, -2, -3, -7],
             [8, -3, 2, 5]]
assert largest_feasible_sides(ex_signed, [4, 5, 1, 8]) == [2, 3, 0, 3]
assert largest_feasible_sides(ex_signed, [2, -17, 10**12, -10**12]) == [2, 0, 3, 0]
assert largest_feasible_sides(ex_grid, [17, 18, 29, 4]) == [2, 3, 4, 0]  # non-negative entries: as in Part 1
assert largest_feasible_sides([[-5]], [-5, -6]) == [1, 0]


# every side tested by summing every square entry by entry, straight from the definition
def feasible_sides(grid, limit):
    rows, cols = len(grid), len(grid[0])
    return [k for k in range(1, min(rows, cols) + 1)
            if all(sum(grid[top + i][left + j] for i in range(k) for j in range(k)) <= limit
                   for top in range(rows - k + 1) for left in range(cols - k + 1))]


rng = random.Random(0)
n_gaps = 0
for _ in range(1500):
    rows, cols = rng.randint(1, 6), rng.randint(1, 6)
    grid = [[rng.randint(0, 9) for _ in range(cols)] for _ in range(rows)]
    limit = rng.randint(0, 150)
    assert largest_feasible_side(grid, limit) == max(feasible_sides(grid, limit), default=0), (grid, limit)
    signed = [[rng.randint(-9, 9) for _ in range(cols)] for _ in range(rows)]
    limits = [rng.randint(-40, 60) for _ in range(6)]
    feasible = [feasible_sides(signed, limit) for limit in limits]
    assert largest_feasible_sides(signed, limits) == [max(f, default=0) for f in feasible], (signed, limits)
    n_gaps += any(f != list(range(1, len(f) + 1)) for f in feasible)  # a feasible side above an infeasible one
assert n_gaps > 300

# Part 1 at the limits: a 1000 x 1000 grid of 7s, where side k sums to 7 * k * k everywhere
n = 1000
sevens = [[7] * n for _ in range(n)]
assert largest_feasible_side(sevens, 7 * 300**2) == 300 and largest_feasible_side(sevens, 7 * 300**2 - 1) == 299
assert largest_feasible_side(sevens, 10**12) == 1000
spike = [[0] * n for _ in range(n)]
spike[n - 1][n - 1] = 10**6  # a single entry in the last corner that the scan reaches
assert largest_feasible_side(spike, 10**6 - 1) == 0 and largest_feasible_side(spike, 10**6) == 1000

# Part 2 at the limits: a 199 x 200 checkerboard of +1 and -1, where even sides sum to 0 and odd sides to +-1
board = [[1 if (r + c) % 2 == 0 else -1 for c in range(200)] for r in range(199)]
assert largest_feasible_sides(board, [0, -1, 1] * 33334) == [198, 0, 199] * 33334
signed = [[rng.randint(-10**6, 10**6) for _ in range(200)] for _ in range(200)]
P = np.zeros((201, 201), dtype=np.int64)  # (rows + 1, cols + 1), an independent prefix table in NumPy
P[1:, 1:] = np.cumsum(np.cumsum(np.array(signed, dtype=np.int64), axis=0), axis=1)
best = [int((P[k:, k:] - P[:-k, k:] - P[k:, :-k] + P[:-k, :-k]).max()) for k in range(1, 201)]  # (200,)
probe = sorted(set(best))[::7] + [-10**12, 10**12]
expected = [max((k for k in range(1, 201) if best[k - 1] <= limit), default=0) for limit in probe]
assert largest_feasible_sides(signed, probe) == expected
assert sum((201 - k) ** 2 for k in range(1, 201)) == 2686700  # the squares of a 200 x 200 grid, quoted above
print("all checks passed")
```

</details>

</details>
