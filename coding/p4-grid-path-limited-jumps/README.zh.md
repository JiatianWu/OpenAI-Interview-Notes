# 最多跳过 K 行的网格最优路径

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 困难 | SWE | dp, grid, counting | 4 个部分 |
<!-- meta:end -->

## 题目

`board` 是 $N$ 行 $M$ 列的整数网格（允许负数），行下标 `i` 和列下标 `j` 都从 0 开始。给定起始列 `p`，*路径*（path）从 `(0, p)` 出发，在格子 `(i, j)` 上每次可以选下面两种移动之一：

- *普通移动*（step）：走到 `(i+1, j-1)`、`(i+1, j)` 或 `(i+1, j+1)`，但只能走到列号在 `[0, M)` 内的格子。
- *特殊移动*（special move）：走到 `(i+2, j)`。整条路径最多只能用 `K` 次特殊移动。

落点在网格外的移动都不合法。特别是，特殊移动永远不能从第 `N - 2` 行出发，因为那样 `i + 2` 会等于 `N`，超出最后一行。路径第一次到达第 `N - 1` 行时停止；`N = 1` 时，起点就在这一行上，路径一步也不走。路径上各格子的值按访问顺序记为 $v_0, v_1, \dots, v_L$，其中 $`v_0 = board[0][p]`$，$`v_L`$ 是第 `N - 1` 行上的值。路径的*基础分数*（base score）是 $\sum_{t=0}^{L} v_t$。

$N$ 和 $M$ 都不超过 $200$，$`K`$ 满足 $0 \le K \le N$，`board` 中每个整数的绝对值都不超过 $10^9$。

完成下面四个部分。

### Part 1 —— 最大分数

返回从 `(0, p)` 到第 `N - 1` 行的所有路径中基础分数的最大值。输入保证 $N$ 和 $M$ 都至少为 1，并且 `0 <= p < M`。

```py
def max_score(board: list[list[int]], p: int, K: int) -> int:
    """1 <= N, M <= 200, |board[i][j]| <= 10**9, 0 <= p < M, 0 <= K <= N. Returns the largest base score."""
```

例子：设

```text
board = [[-3,  1,  4],
         [-1,  4,  4],
         [-3, -2, -3],
         [ 1,  0, -1],
         [ 5,  5,  3]]
```

取 `p = 0`、`K = 1`，则 `max_score(board, 0, 1) == 6`。例如路径 `(0,0) -> (1,1) -> (3,1) -> (4,0)`（值依次为 `-3, 4, 0, 5`）就取得了这个值，它用了一次特殊移动，从第 1 行跳到第 3 行。

### Part 2 —— 还原一条路径

返回一条基础分数最大的路径，用它经过的格子列表表示：`[(0, p), ..., (N - 1, ·)]`。如果有多条路径都取得最大值，就按通常的字典序比较它们的格子列表：先比较第一个格子（看作 `(row, column)` 元组），再比较第二个，依此类推。返回其中最小的那条。输入与 `max_score` 相同。

```py
def optimal_path(board: list[list[int]], p: int, K: int) -> list[tuple[int, int]]:
    """Same input as max_score. Returns the lexicographically smallest cell list among the
    paths that attain the maximum base score."""
```

例子：在上面的 `board` 上取 `p = 0`、`K = 1`，有两条路径都取得最大分数 6：`(0,0) -> (1,1) -> (3,1) -> (4,0)` 和 `(0,0) -> (1,1) -> (3,1) -> (4,1)`。它们只有最后一个格子不同，而 `(4,0) < (4,1)`，所以 `optimal_path` 返回前一条。

### Part 3 —— 统计最优路径的条数

两条路径*不同*，指的是它们经过的格子列表不同。特别是，一条路径用特殊移动从 `(i,j)` 直接跳到 `(i+2,j)`，另一条从 `(i,j)` 经过 `(i+1,j)` 走到 `(i+2,j)`；即使这一段前后的格子完全相同，它们也是两条不同的路径。返回取得最大基础分数的不同路径的条数，对 `10^9 + 7` 取模。输入与 `max_score` 相同。

```py
def count_optimal_paths(board: list[list[int]], p: int, K: int) -> int:
    """Same input as max_score. Returns the number of distinct maximum-base-score paths,
    modulo 10**9 + 7."""
```

例子：设

```text
board = [[ 2,  5],
         [ 0, -9],
         [ 3,  1]]
```

取 `p = 0`、`K = 1`，最大基础分数是 `5`，恰好有两条路径取得这个值：`(0,0) -> (1,0) -> (2,0)`（值依次为 `2, 0, 3`）和 `(0,0) -> (2,0)`（值依次为 `2, 3`，用了特殊移动）。所以 `count_optimal_paths(board, 0, 1) == 2`。

再给一个 $4 \times 4$ 的例子，同时覆盖 Part 1 到 Part 3：

```text
board = [[-5,  4, -3,  5],
         [-5, -5, -1, -3],
         [ 1, -4, -3, -5],
         [-4, -6, -2,  9]]
```

取 `p = 2`、`K = 1`，则 `max_score(board, 2, 1) == 3`，`count_optimal_paths(board, 2, 1) == 2`。两条最优路径都用了特殊移动，但用在不同的行：`(0,2) -> (1,3) -> (3,3)`（值依次为 `-3, -3, 9`，从第 1 行跳到第 3 行）和 `(0,2) -> (2,2) -> (3,3)`（值依次为 `-3, -3, 9`，从第 0 行跳到第 2 行）。由于 `(1,3) < (2,2)`，`optimal_path(board, 2, 1)` 返回第一条。`K = 0` 时最大分数只有 `2`，只有 `(0,2) -> (1,2) -> (2,2) -> (3,3)`（值依次为 `-3, -1, -3, 9`）这一条路径取得。

### Part 4 —— 奖励分

在基础分数之上，再加两条奖励规则。两条规则都按*访问*（visited）格子的先后顺序来定义：特殊移动的两个端点也是连续访问的，和普通移动完全一样。给定整数 `X` 和 `Y`，取值都在 `0` 到 `10^9` 之间：

- 对每个满足 `1 <= t <= L` 的 `t`，如果 $v_{t-1} = v_t$，就加上 `X`。
- 对每个满足 `2 <= t <= L` 的 `t`，如果 $v_{t-2} < v_{t-1} < v_t$，就加上 `Y`。

返回从 `(0, p)` 到第 `N - 1` 行的所有路径中总分（基础分数加两项奖励）的最大值。其余输入与 `max_score` 相同。

```py
def max_score_with_bonuses(board: list[list[int]], p: int, K: int, X: int, Y: int) -> int:
    """Same input as max_score, plus bonus amounts 0 <= X, Y <= 10**9. Returns the largest
    base score plus bonuses over all paths."""
```

例子：设

```text
board = [[ 3,  1],
         [-2,  5],
         [ 1,  2],
         [ 6,  6],
         [ 5,  6]]
```

取 `p = 0`、`K = 1`、`X = 3`、`Y = 6`。不算奖励时，最大分数是 `22`。算上奖励后，`max_score_with_bonuses(board, 0, 1, 3, 6) == 29`，只有 `(0,0) -> (1,1) -> (3,1) -> (4,1)` 这一条路径取得这个值（值依次为 `3, 5, 6, 6`，用了一次特殊移动，从第 1 行跳到第 3 行）。它的最后两个值相等（`+X`）；前三个值 `3 < 5 < 6` 严格递增（`+Y`），尽管第二个值和第三个值之间是一次跨两行的特殊移动。

## 参考解答

<details>
<summary>展开参考解答</summary>

先把 Part 1 完整实现并验证通过，再动其他部分。后面几问只是在同一个递推上加一张表或加一维状态；把所有部分放在一起调试，比先把分数调对要难得多。

### Part 1

设 $dp[i][j][k]$ 为满足下列条件的路径的最大基础分数：从 $(i, j)$ 出发，到第 $N - 1$ 行结束，最多还能再用 $k$ 次特殊移动。到了最后一行就没有别的事可做：对所有 $j, k$，$`dp[N-1][j][k] = board[N-1][j]`$。否则，路径的第一步决定了剩下的部分：

$`\displaystyle dp[i][j][k] = board[i][j] + \max\Bigl(\{\, dp[i{+}1][j{+}\delta][k] : \delta \in \{-1,0,1\},\ 0 \le j{+}\delta < M \,\} \ \cup\ \{\, dp[i{+}2][j][k{-}1] : k \ge 1,\ i{+}2 \le N{-}1 \,\}\Bigr).`$

答案就是 $dp[0][p][K]$。状态共有 $N \cdot M \cdot (K+1)$ 个，每个状态只做 $O(1)$ 的工作，所以时间和空间都是 $O(N M K)$。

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

### Part 2

从 `(0, p, K)` 出发，正向重建路径。在状态 `(i, j, k)` 上，把可能的下一个状态按 `(row, column)` 升序列出：先是三个普通移动，按列号从小到大；最后是特殊移动，它的行号总是更大。然后取第一个按 `dp` 值看仍能达到整体最优的候选，也就是满足 `board[i][j] + dp[next] == dp[i][j][k]` 的那个。这样的候选一定存在，因为 `dp[i][j][k]` 本来就是在这些候选上取的最大值。每一步都选满足条件的最小下一格，得到的就是字典序最小的最优路径。任取另一条最优路径，看两者第一次不同的位置。两条路径不可能一条是另一条的真前缀，因为每条路径都在第一次到达第 $N - 1$ 行时停止。相同的前缀确定了当前格子和已经用掉的特殊移动次数，所以走完相同前缀时，两条路径处于同一个状态。另一条路径的下一格同样满足条件，因为最优路径的剩余部分从这个状态出发也是最优的。而贪心规则选的是满足条件的最小格子，所以两条路径中贪心得到的那条更小。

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

### Part 3

在同一个递推上，再同时维护一张表 $cnt[i][j][k]$：从这个状态出发的最优路径条数，对 $10^9+7$ 取模。边界是 $cnt[N-1][j][k] = 1$。如果 $i < N - 1$，在与 Part 1 相同的候选状态中，设 $S$ 是真正取得 $dp[i][j][k]$ 的那些，则 $cnt[i][j][k] = \sum_{s \in S} cnt[s] \bmod (10^9+7)$。判断候选是否属于 $S$ 时，比较的是 Part 1 算出的精确分数（可能为负）。如果先对分数取模再比较，一个严格更小的分数可能显得和最大值相等，甚至比它更大。所以只有累计的路径条数对 $10^9+7$ 取模，分数永远不取模。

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

### Part 4

考虑路径的第 $t$ 步，也就是从 $(i, j)$ 出发的那次移动：$`v_{t-1} = board[i][j]`$，$`v_t = w`$ 是落点格子的值。这一步的相等奖励只取决于这两个值，两个值都能直接从网格里读到。递增奖励还涉及 $v_{t-2}$，即路径上 $(i, j)$ 前一个格子的值，但只用到一次比较 $v_{t-2} < board[i][j]$；另一半比较 $board[i][j] < w$ 用的都是手头已有的值。所以状态只需要多记一位，不用记已经走过的路径，不用记上一个格子的位置，甚至不用记它的值。这一位是 $u$：如果路径上 $(i, j)$ 前一个格子的值小于 $board[i][j]$，则 $u = 1$，否则 $u = 0$；起点之前没有格子，也取 $u = 0$。以相同的 $k$ 和 $u$ 到达 $(i, j)$ 的任意两段部分路径，之后能拿到的奖励完全相同，所以把它们合并不会损失任何东西。设 $g[i][j][k][u]$ 为满足下列条件的路径的最大总分（基础分数加奖励）：从 $(i, j)$ 出发，到第 $N - 1$ 行结束，最多还能再用 $k$ 次特殊移动。边界是 $g[N-1][j][k][u] = board[N-1][j]$。移动到 Part 1 的某个候选 $(i', j', k')$ 时，记 $w = board[i'][j']$，再记 $`u' = [board[i][j] < w]`$，它就是那个候选状态的 $u$（方括号里的条件成立时取 1，否则取 0）：

$`\displaystyle g[i][j][k][u] = board[i][j] + \max_{(i',j',k')} \Bigl( X \cdot [board[i][j] = w] + Y \cdot u \cdot u' + g[i'][j'][k'][u'] \Bigr).`$

答案是 $g[0][p][K][0]$。这张表是 Part 1 的两倍大，所以时间和空间仍然是 $O(NMK)$。在状态里直接记上一个格子的值、而不记 $u$，也是正确的，因为值决定了 $u$；这样做只是把行为完全相同的状态拆成了好几个。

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

### 追问

- 让 `p` 取遍所有起始列，取其中最好的结果：Part 1 的表里已经有每个 `j` 的 `dp[0][j][K]`，答案就是它们的最大值，不需要额外开销。
- 表的第 `i` 行只读第 `i + 1` 行和第 `i + 2` 行，所以只保留滚动的三层，就能把 Part 1、3、4 的空间降到 $O(MK)$。Part 2 要正向重建路径，仍然需要整张表。
- `K` 接近 `N` 时，先把它截断到 `(N - 1) // 2`：路径一共下降 `N - 1` 行，每次特殊移动占其中两行，所以任何路径都用不了更多次特殊移动。
- 如果要求路径停在指定的列 `q`，只需要改边界：`j = q` 时 `dp[N-1][j][k]` 取 `board[N-1][q]`，其他 `j` 取 `-inf`。答案为 `-inf` 表示没有路径停在那一列。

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
