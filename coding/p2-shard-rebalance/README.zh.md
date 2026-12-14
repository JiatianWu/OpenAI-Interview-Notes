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

上述起点后移规则，本质上就是经典的贪心区间调度问题：有 `limit` 台相同的机器，每次把新作业分配给最早空闲的那台（区间划分 / 固定房间数的“会议室”问题）。

用最小堆（min-heap）维护各台机器下一次变空闲的键（初始时所有机器都空闲）：

- 处理分片 $s$ 时，取出空闲键最小的机器，记其空闲键为 $t$。
- 若 $t \le s.start$，$`s`$ 保留原始起点；否则起点后移为 $t$（即 $\max(s.start, t)$）。
- 若该新起点大于 $s.end$，则将这台机器原样放回堆中并丢弃 $s$；否则保留 $s$，并将该机器的空闲键更新为 $s.end + 1$。

**为何 $\max(s.start, t)$ 恰好是规则要求的最小键？** 每台机器在区间 $[s.start, \text{该机器空闲键} - 1]$ 的每个键上都处于忙碌状态——它最近分配到的区间要么保留了原始起点（因分片按起点升序处理，故不大于 $s.start$），要么紧接在这台机器上一区间结束之后（归纳同样成立）。因此 $[s.start, t - 1]$ 中的每个键都被全部 `limit` 台机器覆盖；而在 $\max(s.start, t)$ 处被选中的机器空闲。当该键超过 $s.end$ 时即丢弃 $s$，恰好对应步骤 3。

**为何只需后移一次、覆盖数绝不会超过 `limit`？**

- 每台机器只有在上一个区间完全结束后才会接收新分片，因此单台机器的区间两两不相交；一共 `limit` 台机器，任意键的覆盖数都不可能超过 `limit`。
- 无需在 $[\text{新起点}, s.end]$ 内部继续排查覆盖数是否会再次升回 `limit`：被选中的机器在全部 `limit` 台机器中空闲键*最小*，它一旦空闲便会在之后所有键上持续贡献 $0$；其余 `limit - 1` 台机器每台至多贡献 $1$，因此在新起点及之后的任意键上，加入 $s$ 后的覆盖数至多为 `limit`。

**为何起点后移不会制造新空洞？** 后移跳过的每个键、以及被丢弃分片的每个键，在已保留分片中都已拥有 `limit` $\ge 1$ 的覆盖数，而已保留分片之后不会再缩短。因此步骤 5 的空洞就是输入原本存在的空洞，每个空洞只需延长单个分片即可将覆盖数从 $0$ 提升到 $1$。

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

复杂度分析：初始排序耗时 $O(n \log n)$；最小堆中至多同时保存 `limit` 个空闲键，因此 $n$ 个分片各自执行一次出堆与入堆，单次代价为 $O(\log(\min(n, limit)))$；补洞阶段的两次排序同样耗时 $O(n \log n)$。总体时间复杂度为 $O(n \log n)$，全程无需逐个遍历键。

<details>
<summary>English Original</summary>

The shift rule is exactly the classic greedy for assigning jobs to the earliest-available one of
`limit` identical machines (interval partitioning / "meeting rooms" with a fixed room count).
Track, for each machine, the next key at which it is free (every machine starts free). Give shard
$s$ to the machine with the smallest free key $t$: if $t \le s.start$, $s$ keeps its own start,
otherwise its start becomes $t$; if that start is past $s.end$, hand the machine back unused and
drop $s$, otherwise the machine's free key becomes $s.end + 1$.

This start, $\max(s.start, t)$, is exactly the key the rule looks for. Every machine is busy on
every key from $s.start$ up to its free key minus one: its latest range either kept its own start,
which is at most $s.start$ because shards arrive in start order, or was shifted to begin right
where the machine's previous range ended, and the same argument applies to that range. So every
key in $[s.start, t - 1]$ is covered by all `limit` machines, while at $\max(s.start, t)$ the
chosen machine is free; when that key is past $s.end$, the rule drops $s$, as step 3 requires.

Because a shard only ever joins a machine once that machine's previous range has fully ended,
every machine's own assigned ranges are pairwise disjoint, so at most one of them can cover any
given key -- with `limit` machines, coverage can never exceed `limit`. A single shift is enough,
with no need to check further inside $[\text{new start}, s.end]$ for a later key where coverage
climbs back to `limit`: the chosen machine has the *smallest* free key among all `limit` machines,
so once it is free it stays free at every later key too, contributing $0$ there for good; the
other `limit - 1` machines contribute at most $1$ each, so together they cover any key at or past
$\text{new start}$ at most `limit - 1` times, and adding $s$ brings that to at most `limit`.

Shifts never open a hole: every key a shift skips, and every key of a dropped shard, already has
coverage `limit` $\ge 1$ among the kept shards, and kept shards are never shortened afterwards. So
the holes of step 5 are exactly the holes already present in the input, and filling each with a
single shard raises its coverage from $0$ to $1$.

Sorting is $O(n \log n)$; the heap never holds more than `limit` free times, so each of the $n$
shards costs $O(\log(\min(n, limit)))$ for one pop and one push, and the two sorts in the gap-fill
pass are $O(n \log n)$ again -- $O(n \log n)$ total, and no step ever inspects an individual key.

</details>

### Part 2

采用*一致性哈希*（consistent hashing）配合*虚拟节点*（virtual node，简称 vnode）。将哈希值空间视为一个首尾相接的环：把每个分片映射到环上的 `num_vnodes` 个虚拟节点，同时将每个键哈希到同一个环上，并把键分配给沿顺时针方向离它最近的虚拟节点（越过最大哈希值则绕回最小节点）。

实现细节：使用确定性的 `hashlib.md5` 而非 Python 内置的 `hash()`（后者受 `PYTHONHASHSEED` 影响，跨进程会随机变化），从而保证虚拟节点位置仅取决于分片 id，满足第一条要求。哈希环用两个按哈希值升序排列的平行列表保存，`locate` 通过二分查找（`bisect`）找到首个哈希值不小于键哈希的虚拟节点，越界时绕回下标 0。

**为何满足最小迁移？** 插入新的虚拟节点 $v$ 时，归属发生变化的恰好是 $v$ 与其逆时针前驱节点之间那段弧上的键——它们从该弧原先的归属分片迁移到 $v$ 所属分片，其余所有弧不受任何影响。删除虚拟节点则是逆过程：该弧上的键全部移交给顺时针后继虚拟节点。`add_shard` 和 `remove_shard` 各自仅影响 `num_vnodes` 段弧，因此只有必须迁移的键才会移动。

**为何需要虚拟节点？** 若每个分片在环上只有 1 个点，弧长方差极大：在 20 个分片的实测中，最大分片占比达到公平份额 $1/N$ 的 3.5 倍。引入虚拟节点后，每个分片的份额是 `num_vnodes` 段独立弧长之和，相对标准差收敛到约 $`1/\sqrt{\text{num\_vnodes}}`$——取 `num_vnodes = 150` 时理论约 8%，在同样 20 个分片上的实测值为 11%。

```python
import bisect
import hashlib


def ring_hash(text: str) -> int:
    return int(hashlib.md5(text.encode()).hexdigest(), 16)  # warning: not hash(), PYTHONHASHSEED changes it


class ShardRouter:
    def __init__(self, num_vnodes: int = 150):
        self.num_vnodes = num_vnodes
        self.ring_hashes = []  # sorted
        self.ring_owners = []  # ring_owners[i] owns ring_hashes[i]
        self.shards = set()

    def add_shard(self, shard_id: str) -> None:
        if shard_id in self.shards:
            raise ValueError(f"shard already present: {shard_id}")
        self.shards.add(shard_id)
        for v in range(self.num_vnodes):
            h = ring_hash(f"{shard_id}#{v}")
            i = bisect.bisect_left(self.ring_hashes, h)
            self.ring_hashes.insert(i, h)  # warning: O(T) per insertion, a plain sorted list
            self.ring_owners.insert(i, shard_id)

    def remove_shard(self, shard_id: str) -> None:
        if shard_id not in self.shards:
            raise ValueError(f"no such shard: {shard_id}")
        self.shards.discard(shard_id)
        # we rebuild both lists in one linear pass
        kept_vnodes = [(h, owner) for h, owner in zip(self.ring_hashes, self.ring_owners) if owner != shard_id]
        self.ring_hashes = [h for h, _ in kept_vnodes]
        self.ring_owners = [owner for _, owner in kept_vnodes]

    def locate(self, key: int) -> str:
        if not self.ring_hashes:
            raise LookupError("locate() called with no shards")
        # the owner is the first vnode at or after the key's hash, clockwise
        i = bisect.bisect_left(self.ring_hashes, ring_hash(str(key)))
        if i == len(self.ring_hashes):
            i = 0  # wrap past the largest hash
        return self.ring_owners[i]
```

复杂度分析：设环上共有 $T$ 个虚拟节点，则 `locate` 为 $O(\log T)$；`add_shard` 会执行 `num_vnodes` 次 `list.insert`，每次移动尾部元素的代价为 $O(T)$，合计 $`O(\text{num\_vnodes} \cdot T)`$；`remove_shard` 通过单次线性扫描重建两个列表，复杂度为 $O(T)$（与 `num_vnodes` 无关）。若将普通列表替换为平衡树或跳表（skip list），`add_shard` 也可降至 $`O(\text{num\_vnodes} \log T)`$。

实测与替代方案：在 12 个分片、每分片 150 个虚拟节点的环上，加入第 13 个分片导致键 `0..19_999` 中 8.1% 发生迁移，接近理想值 $`1/13 \approx 7.7\%`$；删除 13 个分片中的 1 个则迁移了 8.4%。另一种替代方案是*最高随机权重哈希*（rendezvous hashing）：将每个键直接路由给 `(key, shard_id)` 哈希值最大的分片，无需维护哈希环即可满足全部三条要求，代价是单次 `locate` 为 $O(N)$。

<details>
<summary>English Original</summary>

Use *consistent hashing* with *virtual nodes*: hash each shard to `num_vnodes` points (vnodes) on a
ring of hash values, hash each key onto the same ring, and give the key to the nearest vnode
clockwise from it, wrapping past the largest back to the smallest. Hash with `hashlib.md5` -- not
the built-in `hash()`, which `PYTHONHASHSEED` randomizes across processes -- so the vnode positions
depend only on the shard ids, as the first requirement asks. Keep the ring as two parallel lists
sorted by hash; `locate` is a `bisect` lookup for the first vnode at or after the key's own hash,
wrapping to index 0 past the end.

A key's owner is the nearest vnode clockwise from it. Inserting one new vnode $v$ changes
the owner of exactly the keys in the arc between $v$ and the vnode immediately before it -- they
move from whatever shard owned that whole arc before to $v$'s shard; every other arc, and hence
every other key, is untouched. Removing a vnode is the same statement backwards: its arc's keys
move to the vnode now immediately after it, and nothing else changes. Since `add_shard` and
`remove_shard` each touch exactly `num_vnodes` such arcs, only keys in those arcs ever move.

The vnodes are there for the third requirement. With one point per shard, arc lengths vary widely:
among 20 shards, the largest share measured was 3.5 times the fair $1/N$. A shard's share is the
sum of `num_vnodes` independent arcs, so its relative spread shrinks to about
$`1/\sqrt{\text{num\_vnodes}}`$: 8% at 150, and 11% measured over the same 20 shards.

`locate` is $O(\log T)$ for a ring of $T$ vnodes total. `add_shard` does `num_vnodes` separate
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
