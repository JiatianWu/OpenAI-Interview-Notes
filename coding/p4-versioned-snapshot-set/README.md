# Set with Snapshots

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★☆☆☆☆ | Medium | SWE | data-structure, hashmap, snapshot, binary-search | 2 parts | Phone screen |
<!-- meta:end -->

## Problem

A *snapshot set* is a set of integers that changes through `add` and `discard` and can freeze its current
contents into a *snapshot*, to be read later. The set starts empty. Each call to `snapshot()` returns a new
*snapshot id*: 1 on the first call, then 2, 3, ... Snapshot `s` holds exactly the values that were in the set
when the call that returned `s` was made, and later changes to the set never change it. An id is *valid* once
`snapshot()` has returned it; `0`, negative ids and ids not returned yet are invalid. Both parts implement
these operations:

- `add(x)` inserts the integer `x` and returns `True`; if `x` is already in the set, nothing changes and it
  returns `False`.
- `discard(x)` removes `x` and returns `True`; if `x` is not in the set, nothing changes and it returns
  `False`.
- `x in s` and `len(s)` tell whether `x` is in the set now and how many values it holds now.
- `snapshot()` freezes the current contents and returns the new snapshot id.
- `members(snap_id)` returns the values of snapshot `snap_id` in ascending order as a new list, so changing
  the list changes nothing stored. It raises `KeyError` if `snap_id` is not valid.

### Part 1 — Snapshots by copying

Implement `SnapshotSet`. For a set of `n` values, `snapshot()` may take O(n log n) time and keep O(n) more
memory, and `members` takes O(k) time for a snapshot of `k` values. `add`, `discard`, `in` and `len` take O(1)
average time, as on a Python `set`.

```py
class SnapshotSet:
    def __init__(self) -> None: ...

    def add(self, x: int) -> bool:
        """Adds x. Returns True if x was not in the set, False (and nothing changes) if it was."""

    def discard(self, x: int) -> bool:
        """Removes x. Returns True if x was in the set, False (and nothing changes) if it was not."""

    def __contains__(self, x: int) -> bool: ...
    def __len__(self) -> int: ...

    def snapshot(self) -> int:
        """Freezes the current contents and returns the new snapshot's id: 1 on the first call, then 2, 3, ..."""

    def members(self, snap_id: int) -> list[int]:
        """The values in snapshot snap_id, ascending, as a new list. Raises KeyError if snapshot() has not
        returned snap_id."""
```

Example:

```text
s = SnapshotSet()
s.add(5)          # True        -- now {5}
s.add(3)          # True        -- now {3, 5}
s.add(5)          # False       -- 5 is already in the set
s.snapshot()      # 1           -- snapshot 1 holds {3, 5}
s.discard(5)      # True        -- now {3}
s.add(8)          # True        -- now {3, 8}
s.discard(4)      # False       -- 4 is not in the set
s.snapshot()      # 2           -- snapshot 2 holds {3, 8}
s.members(1)      # [3, 5]
s.members(2)      # [3, 8]
len(s), 5 in s    # (2, False)  -- the live set is {3, 8}
s.members(3)      # KeyError    -- snapshot() has returned only 1 and 2
```

### Part 2 — Snapshots that copy nothing

A *change* is a call to `add` or `discard` that returns `True`. Implement `CompactSnapshotSet` with the
operations of Part 1 and one more, `contains(x, snap_id)`, which tells whether `x` was in snapshot `snap_id`
and raises `KeyError` like `members`. After `m` changes, in which `U` distinct values were added:

- `snapshot()` takes O(1) time and O(1) memory: it copies nothing.
- A change keeps O(1) more memory (amortised), and `add`, `discard`, `in` and `len` take O(1) average time.
- `contains(x, snap_id)` takes O(log m) time and `members(snap_id)` O(U log m).

```py
class CompactSnapshotSet:
    # __init__, add, discard, __contains__, __len__, snapshot and members as in SnapshotSet

    def contains(self, x: int, snap_id: int) -> bool:
        """Whether x was in snapshot snap_id. Raises KeyError if snapshot() has not returned snap_id."""
```

Example: a value that is added and removed again between two snapshots is in neither of them.

```text
v = CompactSnapshotSet()
v.add(10); v.add(-4)          # now {-4, 10}
v.snapshot()                  # 1         -- snapshot 1 holds {-4, 10}
v.add(7); v.discard(7)        # 7 comes and goes before the next snapshot
v.discard(10)                 # now {-4}
v.snapshot()                  # 2         -- snapshot 2 holds {-4}
v.add(10)                     # now {-4, 10}
v.snapshot()                  # 3         -- snapshot 3 holds {-4, 10}
v.members(2)                  # [-4]
v.contains(10, 1), v.contains(10, 2), v.contains(10, 3)   # (True, False, True) -- 10 is in snapshots 1 and 3
v.contains(7, 2)              # False     -- no snapshot holds 7
v.contains(10, 4)             # KeyError  -- only 3 snapshots exist
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding: whether snapshot ids start at 0 or 1 and what an invalid id does (here they
start at 1 and an invalid id raises `KeyError`), and that `members` must not hand out what it stores, since
a caller could then change a snapshot through it.

### Part 1

A snapshot is a copy of the set at that moment. We store it as a sorted tuple: sorting once in `snapshot()`
gives `members` its order, and nobody can change a tuple, so `members` returns a new list built from it in
O(k). Snapshot `s` sits at index `s - 1` of a list, so the valid ids are `1, ..., len(list)`. The cost is in
`snapshot()`: O(n log n) time and O(n) memory, so `S` snapshots of a set that hardly changes keep `S` copies
of nearly the same values.

```python
class SnapshotSet:
    """Part 1: every snapshot stores a sorted copy of the set."""

    def __init__(self) -> None:
        self._items: set[int] = set()
        self._snapshots: list[tuple[int, ...]] = []  # snapshot id s is stored at index s - 1

    def add(self, x: int) -> bool:
        """Adds x. Returns True if x was not in the set, False (and nothing changes) if it was."""
        if x in self._items:
            return False
        self._items.add(x)
        return True

    def discard(self, x: int) -> bool:
        """Removes x. Returns True if x was in the set, False (and nothing changes) if it was not."""
        if x not in self._items:
            return False
        self._items.remove(x)
        return True

    def __contains__(self, x: int) -> bool:
        return x in self._items

    def __len__(self) -> int:
        return len(self._items)

    def snapshot(self) -> int:
        """Freezes the current contents and returns the new snapshot's id: 1 on the first call, then 2, 3, ..."""
        self._snapshots.append(tuple(sorted(self._items)))  # warning: a copy; a reference to the live set would change with it
        return len(self._snapshots)

    def members(self, snap_id: int) -> list[int]:
        """The values in snapshot snap_id, ascending, as a new list. Raises KeyError if snapshot() has not
        returned snap_id."""
        if not 1 <= snap_id <= len(self._snapshots):  # warning: ids start at 1, and 0 or -1 must not index the list
            raise KeyError(snap_id)
        return list(self._snapshots[snap_id - 1])  # a new list, so the caller cannot edit the snapshot
```

### Part 2

Between two snapshots only the changed values differ, so most of each copy repeats the one before it. We store
the changes instead of the states.

1. The *version* of a change is the number of snapshots taken before it. Snapshot `s` is taken by the `s`-th
   call, so it sees exactly the changes of version less than `s`, and `snapshot()` only increments the counter
   `_n_snapshots`, which is also the version of a change made now.
2. A change *flips* its value: `add` makes an absent value present, `discard` makes a present value absent.
   Every value starts absent, so it is present after an odd number of flips. Hence `x` is in snapshot `s`
   exactly when the number of its flips of version less than `s` is odd.
3. `_flips[x]` lists the versions of the flips of `x`. Versions only grow, so the list is sorted, and
   `bisect_left(flips, s)` counts the entries less than `s`: `contains` in O(log m).
4. Two flips of `x` with the same version, with no snapshot between them, are seen together by every later
   snapshot or by none, so they cancel: `_flip` removes the last entry instead of appending a second one with
   the same version. Each list then holds at most one entry per version, and a value whose list becomes empty
   is dropped.
5. `members(s)` sorts the at most `U` values that have a list, in O(U log U), and tests each of them in
   O(log m). Each of the `U` values was added by a change, so `U` is at most `m`, and the total is O(U log m).
   The live set is the parity of the whole list, and `len` is the counter `_n_items`.

The example, with `_flips` after each call:

```text
call          _flips afterwards              _n_snapshots
add(10)       {10: [0]}                      0
add(-4)       {-4: [0], 10: [0]}             0
snapshot()    {-4: [0], 10: [0]}             1
add(7)        {-4: [0], 7: [1], 10: [0]}     1
discard(7)    {-4: [0], 10: [0]}             1    the second flip of version 1 cancels the first
discard(10)   {-4: [0], 10: [0, 1]}          1
snapshot()    {-4: [0], 10: [0, 1]}          2
add(10)       {-4: [0], 10: [0, 1, 2]}       2
snapshot()    {-4: [0], 10: [0, 1, 2]}       3
```

`contains(10, s)` counts the flips of `10` of version less than `s`: 1, 2 and 3 for `s` = 1, 2, 3, so `10` is in
snapshots 1 and 3 but not in 2. `members(2)` finds one such flip for `-4` and two for `10`, and returns `[-4]`;
`7` has no list left, so no snapshot holds it.

```python
import bisect


class CompactSnapshotSet:
    """Part 2: per value, the versions at which it entered or left the set."""
    # a change flips a value (in when absent, out when present) and every value starts out
    # the version of a flip is the number of snapshots taken before it; snapshot s sees the flips of version < s
    # so x is in snapshot s iff the number of its flips of version < s is odd

    def __init__(self) -> None:
        self._flips: dict[int, list[int]] = {}  # x -> versions of its flips, increasing
        self._n_items = 0
        self._n_snapshots = 0  # also the version of a flip made now

    def _flip(self, x: int) -> None:
        """Records a flip of x at the current version, cancelling a same-version flip (pruning if empty)."""
        flips = self._flips.setdefault(x, [])
        if flips and flips[-1] == self._n_snapshots:
            flips.pop()  # warning: two flips with no snapshot in between cancel, no snapshot can see either
            if not flips:
                del self._flips[x]
        else:
            flips.append(self._n_snapshots)

    def __contains__(self, x: int) -> bool:
        return len(self._flips.get(x, ())) % 2 == 1  # the live state counts every flip

    def __len__(self) -> int:
        return self._n_items

    def add(self, x: int) -> bool:
        """Adds x. Returns True if x was not in the set, False (and nothing changes) if it was."""
        if x in self:
            return False
        self._flip(x)
        self._n_items += 1
        return True

    def discard(self, x: int) -> bool:
        """Removes x. Returns True if x was in the set, False (and nothing changes) if it was not."""
        if x not in self:
            return False
        self._flip(x)
        self._n_items -= 1
        return True

    def snapshot(self) -> int:
        """Freezes the current contents and returns the new snapshot's id: 1 on the first call, then 2, 3, ..."""
        # we close the current version; nothing is copied
        self._n_snapshots += 1
        return self._n_snapshots

    def _check(self, snap_id: int) -> None:
        """Raises KeyError unless snap_id is an existing snapshot id (1 <= snap_id <= _n_snapshots)."""
        if not 1 <= snap_id <= self._n_snapshots:  # warning: the current version is not a snapshot yet
            raise KeyError(snap_id)

    def contains(self, x: int, snap_id: int) -> bool:
        """Whether x was in snapshot snap_id. Raises KeyError if snapshot() has not returned snap_id."""
        self._check(snap_id)
        # warning: bisect_left counts the flips of version < snap_id; a flip of version snap_id came after it
        return bisect.bisect_left(self._flips.get(x, ()), snap_id) % 2 == 1

    def members(self, snap_id: int) -> list[int]:
        """The values in snapshot snap_id, ascending, as a new list. Raises KeyError if snapshot() has not
        returned snap_id."""
        self._check(snap_id)
        return [x for x in sorted(self._flips) if bisect.bisect_left(self._flips[x], snap_id) % 2 == 1]
```

### Follow-ups

- `members` in time proportional to the snapshot rather than to `U`: a persistent balanced search tree (a treap
  with path copying, say) shares unchanged subtrees between versions. A change copies O(log n) nodes,
  `snapshot()` keeps the current root, and `members(s)` walks the tree of root `s` in O(k).
- Compare snapshots `a < b`: `x` differs between them exactly when an odd number of its flips have a version in
  `[a, b)`, which two `bisect` calls count. To avoid testing all `U` values, log every change and record the
  log's length at each snapshot, as
  [Follow Graph & Recommendations (Social Network)](../re/p1-re-social-network/README.md) does with the same
  per-key histories for the edges of a follow graph.
- Releasing old snapshots: once no id below `s` can be asked for, every remaining snapshot sees all the flips of
  version less than `s`, so only their parity matters and they collapse into one flip of version 0, or none.

<details>
<summary>Checks (runnable)</summary>

```python
import random
import tracemalloc


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


# --- the example of Part 1, on both classes ---
for make in (SnapshotSet, CompactSnapshotSet):
    s = make()
    assert [s.add(5), s.add(3), s.add(5), s.snapshot()] == [True, True, False, 1]
    assert [s.discard(5), s.add(8), s.discard(4), s.snapshot()] == [True, True, False, 2]
    assert s.members(1) == [3, 5] and s.members(2) == [3, 8] and (len(s), 5 in s) == (2, False)
    for bad in (3, 0, -1):
        expect(KeyError, s.members, bad)
    s.members(1).append(99)                           # the caller's list, not the snapshot
    s.add(5)
    assert s.snapshot() == 3 and s.members(3) == [3, 5, 8] and s.members(1) == [3, 5]
    empty = make()
    assert empty.snapshot() == 1 and empty.members(1) == [] and len(empty) == 0

# --- the example of Part 2 ---
v = CompactSnapshotSet()
assert [v.add(10), v.add(-4), v.snapshot(), v.add(7), v.discard(7), v.discard(10), v.snapshot()] == [
    True, True, 1, True, True, True, 2]
assert v.add(10) and v.snapshot() == 3
assert [v.members(s) for s in (1, 2, 3)] == [[-4, 10], [-4], [-4, 10]]
assert [v.contains(10, s) for s in (1, 2, 3)] == [True, False, True]
assert not any(v.contains(7, s) for s in (1, 2, 3)) and v.contains(123, 3) is False
expect(KeyError, v.contains, 10, 4)
expect(KeyError, v.contains, 10, 0)


# --- brute force from the statement: a frozen copy of the whole set per snapshot ---
N_SAME_VERSION = [0]                                  # changes of a value already changed since the last snapshot


def model(ops):
    live, frozen, out, last_change = set(), [], [], {}
    for op, x in ops:
        if op in ("add", "discard"):
            changed = (x in live) == (op == "discard")
            if changed:
                N_SAME_VERSION[0] += last_change.get(x) == len(frozen)
                last_change[x] = len(frozen)
                live ^= {x}
            out.append(changed)
        elif op == "snapshot":
            frozen.append(frozenset(live))
            out.append(len(frozen))
        elif op == "now":
            out.append((x in live, len(live)))
        else:
            snap_id = x if op == "members" else x[1]
            if not 1 <= snap_id <= len(frozen):
                out.append("KeyError")
            else:
                out.append(sorted(frozen[snap_id - 1]) if op == "members" else x[0] in frozen[snap_id - 1])
    return out


def run(make, ops):
    s, out = make(), []
    for op, x in ops:
        try:
            if op == "snapshot":
                out.append(s.snapshot())
            elif op == "now":
                out.append((x in s, len(s)))
            elif op == "contains":
                out.append(s.contains(*x))
            else:
                out.append(getattr(s, op)(x))         # add, discard, members
        except KeyError:
            out.append("KeyError")
    return out


rng = random.Random(3)
OPS, WEIGHTS = ["add", "discard", "snapshot", "members", "contains", "now"], [7, 5, 3, 2, 2, 1]
for trial in range(400):
    universe = rng.randint(1, 12)                     # few values, so a value often comes and goes in one version
    ops, n_snaps = [], 0
    for op in rng.choices(OPS, WEIGHTS, k=rng.randint(0, 120)):
        x = rng.randint(-universe, universe)
        n_snaps += op == "snapshot"
        if op == "members":
            x = rng.randint(-1, n_snaps + 1)
        elif op == "contains":
            x = (x, rng.randint(0, n_snaps + 1))
        ops.append((op, x))
    assert run(CompactSnapshotSet, ops) == model(ops), trial
    plain = [(op, x) for op, x in ops if op != "contains"]
    assert run(SnapshotSet, plain) == model(plain), trial
assert N_SAME_VERSION[0] > 1000, N_SAME_VERSION

# --- Part 2 copies nothing: 20,000 snapshots of a 20,000-value set allocate almost no memory ---
big = CompactSnapshotSet()
for x in range(20_000):
    big.add(x)
tracemalloc.start()
before = tracemalloc.get_traced_memory()[0]
for _ in range(20_000):
    big.snapshot()
grown = tracemalloc.get_traced_memory()[0] - before
tracemalloc.stop()
assert grown < 10_000, grown                          # a copy per snapshot would be gigabytes
assert big.members(20_000) == list(range(20_000)) and big.contains(19_999, 1)
print("bytes added by 20,000 snapshots:", grown)
print("all checks passed")
```

</details>

</details>
