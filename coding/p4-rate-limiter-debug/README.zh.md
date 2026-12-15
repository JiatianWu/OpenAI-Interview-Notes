# 限流器找 bug

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 调试 · Python | ★☆☆☆☆ | 中等 | SWE · Infra Eng | debugging, concurrency, sliding-window, testing | 4 个 bug | 现场面 |
<!-- meta:end -->

## 题目

下面的类本应按三档规则（分钟、小时、天）限制每个用户的请求频率：

- **规则与窗口语义**：一条*规则*（rule）表示为 `(max_requests, period_seconds)` 二元组。在时刻 `t` 被放行的请求，只要满足 `now - t <= period_seconds` 就仍计入该规则窗口，超出后不再计入；当该用户仍计入该规则的已放行请求数严格小于 `max_requests` 时，新请求满足该规则。
- **原子放行与记录**：新请求仅在**同时满足**全部三条规则时才会被放行；放行的请求立即记入全部三条规则，被拒绝的请求不记入任何规则。
- **并发一致性**：同一用户的多次调用在不同线程上并发执行时，结果必须与按某种先后顺序串行执行完全一致。

辅助接口说明：

- `rate_limited` 是模拟 Web 框架中间件的装饰器：包装视图函数，在请求被拒绝时跳过视图并直接返回 `429` 响应。
- `clock` 是无参可调用对象，返回以秒为单位的当前时间，便于测试手动推进时间而不必等待真实时钟。
- `_within_window` 在做出放行判断之后、记录时间戳之前调用一次 `checkpoint`；默认空实现，测试可替换它以将多个线程精准暂停在这一步。

```python
import time
from collections import defaultdict
from functools import wraps


class FakeClock:
    """A clock a test can move by hand instead of waiting on the wall clock."""

    def __init__(self, start: float = 1_700_000_000.0):
        self.t = start

    def __call__(self) -> float:
        return self.t

    def advance(self, seconds: float) -> None:
        self.t += seconds


class RateLimiter:
    """Three tiers per user: minute_rule, hour_rule and day_rule, each a
    (max_requests, period_seconds) pair."""

    def __init__(self, minute_rule, hour_rule, day_rule, clock=time.time, checkpoint=lambda: None):
        self.minute_rule = minute_rule
        self.hour_rule = hour_rule
        self.day_rule = day_rule
        self.clock = clock
        self.checkpoint = checkpoint
        self.recent = defaultdict(list)     # user_id -> timestamps
        self.day_count = defaultdict(int)   # user_id -> request count

    def _within_window(self, user_id, now, max_requests, period):
        timestamps = self.recent[user_id]
        while timestamps and now - timestamps[0] > period:
            timestamps = timestamps[1:]
        would_pass = len(timestamps) < max_requests
        self.checkpoint()
        if not would_pass:
            return False
        timestamps.append(now)
        return True

    def should_allow_request(self, user_id):
        now = self.clock()
        if not self._within_window(user_id, now, *self.minute_rule):
            return False
        if not self._within_window(user_id, now, *self.hour_rule):
            return False
        max_requests, _period = self.day_rule
        self.day_count[user_id] += 1
        return self.day_count[user_id] <= max_requests


def rate_limited(limiter):
    """Stands in for a web framework's middleware: returns a 429 instead of calling the view."""
    def decorator(view):
        @wraps(view)
        def wrapped(user_id, *args, **kwargs):
            if not limiter.should_allow_request(user_id):
                return {"status": 429, "body": {"error": "rate limit exceeded"}}
            return view(user_id, *args, **kwargs)
        return wrapped
    return decorator


limiter = RateLimiter(minute_rule=(5, 60), hour_rule=(20, 3600), day_rule=(50, 86400))


@rate_limited(limiter)
def post_message(user_id, text):
    return {"status": 200, "body": {"echo": text}}


def test_allows_requests_under_the_limit():
    responses = [post_message("alice", "hi") for _ in range(3)]
    assert all(r["status"] == 200 for r in responses)


test_allows_requests_under_the_limit()
```

<details>
<summary>English Original</summary>

The class below is meant to enforce per-user request limits under three tiers. A *rule* is a
`(max_requests, period_seconds)` pair, and a request fits under a rule when fewer than `max_requests` of
that user's already-admitted requests still count against it: an admitted request made at time `t`
counts while `now - t <= period_seconds` and stops counting after that. A request is admitted only when
it fits under all three rules at once; an admitted request is then recorded against all three rules, and
a rejected request is recorded against none. Two calls for the same user running on different threads
must come out the same as if one had run after the other.

`rate_limited` is a decorator standing in for a web framework's middleware — it wraps a view function
and turns a rejected request into a `429` response instead of calling the view. `clock` is a
zero-argument callable returning the current time in seconds, so a test can move time forward by hand
instead of waiting on the wall clock. `_within_window` calls `checkpoint` once it has decided and before
it records anything; `checkpoint` does nothing unless a test replaces it, so a test can hold several
threads at that exact point.

</details>

### 找出并修复四个 bug

`RateLimiter` 的实际行为与上述规格不符：类内部藏有四个 bug。现有测试 `test_allows_requests_under_the_limit` 之所以能通过，仅仅是因为三次请求远未触及任何一档上限，并不能证明限流器真正有效。

请你完成以下任务：

- 定位全部四个 bug，说明每个 bug 对限流器行为造成的影响及其根因；
- 为每个 bug 编写一个测试，在原始代码上失败、修复该 bug 后通过；
- 保留该类的公开接口（构造函数参数、`should_allow_request` 以及装饰器 `rate_limited`），在原类基础上修复，而不是推倒重写一套新设计。

可以假设：每当你声称某个 bug 已修复，后续还会不断有新的测试用例从不同角度继续探测它。

<details>
<summary>English Original</summary>

`RateLimiter` does not behave as described above: it has four bugs, all of them inside the class itself.
`test_allows_requests_under_the_limit` passes because three requests never get close to any of the three
caps; it says nothing about whether the limiter limits anything. Find each bug, write a test that fails
against the class above and passes once the bug is fixed, and say what the bug does to the limiter's
behaviour and why. Keep the class's surface — the constructor arguments, `should_allow_request` and the
decorator — rather than replacing it with a limiter of your own design. Assume that once you claim a bug
is fixed, more test cases will keep arriving that probe it from another angle.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

先运行已有的冒烟测试（smoke test），确认题目只提供了这一个用例；接着在修改任何代码前，逐行阅读 `_within_window` 和 `should_allow_request`——全部四个 bug 仅靠读代码就能定位，甚至不必先运行程序。

下面的测试既不等待真实时间，也不依赖碰巧发生的线程交错：`FakeClock` 让测试能够手动精准推进时间，`checkpoint` 则把并发线程拦在“判断完成、尚未记录”的临界点。这两个钩子保证了测试结果完全确定，因此在 bug 修复后依然值得作为回归测试保留。

<details>
<summary>English Original</summary>

Run the smoke test first and confirm it is the only test given, then read `_within_window` and
`should_allow_request` line by line before changing anything — every one of the four bugs is visible
from the code alone, without running anything. None of the tests below waits on real time or on a lucky
interleaving: `FakeClock` turns time into a number a test moves by hand, and `checkpoint` holds threads
at the instant after they have decided and before they record. Both hooks make each test give the same
answer on every run, which is what makes it worth keeping once the bug is fixed.

</details>

### 四个 bug

**正确的限流器做什么。** 它为每个用户的每条规则各保存一个窗口（window），存放已放行请求的时间戳。每来一个请求，它先读时钟，从每个窗口里淘汰已不再计入的时间戳，再让三条规则分别判断；只有三条规则都同意，才把这个时间戳追加到三个窗口里，而这一切都在同一把锁里完成。每个 bug 都破坏了其中一步：bug 1 破坏淘汰，bug 3 破坏“先全部判断、再记录”的顺序，bug 4 破坏锁，bug 2 则让每日规则根本没有窗口。

下表每一行对应一个仅通过公开接口编写的测试，修复前后均可直接运行；“原始代码表现”列为原样运行给定类的实测结果：

| 测试 | 原始代码表现 | 对应根因 |
| --- | --- | --- |
| 每 60 秒上限 3 次：先用满额度，等窗口过期后在同一时刻发 10 次；最多应放行 3 次 | 10 次全部放行 | Bug 1：过期淘汰逻辑 |
| 每天上限 5 次：每隔一整天发 1 次，连续 8 天；8 次均应放行 | 放行 5 次后全部被拒 | Bug 2：每日累计计数器 |
| 每分钟上限 4 次、每小时上限 2 次：同一时刻发 4 次；应放行 2 次 | 只放行 1 次 | Bug 3：两档共享同一列表 |
| 每分钟上限 5 次：20 个线程全部先完成判断再开始记录；最多应放行 5 次 | 20 个全部放行 | Bug 4：缺少并发互斥锁 |

四个测试互不掩盖，各自因独立原因失败。

**Bug 1：`_within_window` 淘汰循环中的列表切片。** 局部变量 `timestamps` 一开始绑定的正是 `self.recent[user_id]` 中存储的那个列表。切片 `timestamps[1:]` 会新建一个去掉首元素的*新*列表，并把局部变量重新绑定到这个新列表上，而 `self.recent[user_id]` 仍指向原来的列表，原封不动。由此产生两个后果：

- 存储的列表永远不会删除任何一项，不论过去多久，只会越来越长；
- 两行之后的 `timestamps.append(now)` 通过同一个局部变量追加，所以只要循环至少执行过一次，这次追加就落在私有副本上，随副本一起丢失。

**为什么第 1 行会全部放行。** 存储列表的队头永远不变，时钟也不会倒退，所以一旦队头比某条规则的周期还旧，这条规则此后的每次检查都会进入循环、丢掉自己的追加：这条规则再也不会记录任何请求。第 1 行里两条窗口规则的周期都是 60 秒，所以时钟前进 61 秒之后，两条规则都不再记录。存储列表就此冻结，其中每一项都已过期，每次检查都把副本淘汰成空列表，判定通过。以相对时钟起点的秒数计：

```text
t = 0    3 个请求：放行 2 个，之后列表已满（bug 3 让每次放行记录两次）
         self.recent["ana"] == [0, 0, 0, 0]
t = 61   10 个请求：每次检查都把副本淘汰成 []，判定通过，再追加到副本上
         self.recent["ana"] == [0, 0, 0, 0]，10 个全部放行
```

如果小时规则的周期更长，小时检查会继续往存储列表里追加，分钟规则也就仍能限流，直到队头也超过一小时为止。

**修复。** 淘汰必须作用在存储的对象本身上。用哪种容器存时间戳是另一个问题：选用 `deque` 是为了淘汰的开销，而不是为了正确性。

```py
while window and now - window[0] > period:
    window.popleft()                   # warning: mutates the stored deque in place; a rebind would not
```

**Bug 2：`should_allow_request` 中的 `self.day_count[user_id] += 1`。** 每日规则的周期被解包到 `_period` 之后就再没用过：检查不是统计最近 `day_rule` 秒内的请求，而是拿一个历史累计总数和上限比较。没有任何代码会递减或重置 `day_count`，而且加一发生在比较之前，所以它统计的是所有走到每日检查的请求，被这次检查拒绝的也算在内。只增不减的总数只会从通过变成拒绝，再也变不回来。第 2 行的用户每隔一整天（86,401 秒）才发一次请求，每个请求到达时，上一个请求都已不再计入；尽管如此，第 6 个请求让总数变成 6 而被拒绝，此后每个请求也都被拒绝，不论间隔多长。每日规则必须像另外两条规则一样，用时间戳维护一个窗口。

```py
fits_day = self._fits(w["day"], now, *self.day_rule)  # warning: a window like the other two, not a total
```

**Bug 3：两条窗口规则共用 `self.recent[user_id]` 这一个列表，而且每次调用 `_within_window` 时，只要本条规则通过就立即追加。** 在共享的存储上逐条规则地“检查并立即记录”会错两次：

- **重复记账**：一个被放行的请求会被记录两次，分钟检查一次、小时检查一次，所以两条规则的额度都以大约两倍的速度耗尽；
- **拒绝后不回滚**：小时检查读取列表时，分钟检查的追加已经发生；如果小时检查随后拒绝，这次追加不会被撤销，被拒绝的请求照样消耗了用户的额度。

第 3 行（`minute_rule=(4, 60)`、`hour_rule=(2, 3600)`）把两种错误都暴露了出来。四个请求在同一时刻到达，每次检查之后的列表如下：

```text
请求 1   分钟检查   []            0 < 4，通过   →  [0]
         小时检查   [0]           1 < 2，通过   →  [0, 0]         放行，记录了两次
请求 2   分钟检查   [0, 0]        2 < 4，通过   →  [0, 0, 0]
         小时检查   [0, 0, 0]     3 >= 2，已满                    拒绝，分钟检查的追加留了下来
请求 3   分钟检查   [0, 0, 0]     3 < 4，通过   →  [0, 0, 0, 0]
         小时检查   [0, 0, 0, 0]  4 >= 2，已满                    拒绝
请求 4   分钟检查   [0, 0, 0, 0]  4 >= 4，已满                    拒绝
```

第 2 个请求本应放行：到这时真正成功的只有 1 个，而小时上限是 2；但小时检查看到的列表，已经被这次调用自己推到了长度 3。

**修复。** 把一次调用拆成判断阶段和记录阶段，并为每条规则分配独立的存储。独立存储让一条规则的记录不再计入另一条规则；三条规则都同意之后才记录，被拒绝的请求就不会留下任何痕迹。

```py
fits_minute = self._fits(w["minute"], now, *self.minute_rule)
fits_hour = self._fits(w["hour"], now, *self.hour_rule)
fits_day = self._fits(w["day"], now, *self.day_rule)  # warning: a window like the other two, not a total
self.checkpoint()
if not (fits_minute and fits_hour and fits_day):      # warning: every rule decides before any records
    return False
w["minute"].append(now)
w["hour"].append(now)
w["day"].append(now)
```

**Bug 4：没有任何机制让两个线程互不干扰。** 读取 `len(timestamps)`、做出判断、追加时间戳是三个分开的步骤，所以两个线程可能都在对方追加之前读到低于上限的计数，结果只有一个名额，却放行了两个请求。把 `checkpoint` 换成 `threading.Barrier`，这种情况就从碰运气变成必然发生：20 个线程全部判断完之后才有线程开始记录，上限是 5，却 20 个全部放行。

**修复。** 用一把锁包住整个“先检查、后记录”的过程，并且在锁内读时钟。在拿锁之前读时钟的两个线程，可能以错误的顺序追加时间戳，较新的排在较旧的前面。淘汰循环只看窗口的队头，所以那个较旧的条目过期时不会被删除，要等它前面的条目全部过期才会被删掉；在此之前，它一直占着额度。

```py
with self._lock:                                      # warning: one lock over the check and the record
    now = self.clock()                                # warning: read inside the lock, so the recorded
    w = self.windows[user_id]                         #       timestamps come out non-decreasing
```

**验证代码怎样检验这一点。** 一次碰巧正确的运行证明不了并发正确，所以验证代码从正反两头检验。去掉锁（换成 `contextlib.nullcontext()`）并保留屏障时，上限是 5，20 个线程却全部放行，说明这个测试确实能失败。加回锁之后，屏障会造成死锁，因为第一个线程会拿着锁在屏障处等待；所以改用 `time.sleep(0)` 作为 `checkpoint`，让其他线程有机会在判断与记录之间运行，这时 200 个线程争抢上限 5，恰好放行 5 个。另有一个时钟，在锁空闲时被读取就会失败，以此检验读时钟确实发生在锁内。

<details>
<summary>English Original</summary>

**What a correct limiter does.** It keeps, for each user, one window of admitted timestamps per rule. For each
request it reads the clock, prunes every window of the timestamps that no longer count, lets all three rules
decide, and appends the timestamp to all three windows only if every rule said yes, all of it under one lock. Each
bug breaks one of these steps: bug 1 the pruning, bug 3 the order of deciding and recording, bug 4 the lock, and
bug 2 gives the day rule no window at all.

Each row is one test written against the public API, so the same test can be run before and after the
fix. The measured column comes from running the class exactly as given.

| Test | The class as given | Points to |
| --- | --- | --- |
| cap of 3 per 60 s: fill it, let the window expire, then send 10 at one instant — at most 3 may pass | all 10 pass | bug 1, eviction |
| cap of 5 per day, one request a real day apart for 8 days — all 8 may pass | 5 pass, then blocked | bug 2, the daily counter |
| caps of 4 per minute and 2 per hour, 4 requests at one instant — 2 may pass | 1 passes | bug 3, the shared list |
| cap of 5 per minute, 20 threads all made to decide before any of them records — at most 5 may pass | all 20 pass | bug 4, no lock |

No row masks another: each test fails for its own reason.

**Bug 1: the slice in `_within_window`'s eviction loop.** `timestamps` starts out bound to the very list
stored in `self.recent[user_id]`. Slicing it, `timestamps[1:]`, builds a *new* list without the first entry and
rebinds the local name to it, while `self.recent[user_id]` keeps pointing at the original, untouched list. Two
things follow:

- the stored list never loses an entry, however much time passes, so it only ever grows;
- the `timestamps.append(now)` two lines down goes through the same local name, so whenever the loop ran at least
  once, the append lands on the private copy and is lost with it.

**Why the first row admits everything.** The head of the stored list never changes and the clock never goes back,
so once the head is older than a rule's period, every later check of that rule runs the loop and loses its append:
the rule never records again. In the first row both windowed rules have a period of 60 s, so once the clock has
moved 61 s on, neither of them records any more. The stored list is frozen, every entry in it is too old to count,
and each check prunes its copy to nothing and passes. In seconds from the clock's start:

```text
t = 0    3 requests: 2 admitted, then the list is full (bug 3 records each admission twice)
         self.recent["ana"] == [0, 0, 0, 0]
t = 61   10 requests: each check prunes a copy to [], fits, and appends to the copy
         self.recent["ana"] == [0, 0, 0, 0]; all 10 admitted
```

With a longer hour period the hour check would keep appending to the stored list, and the minute rule would keep
limiting until the head was more than an hour old as well.

**The fix** prunes the stored object itself. Which container holds the timestamps is a separate question: a `deque`
is chosen for the cost of the eviction, not for its correctness.

**Bug 2: `self.day_count[user_id] += 1` in `should_allow_request`.** The day rule's period is unpacked into
`_period` and never used: instead of counting the requests of the last `day_rule` seconds, the check compares a
lifetime total with the cap. Nothing ever subtracts from `day_count` or resets it, and the increment comes before
the comparison, so it counts every request that has ever reached the day check, the ones that check rejects
included. A total that only grows can only go from passing to failing, never back. The user in the second row
sends one request a real day (86,401 s) apart, so when each request arrives the one before no longer counts; still,
the sixth request takes the total to 6 and is rejected, and so is every later one, whatever the gap. The day rule
needs timestamps and a window like the other two.

**Bug 3: `self.recent[user_id]` is one list for both windowed rules, and each call to `_within_window`
appends to it the moment its own rule passes.** Checking and recording one rule at a time on shared storage goes
wrong twice over:

- a single admitted request is recorded twice, once by the minute check and once by the hour check, so both rules
  run out about twice as fast as their numbers promise;
- the minute check's append has already happened by the time the hour check reads the list, and if the hour check
  then rejects, that append is never undone: a refused request has still cost the user budget.

The third row, `minute_rule=(4, 60)` and `hour_rule=(2, 3600)`, shows both. Four requests arrive at one instant;
the list after each check:

```text
request 1   minute check   []            0 < 4, fits   ->  [0]
            hour check     [0]           1 < 2, fits   ->  [0, 0]         admitted, recorded twice
request 2   minute check   [0, 0]        2 < 4, fits   ->  [0, 0, 0]
            hour check     [0, 0, 0]     3 >= 2, full                     rejected, the minute append stays
request 3   minute check   [0, 0, 0]     3 < 4, fits   ->  [0, 0, 0, 0]
            hour check     [0, 0, 0, 0]  4 >= 2, full                     rejected
request 4   minute check   [0, 0, 0, 0]  4 >= 4, full                     rejected
```

The second request should fit, with one real success so far against an hourly cap of 2, but the hour check finds a
list that this same call has just pushed to length 3.

**The fix** splits the call into a decide phase and a record phase, with storage of its own for each rule. Per-rule
storage stops one rule's record from counting against another, and recording only after all three have said yes
means a refused request leaves nothing behind.

**Bug 4: nothing keeps two threads out of each other's way.** Reading `len(timestamps)`, deciding, and
appending are three separate steps, so two threads can both read a count under the cap before either one
appends, and both are admitted where there was room for one. Replacing `checkpoint` with a `threading.Barrier`
makes that certain instead of lucky: all 20 threads finish deciding before any of them records, and all 20 are
admitted against a cap of 5.

**The fix** is one lock around the whole check-then-record, with the clock read inside it as well. Two threads that
read the clock before taking the lock can append their timestamps in the wrong order, a newer one ahead of an older
one. The eviction loop only ever looks at the head of the window, so the older entry is not removed when it
expires, only once every entry in front of it has expired too; until then it still counts against the cap.

**How the checks test it.** One run that happens to come out right proves nothing about concurrency, so the checks
test from both ends. With the lock taken away (`contextlib.nullcontext()`) and the barrier in place, all 20 threads
are admitted against a cap of 5, which shows that the test can fail. With the lock back, the barrier would
deadlock, since the first thread would wait at it while holding the lock; so `checkpoint` becomes `time.sleep(0)`,
which lets other threads run between deciding and recording, and 200 threads against a cap of 5 admit exactly 5. A
clock that fails when it is read while the lock is free checks that the read happens inside the lock.

</details>

### 追问

- **`deque` 与 `list` 的淘汰开销**：`deque.popleft()` 为 $O(1)$；若在普通列表上用 `del timestamps[:i]` 淘汰过期记录，需要把剩余全部 $n$ 条元素整体前移，代价为 $O(n)$。
- **细粒度锁（锁分段）**：全局单锁会把所有用户的请求串行化；改为按用户加锁（或按用户哈希分片加锁），即可让互不相关的用户并发通过。
- **单调时钟**：系统校时可能导致 `time.time` 回拨，造成窗口内时间戳乱序（后果与在锁外读时钟相同）；对于只关心时间间隔的限流器，默认使用 `time.monotonic` 更安全。
- **内存回收**：`self.windows` 不会主动清理历史用户，会随累计不重复用户数持续增长；可在某用户的三个 `deque` 均为空时清理其条目（配合定期扫描或 LRU 缓存淘汰）。
- **分布式限流**：多实例部署无法依赖单进程内存状态，通常将滑动窗口迁入 Redis 等外部存储，并通过原子脚本（将检查与记录合并为单次原子操作）避免跨实例竞态——两台应用服务器本质上等同于两个竞争同一状态的线程。

<details>
<summary>English Original</summary>

- `popleft()` on a `deque` is $O(1)$; the same eviction written on a plain list, `del timestamps[:i]`,
  costs $O(n)$ in the number of entries that survive it, because they all shift down.
- Holding the lock for all three rule checks serializes every request from every user, not just from one
  user; a lock per user (or per shard of users) would let unrelated users' requests through
  concurrently.
- `time.time` can jump backwards when the wall clock is corrected, which leaves a window's timestamps
  out of order exactly the way an unlocked clock read does; `time.monotonic` is the safer default for a
  limiter that only ever measures elapsed time.
- Nothing removes a user from `self.windows`, so it grows with the number of distinct users ever seen; an
  entry can be dropped once all three of that user's deques are empty, which needs a sweep or an LRU on top.
- A distributed deployment cannot keep this state in one process's memory at all: the usual fix is
  moving the sliding window into a store like Redis and making the check-and-record step a single
  atomic script, since two application servers are exactly two more threads racing the same bug.

</details>

<details>
<summary>给定的类原样运行的结果、修复后的完整文件与验证代码（可运行）</summary>

```python
# ---- the four tests of the table, run here against the class exactly as given ----
import contextlib
import threading


def run_threads(limiter, user_id, count):    # one call per thread; the main thread does the asserting
    results = [None] * count

    def race(i):
        results[i] = limiter.should_allow_request(user_id)

    workers = [threading.Thread(target=race, args=(i,), daemon=True) for i in range(count)]
    for t in workers:
        t.start()
    for t in workers:
        t.join(timeout=15)
    assert all(r is not None for r in results)          # no thread died or timed out
    return sum(1 for r in results if r)


def admitted_after_the_window_rolls(cls):               # row 1: three rules, all of period 60
    clock = FakeClock()
    limiter = cls((3, 60), (10_000, 60), (10_000, 60), clock=clock)
    for _ in range(3):
        limiter.should_allow_request("ana")
    clock.advance(61)
    return sum(1 for _ in range(10) if limiter.should_allow_request("ana"))


def admitted_one_request_a_day(cls):                    # row 2: never more than 1 deep in the day window
    clock = FakeClock()
    limiter = cls((10_000, 60), (10_000, 3600), (5, 86_400), clock=clock)
    admitted = 0
    for _ in range(8):
        admitted += limiter.should_allow_request("bruno")
        clock.advance(86_401)
    return admitted


def admitted_under_the_hour_rule(cls):                  # row 3: the hour rule binds before the minute one
    limiter = cls((4, 60), (2, 3600), (10_000, 86_400), clock=FakeClock())
    return sum(1 for _ in range(4) if limiter.should_allow_request("chidi"))


def admitted_by_racing_threads(cls, count=20):          # row 4: all of them decide before any records
    limiter = cls((5, 60), (10_000, 3600), (10_000, 86_400), clock=FakeClock(),
                  checkpoint=threading.Barrier(count, timeout=10).wait)
    return run_threads(limiter, "dora", count)


as_given = {
    "eviction": admitted_after_the_window_rolls(RateLimiter),
    "daily quota": admitted_one_request_a_day(RateLimiter),
    "shared list": admitted_under_the_hour_rule(RateLimiter),
    "racing threads": admitted_by_racing_threads(RateLimiter),
}
assert as_given == {"eviction": 10, "daily quota": 5, "shared list": 1, "racing threads": 20}, as_given
```

```python
import time
import threading
from collections import defaultdict, deque
from functools import wraps


class FakeClock:
    """A clock a test can move by hand instead of waiting on the wall clock."""

    def __init__(self, start: float = 1_700_000_000.0):
        self.t = start

    def __call__(self) -> float:
        return self.t

    def advance(self, seconds: float) -> None:
        self.t += seconds


class RateLimiter:
    """Three tiers per user: minute_rule, hour_rule and day_rule, each a
    (max_requests, period_seconds) pair."""

    def __init__(self, minute_rule, hour_rule, day_rule, clock=time.time, checkpoint=lambda: None):
        self.minute_rule = minute_rule
        self.hour_rule = hour_rule
        self.day_rule = day_rule
        self.clock = clock
        self.checkpoint = checkpoint
        # we keep one deque of admitted timestamps per user and per rule, oldest first
        self.windows = defaultdict(lambda: {"minute": deque(), "hour": deque(), "day": deque()})
        self._lock = threading.Lock()

    def _fits(self, window: deque, now: float, max_requests: int, period: float) -> bool:
        """Prunes timestamps older than now - period from window in place and returns whether
        fewer than max_requests remain."""
        # first we evict the timestamps that no longer count, then we count the rest
        while window and now - window[0] > period:
            window.popleft()  # warning: this mutates the stored deque in place; a rebind would not
        return len(window) < max_requests  # warning: strict, this request is not in the window yet

    def should_allow_request(self, user_id):
        # warning: one lock over the check and the record
        with self._lock:
            # warning: we read the clock inside the lock, so the recorded timestamps come out non-decreasing
            now = self.clock()
            w = self.windows[user_id]  # rule name -> deque of timestamps
            # first every rule decides
            fits_minute = self._fits(w["minute"], now, *self.minute_rule)
            fits_hour = self._fits(w["hour"], now, *self.hour_rule)
            fits_day = self._fits(w["day"], now, *self.day_rule)  # warning: a window like the other two, not a total
            self.checkpoint()
            if not (fits_minute and fits_hour and fits_day):  # warning: every rule decides before any records
                return False
            # then the request is recorded against all three rules
            w["minute"].append(now)
            w["hour"].append(now)
            w["day"].append(now)
            return True


def rate_limited(limiter):
    """Stands in for a web framework's middleware: returns a 429 instead of calling the view."""
    def decorator(view):
        @wraps(view)
        def wrapped(user_id, *args, **kwargs):
            if not limiter.should_allow_request(user_id):
                return {"status": 429, "body": {"error": "rate limit exceeded"}}
            return view(user_id, *args, **kwargs)
        return wrapped
    return decorator


if __name__ == "__main__":
    limiter = RateLimiter(minute_rule=(5, 60), hour_rule=(20, 3600), day_rule=(50, 86400))

    @rate_limited(limiter)
    def post_message(user_id, text):
        return {"status": 200, "body": {"echo": text}}

    for _ in range(3):
        assert post_message("alice", "hi")["status"] == 200
    print("smoke test passed")
```

```python
from collections import Counter
import random

# ---- the same three single-threaded tests, now against the fixed class ----
assert admitted_after_the_window_rolls(RateLimiter) == 3 < as_given["eviction"]
assert admitted_one_request_a_day(RateLimiter) == 8 > as_given["daily quota"]
assert admitted_under_the_hour_rule(RateLimiter) == 2 > as_given["shared list"]

decorated = RateLimiter((2, 60), (10_000, 3600), (10_000, 86_400), clock=FakeClock())


@rate_limited(decorated)
def echo_message(user_id, text):
    return {"status": 200, "body": {"echo": text}}


assert [echo_message("ana", "hi")["status"] for _ in range(3)] == [200, 200, 429]
assert echo_message("ana", "hi")["body"] == {"error": "rate limit exceeded"}


# ---- cross-check against an independent reading of the rules: keep every admitted timestamp and
#      count by scanning, with no eviction and no per-rule bookkeeping at all ----
class NaiveLimiter:
    def __init__(self, rules, clock):
        self.rules = list(rules)
        self.clock = clock
        self.admitted = defaultdict(list)

    def should_allow_request(self, user_id):
        now = self.clock()
        times = self.admitted[user_id]
        for max_requests, period in self.rules:
            if sum(1 for t in times if now - t <= period) >= max_requests:
                return False
        times.append(now)
        return True


RULES = [(2, 3), (3, 10), (5, 30)]         # tiny caps and periods, so every rule binds often
rng = random.Random(4)
coverage = Counter()
for _ in range(400):                       # a fresh pair of limiters per episode keeps the scan cheap
    clock, naive_clock = FakeClock(), FakeClock()
    lim = RateLimiter(*RULES, clock=clock)
    naive = NaiveLimiter(RULES, naive_clock)
    for _ in range(60):
        user = rng.choice(["ana", "bruno"])
        step = rng.choice([0, 0, 1, 3, 10, 30])    # 3, 10 and 30 land exactly on a period boundary
        clock.advance(step)
        naive_clock.advance(step)
        now = clock()
        if any(now - t == period for t in naive.admitted[user] for _, period in RULES):
            coverage["exactly on a boundary"] += 1
        before = sum(len(w) for w in lim.windows[user].values())
        got, want = lim.should_allow_request(user), naive.should_allow_request(user)
        assert got == want, (user, now, got, want)
        coverage["admitted" if got else "rejected"] += 1
        if sum(len(w) for w in lim.windows[user].values()) < before + 3 * got:
            coverage["entries evicted"] += 1
assert all(coverage[k] > 200 for k in
           ("admitted", "rejected", "entries evicted", "exactly on a boundary")), coverage


# ---- bug 4: forced over-admission without the lock, exact caps with it ----
unlocked = RateLimiter((5, 60), (10_000, 3600), (10_000, 86_400), clock=FakeClock(),
                       checkpoint=threading.Barrier(20, timeout=10).wait)
unlocked._lock = contextlib.nullcontext()  # negative control: the fixed class with its lock taken away
unlocked.windows["petra"]                  # created up front, so only should_allow_request races
assert run_threads(unlocked, "petra", 20) == 20         # all 20 admitted against a cap of 5

# the same barrier would deadlock against a real lock, so the locked runs force a thread switch
# between deciding and recording instead
locked = RateLimiter((5, 60), (10_000, 3600), (10_000, 86_400), clock=FakeClock(),
                     checkpoint=lambda: time.sleep(0))
assert run_threads(locked, "petra", 200) == 5
assert [len(locked.windows["petra"][k]) for k in ("minute", "hour", "day")] == [5, 5, 5]

# several users filling several rules at once: per user 3 by the minute rule, 2 more by the hour rule,
# none while the hour window is still full, then 1 more up to the daily cap
USERS = ["ana", "bruno", "chidi", "dora"]
clock = FakeClock()
tiers = RateLimiter((3, 60), (5, 3600), (6, 86_400), clock=clock, checkpoint=lambda: time.sleep(0))
admitted, running = Counter(), 0
for advance, expected in [(0, 3), (61, 2), (61, 0), (3601, 1)]:
    clock.advance(advance)
    running += expected
    for user in USERS:
        admitted[user] += run_threads(tiers, user, 8)
    assert all(admitted[u] == running for u in USERS), (running, admitted)
assert running == 6
for user in USERS:                                   # the eviction loop only looks at the head, so the
    for window in tiers.windows[user].values():      # recorded timestamps have to be non-decreasing
        assert list(window) == sorted(window)


class _LockHeldClock:
    """Readable only while the limiter holds its lock -- no thread race needed to catch a read
    taken before it."""

    def __init__(self, limiter):
        self.limiter = limiter

    def __call__(self):
        assert self.limiter._lock.locked(), "the clock was read outside the lock"
        return 1_700_000_000.0


watched = RateLimiter((5, 60), (20, 3600), (50, 86_400))
watched.clock = _LockHeldClock(watched)
assert watched.should_allow_request("petra") is True

# and why the order matters: a window whose head is newer than its tail keeps the stale entry forever
out_of_order = deque([1_700_000_100.0, 1_700_000_000.0])
assert watched._fits(out_of_order, 1_700_000_100.0, 10, 60) is True
assert list(out_of_order) == [1_700_000_100.0, 1_700_000_000.0]   # 100 seconds stale and still there

print("all checks passed")
```

</details>

</details>
