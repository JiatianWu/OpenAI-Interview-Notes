# Alien Dictionary

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★☆☆☆☆ | Hard | SWE | graph, topological-sort, string | 2 parts | Phone screen |
<!-- meta:end -->

## Problem

Words are non-empty strings of the lowercase letters `a` to `z`. An *alphabet* is an order of some letters, written
as the string that lists them from first to last: under the alphabet `"zkorlv"`, `z` comes first and `v` last. An
alphabet compares two different words `u` and `v` in *dictionary order* (lexicographic order):

- if `u` and `v` differ at some position, the first such position `i` decides: `u < v` exactly when `u[i]` comes
  before `v[i]` in the alphabet, whatever the letters after position `i`;
- otherwise one of them is a proper prefix of the other, and the shorter one is the smaller.

A list of words is *sorted* under an alphabet when every word is at most the word after it. In particular, equal
words may stand next to each other, and a proper prefix of a word may stand right before it but never right after
it. An *alphabet for* a list `words` orders exactly the set of letters used in `words` and sorts `words`.

### Part 1 — Recover the alphabet

`words` is sorted under at least one alphabet: return an alphabet for it. The list need not fix the order of every
two letters, so several alphabets may fit. Rank the letters by their *first appearance* in `words`, reading the
words in order and each word from left to right; of all alphabets for `words`, return the lexicographically
smallest one under this ranking. Equivalently: whenever several letters could take the next place, the one that
appears first in `words` takes it.

```py
def alien_order(words: list[str]) -> str:
    """words: 1 <= len(words) <= 10**4 words of 1 to 20 lowercase letters, sorted under at least one alphabet.
    Returns an alphabet for words; whenever several letters could come next, the one that appears first in
    words comes next."""
```

Example: every adjacent pair gives one rule, except `kz`, `kzl`, where the first word is a prefix of the second.

```text
words = ["zok", "zor", "kz", "kzl", "kv", "ok", "vo"]
zok  zor      # first difference at position 2: k before r
zor  kz       # position 0: z before k
kz   kzl      # kz is a prefix of kzl: no rule
kzl  kv       # position 1: z before v
kv   ok       # position 0: k before o
ok   vo       # position 0: o before v
alien_order(words)          # "zkorlv"
```

The letters appear first in the order `z o k r l v`. At the start only `z` and `l` may come first, and `z` appears
earlier. Then `k` and `l` may come next, and `k` appears earlier; then `o`, `r` and `l`, and `o` appears earliest;
then `r`, `l` and `v`, in this order.

### Part 2 — Contradictions and uniqueness

Now `words` may be sorted under no alphabet at all. An adjacent pair `words[i]`, `words[i + 1]` *forces* `x` before
`y` when the two words first differ at a position where `words[i]` has `x` and `words[i + 1]` has `y`. A list has no
alphabet exactly when one of these holds:

- a *prefix violation*: some `words[i + 1]` is a proper prefix of `words[i]`;
- a *cycle*: letters `c0, c1, ..., ck` with `k >= 2`, `ck == c0` and `c0, ..., c(k-1)` distinct, in which every
  letter is forced before the next one.

`recover_alphabet(words)` returns a pair `(order, unique)`: `order` is the alphabet that Part 1 returns, and `unique`
is `True` exactly when it is the only alphabet for `words`. If there is no alphabet, it raises `NoAlphabet`, a
subclass of `ValueError`. If there is a prefix violation, its attribute `prefix_at` is the smallest such `i`;
otherwise its attribute `cycle` is a cycle, as the list `[c0, c1, ..., ck]`, and any cycle is accepted. The other
attribute is `None`.

```py
class NoAlphabet(ValueError):
    """No alphabet sorts words. Exactly one attribute is set, the other is None:
    prefix_at: the smallest i such that words[i + 1] is a proper prefix of words[i];
    cycle: letters [c0, c1, ..., ck], k >= 2, ck == c0, c0..c(k-1) distinct, each forced before the next."""

    def __init__(self, prefix_at: int | None = None, cycle: list[str] | None = None) -> None: ...


def recover_alphabet(words: list[str]) -> tuple[str, bool]:
    """words as in Part 1, but possibly sorted under no alphabet. Returns (order, unique): order is the alphabet
    of Part 1, unique tells whether it is the only alphabet for words. Raises NoAlphabet if there is none:
    with prefix_at if some words[i + 1] is a proper prefix of words[i], else with cycle."""
```

Example:

```text
recover_alphabet(["zok", "zor", "kz", "kzl", "kv", "ok", "vo"])  # ("zkorlv", False): l may stand anywhere
recover_alphabet(["vo", "ov", "ok", "kr", "rk"])                 # ("vokr", True): the pairs force v < o < k < r
recover_alphabet(["kv", "zor", "zo"])                            # NoAlphabet, prefix_at = 1: zo after zor
recover_alphabet(["ok", "kv", "vo", "oo"])                       # NoAlphabet, cycle = ["o", "k", "v", "o"]
recover_alphabet(["ok", "kv", "vo", "oo", "o"])                  # NoAlphabet, prefix_at = 3, not the cycle
```

In the fourth call the pairs force `o` before `k`, `k` before `v` and `v` before `o`, so the rotations
`["k", "v", "o", "k"]` and `["v", "o", "k", "v"]` are correct answers too.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Points to confirm with the interviewer: which alphabet to return when several fit, and what to do when none does
(here a fixed tie rule, and an exception that says why); and that a proper prefix of a word may come right before
the word but not right after it.

### Part 1

**Rules.** Sortedness is a condition on adjacent words only, so `words` is sorted under an alphabet exactly when
every adjacent pair is in order. Take a pair `u`, `v`. If they differ at some position, the first difference
`u[i] != v[i]` decides alone: the pair is in order exactly when `u[i]` comes before `v[i]`. That is one *rule*
`u[i] < v[i]`; the letters after position `i` give none. If they do not differ, one word is a prefix of the other;
Part 1 guarantees that the shorter one comes first, which holds under every alphabet, so the pair gives no rule.
The alphabets for `words` are therefore exactly the orders of its letters that obey every rule: the *topological
orders* of the directed graph whose vertices are the letters and whose edges are the rules.

**The first of them.** *Kahn's algorithm* builds a topological order one letter at a time. A letter is *free* when
every letter with a rule into it is placed already, and any free letter may go next. Every alphabet for `words`
starts with a free letter, and every free letter starts some alphabet: the other letters form a graph without a
cycle (some alphabet obeys all the rules, so they have none), which has a topological order, and none of them has
to come before the free letter. So the best first letter is the free letter that appears first in `words`, and the
same argument applies to every later place. A min-heap of the free letters keyed by first appearance picks it.

**In the code.** `rank[ch]` is the place where `ch` first appears. Every letter of `words` gets one, also a letter
that no rule mentions, such as `l` in the example, since an alphabet must order all the letters used. `after[x]`
holds the letters that must come after `x`, and `n_before[y]` counts the rules `x < y` whose `x` is not placed yet,
so `y` becomes free when it drops to 0. A rule given by two pairs is stored once: placing `x` lowers `n_before[y]`
once, so a rule counted twice would leave `y` waiting forever. In the example the rules are `k < r`, `z < k`,
`z < v`, `k < o` and `o < v`, and the heap `free` holds, before each pop:

```text
free, by first appearance   popped
z l                         z
k l                         k
o r l                       o
r l v                       r
l v                         l
v                           v
```

**Cost.** With `S` the total length of the words, finding the rules takes `O(S)` time and gives at most
`len(words) - 1` rules, and the heap holds at most 26 letters, so the time is `O(S)`.

```python
import heapq


def alien_order(words: list[str]) -> str:
    """words: 1 <= len(words) <= 10**4 words of 1 to 20 lowercase letters, sorted under at least one alphabet.
    Returns an alphabet for words; whenever several letters could come next, the one that appears first in
    words comes next."""
    # a list is sorted iff each word is <= the next one, so only adjacent pairs give rules;
    # a pair gives at most one: at the first position where the two words differ, the first letter is earlier
    rank = {}  # letter -> place of its first appearance in words
    for word in words:
        for ch in word:
            rank.setdefault(ch, len(rank))  # warning: every letter is placed, also one that no rule mentions
    after = {ch: set() for ch in rank}  # after[x]: the letters that must come after x
    n_before = dict.fromkeys(rank, 0)  # rules x < ch whose x is not placed yet
    for first, second in zip(words, words[1:]):
        for x, y in zip(first, second):
            if x != y:
                if y not in after[x]:  # warning: a rule given by two pairs must count once in n_before
                    after[x].add(y)
                    n_before[y] += 1
                break  # warning: letters after the first difference say nothing
    # we place a free letter, the one that appears first in words, until none is left
    free = [(rank[ch], ch) for ch in rank if n_before[ch] == 0]
    heapq.heapify(free)
    ans = []
    while free:
        _, ch = heapq.heappop(free)
        ans.append(ch)
        for y in after[ch]:
            n_before[y] -= 1
            if n_before[y] == 0:
                heapq.heappush(free, (rank[y], y))
    return "".join(ans)
```

### Part 2

**Prefix violations.** A pair whose second word is a proper prefix of the first is out of order under every
alphabet. The check runs while the rules are collected, scanning the pairs in order and raising at the first such
pair, so it gives the smallest `i`, and it comes before any search for a cycle: in the last example of the
statement the rules `o < k`, `k < v` and `v < o` form a cycle, but the exception carries `prefix_at = 3`.

**Cycles.** Without prefix violations, an alphabet exists exactly when the rules contain no cycle: a topological
order obeys every rule, and an order that obeyed a cycle `c0 < c1 < ... < c0` would put `c0` before itself. Kahn's
algorithm tells the two cases apart. The letters of a cycle never become free, since each waits for the one before
it, so with a cycle it stops early. Conversely, when it stops early, every letter left has a rule from another
letter left, which is why it is not free. Start at any letter left and step to such a letter again and again: the
walk stays among the letters left, so it repeats a letter, and the stretch between the two visits, read backwards,
is a cycle. So without a cycle Kahn's algorithm places every letter.

**Finding the cycle.** The code walks backwards from the letter left that appears first, each time to the letter
of `before[ch] & left` that appears first. It steps only to letters left, since every letter left has one before
it but a placed letter may have none. `seen_at` records where each letter was visited; when the walk reaches a
letter a second time, the code keeps the part from its first visit, closes it with that letter and reverses it. In
the fourth example no letter is free at the start, the walk goes `o → v → k → o`, and reversed,
`["o", "k", "v", "o"]` is the cycle.

**Uniqueness.** If at some step two letters `x` and `y` are free, placing `x` next and placing `y` next both extend
to alphabets, and the two differ. If exactly one letter is free at every step, every alphabet must place that
letter there. So the alphabet is unique exactly when the heap holds a single letter every time a letter is taken.
The code checks `len(free) > 1` before every pop; in the first example `z` and `l` are both free at the first pop,
so `unique` is `False`.

```python
import heapq


class NoAlphabet(ValueError):
    """No alphabet sorts words. Exactly one attribute is set, the other is None:
    prefix_at: the smallest i such that words[i + 1] is a proper prefix of words[i];
    cycle: letters [c0, c1, ..., ck], k >= 2, ck == c0, c0..c(k-1) distinct, each forced before the next."""

    def __init__(self, prefix_at: int | None = None, cycle: list[str] | None = None) -> None:
        super().__init__(f"words[{prefix_at + 1}] is a proper prefix of words[{prefix_at}]" if cycle is None
                         else "a cycle of forced letters: " + " < ".join(cycle))
        self.prefix_at = prefix_at
        self.cycle = cycle


def recover_alphabet(words: list[str]) -> tuple[str, bool]:
    """words as in Part 1, but possibly sorted under no alphabet. Returns (order, unique): order is the alphabet
    of Part 1, unique tells whether it is the only alphabet for words. Raises NoAlphabet if there is none:
    with prefix_at if some words[i + 1] is a proper prefix of words[i], else with cycle."""
    rank = {}
    for word in words:
        for ch in word:
            rank.setdefault(ch, len(rank))
    after = {ch: set() for ch in rank}
    before = {ch: set() for ch in rank}  # before[y]: the letters forced before y
    for i, (first, second) in enumerate(zip(words, words[1:])):
        for x, y in zip(first, second):
            if x != y:
                after[x].add(y)
                before[y].add(x)
                break
        else:  # no difference: one word is a prefix of the other
            if len(first) > len(second):  # warning: equal words, or a longer word after its prefix, are fine
                raise NoAlphabet(prefix_at=i)
    n_before = {ch: len(before[ch]) for ch in rank}
    free = [(rank[ch], ch) for ch in rank if n_before[ch] == 0]
    heapq.heapify(free)
    ans, unique = [], True
    while free:
        if len(free) > 1:  # two free letters can be placed in either order
            unique = False
        _, ch = heapq.heappop(free)
        ans.append(ch)
        for y in after[ch]:
            n_before[y] -= 1
            if n_before[y] == 0:
                heapq.heappush(free, (rank[y], y))
    if len(ans) == len(rank):
        return "".join(ans), unique
    # every letter left has a forced letter before it that is left too, so walking backwards repeats a letter
    left = set(rank) - set(ans)
    ch = min(left, key=rank.get)
    walk, seen_at = [], {}
    while ch not in seen_at:
        seen_at[ch] = len(walk)
        walk.append(ch)
        ch = min(before[ch] & left, key=rank.get)  # warning: only letters left, a placed one leads nowhere
    raise NoAlphabet(cycle=(walk[seen_at[ch]:] + [ch])[::-1])  # we walked backwards, so we reverse
```

### Follow-ups

- Words that arrive one at a time, with the answer wanted after each: a new word adds at most one rule, against
  the word before it, and a rule `x < y` closes a cycle exactly when `x` can already be reached from `y` along rules.
- The first pair after which no alphabet exists: add the rules in list order with that reachability test, or
  binary search on the length of the prefix of the list that still has an alphabet, `O(S log len(words))`.
- The number of alphabets: with `count(P)` the number of ways to order the letters outside a set `P` of placed
  letters, `count(P)` is the sum of `count(P ∪ {x})` over the free letters `x`, `O(2^L · L)` for `L` letters.
  Counting the topological orders of a general graph is #P-complete.
- Several pages of the same dictionary, each sorted, in an unknown order: only adjacent words on the same page give
  rules, and the same algorithm runs on the union of those rules.

<details>
<summary>Checks (runnable)</summary>

```python
import itertools
import random


def in_order(words, alphabet):
    """From the statement: every word is at most the next one in dictionary order under the alphabet."""
    pos = {ch: i for i, ch in enumerate(alphabet)}
    keys = [[pos[ch] for ch in word] for word in words]  # list comparison is dictionary order, a prefix first
    return all(keys[i] <= keys[i + 1] for i in range(len(keys) - 1))


def all_alphabets(words):
    """Every alphabet for words, by trying all orders of its letters."""
    letters = sorted({ch for word in words for ch in word})
    return ["".join(p) for p in itertools.permutations(letters) if in_order(words, p)]


def first_seen(words):
    rank = {}
    for word in words:
        for ch in word:
            rank.setdefault(ch, len(rank))
    return rank


def forced(words):
    """The pairs (x, y) such that some adjacent pair forces x before y, read off the definition."""
    out = set()
    for first, second in zip(words, words[1:]):
        diff = [i for i in range(min(len(first), len(second))) if first[i] != second[i]]
        if diff:
            out.add((first[diff[0]], second[diff[0]]))
    return out


def outcome(words):
    try:
        return recover_alphabet(words)
    except NoAlphabet as e:
        return e


# --- Part 1: the example of the statement and edge cases ---
W = ["zok", "zor", "kz", "kzl", "kv", "ok", "vo"]
assert alien_order(W) == "zkorlv"
assert alien_order(["zork"]) == "zork" and alien_order(["zoo", "zoo"]) == "zo"
assert alien_order(["kv", "kvz", "kvz"]) == "kvz"  # equal neighbours, and a prefix right before its word, are fine
assert alien_order(["zv", "vz"]) == "zv"  # the letters after the first difference give no rule
assert alien_order(["k", "z", "zk", "zz"]) == "kz"  # two pairs give the same rule k < z
assert alien_order(["vk", "vo", "ko", "kr", "or"]) == "vkor"

# --- Part 2: the examples of the statement and edge cases ---
assert recover_alphabet(W) == ("zkorlv", False)
assert recover_alphabet(["vo", "ov", "ok", "kr", "rk"]) == ("vokr", True)
e = outcome(["kv", "zor", "zo"])
assert isinstance(e, NoAlphabet) and isinstance(e, ValueError) and e.prefix_at == 1 and e.cycle is None
e = outcome(["ok", "kv", "vo", "oo"])
assert e.prefix_at is None and e.cycle == ["o", "k", "v", "o"]
e = outcome(["ok", "kv", "vo", "oo", "o"])  # a cycle and a prefix violation: the prefix violation is reported
assert e.prefix_at == 3 and e.cycle is None
assert outcome(["zork", "zo"]).prefix_at == 0 and outcome(["zk", "kz", "zv"]).cycle == ["z", "k", "z"]
assert recover_alphabet(["zork"]) == ("zork", False) and recover_alphabet(["kk"]) == ("k", True)
assert recover_alphabet(["zv", "vz"]) == ("zv", True)

# --- random lists against all orders of their letters ---
rng = random.Random(5)
counts = {"unique": 0, "several": 0, "prefix": 0, "cycle": 0}
for _ in range(3000):
    letters = "zokrvl"[:rng.randint(1, 6)]
    if rng.random() < 0.5:  # sorted under a secret alphabet, sometimes with one word moved
        secret = rng.sample(letters, len(letters))
        pool = ["".join(rng.choice(letters) for _ in range(rng.randint(1, 4))) for _ in range(rng.randint(1, 7))]
        words = sorted(pool, key=lambda w: [secret.index(ch) for ch in w])
        if rng.random() < 0.3 and len(words) > 1:
            words.insert(rng.randrange(len(words)), words.pop(rng.randrange(len(words))))
    else:
        words = ["".join(rng.choice(letters) for _ in range(rng.randint(1, 3))) for _ in range(rng.randint(1, 5))]
    valid = all_alphabets(words)
    got = outcome(words)
    rank = first_seen(words)
    if valid:
        best = min(valid, key=lambda a: [rank[ch] for ch in a])
        assert got == (best, len(valid) == 1), (words, got, valid)
        assert alien_order(words) == best
        counts["unique" if len(valid) == 1 else "several"] += 1
        continue
    assert isinstance(got, NoAlphabet), (words, got)
    prefixes = [i for i in range(len(words) - 1)
                if len(words[i + 1]) < len(words[i]) and words[i].startswith(words[i + 1])]
    if prefixes:
        assert got.prefix_at == prefixes[0] and got.cycle is None
        counts["prefix"] += 1
    else:
        cyc, rules = got.cycle, forced(words)
        assert got.prefix_at is None and len(cyc) >= 3 and cyc[0] == cyc[-1]
        assert len(set(cyc[:-1])) == len(cyc) - 1
        assert all((x, y) in rules for x, y in zip(cyc, cyc[1:])), (words, cyc)
        counts["cycle"] += 1
print("random cases:", counts)
assert min(counts.values()) > 100

# --- 10**4 words of 20 letters, sorted under the usual alphabet: it is the only alphabet ---
words = sorted("".join(rng.choice("abcdefghijklmnopqrstuvwxyz") for _ in range(20)) for _ in range(10**4))
assert alien_order(words) == "abcdefghijklmnopqrstuvwxyz"
assert recover_alphabet(words) == ("abcdefghijklmnopqrstuvwxyz", True)
print("all checks passed")
```

</details>

</details>
