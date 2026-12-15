# 任务调度器找 bug

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 调试 · Python | ★☆☆☆☆ | 中等 | SWE · Infra Eng | debugging, concurrency, asyncio, heap, testing | 2 个部分 / 60 分钟 | 现场面 |
<!-- meta:end -->

## 题目

题目给出两个小型任务调度器，一个基于线程，一个基于 `asyncio`。

- **任务（job）与状态流转**：每个任务包含目标函数及其位置参数和关键字参数、最早允许启动的时钟读数 `run_at`，以及*状态*（status）。执行完成前状态为 `PENDING`；正常返回时状态变为 `COMPLETED` 并将返回值存入 `result`；抛出 `Exception` 时状态变为 `FAILED` 并将异常对象存入 `error`。
- **可注入时钟（`clock`）**：`clock` 为无参可调用对象，返回以秒为单位的当前时间，便于测试手动推进虚拟时间而不必真实等待。

两个部分各自藏有三个 bug，全部位于调度器类内部；每部分的用户报告描述了其中的第一个 bug。

<details>
<summary>English Original</summary>

Two small job schedulers are given, one built on threads and one on `asyncio`. A *job* is a function with
positional and keyword arguments, a `run_at` time (the earliest clock reading at which it may start) and a
*status*: `PENDING` until it has finished, then `COMPLETED` if the function returned normally, with its return
value stored in `result`, or `FAILED` if it raised an `Exception`, with that exception stored in `error`.
A `clock` is a zero-argument callable returning the current time in seconds, so a test can move time forward
by hand instead of waiting. Each part has three bugs, all of them inside the scheduler class; a user report
describes the first one.

</details>

### Part 1 —— 线程版调度器

- `submit(job)` 将任务加入按 `run_at` 排序的最小堆（min-heap）。
- `run_due()` 从堆中取出所有满足 `run_at <= clock()` 的到期任务，为每个任务启动一个守护线程（daemon thread），并返回启动的线程列表。`run_at` 相同的任务按提交顺序启动；`started` 按任务离开堆的顺序记录这些任务。
- 即使多个线程并发调用 `run_due()`，每个任务也必须恰好离开堆一次，且只能在到期之后离开。
- `start(poll)` 在后台线程上每隔 `poll` 秒调用一次 `run_due()`，`stop()` 终止该后台线程。
- `run_due` 发现堆顶任务已到期后、将其弹出堆之前，会调用 `checkpoint`。默认情况下 `checkpoint` 什么也不做；测试可以替换它，使多个线程精准停在堆顶检查与弹出之间。

```python
import heapq
import threading
import time
from enum import Enum


class Status(Enum):
    PENDING = "PENDING"
    COMPLETED = "COMPLETED"
    FAILED = "FAILED"


class Job:
    """One unit of work: call func(*args, **kwargs) once the clock reaches run_at."""

    def __init__(self, func, args=(), kwargs=None, run_at=0.0):
        self.func = func
        self.args = args
        self.kwargs = kwargs or {}
        self.run_at = run_at
        self.status = Status.PENDING
        self.result = None
        self.error = None


class FakeClock:
    """A clock a test can move by hand instead of waiting on the wall clock."""

    def __init__(self, start: float = 0.0):
        self.t = start

    def __call__(self) -> float:
        return self.t

    def advance(self, seconds: float) -> None:
        self.t += seconds


class Scheduler:
    """Runs each submitted job in its own daemon thread once its run_at has been reached."""

    def __init__(self, clock=time.monotonic, checkpoint=lambda: None):
        self.clock = clock
        self.checkpoint = checkpoint
        self.started = []              # jobs in the order they were taken off the heap
        self._heap = []                # entries (run_at, job)
        self._stop = threading.Event()

    def submit(self, job):
        heapq.heappush(self._heap, (job.run_at, job))

    def run_due(self):
        """Start a thread for every job with run_at <= now and return those threads."""
        threads = []
        now = self.clock()
        while self._heap and self._heap[0][0] <= now:
            self.checkpoint()
            _, job = heapq.heappop(self._heap)
            self.started.append(job)
            thread = threading.Thread(target=self._run, args=(job,), daemon=True)
            thread.start()
            threads.append(thread)
        return threads

    def _run(self, job):
        job.result = job.func(*job.args, **job.kwargs)
        job.status = Status.COMPLETED

    def start(self, poll=0.01):
        """Call run_due every poll seconds on a background thread until stop() is called."""
        def loop():
            while not self._stop.is_set():
                self.run_due()
                time.sleep(poll)
        self._ticker = threading.Thread(target=loop, daemon=True)
        self._ticker.start()

    def stop(self):
        self._stop.set()
        self._ticker.join(timeout=5)


def test_runs_a_due_job():
    clock = FakeClock()
    scheduler = Scheduler(clock=clock)
    job = Job(lambda a, b: a + b, args=(2, 3), run_at=10)
    scheduler.submit(job)
    assert scheduler.run_due() == []          # not due yet
    clock.advance(10)
    for thread in scheduler.run_due():
        thread.join()
    assert job.status is Status.COMPLETED and job.result == 5


test_runs_a_due_job()
```

> **Bug 报告**：任务的函数一旦抛出异常，这个任务就会永远停留在 `PENDING` 状态——既没标成完成，也没标成失败，唯一的痕迹只是 stderr 上的一段 traceback。其他方面看起来都正常。

请找出全部三个 bug。对每个 bug：

- 编写一个测试：在上面的原始代码上失败，修复该 bug 后通过；
- 说明该 bug 会导致什么现象及其根因；
- 用最小的改动修复它，并保持类的对外接口不变。

<details>
<summary>English Original</summary>

`submit(job)` adds a job to a min-heap ordered by `run_at`. `run_due()` removes every job with
`run_at <= clock()` from the heap and starts one daemon thread for each; it returns the started threads.
Jobs with equal `run_at` start in the order they were submitted, and `started` records the jobs in the order
they left the heap. A job must leave the heap exactly once and only once it is due, even when several threads
call `run_due()` at the same time. `start(poll)` calls `run_due()` every `poll` seconds on a background
thread, and `stop()` ends that thread. `run_due` calls `checkpoint` after it has seen that a job is due and
before it removes the job; `checkpoint` does nothing unless a test replaces it, so a test can hold several
threads at that exact point.

> **Bug report.** If a job's function throws, the job stays `PENDING` forever: it is never marked as done or
> as failed, and the only trace is a traceback on stderr. Everything else seems fine.

Find the three bugs. For each, write a test that fails against the code above and passes once the bug is
fixed, say what the bug does and why, and fix it with the smallest change that keeps the class's interface.

</details>

### Part 2 —— `asyncio` 版调度器

`Job` 和 `Status` 与 Part 1 相同，只是 `func` 为协程函数（coroutine function）。

- `submit(job)` 将任务加入按 `(run_at, 提交序号)` 排序的最小堆。
- `run()` 是一个协程：每隔 `poll` 秒为每个满足 `run_at <= clock()` 的到期任务启动一个 `asyncio` 任务（task）；当堆里没有等待的任务、且也没有正在运行的 task 时返回。
- `run()` 等待期间，事件循环（event loop）必须保持空闲以调度其他 task。

```python
import asyncio
import heapq
import itertools
import time


class AsyncScheduler:
    """Runs each submitted coroutine job as an asyncio task once its run_at has been reached."""

    def __init__(self, clock=time.monotonic, poll=0.01):
        self.clock = clock
        self.poll = poll
        self._heap = []                # entries (run_at, seq, job)
        self._seq = itertools.count()

    def submit(self, job):
        heapq.heappush(self._heap, (job.run_at, next(self._seq), job))

    async def _execute(self, job):
        try:
            job.result = await job.func(*job.args, **job.kwargs)
            job.status = Status.COMPLETED
        except Exception as exc:
            job.error = exc
            job.status = Status.FAILED

    async def run(self):
        """Dispatch jobs as they fall due; return once no job is waiting or running."""
        while self._heap:
            now = self.clock()
            while self._heap and self._heap[0][0] <= now:
                _, _, job = heapq.heappop(self._heap)
                self._execute(job)
            time.sleep(self.poll)
```

> **Bug 报告**：我提交了任务并调用 `await scheduler.run()`，但好像什么也没发生——任务状态一直停在 `PENDING`，我的函数也从未打印过任何输出。Python 报了一条关于协程的 `RuntimeWarning`，但我看不懂它想要我做什么。

请找出这三个 bug，并按 Part 1 的要求逐一测试与修复。

<details>
<summary>English Original</summary>

`Job` and `Status` are those of Part 1, except that `func` is a coroutine function. `submit(job)` adds a job
to a min-heap ordered by `(run_at, submission number)`. `run()` is a coroutine that, every `poll` seconds,
starts an `asyncio` task for every job with `run_at <= clock()`, and returns once no job is waiting in the
heap and no task is still running. While `run()` waits, the event loop must stay free to run other tasks.

> **Bug report.** I submit jobs and call `await scheduler.run()`, and nothing seems to happen: the jobs'
> statuses stay `PENDING` and none of my functions ever prints anything. Python prints a
> `RuntimeWarning` about a coroutine, but I do not know what it wants from me.

Find the three bugs and handle them as in Part 1.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认两个约定：第一，抛出异常的任务就此终结（状态置为 `FAILED` 并保留异常，不做重试）；第二，`run_at` 相同的任务按提交顺序依次启动。

下面的测试既不依赖真实墙钟时间，也不指望碰巧出现某种线程交错：`FakeClock` 让线程版测试精确可控，每读取一次递增一格的步进时钟让 `asyncio` 版的随机测试同样精确，而 `checkpoint` 钩子把线程精准停在竞态发生的临界点。所有可能阻塞或挂起的测试均加了超时限制，确保出错时快速失败而非卡死。

<details>
<summary>English Original</summary>

Two conventions are worth confirming before touching anything: a job whose function raises is final, with
status `FAILED` and the exception kept, rather than retried; and jobs with equal `run_at` start in submission
order. The tests below never wait on real time or hope for an interleaving. `FakeClock` makes the threaded
tests exact, a clock that ticks once per reading does the same for the `asyncio` randomized test, and
`checkpoint` holds threads at the one instant where the race lives. A test that can sleep or hang runs under a
timeout, so a failing test fails instead of freezing.

</details>

### Part 1 —— 三个 bug

下表每一行对应一个针对公开接口的测试，修复前后各运行一次：

| 测试 | 原始代码表现 | 对应根因 |
| --- | --- | --- |
| 时刻 1 有一个抛出 `ValueError` 的任务，时刻 2 有一个正常任务；将时钟推进到 2 并等待线程结束 | 失败任务仍停留在 `PENDING` 且 `error` 未设置，其线程向 stderr 打印了 traceback | Bug 1：缺少异常处理 |
| 提交两个 `run_at` 相同的任务 | 第二次 `submit` 抛出 `TypeError` | Bug 2：堆元素元组可比性问题 |
| 一个已到期任务和一个未到期任务；两个线程在 `run_due` 中停在“检查到期”与“弹出堆顶”之间 | 两个任务全部执行，包括未到期的未来任务 | Bug 3：缺少互斥锁 |

**Bug 1：`_run` 假定任务函数一定会正常返回。** 当 `job.func(...)` 抛出异常时，异常直接中止 `_run` 的执行，`job.status = Status.COMPLETED` 永远不会运行，也没有任何代码记录失败状态；线程异常退出后，traceback 被交给 `threading.excepthook` 打印到 stderr。于是该任务的 `PENDING` 状态与“尚未到期”完全无法区分。修复方法是用 `try / except Exception` 包裹调用，把异常存入 `job.error`，最后才设置终态：这样其他线程一旦读到终态，就一定能看到已经写好的 `result` 或 `error`。其余任务因各自运行在独立线程中而不受影响。

```py
try:
    job.result = job.func(*job.args, **job.kwargs)
except Exception as exc:               # warning: Exception, not BaseException: Ctrl-C must still stop us
    job.error = exc
    job.status = Status.FAILED         # warning: set last, so a reader who sees a final status sees result/error
else:
    job.status = Status.COMPLETED
```

**Bug 2：堆元素是 `(run_at, job)`。** `heapq` 使用 `<` 比较堆元素，而 Python 元组按位依次比较：只有第一位 `run_at` 相等时才会去比较第二位。由于 `Job` 未定义大小比较，两个 `run_at` 相同的任务在 `heappush`（或后续 `heappop`）时会抛出 `TypeError`。只要任务时间按分钟等粒度对齐，这个平时隐藏的 bug 就会立刻暴露。

仅给 `Job` 实现 `__lt__` 虽能避免崩溃，却无法保证同 `run_at` 任务的顺序（堆排序本身不稳定）。在元组第二位加入单调递增的提交序号 `seq` 后，任意两个元素的前两位都不会完全相同，所以比较总在到达 `Job` 之前就分出大小，同时 `run_at` 相同的任务按先进先出（FIFO）的顺序排列。

```py
heapq.heappush(self._heap, (job.run_at, next(self._seq), job))   # warning: seq is unique, so the Job is never compared
```

**Bug 3：检查堆顶（peek）与弹出（pop）分为两步。** 循环先判断 `self._heap[0][0] <= now`，几行之后才调用 `heappop`，中间存在明显的检查-使用（TOCTOU）竞态窗口：假设堆里有一个已到期任务 A 和一个未到期任务 B，两个线程同时看到堆顶 A 到期；第一个线程弹出 A 后，第二个线程基于过时的判断继续执行 `heappop`，把此时升到堆顶的未来任务 B 弹出并提前执行。

没有 `checkpoint` 钩子时这种交错靠运气触发，有了它测试就能确定性地复现。修复方法是用同一把互斥锁保护整个“查看并弹出”循环以及 `submit`（`heappush` 会修改循环正在读取的底层列表）；同时在释放锁**之后**再启动工作线程，让锁只保护堆：任务函数本身可能调用 `submit`，如果在锁内启动线程，它就得等到所有到期任务都启动完、锁被释放之后才能拿到锁。

```py
with self._lock:                       # warning: peek and pop are one step, or two callers share one peek
    now = self.clock()
    while self._heap and self._heap[0][0] <= now:
        self.checkpoint()
        _, _, job = heapq.heappop(self._heap)
```

<details>
<summary>English Original</summary>

Each row is a test against the public interface, run before and after the fix.

| Test | The class as given | Points to |
| --- | --- | --- |
| a job raising `ValueError` at time 1, a healthy job at time 2; advance to 2 and join the threads | the failing job is still `PENDING` with `error` unset, and its thread printed a traceback | bug 1, no exception handling |
| submit two jobs with the same `run_at` | the second `submit` raises `TypeError` | bug 2, heap entries |
| one job due and one not due; two threads in `run_due` held between "is it due" and "remove it" | both jobs run, the future one included | bug 3, no lock |

**Bug 1: `_run` assumes the function returns.** When `job.func(...)` raises, the exception unwinds `_run`,
so the line `job.status = Status.COMPLETED` never executes and nothing else records the outcome. The thread
ends with its traceback sent to `threading.excepthook`, which prints it. The `PENDING` status is then
indistinguishable from "not due yet". The fix catches `Exception` around the call and stores it in `error`; it sets
the terminal status last, so that a thread that reads a final status also finds `result` or `error` filled in. The
other jobs are unaffected, since each job has its own thread.

**Bug 2: heap entries are `(run_at, job)`.** `heapq` orders entries with `<`, and tuples compare element by
element: only when the first elements are equal does Python compare the second ones, and `Job` defines no ordering,
so two jobs with the same `run_at` raise `TypeError` in `heappush` (or later in `heappop`). The bug hides until two
jobs share a time, which is common once times are rounded to the minute. Giving `Job` an `__lt__` would stop the
crash but leave the order of ties to chance, because a heap is not stable. With a monotonically increasing
submission number as the second element, no two entries agree on their first two elements, so a comparison is
always settled before it reaches the `Job`, and ties on `run_at` go first-in first-out.

**Bug 3: peeking and removing are two steps.** The loop tests `self._heap[0][0] <= now` and, a few lines
later, calls `heappop`. Between the two, another thread can take the same job. With one due job A and one
future job B, two threads both see A at the top; one pops A, and the other, having decided "the top is due",
pops whatever is on top now, which is B, and starts it early. Without the `checkpoint` hook this would
need luck to happen, with it the interleaving is forced. One lock around the whole peek-and-pop loop fixes it,
and `submit` takes the same lock because `heappush` modifies the list that the loop is reading. The threads
are started after the lock is released, so that the lock covers only the heap: a job's function may itself call
`submit`, and it would otherwise wait for the lock until every due job had been started.

</details>

### Part 2 —— 三个 bug

| 测试 | 原始代码表现 | 对应根因 |
| --- | --- | --- |
| 一个已到期任务；调用 `run()` 后等待 50 ms | 任务一直停留在 `PENDING`，并触发 `RuntimeWarning: coroutine ... was never awaited` | Bug 1：协程未被调度 |
| 将 `time.sleep` 替换为记录器；一个 5 ms 后到期的任务 | 记录器捕获到了 `time.sleep` 调用 | Bug 2：阻塞式睡眠 |
| 一个耗时 30 ms 的任务；在 `run()` 返回瞬间读取其状态 | 状态仍为 `PENDING` | Bug 3：未等待运行中的任务 |

前两个测试特意设计为不受 Bug 3 干扰：第一个在 `run()` 返回后再等待 50 ms，第二个只统计 `time.sleep` 的调用次数。验证代码逐一修复这三个 bug，展示每个测试恰好在对应 bug 修复时转绿。

**Bug 1：`self._execute(job)` 只构造了协程对象，并未调度执行。** 调用 `async def` 函数时函数体不会执行任何一行，仅返回一个协程对象；只有被 `await` 或包装为 task 时才会真正运行。裸写一条调用语句会立刻丢弃该协程对象，CPython 随即发出“was never awaited”警告。派发时必须用 `asyncio.create_task` 将其转为 task 交给事件循环调度。

```py
task = asyncio.create_task(self._execute(job))   # warning: calling a coroutine function only builds it
```

**Bug 2：在协程中使用阻塞的 `time.sleep`。** 事件循环运行在单线程上，协程只有在 `await` 处才把控制权交还给它。`run()` 的循环里一个 `await` 也没有：`time.sleep(poll)` 阻塞整个线程，醒来后又回到 `run()`，所以 `run()` 循环期间其他 task 都无法推进。修好 Bug 1 后，派发出去的 task 也要等 `run()` 返回才一起开始，不管它们的任务已经等了多久；如果连 Bug 3 也修好，`run()` 就会永远等待这些根本无法开始的 task。改用 `await asyncio.sleep(poll)` 只挂起 `run()` 本身，把控制权交还事件循环。该测试不依赖耗时测量，而是拦截并记录每一次 `time.sleep` 调用，正确的调度器一次也不会调用。

```py
await asyncio.sleep(self.poll)         # warning: time.sleep would freeze every task on the loop
```

**Bug 3：`run()` 派发后不再跟踪运行中的 task。** 这里存在两重隐患：
- 最后一个任务刚一派发，`while self._heap` 就会立刻结束，`run()` 在任务仍在执行时提前返回，随后调用方的 `asyncio.run` 会直接取消所有未完成的 task。
- 派发出的 task 没有被保存在任何地方；事件循环对 task 只保留弱引用（weak reference），缺乏强引用的 task 可能在完成前被垃圾回收（`create_task` 官方文档明确要求调用方持有强引用）。

修复方法是把每个 task 存入集合 `self._tasks` 并注册完成回调 `self._tasks.discard`，同时将循环条件改为 `while self._heap or self._tasks`。相比在循环结束后仅调用一次 `asyncio.gather`，保持循环还能自然支持运行中的任务继续调用 `submit` 提交后续任务。

```py
while self._heap or self._tasks:       # warning: running jobs count as work; they may submit more
    ...
    self._tasks.add(task)
    task.add_done_callback(self._tasks.discard)
```

<details>
<summary>English Original</summary>

| Test | The class as given | Points to |
| --- | --- | --- |
| one due job; call `run()`, then wait 50 ms | the job stays `PENDING`; a `RuntimeWarning: coroutine ... was never awaited` is raised | bug 1, never scheduled |
| replace `time.sleep` with a recorder; one job due in 5 ms | the recorder is called | bug 2, blocking sleep |
| one job that takes 30 ms; read its status the moment `run()` returns | `PENDING` | bug 3, nothing waits for running jobs |

The first two tests are written so that they do not depend on the third bug: the first waits after `run()`
returns, the second only counts calls. The checks repair the bugs one at a time and show each test turning
green exactly when its own bug is gone.

**Bug 1: `self._execute(job)` only builds a coroutine.** Calling an `async def` function runs none of its
body; it returns a coroutine object, and the body runs only when something awaits it or wraps it in a task. A
bare call statement discards the object, and CPython then warns that it "was never awaited". The dispatch
has to turn the coroutine into a task, which is what makes the event loop run it.

**Bug 2: `time.sleep` in a coroutine.** The event loop runs on one thread, and a coroutine hands it control only at
an `await`. The loop of `run()` has none: `time.sleep(poll)` blocks the thread and then returns to `run()`, so no
other task makes progress while `run()` loops. With bug 1 repaired, the dispatched tasks therefore all start only
when `run()` returns, however long their jobs have waited; with bug 3 repaired as well, `run()` would wait forever
for tasks that cannot start. The replacement `await asyncio.sleep(poll)` suspends only `run()` and hands control
back to the loop. The test detects the bug without measuring time: it records every call to `time.sleep`, and a
correct scheduler makes none.

**Bug 3: `run()` stops looking at its tasks.** The loop `while self._heap` ends the moment the last job is
dispatched, although that job has only just started. `run()` then returns while jobs are running, and the
caller's `asyncio.run` cancels whatever is left. The tasks are also held nowhere: the event loop keeps only
weak references to tasks, so a task that nothing else references can be garbage-collected before it finishes,
and the documentation of `create_task` asks for a strong reference. The fix keeps every task in a set until it
is done, and loops while the heap or the set is non-empty. Looping, rather than one `gather` after the last
dispatch, also covers a running job that submits another job.

</details>

### 追问

- **消除轮询空转**：固定间隔轮询在没有任务到期时也会白白唤醒，且带来最高 `poll` 秒的触发延迟；改用 `threading.Condition`（或 `asyncio.Event`）精准等待至堆顶最早的 `run_at`，可同时消除空转唤醒与轮询延迟。
- **并发上限与阻塞函数隔离**：每任务开一个线程会导致线程数无界膨胀，可用 `ThreadPoolExecutor` 限制并发度；在 `asyncio` 版本中，若任务函数含阻塞操作，应通过 `loop.run_in_executor` 移出事件循环线程。
- **单调时钟**：计算相对延迟应优先使用 `time.monotonic`；系统校时（NTP 同步）会导致 `time.time` 或 `datetime.now` 发生回拨或跳变，使任务提前或延迟触发。
- **惰性取消（lazy cancellation）**：直接从堆中删除指定任务需要 `O(n)`；仅标记任务为已取消并在弹出堆顶时跳过，可将取消降为 `O(1)`。
- **结构化并发**：Python 3.11 的 `asyncio.TaskGroup` 提供结构化等待，但组内任一 task 抛异常会连带取消同组其余 task，因此 `_execute` 中的 `except Exception` 仍须保留。
- **可靠性增强**：为失败任务增加带退避（backoff）的重试策略，以及对堆中待执行任务做持久化以支持进程重启恢复。

<details>
<summary>English Original</summary>

- Polling wakes up when nothing is due; a `threading.Condition` (or an `asyncio` event) waited on until the
  earliest `run_at` removes both the idle wake-ups and the up-to-`poll` lateness.
- A thread per job is unbounded; a `ThreadPoolExecutor` caps concurrency, and a job's blocking function inside
  the `asyncio` version belongs in `loop.run_in_executor`.
- `time.monotonic` is the right clock for delays; `time.time` or `datetime.now` jumps when the system clock is
  corrected, which fires jobs early or late.
- Cancelling a job is `O(n)` on a heap; marking it cancelled and skipping it when it is popped is `O(1)`.
- `asyncio.TaskGroup` (Python 3.11) gives structured waiting, but it cancels the siblings of a task that
  raises, so the `except Exception` in `_execute` stays.
- Retries with backoff, and persisting the heap so that pending jobs survive a restart.

</details>

<details>
<summary>原样给出的类的运行结果、修复后的完整文件与验证代码（可运行）</summary>

```python
# ---- the tests of the two tables, run here against the classes exactly as given ----
import asyncio
import contextlib
import random
import warnings

GivenScheduler, GivenAsyncScheduler = Scheduler, AsyncScheduler


@contextlib.contextmanager
def thread_errors():                    # collects what dying threads would print to stderr
    seen, old = [], threading.excepthook
    threading.excepthook = lambda args: seen.append(args.exc_value)
    try:
        yield seen
    finally:
        threading.excepthook = old


def failing_job(cls):                   # part 1, bug 1
    clock = FakeClock()
    scheduler = cls(clock=clock)
    def boom():
        raise ValueError("boom")
    bad, good = Job(boom, run_at=1), Job(lambda: "fine", run_at=2)
    scheduler.submit(bad)
    scheduler.submit(good)
    clock.advance(2)
    with thread_errors() as seen:
        for thread in scheduler.run_due():
            thread.join(timeout=5)
    return bad.status, type(bad.error), good.status, len(seen)


def equal_run_at(cls):                  # part 1, bug 2
    scheduler = cls(clock=FakeClock(5))
    first, second = Job(lambda: "first", run_at=5), Job(lambda: "second", run_at=5)
    try:
        scheduler.submit(first)
        scheduler.submit(second)
    except TypeError:
        return "TypeError"
    for thread in scheduler.run_due():
        thread.join(timeout=5)
    return [job.result for job in scheduler.started]


def concurrent_run_due(cls, checkpoint, count):   # part 1, bug 3: the same heap seen by several callers
    ran = []
    scheduler = cls(clock=FakeClock(10), checkpoint=checkpoint)
    scheduler.submit(Job(ran.append, args=("due",), run_at=0))
    scheduler.submit(Job(ran.append, args=("early",), run_at=100))    # must not run at time 10
    threads = []
    def call():
        threads.extend(scheduler.run_due())
    callers = [threading.Thread(target=call, daemon=True) for _ in range(count)]
    for caller in callers:
        caller.start()
    for caller in callers:
        caller.join(timeout=15)
    for thread in threads:
        thread.join(timeout=5)
    return sorted(ran)


def run_async(coro):
    with warnings.catch_warnings(record=True) as caught:
        warnings.simplefilter("always")
        out = asyncio.run(asyncio.wait_for(coro, 5))        # the timeout keeps a hang from freezing the page
    return out, [str(w.message) for w in caught if issubclass(w.category, RuntimeWarning)]


async def due_job_runs(cls):            # part 2, bug 1
    scheduler = cls(poll=0.001)
    async def work(x):
        return x * 2
    job = Job(work, args=(21,), run_at=scheduler.clock())
    scheduler.submit(job)
    await scheduler.run()
    await asyncio.sleep(0.05)           # lets any task that exists run, so only bug 1 can fail this
    return job.status, job.result


async def blocking_sleeps(cls):         # part 2, bug 2
    calls, real_sleep = [], time.sleep
    time.sleep = calls.append           # a stand-in that records the call and returns at once
    try:
        scheduler = cls(poll=0.001)
        async def work():
            return None
        scheduler.submit(Job(work, run_at=scheduler.clock() + 0.005))
        await scheduler.run()
        await asyncio.sleep(0.05)
    finally:
        time.sleep = real_sleep
    return len(calls)


async def waits_for_running_jobs(cls):  # part 2, bug 3
    scheduler = cls(poll=0.001)
    async def slow():
        await asyncio.sleep(0.03)
        return "ok"
    job = Job(slow, run_at=scheduler.clock())
    scheduler.submit(job)
    await scheduler.run()
    return job.status                    # read the moment run() returns


# the given class, with only the bugs named in the class name repaired
class Bug1Fixed(GivenAsyncScheduler):
    async def run(self):
        while self._heap:
            now = self.clock()
            while self._heap and self._heap[0][0] <= now:
                _, _, job = heapq.heappop(self._heap)
                asyncio.create_task(self._execute(job))
            time.sleep(self.poll)


class Bugs12Fixed(GivenAsyncScheduler):
    async def run(self):
        while self._heap:
            now = self.clock()
            while self._heap and self._heap[0][0] <= now:
                _, _, job = heapq.heappop(self._heap)
                asyncio.create_task(self._execute(job))
            await asyncio.sleep(self.poll)


# part 1 as given
assert failing_job(GivenScheduler) == (Status.PENDING, type(None), Status.COMPLETED, 1)
assert equal_run_at(GivenScheduler) == "TypeError"
assert concurrent_run_due(GivenScheduler, threading.Barrier(2, timeout=10).wait, 2) == ["due", "early"]

# part 2 as given, and with one or two of the bugs repaired: each test turns green exactly when its bug goes
(status, result), warned = run_async(due_job_runs(GivenAsyncScheduler))
assert (status, result) == (Status.PENDING, None) and any("never awaited" in m for m in warned), warned
assert run_async(due_job_runs(Bug1Fixed))[0] == (Status.COMPLETED, 42)
assert run_async(blocking_sleeps(Bug1Fixed))[0] > 0
assert run_async(blocking_sleeps(Bugs12Fixed))[0] == 0
assert run_async(waits_for_running_jobs(GivenAsyncScheduler))[0] is Status.PENDING
assert run_async(waits_for_running_jobs(Bug1Fixed))[0] is Status.PENDING
assert run_async(waits_for_running_jobs(Bugs12Fixed))[0] is Status.PENDING
```

```python
import heapq
import itertools
import threading
import time
from enum import Enum


class Status(Enum):
    PENDING = "PENDING"
    COMPLETED = "COMPLETED"
    FAILED = "FAILED"


class Job:
    """One unit of work: call func(*args, **kwargs) once the clock reaches run_at."""

    def __init__(self, func, args=(), kwargs=None, run_at=0.0):
        self.func = func
        self.args = args
        self.kwargs = kwargs or {}
        self.run_at = run_at
        self.status = Status.PENDING
        self.result = None
        self.error = None


class FakeClock:
    """A clock a test can move by hand instead of waiting on the wall clock."""

    def __init__(self, start: float = 0.0):
        self.t = start

    def __call__(self) -> float:
        return self.t

    def advance(self, seconds: float) -> None:
        self.t += seconds


class Scheduler:
    """Runs each submitted job in its own daemon thread once its run_at has been reached."""

    def __init__(self, clock=time.monotonic, checkpoint=lambda: None):
        self.clock = clock
        self.checkpoint = checkpoint
        self.started = []  # jobs in the order they were taken off the heap
        self._heap = []  # entries (run_at, seq, job)
        self._seq = itertools.count()
        self._lock = threading.Lock()
        self._stop = threading.Event()

    def submit(self, job):
        with self._lock:  # warning: heappush modifies the list that run_due is reading
            # warning: seq is unique, so tuple comparison never reaches the Job; it also keeps equal run_at FIFO
            heapq.heappush(self._heap, (job.run_at, next(self._seq), job))

    def run_due(self):
        """Start a thread for every job with run_at <= now and return those threads."""
        # first we take the due jobs off the heap
        due = []
        with self._lock:  # warning: peek and pop are one step, or two callers share one peek
            now = self.clock()
            while self._heap and self._heap[0][0] <= now:
                self.checkpoint()
                _, _, job = heapq.heappop(self._heap)
                self.started.append(job)
                due.append(job)
        # then we start one thread per job
        threads = []
        for job in due:  # warning: threads start outside the lock, a job may call submit()
            thread = threading.Thread(target=self._run, args=(job,), daemon=True)
            thread.start()
            threads.append(thread)
        return threads

    def _run(self, job):
        try:
            job.result = job.func(*job.args, **job.kwargs)
        except Exception as exc:  # warning: Exception, not BaseException, Ctrl-C must still stop us
            job.error = exc
            job.status = Status.FAILED  # warning: set last, so a reader who sees a final status sees result/error
        else:
            job.status = Status.COMPLETED

    def start(self, poll=0.01):
        """Call run_due every poll seconds on a background thread until stop() is called."""
        def loop():
            while not self._stop.is_set():
                self.run_due()
                time.sleep(poll)
        self._ticker = threading.Thread(target=loop, daemon=True)
        self._ticker.start()

    def stop(self):
        self._stop.set()
        self._ticker.join(timeout=5)


if __name__ == "__main__":
    clock = FakeClock()
    scheduler = Scheduler(clock=clock)
    job = Job(lambda a, b: a + b, args=(2, 3), run_at=10)
    scheduler.submit(job)
    clock.advance(10)
    for thread in scheduler.run_due():
        thread.join()
    assert job.status is Status.COMPLETED and job.result == 5
    print("smoke test passed")
```

```python
import asyncio
import heapq
import itertools
import time


class AsyncScheduler:
    """Runs each submitted coroutine job as an asyncio task once its run_at has been reached."""

    def __init__(self, clock=time.monotonic, poll=0.01):
        self.clock = clock
        self.poll = poll
        self._heap = []  # entries (run_at, seq, job)
        self._seq = itertools.count()
        self._tasks = set()  # warning: the event loop keeps only weak references to tasks

    def submit(self, job):
        heapq.heappush(self._heap, (job.run_at, next(self._seq), job))

    async def _execute(self, job):
        try:
            job.result = await job.func(*job.args, **job.kwargs)
            job.status = Status.COMPLETED
        except Exception as exc:
            job.error = exc
            job.status = Status.FAILED

    async def run(self):
        """Dispatch jobs as they fall due; return once no job is waiting or running."""
        while self._heap or self._tasks:  # warning: running jobs count as work, they may submit more
            # first we start a task for every due job
            now = self.clock()
            while self._heap and self._heap[0][0] <= now:
                _, _, job = heapq.heappop(self._heap)
                task = asyncio.create_task(self._execute(job))  # warning: calling a coroutine function only builds it
                # we hold the task until it is done
                self._tasks.add(task)
                task.add_done_callback(self._tasks.discard)
            # then we hand control back to the loop
            await asyncio.sleep(self.poll)  # warning: time.sleep would freeze every task on the loop
```

```python
# ---- the same tests against the fixed classes ----
assert failing_job(Scheduler) == (Status.FAILED, ValueError, Status.COMPLETED, 0)
assert equal_run_at(Scheduler) == ["first", "second"]
assert concurrent_run_due(Scheduler, lambda: time.sleep(0), 8) == ["due"]
assert run_async(due_job_runs(AsyncScheduler)) == ((Status.COMPLETED, 42), [])
assert run_async(blocking_sleeps(AsyncScheduler))[0] == 0
assert run_async(waits_for_running_jobs(AsyncScheduler)) == (Status.COMPLETED, [])

# negative control: the fixed scheduler with its lock taken away and callers held between peek and pop
unlocked = Scheduler(clock=FakeClock(10), checkpoint=threading.Barrier(2, timeout=10).wait)
unlocked._lock = contextlib.nullcontext()
unlocked.submit(Job(lambda: None, run_at=0))
unlocked.submit(Job(lambda: None, run_at=100))
racers = []
for _ in range(2):
    racers.append(threading.Thread(target=unlocked.run_due, daemon=True))
    racers[-1].start()
for racer in racers:
    racer.join(timeout=15)
assert [job.run_at for job in unlocked.started] == [0, 100]      # the future job was taken at time 10

# the background ticker runs a job when its time comes on the real clock
real = Scheduler()
job = Job(lambda: "ticked", run_at=real.clock() + 0.03)
real.submit(job)
real.start(poll=0.005)
for _ in range(400):
    if job.status is not Status.PENDING:
        break
    time.sleep(0.005)
real.stop()
assert (job.status, job.result) == (Status.COMPLETED, "ticked")


# ---- cross-check against a model written from the statement alone ----
rng = random.Random(7)
for _ in range(60):
    clock = FakeClock()
    scheduler = Scheduler(clock=clock)
    spec = []                                            # (run_at, raises, job), in submission order
    for i in range(rng.randint(1, 12)):
        raises = rng.random() < 0.3
        def work(i=i, raises=raises):
            if raises:
                raise RuntimeError(i)
            return i
        job = Job(work, run_at=rng.randint(0, 6))
        spec.append((job.run_at, raises, job))
        scheduler.submit(job)
    taken = []
    for now in range(0, 8):
        clock.t = now
        with thread_errors() as seen:
            for thread in scheduler.run_due():
                thread.join(timeout=5)
        assert not seen
        fresh = [(r, i) for i, (r, _, _) in enumerate(spec) if r <= now and i not in taken]
        taken += [i for _, i in sorted(fresh)]           # by run_at, then by submission order
        assert [spec[i][2] for i in taken] == scheduler.started
    for i, (_, raises, job) in enumerate(spec):
        assert job.status is (Status.FAILED if raises else Status.COMPLETED), i
        assert (isinstance(job.error, RuntimeError)) == raises and (job.result == i) == (not raises)


class SteppingClock:
    """Reads 0, 1, 2, ...: one tick per look at the clock, so no real waiting is involved."""

    def __init__(self):
        self.t = -1

    def __call__(self):
        self.t += 1
        return self.t


async def model_run(rng):
    clock = SteppingClock()
    scheduler = AsyncScheduler(clock=clock, poll=0)
    began, spec = [], []
    for i in range(rng.randint(1, 12)):
        raises = rng.random() < 0.3
        async def work(i=i, raises=raises):
            began.append(i)
            for _ in range(rng.randint(0, 3)):
                await asyncio.sleep(0)
            if raises:
                raise RuntimeError(i)
            return i
        job = Job(work, run_at=rng.randint(0, 6))
        spec.append((job.run_at, raises, job))
        scheduler.submit(job)
    await scheduler.run()
    assert not scheduler._heap and not scheduler._tasks
    assert began == [i for _, i in sorted((r, i) for i, (r, _, _) in enumerate(spec))]
    for i, (_, raises, job) in enumerate(spec):
        assert job.status is (Status.FAILED if raises else Status.COMPLETED), i
        assert (isinstance(job.error, RuntimeError)) == raises and (job.result == i) == (not raises)


async def many_runs():
    rng = random.Random(11)
    for _ in range(60):
        await model_run(rng)


asyncio.run(asyncio.wait_for(many_runs(), 20))

# a job may submit another job and run() still waits for it
async def chained():
    scheduler = AsyncScheduler(poll=0.001)
    async def second():
        return "second"
    follow = Job(second, run_at=scheduler.clock())
    async def first():
        scheduler.submit(follow)
        return "first"
    lead = Job(first, run_at=scheduler.clock())
    scheduler.submit(lead)
    await scheduler.run()
    return lead.status, follow.status, follow.result


assert asyncio.run(asyncio.wait_for(chained(), 5)) == (Status.COMPLETED, Status.COMPLETED, "second")

print("all checks passed")
```

</details>

</details>
