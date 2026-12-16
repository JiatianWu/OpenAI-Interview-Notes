# agent 工具调用的并发调度器

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 · Python 并发 | ★★★☆☆ | 中等 | SWE · RE · Infra Eng | concurrency, threading, futures, dag | 3 个部分 / 60 分钟 | 电话面 |
<!-- meta:end -->

## 题目

一个编程 agent 产品同时运行多个 *agent*，每个 agent 各自在独立的线程中运行。系统的工作方式如下：

- 每个 agent 通过发起*工具调用任务*（tool call，简称*任务*）来完成工作，例如修改文件、运行测试或执行 lint 检查。
- 一个任务可以*依赖*（depend on）同一个 agent 之前已提交的若干任务：在所有前置依赖任务全部完成之前，该任务不能开始执行。
- agent 与底层工具之间有一个*调度器*（dispatcher）。调度器接收每个工具调用请求，并立即返回一个 `concurrent.futures.Future[str]` 占位对象（稍后用于承载该任务的执行结果）；任务本身则在后台由调度器选择的线程执行。
- 本题仅允许使用 Python 标准库。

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

底层工具是一个阻塞函数 `run_tool(request) -> str`，通过构造函数传入调度器；它可能耗时任意长，也可能抛出异常。在下文的示例中，`run_tool` 返回 `f"agent {agent_id} call {call_id} done"`。

<details>
<summary>English Original</summary>

A coding-agent product runs several *agents* at once, each on its own thread. An agent works by issuing *tool calls* — edit a file, run the tests, run a linter — and a tool call may *depend on* earlier tool calls of the same agent: it must not start until each of them has completed. A *dispatcher* sits between the agents and the tools. It receives each tool call as a request and immediately hands back a `concurrent.futures.Future[str]`, a placeholder that later holds the call's result; the call itself runs in the background on a thread of the dispatcher's choosing. Only the Python standard library may be used.

The tool itself is a blocking function `run_tool(request) -> str` given to the dispatcher's constructor; it may take any amount of time and may raise. In the examples below `run_tool` returns `f"agent {agent_id} call {call_id} done"`.

</details>

### Part 1 —— 单个 agent

为单个 agent 实现 `ToolDispatcher`：该 agent 只从同一个线程提交任务。

```py
class ToolDispatcher:
    def __init__(self, run_tool: Callable[[ToolRequest], str]): ...
    def process_request(self, request: ToolRequest) -> "Future[str]":
        """Returns at once; the Future resolves to run_tool(request) once every dependency has completed."""
```

1. `process_request` 立即返回，既不等待当前任务执行，也不等待其依赖任务完成。
2. 每个任务都在调用方以外的线程上执行 `run_tool(request)`，且必须等到所有依赖任务的 Future 都正常完成并产出结果后才开始执行。执行完毕后，该任务的 Future 会保存 `run_tool` 的返回值，或保存 `run_tool` 抛出的异常。
3. 一旦某个任务的全部依赖都已完成，该任务就立即开始执行，不会等待其他无关任务；因此互相独立的任务会并发运行。
4. 如果某个依赖任务抛出异常或被取消，依赖它的后续任务将永远不会执行，其 Future 会抛出 `DependencyError`。当任务仍在等待依赖时，调用方可以通过 `Future.cancel()` 取消它的 Future，被取消的任务同样永远不会执行。
5. 如果当前 agent 已经提交过相同的 `call_id`，或者某个依赖指向尚未提交的 `call_id`，`process_request` 必须抛出 `ValueError`。由此保证依赖关系不会成环。

例如，当任务 0 和任务 1 都需要运行一段时间时：

```text
f0 = d.process_request(ToolRequest(0, 0))                # 立即返回；任务 0 开始
f1 = d.process_request(ToolRequest(0, 1))                # 立即返回；任务 1 与任务 0 同时运行
f2 = d.process_request(ToolRequest(0, 2, deps=(0, 1)))   # 立即返回；任务 2 等待
# 任务 0 完成：f0.result() == 'agent 0 call 0 done'；任务 2 仍在等任务 1
# 任务 1 完成：任务 2 开始
f2.result()  ->  'agent 0 call 2 done'
```

<details>
<summary>English Original</summary>

Implement `ToolDispatcher` for a single agent that submits its calls from one thread.

1. `process_request` never waits for the call, or for its dependencies, to run.
2. A call runs `run_tool(request)` on a thread other than the caller's, only after the Future of every dependency has completed with a result. Its Future then holds `run_tool`'s return value, or the exception `run_tool` raised.
3. A call whose dependencies have all completed starts at once; it never waits for unrelated calls, so independent calls run at the same time.
4. If a dependency raised, or was cancelled, the call never runs and its Future raises `DependencyError`. A caller may cancel a Future (`Future.cancel()`) while its call still waits for dependencies; that call then never runs.
5. `process_request` raises `ValueError` for a `call_id` this agent already submitted, or for a dependency that names a `call_id` not yet submitted. Dependencies therefore never form a cycle.

Example, where calls 0 and 1 each take a while:

```text
f0 = d.process_request(ToolRequest(0, 0))                # returns at once; call 0 starts
f1 = d.process_request(ToolRequest(0, 1))                # returns at once; call 1 runs alongside call 0
f2 = d.process_request(ToolRequest(0, 2, deps=(0, 1)))   # returns at once; call 2 waits
# call 0 finishes:  f0.result() == 'agent 0 call 0 done'; call 2 still waits for call 1
# call 1 finishes:  call 2 starts
f2.result()  ->  'agent 0 call 2 done'
```

</details>

### Part 2 —— 多个 agent，各自独立

现在多个 agent 共用同一个调度器，每个 agent 各自在独立线程上并发调用 `process_request`。每个工具调用任务由二元组 `(agent_id, call_id)` 唯一标识：不同 agent 下相同的 `call_id` 代表不同的任务，且 `deps` 始终只引用当前请求所属 agent 自己的任务。Part 1 的所有规则对每个 agent 分别成立，同时还需满足：

1. agent 之间互相独立：某个 agent 的任务无论是执行缓慢、阻塞还是失败，都不能延迟其他 agent 的任何任务。
2. 并发调用 `process_request` 时不能互相干扰：调度器接收的每一个任务都恰好执行一次，对应的每个 Future 最终都会完成。

例如：

```text
slow = d.process_request(ToolRequest(0, 0))                # agent 0 的线程；这个工具调用任务要阻塞好几分钟
a = d.process_request(ToolRequest(1, 0))                   # agent 1 的线程，同一时刻
b = d.process_request(ToolRequest(1, 1, deps=(0,)))
b.result()  ->  'agent 1 call 1 done'                      # 此时 slow 仍在运行
```

<details>
<summary>English Original</summary>

Several agents now share one dispatcher, each calling `process_request` from its own thread, at the same time as the others. A call is identified by the pair `(agent_id, call_id)`: the same `call_id` in two agents names two different calls, and `deps` always refers to calls of the request's own agent. The rules of Part 1 hold per agent, and in addition:

1. Agents are independent: a slow, blocked or failing call of one agent never delays a call of another.
2. Concurrent `process_request` calls must not interfere: every accepted call runs exactly once, and every Future eventually completes.

Example:

```text
slow = d.process_request(ToolRequest(0, 0))                # agent 0's thread; this tool call blocks for minutes
a = d.process_request(ToolRequest(1, 0))                   # agent 1's thread, at the same moment
b = d.process_request(ToolRequest(1, 1, deps=(0,)))
b.result()  ->  'agent 1 call 1 done'                      # while slow is still running
```

</details>

### Part 3 —— 全局并发上限

实现 `LimitedToolDispatcher`。它在 Part 2 行为的基础上增加一条全局并发限制：

- 任意时刻，所有 agent 加在一起最多只能有 `max_concurrency` 个工具调用任务同时运行。
- 当某个任务的全部依赖都已完成时，该任务进入*就绪*（ready）状态。
- 只要当前正在运行的任务数少于 `max_concurrency`，就绪任务就立即开始执行；多个就绪任务等待空闲槽位（slot）时，按变为就绪的先后顺序依次启动。
- 尚未就绪的任务不得占用并发槽位。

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

<details>
<summary>English Original</summary>

Implement `LimitedToolDispatcher`, a dispatcher with the behaviour of Part 2 under one extra rule: at most `max_concurrency` tool calls, over all agents together, may be running at any moment. A call is *ready* once all of its dependencies have completed. A ready call starts as soon as fewer than `max_concurrency` calls are running; ready calls waiting for a free slot start in the order in which they became ready. A call that is not yet ready must not take a slot.

Example, with `max_concurrency = 2`:

```text
a = d.process_request(ToolRequest(0, 0))                # starts: 1 of 2 slots busy
b = d.process_request(ToolRequest(0, 1, deps=(0,)))     # not ready; waits without taking a slot
c = d.process_request(ToolRequest(1, 0))                # starts: 2 of 2 slots busy
e = d.process_request(ToolRequest(2, 0))                # ready, but no slot free: waits for one
# (0, 0) finishes: (0, 1) becomes ready, but (2, 0) has been ready longer and takes the slot
# (1, 0) finishes: (0, 1) takes the slot
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码前值得和面试官确认两件事：

- 调度器是否允许为每个工具调用任务单独起一个线程，还是必须使用线程池（Part 3 用固定大小的线程池明确了这一点）。
- 当某个依赖任务失败时，依赖它的下游任务该如何处理（本题约定不执行下游任务，直接令其以 `DependencyError` 失败）。

<details>
<summary>English Original</summary>

Worth confirming before coding: whether the dispatcher may start a thread per call or must use a pool (Part 3 settles it with a fixed pool), and what a failed dependency means for its dependents (here they fail with `DependencyError` without running).

</details>

### Part 1

**思路**：最容易想到的做法恰恰是个陷阱：每收到一个请求就直接提交给线程池，让 worker 线程在内部等待依赖任务的 Future。这样会白白占用一个线程去干等；一旦有并发上限，等待中的任务还会占着本可以分给就绪任务的槽位。所以任务只在就绪之后才拿到线程，在此之前没有任何东西为它等待或轮询：每个依赖的 Future 完成时把任务的计数减一，最后一个依赖负责启动任务；如果有依赖失败或被取消，就让任务失败。

**`process_request(request)`** 从不阻塞：

1. 在锁内，它拒绝该 agent 已经提交过的 `call_id`，查出每个依赖的 Future，遇到未知的依赖就拒绝（`dict.fromkeys` 会去掉重复列出的依赖），全部通过之后才把新的 Future 存进 `_futures`。所以被拒绝的请求不会留下任何痕迹。
2. 没有依赖的任务立即启动。
3. 否则 `remaining` 从依赖的个数开始，`add_done_callback` 在每个依赖的 Future 上注册 `on_dep_done`，任务进入等待，新的 Future 立即返回。

**`on_dep_done(dep)`** 对每个依赖运行一次，运行在完成这个依赖的线程上（例如执行它的 worker 线程，或者取消它的调用方：`cancel()` 同样会运行完成回调）；如果依赖在注册时已经完成，就在 `add_done_callback` 内部立即运行。它在锁内把 `remaining` 减一，并在 `dep_failed` 中记下 `dep` 是否失败或被取消。把 `remaining` 减到零的那次回调随后在锁外处理这个任务：

- 如果有依赖失败或被取消，就立即以 `DependencyError` 结束这个 Future，不起线程，也不占线程池槽位。它先调用 `set_running_or_notify_cancel()`：如果调用方已经取消了这个 Future，它返回 `False`，Future 保持取消状态，因为对已取消的 Future 调用 `set_exception` 会抛出异常；
- 否则调用 `_launch`，除非调用方在任务等待期间取消了这个 Future。

**`_launch` 与 `_run`**：`_launch` 为每个就绪任务起一个线程。`_run` 再调用一次 `set_running_or_notify_cancel()`，因为调用方可能在启动之后、开始运行之前取消；它返回 `True` 之后，Future 处于运行状态，再也不能被取消。然后 `_run` 调用 `run_tool`，存下返回值或抛出的异常：如果异常逃出去，Future 永远不会完成，依赖它的任务就会永远等下去。结束 Future 会运行它的完成回调，也就是下游任务的 `on_dep_done`，已完成的任务就是这样推动下游任务前进的。

**例子**：任务 0 和任务 1 会一直阻塞，直到我们放行。每个事件之后的状态如下：

```text
f0：请求 (0, 0)               没有依赖：启动，开始运行
f1：请求 (0, 1)               没有依赖：启动，开始运行
f2：请求 (0, 2)，依赖 (0, 1)  remaining = 2，在 f0 和 f1 上各注册一个 on_dep_done
任务 0 结束                   on_dep_done：remaining = 1，任务 2 继续等待
任务 1 结束                   on_dep_done：remaining = 0，没有失败：启动任务 2，开始运行
```

**一把锁，不会死锁**：一把锁保护 `_futures` 和所有计数器。它是普通的 `Lock` 而不是 `RLock`，持有锁的线程如果再去申请它，就会永远等待自己；两条规则避免了这种情况。持有锁时绝不调用 `add_done_callback`：如果依赖的 Future 已经完成，回调会在当前线程里立即运行，而回调自己也要拿这把锁。最后那次回调也只在释放锁之后才处理任务：`set_exception` 会在当前线程里立即运行这个 Future 自己的完成回调，也就是它的下游任务的 `on_dep_done`，它们同样要拿这把锁；启动放在锁外，只是让锁持有得尽量短。

```python
import threading
from concurrent.futures import Future
from typing import Callable, Dict, NamedTuple, Sequence, Tuple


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
        # first we register the call and validate/deduplicate its dependencies in one pass, atomically
        with self._lock:
            if key in self._futures:
                raise ValueError(f"call {key} was already submitted")
            dep_futures = []
            for dep in dict.fromkeys(request.deps):
                dep_key = (request.agent_id, dep)
                if dep_key not in self._futures:
                    raise ValueError(f"call {key} depends on unknown call {dep_key}")
                dep_futures.append(self._futures[dep_key])
            self._futures[key] = future
        if not dep_futures:
            self._launch(request, future)
            return future
        # then each dependency counts down when it completes, and the last one launches (or fails) the call
        remaining, dep_failed = len(dep_futures), False

        def on_dep_done(dep: Future) -> None:
            """Records one completed dependency; when none remain, launches request or fails future
            with DependencyError (unless future was already cancelled)."""
            nonlocal remaining, dep_failed
            with self._lock:
                remaining -= 1
                dep_failed |= dep.cancelled() or dep.exception() is not None
                is_last, failed = (remaining == 0), dep_failed
            if is_last:  # warning: act outside the lock, completing or launching can trigger callbacks that take it
                if failed:
                    if future.set_running_or_notify_cancel():
                        future.set_exception(DependencyError(f"a dependency of {key} did not succeed"))
                elif not future.cancelled():
                    self._launch(request, future)

        for dep in dep_futures:
            # warning: never under self._lock, a done dep runs on_dep_done right here and it takes the lock
            dep.add_done_callback(on_dep_done)
        return future

    def _launch(self, request: ToolRequest, future: Future) -> None:
        """Starts a daemon thread to run a ready request."""
        # warning: one thread per ready call, not ThreadPoolExecutor(), whose default max_workers is a hidden cap
        threading.Thread(target=self._run, args=(request, future), daemon=True).start()

    def _run(self, request: ToolRequest, future: Future) -> None:
        """Executes run_tool(request) unless future was cancelled, storing its result or exception."""
        if not future.set_running_or_notify_cancel():
            return  # the caller cancelled it while it waited; its dependents see a cancelled dependency
        try:
            result = self.run_tool(request)
        except Exception as exc:  # warning: an exception must land in the Future, or its dependents wait forever
            future.set_exception(exc)
        else:
            future.set_result(result)  # this runs the done-callbacks, which launch the dependents
```

**代价**：每个包含 $d$ 个依赖的请求只做 $O(d)$ 的工作外加启动一个线程；每条依赖边恰好触发一次回调。

<details>
<summary>English Original</summary>

**The idea.** The obvious design is a trap: submit every request to a thread pool at once and let the job wait for
its dependencies' Futures inside the worker. That spends a thread on waiting, and under any cap it holds a slot
that a ready call could have used. Instead a call gets a thread only once it is ready, and until then nothing waits
or polls for it: each dependency counts the call down when its Future completes, and the last one launches the
call, or fails it if some dependency failed or was cancelled.

**`process_request(request)`** never blocks:

1. Under the lock, it rejects a `call_id` the agent already submitted, looks up the Future of every dependency and
   rejects an unknown one (`dict.fromkeys` drops a dependency listed twice), and only then stores the new Future in
   `_futures`. A rejected request therefore leaves nothing behind.
2. A call without dependencies is launched at once.
3. Otherwise `remaining` starts at the number of dependencies, `add_done_callback` registers `on_dep_done` on the
   Future of each one, and the new Future is returned while the call waits.

**`on_dep_done(dep)`** runs once for each dependency, on whichever thread completes that dependency (for instance
the worker that ran it, or a caller that cancelled it: `cancel()` runs the done-callbacks too), or at once inside
`add_done_callback` if the dependency is already done. Under the lock it decrements `remaining` and records in
`dep_failed` whether `dep` failed or was cancelled. The callback that brings `remaining` to zero then acts, outside
the lock:

- if some dependency failed or was cancelled, it fails the Future with `DependencyError` at once, without a thread
  or a pool slot. It calls `set_running_or_notify_cancel()` first, which returns `False` if the caller has already
  cancelled the Future, and the Future then stays cancelled: `set_exception` on a cancelled Future would raise;
- otherwise it calls `_launch`, unless the caller has cancelled the Future while it waited.

**`_launch` and `_run`.** `_launch` starts one thread per ready call. `_run` calls `set_running_or_notify_cancel()`
again, since the caller may cancel between the launch and the start; once it returns `True` the Future is running
and can no longer be cancelled. Then `_run` calls `run_tool` and stores its result, or the exception it raised: an
exception that escaped would leave the Future unfinished, and its dependents would wait forever. Completing the
Future runs its done-callbacks, the `on_dep_done` of its dependents, and that is how a finished call drives its
dependents forward.

**The example**, with calls 0 and 1 blocking until we let them finish:

```text
f0: request (0, 0)               no dependencies: launched, starts
f1: request (0, 1)               no dependencies: launched, starts
f2: request (0, 2), deps (0, 1)  remaining = 2, on_dep_done registered on f0 and on f1
call 0 finishes                  on_dep_done: remaining = 1, call 2 still waits
call 1 finishes                  on_dep_done: remaining = 0, no failure: call 2 launched, starts
```

**One lock, no deadlock.** One lock guards `_futures` and the counters. It is a plain `Lock`, not an `RLock`, so a
thread that asked for it while holding it would wait for itself forever; two rules prevent that. We never call
`add_done_callback` under the lock, since on an already completed Future the callback runs at once, in this same
thread, and takes the lock itself. And the last callback acts only after releasing the lock, since `set_exception`
runs the Future's own done-callbacks, the `on_dep_done` of its dependents, at once in this thread, and they take
the lock too; launching outside it simply keeps the lock short.

**Cost.** Every request does $O(d)$ work for its $d$ dependencies plus one thread start, and each dependency edge
fires exactly one callback.

</details>

### Part 2

Part 1 的调度器本身就已经是答案。Part 2 的每条规则都由代码里已有的设计保证：

- **不同 agent 互不混淆**：`_futures` 以 `(agent_id, call_id)` 为键，请求的依赖也按它自己的 `agent_id` 查找，所以两个 agent 中相同的 `call_id` 对应两个不同的条目。
- **并发调用 `process_request` 互不干扰**：重复检查、依赖查找和登记都在同一个临界区里完成，所以并发的调用既不会丢失条目，也不会看到登记到一半的状态。
- **一个 agent 不会拖慢另一个**：就绪任务立即拿到自己的线程，从不排在任何东西后面，所以慢任务或阻塞的任务只占住它自己的线程，只拖住它自己的下游任务。
- **每个被接受的任务恰好启动或失败一次，所以它的 Future 一定会完成**：`remaining` 的减一都在锁内进行，所以恰好有一次回调看到它减到零。没有这把锁就会出错：不同依赖的回调运行在不同的 worker 线程上，可能在同一时刻触发，而 `remaining -= 1` 是先读计数器、再写回。两次回调可能都读到 2、都写回 1，计数器永远到不了零，任务永远不会启动。

<details>
<summary>English Original</summary>

Part 1's dispatcher is already the answer. Each rule of Part 2 holds for a reason already in the code:

- **Agents never mix.** `_futures` is keyed by `(agent_id, call_id)`, and a request's dependencies are looked up
  under its own `agent_id`, so the same `call_id` in two agents names two different entries.
- **Concurrent `process_request` calls do not interfere.** The duplicate check, the lookup of the dependencies and
  the registration happen in one critical section, so no call can lose an entry or see half a registration.
- **No agent delays another.** A ready call gets its own thread at once and never queues behind anything, so a slow
  or blocked call holds up only its own thread and its own dependents.
- **Every accepted call is launched or failed exactly once, so its Future completes.** The decrements of
  `remaining` are made under the lock, so exactly one callback sees it reach zero. Without the lock this breaks:
  the callbacks of different dependencies run on different worker threads and may fire at the same instant, and
  `remaining -= 1` reads the counter, then writes it. Two callbacks could both read 2 and both write 1; the counter
  would never reach zero, and the call would never launch.

</details>

### Part 3

**线程池就是上限**：`ThreadPoolExecutor(max_workers=max_concurrency)` 最多只有这么多 worker，所以所有 agent 加起来同时运行的工具调用任务也不会超过这个数。只有 `_launch` 需要改：它把任务提交给线程池，而不是起一个线程。

**等待中的任务不占槽位**：任务只在被启动时才进入线程池，而启动只发生在它就绪之后，所以绝不会有 worker 占着槽位空等依赖。

**顺序**：`_launch` 恰好在任务变为就绪的那一刻运行，要么在 `process_request` 里，要么在它最后一个依赖的回调里，所以任务按变为就绪的先后进入线程池。线程池内部的队列是 FIFO，做完一个任务的 worker 会取走排得最久的那个。在例子里，`(2, 0)` 在提交时就进入队列，而 `(0, 1)` 要等 `(0, 0)` 结束时才进入队列，排在 `(2, 0)` 后面。所以 `(0, 0)` 空出来的 worker 取走 `(2, 0)`，`(0, 1)` 要等 `(1, 0)` 结束。

**为什么不用信号量**：在 Part 1 每个任务一个线程的方案里，用 `threading.Semaphore(max_concurrency)` 包住 `run_tool`，同样能限制同时运行的任务数，但每个等待槽位的任务都会留下一个挂起空等的线程。

```python
from concurrent.futures import ThreadPoolExecutor


class LimitedToolDispatcher(ToolDispatcher):
    # a pool of max_concurrency workers is the global cap, shared by every agent
    # a call reaches the pool only once it is ready, so a worker never holds a slot while waiting for a dependency
    # the pool's queue is FIFO, so calls waiting for a slot start in the order they became ready
    def __init__(self, run_tool: Callable[[ToolRequest], str], max_concurrency: int):
        super().__init__(run_tool)
        self._pool = ThreadPoolExecutor(max_workers=max_concurrency)

    def _launch(self, request: ToolRequest, future: Future) -> None:
        """Submits a ready request to the bounded worker pool."""
        # warning: submitting at process_request time, then waiting for deps inside the worker, wastes the slot
        self._pool.submit(self._run, request, future)
```

<details>
<summary>English Original</summary>

**The pool is the limit.** A `ThreadPoolExecutor(max_workers=max_concurrency)` has at most that many workers, so at
most that many tool calls run at once over all agents. Only `_launch` changes: it submits the call to the pool
instead of starting a thread.

**A waiting call takes no slot.** A call reaches the pool only when it is launched, which happens once it is ready,
so no worker ever sits on a dependency.

**Order.** `_launch` runs at the moment a call becomes ready, in `process_request` or in the callback of its last
dependency, so the calls enter the pool in the order they became ready. The pool's internal queue is FIFO, and a
worker that finishes a call takes the oldest queued one. In the example, `(2, 0)` enters the queue when it is
requested, while `(0, 1)` enters it only when `(0, 0)` finishes, behind `(2, 0)`. So the worker freed by `(0, 0)`
takes `(2, 0)`, and `(0, 1)` waits for `(1, 0)` to finish.

**Why not a semaphore.** A `threading.Semaphore(max_concurrency)` taken around `run_tool` in Part 1's per-call
threads would also cap the running calls, but it leaves one parked thread per waiting call.

</details>

### 变体：按轮同步调度

这次所有工具调用任务都预先给出：列表 `requests` 按提交顺序存放题目中的 `ToolRequest`。每个任务恰好占用一*轮*（round）。轮次从 1 开始编号，各轮同步推进：同一轮的任务都在这一轮开始时启动，都在这一轮结束时完成。任务不会失败。Part 1–3 的规则变为：

1. 在某一轮开始时，还没运行的任务只要所有依赖都在之前的轮次运行过，就是就绪的。所以任务永远不会和它的依赖在同一轮运行。
2. 每一轮最多运行 `max_concurrency` 个任务，所有 agent 合计；只要还有就绪任务在等，就不能空着槽位。就绪任务多于槽位时，按变为就绪的先后拿槽位：从更早的轮次起就绪的任务先拿；在同一轮开始时变为就绪的任务，按它们在 `requests` 中的顺序拿。
3. 出现下面任一情况时，`schedule_rounds` 抛出 `ValueError`：`max_concurrency < 1`；同一个 `(agent_id, call_id)` 出现两次；某个依赖所指的同一个 agent 的任务，没有在 `requests` 中更早出现。因此依赖关系不会成环。同一个依赖可以列出两次，效果和列一次相同。

返回值每轮一个列表，一直列到最后一个任务运行的那一轮。每个列表按拿到槽位的顺序，存放这一轮各任务的 `(agent_id, call_id)`。`requests` 为空时返回 `[]`。

```py
def schedule_rounds(requests: Sequence[ToolRequest], max_concurrency: int) -> list[list[tuple[int, int]]]:
    """Every call takes one round and at most max_concurrency calls run in a round.
    Returns the (agent_id, call_id) of the calls run in each round, in the order they take their slots."""
```

例如，`max_concurrency = 2` 时，每一行列出这一轮开始时就绪的任务（按拿槽位的顺序）和这一轮运行的任务：

```text
requests = [ToolRequest(0, 0), ToolRequest(0, 1, deps=(0,)), ToolRequest(0, 2, deps=(0,)),
            ToolRequest(1, 0), ToolRequest(1, 1), ToolRequest(1, 2, deps=(0, 1))]

round 1: ready (0, 0) (1, 0) (1, 1)  ->  runs (0, 0) (1, 0)    # 三个任务都已就绪；(1, 1) 没拿到槽位
round 2: ready (1, 1) (0, 1) (0, 2)  ->  runs (1, 1) (0, 1)    # (1, 1) 从第 1 轮起就在等
round 3: ready (0, 2) (1, 2)         ->  runs (0, 2) (1, 2)    # (1, 0) 和 (1, 1) 都运行过之后，(1, 2) 才就绪

schedule_rounds(requests, 2)  ->  [[(0, 0), (1, 0)], [(1, 1), (0, 1)], [(0, 2), (1, 2)]]
```

**思路**：所有任务都预先已知，各轮又同步推进，所以一遍就能算出调度表，不需要线程。做法是用 FIFO 就绪队列实现 *Kahn 拓扑排序*（Kahn's algorithm），再切成每轮最多 `max_concurrency` 个任务。

**`ready` 与每一轮**：第一遍扫描像 `process_request` 那样检查所有任务，并建好 `dependents`（每个任务对应等待它的那些任务）和 `n_unfinished_deps`。队列 `ready` 存放已就绪、还没运行的任务，等得最久的排在最前面；一开始它存放没有依赖的任务，按在 `requests` 中的顺序排列。每一轮：

1. 从 `ready` 的队首取出最多 `max_concurrency` 个任务，它们就是这一轮的任务，按拿到槽位的顺序排列；
2. 这些任务都在这一轮结束时完成，所以这时才把等待它们的任务的 `n_unfinished_deps` 减一。不能更早：在填这一轮时被释放的任务可能挤进同一轮，和它的依赖同轮运行；
3. 把计数减到零的任务排序后追加到 `ready` 的队尾，排序后就是它们在 `requests` 中的顺序。

同一个依赖列出两次时，它在 `n_unfinished_deps` 中计两次，在 `dependents` 中也出现两次，所以也会减两次。

**为什么这正是规则 2 的顺序**：没拿到槽位的任务留在队首，排在之后才被释放的所有任务前面；同一轮被释放的任务按在 `requests` 中的顺序排列。这就是 Part 3 中 FIFO 线程池按轮推进的形式。在例子里，每一轮开始时的 `ready` 正好是表中列出的就绪任务：第 2 轮时，`(1, 1)` 是第 1 轮剩下的，`(0, 0)` 释放的 `(0, 1)` 和 `(0, 2)` 排在它后面。

**陷阱**在顺序上：每一轮把就绪任务按在 `requests` 中的位置排序，看起来一样，但在例子里会让 `(0, 1)` 和 `(0, 2)` 先于 `(1, 1)` 运行，并且需要第四轮。

```python
from collections import deque


def schedule_rounds(requests: Sequence[ToolRequest], max_concurrency: int) -> list[list[tuple[int, int]]]:
    """Every call takes one round and at most max_concurrency calls run in a round.
    Returns the (agent_id, call_id) of the calls run in each round, in the order they take their slots."""
    # everything is known up front and the rounds run in lockstep, so one pass computes the schedule:
    # Kahn's topological sort with a FIFO queue of ready calls, cut into rounds of at most max_concurrency
    # a ready call left without a slot keeps its place, ahead of every call that becomes ready after it
    if max_concurrency < 1:
        raise ValueError("max_concurrency must be at least 1")
    # first we index the calls and check every dependency, as process_request does
    keys = [(request.agent_id, request.call_id) for request in requests]  # warning: call_id is unique per agent only
    index_of: dict[tuple[int, int], int] = {}  # (agent_id, call_id) -> its index in requests
    dependents: list[list[int]] = [[] for _ in requests]  # index -> indices of the calls that wait for it
    n_unfinished_deps = []
    for i, request in enumerate(requests):
        if keys[i] in index_of:
            raise ValueError(f"call {keys[i]} appears twice")
        for dep in request.deps:
            dep_key = (request.agent_id, dep)
            if dep_key not in index_of:
                raise ValueError(f"call {keys[i]} depends on {dep_key}, which does not come before it")
            dependents[index_of[dep_key]].append(i)
        n_unfinished_deps.append(len(request.deps))  # a dependency listed twice is counted, and counted down, twice
        index_of[keys[i]] = i
    # then every round takes the calls at the front of the queue, the longest-waiting first
    ready = deque(i for i in range(len(requests)) if n_unfinished_deps[i] == 0)
    rounds = []
    while ready:
        running = [ready.popleft() for _ in range(min(max_concurrency, len(ready)))]
        rounds.append([keys[i] for i in running])
        # they all finish at the end of the round, and the calls waiting for them count down
        newly_ready = []
        for i in running:
            for j in dependents[i]:
                n_unfinished_deps[j] -= 1  # warning: not before the round is filled, or j could join it
                if n_unfinished_deps[j] == 0:
                    newly_ready.append(j)
        ready.extend(sorted(newly_ready))  # warning: behind the calls that already wait, then in list order
    return rounds
```

**不会出现空轮**：`requests` 中第一个还没运行的任务只依赖排在它前面的任务，而这些任务都已经在之前的轮次运行过，所以它的 `n_unfinished_deps` 已经是零，正在 `ready` 中等待。因此循环 `while ready` 不会在所有任务运行完之前结束，并且 $n$ 个任务最多需要 $n$ 轮。

**代价**：每个任务进出队列各一次，每条依赖只减一次计数；再加上每轮对新就绪任务的排序，总时间是 $O(n \log n + e)$，其中 $e$ 是依赖的总数。

如果所有耗时都为 1，最后一条追问里的离线模拟就退化成这个做法：运行中的任务都在这一轮结束时完成，所以那里按结束时刻排序的运行堆变成一个普通列表；后释放的任务总排在先释放的任务后面，所以那里的就绪堆变成一个 FIFO 队列。

<details>
<summary>English Original</summary>

All tool calls are now known up front: a list `requests` holds the `ToolRequest`s of the problem statement in the order in which they were submitted. Every call takes exactly one *round*. Rounds are numbered from 1 and run in lockstep: the calls of a round all start when it begins and all finish when it ends, and no call fails. The rules of Parts 1–3 become:

1. A call that has not run is ready at the start of a round once each of its dependencies ran in an earlier round, so it never runs in the same round as one of them.
2. At most `max_concurrency` calls run in a round, over all agents together, and no slot stays free while a ready call waits. When more calls are ready, they take the slots in the order in which they became ready: a call ready since an earlier round goes first, and calls that became ready at the start of the same round go in their order in `requests`.
3. `schedule_rounds` raises `ValueError` if `max_concurrency < 1`, if the same `(agent_id, call_id)` appears twice, or if a dependency does not name a call of the same agent earlier in `requests`; the dependencies therefore never form a cycle. A dependency may be listed twice, which changes nothing.

The result has one list per round, up to the round in which the last call runs. Each list holds the `(agent_id, call_id)` of the round's calls in the order in which they took their slots. An empty `requests` gives `[]`.

Example, with `max_concurrency = 2`. Each line lists the calls ready at the start of the round, in the order in which they take slots, and the calls that run:

```text
requests = [ToolRequest(0, 0), ToolRequest(0, 1, deps=(0,)), ToolRequest(0, 2, deps=(0,)),
            ToolRequest(1, 0), ToolRequest(1, 1), ToolRequest(1, 2, deps=(0, 1))]

round 1: ready (0, 0) (1, 0) (1, 1)  ->  runs (0, 0) (1, 0)    # all three are ready; (1, 1) gets no slot
round 2: ready (1, 1) (0, 1) (0, 2)  ->  runs (1, 1) (0, 1)    # (1, 1) has waited since round 1
round 3: ready (0, 2) (1, 2)         ->  runs (0, 2) (1, 2)    # (1, 2) is ready once (1, 0) and (1, 1) ran

schedule_rounds(requests, 2)  ->  [[(0, 0), (1, 0)], [(1, 1), (0, 1)], [(0, 2), (1, 2)]]
```

**The idea.** All calls are known up front and the rounds run in lockstep, so one pass computes the schedule, with
no threads: Kahn's topological sort with a FIFO queue of ready calls, cut into rounds of at most `max_concurrency`
calls.

**`ready` and the rounds.** A first pass checks the calls as `process_request` does and builds `dependents` (for
each call, the calls that wait for it) and `n_unfinished_deps`. The queue `ready` holds the ready calls that have
not run yet, the longest-waiting first; at the start it holds the calls without dependencies, in their order in
`requests`. Each round:

1. takes up to `max_concurrency` calls from the front of `ready`: they are the round's calls, in slot order;
2. then, since they all finish at the end of the round, counts down `n_unfinished_deps` of every call that waits
   for them. Not earlier: a call freed while the round is being filled could join it, in the same round as its
   dependency;
3. appends the calls whose count reached zero to the back of `ready`, sorted, which is their order in `requests`.

A dependency listed twice is counted twice in `n_unfinished_deps` and appears twice in `dependents`, so it is also
counted down twice.

**Why this is the order of rule 2.** A call that found no free slot stays at the front, ahead of every call freed
after it, and the calls freed in the same round follow their order in `requests`. This is the round-by-round form
of Part 3's FIFO pool. In the example, `ready` at the start of each round is exactly the list of ready calls in the
table: in round 2, `(1, 1)` is left over from round 1, and `(0, 1)` and `(0, 2)`, freed by `(0, 0)`, are behind it.

**The trap** is the order: sorting the ready calls of every round by position in `requests` looks the same, but in
the example it runs `(0, 1)` and `(0, 2)` before `(1, 1)` and needs a fourth round.

**No round is empty.** The first call in `requests` that has not run yet depends only on calls earlier in the list,
and those have all run in earlier rounds, so its `n_unfinished_deps` is zero and it waits in `ready`. The loop
`while ready` therefore does not stop before every call has run, and $n$ calls take at most $n$ rounds.

**Cost.** Every call enters and leaves the queue once and every dependency is counted down once; with the sort of
the calls freed in each round, the schedule takes $O(n \log n + e)$ time for $e$ dependencies in total.

It is also the offline simulation of the last follow-up with every duration equal to one: the running calls all
finish at the end of the round, so its heap of running calls, ordered by finish time, becomes a plain list; and a
call freed later always queues behind those freed earlier, so its heap of ready calls becomes a FIFO queue.

</details>

### 追问

- 在全局上限之外，再为每个 agent 增加独立上限：每个 agent 各自维护一个就绪任务的 FIFO 队列和一个运行中任务计数；空闲的 worker 按轮转（round-robin）顺序，从尚未达到自身上限的 agent 中选取下一个任务。
- 优雅关闭（shutdown）：先拒绝新请求，再调用 `self._pool.shutdown(wait=True)`；若采用 Part 1 的每任务一线程方案，则需将创建的线程记录在列表中并逐一 `join`。
- `future.result(timeout=...)` 只会让调用方停止等待；要真正中止正在运行的工具，需要工具自身配合，例如在执行步骤之间检查一个 `threading.Event`。
- 内存回收：`_futures` 会一直保留历史任务的记录。一旦某个任务的 Future 已完成，且 agent 保证不再引用该任务（或 agent 会话结束时），即可从表中删除对应条目。
- 跨 agent 依赖：将 `deps` 改为以 `(agent_id, call_id)` 二元组作键即可，其余调度逻辑完全不变。
- 无线程的离线变体：已知每个任务的耗时，离线计算各任务的开始时刻。这是一个事件驱动模拟问题，可用两个堆实现：一个堆按并列规则排序所有就绪任务，另一个堆按结束时刻排序运行中的任务，模拟过程直接从一个结束时刻跳转到下一个结束时刻。

<details>
<summary>English Original</summary>

- A per-agent limit on top of the global one: one FIFO of ready calls per agent plus a counter of its running calls; a free worker takes the next agent, round-robin, among those below their own limit.
- Shutdown: reject new requests, then `self._pool.shutdown(wait=True)`; Part 1 would have to keep its threads in a list and join them.
- `future.result(timeout=...)` only stops the caller from waiting; stopping a running tool needs its cooperation, for example a `threading.Event` it checks between steps.
- Memory: `_futures` keeps every call forever. A call's entry can go once its Future is done and the agent promises not to name it again, or when the agent's session ends.
- Dependencies across agents: key `deps` by `(agent_id, call_id)` pairs; nothing else changes.
- Variant without threads: given each call's duration, compute every start time offline. That is an event-driven simulation with a heap of ready calls ordered by a tie-break and a heap of running calls by finish time, jumping from one finish time to the next.

</details>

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

# --- Part 3: failed or cancelled dependencies resolve immediately even when all pool slots are busy ---
tool = FakeTool(held={(9, 0)})
tool.failing = {(0, 0)}
d = LimitedToolDispatcher(tool, max_concurrency=1)
fa = d.process_request(ToolRequest(0, 0))
try:
    fa.result(timeout=5)
    assert False, "expected RuntimeError"
except RuntimeError:
    pass
blocker = d.process_request(ToolRequest(9, 0))
assert tool.until(lambda t: t.started((9, 0)))  # sole pool slot is now occupied
fb = d.process_request(ToolRequest(0, 1, deps=(0, 0)))  # duplicate dep + already-failed dep
fc = d.process_request(ToolRequest(0, 2, deps=(1,)))
fd = d.process_request(ToolRequest(1, 0))  # queued behind blocker
fe = d.process_request(ToolRequest(1, 1, deps=(0,)))
assert fd.cancel()
for fut in (fb, fc, fe):  # all fail immediately without waiting for blocker to free the pool slot
    try:
        fut.result(timeout=1)
        assert False, "expected DependencyError"
    except DependencyError:
        pass
assert not blocker.done() and not tool.started((0, 1)) and not tool.started((1, 1))
tool.release((9, 0))
assert blocker.result(timeout=5) == done(9, 0)

# --- variant: the statement's example, with one, two and three slots ---
example = [ToolRequest(0, 0), ToolRequest(0, 1, deps=(0,)), ToolRequest(0, 2, deps=(0,)),
           ToolRequest(1, 0), ToolRequest(1, 1), ToolRequest(1, 2, deps=(0, 1))]
assert schedule_rounds(example, 2) == [[(0, 0), (1, 0)], [(1, 1), (0, 1)], [(0, 2), (1, 2)]]
assert schedule_rounds(example, 1) == [[(0, 0)], [(1, 0)], [(1, 1)], [(0, 1)], [(0, 2)], [(1, 2)]]
assert schedule_rounds(example, 3) == [[(0, 0), (1, 0), (1, 1)], [(0, 1), (0, 2), (1, 2)]]

# --- variant: calls freed in the same round go in list order, behind the calls that already wait ---
freed = [ToolRequest(0, 0), ToolRequest(1, 0), ToolRequest(1, 1, deps=(0,)), ToolRequest(0, 1, deps=(0,))]
assert schedule_rounds(freed, 2) == [[(0, 0), (1, 0)], [(1, 1), (0, 1)]]
assert schedule_rounds(freed, 1) == [[(0, 0)], [(1, 0)], [(0, 1)], [(1, 1)]]

# --- variant: edge cases and rejected input ---
assert schedule_rounds([], 3) == []
repeated = [ToolRequest(5, 7), ToolRequest(5, 4, deps=(7,)), ToolRequest(5, 3, deps=(7, 7, 4))]
assert schedule_rounds(repeated, 2) == [[(5, 7)], [(5, 4)], [(5, 3)]]  # (5, 3) still waits for (5, 4)
assert schedule_rounds([ToolRequest(0, 0), ToolRequest(1, 0)], 4) == [[(0, 0), (1, 0)]]  # same call_id, two agents
for bad, limit in (([ToolRequest(0, 0), ToolRequest(0, 0)], 1),            # the same call twice
                   ([ToolRequest(0, 1, deps=(0,)), ToolRequest(0, 0)], 1),  # a dependency that comes later
                   ([ToolRequest(0, 0), ToolRequest(1, 1, deps=(0,))], 1),  # agent 1 has no call 0
                   ([ToolRequest(0, 0, deps=(0,))], 1),                     # a call that depends on itself
                   ([], 0), ([ToolRequest(0, 0)], 0)):                      # no slot at all
    try:
        schedule_rounds(bad, limit)
        assert False, f"expected ValueError for {bad} with {limit} slot(s)"
    except ValueError:
        pass


# --- variant: random plans against a simulation written from the rules alone ---
def rounds_by_definition(requests, max_concurrency, fifo=True):
    # every round recomputes which calls are ready and remembers the round in which each one became ready
    keys = [(q.agent_id, q.call_id) for q in requests]
    ran_in, ready_since, rounds = {}, {}, []
    while len(ran_in) < len(requests):
        now = len(rounds) + 1
        for key, q in zip(keys, requests):
            if key not in ready_since and all((q.agent_id, dep) in ran_in for dep in q.deps):
                ready_since[key] = now
        waiting = [(ready_since[key] if fifo else 0, i) for i, key in enumerate(keys)
                   if key in ready_since and key not in ran_in]
        chosen = [keys[i] for _, i in sorted(waiting)[:max_concurrency]]
        assert chosen, "a round in which nothing runs"
        for key in chosen:
            ran_in[key] = now
        rounds.append(chosen)
    return rounds


def random_round_plan(rng):
    # 1 to 3 agents with distinct, unsorted call_ids; a call depends on up to 3 earlier calls of its agent,
    # sometimes twice on the same one, and the agents' requests are interleaved at random
    plans = []
    for agent_id in range(rng.randint(1, 3)):
        call_ids = rng.sample(range(50), rng.randint(0, 7))
        plans.append([ToolRequest(agent_id, call_id, tuple(rng.choices(call_ids[:k], k=rng.randint(0, min(3, k)))))
                      for k, call_id in enumerate(call_ids)])
    requests = []
    while any(plans):
        requests.append(rng.choice([plan for plan in plans if plan]).pop(0))
    return requests


assert rounds_by_definition(example, 2) == schedule_rounds(example, 2)
assert len(rounds_by_definition(example, 2, fifo=False)) == 4  # ordering by position alone needs a fourth round
rng = random.Random(2026)
for trial in range(500):
    requests = random_round_plan(rng)
    for limit in (1, 2, 3):
        assert schedule_rounds(requests, limit) == rounds_by_definition(requests, limit), (requests, limit)
    # with a slot for every call, a call runs in the round right after its last dependency
    ran_in = {key: r for r, calls in enumerate(schedule_rounds(requests, len(requests) + 1), 1) for key in calls}
    for q in requests:
        assert ran_in[(q.agent_id, q.call_id)] == 1 + max((ran_in[(q.agent_id, dep)] for dep in q.deps), default=0)
print("all checks passed")
```

</details>

</details>
