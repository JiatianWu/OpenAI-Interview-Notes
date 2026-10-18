# 容错工作队列

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE · Infra Eng | queue, state-machine, retry | 5 个部分 |
<!-- meta:end -->

## 题目

一个*工作队列*（work queue）存放任务，供工人（worker）领取、处理并报告结果。每个任务在提交时带有一个调用方
指定的 `task_id`（在所有提交过的任务里唯一）和一个不透明的 `payload`（队列不检查它的内容）。工人由字符串
`worker_id` 标识。一次运行里，对下面这些方法的调用总数不超过 $2 \times 10^5$。

每一次公开方法调用都是原子的：不会有两次调用相互交错执行。任务在一个小型状态机中流转，这一部分只需要其中
三种状态：

| 状态 | 含义 |
| --- | --- |
| `ready` | 已提交，当前不被任何工人持有，可以被 `reserve` |
| `reserved` | 被某个工人持有，正在处理 |
| `completed` | 已成功处理完毕，终止状态 |

### Part 1 —— 预约、完成与失败

`submit(task_id, payload)` 新建一个 `ready` 状态的任务。如果 `task_id` 之前已经提交过，抛出 `ValueError`。

每一次被接受的 `submit` 都会给它的任务一个*提交序号*（submission number）：第一个任务为 1，第二个为 2，依此
类推。任务的提交序号终生不变。

`reserve(worker_id)` 从当前处于 `ready` 的任务中，把提交序号最小的那一个交给调用它的工人——按最初提交的顺序
先进先出，不论一个任务是靠刚提交进入 `ready`，还是靠被放回而进入 `ready`。它把这个任务变为 `reserved`，返回一个
`Reservation`，其中带有 `task_id`、`payload`，以及一个全新的*凭证*（token）：这个值只对应“这一次预约这一个
任务”，之后 `complete` 和 `fail` 必须把它带回来。如果没有任何任务处于 `ready`，返回 `None`。

`complete(task_id, token)` 把任务标记为 `completed`。只有当该任务当前处于 `reserved`、且 `token` 与这次
预约签发的 token 相同时才会成功；否则抛出 `InvalidReservationError`。如果 `task_id` 从未被提交过，改为
抛出 `UnknownTaskError`。

`fail(task_id, token)` 对 `token` 的校验规则与 `complete` 完全相同。一旦校验通过，任务就变回 `ready`，
提交序号不变，所以 `reserve` 会把它排在所有比它晚提交的 ready 任务之前。这一部分不限制一个任务可以失败并被重试多少次。

> **与面试官确认：放回的任务排在哪里。** 失败之后（从 Part 2 起还包括租约超时之后），本页让任务回到它原来的位置，
> 如上所述。另一种做法是把它排到当前所有 `ready` 任务之后，当作刚提交的新任务，这样 `reserve` 就不再严格按提交
> 顺序出任务。

再次预约同一个任务——不论是因为它失败了，还是因为别的什么事件让它变回 `ready`——都会签发一个全新的
token。该任务之前任何一次预约的 token 都不会再对 `complete`/`fail` 生效，哪怕它握在一个仍然以为自己持有
这个任务的工人手里。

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

### Part 2 —— 租约超时

工人可能在预约了一个任务之后崩溃或者挂起，从此再也不调用 `complete` 或 `fail`。为了限定一个任务最多能卡住
多久，现在每一次预约都带有一个*租约*（lease）：一个过后就视为被放弃的截止时刻。

时间由下面给出的手动时钟提供；队列从不读取系统时间。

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

`WorkQueue` 的构造函数现在还接收 `clock`（一个 `ManualClock`）和一个正整数 `lease_duration`。当 `reserve`
在时刻 `t = clock.now()` 签发一次预约时，它的*租约截止时刻*（lease deadline）是 `t + lease_duration`；这次
预约在这一刻（含）之前始终有效，一旦 `clock.now()` 严格大于这个截止时刻，这次预约就*过期*了。
`lease_duration` 和时钟返回的每个读数都不超过 $10^9$。

没有后台线程扫描过期情况。取而代之的是：每次调用 `WorkQueue` 的任何一个方法（包括 `submit`），都先做一轮
*回收*（reclaiming pass）：把此刻已经过期的每一次预约结束掉，效果和对应的工人在这一刻调用了一次 `fail`
完全一样，也就是任务重新进入 `ready`，提交序号不变。一轮回收逐个处理过期的预约，按租约截止时刻从早到晚，
截止时刻相同的按 `task_id` 升序。回收完毕之后，这次调用才做它本身的事。

一旦一次预约以这种方式被回收，它的 token 就会在和 Part 1 完全一致的规则下对 `complete`/`fail` 失效——一个
仍然以为自己持有租约的工人调用 `complete`/`fail` 会得到 `InvalidReservationError`，和它跟一次显式的 `fail`
撞车没有区别。

```py
class WorkQueue:
    def __init__(self, clock: "ManualClock", lease_duration: int) -> None: ...
```

例子，`lease_duration = 5`：

```text
t=0  q.submit('t1', 'x')
t=0  rA = q.reserve('A')          # deadline = 0 + 5 = 5，在 t=5 之前（含）都有效
t=7  clock.advance(7)             # 还没有任何调用——过期要到下一次调用才会被发现
t=7  rB = q.reserve('B')          # 先回收 t1（7 > 5）：变回 ready，随即被 B 重新预约
t=7  q.complete('t1', rA.token)   # 抛出 InvalidReservationError
t=7  q.complete('t1', rB.token)   # 成功
```

### Part 3 —— 重试预算与死信队列

构造函数再多接收一个参数：正整数 `max_attempts`。现在每个任务都记着一个*尝试次数*（attempt count），即它
被预约过的次数，提交时为 0。另外多出第四种状态 `dead`，只有 `requeue_dead` 能让任务离开这个状态。

每当一个 `reserved` 的任务在没有完成的情况下离开这个状态——不论是通过 `fail`，还是通过租约过期——就看它的
尝试次数（已经包含刚刚结束的这一次预约）：如果已经达到 `max_attempts`，任务就变为 `dead`，而不是
`ready`；否则和之前一样变为 `ready`。这条规则不影响 `complete`：完成的任务照旧进入终止状态 `completed`。

`dead_letters()` 返回当前处于 `dead` 状态的全部任务的 `task_id`，按它们进入 `dead` 的先后顺序排列。

`requeue_dead(task_id)` 把一个 `dead` 状态的任务放回 `ready`，提交序号不变，并把它的尝试次数清零，于是它
又有 `max_attempts` 次预约机会。如果 `task_id` 从未被提交过，抛出 `UnknownTaskError`；
如果它当前不处于 `dead`，抛出 `ValueError`。和其它方法一样，`dead_letters` 和 `requeue_dead` 也都先做一轮
回收。

```py
class WorkQueue:
    def __init__(self, clock: "ManualClock", lease_duration: int, max_attempts: int) -> None: ...
    def dead_letters(self) -> list[str]: ...
    def requeue_dead(self, task_id: str) -> None: ...
```

例子，`lease_duration = 3`、`max_attempts = 2`：

```text
t=0  q.submit('t1', 'x')
t=0  rA = q.reserve('A')          # 第 1 次预约
t=0  q.fail('t1', rA.token)       # 目前 1 < 2 次 -> ready
t=0  rB = q.reserve('B')          # 第 2 次预约
t=0  q.fail('t1', rB.token)       # 目前 2 >= 2 次 -> dead
     q.dead_letters()             # -> ['t1']
     q.reserve('C')               # -> None，没有 ready 的任务
     q.requeue_dead('t1')         # 尝试次数清零
     rC = q.reserve('C')          # 又是第 1 次预约
```

### Part 4 —— 依赖

`submit` 多接收第三个参数 `depends_on`：一个 `task_id` 的序列，默认为空，给出该任务的*依赖*（dependency）。当
一个任务的每个依赖都已 `completed` 时，它就是*已解除阻塞*的（unblocked）；没有依赖的任务始终已解除阻塞。
`depends_on` 至多含 10 个 id，同一个 id 出现两次只算一次。

- `depends_on` 里的每个 id 都必须属于之前已提交的任务，否则 `submit` 抛出 `UnknownTaskError`。由于一个任务只能
  依赖在它之前提交的任务，依赖图中没有环。如果 `task_id` 本身已经提交过，仍然抛出 `ValueError`，并且这项
  检查先做。
- 只要有一个依赖当前处于 `dead`，`submit` 就抛出 `ValueError`。被拒绝的 `submit` 不改变任何状态。
- `reserve` 从既处于 `ready`、*又*已解除阻塞的任务中，交出提交序号最小的那一个。仍被阻塞的 `ready` 任务被跳过，
  它的位置保持不变，等解除阻塞后再按序号参与竞争。没有符合条件的任务时返回 `None`。
- 依赖处于 `dead` 的任务永远无法解除阻塞，所以它也是 `dead`。每当一个任务变为 `dead`（经由 `fail` 或租约
  过期），所有直接或经由依赖链依赖于它、且尚未 `dead` 的任务在同一步里一起变为 `dead`：先是该任务本身，
  再是其余任务，按提交序号从小到大。它们的尝试次数保持不变。`dead_letters()` 按任务变为 `dead` 的先后顺序列出，
  这些任务也包括在内。
- `requeue_dead(task_id)` 遵循 Part 3，并且在该任务的任一依赖当前处于 `dead` 时额外抛出 `ValueError`。它只复活这
  一个任务：与它一同死亡的任务仍是 `dead`，要等它们自己的依赖不再 `dead` 之后各自再被 requeue。

> **与面试官确认：依赖死亡后怎么办。** 本页让死亡任务的所有依赖者一起变为 `dead`，如上所述。另一种做法是让它们
> 保持 `ready` 但被阻塞，因为 `dead` 的依赖不是 `completed`，要等 `requeue_dead` 把它复活并且它完成之后才解除：
> 不做级联，`dead_letters()` 只列出用尽尝试次数的任务，`submit` 和 `requeue_dead` 也不会因为依赖已 `dead` 而抛出异常。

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
q.fail('b', rB.token)             # 目前 1 < 2 次 -> ready
rB2 = q.reserve('w2')             # 又是 'b'，序号 2 < 5
q.complete('c', rC.token)         # d 仍在等 b
rE = q.reserve('w1')              # 'e'
q.reserve('w3')                   # None：d 和 f 被阻塞
q.fail('b', rB2.token)            # 目前 2 >= 2 次 -> dead；d 和 f 随之 dead
q.dead_letters()                  # -> ['b', 'd', 'f']
q.requeue_dead('d')               # 抛出 ValueError：b 是 dead
```

### Part 5 —— 抢占与冷却期

工人可能被要求在做完之前把任务交回来，例如更紧急的工作需要占用它的机器。这称为*抢占*（preemption）。抢占不是
任务的失败，而且任务不应立刻又被派出去：它要先经过一段*冷却期*（cooldown）。第五种状态 `cooling` 存放冷却期中的
被抢占任务；`cooling` 的任务不能被 `reserve`。

`preempt(task_id, token, cooldown)` 对 `token` 的校验规则与 `complete` 和 `fail` 完全相同；`cooldown` 是不超过
$10^9$ 的正整数。校验通过后，这次预约结束，任务变为 `cooling`，其*释放时刻*（release time）为 `t + cooldown`，其中
`t` 是调用时的 `clock.now()`。和 `fail` 之后一样，这个 token 再也不会生效。

- 抢占不算一次尝试。它结束的那次预约不计数：任务的尝试次数回到那次预约之前的值。因此一个任务被抢占多少次，
  都不会更接近 `dead`。
- 每次调用最先做的回收，现在在处理完过期租约之后多一步：释放时刻不超过 `clock.now()` 的每个 `cooling` 任务回到
  `ready`。和租约不同，冷却期在释放时刻那一刻本身就结束了。
- 这样回来的任务提交序号不变，所以在 `ready` 的任务中它按这个序号排序，而不是按回来的时间：它排在所有比它晚提交
  的 `ready` 任务之前。
- `cooling` 的任务不持有任何预约，所以被结束的那次预约的租约不会再对它产生影响。对 `cooling` 的任务调用
  `complete`、`fail`、`preempt` 都抛出 `InvalidReservationError`，调用 `requeue_dead` 则与对任何非 `dead` 的任务一样
  抛出 `ValueError`；依赖它的任务在它 `completed` 之前一直被阻塞。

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
t=2  q.complete('a', rA.token)             # 抛出 InvalidReservationError：那次预约已经结束
t=2  rB = q.reserve('w2')                  # 'b'：冷却中的 'a' 被跳过
t=7  clock.advance(5)
t=7  rA2 = q.reserve('w3')                 # 又是 'a'，token 是新的：冷却期在 t=7 结束，而 1 < 3 让它排在 'c' 之前
t=7  q.fail('a', rA2.token)                # 尝试次数 1 < 2 -> ready，不是 dead
     q.dead_letters()                      # -> []
```

## 参考解答

<details>
<summary>展开参考解答</summary>

动手之前要跟面试官确认三点，在下面的代码里改起来都不大。一是失败或超时后回到 `ready` 的任务排在哪里：回到原来
的位置（题目这样规定），还是排到目前所有排队任务之后（那样 `_release` 要用一个新的计数器而不是 `task.seq` 入堆，
只有 Part 5 冷却结束后的回归仍沿用原位置）。二是死亡任务的依赖者是否随它一起死亡（题目这样规定），还是保持阻塞
（那样 `_release` 里的 DFS，以及 `submit` 和 `requeue_dead` 里对已死亡依赖的检查都不需要了）。三是重试上限数的是预约
次数还是重试次数——`max_attempts = 3` 允许预约三次，“重试 3 次”则允许四次，差一错误多半出在这里。

### Part 1

一个按 `task_id` 索引的字典保存每个任务的权威状态，其中包括提交序号 `seq`；一个由 `(seq, task_id)` 组成的
小根堆保存处于 `ready` 的任务：`reserve` 弹出最小的，`submit` 和每次回到 `ready` 都 push。放回的任务用它自己
原来的 `seq` 入堆，所以它会排在所有比它晚提交的任务之前；用 `deque` 追加到队尾的先进先出做法在这里是错的。
`complete` 和 `fail` 共用一次检查
`_lookup_reserved`：未知的 `task_id` 抛出 `UnknownTaskError`；其余情况——错误的 token、已经结束的预约
留下的旧 token、任务根本不处于 `reserved`（包括已 `completed` 的）——都抛出 `InvalidReservationError`，
因为调用方的 token 都不属于任务当前的那次预约。

```python
import heapq
from typing import Any, NamedTuple

READY, RESERVED, COMPLETED, DEAD = "ready", "reserved", "completed", "dead"


class UnknownTaskError(Exception):
    """task_id was never passed to submit."""


class InvalidReservationError(Exception):
    """token is not the task's current reservation."""


class Reservation(NamedTuple):
    task_id: str
    token: int
    payload: Any


class _Task:
    __slots__ = ("payload", "status", "attempts", "token", "deadline", "seq")

    def __init__(self, payload: Any, seq: int):
        self.payload = payload
        self.seq = seq  # submission number, fixed for the task's whole life
        self.status = READY
        self.attempts = 0
        self.token = None
        self.deadline = None


class WorkQueue:
    def __init__(self) -> None:
        self._tasks: dict[str, _Task] = {}  # the authoritative state of every task
        self._ready = []  # min-heap of (seq, task_id)
        self._next_token = 0

    def submit(self, task_id: str, payload: Any) -> None:
        # warning: submit reclaims too, so expired tasks re-enter ready before this one is added
        self._reclaim_expired()
        if task_id in self._tasks:
            raise ValueError(f"duplicate task_id {task_id!r}")
        seq = len(self._tasks)  # warning: a rejected submit adds nothing, so the numbers stay consecutive
        self._tasks[task_id] = _Task(payload, seq)
        heapq.heappush(self._ready, (seq, task_id))

    def reserve(self, worker_id: str) -> "Reservation | None":
        self._reclaim_expired()
        if not self._ready:
            return None
        _, task_id = heapq.heappop(self._ready)  # the smallest submission number
        task = self._tasks[task_id]
        task.attempts += 1  # warning: counted here, at reserve time, not in fail()
        self._next_token += 1
        task.status, task.token = RESERVED, self._next_token
        return Reservation(task_id, task.token, task.payload)

    def _lookup_reserved(self, task_id: str, token: object) -> _Task:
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

    def _release(self, task_id: str, task: _Task) -> None:  # warning: Part 3 replaces this with a ready-or-dead version
        task.status, task.token, task.deadline = READY, None, None
        # warning: the original seq, not a fresh one; appending to a FIFO would put it behind newer tasks
        heapq.heappush(self._ready, (task.seq, task_id))

    def _reclaim_expired(self) -> None:  # warning: a no-op until Part 2 gives it a real body
        pass
```

每次 `submit`、`reserve` 和回到 `ready` 都是一次堆操作，对 $n$ 个任务为 $O(\log n)$；`complete` 是 $O(1)$。在这个类上运行 Part 1 的例子：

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

### Part 2

一个按 `(deadline, task_id, token)` 排序的小根堆，弹出租约的顺序正好是一轮回收要求的顺序。堆里的条目
从不直接删除（惰性删除）：`_reclaim_expired` 弹出一个条目时，如果它的 `token` 等于任务*当前*的 token，
说明任务还停在这次预约上，确实过期了；否则任务在此之后已经被完成、失败或重新预约，作废的条目直接
丢掉。设 $n$ 为迄今的方法调用次数，堆里的条目从不超过 $n$ 个。每次预约只 push 一次、最多 pop 一次，
所以 $n$ 次调用在堆上的总开销是 $O(n \log n)$，均摊每次 $O(\log n)$。

```python
def __init__(self, clock: ManualClock, lease_duration: int) -> None:
    self._clock = clock
    self._lease_duration = lease_duration
    self._tasks: dict[str, _Task] = {}
    self._ready = []  # min-heap of (seq, task_id)
    self._next_token = 0
    self._leases = []  # min-heap of (deadline, task_id, token)


WorkQueue.__init__ = __init__


def reserve(self, worker_id: str) -> "Reservation | None":
    self._reclaim_expired()
    if not self._ready:
        return None
    _, task_id = heapq.heappop(self._ready)
    task = self._tasks[task_id]
    task.attempts += 1
    self._next_token += 1
    task.status, task.token = RESERVED, self._next_token
    # the only change from Part 1: the reservation gets a lease
    task.deadline = self._clock.now() + self._lease_duration
    heapq.heappush(self._leases, (task.deadline, task_id, task.token))
    return Reservation(task_id, task.token, task.payload)


WorkQueue.reserve = reserve


def _reclaim_expired(self) -> None:
    # we never remove a lease from the heap directly (lazy deletion):
    # a popped entry whose token is still the task's current token has really expired, any other is stale
    now = self._clock.now()
    while self._leases and self._leases[0][0] < now:  # warning: '<', not '<=', a lease is valid through its deadline
        _, task_id, token = heapq.heappop(self._leases)
        task = self._tasks[task_id]
        if task.status == RESERVED and task.token == token:  # warning: otherwise this entry is stale, we discard it
            self._release(task_id, task)


WorkQueue._reclaim_expired = _reclaim_expired
```

在这个类上运行 Part 2 的例子：

```python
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

### Part 3

`fail` 和 `_reclaim_expired` 都经由 `_release` 让任务离开 `reserved`，所以只替换这一个方法，超时就和显式
失败处理得完全一样。

```python
def __init__(self, clock: ManualClock, lease_duration: int, max_attempts: int) -> None:
    self._clock = clock
    self._lease_duration = lease_duration
    self._max_attempts = max_attempts
    self._tasks: dict[str, _Task] = {}
    self._ready = []  # min-heap of (seq, task_id)
    self._dead = []  # task_ids, in the order they entered dead
    self._next_token = 0
    self._leases = []  # min-heap of (deadline, task_id, token)


WorkQueue.__init__ = __init__


def _release(self, task_id: str, task: _Task) -> None:
    # fail and _reclaim_expired both end here, so a timeout is treated exactly like a failure
    task.token, task.deadline = None, None
    if task.attempts >= self._max_attempts:  # warning: attempts already counts the reservation that just ended
        task.status = DEAD
        self._dead.append(task_id)
    else:
        task.status = READY
        heapq.heappush(self._ready, (task.seq, task_id))


WorkQueue._release = _release


def dead_letters(self) -> list[str]:
    self._reclaim_expired()
    return list(self._dead)  # we return a copy


WorkQueue.dead_letters = dead_letters


def requeue_dead(self, task_id: str) -> None:
    self._reclaim_expired()
    task = self._tasks.get(task_id)
    if task is None:
        raise UnknownTaskError(task_id)
    if task.status != DEAD:
        raise ValueError(f"{task_id!r} is not in the dead-letter queue")
    self._dead.remove(task_id)
    task.status, task.attempts = READY, 0
    heapq.heappush(self._ready, (task.seq, task_id))  # warning: under its original seq, not at the back of the line


WorkQueue.requeue_dead = requeue_dead
```

`max_attempts = 1` 不需要任何特殊处理：第一次预约就把 `attempts` 记到 `1`，所以只要 `fail` 一次
（或过期一次），任务就直接进入 `dead`。

### Part 4

每个任务保存它去重后的依赖 id，以及 `pending`：其中尚未 `completed` 的个数。任务字典之外再有一个反向边映射，把
每个任务映射到由它的依赖者构成的字典。于是：

- 就绪堆现在只放处于 `ready` 且 `pending == 0` 的任务，所以 `reserve` 不用改：堆顶就是最早提交的、已解除阻塞的
  任务。入堆的时机有：提交或 requeue 时 `pending == 0`；一次预约结束后回到 `ready`（那时它已解除阻塞）；
  以及 `complete` 把某个任务的 `pending` 减到 0。
- `complete` 对完成的任务沿反向边走一遍，然后把这些边丢掉。
- 一个任务变为 `dead` 时，沿反向边做一次 DFS，把每个尚未 `dead` 的依赖者恰好杀一次，再按 `seq` 排序后接在该任务
  之后。垂死任务的依赖者 `pending` 都不为 0，所以它们都不在堆里，也就不用从堆里删除任何东西。
- `requeue_dead` 只为这一个任务重建 `pending` 和边；两者都是幂等的。

设 $n$ 为调用次数。每条边都由一次 `submit` 或 `requeue_dead` 调用加入（每次至多 10 条），且最多被删除一次。每次
死亡，不论直接死亡还是级联死亡，都结束了由这样一次调用开启的一段存活期。因此总开销是 $O(n \log n)$，单次
`reserve` 仍是 $O(\log n)$。

```python
class _Task:
    __slots__ = ("payload", "status", "attempts", "token", "deadline", "seq", "deps", "pending")

    def __init__(self, payload: Any, seq: int, deps: tuple[str, ...]):
        self.payload = payload
        self.seq = seq
        self.status = READY
        self.attempts = 0
        self.token = None
        self.deadline = None
        self.deps = deps  # distinct dependency ids
        self.pending = 0  # how many of them are not yet completed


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


WorkQueue.__init__ = __init__


def _link(self, task_id: str, task: _Task) -> None:
    task.pending = 0
    for dep_id in task.deps:
        if self._tasks[dep_id].status != COMPLETED:
            task.pending += 1
            self._dependents.setdefault(dep_id, {})[task_id] = None  # warning: a dict, so linking twice is harmless
    if task.pending == 0:
        heapq.heappush(self._ready, (task.seq, task_id))


WorkQueue._link = _link


def submit(self, task_id: str, payload: Any, depends_on: "Sequence[str]" = ()) -> None:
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


WorkQueue.submit = submit


def complete(self, task_id: str, token: object) -> None:
    task = self._lookup_reserved(task_id, token)
    task.status, task.token, task.deadline = COMPLETED, None, None
    for child_id in self._dependents.pop(task_id, ()):  # each edge is used once: its source is now final
        child = self._tasks[child_id]
        if child.status == READY:  # warning: a dead child is skipped, requeue_dead recounts from scratch
            child.pending -= 1
            if child.pending == 0:
                heapq.heappush(self._ready, (child.seq, child_id))


WorkQueue.complete = complete


def _release(self, task_id: str, task: _Task) -> None:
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


WorkQueue._release = _release


def requeue_dead(self, task_id: str) -> None:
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


WorkQueue.requeue_dead = requeue_dead
```

在这个类上运行 Part 4 的例子：

```python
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

### Part 5

被抢占的任务不在前面追踪的任何集合里：它不是 `ready`，也不持有租约。第三个小根堆 `_cooling`，元素是
`(release_time, task_id)`，用来存放它。这里的条目不会失效，因为没有别的途径能移动一个 `cooling` 任务：它没有可以用来
complete 或 fail 的 token，`requeue_dead` 会拒绝它，级联也碰不到它——依赖于死亡任务的任务有尚未完成的依赖，从来没有被
预约过。

`preempt` 就是去向不同的 `_release`：把那次尝试退回去，并把任务放进 `_cooling`，而不是就绪堆。被结束的预约留在租约堆里
的条目不用删除，因为 `_reclaim_expired` 本来就会丢弃那些任务已不再以该 token 处于 `reserved` 的条目。

回收多了第二步。到期的条目以 `(seq, task_id)` 为键进入就绪堆，这和其他所有回到 `ready` 的途径用的键相同，而这个键正是
“按最初入队顺序排序”所要求的；如果用先进先出的 `deque`，就得去找插入位置。一次抢占一次入堆、一次出堆，
$O(\log n)$。

```python
COOLING = "cooling"


def __init__(self, clock: ManualClock, lease_duration: int, max_attempts: int) -> None:
    self._clock = clock
    self._lease_duration = lease_duration
    self._max_attempts = max_attempts
    self._tasks: dict[str, _Task] = {}
    self._ready = []  # min-heap of (seq, task_id), of the ready tasks with pending == 0, and only those
    self._dead = []
    self._next_token = 0
    self._leases = []
    self._dependents: dict[str, dict[str, None]] = {}
    self._cooling = []  # min-heap of (release_time, task_id)


WorkQueue.__init__ = __init__


def preempt(self, task_id: str, token: object, cooldown: int) -> None:
    task = self._lookup_reserved(task_id, token)  # the same check as complete and fail
    task.attempts -= 1  # warning: a preemption is not an attempt, or it would eat into the retry budget
    task.status, task.token, task.deadline = COOLING, None, None  # the lease heap entry goes stale by itself
    heapq.heappush(self._cooling, (self._clock.now() + cooldown, task_id))


WorkQueue.preempt = preempt


_expire_leases = WorkQueue._reclaim_expired  # the pass of Part 2, first step


def _reclaim_expired(self) -> None:
    _expire_leases(self)
    # then the second step: every cooldown that has ended returns to the ready heap
    now = self._clock.now()
    while self._cooling and self._cooling[0][0] <= now:  # warning: '<=', a cooldown is over at its release time itself
        _, task_id = heapq.heappop(self._cooling)
        task = self._tasks[task_id]
        task.status = READY
        # warning: the original seq, so it sorts by enqueue order and not by when it came back
        heapq.heappush(self._ready, (task.seq, task_id))


WorkQueue._reclaim_expired = _reclaim_expired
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

### 追问

- 这个队列只保证*至少一次*（at-least-once）投递：租约过期不代表第一个工人真的停了，两个工人可能同时处理
  同一个任务。要让效果恰好一次（exactly-once），副作用本身要幂等，或者在副作用生效的那一刻再核对一次任务
  当前的 token，而不只是在 `complete` 时核对。
- `lease_duration` 太短，会在只是处理得慢的任务上白白耗掉重试预算；太长，崩溃的工人手里的任务又要卡
  更久。加一个 `heartbeat(task_id, token)`，让还活着的工人把截止时刻往后推，租约就能设得短些。
- 队列只在内存里，一次崩溃就丢失全部状态。要持久化，就在每次状态转移作用到内存之前先写日志，重启后重放。
- 失败之后也可以退避（back-off）：失败或过期的任务要到 `failure_time + backoff` 才能再次被预约（退避时间通常随
  尝试次数增长），提交序号仍保持不变。Part 5 的冷却堆可以原样使用：`_release` 把任务放进它，而不是放进就绪堆。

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
