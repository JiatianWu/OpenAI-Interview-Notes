# 应届生在线测评（OA）3

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★★☆☆☆ | 中等 | SWE | matrix, simulation, dp, game | 4 个独立部分 |
<!-- meta:end -->

## 题目

本题包含四道相互独立的题目，每道题都由系统用隐藏的测试用例自动评分；各部分之间没有依赖。每道题都按给定的签名实现成一个函数。

### Part 1 —— 图像镜像或模糊

*灰度图像*（grayscale image）是由*像素*（pixel）组成的矩形矩阵，每个像素是 0 到 255 之间的整数。参数 `op` 从两种操作中选一种，结果是一个大小相同的新矩阵；`image` 本身不变。

- `"mirror"`：水平镜像，也就是把每一行反转。
- `"blur"`：3 x 3 的*均值模糊*（box blur）。第 `r` 行第 `c` 列像素的*窗口*（window）由图像中满足 `|r' - r| <= 1` 且 `|c' - c| <= 1` 的像素 `(r', c')` 组成。窗口有九个像素，伸出图像边缘时更少；只有图像内的像素属于窗口。模糊后的像素值是窗口内像素的平均值，向下取整。每个窗口都从原图读取。

数据范围：`image` 有 1 到 200 行、1 到 200 列，各行长度相同；`op` 是 `"mirror"` 或 `"blur"`。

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

### Part 2 —— 修改一条指令

机器人在*网格*（grid）上移动。网格是由等长字符串组成的列表，字符只有 `.`（空闲格）、`#`（墙）、`S`（起点格）和 `G`（终点格）；网格里恰好有一个 `S` 和一个 `G`。北是朝第 0 行的方向，东是朝最后一列的方向。机器人从 `S` 出发，一开始面朝东。*程序*（program）是由指令组成的字符串，指令有下面三种：

- `F`：朝机器人面对的方向前进一格；
- `L`：逆时针转 90 度（东转北、北转西、西转南、南转东），位置不变；
- `R`：顺时针转 90 度（东转南、南转西、西转北、北转东），位置不变。

如果程序里没有任何一条 `F` 把机器人移出网格或移进墙里，这个程序就是*有效*（valid）的。有效程序执行完最后一条指令时，如果机器人站在 `G` 上，就说它*停在终点*（ends on the goal）。最后朝哪个方向无所谓；中途经过 `G` 不算。

必须把 `program` 里恰好一条指令换成 `F`、`L`、`R` 中与它不同的一条，其余指令不变。如果某种这样的替换能得到一个停在终点的有效程序，返回 `True`；否则返回 `False`。即使程序本来就停在终点，也必须换掉一条指令。

数据范围：网格的行数和列数都在 1 到 100 之间；`program` 的长度在 1 到 1000 之间，只包含 `F`、`L`、`R`。

```py
def can_repair(grid: list[str], program: str) -> bool:
    """1 <= len(grid), len(grid[0]) <= 100, exactly one 'S' and one 'G'; 1 <= len(program) <= 1000, program uses
    only F, L, R. Returns whether replacing exactly one command can give a valid program that ends on G."""
```

例如，`grid = ["S...", ".#..", "...G"]`：

```text
can_repair(grid, "FRFRFF") == True    F、R、F 会走进 (1, 1) 的墙；把第二条指令 R 换成 F 得到
                                      FFFRFF：向东走到 (0, 3)，转向南，再向下走到 (2, 3)，即终点
can_repair(grid, "FFFRFF") == False   这个程序本来就停在终点，但它的 12 种替换要么停在别处，
                                      要么无效
```

### Part 3 —— 最大的全 1 正方形

*二进制矩阵*（binary matrix）的元素只有 0 和 1。边长为 `k` 的*正方形子矩阵*（square submatrix）由连续 `k` 行和连续 `k` 列交叉处的元素组成。返回最大的 `k`，要求存在边长为 `k` 且全是 1 的正方形子矩阵；矩阵里没有 1 时返回 0。

数据范围：`matrix` 有 1 到 500 行、1 到 500 列，各行长度相同。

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

两名玩家轮流行动，由先手开始。给定一行非负整数 `values`。轮到行动的一方从剩下的数里取走最左边或最右边的一个，加到自己的得分上。数取完时游戏结束。每名玩家都想让自己的最终得分最大，并且知道对手也这样做。返回先手的最终得分。

数据范围：`values` 的长度在 1 到 2000 之间，每个数在 0 到 `10**9` 之间。

```py
def first_player_score(values: list[int]) -> int:
    """1 <= len(values) <= 2000, 0 <= values[i] <= 10**9. Returns the first player's final score when both
    players maximise their own."""
```

例如，`first_player_score([4, 1, 9, 2, 6]) == 9`，后手得 13 分。如果先手取 `4`，剩下 `[1, 9, 2, 6]`；双方都走最优时，轮到行动的一方能拿到剩下 18 分中的 15 分，所以先手最终得 `4 + 3 = 7` 分。如果先手取 `6`，剩下 `[4, 1, 9, 2]`；双方都走最优时，轮到行动的一方能拿到剩下 16 分中的 13 分，所以先手最终得 `6 + 3 = 9` 分。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码之前，值得逐个部分确认下面几点：

- Part 1：模糊时除以窗口里落在图像内的像素个数，并向下取整。
- Part 2：不改动的原程序不算数，即使它本来就停在终点；`F` 撞墙或走出网格会让整个程序无效。
- Part 3：答案是边长，不是面积。
- Part 4：所有数的总和是固定的，所以让自己的得分最大，等价于让自己领先对手的分差最大。

### Part 1

镜像就是把每一行反转。模糊时，每个输出像素等于窗口像素之和除以窗口里落在图像内的像素个数，再取整数部分。这个个数是 9、6 或 4；图像只有一行或一列时还会更少。时间是 `O(rows * cols)`，每个窗口最多九个像素。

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

替换位置 `i` 上的指令时，前 `i` 条指令不变，所以位置 `i` 上的每种替换都从同一个机器人状态出发，也就是原程序执行完前 `i` 条指令后的状态。沿原程序走一遍，一路保存这个状态。在每个位置，从保存的状态出发试另外两种指令，再重放程序的剩余部分；重放一旦无效就立即停止。然后用原来的指令推进保存的状态。如果原来的指令本身无效，那么更靠右的每种替换都包含这条指令，所以答案是 `False`。一共有 2n 种替换，每次重放 O(n) 步，所以时间是 O(n^2)，在数据范围的上限时大约一百万步。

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

设 `side[r][c]` 是以 `(r, c)` 为右下角的最大全 1 正方形的边长；`(r, c)` 处的元素是 0 时，`side[r][c]` 为 0。考虑边长为 `k`、右下角为 `(r, c)` 的正方形。三个边长为 `k - 1` 的正方形覆盖了它除 `(r, c)` 以外的全部元素，这三个正方形的右下角分别是 `(r, c)` 上方、左方和左上方的相邻元素。所以这个正方形全是 1，当且仅当 `(r, c)` 处是 1，并且这三个小正方形都全是 1。于是

```text
side[r][c] = 1 + min(side[r-1][c], side[r][c-1], side[r-1][c-1])   if matrix[r][c] == 1
```

答案是表中的最大值。在第一行上方补一行 0，在第一列左边补一列 0，就不用单独处理边界。时间是 `O(rows * cols)`。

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

设 `S` 是所有数的总和。两人的最终得分相加等于 `S`。记 `lead` 为一名玩家的得分减去对手的得分，这名玩家的得分就是 `(S + lead) / 2`，所以让得分最大等价于让分差最大。设 `lead[l][r]` 是轮到行动的一方在 `values[l..r]` 上能取得的最大分差。只有一个数时，分差就是这个数：`lead[l][l] = values[l]`。否则，行动的一方取走 `values[l]` 或 `values[r]`，之后对手成为较短区间上轮到行动的一方，所以

```text
lead[l][r] = max(values[l] - lead[l+1][r], values[r] - lead[l][r-1])
```

先手的得分就是 `(S + lead[0][n-1]) / 2`。某一长度的区间只依赖长度少 1 的区间，所以只需要一行按左端点索引的数组。时间是 O(n^2)，空间是 O(n)。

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

- Part 1 改成半径为 `k` 的窗口：用二维前缀和，每个窗口的和都能在 O(1) 时间内算出，所以对任意 `k`，时间都是 `O(rows * cols)`。
- Part 2 增加第四种指令 `B`，不转向，向后退一格：只需要改 step 函数和可替换的指令集合。
- Part 3 改成求最大的全 1 矩形：对每一行求高度直方图，再用单调栈。
- Part 4 中数的个数是偶数时：先手的得分不会低于后手。先手可以取走所有下标为偶数的数，也可以取走所有下标为奇数的数，哪一组的和大就取哪一组。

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
