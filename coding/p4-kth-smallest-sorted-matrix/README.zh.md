# 有序矩阵中第 k 小的元素

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | heap, binary-search, matrix | 2 个部分 | 电话面 |
<!-- meta:end -->

## 题目

*有序矩阵*（sorted matrix）有 `m` 行 `n` 列整数，每一行和每一列都是非递减的：只要两个元素都存在，就有 `matrix[r][c] <= matrix[r][c + 1]` 和 `matrix[r][c] <= matrix[r + 1][c]`，所以同一个值可以在一行或一列中重复出现。对 `1 <= k <= m · n`，把全部 `m · n` 个元素排成非递减的列表，下标 `k - 1` 处的值就是*第 k 小*（k-th smallest）的元素；相等的元素各占一个下标。`k` 取其他值时，两个 Part 都抛出 `ValueError`。

<details>
<summary>English Original</summary>

A *sorted matrix* has `m` rows and `n` columns of integers, and both its rows and its columns are non-decreasing:
`matrix[r][c] <= matrix[r][c + 1]` and `matrix[r][c] <= matrix[r + 1][c]` wherever both entries exist, so a value
may repeat along a row or a column. For `1 <= k <= m · n`, the *k-th smallest* entry is the value at index `k - 1`
of the sorted list of all `m · n` entries, in which equal entries occupy separate indices. Both parts raise
`ValueError` for any other `k`.

</details>

### Part 1 —— 归并各行

矩阵以 `m` 行的列表给出，`1 <= m, n <= 1000`。返回它第 k 小的元素，时间要求是 `O(min(m, k) + k log min(m, k))`，除矩阵本身外内存要求是 `O(min(m, k))`。`k = 1` 对应最小的元素；`k` 不满足 `1 <= k <= m * n` 时抛出 `ValueError`。

```py
def kth_smallest(matrix: list[list[int]], k: int) -> int:
    """matrix has m rows and n columns, 1 <= m, n <= 1000, integer entries, every row and every column
    non-decreasing. Returns the k-th smallest entry; k = 1 is the minimum, and equal entries take separate
    positions. Raises ValueError unless 1 <= k <= m * n."""
```

例如：

```text
matrix = [[-3, 0, 0,  7],
          [-1, 0, 4,  9],
          [ 2, 5, 5, 12]]           # 排好序：-3 -1 0 0 0 2 4 5 5 7 9 12
kth_smallest(matrix, 1)             # -3
kth_smallest(matrix, 4)             # 0：排好序后第 3、4、5 个元素都是 0
kth_smallest(matrix, 6)             # 2
kth_smallest(matrix, 12)            # 12
kth_smallest(matrix, 13)            # 抛出 ValueError：矩阵只有 12 个元素
```

<details>
<summary>English Original</summary>

The matrix is given as a list of `m` rows, with `1 <= m, n <= 1000`. Return its k-th smallest entry in
`O(min(m, k) + k log min(m, k))` time, with `O(min(m, k))` memory besides the matrix.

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

</details>

### Part 2 —— 存不下的矩阵

现在矩阵有 `rows` 行 `cols` 列，`1 <= rows, cols <= 10**5`，最多有 `10**10` 个元素，因此不再存储。函数 `entry(r, c)` 返回第 `r` 行第 `c` 列的元素。元素是 `[-10**18, 10**18]` 中的整数，行和列仍然都是非递减的。要求如下：

- 返回第 k 小的元素，`k` 的含义与 Part 1 相同；`k` 不满足 `1 <= k <= rows * cols` 时抛出 `ValueError`。
- 调用 `entry` 的次数是 `O((rows + cols) log V)`，其中 `V = entry(rows - 1, cols - 1) - entry(0, 0) + 1` 是从最小元素到最大元素的整数个数。
- 任何时刻只保存 `O(1)` 个元素。

```py
from typing import Callable


def kth_smallest_on_demand(rows: int, cols: int, entry: Callable[[int, int], int], k: int) -> int:
    """entry(r, c) returns the entry in row r and column c of a rows x cols integer matrix whose rows and
    columns are non-decreasing; 1 <= rows, cols <= 10**5, entries in [-10**18, 10**18].
    Returns the k-th smallest entry as in Part 1, and raises ValueError unless 1 <= k <= rows * cols.
    Calls entry O((rows + cols) * log V) times, V = entry(rows - 1, cols - 1) - entry(0, 0) + 1,
    and keeps O(1) entries at a time."""
```

例如，三行四列的乘法表：

```text
entry = lambda r, c: (r + 1) * (c + 1)      #  1  2  3  4
                                            #  2  4  6  8
                                            #  3  6  9 12
kth_smallest_on_demand(3, 4, entry, 7)      # 4：排好序是 1 2 2 3 3 4 4 6 6 8 9 12
kth_smallest_on_demand(3, 4, entry, 8)      # 6
kth_smallest_on_demand(3, 4, entry, 13)     # 抛出 ValueError：乘法表只有 12 个元素
```

<details>
<summary>English Original</summary>

Now the matrix has `1 <= rows, cols <= 10**5` rows and columns, up to `10**10` entries, and it is not stored: a
function `entry(r, c)` returns the entry in row `r` and column `c`. The entries are integers in
`[-10**18, 10**18]`, and rows and columns are non-decreasing as before. Return the k-th smallest entry with
`O((rows + cols) log V)` calls of `entry`, where `V = entry(rows - 1, cols - 1) - entry(0, 0) + 1` is the number of
integers from the smallest entry to the largest, while keeping only `O(1)` entries at a time.

Example: the multiplication table with three rows and four columns.

```text
entry = lambda r, c: (r + 1) * (c + 1)      #  1  2  3  4
                                            #  2  4  6  8
                                            #  3  6  9 12
kth_smallest_on_demand(3, 4, entry, 7)      # 4: in order 1 2 2 3 3 4 4 6 6 8 9 12
kth_smallest_on_demand(3, 4, entry, 8)      # 6
kth_smallest_on_demand(3, 4, entry, 13)     # ValueError: the table has 12 entries
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事：`k` 是否从最小的元素开始数，相等的元素是否各占一个位置；元素是否都是整数。元素是整数时，按值搜索能正好停在某个元素上。

<details>
<summary>English Original</summary>

Points to confirm with the interviewer: that `k` counts from the smallest entry and that equal entries take
separate places; and that the entries are integers, which lets a search over values stop exactly at an entry.

</details>

### Part 1

**思路。** 每一行都有序，所以还没取走的元素中最小的那个，一定是某一行中第一个还没取走的元素。这正是*多路归并*（k-way merge）的合并步骤：*最小堆*（min-heap）`heads` 以 `(entry, r, c)` 的形式存放每一行的下一个元素，每次弹出剩下元素中最小的那个；如果同一行还有下一个元素，就把它放入堆中。弹出 `k - 1` 次之后，堆顶就是第 k 小的元素。`k = 4` 时的例子：

```text
heapify    堆：(-3, 0, 0) (-1, 1, 0) (2, 2, 0)
弹出 -3    放入 (0, 0, 1)    堆：(-1, 1, 0) (0, 0, 1) (2, 2, 0)
弹出 -1    放入 (0, 1, 1)    堆：(0, 0, 1) (0, 1, 1) (2, 2, 0)
弹出 0     放入 (0, 0, 2)    堆：(0, 0, 2) (0, 1, 1) (2, 2, 0)   →  堆顶元素 0 就是第 4 小的
```

**只有前 `min(m, k)` 行有用。** 设 `v` 是矩阵中第 k 小的元素；前 `min(m, k)` 行的第 k 小元素也是 `v`。`m <= k` 时这些行就是整个矩阵。否则：

- 它们的第 k 小元素至少是 `v`，因为去掉一些元素只会让第 k 小的值变大或不变。
- 它们中有 `k` 个元素不大于 `v`，所以它们的第 k 小元素至多是 `v`。要么矩阵中最小的 `k` 个元素全在这些行里；要么其中某个元素 `matrix[r][c] <= v` 满足 `r >= k`，在这些行的下面，这时 `matrix[0][0], ..., matrix[k-1][0]` 这 `k` 个元素都不大于 `matrix[r][0] <= matrix[r][c]`，因为列和行都是非递减的。

**代价。** 所以堆一开始有 `min(m, k)` 个元素，`heapify` 用 `O(min(m, k))` 时间建好；之后每次弹出最多跟着一次放入，所以堆不会变大。`k - 1` 次弹出和放入每次花 `O(log min(m, k))`，总时间是 `O(min(m, k) + k log min(m, k))`，内存是 `O(min(m, k))`。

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

<details>
<summary>English Original</summary>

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

</details>

### Part 2

`k` 最大可达 `10**10`，归并已经不可行，所以改为按值搜索。

**搜索。** 设 `count(x)`（代码里的 `count_at_most`）是不大于 `x` 的元素个数。`x` 增大时它不会减小，而答案就是满足 `count(x) >= k` 的最小整数 `x`：对这个 `x`，`count(x - 1) < k <= count(x)`，所以有元素等于 `x`，比它小的元素少于 `k` 个，不大于它的元素至少有 `k` 个。答案在最小元素 `entry(0, 0)` 和最大元素 `entry(rows - 1, cols - 1)` 之间，所以在这 `V` 个整数上做*二分查找*（binary search），最多调用 `ceil(log2 V)` 次 `count`；元素在 `[-10**18, 10**18]` 中时最多 61 次。

**循环。** `lo` 和 `hi` 的初值是 `entry(0, 0)` 和 `entry(rows - 1, cols - 1)`，答案始终在 `[lo, hi]` 里：如果 `count_at_most(mid) >= k`，答案不大于 `mid`，令 `hi = mid`；否则答案大于 `mid`，令 `lo = mid + 1`。`mid = (lo + hi) // 2` 向下取整，负数也一样，所以 `mid < hi`，每一轮区间都会缩小，直到 `lo == hi`。

**计数。** 第 `c` 列中不大于 `x` 的元素是最上面的 `t(c)` 个。每一行都是非递减的，所以 `t(c)` 随 `c` 增大不会变大。*阶梯式遍历*（staircase walk）沿着这条分界线走：从左下角出发；如果 `entry(r, c) <= x`，这一列从第 0 行到第 `r` 行都算数，所以加上 `r + 1`，向右走；否则第 `r` 行从第 `c` 列起不会再有符合条件的元素，向上走。每一步都向上或向右，所以一次计数最多读取 `rows + cols - 1` 个元素，只保存两个下标。

`k = 7` 时的例子，以及 `count_at_most(4)` 的走法：

```text
lo  hi  mid  count_at_most(mid)
 1  12    6  9 >= 7，所以 hi = 6
 1   6    3  5 <  7，所以 lo = 4
 4   6    5  7 >= 7，所以 hi = 5
 4   5    4  7 >= 7，所以 hi = 4
 4   4       lo == hi：答案是 4

count_at_most(4)：(2, 0) 是 3 <= 4：加 3，向右    (2, 1) 是 6 > 4：向上
                  (1, 1) 是 4 <= 4：加 2，向右    (1, 2) 是 6 > 4：向上
                  (0, 2) 是 3 <= 4：加 1，向右    (0, 3) 是 4 <= 4：加 1，向右    →  7
```

**堆还是搜索。** 堆的时间是 `O(min(m, k) + k log min(m, k))`，大约读取 `k` 个元素，所以 `k` 小时占优，而且它只需要比较。搜索的时间是 `O((m + n) log V)`，与 `k` 无关；它只保存 `O(1)` 个元素，也从不需要把矩阵放进内存，但要求元素是整数。求 `1000 × 1000` 矩阵的中位数时，堆要弹出五十万个元素，而搜索最多 61 轮，每轮最多读 1999 个元素。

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

<details>
<summary>English Original</summary>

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

</details>

### 追问

- 两个有序数组的和 `a[i] + b[j]` 中第 k 小的值：`entry(i, j) = a[i] + b[j]` 是一个不需要建出来的有序矩阵，所以可以直接使用 Part 2。
- 矩阵按行存放在磁盘上：改为从右上角出发，元素大于 `x` 时向左走，每次向下走之前加上 `c + 1`。这样每一轮都从头到尾把文件读一遍。
- 浮点数元素：在浮点数的 64 位二进制表示上搜索。把负数的表示翻转之后，这些表示的顺序与浮点数本身一致，所以最多 64 轮。
- 去掉 `log V` 因子：Frederickson 和 Johnson 的选择算法在 `m <= n` 时只需 `O(m log(2n/m))` 时间，只用比较，对值的范围也没有要求。

<details>
<summary>English Original</summary>

- The k-th smallest sum `a[i] + b[j]` of two sorted arrays: `entry(i, j) = a[i] + b[j]` is a sorted matrix that
  is never built, so Part 2 applies as it is.
- A matrix stored row by row on disk: walk from the top-right corner instead, moving left while the entry exceeds
  `x` and adding `c + 1` before each step down, so every round reads the file once from front to back.
- Floating-point entries: search over the 64-bit patterns of the floats, which sort like the floats once the
  negative ones are flipped, so at most 64 rounds.
- Without the `log V` factor: the selection algorithm of Frederickson and Johnson needs `O(m log(2n/m))` time for
  `m <= n`, only comparisons, and no bound on the values.

</details>

<details>
<summary>验证代码（可运行）</summary>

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
