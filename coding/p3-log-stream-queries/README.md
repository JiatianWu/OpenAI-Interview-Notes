# Log Stream Queries

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★★☆☆☆ | Medium | SWE | binary-search, hashmap, indexing, streaming | 3 parts / 60 min | Phone screen |
<!-- meta:end -->

## Problem

A *log record* has an integer *time* and a set of *fields*, given as a dict from field names to string values;
different records may have different fields, or none. A *log store* receives records one at a time through
`append` and answers queries about the records stored so far. A *time range* `[start, end)` is half-open: it
contains the records with `start <= time < end`, and it is empty when `start >= end`. Below, `n` is the number of
stored records.

### Part 1 — Counting a time range

Records arrive in time order: the time of each record is at least the time of the record stored before it, and
equal times are allowed. `append` stores a record; a record whose time is smaller than that of the last stored
record raises `ValueError` and is not stored. `count(start, end)` returns the number of stored records in the time
range. `append` takes amortised $O(1)$ time and `count` takes $O(\log n)$.

```py
class LogStore:
    def __init__(self) -> None: ...

    def append(self, time: int, fields: dict[str, str]) -> None:
        """Stores the record. Raises ValueError if time is smaller than the time of the last stored
        record; nothing changes then."""

    def count(self, start: int, end: int) -> int:
        """The number of stored records with start <= time < end; 0 if start >= end."""
```

Example:

```text
s = LogStore()
s.append(10, {"level": "info"})
s.append(12, {"level": "error"})
s.append(12, {})                    # an equal time is fine, and so is a record without fields
s.append(15, {"level": "error"})
s.count(10, 15)     # 3  -- times 10, 12 and 12; 15 is not in [10, 15)
s.count(12, 13)     # 2
s.count(16, 100)    # 0
s.count(15, 10)     # 0  -- an empty range
s.append(14, {})    # ValueError -- 14 is before 15
```

### Part 2 — Field filters and top values

A *condition* is a dict `where` from field names to values. A record *matches* it when the record has every field
of `where`, each with exactly the given value; a record that lacks one of these fields does not match.

- `count(start, end, where)` counts the matching records of the time range; when `where` is `None` or empty it
  counts all records of the range.
- `top(field, k, start, end)` takes the records of the range that have `field` and counts how many of them carry
  each value of `field`. It returns the `k` most frequent values as `(value, count)` pairs, larger counts first and
  equal counts ordered by the smaller value (string comparison); all of them if fewer than `k` values occur, and
  `[]` if no record of the range has the field. `k < 1` raises `ValueError`.

`append` takes amortised $O(1)$ time per field of the record. `count` takes $O(\log n)$ time when `where` has at
most one field, and `top` takes $O(d \log n)$ time, where `d` is the number of distinct values of `field` among all
stored records, however many records the range contains.

```py
class FieldLogStore:
    def __init__(self) -> None: ...

    def append(self, time: int, fields: dict[str, str]) -> None:
        """As in Part 1."""

    def count(self, start: int, end: int, where: dict[str, str] | None = None) -> int:
        """The number of stored records with start <= time < end that match where, or all of them if
        where is None or empty; 0 if start >= end."""

    def top(self, field: str, k: int, start: int, end: int) -> list[tuple[str, int]]:
        """The k most frequent values of field among the records with start <= time < end that have it,
        as (value, count) pairs: larger counts first, equal counts by the smaller value. Fewer pairs if
        fewer values occur, [] if none. Raises ValueError if k < 1."""
```

Example:

```text
s = FieldLogStore()
s.append(10, {"level": "info", "svc": "api"})
s.append(12, {"level": "error", "svc": "api"})
s.append(12, {"level": "error", "svc": "db"})
s.append(15, {"level": "warn", "svc": "api", "user": "u7"})
s.append(20, {"svc": "db"})
s.append(21, {"level": "error", "svc": "api"})
s.count(10, 21)                                      # 5
s.count(0, 100, {"level": "error"})                  # 3
s.count(0, 100, {"level": "error", "svc": "api"})    # 2  -- times 12 and 21
s.count(0, 100, {"region": "eu"})                    # 0  -- no record has a region
s.top("level", 2, 0, 100)    # [("error", 3), ("info", 1)]  -- info and warn tie at 1, and "info" < "warn"
s.top("svc", 3, 12, 21)      # [("api", 2), ("db", 2)]      -- only two values occur in [12, 21)
s.top("user", 1, 16, 30)     # []                           -- no record in [16, 30) has a user
s.top("svc", 0, 0, 100)      # ValueError
```

### Part 3 — Late records

Records may now arrive out of order, within a bound `max_delay >= 0` fixed at construction. Let `newest` be the
largest time stored so far. A record with `time < newest - max_delay` is *too late*: `append` drops it, changes
nothing and returns `False`. Any other record is stored, wherever its time falls among the stored ones, and
`append` returns `True`; the first record is always stored. Queries see every stored record, exactly as in Part 2.
For a record with `f` fields, `append` takes $O((f + 1)(\log n + w))$ time, where `w` is the number of stored
records with a larger time; `count` and `top` keep the costs of Part 2.

```py
class LateLogStore:
    def __init__(self, max_delay: int) -> None:
        """Raises ValueError if max_delay < 0."""

    def append(self, time: int, fields: dict[str, str]) -> bool:
        """Stores the record and returns True, unless time < newest - max_delay, where newest is the
        largest time stored so far: then the record is dropped and False is returned."""

    def count(self, start: int, end: int, where: dict[str, str] | None = None) -> int:
        """As in Part 2."""

    def top(self, field: str, k: int, start: int, end: int) -> list[tuple[str, int]]:
        """As in Part 2."""
```

Example:

```text
s = LateLogStore(max_delay=5)
s.append(100, {"svc": "api"})     # True
s.append(103, {"svc": "db"})      # True
s.append(98, {"svc": "api"})      # True   -- 98 >= 103 - 5
s.append(97, {"svc": "db"})       # False  -- 97 < 98: too late, dropped
s.append(110, {"svc": "api"})     # True   -- newest is now 110
s.append(105, {"svc": "db"})      # True   -- 105 >= 110 - 5
s.append(104, {"svc": "api"})     # False  -- 104 < 105
s.count(95, 105)                  # 3      -- times 98, 100 and 103
s.count(0, 200, {"svc": "db"})    # 2      -- times 103 and 105
s.top("svc", 5, 0, 200)           # [("api", 3), ("db", 2)]
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming up front: whether a time range includes its end (here it does not; with integer times a closed
range `[a, b]` is `[a, b + 1)`), and how `top` breaks a tie (here by the smaller value, so the answer is unique).

### Part 1

The times arrive sorted, so the list of stored times stays sorted when each new time goes at its end. The records
of `[start, end)` are then one slice of the list: it starts at the first time `>= start`, at position
`bisect_left(times, start)`, and stops before the first time `>= end`, at position `bisect_left(times, end)`. The
difference of the two positions is the count: two binary searches, $O(\log n)$. For `start > end` that difference
could be negative, so `count` returns 0 for an empty range before it bisects. Counting needs only the times, so the
fields are not kept.

```python
import bisect


class LogStore:
    """Part 1: records arrive in time order, so the list of their times is sorted."""

    def __init__(self) -> None:
        self._times: list[int] = []

    def append(self, time: int, fields: dict[str, str]) -> None:
        """Stores the record. Raises ValueError if time is smaller than the time of the last stored
        record; nothing changes then."""
        if self._times and time < self._times[-1]:
            raise ValueError(f"time {time} is before the last record ({self._times[-1]})")
        self._times.append(time)  # counting needs only the times

    def count(self, start: int, end: int) -> int:
        """The number of stored records with start <= time < end; 0 if start >= end."""
        if start >= end:
            return 0  # warning: for start > end the difference below can be negative
        # bisect_left at both ends: a record at start is in the range, a record at end is not
        return bisect.bisect_left(self._times, end) - bisect.bisect_left(self._times, start)
```

### Part 2

**One sorted list per field value.** Next to `_all`, the list of all times, keep a list for every pair
`(field, value)` that has occurred, `_index[field][value]`, with the times of the records that have this field and
value. Each time sits next to its record id, the record's position in arrival order, which indexes `_fields`.
Records arrive in time order, so appending keeps every list sorted, and the entries of a list with a time in
`[start, end)` are again one slice, which `_span` finds by two binary searches. One condition costs $O(\log n)$:
the answer is the length of the slice of its list, and 0 at once if the pair has never occurred.

**Several conditions.** A matching record lies in the slice of every condition, so take the shortest slice and
check the other conditions on each of its records: $O(c \log n)$ for the `c` slices, plus $O(c)$ per record of the
shortest one.

**Top values.** There are two ways to count the values of `field` in a range:

- the slice of each list `(field, v)` gives the count of `v`, $O(\log n)$ per value and $O(d \log n)$ in all; a
  value whose slice is empty is left out, or it would come out with a count of 0;
- or walk the `r` records of the range and count their values, $O(r)$.

Both give the same counts, so take the cheaper one. The slice of `_all` gives `r`, and `top` walks the records when
`r` is at most `d` times the bit length of `n` (about $d \log n$), and bisects otherwise. Either way the cost stays
within $O(d \log n)$, and a narrow range is cheap even for a field with many values. In the example,
`top("svc", 3, 12, 21)` has `r = 4` records against `d = 2` values and `n = 6`, whose bit length is 3, so it walks
the records. `heapq.nsmallest` with the key `(-count, value)` then picks the `k` pairs in the required order.

```python
import bisect
import heapq
from collections import Counter


class FieldLogStore:
    """Part 2: a time-sorted list of record ids for all records and one for every (field, value) pair."""
    # records arrive in time order, so appending keeps every list sorted, and the entries of a list
    # with a time in [start, end) form one slice of it, found by two bisections

    def __init__(self) -> None:
        self._fields: list[dict[str, str]] = []  # record id -> fields
        self._all: tuple[list[int], list[int]] = ([], [])  # (times, record ids) of all records, by time
        self._index: dict[str, dict[str, tuple[list[int], list[int]]]] = {}  # field -> value -> (times, ids)

    def append(self, time: int, fields: dict[str, str]) -> None:
        """Stores the record and indexes its fields. Raises ValueError without changing state if time
        precedes the last stored record."""
        times = self._all[0]
        if times and time < times[-1]:
            raise ValueError(f"time {time} is before the last record ({times[-1]})")
        rid = len(self._fields)
        self._fields.append(dict(fields))  # we copy the dict, the caller may reuse it
        lists = [self._index.setdefault(f, {}).setdefault(v, ([], [])) for f, v in fields.items()]
        for times, ids in [self._all] + lists:
            times.append(time)
            ids.append(rid)

    @staticmethod
    def _span(times: list[int], start: int, end: int) -> tuple[int, int]:
        """The positions lo..hi-1 of the times in [start, end)."""
        return bisect.bisect_left(times, start), bisect.bisect_left(times, end)

    def count(self, start: int, end: int, where: dict[str, str] | None = None) -> int:
        """The number of stored records with start <= time < end that match where, or all of them if
        where is None or empty; 0 if start >= end."""
        if start >= end:
            return 0
        if not where:
            lo, hi = self._span(self._all[0], start, end)
            return hi - lo
        # the shortest slice among the conditions has the fewest candidates; we check the others on each
        shortest = None
        for field, value in where.items():
            entry = self._index.get(field, {}).get(value)
            if entry is None:
                return 0  # no record has this field with this value
            lo, hi = self._span(entry[0], start, end)
            if shortest is None or hi - lo < shortest[1] - shortest[0]:
                shortest = (lo, hi, entry[1])
        lo, hi, ids = shortest
        if len(where) == 1:
            return hi - lo
        return sum(all(self._fields[rid].get(f) == v for f, v in where.items()) for rid in ids[lo:hi])

    def top(self, field: str, k: int, start: int, end: int) -> list[tuple[str, int]]:
        """Returns up to k (value, count) pairs for field in [start, end), highest count then smallest
        value first ([] if none). Raises ValueError if k < 1."""
        if k < 1:
            raise ValueError("k must be at least 1")
        values = self._index.get(field, {})
        if start >= end or not values:
            return []
        lo, hi = self._span(self._all[0], start, end)
        if hi - lo <= len(values) * len(self._fields).bit_length():
            # few records in the range: we count their values one by one, O(r)
            records = (self._fields[rid] for rid in self._all[1][lo:hi])
            counts = Counter(fields[field] for fields in records if field in fields)
        else:
            # many records: one slice per value of the field, O(d log n)
            counts = Counter()
            for value, (times, _) in values.items():
                v_lo, v_hi = self._span(times, start, end)
                if v_hi > v_lo:  # warning: a value absent from the range must not come out with count 0
                    counts[value] = v_hi - v_lo
        # warning: larger counts first and, among equal counts, the smaller value: the key is (-count, value)
        return heapq.nsmallest(k, counts.items(), key=lambda item: (-item[1], item[0]))
```

### Part 3

**Inserting in place.** A record that is not too late goes into the list of all times and into the list of each of
its fields, at the position its time requires. We insert it after every stored time `<= time` (`bisect_right`), so
that only the entries with a larger time move, at most `w` per list. Each of them has a time in `(time, newest]`,
and `time >= newest - max_delay`, so they belong to the records of the last `max_delay` time units. A record in time
order has `w = 0` and lands at the end, as in Part 2. The list of all times stays sorted, so `newest` is its last
entry, and `count` and `top` are those of Part 2, unchanged.

**Why the delay is bounded.** Without a bound, a record older than all others would go to the front of every list
and shift all of it, $O(n)$ per `append`; the follow-ups deal with that case.

```python
import bisect
import heapq
from collections import Counter


class LateLogStore:
    """Part 3: as Part 2, but a record may arrive up to max_delay late; it is inserted in place."""
    # we insert after every stored time <= the new time, so only newer entries move; their times lie
    # in (time, newest] with time >= newest - max_delay, so they are records of the last max_delay time units

    def __init__(self, max_delay: int) -> None:
        if max_delay < 0:
            raise ValueError("max_delay must be >= 0")
        self.max_delay = max_delay
        self._fields: list[dict[str, str]] = []  # record id (arrival order) -> fields
        self._all: tuple[list[int], list[int]] = ([], [])  # (times, record ids) of all records, by time
        self._index: dict[str, dict[str, tuple[list[int], list[int]]]] = {}  # field -> value -> (times, ids)

    def append(self, time: int, fields: dict[str, str]) -> bool:
        """Stores the record and returns True, unless time < newest - max_delay, where newest is the
        largest time stored so far: then the record is dropped and False is returned."""
        times = self._all[0]
        if times and time < times[-1] - self.max_delay:  # the times are sorted, so times[-1] is newest
            return False  # too late: dropped, nothing changes
        rid = len(self._fields)
        self._fields.append(dict(fields))
        lists = [self._index.setdefault(f, {}).setdefault(v, ([], [])) for f, v in fields.items()]
        for times, ids in [self._all] + lists:
            i = bisect.bisect_right(times, time)  # warning: after the equal times, so only newer entries move
            times.insert(i, time)
            ids.insert(i, rid)
        return True

    @staticmethod
    def _span(times: list[int], start: int, end: int) -> tuple[int, int]:
        """The positions lo..hi-1 of the times in [start, end)."""
        return bisect.bisect_left(times, start), bisect.bisect_left(times, end)

    def count(self, start: int, end: int, where: dict[str, str] | None = None) -> int:
        """The number of stored records with start <= time < end that match where, or all of them if
        where is None or empty; 0 if start >= end."""
        if start >= end:
            return 0
        if not where:
            lo, hi = self._span(self._all[0], start, end)
            return hi - lo
        shortest = None
        for field, value in where.items():
            entry = self._index.get(field, {}).get(value)
            if entry is None:
                return 0
            lo, hi = self._span(entry[0], start, end)
            if shortest is None or hi - lo < shortest[1] - shortest[0]:
                shortest = (lo, hi, entry[1])
        lo, hi, ids = shortest
        if len(where) == 1:
            return hi - lo
        return sum(all(self._fields[rid].get(f) == v for f, v in where.items()) for rid in ids[lo:hi])

    def top(self, field: str, k: int, start: int, end: int) -> list[tuple[str, int]]:
        """Returns up to k (value, count) pairs for field in [start, end), highest count then smallest
        value first ([] if none). Raises ValueError if k < 1."""
        if k < 1:
            raise ValueError("k must be at least 1")
        values = self._index.get(field, {})
        if start >= end or not values:
            return []
        lo, hi = self._span(self._all[0], start, end)
        if hi - lo <= len(values) * len(self._fields).bit_length():
            records = (self._fields[rid] for rid in self._all[1][lo:hi])
            counts = Counter(fields[field] for fields in records if field in fields)
        else:
            counts = Counter()
            for value, (times, _) in values.items():
                v_lo, v_hi = self._span(times, start, end)
                if v_hi > v_lo:
                    counts[value] = v_hi - v_lo
        return heapq.nsmallest(k, counts.items(), key=lambda item: (-item[1], item[0]))
```

### Follow-ups

- Retention: forget the records older than `newest - R`. Every list loses a prefix, so keep a start offset per list
  and compact a list once half of it is dead, amortised $O(1)$ per forgotten entry.
- Records late by any amount: a sorted container with $O(\log n)$ insertion, such as a B-tree or
  `sortedcontainers.SortedList` (a list of sorted blocks), or sorted runs merged in the background as in an LSM
  tree, with every query bisecting every run.
- Distinct values in a range, such as the number of active users in `[start, end)`: offline, sort the queries by
  `end` and keep a Fenwick tree over positions with a 1 at the last occurrence of each value, $O(\log n)$ per record
  and per query; online, a persistent segment tree does the same.
- Numeric conditions such as `latency >= 500`: counting the records of a time range above a threshold is a
  two-dimensional dominance count, $O(\log^2 n)$ per query with a merge sort tree over the time-sorted records.

<details>
<summary>Checks (runnable)</summary>

```python
import random
from collections import Counter


def attempt(fn, *args):
    try:
        return ("ok", fn(*args))
    except ValueError:
        return ("err", ValueError)


# --- the examples of the statement, and edge cases ---
s = LogStore()
for time, fields in [(10, {"level": "info"}), (12, {"level": "error"}), (12, {}), (15, {"level": "error"})]:
    s.append(time, fields)
assert [s.count(10, 15), s.count(12, 13), s.count(16, 100), s.count(15, 10), s.count(0, 100)] == [3, 2, 0, 0, 4]
assert attempt(s.append, 14, {}) == ("err", ValueError) and s.count(0, 100) == 4
assert LogStore().count(0, 10) == 0

s = FieldLogStore()
for time, fields in [(10, {"level": "info", "svc": "api"}), (12, {"level": "error", "svc": "api"}),
                     (12, {"level": "error", "svc": "db"}), (15, {"level": "warn", "svc": "api", "user": "u7"}),
                     (20, {"svc": "db"}), (21, {"level": "error", "svc": "api"})]:
    s.append(time, fields)
assert s.count(10, 21) == 5 and s.count(0, 100, {"level": "error"}) == 3
assert s.count(0, 100, {"level": "error", "svc": "api"}) == 2 and s.count(0, 100, {"region": "eu"}) == 0
assert s.count(0, 100, {}) == 6 and s.count(12, 12, {"svc": "db"}) == 0
assert s.top("level", 2, 0, 100) == [("error", 3), ("info", 1)]
assert s.top("svc", 3, 12, 21) == [("api", 2), ("db", 2)]
assert s.top("user", 1, 16, 30) == [] and s.top("region", 3, 0, 100) == [] and s.top("svc", 2, 30, 20) == []
assert attempt(s.top, "svc", 0, 0, 100) == ("err", ValueError)
assert attempt(s.append, 20, {"svc": "api"}) == ("err", ValueError)
assert s.count(0, 100) == 6 and s.count(0, 100, {"svc": "api"}) == 4  # nothing was stored

s = LateLogStore(max_delay=5)
arrivals = [(100, "api"), (103, "db"), (98, "api"), (97, "db"), (110, "api"), (105, "db"), (104, "api")]
assert [s.append(time, {"svc": svc}) for time, svc in arrivals] == [True, True, True, False, True, True, False]
assert s.count(95, 105) == 3 and s.count(0, 200, {"svc": "db"}) == 2
assert s.top("svc", 1, 0, 200) == [("api", 3)] and s.top("svc", 5, 0, 200) == [("api", 3), ("db", 2)]
assert attempt(LateLogStore, -1) == ("err", ValueError)

# a value that occurs only outside a wide range must not show up with a count of 0
for store in (FieldLogStore(), LateLogStore(max_delay=3)):
    for time in range(200):
        store.append(time, {"level": "info" if time % 2 else "error"})
    store.append(500, {"level": "warn"})
    assert store.top("level", 5, 0, 200) == [("error", 100), ("info", 100)]
    assert store.top("level", 5, 0, 1000) == [("error", 100), ("info", 100), ("warn", 1)]


# --- a model written from the statement alone: a list of records, every query a full scan ---
class ScanModel:
    def __init__(self, max_delay=None):
        self.records, self.max_delay = [], max_delay  # max_delay None: records must come in time order

    def append(self, time, fields):
        newest = max((t for t, _ in self.records), default=None)
        if newest is not None and self.max_delay is None and time < newest:
            raise ValueError
        if newest is not None and self.max_delay is not None and time < newest - self.max_delay:
            return False
        self.records.append((time, dict(fields)))
        return True

    def count(self, start, end, where=None):
        return sum(start <= t < end and all(f.get(key) == value for key, value in (where or {}).items())
                   for t, f in self.records)

    def top(self, field, k, start, end):
        if k < 1:
            raise ValueError
        counts = Counter(f[field] for t, f in self.records if start <= t < end and field in f)
        return sorted(counts.items(), key=lambda item: (-item[1], item[0]))[:k]


# "fatal" and "zone" never occur in a record, so conditions and top also meet unknown values and fields
VALUES = {"level": ["info", "warn", "error", "fatal"], "svc": ["api", "db", "web", "auth"],
          "user": ["u%d" % i for i in range(8)], "zone": ["eu"]}


def random_fields(rng):
    fields = {"level": rng.choice(VALUES["level"][:3])} if rng.random() < 0.8 else {}
    for key, p in (("svc", 0.6), ("user", 0.5)):
        if rng.random() < p:
            fields[key] = rng.choice(VALUES[key])
    return fields


# --- all three parts against the model: in-order and late appends, narrow and wide ranges ---
rng = random.Random(3)
n_queries = 0
for trial in range(300):
    kind = trial % 3
    max_delay = rng.choice([0, 1, 3, 10]) if kind == 2 else None
    store = [LogStore, FieldLogStore, lambda: LateLogStore(max_delay)][kind]()
    model, newest = ScanModel(max_delay), 0
    for _ in range(rng.randint(1, 250)):
        if rng.random() < 0.6:
            time = newest + rng.randint(0, 4) if rng.random() < 0.7 else newest - rng.randint(1, 12)
            fields = random_fields(rng)
            got, expected = attempt(store.append, time, fields), attempt(model.append, time, fields)
            # Parts 1 and 2 return None where the model returns True: only the outcome has to agree
            assert (got == expected) if kind == 2 else (got[0] == expected[0]), (trial, time, got, expected)
            newest = max([newest] + [t for t, _ in model.records])
            continue
        start = rng.randint(-5, newest + 5)
        end = start + rng.choice([rng.randint(-3, 40), rng.randint(0, 600)])
        n_queries += 1
        if kind == 0:
            assert store.count(start, end) == model.count(start, end)
            continue
        where = {key: rng.choice(VALUES[key]) for key in rng.sample(sorted(VALUES), rng.randint(0, 3))}
        assert store.count(start, end, where) == model.count(start, end, where), (trial, start, end, where)
        field, k = rng.choice(sorted(VALUES)), rng.randint(0, 5)
        assert attempt(store.top, field, k, start, end) == attempt(model.top, field, k, start, end)
print("all checks passed;", n_queries, "queries compared with the scan model")
```

</details>

</details>
