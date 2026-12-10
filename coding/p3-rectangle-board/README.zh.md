# 带撤销的矩形画板

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★☆☆☆ | 中等 | SWE | data-structure, state-management, undo, spatial-index | 5 个部分 | 电话面 |
<!-- meta:end -->

## 题目

*画板*（board）是由 `width` × `height` 个单位格组成的网格。格子 `(x, y)` 的列号是 `x`，行号是 `y`，满足 `0 <= x < width`、`0 <= y < height`。*矩形*（rectangle）用四个整数 `(x1, y1, x2, y2)` 表示，覆盖满足 `x1 <= x < x2` 且 `y1 <= y < y2` 的所有格子 `(x, y)`，两个方向都是左闭右开。满足 `0 <= x1 < x2 <= width` 且 `0 <= y1 < y2 <= height` 的矩形是*合法*的，也就是说它至少覆盖一个格子，并且完全在画板内。矩形之间可以重叠。本题分五个部分实现这块画板，每个部分都给同一个 `Board` 类添加方法。

画板上的每个矩形都有一个 *id*，它是添加矩形时分配的正整数。画板分配的第一个 id 是 1，之后每次加 1。id 永不复用：矩形删除之后，它的 id 也不会再分配出去。矩形按 *z 序*（z-order）叠放，后添加的矩形压在之前所有矩形的上面。某个格子的*最上层矩形*（topmost）是覆盖这个格子的矩形里 id 最大的那个。

### Part 1 —— 添加

- `Board(width, height)` 创建一块空画板，要求 `width >= 1` 且 `height >= 1`，否则抛出 `ValueError`。
- `add(x1, y1, x2, y2)` 把矩形放在所有矩形的最上面，返回新分配的 id。矩形不合法时抛出 `ValueError`，画板不变。
- `get(rect_id)` 返回这个 id 对应的矩形 `(x1, y1, x2, y2)`；画板上没有这个 id 时返回 `None`。
- `ids()` 按 z 序从下到上返回画板上所有矩形的 id。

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

### Part 2 —— 删除

`remove(rect_id)` 删除这个 id 对应的矩形，其余矩形的相对 z 序不变。画板上没有这个 id 时抛出 `KeyError`，画板不变。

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

### Part 3 —— 撤销

*操作*（operation）是改变了画板的调用，包括成功的 `add`、`remove`，以及后面几个部分里成功的 `remove_at`、`remove_many`。抛出异常的调用和没有改变任何东西的调用都不算操作。`undo` 回退最近一个还没被回退的操作，连续调用就继续往前回退。回退之后，画板和那个操作之前完全一样：矩形、id、z 序都相同。id 计数器不回退。

`undo()` 回退成功时返回 `True`；没有可回退的操作时什么也不做，返回 `False`。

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

### Part 4 —— 删除某个格子处的矩形

`remove_at(x, y)` 删除覆盖格子 `(x, y)` 的最上层矩形，并返回它的 id；没有矩形覆盖这个格子时返回 `None`，画板不变。`(x, y)` 不是画板上的格子时抛出 `ValueError`。成功的 `remove_at` 和 `remove` 一样算一个操作，可以被 `undo` 回退。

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

### Part 5 —— 批量删除

`remove_many(rect_ids)` 把列表里的矩形作为一个操作一起删除。列表里有重复的 id 时抛出 `ValueError`，有不在画板上的 id 时抛出 `KeyError`，这两种情况都不删除任何矩形。空列表什么也不做，也不算操作。一次 `undo` 回退整个 `remove_many`：这些矩形一起恢复，各自保持原来的 id 和 z 序。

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

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认三件事。第一，id 是否永不复用；如果是，一个 id 在程序运行期间始终只指代一个矩形。第二，撤销操作会不会影响 id 计数器。这两点题面都已经规定，下面的设计也只依赖这两点。第三，“批量删除”的参数是什么：是这里的一组 id，还是覆盖某个格子的所有矩形。Part 5 两种都会处理。

### 设计

不管叫什么名字，每个操作对画板做的事都一样：拿走一些矩形，再放上另一些矩形。我们把这一拿一放称为一次*变更*（change），它由两个元组组成：`added` 和 `removed`，元素都是 `(id, 矩形)` 对。于是：

- 应用一次变更，就是删掉 `removed` 里的 id，再插入 `added` 里的各对；
- 变更的*逆*（inverse）就是把两个元组互换，应用逆变更正好撤销原变更；
- 历史是一个存放变更的栈，`undo` 弹出栈顶的变更并应用它的逆。

画板只在私有函数 `_apply(change)` 里被修改；公开操作一律经过 `_commit(change)`，它应用变更并把变更记下来。这样，后面每个部分要做的只是用新的方式构造变更：`add` 构造 `added=((id, rect),)`，`remove` 构造 `removed=((id, rect),)`，`remove_at` 先找到 id 再交给 `remove`，批量删除则是一次 `removed` 里有多对的变更。所以 `undo` 不需要任何额外代码，就能把批量删除作为一步回退。

z 序不需要单独的数据结构。id 随时间递增，所以 z 序就是 id 的顺序。因此，把删掉的对重新插回去时，不管字典把它放在什么位置，它的 z 位置都会自动恢复；`ids()` 把 id 排序就得到 z 序。

### Part 1

`add` 先校验矩形，取下一个 id，再提交一次变更。画板用字典保存从 id 到矩形的映射，所以 `add` 和 `get` 是 $`O(1)`$；画板上有 $`n`$ 个矩形时，`ids` 是 $`O(n \log n)`$。

```python
from typing import NamedTuple


# every operation takes some rectangles off the board and puts some others on: a Change
# its inverse swaps the two tuples, so undo is "apply the inverse of the last change"
class Change(NamedTuple):
    added: tuple  # ((id, rect), ...) inserted by this change
    removed: tuple  # ((id, rect), ...) deleted by this change

    def inverse(self) -> "Change":
        return Change(added=self.removed, removed=self.added)


class Board:
    def __init__(self, width: int, height: int) -> None:
        """An empty board. Requires width >= 1 and height >= 1; raises ValueError otherwise."""
        if width < 1 or height < 1:
            raise ValueError("board must have at least one cell")
        self.width, self.height = width, height
        self._rects: dict[int, tuple] = {}  # id -> (x1, y1, x2, y2)
        self._next_id = 1
        self._history: list[Change] = []  # unused until Part 3

    def _apply(self, change: Change) -> None:
        # the only place that mutates the board
        for rect_id, _ in change.removed:
            del self._rects[rect_id]
        for rect_id, rect in change.added:
            self._rects[rect_id] = rect

    def _commit(self, change: Change) -> None:
        self._apply(change)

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
```

### Part 2

`remove` 在改动任何东西之前先查找矩形，所以抛出 `KeyError` 时画板不变。复杂度 $`O(1)`$。

```python
def remove(self, rect_id: int) -> None:
    """Removes the rectangle with this id. Raises KeyError if the board holds none;
    the board is unchanged then. The remaining rectangles keep their relative z-order."""
    if rect_id not in self._rects:
        raise KeyError(rect_id)
    self._commit(Change(added=(), removed=((rect_id, self._rects[rect_id]),)))


Board.remove = remove
```

### Part 3

只有 `_commit` 需要知道历史：现在它在应用变更之后，把变更压入历史栈。`undo` 用 `_apply` 而不是 `_commit` 应用栈顶变更的逆，所以回退本身不会被记录。题目没有 redo，所以别处都不需要入栈。`undo` 的耗时与变更的大小成正比。

```python
def _commit(self, change: Change) -> None:
    self._apply(change)
    # warning: callers validate first, so a change is only recorded once it has happened
    self._history.append(change)


def undo(self) -> bool:
    """Reverts the most recent operation not yet reverted and returns True,
    or returns False and does nothing if there is no such operation."""
    if not self._history:
        return False
    self._apply(self._history.pop().inverse())  # warning: _apply, not _commit: an undo is not an operation
    return True


Board._commit = _commit
Board.undo = undo
```

历史里每个操作只存一个小元组，不复制整块画板，所以内存只随操作数增长，而不是随“画板大小 × 操作数”增长。

### Part 4

扫描所有矩形，在覆盖这个格子的矩形里取最大的 id，再交给 `remove`。每次调用 $`O(n)`$。`ValueError` 的检查放在最前面，所以画板外的格子会报错，而不是被当成“没有矩形覆盖”。

```python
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


Board.remove_at = remove_at
```

矩形很多时，扫描会成为瓶颈，可以用*均匀网格索引*（uniform grid index）解决：选一个桶边长 $`s`$，每个桶是一个 $`s \times s`$ 的格子块，为每个桶保存与它相交的矩形 id 集合。`remove_at` 只读一个桶，在真正覆盖该格子的矩形里取最大 id，代价是这个桶里的矩形数，而不是 $`n`$。`add` 和 `remove` 要在矩形碰到的每个桶里插入或删除，对 $`w \times h`$ 的矩形是 $`O((w/s + 1)(h/s + 1))`$。所有修改本来就都经过 `_apply`，所以索引只需要在这一个函数里维护，`undo` 和 `remove_many` 都不用改。

### Part 5

先校验整个列表，再提交一次变更，它的 `removed` 包含所有的对。校验结束前不修改任何东西，所以调用是原子的；变更只记录一次，所以 `undo` 把它作为一步回退。$`k`$ 个 id 的代价是 $`O(k)`$。

```python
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


Board.remove_many = remove_many
```

“批量删除”的另一种理解是：删除覆盖某个格子的所有矩形，而不是删除一组 id。这还是同一种变更，只是找 id 的方式不同：自下而上收集覆盖这个格子的 id，交给 `remove_many`。这样整个删除是一次操作，一次 `undo` 就能回退。

```python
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


Board.remove_all_at = remove_all_at
```

### 追问

- 加 `redo`：再用一个栈，`undo` 时把变更压进去，任何新操作都清空它；`Change` 已经带有所需的全部信息。
- 用 `deque(maxlen=N)` 把历史限制在最近 $`N`$ 个操作。
- 允许矩形移动或调整 z 序：这时 z 序不能再用 id 表示，要给每个矩形单独存一个 z 键；一次移动就是先删除再重新添加这一对的一次变更。
- 用 `begin()` / `end()` 把多次调用合成一个撤销步骤：缓存这些变更，在 `end` 时合并成一个。
- 用同一个网格索引实现只查询、不删除的 `topmost(x, y)`。

<details>
<summary>检查（可运行）</summary>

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
