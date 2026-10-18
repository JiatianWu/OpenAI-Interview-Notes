# Memory Allocator

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding | ★★★★☆ | Hard | SWE · MLE · RE | data-structure, intervals, balanced-bst | 3 parts / 75 min |
<!-- meta:end -->

## Problem

An address space of `capacity` bytes is the integer range `[0, capacity)`; every address in it is, at
any moment, either allocated or free. A *block* is a maximal contiguous range of addresses that is
entirely allocated or entirely free. Because `free` always merges a newly released block with a
touching free block, two free blocks are never adjacent to each other. The allocator remembers the size
of every block it hands out, so `free` takes only an address. Implement the following three parts in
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

### Part 2 — O(log n) allocation and release

Implement `MemoryAllocatorLog`, with the same constructor and the same two methods as `MemoryAllocator`
above, returning the same values and raising the same errors for every input — but with `allocate` and
`free` both running in $O(\log n)$, where $n$ is the number of free blocks currently tracked. Across
the whole call sequence there are at most $2 \times 10^5$ calls to `allocate` and `free` combined,
and `capacity` can be as large as $10^9$. A third-party ordered container such as `sortedcontainers`
may be used; the reference solution below uses only the standard library.

```py
class MemoryAllocatorLog:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

Example distinguishing first fit from a placement rule that only looks at size: `capacity = 30`; four
calls `allocate(12), allocate(3), allocate(6), allocate(9)` return `0, 12, 15, 21`; then `free(0)`
and `free(15)` each merge with nothing, since their neighbours (at address 12 and address 21) are
still allocated, leaving two free blocks, `[0, 12)` and `[15, 21)`. `allocate(5)` must return `0`, the
lower address, even though `[15, 21)` is the tighter fit for a request of size 5.

### Part 3 — Best fit

Implement `BestFitAllocator`, with the same constructor, methods, errors and bounds as
`MemoryAllocatorLog`, except that `allocate(size)` places by *best fit*: among the free blocks of size
at least `size`, it uses the one with the smallest size, and among those of equal size the one with the
lowest start address. As before, the new block takes the low end of the free block it comes from.

```py
class BestFitAllocator:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

Example: the setup of Part 2 leaves the free blocks `[0, 12)` and `[15, 21)`. Now `allocate(5)` returns
`15`, the tighter fit, where first fit returned `0`; the free blocks are then `[0, 12)` and `[20, 21)`,
and `allocate(1)` returns `20`.

Example with a tie: `capacity = 20`; five calls `allocate(4)` return `0, 4, 8, 12, 16`; then `free(4)`
and `free(12)` leave `[4, 8)` and `[12, 16)`, both of size 4. `allocate(3)` returns `4`, the lower
address; the free blocks are then `[7, 8)` and `[12, 16)`, so a second `allocate(3)` returns `12`.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming with the interviewer before coding: how a failed `allocate` and a bad `free` are
reported (assumed here: `MemoryError` and `ValueError`), which placement rule applies and how ties
break (first fit, then best fit with ties to the lowest address), and whether a third-party sorted
container is allowed (the code below avoids one, and Part 3 shows what it would save).

### Part 1

Keep the free blocks in a plain list sorted by start address. `allocate` scans left to right and stops
at the first block of sufficient size — first fit, by construction. `free` finds the index `i` of the
first block starting at or after `address`; block `i - 1` is the only possible left neighbour and block
`i` the only possible right neighbour, which gives the four merge cases directly. The `allocated` map
is both the validation and the memory of sizes: `address` is a legal argument of `free` exactly when
it is a key of `allocated`, and the value is the number of bytes to release.

```python
class MemoryAllocator:
    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.gaps = [[0, capacity]]  # [start, size] of each free block, sorted by start
        # warning: not self.free, it would shadow the free() method below
        self.allocated = {}  # address -> size, which also validates free()

    def allocate(self, size: int) -> int:
        if size <= 0:
            raise ValueError("size must be positive")
        # we scan from the left, so the first block with enough room wins (first fit)
        for gap in self.gaps:
            if gap[1] >= size:
                start = gap[0]
                if gap[1] == size:
                    self.gaps.remove(gap)
                else:  # the rest of the block stays free
                    gap[0] += size
                    gap[1] -= size
                self.allocated[start] = size
                return start
        raise MemoryError(f"no free block of size >= {size}")

    def free(self, address: int) -> None:
        # one check covers an unknown address and a double free
        if address not in self.allocated:
            raise ValueError(f"invalid free({address})")
        size = self.allocated.pop(address)
        # first we find i, the first gap starting after address
        # so gaps[i - 1] is the only possible left neighbour and gaps[i] the only possible right one
        i = 0
        while i < len(self.gaps) and self.gaps[i][0] < address:
            i += 1
        # warning: read both flags first, merging into gaps[i - 1] must not disturb index i below
        merge_left = i > 0 and self.gaps[i - 1][0] + self.gaps[i - 1][1] == address
        merge_right = i < len(self.gaps) and address + size == self.gaps[i][0]
        # then the four merge cases
        if merge_left and merge_right:
            self.gaps[i - 1][1] += size + self.gaps[i][1]
            del self.gaps[i]
        elif merge_left:
            self.gaps[i - 1][1] += size
        elif merge_right:
            self.gaps[i][0] = address
            self.gaps[i][1] += size
        else:
            self.gaps.insert(i, [address, size])
```

Both operations cost $O(n)$ time, $n$ the count of free blocks: the scan itself, and — because blocks
live in a plain list — `list.insert` and `list.remove`, which shift every later element.

### Part 2

Speeding up `free` is the easy half: keep every free block in a tree ordered by start address, which
answers "predecessor" and "successor" of a key in $O(\log n)$, and Part 1's four merge cases become
exactly one predecessor lookup and one successor lookup.

`allocate` needs care about *which* tree. A tree ordered by *size* answers "the smallest block that is
still `>= size`" (that is best fit, Part 3), but first fit asks for something it cannot: the block with
the **lowest address** whose size is `>= size` — two orderings at once, and the size tree has already
discarded the address one. A library container does not remove the difficulty: a `SortedList` by
address finds neighbours and one by size finds the smallest sufficient size, but neither returns the
lowest address among the sufficient blocks without scanning them. The tree must also be a real balanced
tree, not a plain Python list: `bisect.bisect_left` finds a position in $O(\log n)$, but `list.insert`
there still shifts every later element, $O(n)$ regardless of how the position was found.

One tree can serve both roles: order it by start address (so merge stays $`O(\log n)`$), and additionally
store, at every node, the *maximum block size in its own subtree*. The first-fit query walks down from
the root: if the left subtree's maximum is `>= size`, the answer is there, since every address in it is
smaller than the current node's; else the current node is the answer if it is big enough, being the
smallest address reached so far; else the answer is in the right subtree — one discarded subtree per
step, so the query costs $O(h)$, $h$ the tree's height. The code below is a *treap*: a binary search tree
keyed by address, kept balanced in expectation by giving every node an independent random priority and
maintaining a max-heap on it through the `split`/`merge` pair, so insertion, deletion and re-deriving the
max-size augmentation are all $O(\log n)$ in expectation too. Every node carries its ordering `key`
separately from `start`, because Part 3 reuses the same functions with another key.

```python
import random

# we keep the free blocks in a treap keyed by start address, so merging in free() is O(log n)
# every node also stores max_size, the largest block size in its subtree
# so first fit walks down: left subtree if its max_size is enough (smaller addresses), else this node, else right


class _Node:
    __slots__ = ("key", "start", "size", "priority", "left", "right", "max_size")

    def __init__(self, key, start, size):
        self.key, self.start, self.size, self.max_size = key, start, size, size
        self.priority = random.random()  # warning: random priorities, so the tree is balanced in expectation
        self.left = self.right = None


def _pull(node):
    # we recompute the augmentation from the two children
    node.max_size = max(node.size, node.left.max_size if node.left else 0,
                        node.right.max_size if node.right else 0)


def _merge(a, b):
    # every key in a is < every key in b; we keep a max-heap on priority
    if a is None or b is None:
        return a or b
    if a.priority > b.priority:
        a.right = _merge(a.right, b)
        _pull(a)
        return a
    b.left = _merge(a, b.left)
    _pull(b)
    return b


def _split(node, key):
    # => (nodes with key <= key, nodes with key > key), each in the same relative order
    if node is None:
        return None, None
    if node.key <= key:
        lo, hi = _split(node.right, key)
        node.right = lo
        _pull(node)
        return node, hi
    lo, hi = _split(node.left, key)
    node.left = hi
    _pull(node)
    return lo, node


def _insert(root, key, start, size):
    lo, hi = _split(root, key)
    return _merge(_merge(lo, _Node(key, start, size)), hi)


def _delete(node, key):
    # warning: the key must be in the tree, keys are unique
    if node.key == key:
        return _merge(node.left, node.right)
    if key < node.key:
        node.left = _delete(node.left, key)
    else:
        node.right = _delete(node.right, key)
    _pull(node)
    return node


def _first_fit(node, size):
    # the leftmost node with size >= `size`, else None
    if node is None or node.max_size < size:
        return None
    if node.left and node.left.max_size >= size:  # warning: the left subtree only has smaller addresses
        return _first_fit(node.left, size)
    return node if node.size >= size else _first_fit(node.right, size)


def _neighbours(node, key):
    # (predecessor, successor) of `key`, in one walk down
    pred = succ = None
    while node:
        if node.key < key:
            pred, node = node, node.right
        else:
            succ, node = node, node.left
    return pred, succ


class MemoryAllocatorLog:
    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self._free = None  # treap root, None while no byte is free
        self.allocated = {}  # address -> size, which also validates free()
        self._add(0, capacity)

    # every change to the free blocks goes through _add and _remove, so a subclass can keep a second index in step
    def _add(self, start: int, size: int) -> None:
        self._free = _insert(self._free, start, start, size)

    def _remove(self, start: int, size: int) -> None:
        self._free = _delete(self._free, start)

    def _pick(self, size: int):
        # the free block that serves a request of this size: first fit
        return _first_fit(self._free, size)

    def allocate(self, size: int) -> int:
        if size <= 0:
            raise ValueError("size must be positive")
        node = self._pick(size)
        if node is None:
            raise MemoryError(f"no free block of size >= {size}")
        start, block_size = node.start, node.size
        self._remove(start, block_size)
        if block_size > size:  # the rest of the block stays free
            self._add(start + size, block_size - size)
        self.allocated[start] = size
        return start

    def free(self, address: int) -> None:
        if address not in self.allocated:
            raise ValueError(f"invalid free({address})")
        size = self.allocated.pop(address)
        # Part 1's four merge cases are one predecessor and one successor lookup
        pred, succ = _neighbours(self._free, address)
        start, total = address, size
        if pred is not None and pred.start + pred.size == address:
            start, total = pred.start, pred.size + total
            self._remove(pred.start, pred.size)
        if succ is not None and address + size == succ.start:
            total += succ.size
            self._remove(succ.start, succ.size)
        self._add(start, total)
```

An adversarial sequence of priorities could unbalance this treap — the usual caveat for any randomized
balanced tree — which a deterministic AVL or red-black tree would remove at the cost of more bookkeeping.

### Part 3

Best fit is a single lookup in a tree ordered by the pair `(size, start)`: pairs compare by size first
and by start address second, so the first pair at or above `(size, 0)` is the smallest sufficient
size and, among blocks of that size, the lowest address — the tie-break costs no extra code. The
address-ordered treap of Part 2 stays, because `free` still needs the neighbours of an address; the
size-ordered tree is a second index over the same blocks. Blocks appear and disappear only in `_add`
and `_remove`, so a subclass keeps both trees in step by overriding those two, and `_pick` changes the
placement rule.

```python
def _ceiling(node, key):
    # the node with the smallest key >= `key`, else None
    best = None
    while node:
        if node.key >= key:
            best, node = node, node.left
        else:
            node = node.right
    return best


class BestFitAllocator(MemoryAllocatorLog):
    def __init__(self, capacity: int) -> None:
        self._by_size = None  # warning: set before super().__init__, which already calls _add
        super().__init__(capacity)

    def _add(self, start: int, size: int) -> None:
        super()._add(start, size)
        self._by_size = _insert(self._by_size, (size, start), start, size)

    def _remove(self, start: int, size: int) -> None:
        super()._remove(start, size)
        self._by_size = _delete(self._by_size, (size, start))

    def _pick(self, size: int):
        # addresses are >= 0, so (size, 0) is below every block of that size
        return _ceiling(self._by_size, (size, 0))
```

With a library container the same allocator is shorter: a `SortedList` is the size index, and two
hash maps find the neighbours of a freed block by exact address, so no tree by address is needed.
The checks below do not run this block.

```py
from sortedcontainers import SortedList  # third-party: pip install sortedcontainers


class BestFitSorted:
    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.by_size = SortedList()  # (size, start) of every free block
        self.size_at = {}  # start => size of the free block starting there
        self.start_ending = {}  # end => start of the free block ending there
        self.allocated = {}  # address => size
        self._add(0, capacity)

    def _add(self, start: int, size: int) -> None:
        self.by_size.add((size, start))
        self.size_at[start] = size
        self.start_ending[start + size] = start

    def _remove(self, start: int, size: int) -> None:
        self.by_size.remove((size, start))
        del self.size_at[start], self.start_ending[start + size]

    def allocate(self, size: int) -> int:
        if size <= 0:
            raise ValueError("size must be positive")
        i = self.by_size.bisect_left((size, 0))  # smallest sufficient size, lowest address among equals
        if i == len(self.by_size):
            raise MemoryError(f"no free block of size >= {size}")
        block_size, start = self.by_size[i]
        self._remove(start, block_size)
        if block_size > size:
            self._add(start + size, block_size - size)
        self.allocated[start] = size
        return start

    def free(self, address: int) -> None:
        if address not in self.allocated:
            raise ValueError(f"invalid free({address})")
        size = self.allocated.pop(address)
        start, total = address, size
        if address in self.start_ending:  # a free block ends where this one starts
            start = self.start_ending[address]
            total += address - start
            self._remove(start, address - start)
        if address + size in self.size_at:  # a free block starts where this one ends
            right_size = self.size_at[address + size]
            total += right_size
            self._remove(address + size, right_size)
        self._add(start, total)
```

### Follow-ups

- **Alignment.** To keep every address a multiple of some `a` (e.g. 8), round `size` up to the next
  multiple of `a` before carving the block, so the following block also starts aligned.
- **Realloc.** Growing in place only works when a large-enough free block follows; otherwise the
  contents must be copied into a fresh block from `allocate`, which the caller sees as a new address.
- **Thread safety.** One lock around the whole allocator is the simplest correct option; splitting it by
  size class needs a lock order, since a `free` can touch a neighbour tracked under another class.
- **External fragmentation.** Segregated free lists route each request to a list of same-size blocks;
  the buddy system keeps every block a power of two, so a freed block's buddy is found by flipping one
  address bit, making merging $O(1)$ at the cost of rounding every request up.
- **Where the size lives.** A real allocator keeps it in a header just before the returned address, so
  `free(address)` finds it with one read; the `allocated` map plays that role here.

<details>
<summary>Checks (runnable)</summary>

```python
def free_blocks(impl):
    """(start, size) of every free block, in address order. Works for every implementation."""
    if hasattr(impl, "gaps"):
        return [tuple(g) for g in impl.gaps]
    out = []

    def walk(node):
        if node is None:
            return
        walk(node.left)
        out.append((node.start, node.size))
        walk(node.right)

    walk(impl._free)
    return out


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


for cls in (MemoryAllocator, MemoryAllocatorLog, BestFitAllocator):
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
print("worked examples and error paths: OK for all three implementations")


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


rng = random.Random(0)
cov = dict(best_differs_from_first=0, best_tie=0)
for strategy, make in [("first_fit", MemoryAllocator), ("first_fit", MemoryAllocatorLog),
                       ("best_fit", BestFitAllocator)]:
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

            gaps = oracle.gaps()
            assert gaps == free_blocks(fast)
            assert all(gaps[k][0] + gaps[k][1] < gaps[k + 1][0] for k in range(len(gaps) - 1))    # no two touch

assert min(cov.values()) > 50, cov             # the best-fit runs do exercise a different choice and ties
print("random cross-check against the byte-array oracle: OK (3 implementations x 400 trials x 60 ops)", cov)


import time

# warning: capacity this large rules out the byte-array oracle above (it would need a ~1GB bytearray);
# check conservation of space and elapsed time instead, since n (the free-block count) is what O(log n) is measured in
for make in (MemoryAllocatorLog, BestFitAllocator):
    capacity = 10 ** 9
    big = make(capacity)
    live = []
    rng = random.Random(3)
    start = time.perf_counter()
    for _ in range(6_000):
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
    assert elapsed < 3.0, elapsed          # a handful of hundred free blocks, not 10**9 addresses, drives the cost
    gaps = free_blocks(big)
    assert sum(g[1] for g in gaps) + sum(size for _, size in live) == capacity
    assert all(gaps[k][0] + gaps[k][1] < gaps[k + 1][0] for k in range(len(gaps) - 1))
    print(f"{make.__name__}, capacity=10**9, 6000 calls: {len(gaps)} free blocks left, {elapsed:.3f}s, "
          "space fully accounted for")
```

</details>

</details>
