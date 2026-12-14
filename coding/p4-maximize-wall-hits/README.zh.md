# 数轴上的最多撞墙次数

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 在线测评 | ★☆☆☆☆ | 困难 | SWE | greedy, sorting, two-pointers | 2 个部分 |
<!-- meta:end -->

## 题目

一个行者从整数数轴上的点 `0` 出发。对整数 `g`，*间隙*（gap）`g` 是点 `g` 和点 `g + 1` 之间的单位线段，所以间隙 `-1` 紧挨在起点左边，间隙 `0` 紧挨在起点右边。有些间隙里立着一堵*墙*（wall）：`walls` 把每个这样的间隙映射到这堵墙的*厚度*（thickness），厚度是正整数。一*步*（step）把行者移到左右相邻的某个点上，同时跨过这两点之间的间隙。这一步的*花费*（cost）是该间隙里墙的厚度；间隙里没有墙时，花费是 `1`。穿过墙的一步算一次*撞墙*（hit）。每走完一步，行者都可以掉头。*走法*（walk）是从 `0` 出发的有限步序列，可以一步也不走。走法各步的花费之和不超过预算 `energy` 时，称它*在预算之内*（fits the budget）。两个 Part 都求在预算之内的走法最多能撞墙多少次，区别在于撞墙之后墙会怎样。

<details>
<summary>English Original</summary>

A walker starts at the point `0` of the integer number line. For an integer `g`, *gap* `g` is the unit segment
between the points `g` and `g + 1`, so gap `-1` lies just left of the start and gap `0` just right of it. Some gaps
hold a *wall*: `walls` maps each such gap to the *thickness* of its wall, a positive integer. A *step* moves the
walker to one of the two neighbouring points, across the gap between them. Its *cost* is the thickness of the wall
in that gap, or `1` if the gap holds no wall, and a step across a wall is a *hit*. The walker may turn around after
any step. A *walk* is a finite sequence of steps from `0`, possibly empty, and it *fits* a budget `energy` if the
costs of its steps add up to at most `energy`. Both parts ask for the largest number of hits of a walk that fits
the budget; they differ in what a hit does to the wall.

</details>

### Part 1 —— 立着不倒的墙

本部分的墙无法摧毁，所以上面的规则对走法的每一步都成立：在同一堵墙两侧来回走，每穿过一次就算一次撞墙，来回多少次都算。返回在预算之内的走法最多能撞墙多少次；一次也撞不到时返回 `0`。

数据范围：最多 `2 * 10**5` 堵墙；每个间隙 `g` 满足 `-10**9 <= g < 10**9`；每个厚度满足 `1 <= thickness <= 10**9`；`0 <= energy <= 10**18`。

```py
def max_wall_hits(walls: dict[int, int], energy: int) -> int:
    """0 <= len(walls) <= 2 * 10**5, -10**9 <= g < 10**9 for every gap g, 1 <= thickness <= 10**9,
    0 <= energy <= 10**18. Returns the largest number of hits of a walk from 0 that costs at most energy;
    every crossing of a wall is a hit."""
```

例如（每堵墙画成 `|厚度|`，夹在它所在间隙的两个点之间）：

```text
walls = {-3: 3, 1: 4, 3: 2, 9: 1}

 -3 |3|  -2      -1       0       1 |4|   2       3 |2|   4       5       6       7       8       9 |1|  10

max_wall_hits(walls, 12) == 4
  0 -> 1 -> 2 -> 3      花费 1 + 4 + 1 = 6；1 -> 2 这一步跨过间隙 1：撞墙 1 次
  3 -> 4 -> 3 -> 4      花费 2 + 2 + 2 = 6；穿过间隙 3 的墙三次：共花费 12，撞墙 4 次
  只在间隙 1 来回只能撞 2 次（1 + 4 + 4），只在间隙 -3 来回能撞 3 次（2 + 3 + 3 + 3）
max_wall_hits(walls, 20) == 9
  0 -> 1 -> ... -> 9    花费 7 + 4 + 2 = 13（7 步不穿墙，再加间隙 1 和 3）：撞墙 2 次
  9 -> 10 -> 9 -> ...   穿过间隙 9 的墙七次，花费 7：共花费 20，撞墙 9 次
max_wall_hits(walls, 4) == 0          无论往哪边走，第一次撞墙都要花费 5
```

<details>
<summary>English Original</summary>

Walls are indestructible, so the rules above hold for every step of a walk: going back and forth over one wall
scores a hit on each pass, however long it goes on. Return the largest number of hits of a walk that fits the
budget, `0` if no wall can be hit.

Example, with each wall drawn as `|thickness|` between the two points of its gap:

```text
walls = {-3: 3, 1: 4, 3: 2, 9: 1}

 -3 |3|  -2      -1       0       1 |4|   2       3 |2|   4       5       6       7       8       9 |1|  10

max_wall_hits(walls, 12) == 4
  0 -> 1 -> 2 -> 3      costs 1 + 4 + 1 = 6; the step 1 -> 2 crosses gap 1: 1 hit
  3 -> 4 -> 3 -> 4      costs 2 + 2 + 2 = 6; three crossings of gap 3: 4 hits for 12
  staying at gap 1 gives 2 hits (1 + 4 + 4), staying at gap -3 gives 3 (2 + 3 + 3 + 3)
max_wall_hits(walls, 20) == 9
  0 -> 1 -> ... -> 9    costs 7 + 4 + 2 = 13 (7 free steps, then gaps 1 and 3): 2 hits
  9 -> 10 -> 9 -> ...   seven crossings of gap 9 cost 7: 9 hits for 20
max_wall_hits(walls, 4) == 0          the first hit on either side costs 5
```

</details>

### Part 2 —— 会碎的墙

现在，墙在第一次被撞时碎掉。撞碎它的那一步和 Part 1 一样：花费等于墙的厚度，算一次撞墙。此后这个间隙和没有墙的间隙一样，跨过它花费 `1`，不算撞墙。返回在预算之内的走法最多能撞墙多少次，也就是最多能撞碎多少堵墙。数据范围与 Part 1 相同。

```py
def max_walls_broken(walls: dict[int, int], energy: int) -> int:
    """Limits as in max_wall_hits. A wall breaks at its first hit; a later step across its gap costs 1 and
    is not a hit. Returns the largest number of walls broken by a walk from 0 that costs at most energy."""
```

用 Part 1 的墙举例：

```text
max_walls_broken(walls, 16) == 3
  0 -> -1 -> -2 -> -3          花费 1 + 1 + 3 = 5，撞碎间隙 -3 的墙
  -3 -> -2 -> -1 -> 0          花费 3，间隙 -3 已经通了
  0 -> 1 -> 2 -> 3 -> 4        花费 1 + 4 + 1 + 2 = 8，撞碎间隙 1 和 3 的墙：共花费 16
  撞碎同样三堵墙时，先走右边要花费 8 + 4 + 5 = 17
max_walls_broken(walls, 12) == 2        0 -> 4 花费 8；撞碎第三堵墙至少要花费 14（0 -> 10）
max_walls_broken(walls, 22) == 4        先到 -3 再走回来，花费 8；然后 0 -> 10 花费 14
```

<details>
<summary>English Original</summary>

Now a wall breaks at its first hit. The step that breaks it costs its thickness and is a hit, as in Part 1;
afterwards its gap is like a gap without a wall, so a step across it costs `1` and is not a hit. Return the largest
number of hits of a walk that fits the budget, which is the largest number of walls it breaks.

Example, with the walls of Part 1:

```text
max_walls_broken(walls, 16) == 3
  0 -> -1 -> -2 -> -3          costs 1 + 1 + 3 = 5 and breaks the wall in gap -3
  -3 -> -2 -> -1 -> 0          costs 3, gap -3 is open now
  0 -> 1 -> 2 -> 3 -> 4        costs 1 + 4 + 1 + 2 = 8 and breaks the walls in gaps 1 and 3: 16 in all
  the same three walls, right side first, cost 8 + 4 + 5 = 17
max_walls_broken(walls, 12) == 2        0 -> 4 costs 8; a third wall costs at least 14 (0 -> 10)
max_walls_broken(walls, 22) == 4        to -3 and back for 8, then 0 -> 10 for 14
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点：预算是上限，能量可以有剩余，而且要越过一堵墙只能穿过它；Part 2 中墙碎之后，它所在的间隙花费 `1`，和没有墙的间隙一样。

<details>
<summary>English Original</summary>

Worth confirming before coding: that the budget is a cap, so energy may be left over, and that a wall can only be
passed by crossing it; and, in Part 2, that a broken wall's gap costs `1` afterwards, like any gap without a wall.

</details>

### Part 1

**撞墙从哪里来。** 任取一个在预算之内、至少撞墙一次的走法，设 `w` 是它穿过的最薄的墙，厚度为 `t`。不妨设 `w` 在起点右边的间隙 `d >= 0` 里。间隙 `g < 0` 里的墙是镜像情形，距离取 `d = -g - 1`，也就是从 `0` 走到紧挨这堵墙的点所需的步数。要穿过 `w`，走法必须先站到点 `d` 上；它每次只移动一个点，所以在此之前已经跨过间隙 `0, 1, ..., d - 1` 中的每一个。它第一次跨过这些间隙共花费 `reach(w)`，撞墙 `passed(w)` 次，其中每堵墙一次：

```text
reach(w)  = d + sum(walls[g] - 1 for g in range(d) if g in walls)
passed(w) = sum(1 for g in range(d) if g in walls)
```

走法其余的每次撞墙，穿过的墙都不比 `w` 薄，所以每次至少花费 `t`；其余所有步加起来最多花费 `energy - reach(w)`。因此

```text
hits <= passed(w) + floor((energy - reach(w)) / t)
```

先直接走到点 `d`、再在 `w` 两侧来回穿的走法正好达到这个上界。所以答案是所有满足 `reach(w) <= energy` 的墙中 `passed(w) + floor((energy - reach(w)) / t_w)` 的最大值；没有这样的墙时，答案是 `0`。只看最近的墙或最薄的墙都不对：在例子中，能量为 12 时间隙 3 最好，能量为 20 时间隙 9 最好。

**计算。** 在每一侧，把墙按到起点的距离排序，然后向外扫描：`passed` 数已经经过的墙，`reach` 在距离之上为每堵经过的墙加上 `t - 1`。`reach` 越往外越大，所以一侧的扫描遇到第一堵够不着的墙就可以停下。排序是主要开销：`n` 堵墙需要 `O(n log n)` 时间和 `O(n)` 内存。

```python
def max_wall_hits(walls: dict[int, int], energy: int) -> int:
    """0 <= len(walls) <= 2 * 10**5, -10**9 <= g < 10**9 for every gap g, 1 <= thickness <= 10**9,
    0 <= energy <= 10**18. Returns the largest number of hits of a walk from 0 that costs at most energy;
    every crossing of a wall is a hit."""
    # let w be the thinnest wall a walk crosses, at distance d: the walk first crosses gaps 0..d-1, for
    # reach(w) = d + sum of (t - 1) over the walls there, and every other hit costs at least t_w,
    # so hits <= passed(w) + (energy - reach(w)) // t_w, which walking to w and bouncing on it attains
    right = sorted((gap, t) for gap, t in walls.items() if gap >= 0)  # (n_right,), (distance, thickness)
    left = sorted((-gap - 1, t) for gap, t in walls.items() if gap < 0)  # (n_left,), mirrored: gap -1 at 0
    ans = 0
    for side in (right, left):
        extra = 0  # sum of (thickness - 1) over the walls passed so far
        for n_passed, (dist, thickness) in enumerate(side):
            reach = dist + extra  # the energy to stand next to this wall
            if reach > energy:  # warning: reach only grows outward, so the rest of this side is out of reach
                break
            ans = max(ans, n_passed + (energy - reach) // thickness)
            extra += thickness - 1
    return ans
```

<details>
<summary>English Original</summary>

**Where the hits come from.** Take a walk that fits the budget and hits at least once, and let `w` be the
thinnest wall it crosses, of thickness `t`. Say `w` is in gap `d >= 0`, right of the start; a wall in gap `g < 0`
is the mirror image at distance `d = -g - 1`, the number of steps from `0` to the point next to it. To cross `w`
the walk must stand on the point `d`, and since it moves one point at a time, it crosses each of the gaps
`0, 1, ..., d - 1` before. Its first crossings of these gaps cost `reach(w)` and score `passed(w)` hits, one per
wall among them:

```text
reach(w)  = d + sum(walls[g] - 1 for g in range(d) if g in walls)
passed(w) = sum(1 for g in range(d) if g in walls)
```

Every other hit crosses a wall at least as thick as `w`, so it costs at least `t`, and all the other steps
together cost at most `energy - reach(w)`. Hence

```text
hits <= passed(w) + floor((energy - reach(w)) / t)
```

and the walk that goes straight to the point `d` and then crosses `w` back and forth reaches the bound. So the
answer is the largest `passed(w) + floor((energy - reach(w)) / t_w)` over the walls with `reach(w) <= energy`, and
`0` if there are none. The nearest wall and the thinnest wall are both wrong guesses: in the example, gap 3 wins at
energy 12 and gap 9 at energy 20.

**Computing it.** On each side, sort the walls by distance from the start and walk outward: `passed` counts the
walls seen so far, and `reach` adds `t - 1` for each of them to the distance. `reach` only grows outward, so the
scan of a side stops at the first wall out of reach. Sorting dominates: `O(n log n)` time and `O(n)` memory for
`n` walls.

</details>

### Part 2

**哪些墙会碎。** 现在每堵墙最多贡献一次撞墙，也就是它第一次被穿过的那次。设走法到达的最左点是 `lo`、最右点是 `hi`。它跨过两点之间的每个间隙，所以撞碎的恰好是 `lo` 和 `hi` 之间的墙。最优走法在两侧都不必越过它撞碎的最外面那堵墙：设左边撞碎 `i` 堵、右边撞碎 `j` 堵（从起点向外数），那么 `lo` 和 `hi` 分别是左边第 `i` 堵墙和右边第 `j` 堵墙外侧的点。

**覆盖 `lo..hi` 的最便宜走法。** 它第一次跨过 `lo` 和 `hi` 之间各间隙的花费是 `|lo| + hi`，每堵墙再加 `t - 1`。不管先到哪一端，它都得折回来，跨过这一端和 `0` 之间的每个间隙，才能到达另一端：至少多走 `min(|lo|, hi)` 步。这些步每步花费 `1`，因为那里的墙此时已经碎了。先去较近的一端，折回，再去另一端，花费正好是这两项之和。设 `span(k)` 是从 `0` 到某一侧第 `k` 堵墙外侧点的距离，`pay(k)` 是单程走到那里的花费，并且 `span(0) = pay(0) = 0`。于是

```text
cost(i, j) = pay_left(i) + pay_right(j) + min(span_left(i), span_right(j))
```

**双指针。** `pay` 和 `span` 都随 `k` 增大，所以 `cost(i, j)` 随 `i` 增大，也随 `j` 增大；`j` 变大时，花得起的最大 `i` 只会变小。一个下标沿 `j` 往上走，另一个沿 `i` 往下走：排序之后只需 `O(n)` 步，总共 `O(n log n)`。例子说明了顺序为什么要紧：撞碎三堵墙时，在较近的一端 `-3` 折回花费 16，在 `4` 折回花费 17。

```python
def max_walls_broken(walls: dict[int, int], energy: int) -> int:
    """Limits as in max_wall_hits. A wall breaks at its first hit; a later step across its gap costs 1 and
    is not a hit. Returns the largest number of walls broken by a walk from 0 that costs at most energy."""
    # a walk that covers the points lo..hi breaks exactly the walls between them; the cheapest one crosses
    # every gap once (a wall at its thickness) and comes back over the nearer end at 1 per step:
    # cost(i, j) = pay_left(i) + pay_right(j) + min(span_left(i), span_right(j))

    def outward(side: list[tuple[int, int]]) -> tuple[list[int], list[int]]:
        # span[k]: distance to the far point of the k-th wall; pay[k]: energy of the one-way walk there
        span, pay, extra = [0], [0], 0  # (len(side) + 1,) each, k = 0 breaks nothing
        for dist, thickness in side:
            extra += thickness - 1
            span.append(dist + 1)
            pay.append(dist + 1 + extra)
        return span, pay

    span_r, pay_r = outward(sorted((gap, t) for gap, t in walls.items() if gap >= 0))
    span_l, pay_l = outward(sorted((-gap - 1, t) for gap, t in walls.items() if gap < 0))
    # cost grows with i and with j, so the largest affordable i only moves down as j moves up
    ans, i = 0, len(span_l) - 1
    for j in range(len(span_r)):
        while i >= 0 and pay_l[i] + pay_r[j] + min(span_l[i], span_r[j]) > energy:
            i -= 1
        if i < 0:  # warning: even with no wall on the left, j walls on the right cost too much, and so do more
            break
        ans = max(ans, i + j)
    return ans
```

<details>
<summary>English Original</summary>

**Which walls break.** A wall now scores at most one hit, at its first crossing. A walk whose leftmost point is
`lo` and whose rightmost point is `hi` crosses every gap between them, so it breaks exactly the walls between `lo`
and `hi`. A best walk need not go past the outermost wall it breaks on either side: with `i` walls broken on the
left and `j` on the right, counted outward from the start, `lo` and `hi` are the far points of the `i`-th wall on
the left and of the `j`-th wall on the right.

**The cheapest walk over `lo..hi`.** Its first crossings of the gaps between `lo` and `hi` cost `|lo| + hi`, plus
`t - 1` for each wall. Whichever end it reaches first, it has to come back across every gap between that end and
`0` to get to the other end: at least `min(|lo|, hi)` more steps, at cost `1` each, since the walls there are
broken by then. Going to the nearer end, back, and on to the other end costs exactly the sum. Let `span(k)` be the
distance from `0` to the far point of the `k`-th wall of a side and `pay(k)` the cost of the one-way walk there,
with `span(0) = pay(0) = 0`. Then

```text
cost(i, j) = pay_left(i) + pay_right(j) + min(span_left(i), span_right(j))
```

**Two pointers.** `pay` and `span` grow with `k`, so `cost(i, j)` grows with `i` and with `j`, and the largest
affordable `i` can only go down as `j` goes up. One index climbs through `j` while the other falls through `i`:
`O(n)` steps after sorting, `O(n log n)` in all. The example shows why the order matters: three walls cost 16 when
the walk turns at the nearer end, `-3`, and 17 when it turns at `4`.

</details>

### 追问

- 多个预算：Part 1 中一堵墙给出的撞墙次数是 `floor((E + c_w) / t_w)`，其中 `c_w = passed(w) * t_w - reach(w)`。这是关于 `E` 的一条直线再向下取整，而各个取整值的最大值，等于最大值的取整。由上面的证明，如果墙前面有一堵不比它厚的墙，它就不会更好；所以每一侧只有比前面所有墙都薄的墙才有用，按 `reach` 的顺序，它们的斜率 `1 / t_w` 递增。把预算排好序，当预算达到某堵墙的 `reach` 时加入它的直线，每一侧用一个*单调凸包*（monotone convex hull），就能在 `O(n log n + q log q)` 时间内回答 `q` 个预算。
- 走法必须回到 `0`：Part 1 中去程的花费要付两次，来回穿墙也必须成对，所以一堵墙给出 `2 * passed(w) + 2 * floor((energy - 2 * reach(w)) / (2 * t_w))`；Part 2 中 `lo` 和 `hi` 之间的每个间隙都要跨两次，所以 `cost(i, j) = pay_left(i) + pay_right(j) + span_left(i) + span_right(j)`。
- 返回走法本身：记下最好的墙，或最好的一对 `(i, j)`，再输出每一步。走法可能有大约 `energy` 步，所以按*游程编码*（run-length encoding）返回，写成若干个 `(direction, n_steps)` 对。

<details>
<summary>English Original</summary>

- Many budgets: in Part 1 a wall gives `floor((E + c_w) / t_w)` with `c_w = passed(w) * t_w - reach(w)`, a line in
  `E` rounded down, and the largest rounded value is the rounded largest value. By the proof, a wall is never
  better than a wall in front of it that is at most as thick, so on a side only walls thinner than every wall
  before them count, and in the order of `reach` their slopes `1 / t_w` grow. With the budgets sorted, adding each
  line once the budget reaches its `reach` lets one monotone convex hull per side answer `q` budgets in
  `O(n log n + q log q)` time.
- A walk that must end back at `0`: in Part 1 the approach is paid twice and the bounces come in pairs, so a wall
  gives `2 * passed(w) + 2 * floor((energy - 2 * reach(w)) / (2 * t_w))`; in Part 2 every gap between `lo` and `hi`
  is crossed twice, so `cost(i, j) = pay_left(i) + pay_right(j) + span_left(i) + span_right(j)`.
- Returning the walk itself: keep the best wall, or the best pair `(i, j)`, and emit the moves. A walk can have
  about `energy` steps, so return it run-length encoded, as pairs `(direction, n_steps)`.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import heapq
import random

# Part 1: the examples of the statement and edge cases
ex_walls = {-3: 3, 1: 4, 3: 2, 9: 1}
assert max_wall_hits(ex_walls, 12) == 4 and max_wall_hits(ex_walls, 20) == 9 and max_wall_hits(ex_walls, 4) == 0
assert [max_wall_hits(ex_walls, e) for e in range(4, 23)] == [0, 1, 1, 1, 2, 2, 3, 3, 4, 4, 5, 5, 6, 6, 7, 8, 9,
                                                              10, 11]
assert max_wall_hits({}, 10**18) == 0 and max_wall_hits(ex_walls, 0) == 0
assert max_wall_hits({0: 1}, 7) == 7 and max_wall_hits({-1: 2}, 7) == 3  # walls next to the start
assert max_wall_hits({0: 1}, 10**18) == 10**18
assert ex_walls == {-3: 3, 1: 4, 3: 2, 9: 1}  # the input is not changed

# Part 2: the examples of the statement and edge cases
assert max_walls_broken(ex_walls, 16) == 3 and max_walls_broken(ex_walls, 12) == 2
assert max_walls_broken(ex_walls, 22) == 4 and max_walls_broken(ex_walls, 21) == 3
assert [max_walls_broken(ex_walls, e) for e in range(4, 23)] == [0, 1, 1, 1, 2, 2, 2, 2, 2, 2, 3, 3, 3, 3, 3, 3, 3,
                                                                 3, 4]
assert max_walls_broken({}, 10**18) == 0 and max_walls_broken(ex_walls, 0) == 0
assert max_walls_broken({0: 1, -1: 1}, 2) == 1 and max_walls_broken({0: 1, -1: 1}, 3) == 2  # one step back
assert max_walls_broken({0: 5}, 10**18) == 1
assert ex_walls == {-3: 3, 1: 4, 3: 2, 9: 1}


# Part 1: the most hits of a walk for every (energy spent, point), step by step from the rules
def hits_brute(walls, energy):
    best = [{} for _ in range(energy + 1)]  # best[spent][point]: most hits of a walk that ends there
    best[0][0] = 0
    for spent in range(energy + 1):
        for point, hits in best[spent].items():
            for nxt in (point - 1, point + 1):
                gap = min(point, nxt)
                cost, gain = (walls[gap], 1) if gap in walls else (1, 0)
                if spent + cost <= energy and best[spent + cost].get(nxt, -1) < hits + gain:
                    best[spent + cost][nxt] = hits + gain
    return max(hits for layer in best for hits in layer.values())


# Part 2: cheapest energy for every (point, walls broken so far) by Dijkstra, step by step from the rules
def broken_brute(walls, energy):
    cheapest = {(0, ()): 0}
    heap = [(0, 0, ())]
    ans = 0
    while heap:
        spent, point, broken = heapq.heappop(heap)
        if cheapest[(point, broken)] < spent:
            continue
        ans = max(ans, len(broken))
        for nxt in (point - 1, point + 1):
            gap = min(point, nxt)
            if gap in walls and gap not in broken:
                cost, after = walls[gap], tuple(sorted(broken + (gap,)))
            else:
                cost, after = 1, broken
            if spent + cost <= energy and cheapest.get((nxt, after), energy + 1) > spent + cost:
                cheapest[(nxt, after)] = spent + cost
                heapq.heappush(heap, (spent + cost, nxt, after))
    return ans


rng = random.Random(0)
n_bounce = 0
for _ in range(2500):
    walls = {gap: rng.randint(1, 6) for gap in rng.sample(range(-8, 8), rng.randint(0, 6))}
    energy = rng.randint(0, 30)
    hits = max_wall_hits(walls, energy)
    assert hits == hits_brute(walls, energy), (walls, energy)
    assert max_walls_broken(walls, energy) == broken_brute(walls, energy), (walls, energy)
    n_bounce += hits > len(walls)  # more hits than walls: some wall was crossed again
assert n_bounce > 500

# at the limits: 2 * 10**5 walls far apart, thick walls, a budget of 10**18
gaps = rng.sample(range(-10**9, 10**9), 2 * 10**5)
big_walls = {gap: rng.randint(1, 10**9) for gap in gaps}
assert max_walls_broken(big_walls, 10**18) == len(big_walls)
t_min = min(big_walls.values())  # every hit costs at least t_min, and reaching any wall costs below 10**15
assert 10**18 // t_min - 10**15 <= max_wall_hits(big_walls, 10**18) <= 10**18 // t_min
n = 2 * 10**5
# thickness n - g in gap g: the last wall, of thickness 1, wins; reaching it costs n - 1 + n * (n - 1) / 2
# and scores n - 1 hits, and every further unit of energy is one more hit
assert max_wall_hits({gap: n - gap for gap in range(n)}, 10**18) == 10**18 - n * (n - 1) // 2
n = 10**5
# n walls of thickness 1 on each side: all of one side, then (energy - n) // 2 more by the way back
assert max_walls_broken({gap: 1 for gap in range(-n, n)}, 150000) == 125000
print("all checks passed")
```

</details>

</details>
