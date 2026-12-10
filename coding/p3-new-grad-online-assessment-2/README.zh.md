# 应届生在线测评（OA）2

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★★☆☆☆ | 中等 | SWE | counting, parsing, bfs, dp | 4 个独立部分 |
<!-- meta:end -->

## 题目

本题包含四道相互独立的题目，每道题都用隐藏的测试用例自动评分；各部分之间没有依赖。每道题都按给定的签名实现成一个函数。

### Part 1 —— 花束计价

花店有 `m` 个品种的花。订单用 `quantities` 表示，`quantities[i]` 是订单里品种 `i` 的枝数。花店这样把订单扎成*花束*（bouquet）：从每个还有剩余的品种各取一枝，扎成一束；只要还有花枝剩下，就重复这一步。所以每束花里每个品种最多一枝，有 `k` 枝的花束包含 `k` 个不同的品种。

有 `k` 枝的花束每枝卖 `stem_price[k - 1]` 分，所以整束的价格是 `k * stem_price[k - 1]` 分。返回这份订单所有花束的总价，单位是分。

数据范围：`quantities` 和 `stem_price` 的长度相同，都在 1 到 6 之间；每个 `quantities[i]` 在 0 到 `10**9` 之间，每个 `stem_price[k]` 在 1 到 `10**4` 之间。

```py
def bouquet_total(quantities: list[int], stem_price: list[int]) -> int:
    """1 <= len(quantities) == len(stem_price) <= 6, 0 <= quantities[i] <= 10**9, 1 <= stem_price[k] <= 10**4.
    Returns the total price, in cents, of the bouquets tied from the order."""
```

例子：`quantities = [5, 0, 2, 3, 1]`，`stem_price = [100, 90, 85, 75, 70]`；品种从 0 开始编号。

```text
第 1 束   品种 0, 2, 3, 4   4 枝 * 75  = 300   剩余 [4, 0, 1, 2, 0]
第 2 束   品种 0, 2, 3      3 枝 * 85  = 255   剩余 [3, 0, 0, 1, 0]
第 3 束   品种 0, 3         2 枝 * 90  = 180   剩余 [2, 0, 0, 0, 0]
第 4 束   品种 0            1 枝 * 100 = 100   剩余 [1, 0, 0, 0, 0]
第 5 束   品种 0            1 枝 * 100 = 100   剩余 [0, 0, 0, 0, 0]
bouquet_total([5, 0, 2, 3, 1], [100, 90, 85, 75, 70]) == 935
```

### Part 2 —— 化简二次表达式

关于变量 `x` 的*二次表达式*（quadratic expression）是不含空格的字符串，按下面的文法书写。文法里 `[ ]` 表示可选的项，`{ }` 表示重复零次或多次的项。

```text
expression = [sign] term { sign term }
sign       = "+" | "-"
term       = number | [number] "x" | [number] "x^2"
number     = 一个或多个十进制数字
```

只由一个数构成的项是*常数项*（constant），带 `x` 的项是*一次项*（linear term），带 `x^2` 的项是*二次项*（quadratic term）。项的*系数*（coefficient）等于它的符号乘以它的数；一次项或二次项没有写数时，数按 1 算。返回 `[a, b, c]`，使得对任意 `x`，表达式都等于 `a*x^2 + b*x + c`：`a`、`b`、`c` 分别是所有二次项、一次项、常数项的系数之和。

数据范围：`expression` 符合上面的文法，长度在 1 到 `10**5` 之间；表达式里的每个数都不超过 `10**9`。

```py
def simplify_quadratic(expression: str) -> list[int]:
    """1 <= len(expression) <= 10**5; the expression follows the grammar; every number is at most 10**9.
    Returns [a, b, c] with expression == a*x^2 + b*x + c."""
```

例子：`"-x^2+12-5x+3x^2+x-20"` 的结果是 `[2, -4, -8]`：二次项的系数是 `-1` 和 `3`，一次项的系数是 `-5` 和 `1`，常数项是 `12` 和 `-20`。

### Part 3 —— 网格上的最短路线

*网格*（grid）是由等长字符串组成的列表。第 `r` 行第 `c` 列的字符是 `.` 时，格子 `(r, c)` 空闲；是 `#` 时，格子被阻挡。机器人每步移动一格，每一步用四个字母之一表示：`D` 移到 `(r + 1, c)`，`L` 移到 `(r, c - 1)`，`R` 移到 `(r, c + 1)`，`U` 移到 `(r - 1, c)`。机器人只能移到网格内的空闲格子。从 `start` 到 `goal` 的*路线*（route）是把各步的字母按顺序连起来得到的字符串。

返回从 `start` 到 `goal` 的一条最短路线，也就是步数最少的路线。如果有多条最短路线，返回字典序（lexicographic order）最小的那条：逐个字母比较，`D < L < R < U`。如果 `start` 等于 `goal`，路线是空字符串；如果不存在路线，返回 `None`。

数据范围：网格的行数和列数都在 1 到 200 之间；`start` 和 `goal` 都是空闲格子。

```py
def shortest_route(grid: list[str], start: tuple[int, int], goal: tuple[int, int]) -> str | None:
    """1 <= len(grid) <= 200, 1 <= len(grid[0]) <= 200; start and goal are free cells.
    Returns the alphabetically smallest of the shortest routes, or None if goal cannot be reached."""
```

例子：`grid = ["...#.", ".#.#.", "...#."]`。

```text
shortest_route(grid, (0, 0), (2, 2)) == "DDRR"   最短路线是 DDRR 和 RRDD；D < R
shortest_route(grid, (0, 0), (0, 0)) == ""       start 等于 goal
shortest_route(grid, (0, 0), (0, 4)) is None     被阻挡的第 3 列把网格隔成两半
```

### Part 4 —— 最长严格递增子序列

从列表中删去零个或多个元素，其余元素保持原来的顺序，得到的就是列表的*子序列*（subsequence）。如果子序列里每个元素都比前一个元素大，它就是*严格递增*（strictly increasing）的，所以相邻元素不能相等。返回 `values` 的严格递增子序列的最大长度。

数据范围：`values` 的长度在 1 到 `10**5` 之间，每个数在 `-10**9` 到 `10**9` 之间。

```py
def longest_increasing(values: list[int]) -> int:
    """1 <= len(values) <= 10**5, -10**9 <= values[i] <= 10**9. Returns the length of a longest
    strictly increasing subsequence."""
```

例子：`longest_increasing([5, 1, 4, 4, 2, 6, 3, 7]) == 4`，比如子序列 `1, 4, 6, 7`。两个 4 不能同时选，也不存在长度为 5 的子序列。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码之前，值得逐个部分确认下面几点：

- Part 1：每枝的价格取决于花束的枝数，而不是品种。
- Part 2：没有写数的项系数为 1，第一项可以不带符号。
- Part 3：多条最短路线并列时，从第一步开始逐个字母比较；终点不可达时返回什么。
- Part 4：相等的值不能延长子序列。

### Part 1

把各品种的数量从大到小排序，得到 `q_1 >= q_2 >= ... >= q_m`，并令 `q_{m+1} = 0`。第 `t` 轮，花店从每个枝数至少为 `t` 的品种各取一枝，所以第 `t` 轮的花束至少有 `k` 枝，当且仅当 `q_k >= t`。因此，至少有 `k` 枝的花束共 `q_k` 束，恰好 `k` 枝的花束共 `q_k - q_{k+1}` 束。总价为

```text
sum over k of (q_k - q_{k+1}) * k * stem_price[k-1]
```

无论数量多大，计算这个和都只需 O(m log m) 时间；如果逐轮模拟，最多要做 10^9 轮。

```python
def bouquet_total(quantities: list[int], stem_price: list[int]) -> int:
    """1 <= len(quantities) == len(stem_price) <= 6, 0 <= quantities[i] <= 10**9, 1 <= stem_price[k] <= 10**4.
    Returns the total price, in cents, of the bouquets tied from the order."""
    # we sort the stocks in decreasing order, q_1 >= q_2 >= ... >= q_m, and put q_{m+1} = 0
    # round t makes a bouquet of at least k stems iff q_k >= t, so q_k bouquets have at least k stems
    # so q_k - q_{k+1} bouquets have exactly k stems
    stock = sorted(quantities, reverse=True) + [0]  # (m + 1,), stock[k - 1] is q_k
    total = 0
    for k in range(1, len(quantities) + 1):
        n_bouquets = stock[k - 1] - stock[k]  # bouquets of exactly k stems
        # warning: stem_price is indexed by the bouquet size k, not by the variety
        total += n_bouquets * k * stem_price[k - 1]
    return total
```

### Part 2

从左到右扫描一遍就够了，因为文法已经确定了每一项在哪里结束：一项依次由可选的符号、可选的一串数字和可选的 `x` 组成，`x` 后面还可以跟 `^2`。`x` 因子的个数就是这一项的次数，把系数加到这个次数对应的位置上。扫描需要 O(n) 时间。

```python
def simplify_quadratic(expression: str) -> list[int]:
    """1 <= len(expression) <= 10**5; the expression follows the grammar; every number is at most 10**9.
    Returns [a, b, c] with expression == a*x^2 + b*x + c."""
    # we scan the string once; every term is [sign] [digits] [x [^2]]
    # the number of x factors is the power, and the term adds sign * coefficient to coefs[power]
    coefs = [0, 0, 0]  # (3,), coefs[p]: coefficient of x^p
    i, n = 0, len(expression)
    while i < n:
        # first the sign
        sign = 1
        if expression[i] in "+-":
            sign = -1 if expression[i] == "-" else 1
            i += 1
        # then the digits
        j = i
        while j < n and expression[j].isdigit():
            j += 1
        coef = int(expression[i:j]) if j > i else 1  # warning: no digits means coefficient 1 (x, -x^2), not 0
        i = j
        # then the power
        power = 0
        if i < n and expression[i] == "x":
            power = 1
            i += 1
            if i < n and expression[i] == "^":
                power = 2
                i += 2  # warning: skip both "^" and the exponent digit
        coefs[power] += sign * coef
    return coefs[::-1]
```

### Part 3

每一步的代价都是 1，所以用广度优先搜索（breadth-first search）就能求出距离。每一步都可以反向走回去（`D` 和 `U` 互逆，`L` 和 `R` 互逆，两端的格子又都是空闲的），所以格子到终点的距离等于终点到这个格子的距离，从*终点*出发搜索一次，就能得到每个格子的 `dist[r][c]`。从格子 `u` 出发的每条最短路线都有 `dist[u]` 步，它的第一步通向某个满足 `dist[v] = dist[u] - 1` 的邻居 `v`；反过来，走向任何一个这样的邻居，都能开始一条最短路线。这些路线长度相同，所以字典序最小的那条可以逐个字母确定：从 `start` 出发，每一步都在能离终点近一步的字母里取最小的那个。时间是 `O(rows * cols)`。

```python
from collections import deque

directions = [("D", 1, 0), ("L", 0, -1), ("R", 0, 1), ("U", -1, 0)]  # in alphabetical order


def shortest_route(grid: list[str], start: tuple[int, int], goal: tuple[int, int]) -> str | None:
    """1 <= len(grid) <= 200, 1 <= len(grid[0]) <= 200; start and goal are free cells.
    Returns the alphabetically smallest of the shortest routes, or None if goal cannot be reached."""
    # dist[r][c] is the number of steps from (r, c) to the goal, found by a search from the goal
    # from start, the smallest letter whose neighbour is one step closer starts the smallest shortest route
    rows, cols = len(grid), len(grid[0])
    dist = [[-1] * cols for _ in range(rows)]  # (rows, cols), -1: blocked or not reached
    dist[goal[0]][goal[1]] = 0
    queue = deque([goal])
    # first the distances
    while queue:
        r, c = queue.popleft()
        for _, dr, dc in directions:
            if 0 <= r+dr < rows and 0 <= c+dc < cols and grid[r+dr][c+dc] == "." and dist[r+dr][c+dc] == -1:
                dist[r+dr][c+dc] = dist[r][c] + 1
                queue.append((r+dr, c+dc))
    # then the route
    r, c = start
    if dist[r][c] == -1:
        return None
    route = []
    while (r, c) != goal:
        for letter, dr, dc in directions:
            # warning: directions is alphabetical, so the first neighbour that is closer has the smallest letter
            if 0 <= r+dr < rows and 0 <= c+dc < cols and dist[r+dr][c+dc] == dist[r][c] - 1:
                route.append(letter)
                r, c = r+dr, c+dc
                break
    return "".join(route)
```

### Part 4

对已经看过的元素，用 `tails[k]` 表示长度为 `k + 1` 的严格递增子序列的最小可能末尾。那么 `tails` 严格递增：长度为 `k + 2` 的子序列去掉最后一个元素，剩下的是一个长度为 `k + 1`、末尾更小的子序列。新值 `v` 能接在长度为 `k` 的子序列后面，当且仅当 `tails[k - 1] < v`。所以 `v` 能延长的最长子序列，长度 `k` 就是 `tails` 中小于 `v` 的项数。接着 `v` 成为新的 `tails[k]`：如果 `tails` 中有 `>= v` 的项，`v` 就替换第一个这样的项；如果没有，`v` 就追加到 `tails` 末尾。答案是 `tails` 最终的长度。时间是 O(n log n)。

```python
from bisect import bisect_left


def longest_increasing(values: list[int]) -> int:
    """1 <= len(values) <= 10**5, -10**9 <= values[i] <= 10**9. Returns the length of a longest
    strictly increasing subsequence."""
    # tails[k] is the smallest last element of a strictly increasing subsequence of length k + 1
    # tails is strictly increasing, and v extends the longest subsequence whose last element is below v
    tails = []
    for v in values:
        k = bisect_left(tails, v)  # warning: bisect_left, not bisect_right: an equal value must replace, not extend
        if k == len(tails):
            tails.append(v)
        else:
            tails[k] = v
    return len(tails)
```

### 追问

- Part 1 的品种数 `m` 多达 10^5：排序后用同一个公式，仍然是 O(m log m)。
- Part 2 的表达式带括号，或者是两个一次因式的乘积，例如 `(2x+1)(x-3)`：递归解析，用按次数索引的列表保存系数。
- Part 3 中每一步的代价不同：用 Dijkstra 算法代替广度优先搜索，从 `start` 出发的那段走法不变。
- Part 4 还要返回一条最长子序列：为每个元素记下它前面那个元素的下标。

<details>
<summary>检查（可运行）</summary>

```python
import random
import re

# Examples from the statement
assert bouquet_total([5, 0, 2, 3, 1], [100, 90, 85, 75, 70]) == 935
assert bouquet_total([0, 0, 0], [5, 5, 5]) == 0
assert bouquet_total([7], [3]) == 21
assert bouquet_total([10 ** 9] * 6, [10 ** 4] * 6) == 10 ** 9 * 6 * 10 ** 4

assert simplify_quadratic("-x^2+12-5x+3x^2+x-20") == [2, -4, -8]
assert simplify_quadratic("x") == [0, 1, 0]
assert simplify_quadratic("-7") == [0, 0, -7]
assert simplify_quadratic("+x^2+2x^2-3x^2") == [0, 0, 0]
assert simplify_quadratic("0x^2+10x+1000000000") == [0, 10, 10 ** 9]

ex_grid = ["...#.", ".#.#.", "...#."]
assert shortest_route(ex_grid, (0, 0), (2, 2)) == "DDRR"
assert shortest_route(ex_grid, (0, 0), (0, 0)) == ""
assert shortest_route(ex_grid, (0, 0), (0, 4)) is None
assert shortest_route(["."], (0, 0), (0, 0)) == ""
assert shortest_route(["..", ".."], (1, 1), (0, 0)) == "LU"

assert longest_increasing([5, 1, 4, 4, 2, 6, 3, 7]) == 4
assert longest_increasing([3, 3, 3]) == 1
assert longest_increasing([-3, 2, -1, 2, 5, 5, 0, 8]) == 5
assert longest_increasing([9]) == 1

random.seed(0)


# Part 1: tie the bouquets one at a time
def bouquet_brute(quantities, stem_price):
    left = list(quantities)
    total = 0
    while any(left):
        k = sum(1 for q in left if q > 0)
        left = [q - 1 if q > 0 else 0 for q in left]
        total += k * stem_price[k - 1]
    return total


for _ in range(3000):
    m = random.randint(1, 6)
    quantities = [random.randint(0, 6) for _ in range(m)]
    stem_price = [random.randint(1, 20) for _ in range(m)]
    assert bouquet_total(quantities, stem_price) == bouquet_brute(quantities, stem_price)


# Part 2: evaluate the expression with Python's own arithmetic at x = 0, 1, -1 and solve for a, b, c
def simplify_brute(expression):
    code = re.sub(r"(\d)x", r"\1*x", expression).replace("^", "**")
    f0, f1, f_1 = (eval(code, {"x": x}) for x in (0, 1, -1))
    return [(f1 + f_1) // 2 - f0, (f1 - f_1) // 2, f0]


def random_expression():
    out = ""
    for t in range(random.randint(1, 6)):
        sign = random.choice("+-") if t > 0 or random.random() < 0.5 else ""
        number = random.choice(["", str(random.randint(0, 30)), str(random.randint(0, 10 ** 9))])
        power = random.choice(["", "x", "x^2"])
        out += sign + (number or "7" if power == "" else number) + power
    return out


for _ in range(5000):
    expression = random_expression()
    assert simplify_quadratic(expression) == simplify_brute(expression), expression
big = "+".join(["3x^2", "4x", "5"] * 10000)
assert simplify_quadratic(big) == [30000, 40000, 50000]


# Part 3: try every letter string of increasing length and keep the smallest that ends on the goal
def route_brute(grid, start, goal):
    rows, cols = len(grid), len(grid[0])
    step = {"D": (1, 0), "L": (0, -1), "R": (0, 1), "U": (-1, 0)}
    for length in range(rows * cols):
        found = []

        def walk(r, c, path):
            if len(path) == length:
                if (r, c) == goal:
                    found.append(path)
                return
            for letter, (dr, dc) in step.items():
                if 0 <= r + dr < rows and 0 <= c + dc < cols and grid[r + dr][c + dc] == ".":
                    walk(r + dr, c + dc, path + letter)

        walk(start[0], start[1], "")
        if found:
            return min(found)
    return None


for _ in range(1500):
    rows, cols = random.randint(1, 3), random.randint(1, 3)
    grid = ["".join(random.choice("..#") for _ in range(cols)) for _ in range(rows)]
    free = [(r, c) for r in range(rows) for c in range(cols) if grid[r][c] == "."]
    if free:
        start, goal = random.choice(free), random.choice(free)
        assert shortest_route(grid, start, goal) == route_brute(grid, start, goal), (grid, start, goal)
assert shortest_route(["." * 200] * 200, (0, 0), (199, 199)) == "D" * 199 + "R" * 199


# Part 4: look at every subsequence
def lis_brute(values):
    best = 0
    for mask in range(1 << len(values)):
        picked = [v for i, v in enumerate(values) if mask >> i & 1]
        if all(a < b for a, b in zip(picked, picked[1:])):
            best = max(best, len(picked))
    return best


for _ in range(2000):
    values = [random.randint(-5, 5) for _ in range(random.randint(1, 12))]
    assert longest_increasing(values) == lis_brute(values)
assert longest_increasing(list(range(10 ** 5))) == 10 ** 5
assert longest_increasing(list(range(10 ** 5, 0, -1))) == 1
assert longest_increasing([random.randint(-10 ** 9, 10 ** 9) for _ in range(10 ** 5)]) > 100
```

</details>

</details>
