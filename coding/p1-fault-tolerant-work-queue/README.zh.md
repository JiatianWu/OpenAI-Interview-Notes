# 容错工作队列

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE · Infra Eng | queue, state-machine, retry | 5 个部分 |
<!-- meta:end -->

## 题目

*工作队列*（work queue）用于存放待处理任务，由 worker 领取、处理并汇报结果。每个任务提交时带有调用方指定的 `task_id` 和不透明的 `payload`：`task_id` 在所有曾提交的任务中全局唯一，队列从不检查 `payload` 的内容。每个 worker 用字符串 `worker_id` 标识。一次运行中，以下所有方法的调用总数不超过 $2 \times 10^5$。

每次公开方法调用都是原子的：任何两次调用都不会交错执行。任务在一个小型状态机中流转，Part 1 仅涉及以下三种状态：

| 状态 | 含义 |
| --- | --- |
| `ready` | 已提交，当前不在任何 worker 手中，可供 `reserve` 领取 |
| `reserved` | 已被某个 worker 领取，正在处理 |
| `completed` | 已成功处理完毕，终止状态 |

<details>
<summary>English Original</summary>

A *work queue* holds tasks that workers pull, process, and report back on. Each task is submitted with
a caller-chosen `task_id`, unique among every task ever submitted, and an opaque `payload` that the
queue never inspects. A worker is identified by a `worker_id` string. In one run, the calls to the
methods below number at most $2 \times 10^5$ in total.

Every public method call is atomic: no two calls are ever interleaved with each other. A task moves
through a small state machine. This part only needs three of its states:

| State | Meaning |
| --- | --- |
| `ready` | submitted, not currently held by any worker, eligible for `reserve` |
| `reserved` | held by a worker, being processed |
| `completed` | processed successfully; terminal |

</details>

### Part 1 —— 领取、完成与失败

- `submit(task_id, payload)`：添加一个处于 `ready` 状态的新任务；若 `task_id` 此前已提交过，抛出 `ValueError`。每次成功的 `submit` 都会为新任务分配递增的*提交序号*（submission number：第 1 个任务为 1，第 2 个为 2，依此类推），任务终生保留该提交序号。
- `reserve(worker_id)`：从当前所有 `ready` 任务中选出提交序号最小的那个，交给发起调用的 worker（按最初提交顺序先进先出，无论该任务是刚提交进入 `ready` 还是被放回 `ready`）。该方法将任务转为 `reserved`，并返回包含 `task_id`、`payload` 和全新*凭证*（token）的 `Reservation`。该 token 仅属于本次领取，调用 `complete` 或 `fail` 时必须交回。若没有 `ready` 任务则返回 `None`。
- `complete(task_id, token)`：将任务标记为 `completed`。仅当任务当前处于 `reserved` 且 `token` 与本次领取签发的 token 一致时才会成功；否则抛出 `InvalidReservationError`。若 `task_id` 从未提交过，则抛出 `UnknownTaskError`。
- `fail(task_id, token)`：按与 `complete` 完全相同的规则校验 `token`。校验通过后，任务回到 `ready` 状态且提交序号不变，因此与所有晚于它提交的 `ready` 任务相比，`reserve` 会优先选择该任务。本部分不限制任务失败和重试的次数。

> **与面试官确认：放回的任务排在哪里。** 失败之后（从 Part 2 起还包括租约超时之后），本页规定任务回到其原始提交位置，如上所述。另一种常见变体是将其排到所有现有 `ready` 任务之后（视同新提交），此时 `reserve` 将不再严格按最初提交顺序出队。

每当任务因失败或其他事件返回 `ready` 后再次被领取时，都会签发一个全新的 token。该任务此前任何一次领取的旧 token 都永远无法再用于 `complete` 或 `fail`，即使持有旧 token 的 worker 仍以为自己拥有该任务。

```py
from typing import Any, NamedTuple


class Reservation(NamedTuple):
    task_id: str
    token: object
    payload: Any


class WorkQueue:
    def __init__(self) -> None: ...
    def submit(self, task_id: str, payload: Any) -> None: ...
    def reserve(self, worker_id: str) -> "Reservation | None": ...
    def complete(self, task_id: str, token: object) -> None: ...
    def fail(self, task_id: str, token: object) -> None: ...
```

例子：

```text
q = WorkQueue()
q.submit('t1', 'build')
q.submit('t2', 'test')
q.submit('t3', 'deploy')

r1 = q.reserve('w1')          # r1.task_id == 't1'
r2 = q.reserve('w2')          # r2.task_id == 't2'
q.complete('t1', r1.token)    # 't1' -> completed
q.fail('t2', r2.token)        # 't2' -> ready；它的序号 2 仍小于 't3' 的 3

r3 = q.reserve('w3')          # r3.task_id == 't2'（不是 't3'），又是这个任务，但 token 是新的
q.complete('t2', r2.token)    # 抛出 InvalidReservationError：r2.token 已经失效
q.complete('t2', r3.token)    # 成功
```

<details>
<summary>English Original</summary>

`submit(task_id, payload)` adds a new task in the `ready` state. Raises `ValueError` if `task_id` was
already submitted.

Every accepted `submit` gives its task a *submission number*: 1 for the first task, 2 for the second, and
so on. A task keeps its submission number for its whole life.

`reserve(worker_id)` hands the calling worker, out of the tasks currently `ready`, the one with the
smallest submission number — first in, first out by original submission, regardless of whether a task got
to `ready` by being freshly submitted or by being returned there. It moves that task to `reserved` and returns a `Reservation`
holding `task_id`, `payload`, and a fresh *token*: a value, unique to this one act of reserving this one
task, that `complete` and `fail` must present back. Returns `None` if no task is `ready`.

`complete(task_id, token)` marks the task `completed`. This only succeeds if the task is currently
`reserved` and `token` matches the token issued by that reservation; otherwise it raises
`InvalidReservationError`. If `task_id` was never submitted, it raises `UnknownTaskError` instead.

`fail(task_id, token)` checks `token` under the exact same rule as `complete`. Once it matches, the task
goes back to `ready`, with its submission number unchanged, so `reserve` picks it ahead of every ready
task submitted after it. This part places no limit on how many times a task may
fail and be retried.

> **Settle with the interviewer: where a returned task goes.** After a failure (and, from Part 2 on, after a
> lease timeout) this page puts the task back at its original place, as above. The alternative puts it behind
> every task already `ready`, as if it were newly submitted, so that `reserve` no longer follows the
> submission order.

Reserving a task again — after it fails, or after any other event returns it to `ready` — issues a brand
new token. A token from an earlier reservation of the task never works again for `complete` or `fail`,
even in the hands of a worker that still believes it owns the task.

Example:

```text
q = WorkQueue()
q.submit('t1', 'build')
q.submit('t2', 'test')
q.submit('t3', 'deploy')

r1 = q.reserve('w1')          # r1.task_id == 't1'
r2 = q.reserve('w2')          # r2.task_id == 't2'
q.complete('t1', r1.token)    # 't1' -> completed
q.fail('t2', r2.token)        # 't2' -> ready; its number 2 is still below 't3''s 3

r3 = q.reserve('w3')          # r3.task_id == 't2' again (not 't3'), with a new token
q.complete('t2', r2.token)    # raises InvalidReservationError: r2.token is stale
q.complete('t2', r3.token)    # succeeds
```

</details>

### Part 2 —— 租约超时

领取任务之后，worker 可能崩溃或挂起，再也不调用 `complete` 或 `fail`。为了限制任务卡住的最长时间，现在每次领取都附带一个*租约*（lease）——超过该截止时刻后，这次领取即视为已被放弃。

时间由下面的手动时钟 `ManualClock` 提供，队列绝不读取系统时钟：

```python
class ManualClock:
    def __init__(self, start: int = 0):
        self._now = start

    def now(self) -> int:
        return self._now

    def advance(self, dt: int) -> None:
        if dt < 0:
            raise ValueError("a clock cannot move backward")
        self._now += dt
```

`WorkQueue` 的构造函数现在额外接收 `clock`（一个 `ManualClock` 实例）和正整数 `lease_duration`（`lease_duration` 与时钟返回的所有值均不超过 $10^9$）：

- **租约有效期与过期**：若 `reserve` 在时刻 `t = clock.now()` 签发领取，则*租约截止时刻*（lease deadline）为 `t + lease_duration`。在截止时刻之前（含截止时刻本身），领取始终有效；一旦 `clock.now()` **严格大于**截止时刻，租约即*过期*。
- **惰性回收（reclaiming pass）**：队列没有后台扫描线程，而是每次调用任意 `WorkQueue` 方法（包括 `submit`）时先执行一轮*回收*：将所有已过期的领取逐一终止，效果等同于对应 worker 在那一刻调用 `fail`（任务回到 `ready`，提交序号不变）。回收按租约截止时刻升序进行，截止时刻相同时按 `task_id` 升序；回收结束后，该方法才执行自身逻辑。
- **旧 token 失效**：被回收的领取其 token 按与 Part 1 相同的规则失效。仍以为持有租约的 worker 调用 `complete` 或 `fail` 时会收到 `InvalidReservationError`，与该调用晚于显式 `fail` 到达的情形完全一致，worker 无法区分两者。

```py
class WorkQueue:
    def __init__(self, clock: "ManualClock", lease_duration: int) -> None: ...
```

例子，`lease_duration = 5`：

```text
t=0  q.submit('t1', 'x')
t=0  rA = q.reserve('A')          # deadline = 0 + 5 = 5，到 t=5（含）为止都有效
t=7  clock.advance(7)             # 还没有任何调用：要到下一次调用才会发现过期
t=7  rB = q.reserve('B')          # 先回收 t1（7 > 5）：t1 变回 ready，然后由 B 重新领取
t=7  q.complete('t1', rA.token)   # 抛出 InvalidReservationError
t=7  q.complete('t1', rB.token)   # 成功
```

<details>
<summary>English Original</summary>

A worker can crash or hang after reserving a task without ever calling `complete` or `fail`. To bound
how long a task can stay stuck, every reservation now carries a *lease*: a deadline after which it is
considered abandoned.

Time comes from a manual clock (`ManualClock` above); the queue never reads the system clock.

`WorkQueue`'s constructor now also takes `clock` (a `ManualClock`) and a positive integer
`lease_duration`. When `reserve` issues a reservation at time `t = clock.now()`, its *lease deadline* is
`t + lease_duration`; the reservation stays valid through and including that instant, and has *expired*
once `clock.now()` is strictly greater than the deadline. `lease_duration` and every value the clock
returns are at most $10^9$.

There is no background thread scanning for expirations. Instead, every call to a `WorkQueue` method,
`submit` included, begins with a *reclaiming pass*: each reservation whose lease has expired by then is
ended with the same effect as if its worker had called `fail` on it at that moment, so its task re-enters
`ready` with its submission number unchanged. One pass handles the expired reservations one at a time, in ascending
order of lease deadline, breaking ties by ascending `task_id`. Only then does the call do its own work.

Once a reservation is reclaimed this way, its token stops working for `complete`/`fail` under the exact
same rule as Part 1 — a worker that still believes it holds the lease gets `InvalidReservationError`,
indistinguishable from having raced an explicit `fail`.

Example, with `lease_duration = 5`:

```text
t=0  q.submit('t1', 'x')
t=0  rA = q.reserve('A')          # deadline = 0 + 5 = 5, valid through t=5
t=7  clock.advance(7)             # no call yet -- expiry is not detected until the next call
t=7  rB = q.reserve('B')          # reclaims t1 first (7 > 5): back to ready, then re-reserved by B
t=7  q.complete('t1', rA.token)   # raises InvalidReservationError
t=7  q.complete('t1', rB.token)   # succeeds
```

</details>

### Part 3 —— 重试预算与死信队列

构造函数再增加一个正整数参数 `max_attempts`。每个任务现在记录*尝试次数*（attempt count，即被领取的总次数，提交时初始化为 0），同时引入第四种状态 `dead`（只能通过 `requeue_dead` 离开该状态）：

- **达到重试上限转入 `dead`**：处于 `reserved` 的任务若未完成即离开该状态（通过 `fail` 或租约过期），检查其当前尝试次数（已包含刚刚结束的这次领取）。若已达到 `max_attempts`，任务转为 `dead` 而非 `ready`；否则照常返回 `ready`。`complete` 不受影响，成功完成的任务仍进入终止状态 `completed`。
- `dead_letters()`：返回当前所有处于 `dead` 状态的任务 `task_id`，按它们进入 `dead` 的先后顺序排列。
- `requeue_dead(task_id)`：将 `dead` 任务放回 `ready`，保持其原有提交序号不变，并将尝试次数清零（使其重新获得 `max_attempts` 次领取机会）。若 `task_id` 从未提交过，抛出 `UnknownTaskError`；若任务当前不是 `dead`，抛出 `ValueError`。与其他公开方法一样，`dead_letters` 和 `requeue_dead` 调用前都必须先执行一轮回收。

```py
class WorkQueue:
    def __init__(self, clock: "ManualClock", lease_duration: int, max_attempts: int) -> None: ...
    def dead_letters(self) -> list[str]: ...
    def requeue_dead(self, task_id: str) -> None: ...
```

例子，`lease_duration = 3`、`max_attempts = 2`：

```text
t=0  q.submit('t1', 'x')
t=0  rA = q.reserve('A')          # 第 1 次领取
t=0  q.fail('t1', rA.token)       # 目前尝试次数 1 < 2 -> ready
t=0  rB = q.reserve('B')          # 第 2 次领取
t=0  q.fail('t1', rB.token)       # 尝试次数 2 >= 2 -> dead
     q.dead_letters()             # -> ['t1']
     q.reserve('C')               # -> None，没有 ready 的任务
     q.requeue_dead('t1')         # 尝试次数清零
     rC = q.reserve('C')          # 又是第 1 次领取
```

<details>
<summary>English Original</summary>

The constructor takes one more argument, a positive integer `max_attempts`. Each task now keeps an
*attempt count*: the number of times it has been reserved, starting from 0 when it is submitted. There is
also a fourth state, `dead`, which only `requeue_dead` can leave.

Whenever a `reserved` task leaves that state without completing — through `fail` or through lease
expiry — look at its attempt count, which already includes the reservation that just ended. If the count
has reached `max_attempts`, the task becomes `dead` instead of `ready`; otherwise it becomes `ready`,
exactly as before. `complete` is unaffected: a completed task still ends in the terminal `completed` state.

`dead_letters()` returns the `task_id` of every task currently `dead`, in the order they became `dead`.

`requeue_dead(task_id)` moves a `dead` task back to `ready`, with its submission number unchanged, and
resets its attempt count to 0, so it gets `max_attempts` more reservations. Raises
`UnknownTaskError` if `task_id` was never submitted, or `ValueError` if it is not currently `dead`. Like
every other method, `dead_letters` and `requeue_dead` begin with a reclaiming pass.

Example, with `lease_duration = 3` and `max_attempts = 2`:

```text
t=0  q.submit('t1', 'x')
t=0  rA = q.reserve('A')          # 1st reservation
t=0  q.fail('t1', rA.token)       # 1 < 2 attempts so far -> ready
t=0  rB = q.reserve('B')          # 2nd reservation
t=0  q.fail('t1', rB.token)       # 2 >= 2 attempts -> dead
     q.dead_letters()             # -> ['t1']
     q.reserve('C')               # -> None, nothing ready
     q.requeue_dead('t1')         # attempt count reset to 0
     rC = q.reserve('C')          # 1st reservation again
```

</details>

### Part 4 —— 依赖

`submit` 新增第三个参数 `depends_on`：一个 `task_id` 序列，默认为空，列出该任务的*依赖*（dependency）。当某个任务的所有依赖均已 `completed` 时，称其*解除阻塞*（unblocked）；没有依赖的任务始终解除阻塞。`depends_on` 最多包含 10 个 id，重复出现的同一个 id 只计一次。

- **提交校验**：`depends_on` 中的每个 id 都必须属于先前已提交的任务，否则 `submit` 抛出 `UnknownTaskError`（由此天然保证依赖图无环）。若 `task_id` 本身已提交过，仍优先检查并抛出 `ValueError`。
- **禁止依赖死亡任务**：若任一依赖当前处于 `dead`，`submit` 抛出 `ValueError`。任何被拒绝的 `submit` 都不得修改队列状态。
- **按序领取未阻塞任务**：`reserve` 从同时满足 `ready` *且*已解除阻塞的任务中选出提交序号最小的那个；仍被阻塞的 `ready` 任务会被跳过，但保留原有提交序号，待解除阻塞后按原序号参与排队。无合格任务时返回 `None`。
- **级联死亡**：若任务的某个依赖进入 `dead`，该任务将永远无法解除阻塞，因而也随之变为 `dead`。当某个任务因 `fail` 或租约过期转为 `dead` 时，所有直接或间接依赖它且尚未 `dead` 的下游任务（dependant）都在同一步中转为 `dead`——先记录该任务本身，其余受影响任务按提交序号升序追加到 `dead_letters()` 中，且它们的尝试次数保持不变。
- **复活规则**：`requeue_dead(task_id)` 在 Part 3 规则的基础上，若该任务的任一依赖当前处于 `dead`，同样抛出 `ValueError`。该方法只复活这一个任务；随其级联变为 `dead` 的下游任务仍保持 `dead`，只有在各自依赖均不再处于 `dead` 后再分别调用 `requeue_dead`，才会逐一复活。

> **与面试官确认：依赖死亡后怎么办。** 本页规定死亡任务的所有下游依赖任务随之级联变为 `dead`，如上所述。另一种常见设计是让下游任务留在 `ready` 但保持阻塞（因为 `dead` 依赖尚未 `completed`，直到被 `requeue_dead` 复活并完成后才解除阻塞）：这种设计没有级联，`dead_letters()` 仅包含耗尽尝试次数的任务，且 `submit` 与 `requeue_dead` 也不会因依赖处于 `dead` 而抛异常。

```py
class WorkQueue:
    def submit(self, task_id: str, payload: Any, depends_on: "Sequence[str]" = ()) -> None: ...
```

例子，`lease_duration = 10`、`max_attempts = 2`。任务 `c` 和 `e` 依赖 `a`，`d` 依赖 `b` 和 `c`，`f` 依赖 `d`：

```text
q.submit('a', 'x');  q.submit('b', 'x')                  # 提交序号 1、2
q.submit('c', 'x', depends_on=['a'])                     # 3
q.submit('d', 'x', depends_on=['b', 'c'])                # 4
q.submit('e', 'x', depends_on=['a'])                     # 5
q.submit('f', 'x', depends_on=['d'])                     # 6

rA = q.reserve('w1')              # 'a'
rB = q.reserve('w2')              # 'b'
q.reserve('w3')                   # None：c、d、e、f 都被阻塞
q.complete('a', rA.token)         # c 和 e 解除阻塞
rC = q.reserve('w1')              # 'c'，序号 3 < 5
q.fail('b', rB.token)             # 尝试次数 1 < 2 -> ready
rB2 = q.reserve('w2')             # 又是 'b'，序号 2 < 5
q.complete('c', rC.token)         # d 仍在等 b
rE = q.reserve('w1')              # 'e'
q.reserve('w3')                   # None：d 和 f 被阻塞
q.fail('b', rB2.token)            # 尝试次数 2 >= 2 -> dead；d 和 f 随它一起 dead
q.dead_letters()                  # -> ['b', 'd', 'f']
q.requeue_dead('d')               # 抛出 ValueError：b 已经 dead
```

<details>
<summary>English Original</summary>

`submit` takes a third argument, `depends_on`: a sequence of `task_id`s, empty by default, naming the
task's *dependencies*. A task is *unblocked* once every one of its dependencies is `completed`; a task
without dependencies is always unblocked. A `depends_on` holds at most 10 ids, and an id listed twice
counts once.

- Every id in `depends_on` must belong to a task submitted earlier; otherwise `submit` raises
  `UnknownTaskError`. Since a task can only depend on tasks submitted
  before it, the dependency graph has no cycle. A `task_id` that was already submitted still raises `ValueError`,
  and that check comes first.
- If any dependency is currently `dead`, `submit` raises `ValueError`. A rejected `submit` changes nothing.
- `reserve` hands out, among the tasks that are `ready` *and* unblocked, the one with the smallest
  submission number. A `ready` task that is still blocked is skipped, and it keeps its place for when it
  gets unblocked. Returns `None` if no task qualifies.
- A task whose dependency is `dead` can never be unblocked, so it is dead as well. Whenever a task becomes
  `dead` (through `fail` or lease expiry), every task that depends on it, directly or through a chain of
  dependencies, and is not `dead` yet becomes `dead` in the same step: first the task itself, then the
  others in ascending order of submission number. Their attempt counts stay as they are.
  `dead_letters()` lists tasks in the order they became `dead`, these ones included.
- `requeue_dead(task_id)` follows Part 3, and additionally raises `ValueError` if any dependency of the
  task is currently `dead`. It revives only that one task: tasks that died with it stay `dead` until they are
  requeued themselves, after their own dependencies are no longer `dead`.

> **Settle with the interviewer: what a dead dependency does.** This page kills every dependant of a dead
> task, as above. The alternative leaves them `ready` but blocked, since a `dead` dependency is not
> `completed` until `requeue_dead` revives it and it completes: nothing cascades, `dead_letters()` lists only
> tasks that used up their attempts, and neither `submit` nor `requeue_dead` raises over a dead dependency.

Example, with `lease_duration = 10` and `max_attempts = 2`. Tasks `c` and `e` depend on `a`, `d` depends
on `b` and `c`, and `f` depends on `d`:

```text
q.submit('a', 'x');  q.submit('b', 'x')                  # submission numbers 1, 2
q.submit('c', 'x', depends_on=['a'])                     # 3
q.submit('d', 'x', depends_on=['b', 'c'])                # 4
q.submit('e', 'x', depends_on=['a'])                     # 5
q.submit('f', 'x', depends_on=['d'])                     # 6

rA = q.reserve('w1')              # 'a'
rB = q.reserve('w2')              # 'b'
q.reserve('w3')                   # None: c, d, e, f are blocked
q.complete('a', rA.token)         # c and e are unblocked
rC = q.reserve('w1')              # 'c', number 3 < 5
q.fail('b', rB.token)             # 1 < 2 attempts -> ready
rB2 = q.reserve('w2')             # 'b' again, number 2 < 5
q.complete('c', rC.token)         # d still waits for b
rE = q.reserve('w1')              # 'e'
q.reserve('w3')                   # None: d and f are blocked
q.fail('b', rB2.token)            # 2 >= 2 attempts -> dead; d and f die with it
q.dead_letters()                  # -> ['b', 'd', 'f']
q.requeue_dead('d')               # raises ValueError: b is dead
```

</details>

### Part 5 —— 抢占与冷却期

有时系统需要要求 worker 在任务完成前交回任务（例如更紧急的工作要占用该 worker 所在的机器），这称为*抢占*（preemption）。抢占并非任务失败，且被抢占的任务不应立即重新派发，而是需先等待一段*冷却期*（cooldown）。冷却期间任务处于第五种状态 `cooling`，不可被 `reserve` 领取。

`preempt(task_id, token, cooldown)` 按与 `complete`、`fail` 完全相同的规则校验 `token`，其中 `cooldown` 为正整数且不超过 $10^9$。校验通过后，当前领取立即结束，任务进入 `cooling` 状态并记下*释放时刻*（release time）`t + cooldown`（`t` 为调用时的 `clock.now()`）；与 `fail` 一样，该旧 token 从此失效。

- **不消耗重试预算**：抢占不算作一次尝试，被终止的那次领取不计入尝试次数（即尝试次数回退至本次领取前的值）。任务无论被抢占多少次，都不会离 `dead` 更近。
- **回收的第二步**：每次方法调用前执行的回收过程现在增加第二步（紧接过期租约处理之后）：将所有释放时刻**不超过** `clock.now()` 的 `cooling` 任务转回 `ready`。注意与租约不同，冷却期在释放时刻这一刻本身即已结束。
- **保持原提交顺序**：冷却结束后回到 `ready` 的任务保留原有提交序号，在 `ready` 队列中按原提交序号而非冷却结束时刻排序，因而排在所有晚于它提交的 `ready` 任务之前。
- **冷却期间的状态约束**：`cooling` 任务不持有任何领取，先前已终止领取的租约不会再对其生效。对 `cooling` 任务调用 `complete`、`fail` 或 `preempt` 均抛出 `InvalidReservationError`；调用 `requeue_dead` 则按非 `dead` 任务规则抛出 `ValueError`；依赖它的下游任务保持阻塞，直到它真正 `completed`。

```py
class WorkQueue:
    def preempt(self, task_id: str, token: object, cooldown: int) -> None: ...
```

例子，`lease_duration = 10`、`max_attempts = 2`：

```text
t=0  q.submit('a', 'x');  q.submit('b', 'x');  q.submit('c', 'x')    # 提交序号 1、2、3
t=0  rA = q.reserve('w1')                  # 'a'；尝试次数 1
t=2  clock.advance(2)
t=2  q.preempt('a', rA.token, 5)           # 'a' 冷却到 2 + 5 = 7；尝试次数回到 0
t=2  q.complete('a', rA.token)             # 抛出 InvalidReservationError：那次领取已经结束
t=2  rB = q.reserve('w2')                  # 'b'：冷却中的 'a' 被跳过
t=7  clock.advance(5)
t=7  rA2 = q.reserve('w3')                 # 又是 'a'，token 是新的：冷却期在 t=7 结束，序号 1 < 3，所以排在 'c' 前面
t=7  q.fail('a', rA2.token)                # 尝试次数 1 < 2 -> ready，不是 dead
     q.dead_letters()                      # -> []
```

<details>
<summary>English Original</summary>

A worker can be told to give a task back before it is done, for example because more urgent work needs its
machine. This is a *preemption*. It is not a failure of the task, and the task should not be handed out again at
once: it first waits out a *cooldown*. A fifth state, `cooling`, holds a preempted task during that wait; a
`cooling` task is not eligible for `reserve`.

`preempt(task_id, token, cooldown)` checks `token` under the exact same rule as `complete` and `fail`;
`cooldown` is a positive integer, at most $10^9$. Once it matches, the reservation ends and the task becomes
`cooling` with *release time* `t + cooldown`, where `t = clock.now()` at the call. As after `fail`, the token
never works again.

- A preemption is not an attempt. The reservation it ends is not counted: the task's attempt count returns to
  its value before that reservation. A task can be preempted any number of times without getting closer to
  `dead`.
- The reclaiming pass that every call runs first now has a second step after the expired leases: every
  `cooling` task whose release time is at most `clock.now()` returns to `ready`. Unlike a lease, a cooldown is
  over at its release time itself.
- A task that returns this way keeps its submission number, so among the `ready` tasks it is ordered by that
  number and not by when it came back: it is reserved ahead of every `ready` task submitted after it.
- A `cooling` task holds no reservation, so the lease of the reservation that was ended never affects it.
  `complete`, `fail` and `preempt` on a `cooling` task raise `InvalidReservationError`, `requeue_dead` raises
  `ValueError` as for any task that is not `dead`, and the tasks that depend on it stay blocked until it has
  been `completed`.

Example, with `lease_duration = 10` and `max_attempts = 2`:

```text
t=0  q.submit('a', 'x');  q.submit('b', 'x');  q.submit('c', 'x')    # submission numbers 1, 2, 3
t=0  rA = q.reserve('w1')                  # 'a'; attempt count 1
t=2  clock.advance(2)
t=2  q.preempt('a', rA.token, 5)           # 'a' is cooling until 2 + 5 = 7; attempt count back to 0
t=2  q.complete('a', rA.token)             # raises InvalidReservationError: that reservation has ended
t=2  rB = q.reserve('w2')                  # 'b': the cooling 'a' is skipped
t=7  clock.advance(5)
t=7  rA2 = q.reserve('w3')                 # 'a' again, new token: its cooldown ends at t=7, and 1 < 3 puts it ahead of 'c'
t=7  q.fail('a', rA2.token)                # attempt count 1 < 2 -> ready, not dead
     q.dead_letters()                      # -> []
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

写代码之前，有三项规格细节值得与面试官确认（每一项在下面代码中都只需很小改动）：

1. **回到 `ready` 的排队位置**：失败或超时后回到 `ready` 的任务是恢复其原始提交位置（本题规定），还是排到队尾？若排到队尾，`_release` 入堆时只需改用新的递增序号而非 `task.seq`（仅 Part 5 冷却结束返回的任务保留原始 `seq`）。
2. **依赖死亡时的行为**：死亡任务的下游依赖任务是随之级联死亡（本题规定），还是保持阻塞？若保持阻塞，去掉 `_release` 中的 DFS 以及 `submit` / `requeue_dead` 中对死亡依赖的检查即可。
3. **重试预算的差一语义**：上限计的是总领取次数（`max_attempts = 3` 允许 3 次领取），还是首次失败后的重试次数（“重试 3 次”对应 4 次领取）？这是最常见的差一错误（off-by-one）。

<details>
<summary>English Original</summary>

Three things to settle with the interviewer before coding, each a small change to the code below:

1. **Where a task that comes back to `ready` goes**, after a failure or a timeout: back to its original place,
   which the statement fixes, or behind everything queued so far. In the second case `_release` pushes a fresh
   counter instead of `task.seq`, and only the cooldown return of Part 5 keeps the original place.
2. **Whether the dependants of a dead task die with it**, which the statement fixes, or stay blocked. In the second
   case the DFS in `_release` and the dead-dependency checks in `submit` and `requeue_dead` go away.
3. **Whether the retry cap counts reservations or retries after the first**: `max_attempts = 3` allows three
   reservations where "3 retries" would allow four, the usual off-by-one.

</details>

### Part 1

**状态**：按 `task_id` 索引的字典 `_tasks` 保存每个任务的权威状态，其中包括提交序号 `seq`（这里从 0 开始计数，不影响任何顺序）；一个元素为 `(seq, task_id)` 的*最小堆*（min-heap）`_ready` 保存当前所有 `ready` 任务。`reserve` 弹出最小的元素，`submit` 和每次回到 `ready` 都压入一个元素。

**顺序**：放回的任务以自己原来的 `seq` 入堆，所以排在所有比它晚提交的任务前面；如果改用 FIFO `deque` 往队尾追加，它就会排到它们后面。在例子里，`fail('t2', ...)` 之后堆中是 `(1, 't2')` 和 `(2, 't3')`，所以 `reserve` 再次交出 `t2`。

**token**：每次 `reserve` 都从计数器 `_next_token` 取一个新的数，所以同一个 token 不会发出两次；任务只保存当前这次领取的 token，领取结束时它变回 `None`。所以旧 token 再也不会匹配，即使持有它的 worker 仍以为自己拥有这个任务。

**`_lookup_reserved`** 是 `complete` 和 `fail` 共用的唯一校验。未知的 `task_id` 抛出 `UnknownTaskError`；其余情况（token 错误、token 属于已经结束的领取、任务根本不处于 `reserved`，包括已经 `completed` 的任务）都抛出 `InvalidReservationError`，因为在每种情况下，调用方的 token 都不是任务当前的领取。

```python
import heapq
from typing import Any, NamedTuple

READY, RESERVED, COMPLETED = "ready", "reserved", "completed"


class UnknownTaskError(Exception):
    """task_id was never passed to submit."""


class InvalidReservationError(Exception):
    """token is not the task's current reservation."""


class Reservation(NamedTuple):
    task_id: str
    token: int
    payload: Any


class _Task:
    __slots__ = ("payload", "seq", "status", "token")

    def __init__(self, payload: Any, seq: int):
        self.payload = payload
        self.seq = seq  # submission number, fixed for the task's whole life
        self.status = READY
        self.token = None


class WorkQueue:
    def __init__(self) -> None:
        self._tasks: dict[str, _Task] = {}  # the authoritative state of every task
        self._ready = []  # min-heap of (seq, task_id)
        self._next_token = 0

    def submit(self, task_id: str, payload: Any) -> None:
        """Adds a ready task with the next submission number; raises ValueError on duplicate task_id."""
        if task_id in self._tasks:
            raise ValueError(f"duplicate task_id {task_id!r}")
        seq = len(self._tasks)  # warning: a rejected submit adds nothing, so the numbers stay consecutive
        self._tasks[task_id] = _Task(payload, seq)
        heapq.heappush(self._ready, (seq, task_id))

    def reserve(self, worker_id: str) -> "Reservation | None":
        """Reserves the earliest-submitted ready task with a fresh token and returns its Reservation, or None."""
        if not self._ready:
            return None
        _, task_id = heapq.heappop(self._ready)  # the smallest submission number
        task = self._tasks[task_id]
        self._next_token += 1
        task.status, task.token = RESERVED, self._next_token
        return Reservation(task_id, task.token, task.payload)

    def _lookup_reserved(self, task_id: str, token: object) -> _Task:
        """Returns the reserved _Task for (task_id, token);
        raises UnknownTaskError or InvalidReservationError otherwise."""
        task = self._tasks.get(task_id)
        if task is None:
            raise UnknownTaskError(task_id)
        if task.status != RESERVED or task.token != token:
            raise InvalidReservationError(task_id, token)
        return task

    def complete(self, task_id: str, token: object) -> None:
        task = self._lookup_reserved(task_id, token)
        task.status, task.token = COMPLETED, None

    def fail(self, task_id: str, token: object) -> None:
        task = self._lookup_reserved(task_id, token)
        task.status, task.token = READY, None
        # warning: the original seq, not a fresh one; appending to a FIFO would put it behind newer tasks
        heapq.heappush(self._ready, (task.seq, task_id))
```

**代价**：每次 `submit`、`reserve` 和回到 `ready` 都是一次堆操作，有 $n$ 个任务时是 $O(\log n)$；`complete` 是 $O(1)$。在这个类上运行 Part 1 的例子：

```python
q = WorkQueue()
q.submit('t1', 'build')
q.submit('t2', 'test')
q.submit('t3', 'deploy')
r1, r2 = q.reserve('w1'), q.reserve('w2')
q.complete('t1', r1.token)
q.fail('t2', r2.token)
r3 = q.reserve('w3')
assert (r1.task_id, r2.task_id, r3.task_id) == ('t1', 't2', 't2')      # t2 goes ahead of t3
try:
    q.complete('t2', r2.token)
    raise AssertionError("stale token accepted")
except InvalidReservationError:
    q.complete('t2', r3.token)
assert q.reserve('w4').task_id == 't3'
```

<details>
<summary>English Original</summary>

**State.** A dict `_tasks` keyed by `task_id` holds each task's authoritative state, including its submission
number `seq` (counted from 0 here, which changes no order), and a min-heap `_ready` of `(seq, task_id)` holds the
tasks currently `ready`. `reserve` pops the smallest entry, and `submit` and every return to `ready` push one.

**Order.** A returned task is pushed under its own old `seq`, so it comes out ahead of every task submitted after
it; a FIFO `deque` with an append at the back would put it behind them. In the example, after `fail('t2', ...)` the
heap holds `(1, 't2')` and `(2, 't3')`, so `reserve` hands out `t2` again.

**Tokens.** Every `reserve` takes a fresh number from the counter `_next_token`, so no token is ever issued twice,
and the task keeps only the token of its current reservation, which goes back to `None` when the reservation ends.
An old token therefore never matches again, even in the hands of a worker that still believes it owns the task.

**`_lookup_reserved`** is the one check that `complete` and `fail` share. An unknown `task_id` raises
`UnknownTaskError`; anything else (a wrong token, a token from a reservation that already ended, a task that is not
`reserved` at all, an already-`completed` one included) raises `InvalidReservationError`, because in each case the
caller's token is not the task's current reservation.

**Cost.** Each `submit`, `reserve` and return to `ready` is one heap operation, $O(\log n)$ for $n$ tasks;
`complete` is $O(1)$. The Part 1 example, run on this class:

</details>

### Part 2

**租约堆**：元素为 `(deadline, task_id, token)` 的最小堆 `_leases` 每次领取压入一个元素，出堆顺序恰好是回收过程要求的顺序：先按截止时刻，再按 `task_id`。

**惰性删除**（lazy deletion）：堆中的元素从不直接删除。`_reclaim_expired` 弹出一个元素时，如果其中的 `token` 等于任务*当前*的 token，说明任务仍处于这次领取，而且确实已经过期；如果是其他 token，说明任务在入堆之后已经完成、失败或被重新领取，这个过时的元素直接丢弃即可。回收过程只在 `deadline < now` 时弹出：严格小于，因为租约在截止时刻本身仍然有效。

**回收在哪里运行**：我们在原位扩展 `_Task` 和 `WorkQueue`：为 `_Task` 增加 `deadline`，为 `WorkQueue` 增加 `_clock`、`_lease_duration` 和 `_leases`，并抽出 `_release`，让 `fail` 和 `_reclaim_expired` 共用回到 `ready` 的路径。`submit`、`reserve` 和 `_lookup_reserved` 一进入就调用 `_reclaim_expired()`，先于其他所有操作：`submit` 先把过期的任务放回 `ready`，再加入新任务；`complete` 和 `fail` 先回收刚刚过期的租约，再校验它的 token，于是校验失败。

**例子**：`t=0` 时，`reserve('A')` 压入 `(5, 't1', 1)`。`t=7` 时，`reserve('B')` 先弹出这个元素：`5 < 7`，而且 token 1 仍是 `t1` 当前的 token，所以 `t1` 回到 `ready`；然后 `reserve` 把 `t1` 交给 B，token 为 2，并压入 `(12, 't1', 2)`。token 1 已经不再匹配，所以 `complete('t1', rA.token)` 抛出异常。`complete('t1', rB.token)` 之后，元素 `(12, 't1', 2)` 留在堆中，直到时刻 12 之后的第一次调用把它弹出，发现 `t1` 已不处于 `reserved`，于是丢弃。

**代价**：设到目前为止的方法调用次数为 $n$。每次领取压入一个元素，每个元素至多弹出一次，所以堆中的元素始终不超过 $n$ 个，而 $n$ 次调用的堆操作总共是 $O(n \log n)$，均摊每次调用 $O(\log n)$。

```py
class _Task:
    __slots__ = ("payload", "seq", "status", "token", "deadline")

    def __init__(self, payload: Any, seq: int):
        self.payload = payload
        self.seq = seq
        self.status = READY
        self.token = None
        self.deadline = None


class WorkQueue:
    def __init__(self, clock: ManualClock, lease_duration: int) -> None:
        self._clock = clock
        self._lease_duration = lease_duration
        self._tasks: dict[str, _Task] = {}
        self._ready = []  # min-heap of (seq, task_id)
        self._next_token = 0
        self._leases = []  # min-heap of (deadline, task_id, token)

    def submit(self, task_id: str, payload: Any) -> None:
        """Reclaims expired leases, then adds a ready task; raises ValueError on duplicate task_id."""
        # warning: submit reclaims too, so expired tasks re-enter ready before this one is added
        self._reclaim_expired()
        if task_id in self._tasks:
            raise ValueError(f"duplicate task_id {task_id!r}")
        seq = len(self._tasks)
        self._tasks[task_id] = _Task(payload, seq)
        heapq.heappush(self._ready, (seq, task_id))

    def reserve(self, worker_id: str) -> "Reservation | None":
        """Reclaims expired leases, then reserves the earliest-submitted ready task with a fresh token
        and lease; returns its Reservation, or None if no task is ready."""
        self._reclaim_expired()
        if not self._ready:
            return None
        _, task_id = heapq.heappop(self._ready)
        task = self._tasks[task_id]
        self._next_token += 1
        task.status, task.token = RESERVED, self._next_token
        # the lease is recorded here; lazy deletion handles stale entries in _reclaim_expired
        task.deadline = self._clock.now() + self._lease_duration
        heapq.heappush(self._leases, (task.deadline, task_id, task.token))
        return Reservation(task_id, task.token, task.payload)

    def _lookup_reserved(self, task_id: str, token: object) -> _Task:
        """Runs _reclaim_expired, then returns the reserved _Task for (task_id, token);
        raises UnknownTaskError or InvalidReservationError otherwise."""
        self._reclaim_expired()  # warning: before the token check, this lease may just have expired
        task = self._tasks.get(task_id)
        if task is None:
            raise UnknownTaskError(task_id)
        if task.status != RESERVED or task.token != token:
            raise InvalidReservationError(task_id, token)
        return task

    def complete(self, task_id: str, token: object) -> None:
        task = self._lookup_reserved(task_id, token)
        task.status, task.token, task.deadline = COMPLETED, None, None

    def fail(self, task_id: str, token: object) -> None:
        task = self._lookup_reserved(task_id, token)
        self._release(task_id, task)

    def _release(self, task_id: str, task: _Task) -> None:
        """Clears task's reservation and returns it to the ready heap under its original seq."""
        task.status, task.token, task.deadline = READY, None, None
        heapq.heappush(self._ready, (task.seq, task_id))

    def _reclaim_expired(self) -> None:
        """Releases every active lease with deadline < now, discarding stale heap entries."""
        # we never remove a lease from the heap directly (lazy deletion):
        # a popped entry whose token is still the task's current token has really expired, any other is stale
        now = self._clock.now()
        while self._leases and self._leases[0][0] < now:  # warning: '<', not '<=', a lease is valid through its deadline
            _, task_id, token = heapq.heappop(self._leases)
            task = self._tasks[task_id]
            if task.status == RESERVED and task.token == token:  # warning: otherwise this entry is stale, we discard it
                self._release(task_id, task)
```

Part 2 的例子：

```py
clock = ManualClock()
q = WorkQueue(clock, lease_duration=5)
q.submit('t1', 'x')
rA = q.reserve('A')
clock.advance(7)
rB = q.reserve('B')
assert rB.task_id == 't1'
try:
    q.complete('t1', rA.token)
    raise AssertionError("expired token accepted")
except InvalidReservationError:
    q.complete('t1', rB.token)
```

<details>
<summary>English Original</summary>

**The lease heap.** A min-heap `_leases` of `(deadline, task_id, token)` gets one entry per reservation and pops
them in exactly the order a reclaiming pass must follow: by deadline, then by `task_id`.

**Lazy deletion.** Entries are never removed directly. When `_reclaim_expired` pops one, a `token` equal to the
task's *current* token means the task is still on that reservation and it really has expired; any other token means
the task was completed, failed or re-reserved since the push, and the stale entry is simply dropped. The pass pops
only while `deadline < now`: strictly, since a lease is still valid at its deadline itself.

**Where the pass runs.** We extend `_Task` and `WorkQueue` in place: add `deadline` to `_Task`, add `_clock`,
`_lease_duration` and `_leases` to `WorkQueue`, and extract `_release` so that `fail` and `_reclaim_expired` share
the return-to-`ready` path. `_reclaim_expired()` is called at the entry of `submit`, `reserve` and
`_lookup_reserved`, before anything else: `submit` puts the expired tasks back in `ready` before it adds the new
one, and `complete` and `fail` reclaim a lease that has just expired before they check its token, which then fails.

**The example.** At `t=0`, `reserve('A')` pushes `(5, 't1', 1)`. At `t=7`, `reserve('B')` first pops that entry:
`5 < 7` and token 1 is still the current token of `t1`, so `t1` returns to `ready`; then `reserve` hands `t1` to B
with token 2 and pushes `(12, 't1', 2)`. Token 1 no longer matches, so `complete('t1', rA.token)` raises. After
`complete('t1', rB.token)` the entry `(12, 't1', 2)` stays in the heap until the first call after time 12, which
pops it, sees that `t1` is no longer `reserved` and drops it.

**Cost.** Let $n$ be the number of method calls so far. Each reservation pushes one entry and each entry is popped
at most once, so the heap never holds more than $n$ entries, and the heap work over $n$ calls totals $O(n \log n)$:
amortized $O(\log n)$ per call.

The Part 2 example:

</details>

### Part 3

新增 `DEAD` 状态、`_Task` 上的尝试计数 `attempts`（在 `reserve` 时递增），以及 `WorkQueue` 上的 `_max_attempts` 与 `_dead`。由于 `fail` 和 `_reclaim_expired` 已经统一通过 `_release` 处理离开 `reserved` 状态的任务，只需更新 `_release` 这一个方法，就能让租约超时与显式失败享有完全一致的重试预算与死信逻辑。两个新方法的耗时与死亡任务数成线性：`dead_letters` 要复制列表 `_dead`，`requeue_dead` 要扫描这个列表才能删掉该任务。

```py
DEAD = "dead"


class _Task:
    __slots__ = ("payload", "seq", "status", "token", "deadline", "attempts")

    def __init__(self, payload: Any, seq: int):
        self.payload = payload
        self.seq = seq
        self.status = READY
        self.token = None
        self.deadline = None
        self.attempts = 0


class WorkQueue:
    def __init__(self, clock: ManualClock, lease_duration: int, max_attempts: int) -> None:
        self._clock = clock
        self._lease_duration = lease_duration
        self._max_attempts = max_attempts
        self._tasks: dict[str, _Task] = {}
        self._ready = []  # min-heap of (seq, task_id)
        self._dead = []  # task_ids, in the order they entered dead
        self._next_token = 0
        self._leases = []  # min-heap of (deadline, task_id, token)

    # submit, _lookup_reserved, complete, fail, _reclaim_expired unchanged from Part 2

    def reserve(self, worker_id: str) -> "Reservation | None":
        """Reclaims expired leases, then reserves the earliest-submitted ready task (incrementing attempts)
        with a fresh token and lease; returns its Reservation, or None if no task is ready."""
        self._reclaim_expired()
        if not self._ready:
            return None
        _, task_id = heapq.heappop(self._ready)
        task = self._tasks[task_id]
        task.attempts += 1  # warning: counted here, at reserve time, not in fail()
        self._next_token += 1
        task.status, task.token = RESERVED, self._next_token
        task.deadline = self._clock.now() + self._lease_duration
        heapq.heappush(self._leases, (task.deadline, task_id, task.token))
        return Reservation(task_id, task.token, task.payload)

    def _release(self, task_id: str, task: _Task) -> None:
        """Ends task's reservation: marks it dead if attempts reached max_attempts, else returns it to ready."""
        # fail and _reclaim_expired both end here, so a timeout is treated exactly like a failure
        task.token, task.deadline = None, None
        if task.attempts >= self._max_attempts:  # warning: attempts already counts the reservation that just ended
            task.status = DEAD
            self._dead.append(task_id)
        else:
            task.status = READY
            heapq.heappush(self._ready, (task.seq, task_id))

    def dead_letters(self) -> list[str]:
        self._reclaim_expired()
        return list(self._dead)  # we return a copy

    def requeue_dead(self, task_id: str) -> None:
        """Reclaims expired leases, then returns a dead task to ready with attempts reset to 0 and its
        original seq; raises UnknownTaskError if unknown or ValueError if not dead."""
        self._reclaim_expired()
        task = self._tasks.get(task_id)
        if task is None:
            raise UnknownTaskError(task_id)
        if task.status != DEAD:
            raise ValueError(f"{task_id!r} is not in the dead-letter queue")
        self._dead.remove(task_id)
        task.status, task.attempts = READY, 0
        heapq.heappush(self._ready, (task.seq, task_id))  # warning: under its original seq, not at the back of the line
```

`max_attempts = 1` 无需任何特殊分支：首次领取已将 `attempts` 递增至 `1`，因此只要经历一次 `fail` 或租约过期，任务即直接进入 `dead`。

<details>
<summary>English Original</summary>

Add `DEAD`, an `attempts` counter on `_Task` (incremented at `reserve` time), and `_max_attempts` /
`_dead` on `WorkQueue`. Because both `fail` and `_reclaim_expired` already send a task leaving `reserved`
through `_release`, updating that one method handles explicit failures and lease timeouts identically.
The two new methods take time linear in the number of dead tasks, since `dead_letters` copies the list `_dead` and
`requeue_dead` removes the task from it with a scan.

`max_attempts = 1` needs no special case: the first reservation already brings `attempts` to `1`, so a
single `fail` (or a single expiry) sends the task straight to `dead`.

</details>

### Part 4

**思路**：每个任务记录自己未完成的依赖数，并且知道哪些任务依赖它：完成一个任务时，只需给等待它的任务减计数；一个任务死亡时，也只会波及依赖它的任务。

**状态**：每个任务保存 `deps`（去重后的依赖 id）和 `pending`（其中尚未 `completed` 的个数）。在任务之外，`_dependents` 把每个任务映射到它的下游任务构成的字典，也就是*反向边*（reverse edge）；用字典是为了让同一个任务重复连接也无害。`submit` 用 `dict.fromkeys` 去掉重复的 id，而且必须去掉：列出两次的 id 会在 `pending` 中计两次，却只在 `_dependents` 中出现一次，于是 `pending` 永远减不到 0。

- **就绪堆**：现在只存放处于 `ready` 且 `pending == 0` 的任务，所以 `reserve` 不用改，堆顶就是最早提交的未阻塞任务。任务在三种时机入堆：提交或 `requeue_dead` 时 `pending == 0`（在 `_link` 中）；领取之后回到 `ready`（它当时已经解除阻塞）；`complete` 把它的 `pending` 减到 0。
- **`submit`**：先检查所有条件，再做任何修改，所以被拒绝的 `submit` 不改变任何状态；然后 `_link` 统计尚未 `completed` 的依赖，并从每个这样的依赖连一条反向边。
- **`complete`**：弹出已完成任务的反向边（以后再也用不到），并给每个仍处于 `ready` 的下游任务的 `pending` 减一。已死亡的下游任务被跳过：如果它以后被重新入队，`_link` 会从头重新计算它的 `pending`。
- **死亡**：`_release` 中的死亡沿反向边做 DFS，把每个尚未死亡的下游任务杀死一次：一找到就标记为 `dead`，所以能经两条路径到达的任务只收集一次。DFS 的顺序是任意的，所以被波及的任务按 `seq` 排序后追加在该任务之后。它们都不在就绪堆中：每个都是经由一条来自未完成任务的边到达的，所以它的 `pending` 至少为 1。
- **`requeue_dead`**：还会拒绝有死亡依赖的任务，因为那个依赖永远不会完成；否则重置任务并调用 `_link`，只为这一个任务重建 `pending` 和反向边。

例子里的反向边是 `a: c, e`、`b: d`、`c: d` 和 `d: f`，调用过程如下：

```text
submit a, b, c, d, e, f   堆：a、b     pending：c 1、d 2、e 1、f 1
reserve a, b              堆为空       reserve('w3') 返回 None
complete a                堆：c、e     c 和 e 的 pending 变为 0
reserve c, fail b         堆：b、e     第 1 次尝试（共 2 次）：b 回到 ready
reserve b, complete c     堆：e        d 的 pending 从 2 变为 1：它还在等 b
reserve e                 堆为空       reserve('w3') 返回 None
fail b                    堆为空       第 2 次尝试（共 2 次）：b 死亡，DFS 杀死 d，再杀死 f：死亡 b、d、f
```

**代价**：设调用次数为 $n$。每次 `submit` 或 `requeue_dead` 最多加 10 条边，每条边最多被 `complete` 或死亡移除一次，所以所有调用的边操作合计 $O(n)$。每次死亡（直接死亡或级联死亡）都结束一段由某次 `submit` 或 `requeue_dead` 开始的存活期，所以死亡最多 $n$ 次，每次花 $O(1)$ 加上排序中分摊到它的部分。每次堆操作 $O(\log n)$，所以 $n$ 次调用的依赖维护合计 $O(n \log n)$，`reserve` 仍然是均摊 $O(\log n)$。

```py
class _Task:
    __slots__ = ("payload", "seq", "status", "token", "deadline", "attempts", "deps", "pending")

    def __init__(self, payload: Any, seq: int, deps: tuple[str, ...]):
        self.payload = payload
        self.seq = seq
        self.status = READY
        self.token = None
        self.deadline = None
        self.attempts = 0
        self.deps = deps  # distinct dependency ids
        self.pending = 0  # how many of them are not yet completed


class WorkQueue:
    def __init__(self, clock: ManualClock, lease_duration: int, max_attempts: int) -> None:
        self._clock = clock
        self._lease_duration = lease_duration
        self._max_attempts = max_attempts
        self._tasks: dict[str, _Task] = {}
        self._ready = []  # min-heap of (seq, task_id), of the ready tasks with pending == 0, and only those
        self._dead = []
        self._next_token = 0
        self._leases = []
        self._dependents: dict[str, dict[str, None]] = {}  # reverse edges: task_id -> its not-yet-dead dependants

    # reserve, _lookup_reserved, fail, _reclaim_expired, dead_letters unchanged from Part 3

    def _link(self, task_id: str, task: _Task) -> None:
        """Counts task's incomplete dependencies, registers reverse edges, and pushes to _ready if unblocked."""
        task.pending = 0
        for dep_id in task.deps:
            if self._tasks[dep_id].status != COMPLETED:
                task.pending += 1
                self._dependents.setdefault(dep_id, {})[task_id] = None  # warning: a dict, so linking twice is harmless
        if task.pending == 0:
            heapq.heappush(self._ready, (task.seq, task_id))

    def submit(self, task_id: str, payload: Any, depends_on: "Sequence[str]" = ()) -> None:
        """Reclaims expired leases, validates task_id and depends_on, then adds and links the task;
        raises ValueError on duplicate task_id or dead dependency, or UnknownTaskError on unknown dependency."""
        self._reclaim_expired()
        if task_id in self._tasks:
            raise ValueError(f"duplicate task_id {task_id!r}")
        deps = tuple(dict.fromkeys(depends_on))  # warning: a repeated id must count once, or pending never reaches 0
        for dep_id in deps:
            # warning: task_id itself is not stored yet, so a self-dependency lands here too
            if dep_id not in self._tasks:
                raise UnknownTaskError(dep_id)
        for dep_id in deps:
            if self._tasks[dep_id].status == DEAD:
                raise ValueError(f"dependency {dep_id!r} is dead")

        # warning: everything is validated above first, a rejected submit must change nothing
        task = _Task(payload, len(self._tasks), deps)
        self._tasks[task_id] = task
        self._link(task_id, task)

    def complete(self, task_id: str, token: object) -> None:
        """Marks a reserved task completed and unblocks ready dependants whose pending count hits 0;
        raises UnknownTaskError or InvalidReservationError via _lookup_reserved."""
        task = self._lookup_reserved(task_id, token)
        task.status, task.token, task.deadline = COMPLETED, None, None
        for child_id in self._dependents.pop(task_id, ()):  # each edge is used once: its source is now final
            child = self._tasks[child_id]
            if child.status == READY:  # warning: a dead child is skipped, requeue_dead recounts from scratch
                child.pending -= 1
                if child.pending == 0:
                    heapq.heappush(self._ready, (child.seq, child_id))

    def _release(self, task_id: str, task: _Task) -> None:
        """Ends task's reservation: returns it to ready if attempts remain, else kills it and its dependants."""
        task.token, task.deadline = None, None
        if task.attempts < self._max_attempts:
            # warning: pending is 0 here, since the task was reserved, so it goes straight back on the heap
            task.status = READY
            heapq.heappush(self._ready, (task.seq, task_id))
            return

        # first the task itself dies
        task.status = DEAD
        self._dead.append(task_id)
        # then a DFS over the reverse edges kills every not-yet-dead dependant once
        doomed, stack = [], [task_id]
        while stack:
            # the edges out of a dead task are dropped; requeue_dead re-adds them
            for child_id in self._dependents.pop(stack.pop(), ()):
                child = self._tasks[child_id]
                if child.status != DEAD:
                    child.status = DEAD  # warning: marked at once, so a child reachable by two paths is collected once
                    doomed.append(child_id)
                    stack.append(child_id)
        # warning: the DFS order is arbitrary, the statement says ascending seq
        doomed.sort(key=lambda child_id: self._tasks[child_id].seq)
        self._dead.extend(doomed)

    def requeue_dead(self, task_id: str) -> None:
        """Reclaims expired leases, then revives a dead task with attempts reset to 0 and re-links its
        dependencies; raises UnknownTaskError if unknown, or ValueError if not dead or a dependency is dead."""
        self._reclaim_expired()
        task = self._tasks.get(task_id)
        if task is None:
            raise UnknownTaskError(task_id)
        if task.status != DEAD:
            raise ValueError(f"{task_id!r} is not in the dead-letter queue")
        if any(self._tasks[dep_id].status == DEAD for dep_id in task.deps):
            # warning: otherwise a ready task could wait on a dead one forever
            raise ValueError(f"{task_id!r} has a dead dependency")
        self._dead.remove(task_id)
        task.status, task.attempts = READY, 0
        self._link(task_id, task)
```

Part 4 的例子：

```py
q = WorkQueue(ManualClock(), lease_duration=10, max_attempts=2)
q.submit('a', 'x')
q.submit('b', 'x')
q.submit('c', 'x', depends_on=['a'])
q.submit('d', 'x', depends_on=['b', 'c'])
q.submit('e', 'x', depends_on=['a'])
q.submit('f', 'x', depends_on=['d'])
rA, rB = q.reserve('w1'), q.reserve('w2')
assert (rA.task_id, rB.task_id) == ('a', 'b') and q.reserve('w3') is None
q.complete('a', rA.token)
rC = q.reserve('w1')
assert rC.task_id == 'c'
q.fail('b', rB.token)
rB2 = q.reserve('w2')
assert rB2.task_id == 'b'
q.complete('c', rC.token)
rE = q.reserve('w1')
assert rE.task_id == 'e' and q.reserve('w3') is None
q.fail('b', rB2.token)
assert q.dead_letters() == ['b', 'd', 'f']
try:
    q.requeue_dead('d')
    raise AssertionError("revived with a dead dependency")
except ValueError:
    pass
```

<details>
<summary>English Original</summary>

**The idea.** Each task counts its unfinished dependencies, and each task knows its dependants: a completion then
counts down only the tasks that wait for it, and a death reaches only the tasks that depend on it.

**State.** Each task stores `deps`, its distinct dependency ids, and `pending`, the number of them not yet
`completed`. Next to the tasks, `_dependents` sends each task to the dict of its dependants (the reverse edges); a
dict, so that linking a task twice is harmless. `submit` drops repeated ids with `dict.fromkeys`, and it must: an
id listed twice would count twice in `pending` but appear once in `_dependents`, so `pending` would never reach 0.

- **The ready heap** now holds only tasks that are `ready` and have `pending == 0`, so `reserve` is unchanged: the
  top of the heap is the earliest-submitted unblocked task. A task is pushed when it is submitted or requeued with
  `pending == 0` (in `_link`), when it returns to `ready` after a reservation (it was unblocked then), and when
  `complete` brings its `pending` to 0.
- **`submit`** checks everything before it changes anything, so a rejected `submit` changes nothing; then `_link`
  counts the dependencies that are not yet `completed` and adds a reverse edge from each of them.
- **`complete`** pops the reverse edges of the finished task, which are never needed again, and decrements
  `pending` of every dependant that is still `ready`. A dead dependant is skipped: if it is ever requeued, `_link`
  counts its `pending` again from scratch.
- **A death** in `_release` runs a DFS over the reverse edges and kills each not-yet-dead dependant once: it is
  marked `dead` as soon as it is found, so a task reachable by two paths is collected once. The DFS order is
  arbitrary, so the doomed tasks are sorted by `seq` and appended after the task itself. None of them is on the
  ready heap: each was reached over an edge from a task that has not completed, so its `pending` is at least 1.
- **`requeue_dead`** also refuses a task with a dead dependency, which could never complete; otherwise it resets
  the task and calls `_link`, which rebuilds `pending` and the edges of that one task.

In the example the reverse edges are `a: c, e`, `b: d`, `c: d` and `d: f`, and the calls go:

```text
submit a, b, c, d, e, f   heap: a, b    pending: c 1, d 2, e 1, f 1
reserve a, b              heap empty    reserve('w3') returns None
complete a                heap: c, e    c and e reach pending 0
reserve c, fail b         heap: b, e    attempt 1 of 2: b returns to ready
reserve b, complete c     heap: e       d goes from pending 2 to 1: it still waits for b
reserve e                 heap empty    reserve('w3') returns None
fail b                    heap empty    attempt 2 of 2: b dies, the DFS kills d, then f: dead b, d, f
```

**Cost.** Let $n$ be the number of calls. Each `submit` or `requeue_dead` adds at most 10 edges, and each edge is
removed at most once, by a `complete` or by a death, so the edge work over all calls is $O(n)$. Each death, direct
or by cascade, ends a stay in a live state that a `submit` or a `requeue_dead` started, so there are at most $n$
deaths, each costing $O(1)$ plus its part of the sort. With $O(\log n)$ per heap operation, the dependency
bookkeeping totals $O(n \log n)$ over $n$ calls, and `reserve` is still amortized $O(\log n)$.

The Part 4 example:

</details>

### Part 5

被抢占的任务不属于此前维护的任何集合：它既不在 `ready` 堆中，也不持有租约。为此引入第三个最小堆 `_cooling`，存放元素 `(release_time, task_id)`。该堆中的条目永不会失效，因为没有任何其他操作能改变 `cooling` 任务的状态：它没有有效 token 来调用 `complete` 或 `fail`，`requeue_dead` 会拒绝非 `dead` 任务，级联死亡也触及不到它（因为依赖死亡任务的任务必然存在未完成依赖，不可能曾被领取过）。

`preempt` 相当于目标改为冷却堆的 `_release`：扣回本次未计数的 `attempts`，并将任务压入 `_cooling` 而非就绪堆。先前那次领取留在租约堆中的旧条目无需显式删除，`_reclaim_expired` 见到任务不再以该 token 处于 `reserved` 时会自动丢弃。

回收过程增加第二步：冷却到期的任务以 `(seq, task_id)` 为键重新压入就绪最小堆，与其他返回 `ready` 的路径完全一致，因此天然按原始提交序号排序（若用 FIFO `deque` 则不得不线性查找插入点）。每次抢占仅引入一次入堆与一次出堆，耗时 $O(\log n)$。下面是合并了 Parts 1–5 的完整可运行实现。

```python
from collections.abc import Sequence
import heapq
from typing import Any, NamedTuple

READY, RESERVED, COMPLETED, DEAD, COOLING = "ready", "reserved", "completed", "dead", "cooling"


class UnknownTaskError(Exception):
    """task_id was never passed to submit."""


class InvalidReservationError(Exception):
    """token is not the task's current reservation."""


class Reservation(NamedTuple):
    task_id: str
    token: int
    payload: Any


class _Task:
    __slots__ = ("payload", "seq", "status", "token", "deadline", "attempts", "deps", "pending")

    def __init__(self, payload: Any, seq: int, deps: tuple[str, ...]):
        self.payload = payload
        self.seq = seq  # submission number, fixed for the task's whole life
        self.status = READY
        self.token = None
        self.deadline = None
        self.attempts = 0
        self.deps = deps  # distinct dependency ids
        self.pending = 0  # how many of them are not yet completed


class WorkQueue:
    def __init__(self, clock: ManualClock, lease_duration: int, max_attempts: int) -> None:
        self._clock = clock
        self._lease_duration = lease_duration
        self._max_attempts = max_attempts
        self._tasks: dict[str, _Task] = {}  # the authoritative state of every task
        self._ready = []  # min-heap of (seq, task_id), of the ready tasks with pending == 0, and only those
        self._dead = []  # task_ids, in the order they entered dead
        self._next_token = 0
        self._leases = []  # min-heap of (deadline, task_id, token)
        self._dependents: dict[str, dict[str, None]] = {}  # reverse edges: task_id -> its not-yet-dead dependants
        self._cooling = []  # min-heap of (release_time, task_id)

    def _reclaim_expired(self) -> None:
        """Releases active leases with deadline < now, then returns cooling tasks with release_time <= now to ready."""
        now = self._clock.now()
        # first step: expired leases (lazy deletion -- stale entries are discarded)
        while self._leases and self._leases[0][0] < now:  # warning: '<', not '<=', a lease is valid through its deadline
            _, task_id, token = heapq.heappop(self._leases)
            task = self._tasks[task_id]
            if task.status == RESERVED and task.token == token:  # warning: otherwise this entry is stale, we discard it
                self._release(task_id, task)
        # second step: every cooldown that has ended returns to the ready heap
        while self._cooling and self._cooling[0][0] <= now:  # warning: '<=', a cooldown is over at its release time itself
            _, task_id = heapq.heappop(self._cooling)
            task = self._tasks[task_id]
            task.status = READY
            # warning: the original seq, so it sorts by enqueue order and not by when it came back
            heapq.heappush(self._ready, (task.seq, task_id))

    def _link(self, task_id: str, task: _Task) -> None:
        """Counts task's incomplete dependencies, registers reverse edges, and pushes to _ready if unblocked."""
        task.pending = 0
        for dep_id in task.deps:
            if self._tasks[dep_id].status != COMPLETED:
                task.pending += 1
                self._dependents.setdefault(dep_id, {})[task_id] = None  # warning: a dict, so linking twice is harmless
        if task.pending == 0:
            heapq.heappush(self._ready, (task.seq, task_id))

    def submit(self, task_id: str, payload: Any, depends_on: Sequence[str] = ()) -> None:
        """Runs _reclaim_expired, validates task_id and depends_on, then adds and links the task;
        raises ValueError on duplicate task_id or dead dependency, or UnknownTaskError on unknown dependency."""
        # warning: submit reclaims too, so expired tasks re-enter ready before this one is added
        self._reclaim_expired()
        if task_id in self._tasks:
            raise ValueError(f"duplicate task_id {task_id!r}")
        deps = tuple(dict.fromkeys(depends_on))  # warning: a repeated id must count once, or pending never reaches 0
        for dep_id in deps:
            # warning: task_id itself is not stored yet, so a self-dependency lands here too
            if dep_id not in self._tasks:
                raise UnknownTaskError(dep_id)
        for dep_id in deps:
            if self._tasks[dep_id].status == DEAD:
                raise ValueError(f"dependency {dep_id!r} is dead")

        # warning: everything is validated above first, a rejected submit must change nothing
        task = _Task(payload, len(self._tasks), deps)
        self._tasks[task_id] = task
        self._link(task_id, task)

    def reserve(self, worker_id: str) -> "Reservation | None":
        """Runs _reclaim_expired, then reserves the earliest-submitted ready unblocked task (incrementing
        attempts) with a fresh token and lease; returns its Reservation, or None if none qualifies."""
        self._reclaim_expired()
        if not self._ready:
            return None
        _, task_id = heapq.heappop(self._ready)  # the smallest submission number
        task = self._tasks[task_id]
        task.attempts += 1  # warning: counted here, at reserve time, not in fail()
        self._next_token += 1
        task.status, task.token = RESERVED, self._next_token
        task.deadline = self._clock.now() + self._lease_duration
        heapq.heappush(self._leases, (task.deadline, task_id, task.token))
        return Reservation(task_id, task.token, task.payload)

    def _lookup_reserved(self, task_id: str, token: object) -> _Task:
        """Runs _reclaim_expired, then returns the reserved _Task for (task_id, token);
        raises UnknownTaskError or InvalidReservationError otherwise."""
        self._reclaim_expired()  # warning: before the token check, this lease may just have expired
        task = self._tasks.get(task_id)
        if task is None:
            raise UnknownTaskError(task_id)
        if task.status != RESERVED or task.token != token:
            raise InvalidReservationError(task_id, token)
        return task

    def complete(self, task_id: str, token: object) -> None:
        """Marks a reserved task completed and unblocks ready dependants whose pending count hits 0;
        raises UnknownTaskError or InvalidReservationError via _lookup_reserved."""
        task = self._lookup_reserved(task_id, token)
        task.status, task.token, task.deadline = COMPLETED, None, None
        for child_id in self._dependents.pop(task_id, ()):  # each edge is used once: its source is now final
            child = self._tasks[child_id]
            if child.status == READY:  # warning: a dead child is skipped, requeue_dead recounts from scratch
                child.pending -= 1
                if child.pending == 0:
                    heapq.heappush(self._ready, (child.seq, child_id))

    def fail(self, task_id: str, token: object) -> None:
        task = self._lookup_reserved(task_id, token)
        self._release(task_id, task)

    def _release(self, task_id: str, task: _Task) -> None:
        """Ends task's reservation: returns it to ready if attempts remain, else kills it and its dependants."""
        # fail and _reclaim_expired both end here, so a timeout is treated exactly like a failure
        task.token, task.deadline = None, None
        if task.attempts < self._max_attempts:
            # warning: pending is 0 here, since the task was reserved, so it goes straight back on the heap
            task.status = READY
            heapq.heappush(self._ready, (task.seq, task_id))
            return

        # first the task itself dies
        task.status = DEAD
        self._dead.append(task_id)
        # then a DFS over the reverse edges kills every not-yet-dead dependant once
        doomed, stack = [], [task_id]
        while stack:
            # the edges out of a dead task are dropped; requeue_dead re-adds them
            for child_id in self._dependents.pop(stack.pop(), ()):
                child = self._tasks[child_id]
                if child.status != DEAD:
                    child.status = DEAD  # warning: marked at once, so a child reachable by two paths is collected once
                    doomed.append(child_id)
                    stack.append(child_id)
        # warning: the DFS order is arbitrary, the statement says ascending seq
        doomed.sort(key=lambda child_id: self._tasks[child_id].seq)
        self._dead.extend(doomed)

    def dead_letters(self) -> list[str]:
        self._reclaim_expired()
        return list(self._dead)  # we return a copy

    def requeue_dead(self, task_id: str) -> None:
        """Runs _reclaim_expired, then revives a dead task with attempts reset to 0 and re-links its
        dependencies; raises UnknownTaskError if unknown, or ValueError if not dead or a dependency is dead."""
        self._reclaim_expired()
        task = self._tasks.get(task_id)
        if task is None:
            raise UnknownTaskError(task_id)
        if task.status != DEAD:
            raise ValueError(f"{task_id!r} is not in the dead-letter queue")
        if any(self._tasks[dep_id].status == DEAD for dep_id in task.deps):
            # warning: otherwise a ready task could wait on a dead one forever
            raise ValueError(f"{task_id!r} has a dead dependency")
        self._dead.remove(task_id)
        task.status, task.attempts = READY, 0
        self._link(task_id, task)

    def preempt(self, task_id: str, token: object, cooldown: int) -> None:
        """Ends a reservation without counting an attempt and puts the task in cooling until now + cooldown;
        raises UnknownTaskError or InvalidReservationError via _lookup_reserved."""
        task = self._lookup_reserved(task_id, token)  # the same check as complete and fail
        task.attempts -= 1  # warning: a preemption is not an attempt, or it would eat into the retry budget
        task.status, task.token, task.deadline = COOLING, None, None  # the lease heap entry goes stale by itself
        heapq.heappush(self._cooling, (self._clock.now() + cooldown, task_id))
```

在这个类上运行 Part 5 的例子：

```python
clock = ManualClock()
q = WorkQueue(clock, lease_duration=10, max_attempts=2)
for name in 'abc':
    q.submit(name, 'x')
rA = q.reserve('w1')
clock.advance(2)
q.preempt('a', rA.token, 5)
try:
    q.complete('a', rA.token)
    raise AssertionError("token of a preempted reservation accepted")
except InvalidReservationError:
    pass
assert q.reserve('w2').task_id == 'b'                # a is cooling and is skipped
clock.advance(5)
rA2 = q.reserve('w3')
assert rA2.task_id == 'a' and rA2.token != rA.token  # the cooldown ends at t = 7, and a goes ahead of c
q.fail('a', rA2.token)
assert q.dead_letters() == []                        # one counted attempt so far, not two
```

<details>
<summary>English Original</summary>

A preempted task is in none of the sets tracked so far: it is not `ready`, and it holds no lease. A third
min-heap, `_cooling`, of `(release_time, task_id)` holds it. Its entries never go stale, because nothing else
can move a `cooling` task: it has no token to complete or fail with, `requeue_dead` rejects it, and a cascade
cannot reach it, since a task that depends on a dead task has an unfinished dependency and was never reserved.

`preempt` is `_release` with another destination: it takes the attempt back and pushes into `_cooling` instead of
the ready heap. The entry that the ended reservation left in the lease heap needs no removal, because
`_reclaim_expired` already discards an entry whose task is no longer `reserved` under that token.

The reclaiming pass gets its second step. A due entry moves to the ready heap under the key `(seq, task_id)`,
the same key as every other return to `ready`, so it is ordered by its submission number, as the statement asks;
with a FIFO `deque` we would have to search for the insertion point. A preemption costs one push and one pop,
$O(\log n)$. Below is the complete, runnable implementation combining Parts 1–5.

The Part 5 example, run on this class:

</details>

### 追问

- **至少一次（at-least-once）与恰好一次（exactly-once）**：本队列只保证*至少一次*投递——租约过期并不意味着第一个 worker 已经停止运行，两个 worker 可能同时处理同一个任务。要实现*恰好一次*，必须让 worker 产生的副作用本身具备幂等性（idempotent），或者在副作用实际生效的那一刻校验当前 token（类似 fencing token），而不能只在调用 `complete` 时校验。
- **租约长度权衡与心跳续约（heartbeat）**：`lease_duration` 过短会在仅仅运行偏慢的任务上白白消耗重试预算；过长则会让宕机 worker 持有的任务阻塞更久。引入 `heartbeat(task_id, token)` 允许存活 worker 延长截止时刻，从而在保持较短租约的同时兼顾慢任务。
- **持久化与崩溃恢复**：当前队列完全驻留内存，进程崩溃将丢失全部状态。实现持久化需采用预写日志（WAL）思路：在每次状态转移应用到内存之前先落盘记录日志，重启后重放恢复状态。
- **失败退避（back-off）**：也可以在失败或超时后引入退避延迟——任务需等到 `failure_time + backoff`（通常随尝试次数指数增长）才能再次被领取，同时保留原提交序号。此时可直接复用 Part 5 的冷却堆 `_cooling`，只需让 `_release` 把重试任务压入 `_cooling` 而非 `_ready`。

<details>
<summary>English Original</summary>

- This queue only gives *at-least-once* delivery: a lease expiring does not mean the first worker
  stopped, so two workers can end up processing the same task concurrently. Exactly-once needs the
  worker's own side effect to be idempotent, or a check against the task's current token at the point
  the effect is applied, not only when `complete` is called.
- A short `lease_duration` burns retry budget on tasks that are merely slow, while a long one leaves a
  crashed worker's task stuck longer. A `heartbeat(task_id, token)` that pushes a live worker's deadline
  forward lets the lease stay short.
- The queue lives in memory, so a crash loses everything. Durability means logging each state transition
  before applying it in memory and replaying the log after a restart.
- A back-off after a failure too: a task that fails or expires becomes reservable again only at
  `failure_time + backoff`, usually growing with its attempt count, still under its original submission
  number. The cooling heap of Part 5 serves unchanged: `_release` pushes into it instead of into the ready heap.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random
import time


class NaiveWorkQueue:
    """A direct reading of the statement: no heap, no helper shared with WorkQueue.
    Every call scans every task: for expired leases, for cooldowns that have ended, for the next
    task to reserve, and for the dependants of a task that died."""

    def __init__(self, clock, lease_duration, max_attempts):
        self.clock = clock
        self.lease_duration = lease_duration
        self.max_attempts = max_attempts
        self.status, self.payload, self.attempts = {}, {}, {}
        self.token, self.deadline, self.order, self.deps = {}, {}, {}, {}
        self.release_at = {}                 # release time of every cooling task
        self._next_token = 0
        self.dead_order = []

    def _mark_ready(self, task_id):
        self.status[task_id] = "ready"
        self.token[task_id] = None
        self.deadline[task_id] = None

    def _reclaim_all(self):
        now = self.clock.now()
        expired = sorted(                    # ascending deadline, ties by ascending task_id
            (self.deadline[t], t) for t in self.status
            if self.status[t] == "reserved" and self.deadline[t] < now
        )
        for _, task_id in expired:
            self._expire_or_kill(task_id)
        for task_id in self.status:          # then every cooldown that has ended, at its release time itself
            if self.status[task_id] == "cooling" and self.release_at[task_id] <= now:
                self._mark_ready(task_id)

    def _expire_or_kill(self, task_id):
        if self.attempts[task_id] < self.max_attempts:
            self._mark_ready(task_id)
            return
        self.status[task_id] = "dead"
        self.token[task_id] = None
        self.deadline[task_id] = None
        self.dead_order.append(task_id)
        doomed, changed = set(), True        # everything that depends on a dead task, transitively
        while changed:
            changed = False
            for t in self.status:
                if self.status[t] != "dead" and t not in doomed and any(
                        self.status[d] == "dead" or d in doomed for d in self.deps[t]):
                    doomed.add(t)
                    changed = True
        for t in sorted(doomed, key=lambda t: self.order[t]):
            self.status[t] = "dead"
            self.dead_order.append(t)

    def submit(self, task_id, payload, depends_on=()):
        self._reclaim_all()
        if task_id in self.status:
            raise ValueError(f"duplicate task_id {task_id!r}")
        for d in depends_on:
            if d not in self.status:
                raise UnknownTaskError(d)
        for d in depends_on:
            if self.status[d] == "dead":
                raise ValueError(f"dependency {d!r} is dead")
        self.payload[task_id] = payload
        self.attempts[task_id] = 0
        self.order[task_id] = len(self.order) + 1
        self.deps[task_id] = set(depends_on)
        self._mark_ready(task_id)

    def reserve(self, worker_id):
        self._reclaim_all()
        eligible = [t for t, st in self.status.items()
                    if st == "ready" and all(self.status[d] == "completed" for d in self.deps[t])]
        if not eligible:
            return None
        task_id = min(eligible, key=lambda t: self.order[t])
        self.attempts[task_id] += 1
        self._next_token += 1
        self.token[task_id] = self._next_token
        self.status[task_id] = "reserved"
        self.deadline[task_id] = self.clock.now() + self.lease_duration
        return Reservation(task_id, self.token[task_id], self.payload[task_id])

    def _check(self, task_id, token):
        self._reclaim_all()
        if task_id not in self.status:
            raise UnknownTaskError(task_id)
        if self.status[task_id] != "reserved" or self.token[task_id] != token:
            raise InvalidReservationError(task_id, token)

    def complete(self, task_id, token):
        self._check(task_id, token)
        self.status[task_id] = "completed"
        self.token[task_id] = None
        self.deadline[task_id] = None

    def fail(self, task_id, token):
        self._check(task_id, token)
        self._expire_or_kill(task_id)

    def preempt(self, task_id, token, cooldown):
        self._check(task_id, token)
        self.attempts[task_id] -= 1          # the ended reservation is not an attempt
        self.status[task_id] = "cooling"
        self.token[task_id] = None
        self.deadline[task_id] = None
        self.release_at[task_id] = self.clock.now() + cooldown

    def dead_letters(self):
        self._reclaim_all()
        return list(self.dead_order)

    def requeue_dead(self, task_id):
        self._reclaim_all()
        if task_id not in self.status:
            raise UnknownTaskError(task_id)
        if self.status[task_id] != "dead":
            raise ValueError(f"{task_id!r} is not in the dead-letter queue")
        if any(self.status[d] == "dead" for d in self.deps[task_id]):
            raise ValueError(f"{task_id!r} has a dead dependency")
        self.dead_order.remove(task_id)
        self.attempts[task_id] = 0
        self._mark_ready(task_id)


def expect(error, fn, *args, **kwargs):
    try:
        fn(*args, **kwargs)
    except error:
        return
    raise AssertionError(f"expected {error.__name__}")


# --- hand-built cases, run against both implementations ---
for Queue in (WorkQueue, NaiveWorkQueue):
    clock = ManualClock()                                # the Part 2 example
    q = Queue(clock, lease_duration=5, max_attempts=5)
    q.submit('t1', 'x')
    rA = q.reserve('A')
    clock.advance(7)
    rB = q.reserve('B')
    assert rB.task_id == 't1' and rB.token != rA.token
    expect(InvalidReservationError, q.complete, 't1', rA.token)
    q.complete('t1', rB.token)

    clock = ManualClock()                                # the Part 3 example
    q = Queue(clock, lease_duration=3, max_attempts=2)
    q.submit('t1', 'x')
    q.fail('t1', q.reserve('A').token)
    rB = q.reserve('B')
    q.fail('t1', rB.token)
    assert q.dead_letters() == ['t1'] and q.reserve('C') is None
    expect(InvalidReservationError, q.complete, 't1', rB.token)   # dead is not reserved
    q.requeue_dead('t1')
    assert q.reserve('C').task_id == 't1'
    expect(ValueError, q.requeue_dead, 't1')             # reserved, not dead
    expect(UnknownTaskError, q.requeue_dead, 'nope')

    q = Queue(ManualClock(), lease_duration=3, max_attempts=5)   # a returned task keeps its place
    for name in 'abcd':
        q.submit(name, 0)
    ra, rb, rc = q.reserve('w'), q.reserve('w'), q.reserve('w')
    q.fail('c', rc.token)
    q.fail('a', ra.token)
    assert [q.reserve('w').task_id for _ in range(3)] == ['a', 'c', 'd']   # not 'd', 'c', 'a'

    clock = ManualClock()                                # valid at the deadline, expired one tick later
    q = Queue(clock, lease_duration=3, max_attempts=5)
    q.submit('x', 0)
    q.submit('y', 0)
    rx, ry = q.reserve('w'), q.reserve('w')
    clock.advance(3)
    q.complete('x', rx.token)
    clock.advance(1)
    expect(InvalidReservationError, q.complete, 'y', ry.token)

    clock = ManualClock()                                # a pass goes by (deadline, task_id); submit runs one
    q = Queue(clock, lease_duration=4, max_attempts=1)
    q.submit('c', 0)
    q.reserve('w')                                       # c: deadline 4
    clock.advance(1)
    q.submit('b', 0)
    q.submit('a', 0)
    q.reserve('w'), q.reserve('w')                       # b, a: deadline 5
    clock.advance(5)
    q.submit('d', 0)                                     # reclaims c, then a, then b (max_attempts = 1: all dead)
    assert q.dead_letters() == ['c', 'a', 'b']

    clock = ManualClock()                                # max_attempts = 1: a single expiry is fatal
    q = Queue(clock, lease_duration=2, max_attempts=1)
    q.submit('z', 0)
    q.reserve('w')
    clock.advance(3)
    assert q.dead_letters() == ['z']

    q = Queue(ManualClock(), lease_duration=10, max_attempts=2)   # the Part 4 example
    q.submit('a', 'x')
    q.submit('b', 'x')
    q.submit('c', 'x', depends_on=['a'])
    q.submit('d', 'x', depends_on=['b', 'c'])
    q.submit('e', 'x', depends_on=['a'])
    q.submit('f', 'x', depends_on=['d'])
    rA, rB = q.reserve('w1'), q.reserve('w2')
    assert (rA.task_id, rB.task_id) == ('a', 'b') and q.reserve('w3') is None
    q.complete('a', rA.token)
    rC = q.reserve('w1')
    assert rC.task_id == 'c'                             # c and e are unblocked; c was submitted first
    q.fail('b', rB.token)
    rB2 = q.reserve('w2')
    assert rB2.task_id == 'b' and rB2.token != rB.token  # b keeps its place ahead of e
    q.complete('c', rC.token)
    rE = q.reserve('w1')
    assert rE.task_id == 'e' and q.reserve('w3') is None      # d still waits for b
    q.fail('b', rB2.token)
    assert q.dead_letters() == ['b', 'd', 'f']           # d and f die with b
    expect(ValueError, q.requeue_dead, 'd')              # b is dead
    q.complete('e', rE.token)
    assert q.reserve('w1') is None
    q.requeue_dead('b')                                  # b alone comes back; d and f stay dead
    assert q.dead_letters() == ['d', 'f']
    rB3 = q.reserve('w1')
    assert rB3.task_id == 'b'
    q.complete('b', rB3.token)
    q.requeue_dead('d')
    q.requeue_dead('f')
    assert q.reserve('w1').task_id == 'd' and q.reserve('w1') is None    # f waits for d

    q = Queue(ManualClock(), lease_duration=10, max_attempts=3)   # submit-time rejections
    q.submit('a', 0)
    expect(UnknownTaskError, q.submit, 'b', 0, depends_on=['a', 'zzz'])
    expect(UnknownTaskError, q.submit, 'b', 0, depends_on=['b'])  # self-dependency: not submitted yet
    expect(ValueError, q.submit, 'a', 0, depends_on=['a'])        # duplicate id comes first
    q.submit('b', 0, depends_on=['a', 'a'])              # rejected calls left no trace; repeats count once
    q.complete('a', q.reserve('w').token)
    assert q.reserve('w').task_id == 'b'
    q = Queue(ManualClock(), lease_duration=10, max_attempts=1)
    q.submit('a', 0)
    q.fail('a', q.reserve('w').token)
    expect(ValueError, q.submit, 'b', 0, depends_on=['a'])        # dead dependency
    q.requeue_dead('a')
    q.submit('b', 0, depends_on=['a'])

    clock = ManualClock()                                # the Part 5 example
    q = Queue(clock, lease_duration=10, max_attempts=2)
    for name in 'abc':
        q.submit(name, 0)
    rA = q.reserve('w1')
    clock.advance(2)
    q.preempt('a', rA.token, 5)                          # cooling until t = 7, attempt count back to 0
    expect(InvalidReservationError, q.complete, 'a', rA.token)
    expect(InvalidReservationError, q.preempt, 'a', rA.token, 5)          # a cooling task holds no reservation
    expect(ValueError, q.requeue_dead, 'a')              # and is not dead
    assert q.reserve('w2').task_id == 'b'                # a is skipped
    clock.advance(5)
    rA2 = q.reserve('w3')
    assert rA2.task_id == 'a' and rA2.token != rA.token  # back at t = 7, ahead of c
    q.fail('a', rA2.token)
    assert q.dead_letters() == []                        # 1 < 2 attempts, the preempted reservation did not count
    rA3 = q.reserve('w3')
    assert rA3.task_id == 'a'
    q.fail('a', rA3.token)
    assert q.dead_letters() == ['a']                     # the second counted attempt kills it
    expect(UnknownTaskError, q.preempt, 'nope', 1, 5)
    expect(InvalidReservationError, q.preempt, 'c', 1, 5)                 # c is ready, not reserved

    clock = ManualClock()                                # a cooldown ends exactly at its release time
    q = Queue(clock, lease_duration=3, max_attempts=1)
    q.submit('a', 0)
    r = q.reserve('w')                                   # lease deadline 3
    clock.advance(1)
    q.preempt('a', r.token, 10)                          # release time 11
    clock.advance(4)                                     # t = 5, past the deadline of the ended lease
    assert q.reserve('w') is None and q.dead_letters() == []      # that lease does not fire; a is still cooling
    clock.advance(5)                                     # t = 10
    assert q.reserve('w') is None
    clock.advance(1)                                     # t = 11
    r2 = q.reserve('w')
    assert r2.task_id == 'a' and r2.token != r.token

    clock = ManualClock()                                # tasks come back in submission order, not release order
    q = Queue(clock, lease_duration=10, max_attempts=3)
    for name in 'abcd':
        q.submit(name, 0)
    ra, rb, rc = q.reserve('w'), q.reserve('w'), q.reserve('w')
    q.preempt('c', rc.token, 1)
    q.preempt('a', ra.token, 3)
    clock.advance(1)
    assert q.reserve('w').task_id == 'c'                 # c is back at t = 1, ahead of d
    clock.advance(2)
    assert [q.reserve('w').task_id for _ in range(2)] == ['a', 'd']      # a is back at t = 3, ahead of d
    expect(InvalidReservationError, q.complete, 'a', ra.token)

    clock = ManualClock()                                # a cooling task keeps its dependants blocked
    q = Queue(clock, lease_duration=10, max_attempts=2)
    q.submit('a', 0)
    q.submit('b', 0, depends_on=['a'])
    r = q.reserve('w')
    q.preempt('a', r.token, 1)
    clock.advance(1)
    r2 = q.reserve('w')
    assert r2.task_id == 'a' and q.reserve('w') is None
    q.complete('a', r2.token)
    assert q.reserve('w').task_id == 'b'


# --- randomized cross-check against NaiveWorkQueue, plus the statement's invariants ---
def outcome_of(fn, *args, **kwargs):
    try:
        return ("ok", fn(*args, **kwargs))
    except Exception as e:
        return ("err", type(e).__name__)


def fuzz(seed, n_ops):
    rng = random.Random(seed)
    clock = ManualClock()
    lease_duration = rng.choice([1, 2, 3, 5])
    max_attempts = rng.choice([1, 1, 2, 3, 5])
    fast = WorkQueue(clock, lease_duration, max_attempts)
    slow = NaiveWorkQueue(clock, lease_duration, max_attempts)
    all_task_ids, issued, retired, ever_completed, outcomes = [], [], set(), set(), {}
    previous = {}

    def run(name, *args, **kwargs):
        of = outcome_of(getattr(fast, name), *args, **kwargs)
        os_ = outcome_of(getattr(slow, name), *args, **kwargs)
        assert of == os_, (seed, name, args, kwargs, of, os_)
        key = f"{name}:{'ok' if of[0] == 'ok' else 'err:' + of[1]}"
        outcomes[key] = outcomes.get(key, 0) + 1
        return of

    for step in range(n_ops):
        pick = rng.random()
        if pick < 0.25 or not all_task_ids:
            tid = rng.choice(all_task_ids) if all_task_ids and rng.random() < 0.1 else f"task{step}"
            deps = []
            if all_task_ids and rng.random() < 0.6:
                deps = [rng.choice(all_task_ids) for _ in range(rng.randint(1, 3))]   # repeats allowed
                if rng.random() < 0.05:
                    deps.append(rng.choice([f"ghost{step}", tid]))                    # unknown, or itself
            if run("submit", tid, step, depends_on=deps)[0] == "ok":
                all_task_ids.append(tid)
        elif pick < 0.45:
            of = run("reserve", f"w{step % 5}")
            if of[1] is None:
                outcomes["reserve:none"] = outcomes.get("reserve:none", 0) + 1
            else:
                assert all(of[1].token != tok for _, tok in issued)     # every token is fresh
                issued.append((of[1].task_id, of[1].token))
        elif pick < 0.85:
            method = "complete" if pick < 0.6 else "fail" if pick < 0.72 else "preempt"
            if issued and rng.random() < 0.75:
                tid, token = rng.choice(issued[-4:] if rng.random() < 0.6 else issued)
            elif rng.random() < 0.3:
                tid, token = f"ghost{step}", rng.randint(-5, 5)
            else:
                tid, token = rng.choice(all_task_ids), rng.randint(-5, 5)
            args = (tid, token, rng.choice([1, 2, 3, 5])) if method == "preempt" else (tid, token)
            before = len(slow.dead_order)
            of = run(method, *args)
            if len(slow.dead_order) - before >= 2:
                outcomes["cascade"] = outcomes.get("cascade", 0) + 1
            if method == "preempt":
                assert len(slow.dead_order) == before        # a preemption never kills a task
                assert of[0] != "ok" or slow.status[tid] == "cooling"
            if (tid, token) in retired:
                assert of == ("err", "InvalidReservationError")          # an ended reservation never revives
            if of[0] == "ok" and method == "complete":
                ever_completed.add(tid)
        elif pick < 0.90:
            clock.advance(rng.choice([0, 1, 1, 2, 3, 5]))
        elif pick < 0.95:
            run("dead_letters")
        else:
            run("requeue_dead", rng.choice(all_task_ids) if rng.random() < 0.8 else f"ghost{step}")
        for tid in all_task_ids:
            task = fast._tasks[tid]
            assert task.status == slow.status[tid] and task.token == slow.token[tid]
            assert task.attempts == slow.attempts[tid] <= max_attempts
            assert tid not in ever_completed or task.status == "completed"
            if slow.status[tid] in ("ready", "reserved"):
                assert all(slow.status[d] != "dead" for d in slow.deps[tid])      # nothing live waits on a dead task
            if slow.status[tid] in ("reserved", "cooling"):
                assert all(slow.status[d] == "completed" for d in slow.deps[tid])
            if previous.get(tid) == "cooling" and slow.status[tid] == "ready":
                outcomes["cooling:returned"] = outcomes.get("cooling:returned", 0) + 1
            previous[tid] = slow.status[tid]
        assert fast.dead_letters() == slow.dead_letters()
        retired.update(r for r in issued if slow.token[r[0]] != r[1])
    return outcomes


totals, start = {}, time.perf_counter()
for seed in range(1500):
    for key, count in fuzz(seed, 80).items():
        totals[key] = totals.get(key, 0) + count
elapsed = time.perf_counter() - start

for name in ["submit:ok", "submit:err:ValueError", "submit:err:UnknownTaskError", "reserve:ok", "reserve:none",
             "dead_letters:ok", "complete:ok", "complete:err:UnknownTaskError",
             "complete:err:InvalidReservationError", "fail:ok", "fail:err:UnknownTaskError",
             "fail:err:InvalidReservationError", "requeue_dead:ok", "requeue_dead:err:UnknownTaskError",
             "requeue_dead:err:ValueError", "cascade", "preempt:ok", "preempt:err:UnknownTaskError",
             "preempt:err:InvalidReservationError", "cooling:returned"]:
    assert totals.get(name, 0) > 50, (name, totals.get(name, 0))    # every branch fires many times
assert elapsed < 20, elapsed                             # loose bound: 120,000 steps on two queues

print("all checks passed")
```

</details>

</details>
