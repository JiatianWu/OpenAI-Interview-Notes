# 外星词典

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 困难 | SWE | graph, topological-sort, string | 2 个部分 | 电话面 |
<!-- meta:end -->

## 题目

单词是由小写字母 `a` 到 `z` 组成的非空字符串。*字母表*（alphabet）是若干字母的一个顺序，写成从先到后列出这些字母的字符串：在字母表 `"zkorlv"` 下，`z` 排在最前，`v` 排在最后。字母表按*字典序*（lexicographic order）比较两个不同的单词 `u` 和 `v`：

- 如果 `u` 和 `v` 在某些位置上不同，由第一个不同的位置 `i` 决定：当且仅当 `u[i]` 在字母表中排在 `v[i]` 之前，`u < v`。位置 `i` 之后是什么字母都不影响结果。
- 否则其中一个是另一个的真前缀，较短的那个更小。

如果每个单词都不大于它后面的那个单词，就说这个单词列表在该字母表下*有序*（sorted）。因此，相等的单词可以相邻；一个单词的真前缀可以紧挨着排在它前面，但不能紧挨着排在它后面。如果一个字母表排列的正好是 `words` 中用到的全部字母，并且 `words` 在它之下有序，就称它是 `words` 的*可行字母表*（alphabet for `words`）。

<details>
<summary>English Original</summary>

Words are non-empty strings of the lowercase letters `a` to `z`. An *alphabet* is an order of some letters, written
as the string that lists them from first to last: under the alphabet `"zkorlv"`, `z` comes first and `v` last. An
alphabet compares two different words `u` and `v` in *dictionary order* (lexicographic order):

- if `u` and `v` differ at some position, the first such position `i` decides: `u < v` exactly when `u[i]` comes
  before `v[i]` in the alphabet, whatever the letters after position `i`;
- otherwise one of them is a proper prefix of the other, and the shorter one is the smaller.

A list of words is *sorted* under an alphabet when every word is at most the word after it. In particular, equal
words may stand next to each other, and a proper prefix of a word may stand right before it but never right after
it. An *alphabet for* a list `words` orders exactly the set of letters used in `words` and sorts `words`.

</details>

### Part 1 —— 恢复字母表

`words` 至少在一个字母表下有序。返回它的一个可行字母表。列表不一定确定了每两个字母的先后，所以可能有多个可行字母表。先按*首次出现*（first appearance）的先后给字母排名：按顺序读这些单词，每个单词从左往右读。在所有可行字母表中，返回在这个排名下字典序最小的那个。换句话说：每当有几个字母都可以放到下一位时，放在 `words` 中最先出现的那个。数据范围：`1 <= len(words) <= 10**4`，每个单词有 1 到 20 个小写字母。

```py
def alien_order(words: list[str]) -> str:
    """words: 1 <= len(words) <= 10**4 words of 1 to 20 lowercase letters, sorted under at least one alphabet.
    Returns an alphabet for words; whenever several letters could come next, the one that appears first in
    words comes next."""
```

例如，除了 `kz`、`kzl` 这一对（前一个单词是后一个的前缀），每对相邻单词都给出一条规则。

```text
words = ["zok", "zor", "kz", "kzl", "kv", "ok", "vo"]
zok  zor      # 第一个不同的位置是 2：k 在 r 之前
zor  kz       # 位置 0：z 在 k 之前
kz   kzl      # kz 是 kzl 的前缀：没有规则
kzl  kv       # 位置 1：z 在 v 之前
kv   ok       # 位置 0：k 在 o 之前
ok   vo       # 位置 0：o 在 v 之前
alien_order(words)          # 返回 "zkorlv"
```

字母首次出现的顺序是 `z o k r l v`。一开始只有 `z` 和 `l` 可以排在第一位，`z` 出现得更早。接着 `k` 和 `l` 可以排在下一位，`k` 出现得更早；然后是 `o`、`r` 和 `l`，`o` 出现得最早；最后按 `r`、`l`、`v` 的顺序排完。

<details>
<summary>English Original</summary>

`words` is sorted under at least one alphabet: return an alphabet for it. The list need not fix the order of every
two letters, so several alphabets may fit. Rank the letters by their *first appearance* in `words`, reading the
words in order and each word from left to right; of all alphabets for `words`, return the lexicographically
smallest one under this ranking. Equivalently: whenever several letters could take the next place, the one that
appears first in `words` takes it.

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

</details>

### Part 2 —— 矛盾与唯一性

现在 `words` 可能在任何字母表下都不是有序的。如果相邻的两个单词 `words[i]`、`words[i + 1]` 在第一个不同的位置上分别是 `x` 和 `y`，就说这对单词*强制*（force）`x` 排在 `y` 之前。一个列表没有可行字母表，当且仅当下面两种情况至少有一种成立：

- *前缀冲突*（prefix violation）：某个 `words[i + 1]` 是 `words[i]` 的真前缀。
- *环*（cycle）：有字母 `c0, c1, ..., ck`，其中 `k >= 2`，`ck == c0`，`c0, ..., c(k-1)` 互不相同，并且每个字母都被强制排在下一个字母之前。

`recover_alphabet(words)` 返回二元组 `(order, unique)`。`order` 是 Part 1 返回的那个字母表；当且仅当它是 `words` 唯一的可行字母表时，`unique` 为 `True`。输入的数据范围与 Part 1 相同。没有可行字母表时，它抛出 `NoAlphabet`，这是 `ValueError` 的子类：

- 有前缀冲突时，属性 `prefix_at` 是满足条件的最小 `i`。
- 否则，属性 `cycle` 是一个环，写成列表 `[c0, c1, ..., ck]`。任何一个环都算正确。

不适用的那个属性为 `None`。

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

例如：

```text
recover_alphabet(["zok", "zor", "kz", "kzl", "kv", "ok", "vo"])  # ("zkorlv", False)：l 可以放在任何位置
recover_alphabet(["vo", "ov", "ok", "kr", "rk"])                 # ("vokr", True)：这些单词对强制 v < o < k < r
recover_alphabet(["kv", "zor", "zo"])                            # 抛出 NoAlphabet，prefix_at = 1：zo 排在 zor 之后
recover_alphabet(["ok", "kv", "vo", "oo"])                       # 抛出 NoAlphabet，cycle = ["o", "k", "v", "o"]
recover_alphabet(["ok", "kv", "vo", "oo", "o"])                  # 抛出 NoAlphabet，prefix_at = 3，不报告环
```

第四个调用中，这些单词对强制 `o` 在 `k` 之前、`k` 在 `v` 之前、`v` 在 `o` 之前。所以把这个环轮换得到的 `["k", "v", "o", "k"]` 和 `["v", "o", "k", "v"]` 也是正确答案。

<details>
<summary>English Original</summary>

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

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事：有多个可行字母表时返回哪一个，一个都没有时怎么办（本题用固定的并列规则，并抛出说明原因的异常）；一个单词的真前缀可以紧挨着排在它前面，但不能紧挨着排在它后面。

<details>
<summary>English Original</summary>

Points to confirm with the interviewer: which alphabet to return when several fit, and what to do when none does
(here a fixed tie rule, and an exception that says why); and that a proper prefix of a word may come right before
the word but not right after it.

</details>

### Part 1

**规则。** 有序只是对相邻单词的要求，所以 `words` 在某个字母表下有序，当且仅当每对相邻单词都符合顺序。看一对单词 `u`、`v`。如果它们在某些位置上不同，第一个不同的位置 `u[i] != v[i]` 单独决定结果：这对单词符合顺序，当且仅当 `u[i]` 排在 `v[i]` 之前。这就是一条*规则*（rule）`u[i] < v[i]`；位置 `i` 之后的字母不产生规则。如果两个单词没有不同的位置，其中一个就是另一个的前缀。Part 1 保证较短的那个在前，这在任何字母表下都成立，所以这对单词不产生规则。因此，`words` 的可行字母表正好是遵守所有规则的字母顺序，也就是这样一张有向图的*拓扑序*（topological order）：顶点是字母，边是规则。

**最靠前的那个。** *Kahn 算法*（Kahn's algorithm）一次放一个字母，逐步构造拓扑序。如果有规则指向某个字母的那些字母都已经放好，就称这个字母*就绪*（free）。任何一个就绪字母都可以放到下一位。每个可行字母表都以某个就绪字母开头；反过来，每个就绪字母也都是某个可行字母表的开头：其余字母构成一张没有环的图（有字母表遵守所有规则，所以规则中没有环），这张图有拓扑序，而且其中没有字母必须排在这个就绪字母之前。所以第一位最好的选择是在 `words` 中最先出现的就绪字母，后面每一位都可以同样论证。用一个按首次出现排序的*最小堆*（min-heap）存放就绪字母，每次取出的就是这个字母。

**在代码中。** `rank[ch]` 是 `ch` 首次出现的位置。`words` 中的每个字母都有一个，包括没有任何规则提到的字母，例如例子中的 `l`，因为字母表必须给用到的所有字母排序。`after[x]` 存放必须排在 `x` 之后的字母，`n_before[y]` 统计规则 `x < y` 中 `x` 还没放好的条数，降到 0 时 `y` 就绪。两对单词给出的同一条规则只存一次：放好 `x` 时 `n_before[y]` 只减一次，所以一条规则如果算了两次，`y` 就会永远等下去。例子里的规则是 `k < r`、`z < k`、`z < v`、`k < o` 和 `o < v`，每次弹出之前，堆 `free` 中的内容是：

```text
free（按首次出现排序）      弹出
z l                         z
k l                         k
o r l                       o
r l v                       r
l v                         l
v                           v
```

**代价。** 设 `S` 是所有单词的总长度。找出规则花 `O(S)` 时间，最多得到 `len(words) - 1` 条规则；堆里最多有 26 个字母。所以总时间是 `O(S)`。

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

<details>
<summary>English Original</summary>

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

</details>

### Part 2

**前缀冲突。** 如果一对单词中后一个是前一个的真前缀，这对单词在任何字母表下都不符合顺序。这项检查在收集规则时进行：按顺序扫描单词对，在第一对这样的单词处抛出异常，所以得到的是最小的 `i`，而且它发生在找环之前。在题目的最后一个例子里，规则 `o < k`、`k < v`、`v < o` 构成一个环，但抛出的异常带的是 `prefix_at = 3`。

**环。** 没有前缀冲突时，可行字母表存在，当且仅当规则中没有环：拓扑序遵守每条规则；而一个遵守环 `c0 < c1 < ... < c0` 的顺序会把 `c0` 排在它自己之前。Kahn 算法能区分这两种情况。环上的字母永远不会就绪，因为每个字母都在等它前面的那个，所以有环时算法会提前停下。反过来，如果算法提前停下，剩下的每个字母都有一条来自另一个剩下字母的规则，这正是它没有就绪的原因。从任意一个剩下的字母出发，反复走到这样的字母：路线只经过剩下的字母，所以一定会重复某个字母。两次经过之间的那一段倒过来读，就是一个环。所以没有环时，Kahn 算法能放好所有字母。

**找出环。** 代码从最先出现的剩下字母出发往回走，每次走到 `before[ch] & left` 中最先出现的那个字母。它只走到剩下的字母，因为每个剩下的字母前面都有字母，而已经放好的字母前面可能一个都没有。`seen_at` 记录每个字母在路线中的位置；路线第二次走到某个字母时，代码取出从它第一次出现开始的那一段，再接上这个字母，然后倒过来。在第四个例子里，一开始就没有就绪字母，路线是 `o → v → k → o`，倒过来就是环 `["o", "k", "v", "o"]`。

**唯一性。** 如果某一步有两个字母 `x` 和 `y` 都就绪，先放 `x` 和先放 `y` 都能补全成可行字母表，而且这两个字母表不同。如果每一步都只有一个就绪字母，每个可行字母表在这一步都必须放这个字母。所以可行字母表唯一，当且仅当每次从堆中取字母时，堆里都只有一个字母。代码在每次弹出之前检查 `len(free) > 1`；在第一个例子里，第一次弹出时 `z` 和 `l` 都已就绪，所以 `unique` 是 `False`。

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

<details>
<summary>English Original</summary>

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

</details>

### 追问

- 单词逐个到来，每来一个都要给出答案：新单词最多增加一条规则，由它和前一个单词比较得出。当且仅当沿着规则已经能从 `y` 走到 `x` 时，规则 `x < y` 会形成环。
- 找出第一对使可行字母表不再存在的单词：按列表顺序加入规则，并做上面的可达性检查；或者对“仍有可行字母表的列表前缀”的长度做二分查找，`O(S log len(words))`。
- 可行字母表的个数：设 `count(P)` 是已放好的字母集合 `P` 之外的字母的排法数，`count(P)` 等于对每个就绪字母 `x` 求 `count(P ∪ {x})` 之和。`L` 个字母时花 `O(2^L · L)`。对一般的图，统计拓扑序的个数是 #P 完全问题。
- 同一本词典的若干页，每页内部有序，但页的先后未知：只有同一页上的相邻单词产生规则，对这些规则的并集运行同样的算法。

<details>
<summary>English Original</summary>

- Words that arrive one at a time, with the answer wanted after each: a new word adds at most one rule, against
  the word before it, and a rule `x < y` closes a cycle exactly when `x` can already be reached from `y` along rules.
- The first pair after which no alphabet exists: add the rules in list order with that reachability test, or
  binary search on the length of the prefix of the list that still has an alphabet, `O(S log len(words))`.
- The number of alphabets: with `count(P)` the number of ways to order the letters outside a set `P` of placed
  letters, `count(P)` is the sum of `count(P ∪ {x})` over the free letters `x`, `O(2^L · L)` for `L` letters.
  Counting the topological orders of a general graph is #P-complete.
- Several pages of the same dictionary, each sorted, in an unknown order: only adjacent words on the same page give
  rules, and the same algorithm runs on the union of those rules.

</details>

<details>
<summary>验证代码（可运行）</summary>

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
