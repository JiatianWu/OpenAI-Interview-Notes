# 可恢复迭代器（一维、二维到任意深度）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE | iterator, oop-design, state | 6 个部分 |
<!-- meta:end -->

## 题目

*可恢复迭代器*（resumable iterator）像普通 Python 迭代器一样逐个产出元素，同时支持用 `get_state()` 导出当前位置，并在之后用 `set_state(state)` 恢复到该位置继续迭代，效果与从未中断完全一致。本题共分六个部分。

*状态*（state）是 `get_state()` 返回的值。调用方将其视为不透明（opaque）对象：只允许保存、复制、经由 `json.dumps` / `json.loads` 往返传输，以及传回 `set_state`，不得依赖或修改其内部结构。下文所有迭代器均须满足：

- `get_state()` 不会移动迭代器。
- 状态保存后，即使原迭代器继续前进或已*耗尽*（exhausted，即无剩余元素），该状态依然有效；将其交给同一份数据上新建的迭代器同样有效。
- `set_state` 支持向前跳转也支持向后回退，且在已抛出 `StopIteration` 后仍可调用。调用后，下一次 `__next__` 产出该状态对应的元素；若该状态对应耗尽位置，则抛出 `StopIteration`。

每个迭代器都会约定自身的状态格式，统一为非负 `int` 组成的 `tuple`。列表迭代器（Part 3、5、6）遍历嵌套 $d$ 层的数据（普通一维列表为 $d = 1$）：连续取 $d$ 次下标得到的 $\text{items}[i_1][i_2] \cdots [i_d]$ 是一个元素，所有元素按*下标元组*（index tuple）$`(i_1, \ldots, i_d)`$ 的字典序产出（二维矩阵即逐行产出）。其状态定义如下：

- **返回值**：`get_state()` 返回由 $d$ 个 `int` 组成的 `tuple`，即下一次 `__next__` 将产出的元素的下标元组；若已无剩余元素，则返回耗尽元组 $(\text{len}(\text{items}), 0, \ldots, 0)$。
- **规范状态（canonical）**：对给定数据，一个元组满足以下任一条件即为规范状态（恰好对应 `get_state()` 所有可能返回的值）：
  1. 它等于上述耗尽元组；
  2. 在每一层 $k$ 均满足 $0 \le i_k < \text{len}(L_k)$，其中 $L_k$ 是依次按 $i_1, \ldots, i_{k-1}$ 取下标得到的列表（$`L_1`$ 即 `items`）。
- **排除非规范位置**：条件 2 排除了“指向空列表内部”和“指向非空列表末尾”两种情况——在这两种情况下，位置实际上已经前进到下一个有效元素。例如，对于 `[[5, 7], [2]]`，产出 `7` 后的位置是 `(1, 0)`，因此 `(0, 2)` 不是规范状态；对于 `[[], [4]]`，第 0 行为空，因此 `(0, 0)` 不是规范状态。

`set_state(state)` 按以下顺序校验：

1. 出现以下任一情况时抛出 `TypeError`：`state` 既不是 `tuple` 也不是 `list`；`state` 的长度不等于该迭代器的状态长度（列表迭代器为 $d$，文件迭代器为 1）；`state` 中存在非 `int` 元素（`bool` 不算 `int`）。
2. 类型检查通过后，若 `state` 对该迭代器自身的数据不满足规范条件，抛出 `ValueError`。

状态被拒绝时，迭代器保持原位置不变。`set_state` 同样接受 `list`，因为状态经过 `json.dumps` / `json.loads` 往返后会变成 `list`。

由于 `set_state` 仅以接收方迭代器自身的数据为校验基准，一个实例上保存的状态可以交给另一个实例使用：

- **相同形状（shape）**：若两份数据在每一层对应的每个列表长度都相同（元素值可以不同），恢复后迭代行为与在原实例上继续完全一致。
- **不同形状**：仅当该状态在新数据下仍为规范状态时才会被接受，随后从它在新数据中指向的元素继续迭代。
- 构造迭代器后再修改底层列表属于未定义行为，不在本约定范围内。

<details>
<summary>English Original</summary>

A *resumable iterator* produces items one at a time like an ordinary Python iterator, but can also
export its position with `get_state()` and later use `set_state(state)` to continue from that position,
exactly as if it had never stopped. Work through the following six parts.

A *state* is a value returned by `get_state()`. A caller treats it as opaque: it may store it, copy it,
send it through `json.dumps` / `json.loads` and hand it back to `set_state`, nothing else. For every
iterator below:

- `get_state()` does not move the iterator.
- A saved state stays valid after the iterator that saved it has moved on or has become *exhausted* (no
  item remains), and on a fresh iterator over the same data.
- `set_state` may move backward or forward, including after `StopIteration` has been raised. The next
  `__next__` call then produces the item the state stands for, or raises `StopIteration` if the state
  stands for the exhausted position.

Each iterator fixes the form of its states: a `tuple` of non-negative `int`s. The list iterators (Parts 3,
5 and 6) walk data nested $d$ levels deep ($d = 1$ for a plain list): what $d$ indexing steps reach,
$\text{items}[i_1][i_2] \cdots [i_d]$, is an item, and items are produced in lexicographic order of their
*index tuples* $(i_1, \ldots, i_d)$ — for a matrix, row by row. Their states are such tuples:

- `get_state()` returns the index tuple of the item the next `__next__` call will produce, a `tuple` of
  $d$ `int`s. Once no item remains, it returns $(\text{len}(\text{items}), 0, \ldots, 0)$ instead.
- A tuple is *canonical* for given data if it is that exhausted tuple, or if at every level $k$,
  $0 \le i_k < \text{len}(L_k)$, where $L_k$ is the list reached by indexing $i_1, \ldots, i_{k-1}$
  ($L_1$ is `items`). These are exactly the tuples `get_state()` can return. The second condition rules out pointing into an empty list and
  pointing at the end of a non-empty one: in both cases the position has already moved on to the next
  item. For example, with rows `[[5, 7], [2]]` the position after 7 is `(1, 0)`, so `(0, 2)` is not
  canonical; with rows `[[], [4]]`, `(0, 0)` is not canonical because row 0 is empty.

`set_state(state)` checks, in this order: `TypeError` if `state` is not a tuple or a list, its length is
not that of the iterator's own states ($d$ for a list iterator, 1 for the file iterator), or an element
is not an `int` (a `bool` does not count as an `int`); otherwise `ValueError` if `state` is not canonical
for this iterator's own data. A rejected state leaves the iterator where it was. A list is accepted like a
tuple, because a state that goes through `json.dumps` / `json.loads` comes back as a list.

Because `set_state` judges a state only against the receiving iterator's own data, a state saved on one
instance can be given to another. On data of the same *shape* — every corresponding list, at every
level, has the same length; the items may differ — iteration continues exactly as it would have on the
original. On data of another shape, the state is accepted only if it is canonical there, and iteration
then continues from the item it points to in that data. Modifying a list after constructing an iterator
over it is outside this contract.

</details>

### Part 1 —— 抽象接口

定义抽象基类 `ResumableIterator`，下文所有迭代器均继承该类。它将 `__iter__`、`__next__`、`get_state` 和 `set_state` 声明为抽象方法，遵循上述约定：

- `__next__()` 返回下一个元素；无剩余元素时抛出 `StopIteration`。
- `get_state()` 返回描述当前位置的可复制、可 JSON 序列化的元组。
- `set_state(state)` 移动至 `state` 描述的位置；不合法时按上述规则抛出 `TypeError` 或 `ValueError`。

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

<details>
<summary>English Original</summary>

Define `ResumableIterator`, an abstract base class that every iterator below inherits from, declaring
`__iter__`, `__next__`, `get_state`, and `set_state` as abstract methods with the contract above.

</details>

### Part 2 —— 先写测试

在实现任何具体迭代器之前，先编写通用测试辅助函数 `check_resumable`，使其适用于所有 `ResumableIterator`。每次调用 `make_iterator()` 都会返回一个遍历同一份数据的新迭代器，`expected` 是该数据产出的完整元素列表；若迭代器违反上述约定，`check_resumable` 抛出异常。该函数绝不查看状态的内部结构（不比较、不取下标、不修改），只将保存的状态交回给 `set_state`，并必须完成以下四项检查：

1. 在第一个元素之前、每产出一个元素之后以及最后一个元素之后，分别保存一次状态；
2. 待原迭代器耗尽后，将每个保存的状态依次恢复到新迭代器上，验证剩余产出恰好等于 `expected[k:]`（`k` 为保存该状态时已消耗的元素个数），随后抛出 `StopIteration` 且持续抛出；
3. 将每个保存的状态恢复到已耗尽的原迭代器自身上并做同样验证；
4. 随机执行一串 `next`、`get_state` 与 `set_state` 操作，用仅跟踪 `expected` 当前下标的模型校验每次产出；途中保存的状态后续也会被随机恢复，从而覆盖“刚恢复完立即保存”的场景。

```py
def check_resumable(make_iterator: Callable[[], ResumableIterator], expected: list) -> None:
    """Raises if the iterators make_iterator() builds break the contract on the data that yields expected."""
```

示例：

```text
expected = [4, 7, 9]
保存的状态：s0（4 之前）、s1（4 之后）、s2（7 之后）、s3（9 之后）

新迭代器，set_state(s1)：next -> 7, next -> 9, next -> StopIteration
新迭代器，set_state(s3)：next -> StopIteration
```

如果迭代器内部记录了自己“已耗尽”的标志，而在 `set_state` 中未清除该标志，它能通过第 2 步，但会在第 3 步失败。

<details>
<summary>English Original</summary>

Before any iterator exists, write `check_resumable`, a test helper that works for every
`ResumableIterator`. `make_iterator()` returns a new iterator over the same data on every call, and
`expected` is the full list of items that data produces. The helper raises an exception if the iterators
break the contract above. It never looks inside a state: it does not compare, index or modify one, it
only passes saved states back to `set_state`. It must:

1. save a state before the first item, after every item, and after the last one;
2. restore each saved state on a fresh iterator, after the iterator that saved it has run to exhaustion,
   and check that the remaining items are exactly `expected[k:]` (`k` items were consumed when the state
   was saved), followed by `StopIteration`, which then keeps being raised;
3. restore each saved state on the iterator that saved it, which is exhausted by then;
4. run a random sequence of `next`, `get_state` and `set_state` calls, checking every item against a
   model that knows only the position in `expected`; states saved along the way are restored later too,
   so a state saved right after a restore is tested as well.

Example:

```text
expected = [4, 7, 9]
saved states: s0 (before 4), s1 (after 4), s2 (after 7), s3 (after 9)

fresh iterator, set_state(s1):  next -> 7, next -> 9, next -> StopIteration
fresh iterator, set_state(s3):  next -> StopIteration
```

An iterator that remembers it has run dry and does not forget that in `set_state` passes step 2 and
fails step 3.

</details>

### Part 3 —— 一维列表

`items` 是任意长度的普通 Python 列表（可以为空）。实现 `ResumableListIterator(items)`，按顺序产出 `items[0], items[1], ...`。

```py
class ResumableListIterator(ResumableIterator):
    def __init__(self, items: list) -> None:
        """items may be empty."""
```

示例：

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

<details>
<summary>English Original</summary>

`items` is a plain Python list of any length, possibly empty. Implement `ResumableListIterator(items)`;
it produces `items[0], items[1], ...` in order.

Example:

```text
items = [68, 71, 74, 70, 73, 69]

next -> 68
next -> 71
next -> 74
state = get_state()      # (3,)
next -> 70
set_state(state)
next -> 70                # produced again
next -> 73
next -> 69
next -> StopIteration
```

</details>

### Part 4 —— 文件的行

实现 `ResumableFileIterator(path)`，逐行读取 `path` 指向的 UTF-8 文本文件：

- **行格式**：每次调用产出一行 `str`，保留行尾的 `"\n"`（若文件不以换行符结尾，则最后一行不含 `"\n"`）；仅以 `"\n"` 作为行分隔符。
- **状态格式**：状态为 `(offset,)`，其中 `offset` 是从文件开头到下一行开头的字节偏移；无剩余行时状态为 `(size,)`（`size` 为文件总字节数）。
- **规范条件**：当 `offset` 等于 `0` 或 `size`，或者位于两者之间且其前一个字节为 `"\n"` 时，状态才是规范的。
- **资源管理**：迭代器在多次调用期间保持文件打开，并提供 `close()` 方法。构造迭代器后再修改文件不在本约定范围内。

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

<details>
<summary>English Original</summary>

Implement `ResumableFileIterator(path)`. It produces the lines of the UTF-8 text file at `path`, one
per call, as `str`s that keep their trailing `"\n"` (the last line has none if the file does not end
with a newline). Lines are separated by `"\n"` only. A state is `(offset,)`, where `offset` is the number
of bytes from the start of the file to the start of the next line; once no line remains it is `(size,)`
for a file of `size` bytes. A state is canonical if `offset` is `0` or `size`, or lies between the two
and the byte just before it is `"\n"`. The iterator keeps the file open between calls and has a
`close()` method. Changing the file after constructing the iterator is outside the contract.

Example, for a file whose 14 bytes are `ab`, a newline, a newline, `héllo` (`é` takes two bytes), a
newline and `end`:

```text
next -> "ab\n"
next -> "\n"
state = get_state()      # (4,)
next -> "héllo\n"
set_state(state)
next -> "héllo\n"        # produced again
next -> "end"
get_state()               # (14,) -- exhausted
set_state((5,))           # ValueError: byte 4 is "h", not a newline
```

</details>

### Part 5 —— 二维列表（矩阵）

`items` 是列表的列表（每个内层列表称作*行*，row）；任意一行均可为空，包括第一行、最后一行或全部为空。实现 `Resumable2DIterator(items)`，依次产出 `items[0]`、`items[1]` 等各行元素，并跳过所有空行。

```py
class Resumable2DIterator(ResumableIterator):
    def __init__(self, items: list) -> None:
        """items is a list of lists; a row may be empty."""
```

示例：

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

`Resumable2DIterator([[], []])` 不产出任何元素；它的 `get_state()` 从一开始就是 `(2, 0)`。

<details>
<summary>English Original</summary>

`items` is a list of lists (*rows*); any row may be empty, including the first, the last, or all of
them. Implement `Resumable2DIterator(items)`; it produces the elements of `items[0]`, then `items[1]`,
and so on, skipping every empty row.

Example:

```text
items = [[7, 2], [], [9], [], [3, 5, 1]]

next -> 7
next -> 2
state = get_state()      # (2, 0) -- already past the empty row 1, pointing at the 9 in row 2
next -> 9
set_state(state)
next -> 9                 # produced again
next -> 3
next -> 5
next -> 1
next -> StopIteration
get_state()               # (5, 0) -- exhausted
```

`Resumable2DIterator([[], []])` produces nothing; its `get_state()` is `(2, 0)` from the start.

</details>

### Part 6 —— 任意深度的嵌套列表

`items` 嵌套了 `depth` 层（$`\text{depth} = d \ge 1`$）：连续取 `depth` 次下标所到达的对象即为一个元素，即使它本身也是列表。任意一层的列表都可以为空。实现 `ResumableNestedIterator(items, depth)`：当 `depth=1` 时行为与 Part 3 完全一致，当 `depth=2` 时行为与 Part 5 完全一致。

```py
class ResumableNestedIterator(ResumableIterator):
    def __init__(self, items: list, depth: int) -> None:
        """items is nested depth levels deep, depth >= 1; a list at any level may be empty."""
```

`depth=3` 的示例：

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

<details>
<summary>English Original</summary>

`items` is nested `depth` levels deep ($\text{depth} = d \ge 1$): whatever `depth` indexing steps reach
is an item, even if it is itself a list. A list at any level may be empty. Implement
`ResumableNestedIterator(items, depth)`; with `depth=1` or `depth=2` it behaves exactly like Part 3's or
Part 5's iterator.

Example with `depth=3`:

```text
items = [
    [[5, 3], []],
    [],
    [[], [9, 1]],
    [[6]],
]

next -> 5
next -> 3
state = get_state()      # (2, 1, 0) -- skipped items[0][1], items[1] and items[2][0], all empty
next -> 9
set_state(state)
next -> 9                 # produced again
next -> 1
next -> 6
next -> StopIteration
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认以下几点：

- 状态是否必须支持 JSON 序列化往返，以及 `set_state` 是否必须拒绝 `get_state` 永远不会返回的状态（本题均假定为是）。
- 对文件迭代器，返回的行是文本（`str`）还是字节（`bytes`），以及行分隔符的定义（本题假定为 UTF-8 文本，仅识别 `"\n"`）。

<details>
<summary>English Original</summary>

Worth confirming first: whether a state has to survive a JSON round trip and whether `set_state` must
reject states that `get_state` could never return (both assumed here), and, for the file, whether lines
come back as text or bytes and what ends a line (assumed: UTF-8 text, `"\n"` only).

</details>

### Part 1

抽象基类不含业务逻辑，仅定义接口约定；所有迭代器共用同一个状态类型检查函数 `_check_int_tuple`。

**`_check_int_tuple`**：除非状态是长度正确、元素全是 `int` 的元组或列表，否则抛出约定中的 `TypeError`。`bool` 必须单独排除，因为它是 `int` 的子类（`isinstance(True, int)` 为 `True`）；列表也接受，并转换为元组，因为经过 JSON 往返的状态会变成列表。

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
    """Validates state as a length-element tuple or list of non-bool ints and returns a tuple,
    raising TypeError otherwise."""
    # warning: bool is a subclass of int, so isinstance(True, int) is True
    if (not isinstance(state, (tuple, list)) or len(state) != length
            or not all(isinstance(v, int) and not isinstance(v, bool) for v in state)):
        raise TypeError(f"expected a {length}-tuple of ints, got {state!r}")
    return tuple(state)  # warning: a state that went through JSON arrives as a list
```

<details>
<summary>English Original</summary>

The base class carries no logic, only the contract; the type check is shared by all the iterators.

**`_check_int_tuple`** raises the contract's `TypeError` unless the state is a tuple or a list of the right length
whose elements are all `int`s. `bool` has to be excluded explicitly, because it is a subclass of `int`
(`isinstance(True, int)` is `True`); a list is accepted and turned into a tuple, because a state that went through
JSON comes back as a list.

</details>

### Part 2

**思路**：接口约定无需了解状态的内部结构就能验证：消耗 $`k`$ 个元素后保存的状态，必须能把同一份数据上的任意迭代器带回位置 $`k`$，剩下的就是 `expected[k:]`。所以测试只用一个位置来模拟任意迭代器，`check_rest(it, k)` 检查剩下的元素正好是 `expected[k:]`，并且之后会一直抛出 `StopIteration`。

**四个阶段**，各自针对一种违反约定的方式：

1. 在每个位置保存一次状态：第一个元素之前，以及每个元素之后。每次 `next` 都与 `expected` 比对，所以会移动迭代器的 `get_state` 在这里就会被发现：它之后的元素会出错。
2. 等保存状态的迭代器走到末尾之后，再把每个状态恢复到一个新的迭代器上。与迭代器共享可变数据的状态，比如 `get_state` 交出去、迭代器又不断修改的列表，到这时已经变了，无法再回到位置 $`k`$。最后一个元素之后保存的状态检查耗尽位置，那里的差一错误（off-by-one）会让最后一个元素再出现一次。
3. 把每个状态恢复到保存它的迭代器本身上，这时它已经耗尽。这能发现 `set_state` 忘记清除的“已耗尽”标志，以及拒绝向后移动的 `set_state`。
4. 随机交错调用 `next`、`get_state` 和 `set_state`（random walk），只用位置来核对。它补充了向前跳转、同一状态多次恢复，以及恢复后立刻保存的状态。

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
        """Asserts it yields expected[k:] and then keeps raising StopIteration."""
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

<details>
<summary>English Original</summary>

**The idea.** What the contract promises is checkable without knowing what a state is: a state saved after $k$
items have been consumed must bring any iterator over the same data back to position $k$, so what remains is
`expected[k:]`. The helper therefore models any iterator by a position alone, and `check_rest(it, k)` checks that
the items left are `expected[k:]` and that `StopIteration` keeps being raised after them.

**Four phases**, each aimed at a different way of breaking the contract:

1. Save a state at every position: before the first item and after each one. Every `next` is checked against
   `expected`, so a `get_state` that moves the iterator is caught here: the item after it comes out wrong.
2. Restore each state on a fresh iterator, only after the saving iterator has run to the end. A state that shares
   mutable data with the iterator, such as a list that `get_state` hands out and the iterator keeps updating, has
   changed by then and no longer leads back to position $k$. The state saved after the last item checks the
   exhausted position, where an off-by-one would produce the last item again.
3. Restore each state on the saving iterator itself, which is exhausted by then. This catches a "done" flag that
   `set_state` forgets to clear, and a `set_state` that refuses to move backward.
4. Run a random walk of `next`, `get_state` and `set_state` calls, checked against the position alone. It adds
   forward jumps, a state restored more than once, and states saved right after a restore.

</details>

### Part 3

只需维护一个位置下标，每次 `__next__` 递增 1；下标等于 `len(items)` 时即表示耗尽状态。

```python
class ResumableListIterator(ResumableIterator):
    def __init__(self, items: list) -> None:
        """items may be empty."""
        self.items = items
        self._pos = 0  # index of the next element to produce

    def __iter__(self) -> "ResumableListIterator":
        return self

    def __next__(self):
        """Returns the next item and advances the position; raises StopIteration once exhausted."""
        if self._pos == len(self.items):  # the exhausted state; set_state never goes past it
            raise StopIteration
        item = self.items[self._pos]
        self._pos += 1
        return item

    def get_state(self) -> tuple:
        return (self._pos,)

    def set_state(self, state) -> None:
        """Moves to canonical state (pos,) in 0..len(items), leaving position unchanged on error.
        Raises TypeError on bad type/length or ValueError if out of range."""
        (pos,) = _check_int_tuple(state, 1)
        if not 0 <= pos <= len(self.items):  # warning: '<=', pos == len(items) is exhausted
            raise ValueError(f"{state!r} is not a canonical position")
        self._pos = pos
```

<details>
<summary>English Original</summary>

One index, advanced by one on every call; `len(items)` is the exhausted state.

</details>

### Part 4

**状态就是字节偏移**：文件迭代器的位置本来就是一个数：下一行的字节偏移。`readline` 推进它，`tell` 报告它，所以 `get_state` 只需一次调用；到了文件末尾，它报告的就是耗尽状态 `(size,)`，不需要特殊处理。文件句柄不放进状态。题目的例子：

```text
在 (0,)    next -> "ab\n"       之后 (3,)
在 (3,)    next -> "\n"         之后 (4,)
在 (4,)    next -> "héllo\n"    之后 (11,)    é 占两个字节
在 (11,)   next -> "end"        之后 (14,)    文件大小：已耗尽
```

**二进制模式**：文件用 `"rb"` 打开，这样 `tell` 和 `seek` 按字节计数：文本模式下 `tell` 返回的是一个不透明的 cookie，而不是字节数，而且在 `next(f)` 之后调用会抛出 `OSError`。每一行单独解码，这对 UTF-8 是安全的：多字节字符的各个字节都不会是 `"\n"`，所以一个字符不会跨两行。

**`set_state`**：偏移为 `0` 或 `size`，或者严格位于两者之间且紧跟在换行字节之后，才是规范的。对于严格位于文件内部的偏移，`set_state` 跳到它前面那个字节，读出这一个字节再跳回去，这样被拒绝的状态不会改变当前位置；无论文件多大，这都只需 $`O(1)`$。例子里 `set_state((5,))` 被拒绝，因为字节 4 是 `h`。`__next__` 的代价是 $`O(L)`$，$`L`$ 为这一行的长度。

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
        """Reads and returns the next UTF-8 line (keeping any trailing newline); raises StopIteration at EOF."""
        line = self._file.readline()  # b"" only at the end of the file
        if not line:
            raise StopIteration
        return line.decode("utf-8")  # a multi-byte character never spans two lines, "\n" is one byte

    def get_state(self) -> tuple:
        return (self._file.tell(),)  # at the end of the file this is (size,), the exhausted state

    def set_state(self, state) -> None:
        """Seeks to canonical byte offset (offset,) (0, EOF, or right after a newline).
        Raises TypeError or ValueError on invalid state without changing the file position."""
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

<details>
<summary>English Original</summary>

**The state is a byte offset.** The position of a file iterator is already a number: the byte offset of the next
line, which `readline` advances and `tell` reports, so `get_state` is a single call, and at the end of the file it
reports `(size,)`, the exhausted state, with no special case. The file handle stays out of the state. The example
of the statement:

```text
at (0,)    next -> "ab\n"       now (3,)
at (3,)    next -> "\n"         now (4,)
at (4,)    next -> "héllo\n"    now (11,)    é takes two bytes
at (11,)   next -> "end"        now (14,)    the size of the file: exhausted
```

**Binary mode.** The file is opened with `"rb"`, so that `tell` and `seek` count bytes: in text mode `tell` returns
an opaque cookie rather than a byte count, and after `next(f)` it raises `OSError`. Each line is decoded on its own,
which is safe for UTF-8: the bytes of a multi-byte character are never the byte `"\n"`, so a character never spans
two lines.

**`set_state`.** An offset is canonical if it is `0` or `size`, or lies strictly between them right after a newline
byte. For an offset strictly inside the file, `set_state` seeks to the byte before it, reads that one byte and seeks
back, so that a rejected state leaves the position untouched; this costs $O(1)$ however large the file is. In the
example, `set_state((5,))` is rejected because byte 4 is `h`. `__next__` costs $O(\text{length of the line})$.

</details>

### Part 5

维护两个下标 `_outer` 和 `_inner`。在构造时以及每次 `__next__` 之后立即调用 `_skip_empty`，保证这对下标始终处于规范状态，`get_state` 直接返回即可。如果改为在 `__next__` 开头才惰性跳过空行，在 Part 5 示例中产出 `2` 之后状态会停留在 `(0, 2)`，而这是一个 `set_state` 必须拒绝的非规范状态。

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
        """Advances (_outer, _inner) past finished or empty rows to the next item or (len(items), 0)."""
        while self._outer < len(self.items) and self._inner >= len(self.items[self._outer]):
            self._outer += 1
            self._inner = 0

    def __iter__(self) -> "Resumable2DIterator":
        return self

    def __next__(self):
        """Returns the next item and eagerly advances to the next canonical position.
        Raises StopIteration once exhausted."""
        if self._outer >= len(self.items):
            raise StopIteration
        item = self.items[self._outer][self._inner]
        self._inner += 1
        self._skip_empty()  # warning: right away, not before producing the next item
        return item

    def get_state(self) -> tuple:
        return (self._outer, self._inner)

    def set_state(self, state) -> None:
        """Moves to canonical 2D position (outer, inner) or exhausted state (len(items), 0).
        Raises TypeError or ValueError on invalid state without changing the current position."""
        outer, inner = _check_int_tuple(state, 2)
        exhausted = (outer, inner) == (len(self.items), 0)
        inside = 0 <= outer < len(self.items) and 0 <= inner < len(self.items[outer])
        if not (exhausted or inside):  # warning: strict '<', inner == len(row) is not canonical
            raise ValueError(f"{state!r} is not a canonical position")
        self._outer, self._inner = outer, inner
```

<details>
<summary>English Original</summary>

Two indices, `_outer` and `_inner`. `_skip_empty` runs at construction and after every `__next__`, so the
pair is always canonical and `get_state` just reads it off. Skipping lazily at the start of `__next__`
instead would leave `(0, 2)` behind after the 2 in the Part 5 example, a state `set_state` must reject.

</details>

### Part 6

**思路**：把 Part 5 推广为一个由 `(container, index)` 帧（frame）组成的栈，每层一帧：第 $`k`$ 帧存放列表 $`L_k`$ 和其中的下标 $`i_k`$，所以栈上的下标就是状态。两次调用之间，栈要么有 `depth` 帧，栈顶指向下一个元素；要么为空，表示已耗尽。

**`_advance`**：在构造之后和每次 `__next__` 之后恢复这一形态。它反复查看栈顶帧：

- 如果下标已经越过列表末尾，这个列表就走完了：弹出它，并把父帧的下标加一；
- 否则，如果栈里的帧少于 `depth` 个，就把下标指向的列表压栈，下标为 0；
- 否则栈顶帧指向一个元素，`_advance` 停下。

它靠*数层数*（`len(self._stack) < self.depth`）决定是否往下走，而不是检查 `isinstance(x, list)`：`depth=1` 时，`[[], [], []]` 有三个元素，只是碰巧都是空列表，用 `isinstance` 判断会把它们都当作空分支跳过。题目的例子里，产出 3 之后栈顶帧越过了 `[5, 3]` 的末尾，`_advance` 接着跳过空列表 `items[0][1]`、`items[1]` 和 `items[2][0]`（每一步之后栈上的下标）：

```text
弹出 [5, 3]，items[0] 中前进一位   (0, 1)
压入 items[0][1] = []              (0, 1, 0)
弹出 []，items[0] 中前进一位       (0, 2)
弹出 items[0]，items 中前进一位    (1,)
压入 items[1] = []                 (1, 0)
弹出 []，items 中前进一位          (2,)
压入 items[2]                      (2, 0)
压入 items[2][0] = []              (2, 0, 0)
弹出 []，items[2] 中前进一位       (2, 1)
压入 items[2][1] = [9, 1]          (2, 1, 0)    三帧：栈顶指向 9
```

**`get_state` 与 `set_state`**：`get_state` 从栈上读出各个下标；栈为空时返回耗尽元组，因为空栈本身只会给出 `()`。`set_state` 先在旁边搭好新栈，逐层检查 `0 <= idx < len(container)`，全部通过后才替换旧栈，所以被拒绝的状态不会移动迭代器。规范的元组本来就指向一个元素，所以新栈不需要再调用 `_advance`。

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
        """Advances _stack past finished and empty sublists until depth frames point at the next item,
        or _stack becomes empty when exhausted."""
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
        """Returns the next item and eagerly advances _stack to the next canonical position.
        Raises StopIteration once exhausted."""
        if not self._stack:
            raise StopIteration
        container, idx = self._stack[-1]
        item = container[idx]
        self._stack[-1] = (container, idx + 1)
        self._advance()
        return item

    def _exhausted_state(self) -> tuple:
        """Canonical exhausted state tuple (len(items), 0, ..., 0) of length depth."""
        return (len(self.items),) + (0,) * (self.depth - 1)

    def get_state(self) -> tuple:
        """Returns the depth-tuple of current indices, or (len(items), 0, ..., 0) when exhausted."""
        if not self._stack:  # warning: the empty stack alone would give (), not a d-tuple
            return self._exhausted_state()
        return tuple(idx for _, idx in self._stack)

    def set_state(self, state) -> None:
        """Rebuilds _stack for canonical depth-tuple state (or clears it for the exhausted state).
        Raises TypeError or ValueError on invalid state without modifying the current position."""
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

**代价**：设共有 $`N`$ 个元素，遍历途中进入的列表共有 $`M`$ 个（即所有经过少于 `depth` 次下标访问就能到达的列表）。`_advance` 对每个这样的列表各压栈、弹栈一次，所以完整遍历的总工作量是 $`O(N + M)`$；不过单次 `__next__` 如果要跳过一长串空列表，仍可能花 $`O(M)`$。`get_state` 和 `set_state` 的代价是 $`O(\text{depth})`$，无论元素多少，迭代器额外保存的状态都是 $`O(\text{depth})`$。先展平成一个列表再复用 Part 3 更简单，但要 $`O(N)`$ 内存，而且它的状态是展平后的单个位置，不是约定要求的下标元组。

<details>
<summary>English Original</summary>

**The idea.** Part 5 generalizes to a stack of `(container, index)` frames, one per level: frame $k$ holds the list
$L_k$ and the index $i_k$ in it, so the indices on the stack are the state. Between calls the stack either has
`depth` frames, and its top points at the next item, or is empty, which means exhausted.

**`_advance`** restores that form after construction and after every `__next__`. It loops on the top frame:

- if its index is past the end of its list, that list is done: pop it and move the parent's index on by one;
- otherwise, if the stack has fewer than `depth` frames, push the list the index points at, with index 0;
- otherwise the top frame points at an item, and `_advance` stops.

It decides whether to descend by *counting* levels (`len(self._stack) < self.depth`), not by testing
`isinstance(x, list)`: at `depth=1`, `[[], [], []]` holds three items that happen to be empty lists, and an
`isinstance` test would skip all three as empty branches. In the example of the statement, producing the 3 leaves
the top frame past the end of `[5, 3]`, and `_advance` then skips the empty lists `items[0][1]`, `items[1]` and
`items[2][0]` (the indices on the stack after each step):

```text
pop [5, 3], move on in items[0]       (0, 1)
push items[0][1] = []                 (0, 1, 0)
pop [], move on in items[0]           (0, 2)
pop items[0], move on in items        (1,)
push items[1] = []                    (1, 0)
pop [], move on in items              (2,)
push items[2]                         (2, 0)
push items[2][0] = []                 (2, 0, 0)
pop [], move on in items[2]           (2, 1)
push items[2][1] = [9, 1]             (2, 1, 0)    three frames: the top points at the 9
```

**`get_state` and `set_state`.** `get_state` reads the indices off the stack, and returns the exhausted tuple for an
empty stack, which on its own would give `()`. `set_state` builds the new stack aside, checking
`0 <= idx < len(container)` at every level, and only then replaces the old one, so a rejected state leaves the
iterator where it was. A canonical tuple points at an item, so the new stack needs no `_advance`.

**Cost.** A full pass does $O(N + M)$ work in total for $N$ items and $M$ lists entered on the way (every list
reached by fewer than `depth` indexing steps), because `_advance` pushes and pops each of them once; a single
`__next__` can still cost $O(M)$ when it has to skip a long run of empty lists. `get_state` and `set_state` cost
$O(\text{depth})$, and the iterator keeps $O(\text{depth})$ extra state however many items there are. Flattening
into one list and reusing Part 3 is simpler, but costs $O(N)$ memory, and its state, a single flat position, is not
the index tuple the contract asks for.

</details>

### 追问

- **测试序列化兼容性**：给 `check_resumable` 增加一个 `transport` 回调参数，让每个保存的状态在恢复前都经过它（例如 `lambda s: json.loads(json.dumps(s))`），这样只接受 `tuple` 而拒绝 `list` 的实现便会立即暴露。
- **校验数据形状一致性**：若要拒绝在不同形状数据上保存的状态，可在构造时计算数据形状的指纹（如各层列表长度的哈希值）并写入状态中，在 `set_state` 时核对。
- **为何不用生成器（generator）**：Python 生成器对象既不可复制也不可 pickle（`TypeError: cannot pickle 'generator' object`），因此普通生成器实现要恢复状态，只能从头重跑并丢弃之前已产出的全部元素。
- **泛化容器支持**：上述实现只依赖 `len()` 和下标索引，无需修改即可直接迭代元组（`tuple`）和 NumPy 数组（产出 NumPy 标量，而状态保持为普通 Python `int`）。

<details>
<summary>English Original</summary>

- To cover serialization as well, give `check_resumable` a `transport` function applied to every saved
  state before it is restored (`lambda s: json.loads(json.dumps(s))`); a state that only works as a
  `tuple` then fails.
- To reject a state saved on differently shaped data, compute a fingerprint of the shape at
  construction (for example a hash of every list's length), put it in the state, and compare it in
  `set_state`.
- A generator object cannot be copied or pickled (`TypeError: cannot pickle 'generator' object`), so a
  plain generator traversal can only be restored by rerunning it and discarding every item it had
  already produced.
- The classes only use `len()` and indexing, so tuples and NumPy arrays work unchanged: items come out
  as NumPy scalars, while the state stays plain `int`s.

</details>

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
