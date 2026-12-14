# Online Assessment 4

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Online assessment | ★★★☆☆ | Medium | SWE | bfs, two-pointers, dp, grid, parsing | 5 independent parts |
<!-- meta:end -->

## Problem

Five independent problems, each auto-graded against hidden tests; no part builds on another. Solve each as a
function with the stated signature.

### Part 1 — Gear Directions

A *gear train* consists of `n_gears` gears numbered `0` to `n_gears - 1`. Each pair `(u, v)` in `meshes` says that
the teeth of gears `u` and `v` *mesh*. A motor turns the gear `driver` in the direction `direction`, `"cw"`
(clockwise) or `"ccw"` (counter-clockwise). A gear turns exactly when a chain of meshes links it to the driver, and
two meshing gears turn in opposite directions; every other gear stands still. If the turning gears admit no
directions that satisfy this rule, the train *jams*. Gears that stand still never jam the train, whatever their
meshes among themselves.

Return the numbers of clockwise, counter-clockwise and still gears, the driver included, or `None` if the train
jams.

```py
def gear_directions(n_gears: int, meshes: list[tuple[int, int]], driver: int,
                    direction: str) -> tuple[int, int, int] | None:
    """1 <= n_gears <= 10**5, len(meshes) <= 2 * 10**5, u != v in every pair (u, v), pairs may repeat;
    0 <= driver < n_gears, direction is "cw" or "ccw". Returns the numbers of (clockwise, counter-clockwise,
    still) gears, or None if the train jams."""
```

Example:

```text
meshes = [(3, 1), (1, 6), (6, 0), (0, 3), (6, 2), (5, 7), (7, 4), (4, 5)]

gear_directions(8, meshes, 1, "cw")  == (3, 2, 3)        1 cw; 3 and 6 ccw; 0 and 2 cw; 4, 5, 7 still
gear_directions(8, meshes, 0, "ccw") == (2, 3, 3)        0 ccw; 3 and 6 cw; 1 and 2 ccw; 4, 5, 7 still
                                                         (the ring 4, 5, 7 is not driven, so it does not jam)
gear_directions(8, meshes, 7, "cw") is None              7 cw, so 4 and 5 ccw, but 4 and 5 mesh
gear_directions(8, meshes + [(2, 0)], 1, "cw") is None   0 and 2 both turn cw, and now they mesh
```

### Part 2 — Where Two Digit-Sum Sequences Meet

The *digit sum* `s(x)` of a positive integer `x` is the sum of its decimal digits. The *digit-sum sequence* that
starts at `a` is `a, a + s(a), ...`: every term is the previous term plus the previous term's digit sum, and the
starting value is the first term. Given two starting values `a` and `b` and a bound `limit`, return the smallest
integer that is a term of both sequences and is at most `limit`, or `None` if there is no such integer.

```py
def first_common_value(a: int, b: int, limit: int) -> int | None:
    """1 <= a, b <= limit <= 10**7. Returns the smallest common term of the two digit-sum sequences that is
    at most limit, or None if there is none."""
```

Example:

```text
first_common_value(64, 83, 1000) == 115
  64, 74, 85, 98, 115, ...       74 = 64 + 6 + 4,  85 = 74 + 7 + 4,  98 = 85 + 8 + 5,  115 = 98 + 9 + 8
  83, 94, 107, 115, ...          94 = 83 + 8 + 3,  107 = 94 + 9 + 4,  115 = 107 + 1 + 0 + 7
first_common_value(64, 83, 100) is None      the first common term, 115, is above the limit
first_common_value(13, 17, 50) == 17         17 = 13 + 1 + 3, and 17 starts the second sequence
first_common_value(30, 31, 10**7) is None    the two sequences share no term up to 10**7
```

### Part 3 — Fewest Turns of a Lazy Susan

A *lazy Susan* is a round tray with `n` *slots* numbered `0` to `n - 1` around its rim, so slot `n - 1` is next to
slot `0`. Slot `i` holds a starter (`tray[i] == "S"`), a main course (`"M"`), a dessert (`"D"`) or nothing (`"."`).
A diner at the table faces slot `seat` at the start. One *turn* rotates the tray by one slot in either direction,
so that the diner, who faced slot `i`, then faces slot `(i + 1) % n` or slot `(i - 1) % n`. The diner eats three
dishes in this order: a starter, then a main course, then a dessert, each from the slot they face at that moment.
Eating takes no turn, and any number of dishes may pass the diner uneaten. Return the fewest turns needed for the
meal, or `None` if the tray holds no dish of one of the three courses.

```py
def min_rotations(tray: str, seat: int) -> int | None:
    """1 <= len(tray) <= 10**5, tray uses only "S", "M", "D" and ".", 0 <= seat < len(tray). Returns the fewest
    turns to eat a starter, a main course and a dessert in this order, or None if a course is missing."""
```

Example:

```text
slot    0 1 2 3 4 5 6 7 8 9
tray    S . M . . S D D . M         the diner faces slot 3 at the start

min_rotations("S.M..SDD.M", 3) == 6
  3 -> 2 -> 1 -> 0    3 turns, then the starter in slot 0
  0 -> 9              1 turn, then the main course in slot 9
  9 -> 8 -> 7         2 turns, then the dessert in slot 7
taking the nearest dish at every step (slot 5, then slot 2, then slot 6) costs 2 + 3 + 4 = 9 turns
```

### Part 4 — Leaves in the Wind

A *lawn* is a grid of `rows x cols` cells; `lawn[r][c]` is the number of leaves on cell `(r, c)`. Row `0` is the
northern edge and column `0` the western edge. The string `wind` lists gusts in the order they blow. A gust moves
every leaf still on the lawn by one cell in its direction: `N` one row towards row `0`, `S` one row towards row
`rows - 1`, `W` one column towards column `0`, `E` one column towards column `cols - 1`. A leaf moved off the grid
is gone for good; no later gust brings it back. Return the number of leaves on the lawn after the last gust.

```py
def leaves_left(lawn: list[list[int]], wind: str) -> int:
    """1 <= len(lawn), len(lawn[0]) <= 1000, rows have equal length, 0 <= lawn[r][c] <= 10**6;
    0 <= len(wind) <= 10**6, wind uses only "N", "E", "S", "W". Returns the number of leaves left after the
    last gust."""
```

Example:

```text
lawn        after E     after W     after W     after N
2 9 5 1     0 2 9 5     2 9 5 0     9 5 0 0     4 8 0 0
3 4 8 6     0 3 4 8     3 4 8 0     4 8 0 0     7 2 0 0
1 7 2 5     0 1 7 2     1 7 2 0     7 2 0 0     0 0 0 0

leaves_left(lawn, "EWWN") == 21    E blows 1 + 6 + 5 off the eastern edge and the next W does not bring them
                                   back; the second W blows 2 + 3 + 1 off, N blows 9 + 5 off: 53 - 32 = 21
```

### Part 5 — Password from Clue Files

A password consists of `length` characters, each a lowercase letter `a` to `z` or a digit `0` to `9`; its positions
are numbered from `1`. Clues about it are spread over text files, and `files` maps each file name to the text of
the file. Every line of a text is blank, a *comment* whose first non-blank character is `#`, or a *clue* made of
three fields separated by spaces:

- `p in chars`: the character at position `p` is one of the characters of `chars`;
- `p not chars`: the character at position `p` is none of the characters of `chars`.

Every position starts with all 36 characters as its *candidates*, and every clue about a position removes the
candidates it excludes. The clues of all files apply together, in no particular order. Return the password if
every position is left with exactly one candidate, and `None` otherwise, that is, if some position has no
candidate or several.

```py
def recover_password(length: int, files: dict[str, str]) -> str | None:
    """1 <= length <= 100; the texts have at most 10**6 characters in total; in every clue 1 <= p <= length and
    chars is a non-empty string over a-z and 0-9. Returns the password if the clues of all files leave exactly
    one candidate at every position, and None otherwise."""
```

Example:

```text
files = {
    "drawer.txt": "1 in mn\n3 in qrs\n",
    "desk.txt": "# old\n2 in 0123456789\n3 not rs\n",
    "safe.txt": "1 not n\n2 in 4a\n",
}
recover_password(3, files) == "m4q"
  position 1    in mn -> {m, n}                 not n -> {m}
  position 2    in 0123456789 -> ten digits     in 4a -> {4}
  position 3    in qrs -> {q, r, s}             not rs -> {q}
without "safe.txt", positions 1 and 2 keep several candidates: None
with a fourth file "3 in xyz", position 3 keeps no candidate: None
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding, part by part:

- Part 1: that a gear with no chain of meshes to the driver stands still and cannot jam the train, even when it
  belongs to an odd ring of still gears.
- Part 2: what to return when the sequences share no term up to the limit, and that a starting value is a term of
  its own sequence.
- Part 3: that a turn in either direction counts as one, that eating costs nothing, and that dishes may pass the
  diner uneaten.
- Part 4: that a leaf blown off never comes back, so the extremes of the drift matter, not only its final value.
- Part 5: that the clues of all files apply together, so the order of the files does not matter, and what to
  return when a position keeps no candidate or several.

### Part 1

The gears that turn are those reachable from the driver, and along a chain of meshes the direction alternates. So
a breadth-first search from the driver gives every gear it reaches the direction opposite to the gear it was
reached from. The rule then holds for every mesh exactly when no mesh joins two gears of the same direction. A mesh
that does closes a cycle of odd length, and an odd cycle admits no alternating directions at all, so the train
jams. This is the test for a *bipartite graph*, restricted to the connected component of the driver. Every gear and
every mesh is handled once, so the time is `O(n_gears + len(meshes))`.

```python
from collections import deque

STILL, CW, CCW = 0, 1, -1  # CCW == -CW, so a meshing neighbour of u turns -turn[u]


def gear_directions(n_gears: int, meshes: list[tuple[int, int]], driver: int,
                    direction: str) -> tuple[int, int, int] | None:
    """1 <= n_gears <= 10**5, len(meshes) <= 2 * 10**5, u != v in every pair (u, v), pairs may repeat;
    0 <= driver < n_gears, direction is "cw" or "ccw". Returns the numbers of (clockwise, counter-clockwise,
    still) gears, or None if the train jams."""
    # along a chain of meshes the direction alternates, so a BFS from the driver 2-colours the turning gears;
    # the train jams exactly when a mesh joins two gears of the same colour, which closes an odd cycle
    neighbours = [[] for _ in range(n_gears)]
    for u, v in meshes:
        neighbours[u].append(v)
        neighbours[v].append(u)
    turn = [STILL] * n_gears  # (n_gears,), STILL until the search reaches the gear
    turn[driver] = CW if direction == "cw" else CCW
    queue = deque([driver])  # warning: a queue, not recursion: a chain of 10**5 gears overflows the call stack
    while queue:
        u = queue.popleft()
        for v in neighbours[u]:
            if turn[v] == STILL:
                turn[v] = -turn[u]
                queue.append(v)
            elif turn[v] == turn[u]:  # warning: test the gears already reached too, that is where a jam shows
                return None
    return turn.count(CW), turn.count(CCW), turn.count(STILL)
```

### Part 2

Both sequences increase strictly, since every digit sum is at least 1. Walk them together with fronts `x` and `y`,
like merging two sorted lists. If `x < y`, then `x` is not a term of the second sequence: its later terms are at
least `y`, and each of its earlier terms was left behind while it was smaller than the front of the first sequence
at that time, which is at most `x`. So `x` is not a common term and the first sequence moves on; symmetrically when
`y < x`. When `x == y`, every smaller term of either sequence has been ruled out, so `x` is the answer. Every common
term is at least `max(x, y)`, so the walk stops with `None` as soon as that exceeds `limit`.

One case ends at once. A number and its digit sum leave the same remainder modulo 3, because `10 = 1 (mod 3)`, so
`x + s(x) = 2x (mod 3)`: a multiple of 3 is followed by a multiple of 3, and a number that is not a multiple of 3 by
another such number. A sequence that starts at a multiple of 3 therefore never meets one that does not.

A step costs `O(log limit)` for the digit sum. The sequence that starts at 1 reaches `10**7` in about
`3.3 * 10**5` steps, so even a walk up to the limit takes well under a second.

```python
def first_common_value(a: int, b: int, limit: int) -> int | None:
    """1 <= a, b <= limit <= 10**7. Returns the smallest common term of the two digit-sum sequences that is
    at most limit, or None if there is none."""
    # x and s(x) agree mod 3 (10 = 1 mod 3), so x + s(x) = 2x (mod 3): multiples of 3 lead to multiples of 3,
    # other numbers to other numbers, and the two kinds of sequence never meet
    if (a % 3 == 0) != (b % 3 == 0):
        return None
    # we merge the two increasing sequences: the smaller front is not a term of the other sequence
    x, y = a, b
    while x != y:
        if x < y:
            x += sum(map(int, str(x)))
        else:
            y += sum(map(int, str(y)))
        if max(x, y) > limit:  # warning: every common term is at least max(x, y), so none is left up to limit
            return None
    return x
```

### Part 3

Only the slot in front of the diner matters. Turning from slot `p` to slot `q` takes at least the *circular
distance* `dist(p, q) = min((q - p) % n, (p - q) % n)` turns, and turning the shorter way takes exactly that many.
So the answer is the minimum, over a starter slot `s`, a main-course slot `m` and a dessert slot `d`, of
`dist(seat, s) + dist(s, m) + dist(m, d)`. Taking the nearest dish at every step is wrong, as the example shows,
and trying all triples takes `O(n^3)` time.

Let `cost[q]` be the fewest turns after which the diner has eaten the first `k` courses, the last of them from slot
`q`. Before the first course, `cost` is 0 at `seat` and infinite elsewhere. Eating course `k + 1` turns it into

```text
new_cost[q] = min over p of (cost[p] + dist(p, q))   if slot q holds course k + 1, and infinity otherwise
```

The minimum over `p` is a *distance transform* on the cycle, and two sweeps compute it in `O(n)`. A path of fewest
turns goes one way only and is at most `n - 1` steps long. A clockwise sweep that sets
`out[q] = min(out[q], out[q - 1] + 1)` for two laps of the cycle therefore carries every `cost[p]` along every
clockwise path, including those that pass from slot `n - 1` to slot `0`, and a counter-clockwise sweep of two laps
does the same the other way. Three courses make the whole run `O(n)`.

```python
INF = float("inf")


def min_rotations(tray: str, seat: int) -> int | None:
    """1 <= len(tray) <= 10**5, tray uses only "S", "M", "D" and ".", 0 <= seat < len(tray). Returns the fewest
    turns to eat a starter, a main course and a dessert in this order, or None if a course is missing."""
    if any(course not in tray for course in "SMD"):
        return None
    n_slots = len(tray)

    def spread(cost: list) -> list:
        # out[q] = min over p of cost[p] + dist(p, q); a path of fewest turns goes one way only and has
        # at most n - 1 steps, so two laps in each direction relax every such path
        out = cost[:]  # we copy the costs
        for q in list(range(n_slots)) * 2:  # clockwise; warning: two laps, a path may pass from slot n - 1 to 0
            out[q] = min(out[q], out[q - 1] + 1)  # q - 1 == -1 is slot n - 1
        for q in list(range(n_slots - 1, -1, -1)) * 2:  # counter-clockwise, two laps
            out[q] = min(out[q], out[(q + 1) % n_slots] + 1)
        return out

    # cost[q]: fewest turns to eat the courses so far, the last of them from slot q
    cost = [INF] * n_slots  # (n_slots,)
    cost[seat] = 0
    for course in "SMD":
        reach = spread(cost)  # (n_slots,), fewest turns to face slot q before eating this course
        cost = [reach[q] if tray[q] == course else INF for q in range(n_slots)]  # (n_slots,)
    return min(cost)
```

### Part 4

All leaves move together. After the first `t` gusts every leaf has moved by the same *drift* `(dr_t, dc_t)`, the sum
of the first `t` moves, with `(dr_0, dc_0) = (0, 0)`. A leaf that starts on `(r, c)` is still on the lawn after the
last gust exactly when it was on the lawn after every gust, that is, when `0 <= r + dr_t < rows` and
`0 <= c + dc_t < cols` for every `t`. With `min_dr` and `max_dr` the smallest and the largest of the `dr_t`, the row
condition reads `-min_dr <= r <= rows - 1 - max_dr`, and the columns work the same way. So the leaves left are
exactly those that started in one rectangle, and the answer is its sum. In the example the row drift takes the
values 0 and -1 and the column drift the values 0, 1, 0, -1, so the rectangle is rows 1 to 2 and columns 1 to 2,
and `4 + 8 + 7 + 2 = 21`.

One pass over `wind` and one over the rectangle take `O(len(wind) + rows * cols)` time. Moving the whole lawn once
per gust would take `O(len(wind) * rows * cols)`, up to `10**12` steps at the limits.

```python
directions = {"N": (-1, 0), "E": (0, 1), "S": (1, 0), "W": (0, -1)}


def leaves_left(lawn: list[list[int]], wind: str) -> int:
    """1 <= len(lawn), len(lawn[0]) <= 1000, rows have equal length, 0 <= lawn[r][c] <= 10**6;
    0 <= len(wind) <= 10**6, wind uses only "N", "E", "S", "W". Returns the number of leaves left after the
    last gust."""
    rows, cols = len(lawn), len(lawn[0])
    # every leaf has the same drift (dr, dc); the leaf from (r, c) is left at the end iff it stayed on the lawn
    # after every gust, i.e. iff -min_dr <= r <= rows-1-max_dr and -min_dc <= c <= cols-1-max_dc
    dr = dc = min_dr = max_dr = min_dc = max_dc = 0  # the extremes include the drift 0 before any gust
    for gust in wind:
        dr, dc = dr + directions[gust][0], dc + directions[gust][1]
        min_dr, max_dr = min(min_dr, dr), max(max_dr, dr)
        min_dc, max_dc = min(min_dc, dc), max(max_dc, dc)
    # warning: the extremes decide, not the final drift: a leaf blown off does not come back
    # warning: range, not a slice: rows - max_dr can be negative, and a negative slice end counts from the back
    return sum(lawn[r][c] for r in range(-min_dr, rows - max_dr) for c in range(-min_dc, cols - max_dc))
```

### Variant: the total after every gust

Return `totals`, a list of `len(wind) + 1` numbers in which `totals[t]` is the number of leaves on the lawn after
the first `t` gusts, so `totals[0]` is the initial total and `totals[-1]` is the answer of Part 4. For the lawn of
the example, `leaves_after_each_gust(lawn, "EWWN") == [53, 41, 41, 35, 21]`.

```py
def leaves_after_each_gust(lawn: list[list[int]], wind: str) -> list[int]:
    """Limits as in leaves_left. Returns totals, len(wind) + 1 numbers, totals[t] being the number of
    leaves left after the first t gusts."""
```

After `t` gusts the leaves left are those that started in the rectangle given by the extremes of the first `t`
drifts, and that rectangle only shrinks as `t` grows. A two-dimensional *prefix sum*, in which `prefix[r][c]` is the
sum of `lawn[r'][c']` over `r' < r` and `c' < c`, gives the sum of any rectangle with four lookups, so the whole
list takes `O(len(wind) + rows * cols)` time.

```python
def leaves_after_each_gust(lawn: list[list[int]], wind: str) -> list[int]:
    """Limits as in leaves_left. Returns totals, len(wind) + 1 numbers, totals[t] being the number of
    leaves left after the first t gusts."""
    rows, cols = len(lawn), len(lawn[0])
    # prefix[r][c] = sum of lawn[r'][c'] over r' < r and c' < c
    prefix = [[0] * (cols + 1) for _ in range(rows + 1)]  # (rows + 1, cols + 1)
    for r in range(rows):
        for c in range(cols):
            prefix[r+1][c+1] = prefix[r][c+1] + prefix[r+1][c] - prefix[r][c] + lawn[r][c]
    totals = [prefix[rows][cols]]
    dr = dc = min_dr = max_dr = min_dc = max_dc = 0
    for gust in wind:
        dr, dc = dr + directions[gust][0], dc + directions[gust][1]
        min_dr, max_dr = min(min_dr, dr), max(max_dr, dr)
        min_dc, max_dc = min(min_dc, dc), max(max_dc, dc)
        # the leaves left started in rows top..bottom-1 and columns left..right-1
        top, bottom, left, right = -min_dr, rows - max_dr, -min_dc, cols - max_dc
        if top >= bottom or left >= right:
            totals.append(0)  # warning: an empty rectangle; a negative bottom or right would index from the end
        else:
            totals.append(prefix[bottom][right] - prefix[top][right] - prefix[bottom][left] + prefix[top][left])
    return totals
```

### Part 5

A clue constrains one position only, so the passwords that fit all clues are exactly the strings whose character at
every position lies in the candidate set of that position. There is exactly one such password when every set has
one element, none when some set is empty, and several otherwise. A clue `p in chars` intersects the set of position
`p` with the characters of `chars`, and `p not chars` removes them from it. Intersection is commutative and
associative, so neither the order of the files nor that of their lines matters. A decision taken before the last
clue is read can still be wrong, though: a later file can remove the last candidate of a position. Parsing every
text and updating the sets takes time linear in the total length of the texts, plus `O(36 * length)` for the final
test.

```python
import string

ALPHABET = string.ascii_lowercase + string.digits  # the 36 characters of a password


def recover_password(length: int, files: dict[str, str]) -> str | None:
    """1 <= length <= 100; the texts have at most 10**6 characters in total; in every clue 1 <= p <= length and
    chars is a non-empty string over a-z and 0-9. Returns the password if the clues of all files leave exactly
    one candidate at every position, and None otherwise."""
    # a clue constrains one position, so the passwords that fit are the strings built from the candidate sets:
    # exactly one if every set has one element
    candidates = [set(ALPHABET) for _ in range(length)]  # candidates[i]: characters left for position i + 1
    for text in files.values():  # the order of files and lines does not change an intersection
        for line in text.splitlines():
            fields = line.split()
            if not fields or fields[0].startswith("#"):  # a blank line or a comment
                continue
            position, kind, chars = fields
            if kind == "in":
                candidates[int(position) - 1] &= set(chars)  # warning: positions start at 1
            else:
                candidates[int(position) - 1] -= set(chars)
    # warning: decide only after the last file, a later clue can still empty a position
    if any(len(chars_left) != 1 for chars_left in candidates):
        return None
    return "".join(chars_left.pop() for chars_left in candidates)
```

### Follow-ups

- Part 1 with gear sizes: when a gear with `t` teeth meshes a gear with `t'` teeth, the second turns `t / t'` times
  as fast as the first. The ratios along a chain cancel, so a turning gear with `t_g` teeth turns `t_driver / t_g`
  times as fast as the driver whatever the chain, and only the directions can jam the train.
- Part 2 with many starting values against one fixed sequence: store the terms of the fixed sequence up to `limit`
  in a set, then walk each other sequence until it reaches a stored term.
- Part 3 with `k` courses in a fixed order: `k` rounds of the same distance transform, `O(k * n)` time.
- Part 4 on a torus, where a leaf blown off one edge comes back at the opposite edge: no leaf is lost, and the final
  lawn is the first one shifted cyclically by the final drift.
- Part 4 returning the final lawn: the rectangle of surviving leaves, moved by the final drift, and zeros elsewhere.
- Part 5 with candidate sets as 36-bit masks: a clue is an AND with a mask or with its complement, and a position
  is decided when its mask is a power of two, `mask != 0 and mask & (mask - 1) == 0`.

<details>
<summary>Checks (runnable)</summary>

```python
import random
import re
from collections import deque
from itertools import product

# Examples from the statement
ex_meshes = [(3, 1), (1, 6), (6, 0), (0, 3), (6, 2), (5, 7), (7, 4), (4, 5)]
assert gear_directions(8, ex_meshes, 1, "cw") == (3, 2, 3)
assert gear_directions(8, ex_meshes, 0, "ccw") == (2, 3, 3)
assert gear_directions(8, ex_meshes, 7, "cw") is None
assert gear_directions(8, ex_meshes + [(2, 0)], 1, "cw") is None
assert gear_directions(1, [], 0, "ccw") == (0, 1, 0)
assert gear_directions(2, [(0, 1), (1, 0)], 1, "cw") == (1, 1, 0)  # a repeated pair
assert gear_directions(4, [(1, 2), (2, 3), (3, 1)], 0, "cw") == (1, 0, 3)  # an odd ring that is not driven

assert first_common_value(64, 83, 1000) == 115
assert first_common_value(64, 83, 100) is None
assert first_common_value(64, 83, 115) == 115 and first_common_value(64, 83, 114) is None
assert first_common_value(13, 17, 50) == 17 and first_common_value(17, 13, 17) == 17
assert first_common_value(30, 31, 10**7) is None
assert first_common_value(8, 8, 8) == 8

assert min_rotations("S.M..SDD.M", 3) == 6
assert min_rotations("SMD", 0) == 2 and min_rotations("DMS", 0) == 3 and min_rotations("SMD", 1) == 3
assert min_rotations("M......DS", 0) == 4  # every move passes between slot 8 and slot 0
assert min_rotations("S.M", 0) is None and min_rotations("...", 1) is None

ex_lawn = [[2, 9, 5, 1], [3, 4, 8, 6], [1, 7, 2, 5]]
assert leaves_left(ex_lawn, "EWWN") == 21
assert leaves_left(ex_lawn, "") == 53 and leaves_left(ex_lawn, "EW") == 41 and leaves_left(ex_lawn, "NNN") == 0
assert ex_lawn == [[2, 9, 5, 1], [3, 4, 8, 6], [1, 7, 2, 5]]  # the input is not changed
assert leaves_after_each_gust(ex_lawn, "EWWN") == [53, 41, 41, 35, 21]
assert leaves_after_each_gust(ex_lawn, "") == [53]

ex_files = {
    "drawer.txt": "1 in mn\n3 in qrs\n",
    "desk.txt": "# old\n2 in 0123456789\n3 not rs\n",
    "safe.txt": "1 not n\n2 in 4a\n",
}
assert recover_password(3, ex_files) == "m4q"
assert recover_password(3, {name: ex_files[name] for name in ("drawer.txt", "desk.txt")}) is None
assert recover_password(3, {**ex_files, "note.txt": "3 in xyz\n"}) is None
assert recover_password(3, dict(reversed(list(ex_files.items())))) == "m4q"
assert recover_password(1, {}) is None
assert recover_password(2, {"a.txt": "  # 1 in q\n\n2 in 7\n", "b.txt": "1   in   zz9\n1 not 9"}) == "z7"

random.seed(0)


# Part 1: grow the set of turning gears mesh by mesh, then try every assignment of directions to them
def gears_brute(n_gears, meshes, driver, direction):
    turning = {driver}
    grew = True
    while grew:
        grew = False
        for u, v in meshes:
            if (u in turning) != (v in turning):
                turning |= {u, v}
                grew = True
    others = sorted(turning - {driver})
    valid = []
    for choice in product(("cw", "ccw"), repeat=len(others)):
        dirs = {driver: direction, **dict(zip(others, choice))}
        if all(dirs[u] != dirs[v] for u, v in meshes if u in turning):
            valid.append(dirs)
    assert len(valid) <= 1  # the directions alternate along every chain, so they are forced
    if not valid:
        return None
    n_cw = sum(d == "cw" for d in valid[0].values())
    return n_cw, len(turning) - n_cw, n_gears - len(turning)


n_jams = 0
for _ in range(1500):
    n_gears = random.randint(1, 8)
    meshes = [tuple(random.sample(range(n_gears), 2)) for _ in range(random.randint(0, 9))] if n_gears > 1 else []
    driver, direction = random.randrange(n_gears), random.choice(["cw", "ccw"])
    expected = gears_brute(n_gears, meshes, driver, direction)
    assert gear_directions(n_gears, meshes, driver, direction) == expected, (n_gears, meshes, driver)
    n_jams += expected is None
assert 200 < n_jams < 1300
n = 10**5
assert gear_directions(n, [(i, i + 1) for i in range(n - 1)], 0, "cw") == (n // 2, n // 2, 0)  # a long chain
assert gear_directions(n, [(i, (i + 1) % (n - 1)) for i in range(n - 1)], 5, "ccw") is None  # a ring of 99999


# Part 2: list both sequences up to the limit and intersect them
def common_brute(a, b, limit):
    def terms(x):
        out = set()
        while x <= limit:
            out.add(x)
            x += sum(int(digit) for digit in str(x))
        return out

    common = terms(a) & terms(b)
    return min(common) if common else None


n_met = 0
for _ in range(2000):
    limit = random.randint(1, 3000)
    a, b = random.randint(1, limit), random.randint(1, limit)
    expected = common_brute(a, b, limit)
    assert first_common_value(a, b, limit) == expected, (a, b, limit)
    n_met += expected is not None
assert 300 < n_met < 1700
assert first_common_value(9249523, 9251951, 10**7) == common_brute(9249523, 9251951, 10**7) == 9258440
assert first_common_value(3, 9, 10**7) is None  # both multiples of 3, so the walk runs up to the limit
x, n_steps = 1, 0
while x + sum(map(int, str(x))) <= 10**7:
    x, n_steps = x + sum(map(int, str(x))), n_steps + 1
assert 3.3e5 <= n_steps < 3.4e5  # the number of steps quoted in the text


# Part 3: shortest path over (slot in front, courses eaten) by a 0-1 BFS, straight from the rules
def turns_brute(tray, seat):
    n = len(tray)
    best = {(seat, 0): 0}
    queue = deque([(0, seat, 0)])
    while queue:
        dist, slot, eaten = queue.popleft()
        if dist > best[(slot, eaten)]:
            continue
        if eaten == 3:
            return dist
        if tray[slot] == "SMD"[eaten] and best.get((slot, eaten + 1), float("inf")) > dist:  # eating is free
            best[(slot, eaten + 1)] = dist
            queue.appendleft((dist, slot, eaten + 1))
        for nxt in ((slot + 1) % n, (slot - 1) % n):  # one turn either way
            if best.get((nxt, eaten), float("inf")) > dist + 1:
                best[(nxt, eaten)] = dist + 1
                queue.append((dist + 1, nxt, eaten))
    return None


for _ in range(2000):
    n = random.randint(1, 10)
    tray = "".join(random.choice("SMD..") for _ in range(n))
    seat = random.randrange(n)
    assert min_rotations(tray, seat) == turns_brute(tray, seat), (tray, seat)
n = 10**5
big_tray = "S" + "." * (n // 2 - 1) + "MD" + "." * (n - n // 2 - 2)
assert min_rotations(big_tray, 0) == n // 2 + 1
min_rotations("".join(random.choice("SMD......") for _ in range(n)), 12345)


# Part 4: move the whole lawn once per gust
def leaves_brute(lawn, wind):
    rows, cols = len(lawn), len(lawn[0])
    state = [row[:] for row in lawn]
    step = {"N": (-1, 0), "S": (1, 0), "W": (0, -1), "E": (0, 1)}
    for gust in wind:
        moved = [[0] * cols for _ in range(rows)]
        for r in range(rows):
            for c in range(cols):
                r2, c2 = r + step[gust][0], c + step[gust][1]
                if 0 <= r2 < rows and 0 <= c2 < cols:
                    moved[r2][c2] += state[r][c]
        state = moved
    return sum(map(sum, state))


for _ in range(1500):
    rows, cols = random.randint(1, 5), random.randint(1, 5)
    lawn = [[random.randint(0, 9) for _ in range(cols)] for _ in range(rows)]
    wind = "".join(random.choice("NESW") for _ in range(random.randint(0, 8)))
    assert leaves_left(lawn, wind) == leaves_brute(lawn, wind), (lawn, wind)
    assert leaves_after_each_gust(lawn, wind) == [leaves_brute(lawn, wind[:t]) for t in range(len(wind) + 1)]
big_lawn = [[(r * 31 + c * 17) % 1000 for c in range(1000)] for r in range(1000)]
assert leaves_left(big_lawn, "EW" * 500000) == sum(sum(row[:-1]) for row in big_lawn)
assert leaves_left(big_lawn, "N" * 999 + "S" * 999) == sum(big_lawn[999])
assert leaves_left(big_lawn, "W" * 1000) == 0
mid_lawn = [row[:300] for row in big_lawn[:300]]
mid_wind = "".join(random.choice("NESW") for _ in range(10**5))
assert leaves_after_each_gust(mid_lawn, mid_wind)[-1] == leaves_left(mid_lawn, mid_wind)


# Part 5: parse with a regular expression and test every password of the given length
CLUE = re.compile(r"\s*(\d+)\s+(in|not)\s+([a-z0-9]+)\s*$")


def password_brute(length, files):
    clues = []
    for text in files.values():
        for line in text.split("\n"):
            if line.strip() == "" or line.strip().startswith("#"):
                continue
            p, kind, chars = CLUE.match(line).groups()
            clues.append((int(p), kind == "in", chars))
    fits = ["".join(word) for word in product("abcdefghijklmnopqrstuvwxyz0123456789", repeat=length)
            if all((word[p - 1] in chars) == inside for p, inside, chars in clues)]
    return fits[0] if len(fits) == 1 else None


n_found = 0
for _ in range(300):
    length = random.randint(1, 2)
    files = {}
    for k in range(random.randint(0, 4)):
        lines = []
        for _ in range(random.randint(0, 5)):
            kind = random.choice(["in", "in", "not", "blank", "comment"])
            if kind == "blank":
                lines.append(" " * random.randint(0, 2))
            elif kind == "comment":
                lines.append("# 1 in " + random.choice("ab7z"))
            else:
                chars = "".join(random.choice("ab7z") for _ in range(random.randint(1, 3)))
                lines.append(f"{random.randint(1, length)} {kind} {chars}")
        files[f"f{k}.txt"] = "\n".join(lines)
    expected = password_brute(length, files)
    assert recover_password(length, files) == expected, (length, files)
    n_found += expected is not None
assert 30 < n_found < 270
secret = "".join(random.choice(ALPHABET) for _ in range(100))
big_files = {}
for k in range(200):
    lines = []
    for p in random.sample(range(1, 101), 50):
        decoys = "".join(random.sample(ALPHABET, 5)).replace(secret[p - 1], "")
        lines.append(f"{p} in {secret[p - 1]}{decoys}" if k % 2 else f"{p} not {decoys}")
    big_files[f"part{k}.txt"] = "\n".join(lines)
big_files["last.txt"] = "\n".join(f"{p} in {secret[p - 1]}" for p in range(1, 101))
assert recover_password(100, big_files) == secret
big_files["late.txt"] = f"7 not {secret[6]}"  # one late clue removes the last candidate of position 7
assert recover_password(100, big_files) is None
```

</details>

</details>
