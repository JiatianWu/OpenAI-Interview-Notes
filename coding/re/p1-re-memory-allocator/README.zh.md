# 内存分配器

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE · MLE · RE | data-structure, intervals, best-fit, sorted-index | 2 个部分 / 75 分钟 | 电话面 |
<!-- meta:end -->

## 题目

容量为 `capacity` 字节的地址空间是整数区间 `[0, capacity)`；在任意时刻，每个地址要么已分配，要么空闲。*块*（block）是一段极大（不可再向外合并）的连续地址区间（maximal contiguous range），区间里的地址要么全部已分配，要么全部空闲。由于 `free` 总会把新释放的块与相接的空闲块合并，两个空闲块永远不会相邻。分配器会记住它分配出去的每个块的大小，所以 `free` 只需要传入地址。用 Python 实现下面两个部分。另外，要自己为这些类编写测试，并准备好说明设计思路。

<details>
<summary>English Original</summary>

An address space of `capacity` bytes is the integer range `[0, capacity)`; every address in it is, at
any moment, either allocated or free. A *block* is a maximal contiguous range of addresses that is
entirely allocated or entirely free. Because `free` always merges a newly released block with a
touching free block, two free blocks are never adjacent to each other. The allocator remembers the size
of every block it hands out, so `free` takes only an address. Implement the following two parts in
Python. Also write your own tests for the classes, and be ready to explain how you would design them.

</details>

### Part 1 —— 首次适配，线性扫描

- `__init__(capacity)` 把整个地址空间初始化为空闲。`capacity <= 0` 时抛出 `ValueError`。
- `allocate(size)` 按*首次适配*（first fit）策略分配大小为 `size` 字节的新块：在大小不小于 `size` 的空闲块中，选起始地址最低的那个，从它的低地址端截取 `size` 字节，并返回新块的起始地址 `address`。如果这个空闲块比 `size` 大，剩下的字节仍然空闲，起始地址变为 `address + size`。`size <= 0` 时抛出 `ValueError`；没有大小不小于 `size` 的空闲块时抛出 `MemoryError`。
- `free(address)` 释放起始地址为 `address` 的已分配块。释放出的字节变为空闲，并与左边、右边或两边相接的空闲块合并。`address` 不是当前某个已分配块的起始地址时，抛出 `ValueError`。这一个条件同时涵盖两种情况：`allocate` 从未返回过的地址，以及对同一个地址第二次调用 `free`。

```py
class MemoryAllocator:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

例如，`capacity = 25`：

```text
allocate(5) -> 0, allocate(5) -> 5, allocate(5) -> 10, allocate(5) -> 15, allocate(5) -> 20   （全部分配完）

free(5)    # 两侧邻居都已分配                            -> 空闲块：[5, 10)
free(10)   # 与 [5, 10) 在地址 10 处相接                 -> 空闲块：[5, 15)
free(20)   # 两侧的邻居都不空闲                          -> 空闲块：[5, 15), [20, 25)
free(15)   # 左边与 [5, 15) 相接，右边也与 [20, 25) 相接 -> 空闲块：[5, 25)
free(0)    # 右边与 [5, 25) 相接                         -> 空闲块：[0, 25)
```

<details>
<summary>English Original</summary>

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

</details>

### Part 2 —— 用两个有序索引实现最佳适配

实现 `BestFitAllocator`，它的构造函数、方法和错误都与 `MemoryAllocator` 相同，只是 `allocate(size)` 改按*最佳适配*（best fit）策略分配：在大小不小于 `size` 的空闲块中，选大小最小的那个；大小相同时，选起始地址最低的那个。和之前一样，新块从它所在空闲块的低地址端截取。

`allocate` 和 `free` 都必须在 $O(\log n)$ 内找到要处理的块，其中 $n$ 是空闲块的数量：把空闲块存进两个有序索引，一个按起始地址排序，一个按二元组 `(size, start)` 排序，每次改动都让两个索引保持同步。在整个调用序列中，`allocate` 和 `free` 加起来最多调用 $2 \times 10^5$ 次，`capacity` 最大可达 $10^9$。最后，针对你选用的容器，说明每个操作的时间复杂度和空间复杂度。

```py
class BestFitAllocator:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

例如 `capacity = 30`：依次调用 `allocate(12), allocate(3), allocate(6), allocate(9)`，返回 `0, 12, 15, 21`。接着调用 `free(0)` 和 `free(15)`，它们的邻居（地址 12 和地址 21 处的块）都还是已分配的，所以两次释放都不合并，留下两个空闲块 `[0, 12)` 和 `[15, 21)`。这时 `allocate(5)` 返回更贴合的 `15`，而首次适配返回的是 `0`；之后空闲块是 `[0, 12)` 和 `[20, 21)`，`allocate(1)` 返回 `20`。

大小相同时的例子：`capacity = 20`，五次 `allocate(4)` 返回 `0, 4, 8, 12, 16`。接着 `free(4)` 和 `free(12)` 留下 `[4, 8)` 和 `[12, 16)`，大小都是 4。`allocate(3)` 返回地址较低的 `4`；之后空闲块是 `[7, 8)` 和 `[12, 16)`，所以第二次 `allocate(3)` 返回 `12`。

<details>
<summary>English Original</summary>

Implement `BestFitAllocator`, with the same constructor, methods and errors as `MemoryAllocator`,
except that `allocate(size)` places by *best fit*: among the free blocks of size at least `size`, it
uses the one with the smallest size, and among those of equal size the one with the lowest start
address. As before, the new block takes the low end of the free block it comes from.

Both `allocate` and `free` must find the blocks they touch in $O(\log n)$, where $n$ is the number of
free blocks: keep the free blocks in two ordered indexes, one by start address and one by the pair
`(size, start)`, and keep the two in step on every change. Across the whole call sequence there are at
most $2 \times 10^5$ calls to `allocate` and `free` combined, and `capacity` can be as large as
$10^9$. Then state the time and space complexity of each operation for the containers you chose.

Example: `capacity = 30`; four calls `allocate(12), allocate(3), allocate(6), allocate(9)` return
`0, 12, 15, 21`; then `free(0)` and `free(15)` each merge with nothing, since their neighbours (at
address 12 and address 21) are still allocated, leaving two free blocks, `[0, 12)` and `[15, 21)`. Now
`allocate(5)` returns `15`, the tighter fit, where first fit returns `0`; the free blocks are then
`[0, 12)` and `[20, 21)`, and `allocate(1)` returns `20`.

Example with a tie: `capacity = 20`; five calls `allocate(4)` return `0, 4, 8, 12, 16`; then `free(4)`
and `free(12)` leave `[4, 8)` and `[12, 16)`, both of size 4. `allocate(3)` returns `4`, the lower
address; the free blocks are then `[7, 8)` and `[12, 16)`, so a second `allocate(3)` returns `12`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认三件事：失败的 `allocate` 和不合法的 `free` 怎样报告错误（这里假定分别抛出 `MemoryError` 和 `ValueError`）；最佳适配遇到大小相同的块时怎么选（这里假定选地址最低的）；能否使用 `sortedcontainers` 这类第三方有序容器。有的面试官不允许使用第三方库，所以下面的代码只使用 Python 标准库。

<details>
<summary>English Original</summary>

Worth confirming with the interviewer before coding: how a failed `allocate` and a bad `free` are
reported (assumed here: `MemoryError` and `ValueError`), how best fit breaks ties (assumed here: the
lowest address), and whether a third-party sorted container such as `sortedcontainers` may be used —
some interviewers forbid libraries, so the code below uses only the standard library.

</details>

### Part 1

**空闲列表**：把空闲块存进 `gaps`，这是一个按起始地址排序的普通列表，每项是 `[start, size]`。它不叫 `free`，因为属性 `self.free` 会遮住 `free` 方法。`allocated` 映射既负责校验，也记住了各块的大小：`address` 是 `free` 的合法参数，当且仅当它是 `allocated` 的键，对应的值就是要释放的字节数。

**`allocate(size)`** 从左到右扫描 `gaps`，遇到第一个足够大的块就停下，这种扫描方式本身就保证了首次适配。大小恰好是 `size` 的块直接删掉；更大的块把剩下的字节留作空闲，变成 `[start + size, gap_size - size]`。

**`free(address)`** 先从 `allocated` 里取出这个块的大小，然后：

1. 找到 `i`，即第一个起始地址在 `address` 之后的空闲块的下标。空闲块有序且互不相交，而被释放的块 `[address, address + size)` 是已分配的，里面不会有空闲块的起点。所以左邻居（应结束于 `address`）只可能是 `gaps[i - 1]`，右邻居（应起始于 `address + size`）只可能是 `gaps[i]`。
2. 把 `[address, size]` 插入下标 `i`。
3. 如果右邻居（现在是 `gaps[i + 1]`）相接，就把它并进来。弹出下标 `i + 1` 后新块仍在下标 `i`，这就是先向右合并的原因。
4. 如果左邻居 `gaps[i - 1]` 相接，就把下标 `i` 的块并进左邻居。

这两次检查覆盖了全部四种情形：不合并、只合并左边、只合并右边、两边都合并。题目的例子，空闲块写成 `[start, size]`：

```text
free(5)    i = 0   两侧都不相接                             gaps: [5, 5]
free(10)   i = 1   左邻居 [5, 5] 相接                       gaps: [5, 10]
free(20)   i = 1   两侧都不相接                             gaps: [5, 10], [20, 5]
free(15)   i = 1   两侧都相接：先右 [20, 5]，再左 [5, 10]   gaps: [5, 20]
free(0)    i = 0   右邻居 [5, 20] 相接                      gaps: [0, 25]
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

两个操作的耗时都是 $O(n)$，$`n`$ 是空闲块的数量：一方面是扫描本身；另一方面，块存在普通列表里，`list.insert`、`list.pop` 和 `del` 都要移动后面的所有元素。

<details>
<summary>English Original</summary>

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

Both operations cost $O(n)$ time, $n$ the count of free blocks: the scan itself, and — because blocks
live in a plain list — `list.insert`, `list.pop` and `del`, which shift every later element.

</details>

### Part 2

**思路**：两个操作要回答的问题不一样，而每个问题都能变成在一个按合适顺序排好的列表里做一次二分查找。两种顺序都回答不了对方的问题（按大小排序已经丢掉了哪些块相邻的信息），所以两个都保留：`by_start` 把每个空闲块存成 `(start, size)`，`by_size` 把同样的块存成 `(size, start)`，两者都按 Python 比较元组的方式排序，先比第一个元素。

**`allocate(size)`** 要找大小足够的块里最小的那个，大小相同时取地址最低的。地址不小于 0，所以在 `by_size` 里，大小不小于 `size` 的块都排在 `(size, 0)` 处或之后，更小的块都排在它之前。因此 `bisect_left` 找到的 `(size, 0)` 处或之后的第一个元素，就是大小足够的块里最小的那个，而且在同样大小的块里地址最低：大小相同时怎么选不需要额外代码。如果这个块比 `size` 大，剩下的部分作为空闲块 `(start + size, block_size - size)` 放回去。

**`free(address)`** 要找结束于 `address` 的空闲块和起始于 `address + size` 的空闲块。被释放的块里不会有空闲块的起点，所以在 `by_start` 里，它们只可能是 `(address, 0)` 应插入位置两侧的两个元素。`bisect_left` 把这个位置返回为 `i`，于是 `left = by_start[i - 1]`，`right = by_start[i]`。两个都要在删除任何东西之前读出来，因为删除会改变 `by_start` 里的位置。相接的左邻居把合并后块的起点往下移，相接的右邻居只增加大小，合并后的块最后只添加一次。

**两个索引保持同步**：块只在 `_add` 和 `_remove` 里出现和消失，这两个方法会同时更新两个列表，所以两个索引不会脱节。

题目里的两个例子：

```text
capacity 30，空闲 [0, 12) 和 [15, 21)                  by_size [(6, 15), (12, 0)]
allocate(5)   bisect_left → 0：(6, 15)    返回 15      by_size [(1, 20), (12, 0)]
allocate(1)   bisect_left → 0：(1, 20)    返回 20      by_size [(12, 0)]

capacity 20，空闲 [4, 8) 和 [12, 16)                   by_size [(4, 4), (4, 12)]
allocate(3)   bisect_left → 0：(4, 4)     返回 4       by_size [(1, 7), (4, 12)]
allocate(3)   bisect_left → 1：(4, 12)    返回 12      by_size [(1, 7), (1, 15)]
```

在 Part 1 的例子里，`free(15)` 时 `by_start = [(5, 10), (20, 5)]`，`i = 1`，所以 `left = (5, 10)`，`right = (20, 5)`；两个都相接，都被删掉，再添加 `(5, 20)`。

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

**复杂度**：`bisect_left` 在 $O(\log n)$ 内找到位置，所以两个操作里的*查找*都是 $O(\log n)$。但 Python 列表是数组：在找到的位置上做 `insort` 或 `del`，要移动后面的所有元素，所以每次更新最坏是 $O(n)$。实际上这只是一次很快的内存搬移，应付 $2 \times 10^5$ 次调用绰绰有余，但它不是 $O(\log n)$。每次调用对每个索引最多做两次删除和一次插入。如果把两个列表都换成 `sortedcontainers.SortedList`（用 `add` 和 `remove` 代替 `insort` 和 `del`），更新就降到均摊 $O(\log n)$；用平衡二叉搜索树则是最坏情况 $O(\log n)$。有 $n$ 个空闲块和 $m$ 个已分配块时，空间是 $O(n + m)$。

**`SortedList` 版本**（均摊 $O(\log n)$ 查找与更新）：如果面试官允许使用第三方库 `sortedcontainers`，只需把两个普通列表替换成 `SortedList`，`_add`、`_remove` 与两次 `bisect_left` 几乎无需改动，就能让 `allocate` 和 `free` 的查找与更新都达到均摊 $O(\log n)$。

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

**扩展：$`O(\log n)`$ 的首次适配。** 首次适配要找的是大小不小于 `size` 的块里地址最低的那个，两个索引都只能靠扫描回答。如果每个节点额外存它子树里的最大块大小，一棵按起始地址排序的平衡树就能做到。从根往下走，每层只走一步：左子树的最大值不小于 `size` 时往左走（那里的地址都更小）；否则，如果当前节点够大，就取当前节点；再否则往右走。旋转，或者树堆（treap）的 `split`/`merge`，都要根据子节点重新计算这个最大值。这比电话面试能写的代码多得多，所以只作为讨论点，不必写出来。

<details>
<summary>English Original</summary>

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

**Extension: first fit in $O(\log n)$.** First fit asks for the lowest address whose size is at least
`size`, which neither index answers without a scan. One balanced tree ordered by start address can,
if every node also stores the largest block size in its subtree: walk down from the root, go left
whenever the left subtree's maximum is at least `size` (every address there is smaller), else take the
current node if it is big enough, else go right — one step per level. Rotations or treap
`split`/`merge` must recompute that maximum from the children. This is far more code than a phone
screen allows, so it is a discussion point, not something to write.

</details>

### 追问

- **最佳适配与首次适配。** 最佳适配留下的剩余部分尽可能小，往往是小到之后任何请求都用不上的碎片；首次适配留下的剩余部分较大，但会让碎片堆积在低地址。
- **为什么不能用堆做最佳适配？** 按大小建最小堆（min-heap）堆顶只是**全局最小**的空闲块，而不是大小 `>= size` 里最小的块（堆不支持 `lower_bound`），所以 `allocate` 若弹出所有更小的碎片再放回，最坏会退化到 $O(n \log n)$。此外，`free` 合并时还需从堆中间删掉任意相邻块（裸堆需 $O(n)$ 线性查找；即便加懒删除避开这一步，也解决不了 `allocate` 的问题）。相比之下，如果是**最差适配**（worst fit，每次取最大空闲块），最大堆配合懒删除就能做到均摊 $O(\log n)$。
- **压力测试。** 用随机大小的块把内存填满，再按随机顺序释放，每次调用后都与字节数组模拟的结果对比；按随机顺序释放能覆盖全部四种合并情形。
- **测试设计。** 每种合并情形各写一个测试；覆盖各条错误路径（大小为零、块内部的地址、重复释放、内存不足）；每次调用后检查不变量（没有两个空闲块相接，空闲字节数加已分配字节数等于 `capacity`，两个索引存的块相同）；再加上与暴力解的随机对比。
- **链表或区间树。** 把每个块（不论空闲还是已分配）都作为按地址排序的双向链表（doubly linked list）的节点，并让 `allocate` 直接交出这个节点，`free` 就能在 $O(1)$ 内与两侧邻居合并；在空闲区间上建区间树（interval tree），能在 $O(\log n)$ 内找到邻居。
- **线程安全。** 用一把锁保护整个分配器，是最简单的正确做法。
- **大小存在哪里。** 真实的分配器把大小存在返回地址前面的头部里，所以 `free(address)` 读一次就能拿到；这里由 `allocated` 映射承担这个角色。

<details>
<summary>English Original</summary>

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

</details>

<details>
<summary>验证代码（可运行）</summary>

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
