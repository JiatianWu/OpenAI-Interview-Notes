# Follow Graph & Recommendations (Social Network)

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding | ★★★★★ | Medium | SWE · RE | graph, hashmap, snapshot, binary-search | 4 parts |
<!-- meta:end -->

## Problem

A social network holds a set of *users*, each identified by a string id, and a directed *follow* relation
between them: an *edge* `(u, v)` means that `u` follows `v`, and does not imply `(v, u)`. The relation
changes through `follow` and `unfollow` calls; a *change* is such a call that is not a no-op. A *snapshot*
records the registered users and the edges at the moment it is taken and is identified by an integer
*snapshot id*; every query names the snapshot it is about. Implement the following four parts.

All examples use one network on which `alice`, `bob`, `carol`, `dave`, `erin` and `frank` are registered
before any other call; each part's example continues from the calls of the previous one.

### Part 1 — Follow, unfollow and snapshots

`snapshot()` returns 0 on its first call and one more on each later call. A snapshot contains every change
made before it and none made after it; if an edge changes several times between two snapshots, only its
state at the moment the later snapshot is taken counts.

`snapshot()` must run in O(1) time and must not copy the graph: neither the set of edges nor any user's set
of followees. `add_user`, `follow` and `unfollow` run in O(1) expected time, `is_following` in O(log h),
where h is the number of changes of that one pair, and every call adds at most O(1) memory.

```py
class SocialNetwork:
    def add_user(self, user_id: str) -> None:
        """Registers a new user. Raises ValueError if user_id already exists."""

    def follow(self, follower: str, followee: str) -> None:
        """follower starts following followee. Raises ValueError if follower or followee is
        not a registered user. follower == followee is a no-op, and so is a call for a pair
        that already follows."""

    def unfollow(self, follower: str, followee: str) -> None:
        """follower stops following followee. Raises ValueError if follower or followee is
        not a registered user. A call for a pair that does not follow is a no-op."""

    def snapshot(self) -> int:
        """Records the current users and edges and returns the new snapshot's id: 0 on the
        first call, then 1, 2, ... Later calls never change what an earlier snapshot holds."""

    def is_following(self, follower: str, followee: str, snapshot_id: int) -> bool:
        """Whether follower followed followee at snapshot snapshot_id. Raises ValueError if
        snapshot() has not returned snapshot_id, or if follower or followee was not yet
        registered when that snapshot was taken."""
```

Example:

```text
follow("alice", "bob")
follow("alice", "carol")
snapshot()                          # -> 0
unfollow("alice", "bob")
follow("bob", "dave")
unfollow("alice", "dave")           # alice does not follow dave: no-op
snapshot()                          # -> 1
follow("alice", "bob")
follow("carol", "erin")
unfollow("carol", "erin")           # carol -> erin exists only between snapshots 1 and 2
snapshot()                          # -> 2

is_following("alice", "bob", 0)     # -> True
is_following("alice", "bob", 1)     # -> False   (unfollowed before snapshot 1)
is_following("alice", "bob", 2)     # -> True    (followed again before snapshot 2)
is_following("bob", "dave", 0)      # -> False   (followed only after snapshot 0)
is_following("carol", "erin", 2)    # -> False   (only the state when snapshot 2 is taken counts)
is_following("alice", "bob", 3)     # raises ValueError: snapshot 3 has not been taken
add_user("grace")
is_following("grace", "alice", 2)   # raises ValueError: grace was registered after snapshot 2
```

### Part 2 — Following and follower lists

Part 1's requirements still hold, and a list query must not scan all users or all edges of the network.

```py
class SocialNetwork:
    def get_following(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users whom user_id followed at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""

    def get_followers(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users who followed user_id at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""
```

Example:

```text
follow("bob", "erin")
follow("carol", "dave")
follow("carol", "frank")
follow("carol", "bob")
follow("carol", "alice")
snapshot()                          # -> 3

get_following("carol", 3)           # -> ["alice", "bob", "dave", "frank"]
get_followers("dave", 3)            # -> ["bob", "carol"]
get_followers("bob", 1)             # -> []                 (alice had unfollowed bob)
get_followers("bob", 3)             # -> ["alice", "carol"]
get_following("carol", 2)           # -> []                 (carol -> erin is in no snapshot)
```

### Part 3 — Two-hop recommendations

At a snapshot `s`, a *candidate* for `user_id` is any user followed at `s` by one of the users `user_id`
follows at `s`, excluding `user_id` itself and anyone `user_id` already follows at `s`. A candidate's
*score* is the number of distinct followees of `user_id` that follow it at `s`.

```py
class SocialNetwork:
    def recommend(self, user_id: str, snapshot_id: int, k: int) -> list[str]:
        """The k best candidates for user_id at snapshot snapshot_id, ranked by score
        descending, ties broken by user id ascending. Returns fewer than k entries if fewer
        candidates exist. Raises ValueError under the same conditions as is_following()."""
```

Example: at snapshot 3, `alice` follows `bob` and `carol`, `bob` follows `dave` and `erin`, and `carol`
follows `alice`, `bob`, `dave` and `frank`. `recommend("alice", 3, 2)` is `["dave", "erin"]`: `dave` is
followed by both `bob` and `carol` (score 2), `erin` only by `bob` (score 1, ahead of `frank`, also score 1,
by user id). `carol` follows `bob` too, but `bob` is excluded because `alice` already follows him.
`recommend("alice", 3, 5)` is `["dave", "erin", "frank"]`, since only three candidates exist. At snapshot 2,
`alice` follows `bob` and `carol`, `bob` follows only `dave` and `carol` follows nobody, so
`recommend("alice", 2, 5)` is `["dave"]`.

### Part 4 — Comparing two snapshots

`snapshot_a` may be smaller than, equal to or larger than `snapshot_b`. Only the states at the two
snapshots are compared: an edge that is removed and added again between them is in neither list. Part 1's
requirements still hold, and the cost of `diff` must not grow with the size of the graph, only with the
number of changes made between the two snapshots and the length of the result.

```py
class SocialNetwork:
    def diff(self, snapshot_a: int, snapshot_b: int) -> tuple[list[tuple[str, str]], list[tuple[str, str]]]:
        """Returns (added, removed): the edges present at snapshot_b but not at snapshot_a, and
        the edges present at snapshot_a but not at snapshot_b, each as (follower, followee)
        pairs sorted ascending. Raises ValueError if snapshot() has not returned snapshot_a
        or snapshot_b."""
```

Example, with the snapshots of Parts 1 and 2:

```text
diff(0, 1)    # -> ([("bob", "dave")], [("alice", "bob")])
diff(1, 0)    # -> ([("alice", "bob")], [("bob", "dave")])
diff(1, 2)    # -> ([("alice", "bob")], [])     (carol -> erin came and went in between)
diff(0, 2)    # -> ([("bob", "dave")], [])      (alice -> bob was removed and restored)
diff(2, 3)    # -> ([("bob", "erin"), ("carol", "alice"), ("carol", "bob"), ("carol", "dave"),
              #     ("carol", "frank")], [])
diff(3, 3)    # -> ([], [])
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding: whether a query about a snapshot not yet taken, or about a user not yet
registered at that snapshot, should raise or answer "no edge" (here it raises, as `follow()` does for an
unknown user); and the output of the comparison (here two sorted lists, computed from the states at the
two snapshots only).

### Part 1

The first idea is to copy every user's followee set on each `snapshot()` and answer queries from the copy:

```py
def snapshot(self) -> int:
    self._snapshots.append({u: set(vs) for u, vs in self._following.items()})  # O(n + m) per call
    return len(self._snapshots) - 1
```

Queries are then O(1), but every snapshot costs O(n + m) time and memory for n users and m edges, so s
snapshots of a graph that hardly changes hold O(s (n + m)) memory: this is the copy the statement rules
out. (Copying only the outer dict is not even correct: its sets would still be the live ones.)

**The idea.** Most of that copy repeats the previous one, because between two snapshots only a few edges change.
So we store the changes instead of the states, and a snapshot only marks where it falls among them.

**Versions.** The *version* of a change is the number of snapshots taken before it: the counter `_n_snapshots` at
the time of the call. A change made before snapshot `s` comes after at most the `s` snapshots `0` to `s - 1`, and a
change made after it comes after at least `s + 1` snapshots, so snapshot `s` contains exactly the changes with
version at most `s`. `snapshot()` only increments `_n_snapshots`, which closes the current version; nothing is
copied.

**Histories.** For every pair that has ever been an edge, `_history` keeps one list of `(version, state)` entries,
one per change, in call order. Since `_n_snapshots` never decreases, each list is sorted by version. The state of a
pair at snapshot `s` is the state set by its last change with version at most `s` (no such change: no edge).

**`follow` and `unfollow`** both call `_update`, which appends `(_n_snapshots, state)` to the pair's history. The
newest entry is the live state, so no search is needed to spot a no-op: a self-follow, a follow of a pair that
already follows and an unfollow of a pair that does not append nothing. Each call adds at most one entry.

**`is_following`** reads the last change with version at most `s` in `_state`: `bisect_right` on the versions
(`key=lambda e: e[0]`) returns, in O(log h), the position just after the entries with version at most `s`, and the
entry before that position is the change. Two details matter. A change with version exactly `s` was made before
snapshot `s` with no snapshot in between, so it counts, which is why it is `bisect_right` and not `bisect_left`.
And of several changes with the same version, the one read is the last, the state at the moment the snapshot was
taken.

**Users and snapshot ids.** A user needs one number, `_joined[user]`, the version at which it was registered; by
the same argument as for changes, it belongs to snapshot `s` if that number is at most `s`. `_check` raises for a
user not registered at `s`, and for a snapshot id outside `0` to `_n_snapshots - 1`: the current version is still
open and is not a snapshot yet.

The histories after the Part 1 example, and two of its queries:

```text
("alice", "bob")    [(0, True), (1, False), (2, True)]
("alice", "carol")  [(0, True)]
("bob", "dave")     [(1, True)]
("carol", "erin")   [(2, True), (2, False)]

is_following("alice", "bob", 1)    versions <= 1: (0, True), (1, False)  ->  False
is_following("carol", "erin", 2)   versions <= 2: (2, True), (2, False)  ->  False
```

`unfollow("alice", "dave")` added no entry, since the pair was not an edge. `grace`, registered after snapshot 2,
has `_joined["grace"] == 3`, so a query about her at snapshot 2 raises.

```py
import bisect


class SocialNetwork:
    def __init__(self) -> None:
        self._joined: dict[str, int] = {}  # user -> version at which it was registered
        self._history: dict[tuple[str, str], list[tuple[int, bool]]] = {}  # (u, v) -> [(version, state), ...]
        self._n_snapshots = 0  # also the version of a change made now

    def add_user(self, user_id: str) -> None:
        """Registers a new user. Raises ValueError if user_id already exists."""
        if user_id in self._joined:
            raise ValueError(f"user already exists: {user_id!r}")
        self._joined[user_id] = self._n_snapshots

    def _check(self, snapshot_id: int, *users: str) -> None:
        """Raises ValueError unless snapshot_id exists and every user was registered at or before it."""
        if not 0 <= snapshot_id < self._n_snapshots:  # warning: the current version is not a snapshot yet
            raise ValueError(f"unknown snapshot: {snapshot_id!r}")
        for user_id in users:
            if user_id not in self._joined or self._joined[user_id] > snapshot_id:
                raise ValueError(f"unknown user at snapshot {snapshot_id}: {user_id!r}")

    def _state(self, key: tuple[str, str], version: int) -> bool:
        """Whether pair key is an edge at version: state of its last change at or before version, or False."""
        # we find the last change of the pair at or before this version
        hist = self._history.get(key, ())
        i = bisect.bisect_right(hist, version, key=lambda e: e[0])  # warning: bisect_right, a change with this very version counts
        return hist[i - 1][1] if i > 0 else False  # warning: of several changes in one version, the last one wins

    def _update(self, follower: str, followee: str, state: bool) -> None:
        """Appends a live edge transition to state in _history; ignores self-follows and no-ops.
        Raises ValueError if either user is unregistered."""
        if follower not in self._joined or followee not in self._joined:
            raise ValueError("unknown user")
        hist = self._history.get((follower, followee))
        live = hist[-1][1] if hist else False  # the newest change is the live state, no search needed
        if follower == followee or live == state:  # warning: self-follow, repeated follow, unfollow of a non-edge are no-ops
            return
        self._history.setdefault((follower, followee), []).append((self._n_snapshots, state))

    def follow(self, follower: str, followee: str) -> None:
        """follower starts following followee. Raises ValueError if follower or followee is
        not a registered user. follower == followee is a no-op, and so is a call for a pair
        that already follows."""
        self._update(follower, followee, True)

    def unfollow(self, follower: str, followee: str) -> None:
        """follower stops following followee. Raises ValueError if follower or followee is
        not a registered user. A call for a pair that does not follow is a no-op."""
        self._update(follower, followee, False)

    def snapshot(self) -> int:
        """Records the current users and edges and returns the new snapshot's id: 0 on the
        first call, then 1, 2, ... Later calls never change what an earlier snapshot holds."""
        # we close the current version; nothing is copied
        self._n_snapshots += 1
        return self._n_snapshots - 1

    def is_following(self, follower: str, followee: str, snapshot_id: int) -> bool:
        """Whether follower followed followee at snapshot snapshot_id. Raises ValueError if
        snapshot() has not returned snapshot_id, or if follower or followee was not yet
        registered when that snapshot was taken."""
        self._check(snapshot_id, follower, followee)
        return self._state((follower, followee), snapshot_id)
```

### Part 2

**Indices.** A list query needs the pairs that may be edges at snapshot `s` without looking at the rest of the
network. We extend `SocialNetwork` in place with two per-user indices: `_out[u]` holds every user `u` has ever
followed, and `_in[v]` every user that has ever followed `v`. Each `follow` adds `followee` to `_out[follower]` and
`follower` to `_in[followee]` in O(1), and an `unfollow` removes nothing, because an earlier snapshot may still
hold the edge. So `_out[u]` contains everyone `u` follows at any snapshot, possibly with some users `u` does not
follow at that snapshot. Both indices start as empty sets in `add_user`, so a query can index them directly and
never inserts a missing key.

**`get_following(u, s)`.** `_following_at` keeps the users `v` in `_out[u]` for which Part 1's `_state((u, v), s)`
is true, and `get_following` sorts them, since a set has no reliable order; `get_followers` does the same with
`_in[u]`. Only `u`'s own index is read, never the rest of the network. In the example, after the Part 2 calls
`_out["carol"]` holds `alice`, `bob`, `dave`, `erin` and `frank`, but none of these pairs is an edge at snapshot 2
(`carol -> erin` was removed before it, the others were added after it), so `get_following("carol", 2)` is `[]`.

```py
class SocialNetwork:
    def __init__(self) -> None:
        self._joined: dict[str, int] = {}
        self._history: dict[tuple[str, str], list[tuple[int, bool]]] = {}
        self._n_snapshots = 0
        self._out: dict[str, set[str]] = {}  # user -> users it has ever followed
        self._in: dict[str, set[str]] = {}   # user -> users that have ever followed it

    def add_user(self, user_id: str) -> None:
        """Registers a new user. Raises ValueError if user_id already exists."""
        if user_id in self._joined:
            raise ValueError(f"user already exists: {user_id!r}")
        self._joined[user_id] = self._n_snapshots
        self._out[user_id] = set()
        self._in[user_id] = set()

    def _update(self, follower: str, followee: str, state: bool) -> None:
        """Appends a live edge transition to state in _history and updates _out/_in on follow;
        ignores self-follows and no-ops. Raises ValueError if either user is unregistered."""
        if follower not in self._joined or followee not in self._joined:
            raise ValueError("unknown user")
        hist = self._history.get((follower, followee))
        live = hist[-1][1] if hist else False
        if follower == followee or live == state:
            return
        self._history.setdefault((follower, followee), []).append((self._n_snapshots, state))
        if state:  # warning: kept after an unfollow, an earlier snapshot may hold the edge
            self._out[follower].add(followee)
            self._in[followee].add(follower)

    # _check, _state, follow, unfollow, snapshot, is_following unchanged from Part 1

    def _following_at(self, user_id: str, snapshot_id: int) -> list[str]:
        """Unsorted list of users whom user_id followed at snapshot_id (assumes inputs are valid)."""
        return [v for v in self._out[user_id] if self._state((user_id, v), snapshot_id)]

    def get_following(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users whom user_id followed at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""
        self._check(snapshot_id, user_id)
        return sorted(self._following_at(user_id, snapshot_id))  # warning: sets have no reliable order, we sort

    def get_followers(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users who followed user_id at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""
        self._check(snapshot_id, user_id)
        return sorted(u for u in self._in[user_id] if self._state((u, user_id), snapshot_id))
```

### Part 3

**Scores.** Every followee `c` of every followee `f` of `user_id`, all taken at snapshot `s`, gets one point in the
`Counter` `score`. The list of `f`'s followees holds `c` at most once, so `c`'s points are exactly the number of
distinct `f` that follow it, which is its score. A `c` that is `user_id` itself or is in `direct`, the set of users
`user_id` follows, is not a candidate and gets no point.

**Ranking.** The best candidate has the highest score and, among equal scores, the smallest user id, so it has the
smallest key `(-score[c], c)`. `heapq.nsmallest(k, ...)` returns the k smallest in O(C log k) for C candidates,
without sorting all of them, and returns all of them when k is at least C.

In the example, `recommend("alice", 3, 2)` starts from `direct = {"bob", "carol"}`. `bob` gives a point to `dave`
and `erin`. Of `carol`'s followees, `alice` is `user_id` and `bob` is in `direct`, so only `dave` and `frank` get a
point. The keys are `(-2, "dave")`, `(-1, "erin")` and `(-1, "frank")`, and the two smallest give
`["dave", "erin"]`.

```py
import heapq
from collections import Counter


class SocialNetwork:
    # Parts 1 and 2 unchanged; add recommend()

    def recommend(self, user_id: str, snapshot_id: int, k: int) -> list[str]:
        """The k best candidates for user_id at snapshot snapshot_id, ranked by score
        descending, ties broken by user id ascending. Returns fewer than k entries if fewer
        candidates exist. Raises ValueError under the same conditions as is_following()."""
        # we give one point to every followee c of every followee f of user_id, all at snapshot_id
        # f lists each c at most once, so c's points count the distinct f that follow it
        self._check(snapshot_id, user_id)
        if k <= 0:
            return []
        direct = set(self._following_at(user_id, snapshot_id))
        score = Counter()
        for f in direct:
            for c in self._following_at(f, snapshot_id):
                if c != user_id and c not in direct:  # warning: exclude the user itself and accounts it already follows
                    score[c] += 1
        return heapq.nsmallest(k, score, key=lambda c: (-score[c], c))  # warning: ties broken by user id ascending
```

### Part 4

**Which pairs can differ.** Let `lo` and `hi` be the smaller and the larger of the two snapshot ids. The state of a
pair at a snapshot is set by its last change with version at most that snapshot's id. If a pair has no change with
version in `(lo, hi]`, its last change with version at most `hi` is also its last with version at most `lo`, so its
state is the same at both snapshots. Only the pairs of the changes with version in `(lo, hi]` can differ, that is,
of the calls made after snapshot `lo` was taken and before snapshot `hi` was.

**The log.** `_update` appends the pair of every change to one global list, `_log`, and `snapshot()` appends the
current length of the log to `_log_end`; one integer, so `snapshot()` stays O(1). As `_log` only grows, the changes
made before snapshot `s` are exactly `_log[:_log_end[s]]`, and the changes in question are the slice
`_log[_log_end[lo]:_log_end[hi]]`.

**`diff(snapshot_a, snapshot_b)`.** Each distinct pair of the slice is tested once, however often it changed, with
Part 1's `_state` at `snapshot_a` and at `snapshot_b`. An edge only at `snapshot_b` goes to `added`, an edge only at
`snapshot_a` goes to `removed`, and a pair with the same state at both, such as an edge removed and restored, goes
to neither. The states are taken at `snapshot_a` and `snapshot_b`, not at `lo` and `hi`, so `diff(1, 0)` returns
the lists of `diff(0, 1)` swapped. With c changes in the slice this costs O(c log h) plus the sorting of the
result, whatever the size of the graph.

The log of the example, cut at the snapshots:

```text
_log_end[0] = 2    _log[0:2]   ("alice", "bob"), ("alice", "carol")
_log_end[1] = 4    _log[2:4]   ("alice", "bob"), ("bob", "dave")
_log_end[2] = 7    _log[4:7]   ("alice", "bob"), ("carol", "erin"), ("carol", "erin")
_log_end[3] = 12   _log[7:12]  ("bob", "erin"), ("carol", "dave"), ("carol", "frank"), ("carol", "bob"),
                               ("carol", "alice")
```

`diff(1, 2)` reads `_log[4:7]`: `("alice", "bob")` is not an edge at snapshot 1 but is one at snapshot 2, so it is
added; `("carol", "erin")` is an edge at neither, so it is in neither list.

Below is the complete, runnable `SocialNetwork` combining Parts 1–4.

```python
import bisect
import heapq
from collections import Counter


class SocialNetwork:
    def __init__(self) -> None:
        self._joined: dict[str, int] = {}  # user -> version at which it was registered
        self._history: dict[tuple[str, str], list[tuple[int, bool]]] = {}  # (u, v) -> [(version, state), ...]
        self._n_snapshots = 0  # also the version of a change made now
        self._out: dict[str, set[str]] = {}  # user -> users it has ever followed
        self._in: dict[str, set[str]] = {}   # user -> users that have ever followed it
        self._log: list[tuple[str, str]] = []  # the pair of every change, in call order
        self._log_end: list[int] = []  # snapshot id -> len(self._log) when that snapshot was taken

    def add_user(self, user_id: str) -> None:
        """Registers a new user. Raises ValueError if user_id already exists."""
        if user_id in self._joined:
            raise ValueError(f"user already exists: {user_id!r}")
        self._joined[user_id] = self._n_snapshots
        self._out[user_id] = set()
        self._in[user_id] = set()

    def _check(self, snapshot_id: int, *users: str) -> None:
        """Raises ValueError unless snapshot_id exists and every user was registered at or before it."""
        if not 0 <= snapshot_id < self._n_snapshots:  # warning: the current version is not a snapshot yet
            raise ValueError(f"unknown snapshot: {snapshot_id!r}")
        for user_id in users:
            if user_id not in self._joined or self._joined[user_id] > snapshot_id:
                raise ValueError(f"unknown user at snapshot {snapshot_id}: {user_id!r}")

    def _state(self, key: tuple[str, str], version: int) -> bool:
        """Whether pair key is an edge at version: state of its last change at or before version, or False."""
        # we find the last change of the pair at or before this version
        hist = self._history.get(key, ())
        i = bisect.bisect_right(hist, version, key=lambda e: e[0])  # warning: bisect_right, a change with this very version counts
        return hist[i - 1][1] if i > 0 else False  # warning: of several changes in one version, the last one wins

    def _update(self, follower: str, followee: str, state: bool) -> None:
        """Appends a live edge transition to state in _history, _out/_in (on follow), and _log;
        ignores self-follows and no-ops. Raises ValueError if either user is unregistered."""
        if follower not in self._joined or followee not in self._joined:
            raise ValueError("unknown user")
        hist = self._history.get((follower, followee))
        live = hist[-1][1] if hist else False  # the newest change is the live state, no search needed
        if follower == followee or live == state:  # warning: self-follow, repeated follow, unfollow of a non-edge are no-ops
            return
        self._history.setdefault((follower, followee), []).append((self._n_snapshots, state))
        if state:  # warning: kept after an unfollow, an earlier snapshot may hold the edge
            self._out[follower].add(followee)
            self._in[followee].add(follower)
        self._log.append((follower, followee))

    def follow(self, follower: str, followee: str) -> None:
        """follower starts following followee. Raises ValueError if follower or followee is
        not a registered user. follower == followee is a no-op, and so is a call for a pair
        that already follows."""
        self._update(follower, followee, True)

    def unfollow(self, follower: str, followee: str) -> None:
        """follower stops following followee. Raises ValueError if follower or followee is
        not a registered user. A call for a pair that does not follow is a no-op."""
        self._update(follower, followee, False)

    def snapshot(self) -> int:
        """Records the current users and edges and returns the new snapshot's id: 0 on the
        first call, then 1, 2, ... Later calls never change what an earlier snapshot holds."""
        # we close the current version; nothing is copied
        self._log_end.append(len(self._log))  # one integer, still O(1)
        self._n_snapshots += 1
        return self._n_snapshots - 1

    def is_following(self, follower: str, followee: str, snapshot_id: int) -> bool:
        """Whether follower followed followee at snapshot snapshot_id. Raises ValueError if
        snapshot() has not returned snapshot_id, or if follower or followee was not yet
        registered when that snapshot was taken."""
        self._check(snapshot_id, follower, followee)
        return self._state((follower, followee), snapshot_id)

    def _following_at(self, user_id: str, snapshot_id: int) -> list[str]:
        """Unsorted list of users whom user_id followed at snapshot_id (assumes inputs are valid)."""
        return [v for v in self._out[user_id] if self._state((user_id, v), snapshot_id)]

    def get_following(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users whom user_id followed at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""
        self._check(snapshot_id, user_id)
        return sorted(self._following_at(user_id, snapshot_id))  # warning: sets have no reliable order, we sort

    def get_followers(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users who followed user_id at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""
        self._check(snapshot_id, user_id)
        return sorted(u for u in self._in[user_id] if self._state((u, user_id), snapshot_id))

    def recommend(self, user_id: str, snapshot_id: int, k: int) -> list[str]:
        """The k best candidates for user_id at snapshot snapshot_id, ranked by score
        descending, ties broken by user id ascending. Returns fewer than k entries if fewer
        candidates exist. Raises ValueError under the same conditions as is_following()."""
        # we give one point to every followee c of every followee f of user_id, all at snapshot_id
        # f lists each c at most once, so c's points count the distinct f that follow it
        self._check(snapshot_id, user_id)
        if k <= 0:
            return []
        direct = set(self._following_at(user_id, snapshot_id))
        score = Counter()
        for f in direct:
            for c in self._following_at(f, snapshot_id):
                if c != user_id and c not in direct:  # warning: exclude the user itself and accounts it already follows
                    score[c] += 1
        return heapq.nsmallest(k, score, key=lambda c: (-score[c], c))  # warning: ties broken by user id ascending

    def diff(self, snapshot_a: int, snapshot_b: int) -> tuple[list[tuple[str, str]], list[tuple[str, str]]]:
        """Returns (added, removed): the edges present at snapshot_b but not at snapshot_a, and
        the edges present at snapshot_a but not at snapshot_b, each as (follower, followee)
        pairs sorted ascending. Raises ValueError if snapshot() has not returned snapshot_a
        or snapshot_b."""
        self._check(snapshot_a)
        self._check(snapshot_b)
        # we only look at pairs changed after the earlier snapshot and before the later one
        lo, hi = min(snapshot_a, snapshot_b), max(snapshot_a, snapshot_b)
        changed = set(self._log[self._log_end[lo]:self._log_end[hi]])  # warning: a pair may change many times, test it once
        added, removed = [], []
        for key in changed:
            before, after = self._state(key, snapshot_a), self._state(key, snapshot_b)
            if after and not before:
                added.append(key)
            elif before and not after:
                removed.append(key)
        return sorted(added), sorted(removed)  # warning: set order depends on the hash seed, we sort
```

Costs, with h the number of changes of one pair, D(u) the number of users `u` has ever followed (or, for
`get_followers`, that have ever followed `u`), r the length of the result, C the number of candidates and
c the number of changes between the two snapshots:

| Method | Time |
| --- | --- |
| `add_user`, `follow`, `unfollow`, `snapshot` | O(1) expected |
| `is_following` | O(log h) |
| `get_following(u, s)`, `get_followers(u, s)` | O(D(u) log h + r log r) |
| `recommend(u, s, k)` | O((D(u) + sum of D(f) over the followees f) log h + C log k) |
| `diff(a, b)` | O(c log h + r log r) |

Every call adds O(1) memory, so the total memory is linear in the number of calls.

### Follow-ups

- Copy-on-write instead of per-edge history: snapshots share each user's followee set, and the first write
  to a set after a snapshot copies just that set (with a persistent map from user to set, so the outer map
  is not copied either); list queries then read a ready set, at the price of that copy.
- Concurrency: queries only read, so a read-write lock lets them run together while `follow`, `unfollow` and
  `snapshot` hold it alone; a finished snapshot depends only on entries that never change again, so with
  append-only lists and indices that publish their length safely, readers need no lock at all.
- Point-in-time queries: if every `follow`/`unfollow` carries a non-decreasing timestamp `t` and queries may
  ask about any `t`, use `t` as the version; the same histories and `bisect_right` answer them, and of two
  calls at the same `t` the later one decides, as for two changes in one version here.
- A user who has followed and unfollowed many accounts makes `get_following` test dead pairs; a per-user
  change log with a full list stored every so many changes bounds that cost.
- The same per-key history gives a versioned set (`add`, `remove`, `snapshot`, members at a snapshot) or a
  versioned key-value store (`set`, and `get` at a snapshot id).
- `recommend` could weight each intermediary, for example by how recently it was followed, or repeat the
  counting step once more for three-hop suggestions.

<details>
<summary>Checks (runnable)</summary>

```python
import random
import time


def raises(fn, *args):
    try:
        fn(*args)
    except ValueError:
        return True
    return False


# --- the examples of Parts 1 to 4, on one network ---
net = SocialNetwork()
for u in ["alice", "bob", "carol", "dave", "erin", "frank"]:
    net.add_user(u)
net.follow("alice", "bob")
net.follow("alice", "carol")
assert net.snapshot() == 0
net.unfollow("alice", "bob")
net.follow("bob", "dave")
net.unfollow("alice", "dave")   # not an edge -> no-op
assert net.snapshot() == 1
net.follow("alice", "bob")
net.follow("carol", "erin")
net.unfollow("carol", "erin")
assert net.snapshot() == 2

assert [net.is_following("alice", "bob", s) for s in range(3)] == [True, False, True]
assert net.is_following("bob", "dave", 0) is False and net.is_following("bob", "dave", 1) is True
assert net.is_following("carol", "erin", 2) is False
assert raises(net.is_following, "alice", "bob", 3) and raises(net.is_following, "alice", "bob", -1)
net.add_user("grace")
assert raises(net.is_following, "grace", "alice", 2)
assert raises(net.add_user, "alice") and raises(net.follow, "ghost", "bob") and raises(net.unfollow, "bob", "ghost")

net.follow("bob", "erin")
net.follow("carol", "dave")
net.follow("carol", "frank")
net.follow("carol", "bob")
net.follow("carol", "alice")
net.follow("alice", "alice")    # self-follow -> no-op
net.follow("alice", "carol")    # already follows -> no-op
assert net.snapshot() == 3
assert net.is_following("grace", "alice", 3) is False   # grace is a user of snapshot 3
assert net.get_following("carol", 3) == ["alice", "bob", "dave", "frank"]
assert net.get_followers("dave", 3) == ["bob", "carol"]
assert net.get_followers("bob", 1) == [] and net.get_followers("bob", 3) == ["alice", "carol"]
assert net.get_following("carol", 2) == []
assert raises(net.get_following, "grace", 2) and raises(net.get_followers, "alice", 4)

assert net.recommend("alice", 3, 2) == ["dave", "erin"]
assert net.recommend("alice", 3, 5) == ["dave", "erin", "frank"]
assert net.recommend("alice", 2, 5) == ["dave"]
assert net.recommend("alice", 3, 0) == []
assert raises(net.recommend, "ghost", 3, 1)

assert net.diff(0, 1) == ([("bob", "dave")], [("alice", "bob")])
assert net.diff(1, 0) == ([("alice", "bob")], [("bob", "dave")])
assert net.diff(1, 2) == ([("alice", "bob")], [])
assert net.diff(0, 2) == ([("bob", "dave")], [])
assert net.diff(2, 3) == ([("bob", "erin"), ("carol", "alice"), ("carol", "bob"), ("carol", "dave"),
                           ("carol", "frank")], [])
assert net.diff(3, 3) == ([], [])
assert raises(net.diff, 0, 4)


# --- brute force: the first idea, a full copy of the graph at every snapshot ---
class NaiveNetwork:
    """Copies all users and edges on every snapshot and answers each query by scanning the copy."""

    def __init__(self):
        self.users, self.edges, self.snaps = set(), set(), []

    def add_user(self, u):
        if u in self.users:
            raise ValueError(u)
        self.users.add(u)

    def follow(self, a, b):
        if a not in self.users or b not in self.users:
            raise ValueError((a, b))
        if a != b:
            self.edges.add((a, b))

    def unfollow(self, a, b):
        if a not in self.users or b not in self.users:
            raise ValueError((a, b))
        self.edges.discard((a, b))

    def snapshot(self):
        self.snaps.append((frozenset(self.users), frozenset(self.edges)))
        return len(self.snaps) - 1

    def at(self, s, *names):
        if not 0 <= s < len(self.snaps) or any(x not in self.snaps[s][0] for x in names):
            raise ValueError(s)
        return self.snaps[s]

    def is_following(self, a, b, s):
        return (a, b) in self.at(s, a, b)[1]

    def get_following(self, u, s):
        users, edges = self.at(s, u)
        return sorted(v for v in users if (u, v) in edges)

    def get_followers(self, u, s):
        users, edges = self.at(s, u)
        return sorted(v for v in users if (v, u) in edges)

    def recommend(self, u, s, k):
        users, edges = self.at(s, u)
        scores = {}
        for c in users:
            if c != u and (u, c) not in edges:
                score = sum(1 for f in users if (u, f) in edges and (f, c) in edges)
                if score:
                    scores[c] = score
        return sorted(scores, key=lambda c: (-scores[c], c))[:k]

    def diff(self, a, b):
        edges_a, edges_b = self.at(a)[1], self.at(b)[1]
        return sorted(edges_b - edges_a), sorted(edges_a - edges_b)


def outcome(fn, *args):
    try:
        return fn(*args)
    except ValueError:
        return "ValueError"


def random_cross_check(trials=300, seed=0):
    rng = random.Random(seed)
    names = list("abcdef")
    for _ in range(trials):
        fast, naive = SocialNetwork(), NaiveNetwork()
        for _ in range(rng.randint(1, 50)):
            op = rng.random()
            if op < 0.15:                                    # add_user, including duplicates
                u = rng.choice(names)
                assert outcome(fast.add_user, u) == outcome(naive.add_user, u)
            elif op < 0.8:                                   # follow / unfollow, including no-ops and unknown users
                a, b = rng.choice(names), rng.choice(names)
                method = "follow" if rng.random() < 0.6 else "unfollow"
                assert outcome(getattr(fast, method), a, b) == outcome(getattr(naive, method), a, b)
            else:
                assert fast.snapshot() == naive.snapshot()
        ids = range(-1, len(naive.snaps) + 1)               # includes ids never returned
        for s in ids:
            for u in names + ["zz"]:
                for method in ("get_following", "get_followers"):
                    assert outcome(getattr(fast, method), u, s) == outcome(getattr(naive, method), u, s)
                for k in (0, 1, 2, 10):
                    assert outcome(fast.recommend, u, s, k) == outcome(naive.recommend, u, s, k)
                for v in names:
                    assert outcome(fast.is_following, u, v, s) == outcome(naive.is_following, u, v, s)
        for a in ids:
            for b in ids:
                assert outcome(fast.diff, a, b) == outcome(naive.diff, a, b)


random_cross_check()

# --- snapshot() copies nothing: snapshots of a 20,000-edge graph, against the copying brute force ---
rng = random.Random(1)
users = [f"u{i}" for i in range(300)]
pairs = rng.sample([(a, b) for a in users for b in users if a != b], 20_000)
fast, naive = SocialNetwork(), NaiveNetwork()
for net_ in (fast, naive):
    for u in users:
        net_.add_user(u)
    for a, b in pairs:
        net_.follow(a, b)
seconds = []
for net_ in (fast, naive):
    start = time.perf_counter()
    for i in range(200):
        net_.unfollow(*pairs[i])
        net_.snapshot()
    seconds.append(time.perf_counter() - start)
assert seconds[1] > 20 * seconds[0], seconds   # the copy costs O(n + m) per snapshot, the history O(1)
for s in (0, 99, 199):
    assert fast.get_following("u7", s) == naive.get_following("u7", s)
    assert fast.diff(0, s) == naive.diff(0, s)
```

</details>

</details>
