# Time-Travel Key-Value Store

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding | ★☆☆☆☆ | Medium | SWE | binary-search, testing, concurrency | 4 parts |
<!-- meta:end -->

## Problem

A `TimeMap` records, for a set of string keys, the history of values a key has held over time. A
*timestamp* is a real number (an `int` or a `float`); a larger timestamp means a later point in time.
Implement the following four parts.

### Part 1 — Basic implementation

`TimeMap()` creates an empty store.

`set(key, value, timestamp)` records that, as of `timestamp`, `key` holds `value`. A key can have any
number of values recorded at different timestamps, and calls are not required to arrive in increasing
order of `timestamp` for a given key: a call with an earlier timestamp may happen after one with a later
timestamp has already been recorded.

`get(key, timestamp)` returns the value with the largest recorded timestamp that is less than or equal
to `timestamp`, among everything recorded so far for `key`. If `key` has never been passed to `set`, or
every timestamp recorded for `key` is greater than the one being queried, `get` returns `None`.

If two calls to `set` use the same `key` and exactly the same `timestamp`, the later of the two calls (in
the order `set` was invoked) is the one `get` uses for that timestamp, as if the earlier call had never
happened.

```py
from typing import Any


class TimeMap:
    def __init__(self) -> None: ...
    def set(self, key: str, value: Any, timestamp: float) -> None: ...
    def get(self, key: str, timestamp: float) -> Any | None: ...
```

Example:

```text
tm = TimeMap()
tm.set("probe-1", 68.0, 100.0)
tm.set("probe-1", 71.5, 140.0)
tm.get("probe-1", 130.0)          # -> 68.0   (the latest value recorded at or before 130.0)
tm.get("probe-1", 90.0)           # -> None   (nothing recorded yet at or before 90.0)
tm.get("probe-2", 140.0)          # -> None   (unknown key)
tm.set("probe-1", 65.0, 120.0)    # arrives after the 140.0 call, but timestamped earlier
tm.get("probe-1", 130.0)          # -> 65.0   (now the closest value at or before 130.0)
tm.set("probe-1", 70.0, 140.0)    # same timestamp as an earlier call
tm.get("probe-1", 140.0)          # -> 70.0   (the later call wins)
```

### Part 2 — Testability

Testing `TimeMap` should not depend on the real clock: a test that calls `time.time()` gets a different
timestamp on every run, and separating two calls with `time.sleep` makes the test slow.

`TimeMap`'s constructor accepts an optional *clock*: any object with a method `now() -> float`. `set` and
`get` both accept `timestamp` as optional; when it is left out (or passed as `None`), the call uses
`clock.now()` in its place. An explicit `timestamp` always overrides the clock, whether or not a clock was
injected. When no clock is given, `TimeMap` falls back to one that calls the real `time.time()`.

Tests use the following manual clock, which never touches the real time:

```python
class ManualClock:
    def __init__(self, start: float = 0.0) -> None:
        self._now = start

    def now(self) -> float:
        return self._now

    def advance(self, dt: float) -> None:
        self._now += dt   # dt may be negative: this simulates the clock moving backward
```

```py
class TimeMap:
    def __init__(self, clock: Any = None) -> None: ...
    def set(self, key: str, value: Any, timestamp: float | None = None) -> None: ...
    def get(self, key: str, timestamp: float | None = None) -> Any | None: ...
```

Example:

```text
clock = ManualClock(start=1000.0)
tm = TimeMap(clock=clock)
tm.set("probe-1", 68.0)            # timestamp defaults to clock.now() == 1000.0
clock.advance(40.0)
tm.set("probe-1", 71.5)            # timestamp defaults to clock.now() == 1040.0
tm.get("probe-1")                  # timestamp defaults to clock.now() == 1040.0 -> 71.5
tm.get("probe-1", 1000.0)          # an explicit timestamp overrides the clock -> 68.0
```

### Part 3 — Keeping timestamps strictly increasing

From this part on, the timestamp recorded for a given key must be strictly increasing. For a key `key`,
let `last(key)` be the largest timestamp recorded for it so far (undefined before its first `set`). When
`set(key, value, timestamp)` is called — whether `timestamp` was passed explicitly or came from
`clock.now()` — the timestamp that ends up recorded is:

- `timestamp` itself, if `last(key)` is undefined or `timestamp` is strictly greater than `last(key)`;
- `last(key) + 1` otherwise — this covers both the clock moving backward and an explicit `timestamp` that
  is not larger than the last one recorded for that key.

This constraint, and that adjustment, apply independently to each key; a key with few writes is not
compared against a key with many. This replaces the two Part 1 rules for a call whose timestamp is not
larger than the previous one recorded for that key: such a call is no longer inserted before an existing
entry, and no longer overwrites an entry at the same timestamp — it is always appended, at whichever
timestamp this rule computes. From this part on, `set` returns the timestamp it actually recorded, which
may differ from the `timestamp` argument.

```py
class TimeMap:
    def __init__(self, clock: Any = None) -> None: ...
    def set(self, key: str, value: Any, timestamp: float | None = None) -> float: ...
    def get(self, key: str, timestamp: float | None = None) -> Any | None: ...
```

Example:

```text
clock = ManualClock(start=100.0)
tm = TimeMap(clock=clock)
tm.set("probe-1", 68.0)            # -> 100.0   (clock.now())
tm.set("probe-1", 70.0, 100.0)     # explicit 100.0 is not greater than last (100.0) -> recorded at 101.0
tm.get("probe-1", 100.0)           # -> 68.0    (100.0 still holds the first value)
tm.get("probe-1", 101.0)           # -> 70.0
clock.advance(-50.0)               # the clock moves backward: now() == 50.0
tm.set("probe-1", 65.0)            # 50.0 is not greater than last (101.0) -> recorded at 102.0
tm.get("probe-1", 102.0)           # -> 65.0
```

### Part 4 — Concurrent access

Multiple threads may call `set` and `get` on the same store at the same time, for the same key or for
different keys, in any interleaving and under any scheduling. Implement `ThreadSafeTimeMap`, offering the
same `set`/`get` semantics as Part 3's `TimeMap` (including the strictly-increasing rule), plus the
following three guarantees, which must hold for any number of threads and any scheduling:

1. Every call to `set` or `get` behaves as if it took effect at a single instant, and a call that omits
   `timestamp` reads `clock.now()` at that instant: the store's internal state is never left inconsistent
   (for a given key, the recorded timestamps stay strictly increasing, and there are exactly as many
   recorded timestamps as recorded values), and no call raises an exception caused only by another
   thread's concurrent call.
2. Every value returned by `get(key, ...)` is either `None` or exactly the `value` argument of some `set`
   call on `key` — never a value paired with a timestamp that a different `set` call recorded.
3. Part 3's strictly-increasing rule still holds when several threads call `set` for the same key at the
   same time: whichever order their calls actually take effect in, the sequence of timestamps recorded for
   that key stays strictly increasing.

Implement and compare at least two locking strategies: one lock shared by the whole store, and one lock
per key, created the first time that key is touched. If you also consider a read/write lock that lets
concurrent `get` calls run together, say whether it would actually help here.

```py
class ThreadSafeTimeMap:
    def __init__(self, clock: Any = None) -> None: ...
    def set(self, key: str, value: Any, timestamp: float | None = None) -> float: ...
    def get(self, key: str, timestamp: float | None = None) -> Any | None: ...
```

Example:

```text
Thread A: set("probe-1", 71.5)     # no explicit timestamp; clock.now() == 1040.0 for both threads
Thread B: set("probe-1", 69.0)     # A and B run at the same time, in either order

# Whichever call actually takes effect first, "probe-1" ends up with two strictly increasing
# timestamps, e.g. 1040.0 and 1041.0 -- never two entries at 1040.0.
get("probe-1", 1041.0)  # -> 71.5 or 69.0, whichever of A/B took effect second, never anything else
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Two points worth confirming with the interviewer before coding: what `get` returns when nothing matches
(here `None` rather than an empty string, since a value need not be a string); and whether "strictly
increasing" holds per key or globally (here per key, since unrelated keys have no reason to block each
other's writes).

### Part 1

**Storage.** Each key maps to two parallel lists, `_timestamps[key]` and `_values[key]`, kept in increasing order
of timestamp: the value at index `i` of one list was recorded at the timestamp at index `i` of the other.

**`set`.** `bisect_left(timestamps, timestamp)` returns `pos`, the first index whose timestamp is at least
`timestamp`. If the timestamp at `pos` equals `timestamp`, the key already has an entry at exactly this time, and
its value is overwritten, since the later call wins. Otherwise `timestamp` is new, and inserting it at `pos` keeps
the list sorted, which is how a timestamp that arrives late still lands in the right place. It has to be
`bisect_left`: `bisect_right` stops after an equal timestamp, not on it, and the overwrite would become a second
entry.

**`get`.** `bisect_right(timestamps, timestamp)` returns `pos`, the number of entries recorded at or before
`timestamp`. They sit at indices `0` to `pos - 1`, so the answer is the value at `pos - 1`, or `None` if `pos`
is 0. It has to be `bisect_right`: `bisect_left` counts only the timestamps strictly before `timestamp`, and
would miss an entry recorded at exactly `timestamp`.

The example's calls on `"probe-1"`:

```text
call              bisection                  entries afterwards (timestamp -> value), or result
set(68.0, 100.0)  bisect_left = 0: insert    100.0 -> 68.0
set(71.5, 140.0)  bisect_left = 1: insert    100.0 -> 68.0, 140.0 -> 71.5
get(130.0)        bisect_right = 1           index 0: 68.0
get(90.0)         bisect_right = 0           None
set(65.0, 120.0)  bisect_left = 1: insert    100.0 -> 68.0, 120.0 -> 65.0, 140.0 -> 71.5
get(130.0)        bisect_right = 2           index 1: 65.0
set(70.0, 140.0)  bisect_left = 2: overwrite 100.0 -> 68.0, 120.0 -> 65.0, 140.0 -> 70.0
get(140.0)        bisect_right = 3           index 2: 70.0
```

In the last call `bisect_left` would return 2 and give the value at index 1, the 65.0 recorded at 120.0. A key
that was never set, such as `"probe-2"`, has no list, and `get` returns `None`.

```python
import bisect
from typing import Any


class TimeMap:
    def __init__(self) -> None:
        # we keep two parallel lists per key, sorted by timestamp
        self._timestamps: dict[str, list[float]] = {}
        self._values: dict[str, list[Any]] = {}

    def set(self, key: str, value: Any, timestamp: float) -> None:
        """Records value for key at timestamp in sorted order, overwriting any existing entry at the same timestamp."""
        timestamps = self._timestamps.setdefault(key, [])
        values = self._values.setdefault(key, [])
        pos = bisect.bisect_left(timestamps, timestamp)  # where timestamp belongs, also for a late arrival
        if pos < len(timestamps) and timestamps[pos] == timestamp:
            values[pos] = value  # warning: same timestamp as an existing entry, the later call wins
            return
        timestamps.insert(pos, timestamp)
        values.insert(pos, value)

    def get(self, key: str, timestamp: float) -> Any | None:
        """Returns key's value at the largest recorded timestamp <= timestamp, or None if none exists."""
        timestamps = self._timestamps.get(key)
        if not timestamps:
            return None
        # the answer is the last entry with a timestamp <= timestamp, one before the insertion point
        pos = bisect.bisect_right(timestamps, timestamp)  # warning: not bisect_left, an exact match still counts
        if pos == 0:
            return None  # every recorded timestamp is later
        return self._values[key][pos - 1]
```

`get` is $O(\log n)$ in the number of values recorded for `key`; `set` is $O(n)$ because `timestamps.insert`
and `values.insert` both shift the tail of the list.

```python
tm = TimeMap()
tm.set("probe-1", 68.0, 100.0)
tm.set("probe-1", 71.5, 140.0)
assert (tm.get("probe-1", 130.0), tm.get("probe-1", 90.0), tm.get("probe-2", 140.0)) == (68.0, None, None)
tm.set("probe-1", 65.0, 120.0)
assert tm.get("probe-1", 130.0) == 65.0
tm.set("probe-1", 70.0, 140.0)
assert tm.get("probe-1", 140.0) == 70.0
```

### Part 2

`set`/`get` reach for the clock exactly when `timestamp` is `None`; an explicit `timestamp` of `0` or
`0.0` is a real value, not "missing", which is why the check is `is None` and not a falsiness check. We
evolve `TimeMap` in place: add an optional `clock` (defaulting to `RealClock`) to `__init__`, and resolve
`timestamp is None` at the top of `set` and `get`, keeping Part 1's `bisect` logic intact.

```python
import time


class RealClock:
    def now(self) -> float:
        """Returns the current wall-clock time in seconds."""
        return time.time()


class TimeMap:
    def __init__(self, clock: Any = None) -> None:
        self._timestamps: dict[str, list[float]] = {}
        self._values: dict[str, list[Any]] = {}
        self._clock = clock if clock is not None else RealClock()

    def set(self, key: str, value: Any, timestamp: float | None = None) -> None:
        """Records value for key at timestamp (clock.now() if None) in sorted order,
        overwriting any existing entry at the same timestamp."""
        # warning: "is None", not a falsiness check, a timestamp of 0 is a real value
        if timestamp is None:
            timestamp = self._clock.now()
        timestamps = self._timestamps.setdefault(key, [])
        values = self._values.setdefault(key, [])
        pos = bisect.bisect_left(timestamps, timestamp)  # where timestamp belongs, also for a late arrival
        if pos < len(timestamps) and timestamps[pos] == timestamp:
            values[pos] = value  # warning: same timestamp as an existing entry, the later call wins
            return
        timestamps.insert(pos, timestamp)
        values.insert(pos, value)

    def get(self, key: str, timestamp: float | None = None) -> Any | None:
        """Returns key's value at the largest recorded timestamp <= timestamp (clock.now() if None), or None."""
        if timestamp is None:
            timestamp = self._clock.now()
        timestamps = self._timestamps.get(key)
        if not timestamps:
            return None
        pos = bisect.bisect_right(timestamps, timestamp)  # warning: not bisect_left, an exact match still counts
        if pos == 0:
            return None
        return self._values[key][pos - 1]
```

```python
clock = ManualClock(start=1000.0)
tm2 = TimeMap(clock=clock)
tm2.set("probe-1", 68.0)
clock.advance(40.0)
tm2.set("probe-1", 71.5)
assert tm2.get("probe-1") == 71.5
assert tm2.get("probe-1", 1000.0) == 68.0
```

### Part 3

**Append instead of insert.** After the nudge, the timestamp that `set` records is larger than `last(key)`: either
`timestamp` already was, or it becomes `last(key) + 1`. The new entry therefore always belongs at the end, and
`set` needs neither `bisect_left` nor `list.insert`: a plain `append` keeps both lists sorted and turns the
per-call cost from $O(n)$ into $O(1)$ amortized. `get` stays unchanged, because the lists remain sorted. We evolve
`TimeMap` in place: `self._last` holds `last(key)` for every key, and in `set` the `last + 1` nudge and `append`
replace `bisect_left` and `insert`.

**Rejecting instead.** Rejecting a non-increasing timestamp with an exception would keep every recorded timestamp a
genuine clock reading, but leave the retry-or-drop decision to the caller.

**The price of the `+ 1`.** The `last(key) + 1` rule never rejects a write, but the 1 is one unit of whatever the
clock counts, a whole second with `time.time()`. After the clock moves back, every write to the key is nudged to
one unit after the previous one, so a key written more than once per unit moves forward faster than the clock and
runs ever further ahead of it instead of being caught up. Say the last write was recorded at 1000.0, the clock
moves back to 990.0, and the key is written every 0.5 s: the writes are recorded at 1001.0, 1002.0, 1003.0, …
while the clock reads 990.0, 990.5, 991.0, …, so they are 11.0, 11.5, 12.0, … ahead, half a second more with
every write. A `get` that omits `timestamp` queries at `clock.now()`, so it misses those writes until the clock
catches up.

**A finer unit.** Counting in the clock's finest unit (integer nanoseconds from `time.time_ns()`) makes each nudge
negligible: as long as a key is written less than once per nanosecond, the nudged timestamps move forward more
slowly than the clock, so the clock does catch up.

```python
class TimeMap:
    def __init__(self, clock: Any = None) -> None:
        self._timestamps: dict[str, list[float]] = {}
        self._values: dict[str, list[Any]] = {}
        self._last: dict[str, float] = {}  # key -> last recorded timestamp
        self._clock = clock if clock is not None else RealClock()

    def set(self, key: str, value: Any, timestamp: float | None = None) -> float:
        """Appends value for key at timestamp (clock.now() if None), nudging to last + 1 if not
        strictly greater than key's previous timestamp, and returns the recorded timestamp."""
        # we nudge every timestamp past the last one, so the new entry is always the last: append, O(1)
        if timestamp is None:
            timestamp = self._clock.now()
        last = self._last.get(key)
        # warning: a backward clock and a stale explicit timestamp both land here
        if last is not None and timestamp <= last:
            timestamp = last + 1
        self._timestamps.setdefault(key, []).append(timestamp)  # warning: append, timestamp now exceeds all earlier
        self._values.setdefault(key, []).append(value)
        self._last[key] = timestamp
        return timestamp

    def get(self, key: str, timestamp: float | None = None) -> Any | None:
        """Returns key's value at the largest recorded timestamp <= timestamp (clock.now() if None), or None."""
        if timestamp is None:
            timestamp = self._clock.now()
        timestamps = self._timestamps.get(key)
        if not timestamps:
            return None
        pos = bisect.bisect_right(timestamps, timestamp)  # warning: not bisect_left, an exact match still counts
        if pos == 0:
            return None
        return self._values[key][pos - 1]
```

```python
clock = ManualClock(start=100.0)
tm = TimeMap(clock=clock)
assert tm.set("probe-1", 68.0) == 100.0
assert tm.set("probe-1", 70.0, 100.0) == 101.0
assert tm.get("probe-1", 100.0) == 68.0
assert tm.get("probe-1", 101.0) == 70.0
clock.advance(-50.0)
assert tm.set("probe-1", 65.0) == 102.0
assert tm.get("probe-1", 102.0) == 65.0
```

### Part 4

**What the lock must cover.** Making `set` thread-safe means locking the *whole* read-modify-write sequence of
Part 3 (read `last(key)`, decide whether to nudge, append, update `last(key)`), not just the individual dictionary
or list calls inside it. CPython's GIL never interrupts a single bytecode, but it can switch threads between any
two of them, and "read `last`, then write it back" leaves exactly such a gap. In the example, both threads read the
clock as 1040.0; if both also read `last("probe-1")` before either has recorded anything, neither is nudged, and
both record 1040.0.

**Wrapping Part 3.** Both locking strategies subclass Part 3's `TimeMap` and only wrap `super().set` and
`super().get` in a lock, so what is protected is the sequence already written in Part 3, and `clock.now()` is read
inside the lock too. Read before waiting for the lock, a call that read the clock first could reach the lock
second, and would then be nudged to `last(key) + 1` although the clock never moved back. `get` takes the lock as
well: `set` appends the timestamp before the value, so a `get` that ran between the two appends could find the new
timestamp and raise `IndexError` on the value that is not there yet.

**One global lock.** The simpler strategy, `GlobalLockTimeMap` (its code is in the checks), uses one
`threading.Lock` for the whole store, which makes an update to `"probe-1"` wait behind an unrelated update to
`"probe-2"`.

**One lock per key.** `PerKeyLockTimeMap` removes that wait with a lock per key in `_key_locks`. Creating a key's
lock is itself a read-modify-write ("is there one already? if not, make one"): two threads that both found no lock
for a new key would each create one, the second would replace the first in `_key_locks`, and the two would then
hold different locks for the same key. So `_lock_for` looks the lock up, and creates it if needed, under a small
lock of its own, `_registry_lock`, held only for that and never during the operation. The attributes inherited from
`TimeMap` stay shared without a lock of their own: a single `dict.get`/`setdefault` call cannot be interrupted
mid-call, only a sequence of several such calls can, and the per-key lock is exactly what protects that sequence.

```python
import threading


class PerKeyLockTimeMap(TimeMap):
    def __init__(self, clock: Any = None) -> None:
        super().__init__(clock)
        self._key_locks: dict[str, threading.Lock] = {}
        self._registry_lock = threading.Lock()

    def _lock_for(self, key: str) -> threading.Lock:
        """Returns key's dedicated lock, creating and storing it under _registry_lock on first access."""
        # "is there one already? if not, make one" is a read-modify-write too
        with self._registry_lock:  # warning: guards only the creation of a key's lock, not the operation under it
            lock = self._key_locks.get(key)
            if lock is None:
                lock = threading.Lock()
                self._key_locks[key] = lock
        return lock

    def set(self, key: str, value: Any, timestamp: float | None = None) -> float:
        # we lock the whole read-modify-write of Part 3: read last, nudge, append, update last
        with self._lock_for(key):  # warning: a missing timestamp is read from the clock in here, by Part 3's set
            return super().set(key, value, timestamp)

    def get(self, key: str, timestamp: float | None = None) -> Any | None:
        with self._lock_for(key):  # warning: get needs it too, set appends the timestamp before the value
            return super().get(key, timestamp)


ThreadSafeTimeMap = PerKeyLockTimeMap
```

| | different keys | same key, several `get` | building the lock |
| --- | --- | --- | --- |
| one global lock | block each other | block each other | nothing to build |
| one lock per key | run independently | block each other | needs its own lock |
| read/write lock per key | run independently | run together | stdlib has none to build on |

A read/write lock would let several `get` calls on one key hold the lock together, but each holds it only
for an $O(\log n)$ bisect, and under the GIL two threads never execute bytecode at the same instant anyway,
so a correct one (the standard library ships none) would only add code and overhead. It pays off when the
locked section does work that can overlap, such as I/O, or on an interpreter without a GIL.

```python
tm = ThreadSafeTimeMap(clock=ManualClock(start=1040.0))
threads = [threading.Thread(target=tm.set, args=("probe-1", v)) for v in (71.5, 69.0)]
for t in threads:
    t.start()
for t in threads:
    t.join()
assert {tm.get("probe-1", 1040.0), tm.get("probe-1", 1041.0)} == {71.5, 69.0}
```

### Follow-ups

- Answering `get(key, t1, t2)` for a whole range needs two bisects to locate both ends, not a fresh scan
  of the key's whole history.
- To survive a restart, append every write to a log, with the timestamp it was actually recorded at, before
  applying it in memory, and replay the log on startup.
- Across machines, no clock is exactly synchronized; a hybrid logical clock keeps the largest physical time
  seen so far plus a separate counter for ties, so it orders causally related events correctly and, unlike
  the `+1` nudge, never runs ahead of the fastest physical clock.

<details>
<summary>Checks (runnable)</summary>

`GlobalLockTimeMap`, the single-lock strategy of Part 4, in full: every call wrapped in one shared lock.

```python
import threading


class GlobalLockTimeMap(TimeMap):
    def __init__(self, clock: Any = None) -> None:
        super().__init__(clock)
        self._lock = threading.Lock()

    def set(self, key: str, value: Any, timestamp: float | None = None) -> float:
        with self._lock:
            return super().set(key, value, timestamp)

    def get(self, key: str, timestamp: float | None = None) -> Any | None:
        with self._lock:
            return super().get(key, timestamp)
```

An independent reading of the statement, built without calling anything from `TimeMap`: every `set` call
is kept, in call order, in one list per key; with `nudge` on, `set` applies Part 3's rule, taking
`last(key)` as the largest timestamp in that list, and `get` scans the list for the largest timestamp at
or below the query, the later call winning a tie. It is compared with Part 2's class and with the three
classes that follow Part 3's rule.

```python
import random
from collections import Counter


class NaiveTimeMap:
    def __init__(self, clock: Any, nudge: bool) -> None:
        self.entries: dict[str, list[tuple[float, Any]]] = {}   # every set call, in call order
        self.clock, self.nudge = clock, nudge

    def set(self, key: str, value: Any, timestamp: float | None = None) -> float:
        if timestamp is None:
            timestamp = self.clock.now()
        earlier = [t for t, _ in self.entries.get(key, [])]
        if self.nudge and earlier and timestamp <= max(earlier):
            timestamp = max(earlier) + 1
        self.entries.setdefault(key, []).append((timestamp, value))
        return timestamp

    def get(self, key: str, timestamp: float | None = None) -> Any | None:
        if timestamp is None:
            timestamp = self.clock.now()
        best = None
        for t, v in self.entries.get(key, []):
            if t <= timestamp and (best is None or t >= best[0]):   # >=: the later of two equal timestamps wins
                best = (t, v)
        return best[1] if best is not None else None


def cross_check(cls, nudge, seed, n_ops=200):
    rng = random.Random(seed)
    clock = ManualClock(start=10.0)
    real, naive = cls(clock=clock), NaiveTimeMap(clock, nudge)
    counts = Counter()
    for _ in range(n_ops):
        key = rng.choice(["probe-1", "probe-2", "probe-3", "never-set"])
        ts = rng.choice([None, None, 0, 1, 2, 2.5, 3, 5, 10])
        pick = rng.random()
        if pick < 0.15:
            clock.advance(rng.choice([-5, -2, -1, 0, 1, 2, 3, 7]))
        elif pick < 0.6 and key != "never-set":
            value, t = rng.randint(0, 999), clock.now() if ts is None else ts
            earlier = [e for e, _ in naive.entries.get(key, [])]
            counts["same timestamp"] += t in earlier                 # Part 2: overwrite; Part 3: nudge
            counts["earlier timestamp"] += bool(earlier) and t < max(earlier)
            got, want = real.set(key, value, ts), naive.set(key, value, ts)
            assert not nudge or got == want, (cls, seed, key, ts, got, want)
        else:
            got, want = real.get(key, ts), naive.get(key, ts)
            assert got == want, (cls, seed, key, ts, got, want)
            counts["unknown key" if key == "never-set" else "before first" if want is None else "found"] += 1
    return counts


classes = {"Part 2": (type(tm2), False),                  # Part 2's TimeMap, from the example above
           "Part 3": (TimeMap, True), "per-key lock": (ThreadSafeTimeMap, True), "global lock": (GlobalLockTimeMap, True)}
for name, (cls, nudge) in classes.items():
    totals = sum((cross_check(cls, nudge, seed) for seed in range(300)), Counter())
    assert len(totals) == 5 and min(totals.values()) > 100, (name, totals)   # every case fired repeatedly
    print(name, dict(totals))
```

A thread switch forced into every read-modify-write gap, instead of waiting for the scheduler to land in
one: `time.sleep(1e-4)` releases the GIL, so after `YieldingDict.get` or `setdefault` has read, another thread
runs before the caller uses what it read. Part 3's `TimeMap`, and a per-key-lock variant whose lock
registry is not guarded, break a guarantee in almost every trial (a repeated timestamp, or a `get` that
finds a timestamp whose value is not appended yet and raises `IndexError`); the two locked classes never do.

```python
import sys


class YieldingDict(dict):
    def get(self, key, default=None):
        found = super().get(key, default)
        time.sleep(1e-4)   # releases the GIL: another thread runs before the caller acts on `found`
        return found

    def setdefault(self, key, default=None):
        found = super().setdefault(key, default)
        time.sleep(1e-4)
        return found


class UnguardedPerKeyLock(PerKeyLockTimeMap):
    def _lock_for(self, key: str) -> threading.Lock:
        lock = self._key_locks.get(key)   # the same check-then-create, without the registry lock
        if lock is None:
            lock = threading.Lock()
            self._key_locks[key] = lock
        return lock


def forced_race(cls, n_threads=12):
    tmap = cls(clock=ManualClock(start=100.0))
    for name in ("_last", "_values", "_key_locks"):   # a thread switch inside every read-modify-write gap
        setattr(tmap, name, YieldingDict())
    barrier, errors = threading.Barrier(n_threads), []

    def worker(i):
        barrier.wait()
        try:
            if i % 2:
                tmap.set("probe-1", i)
            else:
                for _ in range(10):
                    tmap.get("probe-1", 1e9)   # may run between another thread's two appends
                    time.sleep(0)
        except Exception as e:
            errors.append(e)

    threads = [threading.Thread(target=worker, args=(i,)) for i in range(n_threads)]
    for t in threads:
        t.start()
    for t in threads:
        t.join()
    ts = tmap._timestamps["probe-1"]
    return bool(errors) or any(a >= b for a, b in zip(ts, ts[1:]))   # True: a guarantee is broken


broken = {cls.__name__: sum(forced_race(cls) for _ in range(20))
          for cls in (TimeMap, UnguardedPerKeyLock, ThreadSafeTimeMap, GlobalLockTimeMap)}
print("trials out of 20 that broke a guarantee:", broken)
# warning: one broken trial is enough; a machine busy enough to run the threads one at a time spoils some trials
assert broken["TimeMap"] >= 1 and broken["UnguardedPerKeyLock"] >= 1, broken
assert broken["PerKeyLockTimeMap"] == broken["GlobalLockTimeMap"] == 0, broken
```

A stress test with unforced scheduling: `sys.setswitchinterval(1e-6)` makes a waiting thread force a
switch after 1 µs instead of 5 ms, so the threads really interleave. `TickingClock` never repeats or goes
back, so a store that reads it at the instant each call takes effect never nudges; a recorded timestamp
that is not one of its readings means a call acted on a stale reading, such as one taken before waiting
for the lock. How often unforced scheduling hits a gap depends on how busy the machine is, so this test
only asserts that the two locked classes pass; the forced version above is what shows a missing lock is
caught.

```python
import itertools


class TickingClock:
    def __init__(self) -> None:
        self._ticks = itertools.count(1)   # next() on a counter is atomic, so no two readings are equal

    def now(self) -> float:
        return 1000.0 * next(self._ticks)   # every reading is larger than the one before


def stress(cls, n_threads=16, ops_per_thread=300, n_keys=5, timeout=15):
    """Runs threads against one store; returns a count of each guarantee seen violated (empty if none)."""
    tmap = cls(clock=TickingClock())
    keys = [f"probe-{i}" for i in range(n_keys)]
    recorded, got, errors = {}, [], []   # recorded: value -> (key, the timestamp set() returned)

    def worker(tid):
        rng = random.Random(tid)
        try:
            for i in range(ops_per_thread):
                key = rng.choice(keys)
                if rng.random() < 0.6:
                    recorded[(tid, i)] = (key, tmap.set(key, (tid, i)))
                else:
                    got.append((key, tmap.get(key)))
        except Exception as e:
            errors.append(repr(e))

    threads = [threading.Thread(target=worker, args=(t,)) for t in range(n_threads)]
    for t in threads:
        t.start()
    for t in threads:
        t.join(timeout=timeout)
        if t.is_alive():
            return Counter(["a worker did not finish -- possible deadlock"])
    problems = ["exception"] * len(errors)
    problems += ["get() returned a value never set on that key" for k, v in got
                 if v is not None and recorded.get(v, (None,))[0] != k]
    for key in keys:
        pairs = list(zip(tmap._timestamps.get(key, []), tmap._values.get(key, [])))
        ts = [t for t, _ in pairs]
        if pairs != sorted((t, v) for v, (k, t) in recorded.items() if k == key):
            problems.append("stored (timestamp, value) pairs differ from what set() returned")
        if any(a >= b for a, b in zip(ts, ts[1:])):
            problems.append("timestamps not strictly increasing")
        if any(t % 1000 for t in ts):
            problems.append("nudged to last + 1 although the clock only moves forward")
    return Counter(problems)


old_interval = sys.getswitchinterval()
sys.setswitchinterval(1e-6)   # at the default 5 ms, each worker mostly runs alone
try:
    for cls in (ThreadSafeTimeMap, GlobalLockTimeMap):
        problems = stress(cls)
        assert not problems, (cls.__name__, problems)
finally:
    sys.setswitchinterval(old_interval)
print("concurrency stress checks passed")
```

</details>

</details>
