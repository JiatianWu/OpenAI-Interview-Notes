# 带检查点的链表

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★☆☆☆ | 中等 | SWE | linked-list, data-structure, indexing | 3 个部分 / 60 分钟 | 现场面 |
<!-- meta:end -->

## 题目

*向量*（vector，即动态数组，类似 C++ 的 `std::vector` 或 Java 的 `ArrayList`）保存一个有序的字符串序列 `a[0], ..., a[n-1]`（`n >= 0`），其中 `n` 是向量的*大小*（size），`a[i]` 中的 `i` 是元素的*下标*（index）。

本题要求用*单向链表*（singly linked list）实现该向量，存储约束如下：

- 每个元素存放在一个*节点*（node）中，节点恰好只有两个字段：`value`（字符串）和 `next`（指向另一个节点的引用，或 `None`），不得携带其他字段。
- 向量对象保存 `head`，指向链表的两个*端点节点*（end node）之一，使从 `head` 沿 `next` 遍历能恰好访问每个节点一次；将哪一端作为头节点由实现自行决定。
- 元素不得存放在 Python 的 `list` 或其他任何容器中。

需要支持的操作如下：

- `add(index, value)`（要求 `0 <= index <= n`）：插入 `value` 使其成为 `a[index]`，原来的 `a[index], ..., a[n-1]` 依次后移至下标 `index+1, ..., n`；其他 `index` 抛出 `IndexError`。
- `get(index)`（要求 `0 <= index < n`）：返回 `a[index]`；其他 `index`（包括负数）抛出 `IndexError`。
- `len(v)`：返回当前大小 `n`。

<details>
<summary>English Original</summary>

A *vector* (a dynamic array, like `std::vector` in C++ or `ArrayList` in Java) holds an ordered sequence of
`n >= 0` strings `a[0], ..., a[n-1]`; `n` is its *size*, and `i` in `a[i]` is the element's *index*.
Implement a vector whose elements are stored in a *singly linked list*: each element lives in a *node* with exactly
two fields, `value` (the string) and `next` (a reference to another node, or `None`). The vector object holds
`head`, a reference to one of the two *end nodes* of the chain, so that following `next` from `head` visits every node
once; which end is the head is up to the implementation. Elements may not be kept in a Python `list` or any
other container, and nodes carry no field besides these two. The operations are:

- `add(index, value)` for `0 <= index <= n`: inserts `value` so that it becomes `a[index]`; the old `a[index], ..., a[n-1]`
  move to indices `index+1, ..., n`. Any other `index` raises `IndexError`.
- `get(index)` for `0 <= index < n`: returns `a[index]`. Any other `index`, negative ones included, raises `IndexError`.
- `len(v)` returns `n`.

</details>

### Part 1 —— 普通单向链表

`head` 指向存放 `a[0]` 的节点。实现 `LinkedVector`，`add` 和 `get` 的时间复杂度可以是 $`O(n)`$。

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

<details>
<summary>English Original</summary>

`head` is the node holding `a[0]`. Implement `LinkedVector`; `add` and `get` may take $O(n)$ time.

Example:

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

</details>

### Part 2 —— 精确的检查点

构造函数接收一个正整数 `k` 作为固定的检查点间距（若 `k` 不是正整数 `int`，抛出 `ValueError`）。除链表外，向量还维护一个由节点组成的 Python `list`，名为 `checkpoints`：

- 对每个满足 `j*k < n` 的非负整数 `j`，`checkpoints[j]` 必须是存放 `a[j*k]` 的节点。
- 因此 `checkpoints` 有 `ceil(n/k)` 项（`n = 0` 时为空），且该不变式在每次 `add` 后都必须成立。
- `head` 指向链表的一个端点节点（`n = 0` 时为 `None`）。

实现 `CheckpointVector(k)`，满足以下代价上限（一次*链接读取*（link read）指读取一次 `next` 字段）：

- `get` 最多执行 `k - 1` 次链接读取。
- `add` 最多执行 `k + ceil(n/k)` 次链接读取，时间复杂度为 $`O(n/k + k)`$，除 `checkpoints` 列表外仅使用 $`O(1)`$ 额外空间；特别地，不得通过遍历整条链表来重建 `checkpoints`。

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

<details>
<summary>English Original</summary>

Fix a positive integer `k`, given to the constructor (`ValueError` if it is not a positive `int`). The vector also
keeps `checkpoints`, a Python `list` of nodes in which `checkpoints[j]` is the node holding `a[j*k]`, for every `j`
with `j*k < n`. So `checkpoints` has `ceil(n/k)` entries, none when `n = 0`, and this must hold after every call to
`add`. Implement `CheckpointVector(k)` with the cost bounds below, where a *link read* is one read of a `next` field.

- `get` performs at most `k - 1` link reads.
- `add` performs at most `k + ceil(n/k)` link reads, takes $O(n/k + k)$ time and $O(1)$ extra space besides the
  `checkpoints` list. In particular it may not rebuild `checkpoints` by walking the whole chain.

Example with `k = 3`, showing the values the checkpoints hold:

```text
add "a", "b", ..., "g" at indices 0, 1, ..., 6    # [a b c d e f g]   checkpoints: a d g   (indices 0 3 6)
add(1, "X")                                       # [a X b c d e f g] checkpoints: a c f
add(8, "h")                                       # [a X b c d e f g h]   checkpoints: a c f
add(9, "i")                                       # [a X b c d e f g h i] checkpoints: a c f i   (index 9 is new)
```

</details>

### Part 3 —— 自动选择间距

本部分不再传入 `k`。实现 `AutoVector()`，由向量自动选择间距并通过属性 `k` 暴露，且满足以下要求：

- 每次调用后，对当前的 `k` 始终保持 Part 2 的不变式；当 `n >= 1` 时，`k` 须为满足 $`\sqrt{n} \le k \le 2\sqrt{n}`$ 的整数。
- `get` 最多执行 `k - 1` 次链接读取，即 $`O(\sqrt{n})`$。
- 从空向量出发，任意 `m` 次调用总共执行 $`O(m\sqrt{m})`$ 次链接读取，总时间复杂度同阶。

```py
class AutoVector:
    def __init__(self) -> None: ...
    k: int                  # the current spacing, chosen by the vector
    def add(self, index: int, value: str) -> None: ...
    def get(self, index: int) -> str: ...
```

示例：对 `i = 0, ..., 9` 依次执行 `add(i, "v" + str(i))` 之后（`n = 10`），`k` 取 `{4, 5, 6}` 中任意值均合法；当 `k = 4` 时，各检查点依次存放 `v0, v4, v8`。

<details>
<summary>English Original</summary>

No `k` is given. Implement `AutoVector()`, which chooses its own spacing, readable as the attribute `k`, and keeps the
Part 2 invariant for the current `k` after every call. After every call with `n >= 1`, `k` is an integer with
$\sqrt{n} \le k \le 2\sqrt{n}$. `get` performs at most `k - 1` link reads, so $O(\sqrt{n})$; any sequence of `m` calls
starting from the empty vector performs $O(m\sqrt{m})$ link reads and takes that much time in total.

Example: after `add(i, "v" + str(i))` for `i = 0, ..., 9` (`n = 10`), any `k` in `{4, 5, 6}` is allowed; with `k = 4`
the checkpoints hold `v0, v4, v8`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认两点：`index == n` 是合法的 `add`（末尾追加），而负下标必须报错；链表哪一端作为 `head` 由实现决定，而 Part 2 的解法正依赖于这一选择。

<details>
<summary>English Original</summary>

Points to confirm: `index == n` is a valid `add` (append) and negative indices are errors; the choice of which end
the head is belongs to the implementation, and Part 2 depends on it.

</details>

### Part 1

从头节点出发向后遍历。插入到 `index` 时，`add` 把新节点接在它的前驱（存放 `a[index-1]` 的节点）之后，所以遍历要提前一步停下；只有 `index == 0` 时没有前驱，这时新节点成为头节点。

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
        """Returns the node holding a[i] by walking i links from head."""
        node = self.head
        for _ in range(i):
            node = node.next
        return node

    def add(self, index: int, value: str) -> None:
        """Inserts value at index, shifting elements from index onward right.
        Raises IndexError unless 0 <= index <= len(self)."""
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

两个操作的时间复杂度均为 $`O(n)`$。

<details>
<summary>English Original</summary>

Walk from the head. To insert at `index`, `add` links the new node after its predecessor, the node holding
`a[index-1]`, so the walk stops one node early; `index == 0` is the only case without a predecessor, and there the new
node becomes the head.

Both operations cost $O(n)$.

</details>

### Part 2

**思路**：在下标 `i` 处插入后，从 `i` 起的每个元素下标都加 1，但节点本身不移动，所以 `i` 之后的每个检查点都要换到另一个节点上。如果每个检查点只用一次链接读取就能换好，`add` 就很便宜，而能不能做到取决于链表的方向。

**检查点要换到哪里**：插入之后，对每个 `j*k > i`，下标 `j*k` 上的元素是插入前位于 `j*k - 1` 的那个。所以新的 `checkpoints[j]` 是插入前存放 `a[j*k - 1]` 的节点，也就是旧检查点在下标顺序上的*前驱*（predecessor in index order）。

**为什么头节点必须是最后一个元素**：若按常规方向让 `head` 存放 `a[0]`，`next` 从 `a[m]` 指向 `a[m+1]`，即指向更大的下标，节点无法回退到前驱。要找到前驱，得从前一个检查点出发走最多 `k` 条链接，所有检查点合计 $`O(n)`$；即使改存检查点前面的那个节点，也只是把同样的问题往前推了一个节点。所以我们把链表反过来：`head` 存放 `a[n-1]`，存放 `a[m]` 的节点的 `next` 指向存放 `a[m-1]` 的节点。这样下标顺序上的前驱恰好就是 `next`，后面的每个检查点只需 1 次链接读取就能换好。

**不变式**：链表方向为 `head = node(a[n-1]) -> node(a[n-2]) -> ... -> node(a[0]) -> None`，且 `checkpoints[j] = node(a[j*k])`。

**`add(i, v)`（`i < n`）**：令 `anchor = node(a[i])`，记插入后的序列为 `b`（`m < i` 时 `b[m] = a[m]`；`b[i] = v`；`m > i` 时 `b[m] = a[m-1]`）：

1. 在 `anchor` 之后链入新节点：`new.next = anchor.next`，`anchor.next = new`。此时链表变为 `node(a[n-1]) -> ... -> anchor -> new -> node(a[i-1]) -> ...`，恰好对应 `b`（`anchor` 存放 `b[i+1]`，`new` 存放 `b[i]`），而 `head` 仍指向 `b[n] = a[n-1]`。
2. 然后把所有 `j >= ceil(i/k)` 的检查点各移动一条链接：**`checkpoints[j] = checkpoints[j].next`**。满足 `j*k < i` 的检查点不动，因为 `b[j*k] = a[j*k]` 仍是原节点；其余的检查点这样移动正好到位：
   - `j*k = i`：检查点原本是 `anchor`，而 `b[i]` 是 `new = anchor.next`。这就是第 1 步必须先做的原因：在它之前，`anchor.next` 还是原来的下一个节点。
   - `i < j*k <= n-1`：检查点原本是 `node(a[j*k])`（不是 `anchor`），而 `b[j*k] = a[j*k-1]` 正是它 `next` 指向的节点，第 1 步没有改动这条链接。
3. 若 `n` 是 `k` 的倍数，大小变成 `n + 1` 后多出的下标 `n` 需要一个新检查点。`b[n] = a[n-1]` 是旧的头节点，所以把 `old_head` 追加到 `checkpoints` 末尾。

对于 `add(n, v)`（末尾追加）：只需新建头节点，已有下标都不变，再按第 3 步追加 `b[n] = v`，也就是新节点。

`k = 3` 的例子，链从 `head` 起读：

```text
调用            从 head 起的链         检查点
add a, ..., g   g f e d c b a          a d g
add(1, "X")     g f e d c b X a        a c f      X 接在 anchor b 后面；checkpoints[1]：d → c，checkpoints[2]：g → f
add(8, "h")     h g f e d c b X a      a c f      新 head h；n = 8 不是 3 的倍数
add(9, "i")     i h g f e d c b X a    a c f i    新 head i；n = 9 是 3 的倍数，追加 i
```

**`get(i)`**：在下标不小于 `i` 的检查点中，最近的是 `j = ceil(i/k)`（存放 `a[j*k]`）。由于链表从大下标指向小下标，从此出发走 `j*k - i <= k-1` 步即可到达。若 `j*k > n-1`（不存在这样的检查点），则从 `head`（存放 `a[n-1]`）出发，只需 `n-1-i < j*k - i <= k-1` 步。

**`add` 的代价**：定位 `anchor` 最多读 `k-1` 条链接，读取 `anchor.next` 占 1 条，随后每个需右移的检查点各读 1 条（最多 `ceil(n/k)` 条），总时间为 $`O(n/k + k)`$。除 `checkpoints` 列表外，仅使用常数个临时引用。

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
        """Returns the node reached by following next n_steps times from node."""
        for _ in range(n_steps):
            node = node.next
        return node

    def _node_at(self, i: int) -> Node:
        """Returns the node holding a[i] by walking down from the nearest checkpoint at or above i
        (or head if i lies past the last checkpoint)."""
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
        """Inserts value at index and updates checkpoints in O(n/k + k) time.
        Raises IndexError unless 0 <= index <= len(self)."""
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

<details>
<summary>English Original</summary>

**The idea.** An insert at index `i` gives every element from `i` on an index one higher, but the nodes stay where
they are, so every checkpoint above `i` has to move to another node. The add stays cheap if each checkpoint can move
with a single link read, and the direction of the chain decides whether it can.

**Where a checkpoint moves.** After the insert, index `j*k`, for `j*k > i`, holds the element that was at `j*k - 1`.
So the new `checkpoints[j]` is the node that held `a[j*k - 1]`: the *predecessor in index order* of the old
checkpoint.

**Why the head must be the last element.** With the head at `a[0]`, `next` leads from `a[m]` to `a[m+1]`, toward
larger indices, and a node cannot step back to its predecessor. Finding it takes a walk of up to `k` links from the
previous checkpoint, $O(n)$ over all checkpoints, and storing the nodes before the checkpoints only moves the problem
one node back. So we turn the chain around: the head holds `a[n-1]`, and `next` of the node holding `a[m]` leads to
the node holding `a[m-1]`. The predecessor in index order is then simply `next`, and every later checkpoint moves by
one link read.

**The invariant.** The chain is `head = node(a[n-1]) -> node(a[n-2]) -> ... -> node(a[0]) -> None`, and
`checkpoints[j] = node(a[j*k])`.

**`add(i, v)` with `i < n`.** Let `anchor = node(a[i])` and let `b` be the sequence after the insertion:
`b[m] = a[m]` for `m < i`, `b[i] = v`, `b[m] = a[m-1]` for `m > i`.

1. Link a new node after `anchor`: `new.next = anchor.next`, `anchor.next = new`. The chain now reads
   `node(a[n-1]) -> ... -> anchor -> new -> node(a[i-1]) -> ...`, which is the chain of `b` (`anchor` holds `b[i+1]`,
   `new` holds `b[i]`), and `head`, which holds `b[n] = a[n-1]`, is unchanged.
2. Then move every checkpoint with `j >= ceil(i/k)` by one link: **`checkpoints[j] = checkpoints[j].next`**. A
   checkpoint with `j*k < i` stays, since `b[j*k] = a[j*k]` is the same node, and for the others the move is right:
   - `j*k = i`: the checkpoint was `anchor`, and `b[i]` is `new = anchor.next`. This is why step 1 comes first:
     before it, `anchor.next` is still the old next node.
   - `i < j*k <= n-1`: the checkpoint was `node(a[j*k])`, not `anchor`, and `b[j*k] = a[j*k-1]` is the node it links
     to, a link that step 1 did not change.
3. If `n` is a multiple of `k`, index `n`, which exists now that the size is `n + 1`, needs a new checkpoint.
   `b[n] = a[n-1]` is the old head, so `old_head` is appended.

`add(n, v)` is a new head with no index changing, plus step 3 with `b[n] = v`, the new node.

The example with `k = 3`, with the chain read from the head:

```text
call            chain from head        checkpoints
add a, ..., g   g f e d c b a          a d g
add(1, "X")     g f e d c b X a        a c f      X after anchor b; checkpoints[1]: d -> c, checkpoints[2]: g -> f
add(8, "h")     h g f e d c b X a      a c f      new head h; n = 8 is not a multiple of 3
add(9, "i")     i h g f e d c b X a    a c f i    new head i; n = 9 is a multiple of 3, append i
```

**`get(i)`.** The nearest checkpoint at or above `i` is `j = ceil(i/k)`, holding `a[j*k]`, and the chain leads from larger
to smaller indices, so walk `j*k - i <= k-1` links. If `j*k > n-1` there is no such checkpoint; the head holds `a[n-1]`,
and `n-1-i < j*k - i <= k-1` links suffice.

**Cost of `add`.** At most `k-1` links to reach `anchor`, one for `anchor.next`, and one per shifted checkpoint, at most
`ceil(n/k)`: $O(n/k + k)$ time. Besides the `checkpoints` list, only a constant number of references are kept.

</details>

### Part 3

**思路**：在固定间距 `k` 下，一次 `add` 大约要 `n/k + k` 次链接读取（Part 2），它在 `k = sqrt(n)` 处取到最小值 `2 sqrt(n)`，因此 `k` 必须随着 `n` 的增长而调整。

**规则**：让 `k` 始终取 2 的幂并维护 `n <= k*k`：每当某次 `add` 即将打破该条件（即 `n == k*k`）时，先将 `k` 加倍，再从存放 `a[n-1]` 的头节点一路遍历至 `a[0]`，单趟重建 `checkpoints`。例子里，第二次 `add` 之前（`n = 1`）`k` 从 1 加倍到 2，第五次 `add` 之前（`n = 4`）从 2 加倍到 4；到 `n = 10` 时仍是 4，各检查点存放 `v0, v4, v8`。

- **范围保证**：每次调用后始终有 `n <= k*k`，即 `k >= sqrt(n)`；每次刚加倍时有 `n = (k/2)^2`，且 `n` 只增不减，因此只要 `n >= 1` 便始终有 `k/2 <= sqrt(n)`，即 `k <= 2 sqrt(n)`。
- **单次常规代价**：不触发重建的 `add` 最多执行 `k - 1 + 1 + ceil(n/k)` 次链接读取（由 Part 2）。由于 `k <= 2 sqrt(n)` 且 `ceil(n/k) <= n/k + 1 <= sqrt(n) + 1`，这不超过 `3 sqrt(n) + 1`；`get` 最多执行 `k - 1 < 2 sqrt(n)` 次。
- **均摊重建代价**：重建发生在 `n` 达到 `k*k` 时（`k = 1, 2, 4, ...`），即 `n = 1, 4, 16, ..., 4^t`，每次消耗 `n` 次链接读取。`n = 4^t` 时的重建发生在 `4^t` 次 `add` 之后，所以在 `m` 次调用内 `4^t < m`，重建合计少于 `1 + 4 + ... + 4^t < 4m/3` 次链接读取。每次调用的其他链接读取最多 `3 sqrt(m) + 1` 次（因为 `n <= m`），所以总代价为 $`O(m\sqrt{m})`$。

```python
class AutoVector(CheckpointVector):
    """Part 3: the spacing k is a power of two with n <= k*k, doubled when n reaches k*k."""
    # with a fixed k an add costs n/k + k, which is smallest (2 sqrt(n)) at k = sqrt(n), so k has to follow n
    # we keep n <= k*k and double k when n reaches k*k, so sqrt(n) <= k <= 2 sqrt(n)

    def __init__(self) -> None:
        super().__init__(1)

    def _rebuild(self) -> None:
        """Rebuilds checkpoints for the current spacing k in one walk from head down to a[0]."""
        n, k = self._n_items, self.k
        checkpoints = [None] * -(-n // k)  # ceil(n / k) entries
        node, index = self.head, n - 1  # the head holds a[n-1]; we walk down to a[0]
        while node is not None:
            if index % k == 0:
                checkpoints[index // k] = node
            node, index = node.next, index - 1
        self.checkpoints = checkpoints

    def add(self, index: int, value: str) -> None:
        """Doubles k and rebuilds checkpoints when n == k*k, then inserts value at index.
        Raises IndexError unless 0 <= index <= len(self)."""
        if self._n_items == self.k * self.k:
            self.k *= 2  # warning: double before the add, so that n + 1 <= k*k afterwards
            self._rebuild()  # O(n) once per doubling: amortised O(1) per add
        super().add(index, value)
```

<details>
<summary>English Original</summary>

**The idea.** With a fixed `k`, an add costs about `n/k + k` link reads (Part 2), which is smallest, `2 sqrt(n)`, at
`k = sqrt(n)`, so `k` has to follow `n` as the vector grows.

**The rule.** Keep `k` a power of two with `n <= k*k`: before an `add` that would break it (`n == k*k`), double `k`
and rebuild `checkpoints` in one walk from the head, which holds `a[n-1]`, down to `a[0]`. In the example, `k` doubles
from 1 to 2 before the second add (at `n = 1`) and from 2 to 4 before the fifth (at `n = 4`); at `n = 10` it is still
4, and the checkpoints hold `v0, v4, v8`.

- `n <= k*k` holds after every call, so `k >= sqrt(n)`. Right after a doubling `n = (k/2)^2`, and `n` only grows, so
  `k/2 <= sqrt(n)` for good (for `n >= 1`): `k <= 2 sqrt(n)`.
- An add that does not rebuild costs at most `k - 1 + 1 + ceil(n/k)` link reads (Part 2), which is at most
  `3 sqrt(n) + 1` since `k <= 2 sqrt(n)` and `ceil(n/k) <= n/k + 1 <= sqrt(n) + 1`; a `get` costs at most
  `k - 1 < 2 sqrt(n)`.
- Rebuilds happen when `n` reaches `k*k` for `k = 1, 2, 4, ...`, that is at `n = 1, 4, 16, ..., 4^t`, each costing `n`
  link reads. The rebuild at `n = 4^t` comes after `4^t` adds, so over `m` calls `4^t < m`, and the rebuilds cost less
  than `1 + 4 + ... + 4^t < 4m/3` link reads in all. Every call adds at most `3 sqrt(m) + 1` other link reads, as
  `n <= m`, so the total is $O(m\sqrt{m})$.

</details>

### 追问

- **同时支持 `remove(index)`**：在相同精确不变式下，`remove(index)` 需要将后续每个检查点移向存放下一个更大下标的节点。在当前反向链表中，那是*指向*该检查点的节点，单向链表无法直接到达；若改为 `head` 存放 `a[0]`，则 `add` 会遇到对称的困境。要同时高效支持 `add` 和 `remove`，需使用双向链表（doubly linked list），使两个方向的检查点平移均只需 1 次链接读取，代价仍为 $`O(n/k + k)`$。
- **放宽结构限制（展开链表，unrolled linked list）**：维护一条由块组成的链表（每块为最多 `k` 个字符串的数组），外加一棵记录各块大小的树状数组（Fenwick tree）。`get(i)` 通过前缀和在 $`O(\log(n/k))`$ 内定位所在块并直接读槽位；`add` 在单个块内移动元素耗时 $`O(k)`$、更新树状数组耗时 $`O(\log(n/k))`$，块满后分裂为两半（重建树状数组耗时 $`O(n/k)`$，但同一块每 `k/2` 次插入最多触发一次）；`remove` 对称地合并块。
- **去均摊化（消除单次 $`O(n)`$ 尖峰）**：加倍重建集中在单次调用中会造成 $`O(n)`$ 延迟尖峰；可以在继续使用旧 `checkpoints` 的同时，在后续每次调用中渐进构建新 `checkpoints` 的若干项，从而将单次最坏代价压到 $`O(\sqrt{n})`$。
- **时间与空间权衡**：除 `n` 个节点外，额外空间为 `ceil(n/k)` 个节点引用（Part 3 中约 $`\sqrt{n}`$）。增大 `k` 相当于用更高的 `get` / `add` 耗时换取更小的内存开销，极端情况下当 `k >= n` 时 `checkpoints` 仅保留 1 项。

<details>
<summary>English Original</summary>

- `remove(index)` with the same exact invariant moves every later checkpoint to the node holding the next larger index;
  in this orientation that is the node that links *to* the checkpoint, which a singly linked chain cannot reach, and
  with the head at `a[0]` the mirror image holds for `add`. Both operations at once need a link back from each node: a doubly linked list
  moves every later checkpoint by one link read in either direction, $O(n/k + k)$ again.
- Relaxed design (unrolled linked list): a chain of blocks, each an array of at most `k` strings, plus a Fenwick tree over
  the block sizes. `get(i)` finds the block by prefix sums in $O(\log(n/k))$ and reads the slot; `add` shifts inside one
  block in $O(k)$, updates the tree in $O(\log(n/k))$, and splits a block that exceeds `k` into two halves, which
  rebuilds the tree in $O(n/k)$ but happens at most once per `k/2` inserts into that block; `remove` merges
  blocks symmetrically.
- The doubling rebuild is one call of cost $O(n)$; the worst case per call can be brought to $O(\sqrt{n})$ by building
  the next `checkpoints` list a few entries per call while the current one stays in use.
- Space beyond the `n` nodes is `ceil(n/k)` references, about $\sqrt{n}$ in Part 3; a larger `k` trades `get` and `add`
  time for less memory, down to `k >= n` where `checkpoints` has a single entry.

</details>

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
