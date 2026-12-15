# 最多跳过 K 行的网格最优路径

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 困难 | SWE | dp, grid, counting | 4 个部分 |
<!-- meta:end -->

## 题目

`board` 是 $N$ 行 $M$ 列的整数网格（允许负数），行下标 `i` 和列下标 `j` 均从 0 开始。给定起始列 `p`，一条*路径*（path）从 `(0, p)` 出发，在格子 `(i, j)` 上每步可在以下两种移动中任选其一：

- *普通移动*（step）：走到 `(i+1, j-1)`、`(i+1, j)` 或 `(i+1, j+1)`，目标列号必须落在 `[0, M)` 内。
- *特殊移动*（special move）：跳到 `(i+2, j)`；整条路径最多使用 `K` 次特殊移动。

任何落点超出网格范围的移动均不合法。特别地，特殊移动永远不能从第 `N - 2` 行出发，因为此时 `i + 2` 等于 `N`，已越过最后一行。路径在首次到达第 `N - 1` 行时停止；当 `N = 1` 时，起点本身就在最后一行，路径不执行任何移动。

按访问顺序将路径经过的格子值记为 $v_0, v_1, \dots, v_L$，其中 $`v_0 = board[0][p]`$，$`v_L`$ 为第 `N - 1` 行上的格子值。路径的*基础分数*（base score）定义为 $\sum_{t=0}^{L} v_t$。

数据范围：$`N`$ 和 $M$ 均不超过 $200$，$`K`$ 满足 $0 \le K \le N$，`board` 中每个整数的绝对值不超过 $10^9$。请依次完成下面四个部分。

<details>
<summary>English Original</summary>

`board` is a grid of $N$ rows and $M$ columns holding integers (negative values allowed), indexed by row
`i` and column `j`, both starting at 0. A *path* starts at `(0, p)` for a given starting column `p`, and
from `(i, j)` it either takes a *step* to `(i+1, j-1)`, `(i+1, j)`, or `(i+1, j+1)` — whichever of these
has a column inside `[0, M)` — or, using one of a budget of at most `K` uses over the whole path, takes
the *special move* to `(i+2, j)`. Any move whose destination falls outside the grid is illegal — in
particular, the special move can never be taken from row `N - 2`, since that would put `i + 2` at `N`,
past the last row. The path stops
the first time it reaches row `N - 1`. When `N = 1` that is the starting cell itself, and the path takes
no move at all. Write $v_0, v_1, \dots, v_L$ for the values of the cells visited, in the order they are
visited ($v_0 = board[0][p]$, $v_L$ is the value at row `N - 1`). The *base score* of a path is
$\sum_{t=0}^{L} v_t$.

$N$ and $M$ are each at most $200$, $K$ satisfies $0 \le K \le N$, and every cell of `board` holds an
integer with absolute value at most $10^9$.

Implement the following four parts.

</details>

### Part 1 —— 最大分数

返回从 `(0, p)` 到第 `N - 1` 行的所有路径中基础分数的最大值。输入保证 $N$ 和 $M$ 都至少为 1，并且 `0 <= p < M`。

```py
def max_score(board: list[list[int]], p: int, K: int) -> int:
    """1 <= N, M <= 200, |board[i][j]| <= 10**9, 0 <= p < M, 0 <= K <= N. Returns the largest base score."""
```

示例：设

```text
board = [[-3,  1,  4],
         [-1,  4,  4],
         [-3, -2, -3],
         [ 1,  0, -1],
         [ 5,  5,  3]]
```

取 `p = 0`、`K = 1`，则 `max_score(board, 0, 1) == 6`。例如路径 `(0,0) -> (1,1) -> (3,1) -> (4,0)`（格子值依次为 `-3, 4, 0, 5`）就取得了该最大值，它使用了一次特殊移动，从第 1 行跳到第 3 行。

<details>
<summary>English Original</summary>

Return the largest base score over all paths from `(0, p)` to row `N - 1`.

Example: with

```text
board = [[-3,  1,  4],
         [-1,  4,  4],
         [-3, -2, -3],
         [ 1,  0, -1],
         [ 5,  5,  3]]
```

`p = 0`, `K = 1`: `max_score(board, 0, 1) == 6`, attained e.g. by
`(0,0) -> (1,1) -> (3,1) -> (4,0)` (values `-3, 4, 0, 5`), which uses the special move once, from row 1
to row 3.

</details>

### Part 2 —— 还原一条路径

返回一条取得最大基础分数的路径，表示为依次经过的格子列表 `[(0, p), ..., (N - 1, ·)]`。若有多条路径并列取得最大值，则按标准字典序（lexicographic order）比较它们的格子列表——先将第一个格子按 `(row, column)` 元组比较，再比较第二个，依此类推——返回字典序最小的那一条。输入约束与 `max_score` 相同。

```py
def optimal_path(board: list[list[int]], p: int, K: int) -> list[tuple[int, int]]:
    """Same input as max_score. Returns the lexicographically smallest cell list among the
    paths that attain the maximum base score."""
```

示例：在上面的 `board` 上取 `p = 0`、`K = 1`，有两条路径都取得最大分数 6：`(0,0) -> (1,1) -> (3,1) -> (4,0)` 和 `(0,0) -> (1,1) -> (3,1) -> (4,1)`。两者仅最后一个格子不同，而 `(4,0) < (4,1)`，因此 `optimal_path` 返回前一条。

<details>
<summary>English Original</summary>

Return one path attaining the maximum base score, as the list of cells it visits,
`[(0, p), ..., (N - 1, ·)]`. When several paths attain the maximum, compare their visited-cell lists with
the usual lexicographic order — compare the first cell as a `(row, column)` pair, then the second, and so
on — and return the smallest one.

Example: on the `board` above with `p = 0`, `K = 1`, two paths attain the maximum score 6:
`(0,0) -> (1,1) -> (3,1) -> (4,0)` and `(0,0) -> (1,1) -> (3,1) -> (4,1)`. They agree on every cell except
the last, where `(4,0) < (4,1)`, so `optimal_path` returns the first one.

</details>

### Part 3 —— 统计最优路径的条数

两条路径*不同*，指它们经过的格子列表不同。特别地，一条路径用特殊移动从 `(i,j)` 直接跳到 `(i+2,j)`，另一条路径经由 `(i+1,j)` 从 `(i,j)` 走到 `(i+2,j)`，即使前后其余格子完全相同，二者也是两条不同的路径。

返回取得最大基础分数的不同路径总数，结果对 `10^9 + 7` 取模。输入约束与 `max_score` 相同。

```py
def count_optimal_paths(board: list[list[int]], p: int, K: int) -> int:
    """Same input as max_score. Returns the number of distinct maximum-base-score paths,
    modulo 10**9 + 7."""
```

示例：设

```text
board = [[ 2,  5],
         [ 0, -9],
         [ 3,  1]]
```

取 `p = 0`、`K = 1`，最大基础分数是 `5`，恰好有两条路径取得该值：`(0,0) -> (1,0) -> (2,0)`（格子值 `2, 0, 3`）和 `(0,0) -> (2,0)`（格子值 `2, 3`，使用了特殊移动），因此 `count_optimal_paths(board, 0, 1) == 2`。

再看一个 $4 \times 4$ 的示例，同时检验 Part 1 到 Part 3：

```text
board = [[-5,  4, -3,  5],
         [-5, -5, -1, -3],
         [ 1, -4, -3, -5],
         [-4, -6, -2,  9]]
```

- `p = 2`、`K = 1`：`max_score(board, 2, 1) == 3`，`count_optimal_paths(board, 2, 1) == 2`。两条最优路径在不同行使用了特殊移动：`(0,2) -> (1,3) -> (3,3)`（值 `-3, -3, 9`，从第 1 行跳到第 3 行）和 `(0,2) -> (2,2) -> (3,3)`（值 `-3, -3, 9`，从第 0 行跳到第 2 行）。因为 `(1,3) < (2,2)`，`optimal_path(board, 2, 1)` 返回前一条。
- `p = 2`、`K = 0`：最大基础分数仅为 `2`，仅由 `(0,2) -> (1,2) -> (2,2) -> (3,3)`（值 `-3, -1, -3, 9`）一条路径取得。

<details>
<summary>English Original</summary>

Two paths are *different* if their visited-cell lists differ. In particular, a path that uses the special
move from `(i,j)` to `(i+2,j)` is different from one that steps through `(i+1,j)` on the way from `(i,j)`
to `(i+2,j)`, even though the two agree on every cell before and after that segment. Return the number of
different paths attaining the maximum base score, modulo `10^9 + 7`.

Example: with

```text
board = [[ 2,  5],
         [ 0, -9],
         [ 3,  1]]
```

`p = 0`, `K = 1`: the maximum base score is `5`, attained by exactly two paths —
`(0,0) -> (1,0) -> (2,0)` (values `2, 0, 3`) and `(0,0) -> (2,0)` (values `2, 3`, using the special move) —
so `count_optimal_paths(board, 0, 1) == 2`.

A second example, on a $4 \times 4$ board, for Parts 1 to 3 together:

```text
board = [[-5,  4, -3,  5],
         [-5, -5, -1, -3],
         [ 1, -4, -3, -5],
         [-4, -6, -2,  9]]
```

`p = 2`, `K = 1`: `max_score(board, 2, 1) == 3` and `count_optimal_paths(board, 2, 1) == 2`. Both optimal
paths use the special move, at different rows: `(0,2) -> (1,3) -> (3,3)` (values `-3, -3, 9`, jumping from
row 1 to row 3) and `(0,2) -> (2,2) -> (3,3)` (values `-3, -3, 9`, jumping from row 0 to row 2). Since
`(1,3) < (2,2)`, `optimal_path(board, 2, 1)` returns the first one. With `K = 0` the maximum is only `2`,
attained by `(0,2) -> (1,2) -> (2,2) -> (3,3)` alone (values `-3, -1, -3, 9`).

</details>

### Part 4 —— 奖励分

在基础分数之上追加两条奖励规则，两者均按格子的*访问顺序*（visited order）定义——使用特殊移动时，起点与落点在访问序列中依然相邻，与普通移动完全相同。给定整数 `X` 和 `Y`（均满足 `0 <= X, Y <= 10^9`）：

- 对每个满足 `1 <= t <= L` 的 `t`，如果 $v_{t-1} = v_t$，额外加 `X`。
- 对每个满足 `2 <= t <= L` 的 `t`，如果 $v_{t-2} < v_{t-1} < v_t$，额外加 `Y`。

返回从 `(0, p)` 到第 `N - 1` 行的所有路径中总分（基础分数加两项奖励）的最大值。其余输入约束与 `max_score` 相同。

```py
def max_score_with_bonuses(board: list[list[int]], p: int, K: int, X: int, Y: int) -> int:
    """Same input as max_score, plus bonus amounts 0 <= X, Y <= 10**9. Returns the largest
    base score plus bonuses over all paths."""
```

示例：设

```text
board = [[ 3,  1],
         [-2,  5],
         [ 1,  2],
         [ 6,  6],
         [ 5,  6]]
```

取 `p = 0`、`K = 1`、`X = 3`、`Y = 6`。不计奖励时，最大基础分数为 `22`；计入奖励后，`max_score_with_bonuses(board, 0, 1, 3, 6) == 29`，仅由路径 `(0,0) -> (1,1) -> (3,1) -> (4,1)`（格子值 `3, 5, 6, 6`，从第 1 行跳到第 3 行）取得：最后两个值相等（`+X`），且前三个值 `3 < 5 < 6` 严格递增（`+Y`），尽管第二个与第三个值之间相隔两行。

<details>
<summary>English Original</summary>

Two bonus rules apply on top of the base score, both stated in terms of the order cells are *visited* —
a special move still makes its two endpoints visited consecutively, exactly like a step. Given integers
`X` and `Y`, each between `0` and `10^9`:

- For every `t` with `1 <= t <= L` such that $v_{t-1} = v_t$, add `X`.
- For every `t` with `2 <= t <= L` such that $v_{t-2} < v_{t-1} < v_t$, add `Y`.

Return the largest score (base score plus both bonuses) over all paths from `(0, p)` to row `N - 1`.

Example: with

```text
board = [[ 3,  1],
         [-2,  5],
         [ 1,  2],
         [ 6,  6],
         [ 5,  6]]
```

`p = 0`, `K = 1`, `X = 3`, `Y = 6`: without bonuses the maximum score is `22`. With bonuses,
`max_score_with_bonuses(board, 0, 1, 3, 6) == 29`, attained only by
`(0,0) -> (1,1) -> (3,1) -> (4,1)` (values `3, 5, 6, 6`, using the special move from row 1 to row 3): the
last two values are equal (`+X`), and the first three, `3 < 5 < 6`, are strictly increasing even though
the special move puts two rows between the second and third (`+Y`).

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

先完整实现并验证 Part 1，再着手后续部分。后几问只是在同一个状态转移方程上增加辅助表或扩展一维状态；把所有部分混在一起调试，比先把基础分数调通要困难得多。

<details>
<summary>English Original</summary>

Implement Part 1 first and get it fully checked before touching anything else — the later parts only add
a table or a dimension to the same recurrence, and debugging all of them at once is much harder than
debugging the score first.

</details>

### Part 1

**思路**：路径接下来能往哪走，只取决于它现在在哪、还能用几次特殊移动，与它怎么走到这里无关。所以我们对每个这样的状态算出最好的后续走法，从最后一行往上算。

**状态表**：设 $`dp[i][j][k]`$ 表示从 $`(i, j)`$ 出发、到达第 $`N - 1`$ 行结束、最多还能使用 $`k`$ 次特殊移动的路径的最大基础分数。到了最后一行就没有事可做了：对所有 $`j, k`$，$`dp[N-1][j][k] = board[N-1][j]`$。否则，路径的第一步走到某个后继状态，剩下的部分是从那个状态出发的路径，分数最多是那个状态的 $`dp`$ 值；所以最优路径选最好的后继状态：

$`\displaystyle dp[i][j][k] = board[i][j] + \max\Bigl(\{\, dp[i{+}1][j{+}\delta][k] : \delta \in \{-1,0,1\},\ 0 \le j{+}\delta < M \,\} \ \cup\ \{\, dp[i{+}2][j][k{-}1] : k \ge 1,\ i{+}2 \le N{-}1 \,\}\Bigr).`$

**后继状态**：按 `_next_states` 列出的顺序，先是列号仍在网格内的普通移动，然后在 $`k \ge 1`$ 时是到 $`(i+2, j)`$ 的特殊移动，剩余的特殊移动次数减一。特殊移动要求 $`i + 2 \le N - 1`$，所以从第 $`N - 2`$ 行永远不能走特殊移动。正下方的一步 $`(i+1, j)`$ 总是合法的，所以取最大值时候选集合永远不会为空。

**计算顺序与代价**：表的第 $`i`$ 行只读第 $`i + 1`$ 行和第 $`i + 2`$ 行，所以 `_best_scores` 从最后一行往上填。答案是 $`dp[0][p][K]`$。共有 $`N \cdot M \cdot (K+1)`$ 个状态，每个状态最多四个后继，所以时间和空间都是 $`O(N M K)`$。例子的表，从最后一行往上：

```text
i     board[i][j]    dp[i][j][0]    dp[i][j][1]
4     5   5   3      5   5   3      5   5   3
3     1   0  -1      6   5   4      6   5   4
2    -3  -2  -3      3   4   2      3   4   2
1    -1   4   4      3   8   8      5   9   8
0    -3   1   4      5   9  12      6  10  13
```

$`p = 0`$、$`K = 1`$ 时，答案是 $`dp[0][0][1] = 6`$。

```python
directions = [(1, -1), (1, 0), (1, 1)]  # the three steps, by increasing column


def _next_states(r: int, c: int, k: int, rows: int, cols: int) -> list[tuple[int, int, int]]:
    """The states (row, column, special moves left) one move away from (r, c, k), in ascending (row, column) order."""
    moves = [(r+dr, c+dc, k) for dr, dc in directions if 0 <= c+dc < cols]
    # warning: r+2 <= rows-1 excludes r == rows-2, where r+2 == rows is outside the grid
    if k > 0 and r+2 <= rows-1:
        moves.append((r+2, c, k-1))  # the special move always has the larger row, so it goes last
    return moves


def _best_scores(board: list[list[int]], K: int) -> list[list[list[int]]]:
    """dp[r][c][k]: max base score of a path from (r, c) to row N - 1, using at
    most k more special moves."""
    # we fill the table from the last row up:
    # dp[N-1][c][k] = board[N-1][c], nothing left to do
    # dp[r][c][k] = board[r][c] + max(dp of the next states), the first move fixes the rest
    rows, cols = len(board), len(board[0])
    dp = [[[0] * (K + 1) for _ in range(cols)] for _ in range(rows)]
    for c in range(cols):
        for k in range(K + 1):
            dp[rows-1][c][k] = board[rows-1][c]
    for r in range(rows - 2, -1, -1):
        for c in range(cols):
            for k in range(K + 1):
                # warning: dc = 0 is always in range, so max() never sees an empty list
                dp[r][c][k] = board[r][c] + max(dp[nr][nc][nk] for nr, nc, nk in _next_states(r, c, k, rows, cols))
    return dp


def max_score(board: list[list[int]], p: int, K: int) -> int:
    """1 <= N, M <= 200, |board[i][j]| <= 10**9, 0 <= p < M, 0 <= K <= N. Returns the largest base score."""
    return _best_scores(board, K)[0][p][K]
```

<details>
<summary>English Original</summary>

**The idea.** Where a path can go next depends only on where it is and how many special moves it may still use,
not on how it got there. So we compute the best continuation from every such state, from the last row up.

**The table.** Let $dp[i][j][k]$ be the largest base score of a path that starts at $(i, j)$ and ends at row
$N - 1$, using at most $k$ further special moves. At the last row there is nothing left to do:
$dp[N-1][j][k] = board[N-1][j]$ for every $j, k$. Otherwise the path's first move goes to a next state, and the rest
of the path is a path from that state, worth at most its $dp$ value; so the best path takes the best next state:

$$dp[i][j][k] = board[i][j] + \max\Bigl(\\{\\, dp[i{+}1][j{+}\delta][k] : \delta \in \\{-1,0,1\\},\ 0 \le j{+}\delta \< M \\,\\} \ \cup\ \\{\\, dp[i{+}2][j][k{-}1] : k \ge 1,\ i{+}2 \le N{-}1 \\,\\}\Bigr).$$

**The next states**, as `_next_states` lists them: the steps whose column stays inside the grid, then, if $k \ge 1$,
the special move to $(i+2, j)$ with one special move fewer. The special move needs $i + 2 \le N - 1$, so it is never
taken from row $N - 2$. The straight step to $(i+1, j)$ is always legal, so the maximum is never over an empty set.

**Order and cost.** Row $i$ of the table reads only rows $i + 1$ and $i + 2$, so `_best_scores` fills the rows from
the bottom up. The answer is $dp[0][p][K]$. There are $N \cdot M \cdot (K+1)$ states, each with at most four next
states, so this is $O(N M K)$ time and space. The table for the example, from the last row up:

```text
i     board[i][j]    dp[i][j][0]    dp[i][j][1]
4     5   5   3      5   5   3      5   5   3
3     1   0  -1      6   5   4      6   5   4
2    -3  -2  -3      3   4   2      3   4   2
1    -1   4   4      3   8   8      5   9   8
0    -3   1   4      5   9  12      6  10  13
```

With $p = 0$ and $K = 1$, the answer is $dp[0][0][1] = 6$.

</details>

### Part 2

**思路**：Part 1 的表告诉我们，在每个状态上，哪些后继状态仍然能达到最优分数。从 `(0, p, K)` 出发正向走，每一步都选这样的后继中最小的格子，走出来的就是字典序最小的最优路径。

**正向走**：在状态 `(i, j, k)` 上，直到第 $`N - 1`$ 行：

1. 按 `(row, column)` 升序列出后继状态，也就是 `_next_states` 返回的顺序：先是三个普通移动（按列号递增），然后是特殊移动，它的行号总是更大。
2. 选第一个保持最优分数的后继，即满足 `board[i][j] + dp[next] == dp[i][j][k]` 的那个。这样的后继一定存在，因为 `dp[i][j][k]` 本来就是在这些候选上取的最大值。

正向走最多走 $`N - 1`$ 步，每步最多四个候选，所以代价主要在建表上。在例子上，这一走先用了特殊移动，最后又打破了一次平局：

```text
状态       dp  按顺序的候选，及 board[i][j] + dp[next]                 选中
(0, 0, 1)  6   (1, 0, 1): 2  (1, 1, 1): 6  (2, 0, 0): 0                (1, 1, 1)
(1, 1, 1)  9   (2, 0, 1): 7  (2, 1, 1): 8  (2, 2, 1): 6  (3, 1, 0): 9  (3, 1, 0)，特殊移动
(3, 1, 0)  5   (4, 0, 0): 5  (4, 1, 0): 5  (4, 2, 0): 3                (4, 0, 0)，两个中的第一个
```

**为什么贪心路径最小**：任取另一条最优路径，看两条路径第一次不同的位置；两条路径都不可能是对方的真前缀，因为每条路径都在第一次到达第 $`N - 1`$ 行时结束。公共前缀确定了当前格子和已经用掉的特殊移动次数（只有特殊移动会跳过一行），所以两条路径在那里处于同一个状态。最优路径的剩余部分从这个状态出发也是最优的，所以另一条路径的下一个格子同样满足条件；而贪心规则选的是满足条件的格子中最小的那个，所以贪心路径是两者中较小的。

```python
def optimal_path(board: list[list[int]], p: int, K: int) -> list[tuple[int, int]]:
    """Same input as max_score. Returns the lexicographically smallest cell list among the
    paths that attain the maximum base score."""
    # we walk forward from (0, p, K) and take the smallest next state that keeps the score optimal
    dp = _best_scores(board, K)
    rows, cols = len(board), len(board[0])
    r, c, k = 0, p, K
    path = [(0, p)]
    while r != rows - 1:
        # warning: the moves are in ascending (row, column) order, so the first
        # one that keeps the score optimal is the lexicographically smallest choice
        for nr, nc, nk in _next_states(r, c, k, rows, cols):
            if board[r][c] + dp[nr][nc][nk] == dp[r][c][k]:
                r, c, k = nr, nc, nk
                break
        path.append((r, c))
    return path
```

<details>
<summary>English Original</summary>

**The idea.** Part 1's table tells, at every state, which next states still lead to the best score. Walking forward
from `(0, p, K)` and always taking the smallest such next cell builds the smallest optimal path.

**The walk.** At a state `(i, j, k)`, until row $N - 1$:

1. List the next states in ascending `(row, column)` order, as `_next_states` returns them: the three steps by
   increasing column, then the special move, which always has the larger row.
2. Take the first one that keeps the score optimal, i.e. with `board[i][j] + dp[next] == dp[i][j][k]`. Some next
   state always qualifies, since `dp[i][j][k]` was itself defined as a maximum over exactly these candidates.

The walk makes at most $N - 1$ moves with at most four candidates each, so building the table dominates the cost. On
the example, the walk takes the special move and then breaks a tie:

```text
state      dp  candidates in order, with board[i][j] + dp[next]        taken
(0, 0, 1)  6   (1, 0, 1): 2  (1, 1, 1): 6  (2, 0, 0): 0                (1, 1, 1)
(1, 1, 1)  9   (2, 0, 1): 7  (2, 1, 1): 8  (2, 2, 1): 6  (3, 1, 0): 9  (3, 1, 0), the special move
(3, 1, 0)  5   (4, 0, 0): 5  (4, 1, 0): 5  (4, 2, 0): 3                (4, 0, 0), the first of two
```

**Why the greedy path is the smallest.** Take any other optimal path and the first position where the two differ;
neither can be a proper prefix of the other, since every path stops the first time it reaches row $N - 1$. The
shared prefix fixes the current cell and how many special moves have been used (a special move is the only move
that skips a row), so both paths are at the same state there. The rest of an optimal path is optimal from that
state, so the other path's next cell qualifies too; and the greedy rule took the smallest qualifying cell, so the
greedy path is the smaller of the two.

</details>

### Part 3

**思路**：把 Part 1 的递推再跑一遍，在每个最优分数旁边记下达到它的路径条数。

**计数表**：设 $`cnt[i][j][k]`$ 为从 $`(i, j)`$ 到第 $`N - 1`$ 行、最多再用 $`k`$ 次特殊移动、基础分数等于 $`dp[i][j][k]`$ 的路径条数，对 $`10^9+7`$ 取模。在最后一行，路径就是这个格子本身：$`cnt[N-1][j][k] = 1`$。当 $`i < N - 1`$ 时，在与 Part 1 相同的候选后继状态中，令 $`S`$ 为实际达到 $`dp[i][j][k]`$ 的那些，则 $`cnt[i][j][k] = \sum_{s \in S} cnt[s] \bmod (10^9+7)`$。

**为什么求和不会重复计数**：从 $`(i, j, k)`$ 出发的最优路径，恰好就是“第一步走到 $`S`$ 中的某个状态，再接上从那个状态出发的一条最优路径”。各个候选落在不同的格子上（普通移动落在第 $`i + 1`$ 行的不同列，特殊移动落在第 $`i + 2`$ 行），所以经过不同候选的路径，格子列表一定不同，求和时不会把任何一条算两次。

**一遍扫完所有候选**：代码记录目前见到的最好分数 `ans` 和它的条数 `n_paths`：遇到严格更好的分数就重新计数，遇到相等的分数就累加。在 Part 3 的例子里，从 $`(0, 0)`$ 出发、还有一次特殊移动时，走到 $`(1, 0)`$ 的一步最好能得 3 分，有一条路径；走到 $`(1, 1)`$ 的一步只有 -6 分；走到 $`(2, 0)`$ 的特殊移动得 3 分，有一条路径。打平的两个候选给出 $`cnt[0][0][1] = 2`$。

**绝不对分数取模**：判断候选是否属于 $`S`$ 时，比较的是 Part 1 算出的精确分数（可能为负）。如果先对分数取模再比较，原本严格更小的分数可能显得与最大值相等，甚至更大；所以只有累计的路径条数才对 $`10^9+7`$ 取模，分数从不取模。

```python
MOD = 10 ** 9 + 7


def count_optimal_paths(board: list[list[int]], p: int, K: int) -> int:
    """Same input as max_score. Returns the number of distinct maximum-base-score paths,
    modulo 10**9 + 7."""
    # we run Part 1's recurrence with a parallel table cnt:
    # cnt[N-1][c][k] = 1
    # cnt[r][c][k] = sum of cnt over the next states that attain the max
    rows, cols = len(board), len(board[0])
    dp = [[[0] * (K + 1) for _ in range(cols)] for _ in range(rows)]
    cnt = [[[0] * (K + 1) for _ in range(cols)] for _ in range(rows)]
    for c in range(cols):
        for k in range(K + 1):
            dp[rows-1][c][k] = board[rows-1][c]
            cnt[rows-1][c][k] = 1
    for r in range(rows - 2, -1, -1):
        for c in range(cols):
            for k in range(K + 1):
                ans, n_paths = None, 0
                for nr, nc, nk in _next_states(r, c, k, rows, cols):
                    score = dp[nr][nc][nk]
                    if ans is None or score > ans:  # warning: strict '>', a new best discards the old tie count
                        ans, n_paths = score, cnt[nr][nc][nk]
                    # warning: compare the real (possibly negative) scores, never `% MOD`-reduced ones;
                    # only n_paths is reduced
                    elif score == ans:
                        n_paths = (n_paths + cnt[nr][nc][nk]) % MOD
                dp[r][c][k] = board[r][c] + ans
                cnt[r][c][k] = n_paths
    return cnt[0][p][K]
```

<details>
<summary>English Original</summary>

**The idea.** Run Part 1's recurrence again, and next to every best score keep the number of paths that attain it.

**The count table.** Let $cnt[i][j][k]$ be the number of paths from $(i, j)$ to row $N - 1$, using at most $k$
further special moves, whose base score is $dp[i][j][k]$, modulo $10^9+7$. At the last row the path is the cell
itself: $cnt[N-1][j][k] = 1$. For $i < N - 1$, among the same candidate next states as in Part 1, let $S$ be the
ones that actually attain $dp[i][j][k]$; then $cnt[i][j][k] = \sum_{s \in S} cnt[s] \bmod (10^9+7)$.

**Why the sum counts each path once.** The optimal paths from $(i, j, k)$ are exactly a first move to a state of $S$
followed by an optimal path from that state. The candidates land on different cells (the steps on different columns
of row $i + 1$, the special move on row $i + 2$), so paths through different candidates have different cell lists,
and the sum counts none of them twice.

**One pass over the candidates.** The code keeps the best score `ans` seen so far and its count `n_paths`: a
strictly better score restarts the count, an equal one adds to it. On the example of Part 3, from $(0, 0)$ with one
special move, the step to $(1, 0)$ has best score 3 with one path, the step to $(1, 1)$ only -6, and the special
move to $(2, 0)$ scores 3 with one path; the two that tie give $cnt[0][0][1] = 2$.

**Never reduce the scores.** The membership test for $S$ compares the exact (possibly negative) scores computed
in Part 1. Reducing a score modulo $10^9+7$ before comparing it could make a strictly smaller score look equal to
the best one, or even larger, so only the running counts, never the scores, are ever taken modulo $10^9+7$.

</details>

### Part 4

**思路**：一次移动的递增奖励要往回看两个格子，比 Part 1 的状态知道的多一个格子，所以那些状态算不出它。但它只需要过去的一次比较结果，所以每个状态多记一位就够了。

**一次移动需要什么**：考虑路径的第 $`t`$ 步，即从 $`(i, j)`$ 出发的移动，于是 $`v_{t-1} = board[i][j]`$，$`v_t = w`$ 是落点格子的值。它的相等奖励只取决于这两个值，都能直接从棋盘上读出。它的递增奖励还涉及 $`v_{t-2}`$，即紧挨在 $`(i, j)`$ 之前访问的格子的值，但只通过一次比较 $`v_{t-2} < board[i][j]`$；另一半 $`board[i][j] < w`$ 用到的值都已经在手上。

**多出的一位**：所以状态只需多记一位，不需要记到目前为止的路径，不需要前一个格子的位置，甚至不需要它的值：如果紧挨在 $`(i, j)`$ 之前访问的格子的值小于 $`board[i][j]`$，则 $`u = 1`$，否则 $`u = 0`$；起点之前没有格子，也取 $`u = 0`$。任何两条以相同的 $`k`$ 和 $`u`$ 到达 $`(i, j)`$ 的部分路径，之后能拿到的奖励完全相同，所以把它们合并不会丢失任何东西。

**递推**：设 $`g[i][j][k][u]`$ 为从 $`(i, j)`$ 到第 $`N - 1`$ 行、最多再用 $`k`$ 次特殊移动的路径的最大总分（基础分数加奖励），边界为 $`g[N-1][j][k][u] = board[N-1][j]`$。对走到 Part 1 中候选 $`(i', j', k')`$ 的移动，记 $`w = board[i'][j']`$，$`u' = [board[i][j] < w]`$（方括号里的条件成立取 1，否则取 0）。移动之后，紧挨在 $`(i', j')`$ 之前访问的格子是 $`(i, j)`$，所以 $`u'`$ 就是那个状态的初始位；这次移动在 $`board[i][j] = w`$ 时得到 $`X`$，在 $`u = u' = 1`$ 时得到 $`Y`$：

$`\displaystyle g[i][j][k][u] = board[i][j] + \max_{(i',j',k')} \Bigl( X \cdot [board[i][j] = w] + Y \cdot u \cdot u' + g[i'][j'][k'][u'] \Bigr).`$

例子中唯一的最优路径是 $`(0,0) \to (1,1) \to (3,1) \to (4,1)`$，值依次为 3、5、6、6，从最后一行往上算分：

```text
格子    k  u  最优移动                 这次移动的奖励       g
(4, 1)  0  0  无，已是最后一行                              6
(3, 1)  0  1  走到 (4, 1)，u' = 0      X，因为 6 = 6        6 + 6 + 3 = 15
(1, 1)  1  1  跳到 (3, 1)，u' = 1      Y，因为 3 < 5 < 6    5 + 15 + 6 = 26
(0, 0)  1  0  走到 (1, 1)，u' = 1      无，因为 u = 0       3 + 26 = 29
```

**答案与代价**：答案是 $`g[0][p][K][0]`$。表的大小是 Part 1 的两倍，所以时间和空间仍是 $`O(NMK)`$。在状态里直接记前一个格子的值而不是 $`u`$ 也是正确的，因为值决定了 $`u`$；它只是把行为完全相同的状态拆开了。

```python
def max_score_with_bonuses(board: list[list[int]], p: int, K: int, X: int, Y: int) -> int:
    """Same input as max_score, plus bonus amounts 0 <= X, Y <= 10**9. Returns the largest
    base score plus bonuses over all paths."""
    # g[r][c][k][u]: max base score plus bonuses of a path from (r, c) to row N - 1,
    # using at most k more special moves, where u = 1 iff the cell visited just before
    # (r, c) has a smaller value than (r, c)
    # the pair bonus of a move needs only board[r][c] and the next value,
    # the triple bonus needs one more bit, u, so u is all the state has to remember
    rows, cols = len(board), len(board[0])
    g = [[[[0, 0] for _ in range(K + 1)] for _ in range(cols)] for _ in range(rows)]
    for c in range(cols):
        for k in range(K + 1):
            g[rows-1][c][k] = [board[rows-1][c], board[rows-1][c]]
    for r in range(rows - 2, -1, -1):
        for c in range(cols):
            cur = board[r][c]
            for k in range(K + 1):
                moves = _next_states(r, c, k, rows, cols)
                for u in (0, 1):
                    ans = None
                    for nr, nc, nk in moves:
                        nxt = board[nr][nc]
                        next_u = 1 if cur < nxt else 0  # warning: this is the next cell's u
                        cand = g[nr][nc][nk][next_u] + (X if cur == nxt else 0) + (Y if u and next_u else 0)
                        if ans is None or cand > ans:
                            ans = cand
                    g[r][c][k][u] = cur + ans
    return g[0][p][K][0]  # warning: u = 0 at the start, no earlier cell, so no triple can end at t = 1
```

<details>
<summary>English Original</summary>

**The idea.** The triple bonus of a move looks two cells back, one cell further than a state of Part 1 knows, so
those states cannot score it. But it needs only one comparison from the past, so one extra bit per state is enough.

**What a move needs.** Consider step $t$ of a path, the move out of $(i, j)$, so $v_{t-1} = board[i][j]$ and
$v_t = w$ is the value of the cell it lands on. Its pair bonus depends only on these two values, both read directly
off the board. Its triple bonus also involves $v_{t-2}$, the value visited just before $(i, j)$, but only through
the one comparison $v_{t-2} < board[i][j]$; the other half, $board[i][j] < w$, uses values already on hand.

**The extra bit.** So the state needs one extra bit, not the path so far, nor the previous cell's position, nor even
its value: $u = 1$ if the cell visited right before $(i, j)$ has a smaller value than $board[i][j]$, and $u = 0$
otherwise, including at the start, where there is no earlier cell. Any two partial paths that reach $(i, j)$ with
the same $k$ and $u$ collect exactly the same bonuses from then on, so merging them loses nothing.

**The recurrence.** Let $g[i][j][k][u]$ be the largest score (base plus bonuses) of a path from $(i, j)$ to row
$N - 1$ using at most $k$ more special moves, with $g[N-1][j][k][u] = board[N-1][j]$. For a move to a candidate
$(i', j', k')$ of Part 1, write $w = board[i'][j']$ and $u' = [board[i][j] < w]$ (a bracketed condition is 1 when
it holds and 0 otherwise). After the move, the cell visited just before $(i', j')$ is $(i, j)$, so $u'$ is the bit
that state starts with, and the move earns $X$ if $board[i][j] = w$ and $Y$ if $u = u' = 1$:

$$g[i][j][k][u] = board[i][j] + \max\_{(i',j',k')} \Bigl( X \cdot [board[i][j] = w] + Y \cdot u \cdot u' + g[i'][j'][k'][u'] \Bigr).$$

The example's only best path, $(0,0) \to (1,1) \to (3,1) \to (4,1)$ with values 3, 5, 6, 6, scored from the last
row up:

```text
cell    k  u  best move                bonus on the move    g
(4, 1)  0  0  none, the last row                            6
(3, 1)  0  1  step to (4, 1), u' = 0   X, since 6 = 6       6 + 6 + 3 = 15
(1, 1)  1  1  jump to (3, 1), u' = 1   Y, since 3 < 5 < 6   5 + 15 + 6 = 26
(0, 0)  1  0  step to (1, 1), u' = 1   none, since u = 0    3 + 26 = 29
```

**Answer and cost.** The answer is $g[0][p][K][0]$. The table is twice the size of Part 1's, so this is still
$O(NMK)$ time and space. Keeping the previous value itself in the state instead of $u$ is also correct, since the
value determines $u$; it only splits states that behave identically.

</details>

### 追问

- **任意起始列**：若 `p` 可取任意列，Part 1 的表已经算出了每个 `j` 对应的 `dp[0][j][K]`，直接取最大值即可，无额外开销。
- **滚动数组降空间**：第 `i` 行仅依赖第 `i + 1` 行和第 `i + 2` 行，只保留三层滚动数组即可把 Part 1、3、4 的空间复杂度降到 $O(MK)$；Part 2 需要正向重建路径，仍需保留整张表。
- **截断过大的 `K`**：当 `K` 接近 `N` 时，可先将其截断至 `(N - 1) // 2`——路径总共下降 `N - 1` 行，每次特殊移动跨越两行，因此任何路径最多使用 `(N - 1) // 2` 次特殊移动。
- **指定终点列 `q`**：只需修改最后一行边界条件——`j = q` 时 `dp[N-1][j][k]` 取 `board[N-1][q]`，其余 `j` 取 `-inf`；若最终答案为 `-inf`，说明不存在能到达第 `q` 列的路径。

<details>
<summary>English Original</summary>

- Let `p` range over every starting column and take the best: Part 1's table already holds `dp[0][j][K]`
  for every `j`, so the answer is their maximum at no extra cost.
- Row `i` of the table reads only rows `i + 1` and `i + 2`, so keeping three rolling layers cuts the space
  of Parts 1, 3 and 4 to $O(MK)$; Part 2 still needs the whole table to walk forward.
- For `K` close to `N`, cap it at `(N - 1) // 2` first: a path descends `N - 1` rows and each special move
  takes two of them, so no path can use more.
- Requiring the path to end at a given column `q` only changes the base case: `dp[N-1][j][k]` becomes
  `board[N-1][q]` for `j = q` and `-inf` for every other `j`, and an answer of `-inf` means no path ends there.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
def brute_force_all_paths(board, p, K):
    N, M = len(board), len(board[0])
    paths = []

    def dfs(i, j, k, path):
        if i == N - 1:
            paths.append(list(path))
            return
        for dj in (-1, 0, 1):
            nj = j + dj
            if 0 <= nj < M:
                path.append((i + 1, nj))
                dfs(i + 1, nj, k, path)
                path.pop()
        if k > 0 and i + 2 <= N - 1:
            path.append((i + 2, j))
            dfs(i + 2, j, k - 1, path)
            path.pop()

    dfs(0, p, K, [(0, p)])
    return paths


def _base_score(board, path):
    return sum(board[r][c] for r, c in path)


def _bonus_score(board, path, X, Y):
    vals = [board[r][c] for r, c in path]
    total = sum(vals)
    for t in range(1, len(vals)):
        if vals[t - 1] == vals[t]:
            total += X
    for t in range(2, len(vals)):
        if vals[t - 2] < vals[t - 1] < vals[t]:
            total += Y
    return total


import random
from itertools import product

random.seed(0)
trials = 0
pools = [[-3, -2, -1, 0, 0, 1, 1, 2, 3], [0, 0, 1], [4, 4, 4, -4], list(range(-9, 10))]
for N, M, K in product(range(1, 10), range(1, 6), range(0, 4)):
    for _ in range(4):
        pool = random.choice(pools)                   # small pools: ties and equal-value bonuses show up often
        board = [[random.choice(pool) for _ in range(M)] for _ in range(N)]
        p = random.randrange(M)
        trials += 1

        all_paths = brute_force_all_paths(board, p, K)
        best_score = max(_base_score(board, path) for path in all_paths)
        assert max_score(board, p, K) == best_score

        best_paths = [path for path in all_paths if _base_score(board, path) == best_score]
        assert count_optimal_paths(board, p, K) == len(best_paths) % MOD

        got_path = optimal_path(board, p, K)
        assert got_path in all_paths and _base_score(board, got_path) == best_score
        assert got_path == min(best_paths)          # matches the lexicographic tie-break rule

        for _ in range(2):
            X, Y = random.randint(-5, 5), random.randint(-5, 5)   # zero and negative bonuses included
            assert max_score_with_bonuses(board, p, K, X, Y) == max(
                _bonus_score(board, path, X, Y) for path in all_paths
            )
print(f"{trials} random (N, M, K) instances checked against the brute-force enumeration")

# Counts past the modulus: on an all-zero board every path is optimal, so the answer is the
# total number of paths, counted here exactly with Python integers.
from functools import lru_cache

ZN, ZM, ZK = 30, 4, 3


@lru_cache(maxsize=None)
def _paths_from(i, j, k):
    if i == ZN - 1:
        return 1
    total = sum(_paths_from(i + 1, j + d, k) for d in (-1, 0, 1) if 0 <= j + d < ZM)
    if k > 0 and i + 2 < ZN:
        total += _paths_from(i + 2, j, k - 1)
    return total


assert _paths_from(0, 1, ZK) > MOD
assert count_optimal_paths([[0] * ZM for _ in range(ZN)], 1, ZK) == _paths_from(0, 1, ZK) % MOD

# A 3000-row board: with X = Y = 0, Part 4 must agree with Part 1
tall = [[random.randint(-3, 3) for _ in range(4)] for _ in range(3000)]
assert max_score_with_bonuses(tall, 1, 3, 0, 0) == max_score(tall, 1, 3)

# Examples from the statement
boardA = [[-3, 1, 4], [-1, 4, 4], [-3, -2, -3], [1, 0, -1], [5, 5, 3]]
assert max_score(boardA, 0, 1) == 6
assert count_optimal_paths(boardA, 0, 1) == 2
assert optimal_path(boardA, 0, 1) == [(0, 0), (1, 1), (3, 1), (4, 0)]

boardC = [[2, 5], [0, -9], [3, 1]]
assert count_optimal_paths(boardC, 0, 1) == 2

boardE = [[-5, 4, -3, 5], [-5, -5, -1, -3], [1, -4, -3, -5], [-4, -6, -2, 9]]
assert max_score(boardE, 2, 1) == 3 and max_score(boardE, 2, 0) == 2
assert optimal_path(boardE, 2, 1) == [(0, 2), (1, 3), (3, 3)]
assert optimal_path(boardE, 2, 0) == [(0, 2), (1, 2), (2, 2), (3, 3)]
assert count_optimal_paths(boardE, 2, 1) == 2 and count_optimal_paths(boardE, 2, 0) == 1
assert sorted(path for path in brute_force_all_paths(boardE, 2, 1)
              if _base_score(boardE, path) == 3) == [[(0, 2), (1, 3), (3, 3)], [(0, 2), (2, 2), (3, 3)]]

boardD = [[3, 1], [-2, 5], [1, 2], [6, 6], [5, 6]]
assert max_score(boardD, 0, 1) == 22
assert max_score_with_bonuses(boardD, 0, 1, 3, 6) == 29
assert [path for path in brute_force_all_paths(boardD, 0, 1)
        if _bonus_score(boardD, path, 3, 6) == 29] == [[(0, 0), (1, 1), (3, 1), (4, 1)]]
```

</details>

</details>
