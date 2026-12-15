# Sliding-Window Event Aggregation

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★★★☆☆ | Medium | SWE · Infra Eng | sliding-window, streaming, hashmap, heap | 4 parts | Phone screen · Onsite |
<!-- meta:end -->

## Problem

A chat product turns every user action into an *event*. Every event carries at least a `user_id`, a
`chat_id`, and a `timestamp` — a non-negative integer number of minutes. `chat_id` is unique only
*within* a `user_id`: two different users may independently use the same `chat_id`, so a chat's real
identity is the pair `(user_id, chat_id)`, never `chat_id` alone.

### Part 1 — Recent event count

For this part, events across every user and chat arrive in non-decreasing order of `timestamp`
(Part 3 drops this assumption). Implement a tracker, constructed once with a fixed positive integer
`window` (a length in minutes, typically `15`), that supports:

```py
class RecentEventCounter:
    def __init__(self, window: int): ...
    def record_event(self, user_id: str, chat_id: str, timestamp: int) -> None: ...
    def recent_count(self, user_id: str, chat_id: str) -> int: ...
```

`record_event` logs one event for that chat. `recent_count` returns how many events logged so far for
that chat have a `timestamp` inside the *window*: the `window` whole minutes ending at `T`, i.e. the closed
interval `[T - window + 1, T]`, where `T` is the largest `timestamp` passed to `record_event` so far, over
every user and chat — not the caller's own chat, and not a wall clock. With `window = 15` the window is
`[T - 14, T]`: minute `T - 14` counts, minute `T - 15` does not.

Variant: the same task is also posed with a 5-minute window; nothing changes but the constant.

At every point in the call sequence, the number of distinct `(user_id, chat_id)` pairs for which the
tracker still holds any state must not exceed the number of pairs that currently have at least one
event inside that window: it must never grow with how many distinct chats have ever been seen, only
with how many are still inside the window. Aim for amortized O(1) time per call.

Example, with `window = 15`:

```text
record_event('alice', 'a1', 1)
record_event('alice', 'a1', 1)      # duplicate timestamps are allowed
recent_count('alice', 'a1')  -> 2   # T = 1, window [-13, 1]
record_event('alice', 'a2', 3)
recent_count('alice', 'a1')  -> 2   # T is now 3; both events at 1 are still inside [-11, 3]
recent_count('alice', 'a2')  -> 1
record_event('alice', 'a1', 17)
recent_count('alice', 'a1')  -> 1   # T = 17, window [3, 17]; a1's events at 1 are out, only the new one remains
recent_count('alice', 'a2')  -> 1   # a2's event at 3 sits on the left edge T - 14, still inside
record_event('alice', 'a1', 18)
recent_count('alice', 'a1')  -> 2   # T = 18, window [4, 18]
recent_count('alice', 'a2')  -> 0   # 3 is now T - 15, outside
```

### Part 2 — Active chat count

Events now carry a fourth field, `event_type`, one of `"react"` (the user is actively interacting with
the chat), `"end_chat"` (the user explicitly ended the chat — possibly much later, possibly never) or
`"message"` (the user sent a message in the chat). A chat is *active* if the window contains a `"react"`
for it and, among the events recorded so far for that chat, no `"end_chat"` has been recorded after that
`"react"` — "after" meaning later in the call sequence; when a `"react"` and an `"end_chat"` for the same
chat share a `timestamp`, whichever one is recorded later in the call sequence wins (timestamps are still
non-decreasing across calls, as in Part 1). A `"message"` event never changes whether a chat is active.

```py
class SessionActivityTracker:
    def __init__(self, window: int): ...
    def record(self, user_id: str, chat_id: str, event_type: str, timestamp: int) -> None: ...
    def active_sessions(self, user_id: str) -> int: ...
    def message_count(self, user_id: str) -> int: ...
```

`active_sessions(user_id)` returns the number of that user's chats that are currently active.
`message_count(user_id)` returns the number of `"message"` events of that user, over every one of the
user's chats, whose `timestamp` is inside `[T - window + 1, T]`, with `T` as in Part 1. Part 1's memory rule
still applies, now to whatever state decides activeness and to the message counts; in addition, no state
the tracker keys by `user_id` alone may survive for a user whose `active_sessions` and `message_count`
are both currently `0`.

Example, with `window = 15`:

```text
record('alice', 'a1', 'react', 0)
active_sessions('alice')  -> 1
record('alice', 'a2', 'react', 2)
active_sessions('alice')  -> 2
record('alice', 'a2', 'message', 3)       # counted, but a message never changes whether a chat is active
active_sessions('alice')  -> 2
record('alice', 'a1', 'end_chat', 3)
active_sessions('alice')  -> 1
record('alice', 'a1', 'message', 4)       # counted too, and it does not reactivate the ended chat a1
message_count('alice')    -> 2
active_sessions('alice')  -> 1
record('alice', 'a2', 'react', 5)         # refreshes a2
record('bruno', 'b1', 'react', 17)        # T becomes 17; a2's react at 5 and both messages are inside [3, 17]
active_sessions('alice')  -> 1
message_count('alice')    -> 2
record('bruno', 'b2', 'react', 20)        # T becomes 20; all of alice's events have fallen out of [6, 20]
active_sessions('alice')  -> 0
message_count('alice')    -> 0
```

### Part 3 — Out-of-order arrival

Drop the non-decreasing assumption: `record` may now be called in any order, independent of
`timestamp`. To compensate, `active_sessions` and `message_count` take an explicit second argument,
`now`.

```py
class OutOfOrderSessionTracker:
    def __init__(self, window: int): ...
    def record(self, user_id: str, chat_id: str, event_type: str, timestamp: int) -> None: ...
    def active_sessions(self, user_id: str, now: int) -> int: ...
    def message_count(self, user_id: str, now: int) -> int: ...
```

`message_count(user_id, now)` returns the number of that user's `"message"` events, over every chat, with
`timestamp` in `[now - window + 1, now]`. Three rules pin down the semantics:

1. `now` is never smaller than any `timestamp` already passed to `record` by that point, and, across
   successive calls to `active_sessions` and `message_count`, `now` never decreases either — it is a
   forward-moving wall clock, not a value chosen after the fact.
2. Activeness is decided by the *timestamps* the events carry, not by the order they arrived in: track,
   per chat, `last_react` and `last_end`, each the largest `timestamp` seen so far for that
   `event_type` (`-∞` if none has arrived yet). The chat is active as of `now` iff
   `last_react >= now - window + 1` and `last_end <= last_react` (a tie again goes to `react`).
3. Write $C$ for the largest value seen so far among every `now` passed to `active_sessions` or
   `message_count` and every `timestamp` passed to `record`; by rule 1 the clock has already reached $C$, and $C$ only ever grows.
   A `record` call with `timestamp <= C - window` can therefore no longer change the answer to any future
   query, and changes nothing. The same memory rule as Parts 1–2 still holds, with $C$ in the role
   Part 1 gave `T`: a chat is remembered only while its most recent known timestamp, react or end_chat, is
   still inside `[C - window + 1, C]`, and a message only while its own timestamp is.

Example, with `window = 15`:

```text
record('alice', 'a1', 'react', 20)
active_sessions('alice', 20)  -> 1
record('alice', 'a1', 'end_chat', 18)      # an end_chat, but earlier than the react -> no effect
active_sessions('alice', 21)  -> 1
record('alice', 'a1', 'end_chat', 22)      # an end_chat later than the react
active_sessions('alice', 22)  -> 0
record('alice', 'a1', 'react', 21)         # a late react, but still earlier than that end_chat -> still ended
active_sessions('alice', 23)  -> 0
record('alice', 'a1', 'react', 24)         # a react later than the end_chat -> active again
active_sessions('alice', 24)  -> 1
record('alice', 'a2', 'react', 9)          # C = 24, window [10, 24]; 9 <= C - window -> already stale, dropped
active_sessions('alice', 24)  -> 1         # unchanged: a2 never entered the state
record('alice', 'a1', 'message', 10)       # arrives late, but 10 is the left edge C - 14, so it counts
message_count('alice', 24)    -> 1
record('alice', 'a1', 'message', 9)        # 9 < 10 -> stale, dropped
message_count('alice', 24)    -> 1
message_count('alice', 25)    -> 0         # window [11, 25]: the message at 10 has aged out
```

### Part 4 — Scaling up (discussed, not coded)

No code is required for this part; answer each question out loud, in a few sentences. The event volume
grows to millions of events per second, spread across many machines, and no single machine can hold the
whole state.

1. How would you partition the stream across machines so each machine keeps running Part 3's algorithm
   unchanged, without talking to any other machine?
2. Part 3 assumed `now` only moves forward and no event is outrageously late. What must the upstream
   delivery system guarantee for that to hold, and what should happen to an event that violates it?
3. One `user_id`, or one `chat_id`, can produce far more traffic than the others. What breaks when that
   happens, and how would you change the partitioning to cope?
4. A machine crashes and restarts. What is the minimum history it must replay to reconstruct correct
   state, and why does the memory bound from Parts 1–3 make that amount small?

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding: whether `chat_id` is globally unique or only within a user (the latter
here, so every key is `(user_id, chat_id)`), how a same-`timestamp` `react`/`end_chat` tie is ordered
(call order in Parts 1–2; Part 3 shows it stops mattering once arrival order does), exactly which minutes a
15-minute window covers (`[T - 14, T]` here, not `[T - 15, T]`, an off-by-one that shows up in every
comparison below), and whether a `message` also counts as activity (no here:
only a `react` does).

### Part 1

**The idea.** The window ends at `T`, the largest timestamp recorded for any chat, so recording an event for one
chat can push the events of other chats out of the window. The memory rule also wants a chat forgotten as soon as
it has no event in the window, even if nobody ever asks about it again. A deque of timestamps per chat answers the
counts, but it would be pruned only when its own chat is used. So next to the per-chat deques we keep one global
FIFO of every event, which meets the events in the order in which they leave the window, whatever their chat.

**State.** `_max_ts` is `T`. `_order` holds `(timestamp, key)` for every event in the window, in arrival order,
which is timestamp order here. `_per_key` maps each key `(user_id, chat_id)` to the deque of that chat's timestamps
in the window, and has no entry for a chat without one. The key is the pair because `chat_id` is unique only within
a user.

**`record_event`.**

1. Raise `_max_ts` to `timestamp` if it is larger, and append the event to `_order` and to its chat's deque.
2. Evict every event left of the window: while the timestamp at the front of `_order` is below
   `threshold = T - window + 1`, pop it, and pop its chat's deque too. The left edge itself is still inside, so a
   15-minute window is `[T - 14, T]`.
3. A chat whose deque becomes empty is deleted from `_per_key`.

**Why the front of `_order` is also the front of its chat's deque.** Both are appended in the same order, and only
this loop pops them. Every earlier event of the same chat came earlier in `_order` and has already been popped,
together with its entry in the chat's deque, so the event at the front of `_order` is the oldest one left in its
chat's deque.

**Why the delete in step 3 is the whole memory guarantee.** After the loop, every deque in `_per_key` is non-empty
and holds only timestamps in the window, so `_per_key` has exactly the chats with an event in the window. Without
the delete, every chat ever seen would keep an empty deque.

**`recent_count`** returns the length of the chat's deque, or 0 if it has none. It evicts nothing: `T` changes only
in `record_event`, so the window moves only there. The example, with keys written by their `chat_id`:

```text
record_event     T    threshold   evicted from _order   _per_key after the call
alice, a1, 1     1    -13                               a1: [1]
alice, a1, 1     1    -13                               a1: [1, 1]
alice, a2, 3     3    -11                               a1: [1, 1], a2: [3]
alice, a1, 17    17   3           (1, a1), (1, a1)      a1: [17], a2: [3]
alice, a1, 18    18   4           (3, a2)               a1: [17, 18]
```

At 18 the event at 3 leaves the window, `a2`'s deque becomes empty and `a2` is deleted, so `recent_count` returns 0
for it.

```python
from collections import deque


class RecentEventCounter:
    # we keep one global FIFO of every event, plus one deque of timestamps per chat
    # both are in timestamp order, so an event evicted from the global front is also at the front of its chat's deque
    def __init__(self, window: int):
        self.window = window
        self._max_ts = float('-inf')  # T: the largest timestamp recorded so far
        self._order = deque()  # (timestamp, key), in arrival order == timestamp order here
        self._per_key = {}  # key -> deque of timestamps, only while one is still in the window

    def record_event(self, user_id: str, chat_id: str, timestamp: int) -> None:
        """Records an event for (user_id, chat_id) at timestamp, evicting expired events and empty chats."""
        key = (user_id, chat_id)  # warning: chat_id is unique only within a user
        self._max_ts = max(self._max_ts, timestamp)
        self._order.append((timestamp, key))
        self._per_key.setdefault(key, deque()).append(timestamp)
        # then we evict every event left of the window [T - window + 1, T]
        threshold = self._max_ts - self.window + 1  # warning: window = 15 is [T - 14, T], 15 minutes, not [T - 15, T]
        while self._order and self._order[0][0] < threshold:  # the left edge itself is still inside
            _, old_key = self._order.popleft()
            timestamps = self._per_key[old_key]
            timestamps.popleft()  # always the front of this key's own deque too, both share one order
            if not timestamps:
                del self._per_key[old_key]  # warning: this delete is the whole memory guarantee, skip it and it leaks

    def recent_count(self, user_id: str, chat_id: str) -> int:
        return len(self._per_key.get((user_id, chat_id), ()))
```

Every event enters `_order` once and leaves at most once, so `record_event` is amortized O(1);
`recent_count` is a dict lookup plus `len` of a `deque` (O(1) in Python, not a scan).

### Part 2

**The idea.** A chat is active exactly while its latest `react` is in the window and no `end_chat` has been
recorded after it. So for each active chat we keep the timestamp of its latest `react`, and let that `react` expire
the way Part 1's events do. An `end_chat` needs no scheduling: events arrive in order, so it comes after every
`react` recorded so far and ends the chat at once. Queries are per user, so a count of active chats per user moves
by one whenever a chat starts or stops being active.

**State.**

- `_last_react` maps `(user_id, chat_id)` to the timestamp of the chat's latest `react`, and holds a key exactly
  while the chat is active.
- `_react_queue` is Part 1's FIFO, for `react` events only: `(timestamp, user_id, chat_id)` in arrival order.
- `_active_count` maps a user to the number of their active chats. `bump` adds to a count and deletes it when it
  reaches 0, so a user without active chats has no entry.
- `_message_queue` and `_message_count` do the same for messages: a FIFO of `(timestamp, user_id)` and a count per
  user, also kept by `bump`.

**`record`** first applies the event:

- a `message` joins `_message_queue` and bumps its user's message count; it never touches the chat state;
- a `react` of a chat not in `_last_react` activates it and bumps its user's active count, and every `react` sets
  `_last_react[key]` to its timestamp and joins `_react_queue`;
- an `end_chat` removes the chat from `_last_react`, lowering its user's active count, if it was there.

Then it evicts every queued event left of the window `[T - window + 1, T]`, as in Part 1. A popped message lowers
its user's message count. A popped `react` deactivates its chat only if `_last_react` still holds this very
timestamp for it. Otherwise the entry is *stale* and is skipped: a later `react` of the chat has replaced it and is
still queued, or an `end_chat` has deactivated the chat already. The last two records of the example show both
kinds:

```text
record(bruno, b1, react, 17)    T = 17, the window is [3, 17]
    pop react (0, alice, a1)    stale: a1 was ended at 3 and is not in _last_react
    pop react (2, alice, a2)    stale: _last_react[(alice, a2)] is 5, from a later react
    _active_count: alice 1, bruno 1    _message_count: alice 2 (the messages at 3 and 4 are inside)
record(bruno, b2, react, 20)    T = 20, the window is [6, 20]
    pop react (5, alice, a2)    current: a2 is deactivated, alice's active count drops to 0 and is deleted
    pop message (3, alice)      alice's message count drops to 1
    pop message (4, alice)      alice's message count drops to 0 and is deleted
    _active_count: bruno 2      _message_count: empty
```

**Memory and time.** Every queued entry, stale or not, has a timestamp in the window, and `bump` leaves no per-user
entry at 0, so the state meets the memory rule. Every event enters a queue once and leaves it at most once, so
`record` is amortized O(1), and both queries are one dict lookup.

```python
def bump(counts: dict, user_id: str, delta: int) -> None:
    """Adds delta to counts[user_id], deleting the key if the count reaches 0."""
    counts[user_id] = counts.get(user_id, 0) + delta
    if counts[user_id] == 0:
        del counts[user_id]  # warning: the invariant Part 2 asks for, no per-user entry at 0


class SessionActivityTracker:
    # we schedule only reacts for eviction, an end_chat takes effect at once
    # a chat is active iff its key is in _last_react, and _active_count moves by one whenever that flips
    # a message only moves _message_count, and leaves _message_queue when its timestamp leaves the window
    def __init__(self, window: int):
        self.window = window
        self._max_ts = float('-inf')
        self._last_react = {}  # (user_id, chat_id) -> timestamp, present iff currently active
        self._react_queue = deque()  # (timestamp, user_id, chat_id), in arrival order
        self._active_count = {}  # user_id -> number of active chats, absent means 0
        self._message_queue = deque()  # (timestamp, user_id), in arrival order
        self._message_count = {}  # user_id -> number of messages in the window, absent means 0

    def record(self, user_id: str, chat_id: str, event_type: str, timestamp: int) -> None:
        """Records an in-order react, end_chat, or message event for (user_id, chat_id) at timestamp,
        updating per-user active and message counts and evicting expired entries."""
        self._max_ts = max(self._max_ts, timestamp)
        key = (user_id, chat_id)
        # first we apply the event itself
        if event_type == 'message':
            self._message_queue.append((timestamp, user_id))
            bump(self._message_count, user_id, 1)
        elif event_type == 'react':
            if key not in self._last_react:  # warning: only a *new* activation bumps the count
                bump(self._active_count, user_id, 1)
            self._last_react[key] = timestamp
            self._react_queue.append((timestamp, user_id, chat_id))
        else:  # 'end_chat'
            # warning: in order, an end_chat always supersedes a react already recorded for this key
            if self._last_react.pop(key, None) is not None:
                bump(self._active_count, user_id, -1)
        # then the events left of the window [T - window + 1, T] expire
        threshold = self._max_ts - self.window + 1
        while self._react_queue and self._react_queue[0][0] < threshold:
            ts, old_user, old_chat = self._react_queue.popleft()
            old_key = (old_user, old_chat)
            if self._last_react.get(old_key) == ts:  # warning: else stale, a later react or end_chat replaced it
                del self._last_react[old_key]
                bump(self._active_count, old_user, -1)
        while self._message_queue and self._message_queue[0][0] < threshold:
            _, old_user = self._message_queue.popleft()
            bump(self._message_count, old_user, -1)

    def active_sessions(self, user_id: str) -> int:
        return self._active_count.get(user_id, 0)

    def message_count(self, user_id: str) -> int:
        return self._message_count.get(user_id, 0)
```

### Part 3

**The idea.** In call order an `end_chat` can now be followed by a late `react` whose own `timestamp` is *earlier*,
so Part 2's rule, that the event recorded last wins, no longer holds. Rule 2 decides by timestamps instead, so we
keep two running maxima per chat, `last_react` and `last_end`. A maximum does not depend on the order in which its
values arrive, so neither does the state. A chat is *react-dominant* when `last_end <= last_react`
(`react_dominant` in the code; a tie goes to `react`) and *end-dominant* otherwise, and it is active iff it is
react-dominant and `last_react` is inside the window.

**The clock.** `_clock` carries rule 3's bound $C$, the largest `now` or `timestamp` seen so far. Rule 1 makes
every recorded `timestamp` a lower bound on the real clock, so `record` moves `_clock` forward just as the queries
do; that is what bounds the state through a long run of `record` calls with no query in between. A `record` with
`timestamp <= _clock - window` is dropped at once, as rule 3 allows.

**When a chat can be forgotten.** Let `M = max(last_react, last_end)`, the chat's most recent known timestamp. Once
`M + window <= _clock`, `M` has left the window `[C - window + 1, C]`, and the chat's entry can be dropped:

- the chat is not active, since `last_react <= M` is outside the window too, and $C$ never decreases;
- every `record` accepted from then on carries a `timestamp` of at least `_clock - window + 1`, above both old
  maxima, so the new event is the maximum of its type on its own, and the old maximum of the other type, being
  below every timestamp still to come, never decides a comparison again.

So dropping the entry changes no answer, and it is exactly what the memory rule asks for.

**One heap for both jobs.** Every `record` of a chat pushes `(forget_at, user_id, chat_id, last_react, last_end)`
with `forget_at = M + window`, the first value of $C$ at which the chat can be forgotten. `_advance` pops every
entry with `forget_at <= _clock`. For a react-dominant chat `M` is `last_react`, so `forget_at` is also the moment
its `react` leaves the window: the pop deactivates the chat and drops it. For an end-dominant chat, which is not
active anyway, the pop only drops it.

**Stale heap entries.** A later `record` of the chat pushes a new entry and leaves the old one in the heap. Each
entry carries the `(last_react, last_end)` it was pushed with, so a pop that finds other maxima in `_chat`, or no
entry at all, skips it as stale. `_chat` also stores `counted`, whether the chat is in `_active_count`: a `record`
that changes `react_dominant` flips it and moves the count by one, and when the current entry is popped, a counted
chat leaves the count before its entry is deleted.

**Messages** need no chat state at all: a message is counted for its user in `_message_count` and forgotten once
its own timestamp is at most `_clock - window`, which a second min-heap, `_messages`, of `(timestamp, user_id)`
finds.

The chat events of the example (every call is for alice), with a1's entry in `_chat` as
`(last_react, last_end, counted)` and the `forget_at` each `record` pushes:

```text
record(a1, react, 20)      a1: (20, -inf, True)    push 35
active_sessions(20) -> 1
record(a1, end_chat, 18)   a1: (20, 18, True)      push 35    the react still dominates: no effect
active_sessions(21) -> 1
record(a1, end_chat, 22)   a1: (20, 22, False)     push 37    alice's active count drops to 0
active_sessions(22) -> 0
record(a1, react, 21)      a1: (21, 22, False)     push 37    the end_chat still dominates
active_sessions(23) -> 0
record(a1, react, 24)      a1: (24, 22, True)      push 39    alice's active count is 1 again
active_sessions(24) -> 1
record(a2, react, 9)       9 <= 24 - 15: dropped
```

After the example the heap holds five entries for a1, and only the last one, with `forget_at` 39, matches `_chat`:

```text
active_sessions(35) -> 1   pops the two entries with forget_at 35: both stale
active_sessions(37) -> 1   pops the two entries with forget_at 37: both stale
active_sessions(39) -> 0   pops the entry with forget_at 39: current, a1 is deactivated and dropped
```

```python
import heapq

NEG_INF = float('-inf')


class OutOfOrderSessionTracker:
    # we keep two running maxima per chat, last_react and last_end, so the arrival order does not matter
    # active iff last_react >= now - window + 1 and last_end <= last_react
    # a chat can be forgotten once max(last_react, last_end) + window <= C
    # one min-heap keyed by that forget_at time evicts both: a counted chat is deactivated, any chat is dropped
    # a message is only counted, and a second min-heap forgets it once its timestamp is at most C - window
    def __init__(self, window: int):
        self.window = window
        self._clock = NEG_INF  # C: the largest `now` or `timestamp` seen so far
        self._chat = {}  # (user_id, chat_id) -> (last_react, last_end, counted)
        self._active_count = {}  # user_id -> number of active chats, absent means 0
        self._heap = []  # (forget_at, user_id, chat_id, last_react, last_end), may go stale
        self._messages = []  # min-heap of (timestamp, user_id), one entry per message in the window
        self._message_count = {}  # user_id -> number of messages in the window, absent means 0

    def record(self, user_id: str, chat_id: str, event_type: str, timestamp: int) -> None:
        """Records a possibly out-of-order event at timestamp, ignoring stale ones (<= _clock - window);
        updates chat/message state and counts, schedules eviction, and advances _clock."""
        if timestamp <= self._clock - self.window:
            return  # warning: rule 3, drop it before it costs a heap push
        if event_type == 'message':
            heapq.heappush(self._messages, (timestamp, user_id))
            bump(self._message_count, user_id, 1)
            self._advance(timestamp)
            return
        key = (user_id, chat_id)
        last_react, last_end, counted = self._chat.get(key, (NEG_INF, NEG_INF, False))
        # first we update the running maxima
        if event_type == 'react':
            last_react = max(last_react, timestamp)
        else:  # 'end_chat'
            last_end = max(last_end, timestamp)
        # warning: ties go to react, and unlike Part 2 on the two timestamps alone, never on the order they arrived in
        react_dominant = last_end <= last_react
        if react_dominant != counted:
            counted = react_dominant
            bump(self._active_count, user_id, 1 if counted else -1)
        self._chat[key] = (last_react, last_end, counted)
        # then we schedule when the chat can be forgotten: the first minute its last timestamp is out of the window
        forget_at = (last_react if react_dominant else last_end) + self.window
        heapq.heappush(self._heap, (forget_at, user_id, chat_id, last_react, last_end))
        self._advance(timestamp)  # warning: ingest evicts too, without this a query-free stream leaks

    def _advance(self, t):
        """Advances _clock to at least t, evicting expired chats and messages and updating their counts."""
        self._clock = max(self._clock, t)
        while self._heap and self._heap[0][0] <= self._clock:  # warning: '<=', at now = last + window it is out
            _, user_id, chat_id, last_react, last_end = heapq.heappop(self._heap)
            key = (user_id, chat_id)
            current = self._chat.get(key)
            if current is None or current[:2] != (last_react, last_end):
                continue  # stale: a later record() already replaced this
            if current[2]:  # was still counted, its react just aged out
                bump(self._active_count, user_id, -1)
            del self._chat[key]  # safe either way, per the derivation above
        while self._messages and self._messages[0][0] <= self._clock - self.window:
            _, user_id = heapq.heappop(self._messages)
            bump(self._message_count, user_id, -1)

    def active_sessions(self, user_id: str, now: int) -> int:
        self._advance(now)
        return self._active_count.get(user_id, 0)

    def message_count(self, user_id: str, now: int) -> int:
        self._advance(now)
        return self._message_count.get(user_id, 0)
```

Every `record` pushes one heap entry and every entry is popped at most once, stale or not, so both
`record` and eviction are amortized $O(\log n)$; `active_sessions` and `message_count` add one dict lookup.

### Part 4

1. Partition by `user_id`: Part 3's tracker runs unchanged on each machine, with no cross-machine
   coordination.
2. The upstream system must promise a *watermark* — how late an event may still arrive once `now` has
   passed a point; anything later is exactly rule 3's case, dropped, with no special-casing.
3. A hot `user_id` needs a second split by `chat_id`; a query for that user fans out and sums the
   partial counts.
4. State older than `window` is already forgotten, so a crashed machine only replays the last `window`
   of its partition's log — no snapshotting.

### Follow-ups

- Forgetting to delete a key whose count reaches zero passes every functional test and still breaks the
  memory rule; it is the first thing to check after Part 1 works.

- Since timestamps are whole minutes and `window` is fixed, Part 3's heaps can become a ring of `window`
  per-minute buckets (minute `t` in slot `t % window`), back to O(1) per call.
- The watermark is a promise from delivery, not something Part 3 checks; a caller passing a `now` below
  `_clock` is silently answered as of `_clock` instead — worth one assertion.

<details>
<summary>Checks (runnable)</summary>

```python
import random


# --- the statement's own examples ---
c = RecentEventCounter(window=15)
c.record_event('alice', 'a1', 1)
c.record_event('alice', 'a1', 1)
assert c.recent_count('alice', 'a1') == 2
c.record_event('alice', 'a2', 3)
assert (c.recent_count('alice', 'a1'), c.recent_count('alice', 'a2')) == (2, 1)
c.record_event('alice', 'a1', 17)
assert (c.recent_count('alice', 'a1'), c.recent_count('alice', 'a2')) == (1, 1)   # 3 == T - 14 is still inside
c.record_event('alice', 'a1', 18)
assert (c.recent_count('alice', 'a1'), c.recent_count('alice', 'a2')) == (2, 0)

s = SessionActivityTracker(window=15)
s.record('alice', 'a1', 'react', 0); assert s.active_sessions('alice') == 1
s.record('alice', 'a2', 'react', 2); assert s.active_sessions('alice') == 2
s.record('alice', 'a2', 'message', 3); assert s.active_sessions('alice') == 2
s.record('alice', 'a1', 'end_chat', 3); assert s.active_sessions('alice') == 1
s.record('alice', 'a1', 'message', 4); assert (s.message_count('alice'), s.active_sessions('alice')) == (2, 1)
s.record('alice', 'a2', 'react', 5)
s.record('bruno', 'b1', 'react', 17); assert (s.active_sessions('alice'), s.message_count('alice')) == (1, 2)
s.record('bruno', 'b2', 'react', 20)
assert s.active_sessions('alice') == 0 and s.message_count('alice') == 0
assert 'alice' not in s._active_count and 'alice' not in s._message_count

o = OutOfOrderSessionTracker(window=15)
o.record('alice', 'a1', 'react', 20); assert o.active_sessions('alice', 20) == 1
o.record('alice', 'a1', 'end_chat', 18); assert o.active_sessions('alice', 21) == 1
o.record('alice', 'a1', 'end_chat', 22)
assert o.active_sessions('alice', 22) == 0 and 'alice' not in o._active_count
o.record('alice', 'a1', 'react', 21); assert o.active_sessions('alice', 23) == 0
o.record('alice', 'a1', 'react', 24); assert o.active_sessions('alice', 24) == 1
o.record('alice', 'a2', 'react', 9); assert o.active_sessions('alice', 24) == 1
o.record('alice', 'a1', 'message', 10); assert o.message_count('alice', 24) == 1
o.record('alice', 'a1', 'message', 9); assert o.message_count('alice', 24) == 1
assert o.message_count('alice', 25) == 0 and 'alice' not in o._message_count
assert o.active_sessions('alice', 99) == 0 and not o._active_count and not o._chat and not o._messages

# --- the tie rule, both ways, for Part 2 (order-dependent) and Part 3 (order-independent) ---
t = SessionActivityTracker(window=100)
t.record('alice', 'a1', 'react', 5); t.record('alice', 'a1', 'end_chat', 5)
assert t.active_sessions('alice') == 0 and not t._active_count   # later call at the same ts wins
t = SessionActivityTracker(window=100)
t.record('alice', 'a1', 'end_chat', 5); t.record('alice', 'a1', 'react', 5)
assert t.active_sessions('alice') == 1                          # ... either way round

tr_a, tr_b = OutOfOrderSessionTracker(window=100), OutOfOrderSessionTracker(window=100)
tr_a.record('alice', 'a1', 'end_chat', 5); tr_a.record('alice', 'a1', 'react', 5)
tr_b.record('alice', 'a1', 'react', 5); tr_b.record('alice', 'a1', 'end_chat', 5)
assert tr_a.active_sessions('alice', 5) == tr_b.active_sessions('alice', 5) == 1   # order no longer matters


# --- independent references: no deque/heap, no shared helper, a full scan on every query ---
def brute_recent_count(events, user_id, chat_id, window):
    if not events:
        return 0
    T = max(ts for _, _, ts in events)
    return sum(1 for uid, cid, ts in events if uid == user_id and cid == chat_id and T - window < ts <= T)


def brute_active_sessions_inorder(events, user_id, window):
    # events fed in call order == timestamp order (Part 2's assumption); ties broken by call order.
    if not events:
        return 0
    T = max(ts for _, _, _, ts in events)
    threshold = T - window + 1
    last_event = {}                      # chat_id -> (event_type, ts) of THIS user's chronologically last react/end_chat
    for uid, cid, et, ts in events:
        if uid == user_id and et != 'message':
            last_event[cid] = (et, ts)   # overwritten in call order, so it ends up as the true last one
    return sum(1 for et, ts in last_event.values() if et == 'react' and ts >= threshold)


def brute_message_count_inorder(events, user_id, window):
    if not events:
        return 0
    T = max(ts for _, _, _, ts in events)
    return sum(1 for uid, _, et, ts in events if uid == user_id and et == 'message' and T - window < ts <= T)


def brute_active_sessions_asof(events, user_id, window, now):
    # events fed in ANY order; rule 1 makes `now` at least every timestamp fed so far.
    threshold = now - window + 1
    chats = {}
    for uid, cid, et, ts in events:
        if uid != user_id or et == 'message':
            continue
        lp, lc = chats.get(cid, (None, None))
        if et == 'react':
            lp = ts if lp is None else max(lp, ts)
        else:
            lc = ts if lc is None else max(lc, ts)
        chats[cid] = (lp, lc)
    return sum(1 for lp, lc in chats.values() if lp is not None and lp >= threshold and (lc is None or lc <= lp))


def brute_message_count_asof(events, user_id, window, now):
    return sum(1 for uid, _, et, ts in events if uid == user_id and et == 'message' and now - window < ts <= now)


# --- Part 1: random cross-check, in-order arrival ---
nonzero1 = aged_out1 = 0
for seed in range(400):
    rng = random.Random(seed)
    window = rng.choice([1, 2, 5, 10])
    users, chats = [f'k{i}' for i in range(rng.randint(1, 3))], [f's{i}' for i in range(rng.randint(1, 3))]
    counter, fed, ts = RecentEventCounter(window), [], 0
    for _ in range(rng.randint(1, 40)):
        ts += rng.randint(0, 3)
        uid, cid = rng.choice(users), rng.choice(chats)
        counter.record_event(uid, cid, ts)
        fed.append((uid, cid, ts))
        for u in users:
            for c_ in chats:
                got = counter.recent_count(u, c_)
                assert got == brute_recent_count(fed, u, c_, window), (seed, u, c_, fed)
                nonzero1 += got > 0
                aged_out1 += got == 0 and any(x[:2] == (u, c_) for x in fed)
assert nonzero1 > 5000 and aged_out1 > 1000, (nonzero1, aged_out1)   # full and fully-aged windows both seen

# --- Part 2: random cross-check, in-order arrival ---
seen2 = seen2_messages = 0
for seed in range(400):
    rng = random.Random(1000 + seed)
    window = rng.choice([1, 2, 4, 8])
    users, chats = [f'k{i}' for i in range(rng.randint(1, 3))], [f's{i}' for i in range(rng.randint(1, 4))]
    tracker, fed, ts = SessionActivityTracker(window), [], 0
    for _ in range(rng.randint(1, 30)):
        ts += rng.randint(0, 3)
        uid, cid, et = rng.choice(users), rng.choice(chats), rng.choice(['react', 'react', 'end_chat', 'message'])
        tracker.record(uid, cid, et, ts)
        fed.append((uid, cid, et, ts))
        for u in users:
            got, exp = tracker.active_sessions(u), brute_active_sessions_inorder(fed, u, window)
            assert got == exp, (seed, u, got, exp, fed)
            seen2 += got > 0
            got, exp = tracker.message_count(u), brute_message_count_inorder(fed, u, window)
            assert got == exp, (seed, u, got, exp, fed)
            seen2_messages += got > 0
assert seen2 > 500 and seen2_messages > 500, (seen2, seen2_messages)   # coverage: not all zeros

# --- Part 3: random cross-check, arbitrary arrival order, against a query-time full replay ---
late_events, expired_to_zero, message_hits = 0, 0, 0
for seed in range(600):
    rng = random.Random(2000 + seed)
    window = rng.choice([1, 2, 4, 8])
    users, chats = [f'k{i}' for i in range(rng.randint(1, 3))], [f's{i}' for i in range(rng.randint(1, 3))]
    tracker, fed, now_high = OutOfOrderSessionTracker(window), [], 0
    for _ in range(rng.randint(1, 25)):
        if rng.random() < 0.7:
            ts = max(0, now_high - rng.randint(0, window + 3))     # behind now_high: out of order
            if ts <= now_high - window:
                late_events += 1
            uid, cid, et = rng.choice(users), rng.choice(chats), rng.choice(['react', 'end_chat', 'message'])
            tracker.record(uid, cid, et, ts)
            fed.append((uid, cid, et, ts))
        else:
            now_high += rng.randint(0, 3)
            for u in users:
                got = tracker.active_sessions(u, now_high)
                exp = brute_active_sessions_asof(fed, u, window, now_high)
                assert got == exp, (seed, u, now_high, got, exp, fed)
                expired_to_zero += got == 0
                got = tracker.message_count(u, now_high)
                exp = brute_message_count_asof(fed, u, window, now_high)
                assert got == exp, ('messages', seed, u, now_high, got, exp, fed)
                message_hits += got > 0
    now_high += window + 2
    for u in users:
        got = tracker.active_sessions(u, now_high)
        exp = brute_active_sessions_asof(fed, u, window, now_high)
        assert got == exp, ('final', seed, u, now_high, got, exp, fed)
        expired_to_zero += got == 0
        assert tracker.message_count(u, now_high) == brute_message_count_asof(fed, u, window, now_high), ('final', seed, u)
assert late_events > 300 and expired_to_zero > 300 and message_hits > 300, (late_events, expired_to_zero, message_hits)

# Order independence and the arrival-driven clock at once: the same record() calls in five permutations,
# each fed with no query in between, must agree with each other and with the replay.
spans = 0
for seed in range(300):
    rng = random.Random(9000 + seed)
    window = rng.choice([1, 2, 4, 8])
    users = ['kx', 'ky']
    records = [(rng.choice(users), rng.choice(['s0', 's1']), rng.choice(['react', 'end_chat', 'message']), rng.randint(0, 25))
               for _ in range(rng.randint(2, 12))]
    now = max(r[3] for r in records)
    spans += now - min(r[3] for r in records) > window
    expected = tuple((brute_active_sessions_asof(records, u, window, now), brute_message_count_asof(records, u, window, now))
                     for u in users)
    for _ in range(5):
        perm = records[:]
        rng.shuffle(perm)
        tr = OutOfOrderSessionTracker(window)
        for r in perm:
            tr.record(*r)
        assert tuple((tr.active_sessions(u, now), tr.message_count(u, now)) for u in users) == expected, (seed, records, perm)
assert spans > 150, spans   # coverage: the span often exceeds the window, so stale drops happen

# --- memory: 100,000 keys seen once and never again, under four arrival patterns ---
window, n = 100, 100_000
counter = RecentEventCounter(window)
for i in range(n):
    counter.record_event(f'k{i}', 'only', i)
assert len(counter._per_key) == window and len(counter._order) == window, len(counter._per_key)   # [T - 99, T]

tracker = SessionActivityTracker(window)
for i in range(n):
    tracker.record(f'k{i}', 'only', 'react', i)
assert max(len(tracker._last_react), len(tracker._active_count), len(tracker._react_queue)) <= window

# the same for messages, which have queues and counters of their own
tracker = SessionActivityTracker(window)
for i in range(n):
    tracker.record(f'k{i}', 'only', 'message', i)
assert max(len(tracker._message_count), len(tracker._message_queue)) <= window

# shuffled arrival and not one query: ingest alone has to keep the state bounded
tracker = OutOfOrderSessionTracker(window)
order = list(range(n))
random.Random(42).shuffle(order)
for ts in order:
    tracker.record(f'k{ts}', 'only', 'react', ts)
assert len(tracker._chat) <= window and len(tracker._heap) <= window, len(tracker._heap)
tracker = OutOfOrderSessionTracker(window)
for ts in order:
    tracker.record(f'k{ts}', 'only', 'message', ts)
assert max(len(tracker._message_count), len(tracker._messages)) <= window

# one key reacted to 100,000 times: no live heap entry per event either
tracker = OutOfOrderSessionTracker(window)
for ts in range(n):
    tracker.record('hot', 'only', 'react', ts)
assert len(tracker._chat) == 1 and len(tracker._heap) <= window, len(tracker._heap)

# identical timestamps: all 100,000 keys really are inside the window, so holding them is correct,
# and the first minute past the window, 7 + window, has to drop every one
tracker = OutOfOrderSessionTracker(window)
for i in range(n):
    tracker.record(f'k{i}', 'only', 'react', 7)
assert len(tracker._chat) == n and tracker.active_sessions('k0', 7 + window - 1) == 1
assert tracker.active_sessions('k0', 7 + window) == 0 and tracker._chat == {}

print("all checks passed")
```

</details>

</details>
