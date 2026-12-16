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

**思路**：`subtract` 每次都扣有效额度包中最早过期的那一个，所以把额度包放进以过期时刻 `timestamp + expiration` 为键的最小堆（min-heap），下一个要扣的额度包就总在堆顶。已经过期的额度包键最小，同样聚在堆顶，在那里很容易丢掉。

**状态**：`_LedgerState` 保存三样东西：`active`，元素为 `[expire_at, remaining]` 的堆；`total`，堆中 `remaining` 之和；`debt`，欠额不属于任何额度包，所以只是一个数。每次入堆、扣减、出堆都同步更新 `total`，读取余额因此只需 $O(1)$，不必遍历整个堆。

**哪些额度包有效**：额度包在 `[timestamp, expire_at]` 上有效，两端都包含。它在自己的时间戳才入堆，所以堆里的额度包都已开始生效；在时刻 `ts`，只要不满足 `expire_at < ts`，它就仍然有效。严格的 `<` 保证额度包在最后一个时刻也算有效。

**`_drop_expired(ts)`**：只要堆顶已过期就弹出。出堆的键从小到大，而每个过期额度包的键都比每个有效额度包的键小，所以循环会弹出全部过期额度包，并停在第一个有效额度包上。调用按时间戳顺序到达，过期的额度包对之后的每次调用都仍是过期的，所以永久丢弃是安全的。

**`add_credit`**：先用 `amount` 偿还 `debt`，最多还清欠额，剩下的部分（如果有）作为新额度包入堆。

**`subtract(amount, ts)`** 分三步：

1. 丢弃在 `ts` 时已过期的额度包。
2. 只要 `amount > 0` 且堆不空，就从堆顶额度包扣走 `min(amount, remaining)`。扣到 0 的额度包出堆，下一个最早过期的额度包来到堆顶。
3. `amount` 剩下的部分没有任何有效额度包能覆盖，计入 `debt`。

**`get_balance(ts)`**：同样先丢弃过期额度包，再返回 `total - debt`，为负时返回 `None`。它为负恰好等价于 `debt > 0`，因为欠额和额度不会同时存在：`debt` 只在第 3 步增加，那时堆已经空了；而 `add_credit` 只有在欠额还清之后才会让额度包入堆。所以只要有欠额，`total` 就是 0。

题目的例子，堆中元素按过期时刻从早到晚列出，并标上所属的额度包：

```text
调用                          调用后的 active                      total
add_credit('r1', 6, 10, 20)   r1 [30, 6]                           6
get_balance(10) -> 6          r1 [30, 6]                           6
add_credit('r2', 5, 14, 6)    r2 [20, 5], r1 [30, 6]               11
subtract(3, 16)               r2 [20, 2], r1 [30, 6]               8
add_credit('r3', 4, 18, 8)    r2 [20, 2], r3 [26, 4], r1 [30, 6]   12
subtract(9, 19)               r1 [30, 3]                           3
get_balance(19) -> 3          r1 [30, 3]                           3
get_balance(20) -> 3          r1 [30, 3]                           3
add_credit('r4', 2, 24, 4)    r4 [28, 2], r1 [30, 3]               5
get_balance(28) -> 5          r4 [28, 2], r1 [30, 3]               5
get_balance(29) -> 3          r1 [30, 3]                           3
get_balance(31) -> 0          （空）                               0
```

`subtract(9, 19)` 扣空 r2 和 r3，两者都出堆，再从 r1 的 6 中扣走 3。到 28 时 r4 仍然计入，因为它的 `expire_at` 不小于 28；`get_balance(29)` 才把它丢弃。

Part 2 和 Part 3 都用同一套逻辑重放事件，所以把它放进一个小状态类 `_LedgerState`，它的 `apply(ts, event)` 接收元组形式的事件：`("add", credit_id, amount, expire_at)` 或 `("sub", amount)`；Part 1 的账本只是它的一层薄封装。

```python
import heapq


class _LedgerState:
    """The ledger right after replaying some events in increasing order of timestamp."""

    def __init__(self):
        self.active = []  # heap of [expire_at, remaining]; the earliest-expiring grant is on top
        self.total = 0  # sum of remaining over self.active
        self.debt = 0

    def _drop_expired(self, ts: int) -> None:
        """Pops every grant whose expiration time is strictly before ts and subtracts it from self.total."""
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
        """Drops grants expired before ts and returns the net balance, or None if in debt."""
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

**代价**：扣减循环每走一轮，要么扣空堆顶额度包并将其弹出，要么扣够剩余的 `amount` 并结束循环。每笔额度包一生只入堆一次、最多出堆一次（被扣空弹出，或被 `_drop_expired` 丢弃），所以 $n$ 次调用合计 $O(n \log n)$。

<details>
<summary>English Original</summary>

**The idea.** `subtract` always drains the valid grant that expires soonest, so keep the grants in a min-heap keyed
by their expiry time, `timestamp + expiration`. The grant to drain next is then on top. The grants that have
expired have the smallest keys of all, so they gather on top too, where they are easy to throw away.

**State.** `_LedgerState` holds three things: `active`, a heap of `[expire_at, remaining]` pairs; `total`, the sum
of `remaining` over the heap; and `debt`, a single number, since debt belongs to no grant. `total` is updated on
every push, drain and pop, so reading the balance costs $O(1)$ instead of a pass over the heap.

**Which grants are valid.** A grant is valid on `[timestamp, expire_at]`, both ends included. It enters the heap at
its own timestamp, so every grant in the heap has started, and it is still valid at `ts` unless `expire_at < ts`;
the strict `<` keeps a grant alive at its last instant.

**`_drop_expired(ts)`** pops from the top while the top has expired. Pops come out in increasing order of key, and
every expired grant has a smaller key than every valid one, so the loop pops all the expired grants and stops at
the first valid one. Calls arrive in timestamp order, so a grant that has expired stays expired for every later
call, and dropping it for good is safe.

**`add_credit`** pays down `debt` first, with as much of `amount` as the debt needs, and pushes the rest, if any,
as a new grant.

**`subtract(amount, ts)`** works in three steps:

1. Drop the grants that have expired at `ts`.
2. While `amount > 0` and the heap is not empty, take `min(amount, remaining)` from the top grant. A grant that
   reaches 0 is popped, and the next one to expire comes to the top.
3. Whatever is left of `amount`, no valid grant could cover: it is added to `debt`.

**`get_balance(ts)`** drops the expired grants the same way and returns `total - debt`, or `None` when that is
negative. It is negative exactly when `debt > 0`, because debt and credit never coexist: `debt` only grows in
step 3, once the heap is empty, and `add_credit` pushes a grant only after the debt is cleared. So while there is
debt, `total` is 0.

The example of the statement, with the heap's entries listed soonest expiry first and labelled with their grant:

```text
call                          active after the call                total
add_credit('r1', 6, 10, 20)   r1 [30, 6]                           6
get_balance(10) -> 6          r1 [30, 6]                           6
add_credit('r2', 5, 14, 6)    r2 [20, 5], r1 [30, 6]               11
subtract(3, 16)               r2 [20, 2], r1 [30, 6]               8
add_credit('r3', 4, 18, 8)    r2 [20, 2], r3 [26, 4], r1 [30, 6]   12
subtract(9, 19)               r1 [30, 3]                           3
get_balance(19) -> 3          r1 [30, 3]                           3
get_balance(20) -> 3          r1 [30, 3]                           3
add_credit('r4', 2, 24, 4)    r4 [28, 2], r1 [30, 3]               5
get_balance(28) -> 5          r4 [28, 2], r1 [30, 3]               5
get_balance(29) -> 3          r1 [30, 3]                           3
get_balance(31) -> 0          (empty)                              0
```

`subtract(9, 19)` empties r2 and r3, popping both, then takes 3 of r1's 6. At 28, r4 still counts, since its
`expire_at` is not less than 28; `get_balance(29)` drops it.

Parts 2 and 3 replay events through the same logic, so it lives in a small state class, `_LedgerState`, whose
`apply(ts, event)` takes an event as a tuple, `("add", credit_id, amount, expire_at)` or `("sub", amount)`; the
ledger of Part 1 is a thin wrapper around it.

**Cost.** Each pass of the drain loop either empties the top grant, which is then popped, or covers the rest of
`amount` and ends the loop. Each grant is pushed once and popped at most once over its whole lifetime, by a drain
or by `_drop_expired`, so $n$ calls cost $O(n \log n)$ in total.

</details>

### Part 2

**为什么堆不再适用**：一次 `subtract` 扣掉什么，取决于在它之前重放了哪些额度包。如果 `timestamp = 35` 的 `add_credit` 在 `timestamp = 42` 的 `subtract` 处理完之后才被调用，这笔新额度包本该在那次扣减时就已在堆里，可能改变它扣了哪些额度包、留下多少欠额；而堆已经推进到 42，无法倒回 35。

**每次查询都重放**：`GPUCreditLedgerAnyOrder` 用一份只追加（append-only）的日志 `_events` 按调用顺序记录所有调用；`get_balance(timestamp)` 每次都从头重建状态：取出不晚于查询时刻的日志项，排成重放顺序，再逐条应用到一个全新的 `_LedgerState`（即 Part 1 的状态类）上。

**日志项**：每条日志项是 `_log_entry` 生成的元组 `(timestamp, is_subtract, seq, event)`，其中 `seq` 是调用的序号。元组逐个字段比较，所以排序结果正是题目规定的重放顺序：先按时间戳；时间戳相同时额度包在前，因为 `False < True`；再按调用顺序。`seq` 互不相同，所以比较永远不会进行到 `event`。

题目的例子：`get_balance(80)` 按下面的顺序重放日志，而不是按调用顺序。42 时刻的扣减（第 0 次调用）排在 35 时刻的额度包（第 1 次调用）之后，80 时刻的额度包（第 7 次调用）排在 80 时刻的扣减（第 6 次调用）之前：

```text
(timestamp, is_subtract, seq)  event                  重放后的 active          total  debt
(35, False, 1)                 ("add", "s1", 7, 60)   s1 [60, 7]               7      0
(42, True, 0)                  ("sub", 5)             s1 [60, 2]               2      0
(48, True, 2)                  ("sub", 10)            （空）                   0      8
(52, False, 3)                 ("add", "s2", 5, 62)   （空）                   0      3
(57, False, 4)                 ("add", "s3", 3, 67)   （空）                   0      0
(75, False, 5)                 ("add", "s4", 6, 95)   s4 [95, 6]               6      0
(80, False, 7)                 ("add", "s5", 4, 85)   s5 [85, 4], s4 [95, 6]   10     0
(80, True, 6)                  ("sub", 5)             s4 [95, 5]               5      0
```

结果是 `total - debt = 5`。s2 和 s3 的额度全部用来偿还欠额，所以都没有入堆。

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
        """Replays all logged events up to timestamp in replay order and returns the net balance, or None if in debt."""
        # we rebuild the state from scratch: replay every event at or before the query
        state = _LedgerState()
        for ts, _, _, event in sorted(e for e in self._events if e[0] <= timestamp):  # warning: by timestamp, not call order
            state.apply(ts, event)
        return state.balance(timestamp)
```

该做法对任意到达顺序都正确，但每次 `get_balance` 都需要对相关日志重新排序并从头重放：设不晚于查询时刻的调用有 $n$ 次，单次查询的时间复杂度为 $O(n \log n)$。

<details>
<summary>English Original</summary>

**Why the heap no longer works.** What a `subtract` drains depends on the grants replayed before it. When an
`add_credit` for `timestamp = 35` is called after a `subtract` for `timestamp = 42` has already been applied, the
new grant should have been in the heap when that subtract ran, and could have changed what it drained or how much
debt it left; a heap that has already moved past 42 cannot be rewound to 35.

**Replay on every query.** `GPUCreditLedgerAnyOrder` keeps every call in a plain append-only log, `_events`, in
call order, and `get_balance(timestamp)` rebuilds the state from scratch: it keeps the entries at or before the
query, sorts them into replay order and applies them one by one to a fresh `_LedgerState`, the class of Part 1.

**Log entries.** Each entry is the tuple `(timestamp, is_subtract, seq, event)` built by `_log_entry`, with `seq`
the number of the call. Tuples compare field by field, so sorting them gives the replay order of the statement: by
timestamp first; at the same timestamp grants first, since `False < True`; then call order. Since `seq` is unique,
the comparison never reaches `event`.

The example of the statement: `get_balance(80)` replays the log in the order below, not in call order. The
subtract at 42 (call 0) comes after the grant at 35 (call 1), and the grant at 80 (call 7) before the subtract at
80 (call 6):

```text
(timestamp, is_subtract, seq)  event                  active after it          total  debt
(35, False, 1)                 ("add", "s1", 7, 60)   s1 [60, 7]               7      0
(42, True, 0)                  ("sub", 5)             s1 [60, 2]               2      0
(48, True, 2)                  ("sub", 10)            (empty)                  0      8
(52, False, 3)                 ("add", "s2", 5, 62)   (empty)                  0      3
(57, False, 4)                 ("add", "s3", 3, 67)   (empty)                  0      0
(75, False, 5)                 ("add", "s4", 6, 95)   s4 [95, 6]               6      0
(80, False, 7)                 ("add", "s5", 4, 85)   s5 [85, 4], s4 [95, 6]   10     0
(80, True, 6)                  ("sub", 5)             s4 [95, 5]               5      0
```

It returns `total - debt = 5`. s2 and s3 go entirely to the debt, so neither is ever pushed.

This is correct for any arrival order, but every `get_balance` call re-sorts and replays the whole
relevant log: $O(n \log n)$ for the $n$ calls at or before the query, every single time.

</details>

### Part 3

**思路**：在大量查询下，Part 2 慢在两处：每次查询都重新排序整段日志；即使本次查询的时间戳与上次几乎相同，也要从头重放所有事件。重放按时间戳顺序进行，所以较晚时间戳的重放，开头恰好就是较早时间戳的那次重放：同样的事件、同样的顺序，后面再接上两个时间戳之间的事件。所以 `GPUCreditLedgerFast` 保留上一次重放的状态，在它的基础上继续往后应用。

**全量日志 + 待处理最小堆**：游标在快路径上只会单调前进，不需要随机访问整段有序日志，只需要不断取出“时间戳最小的下一条未应用事件”。因此用两个标准库结构分工合作：

- `_all_events`：只追加（append-only）的全量列表，保存所有 `_log_entry` 格式的事件（单次追加 $O(1)$），供迟到事件后重建堆，以及历史查询时完整重放。
- `_pending`：以重放顺序组织的最小堆（min-heap），存放尚未应用到游标状态 `_state` 的事件。新事件入堆只需 $O(\log U)$，查询时看一眼堆顶只需 $O(1)$，彻底避免了 `bisect.insort` 搬移数组导致的 $O(U^2)$ 写入开销。

**游标**：*游标*（cursor）是上一次重放的状态：`_state` 是把不晚于 `_cursor_ts` 的所有已存事件应用完之后的 `_LedgerState`，`_cursor_ts` 是自上次迟到事件以来查询过的最大时间戳；`_pending` 中存有其余所有时间戳大于 `_cursor_ts` 的事件（发生迟到事件后先置为 `None`，等下一次前向查询再一次性 `heapify` 懒重建，避免连续多次迟到反复建堆）。每次调用属于以下四种情况之一：

- `t >= _cursor_ts` 的 `get_balance(t)`：如果 `_pending` 为 `None`，先由 `_all_events` 一次性 `heapify` 重建；然后只要堆顶事件的时间戳不晚于 `t`，就弹出并应用到 `_state`，把 `_cursor_ts` 移到 `t`，再从 `_state` 读出余额。`balance` 会从游标状态中丢弃在 `t` 时已过期的额度包；这是安全的，因为之后应用的每条事件时间戳都更大，那时这些额度包同样已经过期。
- `t < _cursor_ts` 的 `get_balance(t)` 查询的是过去。游标状态已经包含更晚的事件，无法回退，所以这次查询退回到 Part 2 的做法，把 `_all_events` 中不晚于 `t` 的部分排序并完整重放一遍，并且不改动游标与 `_pending`。
- 落在游标之后（`timestamp > _cursor_ts`）的 `add_credit`/`subtract`：追加进 `_all_events`；若 `_pending` 不为 `None`，同时压入 `_pending`，由后续查询弹出应用。
- 落在游标处或之前（`timestamp <= _cursor_ts`）的 `add_credit`/`subtract` 是迟到事件：游标状态在构建时漏掉了它。恰好落在 `_cursor_ts` 上的也算迟到，因为对 `_cursor_ts` 的那次查询本该看到它。此时将其追加进 `_all_events`，重置游标为空状态、清空缓存，并把 `_pending` 置为 `None`，由下一次查询重新构建。

**缓存**：答案按时间戳存进 `_cache`，重复查询同一时间戳只需一次字典查找。所有已缓存的时间戳都不晚于游标，所以游标之后的新事件不会改变已缓存的答案；迟到事件则会连同游标一起清空缓存。

在 Part 2 的例子里，每个 `add_credit`/`subtract` 都落在游标之后，所以每次查询只从 `_pending` 弹出并应用上一次查询之后到期的事件，八条事件合计各应用一次：

```text
查询              应用的事件                      之后的 _cursor_ts 返回
get_balance(8)    无                              8                 0
get_balance(35)   add s1                          35                7
get_balance(42)   42 时刻的 subtract 5            42                2
get_balance(48)   48 时刻的 subtract 10           48                None
get_balance(52)   add s2                          52                None
get_balance(57)   add s3                          57                0
get_balance(70)   无                              70                0
get_balance(80)   add s4、add s5、subtract 5      80                5
get_balance(86)   无                              86                5
```

```python
import heapq


class GPUCreditLedgerFast:
    def __init__(self):
        self._all_events = []  # append-only log of _log_entry tuples
        self._pending = []  # min-heap of unapplied entries; None means dirty (lazy rebuild)
        self._cursor_ts = float("-inf")  # highest timestamp queried since the last late event
        self._state = _LedgerState()  # every event at or before self._cursor_ts, applied
        self._cache = {}  # every key is <= self._cursor_ts

    def _insert_event(self, timestamp: int, event: tuple) -> None:
        """Appends event to the log, pushing to _pending or resetting the cursor if timestamp <= _cursor_ts."""
        entry = _log_entry(len(self._all_events), timestamp, event)
        self._all_events.append(entry)
        if timestamp <= self._cursor_ts:  # warning: a late event, we drop the cursor and every cached answer
            self._cursor_ts = float("-inf")
            self._state = _LedgerState()
            self._cache.clear()
            self._pending = None  # rebuild lazily on the next forward query
        elif self._pending is not None:
            heapq.heappush(self._pending, entry)

    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None:
        self._insert_event(timestamp, ("add", credit_id, amount, timestamp + expiration))

    def subtract(self, amount: int, timestamp: int) -> None:
        self._insert_event(timestamp, ("sub", amount))

    def get_balance(self, timestamp: int) -> int | None:
        """Returns and caches the net balance at timestamp (or None if in debt), advancing the cursor when
        timestamp >= _cursor_ts or replaying _all_events from scratch for earlier timestamps."""
        if timestamp in self._cache:
            return self._cache[timestamp]
        if timestamp >= self._cursor_ts:
            if self._pending is None:
                self._pending = list(self._all_events)
                heapq.heapify(self._pending)
            # we advance the cursor: only pending events at or before timestamp are popped and applied
            while self._pending and self._pending[0][0] <= timestamp:
                ts, _, _, event = heapq.heappop(self._pending)
                self._state.apply(ts, event)
            self._cursor_ts = timestamp
            state = self._state
        else:  # warning: a query behind the cursor, one full replay, O(U log U)
            state = _LedgerState()
            for ts, _, _, event in sorted(e for e in self._all_events if e[0] <= timestamp):
                state.apply(ts, event)
        self._cache[timestamp] = state.balance(timestamp)
        return self._cache[timestamp]
```

**代价**：在题目针对的模式下，查询的时间戳非降序，且每次查询都发生在所有时间戳不晚于它的事件之后，所以既没有迟到事件，也没有落在游标之前的查询，游标只会前进。于是每次写入只需一次 $O(1)$ 追加和一次 $O(\log U)$ 入堆；在账本的整个生命周期中，每条已存事件最多从 `_pending` 出堆一次并应用一次，每笔额度包最多在 `_state.active` 中入堆、出堆各一次，均合计 $O(U \log U)$；除此之外，每次查询只需一次字典查找、一次 $O(1)$ 堆顶检查和一次减法。整个写入与查询过程严格控制在 $O(U \log U + Q)$，且只依赖 Python 标准库 `heapq`，没有任何第三方库依赖或列表搬移开销。

<details>
<summary>English Original</summary>

**The idea.** Part 2 is slow under many queries for two reasons: it sorts the log again on every call, and it
replays every event from the start even when the previous query's timestamp was almost the same. Since the replay
goes in timestamp order, the replay for a later timestamp begins with exactly the replay for an earlier one: the
same events in the same order, followed by the events in between. So `GPUCreditLedgerFast` keeps the state of the
last replay and extends it.

**Full log + pending min-heap.** On the fast path the cursor only moves forward, so we do not need random access into
a sorted log — we only need to pull the next earliest unapplied event. Two standard-library containers split the job:

- `_all_events`: an append-only list storing every `_log_entry` tuple ($O(1)$ per write), used to rebuild the heap
  after a late event and to replay from scratch on a backward query.
- `_pending`: a min-heap ordered in replay order holding the events not yet applied to `_state`. Pushing a new event
  takes $O(\log U)$ and peeking the top on a query takes $O(1)$, avoiding the $O(U^2)$ shifting cost of
  `bisect.insort`.

**The cursor** is the state of the last replay: `_state` is the `_LedgerState` after applying every stored event
up to `_cursor_ts`, the highest timestamp queried since the last late event, and `_pending` holds every remaining
event with `timestamp > _cursor_ts` (after a late event `_pending` is set to `None` and lazily rebuilt via `heapify`
on the next forward query, so consecutive late events do not repeatedly heapify). Each call is one of four cases:

- `get_balance(t)` with `t >= _cursor_ts` first rebuilds `_pending` from `_all_events` via `heapify` if needed, then
  pops and applies every pending event with timestamp at or before `t`, moves `_cursor_ts` to `t`, and reads the
  balance from `_state`. `balance` drops the grants that have expired at `t` from the cursor's state; that is safe,
  since every event applied later has a larger timestamp, at which they have expired too.
- `get_balance(t)` with `t < _cursor_ts` asks about the past. The cursor's state already contains later events and
  cannot be rewound, so the query falls back to one full replay of `_all_events` up to `t`, as in Part 2, and leaves
  the cursor and `_pending` alone.
- An `add_credit`/`subtract` past the cursor (`timestamp > _cursor_ts`) appends to `_all_events` and, when `_pending`
  is not `None`, pushes to `_pending` so a later query will pop and apply it.
- An `add_credit`/`subtract` at or behind the cursor is late: the cursor's state was built without it. One exactly
  at `_cursor_ts` is late too, since the query at `_cursor_ts` should have seen it. It appends to `_all_events`,
  resets the cursor to an empty state, clears the cache, and marks `_pending = None` for lazy rebuild.

**The cache.** Answers are stored by timestamp in `_cache`, so asking the same timestamp again is a dictionary
lookup. Every cached timestamp is at or behind the cursor, so an event past the cursor cannot change a cached
answer, and a late event clears the cache together with the cursor.

On the example of Part 2, every `add_credit`/`subtract` lands past the cursor, so each query pops and applies only
the events newly due since the previous one, and the eight events are applied once in all:

```text
query             events it applies               _cursor_ts after  returns
get_balance(8)    none                            8                 0
get_balance(35)   add s1                          35                7
get_balance(42)   subtract 5 at 42                42                2
get_balance(48)   subtract 10 at 48               48                None
get_balance(52)   add s2                          52                None
get_balance(57)   add s3                          57                0
get_balance(70)   none                            70                0
get_balance(80)   add s4, add s5, subtract 5      80                5
get_balance(86)   none                            86                5
```

**Cost.** In the pattern the statement targets, the queries have non-decreasing timestamps and each comes after
every event at or before its timestamp, so no event is late and no query is behind the cursor: the cursor only
advances. Each write does one $O(1)$ append and one $O(\log U)$ `heappush`; every stored event is popped from
`_pending` and applied at most once over the life of the ledger, and every grant is pushed and popped from
`_state.active` at most once ($O(U \log U)$ in total); beyond that a query is a dictionary lookup, an $O(1)$ heap-top
check, and one subtraction. Altogether writes and queries run in strictly $O(U \log U + Q)$ time using only the
standard library `heapq`.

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
