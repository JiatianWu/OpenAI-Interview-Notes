# Concurrent Dispatcher for Agent Tool Calls

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding · Python concurrency | ★★★☆☆ | Medium | SWE · RE · Infra Eng | concurrency, threading, futures, dag | 3 parts / 60 min | Phone screen |
<!-- meta:end -->

## Problem

A coding-agent product runs several *agents* at once, each on its own thread. An agent works by issuing
*tool calls* — edit a file, run the tests, run a linter — and a tool call may *depend on* earlier tool
calls of the same agent: it must not start until each of them has completed. A *dispatcher* sits between
the agents and the tools. It receives each tool call as a request and immediately hands back a
`concurrent.futures.Future[str]`, a placeholder that later holds the call's result; the call itself runs in
the background on a thread of the dispatcher's choosing. Only the Python standard library may be used.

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

The tool itself is a blocking function `run_tool(request) -> str` given to the dispatcher's constructor;
it may take any amount of time and may raise. In the examples below `run_tool` returns
`f"agent {agent_id} call {call_id} done"`.

### Part 1 — One agent

Implement `ToolDispatcher` for a single agent that submits its calls from one thread.

```py
class ToolDispatcher:
    def __init__(self, run_tool: Callable[[ToolRequest], str]): ...
    def process_request(self, request: ToolRequest) -> "Future[str]":
        """Returns at once; the Future resolves to run_tool(request) once every dependency has completed."""
```

1. `process_request` never waits for the call, or for its dependencies, to run.
2. A call runs `run_tool(request)` on a thread other than the caller's, only after the Future of every
   dependency has completed with a result. Its Future then holds `run_tool`'s return value, or the
   exception `run_tool` raised.
3. A call whose dependencies have all completed starts at once; it never waits for unrelated calls, so
   independent calls run at the same time.
4. If a dependency raised, or was cancelled, the call never runs and its Future raises `DependencyError`.
   A caller may cancel a Future (`Future.cancel()`) while its call still waits for dependencies; that call
   then never runs.
5. `process_request` raises `ValueError` for a `call_id` this agent already submitted, or for a dependency
   that names a `call_id` not yet submitted. Dependencies therefore never form a cycle.

Example, where calls 0 and 1 each take a while:

```text
f0 = d.process_request(ToolRequest(0, 0))                # returns at once; call 0 starts
f1 = d.process_request(ToolRequest(0, 1))                # returns at once; call 1 runs alongside call 0
f2 = d.process_request(ToolRequest(0, 2, deps=(0, 1)))   # returns at once; call 2 waits
# call 0 finishes:  f0.result() == 'agent 0 call 0 done'; call 2 still waits for call 1
# call 1 finishes:  call 2 starts
f2.result()  ->  'agent 0 call 2 done'
```

### Part 2 — Many agents, each on its own

Several agents now share one dispatcher, each calling `process_request` from its own thread, at the same
time as the others. A call is identified by the pair `(agent_id, call_id)`: the same `call_id` in two agents
names two different calls, and `deps` always refers to calls of the request's own agent. The rules of Part 1
hold per agent, and in addition:

1. Agents are independent: a slow, blocked or failing call of one agent never delays a call of another.
2. Concurrent `process_request` calls must not interfere: every accepted call runs exactly once, and every
   Future eventually completes.

Example:

```text
slow = d.process_request(ToolRequest(0, 0))                # agent 0's thread; this tool call blocks for minutes
a = d.process_request(ToolRequest(1, 0))                   # agent 1's thread, at the same moment
b = d.process_request(ToolRequest(1, 1, deps=(0,)))
b.result()  ->  'agent 1 call 1 done'                      # while slow is still running
```

### Part 3 — A global concurrency limit

Implement `LimitedToolDispatcher`, a dispatcher with the behaviour of Part 2 under one extra rule: at most
`max_concurrency` tool calls, over all agents together, may be running at any moment. A call is *ready* once
all of its dependencies have completed. A ready call starts as soon as fewer than `max_concurrency` calls are
running; ready calls waiting for a free slot start in the order in which they became ready. A call that is
not yet ready must not take a slot.

```py
class LimitedToolDispatcher(ToolDispatcher):
    def __init__(self, run_tool: Callable[[ToolRequest], str], max_concurrency: int): ...
```

Example, with `max_concurrency = 2`:

```text
a = d.process_request(ToolRequest(0, 0))                # starts: 1 of 2 slots busy
b = d.process_request(ToolRequest(0, 1, deps=(0,)))     # not ready; waits without taking a slot
c = d.process_request(ToolRequest(1, 0))                # starts: 2 of 2 slots busy
e = d.process_request(ToolRequest(2, 0))                # ready, but no slot free: waits for one
# (0, 0) finishes: (0, 1) becomes ready, but (2, 0) has been ready longer and takes the slot
# (1, 0) finishes: (0, 1) takes the slot
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding: whether the dispatcher may start a thread per call or must use a pool (Part
3 settles it with a fixed pool), and what a failed dependency means for its dependents (here they fail with
`DependencyError` without running).

### Part 1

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

**Cost.** Every request does $O(d)$ work for its $d$ dependencies plus one thread start, and each dependency edge
fires exactly one callback.

### Part 2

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

### Part 3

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

### Variant: synchronous rounds

All tool calls are now known up front: a list `requests` holds the `ToolRequest`s of the problem statement in
the order in which they were submitted. Every call takes exactly one *round*. Rounds are numbered from 1 and
run in lockstep: the calls of a round all start when it begins and all finish when it ends, and no call fails.
The rules of Parts 1–3 become:

1. A call that has not run is ready at the start of a round once each of its dependencies ran in an earlier
   round, so it never runs in the same round as one of them.
2. At most `max_concurrency` calls run in a round, over all agents together, and no slot stays free while a
   ready call waits. When more calls are ready, they take the slots in the order in which they became ready:
   a call ready since an earlier round goes first, and calls that became ready at the start of the same round
   go in their order in `requests`.
3. `schedule_rounds` raises `ValueError` if `max_concurrency < 1`, if the same `(agent_id, call_id)` appears
   twice, or if a dependency does not name a call of the same agent earlier in `requests`; the dependencies
   therefore never form a cycle. A dependency may be listed twice, which changes nothing.

The result has one list per round, up to the round in which the last call runs. Each list holds the
`(agent_id, call_id)` of the round's calls in the order in which they took their slots. An empty `requests`
gives `[]`.

```py
def schedule_rounds(requests: Sequence[ToolRequest], max_concurrency: int) -> list[list[tuple[int, int]]]:
    """Every call takes one round and at most max_concurrency calls run in a round.
    Returns the (agent_id, call_id) of the calls run in each round, in the order they take their slots."""
```

Example, with `max_concurrency = 2`. Each line lists the calls ready at the start of the round, in the order
in which they take slots, and the calls that run:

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

**No round is empty.** The first call in `requests` that has not run yet depends only on calls earlier in the list,
and those have all run in earlier rounds, so its `n_unfinished_deps` is zero and it waits in `ready`. The loop
`while ready` therefore does not stop before every call has run, and $n$ calls take at most $n$ rounds.

**Cost.** Every call enters and leaves the queue once and every dependency is counted down once; with the sort of
the calls freed in each round, the schedule takes $O(n \log n + e)$ time for $e$ dependencies in total.

It is also the offline simulation of the last follow-up with every duration equal to one: the running calls all
finish at the end of the round, so its heap of running calls, ordered by finish time, becomes a plain list; and a
call freed later always queues behind those freed earlier, so its heap of ready calls becomes a FIFO queue.

### Follow-ups

- A per-agent limit on top of the global one: one FIFO of ready calls per agent plus a counter of its running
  calls; a free worker takes the next agent, round-robin, among those below their own limit.
- Shutdown: reject new requests, then `self._pool.shutdown(wait=True)`; Part 1 would have to keep its threads
  in a list and join them.
- `future.result(timeout=...)` only stops the caller from waiting; stopping a running tool needs its
  cooperation, for example a `threading.Event` it checks between steps.
- Memory: `_futures` keeps every call forever. A call's entry can go once its Future is done and the agent
  promises not to name it again, or when the agent's session ends.
- Dependencies across agents: key `deps` by `(agent_id, call_id)` pairs; nothing else changes.
- Variant without threads: given each call's duration, compute every start time offline. That is an
  event-driven simulation with a heap of ready calls ordered by a tie-break and a heap of running calls by
  finish time, jumping from one finish time to the next.

<details>
<summary>Checks (runnable)</summary>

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
