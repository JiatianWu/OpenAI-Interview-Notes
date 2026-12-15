# Skip List

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★☆☆☆☆ | Hard | SWE | skip-list, linked-list, randomized, data-structure | 2 parts | Phone screen |
<!-- meta:end -->

## Problem

A *skip list* keeps distinct keys in ascending order in a stack of sorted linked lists. Every key lives in one
*node*, and every node has a *height* `h >= 1` and stands on the *levels* `0, ..., h - 1`. Level `i` links, from the
smallest key to the largest, the nodes whose height is greater than `i`, so level 0 holds every node and each level
holds a part of the level below. A *head* node without a key stands before the first node of every level. A new
node draws its height at random: height 1 with probability 1/2, height 2 with probability 1/4, and in general height
`h` with probability $2^{-h}$, up to 32. A search for a key starts at the head on the top level, moves right while the
next node's key is smaller than the key sought, then goes down one level and repeats; on level 0, the next node holds
the key if the key is present.

Example: the keys 5, 12, 17, 23 and 30 with heights 1, 1, 2, 1 and 3. A search for 23 goes down from the head on
level 2 (30 is too large), moves to 17 on level 1 and goes down (30 is too large), and finds 23 right after 17 on
level 0.

```text
level 2:  head ------------------------------> 30
level 1:  head ----------------> 17 ---------> 30
level 0:  head --> 5 --> 12 --> 17 --> 23 --> 30
```

Build it from scratch. The keys and values live in the nodes, each node holds its key, its value and its forward
links, and no `dict`, `set`, `bisect`, `sorted` or other library structure may store or order the keys. The heights
come from a random number generator passed to the constructor, so that a test can fix them; the result of every
call must be the same whatever heights are drawn.

### Part 1 — Search, insert and delete

Implement `SkipList`, a map from `int` keys to values stored as a skip list. With `n` keys, `get`, `put` and
`remove` take $O(\log n)$ expected time, and `items` takes $O(n)$.

```py
class SkipList:
    def __init__(self, rng: random.Random | None = None) -> None:
        """An empty map. The heights of new nodes are drawn from rng (a new random.Random() if None)."""

    def __len__(self) -> int:
        """The number of keys."""

    def get(self, key: int, default: object = None) -> object:
        """The value stored under key, or default if the key is absent."""

    def put(self, key: int, value: object) -> None:
        """Stores value under key; a key that is present keeps its place and gets the new value."""

    def remove(self, key: int) -> bool:
        """Removes key and its value and returns True; returns False and changes nothing if it is absent."""

    def items(self) -> list[tuple[int, object]]:
        """All (key, value) pairs in ascending key order."""
```

Example:

```text
s = SkipList(random.Random(1))
s.put(30, "c")
s.put(10, "a")
s.put(20, "b")
s.get(20)          -> "b"
s.get(25)          -> None
s.put(20, "B")                    # 20 is present: only its value changes
len(s)             -> 3
s.remove(10)       -> True
s.remove(10)       -> False       # already gone
s.items()          -> [(20, "B"), (30, "c")]
```

### Part 2 — Rank and position

Implement `IndexedSkipList`, which has the methods of `SkipList` and two more. The *rank* of a key is the number of
keys in the map that are smaller than it; the key itself need not be present. `at(index)` returns the pair whose key
has rank `index`, which is the pair at position `index` of `items()`. Both take $O(\log n)$ expected time, and the
methods of Part 1 keep their bounds, so neither may walk along level 0.

```py
class IndexedSkipList:
    # __init__, __len__, get, put, remove and items as in SkipList

    def rank(self, key: int) -> int:
        """The number of keys smaller than key; key need not be present."""

    def at(self, index: int) -> tuple[int, object]:
        """The (key, value) pair whose key has exactly index smaller keys.
        Raises IndexError unless 0 <= index < len(self)."""
```

Example:

```text
t = IndexedSkipList(random.Random(2))
for key in [50, 20, 40, 10, 30]: t.put(key, str(key))
t.rank(10)         -> 0
t.rank(35)         -> 3               # 10, 20 and 30 are smaller
t.rank(99)         -> 5
t.at(0)            -> (10, "10")
t.at(4)            -> (50, "50")
t.remove(20)       -> True
t.rank(35)         -> 2
t.at(1)            -> (30, "30")
t.at(4)            -> IndexError      # only four keys are left
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Points to confirm: whether keys are unique (here the structure is a map, and `put` on a present key replaces the
value), and where the randomness comes from (here the caller passes a generator, so a test can fix the heights,
while no result depends on them).

### Part 1

**The search.** One search, `_predecessors(key)`, serves all three operations. It starts at the head on the top
level in use, `n_levels - 1`. On each level it moves right while the next key is smaller than `key`, records the
node where it stops as `update[i]`, the last node on level `i` with a smaller key, and goes down one level from that
node, so the next level continues from there. On level 0 the node after `update[0]` is the first one whose key is at
least `key`, and it holds `key` exactly when `key` is present.

**`get`** reads that node. **`put`** replaces its value if it holds `key`; otherwise it draws a height with
`random_height` and links a new node in after `update[i]` on each of the new node's levels. `update` starts as the
head on every level, so on a level above `n_levels`, which is empty and which the search never visited, the new node
is linked in right after the head; `n_levels` then grows to the new height. **`remove`** links `update[i]` past the
node on each of the node's levels, then lowers `n_levels` while the top level is empty, so that searches do not keep
walking empty levels.

On the example of the statement, with the heights of its figure:

```text
level 2:  head ------------------------------> 30
level 1:  head ----------------> 17 ---------> 30
level 0:  head --> 5 --> 12 --> 17 --> 23 --> 30

_predecessors(23)    update = [17, 17, head]; update[0].forward[0] holds 23, so 23 is present
put(20), height 2    update = [17, 17, head]: 20 is linked in after 17 on levels 0 and 1
then remove(30)      update = [23, 20, head]: each links past 30; level 2 is left empty, n_levels drops to 2
```

**Cost.** Read the search path backward, from where it ends on level 0. At each node the path came from above if
the node also stands one level higher, which happens with probability 1/2, and from the left otherwise, so the path
climbs one level per two steps on average. Level `i` holds about $n/2^i$ nodes, so about one node reaches level
$\log_2 n$, and climbing there takes about $2 \log_2 n$ steps. The levels above hold a constant number of nodes in
expectation and add $O(1)$ steps.

```python
import random

MAX_LEVEL = 32
P_UP = 0.5  # the chance that a node of level i also stands on level i + 1


def random_height(rng: random.Random) -> int:
    """Draws a node height from 1 to MAX_LEVEL using rng, adding a level each time with probability P_UP."""
    height = 1
    while height < MAX_LEVEL and rng.random() < P_UP:
        height += 1
    return height


class Node:
    __slots__ = ("key", "value", "forward")

    def __init__(self, key: int | None, value: object, height: int) -> None:
        self.key = key
        self.value = value
        self.forward = [None] * height  # forward[i] is the next node on level i


class SkipList:
    """Part 1: level 0 links all nodes in key order; each level above links a random part of the level below."""

    def __init__(self, rng: random.Random | None = None) -> None:
        """An empty map. The heights of new nodes are drawn from rng (a new random.Random() if None)."""
        self.rng = rng or random.Random()
        self.head = Node(None, None, MAX_LEVEL)  # stands before every key, on every level
        self.n_levels = 1  # the levels in use are 0 .. n_levels - 1
        self.n_keys = 0

    def __len__(self) -> int:
        """The number of keys."""
        return self.n_keys

    def _predecessors(self, key: int) -> list[Node]:
        """For every level i, the last node on level i whose key is smaller than key."""
        update = [self.head] * MAX_LEVEL  # warning: above n_levels the head is the predecessor
        node = self.head
        for i in range(self.n_levels - 1, -1, -1):
            while node.forward[i] is not None and node.forward[i].key < key:
                node = node.forward[i]  # we go right while the next key is smaller, then one level down
            update[i] = node
        return update

    def get(self, key: int, default: object = None) -> object:
        """The value stored under key, or default if the key is absent."""
        node = self._predecessors(key)[0].forward[0]
        return node.value if node is not None and node.key == key else default

    def put(self, key: int, value: object) -> None:
        """Stores value under key; a key that is present keeps its place and gets the new value."""
        update = self._predecessors(key)
        node = update[0].forward[0]
        if node is not None and node.key == key:
            node.value = value
            return
        height = random_height(self.rng)
        self.n_levels = max(self.n_levels, height)
        new = Node(key, value, height)
        for i in range(height):  # we splice the new node in after its predecessor on each of its levels
            new.forward[i], update[i].forward[i] = update[i].forward[i], new
        self.n_keys += 1

    def remove(self, key: int) -> bool:
        """Removes key and its value and returns True; returns False and changes nothing if it is absent."""
        update = self._predecessors(key)
        node = update[0].forward[0]
        if node is None or node.key != key:
            return False
        for i in range(len(node.forward)):
            update[i].forward[i] = node.forward[i]  # on each of its levels the node follows update[i]
        while self.n_levels > 1 and self.head.forward[self.n_levels - 1] is None:
            self.n_levels -= 1  # warning: drop empty top levels, or searches keep walking them
        self.n_keys -= 1
        return True

    def items(self) -> list[tuple[int, object]]:
        """All (key, value) pairs in ascending key order."""
        pairs, node = [], self.head.forward[0]
        while node is not None:
            pairs.append((node.key, node.value))
            node = node.forward[0]
        return pairs
```

### Part 2

**Positions and spans.** Number the head 0 and the nodes 1 to `n` in key order, and let a link to `None` end at
`n + 1`. Every link stores its *span*, the position it reaches minus the position it starts from, in `span[i]` next
to `forward[i]`. Then:

- The spans of the links a search follows add up to the position where it stops, which `_predecessors` now returns
  for each level as `pos[i]`. A search for `key` stops at the last node with a smaller key, whose position is the
  number of smaller keys: `rank(key)` is `pos[0]`.
- `at(index)` looks for position `index + 1`. On each level it follows a link only if the link does not pass that
  position; the links of level 0 have span 1, so on level 0 it stops exactly there.
- `put` gives the new node the position `p = pos[0] + 1`, and every node from `p` on moves up by one. On a level of
  the new node, the old link from `update[i]`, at position `pos[i]`, reached `pos[i] + span`, which is now one
  further; the new node splits it into `p - pos[i]` before the new node and `span - (p - 1 - pos[i])` after it,
  which add up to `span + 1`. On a level above the new node, the link from `update[i]` jumps over one more node:
  `span + 1`. A level that comes into use starts with the head linked to the end, span `n + 1`, and is then split
  like the others.
- `remove` undoes this: on a level of the node, `update[i]` takes over the node's link with the two spans added
  minus one, and above the node the span shrinks by one.

Each of these touches one link per level, so the expected costs stay $O(\log n)$.

In the example of the statement, the heights come from `random.Random(2)`. The last put, `put(30)`, draws height 1
and finds `pos[0] = 2`, so `p = 3`: on level 0 the link `20 -(1)-> 40` becomes `20 -(1)-> 30 -(1)-> 40`, and on
levels 1 and 2, above the new node, `head -(3)-> 40` becomes `head -(4)-> 40`. The links after the five puts, and
three of the calls:

```text
level 2:  head -(4)-> 40 -(2)-> end
level 1:  head -(4)-> 40 -(2)-> end
level 0:  head -(1)-> 10 -(1)-> 20 -(1)-> 30 -(1)-> 40 -(1)-> 50 -(1)-> end

rank(35)     levels 2 and 1: 40 is not smaller, stay at head; level 0: 10, 20, 30, 1 + 1 + 1   ->  3
at(4)        position 5: level 2 takes head -(4)-> 40; level 0 takes 40 -(1)-> 50              ->  (50, "50")
remove(20)   levels 1 and 2: head -> 40 no longer jumps over 20, span 4 -> 3
```

```python
class SpanNode:
    __slots__ = ("key", "value", "forward", "span")

    def __init__(self, key: int | None, value: object, height: int) -> None:
        self.key = key
        self.value = value
        self.forward = [None] * height  # forward[i] is the next node on level i
        self.span = [1] * height  # span[i] is the number of level-0 steps that forward[i] jumps


class IndexedSkipList:
    """Part 2: Part 1 plus a span on every link, so that positions add up along a search path."""
    # the head has position 0, the nodes 1 .. n in key order, and a link to None ends at position n + 1;
    # the span of a link is the position it reaches minus the position it starts from

    def __init__(self, rng: random.Random | None = None) -> None:
        self.rng = rng or random.Random()
        self.head = SpanNode(None, None, MAX_LEVEL)
        self.n_levels = 1
        self.n_keys = 0

    def __len__(self) -> int:
        return self.n_keys

    def _predecessors(self, key: int) -> tuple[list[SpanNode], list[int]]:
        """For every level i, the last node on level i whose key is smaller than key, and its position."""
        update, pos = [self.head] * MAX_LEVEL, [0] * MAX_LEVEL
        node, p = self.head, 0
        for i in range(self.n_levels - 1, -1, -1):
            while node.forward[i] is not None and node.forward[i].key < key:
                p += node.span[i]
                node = node.forward[i]
            update[i], pos[i] = node, p
        return update, pos

    def get(self, key: int, default: object = None) -> object:
        node = self._predecessors(key)[0][0].forward[0]
        return node.value if node is not None and node.key == key else default

    def put(self, key: int, value: object) -> None:
        """Stores value under key, updating link spans on insertion; a present key only updates its value."""
        update, pos = self._predecessors(key)
        node = update[0].forward[0]
        if node is not None and node.key == key:
            node.value = value
            return
        height = random_height(self.rng)
        for i in range(self.n_levels, height):
            self.head.span[i] = self.n_keys + 1  # a level coming into use: the head's link reaches the end
        self.n_levels = max(self.n_levels, height)
        new = SpanNode(key, value, height)
        p = pos[0] + 1  # the position of the new node; every node from p on moves up by one
        for i in range(height):
            new.forward[i], update[i].forward[i] = update[i].forward[i], new
            # the old link reached pos[i] + span, which is now one further: the new node takes the rest
            new.span[i] = update[i].span[i] - (p - 1 - pos[i])
            update[i].span[i] = p - pos[i]
        for i in range(height, self.n_levels):
            update[i].span[i] += 1  # warning: a link above the new node now jumps over it as well
        self.n_keys += 1

    def remove(self, key: int) -> bool:
        """Removes key, updating link spans, and returns True; returns False and changes nothing if absent."""
        update, _ = self._predecessors(key)
        node = update[0].forward[0]
        if node is None or node.key != key:
            return False
        for i in range(self.n_levels):
            if update[i].forward[i] is node:
                update[i].span[i] += node.span[i] - 1
                update[i].forward[i] = node.forward[i]
            else:
                update[i].span[i] -= 1  # a link above the node no longer jumps over it
        while self.n_levels > 1 and self.head.forward[self.n_levels - 1] is None:
            self.n_levels -= 1
        self.n_keys -= 1
        return True

    def items(self) -> list[tuple[int, object]]:
        """All (key, value) pairs in ascending key order."""
        pairs, node = [], self.head.forward[0]
        while node is not None:
            pairs.append((node.key, node.value))
            node = node.forward[0]
        return pairs

    def rank(self, key: int) -> int:
        """The number of keys smaller than key; key need not be present."""
        return self._predecessors(key)[1][0]

    def at(self, index: int) -> tuple[int, object]:
        """The (key, value) pair whose key has exactly index smaller keys.
        Raises IndexError unless 0 <= index < len(self)."""
        if not 0 <= index < self.n_keys:
            raise IndexError(index)
        node, p = self.head, 0
        for i in range(self.n_levels - 1, -1, -1):
            while node.forward[i] is not None and p + node.span[i] <= index + 1:  # position index + 1
                p += node.span[i]
                node = node.forward[i]
        return node.key, node.value
```

### Follow-ups

- Duplicate keys (a multiset): keep a count in each node and let spans count copies, so that `rank` and `at` still
  add up; or allow equal keys and order them by insertion.
- Range queries: the pairs with `lo <= key < hi` come from one search for `lo` and a walk along level 0, in
  $O(\log n + k)$ for `k` pairs; with spans, `rank(hi) - rank(lo)` counts them in $O(\log n)$.
- The probability: with 1/4 instead of 1/2 a node has 4/3 links on average instead of 2, and a search still takes
  about $2 \log_2 n$ steps (in general $`(1/p)\log_{1/p} n`$), at the price of a wider spread.
- Concurrency: a new node is linked in bottom-up with one compare-and-swap per level, and a removal first marks the
  node, then unlinks it. No operation rebalances distant nodes, which is why concurrent ordered maps such as Java's
  `ConcurrentSkipListMap` are skip lists rather than balanced trees.

<details>
<summary>Checks (runnable)</summary>

```python
import math


def outcome(fn, *args):
    try:
        return fn(*args)
    except IndexError:
        return "IndexError"


# --- the examples of the statement, and empty maps ---
s = SkipList(random.Random(1))
s.put(30, "c")
s.put(10, "a")
s.put(20, "b")
assert s.get(20) == "b" and s.get(25) is None and s.get(25, "-") == "-"
s.put(20, "B")
assert len(s) == 3 and s.items() == [(10, "a"), (20, "B"), (30, "c")]
assert s.remove(10) is True and s.remove(10) is False and s.items() == [(20, "B"), (30, "c")]

t = IndexedSkipList(random.Random(2))
for key in [50, 20, 40, 10, 30]:
    t.put(key, str(key))
assert [t.rank(10), t.rank(35), t.rank(99)] == [0, 3, 5] and t.at(0) == (10, "10") and t.at(4) == (50, "50")
assert t.remove(20) is True and t.rank(35) == 2 and t.at(1) == (30, "30")
assert outcome(t.at, 4) == outcome(t.at, -1) == "IndexError"
for cls in (SkipList, IndexedSkipList):
    empty = cls(random.Random(0))
    assert len(empty) == 0 and empty.items() == [] and empty.get(1) is None and empty.remove(1) is False
assert IndexedSkipList().rank(7) == 0 and outcome(IndexedSkipList().at, 0) == "IndexError"


# --- the structure the statement describes, read from the nodes ---
def level_nodes(s, i: int) -> list:
    out, node = [], s.head.forward[i]
    while node is not None:
        out.append(node)
        node = node.forward[i]
    return out


def check_structure(s) -> None:
    bottom = level_nodes(s, 0)
    keys = [x.key for x in bottom]
    assert len(keys) == len(s) and all(a < b for a, b in zip(keys, keys[1:]))
    assert (len(s) == 0 or s.head.forward[s.n_levels - 1] is not None) and \
        all(s.head.forward[i] is None for i in range(s.n_levels, MAX_LEVEL))  # no empty level in use
    position = {id(x): p for p, x in enumerate(bottom, 1)}
    for i in range(s.n_levels):
        nodes = level_nodes(s, i)
        assert [x.key for x in nodes] == [x.key for x in bottom if len(x.forward) > i]  # level i is part of level 0
        if isinstance(s, IndexedSkipList):
            for x, p in [(s.head, 0)] + [(x, position[id(x)]) for x in nodes]:
                end = len(s) + 1 if x.forward[i] is None else position[id(x.forward[i])]
                assert x.span[i] == end - p, (i, x.key)


# --- random calls against a brute force written from the statement, a dict sorted when order matters;
# no answer may depend on the heights, so each sequence runs with three seeded generators and an unseeded one ---
class Brute:
    def __init__(self) -> None:
        self.d = {}

    def __len__(self) -> int:
        return len(self.d)

    def put(self, key: int, value: object) -> None:
        self.d[key] = value

    def get(self, key: int, default: object = None) -> object:
        return self.d.get(key, default)

    def remove(self, key: int) -> bool:
        return self.d.pop(key, None) is not None  # the values stored below are never None

    def items(self) -> list:
        return sorted(self.d.items())

    def rank(self, key: int) -> int:
        return sum(k < key for k in self.d)

    def at(self, index: int) -> tuple:
        if not 0 <= index < len(self.d):
            raise IndexError(index)
        return self.items()[index]


def run(s, calls: list) -> list:
    out = []
    for i, (name, args) in enumerate(calls):
        out.append(outcome(getattr(s, name), *args))
        if i % 25 == 0 and not isinstance(s, Brute):
            check_structure(s)
    return out + [s.items(), len(s)]


rng = random.Random(7)
for trial in range(60):
    cls = IndexedSkipList if trial % 2 else SkipList
    names = ["put", "put", "get", "remove"] + (["rank", "at"] if cls is IndexedSkipList else [])
    top, calls = rng.choice([5, 30, 200]), []
    for name in rng.choices(names, k=rng.randint(0, 400)):
        key = rng.randint(-2, top)
        calls.append((name, (key, f"v{len(calls)}") if name == "put" else (key // 2 if name == "at" else key,)))
    expected = run(Brute(), calls)
    for seed in (1, 2, 3, None):
        s = cls(None if seed is None else random.Random(seed))
        assert run(s, calls) == expected, (trial, seed)
        check_structure(s)


# --- the cost: about 2 log2(n) steps per search, as the analysis predicts ---
def search_steps(s, key: int) -> int:
    n_steps, node = 0, s.head
    for i in range(s.n_levels - 1, -1, -1):
        while node.forward[i] is not None and node.forward[i].key < key:
            node, n_steps = node.forward[i], n_steps + 1
        n_steps += 1  # the step down
    return n_steps


n = 1 << 12
keys = list(range(n))
random.Random(5).shuffle(keys)
for cls in (SkipList, IndexedSkipList):
    s = cls(random.Random(11))
    for key in keys:
        s.put(key, None)
    check_structure(s)
    mean_steps = sum(search_steps(s, key) for key in range(n)) / n
    print(f"{cls.__name__}: n = {n}, {s.n_levels} levels, {mean_steps:.1f} steps per search "
          f"(2 log2 n = {2 * math.log2(n):.0f})")
    assert s.n_levels <= 2 * math.log2(n) and mean_steps <= 2.5 * math.log2(n)
assert [s.at(i)[0] for i in range(0, n, 97)] == list(range(0, n, 97)) and s.rank(n // 2) == n // 2
```

</details>

</details>
