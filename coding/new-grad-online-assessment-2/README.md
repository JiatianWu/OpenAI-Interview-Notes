# New-Grad Online Assessment 2

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Online assessment | ★★☆☆☆ | Medium | SWE | counting, parsing, bfs, dp | 4 independent parts |
<!-- meta:end -->

## Problem

Four independent problems, each auto-graded against hidden tests; no part builds on another. Solve each as a
function with the stated signature.

### Part 1 — Bouquet Pricing

A florist stocks `m` varieties of flower. An order is given as `quantities`, where `quantities[i]` is the number
of stems of variety `i` in the order. The florist ties the order into *bouquets* by repeating one step for as long
as any stem is left: take one stem of every variety that still has a stem left, and tie those stems into one
bouquet. A bouquet therefore holds at most one stem of each variety, and a bouquet of `k` stems holds `k` different
varieties.

A bouquet of `k` stems is sold at `stem_price[k - 1]` cents per stem, so it costs `k * stem_price[k - 1]` cents.
Return the total price of all bouquets of the order, in cents.

```py
def bouquet_total(quantities: list[int], stem_price: list[int]) -> int:
    """1 <= len(quantities) == len(stem_price) <= 6, 0 <= quantities[i] <= 10**9, 1 <= stem_price[k] <= 10**4.
    Returns the total price, in cents, of the bouquets tied from the order."""
```

Example: `quantities = [5, 0, 2, 3, 1]`, `stem_price = [100, 90, 85, 75, 70]`; varieties are numbered from 0.

```text
bouquet 1   varieties 0, 2, 3, 4   4 stems * 75  = 300   left [4, 0, 1, 2, 0]
bouquet 2   varieties 0, 2, 3      3 stems * 85  = 255   left [3, 0, 0, 1, 0]
bouquet 3   varieties 0, 3         2 stems * 90  = 180   left [2, 0, 0, 0, 0]
bouquet 4   variety 0              1 stem  * 100 = 100   left [1, 0, 0, 0, 0]
bouquet 5   variety 0              1 stem  * 100 = 100   left [0, 0, 0, 0, 0]
bouquet_total([5, 0, 2, 3, 1], [100, 90, 85, 75, 70]) == 935
```

### Part 2 — Simplify a Quadratic Expression

A *quadratic expression* in the variable `x` is a string without spaces, written by the grammar below, where
`[ ]` marks an optional item and `{ }` an item repeated zero or more times.

```text
expression = [sign] term { sign term }
sign       = "+" | "-"
term       = number | [number] "x" | [number] "x^2"
number     = one or more decimal digits
```

A term made of a number alone is a *constant*, a term with `x` is *linear* and a term with `x^2` is *quadratic*.
The *coefficient* of a term is its sign times its number, where a linear or quadratic term written without a number
has the number 1. Return `[a, b, c]` such that the expression equals `a*x^2 + b*x + c` for every `x`: `a`, `b` and `c`
are the sums of the coefficients of the quadratic, the linear and the constant terms.

```py
def simplify_quadratic(expression: str) -> list[int]:
    """1 <= len(expression) <= 10**5; the expression follows the grammar; every number is at most 10**9.
    Returns [a, b, c] with expression == a*x^2 + b*x + c."""
```

Example: `"-x^2+12-5x+3x^2+x-20"` gives `[2, -4, -8]`: the quadratic coefficients are `-1` and `3`, the linear ones
`-5` and `1`, the constants `12` and `-20`.

### Part 3 — Shortest Route on a Grid

A *grid* is a list of equal-length strings; the character at row `r`, column `c` is `.` if the cell `(r, c)` is
free and `#` if it is blocked. A robot moves one cell per step, and a step is one of four letters: `D` to `(r + 1, c)`,
`L` to `(r, c - 1)`, `R` to `(r, c + 1)` and `U` to `(r - 1, c)`. It may only move to a cell inside the grid that is
free. A *route* from `start` to `goal` is the string of the letters of its steps, in order.

Return a shortest route from `start` to `goal`, that is, one with the fewest steps. If several shortest routes
exist, return the one that comes first alphabetically (compare letter by letter; `D < L < R < U`). If `start` equals
`goal`, the route is the empty string; if no route exists, return `None`.

```py
def shortest_route(grid: list[str], start: tuple[int, int], goal: tuple[int, int]) -> str | None:
    """1 <= len(grid) <= 200, 1 <= len(grid[0]) <= 200; start and goal are free cells.
    Returns the alphabetically smallest of the shortest routes, or None if goal cannot be reached."""
```

Example: `grid = ["...#.", ".#.#.", "...#."]`.

```text
shortest_route(grid, (0, 0), (2, 2)) == "DDRR"   the shortest routes are DDRR and RRDD; D < R
shortest_route(grid, (0, 0), (0, 0)) == ""       start equals goal
shortest_route(grid, (0, 0), (0, 4)) is None     the blocked column 3 separates the grid
```

### Part 4 — Longest Strictly Increasing Subsequence

A *subsequence* of a list is obtained by deleting zero or more elements and keeping the others in their original
order. It is *strictly increasing* if every element is larger than the one before it, so equal neighbours are not
allowed. Return the largest length of a strictly increasing subsequence of `values`.

```py
def longest_increasing(values: list[int]) -> int:
    """1 <= len(values) <= 10**5, -10**9 <= values[i] <= 10**9. Returns the length of a longest
    strictly increasing subsequence."""
```

Example: `longest_increasing([5, 1, 4, 4, 2, 6, 3, 7]) == 4`, for instance with the subsequence `1, 4, 6, 7`. The two
4s cannot both be used, and no subsequence of length 5 exists.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding, part by part: in Part 1, that the price per stem depends on the number of stems in
the bouquet, not on the variety; in Part 2, that a term without a number has coefficient 1 and that the first term
may have no sign; in Part 3, that the tie between shortest routes is broken letter by letter from the first step,
and what is returned when the goal is unreachable; in Part 4, that equal values do not extend a subsequence.

### Part 1

Sort the quantities in decreasing order, `q_1 >= q_2 >= ... >= q_m`, and put `q_{m+1} = 0`. In round `t` the
florist takes a stem from every variety that has at least `t` stems, so the bouquet of round `t` has at least `k`
stems exactly when `q_k >= t`. Hence `q_k` bouquets have at least `k` stems, and `q_k - q_{k+1}` bouquets have
exactly `k`. The total is

```text
sum over k of (q_k - q_{k+1}) * k * stem_price[k-1]
```

and it takes O(m log m) time however large the quantities are, where simulating the rounds one by one would need up
to 10^9 of them.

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

One left-to-right scan is enough, since the grammar tells where each term ends: a term is an optional sign, an
optional run of digits, and an optional `x` that may be followed by `^2`. The number of `x` factors is the power of
the term, and the coefficient is added to the entry of that power. The scan takes O(n) time.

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

All moves cost one step, so breadth-first search finds distances. Moves can be undone (`D` by `U`, `L` by `R`, and
both cells are free), so the distance from a cell to the goal equals the distance from the goal to the cell, and one
search *from the goal* gives `dist[r][c]` for every cell. Every shortest route from a cell `u` has `dist[u]` steps
and the first step of such a route leads to a neighbour `v` with `dist[v] = dist[u] - 1`; conversely every such
neighbour starts a shortest route. All such routes have the same length, so the alphabetically smallest is decided
letter by letter: from `start`, repeatedly take the alphabetically smallest letter whose neighbour is one step
closer to the goal. The time is `O(rows * cols)`.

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

Let `tails[k]` be the smallest possible last element of a strictly increasing subsequence of length `k + 1` among the
elements seen so far. Then `tails` is strictly increasing: dropping the last element of a subsequence of length
`k + 2` leaves one of length `k + 1` with a smaller end. A new value `v` can extend a subsequence of length `k` exactly
when `tails[k - 1] < v`, so the longest one it extends corresponds to the number `k` of entries below `v`; it then
becomes the new `tails[k]`, either replacing the first entry that is `>= v` or, when there is none, extending
`tails`. The answer is the final length of `tails`. The time is O(n log n).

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

### Follow-ups

- Part 1 with `m` up to 10^5 varieties: the same formula after sorting, still O(m log m).
- Part 2 with parentheses, or with a product of two linear factors such as `(2x+1)(x-3)`: parse recursively and keep the coefficients as a list indexed by power.
- Part 3 with steps of different costs: Dijkstra's algorithm in place of the breadth-first search, with the same forward walk.
- Part 4 returning one longest subsequence as well: store, for every element, the index of the element before it.

<details>
<summary>Checks (runnable)</summary>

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
