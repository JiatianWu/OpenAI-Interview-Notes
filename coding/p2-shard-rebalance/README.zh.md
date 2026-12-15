# 带重叠上限的分片再平衡

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE | intervals, greedy, heap, consistent-hashing | 2 个部分 |
<!-- meta:end -->

## 题目

每个*分片*（shard）拥有一段整数键的闭区间 `[start, end]`（满足 `start <= end`，两端均包含在内）。不同分片的区间允许重叠，键的绝对值最大可达 $10^9$。对任意键 $k$，其*覆盖数*（coverage）定义为区间包含 $k$ 的分片数量。

```py
class Shard:
    id: str        # distinct among the shards passed to one call
    start: int
    end: int
```

<details>
<summary>English Original</summary>

A *shard* owns a closed range of integer keys `[start, end]` (`start <= end`, both ends included);
the ranges of different shards may overlap, and keys can be as large in magnitude as $10^9$. For a
key $k$, its *coverage* is the number of shards whose range contains $k$.

</details>

### Part 1 —— 给覆盖数设上限

实现 `rebalance(limit, shards)`：通过收窄或丢弃部分分片，使任意键的覆盖数都不超过 `limit`，同时保证从最小的原始起点到最大的原始终点之间的每一个键，都至少被一个分片覆盖。

要求 `limit >= 1`。函数返回保留下来的分片；每个保留分片的起点和终点都只能向后移动（或不移动），绝不能向前移动：最终 `start >= 原始 start`，且最终 `end >= 原始 end`。

```py
def rebalance(limit: int, shards: list[Shard]) -> list[Shard]:
    """limit >= 1. Returns the surviving shards. A surviving shard's start is >= its original
    start and its end is >= its original end -- never the other way around."""
```

按以下规则依次执行：

1. 将输入按 `start` 升序排序，`start` 相同时按 `end` 升序，再相同时按 `id` 升序（各分片 `id` 互不相同，因此构成严格全序），然后按该顺序逐个处理分片。
2. 处理分片 $s$ 时，将排在 $s$ 之前且已决定保留的分片称为*已保留分片*（kept），它们的区间均取各自经本规则在步骤 4 确定的区间（尚未经过步骤 5 的延长）。仅统计已保留分片的覆盖数，在 $[s.start, s.end]$ 中找到覆盖数严格小于 `limit` 的最小键，将 $s$ 的起点后移至该键；若 $s.start$ 本身已满足条件，则起点不变。
3. 若 $[s.start, s.end]$ 中不存在满足条件的键，则丢弃 $s$，它不会出现在输出中。
4. 否则保留 $s$，其区间更新为 $[\text{新起点}, s.end]$，并加入已保留分片集合，供后续分片处理时使用。
5. 所有分片均完成步骤 2–4 后，令 $E = [\min(start), \max(end)]$ 为*全部*输入分片（包括保留与丢弃的）的包络区间。*空洞*（hole）是指 $E$ 中按步骤 4 区间计算、覆盖数为 0 的极大连续键区间。对每个空洞，找到终点恰好位于空洞前一个键的已保留分片，将其终点延长至空洞的最后一个键；若有多个已保留分片终点相同，优先选起点最小的，起点仍相同时选 `id` 最小的。（$`E`$ 的最小键必定已被覆盖，因此这样的分片必然存在。）

最后返回所有保留分片，按它们最终的 `(start, end, id)` 升序排列。

例如，`limit = 2` 时：

```text
north:  [5, 40]
south:  [5, 42]
east:   [5, 44]
west:   [5, 120]
inland: [6, 42]
coast:  [130, 150]
->
north:  [5, 40]
south:  [5, 42]
east:   [41, 44]     # 起点后移：north 和 south 已经让 [5, 40] 的覆盖数达到 2
west:   [43, 129]    # 起点后移：[5, 42] 上的覆盖数已经全是 2；终点再延长，补上空洞 [121, 129]
coast:  [130, 150]
                     # inland 被丢弃：[6, 42] 里每个键的覆盖数都已经是 2
```

此外，请自行针对上述规则编写测试用例，至少覆盖以下情形：两个分片之间存在空洞、一个分片的区间包含在另一个分片内、多个分片具有完全相同的区间，以及 `limit = 1`。

<details>
<summary>English Original</summary>

Implement `rebalance(limit, shards)`, which narrows and drops shards so that no key's coverage
exceeds `limit`, while every key from the smallest original start to the largest original end stays
covered by at least one shard.

Apply the following rule, in order:

1. Sort the input by `start` ascending, then `end` ascending, then `id` ascending (ids are
   distinct strings, so this is a total order), and process the shards one at a time in that
   order.
2. When shard $s$ is processed, let *kept* be the shards already decided to be kept earlier in
   this order, each with the range this same rule gave it when it was processed (never yet
   extended by step 5). Shift $s$'s start forward to the smallest key in $[s.start, s.end]$
   at which the coverage counted over *kept* alone is strictly less than `limit`; if $s.start$
   itself already qualifies, nothing is shifted.
3. If no key in $[s.start, s.end]$ qualifies, drop $s$ -- it does not appear in the output.
4. Otherwise $s$ is kept with range $[\text{new start}, s.end]$ and joins *kept* for the shards
   processed afterwards.
5. Once every shard has been through steps 2-4, let $E = [\min(start), \max(end)]$ be the
   envelope over *every* input shard, kept or not. A *hole* is a maximal run of keys in $E$ that
   no kept shard covers, using the ranges from step 4. Close each hole by extending the end of the
   kept shard that ends at the key just before the hole up to the hole's last key; if several kept
   shards end there, extend the one with the smallest start, then the smallest id. ($E$'s lowest
   key is always covered, so such a shard always exists.)

Return the survivors sorted by their final `(start, end, id)`.

Example, with `limit = 2`:

```text
north:  [5, 40]
south:  [5, 42]
east:   [5, 44]
west:   [5, 120]
inland: [6, 42]
coast:  [130, 150]
->
north:  [5, 40]
south:  [5, 42]
east:  [41, 44]     # shifted: north and south already fill [5, 40] to coverage 2
west:  [43, 129]    # shifted: coverage is already 2 on all of [5, 42]; extended over the hole [121, 129]
coast: [130, 150]
                    # inland is dropped: every key of [6, 42] already has coverage 2
```

Write your own test cases for the rule as well, covering at least a hole between two shards, one
shard's range contained in another's, several shards with identical ranges, and `limit = 1`.

</details>

### Part 2 —— 增量分片与键路由

像 Part 1 那样对固定批次的分片做整体再平衡，不适合分片逐个增删的动态场景：在键空间中间收窄一个区间，可能连锁牵动多个相邻分片的边界。

本部分不延续 Part 1，而是重新开始：分片不再拥有连续键区间，键到分片的映射由你自己设计。请实现 `ShardRouter`，将每个整数键路由到当前分片集合中的某一个分片，并支持每次增删单个分片。

- `add_shard(shard_id)`：加入 id 为 `shard_id` 的分片；若该分片已存在，抛出 `ValueError`。
- `remove_shard(shard_id)`：删除 id 为 `shard_id` 的分片；若该分片不存在，抛出 `ValueError`。
- `locate(key)`：返回 `key` 所属分片的 id；若当前没有任何分片，抛出 `LookupError`。

```py
class ShardRouter:
    def __init__(self): ...
    def add_shard(self, shard_id: str) -> None: ...     # ValueError if already present
    def remove_shard(self, shard_id: str) -> None: ...  # ValueError if absent
    def locate(self, key: int) -> str: ...              # owner's id; LookupError if there are no shards
```

要求：

- **确定性与无关性**：`locate` 的结果仅取决于键和当前的分片 id 集合，与分片加入顺序无关，也与进程无关（进程重启后，同一个键仍映射到同一个分片）。
- **最小迁移**：仅迁移必须迁移的键——调用 `add_shard(x)` 后，所有归属发生变化的键现在都归 `x`；调用 `remove_shard(x)` 后，所有归属发生变化的键原来都归 `x`。
- **均匀分布**：当存在 $N$ 个分片时，每个分片大约负责 $1/N$ 的键。

示例（在键 `0..29_999` 上）：

```text
r = ShardRouter()
r.add_shard("amber"); r.add_shard("cobalt"); r.add_shard("jade")
    # 三个分片各拥有大约三分之一的键
r.add_shard("slate")
    # 大约四分之一的键改变了所属分片，而且它们现在全都归 "slate"
r.remove_shard("cobalt")
    # 改变所属分片的正好是原来归 "cobalt" 的那些键（同样大约四分之一）
```

<details>
<summary>English Original</summary>

Rebalancing a fixed batch, as in Part 1, does not fit a shard being added or removed one at a
time: narrowing one range in the middle of the key space can shift several neighbours' boundaries.
This part starts over rather than building on Part 1: a shard no longer owns a range of keys, and
the mapping from key to shard is yours to design. Implement `ShardRouter`, which assigns every
integer key to one shard of a set that changes one shard at a time.

Requirements:

- `locate` depends only on the key and the current set of shard ids: not on the order in which the
  shards were added, and not on the process, so a key maps to the same shard after a restart.
- Only the keys that must move do: after `add_shard(x)`, every key whose owner changed is now
  owned by `x`; after `remove_shard(x)`, every key whose owner changed was owned by `x`.
- Keys spread about evenly: with $N$ shards, each owns roughly $1/N$ of them.

Example, over the keys `0..29_999`:

```text
r = ShardRouter()
r.add_shard("amber"); r.add_shard("cobalt"); r.add_shard("jade")
    # each of the three owns roughly a third of the keys
r.add_shard("slate")
    # roughly a quarter of the keys change owner, and every one of them now belongs to "slate"
r.remove_shard("cobalt")
    # exactly the keys "cobalt" owned (again roughly a quarter) change owner
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认两件事：

- 多个分片的 `start` 和 `end` 同时相等时如何打破并列（此处按 `id` 升序）。
- `rebalance` 是否允许原地修改传入的 `Shard` 对象（下文实现不修改输入对象）。

<details>
<summary>English Original</summary>

Worth confirming first: the tie-break when several shards share both `start` and `end` (id order
here), and whether `rebalance` may mutate the `Shard` objects passed in (this implementation does
not).

</details>

### Part 1

**思路**：照字面执行规则，需要逐个键统计覆盖数，而键的绝对值可达 $10^9$。但这条规则正是固定房间数的区间划分问题的经典贪心：把每个分片交给 `limit` 台机器中最早空闲的那台；用最小堆（min-heap）保存各台机器的空闲键，不用看任何一个具体的键就能找到这台机器。

**机器**：设想有 `limit` 台相同的机器。每个已保留分片在其中一台上运行，同一台机器上的分片互不重叠，所以每台机器对一个键至多覆盖一次。一台机器的*空闲键*（free key）是它最后一个分片终点的下一个键，从这个键起机器空闲；没用过的机器处处空闲。

**放置分片**：循环按 `(start, end, id)` 顺序处理分片，对每个分片 `sh`：

1. 选最早空闲的机器。使用中的机器不足 `limit` 台时，选一台没用过的，它在 `sh.start` 就已空闲，所以 `earliest_free = sh.start`；否则从堆 `free_keys` 中弹出最小的空闲键作为 `earliest_free`。
2. 分片从 `new_start = max(sh.start, earliest_free)` 开始：机器在 `sh.start` 已空闲就保留原始起点，否则从机器变空闲的键开始。
3. 若 `new_start > sh.end`，丢弃该分片，并把 `earliest_free` 放回堆中，因为这台机器没有被使用。否则保留分片，生成新的 `Shard(sh.id, new_start, sh.end)`，不修改输入，并把这台机器新的空闲键 `sh.end + 1` 放入堆中。

题目的例子，`limit = 2`：

```text
分片                earliest_free  new_start  结果                      之后的 free_keys
north   [5, 40]     5（未用过）    5          保留为 [5, 40]            [41]
south   [5, 42]     5（未用过）    5          保留为 [5, 42]            [41, 43]
east    [5, 44]     41             41         保留为 [41, 44]           [43, 45]
west    [5, 120]    43             43         保留为 [43, 120]          [45, 121]
inland  [6, 42]     45             45 > 42    丢弃，45 放回堆中         [45, 121]
coast   [130, 150]  45             130        保留为 [130, 150]         [121, 151]
```

**为什么 `new_start` 正是规则要求的起点**：考虑正在放置的分片 `sh` 和一台使用中的机器。这台机器上的每个分片，要么保留了原始起点，要么被后移到机器的空闲键，也就是紧接在这台机器上一个分片之后开始。从机器的最后一个分片往回找，直到最近一个保留了原始起点的分片，这些分片连续覆盖一段键，一直到空闲键减一；这段键的起点是一个原始起点，由于分片按起点顺序处理，它不大于 `sh.start`。所以这台机器覆盖从 `sh.start` 到空闲键减一的每一个键，此后不再覆盖任何键。于是在任意键 `k >= sh.start` 上，已保留分片的覆盖数等于空闲键大于 `k` 的机器数；它小于 `limit`，当且仅当有机器没用过或在 `k` 处已空闲。第一个这样的键就是 `max(sh.start, earliest_free)`。这个键超过 `sh.end` 时，`sh` 的每个键的覆盖数都已经是 `limit`，规则丢弃它。

**为什么覆盖数不会超过 `limit`**：分片只会在机器的空闲键或之后加入这台机器，所以同一台机器上的分片互不重叠；一共 `limit` 台机器，任何键的覆盖数都不会超过 `limit`。因此后移一次就够了：加入 `sh` 不会让 `[new_start, sh.end]` 中任何键的覆盖数超过 `limit`，规则无须在这段区间内继续查找。

**为什么后移不会制造空洞**：后移跳过的每个键，以及被丢弃分片的每个键，在已保留分片中的覆盖数都已经是 `limit` $\ge 1$，而已保留分片之后不会再缩短。因此步骤 5 的空洞恰好就是输入中原本存在的空洞，每个空洞只需延长一个分片，就能把覆盖数从 $0$ 提升到 $1$。

**补洞**：把已保留分片按步骤 4 区间的 `(start, end, id)` 排序，从左到右扫描，同时维护 `frontier`（目前覆盖到的最大键）和 `frontier_owner`（覆盖到 `frontier` 的那个已保留分片）。满足 `sh.start > frontier + 1` 的分片前面留下空洞 `[frontier + 1, sh.start - 1]`，而 `frontier_owner` 恰好终止于空洞前一个键，于是把它延长到 `sh.start - 1`。判断 `sh.end > frontier` 用的是严格大于，所以多个分片终止于同一个键时，最先扫到的那个仍是所有者：起点最小者，起点相同再取 `id` 最小者，与步骤 5 的要求一致。例子中，coast 从 130 开始时，`frontier` 是 west 覆盖到的 120，于是 west 被延长，补上空洞 `[121, 129]`。

**扫描的两端**：扫描可以从 `kept[0].start` 开始，因为第一个被处理的分片不会被后移（那时还没有机器在使用），所以 `kept[0].start` 就是最小的原始起点，它之前没有空洞。最后一个已保留分片之后也无须处理，因为最大的原始终点和输入分片的每个键一样，始终被覆盖。

```python
import heapq


class Shard:
    def __init__(self, id: str, start: int, end: int):
        self.id, self.start, self.end = id, start, end

    def __repr__(self):
        return f"Shard({self.id!r}, {self.start}, {self.end})"


def rebalance(limit: int, shards: list[Shard]) -> list[Shard]:
    """limit >= 1. Returns the surviving shards. A surviving shard's start is >= its original
    start and its end is >= its original end -- never the other way around."""
    # we see the shift rule as the greedy that gives each job to the earliest free of `limit` machines
    # a machine is busy on every key before its free key, so a shard starts at max(start, earliest free key)
    # if that start is past the end, every key of the shard already has coverage `limit`: we drop it
    if not shards:
        return []
    ordered_shards = sorted(shards, key=lambda sh: (sh.start, sh.end, sh.id))

    # first we shift or drop each shard
    free_keys = []  # min-heap of "next free key" for the machines in use; size <= limit
    kept = []
    for sh in ordered_shards:
        if len(free_keys) < limit:
            earliest_free = sh.start  # an unused machine is always free
        else:
            earliest_free = heapq.heappop(free_keys)
        new_start = max(sh.start, earliest_free)
        if new_start > sh.end:
            heapq.heappush(free_keys, earliest_free)  # warning: hand the machine back unused, don't drop it
            continue
        kept.append(Shard(sh.id, new_start, sh.end))  # warning: a new Shard, the input is not mutated
        heapq.heappush(free_keys, sh.end + 1)

    if not kept:
        return []

    # then we fill the gaps: scan the kept shards in (start, end, id) order of their step-4 ranges
    kept.sort(key=lambda sh: (sh.start, sh.end, sh.id))
    # warning: the very first processed shard is never shifted (the heap starts empty),
    # so kept[0].start == min(all starts) and the first iteration never sees a hole
    frontier = kept[0].start - 1  # the largest key covered so far
    frontier_owner = None  # the kept shard that reaches the frontier
    for sh in kept:
        if sh.start > frontier + 1:
            frontier_owner.end = sh.start - 1  # warning: only stretches over keys with coverage 0
        if sh.end > frontier:  # warning: strict '>', ties go to the smallest (start, id)
            frontier, frontier_owner = sh.end, sh
    # warning: no hole after the last kept shard, the largest input end is always covered

    kept.sort(key=lambda sh: (sh.start, sh.end, sh.id))
    return kept
```

**代价**：排序耗时 $O(n \log n)$；堆中至多同时保存 `limit` 个空闲键，所以 $n$ 个分片各自做一次出堆与入堆，每次 $O(\log(\min(n, limit)))$；补洞阶段的两次排序同样是 $O(n \log n)$。总计 $O(n \log n)$，全程不需要逐个查看键。

<details>
<summary>English Original</summary>

**The idea.** Applied literally, the rule counts coverage key by key, and keys go up to $10^9$ in magnitude. But
the rule is the classic greedy of interval partitioning with a fixed number of rooms: it gives each shard to
whichever of `limit` machines frees up first, and a min-heap of the machines' free keys finds that machine without
looking at a single key.

**Machines.** Picture `limit` identical machines. Every kept shard runs on one of them, and the shards on one
machine never overlap, so each machine covers a key at most once. A machine's *free key* is the key right after the
end of its last shard, from which on it is free; an unused machine is free everywhere.

**Placing a shard.** The loop takes the shards in `(start, end, id)` order and, for each shard `sh`:

1. Picks the machine that frees up first. While fewer than `limit` machines are in use, that is an unused one,
   free already at `sh.start`, so `earliest_free = sh.start`; otherwise `earliest_free` is the smallest free key,
   popped from the heap `free_keys`.
2. Starts the shard at `new_start = max(sh.start, earliest_free)`: its own start if the machine is free there,
   otherwise the key where the machine frees up.
3. If `new_start > sh.end`, drops the shard and pushes `earliest_free` back, since the machine was not used.
   Otherwise keeps the shard as a new `Shard(sh.id, new_start, sh.end)`, leaving the input untouched, and pushes
   the machine's new free key `sh.end + 1`.

The example, with `limit = 2`:

```text
shard               earliest_free  new_start  result                    free_keys after
north   [5, 40]     5 (unused)     5          kept as [5, 40]           [41]
south   [5, 42]     5 (unused)     5          kept as [5, 42]           [41, 43]
east    [5, 44]     41             41         kept as [41, 44]          [43, 45]
west    [5, 120]    43             43         kept as [43, 120]         [45, 121]
inland  [6, 42]     45             45 > 42    dropped, 45 pushed back   [45, 121]
coast   [130, 150]  45             130        kept as [130, 150]        [121, 151]
```

**Why `new_start` is the start the rule asks for.** Take the shard `sh` being placed, and one machine in use. Each
shard of that machine either kept its own start or was shifted to start at the machine's free key, right after the
machine's previous shard. Going back from the machine's last shard to the last one that kept its own start, the
shards cover an unbroken run of keys up to the free key minus one, and the run begins at an original start, which
is at most `sh.start` because shards are processed in start order. So the machine covers every key from `sh.start`
up to its free key minus one, and nothing after. At a key `k >= sh.start`, the coverage over *kept* is therefore
the number of machines whose free key is greater than `k`; it is below `limit` exactly when some machine is unused
or free at `k`. The first such key is `max(sh.start, earliest_free)`. When that key is past `sh.end`, every key of
`sh` already has coverage `limit`, and the rule drops it.

**Why coverage never exceeds `limit`.** A shard joins a machine only at or after its free key, so the shards of a
machine never overlap, and with `limit` machines no key is covered more than `limit` times. One shift is therefore
enough: adding `sh` cannot push any key of `[new_start, sh.end]` above `limit`, so the rule never has to look
further inside the range.

**Why shifts open no hole.** Every key a shift skips, and every key of a dropped shard, already has coverage
`limit` $\ge 1$ among the kept shards, and kept shards are never shortened afterwards. So the holes of step 5 are
exactly the holes already present in the input, and filling each with a single shard raises its coverage from $0$
to $1$.

**Filling the holes.** The kept shards are sorted by the `(start, end, id)` of their step-4 ranges and swept from
left to right, with `frontier`, the largest key covered so far, and `frontier_owner`, the kept shard that reaches
it. A shard with `sh.start > frontier + 1` leaves the hole `[frontier + 1, sh.start - 1]`, and `frontier_owner`,
which ends at the key just before the hole, is extended to `sh.start - 1`. The test `sh.end > frontier` is strict,
so among shards that end at the same key the first one swept stays the owner: the smallest start, then the smallest
id, as step 5 asks. In the example, `frontier` is 120, reached by west, when coast starts at 130, so west is
extended over the hole `[121, 129]`.

**The two ends of the sweep.** It can start at `kept[0].start`: the first shard processed is never shifted, since
no machine is in use yet, so `kept[0].start` is the smallest input start and no hole lies before it. Nothing is
needed after the last kept shard either, since the largest input end, like every key of an input shard, stays
covered.

**Cost.** Sorting is $O(n \log n)$; the heap never holds more than `limit` free keys, so each of the $n$ shards
costs $O(\log(\min(n, limit)))$ for one pop and one push, and the two sorts in the gap-fill pass are $O(n \log n)$
again: $O(n \log n)$ in total, and no step ever inspects an individual key.

</details>

### Part 2

**思路**：用哈希给每个分片和每个键一个固定的位置，键归它之后最近的那个分片位置。这样增删一个分片时，只有紧挨着这个分片自身位置的键会移动，键的归属也与以往变动的先后顺序无关。

**哈希环**：把哈希值首尾相接想成一个圆，即*哈希环*（ring）。每个分片在环上占 `num_vnodes` 个点，即它的*虚拟节点*（virtual node，简称 vnode），位置是字符串 `"{shard_id}#0"`、`"{shard_id}#1"` 等的哈希值；每个键的位置是 `str(key)` 的哈希值。键归顺时针方向离它最近的虚拟节点，越过最大哈希值后绕回最小的。这就是带虚拟节点的*一致性哈希*（consistent hashing）。

**`locate`**：哈希环存成两个按哈希值升序排列的平行列表：`ring_hashes`，以及 `ring_owners`，其中 `ring_owners[i]` 是位于 `ring_hashes[i]` 的虚拟节点所属的分片。`bisect_left` 找到第一个哈希值不小于键哈希的虚拟节点；下标等于列表长度时绕回 0。

**为什么用 `hashlib.md5`**：Python 内置的 `hash()` 对字符串的结果每个进程都不同，因为 `PYTHONHASHSEED` 会把它随机化；而 `ring_hash` 在任何进程里结果都一样。所以虚拟节点的位置只取决于分片 id；两个列表又始终按哈希值排序，所以无论分片按什么顺序加入，哈希环都完全相同，这正是第一条要求。

**只迁移必须迁移的键**：插入一个新虚拟节点 $v$，归属改变的恰好是 $v$ 与它前一个虚拟节点之间那段弧上的键：它们从原先拥有整段弧的分片转到 $v$ 所属的分片，其他弧以及其他键都不受影响。删除虚拟节点正好相反：这段弧上的键转给它后面的下一个虚拟节点，其他都不变。`add_shard(x)` 只插入 `x` 的虚拟节点，所以移动的键现在都归 `x`；`remove_shard(x)` 只删除 `x` 的虚拟节点，所以移动的键原来都归 `x`。

**为什么需要虚拟节点**：虚拟节点是为第三条要求服务的。若每个分片在环上只有一个点，弧长差异极大：在 20 个分片的实测中，最大份额达到公平份额 $1/N$ 的 3.5 倍。每个分片的份额是 `num_vnodes` 段独立弧长之和，所以相对标准差缩小到约 $`1/\sqrt{\text{num\_vnodes}}`$：取 150 时约 8%，在同样 20 个分片上实测为 11%。

在题目的例子里，键 `0..29_999` 中，三个分片分别拥有 10,049 个（amber）、10,192 个（cobalt）和 9,759 个（jade）。加入 slate 后有 7,333 个键移动，约占四分之一，全部转到 slate，且来自全部三个分片；再删除 cobalt，移动的恰好是 cobalt 的 7,548 个键，分别转到 amber、jade 和 slate，其他键都不动。

```python
import bisect
import hashlib


def ring_hash(text: str) -> int:
    """Deterministic 128-bit MD5 ring position for text, stable across processes."""
    return int(hashlib.md5(text.encode()).hexdigest(), 16)  # warning: not hash(), PYTHONHASHSEED changes it


class ShardRouter:
    def __init__(self, num_vnodes: int = 150):
        self.num_vnodes = num_vnodes
        self.ring_hashes = []  # sorted
        self.ring_owners = []  # ring_owners[i] owns ring_hashes[i]
        self.shards = set()

    def add_shard(self, shard_id: str) -> None:
        """Inserts shard_id's virtual nodes onto the ring. Raises ValueError if already present."""
        if shard_id in self.shards:
            raise ValueError(f"shard already present: {shard_id}")
        self.shards.add(shard_id)
        for v in range(self.num_vnodes):
            h = ring_hash(f"{shard_id}#{v}")
            i = bisect.bisect_left(self.ring_hashes, h)
            self.ring_hashes.insert(i, h)  # warning: O(T) per insertion, a plain sorted list
            self.ring_owners.insert(i, shard_id)

    def remove_shard(self, shard_id: str) -> None:
        """Removes shard_id and all its virtual nodes from the ring. Raises ValueError if absent."""
        if shard_id not in self.shards:
            raise ValueError(f"no such shard: {shard_id}")
        self.shards.discard(shard_id)
        # we rebuild both lists in one linear pass
        kept_vnodes = [(h, owner) for h, owner in zip(self.ring_hashes, self.ring_owners) if owner != shard_id]
        self.ring_hashes = [h for h, _ in kept_vnodes]
        self.ring_owners = [owner for _, owner in kept_vnodes]

    def locate(self, key: int) -> str:
        """Returns the shard id owning key on the ring. Raises LookupError if there are no shards."""
        if not self.ring_hashes:
            raise LookupError("locate() called with no shards")
        # the owner is the first vnode at or after the key's hash, clockwise
        i = bisect.bisect_left(self.ring_hashes, ring_hash(str(key)))
        if i == len(self.ring_hashes):
            i = 0  # wrap past the largest hash
        return self.ring_owners[i]
```

**代价**：设环上共有 $T$ 个虚拟节点，则 `locate` 为 $O(\log T)$；`add_shard` 会执行 `num_vnodes` 次 `list.insert`，每次移动尾部元素的代价为 $O(T)$，合计 $`O(\text{num\_vnodes} \cdot T)`$；`remove_shard` 通过单次线性扫描重建两个列表，复杂度为 $O(T)$（与 `num_vnodes` 无关）。若将普通列表替换为平衡树或跳表（skip list），`add_shard` 也可降至 $`O(\text{num\_vnodes} \log T)`$。

**实测与替代方案**：在 12 个分片、每分片 150 个虚拟节点的环上，加入第 13 个分片导致键 `0..19_999` 中 8.1% 发生迁移，接近理想值 $`1/13 \approx 7.7\%`$；删除 13 个分片中的 1 个则迁移了 8.4%。另一种替代方案是*最高随机权重哈希*（rendezvous hashing）：将每个键直接路由给 `(key, shard_id)` 哈希值最大的分片，无需维护哈希环即可满足全部三条要求，代价是单次 `locate` 为 $O(N)$。

<details>
<summary>English Original</summary>

**The idea.** Give every shard and every key a fixed position, chosen by a hash, and let a key belong to the next
shard position after its own. Adding or removing a shard then moves only the keys next to that shard's own
positions, and no key's owner depends on the order of past changes.

**The ring.** Picture the hash values bent into a circle, the *ring*. Each shard is placed at `num_vnodes` points
of it, its *virtual nodes* (vnodes), at the hashes of the strings `"{shard_id}#0"`, `"{shard_id}#1"`, and so on;
each key is placed at the hash of `str(key)`. A key belongs to the first vnode clockwise from it, wrapping past the
largest hash back to the smallest. This is *consistent hashing* with virtual nodes.

**`locate`.** The ring is stored as two parallel lists sorted by hash: `ring_hashes`, and `ring_owners`, where
`ring_owners[i]` is the shard of the vnode at `ring_hashes[i]`. `bisect_left` finds the first vnode at or after the
key's hash, and an index equal to the length of the list wraps to 0.

**Why `hashlib.md5`.** The built-in `hash()` of a string changes from one process to the next, since
`PYTHONHASHSEED` randomizes it, while `ring_hash` gives the same value in every process. So the vnode positions
depend only on the shard ids, and since both lists are kept sorted by hash, the ring is the same whatever order the
shards were added in, which is the first requirement.

**Only the keys that must move.** Inserting one new vnode $v$ changes the owner of exactly the keys in the arc
between $v$ and the vnode immediately before it: they move from whatever shard owned that whole arc before to $v$'s
shard, and every other arc, hence every other key, is untouched. Removing a vnode is the same statement backwards:
its arc's keys move to the vnode now immediately after it, and nothing else changes. `add_shard(x)` inserts only
vnodes of `x`, so every key that moves now belongs to `x`; `remove_shard(x)` removes only vnodes of `x`, so every
key that moves belonged to `x`.

**Why virtual nodes.** They are there for the third requirement. With one point per shard, arc lengths vary
widely: among 20 shards, the largest share measured was 3.5 times the fair $1/N$. A shard's share is the sum of
`num_vnodes` independent arcs, so its relative spread shrinks to about $`1/\sqrt{\text{num\_vnodes}}`$: 8% at 150,
and 11% measured over the same 20 shards.

On the example of the statement, over the keys `0..29_999`, the three shards own 10,049 (amber), 10,192 (cobalt)
and 9,759 (jade) keys. Adding slate moves 7,333 keys, about a quarter, every one of them to slate and from all
three shards; removing cobalt then moves exactly cobalt's 7,548 keys, to amber, jade and slate, and no other key.

**Cost.** `locate` is $O(\log T)$ for a ring of $T$ vnodes total. `add_shard` does `num_vnodes` separate
`list.insert` calls, each $O(T)$ to shift the tail of the list, so $`O(\text{num\_vnodes} \cdot T)`$
per call; `remove_shard` rebuilds both lists in one linear pass instead, so it costs $O(T)$
regardless of `num_vnodes`. A balanced tree or skip list in place of the plain list would bring
`add_shard` down to $`O(\text{num\_vnodes} \log T)`$ too. With 12 shards and 150 virtual nodes each,
adding a 13th shard moved 8.1% of the keys `0..19_999`, close to the $`1/13 \approx 7.7\%`$ an evenly
split ring would move; removing one of the 13 moved 8.4%. *Rendezvous hashing* (each key goes to
the shard with the largest hash of the pair `(key, shard_id)`) meets the same three requirements
without a ring, at $O(N)$ per `locate`.

</details>

### 追问

- **数据迁移量度量**：Part 1 的规则并未显式最小化数据迁移量，而是只允许起点或终点向后移动。其真实迁移代价取决于按“键数”还是按“字节数”度量——当不同分片中单键负载（payload）大小差异很大时，这两种度量方式会产生明显分歧。
- **处理顺序决定谁让步**：起点相同的分片中，较短的分片先处理，承担起点后移的是较长的分片。若改为优先保留较大或存活时间较长的分片，仅向后移动起点的规则便会失效——因为对后处理的分片而言，覆盖数已满 `limit` 的键可能出现在其区间中间。
- **热点键（hot keys）问题**：Part 2 的哈希环平衡的是各分片的键*数量*，而非查询流量（QPS）。若某个分片因少数极热门的键成为热点，需单独处理，例如为这些键维护单键覆盖路由表（per-key override table），或将其多副本复制分散读取。
- **增量向 Part 1 结果插入单个分片**：在已再平衡的 Part 1 输出中新增一个区间分片时，无需全局重跑——可能受影响的仅限于区间与新分片相交的已保留分片；另外，若新分片的起点落在原包络终点之后且中间存在空洞，则需要同步调整被延长去填补该空洞的那个已保留分片。

<details>
<summary>English Original</summary>

- Part 1's rule does not explicitly minimize how much data moves; it only ever moves a start or an
  end forward. What that costs depends on whether movement is counted in keys or in bytes, which
  diverge when per-key payload sizes vary a lot between shards.
- The processing order decides who yields: among shards with the same start, the shorter ones are
  processed first and the longer ones take the shifts. Processing large or long-lived shards first
  instead breaks the start-only shift, since a later shard's keys at coverage `limit` may then sit
  in the middle of its range.
- The hash ring in Part 2 balances key *count* per shard, not query rate; a shard that is hot
  because of a handful of very popular keys needs separate handling, such as routing those keys
  through a per-key override table or replicating them.
- Adding one new range shard to an already-rebalanced Part 1 output does not need a full re-run:
  only the kept shards whose range intersects the new one can change, plus, if the new shard starts
  past the envelope's end with a hole in between, the kept shard extended to meet it.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import collections
import hashlib
import itertools
import random
import statistics


def reference_rebalance(limit, shards):
    """Independent reading of the rule: sort by (start, end, id); for each shard scan its own
    range key by key and stop at the first key where coverage among ALREADY-KEPT shards is below
    `limit`; if no such key exists, drop it. Then walk the envelope key by key and give every
    zero-coverage key to the kept shard that ends right before it (smallest start, then id).
    No heap, no helper shared with rebalance() -- only meant for small coordinate ranges."""
    order = sorted(shards, key=lambda sh: (sh.start, sh.end, sh.id))
    kept = []  # [id, start, end]
    for sh in order:
        new_start = None
        for k in range(sh.start, sh.end + 1):
            cov = sum(1 for _, ks, ke in kept if ks <= k <= ke)
            if cov < limit:
                new_start = k
                break
        if new_start is not None:
            kept.append([sh.id, new_start, sh.end])
    if not kept:
        return []
    lo, hi = min(sh.start for sh in shards), max(sh.end for sh in shards)
    for k in range(lo, hi + 1):
        if sum(1 for _, ks, ke in kept if ks <= k <= ke) == 0:
            assert not any(sh.start <= k <= sh.end for sh in shards)   # holes come only from the input
            owner = min((g for g in kept if g[2] == k - 1), key=lambda g: (g[1], g[0]))
            owner[2] = k
    kept.sort(key=lambda g: (g[1], g[2], g[0]))
    return [Shard(i, s, e) for i, s, e in kept]


def check_properties(limit, shards, out):
    by_id = {s.id: s for s in shards}
    for sh in out:
        orig = by_id[sh.id]
        assert sh.start >= orig.start and sh.end >= orig.end, (sh, orig)   # warning: truncate then extend only
    lo, hi = min(s.start for s in shards), max(s.end for s in shards)
    for k in range(lo, hi + 1):
        cov = sum(1 for sh in out if sh.start <= k <= sh.end)
        assert cov <= limit, (limit, shards, out, k, cov)
        assert cov >= 1, (limit, shards, out, k, cov)


def as_tuples(out):
    return [(s.id, s.start, s.end) for s in out]


def gen_shard_sets(n, coord_max):
    ids = [chr(ord('A') + i) for i in range(n)]
    for combo in itertools.product(itertools.combinations_with_replacement(range(coord_max + 1), 2), repeat=n):
        yield [Shard(ids[i], combo[i][0], combo[i][1]) for i in range(n)]


checked = 0
for n in (1, 2, 3, 4):
    for limit in (1, 2, 3):
        for shards in gen_shard_sets(n, coord_max=4):
            got = rebalance(limit, shards)
            assert as_tuples(got) == as_tuples(reference_rebalance(limit, shards)), (limit, shards, got)
            check_properties(limit, shards, got)
            checked += 1
print(f"exhaustive: {checked} shard sets (<= 4 shards, coordinates 0..4), 0 mismatches with the reference")

rng = random.Random(0)
for trial in range(6000):
    n = rng.randint(0, 8)
    limit = rng.randint(1, 4)
    span = 12 if trial % 2 else 40              # the narrow span produces many ties
    ids = rng.sample("abcdefghij", n)
    shards = [Shard(ids[i], *sorted((rng.randint(0, span), rng.randint(0, span)))) for i in range(n)]
    got = rebalance(limit, shards)
    assert as_tuples(got) == as_tuples(reference_rebalance(limit, shards)), (limit, shards, got)
    if shards:
        check_properties(limit, shards, got)
print("random: 6000 trials against the reference, all agree, all three properties hold")

ex1 = [Shard('north', 5, 40), Shard('south', 5, 42), Shard('east', 5, 44), Shard('west', 5, 120),
       Shard('inland', 6, 42), Shard('coast', 130, 150)]
assert as_tuples(rebalance(2, ex1)) == [
    ('north', 5, 40), ('south', 5, 42), ('east', 41, 44), ('west', 43, 129), ('coast', 130, 150)]
assert as_tuples(ex1) == [('north', 5, 40), ('south', 5, 42), ('east', 5, 44), ('west', 5, 120),
                          ('inland', 6, 42), ('coast', 130, 150)]   # the input is not mutated

# y (processed first) and x both end up as [3, 6]; the hole [7, 9] goes to x, the smaller id
tie = [Shard('m', 0, 2), Shard('n', 0, 2), Shard('y', 1, 6), Shard('x', 3, 6), Shard('p', 10, 12)]
assert as_tuples(rebalance(2, tie)) == [('m', 0, 2), ('n', 0, 2), ('y', 3, 6), ('x', 3, 9), ('p', 10, 12)]

# keys up to 1e9 in magnitude: check the cap and the absence of holes with an endpoint sweep
rng = random.Random(3)
big = []
for i in range(20_000):
    lo_key = rng.randint(-10**9, 10**9)
    big.append(Shard(f"b{i}", lo_key, lo_key + rng.randint(0, 10**6)))
out = rebalance(3, big)
events = sorted([(s.start, 1) for s in out] + [(s.end + 1, -1) for s in out])   # -1 sorts first
assert events[0][0] == min(s.start for s in big) and events[-1][0] == max(s.end for s in big) + 1
active, position = 0, events[0][0]
for key, delta in events:
    assert key == position or active >= 1       # every key of [position, key - 1] is covered
    active, position = active + delta, key
    assert active <= 3
print(f"large keys: {len(big)} shards -> {len(out)} kept, cap and coverage hold")

# Follow-up: adding one shard to a rebalanced output only changes the shards it intersects,
# plus the shard extended to meet it when it starts past the envelope with a hole in between
rng = random.Random(2)
for _ in range(3000):
    limit = rng.randint(1, 3)
    base = [Shard(f"s{i}", *sorted((rng.randint(0, 25), rng.randint(0, 25)))) for i in range(rng.randint(1, 6))]
    out = rebalance(limit, base)
    new = Shard("new", *sorted((rng.randint(0, 30), rng.randint(0, 30))))
    again = {s.id: (s.start, s.end) for s in rebalance(limit, out + [new])}
    hi = max(s.end for s in out)
    may_change = {s.id for s in out if s.start <= new.end and new.start <= s.end}
    if new.start > hi + 1:
        may_change.add(min((s for s in out if s.end == hi), key=lambda s: (s.start, s.id)).id)
    assert all(again.get(s.id) == (s.start, s.end) for s in out if s.id not in may_change)
print("follow-up: 3000 single-shard additions touched only the predicted shards")


def md5_int(text):
    return int(hashlib.md5(text.encode()).hexdigest(), 16)


def clockwise_owner(shard_ids, num_vnodes, key):
    """Independent of ShardRouter's lists and bisect: the vnode at the smallest clockwise distance."""
    kh = md5_int(str(key))
    dist, owner = min(((md5_int(f"{sid}#{v}") - kh) % (1 << 128), sid)
                      for sid in shard_ids for v in range(num_vnodes))
    return owner


trio = ["amber", "cobalt", "jade"]
small = ShardRouter(num_vnodes=5)
for sid in trio:
    small.add_shard(sid)
top = max(md5_int(f"{sid}#{v}") for sid in trio for v in range(5))
wrap_keys = [k for k in range(5000) if md5_int(str(k)) > top]    # hash past the largest vnode
assert len(wrap_keys) > 50
for k in list(range(2000)) + wrap_keys:
    assert small.locate(k) == clockwise_owner(trio, 5, k)
reverse = ShardRouter(num_vnodes=5)
for sid in reversed(trio):
    reverse.add_shard(sid)
assert all(reverse.locate(k) == small.locate(k) for k in range(5000))   # independent of add order
print(f"Part 2: locate agrees with the clockwise-distance owner, including {len(wrap_keys)} wrap-around keys")

rng = random.Random(1)
router, present, keys, owners = ShardRouter(), [], range(4000), None
for step in range(30):
    if present and (len(present) > 6 or rng.random() < 0.4):
        x = rng.choice(present)
        present.remove(x)
        router.remove_shard(x)
    else:
        x = f"shard-{step}"
        present.append(x)
        router.add_shard(x)
    now = {k: router.locate(k) for k in keys} if present else None
    if owners and now:
        for k in keys:
            if now[k] != owners[k]:
                assert x in (now[k], owners[k]) and (now[k] == x) == (x in present)
    owners = now
print("Part 2: 30 random additions and removals, every moved key moved to or from that shard")

ex = ShardRouter()
for sid in trio:
    ex.add_shard(sid)
keys = range(30_000)
before = {k: ex.locate(k) for k in keys}
share = collections.Counter(before.values())
assert all(0.28 < share[s] / len(keys) < 0.39 for s in trio)
ex.add_shard("slate")
after_add = {k: ex.locate(k) for k in keys}
moved = [k for k in keys if before[k] != after_add[k]]
assert all(after_add[k] == "slate" for k in moved) and 0.2 < len(moved) / len(keys) < 0.3
ex.remove_shard("cobalt")
after_remove = {k: ex.locate(k) for k in keys}
moved = {k for k in keys if after_add[k] != after_remove[k]}
assert moved == {k for k in keys if after_add[k] == "cobalt"} and 0.2 < len(moved) / len(keys) < 0.3

ring = ShardRouter(num_vnodes=150)
for sid in [f"shard-{i}" for i in range(12)]:
    ring.add_shard(sid)
sample_keys = range(20_000)
before = {k: ring.locate(k) for k in sample_keys}
ring.add_shard("shard-new")
after_add = {k: ring.locate(k) for k in sample_keys}
moved_add = sum(before[k] != after_add[k] for k in sample_keys) / len(sample_keys)
ring.remove_shard("shard-0")
moved_remove = sum(after_add[k] != ring.locate(k) for k in sample_keys) / len(sample_keys)
assert 0.06 < moved_add < 0.10 and 0.06 < moved_remove < 0.10
print(f"Part 2: adding a 13th shard moved {moved_add:.1%} of the keys, removing 1 of 13 moved {moved_remove:.1%}")

twenty = [f"shard-{i}" for i in range(20)]
for num_vnodes in (1, 150):
    r = ShardRouter(num_vnodes=num_vnodes)
    for sid in twenty:
        r.add_shard(sid)
    count = collections.Counter(r.locate(k) for k in range(20_000))
    fair = [count[s] * len(twenty) / 20_000 for s in twenty]     # 1.0 = exactly 1/N
    print(f"Part 2: 20 shards x {num_vnodes} vnodes: largest share {max(fair):.2f}x fair, "
          f"relative spread {statistics.pstdev(fair):.0%}")
    if num_vnodes == 1:
        assert max(fair) > 2.5
    else:
        assert statistics.pstdev(fair) < 0.15 and 0.65 < min(fair) and max(fair) < 1.35

print("all checks passed")
```

</details>

</details>
