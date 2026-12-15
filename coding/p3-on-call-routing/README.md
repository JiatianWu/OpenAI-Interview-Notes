# On-Call Routing

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★★☆☆☆ | Medium | SWE | intervals, binary-search, heap, simulation | 3 parts | Phone screen |
<!-- meta:end -->

## Problem

Times are integers, minutes on one clock. Teams and *responders* (the people who can be paged) are named by
strings. A team's *rotation* consists of a list `responders` of `n >= 1` distinct names, a *shift length*
`shift >= 1` and an *anchor* time. For every integer `k`, negative ones included, *shift* `k` is the half-open
interval `[anchor + k*shift, anchor + (k+1)*shift)`, and during it `responders[k mod n]` is *on call* for the team,
where `k mod n` lies in `0..n-1`. So `responders[0]` takes the shift that starts at the anchor, the duty passes to
the next name at every shift boundary and wraps around after the last name, and the pattern extends in the same
way to times before the anchor. To *route* an alert for a team at time `t` is to find who is on call for the team
at `t`.

### Part 1 — Rotations

`set_rotation` gives a team a rotation, replacing its earlier one if there is one. It checks the rotation first:
an empty list, a name listed twice or `shift < 1` raises `ValueError` and changes nothing. `route(team, t)` returns
the responder on call for the team at time `t`, for any integer `t`, and raises `KeyError` for a team without a
rotation.

```py
class Rotations:
    def __init__(self) -> None: ...

    def set_rotation(self, team: str, responders: list[str], anchor: int, shift: int) -> None:
        """Gives the team this rotation, replacing any earlier one. Raises ValueError if responders is
        empty or names someone twice, or if shift < 1; nothing changes then."""

    def route(self, team: str, t: int) -> str:
        """The responder on call for the team at time t. Raises KeyError if the team has no rotation."""
```

Example:

```text
r = Rotations()
r.set_rotation("search", ["oak", "elm", "fir"], anchor=100, shift=60)
r.route("search", 100)    # "oak"  -- shift 0 is [100, 160)
r.route("search", 160)    # "elm"  -- a boundary belongs to the shift that starts there
r.route("search", 279)    # "fir"  -- shift 2 is [220, 280)
r.route("search", 280)    # "oak"  -- shift 3 wraps around to responders[0]
r.route("search", 99)     # "fir"  -- shift -1 is [40, 100), and -1 mod 3 = 2
r.route("infra", 0)       # KeyError -- no rotation
r.set_rotation("search", ["oak", "oak"], 0, 60)    # ValueError -- the rotation above stays
```

### Part 2 — Overrides

An *override* `(responder, start, end)` puts `responder` on call for a team during `[start, end)`, in place of
whoever the rotation names; the responder need not be part of the rotation. Overrides may overlap, and at a time
covered by several of them the one added last applies. A team keeps its overrides when `set_rotation` replaces its
rotation. The *timeline* of a team over `[start, end)` lists who is on call as *runs* `(run_start, run_end,
responder)` in time order: the first run starts at `start`, every other run starts where the previous one ends,
the last one ends at `end`, and two consecutive runs have different responders. With `m` overrides on the team,
`route` takes $O(\log m)$ time, and `timeline` takes $O(\log m)$ time plus time proportional to the number of shifts
and overrides that intersect `[start, end)`, not to `end - start`.

```py
class Schedules:
    def __init__(self) -> None: ...

    def set_rotation(self, team: str, responders: list[str], anchor: int, shift: int) -> None:
        """As in Part 1; the team keeps its overrides."""

    def add_override(self, team: str, responder: str, start: int, end: int) -> None:
        """Puts responder on call for the team during [start, end), above the rotation and every earlier
        override. Raises KeyError if the team has no rotation and ValueError if start >= end; nothing
        changes then."""

    def route(self, team: str, t: int) -> str:
        """The responder of the last added override that covers t, else the rotation's responder.
        Raises KeyError if the team has no rotation."""

    def timeline(self, team: str, start: int, end: int) -> list[tuple[int, int, str]]:
        """The runs of the team over [start, end); [] if start >= end. Raises KeyError if the team has
        no rotation."""
```

Example:

```text
s = Schedules()
s.set_rotation("search", ["oak", "elm", "fir"], anchor=0, shift=100)
s.add_override("search", "yew", 50, 120)     # yew covers [50, 120)
s.add_override("search", "ash", 100, 110)    # added later, so ash wins on [100, 110)
s.add_override("search", "elm", 180, 230)    # elm stays on past the end of its own shift
s.route("search", 49)     # "oak"
s.route("search", 105)    # "ash"
s.route("search", 110)    # "yew"
s.route("search", 230)    # "fir"  -- an override does not cover its end
s.timeline("search", 0, 250)
# [(0, 50, "oak"), (50, 100, "yew"), (100, 110, "ash"), (110, 120, "yew"),
#  (120, 230, "elm"), (230, 250, "fir")]    -- elm's shift and elm's override form one run
```

### Part 3 — Escalation

An *alert* is raised for a team and stays open until it is *acknowledged*. A team's *escalation policy* is a
*chain* `[c_0, ..., c_(L-1)]` of team names with a *timeout* `T >= 1`; a team without a policy uses the chain
`[team]`. An alert raised at time `t0` has one *page* per *level* `i` in `0..L-1`, *due* at `t0 + i*T`, which goes
to whoever is on call for team `c_i` at that time. A page is sent unless the alert was acknowledged strictly before
it is due: an acknowledgement at time `a` cancels every page due after `a`, while a page due at `a` itself is still
sent. An alert keeps the policy that was in force when it was raised.

`Pager` reads who is on call from a schedules object, any object with a `route(team, t)` method such as
`Schedules` from Part 2, and keeps a *clock*. `trigger`, `acknowledge` and `advance` take the current time `t`,
which must not be smaller than the `t` of an earlier successful call to any of the three; a smaller `t` raises
`ValueError`. A call that raises changes nothing, the clock included.

```py
class Page(NamedTuple):
    time: int          # the due time
    alert_id: int
    level: int
    responder: str


class Pager:
    def __init__(self, schedules) -> None: ...

    def set_policy(self, team: str, chain: list[str], timeout: int) -> None:
        """Sets the team's escalation policy, replacing any earlier one. Raises ValueError if chain is
        empty or timeout < 1; nothing changes then."""

    def trigger(self, team: str, t: int) -> int:
        """Raises an alert for the team at time t and returns its id: 1 for the first alert, then 2, 3, ...
        Raises KeyError if the schedules have no rotation for a team of the alert's chain."""

    def acknowledge(self, alert_id: int, t: int) -> bool:
        """Acknowledges the alert at time t and returns True; returns False if it was already acknowledged
        (the first acknowledgement counts). Raises KeyError if no alert has this id."""

    def advance(self, t: int) -> list[Page]:
        """Moves the clock to t and returns every sent page due at or before t that no earlier call
        returned, ordered by due time, then alert id. A page's responder is looked up when it is returned."""
```

Example:

```text
s = Schedules()
s.set_rotation("db", ["oak", "elm"], anchor=0, shift=60)     # oak on [0, 60), elm on [60, 120), ...
s.set_rotation("db-lead", ["fir"], anchor=0, shift=1000)
p = Pager(s)
p.set_policy("db", ["db", "db", "db-lead"], timeout=10)
p.trigger("db", 55)          # 1
p.trigger("db", 58)          # 2
p.advance(60)                # [Page(55, 1, 0, "oak"), Page(58, 2, 0, "oak")]
p.acknowledge(2, 68)         # True
p.advance(80)                # [Page(65, 1, 1, "elm"), Page(68, 2, 1, "elm"), Page(75, 1, 2, "fir")]
                             # -- elm took over at 60; the page due at 68 is still sent, the one due at 78 is not
p.acknowledge(2, 81)         # False
p.advance(79)                # ValueError -- the clock is at 81
p.trigger("web", 90)         # KeyError -- "web" has no rotation
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming up front: what an acknowledgement made in the very minute a page is due does (here the page is
still sent), and whether a later level pages whoever is on call when that level is due, as here, or whoever was on
call when the alert was raised.

### Part 1

Shift `k` starts at `anchor + k*shift` and lasts `shift` minutes, so the shift that contains `t` is
`k = floor((t - anchor) / shift)` and the answer is `responders[k mod n]`. Python's `//` and `%` round toward minus
infinity, so a time before the anchor needs no special case. `set_rotation` validates before it stores, so a
rejected call leaves the old rotation in place. `route` takes $O(1)$ time.

```python
class Rotations:
    """Part 1: one rotation per team; the shift that contains t is floor((t - anchor) / shift)."""

    def __init__(self) -> None:
        self._rotations: dict[str, tuple[list[str], int, int]] = {}  # team -> (responders, anchor, shift)

    def set_rotation(self, team: str, responders: list[str], anchor: int, shift: int) -> None:
        """Gives the team this rotation, replacing any earlier one. Raises ValueError if responders is
        empty or names someone twice, or if shift < 1; nothing changes then."""
        if not responders or len(set(responders)) != len(responders) or shift < 1:
            raise ValueError("a rotation needs distinct responders and shift >= 1")
        self._rotations[team] = (list(responders), anchor, shift)  # we copy the list, the caller may reuse it

    def route(self, team: str, t: int) -> str:
        """The responder on call for the team at time t. Raises KeyError if the team has no rotation."""
        responders, anchor, shift = self._rotations[team]  # KeyError for a team without a rotation
        k = (t - anchor) // shift  # warning: floor division; C++ and Java truncate toward 0, wrong for t < anchor
        return responders[k % len(responders)]  # with a positive divisor, Python's % is never negative
```

### Part 2

**The idea.** Overrides can cover one another, but at any time only one of them counts: the last added override
that covers that time. So instead of the raw overrides we store what is left visible once they are stacked up.

**Pieces.** Think of each override as a strip of paper laid down in the order the overrides were added, later strips
on top. Looking from above, at each time you see the top strip, the last added override that covers that time. The
visible parts are disjoint intervals, the *pieces*, each carrying the responder of its override. A later override
can cut an earlier one into several pieces or hide it completely. In the example, the pieces after each add are:

```text
add yew [50, 120)   ->  [50, 120) yew
add ash [100, 110)  ->  [50, 100) yew, [100, 110) ash, [110, 120) yew
add elm [180, 230)  ->  [50, 100) yew, [100, 110) ash, [110, 120) yew, [180, 230) elm
```

**Why the ends are sorted too.** The pieces are kept in a list sorted by start. Since they are disjoint, a piece
that starts earlier ends before the next one starts, so their ends are in ascending order as well, and we can bisect
on them.

**`route(t)`.** A piece that ends at or before `t` lies entirely to the left of `t` and cannot cover it, so the only
candidate is the first piece that ends after `t`; one `bisect_right` on the ends finds it in $O(\log m)$ time. If
that piece starts at or before `t`, `t` is inside it and we return its responder. If it starts after `t`, or there
is no such piece, `t` falls in a gap between pieces, no override covers it, and we fall back to the rotation.

**`add_override(s, e)`.** The new override is the last added, so on `[s, e)` it beats everything, and we lay it on
top of the pieces:

1. Find the pieces that overlap `[s, e)`. Pieces that end at or before `s` lie to the left, so the overlap starts
   at the first piece that ends after `s` (index `lo`, found by bisection) and goes on while the pieces start before
   `e` (up to index `hi`). The overlapping pieces are the contiguous run `pieces[lo:hi]`.
2. The run may stick out of `[s, e)` at both ends: its first piece may start before `s`, and we keep its part
   before `s`; its last piece may end after `e`, and we keep its part after `e`. Everything in between is covered by
   the new override and dropped.
3. Replace `pieces[lo:hi]` with the left remainder, the new piece `[s, e)` and the right remainder. Adding ash
   `[100, 110)` in the example overlaps only `[50, 120) yew`, which sticks out on both sides, so it becomes
   `[50, 100) yew`, `[100, 110) ash` and `[110, 120) yew`.

**Cost of an add.** An add creates at most three pieces, and the pieces it covers are deleted for good. Each piece
is created once and deleted at most once, and `m` adds create at most `3m` pieces, so the loop over the overlapping
pieces takes $O(m)$ steps over all adds together, amortised $O(1)$ per add; an add also raises the number of pieces
by at most two, so there are fewer than `2m` of them. What remains is the splice `pieces[lo:hi] = new`, which shifts
the rest of the list: up to $O(m)$ references, but in one memory move. A balanced search tree would bring it to
$O(\log m)$.

**`set_rotation`** replaces only the rotation; `setdefault` leaves the list of pieces alone, so the overrides stay in
force under the new rotation.

**`timeline(start, end)`.** Walk a time `t` from `start` to `end`, with an index `j` on the first piece that ends
after `t` (one bisection at the start). At each step:

- if piece `j` has started (it starts at or before `t`), `t` is inside it: emit up to the piece's end or `end`,
  whichever comes first, and move `j` on;
- otherwise `t` is in a gap: ask the rotation who is on call at `t` and when that shift ends, and emit up to the end
  of the shift, the start of the next piece or `end`, whichever comes first;
- if the new run has the same responder as the previous one, extend the previous run instead, since consecutive
  runs must have different responders.

The example over `[0, 250)`:

```text
t = 0    gap: the rotation has oak until 100, the next piece starts at 50    ->  (0, 50, "oak")
t = 50   piece [50, 100) yew                                               ->  (50, 100, "yew")
t = 100  piece [100, 110) ash                                              ->  (100, 110, "ash")
t = 110  piece [110, 120) yew                                              ->  (110, 120, "yew")
t = 120  gap: the rotation has elm until 200, the next piece starts at 180  ->  (120, 180, "elm")
t = 180  piece [180, 230) elm, the same responder, so the last run grows    ->  (120, 230, "elm")
t = 230  gap: the rotation has fir until 300, and no piece is left          ->  (230, 250, "fir")
```

**Cost of a timeline.** Every step ends at a piece boundary, a shift boundary or `end`, so the number of steps is
proportional to the number of pieces and shifts that intersect `[start, end)`. Every piece boundary is an endpoint
of some override, so if `k` overrides intersect `[start, end)`, at most `2k + 1` pieces do. With the bisection at the
start, `timeline` takes $O(\log m)$ time plus time proportional to the shifts and overrides that intersect
`[start, end)`, not to `end - start`.

```python
import bisect


class Schedules:
    """Part 2: rotations plus overrides; the visible parts of a team's overrides are kept as sorted pieces."""
    # at each time only the last added override that covers it is visible, so the visible parts are disjoint;
    # sorted by start, their ends ascend too, and t lies in the first piece ending after t, if that one starts by t

    def __init__(self) -> None:
        self._rotations: dict[str, tuple[list[str], int, int]] = {}  # team -> (responders, anchor, shift)
        self._pieces: dict[str, list[tuple[int, int, str]]] = {}  # team -> [(start, end, responder)], by start

    def set_rotation(self, team: str, responders: list[str], anchor: int, shift: int) -> None:
        """Sets or replaces the team's rotation while keeping its overrides. Raises ValueError without
        changing state if responders is empty or has duplicates, or if shift < 1."""
        if not responders or len(set(responders)) != len(responders) or shift < 1:
            raise ValueError("a rotation needs distinct responders and shift >= 1")
        self._rotations[team] = (list(responders), anchor, shift)
        self._pieces.setdefault(team, [])  # warning: setdefault, not =: a new rotation keeps the overrides

    def _rotation_at(self, team: str, t: int) -> tuple[str, int]:
        """The responder the rotation puts on call at t, and the end of that shift."""
        responders, anchor, shift = self._rotations[team]
        k = (t - anchor) // shift
        return responders[k % len(responders)], anchor + (k + 1) * shift

    def _first_ending_after(self, team: str, t: int) -> int:
        """Index of the first override piece for team ending strictly after t (or len if none)."""
        return bisect.bisect_right(self._pieces[team], t, key=lambda piece: piece[1])

    def add_override(self, team: str, responder: str, start: int, end: int) -> None:
        """Puts responder on call for team during [start, end), above the rotation and earlier overrides.
        Raises KeyError if team has no rotation or ValueError if start >= end; nothing changes then."""
        if team not in self._rotations:
            raise KeyError(team)
        if start >= end:
            raise ValueError("an override needs start < end")
        pieces = self._pieces[team]
        # the pieces that overlap [start, end) are the run lo..hi-1
        lo = hi = self._first_ending_after(team, start)
        while hi < len(pieces) and pieces[hi][0] < end:
            hi += 1
        new = [(start, end, responder)]
        if lo < hi and pieces[lo][0] < start:  # we keep what sticks out on the left
            new.insert(0, (pieces[lo][0], start, pieces[lo][2]))
        if lo < hi and pieces[hi - 1][1] > end:  # and on the right
            new.append((end, pieces[hi - 1][1], pieces[hi - 1][2]))
        pieces[lo:hi] = new

    def route(self, team: str, t: int) -> str:
        """The responder of the last added override that covers t, else the rotation's responder.
        Raises KeyError if the team has no rotation."""
        if team not in self._rotations:
            raise KeyError(team)
        pieces = self._pieces[team]
        j = self._first_ending_after(team, t)
        if j < len(pieces) and pieces[j][0] <= t:  # warning: the first piece ending after t may start after t
            return pieces[j][2]
        return self._rotation_at(team, t)[0]

    def timeline(self, team: str, start: int, end: int) -> list[tuple[int, int, str]]:
        """Returns maximal (start, end, responder) runs for team over [start, end), or [] if
        start >= end. Raises KeyError if the team has no rotation."""
        if team not in self._rotations:
            raise KeyError(team)
        pieces = self._pieces[team]
        ans = []
        j, t = self._first_ending_after(team, start), start
        while t < end:
            if j < len(pieces) and pieces[j][0] <= t:  # inside a piece: up to its end
                who, run_end = pieces[j][2], min(pieces[j][1], end)
                j += 1
            else:  # in a gap: the rotation, up to the end of the shift or the start of the next piece
                who, shift_end = self._rotation_at(team, t)
                run_end = min(shift_end, end, pieces[j][0] if j < len(pieces) else end)
            if ans and ans[-1][2] == who:  # warning: runs are maximal, so the same responder extends the last run
                ans[-1] = (ans[-1][0], run_end, who)
            else:
                ans.append((t, run_end, who))
            t = run_end
        return ans
```

### Part 3

**One pending page per alert.** Only the next level of an alert can come due, so a heap holds one entry
`(due time, alert id, level)` per alert that still has levels to send. `advance(t)` pops every entry due at or before
`t`. If the alert was acknowledged before the due time, the entry is dropped, and with it every later level, since
nothing pushes them; otherwise the responder is looked up, the page is recorded and the next level is pushed `T`
later. Entries leave the heap in (due time, alert id) order and a pushed level is due after the popped one, so the
result comes out sorted. Each page costs $O(\log P)$ heap time for `P` open alerts, plus one `route`.

**Why a tie goes to the page.** The three calls share one clock. If an acknowledgement at time `a` also cancelled
the page due at `a`, the outcome would depend on the order of two calls made at the same time, because an
`advance(a)` made first would already have returned that page. With "strictly before", every acknowledgement that
can cancel a page due at `d` has a time below `d`, so it was made before any call at time `d` or later, and the page's
fate is settled once the clock reaches `d`.

```python
import heapq
from typing import NamedTuple


class Page(NamedTuple):
    time: int  # the due time
    alert_id: int
    level: int
    responder: str


class Pager:
    """Part 3: an alert climbs its escalation chain, one level per timeout, until it is acknowledged."""
    # the next page of every open alert waits in a heap ordered by (due time, alert id);
    # a level is pushed only when the level before it is sent, so an acknowledged alert needs no cleanup

    def __init__(self, schedules) -> None:
        self.schedules = schedules
        self._policies: dict[str, tuple[list[str], int]] = {}  # team -> (chain, timeout)
        self._alerts: list[tuple[list[str], int]] = []  # alert id - 1 -> (chain, timeout) when raised
        self._acked_at: dict[int, int] = {}  # alert id -> time of its first acknowledgement
        self._due: list[tuple[int, int, int]] = []  # heap of (due time, alert id, level)
        self._now: int | None = None  # the time of the last successful call

    def _check_clock(self, t: int) -> None:
        """Raises ValueError if t is earlier than the clock; does not advance the clock."""
        if self._now is not None and t < self._now:
            raise ValueError(f"time {t} is before the clock ({self._now})")

    def set_policy(self, team: str, chain: list[str], timeout: int) -> None:
        """Sets the team's escalation policy, replacing any earlier one. Raises ValueError if chain is
        empty or timeout < 1; nothing changes then."""
        if not chain or timeout < 1:
            raise ValueError("a policy needs a non-empty chain and timeout >= 1")
        self._policies[team] = (list(chain), timeout)

    def trigger(self, team: str, t: int) -> int:
        """Raises an alert for team at time t and returns its 1-based id. Raises ValueError if t is
        before the clock or KeyError if any chain team has no rotation; nothing changes then."""
        self._check_clock(t)
        chain, timeout = self._policies.get(team, ([team], 1))  # no policy: the team alone, never escalated
        for name in chain:
            self.schedules.route(name, t)  # warning: an unknown team must fail now, not inside a later advance
        self._now = t
        self._alerts.append((chain, timeout))  # the alert keeps this policy even if it is replaced later
        alert_id = len(self._alerts)
        heapq.heappush(self._due, (t, alert_id, 0))
        return alert_id

    def acknowledge(self, alert_id: int, t: int) -> bool:
        """Records the first acknowledgement of alert_id at time t (True if newly acknowledged, else
        False). Raises ValueError if t is before the clock or KeyError if alert_id is unknown."""
        self._check_clock(t)
        if not 1 <= alert_id <= len(self._alerts):
            raise KeyError(alert_id)
        self._now = t
        if alert_id in self._acked_at:
            return False
        self._acked_at[alert_id] = t
        return True

    def advance(self, t: int) -> list[Page]:
        """Advances the clock to t and returns all unsent, uncancelled pages due <= t in (time, alert_id)
        order, resolving responders now. Raises ValueError if t is before the clock."""
        self._check_clock(t)
        self._now = t
        ans = []
        while self._due and self._due[0][0] <= t:
            due, alert_id, level = heapq.heappop(self._due)
            acked_at = self._acked_at.get(alert_id)
            if acked_at is not None and acked_at < due:  # warning: an acknowledgement at the due time is too late
                continue  # this level and every later one are dropped
            chain, timeout = self._alerts[alert_id - 1]
            ans.append(Page(due, alert_id, level, self.schedules.route(chain[level], due)))
            if level + 1 < len(chain):
                heapq.heappush(self._due, (due + timeout, alert_id, level + 1))
        return ans
```

### Follow-ups

- Deduplication: a `trigger` for a team that already has an open alert attaches to that alert instead of paging
  again; open alerts are then looked up by team, or by an explicit deduplication key.
- Repeating the chain: after the last level, start again at level 0 up to `R` times; the heap entry carries the
  round number.
- Deleting an override: painting has thrown away what the deleted override covered, so keep every override and
  find the last added one that covers `t` with an interval tree that returns the largest id among the covering
  intervals, $O(\log m)$ per query and per change.
- Handoffs at a local hour: "09:00 local time" is not a fixed number of minutes apart across a daylight-saving
  change, so shift boundaries come from the calendar (`zoneinfo`) instead of `anchor + k*shift`.

<details>
<summary>Checks (runnable)</summary>

```python
import random


def attempt(fn, *args):
    try:
        return ("ok", fn(*args))
    except (KeyError, ValueError) as exc:
        return ("err", type(exc))


# --- the examples of the statement, and the error cases ---
r = Rotations()
r.set_rotation("search", ["oak", "elm", "fir"], anchor=100, shift=60)
assert [r.route("search", t) for t in (100, 160, 279, 280, 99)] == ["oak", "elm", "fir", "oak", "fir"]
assert attempt(r.route, "infra", 0) == ("err", KeyError)
for args in (([], 0, 60), (["oak", "oak"], 0, 60), (["oak"], 0, 0)):
    assert attempt(r.set_rotation, "search", *args) == ("err", ValueError)
assert r.route("search", 99) == "fir"  # the rejected calls left the rotation alone

s = Schedules()
s.set_rotation("search", ["oak", "elm", "fir"], anchor=0, shift=100)
s.add_override("search", "yew", 50, 120)
s.add_override("search", "ash", 100, 110)
s.add_override("search", "elm", 180, 230)
assert [s.route("search", t) for t in (49, 105, 110, 230)] == ["oak", "ash", "yew", "fir"]
assert s.timeline("search", 0, 250) == [(0, 50, "oak"), (50, 100, "yew"), (100, 110, "ash"),
                                        (110, 120, "yew"), (120, 230, "elm"), (230, 250, "fir")]
assert s.timeline("search", 250, 250) == [] and s.timeline("search", 9, 3) == []
assert attempt(s.add_override, "search", "yew", 5, 5) == ("err", ValueError)
assert attempt(s.add_override, "infra", "yew", 0, 5) == ("err", KeyError)
assert attempt(s.timeline, "infra", 0, 5) == ("err", KeyError)
s.set_rotation("search", ["pine"], anchor=0, shift=7)  # a new rotation under the same overrides
assert s.timeline("search", 0, 250) == [(0, 50, "pine"), (50, 100, "yew"), (100, 110, "ash"), (110, 120, "yew"),
                                        (120, 180, "pine"), (180, 230, "elm"), (230, 250, "pine")]

s = Schedules()
s.set_rotation("db", ["oak", "elm"], anchor=0, shift=60)
s.set_rotation("db-lead", ["fir"], anchor=0, shift=1000)
p = Pager(s)
p.set_policy("db", ["db", "db", "db-lead"], timeout=10)
assert p.trigger("db", 55) == 1 and p.trigger("db", 58) == 2
assert p.advance(60) == [(55, 1, 0, "oak"), (58, 2, 0, "oak")]
assert p.acknowledge(2, 68) is True
assert p.advance(80) == [(65, 1, 1, "elm"), (68, 2, 1, "elm"), (75, 1, 2, "fir")]
assert p.acknowledge(2, 81) is False
assert attempt(p.advance, 79) == ("err", ValueError)
assert attempt(p.trigger, "web", 90) == ("err", KeyError)
assert attempt(p.acknowledge, 3, 90) == ("err", KeyError)
assert attempt(p.set_policy, "db", [], 5) == ("err", ValueError)
assert p.trigger("db-lead", 90) == 3  # the failed trigger used no id; without a policy there is one level
assert p.advance(500) == [(90, 3, 0, "fir")]


# --- models written from the statement alone ---
class ScheduleModel:
    """Shifts walked one at a time from the anchor, overrides scanned from the newest, a timeline minute by minute."""

    def __init__(self):
        self.rotations, self.overrides = {}, {}

    def set_rotation(self, team, responders, anchor, shift):
        if not responders or len(set(responders)) < len(responders) or shift < 1:
            raise ValueError
        self.rotations[team] = (list(responders), anchor, shift)
        self.overrides.setdefault(team, [])

    def add_override(self, team, responder, start, end):
        if team not in self.rotations:
            raise KeyError(team)
        if start >= end:
            raise ValueError
        self.overrides[team].append((responder, start, end))

    def route(self, team, t):
        responders, anchor, shift = self.rotations[team]
        for responder, start, end in reversed(self.overrides[team]):
            if start <= t < end:
                return responder
        k, shift_start = 0, anchor
        while t < shift_start:
            k, shift_start = k - 1, shift_start - shift
        while t >= shift_start + shift:
            k, shift_start = k + 1, shift_start + shift
        return responders[k % len(responders)]

    def timeline(self, team, start, end):
        self.route(team, start)  # KeyError for a team without a rotation
        runs = []
        for t in range(start, end):
            who = self.route(team, t)
            if runs and runs[-1][2] == who:
                runs[-1] = (runs[-1][0], t + 1, who)
            else:
                runs.append((t, t + 1, who))
        return runs


class PagerModel:
    """Every level of every alert checked again at each advance; no heap."""

    def __init__(self, route):
        self.route, self.policies, self.alerts, self.sent, self.now = route, {}, [], set(), None

    def set_policy(self, team, chain, timeout):
        if not chain or timeout < 1:
            raise ValueError
        self.policies[team] = (list(chain), timeout)

    def _check(self, t):
        if self.now is not None and t < self.now:
            raise ValueError

    def trigger(self, team, t):
        self._check(t)
        chain, timeout = self.policies.get(team, ([team], 1))
        for name in chain:
            self.route(name, t)
        self.now = t
        self.alerts.append([t, chain, timeout, None])
        return len(self.alerts)

    def acknowledge(self, alert_id, t):
        self._check(t)
        if not 1 <= alert_id <= len(self.alerts):
            raise KeyError(alert_id)
        self.now, alert = t, self.alerts[alert_id - 1]
        if alert[3] is not None:
            return False
        alert[3] = t
        return True

    def advance(self, t):
        self._check(t)
        self.now, out = t, []
        for alert_id, (t0, chain, timeout, acked_at) in enumerate(self.alerts, 1):
            for level, name in enumerate(chain):
                due = t0 + level * timeout
                if due <= t and (acked_at is None or acked_at >= due) and (alert_id, level) not in self.sent:
                    self.sent.add((alert_id, level))
                    out.append((due, alert_id, level, self.route(name, due)))
        return sorted(out)


NAMES, TEAMS = ["oak", "elm", "fir", "yew", "ash"], ["a", "b", "c"]


def random_rotation(rng):
    return rng.sample(NAMES, rng.randint(1, 4)), rng.randint(-40, 40), rng.randint(1, 25)


# --- Parts 1 and 2 against the model ---
rng = random.Random(5)
for trial in range(300):
    rot, sch, model = Rotations(), Schedules(), ScheduleModel()
    for team in TEAMS[:2]:
        args = random_rotation(rng)
        for obj in (rot, sch, model):
            obj.set_rotation(team, *args)
    for _ in range(30):
        team, op = rng.choice(TEAMS), rng.random()
        if op < 0.1:
            args = random_rotation(rng) if rng.random() < 0.8 else rng.choice([([], 0, 5), (["oak", "oak"], 0, 5)])
            expected = attempt(model.set_rotation, team, *args)
            assert attempt(rot.set_rotation, team, *args) == attempt(sch.set_rotation, team, *args) == expected
        elif op < 0.6:
            start = rng.randint(-60, 120)
            args = (team, rng.choice(NAMES), start, start + rng.randint(-2, 50))
            assert attempt(sch.add_override, *args) == attempt(model.add_override, *args)
        else:
            start = rng.randint(-80, 120)
            end = start + rng.randint(-5, 90)
            assert attempt(sch.timeline, team, start, end) == attempt(model.timeline, team, start, end)
            assert all(attempt(sch.route, team, t) == attempt(model.route, team, t) for t in range(start - 3, end + 3))
    for team, rotation in model.rotations.items():  # Part 1 has no overrides
        bare = ScheduleModel()
        bare.set_rotation(team, *rotation)
        assert all(rot.route(team, t) == bare.route(team, t) for t in range(-90, 150))

# --- Part 3 against the model: clocks that sometimes go back, policies and overrides that change mid-way ---
rng = random.Random(9)
n_pages = 0
for trial in range(400):
    sch, model = Schedules(), ScheduleModel()
    for team in TEAMS[:2]:
        args = random_rotation(rng)
        sch.set_rotation(team, *args)
        model.set_rotation(team, *args)
    pager, pager_model, clock = Pager(sch), PagerModel(model.route), rng.randint(-20, 20)
    for _ in range(40):
        op = rng.random()
        t = clock + rng.choice([0, 0, 1, 2, 3, 5, 8]) if rng.random() < 0.95 else clock - 1
        if op < 0.15:
            args = (rng.choice(TEAMS), [rng.choice(TEAMS) for _ in range(rng.randint(0, 3))], rng.randint(0, 6))
            assert attempt(pager.set_policy, *args) == attempt(pager_model.set_policy, *args)
        elif op < 0.4:
            team = rng.choice(["a", "a", "b", "c"])
            assert attempt(pager.trigger, team, t) == attempt(pager_model.trigger, team, t)
        elif op < 0.6:
            alert_id = rng.randint(0, len(pager_model.alerts) + 1)
            assert attempt(pager.acknowledge, alert_id, t) == attempt(pager_model.acknowledge, alert_id, t)
        elif op < 0.7:
            start = rng.randint(clock - 10, clock + 30)
            args = (rng.choice(TEAMS[:2]), rng.choice(NAMES), start, start + rng.randint(1, 20))
            sch.add_override(*args)
            model.add_override(*args)
        else:
            pages = attempt(pager.advance, t)
            assert pages == attempt(pager_model.advance, t)
            n_pages += len(pages[1]) if pages[0] == "ok" else 0
        clock = clock if pager_model.now is None else pager_model.now
    assert pager.advance(clock + 100) == pager_model.advance(clock + 100)
assert n_pages > 1500, n_pages
print("all checks passed;", n_pages, "pages compared with the model")
```

</details>

</details>
