# GPU Credits

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding | ★★★★☆ | Medium | SWE | data-structure, simulation, heap | 3 parts |
<!-- meta:end -->

## Problem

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

### Part 1 — In-order arrival

For this part, `add_credit`, `subtract` and `get_balance` are always called in non-decreasing order of
`timestamp`, and among calls with the same `timestamp` every `add_credit` comes before every `subtract`:
the sequence of calls is exactly the replay order.

```py
class GPUCreditLedger:
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None: ...
    def subtract(self, amount: int, timestamp: int) -> None: ...
    def get_balance(self, timestamp: int) -> int | None: ...
```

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

### Part 2 — Out-of-order arrival

Real callers cannot guarantee this: `add_credit` and `subtract` may now be called in any order,
independent of their `timestamp` — a `subtract` for `timestamp = 42` may be called before the
`add_credit` for `timestamp = 35` that is meant to fund it. `get_balance(timestamp)` must still behave
exactly as defined above, as if every call made so far had been replayed in increasing order of
`timestamp`.

```py
class GPUCreditLedgerAnyOrder:
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None: ...
    def subtract(self, amount: int, timestamp: int) -> None: ...
    def get_balance(self, timestamp: int) -> int | None: ...
```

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

### Part 3 — Answering many queries quickly

Implement `GPUCreditLedgerFast`, with the same behavior as `GPUCreditLedgerAnyOrder`, so that a long
call sequence dominated by `get_balance` is fast. When the $Q$ calls to `get_balance` have
non-decreasing timestamps, each made after every `add_credit`/`subtract` whose `timestamp` is at most
its own, the time spent inside all $Q$ of them together must be $O(U \log U + Q)$ — against the
$O(Q \cdot U \log U)$ of replaying every call from scratch on each query. Other arrival patterns (a
query out of that order, or an `add_credit`/`subtract` landing at or behind a timestamp already
queried) may fall back to a slower path, but `get_balance` must still return the value defined above.

```py
class GPUCreditLedgerFast:
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None: ...
    def subtract(self, amount: int, timestamp: int) -> None: ...
    def get_balance(self, timestamp: int) -> int | None: ...
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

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

### Part 1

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

**Cost.** Each pass of the drain loop either empties the top grant, which is then popped, or covers the rest of
`amount` and ends the loop. Each grant is pushed once and popped at most once over its whole lifetime, by a drain
or by `_drop_expired`, so $n$ calls cost $O(n \log n)$ in total.

### Part 2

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

This is correct for any arrival order, but every `get_balance` call re-sorts and replays the whole
relevant log: $O(n \log n)$ for the $n$ calls at or before the query, every single time.

### Part 3

**The idea.** Part 2 is slow under many queries for two reasons: it sorts the log again on every call, and it
replays every event from the start even when the previous query's timestamp was almost the same. Since the replay
goes in timestamp order, the replay for a later timestamp begins with exactly the replay for an earlier one: the
same events in the same order, followed by the events in between. So `GPUCreditLedgerFast` keeps the state of the
last replay and extends it.

**The log** stays in replay order as it grows: `bisect.insort` puts each new entry, in the format of Part 2, in its
place, instead of a sort on every query.

**The cursor** is the state of the last replay: `_state` is the `_LedgerState` after applying every stored event
up to `_cursor_ts`, the highest timestamp queried since the last late event, and `_cursor_idx` is the index in
`_log` of the next event to apply. Each call is one of four cases:

- `get_balance(t)` with `t >= _cursor_ts` applies the events from `_cursor_idx` up to the last one at or before
  `t`, moves the cursor to `t` and reads the balance from `_state`. `balance` drops the grants that have expired at
  `t` from the cursor's state; that is safe, since every event applied later has a larger timestamp, at which they
  have expired too.
- `get_balance(t)` with `t < _cursor_ts` asks about the past. The cursor's state already contains later events and
  cannot be rewound, so the query falls back to one full replay of `_log` up to `t`, as in Part 2, and leaves the
  cursor alone.
- An `add_credit`/`subtract` past the cursor (`timestamp > _cursor_ts`) is stored, and nothing else changes. Every
  entry before `_cursor_idx` has a smaller timestamp, so `insort` puts the new entry at or after `_cursor_idx`, and
  the next query applies it.
- An `add_credit`/`subtract` at or behind the cursor is late: the cursor's state was built without it. One exactly
  at `_cursor_ts` is late too, since the query at `_cursor_ts` should have seen it. The cursor is reset to an empty
  state, and the next query rebuilds it.

**The cache.** Answers are stored by timestamp in `_cache`, so asking the same timestamp again is a dictionary
lookup. Every cached timestamp is at or behind the cursor, so an event past the cursor cannot change a cached
answer, and a late event clears the cache together with the cursor.

On the example of Part 2, every `add_credit`/`subtract` lands past the cursor, so each query applies only the
events stored since the previous one, and the eight events are applied once in all:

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
        """Inserts event into the sorted log, resetting the cursor and cache if timestamp <= _cursor_ts."""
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
        """Returns and caches the net balance at timestamp (or None if in debt), advancing the cursor when
        timestamp >= _cursor_ts or replaying _log from scratch for earlier timestamps."""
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

**Cost.** In the pattern the statement targets, the queries have non-decreasing timestamps and each comes after
every event at or before its timestamp, so no event is late and no query is behind the cursor: the cursor only
advances. Every stored event is then applied exactly once over the life of the ledger and every grant is pushed and
popped at most once, $O(U \log U)$ in total; beyond that a query is a dictionary lookup and one subtraction, for
$O(U \log U + Q)$ altogether. `bisect.insort` still costs $O(n)$ per call to shift the list; if
`add_credit`/`subtract` calls are frequent too, replace the list with a balanced tree keyed by
timestamp, such as the treap in [Memory Allocator](../re/p1-re-memory-allocator/README.md). On 2,000
out-of-order `add_credit`/`subtract` calls followed by 20,000 non-decreasing queries, it answers the
queries faster than Part 2 by well over two orders of magnitude.

### Follow-ups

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

<details>
<summary>Checks (runnable)</summary>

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
