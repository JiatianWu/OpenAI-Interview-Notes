# Friend Circles

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★★★☆☆ | Medium | SWE | graph, union-find, dfs, connected-components | 4 parts | Phone screen · Onsite |
<!-- meta:end -->

## Problem

There are `n` people, numbered `0` to `n-1`. A *friendship* joins two different people and is mutual: if `a` is a
friend of `b`, then `b` is a friend of `a`. Two people are in the same *friend circle* if a chain of friendships
leads from one to the other, `a = p0, p1, ..., pk = b` with `p(i)` and `p(i+1)` friends for every `i`; everyone is
in the same circle as themselves. The circles therefore split the people into disjoint groups (they are the
*connected components* of the friendship graph), and a person without friends forms a circle of one.

### Part 1 — Count the circles

The friendships are given as an `n` × `n` matrix `friends` of zeros and ones, in which `friends[i][j] == 1` means
that `i` and `j` are friends. The matrix is symmetric, and the diagonal entries `friends[i][i]` carry no meaning
(each may be 0 or 1). Return the number of friend circles.

```py
def count_circles(friends: list[list[int]]) -> int:
    """friends is an n x n matrix of 0s and 1s with 1 <= n <= 2000 and friends[i][j] == friends[j][i];
    friends[i][j] == 1 means that i and j are friends, and the diagonal is ignored.
    Returns the number of friend circles."""
```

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

### Part 2 — Friendships arrive one at a time

The friendships are no longer known in advance. `FriendCircles(n)` starts with `n` people and no friendships, that
is, with `n` circles of one. `befriend(a, b)` makes `a` and `b` friends and returns the number of circles afterwards;
a friendship that already exists, or `a == b`, changes nothing, and the current number is returned.
`same_circle(a, b)` tells whether `a` and `b` are in the same circle at that moment. Both methods raise `IndexError`
unless `0 <= a < n` and `0 <= b < n`, and change nothing then. Any sequence of `m` calls must run in
`O((n + m) log n)` time in total, so a call may not visit all `n` people.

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

### Part 3 — Members and the largest circle

`CircleRoster(n)` has `befriend` and `same_circle` exactly as in Part 2, and three more methods:

- `members(a)` returns the people of `a`'s circle in increasing order, in `O(s log s)` time for a circle of `s`
  people, so it may not look at the people of other circles. It raises `IndexError` unless `0 <= a < n`.
- `largest()` returns the number of people in the largest circle, in `O(1)` time.
- `circles()` returns every circle as an increasing list, the circles ordered by their smallest members, in
  `O(n log n)` time.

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

### Part 4 — Friendships can end

`DynamicCircles(n)` has `befriend` and `same_circle` as in Part 2, and `unfriend(a, b)`, which ends the friendship
of `a` and `b` and returns the number of circles afterwards. If `a` and `b` are not friends, `a == b` included,
`unfriend` changes nothing and returns the current number. A pair is either friends or not: after `befriend(a, b)`
twice, one `unfriend(a, b)` ends the friendship. The circles are always those of the friendships that exist at the
moment. `unfriend` raises `IndexError` like the other two methods. `same_circle` must take `O(1)` time; `befriend`
and `unfriend` may take time linear in the people and friendships of the circles of `a` and `b`, but must not scan
all `n` people.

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

## Reference solution

<details>
<summary>Show the reference solution</summary>

Points to confirm with the interviewer: that friendship is mutual (the matrix is symmetric) and what the diagonal
means; and, for the stream, whether a friendship may arrive twice or join a person to themselves. Here both may
happen and change nothing.

### Part 1

**The idea.** A circle is a connected component of the graph whose vertices are the people and whose edges are the
friendships. A search started at a person, depth-first or breadth-first, reaches exactly the people of that person's
circle. So we start a search from every person that no earlier search has reached (`seen[start]` is still false),
and the number of searches is the number of circles. In the example, the search from 0 pops 0, 3 and 4, the one
from 1 pops 1 and 5, and the one from 2 pops only 2: three searches, three circles.

**Two details of the search.** A person is marked in `seen` when pushed, not when popped, and only unmarked people
are pushed, so everyone enters the stack once; marking on pop would let every friend popped earlier push them again.
The stack is an explicit list because a recursive search on a chain of 2000 people would nest 2000 calls, beyond
Python's default recursion limit of 1000.

**Cost.** Everyone is popped once, and a pop reads that person's row of `n` entries, so the time is `O(n^2)`. No
algorithm can do better on a matrix: an entry left unread could be the one friendship that joins two circles.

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

### Part 2

**The idea.** Searching again after every friendship costs `O(n + m)` per call. But circles here only ever merge,
and merging is what a *disjoint-set forest* (union-find) does cheaply.

**Parent links.** Every person `p` stores one link, `_parent[p]`, to a person of the same circle, possibly
themselves. Following the links from anyone leads to the one member of the circle who links to themselves, the
*root*: every circle is a tree hanging from its root, and the root names the circle. `_root(a)` follows the links
up from `a`. At the start everyone is their own root, `n` circles of one.

**`befriend(a, b)`** finds the roots `ra` and `rb`. If they are equal, `a` and `b` already share a circle (which
covers a repeated friendship and `a == b`) and nothing changes. Otherwise `_parent[rb] = ra` hangs one tree below
the other root, which merges the two circles, and `_n_circles` drops by one. **`same_circle(a, b)`** compares the
two roots. `_root` checks the index itself, since Python would quietly read `_parent[-1]` from the end instead of
raising, and both methods look up both roots before changing anything, so a bad index raises `IndexError` before
any merge. The example:

```text
call            returns  _parent             note
befriend(0, 3)  5        [0, 1, 2, 0, 4, 5]  equal sizes: root 3 goes below root 0
befriend(4, 3)  4        [0, 1, 2, 0, 0, 5]  3's root is 0; root 4 (size 1) goes below root 0 (size 2)
befriend(1, 5)  3        [0, 1, 2, 0, 0, 1]  root 5 goes below root 1
befriend(0, 4)  3        [0, 1, 2, 0, 0, 1]  both roots are 0: nothing changes
befriend(5, 3)  2        [0, 0, 2, 0, 0, 1]  root 1 (size 2) goes below root 0 (size 3); 5 is now two links from 0
```

**Union by size.** `_size[r]` is the number of people in the tree of root `r` (it is read at roots only), and the
root of the smaller tree goes below the root of the larger one. A person gets one link deeper only when their root
goes below another root, that is, when their tree is not the larger one; the merged tree then has at least twice as
many people as their tree had. A tree never has more than `n` people, so this happens to a person at most `log2 n`
times: no one is deeper than `log2 n`, and `_root` takes `O(log n)` time. A call makes two lookups and `O(1)` other
work, so this rule alone meets the required `O((n + m) log n)`.

**Path compression.** Once `_root(a)` has found the root, it walks the path from `a` again and points everyone on it
straight at the root; this only shortens paths, so the bound above still holds. In the example, a later `_root(5)`
walks 5 → 1 → 0 and sets `_parent[5] = 0`. With both rules, `m` calls take `O((n + m) α(n))` time, where `α` is the
inverse Ackermann function, below 5 for any `n` that fits in a computer.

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
        """Returns the root of a's circle with path compression. Raises IndexError unless 0 <= a < n."""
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

### Part 3

**`largest()`** is a running maximum, `_largest`: circles only merge, so the largest size never shrinks, and it can
change only at a merge, to the size of the merged circle, `_size[ra]`.

**Rings.** `members(a)` must not look at people outside `a`'s circle, and the parent links point upwards only, so
from a root we cannot list its circle without scanning all `n` people. So every person also gets a link `ring_next`
such that, in every circle, following the links from any member visits all members once and comes back: the members
form a *ring*. At the start every person is a ring of one, `ring_next[p] = p`.

**Merging two rings.** When `befriend` merges two circles, it swaps `ring_next[a]` and `ring_next[b]`: the rings
`a → a1 → ... → a` and `b → b1 → ... → b` become `a → b1 → ... → b → a1 → ... → a`, one ring with everyone. The
swap is done only when the roots differ: if `b` were on `a`'s ring, `a → a1 → ... → b → b1 → ... → a`, the swap
would give `a → b1 → ... → a` and `b → a1 → ... → b`, two rings. In the example:

```text
befriend(6, 2)  swap ring_next[6] and ring_next[2]  ->  ring 6 -> 2 -> 6
befriend(0, 4)  swap ring_next[0] and ring_next[4]  ->  ring 0 -> 4 -> 0
befriend(4, 2)  swap ring_next[4] and ring_next[2]  ->  ring 4 -> 6 -> 2 -> 0 -> 4
```

**`members(a)`** calls `_root(a)` only for its index check, walks the ring from `a` until it is back at `a`, and
sorts what it collected: `O(s)` for the walk and `O(s log s)` for the sort. `members(6)` walks 6, 2, 0, 4 and
returns `[0, 2, 4, 6]`.

**`circles()`** looks up the root of every person in one pass over `0, 1, ..., n-1` and appends the person to the
group of that root in the dict `by_root`. Each group is filled in increasing order, so it comes out sorted. A group
is created when its smallest member comes up, and a dict keeps its keys in insertion order, so the groups come out
ordered by their smallest members. The pass makes `n` lookups of `O(log n)` each, `O(n log n)` in all.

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
        """Returns the root of a's circle with path compression. Raises IndexError unless 0 <= a < n."""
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

### Part 4

**The idea.** A union-find tree cannot be split: it records that two circles were merged, not which friendship
merged them. So we keep the friendships themselves, a set of friends per person in `_friends`, and give every person
a circle *label* in `_label`; `same_circle` compares two labels in `O(1)` time. The dict `_members` maps every label
in use to the set of people who carry it, so the number of circles is `len(_members)`.

**`befriend(a, b)`.** If `a == b` or the two are already friends, nothing changes, so a pair is friends at most
once, and one `unfriend` ends a friendship however many times it was made. Otherwise the friendship goes into both
sets. If the labels differ, the circles merge: every person of the smaller circle, read from `_members`, takes the
label of the larger one, and the smaller label leaves `_members`. This costs the size of the smaller circle.

**`unfriend(a, b)`.** If `a` and `b` are not friends (`a == b` included), nothing changes. Otherwise the friendship
is removed from both sets, and we search from `a` over the friendships that remain:

- if the search meets `b`, the circle is still whole, and `unfriend` returns at once without relabelling anyone;
- otherwise the circle has split, and the people reached, `reached`, are exactly `a`'s side: they get a label never
  used before, `_next_label`, and `b`'s side keeps the old one.

The example:

```text
call               returns  _label           note
befriend(0, 1)     4        [0, 0, 2, 3, 4]  equal sizes: 1 takes label 0
befriend(1, 2)     3        [0, 0, 0, 3, 4]  {2} is the smaller circle: 2 takes label 0
befriend(2, 0)     3        [0, 0, 0, 3, 4]  same label: only the friendship is added
unfriend(0, 1)     3        [0, 0, 0, 3, 4]  the search goes from 0 to 2 and meets 1 among the friends of 2
unfriend(1, 2)     4        [0, 5, 0, 3, 4]  1 has no friend left: {1} gets the new label 5, {0, 2} keeps 0
same_circle(0, 1)  False                     labels 0 and 5 differ
unfriend(3, 4)     4        [0, 5, 0, 3, 4]  3 and 4 are not friends: nothing changes
```

**Why the people reached are exactly `a`'s side.** Removing one friendship cannot cut anyone off from both `a` and
`b`. Take a chain from a person to `a` in the old circle: if it does not use the removed friendship, it still
works; if it does, its part before that friendship ends at `a` or at `b`. So when `b` is not reached, the old circle
falls into exactly two circles, `reached` and the rest. The new label has to be fresh because the obvious candidates
can still be in use: the number `a`, for instance, may be the old label itself, which `b`'s side keeps.

**Cost.** The search stays inside the old circle, so `unfriend` takes time linear in that circle's people and
friendships, and so does the relabelling of `reached`.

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
        """Raises IndexError unless every index in people lies in 0..n-1."""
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

### Follow-ups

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

<details>
<summary>Checks (runnable)</summary>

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
