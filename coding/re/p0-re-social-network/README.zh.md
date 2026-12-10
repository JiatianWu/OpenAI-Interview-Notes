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

### Part 1 —— 关注、取消关注与快照

`snapshot()` 第一次调用返回 0，之后每次调用的返回值比上一次大 1。快照包含在它之前做的所有变更，不包含在它之后做的任何变更。如果一条边在两个快照之间变了好几次，只看它在后一个快照创建那一刻的状态。

`snapshot()` 必须在 O(1) 时间内完成，并且不能拷贝图：边的集合不能拷贝，任何用户的关注集合也不能拷贝。`add_user`、`follow` 和 `unfollow` 的期望时间（expected time）是 O(1)；`is_following` 是 O(log h)，h 是这一对用户的变更次数。每次调用最多增加 O(1) 的内存。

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

### Part 3 —— 两跳推荐

以下定义都针对快照 `s`，关注关系都按 `s` 上的状态计算。`user_id` 的关注对象所关注的用户，都是 `user_id` 的*候选人*（candidate），但 `user_id` 自己和 `user_id` 已经关注的人除外。候选人的*得分*（score）是：`user_id` 的关注对象里，有多少个不同的人关注了这个候选人。

`recommend(user_id, snapshot_id, k)` 返回快照 `snapshot_id` 上 `user_id` 排名前 k 的候选人：按得分从高到低排列，得分相同时按用户 id 升序排列。候选人不足 k 个时，返回的列表也不足 k 个。抛出 `ValueError` 的条件和 `is_following()` 相同。

```py
class SocialNetwork:
    def recommend(self, user_id: str, snapshot_id: int, k: int) -> list[str]:
        """The k best candidates for user_id at snapshot snapshot_id, ranked by score
        descending, ties broken by user id ascending. Returns fewer than k entries if fewer
        candidates exist. Raises ValueError under the same conditions as is_following()."""
```

例子：在快照 3 上，`alice` 关注 `bob` 和 `carol`，`bob` 关注 `dave` 和 `erin`，`carol` 关注 `alice`、`bob`、`dave` 和 `frank`。`recommend("alice", 3, 2)` 返回 `["dave", "erin"]`：`bob` 和 `carol` 都关注 `dave`（得分 2），只有 `bob` 关注 `erin`（得分 1）。`frank` 也是 1 分，但 `erin` 的用户 id 更小，排在 `frank` 前面。`carol` 也关注了 `bob`，但 `alice` 已经关注 `bob`，所以 `bob` 不是候选人。候选人一共只有三个，所以 `recommend("alice", 3, 5)` 返回 `["dave", "erin", "frank"]`。在快照 2 上，`alice` 关注 `bob` 和 `carol`，`bob` 只关注 `dave`，`carol` 谁也没关注，所以 `recommend("alice", 2, 5)` 返回 `["dave"]`。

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

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事。第一，查询还没创建的快照，或者查询在那个快照上还没注册的用户时，应该报错，还是回答“没有这条边”。这里选择报错，和 `follow()` 遇到未知用户时的做法一致。第二，比较两个快照时输出什么。这里输出两个排好序的列表，并且只根据两个快照上的状态计算。

### Part 1

最先想到的做法是：每次 `snapshot()` 都把每个用户的关注集合拷贝一份，查询时读这份拷贝：

```py
def snapshot(self) -> int:
    self._snapshots.append({u: set(vs) for u, vs in self._following.items()})  # O(n + m) per call
    return len(self._snapshots) - 1
```

这样查询是 O(1)，但图有 n 个用户、m 条边时，每个快照都要花 O(n + m) 的时间和内存。对一张几乎不变的图创建 s 个快照，就要占用 O(s (n + m)) 的内存，这正是题目禁止的那种拷贝。（只拷贝外层字典甚至是错的：字典里的集合仍然是实时状态里的那些对象。）

这份拷贝的大部分内容都和上一份重复，因为两个快照之间只有少数几条边会变。所以我们不存状态，而是存变更。一次变更的*版本*（version）是在它之前已经创建的快照个数。于是快照 `s` 包含的正好是版本不超过 `s` 的那些变更。要知道一条边在快照 `s` 上的状态，就找它版本不超过 `s` 的最后一次变更，取那次变更设置的状态；没有这样的变更，就不是边。对每个曾经是边的用户对，我们记下它每次变更的版本，以及每次变更后的状态。版本只会按非降序追加，所以每个列表天然有序，`bisect_right` 能在 O(log h) 内找到那最后一次变更。`snapshot()` 只需要把版本计数器加一。每个用户只需要记一个数：它注册时的版本。这个数不超过 `s` 时，这个用户属于快照 `s`。

```python
import bisect


class SocialNetwork:
    def __init__(self):
        self._joined = {}    # user -> version at which it was registered
        self._versions = {}  # (follower, followee) -> versions of its changes, non-decreasing
        self._states = {}    # (follower, followee) -> state after each of those changes
        self._n_snapshots = 0  # also the version of a change made now

    def add_user(self, user_id: str) -> None:
        """Registers a new user. Raises ValueError if user_id already exists."""
        if user_id in self._joined:
            raise ValueError(f"user already exists: {user_id!r}")
        self._joined[user_id] = self._n_snapshots

    def _check(self, snapshot_id, *users):
        if not 0 <= snapshot_id < self._n_snapshots:  # warning: the current version is not a snapshot yet
            raise ValueError(f"unknown snapshot: {snapshot_id!r}")
        for user_id in users:
            if user_id not in self._joined or self._joined[user_id] > snapshot_id:
                raise ValueError(f"unknown user at snapshot {snapshot_id}: {user_id!r}")

    def _state(self, key, version):
        # we find the last change of the pair at or before this version
        versions = self._versions.get(key, [])
        i = bisect.bisect_right(versions, version)  # warning: bisect_right, a change with this very version counts
        return i > 0 and self._states[key][i - 1]  # warning: of several changes in one version, the last one wins

    def _set_edge(self, follower, followee, state):
        key = (follower, followee)
        self._versions.setdefault(key, []).append(self._n_snapshots)
        self._states.setdefault(key, []).append(state)

    def _update(self, follower, followee, state):
        if follower not in self._joined or followee not in self._joined:
            raise ValueError("unknown user")
        states = self._states.get((follower, followee))
        live = bool(states) and states[-1]  # the newest change is the live state, no search needed
        if follower == followee or live == state:  # warning: self-follow, repeated follow, unfollow of a non-edge are no-ops
            return
        self._set_edge(follower, followee, state)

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

列表查询需要在不查看网络其余部分的前提下，找出在快照 `s` 上可能是边的用户对。我们为每个用户建两个索引：它曾经关注过的所有人，以及曾经关注过它的所有人。每次变更用 O(1) 时间往两个索引里各加一项；取消关注时什么也不删，因为更早的快照里可能还有这条边。`get_following(u, s)` 用 Part 1 的二分查找（binary search）逐个检查 `u` 的索引里每一对在 `s` 上的状态，再把通过检查的用户排序。从这里开始，每个部分都写一个子类，继承上一个部分的类，类名仍然是 `SocialNetwork`。

```python
from collections import defaultdict


class SocialNetwork(SocialNetwork):
    def __init__(self):
        super().__init__()
        self._out = defaultdict(set)  # user -> users it has ever followed
        self._in = defaultdict(set)   # user -> users that have ever followed it

    def _set_edge(self, follower, followee, state):
        super()._set_edge(follower, followee, state)
        self._out[follower].add(followee)  # warning: kept after an unfollow, an earlier snapshot may hold the edge
        self._in[followee].add(follower)

    def _following_at(self, user_id, snapshot_id):
        return [v for v in self._out.get(user_id, ()) if self._state((user_id, v), snapshot_id)]

    def get_following(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users whom user_id followed at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""
        self._check(snapshot_id, user_id)
        return sorted(self._following_at(user_id, snapshot_id))  # warning: sets have no reliable order, we sort

    def get_followers(self, user_id: str, snapshot_id: int) -> list[str]:
        """Users who followed user_id at snapshot snapshot_id, sorted by user id ascending.
        Raises ValueError under the same conditions as is_following()."""
        self._check(snapshot_id, user_id)
        return sorted(u for u in self._in.get(user_id, ()) if self._state((u, user_id), snapshot_id))
```

### Part 3

在快照 `s` 上，对 `user_id` 的每个关注对象 `f`，`f` 关注的每个用户 `c` 都得一分。`c` 在 `f` 的关注列表里最多出现一次，所以 `c` 的总分正好等于关注它的不同 `f` 的个数，也就是它的得分。以 `(-score, user id)` 为键调用 `heapq.nsmallest`，可以在 O(C log k) 时间内从 C 个候选人里取出排名前 k 的，不必把所有候选人排序；k 不小于 C 时返回全部候选人。

```python
import heapq
from collections import Counter


class SocialNetwork(SocialNetwork):
    def recommend(self, user_id: str, snapshot_id: int, k: int) -> list[str]:
        """The k best candidates for user_id at snapshot snapshot_id, ranked by score
        descending, ties broken by user id ascending. Returns fewer than k entries if fewer
        candidates exist. Raises ValueError under the same conditions as is_following()."""
        # we give one point to every followee c of every followee f of user_id, all at snapshot_id
        # f lists each c at most once, so c's points count the distinct f that follow it
        self._check(snapshot_id, user_id)
        direct = set(self._following_at(user_id, snapshot_id))
        score = Counter()
        for f in direct:
            for c in self._following_at(f, snapshot_id):
                if c != user_id and c not in direct:  # warning: exclude the user itself and accounts it already follows
                    score[c] += 1
        return heapq.nsmallest(k, score, key=lambda c: (-score[c], c))  # warning: ties broken by user id ascending
```

### Part 4

只有在两个快照之间变更过的边，状态才可能不同。设 `lo < hi`，这些变更的版本落在 `(lo, hi]` 内，也就是快照 `lo` 创建之后、快照 `hi` 创建之前做的那些调用。我们把每次变更的用户对追加到一个全局日志里，并在每次创建快照时记下日志当时的长度，这样要找的变更正好是日志里的一个切片。对切片里每个不同的用户对，再用 Part 1 的二分查找分别求出它在两个快照上的状态。`snapshot()` 仍然是 O(1)：它只多追加一个整数。

```python
class SocialNetwork(SocialNetwork):
    def __init__(self):
        super().__init__()
        self._log = []      # the pair of every change, in call order
        self._log_end = []  # snapshot id -> len(self._log) when that snapshot was taken

    def _set_edge(self, follower, followee, state):
        super()._set_edge(follower, followee, state)
        self._log.append((follower, followee))

    def snapshot(self) -> int:
        """Records the current users and edges and returns the new snapshot's id: 0 on the
        first call, then 1, 2, ... Later calls never change what an earlier snapshot holds."""
        self._log_end.append(len(self._log))  # one integer, still O(1)
        return super().snapshot()

    def diff(self, snapshot_a: int, snapshot_b: int) -> tuple[list[tuple[str, str]], list[tuple[str, str]]]:
        """Returns (added, removed): the edges present at snapshot_b but not at snapshot_a, and
        the edges present at snapshot_a but not at snapshot_b, each as (follower, followee)
        pairs sorted ascending. Raises ValueError if snapshot() has not returned snapshot_a
        or snapshot_b."""
        self._check(snapshot_a)
        self._check(snapshot_b)
        # we only look at pairs changed after the earlier snapshot and before the later one
        lo, hi = sorted((snapshot_a, snapshot_b))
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

各方法的开销见下表。表中 h 是一对用户的变更次数；D(u) 是 `u` 曾经关注过的用户数（对 `get_followers` 来说，是曾经关注过 `u` 的用户数）；r 是结果的长度；C 是候选人个数；c 是两个快照之间的变更次数。

| 方法 | 时间 |
| --- | --- |
| `add_user`、`follow`、`unfollow`、`snapshot` | 期望 O(1) |
| `is_following` | O(log h) |
| `get_following(u, s)`、`get_followers(u, s)` | O(D(u) log h + r log r) |
| `recommend(u, s, k)` | O((D(u) + 所有关注对象 f 的 D(f) 之和) log h + C log k) |
| `diff(a, b)` | O(c log h + r log r) |

每次调用增加 O(1) 内存，所以总内存随调用次数线性增长。

### 追问

- 用写时复制（copy-on-write）代替每条边的历史：各个快照共享每个用户的关注集合；创建快照之后，第一次写某个集合时只拷贝这一个集合。从用户到集合的映射用持久化映射（persistent map）实现，外层映射也就不用拷贝。这样列表查询可以直接读现成的集合，代价是那次拷贝。
- 并发：查询只读，所以可以用读写锁（read-write lock）让查询同时进行，`follow`、`unfollow` 和 `snapshot` 则独占这把锁。已经创建好的快照只依赖之后不会再改变的条目，所以如果列表和索引都只追加，并且能安全地发布自己的长度，读者完全不需要加锁。
- 按时间点查询：如果每次 `follow`/`unfollow` 都带一个非降序的时间戳 `t`，而且查询可以问任意 `t`，就把 `t` 当作版本，用同样的历史和 `bisect_right` 回答。同一个 `t` 上的两次调用以后一次为准，和这里同一版本内的两次变更一样。
- 如果一个用户对很多账号先关注、后取消关注，`get_following` 就要检查许多已经失效的用户对。为每个用户维护一份变更日志，每隔若干次变更存一份完整列表，可以限制这部分开销。
- 同样的“每个 key 一份历史”也能实现带版本的集合（`add`、`remove`、`snapshot`，以及查询某个快照上的成员），或者带版本的键值存储（`set`，以及按快照 id 查询的 `get`）。
- `recommend` 可以给每个中间人加权，比如按关注它的时间远近；也可以把计数步骤再做一次，得到三跳推荐。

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
