# 全局与单用户限流器

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★☆☆☆ | 中等 | SWE | sliding-window, rate-limiting, concurrency, queue | 3 个部分 | 现场面 |
<!-- meta:end -->

## 题目

*限流器*（rate limiter）逐个查看到来的请求，*放行*（admit）或者*拒绝*（reject）它。它的判断依据是一个长度为 `window` 秒、包含较早端点的*滑动窗口*（sliding window）：时刻 `t` 有请求到来时，之前在时刻 `s` 的一次放行只要满足 `t - s <= window`，就*计入*（counts）窗口。所以一次放行在 `window` 秒之后仍然计入，再晚一点就不计入了。被拒绝的请求不会保存，也永远不计入。

在 Part 1 和 Part 2 中，调用方用 `timestamp` 传入每个请求的时间，单位是秒（`int` 或 `float`）。相继的时间戳构成一个不减的序列，时间戳相同的请求按调用顺序处理。如果时间戳是负数，或者小于上一次调用的时间戳，这次调用就抛出 `ValueError`，并且不改变任何东西。从 Part 3 起，限流器自己读取时间。

<details>
<summary>English Original</summary>

A *rate limiter* looks at each incoming request and either *admits* or *rejects* it. Its decisions rest on a
*sliding window* of `window` seconds that is closed at its older end: when a request comes in at time `t`, an
earlier admission at time `s` *counts* if `t - s <= window`, so an admission still counts `window` seconds after
it happened and not a moment longer. Rejected requests are not stored and never count.

In Parts 1 and 2 the caller passes the time of each request as `timestamp`, in seconds (`int` or `float`).
Successive timestamps form a non-decreasing sequence, and requests that share a timestamp are processed in call
order. A negative timestamp, or one below the timestamp of the previous call, makes the call raise `ValueError`
without changing anything. From Part 3 on, the limiter reads the time itself.

</details>

### Part 1 —— 一个全局限额

- `GlobalLimiter(global_limit, window)`：除非 `global_limit >= 1` 并且 `window > 0`，否则抛出 `ValueError`。
- `allow(timestamp)`：只有在 `timestamp` 时计入窗口的放行请求少于 `global_limit` 个，才放行这个请求并返回 `True`；否则返回 `False`，不做任何记录。

```py
class GlobalLimiter:
    def __init__(self, global_limit: int, window: float) -> None:
        """Raises ValueError unless global_limit >= 1 and window > 0."""

    def allow(self, timestamp: float) -> bool:
        """Admits the request and returns True if fewer than global_limit admitted requests count at
        timestamp; otherwise returns False and records nothing."""
```

示例，注释里列出每次调用之后计入窗口的请求的时间：

```text
lim = GlobalLimiter(global_limit=3, window=60)
lim.allow(0)        # True    计入：0
lim.allow(0)        # True    0 0       时间戳相同，按调用顺序处理
lim.allow(25)       # True    0 0 25
lim.allow(60)       # False   60 - 0 = 60：两个时刻 0 的请求仍然计入
lim.allow(61)       # True    时刻 0 的请求不再计入：25 61
lim.allow(61)       # True    25 61 61
lim.allow(85)       # False   85 - 25 = 60：时刻 25 的请求仍然计入
lim.allow(86)       # True    61 61 86
lim.allow(70)       # ValueError：早于上一次调用
```

<details>
<summary>English Original</summary>

`GlobalLimiter(global_limit, window)` admits a request at time `t` only if fewer than `global_limit` admitted
requests count at `t`. The constructor raises `ValueError` unless `global_limit >= 1` and `window > 0`.

Example, with the times of the requests that count after each call:

```text
lim = GlobalLimiter(global_limit=3, window=60)
lim.allow(0)        # True    counting: 0
lim.allow(0)        # True    0 0       equal timestamps are handled in call order
lim.allow(25)       # True    0 0 25
lim.allow(60)       # False   60 - 0 = 60: both requests at 0 still count
lim.allow(61)       # True    the requests at 0 no longer count: 25 61
lim.allow(61)       # True    25 61 61
lim.allow(85)       # False   85 - 25 = 60: the request at 25 still counts
lim.allow(86)       # True    61 61 86
lim.allow(70)       # ValueError: earlier than the previous call
```

</details>

### Part 2 —— 每个用户的限额

现在每个请求都来自某个用户。两个限额共用同一个窗口，被任何一个限额拒绝的请求，两个限额都不计入。

- `GlobalUserLimiter(global_limit, user_limit, window)`：除非 `global_limit >= 1`、`user_limit >= 1` 并且 `window > 0`，否则抛出 `ValueError`。
- `allow(user_id, timestamp)`：下面两个条件同时成立时，才放行并返回 `True`：在 `timestamp` 时计入窗口的放行请求少于 `global_limit` 个，并且其中来自 `user_id` 的少于 `user_limit` 个。否则返回 `False`，不做任何记录。

限流器可能遇到任意多个不同的用户，所以它的内存不能随用户数增长：在时刻 `t` 的调用结束后，它不再保留任何在 `t` 时已不计入窗口的请求，也不保留任何没有计入窗口的请求的用户。这样它的内存和 `global_limit` 成正比，每次调用的均摊时间是常数。

```py
class GlobalUserLimiter:
    def __init__(self, global_limit: int, user_limit: int, window: float) -> None:
        """Raises ValueError unless global_limit >= 1, user_limit >= 1 and window > 0."""

    def allow(self, user_id: str, timestamp: float) -> bool:
        """Admits the request and returns True if fewer than global_limit admitted requests count at
        timestamp and fewer than user_limit of them are from user_id; otherwise returns False and
        records nothing."""
```

示例，注释里列出每次调用之后计入窗口的请求（`u1@0` 表示 `u1` 在时刻 0 被放行的请求）：

```text
lim = GlobalUserLimiter(global_limit=4, user_limit=2, window=60)
lim.allow("u1", 0)      # True    计入：u1@0
lim.allow("u1", 10)     # True    u1@0 u1@10
lim.allow("u1", 20)     # False   u1 已有 2 个请求计入
lim.allow("u2", 30)     # True    u1@0 u1@10 u2@30
lim.allow("u3", 30)     # True    u1@0 u1@10 u2@30 u3@30：时刻 20 被拒绝的请求没有占额度
lim.allow("u4", 40)     # False   已有 4 个请求计入，尽管没有一个来自 u4
lim.allow("u1", 60)     # False   u1@0 仍然计入（60 - 0 = 60），两个限额都已用满
lim.allow("u1", 61)     # True    u1@0 不再计入：u1@10 u2@30 u3@30 u1@61
lim.allow("u4", 71)     # True    u1@10 不再计入：u2@30 u3@30 u1@61 u4@71
lim.allow("u2", 50)     # ValueError：早于上一次调用
```

<details>
<summary>English Original</summary>

Every request now comes from a user. `GlobalUserLimiter(global_limit, user_limit, window)` admits a request from
user `u` at time `t` when two conditions hold together: fewer than `global_limit` admitted requests count at `t`,
and fewer than `user_limit` of those are from `u`. The two limits use the same window, and a request rejected by either
of them counts towards neither. The constructor raises `ValueError` unless `global_limit >= 1`, `user_limit >= 1`
and `window > 0`.

The limiter may see any number of distinct users, so its memory must not grow with them: after a call at time `t`
it keeps nothing about requests that no longer count at `t`, and nothing about users without a request that
counts. Its memory is then proportional to `global_limit`, and every call takes amortised constant time.

Example, with the requests that count after each call (`u1@0` is a request from `u1` admitted at time 0):

```text
lim = GlobalUserLimiter(global_limit=4, user_limit=2, window=60)
lim.allow("u1", 0)      # True    counting: u1@0
lim.allow("u1", 10)     # True    u1@0 u1@10
lim.allow("u1", 20)     # False   u1 has 2 requests that count
lim.allow("u2", 30)     # True    u1@0 u1@10 u2@30
lim.allow("u3", 30)     # True    u1@0 u1@10 u2@30 u3@30: the request rejected at 20 took no room
lim.allow("u4", 40)     # False   4 requests count, although none of them is from u4
lim.allow("u1", 60)     # False   u1@0 still counts (60 - 0 = 60), so both limits are full
lim.allow("u1", 61)     # True    u1@0 no longer counts: u1@10 u2@30 u3@30 u1@61
lim.allow("u4", 71)     # True    u1@10 no longer counts: u2@30 u3@30 u1@61 u4@71
lim.allow("u2", 50)     # ValueError: earlier than the previous call
```

</details>

### Part 3 —— 并发调用

现在多个线程会同时调用 `allow`，限流器也改为自己读取时间。`clock` 是一个无参函数，返回以秒为单位的当前时间，并且返回值不会比之前返回过的小（默认是 `time.monotonic`）。

- `ConcurrentLimiter(global_limit, user_limit, window, clock)`：限额和 Part 2 相同；参数不合法时，和 Part 2 一样抛出 `ValueError`。
- `allow(user_id)`：可以被多个线程同时调用，效果要和这些调用逐个执行一样。每次调用恰好读取一次 `clock()`。各次调用按读数的先后顺序生效：假设这些调用按这个顺序逐个到达 Part 2 的限流器，每次调用的时间戳取它自己的读数，那么 Part 2 的 `allow` 返回什么、记录什么，这次调用就返回什么、记录什么。

```py
import time
from typing import Callable


class ConcurrentLimiter:
    def __init__(self, global_limit: int, user_limit: int, window: float,
                 clock: Callable[[], float] = time.monotonic) -> None:
        """Raises ValueError unless global_limit >= 1, user_limit >= 1 and window > 0."""

    def allow(self, user_id: str) -> bool:
        """Safe to call from many threads at once. Reads clock() once and returns what Part 2's allow
        returns for user_id at that reading, the calls taking effect one at a time in the order of
        their clock readings."""
```

示例：六个线程几乎同时调用 `allow`，每个线程读到的时钟读数都是 100。它们读取时钟的先后可以是任意顺序；在这次运行里，顺序如下。

```text
lim = ConcurrentLimiter(global_limit=4, user_limit=2, window=60, clock=clock)
lim.allow("u1")     # 线程 1，读数 100：True
lim.allow("u1")     # 线程 2，读数 100：True
lim.allow("u1")     # 线程 3，读数 100：False   u1 已有 2 个请求计入
lim.allow("u2")     # 线程 4，读数 100：True
lim.allow("u3")     # 线程 5，读数 100：True    现在有 4 个请求计入
lim.allow("u2")     # 线程 6，读数 100：False   窗口已满
```

换成其他任何读数顺序，六次调用中也恰好有四次被放行，其中来自 `u1` 的最多两次。

<details>
<summary>English Original</summary>

`allow` is now called from many threads at once, and the limiter reads the time itself: `clock` is a function
without arguments that returns the current time in seconds and never returns less than it returned before
(`time.monotonic` is the default). `ConcurrentLimiter(global_limit, user_limit, window, clock)` has the limits of
Part 2 and behaves as if its calls ran one at a time:

- every call to `allow` reads `clock()` exactly once;
- the calls take effect in the order of their readings: each call returns, and records, what Part 2's `allow`
  would for its user at its reading if the calls reached Part 2's limiter one at a time in that order.

The constructor raises `ValueError` under the same conditions as in Part 2.

Example: six threads call `allow` at about the same time, and the clock reads 100 for each of them. They may read
it in any order; in this run they read it in the order below.

```text
lim = ConcurrentLimiter(global_limit=4, user_limit=2, window=60, clock=clock)
lim.allow("u1")     # thread 1, reading 100: True
lim.allow("u1")     # thread 2, reading 100: True
lim.allow("u1")     # thread 3, reading 100: False   u1 has 2 requests that count
lim.allow("u2")     # thread 4, reading 100: True
lim.allow("u3")     # thread 5, reading 100: True    4 requests count now
lim.allow("u2")     # thread 6, reading 100: False   the window is full
```

In every other order of the readings, too, exactly four of the six calls are admitted, at most two of them from
`u1`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认几点：

- **两个限额如何配合**：这里两者回看的是同一个窗口；只有全局限额和该用户的限额都允许时，请求才会放行；被拒绝的请求在哪个限额里都不占额度。
- **放行恰好 `window` 秒的请求是否仍然计入**：这里仍然计入。
- **“同一时刻到达的请求”指什么**：是时间戳相同的请求（Part 1 和 Part 2 按调用顺序处理），还是不同线程上的并发调用（Part 3）。

<details>
<summary>English Original</summary>

Points to confirm: how the two limits interact (here both look back over the same window, a request is admitted
only when the global limit and its user's limit both allow it, and a rejection costs nothing under either limit),
and whether a request admitted exactly `window` seconds ago still counts (it does). Also what "requests at the
same time" refers to: equal timestamps, which Parts 1 and 2 handle in call order, or calls on different threads,
which is Part 3.

</details>

### Part 1

请求在放行 `window` 秒后不再计入，而时间戳不会变小，所以请求不再计入的顺序就是它们被放行的顺序：窗口是一个队列。`_admitted` 是一个 deque，按从早到晚存放放行时间；`allow(timestamp)` 做三件事：

1. `timestamp` 小于上一次调用的时间戳 `_last_time` 时，抛出 `ValueError`。`_last_time` 的初值是 0，所以第一次调用传入负的时间戳也会抛出。
2. 从左端弹出已不再计入的时间，即比 `timestamp` 早 `window` 秒以上的那些；恰好 `window` 秒之前的时间仍然计入，会留下来。
3. 如果剩下的时间已有 `global_limit` 个，返回 `False`，什么也不记录，所以被拒绝的请求不占额度；否则追加 `timestamp`，返回 `True`。

每个放行的请求只入队一次、最多出队一次，所以每次调用的均摊时间是常数。只有剩下的时间少于 `global_limit` 个时才会追加，所以 deque 里从不超过 `global_limit` 个时间。

```python
from collections import deque


class GlobalLimiter:
    """Part 1: the times of the admitted requests that still count, oldest first, in one deque."""
    # a request counts for window seconds after it was admitted and timestamps never decrease,
    # so the requests that stop counting are always the oldest ones: a queue, evicted from the left

    def __init__(self, global_limit: int, window: float) -> None:
        """Raises ValueError unless global_limit >= 1 and window > 0."""
        if global_limit < 1 or window <= 0:
            raise ValueError(f"invalid global_limit {global_limit} or window {window}")
        self.global_limit, self.window = global_limit, window
        self._admitted = deque()  # times of the admitted requests that still count, oldest first
        self._last_time = 0

    def allow(self, timestamp: float) -> bool:
        """Admits the request and returns True if fewer than global_limit admitted requests count at
        timestamp; otherwise returns False and records nothing."""
        if timestamp < self._last_time:
            raise ValueError(f"timestamp {timestamp} is before {self._last_time}")
        self._last_time = timestamp
        while self._admitted and timestamp - self._admitted[0] > self.window:  # warning: exactly window old counts
            self._admitted.popleft()
        if len(self._admitted) >= self.global_limit:
            return False  # warning: a rejected request is not recorded, so it takes no room
        self._admitted.append(timestamp)
        return True
```

<details>
<summary>English Original</summary>

A request stops counting `window` seconds after it was admitted, and timestamps never decrease, so requests stop
counting in the order in which they were admitted: the window is a queue. `_admitted` keeps the admission times in
a deque, oldest first, and `allow(timestamp)` does three things:

1. It raises `ValueError` if `timestamp` is below `_last_time`, the timestamp of the previous call. `_last_time`
   starts at 0, so a negative timestamp raises on the first call too.
2. It pops from the left the times that no longer count, those more than `window` seconds before `timestamp`; a
   time exactly `window` old still counts and stays.
3. If `global_limit` times are left, it returns `False` and records nothing, so a rejected request takes no room.
   Otherwise it appends `timestamp` and returns `True`.

Every admitted request is appended once and popped at most once, so a call takes amortised constant time. A time is
appended only when fewer than `global_limit` are left, so the deque never holds more than `global_limit` times.

</details>

### Part 2

**思路**：两个限额回看的是同一个窗口，所以一个用户计入窗口的请求，正好是全局窗口里属于这个用户的那些项。于是我们沿用 Part 1 的全局 deque，在每个时间旁边记下用户，再给每个用户一个计数，由 deque 的淘汰负责更新：用户限额不需要自己的窗口。

**为什么不给每个用户一个 deque**：最先想到的做法是给每个用户再加一个 deque。这样答案是对的，但一个用户的 deque 只在这个用户再次调用时才会清理，只发过一个请求就再也不来的用户会一直留着一项，内存随出现过的用户数增长。

**状态**：`_admitted` 是全局 deque，按从早到晚存放 `(time, user_id)` 二元组。`_n_counting` 把用户映射到他在 `_admitted` 里的二元组个数；没有二元组的用户不占键。

**`allow(user_id, timestamp)`**：

1. 和 Part 1 一样，时间戳小于 `_last_time` 时抛出 `ValueError`。
2. 从左端弹出已不再计入的二元组。每弹出一个，就把它所属用户的计数减一；计数减到零就删掉这个键。
3. 读出 `n_user = _n_counting.get(user_id, 0)`；如果 `len(_admitted) >= global_limit` 或 `n_user >= user_limit`，返回 `False`。`.get` 不会添加键，所以被拒绝的用户什么也不留下；换成 `defaultdict`，每个被查询过的用户都会多出一项。
4. 否则追加 `(timestamp, user_id)`，把这个用户的计数设为 `n_user + 1`，返回 `True`。

两个限额都在第 3 步做判断，第 4 步才记录，所以被任一限额拒绝的请求在哪个限额里都不占额度。用题目的例子走一遍，每次调用之后的状态如下：

```text
调用              结果    _admitted                               _n_counting
allow("u1", 0)    True    (0, u1)                                 u1: 1
allow("u1", 10)   True    (0, u1) (10, u1)                        u1: 2
allow("u1", 20)   False   (0, u1) (10, u1)                        u1: 2
allow("u2", 30)   True    (0, u1) (10, u1) (30, u2)               u1: 2, u2: 1
allow("u3", 30)   True    (0, u1) (10, u1) (30, u2) (30, u3)      u1: 2, u2: 1, u3: 1
allow("u4", 40)   False   (0, u1) (10, u1) (30, u2) (30, u3)      u1: 2, u2: 1, u3: 1
allow("u1", 60)   False   (0, u1) (10, u1) (30, u2) (30, u3)      u1: 2, u2: 1, u3: 1
allow("u1", 61)   True    (10, u1) (30, u2) (30, u3) (61, u1)     u1: 2, u2: 1, u3: 1
allow("u4", 71)   True    (30, u2) (30, u3) (61, u1) (71, u4)     u1: 1, u2: 1, u3: 1, u4: 1
```

在 61 时，弹出 `(0, u1)` 先把 `u1` 的计数降到 1，然后才检查用户限额，所以 `u1` 又被放行。在 40 时的拒绝没有给 `u4` 留下键。

**内存与时间**：只有 deque 里少于 `global_limit` 个二元组时才会追加，所以 deque 里从不超过 `global_limit` 项。`_n_counting` 的每个键计数至少为 1，所有计数之和等于 `len(_admitted)`，所以不管有多少用户，键最多 `global_limit` 个。每个放行的请求只入队一次、最多出队一次，所以每次调用的均摊时间是常数。

```python
from collections import deque


class GlobalUserLimiter:
    """Part 2: one deque of (time, user) for the shared window, and a count for every user with a request in it."""
    # both limits use the same window, so the requests of a user that count are that user's entries in the
    # global deque: a count per user is all we need, kept up to date by the eviction of the global deque;
    # a count that drops to 0 is deleted, so at most global_limit users have an entry

    def __init__(self, global_limit: int, user_limit: int, window: float) -> None:
        """Raises ValueError unless global_limit >= 1, user_limit >= 1 and window > 0."""
        if global_limit < 1 or user_limit < 1 or window <= 0:
            raise ValueError(f"invalid limits {global_limit}, {user_limit} or window {window}")
        self.global_limit, self.user_limit, self.window = global_limit, user_limit, window
        self._admitted = deque()  # (time, user_id) of the admitted requests that still count, oldest first
        self._n_counting = {}     # user_id -> how many of them are the user's; no entry for 0
        self._last_time = 0

    def allow(self, user_id: str, timestamp: float) -> bool:
        """Admits the request and returns True if fewer than global_limit admitted requests count at
        timestamp and fewer than user_limit of them are from user_id; otherwise returns False and
        records nothing."""
        if timestamp < self._last_time:
            raise ValueError(f"timestamp {timestamp} is before {self._last_time}")
        self._last_time = timestamp
        # first the requests that stop counting leave the window, and their users' counts drop
        while self._admitted and timestamp - self._admitted[0][0] > self.window:
            _, old_user = self._admitted.popleft()
            self._n_counting[old_user] -= 1
            if not self._n_counting[old_user]:
                del self._n_counting[old_user]  # warning: or every user ever admitted keeps an entry
        # then both limits decide, before anything is recorded
        n_user = self._n_counting.get(user_id, 0)  # warning: .get, a defaultdict would add every rejected user
        if len(self._admitted) >= self.global_limit or n_user >= self.user_limit:
            return False  # warning: rejected by either limit, the request takes room in neither
        self._admitted.append((timestamp, user_id))
        self._n_counting[user_id] = n_user + 1
        return True
```

<details>
<summary>English Original</summary>

**The idea.** Both limits look back over the same window, so the requests of a user that count are exactly that
user's entries in the global window. So we keep Part 1's global deque with the user stored next to each time, plus
a count per user that the evictions from the deque keep up to date: the user limit needs no window of its own.

**Why not a deque per user.** The first design that comes to mind adds a deque per user. It gives the right
answers, but a user's deque is pruned only when that user calls again, so a user who sends one request and never
returns keeps an entry for good, and memory grows with the number of users ever seen.

**State.** `_admitted` is the global deque of `(time, user_id)` pairs, oldest first. `_n_counting` maps a user to
the number of their pairs in `_admitted` and has no key for a user without one.

**`allow(user_id, timestamp)`.**

1. As in Part 1, a timestamp below `_last_time` raises `ValueError`.
2. Pop from the left the pairs that no longer count. Each pop lowers its user's count by one, and a count that
   reaches zero is deleted.
3. Read `n_user = _n_counting.get(user_id, 0)` and return `False` if `len(_admitted) >= global_limit` or
   `n_user >= user_limit`. `.get` adds no key, so a rejected user leaves nothing behind, where a `defaultdict`
   would create an entry for every user it is asked about.
4. Otherwise append `(timestamp, user_id)`, set the user's count to `n_user + 1` and return `True`.

Both limits decide in step 3, before anything is recorded in step 4, so a request rejected by either limit takes
room in neither. The example, with the state after each call:

```text
call              result  _admitted                               _n_counting
allow("u1", 0)    True    (0, u1)                                 u1: 1
allow("u1", 10)   True    (0, u1) (10, u1)                        u1: 2
allow("u1", 20)   False   (0, u1) (10, u1)                        u1: 2
allow("u2", 30)   True    (0, u1) (10, u1) (30, u2)               u1: 2, u2: 1
allow("u3", 30)   True    (0, u1) (10, u1) (30, u2) (30, u3)      u1: 2, u2: 1, u3: 1
allow("u4", 40)   False   (0, u1) (10, u1) (30, u2) (30, u3)      u1: 2, u2: 1, u3: 1
allow("u1", 60)   False   (0, u1) (10, u1) (30, u2) (30, u3)      u1: 2, u2: 1, u3: 1
allow("u1", 61)   True    (10, u1) (30, u2) (30, u3) (61, u1)     u1: 2, u2: 1, u3: 1
allow("u4", 71)   True    (30, u2) (30, u3) (61, u1) (71, u4)     u1: 1, u2: 1, u3: 1, u4: 1
```

At 61 the pop of `(0, u1)` lowers `u1`'s count to 1 before the user limit is checked, so `u1` is admitted again.
The rejection at 40 leaves no key for `u4`.

**Memory and time.** A pair is appended only when fewer than `global_limit` are in the deque, so it never holds
more than `global_limit`. Every key of `_n_counting` has a count of at least 1 and the counts add up to
`len(_admitted)`, so there are at most `global_limit` keys, however many users there are. Every admitted request is
appended once and popped at most once, so a call takes amortised constant time.

</details>

### Part 3

设计由三个问题决定。

- **用什么锁**：每次放行都要读取并修改全局窗口，而全局窗口由所有用户共享。如果只给每个用户一把锁，两个不同用户的请求可能同时看到最后一个空位，结果都被放行。所以用一把锁保护全部状态。何况用户计数本来就由全局窗口的淘汰来更新，没法单独加锁。
- **为什么不先占全局名额，用户限额不通过再还回去**：这样一个即将被拒绝的请求会短暂占住最后一个全局名额，另一个用户的并发请求可能因此被拒绝。设全局限额为 1，请求 A 来自已经用满额度的用户，请求 B 来自新用户。两个请求逐个执行时，不管先后，B 都会被放行。用预占的做法，A 先占住名额，B 发现窗口已满被拒绝，A 再把名额还回去，结果两个都被拒绝。这种结果在任何调用顺序下都不会出现。
- **在哪里读时钟**：如果一个线程先读时钟、再等锁，它可能晚于一个后读时钟的线程生效。Part 2 的限流器遇到这个较晚到达的读数会抛出异常；如果限流器接受它，就会把较早的时间排在较新的时间后面，而只看左端的淘汰会把这一项一直留下来。在锁内读时钟，读数的顺序就是决定的顺序，这正是题目要求的。

每次调用持有锁期间只做均摊常数的工作。

```python
import threading
import time
from collections import deque
from typing import Callable


class ConcurrentLimiter:
    """Part 3: the state of Part 2 behind one lock, with the clock read while the lock is held."""
    # every admission changes the global window, which all users share, so a lock per user cannot keep
    # two users' requests from both taking its last place: one lock guards the whole state
    # the clock is read under that lock as well, so the order of the readings is the order of the decisions
    # and the deque stays sorted by time, which the eviction from the left relies on

    def __init__(self, global_limit: int, user_limit: int, window: float,
                 clock: Callable[[], float] = time.monotonic) -> None:
        """Raises ValueError unless global_limit >= 1, user_limit >= 1 and window > 0."""
        if global_limit < 1 or user_limit < 1 or window <= 0:
            raise ValueError(f"invalid limits {global_limit}, {user_limit} or window {window}")
        self.global_limit, self.user_limit, self.window = global_limit, user_limit, window
        self.clock = clock
        self._admitted = deque()  # (time, user_id) of the admitted requests that still count, oldest first
        self._n_counting = {}     # user_id -> how many of them are the user's; no entry for 0
        self._lock = threading.Lock()

    def allow(self, user_id: str) -> bool:
        """Safe to call from many threads at once. Reads clock() once and returns what Part 2's allow
        returns for user_id at that reading, the calls taking effect one at a time in the order of
        their clock readings."""
        with self._lock:  # warning: one lock around reading the clock, deciding and recording
            now = self.clock()  # warning: read under the lock, or a later reading could be recorded first
            while self._admitted and now - self._admitted[0][0] > self.window:
                _, old_user = self._admitted.popleft()
                self._n_counting[old_user] -= 1
                if not self._n_counting[old_user]:
                    del self._n_counting[old_user]
            n_user = self._n_counting.get(user_id, 0)
            if len(self._admitted) >= self.global_limit or n_user >= self.user_limit:
                return False
            self._admitted.append((now, user_id))
            self._n_counting[user_id] = n_user + 1
            return True
```

<details>
<summary>English Original</summary>

Three questions decide the design.

- **Which lock.** Every admission reads and changes the global window, which all users share. With only a lock
  per user, two requests from different users can both see the last free place and both be admitted. So one lock
  guards the whole state; the user counts are updated by the global eviction anyway, so they could not have a lock
  of their own.
- **Why not take the global place first and give it back if the user limit refuses.** A request that is about to
  be rejected then holds the last global place for a moment, and a concurrent request from another user can be
  rejected because of it. With a global limit of 1, a request A from a user at their limit and a request B from a
  new user: in either order, one at a time, B is admitted. With the reservation, A takes the place, B finds the
  window full, and A gives the place back, so both are rejected, which no order of the two calls produces.
- **Where to read the clock.** A thread that reads the clock and then waits for the lock can take effect after a
  thread that read the clock later. Part 2's limiter would raise for the late reading; a limiter that accepted it
  would append an older time behind a newer one, and the eviction, which looks only at the left end, would keep
  the stale entry. Read under the lock, the readings come in the order of the decisions, which is the contract.

The lock is held for amortised constant work per call.

</details>

### 追问

- **锁竞争**：每次调用都要拿同一把锁。如果每个用户有自己的窗口，用户检查可以在该用户自己的锁下进行，只有通过用户检查的请求才去拿全局锁，这样单个用户的突发流量就碰不到全局锁。代价是用户窗口要单独清理，内存又会随用户数增长。
- **多个进程或多台机器**：窗口要放进共享存储，例如 Redis 里每个键一个有序集合，两个限额的检查和记录合成一个原子脚本。在集群里两个键必须落在同一个分片上，全局键所在的分片会成为热点；给每个节点分一份固定的全局额度可以避免热点，代价是不再精确。
- **每个键常数内存**：用滑动窗口计数器（当前和上一个固定窗口，上一个按重叠比例加权）或令牌桶，两者都只在窗口边界附近不精确。
- **不同用户不同限额**（例如分等级）：`user_limit` 变成用户的函数，其他都不用改。
- [限流器找 bug](../p4-rate-limiter-debug/README.zh.md) 是同一主题的调试题：一个按三个窗口限制每个用户的限流器，有四个 bug，其中包括在所有规则都判断完之前就记录，以及不加锁就检查。

<details>
<summary>English Original</summary>

- Contention: every call takes the one lock. With a window per user, the user check could run under a lock per
  user and only the requests it lets through would take the global lock, so a flood from one user would never
  reach the global lock; the user's window then has to be pruned on its own, and memory grows back with the users.
- Several processes or machines: the window moves into a shared store, for example a sorted set per key in Redis,
  and the check and the record of both limits become one atomic script. In a cluster the two keys must sit on the
  same shard, which makes the shard of the global key a hot spot; giving each node a fixed share of the global limit
  avoids that at the price of exactness.
- Constant memory per key: a sliding window counter (the current and the previous fixed window, the previous one
  weighted by its overlap) or a token bucket, both exact only up to the window boundary.
- Limits that differ by user, such as tiers: `user_limit` becomes a function of the user, and nothing else changes.
- [Rate Limiter Bug Hunt](../p4-rate-limiter-debug/README.md) is the debugging side of the same topic: a per-user
  limiter with three windows and four bugs, among them recording before every rule has decided and checking
  without a lock.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random
import sys
import threading
import tracemalloc


def attempt(fn, *args):
    try:
        return fn(*args)
    except ValueError:
        return "ValueError"


def run(lim, rows):
    """Plays (arguments..., expected) rows of allow in order, the way the traces in the statement are written."""
    for *args, want in rows:
        got = attempt(lim.allow, *args)
        assert got == want, (args, got, want)


# --- Part 1: the example in the statement, and bad arguments ---
run(GlobalLimiter(3, 60), [(0, True), (0, True), (25, True), (60, False), (61, True), (61, True), (85, False),
                           (86, True), (70, "ValueError"), (86, False)])
for bad in ((0, 60), (3, 0), (3, -1)):
    assert attempt(GlobalLimiter, *bad) == "ValueError"
run(GlobalLimiter(1, 0.5), [(-1, "ValueError"), (0, True), (0.5, False), (0.75, True)])

# --- Part 2: the example in the statement, and bad arguments ---
run(GlobalUserLimiter(4, 2, 60),
    [("u1", 0, True), ("u1", 10, True), ("u1", 20, False), ("u2", 30, True), ("u3", 30, True),
     ("u4", 40, False), ("u1", 60, False), ("u1", 61, True), ("u4", 71, True), ("u2", 50, "ValueError")])
for bad in ((0, 1, 60), (4, 0, 60), (4, 2, 0)):
    assert attempt(GlobalUserLimiter, *bad) == "ValueError" and attempt(ConcurrentLimiter, *bad) == "ValueError"


# --- Parts 1 and 2 against a model written from the statement alone: every admitted request in one list,
#     both counts by a full scan ---
class Model:
    def __init__(self, global_limit, user_limit, window):
        self.global_limit, self.user_limit, self.window = global_limit, user_limit, window
        self.admitted, self.last = [], 0  # (time, user) of every admitted request

    def counting(self, t):
        return [user for s, user in self.admitted if t - s <= self.window]

    def allow(self, user, t):
        if t < self.last:
            raise ValueError
        self.last = t
        counting = self.counting(t)
        if len(counting) >= self.global_limit or counting.count(user) >= self.user_limit:
            return False
        self.admitted.append((t, user))
        return True


rng = random.Random(63)
seen = dict(admitted=0, by_global=0, by_user=0, on_boundary=0, back_in_time=0)
for _ in range(300):
    g, u, w = rng.randint(1, 5), rng.randint(1, 3), rng.choice([1, 2.5, 5, 10])
    one, one_model = GlobalLimiter(g, w), Model(g, g, w)  # with one user, a user limit of g never binds alone
    two, two_model = GlobalUserLimiter(g, u, w), Model(g, u, w)
    t = 0
    for _ in range(60):
        t += rng.choice([0, 0, 0.5, 1, 1, 2, 2.5, 5, 10, 11])
        when = t - 1 if rng.random() < 0.03 and t >= 1 else t  # sometimes back in time
        user = rng.choice(["u1", "u2", "u3"])
        counting = two_model.counting(when)
        seen["on_boundary"] += any(when - s == w for s, _ in two_model.admitted)
        assert attempt(one.allow, when) == attempt(one_model.allow, "anyone", when)
        got, want = attempt(two.allow, user, when), attempt(two_model.allow, user, when)
        assert got == want, (g, u, w, user, when, got, want)
        if got == "ValueError":
            seen["back_in_time"] += 1
        elif got:
            seen["admitted"] += 1
        else:
            seen["by_global" if len(counting) >= g else "by_user"] += 1
        # only the requests that count are kept, and only the users that have one
        assert sum(two._n_counting.values()) == len(two._admitted) <= g and 0 not in two._n_counting.values()
print("random runs agree with the model:", seen)
assert min(seen.values()) > 100, seen

# memory: 55,000 users with one request each; once a request stops counting, nothing of its user is left
lim = GlobalUserLimiter(5, 2, 10)
tracemalloc.start()
for i in range(55_000):
    lim.allow(f"user{i}", i)
    if i == 4_999:
        baseline = tracemalloc.get_traced_memory()[0]
grown = tracemalloc.get_traced_memory()[0] - baseline
tracemalloc.stop()
assert grown < 100_000, grown  # one entry left behind per user would be about 2 MB here


# --- Part 3: a clock that hands out a schedule of times and remembers which thread read which value ---
class ScheduleClock:
    """Thread-safe on its own, so the order of `reads` is the order in which the clock was called."""

    def __init__(self, values):
        self._values = iter(values)
        self._lock = threading.Lock()
        self.reads = []  # (thread ident, value), in the order of the readings

    def __call__(self):
        with self._lock:
            value = next(self._values)
            self.reads.append((threading.get_ident(), value))
            return value


def run_threads(lim, clock, calls):
    """One thread per list of user ids in `calls`, all released at once. Returns every call as
    (reading index, user, reading, result), in the order of the readings."""
    results, idents = {}, {}
    start = threading.Barrier(len(calls), timeout=10)

    def worker(k):
        idents[k] = threading.get_ident()
        start.wait()
        results[k] = [lim.allow(user) for user in calls[k]]

    threads = [threading.Thread(target=worker, args=(k,), daemon=True) for k in range(len(calls))]
    interval = sys.getswitchinterval()
    sys.setswitchinterval(1e-6)  # switch threads as often as possible, so that the calls interleave
    try:
        for th in threads:
            th.start()
        for th in threads:
            th.join(timeout=30)
    finally:
        sys.setswitchinterval(interval)
    assert len(results) == len(calls), "a thread died or timed out"
    # every call reads the clock exactly once, so the j-th reading of thread k belongs to its j-th call
    readings = {k: [(i, value) for i, (ident, value) in enumerate(clock.reads) if ident == idents[k]] for k in idents}
    assert len(clock.reads) == sum(map(len, calls)) and all(len(readings[k]) == len(calls[k]) for k in idents)
    return sorted((i, user, value, ok) for k in idents for (i, value), user, ok in zip(readings[k], calls[k], results[k]))


def replay(g, u, w, calls):
    """What Part 2 returns when the calls arrive one at a time, in this order, at their readings."""
    model = Model(g, u, w)
    return [model.allow(user, value) for _, user, value, _ in calls]


# the example in the statement, in the reading order of its table ...
lim = ConcurrentLimiter(4, 2, 60, ScheduleClock([100] * 6))
assert [lim.allow(user) for user in ["u1", "u1", "u1", "u2", "u3", "u2"]] == [True, True, False, True, True, False]
# ... and on six threads, in whatever order they read the clock: four admitted, at most two of them for u1,
# and every result is the one Part 2 gives when the calls arrive in the order of the readings
for _ in range(20):
    clock = ScheduleClock([100] * 6)
    calls = run_threads(ConcurrentLimiter(4, 2, 60, clock), clock, [["u1"], ["u1"], ["u1"], ["u2"], ["u3"], ["u2"]])
    assert sum(ok for *_, ok in calls) == 4 and sum(ok for _, user, _, ok in calls if user == "u1") <= 2
    assert [ok for *_, ok in calls] == replay(4, 2, 60, calls)

# eight threads and six users, with a clock that moves on slowly, so that requests stop counting mid-run
for g, u, w in ((5, 2, 3), (20, 3, 10), (3, 3, 1)):
    calls = [[f"u{rng.randrange(6)}" for _ in range(150)] for _ in range(8)]
    clock = ScheduleClock(i // 16 for i in range(8 * 150))
    order = run_threads(ConcurrentLimiter(g, u, w, clock), clock, calls)
    assert [ok for *_, ok in order] == replay(g, u, w, order)

# and why the clock is read under the lock: two threads share Part 2's limiter and read the clock themselves
# before calling allow; the first reading is held back until the other call has finished
part2, clock = GlobalUserLimiter(1, 1, 60), ScheduleClock([100, 101])
first_read, late_done, outcome = threading.Event(), threading.Event(), {}


def early():
    reading = clock()  # 100
    first_read.set()
    late_done.wait(timeout=10)
    outcome["early"] = attempt(part2.allow, "u1", reading)


def late():
    first_read.wait(timeout=10)
    outcome["late"] = attempt(part2.allow, "u2", clock())  # 101
    late_done.set()


pair = [threading.Thread(target=f, daemon=True) for f in (early, late)]
for th in pair:
    th.start()
for th in pair:
    th.join(timeout=10)
assert outcome == {"late": True, "early": "ValueError"}
assert replay(1, 1, 60, [(0, "u1", 100, None), (1, "u2", 101, None)]) == [True, False]  # what reading order gives
print("all checks passed")
```

</details>

</details>
