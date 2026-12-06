# 应届生在线测评（OA）3

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★★☆☆☆ | 中等 | SWE | matrix, simulation, dp, game | 4 个独立部分 |
<!-- meta:end -->

## 题目

四道相互独立的题目，由系统自动评测，隐藏测试用例；各部分之间没有依赖。每部分都按给定签名实现为一个函数。

### Part 1 —— 图像镜像或模糊

*灰度图像*（grayscale image）是由*像素*（pixel）组成的矩形矩阵，像素是 0 到 255 的整数。参数 `op` 选择两种操作之一，结果是同样大小的新矩阵，`image` 本身不改变。

- `"mirror"`：水平镜像，把每一行反转。
- `"blur"`：3 x 3 的*均值模糊*（box blur）。第 `r` 行第 `c` 列像素的*窗口*（window）由图像中满足 `|r' - r| <= 1` 且 `|c' - c| <= 1` 的像素 `(r', c')` 组成；窗口有九个像素，伸出图像边缘时更少，只有位于图像内的像素属于窗口。模糊后的像素是其窗口中像素的平均值向下取整。所有窗口都从原图读取。

```py
def apply_filter(image: list[list[int]], op: str) -> list[list[int]]:
    """1 <= len(image) <= 200, 1 <= len(image[0]) <= 200, rows have equal length, 0 <= pixel <= 255,
    op is "mirror" or "blur". Returns the filtered image as a new matrix."""
```

例子：`image = [[7, 3, 8], [2, 9, 4], [6, 1, 5]]`。

```text
apply_filter(image, "mirror") == [[8, 3, 7], [4, 9, 2], [5, 1, 6]]
apply_filter(image, "blur")   == [[5, 5, 6], [4, 5, 5], [4, 4, 4]]
  中心 (1, 1)   窗口 9 个像素，和为 45，45 / 9 = 5
  角   (0, 0)   窗口 4 个像素，7 + 3 + 2 + 9 = 21，21 / 4 = 5.25 -> 5
  边   (1, 0)   窗口 6 个像素，7 + 3 + 2 + 9 + 6 + 1 = 28，28 / 6 = 4.67 -> 4
```

### Part 2 —— 修改一条指令

机器人在*网格*（grid）上移动。网格是等长字符串组成的列表，字符为 `.`（空闲格）、`#`（墙）、`S`（起点格）、`G`（终点格）；网格中恰有一个 `S` 和一个 `G`。北是第 0 行的方向，东是最后一列的方向。机器人从 `S` 出发，面朝东。*程序*（program）是由指令组成的字符串：

- `F`：沿面朝的方向前进一格；
- `L`：逆时针转 90 度（东转北、北转西、西转南、南转东），留在原格；
- `R`：顺时针转 90 度（东转南、南转西、西转北、北转东），留在原格。

若程序中没有任何一条 `F` 把机器人移出网格或移进墙里，就称这个程序*有效*（valid）。有效程序在执行完最后一条指令后机器人位于 `G`，就称它*停在终点*；最后的朝向无所谓，中途经过 `G` 不算。

必须把 `program` 中恰好一条指令换成 `F`、`L`、`R` 中另一条不同的指令，其余指令不变。若存在某种这样的替换使程序有效并停在终点，返回 `True`，否则返回 `False`。本来就停在终点的程序也必须被修改。

```py
def can_repair(grid: list[str], program: str) -> bool:
    """1 <= len(grid), len(grid[0]) <= 100, exactly one 'S' and one 'G'; 1 <= len(program) <= 1000, program uses
    only F, L, R. Returns whether replacing exactly one command can give a valid program that ends on G."""
```

例子：`grid = ["S...", ".#..", "...G"]`。

```text
can_repair(grid, "FRFRFF") == True    F、R、F 会走进 (1, 1) 的墙；把第二条指令 R 换成 F 得到
                                      FFFRFF：向东走到 (0, 3)，转向南，再向下走到 (2, 3)，即终点
can_repair(grid, "FFFRFF") == False   这个程序本来就停在终点，但它的 12 种替换要么停在别处，
                                      要么无效
```

### Part 3 —— 最大的全 1 正方形

*二进制矩阵*（binary matrix）的元素只有 0 和 1。边长为 `k` 的*正方形子矩阵*（square submatrix）由连续 `k` 行与连续 `k` 列交叉处的元素组成。返回最大的 `k`，使得某个边长为 `k` 的正方形子矩阵全是 1；矩阵中没有 1 时返回 0。

```py
def largest_square(matrix: list[list[int]]) -> int:
    """1 <= len(matrix) <= 500, 1 <= len(matrix[0]) <= 500, rows have equal length, entries are 0 or 1.
    Returns the largest side of a square submatrix of ones, or 0 if there is none."""
```

例子：

```text
1 0 1 1 1 0
1 1 1 1 1 1       largest_square(...) == 3
0 1 1 1 1 1       第 1 到 3 行、第 2 到 4 列是一个 3 x 3 的全 1 正方形
0 1 1 1 1 0       不存在 4 x 4 的：第 0 行没有连续四个 1
```

### Part 4 —— 从两端取数

两名玩家轮流行动，先手先走。给定一行非负整数 `values`。轮到某玩家时，他取走当前最左或最右的一个数，加到自己的得分上。数取完后游戏结束。每名玩家都以最大化自己的最终得分为目标，并且知道对手也是如此。返回先手的最终得分。

```py
def first_player_score(values: list[int]) -> int:
    """1 <= len(values) <= 2000, 0 <= values[i] <= 10**9. Returns the first player's final score when both
    players maximise their own."""
```

例子：`first_player_score([4, 1, 9, 2, 6]) == 9`，后手得 13。先手取 `4`，剩下 `[1, 9, 2, 6]`，轮到走的一方在剩余的 18 分中最优可得 15 分，所以先手最终是 `4 + 3 = 7`；先手取 `6`，剩下 `[4, 1, 9, 2]`，轮到走的一方在剩余的 16 分中最优可得 13 分，所以先手最终是 `6 + 3 = 9`。

## 参考解答

<details>
<summary>展开参考解答</summary>

编码前分部分值得确认的点：Part 1 中模糊是除以窗口内落在图像里的像素个数，并向下取整；Part 2 中不改动的程序不算数（即使它本来就停在终点），而且 `F` 撞墙或走出网格会使整个程序无效；Part 3 中答案是边长而不是面积；Part 4 中所有数之和固定，所以最大化自己的得分等价于最大化与对手的分差。

### Part 1

镜像是把每一行反转。模糊时，每个输出像素是其窗口像素之和除以落在图像内的像素个数后取整数部分，这个个数是 9、6 或 4（单行或单列的图像更少）。时间是 `O(rows * cols)`，每个窗口至多九个像素。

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

### Part 2

在位置 `i` 的替换不改动前 `i` 条指令，所以位置 `i` 的每个替换都从同一个机器人状态出发，即原程序前 `i` 条指令执行后的状态。把原程序走一遍并保存这个状态。在每个位置，从保存的状态出发试另外两种指令，重放程序的剩余部分，一旦无效就停止这次重放；然后用原指令推进保存的状态。如果原指令本身无效，那么再往右的每个替换都包含它，答案是 `False`。共有 2n 个替换，每次重放 O(n) 步，所以时间是 O(n^2)，在上限处约一百万步。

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

### Part 3

设 `side[r][c]` 是以 `(r, c)` 为右下角的最大全 1 正方形的边长；该位置是 0 时它为 0。边长为 `k`、右下角为 `(r, c)` 的正方形，除了 `(r, c)` 本身，被三个边长为 `k - 1` 的正方形覆盖，它们的右下角分别是 `(r, c)` 的上、左、左上邻居。所以它全是 1，当且仅当该位置是 1 并且这三个小正方形全是 1，于是

```text
side[r][c] = 1 + min(side[r-1][c], side[r][c-1], side[r-1][c-1])   if matrix[r][c] == 1
```

答案是表中最大的值。在第一行和第一列之前各补一行、一列 0，可以去掉边界上的特殊情况。时间是 `O(rows * cols)`。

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

### Part 4

设 `S` 是所有数之和。最终两人的得分相加等于 `S`，所以一名玩家的得分是 `(S + lead) / 2`，其中 `lead` 是他的得分减去对手的得分，最大化得分等价于最大化分差。设 `lead[l][r]` 是轮到走的一方在 `values[l..r]` 上能取得的最大分差。只有一个数时分差就是这个数，`lead[l][l] = values[l]`。否则走的一方取 `values[l]` 或 `values[r]`，之后对手成为较短区间上轮到走的一方，所以

```text
lead[l][r] = max(values[l] - lead[l+1][r], values[r] - lead[l][r-1])
```

先手得分为 `(S + lead[0][n-1]) / 2`。同一长度的区间只依赖长度少一的区间，所以只用一行（按左端点索引）就够了。时间是 O(n^2)，空间是 O(n)。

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

### 追问

- Part 1 窗口半径为 `k`：二维前缀和让每个窗口和只需 O(1)，所以对任意 `k` 时间都是 `O(rows * cols)`。
- Part 2 增加第四种指令 `B`，向后退一格而不转向：只需改动 step 函数和可替换的指令集合。
- Part 3 求最大的全 1 矩形：每一行的高度直方图加单调栈。
- Part 4 数的个数为偶数时：先手的得分不会低于后手，只要取走所有下标为偶数的数，或所有下标为奇数的数，哪一组和大取哪一组。

<details>
<summary>检查（可运行）</summary>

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
