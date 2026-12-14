# 应届生在线测评（OA）3

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★★☆☆☆ | 中等 | SWE | matrix, simulation, dp, game | 4 个独立部分 |
<!-- meta:end -->

## 题目

本题包含四道相互独立的子题，每道题均由隐藏测试用例自动评分，各部分互不依赖。请按给定的函数签名分别实现。

<details>
<summary>English Original</summary>

Four independent problems, each auto-graded against hidden tests; no part builds on another. Solve each as a
function with the stated signature.

</details>

### Part 1 —— 图像镜像或模糊

*灰度图像*（grayscale image）是由*像素*（pixel）组成的矩形矩阵，每个像素是 0 到 255 之间的整数。参数 `op` 用于选择以下两种操作之一，返回一个同尺寸的新矩阵，且不修改原矩阵 `image`：

- `"mirror"`：水平镜像，即将每一行反转。
- `"blur"`：3 × 3 *均值模糊*（box blur）。第 `r` 行第 `c` 列像素的*窗口*（window）由图像中满足 `|r' - r| <= 1` 且 `|c' - c| <= 1` 的所有像素 `(r', c')` 组成。窗口最多包含 9 个像素；超出图像边界的部分不计入，仅保留位于图像内的像素。模糊后的像素值为窗口内像素的平均值（向下取整），且每个窗口均从原图读取。

数据范围：`image` 有 1 到 200 行、1 到 200 列，各行长度相同；`op` 为 `"mirror"` 或 `"blur"`。

```py
def apply_filter(image: list[list[int]], op: str) -> list[list[int]]:
    """1 <= len(image) <= 200, 1 <= len(image[0]) <= 200, rows have equal length, 0 <= pixel <= 255,
    op is "mirror" or "blur". Returns the filtered image as a new matrix."""
```

例如，`image = [[7, 3, 8], [2, 9, 4], [6, 1, 5]]`：

```text
apply_filter(image, "mirror") == [[8, 3, 7], [4, 9, 2], [5, 1, 6]]
apply_filter(image, "blur")   == [[5, 5, 6], [4, 5, 5], [4, 4, 4]]
  中心 (1, 1)   窗口 9 个像素，和为 45，45 / 9 = 5
  角   (0, 0)   窗口 4 个像素，7 + 3 + 2 + 9 = 21，21 / 4 = 5.25 -> 5
  边   (1, 0)   窗口 6 个像素，7 + 3 + 2 + 9 + 6 + 1 = 28，28 / 6 = 4.67 -> 4
```

<details>
<summary>English Original</summary>

A *grayscale image* is a rectangular matrix of *pixels*, integers from 0 to 255. The argument `op` selects one of two
operations, and the result is a new matrix of the same size; `image` itself is not changed.

- `"mirror"`: the horizontal mirror image, in which every row is reversed.
- `"blur"`: the 3 x 3 *box blur*. The *window* of the pixel in row `r` and column `c` consists of the pixels
  `(r', c')` of the image with `|r' - r| <= 1` and `|c' - c| <= 1`; it holds nine pixels, fewer when it reaches over
  the edge of the image, and only pixels inside the image belong to it. The blurred pixel is the mean of the pixels of
  its window, rounded down to an integer. Every window is read from the original image.

Example: `image = [[7, 3, 8], [2, 9, 4], [6, 1, 5]]`.

```text
apply_filter(image, "mirror") == [[8, 3, 7], [4, 9, 2], [5, 1, 6]]
apply_filter(image, "blur")   == [[5, 5, 6], [4, 5, 5], [4, 4, 4]]
  centre (1, 1)   window of 9 pixels,  sum 45,  45 / 9 = 5
  corner (0, 0)   window of 4 pixels,  7 + 3 + 2 + 9 = 21,  21 / 4 = 5.25 -> 5
  edge   (1, 0)   window of 6 pixels,  7 + 3 + 2 + 9 + 6 + 1 = 28,  28 / 6 = 4.67 -> 4
```

</details>

### Part 2 —— 修改一条指令

机器人在*网格*（grid）上移动。网格由等长字符串列表构成，字符仅包含 `.`（空闲格）、`#`（墙）、`S`（起点格）和 `G`（终点格），且网格中恰好各有一个 `S` 和 `G`。北方朝向第 0 行，东方朝向最后一列。机器人从 `S` 出发，初始面朝东。

*程序*（program）是由以下三种指令组成的字符串：

- `F`：沿当前朝向前进一格；
- `L`：原地逆时针旋转 90 度（东 → 北 → 西 → 南 → 东）；
- `R`：原地顺时针旋转 90 度（东 → 南 → 西 → 北 → 东）。

判定规则如下：

- **有效程序（valid）**：执行过程中没有任何一条 `F` 使机器人走出网格或进入墙格（`#`）。
- **停在终点（ends on the goal）**：有效程序执行完最后一条指令后，机器人正好停在 `G` 上；最终朝向不限，中途经过 `G` 不算。
- **恰好替换一条指令**：必须把 `program` 中恰好一条指令替换为 `F`、`L`、`R` 中与原指令不同的一条，其余指令保持不变。即使原程序已经停在终点，也必须替换一条指令。

若存在这样的替换方案能得到停在终点的有效程序，返回 `True`；否则返回 `False`。

数据范围：网格行数与列数均在 1 到 100 之间；`program` 长度在 1 到 1000 之间，仅包含 `F`、`L`、`R`。

```py
def can_repair(grid: list[str], program: str) -> bool:
    """1 <= len(grid), len(grid[0]) <= 100, exactly one 'S' and one 'G'; 1 <= len(program) <= 1000, program uses
    only F, L, R. Returns whether replacing exactly one command can give a valid program that ends on G."""
```

例如，`grid = ["S...", ".#..", "...G"]`：

```text
can_repair(grid, "FRFRFF") == True    F、R、F 会走进 (1, 1) 的墙；把第二条指令 R 换成 F 得到
                                      FFFRFF：向东走到 (0, 3)，转向南，再向下走到 (2, 3)，即终点
can_repair(grid, "FFFRFF") == False   原程序本来就停在终点，但它的 12 种替换要么停在别处，
                                      要么无效
```

<details>
<summary>English Original</summary>

A robot moves on a *grid*, a list of equal-length strings over the characters `.` (free cell), `#` (wall), `S` (the
start cell) and `G` (the goal cell); the grid has exactly one `S` and one `G`. North is towards row 0 and east towards
the last column. The robot starts on `S` facing east. A *program* is a string of commands:

- `F`: move one cell forward, in the direction the robot faces;
- `L`: turn 90 degrees counter-clockwise (east to north to west to south to east) and stay in the cell;
- `R`: turn 90 degrees clockwise (east to south to west to north to east) and stay in the cell.

A program is *valid* if none of its `F` commands moves the robot out of the grid or into a wall. A valid program
*ends on the goal* if the robot stands on `G` after the last command; the final facing does not matter, and passing
over `G` earlier does not count.

Exactly one command of `program` has to be replaced by a different command from `F`, `L`, `R`, and the other commands
stay. Return `True` if some such replacement gives a valid program that ends on the goal, and `False` otherwise. A
program that already ends on the goal must still be changed.

Example: `grid = ["S...", ".#..", "...G"]`.

```text
can_repair(grid, "FRFRFF") == True    F, R, F leads into the wall at (1, 1); replacing the second command R by F gives
                                      FFFRFF: east to (0, 3), turn south, then down to (2, 3), the goal
can_repair(grid, "FFFRFF") == False   this program already ends on the goal, but each of its 12 replacements either
                                      ends elsewhere or is invalid
```

</details>

### Part 3 —— 最大的全 1 正方形

*0-1 矩阵*（binary matrix）中的元素只有 0 和 1。边长为 `k` 的*正方形子矩阵*（square submatrix）由连续 `k` 行与连续 `k` 列交叉处的元素构成。返回满足“存在边长为 `k` 且全为 1 的正方形子矩阵”的最大 `k`；若矩阵中没有 1，则返回 0。

数据范围：`matrix` 有 1 到 500 行、1 到 500 列，各行长度相同。

```py
def largest_square(matrix: list[list[int]]) -> int:
    """1 <= len(matrix) <= 500, 1 <= len(matrix[0]) <= 500, rows have equal length, entries are 0 or 1.
    Returns the largest side of a square submatrix of ones, or 0 if there is none."""
```

例如：

```text
1 0 1 1 1 0
1 1 1 1 1 1       largest_square(...) == 3
0 1 1 1 1 1       第 1 到 3 行、第 2 到 4 列是一个 3 x 3 的全 1 正方形
0 1 1 1 1 0       不存在 4 x 4 的：第 0 行没有连续四个 1
```

<details>
<summary>English Original</summary>

A *binary matrix* has only the entries 0 and 1. A *square submatrix* of side `k` consists of the entries in `k`
consecutive rows and `k` consecutive columns. Return the largest `k` such that some square submatrix of side `k` has
only ones, or 0 if the matrix has no 1.

Example:

```text
1 0 1 1 1 0
1 1 1 1 1 1       largest_square(...) == 3
0 1 1 1 1 1       rows 1 to 3 and columns 2 to 4 hold a 3 x 3 square of ones
0 1 1 1 1 0       no 4 x 4 square exists: row 0 has no run of four ones
```

</details>

### Part 4 —— 从两端取数

两名玩家轮流操作，先手先行。给定一行非负整数 `values`：

- 每回合，当前行动的玩家从剩余序列的最左端或最右端取走一个数，并将其累加到自己的得分中。
- 所有数取完时游戏结束。
- 两名玩家均以最大化自己的最终得分为目标，且知道对手同样采取最优策略。

返回先手的最终得分。

数据范围：`values` 的长度在 1 到 2000 之间，每个数在 0 到 `10**9` 之间。

```py
def first_player_score(values: list[int]) -> int:
    """1 <= len(values) <= 2000, 0 <= values[i] <= 10**9. Returns the first player's final score when both
    players maximise their own."""
```

例如，`first_player_score([4, 1, 9, 2, 6]) == 9`（后手得 13 分）：

- 若先手取 `4`，剩下 `[1, 9, 2, 6]`；双方最优博弈下，后手（此时先行动）能拿到剩余 18 分中的 15 分，先手最终得 `4 + 3 = 7` 分。
- 若先手取 `6`，剩下 `[4, 1, 9, 2]`；双方最优博弈下，后手能拿到剩余 16 分中的 13 分，先手最终得 `6 + 3 = 9` 分。

<details>
<summary>English Original</summary>

Two players take turns; the first player moves first. A row of non-negative integers `values` is laid out. On a turn,
the player to move removes either the leftmost or the rightmost remaining value and adds it to their own score. The game
ends when no value is left. Each player plays to maximise their own final score, knowing that the other does the same.
Return the final score of the first player.

Example: `first_player_score([4, 1, 9, 2, 6]) == 9`, and the second player scores 13. Taking `4` leaves `[1, 9, 2, 6]`,
where the player to move gets 15 of the 18 points left with best play, so the first player ends with `4 + 3 = 7`. Taking `6`
leaves `[4, 1, 9, 2]`, where the player to move gets 13 of the 16 with best play, so the first player ends with `6 + 3 = 9`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码之前，值得逐部分确认以下几点：

- Part 1：均值模糊除以窗口内落在图像中的像素个数，并向下取整。
- Part 2：不修改的原程序不算数（即使它本身就停在终点）；任意一条 `F` 撞墙或走出网格都会使整个程序无效。
- Part 3：返回值是正方形的边长，而非面积。
- Part 4：所有数的总和固定，因此最大化己方得分等价于最大化领先对手的分差。

<details>
<summary>English Original</summary>

Worth confirming before coding, part by part: in Part 1, that the blur divides by the number of window pixels that
lie inside the image and rounds down; in Part 2, that the unchanged program does not count even when it already ends
on the goal, and that an `F` into a wall or out of the grid invalidates the whole program; in Part 3, that the answer
is the side, not the area; in Part 4, that the total of all values is fixed, so maximising one's own score is the same
as maximising the lead over the other player.

</details>

### Part 1

镜像操作只需反转每一行。均值模糊时，每个输出像素等于窗口内落在图像中的像素之和除以对应像素个数（向下取整）。窗口内有效像素数通常为 9、6 或 4；若图像只有一行或一列，则可能更少。每个窗口最多访问 9 个像素，时间复杂度为 `O(rows * cols)`。

```python
def apply_filter(image: list[list[int]], op: str) -> list[list[int]]:
    """1 <= len(image) <= 200, 1 <= len(image[0]) <= 200, rows have equal length, 0 <= pixel <= 255,
    op is "mirror" or "blur". Returns the filtered image as a new matrix."""
    rows, cols = len(image), len(image[0])
    if op == "mirror":
        return [row[::-1] for row in image]  # (rows, cols)
    # we blur: out[r][c] = floor(sum of the window pixels inside the image / their number)
    out = [[0] * cols for _ in range(rows)]  # (rows, cols)
    for r in range(rows):
        for c in range(cols):
            total = n_window = 0
            for dr in (-1, 0, 1):
                for dc in (-1, 0, 1):
                    if 0 <= r+dr < rows and 0 <= c+dc < cols:
                        total += image[r+dr][c+dc]  # warning: read the original image, never out
                        n_window += 1  # warning: count the pixels inside the image, not a fixed nine
            out[r][c] = total // n_window  # warning: floor division, not a float that is rounded
    return out
```

<details>
<summary>English Original</summary>

The mirror reverses each row. For the blur, every output pixel is the integer part of the sum of its window divided
by the number of window pixels inside the image, which is 9, 6 or 4 (or fewer for an image with a single row or
column). The time is `O(rows * cols)`, with at most nine pixels per window.

</details>

### Part 2

替换位置 `i` 的指令不会影响前 `i` 条指令，因此位置 `i` 的两种替换方案都从同一个机器人状态出发——即原程序执行完前 `i` 条指令后的前缀状态。

只需沿原程序遍历一遍并维护该前缀状态：

1. 在位置 `i`，从当前前缀状态出发依次尝试另外两种指令，并重放剩余指令 `program[i+1:]`；重放一旦越界或撞墙即立刻中止。
2. 若某种替换合法且最终停在 `G`，直接返回 `True`。
3. 用原指令 `program[i]` 推进前缀状态；若原指令本身已无效，则更靠右的所有替换方案都会包含这条无效前缀，直接返回 `False`。

共有 $`2n`$ 种替换方案，每次重放最多 $`O(n)`$ 步，总时间复杂度为 $`O(n^2)`$，在数据规模上限下约一百万步。

```python
EAST = 1
directions = [(-1, 0), (0, 1), (1, 0), (0, -1)]  # north, east, south, west: turning right adds one


def can_repair(grid: list[str], program: str) -> bool:
    """1 <= len(grid), len(grid[0]) <= 100, exactly one 'S' and one 'G'; 1 <= len(program) <= 1000, program uses
    only F, L, R. Returns whether replacing exactly one command can give a valid program that ends on G."""
    rows, cols = len(grid), len(grid[0])

    def step(state, command):
        # returns the state (r, c, facing) after one command, or None if the command is invalid
        r, c, facing = state
        if command == "L":
            return r, c, (facing - 1) % 4
        if command == "R":
            return r, c, (facing + 1) % 4
        dr, dc = directions[facing]
        if not (0 <= r+dr < rows and 0 <= c+dc < cols) or grid[r+dr][c+dc] == "#":
            return None
        return r+dr, c+dc, facing

    start_r, start_c = next((r, c) for r in range(rows) for c in range(cols) if grid[r][c] == "S")
    state = (start_r, start_c, EAST)  # the state before instruction i, with the original program before it
    for i, command in enumerate(program):
        # first replace instruction i by each other command and replay the rest
        for other in "FLR":
            if other == command:
                continue
            after = step(state, other)
            for later in program[i+1:]:
                if after is None:
                    break
                after = step(after, later)
            if after is not None and grid[after[0]][after[1]] == "G":
                return True
        # then move the kept state past the original instruction
        state = step(state, command)
        if state is None:  # warning: an invalid original prefix invalidates every replacement further right
            return False
    return False
```

<details>
<summary>English Original</summary>

A replacement at position `i` leaves the first `i` commands untouched, so every replacement at `i` starts from the
same robot state, the state after the first `i` commands of the original program. Walk the original program once and
keep that state. At each position, try the two other commands from the kept state, replay the rest of the program
from there, and stop a replay as soon as it becomes invalid; then advance the kept state with the original command. If
the original command itself is invalid, every replacement further to the right contains it, so the answer is `False`.
There are 2n replacements and each replay takes O(n) steps, so the time is O(n^2), about a million steps at the
limit.

</details>

### Part 3

设 `side[r][c]` 表示以 `(r, c)` 为右下角的最大全 1 正方形的边长；当 `matrix[r][c] == 0` 时，`side[r][c] = 0`。

考虑边长为 `k`、右下角为 `(r, c)` 的正方形：除去 `(r, c)` 本身，其余所有格子恰好被三个边长为 `k - 1` 的正方形覆盖，它们的右下角分别是 `(r, c)` 的上方、左方和左上方相邻格子。因此，该正方形全为 1 当且仅当 `(r, c)` 为 1 且这三个小正方形也全为 1，由此得到状态转移方程：

```text
side[r][c] = 1 + min(side[r-1][c], side[r][c-1], side[r-1][c-1])   if matrix[r][c] == 1
```

答案即 DP 表中的最大值。在第一行上方和第一列左侧各补一行、一列 0，即可避免单独处理边界条件。时间复杂度为 `O(rows * cols)`。

```python
def largest_square(matrix: list[list[int]]) -> int:
    """1 <= len(matrix) <= 500, 1 <= len(matrix[0]) <= 500, rows have equal length, entries are 0 or 1.
    Returns the largest side of a square submatrix of ones, or 0 if there is none."""
    rows, cols = len(matrix), len(matrix[0])
    # side[r+1][c+1] = 1 + min(side[r][c+1], side[r+1][c], side[r][c]) where matrix[r][c] == 1, else 0
    side = [[0] * (cols + 1) for _ in range(rows + 1)]  # (rows + 1, cols + 1), zero padding above and to the left
    ans = 0
    for r in range(rows):
        for c in range(cols):
            if matrix[r][c] == 1:
                # warning: the table is shifted by one, so entry (r, c) lives at (r + 1, c + 1)
                side[r+1][c+1] = 1 + min(side[r][c+1], side[r+1][c], side[r][c])
                ans = max(ans, side[r+1][c+1])
    return ans
```

<details>
<summary>English Original</summary>

Let `side[r][c]` be the side of the largest square of ones whose bottom-right corner is `(r, c)`; it is 0 when the
entry is 0. A square of side `k` with corner `(r, c)` is covered, except for `(r, c)` itself, by the three squares of
side `k - 1` whose corners are the top, left and top-left neighbours of `(r, c)`. So it is all ones exactly when the
entry is 1 and all three smaller squares are all ones, and therefore

```text
side[r][c] = 1 + min(side[r-1][c], side[r][c-1], side[r-1][c-1])   if matrix[r][c] == 1
```

The answer is the largest value in the table. A row and a column of zeros before the first row and column remove the
special cases at the border. The time is `O(rows * cols)`.

</details>

### Part 4

设所有数的总和为 `S`。由于两人的最终得分之和恒为 `S`，若记某方领先对手的分差为 `lead`（己方得分减去对方得分），则该方得分为 `(S + lead) / 2`。因此，最大化己方得分等价于最大化分差 `lead`。

设 `lead[l][r]` 为在子数组 `values[l..r]` 上当前行动方能取得的最大分差：

- 当区间只剩一个数时，`lead[l][l] = values[l]`。
- 否则，当前行动方取走 `values[l]` 或 `values[r]` 后，对手在剩余区间上成为行动方，故：

```text
lead[l][r] = max(values[l] - lead[l+1][r], values[r] - lead[l][r-1])
```

先手最终得分即 `(S + lead[0][n-1]) / 2`。由于长度相同的区间只依赖长度少 1 的区间，只需维护一个按左端点索引的一维滚动数组。时间复杂度为 $`O(n^2)`$，空间复杂度为 $`O(n)`$。

```python
def first_player_score(values: list[int]) -> int:
    """1 <= len(values) <= 2000, 0 <= values[i] <= 10**9. Returns the first player's final score when both
    players maximise their own."""
    # lead[l][r] = max(values[l] - lead[l+1][r], values[r] - lead[l][r-1]), with lead[l][l] = values[l]
    # the scores add up to sum(values), so the first player's score is (sum(values) + lead[0][n-1]) / 2
    n_values = len(values)
    lead = values[:]  # (n_values,), lead[l]: lead on the segment of the current length that starts at l
    for length in range(2, n_values + 1):
        for l in range(n_values - length + 1):
            r = l + length - 1
            # warning: l runs upwards, so lead[l] and lead[l+1] still describe segments of length - 1
            lead[l] = max(values[l] - lead[l + 1], values[r] - lead[l])
    return (sum(values) + lead[0]) // 2
```

<details>
<summary>English Original</summary>

Let `S` be the sum of all values. The two final scores add up to `S`, so a player's score is `(S + lead) / 2`, where
`lead` is their score minus the other player's, and maximising one score is the same as maximising the lead. Let
`lead[l][r]` be the largest lead the player to move can reach on `values[l..r]`. With one value the lead is that
value, `lead[l][l] = values[l]`. Otherwise the mover takes `values[l]` or `values[r]`, after which the opponent is the
player to move on the shorter segment, so

```text
lead[l][r] = max(values[l] - lead[l+1][r], values[r] - lead[l][r-1])
```

and the first player's score is `(S + lead[0][n-1]) / 2`. Segments of one length depend only on segments of the length
before, so one row indexed by the left end is enough. The time is O(n^2) and the space O(n).

</details>

### 追问

- Part 1 改为半径为 `k` 的窗口：使用二维前缀和（2D prefix sum），可在 $`O(1)`$ 时间内求得任意窗口之和，因此对任意 `k` 总时间复杂度仍为 `O(rows * cols)`。
- Part 2 增加第四种指令 `B`（不转向，后退一格）：只需修改 `step` 函数和可替换指令集合。
- Part 3 改为求最大全 1 矩形：逐行维护高度直方图（histogram），再用单调栈（monotonic stack）求解。
- Part 4 序列长度为偶数时：先手一定不会输给后手——先手可以强制取走全部偶数下标元素或全部奇数下标元素，只需比较两组之和并选择较大的一组即可。

<details>
<summary>English Original</summary>

- Part 1 with a window of radius `k`: a two-dimensional prefix sum gives each window sum in O(1), so the time is `O(rows * cols)` for any `k`.
- Part 2 with a fourth command `B` that moves one cell backward without turning: only the step function and the set of replacement commands change.
- Part 3 for the largest rectangle of ones: a histogram of heights per row and a monotonic stack.
- Part 4 with an even number of values: the first player never scores less than the second, by taking every value at even positions or every value at odd positions.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random

# Examples from the statement
ex_image = [[7, 3, 8], [2, 9, 4], [6, 1, 5]]
assert apply_filter(ex_image, "mirror") == [[8, 3, 7], [4, 9, 2], [5, 1, 6]]
assert apply_filter(ex_image, "blur") == [[5, 5, 6], [4, 5, 5], [4, 4, 4]]
assert ex_image == [[7, 3, 8], [2, 9, 4], [6, 1, 5]]  # the input is not changed
assert apply_filter([[200]], "blur") == [[200]]
assert apply_filter([[1, 2]], "blur") == [[1, 1]]
assert apply_filter([[0, 255]], "mirror") == [[255, 0]]

ex_grid = ["S...", ".#..", "...G"]
assert can_repair(ex_grid, "FRFRFF") is True
assert can_repair(ex_grid, "FFFRFF") is False
assert can_repair(["SG"], "L") is True
assert can_repair(["SG"], "F") is False

ex_matrix = [[1, 0, 1, 1, 1, 0], [1, 1, 1, 1, 1, 1], [0, 1, 1, 1, 1, 1], [0, 1, 1, 1, 1, 0]]
assert largest_square(ex_matrix) == 3
assert largest_square([[0, 0], [0, 0]]) == 0
assert largest_square([[1]]) == 1
assert largest_square([[1, 1, 1]]) == 1

assert first_player_score([4, 1, 9, 2, 6]) == 9
assert first_player_score([3, 9, 1, 2]) == 11
assert first_player_score([8]) == 8
assert first_player_score([0, 0]) == 0

random.seed(0)


# Part 1: for every pixel, scan the whole image for the pixels within distance 1 (largest of the row and column gaps)
def filter_brute(image, op):
    rows, cols = len(image), len(image[0])
    if op == "mirror":
        return [[image[r][cols - 1 - c] for c in range(cols)] for r in range(rows)]
    out = []
    for r in range(rows):
        row = []
        for c in range(cols):
            window = [image[r2][c2] for r2 in range(rows) for c2 in range(cols) if max(abs(r - r2), abs(c - c2)) <= 1]
            row.append(sum(window) // len(window))
        out.append(row)
    return out


for _ in range(2000):
    rows, cols = random.randint(1, 5), random.randint(1, 5)
    image = [[random.randint(0, 255) for _ in range(cols)] for _ in range(rows)]
    for op in ("mirror", "blur"):
        assert apply_filter(image, op) == filter_brute(image, op)
big_image = [[random.randint(0, 255) for _ in range(200)] for _ in range(200)]
assert apply_filter(big_image, "blur")[0][0] == (big_image[0][0] + big_image[0][1] + big_image[1][0] + big_image[1][1]) // 4


# Part 2: build every program with exactly one command changed and run it with a separate simulator
def run_program(grid, program):
    rows, cols = len(grid), len(grid[0])
    r, c = next((r, c) for r in range(rows) for c in range(cols) if grid[r][c] == "S")
    heading = "E"
    for command in program:
        if command == "L":
            heading = {"E": "N", "N": "W", "W": "S", "S": "E"}[heading]
        elif command == "R":
            heading = {"E": "S", "S": "W", "W": "N", "N": "E"}[heading]
        else:
            dr, dc = {"N": (-1, 0), "E": (0, 1), "S": (1, 0), "W": (0, -1)}[heading]
            r, c = r + dr, c + dc
            if not (0 <= r < rows and 0 <= c < cols) or grid[r][c] == "#":
                return False
    return grid[r][c] == "G"


def repair_brute(grid, program):
    return any(
        run_program(grid, program[:i] + other + program[i + 1:])
        for i, command in enumerate(program)
        for other in "FLR"
        if other != command
    )


for _ in range(3000):
    rows, cols = random.randint(2, 4), random.randint(2, 4)
    cells = [(r, c) for r in range(rows) for c in range(cols)]
    s, g = random.sample(cells, 2)
    grid = ["".join("S" if (r, c) == s else "G" if (r, c) == g else random.choice("..#") for c in range(cols))
            for r in range(rows)]
    program = "".join(random.choice("FFLR") for _ in range(random.randint(1, 8)))
    assert can_repair(grid, program) == repair_brute(grid, program), (grid, program)
# a long valid program that circles a 2 x 2 block, so every replay runs to the end
open_grid = ["S" + "." * 98 + "."] + ["." * 100] * 98 + ["." * 99 + "G"]
assert can_repair(open_grid, "FR" * 500) is False


# Part 3: test every square of every side
def square_brute(matrix):
    rows, cols = len(matrix), len(matrix[0])
    best = 0
    for k in range(1, min(rows, cols) + 1):
        for r in range(rows - k + 1):
            for c in range(cols - k + 1):
                if all(matrix[r + i][c + j] == 1 for i in range(k) for j in range(k)):
                    best = k
    return best


for _ in range(2000):
    rows, cols = random.randint(1, 6), random.randint(1, 6)
    matrix = [[random.choice([0, 1, 1]) for _ in range(cols)] for _ in range(rows)]
    assert largest_square(matrix) == square_brute(matrix)
assert largest_square([[1] * 500 for _ in range(500)]) == 500
largest_square([[random.randint(0, 1) for _ in range(500)] for _ in range(500)])


# Part 4: play out the whole game tree; each mover keeps the option that maximises their own score
def game_brute(values):
    def play(lo, hi):  # (score of the player to move, score of the other) on values[lo..hi]
        if lo > hi:
            return 0, 0
        mine, theirs = play(lo + 1, hi)
        take_left = values[lo] + theirs, mine
        mine, theirs = play(lo, hi - 1)
        take_right = values[hi] + theirs, mine
        return max(take_left, take_right)

    return play(0, len(values) - 1)[0]


for _ in range(3000):
    values = [random.randint(0, 12) for _ in range(random.randint(1, 11))]
    assert first_player_score(values) == game_brute(values)
assert first_player_score([10 ** 9] * 2000) == 1000 * 10 ** 9
first_player_score([random.randint(0, 10 ** 9) for _ in range(2000)])
```

</details>

</details>
