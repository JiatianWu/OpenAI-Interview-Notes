# 内存分配器

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 困难 | SWE · MLE · RE | data-structure, intervals, balanced-bst | 3 个部分 / 75 分钟 |
<!-- meta:end -->

## 题目

一个容量为 `capacity` 字节的地址空间，是整数区间 `[0, capacity)`；其中每个地址在任意时刻要么已分配，要么空闲。
*块*（block）是一段极大的连续地址区间，整体已分配或整体空闲。由于 `free` 总会把新释放的块与相邻的空闲块合并，
两个空闲块永远不会彼此相邻。分配器会记住它分出的每个块的大小，所以 `free` 只需要传地址。用 Python 完成下面三个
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
allocate(5) -> 0, allocate(5) -> 5, allocate(5) -> 10, allocate(5) -> 15, allocate(5) -> 20   (地址空间全部分配)

free(5)    # 两侧邻居都已分配                        -> 空闲：[5, 10)
free(10)   # [5, 10) 在地址 10 处相邻                 -> 空闲：[5, 15)
free(20)   # 两侧都没有空闲邻居                       -> 空闲：[5, 15), [20, 25)
free(15)   # 左边与 [5, 15) 相邻，右边与 [20, 25) 相邻  -> 空闲：[5, 25)
free(0)    # 右边与 [5, 25) 相邻                      -> 空闲：[0, 25)
```

### Part 2 —— O(log n) 的分配与释放

实现 `MemoryAllocatorLog`，构造函数与另外两个方法都与上面的 `MemoryAllocator` 相同，对任意输入返回相同的值、
抛出相同的错误——但 `allocate` 和 `free` 都要在 $O(\log n)$ 时间内完成，其中 $n$ 是当前跟踪的空闲块数量。
整个调用序列里 `allocate`、`free` 合计最多 $2 \times 10^5$ 次，`capacity` 最大到 $10^9$。可以使用第三方的有序
容器，例如 `sortedcontainers`；下面的参考解答只用标准库。

```py
class MemoryAllocatorLog:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

区分首次适配与只看大小的放置规则的例子：`capacity = 30`；依次调用
`allocate(12), allocate(3), allocate(6), allocate(9)`，返回 `0, 12, 15, 21`；接着 `free(0)` 和
`free(15)` 都没有合并任何邻居，因为它们的邻居（地址 12 和地址 21 处的块）仍然处于已分配状态，留下两个空闲块
`[0, 12)` 和 `[15, 21)`。`allocate(5)` 必须返回 `0`，即更低的地址，即便 `[15, 21)` 对大小为 5 的请求来说是
更贴合的块。

### Part 3 —— 最佳适配

实现 `BestFitAllocator`，构造函数、方法、错误和复杂度要求都与 `MemoryAllocatorLog` 相同，只是 `allocate(size)` 按
*最佳适配*（best fit）放置：在所有大小不小于 `size` 的空闲块中，取大小最小的那一个；大小相同的取起始地址最低的。
新块仍然从它所在空闲块的低端截取。

```py
class BestFitAllocator:
    def __init__(self, capacity: int) -> None: ...
    def allocate(self, size: int) -> int: ...
    def free(self, address: int) -> None: ...
```

例子：Part 2 的那组调用留下空闲块 `[0, 12)` 和 `[15, 21)`。这时 `allocate(5)` 返回 `15`，即更贴合的那个块，而首次适配
返回的是 `0`；之后空闲块是 `[0, 12)` 和 `[20, 21)`，`allocate(1)` 返回 `20`。

大小相同的例子：`capacity = 20`；五次 `allocate(4)` 返回 `0, 4, 8, 12, 16`；接着 `free(4)` 和 `free(12)` 留下
`[4, 8)` 和 `[12, 16)`，大小都是 4。`allocate(3)` 返回更低的地址 `4`；之后空闲块是 `[7, 8)` 和 `[12, 16)`，所以第二次
`allocate(3)` 返回 `12`。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手之前值得向面试官确认：失败的 `allocate` 和不合法的 `free` 怎样报告（这里假定是 `MemoryError` 和
`ValueError`），采用哪种放置规则、大小相同时怎么选（这里是先首次适配，再最佳适配，同样大小取最低地址），以及能否
使用第三方的有序容器（下面的代码不用，Part 3 会展示用了能省什么）。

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

加速 `free` 是简单的一半：把每个空闲块存进一棵按起始地址排序的树，它能在 $O(\log n)$ 内回答某个键的“前驱”和
“后继”，Part 1 的四种合并情形就变成恰好一次前驱查询和一次后继查询。

`allocate` 则要仔细选“用哪棵树”。按*大小*排序的树能回答“仍然 `>= size` 的最小块”（这就是最佳适配，Part 3），
但首次适配问的是它回答不了的问题：起始地址**最低**、且大小 `>= size` 的那个块——这同时涉及地址和大小两种顺序，
而按大小排序的树早已丢掉了地址信息。换成库里的容器也没有消除这个难点：按地址排序的 `SortedList` 能找邻居，按大小
排序的能找到足够大的最小块，但要在足够大的块里取地址最低的，两者都只能逐个扫描。这棵树还必须是真正的平衡树，而
不是普通的 Python 列表：`bisect.bisect_left` 能在 $O(\log n)$ 内找到插入位置，但 `list.insert` 在那个位置插入仍然要
移动后面的所有元素，不管位置是怎么找到的，都是 $O(n)$。

一棵树可以同时承担两个角色：按起始地址排序（这样合并查询仍是 $O(\log n)$），并在每个节点上额外维护*自身子树
内的最大块大小*。首次适配查询从根开始向下走：如果左子树的最大值 `>= size`，答案就在左子树里，因为左子树里的
地址都比当前节点小；否则，如果当前节点本身足够大，它就是答案，因为它是目前为止遇到的最小地址；否则答案（如果
存在）在右子树里——每一步都排除掉一整棵子树，查询代价是 $O(h)$，$`h`$ 为树高。下面的代码是一棵*树堆*（treap）：
一棵按地址排序的二叉搜索树，通过给每个节点一个独立的随机优先级、并借助 `split`/`merge` 这对操作维护优先级上
的大根堆性质，使树在期望意义下保持平衡；插入、删除，以及重新计算最大值这个附加信息，因此也都是期望 $O(\log n)$。
每个节点把排序用的 `key` 和 `start` 分开存放，因为 Part 3 会用另一个 key 复用同样的函数。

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

刻意构造的优先级序列可能让这棵树堆失衡；换成确定性的 AVL 树或红黑树可以消除这一点，代价是更多的簿记开销。

### Part 3

最佳适配就是在一棵按 `(size, start)` 这对值排序的树里做一次查找：这对值先比大小、再比起始地址，所以从 `(size, 0)`
起往上的第一对，就是足够大的最小块；大小相同时，就是地址最低的那个——同样大小取最低地址不需要额外的代码。
Part 2 那棵按地址排序的树堆保留不动，因为 `free` 仍然需要某个地址的邻居；按大小排序的树是同一批块上的第二个索引。
块只会在 `_add` 和 `_remove` 里出现和消失，所以子类重写这两个方法就能让两棵树保持同步，再用 `_pick` 换掉放置规则。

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

用库里的容器，同一个分配器会更短：`SortedList` 充当按大小排序的索引，两个哈希表按精确地址找到被释放块的邻居，
于是不再需要按地址排序的树。下面的验证代码不运行这个代码块。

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

### 追问

- **对齐。** 要让地址都是某个 `a`（如 8）的倍数，截取块之前把 `size` 向上取整到 `a` 的倍数，后面那个块也就从
  对齐地址开始。
- **Realloc。** 原地扩大只有在后面紧跟足够大的空闲块时才行得通；否则内容必须拷贝到 `allocate` 给出的新块，
  调用者看到的是一个新地址。
- **线程安全。** 给整个分配器加一把锁最简单也最正确；按大小分类拆成多把锁则需要加锁顺序，因为 `free`
  可能碰到别的分类管理的邻居块。
- **外部碎片。** 分级空闲链表把每个请求导向大小相同的一组块；*伙伴系统*（buddy system）让每个块的大小都是 2 的幂，
  释放的块的“伙伴”翻转地址的某一位就能找到，合并因此是 $O(1)$，代价是每个请求都要向上取整。
- **大小存在哪里。** 真实的分配器把它放在返回地址前的一小段头部，所以 `free(address)` 读一次就能拿到；本文里这个
  角色由 `allocated` 映射扮演。

<details>
<summary>验证代码（可运行）</summary>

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
