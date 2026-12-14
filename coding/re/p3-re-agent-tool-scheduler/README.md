# Concurrent Dispatcher for Agent Tool Calls

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding · Python concurrency | ★★☆☆☆ | Medium | SWE · RE · Infra Eng | concurrency, threading, futures, dag | 3 parts / 60 min | Phone screen |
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

The trap is the obvious design: submit every request to a thread pool at once and let the job wait for its
dependencies' Futures inside the worker. That spends a thread on waiting, and under any cap it holds a slot
that a ready call could have used. Instead we launch a call only when it is ready. Each waiting call keeps a
count of its unfinished dependencies; `Future.add_done_callback` on each dependency counts it down, and the
callback that brings it to zero either launches the call or — if any dependency failed or was cancelled —
immediately fails its Future with `DependencyError` without spawning a thread or taking a pool slot. Whoever
completes a dependency, whether a worker thread or a caller cancelling it, therefore drives its dependents
forward, and nothing ever polls.

One lock guards the dispatcher's table of Futures and the counters. Two rules keep it deadlock-free: we never
call `add_done_callback` while holding it, since on an already completed Future the callback runs at once,
in this same thread, and takes the lock itself; and we launch or fail the Future outside it. A plain `Lock`
is then enough, no `RLock`.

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
        # warning: one thread per ready call, not ThreadPoolExecutor(), whose default max_workers is a hidden cap
        threading.Thread(target=self._run, args=(request, future), daemon=True).start()

    def _run(self, request: ToolRequest, future: Future) -> None:
        if not future.set_running_or_notify_cancel():
            return  # the caller cancelled it while it waited; its dependents see a cancelled dependency
        try:
            result = self.run_tool(request)
        except Exception as exc:  # warning: an exception must land in the Future, or its dependents wait forever
            future.set_exception(exc)
        else:
            future.set_result(result)  # this runs the done-callbacks, which launch the dependents
```

Every request does $O(d)$ work for its $d$ dependencies plus one thread start, and each dependency edge
fires exactly one callback.

### Part 2

Part 1's dispatcher is already the answer. It keys everything by `(agent_id, call_id)`; registering a call
and looking up its dependencies happen under one lock, so concurrent `process_request` calls cannot lose an
entry or see half a registration; and since a ready call gets its own thread and never queues behind
anything, one agent's slow call cannot delay another's. The counter is updated under the lock because
callbacks of different dependencies run on different worker threads and may fire at the same instant:
an unguarded `remaining -= 1` could lose a decrement and the call would never launch.

### Part 3

A `ThreadPoolExecutor(max_workers=max_concurrency)` is exactly the limit: at most that many workers, so at
most that many tool calls run at once over all agents. Since a call reaches the pool only once it is ready,
no worker ever sits on a dependency, and the pool's internal queue is FIFO, which gives "in the order they
became ready". Only `_launch` changes; a `threading.Semaphore(max_concurrency)` taken around `run_tool` in
Part 1's per-call threads would also cap the running calls, but it leaves one parked thread per waiting call.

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

All calls are known up front and the rounds run in lockstep, so one pass computes the schedule, with no
threads: Kahn's topological sort with a FIFO queue, cut into rounds of at most `max_concurrency` calls. The
queue holds the ready calls that have not run yet, the longest-waiting first, and each round takes the calls
at its front. They all finish at the end of the round, so only then do the calls waiting for them count down
their unfinished dependencies; those that reach zero join the back of the queue in their order in
`requests`. A call that found no free slot stays ahead of them, which is the order of rule 2 and the
round-by-round form of Part 3's FIFO pool. The order is the one trap: sorting the ready calls of every round
by position in `requests` looks the same, but in the example it runs `(0, 1)` and `(0, 2)` before `(1, 1)`
and needs a fourth round.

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

No round is empty: the first call in `requests` that has not run yet depends only on calls earlier in the
list, and those have all run. So $n$ calls take at most $n$ rounds. Every call enters and leaves the queue
once and every dependency is counted down once; with the sort of the calls freed in each round, the schedule
takes $O(n \log n + e)$ time for $e$ dependencies in total. It is also the offline simulation of the last
follow-up with every duration equal to one: the running calls all finish at the end of the round, and a call
freed later always queues behind those freed earlier, so its two heaps become a list and a queue.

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
