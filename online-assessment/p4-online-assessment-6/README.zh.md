# 在线测评（OA）6

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★☆☆☆☆ | 中等 | SWE | simulation, geometry, prefix-sum | 2 个独立部分 |
<!-- meta:end -->

## 题目

共两道相互独立的子题，每道题都由隐藏测试用例自动评分，两道题互不依赖。请按给定的函数签名，把每道题实现为一个函数。

<details>
<summary>English Original</summary>

Two independent problems, each auto-graded against hidden tests; neither builds on the other. Solve each as a
function with the stated signature.

</details>

### Part 1 —— 包住循环机器人的圆

一个机器人站在无限大平面的原点 `(0, 0)`，面朝东方，也就是 `x` 增大的方向；北方是 `y` 增大的方向。*程序*（program）是由三种指令组成的字符串：

- `F`：机器人朝它面对的方向移动一个单位；
- `L`：机器人原地向左转 90 度（逆时针：东、北、西、南、东）；
- `R`：机器人原地向右转 90 度（顺时针）。

机器人逐条执行程序，执行完最后一条指令后，再从第一条指令重新开始，如此永远重复下去。以原点为圆心画圆，要求机器人在任何时刻都不在圆外。返回满足要求的最小圆的半径的平方。如果机器人会离原点任意远，就不存在这样的圆，这时返回 `None`。

数据范围：`1 <= len(program) <= 10**5`，`program` 只含 `"F"`、`"L"` 和 `"R"`。

```py
def bounding_radius_sq(program: str) -> int | None:
    """1 <= len(program) <= 10**5, program uses only "F", "L" and "R". Returns the squared radius of the
    smallest circle around the origin that contains the robot at all times, or None if there is none."""
```

例如：

```text
bounding_radius_sq("FFRF") == 13
轮次   各条 F 指令到达的点                    这一轮结束时
1      (1, 0)    (2, 0)    (2, -1)            (2, -1)，面朝南
2      (2, -2)   (2, -3)   (1, -3)            (1, -3)，面朝西
3      (0, -3)   (-1, -3)  (-1, -2)           (-1, -2)，面朝北
4      (-1, -1)  (-1, 0)   (0, 0)             (0, 0)，面朝东：第 5 轮重复第 1 轮
最远的点是 (2, -3)，距离的平方为 2 * 2 + 3 * 3 = 13

bounding_radius_sq("FFLLF") == 4       第 1 轮到达 (2, 0)，结束于 (1, 0)，面朝西；
                                       第 2 轮到达 (-1, 0)，结束于 (0, 0)，面朝东
bounding_radius_sq("FLFFRF") is None   每一轮都让机器人移动 (2, 2)，结束时仍面朝东
bounding_radius_sq("LRRL") == 0        机器人只转向，不移动
```

<details>
<summary>English Original</summary>

A robot stands at the origin `(0, 0)` of an endless plane. It faces east, the direction of growing `x`; north is
the direction of growing `y`. A *program* is a string over three commands:

- `F` moves the robot by one unit in the direction it faces;
- `L` turns it by 90 degrees to the left (counter-clockwise: east, north, west, south, east), without moving;
- `R` turns it by 90 degrees to the right (clockwise), without moving.

The robot carries out the program command by command, then starts it again from the first command, and repeats it
forever. Return the squared radius of the smallest circle centred at the origin such that the robot is never
outside it, or `None` if there is no such circle because the robot gets arbitrarily far from the origin.

Example:

```text
bounding_radius_sq("FFRF") == 13
run    points reached by its F commands       end of the run
1      (1, 0)    (2, 0)    (2, -1)            (2, -1), facing south
2      (2, -2)   (2, -3)   (1, -3)            (1, -3), facing west
3      (0, -3)   (-1, -3)  (-1, -2)           (-1, -2), facing north
4      (-1, -1)  (-1, 0)   (0, 0)             (0, 0), facing east: run 5 repeats run 1
the farthest point is (2, -3), at squared distance 2 * 2 + 3 * 3 = 13

bounding_radius_sq("FFLLF") == 4       run 1 reaches (2, 0) and ends on (1, 0) facing west,
                                       run 2 reaches (-1, 0) and ends on (0, 0) facing east
bounding_radius_sq("FLFFRF") is None   every run moves the robot by (2, 2) and leaves it facing east
bounding_radius_sq("LRRL") == 0        the robot only turns
```

</details>

### Part 2 —— 最少初始生命值

一个游戏角色按固定顺序穿过若干房间。进入房间 `i` 会让角色的生命值改变 `effects[i]`：负数表示受到伤害，正数表示恢复，0 表示没有变化。角色开始时的生命值是一个不小于 1 的整数。如果每经过一个房间之后，生命值都至少为 1，角色就能存活；生命值没有上限。返回让角色穿过所有房间并且存活的最少初始生命值。没有房间时，答案是 1。

数据范围：`0 <= len(effects) <= 10**5`，`-10**9 <= effects[i] <= 10**9`。

```py
def min_start_health(effects: list[int]) -> int:
    """0 <= len(effects) <= 10**5, -10**9 <= effects[i] <= 10**9. Returns the least starting health, at
    least 1, that leaves the character at least 1 health point after every room."""
```

例如：

```text
min_start_health([4, -6, 3, -5, 2, 7, -1]) == 5
房间                 1     2     3     4     5     6     7
变化                +4    -6    +3    -5    +2    +7    -1
初始 5：生命值       9     3     6     1     3    10     9     从不低于 1，经过房间 4 后恰好为 1
初始 4：生命值       8     2     5     0                       经过房间 4 后为 0，所以 4 不够
单个房间中伤害最大的是房间 2，它只要求初始值为 3；但房间 1 到 4 一共损失 4 点

min_start_health([3, 8]) == 1      没有房间造成伤害，但初始生命值至少为 1
```

<details>
<summary>English Original</summary>

A game character walks through rooms in a fixed order. Entering room `i` changes the character's health by
`effects[i]`: a negative value is damage, a positive value heals, and 0 changes nothing. The character starts with
a whole number of health points, at least 1, and survives if its health is at least 1 after every room; health has
no upper limit. Return the least starting health with which the character survives all the rooms. With no rooms,
the answer is 1.

Example:

```text
min_start_health([4, -6, 3, -5, 2, 7, -1]) == 5
room                 1     2     3     4     5     6     7
effect              +4    -6    +3    -5    +2    +7    -1
start 5: health      9     3     6     1     3    10     9     never below 1, and exactly 1 after room 4
start 4: health      8     2     5     0                       0 after room 4, so 4 is not enough
room 2 is the worst single room and needs only a start of 3, but rooms 1 to 4 lose 4 points in total

min_start_health([3, 8]) == 1      no room does damage, but the character starts with at least 1 point
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码之前，值得逐部分和面试官确认以下几点：

- Part 1：圆心在原点，所以答案就是机器人到过的点离原点的最大距离的平方；机器人越走越远时返回什么。
- Part 2：每经过一个房间都要检查生命值，而不只在最后一个房间之后检查；即使没有房间造成伤害，初始值也至少为 1。

<details>
<summary>English Original</summary>

Worth confirming before coding, part by part:

- Part 1: that the circle is centred at the origin, so the answer is the largest squared distance from the origin
  that the robot ever reaches, and what to return for a robot that drifts away.
- Part 2: that health is checked after every room, not only after the last one, and that the start must be at
  least 1 even when no room does damage.

</details>

### Part 1

设一轮程序让机器人移动向量 `d`，并向左转 `k` 个直角，两者都相对于这一轮开始时的位置和朝向来计算；`k` 等于 `L` 的个数减去 `R` 的个数，再对 4 取模。从别的位置、或者朝着别的方向开始的一轮，走出的路径形状不变，只是整体平移并旋转了。所以第 `t + 1` 轮让机器人移动的向量，是把 `d` 旋转 `t * k` 个直角的结果。四轮之后，朝向一共转了 `4k` 个直角，是整圈的整数倍；机器人位于 `d + rot(d) + rot^2(d) + rot^3(d)`，其中 `rot` 把向量旋转 `k` 个直角：

- `k = 0` 时，和为 `4d`；
- `k = 2` 时，四项依次是 `d, -d, d, -d`，和为 0；
- `k = 1` 或 `k = 3` 时，四项是 `d` 分别旋转 0、90、180、270 度的结果，它们相互抵消，和也为 0。

如果四轮之后机器人回到原点，它就回到了最初的状态：在原点，并且面朝东。于是运动每四轮重复一次，机器人只会站在前四轮到过的点上。否则 `k = 0` 且 `d != 0`，`4t` 轮之后机器人位于 `4t * d`，可以离原点任意远。所以，机器人始终停留在原点附近，当且仅当四轮之后它回到原点。等价地说，当且仅当一轮之后它在原点，或者不再面朝东。模拟四轮既能回答这个问题，也能同时得到半径。

在相邻的两个点之间，机器人沿一条单位线段移动。沿着一条线段，到原点距离的平方是凸函数，所以最大值在线段的某个端点取到。因此，半径的平方就是机器人站过的所有点（包括原点）上 `x * x + y * y` 的最大值。四轮共 `4 * len(program)` 步，时间是 `O(len(program))`。

```python
directions = [(1, 0), (0, 1), (-1, 0), (0, -1)]  # east, north, west, south: L adds one, R subtracts one


def bounding_radius_sq(program: str) -> int | None:
    """1 <= len(program) <= 10**5, program uses only "F", "L" and "R". Returns the squared radius of the
    smallest circle around the origin that contains the robot at all times, or None if there is none."""
    # one run moves the robot by d and turns it by k quarter turns; after four runs it has turned by 4k and
    # stands at d + rot(d) + rot^2(d) + rot^3(d), which is 4d if k == 0 and 0 otherwise, so the robot stays
    # near the origin iff four runs bring it back, and then its path repeats every four runs
    x = y = heading = 0
    ans = 0  # the origin is on the path
    for _ in range(4):
        for command in program:
            if command == "F":
                x, y = x + directions[heading][0], y + directions[heading][1]
                ans = max(ans, x * x + y * y)  # a unit step is farthest from the origin at one of its ends
            elif command == "L":
                heading = (heading + 1) % 4
            else:
                heading = (heading - 1) % 4
    if (x, y) != (0, 0):  # warning: test after four runs, not one: a robot that has turned comes back later
        return None
    return ans
```

<details>
<summary>English Original</summary>

Let one run of the program move the robot by the vector `d` and turn it by `k` quarter turns to the left, both
measured relative to its position and heading at the start of the run; `k` is the number of `L` minus the number
of `R`, modulo 4. A run that starts at another point or with another heading traces the same path, shifted to
that point and turned with that heading, so run `t + 1` moves the robot by `d` turned by `t * k` quarter turns. After four runs the heading has turned by
`4k` quarter turns, a whole number of full turns, and the robot stands at `d + rot(d) + rot^2(d) + rot^3(d)`, where
`rot` turns a vector by `k` quarter turns:

- if `k = 0`, the sum is `4d`;
- if `k = 2`, the terms are `d, -d, d, -d`, and the sum is 0;
- if `k = 1` or `k = 3`, the terms are `d` turned by 0, 90, 180 and 270 degrees, which cancel, and the sum is 0.

If four runs bring the robot back to the origin, it is back in its first state, at the origin and facing east, so
the motion repeats every four runs and the robot only ever stands on the points of the first four runs. Otherwise
`k = 0` and `d != 0`, and after `4t` runs the robot stands at `4t * d`, arbitrarily far away. So the robot stays
near the origin exactly when four runs bring it back. Equivalently, it stays near the origin exactly when one run
leaves it at the origin or not facing east; walking four runs decides this and finds the radius in the same loop.

Between two of its points the robot moves along a unit segment. Along a segment the squared distance from the
origin is a convex function, so it is largest at one end of the segment, and the squared radius is the largest
`x * x + y * y` over the points the robot stands on, the origin included. Four runs take `4 * len(program)` steps,
`O(len(program))` time.

</details>

### Part 2

设初始生命值为 `h`，经过前 `k` 个房间后，生命值为 `h + total_k`。这里 `total_k = effects[0] + ... + effects[k-1]` 是*前缀和*（prefix sum），并且 `total_0 = 0`。角色存活，当且仅当对 1 到 `n` 的每个 `k` 都有 `h + total_k >= 1`；而初始值至少为 1 这条规则，正是 `k = 0` 时的同一个条件。所以对 0 到 `n` 的每个 `k`，都要有 `h >= 1 - total_k`，满足条件的最小 `h` 是 `1 - min(total_0, ..., total_n)`。起决定作用的不是伤害最大的单个房间：在例子里，单看房间 2 只需要初始值 3，但前四个房间一共损失 4 点，需要初始值 5。遍历一次，同时维护累计和与它的最小值，时间是 `O(n)`，额外内存是常数。

```python
def min_start_health(effects: list[int]) -> int:
    """0 <= len(effects) <= 10**5, -10**9 <= effects[i] <= 10**9. Returns the least starting health, at
    least 1, that leaves the character at least 1 health point after every room."""
    # with start h the health after k rooms is h + total_k, total_k = effects[0] + ... + effects[k-1];
    # we need h + total_k >= 1 for k = 1..n and h >= 1 (k = 0, total_0 = 0), so h = 1 - min over k of total_k
    total = lowest = 0  # warning: lowest starts at total_0 = 0, since the start itself must be at least 1
    for effect in effects:
        total += effect  # warning: totals reach 10**14 in magnitude, more than a 32-bit integer holds
        lowest = min(lowest, total)
    return 1 - lowest
```

<details>
<summary>English Original</summary>

With the starting health `h`, the health after the first `k` rooms is `h + total_k`, where the *prefix sum*
`total_k = effects[0] + ... + effects[k-1]`, and `total_0 = 0`. The character survives exactly when
`h + total_k >= 1` for every `k` from 1 to `n`, and the rule that the start is at least 1 is the same condition
for `k = 0`. So `h >= 1 - total_k` for every `k` from 0 to `n`, and the least such `h` is
`1 - min(total_0, ..., total_n)`. The worst single room does not decide: in the example, room 2 alone needs a start
of 3, but the first four rooms lose 4 points in total and need a start of 5. One pass that keeps the running total
and its minimum takes `O(n)` time and constant extra memory.

</details>

### 追问

- Part 1 一次给出多个程序：每个答案相互独立，所以时间与程序的总长度成线性关系。
- Part 1 改为统计始终停留在原点附近的机器人一共站过多少个不同的点：把前四轮到过的点放进一个集合。
- Part 2 中生命值有上限 `cap`，超出上限的恢复会被浪费：从最后一个房间往前倒推，用 `need = max(1, need - effect)` 算出进入每个房间之前至少需要的生命值；一旦 `need` 超过 `cap`，任何初始值都无法存活。
- Part 2 中角色可以按任意顺序经过房间：先走所有恢复生命的房间最好，答案变为 `max(1, 1 - sum(effects))`。

<details>
<summary>English Original</summary>

- Part 1 with many programs at once: every answer is independent, so the time is linear in the total length.
- Part 1 counting the distinct points a robot that stays near the origin stands on: put the points of the four runs
  into a set.
- Part 2 with health capped at `cap`, so that healing beyond it is lost: walk the rooms backwards with
  `need = max(1, need - effect)`, the least health needed before each room; no start works once `need` exceeds
  `cap`.
- Part 2 when the character may take the rooms in any order: the healing rooms first is best, and the answer becomes
  `max(1, 1 - sum(effects))`.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random

# Examples from the statement
assert bounding_radius_sq("FFRF") == 13
assert bounding_radius_sq("FFLLF") == 4
assert bounding_radius_sq("FLFFRF") is None
assert bounding_radius_sq("LRRL") == 0
assert bounding_radius_sq("F") is None and bounding_radius_sq("L") == 0 and bounding_radius_sq("R") == 0
assert bounding_radius_sq("FL") == 2 and bounding_radius_sq("FR") == 2  # a unit square, to the left or right
assert bounding_radius_sq("FFLFFLFFLFFL") == 8  # a 2 x 2 square, closed after every run
assert bounding_radius_sq("FLRF") is None  # the turns cancel, so every run moves the robot by (2, 0)
assert bounding_radius_sq("RRFFF") == 9  # facing west after one run, back after two

assert min_start_health([4, -6, 3, -5, 2, 7, -1]) == 5
assert min_start_health([3, 8]) == 1 and min_start_health([]) == 1 and min_start_health([0, 0]) == 1
assert min_start_health([-1]) == 2 and min_start_health([5, -5]) == 1 and min_start_health([-4, 4, -4]) == 5

random.seed(0)


# Part 1: run the program again and again, with the position and the heading as complex numbers, and stop when
# the robot ends a run in a state it has ended a run in before: from then on it repeats itself, so its reach is
# final; a robot whose state never repeats within 16 runs is taken to drift away
def radius_brute(program):
    pos, facing, reach = 0j, 1 + 0j, 0
    states = {(pos, facing)}
    for _ in range(16):
        for command in program:
            if command == "F":
                pos += facing
                reach = max(reach, round(pos.real) ** 2 + round(pos.imag) ** 2)
            else:
                facing *= 1j if command == "L" else -1j
        if (pos, facing) in states:
            return reach
        states.add((pos, facing))
    return None


n_none = 0
for _ in range(3000):
    program = "".join(random.choice("FFLR") for _ in range(random.randint(1, 12)))
    expected = radius_brute(program)
    assert bounding_radius_sq(program) == expected, program
    n_none += expected is None
assert 400 < n_none < 1500
for _ in range(20):
    program = "".join(random.choice("FFLR") for _ in range(random.randint(100, 2000)))
    assert bounding_radius_sq(program) == radius_brute(program)
assert bounding_radius_sq("F" * 99999 + "L") == 2 * 99999**2  # a square of side 99999
assert bounding_radius_sq("FL" * 50000) == 2 and bounding_radius_sq("LF" * 50000) == 2
assert bounding_radius_sq("F" * 10**5) is None


# Part 2: try the starting health 1, 2, 3, ... and walk through the rooms with each
def health_brute(effects):
    start = 1
    while True:
        health = start
        for effect in effects:
            health += effect
            if health < 1:
                break
        else:
            return start
        start += 1


for _ in range(3000):
    effects = [random.randint(-9, 9) for _ in range(random.randint(0, 8))]
    assert min_start_health(effects) == health_brute(effects), effects
assert min_start_health([-10**9] * 10**5) == 10**14 + 1
assert min_start_health([10**9] * 10**5) == 1
assert min_start_health([10**9, -10**9] * 50000) == 1
assert min_start_health([-10**9, 10**9] * 50000) == 10**9 + 1
```

</details>

</details>
