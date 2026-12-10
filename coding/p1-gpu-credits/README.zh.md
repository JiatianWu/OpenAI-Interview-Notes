# GPU 额度账本

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE | data-structure, simulation, heap | 3 个部分 |
<!-- meta:end -->

## 题目

*GPU 额度账本*（GPU credit ledger）以*额度包*（grant）为单位发放额度，并随着时间消耗这些额度。

`add_credit(credit_id, amount, timestamp, expiration)` 发放一笔新的额度包，额度为 `amount`，用 `credit_id` 标识；`credit_id` 在所有发放过的额度包中唯一。`expiration` 是时长，不是绝对时刻：这笔额度包在闭区间 `[timestamp, timestamp + expiration]` 内有效，两个端点都包含在内。

`subtract(amount, timestamp)` 在 `timestamp` 时刻消耗 `amount` 个额度。它从 `timestamp` 时刻有效的额度包里扣：按过期时刻 `timestamp + expiration` 从早到晚依次扣，最快过期的那笔扣完，再扣下一笔。所以一次调用可能扣到不止一笔额度包。这样扣掉的额度不会再恢复。

如果 `amount` 超过 `timestamp` 时刻所有有效额度包的剩余额度之和，`subtract` 仍然不会报错，也不会拒绝执行：它把所有有效额度包都扣空，差额（`amount` 减去这个总和）计入未偿还的*欠额*（debt）。欠额不属于任何一笔额度包，而是由 `timestamp` 更晚的额度包偿还：额度包生效时，它的 `amount` 先用来偿还尚未还清的欠额；还完之后如果还有剩余，剩下的部分才成为这笔额度包的额度，供之后的 `subtract` 扣减。还给欠额的部分和 `subtract` 扣掉的额度一样，花掉就不会再恢复：这笔额度包过期时，它还掉的欠额不会重新出现。因此，账本可能长时间处于欠额状态，直到后来生效的额度包足以还清欠额。

`get_balance(timestamp)` 给出账本在 `timestamp` 时刻的状态。取到目前为止的所有 `add_credit` 和 `subtract` 调用，只保留 `timestamp` 不超过查询时刻的那些，按下面的顺序重放一遍，得到的就是这个状态：

- 按各自的 `timestamp` 从小到大重放，而不是按调用实际发生的顺序；
- `timestamp` 相同的调用，先重放所有 `add_credit`，再重放所有 `subtract`；
- 同一类调用之间，按调用的先后顺序重放。

所以，额度包在它自己的 `timestamp` 上就已经生效，同一时刻的 `subtract` 可以扣它的额度；有欠额时，同一时刻的额度包里先调用的那笔先偿还。

设 $v$ 为这一时刻所有有效额度包的剩余额度之和，减去这一时刻尚未还清的欠额。如果 $v$ 为负，`get_balance` 返回 `None`；否则返回 $v$ 本身。特别地，没有任何有效额度包、也没有欠额时（第一笔额度包生效之前，或者最后一笔额度包过期之后），$`v = 0`$，返回值是整数 `0`，而不是 `None`。

数量、时间戳和时长都是非负整数。在整个调用序列中，`add_credit`/`subtract` 的调用次数 $`U`$ 和 `get_balance` 的调用次数 $Q$ 都不超过 $2 \times 10^4$。每个 `timestamp` 和 `expiration` 都不超过 $10^9$，`amount` 在 $1$ 到 $10^9$ 之间，累计总额可能超出 32 位整数的范围。

### Part 1 —— 按时间顺序到达

这一部分里，`add_credit`、`subtract` 和 `get_balance` 总是按 `timestamp` 非降序调用；`timestamp` 相同的调用中，所有 `add_credit` 都排在所有 `subtract` 之前。也就是说，调用顺序和重放顺序完全一致。

```py
class GPUCreditLedger:
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None: ...
    def subtract(self, amount: int, timestamp: int) -> None: ...
    def get_balance(self, timestamp: int) -> int | None: ...
```

例子：

```text
add_credit('r1', 6, 10, 20)   # 在 [10, 30] 内有效
get_balance(10)  -> 6         # r1 的有效区间正好从 10 开始
add_credit('r2', 5, 14, 6)    # 在 [14, 20] 内有效
subtract(3, 16)               # r2 过期更早，先扣它：r2 5 -> 2
add_credit('r3', 4, 18, 8)    # 在 [18, 26] 内有效
subtract(9, 19)               # 按过期时间从早到晚：r2 扣 2，r3 扣 4，r1 扣 3（原有 6）
get_balance(19)  -> 3         # 只剩 r1，还有 3
get_balance(20)  -> 3         # 20 是 r2 的区间 [14, 20] 的最后一刻，但 r2 早已扣空
add_credit('r4', 2, 24, 4)    # 在 [24, 28] 内有效
get_balance(28)  -> 5         # r1（3）和 r4（2）都还有效
get_balance(29)  -> 3         # r4 的区间 [24, 28] 刚刚结束，只剩 r1
get_balance(31)  -> 0         # r1 的区间 [10, 30] 也结束了：没有任何有效的额度包，答案是 0
```

### Part 2 —— 乱序到达

现实中的调用方无法保证这种顺序。现在 `add_credit` 和 `subtract` 可以按任意顺序调用，与各自的 `timestamp` 无关。比如，`timestamp = 35` 的 `add_credit` 本该为 `timestamp = 42` 的 `subtract` 提供额度，但 `subtract` 可能比它先调用。`get_balance(timestamp)` 的行为仍然必须和上面的定义完全一致，就像把到目前为止的所有调用按 `timestamp` 从小到大重放了一遍。

```py
class GPUCreditLedgerAnyOrder:
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None: ...
    def subtract(self, amount: int, timestamp: int) -> None: ...
    def get_balance(self, timestamp: int) -> int | None: ...
```

例子（按调用的先后顺序列出，这不是各次调用 `timestamp` 的顺序）：

```text
subtract(5, 42)                 # 此时还没有调用过任何 add_credit
get_balance(8)  -> 0            # 还没有 timestamp <= 8 的调用
add_credit('s1', 7, 35, 25)     # 在 [35, 60] 内有效
get_balance(35) -> 7            # 那次 subtract 的 timestamp 是 42，对这次查询来说还没有发生
get_balance(42) -> 2            # 按 timestamp 的顺序重放：7 - 5 = 2
subtract(10, 48)                # 48 时刻只有 2 个有效额度，其余 8 记为欠额
get_balance(48) -> None         # v = 0 - 8 = -8
add_credit('s2', 5, 52, 10)     # 在 [52, 62] 内有效；5 全部用来还欠额，8 -> 3，s2 自己一点不剩
get_balance(52) -> None         # v = 0 - 3 = -3
add_credit('s3', 3, 57, 10)     # 在 [57, 67] 内有效；正好还清剩下的欠额
get_balance(57) -> 0            # v = 0 - 0，返回整数 0，而不是 None
get_balance(70) -> 0            # s2 和 s3 都已过期；它们还掉的欠额不会重新出现
add_credit('s4', 6, 75, 20)     # 在 [75, 95] 内有效
subtract(5, 80)                 # 比下面那个 timestamp 相同的 add_credit 先调用
add_credit('s5', 4, 80, 5)      # 在 [80, 85] 内有效；80 时刻重放时，额度包排在 subtract 之前
get_balance(80) -> 5            # 有效额度 10，花掉 5：先扣 s5（4），再从 s4 扣 1
get_balance(86) -> 5            # s5 已过期；s4 还剩 5（如果 subtract 先重放，s4 只会剩 1）
```

### Part 3 —— 快速回答大量查询

实现 `GPUCreditLedgerFast`，行为与 `GPUCreditLedgerAnyOrder` 相同，但要在以 `get_balance` 为主的长调用序列上跑得快。假设 $Q$ 次 `get_balance` 调用的时间戳非降序，并且在每次查询之前，`timestamp` 不超过这次查询的 `add_credit`/`subtract` 都已经调用过。这时，花在这 $Q$ 次调用里的总时间必须是 $O(U \log U + Q)$。相比之下，每次查询都从头重放所有调用要花 $O(Q \cdot U \log U)$。其他到达方式是指：查询不满足上述顺序，或者某个 `add_credit`/`subtract` 的时间戳不晚于某个已经查询过的时间戳。这些情况可以退回到较慢的做法，但 `get_balance` 仍然必须返回上面定义的值。

```py
class GPUCreditLedgerFast:
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None: ...
    def subtract(self, amount: int, timestamp: int) -> None: ...
    def get_balance(self, timestamp: int) -> int | None: ...
```

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认三条规则，因为合理的账本在这几点上做法各不相同。还要问清楚调用是否保证按时间戳顺序到达：如果保证，Part 1 就已经是最终答案。

- 没有任何有效额度包时，`get_balance` 返回什么：这里返回 `0`，`None` 只留给 $v$ 为负的情况。
- 透支怎么处理。这里差额记为欠额，由之后的额度包偿还，还掉的额度不会再恢复。另外两种规则也很常见：
  - 整笔拒绝。`amount` 超过有效额度时，这次调用什么都不改变，账本不会产生欠额，`get_balance` 也永远不会返回 `None`。在 `_LedgerState.apply` 里，这只是丢弃过期额度包之后的一个判断（`if amount > self.total: return`）。这样一来，一次 `subtract` 被接受还是被拒绝，取决于在它之前重放了哪些额度包；所以迟到的 `add_credit` 可能把先前的拒绝变成接受，并改变之后的所有状态。Part 2 的重放本来就会把这些全部重新算一遍。
  - 永久失败状态。第一次超出有效额度的 `subtract` 让账本从它的时间戳起失效：不早于这个时间戳的 `get_balance` 一律返回 `None`，之后再来什么额度包都不会改变；早于它的查询不受影响。`_LedgerState` 用 `failed` 标志代替 `debt`，标志置位后 `balance` 返回 `None`。
- 同一时间戳上的多个事件谁先谁后。这里额度包排在 `subtract` 之前，同类调用保持调用顺序。先处理 `subtract` 也能自洽，但这样同一时间戳的额度包就无法为这次 `subtract` 提供额度，扣的会是另一笔额度包。

### Part 1

用一个以 `timestamp + expiration` 为键的小根堆保存当前有效的额度包，这样最快过期的那笔总在堆顶。另外记两个数：堆里剩余额度之和 `total`，以及累计的 `debt`。`add_credit` 先用新额度包的额度偿还 `debt`，剩下的部分再入堆。`subtract` 在它自己的时间戳上先丢掉堆里已经过期的额度包，再反复从堆顶扣，直到扣够所需数量或者堆变空，扣不到的部分计入 `debt`。`get_balance` 用同样的方式丢掉过期的额度包，然后返回 `total - debt`，这个值为负时返回 `None`。欠额只在堆扣空之后才会产生，新额度包也要等欠额还清才会入堆，所以返回 `None` 正好等价于 `debt > 0`。

Part 2 和 Part 3 都要用同一套逻辑重放事件，所以把这套逻辑放进一个小的状态类，每个事件以元组的形式传给它；Part 1 的账本只是在它外面包了薄薄一层：

```python
import heapq


class _LedgerState:
    """The ledger right after replaying some events in increasing order of timestamp."""

    def __init__(self):
        self.active = []  # heap of [expire_at, remaining]; the earliest-expiring grant is on top
        self.total = 0  # sum of remaining over self.active
        self.debt = 0

    def _drop_expired(self, ts: int) -> None:
        while self.active and self.active[0][0] < ts:  # warning: '<', not '<=', expiration is inclusive
            self.total -= heapq.heappop(self.active)[1]

    def apply(self, ts: int, event: tuple) -> None:
        """Applies one event as of its own timestamp ts."""
        if event[0] == "add":
            _, _, amount, expire_at = event
            paid = min(self.debt, amount)  # warning: a new grant repays outstanding debt before it can be spent
            self.debt -= paid
            if amount > paid:
                heapq.heappush(self.active, [expire_at, amount - paid])
                self.total += amount - paid
            return

        _, amount = event
        # first we discard the grants that have already expired
        self._drop_expired(ts)
        # then we drain the soonest-expiring grant until the amount is covered
        while amount > 0 and self.active:
            grant = self.active[0]
            take = min(amount, grant[1])
            grant[1] -= take
            self.total -= take
            amount -= take
            if grant[1] == 0:
                heapq.heappop(self.active)
        self.debt += amount  # warning: whatever no valid grant could cover becomes debt

    def balance(self, ts: int) -> int | None:
        self._drop_expired(ts)
        # debt only arises once the heap is empty, so a negative net balance means exactly debt > 0
        net_balance = self.total - self.debt  # warning: O(1), summing the heap would cost O(k) on every query
        return None if net_balance < 0 else net_balance


class GPUCreditLedger:  # Part 1 is a thin wrapper around the state
    def __init__(self):
        self._state = _LedgerState()

    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None:
        self._state.apply(timestamp, ("add", credit_id, amount, timestamp + expiration))

    def subtract(self, amount: int, timestamp: int) -> None:
        self._state.apply(timestamp, ("sub", amount))

    def get_balance(self, timestamp: int) -> int | None:
        return self._state.balance(timestamp)
```

一次 `subtract` 可能从堆里弹出好几笔额度包，但每笔额度包在整个生命周期里只入堆一次、最多出堆一次，所以 $n$ 次调用的总代价是 $O(n \log n)$。

### Part 2

调用一旦可以乱序到达，堆就不能再实时更新了：如果 `timestamp = 42` 的 `subtract` 已经处理完，才调用 `timestamp = 35` 的 `add_credit`，这个 `add_credit` 就得插进一个已经越过这个时刻的堆里。所以 `GPUCreditLedgerAnyOrder` 改用一份普通的只追加日志，按调用顺序记下每次调用，每次查询都从头重建状态：把日志按 `timestamp`（而不是调用顺序）排序，只保留不晚于查询时刻的事件，依次交给一个新的 `_LedgerState`。`timestamp` 相同的调用要按题面规定的顺序重放，所以每条日志是一个元组 `(timestamp, is_subtract, seq, event)`，`seq` 是调用的编号。这样，元组的比较顺序正好就是重放顺序；又因为 `seq` 唯一，排序时永远不会比较到两个事件本身。

```python
def _log_entry(seq: int, timestamp: int, event: tuple) -> tuple:
    """A log entry that sorts in replay order: by timestamp, then grants before subtracts, then call order."""
    return (timestamp, event[0] == "sub", seq, event)  # seq is unique, so sorting never has to compare events


class GPUCreditLedgerAnyOrder:
    def __init__(self):
        self._events = []  # append-only, call order, warning: NOT necessarily sorted by timestamp

    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None:
        event = ("add", credit_id, amount, timestamp + expiration)
        self._events.append(_log_entry(len(self._events), timestamp, event))

    def subtract(self, amount: int, timestamp: int) -> None:
        self._events.append(_log_entry(len(self._events), timestamp, ("sub", amount)))

    def get_balance(self, timestamp: int) -> int | None:
        # we rebuild the state from scratch: replay every event at or before the query
        state = _LedgerState()
        for ts, _, _, event in sorted(e for e in self._events if e[0] <= timestamp):  # warning: by timestamp, not call order
            state.apply(ts, event)
        return state.balance(timestamp)
```

这对任意到达顺序都正确，但每次 `get_balance` 都要把相关的整段日志重新排序、重放一遍：设不晚于查询时刻的调用有 $n$ 次，每次查询都要 $O(n \log n)$。

### Part 3

查询很多时，Part 2 慢在两个地方：每次调用都要重新排序日志；即使这次查询的时间戳和上一次几乎相同，也要从头重放所有事件。`GPUCreditLedgerFast` 把这两处都解决了，但只在题目针对的那种到达方式下才快：

- 用 `bisect.insort` 增量维护日志的重放顺序，条目沿用 Part 2 的格式，不再每次查询都从头排序。
- 维护一个*游标*（cursor），它是一个 `_LedgerState`：时间戳不晚于“迄今查询过的最大时间戳”的已存事件，都已经应用到它上面。时间戳不早于游标的查询，只需再应用两者之间的事件。
- 早于游标的查询是在问过去。游标的状态已经包含了更晚的事件，没法倒回去，所以这种查询退回到和 Part 2 一样的一次完整重放，并且不动游标。
- 时间戳不晚于游标的 `add_credit`/`subtract` 会让游标失效：游标的状态是在没有这个事件时算出来的。所以丢弃游标，等下一次查询时再重建。
- 答案按时间戳缓存，再次查询同一个时间戳只需一次字典查找。缓存里的时间戳都不晚于游标，所以晚于游标的事件改变不了任何已缓存的答案；迟到的事件则会把缓存和游标一起清掉。

```python
import bisect


class GPUCreditLedgerFast:
    def __init__(self):
        self._log = []  # entries of _log_entry, kept in replay order
        self._cursor_ts = float("-inf")  # highest timestamp queried since the last late event
        self._cursor_idx = 0  # index into self._log of the next event to apply
        self._state = _LedgerState()  # every event at or before self._cursor_ts, applied
        self._cache = {}  # every key is <= self._cursor_ts

    def _insert_event(self, timestamp: int, event: tuple) -> None:
        bisect.insort(self._log, _log_entry(len(self._log), timestamp, event))
        if timestamp <= self._cursor_ts:  # warning: a late event, we drop the cursor and every cached answer
            self._cursor_ts, self._cursor_idx = float("-inf"), 0
            self._state = _LedgerState()
            self._cache.clear()

    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None:
        self._insert_event(timestamp, ("add", credit_id, amount, timestamp + expiration))

    def subtract(self, amount: int, timestamp: int) -> None:
        self._insert_event(timestamp, ("sub", amount))

    def get_balance(self, timestamp: int) -> int | None:
        if timestamp in self._cache:
            return self._cache[timestamp]
        if timestamp >= self._cursor_ts:
            # we advance the cursor: only the events between the two timestamps are applied
            while self._cursor_idx < len(self._log) and self._log[self._cursor_idx][0] <= timestamp:
                ts, _, _, event = self._log[self._cursor_idx]
                self._state.apply(ts, event)
                self._cursor_idx += 1
            self._cursor_ts = timestamp
            state = self._state
        else:  # warning: a query behind the cursor, one full replay, O(n log n)
            state = _LedgerState()
            for ts, _, _, event in self._log:
                if ts > timestamp:
                    break
                state.apply(ts, event)
        self._cache[timestamp] = state.balance(timestamp)
        return self._cache[timestamp]
```

只要游标一直向前推进（查询非降序，也没有迟到的事件），在账本的整个生命周期里，每个已存事件只应用一次，每笔额度包最多入堆、出堆各一次，合计 $O(U \log U)$。除此之外，每次查询只是一次字典查找加一次减法，总共 $O(U \log U + Q)$。`bisect.insort` 每次调用仍要花 $O(n)$ 移动列表元素；如果 `add_credit`/`subtract` 调用也很频繁，就把列表换成以时间戳为键的平衡树，例如[内存分配器](../re/p1-re-memory-allocator/README.zh.md)里的树堆（treap）。先乱序调用 2000 次 `add_credit`/`subtract`，再做 20000 次非降序查询：这个实现回答查询的速度比 Part 2 快了远不止两个数量级。

### 追问

- 在生产环境中落实额度限制：开始执行请求对应的昂贵工作之前，先查 `get_balance`，余额够付预估成本才放行，做完之后再按实际成本 `subtract`。让 `subtract` 永远成功、任由欠额累积，只是记账上的选择，不是消费策略。
- 迟到的事件很频繁：每隔若干个事件给状态存一份快照，这样迟到的事件只需退回到它之前最近的那份快照，而不必从头开始；日志持久化之后，这些快照也就是恢复用的检查点。
- 撤销一次 `subtract`：正确的退款要记住这次调用扣了哪些额度包、各扣了多少，才能把这些额度原样补回去；如果改为补发一笔新的额度包，额度的过期时间就变了。
- 拒绝迟到的 `add_credit`，而不是照单全收：记下 `get_balance` 已经回答过的最大时间戳，任何时间戳不晚于它的 `add_credit`/`subtract` 都直接抛出异常。

<details>
<summary>验证代码（可运行）</summary>

```python
import random
import time


def feed(ledger, op):
    if op[0] == 'add':
        ledger.add_credit(*op[1:])      # ('add', credit_id, amount, timestamp, expiration)
    else:
        ledger.subtract(*op[1:])        # ('sub', amount, timestamp)


def when(op):
    return op[3] if op[0] == 'add' else op[2]


def replay_key(op):
    return (when(op), op[0] == 'sub')   # by timestamp, grants before subtracts; sorted() is stable, so call order breaks other ties


# --- the two examples of the statement, on every class that accepts their call order ---
part1_calls = [('add', 'r1', 6, 10, 20), ('ask', 10, 6), ('add', 'r2', 5, 14, 6), ('sub', 3, 16),
               ('add', 'r3', 4, 18, 8), ('sub', 9, 19), ('ask', 19, 3), ('ask', 20, 3),
               ('add', 'r4', 2, 24, 4), ('ask', 28, 5), ('ask', 29, 3), ('ask', 31, 0)]
part2_calls = [('sub', 5, 42), ('ask', 8, 0), ('add', 's1', 7, 35, 25), ('ask', 35, 7), ('ask', 42, 2),
               ('sub', 10, 48), ('ask', 48, None), ('add', 's2', 5, 52, 10), ('ask', 52, None),
               ('add', 's3', 3, 57, 10), ('ask', 57, 0), ('ask', 70, 0),
               ('add', 's4', 6, 75, 20), ('sub', 5, 80), ('add', 's5', 4, 80, 5), ('ask', 80, 5), ('ask', 86, 5)]
for calls, classes in [(part1_calls, [GPUCreditLedger, GPUCreditLedgerAnyOrder, GPUCreditLedgerFast]),
                       (part2_calls, [GPUCreditLedgerAnyOrder, GPUCreditLedgerFast])]:
    for cls in classes:
        ledger = cls()
        assert ledger.get_balance(9) == 0
        for call in calls:
            if call[0] == 'ask':
                got = ledger.get_balance(call[1])
                assert got == call[2] and type(got) is type(call[2]), (cls.__name__, call, got)
            else:
                feed(ledger, call)


# --- an independent reading of the statement: no heap, no shared helper, one linear scan per subtract ---
def reference_balance(ops, t):
    grants, debt = {}, 0                     # credit_id -> [first valid instant, last valid instant, remaining]
    for op in sorted((op for op in ops if when(op) <= t), key=replay_key):
        if op[0] == 'add':
            _, credit_id, amount, ts, expiration = op
            repaid = min(debt, amount)
            debt -= repaid
            grants[credit_id] = [ts, ts + expiration, amount - repaid]
        else:
            _, need, ts = op
            for grant in sorted((g for g in grants.values() if g[0] <= ts <= g[1]), key=lambda g: g[1]):
                take = min(need, grant[2])
                grant[2] -= take
                need -= take
            debt += need
    v = sum(g[2] for g in grants.values() if g[0] <= t <= g[1]) - debt
    return None if v < 0 else v


# rules the examples do not reach
ops = [('add', 'a', 10, 10, 30), ('sub', 100, 20), ('add', 'b', 200, 50, 10)]   # b repays 90 and keeps 110
assert [reference_balance(ops, t) for t in (20, 41, 49, 50, 60, 61)] == [None, None, None, 110, 110, 0]
ops = [('sub', 4, 15), ('add', 'c', 6, 20, 5)]          # spent before c activates: debt, repaid at 20
assert [reference_balance(ops, t) for t in (14, 15, 19, 20, 25, 26)] == [0, None, None, 2, 2, 0]
ops = [('add', 'z', 5, 7, 0)]                           # expiration 0: valid at exactly one instant
assert [reference_balance(ops, t) for t in (6, 7, 8)] == [0, 5, 0]

# several calls with the same timestamp: grants before subtracts, and call order between two grants
tie_cases = [
    ([('add', 'old', 3, 70, 30), ('sub', 5, 80), ('add', 'new', 4, 80, 5)], [79, 80, 86], [3, 2, 2]),
    ([('sub', 6, 5), ('add', 'p', 4, 10, 50), ('add', 'q', 4, 10, 5)], [9, 10, 16], [None, 2, 0]),  # p repays first
    ([('sub', 6, 5), ('add', 'q', 4, 10, 5), ('add', 'p', 4, 10, 50)], [9, 10, 16], [None, 2, 2]),  # q repays first
    ([('sub', 2, 10), ('sub', 3, 10), ('add', 'u', 4, 10, 0)], [9, 10, 11], [0, None, None]),
]
for ops, queries, expected in tie_cases:
    assert [reference_balance(ops, t) for t in queries] == expected, ops
    for cls in (GPUCreditLedgerAnyOrder, GPUCreditLedgerFast):
        ledger = cls()
        for op in ops:
            feed(ledger, op)
        assert [ledger.get_balance(t) for t in queries] == expected, (cls.__name__, ops)

# amounts beyond a 32-bit range: five grants of 10**9 each, none expired by the time they are all queried
big_ops = [('add', f'big{i}', 10 ** 9, i, 100) for i in range(5)]
for cls in (GPUCreditLedger, GPUCreditLedgerAnyOrder, GPUCreditLedgerFast):
    ledger = cls()
    for op in big_ops:
        feed(ledger, op)
    got = ledger.get_balance(4)
    assert got == 5 * 10 ** 9 == reference_balance(big_ops, 4) and got > 2 ** 32, (cls.__name__, got)


def random_ops(rng, n, ts_max):
    ops = []
    for i in range(n):
        ts = rng.randint(0, ts_max)                                 # timestamps may repeat
        if rng.random() < 0.55:
            ops.append(('add', f'g{i}', rng.randint(1, 20), ts, rng.choice([0, 1, 4, 4, rng.randint(0, 15)])))
        else:
            ops.append(('sub', rng.choice([1, 2, 3, 5, 8, 30]), ts))
    return ops


def agree(ledgers, fed, t, context):
    expected = reference_balance(fed, t)
    for ledger in ledgers:
        got = ledger.get_balance(t)
        assert got == expected and type(got) is type(expected), (context, type(ledger).__name__, t, got, expected)
    return expected


seen = {'None': 0, 'zero': 0, 'positive': 0}
for seed in range(600):
    rng = random.Random(seed)
    ts_max = rng.choice([15, 30, 60])
    ops = random_ops(rng, rng.randint(1, 12), ts_max)

    # calls in timestamp order, queries in between: all three classes
    ledgers, fed, now = [GPUCreditLedger(), GPUCreditLedgerAnyOrder(), GPUCreditLedgerFast()], [], 0
    for op in sorted(ops, key=replay_key):
        now = rng.randint(now, when(op))
        agree(ledgers, fed, now, ('in order', seed))
        for ledger in ledgers:
            feed(ledger, op)
        fed.append(op)
        now = when(op)
        agree(ledgers, fed, now, ('in order', seed))
    for t in range(now, ts_max + 18):
        agree(ledgers, fed, t, ('in order, tail', seed))

    # calls in arbitrary order, queries interleaved: some calls land behind timestamps already answered,
    # some queries repeat -- exercises the cursor reset and the cache of GPUCreditLedgerFast
    ledgers, fed, asked = [GPUCreditLedgerAnyOrder(), GPUCreditLedgerFast()], [], []
    rng.shuffle(ops)
    for op in ops:
        for ledger in ledgers:
            feed(ledger, op)
        fed.append(op)
        for _ in range(rng.randint(0, 3)):
            asked.append(rng.choice(asked) if asked and rng.random() < 0.3 else rng.randint(0, ts_max + 17))
            agree(ledgers, fed, asked[-1], ('any order', seed))
    for t in rng.sample(range(ts_max + 18), ts_max + 18):
        expected = agree(ledgers, fed, t, ('any order, sweep', seed))
        seen['None' if expected is None else 'zero' if expected == 0 else 'positive'] += 1
assert min(seen.values()) > 1000, seen

# --- Part 3: non-decreasing queries after out-of-order calls ---
rng = random.Random(7)
slow, fast = GPUCreditLedgerAnyOrder(), GPUCreditLedgerFast()
for i, ts in enumerate(rng.sample(range(20_000), 2_000)):
    op = ('add', f'g{i}', rng.randint(1, 90), ts, rng.randint(0, 400)) if i % 2 else ('sub', rng.randint(1, 40), ts)
    feed(slow, op)
    feed(fast, op)
queries = sorted(rng.randint(0, 20_500) for _ in range(600))
start = time.perf_counter()
slow_answers = [slow.get_balance(t) for t in queries]
slow_seconds = time.perf_counter() - start
start = time.perf_counter()
fast_answers = [fast.get_balance(t) for t in queries]
fast_seconds = time.perf_counter() - start
assert fast_answers == slow_answers
assert slow_seconds > 5 * fast_seconds, (slow_seconds, fast_seconds)   # measured: 100x or more at this size

print("all checks passed")
```

</details>

</details>
