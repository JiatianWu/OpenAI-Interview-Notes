# 按时间点查询的 KV 存储

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | binary-search, testing, concurrency | 4 个部分 |
<!-- meta:end -->

## 题目

`TimeMap` 为一组字符串 key 记录各自随时间变化的取值历史。*时间戳*（timestamp）是一个实数（`int` 或 `float`），数值越大表示时间越晚。请依次完成下面四个部分。

<details>
<summary>English Original</summary>

A `TimeMap` records, for a set of string keys, the history of values a key has held over time. A
*timestamp* is a real number (an `int` or a `float`); a larger timestamp means a later point in time.
Implement the following four parts.

</details>

### Part 1 —— 基本实现

- `TimeMap()` 创建一个空存储。
- `set(key, value, timestamp)` 记录在 `timestamp` 时刻 `key` 的值为 `value`。同一个 key 可以在不同时间戳记录任意多个值，且调用不必按 `timestamp` 递增顺序到达：在较晚的时间戳写入之后，依然可能收到时间戳更早的写入。
- `get(key, timestamp)` 查询 `key` 已记录的所有条目，返回时间戳小于等于 `timestamp` 的条目中时间戳最大者对应的值。若 `key` 从未被 `set` 过，或 `key` 的所有记录时间戳都大于查询时间戳，返回 `None`。
- 同时间戳覆盖：若两次 `set` 的 `key` 和 `timestamp` 完全相同，则按调用先后由后一次覆盖前一次，`get` 在该时间戳上只看到后一次调用写入的值。

```py
from typing import Any


class TimeMap:
    def __init__(self) -> None: ...
    def set(self, key: str, value: Any, timestamp: float) -> None: ...
    def get(self, key: str, timestamp: float) -> Any | None: ...
```

示例：

```text
tm = TimeMap()
tm.set("probe-1", 68.0, 100.0)
tm.set("probe-1", 71.5, 140.0)
tm.get("probe-1", 130.0)          # -> 68.0   （130.0 及之前记录的最新值）
tm.get("probe-1", 90.0)           # -> None   （90.0 及之前还没有任何记录）
tm.get("probe-2", 140.0)          # -> None   （从未 set 过的 key）
tm.set("probe-1", 65.0, 120.0)    # 在 140.0 那次调用之后才到达，但时间戳更早
tm.get("probe-1", 130.0)          # -> 65.0   （现在它是 130.0 及之前最近的值）
tm.set("probe-1", 70.0, 140.0)    # 和之前某次调用的时间戳相同
tm.get("probe-1", 140.0)          # -> 70.0   （后一次调用生效）
```

<details>
<summary>English Original</summary>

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

</details>

### Part 2 —— 可测试性

测试 `TimeMap` 不应依赖真实墙钟：直接调用 `time.time()` 会使测试每次运行结果不同，而用 `time.sleep` 拉开两次调用又会拖慢测试速度。

`TimeMap` 的构造函数接收一个可选的*时钟*（clock）对象（任何提供 `now() -> float` 方法的对象均可）。`set` 和 `get` 的 `timestamp` 参数均变为可选：省略或传入 `None` 时自动使用 `clock.now()`；显式传入 `timestamp` 时无论是否注入时钟，均优先使用显式值。未传入时钟时，`TimeMap` 回退到调用真实 `time.time()` 的默认时钟。

测试使用下面这个手动时钟，完全不读取真实系统时间：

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

示例：

```text
clock = ManualClock(start=1000.0)
tm = TimeMap(clock=clock)
tm.set("probe-1", 68.0)            # 时间戳默认取 clock.now() == 1000.0
clock.advance(40.0)
tm.set("probe-1", 71.5)            # 时间戳默认取 clock.now() == 1040.0
tm.get("probe-1")                  # 时间戳默认取 clock.now() == 1040.0 -> 71.5
tm.get("probe-1", 1000.0)          # 显式传入的时间戳优先于时钟 -> 68.0
```

<details>
<summary>English Original</summary>

Testing `TimeMap` should not depend on the real clock: a test that calls `time.time()` gets a different
timestamp on every run, and separating two calls with `time.sleep` makes the test slow.

`TimeMap`'s constructor accepts an optional *clock*: any object with a method `now() -> float`. `set` and
`get` both accept `timestamp` as optional; when it is left out (or passed as `None`), the call uses
`clock.now()` in its place. An explicit `timestamp` always overrides the clock, whether or not a clock was
injected. When no clock is given, `TimeMap` falls back to one that calls the real `time.time()`.

Tests use the following manual clock, which never touches the real time (see `ManualClock` above).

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

</details>

### Part 3 —— 保证时间戳严格递增

从本部分起，每个 key 记录下来的时间戳必须严格递增。记 `last(key)` 为 `key` 目前已记录的最大时间戳（首次 `set` 之前未定义）。调用 `set(key, value, timestamp)` 时（无论 `timestamp` 为显式传入还是来自 `clock.now()`），实际写入的时间戳按以下规则确定：

- 若 `last(key)` 未定义，或 `timestamp` 严格大于 `last(key)`，直接记录 `timestamp`；
- 否则记录 `last(key) + 1`（时钟回拨以及显式传入不大于 `last(key)` 的时间戳均落入此分支）。

该约束与调整规则对各个 key 彼此独立生效，写入较少的 key 不会受写入较多 key 的影响。对于时间戳不大于 `last(key)` 的调用，本规则取代 Part 1 中的两条旧规则——不再插入到已有条目之前，也不再覆盖同时间戳条目，而是一律按规则计算新时间戳并追加到末尾。同时，从本部分起 `set` 须返回实际记录的时间戳（可能与入参 `timestamp` 不同）。

```py
class TimeMap:
    def __init__(self, clock: Any = None) -> None: ...
    def set(self, key: str, value: Any, timestamp: float | None = None) -> float: ...
    def get(self, key: str, timestamp: float | None = None) -> Any | None: ...
```

示例：

```text
clock = ManualClock(start=100.0)
tm = TimeMap(clock=clock)
tm.set("probe-1", 68.0)            # -> 100.0   （clock.now()）
tm.set("probe-1", 70.0, 100.0)     # 显式传入的 100.0 不大于 last（100.0）-> 记为 101.0
tm.get("probe-1", 100.0)           # -> 68.0    （100.0 处仍是第一个值）
tm.get("probe-1", 101.0)           # -> 70.0
clock.advance(-50.0)               # 时钟回拨：now() == 50.0
tm.set("probe-1", 65.0)            # 50.0 不大于 last（101.0）-> 记为 102.0
tm.get("probe-1", 102.0)           # -> 65.0
```

<details>
<summary>English Original</summary>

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

</details>

### Part 4 —— 并发访问

多个线程可能同时在同一个存储上并发调用 `set` 和 `get`（针对相同或不同 key），调用以任意方式交错、线程按任意顺序调度。请实现 `ThreadSafeTimeMap`，提供与 Part 3 的 `TimeMap` 相同的 `set`/`get` 语义（包含严格递增规则），并额外在任意线程数与调度下满足以下三条保证：

1. **原子生效与状态一致性**：每次 `set` 或 `get` 都等价于在某一个瞬间原子生效，省略 `timestamp` 的调用就在该瞬间读取 `clock.now()`；内部状态绝不出现不一致（同一 key 的时间戳始终严格递增，且时间戳列表与值列表长度始终相等），也不会有调用因并发干扰抛出异常。
2. **键值对应准确**：`get(key, ...)` 的返回值要么是 `None`，要么是某次对 `key` 调用 `set` 时传入的 `value`，绝不把某次 `set` 的值与另一次 `set` 的时间戳错配。
3. **并发写严格递增**：多个线程并发对同一 key 调用 `set` 时，Part 3 的严格递增规则依然成立——无论实际生效顺序如何，该 key 记录的时间戳序列严格递增。

请至少实现并比较两种加锁策略：**全局单锁**（整个存储共用一把锁）与**按 key 加锁**（每个 key 各自一把锁，首次访问该 key 时创建）。如果你还考虑了**读写锁**（read/write lock，允许同一 key 的多个并发 `get` 同时进行），请分析它在这里是否真的有收益。

```py
class ThreadSafeTimeMap:
    def __init__(self, clock: Any = None) -> None: ...
    def set(self, key: str, value: Any, timestamp: float | None = None) -> float: ...
    def get(self, key: str, timestamp: float | None = None) -> Any | None: ...
```

示例：

```text
线程 A: set("probe-1", 71.5)       # 不显式传时间戳；对两个线程来说 clock.now() == 1040.0
线程 B: set("probe-1", 69.0)       # A 和 B 同时运行，先后不定

# 不论哪次调用先生效，"probe-1" 最终都有两个严格递增的时间戳，例如 1040.0 和 1041.0，
# 绝不会有两个条目都在 1040.0。
get("probe-1", 1041.0)  # -> 71.5 或 69.0，取决于 A、B 中哪一次后生效，不会是别的值
```

<details>
<summary>English Original</summary>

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

Example:

```text
Thread A: set("probe-1", 71.5)     # no explicit timestamp; clock.now() == 1040.0 for both threads
Thread B: set("probe-1", 69.0)     # A and B run at the same time, in either order

# Whichever call actually takes effect first, "probe-1" ends up with two strictly increasing
# timestamps, e.g. 1040.0 and 1041.0 -- never two entries at 1040.0.
get("probe-1", 1041.0)  # -> 71.5 or 69.0, whichever of A/B took effect second, never anything else
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认两点：第一，未命中时 `get` 返回什么（这里返回 `None` 而非空字符串，因为值可以是任意类型）；第二，“严格递增”是按每个 key 独立约束还是全局约束（这里按 key 独立约束，避免互不相关的 key 互相阻塞写入）。

<details>
<summary>English Original</summary>

Two points worth confirming with the interviewer before coding: what `get` returns when nothing matches
(here `None` rather than an empty string, since a value need not be a string); and whether "strictly
increasing" holds per key or globally (here per key, since unrelated keys have no reason to block each
other's writes).

</details>

### Part 1

**存储**：每个 key 对应两个并行列表 `_timestamps[key]` 和 `_values[key]`，按时间戳递增排列：一个列表下标 `i` 处的值，就是在另一个列表下标 `i` 处的时间戳记录的。

**`set`**：`bisect_left(timestamps, timestamp)` 返回 `pos`，即第一个时间戳不小于 `timestamp` 的下标。如果 `pos` 处的时间戳等于 `timestamp`，说明这个 key 在这一时刻已有条目，就覆盖它的值，因为后一次调用胜出。否则 `timestamp` 是新的，插入到 `pos` 处仍能保持列表有序，乱序晚到的时间戳也正是这样落到正确位置上的。这里必须用 `bisect_left`：`bisect_right` 会停在相等时间戳的后面而不是它上面，覆盖就会变成多出一个条目。

**`get`**：`bisect_right(timestamps, timestamp)` 返回 `pos`，即在 `timestamp` 或之前记录的条目个数。这些条目位于下标 `0` 到 `pos - 1`，所以答案是下标 `pos - 1` 处的值；`pos` 为 0 时返回 `None`。这里必须用 `bisect_right`：`bisect_left` 只数严格早于 `timestamp` 的时间戳，会漏掉恰好在 `timestamp` 记录的条目。

题目例子中对 `"probe-1"` 的调用：

```text
调用              二分查找                   之后的条目（时间戳 -> 值）或结果
set(68.0, 100.0)  bisect_left = 0：插入      100.0 -> 68.0
set(71.5, 140.0)  bisect_left = 1：插入      100.0 -> 68.0、140.0 -> 71.5
get(130.0)        bisect_right = 1           下标 0：68.0
get(90.0)         bisect_right = 0           None
set(65.0, 120.0)  bisect_left = 1：插入      100.0 -> 68.0、120.0 -> 65.0、140.0 -> 71.5
get(130.0)        bisect_right = 2           下标 1：65.0
set(70.0, 140.0)  bisect_left = 2：覆盖      100.0 -> 68.0、120.0 -> 65.0、140.0 -> 70.0
get(140.0)        bisect_right = 3           下标 2：70.0
```

最后一次调用若用 `bisect_left` 会得到 2，返回下标 1 处的值，即在 120.0 记录的 65.0。从未 `set` 过的 key（如 `"probe-2"`）没有列表，`get` 返回 `None`。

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

`key` 已记录 $n$ 个值时，`get` 是 $O(\log n)$；`set` 是 $O(n)$，因为 `timestamps.insert` 和 `values.insert` 都要挪动列表尾部的元素。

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

<details>
<summary>English Original</summary>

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

`get` is $O(\log n)$ in the number of values recorded for `key`; `set` is $O(n)$ because `timestamps.insert`
and `values.insert` both shift the tail of the list.

</details>

### Part 2

`set`/`get` 仅在 `timestamp is None` 时读取时钟——显式传入 `0` 或 `0.0` 属于有效时间戳而非“缺失”，因此必须用 `is None` 而非真值判断（falsiness check）。我们直接在 `TimeMap` 上就地演进：在 `__init__` 中增加可选参数 `clock`（默认回退到 `RealClock`），在 `set` 和 `get` 开头统一解析 `timestamp is None`，同时完整保留 Part 1 的 `bisect` 逻辑。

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

<details>
<summary>English Original</summary>

`set`/`get` reach for the clock exactly when `timestamp` is `None`; an explicit `timestamp` of `0` or
`0.0` is a real value, not "missing", which is why the check is `is None` and not a falsiness check. We
evolve `TimeMap` in place: add an optional `clock` (defaulting to `RealClock`) to `__init__`, and resolve
`timestamp is None` at the top of `set` and `get`, keeping Part 1's `bisect` logic intact.

</details>

### Part 3

**用追加代替插入**：经过递推之后，`set` 记录的时间戳一定大于 `last(key)`：要么 `timestamp` 本来就更大，要么它被换成 `last(key) + 1`。所以新条目总是属于末尾，`set` 不再需要 `bisect_left` 和 `list.insert`：直接 `append` 就能让两个列表保持有序，单次写入的开销从 $O(n)$ 降到均摊 $O(1)$。`get` 无需改动，因为两个列表仍然有序。我们在 `TimeMap` 上就地演进：`self._last` 记录每个 key 的 `last(key)`，`set` 里用 `last + 1` 递推和 `append` 取代 `bisect_left` 和 `insert`。

**改为拒绝**：若改为抛异常拒绝非递增的时间戳，每条记录都保持真实的时钟读数，但重试还是丢弃的决定就交给了调用方。

**`+ 1` 的代价**：`last(key) + 1` 规则从不拒绝写入，但这个 1 是时钟计数的一个单位，对 `time.time()` 而言是整整 1 秒。时钟回拨之后，这个 key 的每次写入都被推到上一次写入之后一个单位，所以一个每单位时间写入不止一次的 key 前进得比时钟还快，会越跑越超前，而不是被时钟追上。假设上一次写入记录在 1000.0，时钟回拨到 990.0，之后每 0.5 秒写入一次：这些写入记录在 1001.0、1002.0、1003.0……，而时钟读数是 990.0、990.5、991.0……，它们分别超前 11.0、11.5、12.0……，每写一次就多超前半秒。省略 `timestamp` 的 `get` 按 `clock.now()` 查询，所以在时钟追上之前都看不到这些写入。

**更细的单位**：改用时钟最细的单位计数（`time.time_ns()` 的整数纳秒），每次递推就微不足道了：只要一个 key 每纳秒写入不到一次，被递推的时间戳就前进得比时钟慢，时钟终究会追上。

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

<details>
<summary>English Original</summary>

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

</details>

### Part 4

**锁要覆盖什么**：要让 `set` 线程安全，必须锁住 Part 3 的*整个*“读-改-写”（read-modify-write）序列（读 `last(key)`、判断是否递推、追加条目、更新 `last(key)`），而不能只锁其中单个的字典或列表操作。CPython 的 GIL 不会在单条字节码中途切换线程，但可以在任意两条字节码之间切换，“先读 `last` 再写回”正好留下这样一个空隙。在题目的例子中，两个线程读到的时钟都是 1040.0；如果两者都在对方记录任何东西之前读了 `last("probe-1")`，就都不会被递推，两条记录都写成 1040.0。

**在 Part 3 外面加锁**：两种加锁策略都继承 Part 3 的 `TimeMap`，只在 `super().set` 和 `super().get` 外面加锁，所以受保护的正是 Part 3 已经写好的序列，`clock.now()` 也在锁内读取。如果在等锁之前读时钟，先读时钟的调用可能后拿到锁，明明时钟没有回拨，却被推到 `last(key) + 1`。`get` 也要加锁：`set` 先追加时间戳、再追加值，在两次追加之间运行的 `get` 可能找到新的时间戳，去读还不存在的值，抛出 `IndexError`。

**一把全局锁**：更简单的策略 `GlobalLockTimeMap`（代码在验证代码里）对整个存储共用一把 `threading.Lock`，代价是对 `"probe-1"` 的更新要排在无关的 `"probe-2"` 更新后面等待。

**每个 key 一把锁**：`PerKeyLockTimeMap` 在 `_key_locks` 里给每个 key 一把锁，消除了这种等待。但为 key 创建锁本身也是一次读-改-写（“已经有了吗？没有就新建一把”）：两个线程如果都没找到某个新 key 的锁，就会各建一把，后建的那把在 `_key_locks` 里替换掉先建的，两个线程于是对同一个 key 持有不同的锁。所以 `_lock_for` 在一把专门的小锁 `_registry_lock` 下查找锁、需要时创建，这把小锁只在此期间持有，绝不在执行操作期间持有。继承自 `TimeMap` 的属性仍由所有 key 共享，无需单独加锁：单次 `dict.get`/`setdefault` 调用不会在中途被打断，只有多个调用组成的序列才会，而按 key 加的锁恰好保护了这个序列。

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

| | 不同 key 之间 | 同一个 key 的多次 `get` | 构建锁 |
| --- | --- | --- | --- |
| 一把全局锁 | 相互阻塞 | 相互阻塞 | 无需构建 |
| 每个 key 一把锁 | 互不阻塞 | 相互阻塞 | 本身也需要一把锁 |
| 每个 key 一把读写锁 | 互不阻塞 | 可以同时进行 | 标准库没有现成的 |

读写锁能让同一个 key 上的多个 `get` 同时持有锁，但每个 `get` 持锁期间只做一次 $O(\log n)$ 的二分查找，而且在 GIL 下，两个线程本来就不会在同一时刻执行字节码。所以即使正确实现一个读写锁（标准库没有提供），也只会多出代码和开销。只有锁内的工作可以重叠（比如 I/O），或者解释器没有 GIL 时，读写锁才划算。

```python
tm = ThreadSafeTimeMap(clock=ManualClock(start=1040.0))
threads = [threading.Thread(target=tm.set, args=("probe-1", v)) for v in (71.5, 69.0)]
for t in threads:
    t.start()
for t in threads:
    t.join()
assert {tm.get("probe-1", 1040.0), tm.get("probe-1", 1041.0)} == {71.5, 69.0}
```

<details>
<summary>English Original</summary>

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

| | different keys | same key, several `get` | building the lock |
| --- | --- | --- | --- |
| one global lock | block each other | block each other | nothing to build |
| one lock per key | run independently | block each other | needs its own lock |
| read/write lock per key | run independently | run together | stdlib has none to build on |

A read/write lock would let several `get` calls on one key hold the lock together, but each holds it only
for an $O(\log n)$ bisect, and under the GIL two threads never execute bytecode at the same instant anyway,
so a correct one (the standard library ships none) would only add code and overhead. It pays off when the
locked section does work that can overlap, such as I/O, or on an interpreter without a GIL.

</details>

### 追问

- **范围查询**：回答 `get(key, t1, t2)` 只需两次二分查找分别定位左右边界，无需从头扫描该 key 的全部历史。
- **持久化与重启恢复**：每次写入先连同实际记录的时间戳一起追加到预写日志（append-only log），再更新内存状态；进程启动时重放日志即可恢复。
- **跨机器时钟与混合逻辑时钟（HLC）**：分布式场景下各节点物理时钟无法完全同步。混合逻辑时钟（hybrid logical clock）维护迄今见过的最大物理时间与一个处理同时间戳的逻辑计数器，既能正确刻画因果偏序，又不会像 `+1` 递推那样不断跑赢最快的物理时钟。

<details>
<summary>English Original</summary>

- Answering `get(key, t1, t2)` for a whole range needs two bisects to locate both ends, not a fresh scan
  of the key's whole history.
- To survive a restart, append every write to a log, with the timestamp it was actually recorded at, before
  applying it in memory, and replay the log on startup.
- Across machines, no clock is exactly synchronized; a hybrid logical clock keeps the largest physical time
  seen so far plus a separate counter for ties, so it orders causally related events correctly and, unlike
  the `+1` nudge, never runs ahead of the fastest physical clock.

</details>

<details>
<summary>验证代码（可运行）</summary>

Part 4 单锁策略 `GlobalLockTimeMap` 的完整代码：每次调用都包在同一把共享锁里。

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

再写一个只按题面实现的独立版本，不调用 `TimeMap` 的任何代码。每个 key 用一个列表，按调用顺序保存每一次 `set` 调用；打开 `nudge` 时，`set` 套用 Part 3 的规则，`last(key)` 取这个列表里最大的时间戳；`get` 扫描列表，找出不超过查询时间戳的最大时间戳，时间戳相同时取后一次调用。用它和 Part 2 的类，以及遵循 Part 3 规则的三个类逐一对拍。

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

下面将线程切换强行注入每个“读-改-写”竞态窗口，而非等待调度器碰巧切入。`time.sleep(1e-4)` 会释放 GIL，使 `YieldingDict.get` 或 `setdefault` 读完之后、调用方使用结果之前，必然先由其他线程执行。Part 3 的 `TimeMap` 以及未保护锁注册表的“按 key 加锁”变体几乎在每轮试验中都会违背保证（出现重复时间戳，或 `get` 读到尚未追加值的下标而抛出 `IndexError`）；两个正确加锁的类则从未出错。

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

再进行一轮不强行注入切换的压力测试。`sys.setswitchinterval(1e-6)` 将线程切换间隔从默认 5 毫秒缩至 1 微秒，使线程充分交错。`TickingClock` 的读数从不重复也不回退，因此若存储在生效瞬间读时钟便永远不会触发 `+1` 递推；记录下非时钟读数的时间戳即意味着使用了过时读数（例如在抢锁之前读取）。由于自然调度命中竞态窗口的频率取决于机器负载，本测试只断言两个加锁类通过；而缺失锁的检出由上面的强行切换测试保证。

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
