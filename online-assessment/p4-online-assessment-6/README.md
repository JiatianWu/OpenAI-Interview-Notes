# Online Assessment 6

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Online assessment | ★☆☆☆☆ | Medium | SWE | simulation, geometry, prefix-sum | 2 independent parts |
<!-- meta:end -->

## Problem

Two independent problems, each auto-graded against hidden tests; neither builds on the other. Solve each as a
function with the stated signature.

### Part 1 — The Circle Around a Looping Robot

A robot stands at the origin `(0, 0)` of an endless plane. It faces east, the direction of growing `x`; north is
the direction of growing `y`. A *program* is a string over three commands:

- `F` moves the robot by one unit in the direction it faces;
- `L` turns it by 90 degrees to the left (counter-clockwise: east, north, west, south, east), without moving;
- `R` turns it by 90 degrees to the right (clockwise), without moving.

The robot carries out the program command by command, then starts it again from the first command, and repeats it
forever. Return the squared radius of the smallest circle centred at the origin such that the robot is never
outside it, or `None` if there is no such circle because the robot gets arbitrarily far from the origin.

```py
def bounding_radius_sq(program: str) -> int | None:
    """1 <= len(program) <= 10**5, program uses only "F", "L" and "R". Returns the squared radius of the
    smallest circle around the origin that contains the robot at all times, or None if there is none."""
```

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

### Part 2 — Least Starting Health

A game character walks through rooms in a fixed order. Entering room `i` changes the character's health by
`effects[i]`: a negative value is damage, a positive value heals, and 0 changes nothing. The character starts with
a whole number of health points, at least 1, and survives if its health is at least 1 after every room; health has
no upper limit. Return the least starting health with which the character survives all the rooms. With no rooms,
the answer is 1.

```py
def min_start_health(effects: list[int]) -> int:
    """0 <= len(effects) <= 10**5, -10**9 <= effects[i] <= 10**9. Returns the least starting health, at
    least 1, that leaves the character at least 1 health point after every room."""
```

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

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding, part by part:

- Part 1: that the circle is centred at the origin, so the answer is the largest squared distance from the origin
  that the robot ever reaches, and what to return for a robot that drifts away.
- Part 2: that health is checked after every room, not only after the last one, and that the start must be at
  least 1 even when no room does damage.

### Part 1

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

### Part 2

With the starting health `h`, the health after the first `k` rooms is `h + total_k`, where the *prefix sum*
`total_k = effects[0] + ... + effects[k-1]`, and `total_0 = 0`. The character survives exactly when
`h + total_k >= 1` for every `k` from 1 to `n`, and the rule that the start is at least 1 is the same condition
for `k = 0`. So `h >= 1 - total_k` for every `k` from 0 to `n`, and the least such `h` is
`1 - min(total_0, ..., total_n)`. The worst single room does not decide: in the example, room 2 alone needs a start
of 3, but the first four rooms lose 4 points in total and need a start of 5. One pass that keeps the running total
and its minimum takes `O(n)` time and constant extra memory.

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

### Follow-ups

- Part 1 with many programs at once: every answer is independent, so the time is linear in the total length.
- Part 1 counting the distinct points a robot that stays near the origin stands on: put the points of the four runs
  into a set.
- Part 2 with health capped at `cap`, so that healing beyond it is lost: walk the rooms backwards with
  `need = max(1, need - effect)`, the least health needed before each room; no start works once `need` exceeds
  `cap`.
- Part 2 when the character may take the rooms in any order: the healing rooms first is best, and the answer becomes
  `max(1, 1 - sum(effects))`.

<details>
<summary>Checks (runnable)</summary>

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
