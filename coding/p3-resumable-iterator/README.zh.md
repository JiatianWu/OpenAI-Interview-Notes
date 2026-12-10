# 可恢复迭代器（一维、二维到任意深度）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★☆☆☆ | 中等 | SWE | iterator, oop-design, state | 6 个部分 |
<!-- meta:end -->

## 题目

*可恢复迭代器*（resumable iterator）和普通的 Python 迭代器一样逐个产出元素，但它还能用 `get_state()` 导出当前位置，之后再用 `set_state(state)` 从这个位置接着产出，效果和从没停下过完全一样。本题分六个部分。

*状态*（state）是 `get_state()` 返回的值。调用方把状态当作不透明的（opaque）值：可以保存它、复制它、让它经过 `json.dumps` / `json.loads` 往返，再把它交回 `set_state`，除此之外不对它做任何事。下面的每个迭代器都满足：

- `get_state()` 不会移动迭代器。
- 状态保存之后，即使保存它的迭代器继续前进了，或者已经*耗尽*（exhausted，没有剩余元素），这个状态也仍然有效；把它交给同一份数据上新建的迭代器，它同样有效。
- `set_state` 可以让迭代器后退，也可以让它前进，已经抛出过 `StopIteration` 之后也可以调用。调用之后，下一次 `__next__` 产出这个状态对应的元素；如果状态对应的是耗尽位置，就抛出 `StopIteration`。

状态的形式由各个迭代器自己规定，都是由非负 `int` 组成的 `tuple`。列表迭代器（Part 3、5、6）遍历嵌套 $d$ 层的数据，普通列表的 $d = 1$。连续取 $d$ 次下标得到的 $\text{items}[i_1][i_2] \cdots [i_d]$ 是一个元素。元素按*下标元组*（index tuple）$`(i_1, \ldots, i_d)`$ 的字典序产出，对矩阵来说就是逐行产出。列表迭代器的状态就是这种下标元组：

- `get_state()` 返回由 $d$ 个 `int` 组成的 `tuple`，也就是下一次 `__next__` 要产出的元素的下标元组。没有剩余元素时，则返回 $(\text{len}(\text{items}), 0, \ldots, 0)$。
- 对给定的数据，满足下面任一条件的元组是*规范*（canonical）的：它就是上面的耗尽元组；或者在每一层 $k$ 都有 $0 \le i_k < \text{len}(L_k)$，其中 $L_k$ 是依次用 $i_1, \ldots, i_{k-1}$ 取下标得到的列表（$`L_1`$ 就是 `items`）。规范元组正好就是 `get_state()` 可能返回的那些元组。第二个条件排除了两种情况：指向空列表的内部，以及指向非空列表的末尾。这两种情况下，位置其实都已经移到了下一个元素上。例如，各行是 `[[5, 7], [2]]` 时，产出 7 之后的位置是 `(1, 0)`，所以 `(0, 2)` 不是规范的；各行是 `[[], [4]]` 时，第 0 行是空的，所以 `(0, 0)` 不是规范的。

`set_state(state)` 按下面的顺序检查：

1. 出现下面任一情况时抛出 `TypeError`：`state` 既不是元组也不是列表；`state` 的长度不等于这个迭代器自己的状态长度（列表迭代器是 $d$，文件迭代器是 1）；`state` 里有元素不是 `int`（`bool` 不算 `int`）。
2. 类型检查通过后，如果 `state` 对这个迭代器自己的数据不是规范的，抛出 `ValueError`。

状态被拒绝时，迭代器留在原来的位置。`set_state` 像接受元组一样接受列表，因为状态经过 `json.dumps` / `json.loads` 往返之后会变成列表。

`set_state` 只拿状态和接收它的迭代器自己的数据比对，所以一个实例上保存的状态可以交给另一个实例。两份数据*形状*（shape）相同，是指每一层上对应的每个列表长度都相同，元素可以不同。形状相同时，接下来的迭代和在原实例上继续迭代完全一样。形状不同时，只有状态在新数据上是规范的，`set_state` 才接受它，之后从它在新数据里指向的元素继续。构造迭代器之后再修改它遍历的列表，不在这份约定的范围内。

### Part 1 —— 抽象接口

定义抽象基类 `ResumableIterator`，下面的每个迭代器都继承它。它把 `__iter__`、`__next__`、`get_state` 和 `set_state` 声明为抽象方法，这些方法遵守上面的约定：

- `__next__()` 返回下一个元素；没有剩余元素时抛出 `StopIteration`。
- `get_state()` 返回描述当前位置的元组，这个元组可以复制，也可以做 JSON 序列化。
- `set_state(state)` 移到 `state` 描述的位置，在上面规定的情况下抛出 `TypeError` 或 `ValueError`。

```py
class ResumableIterator(ABC):
    @abstractmethod
    def __iter__(self) -> "ResumableIterator": ...

    @abstractmethod
    def __next__(self):
        """Returns the next item. Raises StopIteration once none remain."""

    @abstractmethod
    def get_state(self) -> tuple:
        """Returns a copyable, JSON-serializable tuple describing the current position."""

    @abstractmethod
    def set_state(self, state) -> None:
        """Moves to the position state describes. Raises TypeError or ValueError as specified above."""
```

### Part 2 —— 先写测试

在写任何迭代器之前，先写测试辅助函数 `check_resumable`，它要对所有 `ResumableIterator` 都适用。`make_iterator()` 每次调用都返回一个新的迭代器，遍历的都是同一份数据；`expected` 是列表，列出这份数据产出的全部元素。`make_iterator()` 构造的迭代器违反上面的约定时，`check_resumable` 抛出异常。它从不查看状态的内部：不比较状态，不对状态取下标，也不修改状态，只把保存下来的状态交回给 `set_state`。它必须做到：

1. 在第一个元素之前保存一次状态，之后每产出一个元素保存一次，最后一个元素之后也要保存；
2. 等保存状态的迭代器跑到耗尽之后，把每个保存的状态恢复到一个新的迭代器上，检查迭代器接着产出的元素恰好是 `expected[k:]`（保存这个状态时已经消耗了 `k` 个元素），然后抛出 `StopIteration`，并且之后每次调用都抛出 `StopIteration`；
3. 把每个保存的状态恢复到保存它的那个迭代器上，这时那个迭代器已经耗尽；
4. 随机调用一串 `next`、`get_state` 和 `set_state`，用一个只知道 `expected` 中当前位置的模型核对每个元素；途中保存的状态之后也会拿来恢复，所以刚恢复完就保存的状态也能测到。

```py
def check_resumable(make_iterator: Callable[[], ResumableIterator], expected: list) -> None:
    """Raises if the iterators make_iterator() builds break the contract on the data that yields expected."""
```

例子：

```text
expected = [4, 7, 9]
保存的状态：s0（4 之前）、s1（4 之后）、s2（7 之后）、s3（9 之后）

新迭代器，set_state(s1)：next -> 7, next -> 9, next -> StopIteration
新迭代器，set_state(s3)：next -> StopIteration
```

如果迭代器记住了自己已经耗尽，而 `set_state` 又不清除这个记录，它能通过第 2 步，但通不过第 3 步。

### Part 3 —— 一维列表

`items` 是任意长度的普通 Python 列表，可以为空。实现 `ResumableListIterator(items)`，它按顺序产出 `items[0], items[1], ...`。

```py
class ResumableListIterator(ResumableIterator):
    def __init__(self, items: list) -> None:
        """items may be empty."""
```

例子：

```text
items = [68, 71, 74, 70, 73, 69]

next -> 68
next -> 71
next -> 74
state = get_state()      # (3,)
next -> 70
set_state(state)
next -> 70                # 再次产出
next -> 73
next -> 69
next -> StopIteration
```

### Part 4 —— 文件的行

实现 `ResumableFileIterator(path)`。`path` 指向一个 UTF-8 文本文件，迭代器每次调用产出文件的一行。每行是一个 `str`，保留行尾的 `"\n"`；如果文件不以换行结尾，最后一行就没有 `"\n"`。只有 `"\n"` 算行分隔符。状态是 `(offset,)`，`offset` 是从文件开头到下一行开头的字节数；没有剩余的行之后，状态是 `(size,)`，`size` 是文件的字节数。满足下面任一条件时状态是规范的：`offset` 等于 `0` 或 `size`；或者 `offset` 在两者之间，并且它前面的那个字节是 `"\n"`。迭代器在两次调用之间一直打开着文件，并提供 `close()` 方法。构造迭代器之后再修改文件，不在这份约定的范围内。

```py
class ResumableFileIterator(ResumableIterator):
    def __init__(self, path: str) -> None:
        """path names a UTF-8 text file."""

    def close(self) -> None: ...
```

例如，一个文件共 14 个字节，依次是 `ab`、一个换行、一个换行、`héllo`（`é` 占两个字节）、一个换行和 `end`：

```text
next -> "ab\n"
next -> "\n"
state = get_state()      # (4,)
next -> "héllo\n"
set_state(state)
next -> "héllo\n"        # 再次产出
next -> "end"
get_state()               # (14,)：已耗尽
set_state((5,))           # ValueError：第 4 个字节是 "h"，不是换行
```

### Part 5 —— 二维列表（矩阵）

`items` 是列表的列表，里面的每个列表叫作*行*（row）。任何一行都可以为空，包括第一行、最后一行，也可以所有行都为空。实现 `Resumable2DIterator(items)`，它先产出 `items[0]` 的元素，然后是 `items[1]` 的元素，以此类推，空行全部跳过。

```py
class Resumable2DIterator(ResumableIterator):
    def __init__(self, items: list) -> None:
        """items is a list of lists; a row may be empty."""
```

例子：

```text
items = [[7, 2], [], [9], [], [3, 5, 1]]

next -> 7
next -> 2
state = get_state()      # (2, 0)：已经越过空的第 1 行，指向第 2 行的 9
next -> 9
set_state(state)
next -> 9                 # 再次产出
next -> 3
next -> 5
next -> 1
next -> StopIteration
get_state()               # (5, 0)：已耗尽
```

`Resumable2DIterator([[], []])` 什么也不产出；它的 `get_state()` 从一开始就是 `(2, 0)`。

### Part 6 —— 任意深度的嵌套列表

`items` 嵌套了 `depth` 层（$`\text{depth} = d \ge 1`$）。连续取 `depth` 次下标得到的东西就是一个元素，即使它本身也是列表。任何一层的列表都可以为空。实现 `ResumableNestedIterator(items, depth)`。`depth=1` 时，它的行为和 Part 3 的迭代器完全相同；`depth=2` 时，和 Part 5 的迭代器完全相同。

```py
class ResumableNestedIterator(ResumableIterator):
    def __init__(self, items: list, depth: int) -> None:
        """items is nested depth levels deep, depth >= 1; a list at any level may be empty."""
```

`depth=3` 的例子：

```text
items = [
    [[5, 3], []],
    [],
    [[], [9, 1]],
    [[6]],
]

next -> 5
next -> 3
state = get_state()      # (2, 1, 0)：跳过了 items[0][1]、items[1] 和 items[2][0]，它们都是空的
next -> 9
set_state(state)
next -> 9                 # 再次产出
next -> 1
next -> 6
next -> StopIteration
```

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认几件事：状态是否必须经得起 JSON 往返，`set_state` 是否必须拒绝 `get_state` 永远不会返回的状态（这两点这里都假定为是）；对文件迭代器，返回的行是文本还是字节，什么算一行的结束（这里假定是 UTF-8 文本，只认 `"\n"`）。

### Part 1

基类不含任何逻辑，只承载约定；所有迭代器共用同一个类型检查函数。

```python
from abc import ABC, abstractmethod


class ResumableIterator(ABC):
    @abstractmethod
    def __iter__(self) -> "ResumableIterator":
        return self

    @abstractmethod
    def __next__(self):
        """Returns the next item. Raises StopIteration once none remain."""

    @abstractmethod
    def get_state(self) -> tuple:
        """Returns a copyable, JSON-serializable tuple describing the current position."""

    @abstractmethod
    def set_state(self, state) -> None:
        """Moves to the position state describes. Raises TypeError or ValueError as specified above."""


def _check_int_tuple(state, length: int) -> tuple:
    # warning: bool is a subclass of int, so isinstance(True, int) is True
    if (not isinstance(state, (tuple, list)) or len(state) != length
            or not all(isinstance(v, int) and not isinstance(v, bool) for v in state)):
        raise TypeError(f"expected a {length}-tuple of ints, got {state!r}")
    return tuple(state)  # warning: a state that went through JSON arrives as a list
```

### Part 2

约定承诺的行为，不需要知道状态是什么就能检验：消耗 $k$ 个元素之后保存的状态，必须让同一份数据上的任何迭代器回到位置 $k$，所以剩下的元素就是 `expected[k:]`。因此，这个辅助函数用的模型只是一个位置。它先在每个位置各保存一次状态，等保存状态的迭代器跑到末尾之后，才恢复这些状态。这样能查出三种错误：状态引用了迭代器内部的可变数据，`get_state` 移动了迭代器，以及耗尽位置上的差一错误。在已经耗尽的那个迭代器上恢复，能查出没有清掉的“已结束”标志。随机游走又补上了三种情况：跳到更靠后的位置，同一个状态恢复两次，以及恢复之后再保存的状态。

```python
import random
from typing import Callable

MISSING = object()  # what next(it, MISSING) returns once the iterator is exhausted


def check_resumable(make_iterator: Callable[[], ResumableIterator], expected: list) -> None:
    """Raises if the iterators make_iterator() builds break the contract on the data that yields expected."""
    # we model any resumable iterator by a position k in expected
    # a state saved at position k must bring any iterator back to k, so the rest is expected[k:]
    # we never look inside a state, we only hand it back to set_state

    def check_rest(it, k: int) -> None:
        assert list(it) == expected[k:]
        assert next(it, MISSING) is MISSING  # warning: an exhausted iterator keeps raising StopIteration

    # first we save a state at every position: before the first item, after each item
    it = make_iterator()
    states = [it.get_state()]  # states[k] was saved at position k
    for item in expected:
        assert next(it) == item  # warning: this also catches a get_state that moves the iterator
        states.append(it.get_state())
    assert next(it, MISSING) is MISSING

    # then every state is restored on a fresh iterator, long after the saving one moved on
    for k, state in enumerate(states):
        fresh = make_iterator()
        fresh.set_state(state)
        check_rest(fresh, k)

    # then on the saving iterator itself, which is exhausted
    for k, state in enumerate(states):
        it.set_state(state)
        check_rest(it, k)

    # last a random walk of next, save and restore, checked against the position alone
    rng = random.Random(0)
    saved = list(enumerate(states))  # (position, state)
    it, pos = make_iterator(), 0
    for _ in range(20 * len(saved)):
        move = rng.randrange(3)
        if move == 0:
            if pos < len(expected):
                assert next(it) == expected[pos]
                pos += 1
            else:
                assert next(it, MISSING) is MISSING
        elif move == 1:
            saved.append((pos, it.get_state()))
        else:
            pos, state = rng.choice(saved)
            it.set_state(state)
    check_rest(it, pos)
```

### Part 3

只用一个下标，每次调用加一；下标等于 `len(items)` 就是耗尽状态。

```python
class ResumableListIterator(ResumableIterator):
    def __init__(self, items: list) -> None:
        """items may be empty."""
        self.items = items
        self._pos = 0  # index of the next element to produce

    def __iter__(self) -> "ResumableListIterator":
        return self

    def __next__(self):
        if self._pos == len(self.items):  # the exhausted state; set_state never goes past it
            raise StopIteration
        item = self.items[self._pos]
        self._pos += 1
        return item

    def get_state(self) -> tuple:
        return (self._pos,)

    def set_state(self, state) -> None:
        (pos,) = _check_int_tuple(state, 1)
        if not 0 <= pos <= len(self.items):  # warning: '<=', pos == len(items) is exhausted
            raise ValueError(f"{state!r} is not a canonical position")
        self._pos = pos
```

### Part 4

文件迭代器的位置本来就是一个数，也就是下一行的字节偏移：`readline` 推进它，`tell` 读出它。所以 `get_state` 只需要一次调用，耗尽状态 `(size,)` 也不需要特殊处理。状态里不放文件句柄。`set_state` 只接受行首的偏移，判断方法是读一下偏移前面的那一个字节，所以不管文件多大，代价都是 $O(1)$；`__next__` 的代价是 $`O(L)`$，$`L`$ 是这一行的长度。

```python
import os


class ResumableFileIterator(ResumableIterator):
    def __init__(self, path: str) -> None:
        """path names a UTF-8 text file."""
        # we read in binary mode, so that tell() and seek() count bytes
        # warning: in text mode tell() returns an opaque cookie, and after next(f) it raises OSError
        self._file = open(path, "rb")
        self._size = os.fstat(self._file.fileno()).st_size

    def close(self) -> None:
        self._file.close()

    def __iter__(self) -> "ResumableFileIterator":
        return self

    def __next__(self) -> str:
        line = self._file.readline()  # b"" only at the end of the file
        if not line:
            raise StopIteration
        return line.decode("utf-8")  # a multi-byte character never spans two lines, "\n" is one byte

    def get_state(self) -> tuple:
        return (self._file.tell(),)  # at the end of the file this is (size,), the exhausted state

    def set_state(self, state) -> None:
        (offset,) = _check_int_tuple(state, 1)
        if 0 < offset < self._size:  # a line starts right after a newline byte
            here = self._file.tell()
            self._file.seek(offset - 1)
            at_line_start = self._file.read(1) == b"\n"
            self._file.seek(here)  # warning: a rejected state must leave the position untouched
        else:
            at_line_start = offset in (0, self._size)
        if not at_line_start:
            raise ValueError(f"{state!r} is not a canonical position")
        self._file.seek(offset)
```

### Part 5

用两个下标 `_outer` 和 `_inner`。构造时和每次 `__next__` 之后都运行 `_skip_empty`，所以这对下标始终是规范的，`get_state` 直接把它读出来就行。如果改成等到 `__next__` 开头才跳过空行，Part 5 的例子里产出 2 之后，状态会停在 `(0, 2)`，而 `set_state` 必须拒绝这个状态。

```python
class Resumable2DIterator(ResumableIterator):
    def __init__(self, items: list) -> None:
        """items is a list of lists; a row may be empty."""
        # we keep (_outer, _inner) canonical at all times, so get_state just reads it off
        self.items = items
        self._outer = 0
        self._inner = 0
        self._skip_empty()

    def _skip_empty(self) -> None:
        while self._outer < len(self.items) and self._inner >= len(self.items[self._outer]):
            self._outer += 1
            self._inner = 0

    def __iter__(self) -> "Resumable2DIterator":
        return self

    def __next__(self):
        if self._outer >= len(self.items):
            raise StopIteration
        item = self.items[self._outer][self._inner]
        self._inner += 1
        self._skip_empty()  # warning: right away, not before producing the next item
        return item

    def get_state(self) -> tuple:
        return (self._outer, self._inner)

    def set_state(self, state) -> None:
        outer, inner = _check_int_tuple(state, 2)
        exhausted = (outer, inner) == (len(self.items), 0)
        inside = 0 <= outer < len(self.items) and 0 <= inner < len(self.items[outer])
        if not (exhausted or inside):  # warning: strict '<', inner == len(row) is not canonical
            raise ValueError(f"{state!r} is not a canonical position")
        self._outer, self._inner = outer, inner
```

### Part 6

把 Part 5 的做法推广，就得到一个由 `(container, index)` 帧（frame）组成的栈，每层一帧；栈为空表示已耗尽。`_advance` 靠*数层数*（`len(self._stack) < self.depth`）决定要不要继续往下一层走，而不是用 `isinstance(x, list)` 判断。`depth=1` 时，`[[], [], []]` 里有三个元素，它们碰巧都是空列表；`isinstance` 判断会把这三个元素都当成空分支跳过。

```python
class ResumableNestedIterator(ResumableIterator):
    def __init__(self, items: list, depth: int) -> None:
        """items is nested depth levels deep, depth >= 1; a list at any level may be empty."""
        # we keep a stack of (container, idx) frames, one per level; an empty stack means exhausted
        self.items = items
        self.depth = depth
        self._stack = [(items, 0)]
        self._advance()

    def _advance(self) -> None:
        while self._stack:
            container, idx = self._stack[-1]
            if idx >= len(container):
                # first this list is done, so we pop it and move its parent on by one
                self._stack.pop()
                if self._stack:
                    parent, parent_idx = self._stack[-1]
                    self._stack[-1] = (parent, parent_idx + 1)
                continue
            # warning: we descend by counting levels, not by isinstance(x, list): at depth=1 an empty list is an item
            if len(self._stack) < self.depth:
                self._stack.append((container[idx], 0))
            else:
                return  # top of stack points at the next item

    def __iter__(self) -> "ResumableNestedIterator":
        return self

    def __next__(self):
        if not self._stack:
            raise StopIteration
        container, idx = self._stack[-1]
        item = container[idx]
        self._stack[-1] = (container, idx + 1)
        self._advance()
        return item

    def _exhausted_state(self) -> tuple:
        return (len(self.items),) + (0,) * (self.depth - 1)

    def get_state(self) -> tuple:
        if not self._stack:  # warning: the empty stack alone would give (), not a d-tuple
            return self._exhausted_state()
        return tuple(idx for _, idx in self._stack)

    def set_state(self, state) -> None:
        indices = _check_int_tuple(state, self.depth)
        if indices == self._exhausted_state():
            self._stack = []
            return
        # we build the new stack aside, so a rejected state leaves the iterator where it was
        stack, container = [], self.items
        for idx in indices:
            if not 0 <= idx < len(container):  # warning: the same strict '<' at every level
                raise ValueError(f"{state!r} is not a canonical position")
            stack.append((container, idx))
            container = container[idx]
        self._stack = stack
```

设共有 $N$ 个元素，各层列表的总数是 $`M`$。`_advance` 对每个列表只压栈、出栈各一次，所以完整遍历一遍的总工作量是 $O(N + M)$；不过，单次 `__next__` 如果要跳过一长串空列表，仍可能花 $O(M)$。`get_state` 和 `set_state` 的代价是 $O(\text{depth})$；不管元素有多少，迭代器额外保存的状态都只有 $O(\text{depth})$。先展平成一个列表再复用 Part 3 更简单，但要多占 $O(N)$ 内存，而且它的状态是展平后的单个位置，不是约定要求的下标元组。

### 追问

- 要把序列化也测到，可以给 `check_resumable` 加一个 `transport` 函数，每个保存的状态在恢复之前都先经过它（`lambda s: json.loads(json.dumps(s))`）；这样，只有保持 `tuple` 类型才能用的状态就会测试失败。
- 要拒绝在形状不同的数据上保存的状态，可以在构造时计算形状的指纹（例如对所有列表的长度求哈希），把它放进状态，在 `set_state` 里比对。
- 生成器对象不能复制，也不能 pickle（`TypeError: cannot pickle 'generator' object`）。所以普通生成器写的遍历要恢复，只能重新运行一遍，丢掉之前已经产出的所有元素。
- 这几个类只用到 `len()` 和下标访问，所以不用修改就能处理元组和 NumPy 数组：产出的元素是 NumPy 标量，状态仍然是普通的 `int`。

<details>
<summary>验证代码（可运行）</summary>

```python
import copy
import io
import json
import os
import random
import tempfile

import numpy as np


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


# --- the examples in the statement ---
it = ResumableListIterator([68, 71, 74, 70, 73, 69])
assert [next(it), next(it), next(it)] == [68, 71, 74]
s = it.get_state()
assert s == (3,) and next(it) == 70
it.set_state(s)
assert list(it) == [70, 73, 69] and it.get_state() == (6,)

it2 = Resumable2DIterator([[7, 2], [], [9], [], [3, 5, 1]])
assert [next(it2), next(it2)] == [7, 2]
s2 = it2.get_state()
assert s2 == (2, 0) and next(it2) == 9
it2.set_state(s2)
assert list(it2) == [9, 3, 5, 1] and it2.get_state() == (5, 0)
empty_rows = Resumable2DIterator([[], []])
assert empty_rows.get_state() == (2, 0) and list(empty_rows) == []
rows = Resumable2DIterator([[5, 7], [2]])
assert [next(rows), next(rows)] == [5, 7] and rows.get_state() == (1, 0)
expect(ValueError, rows.set_state, (0, 2))
expect(TypeError, rows.set_state, (0, True))
expect(ValueError, Resumable2DIterator([[], [4]]).set_state, (0, 0))

data3 = [[[5, 3], []], [], [[], [9, 1]], [[6]]]
it3 = ResumableNestedIterator(data3, depth=3)
assert [next(it3), next(it3)] == [5, 3]
s3 = it3.get_state()
assert s3 == (2, 1, 0) and next(it3) == 9
it3.set_state(json.loads(json.dumps(s3)))          # a list after the JSON round trip
assert list(it3) == [9, 1, 6] and it3.get_state() == (4, 0, 0)
it3.set_state((4, 0, 0))
expect(StopIteration, next, it3)
# depth counts levels; what an item is does not matter
assert list(ResumableNestedIterator([[], [8], []], depth=1)) == [[], [8], []]


# --- independent oracle, written from the statement: enumerate every index tuple ---
class NaiveIterator:
    def __init__(self, items, d):
        self.items, self.d, self.pos = items, d, 0
        self.paths, self.empty_lists = [], []

        def walk(x, prefix):
            if len(prefix) == d:
                self.paths.append(prefix)
                return
            if len(x) == 0:
                self.empty_lists.append(prefix)
            for i in range(len(x)):
                walk(x[i], prefix + (i,))

        walk(items, ())
        self.end = (len(items),) + (0,) * (d - 1)

    def state(self):
        return self.paths[self.pos] if self.pos < len(self.paths) else self.end

    def next(self):
        if self.pos == len(self.paths):
            raise StopIteration
        x = self.items
        for i in self.paths[self.pos]:
            x = x[i]
        self.pos += 1
        return x

    def seek(self, s):
        if not isinstance(s, (tuple, list)) or len(s) != self.d or any(type(v) is not int for v in s):
            raise TypeError
        if tuple(s) == self.end:
            self.pos = len(self.paths)
        elif tuple(s) in self.paths:
            self.pos = self.paths.index(tuple(s))
        else:
            raise ValueError

    def rest(self):
        return [self.next() for _ in range(len(self.paths) - self.pos)]

    def skipped_empty(self):
        """Whether an empty list lies between the last produced item and the next one."""
        lo = self.paths[self.pos - 1] if self.pos else ()
        return any(lo < e < self.state() for e in self.empty_lists)   # tuples compare in walk order


def gen(rng, d, max_len=3):
    if d == 1:
        return [rng.randint(0, 9) for _ in range(rng.randint(0, max_len))]
    return [[] if rng.random() < 0.35 else gen(rng, d - 1) for _ in range(rng.randint(0, max_len))]


def relabel(x, d):
    return [v + 100 for v in x] if d == 1 else [relabel(sub, d - 1) for sub in x]


def random_state(rng, naive):
    """Mostly near misses: a real position nudged by one, or small ints with the odd bool or float."""
    if rng.random() < 0.3 and naive.paths:
        s = list(rng.choice(naive.paths))
        s[rng.randrange(naive.d)] += rng.choice([-1, 1])
    else:
        s = [rng.choice([-1, True, False, 1.0]) if rng.random() < 0.1 else rng.randint(0, 3)
             for _ in range(naive.d + rng.choice([0, 0, 0, 0, -1, 1]))]
    return tuple(s) if rng.random() < 0.5 else s


def outcome(fn, *args):
    try:
        return ("ok", fn(*args))
    except (StopIteration, TypeError, ValueError) as e:
        return (type(e).__name__,)


def makers(d):
    out = [lambda data: ResumableNestedIterator(data, d)]
    if d == 1:
        out.append(ResumableListIterator)
    if d == 2:
        out.append(Resumable2DIterator)
    return out


rng = random.Random(0)
cov = dict(skip_saves=0, end_saves=0, TypeError=0, ValueError=0, ok=0, other_shape_ok=0, other_shape_bad=0)
for d in (1, 2, 3, 4):
    for _ in range(500):
        data = gen(rng, d)
        for make in makers(d):
            it, naive, pool = make(data), NaiveIterator(data, d), []
            check_resumable(lambda: make(data), NaiveIterator(data, d).rest())
            for _ in range(25):
                r = rng.random()
                if r < 0.45:
                    assert outcome(next, it) == outcome(naive.next), data
                elif r < 0.6:
                    s = it.get_state()
                    assert type(s) is tuple and s == naive.state(), (data, s, naive.state())
                    pool.append(s)
                    cov["skip_saves"] += naive.skipped_empty()
                    cov["end_saves"] += s == naive.end
                elif r < 0.75 and pool:
                    s = json.loads(json.dumps(rng.choice(pool)))
                    it.set_state(s)
                    naive.seek(s)
                else:
                    s = random_state(rng, naive)
                    got = outcome(it.set_state, s)
                    assert got == outcome(naive.seek, s), (data, s, got)
                    cov[got[0]] += 1
                assert it.get_state() == naive.state(), data      # also after a rejected state
            # hand the state to an iterator over other data: same shape, then a random shape
            s = it.get_state()
            for other, same_shape in ((relabel(data, d), True), (gen(rng, d), False)):
                it_o, naive_o = make(other), NaiveIterator(other, d)
                got = outcome(it_o.set_state, s)
                assert got == outcome(naive_o.seek, s), (data, other, s)
                if got[0] == "ok":
                    assert list(it_o) == naive_o.rest()
                if not same_shape:
                    cov["other_shape_ok" if got[0] == "ok" else "other_shape_bad"] += 1
print(cov)
assert min(cov.values()) > 300, cov

# --- the test helper accepts the iterators above and rejects broken ones ---
check_resumable(lambda: ResumableListIterator([]), [])
check_resumable(lambda: ResumableListIterator([4, 7, 9]), [4, 7, 9])


class RemembersDryness(ResumableListIterator):
    """Once exhausted, it stays exhausted: set_state does not clear the flag."""
    dry = False

    def __next__(self):
        if self.dry:
            raise StopIteration
        try:
            return super().__next__()
        except StopIteration:
            self.dry = True
            raise


class SharesItsState(ResumableIterator):
    """get_state hands out its own list, which every later call keeps changing."""

    def __init__(self, items):
        self.items, self._state = items, [0]

    def __iter__(self):
        return self

    def __next__(self):
        if self._state[0] == len(self.items):
            raise StopIteration
        self._state[0] += 1
        return self.items[self._state[0] - 1]

    def get_state(self):
        return self._state

    def set_state(self, state):
        self._state = state


class ClampsEndState(ResumableListIterator):
    """The state after the last item points at the last item again."""

    def get_state(self):
        return (min(self._pos, max(len(self.items) - 1, 0)),)


class OnlyMovesForward(ResumableListIterator):
    def set_state(self, state):
        if state[0] < self._pos:
            raise ValueError("backward")
        super().set_state(state)


class MovesOnSave(ResumableListIterator):
    def get_state(self):
        state = (self._pos,)
        self._pos = min(self._pos + 1, len(self.items))
        return state


for broken, exc in [(RemembersDryness, AssertionError), (SharesItsState, AssertionError),
                    (ClampsEndState, AssertionError), (OnlyMovesForward, ValueError),
                    (MovesOnSave, AssertionError)]:
    expect(exc, check_resumable, lambda: broken([4, 7, 9]), [4, 7, 9])


# --- the file iterator against a split on newline bytes, written from the statement ---
def lines_of(raw):
    parts = raw.split(b"\n")
    lines = [part + b"\n" for part in parts[:-1]] + ([parts[-1]] if parts[-1] else [])
    return [line.decode("utf-8") for line in lines]


opened = []


def open_file(path):
    opened.append(ResumableFileIterator(path))
    return opened[-1]


rng = random.Random(1)
pieces = ["a", "bc", "é", "日本", "\n", "\n", "\r\n", " "]
with tempfile.TemporaryDirectory() as tmp:
    path = os.path.join(tmp, "data.txt")

    def write(text):
        with open(path, "wb") as f:
            f.write(text.encode("utf-8"))

    write("ab\n\nhéllo\nend")                       # the example in the statement, 14 bytes
    it = open_file(path)
    assert [next(it), next(it)] == ["ab\n", "\n"]
    s = it.get_state()
    assert s == (4,) and next(it) == "héllo\n" and it.get_state() == (11,)
    it.set_state(s)
    assert list(it) == ["héllo\n", "end"] and it.get_state() == (14,)
    expect(ValueError, it.set_state, (5,))
    assert it.get_state() == (14,)                    # a rejected state leaves the position alone
    expect(ValueError, it.set_state, (-1,))
    expect(ValueError, it.set_state, (15,))
    expect(TypeError, it.set_state, (True,))
    expect(TypeError, it.set_state, (1, 2))
    expect(TypeError, it.set_state, 3)
    it.set_state(json.loads(json.dumps(s)))
    assert next(it) == "héllo\n"

    for _ in range(300):
        text = "".join(rng.choice(pieces) for _ in range(rng.randint(0, 12)))
        raw = text.encode("utf-8")
        write(text)
        check_resumable(lambda: open_file(path), lines_of(raw))
        # canonical offsets: the start, the end, and every position right after a newline byte
        canonical = {0, len(raw)} | {i + 1 for i, b in enumerate(raw) if b == 10}
        it = open_file(path)
        for offset in range(-1, len(raw) + 2):
            before = it.get_state()
            if offset in canonical:
                it.set_state((offset,))
                assert list(it) == lines_of(raw[offset:]) and it.get_state() == (len(raw),)
            else:
                expect(ValueError, it.set_state, (offset,))
                assert it.get_state() == before
    for it in opened:
        it.close()

# --- warnings and follow-ups ---
buf = io.TextIOWrapper(io.BytesIO(b"alpha\nbeta\n"))
next(buf)
expect(OSError, buf.tell)                       # text mode: telling position disabled by next() call
raw = io.BufferedReader(io.BytesIO(b"alpha\nbeta\n"))
next(raw)
assert raw.tell() == 6

gen_it = (x for row in [[7, 2], [9]] for x in row)
next(gen_it)
try:
    copy.deepcopy(gen_it)
    raise AssertionError
except TypeError as e:
    assert "cannot pickle 'generator' object" in str(e)

cube = ResumableNestedIterator(np.arange(24).reshape(2, 3, 4), depth=3)
assert [int(next(cube)) for _ in range(9)] == list(range(9))
s_np = cube.get_state()
assert s_np == (0, 2, 1) and all(type(v) is int for v in s_np)
cube.set_state(json.loads(json.dumps(s_np)))
assert [int(v) for v in cube] == list(range(9, 24))
assert list(Resumable2DIterator(np.zeros((3, 0)))) == []
assert list(Resumable2DIterator(((4, 1), (), (8,)))) == [4, 1, 8]
print("all checks passed")
```

</details>

</details>
