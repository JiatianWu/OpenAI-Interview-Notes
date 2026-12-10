# 内存分配器

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE · MLE · RE | data-structure, intervals, best-fit, sorted-index | 2 个部分 / 75 分钟 | 电话面 |
<!-- meta:end -->

## 题目

一个容量为 `capacity` 字节的地址空间，是整数区间 `[0, capacity)`；其中每个地址在任意时刻要么已分配，要么空闲。
*块*（block）是一段极大的连续地址区间，整体已分配或整体空闲。由于 `free` 总会把新释放的块与相邻的空闲块合并，
两个空闲块永远不会彼此相邻。分配器会记住它分出的每个块的大小，所以 `free` 只需要传地址。用 Python 完成下面两个
部分。此外要为这些类自己编写测试，并说明设计思路。

### Part 1 —— 首次适配，线性扫描

```py
class MemoryAllocator:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

`__init__(capacity)` 一开始整个地址空间都是空闲的。若 `capacity <= 0`，抛出 `ValueError`。

`allocate(size)` 创建一个大小为 `size` 字节的新分配块，按*首次适配*（first fit）放置：在所有大小不小于 `size`
的空闲块中，取起始地址最低的那一个，从它的低端截取 `size` 字节——如果该空闲块比 `size` 大，剩余部分继续保持
空闲，起始地址变为 `address + size`——并返回新块的起始地址。若 `size <= 0`，抛出 `ValueError`；若不存在大小
不小于 `size` 的空闲块，抛出 `MemoryError`。

`free(address)` 释放起始地址为 `address` 的已分配块。释放后的字节变为空闲，并与左侧、右侧或两侧相邻的空闲块
合并。若 `address` 不是当前某个已分配块的起始地址，抛出 `ValueError`——这一个条件同时覆盖了两种情况：`address`
从未被 `allocate` 返回过、同一个地址被释放了两次。

例子，`capacity = 25`：

```text
allocate(5) -> 0, allocate(5) -> 5, allocate(5) -> 10, allocate(5) -> 15, allocate(5) -> 20   (fully allocated)

free(5)    # both neighbours allocated                            -> free: [5, 10)
free(10)   # [5, 10) touches at address 10                        -> free: [5, 15)
free(20)   # no neighbour on either side is free                  -> free: [5, 15), [20, 25)
free(15)   # touches [5, 15) on the left AND [20, 25) on the right -> free: [5, 25)
free(0)    # touches [5, 25) on the right                         -> free: [0, 25)
```

### Part 2 —— 用两个有序索引实现最佳适配

实现 `BestFitAllocator`，构造函数、方法和错误都与 `MemoryAllocator` 相同，只是 `allocate(size)` 按*最佳适配*
（best fit）放置：在所有大小不小于 `size` 的空闲块中，取大小最小的那一个；大小相同的取起始地址最低的。新块仍然
从它所在空闲块的低端截取。

`allocate` 和 `free` 都要在 $O(\log n)$ 内找到它们要处理的块，其中 $n$ 是空闲块数量：把空闲块存进两个有序索引，
一个按起始地址排序，一个按 `(size, start)` 这对值排序，每次改动都让两者保持同步。整个调用序列里 `allocate`、
`free` 合计最多 $2 \times 10^5$ 次，`capacity` 最大到 $10^9$。最后说明在你所选的容器下每个操作的时间和空间复杂度。

```py
class BestFitAllocator:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

例子：`capacity = 30`；依次调用 `allocate(12), allocate(3), allocate(6), allocate(9)`，返回 `0, 12, 15, 21`；
接着 `free(0)` 和 `free(15)` 都没有合并任何邻居，因为它们的邻居（地址 12 和地址 21 处的块）仍然处于已分配状态，
留下两个空闲块 `[0, 12)` 和 `[15, 21)`。这时 `allocate(5)` 返回 `15`，即更贴合的那个块，而首次适配返回的是 `0`；
之后空闲块是 `[0, 12)` 和 `[20, 21)`，`allocate(1)` 返回 `20`。

大小相同的例子：`capacity = 20`；五次 `allocate(4)` 返回 `0, 4, 8, 12, 16`；接着 `free(4)` 和 `free(12)` 留下
`[4, 8)` 和 `[12, 16)`，大小都是 4。`allocate(3)` 返回更低的地址 `4`；之后空闲块是 `[7, 8)` 和 `[12, 16)`，所以第二次
`allocate(3)` 返回 `12`。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手之前值得向面试官确认：失败的 `allocate` 和不合法的 `free` 怎样报告（这里假定是 `MemoryError` 和
`ValueError`），最佳适配在大小相同时怎么选（这里假定取最低地址），以及能否使用 `sortedcontainers` 这类第三方
有序容器——有的面试官不允许用库，所以下面的代码只用标准库。

### Part 1

把空闲块存进一个按起始地址排序的普通列表。`allocate` 从左到右扫描，遇到第一个大小足够的块就停下——按构造方式，
这就是首次适配。`free` 找到第一个起始地址不小于 `address` 的块的下标 `i`；下标 `i - 1` 处的块是唯一可能的左
邻居，下标 `i` 处的块是唯一可能的右邻居，四种合并情形由此直接得到。`allocated` 这个映射既用于校验，也记着各块的
大小：`address` 是 `free` 的合法参数当且仅当它是 `allocated` 的键，对应的值就是要释放的字节数。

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

两个操作耗时都是 $O(n)$，$`n`$ 为空闲块数量：扫描本身如此；而且因为块存在普通列表里，`list.insert` 和
`list.remove` 都要移动后面的所有元素。

### Part 2

两个操作问的是两个不同的问题。`allocate` 要的是足够大的最小块，大小相同时取最低地址：在按 Python 元组比较方式
（先比大小、再比地址）排序的 `(size, start)` 列表里，这就是 `(size, 0)` 处或之后的第一个元素，所以同样大小取
最低地址不需要额外的代码。`free` 要的是结束于 `address` 和起始于 `address + size` 的空闲块：在起始地址列表里，
它们就是 `address` 应插入位置两侧的两个元素。两种顺序都回答不了对方的问题——按大小排序时已经丢掉了哪些块相邻的
信息——所以两个都保留，再加一个从起始地址到大小的映射。块只会在 `_add` 和 `_remove` 里出现和消失，这两个方法
同时更新三者，索引就不会彼此脱节。

```python
import bisect

# we keep every free block in two sorted indexes over the same set of blocks:
# starts, by start address, so free() finds the left and right neighbours with one bisect
# by_size, by (size, start), so allocate() finds the best fit with one bisect
# (size, 0) sorts before every block of that size, since addresses are >= 0,
# so the first pair at or after it is the smallest sufficient size and, among equals, the lowest address


class BestFitAllocator:
    def __init__(self, capacity: int) -> None:
        if capacity <= 0:
            raise ValueError("capacity must be positive")
        self.starts = []  # start of every free block, sorted
        self.size_at = {}  # start -> size of the free block starting there
        self.by_size = []  # (size, start) of every free block, sorted
        self.allocated = {}  # address -> size, which also validates free()
        self._add(0, capacity)

    # every change to the free blocks goes through _add and _remove, so the two indexes stay in step
    def _add(self, start: int, size: int) -> None:
        bisect.insort(self.starts, start)  # warning: O(log n) to find the slot, O(n) to shift the list
        bisect.insort(self.by_size, (size, start))
        self.size_at[start] = size

    def _remove(self, start: int, size: int) -> None:
        del self.starts[bisect.bisect_left(self.starts, start)]
        del self.by_size[bisect.bisect_left(self.by_size, (size, start))]
        del self.size_at[start]

    def allocate(self, size: int) -> int:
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
        if address not in self.allocated:
            raise ValueError(f"invalid free({address})")
        size = self.allocated.pop(address)
        # first we find the neighbours: starts[i - 1] is the only possible left one, starts[i] the only right one
        i = bisect.bisect_left(self.starts, address)
        # warning: read both before removing anything, a removal shifts the positions in starts
        left = self.starts[i - 1] if i > 0 else None
        right = self.starts[i] if i < len(self.starts) else None
        # then we merge, so a left merge moves the start down and a right merge only adds size
        start, total = address, size
        if left is not None and left + self.size_at[left] == address:
            start, total = left, total + self.size_at[left]
            self._remove(left, self.size_at[left])
        if right is not None and address + size == right:
            total += self.size_at[right]
            self._remove(right, self.size_at[right])
        self._add(start, total)
```

复杂度。`bisect_left` 在 $O(\log n)$ 内找到位置，所以两个操作中的*查找*都是 $O(\log n)$。但 Python 列表是数组：
在该位置做 `insort` 或 `del` 要移动后面的所有元素，每次更新最坏是 $O(n)$——实际上是一次很快的内存搬移，
$2 \times 10^5$ 次调用绰绰有余，但并不是 $O(\log n)$。每次调用对每个索引最多做三次删除和一次插入。把两个列表都换成
`sortedcontainers.SortedList`（用 `add`、`remove` 代替 `insort`、`del`），更新就降到均摊 $O(\log n)$；平衡二叉搜索树
则给出最坏情况 $O(\log n)$。空间是 $O(n + m)$，$`n`$ 个空闲块、$`m`$ 个已分配块。

**扩展：$`O(\log n)`$ 的首次适配。** 首次适配要的是大小不小于 `size` 的块中地址最低的那个，两个索引都只能靠扫描回答。
一棵按起始地址排序的平衡树可以做到，只要每个节点额外存它子树内的最大块大小：从根往下走，左子树的最大值不小于
`size` 就往左（那里的地址都更小），否则当前节点够大就取它，否则往右——每层一步。旋转或树堆（treap）的
`split`/`merge` 都要从子节点重新计算这个最大值。这比电话面试能写下的代码多得多，所以它是讨论点，不必写出来。

### 追问

- **最佳适配与首次适配。** 最佳适配留下的剩余最小，常常是之后任何请求都用不上的碎片；首次适配留下的剩余较大，
  但碎片堆积在低地址处。
- **用堆做最佳适配。** 按大小的小根堆顶部就是最佳适配，但 `free` 合并时要从堆中间删掉邻居，需要线性查找，
  `free` 因而变成 $O(n)$。
- **压力测试。** 用随机大小把内存填满，再按随机顺序释放，每次调用后与字节数组模拟对比；随机顺序的释放能覆盖
  全部四种合并情形。
- **测试设计。** 每种合并情形一个测试，各种错误路径（大小为零、块内部地址、重复释放、内存不足），每次调用后检查
  不变量（没有两个空闲块相接、空闲字节加已分配字节等于 `capacity`、两个索引存的块相同），再加与暴力解的随机对比。
- **链表或区间树。** 如果每个块（无论空闲还是已分配）都是按地址排序的双向链表（doubly linked list）中的一个节点，
  且 `allocate` 交出的就是这个节点，`free` 就能在 $O(1)$ 内与两侧邻居合并；在空闲区间上建区间树（interval tree）
  能在 $O(\log n)$ 内找到邻居。
- **线程安全。** 给整个分配器加一把锁最简单也最正确。
- **大小存在哪里。** 真实的分配器把它放在返回地址前的一小段头部，所以 `free(address)` 读一次就能拿到；本文里这个
  角色由 `allocated` 映射扮演。

<details>
<summary>验证代码（可运行）</summary>

```python
import random


def free_blocks(impl):
    """(start, size) of every free block, in address order. Works for both implementations."""
    if hasattr(impl, "gaps"):
        return [tuple(g) for g in impl.gaps]
    blocks = [(s, impl.size_at[s]) for s in impl.starts]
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
