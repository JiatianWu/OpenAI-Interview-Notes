# 限流器找 bug

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 调试 · Python | ★☆☆☆☆ | 中等 | SWE · Infra Eng | debugging, concurrency, sliding-window, testing | 4 个 bug | 现场面 |
<!-- meta:end -->

## 题目

下面这个类本该按三档规则限制每个用户的请求量。一条*规则*（rule）是一个 `(max_requests, period_seconds)` 二元组。如果这个用户已放行的请求中，仍计入这条规则的不到 `max_requests` 条，新请求就满足这条规则。在时刻 `t` 放行的请求，只要 `now - t <= period_seconds` 就一直计入，之后不再计入。请求要同时满足三条规则才会被放行；放行的请求随即记入全部三条规则，被拒绝的请求不记入任何规则。同一个用户的两次调用在不同线程上运行时，结果必须和两次调用一前一后运行时一样。

`rate_limited` 是一个装饰器，在这里充当 web 框架的中间件：它包装一个视图函数，请求被拒绝时不调用视图，而是返回 `429` 响应。`clock` 是一个不带参数的可调用对象，返回以秒为单位的当前时间，这样测试可以手动把时间往前拨，不必真的等时间流逝。`_within_window` 做出判断之后、记录任何东西之前，会调用一次 `checkpoint`。除非测试替换了 `checkpoint`，否则它什么也不做，所以测试可以用它把几个线程正好拦在这一步。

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

### 找出并修复四个 bug

`RateLimiter` 的行为和上面的描述不符：它有四个 bug，都在这个类内部。`test_allows_requests_under_the_limit` 能通过，只是因为三次请求离三档规则的上限都还很远；它说明不了这个限流器到底有没有在限流。找出每个 bug，并为它写一个测试：这个测试在上面这份代码上失败，修好这个 bug 之后通过。还要说明这个 bug 让限流器的行为出了什么问题，以及为什么。保留这个类的对外接口（构造函数的参数、`should_allow_request` 和装饰器），不要换成你自己设计的限流器。假设你一宣布某个 bug 已经修好，就会不断有新的测试用例从别的角度检验它。

## 参考解答

<details>
<summary>展开参考解答</summary>

先运行这个 smoke test，确认题目只给了这一个测试。然后在改动任何代码之前，逐行读 `_within_window` 和 `should_allow_request`：四个 bug 只看代码就都能发现，不需要运行任何东西。下面的测试既不等真实时间流逝，也不靠碰巧出现的线程交错：`FakeClock` 把时间变成测试可以手动往前拨的数，`checkpoint` 把线程拦在“已经做出判断、还没有记录”的那一刻。有了这两个钩子，每个测试每次运行都得到同样的结果，所以修好 bug 之后，这些测试仍然值得保留。

### 四个 bug

表格每一行是一个测试，只用公开接口编写，所以同一个测试在修复前后都能运行。“给定的类”这一列，是原样运行这个类实测得到的结果。

| 测试 | 给定的类 | 指向 |
| --- | --- | --- |
| 每 60 秒最多 3 次：先用满额度，等窗口过期，再在同一时刻发 10 次；最多只能放行 3 次 | 10 次全部放行 | bug 1，淘汰逻辑 |
| 每天最多 5 次：每隔一整天发一次，共 8 天；8 次都应放行 | 放行 5 次，之后都被拦住 | bug 2，每日计数器 |
| 每分钟最多 4 次、每小时最多 2 次：在同一时刻发 4 次；应放行 2 次 | 只放行 1 次 | bug 3，共享的列表 |
| 每分钟最多 5 次：让 20 个线程都判断完之后，才有线程开始记录；最多只能放行 5 次 | 20 个全部放行 | bug 4，没有加锁 |

没有哪一行会掩盖另一行：每个测试都因为自己的原因而失败。不过代码不像表格这样能截然分开：bug 1 和 bug 3 是对同样两行代码的两种解读；而且正是因为检查和记录写在同一个函数里，切片丢掉的才不只是淘汰，还有记录。

**Bug 1：`_within_window` 淘汰循环里的切片。** `timestamps` 一开始绑定的就是 `self.recent[user_id]` 里存的那个列表。切片 `timestamps[1:]` 会新建一个去掉第一项的*新*列表，并把局部变量 `timestamps` 重新绑定到这个新列表上，而 `self.recent[user_id]` 仍然指向原来那个没被改动的列表。这有两个后果。第一，无论过去多久，存储的列表都不会少一项，只会越来越长。第二，只要循环执行过至少一次，两行之后的 `timestamps.append(now)` 就会加到这份私有副本上。所以一条规则只要有过期记录需要清理，就再也不记录任何请求：存储的列表从此不再变化，这条规则每次都拿这个列表的副本做判断，于是从第一次有记录过期开始，它放行所有请求。表格第一行就是这样：上限是 3 次，10 次请求全部放行。修复的关键是让做淘汰的那一行作用到存储的对象本身。时间戳用哪种容器存是另一个问题；选 `deque` 是为了降低淘汰的代价，而不是为了正确性。

```py
while window and now - window[0] > period:
    window.popleft()                   # warning: mutates the stored deque in place; a rebind would not
```

**Bug 2：`should_allow_request` 里的 `self.day_count[user_id] += 1`。** 没有任何代码会减小 `day_count` 或把它清零，所以它存的是这个用户迄今为止被放行的全部请求数。这个检查拿累计总数和固定上限比较，而不是统计最近 `day_rule` 秒内的请求数。这样的检查只会从通过变成不通过，再也变不回来。表格第二行的用户每隔一整天才发一次请求，在 86,400 秒的窗口里从来不会有超过一条记录，可他从第 6 次请求起还是被拦住了，不管两次请求之间隔多久都一样。每日这一档也需要像另外两档一样，存时间戳、按窗口计算。

```py
fits_day = self._fits(w["day"], now, *self.day_rule)  # warning: a window like the other two, not a total
```

**Bug 3：两条带窗口的规则共用 `self.recent[user_id]` 这一个列表，而每次调用 `_within_window` 时，只要自己这条规则通过，就立刻往列表里追加一条。** 在共享的存储上逐条规则地先检查、再记录，会出两个错。第一，一次放行的请求被记了两次（分钟检查记一次，小时检查记一次），所以两条规则的额度都会比设定的快一倍左右耗尽。第二个错更糟：小时检查读列表时，分钟检查的追加已经发生了；如果小时检查随后拒绝这次请求，这次追加也不会撤销，被拒绝的请求照样花掉了用户的额度。取 `minute_rule=(4, 60)` 和 `hour_rule=(2, 3600)`，就是表格第三行：第一次请求被放行，并且记了两次。第二次请求本该还能放行，因为到目前为止真正成功的只有一次，而小时上限是 2；可它被一个列表挡了回去，这个列表在这同一次调用里已经被推到了长度 3。把一次调用拆成判断阶段和记录阶段，就能同时修好这两个错：每条规则用自己的存储，一条规则的记录就不会算到另一条规则头上；三条规则都同意之后才记录，被拒绝的请求就什么也不会留下。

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

**Bug 4：没有任何机制防止两个线程互相干扰。** 读取 `len(timestamps)`、做判断、追加记录是三个独立的步骤，所以两个线程可能在任何一方追加之前，都读到低于上限的计数，结果两个都被放行，而名额只有一个。把 `checkpoint` 换成 `threading.Barrier`，这种情况就从碰运气变成必然：20 个线程全部判断完之后，才有线程开始记录。结果上限是 5，20 个请求却全部放行。修复方法是用一把锁包住整个先检查、再记录的过程，并且在锁里读时钟。如果两个线程在拿锁之前读时钟，记下的时间戳就可能顺序颠倒；而淘汰循环只看窗口最前面的一条，所以顺序颠倒的记录永远不会被清掉。并发的正确性不能靠一次碰巧正确的运行来证明，所以验证代码从正反两面检查：去掉锁、保留屏障时，强制触发超额放行，证明这个测试确实能失败；把锁装回去之后，几百个线程争抢同一个上限，放行的数量正好等于上限。

```py
with self._lock:                                      # warning: one lock over the check and the record
    now = self.clock()                                # warning: read inside the lock, so the recorded
    w = self.windows[user_id]                         #       timestamps come out non-decreasing
```

四个 bug 都修好之后，每条规则各有一个存时间戳的 deque，过期的记录直接从这个 deque 里清掉；三条规则都判断完，才会有规则开始记录；整个判断过程都在同一把锁里完成。

### 追问

- `deque` 的 `popleft()` 是 $O(1)$。在普通列表上做同样的淘汰要写成 `del timestamps[:i]`，代价是 $O(n)$，n 是淘汰后留下的记录数，因为这些记录都要整体往前挪。
- 在一把锁下完成三条规则的检查，会让所有用户的所有请求都串行执行，而不只是同一个用户的请求。每个用户（或每个用户分片）各用一把锁，就能让互不相关的用户的请求并发通过。
- 系统时钟被校正时，`time.time` 可能往回跳，窗口里的时间戳就会乱序，和在锁外读时钟的后果一样。限流器只测量经过的时间，所以默认用 `time.monotonic` 更稳妥。
- 没有代码会把用户从 `self.windows` 里删掉，所以它会随出现过的不同用户数一直增长。一个用户的三个 deque 都空了之后，就可以删掉这个用户的条目，但这需要另外加一轮清扫或一个 LRU。
- 分布式部署时，这份状态根本不能放在单个进程的内存里。通常的做法是把滑动窗口移到 Redis 这类存储里，并把“检查并记录”这一步写成一个原子脚本，因为两台应用服务器就相当于又多了两个线程，会撞上同一个竞态 bug。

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
