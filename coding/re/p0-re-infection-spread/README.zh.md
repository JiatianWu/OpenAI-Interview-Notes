# 感染扩散（网格元胞自动机）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★★ | 中等 | SWE · MLE · RE · RS · EM | bfs, simulation, grid, brute-force, heap | 5 个部分 / 60 分钟 |
<!-- meta:end -->

## 题目

`grid` 是 $R$ 行的列表，每行是 $C$ 个整数的列表。`grid[r][c]` 是第 $r$ 行第 $c$ 列格子的状态，这个格子记作 $(r, c)$，行号和列号都从 0 开始。Part 1 里格子只有两种状态：`0` 表示*健康*（healthy），`1` 表示*已感染*（infected）；Part 2 和 Part 4 再各加一种状态。格子的*邻居*（neighbour）是和它共用一条边或一个角、并且在网格内的格子，所以每个格子最多有八个邻居。

时间以整天为单位推进，第 0 天就是输入的网格。第 $t + 1$ 天的网格只由第 $t$ 天的网格算出，下文把这次计算称为第 $t + 1$ 步。每一步里所有格子同时改变，这叫*同步更新*（synchronous update）。因此，第 $t + 1$ 天才被感染的格子，从第 $t + 1$ 天起才算作已感染的邻居，到第 $t + 2$ 步才第一次参与传播。

如果每个格子在第 $t$ 天的状态都和之后每一天相同，就说网格从第 $t$ 天起*稳定*（stable）。每个 Part 都要求返回*稳定日*（stable day），也就是满足条件的最小 $t$。它等于最后一个有格子改变状态的日子；如果没有任何格子改变过，就是 0。

本题共五个 Part，每个 Part 在前一个的基础上增加一条规则。

### Part 1 —— 阈值扩散

给定满足 $1 \le T \le 8$ 的整数 $T$，称为*感染阈值*（infection threshold）。健康格如果在第 $t$ 天至少有 $T$ 个已感染的邻居，就在第 $t + 1$ 天变为已感染。已感染的格子一直保持已感染。`days_until_stable(grid, T)` 返回稳定日。

```py
def days_until_stable(grid: list[list[int]], T: int) -> int:
    """grid[r][c] is 0 (healthy) or 1 (infected), from Part 2 on also 2 (immune); 1 <= T <= 8.
    Returns the stable day."""
```

例子：取 $T = 2$。第 0 天只有格子 $(1, 0)$ 和 $(1, 1)$ 有两个已感染的邻居 $(0, 0)$ 和 $(0, 1)$，所以第 1 天正好新增这两个格子；格子 $(2, 4)$ 单独一个，感染不了任何格子。最后两个格子 $(0, 4)$ 和 $(1, 4)$ 在第 4 天被感染，答案是 `4`。如果 $T = 1$，答案是 `2`。

```text
day 0        day 1        day 2        day 3        day 4
1 1 0 0 0    1 1 0 0 0    1 1 1 0 0    1 1 1 1 0    1 1 1 1 1
0 0 0 0 0    1 1 0 0 0    1 1 1 0 0    1 1 1 1 0    1 1 1 1 1
0 0 0 0 1    0 0 0 0 1    1 1 0 0 1    1 1 1 1 1    1 1 1 1 1
```

### Part 2 —— 免疫格

网格里还可以出现 `2`，表示*免疫*（immune）。免疫格的状态永远不变，也不算已感染的邻居。任务和 Part 1 相同；有些格子可能永远保持健康。

例子：取 $T = 2$，第 3 列的免疫格把第 4 列隔开了。格子 $(1, 4)$ 始终最多只有一个已感染的邻居 $(2, 4)$，所以 $(0, 4)$ 和 $(1, 4)$ 一直保持健康，答案是 `3`。

```text
day 0        day 1        day 2        day 3
1 1 0 2 0    1 1 0 2 0    1 1 1 2 0    1 1 1 2 0
0 0 0 2 0    1 1 0 2 0    1 1 1 2 0    1 1 1 2 0
0 0 0 2 1    0 0 0 2 1    1 1 0 2 1    1 1 1 2 1
```

### Part 3 —— D 天后康复

给定整数 $D \ge 1$。第 $t_0$ 天被感染的格子，在 $t_0, \dots, t_0 + D - 1$ 这 $D$ 天里是已感染的，从第 $t_0 + D$ 天起变为免疫；输入里已感染的格子取 $t_0 = 0$。所以在第 $t_0 + D$ 步里，这个格子仍然算作已感染：它先传播、再康复，恰好在 $D$ 步里参与传播。

输入网格里可以有 `0`、`1`、`2`。`days_until_recovered(grid, T, D)` 返回稳定日。已感染格之后一定还会再改变一次状态，所以稳定日就是第一个没有已感染格的日子。有些格子可能永远保持健康。

```py
def days_until_recovered(grid: list[list[int]], T: int, D: int) -> int:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1. Returns the stable day."""
```

例子：Part 1 的网格，取 $T = 2$、$`D = 1`$。第 1 步里，格子 $(0, 0)$ 和 $(0, 1)$ 感染 $(1, 0)$ 和 $(1, 1)$ 后康复，格子 $(2, 4)$ 没有感染任何格子就康复了。第 2 步里，格子 $(1, 0)$ 和 $(1, 1)$ 感染 $(2, 0)$ 和 $(2, 1)$，其他健康格都没有两个已感染的邻居。答案是 `3`，有八个格子一直保持健康。如果 $D = 2$，所有格子都会被感染，答案是 `6`。

```text
day 0        day 1        day 2        day 3
1 1 0 0 0    2 2 0 0 0    2 2 0 0 0    2 2 0 0 0
0 0 0 0 0    1 1 0 0 0    2 2 0 0 0    2 2 0 0 0
0 0 0 0 1    0 0 0 0 2    1 1 0 0 2    2 2 0 0 2
```

*变体*（variant）：另一种版本里，格子在第 $t_0 + D$ 步先康复、再传播，所以只在 $D - 1$ 步里参与传播。对 `[[1, 0]]` 取 $T = 1$、$`D = 1`$：这个格子在第 1 天康复，没有感染任何格子，答案是 `1`，最终网格是 `[[2, 0]]`。按上面的规则，$`(0, 1)`$ 在第 1 天被感染、第 2 天康复，答案是 `2`。

### Part 4 —— 死亡倒计时

给定整数 $K \ge 1$，称为*死亡阈值*（death threshold）；另外新增状态 `3`，表示*死亡*（dead）。死亡格的状态永远不变，也不算已感染的邻居。格子可以带有*死亡倒计时*（death countdown），每个格子的倒计时最多开始一次：

1. 第 $t + 1$ 步里，同时满足下面三个条件的格子在第 $t + 1$ 天开始倒计时：第 $t$ 天是健康或已感染的；还没有倒计时；第 $t$ 天至少有 $K$ 个已感染的邻居。和感染一样，这条规则只看第 $t$ 天，所以格子可以在同一步里既被感染又开始倒计时。
2. 倒计时在第 $s$ 天开始的格子，从第 $s + D$ 天起是死亡的，这里的 $D$ 就是 Part 3 的 $D$。这条规则优先于其他一切，当天本该发生的感染也不例外。
3. 在那天之前，倒计时不会带来任何可见的变化，但也永远不会撤销。带倒计时的健康格仍然可以被感染。带倒计时的已感染格不会康复：它一直保持已感染并继续传播，直到死亡。即使倒计时正好在它本该康复的那天开始，也是这样。

输入只包含 `0`、`1` 和 `2`。`simulate(grid, T, D, K)` 返回稳定日和那一天的死亡格个数。稳定日是第一个既没有已感染格、也没有进行中倒计时的日子。`K` 也可以是 `None`，表示没有倒计时，这时就是 Part 3。

```py
def simulate(grid: list[list[int]], T: int, D: int, K: int | None = None) -> tuple[int, int]:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1, and K >= 1, or None for no countdowns (Part 3).
    Returns (stable day, number of dead cells)."""
```

例子：取 $T = 3$、$`D = 2`$、$`K = 2`$，答案是 `(5, 8)`。

```text
day 0    day 1    day 2    day 3    day 4    day 5
1 1 0    1 1 0    1 1 0    1 1 1    3 3 3    3 3 3
0 0 0    0 1 0    1 1 1    3 3 3    3 3 3    3 3 3
0 0 1    0 0 1    0 0 2    0 1 2    0 3 2    3 3 2
```

- 第 1 步：格子 $(1, 1)$ 有三个已感染的邻居，被感染。格子 $(1, 0)$、$`(1, 1)`$ 和 $(1, 2)$ 至少有两个已感染的邻居，开始倒计时，所以它们在第 3 天死亡。
- 第 2 步：格子 $(1, 0)$ 和 $(1, 2)$ 有三个已感染的邻居，虽然倒计时已经在进行，仍然被感染。格子 $(0, 0)$、$`(0, 1)`$、$`(0, 2)`$ 和 $(2, 1)$ 有两个已感染的邻居，开始倒计时，所以它们在第 4 天死亡。格子 $(0, 0)$ 和 $(0, 1)$ 本该在第 2 天康复，但它们的倒计时正好在这一天开始，所以仍然是已感染。格子 $(2, 2)$ 康复。
- 第 3 步：格子 $(0, 2)$ 和 $(2, 1)$ 被感染，格子 $(2, 0)$ 有两个已感染的邻居，开始倒计时。中间一行死亡。
- 第 4 天：倒计时在第 2 天开始的四个格子死亡。第 5 天：格子 $(2, 0)$ 死亡，它从来没有被感染过。

*变体*：另一种理解是，死亡阈值只针对已感染格，并且只在格子被感染的那一刻检查：如果格子在被感染的那一步里至少有 $K$ 个已感染的邻居，它就会在本该康复的第 $t_0 + D$ 天死亡，而不是康复；健康格永远不会开始倒计时。这种理解通常假设 $K \ge T$。

### Part 5 —— 烧掉一整行或一整列

在第 0 天、第 1 步之前，可以*烧掉*（burn）网格的一整行或一整列，也可以什么都不烧；这个选择只做一次。被烧的行或列上的每个格子，不管输入里是什么状态，从第 0 天起都是死亡的：它既不算已感染，也不会被感染，并且计入死亡格。之后按 Part 4 的规则逐天推进。`min_deaths(grid, T, D, K)` 比较这 $R + C + 1$ 种选择在稳定日的死亡格个数（被烧的格子也算在内），返回最小值。

```py
def min_deaths(grid: list[list[int]], T: int, D: int, K: int) -> int:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1, K >= 1.
    Returns the fewest dead cells over burning nothing, one row or one column on day 0."""
```

例子：取 $T = D = K = 1$：

```text
0 0 0 0 1
0 0 1 0 0
0 0 0 0 1
```

什么都不烧，最后有 12 个死亡格。三个已感染格里有两个在第 4 列，但烧掉第 4 列要搭上 3 个格子，之后还会再死 11 个，一共 14 个。烧掉第 2 列也要搭上 3 个格子，同时去掉了感染源 $(1, 2)$。第 1 步里，感染源 $(0, 4)$ 和 $(2, 4)$ 感染了 $(0, 3)$、$`(1, 3)`$、$`(2, 3)`$ 和 $(1, 4)$，然后康复。这四个格子在第 0 天都有一个已感染的邻居，所以同时开始倒计时，在第 2 天死亡。被烧的那一列把感染挡在第 0、1 列之外。答案是 `7`：3 个被烧的格子，加上 4 个后来死亡的格子。

## 参考解答

<details>
<summary>展开参考解答</summary>

写代码之前先和面试官确认：邻居是八个还是四个；阈值是“至少 $T$ 个”还是“多于 $T$ 个”。另外有两条规则各有两种版本，两种版本的预期输出不同：

1. Part 3 中一步之内的顺序：格子在康复的那一步还传不传播（这里会传播，所以它在 $D$ 步里传播），还是先康复、只在 $D - 1$ 步里传播？`[[1, 0]]` 取 $T = D = 1$，这里的规则得到 `2`，先康复的规则得到 `1`。
2. Part 4 什么时候检查死亡阈值：是每天都对健康格和已感染格检查，倒计时从那天起算 $D$ 天，并且会阻止原定在倒计时第一天发生的康复（这里的做法）；还是只在格子被感染的那一刻检查，用死亡代替第 $t_0 + D$ 天的康复？还要问清是否 $K \ge T$。

对整个网格做最直接的逐天循环，每个 Part 都够快；Part 1–2 的扩散前沿只是优化，不是必需的。

### Part 1–2：带邻居计数的扩散前沿

每天把所有计数重算一遍，每天要 $O(R \cdot C)$；而一条由免疫格围成的蜿蜒走廊，可以让稳定日达到 $R \cdot C$ 的量级。我们改为给每个格子维护它的已感染邻居数。这里计数只增不减，并且只在有邻居被感染的那天增加，所以第 $t$ 天过后，只有第 $t$ 天新感染格子的邻居才可能达到 $T$；第 $t$ 天新感染的这批格子称为*扩散前沿*（frontier）。每个格子最多进入前沿一次，进入时更新它的八个邻居，所以时间和空间都是 $O(R \cdot C)$。$`T = 1`$ 时这就是多源 BFS（multi-source BFS），每天一层。计数每次只加一，最多只有一次等于 $T$，所以用等号判断，每个格子最多进入前沿一次，既不用复制网格，也不用做标记。免疫格永远不是健康格，不会进入前沿，所以 Part 2 不用改。

```python
HEALTHY, INFECTED, IMMUNE, DEAD = 0, 1, 2, 3
directions = [(-1, -1), (-1, 0), (-1, 1), (0, -1), (0, 1), (1, -1), (1, 0), (1, 1)]  # warning: diagonals too


def days_until_stable(grid: list[list[int]], T: int) -> int:
    """grid[r][c] is 0 (healthy) or 1 (infected), from Part 2 on also 2 (immune); 1 <= T <= 8.
    Returns the stable day."""
    if not grid or not grid[0]:
        return 0
    # we keep, for every cell, the number of its infected neighbours
    # a count goes up only on the day a neighbour is infected and never goes down here,
    # so after day t only the neighbours of the cells infected on day t (the frontier) can reach T
    rows, cols = len(grid), len(grid[0])
    n_infected_nb = [[0] * cols for _ in range(rows)]
    frontier = [(r, c) for r in range(rows) for c in range(cols) if grid[r][c] == INFECTED]
    day = 0
    while True:
        next_frontier = []  # the cells infected on day + 1
        for r, c in frontier:
            for dr, dc in directions:
                if 0 <= r+dr < rows and 0 <= c+dc < cols:
                    n_infected_nb[r+dr][c+dc] += 1
                    # warning: == T and not >= T, the count equals T only once, so the cell joins only once
                    if n_infected_nb[r+dr][c+dc] == T and grid[r+dr][c+dc] == HEALTHY:
                        next_frontier.append((r+dr, c+dc))
        if not next_frontier:
            return day
        frontier = next_frontier  # warning: they count for their neighbours only in the next round
        day += 1
```

### Part 3–4：逐天模拟

有了康复和死亡，计数也会减少，计时也变得重要，所以我们按题面逐天模拟。对每个已感染格记下它的感染日 $t_0$，对每个进行中的倒计时记下它的开始日 $s$。每天先数出所有格子的已感染邻居，再只根据当天的状态，决定哪些格子在下一天被感染、哪些开始倒计时。然后按这个顺序执行变化：新的倒计时、死亡（$`s + D`$ 是今天）、康复（$`t_0 + D`$ 是今天，并且没有倒计时）、感染。这个顺序实现的就是 Part 4 的规则 2 和规则 3。已感染格和进行中的倒计时都意味着之后还会有变化；两者都没有时，就不会再有任何变化，所以循环正好停在稳定日。

每天的代价是 $O(R \cdot C)$。新感染发生在连续的日子里（原因见下面的稀疏网格变体），最多 $R \cdot C$ 天；最后一次康复或死亡最多再晚 $D + 1$ 天，所以总共是 $O(R \cdot C \cdot (R \cdot C + D))$。Part 3 在 $T = 1$ 时有闭式解：格子被感染后的下一步，就会感染它所有健康的邻居，与 $D$ 无关，所以答案是 Part 2 的答案加上 $D$（没有已感染格时为 0）。$`T \ge 2`$ 时，过早的康复可能让感染停下来，例子里就是这样。

```python
def simulate(grid: list[list[int]], T: int, D: int, K: int | None = None) -> tuple[int, int]:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1, and K >= 1, or None for no countdowns (Part 3).
    Returns (stable day, number of dead cells)."""
    if not grid or not grid[0]:
        return 0, 0
    # we keep the infection day of every infected cell and the start day of every running countdown;
    # either one is a change still to come, and without both nothing can change any more,
    # so the stable day is the first day with no infected cell and no running countdown
    rows, cols = len(grid), len(grid[0])
    state = [row[:] for row in grid]  # we copy the grid
    # warning: the cells infected in the input have infection day 0, so they recover on day D
    infected_day = {(r, c): 0 for r in range(rows) for c in range(cols) if grid[r][c] == INFECTED}
    countdown_day = {}
    day = n_dead = 0
    while infected_day or countdown_day:
        # first we count the infected neighbours of every cell on this day
        n_infected_nb = [[0] * cols for _ in range(rows)]
        for r, c in infected_day:
            for dr, dc in directions:
                if 0 <= r+dr < rows and 0 <= c+dc < cols:
                    n_infected_nb[r+dr][c+dc] += 1
        # then we decide from this day alone, warning: before any state below is changed
        to_infect = [(r, c) for r in range(rows) for c in range(cols)
                     if state[r][c] == HEALTHY and n_infected_nb[r][c] >= T]
        to_doom = [] if K is None else [(r, c) for r in range(rows) for c in range(cols)
                                        if state[r][c] in (HEALTHY, INFECTED) and (r, c) not in countdown_day
                                        and n_infected_nb[r][c] >= K]
        day += 1
        for cell in to_doom:
            countdown_day[cell] = day  # warning: before the recoveries, a countdown blocks a recovery due today
        # then some cells die
        for cell in [cell for cell, start in countdown_day.items() if start + D == day]:
            state[cell[0]][cell[1]] = DEAD
            n_dead += 1
            del countdown_day[cell]
            infected_day.pop(cell, None)  # an infected cell with a countdown stays infected until it dies
        # then some cells recover
        for cell in [cell for cell, start in infected_day.items() if start + D == day and cell not in countdown_day]:
            state[cell[0]][cell[1]] = IMMUNE
            del infected_day[cell]
        # then some cells are infected
        for r, c in to_infect:
            if state[r][c] == HEALTHY:  # warning: a cell whose countdown ended today is dead, not infected
                state[r][c] = INFECTED
                infected_day[(r, c)] = day
    return day, n_dead


def days_until_recovered(grid: list[list[int]], T: int, D: int) -> int:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1. Returns the stable day."""
    return simulate(grid, T, D)[0]  # Part 3 is Part 4 without countdowns
```

### Part 5：尝试每一种烧法

烧掉一行或一列，会改变之后哪些格子被感染、什么时候被感染；在第 0 天给各行各列算出的任何分数，都预测不了这些变化。最直接的贪心（greedy）是烧掉已感染格最多的那一行或那一列，但它在例子上就失败了：第 4 列有两个感染源，可是留下的感染源 $(1, 2)$ 仍然能传到每一列；而烧掉第 2 列，既去掉了这个感染源，又把左半边隔开了。所以我们尝试全部 $R + C + 1$ 种选择：每种选择都复制一份网格，把被烧的行或列设为死亡，再运行一次 `simulate`。代价是 Part 4 的 $R + C + 1$ 倍，在小网格上也就是几十次运行。

```python
def min_deaths(grid: list[list[int]], T: int, D: int, K: int) -> int:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1, K >= 1.
    Returns the fewest dead cells over burning nothing, one row or one column on day 0."""
    if not grid or not grid[0]:
        return 0
    # a burn changes everything that follows, so we try all R + C + 1 choices and simulate each one
    # simulate() never counts or changes a dead input cell, so a burnt line is just DEAD in a copy
    rows, cols = len(grid), len(grid[0])
    lines = [[(r, c) for c in range(cols)] for r in range(rows)] + [[(r, c) for r in range(rows)] for c in range(cols)]
    ans = simulate(grid, T, D, K)[1]  # burn nothing
    for line in lines:
        burnt = [row[:] for row in grid]  # we copy the grid
        for r, c in line:
            burnt[r][c] = DEAD  # warning: a burnt cell counts as a death whatever it was, immune included
        # warning: simulate() counts only the cells that die during the run, so we add the burnt ones
        ans = min(ans, len(line) + simulate(burnt, T, D, K)[1])
    return ans
```

### 变体：稀疏网格

这次不给网格，而是用列表 `cells` 给出格子：每个存在的格子对应一个三元组 `(r, c, state)`，`state` 是 `0`、`1` 或 `2`。坐标是互不相同的整数对，范围是有符号 32 位整数，也就是 $-2^{31} \le r, c < 2^{31}$。没有列出的位置上没有格子：那里永远不会被感染，也从不算作邻居。格子最多 $10^5$ 个，$`D`$ 最大是 $10^9$。规则和返回值与 Part 4 相同。

```py
def simulate_sparse(cells: list[tuple[int, int, int]], T: int, D: int, K: int | None = None) -> tuple[int, int]:
    """cells holds (r, c, state) for every cell that exists, state 0, 1 or 2; at most 10**5 cells,
    coordinates in [-2**31, 2**31), 1 <= T <= 8, 1 <= D <= 10**9, K as in simulate().
    Returns (stable day, number of dead cells)."""
```

例子：记 $M = 2^{31} - 1$，取 $T = 1$、$`D = 10^9`$：

```text
cells = [(M - 2, -M - 1, 1), (M - 1, -M, 0), (M, -M, 0), (0, 0, 0)]
```

第二个格子是第一个格子的对角邻居，在第 1 天被感染。第三个格子在第二个格子正下方，在第 2 天被感染。最后一个格子没有邻居。三个被感染的格子分别在第 $10^9$、$`10^9 + 1`$ 和 $10^9 + 2$ 天康复，所以答案是 `(1000000002, 0)`。如果 $K = 2$，第二个格子在第 2 天有两个已感染的邻居，于是第 3 天开始倒计时，第 $10^9 + 3$ 天死亡而不是康复；答案是 `(1000000003, 1)`。

覆盖包围盒的网格最多有 $2^{64}$ 个位置，稳定日也可能超过 $10^9$，所以既不能建网格，也不能逐天循环。状态改存在以 $(r, c)$ 为键的字典里；字典里没有的位置，表现和免疫格完全一样。下面两个事实让工作量只取决于变化的次数：

1. 健康格如果在第 $t - 1$ 天至少有 $T$ 个已感染的邻居，就会在第 $t$ 天被感染。所以，如果一个格子第 $t$ 天仍然健康，并且第 $t$ 天至少有 $T$ 个已感染的邻居，那么它一定在第 $t$ 天新增了已感染的邻居：有邻居在第 $t$ 天被感染。倒计时同理，因为第 $t$ 天健康或已感染的格子，第 $t - 1$ 天也是健康或已感染的。因此，第 $t + 1$ 步的所有新感染和新倒计时，都出现在第 $t$ 天新感染格子的邻居之中。
2. 其余的变化都能提前知道：第 $t_0 + D$ 天康复（除非这个格子有倒计时），第 $s + D$ 天死亡。

我们把还没发生的变化作为事件（event）`(day, kind, r, c)` 放进最小堆（min-heap）。每次直接跳到下一个有事件的日子，执行当天的全部事件，然后只检查当天新感染格子的邻居。格子有倒计时时，跳过它的康复事件；格子已经不再健康时，跳过它的感染事件，比如被压入两次的格子，或者倒计时当天结束的格子（同一天里死亡事件排在前面）。每个格子最多压入一次康复、一次死亡和八次感染，所以对 $n$ 个格子，运行时间是 $O(n \log n)$，空间是 $O(n)$，与 $D$ 和坐标无关。最后一个真正改变了格子的事件，它所在的那一天就是稳定日。

```python
import heapq

DIE, RECOVER, INFECT = 0, 1, 2  # event kinds, warning: in this order, a death comes first on its day


def simulate_sparse(cells: list[tuple[int, int, int]], T: int, D: int, K: int | None = None) -> tuple[int, int]:
    """cells holds (r, c, state) for every cell that exists, state 0, 1 or 2; at most 10**5 cells,
    coordinates in [-2**31, 2**31), 1 <= T <= 8, 1 <= D <= 10**9, K as in simulate().
    Returns (stable day, number of dead cells)."""
    # we keep the changes still to come in a heap keyed by day and jump from one such day to the next
    # a threshold can only be reached by a neighbour of a cell infected that day,
    # so after the events of a day we look at those neighbours and at nothing else
    state = {(r, c): s for r, c, s in cells}  # warning: in Java or C++ use 64-bit keys, r+dr can overflow
    n_infected_nb = dict.fromkeys(state, 0)
    doomed = set()  # the cells with a countdown
    events = []
    newly_infected = [cell for cell, s in state.items() if s == INFECTED]  # infected on day 0
    day = stable_day = n_dead = 0
    while True:
        # first the cells infected today count for their neighbours and are due to recover D days later
        for r, c in newly_infected:
            heapq.heappush(events, (day + D, RECOVER, r, c))
            for dr, dc in directions:
                if (r+dr, c+dc) in state:  # warning: an unlisted position holds no cell
                    n_infected_nb[(r+dr, c+dc)] += 1
        # then their neighbours, the only cells whose count went up, may change tomorrow
        for r, c in newly_infected:
            for dr, dc in directions:
                cell = (r+dr, c+dc)
                if cell not in state:
                    continue
                if state[cell] == HEALTHY and n_infected_nb[cell] >= T:
                    heapq.heappush(events, (day + 1, INFECT, r+dr, c+dc))  # a duplicate is skipped later
                if (K is not None and state[cell] in (HEALTHY, INFECTED) and cell not in doomed
                        and n_infected_nb[cell] >= K):
                    doomed.add(cell)  # its countdown starts tomorrow
                    heapq.heappush(events, (day + 1 + D, DIE, r+dr, c+dc))
        if not events:
            return stable_day, n_dead
        # then we jump to the next day that has events and apply all of them
        day = events[0][0]
        newly_infected = []
        while events and events[0][0] == day:
            _, kind, r, c = heapq.heappop(events)
            was_infected = state[(r, c)] == INFECTED
            if kind == DIE:
                state[(r, c)] = DEAD
                n_dead += 1
            elif kind == RECOVER and (r, c) not in doomed:  # warning: a countdown cancels the recovery
                state[(r, c)] = IMMUNE
            elif kind == INFECT and state[(r, c)] == HEALTHY:  # not if its countdown ended today
                state[(r, c)] = INFECTED
                newly_infected.append((r, c))
            else:
                continue  # a cancelled or duplicate event changes nothing
            stable_day = day
            if was_infected:  # it stops counting for its neighbours
                for dr, dc in directions:
                    if (r+dr, c+dc) in state:
                        n_infected_nb[(r+dr, c+dc)] -= 1
```

### 追问

- 四个邻居、阈值为 1、不康复，答案是第一个没有健康格的日子；如果有健康格永远不会被感染，返回 −1。做法是把 Part 1–2 的多源 BFS 换成四个方向，再数一下健康格，找出被免疫格隔开的那些（见下面的 `days_until_all_infected`）。
- Part 5 改成允许候选人任选第 $b$ 天再烧：先不烧模拟一遍，保存每一天的网格和计时，再从每一天出发，尝试 $R + C$ 种烧法。
- 用字符代替整数（`.`、`X`、`I`）：读入时转换，核心逻辑保持用数字。
- 一天的邻居计数，就是已感染格的 mask 与一个 $3 \times 3$ 卷积核的二维卷积，卷积核中心为 0、其余为 1；这样可以把 Part 3–4 的逐天循环向量化。
- 网格大到一台机器放不下：切成若干块，每天结束后相邻块交换边界。

```python
directions4 = [(-1, 0), (1, 0), (0, -1), (0, 1)]


def days_until_all_infected(grid: list[list[int]]) -> int:
    """Four neighbours, threshold 1, no recovery. Returns the first day with no healthy cell, or -1."""
    if not grid or not grid[0]:
        return 0
    rows, cols = len(grid), len(grid[0])
    state = [row[:] for row in grid]  # we copy the grid
    frontier = [(r, c) for r in range(rows) for c in range(cols) if grid[r][c] == INFECTED]
    n_healthy = sum(row.count(HEALTHY) for row in grid)
    day = 0
    while frontier and n_healthy > 0:
        day += 1
        next_frontier = []
        for r, c in frontier:  # one BFS level is one day
            for dr, dc in directions4:
                if 0 <= r+dr < rows and 0 <= c+dc < cols and state[r+dr][c+dc] == HEALTHY:
                    state[r+dr][c+dc] = INFECTED
                    n_healthy -= 1
                    next_frontier.append((r+dr, c+dc))
        frontier = next_frontier
    return day if n_healthy == 0 else -1  # warning: healthy cells walled off by immune cells give -1
```

<details>
<summary>验证代码（可运行）</summary>

```python
import random


def naive(grid, T, D=None, K=None, nbrs=None):
    """Straight from the statement: the state of a cell on day t follows from its infection day and its
    countdown day; we run well past the last possible change and take the last day the grid changed."""
    rows, cols = len(grid), len(grid[0])
    nbrs = nbrs or [(dr, dc) for dr in (-1, 0, 1) for dc in (-1, 0, 1) if (dr, dc) != (0, 0)]
    length = float("inf") if D is None else D  # Parts 1-2: nobody recovers
    infected_on = {(r, c): 0 for r in range(rows) for c in range(cols) if grid[r][c] == INFECTED}
    doomed_on = {}

    def state_on(cell, t):
        if cell in doomed_on and t >= doomed_on[cell] + length:
            return DEAD
        if cell in infected_on and (cell in doomed_on or t < infected_on[cell] + length):
            return INFECTED
        if cell in infected_on:
            return IMMUNE
        return grid[cell[0]][cell[1]]

    history = []
    for t in range(2 * (rows * cols + (0 if D is None else D)) + 5):
        today = [[state_on((r, c), t) for c in range(cols)] for r in range(rows)]
        history.append(today)
        for r in range(rows):
            for c in range(cols):
                n = sum(today[r + dr][c + dc] == INFECTED for dr, dc in nbrs
                        if 0 <= r + dr < rows and 0 <= c + dc < cols)
                if today[r][c] == HEALTHY and n >= T:
                    infected_on[(r, c)] = t + 1
                if K is not None and today[r][c] in (HEALTHY, INFECTED) and (r, c) not in doomed_on and n >= K:
                    doomed_on[(r, c)] = t + 1
    stable = max((t for t in range(1, len(history)) if history[t] != history[t - 1]), default=0)
    assert stable < len(history) // 2  # the horizon was long enough
    return stable, sum(row.count(DEAD) for row in history[-1]), history[-1]


A = [[1, 1, 0, 0, 0],
     [0, 0, 0, 0, 0],
     [0, 0, 0, 0, 1]]
B = [[1, 1, 0, 2, 0],
     [0, 0, 0, 2, 0],
     [0, 0, 0, 2, 1]]
F = [[1, 1, 0],
     [0, 0, 0],
     [0, 0, 1]]
M = 2**31 - 1
S = [(M - 2, -M - 1, 1), (M - 1, -M, 0), (M, -M, 0), (0, 0, 0)]

# Parts 1-2: the examples of the statement and the edge cases
assert days_until_stable(A, 2) == 4 and days_until_stable(A, 1) == 2
assert days_until_stable(B, 2) == 3 and naive(B, 2)[2][1][4] == HEALTHY
assert days_until_stable([[1, 0], [0, 0]], 2) == 0    # one infected cell never reaches a threshold of two
assert days_until_stable([[0, 2]], 1) == 0 and days_until_stable([], 1) == 0

# Part 3: the example, and T = 1 is Part 2 plus D because a cell infects on the step after its infection
assert days_until_recovered(A, 2, 1) == 3 and days_until_recovered(A, 2, 2) == 6
assert sum(row.count(HEALTHY) for row in naive(A, 2, 1)[2]) == 8
assert all(days_until_recovered(B, 1, D) == days_until_stable(B, 1) + D for D in range(1, 6))
assert days_until_recovered([[0, 2]], 1, 3) == 0

# Part 4: the traced example; then a healthy cell that dies uninfected next to two that never recover
assert simulate(F, 3, 2, 2) == (5, 8)
assert simulate([[1, 1, 0, 0]], 2, 2, 1) == (3, 3)
assert simulate(F, 3, 2) == (days_until_recovered(F, 3, 2), 0)

# sparse variant: the example, an empty list, and a long diagonal chain near the corner of the 32-bit range
assert simulate_sparse(S, 1, 10**9) == (10**9 + 2, 0)
assert simulate_sparse(S, 1, 10**9, 2) == (10**9 + 3, 1)
assert simulate_sparse([], 1, 5) == (0, 0)
n = 10**5
chain = [(M - i, -M - 1 + i, INFECTED if i == 0 else HEALTHY) for i in range(n)]
assert simulate_sparse(chain, 1, 10**9) == (n - 1 + 10**9, 0)    # cell i is infected on day i
assert simulate_sparse(chain, 1, 10**9, 1) == (n - 1 + 10**9, n)  # every cell, the first one included, dies

# random grids against the naive version; None marks a position without a cell, an immune cell in a grid
rng = random.Random(0)
for _ in range(1000):
    rows, cols = rng.randint(1, 5), rng.randint(1, 5)
    g = [[rng.choice([HEALTHY] * 5 + [INFECTED] * 2 + [IMMUNE, None]) for _ in range(cols)] for _ in range(rows)]
    dense = [[IMMUNE if v is None else v for v in row] for row in g]
    cells = [(r - 2**31, c + 2**31 - cols, v) for r, row in enumerate(g) for c, v in enumerate(row) if v is not None]
    T, D, K = rng.choice([1, 1, 2, 2, 3, 4, 8]), rng.randint(1, 4), rng.choice([None, 1, 2, 3, 4, 8])
    assert days_until_stable(dense, T) == naive(dense, T)[0]
    expected = naive(dense, T, D, K)[:2]
    assert simulate(dense, T, D, K) == expected
    assert simulate_sparse(cells, T, D, K) == expected
    # a huge D only moves the end: with D above the number of cells nothing ends before the infection stops
    d_big = rows * cols + 1
    day, n_dead = naive(dense, T, d_big, K)[:2]
    assert simulate_sparse(cells, T, 10**9, K) == (day - d_big + 10**9 if day else 0, n_dead)

# follow-up: four neighbours
assert days_until_all_infected([[1, 0, 0, 0], [0, 0, 0, 0], [0, 0, 0, 1]]) == 2
assert days_until_all_infected([[1, 2, 0], [0, 2, 0], [0, 0, 0]]) == 6
assert days_until_all_infected([[1, 2, 0], [2, 2, 0]]) == -1
assert days_until_all_infected([]) == 0 and days_until_all_infected([[2, 2]]) == 0

# Part 5: the example, where the greedy line (column 4, most infected) is worse than burning nothing
E = [[0, 0, 0, 0, 1],
     [0, 0, 1, 0, 0],
     [0, 0, 0, 0, 1]]
assert simulate(E, 1, 1, 1)[1] == 12
assert 3 + simulate([row[:4] + [DEAD] for row in E], 1, 1, 1)[1] == 14              # column 4
assert 3 + simulate([row[:2] + [DEAD] + row[3:] for row in E], 1, 1, 1)[1] == 7     # column 2
assert min_deaths(E, 1, 1, 1) == 7
assert min_deaths([[1]], 1, 1, 1) == 0 and min_deaths([[0, 0], [0, 0]], 1, 2, 1) == 0  # burning nothing is best
assert min_deaths([[2, 2, 2]], 1, 1, 1) == 0    # a burnt immune cell would still count
# Part 3 order: the rule used here on the small case that tells the two orders apart
assert days_until_recovered([[1, 0]], 1, 1) == 2 and naive([[1, 0]], 1, 1)[2] == [[2, 2]]

# random grids: four neighbours, and min_deaths against every burn run through the naive version

for _ in range(300):
    rows, cols = rng.randint(1, 4), rng.randint(1, 4)
    g = [[rng.choice([HEALTHY] * 4 + [INFECTED] * 2 + [IMMUNE]) for _ in range(cols)] for _ in range(rows)]
    day, _, final = naive(g, 1, nbrs=directions4)
    assert days_until_all_infected(g) == (day if all(HEALTHY not in row for row in final) else -1)
    T, D, K = rng.choice([1, 2]), rng.randint(1, 3), rng.choice([1, 2, 3])
    burns = [[(r, c) for c in range(cols)] for r in range(rows)] + [[(r, c) for r in range(rows)] for c in range(cols)]
    options = [naive(g, T, D, K)[1]]
    for line in burns:
        burnt = [[DEAD if (r, c) in line else v for c, v in enumerate(row)] for r, row in enumerate(g)]
        options.append(naive(burnt, T, D, K)[1])  # the naive count of dead cells includes the burnt ones
    assert min_deaths(g, T, D, K) == min(options)
```

</details>

</details>
