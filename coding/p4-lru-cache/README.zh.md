# LRU 缓存

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | hash-table, linked-list, cache, design | 2 个部分 | 现场面 |
<!-- meta:end -->

## 题目

*缓存*（cache）保存数量有限的*条目*（entry），每个条目是一个键和它的值，这样重复的查找就能绕过较慢的数据源。新键要放进来而缓存已经没有空位时，缓存要*淘汰*（evict）一个条目。*LRU*（least recently used，最久未使用）缓存淘汰的是上一次*使用*（use）离现在最远的条目。只有下面两个操作会使用键。`get` 找到它的键叫作*命中*（hit），命中时使用这个键；`put` 每次调用都使用它的键，只覆盖已缓存键的值时也一样。`get` 找不到它的键叫作*未命中*（miss），未命中不使用任何键。键是可哈希的对象，值可以是任意对象，包括 `None`。

每次调用 `get` 或 `put` 的平均代价都是 $`O(1)`$，这里的平均和任何 `dict` 访问一样，是对哈希情况取平均。使用顺序保存在一个*双向链表*（doubly linked list）里，链表的节点类由你自己定义；另用一个 `dict` 把每个键映射到它的节点。这个顺序不能保存在 `collections.OrderedDict`、`functools.lru_cache` 或普通 `dict` 的插入顺序里。

<details>
<summary>English Original</summary>

A *cache* keeps a bounded set of *entries*, each a key with a value, so that repeated lookups can skip a slower
source. When a new key has to go in and there is no room left, the cache *evicts* an entry. An *LRU* (least
recently used) cache picks the entry whose last *use* lies furthest in the past. Keys are used by the two
operations below: `get` uses its key when the key is cached (a *hit*), and `put` uses its key on every call, also
when it only overwrites the value of a cached key. A `get` for a key that is not cached (a *miss*) uses nothing.
Keys are hashable, and values are arbitrary objects, `None` included.

Each call to `get` or `put` costs $O(1)$ on average, averaged over the hashing as for any `dict` access. The
order of use is kept in a doubly linked list of node objects that you define, next to a `dict` from each key to
its node. The order may not live in `collections.OrderedDict`, in `functools.lru_cache` or in the insertion
order of a plain `dict`.

</details>

### Part 1 —— 固定容量

缓存最多保存 `capacity` 个条目。实现 `LRUCache`：

- `LRUCache(capacity)` 创建一个空缓存。如果 `capacity` 不是满足 `capacity >= 1` 的 `int`，抛出 `ValueError`；传入 `bool` 同样抛出 `ValueError`。
- `get(key, default=None)`：命中时返回缓存的值，并且 `key` 成为最近使用的键；未命中时返回 `default`，缓存保持不变。
- `put(key, value)` 把 `value` 存到 `key` 下，并让 `key` 成为最近使用的键。只有当 `key` 是新键，并且缓存已经有 `capacity` 个条目时，才会发生淘汰：最久未使用的条目先移出，新条目再放入，`put` 把被淘汰的条目作为 `(key, value)` 返回。其他情况下 `put` 返回 `None`。
- `len(cache)` 是条目的个数，`keys()` 按从最久未使用到最近使用的顺序列出所有键。

```py
from typing import Any, Hashable


class LRUCache:
    def __init__(self, capacity: int) -> None:
        """An empty cache for at most capacity entries. Raises ValueError unless capacity is an
        int >= 1 (bool excluded)."""

    def get(self, key: Hashable, default: Any = None) -> Any:
        """The value cached for key, or default if there is none. A hit makes key the most
        recently used key; a miss changes nothing."""

    def put(self, key: Hashable, value: Any) -> tuple[Hashable, Any] | None:
        """Caches value for key and makes key the most recently used key. If key is new and the
        cache is full, first evicts the least recently used entry and returns it as (key, value);
        returns None if nothing is evicted."""

    def __len__(self) -> int:
        """The number of entries."""

    def keys(self) -> list[Hashable]:
        """All keys, from the least recently used to the most recently used."""
```

示例：一个按 URL 路径缓存渲染结果的页面缓存，最多放三个条目。每行注释先写调用的返回值，再写调用之后 `keys()` 给出的顺序。

```text
c = LRUCache(3)
c.put("/home", "h1")     # None              顺序：/home
c.put("/docs", "d1")     # None              顺序：/home /docs
c.put("/blog", "b1")     # None              顺序：/home /docs /blog
c.get("/home")           # 'h1'              顺序：/docs /blog /home
c.put("/docs", "d2")     # None              顺序：/blog /home /docs，覆盖不会淘汰任何条目
c.put("/shop", "s1")     # ('/blog', 'b1')   顺序：/home /docs /shop
c.get("/blog", "miss")   # 'miss'            顺序：/home /docs /shop，未命中不改变缓存
c.get("/home")           # 'h1'              顺序：/docs /shop /home
len(c)                   # 3
```

<details>
<summary>English Original</summary>

The cache holds at most `capacity` entries. Implement `LRUCache`:

- `LRUCache(capacity)` makes an empty cache. It raises `ValueError` unless `capacity` is an `int` with
  `capacity >= 1`; a `bool` is not accepted.
- `get(key, default=None)`: on a hit, the result is the cached value, and `key` becomes the most recently used
  key. On a miss, the result is `default` and the cache stays as it was.
- `put(key, value)` stores `value` under `key` and makes `key` the most recently used key. An eviction happens
  only when `key` is new while the cache already holds `capacity` entries: then the least recently used entry
  leaves before the new one goes in, and `put` returns it as a `(key, value)` pair. In every other case `put`
  returns `None`.
- `len(cache)` is the number of entries, and `keys()` lists the keys from the least recently used to the most
  recently used.

Example: a cache of rendered pages keyed by URL path, with room for three. Each comment shows what the call
returns, then `keys()` after the call.

```text
c = LRUCache(3)
c.put("/home", "h1")     # None              keys: /home
c.put("/docs", "d1")     # None              keys: /home /docs
c.put("/blog", "b1")     # None              keys: /home /docs /blog
c.get("/home")           # 'h1'              keys: /docs /blog /home
c.put("/docs", "d2")     # None              keys: /blog /home /docs   -- an overwrite evicts nothing
c.put("/shop", "s1")     # ('/blog', 'b1')   keys: /home /docs /shop
c.get("/blog", "miss")   # 'miss'            keys: /home /docs /shop   -- a miss changes nothing
c.get("/home")           # 'h1'              keys: /docs /shop /home
len(c)                   # 3
```

</details>

### Part 2 —— 总大小上限

现在条目有了大小，比如值的字节数。缓存中条目的大小之和最多为 `max_size`，条目个数不限。实现 `SizedLRUCache`，其中 `get`、`__len__` 和 `keys` 与 Part 1 相同，另外：

- `SizedLRUCache(max_size)` 创建一个空缓存。如果 `max_size` 不是满足 `max_size >= 1` 的 `int`，抛出 `ValueError`；传入 `bool` 同样抛出 `ValueError`。
- `put(key, value, size)` 把 `value` 连同这个大小存到 `key` 下，并让 `key` 成为最近使用的键；`key` 已有条目时，替换原来的值和大小。然后，只要大小之和超过 `max_size`，就淘汰最久未使用的条目。`put` 按淘汰顺序返回被淘汰的条目，每个写成 `(key, value)`，没有淘汰时返回 `[]`。覆盖让条目变大时，也可能淘汰其他条目。
- 如果 `size` 不是满足 `1 <= size <= max_size` 的 `int`，或者是 `bool`，`put` 抛出 `ValueError`，缓存保持不变。因此刚存入的键不会被它自己的 `put` 淘汰：其他条目都被淘汰之后，单是它的大小一定放得下。
- `total_size()` 返回所有条目的大小之和。

```py
class SizedLRUCache:
    # get, __len__ and keys as in LRUCache

    def __init__(self, max_size: int) -> None:
        """An empty cache whose entry sizes may add up to at most max_size. Raises ValueError
        unless max_size is an int >= 1 (bool excluded)."""

    def put(self, key: Hashable, value: Any, size: int) -> list[tuple[Hashable, Any]]:
        """Caches value with this size for key, replacing any old entry for key, and makes key
        the most recently used key. Then evicts least recently used entries while the sizes add
        up to more than max_size, and returns them as (key, value) pairs in eviction order.
        Raises ValueError unless size is an int with 1 <= size <= max_size (bool excluded);
        the cache is unchanged then."""

    def total_size(self) -> int:
        """The sum of the sizes of all entries."""
```

示例：`max_size = 10`。每行注释先写返回值，再写 `keys()` 给出的顺序和 `total_size()`。

```text
c = SizedLRUCache(10)
c.put("a.png", "A", 4)     # []                               顺序：a.png              总大小 4
c.put("b.css", "B", 3)     # []                               顺序：a.png b.css        总大小 7
c.put("c.js", "C", 2)      # []                               顺序：a.png b.css c.js   总大小 9
c.get("a.png")             # 'A'                              顺序：b.css c.js a.png   总大小 9
c.put("d.svg", "D", 5)     # [('b.css', 'B'), ('c.js', 'C')]  顺序：a.png d.svg        总大小 9
c.put("a.png", "A2", 6)    # [('d.svg', 'D')]                 顺序：a.png              总大小 6
c.put("e.gif", "E", 11)    # ValueError：大于 max_size，缓存不变
c.put("f.txt", "F", 4)     # []                               顺序：a.png f.txt        总大小 10
```

<details>
<summary>English Original</summary>

Entries now have sizes, for example the number of bytes of a value. The cache holds entries whose sizes add up
to at most `max_size`, however many entries that is. Implement `SizedLRUCache`, with `get`, `__len__` and `keys`
as in Part 1, and:

- `SizedLRUCache(max_size)` makes an empty cache. It raises `ValueError` unless `max_size` is an `int` with
  `max_size >= 1`; a `bool` is not accepted.
- `put(key, value, size)` stores `value` with this size under `key`, replacing the old value and size if `key` has
  an entry, and makes `key` the most recently used key. Then, as long as the sizes add up to more than
  `max_size`, it evicts the least recently used entry. It returns the evicted entries as `(key, value)` pairs in
  eviction order, `[]` if there are none. An overwrite that makes an entry larger can evict other entries.
- `put` raises `ValueError` unless `size` is an `int` with `1 <= size <= max_size` (a `bool` is not accepted); the
  cache is unchanged then. So the key just stored is never evicted by its own `put`: once every other entry is
  gone, its size alone fits.
- `total_size()` returns the sum of the sizes of all entries.

Example with `max_size = 10`; each comment shows the return value, then `keys()` and `total_size()`:

```text
c = SizedLRUCache(10)
c.put("a.png", "A", 4)     # []                               keys: a.png              total 4
c.put("b.css", "B", 3)     # []                               keys: a.png b.css        total 7
c.put("c.js", "C", 2)      # []                               keys: a.png b.css c.js   total 9
c.get("a.png")             # 'A'                              keys: b.css c.js a.png   total 9
c.put("d.svg", "D", 5)     # [('b.css', 'B'), ('c.js', 'C')]  keys: a.png d.svg        total 9
c.put("a.png", "A2", 6)    # [('d.svg', 'D')]                 keys: a.png              total 6
c.put("e.gif", "E", 11)    # ValueError                       -- larger than max_size, nothing changes
c.put("f.txt", "F", 4)     # []                               keys: a.png f.txt        total 10
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认几点：未命中时返回什么（本题返回调用者给的默认值，这样 `None` 也可以是缓存的值）；覆盖一个键算不算使用（本题算，并且在 Part 1 里覆盖从不淘汰）。对 Part 2，还要确认永远放不下的值怎么处理（本题抛出 `ValueError`；缓存也可以干脆不存它）。

<details>
<summary>English Original</summary>

Points to confirm: what a miss returns (here a default chosen by the caller, so that `None` can be a cached
value) and whether overwriting a key counts as a use (here it does, and in Part 1 it never evicts). For Part 2,
what happens to a value that can never fit (here `ValueError`; a cache could also skip storing it).

</details>

### Part 1

**两个结构**：`_nodes` 是从键到节点的 `dict`，平均 $`O(1)`$ 就能找到一个键的节点；节点已知时，双向链表能在 $`O(1)`$ 内把它摘下，再接到末尾。所以每次调用都是一次 `dict` 访问，加上常数次链接更新。链表从最久未使用的节点排到最近使用的节点，这也正是 `keys()` 返回的顺序。

**哨兵节点**：一个不存条目的*哨兵节点*（sentinel）`_sentinel` 把链表首尾相接成环：它的 `next` 是最久未使用的节点，`prev` 是最近使用的节点；缓存为空时，两者都指回哨兵自己。这样没有任何链接是 `None`，`_push_back`（把节点接在哨兵之前）和 `_unlink` 都不用为空缓存或首尾节点写特殊情况。

**`get` 与 `put`**：一次使用就是 `_touch`：先摘下节点，再把它接到末尾。`get` 命中时对节点做 `_touch`；它判断的是节点是否存在，而不是值是否为 `None`，因为 `None` 也是合法的缓存值。`put` 遇到已缓存的键时覆盖值并 `_touch` 节点，从不淘汰。对缓存已满时的新键，`put` 先摘下最久未使用的节点 `_sentinel.next`，从 `_nodes` 里删掉它的键，再把新节点接到末尾。这就是每个节点除了值还要存自己的键的原因：淘汰一个节点时，还要从 `_nodes` 里删掉它的键。

```python
from typing import Any, Hashable


class Node:
    __slots__ = ("key", "value", "prev", "next")

    def __init__(self, key: Hashable = None, value: Any = None):
        self.key, self.value = key, value
        self.prev = self.next = self


class LRUCache:
    """Part 1: a dict from key to node, and a doubly linked ring of the nodes through one sentinel,
    from the least recently used (sentinel.next) to the most recently used (sentinel.prev)."""
    # the dict finds the node of a key in O(1); the ring moves or removes a known node in O(1)

    def __init__(self, capacity: int) -> None:
        """An empty cache for at most capacity entries. Raises ValueError unless capacity is an
        int >= 1 (bool excluded)."""
        if not isinstance(capacity, int) or isinstance(capacity, bool) or capacity < 1:
            raise ValueError("capacity must be an int >= 1")
        self.capacity = capacity
        self._nodes = {}  # key -> node
        self._sentinel = Node()  # holds no entry; its links point at itself while the cache is empty

    def __len__(self) -> int:
        """The number of entries."""
        return len(self._nodes)

    def _unlink(self, node: Node) -> None:
        """Removes node from the doubly linked ring in place."""
        node.prev.next, node.next.prev = node.next, node.prev

    def _push_back(self, node: Node) -> None:
        """Inserts node at the most recently used end of the ring, just before the sentinel."""
        # we link node in just before the sentinel: the most recently used end
        last = self._sentinel.prev
        node.prev, node.next = last, self._sentinel
        last.next = self._sentinel.prev = node

    def _touch(self, node: Node) -> None:
        """Moves an already-linked node to the most recently used end of the ring."""
        # a use moves the node to the most recently used end
        self._unlink(node)
        self._push_back(node)

    def get(self, key: Hashable, default: Any = None) -> Any:
        """The value cached for key, or default if there is none. A hit makes key the most
        recently used key; a miss changes nothing."""
        node = self._nodes.get(key)
        if node is None:  # warning: test the node, not the value: None is a valid cached value
            return default
        self._touch(node)
        return node.value

    def put(self, key: Hashable, value: Any) -> tuple[Hashable, Any] | None:
        """Caches value for key and makes key the most recently used key. If key is new and the
        cache is full, first evicts the least recently used entry and returns it as (key, value);
        returns None if nothing is evicted."""
        node = self._nodes.get(key)
        if node is not None:  # an overwrite is a use, never an eviction
            node.value = value
            self._touch(node)
            return None
        evicted = None
        if len(self._nodes) == self.capacity:
            oldest = self._sentinel.next
            self._unlink(oldest)
            del self._nodes[oldest.key]  # warning: the node keeps its key for this line
            evicted = (oldest.key, oldest.value)
        node = self._nodes[key] = Node(key, value)
        self._push_back(node)
        return evicted

    def keys(self) -> list[Hashable]:
        """All keys, from the least recently used to the most recently used."""
        out, node = [], self._sentinel.next
        while node is not self._sentinel:
            out.append(node.key)
            node = node.next
        return out
```

<details>
<summary>English Original</summary>

**Two structures.** `_nodes`, a `dict` from each key to its node, finds the node of a key in $O(1)$ on average, and
a doubly linked list unlinks a known node and links it in at the end in $O(1)$, so every call is one `dict` access
plus a constant number of link updates. The list runs from the least recently used node to the most recently used
one, which is the order `keys()` returns.

**The sentinel.** One *sentinel* node, `_sentinel`, which holds no entry, closes the list into a ring: its `next`
is the least recently used node and its `prev` the most recently used one, and in an empty cache both point back
at the sentinel itself. No link is ever `None`, so `_push_back`, which links a node in just before the sentinel,
and `_unlink` need no special case for an empty cache or for the first and the last node.

**`get` and `put`.** A use is `_touch`: unlink the node, then push it back. `get` touches the node on a hit; it
tests whether there is a node, not whether the value is `None`, because `None` is a valid cached value. `put` on a
cached key overwrites the value and touches the node, and never evicts. For a new key in a full cache, `put` first
unlinks `_sentinel.next`, the least recently used node, and deletes its key from `_nodes`, then pushes the new node
back. This is why every node stores its key as well as its value: evicting a node must also delete its key from
`_nodes`.

</details>

### Part 2

**大小**：环和 `dict` 都保留；每个节点再记下自己的大小，缓存在 `_total` 里维护大小的总和。新键的节点以大小 0 创建，所以同一句 `_total += size - node.size` 对新键和覆盖都成立：覆盖是替换旧的大小，而不是加在上面。

**`put`** 在改动任何东西之前先校验 `size`，所以被拒绝的调用不改变缓存。然后先存入、后淘汰：存入的键成为最近使用的节点，循环从另一端淘汰，直到总和不超过 `max_size`。循环不会碰到刚存入的键，因为其他条目都被淘汰之后，总和就是这个键的大小，而它不超过 `max_size`。例子中发生淘汰的两次调用：

```text
put("d.svg", "D", 5)    存入后：  b.css c.js a.png d.svg   总和 9 + 5 = 14
                        淘汰：    b.css (3)，总和 11；c.js (2)，总和 9 <= 10
put("a.png", "A2", 6)   存入后：  d.svg a.png              总和 9 - 4 + 6 = 11
                        淘汰：    d.svg (5)，总和 6 <= 10
```

**代价**：一次 `put` 可能淘汰很多条目，但每次淘汰移除的都是之前某次 `put` 创建的条目，而一次 `put` 最多创建一个条目。所以 `m` 次调用总共最多淘汰 `m` 个条目，总耗时平均为 $`O(m)`$，也就是每次调用*均摊*（amortised）$`O(1)`$。

```python
class SizedNode:
    __slots__ = ("key", "value", "size", "prev", "next")

    def __init__(self, key: Hashable = None, value: Any = None, size: int = 0):
        self.key, self.value, self.size = key, value, size
        self.prev = self.next = self


class SizedLRUCache:
    """Part 2: the dict and ring of Part 1, a size on every node and the running total of the sizes."""
    # put stores first and then evicts from the least recently used end while the total is above max_size
    # the stored key is the most recently used node and its size is at most max_size, so the loop stops before it

    def __init__(self, max_size: int) -> None:
        """An empty cache whose entry sizes may add up to at most max_size. Raises ValueError
        unless max_size is an int >= 1 (bool excluded)."""
        if not isinstance(max_size, int) or isinstance(max_size, bool) or max_size < 1:
            raise ValueError("max_size must be an int >= 1")
        self.max_size = max_size
        self._total = 0
        self._nodes = {}  # key -> node
        self._sentinel = SizedNode()

    def __len__(self) -> int:
        """The number of entries."""
        return len(self._nodes)

    def total_size(self) -> int:
        """The sum of the sizes of all entries."""
        return self._total

    def _unlink(self, node: SizedNode) -> None:
        """Removes node from the doubly linked ring in place."""
        node.prev.next, node.next.prev = node.next, node.prev

    def _push_back(self, node: SizedNode) -> None:
        """Inserts node at the most recently used end of the ring, just before the sentinel."""
        last = self._sentinel.prev
        node.prev, node.next = last, self._sentinel
        last.next = self._sentinel.prev = node

    def get(self, key: Hashable, default: Any = None) -> Any:
        """As in Part 1."""
        node = self._nodes.get(key)
        if node is None:
            return default
        self._unlink(node)
        self._push_back(node)
        return node.value

    def put(self, key: Hashable, value: Any, size: int) -> list[tuple[Hashable, Any]]:
        """Caches value with this size for key, replacing any old entry for key, and makes key
        the most recently used key. Then evicts least recently used entries while the sizes add
        up to more than max_size, and returns them as (key, value) pairs in eviction order.
        Raises ValueError unless size is an int with 1 <= size <= max_size (bool excluded);
        the cache is unchanged then."""
        if not isinstance(size, int) or isinstance(size, bool) or not 1 <= size <= self.max_size:
            raise ValueError(f"size must be an int in [1, {self.max_size}]")  # warning: before any change
        node = self._nodes.get(key)
        if node is None:
            node = self._nodes[key] = SizedNode(key, value, 0)
        else:
            self._unlink(node)
        self._push_back(node)
        self._total += size - node.size  # warning: an overwrite replaces the old size, it does not add to it
        node.value, node.size = value, size
        evicted = []
        while self._total > self.max_size:
            oldest = self._sentinel.next
            self._unlink(oldest)
            del self._nodes[oldest.key]
            self._total -= oldest.size
            evicted.append((oldest.key, oldest.value))
        return evicted

    def keys(self) -> list[Hashable]:
        """All keys, from the least recently used to the most recently used."""
        out, node = [], self._sentinel.next
        while node is not self._sentinel:
            out.append(node.key)
            node = node.next
        return out
```

<details>
<summary>English Original</summary>

**Sizes.** The ring and the `dict` stay; every node also carries its size, and the cache keeps the running total in
`_total`. A new key gets a node of size 0, so the one update `_total += size - node.size` is right both for a new
key and for an overwrite, which replaces the old size instead of adding to it.

**`put`** validates `size` before it touches anything, so a rejected call changes nothing. Then it stores first and
evicts afterwards: the stored key becomes the most recently used node, and the loop evicts from the other end while
the total is above `max_size`. The loop never reaches the stored key, because once every other entry is gone the
total is that key's size, which is at most `max_size`. The two calls of the example that evict:

```text
put("d.svg", "D", 5)    stored:   b.css c.js a.png d.svg   total 9 + 5 = 14
                        evicted:  b.css (3), total 11; c.js (2), total 9 <= 10
put("a.png", "A2", 6)   stored:   d.svg a.png              total 9 - 4 + 6 = 11
                        evicted:  d.svg (5), total 6 <= 10
```

**Cost.** A single `put` can evict many entries, but every eviction removes an entry that an earlier `put` created,
and a `put` creates at most one entry. So `m` calls evict at most `m` entries in total and take $O(m)$ time on
average altogether: $O(1)$ amortised per call.

</details>

### 追问

- 用标准库的话，Part 1 只需围绕 `collections.OrderedDict` 写几行：每次使用调用 `move_to_end(key)`，淘汰时调用 `popitem(last=False)`，两者都是 $`O(1)`$，因为 CPython 的 `OrderedDict` 同样是用 `dict` 加双向链表实现的。[通知发送限流器](../p2-notification-send-limiter/README.zh.md)的 Part 4 就用它完成同样的两种操作：删除任意一个键，以及删除最旧的键。
- 多线程下，`get` 会调整链表顺序，所以连读操作也在写，每次调用都需要同一把锁。这把锁成为瓶颈时，可以按哈希把键分到 `N` 个分片，每个分片是一个独立的 LRU，有自己的锁和 `capacity / N` 个条目，从而把争用分散到 `N` 把锁上。代价是淘汰只在分片内部按最久未使用进行。
- 过期：如果所有条目的寿命相同，并且从最后一次 `put` 开始计时，那么最后写入的顺序也就是过期的顺序。于是再用一个环按写入顺序串起同一批节点，每次调用都能从这个环的头部删掉已过期的条目，每个 $`O(1)`$。如果每个条目的寿命不同，就要改用按过期时间排序的堆，每次调用 $`O(\log n)`$。
- [限流器找 bug](../p4-rate-limiter-debug/README.zh.md) 会一直保留它见过的每个用户的窗口。一个用户最近一次请求已经超过一天时，就可以删掉它，一天是那一页三个窗口里最长的一个。在按每个用户最近一次请求排序的 LRU 里，这些用户都集中在最久未使用的一端，所以从这一端清理，遇到第一个一天之内有过请求的用户就可以停下。

<details>
<summary>English Original</summary>

- With the standard library, Part 1 shrinks to a few lines around `collections.OrderedDict`: `move_to_end(key)`
  on every use and `popitem(last=False)` to evict, both $O(1)$, because CPython builds `OrderedDict` from a
  `dict` and a doubly linked list as well. [Notification Send Limiter](../p2-notification-send-limiter/README.md)
  uses it in Part 4 for the same two operations: delete any key, and drop the oldest one.
- Under threads, `get` reorders the list, so even a read writes, and every call needs the same lock. When that
  lock becomes the bottleneck, splitting the keys by hash into `N` shards, each an independent LRU with its own
  lock and `capacity / N` entries, spreads the contention over `N` locks; the price is that eviction is only least
  recently used within a shard.
- Expiry: with one lifetime for every entry, counted from its last `put`, the order of the last writes is also the
  order of expiry. A second ring through the same nodes, in write order, then lets every call drop the expired
  entries from its front in $O(1)$ each. Different lifetimes per entry need a heap ordered by expiry time instead,
  $O(\log n)$ per call.
- [Rate Limiter Bug Hunt](../p4-rate-limiter-debug/README.md) keeps the windows of every user it has ever seen.
  A user can be dropped once their latest request is more than a day old, the longest of its three windows. In an
  LRU ordered by each user's latest request those users sit together at the least recently used end, so a sweep
  from that end can stop at the first user seen within the last day.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random


def attempt(fn, *args):
    try:
        return ("ok", fn(*args))
    except ValueError as exc:
        return ("err", type(exc))


def ring_keys(cache):
    """keys() read through prev links from the other end, so that both directions of the ring are checked."""
    out, node = [], cache._sentinel.prev
    while node is not cache._sentinel:
        out.append(node.key)
        node = node.prev
    return out[::-1]


# every example in the problem statement, run as written
c = LRUCache(3)
assert c.put("/home", "h1") is None and c.put("/docs", "d1") is None and c.put("/blog", "b1") is None
assert c.keys() == ["/home", "/docs", "/blog"]
assert c.get("/home") == "h1" and c.keys() == ["/docs", "/blog", "/home"]
assert c.put("/docs", "d2") is None and c.keys() == ["/blog", "/home", "/docs"]
assert c.put("/shop", "s1") == ("/blog", "b1") and c.keys() == ["/home", "/docs", "/shop"]
assert c.get("/blog", "miss") == "miss" and c.keys() == ["/home", "/docs", "/shop"]
assert c.get("/home") == "h1" and c.keys() == ["/docs", "/shop", "/home"] and len(c) == 3
assert c.get("/docs") == "d2" and ring_keys(c) == c.keys()

c = SizedLRUCache(10)
assert c.put("a.png", "A", 4) == [] and c.put("b.css", "B", 3) == [] and c.put("c.js", "C", 2) == []
assert c.keys() == ["a.png", "b.css", "c.js"] and c.total_size() == 9
assert c.get("a.png") == "A" and c.keys() == ["b.css", "c.js", "a.png"]
assert c.put("d.svg", "D", 5) == [("b.css", "B"), ("c.js", "C")]
assert c.keys() == ["a.png", "d.svg"] and c.total_size() == 9
assert c.put("a.png", "A2", 6) == [("d.svg", "D")] and c.keys() == ["a.png"] and c.total_size() == 6
assert attempt(c.put, "e.gif", "E", 11) == ("err", ValueError)
assert c.keys() == ["a.png"] and c.total_size() == 6
assert c.put("f.txt", "F", 4) == [] and c.keys() == ["a.png", "f.txt"] and c.total_size() == 10

# edge cases: bad limits, capacity 1, None as a value, an overwrite in a full cache, shrinking an entry
for bad in (0, -2, True, 2.0, "3"):
    assert attempt(LRUCache, bad) == ("err", ValueError) and attempt(SizedLRUCache, bad) == ("err", ValueError)
c = LRUCache(1)
assert c.get("x") is None and len(c) == 0 and c.keys() == []
assert c.put("x", None) is None and c.get("x", "default") is None  # a hit on the value None
assert c.put("x", 5) is None and c.put("y", 6) == ("x", 5) and c.keys() == ["y"]
c = LRUCache(2)
c.put(1, "one")
c.put(2, "two")
assert c.put(1, "uno") is None and c.keys() == [2, 1] and len(c) == 2  # full, but an overwrite evicts nothing
c = SizedLRUCache(5)
for bad in (0, 6, True, 2.5):
    assert attempt(c.put, "k", "v", bad) == ("err", ValueError)
assert c.keys() == [] and c.total_size() == 0
assert c.put("p", 1, 5) == [] and c.put("q", 2, 5) == [("p", 1)]  # a size of exactly max_size fits alone
assert c.put("q", 3, 1) == [] and c.total_size() == 1 and c.get("q") == 3  # an overwrite can shrink an entry
assert attempt(c.put, "q", 4, 7) == ("err", ValueError) and c.get("q") == 3 and c.total_size() == 1
```

```python
class Model:
    """Written from the statement alone: a list of [key, value, size] from the least to the most
    recently used, searched from the front on every call; the size budget counts 1 per entry in Part 1."""

    def __init__(self, limit, sized):
        self.limit, self.sized, self.items = limit, sized, []

    def get(self, key, default=None):
        for i, item in enumerate(self.items):
            if item[0] == key:
                self.items.append(self.items.pop(i))
                return item[1]
        return default

    def put(self, key, value, size=1):
        if self.sized and (type(size) is not int or not 1 <= size <= self.limit):
            raise ValueError(size)
        is_new = all(item[0] != key for item in self.items)
        self.items = [item for item in self.items if item[0] != key] + [[key, value, size]]
        evicted = []
        while sum(item[2] for item in self.items) > self.limit:
            evicted.append(tuple(self.items.pop(0)[:2]))
        if self.sized:
            return evicted
        assert len(evicted) <= 1 and (is_new or not evicted)
        return evicted[0] if evicted else None


def trial(seed, sized, steps=60):
    rng = random.Random(seed)
    limit = rng.randint(1, 6) if not sized else rng.randint(1, 12)
    real = SizedLRUCache(limit) if sized else LRUCache(limit)
    model, keys = Model(limit, sized), [f"k{i}" for i in range(rng.randint(1, 8))]
    seen = {"hit": 0, "miss": 0, "evict": 0, "multi": 0, "overwrite": 0, "rejected": 0}
    for step in range(steps):
        key = rng.choice(keys)
        if rng.random() < 0.4:
            default = rng.choice([None, "default"])
            r1, r2 = real.get(key, default), model.get(key, default)
            seen["hit" if any(item[0] == key for item in model.items) else "miss"] += 1
        else:
            value = rng.choice([None, step])  # None is a value like any other
            seen["overwrite"] += any(item[0] == key for item in model.items)
            args = (key, value, rng.choice([1, 1, 2, 3, limit, limit + 1, 0])) if sized else (key, value)
            r1, r2 = attempt(real.put, *args), attempt(model.put, *args)
            seen["rejected"] += r1[0] == "err"
            evicted = r1[1] if r1[0] == "ok" else None
            seen["evict"] += bool(evicted)
            seen["multi"] += sized and evicted is not None and len(evicted) > 1
        assert r1 == r2, (seed, step, r1, r2)
        assert real.keys() == ring_keys(real) == [item[0] for item in model.items], (seed, step)
        assert len(real) == len(model.items)
        if sized:
            assert real.total_size() == sum(item[2] for item in model.items) <= limit
    return seen


for sized, n_trials in ((False, 400), (True, 400)):
    totals = {}
    for seed in range(n_trials):
        for key, val in trial(seed, sized).items():
            totals[key] = totals.get(key, 0) + val
    print("SizedLRUCache" if sized else "LRUCache", "agrees with the model:", totals)
    assert totals["hit"] > 1000 and totals["miss"] > 500 and totals["evict"] > 500 and totals["overwrite"] > 1000
assert totals["multi"] > 100 and totals["rejected"] > 500
```

</details>

</details>
