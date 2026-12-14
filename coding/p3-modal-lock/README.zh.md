# ModalLock 与 FairModalLock

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 · 并发，Python | ★★☆☆☆ | 困难 | SWE · MLE | concurrency, threading, fairness | 2 个部分 |
<!-- meta:end -->

## 题目

*模式*（mode）是一个字符串，用来标识共享资源在某一时刻的使用方式，例如一块 GPU 当前运行的是 `"train"`（训练）任务还是 `"infer"`（推理）任务。`ModalLock` 用来保护这类共享资源：在任意时刻，所有持锁线程使用的必然是同一种模式；只要请求的模式与当前持锁模式一致，任意数量的线程都可以同时持有该锁。若某个线程请求的模式与当前持有的模式不同，该线程必须阻塞，直到当前所有持有者全部释放锁。

下面的示例均借助一个小工具 `Rig` 来描述。`Rig` 可以精确驱动一把锁按指定顺序执行到达与释放操作，完全不依赖 `sleep` 或时序假设：每一步都会阻塞等待，直到该操作对锁状态产生可观测的效果为止。`Rig` 通过 `waiting_count()` 判断一次 `acquire()` 调用是真正阻塞挂起（parked）在锁内，还是已立即获锁；`waiting_count()` 返回当前阻塞在 `acquire()` 中的总调用数（跨所有模式统计）。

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

<details>
<summary>English Original</summary>

A *mode* is a string that names how a shared resource is being used at a given moment -- for example,
whether a GPU is currently running `"train"` jobs or `"infer"` jobs. `ModalLock` protects such a
resource: at any instant, every thread holding the lock is using the same mode, and any number of
threads may hold it together as long as they all ask for that one mode. A thread that asks for a
different mode than the one currently held must block until every current holder has released.

The examples below are given in terms of a small tool, `Rig`, that drives a lock through an exact,
chosen sequence of arrivals and releases without depending on sleeps or timing: every step blocks until
its effect on the lock is actually visible, using `waiting_count()` -- the number of `acquire()` calls
currently blocked, across every mode -- as the signal that a call has genuinely parked rather than been
granted immediately.

</details>

### Part 1 —— ModalLock

- `acquire(mode)`：持续阻塞，直到锁处于空闲状态（无当前模式）或当前模式等于 `mode`；随后将 `mode` 设为当前模式，并将调用线程加入持有者集合。
- `release(mode)`：将调用线程从持有者集合中移除；当当前模式的最后一位持有者释放后，锁恢复为空闲状态。若锁当前没有任何持有者，或当前模式不等于 `mode`，则抛出 `ModeMismatchError`——这两种情况都说明本次释放调用并不对应任何实际持有的锁占用。

```py
class ModalLock:
    def __init__(self) -> None: ...
    def acquire(self, mode: str) -> None: ...
    def release(self, mode: str) -> None: ...
    def waiting_count(self) -> int: ...
```

例如，新建一把 `ModalLock`，用线程 `a, b, c, d` 依次执行以下六步：

1. `a` 请求 `"train"`，立即获得锁；
2. `b` 请求 `"train"`，加入 `a` 共同持锁；
3. `c` 请求 `"infer"`，因 `"train"` 正被持有而阻塞；
4. `a` 释放，`b` 仍持有 `"train"`，`c` 继续阻塞；
5. `b` 释放，`"train"` 持有者清零，`c` 以 `"infer"` 模式获得锁；
6. `d` 请求 `"infer"`，加入 `c` 共同持锁。

这六步结束后的持有者集合依次为 `{a}`、`{a, b}`、`{a, b}`、`{b}`、`{c}`、`{c, d}`。

<details>
<summary>English Original</summary>

`acquire(mode)` blocks until the lock's current mode is either absent (the lock is idle) or equal to
`mode`, then makes `mode` the current mode and adds the caller to the set of holders. `release(mode)`
removes the caller from that set; once the last holder of the current mode releases, the lock becomes
idle again. `release(mode)` raises `ModeMismatchError` when the lock currently has no holders at all, or
when its current mode is not `mode` -- both mean this call does not correspond to any reservation it
actually holds.

Example, with a fresh `ModalLock` and threads `a, b, c, d`: `a` requests `"train"` (granted at once);
`b` requests `"train"` (joins `a`); `c` requests `"infer"` (blocks, `"train"` is held); `a` releases
(`b` still holds `"train"`, so `c` keeps blocking); `b` releases (`"train"` drains to zero, `c` is
granted `"infer"`); `d` requests `"infer"` (joins `c`). The holder set after each of these six steps is,
in order: `{a}`, `{a, b}`, `{a, b}`, `{b}`, `{c}`, `{c, d}`.

</details>

### Part 2 —— FairModalLock

`ModalLock` 可能导致某个模式永久*饥饿*（starvation）：只要在当前模式的最后一位持有者释放之前，持续有新的同模式持有者加入，锁就永远不会变为空闲，等待其他模式的线程便永远无法轮到。`FairModalLock` 按请求到达的先后顺序为各个模式授锁，具体规则如下。

每次调用 `acquire(mode)` 都会加入一个*批次*（batch）——即连续到达、会被一起服务的一串同模式请求：

- 所有批次排在同一个先进先出（FIFO）队列中，最早到达的在队头；当前持有锁的批次一直保留在队头。
- 若*队尾*批次请求的正是 `mode`，则本次调用加入该批次（即使该批次正是当前持有锁的队头批次）；否则，本次调用在队尾新建一个 `mode` 批次。
- 批次一旦到达*队头*即获得服务，其所有成员同时成为持有者；直接加入队头批次的调用也会立即成为持有者。
- 当曾经加入队头批次的所有成员全部释放后，该批次离开队列，随即服务下一个批次（若存在）。

因此，锁空闲时 `acquire(mode)` 立即返回；锁正处于 `mode` 且队头批次后面没有其他排队批次时，也立即返回。但只要已有其他模式的请求在排队，新的 `acquire(mode)` 就必须排在其他模式的请求之后，即使 `mode` 正是当前持有的模式。`release(mode)` 抛出 `ModeMismatchError` 的条件与 `ModalLock.release` 相同：锁当前无任何持有者，或当前持有者使用的不是 `mode`。

```py
class FairModalLock:
    def __init__(self) -> None: ...
    def acquire(self, mode: str) -> None: ...
    def release(self, mode: str) -> None: ...
    def waiting_count(self) -> int: ...
```

下面前三个场景只涉及两种模式；“到达”之后的每一列操作均发生在前一列全部完成之后；最后一列按运行顺序列出各个批次（每个批次写作同时持锁的线程名集合）。

| 场景 | 到达顺序（线程名:模式） | 释放顺序 | 获锁批次顺序 |
| --- | --- | --- | --- |
| 基本公平性 | a:train, b:infer, c:train | a, b, c | `{a}`、`{b}`、`{c}` |
| 交错到达 | a:train, b:infer, c:train, d:infer, e:train | a, b, c, d, e | `{a}`、`{b}`、`{c}`、`{d}`、`{e}` |
| 同模式扎堆 | a:train，然后 b:infer, c:infer, d:infer | a，然后 b, c, d | `{a}`、`{b, c, d}` |

在“基本公平性”场景中，`c` 请求的模式虽与 `a` 相同，但不能加入 `a` 正在运行的批次，因为 `b` 已排在其后；`c` 必须排在 `b` 之后等待。在“同模式扎堆”场景中，`"train"` 被持有期间，三个 `"infer"` 请求一同排队；`a` 一旦释放，三者同时成为持有者。

引入第三种模式后，当同一种模式同时出现在队列两端时，“禁止插队”规则会更加直观。新建一把 `FairModalLock`，依次执行以下步骤：

1. `a` 请求 `"train"`，立即获得锁；
2. `b` 请求 `"infer"`，排队；
3. `c` 请求 `"export"`，排队；
4. `d` 请求 `"infer"`，排队：此时队尾是 `c` 的 `"export"` 批次，因此 `d` 不能加入 `b`；
5. `a` 释放，`b` 的批次开始运行，持有者为 `{b}`；
6. `e` 请求 `"infer"`：此时队尾是 `d` 的批次，因此 `e` 加入 `d` 而非 `b`；
7. `b` 释放，`c` 的批次开始运行，持有者为 `{c}`；
8. `c` 释放，`d` 与 `e` 所在批次一同运行，持有者为 `{d, e}`；
9. `d` 和 `e` 释放。

各批次运行顺序为 `{a}`、`{b}`、`{c}`、`{d, e}`。

<details>
<summary>English Original</summary>

`ModalLock` can starve a mode forever: as long as the current mode keeps gaining new same-mode holders
before its last one releases, the lock is never idle, so a waiter for a different mode never gets a
turn. `FairModalLock` grants modes in the order their requests arrived, by the following rule.

Every call to `acquire(mode)` joins a *batch*: a run of consecutively-arrived, same-mode requests that
are served together. Batches sit in a single FIFO queue, oldest first, and the batch that currently
holds the lock stays at the front of that queue. A call that finds the queue's *last* batch asking for
`mode` joins that batch, even if it is the batch currently holding the lock; otherwise it starts a new
batch at the back of the queue. A batch is served -- every one of its members becomes a holder -- as
soon as it reaches the *front* of the queue, and a call that joins the front batch becomes a holder at
once. The front batch leaves the queue once every member that ever joined it has released, and the next
batch (if any) is served. So `acquire(mode)` returns at once on an idle lock, and also while the lock is
held in `mode` with nothing queued behind the holders; but once a request for another mode is waiting, a
new `acquire(mode)` queues behind it even though `mode` is the mode currently held. `release(mode)`
raises `ModeMismatchError` under the same conditions as `ModalLock.release`: the lock has no holders at
all, or its holders are not using `mode`.

The first three scenarios below use only two modes; each column after "Arrivals" happens after every
earlier column, and the last column lists the batches in the order they run, each as the set of names
that hold the lock together.

| Scenario | Arrivals (name:mode) | Releases | Batches |
| --- | --- | --- | --- |
| Basic fairness | a:train, b:infer, c:train | a, b, c | `{a}`, `{b}`, `{c}` |
| Staggered arrivals | a:train, b:infer, c:train, d:infer, e:train | a, b, c, d, e | `{a}`, `{b}`, `{c}`, `{d}`, `{e}` |
| Same-mode burst | a:train, then b:infer, c:infer, d:infer | a, then b, c, d | `{a}`, `{b, c, d}` |

In the basic-fairness row, `c` requests the same mode as `a` but must not join `a`'s already-running
batch, because `b` is already queued behind it; `c` waits its own turn behind `b`. In the same-mode-burst
row, all three `"infer"` arrivals queue up while `"train"` is held, then all three become holders
together the instant `a` releases.

A third mode makes the "no cutting in line" rule visible with the same mode at both ends of the queue at once.
With a fresh `FairModalLock`: `a` requests `"train"` (granted); `b` requests `"infer"` (queues); `c`
requests `"export"` (queues); `d` requests `"infer"` (queues -- the queue's last batch is `c`'s
`"export"` batch, so `d` cannot join `b`); `a` releases (`b`'s batch runs, holders `{b}`); `e` requests
`"infer"` (the queue's last batch is now `d`'s, so `e` joins `d`, not `b`); `b` releases (`c`'s batch
runs, holders `{c}`); `c` releases (`d`'s batch runs together with `e`, holders `{d, e}`); `d` and `e`
release. The batches run in the order `{a}`, `{b}`, `{c}`, `{d, e}`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前有两点值得与面试官确认：

- `acquire` 是否需要支持超时（timeout）或取消未完成的等待（此处假设不需要，以保持接口精简）。
- 模式字符串除了判断是否相等之外是否承载额外语义（此处假设没有，仅通过 `==` 比较）。

<details>
<summary>English Original</summary>

Two points worth confirming with the interviewer: whether `acquire` needs a timeout or a way to cancel a
pending wait (assumed not, to keep the interface small), and whether a mode string carries any meaning
beyond equality (assumed not; it is only ever compared with `==`).

</details>

### Part 1

用单个条件变量（`threading.Condition`）保护三个状态字段：当前模式、持有者数量，以及停留在 `wait()` 中的等待调用数。`waiting_count()` 返回最后一个字段。

对外部观察者而言，一次调用从进入 `wait()` 开始被计入，直到获锁返回为止；无需阻塞就能直接获锁的调用虽然也会先增后减计数，但中间从未释放条件变量的底层互斥锁（mutex），因此外部观察者绝不会观测到计数发生变化。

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

只要当前模式一直没有完全排空，`ModalLock` 就会让另一个模式陷入饥饿。借助 `Rig` 可以确定性地复现这一现象（完全不靠运气）：先让一个 `"infer"` 请求到达并挂起等待；随后反复让新的 `"train"` 请求在上一个 `"train"` 持有者释放*之前*到达，使 `_n_holders` 始终大于 0、`notify_all()` 永不被触发，从而让挂起的 `"infer"` 永远无法唤醒。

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

<details>
<summary>English Original</summary>

A single `Condition` guards a triple: the current mode, the number of holders, and the number of callers
parked in `wait()`. `waiting_count()` reports the last of these. An observer sees a call counted from
the moment it enters `wait()` until it is granted: a call that is granted without blocking increments
and decrements the count without ever releasing the condition's lock in between, so no outside observer
can see the value change.

`ModalLock` starves a mode whenever the current mode never fully drains. With `Rig`, this needs no luck
at all: an `"infer"` request is made to arrive first and park; then, repeatedly, a fresh `"train"`
request arrives *before* the previous `"train"` holder releases, so `_n_holders` never reaches zero and
`notify_all()` is never called -- the parked `"infer"` call cannot possibly wake up.

</details>

### Part 2

`_Batch` 记录队列中的单个批次，包含三个字段：所属模式、仍在等待的调用数 `n_waiting`，以及当前已获锁的成员数 `n_active`。关键设计不变量如下：

- **仅检查队尾批次**：`acquire` 只看*队尾*批次来决定是否合并。如果改成扫描整个队列寻找同模式批次，当运行中批次后面已有其他模式排队时，同模式后来者就会插队，破坏公平性。
- **统一的获锁条件**：一次调用在自己所属批次到达队头（`_queue[0] is batch`）时即获锁。这一条件同时涵盖锁空闲（空队列追加后的唯一批次自然在队头）与加入运行中批次（活跃批次始终位于下标 0）两种情形，无需单独编写快速路径。
- **双计数器清零才出队**：`release` 必须同时满足 `n_active == 0 and n_waiting == 0` 才能弹出队头批次。因为某批次到达队头后，刚被唤醒的成员可能尚未重新拿到 `Condition` 的锁（此时 `n_active == 0` 但 `n_waiting > 0`）；若提前弹出该批次，该成员就会永远等待一个已不在队列里的批次。
- **必须使用 `notify_all()` 而非 `notify()`**：若某批次到达队头时有两名及以上等待成员，`notify()` 只会唤醒其中一人；当该成员释放后，批次满足 `n_active == 0` 但 `n_waiting > 0`，既不出队也不会再次调用 `notify`，导致同批其余成员及后续所有批次永久死锁。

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

**无饥饿性（starvation-freedom）证明**：一旦某个新批次进入队列，排在它前面的所有批次都已不再是队尾，因此不会再吸收新成员，各自成员集合固定且有限。只要每位持有者最终都会调用 `release`（唯一前提假设），队头批次必然会在有限步内排空并出队，随后依次轮到后续批次，从而保证任何模式都不会被无限期阻塞——而 `ModalLock` 恰恰因为正在运行的模式可以无限接收新成员，才导致*其他*模式被永久饿死。

<details>
<summary>English Original</summary>

`_Batch` records one queue entry: its mode, how many calls are still parked in it, and how many of its
members currently hold the lock. `acquire` only ever inspects the *last* batch in the queue to decide
whether to join it -- checking "does a batch of this mode exist anywhere" instead would let a same-mode latecomer
cut in front of whatever is already queued behind the running batch, breaking fairness. A call is
granted the moment its own batch reaches the front (`_queue[0] is batch`); this condition already covers
both the idle-lock case (an empty queue with one freshly appended batch is trivially at the front) and
the join-the-running-batch case (the batch stays at index 0 while active), so no separate fast path is
needed. `release` removes the front batch only once both of its counts are zero: a member woken when
its batch reached the front may not have re-entered the condition yet (`n_active == 0` while
`n_waiting > 0`), and removing the batch under it would leave that member waiting for a batch that is no
longer in the queue. Calling `notify()` instead of `notify_all()` here hangs the lock whenever a batch
reaches the front with two or more members parked: `notify()` wakes just one of them, and once that one
releases, the batch has `n_active == 0` but `n_waiting > 0`, so it is not removed and nothing calls `notify`
again -- the remaining members, and every batch behind them, wait forever.

Once a batch is in the queue, every batch ahead of it has stopped being the tail, so none of them gains
another member: each has a fixed, finite set of members. As long as every holder eventually calls
`release` (the only assumption this needs), the front batch therefore empties and is removed, then the
next one, so every batch reaches the front after finitely many others and no mode can be locked out
forever -- unlike `ModalLock`, where a batch's own members joining forever is exactly what keeps a
*different* batch waiting.

</details>

### 追问

- **与读写锁的关系**：读写锁（reader/writer lock）是本锁的特例——模式固定为 `"read"` 与 `"write"` 两种，外加一条额外约束：`"write"` 批次至多只能包含一个成员。
- **支持超时 `acquire(mode, timeout)`**：超时的调用必须在返回前将自己从所属批次中移除（无论是加入的已有批次，还是由自己单独新建的批次），不能仅仅退出 `wait()` 了事。
- **`asyncio` 异步版本**：将 `Condition.wait()` 替换为 `await condition.wait()`；由于事件循环（event loop）是单线程的，相邻两个 `await` 之间的状态修改天然具有原子性。
- **跨进程同步**：`threading.Condition` 仅存活于单个进程的内存空间，跨进程场景需改用配合共享内存（shared memory）保存模式与队列的 `multiprocessing.Condition`，或借助数据库行锁等外部协调器。
- **按优先级调度模式**：若改按优先级而非严格到达顺序服务各模式，低优先级模式会重新面临饥饿问题，必须配合*老化*（aging）机制——这与 `ModalLock` 自身面临的吞吐与公平取舍如出一辙。

<details>
<summary>English Original</summary>

- A reader/writer lock is the special case with two fixed modes, `"read"` and `"write"`, plus the extra
  rule that a `"write"` batch may never have more than one member.
- Supporting `acquire(mode, timeout)` needs a call that times out to remove itself from its batch (or
  from a freshly-created one it started alone) before returning, instead of just abandoning its `wait()`.
- An `asyncio` version replaces `Condition.wait()` with `await condition.wait()`; the single-threaded
  event loop makes every state change between one `await` and the next atomic by construction.
- Across processes, `threading.Condition` will not do, since it lives in one process's memory; a
  `multiprocessing.Condition` with the mode and queue kept in shared memory, or an external coordinator
  such as a database row lock, would need to play the same role.
- Serving modes by priority instead of strict arrival order reintroduces starvation for low-priority
  modes unless it is combined with aging, the same trade-off `ModalLock` itself makes.

</details>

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
