# 带撤销的矩形画板

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★☆☆☆ | 中等 | SWE | data-structure, state-management, undo, spatial-index | 5 个部分 | 电话面 |
<!-- meta:end -->

## 题目

*画板*（board）是由 `width` × `height` 个单位格组成的网格，格子 `(x, y)` 的列号为 `x`、行号为 `y`（`0 <= x < width`，`0 <= y < height`）。本题分五个部分逐步构建画板，每个部分都向同一个 `Board` 类添加方法。

基本约定如下：

- **矩形（rectangle）**：由四个整数 `(x1, y1, x2, y2)` 表示，覆盖满足 `x1 <= x < x2` 且 `y1 <= y < y2` 的所有格子 `(x, y)`（两个坐标轴均为左闭右开）。当且仅当 `0 <= x1 < x2 <= width` 且 `0 <= y1 < y2 <= height` 时矩形*合法*（至少覆盖一个格子且完全位于画板内）。矩形之间允许重叠。
- **编号（id）**：每个矩形在添加时获分配一个正整数 id，从 1 开始依次递增 1；id 永不复用，即使对应矩形之后被删除也不会再次分配。
- **叠放顺序（z 序，z-order）**：后添加的矩形叠放在此前所有矩形之上。覆盖某格子的所有矩形中，id 最大的那个就是该格子的*最上层矩形*（topmost）。

<details>
<summary>English Original</summary>

A *board* is a grid of `width` × `height` unit cells. Cell `(x, y)` has column `x` and row `y`, with
`0 <= x < width` and `0 <= y < height`. A *rectangle* is given by four integers `(x1, y1, x2, y2)` and
covers the cells `(x, y)` with `x1 <= x < x2` and `y1 <= y < y2` (half-open on both axes). It is valid
when `0 <= x1 < x2 <= width` and `0 <= y1 < y2 <= height`, so it covers at least one cell and lies
inside the board. Rectangles may overlap. Build the board in five parts, each adding methods to the same
`Board` class.

Every rectangle on the board has an *id*, a positive integer assigned when it is added. The first id
issued by a board is 1, each later one is the previous plus 1, and an id is never issued twice, even if
its rectangle has been removed since. Rectangles are stacked in *z-order*: a rectangle added later lies
above every rectangle added before it. The *topmost* rectangle at a cell is the one with the largest id
among the rectangles covering that cell.

</details>

### Part 1 —— 添加

- `Board(width, height)` 创建一块空画板；要求 `width >= 1` 且 `height >= 1`，否则抛出 `ValueError`。
- `add(x1, y1, x2, y2)` 将矩形置于所有已有矩形的最上层，并返回新分配的 id；若矩形不合法，抛出 `ValueError` 且画板保持不变。
- `get(rect_id)` 返回该 id 对应的矩形 `(x1, y1, x2, y2)`；若画板上无此 id，返回 `None`。
- `ids()` 按 z 序自底向上返回画板上所有矩形的 id 列表。

```py
class Board:
    def __init__(self, width: int, height: int) -> None:
        """An empty board. Requires width >= 1 and height >= 1; raises ValueError otherwise."""

    def add(self, x1: int, y1: int, x2: int, y2: int) -> int:
        """Places a rectangle on top of all others and returns its new id.
        Raises ValueError if the rectangle is not valid; the board is unchanged then."""

    def get(self, rect_id: int) -> tuple[int, int, int, int] | None:
        """The rectangle (x1, y1, x2, y2) with this id, or None if the board holds none."""

    def ids(self) -> list[int]:
        """Ids of all rectangles on the board, in z-order from bottom to top."""
```

例如：

```text
b = Board(8, 6)
b.add(0, 0, 4, 3)         # 1
b.add(2, 1, 6, 5)         # 2
b.add(1, 1, 3, 2)         # 3
b.ids()                   # [1, 2, 3]
b.get(2)                  # (2, 1, 6, 5)
b.get(9)                  # None
b.add(5, 5, 5, 6)         # ValueError：x1 == x2，不覆盖任何格子
b.add(6, 0, 9, 2)         # ValueError：x2 > width
```

<details>
<summary>English Original</summary>

For example:

```text
b = Board(8, 6)
b.add(0, 0, 4, 3)         # 1
b.add(2, 1, 6, 5)         # 2
b.add(1, 1, 3, 2)         # 3
b.ids()                   # [1, 2, 3]
b.get(2)                  # (2, 1, 6, 5)
b.get(9)                  # None
b.add(5, 5, 5, 6)         # ValueError -- x1 == x2, no cell covered
b.add(6, 0, 9, 2)         # ValueError -- x2 > width
```

</details>

### Part 2 —— 删除

`remove(rect_id)` 删除该 id 对应的矩形，其余矩形保持原有相对 z 序；若画板上无此 id，则抛出 `KeyError` 且画板保持不变。

```py
def remove(self, rect_id: int) -> None:
    """Removes the rectangle with this id. Raises KeyError if the board holds none;
    the board is unchanged then. The remaining rectangles keep their relative z-order."""
```

例如，接着上面的画板：

```text
b.remove(2)               # 画板上剩下 id [1, 3]
b.remove(2)               # KeyError：已经删掉了
b.add(5, 0, 8, 2)         # 4：id 2 不会再分配，下一个 id 也不是 3
b.ids()                   # [1, 3, 4]
```

<details>
<summary>English Original</summary>

For example, continuing the board above:

```text
b.remove(2)               # board now holds ids [1, 3]
b.remove(2)               # KeyError -- already gone
b.add(5, 0, 8, 2)         # 4 -- the id 2 is not issued again, and the next id is not 3
b.ids()                   # [1, 3, 4]
```

</details>

### Part 3 —— 撤销

*操作*（operation）指实际改变了画板的调用，包括成功的 `add`、`remove`，以及后续部分中成功的 `remove_at`、`remove_many`；抛出异常或未造成任何改动的调用均不算操作。

- `undo()` 回退最近一次尚未回退的操作并返回 `True`；若没有可回退的操作，则不做任何改动并返回 `False`。
- 连续调用 `undo()` 会继续向前回退。回退后，画板完全恢复至该操作前的状态：包含相同的矩形、各自的 id 和相同的 z 序。
- id 计数器不会回退。

```py
def undo(self) -> bool:
    """Reverts the most recent operation not yet reverted and returns True,
    or returns False and does nothing if there is no such operation."""
```

例如，接着上面的画板（历史依次是 add 1、add 2、add 3、remove 2、add 4）：

```text
b.undo()                  # True：矩形 4 没了，ids [1, 3]
b.undo()                  # True：矩形 2 回来了，ids [1, 2, 3]，z 序和原来一样
b.add(0, 4, 2, 6)         # 5：不是 4，undo 之后 id 也不复用
b.undo()                  # True：ids [1, 2, 3]
b.undo(); b.undo(); b.undo()   # 每次都返回 True，依次回退 add 3、add 2、add 1，ids 变为 []
b.undo()                  # False：没有可回退的操作了
```

<details>
<summary>English Original</summary>

An *operation* is a call that changes the board: a successful `add` or `remove`, and from the next parts
on a successful `remove_at` or `remove_many`. A call that raises, or that changes nothing, is not an
operation. `undo` reverts the most recent operation that has not been reverted yet, and can be called
repeatedly to walk further back. After `undo` the board is exactly as it was before that operation:
the same rectangles with the same ids and the same z-order. The id counter is not rolled back.

For example, on the board above (history: add 1, add 2, add 3, remove 2, add 4):

```text
b.undo()                  # True  -- the rectangle 4 is gone:  ids [1, 3]
b.undo()                  # True  -- the rectangle 2 is back:  ids [1, 2, 3], z-order as before
b.add(0, 4, 2, 6)         # 5     -- not 4: ids are never reused, also after an undo
b.undo()                  # True  -- ids [1, 2, 3]
b.undo(); b.undo(); b.undo()   # True each time -> ids [], after undoing add 3, add 2, add 1
b.undo()                  # False -- nothing left to undo
```

</details>

### Part 4 —— 删除某个格子处的矩形

`remove_at(x, y)` 删除覆盖格子 `(x, y)` 的最上层矩形并返回其 id；若没有矩形覆盖该格子，则返回 `None` 且画板不变；若 `(x, y)` 不在画板范围内，抛出 `ValueError`。成功的 `remove_at` 与 `remove` 一样记作一次操作，可被 `undo` 回退。

```py
def remove_at(self, x: int, y: int) -> int | None:
    """Removes the topmost rectangle covering cell (x, y) and returns its id, or returns None
    (board unchanged) if no rectangle covers the cell. Raises ValueError if (x, y) is not a
    cell of the board."""
```

例如，新建一块 `Board(8, 6)`，依次添加 `(0, 0, 4, 3)`、`(2, 1, 6, 5)`、`(1, 1, 3, 2)`，它们的 id 是 1、2、3：

```text
b.remove_at(2, 1)         # 3：三个矩形都覆盖 (2, 1)，id 3 在最上层
b.remove_at(2, 1)         # 2
b.remove_at(5, 4)         # None：只有 id 2 覆盖过 (5, 4)，而它已经被删了
b.remove_at(4, 0)         # None：右边界 x2 不含在内，id 1 只覆盖第 0..3 列
b.undo()                  # True：回退第二次 remove_at(2, 1)，id 2 回来了
```

<details>
<summary>English Original</summary>

A successful `remove_at` is one operation, reverted by `undo` like `remove`.

For example, on a fresh `Board(8, 6)` holding `(0, 0, 4, 3)`, `(2, 1, 6, 5)` and `(1, 1, 3, 2)` as ids 1, 2, 3:

```text
b.remove_at(2, 1)         # 3     -- all three cover (2, 1); id 3 is the topmost
b.remove_at(2, 1)         # 2
b.remove_at(5, 4)         # None  -- only id 2 covered (5, 4), and it is gone
b.remove_at(4, 0)         # None  -- x2 is excluded: id 1 covers columns 0..3 only
b.undo()                  # True  -- reverts the second remove_at(2, 1): id 2 is back
```

</details>

### Part 5 —— 批量删除

`remove_many(rect_ids)` 将列表中的所有矩形作为一次原子操作一起删除：

- 若列表中出现重复 id，抛出 `ValueError`；若有任意 id 不在画板上，抛出 `KeyError`；两种错误情况下均不删除任何矩形。
- 空列表不做任何操作，也不记入撤销历史。
- 一次 `undo` 回退整次 `remove_many`：所有被删矩形一并恢复，并各自保持原来的 id 和 z 序。

```py
def remove_many(self, rect_ids: list[int]) -> None:
    """Removes all the listed rectangles as one operation. Raises ValueError if the list contains
    the same id twice, and KeyError if any id is not on the board; in both cases nothing is removed.
    An empty list does nothing and is not an operation."""
```

例如，像 Part 4 那样新建一块有 id 1、2、3 的 `Board(8, 6)`：

```text
b.remove_many([3, 1])     # ids [2]
b.undo()                  # True：一步就把两个矩形都恢复了，ids [1, 2, 3]
b.remove_many([1, 9])     # KeyError：9 不在画板上，id 1 也没有被删
b.remove_many([2, 2])     # ValueError
b.remove_many([])         # 什么也不发生
b.undo()                  # True：回退的是 add 3，而不是一个空操作
```

<details>
<summary>English Original</summary>

One `undo` reverts a whole `remove_many` call: all its rectangles come back together, each with its
original id and z-order.

For example, on a fresh `Board(8, 6)` holding ids 1, 2, 3 as in Part 4:

```text
b.remove_many([3, 1])     # ids [2]
b.undo()                  # True -- one step brings back both: ids [1, 2, 3]
b.remove_many([1, 9])     # KeyError -- 9 is not on the board; id 1 is still there
b.remove_many([2, 2])     # ValueError
b.remove_many([])         # nothing happens
b.undo()                  # True -- reverts the add of id 3, not an empty operation
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认三件事：

- **id 是否永不复用**：若是，一个 id 在整个程序运行期间始终唯一对应同一个矩形。
- **撤销是否影响 id 计数器**：这两点题面已明确规定，下文设计也仅依赖这两点。
- **“批量删除”的参数含义**：是传入一组 id（如本题主实现），还是删除覆盖某个格子的全部矩形（Part 5 末尾一并给出）。

<details>
<summary>English Original</summary>

Worth confirming up front: that an id is never reused (so it can name a rectangle for as long as the
program runs), and what an undone operation does to the id counter. Both are fixed by the statement
above; the design below does not depend on any more detail than that. Also what a "batch removal" takes:
a list of ids, as here, or every rectangle that covers a given cell, which Part 5 also handles.

</details>

### 设计

z 序不需要单独的数据结构：由于 id 严格单调递增且永不复用，z 序与 id 顺序完全等价。因此只需一个字典维护 `id -> (x1, y1, x2, y2)`：之后即便把已删除的 `(id, rect)` 重新插回字典，无论它在字典中的顺序如何，其 z 位置都会自动恢复，`ids()` 只需对键排序即可得到自底向上的 z 序。

按真实的面试节奏，Part 1 和 Part 2 先直接操作字典实现 `add` 和 `remove`，在尚未提出 `undo` 需求之前不必过早抽象。等到 Part 3 引入 `undo` 时，再顺势将所有写操作重构为可逆的*变更*（change）记录：包含两个 `(id, rect)` 元组 `added` 和 `removed`，将其互换即可得到精确的*逆变更*（inverse）。所有状态修改统一经由 `_apply(change)`，所有需记录的操作统一经由 `_commit(change)`。这样一来，Part 4 和 Part 5 就水到渠成：`remove_at` 直接委托给 `remove`，批量删除（`remove_many` 或 `remove_all_at`）只是构造一个 `removed` 包含多个矩形的单次变更，因此 `undo` 无需任何额外代码即可一步回退整批删除。

<details>
<summary>English Original</summary>

Z-order needs no data structure of its own: it is the id order, since ids grow monotonically and are never
reused. Storing rectangles in a dict `id -> (x1, y1, x2, y2)` is therefore enough: reinserting a removed
pair later restores its z-position automatically, wherever the dictionary happens to put it, and `ids()`
sorts the keys to read the order off.

In a live interview, Parts 1 and 2 start with direct dictionary mutations (`add` and `remove`) — there is
no reason to invent an undo framework before `undo` is asked. Once Part 3 introduces `undo`, we refactor
mutations into a small reversible *change* record: a tuple `added` of `(id, rectangle)` pairs and a tuple
`removed` of `(id, rectangle)` pairs, whose *inverse* swaps the two tuples. Routing every mutation through
`_apply(change)` and every recorded operation through `_commit(change)` makes Parts 4 and 5 trivial:
`remove_at` delegates to `remove`, and a batch removal (`remove_many` or `remove_all_at`) is just one
`Change` with several `removed` pairs, so `undo` reverts the whole batch in one step with no extra code.

</details>

### Part 1

`add` 先校验坐标合法性，再取下一个 id 并写入 `self._rects`。画板用字典维护从 id 到矩形坐标的映射，因此 `add` 与 `get` 均为 $`O(1)`$；画板上有 $`n`$ 个矩形时，`ids()` 为 $`O(n \log n)`$。

```py
class Board:
    def __init__(self, width: int, height: int) -> None:
        """An empty board. Requires width >= 1 and height >= 1; raises ValueError otherwise."""
        if width < 1 or height < 1:
            raise ValueError("board must have at least one cell")
        self.width, self.height = width, height
        self._rects: dict[int, tuple[int, int, int, int]] = {}  # id -> (x1, y1, x2, y2)
        self._next_id = 1

    def add(self, x1: int, y1: int, x2: int, y2: int) -> int:
        """Places a rectangle on top of all others and returns its new id.
        Raises ValueError if the rectangle is not valid; the board is unchanged then."""
        if not (0 <= x1 < x2 <= self.width and 0 <= y1 < y2 <= self.height):
            raise ValueError(f"invalid rectangle {(x1, y1, x2, y2)}")
        rect_id = self._next_id
        self._next_id += 1
        self._rects[rect_id] = (x1, y1, x2, y2)
        return rect_id

    def get(self, rect_id: int) -> tuple[int, int, int, int] | None:
        """The rectangle (x1, y1, x2, y2) with this id, or None if the board holds none."""
        return self._rects.get(rect_id)

    def ids(self) -> list[int]:
        """Ids of all rectangles on the board, in z-order from bottom to top."""
        return sorted(self._rects)
```

<details>
<summary>English Original</summary>

`add` validates the bounds, takes the next id, and inserts into `self._rects`. The board keeps a dictionary
from id to rectangle, so `add` and `get` are $O(1)$ and `ids` is $O(n \log n)$ for $n$ rectangles on the board.

</details>

### Part 2

`remove` 在删除前先检查矩形是否存在，确保抛出 `KeyError` 时画板保持不变。时间复杂度为 $`O(1)`$。

```py
class Board:
    # Part 1 unchanged; add remove()

    def remove(self, rect_id: int) -> None:
        """Removes the rectangle with this id. Raises KeyError if the board holds none;
        the board is unchanged then. The remaining rectangles keep their relative z-order."""
        if rect_id not in self._rects:
            raise KeyError(rect_id)
        del self._rects[rect_id]
```

<details>
<summary>English Original</summary>

`remove` checks that the id is on the board before deleting it, so a `KeyError` leaves the board untouched.
$O(1)$.

</details>

### Part 3

**思路**：每个操作都是从画板上拿掉一些 `(id, rect)` 对、再放上另一些，所以我们把它记成一个 `Change`：元组 `added` 是它插入的对，元组 `removed` 是它删除的对。`inverse()` 互换这两个元组，撤销一个操作就是应用它的变更的逆。随着 `undo` 到来，这正是面试中围绕 `Change` 重构 `add` 和 `remove` 的最佳时机。

**两个辅助函数**：`_apply(change)` 删除 `removed` 里的对、插入 `added` 里的对，它是唯一修改画板的地方。`_commit(change)` 应用一个变更，并把它压入 `_history`。`add` 和 `remove` 先校验参数，校验通过后才提交，所以抛出异常的调用既不改变画板，也不留下记录：它不算操作。

**`undo`** 弹出最新的变更，经由 `_apply`（而不是 `_commit`）应用它的逆，所以回退本身不被记入历史；本题没有重做（redo），所以也不用压入别的栈。`undo` 总是回退最近一次尚未回退的操作，所以这时的画板正是那次操作刚做完的样子；删掉它的 `added`、插回它的 `removed`，就得到操作之前的画板，id 也不变。z 序就是 id 顺序，所以 z 序也随之恢复。

**id 计数器**：`_next_id` 只增不减，`undo` 也不碰它，所以被撤销的 `add` 不会交还它的 id，下一次 `add` 拿到的是新 id，这正是题目的要求。

**例子**：题目里的例子，记下每次调用之后的历史栈；`+k` 表示加入 id 为 `k` 的对的变更，`-k` 表示删除它的变更：

```text
调用               返回     历史（最新的在最后）    ids()
add(0, 0, 4, 3)    1        +1                      [1]
add(2, 1, 6, 5)    2        +1 +2                   [1, 2]
add(1, 1, 3, 2)    3        +1 +2 +3                [1, 2, 3]
remove(2)          None     +1 +2 +3 -2             [1, 3]
add(5, 0, 8, 2)    4        +1 +2 +3 -2 +4          [1, 3, 4]
undo()             True     +1 +2 +3 -2             [1, 3]
undo()             True     +1 +2 +3                [1, 2, 3]
add(0, 4, 2, 6)    5        +1 +2 +3 +5             [1, 2, 3, 5]
undo()             True     +1 +2 +3                [1, 2, 3]
```

第二次撤销之后，字典里键的顺序是 1、3、2，因为 2 是最后插回去的；`ids()` 排序之后才得到 z 序 `[1, 2, 3]`。

**代价**：`undo` 的耗时与所回退变更的大小成正比。历史栈中每次操作只保存一个小元组，不复制整块画板，因此内存只随操作次数线性增长，而非随“画板大小 × 操作数”增长。

```py
from typing import NamedTuple


# every operation takes some rectangles off the board and puts some others on: a Change
# its inverse swaps the two tuples, so undo is "apply the inverse of the last change"
class Change(NamedTuple):
    added: tuple  # ((id, rect), ...) inserted by this change
    removed: tuple  # ((id, rect), ...) deleted by this change

    def inverse(self) -> "Change":
        """Returns the reverse change that undoes this one by swapping added and removed."""
        return Change(added=self.removed, removed=self.added)


class Board:
    def __init__(self, width: int, height: int) -> None:
        if width < 1 or height < 1:
            raise ValueError("board must have at least one cell")
        self.width, self.height = width, height
        self._rects: dict[int, tuple[int, int, int, int]] = {}
        self._next_id = 1
        self._history: list[Change] = []

    # get, ids unchanged from Part 1 (warning: z-order is id order; dict order is not, once a removal is undone)

    def _apply(self, change: Change) -> None:
        """Applies change to _rects by deleting change.removed and inserting change.added."""
        # the only place that mutates the board
        for rect_id, _ in change.removed:
            del self._rects[rect_id]
        for rect_id, rect in change.added:
            self._rects[rect_id] = rect

    def _commit(self, change: Change) -> None:
        """Applies change to the board and records it on the undo history."""
        self._apply(change)
        # warning: callers validate first, so a change is only recorded once it has happened
        self._history.append(change)

    def add(self, x1: int, y1: int, x2: int, y2: int) -> int:
        """Places a rectangle on top of all others and returns its new id.
        Raises ValueError if the rectangle is not valid; the board is unchanged then."""
        if not (0 <= x1 < x2 <= self.width and 0 <= y1 < y2 <= self.height):
            raise ValueError(f"invalid rectangle {(x1, y1, x2, y2)}")
        rect_id = self._next_id
        # warning: only ever incremented, so an undo of this add cannot hand the id out again
        self._next_id += 1
        self._commit(Change(added=((rect_id, (x1, y1, x2, y2)),), removed=()))
        return rect_id

    def remove(self, rect_id: int) -> None:
        """Removes the rectangle with this id. Raises KeyError if the board holds none;
        the board is unchanged then. The remaining rectangles keep their relative z-order."""
        if rect_id not in self._rects:
            raise KeyError(rect_id)
        self._commit(Change(added=(), removed=((rect_id, self._rects[rect_id]),)))

    def undo(self) -> bool:
        """Reverts the most recent operation not yet reverted and returns True,
        or returns False and does nothing if there is no such operation."""
        if not self._history:
            return False
        self._apply(self._history.pop().inverse())  # warning: _apply, not _commit: an undo is not an operation
        return True
```

<details>
<summary>English Original</summary>

**The idea.** Every operation takes some `(id, rectangle)` pairs off the board and puts some others on, so we
record it as a `Change`: a tuple `added` of the pairs it inserts and a tuple `removed` of the pairs it deletes. Its
`inverse()` swaps the two tuples, and undoing an operation means applying the inverse of its change. Now that
`undo` arrives, this is the right moment in an interview to refactor `add` and `remove` around `Change`.

**Two helpers.** `_apply(change)` deletes the `removed` pairs and inserts the `added` ones; it is the only place
that mutates the board. `_commit(change)` applies a change and pushes it onto `_history`. `add` and `remove`
validate their arguments before they commit, so a call that raises changes nothing and records nothing: it is not
an operation.

**`undo`** pops the newest change and applies its inverse through `_apply`, not `_commit`, so reverting is not
itself recorded; there is no redo, so nothing is pushed anywhere else. Since `undo` always reverts the latest
operation not yet reverted, the board is exactly as that operation left it, and deleting its `added` pairs and
reinserting its `removed` pairs gives back the board from before it, with the same ids. Z-order is id order, so
the z-order comes back too.

**The id counter.** `_next_id` only ever goes up and `undo` does not touch it, so an undone `add` does not give its
id back, and the next `add` takes a new one, as the statement requires.

**The example** of the statement, with the history after each call; `+k` is the change that adds the pair of id
`k`, `-k` the one that removes it:

```text
call               returns  history (newest last)   ids()
add(0, 0, 4, 3)    1        +1                      [1]
add(2, 1, 6, 5)    2        +1 +2                   [1, 2]
add(1, 1, 3, 2)    3        +1 +2 +3                [1, 2, 3]
remove(2)          None     +1 +2 +3 -2             [1, 3]
add(5, 0, 8, 2)    4        +1 +2 +3 -2 +4          [1, 3, 4]
undo()             True     +1 +2 +3 -2             [1, 3]
undo()             True     +1 +2 +3                [1, 2, 3]
add(0, 4, 2, 6)    5        +1 +2 +3 +5             [1, 2, 3, 5]
undo()             True     +1 +2 +3                [1, 2, 3]
```

After the second undo the dict holds its keys in the order 1, 3, 2, since 2 was inserted last; `ids()` sorts them
back into the z-order `[1, 2, 3]`.

**Cost.** `undo` costs time proportional to the size of the change it reverts. The history holds one small tuple
per operation and no copy of the board, so memory grows with the number of operations, not with the board size
times the number of operations.

</details>

### Part 4

扫描所有矩形，在覆盖目标格子的矩形中取最大 id，再委托给 `remove` 执行删除，这样成功的调用恰好记为一次操作，没有矩形覆盖的格子则不留下任何记录。最大的 id 就是最上层的矩形，因为 z 序就是 id 顺序；不能依赖字典遍历键的顺序，因为撤销一次删除会把那个 id 重新插到最后。单次调用时间复杂度为 $`O(n)`$。`ValueError` 越界检查放在最前面，确保画板外的坐标抛出异常，而不是被误判为“无矩形覆盖”。

```py
class Board:
    # Parts 1–3 unchanged; add remove_at()

    def remove_at(self, x: int, y: int) -> int | None:
        """Removes the topmost rectangle covering cell (x, y) and returns its id, or returns None
        (board unchanged) if no rectangle covers the cell. Raises ValueError if (x, y) is not a
        cell of the board."""
        if not (0 <= x < self.width and 0 <= y < self.height):
            raise ValueError(f"cell {(x, y)} is outside the board")
        # we keep the largest id among the rectangles covering the cell
        ans = None
        for rect_id, (x1, y1, x2, y2) in self._rects.items():
            if x1 <= x < x2 and y1 <= y < y2 and (ans is None or rect_id > ans):
                ans = rect_id  # warning: compare ids, do not rely on the iteration order of the dict
        if ans is not None:
            self.remove(ans)  # warning: reuse remove, so this is recorded as exactly one operation
        return ans
```

当矩形数量很大时，全量扫描会成为性能瓶颈，可以用*均匀网格索引*（uniform grid index）优化：

- 选定桶边长 $`s`$，将画板划分为若干 $`s \times s`$ 的格子块作为桶（bucket），每个桶维护与其相交的矩形 id 集合。
- `remove_at(x, y)` 只需读取 `(x, y)` 所在的单个桶，在真正覆盖该格子的矩形中取最大 id，代价只取决于该桶内的矩形数而非总数 $`n`$。
- `add` 和 `remove` 需在矩形触及的每个桶中插入或删除 id，对 $`w \times h`$ 的矩形开销为 $`O((w/s + 1)(h/s + 1))`$。
- 由于所有修改本来就统一经由 `_apply` 执行，只需在 `_apply` 一处同步维护该索引，`undo` 和 `remove_many` 均无需改动。

<details>
<summary>English Original</summary>

Scan every rectangle, keep the largest id among those covering the cell, and delegate to `remove`, so a successful
call is recorded as exactly one operation and an uncovered cell records nothing. The largest id is the topmost
rectangle because z-order is id order; the order in which the dict yields its keys would not do, since an undone
removal reinserts its id at the end. $O(n)$ per call. The `ValueError` check comes first, so an out-of-board cell
is an error and not just an uncovered cell.

For many rectangles the scan is the bottleneck. A *uniform grid index* fixes it: pick a bucket size
$s$ and keep, for each bucket (an $s \times s$ block of cells), the set of ids of rectangles that
intersect it. `remove_at` reads one bucket and takes the largest id that really covers the cell, so
its cost is the occupancy of one bucket, not $n$. `add` and `remove` insert into or delete from every
bucket the rectangle touches, $O((w/s + 1)(h/s + 1))$ for a $w \times h$ rectangle. Because every
mutation already goes through `_apply`, the index is maintained in that one function and neither
`undo` nor `remove_many` changes.

</details>

### Part 5

实现 `remove_many` 时先完整校验整个列表，再提交一次在 `removed` 中包含全部 `(id, rect)` 对的变更：校验结束前不修改任何状态，保证调用的原子性；变更只记录一次，保证 `undo` 一步回退整批删除。空列表能通过校验，但会在 `_commit` 之前返回：历史里的空变更会白白用掉一次 `undo`，而这次 `undo` 什么也不会回退。删除 $`k`$ 个 id 的时间复杂度为 $`O(k)`$。

“批量删除”的另一种理解（`remove_all_at`）是：删除覆盖某个格子的所有矩形，而不是删除一组 id。这还是同一种变更，只是找 id 的方式不同：自下而上收集覆盖这个格子的 id，交给 `remove_many`，这样整个删除是一次操作，一次 `undo` 就能回退。下面是合并了 Parts 1–5 的完整可运行 `Change` 与 `Board` 实现。

```python
from typing import NamedTuple


# every operation takes some rectangles off the board and puts some others on: a Change
# its inverse swaps the two tuples, so undo is "apply the inverse of the last change"
class Change(NamedTuple):
    added: tuple  # ((id, rect), ...) inserted by this change
    removed: tuple  # ((id, rect), ...) deleted by this change

    def inverse(self) -> "Change":
        """Returns the reverse change that undoes this one by swapping added and removed."""
        return Change(added=self.removed, removed=self.added)


class Board:
    def __init__(self, width: int, height: int) -> None:
        """An empty board. Requires width >= 1 and height >= 1; raises ValueError otherwise."""
        if width < 1 or height < 1:
            raise ValueError("board must have at least one cell")
        self.width, self.height = width, height
        self._rects: dict[int, tuple[int, int, int, int]] = {}  # id -> (x1, y1, x2, y2)
        self._next_id = 1
        self._history: list[Change] = []

    def _apply(self, change: Change) -> None:
        """Applies change to _rects by deleting change.removed and inserting change.added."""
        # the only place that mutates the board
        for rect_id, _ in change.removed:
            del self._rects[rect_id]
        for rect_id, rect in change.added:
            self._rects[rect_id] = rect

    def _commit(self, change: Change) -> None:
        """Applies change to the board and records it on the undo history."""
        self._apply(change)
        # warning: callers validate first, so a change is only recorded once it has happened
        self._history.append(change)

    def add(self, x1: int, y1: int, x2: int, y2: int) -> int:
        """Places a rectangle on top of all others and returns its new id.
        Raises ValueError if the rectangle is not valid; the board is unchanged then."""
        if not (0 <= x1 < x2 <= self.width and 0 <= y1 < y2 <= self.height):
            raise ValueError(f"invalid rectangle {(x1, y1, x2, y2)}")
        rect_id = self._next_id
        # warning: only ever incremented, so an undo of this add cannot hand the id out again
        self._next_id += 1
        self._commit(Change(added=((rect_id, (x1, y1, x2, y2)),), removed=()))
        return rect_id

    def get(self, rect_id: int) -> tuple[int, int, int, int] | None:
        """The rectangle (x1, y1, x2, y2) with this id, or None if the board holds none."""
        return self._rects.get(rect_id)

    def ids(self) -> list[int]:
        """Ids of all rectangles on the board, in z-order from bottom to top."""
        return sorted(self._rects)  # warning: z-order is id order; dict order is not, once a removal is undone

    def remove(self, rect_id: int) -> None:
        """Removes the rectangle with this id. Raises KeyError if the board holds none;
        the board is unchanged then. The remaining rectangles keep their relative z-order."""
        if rect_id not in self._rects:
            raise KeyError(rect_id)
        self._commit(Change(added=(), removed=((rect_id, self._rects[rect_id]),)))

    def undo(self) -> bool:
        """Reverts the most recent operation not yet reverted and returns True,
        or returns False and does nothing if there is no such operation."""
        if not self._history:
            return False
        self._apply(self._history.pop().inverse())  # warning: _apply, not _commit: an undo is not an operation
        return True

    def remove_at(self, x: int, y: int) -> int | None:
        """Removes the topmost rectangle covering cell (x, y) and returns its id, or returns None
        (board unchanged) if no rectangle covers the cell. Raises ValueError if (x, y) is not a
        cell of the board."""
        if not (0 <= x < self.width and 0 <= y < self.height):
            raise ValueError(f"cell {(x, y)} is outside the board")
        # we keep the largest id among the rectangles covering the cell
        ans = None
        for rect_id, (x1, y1, x2, y2) in self._rects.items():
            if x1 <= x < x2 and y1 <= y < y2 and (ans is None or rect_id > ans):
                ans = rect_id  # warning: compare ids, do not rely on the iteration order of the dict
        if ans is not None:
            self.remove(ans)  # warning: reuse remove, so this is recorded as exactly one operation
        return ans

    def remove_many(self, rect_ids: list[int]) -> None:
        """Removes all the listed rectangles as one operation. Raises ValueError if the list contains
        the same id twice, and KeyError if any id is not on the board; in both cases nothing is removed.
        An empty list does nothing and is not an operation."""
        # first we validate the whole list, so nothing is removed on an error
        if len(set(rect_ids)) != len(rect_ids):
            raise ValueError("duplicate id in batch")
        for rect_id in rect_ids:
            if rect_id not in self._rects:
                raise KeyError(rect_id)
        if not rect_ids:
            return  # warning: an empty batch must not push an empty change onto the history
        # then one change for the whole batch, so one undo reverts it
        self._commit(Change(added=(), removed=tuple((rect_id, self._rects[rect_id]) for rect_id in rect_ids)))

    def remove_all_at(self, x: int, y: int) -> list[int]:
        """Removes every rectangle covering cell (x, y) as one operation and returns their ids, bottom to
        top; returns [] (board unchanged, not an operation) if none covers the cell. Raises ValueError if
        (x, y) is not a cell of the board."""
        if not (0 <= x < self.width and 0 <= y < self.height):
            raise ValueError(f"cell {(x, y)} is outside the board")
        ans = []
        for rect_id in self.ids():
            x1, y1, x2, y2 = self._rects[rect_id]
            if x1 <= x < x2 and y1 <= y < y2:
                ans.append(rect_id)
        self.remove_many(ans)  # warning: one change for all of them, so one undo; an empty list is not an operation
        return ans
```

<details>
<summary>English Original</summary>

For `remove_many`, validate the whole list first, then commit a single change whose `removed` holds every
pair. Nothing is modified before validation ends, which makes the call atomic; the change is recorded once,
which makes `undo` revert it as one step. An empty list passes the validation but returns before `_commit`: an
empty change on the history would use up an `undo` that reverts nothing. $O(k)$ for $k$ ids.

The other reading of "batch removal" (`remove_all_at`) removes every rectangle that covers a given cell
instead of a list of ids. It is the same change with another way of finding the ids: collect the covering
ids, bottom to top, and hand them to `remove_many`, which makes the whole removal one operation and one
`undo`. Below is the complete, runnable `Change` and `Board` combining Parts 1–5.

</details>

### 追问

- 增加 `redo`：额外维护一个重做栈，`undo` 时将回退的变更压入重做栈，任何新的写操作则清空重做栈；`Change` 对象已携带全部所需信息。
- 限制历史容量：使用 `deque(maxlen=N)`，仅保留最近 $`N`$ 次操作。
- 支持移动矩形或调整 z 序：此时 z 序不能再等同于 id，需要为每个矩形单独存储 z 键；一次移动可表示为“移除旧 `(id, rect)` 对并重新加入新对”的单次变更。
- 事务式合并撤销：提供 `begin()` / `end()` 接口，将期间的变更暂存到缓冲区，在 `end()` 时合并为单个 `Change` 入栈。
- 只读查询 `topmost(x, y)`：复用相同的均匀网格索引，仅查找不删除。

<details>
<summary>English Original</summary>

- Add `redo`: a second stack that `undo` pushes onto and every new operation clears; the `Change` already carries everything needed.
- Bound the history to the last $N$ operations by using a `deque(maxlen=N)`.
- Let a rectangle move or change z-order: z can no longer be the id, so store an explicit z-key per rectangle and make a move a change that removes and re-adds the pair.
- Group several calls into one undo step with `begin()` / `end()`: buffer the changes and merge them into one on `end`.
- Answer `topmost(x, y)` without removing, using the same grid index.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
def attempt(fn, *args):
    try:
        return ("ok", fn(*args))
    except (ValueError, KeyError) as exc:
        return ("err", type(exc))


# every example in the problem statement, run as written
b = Board(8, 6)
assert [b.add(0, 0, 4, 3), b.add(2, 1, 6, 5), b.add(1, 1, 3, 2)] == [1, 2, 3]
assert b.ids() == [1, 2, 3] and b.get(2) == (2, 1, 6, 5) and b.get(9) is None
assert attempt(b.add, 5, 5, 5, 6) == ("err", ValueError)
assert attempt(b.add, 6, 0, 9, 2) == ("err", ValueError)
assert b.ids() == [1, 2, 3]

b.remove(2)
assert b.ids() == [1, 3] and attempt(b.remove, 2) == ("err", KeyError)
assert b.add(5, 0, 8, 2) == 4 and b.ids() == [1, 3, 4]

assert b.undo() and b.ids() == [1, 3]
assert b.undo() and b.ids() == [1, 2, 3] and b.get(2) == (2, 1, 6, 5)
assert b.add(0, 4, 2, 6) == 5
assert b.undo() and b.ids() == [1, 2, 3]
assert b.undo() and b.undo() and b.undo() and b.ids() == []
assert b.undo() is False

def fresh():
    board = Board(8, 6)
    board.add(0, 0, 4, 3); board.add(2, 1, 6, 5); board.add(1, 1, 3, 2)
    return board

b = fresh()
assert b.remove_at(2, 1) == 3 and b.remove_at(2, 1) == 2
assert b.remove_at(5, 4) is None and b.remove_at(4, 0) is None
assert attempt(b.remove_at, 8, 0) == ("err", ValueError)
assert b.undo() and b.ids() == [1, 2]                 # reverts the second remove_at
assert b.remove_at(2, 1) == 2                         # id 2 is topmost again

b = fresh()
b.remove_many([3, 1])
assert b.ids() == [2]
assert b.undo() and b.ids() == [1, 2, 3]
assert attempt(b.remove_many, [1, 9]) == ("err", KeyError) and b.ids() == [1, 2, 3]
assert attempt(b.remove_many, [2, 2]) == ("err", ValueError) and b.ids() == [1, 2, 3]
b.remove_many([])
assert b.undo() and b.ids() == [1, 2]                 # the empty batch left no history entry

# the other reading of a batch: every rectangle covering a cell, one operation
b = fresh()
assert b.remove_all_at(5, 4) == [2] and b.ids() == [1, 3]
assert b.remove_all_at(2, 1) == [1, 3] and b.ids() == []
assert b.remove_all_at(7, 5) == [] and attempt(b.remove_all_at, 8, 0) == ("err", ValueError)
assert b.undo() and b.ids() == [1, 3]                 # one undo brings back both, and the empty call left no entry
assert b.undo() and b.ids() == [1, 2, 3]
```

```python
import random


class Model:
    """Written from the statement alone: a list of (id, rect) from bottom to top, one full snapshot
    per operation, and cell sets instead of coordinate comparisons."""

    def __init__(self, w, h):
        self.w, self.h = w, h
        self.items, self.counter, self.snaps = [], 0, []

    def add(self, x1, y1, x2, y2):
        if not (0 <= x1 < x2 <= self.w and 0 <= y1 < y2 <= self.h):
            raise ValueError
        self.snaps.append(list(self.items))
        self.counter += 1
        self.items.append((self.counter, (x1, y1, x2, y2)))
        return self.counter

    def remove_ids(self, ids):
        have = [i for i, _ in self.items]
        if len(set(ids)) != len(ids):
            raise ValueError
        if any(i not in have for i in ids):
            raise KeyError
        if ids:
            self.snaps.append(list(self.items))
            self.items = [(i, r) for i, r in self.items if i not in ids]

    def remove_at(self, x, y):
        if not (0 <= x < self.w and 0 <= y < self.h):
            raise ValueError
        for i, (x1, y1, x2, y2) in reversed(self.items):
            if (x, y) in {(cx, cy) for cx in range(x1, x2) for cy in range(y1, y2)}:
                self.remove_ids([i])
                return i
        return None

    def remove_all_at(self, x, y):
        if not (0 <= x < self.w and 0 <= y < self.h):
            raise ValueError
        ids = [i for i, (x1, y1, x2, y2) in self.items
               if (x, y) in {(cx, cy) for cx in range(x1, x2) for cy in range(y1, y2)}]
        self.remove_ids(ids)
        return ids

    def undo(self):
        if not self.snaps:
            return False
        self.items = self.snaps.pop()
        return True


def one_trial(seed, steps=80):
    rng = random.Random(seed)
    w, h = rng.randint(2, 7), rng.randint(2, 6)
    real, model = Board(w, h), Model(w, h)
    seen = dict(undo=0, undo_empty=0, batch=0, batch_err=0, at_hit=0, at_miss=0, all_many=0, deep=0)
    for _ in range(steps):
        op = rng.choice(["add", "add", "add", "remove", "undo", "at", "at", "many", "many", "all"])
        top = model.counter + 2
        if op == "add":
            if rng.random() < 0.8:
                x1, y1 = rng.randint(0, w - 1), rng.randint(0, h - 1)
                args = (x1, y1, rng.randint(x1 + 1, w), rng.randint(y1 + 1, h))
            else:
                x1, y1 = rng.randint(-1, w + 1), rng.randint(-1, h + 1)
                args = (x1, y1, x1 + rng.randint(0, 3), y1 + rng.randint(0, 3))
            r1 = attempt(real.add, *args)
            r2 = attempt(model.add, *args)
        elif op == "remove":
            rid = rng.randint(1, top)
            r1, r2 = attempt(real.remove, rid), attempt(model.remove_ids, [rid])
        elif op == "undo":
            r1, r2 = real.undo(), model.undo()
            seen["undo"] += 1
            seen["undo_empty"] += not r1
        elif op == "at":
            x, y = rng.randint(-1, w), rng.randint(-1, h)
            r1, r2 = attempt(real.remove_at, x, y), attempt(model.remove_at, x, y)
            seen["at_hit"] += r1[0] == "ok" and r1[1] is not None
            seen["at_miss"] += r1[0] == "ok" and r1[1] is None
        elif op == "all":
            x, y = rng.randint(-1, w), rng.randint(-1, h)
            r1, r2 = attempt(real.remove_all_at, x, y), attempt(model.remove_all_at, x, y)
            seen["all_many"] += r1[0] == "ok" and len(r1[1]) > 1
        else:
            have = [i for i, _ in model.items]
            ids = [rng.randint(1, top) for _ in range(rng.randint(0, 4))] if rng.random() < 0.5 \
                else rng.sample(have, min(len(have), rng.randint(0, 4)))
            r1, r2 = attempt(real.remove_many, ids), attempt(model.remove_ids, ids)
            seen["batch"] += len(ids) > 1 and r1[0] == "ok"
            seen["batch_err"] += r1[0] == "err"
        assert r1 == r2 or (r1[0] == "ok" and r2[0] == "ok" and r1[1] == r2[1]), (seed, op, r1, r2)
        assert real.ids() == [i for i, _ in model.items], (seed, op)
        assert all(real.get(i) == r for i, r in model.items)
        seen["deep"] += len(model.snaps) > 5
    while model.undo():
        assert real.undo() and real.ids() == [i for i, _ in model.items]
    assert real.undo() is False and real.ids() == []
    return seen


totals = {}
for seed in range(500):
    for key, val in one_trial(seed).items():
        totals[key] = totals.get(key, 0) + val
print("500 random runs agree with the snapshot model:", totals)
assert totals["undo_empty"] > 100 and totals["batch"] > 300 and totals["batch_err"] > 300
assert totals["at_hit"] > 500 and totals["at_miss"] > 300 and totals["deep"] > 5000
assert totals["all_many"] > 100
```

</details>

</details>
