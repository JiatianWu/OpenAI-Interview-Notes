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

缓冲区用 Python 的字符 `list` 表示，而不是 `str`。`insert` 和 `delete` 都靠切片赋值来移动字符，复杂度都是 $O(n)$，$`n`$ 是需要移动的字符数。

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

The buffer is a Python `list` of characters, not a `str`; slice assignment does the shifting for both
`insert` and `delete`, each $O(n)$ in the number of characters that move.

</details>

### Part 2

直接在 `TextBuffer` 类内演进：在 `__init__` 中增加 `_undo` 和 `_redo` 两个栈，并把底层修改抽成 `_raw_insert` 与 `_raw_delete`。对外方法 `insert` 和 `delete` 调用它们，并把非空编辑压入 `_undo`（同时清空 `_redo`）；`undo` 和 `redo` 通过 `_raw_insert`/`_raw_delete` 重放，因此撤销与重做本身永远不会被记录下来。

```py
class TextBuffer:
    def __init__(self, text: str = "") -> None:
        self._chars = list(text)
        self._undo: list[tuple[str, int, str]] = []
        self._redo: list[tuple[str, int, str]] = []

    # __len__, text, read unchanged from Part 1

    def _raw_insert(self, pos: int, text: str) -> None:
        if not 0 <= pos <= len(self):
            raise IndexError(f"insert position {pos} out of range for length {len(self)}")
        self._chars[pos:pos] = text

    def _raw_delete(self, start: int, end: int) -> str:
        if not 0 <= start <= end <= len(self):
            raise IndexError(f"delete range [{start}, {end}) out of range for length {len(self)}")
        removed = "".join(self._chars[start:end])
        del self._chars[start:end]
        return removed

    def insert(self, pos: int, text: str) -> None:
        self._raw_insert(pos, text)
        if text:  # warning: an empty insert changes nothing, so it is not recorded
            self._undo.append(("insert", pos, text))
            self._redo.clear()  # a new edit discards the pending redos

    def delete(self, start: int, end: int) -> str:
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

Evolve `TextBuffer` in place: add `_undo` and `_redo` stacks to `__init__` and split the raw buffer
mutations into `_raw_insert` and `_raw_delete`. Public `insert` and `delete` delegate to them and push
non-empty edits onto `_undo` (clearing `_redo`); `undo` and `redo` replay through
`_raw_insert`/`_raw_delete`, so reversing an edit is never itself recorded.

</details>

### Part 3

`TextBuffer` 在 `self._trie` 中维护一棵懒重建的 trie：只要文本发生实际改动，`_raw_insert` 和 `_raw_delete` 就把 `self._trie` 置为 `None`（脏标记）——这几行代码既自动与 `undo`/`redo` 保持同步，又天然处理了编辑导致的单词分裂与合并，避免容易写错的增量维护。`suggest` 仅在 `self._trie is None` 时对当前文本分词、用 `Counter` 计数并重建一次 trie（缓冲区长 $n$ 时为 $O(n)$）；连续多次查询直接复用缓存，走到 `prefix` 对应节点（$`O(\lvert \text{prefix} \rvert)`$）、深搜收集子树并排序 $m$ 个候选词，只需 $O(m \log m)$。下面是合并 Part 1–3 的完整可运行 `TextBuffer` 实现。

```python
import re
from collections import Counter

WORD_RE = re.compile(r"[A-Za-z]+")


class _TrieNode:
    def __init__(self) -> None:
        self.children: dict[str, "_TrieNode"] = {}
        self.count = 0  # warning: 0 unless this node ends a word that occurs in the buffer


def _build_trie(word_counts: Counter) -> _TrieNode:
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
        if not 0 <= pos <= len(self):
            raise IndexError(f"insert position {pos} out of range for length {len(self)}")
        self._chars[pos:pos] = text  # we insert by slice assignment, no separate loop
        if text:
            self._trie = None  # invalidate cached trie on any real mutation (including undo/redo)

    def _raw_delete(self, start: int, end: int) -> str:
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

`TextBuffer` keeps a lazily built trie in `self._trie`, invalidated (`self._trie = None`) inside
`_raw_insert` and `_raw_delete` whenever the text actually changes — which automatically stays in sync
with `undo`/`redo` and handles words splitting or merging across edit boundaries without error-prone
incremental trie surgery. When `self._trie` is `None`, `suggest` tokenizes the current text, counts with
`Counter`, and builds the trie once ($O(n)$ for a buffer of $n$ characters); consecutive queries without
edits reuse the cached trie directly, walking to the prefix node ($`O(\lvert \text{prefix} \rvert)`$),
collecting its subtree, and sorting the $m$ matches in $O(m \log m)$. Below is the complete, runnable
`TextBuffer` combining Parts 1–3.

</details>

### Part 4

每个字符都带有一个绝对的、自包含（self-contained）位置，核心设计如下：

- **分数位置与唯一标识**：位置是一个 `Fraction`，在字符被输入的那一刻严格落在左右两个可见邻居的位置之间（0 和 1 是文档固定的两端），并附带 `(site_id, 本地计数器)` 以保证全局唯一。
- **状态化简为两个集合**：位置从不引用别的操作（不同于 RGA、WOOT 等用 id 指明左邻居的方案），因此一个副本的全部状态就是两个集合——已应用的插入操作，以及在任意副本上被删除的字符 id。
- **与到达顺序无关**：`text()` 将插入集合按 `(pos, site, seq)` 排序并隐藏已删除的 id，结果只取决于已应用操作的*集合*，与到达顺序无关——重复送达的操作，或者早于对应插入操作到达的删除操作，最终都会收敛到同一份文档。
- **随机选点保留空隙**：在相邻空隙里取**随机**点而不是中点，这样两个副本同时填充同一空隙时会得到不同位置，之后再往这两个字符之间插入仍有空间。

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

两个副本只要应用过同一组操作，它们的两个集合就相同，排序的条目和隐藏的 id 也都相同：不管操作是怎样送达的，两份文档都一致。在上面例子的一次运行中，两个副本都收敛到 `text() == "iH"`。

<details>
<summary>English Original</summary>

Every character gets an absolute, self-contained position: a `Fraction` strictly between the positions
of its two visible neighbours at the moment it is typed (0 and 1 are the document's fixed ends), tagged
with `(site_id, a local counter)` to make it unique. A position never refers to another operation —
unlike a scheme naming a left neighbour by id (RGA, WOOT) — so a replica's entire state is two sets:
the inserts it has applied, and the ids of characters deleted anywhere. `text()` sorts the first by
`(pos, site, seq)` and hides the second, so it depends on the *set* of operations applied and not on
their arrival order: a repeated delivery, or a deletion overtaking its own character, lands on the same
document. The point in the gap is **random** rather than its midpoint, so two replicas filling the same
gap get different positions and a later insert between those two characters still has room.

Two replicas that have applied the same operations hold the same two sets, so they sort the same
entries and hide the same ids: the documents agree whatever the deliveries did. One run of the example
above converges both replicas to `text() == "iH"`.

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
