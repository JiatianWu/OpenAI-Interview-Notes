# GPU 额度账本

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE | data-structure, simulation, heap | 3 个部分 |
<!-- meta:end -->

## 题目

*GPU 额度账本*（GPU credit ledger）以*额度包*（grant）为单位发放额度，并随时间消耗这些额度。

`add_credit(credit_id, amount, timestamp, expiration)` 发放一笔新的额度包，额度为 `amount`，由全局唯一的 `credit_id` 标识。`expiration` 是有效期时长，而非绝对时刻：这笔额度包在闭区间 `[timestamp, timestamp + expiration]` 内有效，包含两个端点。

`subtract(amount, timestamp)` 在 `timestamp` 时刻消耗 `amount` 个额度。它从 `timestamp` 时刻有效的额度包中扣减：按过期时刻 `timestamp + expiration` 从早到晚依次扣除，最快过期的额度包扣空后再扣下一笔，因此单次调用可能跨越多个额度包。以这种方式扣掉的额度不会再恢复。

如果 `amount` 超过 `timestamp` 时刻所有有效额度包的剩余额度之和，`subtract` 仍然既不抛异常，也不拒绝执行：它会扣空所有有效额度包，并将差额（`amount` 减去该总和）计入未偿还的*欠额*（debt）。欠额遵循以下规则：

- 欠额不归属于任何单笔额度包，而是由 `timestamp` 更晚的新额度包偿还。
- 当新额度包生效时，其 `amount` 优先用来偿还尚未还清的欠额；抵扣后若有剩余，剩余部分才成为该额度包的可用额度，供后续 `subtract` 扣减。
- 用于抵扣欠额的部分与 `subtract` 扣掉的额度一样永久消耗：即使该额度包日后过期，它所偿还的欠额也不会重新出现。因此，账本可能长期处于欠额状态，直到后续生效的新额度包累计足以还清欠额为止。

`get_balance(timestamp)` 返回账本在 `timestamp` 时刻的状态。取到目前为止的所有 `add_credit` 和 `subtract` 调用，仅保留 `timestamp` 不超过查询时刻的调用，按以下顺序重放即可得到该状态：

- 按各自的 `timestamp` 从小到大重放，而非按调用实际发生的顺序；
- `timestamp` 相同的调用，先重放所有 `add_credit`，再重放所有 `subtract`；
- 同一类调用之间，按调用发生的先后顺序重放。

因此，额度包在自身的 `timestamp` 即已生效，同一时刻的 `subtract` 可以直接扣减它的额度；若存在欠额，同一时刻的多笔额度包按调用先后顺序依次偿还。

设 $v$ 为该时刻所有有效额度包的剩余额度之和减去当前尚未还清的欠额。若 $v$ 为负，`get_balance` 返回 `None`；否则返回 $v$ 本身。特别地，当没有任何有效额度包且没有欠额时（例如第一笔额度包生效之前，或最后一笔额度包过期之后），$`v = 0`$，返回值是整数 `0`，而不是 `None`。

额度、时间戳和有效期时长均为非负整数。在整个调用序列中，`add_credit`/`subtract` 的总调用次数 $U$ 与 `get_balance` 的总调用次数 $Q$ 均不超过 $2 \times 10^4$；每个 `timestamp` 和 `expiration` 均不超过 $10^9$，`amount` 介于 $1$ 到 $10^9$ 之间，累计总额可能超出 32 位整数范围。

<details>
<summary>English Original</summary>

A *GPU credit ledger* issues credit in *grants* and spends it over time.

`add_credit(credit_id, amount, timestamp, expiration)` issues a new grant of `amount` credits,
identified by `credit_id` (unique across every grant ever issued). `expiration` is a duration, not an
absolute time: the grant is valid on the closed interval `[timestamp, timestamp + expiration]`,
including both endpoints.

`subtract(amount, timestamp)` spends `amount` credits at time `timestamp`. It drains the grants that
are valid at `timestamp`, starting from the one with the smallest `timestamp + expiration` — the one
that expires soonest — and moving on to the next once the current one is exhausted, so a single call
may drain more than one grant. Credit a grant loses this way never comes back.

If `amount` is larger than the total remaining credit of the grants valid at `timestamp`, `subtract`
still never raises and never refuses: it drains every valid grant, and the shortfall — `amount` minus
that total — is added to an outstanding *debt*. Debt is not attached to any one grant. It is repaid by
grants with a later `timestamp`: when a grant activates, its `amount` first pays down whatever debt is still
outstanding, and only what is left over, if anything, becomes the grant's credit, which a later
`subtract` can drain. The part that went to the debt is spent for good, exactly like credit drained by
`subtract`: the debt does not come back when that grant expires. A ledger can therefore stay in debt
for a long time, until enough new grants have activated to clear it.

`get_balance(timestamp)` reports the state of the ledger at `timestamp`, as if every `add_credit` and
`subtract` made so far had been replayed in increasing order of its own `timestamp` — not the order
the calls were actually made in — keeping only those whose `timestamp` is at most the one being
queried. Calls that carry the same `timestamp` are replayed in this order: every `add_credit` first, then
every `subtract`, and within each of the two kinds in the order the calls were made. So a grant is
already active for a `subtract` at its own `timestamp`, and when debt is outstanding, among grants
with the same `timestamp`, the one whose call came first repays it first. Let $v$ be the sum of the
remaining credit of every grant valid at that instant, minus the debt outstanding at that instant.
`get_balance` returns `None` when $v$ is negative, and returns $v$
itself otherwise. In particular, when no grant is valid and no debt is outstanding — before the first
grant activates, or after the last one has expired — $v = 0$ and the return value is the integer `0`,
not `None`.

Amounts, timestamps and durations are non-negative integers. Across the whole call sequence, $U$ (calls
to `add_credit`/`subtract`) and $Q$ (calls to `get_balance`) are each at most $2 \times 10^4$; every `timestamp` and `expiration` is at most
$10^9$, `amount` is between $1$ and $10^9$, and a running total can exceed the range of a 32-bit
integer.

</details>

### Part 1 —— 按时间顺序到达

在这一部分中，`add_credit`、`subtract` 和 `get_balance` 始终按 `timestamp` 非降序调用，且 `timestamp` 相同的调用中，所有 `add_credit` 都排在所有 `subtract` 之前——也就是说，实际调用顺序与重放顺序完全一致。

```py
class GPUCreditLedger:
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None: ...
    def subtract(self, amount: int, timestamp: int) -> None: ...
    def get_balance(self, timestamp: int) -> int | None: ...
```

示例：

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

<details>
<summary>English Original</summary>

For this part, `add_credit`, `subtract` and `get_balance` are always called in non-decreasing order of
`timestamp`, and among calls with the same `timestamp` every `add_credit` comes before every `subtract`:
the sequence of calls is exactly the replay order.

Example:

```text
add_credit('r1', 6, 10, 20)   # valid on [10, 30]
get_balance(10)  -> 6         # r1's window starts exactly at 10
add_credit('r2', 5, 14, 6)    # valid on [14, 20]
subtract(3, 16)               # drains r2 first, since it expires sooner: r2 5 -> 2
add_credit('r3', 4, 18, 8)    # valid on [18, 26]
subtract(9, 19)               # earliest-expiring first: r2 (2), then r3 (4), then r1 (3 of 6)
get_balance(19)  -> 3         # only r1 is left, holding 3 credits
get_balance(20)  -> 3         # 20 is the last instant of r2's window [14, 20], but r2 is already empty
add_credit('r4', 2, 24, 4)    # valid on [24, 28]
get_balance(28)  -> 5         # r1 (3) and r4 (2) are both still valid
get_balance(29)  -> 3         # r4's window [24, 28] has just ended; only r1 remains
get_balance(31)  -> 0         # r1's window [10, 30] has ended too: nothing is valid, and the answer is 0
```

</details>

### Part 2 —— 乱序到达

现实中的调用方无法保证调用顺序。现在 `add_credit` 和 `subtract` 可以按任意顺序调用，与各自的 `timestamp` 无关——例如，本应由 `timestamp = 35` 的 `add_credit` 提供额度的 `timestamp = 42` 的 `subtract`，可能反而更早被调用。`get_balance(timestamp)` 的行为仍然必须与前文定义完全一致，等价于把到目前为止的所有调用按 `timestamp` 从小到大重放一遍。

```py
class GPUCreditLedgerAnyOrder:
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None: ...
    def subtract(self, amount: int, timestamp: int) -> None: ...
    def get_balance(self, timestamp: int) -> int | None: ...
```

示例（按调用实际发生的顺序列出，而非各次调用的 `timestamp` 顺序）：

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

<details>
<summary>English Original</summary>

Real callers cannot guarantee this: `add_credit` and `subtract` may now be called in any order,
independent of their `timestamp` — a `subtract` for `timestamp = 42` may be called before the
`add_credit` for `timestamp = 35` that is meant to fund it. `get_balance(timestamp)` must still behave
exactly as defined above, as if every call made so far had been replayed in increasing order of
`timestamp`.

Example (calls are listed in the order they are made, which is not the order of their `timestamp`):

```text
subtract(5, 42)                 # called before any add_credit at all
get_balance(8)  -> 0            # nothing has a timestamp <= 8 yet
add_credit('s1', 7, 35, 25)     # valid on [35, 60]
get_balance(35) -> 7            # the subtract's timestamp (42) is still in the future of this query
get_balance(42) -> 2            # replayed in timestamp order: 7 - 5 = 2
subtract(10, 48)                # only 2 credits are valid at 48; the other 8 become debt
get_balance(48) -> None         # v = 0 - 8 = -8
add_credit('s2', 5, 52, 10)     # valid on [52, 62]; all 5 go to the debt, 8 -> 3, and s2 holds nothing
get_balance(52) -> None         # v = 0 - 3 = -3
add_credit('s3', 3, 57, 10)     # valid on [57, 67]; clears exactly the remaining debt
get_balance(57) -> 0            # v = 0 - 0, returned as the integer 0, not None
get_balance(70) -> 0            # s2 and s3 have expired; the debt they repaid does not come back
add_credit('s4', 6, 75, 20)     # valid on [75, 95]
subtract(5, 80)                 # called before the add_credit below, which has the same timestamp
add_credit('s5', 4, 80, 5)      # valid on [80, 85]; at timestamp 80 the grant is replayed before the subtract
get_balance(80) -> 5            # 10 credits valid, 5 spent: s5 (4) is drained first, then 1 of s4
get_balance(86) -> 5            # s5 has expired; s4 still holds 5 (had the subtract gone first it would hold 1)
```

</details>

### Part 3 —— 快速回答大量查询

实现 `GPUCreditLedgerFast`，对外行为与 `GPUCreditLedgerAnyOrder` 相同，但在以 `get_balance` 查询为主的长调用序列上需要保持高性能：

- **目标场景**：当 $Q$ 次 `get_balance` 的查询时间戳呈非降序，且每次查询之前，所有 `timestamp` 不大于该查询时间戳的 `add_credit`/`subtract` 均已完成调用时，这 $Q$ 次查询的总耗时必须控制在 $O(U \log U + Q)$（相比之下，每次查询都从头重放所有调用的耗时为 $O(Q \cdot U \log U)$）。
- **其他到达模式**：若查询时间戳不满足上述顺序，或某个 `add_credit`/`subtract` 的时间戳落在已查询过的时间戳处或之前，可以退回到较慢路径，但 `get_balance` 仍必须返回符合前文定义的准确结果。

```py
class GPUCreditLedgerFast:
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None: ...
    def subtract(self, amount: int, timestamp: int) -> None: ...
    def get_balance(self, timestamp: int) -> int | None: ...
```

<details>
<summary>English Original</summary>

Implement `GPUCreditLedgerFast`, with the same behavior as `GPUCreditLedgerAnyOrder`, so that a long
call sequence dominated by `get_balance` is fast. When the $Q$ calls to `get_balance` have
non-decreasing timestamps, each made after every `add_credit`/`subtract` whose `timestamp` is at most
its own, the time spent inside all $Q$ of them together must be $O(U \log U + Q)$ — against the
$O(Q \cdot U \log U)$ of replaying every call from scratch on each query. Other arrival patterns (a
query out of that order, or an `add_credit`/`subtract` landing at or behind a timestamp already
queried) may fall back to a slower path, but `get_balance` must still return the value defined above.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认以下三条规则，因为不同的账本设计在这些细节上做法各异；同时也应确认调用是否保证按时间戳有序到达——若保证有序，Part 1 就已经是最终答案：

- **无有效额度包时的返回值**：本题规定返回 `0`，`None` 仅用于表示 $v < 0$。
- **透支处理策略**：本题将差额记为欠额，由后续额度包永久抵扣。此外还有两种常见语义：
  - **整笔拒绝**：当 `amount` 超过有效额度时，该次调用不做任何修改，不产生欠额，`get_balance` 也永不返回 `None`。在 `_LedgerState.apply` 中，这只需在丢弃过期额度包后加一行判断（`if amount > self.total: return`）。不过，此时一次 `subtract` 被接受还是被拒绝，取决于之前重放了哪些额度包；因此迟到的 `add_credit` 可能把原本被拒绝的扣减变为接受并改变后续所有状态，而 Part 2 的重放机制本身就会把这些连锁变化全部重新计算一遍。
  - **永久失败状态**：第一次超出有效额度的 `subtract` 会使账本从该时间戳起永久失效——不早于该时间戳的所有 `get_balance` 一律返回 `None`，无论后续再发放多少额度包都无法恢复，而早于该时间戳的查询不受影响。此时 `_LedgerState` 可用 `failed` 标志替代 `debt`，一旦置位，`balance` 即返回 `None`。
- **同一时间戳多事件的先后顺序**：本题规定额度包排在 `subtract` 之前，同类调用保持原始调用顺序。若改为先处理 `subtract` 同样能自洽，但同一时间戳的额度包将无法为该 `subtract` 提供额度，从而改扣其他额度包。

<details>
<summary>English Original</summary>

Three rules are worth confirming before coding, because reasonable ledgers differ on them. Also ask
whether calls are guaranteed to arrive in timestamp order: if they are, Part 1 is already the final answer.

- What `get_balance` returns when no grant is valid: here `0`; `None` is reserved for a negative $v$.
- What an overdraft does. Here the shortfall becomes debt, which later grants repay for good. Two other
  rules are common:
  - Reject the whole subtraction. If `amount` exceeds the valid credit, the call changes nothing, no debt
    exists and `get_balance` never returns `None`. In `_LedgerState.apply` it is one guard after the
    expired grants are dropped (`if amount > self.total: return`). A `subtract` is then accepted or not
    depending on the grants replayed before it, so a late `add_credit` can turn an earlier rejection into
    an acceptance and change every later state; the replay of Part 2 already recomputes all of that.
  - A permanent failure state. The first `subtract` that exceeds the valid credit fails the ledger from
    its timestamp on: every `get_balance` at or after that timestamp returns `None`, whatever grants
    arrive later, while queries before it are unaffected. `_LedgerState` keeps a `failed` flag instead of
    `debt` and `balance` returns `None` once it is set.
- Which of several events at the same timestamp goes first. Here grants come before subtracts and calls of
  the same kind keep their call order. Subtracts first is also coherent, but then a same-timestamp grant
  cannot fund the subtract, so a different grant is drained.

</details>

### Part 1

用一个以 `timestamp + expiration` 为键的最小堆（min-heap）保存当前有效的额度包，保证最快过期的额度包始终位于堆顶；同时维护两个标量——堆内剩余额度之和 `total` 与当前累计欠额 `debt`：

- `add_credit`：先用新额度包的额度抵扣 `debt`，抵扣后的剩余部分再入堆并累加到 `total`。
- `subtract`：在当前 `timestamp` 下先弹出堆顶所有已过期的额度包，再循环扣减堆顶额度包直至扣够 `amount` 或堆为空，未覆盖的缺口累加到 `debt`。
- `get_balance`：同样先丢弃已过期的额度包，再返回 `total - debt`（若为负则返回 `None`）。由于欠额仅在堆为空时产生，且新额度包只有在欠额清零后才会入堆，因此返回 `None` 恰好等价于 `debt > 0`。

由于 Part 2 和 Part 3 都需要复用这套重放逻辑，我们将其封装进轻量状态类 `_LedgerState`，以元组形式接收事件；Part 1 的 `GPUCreditLedger` 只是它的薄封装：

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

一次 `subtract` 可能从堆中弹出多笔额度包，但每笔额度包在整个生命周期里只入堆一次、最多出堆一次，因此 $n$ 次调用的总时间复杂度为 $O(n \log n)$。

<details>
<summary>English Original</summary>

Keep the currently valid grants in a min-heap keyed by `timestamp + expiration`, so the one that expires
soonest is always on top, together with `total`, the sum of what the heap holds, and the running `debt`.
`add_credit` first pays down `debt`, then pushes whatever amount is left. `subtract`, at its own
timestamp, first discards anything from the heap that has already expired, then drains the top of the
heap repeatedly until the requested amount is covered or the heap is empty, adding whatever is left over
to `debt`. `get_balance` discards expired grants the same way and returns `total - debt`, or `None` when
that is negative. Debt only arises once the heap is empty, and a new grant is pushed only after the debt
is cleared, so `None` means exactly `debt > 0`.

Parts 2 and 3 replay events through the same logic, so it lives in a small state class that takes each
event as a tuple; the ledger of Part 1 is a thin wrapper around it.

A single `subtract` can pop several grants off the heap, but each grant is pushed once and popped at
most once over its whole lifetime, so $n$ calls cost $O(n \log n)$ in total.

</details>

### Part 2

一旦调用可以乱序到达，最小堆便无法再在线实时更新：如果在 `timestamp = 42` 的 `subtract` 已经处理完毕后，才收到 `timestamp = 35` 的 `add_credit`，就无法把该笔额度包安全插回已经推进过去的堆状态中。

因此，`GPUCreditLedgerAnyOrder` 改用一份只追加（append-only）日志按调用顺序记录所有事件，在每次查询时从头重建状态：按 `timestamp`（而非调用顺序）排序，筛出不晚于查询时刻的事件，依次喂给全新的 `_LedgerState`。为了严格满足题面规定的同时间戳重放顺序，每条日志存为元组 `(timestamp, is_subtract, seq, event)`（`seq` 为递增调用序号）。这样元组的字典序恰好等于重放顺序，且由于 `seq` 唯一，排序时永远不会比较到 `event` 本身。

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

该做法对任意到达顺序都正确，但每次 `get_balance` 都需要对相关日志重新排序并从头重放：设不晚于查询时刻的调用有 $n$ 次，单次查询的时间复杂度为 $O(n \log n)$。

<details>
<summary>English Original</summary>

Once calls can arrive in any order, the heap can no longer be updated live: an `add_credit` for
`timestamp = 35` that is called after a `subtract` for `timestamp = 42` has already been applied would
have to be inserted into a heap that has moved past it. `GPUCreditLedgerAnyOrder` instead keeps every
call in a plain append-only log, in call order, and rebuilds the state from scratch on every query: sort
the log by `timestamp` — not call order — keep only the events at or before the query, and feed them to
a fresh `_LedgerState`. Calls with the same `timestamp` replay in the order the statement fixes, so each
log entry is a tuple `(timestamp, is_subtract, seq, event)`, with `seq` the number of the call: tuple order
is then exactly the replay order, and since `seq` is unique, two events are never compared with each other.

This is correct for any arrival order, but every `get_balance` call re-sorts and replays the whole
relevant log: $O(n \log n)$ for the $n$ calls at or before the query, every single time.

</details>

### Part 3

在高频查询场景下，Part 2 的性能瓶颈有两处：每次查询都要重新排序整段日志，且即使本次查询时间戳与上次几乎相同，也会从头重放所有事件。`GPUCreditLedgerFast` 同时消除这两处开销，并专门针对题面给定的查询模式优化：

- **增量维护有序日志**：沿用 Part 2 的日志元组格式，使用 `bisect.insort` 在插入时保持重放顺序，避免每次查询重新排序。
- **维护前推*游标*（cursor）**：缓存将所有不晚于“迄今已查询最大时间戳”的事件应用完之后的 `_LedgerState`。当新查询的时间戳不早于游标时，只需增量应用两者之间的事件。
- **历史查询兜底**：时间戳早于游标的查询是在查询过去。由于游标状态已混入更晚的事件且无法回滚，这类查询退回到与 Part 2 相同的一次完整重放，且不改动游标。
- **迟到事件失效机制**：若新到达的 `add_credit`/`subtract` 时间戳不晚于游标，说明游标状态在构建时漏掉了这条事件，因此直接丢弃游标并在下次查询时按需重建。
- **按时间戳缓存结果**：所有已缓存的时间戳均不晚于游标，因此晚于游标的新事件不会影响已缓存的答案，重复查询同一时间戳只需 $O(1)$ 字典查找；而迟到事件会同时清空缓存与游标。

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

只要游标持续向前推进（查询非降序且没有迟到事件），在账本的整个生命周期中，每条已存事件只会被应用一次，每笔额度包最多入堆、出堆各一次，累计代价为 $O(U \log U)$；除此之外，每次查询只需一次字典查找加一次减法，总耗时 $O(U \log U + Q)$。

需要注意的是，`bisect.insort` 每次插入仍需 $O(n)$ 时间移动列表元素；如果 `add_credit`/`subtract` 同样非常频繁，可将列表替换为按时间戳组织的平衡树（例如[内存分配器](../re/p1-re-memory-allocator/README.zh.md)中的树堆（treap））。实测先乱序调用 2000 次 `add_credit`/`subtract`，再执行 20000 次非降序查询时，该实现比 Part 2 快两个数量级以上。

<details>
<summary>English Original</summary>

Two things make Part 2 slow under many queries: it sorts the log again on every call, and it replays
every event from the start even when the previous query's timestamp was almost the same.
`GPUCreditLedgerFast` fixes both, and is fast only on the pattern the statement targets:

- Keep the log in replay order incrementally with `bisect.insort`, using the entries of Part 2, instead of
  sorting from scratch on every query.
- Keep a *cursor*: the `_LedgerState` left after applying every stored event up to the highest timestamp
  queried so far. A query at or past the cursor only has to apply the events between the two.
- A query behind the cursor asks about the past. The cursor's state already contains later events and
  cannot be rewound, so such a query falls back to one full replay, as in Part 2, and leaves the cursor
  alone.
- An `add_credit`/`subtract` that lands at or behind the cursor invalidates it: the state was built
  without this event, so the cursor is dropped and rebuilt lazily by the next query.
- Answers are cached by timestamp, so asking the same timestamp again is a dictionary lookup. Every
  cached timestamp is at or behind the cursor, so an event past the cursor cannot change a cached answer,
  and a late event clears the cache together with the cursor.

While the cursor only ever advances — non-decreasing queries, no late event — every stored event is
applied exactly once over the life of the ledger and every grant is pushed and popped at most once,
$O(U \log U)$ in total; beyond that a query is a dictionary lookup and one subtraction, for
$O(U \log U + Q)$ altogether. `bisect.insort` still costs $O(n)$ per call to shift the list; if
`add_credit`/`subtract` calls are frequent too, replace the list with a balanced tree keyed by
timestamp, such as the treap in [Memory Allocator](../re/p1-re-memory-allocator/README.md). On 2,000
out-of-order `add_credit`/`subtract` calls followed by 20,000 non-decreasing queries, it answers the
queries faster than Part 2 by well over two orders of magnitude.

</details>

### 追问

- **生产环境中的额度准入控制**：在执行请求对应的昂贵计算之前，先查询 `get_balance`，确认余额足以覆盖预估成本再放行，执行完成后再按实际消耗调用 `subtract`。让 `subtract` 永远成功并允许欠额累积，只是记账层的选择，而非消费风控策略。
- **高频迟到事件**：每隔一定数量的事件为状态保存一份快照（snapshot），迟到事件到达时只需回退到其之前最近的快照再重放，而不必从零开始；当日志持久化后，这些快照同时可作为崩溃恢复的检查点（checkpoint）。
- **撤销某次 `subtract`**：正确的退款需要记录该次扣减分别从哪些额度包各扣除了多少，才能将额度原路退回对应额度包；如果改为补发一笔新的额度包，则会改变额度的过期时间。
- **拒绝迟到的 `add_credit`/`subtract`**：维护 `get_balance` 已经回答过的最大时间戳，凡是时间戳不晚于该值的写操作一律直接抛出异常，而不是事后吸收。

<details>
<summary>English Original</summary>

- Enforcing credit in production: check `get_balance` before starting the expensive work a request
  stands for, admit the request only if the balance covers its estimated cost, and `subtract` the actual
  cost afterwards. Letting `subtract` always succeed and run up debt is a bookkeeping choice, not a
  spending policy.
- Frequent late events: snapshot the state every so many events, so that a late event rewinds only to
  the nearest snapshot before it instead of to the start; once the log is persisted, the same snapshots
  are the recovery checkpoints.
- Reversing a `subtract`: a correct refund has to remember which grants the call drained and by how
  much, so that exactly those amounts are restored; issuing a fresh grant instead changes when the
  credit expires.
- Rejecting a late `add_credit` instead of absorbing it: track the highest timestamp any `get_balance`
  has already answered, and raise on any `add_credit`/`subtract` landing at or before it.

</details>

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
