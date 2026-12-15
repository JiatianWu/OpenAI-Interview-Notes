# 矩形覆盖计数

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE · RE | data-structure, hash-map, grid, undo | 5 个部分 | 电话面 · 现场面 |
<!-- meta:end -->

## 题目

*网格*（grid）由 `rows` × `cols` 个格子组成。格子 `(r, c)` 位于第 `r` 行、第 `c` 列，其中 `0 <= r < rows`，`0 <= c < cols`。

*矩形*（rectangle）由四个整数 `(r1, c1, r2, c2)` 给出，覆盖满足 `r1 <= r < r2` 且 `c1 <= c < c2` 的所有格子 `(r, c)`，也就是第 `r1` 到 `r2 - 1` 行、第 `c1` 到 `c2 - 1` 列，和 NumPy 切片 `a[r1:r2, c1:c2]` 选中的格子相同。`0 <= r1 < r2 <= rows` 且 `0 <= c1 < c2 <= cols` 时，矩形是*合法*（valid）的：它完全在网格内，并且至少覆盖一个格子。矩形的*面积*（area）是它覆盖的格子数 `(r2 - r1) * (c2 - c1)`。

网格上的每个矩形都有一个 *id*，id 是调用方选定的字符串。一个 id 最多对应一个矩形。id 按原样比较，所以 `"a"` 和 `"A"` 是两个不同的 id。矩形之间可以重叠。格子的*覆盖数*（coverage）是网格上覆盖它的矩形个数。

查询远多于更新：每个部分里，`count` 都必须在 $`O(1)`$ 时间内完成，与矩形的个数和大小无关；改变网格的调用，耗时可以与它改动的面积成正比。本题分五个部分搭建网格，每个部分都扩展同一个 `CoverageGrid` 类。

<details>
<summary>English Original</summary>

A *grid* has `rows` × `cols` cells. Cell `(r, c)` lies in row `r` and column `c`, with `0 <= r < rows` and
`0 <= c < cols`. A *rectangle* is given by four integers `(r1, c1, r2, c2)` and covers the cells `(r, c)` with
`r1 <= r < r2` and `c1 <= c < c2`: rows `r1` to `r2 - 1` and columns `c1` to `c2 - 1`, the cells of the NumPy
slice `a[r1:r2, c1:c2]`. It is *valid* when `0 <= r1 < r2 <= rows` and `0 <= c1 < c2 <= cols`, so it lies inside
the grid and covers at least one cell. Its *area* is the number of cells it covers, `(r2 - r1) * (c2 - c1)`.

Every rectangle on the grid is named by an *id*, a string chosen by the caller. An id names at most one rectangle,
and ids are compared exactly, so `"a"` and `"A"` are two ids. Rectangles may overlap. The *coverage* of a cell is
the number of rectangles on the grid that cover it. Queries far outnumber updates: in every part `count` takes
$O(1)$ time, whatever the number and the size of the rectangles, while a call that changes the grid may take time
proportional to the area it changes. Build the grid in five parts, each extending the same `CoverageGrid` class.

</details>

### Part 1 —— 添加与计数

本部分中，传给 `add` 的 id 都是新的：网格上还没有矩形使用它。

- `CoverageGrid(rows, cols)` 创建一个 `rows` × `cols` 的空网格。要求 `rows >= 1` 且 `cols >= 1`，否则抛出 `ValueError`。
- `add(rect_id, r1, c1, r2, c2)` 以 `rect_id` 为 id，把矩形 `(r1, c1, r2, c2)` 放到网格上，耗时与矩形的面积成正比。矩形不合法时抛出 `ValueError`，网格保持不变。
- `get(rect_id)` 返回 id 为 `rect_id` 的矩形 `(r1, c1, r2, c2)`；网格上没有这个 id 时返回 `None`。
- `count(r, c)` 返回格子 `(r, c)` 的覆盖数，耗时 $`O(1)`$。`(r, c)` 不是网格上的格子时抛出 `ValueError`。

```py
class CoverageGrid:
    def __init__(self, rows: int, cols: int) -> None:
        """An empty grid of rows x cols cells. Raises ValueError unless rows >= 1 and cols >= 1."""

    def add(self, rect_id: str, r1: int, c1: int, r2: int, c2: int) -> None:
        """Puts the rectangle (r1, c1, r2, c2) on the grid under rect_id, which is not on the grid yet.
        O(area). Raises ValueError if the rectangle is not valid; the grid is unchanged then."""

    def get(self, rect_id: str) -> tuple[int, int, int, int] | None:
        """The rectangle (r1, c1, r2, c2) named rect_id, or None if no rectangle on the grid has this id."""

    def count(self, r: int, c: int) -> int:
        """The coverage of cell (r, c): how many rectangles on the grid cover it. O(1).
        Raises ValueError if (r, c) is not a cell of the grid."""
```

例如：

```text
g = CoverageGrid(5, 4)
g.add("red", 0, 1, 3, 3)       # 第 0 到 2 行，第 1 到 2 列
g.add("blue", 2, 0, 5, 2)      # 第 2 到 4 行，第 0 到 1 列
# 此时各格子的覆盖数：
#          c=0 c=1 c=2 c=3
#   r=0     0   1   1   0
#   r=1     0   1   1   0
#   r=2     1   2   1   0
#   r=3     1   1   0   0
#   r=4     1   1   0   0
g.count(2, 1)                  # 2
g.count(3, 2)                  # 0："red" 到第 2 行为止，"blue" 到第 1 列为止
g.count(4, 1)                  # 1："blue" 的最后一个格子
g.get("red")                   # (0, 1, 3, 3)
g.get("green")                 # None
g.count(5, 0)                  # ValueError：没有第 5 行
g.add("green", 1, 3, 4, 3)     # ValueError：c1 == c2，不覆盖任何格子
```

<details>
<summary>English Original</summary>

`add` puts a rectangle on the grid under an id. In this part every id passed to `add` is new: no rectangle on the
grid has it yet. `add` may take time proportional to the area of the rectangle; `count` returns the coverage of a
cell in $O(1)$ time.

For example:

```text
g = CoverageGrid(5, 4)
g.add("red", 0, 1, 3, 3)       # rows 0-2, columns 1-2
g.add("blue", 2, 0, 5, 2)      # rows 2-4, columns 0-1
# coverage now:
#          c=0 c=1 c=2 c=3
#   r=0     0   1   1   0
#   r=1     0   1   1   0
#   r=2     1   2   1   0
#   r=3     1   1   0   0
#   r=4     1   1   0   0
g.count(2, 1)                  # 2
g.count(3, 2)                  # 0 -- "red" stops at row 2, "blue" at column 1
g.count(4, 1)                  # 1 -- the last cell of "blue"
g.get("red")                   # (0, 1, 3, 3)
g.get("green")                 # None
g.count(5, 0)                  # ValueError -- there is no row 5
g.add("green", 1, 3, 4, 3)     # ValueError -- c1 == c2, no cell covered
```

</details>

### Part 2 —— 替换

从本部分开始，`add` 也可以使用网格上已有的 id。这样的调用*替换*（replace）这个 id 的矩形：旧矩形每个格子的覆盖数减一，新矩形每个格子的覆盖数加一，之后 `get` 返回新矩形。

`add(rect_id, r1, c1, r2, c2)` 的耗时与旧矩形的面积加上新矩形的面积成正比。新矩形不合法时抛出 `ValueError`，网格保持不变，旧矩形仍在原处。

```py
def add(self, rect_id: str, r1: int, c1: int, r2: int, c2: int) -> None:
    """Puts the rectangle (r1, c1, r2, c2) on the grid under rect_id, replacing the rectangle rect_id
    named before, if any. O(area of the old and the new rectangle). Raises ValueError if the new
    rectangle is not valid; the grid is unchanged then."""
```

例如，接着上面的网格：

```text
g.add("red", 1, 0, 3, 4)       # "red" 现在覆盖第 1 到 2 行、第 0 到 3 列
g.count(0, 1)                  # 0：旧的 "red" 不再覆盖任何格子
g.count(2, 0)                  # 2：新的 "red" 和 "blue"
g.get("red")                   # (1, 0, 3, 4)
g.add("red", 3, 2, 6, 4)       # ValueError：r2 = 6 > rows，"red" 仍是 (1, 0, 3, 4)
g.count(1, 3)                  # 1
```

<details>
<summary>English Original</summary>

From this part on, `add` may also name an id that is already on the grid. Such a call *replaces* the rectangle of
that id: the coverage of every cell of the old rectangle goes down by one, that of every cell of the new rectangle
goes up by one, and from then on `get` returns the new rectangle. `add` takes time proportional to the area of the
old rectangle plus the area of the new one. If the new rectangle is not valid, `add` raises `ValueError` and the
old rectangle stays as it was.

For example, continuing the grid above:

```text
g.add("red", 1, 0, 3, 4)       # "red" now covers rows 1-2, columns 0-3
g.count(0, 1)                  # 0 -- the old "red" covers nothing any more
g.count(2, 0)                  # 2 -- the new "red" and "blue"
g.get("red")                   # (1, 0, 3, 4)
g.add("red", 3, 2, 6, 4)       # ValueError -- r2 = 6 > rows; "red" keeps (1, 0, 3, 4)
g.count(1, 3)                  # 1
```

</details>

### Part 3 —— 删除

`remove(rect_id)` 按 id 把矩形从网格上拿掉，耗时与它的面积成正比。网格上没有这个 id 时抛出 `KeyError`，网格保持不变。删除之后这个 id 就空出来了，之后用它调用 `add` 会放上一个新矩形。

```py
def remove(self, rect_id: str) -> None:
    """Takes the rectangle named rect_id off the grid. O(area). Raises KeyError if no rectangle on the
    grid has this id; the grid is unchanged then."""
```

例如，接着上面的网格：

```text
g.remove("blue")
g.count(2, 0)                  # 1：那里只剩 "red"
g.remove("blue")               # KeyError：现在没有 id 为 "blue" 的矩形
g.add("blue", 4, 3, 5, 4)      # 空出来的 id 可以再用
g.count(4, 3)                  # 1
```

<details>
<summary>English Original</summary>

`remove` takes a rectangle off the grid by its id, in time proportional to its area. The id is free afterwards,
and a later `add` with it puts a new rectangle on the grid.

For example, continuing the grid above:

```text
g.remove("blue")
g.count(2, 0)                  # 1 -- only "red" is left there
g.remove("blue")               # KeyError -- no rectangle has the id "blue" now
g.add("blue", 4, 3, 5, 4)      # a free id can be used again
g.count(4, 3)                  # 1
```

</details>

### Part 4 —— 撤销

网格保存一份*历史*（history），按先后顺序记录改变过它的调用。一个调用如果改变了从 id 到矩形的对应关系，就是一次*修改*（change），网格把它压入历史。下面这些调用都让对应关系保持原样，所以都不是修改：抛出异常的调用；给一个 id 放上它已经对应的同一个矩形的 `add`；从 Part 5 开始，在没有矩形覆盖的格子上调用的 `remove_all_at`。其余的 `add`、`remove` 和 `remove_all_at` 都是修改。

- `undo()` 从历史中弹出最近的一次修改并返回 `True`，把对应关系恢复成那次修改之前的样子：每个 id 当时对应哪个矩形，现在就对应哪个矩形；当时没有矩形，现在也没有。所以替换过的 id 会拿回替换前的矩形，每个格子的覆盖数也回到当时的值。
- 连续调用 `undo()`，就会按与修改发生时相反的顺序撤销这些修改。历史为空时，`undo()` 返回 `False`，什么也不做。
- `undo()` 从不进入历史，所以没有任何调用能撤销一次 `undo()`。它的耗时与被撤销的那次修改放上或拿掉的矩形面积成正比。

```py
def undo(self) -> bool:
    """Pops the latest change off the history and reverts it, returning True; returns False and does
    nothing if the history is empty. O(area of the rectangles that change put on or took off the grid)."""
```

例如，在一个新网格上：

```text
g = CoverageGrid(3, 3)
g.add("p", 0, 0, 3, 3)     # 修改 1
g.add("q", 0, 0, 1, 1)     # 修改 2：count(0, 0) == 2
g.add("p", 1, 1, 2, 2)     # 修改 3，是一次替换：count(2, 2) == 0
g.remove("q")              # 修改 4：count(0, 0) == 0
g.add("p", 1, 1, 2, 2)     # 不是修改："p" 已经对应这个矩形
g.remove("q")              # KeyError，不是修改
g.undo()                   # True：撤销修改 4，"q" 回来了，count(0, 0) == 1
g.undo()                   # True：撤销修改 3，"p" 又是 (0, 0, 3, 3)，count(2, 2) == 1
g.undo()                   # True：撤销修改 2，"q" 没了，count(0, 0) == 1
g.undo()                   # True：撤销修改 1，网格空了
g.undo()                   # False：没有可撤销的修改了
```

<details>
<summary>English Original</summary>

The grid keeps a *history* of the calls that changed it. A call is a *change*, and is pushed onto the history,
when it alters the mapping from ids to rectangles. A call that raises leaves that mapping as it was, and so do
an `add` that gives an id the very rectangle it names already and, from Part 5 on, a `remove_all_at` at a cell
that no rectangle covers: none of these is a change. Every other `add`, `remove` and `remove_all_at` is one.

`undo` pops the latest change off the history and restores the mapping from just before that change. Each id
then names what it named at that point, a rectangle or nothing, which gives a replaced id its earlier rectangle
again and every cell its earlier coverage. Successive calls of `undo` therefore revert the changes in the reverse
of the order in which they were made. An `undo` is never recorded in the history, so there is nothing that could
revert it. Its cost is proportional to the area of the rectangles that the reverted change put on or took off
the grid.

For example, on a new grid:

```text
g = CoverageGrid(3, 3)
g.add("p", 0, 0, 3, 3)     # change 1
g.add("q", 0, 0, 1, 1)     # change 2: count(0, 0) == 2
g.add("p", 1, 1, 2, 2)     # change 3, a replacement: count(2, 2) == 0
g.remove("q")              # change 4: count(0, 0) == 0
g.add("p", 1, 1, 2, 2)     # not a change: "p" names this rectangle already
g.remove("q")              # KeyError, not a change
g.undo()                   # True  -- reverts change 4: "q" is back, count(0, 0) == 1
g.undo()                   # True  -- reverts change 3: "p" is (0, 0, 3, 3) again, count(2, 2) == 1
g.undo()                   # True  -- reverts change 2: "q" is gone, count(0, 0) == 1
g.undo()                   # True  -- reverts change 1: the grid is empty
g.undo()                   # False -- nothing left to revert
```

</details>

### Part 5 —— 删除覆盖某个格子的全部矩形

`remove_all_at(r, c)` 把覆盖格子 `(r, c)` 的所有矩形作为一次修改从网格上拿掉，并返回它们的 id，id 按升序排列。

- 一次 `undo()` 撤销整次调用：被删除的每个 id 重新对应它原来的矩形。
- 没有矩形覆盖这个格子时，返回空列表，这次调用不是修改。
- `(r, c)` 不是网格上的格子时抛出 `ValueError`。
- 耗时不能受不覆盖这个格子的矩形影响：删除 $`k`$ 个总面积为 $`A`$ 的矩形，耗时 $`O(A + k \log k)`$，其中 $`k \log k`$ 用于给 id 排序。
- `count` 仍然是 $`O(1)`$，`add` 和 `remove` 的耗时不变。

```py
def remove_all_at(self, r: int, c: int) -> list[str]:
    """Takes every rectangle that covers cell (r, c) off the grid as one change and returns their ids,
    sorted; returns [] (grid unchanged, not a change) if none covers it. O(A + k log k) for k removed
    rectangles of total area A. Raises ValueError if (r, c) is not a cell of the grid."""
```

例如，在一个新网格上：

```text
g = CoverageGrid(5, 4)
g.add("red", 0, 1, 3, 3)
g.add("blue", 2, 0, 5, 2)
g.add("green", 4, 0, 5, 4)      # 最下面一整行
g.remove_all_at(2, 1)           # ["blue", "red"]：两者都覆盖 (2, 1)，"green" 不覆盖
g.count(4, 1)                   # 1：只剩 "green"
g.remove_all_at(0, 0)           # []：没有矩形覆盖 (0, 0)，不是修改
g.undo()                        # True：一次撤销把 "red" 和 "blue" 一起恢复
g.count(2, 1), g.count(4, 1)    # (2, 2)
g.undo()                        # True：撤销放上 "green" 的那次 add
g.remove_all_at(5, 0)           # ValueError：(5, 0) 不是网格上的格子
```

<details>
<summary>English Original</summary>

`remove_all_at` takes every rectangle that covers a given cell off the grid in one change and returns their ids in
sorted order. A single `undo` reverts the whole call: every removed id names its rectangle again. A cell that no
rectangle covers gives an empty list, and the call is not a change. The cost must not depend on the rectangles
that do not cover the cell: for $k$ removed rectangles of total area $A$ the call takes $O(A + k \log k)$ time,
the $k \log k$ for sorting the ids. `count` stays $O(1)$, and `add` and `remove` keep their cost.

For example, on a new grid:

```text
g = CoverageGrid(5, 4)
g.add("red", 0, 1, 3, 3)
g.add("blue", 2, 0, 5, 2)
g.add("green", 4, 0, 5, 4)      # the whole bottom row
g.remove_all_at(2, 1)           # ["blue", "red"] -- both cover (2, 1), "green" does not
g.count(4, 1)                   # 1 -- only "green" is left
g.remove_all_at(0, 0)           # [] -- nothing covers (0, 0): not a change
g.undo()                        # True -- a single undo restores "red" and "blue" together
g.count(2, 1), g.count(4, 1)    # (2, 2)
g.undo()                        # True -- reverts the add of "green"
g.remove_all_at(5, 0)           # ValueError -- (5, 0) is not a cell
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事：

- **读写比例**：它决定整个设计。这里读远多于写，所以 `count` 是 $`O(1)`$，每次写按格子付出代价；第一条追问讨论相反的取舍。
- **一步撤销指什么**：这里一次替换算一步，撤销它就恢复被替换的矩形；什么也没改变的调用不算一步。

<details>
<summary>English Original</summary>

Worth confirming up front: the mix of reads and writes, because it decides the design (here reads dominate, so
`count` is $O(1)$ and every write pays per cell; the first follow-up takes the other side), and what one undo step
is (here a replacement is a single step whose undo restores the replaced rectangle, and a call that changes
nothing is no step).

</details>

### Part 1

`count` 不能去查看矩形，所以答案必须事先存在格子里：用一张 `rows` × `cols` 的整数表 `_counts`，`_counts[r][c]` 就是格子 `(r, c)` 的覆盖数。`add` 给矩形的每个格子加 1，步数等于矩形的面积；`count` 只读一个表项。一个从 id 到矩形的字典 `_rects` 负责 `get`，从 Part 2 开始还用来查出某个 id 覆盖了哪些格子。内存是每个格子一个整数，再加上每个矩形一个字典项。如果用 NumPy，这张表就是一个整数数组，`add` 就是切片更新 `_counts[r1:r2, c1:c2] += 1`：代价仍与面积成正比，但是向量化的。

**两个 Python 陷阱**：`count` 先检查格子，虽然不检查也能从表里读出一个数：Python 会把负下标当作从列表末尾倒数，所以 `count(-1, 0)` 会悄悄返回格子 `(rows - 1, 0)` 的覆盖数，而不是抛出 `ValueError`。这张表要逐行新建，写成 `[[0] * cols for _ in range(rows)]`；写成 `[[0] * cols] * rows` 会让每一行都是同一个列表，每次 `add` 都会出现在所有行上。

```python
class CoverageGrid:
    # count may not look at the rectangles, so every cell stores its coverage
    # and add pays for it: +1 on each cell of the rectangle, O(area)

    def __init__(self, rows: int, cols: int) -> None:
        """An empty grid of rows x cols cells. Raises ValueError unless rows >= 1 and cols >= 1."""
        if rows < 1 or cols < 1:
            raise ValueError("the grid needs at least one cell")
        self.rows, self.cols = rows, cols
        self._counts = [[0] * cols for _ in range(rows)]  # warning: not [[0] * cols] * rows, one row repeated
        self._rects: dict[str, tuple[int, int, int, int]] = {}  # id -> (r1, c1, r2, c2)

    def add(self, rect_id: str, r1: int, c1: int, r2: int, c2: int) -> None:
        """Puts the rectangle (r1, c1, r2, c2) on the grid under rect_id, which is not on the grid yet.
        O(area). Raises ValueError if the rectangle is not valid; the grid is unchanged then."""
        if not (0 <= r1 < r2 <= self.rows and 0 <= c1 < c2 <= self.cols):
            raise ValueError(f"invalid rectangle {(r1, c1, r2, c2)}")
        self._rects[rect_id] = (r1, c1, r2, c2)
        for r in range(r1, r2):
            row = self._counts[r]
            for c in range(c1, c2):
                row[c] += 1

    def get(self, rect_id: str) -> tuple[int, int, int, int] | None:
        """The rectangle (r1, c1, r2, c2) named rect_id, or None if no rectangle on the grid has this id."""
        return self._rects.get(rect_id)

    def count(self, r: int, c: int) -> int:
        """The coverage of cell (r, c): how many rectangles on the grid cover it. O(1).
        Raises ValueError if (r, c) is not a cell of the grid."""
        if not (0 <= r < self.rows and 0 <= c < self.cols):  # warning: else a negative r or c reads the far end
            raise ValueError(f"cell {(r, c)} is outside the grid")
        return self._counts[r][c]
```

<details>
<summary>English Original</summary>

`count` may not look at the rectangles, so the answer has to be waiting in the cell: a table `_counts` of `rows` ×
`cols` integers, `_counts[r][c]` being the coverage of cell `(r, c)`. `add` adds 1 to every cell of the rectangle,
as many steps as its area, and `count` reads one entry. A dict `_rects` from id to rectangle serves `get` and, from
Part 2 on, tells which cells an id covers. Memory is one integer per cell plus one entry per rectangle. With NumPy
the table is an integer array and `add` is the slice update `_counts[r1:r2, c1:c2] += 1`, still proportional to the
area but vectorised.

**Two Python traps.** `count` checks the cell first, although the table could answer without it: Python reads a
negative index from the end of a list, so `count(-1, 0)` would silently return the coverage of cell `(rows - 1, 0)`
instead of raising `ValueError`. The table is built row by row, `[[0] * cols for _ in range(rows)]`;
`[[0] * cols] * rows` would repeat one list, and every add would show up in all rows.

</details>

### Part 2

替换就是先拿掉旧矩形，再放上新矩形：旧矩形的每个格子减 1，新矩形的每个格子加 1。同时在两个矩形里的格子先减 1、再加 1，覆盖数不变，这正是要求的结果，所以矩形重叠时不需要特殊处理。两个循环合成一个函数 `_paint(rect, delta)`。合法性检查放在任何改动之前，所以抛出 `ValueError` 时旧矩形还在原处。代价是旧面积加新面积。

```python
class CoverageGrid:
    # a replacement takes the old rectangle off (-1 on its cells) and puts the new one on (+1 on its cells)
    # a cell inside both gets -1 and +1, so its coverage stays as it was

    def __init__(self, rows: int, cols: int) -> None:
        """An empty grid of rows x cols cells. Raises ValueError unless rows >= 1 and cols >= 1."""
        if rows < 1 or cols < 1:
            raise ValueError("the grid needs at least one cell")
        self.rows, self.cols = rows, cols
        self._counts = [[0] * cols for _ in range(rows)]  # warning: not [[0] * cols] * rows, one row repeated
        self._rects: dict[str, tuple[int, int, int, int]] = {}  # id -> (r1, c1, r2, c2)

    def _paint(self, rect: tuple[int, int, int, int], delta: int) -> None:
        """Adds delta (+1 or -1) to the coverage count of every cell in rect."""
        r1, c1, r2, c2 = rect
        for r in range(r1, r2):
            row = self._counts[r]
            for c in range(c1, c2):
                row[c] += delta

    def add(self, rect_id: str, r1: int, c1: int, r2: int, c2: int) -> None:
        """Puts the rectangle (r1, c1, r2, c2) on the grid under rect_id, replacing the rectangle rect_id
        named before, if any. O(area of the old and the new rectangle). Raises ValueError if the new
        rectangle is not valid; the grid is unchanged then."""
        # warning: validate before the old rectangle comes off, or a bad replacement loses it
        if not (0 <= r1 < r2 <= self.rows and 0 <= c1 < c2 <= self.cols):
            raise ValueError(f"invalid rectangle {(r1, c1, r2, c2)}")
        old = self._rects.get(rect_id)
        if old is not None:
            self._paint(old, -1)
        self._rects[rect_id] = (r1, c1, r2, c2)
        self._paint((r1, c1, r2, c2), 1)

    def get(self, rect_id: str) -> tuple[int, int, int, int] | None:
        """The rectangle (r1, c1, r2, c2) named rect_id, or None if no rectangle on the grid has this id."""
        return self._rects.get(rect_id)

    def count(self, r: int, c: int) -> int:
        """The coverage of cell (r, c): how many rectangles on the grid cover it. O(1).
        Raises ValueError if (r, c) is not a cell of the grid."""
        if not (0 <= r < self.rows and 0 <= c < self.cols):  # warning: else a negative r or c reads the far end
            raise ValueError(f"cell {(r, c)} is outside the grid")
        return self._counts[r][c]
```

<details>
<summary>English Original</summary>

A replacement is a removal of the old rectangle followed by an add of the new one: −1 on every old cell, +1 on
every new cell. A cell inside both gets −1 and +1 and keeps its coverage, as it should, so overlapping rectangles
need no special case. Both loops become one function, `_paint(rect, delta)`. The validity check comes before
anything changes, so a `ValueError` leaves the old rectangle in place. The cost is the old area plus the new area.

</details>

### Part 3

`remove` 就是替换的前一半。`add`、替换和 `remove` 都是让一个 id 对应一个新矩形，或者不再对应任何矩形，所以用一个函数 `_set(rect_id, rect)` 完成这三件事，用 `None` 表示“不对应任何矩形”。`remove` 先检查 id 是否在网格上，再调用 `_set`，所以抛出 `KeyError` 时网格不变。从这里开始，`_set` 是唯一改变网格的地方，Part 4 依赖这一点。

```python
class CoverageGrid:
    # add, a replacement and remove all make an id name a new rectangle or nothing, so one function _set
    # does all three: the old rectangle comes off (-1 on its cells) and the new one goes on (+1)

    def __init__(self, rows: int, cols: int) -> None:
        """An empty grid of rows x cols cells. Raises ValueError unless rows >= 1 and cols >= 1."""
        if rows < 1 or cols < 1:
            raise ValueError("the grid needs at least one cell")
        self.rows, self.cols = rows, cols
        self._counts = [[0] * cols for _ in range(rows)]  # warning: not [[0] * cols] * rows, one row repeated
        self._rects: dict[str, tuple[int, int, int, int]] = {}  # id -> (r1, c1, r2, c2)

    def _paint(self, rect: tuple[int, int, int, int], delta: int) -> None:
        """Adds delta (+1 or -1) to the coverage count of every cell in rect."""
        r1, c1, r2, c2 = rect
        for r in range(r1, r2):
            row = self._counts[r]
            for c in range(c1, c2):
                row[c] += delta

    def _set(self, rect_id: str, rect: tuple[int, int, int, int] | None) -> None:
        """Maps rect_id to rect (or removes it if rect is None), updating cell coverage counts in step."""
        # afterwards rect_id names rect, or nothing if rect is None
        old = self._rects.pop(rect_id, None)
        if old is not None:
            self._paint(old, -1)
        if rect is not None:
            self._rects[rect_id] = rect
            self._paint(rect, 1)

    def add(self, rect_id: str, r1: int, c1: int, r2: int, c2: int) -> None:
        """Puts the rectangle (r1, c1, r2, c2) on the grid under rect_id, replacing the rectangle rect_id
        named before, if any. O(area of the old and the new rectangle). Raises ValueError if the new
        rectangle is not valid; the grid is unchanged then."""
        if not (0 <= r1 < r2 <= self.rows and 0 <= c1 < c2 <= self.cols):
            raise ValueError(f"invalid rectangle {(r1, c1, r2, c2)}")
        self._set(rect_id, (r1, c1, r2, c2))

    def get(self, rect_id: str) -> tuple[int, int, int, int] | None:
        """The rectangle (r1, c1, r2, c2) named rect_id, or None if no rectangle on the grid has this id."""
        return self._rects.get(rect_id)

    def count(self, r: int, c: int) -> int:
        """The coverage of cell (r, c): how many rectangles on the grid cover it. O(1).
        Raises ValueError if (r, c) is not a cell of the grid."""
        if not (0 <= r < self.rows and 0 <= c < self.cols):  # warning: else a negative r or c reads the far end
            raise ValueError(f"cell {(r, c)} is outside the grid")
        return self._counts[r][c]

    def remove(self, rect_id: str) -> None:
        """Takes the rectangle named rect_id off the grid. O(area). Raises KeyError if no rectangle on the
        grid has this id; the grid is unchanged then."""
        if rect_id not in self._rects:
            raise KeyError(rect_id)
        self._set(rect_id, None)
```

<details>
<summary>English Original</summary>

`remove` is the first half of a replacement. Since `add`, a replacement and `remove` all make an id name a new
rectangle or nothing, one function `_set(rect_id, rect)` does all three, with `None` for nothing. `remove` checks
that the id is on the grid before it calls `_set`, so a `KeyError` leaves the grid unchanged. From now on `_set`
is the only place that changes the grid, which Part 4 relies on.

</details>

### Part 4

**思路**：一次修改只涉及一个 id（Part 5 里是几个），所以撤销不需要复制网格；每次修改都复制一份网格，代价是 `rows` × `cols`。只要对修改涉及的每个 id，记下它在修改之前对应的矩形（之前没有就记 `None`）就够了。

**为什么这份记录就够了**：一次修改只改变它编辑的那些 id，所以把这些 id 设回记录下的矩形，就能把 id 到矩形的整个映射恢复成修改之前的样子。覆盖数也随之恢复，因为 `_set` 是唯一改变网格的地方，并且它让覆盖数始终与映射一致：不管 id 原来对应什么矩形，`_set` 都先把它拿掉，再放上新的。

**`_commit(edits)`** 是修改的唯一入口：

1. 记下每个被编辑的 id 现在对应什么：`before`，一个由 `(id, 矩形或 None)` 二元组组成的元组。
2. 通过 `_set` 执行这些编辑。
3. 把 `before` 压入 `_history`。

**`undo`** 弹出最新的一条记录，把其中的二元组直接交给 `_set`，而不是交给 `_commit`，所以撤销本身从不被记录，也没有可以重做的东西。撤销之后，网格和被撤销的修改之前完全一样，也就是刚做完再前一次修改时的样子，所以下一次撤销可以接着撤销那一次修改：连续撤销会按相反的顺序撤销各次修改。替换不需要专门的代码：它的记录里存着旧矩形，撤销时就把旧矩形放回去。

**不算修改的调用**根本走不到 `_commit`，所以不留下记录：抛出异常的调用在检查时就失败了；用同一个 id 再放一次它已经对应的矩形的 `add` 会提前返回。如果给它们留下记录，就会用掉一次撤销，而这次撤销什么也不会恢复。

**例子**：题目里的例子，每次调用压入的记录和每次撤销弹出的记录如下：

```text
add("p", 0, 0, 3, 3)   压入 (("p", None),)
add("q", 0, 0, 1, 1)   压入 (("q", None),)
add("p", 1, 1, 2, 2)   压入 (("p", (0, 0, 3, 3)),)
remove("q")            压入 (("q", (0, 0, 1, 1)),)
add("p", 1, 1, 2, 2)   没有记录："p" 已经对应这个矩形
remove("q")            KeyError，没有记录
undo()                 弹出 (("q", (0, 0, 1, 1)),)："q" 回来了
undo()                 弹出 (("p", (0, 0, 3, 3)),)："p" 又是 (0, 0, 3, 3)
undo()                 弹出 (("q", None),)："q" 没了
undo()                 弹出 (("p", None),)："p" 没了，网格变空
undo()                 _history 为空：返回 False
```

**代价**：一次撤销的代价与那次修改相同，因为 `_set` 涂改的是同样的矩形；历史里每次修改只占一个小元组。

```python
class CoverageGrid:
    # a change touches a few ids, so undo needs no copy of the grid: for each id the change touched we note
    # the rectangle it named before (None for nothing), and undo hands these pairs back to _set
    # _set stays the only place that changes the grid, so the counts follow by themselves

    def __init__(self, rows: int, cols: int) -> None:
        """An empty grid of rows x cols cells. Raises ValueError unless rows >= 1 and cols >= 1."""
        if rows < 1 or cols < 1:
            raise ValueError("the grid needs at least one cell")
        self.rows, self.cols = rows, cols
        self._counts = [[0] * cols for _ in range(rows)]  # warning: not [[0] * cols] * rows, one row repeated
        self._rects: dict[str, tuple[int, int, int, int]] = {}  # id -> (r1, c1, r2, c2)
        self._history: list[tuple] = []  # one entry per change: ((id, rectangle before or None), ...)

    def _paint(self, rect: tuple[int, int, int, int], delta: int) -> None:
        """Adds delta (+1 or -1) to the coverage count of every cell in rect."""
        r1, c1, r2, c2 = rect
        for r in range(r1, r2):
            row = self._counts[r]
            for c in range(c1, c2):
                row[c] += delta

    def _set(self, rect_id: str, rect: tuple[int, int, int, int] | None) -> None:
        """Maps rect_id to rect (or removes it if rect is None), updating cell coverage counts in step."""
        # afterwards rect_id names rect, or nothing if rect is None
        old = self._rects.pop(rect_id, None)
        if old is not None:
            self._paint(old, -1)
        if rect is not None:
            self._rects[rect_id] = rect
            self._paint(rect, 1)

    def _commit(self, edits: list[tuple[str, tuple[int, int, int, int] | None]]) -> None:
        """Snapshots prior states of edits, applies each edit via _set, and pushes the snapshot to _history."""
        # first we note what every edited id names now, then we apply the edits, then we record the note
        before = tuple((rect_id, self._rects.get(rect_id)) for rect_id, _ in edits)
        for rect_id, rect in edits:
            self._set(rect_id, rect)
        self._history.append(before)

    def add(self, rect_id: str, r1: int, c1: int, r2: int, c2: int) -> None:
        """Puts the rectangle (r1, c1, r2, c2) on the grid under rect_id, replacing the rectangle rect_id
        named before, if any. O(area of the old and the new rectangle). Raises ValueError if the new
        rectangle is not valid; the grid is unchanged then."""
        if not (0 <= r1 < r2 <= self.rows and 0 <= c1 < c2 <= self.cols):
            raise ValueError(f"invalid rectangle {(r1, c1, r2, c2)}")
        if self._rects.get(rect_id) == (r1, c1, r2, c2):
            return  # warning: the same rectangle again changes nothing, so it must not use up an undo
        self._commit([(rect_id, (r1, c1, r2, c2))])

    def get(self, rect_id: str) -> tuple[int, int, int, int] | None:
        """The rectangle (r1, c1, r2, c2) named rect_id, or None if no rectangle on the grid has this id."""
        return self._rects.get(rect_id)

    def count(self, r: int, c: int) -> int:
        """The coverage of cell (r, c): how many rectangles on the grid cover it. O(1).
        Raises ValueError if (r, c) is not a cell of the grid."""
        if not (0 <= r < self.rows and 0 <= c < self.cols):  # warning: else a negative r or c reads the far end
            raise ValueError(f"cell {(r, c)} is outside the grid")
        return self._counts[r][c]

    def remove(self, rect_id: str) -> None:
        """Takes the rectangle named rect_id off the grid. O(area). Raises KeyError if no rectangle on the
        grid has this id; the grid is unchanged then."""
        if rect_id not in self._rects:
            raise KeyError(rect_id)
        self._commit([(rect_id, None)])

    def undo(self) -> bool:
        """Pops the latest change off the history and reverts it, returning True; returns False and does
        nothing if the history is empty. O(area of the rectangles that change put on or took off the grid)."""
        if not self._history:
            return False
        for rect_id, rect in self._history.pop():
            self._set(rect_id, rect)  # warning: _set, not _commit, or the undo would be recorded as a change
        return True
```

<details>
<summary>English Original</summary>

**The idea.** A change touches one id, or a few in Part 5, so undo needs no copy of the grid, which would cost
`rows` × `cols` per change. It is enough to note, for each id a change touches, the rectangle that id named
before, `None` if it named none.

**Why the note is enough.** A change alters only the ids it edits, so setting those ids back to their noted
rectangles restores the whole mapping from ids to rectangles as it was just before the change. The coverage comes
back with it, because `_set` is the only place that changes the grid and it keeps the counts in step with the
mapping: whatever an id named, `_set` takes that rectangle off and puts the new one on.

**`_commit(edits)`** is the one way in for a change:

1. Note what every edited id names now: `before`, a tuple of `(id, rectangle or None)` pairs.
2. Apply the edits through `_set`.
3. Push `before` onto `_history`.

**`undo`** pops the newest note and hands its pairs to `_set` directly, not to `_commit`, so an undo is never
recorded and there is nothing to redo. After an undo the grid is exactly as it was just before the reverted change,
that is, just after the change before it, so the next undo can revert that one in turn: successive undos revert the
changes in reverse order. A replacement needs no code of its own: its note holds the old rectangle, which its undo
puts back.

**What is not a change** never reaches `_commit`, so it leaves no note: a call that raises fails its check first,
and an `add` that gives an id the rectangle it names already returns early. A note for it would use up an undo that
reverts nothing.

**The example** of the statement, with the note each call pushes and each undo pops:

```text
add("p", 0, 0, 3, 3)   push (("p", None),)
add("q", 0, 0, 1, 1)   push (("q", None),)
add("p", 1, 1, 2, 2)   push (("p", (0, 0, 3, 3)),)
remove("q")            push (("q", (0, 0, 1, 1)),)
add("p", 1, 1, 2, 2)   no note: "p" names this rectangle already
remove("q")            KeyError, no note
undo()                 pop (("q", (0, 0, 1, 1)),): "q" is back
undo()                 pop (("p", (0, 0, 3, 3)),): "p" is (0, 0, 3, 3) again
undo()                 pop (("q", None),): "q" is gone
undo()                 pop (("p", None),): "p" is gone, the grid is empty
undo()                 _history is empty: False
```

**Cost.** An undo costs what the change cost, since `_set` paints the same rectangles, and the history holds one
small tuple per change.

</details>

### Part 5

**思路**：覆盖数只说明有几个矩形覆盖一个格子，不说明是哪几个。所以沿用 Part 4 的数据时，`remove_all_at` 只能扫描全部 $`n`$ 个矩形：即使只有一个矩形覆盖这个格子，甚至一个都没有，代价也是 $`O(n)`$。因此每个格子改为保存覆盖它的 id 集合，而不是 id 的个数，这些集合放在以格子为键的字典 `_cover` 里。

**改动了什么**：`count` 是格子的集合的大小，仍是 $`O(1)`$；`_paint` 原来加 1 或减 1 的地方，改为加入或丢弃一个 id，每个格子仍是 $`O(1)`$。`_set`、`_commit` 和 `undo` 与 Part 4 相同。集合一变空就删掉，所以内存随网格上矩形的总面积增长，而不是 `rows` × `cols`。没有矩形的格子在字典里没有表项，所以 `count` 要自己检查格子（`_check_cell`）：否则对网格外的格子，查字典会得到 0，而不是抛出 `ValueError`。

**`remove_all_at(r, c)`** 分四步：

1. 检查格子。
2. 把这个格子的集合复制成一个排好序的列表 `ids`：结果必须有序，而集合的遍历顺序不固定；而且后面的删除会把这个集合本身清空，所以不能直接返回它。
3. 如果 `ids` 为空，不提交，直接返回：这次调用不算修改，一条空记录会用掉一次撤销，而这次撤销什么也不会恢复。
4. 否则提交一次修改，为其中 $`k`$ 个 id 各写一条编辑 `(id, None)`。

代价是排序的 $`O(k \log k)`$，加上把 $`k`$ 个矩形从网格上拿掉的 $`O(A)`$。一次撤销把记下的 $`k`$ 个二元组全部交还给 `_set`，不需要专门的代码。在例子里，`remove_all_at(2, 1)` 返回 `["blue", "red"]`，并压入记录 `(("blue", (2, 0, 5, 2)), ("red", (0, 1, 3, 3)))`；接下来的 `undo` 把它交还给 `_set`，两个矩形一起回到网格上。

```python
class CoverageGrid:
    # a count says how many rectangles cover a cell, not which ones, and scanning all of them is O(n)
    # so each cell keeps the set of ids covering it: count is the size of the set, still O(1),
    # and _paint adds or discards an id where it added +1 or -1, still O(1) per cell
    # _set, _commit and undo do not change, and one change that removes k ids is undone in one step

    def __init__(self, rows: int, cols: int) -> None:
        """An empty grid of rows x cols cells. Raises ValueError unless rows >= 1 and cols >= 1."""
        if rows < 1 or cols < 1:
            raise ValueError("the grid needs at least one cell")
        self.rows, self.cols = rows, cols
        self._cover: dict[tuple[int, int], set[str]] = {}  # (r, c) -> ids covering it; no empty sets
        self._rects: dict[str, tuple[int, int, int, int]] = {}  # id -> (r1, c1, r2, c2)
        self._history: list[tuple] = []  # one entry per change: ((id, rectangle before or None), ...)

    def _check_cell(self, r: int, c: int) -> None:
        """Raises ValueError if (r, c) lies outside the rows x cols grid."""
        if not (0 <= r < self.rows and 0 <= c < self.cols):  # warning: a cell off the grid is an error, not 0
            raise ValueError(f"cell {(r, c)} is outside the grid")

    def _paint(self, rect_id: str, rect: tuple[int, int, int, int], covered: bool) -> None:
        """Adds (covered=True) or removes (covered=False) rect_id across rect in _cover, pruning empty sets."""
        r1, c1, r2, c2 = rect
        for r in range(r1, r2):
            for c in range(c1, c2):
                if covered:
                    self._cover.setdefault((r, c), set()).add(rect_id)
                else:
                    ids = self._cover[(r, c)]
                    ids.discard(rect_id)
                    if not ids:
                        del self._cover[(r, c)]  # so memory follows the area on the grid, not rows * cols

    def _set(self, rect_id: str, rect: tuple[int, int, int, int] | None) -> None:
        """Maps rect_id to rect (or removes it if rect is None), updating cell coverage sets in step."""
        # afterwards rect_id names rect, or nothing if rect is None
        old = self._rects.pop(rect_id, None)
        if old is not None:
            self._paint(rect_id, old, False)
        if rect is not None:
            self._rects[rect_id] = rect
            self._paint(rect_id, rect, True)

    def _commit(self, edits: list[tuple[str, tuple[int, int, int, int] | None]]) -> None:
        """Snapshots prior states of edits, applies each edit via _set, and pushes the snapshot to _history."""
        # first we note what every edited id names now, then we apply the edits, then we record the note
        before = tuple((rect_id, self._rects.get(rect_id)) for rect_id, _ in edits)
        for rect_id, rect in edits:
            self._set(rect_id, rect)
        self._history.append(before)

    def add(self, rect_id: str, r1: int, c1: int, r2: int, c2: int) -> None:
        """Puts the rectangle (r1, c1, r2, c2) on the grid under rect_id, replacing the rectangle rect_id
        named before, if any. O(area of the old and the new rectangle). Raises ValueError if the new
        rectangle is not valid; the grid is unchanged then."""
        if not (0 <= r1 < r2 <= self.rows and 0 <= c1 < c2 <= self.cols):
            raise ValueError(f"invalid rectangle {(r1, c1, r2, c2)}")
        if self._rects.get(rect_id) == (r1, c1, r2, c2):
            return  # warning: the same rectangle again changes nothing, so it must not use up an undo
        self._commit([(rect_id, (r1, c1, r2, c2))])

    def get(self, rect_id: str) -> tuple[int, int, int, int] | None:
        """The rectangle (r1, c1, r2, c2) named rect_id, or None if no rectangle on the grid has this id."""
        return self._rects.get(rect_id)

    def count(self, r: int, c: int) -> int:
        """The coverage of cell (r, c): how many rectangles on the grid cover it. O(1).
        Raises ValueError if (r, c) is not a cell of the grid."""
        self._check_cell(r, c)
        return len(self._cover.get((r, c), ()))

    def remove(self, rect_id: str) -> None:
        """Takes the rectangle named rect_id off the grid. O(area). Raises KeyError if no rectangle on the
        grid has this id; the grid is unchanged then."""
        if rect_id not in self._rects:
            raise KeyError(rect_id)
        self._commit([(rect_id, None)])

    def undo(self) -> bool:
        """Pops the latest change off the history and reverts it, returning True; returns False and does
        nothing if the history is empty. O(area of the rectangles that change put on or took off the grid)."""
        if not self._history:
            return False
        for rect_id, rect in self._history.pop():
            self._set(rect_id, rect)  # warning: _set, not _commit, or the undo would be recorded as a change
        return True

    def remove_all_at(self, r: int, c: int) -> list[str]:
        """Takes every rectangle that covers cell (r, c) off the grid as one change and returns their ids,
        sorted; returns [] (grid unchanged, not a change) if none covers it. O(A + k log k) for k removed
        rectangles of total area A. Raises ValueError if (r, c) is not a cell of the grid."""
        self._check_cell(r, c)
        # warning: a sorted copy, a set iterates in no fixed order and removing the ids empties this very set
        ids = sorted(self._cover.get((r, c), ()))
        if ids:  # warning: no empty change, it would use up an undo that reverts nothing
            self._commit([(rect_id, None) for rect_id in ids])
        return ids
```

<details>
<summary>English Original</summary>

**The idea.** The counts say how many rectangles cover a cell but not which ones, so with the data of Part 4
`remove_all_at` would scan all $n$ rectangles: $O(n)$ even when one rectangle, or none, covers the cell. So each
cell keeps the set of ids that cover it instead of their number, in a dict `_cover` keyed by cell.

**What changes.** `count` is the size of the cell's set, still $O(1)$, and `_paint` adds or discards an id where it
added or subtracted 1, still $O(1)$ per cell. `_set`, `_commit` and `undo` are those of Part 4. A set that becomes
empty is dropped, so memory follows the total area of the rectangles on the grid instead of `rows` × `cols`. Since
a cell without rectangles has no entry, `count` checks the cell itself (`_check_cell`): the dict would answer 0 for
a cell off the grid instead of raising `ValueError`.

**`remove_all_at(r, c)`** works in four steps:

1. Check the cell.
2. Copy the cell's set into a sorted list `ids`: the result must be sorted and a set has no fixed order, and the
   removals below empty this very set, so it cannot be returned itself.
3. If `ids` is empty, return it without committing: the call is not a change, and an empty note would use up an
   undo that reverts nothing.
4. Otherwise commit one change with an edit `(id, None)` for each of the $k$ ids.

The cost is $O(k \log k)$ for the sort plus $O(A)$ for painting the $k$ rectangles off. One undo hands all $k$
noted pairs back to `_set` and needs no code of its own. In the example, `remove_all_at(2, 1)` returns
`["blue", "red"]` and pushes the note `(("blue", (2, 0, 5, 2)), ("red", (0, 1, 3, 3)))`, and the next `undo`
hands it back to `_set`, which puts both rectangles back at once.

</details>

### 追问

- 写远多于读，或者网格大到放不下一张表（比如 $`10^9 \times 10^9`$）而矩形很少：这时采用相反的取舍。只保留从 id 到矩形的字典，`add`、替换和 `remove` 就都是 $`O(1)`$ 的哈希表操作，而 `count` 和 `remove_all_at` 要逐个检查矩形，耗时 $`O(n)`$。撤销不变。
- 读和写都要快：在差分数组上建一棵二维*树状数组*（Fenwick tree）。一个矩形在 `(r1, c1)` 和 `(r2, c2)` 各加 1，在 `(r1, c2)` 和 `(r2, c1)` 各减 1，格子的覆盖数就是到它为止的前缀和。所以在 $`R \times C`$ 的网格上，两种操作都是 $`O(\log R \cdot \log C)`$，与面积无关。
- 替换可以只改动覆盖数真正变化的格子：旧矩形在新矩形之外的部分，以及新矩形在旧矩形之外的部分。一个大矩形只移动一格时，这比两个面积之和小得多。
- 重做（redo）：`undo` 把一条记录交还给 `_set` 之前，先记下这些 id 当前对应的矩形，压入重做栈；任何新的修改都清空重做栈。
- 用 $`O(1)`$ 时间回答被覆盖的格子数，也就是覆盖数至少为 1 的格子数：维护一个计数器，`_paint` 在某个格子的覆盖数从 0 变成 1、或从 1 变成 0 时更新它。
- 关心叠放顺序而不是覆盖数，id 由画板分配，删除某个格子处最上层的矩形，把一组 id 作为一步删除：见[带撤销的矩形画板](../../p3-rectangle-board/README.zh.md)。

<details>
<summary>English Original</summary>

- Far more writes than reads, or a grid too large for a table (say $10^9 \times 10^9$) that holds few rectangles:
  the opposite trade-off. Keep only the dict from id to rectangle, so that `add`, a replacement and `remove` are
  $O(1)$ hash-table operations, while `count` and `remove_all_at` check every rectangle in $O(n)$. Undo is unchanged.
- Fast reads and fast writes at once: a 2D Fenwick tree over a difference array. A rectangle adds 1 at `(r1, c1)`
  and `(r2, c2)` and subtracts 1 at `(r1, c2)` and `(r2, c1)`, and the coverage of a cell is the prefix sum up to
  it, so both take $O(\log R \cdot \log C)$ on an $R \times C$ grid, whatever the area.
- A replacement can touch only the cells whose coverage changes: those of the old rectangle outside the new one,
  and the other way round, which is far less than both areas when a large rectangle moves by one cell.
- Redo: before `undo` hands a note back to `_set`, it notes what those ids name now and pushes that onto a redo
  stack; every new change clears the redo stack.
- The number of covered cells, those with coverage at least 1, in $O(1)$: a counter that `_paint` updates when a
  cell goes from 0 to 1 or from 1 to 0.
- Stacking order instead of coverage, with ids issued by the board, removing the topmost rectangle at a cell and
  removing a list of ids as one step: [Rectangle Board with Undo](../../p3-rectangle-board/README.md).

</details>

<details>
<summary>展开详解：二维差分 + 二维树状数组（2D Fenwick Tree / BIT）</summary>

这个方案把两个技巧拼在一起，让矩形更新和单点查询都摆脱矩形面积的束缚。

**1. 一维直觉：`diff[i]` 表示这一格比前一格多多少。**

```text
i:      0   1   2   3   4
a:      0   1   1   1   0      <- 真实值：区间 [1, 4) 被加了 1
diff:   0  +1   0   0  -1      <- diff[i] = a[i] - a[i-1]
```

- `diff[1] = +1`：从下标 1 开始往右，全部加 1（覆盖从这里开始）。
- `diff[4] = -1`：从下标 4 开始往右，全部减 1（覆盖到这里结束）。
- 其余为 0：和前一格一样，没有变化。

所以 `a[i] = diff[0] + ... + diff[i]`。可以类比银行账户：`diff` 是每一笔存取，`a` 是余额。

**2. 二维 `diff` 里每个值的含义：一条指令，而不是覆盖数。**

放在 `(i, j)` 的值 `v` 表示一条指令：从 `(i, j)` 开始，一直到网格右边界和下边界的整片区域 `[i, rows) × [j, cols)`，全部加上 `v`。这条指令盖得到格子 `(r, c)`，当且仅当 `i <= r` 且 `j <= c`，也就是指令在 `(r, c)` 的左上方。所以格子 `(r, c)` 的覆盖数等于它左上角所有指令之和：`a[r][c]` 就是 `diff` 在 `[0..r] × [0..c]` 内所有值的总和。单独一个 `diff[r][c]` 不等于任何格子的覆盖数。

例如在 4 × 4 网格上给矩形 `(1, 1, 3, 3)`（第 1–2 行、第 1–2 列）加 1。只在 `(1, 1)` 放一条 `+1`，会把右下整片都加上，所以还要用 3 条指令把多出来的部分抵消掉。下面是每条指令单独的效果，最后一列是四者相加：

```text
(1,1) +1       (1,3) -1       (3,1) -1         (3,3) +1       sum
0 0 0 0        0 0 0  0       0  0  0  0       0 0 0 0        0 0 0 0
0 1 1 1        0 0 0 -1       0  0  0  0       0 0 0 0        0 1 1 0
0 1 1 1     +  0 0 0 -1    +  0  0  0  0    +  0 0 0 0     =  0 1 1 0
0 1 1 1        0 0 0 -1       0 -1 -1 -1       0 0 0 1        0 0 0 0
```

- `(1,1) +1`：右下整片都加 1。
- `(1,3) -1`：去掉矩形右边多加的部分。
- `(3,1) -1`：去掉矩形下边多加的部分。
- `(3,3) +1`：右下角被前两条各减了一次（变成 -1），这里补回一次，归零。

所以 `diff` 表里只有这 4 个点非零，其余全是 0：

```text
       c=0 c=1 c=2 c=3
r=0      0   0   0   0
r=1      0  +1   0  -1
r=2      0   0   0   0
r=3      0  -1   0  +1
```

一般地，给 `[r1, r2) × [c1, c2)` 加 `delta`，就在 `(r1, c1)` 与 `(r2, c2)` 加 `delta`，在 `(r1, c2)` 与 `(r2, c1)` 减 `delta`；落在第 `rows` 行或第 `cols` 列上的角点盖不到任何格子，可以跳过。有多个矩形时，每个矩形各放自己的 4 条指令，全部加进同一张表，落在同一个点上的指令直接相加，也可能互相抵消：`diff[r][c]` 就是所有矩形在 `(r, c)` 这一点放下的指令的净和。

**3. 二维树状数组（2D Fenwick Tree）。** 如果 `diff` 存在普通二维数组里，读写交替时每次 `count` 都要重新求一次二维前缀和，耗时 $`O(R \cdot C)`$。把 `diff` 存进二维树状数组，行和列各按 `lowbit`（`x & -x`）跳跃，就能把单点更新和二维前缀和查询都做到 $`O(\log R \cdot \log C)`$。

```py
class BIT2D:
    """2D difference array backed by a 2D Fenwick tree: O(log R * log C) rect update and point query."""

    def __init__(self, rows: int, cols: int) -> None:
        self.rows, self.cols = rows, cols
        self.tree = [[0] * (cols + 1) for _ in range(rows + 1)]  # 1-indexed

    def _add_point(self, r: int, c: int, delta: int) -> None:
        """Adds delta at 0-indexed cell (r, c) in the 2D Fenwick tree in O(log R * log C)."""
        i = r + 1
        while i <= self.rows:
            j = c + 1
            while j <= self.cols:
                self.tree[i][j] += delta
                j += j & -j
            i += i & -i

    def add_rect(self, r1: int, c1: int, r2: int, c2: int, delta: int = 1) -> None:
        """Adds delta to every cell in [r1, r2) x [c1, c2) via four difference-array corner updates."""
        # 4 corner updates via 2D difference array, independent of rectangle area
        self._add_point(r1, c1, delta)
        if c2 < self.cols:
            self._add_point(r1, c2, -delta)
        if r2 < self.rows:
            self._add_point(r2, c1, -delta)
        if r2 < self.rows and c2 < self.cols:
            self._add_point(r2, c2, delta)

    def count(self, r: int, c: int) -> int:
        """Coverage of 0-indexed cell (r, c) via 2D prefix sum over [0..r] x [0..c] in O(log R * log C)."""
        # 2D prefix sum over [0..r] x [0..c]
        total = 0
        i = r + 1
        while i > 0:
            j = c + 1
            while j > 0:
                total += self.tree[i][j]
                j -= j & -j
            i -= i & -i
        return total
```

**取舍与局限**：即使矩形面积高达 $`1000 \times 1000`$，`add` / `remove` 也只需要 4 次单点更新（$`O(\log R \cdot \log C)`$，与面积无关）。但放到本题有两个局限：第一，`count` 从题目要求的 $`O(1)`$ 退化为 $`O(\log R \cdot \log C)`$；第二，树状数组只维护数值净计数，不知道具体有哪些 `rect_id` 覆盖了 `(r, c)`，因此无法直接支撑 Part 5 的 `remove_all_at`。

<details>
<summary>English Original</summary>

This approach combines two ideas so that neither `add`/`remove` nor `count` depends on the rectangle's area.

**1. 1D intuition: `diff[i]` is how much cell `i` exceeds cell `i - 1`.**

```text
i:      0   1   2   3   4
a:      0   1   1   1   0      <- actual values: [1, 4) got +1
diff:   0  +1   0   0  -1      <- diff[i] = a[i] - a[i-1]
```

- `diff[1] = +1`: from index 1 rightwards, every cell gets +1 (the coverage starts).
- `diff[4] = -1`: from index 4 rightwards, every cell gets -1 (the coverage ends).
- Every other entry is 0: the same value as the cell before it, no change.

So `a[i] = diff[0] + ... + diff[i]`, like a bank account: `diff` holds the deposits and withdrawals, `a` the
balance.

**2. What each value of the 2D `diff` means: an instruction, not a coverage.**

A value `v` stored at `(i, j)` is the instruction "add `v` to every cell from `(i, j)` to the bottom-right edge
of the grid", that is, to `[i, rows) × [j, cols)`. The instruction at `(i, j)` reaches cell `(r, c)` exactly when
`i <= r` and `j <= c`, so the coverage of `(r, c)` is the sum of all instructions in its top-left corner:
`a[r][c]` is the sum of `diff` over `[0..r] × [0..c]`. On its own, `diff[r][c]` is not the coverage of any cell.

To add 1 to the rectangle `(1, 1, 3, 3)` (rows 1–2, columns 1–2) of a 4 × 4 grid, a single `+1` at `(1, 1)`
would cover the whole bottom-right region, so three more instructions cancel the excess. Each instruction on its
own, and their sum:

```text
(1,1) +1       (1,3) -1       (3,1) -1         (3,3) +1       sum
0 0 0 0        0 0 0  0       0  0  0  0       0 0 0 0        0 0 0 0
0 1 1 1        0 0 0 -1       0  0  0  0       0 0 0 0        0 1 1 0
0 1 1 1     +  0 0 0 -1    +  0  0  0  0    +  0 0 0 0     =  0 1 1 0
0 1 1 1        0 0 0 -1       0 -1 -1 -1       0 0 0 1        0 0 0 0
```

- `(1,1) +1`: the whole bottom-right region gets +1.
- `(1,3) -1`: removes the excess to the right of the rectangle.
- `(3,1) -1`: removes the excess below the rectangle.
- `(3,3) +1`: the bottom-right corner was subtracted twice (it is now -1), so it gets 1 back.

The `diff` table holds only these 4 non-zero entries:

```text
       c=0 c=1 c=2 c=3
r=0      0   0   0   0
r=1      0  +1   0  -1
r=2      0   0   0   0
r=3      0  -1   0  +1
```

In general, adding `delta` to `[r1, r2) × [c1, c2)` puts `+delta` at `(r1, c1)` and `(r2, c2)` and `-delta` at
`(r1, c2)` and `(r2, c1)`; a corner on row `rows` or column `cols` reaches no cell and can be skipped. With
several rectangles, each adds its own 4 instructions to the same table, and instructions on the same cell add up
and may cancel out: `diff[r][c]` is the net sum of every instruction placed at `(r, c)`.

**3. 2D Fenwick tree (BIT).** On a plain 2D array, the prefix sum behind each `count` costs $O(R \cdot C)$ once
reads and writes interleave. Storing `diff` in a 2D Fenwick tree supports both single-point updates
(`i += i & -i`, `j += j & -j`) and 2D prefix-sum queries (`i -= i & -i`, `j -= j & -j`) in
$O(\log R \cdot \log C)$ time.

**Trade-offs:** even a $1000 \times 1000$ rectangle takes only 4 point updates ($O(\log R \cdot \log C)$ instead of
$`O(\text{area})`$). The downsides for this problem are twofold: `count` slows from the required $O(1)$ to
$O(\log R \cdot \log C)$, and a Fenwick tree only tracks numeric counts — it cannot list which `rect_id`s cover
`(r, c)` for Part 5's `remove_all_at`.

</details>

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random


def attempt(fn, *args):
    try:
        return ("ok", fn(*args))
    except (ValueError, KeyError) as exc:
        return ("err", type(exc))


def coverage(grid):
    return [[grid.count(r, c) for c in range(grid.cols)] for r in range(grid.rows)]


# Part 1: the example as written, then cells that must not wrap around, bad rectangles and bad sizes
g = CoverageGrid(5, 4)
g.add("red", 0, 1, 3, 3)
g.add("blue", 2, 0, 5, 2)
assert coverage(g) == [[0, 1, 1, 0],
                       [0, 1, 1, 0],
                       [1, 2, 1, 0],
                       [1, 1, 0, 0],
                       [1, 1, 0, 0]]
assert g.count(2, 1) == 2 and g.count(3, 2) == 0 and g.count(4, 1) == 1
assert g.get("red") == (0, 1, 3, 3) and g.get("green") is None
assert attempt(g.count, 5, 0) == ("err", ValueError)
assert attempt(g.add, "green", 1, 3, 4, 3) == ("err", ValueError)
assert all(attempt(g.count, *cell) == ("err", ValueError) for cell in [(-1, 0), (0, -1), (0, 4), (-5, -4)])
bad_rects = [(-1, 0, 1, 1), (0, 0, 6, 1), (0, 0, 1, 5), (3, 1, 2, 2), (0, 2, 1, 2)]
assert all(attempt(g.add, "green", *rect) == ("err", ValueError) for rect in bad_rects)
assert g.get("green") is None and coverage(g)[2] == [1, 2, 1, 0]
assert attempt(CoverageGrid, 0, 3) == ("err", ValueError) and attempt(CoverageGrid, 3, 0) == ("err", ValueError)
one = CoverageGrid(1, 1)
one.add("x", 0, 0, 1, 1)
assert one.count(0, 0) == 1 and one.get("x") == (0, 0, 1, 1)

# Part 2: the example, on the same grid
g.add("red", 1, 0, 3, 4)
assert g.count(0, 1) == 0 and g.count(2, 0) == 2 and g.get("red") == (1, 0, 3, 4)
assert attempt(g.add, "red", 3, 2, 6, 4) == ("err", ValueError) and g.get("red") == (1, 0, 3, 4)
assert g.count(1, 3) == 1
assert coverage(g) == [[0, 0, 0, 0],
                       [1, 1, 1, 1],
                       [2, 2, 1, 1],
                       [1, 1, 0, 0],
                       [1, 1, 0, 0]]

# Part 3: the example, on the same grid
g.remove("blue")
assert g.count(2, 0) == 1 and attempt(g.remove, "blue") == ("err", KeyError)
g.add("blue", 4, 3, 5, 4)
assert g.count(4, 3) == 1

# Part 4: the example as written
g = CoverageGrid(3, 3)
g.add("p", 0, 0, 3, 3)
g.add("q", 0, 0, 1, 1)
assert g.count(0, 0) == 2
g.add("p", 1, 1, 2, 2)
assert g.count(2, 2) == 0
g.remove("q")
assert g.count(0, 0) == 0
g.add("p", 1, 1, 2, 2)                                    # the same rectangle again: not a change
assert attempt(g.remove, "q") == ("err", KeyError)
assert g.undo() and g.get("q") == (0, 0, 1, 1) and g.count(0, 0) == 1
assert g.undo() and g.get("p") == (0, 0, 3, 3) and g.count(2, 2) == 1
assert g.undo() and g.get("q") is None and g.count(0, 0) == 1
assert g.undo() and g.get("p") is None and coverage(g) == [[0, 0, 0]] * 3
assert g.undo() is False

# Part 5: the example as written
g = CoverageGrid(5, 4)
g.add("red", 0, 1, 3, 3)
g.add("blue", 2, 0, 5, 2)
g.add("green", 4, 0, 5, 4)
assert g.remove_all_at(2, 1) == ["blue", "red"] and g.count(4, 1) == 1
assert g.remove_all_at(0, 0) == []
assert g.undo() and (g.count(2, 1), g.count(4, 1)) == (2, 2)
assert g.undo() and g.get("green") is None and g.count(4, 1) == 1
assert attempt(g.remove_all_at, 5, 0) == ("err", ValueError)
assert attempt(g.remove_all_at, -1, 2) == ("err", ValueError)

# one undo restores the whole group, a replaced rectangle in its latest form; ids sort as strings
g = CoverageGrid(2, 3)
g.add("Q", 0, 0, 2, 3)
g.add("d", 0, 2, 1, 3)
g.add("d", 0, 1, 2, 2)
g.add("P", 1, 1, 2, 3)
assert g.remove_all_at(1, 1) == ["P", "Q", "d"] and coverage(g) == [[0, 0, 0], [0, 0, 0]]
assert g.undo() and g.get("d") == (0, 1, 2, 2) and coverage(g) == [[1, 2, 1], [1, 3, 2]]
assert g.undo() and g.get("P") is None                    # then the add of "P"
assert g.undo() and g.get("d") == (0, 2, 1, 3)            # then the replacement


class Model:
    """From the statement alone: a dict id -> rectangle, a full copy of it per change, and every count
    found by looking at the cells of every rectangle."""

    def __init__(self, rows, cols):
        self.rows, self.cols = rows, cols
        self.rects, self.snaps = {}, []

    def cells(self, rect):
        r1, c1, r2, c2 = rect
        return {(r, c) for r in range(r1, r2) for c in range(c1, c2)}

    def change(self, rects):
        if rects != self.rects:                           # a call that leaves the grid as it was is no change
            self.snaps.append(self.rects)
            self.rects = rects

    def add(self, rect_id, r1, c1, r2, c2):
        if not (0 <= r1 < r2 <= self.rows and 0 <= c1 < c2 <= self.cols):
            raise ValueError
        self.change({**self.rects, rect_id: (r1, c1, r2, c2)})

    def remove(self, rect_id):
        if rect_id not in self.rects:
            raise KeyError
        self.change({i: rect for i, rect in self.rects.items() if i != rect_id})

    def count(self, r, c):
        if (r, c) not in self.cells((0, 0, self.rows, self.cols)):
            raise ValueError
        return sum((r, c) in self.cells(rect) for rect in self.rects.values())

    def remove_all_at(self, r, c):
        if (r, c) not in self.cells((0, 0, self.rows, self.cols)):
            raise ValueError
        hit = sorted(i for i, rect in self.rects.items() if (r, c) in self.cells(rect))
        self.change({i: rect for i, rect in self.rects.items() if i not in hit})
        return hit

    def undo(self):
        if not self.snaps:
            return False
        self.rects = self.snaps.pop()
        return True


def one_trial(seed, steps=60):
    rng = random.Random(seed)
    rows, cols = rng.randint(1, 5), rng.randint(1, 6)
    real, model = CoverageGrid(rows, cols), Model(rows, cols)
    pool = ["a", "b", "c", "A", "b2"][:rng.randint(2, 5)]
    seen = dict(replace=0, same=0, bad_add=0, bad_remove=0, group=0, empty_group=0, undo_empty=0, deep=0)
    for _ in range(steps):
        op = rng.choice(["add", "add", "add", "remove", "undo", "undo", "count", "all", "all"])
        if op == "add":
            rect_id = rng.choice(pool)
            if rect_id in model.rects and rng.random() < 0.2:
                rect = model.rects[rect_id]
            elif rng.random() < 0.85:
                r1, c1 = rng.randint(0, rows - 1), rng.randint(0, cols - 1)
                rect = (r1, c1, rng.randint(r1 + 1, rows), rng.randint(c1 + 1, cols))
            else:
                r1, c1 = rng.randint(-1, rows), rng.randint(-1, cols)
                rect = (r1, c1, r1 + rng.randint(-1, 2), c1 + rng.randint(-1, 2))
            seen["same"] += model.rects.get(rect_id) == rect
            out = attempt(real.add, rect_id, *rect), attempt(model.add, rect_id, *rect)
            seen["replace"] += rect_id in model.rects and out[1][0] == "ok"
            seen["bad_add"] += out[1][0] == "err"
        elif op == "remove":
            rect_id = rng.choice(pool)
            out = attempt(real.remove, rect_id), attempt(model.remove, rect_id)
            seen["bad_remove"] += out[1][0] == "err"
        elif op == "undo":
            out = real.undo(), model.undo()
            seen["undo_empty"] += not out[1]
        else:
            r, c = rng.randint(-1, rows), rng.randint(-1, cols)
            if model.rects and rng.random() < 0.5:            # a cell inside some rectangle, to hit groups
                r1, c1, r2, c2 = model.rects[rng.choice(sorted(model.rects))]
                r, c = rng.randrange(r1, r2), rng.randrange(c1, c2)
            fn = (real.count, model.count) if op == "count" else (real.remove_all_at, model.remove_all_at)
            out = attempt(fn[0], r, c), attempt(fn[1], r, c)
            if op == "all" and out[1][0] == "ok":
                seen["group"] += len(out[1][1]) > 1
                seen["empty_group"] += not out[1][1]
        assert out[0] == out[1], (seed, op, out)
        assert coverage(real) == [[model.count(r, c) for c in range(cols)] for r in range(rows)], (seed, op)
        assert all(real.get(i) == model.rects.get(i) for i in pool), (seed, op)
        seen["deep"] += len(model.snaps) > 4
    while model.undo():
        assert real.undo() and coverage(real) == [[model.count(r, c) for c in range(cols)] for r in range(rows)]
    assert real.undo() is False and coverage(real) == [[0] * cols for _ in range(rows)]
    return seen


totals = {}
for seed in range(400):
    for key, val in one_trial(seed).items():
        totals[key] = totals.get(key, 0) + val
print("400 random runs agree with the brute force:", totals)
assert min(totals.values()) > 200, totals
```

</details>

</details>
