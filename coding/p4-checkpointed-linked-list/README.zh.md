# 带检查点的链表

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | linked-list, data-structure, indexing | 3 个部分 / 60 分钟 | 现场面 |
<!-- meta:end -->

## 题目

*向量*（vector）就是动态数组，类似 C++ 的 `std::vector` 或 Java 的 `ArrayList`。它保存一个有序的字符串序列 `a[0], ..., a[n-1]`，其中 `n >= 0`；`n` 是向量的*大小*（size），`a[i]` 里的 `i` 是元素的*下标*（index）。本题要实现一个向量，它的元素存放在*单向链表*（singly linked list）里：每个元素放在一个*结点*（node）里，结点恰好有两个字段，`value`（字符串）和 `next`（指向另一个结点的引用，或者 `None`）。向量对象保存 `head`，它指向链的两个*端点结点*（end node）之一，从 `head` 沿 `next` 走下去，每个结点正好经过一次；哪一端作为头由实现决定。元素不能存放在 Python 的 `list` 或其他任何容器里，结点也不能有这两个字段之外的字段。操作如下：

- `add(index, value)`，要求 `0 <= index <= n`：插入 `value`，使它成为 `a[index]`，原来的 `a[index], ..., a[n-1]` 依次移到下标 `index+1, ..., n`。`index` 取其他值时抛出 `IndexError`。
- `get(index)`，要求 `0 <= index < n`：返回 `a[index]`。`index` 取其他值（包括负数）时抛出 `IndexError`。
- `len(v)` 返回 `n`。

### Part 1 —— 普通单向链表

`head` 是存放 `a[0]` 的结点。实现 `LinkedVector`，`add` 和 `get` 的时间可以是 $`O(n)`$。

```py
class LinkedVector:
    def __init__(self) -> None: ...
    def __len__(self) -> int: ...
    def add(self, index: int, value: str) -> None: ...
    def get(self, index: int) -> str: ...
```

示例：

```text
v = LinkedVector()
add(0, "pear")    # [pear]
add(1, "fig")     # [pear, fig]
add(1, "plum")    # [pear, plum, fig]
get(1)            # "plum"
add(3, "kiwi")    # [pear, plum, fig, kiwi]
add(0, "lime")    # [lime, pear, plum, fig, kiwi]
get(4)            # "kiwi"
get(5)            # IndexError
add(7, "x")       # IndexError
```

### Part 2 —— 精确的检查点

构造函数传入一个正整数 `k`，作为固定的检查点间距；`k` 不是正的 `int` 时抛出 `ValueError`。向量还要维护 `checkpoints`，它是一个由结点组成的 Python `list`：对每个满足 `j*k < n` 的 `j`，`checkpoints[j]` 是存放 `a[j*k]` 的结点。所以 `checkpoints` 有 `ceil(n/k)` 项，`n = 0` 时为空。每次调用 `add` 之后，这个性质都必须成立。`head` 指向链的一个端点结点，`n = 0` 时为 `None`。

实现 `CheckpointVector(k)`，满足下面的代价上限，其中一次*链接读取*（link read）指读取一次 `next` 字段。

- `get` 最多做 `k - 1` 次链接读取。
- `add` 最多做 `k + ceil(n/k)` 次链接读取，时间为 $`O(n/k + k)`$，除了 `checkpoints` 列表之外只用 $`O(1)`$ 的额外空间。特别是，`add` 不能靠遍历整条链来重建 `checkpoints`。

```py
class CheckpointVector:
    def __init__(self, k: int) -> None: ...
    k: int                  # the spacing
    head: Node              # an end node; None when n = 0
    checkpoints: list       # checkpoints[j] is the node holding a[j*k]
    def __len__(self) -> int: ...
    def add(self, index: int, value: str) -> None: ...
    def get(self, index: int) -> str: ...
```

示例（`k = 3`），注释里列出各检查点存放的值：

```text
add "a", "b", ..., "g" at indices 0, 1, ..., 6    # [a b c d e f g]   checkpoints: a d g   （下标 0 3 6）
add(1, "X")                                       # [a X b c d e f g] checkpoints: a c f
add(8, "h")                                       # [a X b c d e f g h]   checkpoints: a c f
add(9, "i")                                       # [a X b c d e f g h i] checkpoints: a c f i   （下标 9 是新增的）
```

### Part 3 —— 自己选间距

这一部分不给出 `k`。实现 `AutoVector()`，它自己选择间距，间距可以通过属性 `k` 读取。每次调用之后，向量都要对当前的 `k` 保持 Part 2 的不变式；只要 `n >= 1`，`k` 就是满足 $`\sqrt{n} \le k \le 2\sqrt{n}`$ 的整数。`get` 最多做 `k - 1` 次链接读取，也就是 $`O(\sqrt{n})`$。从空向量开始，任意 `m` 次调用总共做 $`O(m\sqrt{m})`$ 次链接读取，总时间也是这个量级。

```py
class AutoVector:
    def __init__(self) -> None: ...
    k: int                  # the current spacing, chosen by the vector
    def add(self, index: int, value: str) -> None: ...
    def get(self, index: int) -> str: ...
```

示例：对 `i = 0, ..., 9` 依次执行 `add(i, "v" + str(i))` 之后，`n = 10`，`k` 可以是 `{4, 5, 6}` 中的任何一个；`k = 4` 时，各检查点存放的是 `v0, v4, v8`。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前要和面试官确认的几点：`index == n` 是合法的 `add`（追加），负下标是错误；哪一端作为头由实现决定，而 Part 2 依赖这个选择。

### Part 1

从头结点开始往后走。`add` 要插在位置 `index-1` 之后，需要找到前驱结点，所以提前一个结点停下；只有 `index == 0` 时没有前驱。

```python
class Node:
    __slots__ = ("value", "next")

    def __init__(self, value: str, next: "Node | None" = None):
        self.value = value
        self.next = next


class LinkedVector:
    """Part 1: head holds element 0, every operation walks from the head."""

    def __init__(self) -> None:
        self.head = None
        self._n_items = 0

    def __len__(self) -> int:
        return self._n_items

    def _node_at(self, i: int) -> Node:
        node = self.head
        for _ in range(i):
            node = node.next
        return node

    def add(self, index: int, value: str) -> None:
        if not 0 <= index <= self._n_items:  # warning: index == n is allowed (append), index == -1 is not
            raise IndexError(index)
        if index == 0:  # warning: no predecessor, the new node becomes the head
            self.head = Node(value, self.head)
        else:
            prev = self._node_at(index - 1)  # we insert after the predecessor, so we stop one node early
            prev.next = Node(value, prev.next)
        self._n_items += 1

    def get(self, index: int) -> str:
        if not 0 <= index < self._n_items:
            raise IndexError(index)
        return self._node_at(index).value
```

两个操作的代价都是 $`O(n)`$。

### Part 2

**为什么头必须是最后一个元素。** 设在 `index = i` 处插入。下标不小于 `i` 的元素，下标都加一，而结点本身不会移动。所以对每个 `j*k > i`，插入之后的 `checkpoints[j]` 应当是插入前存放 `a[j*k - 1]` 的结点，也就是旧检查点在下标顺序上的*前驱*。如果 `next` 通向更大的下标（头存放 `a[0]`），结点就没法走到它的前驱：每个检查点都要走最多 `k` 条链接才能找到前驱，总共 $`O(n)`$；而把检查点前面的结点也存下来，只是把同样的问题往前挪了一个结点。如果让头存放 `a[n-1]`，并让存放 `a[m]` 的结点的 `next` 指向存放 `a[m-1]` 的结点，那么下标顺序上的前驱就是 `next`，之后的每个检查点只需一次链接读取就能移到位。

**不变式。** 链是 `head = node(a[n-1]) -> node(a[n-2]) -> ... -> node(a[0]) -> None`，并且 `checkpoints[j] = node(a[j*k])`。

**`add(i, v)`，`i < n`。** 令 `anchor = node(a[i])`，`b` 是插入之后的序列：`m < i` 时 `b[m] = a[m]`；`b[i] = v`；`m > i` 时 `b[m] = a[m-1]`。

1. 在 `anchor` 后面链入新结点：`new.next = anchor.next`，`anchor.next = new`。这时链是 `node(a[n-1]) -> ... -> anchor -> new -> node(a[i-1]) -> ...`，正好是 `b` 的链（`anchor` 存放 `b[i+1]`，`new` 存放 `b[i]`）。`head` 存放 `b[n] = a[n-1]`，保持不变。
2. `j*k < i` 的检查点不变，因为 `b[j*k] = a[j*k]`，还是同一个结点。
3. `j*k = i` 的检查点原来是 `anchor`，而 `b[i]` 是 `new = anchor.next`。
4. `i < j*k <= n-1` 的检查点原来是 `node(a[j*k])`，它不是 `anchor`；`b[j*k] = a[j*k-1]` 就是它链接到的结点，第 1 步没有改动这条链接。所以第 3、4 步说的是同一件事：**第 1 步之后，对每个 `j >= ceil(i/k)`，`checkpoints[j] = checkpoints[j].next`**。
5. 如果 `n` 是 `k` 的倍数，`b` 就多出了下标 `n = (n/k)*k`，而 `b[n] = a[n-1]` 是旧的头，把它追加到 `checkpoints` 末尾。

`add(n, v)` 只是新建一个头，没有任何下标改变，再执行第 5 步，这时 `b[n] = v`。

**`get(i)`。** 在下标不小于 `i` 的检查点里，最近的是 `j = ceil(i/k)`，它存放 `a[j*k]`。链从大下标通向小下标，所以从这个检查点走 `j*k - i <= k-1` 条链接即可。如果 `j*k > n-1`，就没有这样的检查点；这时头存放 `a[n-1]`，走 `n-1-i < j*k - i <= k-1` 条链接就够了。

**`add` 的代价。** 走到 `anchor` 最多读 `k-1` 条链接，读 `anchor.next` 一条，每移动一个检查点读一条，最多 `ceil(n/k)` 条，所以时间是 $`O(n/k + k)`$。除了 `checkpoints` 列表，只额外保存常数个引用。

```python
class CheckpointVector:
    """Part 2: head holds the last element; node(a[m]).next is node(a[m-1]);
    checkpoints[j] is the node holding a[j*k]."""
    # an add at i moves every a[m] with m >= i up to m+1, and nodes never move,
    # so the new checkpoint j (j*k > i) is the node of a[j*k - 1], the predecessor of the old one
    # we put the head at a[n-1], so next is that predecessor and each checkpoint moves by one link read

    def __init__(self, k: int) -> None:
        if not isinstance(k, int) or isinstance(k, bool) or k < 1:
            raise ValueError("k must be a positive int")
        self.k = k
        self.head = None
        self.checkpoints = []
        self._n_items = 0

    def __len__(self) -> int:
        return self._n_items

    def _walk(self, node: Node, n_steps: int) -> Node:
        for _ in range(n_steps):
            node = node.next
        return node

    def _node_at(self, i: int) -> Node:
        j = -(-i // self.k)  # ceil(i / k): the nearest checkpoint at or above i
        if j < len(self.checkpoints):
            return self._walk(self.checkpoints[j], j * self.k - i)
        # warning: past the last checkpoint, we start from the head, which holds a[n-1]
        return self._walk(self.head, self._n_items - 1 - i)

    def get(self, index: int) -> str:
        if not 0 <= index < self._n_items:
            raise IndexError(index)
        return self._node_at(index).value

    def add(self, index: int, value: str) -> None:
        n, k = self._n_items, self.k
        if not 0 <= index <= n:
            raise IndexError(index)
        old_head = self.head
        if index == n:  # append: a new head, no index changes
            new = self.head = Node(value, old_head)
        else:
            # first we link the new node just below anchor
            anchor = self._node_at(index)  # holds a[index]; it will sit just above the new node
            new = Node(value, anchor.next)
            anchor.next = new  # warning: relink before shifting, the checkpoint at index itself moves to anchor.next
            # then every checkpoint at or above index takes one step toward smaller indices
            for j in range(-(-index // k), len(self.checkpoints)):
                self.checkpoints[j] = self.checkpoints[j].next
        if n % k == 0:  # index n is now occupied and is a multiple of k
            # warning: for index < n that node is the old head (a[n-1] moved up by one), not new
            self.checkpoints.append(new if index == n else old_head)
        self._n_items = n + 1
```

### Part 3

`k` 固定时，`n/k + k` 在 `k = sqrt(n)` 处取最小值 `2 sqrt(n)`，所以 `k` 要随 `n` 变化。让 `k` 始终是 2 的幂，并且满足 `n <= k*k`。如果下一次 `add` 会破坏这个条件（`n == k*k`），就在这次 `add` 之前把 `k` 加倍，再从存放 `a[n-1]` 的头一路走到 `a[0]`，用一次遍历重建 `checkpoints`。

- 每次调用之后 `n <= k*k` 都成立，所以 `k >= sqrt(n)`。刚加倍时 `n = (k/2)^2`，而 `n` 只增不减，所以 `k/2 <= sqrt(n)` 从此一直成立（`n >= 1` 时），也就是 `k <= 2 sqrt(n)`。
- 不触发重建的调用最多做 `k - 1 + 1 + ceil(n/k) <= 3 sqrt(n) + 1` 次链接读取（见 Part 2），`get` 最多做 `2 sqrt(n)` 次。
- 重建发生在 `n = 1, 4, 16, ..., 4^t` 时，每次重建做 `n` 次链接读取。`m` 次调用里，重建读取的总次数小于 `1 + 4 + ... + 4^t < 4m/3`（因为 `4^t < m`）。合起来是 $`O(m\sqrt{m})`$。

```python
class AutoVector(CheckpointVector):
    """Part 3: the spacing k is a power of two with n <= k*k, doubled when n reaches k*k."""
    # with a fixed k an add costs n/k + k, which is smallest (2 sqrt(n)) at k = sqrt(n), so k has to follow n
    # we keep n <= k*k and double k when n reaches k*k, so sqrt(n) <= k <= 2 sqrt(n)

    def __init__(self) -> None:
        super().__init__(1)

    def _rebuild(self) -> None:
        n, k = self._n_items, self.k
        checkpoints = [None] * -(-n // k)  # ceil(n / k) entries
        node, index = self.head, n - 1  # the head holds a[n-1]; we walk down to a[0]
        while node is not None:
            if index % k == 0:
                checkpoints[index // k] = node
            node, index = node.next, index - 1
        self.checkpoints = checkpoints

    def add(self, index: int, value: str) -> None:
        if self._n_items == self.k * self.k:
            self.k *= 2  # warning: double before the add, so that n + 1 <= k*k afterwards
            self._rebuild()  # O(n) once per doubling: amortised O(1) per add
        super().add(index, value)
```

### 追问

- 在同样精确的不变式下实现 `remove(index)`，需要把之后的每个检查点移到存放下一个更大下标的结点上。在现在这种链接方向下，那是*指向*检查点的结点，单向链表走不到它；如果头存放 `a[0]`，`add` 会遇到对称的问题。要同时支持这两个操作，每个结点都需要一条反向链接：用双向链表，无论往哪个方向移动，之后的每个检查点都只需一次链接读取，代价同样是 $`O(n/k + k)`$。
- 放宽要求的设计是展开链表（unrolled linked list）：一条由块组成的链，每块是最多 `k` 个字符串的数组，再加一棵记录各块大小的树状数组（Fenwick tree）。`get(i)` 用前缀和在 $`O(\log(n/k))`$ 内找到所在的块，再读出对应的槽位。`add` 在一个块内移动元素，用时 $`O(k)`$；更新树状数组用时 $`O(\log(n/k))`$；块超过 `k` 个元素时分裂成两半，这要用 $`O(n/k)`$ 重建树状数组，但对同一个块来说，每 `k/2` 次插入最多发生一次。`remove` 则对称地合并块。
- 加倍时的重建集中在一次调用里，代价是 $`O(n)`$。如果在当前的 `checkpoints` 继续使用的同时，每次调用顺带构建下一个列表的几项，就能把每次调用的最坏代价降到 $`O(\sqrt{n})`$。
- 除了 `n` 个结点，额外空间是 `ceil(n/k)` 个引用，在 Part 3 中约为 $`\sqrt{n}`$。`k` 取得越大，就越是用 `get` 和 `add` 的时间换更少的内存，极端情况是 `k >= n`，这时 `checkpoints` 只有一项。

<details>
<summary>验证代码（可运行）</summary>

```python
import math
import random


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


# Count every read of a `next` link, so that the link bounds in the statement can be asserted.
LINKS = [0]
_next_slot = Node.next


class CountingNode(Node):
    __slots__ = ()

    @property
    def next(self):
        LINKS[0] += 1
        return _next_slot.__get__(self)

    @next.setter
    def next(self, other):
        _next_slot.__set__(self, other)


RealNode, Node = Node, CountingNode


def chain(v):
    """All nodes from the head, followed through `next`."""
    out, node = [], v.head
    while node is not None:
        out.append(node)
        node = node.next
    return out


def check_state(v, model, k):
    """Independent check of the statement: size, contents, and checkpoints[j] holds index j*k."""
    n = len(model)
    nodes = chain(v)
    assert len(v) == n == len(nodes)
    assert len(v.checkpoints) == -(-n // k)
    values = [x.value for x in nodes]
    # the head is one of the two end nodes, so the chain reads the sequence in one of two directions
    if values == model and all(v.checkpoints[j] is nodes[j * k] for j in range(len(v.checkpoints))):
        return
    assert values == model[::-1], (values, model)
    assert all(v.checkpoints[j] is nodes[n - 1 - j * k] for j in range(len(v.checkpoints)))


def cp_values(v):
    return [x.value for x in v.checkpoints]


# --- Part 1: the example in the statement ---
v = LinkedVector()
v.add(0, "pear")
v.add(1, "fig")
v.add(1, "plum")
assert [v.get(i) for i in range(3)] == ["pear", "plum", "fig"]
v.add(3, "kiwi")
v.add(0, "lime")
assert [v.get(i) for i in range(5)] == ["lime", "pear", "plum", "fig", "kiwi"] and len(v) == 5
expect(IndexError, v.get, 5)
expect(IndexError, v.get, -1)
expect(IndexError, v.add, 6, "x")
expect(IndexError, v.add, -1, "x")

rng = random.Random(2024)
for _ in range(200):
    v, model = LinkedVector(), []
    for _ in range(rng.randint(0, 40)):
        index = rng.randint(0, len(model))
        word = rng.choice("abcdef")
        v.add(index, word)
        model.insert(index, word)
        assert [v.get(i) for i in range(len(model))] == model and len(v) == len(model)

# --- Part 2: the example in the statement ---
v = CheckpointVector(3)
for i, ch in enumerate("abcdefg"):
    v.add(i, ch)
assert cp_values(v) == ["a", "d", "g"]
v.add(1, "X")                                  # a X b c d e f g
assert cp_values(v) == ["a", "c", "f"]
v.add(8, "h")                                  # n = 9
assert cp_values(v) == ["a", "c", "f"]
v.add(9, "i")                                  # n = 10, index 9 is a multiple of 3
assert cp_values(v) == ["a", "c", "f", "i"]
assert "".join(v.get(i) for i in range(10)) == "aXbcdefghi"
expect(ValueError, CheckpointVector, 0)
expect(ValueError, CheckpointVector, -3)
expect(ValueError, CheckpointVector, 2.0)
expect(IndexError, v.add, 11, "x")
expect(IndexError, v.get, 10)
check_state(v, list("aXbcdefghi"), 3)


# --- Part 2: random operations against a Python list, with the link bounds ---
def exercise(make, steps, rng, bounds):
    v, model = make(), []
    for _ in range(steps):
        n = len(model)
        r = rng.random()
        if r < 0.65:
            index = rng.choice([0, n, rng.randint(0, n), rng.randint(0, n)])
            word = "w%d" % rng.randrange(8)          # repeated values on purpose
            k, before = v.k, LINKS[0]
            v.add(index, word)
            assert LINKS[0] - before <= bounds(n, k), (n, k, index)
            model.insert(index, word)
        elif r < 0.9 and n:
            index = rng.randrange(n)
            k, before = v.k, LINKS[0]
            assert v.get(index) == model[index]
            assert LINKS[0] - before <= k - 1
        else:
            expect(IndexError, v.add, rng.choice([-1, n + 1, n + 5]), "bad")
            expect(IndexError, v.get, rng.choice([-1, n, n + 3]))
        yield v, model


rng = random.Random(7)
ops = 0
for k in (1, 2, 3, 4, 5, 7, 8, 16):
    for _ in range(25):
        for v, model in exercise(lambda: CheckpointVector(k), rng.randint(1, 160), rng,
                                 lambda n, k: k + -(-n // k)):
            check_state(v, model, k)
            ops += 1
print("part 2 states checked:", ops)

# --- Part 3: the example in the statement ---
v = AutoVector()
for i in range(10):
    v.add(i, "v%d" % i)
assert 10 <= v.k * v.k <= 4 * 10 and v.k == 4
assert cp_values(v) == ["v0", "v4", "v8"]
check_state(v, ["v%d" % i for i in range(10)], v.k)


# --- Part 3: random operations; size bounds on k after every call, amortised link count ---
def part3_bounds(n, k):
    return 2 * k + -(-n // k) + n      # a call that doubles k also follows n links to rebuild


rng = random.Random(11)
for _ in range(60):
    for v, model in exercise(AutoVector, rng.randint(1, 300), rng, part3_bounds):
        n = len(model)
        if n:
            assert n <= v.k * v.k <= 4 * n and v.k & (v.k - 1) == 0, (n, v.k)
        check_state(v, model, v.k)

m = 3000
v, total = AutoVector(), 0
rebuilds = []
original_rebuild = v._rebuild
v._rebuild = lambda: (rebuilds.append(len(v)), original_rebuild())
for i in range(m):
    before = LINKS[0]
    v.add(rng.randint(0, i), "x")
    assert v.get(rng.randrange(i + 1)) == "x"
    total += LINKS[0] - before
assert rebuilds == [1, 4, 16, 64, 256, 1024], rebuilds
assert total <= 4 * m * math.isqrt(m), total
print("part 3 links for", m, "adds and gets:", total, "<=", 4 * m * math.isqrt(m))

Node = RealNode
print("all checks passed")
```

</details>

</details>
