# Resumable Iterators (1D, 2D, Arbitrary Depth)

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding | ★★★☆☆ | Medium | SWE | iterator, oop-design, state | 6 parts |
<!-- meta:end -->

## Problem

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

### Part 1 — Abstract interface

Define `ResumableIterator`, an abstract base class that every iterator below inherits from, declaring
`__iter__`, `__next__`, `get_state`, and `set_state` as abstract methods with the contract above.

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

### Part 2 — Tests first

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

```py
def check_resumable(make_iterator: Callable[[], ResumableIterator], expected: list) -> None:
    """Raises if the iterators make_iterator() builds break the contract on the data that yields expected."""
```

Example:

```text
expected = [4, 7, 9]
saved states: s0 (before 4), s1 (after 4), s2 (after 7), s3 (after 9)

fresh iterator, set_state(s1):  next -> 7, next -> 9, next -> StopIteration
fresh iterator, set_state(s3):  next -> StopIteration
```

An iterator that remembers it has run dry and does not forget that in `set_state` passes step 2 and
fails step 3.

### Part 3 — 1D list

`items` is a plain Python list of any length, possibly empty. Implement `ResumableListIterator(items)`;
it produces `items[0], items[1], ...` in order.

```py
class ResumableListIterator(ResumableIterator):
    def __init__(self, items: list) -> None:
        """items may be empty."""
```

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

### Part 4 — Lines of a file

Implement `ResumableFileIterator(path)`. It produces the lines of the UTF-8 text file at `path`, one
per call, as `str`s that keep their trailing `"\n"` (the last line has none if the file does not end
with a newline). Lines are separated by `"\n"` only. A state is `(offset,)`, where `offset` is the number
of bytes from the start of the file to the start of the next line; once no line remains it is `(size,)`
for a file of `size` bytes. A state is canonical if `offset` is `0` or `size`, or lies between the two
and the byte just before it is `"\n"`. The iterator keeps the file open between calls and has a
`close()` method. Changing the file after constructing the iterator is outside the contract.

```py
class ResumableFileIterator(ResumableIterator):
    def __init__(self, path: str) -> None:
        """path names a UTF-8 text file."""

    def close(self) -> None: ...
```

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

### Part 5 — 2D list (matrix)

`items` is a list of lists (*rows*); any row may be empty, including the first, the last, or all of
them. Implement `Resumable2DIterator(items)`; it produces the elements of `items[0]`, then `items[1]`,
and so on, skipping every empty row.

```py
class Resumable2DIterator(ResumableIterator):
    def __init__(self, items: list) -> None:
        """items is a list of lists; a row may be empty."""
```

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

### Part 6 — nested lists of arbitrary depth

`items` is nested `depth` levels deep ($\text{depth} = d \ge 1$): whatever `depth` indexing steps reach
is an item, even if it is itself a list. A list at any level may be empty. Implement
`ResumableNestedIterator(items, depth)`; with `depth=1` or `depth=2` it behaves exactly like Part 3's or
Part 5's iterator.

```py
class ResumableNestedIterator(ResumableIterator):
    def __init__(self, items: list, depth: int) -> None:
        """items is nested depth levels deep, depth >= 1; a list at any level may be empty."""
```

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

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming first: whether a state has to survive a JSON round trip and whether `set_state` must
reject states that `get_state` could never return (both assumed here), and, for the file, whether lines
come back as text or bytes and what ends a line (assumed: UTF-8 text, `"\n"` only).

### Part 1

The base class carries no logic, only the contract; the type check is shared by all the iterators.

**`_check_int_tuple`** raises the contract's `TypeError` unless the state is a tuple or a list of the right length
whose elements are all `int`s. `bool` has to be excluded explicitly, because it is a subclass of `int`
(`isinstance(True, int)` is `True`); a list is accepted and turned into a tuple, because a state that went through
JSON comes back as a list.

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

### Part 2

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

### Part 3

One index, advanced by one on every call; `len(items)` is the exhausted state.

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

### Part 4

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

### Part 5

Two indices, `_outer` and `_inner`. `_skip_empty` runs at construction and after every `__next__`, so the
pair is always canonical and `get_state` just reads it off. Skipping lazily at the start of `__next__`
instead would leave `(0, 2)` behind after the 2 in the Part 5 example, a state `set_state` must reject.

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

### Part 6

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

**Cost.** A full pass does $O(N + M)$ work in total for $N$ items and $M$ lists entered on the way (every list
reached by fewer than `depth` indexing steps), because `_advance` pushes and pops each of them once; a single
`__next__` can still cost $O(M)$ when it has to skip a long run of empty lists. `get_state` and `set_state` cost
$O(\text{depth})$, and the iterator keeps $O(\text{depth})$ extra state however many items there are. Flattening
into one list and reusing Part 3 is simpler, but costs $O(N)$ memory, and its state, a single flat position, is not
the index tuple the contract asks for.

### Follow-ups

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

<details>
<summary>Checks (runnable)</summary>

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
