# ModalLock 与 FairModalLock

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 · 并发，Python | ★★☆☆☆ | 困难 | SWE · MLE | concurrency, threading, fairness | 2 个部分 |
<!-- meta:end -->

## 题目

*模式*（mode）是一个字符串，表示一份共享资源在某一时刻的用途，例如一块 GPU 当前在跑 `"train"`（训练）任务还是 `"infer"`（推理）任务。`ModalLock` 用来保护这样的资源：任何时刻，所有持有这把锁的线程用的都是同一个模式；只要请求的都是这一个模式，任意多个线程可以同时持有它。如果一个线程请求的模式和当前持有的模式不同，它必须阻塞，直到当前所有持有者都释放。

下面的例子都用一个小工具 `Rig` 来描述。`Rig` 驱动一把锁，让到达和释放严格按照选定的顺序发生，不依赖 sleep 或计时：每一步都会阻塞，直到这一步对锁的效果真正能观察到为止。`Rig` 靠 `waiting_count()` 判断一次调用是真的进入了等待，还是立即获得了锁；`waiting_count()` 是当前阻塞在 `acquire()` 里的调用数，所有模式一起统计。

```python
import threading
import time


def wait_until(predicate, timeout=5.0):
    """Block until predicate() is true. The timeout only guards against a real deadlock; it plays
    no role when the lock behaves correctly, so it does not make the check timing-dependent."""
    deadline = time.monotonic() + timeout
    while not predicate():
        if time.monotonic() > deadline:
            raise AssertionError("timed out waiting for the lock to reach the expected state (deadlock?)")
        time.sleep(0.0005)


class _Waiter:
    def __init__(self, mode):
        self.mode = mode
        self.acquired = threading.Event()
        self.go_release = threading.Event()
        self.released = threading.Event()


class Rig:
    """name -> a dedicated thread that calls lock.acquire(mode) as soon as it is told to arrive,
    and lock.release(mode) as soon as it is told to release."""

    def __init__(self, lock):
        self.lock = lock
        self._w: dict[str, _Waiter] = {}

    def arrive(self, name, mode):
        """Start thread `name`, which calls acquire(mode) immediately. Returns only once that call
        has either been granted, or is genuinely parked inside acquire() -- so the caller's next
        step is guaranteed to happen strictly after this arrival, in program order."""
        w = _Waiter(mode)
        self._w[name] = w
        threading.Thread(target=self._run, args=(w,), daemon=True).start()
        wait_until(lambda: w.acquired.is_set() or self._parked(w))

    def _parked(self, w):
        # warning: count the other not-yet-granted calls BEFORE reading waiting_count(). That count can
        # only shrink meanwhile (a call woken by an earlier release may still be on its way out of
        # acquire()), so a waiting_count() above it can only come from w itself having parked.
        others = sum(1 for v in self._w.values() if v is not w and not v.acquired.is_set())
        return self.lock.waiting_count() > others

    def release(self, name):
        """Have `name` call release(mode) now. Returns once that call has returned."""
        w = self._w[name]
        w.go_release.set()
        wait_until(lambda: w.released.is_set())

    def holders(self):
        """The names whose acquire() has returned and whose release() has not."""
        return frozenset(n for n, w in self._w.items() if w.acquired.is_set() and not w.released.is_set())

    def _run(self, w):
        self.lock.acquire(w.mode)
        w.acquired.set()
        w.go_release.wait()
        self.lock.release(w.mode)
        w.released.set()
```

### Part 1 —— ModalLock

- `acquire(mode)` 一直阻塞，直到锁没有当前模式（锁空闲）或者当前模式等于 `mode`；然后把 `mode` 设为当前模式，并把调用者加入持有者集合。
- `release(mode)` 把调用者从持有者集合中移除；当前模式的最后一个持有者释放后，锁重新变为空闲。锁当前没有任何持有者，或者当前模式不是 `mode` 时，`release(mode)` 抛出 `ModeMismatchError`。这两种情况都说明，这次调用要释放的并不是它实际持有的锁。

```py
class ModalLock:
    def __init__(self) -> None: ...
    def acquire(self, mode: str) -> None: ...
    def release(self, mode: str) -> None: ...
    def waiting_count(self) -> int: ...
```

例如，新建一把 `ModalLock`，用线程 `a, b, c, d` 依次做下面六步：

1. `a` 请求 `"train"`，立即获得锁；
2. `b` 请求 `"train"`，加入 `a`；
3. `c` 请求 `"infer"`，因为 `"train"` 正被持有，所以阻塞；
4. `a` 释放，`b` 仍持有 `"train"`，所以 `c` 继续阻塞；
5. `b` 释放，`"train"` 的持有者归零，`c` 以 `"infer"` 模式获得锁；
6. `d` 请求 `"infer"`，加入 `c`。

这六步之后的持有者集合依次是 `{a}`、`{a, b}`、`{a, b}`、`{b}`、`{c}`、`{c, d}`。

### Part 2 —— FairModalLock

`ModalLock` 可能让一个模式永远饿死：只要在当前模式的最后一个持有者释放之前，总有新的同模式持有者加入，锁就永远不会空闲，等待其他模式的线程也就永远轮不到。`FairModalLock` 按请求到达的先后顺序把锁交给各个模式，具体规则如下。

每次调用 `acquire(mode)` 都会加入一个*批次*（batch）。批次是连续到达的一串同模式请求，它们一起被服务。

- 所有批次排在同一个先进先出的队列里，最早的在最前面；当前持有锁的批次一直留在队头。
- 如果*队尾*的批次请求的正是 `mode`，调用就加入这个批次，即使它就是当前持有锁的批次；否则，调用在队尾新建一个批次。
- 批次一到达*队头*就被服务，也就是它的每个成员都成为持有者；加入队头批次的调用立即成为持有者。
- 曾经加入队头批次的成员全部释放后，这个批次离开队列，接着服务下一个批次（如果有）。

因此，锁空闲时 `acquire(mode)` 立即返回；锁正以 `mode` 被持有、并且持有者后面没有排队的批次时，也立即返回。但只要已经有其他模式的请求在等待，新的 `acquire(mode)` 就要排在它后面，即使 `mode` 正是当前持有的模式。`release(mode)` 抛出 `ModeMismatchError` 的条件和 `ModalLock.release` 相同：锁当前没有任何持有者，或者持有者用的不是 `mode`。

```py
class FairModalLock:
    def __init__(self) -> None: ...
    def acquire(self, mode: str) -> None: ...
    def release(self, mode: str) -> None: ...
    def waiting_count(self) -> int: ...
```

下面前三个场景只用到两种模式。“到达”之后的每一列都发生在它前面所有列之后；最后一列按运行顺序列出各个批次，每个批次写成一起持有锁的名字集合。

| 场景 | 到达（名字:模式） | 释放顺序 | 批次 |
| --- | --- | --- | --- |
| 基本公平性 | a:train, b:infer, c:train | a, b, c | `{a}`、`{b}`、`{c}` |
| 交错到达 | a:train, b:infer, c:train, d:infer, e:train | a, b, c, d, e | `{a}`、`{b}`、`{c}`、`{d}`、`{e}` |
| 同模式扎堆 | a:train，然后 b:infer, c:infer, d:infer | a，然后 b, c, d | `{a}`、`{b, c, d}` |

在“基本公平性”这一行，`c` 请求的模式和 `a` 相同，但不能加入 `a` 正在运行的批次，因为 `b` 已经排在这个批次后面；`c` 只能排在 `b` 后面，等轮到自己。在“同模式扎堆”这一行，`"train"` 被持有期间，三个 `"infer"` 请求都在排队；`a` 一释放，三个请求同时成为持有者。

第三种模式能让“不能插队”这条规则在同一种模式同时位于队列两端时体现出来。新建一把 `FairModalLock`，然后依次执行下面各步：

1. `a` 请求 `"train"`，获得锁；
2. `b` 请求 `"infer"`，排队；
3. `c` 请求 `"export"`，排队；
4. `d` 请求 `"infer"`，排队：这时队尾是 `c` 的 `"export"` 批次，所以 `d` 不能加入 `b`；
5. `a` 释放，`b` 的批次开始运行，持有者是 `{b}`；
6. `e` 请求 `"infer"`：这时队尾是 `d` 的批次，所以 `e` 加入 `d`，而不是 `b`；
7. `b` 释放，`c` 的批次开始运行，持有者是 `{c}`；
8. `c` 释放，`d` 的批次连同 `e` 一起运行，持有者是 `{d, e}`；
9. `d` 和 `e` 释放。

批次的运行顺序是 `{a}`、`{b}`、`{c}`、`{d, e}`。

## 参考解答

<details>
<summary>展开参考解答</summary>

有两点值得和面试官确认。第一，`acquire` 是否需要支持超时，或者支持取消一次还没结束的等待；这里假设不需要，以保持接口精简。第二，模式字符串除了判断是否相等之外，还有没有别的含义；这里假设没有，模式之间只用 `==` 比较。

### Part 1

用一个 `Condition` 保护三个值：当前模式、持有者数量，以及停在 `wait()` 里的调用数。`waiting_count()` 返回的就是最后这个值。在观察者看来，一次调用从进入 `wait()` 时开始计入，到获得锁时为止。不阻塞就获得锁的调用会把计数先加一再减一，中间一直没有释放 `Condition` 的锁，所以外部观察者看不到这个值发生过变化。

```python
import threading
from collections import deque


class ModeMismatchError(RuntimeError):
    """release(mode) does not match a reservation this call actually holds."""


class ModalLock:
    # one Condition guards three fields: the current mode, the number of holders, the number of parked calls
    # a call granted without blocking counts itself in and out of n_waiting without ever releasing
    # the condition's lock in between, so no observer sees it counted

    def __init__(self) -> None:
        self._cond = threading.Condition()
        self._mode = None  # current mode, or None when idle
        self._n_holders = 0
        self._n_waiting = 0  # calls parked in wait(), across every mode

    def acquire(self, mode: str) -> None:
        with self._cond:
            self._n_waiting += 1
            try:
                # warning: while, not if; notify_all() wakes the parked calls of every mode at once,
                # and by the time this one gets back in, another may already hold the lock in its mode
                while self._mode is not None and self._mode != mode:
                    self._cond.wait()
            finally:
                self._n_waiting -= 1
            self._mode = mode
            self._n_holders += 1

    def release(self, mode: str) -> None:
        with self._cond:
            # warning: we check before any state is touched, so a bad call leaves nothing to undo;
            # the with block still releases the underlying mutex on the way out either way
            if self._n_holders == 0 or self._mode != mode:
                raise ModeMismatchError(mode)
            self._n_holders -= 1
            if self._n_holders == 0:  # the last holder of the mode leaves, the lock is idle
                self._mode = None
                # warning: notify_all, not notify; notify() wakes one call, and the others parked
                # for that same mode would stay asleep instead of joining it
                self._cond.notify_all()

    def waiting_count(self) -> int:
        with self._cond:
            return self._n_waiting
```

只要当前模式一直没有完全排空，`ModalLock` 就会让另一个模式饿死。用 `Rig` 重现这一点完全不靠运气：先让一个 `"infer"` 请求到达并进入等待；然后反复让新的 `"train"` 请求在上一个 `"train"` 持有者释放*之前*到达。这样 `_n_holders` 永远不会归零，也就永远没有人调用 `notify_all()`，等待中的 `"infer"` 调用根本不可能醒来。

```python
lock = ModalLock()
rig = Rig(lock)
rig.arrive('w0', 'train')
rig.arrive('starved', 'infer')
wait_until(lambda: lock.waiting_count() == 1)
for i in range(1, 8):
    rig.arrive(f'w{i}', 'train')      # joins the still-current 'train' mode at once
    rig.release(f'w{i - 1}')          # 'train' loses a holder but never empties
    wait_until(lambda: rig.holders() == frozenset({f'w{i}'}))
    assert lock.waiting_count() == 1  # 'starved' is still parked
rig.release('w7')
wait_until(lambda: rig.holders() == frozenset({'starved'}))   # only now does it get a turn
rig.release('starved')
```

### Part 2

`_Batch` 记录队列里的一项：它的模式、还有多少调用在其中等待，以及有多少成员正持有锁。`acquire` 只看*队尾*的那个批次，来决定要不要加入它。如果改成检查“队列里任何位置有没有这个模式的批次”，那么运行中的批次后面已经有别的请求在排队时，同模式的后来者就会插到它们前面，破坏公平性。调用在自己的批次到达队头（`_queue[0] is batch`）的那一刻获得锁。这一个条件已经覆盖了两种情形：一是锁空闲，空队列里刚追加的批次自然就在队头；二是加入正在运行的批次，这个批次在活跃期间一直在下标 0。所以不需要再单独写一条快速路径。`release` 只在队头批次的两个计数都为零时才把它移出队列：批次到达队头时被唤醒的成员，可能还没有重新拿到 `Condition` 的锁（此时 `n_active == 0` 而 `n_waiting > 0`）；这时移走批次，这个成员就会一直等一个已经不在队列里的批次。如果这里用 `notify()` 代替 `notify_all()`，那么只要某个批次到达队头时有两个或更多成员在等待，锁就会卡死：`notify()` 只唤醒其中一个；这个成员释放后，批次的 `n_active == 0` 但 `n_waiting > 0`，所以不会被移出队列，也不会再有人调用 `notify`。其余成员和排在后面的所有批次都会永远等下去。

```python
class _Batch:
    __slots__ = ("mode", "n_waiting", "n_active")

    def __init__(self, mode: str):
        self.mode = mode
        self.n_waiting = 0  # calls blocked in acquire(), not yet granted
        self.n_active = 0  # calls granted from this batch, not yet released


class FairModalLock:
    def __init__(self) -> None:
        self._cond = threading.Condition()
        self._queue: deque[_Batch] = deque()  # index 0 is served first (or already running)

    def acquire(self, mode: str) -> None:
        with self._cond:
            # first we join the last batch if it asks for our mode, else we start a new batch
            # warning: only the tail is checked, an older same-mode batch is off limits
            if self._queue and self._queue[-1].mode == mode:
                batch = self._queue[-1]
            else:
                batch = _Batch(mode)
                self._queue.append(batch)
            # then we wait until our batch is at the front, which also covers an idle lock and the running batch
            batch.n_waiting += 1
            while self._queue[0] is not batch:  # warning: while, not if, see ModalLock.acquire
                self._cond.wait()
            batch.n_waiting -= 1
            batch.n_active += 1

    def release(self, mode: str) -> None:
        with self._cond:
            batch = self._queue[0] if self._queue else None
            if batch is None or batch.mode != mode or batch.n_active == 0:
                raise ModeMismatchError(mode)
            batch.n_active -= 1
            # warning: n_waiting too, a member woken when its batch reached the front may not be back yet
            if batch.n_active == 0 and batch.n_waiting == 0:
                self._queue.popleft()
                self._cond.notify_all()  # warning: notify() wakes one member, the rest of the next batch would hang

    def waiting_count(self) -> int:
        with self._cond:
            return sum(batch.n_waiting for batch in self._queue)
```

一个批次进入队列后，排在它前面的批次都已经不是队尾，所以都不会再有新成员加入：这些批次的成员都是固定的、有限的。因此，只要每个持有者最终都会调用 `release`（这是唯一需要的假设），队头批次就一定会排空并被移出，接着是下一个。于是每个批次都会在有限个批次之后到达队头，没有哪个模式会被永远挡在外面。`ModalLock` 正好相反：在那里，正是一个批次自己的成员源源不断地加入，才让*另一个*批次一直等下去。

### 追问

- 读写锁是它的特例：模式固定为 `"read"` 和 `"write"` 两种，并且多一条规则，`"write"` 批次的成员永远不能超过一个。
- 要支持 `acquire(mode, timeout)`，超时的调用必须在返回前把自己从所在的批次里移除（无论这个批次是它加入的，还是它自己新建、只有它一个成员的），而不能只是放弃 `wait()` 了事。
- `asyncio` 版本把 `Condition.wait()` 换成 `await condition.wait()`；事件循环是单线程的，所以相邻两个 `await` 之间的状态改变天然是原子的。
- 跨进程时 `threading.Condition` 就不够用了，因为它只存在于一个进程的内存里。这时需要别的东西承担同样的角色：把模式和队列放在共享内存里的 `multiprocessing.Condition`，或者数据库行锁之类的外部协调者。
- 如果按优先级而不是严格的到达顺序服务各个模式，低优先级的模式又会面临饿死，除非再配合老化（aging）机制。这和 `ModalLock` 本身所做的取舍是一样的。

<details>
<summary>验证代码（可运行）</summary>

```python
import random
from collections import Counter


def expected_holders(events):
    """Recomputes, after each event, which names the fairness rule says should be holding the
    lock -- from the rule text alone, with its own batch bookkeeping, never calling FairModalLock."""
    queue = []  # list of [mode, set(names)], oldest batch first
    results = []
    for kind, *rest in events:
        if kind == 'arrive':
            name, mode = rest
            if queue and queue[-1][0] == mode:
                queue[-1][1].add(name)
            else:
                queue.append([mode, {name}])
        else:
            (name,) = rest
            for _, members in queue:
                members.discard(name)
        while queue and not queue[0][1]:
            queue.pop(0)
        results.append(frozenset(queue[0][1]) if queue else frozenset())
    return results


def run_scenario(rig, steps):
    """steps: list of ('arrive', name, mode, expected) | ('release', name, expected)."""
    for step in steps:
        if step[0] == 'arrive':
            _, name, mode, expected = step
            rig.arrive(name, mode)
        else:
            _, name, expected = step
            rig.release(name)
        if expected is not None:
            wait_until(lambda: rig.holders() == expected)
            assert rig.holders() == expected, (step, rig.holders(), expected)
    return rig


# --- the five scenarios given in the statement, plus a ModalLock burst ---
run_scenario(Rig(ModalLock()), [
    ('arrive', 'a', 'train', frozenset({'a'})),
    ('arrive', 'b', 'train', frozenset({'a', 'b'})),
    ('arrive', 'c', 'infer', frozenset({'a', 'b'})),
    ('release', 'a', frozenset({'b'})),
    ('release', 'b', frozenset({'c'})),
    ('arrive', 'd', 'infer', frozenset({'c', 'd'})),
    ('release', 'c', frozenset({'d'})),
    ('release', 'd', frozenset()),
])

run_scenario(Rig(ModalLock()), [
    ('arrive', 'a', 'train', frozenset({'a'})),
    ('arrive', 'b', 'infer', frozenset({'a'})), ('arrive', 'c', 'infer', frozenset({'a'})),
    ('release', 'a', frozenset({'b', 'c'})),     # both parked 'infer' callers must be woken
    ('release', 'b', frozenset({'c'})), ('release', 'c', frozenset()),
])

run_scenario(Rig(FairModalLock()), [
    ('arrive', 'a', 'train', frozenset({'a'})),
    ('arrive', 'b', 'infer', frozenset({'a'})),
    ('arrive', 'c', 'train', frozenset({'a'})),
    ('release', 'a', frozenset({'b'})),
    ('release', 'b', frozenset({'c'})),
    ('release', 'c', frozenset()),
])

run_scenario(Rig(FairModalLock()), [
    ('arrive', 'a', 'train', frozenset({'a'})), ('arrive', 'b', 'infer', frozenset({'a'})),
    ('arrive', 'c', 'train', frozenset({'a'})), ('arrive', 'd', 'infer', frozenset({'a'})),
    ('arrive', 'e', 'train', frozenset({'a'})),
    ('release', 'a', frozenset({'b'})), ('release', 'b', frozenset({'c'})),
    ('release', 'c', frozenset({'d'})), ('release', 'd', frozenset({'e'})),
    ('release', 'e', frozenset()),
])

burst_rig = Rig(FairModalLock())
run_scenario(burst_rig, [
    ('arrive', 'a', 'train', frozenset({'a'})),
    ('arrive', 'b', 'infer', frozenset({'a'})), ('arrive', 'c', 'infer', frozenset({'a'})),
    ('arrive', 'd', 'infer', frozenset({'a'})),
])
assert burst_rig.lock.waiting_count() == 3
run_scenario(burst_rig, [('release', 'a', frozenset({'b', 'c', 'd'}))])
assert burst_rig.lock.waiting_count() == 0
for n in ('b', 'c', 'd'):
    run_scenario(burst_rig, [('release', n, None)])

run_scenario(Rig(FairModalLock()), [
    ('arrive', 'a', 'train', frozenset({'a'})), ('arrive', 'b', 'infer', frozenset({'a'})),
    ('arrive', 'c', 'export', frozenset({'a'})), ('arrive', 'd', 'infer', frozenset({'a'})),
    ('release', 'a', frozenset({'b'})),
    ('arrive', 'e', 'infer', frozenset({'b'})),
    ('release', 'b', frozenset({'c'})), ('release', 'c', frozenset({'d', 'e'})),
    ('release', 'd', frozenset({'e'})), ('release', 'e', frozenset()),
])

for err_lock in (ModalLock(), FairModalLock()):
    try:
        err_lock.release('train')
        raise AssertionError("expected ModeMismatchError")
    except ModeMismatchError:
        pass
    rig = Rig(err_lock)
    rig.arrive('x', 'train')
    try:
        err_lock.release('infer')
        raise AssertionError("expected ModeMismatchError")
    except ModeMismatchError:
        pass
    rig.release('x')

# --- randomized: independent recomputation of the fairness rule against many scripted runs ---
def random_fairness_trial(seed, cover, n_events=40):
    rng = random.Random(seed)
    lock = FairModalLock()
    rig = Rig(lock)
    modes = ["train", "infer", "export"]
    names = [f"t{i}" for i in range(16)]
    rng.shuffle(names)
    events, mode_of, next_idx = [], {}, 0

    def step():
        nonlocal next_idx
        holders_now = rig.holders()
        if next_idx < len(names) and (not holders_now or rng.random() < 0.55):
            name, mode = names[next_idx], rng.choice(modes)
            next_idx += 1
            mode_of[name] = mode
            rig.arrive(name, mode)
            events.append(('arrive', name, mode))
        elif holders_now:
            name = rng.choice(sorted(holders_now))
            rig.release(name)
            events.append(('release', name))
        else:
            return      # every name has already arrived and released
        # warning: settle after EVERY event, arrive or release -- skipping this after a release would
        # let the next step() read a holder set that has not caught up with a just-freed batch yet
        expected = expected_holders(events)[-1]
        wait_until(lambda: rig.holders() == expected)
        assert rig.holders() == expected, (seed, events, rig.holders(), expected)
        if events[-1][0] == 'arrive' and holders_now and mode_of[min(holders_now)] == mode:
            cover['joined the running batch' if name in expected else 'held mode, still queued'] += 1
        elif events[-1][0] == 'release' and len(expected - holders_now) >= 2:
            cover['2+ entered together'] += 1

    for _ in range(n_events):
        step()
    while rig.holders() or next_idx < len(names) or lock.waiting_count():
        step()
    return len(events)


cover = Counter()
total = sum(random_fairness_trial(seed, cover) for seed in range(150))
assert total > 3000 and len(cover) == 3 and min(cover.values()) >= 100, (total, cover)

# --- randomized stress test under real, uncontrolled concurrency ---
def stress(lock_factory, n_threads, n_rounds, require_progress, seed):
    modes = ["train", "infer", "export"]
    lock = lock_factory()
    held: dict[int, str] = {}
    book = threading.Lock()
    done = [False] * n_threads
    violations = []     # warning: threads only record; an assert inside a thread would just end that
    stop = threading.Event()    # thread and never fail the check -- the main thread asserts below

    def worker(idx):
        local_rng = random.Random(f"{seed}:{idx}")
        for _ in range(n_rounds):
            mode = local_rng.choice(modes)
            lock.acquire(mode)
            with book:
                held[idx] = mode
                if len(set(held.values())) > 1:                    # checked right at join time
                    violations.append(dict(held))
            if local_rng.random() < 0.5:
                time.sleep(0)                                      # yield, no timing assumption
            else:
                time.sleep(local_rng.uniform(0, 0.0008))
            with book:
                del held[idx]
            lock.release(mode)
        done[idx] = True

    def observer():                          # independent watcher, outside the worker's own logic
        while not stop.is_set():
            with book:
                if len(set(held.values())) > 1:
                    violations.append(dict(held))
            time.sleep(0.0003)

    threads = [threading.Thread(target=worker, args=(i,), daemon=True) for i in range(n_threads)]
    obs = threading.Thread(target=observer, daemon=True)
    for t in threads:
        t.start()
    obs.start()
    deadline = time.monotonic() + 15.0
    for t in threads:
        t.join(timeout=max(0.0, deadline - time.monotonic()))
    stop.set()
    assert not violations, violations[:3]
    if require_progress:
        assert all(done), "some thread never completed within the timeout"


for seed in range(10):
    stress(ModalLock, n_threads=16, n_rounds=30, require_progress=False, seed=seed)
    stress(FairModalLock, n_threads=16, n_rounds=30, require_progress=True, seed=seed)

print("all checks passed")
```

</details>

</details>
