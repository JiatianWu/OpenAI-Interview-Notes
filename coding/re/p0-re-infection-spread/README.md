# Infection Spread (Grid Cellular Automaton)

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding | ★★★★★ | Medium | SWE · MLE · RE · RS · EM | bfs, simulation, grid, brute-force, heap | 5 parts / 60 min |
<!-- meta:end -->

## Problem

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

### Part 1 — Threshold spread

An integer $T$ with $1 \le T \le 8$ is given, the *infection threshold*. A healthy cell becomes infected
on day $t + 1$ if at least $T$ of its neighbours are infected on day $t$. Infected cells stay infected.
Return the stable day.

```py
def days_until_stable(grid: list[list[int]], T: int) -> int:
    """grid[r][c] is 0 (healthy) or 1 (infected), from Part 2 on also 2 (immune); 1 <= T <= 8.
    Returns the stable day."""
```

Example with $T = 2$. On day 0 only $(1, 0)$ and $(1, 1)$ have two infected neighbours, $(0, 0)$ and
$(0, 1)$, so day 1 adds exactly these two; $(2, 4)$ alone infects nobody. The last two cells, $(0, 4)$
and $(1, 4)$, are infected on day 4, and the answer is `4`. With $T = 1$ the answer is `2`.

```text
day 0        day 1        day 2        day 3        day 4
1 1 0 0 0    1 1 0 0 0    1 1 1 0 0    1 1 1 1 0    1 1 1 1 1
0 0 0 0 0    1 1 0 0 0    1 1 1 0 0    1 1 1 1 0    1 1 1 1 1
0 0 0 0 1    0 0 0 0 1    1 1 0 0 1    1 1 1 1 1    1 1 1 1 1
```

### Part 2 — Immune cells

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

### Part 3 — Recovery after D days

An integer $D \ge 1$ is given. A cell infected on day $t_0$ is infected on the $D$ days
$t_0, \dots, t_0 + D - 1$ and immune from day $t_0 + D$ on; the cells infected in the input have
$t_0 = 0$. In the step to day $t_0 + D$ the cell therefore still counts as infected: it infects first and
recovers afterwards, and takes part in exactly $D$ steps. Return the stable day. Since an infected cell
always changes state once more, it is the first day on which no cell is infected. Cells may stay healthy
forever.

```py
def days_until_recovered(grid: list[list[int]], T: int, D: int) -> int:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1. Returns the stable day."""
```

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

### Part 4 — Death countdown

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

```py
def simulate(grid: list[list[int]], T: int, D: int, K: int | None = None) -> tuple[int, int]:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1, and K >= 1, or None for no countdowns (Part 3).
    Returns (stable day, number of dead cells)."""
```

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

### Part 5 — Burn one row or one column

On day 0, before the first step, one entire row or one entire column of the grid may be *burnt*, or
nothing; the choice is made once. Every cell of a burnt line is dead from day 0 on, whatever its state in
the input, so it is neither infected nor infectable and counts as a dead cell. The days then run by the
rules of Part 4. Return the smallest number of dead cells on the stable day over the $R + C + 1$ choices,
burnt cells included.

```py
def min_deaths(grid: list[list[int]], T: int, D: int, K: int) -> int:
    """grid holds 0, 1 or 2; 1 <= T <= 8, D >= 1, K >= 1.
    Returns the fewest dead cells over burning nothing, one row or one column on day 0."""
```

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

## Reference solution

<details>
<summary>Show the reference solution</summary>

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

### Parts 1–2: frontier with neighbour counts

Recomputing all counts every day costs $O(R \cdot C)$ per day, and a winding corridor of immune cells can
make the stable day of order $R \cdot C$. Keep instead, for every cell, the number of its infected
neighbours. Here a count only goes up, on a day on which a neighbour is infected, so after day $t$ only
the neighbours of the cells infected on day $t$, the *frontier*, can reach $T$. Each cell enters the
frontier at most once and updates its eight neighbours, so time and memory are $O(R \cdot C)$. With
$T = 1$ this is the multi-source BFS, one level per day. A count grows by one at a time and equals $T$ at
most once, so testing for equality adds a cell to the frontier at most once, without copying or marking
the grid. Immune cells are never healthy and never join the frontier, so Part 2 needs no change.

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

### Part 3: day-by-day simulation with recovery

With recoveries, neighbour counts can now go down and each infected cell's timer matters, so we switch to
a day-by-day simulation. Keep the infection day $t_0$ of every currently infected cell (`0` for cells
already infected in the input). Each day, count every cell's infected neighbours, decide from today's
state alone which healthy cells reach $T$ and will be infected tomorrow, then advance the day: cells
infected $D$ days ago become immune, and the newly infected cells enter state `INFECTED`. Because
recoveries happen after counting today's neighbours, an infected cell takes part in exactly $D$ steps
before becoming immune. Every infected cell must still change state once more, and once none remain
nothing can change again, so the loop stops on the exact stable day.

A day costs $O(R \cdot C)$. New infections happen on consecutive days (the sparse variant below shows
why), at most $R \cdot C$ such days, and the last recovery comes $D$ days later, so the total is
$O(R \cdot C \cdot (R \cdot C + D))$. For $T = 1$ there is a closed form: a cell infects all its healthy
neighbours on the step right after its infection, whatever $D$ is, so the answer is that of Part 2 plus
$D$ (0 if no cell is infected). With $T \ge 2$ an early recovery can stop the infection, as in the
example.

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

### Part 4: adding death countdowns

Part 4 introduces the `DEAD` state (`3`) and a death countdown. We extend Part 3's simulation with a
second dictionary tracking the start day $s$ of every running countdown. Each day we still count
infected neighbours once and decide from today's state alone both which healthy cells will be infected
and which healthy or infected cells without a countdown reach $K$. After advancing the day, we apply the
updates in the order new countdowns, deaths ($s + D$ is today), recoveries ($t_0 + D$ is today and no
countdown), infections (only if the cell is still healthy). This order directly enforces rules 2 and 3:
a countdown started today blocks a recovery due today, and a death due today overrides an infection due
today. Either an infected cell or a running countdown guarantees a future state change, and without both
nothing can change again, so the loop stops on the exact stable day.

The per-day cost is still $O(R \cdot C)$, and the last death or recovery comes at most $D + 1$ days after
the last infection, keeping total time $O(R \cdot C \cdot (R \cdot C + D))$. Passing `K=None` disables
countdowns and recovers Part 3's behaviour.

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

### Part 5: try every burn

A burn changes which cells are infected later and when, and no score of a line computed on day 0 predicts
that. Burning the line with the most infected cells is the obvious greedy choice and it fails on the
example: column 4 holds two sources, but the source $(1, 2)$ left alive still reaches every column,
while burning column 2 removes that source and walls the left half off. So we try all
$R + C + 1$ choices, each one run of `simulate` on a copy with the line set to dead. That is
$R + C + 1$ times the cost of Part 4, a few dozen runs on small grids.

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

### Variant: sparse grid

Instead of a grid, the cells are given as a list `cells` of triples `(r, c, state)`, one for each cell that exists, with
state `0`, `1` or `2`. The coordinates are distinct pairs of integers in the signed 32-bit range,
$-2^{31} \le r, c < 2^{31}$. A position that is not listed holds no cell: it is never infected and never
counted as a neighbour. There are at most $10^5$ cells, and $D$ is at most $10^9$. The rules and the
return value are those of Part 4.

```py
def simulate_sparse(cells: list[tuple[int, int, int]], T: int, D: int, K: int | None = None) -> tuple[int, int]:
    """cells holds (r, c, state) for every cell that exists, state 0, 1 or 2; at most 10**5 cells,
    coordinates in [-2**31, 2**31), 1 <= T <= 8, 1 <= D <= 10**9, K as in simulate().
    Returns (stable day, number of dead cells)."""
```

Example with $M = 2^{31} - 1$, $T = 1$ and $D = 10^9$:

```text
cells = [(M - 2, -M - 1, 1), (M - 1, -M, 0), (M, -M, 0), (0, 0, 0)]
```

The second cell is a diagonal neighbour of the first and is infected on day 1. The third lies below the
second and is infected on day 2. The last cell has no neighbour. The three infected cells recover on days
$10^9$, $10^9 + 1$ and $10^9 + 2$, so the answer is `(1000000002, 0)`. With $K = 2$ the second cell has
two infected neighbours on day 2, starts a countdown on day 3 and dies on day $10^9 + 3$ instead of
recovering, and the answer is `(1000000003, 1)`.

A grid over the bounding box has up to $2^{64}$ positions and the stable day can exceed $10^9$, so
neither a grid nor a loop over the days works. The states go into a dict keyed by $(r, c)$, and a missing
position behaves exactly like an immune cell. Two facts limit the work to the number of changes:

1. A healthy cell with at least $T$ infected neighbours on day $t - 1$ is infected on day $t$. So a cell
   that is still healthy on day $t$ and has at least $T$ infected neighbours on day $t$ gained one on day
   $t$: a neighbour was infected on day $t$. Countdowns behave the same way, since a cell that is healthy
   or infected on day $t$ was so on day $t - 1$. All new infections and countdowns of the step after day
   $t$ are therefore among the neighbours of the cells infected on day $t$.
2. All other changes are known in advance: a recovery on day $t_0 + D$ unless the cell has a countdown,
   and a death on day $s + D$.

We keep the changes still to come as events `(day, kind, r, c)` in a min-heap, jump straight to the next
day that has events, apply them, and examine only the neighbours of the cells infected that day. The
recovery of a cell with a countdown is skipped, and so is the infection of a cell that is no longer
healthy (one whose countdown ends that day, since deaths sort first). Because the affected neighbours of
a day are deduplicated into a set, a cell is pushed at most once to recover, once to die and once to be
infected, so the run takes $O(n \log n)$ time and $O(n)$ memory for $n$ cells, whatever $D$ and the
coordinates. The stable day is the day of the last event that changed a cell.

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

### Follow-ups

- Four neighbours, threshold 1, no recovery, and the answer is the first day with no healthy cell, or
  −1 if some healthy cell is never infected: the multi-source BFS of Parts 1–2 with four directions,
  counting the healthy cells to catch those walled off by immune cells (`days_until_all_infected` below).
- Part 5 with the burn allowed on any day $b$ chosen by the candidate: simulate once without a burn,
  keep the grid and timers of every day, and from each of them try the $R + C$ lines.
- Characters instead of integers (`.`, `X`, `I`): convert on input and keep the core numeric.
- The neighbour counts of one day are a 2D convolution of the infected mask with a $3 \times 3$ kernel of
  ones with a zero centre, which vectorises the day loop of Parts 3–4.
- A grid too large for one machine: split it into tiles that exchange their borders after every day.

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
<summary>Checks (runnable)</summary>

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
