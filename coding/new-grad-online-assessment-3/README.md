# New-Grad Online Assessment 3

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Online assessment | ★★☆☆☆ | Medium | SWE | matrix, simulation, dp, game | 4 independent parts |
<!-- meta:end -->

## Problem

Four independent problems, each auto-graded against hidden tests; no part builds on another. Solve each as a
function with the stated signature.

### Part 1 — Mirror or Blur an Image

A *grayscale image* is a rectangular matrix of *pixels*, integers from 0 to 255. The argument `op` selects one of two
operations, and the result is a new matrix of the same size; `image` itself is not changed.

- `"mirror"`: the horizontal mirror image, in which every row is reversed.
- `"blur"`: the 3 x 3 *box blur*. The *window* of the pixel in row `r` and column `c` consists of the pixels
  `(r', c')` of the image with `|r' - r| <= 1` and `|c' - c| <= 1`; it holds nine pixels, fewer when it reaches over
  the edge of the image, and only pixels inside the image belong to it. The blurred pixel is the mean of the pixels of
  its window, rounded down to an integer. Every window is read from the original image.

```py
def apply_filter(image: list[list[int]], op: str) -> list[list[int]]:
    """1 <= len(image) <= 200, 1 <= len(image[0]) <= 200, rows have equal length, 0 <= pixel <= 255,
    op is "mirror" or "blur". Returns the filtered image as a new matrix."""
```

Example: `image = [[7, 3, 8], [2, 9, 4], [6, 1, 5]]`.

```text
apply_filter(image, "mirror") == [[8, 3, 7], [4, 9, 2], [5, 1, 6]]
apply_filter(image, "blur")   == [[5, 5, 6], [4, 5, 5], [4, 4, 4]]
  centre (1, 1)   window of 9 pixels,  sum 45,  45 / 9 = 5
  corner (0, 0)   window of 4 pixels,  7 + 3 + 2 + 9 = 21,  21 / 4 = 5.25 -> 5
  edge   (1, 0)   window of 6 pixels,  7 + 3 + 2 + 9 + 6 + 1 = 28,  28 / 6 = 4.67 -> 4
```

### Part 2 — Repair One Instruction

A robot moves on a *grid*, a list of equal-length strings over the characters `.` (free cell), `#` (wall), `S` (the
start cell) and `G` (the goal cell); the grid has exactly one `S` and one `G`. North is towards row 0 and east towards
the last column. The robot starts on `S` facing east. A *program* is a string of commands:

- `F`: move one cell forward, in the direction the robot faces;
- `L`: turn 90 degrees counter-clockwise (east to north to west to south to east) and stay in the cell;
- `R`: turn 90 degrees clockwise (east to south to west to north to east) and stay in the cell.

A program is *valid* if none of its `F` commands moves the robot out of the grid or into a wall. A valid program
*ends on the goal* if the robot stands on `G` after the last command; the final facing does not matter, and passing
over `G` earlier does not count.

Exactly one command of `program` has to be replaced by a different command from `F`, `L`, `R`, and the other commands
stay. Return `True` if some such replacement gives a valid program that ends on the goal, and `False` otherwise. A
program that already ends on the goal must still be changed.

```py
def can_repair(grid: list[str], program: str) -> bool:
    """1 <= len(grid), len(grid[0]) <= 100, exactly one 'S' and one 'G'; 1 <= len(program) <= 1000, program uses
    only F, L, R. Returns whether replacing exactly one command can give a valid program that ends on G."""
```

Example: `grid = ["S...", ".#..", "...G"]`.

```text
can_repair(grid, "FRFRFF") == True    F, R, F leads into the wall at (1, 1); replacing the second command R by F gives
                                      FFFRFF: east to (0, 3), turn south, then down to (2, 3), the goal
can_repair(grid, "FFFRFF") == False   this program already ends on the goal, but each of its 12 replacements either
                                      ends elsewhere or is invalid
```

### Part 3 — Largest Square of Ones

A *binary matrix* has only the entries 0 and 1. A *square submatrix* of side `k` consists of the entries in `k`
consecutive rows and `k` consecutive columns. Return the largest `k` such that some square submatrix of side `k` has
only ones, or 0 if the matrix has no 1.

```py
def largest_square(matrix: list[list[int]]) -> int:
    """1 <= len(matrix) <= 500, 1 <= len(matrix[0]) <= 500, rows have equal length, entries are 0 or 1.
    Returns the largest side of a square submatrix of ones, or 0 if there is none."""
```

Example:

```text
1 0 1 1 1 0
1 1 1 1 1 1       largest_square(...) == 3
0 1 1 1 1 1       rows 1 to 3 and columns 2 to 4 hold a 3 x 3 square of ones
0 1 1 1 1 0       no 4 x 4 square exists: row 0 has no run of four ones
```

### Part 4 — Picking from the Ends

Two players take turns; the first player moves first. A row of non-negative integers `values` is laid out. On a turn,
the player to move removes either the leftmost or the rightmost remaining value and adds it to their own score. The game
ends when no value is left. Each player plays to maximise their own final score, knowing that the other does the same.
Return the final score of the first player.

```py
def first_player_score(values: list[int]) -> int:
    """1 <= len(values) <= 2000, 0 <= values[i] <= 10**9. Returns the first player's final score when both
    players maximise their own."""
```

Example: `first_player_score([4, 1, 9, 2, 6]) == 9`, and the second player scores 13. Taking `4` leaves `[1, 9, 2, 6]`,
where the player to move gets 15 of the 18 points left with best play, so the first player ends with `4 + 3 = 7`. Taking `6`
leaves `[4, 1, 9, 2]`, where the player to move gets 13 of the 16 with best play, so the first player ends with `6 + 3 = 9`.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding, part by part: in Part 1, that the blur divides by the number of window pixels that
lie inside the image and rounds down; in Part 2, that the unchanged program does not count even when it already ends
on the goal, and that an `F` into a wall or out of the grid invalidates the whole program; in Part 3, that the answer
is the side, not the area; in Part 4, that the total of all values is fixed, so maximising one's own score is the same
as maximising the lead over the other player.

### Part 1

The mirror reverses each row. For the blur, every output pixel is the integer part of the sum of its window divided
by the number of window pixels inside the image, which is 9, 6 or 4 (or fewer for an image with a single row or
column). The time is `O(rows * cols)`, with at most nine pixels per window.

```python
def apply_filter(image: list[list[int]], op: str) -> list[list[int]]:
    """1 <= len(image) <= 200, 1 <= len(image[0]) <= 200, rows have equal length, 0 <= pixel <= 255,
    op is "mirror" or "blur". Returns the filtered image as a new matrix."""
    rows, cols = len(image), len(image[0])
    if op == "mirror":
        return [row[::-1] for row in image]  # (rows, cols)
    # we blur: out[r][c] = floor(sum of the window pixels inside the image / their number)
    out = [[0] * cols for _ in range(rows)]  # (rows, cols)
    for r in range(rows):
        for c in range(cols):
            total = n_window = 0
            for dr in (-1, 0, 1):
                for dc in (-1, 0, 1):
                    if 0 <= r+dr < rows and 0 <= c+dc < cols:
                        total += image[r+dr][c+dc]  # warning: read the original image, never out
                        n_window += 1  # warning: count the pixels inside the image, not a fixed nine
            out[r][c] = total // n_window  # warning: floor division, not a float that is rounded
    return out
```

### Part 2

A replacement at position `i` leaves the first `i` commands untouched, so every replacement at `i` starts from the
same robot state, the state after the first `i` commands of the original program. Walk the original program once and
keep that state. At each position, try the two other commands from the kept state, replay the rest of the program
from there, and stop a replay as soon as it becomes invalid; then advance the kept state with the original command. If
the original command itself is invalid, every replacement further to the right contains it, so the answer is `False`.
There are 2n replacements and each replay takes O(n) steps, so the time is O(n^2), about a million steps at the
limit.

```python
EAST = 1
directions = [(-1, 0), (0, 1), (1, 0), (0, -1)]  # north, east, south, west: turning right adds one


def can_repair(grid: list[str], program: str) -> bool:
    """1 <= len(grid), len(grid[0]) <= 100, exactly one 'S' and one 'G'; 1 <= len(program) <= 1000, program uses
    only F, L, R. Returns whether replacing exactly one command can give a valid program that ends on G."""
    rows, cols = len(grid), len(grid[0])

    def step(state, command):
        # returns the state (r, c, facing) after one command, or None if the command is invalid
        r, c, facing = state
        if command == "L":
            return r, c, (facing - 1) % 4
        if command == "R":
            return r, c, (facing + 1) % 4
        dr, dc = directions[facing]
        if not (0 <= r+dr < rows and 0 <= c+dc < cols) or grid[r+dr][c+dc] == "#":
            return None
        return r+dr, c+dc, facing

    start_r, start_c = next((r, c) for r in range(rows) for c in range(cols) if grid[r][c] == "S")
    state = (start_r, start_c, EAST)  # the state before instruction i, with the original program before it
    for i, command in enumerate(program):
        # first replace instruction i by each other command and replay the rest
        for other in "FLR":
            if other == command:
                continue
            after = step(state, other)
            for later in program[i+1:]:
                if after is None:
                    break
                after = step(after, later)
            if after is not None and grid[after[0]][after[1]] == "G":
                return True
        # then move the kept state past the original instruction
        state = step(state, command)
        if state is None:  # warning: an invalid original prefix invalidates every replacement further right
            return False
    return False
```

### Part 3

Let `side[r][c]` be the side of the largest square of ones whose bottom-right corner is `(r, c)`; it is 0 when the
entry is 0. A square of side `k` with corner `(r, c)` is covered, except for `(r, c)` itself, by the three squares of
side `k - 1` whose corners are the top, left and top-left neighbours of `(r, c)`. So it is all ones exactly when the
entry is 1 and all three smaller squares are all ones, and therefore

```text
side[r][c] = 1 + min(side[r-1][c], side[r][c-1], side[r-1][c-1])   if matrix[r][c] == 1
```

The answer is the largest value in the table. A row and a column of zeros before the first row and column remove the
special cases at the border. The time is `O(rows * cols)`.

```python
def largest_square(matrix: list[list[int]]) -> int:
    """1 <= len(matrix) <= 500, 1 <= len(matrix[0]) <= 500, rows have equal length, entries are 0 or 1.
    Returns the largest side of a square submatrix of ones, or 0 if there is none."""
    rows, cols = len(matrix), len(matrix[0])
    # side[r+1][c+1] = 1 + min(side[r][c+1], side[r+1][c], side[r][c]) where matrix[r][c] == 1, else 0
    side = [[0] * (cols + 1) for _ in range(rows + 1)]  # (rows + 1, cols + 1), zero padding above and to the left
    ans = 0
    for r in range(rows):
        for c in range(cols):
            if matrix[r][c] == 1:
                # warning: the table is shifted by one, so entry (r, c) lives at (r + 1, c + 1)
                side[r+1][c+1] = 1 + min(side[r][c+1], side[r+1][c], side[r][c])
                ans = max(ans, side[r+1][c+1])
    return ans
```

### Part 4

Let `S` be the sum of all values. The two final scores add up to `S`, so a player's score is `(S + lead) / 2`, where
`lead` is their score minus the other player's, and maximising one score is the same as maximising the lead. Let
`lead[l][r]` be the largest lead the player to move can reach on `values[l..r]`. With one value the lead is that
value, `lead[l][l] = values[l]`. Otherwise the mover takes `values[l]` or `values[r]`, after which the opponent is the
player to move on the shorter segment, so

```text
lead[l][r] = max(values[l] - lead[l+1][r], values[r] - lead[l][r-1])
```

and the first player's score is `(S + lead[0][n-1]) / 2`. Segments of one length depend only on segments of the length
before, so one row indexed by the left end is enough. The time is O(n^2) and the space O(n).

```python
def first_player_score(values: list[int]) -> int:
    """1 <= len(values) <= 2000, 0 <= values[i] <= 10**9. Returns the first player's final score when both
    players maximise their own."""
    # lead[l][r] = max(values[l] - lead[l+1][r], values[r] - lead[l][r-1]), with lead[l][l] = values[l]
    # the scores add up to sum(values), so the first player's score is (sum(values) + lead[0][n-1]) / 2
    n_values = len(values)
    lead = values[:]  # (n_values,), lead[l]: lead on the segment of the current length that starts at l
    for length in range(2, n_values + 1):
        for l in range(n_values - length + 1):
            r = l + length - 1
            # warning: l runs upwards, so lead[l] and lead[l+1] still describe segments of length - 1
            lead[l] = max(values[l] - lead[l + 1], values[r] - lead[l])
    return (sum(values) + lead[0]) // 2
```

### Follow-ups

- Part 1 with a window of radius `k`: a two-dimensional prefix sum gives each window sum in O(1), so the time is `O(rows * cols)` for any `k`.
- Part 2 with a fourth command `B` that moves one cell backward without turning: only the step function and the set of replacement commands change.
- Part 3 for the largest rectangle of ones: a histogram of heights per row and a monotonic stack.
- Part 4 with an even number of values: the first player never scores less than the second, by taking every value at even positions or every value at odd positions.

<details>
<summary>Checks (runnable)</summary>

```python
import random

# Examples from the statement
ex_image = [[7, 3, 8], [2, 9, 4], [6, 1, 5]]
assert apply_filter(ex_image, "mirror") == [[8, 3, 7], [4, 9, 2], [5, 1, 6]]
assert apply_filter(ex_image, "blur") == [[5, 5, 6], [4, 5, 5], [4, 4, 4]]
assert ex_image == [[7, 3, 8], [2, 9, 4], [6, 1, 5]]  # the input is not changed
assert apply_filter([[200]], "blur") == [[200]]
assert apply_filter([[1, 2]], "blur") == [[1, 1]]
assert apply_filter([[0, 255]], "mirror") == [[255, 0]]

ex_grid = ["S...", ".#..", "...G"]
assert can_repair(ex_grid, "FRFRFF") is True
assert can_repair(ex_grid, "FFFRFF") is False
assert can_repair(["SG"], "L") is True
assert can_repair(["SG"], "F") is False

ex_matrix = [[1, 0, 1, 1, 1, 0], [1, 1, 1, 1, 1, 1], [0, 1, 1, 1, 1, 1], [0, 1, 1, 1, 1, 0]]
assert largest_square(ex_matrix) == 3
assert largest_square([[0, 0], [0, 0]]) == 0
assert largest_square([[1]]) == 1
assert largest_square([[1, 1, 1]]) == 1

assert first_player_score([4, 1, 9, 2, 6]) == 9
assert first_player_score([3, 9, 1, 2]) == 11
assert first_player_score([8]) == 8
assert first_player_score([0, 0]) == 0

random.seed(0)


# Part 1: for every pixel, scan the whole image for the pixels within distance 1 (largest of the row and column gaps)
def filter_brute(image, op):
    rows, cols = len(image), len(image[0])
    if op == "mirror":
        return [[image[r][cols - 1 - c] for c in range(cols)] for r in range(rows)]
    out = []
    for r in range(rows):
        row = []
        for c in range(cols):
            window = [image[r2][c2] for r2 in range(rows) for c2 in range(cols) if max(abs(r - r2), abs(c - c2)) <= 1]
            row.append(sum(window) // len(window))
        out.append(row)
    return out


for _ in range(2000):
    rows, cols = random.randint(1, 5), random.randint(1, 5)
    image = [[random.randint(0, 255) for _ in range(cols)] for _ in range(rows)]
    for op in ("mirror", "blur"):
        assert apply_filter(image, op) == filter_brute(image, op)
big_image = [[random.randint(0, 255) for _ in range(200)] for _ in range(200)]
assert apply_filter(big_image, "blur")[0][0] == (big_image[0][0] + big_image[0][1] + big_image[1][0] + big_image[1][1]) // 4


# Part 2: build every program with exactly one command changed and run it with a separate simulator
def run_program(grid, program):
    rows, cols = len(grid), len(grid[0])
    r, c = next((r, c) for r in range(rows) for c in range(cols) if grid[r][c] == "S")
    heading = "E"
    for command in program:
        if command == "L":
            heading = {"E": "N", "N": "W", "W": "S", "S": "E"}[heading]
        elif command == "R":
            heading = {"E": "S", "S": "W", "W": "N", "N": "E"}[heading]
        else:
            dr, dc = {"N": (-1, 0), "E": (0, 1), "S": (1, 0), "W": (0, -1)}[heading]
            r, c = r + dr, c + dc
            if not (0 <= r < rows and 0 <= c < cols) or grid[r][c] == "#":
                return False
    return grid[r][c] == "G"


def repair_brute(grid, program):
    return any(
        run_program(grid, program[:i] + other + program[i + 1:])
        for i, command in enumerate(program)
        for other in "FLR"
        if other != command
    )


for _ in range(3000):
    rows, cols = random.randint(2, 4), random.randint(2, 4)
    cells = [(r, c) for r in range(rows) for c in range(cols)]
    s, g = random.sample(cells, 2)
    grid = ["".join("S" if (r, c) == s else "G" if (r, c) == g else random.choice("..#") for c in range(cols))
            for r in range(rows)]
    program = "".join(random.choice("FFLR") for _ in range(random.randint(1, 8)))
    assert can_repair(grid, program) == repair_brute(grid, program), (grid, program)
# a long valid program that circles a 2 x 2 block, so every replay runs to the end
open_grid = ["S" + "." * 98 + "."] + ["." * 100] * 98 + ["." * 99 + "G"]
assert can_repair(open_grid, "FR" * 500) is False


# Part 3: test every square of every side
def square_brute(matrix):
    rows, cols = len(matrix), len(matrix[0])
    best = 0
    for k in range(1, min(rows, cols) + 1):
        for r in range(rows - k + 1):
            for c in range(cols - k + 1):
                if all(matrix[r + i][c + j] == 1 for i in range(k) for j in range(k)):
                    best = k
    return best


for _ in range(2000):
    rows, cols = random.randint(1, 6), random.randint(1, 6)
    matrix = [[random.choice([0, 1, 1]) for _ in range(cols)] for _ in range(rows)]
    assert largest_square(matrix) == square_brute(matrix)
assert largest_square([[1] * 500 for _ in range(500)]) == 500
largest_square([[random.randint(0, 1) for _ in range(500)] for _ in range(500)])


# Part 4: play out the whole game tree; each mover keeps the option that maximises their own score
def game_brute(values):
    def play(lo, hi):  # (score of the player to move, score of the other) on values[lo..hi]
        if lo > hi:
            return 0, 0
        mine, theirs = play(lo + 1, hi)
        take_left = values[lo] + theirs, mine
        mine, theirs = play(lo, hi - 1)
        take_right = values[hi] + theirs, mine
        return max(take_left, take_right)

    return play(0, len(values) - 1)[0]


for _ in range(3000):
    values = [random.randint(0, 12) for _ in range(random.randint(1, 11))]
    assert first_player_score(values) == game_brute(values)
assert first_player_score([10 ** 9] * 2000) == 1000 * 10 ** 9
first_player_score([random.randint(0, 10 ** 9) for _ in range(2000)])
```

</details>

</details>
