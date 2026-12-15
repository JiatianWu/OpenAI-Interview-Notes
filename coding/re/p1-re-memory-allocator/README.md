# Memory Allocator

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★★★★☆ | Medium | SWE · MLE · RE | data-structure, intervals, best-fit, sorted-index | 2 parts / 75 min | Phone screen |
<!-- meta:end -->

## Problem

An address space of `capacity` bytes is the integer range `[0, capacity)`; every address in it is, at
any moment, either allocated or free. A *block* is a maximal contiguous range of addresses that is
entirely allocated or entirely free. Because `free` always merges a newly released block with a
touching free block, two free blocks are never adjacent to each other. The allocator remembers the size
of every block it hands out, so `free` takes only an address. Implement the following two parts in
Python. Also write your own tests for the classes, and be ready to explain how you would design them.

### Part 1 — First fit, linear scan

```py
class MemoryAllocator:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

`__init__(capacity)` starts with the whole address space free. Raises `ValueError` if `capacity <= 0`.

`allocate(size)` creates a new allocated block of `size` bytes, placed by *first fit*: among the free
blocks of size at least `size`, it uses the one with the lowest start address, taking `size` bytes from
its low end — if that free block is larger than `size`, the remaining bytes stay free, now starting at
`address + size` — and returns the new block's start address. Raises `ValueError` if `size <= 0`, and
`MemoryError` if no free block of size at least `size` exists.

`free(address)` releases the allocated block that starts at `address`. The released bytes become free
and merge with a touching free block on the left, on the right, or both. Raises `ValueError` if
`address` is not the start of a currently allocated block — one condition that covers an address
`allocate` never returned and a second `free` of the same address.

Example, `capacity = 25`:

```text
allocate(5) -> 0, allocate(5) -> 5, allocate(5) -> 10, allocate(5) -> 15, allocate(5) -> 20   (fully allocated)

free(5)    # both neighbours allocated                            -> free: [5, 10)
free(10)   # [5, 10) touches at address 10                        -> free: [5, 15)
free(20)   # no neighbour on either side is free                  -> free: [5, 15), [20, 25)
free(15)   # touches [5, 15) on the left AND [20, 25) on the right -> free: [5, 25)
free(0)    # touches [5, 25) on the right                         -> free: [0, 25)
```

### Part 2 — Best fit with two ordered indexes

Implement `BestFitAllocator`, with the same constructor, methods and errors as `MemoryAllocator`,
except that `allocate(size)` places by *best fit*: among the free blocks of size at least `size`, it
uses the one with the smallest size, and among those of equal size the one with the lowest start
address. As before, the new block takes the low end of the free block it comes from.

Both `allocate` and `free` must find the blocks they touch in $O(\log n)$, where $n$ is the number of
free blocks: keep the free blocks in two ordered indexes, one by start address and one by the pair
`(size, start)`, and keep the two in step on every change. Across the whole call sequence there are at
most $2 \times 10^5$ calls to `allocate` and `free` combined, and `capacity` can be as large as
$10^9$. Then state the time and space complexity of each operation for the containers you chose.

```py
class BestFitAllocator:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

Example: `capacity = 30`; four calls `allocate(12), allocate(3), allocate(6), allocate(9)` return
`0, 12, 15, 21`; then `free(0)` and `free(15)` each merge with nothing, since their neighbours (at
address 12 and address 21) are still allocated, leaving two free blocks, `[0, 12)` and `[15, 21)`. Now
`allocate(5)` returns `15`, the tighter fit, where first fit returns `0`; the free blocks are then
`[0, 12)` and `[20, 21)`, and `allocate(1)` returns `20`.

Example with a tie: `capacity = 20`; five calls `allocate(4)` return `0, 4, 8, 12, 16`; then `free(4)`
and `free(12)` leave `[4, 8)` and `[12, 16)`, both of size 4. `allocate(3)` returns `4`, the lower
address; the free blocks are then `[7, 8)` and `[12, 16)`, so a second `allocate(3)` returns `12`.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming with the interviewer before coding: how a failed `allocate` and a bad `free` are
reported (assumed here: `MemoryError` and `ValueError`), how best fit breaks ties (assumed here: the
lowest address), and whether a third-party sorted container such as `sortedcontainers` may be used —
some interviewers forbid libraries, so the code below uses only the standard library.

### Part 1

**Free list.** Keep the free blocks in `gaps`, a plain list of `[start, size]` pairs sorted by start address; it is
not called `free`, because an attribute `self.free` would shadow the `free` method. The `allocated` map is both the
validation and the memory of sizes: `address` is a legal argument of `free` exactly when it is a key of `allocated`,
and the value is the number of bytes to release.

**`allocate(size)`** scans `gaps` left to right and stops at the first block of sufficient size, which is first fit
by construction. A block of exactly `size` bytes is deleted; a larger one keeps its remaining bytes free as
`[start + size, gap_size - size]`.

**`free(address)`** pops the block's size from `allocated`, then:

1. Find `i`, the index of the first gap that starts after `address`. The gaps are sorted and disjoint, and no gap
   starts inside the released block `[address, address + size)`, which is allocated. So a left neighbour, which
   would end at `address`, can only be `gaps[i - 1]`, and a right neighbour, which would start at
   `address + size`, can only be `gaps[i]`.
2. Insert `[address, size]` at `i`.
3. If the right neighbour, now `gaps[i + 1]`, touches, merge it in. Popping index `i + 1` leaves the new block at
   index `i`, which is why the right merge comes first.
4. If the left neighbour `gaps[i - 1]` touches, merge the block at `i` into it.

The two checks cover all four cases: no merge, left only, right only, both. The example of the statement, with the
gaps written as `[start, size]`:

```text
free(5)    i = 0   neither neighbour touches                      gaps: [5, 5]
free(10)   i = 1   the left one [5, 5] touches                    gaps: [5, 10]
free(20)   i = 1   neither neighbour touches                      gaps: [5, 10], [20, 5]
free(15)   i = 1   both touch: right [20, 5], then left [5, 10]   gaps: [5, 20]
free(0)    i = 0   the right one [5, 20] touches                  gaps: [0, 25]
```

```python
class MemoryAllocator:
    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.gaps = [[0, capacity]]  # [start, size] of each free block, sorted by start
        # warning: not self.free, it would shadow the free() method below
        self.allocated = {}  # address -> size, which also validates free()

    def allocate(self, size: int) -> int:
        """Allocates size bytes from the lowest-address free block that fits (first fit) and returns
        its start address. Raises ValueError if size <= 0, or MemoryError if no block fits."""
        if size <= 0:
            raise ValueError("size must be positive")
        # we scan from the left, so the first block with enough room wins (first fit)
        for i, (start, gap_size) in enumerate(self.gaps):
            if gap_size >= size:
                if gap_size == size:
                    del self.gaps[i]
                else:  # the rest of the block stays free
                    self.gaps[i] = [start + size, gap_size - size]
                self.allocated[start] = size
                return start
        raise MemoryError(f"no free block of size >= {size}")

    def free(self, address: int) -> None:
        """Releases the allocated block starting at address and merges it with any touching free
        blocks. Raises ValueError if address is not the start of a currently allocated block."""
        # one check covers an unknown address and a double free
        if address not in self.allocated:
            raise ValueError(f"invalid free({address})")
        size = self.allocated.pop(address)
        # first we find i, the first gap starting after address
        # so gaps[i - 1] is the only possible left neighbour and gaps[i] the only possible right one
        i = 0
        while i < len(self.gaps) and self.gaps[i][0] < address:
            i += 1
        # insert first, then merge right (keeps index i valid) and merge left
        self.gaps.insert(i, [address, size])
        if i + 1 < len(self.gaps) and self.gaps[i][0] + self.gaps[i][1] == self.gaps[i + 1][0]:
            self.gaps[i][1] += self.gaps.pop(i + 1)[1]
        if i > 0 and self.gaps[i - 1][0] + self.gaps[i - 1][1] == self.gaps[i][0]:
            self.gaps[i - 1][1] += self.gaps.pop(i)[1]
```

Both operations cost $O(n)$ time, $n$ the count of free blocks: the scan itself, and — because blocks
live in a plain list — `list.insert`, `list.pop` and `del`, which shift every later element.

### Part 2

**The idea.** The two operations ask two different questions, and each becomes one binary search in a list sorted
the right way. Neither order answers the other question (the size order has discarded which blocks are adjacent),
so we keep both: `by_start` holds every free block as `(start, size)` and `by_size` the same blocks as
`(size, start)`, each sorted the way Python compares tuples, first element first.

**`allocate(size)`** wants the smallest sufficient size and, among equal sizes, the lowest address. Addresses are at
least 0, so in `by_size` every block of size at least `size` sorts at or after `(size, 0)` and every smaller block
before it. The first pair at or after `(size, 0)`, which `bisect_left` finds, is therefore the smallest sufficient
block, and among blocks of that size the one with the lowest address: the tie-break costs no extra code. If the
block is larger than `size`, its rest goes back as the free block `(start + size, block_size - size)`.

**`free(address)`** wants the free blocks that end at `address` and that start at `address + size`. No free block
starts inside the released block, so in `by_start` they can only be the two pairs on either side of the slot where
`(address, 0)` would go, which `bisect_left` returns as `i`: `left = by_start[i - 1]` and `right = by_start[i]`.
Both are read before anything is removed, because a removal shifts the positions in `by_start`. A left neighbour
that touches moves the start of the merged block down, a right neighbour that touches only adds its size, and the
merged block is added once at the end.

**Keeping the indexes in step.** Blocks appear and disappear only in `_add` and `_remove`, which update both lists
together, so the indexes cannot drift apart.

The examples of the statement:

```text
capacity 30, free [0, 12) and [15, 21)                 by_size [(6, 15), (12, 0)]
allocate(5)   bisect_left -> 0: (6, 15)   returns 15   by_size [(1, 20), (12, 0)]
allocate(1)   bisect_left -> 0: (1, 20)   returns 20   by_size [(12, 0)]

capacity 20, free [4, 8) and [12, 16)                  by_size [(4, 4), (4, 12)]
allocate(3)   bisect_left -> 0: (4, 4)    returns 4    by_size [(1, 7), (4, 12)]
allocate(3)   bisect_left -> 1: (4, 12)   returns 12   by_size [(1, 7), (1, 15)]
```

In the Part 1 example, `free(15)` finds `by_start = [(5, 10), (20, 5)]` and `i = 1`, so `left = (5, 10)` and
`right = (20, 5)`; both touch, both are removed, and `(5, 20)` is added.

```python
import bisect

# we keep every free block in two symmetric sorted indexes over the same set of blocks:
# by_start, by (start, size), so free() finds the left and right neighbours with one bisect
# by_size, by (size, start), so allocate() finds the best fit with one bisect
# (size, 0) sorts before every block of that size, since addresses are >= 0,
# so the first pair at or after it is the smallest sufficient size and, among equals, the lowest address


class BestFitAllocator:
    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.by_start: list[tuple[int, int]] = []  # (start, size) of every free block, sorted
        self.by_size: list[tuple[int, int]] = []   # (size, start) of every free block, sorted
        self.allocated: dict[int, int] = {}        # address -> size, which also validates free()
        self._add(0, capacity)

    # every change to the free blocks goes through _add and _remove, so the two indexes stay in step
    def _add(self, start: int, size: int) -> None:
        """Inserts free block [start, start + size) into both by_start and by_size indexes."""
        bisect.insort(self.by_start, (start, size))  # warning: O(log n) to find the slot, O(n) to shift the list
        bisect.insort(self.by_size, (size, start))

    def _remove(self, start: int, size: int) -> None:
        """Removes existing free block [start, start + size) from both by_start and by_size indexes."""
        del self.by_start[bisect.bisect_left(self.by_start, (start, size))]
        del self.by_size[bisect.bisect_left(self.by_size, (size, start))]

    def allocate(self, size: int) -> int:
        """Allocates size bytes from the smallest fitting free block (lowest address on ties) and
        returns its start address. Raises ValueError if size <= 0, or MemoryError if none fits."""
        if size <= 0:
            raise ValueError("size must be positive")
        i = bisect.bisect_left(self.by_size, (size, 0))
        if i == len(self.by_size):
            raise MemoryError(f"no free block of size >= {size}")
        block_size, start = self.by_size[i]
        self._remove(start, block_size)
        if block_size > size:  # the rest of the block stays free
            self._add(start + size, block_size - size)
        self.allocated[start] = size
        return start

    def free(self, address: int) -> None:
        """Releases the allocated block starting at address and merges it with any touching free
        blocks. Raises ValueError if address is not the start of a currently allocated block."""
        if address not in self.allocated:
            raise ValueError(f"invalid free({address})")
        size = self.allocated.pop(address)
        # first we find the neighbours: by_start[i - 1] is the only possible left one, by_start[i] the only right one
        i = bisect.bisect_left(self.by_start, (address, 0))
        # warning: read both before removing anything, a removal shifts the positions in by_start
        left = self.by_start[i - 1] if i > 0 else None
        right = self.by_start[i] if i < len(self.by_start) else None
        # then we merge, so a left merge moves the start down and a right merge only adds size
        start, total = address, size
        if left is not None and left[0] + left[1] == address:
            start, total = left[0], total + left[1]
            self._remove(*left)
        if right is not None and address + size == right[0]:
            total += right[1]
            self._remove(*right)
        self._add(start, total)
```

**Complexity.** `bisect_left` finds a position in $O(\log n)$, so the *search* in both operations is
$O(\log n)$. A Python list is an array, though: `insort` and `del` at that position shift every later
element, so each update is $O(n)$ in the worst case — a fast memory move in practice, well within
budget for $2 \times 10^5$ calls, but not $O(\log n)$. Each call makes at most two removals and one
insertion per index. With `sortedcontainers.SortedList` in place of both lists (`add` and `remove` in
place of `insort` and `del`), updates drop to amortized $O(\log n)$; a balanced binary search tree gives
worst-case $O(\log n)$. Space is $O(n + m)$ for $n$ free and $m$ allocated blocks.

**`SortedList` version** (amortized $O(\log n)$ lookup and update): if the interviewer allows the
third-party `sortedcontainers` package, swap the two plain lists for `SortedList` — `_add`, `_remove`,
and the two `bisect_left` calls stay almost identical while every operation runs in amortized $O(\log n)$.

```py
from sortedcontainers import SortedList


class BestFitAllocator:
    """Two-index best-fit allocator backed by SortedList: amortized O(log n) allocate and free."""

    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.by_start = SortedList()         # (start, size) of every free block
        self.by_size = SortedList()          # (size, start) of every free block
        self.allocated: dict[int, int] = {}  # address -> size, which also validates free()
        self._add(0, capacity)

    def _add(self, start: int, size: int) -> None:
        """Inserts free block [start, start + size) into both by_start and by_size indexes."""
        self.by_start.add((start, size))     # amortized O(log n)
        self.by_size.add((size, start))

    def _remove(self, start: int, size: int) -> None:
        """Removes existing free block [start, start + size) from both by_start and by_size indexes."""
        self.by_start.remove((start, size))  # amortized O(log n)
        self.by_size.remove((size, start))

    def allocate(self, size: int) -> int:
        """Allocates size bytes from the smallest fitting free block (lowest address on ties) and
        returns its start address. Raises ValueError if size <= 0, or MemoryError if none fits."""
        if size <= 0:
            raise ValueError("size must be positive")
        i = self.by_size.bisect_left((size, 0))
        if i == len(self.by_size):
            raise MemoryError(f"no free block of size >= {size}")
        block_size, start = self.by_size[i]
        self._remove(start, block_size)
        if block_size > size:
            self._add(start + size, block_size - size)
        self.allocated[start] = size
        return start

    def free(self, address: int) -> None:
        """Releases the allocated block starting at address and merges it with any touching free
        blocks. Raises ValueError if address is not the start of a currently allocated block."""
        if address not in self.allocated:
            raise ValueError(f"invalid free({address})")
        size = self.allocated.pop(address)
        i = self.by_start.bisect_left((address, 0))
        left = self.by_start[i - 1] if i > 0 else None
        right = self.by_start[i] if i < len(self.by_start) else None
        start, total = address, size
        if left is not None and left[0] + left[1] == address:
            start, total = left[0], total + left[1]
            self._remove(*left)
        if right is not None and address + size == right[0]:
            total += right[1]
            self._remove(*right)
        self._add(start, total)
```

**Extension: first fit in $O(\log n)$.** First fit asks for the lowest address whose size is at least
`size`, which neither index answers without a scan. One balanced tree ordered by start address can,
if every node also stores the largest block size in its subtree: walk down from the root, go left
whenever the left subtree's maximum is at least `size` (every address there is smaller), else take the
current node if it is big enough, else go right — one step per level. Rotations or treap
`split`/`merge` must recompute that maximum from the children. This is far more code than a phone
screen allows, so it is a discussion point, not something to write.

### Follow-ups

- **Best fit vs first fit.** Best fit leaves the smallest possible remainder, which is often a sliver
  too small for any later request; first fit leaves larger remainders but piles fragments at low
  addresses.
- **Why not a heap for best fit?** A min-heap by size only exposes the *globally smallest* free block,
  not the smallest block of size `>= size` (no `lower_bound`), so `allocate` would have to pop and re-push
  every smaller fragment ($O(n \log n)$ worst case). Moreover, merging in `free` must remove arbitrary
  neighbours from the middle of the heap ($O(n)$ linear search; lazy deletion avoids that scan, yet still
  cannot fix `allocate`). By contrast, a max-heap with lazy deletion works well in amortized $O(\log n)$
  for *worst fit* (always taking the largest free block).
- **Stress test.** Fill memory with random sizes, free the blocks in a random order, and compare with a
  byte-array simulation after every call; random-order frees reach all four merge cases.
- **Test design.** One test per merge case, the error paths (zero size, interior address, double free,
  out of memory), invariants after every call (no two free blocks touch, free plus allocated bytes equal
  `capacity`, both indexes hold the same blocks), and a randomized comparison with a brute force.
- **Linked list or interval tree.** If every block, free or allocated, is a node of an address-ordered
  doubly linked list and `allocate` hands out the node, `free` merges with its two neighbours in
  $O(1)$; an interval tree over the free ranges finds neighbours in $O(\log n)$.
- **Thread safety.** One lock around the whole allocator is the simplest correct option.
- **Where the size lives.** A real allocator keeps it in a header just before the returned address, so
  `free(address)` finds it with one read; the `allocated` map plays that role here.

<details>
<summary>Checks (runnable)</summary>

```python
import random


def free_blocks(impl):
    """(start, size) of every free block, in address order. Works for both implementations."""
    if hasattr(impl, "gaps"):
        return [tuple(g) for g in impl.gaps]
    blocks = list(impl.by_start)
    # the two indexes must hold the same blocks
    assert sorted((size, s) for s, size in blocks) == impl.by_size
    return blocks


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


for cls in (MemoryAllocator, BestFitAllocator):
    a = cls(25)
    assert [a.allocate(5) for _ in range(5)] == [0, 5, 10, 15, 20]
    a.free(5)
    assert free_blocks(a) == [(5, 5)]
    a.free(10)
    assert free_blocks(a) == [(5, 10)]
    a.free(20)
    assert free_blocks(a) == [(5, 10), (20, 5)]
    a.free(15)
    assert free_blocks(a) == [(5, 20)]
    a.free(0)
    assert free_blocks(a) == [(0, 25)]

    b = cls(30)
    assert (b.allocate(12), b.allocate(3), b.allocate(6), b.allocate(9)) == (0, 12, 15, 21)
    b.free(0)
    b.free(15)
    assert free_blocks(b) == [(0, 12), (15, 6)]
    if cls is BestFitAllocator:
        assert b.allocate(5) == 15            # the tighter block
        assert free_blocks(b) == [(0, 12), (20, 1)]
        assert b.allocate(1) == 20
    else:
        assert b.allocate(5) == 0             # first fit, not the tighter block at 15

    expect(ValueError, cls, 0)
    expect(ValueError, cls, -3)
    c = cls(10)
    expect(ValueError, c.allocate, 0)
    expect(ValueError, c.allocate, -1)
    expect(MemoryError, c.allocate, 11)
    x = c.allocate(5)
    expect(ValueError, c.free, x + 1)         # inside a block, not its start
    expect(ValueError, c.free, 3)             # never allocated
    c.free(x)
    expect(ValueError, c.free, x)             # double free

tie = BestFitAllocator(20)
assert [tie.allocate(4) for _ in range(5)] == [0, 4, 8, 12, 16]
tie.free(4)
tie.free(12)
assert free_blocks(tie) == [(4, 4), (12, 4)]
assert tie.allocate(3) == 4                   # equal sizes: the lower address
assert free_blocks(tie) == [(7, 1), (12, 4)]
assert tie.allocate(3) == 12
print("worked examples and error paths: OK for both parts")


class BruteForceAllocator:
    """Byte-array oracle: byte i is 1 if address i is allocated. O(capacity) per call,
    used only to check the implementations above, never for its own performance."""

    def __init__(self, capacity, strategy):
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.capacity, self.strategy = capacity, strategy
        self.used = bytearray(capacity)
        self.allocated = {}

    def allocate(self, size):
        if size <= 0:
            raise ValueError("size must be positive")
        fits = [gap for gap in self.gaps() if gap[1] >= size]
        if not fits:
            raise MemoryError(f"no free block of size >= {size}")
        if self.strategy == "first_fit":
            start, _ = min(fits)                                    # lowest address
        else:
            start, _ = min(fits, key=lambda gap: (gap[1], gap[0]))  # smallest size, then lowest address
        for j in range(start, start + size):
            self.used[j] = 1
        self.allocated[start] = size
        return start

    def free(self, address):
        if address not in self.allocated:
            raise ValueError(f"invalid free({address})")
        size = self.allocated.pop(address)
        for j in range(address, address + size):
            self.used[j] = 0

    def gaps(self):
        out, i = [], 0
        while i < self.capacity:
            if self.used[i] == 0:
                j = i
                while j < self.capacity and self.used[j] == 0:
                    j += 1
                out.append((i, j - i))
                i = j
            else:
                i += 1
        return out


def call(impl, method, arg):
    try:
        return ("ok", getattr(impl, method)(arg))
    except (ValueError, MemoryError) as e:
        return (type(e).__name__, None)


def assert_same(oracle, fast):
    gaps = oracle.gaps()
    assert gaps == free_blocks(fast)
    assert all(gaps[k][0] + gaps[k][1] < gaps[k + 1][0] for k in range(len(gaps) - 1))  # no two touch


# mixed random calls, including bad arguments, cross-checked after every call
rng = random.Random(0)
cov = dict(best_differs_from_first=0, best_tie=0)
for strategy, make in [("first_fit", MemoryAllocator), ("best_fit", BestFitAllocator)]:
    for trial in range(400):
        capacity = rng.randint(1, 40)
        oracle, fast = BruteForceAllocator(capacity, strategy), make(capacity)
        live = []                              # addresses currently allocated, per the oracle

        for _ in range(60):
            if live and rng.random() < 0.55:
                method, arg = "free", rng.choice(live)
            elif rng.random() < 0.1:
                method, arg = "free", rng.randint(0, capacity)       # often not a block start
            else:
                size = rng.choice([0, -1]) if rng.random() < 0.05 else rng.randint(1, min(capacity + 2, 5))
                if rng.random() < 0.1:
                    size = rng.randint(1, capacity + 2)                # now and then a large request
                method, arg = "allocate", size

            if strategy == "best_fit" and method == "allocate":
                fits = [gap for gap in oracle.gaps() if gap[1] >= arg]
                if fits:
                    best = min(fits, key=lambda gap: (gap[1], gap[0]))
                    cov["best_differs_from_first"] += best != min(fits)
                    cov["best_tie"] += sum(gap[1] == best[1] for gap in fits) > 1
            r_oracle, r_fast = call(oracle, method, arg), call(fast, method, arg)
            assert r_oracle == r_fast, (strategy, make.__name__, trial, method, arg, r_oracle, r_fast)
            if method == "free" and r_oracle[0] == "ok":
                live.remove(arg)
            elif method == "allocate" and r_oracle[0] == "ok":
                live.append(r_oracle[1])
            assert_same(oracle, fast)

assert min(cov.values()) > 50, cov             # the best-fit runs do exercise a different choice and ties
print("random cross-check against the byte-array oracle: OK (2 parts x 400 trials x 60 ops)", cov)


# stress: fill memory with blocks of random sizes, then free them in a random order
rng = random.Random(1)
for strategy, make in [("first_fit", MemoryAllocator), ("best_fit", BestFitAllocator)]:
    for trial in range(100):
        capacity = rng.randint(20, 200)
        oracle, fast = BruteForceAllocator(capacity, strategy), make(capacity)
        live = []
        while True:
            size = rng.randint(1, 6)
            r_oracle, r_fast = call(oracle, "allocate", size), call(fast, "allocate", size)
            assert r_oracle == r_fast
            if r_oracle[0] != "ok":
                break
            live.append(r_oracle[1])
        rng.shuffle(live)
        for address in live:
            oracle.free(address)
            fast.free(address)
            assert_same(oracle, fast)
        assert free_blocks(fast) == [(0, capacity)]   # everything merged back into one block
print("fill, then free in random order: OK (2 parts x 100 trials)")


import time

# warning: capacity this large rules out the byte-array oracle above (it would need a ~1GB bytearray);
# check conservation of space and elapsed time instead, since n (the free-block count) drives the cost
capacity = 10 ** 9
big = BestFitAllocator(capacity)
live = []
rng = random.Random(3)
start = time.perf_counter()
for _ in range(20_000):
    if live and rng.random() < 0.5:
        addr, size = live.pop(rng.randrange(len(live)))
        big.free(addr)
    else:
        size = rng.randint(1, 10 ** 6)
        try:
            live.append((big.allocate(size), size))
        except MemoryError:
            pass
elapsed = time.perf_counter() - start
assert elapsed < 3.0, elapsed
gaps = free_blocks(big)
assert sum(g[1] for g in gaps) + sum(size for _, size in live) == capacity
assert all(gaps[k][0] + gaps[k][1] < gaps[k + 1][0] for k in range(len(gaps) - 1))
print(f"BestFitAllocator, capacity=10**9, 20000 calls: {len(gaps)} free blocks left, {elapsed:.3f}s, "
      "space fully accounted for")
```

</details>

</details>
