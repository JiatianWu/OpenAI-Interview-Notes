# LRU Cache

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★☆☆☆☆ | Medium | SWE | hash-table, linked-list, cache, design | 2 parts | Onsite |
<!-- meta:end -->

## Problem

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

### Part 1 — Fixed capacity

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

### Part 2 — Size budget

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

## Reference solution

<details>
<summary>Show the reference solution</summary>

Points to confirm: what a miss returns (here a default chosen by the caller, so that `None` can be a cached
value) and whether overwriting a key counts as a use (here it does, and in Part 1 it never evicts). For Part 2,
what happens to a value that can never fit (here `ValueError`; a cache could also skip storing it).

### Part 1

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

### Part 2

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

### Follow-ups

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

<details>
<summary>Checks (runnable)</summary>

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
