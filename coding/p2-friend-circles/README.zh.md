# 朋友圈

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE | graph, union-find, dfs, connected-components | 4 个部分 | 电话面 · 现场面 |
<!-- meta:end -->

## 题目

有 `n` 个人，编号从 `0` 到 `n-1`。*朋友关系*（friendship）连接两个不同的人，并且是相互的：`a` 是 `b` 的朋友，`b` 就也是 `a` 的朋友。如果一串朋友关系能从一个人连到另一个人，这两个人就属于同一个*朋友圈*（friend circle）。也就是说，存在 `a = p0, p1, ..., pk = b`，对每个 `i`，`p(i)` 和 `p(i+1)` 都是朋友。每个人和自己属于同一个朋友圈。所以朋友圈把所有人分成互不相交的组，这些组就是朋友关系图的*连通分量*（connected component）。没有朋友的人单独构成一个朋友圈。

<details>
<summary>English Original</summary>

There are `n` people, numbered `0` to `n-1`. A *friendship* joins two different people and is mutual: if `a` is a
friend of `b`, then `b` is a friend of `a`. Two people are in the same *friend circle* if a chain of friendships
leads from one to the other, `a = p0, p1, ..., pk = b` with `p(i)` and `p(i+1)` friends for every `i`; everyone is
in the same circle as themselves. The circles therefore split the people into disjoint groups (they are the
*connected components* of the friendship graph), and a person without friends forms a circle of one.

</details>

### Part 1 —— 数朋友圈

朋友关系以 `n` × `n` 的 0-1 矩阵 `friends` 给出：`friends[i][j] == 1` 表示 `i` 和 `j` 是朋友。矩阵是对称的。对角线上的 `friends[i][i]` 没有含义，可能是 0，也可能是 1。返回朋友圈的个数。数据范围：`1 <= n <= 2000`。

```py
def count_circles(friends: list[list[int]]) -> int:
    """friends is an n x n matrix of 0s and 1s with 1 <= n <= 2000 and friends[i][j] == friends[j][i];
    friends[i][j] == 1 means that i and j are friends, and the diagonal is ignored.
    Returns the number of friend circles."""
```

例如，`0` 和 `3` 是朋友，`3` 和 `4` 也是朋友，所以 `0` 和 `4` 虽然不是朋友，却在同一个朋友圈里。`1` 和 `5` 构成第二个朋友圈；`2` 没有朋友，单独构成第三个。

```text
friends = [[1, 0, 0, 1, 0, 0],
           [0, 1, 0, 0, 0, 1],
           [0, 0, 1, 0, 0, 0],
           [1, 0, 0, 1, 1, 0],
           [0, 0, 0, 1, 1, 0],
           [0, 1, 0, 0, 0, 1]]
count_circles(friends)      # 3：{0, 3, 4}、{1, 5}、{2}
```

<details>
<summary>English Original</summary>

The friendships are given as an `n` × `n` matrix `friends` of zeros and ones, in which `friends[i][j] == 1` means
that `i` and `j` are friends. The matrix is symmetric, and the diagonal entries `friends[i][i]` carry no meaning
(each may be 0 or 1). Return the number of friend circles.

Example: `0` and `3` are friends, and so are `3` and `4`, so `0` and `4` share a circle without being friends.
`1` and `5` form a second circle, and `2`, who has no friend, a third.

```text
friends = [[1, 0, 0, 1, 0, 0],
           [0, 1, 0, 0, 0, 1],
           [0, 0, 1, 0, 0, 0],
           [1, 0, 0, 1, 1, 0],
           [0, 0, 0, 1, 1, 0],
           [0, 1, 0, 0, 0, 1]]
count_circles(friends)      # 3: {0, 3, 4}, {1, 5}, {2}
```

</details>

### Part 2 —— 朋友关系逐条到来

现在朋友关系不再预先给出。

- `FriendCircles(n)` 创建 `n` 个人，彼此之间没有朋友关系，所以一开始有 `n` 个单人朋友圈。数据范围：`1 <= n <= 10**5`。
- `befriend(a, b)` 让 `a` 和 `b` 成为朋友，并返回此后的朋友圈个数。如果这段朋友关系已经存在，或者 `a == b`，就什么也不改变，直接返回当前的个数。
- `same_circle(a, b)` 返回 `a` 和 `b` 此刻是否在同一个朋友圈里。

只要 `a` 或 `b` 不在 `0` 到 `n-1` 之间，两个方法就都抛出 `IndexError`，并且不做任何改变。任意 `m` 次调用的总时间必须是 `O((n + m) log n)`，所以单次调用不能访问全部 `n` 个人。

```py
class FriendCircles:
    def __init__(self, n: int) -> None:
        """n people 0..n-1 and no friendships; 1 <= n <= 10**5."""

    def befriend(self, a: int, b: int) -> int:
        """Makes a and b friends and returns the number of circles afterwards. A friendship that already
        exists, or a == b, changes nothing. Raises IndexError unless 0 <= a, b < n."""

    def same_circle(self, a: int, b: int) -> bool:
        """Whether a and b are in the same circle. Raises IndexError unless 0 <= a, b < n."""
```

例如：

```text
fc = FriendCircles(6)       # 六个单人朋友圈
fc.befriend(0, 3)           # 5
fc.befriend(4, 3)           # 4     {0, 3, 4}
fc.befriend(1, 5)           # 3     {0, 3, 4}  {1, 5}  {2}
fc.befriend(0, 4)           # 3     0 和 4 已经在同一个朋友圈里
fc.same_circle(4, 0)        # True：两人在同一个朋友圈
fc.same_circle(2, 5)        # False：2 没有朋友
fc.befriend(5, 3)           # 2     {0, 1, 3, 4, 5}  {2}
fc.befriend(2, 2)           # 2     a == b 不改变任何东西
fc.befriend(2, 6)           # IndexError：没有编号为 6 的人
```

<details>
<summary>English Original</summary>

The friendships are no longer known in advance. `FriendCircles(n)` starts with `n` people and no friendships, that
is, with `n` circles of one. `befriend(a, b)` makes `a` and `b` friends and returns the number of circles afterwards;
a friendship that already exists, or `a == b`, changes nothing, and the current number is returned.
`same_circle(a, b)` tells whether `a` and `b` are in the same circle at that moment. Both methods raise `IndexError`
unless `0 <= a < n` and `0 <= b < n`, and change nothing then. Any sequence of `m` calls must run in
`O((n + m) log n)` time in total, so a call may not visit all `n` people.

Example:

```text
fc = FriendCircles(6)       # six circles of one
fc.befriend(0, 3)           # 5
fc.befriend(4, 3)           # 4     {0, 3, 4}
fc.befriend(1, 5)           # 3     {0, 3, 4}  {1, 5}  {2}
fc.befriend(0, 4)           # 3     0 and 4 already share a circle
fc.same_circle(4, 0)        # True: they share a circle
fc.same_circle(2, 5)        # False: 2 has no friend
fc.befriend(5, 3)           # 2     {0, 1, 3, 4, 5}  {2}
fc.befriend(2, 2)           # 2     a == b changes nothing
fc.befriend(2, 6)           # IndexError: there is no person 6
```

</details>

### Part 3 —— 成员与最大的朋友圈

`CircleRoster(n)` 的 `befriend` 和 `same_circle` 与 Part 2 完全相同，另外还有三个方法：

- `members(a)` 按从小到大的顺序返回 `a` 所在朋友圈的所有人。朋友圈有 `s` 个人时，它的耗时是 `O(s log s)`，所以不能查看其他朋友圈的人。`a` 不满足 `0 <= a < n` 时抛出 `IndexError`。
- `largest()` 返回最大的朋友圈的人数，耗时 `O(1)`。
- `circles()` 返回所有朋友圈，每个朋友圈是一个从小到大排列的列表，朋友圈之间按各自最小的成员排序，耗时 `O(n log n)`。

```py
class CircleRoster:
    def __init__(self, n: int) -> None:
        """n people 0..n-1 and no friendships; 1 <= n <= 10**5."""

    def befriend(self, a: int, b: int) -> int:
        """As in Part 2."""

    def same_circle(self, a: int, b: int) -> bool:
        """As in Part 2."""

    def members(self, a: int) -> list[int]:
        """The people in a's circle, in increasing order. Raises IndexError unless 0 <= a < n."""

    def largest(self) -> int:
        """The number of people in the largest circle."""

    def circles(self) -> list[list[int]]:
        """Every circle as an increasing list, the circles ordered by their smallest members."""
```

例如：

```text
roster = CircleRoster(7)
roster.largest()            # 1
roster.befriend(6, 2)       # 6
roster.befriend(0, 4)       # 5
roster.befriend(4, 2)       # 4     {0, 2, 4, 6}
roster.members(6)           # [0, 2, 4, 6]
roster.members(5)           # [5]
roster.largest()            # 4
roster.befriend(1, 3)       # 3
roster.circles()            # [[0, 2, 4, 6], [1, 3], [5]]
```

<details>
<summary>English Original</summary>

`CircleRoster(n)` has `befriend` and `same_circle` exactly as in Part 2, and three more methods:

- `members(a)` returns the people of `a`'s circle in increasing order, in `O(s log s)` time for a circle of `s`
  people, so it may not look at the people of other circles. It raises `IndexError` unless `0 <= a < n`.
- `largest()` returns the number of people in the largest circle, in `O(1)` time.
- `circles()` returns every circle as an increasing list, the circles ordered by their smallest members, in
  `O(n log n)` time.

Example:

```text
roster = CircleRoster(7)
roster.largest()            # 1
roster.befriend(6, 2)       # 6
roster.befriend(0, 4)       # 5
roster.befriend(4, 2)       # 4     {0, 2, 4, 6}
roster.members(6)           # [0, 2, 4, 6]
roster.members(5)           # [5]
roster.largest()            # 4
roster.befriend(1, 3)       # 3
roster.circles()            # [[0, 2, 4, 6], [1, 3], [5]]
```

</details>

### Part 4 —— 朋友关系可以解除

`DynamicCircles(n)` 的 `befriend` 和 `same_circle` 与 Part 2 相同，另外还有 `unfriend(a, b)`。数据范围：`1 <= n <= 2000`。

- `unfriend(a, b)` 解除 `a` 和 `b` 的朋友关系，并返回此后的朋友圈个数。如果 `a` 和 `b` 不是朋友（包括 `a == b`），就什么也不改变，直接返回当前的个数。参数越界时，它和另外两个方法一样抛出 `IndexError`。
- 一对人要么是朋友，要么不是：调用两次 `befriend(a, b)` 之后，一次 `unfriend(a, b)` 就解除了这段朋友关系。
- 朋友圈始终由此刻存在的朋友关系决定。
- `same_circle` 必须在 `O(1)` 时间内完成。`befriend` 和 `unfriend` 的耗时可以与 `a`、`b` 所在朋友圈的人数和朋友关系数成线性关系，但不能扫描全部 `n` 个人。

```py
class DynamicCircles:
    def __init__(self, n: int) -> None:
        """n people 0..n-1 and no friendships; 1 <= n <= 2000."""

    def befriend(self, a: int, b: int) -> int:
        """As in Part 2."""

    def unfriend(self, a: int, b: int) -> int:
        """Ends the friendship of a and b and returns the number of circles afterwards. If a and b are not
        friends, nothing changes. Raises IndexError unless 0 <= a, b < n."""

    def same_circle(self, a: int, b: int) -> bool:
        """As in Part 2."""
```

例如：

```text
dc = DynamicCircles(5)
dc.befriend(0, 1)           # 4
dc.befriend(1, 2)           # 3
dc.befriend(2, 0)           # 3     三人互为朋友：{0, 1, 2}  {3}  {4}
dc.unfriend(0, 1)           # 3     0 和 1 仍然经由 2 相连
dc.unfriend(1, 2)           # 4     {0, 2}  {1}  {3}  {4}
dc.same_circle(0, 1)        # False：1 现在是单人朋友圈
dc.unfriend(3, 4)           # 4     3 和 4 本来就不是朋友
```

<details>
<summary>English Original</summary>

`DynamicCircles(n)` has `befriend` and `same_circle` as in Part 2, and `unfriend(a, b)`, which ends the friendship
of `a` and `b` and returns the number of circles afterwards. If `a` and `b` are not friends, `a == b` included,
`unfriend` changes nothing and returns the current number. A pair is either friends or not: after `befriend(a, b)`
twice, one `unfriend(a, b)` ends the friendship. The circles are always those of the friendships that exist at the
moment. `unfriend` raises `IndexError` like the other two methods. `same_circle` must take `O(1)` time; `befriend`
and `unfriend` may take time linear in the people and friendships of the circles of `a` and `b`, but must not scan
all `n` people.

Example:

```text
dc = DynamicCircles(5)
dc.befriend(0, 1)           # 4
dc.befriend(1, 2)           # 3
dc.befriend(2, 0)           # 3     a triangle: {0, 1, 2}  {3}  {4}
dc.unfriend(0, 1)           # 3     0 and 1 still meet through 2
dc.unfriend(1, 2)           # 4     {0, 2}  {1}  {3}  {4}
dc.same_circle(0, 1)        # False: 1 is now a circle of one
dc.unfriend(3, 4)           # 4     3 and 4 were not friends
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事：朋友关系是否相互（矩阵是否对称），对角线表示什么；在逐条到来的场景里，同一段朋友关系能否出现两次，一个人能否和自己成为朋友。本题中这两种情况都可能出现，并且都不改变任何东西。

<details>
<summary>English Original</summary>

Points to confirm with the interviewer: that friendship is mutual (the matrix is symmetric) and what the diagonal
means; and, for the stream, whether a friendship may arrive twice or join a person to themselves. Here both may
happen and change nothing.

</details>

### Part 1

朋友圈就是这样一张图的连通分量：顶点是人，边是朋友关系。从一个人出发做一次搜索（深度优先或广度优先都可以），到达的正好是这个人所在朋友圈的所有人。所以我们从每个还没被之前的搜索到达的人出发各做一次搜索，搜索的次数就是朋友圈的个数。矩阵的每一行只在对应的人出栈时读一次，所以时间是 `O(n^2)`。输入是矩阵时，任何算法都不可能更快：没有读到的那个元素，可能正是把两个朋友圈连起来的那段朋友关系。

```python
def count_circles(friends: list[list[int]]) -> int:
    """friends is an n x n matrix of 0s and 1s with 1 <= n <= 2000 and friends[i][j] == friends[j][i];
    friends[i][j] == 1 means that i and j are friends, and the diagonal is ignored.
    Returns the number of friend circles."""
    # a circle is a connected component of the friendship graph, so we start a search from every
    # person that no earlier search has reached, and count the searches
    n_people = len(friends)
    seen = [False] * n_people  # (n,)
    ans = 0
    for start in range(n_people):
        if seen[start]:
            continue
        ans += 1
        seen[start] = True
        stack = [start]  # warning: an explicit stack, recursion overflows on a chain of 2000 people
        while stack:
            person = stack.pop()
            for other, is_friend in enumerate(friends[person]):
                if is_friend and not seen[other]:
                    seen[other] = True  # warning: mark on push, or a person is pushed once per friend
                    stack.append(other)
    return ans
```

<details>
<summary>English Original</summary>

A circle is a connected component of the graph whose vertices are the people and whose edges are the friendships.
A search started at a person, depth-first or breadth-first, reaches exactly the people of that person's circle. So
we start a search from every person that no earlier search has reached, and the number of searches is the number
of circles. Each row of the matrix is read once, when its person leaves the stack, so the time is `O(n^2)`. No
algorithm can do better on a matrix: an entry left unread could be the one friendship that joins two circles.

</details>

### Part 2

每来一段朋友关系就重新搜索一遍，单次调用要花 `O(n + m)`。但这里朋友圈只会合并，而合并正是*不相交集合森林*（disjoint-set forest），也就是*并查集*（union-find）做的事：每个朋友圈是一棵由父指针连成的树，用树根来代表。`befriend(a, b)` 找到两人的树根，如果不同，就把一棵树挂到另一棵树的根下面；`same_circle` 比较树根；每合并一次，朋友圈个数减一。下面两条规则让树保持扁平：

1. *按大小合并*（union by size）：较小那棵树的根挂到较大那棵树的根下面。一个人只有在他所在的树是合并中较小的一方时才会变深，而这时他所在的树至少扩大一倍。所以没有人的深度超过 `log2 n`，一次查找花 `O(log n)`。
2. *路径压缩*（path compression）：一次查找之后，路径上的每个人都直接指向树根。两条规则一起使用时，`m` 次调用共花 `O((n + m) α(n))` 时间。这里的 `α` 是*反阿克曼函数*（inverse Ackermann function），对任何能放进计算机的 `n`，它都小于 5。

```python
class FriendCircles:
    """Part 2: union-find; every circle is a tree of parent links, named by its root."""
    # circles only ever merge, so we keep each one as a tree and compare roots;
    # the smaller tree goes below the larger root, so a tree of height h has at least 2**h people,
    # and path compression flattens every path that a lookup walks

    def __init__(self, n: int) -> None:
        """n people 0..n-1 and no friendships; 1 <= n <= 10**5."""
        self._parent = list(range(n))  # (n,), every person is the root of a circle of one
        self._size = [1] * n  # (n,), read at roots only
        self._n_circles = n

    def _root(self, a: int) -> int:
        if not 0 <= a < len(self._parent):  # warning: a negative index would quietly read from the end
            raise IndexError(a)
        root = a
        while self._parent[root] != root:
            root = self._parent[root]
        while a != root:  # path compression: everyone on the way now points at the root
            up = self._parent[a]
            self._parent[a] = root
            a = up
        return root

    def befriend(self, a: int, b: int) -> int:
        """Makes a and b friends and returns the number of circles afterwards. A friendship that already
        exists, or a == b, changes nothing. Raises IndexError unless 0 <= a, b < n."""
        ra, rb = self._root(a), self._root(b)
        if ra == rb:
            return self._n_circles
        if self._size[ra] < self._size[rb]:
            ra, rb = rb, ra
        self._parent[rb] = ra  # union by size
        self._size[ra] += self._size[rb]
        self._n_circles -= 1
        return self._n_circles

    def same_circle(self, a: int, b: int) -> bool:
        """Whether a and b are in the same circle. Raises IndexError unless 0 <= a, b < n."""
        return self._root(a) == self._root(b)
```

<details>
<summary>English Original</summary>

Searching again after every friendship costs `O(n + m)` per call. But circles only ever merge here, and merging is
what a *disjoint-set forest* (union-find) does: every circle is a tree of parent links, named by its root.
`befriend(a, b)` finds the two roots and, if they differ, hangs one tree below the other root; `same_circle`
compares roots; the number of circles drops by one at every merge. Two rules keep the trees flat:

1. *Union by size*: the root of the smaller tree goes below the root of the larger one. A person gets deeper only
   when their tree is the smaller side of a merge, and then the size of their tree at least doubles. So no person
   is deeper than `log2 n`, and a lookup costs `O(log n)`.
2. *Path compression*: after a lookup, every person on the walked path points straight at the root. With both
   rules, `m` calls take `O((n + m) α(n))` time, where `α` is the inverse Ackermann function, below 5 for any `n`
   that fits in a computer.

</details>

### Part 3

`largest()` 是一个累计最大值：朋友圈只会合并，所以最大的人数不会变小。它只可能在合并时改变，变成合并后那个朋友圈的人数。

`members(a)` 不能查看 `a` 的朋友圈以外的人。给每个人一个链接 `ring_next`，让每个朋友圈里从任意成员出发沿着链接走，都能把所有成员各访问一次再回到起点，也就是说成员连成一个*环*（ring）。一开始每个人自己是一个单人环，`ring_next[p] = p`。要合并两个不同朋友圈里 `a` 和 `b` 所在的环，只需交换 `ring_next[a]` 和 `ring_next[b]`：环 `a → a1 → ... → a` 和环 `b → b1 → ... → b` 变成 `a → b1 → ... → b → a1 → ... → a`，一个包含所有人的环。在同一个环里做同样的交换，会把这个环切成两个，所以只在两个树根不同时才交换。`members(a)` 用 `O(s)` 时间沿环走一圈，再排序。

`circles()` 按 `0, 1, ..., n-1` 的顺序扫一遍所有人，按树根分组。每组都按从小到大的顺序填入；每组在它最小的成员出现时创建。所以每组本身有序，组与组之间也符合要求的顺序。

```python
class CircleRoster:
    """Part 3: the union-find of Part 2 plus a ring through the members of every circle."""
    # ring_next links the members of a circle into a ring, so members(a) walks a's ring once;
    # swapping ring_next[a] and ring_next[b] for two different rings
    #   a -> a1 -> ... -> a  and  b -> b1 -> ... -> b   gives   a -> b1 -> ... -> b -> a1 -> ... -> a,
    # one ring with everyone; sizes only grow, so the largest size is a running maximum

    def __init__(self, n: int) -> None:
        """n people 0..n-1 and no friendships; 1 <= n <= 10**5."""
        self._parent = list(range(n))  # (n,)
        self._size = [1] * n  # (n,), read at roots only
        self._ring_next = list(range(n))  # (n,), a ring of one per person
        self._n_circles = n
        self._largest = 1

    def _root(self, a: int) -> int:
        if not 0 <= a < len(self._parent):
            raise IndexError(a)
        root = a
        while self._parent[root] != root:
            root = self._parent[root]
        while a != root:
            up = self._parent[a]
            self._parent[a] = root
            a = up
        return root

    def befriend(self, a: int, b: int) -> int:
        """As in Part 2."""
        ra, rb = self._root(a), self._root(b)
        if ra == rb:  # warning: a swap inside one ring would cut it in two
            return self._n_circles
        if self._size[ra] < self._size[rb]:
            ra, rb = rb, ra
        self._parent[rb] = ra
        self._size[ra] += self._size[rb]
        self._ring_next[a], self._ring_next[b] = self._ring_next[b], self._ring_next[a]
        self._n_circles -= 1
        self._largest = max(self._largest, self._size[ra])
        return self._n_circles

    def same_circle(self, a: int, b: int) -> bool:
        """As in Part 2."""
        return self._root(a) == self._root(b)

    def members(self, a: int) -> list[int]:
        """The people in a's circle, in increasing order. Raises IndexError unless 0 <= a < n."""
        self._root(a)  # checks a
        ans, person = [a], self._ring_next[a]
        while person != a:
            ans.append(person)
            person = self._ring_next[person]
        return sorted(ans)

    def largest(self) -> int:
        """The number of people in the largest circle."""
        return self._largest

    def circles(self) -> list[list[int]]:
        """Every circle as an increasing list, the circles ordered by their smallest members."""
        by_root = {}
        for person in range(len(self._parent)):  # in increasing order, so every group comes out sorted
            by_root.setdefault(self._root(person), []).append(person)
        return list(by_root.values())  # a group is created at its smallest member, and dicts keep that order
```

<details>
<summary>English Original</summary>

`largest()` is a running maximum: circles only merge, so the largest size never shrinks, and it can change only at
a merge, to the size of the merged circle.

`members(a)` must not look at people outside `a`'s circle. Give every person a link `ring_next` such that, in every
circle, following the links from any member visits all members once and comes back: the members form a *ring*. At
the start every person is a ring of one, `ring_next[p] = p`. To merge the rings of `a` and `b` from two different
circles, swap `ring_next[a]` and `ring_next[b]`: the rings `a → a1 → ... → a` and `b → b1 → ... → b` become
`a → b1 → ... → b → a1 → ... → a`, one ring with everyone. The same swap inside one ring would cut it in two, so it
happens only when the roots differ. `members(a)` walks the ring in `O(s)` time and sorts it.

`circles()` groups all people by root in one pass over `0, 1, ..., n-1`. Every group is filled in increasing order,
and a group is created when its smallest member comes up, so the groups come out sorted and in the required order.

</details>

### Part 4

并查集的树无法拆分：它只记录两个朋友圈合并过，不记录是哪段朋友关系让它们合并的。所以我们保存朋友关系本身（每个人一个朋友集合），并给每个人一个朋友圈*标签*（label）；`same_circle` 比较标签，耗时 `O(1)`。

- `befriend(a, b)` 加入这段朋友关系。如果两人的标签不同，较小的朋友圈改用较大朋友圈的标签。每个标签都保存自己的成员集合，所以代价是较小朋友圈的人数。
- `unfriend(a, b)` 删除这段朋友关系，然后从 `a` 出发搜索。如果搜索到达 `b`，朋友圈仍然完整，搜索就此停止。否则，搜到的人正好是切断处 `a` 这一侧的人：他们得到一个新标签，`b` 这一侧保留旧标签。搜索不会走出原来的朋友圈，所以代价与这个朋友圈的人数和朋友关系数成线性关系。

```python
class DynamicCircles:
    """Part 4: the friendships themselves, plus a circle label per person."""
    # a union-find tree cannot be split, so we keep every person's set of friends and a label per person;
    # befriend relabels the smaller of two circles; unfriend searches a's side of the cut friendship,
    # and if b is not reached, the people found become a circle of their own

    def __init__(self, n: int) -> None:
        """n people 0..n-1 and no friendships; 1 <= n <= 2000."""
        self._friends = [set() for _ in range(n)]  # (n,), sets of friends
        self._label = list(range(n))  # (n,), the circle of every person
        self._members = {person: {person} for person in range(n)}  # label -> people of that circle
        self._next_label = n

    def _check(self, *people: int) -> None:
        for a in people:
            if not 0 <= a < len(self._label):
                raise IndexError(a)

    def befriend(self, a: int, b: int) -> int:
        """As in Part 2."""
        self._check(a, b)
        if a == b or b in self._friends[a]:
            return len(self._members)
        self._friends[a].add(b)
        self._friends[b].add(a)
        keep, gone = self._label[a], self._label[b]
        if keep != gone:
            if len(self._members[keep]) < len(self._members[gone]):
                keep, gone = gone, keep
            for person in self._members[gone]:  # we relabel the smaller circle
                self._label[person] = keep
            self._members[keep] |= self._members.pop(gone)
        return len(self._members)

    def unfriend(self, a: int, b: int) -> int:
        """Ends the friendship of a and b and returns the number of circles afterwards. If a and b are not
        friends, nothing changes. Raises IndexError unless 0 <= a, b < n."""
        self._check(a, b)
        if b not in self._friends[a]:  # a == b included
            return len(self._members)
        self._friends[a].remove(b)
        self._friends[b].remove(a)
        # then we search from a without the friendship; the circle splits iff b is not reached
        reached, stack = {a}, [a]
        while stack:
            person = stack.pop()
            for other in self._friends[person]:
                if other == b:
                    return len(self._members)  # still one circle
                if other not in reached:
                    reached.add(other)
                    stack.append(other)
        old = self._label[a]
        new = self._next_label  # warning: a label never used before, the old one stays with b's side
        self._next_label += 1
        for person in reached:
            self._label[person] = new
        self._members[old] -= reached
        self._members[new] = reached
        return len(self._members)

    def same_circle(self, a: int, b: int) -> bool:
        """As in Part 2."""
        self._check(a, b)
        return self._label[a] == self._label[b]
```

<details>
<summary>English Original</summary>

A union-find tree cannot be split: it records that two circles were merged, not which friendship merged them. So we
keep the friendships themselves, as a set of friends per person, and give every person a circle *label*;
`same_circle` compares labels in `O(1)` time.

- `befriend(a, b)` adds the friendship. If the labels differ, the smaller of the two circles takes the label of the
  larger one; every label keeps its set of members, so this costs the size of the smaller circle.
- `unfriend(a, b)` removes the friendship and searches from `a`. If the search reaches `b`, the circle is still
  whole, and the search stops there. Otherwise the people reached are exactly `a`'s side of the cut: they get a new
  label, and `b`'s side keeps the old one. The search stays inside the old circle, so its cost is linear in that
  circle's people and friendships.

</details>

### 追问

- 所有人进入同一个朋友圈的最早时刻：给定一份带时间戳、顺序任意的朋友关系日志，按时间排序后依次交给 Part 2；让个数变成 1 的那次调用的时间就是答案；日志读完个数还没变成 1，答案就不存在。
- 人用名字标识，并且陆续加入：给每个新名字分配下一个编号，或者把父指针存进以名字为键的字典，新来的人就是一个新的树根。
- 朋友关系只会解除，并且从一个已知的集合开始：倒着读这些解除操作，每一次都变成一次合并，最后把答案倒过来。
- 预先知道全部 `befriend` 和 `unfriend` 调用：每段朋友关系在若干时间区间内存在。把每个区间放到按时间建立的*线段树*（segment tree）的 `O(log m)` 个节点上，再深度优先遍历这棵树，同时使用一个回溯时能撤销合并的并查集（按大小合并，不做路径压缩），总共 `O(m log m log n)`。
- Part 4 中更省的拆分判断：从 `a` 和 `b` 两边轮流搜索，一边先搜完或两边相遇时就停止。这样一次拆分的代价只是较小的一侧，而重新标记的也正是较小的一侧。
- 分布在多台机器上的几十亿人：按轮做*标签传播*（label propagation），每个人取自己和朋友中最小的标签；或者每个分片内各做一遍并查集，再对跨分片的朋友关系做一遍并查集。

<details>
<summary>English Original</summary>

- The earliest moment at which everyone is in one circle, from a log of timestamped friendships in any order: sort
  the log by time and feed it to Part 2; the answer is the time of the call that brings the count to 1, or none.
- People known by name and arriving over time: give each new name the next id, or keep the parent links in a dict
  keyed by name, where a new person is a new root.
- Friendships that only end, starting from a known set: read the removals backwards, so that each one becomes a
  merge, and reverse the answers.
- A known mix of `befriend` and `unfriend` calls: every friendship exists during intervals of time; put each interval
  on the `O(log m)` nodes of a segment tree over time and walk the tree depth-first with a union-find that undoes
  its merges on the way back (union by size, no path compression), `O(m log m log n)` in all.
- A cheaper split test in Part 4: search from `a` and from `b` in turns and stop when one side runs out or the two
  searches meet; a split then costs the smaller side, and the smaller side is the one that is relabelled.
- Billions of people on many machines: label propagation in rounds, each person taking the smallest label among
  itself and its friends, or union-find per shard followed by a union-find over the pairs that cross shards.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


def labels_brute(n, pairs):
    """From the statement alone: every friendship pulls both labels down to the smaller one until nothing
    changes; then two people share a label exactly when a chain of friendships joins them."""
    label = list(range(n))
    changed = True
    while changed:
        changed = False
        for a, b in pairs:
            low = min(label[a], label[b])
            if label[a] != low or label[b] != low:
                label[a] = label[b] = low
                changed = True
    return label


def circles_brute(n, pairs):
    label = labels_brute(n, pairs)
    return [[p for p in range(n) if label[p] == root] for root in range(n) if label[root] == root]


# --- Part 1: the example of the statement and edge cases ---
F = [[1, 0, 0, 1, 0, 0],
     [0, 1, 0, 0, 0, 1],
     [0, 0, 1, 0, 0, 0],
     [1, 0, 0, 1, 1, 0],
     [0, 0, 0, 1, 1, 0],
     [0, 1, 0, 0, 0, 1]]
assert count_circles(F) == 3
assert count_circles([[0]]) == 1 and count_circles([[1]]) == 1
assert count_circles([[0, 1], [1, 0]]) == 1 and count_circles([[1, 0], [0, 1]]) == 2
n = 1500  # a chain 0 - 1 - ... - 1499, deeper than the default recursion limit
chain = [[0] * n for _ in range(n)]
for i in range(n - 1):
    chain[i][i + 1] = chain[i + 1][i] = 1
assert count_circles(chain) == 1

rng = random.Random(7)
for _ in range(400):
    n = rng.randint(1, 12)
    density = rng.choice([0.0, 0.1, 0.25, 0.5])
    pairs = [(a, b) for a in range(n) for b in range(a + 1, n) if rng.random() < density]
    mat = [[rng.randint(0, 1) if a == b else 0 for b in range(n)] for a in range(n)]  # a random diagonal
    for a, b in pairs:
        mat[a][b] = mat[b][a] = 1
    assert count_circles(mat) == len(circles_brute(n, pairs))

# --- Part 2: the example of the statement ---
fc = FriendCircles(6)
assert [fc.befriend(0, 3), fc.befriend(4, 3), fc.befriend(1, 5), fc.befriend(0, 4)] == [5, 4, 3, 3]
assert fc.same_circle(4, 0) and not fc.same_circle(2, 5)
assert fc.befriend(5, 3) == 2 and fc.befriend(2, 2) == 2
expect(IndexError, fc.befriend, 2, 6)
expect(IndexError, fc.same_circle, -1, 0)
assert fc.befriend(2, 0) == 1
assert FriendCircles(1).befriend(0, 0) == 1


# --- Parts 2-4: random calls against the brute force on the current set of friendships ---
def random_run(make, n, steps, rng, removals):
    obj, pairs = make(n), set()
    for _ in range(steps):
        a, b = rng.randrange(n), rng.randrange(n)
        if rng.random() < 0.05:
            bad = rng.choice([-1, n, n + 3])
            expect(IndexError, obj.befriend, a, bad)
            expect(IndexError, obj.same_circle, bad, b)
            continue
        if removals and rng.random() < 0.4:
            got = obj.unfriend(a, b)
            pairs.discard((min(a, b), max(a, b)))
        else:
            got = obj.befriend(a, b)
            if a != b:
                pairs.add((min(a, b), max(a, b)))
        label = labels_brute(n, sorted(pairs))
        assert got == len(set(label)), (got, sorted(pairs))
        c, d = rng.randrange(n), rng.randrange(n)
        assert obj.same_circle(c, d) == (label[c] == label[d])
        yield obj, pairs


rng = random.Random(11)
for _ in range(300):
    for _ in random_run(FriendCircles, rng.randint(1, 10), 30, rng, removals=False):
        pass

fc = FriendCircles(10**5)  # a long chain built from the far end, then lookups from both ends
for i in range(10**5 - 1, 0, -1):
    fc.befriend(i, i - 1)
assert fc.same_circle(0, 10**5 - 1) and fc.befriend(0, 10**5 - 1) == 1

# --- Part 3: the example of the statement, then random calls ---
roster = CircleRoster(7)
assert roster.largest() == 1
assert [roster.befriend(6, 2), roster.befriend(0, 4), roster.befriend(4, 2)] == [6, 5, 4]
assert roster.members(6) == [0, 2, 4, 6] and roster.members(5) == [5] and roster.largest() == 4
assert roster.befriend(1, 3) == 3 and roster.befriend(2, 0) == 3
assert roster.circles() == [[0, 2, 4, 6], [1, 3], [5]]
expect(IndexError, roster.members, 7)

for _ in range(300):
    n = rng.randint(1, 10)
    for roster, pairs in random_run(CircleRoster, n, 30, rng, removals=False):
        expected = circles_brute(n, sorted(pairs))
        assert roster.circles() == expected
        assert roster.largest() == max(len(c) for c in expected)
        a = rng.randrange(n)
        assert roster.members(a) == next(c for c in expected if a in c)

# --- Part 4: the example of the statement, then random befriend and unfriend calls ---
dc = DynamicCircles(5)
assert [dc.befriend(0, 1), dc.befriend(1, 2), dc.befriend(2, 0)] == [4, 3, 3]
assert dc.unfriend(0, 1) == 3 and dc.same_circle(0, 1)
assert dc.unfriend(1, 2) == 4 and not dc.same_circle(0, 1) and dc.same_circle(0, 2)
assert dc.unfriend(3, 4) == 4 and dc.unfriend(2, 2) == 4
assert dc.befriend(4, 0) == dc.befriend(4, 0) == 3 and dc.unfriend(0, 4) == 4  # one friendship, not two
expect(IndexError, dc.unfriend, 0, 5)

n_split = 0
for _ in range(400):
    n = rng.randint(1, 9)
    before = None
    for dc, pairs in random_run(DynamicCircles, n, 40, rng, removals=True):
        now = len(set(labels_brute(n, sorted(pairs))))
        n_split += before is not None and now > before
        before = now
assert n_split > 300, n_split
print("all checks passed")
```

</details>

</details>
