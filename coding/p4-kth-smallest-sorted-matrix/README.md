# K-th Smallest Entry in a Sorted Matrix

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★☆☆☆☆ | Medium | SWE | heap, binary-search, matrix | 2 parts | Phone screen |
<!-- meta:end -->

## Problem

A *sorted matrix* has `m` rows and `n` columns of integers, and both its rows and its columns are non-decreasing:
`matrix[r][c] <= matrix[r][c + 1]` and `matrix[r][c] <= matrix[r + 1][c]` wherever both entries exist, so a value
may repeat along a row or a column. For `1 <= k <= m · n`, the *k-th smallest* entry is the value at index `k - 1`
of the sorted list of all `m · n` entries, in which equal entries occupy separate indices. Both parts raise
`ValueError` for any other `k`.

### Part 1 — Merge the rows

The matrix is given as a list of `m` rows, with `1 <= m, n <= 1000`. Return its k-th smallest entry in
`O(min(m, k) + k log min(m, k))` time, with `O(min(m, k))` memory besides the matrix.

```py
def kth_smallest(matrix: list[list[int]], k: int) -> int:
    """matrix has m rows and n columns, 1 <= m, n <= 1000, integer entries, every row and every column
    non-decreasing. Returns the k-th smallest entry; k = 1 is the minimum, and equal entries take separate
    positions. Raises ValueError unless 1 <= k <= m * n."""
```

Example:

```text
matrix = [[-3, 0, 0,  7],
          [-1, 0, 4,  9],
          [ 2, 5, 5, 12]]           # in order: -3 -1 0 0 0 2 4 5 5 7 9 12
kth_smallest(matrix, 1)             # -3
kth_smallest(matrix, 4)             # 0: the third, fourth and fifth entries in order are all 0
kth_smallest(matrix, 6)             # 2
kth_smallest(matrix, 12)            # 12
kth_smallest(matrix, 13)            # ValueError: the matrix has 12 entries
```

### Part 2 — A matrix too large to hold

Now the matrix has `1 <= rows, cols <= 10**5` rows and columns, up to `10**10` entries, and it is not stored: a
function `entry(r, c)` returns the entry in row `r` and column `c`. The entries are integers in
`[-10**18, 10**18]`, and rows and columns are non-decreasing as before. Return the k-th smallest entry with
`O((rows + cols) log V)` calls of `entry`, where `V = entry(rows - 1, cols - 1) - entry(0, 0) + 1` is the number of
integers from the smallest entry to the largest, while keeping only `O(1)` entries at a time.

```py
from typing import Callable


def kth_smallest_on_demand(rows: int, cols: int, entry: Callable[[int, int], int], k: int) -> int:
    """entry(r, c) returns the entry in row r and column c of a rows x cols integer matrix whose rows and
    columns are non-decreasing; 1 <= rows, cols <= 10**5, entries in [-10**18, 10**18].
    Returns the k-th smallest entry as in Part 1, and raises ValueError unless 1 <= k <= rows * cols.
    Calls entry O((rows + cols) * log V) times, V = entry(rows - 1, cols - 1) - entry(0, 0) + 1,
    and keeps O(1) entries at a time."""
```

Example: the multiplication table with three rows and four columns.

```text
entry = lambda r, c: (r + 1) * (c + 1)      #  1  2  3  4
                                            #  2  4  6  8
                                            #  3  6  9 12
kth_smallest_on_demand(3, 4, entry, 7)      # 4: in order 1 2 2 3 3 4 4 6 6 8 9 12
kth_smallest_on_demand(3, 4, entry, 8)      # 6
kth_smallest_on_demand(3, 4, entry, 13)     # ValueError: the table has 12 entries
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Points to confirm with the interviewer: that `k` counts from the smallest entry and that equal entries take
separate places; and that the entries are integers, which lets a search over values stop exactly at an entry.

### Part 1

**The idea.** Every row is sorted, so the smallest entry not taken yet is the first untaken entry of some row. This
is the merge step of a *k-way merge*: the *min-heap* `heads` holds the next entry of each row as `(entry, r, c)`,
and each pop takes the smallest entry left and pushes the next entry of the same row, if the row has one. After
`k - 1` pops, the top of the heap is the k-th smallest entry. The example with `k = 4`:

```text
heapify    heap: (-3, 0, 0) (-1, 1, 0) (2, 2, 0)
pop -3     push (0, 0, 1)    heap: (-1, 1, 0) (0, 0, 1) (2, 2, 0)
pop -1     push (0, 1, 1)    heap: (0, 0, 1) (0, 1, 1) (2, 2, 0)
pop 0      push (0, 0, 2)    heap: (0, 0, 2) (0, 1, 1) (2, 2, 0)   ->  the top entry, 0, is the 4th smallest
```

**Only the first `min(m, k)` rows matter.** Let `v` be the k-th smallest entry of the matrix; the first `min(m, k)`
rows have the same k-th smallest entry. If `m <= k` they are the whole matrix. Otherwise:

- Their k-th smallest is at least `v`, since leaving entries out never lowers the k-th smallest.
- They hold `k` entries that are at most `v`, so their k-th smallest is at most `v`. Either the `k` smallest
  entries of the matrix all lie in them, or one of those, `matrix[r][c] <= v` with `r >= k`, lies below them; then
  the `k` entries `matrix[0][0], ..., matrix[k-1][0]` are each at most `matrix[r][0] <= matrix[r][c]`, because
  columns and rows are non-decreasing.

**Cost.** So the heap starts with `min(m, k)` entries, which `heapify` arranges in `O(min(m, k))` time, and it never
grows, since each pop is followed by at most one push. The `k - 1` pops and pushes cost `O(log min(m, k))` each,
which gives `O(min(m, k) + k log min(m, k))` time and `O(min(m, k))` memory.

```python
import heapq


def kth_smallest(matrix: list[list[int]], k: int) -> int:
    """matrix has m rows and n columns, 1 <= m, n <= 1000, integer entries, every row and every column
    non-decreasing. Returns the k-th smallest entry; k = 1 is the minimum, and equal entries take separate
    positions. Raises ValueError unless 1 <= k <= m * n."""
    rows, cols = len(matrix), len(matrix[0])
    if not 1 <= k <= rows * cols:
        raise ValueError(f"k = {k} is not in 1..{rows * cols}")
    # every row is sorted, so the smallest entry not taken yet is the first untaken entry of some row:
    # we merge the rows with a heap of one entry per row and take k - 1 entries off it
    # rows k, k+1, ... can be left out: column 0 puts k entries of rows 0..k-1 below any of their entries
    heads = [(matrix[r][0], r, 0) for r in range(min(rows, k))]  # (min(m, k),)
    heapq.heapify(heads)
    for _ in range(k - 1):
        _, r, c = heapq.heappop(heads)
        if c + 1 < cols:  # warning: a finished row adds nothing, the heap shrinks
            heapq.heappush(heads, (matrix[r][c + 1], r, c + 1))
    return heads[0][0]
```

### Part 2

With `k` up to `10**10`, merging is out of the question; the search runs over values instead.

**Searching.** Let `count(x)`, `count_at_most` in the code, be the number of entries at most `x`. It never decreases
as `x` grows, and the answer is the smallest integer `x` with `count(x) >= k`: for that `x`,
`count(x - 1) < k <= count(x)`, so some entry equals `x`, fewer than `k` entries are smaller, and at least `k` are
at most `x`. The answer lies between the smallest entry `entry(0, 0)` and the largest `entry(rows - 1, cols - 1)`,
so a *binary search* over these `V` integers calls `count` at most `ceil(log2 V)` times, at most 61 times for
entries in `[-10**18, 10**18]`.

**The loop.** `lo` and `hi` start at `entry(0, 0)` and `entry(rows - 1, cols - 1)`, and the answer stays in
`[lo, hi]`: if `count_at_most(mid) >= k`, the answer is at most `mid` and `hi = mid`; otherwise it is above `mid`
and `lo = mid + 1`. `mid = (lo + hi) // 2` rounds down, for negative values too, so `mid < hi` and every round
shrinks the range until `lo == hi`.

**Counting.** In column `c` the entries at most `x` form a top part, of `t(c)` entries, and `t(c)` never grows with
`c`, since each row is non-decreasing. A *staircase walk* traces the boundary: start at the bottom-left corner; if
`entry(r, c) <= x`, the whole column down to row `r` counts, so add `r + 1` and move right; otherwise row `r` has
nothing more to give from column `c` on, so move up. Every step moves up or right, so a count reads at most
`rows + cols - 1` entries and keeps two indices.

The example with `k = 7`, and the walk of `count_at_most(4)`:

```text
lo  hi  mid  count_at_most(mid)
 1  12    6  9 >= 7, so hi = 6
 1   6    3  5 <  7, so lo = 4
 4   6    5  7 >= 7, so hi = 5
 4   5    4  7 >= 7, so hi = 4
 4   4       lo == hi: the answer is 4

count_at_most(4):  (2, 0) holds 3 <= 4: add 3, right    (2, 1) holds 6 > 4: up
                   (1, 1) holds 4 <= 4: add 2, right    (1, 2) holds 6 > 4: up
                   (0, 2) holds 3 <= 4: add 1, right    (0, 3) holds 4 <= 4: add 1, right    ->  7
```

**Heap or search.** The heap costs `O(min(m, k) + k log min(m, k))` time and reads about `k` entries, so it wins
for small `k`, and it needs nothing but comparisons. The search costs `O((m + n) log V)` time whatever `k` is, keeps
`O(1)` entries and never needs the matrix in memory, but it needs integer entries. For the median of a
`1000 × 1000` matrix, the heap pops half a million entries, while the search reads at most 1999 entries in each of
at most 61 rounds.

```python
from typing import Callable


def kth_smallest_on_demand(rows: int, cols: int, entry: Callable[[int, int], int], k: int) -> int:
    """entry(r, c) returns the entry in row r and column c of a rows x cols integer matrix whose rows and
    columns are non-decreasing; 1 <= rows, cols <= 10**5, entries in [-10**18, 10**18].
    Returns the k-th smallest entry as in Part 1, and raises ValueError unless 1 <= k <= rows * cols.
    Calls entry O((rows + cols) * log V) times, V = entry(rows - 1, cols - 1) - entry(0, 0) + 1,
    and keeps O(1) entries at a time."""
    if not 1 <= k <= rows * cols:
        raise ValueError(f"k = {k} is not in 1..{rows * cols}")
    # count(x), the number of entries <= x, never decreases as x grows, and the answer is the smallest x
    # with count(x) >= k: such an x has count(x - 1) < k <= count(x), so it is an entry and it is the k-th
    # in column c the entries <= x form a top part, and the part can only get shorter as c grows,
    # so a walk from the bottom-left corner that moves up or right counts them in rows + cols - 1 reads

    def count_at_most(x: int) -> int:
        """Returns the number of matrix entries <= x via a staircase walk from the bottom-left corner."""
        n_at_most, r, c = 0, rows - 1, 0
        while r >= 0 and c < cols:
            if entry(r, c) <= x:
                n_at_most += r + 1  # entry(0, c), ..., entry(r, c) are all <= x
                c += 1
            else:
                r -= 1
        return n_at_most

    lo, hi = entry(0, 0), entry(rows - 1, cols - 1)  # the answer lies in [lo, hi]
    while lo < hi:
        mid = (lo + hi) // 2  # warning: floor division, so mid < hi for negative values too
        if count_at_most(mid) >= k:
            hi = mid
        else:
            lo = mid + 1
    return lo
```

### Follow-ups

- The k-th smallest sum `a[i] + b[j]` of two sorted arrays: `entry(i, j) = a[i] + b[j]` is a sorted matrix that
  is never built, so Part 2 applies as it is.
- A matrix stored row by row on disk: walk from the top-right corner instead, moving left while the entry exceeds
  `x` and adding `c + 1` before each step down, so every round reads the file once from front to back.
- Floating-point entries: search over the 64-bit patterns of the floats, which sort like the floats once the
  negative ones are flipped, so at most 64 rounds.
- Without the `log V` factor: the selection algorithm of Frederickson and Johnson needs `O(m log(2n/m))` time for
  `m <= n`, only comparisons, and no bound on the values.

<details>
<summary>Checks (runnable)</summary>

```python
import random


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


def sorted_matrix(rng, rows, cols, step, low):
    """Rows and columns non-decreasing: each entry is the larger of its upper and left neighbours plus a step."""
    m = [[0] * cols for _ in range(rows)]
    for r in range(rows):
        for c in range(cols):
            m[r][c] = max(m[r - 1][c] if r else low, m[r][c - 1] if c else low) + rng.randint(0, step)
    return m


class Counted:
    """entry(r, c) of a rows x cols matrix, counting the calls and refusing positions outside the matrix."""

    def __init__(self, fn, rows, cols):
        self.fn, self.rows, self.cols, self.n_calls = fn, rows, cols, 0

    def __call__(self, r, c):
        assert 0 <= r < self.rows and 0 <= c < self.cols, (r, c)
        self.n_calls += 1
        return self.fn(r, c)


# --- Part 1: the example of the statement and edge cases ---
M = [[-3, 0, 0, 7],
     [-1, 0, 4, 9],
     [2, 5, 5, 12]]
assert [kth_smallest(M, k) for k in range(1, 13)] == [-3, -1, 0, 0, 0, 2, 4, 5, 5, 7, 9, 12]
expect(ValueError, kth_smallest, M, 0)
expect(ValueError, kth_smallest, M, 13)
assert kth_smallest([[5]], 1) == 5 and kth_smallest([[1, 1, 1]], 3) == 1
assert kth_smallest([[1], [2], [3]], 2) == 2

# --- Part 2: the example of the statement ---
table = Counted(lambda r, c: (r + 1) * (c + 1), 3, 4)  # the 3 x 4 multiplication table
assert kth_smallest_on_demand(3, 4, table, 7) == 4 and kth_smallest_on_demand(3, 4, table, 8) == 6
assert [kth_smallest_on_demand(3, 4, table, k) for k in range(1, 13)] == [1, 2, 2, 3, 3, 4, 4, 6, 6, 8, 9, 12]
expect(ValueError, kth_smallest_on_demand, 3, 4, table, 13)
expect(ValueError, kth_smallest_on_demand, 3, 4, table, 0)
assert kth_smallest_on_demand(1, 1, lambda r, c: -7, 1) == -7

# --- both parts against sorting all entries, on random matrices with repeats and negative values ---
rng = random.Random(3)
for _ in range(1500):
    rows, cols = rng.randint(1, 7), rng.randint(1, 7)
    m = sorted_matrix(rng, rows, cols, rng.choice([0, 1, 2, 5]), rng.randint(-20, 5))
    flat = sorted(v for row in m for v in row)
    for k in sorted({1, rows * cols, rng.randint(1, rows * cols)}):
        assert kth_smallest(m, k) == flat[k - 1]
        entry = Counted(lambda r, c: m[r][c], rows, cols)
        assert kth_smallest_on_demand(rows, cols, entry, k) == flat[k - 1]
        spread = m[-1][-1] - m[0][0] + 1
        assert entry.n_calls <= (rows + cols) * spread.bit_length() + 2, (entry.n_calls, rows, cols, spread)

# --- Part 2 at scale: a 4000 x 4000 multiplication table, checked against a count written per row ---
n = 4000
table = Counted(lambda r, c: (r + 1) * (c + 1), n, n)
k = 5_000_000
ans = kth_smallest_on_demand(n, n, table, k)


def at_most(x):  # row r holds the entries (r + 1) * (c + 1) <= x, that is c + 1 <= x // (r + 1)
    return sum(min(n, x // (r + 1)) for r in range(n))


assert at_most(ans - 1) < k <= at_most(ans), ans
assert table.n_calls <= 2 * n * (n * n).bit_length() + 2
print("4000 x 4000 table, k =", k, "->", ans, "with", table.n_calls, "calls of entry")

# --- values near the ends of the range, and midpoints that must round down for negative values ---
big = 10**18
assert kth_smallest_on_demand(2, 2, lambda r, c: [[-big, -big], [-big + 1, big]][r][c], 3) == -big + 1
assert kth_smallest_on_demand(2, 1, lambda r, c: [-big, big][r], 2) == big
assert kth_smallest_on_demand(1, 2, lambda r, c: [-3, -2][c], 1) == -3
print("all checks passed")
```

</details>

</details>
