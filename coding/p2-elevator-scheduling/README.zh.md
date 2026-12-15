# 电梯调度

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE | simulation, scheduling, queue | 4 个部分 | 电话面 |
<!-- meta:end -->

## 题目

一栋楼有 `n_floors >= 2` 层，楼层编号从 `0`（底层）到 `n_floors - 1`（顶层）。楼里的*电梯*（car）在各层之间运送乘客。乘客以请求列表的形式给出：`requests[i]` 是第 `i` 位乘客，示例里记作 `p<i>`。

```py
class Request(NamedTuple):
    time: int           # the tick at whose start the passenger appears, time >= 0
    origin: int         # the floor where the passenger waits, 0 <= origin < n_floors
    destination: int    # the floor where the passenger gets off, != origin
```

乘客的*方向*（direction）由起止楼层决定：`destination > origin` 时为上行，否则为下行。每部电梯有所在楼层、方向（上行或下行）和*梯内乘客*（rider），即正在电梯里的乘客。电梯出发时方向为上行，里面没有乘客。

时间以离散的 tick 推进，记为 `t = 0, 1, 2, ...`。每个 tick 里，电梯恰好执行一个动作：沿自己的方向*移动*（move）一层，或者在所在楼层*停靠*（stop）。从 Part 2 起，电梯还可以原地*空闲*（idle）。移动和停靠不会共用一个 tick，调头不花时间。每个 tick 依次执行下面三步：

1. **到达。** `time` 等于 `t` 的乘客开始在各自的出发楼层等候。在这个 tick 之前，任何电梯都不知道这些乘客。
2. **定方向。** 电梯可能调头，规则由各 Part 规定。
3. **动作。** 如果某位梯内乘客的目的地是电梯所在楼层，或者这一层有方向与电梯相同的等候乘客，电梯就停靠。停靠时，目的地是本层的梯内乘客全部下梯，然后本层方向与电梯相同的等候乘客全部上梯；方向相反的乘客继续等候。不停靠的电梯移动或空闲，规则由各 Part 规定。

乘客下梯的那个 tick 是他的*送达时刻*（delivery tick）。模拟一直运行到所有乘客都已下梯。每个 Part 按输入顺序返回每个请求的送达时刻，Part 4 还要给出接送他的电梯。

<details>
<summary>English Original</summary>

A building has `n_floors >= 2` floors, numbered from `0` (the bottom floor) to `n_floors - 1` (the top floor), and
elevator *cars* that carry passengers between them. The passengers are given as a list of requests; `requests[i]` is
passenger `i`, written `p<i>` in the examples:

A passenger's *direction* is up when `destination > origin` and down otherwise. A car has a floor, a direction (up or
down) and its *riders*, the passengers inside it; it starts going up, with no riders. Time advances in *ticks*
`t = 0, 1, 2, ...`, and in every tick a car takes exactly one action: it *moves* one floor in its direction, it *stops*
on its floor, or, from Part 2 on, it stays *idle*. A move and a stop never share a tick, and turning around takes no
time. Every tick runs three steps in this order:

1. **Arrivals.** The passengers whose `time` is `t` start waiting on their origin floors. Before that tick no car
   knows about them.
2. **Direction.** A car may turn around, by the rule of the part.
3. **Action.** A car stops if a rider's destination is its floor, or if a passenger waiting on its floor has the car's
   direction. In a stop, every rider whose destination is this floor gets off, then every passenger waiting here with
   the car's direction boards; passengers going the other way keep waiting. A car that does not stop moves or stays
   idle, by the rule of the part.

The tick in which a passenger gets off is their *delivery tick*. The simulation runs until every passenger has got off.
Each part returns, for every request in input order, its delivery tick (Part 4 adds the car).

</details>

### Part 1 —— 完整扫描

只有一部电梯，从 `0` 层出发。定方向这一步里，在顶层上行的电梯改为下行，在 `0` 层下行的电梯改为上行；在其他楼层都不调头。不停靠的电梯总是移动，即使没有人需要它。所以电梯会在整栋楼里上下来回扫描，这种策略称为 SCAN。

实现 `simulate_sweep(n_floors, requests)`：按输入顺序返回每个请求的送达时刻。

```py
def simulate_sweep(n_floors: int, requests: list[Request]) -> list[int]:
    """Delivery tick of every request, in input order, for one car that starts on floor 0
    and sweeps between floor 0 and the top floor."""
```

示例：`n_floors = 4`，`requests = [Request(0, 1, 2), Request(1, 2, 0), Request(8, 0, 3)]`。每行是一个 tick，依次列出电梯在这个 tick 里所在的楼层、定方向之后的方向，以及它的动作：

```text
tick  floor  dir   action
0     0      up    move to 1                      # p0 出现在 1 层，要上行
1     1      up    stop: p0 boards                # p1 出现在 2 层，要下行
2     1      up    move to 2
3     2      up    stop: p0 gets off              # p1 要下行，所以不上梯
4     2      up    move to 3
5     3      down  move to 2                      # 顶层：电梯先调头，再移动
6     2      down  stop: p1 boards
7     2      down  move to 1
8     1      down  move to 0                      # p2 出现在 0 层，要上行
9     0      up    stop: p1 gets off, p2 boards   # 0 层：电梯先调头，再停靠
10    0      up    move to 1
11    1      up    move to 2
12    2      up    move to 3
13    3      down  stop: p2 gets off
```

所以 `simulate_sweep(4, requests)` 返回 `[3, 9, 13]`。

<details>
<summary>English Original</summary>

One car starts on floor `0`. In the direction step, a car going up on the top floor turns down, and a car going down on
floor `0` turns up; it turns nowhere else. A car that does not stop always moves, even when nobody needs it, so the car
sweeps the whole building up and down (the *SCAN* policy).

Example: `n_floors = 4` and `requests = [Request(0, 1, 2), Request(1, 2, 0), Request(8, 0, 3)]`. A row shows the car's
floor during the tick, its direction after the direction step, and its action:

```text
tick  floor  dir   action
0     0      up    move to 1                      # p0 appears on floor 1, going up
1     1      up    stop: p0 boards                # p1 appears on floor 2, going down
2     1      up    move to 2
3     2      up    stop: p0 gets off              # p1 is going down, so p1 does not board
4     2      up    move to 3
5     3      down  move to 2                      # the top floor: the car turns, then moves
6     2      down  stop: p1 boards
7     2      down  move to 1
8     1      down  move to 0                      # p2 appears on floor 0, going up
9     0      up    stop: p1 gets off, p2 boards   # floor 0: the car turns before the stop
10    0      up    move to 1
11    1      up    move to 2
12    2      up    move to 3
13    3      down  stop: p2 gets off
```

So `simulate_sweep(4, requests)` returns `[3, 9, 13]`.

</details>

### Part 2 —— 提前调头（LOOK）

只有一部电梯，从 `0` 层出发。对楼层 `f` 来说，上行方向的*前方*（beyond）指 `f` 以上的楼层，下行方向的前方指 `f` 以下的楼层。电梯位于 `f` 层时，满足下面任一条件，就说方向 `d` 上有*需求*（work）：

- 某位梯内乘客的目的地在方向 `d` 的前方；
- 有乘客在方向 `d` 的前方等候，不论他要往哪个方向去；
- 有乘客在 `f` 层等候，并且他的方向是 `d`。

定方向这一步里，如果电梯自己的方向上没有需求，而反方向上有需求，电梯就调头。不停靠时，如果电梯的方向上有需求，电梯就移动；否则原地空闲，方向保持不变。这种策略称为 LOOK。

实现 `simulate_look(n_floors, requests)`：按输入顺序返回每个请求的送达时刻。

```py
def simulate_look(n_floors: int, requests: list[Request]) -> list[int]:
    """Delivery tick of every request, in input order, for one car that starts on floor 0,
    turns around as soon as no work lies ahead and idles when there is no work."""
```

示例：沿用 Part 1 的请求。

```text
tick  floor  dir   action
0     0      up    move to 1                      # p0 出现在 1 层，要上行
1     1      up    stop: p0 boards                # p1 出现在 2 层，要下行
2     1      up    move to 2
3     2      down  stop: p0 gets off, p1 boards   # 2 层以上没有需求：电梯先调头
4     2      down  move to 1
5     1      down  move to 0
6     0      down  stop: p1 gets off
7     0      down  idle                           # 哪里都没有需求：电梯保持原方向
8     0      up    stop: p2 boards                # p2 出现；只有上行方向有需求，所以电梯调头
9     0      up    move to 1
10    1      up    move to 2
11    2      up    move to 3
12    3      up    stop: p2 gets off
```

所以 `simulate_look(4, requests)` 返回 `[3, 6, 12]`。

<details>
<summary>English Original</summary>

One car starts on floor `0`. *Beyond* floor `f` means above `f` in direction up and below `f` in direction down.
*Work lies in direction `d`* of a car on floor `f` if a rider's destination is beyond `f` in direction `d`, if a
passenger waits beyond `f` in direction `d` (whichever way that passenger is going), or if a passenger waits on `f`
with direction `d`. In the direction step, the car turns around when no work lies in its direction and some work lies
in the other. A car that does not stop moves if work lies in its direction, and otherwise stays idle and keeps its
direction (the *LOOK* policy).

Example: the requests of Part 1.

```text
tick  floor  dir   action
0     0      up    move to 1                      # p0 appears on floor 1, going up
1     1      up    stop: p0 boards                # p1 appears on floor 2, going down
2     1      up    move to 2
3     2      down  stop: p0 gets off, p1 boards   # no work above floor 2: the car turns first
4     2      down  move to 1
5     1      down  move to 0
6     0      down  stop: p1 gets off
7     0      down  idle                           # no work anywhere: the car keeps its direction
8     0      up    stop: p2 boards                # p2 appears; work lies only up, so the car turns
9     0      up    move to 1
10    1      up    move to 2
11    2      up    move to 3
12    3      up    stop: p2 gets off
```

So `simulate_look(4, requests)` returns `[3, 6, 12]`.

</details>

### Part 3 —— 载客量

Part 2 的电梯最多容纳 `capacity >= 1` 位梯内乘客，这个上限就是*载客量*（capacity）。规则如下：

- 满足下面任一条件时电梯停靠：某位梯内乘客的目的地是本层；或者本层有方向与电梯相同的等候乘客，并且电梯没有满。满载并且没有人在本层下梯的电梯直接经过。
- 停靠时梯内乘客先下梯，空出的位置在同一个 tick 里就能用。
- 然后，本层方向与电梯相同的等候乘客按出现的先后上梯：`time` 小的在前，`time` 相同时下标小的在前。电梯满了就不再上人，其余乘客继续等候。
- 定方向的规则和需求的定义都不变，所以没能上梯的乘客仍然算作需求。

实现 `simulate_with_capacity(n_floors, requests, capacity)`：按输入顺序返回每个请求的送达时刻。

```py
def simulate_with_capacity(n_floors: int, requests: list[Request], capacity: int) -> list[int]:
    """Delivery tick of every request, in input order, for the car of Part 2 holding at most
    capacity riders."""
```

示例：`n_floors = 3`，`capacity = 2`，`requests = [Request(0, 0, 1), Request(0, 0, 1), Request(0, 0, 1), Request(2, 1, 0)]`。

```text
tick  floor  dir   action
0     0      up    stop: p0, p1 board                # p0、p1、p2 出现在 0 层；只装得下两位
1     0      up    move to 1                         # 已满且没人下梯：不为 p2 停靠
2     1      down  stop: p0, p1 get off, p3 boards   # p3 出现；刚空出的位置马上被占上
3     1      down  move to 0
4     0      up    stop: p3 gets off, p2 boards
5     0      up    move to 1
6     1      up    stop: p2 gets off
```

所以 `simulate_with_capacity(3, requests, 2)` 返回 `[2, 2, 6, 4]`；没有载客量上限时，结果是 `[2, 2, 2, 4]`。

<details>
<summary>English Original</summary>

The car of Part 2 holds at most `capacity >= 1` riders. It stops if a rider's destination is its floor, or if a
passenger waits there with the car's direction and the car is not full; a full car with nobody to drop off passes by.
In a stop the riders get off first, so the places they free can be taken in the same tick. Then the passengers waiting
here with the car's direction board in the order they appeared (smaller `time` first, smaller index among equal
times) until the car is full; the others keep waiting. The direction rule and the definition of work do not change,
so a passenger left behind still counts as work.

Example: `n_floors = 3`, `capacity = 2` and
`requests = [Request(0, 0, 1), Request(0, 0, 1), Request(0, 0, 1), Request(2, 1, 0)]`.

```text
tick  floor  dir   action
0     0      up    stop: p0, p1 board                # p0, p1, p2 appear on floor 0; room for two
1     0      up    move to 1                         # full and nobody gets off: no stop for p2
2     1      down  stop: p0, p1 get off, p3 boards   # p3 appears; the places just freed are taken
3     1      down  move to 0
4     0      up    stop: p3 gets off, p2 boards
5     0      up    move to 1
6     1      up    stop: p2 gets off
```

So `simulate_with_capacity(3, requests, 2)` returns `[2, 2, 6, 4]`; without the limit the result is `[2, 2, 2, 4]`.

</details>

### Part 4 —— 多部电梯

电梯 `k` 从 `starts[k]` 层出发，方向为上行，里面没有乘客。每部电梯都遵守 Part 3 的规则，载客量都是 `capacity`。到达这一步里，每位新乘客被分配给一部电梯，之后不再改变。分配按下标顺序逐个进行，并且在所有电梯行动之前完成。分配规则如下：

- 如果分配给某部电梯的乘客都已下梯，没有人还在等候或还在梯内，这部电梯就是*无任务*（free）的。同一个 tick 里先分配的乘客也算在内。
- 设乘客的出发楼层为 `o`、方向为 `d`。满足下面任一条件的电梯是他的*合适匹配*（good match）：电梯无任务；或者电梯的方向是 `d`，并且 `o` 是电梯所在楼层或位于电梯方向 `d` 的前方。
- 乘客分给最近的合适匹配，也就是 `|floor - o|` 最小的那部；没有合适匹配时，分给最近的电梯。距离相同时选下标小的电梯。
- 这里用到的楼层和方向，都取这个 tick 开始时的值。

分配完成后，每部电梯执行自己的定方向和动作两步，只考虑分配给它的乘客。

实现 `simulate_cars(n_floors, requests, capacity, starts)`：按输入顺序返回每个请求的 `(car, delivery tick)`，即负责的电梯编号和送达时刻。

```py
def simulate_cars(n_floors: int, requests: list[Request], capacity: int,
                  starts: list[int]) -> list[tuple[int, int]]:
    """(car, delivery tick) of every request, in input order."""
```

示例：`n_floors = 5`，`capacity = 4`，`starts = [0, 1]`，`requests = [Request(0, 3, 4), Request(0, 1, 0), Request(1, 3, 4), Request(1, 1, 0)]`。先列出分配结果，再逐个 tick 列出两部电梯的动作：

```text
tick 0   p0 (floor 3, up)   -> car 1   # 两部电梯都无任务；电梯 1 更近
tick 0   p1 (floor 1, down) -> car 0   # 电梯 1 更近，但有任务且在上行；电梯 0 无任务
tick 1   p2 (floor 3, up)   -> car 1   # 两部都有任务、都在上行，3 层都在前方；电梯 1 更近
tick 1   p3 (floor 1, down) -> car 0   # 没有合适匹配，所以分给最近的电梯

tick  car 0                              car 1
0     0  up    move to 1                 1  up  move to 2
1     1  down  stop: p1, p3 board        2  up  move to 3
2     1  down  move to 0                 3  up  stop: p0, p2 board
3     0  down  stop: p1, p3 get off      3  up  move to 4
4     0  down  idle                      4  up  stop: p0, p2 get off
```

所以 `simulate_cars(5, requests, 4, [0, 1])` 返回 `[(1, 4), (0, 3), (1, 4), (0, 3)]`。

<details>
<summary>English Original</summary>

Car `k` starts on floor `starts[k]`, going up with no riders; every car follows the rules of Part 3 with the same
`capacity`. In the arrival step, every new passenger is assigned to one car for good, one passenger at a time in index
order, before any car acts. A car is *free* if no passenger assigned to it is still waiting or riding, counting the
passengers assigned earlier in the same tick. A car is a *good match* for a passenger with origin `o` and direction
`d` if it is free, or if its direction is `d` and `o` is its floor or lies beyond it in direction `d`. The passenger
goes to the nearest good match, the one with the smallest `|floor - o|`, or to the nearest car if no car is a good
match; ties go to the smaller index. Floors and directions here are those at the start of the tick. Then every car
takes its direction and action steps, seeing only the passengers assigned to it.

Example: `n_floors = 5`, `capacity = 4`, `starts = [0, 1]` and
`requests = [Request(0, 3, 4), Request(0, 1, 0), Request(1, 3, 4), Request(1, 1, 0)]`. First the assignments, then
both cars tick by tick:

```text
tick 0   p0 (floor 3, up)   -> car 1   # both cars are free; car 1 is nearer
tick 0   p1 (floor 1, down) -> car 0   # car 1 is nearer but busy and going up; car 0 is free
tick 1   p2 (floor 3, up)   -> car 1   # both are busy, going up, floor 3 ahead; car 1 is nearer
tick 1   p3 (floor 1, down) -> car 0   # no good match, so the nearest car

tick  car 0                              car 1
0     0  up    move to 1                 1  up  move to 2
1     1  down  stop: p1, p3 board        2  up  move to 3
2     1  down  move to 0                 3  up  stop: p0, p2 board
3     0  down  stop: p1, p3 get off      3  up  move to 4
4     0  down  idle                      4  up  stop: p0, p2 get off
```

So `simulate_cars(5, requests, 4, [0, 1])` returns `[(1, 4), (0, 3), (1, 4), (0, 3)]`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点。第一，停靠和移动能否共用一个 tick（本题不能），以及新乘客从什么时候起对电梯可见（在他出现的那个 tick 开始时，电梯行动之前）。第二，在 Part 2 里，在前方等候、但要往反方向去的乘客算不算前方的需求。本题算，否则没有别的需求时，电梯永远不会去接这位乘客。

<details>
<summary>English Original</summary>

Points to confirm: whether a stop and a move can share a tick (here they cannot), and when a new passenger becomes
visible (at the start of their tick, before the car acts). In Part 2, whether a passenger waiting ahead who wants to go
the other way counts as work ahead: here it does, otherwise a car with no other work would never fetch that passenger.

</details>

### Part 1

状态是两张由列表组成的表。`waiting[d][f]` 按出现顺序存放在 `f` 层等候、方向为 `d` 的乘客；`bound_for[f]` 存放目的地是 `f` 的梯内乘客。停靠时清空 `bound_for[floor]`，并把 `waiting[direction][floor]` 里的乘客移到各自目的地的列表里。这样，每位乘客只在出现、上梯和下梯时各被处理一次。请求先按 `(time, index)` 排一次序；`t` 走到某个请求的 `time` 时，从队首取出它。

给 `m` 个请求排序花 $`O(m \log m)`$，此外每个 tick、每次上梯或下梯各花 $`O(1)`$。tick 的总数不超过 `t_last + 3(n_floors - 1) + 2m`，其中 `t_last` 是最大的 `time`。推导如下：

- 从 `t_last` 起，一个 `2(n_floors - 1)` 次移动的往返让电梯在两个方向上各经过每一层，所以每位等候的乘客都能上梯。
- 之后至多再移动 `n_floors - 1` 次，每位梯内乘客都能到达目的地。
- 每次停靠至少完成 `2m` 次上梯和下梯中的一次，所以停靠至多 `2m` 次。

```python
from typing import NamedTuple

UP, DOWN = 1, -1


class Request(NamedTuple):
    time: int           # the tick at whose start the passenger appears, time >= 0
    origin: int         # the floor where the passenger waits, 0 <= origin < n_floors
    destination: int    # the floor where the passenger gets off, != origin


def direction_of(request: Request) -> int:
    """UP if request goes to a higher floor, DOWN otherwise."""
    return UP if request.destination > request.origin else DOWN


def simulate_sweep(n_floors: int, requests: list[Request]) -> list[int]:
    """Delivery tick of every request, in input order, for one car that starts on floor 0
    and sweeps between floor 0 and the top floor."""
    if not requests:
        return []
    top = n_floors - 1
    arrivals = sorted(range(len(requests)), key=lambda i: (requests[i].time, i))
    waiting = {UP: [[] for _ in range(n_floors)], DOWN: [[] for _ in range(n_floors)]}  # waiting[d][f]
    bound_for = [[] for _ in range(n_floors)]  # bound_for[f]: the riders whose destination is f
    delivered = [-1] * len(requests)
    n_undelivered, next_arrival = len(requests), 0
    floor, direction, t = 0, UP, 0
    while n_undelivered:
        # first the passengers of tick t appear
        while next_arrival < len(arrivals) and requests[arrivals[next_arrival]].time == t:
            i = arrivals[next_arrival]
            waiting[direction_of(requests[i])][requests[i].origin].append(i)
            next_arrival += 1
        # then the direction: the car turns only on the two end floors
        if floor == top and direction == UP or floor == 0 and direction == DOWN:
            direction = -direction  # warning: before the stop test: going up on the top floor, it could neither board nor move
        # then the action: a stop if anybody gets off or on here, else a move
        if bound_for[floor] or waiting[direction][floor]:
            for i in bound_for[floor]:
                delivered[i] = t
            n_undelivered -= len(bound_for[floor])
            bound_for[floor] = []
            for i in waiting[direction][floor]:
                bound_for[requests[i].destination].append(i)
            waiting[direction][floor] = []
        else:
            floor += direction  # warning: a stop and a move never share a tick
        t += 1
    return delivered
```

<details>
<summary>English Original</summary>

The state is two tables of lists: `waiting[d][f]` holds the passengers waiting on floor `f` with direction `d`, in the
order they appeared, and `bound_for[f]` holds the riders whose destination is `f`. A stop empties `bound_for[floor]` and
moves `waiting[direction][floor]` into the lists of their destinations, so each passenger is handled once when they
appear, once when they board and once when they get off. The requests are sorted by `(time, index)` once and taken from
the front as `t` reaches their time.

This costs $O(m \log m)$ for the sort of the `m` requests, plus $O(1)$ per tick and per boarding or drop-off. The
number of ticks is at most `t_last + 3(n_floors - 1) + 2m`, where `t_last` is the largest `time`:

- from tick `t_last` on, one round trip of `2(n_floors - 1)` moves takes the car past every floor in both directions,
  so every waiting passenger boards;
- at most `n_floors - 1` more moves take each rider to their destination;
- every stop serves at least one of the `2m` boardings and drop-offs, so there are at most `2m` stops.

</details>

### Part 2

**`n_demand` 与 `has_work`**：题目定义的三种需求里，有两种与电梯前方的某一层有关：目的地是那一层的梯内乘客，或者在那一层等候的乘客（不论他要去哪个方向）。两者问的都只是有没有人需要那一层，所以电梯为每层维护一个计数 `n_demand[f]`：目的地是 `f` 的梯内乘客数，加上在 `f` 层等候的乘客数。`has_work(d)` 检查第三种需求，即本层方向为 `d` 的等候乘客，并扫描电梯前方的 `n_demand`。规则有三个推论：

- 定方向在停靠之前。所以在最后一位上行的梯内乘客下梯的楼层，电梯可以在同一个 tick 里调头，并让要下行的乘客上梯（示例的 tick 3）。正在下梯的这位乘客不算上方的需求：他的目的地就是电梯所在的楼层，而不在它前方。
- 梯内乘客会被一路送到目的地：乘客只按电梯的方向上梯，所以目的地在前方，在那里算作需求；而前方有需求时电梯不会调头。
- 电梯永远不会移出楼外，所以代码不需要边界检查。只有前方有需求时电梯才移动，而前方的需求要么是电梯前方某层的 `n_demand`，要么是本层一位目的地在电梯前方的等候乘客；无论哪种，下一层都存在。

扫描每个 tick 花 $`O(n_{floors})`$，`T` 个 tick 总共花 $`O(m \log m + T \cdot n_{floors})`$。

```python
def simulate_look(n_floors: int, requests: list[Request]) -> list[int]:
    """Delivery tick of every request, in input order, for one car that starts on floor 0,
    turns around as soon as no work lies ahead and idles when there is no work."""
    if not requests:
        return []
    arrivals = sorted(range(len(requests)), key=lambda i: (requests[i].time, i))
    waiting = {UP: [[] for _ in range(n_floors)], DOWN: [[] for _ in range(n_floors)]}  # waiting[d][f]
    bound_for = [[] for _ in range(n_floors)]  # bound_for[f]: the riders whose destination is f
    n_demand = [0] * n_floors  # riders bound for floor f plus passengers waiting on floor f
    delivered = [-1] * len(requests)
    n_undelivered, next_arrival = len(requests), 0
    floor, direction, t = 0, UP, 0

    def has_work(d: int) -> bool:
        """True if work lies in direction d: a passenger waiting here with direction d, or any demand beyond."""
        beyond = range(floor + 1, n_floors) if d == UP else range(floor)
        # warning: a passenger waiting beyond counts whichever way they go, or a car with no other work never fetches them
        return bool(waiting[d][floor]) or any(n_demand[f] for f in beyond)

    while n_undelivered:
        # first the passengers of tick t appear
        while next_arrival < len(arrivals) and requests[arrivals[next_arrival]].time == t:
            i = arrivals[next_arrival]
            waiting[direction_of(requests[i])][requests[i].origin].append(i)
            n_demand[requests[i].origin] += 1
            next_arrival += 1
        # then the direction: keep it while work lies ahead, else turn toward work behind
        if not has_work(direction) and has_work(-direction):
            direction = -direction
        # then the action: a stop, a move toward work, or an idle tick
        if bound_for[floor] or waiting[direction][floor]:
            for i in bound_for[floor]:
                delivered[i] = t
            n_undelivered -= len(bound_for[floor])
            n_demand[floor] -= len(bound_for[floor]) + len(waiting[direction][floor])
            bound_for[floor] = []
            for i in waiting[direction][floor]:
                bound_for[requests[i].destination].append(i)
                n_demand[requests[i].destination] += 1
            waiting[direction][floor] = []
        elif has_work(direction):
            floor += direction
        t += 1
    return delivered
```

<details>
<summary>English Original</summary>

**`n_demand` and `has_work`.** Of the three kinds of work in the statement, two concern a floor beyond the car: a
rider bound for it, or a passenger waiting on it, whichever way they go. Both only ask whether somebody needs that
floor, so the car keeps one count per floor, `n_demand[f]`: the riders bound for `f` plus the passengers waiting on
`f`. `has_work(d)` checks the third kind, the passengers waiting here with direction `d`, and scans `n_demand`
beyond the car. Three consequences of the rules:

- The direction step comes before the stop, so on the floor where its last rider going up gets off, the car can turn
  and board passengers going down in the same tick (tick 3 of the example). The rider getting off is not work above
  the car: their destination is the car's floor, not beyond it.
- A rider is carried straight to their destination: riders board in the car's direction, so their destination lies
  ahead, where it counts as work, and the car does not turn while work lies ahead.
- A move never leaves the building, so the code needs no bounds check. The car moves only when work lies ahead, and
  work ahead is either demand on a floor beyond the car or a passenger here whose destination lies beyond the car;
  either way the next floor exists.

The scan costs $`O(n_{floors})`$ per tick, $`O(m \log m + T \cdot n_{floors})`$ for `T` ticks in all.

</details>

### Part 3

只有停靠这一步变了。新乘客排到队尾，没上梯的乘客留在队首，所以队列 `waiting[d][f]` 始终保持出现顺序，上梯的总是它的一个前缀。空位在下梯之后再计算。现在停靠的条件是：有人下梯，或者有方向与电梯相同的等候乘客并且还有空位。没上梯的乘客仍留在 `n_demand` 里，所以电梯一直把他们算作需求，之后会回来接。

```python
def simulate_with_capacity(n_floors: int, requests: list[Request], capacity: int) -> list[int]:
    """Delivery tick of every request, in input order, for the car of Part 2 holding at most
    capacity riders."""
    if not requests:
        return []
    arrivals = sorted(range(len(requests)), key=lambda i: (requests[i].time, i))
    # waiting[d][f] is a queue in order of appearance: arrivals join at the back
    waiting = {UP: [[] for _ in range(n_floors)], DOWN: [[] for _ in range(n_floors)]}
    bound_for = [[] for _ in range(n_floors)]  # bound_for[f]: the riders whose destination is f
    n_demand = [0] * n_floors  # riders bound for floor f plus passengers waiting on floor f
    delivered = [-1] * len(requests)
    n_undelivered, n_riders, next_arrival = len(requests), 0, 0
    floor, direction, t = 0, UP, 0

    def has_work(d: int) -> bool:
        """True if work lies in direction d: a passenger waiting here with direction d, or any demand beyond."""
        beyond = range(floor + 1, n_floors) if d == UP else range(floor)
        return bool(waiting[d][floor]) or any(n_demand[f] for f in beyond)

    while n_undelivered:
        # first the passengers of tick t appear
        while next_arrival < len(arrivals) and requests[arrivals[next_arrival]].time == t:
            i = arrivals[next_arrival]
            waiting[direction_of(requests[i])][requests[i].origin].append(i)
            n_demand[requests[i].origin] += 1
            next_arrival += 1
        # then the direction, as in Part 2
        if not has_work(direction) and has_work(-direction):
            direction = -direction
        # then the action
        getting_off, queue = bound_for[floor], waiting[direction][floor]
        if getting_off or queue and n_riders < capacity:  # warning: a full car with nobody to drop off passes by
            for i in getting_off:
                delivered[i] = t
            bound_for[floor] = []
            n_undelivered -= len(getting_off)
            n_riders -= len(getting_off)
            room = capacity - n_riders  # warning: counted after the drop-offs, so the places they free are taken now
            boarding, waiting[direction][floor] = queue[:room], queue[room:]
            for i in boarding:
                bound_for[requests[i].destination].append(i)
                n_demand[requests[i].destination] += 1
            n_riders += len(boarding)
            n_demand[floor] -= len(getting_off) + len(boarding)
        elif has_work(direction):
            floor += direction
        t += 1
    return delivered
```

<details>
<summary>English Original</summary>

Only the stop changes. A queue `waiting[d][f]` stays in order of appearance, because new passengers join at the back
and the ones left behind stay at the front, so boarding takes a prefix of it. The room is counted after the
drop-offs. A stop now needs somebody getting off, or somebody waiting in the car's direction while there is room. A
passenger left behind stays in `n_demand`, so the car keeps counting them as work and comes back.

</details>

### Part 4

乘客一旦分配，就只和他的电梯有关，电梯之间也互不影响：每部电梯都是一部只看自己乘客的 Part 3 电梯。所以代码是一个 `Car` 类，包含 Part 3 的状态和两步动作，再加上 `n_assigned`，即分配给它、还在等候或还在梯内的乘客数，用来判断电梯是否无任务。新乘客逐个分配，一位分配完才看下一位。所以一部无任务的电梯接下某个 tick 的第一位乘客后，对第二位乘客来说它就有任务了。

```python
class Car:
    """One car with the rules of Part 3; it sees only the passengers assigned to it."""

    def __init__(self, n_floors: int, capacity: int, floor: int, requests: list[Request]) -> None:
        self.n_floors, self.capacity, self.requests = n_floors, capacity, requests
        self.floor, self.direction = floor, UP
        self.waiting = {UP: [[] for _ in range(n_floors)], DOWN: [[] for _ in range(n_floors)]}
        self.bound_for = [[] for _ in range(n_floors)]
        self.n_demand = [0] * n_floors
        self.n_riders = 0
        self.n_assigned = 0  # assigned passengers who are still waiting or riding

    def is_good_match(self, request: Request) -> bool:
        """True if this car is free, or is moving in request's direction with its origin here or ahead."""
        d = direction_of(request)
        # free, or already going the passenger's way with the origin here or ahead
        return self.n_assigned == 0 or self.direction == d and (request.origin - self.floor) * d >= 0

    def assign(self, i: int) -> None:
        """Assigns request i to this car's waiting queue and updates its demand and assigned counts."""
        request = self.requests[i]
        self.waiting[direction_of(request)][request.origin].append(i)
        self.n_demand[request.origin] += 1
        self.n_assigned += 1

    def has_work(self, d: int) -> bool:
        """True if work lies in direction d: a passenger waiting here with direction d, or any demand beyond."""
        beyond = range(self.floor + 1, self.n_floors) if d == UP else range(self.floor)
        return bool(self.waiting[d][self.floor]) or any(self.n_demand[f] for f in beyond)

    def step(self, t: int, delivered: list[int]) -> int:
        """The direction and action steps of tick t; returns how many passengers got off."""
        if not self.has_work(self.direction) and self.has_work(-self.direction):
            self.direction = -self.direction
        floor = self.floor
        getting_off, queue = self.bound_for[floor], self.waiting[self.direction][floor]
        if not getting_off and not (queue and self.n_riders < self.capacity):
            if self.has_work(self.direction):
                self.floor += self.direction
            return 0
        for i in getting_off:
            delivered[i] = t
        self.bound_for[floor] = []
        self.n_riders -= len(getting_off)
        room = self.capacity - self.n_riders
        boarding, self.waiting[self.direction][floor] = queue[:room], queue[room:]
        for i in boarding:
            self.bound_for[self.requests[i].destination].append(i)
            self.n_demand[self.requests[i].destination] += 1
        self.n_riders += len(boarding)
        self.n_demand[floor] -= len(getting_off) + len(boarding)
        self.n_assigned -= len(getting_off)
        return len(getting_off)


def simulate_cars(n_floors: int, requests: list[Request], capacity: int,
                  starts: list[int]) -> list[tuple[int, int]]:
    """(car, delivery tick) of every request, in input order."""
    if not requests:
        return []
    cars = [Car(n_floors, capacity, floor, requests) for floor in starts]
    arrivals = sorted(range(len(requests)), key=lambda i: (requests[i].time, i))
    car_of, delivered = [-1] * len(requests), [-1] * len(requests)
    n_undelivered, next_arrival, t = len(requests), 0, 0
    while n_undelivered:
        # first the passengers of tick t appear and are assigned one by one, before any car acts
        while next_arrival < len(arrivals) and requests[arrivals[next_arrival]].time == t:
            i = arrivals[next_arrival]
            request = requests[i]
            # good matches before the others, then the nearest, then the smaller index
            car_of[i] = min(range(len(cars)), key=lambda k: (not cars[k].is_good_match(request),
                                                             abs(cars[k].floor - request.origin), k))
            cars[car_of[i]].assign(i)  # warning: from now on this car is busy for the later passengers of the tick
            next_arrival += 1
        # then every car takes its own direction and action steps
        for car in cars:
            n_undelivered -= car.step(t, delivered)
        t += 1
    return list(zip(car_of, delivered))
```

<details>
<summary>English Original</summary>

Once assigned, a passenger concerns only their car, and the cars never interact: each one is a Part 3 car that sees
its own passengers. So the code is a `Car` class with the Part 3 state and steps, plus `n_assigned`, the number of its
passengers still waiting or riding, which tells whether the car is free. New passengers are assigned one by one, each
before the next is looked at, so a free car that takes the first passenger of a tick is busy for the second.

</details>

### 追问

- 在线运行：做成一个对象，提供 `tick(new_requests)`，返回这个 tick 里的动作，用来处理模拟过程中陆续到来的请求。
- 跳过所有电梯都只在移动或空闲的 tick：直接跳到下一次到达，或者下一个有需求的楼层，让代价取决于事件数而不是 tick 数。
- 用 $`O(1)`$ 判断前方有没有需求：维护电梯上方和下方的需求总数，每次移动时用离开或进入的那一层的 `n_demand` 更新这两个数。
- 开关门：一次停靠持续 `s` 个 tick，停靠期间在本层出现的乘客仍然可以上梯。
- 按预计接客时间分配：把新乘客加进每部电梯的路线，各模拟一遍，选最早接到他的电梯；再和 Part 4 的规则比较平均等候时间和最长等候时间。

<details>
<summary>English Original</summary>

- Run online: an object with `tick(new_requests)` that returns the actions of that tick, for requests that arrive while
  the simulation runs.
- Skip the ticks in which every car only moves or idles: jump to the next arrival or the next floor with demand, so
  the cost follows the number of events instead of the number of ticks.
- Answer "work ahead" in $O(1)$: keep the demand above and below the car, and update both by `n_demand` of the floor
  the car leaves or enters on every move.
- Doors: a stop lasts `s` ticks, and passengers who appear on the floor during the stop can still board.
- Dispatch by estimated pickup time: simulate each car's route with the new passenger added and pick the earliest
  pickup; compare the mean and the worst waiting time with the rule of Part 4.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random


def naive(n_floors, requests, look, capacity=None, starts=(0,)):
    """The statement read literally: every tick rescans every passenger.
    Returns (car of each passenger, delivery tick of each passenger, per-car log of (floor, dir, action))."""
    n = len(requests)
    sign = lambda x: (x > 0) - (x < 0)
    way = [sign(r.destination - r.origin) for r in requests]
    state = ["unseen"] * n  # unseen -> waiting -> riding -> delivered
    car_of, delivered = [None] * n, [None] * n
    floors, dirs, logs = list(starts), [UP] * len(starts), [[] for _ in starts]
    t = 0
    while any(s != "delivered" for s in state):
        assert t < 10_000
        # 1. arrivals, assigned in index order (with one car, always car 0)
        for i in range(n):
            if requests[i].time != t:
                continue
            state[i] = "waiting"

            def good(k):
                free = not any(car_of[j] == k and state[j] in ("waiting", "riding") for j in range(n))
                return free or dirs[k] == way[i] and sign(requests[i].origin - floors[k]) in (0, way[i])

            pool = [k for k in range(len(floors)) if good(k)] or list(range(len(floors)))
            car_of[i] = min(pool, key=lambda k: (abs(floors[k] - requests[i].origin), k))
        for k in range(len(floors)):
            f = floors[k]
            riding = [i for i in range(n) if car_of[i] == k and state[i] == "riding"]
            waiting = [i for i in range(n) if car_of[i] == k and state[i] == "waiting"]

            def work(d):
                return (any(sign(requests[i].destination - f) == d for i in riding)
                        or any(sign(requests[i].origin - f) == d for i in waiting)
                        or any(requests[i].origin == f and way[i] == d for i in waiting))

            # 2. direction
            if not look:
                if f == n_floors - 1 and dirs[k] == UP or f == 0 and dirs[k] == DOWN:
                    dirs[k] = -dirs[k]
            elif not work(dirs[k]) and work(-dirs[k]):
                dirs[k] = -dirs[k]
            d = dirs[k]
            # 3. action
            off = [i for i in riding if requests[i].destination == f]
            here = sorted((i for i in waiting if requests[i].origin == f and way[i] == d),
                          key=lambda i: (requests[i].time, i))
            room = len(here) if capacity is None else capacity - len(riding) + len(off)
            if off or here and room > 0:
                for i in off:
                    state[i], delivered[i] = "delivered", t
                for i in here[:room]:
                    state[i] = "riding"
                logs[k].append((f, d, "stop"))
            elif not look or work(d):
                floors[k] += d
                logs[k].append((f, d, "move"))
            else:
                logs[k].append((f, d, "idle"))
        t += 1
    return car_of, delivered, logs


def rows(log):
    return [f"{f} {'up' if d == UP else 'down'} {action}" for f, d, action in log]


R = Request

# the examples of the statement, results and traces
ex = [R(0, 1, 2), R(1, 2, 0), R(8, 0, 3)]
assert simulate_sweep(4, ex) == [3, 9, 13]
assert rows(naive(4, ex, look=False)[2][0]) == [
    "0 up move", "1 up stop", "1 up move", "2 up stop", "2 up move", "3 down move", "2 down stop",
    "2 down move", "1 down move", "0 up stop", "0 up move", "1 up move", "2 up move", "3 down stop"]
assert simulate_look(4, ex) == [3, 6, 12]
assert rows(naive(4, ex, look=True)[2][0]) == [
    "0 up move", "1 up stop", "1 up move", "2 down stop", "2 down move", "1 down move", "0 down stop",
    "0 down idle", "0 up stop", "0 up move", "1 up move", "2 up move", "3 up stop"]

ex = [R(0, 0, 1), R(0, 0, 1), R(0, 0, 1), R(2, 1, 0)]
assert simulate_with_capacity(3, ex, 2) == [2, 2, 6, 4]
assert simulate_with_capacity(3, ex, 4) == simulate_look(3, ex) == [2, 2, 2, 4]
assert rows(naive(3, ex, look=True, capacity=2)[2][0]) == [
    "0 up stop", "0 up move", "1 down stop", "1 down move", "0 up stop", "0 up move", "1 up stop"]

ex = [R(0, 3, 4), R(0, 1, 0), R(1, 3, 4), R(1, 1, 0)]
assert simulate_cars(5, ex, 4, [0, 1]) == [(1, 4), (0, 3), (1, 4), (0, 3)]
car_of, _, logs = naive(5, ex, look=True, capacity=4, starts=(0, 1))
assert car_of == [1, 0, 1, 0]
assert rows(logs[0]) == ["0 up move", "1 down stop", "1 down move", "0 down stop", "0 down idle"]
assert rows(logs[1]) == ["1 up move", "2 up move", "3 up stop", "3 up move", "4 up stop"]

# edge cases
for fn in (simulate_sweep, simulate_look):
    assert fn(5, []) == []
    assert fn(2, [R(0, 0, 1)]) == [2]                      # boards in tick 0, moves, gets off
    assert fn(3, [R(0, 2, 0)]) == [5]                      # up to floor 2, turn and board there, back down
assert simulate_with_capacity(5, [], 1) == [] and simulate_cars(5, [], 1, [0, 3]) == []
assert simulate_sweep(3, [R(0, 0, 1), R(0, 0, 2)]) == [2, 4]        # one stop serves both
assert simulate_with_capacity(3, [R(0, 0, 1), R(0, 0, 2)], 1) == [2, 7]
assert simulate_look(3, [R(5, 0, 1)]) == [7]                        # idle until the passenger appears
assert simulate_sweep(3, [R(5, 0, 1)]) == [10]                      # the sweeping car is away at tick 5
assert simulate_cars(4, [R(0, 3, 0)], 1, [0, 3]) == [(1, 4)]        # the nearer free car


# random comparison with the literal simulator
def random_requests(rng, n_floors, n_requests, last_time):
    out = []
    for _ in range(n_requests):
        origin = rng.randrange(n_floors)
        destination = rng.choice([f for f in range(n_floors) if f != origin])
        out.append(R(rng.randint(0, last_time), origin, destination))
    return out


rng = random.Random(2026)
seen = dict(look_differs=0, capacity_binds=0, cars_differ=0)
for _ in range(1500):
    n_floors = rng.randint(2, 7)
    requests = random_requests(rng, n_floors, rng.randint(0, 8), 12)
    capacity = rng.randint(1, 3)
    starts = [rng.randrange(n_floors) for _ in range(rng.randint(1, 3))]
    sweep, look = simulate_sweep(n_floors, requests), simulate_look(n_floors, requests)
    limited, cars = simulate_with_capacity(n_floors, requests, capacity), simulate_cars(n_floors, requests, capacity, starts)
    assert sweep == naive(n_floors, requests, look=False)[1], (n_floors, requests)
    assert look == naive(n_floors, requests, look=True)[1], (n_floors, requests)
    assert limited == naive(n_floors, requests, look=True, capacity=capacity)[1], (n_floors, requests, capacity)
    car_of, delivered, _ = naive(n_floors, requests, look=True, capacity=capacity, starts=starts)
    assert cars == list(zip(car_of, delivered)), (n_floors, requests, capacity, starts)
    assert [d for _, d in simulate_cars(n_floors, requests, capacity, [0])] == limited
    for i, r in enumerate(requests):
        for result in (sweep, look, limited):
            assert result[i] >= r.time + abs(r.destination - r.origin) + 1   # board, ride, get off
    if requests:
        t_last = max(r.time for r in requests)
        assert max(sweep) < t_last + 3 * (n_floors - 1) + 2 * len(requests)   # the bound of Part 1
    seen["look_differs"] += sweep != look
    seen["capacity_binds"] += limited != look
    seen["cars_differ"] += [d for _, d in cars] != limited
print("1500 random runs agree with the literal simulator:", seen)
assert min(seen.values()) > 300
```

</details>

</details>
