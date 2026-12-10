# 数据标注任务调度

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE · RE · MLE | scheduling, greedy, fairness | 3 个部分 |
<!-- meta:end -->

## 题目

共有 $t$ 个任务，编号 $0, 1, \dots, t-1$；$`m`$ 个模型，编号 $0, \dots, m-1$；$`h`$ 个人类标注员，编号 $0, \dots, h-1$。给任务打标签，就是把某个模型在这个任务上的输出展示给一位标注员，请他打分。一个*分配*（assignment）是一个三元组 $(\mathrm{task}, \mathrm{model}, \mathrm{human})$，记录一次这样的评审。*调度*（schedule）是由分配组成的有序列表 $S = (a_0, a_1, \dots, a_{L-1})$，其中 $`a_j = (\mathrm{task}_j, \mathrm{model}_j, \mathrm{human}_j)`$，列表顺序就是平台派发这些分配的顺序。顺序很重要：Part 2 和 Part 3 的均衡条件都是针对 $S$ 的每个*前缀*（prefix）来表述的。对 $0 \le p \le L$，长度为 $p$ 的前缀是 $S[:p] = (a_0, \dots, a_{p-1})$。

另外给定一个整数 $k \ge 0$。下面所有 Part 都遵守两条基本规则：

- **覆盖（coverage）。** 对每个标注员 $u$，$`S`$ 中满足 $`\mathrm{human}_j = u`$ 的分配至少有 $k$ 个。
- **唯一（uniqueness）。** 不能有两个分配的任务和标注员都相同：对 $i \ne j$，$`(\mathrm{task}_i, \mathrm{human}_i) \ne (\mathrm{task}_j, \mathrm{human}_j)`$。

每个 Part 还都要求调度里的分配数尽可能少。

### Part 1 —— 覆盖与唯一

实现 `build_basic_schedule`。这一问不限制模型怎么选。返回值按下面的顺序确定：

- 如果 $t \le 0$、$`m \le 0`$ 或 $h \le 0$（维度不合法），不论 $k$ 是多少，都返回 `None`。
- 否则，如果 $k = 0$，返回 `[]`；如果 $k > t$（不可行），返回 `None`。
- 其余情况返回恰好 $h \cdot k$ 个分配组成的调度，满足覆盖和唯一。

```py
from typing import List, Optional, Tuple
Assignment = Tuple[int, int, int]  # (task, model, human)

def build_basic_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Returns None if t <= 0, m <= 0, or h <= 0 (invalid dimensions, regardless of k). Otherwise
    returns [] if k == 0, or None if k > t (infeasible). Otherwise
    returns a schedule of exactly h * k assignments satisfying coverage and uniqueness."""
```

例如，取 $t = 2$、$`m = 2`$、$`h = 3`$、$`k = 2`$，一个合法的调度是：

```text
(0, 0, 0), (1, 0, 1), (0, 0, 2), (1, 0, 0), (0, 0, 1), (1, 0, 2)
```

每个标注员恰好出现两次，两个任务各一次；模型一直是 0，这一问允许这样做。

### Part 2 —— 按任务均衡

对前缀 $S[:p]$、任务 $x$ 和模型 $i$，记

```math
c_p(x, i) = \sum_{j=0}^{p-1} [\mathrm{task}_j = x \text{ 且 } \mathrm{model}_j = i]
```

为这个前缀里模型 $i$ 在任务 $x$ 上用过的次数。如果一个调度对每个前缀 $p$ 和每个任务 $x$ 都满足

```math
\max_i c_p(x, i) - \min_i c_p(x, i) \le 1 ,
```

（最大值和最小值取遍全部 $m$ 个模型），就称它*按任务均衡*（balanced by task）。实现 `build_balanced_schedule`：返回 `None` 或 `[]` 的条件与 `build_basic_schedule` 相同；其余情况返回恰好 $h \cdot k$ 个分配组成的调度，它满足覆盖和唯一，并且在每个前缀都按任务均衡。

```py
def build_balanced_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Same feasibility contract as build_basic_schedule. The returned schedule is also balanced
    by task at every prefix, with exactly h * k assignments."""
```

例如，$`t, m, h, k`$ 与 Part 1 相同时，一个最短的均衡调度是：

```text
(0, 0, 0), (1, 0, 1), (0, 1, 2), (1, 1, 0), (0, 0, 1), (1, 0, 2)
```

任务 0 出现在位置 0、2、4，它在各模型上的计数依次是 $(1, 0) \to (1, 1) \to (2, 1)$，所以差值从不超过 1。任务 1 的情况完全一样。

### Part 3 —— 在标注员维度上也均衡

对标注员 $u$，用和上面 $c_p(x, i)$ 相同的方式定义 $c_p(u, i)$，只是改为统计满足 $`\mathrm{human}_j = u`$ 且 $`\mathrm{model}_j = i`$ 的分配。如果对每个前缀 $p$ 和每个标注员 $u$ 都有 $\max_i c_p(u, i) - \min_i c_p(u, i) \le 1$，就称这个调度*按标注员均衡*（balanced by human）。

实现 `build_doubly_balanced_schedule`。它必须和 Part 2 一样满足覆盖、唯一和按任务均衡，返回 `None` 或 `[]` 的条件和最短长度 $h \cdot k$ 也都与 `build_balanced_schedule` 相同。此外，它还要尝试用一条自选的贪心规则同时做到按标注员均衡：每一步都根据当前的累计计数，为下一个分配选模型。然后判断：对任意合法的 $t, m, h, k$，你的规则是否真能保证每个前缀都按标注员均衡。如果能，给出证明；如果不能，找出你能找到的最小反例，包括参数和失败的那个前缀。

```py
def build_doubly_balanced_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Same feasibility contract and minimal length h * k as build_balanced_schedule, and always
    balanced by task. Attempts, via a greedy rule, to also be balanced by human."""
```

例如，取 $t = 2$、$`m = 3`$、$`h = 4`$、$`k = 2`$，下面这个调度既按任务均衡，也按标注员均衡：

```text
(0, 0, 0), (1, 0, 1), (0, 1, 2), (1, 1, 3), (1, 2, 0), (0, 2, 1), (1, 0, 2), (0, 0, 3)
```

任务 0 一共出现四次，位置是 0、2、5、7，依次用模型 0、1、2、0；每个标注员的两个分配用的模型都不相同。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点。第一，均衡条件是要在每个前缀都成立，还是只要在调度结束时成立。下面采用更强的按前缀版本：正是它让 Part 2 不再平凡，这里的每个构造也都以它为目标。第二，禁止重复标注是针对 (task, human) 这一对（下面这样假设），还是针对完整的 (task, model, human) 三元组。如果是后者，同一个标注员就可以在不同模型下再看一次同一个任务。

### Part 1

唯一性禁止两个分配有相同的 (task, human) 对，所以一个标注员最多出现在 $t$ 个分配里，每个任务最多一次。因此覆盖要求 $k \le t$，而这个条件也是充分的。维度合法（$`t, m, h > 0`$）时，`build_basic_schedule` 在 $k = 0$ 时返回 `[]`，在 $k > t$ 时返回 `None`；只要有一个维度不合法（$`t \le 0`$、$`m \le 0`$ 或 $h \le 0$），不论 $k$ 是多少都返回 `None`。

每个分配都恰好让一个标注员的计数加 1，所以要让全部 $h$ 个标注员都满足覆盖，至少需要 $h \cdot k$ 个分配。因此，只要每个标注员恰好拿到 $k$ 个分配、一个也不多，调度就是最短的。第 $r = 0, \dots, k-1$ 轮给标注员 $u$ 分配任务 $(u + r) \bmod t$。因为 $r$ 取遍 $k \le t$ 个连续的剩余类，同一个标注员拿到的 $k$ 个任务两两不同，所以唯一性成立；经过这 $k$ 轮，每个标注员也恰好拿到 $k$ 个任务。

```python
from typing import Callable, List, Optional, Tuple

Assignment = Tuple[int, int, int]  # (task, model, human)


def build_schedule(t: int, m: int, h: int, k: int,
                   pick_model: Callable[[int, int], int]) -> Optional[List[Assignment]]:
    """The engine of all three parts: pick_model(task, human) chooses the model of each assignment."""
    # we need k <= t, since uniqueness allows a human at most one assignment per task
    if t <= 0 or m <= 0 or h <= 0:
        return None
    if k == 0:
        return []
    if k > t:
        return None
    # round r gives human u the task (u + r) % t: k <= t consecutive residues, so the k tasks of a human differ
    # every human gets exactly k assignments, h * k in total, which is minimal
    schedule = []
    for r in range(k):
        for u in range(h):
            task = (u + r) % t
            schedule.append((task, pick_model(task, u), u))
    return schedule


def build_basic_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Returns None if t <= 0, m <= 0, or h <= 0 (invalid dimensions, regardless of k). Otherwise
    returns [] if k == 0, or None if k > t (infeasible). Otherwise
    returns a schedule of exactly h * k assignments satisfying coverage and uniqueness."""
    return build_schedule(t, m, h, k, lambda task, u: 0)  # warning: model is unconstrained in Part 1; 0 is simplest
```

### Part 2

固定一个任务 $x$，按调度顺序只看它自己的各次出现，下面代码里的 `task_seen[x]` 计数器记的就是这个。给它的第 $c$ 次出现（$`c = 0, 1, 2, \dots`$）分配模型 $c \bmod m$，这就是轮转：把 $c$ 写成 $c = qm + s$，其中 $0 \le s < m$，那么模型 $0, \dots, s-1$ 各用过 $q + 1$ 次，模型 $s, \dots, m-1$ 各用过 $q$ 次，所以计数之差不超过 1。这对每一个 $c$ 都成立，也就是在每个前缀都成立，而不只是在 $c$ 为 $m$ 的倍数时成立。

```python
def build_balanced_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Same feasibility contract as build_basic_schedule. The returned schedule is also balanced
    by task at every prefix, with exactly h * k assignments."""
    # we give the c-th occurrence of a task the model c % m (round-robin)
    # with c = q*m + s, models 0..s-1 were used q + 1 times and models s..m-1 q times, at every prefix
    task_seen = [0] * t

    def pick_model(task: int, u: int) -> int:
        model = task_seen[task] % m  # warning: task_seen[task] is the task's occurrence count so far
        task_seen[task] += 1
        return model

    return build_schedule(t, m, h, k, pick_model)
```

### Part 3

**引理。** 有 $m$ 个计数器，初始值都是 0。如果每次都给当前值最小的那个计数器加 1（有并列时选哪个都可以），那么在这串加 1 操作的任意前缀之后，计数器之间的差都不超过 1。

*证明。* 对加 1 的次数做归纳。一开始所有计数器都是 0。假设在某次加 1 之前，每个计数器的值都是 $L$ 或 $L + 1$，其中 $L$ 是当前的最小值（初始情形 $L = 0$）。被选中的计数器是一个最小值，所以它的值是 $L$，加 1 之后变成 $L + 1$；其余计数器都不变，值仍然是 $L$ 或 $L + 1$。所以加 1 之后，每个计数器的值仍然是 $L$ 或 $L + 1$，差不超过 1。

沿用 Part 2 的轮次顺序（第 $r$ 轮给标注员 $u$ 分配任务 $(u + r) \bmod t$），但用引理来选模型：标注员 $u$ 在任务 $x$ 上的这次分配，选 $x$ 自己当前计数最小的模型；如果并列，先比较 $u$ 自己当前的计数，再比较模型下标。每个任务的计数器只在这个任务被调度时变化，而且每次都是把它们当中的某个最小值加 1。把引理分别用在每个任务的计数器上，就得到按任务均衡在每个前缀都成立。而且不论并列时怎么选，这个结论都成立，不像 Part 2 那样只适用于一种特定的轮转顺序。

```python
def build_doubly_balanced_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Same feasibility contract and minimal length h * k as build_balanced_schedule, and always
    balanced by task. Attempts, via a greedy rule, to also be balanced by human."""
    # we always increment one of the task's minimum counters, so by the lemma the task axis stays balanced
    task_count = [[0] * m for _ in range(t)]
    human_count = [[0] * m for _ in range(h)]

    def pick_model(task: int, u: int) -> int:
        # warning: argmin over the task's own counts first; the human's counts only break ties,
        # so they can lose every tie and the human axis stays unprotected (see the text above)
        model = min(range(m), key=lambda i: (task_count[task][i], human_count[u][i], i))
        task_count[task][model] += 1
        human_count[u][model] += 1
        return model

    return build_schedule(t, m, h, k, pick_model)
```

这条规则不能保证按标注员均衡，而且原因不只是并列时选得不好。取 $t = 2$、$`m = 3`$、$`h = 6`$、$`k = 2`$，标注员 4 的两次分配都落在模型 2 上。第一次在任务 0 上，此时任务 0 的计数是 $(1, 1, 0)$，所以最小值只在模型 2 取到；第二次在一轮之后，在任务 1 上，此时任务 1 的计数是 $(2, 2, 1)$，最小值同样只在模型 2 取到。这两步都没有并列，所以不论并列时按什么规则选，都不可能让标注员 4 在其中任何一次换到别的模型。标注员 4 最终的计数是 $(0, 0, 2)$，差为 2。失败的是这条贪心规则，而不是题目本身：对同一组参数，既按任务均衡、又按标注员均衡的调度是存在的（下面的验证代码检查了一个）。

### 追问

- 把优先级反过来（先看标注员自己的计数，再看任务的计数），情况是对称的：这样能保证按标注员均衡，代价是任务这一维可能出现同样的失败。
- 如果任务按天陆续到来，而不是一次全部给出，就把 `task_count`、`human_count` 和每个标注员的累计次数跨天保留，不要每天重建；再在同样的均衡要求之上加一条规则：每个标注员每天最多一个分配。
- Part 1 和 Part 2 的时间是 $O(hk)$；Part 3 每一步要在 $m$ 个模型里取最小值，时间变成 $O(hkm)$。如果为每个任务、每个标注员各维护一个最小堆，可以降到 $O(hk \log m)$。

<details>
<summary>验证代码（可运行）</summary>

```python
from collections import Counter
from itertools import product


def verify_schedule(schedule, t, m, h, k, task_balance=False, human_balance=False):
    """Checks every prefix of `schedule`, not only the final counts."""
    seen_pairs = set()
    task_model = [Counter() for _ in range(t)]
    human_model = [Counter() for _ in range(h)]
    human_total = Counter()
    for step, (task, model, human) in enumerate(schedule):
        assert 0 <= task < t and 0 <= model < m and 0 <= human < h
        pair = (task, human)
        assert pair not in seen_pairs, f"duplicate {pair} at step {step}"
        seen_pairs.add(pair)
        task_model[task][model] += 1
        human_model[human][model] += 1
        human_total[human] += 1
        if task_balance:
            counts = [task_model[task][i] for i in range(m)]
            assert max(counts) - min(counts) <= 1, (task, counts, step)
        if human_balance:
            counts = [human_model[human][i] for i in range(m)]
            assert max(counts) - min(counts) <= 1, (human, counts, step)
    assert all(human_total[u] >= k for u in range(h))
    return True


# Exhaustive sweep over small (t, m, h, k): the None / [] / list contract, the minimal length h * k,
# and every prefix of the schedule returned by each of the three builders.
for t, m, h, k in product(range(0, 5), range(0, 4), range(0, 4), range(0, 6)):
    infeasible = t <= 0 or m <= 0 or h <= 0 or (k > 0 and k > t)
    for build, kwargs in (
        (build_basic_schedule, {}),
        (build_balanced_schedule, {"task_balance": True}),
        (build_doubly_balanced_schedule, {"task_balance": True}),   # human_balance not claimed here
    ):
        result = build(t, m, h, k)
        if infeasible:
            assert result is None
            continue
        if k == 0:
            assert result == []
            continue
        assert len(result) == h * k
        verify_schedule(result, t, m, h, k, **kwargs)


def brute_force_feasible(t, h, k):
    """Ignores models (Part 1 never constrains them) and searches every subset of the (task, human)
    grid for one where each human's subset-degree is >= k, independently of the round construction."""
    cells = [(x, u) for x in range(t) for u in range(h)]
    for mask in range(1 << len(cells)):
        counts = Counter(u for i, (_, u) in enumerate(cells) if mask & (1 << i))
        if all(counts[u] >= k for u in range(h)):
            return True
    return False


for t, h, k in product(range(1, 5), range(1, 4), range(0, 6)):
    assert brute_force_feasible(t, h, k) == (k <= t)

# Part 3's greedy is certified balanced by task (the lemma) but not by human: a concrete counterexample.
bad = build_doubly_balanced_schedule(2, 3, 6, 2)
failed = False
try:
    verify_schedule(bad, 2, 3, 6, 2, task_balance=True, human_balance=True)
except AssertionError:
    failed = True
assert failed
verify_schedule(bad, 2, 3, 6, 2, task_balance=True)  # task balance alone still holds throughout

human4_steps = [(i, a) for i, a in enumerate(bad) if a[2] == 4]
assert human4_steps == [(4, (0, 2, 4)), (10, (1, 2, 4))]
assert [mm for _, (_, mm, _) in human4_steps] == [2, 2]

# Replay the same computation to confirm neither of human 4's two steps had a tie to break.
task_count = [[0, 0, 0] for _ in range(2)]
for step, (task, model, human) in enumerate(bad):
    counts = task_count[task]
    if step in (4, 10):
        best = min(counts)
        assert counts.count(best) == 1 and counts.index(best) == model
    task_count[task][model] += 1

# For the same parameters a schedule balanced by task AND by human exists: shift each task's models by one per round.
both = [((u + r) % 2, (u // 2 + r) % 3, u) for r in range(2) for u in range(6)]
verify_schedule(both, 2, 3, 6, 2, task_balance=True, human_balance=True)
```

</details>

</details>
