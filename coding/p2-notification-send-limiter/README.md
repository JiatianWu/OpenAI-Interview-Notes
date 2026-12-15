# Notification Send Limiter

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★★★☆☆ | Medium | SWE | sliding-window, rate-limiting, hash-table, data-structure | 4 parts | Phone screen |
<!-- meta:end -->

## Problem

Users receive *notifications*, and each notification advertises one *promotion*, a marketing campaign. Users,
promotions and notifications are all identified by strings. The limiter below decides which notifications may go
out.

Time is measured in whole seconds, and every method receives the current time as its `timestamp` argument. Over
a run, the timestamps of the calls form a non-decreasing sequence; when two calls share a timestamp, the one made
first is applied first. A timestamp below 0, or below the timestamp of the call before, is an error: the method
raises `ValueError` and the limiter is left exactly as it was.

When asked to `send` a notification, the limiter either *accepts* it, which delivers it, or *refuses* it. A
refusal is not recorded anywhere: the refused notification takes up no room under any limit, is absent from the
history, and the caller may offer it again later under the same id. Ids of accepted notifications are unique;
after an id has been accepted, `send` is not called with it again.

A limit may look back over a *window* of `w` seconds, closed at its older end: a notification accepted at time `s`
*counts* towards the limit at every time `t` with `t - s <= w`, so at `t = s + w` it is still counted, and from
`t = s + w + 1` on it is not. A *day* is `DAY = 86_400` seconds. At time `t`, the *history* of a user holds the
notifications accepted for that user whose send time `s` satisfies `t - s <= DAY`. It is given as a list of
`(send time, notification id)` pairs, earliest first, where notifications accepted in the same second appear in
the order in which they were accepted.

### Part 1 — Two fixed limits

Every user is subject to two limits:

- the *daily limit* `DAILY_LIMIT = 10`: it is full for the user at time `t` when the user's history at `t` already
  has 10 entries;
- the *promotion limit* `PROMOTION_LIMIT = 3`: it is full for a promotion once 3 notifications of that promotion
  have been accepted for the user. It has no window and is never reset.

`send` accepts the notification and returns `True` when neither limit is full; otherwise it returns `False`. `get`
returns the user's history at `timestamp`, which is an empty list if nothing sent to the user still counts.

```py
DAY = 86_400
DAILY_LIMIT, PROMOTION_LIMIT = 10, 3


class NotificationLimiter:
    def __init__(self) -> None: ...

    def send(self, user_id: str, notification_id: str, promotion_id: str, timestamp: int) -> bool:
        """Sends the notification and returns True if neither limit is full; otherwise returns False
        and changes nothing."""

    def get(self, user_id: str, timestamp: int) -> list[tuple[int, str]]:
        """The user's history at timestamp as (send time, notification_id) pairs, earliest first."""
```

Example:

```text
lim = NotificationLimiter()
lim.send("u1", "n1", "spring", 0)          # True   u1 has 1 in the day, 1 of spring
lim.send("u1", "n2", "spring", 600)        # True   2 in the day, 2 of spring
lim.send("u1", "n3", "spring", 600)        # True   equal timestamps take effect in call order
lim.send("u1", "n4", "spring", 1_200)      # False  u1 has 3 notifications of spring
lim.send("u2", "n5", "spring", 1_200)      # True   the limits are per user
# n6 ... n12 to u1 for promotions p6 ... p12, one an hour from 3_600 to 25_200: all True
lim.send("u1", "n13", "summer", 86_400)    # False  n1 went out 86_400 s ago and still counts: 10 in the day
lim.send("u1", "n14", "summer", 86_401)    # True   n1 no longer counts
lim.get("u1", 86_401)                      # [(600, "n2"), (600, "n3"), (3_600, "n6"), (7_200, "n7"), ...,
                                           #  (25_200, "n12"), (86_401, "n14")]
lim.send("u1", "n15", "spring", 87_001)    # False  n1 to n3 have left the day, but still count for spring
lim.get("u2", 87_600)                      # [(1_200, "n5")]
lim.get("u2", 87_601)                      # []     n5 is more than a day old
lim.get("u1", 87_000)                      # ValueError: earlier than the previous call
```

### Part 2 — Configurable limits

Instead of the two fixed limits, the constructor takes a list of limits. A limit
`Limit(max_count, window, per_promotion)` allows at most `max_count` notifications to count towards it at once:

- with `per_promotion=False` it counts all of a user's notifications; with `per_promotion=True` it counts the
  notifications of each user and promotion separately;
- a sent notification counts towards it while `t - s <= window`, or for good if `window` is `None`.

A send is accepted only if every limit has room for it, that is, fewer than `max_count` notifications of this user
(and of this promotion, if `per_promotion`) count towards the limit. As in Part 1, refusals leave no trace, and an
empty list of limits accepts every send. The constructor raises `ValueError` unless every `max_count >= 1`
and every `window` is `None` or `>= 1`. The history still covers one day whatever the limits are, so `get` does
not change. Part 1's service is `ConfigurableLimiter([Limit(10, DAY), Limit(3, None, per_promotion=True)])`.

```py
from typing import NamedTuple


class Limit(NamedTuple):
    max_count: int               # at most this many notifications may count at once
    window: int | None           # seconds a sent notification counts for; None: forever
    per_promotion: bool = False  # True: count the user's notifications of each promotion apart


class ConfigurableLimiter:
    def __init__(self, limits: list[Limit]) -> None:
        """Raises ValueError unless every max_count >= 1 and every window is None or >= 1."""

    def send(self, user_id: str, notification_id: str, promotion_id: str, timestamp: int) -> bool:
        """Sends the notification and returns True if every limit has room; otherwise returns False
        and changes nothing."""

    def get(self, user_id: str, timestamp: int) -> list[tuple[int, str]]:
        """The user's history at timestamp as (send time, notification_id) pairs, earliest first."""
```

Example:

```text
lim = ConfigurableLimiter([Limit(2, 60), Limit(4, DAY), Limit(2, 7 * DAY, per_promotion=True)])
lim.send("u1", "a1", "sale", 0)            # True   counted by all three limits
lim.send("u1", "a2", "sale", 30)           # True   the 60-second window is full now
lim.send("u1", "a3", "news", 60)           # False  a1 and a2 both still count towards it
lim.send("u1", "a4", "news", 61)           # True   a1 no longer does
lim.send("u1", "a5", "sale", 200)          # False  sale has 2 within the week
lim.send("u1", "a6", "news", 200)          # True   the 4th of the day
lim.send("u1", "a7", "tips", 300)          # False  4 within the day
lim.send("u1", "a8", "sale", 604_800)      # False  one week after a1, which still counts for sale
lim.send("u1", "a9", "sale", 604_801)      # True   a1 no longer counts for sale
lim.get("u1", 604_801)                     # [(604_801, "a9")]
```

### Part 3 — Next send time

Add `next_send_time(user_id, promotion_id, timestamp)`: the smallest integer `t >= timestamp` such that a send to
`user_id` for `promotion_id` at time `t` would be accepted, provided no other call is made in between, or `None`
if there is no such `t`. It changes no limit and no history; like every other call, it raises `ValueError` if its
timestamp is negative or smaller than that of the previous call.

```py
class RetryAfterLimiter:
    # __init__, send and get as in ConfigurableLimiter

    def next_send_time(self, user_id: str, promotion_id: str, timestamp: int) -> int | None:
        """The smallest integer t >= timestamp at which a send to this user for this promotion would be
        accepted, if no other call came in between; None if there is no such t. Changes nothing."""
```

Example:

```text
lim = RetryAfterLimiter([Limit(2, 100), Limit(3, 1_000), Limit(1, None, per_promotion=True)])
lim.next_send_time("u1", "x", 0)           # 0      nothing sent yet
lim.send("u1", "b1", "x", 0)               # True   x has its one notification
lim.send("u1", "b2", "y", 50)              # True   two within 100 seconds
lim.next_send_time("u1", "z", 60)          # 101    the 100-second window is full until b1 stops counting
lim.next_send_time("u1", "x", 60)          # None   x has its one notification for good
lim.send("u1", "b3", "z", 101)             # True   b1 has left the 100-second window
lim.next_send_time("u1", "w", 101)         # 1_001  room in the 100-second window at 151, in the other at 1_001
lim.send("u1", "b4", "w", 1_000)           # False  b1 still counts towards the 1_000-second window
lim.send("u1", "b5", "w", 1_001)           # True   now it does not
lim.next_send_time("u1", "w", 1_000)       # ValueError: earlier than the previous call
```

### Part 4 — Withdrawing a notification

Add `withdraw(user_id, notification_id, timestamp)`. If a notification with this id was sent to `user_id` and is
in the user's history at `timestamp`, it is *withdrawn*: it leaves the history and stops counting towards every
limit, limits without a window included, and `withdraw` returns `True`. Otherwise (no notification with this id
was accepted for this user, it was withdrawn already, or it has left the history) `withdraw` returns `False` and
changes nothing. With `L` limits, every call takes $O(L)$ amortised time, apart from building the list that `get`
returns.

```py
class WithdrawableLimiter:
    # __init__, send, get and next_send_time as in RetryAfterLimiter

    def withdraw(self, user_id: str, notification_id: str, timestamp: int) -> bool:
        """If the notification was sent to this user and is in the user's history at timestamp, removes it
        and returns True; otherwise returns False and changes nothing."""
```

Example:

```text
lim = WithdrawableLimiter([Limit(2, DAY), Limit(1, None, per_promotion=True)])
lim.send("u1", "c1", "x", 0)               # True   1 within the day
lim.send("u1", "c2", "y", 10)              # True   2 within the day
lim.send("u1", "c3", "z", 20)              # False  the day is full
lim.next_send_time("u1", "z", 20)          # 86_401 when c1 stops counting
lim.withdraw("u1", "c2", 30)               # True   c2 leaves the history and both limits
lim.get("u1", 30)                          # [(0, "c1")]
lim.next_send_time("u1", "z", 30)          # 30     c2 no longer counts
lim.send("u1", "c4", "y", 40)              # True   y got back its one notification too
lim.withdraw("u2", "c1", 50)               # False  c1 was sent to u1
lim.withdraw("u1", "c2", 50)               # False  withdrawn already
lim.withdraw("u1", "c3", 50)               # False  c3 was refused
lim.withdraw("u1", "c1", 86_401)           # False  c1 has left the history
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Points to confirm: what "a day" is for the daily limit (a calendar day, or a window that slides along with the
calls; here it slides, and since the window is closed at its older end, a notification from second `s` still
counts at second `s + 86_400`), and whether the promotion limit expires (it does not). Also that refusals are not
recorded, so a client that keeps retrying cannot exhaust its own quota.

### Part 1

**Daily limit.** It is a sliding window per user: `_history` keeps each user's `(send time, notification_id)` pairs
in a deque, oldest first. Timestamps never decrease, so the notifications that have left the day sit at the left
end. `_history_at` first raises `ValueError` for a timestamp below the previous call's (`_last_time` starts at 0,
so a negative one raises too), then pops them, those sent more than `DAY` seconds before `timestamp`, so a
notification exactly `DAY` old stays. Each notification is popped at most once, so a call costs amortised $O(1)$.
What is left in the deque is exactly the history, which `get` copies.

**Promotion limit.** It has no window, so `_n_sent` keeps a count per (user, promotion) pair. `send` checks both
limits before it records anything and returns `False` if either is full, so a refused notification is recorded
nowhere.

```python
from collections import deque

DAY = 86_400
DAILY_LIMIT, PROMOTION_LIMIT = 10, 3


class NotificationLimiter:
    """Part 1: at most DAILY_LIMIT notifications in a user's history, at most PROMOTION_LIMIT per user
    and promotion, ever."""
    # the daily limit counts the history, so we keep each user's send times;
    # the promotion limit never resets, so a count per (user, promotion) is all it needs

    def __init__(self) -> None:
        self._history = {}  # user -> deque of (send time, notification_id), oldest first
        self._n_sent = {}   # (user, promotion) -> notifications ever sent
        self._last_time = 0

    def _history_at(self, user_id: str, timestamp: int) -> deque:
        """Advances the clock to timestamp (raising ValueError if negative or before the last call),
        evicts entries older than DAY, and returns user_id's history deque."""
        if timestamp < self._last_time:
            raise ValueError(f"timestamp {timestamp} is before {self._last_time}")
        self._last_time = timestamp
        history = self._history.get(user_id, deque())
        # timestamps never decrease, so what has left the history sits at the left end
        while history and timestamp - history[0][0] > DAY:  # warning: exactly DAY old is still in it
            history.popleft()
        return history

    def send(self, user_id: str, notification_id: str, promotion_id: str, timestamp: int) -> bool:
        """Sends the notification and returns True if neither limit is full; otherwise returns False
        and changes nothing."""
        history = self._history_at(user_id, timestamp)
        key = (user_id, promotion_id)
        if len(history) >= DAILY_LIMIT or self._n_sent.get(key, 0) >= PROMOTION_LIMIT:
            return False  # warning: a refused send is recorded nowhere, or retries would use up the limits
        history.append((timestamp, notification_id))
        self._history[user_id] = history  # a user's first notification stores a new deque
        self._n_sent[key] = self._n_sent.get(key, 0) + 1
        return True

    def get(self, user_id: str, timestamp: int) -> list[tuple[int, str]]:
        """The user's history at timestamp as (send time, notification_id) pairs, earliest first."""
        return list(self._history_at(user_id, timestamp))
```

### Part 2

**The idea.** Every limit has the same shape: a key (the user, or the user and the promotion), a cap, and a window
or none. So one loop over the limits handles them all, and only the storage depends on the window.

**State.** `_counted[i]` belongs to limit `i` and maps each key, as `_key` builds it, to what that limit needs: for
a limit with a window, a deque of the send times that may still count, oldest first; for a limit without one, a
plain count. The history keeps its own deque per user in `_history`, because its window is one day whatever the
limits are.

**`_n_counting(i, key, timestamp)`** is the number of notifications that count towards limit `i` for `key`. For a
limit without a window it is the count. For a limit with one, it pops from the left of the deque the send times
more than `window` seconds before `timestamp`, as in Part 1, and returns the length. The pops change the stored
deque, but they only remove times that can never count again, since timestamps never decrease.

**`send`** works in two phases, and their order matters:

1. `_tick` raises `ValueError` for a timestamp below the previous one, before anything changes.
2. Every limit decides: if `_n_counting` has reached `max_count` for any of them, `send` returns `False`.
3. Only then is the notification recorded in every limit, its send time appended to the deque or the count raised
   by one, and in the history.

If each limit recorded the notification as soon as it said yes, a send refused by the third limit would already sit
in the first two and take room it was never given. With no limits at all, step 2 has nothing to check, so every
send is accepted.

**Cost.** For each limit a send builds one key, pops amortised $O(1)$ times (every send time is appended once and
popped at most once) and records once, so a send costs amortised $O(L)$ for $L$ limits.

```python
from collections import deque
from typing import NamedTuple

DAY = 86_400


class Limit(NamedTuple):
    max_count: int               # at most this many notifications may count at once
    window: int | None           # seconds a sent notification counts for; None: forever
    per_promotion: bool = False  # True: count the user's notifications of each promotion apart


class ConfigurableLimiter:
    """Part 2: every limit keeps, per key, the send times that may still count, or a count if it has no window."""
    # all limits have one shape: a key (the user, or the user and the promotion), a cap, a window or none
    # a window needs the send times, evicted from the left; no window needs only a number

    def __init__(self, limits: list[Limit]) -> None:
        """Raises ValueError unless every max_count >= 1 and every window is None or >= 1."""
        for limit in limits:
            if limit.max_count < 1 or (limit.window is not None and limit.window < 1):
                raise ValueError(f"invalid limit {limit}")
        self.limits = list(limits)
        self._counted = [{} for _ in self.limits]  # per limit: key -> deque of send times, or a count
        self._history = {}  # user -> deque of (send time, notification_id), oldest first
        self._last_time = 0

    def _tick(self, timestamp: int) -> None:
        """Advances the clock to timestamp; raises ValueError if it is negative or before the last call."""
        if timestamp < self._last_time:
            raise ValueError(f"timestamp {timestamp} is before {self._last_time}")
        self._last_time = timestamp

    def _history_at(self, user_id: str, timestamp: int) -> deque:
        """Evicts entries older than DAY from user_id's history deque and returns it."""
        history = self._history.get(user_id, deque())
        while history and timestamp - history[0][0] > DAY:
            history.popleft()
        return history

    def _key(self, limit: Limit, user_id: str, promotion_id: str):
        """Storage key for limit: (user_id, promotion_id) if per_promotion, else user_id."""
        return (user_id, promotion_id) if limit.per_promotion else user_id

    def _n_counting(self, i: int, key, timestamp: int) -> int:
        """Number of notifications still counting towards limit i for key at timestamp,
        evicting expired entries first if the limit has a window."""
        limit, counted = self.limits[i], self._counted[i]
        if limit.window is None:
            return counted.get(key, 0)
        times = counted.get(key, ())
        while times and timestamp - times[0] > limit.window:  # warning: exactly `window` old still counts
            times.popleft()
        return len(times)

    def send(self, user_id: str, notification_id: str, promotion_id: str, timestamp: int) -> bool:
        """Sends the notification and returns True if every limit has room; otherwise returns False
        and changes nothing."""
        self._tick(timestamp)
        keys = [self._key(limit, user_id, promotion_id) for limit in self.limits]
        # first every limit decides
        for i, key in enumerate(keys):
            if self._n_counting(i, key, timestamp) >= self.limits[i].max_count:
                return False  # warning: nothing is recorded before every limit has said yes
        # then the notification is recorded in every limit and in the history
        for i, key in enumerate(keys):
            counted = self._counted[i]
            if self.limits[i].window is None:
                counted[key] = counted.get(key, 0) + 1
            else:
                counted.setdefault(key, deque()).append(timestamp)
        history = self._history_at(user_id, timestamp)
        history.append((timestamp, notification_id))
        self._history[user_id] = history
        return True

    def get(self, user_id: str, timestamp: int) -> list[tuple[int, str]]:
        """The user's history at timestamp as (send time, notification_id) pairs, earliest first."""
        self._tick(timestamp)
        return list(self._history_at(user_id, timestamp))
```

### Part 3

With no call in between, nothing new is recorded, so the number of notifications that count towards a limit can
only fall as time passes: once a limit has room, it keeps it. So each limit has room from some time on, or never,
and the answer is the latest of these times (and at least `timestamp`), or `None` if some limit never has room.

- A limit with room at `timestamp` puts no bound on the answer.
- A full limit without a window never has room again, so the answer is `None`.
- A full limit with a window holds exactly `max_count` send times, because a send is accepted only while fewer
  than `max_count` count. It has room once the oldest of them, sent at `s`, stops counting, at `s + window + 1`.

```python
from collections import deque
from typing import NamedTuple

DAY = 86_400


class Limit(NamedTuple):
    max_count: int               # at most this many notifications may count at once
    window: int | None           # seconds a sent notification counts for; None: forever
    per_promotion: bool = False  # True: count the user's notifications of each promotion apart


class RetryAfterLimiter:
    """Part 3: Part 2 plus next_send_time, the largest of the times at which each limit has room again."""
    # with no call in between, counts only fall as time passes: each limit has room from some time on,
    # so all of them have room from the largest of those times on

    def __init__(self, limits: list[Limit]) -> None:
        """Raises ValueError unless every max_count >= 1 and every window is None or >= 1."""
        for limit in limits:
            if limit.max_count < 1 or (limit.window is not None and limit.window < 1):
                raise ValueError(f"invalid limit {limit}")
        self.limits = list(limits)
        self._counted = [{} for _ in self.limits]  # per limit: key -> deque of send times, or a count
        self._history = {}  # user -> deque of (send time, notification_id), oldest first
        self._last_time = 0

    def _tick(self, timestamp: int) -> None:
        """Advances the clock to timestamp; raises ValueError if it is negative or before the last call."""
        if timestamp < self._last_time:
            raise ValueError(f"timestamp {timestamp} is before {self._last_time}")
        self._last_time = timestamp

    def _history_at(self, user_id: str, timestamp: int) -> deque:
        """Evicts entries older than DAY from user_id's history deque and returns it."""
        history = self._history.get(user_id, deque())
        while history and timestamp - history[0][0] > DAY:
            history.popleft()
        return history

    def _key(self, limit: Limit, user_id: str, promotion_id: str):
        """Storage key for limit: (user_id, promotion_id) if per_promotion, else user_id."""
        return (user_id, promotion_id) if limit.per_promotion else user_id

    def _n_counting(self, i: int, key, timestamp: int) -> int:
        """Number of notifications still counting towards limit i for key at timestamp,
        evicting expired entries first if the limit has a window."""
        limit, counted = self.limits[i], self._counted[i]
        if limit.window is None:
            return counted.get(key, 0)
        times = counted.get(key, ())
        while times and timestamp - times[0] > limit.window:
            times.popleft()
        return len(times)

    def send(self, user_id: str, notification_id: str, promotion_id: str, timestamp: int) -> bool:
        """Sends the notification and returns True if every limit has room; otherwise returns False
        and changes nothing."""
        self._tick(timestamp)
        keys = [self._key(limit, user_id, promotion_id) for limit in self.limits]
        for i, key in enumerate(keys):
            if self._n_counting(i, key, timestamp) >= self.limits[i].max_count:
                return False
        for i, key in enumerate(keys):
            counted = self._counted[i]
            if self.limits[i].window is None:
                counted[key] = counted.get(key, 0) + 1
            else:
                counted.setdefault(key, deque()).append(timestamp)
        history = self._history_at(user_id, timestamp)
        history.append((timestamp, notification_id))
        self._history[user_id] = history
        return True

    def get(self, user_id: str, timestamp: int) -> list[tuple[int, str]]:
        """The user's history at timestamp as (send time, notification_id) pairs, earliest first."""
        self._tick(timestamp)
        return list(self._history_at(user_id, timestamp))

    def next_send_time(self, user_id: str, promotion_id: str, timestamp: int) -> int | None:
        """The smallest integer t >= timestamp at which a send to this user for this promotion would be
        accepted, if no other call came in between; None if there is no such t. Changes nothing."""
        self._tick(timestamp)
        ans = timestamp
        for i, limit in enumerate(self.limits):
            key = self._key(limit, user_id, promotion_id)
            if self._n_counting(i, key, timestamp) < limit.max_count:
                continue
            if limit.window is None:
                return None  # warning: a full limit without a window never has room again
            # a send needs room, so a full window holds exactly max_count send times;
            # it has room again when the oldest of them stops counting
            oldest = self._counted[i][key][0]
            ans = max(ans, oldest + limit.window + 1)  # warning: + 1, exactly `window` old still counts
        return ans
```

### Part 4

**Why deques no longer work.** A withdrawal removes a notification from the middle of a window, which costs $O(n)$
in a deque.

**`OrderedDict` windows.** An `OrderedDict` keyed by notification id keeps the send order, drops its oldest entry
in $O(1)$ with `popitem(last=False)`, and deletes any entry by key in $O(1)$. So every window `_counted[i][key]`
becomes an `OrderedDict` from notification id to send time, and every history `_history[user_id]` one from
notification id to `(send time, promotion_id)`. The oldest entry is the first one, which `next(iter(...))` reads in
$O(1)$, so the evictions and `next_send_time` work as before. The history remembers the promotion because
`withdraw` needs it to find the keys of the per-promotion limits.

**`withdraw(user_id, notification_id, timestamp)`.**

1. After `_tick`, `_history_at` brings the user's history up to `timestamp`. If `notification_id` is not in it,
   `withdraw` returns `False`. This one test covers every case where the statement asks for `False` (never sent to
   this user, refused, withdrawn already, more than a day old), since in none of them is the notification in the
   history.
2. Pop the notification from the history, which gives its promotion.
3. For every limit, build the key from the user and that promotion. A limit without a window takes one off its
   count, so it gives the room back too. A limit with a window removes the entry if it still holds it: a
   notification can leave a window shorter than a day before it leaves the history, and then its entry may be gone
   already.

Each step is $O(1)$ per limit and the eviction of the history is amortised $O(1)$, so `withdraw` takes amortised
$O(L)$.

```python
from collections import OrderedDict
from typing import NamedTuple

DAY = 86_400


class Limit(NamedTuple):
    max_count: int               # at most this many notifications may count at once
    window: int | None           # seconds a sent notification counts for; None: forever
    per_promotion: bool = False  # True: count the user's notifications of each promotion apart


class WithdrawableLimiter:
    """Part 4: Part 3 plus withdraw; every window and the history are OrderedDicts keyed by notification id."""
    # a withdrawal removes a notification from the middle of a window, which a deque cannot do in O(1);
    # an OrderedDict keeps send order, evicts its oldest entry in O(1) and deletes any entry by key in O(1)

    def __init__(self, limits: list[Limit]) -> None:
        """Raises ValueError unless every max_count >= 1 and every window is None or >= 1."""
        for limit in limits:
            if limit.max_count < 1 or (limit.window is not None and limit.window < 1):
                raise ValueError(f"invalid limit {limit}")
        self.limits = list(limits)
        # warning: OrderedDicts, since a plain dict has no O(1) way to drop its oldest key
        self._counted = [{} for _ in self.limits]  # per limit: key -> {notification_id: send time}, or a count
        self._history = {}  # user -> {notification_id: (send time, promotion_id)}, oldest first
        self._last_time = 0

    def _tick(self, timestamp: int) -> None:
        """Advances the clock to timestamp; raises ValueError if it is negative or before the last call."""
        if timestamp < self._last_time:
            raise ValueError(f"timestamp {timestamp} is before {self._last_time}")
        self._last_time = timestamp

    def _history_at(self, user_id: str, timestamp: int) -> OrderedDict:
        """Evicts entries older than DAY from user_id's history OrderedDict and returns it."""
        history = self._history.get(user_id, OrderedDict())
        while history and timestamp - next(iter(history.values()))[0] > DAY:
            history.popitem(last=False)
        return history

    def _key(self, limit: Limit, user_id: str, promotion_id: str):
        """Storage key for limit: (user_id, promotion_id) if per_promotion, else user_id."""
        return (user_id, promotion_id) if limit.per_promotion else user_id

    def _n_counting(self, i: int, key, timestamp: int) -> int:
        """Number of notifications still counting towards limit i for key at timestamp,
        evicting expired entries first if the limit has a window."""
        limit, counted = self.limits[i], self._counted[i]
        if limit.window is None:
            return counted.get(key, 0)
        times = counted.get(key, {})
        while times and timestamp - next(iter(times.values())) > limit.window:
            times.popitem(last=False)  # the oldest entry, in O(1)
        return len(times)

    def send(self, user_id: str, notification_id: str, promotion_id: str, timestamp: int) -> bool:
        """Sends the notification and returns True if every limit has room; otherwise returns False
        and changes nothing."""
        self._tick(timestamp)
        keys = [self._key(limit, user_id, promotion_id) for limit in self.limits]
        for i, key in enumerate(keys):
            if self._n_counting(i, key, timestamp) >= self.limits[i].max_count:
                return False
        for i, key in enumerate(keys):
            counted = self._counted[i]
            if self.limits[i].window is None:
                counted[key] = counted.get(key, 0) + 1
            else:
                counted.setdefault(key, OrderedDict())[notification_id] = timestamp
        history = self._history_at(user_id, timestamp)
        history[notification_id] = (timestamp, promotion_id)  # the promotion tells withdraw which keys to update
        self._history[user_id] = history
        return True

    def get(self, user_id: str, timestamp: int) -> list[tuple[int, str]]:
        """The user's history at timestamp as (send time, notification_id) pairs, earliest first."""
        self._tick(timestamp)
        return [(sent_at, notification_id)
                for notification_id, (sent_at, _) in self._history_at(user_id, timestamp).items()]

    def next_send_time(self, user_id: str, promotion_id: str, timestamp: int) -> int | None:
        """The smallest integer t >= timestamp at which a send to this user for this promotion would be
        accepted, if no other call came in between; None if there is no such t. Changes nothing."""
        self._tick(timestamp)
        ans = timestamp
        for i, limit in enumerate(self.limits):
            key = self._key(limit, user_id, promotion_id)
            if self._n_counting(i, key, timestamp) < limit.max_count:
                continue
            if limit.window is None:
                return None
            oldest = next(iter(self._counted[i][key].values()))  # the first entry, in O(1)
            ans = max(ans, oldest + limit.window + 1)
        return ans

    def withdraw(self, user_id: str, notification_id: str, timestamp: int) -> bool:
        """If the notification was sent to this user and is in the user's history at timestamp, removes it
        and returns True; otherwise returns False and changes nothing."""
        self._tick(timestamp)
        history = self._history_at(user_id, timestamp)
        if notification_id not in history:
            return False  # never sent to this user, refused, withdrawn already, or older than DAY
        _, promotion_id = history.pop(notification_id)
        for i, limit in enumerate(self.limits):
            key = self._key(limit, user_id, promotion_id)
            counted = self._counted[i]
            if limit.window is None:
                counted[key] -= 1  # warning: a limit without a window gives the room back too
            else:
                # warning: the notification may have left a window shorter than DAY already
                counted.get(key, {}).pop(notification_id, None)
        return True
```

### Follow-ups

- Calendar days instead of a rolling day: one count per user and local date, reset at midnight in the user's time
  zone. That allows up to 20 notifications within an hour around midnight, which a rolling day forbids.
- Memory: a window is pruned only when its key is used, so a user who stops receiving notifications keeps up to
  `max_count` send times per limit, and a limit without a window keeps a count for every pair ever seen. A periodic
  sweep, or a heap ordered by expiry time, drops the stale windows; promotion counts can go when the promotion
  ends.
- Approximate windows: per-hour buckets instead of one entry per notification cap the memory per key at 24 counts
  for a day, at the price of a boundary that is an hour wide.
- Concurrent sends: every key of every limit belongs to one user, so a lock per user (or per shard of users) is
  enough to keep the check and the record of a send together.
  [Rate Limiter Bug Hunt](../p4-rate-limiter-debug/README.md) shows what goes wrong without one, and
  [Global and Per-User Rate Limiter](../p3-global-and-user-rate-limiter/README.md) adds a limit shared by all
  users, which per-user locks cannot protect.
- Withdrawing older notifications: to withdraw a notification that has left the history but still counts towards a
  longer window, keep an index from notification id to (user, promotion, send time) for as long as the longest
  window.

<details>
<summary>Checks (runnable)</summary>

```python
import random


def attempt(fn, *args):
    try:
        return fn(*args)
    except ValueError:
        return "ValueError"


def run(lim, rows):
    """Plays (method, *args, expected) rows in order, the way the traces in the statement are written."""
    for method, *args, want in rows:
        got = attempt(getattr(lim, method), *args)
        assert got == want, (method, args, got, want)


PART1_LIMITS = [Limit(DAILY_LIMIT, DAY), Limit(PROMOTION_LIMIT, None, per_promotion=True)]

# --- Part 1: the example in the statement, for the class of Part 1 and for every later class ---
history = [(600, "n2"), (600, "n3")] + [(3_600 * (k - 5), f"n{k}") for k in range(6, 13)] + [(86_401, "n14")]
for make in (NotificationLimiter, *(lambda cls=cls: cls(PART1_LIMITS) for cls in
                                    (ConfigurableLimiter, RetryAfterLimiter, WithdrawableLimiter))):
    run(make(), [("send", "u1", "n1", "spring", 0, True), ("send", "u1", "n2", "spring", 600, True),
                 ("send", "u1", "n3", "spring", 600, True), ("send", "u1", "n4", "spring", 1_200, False),
                 ("send", "u2", "n5", "spring", 1_200, True)]
        + [("send", "u1", f"n{k}", f"p{k}", 3_600 * (k - 5), True) for k in range(6, 13)]
        + [("send", "u1", "n13", "summer", 86_400, False), ("send", "u1", "n14", "summer", 86_401, True),
           ("get", "u1", 86_401, history), ("send", "u1", "n15", "spring", 87_001, False),
           ("get", "u2", 87_600, [(1_200, "n5")]), ("get", "u2", 87_601, []), ("get", "u3", 87_601, []),
           ("get", "u1", 87_000, "ValueError"), ("send", "u1", "n16", "autumn", 87_600, "ValueError"),
           ("send", "u1", "n16", "autumn", 87_601, True)])  # the calls that raised changed nothing
    run(make(), [("send", "u1", "n1", "spring", -1, "ValueError"), ("get", "u1", 0, [])])

# --- Part 2: the example in the statement, and the constructor ---
run(ConfigurableLimiter([Limit(2, 60), Limit(4, DAY), Limit(2, 7 * DAY, per_promotion=True)]),
    [("send", "u1", "a1", "sale", 0, True), ("send", "u1", "a2", "sale", 30, True),
     ("send", "u1", "a3", "news", 60, False), ("send", "u1", "a4", "news", 61, True),
     ("send", "u1", "a5", "sale", 200, False), ("send", "u1", "a6", "news", 200, True),
     ("send", "u1", "a7", "tips", 300, False), ("send", "u1", "a8", "sale", 604_800, False),
     ("send", "u1", "a9", "sale", 604_801, True), ("get", "u1", 604_801, [(604_801, "a9")])])
for cls in (ConfigurableLimiter, RetryAfterLimiter, WithdrawableLimiter):
    for bad in ([Limit(0, 60)], [Limit(2, 0)], [Limit(1, None), Limit(-1, 5, True)]):
        assert attempt(cls, bad) == "ValueError"
    free = cls([])  # no limit at all: every send is accepted
    assert all(free.send("u1", f"f{k}", "p", 5) for k in range(50)) and len(free.get("u1", 5)) == 50

# --- Part 3: the example in the statement ---
for cls in (RetryAfterLimiter, WithdrawableLimiter):
    run(cls([Limit(2, 100), Limit(3, 1_000), Limit(1, None, per_promotion=True)]),
        [("next_send_time", "u1", "x", 0, 0), ("send", "u1", "b1", "x", 0, True),
         ("send", "u1", "b2", "y", 50, True), ("next_send_time", "u1", "z", 60, 101),
         ("next_send_time", "u1", "x", 60, None), ("send", "u1", "b3", "z", 101, True),
         ("next_send_time", "u1", "w", 101, 1_001), ("send", "u1", "b4", "w", 1_000, False),
         ("send", "u1", "b5", "w", 1_001, True), ("next_send_time", "u1", "w", 1_000, "ValueError")])
    assert cls(PART1_LIMITS).next_send_time("u9", "p", 7) == 7

# --- Part 4: the example in the statement, and a withdrawal exactly one day after the send ---
run(WithdrawableLimiter([Limit(2, DAY), Limit(1, None, per_promotion=True)]),
    [("send", "u1", "c1", "x", 0, True), ("send", "u1", "c2", "y", 10, True),
     ("send", "u1", "c3", "z", 20, False), ("next_send_time", "u1", "z", 20, 86_401),
     ("withdraw", "u1", "c2", 30, True), ("get", "u1", 30, [(0, "c1")]),
     ("next_send_time", "u1", "z", 30, 30), ("send", "u1", "c4", "y", 40, True),
     ("withdraw", "u2", "c1", 50, False), ("withdraw", "u1", "c2", 50, False),
     ("withdraw", "u1", "c3", 50, False), ("withdraw", "u1", "c1", 86_401, False),
     ("next_send_time", "u1", "x", 86_401, None),  # c1 was not withdrawn: x keeps its one notification
     ("withdraw", "u1", "c4", 86_400, "ValueError")])
run(WithdrawableLimiter([Limit(1, 50), Limit(5, 7 * DAY)]),
    [("send", "u1", "d1", "x", 0, True), ("withdraw", "u1", "d1", DAY, True),  # exactly a day old: still in it
     ("send", "u1", "d2", "x", DAY, True), ("get", "u1", DAY, [(DAY, "d2")])])


# --- every part against a model written from the statement alone: one list of everything accepted,
#     every count by a full scan, next_send_time by trying every second ---
class Model:
    def __init__(self, limits):
        self.limits, self.rows, self.last = limits, [], 0  # rows: [time, user, notification, promotion, alive]

    def _tick(self, t):
        if t < self.last:
            raise ValueError
        self.last = t

    def _has_room(self, user, promotion, t):
        for limit in self.limits:
            n = sum(1 for s, u, _, p, alive in self.rows if alive and u == user
                    and (p == promotion or not limit.per_promotion) and (limit.window is None or t - s <= limit.window))
            if n >= limit.max_count:
                return False
        return True

    def send(self, user, notification, promotion, t):
        self._tick(t)
        if not self._has_room(user, promotion, t):
            return False
        self.rows.append([t, user, notification, promotion, True])
        return True

    def get(self, user, t):
        self._tick(t)
        return [(s, n) for s, u, n, _, alive in self.rows if alive and u == user and t - s <= DAY]

    def next_send_time(self, user, promotion, t):
        self._tick(t)
        longest = max([limit.window for limit in self.limits if limit.window is not None], default=0)
        # after longest + 1 seconds nothing counted at t still counts in a window, so later is never better
        return next((c for c in range(t, t + longest + 2) if self._has_room(user, promotion, c)), None)

    def withdraw(self, user, notification, t):
        self._tick(t)
        for row in self.rows:
            if row[2] == notification and row[1] == user and row[4] and t - row[0] <= DAY:
                row[4] = False
                return True
        return False


def random_limits(rng):
    return [Limit(rng.randint(1, 3), rng.choice([None, 1, 2, 5, 10, 30]), rng.random() < 0.5)
            for _ in range(rng.randint(0, 3))]


GAPS = [0, 0, 0, 1, 1, 2, 3, 5, 9, 10, 11, 29, 30, 31, DAY - 1, DAY, DAY + 1]
BURSTS = [0, 1, 60, 600] * 8 + [DAY - 1, DAY, DAY + 1]  # many sends a day, so that the daily limit binds


def trial(rng, real, model, ops, gaps=GAPS, promotions="pqr", steps=70):
    t, ids, refused = 0, [], []
    seen = dict(accepted=0, refused=0, retried=0, retry_none=0, retry_later=0, withdrawn=0, on_boundary=0,
                day_full=0)
    for k in range(steps):
        t += rng.choice(gaps)
        when = t - rng.randint(1, 3) if rng.random() < 0.03 and t > 3 else t  # sometimes back in time
        user, promotion, op = rng.choice(["u1", "u2"]), rng.choice(promotions), rng.choice(ops)
        seen["on_boundary"] += any(when - row[0] in (DAY, 1, 2, 5, 10, 30) for row in model.rows)
        if op == "send":
            if refused and rng.random() < 0.3:  # a refused notification is tried again under its own id
                user, notification, promotion = refused.pop()
                seen["retried"] += 1
            else:
                notification = f"m{k}"
            ids.append(notification)
            args = (user, notification, promotion, when)
            seen["day_full"] += sum(alive and u == user and when - s <= DAY
                                    for s, u, _, _, alive in model.rows) >= DAILY_LIMIT
        elif op == "get":
            args = (user, when)
        elif op == "next_send_time":
            args = (user, promotion, when)
        else:
            args = (user, rng.choice(ids) if ids and rng.random() < 0.9 else "nope", when)
        got, want = attempt(getattr(real, op), *args), attempt(getattr(model, op), *args)
        assert got == want, (op, args, got, want)
        if got == "ValueError":
            t = model.last
        elif op == "send":
            seen["accepted" if got else "refused"] += 1
            if not got:
                refused.append((args[0], args[1], args[2]))
        elif op == "next_send_time":
            seen["retry_none"] += got is None
            seen["retry_later"] += got is not None and got > when
        elif op == "withdraw":
            seen["withdrawn"] += got
    return seen


rng = random.Random(66)
totals = {}
for _ in range(250):
    limits = random_limits(rng)
    for real, model, ops, more in [
        (NotificationLimiter(), Model(PART1_LIMITS), ["send"] * 4 + ["get"],
         dict(gaps=BURSTS, promotions=[f"p{i}" for i in range(12)], steps=80)),
        (ConfigurableLimiter(limits), Model(limits), ["send"] * 4 + ["get"], {}),
        (RetryAfterLimiter(limits), Model(limits), ["send"] * 4 + ["get"] + ["next_send_time"] * 2, {}),
        (WithdrawableLimiter(limits), Model(limits), ["send"] * 4 + ["get"] + ["next_send_time", "withdraw"] * 2, {}),
    ]:
        for key, val in trial(rng, real, model, ops, **more).items():
            totals[key] = totals.get(key, 0) + val
print("random runs agree with the model:", totals)
assert min(totals.values()) > 150, totals

print("all checks passed")
```

</details>

</details>
