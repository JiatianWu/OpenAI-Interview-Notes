# 关注图与两跳推荐（社交网络）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★★ | 中等 | SWE · RE | graph, hashmap, snapshot, binary-search | 4 个部分 |
<!-- meta:end -->

## 题目

社交网络里有一组*用户*（user），每个用户用一个字符串 id 标识。用户之间有方向的*关注*（follow）关系：*边*（edge）`(u, v)` 表示 `u` 关注 `v`，但不代表 `(v, u)` 也是边。关注关系通过 `follow` 和 `unfollow` 调用改变；这样的调用只要不是空操作（no-op），就称为一次*变更*（change）。*快照*（snapshot）记录创建它那一刻已注册的用户和所有边，用一个整数*快照 id*（snapshot id）标识。每个查询都要指明查的是哪个快照。完成下面四个部分。

所有例子都用同一个网络：在任何其他调用之前，先注册 `alice`、`bob`、`carol`、`dave`、`erin` 和 `frank`。每个部分的例子都接着上一部分的调用继续。

<details>
<summary>English Original</summary>

A social network holds a set of *users*, each identified by a string id, and a directed *follow* relation
between them: an *edge* `(u, v)` means that `u` follows `v`, and does not imply `(v, u)`. The relation
changes through `follow` and `unfollow` calls; a *change* is such a call that is not a no-op. A *snapshot*
records the registered users and the edges at the moment it is taken and is identified by an integer
*snapshot id*; every query names the snapshot it is about. Implement the following four parts.

All examples use one network on which `alice`, `bob`, `carol`, `dave`, `erin` and `frank` are registered
before any other call; each part's example continues from the calls of the previous one.

</details>

### Part 1 —— 关注、取消关注与快照

`snapshot()` 第一次调用返回 0，之后每次调用的返回值比上一次大 1。快照包含在它之前做的所有变更，不包含在它之后做的任何变更。如果一条边在两个快照之间变了好几次，只看它在后一个快照创建那一刻的状态。

`snapshot()` 必须在 O(1) 时间内完成，并且不能拷贝图：边的集合不能拷贝，任何用户的关注集合也不能拷贝。`add_user`、`follow` 和 `unfollow` 的期望时间（expected time）是 O(1)；`is_following` 是 O(log h)，其中 h 是该有序对 `(follower, followee)` 的变更次数。每次调用最多增加 O(1) 的内存。

- `add_user(user_id)` 注册新用户；`user_id` 已经存在时抛出 `ValueError`。
- `follow(follower, followee)` 让 `follower` 开始关注 `followee`。`follower` 或 `followee` 不是已注册用户时抛出 `ValueError`。`follower == followee` 时是空操作；`follower` 已经关注 `followee` 时也是空操作。
- `unfollow(follower, followee)` 让 `follower` 取消关注 `followee`。`follower` 或 `followee` 不是已注册用户时抛出 `ValueError`。`follower` 本来就没有关注 `followee` 时是空操作。
- `snapshot()` 记录当前的用户和边，返回新快照的 id。之后的调用不会改变已有快照的内容。
- `is_following(follower, followee, snapshot_id)` 返回在快照 `snapshot_id` 上 `follower` 是否关注 `followee`。`snapshot()` 没有返回过 `snapshot_id`，或者 `follower`、`followee` 在这个快照创建时还没注册，都抛出 `ValueError`。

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

例子：

```text
follow("alice", "bob")
follow("alice", "carol")
snapshot()                          # -> 0
unfollow("alice", "bob")
follow("bob", "dave")
unfollow("alice", "dave")           # alice 没有关注 dave：空操作
snapshot()                          # -> 1
follow("alice", "bob")
follow("carol", "erin")
unfollow("carol", "erin")           # carol -> erin 只存在于快照 1 和快照 2 之间
snapshot()                          # -> 2

is_following("alice", "bob", 0)     # -> True
is_following("alice", "bob", 1)     # -> False   （快照 1 之前已取消关注）
is_following("alice", "bob", 2)     # -> True    （快照 2 之前又重新关注）
is_following("bob", "dave", 0)      # -> False   （快照 0 之后才关注）
is_following("carol", "erin", 2)    # -> False   （只看创建快照 2 那一刻的状态）
is_following("alice", "bob", 3)     # 抛出 ValueError：还没有创建快照 3
add_user("grace")
is_following("grace", "alice", 2)   # 抛出 ValueError：grace 在快照 2 之后才注册
```

<details>
<summary>English Original</summary>

`snapshot()` returns 0 on its first call and one more on each later call. A snapshot contains every change
made before it and none made after it; if an edge changes several times between two snapshots, only its
state at the moment the later snapshot is taken counts.

`snapshot()` must run in O(1) time and must not copy the graph: neither the set of edges nor any user's set
of followees. `add_user`, `follow` and `unfollow` run in O(1) expected time, `is_following` in O(log h),
where h is the number of changes of that one pair, and every call adds at most O(1) memory.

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

</details>

### Part 2 —— 关注列表与粉丝列表

Part 1 的要求仍然适用。此外，列表查询不能扫描网络里的所有用户或所有边。

- `get_following(user_id, snapshot_id)` 返回快照 `snapshot_id` 上 `user_id` 关注的用户，按用户 id 升序排列。
- `get_followers(user_id, snapshot_id)` 返回快照 `snapshot_id` 上关注 `user_id` 的用户，按用户 id 升序排列。

两个方法抛出 `ValueError` 的条件都和 `is_following()` 相同：`snapshot()` 没有返回过 `snapshot_id`，或者 `user_id` 在这个快照创建时还没注册。

```py
class SocialNetwork:
    def get_following(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users whom user_id followed at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""

    def get_followers(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users who followed user_id at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""
```

例子：

```text
follow("bob", "erin")
follow("carol", "dave")
follow("carol", "frank")
follow("carol", "bob")
follow("carol", "alice")
snapshot()                          # -> 3

get_following("carol", 3)           # -> ["alice", "bob", "dave", "frank"]
get_followers("dave", 3)            # -> ["bob", "carol"]
get_followers("bob", 1)             # -> []                 （alice 已取消关注 bob）
get_followers("bob", 3)             # -> ["alice", "carol"]
get_following("carol", 2)           # -> []                 （carol -> erin 不在任何快照里）
```

<details>
<summary>English Original</summary>

Part 1's requirements still hold, and a list query must not scan all users or all edges of the network.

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

</details>

### Part 3 —— 两跳推荐

以下定义都针对快照 `s`，所有关注关系均按 `s` 时的状态计算。记 `user_id` 在 `s` 时关注的所有用户为集合 `F`：任何被 `F` 中至少一人关注、且既不是 `user_id` 本人也不在 `F` 中的用户 `c`，都是 `user_id` 的*候选用户*（candidate）。候选用户 `c` 的*得分*（score）是 `F` 中关注了 `c` 的不同用户人数。

`recommend(user_id, snapshot_id, k)` 返回快照 `snapshot_id` 上 `user_id` 排名前 `k` 的候选用户：按得分从高到低排列，得分相同时按用户 id 升序排列。候选用户不足 `k` 个时，返回全部候选用户。抛出 `ValueError` 的条件和 `is_following()` 相同。

```py
class SocialNetwork:
    def recommend(self, user_id: str, snapshot_id: int, k: int) -> list[str]:
        """The k best candidates for user_id at snapshot snapshot_id, ranked by score
        descending, ties broken by user id ascending. Returns fewer than k entries if fewer
        candidates exist. Raises ValueError under the same conditions as is_following()."""
```

例子：在快照 3 上，`alice` 关注 `bob` 和 `carol`，`bob` 关注 `dave` 和 `erin`，`carol` 关注 `alice`、`bob`、`dave` 和 `frank`。`recommend("alice", 3, 2)` 返回 `["dave", "erin"]`：`bob` 和 `carol` 都关注 `dave`（得分 2），只有 `bob` 关注 `erin`（得分 1）。`frank` 也是 1 分，但 `erin` 的用户 id 更小，排在 `frank` 前面。`carol` 也关注了 `bob`，但 `alice` 已经关注 `bob`，所以 `bob` 不是候选用户。候选用户一共只有三个，所以 `recommend("alice", 3, 5)` 返回 `["dave", "erin", "frank"]`。在快照 2 上，`alice` 关注 `bob` 和 `carol`，`bob` 只关注 `dave`，`carol` 谁也没关注，所以 `recommend("alice", 2, 5)` 返回 `["dave"]`。

<details>
<summary>English Original</summary>

At a snapshot `s`, a *candidate* for `user_id` is any user followed at `s` by one of the users `user_id`
follows at `s`, excluding `user_id` itself and anyone `user_id` already follows at `s`. A candidate's
*score* is the number of distinct followees of `user_id` that follow it at `s`.

Example: at snapshot 3, `alice` follows `bob` and `carol`, `bob` follows `dave` and `erin`, and `carol`
follows `alice`, `bob`, `dave` and `frank`. `recommend("alice", 3, 2)` is `["dave", "erin"]`: `dave` is
followed by both `bob` and `carol` (score 2), `erin` only by `bob` (score 1, ahead of `frank`, also score 1,
by user id). `carol` follows `bob` too, but `bob` is excluded because `alice` already follows him.
`recommend("alice", 3, 5)` is `["dave", "erin", "frank"]`, since only three candidates exist. At snapshot 2,
`alice` follows `bob` and `carol`, `bob` follows only `dave` and `carol` follows nobody, so
`recommend("alice", 2, 5)` is `["dave"]`.

</details>

### Part 4 —— 比较两个快照

`diff(snapshot_a, snapshot_b)` 返回两个列表 `(added, removed)`：`added` 是在 `snapshot_b` 上存在、在 `snapshot_a` 上不存在的边，`removed` 是在 `snapshot_a` 上存在、在 `snapshot_b` 上不存在的边。每条边写成 `(follower, followee)` 对，两个列表都按升序排列。`snapshot()` 没有返回过 `snapshot_a` 或 `snapshot_b` 时抛出 `ValueError`。

`snapshot_a` 可以小于、等于或大于 `snapshot_b`。只比较两个快照上的状态：在两个快照之间删除后又加回来的边，不出现在任何一个列表里。Part 1 的要求仍然适用。`diff` 的开销不能随图的规模增长，只能随两个快照之间的变更次数和结果的长度增长。

```py
class SocialNetwork:
    def diff(self, snapshot_a: int, snapshot_b: int) -> tuple[list[tuple[str, str]], list[tuple[str, str]]]:
        """Returns (added, removed): the edges present at snapshot_b but not at snapshot_a, and
        the edges present at snapshot_a but not at snapshot_b, each as (follower, followee)
        pairs sorted ascending. Raises ValueError if snapshot() has not returned snapshot_a
        or snapshot_b."""
```

例子（用的是 Part 1 和 Part 2 创建的快照）：

```text
diff(0, 1)    # -> ([("bob", "dave")], [("alice", "bob")])
diff(1, 0)    # -> ([("alice", "bob")], [("bob", "dave")])
diff(1, 2)    # -> ([("alice", "bob")], [])     （carol -> erin 在两个快照之间出现又消失）
diff(0, 2)    # -> ([("bob", "dave")], [])      （alice -> bob 删除后又恢复了）
diff(2, 3)    # -> ([("bob", "erin"), ("carol", "alice"), ("carol", "bob"), ("carol", "dave"),
              #     ("carol", "frank")], [])
diff(3, 3)    # -> ([], [])
```

<details>
<summary>English Original</summary>

`snapshot_a` may be smaller than, equal to or larger than `snapshot_b`. Only the states at the two
snapshots are compared: an edge that is removed and added again between them is in neither list. Part 1's
requirements still hold, and the cost of `diff` must not grow with the size of the graph, only with the
number of changes made between the two snapshots and the length of the result.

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

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事。第一，查询还没创建的快照，或者查询在那个快照上还没注册的用户时，应该报错，还是回答“没有这条边”。这里选择报错，和 `follow()` 遇到未知用户时的做法一致。第二，比较两个快照时输出什么。这里输出两个排好序的列表，并且只根据两个快照上的状态计算。

<details>
<summary>English Original</summary>

Worth confirming before coding: whether a query about a snapshot not yet taken, or about a user not yet
registered at that snapshot, should raise or answer "no edge" (here it raises, as `follow()` does for an
unknown user); and the output of the comparison (here two sorted lists, computed from the states at the
two snapshots only).

</details>

### Part 1

最先想到的做法是：每次 `snapshot()` 都把每个用户的关注集合拷贝一份，查询时读这份拷贝：

```py
def snapshot(self) -> int:
    self._snapshots.append({u: set(vs) for u, vs in self._following.items()})  # O(n + m) per call
    return len(self._snapshots) - 1
```

这样查询是 O(1)，但图有 n 个用户、m 条边时，每个快照都要花 O(n + m) 的时间和内存。对一张几乎不变的图创建 s 个快照，就要占用 O(s (n + m)) 的内存，这正是题目禁止的那种拷贝。（只拷贝外层字典甚至是错的：字典里的集合仍然是实时状态里的那些对象。）

**思路**：这份拷贝的大部分内容都和上一份重复，因为两个快照之间只有少数几条边会变。所以我们不存状态，而是存变更；快照只需要标出自己落在这些变更中的哪个位置。

**版本**：一次变更的*版本*（version）是在它之前已经创建的快照个数，也就是调用发生时计数器 `_n_snapshots` 的值。在快照 `s` 之前做的变更，前面最多只有 `0` 到 `s - 1` 这 `s` 个快照；在快照 `s` 之后做的变更，前面至少有 `s + 1` 个快照。所以快照 `s` 包含的正好是版本不超过 `s` 的那些变更。`snapshot()` 只需要把 `_n_snapshots` 加一，结束当前版本，什么也不拷贝。

**变更历史**：对每个曾经作为边的用户对，`_history` 保存一个 `(version, state)` 列表，按调用顺序每次变更追加一项。`_n_snapshots` 从不减小，所以每个列表都按版本有序。一个用户对在快照 `s` 上的状态，就是它版本不超过 `s` 的最后一次变更所设置的状态；没有这样的变更，就不是边。

**`follow` 和 `unfollow`** 都调用 `_update`，它把 `(_n_snapshots, state)` 追加到这个用户对的历史末尾。最新的一项就是实时状态，所以不用查找就能认出空操作：关注自己、重复关注、取消关注一个本来就不是边的用户对，都什么也不追加。每次调用最多追加一项。

**`is_following`** 用 `_state` 读取版本不超过 `s` 的最后一次变更：在版本上做 `bisect_right`（配合 `key=lambda e: e[0]`），在 O(log h) 时间内得到所有版本不超过 `s` 的项之后的位置，这个位置前面的那一项就是要找的变更。有两个细节。版本恰好是 `s` 的变更是在快照 `s` 之前做的，中间没有隔着别的快照，所以要算进去，这就是用 `bisect_right` 而不是 `bisect_left` 的原因。同一个版本里有多次变更时，读到的是最后一次，也就是创建快照那一刻的状态。

**用户和快照 id**：每个用户只需要记一个数 `_joined[user]`，即它注册时的版本。和变更同样的道理，这个数不超过 `s` 时，该用户属于快照 `s`。`_check` 在用户不属于快照 `s` 时报错；快照 id 不在 `0` 到 `_n_snapshots - 1` 之间时也报错，因为当前版本还没有结束，还不是快照。

Part 1 例子结束后的变更历史，以及其中两个查询：

```text
("alice", "bob")    [(0, True), (1, False), (2, True)]
("alice", "carol")  [(0, True)]
("bob", "dave")     [(1, True)]
("carol", "erin")   [(2, True), (2, False)]

is_following("alice", "bob", 1)    版本不超过 1：(0, True)、(1, False)  →  False
is_following("carol", "erin", 2)   版本不超过 2：(2, True)、(2, False)  →  False
```

`unfollow("alice", "dave")` 没有追加任何项，因为这个用户对本来就不是边。`grace` 在快照 2 之后才注册，`_joined["grace"] == 3`，所以在快照 2 上查询她会报错。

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

<details>
<summary>English Original</summary>

The first idea is to copy every user's followee set on each `snapshot()` and answer queries from the copy:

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

</details>

### Part 2

**索引**：列表查询需要在不查看网络其余部分的前提下，找出在快照 `s` 上可能是边的用户对。我们在同一个 `SocialNetwork` 类上原地扩展，为每个用户维护两个索引：`_out[u]` 记录 `u` 曾经关注过的所有人，`_in[v]` 记录曾经关注过 `v` 的所有人。每次 `follow` 用 O(1) 时间把 `followee` 加进 `_out[follower]`、把 `follower` 加进 `_in[followee]`；`unfollow` 什么也不删，因为更早的快照里可能还有这条边。所以 `u` 在任何快照上关注的人都在 `_out[u]` 里，此外可能还有一些在那个快照上并没有被 `u` 关注的人。两个索引都在 `add_user` 中初始化为空集合，所以查询时可以直接用下标访问，不会插入缺失的键。

**`get_following(u, s)`**：`_following_at` 从 `_out[u]` 中留下 Part 1 的 `_state((u, v), s)` 为真的那些 `v`，`get_following` 再把它们排序，因为集合没有可靠的顺序；`get_followers` 对 `_in[u]` 做同样的事。整个过程只读 `u` 自己的索引，不碰网络的其余部分。例子里，Part 2 的调用之后 `_out["carol"]` 里有 `alice`、`bob`、`dave`、`erin` 和 `frank`，但这些用户对在快照 2 上都不是边（`carol -> erin` 在快照 2 之前就取消了，其余的都是快照 2 之后才关注的），所以 `get_following("carol", 2)` 返回 `[]`。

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

<details>
<summary>English Original</summary>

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

</details>

### Part 3

**计分**：在快照 `s` 上，对 `user_id` 关注的每个用户 `f`，`f` 所关注的每个用户 `c` 都在 `Counter` 类型的 `score` 里计 1 分。`c` 在 `f` 的关注列表里最多出现一次，所以 `c` 的总分正好等于关注它的不同 `f` 的人数，也就是它的得分。如果 `c` 就是 `user_id` 本人，或者在 `direct`（`user_id` 关注的用户集合）里，它就不是候选用户，不计分。

**排序**：最好的候选用户得分最高，得分相同时用户 id 最小，所以它的键 `(-score[c], c)` 最小。`heapq.nsmallest(k, ...)` 在 O(C log k) 时间内从 C 个候选用户里取出键最小的 k 个，不必把所有候选用户排序；k 不小于 C 时返回全部候选用户。

例子里，`recommend("alice", 3, 2)` 从 `direct = {"bob", "carol"}` 出发。`bob` 给 `dave` 和 `erin` 各计 1 分。`carol` 关注的人里，`alice` 是 `user_id` 本人，`bob` 在 `direct` 里，所以只有 `dave` 和 `frank` 各计 1 分。三个键是 `(-2, "dave")`、`(-1, "erin")` 和 `(-1, "frank")`，最小的两个给出 `["dave", "erin"]`。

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

<details>
<summary>English Original</summary>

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

</details>

### Part 4

**哪些用户对可能不同**：记两个快照 id 中较小的为 `lo`、较大的为 `hi`。一个用户对在某个快照上的状态，由它版本不超过该快照 id 的最后一次变更决定。如果它没有版本落在 `(lo, hi]` 内的变更，那么它版本不超过 `hi` 的最后一次变更，也就是它版本不超过 `lo` 的最后一次变更，所以它在两个快照上的状态相同。只有版本落在 `(lo, hi]` 内的变更所涉及的用户对才可能不同，这些变更就是快照 `lo` 创建之后、快照 `hi` 创建之前做的那些调用。

**日志**：`_update` 把每次变更的用户对追加到一个全局列表 `_log` 里，`snapshot()` 把日志当时的长度追加到 `_log_end`。它只多追加一个整数，所以 `snapshot()` 仍然是 O(1)。`_log` 只增不减，所以快照 `s` 之前做的变更正好是 `_log[:_log_end[s]]`，要找的变更就是切片 `_log[_log_end[lo]:_log_end[hi]]`。

**`diff(snapshot_a, snapshot_b)`**：切片里每个不同的用户对，无论变了多少次，都只检查一次：用 Part 1 的 `_state` 分别求出它在 `snapshot_a` 和 `snapshot_b` 上的状态。只在 `snapshot_b` 上是边的放进 `added`，只在 `snapshot_a` 上是边的放进 `removed`，两边状态相同的（比如删除后又恢复的边）哪个列表都不进。状态取的是 `snapshot_a` 和 `snapshot_b` 上的，而不是 `lo` 和 `hi` 上的，所以 `diff(1, 0)` 返回的正好是 `diff(0, 1)` 的两个列表互换。切片里有 c 次变更时，开销是 O(c log h) 再加上结果排序的时间，与图的规模无关。

例子的日志，按快照切开：

```text
_log_end[0] = 2    _log[0:2]   ("alice", "bob"), ("alice", "carol")
_log_end[1] = 4    _log[2:4]   ("alice", "bob"), ("bob", "dave")
_log_end[2] = 7    _log[4:7]   ("alice", "bob"), ("carol", "erin"), ("carol", "erin")
_log_end[3] = 12   _log[7:12]  ("bob", "erin"), ("carol", "dave"), ("carol", "frank"), ("carol", "bob"),
                               ("carol", "alice")
```

`diff(1, 2)` 读的是 `_log[4:7]`：`("alice", "bob")` 在快照 1 上不是边，在快照 2 上是边，所以放进 `added`；`("carol", "erin")` 在两个快照上都不是边，哪个列表都不进。

下面是合并了 Parts 1–4 的完整可运行 `SocialNetwork` 实现。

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

各方法的开销见下表。表中 h 是单个有序对 `(follower, followee)` 的变更次数；D(u) 是 `u` 曾经关注过的用户数（对 `get_followers` 来说，是曾经关注过 `u` 的用户数）；r 是结果的长度；C 是候选用户个数；c 是两个快照之间的变更次数。

| 方法 | 时间 |
| --- | --- |
| `add_user`、`follow`、`unfollow`、`snapshot` | 期望 O(1) |
| `is_following` | O(log h) |
| `get_following(u, s)`、`get_followers(u, s)` | O(D(u) log h + r log r) |
| `recommend(u, s, k)` | O((D(u) + 所有关注对象 f 的 D(f) 之和) log h + C log k) |
| `diff(a, b)` | O(c log h + r log r) |

每次调用增加 O(1) 内存，所以总内存随调用次数线性增长。

<details>
<summary>English Original</summary>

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

</details>

### 追问

- 用写时复制（copy-on-write）代替每条边的历史：各个快照共享每个用户的关注集合；创建快照之后，第一次写某个集合时只拷贝这一个集合。从用户到集合的映射用持久化映射（persistent map）实现，外层映射也就不用拷贝。这样列表查询可以直接读现成的集合，代价是那次拷贝。
- 并发：查询只读，所以可以用读写锁（read-write lock）让查询同时进行，`follow`、`unfollow` 和 `snapshot` 则独占这把锁。已经创建好的快照只依赖之后不会再改变的条目，所以如果列表和索引都只追加，并且能安全地发布/原子更新列表长度，读线程完全不需要加锁。
- 按时间点查询：如果每次 `follow`/`unfollow` 都带一个非降序的时间戳 `t`，而且查询可以问任意 `t`，就把 `t` 当作版本，用同样的历史和 `bisect_right` 回答。同一个 `t` 上的两次调用以后一次为准，和这里同一版本内的两次变更一样。
- 如果一个用户对很多账号先关注、后取消关注，`get_following` 就要检查许多已经失效的用户对。为每个用户维护一份变更日志，每隔若干次变更存一份完整列表，可以限制这部分开销。
- 同样的“每个 key 一份历史”也能实现带版本的集合（`add`、`remove`、`snapshot`，以及查询某个快照上的成员），或者带版本的键值存储（`set`，以及按快照 id 查询的 `get`）。
- `recommend` 可以给每个中间用户加权，比如按关注该用户的时间远近；也可以把计数步骤再做一次，得到三跳推荐。

<details>
<summary>English Original</summary>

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

</details>

<details>
<summary>面试复盘与拓展笔记（设计思路、易错点、测试、CoW 与并发）</summary>

#### 1. 一句话设计思路与核心考点

**一句话总结（中文）**：用全局版本号和每条边的只追加变更历史（配合 `bisect_right` 查询）替代拷贝整图，再外挂按用户的只增不删邻接索引和按时间的全局变更日志，让写操作与快照保持 `O(1)`，所有查询都先缩小候选集再回查历史状态。

> "Instead of copying the graph, we treat `snapshot()` as an `O(1)` version bump, store append-only `(version, state)` histories per edge with binary search as the single source of truth, and layer append-only per-user and global-log indices on top to narrow candidates for list, recommendation, and diff queries."

本题本质上是**多版本数据结构设计 + 渐进式工程扩展**（相当于把 Snapshot Array / TimeMap 放到有向图上，也是数据库 MVCC / 只追加日志的缩影）：

- **逻辑语义 vs 物理存储**：快照 `s` 逻辑上定格了“已注册用户集合”和“所有关注边的瞬时状态”；但物理上 `snapshot()` 什么图数据都不拷贝，只把 `_n_snapshots` 加 1。
- **单一真相来源（Source of Truth）**：`_joined`（用户只增不删，存注册版本整数）+ `_history`（每条边的 `(version, state)` 只追加列表，版本天然非降序，`hist[-1][1]` 即当前最新状态）。
- **后续 Part 只叠加只追加的轻量索引**：Part 2 挂按点索引 `_out` / `_in`；Part 4 挂按时间索引 `_log` / `_log_end`；所有查询最终都回到 `_state` 验真。

| Part | 核心考点 | 关键技巧 |
| --- | --- | --- |
| Part 1 | 存变更而非存全量、零拷贝 `O(1)` 快照、二分查找 | 全局版本号 + `(version, state)` 历史；`bisect_right` 找最后一个 `<= s` |
| Part 2 | 多版本下的辅助索引（避免扫全图） | 双向只增不删候选集 `_out` / `_in`（`unfollow` 不能删），查时按快照过滤并排序 |
| Part 3 | 图的两跳遍历 + 计数 + Top-K | `set` 做 `O(1)` 排除自身/已关注、`Counter` 计分、`(-score, uid)` 多关键字排序 |
| Part 4 | 按变更量而非图规模扩展 | 全局日志 `_log` + 快照偏移量 `_log_end[s]` 切片去重，比较首尾净状态 |

面试官重点看的 4 个工程信号：渐进式扩展与抽象复用（拆开 `_check` 与 `_state`）、边界条件严谨性、读写与空间 Trade-off 意识、系统延伸能力（CoW、并发、时间戳、checkpoint、迁移到 versioned set / KV store）。

#### 2. 设计 Trade-off 与历史累计度数 `D(u)`

一句话概括：**用读开销和只增不删的历史内存，换取写操作与 `snapshot()` 全部 `O(1)` 零拷贝**（偏向 write/snapshot-heavy，而非极致 read-heavy）。

| 维度 | 得到的收益 | 付出的代价 |
| --- | --- | --- |
| 写 & 快照 vs 单点读 | `add_user` / `follow` / `unfollow` / `snapshot` 全 `O(1)`、零拷贝 | `is_following` 从全量拷贝版的 `O(1)` 变成 `O(log h)` |
| 列表查询（Part 2/3） | 不扫全图，索引维护 `O(1)` | 扫的是历史累计度数 `D(u)` 而非当前活跃度数 `r` |
| 快照 `diff`（Part 4） | 与整图规模解耦，只看两快照间变更 | 随总变更次数 `c` 而非净变化量 `r` 增长（反复翻转仍要扫完切片） |
| 内存 | 不按 `快照数 × 图规模` 爆炸，每次调用仅增 `O(1)` | 只增不删，内存随累计操作数持续增长（回收需另做 GC / compaction） |
| 并发与扩展 | 旧快照不可变、只追加，天然利于并发读 | 多个结构需保证写操作原子一致；删旧快照/压缩历史更复杂 |

**如何理解 `D(u)` 的代价**：

- **当前活跃度数 `r`**：快照 `s` 那一刻 `u` 实际正在关注的人数（返回结果长度）。
- **历史累计度数 `D(u)`**：`u` 从古至今曾经关注过的所有不同用户总数（即 `len(_out[u])`），包含**早已取关的**以及**在快照 `s` 之后才关注的**。
- **极端例子**：`alice` 在 `s0` 关注 10 万人，在 `s1` 全部取关。查 `get_following("alice", s1)` 时 `r = 0`，但因为 `unfollow` 不能从 `_out["alice"]` 删人（否则回查 `s0` 会丢数据），仍要把 `D(alice) = 100,000` 个人逐个二分检查一遍才返回 `[]`。反过来在 `s0` 只关注 1 人、后来关注 10 万人，回查 `s0` 同样要扫 10 万人。
- **优化思路**：若单用户高频关注/取关（high churn，`D(u) >> r`），可为每个用户维护变更日志，每隔 `B` 次变更存一份完整关注集合（checkpoint），查询时从最近 checkpoint 回放最多 `B` 条变更。

**常用英文表达**：读多写少 = `read-heavy` / `read-heavy, write-light` / `high read-to-write ratio` / `read-mostly`；写多读少 = `write-heavy`。

> "We trade `O(log h)` point lookups, `D(u)`-based list scans on high-churn users, and append-only memory growth for `O(1)` writes, `O(1)` zero-copy snapshots, and change-proportional diffs. If the workload is read-heavy, I'd consider copy-on-write or periodic checkpoints instead."

#### 3. 高频实现细节与易错点

- **`snapshot_id` 边界必须是 `>= _n_snapshots`**：`_n_snapshots`（建议不要命名为易歧义的 `_sp_id`）表示已创建快照总数 / 下一个尚未创建的草稿版本号。每次 `snapshot()` 先 `+= 1` 再返回旧值，因此合法范围是半开区间 `[0, _n_snapshots)`。

  | 时刻 | 已返回的快照 ID | 当前 `_n_snapshots` | 合法 `snapshot_id` |
  | --- | --- | :---: | --- |
  | 刚初始化 | 无 | 0 | 空（查 0 必须报错） |
  | 第 1 次 `snapshot()` 后 | 0 | 1 | `{0}` |
  | 第 3 次 `snapshot()` 后 | 0, 1, 2 | 3 | `{0, 1, 2}`（查 3 必须报错） |

- **`bisect_right` 用法与 `idx == 0` 边界**：完整签名为 `bisect.bisect_right(a, x, lo=0, hi=len(a), *, key=None)`（Python 3.10+）。`key` 是 keyword-only 参数，必须写 `key=lambda e: e[0]`（按位置传会被当成 `lo` 报 `TypeError`）。它返回第一个 `> x` 的下标，因此找“最后一个 `<= x`”要用 `hist[idx - 1][1] if idx > 0 else False`——漏判 `idx > 0` 会在空列表上 `IndexError`，或在所有变更都晚于 `s` 时误读成 `hist[-1]`。（对比：`bisect_left` 找第一个 `>= x`。）
- **内部遍历必须调 `_state`，不能用 `is_following` 替代**：`_out` / `_in` / `_log` 不分版本，会混入“未来才注册的用户”。例如拍完 `s0` 后注册 `grace` 并执行 `follow("alice", "grace")`，再回查合法的 `get_following("alice", s0)`：若内部调 `is_following("alice", "grace", 0)`，会先触发 `_check` 发现 `grace` 在 `s0` 时未注册而直接抛 `ValueError`；调 `_state` 则不校验 `grace` 的注册时间，在 `[(1, True)]` 中查 `<= 0` 得到 `idx = 0`，安静返回 `False`。因此应把**对外校验** `_check(snapshot_id, *users)` 与**内部纯查询** `_state` 拆开，Part 2/3/4 统一复用。（Part 3 中 `f` 已确认在 `s` 时被关注，当时必定已注册，所以不会触发该问题；但抽一个不排序的 `_following_at` 可省掉内层多余的 `sorted()`。）
- **`defaultdict` vs 普通 `dict`**：
  - `defaultdict` 只有 `d[k]` 下标访问会触发 `__missing__` 自动插入；`d.get(k)` 和 `k in d` 不会。
  - `_joined` **不要用** `defaultdict`：它存的是标量、写入是直接赋值，用 `defaultdict` 零收益；`defaultdict(int)` 默认 `0` 与版本 0 注册的用户冲突，改成 `lambda: -1` 也会让 `-1 <= s` 判反，而且一旦误用 `[]` 就会把未注册用户悄悄插入字典、破坏后续 `in` 判断。英文一句话：

    > "With a `defaultdict`, an accidental `[]` lookup silently inserts missing users, and since `_joined` stores scalars rather than containers, a plain `dict` gives us zero-risk existence checks."
  - `_history` 可以用 `defaultdict(list)` 简化写入，但**读路径必须坚持 `.get(key, ())`**，避免只读查询或 no-op 插入大量空列表（也避免并发读变成写）。
  - Part 2 的 `_out` / `_in` 同样完全可以用普通 `dict`：最干净的做法是在 `add_user` 里直接初始化 `self._out[u] = set()` 和 `self._in[u] = set()`（仍为 `O(1)`，读写都能直接用 `[]`）；或者按需 `.setdefault(..., set())` + `.get(..., ())`。
- **按 Part 原地演进 `_update`（不预先拆钩子）**：面试是一个 Part 接着一个 Part 写的，Part 1 只需在 `_update` 里更新 `_history`；到 Part 2 再补上 `_out` / `_in`（在 `add_user` 初始化空集合，仅 `state=True` 时 `.add()`，取关不删）；到 Part 4 再补上 `_log.append(...)` 和 `snapshot()` 里的 `_log_end.append(len(self._log))`，全程维护同一个 `SocialNetwork` 类，不必预先拆 `_set_edge` 或写同名子类。
- **Part 3 `recommend` 的三个细节**：
  - `direct = set(...)` **不是为了去重**（`_out` 本身是 `set`，结果已去重），而是把内层 `c not in direct` 从 `list` 的 `O(d)` 降到 `O(1)`，避免两跳时退化成 `O(d^3)`。
  - 直接迭代 `Counter`（`dict` 子类）遍历的是 key（`str`），`key=lambda c: (-scores[c], c)` 只用于比较，因此 `sorted(scores, ...)` 和 `heapq.nsmallest(k, scores, ...)` 返回的本来就是 `list[str]`。`sorted(...)[:k]` 为 `O(C log C)`，更直观；`heapq.nsmallest` 为 `O(C log k)`，在 `k << C` 时更优。
  - `if k <= 0: return []` 必须放在 `self._check(snapshot_id, user_id)` **之后**：既保证非法参数在 `k == 0` 时仍抛 `ValueError`，也防止 `sorted(...)[:k]` 在 `k < 0` 时变成“去掉末尾 `|k|` 个元素”。
- **同版本内多次翻转压缩（可选优化）**：单线程下若 `hist and hist[-1][0] == self._n_snapshots`，可直接覆写 `hist[-1] = (self._n_snapshots, state)`，让每个版本最多留 1 条记录；但在下方无锁读方案中应保持纯 append-only，避免并发读写同一槽位。

#### 4. 测试用例设计与对拍测试

面试时先报 5 维框架，再点出每个 case 专门抓什么 bug：**核心流程 → 快照时序/隔离 → 边界与 No-op → 异常契约 → 性能/复杂度**。

| 范围 | 维度 | 代表性 Case | 专门抓什么 Bug |
| --- | --- | --- | --- |
| Part 1 | 核心与方向 | `a -> b` 拍 `s0`、取关拍 `s1`、再关注拍 `s2`；查 `is_following(b, a, s0)` 为 `False` | 基本读写、快照递增、有向边写反 |
| Part 1 | 快照时序 | `s0` 后才关注（查 `s0` 为 `False`）；同区间 `follow -> unfollow` / 三次翻转；连续空快照 | `idx == 0` 误读 `hist[-1]`、误用 `bisect_left`、版本错位 |
| Part 1 | No-op / 边界 | 自关注、重复 `follow`、取关不存在的边、无交互用户对 | 漏判 no-op 写入脏历史 |
| Part 1 | 异常与性能 | 重复 `add_user`、未注册用户、`snapshot_id` 为 `-1` / 初始 `0` / 等于 `_n_snapshots`、后注册用户查旧快照；2 万边连拍数百次 `snapshot()` | `>` 漏写 `=`、漏校验、`snapshot()` 偷拷整图 |
| Part 2 | 方向/排序/去重 | 乱序插入验证升序；反复关注取关后无重复；分别核对 `following` 与 `followers` | `_in`/`_out` 写反、忘 `sorted()`、未去重 |
| Part 2 | 历史与跨快照新用户 | 取关后回查旧快照仍在；**拍 `s0` → 注册 `grace` → 与 `alice` 互关 → 回查 `s0` 列表** | `unfollow` 误删索引、内部误调 `is_following` |
| Part 2 | 瞬时边/空集/性能 | 两快照间关注又取关；孤立用户返回 `[]`；大图上查低度数用户 | 未按状态过滤、空用户 `KeyError`、偷扫全图 |

**对拍测试（Differential Testing）**：写一个很慢但一眼确认没错的暴力版（oracle，每次 `snapshot()` 直接拷贝 `users` 和 `edges`），用固定随机种子在**小用户池**（如 6 人，让碰撞高频发生）上生成大量随机操作，快照 ID 故意覆盖 `[-1, n_snaps]`，把返回值和 `ValueError` 统一打包后逐次 `assert` 优化版与暴力版一致。它极擅长抓多步交错的冷门 bug（如“后注册用户回查旧快照”），但只测小规模正确性、不能替代性能测试，也抓不到题意理解错误。完整实现见下方「验证代码（可运行）」中的 `NaiveNetwork` 与 `random_cross_check`。

#### 5. Copy-on-Write（写时复制）展开

核心思想：**复制时先不真拷，大家共享同一份数据；只要只读就永远零拷贝，直到有人真正要写时，才把要改的那一小块拷贝出来再改。**

- 拍快照 `s0` 时，`s0` 与当前图共享每个用户的关注 `set`。
- 快照后 `alice` 首次修改：只拷贝 `alice` 的 `set` 并在新副本上改，`s0` 仍指向旧集合；未改动的 `dave` 继续共享、零拷贝。同一快照区间内 `alice` 再次修改时，新副本尚未被共享，可直接原地改。
- 外层 `user -> set` 若每次快照浅拷贝会花 `O(V)`，可配合持久化映射（persistent map），只复制被修改路径（约 `O(log V)`）。

| 方案 | 什么时候拷贝 | 特点与适用场景 |
| --- | --- | --- |
| 全量拷贝 | `snapshot()` 时全拷 | 读 `O(1)` 最快，但快照 `O(V + E)`；仅适合极小图、极少快照 |
| Copy-on-Write | 快照后首次修改某块时只拷该块 | 列表查询直接读现成 `set`，首次写有拷贝尖峰；适合 read-heavy |
| 按边历史（本题） | 永远不拷，只追加变更 | 写与快照均 `O(1)`，读需二分/过滤；适合 write/snapshot-heavy |

常见工程实例：Linux `fork()`、APFS / ZFS 文件系统快照、Redis `BGSAVE`、Docker 镜像分层。

#### 6. 并发（Concurrency）展开：三层递进方案

**不加锁时的 3 类竞态**：

1. **`follow` 与 `snapshot` 交错（最致命）**：线程 A 读到 `_n_snapshots = 2` 尚未写入，线程 B 先执行 `snapshot()` 返回 2 并记下 `_log_end[2]`，随后 A 才写入 `(2, True)` 与 `_log`——已定格的快照 2 被事后篡改，且 `diff` 会漏边。
2. **写-写竞态**：两线程同时 `follow(a, b)` 都看到 `False` 而重复追加；或 `_history` / `_out` / `_in` / `_log` 只更新一半。
3. **读-写竞态**：读线程遍历 `self._out[u]`（`set`）时写线程 `.add(v)`，触发 `RuntimeError: Set changed size during iteration`。

**第 1 层：全局互斥锁（`threading.Lock`）**。所有读写方法统一 `with self._lock:`，最简单、无死锁、跨结构天然原子；缺点是读-读也串行，read-heavy 吞吐低。

**第 2 层：读写锁（Read-Write Lock，面试主推基线）**。规则是**读-读共享，只要有写（读-写、写-写）就互斥**（像黑板房：多人可同时看，改黑板必须清场关门）。

| 当前持有 \ 新请求 | 读锁（共享） | 写锁（独占） |
| --- | --- | --- |
| 无人持有 | 允许 | 允许 |
| 读锁 | 允许（并发读） | 等待所有读结束 |
| 写锁 | 等待写结束 | 等待写结束 |

- 共享读锁：`is_following`、`get_following`、`get_followers`、`recommend`、`diff`（必须严格只读，禁用 `defaultdict[]`）。
- 独占写锁：`add_user`、`follow`、`unfollow`、**`snapshot`**（`snapshot` 必须拿写锁，以和在途写操作划清原子分界线并同步更新 `_log_end`）。
- 两个通用坑：**写者饥饿**（用写优先策略：有写者排队就拦住新读者）与**锁升级死锁**（持读锁时别直接申请写锁）。Python 标准库无内置 `RWLock`，可用 `threading.Condition` 实现，并用 Wrapper 包装 `SocialNetwork`：

```python3
import threading
from contextlib import contextmanager


class RWLock:
    """Writer-preferring read-write lock (non-reentrant)."""

    def __init__(self) -> None:
        self._cond = threading.Condition(threading.Lock())  # 仅保护下面 3 个状态变量
        self._readers = 0
        self._writing = False
        self._waiting_writers = 0

    @contextmanager
    def read_lock(self):
        with self._cond:
            while self._writing or self._waiting_writers > 0:  # 写优先，防写者饥饿
                self._cond.wait()
            self._readers += 1
        try:
            yield  # 必须在 with self._cond 外面，否则读者之间无法并发
        finally:
            with self._cond:
                self._readers -= 1
                if self._readers == 0:
                    self._cond.notify_all()

    @contextmanager
    def write_lock(self):
        with self._cond:
            self._waiting_writers += 1
            try:
                while self._writing or self._readers > 0:
                    self._cond.wait()
                self._writing = True
            finally:
                self._waiting_writers -= 1
                if not self._writing and self._waiting_writers == 0:
                    self._cond.notify_all()  # 防止 wait() 被异常打断后读者永远干等
        try:
            yield
        finally:
            with self._cond:
                self._writing = False
                self._cond.notify_all()


class ThreadSafeSocialNetwork:
    """Zero-intrusion wrapper; avoids re-entrant read-lock deadlock."""

    def __init__(self) -> None:
        self._net = SocialNetwork()
        self._rw = RWLock()

    def add_user(self, user_id: str) -> None:
        with self._rw.write_lock():
            self._net.add_user(user_id)

    def follow(self, follower: str, followee: str) -> None:
        with self._rw.write_lock():
            self._net.follow(follower, followee)

    def unfollow(self, follower: str, followee: str) -> None:
        with self._rw.write_lock():
            self._net.unfollow(follower, followee)

    def snapshot(self) -> int:
        with self._rw.write_lock():
            return self._net.snapshot()

    def is_following(self, follower: str, followee: str, snapshot_id: int) -> bool:
        with self._rw.read_lock():
            return self._net.is_following(follower, followee, snapshot_id)

    def get_following(self, user_id: str, snapshot_id: int) -> list[str]:
        with self._rw.read_lock():
            return self._net.get_following(user_id, snapshot_id)

    def get_followers(self, user_id: str, snapshot_id: int) -> list[str]:
        with self._rw.read_lock():
            return self._net.get_followers(user_id, snapshot_id)

    def recommend(self, user_id: str, snapshot_id: int, k: int) -> list[str]:
        with self._rw.read_lock():
            return self._net.recommend(user_id, snapshot_id, k)

    def diff(self, snapshot_a: int, snapshot_b: int):
        with self._rw.read_lock():
            return self._net.diff(snapshot_a, snapshot_b)
```

`RWLock` 实现的 5 个关键点（“黑板房 + 门口登记台”模型）：

- **`_cond` 只是登记台小锁**：只保护 `_readers` / `_writing` / `_waiting_writers` 的读写瞬间；`yield` 必须放在 `with self._cond:` 外面，否则读锁会退化成普通互斥锁。
- **`wait()` 的三件事**：自动释放内部小锁 → 挂起等待 → 被唤醒后重新抢回小锁再继续。
- **用 `while` 而非 `if`**：被 `notify_all()` 叫醒不代表条件已满足（例如 R1 离开同时叫醒 W1 和 R2，R2 看到 `_waiting_writers > 0` 或 `_writing` 必须睡回去），同时防虚假唤醒。
- **用 `notify_all()` 而非 `notify()`**：读者和写者共用一个 `Condition`，若 `notify()` 只叫醒了排队的读者，它看到写者排队又睡回去，写者会永远没人唤醒。
- **防读锁重入死锁 + 异常安全**：`yield` 外包 `try ... finally` 保证业务抛 `ValueError` 时仍释放锁。同时，若直接在类内给 `recommend()` 和 `get_following()` 都加非重入写优先读锁，当 R 持读锁进入 `recommend`、W 排队（`_waiting_writers = 1`）、R 再调 `get_following` 二次申请读锁时会死锁——因此要么用上面的 Wrapper，要么遵守“只在公开方法加锁，内部一律调不加锁的 `_following_at` / `_state`”。

**第 3 层：单写者 + 无锁读（Lock-free Readers，进阶加分项）**。一旦快照 `s` 创建完成，所有 `version <= s` 的数据彻底冻结（像只往后写、绝不涂改前页的账本）；写线程之间仍用一把锁串行化，读线程完全不加锁，需同时满足 4 个条件：

1. **严格发布顺序（release / acquire）**：写操作先写完 `_history` / `_out` / `_in` / `_log`；`snapshot()` 先追加 `_log_end`，**最后一步**才原子 `release` 更新 `_n_snapshots += 1`。读线程**第一步**原子 `acquire` 读 `_n_snapshots` 并确认 `s < _n_snapshots`，防止多核 CPU/编译器重排导致读到半成品快照。
2. **按已发布长度 `n` 截断读取**：写时先填 `buf[n]` 再原子 `release` 更新 `len = n + 1`；读时先 `acquire` 读 `n`，只在 `[0, n)` 内 `bisect_right(..., hi=n)`。所有 `<= s` 的记录必定在 `[0, n)` 内，多出来的 `> s` 记录不影响结果；`diff(a, b)` 的 `_log[_log_end[lo]:_log_end[hi]]` 同理已冻结。
3. **改造不支持并发读写的底层容器**：
   - `_out` / `_in`：拆成写侧 `set`（锁内去重）+ 读侧只追加 `list`（按已发布长度遍历），避开 `set` 并发 rehash。
   - 动态数组（如 C++ `vector`）：用**分段数组**（chunked array）防止扩容释放旧内存导致悬空指针；有 GC 的语言可“拷新数组 + 原子换引用”。
   - 外层哈希表：改用并发哈希表（如 Java `ConcurrentHashMap`、Rust `DashMap`、C++ RCU/无锁 map）。
4. **严禁原地修改**：不要做“同版本覆写 `hist[-1]`”，否则无锁读者读到该槽位在 C++/Rust 中仍是 data race；坚持纯 append-only。

| 维度 | 第 2 层：RWLock | 第 3 层：单写者 + 无锁读 |
| --- | --- | --- |
| 读被写阻塞？ | 会（写时或写者排队时） | 不会，读吞吐随核数扩展 |
| 写被慢读阻塞？ | 会（慢 `recommend` 会卡住 `follow`/`snapshot`） | 不会，写者只与其他写者互斥 |
| 实现难度 | 低（几十行，易验证） | 高（依赖内存模型与并发容器） |
| 回收旧快照（GC） | 拿写锁直接删 | 难，需活跃读者水位线 / RCU / epoch 回收 |

**补充**：若写也要并发，可按边/用户做分片锁，让 `follow`/`unfollow` 持快照共享锁、`snapshot()` 持快照独占锁（等在途写排空），`_log` 追加单独加锁，但仅在写吞吐真成瓶颈时才值得。在带 GIL 的 CPython 中，多线程对纯 CPU 读无多核加速，但**仍必须加锁**保证跨语句逻辑原子性；面试里代码写到第 2 层 `RWLock`，第 3 层作为 C++/Java/Rust/Go 生产级（数据库 MVCC）思路口头展开即可。

</details>

<details>
<summary>验证代码（可运行）</summary>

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
