# 文本编辑器：缓冲区、撤销、补全

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 · 面向对象设计 | ★★★☆☆ | 中等 | SWE · RE | data-structure, stack, trie, collaboration | 4 个部分 | 电话面 · 现场面 |
<!-- meta:end -->

## 题目

本题分四步搭建一个文本编辑器的后端：Part 1 到 Part 3 给同一个 `TextBuffer` 类添加方法，Part 4 引入单独的 `CRDTDoc` 类。位置一律是缓冲区里的字符偏移，从 0 开始计数。区间 `[start, end)` 是左闭右开的（包含 `start`，不包含 `end`），和切片的惯例一致。

<details>
<summary>English Original</summary>

Build up a text editor's backend in four stages: Parts 1 to 3 add methods to the same `TextBuffer`
class, and Part 4 introduces a separate `CRDTDoc` class. Positions are always character offsets into
the buffer, counted from 0; a range `[start, end)` is half-open (`start` included, `end` excluded),
following the usual slicing convention.

</details>

### Part 1 —— 缓冲区：插入、删除、读取

- `TextBuffer(text="")` 创建缓冲区，初始内容是 `text`。
- `__len__()` 返回当前长度，以字符计。
- `text()` 返回全部内容，等价于 `read(0, len(self))`。
- `insert(pos, text)` 插入 `text`，使它的第一个字符落在偏移 `pos` 处；原来位于 `pos` 及其后的每个字符都向右移动 `len(text)` 位。要求 `0 <= pos <= len(self)`，否则抛出 `IndexError`。
- `delete(start, end)` 删除区间 `[start, end)`，并返回被删除的文本；`start == end` 时返回 `""`。要求 `0 <= start <= end <= len(self)`，否则抛出 `IndexError`。
- `read(start, end)` 返回区间 `[start, end)` 的内容，不修改缓冲区；对边界的要求和 `delete` 相同。

```py
class TextBuffer:
    def __init__(self, text: str = "") -> None:
        """Starts with these initial contents."""

    def __len__(self) -> int:
        """The current length, in characters."""

    def text(self) -> str:
        """The entire contents, equivalent to read(0, len(self))."""

    def insert(self, pos: int, text: str) -> None:
        """Inserts text so its first character lands at offset pos, shifting every character
        currently at or after pos to the right by len(text). Requires 0 <= pos <= len(self);
        raises IndexError otherwise."""

    def delete(self, start: int, end: int) -> str:
        """Removes the half-open range [start, end) and returns the removed text ("" if start == end).
        Requires 0 <= start <= end <= len(self); raises IndexError otherwise."""

    def read(self, start: int, end: int) -> str:
        """Returns [start, end) without modifying the buffer. Same bounds as delete."""
```

例如：

```text
buf = TextBuffer("draft notes")
len(buf)                      # 11
buf.insert(5, " short")
buf.text()                    # "draft short notes"
buf.read(0, 5)                # "draft"
buf.read(5, 11)               # " short"
buf.delete(5, 11)             # " short"
buf.text()                    # "draft notes"

buf.insert(100, "x")          # IndexError
buf.delete(3, 1)              # IndexError：start > end
```

<details>
<summary>English Original</summary>

For example:

```text
buf = TextBuffer("draft notes")
len(buf)                      # 11
buf.insert(5, " short")
buf.text()                    # "draft short notes"
buf.read(0, 5)                # "draft"
buf.read(5, 11)               # " short"
buf.delete(5, 11)             # " short"
buf.text()                    # "draft notes"

buf.insert(100, "x")          # IndexError
buf.delete(3, 1)              # IndexError -- start > end
```

</details>

### Part 2 —— 撤销与重做

`TextBuffer` 增加 `undo` 和 `redo`，用两个栈实现。每次真正改变了缓冲区的 `insert` 或 `delete` 调用（`text` 非空，或 `[start, end)` 非空）都算一次可撤销的操作；什么也没改变的调用不会被记录，也不影响任何一个栈。

- `undo()` 撤销最近记录的那次操作，并返回 `True`；没有可撤销的操作时，缓冲区不变，返回 `False`。
- `redo()` 重新执行最近一次被撤销的操作，并返回 `True`；没有可重做的操作时，返回 `False`。

记录一次新的操作（真正的 `insert` 或 `delete`，`undo` 和 `redo` 本身不算）会清空重做栈。

```py
def undo(self) -> bool:
    """Reverses the most recent recorded insert/delete. Returns whether there was one to reverse."""

def redo(self) -> bool:
    """Re-applies the most recently undone operation. Returns whether there was one to redo."""
```

例如：

```text
buf = TextBuffer("cat")
buf.insert(3, "s")            # "cats"
buf.insert(0, "wild")         # "wildcats"
buf.undo()                    # True  -> "cats"
buf.undo()                    # True  -> "cat"
buf.redo()                    # True  -> "cats"
buf.insert(4, "!")            # "cats!"：这是新的编辑，所以待重做的 "wild" 被丢弃
buf.redo()                    # False：没有可重做的操作了
buf.undo(); buf.undo()        # -> "cats" -> "cat"
buf.undo()                    # False：没有可撤销的操作了
```

<details>
<summary>English Original</summary>

`TextBuffer` grows `undo` and `redo`, backed by two stacks. Each call to `insert` or `delete` that
actually changes the buffer (a non-empty `text`, or a non-empty `[start, end)`) is one undoable
operation; a call that changes nothing is not recorded and does not disturb either stack. `undo`
reverses the most recently recorded operation and returns `True`, or leaves the buffer alone and
returns `False` if there is nothing left to undo. `redo` re-applies the most recently undone
operation and returns `True`, or returns `False` if there is nothing to redo. Recording a new
operation (a real `insert` or `delete`, never `undo` or `redo` itself) clears the redo stack.

For example:

```text
buf = TextBuffer("cat")
buf.insert(3, "s")            # "cats"
buf.insert(0, "wild")         # "wildcats"
buf.undo()                    # True  -> "cats"
buf.undo()                    # True  -> "cat"
buf.redo()                    # True  -> "cats"
buf.insert(4, "!")            # "cats!" -- a new edit, so the pending "wild" redo is discarded
buf.redo()                    # False -- nothing left to redo
buf.undo(); buf.undo()        # -> "cats" -> "cat"
buf.undo()                    # False -- nothing left to undo
```

</details>

### Part 3 —— 自动补全

`TextBuffer` 增加 `suggest`，用一棵带词频的前缀树（trie）实现。*单词*（word）是由字母 `A`–`Z` 和 `a`–`z` 组成的最长连续片段。单词区分大小写，所以 `"The"` 和 `"the"` 是两个不同的单词。词表就是缓冲区当前内容里出现的所有单词：一个单词的频次是它当前出现的次数；把它唯一的一次出现删掉，它就从词表里去掉了。

`suggest(prefix, k)` 返回最多 `k` 个以 `prefix` 开头的单词：

- 按频次从高到低排列；频次相同时按字符串比较排序，大写字母排在小写字母前面（`"Zoo"` 在 `"apple"` 之前）；
- `prefix = ""` 匹配所有单词；匹配到的单词不足 `k` 个时，全部返回；
- `k = 0` 返回 `[]`，`k < 0` 抛出 `ValueError`。

```py
def suggest(self, prefix: str, k: int) -> list[str]:
    """Up to k words of the buffer's current vocabulary that start with prefix, highest frequency
    first, ties broken by string order (uppercase before lowercase)."""
```

例如：

```text
buf = TextBuffer("")
buf.insert(0, "the cat sat on the mat")
buf.suggest("ca", 5)          # ["cat"]
buf.suggest("t", 5)           # ["the"]
buf.suggest("", 3)            # ["the", "cat", "mat"]："the" 出现两次；只出现一次的四个单词
                              #   （"cat"、"mat"、"on"、"sat"）按字符串顺序排在后面
buf.delete(4, 8)              # 删掉 "cat "，这是 "cat" 唯一的一次出现
buf.suggest("ca", 5)          # []
```

<details>
<summary>English Original</summary>

`TextBuffer` grows `suggest`, backed by a prefix tree (trie) with a frequency count at each word. A
*word* is a maximal run of the letters `A`–`Z` and `a`–`z` (case-sensitive, so `"The"` and `"the"` are
different words). The vocabulary is exactly the words that currently appear in the buffer's contents:
a word's frequency is how many times it currently occurs, and deleting its only occurrence removes it
from the vocabulary. `suggest(prefix, k)` returns up to `k` words that start with `prefix`, ordered by
frequency (most frequent first); words tied on frequency are ordered by comparing them as strings,
uppercase before lowercase (`"Zoo"` before `"apple"`). `prefix = ""` matches every word; if fewer than
`k` words match, all of them are returned. `k = 0` returns `[]`, and `k < 0` raises `ValueError`.

For example:

```text
buf = TextBuffer("")
buf.insert(0, "the cat sat on the mat")
buf.suggest("ca", 5)          # ["cat"]
buf.suggest("t", 5)           # ["the"]
buf.suggest("", 3)            # ["the", "cat", "mat"]  -- "the" occurs twice; the four words that
                              #   occur once ("cat", "mat", "on", "sat") follow in string order
buf.delete(4, 8)              # removes "cat ", the only occurrence of "cat"
buf.suggest("ca", 5)          # []
```

</details>

### Part 4 —— 多人协同编辑

多个副本同时编辑同一份文档，每个副本用唯一的 `site_id` 标识。每个副本提供下面这些方法：

- `CRDTDoc(site_id)` 创建一个副本，文档初始为空。
- `text()` 返回这个副本当前可见的文档。
- `local_insert(index, ch)` 作为本地编辑，在可见下标 `index` 处插入一个字符 `ch`，并返回一个要广播给其他所有副本的操作。要求 `len(ch) == 1`，`0 <= index <= len(text())`。
- `local_delete(index)` 作为本地编辑，删除可见下标 `index` 处的字符，并返回一个要广播出去的操作。要求 `0 <= index < len(text())`。
- `apply(op)` 应用某个副本（也可以是这个副本自己）的 `local_insert` 或 `local_delete` 返回的操作。`apply` 是幂等的：同一个操作应用第二次，不会再有任何效果。

```py
class CRDTDoc:
    def __init__(self, site_id: str) -> None:
        """A single replica, starting from an empty document."""

    def text(self) -> str:
        """This replica's current visible document."""

    def local_insert(self, index: int, ch: str) -> object:
        """Inserts one character (len(ch) == 1) at visible index (0 <= index <= len(text())) as a
        local edit, and returns an operation to broadcast to every other replica."""

    def local_delete(self, index: int) -> object:
        """Deletes the visible character at index (0 <= index < len(text())) as a local edit, and
        returns an operation to broadcast."""

    def apply(self, op: object) -> None:
        """Applies an operation returned by local_insert/local_delete on some replica (including
        this one). apply is idempotent: applying the same operation twice has no further effect."""
```

分布式投递模型与设计要求如下：

- **多字符编辑**：视为多次连续的 `local_insert` 调用。
- **最终送达与单源保序**：某个副本返回的操作最终都会通过 `apply` 送达其他每个副本；从同一发送方发往同一接收方的操作会保持发送方的生成顺序（类似可靠的点对点信道）。
- **跨副本任意交错与重复**：除此之外没有任何顺序保证——来自不同副本的操作与接收方自身的本地编辑可以任意交错，因此删除操作可能早于对应插入操作到达，同一操作也可能被重复送达多次。
- **自由表示与最终一致性**：操作、字符及字符位置的表示方式由你自行设计；唯一要求是，只要两个副本应用过同一组操作，无论途中的送达顺序如何交错，它们的 `text()` 必须完全一致。

```text
a, b = CRDTDoc("A"), CRDTDoc("B")     # 两个副本都从空文档开始
op1 = a.local_insert(0, "H")          # 副本 A 本地是 "H"：b 还没看到这次编辑
op2 = b.local_insert(0, "i")          # 副本 B 本地是 "i"：与此同时，a 还没看到这次编辑
b.apply(op1)                          # 两个操作按任意顺序送达
a.apply(op2)
assert a.text() == b.text()           # 两边最后必须得到同一份文档
```

<details>
<summary>English Original</summary>

Several replicas edit the same document at once, each identified by a unique `site_id`. A replica
exposes the methods shown above.

A multi-character edit is just several `local_insert` calls. An operation returned by one replica is
eventually delivered, via `apply`, to every other replica; delivery from one specific replica to
another preserves that replica's own generation order (as a reliable point-to-point connection would).
Nothing else is ordered: operations issued on different replicas, and the receiving replica's own local
edits, may interleave arbitrarily, so a deletion can reach a replica that has not yet seen the
character it deletes, and the same operation may be delivered more than once. Design the
representation of an operation, a character and its position however you like. The one requirement:
once two replicas have applied the same set of operations, `text()` must agree on both, however the
deliveries were interleaved along the way.

```text
a, b = CRDTDoc("A"), CRDTDoc("B")     # both start empty
op1 = a.local_insert(0, "H")          # replica A, locally: "H" -- b has not seen this yet
op2 = b.local_insert(0, "i")          # replica B, locally: "i" -- concurrently, a has not seen this
b.apply(op1)                          # the two operations arrive in whichever order
a.apply(op2)
assert a.text() == b.text()           # both must end up with the same document
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事：位置用字符偏移，而不是（行，列）；Part 4 用一个小型 CRDT，而不是操作变换（OT）。

<details>
<summary>English Original</summary>

Worth confirming up front: character offsets rather than (row, column) positions, and a small CRDT
for Part 4 rather than operational transformation.

</details>

### Part 1

缓冲区用 Python 的字符 `list` 表示，而不是 `str`：这样一次编辑只移动编辑点之后的字符，切片赋值用一次内存移动就能完成；如果重建 `str`，每次编辑都要复制整段文本。`insert` 和 `delete` 的时间与需要移动的字符数加上插入或删除的文本长度成正比，`read` 和 `text` 则拼接它们返回的字符。

```py
class TextBuffer:
    def __init__(self, text: str = "") -> None:
        """Starts with these initial contents."""
        self._chars = list(text)  # warning: a list, not a str, so an edit does not copy the whole text

    def __len__(self) -> int:
        """The current length, in characters."""
        return len(self._chars)

    def text(self) -> str:
        """The entire contents, equivalent to read(0, len(self))."""
        return "".join(self._chars)

    def insert(self, pos: int, text: str) -> None:
        """Inserts text so its first character lands at offset pos, shifting every character
        currently at or after pos to the right by len(text). Requires 0 <= pos <= len(self);
        raises IndexError otherwise."""
        if not 0 <= pos <= len(self):
            raise IndexError(f"insert position {pos} out of range for length {len(self)}")
        self._chars[pos:pos] = text  # we insert by slice assignment, no separate loop

    def delete(self, start: int, end: int) -> str:
        """Removes the half-open range [start, end) and returns the removed text ("" if start == end).
        Requires 0 <= start <= end <= len(self); raises IndexError otherwise."""
        if not 0 <= start <= end <= len(self):
            raise IndexError(f"delete range [{start}, {end}) out of range for length {len(self)}")
        removed = self._chars[start:end]
        del self._chars[start:end]
        return "".join(removed)

    def read(self, start: int, end: int) -> str:
        """Returns [start, end) without modifying the buffer. Same bounds as delete."""
        if not 0 <= start <= end <= len(self):
            raise IndexError(f"read range [{start}, {end}) out of range for length {len(self)}")
        return "".join(self._chars[start:end])
```

<details>
<summary>English Original</summary>

The buffer is a Python `list` of characters, not a `str`: an edit then moves only the characters after the edit
point, which slice assignment does in one memory move, while rebuilding a `str` would copy the whole text on every
edit. `insert` and `delete` take time proportional to the number of characters that move plus the length of the
inserted or removed text, and `read` and `text` join the characters they return.

</details>

### Part 2

**思路**：把每次编辑连同撤销它所需的信息记在一个栈上，这样 `undo` 撤销的总是最近一次编辑；另一个栈保存被撤销的编辑，供 `redo` 使用。

**记录什么**：`TextBuffer` 增加 `_undo` 和 `_redo` 两个栈，底层修改移到 `_raw_insert` 和 `_raw_delete` 中。对外的 `insert` 和 `delete` 调用它们，再把 `(kind, pos, payload)` 压入 `_undo` 并清空 `_redo`。插入的 payload 是插入的文本；删除的 payload 是 `_raw_delete` 返回的被删文本，撤销这次删除时要放回去的正是它。什么都没改变的编辑（`text` 为空，或 `start == end`）不入栈，两个栈都不受影响。

**`undo` 与 `redo`**：`undo` 弹出最近的记录并执行它的逆操作：在 `pos` 插入 `payload` 的逆操作是删除 `[pos, pos + len(payload))`，删除的逆操作是在 `pos` 插入 `payload`；然后这条记录进入 `_redo`。`redo` 把它弹回来，再执行一次，并放回 `_undo`。两者都通过 `_raw_insert`/`_raw_delete` 重放，所以撤销和重做本身永远不会被记录。记录里的 `pos` 依然正确：缓冲区等于从初始文本出发、按顺序执行 `_undo` 中各条记录的结果，所以弹出栈顶记录时，缓冲区正是那次编辑之后的样子；而 `_redo` 的栈顶是最近被撤销的编辑，此后没有新的编辑（新的编辑会清空 `_redo`），所以缓冲区正是那次编辑之前的样子。题目的例子，`ins 3 "s"` 代表记录 `("insert", 3, "s")`，栈顶在右边：

```text
调用               文本       _undo                        _redo
                   cat        []                           []
insert(3, "s")     cats       [ins 3 "s"]                  []
insert(0, "wild")  wildcats   [ins 3 "s", ins 0 "wild"]    []
undo()             cats       [ins 3 "s"]                  [ins 0 "wild"]
undo()             cat        []                           [ins 0 "wild", ins 3 "s"]
redo()             cats       [ins 3 "s"]                  [ins 0 "wild"]
insert(4, "!")     cats!      [ins 3 "s", ins 4 "!"]       []
redo()             cats!      [ins 3 "s", ins 4 "!"]       []     返回 False
```

```py
class TextBuffer:
    def __init__(self, text: str = "") -> None:
        self._chars = list(text)
        self._undo: list[tuple[str, int, str]] = []
        self._redo: list[tuple[str, int, str]] = []

    # __len__, text, read unchanged from Part 1

    def _raw_insert(self, pos: int, text: str) -> None:
        """Inserts text at pos without recording undo/redo history; raises IndexError if pos is out of range."""
        if not 0 <= pos <= len(self):
            raise IndexError(f"insert position {pos} out of range for length {len(self)}")
        self._chars[pos:pos] = text

    def _raw_delete(self, start: int, end: int) -> str:
        """Deletes and returns [start, end) without recording history; raises IndexError if out of range."""
        if not 0 <= start <= end <= len(self):
            raise IndexError(f"delete range [{start}, {end}) out of range for length {len(self)}")
        removed = "".join(self._chars[start:end])
        del self._chars[start:end]
        return removed

    def insert(self, pos: int, text: str) -> None:
        """Inserts text at offset pos (raising IndexError if out of range); if text is non-empty,
        records the edit on the undo stack and clears redo."""
        self._raw_insert(pos, text)
        if text:  # warning: an empty insert changes nothing, so it is not recorded
            self._undo.append(("insert", pos, text))
            self._redo.clear()  # a new edit discards the pending redos

    def delete(self, start: int, end: int) -> str:
        """Deletes and returns [start, end) (raising IndexError if out of range); if non-empty,
        records the edit on the undo stack and clears redo."""
        removed = self._raw_delete(start, end)
        if removed:
            self._undo.append(("delete", start, removed))
            self._redo.clear()
        return removed

    def undo(self) -> bool:
        """Reverses the most recent recorded insert/delete. Returns whether there was one to reverse."""
        if not self._undo:
            return False
        kind, pos, payload = self._undo.pop()
        if kind == "insert":
            self._raw_delete(pos, pos + len(payload))
        else:
            self._raw_insert(pos, payload)
        self._redo.append((kind, pos, payload))
        return True

    def redo(self) -> bool:
        """Re-applies the most recently undone operation. Returns whether there was one to redo."""
        if not self._redo:
            return False
        kind, pos, payload = self._redo.pop()
        if kind == "insert":
            self._raw_insert(pos, payload)
        else:
            self._raw_delete(pos, pos + len(payload))
        self._undo.append((kind, pos, payload))
        return True
```

<details>
<summary>English Original</summary>

**The idea.** Record every edit, with what it takes to reverse it, on a stack, so that `undo` always reverses the
most recent one; a second stack keeps the undone edits for `redo`.

**What is recorded.** `TextBuffer` gains the stacks `_undo` and `_redo`, and the raw buffer mutations move into
`_raw_insert` and `_raw_delete`. Public `insert` and `delete` delegate to them, then push `(kind, pos, payload)`
onto `_undo` and clear `_redo`. For an insert the payload is the inserted text; for a delete it is the removed text
that `_raw_delete` returns, which is exactly what undoing the delete has to put back. An edit that changes nothing
(an empty `text`, or `start == end`) is not pushed and leaves both stacks alone.

**`undo` and `redo`.** `undo` pops the latest record and applies its inverse: an insert of `payload` at `pos` is
undone by deleting `[pos, pos + len(payload))`, a delete by inserting `payload` at `pos`; the record then goes onto
`_redo`. `redo` pops it back, applies it again and returns it to `_undo`. Both replay through
`_raw_insert`/`_raw_delete`, so reversing an edit is never itself recorded. The recorded `pos` is still right: the
buffer is what applying the records on `_undo` in order to the initial text gives, so when the top one is popped,
the buffer is just as that edit left it; and the top of `_redo` is the last edit undone, with no new edit since (a
new edit clears `_redo`), so the buffer is just as it was before that edit. The example of the statement, with
`ins 3 "s"` standing for the record `("insert", 3, "s")` and the top of each stack on the right:

```text
call               text       _undo                        _redo
                   cat        []                           []
insert(3, "s")     cats       [ins 3 "s"]                  []
insert(0, "wild")  wildcats   [ins 3 "s", ins 0 "wild"]    []
undo()             cats       [ins 3 "s"]                  [ins 0 "wild"]
undo()             cat        []                           [ins 0 "wild", ins 3 "s"]
redo()             cats       [ins 3 "s"]                  [ins 0 "wild"]
insert(4, "!")     cats!      [ins 3 "s", ins 4 "!"]       []
redo()             cats!      [ins 3 "s", ins 4 "!"]       []     returns False
```

</details>

### Part 3

**思路**：把 trie 当作当前文本的缓存：`suggest` 需要时才构建，文本一改就丢掉，而不是在每次编辑时更新它。

**失效**：只要文本实际改变，`_raw_insert` 和 `_raw_delete` 就把 `self._trie` 置为 `None`。所有改动都经过这两个方法，`undo` 和 `redo` 也不例外，所以缓存永远不会过时。而且 trie 是从整段文本重建的，被编辑拆开或合并的单词（在 `cats` 中间插入一个空格，得到 `ca` 和 `ts`）不需要特殊处理；增量更新则要在每次编辑时重新切分编辑点附近的单词。

**`suggest(prefix, k)`**：`k < 0` 抛出 `ValueError`，`k == 0` 直接返回 `[]`。否则：

1. 如果 `self._trie` 是 `None`，用 `WORD_RE` 切分文本，用 `Counter` 计数，然后构建 trie，每个单词的计数存在它的最后一个字母上：缓冲区有 $`n`$ 个字符时为 $`O(n)`$。中间没有编辑的多次查询复用同一棵 trie。
2. 从根沿着 `prefix` 的字母往下走，花 $`O(\lvert \text{prefix} \rvert)`$；某个字母不存在时，没有单词匹配。
3. 收集下面子树中的每个单词及其计数；`count` 恰好在缓冲区中某个单词结束的节点上不为零。
4. 把 $`m`$ 个匹配按 `(-count, word)` 排序，花 $`O(m \log m)`$，返回前 `k` 个。Python 按码点比较字符串，所以大写字母排在小写字母前面，`"Zoo"` 排在 `"apple"` 前面，符合题目要求。

例子里的计数是 `the` 2 次，`cat`、`sat`、`on`、`mat` 各 1 次，所以 `suggest("", 3)` 把五个匹配排成 `the, cat, mat, on, sat`，返回前三个。接着 `delete(4, 8)` 清空缓存，下一次 `suggest("ca", 5)` 重建的 trie 里没有 `cat`，返回 `[]`。下面是合并 Part 1–3 的完整可运行 `TextBuffer` 实现。

```python
import re
from collections import Counter

WORD_RE = re.compile(r"[A-Za-z]+")


class _TrieNode:
    def __init__(self) -> None:
        self.children: dict[str, "_TrieNode"] = {}
        self.count = 0  # warning: 0 unless this node ends a word that occurs in the buffer


def _build_trie(word_counts: Counter) -> _TrieNode:
    """Builds a prefix trie from word_counts, storing each word's count on its terminal node."""
    root = _TrieNode()
    for word, count in word_counts.items():
        node = root
        for ch in word:
            node = node.children.setdefault(ch, _TrieNode())
        node.count = count  # the count is stored at the last letter
    return root


class TextBuffer:
    def __init__(self, text: str = "") -> None:
        """Starts with these initial contents."""
        self._chars = list(text)  # warning: a list, not a str, so an edit does not copy the whole text
        self._undo: list[tuple[str, int, str]] = []
        self._redo: list[tuple[str, int, str]] = []
        self._trie: _TrieNode | None = None  # None means dirty; rebuilt lazily on next suggest()

    def __len__(self) -> int:
        """The current length, in characters."""
        return len(self._chars)

    def text(self) -> str:
        """The entire contents, equivalent to read(0, len(self))."""
        return "".join(self._chars)

    def read(self, start: int, end: int) -> str:
        """Returns [start, end) without modifying the buffer. Same bounds as delete."""
        if not 0 <= start <= end <= len(self):
            raise IndexError(f"read range [{start}, {end}) out of range for length {len(self)}")
        return "".join(self._chars[start:end])

    def _raw_insert(self, pos: int, text: str) -> None:
        """Inserts text at pos without recording history and invalidates _trie if non-empty;
        raises IndexError if pos is out of range."""
        if not 0 <= pos <= len(self):
            raise IndexError(f"insert position {pos} out of range for length {len(self)}")
        self._chars[pos:pos] = text  # we insert by slice assignment, no separate loop
        if text:
            self._trie = None  # invalidate cached trie on any real mutation (including undo/redo)

    def _raw_delete(self, start: int, end: int) -> str:
        """Deletes and returns [start, end) without recording history, invalidating _trie if non-empty;
        raises IndexError if out of range."""
        if not 0 <= start <= end <= len(self):
            raise IndexError(f"delete range [{start}, {end}) out of range for length {len(self)}")
        removed = "".join(self._chars[start:end])
        del self._chars[start:end]
        if removed:
            self._trie = None
        return removed

    def insert(self, pos: int, text: str) -> None:
        """Inserts text so its first character lands at offset pos, shifting every character
        currently at or after pos to the right by len(text). Requires 0 <= pos <= len(self);
        raises IndexError otherwise."""
        self._raw_insert(pos, text)
        if text:  # warning: an empty insert changes nothing, so it is not recorded
            self._undo.append(("insert", pos, text))
            self._redo.clear()  # a new edit discards the pending redos

    def delete(self, start: int, end: int) -> str:
        """Removes the half-open range [start, end) and returns the removed text ("" if start == end).
        Requires 0 <= start <= end <= len(self); raises IndexError otherwise."""
        removed = self._raw_delete(start, end)
        if removed:
            self._undo.append(("delete", start, removed))
            self._redo.clear()
        return removed

    def undo(self) -> bool:
        """Reverses the most recent recorded insert/delete. Returns whether there was one to reverse."""
        if not self._undo:
            return False
        kind, pos, payload = self._undo.pop()
        if kind == "insert":
            self._raw_delete(pos, pos + len(payload))
        else:
            self._raw_insert(pos, payload)
        self._redo.append((kind, pos, payload))
        return True

    def redo(self) -> bool:
        """Re-applies the most recently undone operation. Returns whether there was one to redo."""
        if not self._redo:
            return False
        kind, pos, payload = self._redo.pop()
        if kind == "insert":
            self._raw_insert(pos, payload)
        else:
            self._raw_delete(pos, pos + len(payload))
        self._undo.append((kind, pos, payload))
        return True

    def suggest(self, prefix: str, k: int) -> list[str]:
        """Up to k words of the buffer's current vocabulary that start with prefix, highest frequency
        first, ties broken by string order (uppercase before lowercase)."""
        if k < 0:
            raise ValueError(f"k must be >= 0, got {k}")
        if k == 0:
            return []
        if self._trie is None:
            self._trie = _build_trie(Counter(WORD_RE.findall(self.text())))
        node = self._trie
        for ch in prefix:
            if ch not in node.children:
                return []
            node = node.children[ch]
        matches: list[tuple[str, int]] = []

        def collect(n: _TrieNode, built: str) -> None:
            """DFS over subtree rooted at n, appending every (word, count) with nonzero count to matches."""
            if n.count:
                matches.append((built, n.count))
            for ch, child in n.children.items():
                collect(child, built + ch)

        collect(node, prefix)
        matches.sort(key=lambda item: (-item[1], item[0]))  # warning: frequency first, then string order
        return [word for word, _ in matches[:k]]
```

<details>
<summary>English Original</summary>

**The idea.** Treat the trie as a cache of the current text: build it when `suggest` needs it, and throw it away
whenever the text changes, instead of updating it on every edit.

**Invalidation.** `_raw_insert` and `_raw_delete` set `self._trie = None` whenever the text actually changes. Every
change goes through them, `undo` and `redo` included, so the cache is never stale. And since the trie is rebuilt
from the whole text, a word that an edit splits or merges (a space typed into `cats` leaves `ca` and `ts`) needs no
special handling, where an incremental update would have to re-tokenize the words around every edit.

**`suggest(prefix, k)`.** `k < 0` raises `ValueError` and `k == 0` returns `[]` at once. Otherwise:

1. If `self._trie` is `None`, tokenize the text with `WORD_RE`, count the words with `Counter`, and build the trie,
   with each word's count stored at its last letter: $O(n)$ for a buffer of $n$ characters. Queries without edits
   in between reuse it.
2. Walk from the root along the letters of `prefix`, in $`O(\lvert \text{prefix} \rvert)`$; if a letter is missing,
   no word matches.
3. Collect every word in the subtree below with its count; `count` is nonzero exactly at the nodes where a word of
   the buffer ends.
4. Sort the $m$ matches by `(-count, word)`, in $O(m \log m)$, and return the first `k`. Python compares strings by
   code point, so uppercase letters come before lowercase ones and `"Zoo"` before `"apple"`, as the statement asks.

In the example, the counts are `the` 2 and `cat`, `sat`, `on`, `mat` 1 each, so `suggest("", 3)` sorts the five
matches into `the, cat, mat, on, sat` and returns the first three. `delete(4, 8)` then empties the cache, and the
next `suggest("ca", 5)` rebuilds the trie without `cat` and returns `[]`. Below is the complete, runnable
`TextBuffer` combining Parts 1–3.

</details>

### Part 4

**思路**：给每个字符一个绝对的、自包含（self-contained）的位置，这样文档就是所有插入的字符按位置排序，再去掉被删除的那些。于是结果与操作到达的顺序无关。

**位置**：`local_insert(index, ch)` 取出空隙两侧可见邻居的位置 `left` 和 `right`（0 和 1 代表文档固定的两端），在两者之间严格选一个 `Fraction`。id `char_id = (site_id, counter)` 让这个字符全局唯一，操作 `("insert", _Entry(pos, char_id, ch))` 带着副本需要的全部信息。位置从不引用别的操作，这一点不同于用 id 指明左邻居的方案（RGA、WOOT）。

**状态与 `apply`**：一个副本的全部状态就是两个集合：已应用的插入，存放在按 `(pos, char_id, ch)` 排序的 `_entries` 中；以及 `_deleted`，即在任意副本上被删除的字符 id。应用插入时，除非它的 id 已在 `_inserted`（已应用插入的 id）中，否则加入它的条目，所以重复送达不会改变任何东西。应用删除时把 id 加入 `_deleted`，即使创建这个字符的插入还没到达也是如此。`text()` 按顺序输出条目，跳过 `_deleted` 中的每个 id。

**为什么副本会收敛**：两个集合都只增不减，而往集合里加元素，不论顺序如何、每个元素加几次，得到的集合都一样。所以应用过同一组操作的两个副本持有相同的两个集合，排序的条目和隐藏的 id 都相同：不管操作是怎样送达的，两份文档都一致。例如一个删除赶在它所删字符的插入之前到达时，id 先进入 `_deleted`，字符一到就被隐藏。

**一个例子**：副本 A 输入 `abc`，于是 `a`、`b`、`c` 得到递增的位置 $`p_a < p_b < p_c`$，B 应用这三个插入。然后 A 删除 `b`，同时 B 在 `b` 和 `c` 之间插入 `Y`，位置 $`p_Y`$ 满足 $`p_b < p_Y < p_c`$。两个操作交换之后，两个副本都按 `a, b, Y, c` 的顺序持有这些条目并隐藏 `b`，所以都显示 `aYc`：删除 `b` 不会移动 `Y`，因为 `Y` 的位置并不依赖 `b`。

**随机点而非中点**：在空隙中取**随机**点而不是中点，这样两个副本填充同一空隙时会得到不同的位置。若取中点，它们会得到相同的位置；id 仍能决定两者的先后，但再也没有位置严格位于两者之间，以后就无法在它们之间插入字符。

```python
import bisect
import random
from fractions import Fraction
from typing import NamedTuple

RAND_DENOM = 2 ** 32


class _Entry(NamedTuple):
    pos: Fraction
    char_id: tuple[str, int]
    ch: str


class CRDTDoc:
    # every character gets a position, a Fraction strictly between its two visible neighbours (0 and 1 are the ends)
    # with char_id=(site, seq) to make it unique, a position never refers to another operation
    # so the state is two sets, the inserts applied and the ids deleted, and text() depends only on these sets
    def __init__(self, site_id: str) -> None:
        """A single replica, starting from an empty document."""
        self.site_id = site_id
        self._counter = 0
        self._entries: list[_Entry] = []  # kept sorted by (pos, char_id, ch)
        self._inserted: set[tuple[str, int]] = set()  # char_id of inserts already applied
        self._deleted: set[tuple[str, int]] = set()  # char_id of characters deleted on any replica

    def _live(self) -> list[_Entry]:
        """Visible entries in document order (all applied inserts whose char_id is not in _deleted)."""
        return [entry for entry in self._entries if entry.char_id not in self._deleted]

    def text(self) -> str:
        """This replica's current visible document."""
        return "".join(entry.ch for entry in self._live())

    def local_insert(self, index: int, ch: str) -> object:
        """Inserts one character (len(ch) == 1) at visible index (0 <= index <= len(text())) as a
        local edit, and returns an operation to broadcast to every other replica."""
        if len(ch) != 1:
            raise ValueError(f"local_insert takes exactly one character, got {ch!r}")
        live = self._live()
        if not 0 <= index <= len(live):
            raise IndexError(f"insert index {index} out of range for length {len(live)}")
        left = live[index - 1].pos if index > 0 else Fraction(0)
        right = live[index].pos if index < len(live) else Fraction(1)
        # warning: a random point in the gap, not the midpoint, so two replicas filling the same gap differ
        pos = left + (right - left) * Fraction(random.randint(1, RAND_DENOM - 1), RAND_DENOM)
        self._counter += 1
        op = ("insert", _Entry(pos, (self.site_id, self._counter), ch))
        self.apply(op)
        return op

    def local_delete(self, index: int) -> object:
        """Deletes the visible character at index (0 <= index < len(text())) as a local edit, and
        returns an operation to broadcast."""
        live = self._live()
        if not 0 <= index < len(live):
            raise IndexError(f"delete index {index} out of range for length {len(live)}")
        op = ("delete", live[index].char_id)
        self.apply(op)
        return op

    def apply(self, op: object) -> None:
        """Applies an operation returned by local_insert/local_delete on some replica (including
        this one). apply is idempotent: applying the same operation twice has no further effect."""
        if op[0] == "insert":
            entry = op[1]
            if entry.char_id in self._inserted:  # warning: a replayed insert changes nothing
                return
            self._inserted.add(entry.char_id)
            bisect.insort(self._entries, entry)
        elif op[0] == "delete":
            # warning: the id may arrive before the insert that creates the character
            self._deleted.add(op[1])
        else:
            raise ValueError(f"unknown operation: {op!r}")
```

题目的例子里，`H` 和 `i` 都落在 0 和 1 之间的某处，它们的两个位置决定先后；在一次运行中，两个副本都收敛到 `text() == "iH"`。

<details>
<summary>English Original</summary>

**The idea.** Give every character an absolute, self-contained position, so that the document is simply the
inserted characters sorted by position, minus the deleted ones. Then nothing depends on the order in which the
operations arrive.

**Positions.** `local_insert(index, ch)` takes the positions of the two visible neighbours of the gap, `left` and
`right` (0 and 1 stand for the document's fixed ends), and picks a `Fraction` strictly between them. The id
`char_id = (site_id, counter)` makes the character unique, and the operation `("insert", _Entry(pos, char_id, ch))`
carries everything a replica needs. A position never refers to another operation, unlike a scheme that names a
left neighbour by id (RGA, WOOT).

**State and `apply`.** A replica's entire state is two sets: the inserts it has applied, kept in `_entries` sorted
by `(pos, char_id, ch)`, and `_deleted`, the ids of characters deleted on any replica. Applying an insert adds its
entry unless its id is already in `_inserted`, the ids of the inserts applied so far, so a repeated delivery changes
nothing. Applying a delete adds the id to `_deleted`, even if the insert that creates the character has not arrived
yet. `text()` shows the entries in order and skips every id in `_deleted`.

**Why the replicas converge.** Both sets only grow, and adding elements to a set gives the same set in any order
and however many times each is added. Two replicas that have applied the same operations therefore hold the same
two sets, sort the same entries and hide the same ids: the documents agree whatever the deliveries did. A deletion
that overtakes its own character, for instance, puts the id into `_deleted` first, and the character is hidden the
moment it arrives.

**An example.** Replica A types `abc`, so `a`, `b` and `c` get increasing positions $p_a < p_b < p_c$, and B
applies the three inserts. Then A deletes `b` while, concurrently, B inserts `Y` between `b` and `c`, at a position
$p_Y$ with $p_b < p_Y < p_c$. Once the two operations are exchanged, both replicas hold the entries `a, b, Y, c` in
this order and hide `b`, so both show `aYc`: deleting `b` does not move `Y`, whose position does not depend on `b`.

**Random, not the midpoint.** The point in the gap is **random** rather than its midpoint, so two replicas filling
the same gap get different positions. With midpoints they would get the same position; their ids would still order
them, but no position would lie strictly between the two, so nothing could be inserted between them later.

In the example of the statement, `H` and `i` both land somewhere between 0 and 1, and their two positions decide the
order; one run converges both replicas to `text() == "iH"`.

</details>

### 追问

- 两个随机分数理论上可能取到同一个值：各副本仍然一致，但之后插到这两个字符中间的字符，无法严格落在它们之间，可能落在其中一个字符的错误一侧。Logoot 和 LSEQ 把位置表示成多级的列表，空隙用完时就加一级。
- 两个 id 集合在文档的整个生命周期里会一直增长。要对它们进行垃圾回收（GC），需要每个副本都确认自己已经应用过某个操作；副本之间交换的版本向量（version vector）就是用来做这件事的。
- `local_insert` 只接受一个字符，这样每个操作正好对应一个 id；代价是并发的编辑可能落进一次多字符粘贴的中间，RGA 和 WOOT 也做了同样的取舍。删除一个范围时，每个字符都要一次操作，实际的实现会把它们合并成一条网络消息。

<details>
<summary>English Original</summary>

- Two random fractions can collide in principle: the replicas still agree, but a character inserted
  between that pair can no longer be placed strictly between them and may end up on the wrong side of
  one of them. Logoot and LSEQ make a position a list of levels and add a level when a gap runs out.
- Both id sets grow for the lifetime of the document; collecting them needs every replica to confirm it
  has applied an operation, which is what a version vector exchanged between replicas is for.
- `local_insert` takes one character so every operation has exactly one id, which lets a concurrent
  edit land inside a multi-character paste — the trade-off RGA and WOOT make too. Deleting a range
  costs one operation per character, which a real implementation would batch into one wire message.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import re
import random
from collections import Counter


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


# every example in the problem statement, run as written
ex = TextBuffer("draft notes")
ex.insert(5, " short")
assert len(ex) == 17 and ex.text() == "draft short notes" and ex.read(0, 5) == "draft"
assert ex.delete(5, 11) == " short" and ex.text() == "draft notes"
expect(IndexError, ex.insert, 100, "x")
expect(IndexError, ex.delete, 3, 1)

ex = TextBuffer("cat")
ex.insert(3, "s")
ex.insert(0, "wild")
assert ex.undo() and ex.text() == "cats"
assert ex.undo() and ex.text() == "cat"
assert ex.redo() and ex.text() == "cats"
ex.insert(4, "!")
assert ex.redo() is False and ex.text() == "cats!"       # the new edit discarded the "wild" redo
assert ex.undo() and ex.undo() and ex.text() == "cat"
assert ex.undo() is False and ex.text() == "cat"
ex.insert(1, "")                                         # neither no-op is recorded
ex.delete(2, 2)
assert ex.undo() is False

ex = TextBuffer("")
ex.insert(0, "the cat sat on the mat")
assert ex.suggest("ca", 5) == ["cat"] and ex.suggest("t", 5) == ["the"]
assert ex.suggest("", 3) == ["the", "cat", "mat"]
assert ex.delete(4, 8) == "cat " and ex.suggest("ca", 5) == []

ex = TextBuffer("apple Zoo apple Zoo bee")
assert ex.suggest("", 0) == [] and ex._trie is None      # k == 0 returns early without building
assert ex.suggest("", 3) == ["Zoo", "apple", "bee"]      # tied counts: uppercase sorts first
cached_trie = ex._trie
assert cached_trie is not None and ex.suggest("z", 5) == [] and ex._trie is cached_trie
ex.insert(len(ex), " zebra")
assert ex._trie is None and ex.suggest("z", 5) == ["zebra"]
assert ex.undo() and ex._trie is None and ex.suggest("z", 5) == []
assert ex.redo() and ex._trie is None and ex.suggest("z", 5) == ["zebra"]
expect(ValueError, ex.suggest, "", -1)


class NaiveEditor:
    """Independent implementation straight from the problem statement, sharing no code with
    TextBuffer: string slicing, whole-buffer snapshots for undo/redo, a linear scan for suggest."""

    def __init__(self, text: str = "") -> None:
        self._text = text
        self._undo_stack: list[str] = []
        self._redo_stack: list[str] = []

    def text(self) -> str:
        return self._text

    def insert(self, pos: int, text: str) -> None:
        if not 0 <= pos <= len(self._text):
            raise IndexError("bad insert position")
        if text:
            self._undo_stack.append(self._text)
            self._redo_stack.clear()
        self._text = self._text[:pos] + text + self._text[pos:]

    def delete(self, start: int, end: int) -> str:
        if not 0 <= start <= end <= len(self._text):
            raise IndexError("bad delete range")
        removed = self._text[start:end]
        if removed:
            self._undo_stack.append(self._text)
            self._redo_stack.clear()
        self._text = self._text[:start] + self._text[end:]
        return removed

    def read(self, start: int, end: int) -> str:
        if not 0 <= start <= end <= len(self._text):
            raise IndexError("bad read range")
        return self._text[start:end]

    def undo(self) -> bool:
        if not self._undo_stack:
            return False
        self._redo_stack.append(self._text)
        self._text = self._undo_stack.pop()
        return True

    def redo(self) -> bool:
        if not self._redo_stack:
            return False
        self._undo_stack.append(self._text)
        self._text = self._redo_stack.pop()
        return True

    def suggest(self, prefix: str, k: int):
        if k < 0:
            raise ValueError("k must be >= 0")
        words = re.findall(r"[A-Za-z]+", self._text)
        counts = Counter(words)
        candidates = [w for w in set(words) if w.startswith(prefix)]
        candidates.sort(key=lambda w: (-counts[w], w))
        return candidates[:k]


def random_trial_1_3(seed, num_ops=60, max_len=12):
    rng = random.Random(seed)
    main = TextBuffer("")
    naive = NaiveEditor("")
    n_undo = n_redo = n_undo_empty = n_suggest = n_tie = n_noop = n_dropped_redo = 0
    for _ in range(num_ops):
        n = len(main.text())
        choice = rng.random()
        if choice < 0.35 or n == 0:
            pos = rng.randint(0, n)
            text = "".join(rng.choice("abAB ") for _ in range(rng.randint(1, 4))) if n < max_len else ""
            n_noop += not text
            n_dropped_redo += bool(text) and bool(naive._redo_stack)
            main.insert(pos, text)
            naive.insert(pos, text)
        elif choice < 0.55:
            start = rng.randint(0, n)
            end = rng.randint(start, n)
            n_noop += start == end
            n_dropped_redo += start != end and bool(naive._redo_stack)
            assert main.delete(start, end) == naive.delete(start, end)
        elif choice < 0.65:
            start = rng.randint(0, n)
            end = rng.randint(start, n)
            assert main.read(start, end) == naive.read(start, end)
        elif choice < 0.8:
            ok1, ok2 = main.undo(), naive.undo()
            assert ok1 == ok2
            n_undo += 1
            n_undo_empty += not ok1
        elif choice < 0.9:
            ok1, ok2 = main.redo(), naive.redo()
            assert ok1 == ok2
            n_redo += 1
        else:
            prefix = rng.choice(["", "a", "A", "b", "ab", "Ba"])
            k = rng.randint(0, 4)
            s1, s2 = main.suggest(prefix, k), naive.suggest(prefix, k)
            assert s1 == s2, (prefix, k, s1, s2, main.text())
            n_suggest += 1
            counts = Counter(re.findall(r"[A-Za-z]+", main.text()))
            vals = [counts[w] for w in s1]
            n_tie += any(vals[i] == vals[i + 1] for i in range(len(vals) - 1))
        assert main.text() == naive.text()
    # drain the undo history completely -- exercises "undo when there is nothing left to undo"
    while True:
        ok1, ok2 = main.undo(), naive.undo()
        assert ok1 == ok2
        if not ok1:
            break
        n_undo += 1
        assert main.text() == naive.text()
    n_undo_empty += 1
    return n_undo, n_redo, n_undo_empty, n_suggest, n_tie, n_noop, n_dropped_redo


totals = [0] * 7
for seed in range(400):
    totals = [t + x for t, x in zip(totals, random_trial_1_3(seed))]
n_undo, n_redo, n_undo_empty, n_suggest, n_tie, n_noop, n_dropped_redo = totals
print(f"400 trials cross-validated against NaiveEditor: {n_undo} undos ({n_undo_empty} on an empty "
      f"stack), {n_redo} redos, {n_suggest} suggest() calls ({n_tie} with a tie), {n_noop} no-ops, "
      f"{n_dropped_redo} edits that discarded a pending redo")
assert n_undo > 500 and n_undo_empty == 400 and n_redo > 200 and n_suggest > 500 and n_tie > 50
assert n_noop > 200 and n_dropped_redo > 200
```

```python
random.seed(0)   # position generation draws from the global RNG; fix it once for reproducible output

a, b = CRDTDoc("A"), CRDTDoc("B")
op_h = a.local_insert(0, "H")
op_i = b.local_insert(0, "i")
a.apply(op_i)
b.apply(op_h)
assert a.text() == b.text()
print("concurrent root inserts converge to", repr(a.text()))

# an insert anchored on a concurrently deleted character keeps its place
a2, b2 = CRDTDoc("A"), CRDTDoc("B")
for ch in "abc":
    op = a2.local_insert(len(a2.text()), ch)
    b2.apply(op)
del_op = a2.local_delete(1)                 # a2 deletes 'b'
ins_op = b2.local_insert(2, "Y")            # concurrently, b2 inserts right after 'b' on its own view
assert b2.text() == "abYc"
b2.apply(del_op)
a2.apply(ins_op)
assert a2.text() == b2.text() == "aYc"

# a deletion overtaking its own character: c3 hears of it before the insert that creates it
a3, b3, c3 = CRDTDoc("A"), CRDTDoc("B"), CRDTDoc("C")
ins_op = a3.local_insert(0, "z")
b3.apply(ins_op)
del_op = b3.local_delete(0)
c3.apply(del_op)
c3.apply(ins_op)
a3.apply(del_op)
assert a3.text() == b3.text() == c3.text() == ""

# idempotency: replaying an already-seen operation changes nothing
a4 = CRDTDoc("A")
a4.apply(a4.local_insert(0, "w"))
assert a4.text() == "w"
del_op = a4.local_delete(0)
a4.apply(del_op)
a4.apply(del_op)
assert a4.text() == ""
expect(ValueError, a4.local_insert, 0, "ab")   # one character per operation
expect(IndexError, a4.local_delete, 0)         # nothing visible left to delete
print("deterministic scenarios OK")


def random_trial_4(seed, n_replicas=3, rounds=40, dup_chance=0.3):
    """Random local edits on several replicas, delivered over per-pair FIFO channels that may lag
    arbitrarily far behind and may deliver the same operation twice."""
    rng = random.Random(seed)
    reps = [CRDTDoc(chr(ord("A") + i)) for i in range(n_replicas)]
    queue = {(i, j): [] for i in range(n_replicas) for j in range(n_replicas) if i != j}
    seen = [set() for _ in reps]              # applied insert ids, used only by the counters below
    stats = dict(ins=0, dele=0, dup=0, late_delete=0, races=0)
    for _ in range(rounds):
        stats["races"] += sum(1 for q in queue.values() if q) >= 2
        for i, rep in enumerate(reps):
            if rng.random() < 0.5:
                continue
            n = len(rep.text())
            if n == 0 or rng.random() < 0.6:
                index, ch = rng.randint(0, n), rng.choice("abc")
                op = rep.local_insert(index, ch)
                assert rep.text()[index] == ch        # warning: a local edit lands where it was asked to
                seen[i].add(op[1].char_id)
                stats["ins"] += 1
            else:
                index, before = rng.randint(0, n - 1), rep.text()
                op = rep.local_delete(index)
                assert rep.text() == before[:index] + before[index + 1:]   # exactly that character
                stats["dele"] += 1
            for j in range(n_replicas):
                if j != i:
                    queue[(i, j)].append(op)
        for (i, j), q in queue.items():
            if not q or rng.random() < 0.5:
                continue
            k = rng.randint(1, len(q))
            for op in q[:k]:
                if op[0] == "insert":
                    seen[j].add(op[1].char_id)
                elif op[1] not in seen[j]:
                    stats["late_delete"] += 1         # this deletion overtook its own character
                reps[j].apply(op)
                if rng.random() < dup_chance:
                    reps[j].apply(op)
                    stats["dup"] += 1
            del q[:k]
    for (i, j), q in queue.items():
        for op in q:
            reps[j].apply(op)
    return [r.text() for r in reps], stats


totals = dict(ins=0, dele=0, dup=0, late_delete=0, races=0)
for seed in range(400):
    texts, stats = random_trial_4(seed)
    assert len(set(texts)) == 1, (seed, texts)
    for key in totals:
        totals[key] += stats[key]
print("400 randomized 3-replica interleavings converged; {ins} inserts, {dele} deletes, {dup} repeat "
      "deliveries, {late_delete} deletions overtaking their own character, {races} rounds with two or "
      "more channels behind".format(**totals))
assert totals["ins"] > 10000 and totals["dele"] > 5000 and totals["dup"] > 8000
assert totals["late_delete"] > 150 and totals["races"] > 8000
```

</details>

</details>
