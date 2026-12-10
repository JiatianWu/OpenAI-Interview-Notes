# 按时间点查询的 KV 存储

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | binary-search, testing, concurrency | 4 个部分 |
<!-- meta:end -->

## 题目

`TimeMap` 为一组字符串 key 分别记录取值历史：每个 key 随着时间先后取过哪些值。*时间戳*（timestamp）是一个实数（`int` 或 `float`），时间戳越大，表示时间越晚。依次完成下面四个部分。

### Part 1 —— 基本实现

`TimeMap()` 创建一个空存储。

`set(key, value, timestamp)` 记录：在 `timestamp` 这一刻，`key` 的值是 `value`。同一个 key 可以在不同的时间戳上记录任意多个值。对同一个 key，调用不一定按 `timestamp` 递增的顺序到来：较晚的时间戳已经记录之后，还可能来一次时间戳更早的调用。

`get(key, timestamp)` 查看 `key` 目前记录过的所有值，在时间戳小于等于 `timestamp` 的值里，返回时间戳最大的那个。如果从没有用 `key` 调用过 `set`，或者 `key` 记录的每个时间戳都大于要查询的时间戳，`get` 返回 `None`。

如果两次 `set` 的 `key` 相同，`timestamp` 也完全相同，`get` 在这个时间戳上采用后调用的那一次（按调用 `set` 的先后顺序），就像前一次调用从没发生过一样。

```py
from typing import Any


class TimeMap:
    def __init__(self) -> None: ...
    def set(self, key: str, value: Any, timestamp: float) -> None: ...
    def get(self, key: str, timestamp: float) -> Any | None: ...
```

例子：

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

### Part 2 —— 可测试性

测试 `TimeMap` 不应该依赖真实时钟。调用 `time.time()` 的测试每次运行拿到的时间戳都不一样；用 `time.sleep` 把两次调用隔开，又会让测试变慢。

`TimeMap` 的构造函数接受一个可选的*时钟*（clock），任何带 `now() -> float` 方法的对象都可以作为时钟。`set` 和 `get` 的 `timestamp` 参数都是可选的：省略它（或传 `None`）时，这次调用用 `clock.now()` 作为时间戳。显式传入的 `timestamp` 总是优先于时钟，不管有没有注入时钟。没有传入时钟时，`TimeMap` 使用一个默认时钟，它调用真实的 `time.time()`。

测试使用下面这个手动时钟，它从不读取真实时间：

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

例子：

```text
clock = ManualClock(start=1000.0)
tm = TimeMap(clock=clock)
tm.set("probe-1", 68.0)            # 时间戳默认取 clock.now() == 1000.0
clock.advance(40.0)
tm.set("probe-1", 71.5)            # 时间戳默认取 clock.now() == 1040.0
tm.get("probe-1")                  # 时间戳默认取 clock.now() == 1040.0 -> 71.5
tm.get("probe-1", 1000.0)          # 显式传入的时间戳优先于时钟 -> 68.0
```

### Part 3 —— 保证时间戳严格递增

从这一部分起，同一个 key 记录下来的时间戳必须严格递增。对 key `key`，记 `last(key)` 为它目前记录过的最大时间戳；第一次用这个 key 调用 `set` 之前，`last(key)` 没有定义。调用 `set(key, value, timestamp)` 时，不论 `timestamp` 是显式传入的还是取自 `clock.now()`，最终记录的时间戳都这样确定：

- 如果 `last(key)` 没有定义，或者 `timestamp` 严格大于 `last(key)`，记录 `timestamp` 本身；
- 否则记录 `last(key) + 1`。时钟回拨，以及显式传入的 `timestamp` 不大于这个 key 上次记录的时间戳，都属于这种情况。

这条约束和这条调整规则对每个 key 分别生效，写入少的 key 不会拿去和写入多的 key 比较。如果一次调用的时间戳不大于这个 key 上次记录的时间戳，这条规则取代 Part 1 的两条规则：这样的调用不再插到已有条目的前面，也不再覆盖同一时间戳上的条目，而是一律追加在末尾，时间戳按上面的规则计算。从这一部分起，`set` 返回它实际记录的时间戳，这个值可能和参数 `timestamp` 不同。

```py
class TimeMap:
    def __init__(self, clock: Any = None) -> None: ...
    def set(self, key: str, value: Any, timestamp: float | None = None) -> float: ...
    def get(self, key: str, timestamp: float | None = None) -> Any | None: ...
```

例子：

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

### Part 4 —— 并发访问

多个线程可能同时在同一个存储上调用 `set` 和 `get`，操作的可能是同一个 key，也可能是不同的 key；调用怎样交错、线程怎样调度都不受限制。实现 `ThreadSafeTimeMap`：它的 `set`/`get` 语义与 Part 3 的 `TimeMap` 相同（包括严格递增规则），另外还要满足下面三条保证。不论有多少线程、怎样调度，这三条都必须成立：

1. 每次 `set` 或 `get` 调用的效果都像是在某一个瞬间完成的，省略 `timestamp` 的调用就在这个瞬间读取 `clock.now()`。存储的内部状态始终一致：同一个 key 记录的时间戳始终严格递增，记录的时间戳个数始终等于值的个数。也不会有调用只因为另一个线程的并发调用就抛出异常。
2. `get(key, ...)` 返回的值要么是 `None`，要么正是某次用 `key` 调用 `set` 时传入的 `value` 参数，绝不会把一次 `set` 的值和另一次 `set` 记录的时间戳配成一对。
3. 多个线程同时对同一个 key 调用 `set` 时，Part 3 的严格递增规则仍然成立：不论这些调用实际按什么顺序生效，这个 key 记录下来的时间戳序列都严格递增。

至少实现并比较两种加锁策略：整个存储共用一把锁；每个 key 各用一把锁，在第一次访问这个 key 时创建。如果你还考虑了读写锁（它让并发的 `get` 调用可以同时进行），请说明它在这里是否真的有帮助。

```py
class ThreadSafeTimeMap:
    def __init__(self, clock: Any = None) -> None: ...
    def set(self, key: str, value: Any, timestamp: float | None = None) -> float: ...
    def get(self, key: str, timestamp: float | None = None) -> Any | None: ...
```

例子：

```text
线程 A: set("probe-1", 71.5)       # 不显式传时间戳；对两个线程来说 clock.now() == 1040.0
线程 B: set("probe-1", 69.0)       # A 和 B 同时运行，先后不定

# 不论哪次调用先生效，"probe-1" 最终都有两个严格递增的时间戳，例如 1040.0 和 1041.0，
# 绝不会有两个条目都在 1040.0。
get("probe-1", 1041.0)  # -> 71.5 或 69.0，取决于 A、B 中哪一次后生效，不会是别的值
```

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点。第一，没有匹配时 `get` 返回什么：这里返回 `None` 而不是空字符串，因为值不一定是字符串。第二，“严格递增”是对每个 key 分别要求，还是全局要求：这里按 key 分别要求，因为互不相关的 key 没有理由互相阻塞写入。

### Part 1

每个 key 对应两个平行列表 `_timestamps` 和 `_values`，都按时间戳递增排列。`set` 用 `bisect_left` 找到 `timestamp` 应在的位置：如果那里已经有条目，就覆盖它（后一次调用生效）；否则在这个位置插入新条目，迟到的时间戳也因此能落在正确的位置。`get` 用 `bisect_right` 而不是 `bisect_left`：如果某个条目的时间戳正好等于 `timestamp`，`get` 也必须把它算进去。所以答案在下标 `pos - 1`：`bisect_right` 会把等于 `timestamp` 的值插在 `pos`，答案就在它的前一格。

```python
import bisect
from typing import Any


class TimeMap:
    def __init__(self) -> None:
        # we keep two parallel lists per key, sorted by timestamp
        self._timestamps: dict[str, list[float]] = {}
        self._values: dict[str, list[Any]] = {}

    def set(self, key: str, value: Any, timestamp: float) -> None:
        timestamps = self._timestamps.setdefault(key, [])
        values = self._values.setdefault(key, [])
        pos = bisect.bisect_left(timestamps, timestamp)  # where timestamp belongs, also for a late arrival
        if pos < len(timestamps) and timestamps[pos] == timestamp:
            values[pos] = value  # warning: same timestamp as an existing entry, the later call wins
            return
        timestamps.insert(pos, timestamp)
        values.insert(pos, value)

    def get(self, key: str, timestamp: float) -> Any | None:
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

### Part 2

`set`/`get` 只在 `timestamp` 是 `None` 时才读时钟。显式传入的 `0` 或 `0.0` 是真实的值，不是“没传”，所以判断要写成 `is None`，而不是按真假值判断。从这里开始，每个 Part 都用同一个名字 `TimeMap` *继承*上一个 Part 的类，只覆盖有变化的部分，其余交给 `super()`。这样 Part 1 的 `bisect` 逻辑只写一遍，后面直接复用，不再重复。

```python
import time


class RealClock:
    def now(self) -> float:
        return time.time()


class TimeMap(TimeMap):
    def __init__(self, clock: Any = None) -> None:
        super().__init__()
        self._clock = clock if clock is not None else RealClock()

    def set(self, key: str, value: Any, timestamp: float | None = None) -> None:
        # warning: "is None", not a falsiness check, a timestamp of 0 is a real value
        super().set(key, value, self._clock.now() if timestamp is None else timestamp)

    def get(self, key: str, timestamp: float | None = None) -> Any | None:
        return super().get(key, self._clock.now() if timestamp is None else timestamp)
```

```python
clock = ManualClock(start=1000.0)
tm = TimeMap(clock=clock)
tm.set("probe-1", 68.0)
clock.advance(40.0)
tm.set("probe-1", 71.5)
assert tm.get("probe-1") == 71.5
assert tm.get("probe-1", 1000.0) == 68.0
```

### Part 3

一旦保证每个 key 记录的时间戳都比前一个大，`set` 就不再需要 `bisect_left` 加 `list.insert`：新条目总是最后一个，直接 `append` 就够了，每次调用的开销从 $O(n)$ 降到均摊 $O(1)$。`get` 不用改，继承来的版本照样能用，因为两个列表仍然有序。

如果不做调整，而是抛出异常拒绝不递增的时间戳，那么记录下来的每个时间戳都是真实的时钟读数，但要由调用方决定重试还是放弃这次写入。`last(key) + 1` 规则从不拒绝写入，但这个 1 是时钟计数的一个单位，对 `time.time()` 来说就是整整一秒。时钟回拨之后，如果一个 key 每个单位时间写入不止一次，每次写入都会被往后推，时间戳离时钟越来越远，时钟一直追不上。而省略 `timestamp` 的 `get` 按 `clock.now()` 查询，在时钟追上之前看不到这些写入。如果用时钟的最小单位计数（`time.time_ns()` 返回的整数纳秒），每次往后推的量都小到可以忽略，时钟就能追上。

```python
class TimeMap(TimeMap):
    def __init__(self, clock: Any = None) -> None:
        super().__init__(clock)
        self._last: dict[str, float] = {}  # key -> last recorded timestamp

    def set(self, key: str, value: Any, timestamp: float | None = None) -> float:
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

要让 `set` 线程安全，就要锁住*整个*“读-改-写”序列（读 `last(key)`、判断要不要往后推、追加、更新 `last(key)`），而不只是锁住其中单个的字典或列表调用。CPython 的 GIL 不会在一条字节码执行到一半时切换线程，但可以在任意两条字节码之间切换。“先读 `last`，再写回去”正好留下了这样一道缝：两个线程都读到 `last(key)` 是 100.0，时钟读数也都是 100.0，于是都记下 101.0。

两种加锁策略都再继承一次 Part 3 的 `TimeMap`，只在 `super().set` 和 `super().get` 外面套一层锁。这样受保护的正是 Part 3 已经写好的那段操作，`clock.now()` 也在锁内读取。如果在等锁之前就读时钟，先读时钟的调用可能后拿到锁，结果被推到 `last(key) + 1`，而时钟其实从没回拨。较简单的策略是 `GlobalLockTimeMap`，整个存储只用一把 `threading.Lock`，所以 `"probe-1"` 的更新要排在无关的 `"probe-2"` 更新后面等待。

每个 key 一把锁就没有这个问题。但创建某个 key 的锁本身也是一次“读-改-写”（已经有锁了吗？没有就新建一把），所以它也需要一把自己的小锁，只在创建或查找 key 的锁时持有。继承自 `TimeMap` 的属性仍由所有 key 共用，不需要单独加锁：单次 `dict.get` 或 `setdefault` 调用不会在中途被打断，会被打断的只是连续几次这样的调用，而每个 key 自己的锁保护的正是这一串调用。

```python
import threading


class PerKeyLockTimeMap(TimeMap):
    def __init__(self, clock: Any = None) -> None:
        super().__init__(clock)
        self._key_locks: dict[str, threading.Lock] = {}
        self._registry_lock = threading.Lock()

    def _lock_for(self, key: str) -> threading.Lock:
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

### 追问

- 区间查询 `get(key, t1, t2)` 只需两次二分查找定位区间的两端，不需要把这个 key 的全部历史重新扫一遍。
- 要在重启后恢复数据：每次写入先追加到日志里（带上它实际记录的时间戳），再应用到内存；启动时重放日志。
- 跨机器时，没有哪个时钟是精确同步的。混合逻辑时钟（hybrid logical clock）记下目前见过的最大物理时间，另用一个计数器区分时间相同的事件。所以它能给有因果关系的事件排出正确的先后，而且不像 `+1` 那样往后推，它永远不会跑到最快的物理时钟前面。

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


classes = {"Part 2": (TimeMap.__bases__[0], False),       # the class Part 3's TimeMap subclasses
           "Part 3": (TimeMap, True), "per-key lock": (ThreadSafeTimeMap, True), "global lock": (GlobalLockTimeMap, True)}
for name, (cls, nudge) in classes.items():
    totals = sum((cross_check(cls, nudge, seed) for seed in range(300)), Counter())
    assert len(totals) == 5 and min(totals.values()) > 100, (name, totals)   # every case fired repeatedly
    print(name, dict(totals))
```

下面把线程切换强行塞进每一道“读-改-写”的缝里，而不是等调度器碰巧切到缝里。`time.sleep(0)` 会释放 GIL，所以 `YieldingDict.get` 或 `setdefault` 读完之后、调用方用上读到的结果之前，总会先有别的线程运行。Part 3 的 `TimeMap`，以及一个不保护锁登记表的“每个 key 一把锁”变体，几乎每一轮试验都会破坏某条保证：要么出现重复的时间戳，要么 `get` 找到的时间戳对应的值还没追加进去，于是抛出 `IndexError`。两个加锁的类从不出错。

```python
import sys


class YieldingDict(dict):
    def get(self, key, default=None):
        found = super().get(key, default)
        time.sleep(0)   # releases the GIL: another thread runs before the caller acts on `found`
        return found

    def setdefault(self, key, default=None):
        found = super().setdefault(key, default)
        time.sleep(0)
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
assert broken["TimeMap"] >= 15 and broken["UnguardedPerKeyLock"] >= 15, broken
assert broken["PerKeyLockTimeMap"] == broken["GlobalLockTimeMap"] == 0, broken
```

再做一个不强行插入切换的压力测试。`sys.setswitchinterval(1e-6)` 让等待中的线程在 1 微秒后（而不是 5 毫秒后）就强制切换，线程才会真正交错执行。`TickingClock` 的读数从不重复，也从不回退。所以，如果存储在每次调用生效的那一刻读它，就永远不会往后推时间戳；记录下来的时间戳如果不是它的某个读数，就说明某次调用用了过时的读数，比如在等锁之前读到的。不强行插入切换时，调度多久切进一次缝里取决于机器有多忙，所以这个测试只断言两个加锁的类能通过；能证明缺锁会被发现的，是上面强行切换的那个版本。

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
