# 感染扩散（网格元胞自动机）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★★ | 中等 | SWE · MLE · RE · RS · EM | bfs, simulation, grid, brute-force, heap | 5 个部分 / 60 分钟 |
<!-- meta:end -->

## 题目

`grid` 是 $R$ 行的列表，每行是 $C$ 个整数的列表。`grid[r][c]` 是第 $r$ 行第 $c$ 列格子的状态，这个格子记作 $(r, c)$，行号和列号都从 0 开始。Part 1 里格子只有两种状态：`0` 表示*健康*（healthy），`1` 表示*已感染*（infected）；Part 2 和 Part 4 再各加一种状态。格子的*邻居*（neighbour）是和它共用一条边或一个角、并且在网格内的格子，所以每个格子最多有八个邻居。

时间以整天为单位推进，第 0 天就是输入的网格。第 $t + 1$ 天的网格只由第 $t$ 天的网格算出，并且所有格子同时更新，这叫*同步更新*（synchronous update）。因此，第 $t + 1$ 天才被感染的格子，从第 $t + 1$ 天起才算作已感染的邻居，在从第 $t + 1$ 天推进到第 $t + 2$ 天这一步才第一次参与传播。

如果每个格子在第 $t$ 天的状态都和之后每一天相同，就说网格从第 $t$ 天起*稳定*（stable）。每个 Part 都要求返回*稳定日*（stable day），也就是满足条件的最小 $t$。它等于最后一个有格子改变状态的日子；如果没有任何格子改变过，就是 0。

本题共五个 Part，每个 Part 在前一个的基础上增加一条规则。

<details>
<summary>English Original</summary>

`grid` is a list of $R$ rows, each a list of $C$ integers. `grid[r][c]` is the state of the cell in row
$r$ and column $c$, written $(r, c)$, with rows and columns numbered from 0. In Part 1 a cell is either
`0`, *healthy*, or `1`, *infected*; Parts 2 and 4 add two more states. The *neighbours* of a cell are the
cells that share a side or a corner with it and lie inside the grid, so a cell has at most eight
neighbours.

Time advances in whole days, and day 0 is the input grid. The grid of day $t + 1$ is computed from the
grid of day $t$ alone, and all cells change at the same time (*synchronous update*). A cell that becomes
infected on day $t + 1$ therefore counts as an infected neighbour only from day $t + 1$ on, and first
takes part in the step from day $t + 1$ to day $t + 2$.

The grid is *stable* from day $t$ on if every cell has the same state on day $t$ as on every later day.
Every part asks for the *stable day*, the smallest such $t$. It is the last day on which some cell
changed state, or 0 if no cell ever changes.

The problem has five parts, and each part adds a rule to the previous one.

</details>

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

<details>
<summary>English Original</summary>

An integer $T$ with $1 \le T \le 8$ is given, the *infection threshold*. A healthy cell becomes infected
on day $t + 1$ if at least $T$ of its neighbours are infected on day $t$. Infected cells stay infected.
Return the stable day.

Example with $T = 2$. On day 0 only $(1, 0)$ and $(1, 1)$ have two infected neighbours, $(0, 0)$ and
$(0, 1)$, so day 1 adds exactly these two; $(2, 4)$ alone infects nobody. The last two cells, $(0, 4)$
and $(1, 4)$, are infected on day 4, and the answer is `4`. With $T = 1$ the answer is `2`.

```text
day 0        day 1        day 2        day 3        day 4
1 1 0 0 0    1 1 0 0 0    1 1 1 0 0    1 1 1 1 0    1 1 1 1 1
0 0 0 0 0    1 1 0 0 0    1 1 1 0 0    1 1 1 1 0    1 1 1 1 1
0 0 0 0 1    0 0 0 0 1    1 1 0 0 1    1 1 1 1 1    1 1 1 1 1
```

</details>

### Part 2 —— 免疫格

网格里还可以出现 `2`，表示*免疫*（immune）。免疫格的状态永远不变，也不算已感染的邻居。任务和 Part 1 相同；有些格子可能永远保持健康。

例子：取 $T = 2$，第 3 列的免疫格把第 4 列隔开了。格子 $(1, 4)$ 始终最多只有一个已感染的邻居 $(2, 4)$，所以 $(0, 4)$ 和 $(1, 4)$ 一直保持健康，答案是 `3`。

```text
day 0        day 1        day 2        day 3
1 1 0 2 0    1 1 0 2 0    1 1 1 2 0    1 1 1 2 0
0 0 0 2 0    1 1 0 2 0    1 1 1 2 0    1 1 1 2 0
0 0 0 2 1    0 0 0 2 1    1 1 0 2 1    1 1 1 2 1
```

<details>
<summary>English Original</summary>

The grid may also contain `2`, which means *immune*. An immune cell never changes state and does not
count as an infected neighbour. The task is the same as in Part 1, and cells may stay healthy forever.

Example with $T = 2$: the immune cells of column 3 cut column 4 off. $(1, 4)$ never has more than one
infected neighbour, $(2, 4)$, so $(0, 4)$ and $(1, 4)$ stay healthy, and the answer is `3`.

```text
day 0        day 1        day 2        day 3
1 1 0 2 0    1 1 0 2 0    1 1 1 2 0    1 1 1 2 0
0 0 0 2 0    1 1 0 2 0    1 1 1 2 0    1 1 1 2 0
0 0 0 2 1    0 0 0 2 1    1 1 0 2 1    1 1 1 2 1
```

</details>

### Part 3 —— D 天后康复

给定整数 $D \ge 1$。第 $t_0$ 天被感染的格子，在 $t_0, \dots, t_0 + D - 1$ 这 $D$ 天里处于已感染状态，从第 $t_0 + D$ 天起变为免疫；输入里已感染的格子取 $t_0 = 0$。因此在推进到第 $t_0 + D$ 天这一步，这个格子仍然算作已感染：它先传播、再康复，恰好在 $D$ 步中参与传播。

输入网格里可以有 `0`、`1`、`2`。`days_until_recovered(grid, T, D)` 返回稳定日。已感染格之后一定还会再改变一次状态，所以稳定日就是第一个没有已感染格的日子。有些格子可能永远保持健康。

```py
def days_until_recovered(grid: list[list[int]], T: int, D: int) -> int:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1. Returns the stable day."""
```

例子：Part 1 的网格，取 $T = 2$、$`D = 1`$。在推进到第 1 天这一步，格子 $(0, 0)$ 和 $(0, 1)$ 感染 $(1, 0)$ 和 $(1, 1)$ 后康复，格子 $(2, 4)$ 没有感染任何格子就康复了。在推进到第 2 天这一步，格子 $(1, 0)$ 和 $(1, 1)$ 感染 $(2, 0)$ 和 $(2, 1)$，其他健康格都没有两个已感染的邻居。答案是 `3`，有八个格子一直保持健康。如果 $D = 2$，所有格子都会被感染，答案是 `6`。

```text
day 0        day 1        day 2        day 3
1 1 0 0 0    2 2 0 0 0    2 2 0 0 0    2 2 0 0 0
0 0 0 0 0    1 1 0 0 0    2 2 0 0 0    2 2 0 0 0
0 0 0 0 1    0 0 0 0 2    1 1 0 0 2    2 2 0 0 2
```

*变体*（variant）：另一种版本里，格子在推进到第 $t_0 + D$ 天这一步先康复、再传播，所以只在 $D - 1$ 步中参与传播。对 `[[1, 0]]` 取 $T = 1$、$`D = 1`$：这个格子在第 1 天康复，没有感染任何格子，答案是 `1`，最终网格是 `[[2, 0]]`。按上面的规则，$`(0, 1)`$ 在第 1 天被感染、第 2 天康复，答案是 `2`。

<details>
<summary>English Original</summary>

An integer $D \ge 1$ is given. A cell infected on day $t_0$ is infected on the $D$ days
$t_0, \dots, t_0 + D - 1$ and immune from day $t_0 + D$ on; the cells infected in the input have
$t_0 = 0$. In the step to day $t_0 + D$ the cell therefore still counts as infected: it infects first and
recovers afterwards, and takes part in exactly $D$ steps. Return the stable day. Since an infected cell
always changes state once more, it is the first day on which no cell is infected. Cells may stay healthy
forever.

Example: the grid of Part 1 with $T = 2$ and $D = 1$. In the step to day 1, $(0, 0)$ and $(0, 1)$ infect
$(1, 0)$ and $(1, 1)$ and recover, and $(2, 4)$ recovers having infected nobody. In the step to day 2,
$(1, 0)$ and $(1, 1)$ infect $(2, 0)$ and $(2, 1)$, and no other healthy cell has two infected
neighbours. The answer is `3`, and eight cells stay healthy. With $D = 2$ every cell is infected and the
answer is `6`.

```text
day 0        day 1        day 2        day 3
1 1 0 0 0    2 2 0 0 0    2 2 0 0 0    2 2 0 0 0
0 0 0 0 0    1 1 0 0 0    2 2 0 0 0    2 2 0 0 0
0 0 0 0 1    0 0 0 0 2    1 1 0 0 2    2 2 0 0 2
```

*Variant.* In another version a cell recovers before it infects in the step to day $t_0 + D$, so it
takes part in only $D - 1$ steps. With `[[1, 0]]`, $T = 1$ and $D = 1$ the cell recovers on day 1
having infected nobody, the answer is `1` and the grid ends as `[[2, 0]]`. Under the rule above
$(0, 1)$ is infected on day 1 and recovers on day 2, and the answer is `2`.

</details>

### Part 4 —— 死亡倒计时

给定整数 $K \ge 1$，称为*死亡阈值*（death threshold）；另外新增状态 `3`，表示*死亡*（dead）。死亡格的状态永远不变，也不算已感染的邻居。格子可以带有*死亡倒计时*（death countdown），每个格子的倒计时最多开始一次：

1. 在从第 $t$ 天推进到第 $t + 1$ 天这一步，同时满足下面三个条件的格子会在第 $t + 1$ 天开始倒计时：第 $t$ 天处于健康或已感染状态；尚未带有倒计时；第 $t$ 天至少有 $K$ 个已感染的邻居。和感染一样，这条规则只看第 $t$ 天的状态，所以一个格子可以在同一步里既被感染又开始倒计时。
2. 倒计时在第 $s$ 天开始的格子，从第 $s + D$ 天起是死亡的，这里的 $D$ 就是 Part 3 的 $D$。这条规则优先于其他一切，当天本该发生的感染也不例外。
3. 在那天之前，倒计时不会带来任何可见的变化，但也永远不会撤销。带倒计时的健康格仍然可以被感染。带倒计时的已感染格不会康复：它一直保持已感染并继续传播，直到死亡。即使倒计时正好在它本该康复的那天开始，也是这样。

简而言之，同一天内的状态结算优先级为：**启动倒计时 > 死亡 > 康复 > 感染**（新启动的倒计时会阻止当天本该发生的康复；当天到期的死亡优先于当天本该发生的感染）。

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

- 推进到第 1 天：格子 $(1, 1)$ 有三个已感染的邻居，被感染。格子 $(1, 0)$、$`(1, 1)`$ 和 $(1, 2)$ 至少有两个已感染的邻居，开始倒计时，所以它们在第 3 天死亡。
- 推进到第 2 天：格子 $(1, 0)$ 和 $(1, 2)$ 有三个已感染的邻居，虽然倒计时已经在进行，仍然被感染。格子 $(0, 0)$、$`(0, 1)`$、$`(0, 2)`$ 和 $(2, 1)$ 有两个已感染的邻居，开始倒计时，所以它们在第 4 天死亡。格子 $(0, 0)$ 和 $(0, 1)$ 本该在第 2 天康复，但它们的倒计时正好在这一天开始，所以仍然保持已感染。格子 $(2, 2)$ 康复。
- 推进到第 3 天：格子 $(0, 2)$ 和 $(2, 1)$ 被感染，格子 $(2, 0)$ 有两个已感染的邻居，开始倒计时。中间一行死亡。
- 第 4 天：倒计时在第 2 天开始的四个格子死亡。第 5 天：格子 $(2, 0)$ 死亡，它从来没有被感染过。

*变体*：另一种理解是，死亡阈值只针对已感染格，并且只在格子被感染的那一刻检查：如果格子在被感染的那一步里至少有 $K$ 个已感染的邻居，它就会在本该康复的第 $t_0 + D$ 天死亡，而不是康复；健康格永远不会开始倒计时。这种理解通常假设 $K \ge T$。

<details>
<summary>English Original</summary>

An integer $K \ge 1$ is given, the *death threshold*, and a new state `3` means *dead*. A dead cell never
changes state and does not count as an infected neighbour. A cell can carry a *death countdown*, which
starts at most once:

1. In the step from day $t$ to day $t + 1$, every cell that is healthy or infected on day $t$, has no
   countdown yet and has at least $K$ infected neighbours on day $t$ starts a countdown on day $t + 1$.
   Like the infection, this reads day $t$ only, so a cell can be infected and start a countdown in the
   same step.
2. A cell whose countdown started on day $s$ is dead from day $s + D$ on, with the $D$ of Part 3. This
   overrides everything else, including an infection due on that day.
3. Before that day the countdown changes nothing visible, but it is never undone. A healthy cell with a
   countdown can still be infected. An infected cell with a countdown does not recover: it stays
   infected, and keeps infecting, until it dies. This holds also when its countdown starts on the day
   on which it would have recovered.

The input holds only `0`, `1` and `2`. Return the stable day and the number of dead cells on that day.
The stable day is the first day on which no cell is infected and no countdown is running.

Example with $T = 3$, $D = 2$ and $K = 2$. The answer is `(5, 8)`.

```text
day 0    day 1    day 2    day 3    day 4    day 5
1 1 0    1 1 0    1 1 0    1 1 1    3 3 3    3 3 3
0 0 0    0 1 0    1 1 1    3 3 3    3 3 3    3 3 3
0 0 1    0 0 1    0 0 2    0 1 2    0 3 2    3 3 2
```

- Step to day 1: $(1, 1)$ has three infected neighbours and is infected. $(1, 0)$, $(1, 1)$ and $(1, 2)$
  have at least two and start countdowns, so they die on day 3.
- Step to day 2: $(1, 0)$ and $(1, 2)$ have three infected neighbours and are infected, although their
  countdowns are running. $(0, 0)$, $(0, 1)$, $(0, 2)$ and $(2, 1)$ have two and start countdowns, so
  they die on day 4. $(0, 0)$ and $(0, 1)$ were due to recover on day 2, but their countdowns start on
  that day, so they stay infected. $(2, 2)$ recovers.
- Step to day 3: $(0, 2)$ and $(2, 1)$ are infected, and $(2, 0)$ has two infected neighbours and starts
  a countdown. The middle row dies.
- Day 4: the four cells whose countdowns started on day 2 die. Day 5: $(2, 0)$ dies without ever having
  been infected.

*Variant.* In another reading the death threshold is checked only for infected cells, at their
infection: a cell infected in a step in which it has at least $K$ infected neighbours dies on day
$t_0 + D$, the day on which it would have recovered, instead of recovering, and a healthy cell never
starts a countdown. This reading usually assumes $K \ge T$.

</details>

### Part 5 —— 烧掉一整行或一整列

在第 0 天、推进到第 1 天之前，可以*烧掉*（burn）网格的一整行或一整列，也可以什么都不烧；这个选择只做一次。被烧的行或列上的每个格子，不管输入里是什么状态，从第 0 天起都是死亡的：它既不算已感染，也不会被感染，并且计入死亡格。之后按 Part 4 的规则逐天推进。`min_deaths(grid, T, D, K)` 比较这 $R + C + 1$ 种选择在稳定日的死亡格个数（被烧的格子也算在内），返回最小值。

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

什么都不烧，最后有 12 个死亡格。三个已感染格里有两个在第 4 列，但烧掉第 4 列要搭上 3 个格子，之后还会再死 11 个，一共 14 个。烧掉第 2 列也要搭上 3 个格子，同时去掉了感染源 $(1, 2)$。在推进到第 1 天这一步，感染源 $(0, 4)$ 和 $(2, 4)$ 感染了 $(0, 3)$、$`(1, 3)`$、$`(2, 3)`$ 和 $(1, 4)$，然后康复。这四个格子在第 0 天都有一个已感染的邻居，所以同时开始倒计时，在第 2 天死亡。被烧的那一列把感染挡在第 0、1 列之外。答案是 `7`：3 个被烧的格子，加上 4 个后来死亡的格子。

<details>
<summary>English Original</summary>

On day 0, before the first step, one entire row or one entire column of the grid may be *burnt*, or
nothing; the choice is made once. Every cell of a burnt line is dead from day 0 on, whatever its state in
the input, so it is neither infected nor infectable and counts as a dead cell. The days then run by the
rules of Part 4. Return the smallest number of dead cells on the stable day over the $R + C + 1$ choices,
burnt cells included.

Example with $T = D = K = 1$:

```text
0 0 0 0 1
0 0 1 0 0
0 0 0 0 1
```

Burning nothing ends with 12 dead cells. Column 4 holds two of the three infected cells, but burning it
costs 3 cells and 11 more die, 14 in all. Burning column 2 costs 3 cells and removes the source $(1, 2)$.
In the step to day 1 the sources $(0, 4)$ and $(2, 4)$ infect $(0, 3)$, $(1, 3)$, $(2, 3)$ and $(1, 4)$,
each of which has an infected neighbour on day 0 and so starts a countdown, and the two sources recover.
The four die on day 2, and the burnt column keeps the infection away from columns 0 and 1. The answer is
`7`: 3 burnt cells and 4 deaths.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

写代码之前先和面试官确认：邻居是八个还是四个；阈值是“至少 $T$ 个”还是“多于 $T$ 个”。另外有两条规则各有两种版本，两种版本的预期输出不同：

1. Part 3 中一步之内的顺序：格子在康复的那一步还传不传播（这里会传播，所以它在 $D$ 步里传播），还是先康复、只在 $D - 1$ 步里传播？`[[1, 0]]` 取 $T = D = 1$，这里的规则得到 `2`，先康复的规则得到 `1`。
2. Part 4 什么时候检查死亡阈值：是每天都对健康格和已感染格检查，倒计时从那天起算 $D$ 天，并且会阻止原定在倒计时第一天发生的康复（这里的做法）；还是只在格子被感染的那一刻检查，用死亡代替第 $t_0 + D$ 天的康复？还要问清是否 $K \ge T$。

对整个网格做最直接的逐天循环，每个 Part 都够快；Part 1–2 的扩散前沿只是优化，不是必需的。

<details>
<summary>English Original</summary>

Confirm with the interviewer before coding: eight neighbours or four, and whether the threshold means at
least $T$ or more than $T$. Two rules exist in two versions, and the expected outputs differ:

1. Part 3, the order within a step: does a cell infect on the step on which it recovers (here it does, so
   it infects on $D$ steps), or recover first and infect on $D - 1$? `[[1, 0]]` with $T = D = 1$ gives `2`
   here and `1` with recovery first.
2. Part 4, when the death threshold is checked: on every day, for healthy and infected cells, with a
   countdown of $D$ days from that day that also blocks a recovery due on its first day (here), or only at
   the moment of infection, with death replacing the recovery on day $t_0 + D$. Ask also whether $K \ge T$.

A plain day-by-day loop over the whole grid is fast enough for every part; the frontier of Parts 1–2 is
an optimisation, not a requirement.

</details>

### Part 1–2：带邻居计数的扩散前沿

**思路**：每天把所有格子的已感染邻居重新数一遍，每天要 $O(R \cdot C)$；而稳定日本身可以达到 $R \cdot C$ 的量级：如果免疫格围出一条蜿蜒的走廊，并且 $T = 1$，感染沿着走廊每天只前进一格，而走廊可以占到网格的一半左右。可是从一天到下一天，只有少数计数会变。所以我们用 `n_infected_nb` 给每个格子记下它的已感染邻居数，只在刚被感染的格子周围更新。

**扩散前沿**：把第 $t$ 天新感染的格子称为第 $t$ 天的*扩散前沿*（frontier）；输入里已感染的格子构成第 0 天的前沿。第 $t$ 天仍然健康的格子，在第 $t - 1$ 天的已感染邻居一定少于 $T$ 个，否则它在第 $t$ 天就被感染了。已感染的格子一直保持已感染，所以如果它在第 $t$ 天有至少 $T$ 个已感染的邻居，其中一定有一个邻居是第 $t$ 天才被感染的。因此，第 $t + 1$ 天被感染的格子都是第 $t$ 天前沿的邻居，我们只需要检查这些邻居。

**一轮循环**：把第 `day` 天的前沿变成 `next_frontier`，也就是第 `day + 1` 天被感染的格子：

1. 每个前沿格子给它在网格内的每个邻居的计数加 1。
2. 计数刚好变成 `T`、并且在输入里是健康的邻居，加入 `next_frontier`。
3. 如果 `next_frontier` 为空，第 `day + 1` 天的网格就和第 `day` 天的相同。每天的网格只由前一天算出，所以之后每一天的网格都一样，`day` 就是稳定日。否则 `next_frontier` 成为新的前沿，`day` 加一。新前沿里的格子要到下一轮才给邻居的计数加 1，这正是同步更新的要求。

**例子**：取 $T = 2$，每轮一行：

```text
第 0 天  前沿 (0, 0) (0, 1) (2, 4)          →  达到 2：(1, 0) (1, 1)
第 1 天  前沿 (1, 0) (1, 1)                 →  达到 2：(0, 2) (1, 2) (2, 0) (2, 1)
第 2 天  前沿 (0, 2) (1, 2) (2, 0) (2, 1)   →  达到 2：(1, 3) (0, 3) (2, 2) (2, 3)
第 3 天  前沿 (1, 3) (0, 3) (2, 2) (2, 3)   →  达到 2：(1, 4) (0, 4)
第 4 天  前沿 (1, 4) (0, 4)                 →  没有，返回 4
```

$(2, 4)$ 没有感染任何格子，但它在第 0 天给 $(1, 3)$ 加上的 1 一直保留着，所以到第 2 天这一轮，$`(0, 2)`$ 一加上它的 1，$`(1, 3)`$ 就达到了 2。

**用等号而不是 `>=`**：网格从不修改，所以对第 0 天之后才被感染的格子，`grid[nr][nc] == HEALTHY` 仍然成立。`== T` 的判断弥补了这一点：它紧跟在每次加一之后执行，而计数每次只加一、从不减少，只会在某一次加一时变成 `T`。所以每个格子最多进入前沿一次，既不用复制网格，也不用做标记。

**代价**：每个格子最多进入前沿一次，进入后更新它的八个邻居，所以不管稳定日多晚，时间和空间都是 $O(R \cdot C)$。$`T = 1`$ 时这就是多源 BFS（multi-source BFS），每天一层。

**Part 2** 不用改：免疫格永远不是健康格，所以不会进入前沿；而只有前沿格子会给计数加 1，所以免疫格也从不算作已感染的邻居。

```python
HEALTHY, INFECTED, IMMUNE = 0, 1, 2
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
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols:
                    n_infected_nb[nr][nc] += 1
                    # warning: == T and not >= T, the count equals T only once, so the cell joins only once
                    if n_infected_nb[nr][nc] == T and grid[nr][nc] == HEALTHY:
                        next_frontier.append((nr, nc))
        if not next_frontier:
            return day
        frontier = next_frontier  # warning: they count for their neighbours only in the next round
        day += 1
```

<details>
<summary>English Original</summary>

**The idea.** Recounting the infected neighbours of every cell each day costs $O(R \cdot C)$ per day, and the
stable day can be of order $R \cdot C$: if immune cells wall off a winding corridor and $T = 1$, the infection
moves along it one cell per day, and the corridor can fill about half the grid. But from one day to the next only
a few counts change. So we keep, for every cell, the number of its infected neighbours in `n_infected_nb`, and
update it only around the cells that have just been infected.

**The frontier.** Call the cells infected on day $t$ the *frontier* of day $t$; the cells infected in the input
form the frontier of day 0. A cell that is still healthy on day $t$ had fewer than $T$ infected neighbours on day
$t - 1$, or it would have been infected on day $t$. Infected cells stay infected, so if it has $T$ or more on day
$t$, one of its neighbours was infected on day $t$. Every cell infected on day $t + 1$ is therefore a neighbour of
the frontier of day $t$, and those neighbours are the only cells we need to look at.

**One round** of the loop turns the frontier of day `day` into `next_frontier`, the cells infected on day
`day + 1`:

1. Each frontier cell adds 1 to the count of each of its neighbours inside the grid.
2. A neighbour whose count has just become `T` and that is healthy in the input joins `next_frontier`.
3. If `next_frontier` is empty, the grid of day `day + 1` equals that of day `day`. Each grid is computed from the
   previous one alone, so every later grid is the same, and `day` is the stable day. Otherwise `next_frontier`
   becomes the frontier and `day` goes up by one. Its cells add to their neighbours' counts only in the next
   round, as the synchronous update requires.

**The example** with $T = 2$, one line per round:

```text
day 0  frontier (0, 0) (0, 1) (2, 4)          ->  reach 2: (1, 0) (1, 1)
day 1  frontier (1, 0) (1, 1)                 ->  reach 2: (0, 2) (1, 2) (2, 0) (2, 1)
day 2  frontier (0, 2) (1, 2) (2, 0) (2, 1)   ->  reach 2: (1, 3) (0, 3) (2, 2) (2, 3)
day 3  frontier (1, 3) (0, 3) (2, 2) (2, 3)   ->  reach 2: (1, 4) (0, 4)
day 4  frontier (1, 4) (0, 4)                 ->  none, return 4
```

$(2, 4)$ infects nobody, but the count of 1 it gives $(1, 3)$ on day 0 is kept, so $(1, 3)$ reaches 2 in the round
of day 2, as soon as $(0, 2)$ adds its 1.

**Equality, not `>=`.** The grid is never modified, so `grid[nr][nc] == HEALTHY` still holds for a cell infected
after day 0. The test `== T` makes up for it: it runs right after each increment, and a count that goes up one at
a time and never goes down becomes `T` at exactly one increment. So a cell joins a frontier at most once, without
copying or marking the grid.

**Cost.** Each cell joins a frontier at most once and then updates its eight neighbours, so the run takes
$O(R \cdot C)$ time and memory, however late the stable day is. With $T = 1$ this is the multi-source BFS, one
level per day.

**Part 2** needs no change: an immune cell is never healthy, so it never joins a frontier, and since only frontier
cells add to the counts, it never counts as an infected neighbour.

</details>

### Part 3：带康复的逐天模拟

**思路**：加入康复后，计数既可能增加也可能减少，而且每个已感染格都有自己的计时，所以我们改用最直接的逐天模拟。`state` 是网格的副本，`infected_on` 把每个已感染格映射到它的感染日 $t_0$，输入里原本就感染的格子取 `0`。

**一天**，也就是 `while` 循环的一轮：

1. 根据 `infected_on`，把每个格子的已感染邻居数统计到新建的 `n_infected_nb` 里。
2. 只根据这些计数，把至少有 `T` 个已感染邻居的健康格列进 `to_infect`。这时还没有任何格子改变状态，所以只读取第 `day` 天的状态。
3. `day` 加一。$`D`$ 天前被感染的格子（`start + D == day`）变为 `IMMUNE`，并离开 `infected_on`。
4. `to_infect` 里的格子变为 `INFECTED`，以新的 `day` 进入 `infected_on`。

**为什么康复放在统计之后**：第 $t_0$ 天被感染的格子，在第 1 步统计第 $t_0, \dots, t_0 + D - 1$ 天时都在 `infected_on` 里；第 3 步要等 `day` 到达 $t_0 + D$ 才把它移除，这时第 $t_0 + D - 1$ 天的计数已经统计完了。所以它恰好在 $D$ 步中参与传播，最后一步是推进到第 $t_0 + D$ 天的那一步，符合题目的要求。

**停止**：`infected_on` 里的每个格子之后都还有一次变化，也就是康复；`infected_on` 为空时，既不会再有格子被感染，也不会再有格子康复。所以循环正好停在稳定日：最后一次康复的那一天；如果输入里没有已感染格，就是 0。

**代价**：每天的代价是 $O(R \cdot C)$。有新感染的日子从第 1 天起是连续的：第 $t + 1$ 天（$`t \ge 1`$）被感染的格子，在第 $t - 1$ 天的已感染邻居少于 $T$ 个，否则它在第 $t$ 天就被感染了，而它在第 $t$ 天至少有 $T$ 个；康复只会减少已感染的邻居，所以一定有一个邻居是第 $t$ 天被感染的。每个这样的日子至少感染一个格子，每个格子最多被感染一次，所以这样的日子最多 $R \cdot C$ 个，最后一次康复又在最后一次感染的 $D$ 天之后。循环最多运行 $R \cdot C + D$ 天，总时间是 $O(R \cdot C \cdot (R \cdot C + D))$。

$`T = 1`$ 时有闭式解：格子被感染后的下一步就会感染它所有健康的邻居，与 $D$ 无关，所以每个格子被感染的日子都和 Part 2 相同，答案就是 Part 2 的答案加上 $D$（输入里没有已感染格时为 0）。$`T \ge 2`$ 时，过早的康复可能让感染停下来，例子里就是这样。

```python
def days_until_recovered(grid: list[list[int]], T: int, D: int) -> int:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1. Returns the stable day."""
    if not grid or not grid[0]:
        return 0
    # with recoveries, infected neighbour counts can drop and each infected cell's timer matters,
    # so we simulate day by day; the stable day is the first day with no infected cell left
    rows, cols = len(grid), len(grid[0])
    state = [row[:] for row in grid]  # we copy the grid
    # warning: the cells infected in the input have infection day 0, so they recover on day D
    infected_on = {(r, c): 0 for r in range(rows) for c in range(cols) if grid[r][c] == INFECTED}
    day = 0
    while infected_on:
        # first we count the infected neighbours of every cell on this day
        n_infected_nb = [[0] * cols for _ in range(rows)]
        for r, c in infected_on:
            for dr, dc in directions:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols:
                    n_infected_nb[nr][nc] += 1
        # then we decide from this day alone, warning: before any recovery or infection changes state
        to_infect = [
            (r, c) for r in range(rows) for c in range(cols)
            if state[r][c] == HEALTHY and n_infected_nb[r][c] >= T
        ]
        day += 1
        # cells infected D days ago recover after taking part in today's step
        recovering = [cell for cell, start in infected_on.items() if start + D == day]
        for r, c in recovering:
            state[r][c] = IMMUNE
            del infected_on[(r, c)]
        # then the newly infected cells enter state INFECTED
        for r, c in to_infect:
            state[r][c] = INFECTED
            infected_on[(r, c)] = day
    return day
```

<details>
<summary>English Original</summary>

**The idea.** With recoveries a count can go down as well as up, and each infected cell has a timer, so we switch
to a plain day-by-day simulation. `state` is a copy of the grid, and `infected_on` maps every infected cell to its
infection day $t_0$, `0` for the cells infected in the input.

**One day**, one turn of the `while` loop:

1. Count the infected neighbours of every cell into a fresh `n_infected_nb`, from `infected_on`.
2. From these counts alone, list in `to_infect` the healthy cells with at least `T` infected neighbours. No cell
   has changed state yet, so this reads day `day` only.
3. Advance `day`. The cells infected $D$ days ago (`start + D == day`) become `IMMUNE` and leave `infected_on`.
4. The cells of `to_infect` become `INFECTED` and enter `infected_on` with the new `day`.

**Why the recoveries come after the counting.** A cell infected on day $t_0$ is in `infected_on` when step 1
counts the days $t_0, \dots, t_0 + D - 1$, and step 3 removes it only when `day` reaches $t_0 + D$, after the
counts of day $t_0 + D - 1$. So it infects in exactly $D$ steps, the last one being the step to day $t_0 + D$, as
the statement requires.

**Stopping.** Every cell in `infected_on` still has a change to come, its recovery, and with `infected_on` empty no
cell can be infected or recover any more. So the loop ends on the stable day: the day of the last recovery, or 0
if no cell is infected in the input.

**Cost.** A day costs $O(R \cdot C)$. The days with new infections are consecutive, from day 1 on: a cell infected
on day $t + 1$, with $t \ge 1$, had fewer than $T$ infected neighbours on day $t - 1$, or it would have been
infected on day $t$, and at least $T$ on day $t$; recoveries only take infected neighbours away, so a neighbour
was infected on day $t$. Each such day infects at least one cell, and each cell is infected at most once, so there
are at most $R \cdot C$ of them, and the last recovery comes $D$ days after the last infection. The loop runs at
most $R \cdot C + D$ days, $O(R \cdot C \cdot (R \cdot C + D))$ time in all.

For $T = 1$ there is a closed form: a cell infects all its healthy neighbours on the step right after its
infection, whatever $D$ is, so every cell is infected on the same day as in Part 2, and the answer is that of
Part 2 plus $D$ (0 if no cell is infected in the input). With $T \ge 2$ an early recovery can stop the infection,
as in the example.

</details>

### Part 4：加入死亡倒计时

**思路**：Part 4 新增了 `DEAD` 状态（`3`）和第二个字典 `countdown_on`，它把每个倒计时正在进行的格子映射到倒计时的开始日 $s$。

**一天**和 Part 3 一样推进，只是多了两种变化：

1. 统计每个格子的已感染邻居数，只统计一次。
2. 只根据这些计数，把至少有 `T` 个已感染邻居的健康格列进 `to_infect`，把尚无倒计时、至少有 `K` 个已感染邻居的健康格或已感染格列进 `to_doom`。按规则 1，一个格子可以同时在两个列表里。
3. `day` 加一。`to_doom` 里的格子开始倒计时：`countdown_on[cell] = day`。
4. 倒计时在 $D$ 天前开始的格子死亡，离开 `countdown_on`；如果它是已感染的，也离开 `infected_on`。
5. $`D`$ 天前被感染的格子康复，但在 `countdown_on` 里的除外：带倒计时的已感染格一直保持已感染并继续传播，直到死亡。
6. `to_infect` 里仍然健康的格子变为已感染。

**为什么是这个顺序**：第 3 步在第 5 步之前，所以今天开始的倒计时会阻止今天本该发生的康复，这是规则 3 的要求。第 4 步在第 6 步之前，所以倒计时今天结束的格子到第 6 步时已经死亡，“仍然健康”的检查会跳过它的感染，这是规则 2 的要求。第 2 步里 `not in countdown_on` 的判断保证倒计时最多开始一次；死亡格既不健康也不是已感染，所以不会再被列进任何列表。

**例子**：取 $T = 3$、$`D = 2`$、$`K = 2`$，每天第 3 步到第 6 步的变化如下：

```text
天   开始倒计时                   死亡                         康复        感染
1    (1, 0) (1, 1) (1, 2)         -                            -           (1, 1)
2    (0, 0) (0, 1) (0, 2) (2, 1)  -                            (2, 2)      (1, 0) (1, 2)
3    (2, 0)                       (1, 0) (1, 1) (1, 2)         -           (0, 2) (2, 1)
4    -                            (0, 0) (0, 1) (0, 2) (2, 1)  -           -
5    -                            (2, 0)                       -           -
```

第 2 天，$`(0, 0)`$ 和 $(0, 1)$ 本该康复（$`0 + 2 = 2`$），但它们的倒计时刚刚开始，所以保持已感染，直到第 4 天死亡。第 5 天之后两个字典都为空，`simulate` 返回 `(5, 8)`。

**停止**：已感染格之后还会康复或死亡，倒计时正在进行的格子之后还会死亡。两个字典都为空时，没有已感染格，也就不会再有格子被感染或开始倒计时，所以循环正好停在稳定日。

**代价**：每天的代价仍是 $O(R \cdot C)$，并且按 Part 3 同样的论证，有新感染的日子是连续的。最后一次感染之后，已感染格只会越来越少，所以之后某天至少有 $K$ 个已感染邻居的格子，在最后一次感染的那天就已经有了，它的倒计时最晚在第二天开始。因此最后一次死亡或康复最多比最后一次感染晚 $D + 1$ 天，总时间保持为 $O(R \cdot C \cdot (R \cdot C + D))$。传入 `K=None` 时不启用倒计时，结果退化为 Part 3。

```python
DEAD = 3


def simulate(grid: list[list[int]], T: int, D: int, K: int | None = None) -> tuple[int, int]:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1, and K >= 1, or None for no countdowns (Part 3).
    Returns (stable day, number of dead cells)."""
    if not grid or not grid[0]:
        return 0, 0
    # extend Part 3 with a start day for each running death countdown;
    # either an infected cell or a running countdown is a change still to come, and without both
    # nothing can change any more, so the stable day is the first day with neither
    rows, cols = len(grid), len(grid[0])
    state = [row[:] for row in grid]  # we copy the grid
    # warning: the cells infected in the input have infection day 0, so they recover on day D
    infected_on = {(r, c): 0 for r in range(rows) for c in range(cols) if grid[r][c] == INFECTED}
    countdown_on = {}
    day = 0
    while infected_on or countdown_on:
        # first we count the infected neighbours of every cell on this day
        n_infected_nb = [[0] * cols for _ in range(rows)]
        for r, c in infected_on:
            for dr, dc in directions:
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols:
                    n_infected_nb[nr][nc] += 1
        # then we decide from this day alone, warning: before any state below is changed
        to_infect, to_doom = [], []
        for r in range(rows):
            for c in range(cols):
                s, nb = state[r][c], n_infected_nb[r][c]
                if s == HEALTHY and nb >= T:
                    to_infect.append((r, c))
                if K is not None and s in (HEALTHY, INFECTED) and (r, c) not in countdown_on and nb >= K:
                    to_doom.append((r, c))
        day += 1
        for cell in to_doom:
            countdown_on[cell] = day  # warning: before the recoveries, a countdown blocks a recovery due today
        # then some cells die
        dying = [cell for cell, start in countdown_on.items() if start + D == day]
        for r, c in dying:
            state[r][c] = DEAD
            del countdown_on[(r, c)]
            infected_on.pop((r, c), None)  # an infected cell with a countdown stays infected until it dies
        # then some cells recover
        recovering = [cell for cell, start in infected_on.items() if start + D == day and cell not in countdown_on]
        for r, c in recovering:
            state[r][c] = IMMUNE
            del infected_on[(r, c)]
        # then some cells are infected
        for r, c in to_infect:
            if state[r][c] == HEALTHY:  # warning: a cell whose countdown ended today is dead, not infected
                state[r][c] = INFECTED
                infected_on[(r, c)] = day
    return day, sum(row.count(DEAD) for row in state)
```

<details>
<summary>English Original</summary>

**The idea.** Part 4 adds the state `DEAD` (`3`) and a second dictionary, `countdown_on`, that maps every cell with
a running countdown to its start day $s$.

**One day** runs as in Part 3, with two more kinds of change:

1. Count the infected neighbours of every cell, once.
2. From these counts alone, list in `to_infect` the healthy cells with at least `T` infected neighbours, and in
   `to_doom` the healthy or infected cells without a countdown with at least `K`. A cell can be in both lists, as
   rule 1 allows.
3. Advance `day`. The countdowns of `to_doom` start: `countdown_on[cell] = day`.
4. The cells whose countdown started $D$ days ago die and leave `countdown_on`, and `infected_on` if they were
   infected.
5. The cells infected $D$ days ago recover, unless they are in `countdown_on`: an infected cell with a countdown
   stays infected, and keeps infecting, until it dies.
6. The cells of `to_infect` that are still healthy become infected.

**Why this order.** Step 3 comes before step 5, so a countdown that starts today blocks a recovery due today, as
rule 3 requires. Step 4 comes before step 6, so a cell whose countdown ends today is dead by step 6, and the check
that it is still healthy skips its infection, as rule 2 requires. The test `not in countdown_on` in step 2 starts
a countdown at most once, and a dead cell is neither healthy nor infected, so it is never listed again.

**The example** with $T = 3$, $D = 2$ and $K = 2$, the changes of steps 3 to 6 on each day:

```text
day  countdowns start             deaths                       recoveries  infections
1    (1, 0) (1, 1) (1, 2)         -                            -           (1, 1)
2    (0, 0) (0, 1) (0, 2) (2, 1)  -                            (2, 2)      (1, 0) (1, 2)
3    (2, 0)                       (1, 0) (1, 1) (1, 2)         -           (0, 2) (2, 1)
4    -                            (0, 0) (0, 1) (0, 2) (2, 1)  -           -
5    -                            (2, 0)                       -           -
```

On day 2, $(0, 0)$ and $(0, 1)$ are due to recover, $0 + 2 = 2$, but their countdowns have just started, so they
stay infected until they die on day 4. After day 5 both dictionaries are empty, and `simulate` returns `(5, 8)`.

**Stopping.** An infected cell will still recover or die, and a cell with a running countdown will still die. With
both dictionaries empty no cell is infected, so no cell can be infected or start a countdown any more, and the
loop ends on the stable day.

**Cost.** A day still costs $O(R \cdot C)$, and the days with new infections are consecutive, by the argument of
Part 3. After the last infection the infected cells only become fewer, so a cell with at least $K$ infected
neighbours on a later day already had them on the day of the last infection, and its countdown started the next
day at the latest. The last death or recovery therefore comes at most $D + 1$ days after the last infection, and
the total stays $O(R \cdot C \cdot (R \cdot C + D))$. Passing `K=None` turns the countdowns off and gives back
Part 3.

</details>

### Part 5：尝试每一种烧法

**为什么不能贪心**：烧掉一行或一列，会改变之后哪些格子被感染、什么时候被感染；在第 0 天给各行各列算出的任何分数，都预测不了这些变化。最直接的贪心（greedy）是烧掉已感染格最多的那一行或那一列，但它在例子上就失败了：第 4 列有两个感染源，可是留下的感染源 $(1, 2)$ 仍然能传到每一列；而烧掉第 2 列，既去掉了这个感染源，又把左半边隔开了。

**尝试每一种选择**：所以我们尝试全部 $R + C + 1$ 种选择，每种选择都复制一份网格，把被烧的行或列设为死亡，再运行一次 `simulate`。`simulate` 不用为此修改：`DEAD` 格既不健康也不是已感染，所以永远不会被感染，不算作已感染的邻居，也不会开始倒计时；而最后统计的死亡格包括被烧的格子，不管它原来是什么状态，免疫格也算在内。代价是 Part 4 的 $R + C + 1$ 倍，在小网格上也就是几十次运行。

```python
def min_deaths(grid: list[list[int]], T: int, D: int, K: int) -> int:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1, K >= 1.
    Returns the fewest dead cells over burning nothing, one row or one column on day 0."""
    if not grid or not grid[0]:
        return 0
    # a burn changes everything that follows, so we try all R + C + 1 choices and simulate each one
    # simulate() treats DEAD cells as inert and counts all DEAD cells at the end, burnt ones included
    rows, cols = len(grid), len(grid[0])
    lines = (
        [[(r, c) for c in range(cols)] for r in range(rows)]
        + [[(r, c) for r in range(rows)] for c in range(cols)]
    )
    ans = simulate(grid, T, D, K)[1]  # burn nothing
    for line in lines:
        burnt = [row[:] for row in grid]  # we copy the grid
        for r, c in line:
            burnt[r][c] = DEAD  # warning: a burnt cell counts as a death whatever it was, immune included
        ans = min(ans, simulate(burnt, T, D, K)[1])
    return ans
```

<details>
<summary>English Original</summary>

**Why not greedy.** A burn changes which cells are infected later and when, and no score of a line computed on
day 0 predicts that. Burning the line with the most infected cells is the obvious greedy choice and it fails on
the example: column 4 holds two sources, but the source $(1, 2)$ left alive still reaches every column, while
burning column 2 removes that source and walls the left half off.

**Try every choice.** So we try all $R + C + 1$ choices, each one run of `simulate` on a copy with the line set to
dead. `simulate` needs no change for this: a `DEAD` cell is neither healthy nor infected, so it is never infected,
never counted as an infected neighbour and never starts a countdown, and the dead cells counted at the end include
the burnt ones, whatever their state was, immune cells included. That is $R + C + 1$ times the cost of Part 4, a
few dozen runs on small grids.

</details>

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

**思路**：覆盖包围盒（bounding box）的网格最多有 $2^{64}$ 个位置，稳定日也可能超过 $10^9$，所以既不能建网格，也不能逐天循环。状态改存在以 $(r, c)$ 为键的字典 `state` 里；字典里没有的位置，表现和免疫格完全一样。我们只访问有变化发生的日子，并且在这些日子里只看可能变化的格子。下面两个事实让工作量只取决于变化的次数：

1. 健康格如果在第 $t - 1$ 天至少有 $T$ 个已感染的邻居，就会在第 $t$ 天被感染。所以，如果一个格子第 $t$ 天仍然健康，并且第 $t$ 天至少有 $T$ 个已感染的邻居，那么它一定在第 $t$ 天新增了已感染的邻居：有邻居在第 $t$ 天被感染。倒计时同理：第 $t$ 天健康或已感染、并且没有倒计时的格子，在第 $t - 1$ 天也是这样，如果它那时就已经有 $K$ 个已感染的邻居，它的倒计时在第 $t$ 天就开始了。因此，从第 $t$ 天推进到第 $t + 1$ 天这一步的所有新感染和新倒计时，都只会出现在第 $t$ 天新感染格子的邻居之中。
2. 其余的变化都能提前知道：第 $t_0 + D$ 天康复（除非这个格子有倒计时），第 $s + D$ 天死亡。

**事件**：还没发生的变化作为事件（event）`(day, kind, r, c)` 放进最小堆（min-heap）`events`。事件种类按 `DIE`、`RECOVER`、`INFECT` 的顺序编号，所以同一天的事件里死亡最先出堆。循环的每一轮处理一天：

1. `newly_infected` 是今天新感染的格子，其中每个格子压入它在第 `day + D` 天的 `RECOVER` 事件，并给它的邻居的计数加 1（`update_neighbors`），这些邻居收集在集合 `affected` 里。
2. 按事实 1，`affected` 里的每个格子检查一次。如果它是健康的、至少有 `T` 个已感染的邻居，就压入第 `day + 1` 天的 `INFECT` 事件。如果它是健康或已感染的、不在 `doomed` 里、至少有 `K` 个已感染的邻居，就加入 `doomed`，并压入第 `day + 1 + D` 天的 `DIE` 事件，也就是明天开始的倒计时结束的那天；今天的事件都已经执行完了，所以它最早只能取消明天的康复。
3. 如果 `events` 为空，之后不会再有任何变化，直接返回。否则 `day` 跳到堆顶事件的那一天。
4. 执行那一天的全部事件，死亡在前。已感染格的死亡和康复，会给这个格子的邻居的计数减 1。格子在 `doomed` 里时，跳过它的康复；格子已经不再健康时，跳过它的感染，倒计时正好在当天结束的格子就是这样。每个真正执行的事件都会更新 `stable_day`，这时新感染的格子构成下一轮的 `newly_infected`。

**例子**：取 $K = 2$（以及 $T = 1$、$`D = 10^9`$），循环访问的每一天占一行：

```text
第 0 天          (M - 2, -M - 1) 已感染：压入 10^9 的 RECOVER 和 1 的 INFECT (M - 1, -M)
第 1 天          INFECT (M - 1, -M)：压入 10^9 + 1 的 RECOVER 和 2 的 INFECT (M, -M)
第 2 天          INFECT (M, -M)：压入 10^9 + 2 的 RECOVER；(M - 1, -M) 现在有 2 个已感染的邻居，
                 于是加入 doomed：压入 10^9 + 3 的 DIE
第 10^9 天       RECOVER (M - 2, -M - 1)
第 10^9 + 1 天   跳过 RECOVER (M - 1, -M)，这个格子在 doomed 里
第 10^9 + 2 天   RECOVER (M, -M)
第 10^9 + 3 天   DIE (M - 1, -M)，没有剩下的事件：返回 (10^9 + 3, 1)
```

第 2 天之后，循环直接跳到第 $10^9$ 天。

**代价**：每个格子最多被感染一次，所以最多压入一次康复事件；`doomed` 保证它最多压入一次死亡事件。它也最多压入一次感染事件：同一天里 `affected` 是集合；而今天压入的 `INFECT` 事件属于明天，堆里的事件都晚于今天，所以明天就是循环访问的下一天，过了明天这个格子就不再健康。每次感染、康复和死亡最多更新八个计数，所以对 $n$ 个格子，运行时间是 $O(n \log n)$，空间是 $O(n)$，与 $D$ 和坐标无关。最后一个真正改变了格子的事件，它所在的那一天就是稳定日 `stable_day`。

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

    def update_neighbors(r: int, c: int, delta: int) -> list[tuple[int, int]]:
        """Adds delta to n_infected_nb for each existing neighbour of (r, c) and returns those cells."""
        touched = []
        for dr, dc in directions:
            nr, nc = r + dr, c + dc
            if (nr, nc) in state:  # warning: an unlisted position holds no cell
                n_infected_nb[(nr, nc)] += delta
                touched.append((nr, nc))
        return touched

    newly_infected = [cell for cell, s in state.items() if s == INFECTED]  # infected on day 0
    day = stable_day = n_dead = 0
    while True:
        # first the cells infected today count for their neighbours and are due to recover D days later
        affected = set()
        for r, c in newly_infected:
            heapq.heappush(events, (day + D, RECOVER, r, c))
            affected.update(update_neighbors(r, c, 1))
        # then each neighbour whose count went up is checked once for tomorrow's infections and countdowns
        for r, c in affected:
            cell = (r, c)
            if state[cell] == HEALTHY and n_infected_nb[cell] >= T:
                heapq.heappush(events, (day + 1, INFECT, r, c))
            if (K is not None and state[cell] in (HEALTHY, INFECTED) and cell not in doomed
                    and n_infected_nb[cell] >= K):
                doomed.add(cell)  # its countdown starts tomorrow
                heapq.heappush(events, (day + 1 + D, DIE, r, c))
        if not events:
            return stable_day, n_dead
        # then we jump to the next day that has events and apply all of them
        day = events[0][0]
        newly_infected = []
        while events and events[0][0] == day:
            _, kind, r, c = heapq.heappop(events)
            cell = (r, c)
            if kind == DIE:
                if state[cell] == INFECTED:
                    update_neighbors(r, c, -1)
                state[cell] = DEAD
                n_dead += 1
                stable_day = day
            elif kind == RECOVER and cell not in doomed:  # warning: a countdown cancels the recovery
                update_neighbors(r, c, -1)
                state[cell] = IMMUNE
                stable_day = day
            elif kind == INFECT and state[cell] == HEALTHY:  # not if its countdown ended today
                state[cell] = INFECTED
                newly_infected.append(cell)
                stable_day = day
```

<details>
<summary>English Original</summary>

Instead of a grid, the cells are given as a list `cells` of triples `(r, c, state)`, one for each cell that exists, with
state `0`, `1` or `2`. The coordinates are distinct pairs of integers in the signed 32-bit range,
$-2^{31} \le r, c < 2^{31}$. A position that is not listed holds no cell: it is never infected and never
counted as a neighbour. There are at most $10^5$ cells, and $D$ is at most $10^9$. The rules and the
return value are those of Part 4.

Example with $M = 2^{31} - 1$, $T = 1$ and $D = 10^9$:

```text
cells = [(M - 2, -M - 1, 1), (M - 1, -M, 0), (M, -M, 0), (0, 0, 0)]
```

The second cell is a diagonal neighbour of the first and is infected on day 1. The third lies below the
second and is infected on day 2. The last cell has no neighbour. The three infected cells recover on days
$10^9$, $10^9 + 1$ and $10^9 + 2$, so the answer is `(1000000002, 0)`. With $K = 2$ the second cell has
two infected neighbours on day 2, starts a countdown on day 3 and dies on day $10^9 + 3$ instead of
recovering, and the answer is `(1000000003, 1)`.

**The idea.** A grid over the bounding box has up to $2^{64}$ positions and the stable day can exceed $10^9$, so
neither a grid nor a loop over the days works. The states go into a dict, `state`, keyed by $(r, c)$, and a missing
position behaves exactly like an immune cell. We visit only the days on which something changes, and on each of
them only the cells that can change. Two facts limit the work to the number of changes:

1. A healthy cell with at least $T$ infected neighbours on day $t - 1$ is infected on day $t$. So a cell that is
   still healthy on day $t$ and has at least $T$ infected neighbours on day $t$ gained one on day $t$: a neighbour
   was infected on day $t$. Countdowns behave the same way: a cell that is healthy or infected on day $t$ and has
   no countdown was so on day $t - 1$ too, so if it already had $K$ infected neighbours then, its countdown would
   have started on day $t$. All new infections and countdowns of the step after day $t$ are therefore among the
   neighbours of the cells infected on day $t$.
2. All other changes are known in advance: a recovery on day $t_0 + D$ unless the cell has a countdown, and a death
   on day $s + D$.

**The events.** The changes still to come are events `(day, kind, r, c)` in a min-heap, `events`. The kinds are
numbered `DIE`, `RECOVER`, `INFECT` in this order, so the events of one day come out deaths first. One turn of the
loop handles one day:

1. Each cell of `newly_infected`, the cells infected today, pushes its `RECOVER` event for `day + D` and adds 1 to
   the counts of its neighbours (`update_neighbors`), which are collected in the set `affected`.
2. Each cell of `affected` is checked once, by fact 1. If it is healthy and has at least `T` infected neighbours,
   it pushes an `INFECT` event for `day + 1`. If it is healthy or infected, not in `doomed` and has at least `K`,
   it joins `doomed` and pushes a `DIE` event for `day + 1 + D`, the end of a countdown that starts tomorrow;
   today's events are all applied already, so the first recovery it can cancel is tomorrow's.
3. If `events` is empty, nothing will change any more and we return. Otherwise `day` jumps to the day of the first
   event.
4. All events of that day are applied, deaths first. A death of an infected cell, and a recovery, take 1 off the
   counts of the cell's neighbours. A recovery is skipped if the cell is in `doomed`, and an infection if the cell
   is no longer healthy, which happens when its countdown ended that same day. Every applied event sets
   `stable_day`, and the cells infected now form the next `newly_infected`.

**The example** with $K = 2$ (and $T = 1$, $D = 10^9$), one line per day the loop visits:

```text
day 0         (M - 2, -M - 1) is infected: push RECOVER at 10^9 and INFECT (M - 1, -M) at 1
day 1         INFECT (M - 1, -M): push RECOVER at 10^9 + 1 and INFECT (M, -M) at 2
day 2         INFECT (M, -M): push RECOVER at 10^9 + 2; (M - 1, -M) now has 2 infected neighbours,
              so it joins doomed: push DIE at 10^9 + 3
day 10^9      RECOVER (M - 2, -M - 1)
day 10^9 + 1  RECOVER (M - 1, -M) is skipped, the cell is in doomed
day 10^9 + 2  RECOVER (M, -M)
day 10^9 + 3  DIE (M - 1, -M), and no event is left: return (10^9 + 3, 1)
```

After day 2 the loop jumps straight to day $10^9$.

**Cost.** Each cell is pushed at most once to recover, since it is infected at most once, and at most once to die,
since `doomed` guards that. It is also pushed at most once to be infected: within a day `affected` is a set, and an
`INFECT` event pushed today is for tomorrow; every event in the heap is later than today, so tomorrow is the next
day the loop visits, and after it the cell is no longer healthy. Each infection, recovery and death updates at most
eight counts, so the run takes $O(n \log n)$ time and $O(n)$ memory for $n$ cells, whatever $D$ and the
coordinates. The stable day is the day of the last event that changed a cell, `stable_day`.

</details>

### 追问

- 四个邻居、阈值为 1、不康复，答案是第一个没有健康格的日子；如果有健康格永远不会被感染，返回 −1。做法是把 Part 1–2 的多源 BFS 换成四个方向，再数一下健康格，找出被免疫格隔开的那些（见下面的 `days_until_all_infected`）。
- Part 5 改成允许任选第 $b$ 天再烧：先不烧模拟一遍，保存每一天的网格和计时，再从每一天出发，尝试 $R + C$ 种烧法。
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
                nr, nc = r + dr, c + dc
                if 0 <= nr < rows and 0 <= nc < cols and state[nr][nc] == HEALTHY:
                    state[nr][nc] = INFECTED
                    n_healthy -= 1
                    next_frontier.append((nr, nc))
        frontier = next_frontier
    return day if n_healthy == 0 else -1  # warning: healthy cells walled off by immune cells give -1
```

<details>
<summary>English Original</summary>

- Four neighbours, threshold 1, no recovery, and the answer is the first day with no healthy cell, or
  −1 if some healthy cell is never infected: the multi-source BFS of Parts 1–2 with four directions,
  counting the healthy cells to catch those walled off by immune cells (`days_until_all_infected` below).
- Part 5 with the burn allowed on any day $b$ chosen by the candidate: simulate once without a burn,
  keep the grid and timers of every day, and from each of them try the $R + C$ lines.
- Characters instead of integers (`.`, `X`, `I`): convert on input and keep the core numeric.
- The neighbour counts of one day are a 2D convolution of the infected mask with a $3 \times 3$ kernel of
  ones with a zero centre, which vectorises the day loop of Parts 3–4.
- A grid too large for one machine: split it into tiles that exchange their borders after every day.

</details>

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
assert simulate([row[:4] + [DEAD] for row in E], 1, 1, 1)[1] == 14                  # column 4 (3 burnt + 11)
assert simulate([row[:2] + [DEAD] + row[3:] for row in E], 1, 1, 1)[1] == 7         # column 2 (3 burnt + 4)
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
