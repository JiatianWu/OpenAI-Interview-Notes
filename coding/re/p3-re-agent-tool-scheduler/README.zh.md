# agent 工具调用的并发调度器

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 · Python 并发 | ★★☆☆☆ | 中等 | SWE · RE · Infra Eng | concurrency, threading, futures, dag | 3 个部分 / 60 分钟 | 电话面 |
<!-- meta:end -->

## 题目

一个编程 agent 产品同时运行多个 *agent*，每个 agent 在自己的线程上运行。agent 靠发起*工具调用*（tool call）来干活，比如改文件、跑测试、跑 lint。一个工具调用可以*依赖*（depend on）同一个 agent 之前发起的若干工具调用：这些调用全部完成之前，它不能开始。agent 和工具之间有一个*调度器*（dispatcher）。调度器把每个工具调用作为一个请求接收下来，并立刻返回一个 `concurrent.futures.Future[str]`。这是一个占位对象，之后会存放这次调用的结果。调用本身在后台运行，用哪个线程由调度器决定。只能使用 Python 标准库。

```py
from concurrent.futures import Future
from typing import Callable, NamedTuple, Sequence

class ToolRequest(NamedTuple):
    agent_id: int
    call_id: int               # unique within its agent only
    deps: Sequence[int] = ()   # call_ids of the same agent, each already submitted

class DependencyError(Exception):
    """A dependency failed or was cancelled, so this call never ran."""
```

工具本身是一个阻塞函数 `run_tool(request) -> str`，通过构造函数传给调度器。它可能运行任意长的时间，也可能抛出异常。下面的例子里，`run_tool` 返回 `f"agent {agent_id} call {call_id} done"`。

### Part 1 —— 单个 agent

为单个 agent 实现 `ToolDispatcher`：这个 agent 只从一个线程提交调用。

```py
class ToolDispatcher:
    def __init__(self, run_tool: Callable[[ToolRequest], str]): ...
    def process_request(self, request: ToolRequest) -> "Future[str]":
        """Returns at once; the Future resolves to run_tool(request) once every dependency has completed."""
```

1. `process_request` 不会等这次调用执行，也不会等它的依赖执行。
2. 调用在调用方以外的线程上执行 `run_tool(request)`，并且只有在每个依赖的 Future 都已完成并有了结果之后，才会执行。之后，这次调用的 Future 里存着 `run_tool` 的返回值，或者 `run_tool` 抛出的异常。
3. 调用的依赖全部完成后，它立刻开始，不会等待无关的调用，所以互相独立的调用会同时运行。
4. 如果某个依赖抛出了异常或被取消，这次调用就永远不会执行，它的 Future 抛出 `DependencyError`。调用还在等依赖时，调用方可以取消它的 Future（`Future.cancel()`），这样这次调用也永远不会执行。
5. 如果这个 agent 已经提交过同一个 `call_id`，或者某个依赖指向还没有提交的 `call_id`，`process_request` 抛出 `ValueError`。因此依赖关系不会成环。

例如，调用 0 和调用 1 都要运行一段时间：

```text
f0 = d.process_request(ToolRequest(0, 0))                # 立即返回；调用 0 开始
f1 = d.process_request(ToolRequest(0, 1))                # 立即返回；调用 1 与调用 0 同时运行
f2 = d.process_request(ToolRequest(0, 2, deps=(0, 1)))   # 立即返回；调用 2 等待
# 调用 0 完成：f0.result() == 'agent 0 call 0 done'；调用 2 仍在等调用 1
# 调用 1 完成：调用 2 开始
f2.result()  ->  'agent 0 call 2 done'
```

### Part 2 —— 多个 agent，各自独立

现在多个 agent 共用一个调度器，每个 agent 都在自己的线程上调用 `process_request`，和其他 agent 同时进行。一次调用由 `(agent_id, call_id)` 这一对值标识：两个 agent 里相同的 `call_id` 是两次不同的调用；`deps` 总是指请求所属 agent 自己的调用。Part 1 的规则对每个 agent 分别成立，此外：

1. agent 之间互相独立：一个 agent 的调用无论是慢、阻塞还是失败，都不会延迟另一个 agent 的任何调用。
2. 并发的 `process_request` 调用不能互相干扰：调度器接受的每个调用都恰好执行一次，每个 Future 最终都会完成。

例如：

```text
slow = d.process_request(ToolRequest(0, 0))                # agent 0 的线程；这个工具调用要阻塞好几分钟
a = d.process_request(ToolRequest(1, 0))                   # agent 1 的线程，同一时刻
b = d.process_request(ToolRequest(1, 1, deps=(0,)))
b.result()  ->  'agent 1 call 1 done'                      # 此时 slow 仍在运行
```

### Part 3 —— 全局并发上限

实现 `LimitedToolDispatcher`。它的行为和 Part 2 相同，只多一条规则：任何时刻，所有 agent 加在一起，最多只能有 `max_concurrency` 个工具调用在运行。调用的依赖全部完成后，它就*就绪*（ready）了。只要正在运行的调用少于 `max_concurrency` 个，就绪的调用就立刻开始；多个就绪调用在等空闲槽位（slot）时，按变为就绪的先后顺序开始。还没就绪的调用不能占用槽位。

```py
class LimitedToolDispatcher(ToolDispatcher):
    def __init__(self, run_tool: Callable[[ToolRequest], str], max_concurrency: int): ...
```

例如，`max_concurrency = 2` 时：

```text
a = d.process_request(ToolRequest(0, 0))                # 开始：2 个槽位占用 1 个
b = d.process_request(ToolRequest(0, 1, deps=(0,)))     # 未就绪；等待，不占槽位
c = d.process_request(ToolRequest(1, 0))                # 开始：2 个槽位全部占用
e = d.process_request(ToolRequest(2, 0))                # 已就绪，但没有空闲槽位：等一个槽位空出来
# (0, 0) 完成：(0, 1) 变为就绪，但 (2, 0) 就绪得更早，拿到这个槽位
# (1, 0) 完成：(0, 1) 拿到槽位
```

## 参考解答

<details>
<summary>展开参考解答</summary>

写代码前值得和面试官确认两件事。第一，调度器能不能为每次调用开一个线程，还是必须用线程池；Part 3 用固定大小的线程池解决了这个问题。第二，依赖失败时，依赖它的调用该怎么办；这里它们不执行，直接以 `DependencyError` 失败。

### Part 1

最容易想到的设计恰恰是陷阱：每个请求一来就提交给线程池，让任务在 worker 里等待依赖的 Future。这样会有线程白白耗在等待上；一旦有并发上限，它还占着一个本可以给就绪调用用的槽位。所以我们改成只在调用就绪时才启动它。每个等待中的调用记着自己还有几个依赖没完成。每个依赖上用 `Future.add_done_callback` 挂一个回调，依赖完成时回调把计数减一，把计数减到零的那个回调负责启动这次调用。因此，不管是 worker 线程完成了一个依赖，还是调用方取消了这个依赖，完成它的一方都会推动依赖它的调用往前走，任何地方都不需要轮询。

一把锁保护调度器的 Future 表和这些计数器。有两条规则保证不会死锁。第一，持有锁时绝不调用 `add_done_callback`：如果 Future 已经完成，回调会立刻在当前线程里执行，而回调自己也要拿这把锁。第二，启动调用也放在锁外。这样普通的 `Lock` 就够了，不需要 `RLock`。

```python
import threading
from concurrent.futures import Future
from typing import Callable, Dict, List, NamedTuple, Sequence, Tuple


class ToolRequest(NamedTuple):
    agent_id: int
    call_id: int               # unique within its agent only
    deps: Sequence[int] = ()   # call_ids of the same agent, each already submitted


class DependencyError(Exception):
    """A dependency failed or was cancelled, so this call never ran."""


class ToolDispatcher:
    # every call gets its Future at once and is launched only when its last unfinished dependency completes
    # so no thread ever sits waiting for a dependency: a launched call can run straight away
    # we count the unfinished dependencies of each waiting call, and add_done_callback counts them down
    def __init__(self, run_tool: Callable[[ToolRequest], str]):
        self.run_tool = run_tool
        self._lock = threading.Lock()  # guards _futures and every waiting call's counter
        self._futures: Dict[Tuple[int, int], Future] = {}  # (agent_id, call_id) -> its Future

    def process_request(self, request: ToolRequest) -> "Future[str]":
        """Returns at once; the Future resolves to run_tool(request) once every dependency has completed."""
        key = (request.agent_id, request.call_id)  # warning: call_id is unique only within an agent
        future: Future = Future()
        # first we register the call and look up its dependencies, atomically
        with self._lock:
            if key in self._futures:
                raise ValueError(f"call {key} was already submitted")
            dep_keys = [(request.agent_id, dep) for dep in request.deps]
            missing = [dep_key for dep_key in dep_keys if dep_key not in self._futures]
            if missing:
                raise ValueError(f"call {key} depends on unknown calls {missing}")
            dep_futures = [self._futures[dep_key] for dep_key in dep_keys]
            self._futures[key] = future
        if not dep_futures:
            self._launch(request, future, dep_failed=False)
            return future
        # then each dependency counts down when it completes, and the last one launches the call
        waiting = {'n_left': len(dep_futures), 'failed': False}

        def on_dep_done(dep: Future) -> None:
            with self._lock:
                waiting['n_left'] -= 1
                waiting['failed'] |= dep.cancelled() or dep.exception() is not None
                is_last = waiting['n_left'] == 0
            if is_last:  # warning: launch outside the lock, the launch can run more callbacks that take it
                self._launch(request, future, waiting['failed'])

        for dep in dep_futures:
            # warning: never under self._lock, a done dep runs on_dep_done right here and it takes the lock
            dep.add_done_callback(on_dep_done)
        return future

    def _launch(self, request: ToolRequest, future: Future, dep_failed: bool) -> None:
        # warning: one thread per ready call, not ThreadPoolExecutor(), whose default max_workers is a hidden cap
        threading.Thread(target=self._run, args=(request, future, dep_failed), daemon=True).start()

    def _run(self, request: ToolRequest, future: Future, dep_failed: bool) -> None:
        if not future.set_running_or_notify_cancel():
            return  # the caller cancelled it while it waited; its dependents see a cancelled dependency
        if dep_failed:
            future.set_exception(DependencyError(f"a dependency of {request[:2]} did not succeed"))
            return
        try:
            result = self.run_tool(request)
        except Exception as exc:  # warning: an exception must land in the Future, or its dependents wait forever
            future.set_exception(exc)
        else:
            future.set_result(result)  # this runs the done-callbacks, which launch the dependents
```

有 $d$ 个依赖的请求要做 $O(d)$ 的工作，外加启动一个线程；每条依赖边恰好触发一次回调。

### Part 2

Part 1 的调度器已经是这一部分的答案。它的所有数据都以 `(agent_id, call_id)` 为键。登记调用和查找依赖在同一把锁下完成，所以并发的 `process_request` 既不会丢失条目，也不会看到登记到一半的状态。就绪的调用有自己的线程，从不排在任何东西后面，所以一个 agent 的慢调用不会延迟其他 agent 的调用。计数器要在锁内更新，因为不同依赖的回调在不同的 worker 线程上运行，可能在同一时刻触发：不加保护的 `n_left -= 1` 可能少减一次，这次调用就永远不会启动。

### Part 3

`ThreadPoolExecutor(max_workers=max_concurrency)` 本身就是这个上限：worker 最多这么多个，所以所有 agent 加起来，同时运行的工具调用也最多这么多个。调用只在就绪后才进入线程池，所以没有 worker 会守着某个依赖空等。线程池内部的队列是 FIFO，正好保证就绪调用“按变为就绪的先后顺序”开始。只需要改 `_launch`。如果在 Part 1 每次调用一个线程的方案里，用 `threading.Semaphore(max_concurrency)` 把 `run_tool` 包起来，也能限制运行中的调用数，但每个等待中的调用都会留下一个干等着的线程。

```python
from concurrent.futures import ThreadPoolExecutor


class LimitedToolDispatcher(ToolDispatcher):
    # a pool of max_concurrency workers is the global cap, shared by every agent
    # a call reaches the pool only once it is ready, so a worker never holds a slot while waiting for a dependency
    # the pool's queue is FIFO, so calls waiting for a slot start in the order they became ready
    def __init__(self, run_tool: Callable[[ToolRequest], str], max_concurrency: int):
        super().__init__(run_tool)
        self._pool = ThreadPoolExecutor(max_workers=max_concurrency)

    def _launch(self, request: ToolRequest, future: Future, dep_failed: bool) -> None:
        # warning: submitting at process_request time, then waiting for deps inside the worker, wastes the slot
        self._pool.submit(self._run, request, future, dep_failed)
```

### 追问

- 在全局上限之外，再给每个 agent 加一个上限：每个 agent 维护一个就绪调用的 FIFO 队列和一个运行中调用的计数；空闲的 worker 按轮转（round-robin）顺序，从还没达到自身上限的 agent 中选下一个。
- 关闭（shutdown）：先拒绝新请求，再调用 `self._pool.shutdown(wait=True)`；Part 1 的方案则要把线程存进列表，再逐个 join。
- `future.result(timeout=...)` 只能让调用方不再等待；要停下正在运行的工具，需要工具自己配合，比如在步骤之间检查一个 `threading.Event`。
- 内存：`_futures` 会一直保留每次调用。调用的 Future 已完成、并且 agent 保证不再引用这次调用时，就可以删掉它的条目；agent 的会话结束时也可以删。
- 跨 agent 的依赖：`deps` 改用 `(agent_id, call_id)` 对作键，其他都不用变。
- 不用线程的变体：已知每次调用的耗时，离线算出每次调用的开始时刻。这是一个事件驱动的模拟，用两个堆：就绪调用按并列规则排序，运行中的调用按完成时刻排序；模拟从一个完成时刻直接跳到下一个完成时刻。

<details>
<summary>验证代码（可运行）</summary>

```python
import random
from concurrent.futures import CancelledError, wait


class FakeTool:
    """run_tool for the checks: a call whose key is held blocks until release(), and every start and end is logged."""

    def __init__(self, held=()):
        self.cond = threading.Condition()
        self.held = set(held)  # (agent_id, call_id) of calls that block until released
        self.failing = set()  # (agent_id, call_id) of calls that raise
        self.log = []  # ('start' | 'end', key), in the order they happened
        self.n_running = self.peak = 0

    def __call__(self, request):
        key = (request.agent_id, request.call_id)
        with self.cond:
            self.log.append(('start', key))
            self.n_running += 1
            self.peak = max(self.peak, self.n_running)
            self.cond.notify_all()
            self.cond.wait_for(lambda: key not in self.held)
            self.n_running -= 1
            self.log.append(('end', key))
            self.cond.notify_all()
        if key in self.failing:
            raise RuntimeError(f"tool {key} failed")
        return f"agent {key[0]} call {key[1]} done"

    def release(self, *keys):
        with self.cond:
            self.held -= set(keys)
            self.cond.notify_all()

    def until(self, predicate, timeout=5.0):
        # True as soon as predicate(self) holds, False if it still does not after `timeout` seconds
        with self.cond:
            return self.cond.wait_for(lambda: predicate(self), timeout)

    def started(self, key):
        return ('start', key) in self.log


def stays_unstarted(tool, key):
    # a short grace period: a wrongly launched call would have started by then
    return not tool.until(lambda t: t.started(key), timeout=0.05)


def done(agent_id, call_id):
    return f"agent {agent_id} call {call_id} done"


# --- Part 1: the statement's example ---
tool = FakeTool(held={(0, 0), (0, 1)})
d = ToolDispatcher(tool)
f0 = d.process_request(ToolRequest(0, 0))
f1 = d.process_request(ToolRequest(0, 1))
f2 = d.process_request(ToolRequest(0, 2, deps=(0, 1)))
assert tool.until(lambda t: t.started((0, 0)) and t.started((0, 1)))  # both run at once, though both block
assert not (f0.done() or f1.done() or f2.done()) and stays_unstarted(tool, (0, 2))
tool.release((0, 0))
assert f0.result(timeout=5) == done(0, 0) and stays_unstarted(tool, (0, 2))  # still waits for call 1
tool.release((0, 1))
assert f2.result(timeout=5) == done(0, 2)
assert tool.log.index(('end', (0, 1))) < tool.log.index(('start', (0, 2)))

# --- Part 1: rejected requests, failures and cancellation ---
for bad in (ToolRequest(0, 0), ToolRequest(0, 9, deps=(7,))):  # a reused call_id, an unknown dependency
    try:
        d.process_request(bad)
        assert False, f"expected ValueError for {bad}"
    except ValueError:
        pass
assert d.process_request(ToolRequest(1, 0)).result(timeout=5) == done(1, 0)  # same call_id, another agent: fine

tool = FakeTool(held={(0, 0)})
tool.failing = {(0, 0)}
d = ToolDispatcher(tool)
fa = d.process_request(ToolRequest(0, 0))
fb = d.process_request(ToolRequest(0, 1, deps=(0,)))
fc = d.process_request(ToolRequest(0, 2, deps=(1,)))
tool.release((0, 0))
for fut, exc in ((fa, RuntimeError), (fb, DependencyError), (fc, DependencyError)):  # the failure travels down
    try:
        fut.result(timeout=5)
        assert False, "expected an exception"
    except exc:
        pass
assert not tool.started((0, 1)) and not tool.started((0, 2))

tool = FakeTool(held={(0, 0)})
d = ToolDispatcher(tool)
fa = d.process_request(ToolRequest(0, 0))
fb = d.process_request(ToolRequest(0, 1, deps=(0,)))
fc = d.process_request(ToolRequest(0, 2, deps=(1,)))
assert fb.cancel()  # still waiting for (0, 0), so it can be cancelled
tool.release((0, 0))
assert fa.result(timeout=5) == done(0, 0)
try:
    fb.result(timeout=5)
    assert False, "expected CancelledError"
except CancelledError:
    pass
try:
    fc.result(timeout=5)
    assert False, "expected DependencyError"
except DependencyError:
    pass
assert not tool.started((0, 1)) and not tool.started((0, 2))

# --- Part 2: one blocked agent never delays another ---
tool = FakeTool(held={(0, 0)})
d = ToolDispatcher(tool)
slow = d.process_request(ToolRequest(0, 0))
fast = [d.process_request(ToolRequest(1, i, deps=(i - 1,) if i else ())) for i in range(5)]
assert fast[-1].result(timeout=5) == done(1, 4) and not slow.done()
tool.release((0, 0))
assert slow.result(timeout=5) == done(0, 0)


# --- Parts 2 and 3: many agent threads submitting at once, against the rules checked on the log ---
def random_agent_plan(rng, n_calls):
    # call i of an agent depends on up to 3 earlier calls of the same agent
    return [ToolRequest(0, i, tuple(sorted(rng.sample(range(i), rng.randint(0, min(3, i)))))) for i in range(n_calls)]


def run_agents(dispatcher, plans):
    # one thread per agent, all released together by a Barrier, each submitting its own plan in order
    start_line = threading.Barrier(len(plans))
    futures = {}

    def agent(agent_id, plan):
        start_line.wait()
        for request in plan:
            futures[(agent_id, request.call_id)] = dispatcher.process_request(request._replace(agent_id=agent_id))

    threads = [threading.Thread(target=agent, args=(a, plan)) for a, plan in enumerate(plans)]
    for thread in threads:
        thread.start()
    for thread in threads:
        thread.join()
    not_done = wait(futures.values(), timeout=20).not_done
    assert not not_done, f"{len(not_done)} calls never finished"
    return futures


def check_log(tool, plans, futures):
    # independent of the dispatcher: every call ran exactly once, after every one of its dependencies ended
    position = {entry: i for i, entry in enumerate(tool.log)}
    assert len(position) == len(tool.log) == 2 * sum(len(plan) for plan in plans)  # nothing ran twice
    for agent_id, plan in enumerate(plans):
        for request in plan:
            key = (agent_id, request.call_id)
            assert futures[key].result() == done(*key)
            for dep in request.deps:
                assert position[('end', (agent_id, dep))] < position[('start', key)], (key, dep)


rng = random.Random(7)
for trial in range(5):
    plans = [random_agent_plan(rng, 40) for _ in range(8)]
    tool = FakeTool()
    futures = run_agents(ToolDispatcher(tool), plans)
    check_log(tool, plans, futures)
    for limit in (1, 3):
        tool = FakeTool()
        futures = run_agents(LimitedToolDispatcher(tool, limit), plans)
        check_log(tool, plans, futures)
        assert tool.peak <= limit, (limit, tool.peak)

# --- Part 3: the statement's example, step by step ---
tool = FakeTool(held={(0, 0), (1, 0), (2, 0), (0, 1)})
d = LimitedToolDispatcher(tool, max_concurrency=2)
a = d.process_request(ToolRequest(0, 0))
b = d.process_request(ToolRequest(0, 1, deps=(0,)))
c = d.process_request(ToolRequest(1, 0))
e = d.process_request(ToolRequest(2, 0))
assert tool.until(lambda t: t.started((0, 0)) and t.started((1, 0)))  # (0, 1) holds no slot while it waits
assert stays_unstarted(tool, (2, 0)) and tool.n_running == 2
tool.release((0, 0))
assert tool.until(lambda t: t.started((2, 0)))  # it has been ready longer than (0, 1)
assert stays_unstarted(tool, (0, 1))
tool.release((1, 0))
assert tool.until(lambda t: t.started((0, 1)))
tool.release((2, 0), (0, 1))
assert [f.result(timeout=5) for f in (a, b, c, e)] == [done(0, 0), done(0, 1), done(1, 0), done(2, 0)]
assert tool.peak == 2

# --- Part 3: a waiting call must not hold a slot, and ready calls start in the order they became ready ---
tool = FakeTool(held={(0, 0)})
d = LimitedToolDispatcher(tool, max_concurrency=2)
a = d.process_request(ToolRequest(0, 0))
waiters = [d.process_request(ToolRequest(0, i, deps=(0,))) for i in range(1, 4)]
other = d.process_request(ToolRequest(1, 0))
assert other.result(timeout=5) == done(1, 0)  # starts while (0, 0) still blocks the other slot
tool.release((0, 0))
assert [f.result(timeout=5) for f in waiters] == [done(0, i) for i in range(1, 4)]

tool = FakeTool(held={(9, 0)})
d = LimitedToolDispatcher(tool, max_concurrency=1)
blocker = d.process_request(ToolRequest(9, 0))
queued = [d.process_request(ToolRequest(a, 0)) for a in (3, 1, 2)]  # ready in this order, none sorted by id
assert tool.until(lambda t: t.started((9, 0)))
tool.release((9, 0))
wait(queued, timeout=5)
assert [key for kind, key in tool.log if kind == 'start'] == [(9, 0), (3, 0), (1, 0), (2, 0)]
print("all checks passed")
```

</details>

</details>
