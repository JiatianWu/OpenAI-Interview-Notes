# 带重叠上限的分片再平衡

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE | intervals, greedy, heap, consistent-hashing | 2 个部分 |
<!-- meta:end -->

## 题目

每个*分片*（shard）拥有一段整数键的闭区间 `[start, end]`，其中 `start <= end`，两端都包含在内。不同分片的区间可以重叠，键的绝对值最大可达 $10^9$。键 $k$ 的*覆盖数*（coverage）是区间包含 $k$ 的分片个数。

```py
class Shard:
    id: str        # distinct among the shards passed to one call
    start: int
    end: int
```

### Part 1 —— 给覆盖数设上限

实现 `rebalance(limit, shards)`：收窄或丢弃一些分片，使任何键的覆盖数都不超过 `limit`。同时，从最小的原始起点到最大的原始终点，每个键仍然至少被一个分片覆盖。

`limit` 至少为 1。函数返回保留下来的分片。这些分片的起点和终点都只会往后移，不会往前移：起点不小于原来的起点，终点不小于原来的终点。

```py
def rebalance(limit: int, shards: list[Shard]) -> list[Shard]:
    """limit >= 1. Returns the surviving shards. A surviving shard's start is >= its original
    start and its end is >= its original end -- never the other way around."""
```

按下面的规则依次执行：

1. 把输入按 `start` 升序排序，`start` 相同时按 `end` 升序，再相同时按 `id` 升序。id 是互不相同的字符串，所以这是一个全序。然后按这个顺序逐个处理分片。
2. 处理分片 $s$ 时，把按这个顺序排在它前面、已经决定保留的分片称为*已保留*（kept）分片。每个已保留分片的区间，都取它被处理时按这条规则得到的区间，这时还没有经过步骤 5 的延长。只按已保留分片计算覆盖数，在 $[s.start, s.end]$ 里找覆盖数严格小于 `limit` 的最小键，把 $s$ 的起点后移到这个键；如果 $s.start$ 本身就满足条件，起点不动。
3. 如果 $[s.start, s.end]$ 里没有满足条件的键，就丢弃 $s$，它不会出现在输出里。
4. 否则保留 $s$，它的区间变为 $[\text{新起点}, s.end]$，并加入已保留分片，供后面处理的分片使用。
5. 所有分片都经过步骤 2–4 之后，令 $E = [\min(start), \max(end)]$ 为*全部*输入分片的包络，保留的和丢弃的都算在内。*空洞*（hole）是 $E$ 里一段没有任何已保留分片覆盖的极大连续键，这里按步骤 4 得到的区间判断覆盖。对每个空洞，找到终点正好是空洞前一个键的已保留分片，把它的终点延长到空洞的最后一个键；如果有多个已保留分片的终点都在这个键上，选起点最小的，起点也相同时选 id 最小的。（$`E`$ 的最小键总是被覆盖的，所以这样的分片一定存在。）

最后返回保留下来的分片，按它们最终的 `(start, end, id)` 排序。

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
east:  [41, 44]     # 起点后移：north 和 south 已经让 [5, 40] 的覆盖数达到 2
west:  [43, 129]    # 起点后移：[5, 42] 上的覆盖数已经全是 2；终点再延长，补上空洞 [121, 129]
coast: [130, 150]
                    # inland 被丢弃：[6, 42] 里每个键的覆盖数都已经是 2
```

另外，自己为这条规则写测试用例，至少包括这几种情形：两个分片之间有空洞、一个分片的区间包含在另一个分片的区间里、几个分片的区间完全相同、`limit = 1`。

### Part 2 —— 增量分片与键路由

像 Part 1 那样对一批固定的分片做再平衡，不适合分片逐个加入或删除的场景：在键空间中间收窄一个区间，可能牵动好几个相邻分片的边界。这一部分不在 Part 1 的基础上继续，而是从头开始：分片不再拥有一段键区间，键到分片的映射由你自己设计。实现 `ShardRouter`，它把每个整数键分配给分片集合里的一个分片；这个集合每次只加入或删除一个分片。

- `add_shard(shard_id)` 加入 id 为 `shard_id` 的分片；这个分片已经存在时抛出 `ValueError`。
- `remove_shard(shard_id)` 删除 id 为 `shard_id` 的分片；这个分片不存在时抛出 `ValueError`。
- `locate(key)` 返回 `key` 所属分片的 id；当前没有任何分片时抛出 `LookupError`。

```py
class ShardRouter:
    def __init__(self): ...
    def add_shard(self, shard_id: str) -> None: ...     # ValueError if already present
    def remove_shard(self, shard_id: str) -> None: ...  # ValueError if absent
    def locate(self, key: int) -> str: ...              # owner's id; LookupError if there are no shards
```

要求：

- `locate` 的结果只取决于键和当前的分片 id 集合，与分片加入的先后顺序无关，也与进程无关。所以重启之后，同一个键仍然映射到同一个分片。
- 只有必须迁移的键才迁移：`add_shard(x)` 之后，所属分片发生变化的键现在都归 `x`；`remove_shard(x)` 之后，所属分片发生变化的键原来都归 `x`。
- 键大致均匀分布：有 $N$ 个分片时，每个分片大约拥有 $1/N$ 的键。

例如，在键 `0..29_999` 上：

```text
r = ShardRouter()
r.add_shard("amber"); r.add_shard("cobalt"); r.add_shard("jade")
    # 三个分片各拥有大约三分之一的键
r.add_shard("slate")
    # 大约四分之一的键改变了所属分片，而且它们现在全都归 "slate"
r.remove_shard("cobalt")
    # 改变所属分片的正好是原来归 "cobalt" 的那些键（同样大约四分之一）
```

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事：多个分片的 `start` 和 `end` 都相同时按什么顺序处理（这里按 id 排序）；`rebalance` 能不能修改传入的 `Shard` 对象（这里的实现不修改）。

### Part 1

这条后移规则正是一个经典贪心：有 `limit` 台相同的机器，每个作业交给其中最早空闲的那台（区间划分 / 房间数固定的“会议室”问题）。为每台机器记下它的空闲键，也就是它从哪个键开始空闲；一开始每台机器都是空闲的。把分片 $s$ 交给空闲键最小的那台机器，记这个空闲键为 $t$。如果 $t \le s.start$，$`s`$ 保留自己的起点；否则起点变成 $t$。如果这个起点超过了 $s.end$，就把这台机器原样放回、丢弃 $s$；否则这台机器的空闲键变成 $s.end + 1$。

这个起点 $\max(s.start, t)$ 正是规则要找的键。每台机器从 $s.start$ 到它的空闲键减一，每个键上都是忙的。理由是，这台机器最近分到的区间只有两种情况：要么保留了自己的起点，而分片按起点顺序到达，所以这个起点不超过 $s.start$；要么起点被后移，紧接着这台机器上一个区间的结束处开始，而对上一个区间可以同样论证。所以 $[s.start, t - 1]$ 里的每个键都被全部 `limit` 台机器覆盖，而被选中的那台机器在 $\max(s.start, t)$ 处是空闲的。这个键超过 $s.end$ 时，规则丢弃 $s$，这正是步骤 3 的要求。

一个分片只有在某台机器的上一个区间完全结束之后才会交给这台机器，所以每台机器自己分到的区间两两不相交，任何一个键最多被其中一个区间覆盖。一共 `limit` 台机器，覆盖数就不可能超过 `limit`。后移一次就够了，不需要在 $[\text{新起点}, s.end]$ 里继续检查后面有没有覆盖数又回到 `limit` 的键。原因是：被选中的机器在全部 `limit` 台里空闲键*最小*，所以它一旦空闲，之后的每个键上也都空闲，从此一直贡献 $0$；其余 `limit - 1` 台机器每台最多贡献 $1$，所以在新起点及之后的任何键上，它们合起来的覆盖数最多是 `limit - 1`，加上 $s$ 之后最多是 `limit`。

起点后移不会产生空洞：后移跳过的每个键，以及被丢弃分片的每个键，在已保留分片中的覆盖数都已经是 `limit` $\ge 1$，而已保留分片之后不会再缩短。所以步骤 5 的空洞正好就是输入里原本就有的空洞。每个空洞只用一个分片来补，覆盖数从 $0$ 变成 $1$。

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

排序是 $O(n \log n)$。堆里最多同时有 `limit` 个空闲键，所以 $n$ 个分片每个只做一次出堆和一次入堆，代价是 $O(\log(\min(n, limit)))$。补洞阶段的两次排序又是 $O(n \log n)$。总共是 $O(n \log n)$，而且没有任何一步需要逐个检查单个键。

### Part 2

用*一致性哈希*（consistent hashing）加*虚拟节点*（virtual node）。哈希值构成一个环：把每个分片哈希到环上的 `num_vnodes` 个点，这些点就是虚拟节点；把每个键也哈希到同一个环上，键归沿顺时针方向离它最近的虚拟节点，越过最大的虚拟节点就绕回最小的那个。哈希函数用 `hashlib.md5`，不用内置的 `hash()`，因为 `PYTHONHASHSEED` 会让 `hash()` 的结果在不同进程间随机变化。这样虚拟节点的位置只取决于分片 id，满足第一条要求。环用两个按哈希值排好序的平行列表保存。`locate` 先算出键的哈希值，再用 `bisect` 找到第一个哈希值不小于它的虚拟节点，越过末尾就绕回下标 0。

键归属于沿顺时针方向离它最近的虚拟节点。插入一个新的虚拟节点 $v$，归属发生变化的正好是 $v$ 和它前一个虚拟节点之间那段弧上的键：这些键原来属于拥有整段弧的那个分片，现在改归 $v$ 所在的分片。其余每段弧都不受影响，所以其余每个键也不受影响。删除一个虚拟节点正好反过来：它那段弧上的键改归现在紧跟在它后面的虚拟节点，其他都不变。`add_shard` 和 `remove_shard` 各自正好涉及 `num_vnodes` 段这样的弧，所以只有这些弧里的键会迁移。

虚拟节点是为了满足第三条要求。如果每个分片只有一个点，各段弧的长度差别很大：20 个分片的实测中，最大的份额是公平份额 $1/N$ 的 3.5 倍。一个分片的份额是 `num_vnodes` 段相互独立的弧长之和，所以它的相对离散程度会缩小到大约 $`1/\sqrt{\text{num\_vnodes}}`$：`num_vnodes` 取 150 时是 8%，在同样 20 个分片上的实测值是 11%。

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

环上共有 $`T`$ 个虚拟节点时，`locate` 是 $O(\log T)$。`add_shard` 要做 `num_vnodes` 次单独的 `list.insert`，每次都要花 $O(T)$ 移动插入位置之后的元素，所以每次调用是 $`O(\text{num\_vnodes} \cdot T)`$。`remove_shard` 则用一次线性扫描重建两个列表，代价是 $O(T)$，与 `num_vnodes` 无关。把普通列表换成平衡树或跳表，也能把 `add_shard` 降到 $`O(\text{num\_vnodes} \log T)`$。在 12 个分片、每个分片 150 个虚拟节点的环上，加入第 13 个分片使键 `0..19_999` 中 8.1% 的键迁移，接近均匀划分的环应迁移的 $`1/13 \approx 7.7\%`$；删除这 13 个分片中的 1 个，迁移了 8.4% 的键。*最高随机权重哈希*（rendezvous hashing）把每个键交给 `(key, shard_id)` 这对值哈希最大的分片，不需要环也能满足同样的三条要求，代价是每次 `locate` 为 $O(N)$。

### 追问

- Part 1 的规则并没有显式地让数据迁移量最小，它只会把起点或终点往后移。这样做的代价取决于迁移量按键数算还是按字节数算；如果各分片之间单个键的 payload 大小差别很大，这两种算法的结果就会不一致。
- 处理顺序决定谁让步：起点相同的分片里，较短的先处理，起点后移的是较长的分片。如果改成先处理较大或存活时间长的分片，只后移起点的做法就行不通了，因为对后处理的分片来说，覆盖数已经达到 `limit` 的键可能位于它区间的中间。
- Part 2 的哈希环平衡的是每个分片的键*个数*，而不是查询量。如果某个分片因为少数几个非常热门的键而成为热点，就需要单独处理，比如给这些键单独配一张路由表，或者把它们复制到多个分片上。
- 在已经再平衡过的 Part 1 输出里加入一个新的区间分片，不需要整体重跑：可能变化的只有区间与新分片相交的已保留分片；另外，如果新分片的起点在包络终点之后，并且中间隔着空洞，那么被延长去接上它的那个已保留分片也可能变化。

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
