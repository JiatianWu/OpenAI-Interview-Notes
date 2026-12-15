# 数据标注任务调度

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE · RE · MLE | scheduling, greedy, fairness | 3 个部分 |
<!-- meta:end -->

## 题目

平台需要把模型的任务输出派发给人类标注者（human labeler）进行打分，相关定义如下：

- **规模与编号**：共有 $t$ 个任务（编号 $0, 1, \dots, t-1$）、$`m`$ 个模型（编号 $0, \dots, m-1$）和 $h$ 位标注者（编号 $0, \dots, h-1$）。
- **分配（assignment）**：一条分配记录是一个三元组 $(\mathrm{task}, \mathrm{model}, \mathrm{human})$，表示把模型 $\mathrm{model}$ 在任务 $\mathrm{task}$ 上的输出交给标注者 $\mathrm{human}$ 评审打分。
- **调度（schedule）**：由若干分配记录组成的有序列表 $S = (a_0, a_1, \dots, a_{L-1})$，其中 $`a_j = (\mathrm{task}_j, \mathrm{model}_j, \mathrm{human}_j)`$，列表顺序即平台派发这些分配的顺序。
- **前缀（prefix）**：派发顺序至关重要——Part 2 和 Part 3 的均衡条件均要求对 $S$ 的每一个前缀都成立。对 $0 \le p \le L$，长度为 $p$ 的前缀定义为 $S[:p] = (a_0, \dots, a_{p-1})$。

另外给定一个整数 $k \ge 0$。下面所有 Part 都遵守两条基本规则：

- **覆盖（coverage）。** 对每位标注者 $u$，$`S`$ 中满足 $`\mathrm{human}_j = u`$ 的分配记录至少有 $k$ 条。
- **唯一（uniqueness）。** 不能有两条分配记录的任务和标注者都相同：对 $i \ne j$，$`(\mathrm{task}_i, \mathrm{human}_i) \ne (\mathrm{task}_j, \mathrm{human}_j)`$。

每个 Part 还都要求调度中的分配记录条数尽可能少。

<details>
<summary>English Original</summary>

There are $t$ tasks, indexed $0, 1, \dots, t-1$; $m$ models, indexed $0, \dots, m-1$; and $h$ human
labelers, indexed $0, \dots, h-1$. Labeling a task means showing a human labeler one model's output on
that task and asking for a rating. An *assignment* is a triple $(\mathrm{task}, \mathrm{model},
\mathrm{human})$ recording one such review. A *schedule* is an ordered list $S = (a_0, a_1, \dots,
a_{L-1})$ of assignments, $`a_j = (\mathrm{task}_j, \mathrm{model}_j, \mathrm{human}_j)`$, in the order the
platform hands them out. The order matters: the balance conditions in Parts 2 and 3 are stated for
each *prefix* of $S$ — for $0 \le p \le L$, the prefix of length $p$ is $S[:p] = (a_0, \dots, a_{p-1})$.

An integer $k \ge 0$ is also given. Every part below shares two base rules:

- **Coverage.** For every human $u$, at least $k$ assignments of $S$ have $`\mathrm{human}_j = u`$.
- **Uniqueness.** No two assignments share both the same task and the same human: for $i \ne j$,
  $`(\mathrm{task}_i, \mathrm{human}_i) \ne (\mathrm{task}_j, \mathrm{human}_j)`$.

Every part also asks for a schedule with the fewest possible assignments.

</details>

### Part 1 —— 覆盖与唯一

实现 `build_basic_schedule`。这一问不限制模型怎么选。返回值按下面的顺序确定：

- 如果 $t \le 0$、$`m \le 0`$ 或 $h \le 0$，即规模参数不合法（invalid dimensions），不论 $k$ 是多少，都返回 `None`。
- 否则，如果 $k = 0$，返回 `[]`；如果 $k > t$（不可行），返回 `None`。
- 其余情况返回恰好包含 $h \cdot k$ 条分配记录的调度，满足覆盖和唯一。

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

每位标注者恰好出现两次，两个任务各一次；模型一直是 0，这一问允许这样做。

<details>
<summary>English Original</summary>

Implement `build_basic_schedule`. Model choice is unconstrained in this part.

Example, with $t = 2$, $m = 2$, $h = 3$, $k = 2$: one valid schedule is

```text
(0, 0, 0), (1, 0, 1), (0, 0, 2), (1, 0, 0), (0, 0, 1), (1, 0, 2)
```

Each human appears exactly twice, once on each task; the model is always 0, which this part allows.

</details>

### Part 2 —— 按任务均衡

对前缀 $S[:p]$、任务 $x$ 和模型 $i$，记

```math
c_p(x, i) = \sum_{j=0}^{p-1} [\mathrm{task}_j = x \text{ 且 } \mathrm{model}_j = i]
```

为这个前缀里模型 $i$ 在任务 $x$ 上用过的次数。如果一个调度对每个前缀 $p$ 和每个任务 $x$ 都满足

```math
\max_i c_p(x, i) - \min_i c_p(x, i) \le 1 ,
```

（最大值和最小值取遍全部 $m$ 个模型），就称它*按任务均衡*（balanced by task）。实现 `build_balanced_schedule`：返回 `None` 或 `[]` 的条件与 `build_basic_schedule` 相同；其余情况返回恰好包含 $h \cdot k$ 条分配记录的调度，它满足覆盖和唯一，并且在每个前缀都按任务均衡。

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

<details>
<summary>English Original</summary>

For a prefix $S[:p]$, a task $x$, and a model $i$, let

$$c_p(x, i) = \sum\_{j=0}^{p-1} [\mathrm{task}\_j = x \text{ and } \mathrm{model}\_j = i]$$

count how many times model $i$ has been used on task $x$ within that prefix. A schedule is *balanced by
task* if for every prefix $p$ and every task $x$,

$$\max_i c_p(x, i) - \min_i c_p(x, i) \le 1 ,$$

the maximum and minimum ranging over all $m$ models. Implement `build_balanced_schedule`, returning a
schedule with coverage, uniqueness, and balance by task.

Example, same $t, m, h, k$ as Part 1: one minimal balanced schedule is

```text
(0, 0, 0), (1, 0, 1), (0, 1, 2), (1, 1, 0), (0, 0, 1), (1, 0, 2)
```

Task 0 appears at positions 0, 2 and 4; its per-model counts evolve $(1, 0) \to (1, 1) \to (2, 1)$, so
the difference never exceeds 1. Task 1 behaves identically.

</details>

### Part 3 —— 在标注者维度上也均衡

对标注者 $u$，用和上面 $c_p(x, i)$ 相同的方式定义 $c_p(u, i)$，只是改为统计满足 $`\mathrm{human}_j = u`$ 且 $`\mathrm{model}_j = i`$ 的分配记录。如果对每个前缀 $p$ 和每位标注者 $u$ 都有 $\max_i c_p(u, i) - \min_i c_p(u, i) \le 1$，就称这个调度*按标注者均衡*（balanced by human）。

实现 `build_doubly_balanced_schedule`，并完成随后的分析：

- **基本要求**：与 `build_balanced_schedule` 相同，必须严格满足可行性返回约定（返回 `None` 或 `[]` 的条件）、最短长度 $h \cdot k$，以及覆盖、唯一和每个前缀上的按任务均衡。
- **贪心目标**：在此基础上，自选一条贪心规则，每一步根据当前的累计计数为下一次分配选择模型，力求同时满足按标注者均衡。
- **正确性判断**：分析对任意合法参数 $(t, m, h, k)$，你的规则是否真能保证每个前缀都按标注者均衡——如果能，给出证明；如果不能，找出你能找到的最小反例（包括参数以及失败的那个前缀）。

```py
def build_doubly_balanced_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Same feasibility contract and minimal length h * k as build_balanced_schedule, and always
    balanced by task. Attempts, via a greedy rule, to also be balanced by human."""
```

例如，取 $t = 2$、$`m = 3`$、$`h = 4`$、$`k = 2`$，下面这个调度既按任务均衡，也按标注者均衡：

```text
(0, 0, 0), (1, 0, 1), (0, 1, 2), (1, 1, 3), (1, 2, 0), (0, 2, 1), (1, 0, 2), (0, 0, 3)
```

任务 0 一共出现四次，位置是 0、2、5、7，依次用模型 0、1、2、0；每位标注者的两次分配使用的模型都不相同。

<details>
<summary>English Original</summary>

Define $c_p(u, i)$ for a human $u$ the same way as $c_p(x, i)$ above, counting assignments with
$`\mathrm{human}_j = u`$ and $`\mathrm{model}_j = i`$ instead. A schedule is *balanced by human* if
$\max_i c_p(u, i) - \min_i c_p(u, i) \le 1$ for every prefix $p$ and every human $u$.

Implement `build_doubly_balanced_schedule`, which must keep coverage, uniqueness, and balance by task
exactly as in Part 2, and additionally tries to also achieve balance by human, using a greedy rule of
your choice: at each step, pick the model for the next assignment from the running counts. Then decide
whether your rule actually guarantees balance by human at every prefix, for every valid $t, m, h, k$ —
prove it, or find the smallest counterexample you can: parameters, and the prefix at which it fails.

Example, with $t = 2$, $m = 3$, $h = 4$, $k = 2$: one schedule that is balanced both by task and by
human is

```text
(0, 0, 0), (1, 0, 1), (0, 1, 2), (1, 1, 3), (1, 2, 0), (0, 2, 1), (1, 0, 2), (0, 0, 3)
```

Task 0 appears four times, at positions 0, 2, 5 and 7, using models 0, 1, 2, 0 in turn; every human's
two models differ from each other.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点。第一，均衡条件是要在每个前缀都成立，还是只要在调度结束时成立。下面采用更强的按前缀版本：正是它让 Part 2 不再平凡，这里的每个构造也都以它为目标。第二，禁止重复标注是针对 (task, human) 这一对（下面这样假设），还是针对完整的 (task, model, human) 三元组。如果是后者，同一位标注者就可以在不同模型下再看一次同一个任务。

<details>
<summary>English Original</summary>

Two points worth confirming before coding: whether the balance conditions must hold at every prefix or
only at the end (the stronger per-prefix version below is what makes Part 2 non-trivial, and what every
construction here targets), and whether repeated labeling is forbidden per (task, human) pair, as assumed
below, or per full (task, model, human) triple, which would let a human see the same task again under a
different model.

</details>

### Part 1

**可行性。** 唯一性禁止两条分配记录有相同的 (task, human) 对，所以一位标注者最多出现在 $t$ 条分配记录里，每个任务最多一次。因此覆盖要求 $k \le t$，而下面的构造说明这个条件也是充分的。规模参数合法（$`t, m, h > 0`$）时，`build_basic_schedule` 在 $k = 0$ 时返回 `[]`，在 $k > t$ 时返回 `None`；只要有一个规模参数不合法（$`t \le 0`$、$`m \le 0`$ 或 $h \le 0$），不论 $k$ 是多少都返回 `None`。

**下界。** 每条分配记录都恰好让一位标注者的计数加 1，所以要让全部 $h$ 位标注者都满足覆盖，至少需要 $h \cdot k$ 条分配记录。因此，只要每位标注者恰好分到 $k$ 次分配、一次也不多，调度就是最短的。

**构造。** 第 $r = 0, \dots, k-1$ 轮给标注者 $u$ 分配任务 $(u + r) \bmod t$。因为 $r$ 取遍 $k \le t$ 个连续的剩余类，同一位标注者拿到的 $k$ 个任务两两不同，所以唯一性成立；经过这 $k$ 轮，每位标注者也恰好拿到 $k$ 个任务。模型总是 0，这一部分允许这样做。在示例（$`t = 2`$、$`h = 3`$、$`k = 2`$）上，它逐轮给出的正是题目中的调度：

```text
第 0 轮：标注者 0 → 任务 0，标注者 1 → 任务 1，标注者 2 → 任务 0
第 1 轮：标注者 0 → 任务 1，标注者 1 → 任务 0，标注者 2 → 任务 1
```

```python
from typing import List, Optional, Tuple

Assignment = Tuple[int, int, int]  # (task, model, human)


def _is_valid(t: int, m: int, h: int, k: int) -> bool:
    """Whether dimensions t, m, h are positive and target coverage k is feasible (0 <= k <= t)."""
    return t > 0 and m > 0 and h > 0 and 0 <= k <= t


def build_basic_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Returns None if t <= 0, m <= 0, or h <= 0 (invalid dimensions, regardless of k). Otherwise
    returns [] if k == 0, or None if k > t (infeasible). Otherwise
    returns a schedule of exactly h * k assignments satisfying coverage and uniqueness."""
    # we need 0 <= k <= t, since uniqueness allows a human at most one assignment per task
    if not _is_valid(t, m, h, k):
        return None
    if k == 0:
        return []
    # round r gives human u the task (u + r) % t: k <= t consecutive residues, so the k tasks of a human differ
    # every human gets exactly k assignments, h * k in total, which is minimal
    schedule = []
    for r in range(k):
        for u in range(h):
            schedule.append(((u + r) % t, 0, u))  # warning: model is unconstrained in Part 1; 0 is simplest
    return schedule
```

<details>
<summary>English Original</summary>

**Feasibility.** Uniqueness forbids two assignments with the same (task, human) pair, so a single human can appear
in at most $t$ assignments, one per task. Coverage then forces $k \le t$, and the construction below shows that
this bound is also sufficient. Given valid dimensions ($t, m, h > 0$), `build_basic_schedule` returns `[]` when
$k = 0$ and `None` when $k > t$; with an invalid dimension ($t \le 0$, $m \le 0$, or $h \le 0$) it returns `None`
regardless of $k$.

**Lower bound.** Every assignment raises exactly one human's total by 1, so meeting coverage for all $h$ humans
needs at least $h \cdot k$ assignments; a schedule that gives every human exactly $k$, no more, is therefore
minimal.

**Construction.** Round $r = 0, \dots, k-1$ gives human $u$ the task $(u + r) \bmod t$: since $r$ ranges over
$k \le t$ consecutive residues, the $k$ tasks assigned to one human are pairwise distinct, so uniqueness holds, and
every human ends up with exactly $k$ tasks over the $k$ rounds. The model is always 0, which this part allows. On
the example ($t = 2$, $h = 3$, $k = 2$) this produces exactly the schedule of the statement, round by round:

```text
round 0:  human 0 -> task 0,  human 1 -> task 1,  human 2 -> task 0
round 1:  human 0 -> task 1,  human 1 -> task 0,  human 2 -> task 1
```

</details>

### Part 2

**按任务轮转。** 沿用 Part 1 的轮次顺序（第 $r$ 轮给标注者 $u$ 分配任务 $(u + r) \bmod t$），并用 `task_seen[x]` 记录任务 $x$ 目前已经被调度过多少次。固定一个任务 $x$，按调度顺序只看它自己的各次出现：给它的第 $c$ 次出现（$`c = 0, 1, 2, \dots`$）分配模型 $c \bmod m$，也就是代码里的 `task_seen[task] % m`，这就是轮转（round-robin）。

**为什么每个前缀都均衡。** 调度的任意一个前缀，都恰好包含任务 $x$ 的前 $c$ 次出现（$`c`$ 是某个整数）。把 $c$ 写成 $c = qm + s$，其中 $0 \le s < m$，那么模型 $0, \dots, s-1$ 在 $x$ 上各用过 $q + 1$ 次，模型 $s, \dots, m-1$ 各用过 $q$ 次，所以计数之差不超过 1。这对每一个 $c$ 都成立，而不只是在 $c$ 为 $m$ 的倍数时成立。在示例上，任务 0 出现在位置 0、2、4，依次分到模型 0、1、0，整个调度正是题目中的那一个。

```python
def build_balanced_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Same feasibility contract as build_basic_schedule. The returned schedule is also balanced
    by task at every prefix, with exactly h * k assignments."""
    if not _is_valid(t, m, h, k):
        return None
    if k == 0:
        return []
    # keep Part 1's round order and give the c-th occurrence of each task the model c % m (round-robin);
    # with c = q*m + s, models 0..s-1 were used q + 1 times and models s..m-1 q times, at every prefix
    task_seen = [0] * t
    schedule = []
    for r in range(k):
        for u in range(h):
            task = (u + r) % t
            model = task_seen[task] % m  # warning: task_seen[task] is the task's occurrence count so far
            task_seen[task] += 1
            schedule.append((task, model, u))
    return schedule
```

<details>
<summary>English Original</summary>

**Round-robin per task.** Keep Part 1's round order — task $(u + r) \bmod t$ for human $u$ in round $r$ — and
track in `task_seen[x]` how many times task $x$ has been scheduled so far. Fix a task $x$ and look only at its own
occurrences, in schedule order: giving its $c$-th occurrence ($c = 0, 1, 2, \dots$) the model $c \bmod m$, which is
`task_seen[task] % m` in the code, is a round-robin.

**Why every prefix is balanced.** A prefix of the schedule holds the first $c$ occurrences of task $x$, for some
$c$. Writing $c = qm + s$ with $0 \le s < m$, models $0, \dots, s-1$ have each been used $q + 1$ times on $x$ and
models $s, \dots, m-1$ have each been used $q$ times, so the counts differ by at most 1, for every $c$ and not only
when $c$ is a multiple of $m$. On the example, task 0 occurs at positions 0, 2 and 4 and gets the models 0, 1 and
0, and the whole schedule is exactly the one of the statement.

</details>

### Part 3

**引理。** 有 $m$ 个计数器，初始值都是 0。如果每次都给当前值最小的那个计数器加 1（有并列时选哪个都可以），那么在这串加 1 操作的任意前缀之后，计数器之间的差都不超过 1。

*证明。* 对加 1 的次数做归纳。一开始所有计数器都是 0。假设在某次加 1 之前，每个计数器的值都是 $L$ 或 $L + 1$，其中 $L$ 是当前的最小值（初始情形 $L = 0$）。被选中的计数器是一个最小值，所以它的值是 $L$，加 1 之后变成 $L + 1$；其余计数器都不变，值仍然是 $L$ 或 $L + 1$。所以加 1 之后，每个计数器的值仍然是 $L$ 或 $L + 1$，差不超过 1。

沿用 Part 2 的轮次顺序（第 $r$ 轮给标注者 $u$ 分配任务 $(u + r) \bmod t$），但用引理来选模型：标注者 $u$ 在任务 $x$ 上的这次分配，选 $x$ 自己当前计数最小的模型；如果并列，先比较 $u$ 自己当前的计数，再比较模型下标。每个任务的计数器只在这个任务被调度时变化，而且每次都是把它们当中的某个最小值加 1。把引理分别用在每个任务的计数器上，就得到按任务均衡在每个前缀都成立。而且不论并列时怎么选，这个结论都成立，不像 Part 2 那样只适用于一种特定的轮转顺序。

```python
def build_doubly_balanced_schedule(t: int, m: int, h: int, k: int) -> Optional[List[Assignment]]:
    """Same feasibility contract and minimal length h * k as build_balanced_schedule, and always
    balanced by task. Attempts, via a greedy rule, to also be balanced by human."""
    if not _is_valid(t, m, h, k):
        return None
    if k == 0:
        return []
    # we always increment one of the task's minimum counters, so by the lemma the task axis stays balanced
    task_count = [[0] * m for _ in range(t)]
    human_count = [[0] * m for _ in range(h)]
    schedule = []
    for r in range(k):
        for u in range(h):
            task = (u + r) % t
            # warning: argmin over the task's own counts first; the human's counts only break ties,
            # so they can lose every tie and the human axis stays unprotected (see the counterexample below)
            model = min(range(m), key=lambda i: (task_count[task][i], human_count[u][i], i))
            task_count[task][model] += 1
            human_count[u][model] += 1
            schedule.append((task, model, u))
    return schedule
```

**按标注者均衡得不到保证**，而且原因不只是并列时选得不好。取 $`t = 2`$、$`m = 3`$、$`h = 6`$、$`k = 2`$，贪心的执行过程如下：

```text
步骤  轮次  标注者  任务  之前的任务计数  模型  之后的标注者计数
0     0     0       0     (0, 0, 0)       0     (1, 0, 0)
1     0     1       1     (0, 0, 0)       0     (1, 0, 0)
2     0     2       0     (1, 0, 0)       1     (0, 1, 0)
3     0     3       1     (1, 0, 0)       1     (0, 1, 0)
4     0     4       0     (1, 1, 0)       2     (0, 0, 1)  最小值唯一
5     0     5       1     (1, 1, 0)       2     (0, 0, 1)  最小值唯一
6     1     0       1     (1, 1, 1)       1     (1, 1, 0)
7     1     1       0     (1, 1, 1)       1     (1, 1, 0)
8     1     2       1     (1, 2, 1)       0     (1, 1, 0)
9     1     3       0     (1, 2, 1)       0     (1, 1, 0)
10    1     4       1     (2, 2, 1)       2     (0, 0, 2)  最小值唯一；标注者 4 失衡
11    1     5       0     (2, 2, 1)       2     (0, 0, 2)  最小值唯一；标注者 5 失衡
```

**任何并列规则都避免不了。** 标注者 4 的第一次分配在第 4 步，在任务 0 上，此时任务 0 的计数是 $`(1, 1, 0)`$，所以最小值只在模型 2 取到；第二次在第 10 步，在任务 1 上，此时任务 1 的计数是 $`(2, 2, 1)`$，最小值同样只在模型 2 取到。这两步都没有并列，所以不论并列时按什么规则选，都不可能让标注者 4 在其中任何一次换到别的模型。标注者 4 的计数变成 $`(0, 0, 2)`$，差为 2，所以按标注者均衡第一次被破坏是在长度为 11 的前缀 $`S[:11]`$ 上；下一步标注者 5 也失衡。

**最小性。** 在所有 $`t, m, k \le 12`$、$`h \cdot k \le 30`$ 的参数里搜索，找不到调度比这 12 条分配更短的失败例子，也找不到 $`t + m + h + k`$ 更小的。

**失败的是规则，而不是题目。** 对同一组参数，既按任务均衡、又按标注者均衡的调度是存在的：第 $`r`$ 轮给标注者 $`u`$ 分配任务 $`(u + r) \bmod 2`$ 和模型 $`(\lfloor u / 2 \rfloor + r) \bmod 3`$ 就满足要求，下面的验证代码检查了它。

<details>
<summary>English Original</summary>

**Lemma.** If a sequence of increments always adds 1 to whichever of $m$ counters, all starting at 0,
currently has the smallest value (ties broken any way), then after every prefix of the sequence the
counters differ by at most 1.

*Proof.* By induction on the number of increments. Initially every counter is 0. Suppose that before some
increment, every counter's value is either $L$ or $L + 1$, where $L$ is the current minimum (the base
case has $L = 0$). The counter chosen for the increment has value $L$, since it is a minimum; after the
increment it becomes $L + 1$, and every other counter is unchanged, so its value is still $L$ or $L + 1$.
Hence every counter's value is $L$ or $L + 1$ afterward too, and the difference stays at most 1.

Keep Part 2's round order — task $(u + r) \bmod t$ for human $u$ in round $r$ — but choose the model with
the lemma: for the assignment on task $x$ by human $u$, pick the model minimizing $x$'s own current
count, breaking ties by $u$'s own current count and then by model index. Applying the lemma to each
task's counters, which change only when that task is scheduled and always by incrementing one of their
own minimums, shows balance by task holds at every prefix — for any tie-break rule, unlike Part 2's one
specific cyclic order.

**Balance by human is not guaranteed**, and not only because of a bad tie-break. With $t = 2$, $m = 3$, $h = 6$,
$k = 2$, the greedy runs as follows:

```text
step  round  human  task  task counts before  model  human counts after
0     0      0      0     (0, 0, 0)           0      (1, 0, 0)
1     0      1      1     (0, 0, 0)           0      (1, 0, 0)
2     0      2      0     (1, 0, 0)           1      (0, 1, 0)
3     0      3      1     (1, 0, 0)           1      (0, 1, 0)
4     0      4      0     (1, 1, 0)           2      (0, 0, 1)  unique argmin
5     0      5      1     (1, 1, 0)           2      (0, 0, 1)  unique argmin
6     1      0      1     (1, 1, 1)           1      (1, 1, 0)
7     1      1      0     (1, 1, 1)           1      (1, 1, 0)
8     1      2      1     (1, 2, 1)           0      (1, 1, 0)
9     1      3      0     (1, 2, 1)           0      (1, 1, 0)
10    1      4      1     (2, 2, 1)           2      (0, 0, 2)  unique argmin; human 4 out of balance
11    1      5      0     (2, 2, 1)           2      (0, 0, 2)  unique argmin; human 5 out of balance
```

**No tie-break could avoid it.** Human 4's first assignment, at step 4, is on task 0, whose counts are $(1, 1, 0)$
at that point, so the argmin is uniquely model 2; its second, at step 10, is on task 1, whose counts are then
$(2, 2, 1)$, so the argmin is again uniquely model 2. Neither step has a tie to break, so no tie-break rule could
have sent human 4 to a different model either time. Its counts become $(0, 0, 2)$, a difference of 2, so balance by
human first fails in the prefix of length 11, $S[:11]$; human 5 follows one step later.

**Smallest.** A search over all $t, m, k \le 12$ with $h \cdot k \le 30$ finds no failing parameters with a
shorter schedule than these 12 assignments, nor with a smaller $t + m + h + k$.

**The rule fails, not the problem.** For the same parameters a schedule that is balanced by task and by human does
exist: giving human $u$ in round $r$ the task $(u + r) \bmod 2$ and the model $(\lfloor u / 2 \rfloor + r) \bmod 3$
works, and the code below checks it.

</details>

### 追问

- 把优先级反过来（先看标注者自己的计数，再看任务的计数），情况是对称的：这样能保证按标注者均衡，代价是任务这一维可能出现同样的失败。
- 如果任务按天陆续到来，而不是一次全部给出，就把 `task_count`、`human_count` 和每位标注者的累计次数跨天保留，不要每天重建；再在同样的均衡要求之上加一条规则：每位标注者每天最多一次分配。
- Part 1 和 Part 2 的时间是 $O(hk)$；Part 3 每一步要在 $m$ 个模型里取最小值，时间变成 $O(hkm)$。如果为每个任务、每位标注者各维护一个最小堆，可以降到 $O(hk \log m)$。

<details>
<summary>English Original</summary>

- Swapping the priority (a human's own counts first, a task's counts second) is symmetric: it certifies
  balance by human instead, at the cost of allowing the same kind of failure on the task axis.
- If tasks stream in day by day instead of arriving all at once, keep `task_count`, `human_count` and
  each human's running total across days instead of rebuilding them, and cap every human to one
  assignment per day as an extra rule layered on the same balance requirements.
- Parts 1 and 2 run in $O(h k)$ time; Part 3's per-step argmin over $m$ models makes it $O(h k m)$, or
  $O(h k \log m)$ with a per-task and per-human min-heap.

</details>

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

# Negative k and huge dimensions on invalid / empty cases must short-circuit in O(1) without allocating counters.
for build in (build_basic_schedule, build_balanced_schedule, build_doubly_balanced_schedule):
    assert build(3, 2, 2, -1) is None
    assert build(10**6, 100, 0, 1) is None
    assert build(10**6, 100, 10**6, 0) == []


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
