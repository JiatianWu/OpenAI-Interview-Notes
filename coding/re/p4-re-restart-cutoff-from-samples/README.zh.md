# 从运行时间样本求重启截断阈值

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程（含数学推导）· 概率 | ★☆☆☆☆ | 中等 | RS · RE | probability, sorting, prefix-sum, restart-strategy | 2 个部分 | 现场面 |
<!-- meta:end -->

## 题目

一个随机任务（例如使用随机种子的求解器或训练任务）完成所需的时间 $`T`$ 是随机的，取正整数秒。任务的每次*启动*（start）都从同一个分布中重新抽取所需时间，与其他各次启动相互独立。这个分布由 `runtimes` 给出：`runtimes` 是此前 $`n`$ 次运行的时间，这些运行都跑到了结束。我们把分布取为这些样本的*经验分布*（empirical distribution）：记录下的 $`n`$ 个时间等可能出现，所以 $`P(T = t)`$ 就是 `runtimes` 中等于 $`t`$ 的元素所占的比例。

大多数运行很短，偶尔有一次很长，所以放弃一次运行可能是划算的。对整数秒数 $`\tau \ge 1`$，*截断阈值*（cutoff）为 $`\tau`$ 的*重启策略*（restart strategy）是这样的：一次运行如果 $`\tau`$ 秒后还没有结束，就杀掉它并立即重新启动任务，直到某次运行结束为止。需要恰好 $`\tau`$ 秒的运行算作结束。*总时间*（total time）从第一次启动算起，到某次运行结束为止。截断阈值不小于 `max(runtimes)` 时不会杀掉任何运行，这就是*从不重启*（never restarting），它的期望总时间是 `runtimes` 的均值。例如，截断阈值为 4，各次启动依次抽到 25、40、3 秒时：

```text
run 1   t = 0 .. 4     # 需要 25 > 4：到截断阈值时被杀掉
run 2   t = 4 .. 8     # 需要 40 > 4：被杀掉
run 3   t = 8 .. 11    # 需要 3 <= 4：结束，总时间为 11
```

示例统一使用 `runtimes = [3, 2, 40, 4, 3, 25, 2, 3]`，它的均值是 82 / 8 = 10.25 秒。

<details>
<summary>English Original</summary>

A randomized job, such as a solver or a training run with a random seed, needs a random time $T$ to finish, a
positive integer number of seconds. Every *start* of the job draws a new time from the same distribution,
independently of all other starts. The distribution is known through `runtimes`, the times of $n$ earlier runs
that were all allowed to finish, and it is taken to be their *empirical distribution*: all $n$ recorded times
are equally likely, so $P(T = t)$ is the fraction of the entries of `runtimes` that equal $t$.

Most runs are short but a rare one is very long, so it can pay to give up on a run. For a whole number of
seconds $\tau \ge 1$, the *restart strategy with cutoff* $\tau$ kills a run that has not finished after $\tau$
seconds and starts the job again at once, until a run finishes; a run that needs exactly $\tau$ seconds
finishes. The *total time* runs from the first start until a run finishes. A cutoff of at least `max(runtimes)`
kills no run: that is *never
restarting*, and its expected total time is the mean of `runtimes`. For example, with the cutoff 4, when the
starts draw 25, 40 and 3 seconds:

```text
run 1   t = 0 .. 4     # needs 25 > 4: killed at the cutoff
run 2   t = 4 .. 8     # needs 40 > 4: killed
run 3   t = 8 .. 11    # needs 3 <= 4: finishes, and the total time is 11
```

The examples use `runtimes = [3, 2, 40, 4, 3, 25, 2, 3]`, whose mean is 82 / 8 = 10.25 seconds.

</details>

### Part 1 —— 最优的固定截断阈值

推导截断阈值 $`\tau`$ 的期望总时间 $`E(\tau)`$，并证明某个样本值是最优的截断阈值。然后实现下面两个函数；`runtimes` 为空时，两者都抛出 `ValueError`。

- `expected_time(runtimes, cutoff)` 返回 $`\tau`$ 等于 `cutoff` 时的 $`E(\tau)`$；没有运行能在截断阈值内结束时，返回 `math.inf`。
- `best_cutoff(runtimes)` 返回期望总时间最小的截断阈值，时间复杂度为 $`O(n \log n)`$。达到最小时间的样本值有多个时，返回其中最大的，所以从不重启（返回值为 `max(runtimes)`）总能赢得并列。比较必须是精确的。

```py
def expected_time(runtimes: list[int], cutoff: int) -> float:
    """Expected total time of the restart strategy with this cutoff, when a start needs runtimes[i] seconds
    with probability 1 / len(runtimes); math.inf if no sample is at most cutoff."""

def best_cutoff(runtimes: list[int]) -> int:
    """The largest sample value whose cutoff has the smallest expected total time; O(n log n)."""
```

示例：

```text
expected_time(runtimes, 2)     # 8.0
expected_time(runtimes, 3)     # 4.4
expected_time(runtimes, 4)     # 4.1666...
expected_time(runtimes, 25)    # 9.5714...
expected_time(runtimes, 40)    # 10.25：从不重启
expected_time(runtimes, 1)     # inf：没有运行能在 1 秒内结束
best_cutoff(runtimes)          # 4
best_cutoff([1, 3])            # 3：截断阈值 1 也得到 2.0，并列时取较大的截断阈值
```

<details>
<summary>English Original</summary>

Derive the expected total time $E(\tau)$ of the cutoff $\tau$, and show that some sample value is a best cutoff.
Then implement the two functions below; both raise `ValueError` if `runtimes` is empty.

- `expected_time(runtimes, cutoff)` returns $E(\tau)$ with $\tau$ equal to `cutoff`, or `math.inf` if no run
  finishes within the cutoff.
- `best_cutoff(runtimes)` returns a cutoff with the smallest expected total time, in $O(n \log n)$ time. Among
  the sample values that reach the smallest time it returns the largest, so never restarting, returned as
  `max(runtimes)`, wins every tie. The comparison must be exact.

Example:

```text
expected_time(runtimes, 2)     # 8.0
expected_time(runtimes, 3)     # 4.4
expected_time(runtimes, 4)     # 4.1666...
expected_time(runtimes, 25)    # 9.5714...
expected_time(runtimes, 40)    # 10.25: never restarts
expected_time(runtimes, 1)     # inf: no run finishes within 1 second
best_cutoff(runtimes)          # 4
best_cutoff([1, 3])            # 3: the cutoff 1 also gives 2.0, and the larger cutoff wins the tie
```

</details>

### Part 2 —— 重启什么时候划算

现在杀掉一次运行并启动下一次需要 `restart_cost` 秒，`restart_cost` 是非负整数，这段时间里没有运行在进行；第一次启动没有开销。对开销 $`c`$，如果某个小于 `max(runtimes)` 的截断阈值的期望总时间严格小于从不重启，就说*重启划算*（restarting pays）。推导截断阈值 $`\tau`$ 胜过从不重启的条件，条件用在时刻 $`\tau`$ 仍在运行的那些运行来表述。然后实现下面两个函数。`runtimes` 为空时，两者都抛出 `ValueError`；`restart_cost < 0` 时，`best_cutoff_with_cost` 也抛出 `ValueError`。

- `best_cutoff_with_cost(runtimes, restart_cost)` 返回这个开销下最优的截断阈值，并列规则与 Part 1 相同。
- `break_even_cost(runtimes)` 以精确的 `Fraction` 返回一个数 $`c^\ast \ge 0`$：对满足 $`0 \le c < c^\ast`$ 的每个开销 $`c`$，重启都划算，对其他开销都不划算。如果即使没有开销重启也不划算，返回 0。

```py
def best_cutoff_with_cost(runtimes: list[int], restart_cost: int) -> int:
    """best_cutoff when every restart costs restart_cost seconds, with the same tie rule."""

def break_even_cost(runtimes: list[int]) -> Fraction:
    """The c* >= 0 such that some cutoff beats never restarting exactly when the restart cost is below c*."""
```

示例：

```text
best_cutoff_with_cost(runtimes, 0)     # 4，与 Part 1 相同
best_cutoff_with_cost(runtimes, 18)    # 4：它的期望总时间是 10.1666...，低于 10.25
best_cutoff_with_cost(runtimes, 19)    # 40：截断阈值 4 现在需要 10.5 秒
break_even_cost(runtimes)              # Fraction(73, 4)：开销低于 18.25 时重启划算
break_even_cost([6, 7, 9])             # Fraction(0, 1)：即使没有开销，重启也不划算
```

<details>
<summary>English Original</summary>

Killing a run and starting the next one now takes `restart_cost` seconds, a non-negative integer, during which
no run is active; the first start costs nothing. *Restarting pays* for a cost $c$ if some cutoff below
`max(runtimes)` has a strictly smaller expected total time than never restarting. Derive a condition on the runs
still going at time $\tau$ under which the cutoff $\tau$ beats never restarting, then implement the two
functions below. Both raise `ValueError` if `runtimes` is empty, and `best_cutoff_with_cost` also if
`restart_cost < 0`.

- `best_cutoff_with_cost(runtimes, restart_cost)` returns the best cutoff under this cost, with the tie rule of
  Part 1.
- `break_even_cost(runtimes)` returns, as an exact `Fraction`, the number $c^\ast \ge 0$ such that restarting
  pays for every cost $c$ with $0 \le c < c^\ast$ and for no other cost. It is 0 if restarting does not pay
  even when it is free.

Example:

```text
best_cutoff_with_cost(runtimes, 0)     # 4, as in Part 1
best_cutoff_with_cost(runtimes, 18)    # 4: its expected total time is 10.1666..., below 10.25
best_cutoff_with_cost(runtimes, 19)    # 40: the cutoff 4 would now take 10.5 seconds
break_even_cost(runtimes)              # Fraction(73, 4): restarting pays for the costs below 18.25
break_even_cost([6, 7, 9])             # Fraction(0, 1): restarting never pays, even for free
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认几点。第一，各次启动是否相互独立：如果一次运行慢是因为它的输入或所在的机器，重启之后它还是慢，那么任何截断阈值都没有帮助。第二，目标是没有截止时间的期望总时间，而不是在预算内完成的概率（见追问）。另外，样本是否都运行到了结束：如果日志来自一个已经会杀掉运行的系统，最长的那些运行并没有跑完，记下的只是它们被杀掉时的时间。

<details>
<summary>English Original</summary>

Points to confirm: that the starts are independent, since a run that is slow because of its input or its
machine stays slow after a restart, and then no cutoff helps; and that the goal is the expected total time with
no deadline, not the chance of finishing within a budget (see the follow-ups). Also whether every sample ran to
the end: in the logs of a system that already kills runs, the longest times are cut off.

</details>

### Part 1

**期望总时间**：记 $`F = P(T \le \tau)`$，$`M = E[\min(T, \tau)]`$。第一次运行持续 $`\min(T, \tau)`$。它以概率 $`F`$ 结束；否则被杀掉，而由于各次启动相互独立，从那时起平均还需要的时间仍是 $`E(\tau)`$：

$$E(\tau) = M + (1 - F)\\,E(\tau) \quad\Longrightarrow\quad E(\tau) = \frac{E[\min(T, \tau)]}{P(T \le \tau)} .$$

$`F > 0`$ 时 $`E(\tau)`$ 有限，所以可以这样解出它：运行次数服从均值为 $`1/F`$ 的几何分布，而每次运行最多持续 $`\tau`$。如果 $`F = 0`$，没有运行能结束，$`E(\tau) = \infty`$。

**在样本上**：记 $`k(\tau)`$ 为不超过 $`\tau`$ 的样本个数，$`W(\tau) = \sum_i \min(x_i, \tau)`$ 为 $`n`$ 次样本运行在 $`\tau`$ 处截断后的总时间。于是 $`M = W(\tau)/n`$，$`F = k(\tau)/n`$，$`n`$ 约掉，得到

$$E(\tau) = \frac{W(\tau)}{k(\tau)} .$$

`expected_time` 计算的正是这个式子：`n_done` 就是 $`k(\tau)`$，`min(x, cutoff)` 之和就是 $`W(\tau)`$；`n_done` 为 0 即 $`F = 0`$ 时，返回 `math.inf`。

**只需考虑样本值**：设 $`a < b`$ 是相邻的两个不同样本值。对 $`a \le \tau < b`$，个数 $`k(\tau) = k(a)`$ 不变。不超过 $`a`$ 的样本不被截断，其余 $`n - k(a)`$ 个样本都不小于 $`b > \tau`$，都在 $`\tau`$ 处被截断，所以 $`W(\tau) = W(a) + (n - k(a))(\tau - a)`$；因为 $`n - k(a) \ge 1`$，它严格增大。所以在这个区间上，$`E`$ 在 $`\tau = a`$ 处最小，在其余各处都严格更大。截断阈值小于最小样本时 $`E = \infty`$；从最大样本起，$`E`$ 等于均值。因此最优的截断阈值是某个样本值，并列规则也只需在样本值之间选择。

**一遍扫描**：`best_cutoff` 把样本排序成 `xs`，让 `j` 从 1 走到 `n`，并在 `prefix` 中维护最小的 `j` 个样本之和。一个值 `x` 只在它的最后一个副本处计算，那里的 `j` 正是 $`k(x)`$；在前面的副本处，`j` 还没有数到所有等于 `x` 的样本，所以代码跳过它们。在最后一个副本处，`work = prefix + (n - j) * x` 就是 $`W(x)`$：最短的 `j` 次运行结束，其余 `n - j` 次在 `x` 处被截断。于是 $`E(x)`$ 就是 `work / j`，`ans` 保存目前最好的截断阈值。在示例上：

```text
排序后的 runtimes：2 2 3 3 3 4 25 40   （n = 8）

x    j   prefix   work = prefix + (n - j) * x   E(x) = work / j   ans
2    2    4        4 + 6 * 2  = 16              8.0               2
3    5   13       13 + 3 * 3  = 22              4.4               3
4    6   17       17 + 2 * 4  = 25              4.1666...         4
25   7   42       42 + 1 * 25 = 67              9.5714...         4
40   8   82       82 + 0 * 40 = 82              10.25             4
```

排序需要 $`O(n \log n)`$ 时间，扫描需要 $`O(n)`$。$`E`$ 不一定是单峰的：对 `[3, 3, 6, 8, 30]`，四个候选给出 7.5、8、7 和 10，所以扫描不能在第一次上升时停下。

**精确处理并列**：浮点数有舍入误差，而一点舍入误差就能决定并列的胜负：对 `[12, 2, 3, 7, 11]`，截断阈值 3 和 12 给出的都恰好是 7，但用浮点数计算 $`M / F`$ 时，截断阈值 3 得到 6.999999999999999，它就会胜出。所以代码不直接比较 `work / j` 和目前最好的 `best_work / best_done`，而是比较整数交叉乘积 `work * best_done <= best_work * j`；因为 `j` 和 `best_done` 都是正数，两者等价。用 `<=` 时，打成平手的候选会替换目前最好的那个；扫描从小到大进行，所以并列时较大的截断阈值胜出。对 `[1, 3]`，截断阈值 1 的 `work` 是 2、`j` 是 1，截断阈值 3 的 `work` 是 4、`j` 是 2，`4 * 1 <= 2 * 2` 成立，答案是 3。

```python
import math


def expected_time(runtimes: list[int], cutoff: int) -> float:
    """Expected total time of the restart strategy with this cutoff, when a start needs runtimes[i] seconds
    with probability 1 / len(runtimes); math.inf if no sample is at most cutoff."""
    if not runtimes:
        raise ValueError("runtimes must not be empty")
    # a run lasts min(T, cutoff) and finishes with probability F; a killed run starts the same process again,
    # so E = E[min(T, cutoff)] + (1 - F) * E, that is E = E[min(T, cutoff)] / F
    # (we may solve for E: when F > 0 the number of runs is geometric with mean 1 / F, each lasting <= cutoff)
    # on the samples E[min(T, cutoff)] = W / n with W = sum_i min(x_i, cutoff), and F = k / n with
    # k = #{i : x_i <= cutoff}: both terms have the denominator n, which cancels, so E = W / k
    n_done = sum(x <= cutoff for x in runtimes)
    if n_done == 0:
        return math.inf  # warning: no run ever finishes, the strategy never ends
    return sum(min(x, cutoff) for x in runtimes) / n_done


def best_cutoff(runtimes: list[int]) -> int:
    """The largest sample value whose cutoff has the smallest expected total time; O(n log n)."""
    if not runtimes:
        raise ValueError("runtimes must not be empty")
    # E(tau) = W(tau) / k(tau), with k(tau) = #{i : x_i <= tau} and W(tau) = sum_i min(x_i, tau)
    # between two sample values the number of finished runs is fixed and the cut time grows:
    #   for consecutive sample values a < b and a <= tau < b, k(tau) = k(a), while
    #   W(tau) = W(a) + (n - k(a)) * (tau - a) grows strictly              (n - k(a) >= 1 samples exceed a)
    # so E(tau) > E(a) for a < tau < b; below the smallest sample E = inf; from the largest one on, E is the mean
    # so the best cutoff is a sample value; E can fall again later, so we try every one
    #   (for [3, 3, 6, 8, 30] the sample values give 7.5, 8, 7 and 10)
    xs = sorted(runtimes)
    n = len(xs)
    ans, best_work, best_done = None, 0, 0
    prefix = 0
    for j, x in enumerate(xs, 1):
        prefix += x
        if j < n and xs[j] == x:
            continue  # warning: k(x) counts every copy of x, so we evaluate x at its last copy
        work = prefix + (n - j) * x  # the j shortest runs finish, the other n - j are cut at x
        # work / j <= best_work / best_done <-> work * best_done <= best_work * j     (j, best_done >= 1)
        # warning: work / j against best_work / best_done in integers, where floats could split a tie;
        # <= gives a tie to the larger cutoff
        if ans is None or work * best_done <= best_work * j:
            ans, best_work, best_done = x, work, j
    return ans
```

<details>
<summary>English Original</summary>

**The expected total time.** Write $F = P(T \le \tau)$ and $M = E[\min(T, \tau)]$. The first run lasts
$\min(T, \tau)$. It finishes with probability $F$; otherwise it is killed, and since the starts are
independent, the time still needed from then on is again $E(\tau)$ on average:

$$E(\tau) = M + (1 - F)\\,E(\tau) \quad\Longrightarrow\quad E(\tau) = \frac{E[\min(T, \tau)]}{P(T \le \tau)} .$$

Solving for $E(\tau)$ is allowed because it is finite when $F > 0$: the number of runs is geometric with mean
$1/F$, and each run lasts at most $\tau$. If $F = 0$, no run ever finishes and $E(\tau) = \infty$.

**On the samples.** Let $k(\tau)$ be the number of samples at most $\tau$ and $W(\tau) = \sum_i \min(x_i, \tau)$
the time of the $n$ sample runs cut at $\tau$. Then $M = W(\tau)/n$ and $F = k(\tau)/n$, and the $n$ cancels:

$$E(\tau) = \frac{W(\tau)}{k(\tau)} .$$

`expected_time` computes exactly this: `n_done` is $k(\tau)$, the sum of `min(x, cutoff)` is $W(\tau)$, and when
`n_done` is 0, that is when $F = 0$, it returns `math.inf`.

**Only sample values.** Let $a < b$ be consecutive distinct sample values. For $a \le \tau < b$ the count
$k(\tau) = k(a)$ stays the same. The samples at most $a$ are not cut, and each of the other $n - k(a)$ is at least
$b > \tau$ and is cut at $\tau$, so $W(\tau) = W(a) + (n - k(a))(\tau - a)$, which grows strictly because
$n - k(a) \ge 1$. So on that interval $E$ is smallest at $\tau = a$ and strictly larger everywhere else. Below the
smallest sample $E = \infty$, and from the largest sample on $E$ is the mean. A best cutoff is therefore a sample
value, and the tie rule only has to choose among sample values.

**One pass.** `best_cutoff` sorts the samples into `xs` and walks through them with `j` = 1, ..., `n`, keeping in
`prefix` the sum of the `j` smallest. A value `x` is evaluated only at its last copy, where `j` is $k(x)$; at the
earlier copies `j` has not yet counted every sample equal to `x`, so the code skips them. At the last copy
`work = prefix + (n - j) * x` is $W(x)$: the `j` shortest runs finish and the other `n - j` are cut at `x`. Then
$E(x)$ is `work / j`, and `ans` holds the best cutoff so far. On the example:

```text
sorted runtimes: 2 2 3 3 3 4 25 40   (n = 8)

x    j   prefix   work = prefix + (n - j) * x   E(x) = work / j   ans
2    2    4        4 + 6 * 2  = 16              8.0               2
3    5   13       13 + 3 * 3  = 22              4.4               3
4    6   17       17 + 2 * 4  = 25              4.1666...         4
25   7   42       42 + 1 * 25 = 67              9.5714...         4
40   8   82       82 + 0 * 40 = 82              10.25             4
```

The sort takes $O(n \log n)$ time and the scan $O(n)$. $E$ need not be unimodal: for `[3, 3, 6, 8, 30]` the
candidates give 7.5, 8, 7 and 10, so the scan must not stop at the first increase.

**Exact ties.** Floats are rounded, and a rounding error can decide a tie: for `[12, 2, 3, 7, 11]` the cutoffs 3
and 12 both give exactly 7, but $M / F$ computed in floats gives 6.999999999999999 for the cutoff 3, which would
then win. So instead of comparing `work / j` with the best so far, `best_work / best_done`, the code compares the
integer cross products `work * best_done <= best_work * j`, which is equivalent because `j` and `best_done` are
positive. With `<=` a candidate that ties replaces the best so far, and as the scan goes up, the larger cutoff wins
the tie: for `[1, 3]` the cutoff 1 has `work` 2 and `j` 1, the cutoff 3 has `work` 4 and `j` 2, and
`4 * 1 <= 2 * 2` makes 3 the answer.

</details>

### Part 2

**开销**：现在每次运行被杀掉之后，还要花 $`c`$ 秒重启，所以 $`E_c(\tau) = M + (1 - F)(c + E_c(\tau))`$，从而

$$E_c(\tau) = \frac{E[\min(T, \tau)] + c\\,P(T > \tau)}{P(T \le \tau)} = \frac{W(\tau) + c\\,(n - k(\tau))}{k(\tau)} .$$

在 $`[a, b)`$ 上，分母仍然不变而分子增大，所以候选仍然是样本值。

**共用的扫描**：两个函数都需要知道，对每个不同的样本值 `x`，它两侧的样本各有多少个、和是多少。生成器 `_sample_cuts` 在排好序的样本上扫描一遍，像 Part 1 那样在 `x` 的最后一个副本处给出这些量：不超过 `x` 的样本，个数为 `n_done`，即 $`k(x)`$，和为 `done_sum`；大于 `x` 的样本，个数为 `n_longer`，即 $`n - k(x)`$，和为 `longer_sum`。在 `best_cutoff_with_cost` 中，被杀掉的 `n_longer` 次运行每次先花 `x` 秒，再花 `restart_cost` 秒，所以分子是 `total = done_sum + n_longer * (x + restart_cost)`，比较时与 Part 1 一样用交叉乘积，并列规则也相同。

**截断阈值什么时候划算**：设 $`S = P(T > \tau) > 0`$，并记 $`m(\tau) = E[T - \tau \mid T > \tau]`$ 为*平均剩余寿命*（mean residual life），即一次已经运行了 $`\tau`$ 秒的运行平均还需要的时间。把 $`T`$ 拆成 $`T = \min(T, \tau) + \max(T - \tau, 0)`$：第二项在 $`T > \tau`$ 时等于 $`T - \tau`$，否则为 0，所以它的均值是 $`S\,m(\tau)`$，从而 $`E[T] = M + S\,m(\tau)`$。再代入 $`F = 1 - S`$，并在第二步代入 $`M = E[T] - S\,m(\tau)`$：

$$E_c(\tau) \< E[T] \iff M + cS \< (1 - S)\\,E[T] \iff S\\,(E[T] + c) \< S\\,m(\tau) \iff m(\tau) > E[T] + c .$$

也就是说，在 $`\tau`$ 处杀掉运行划算，当且仅当一次已经运行了 $`\tau`$ 秒的运行，平均还需要的时间比一次新的启动加上重启开销更长。

**盈亏平衡开销**：因此，对开销 $`c`$，重启划算当且仅当 $`c`$ 小于所有满足 $`S > 0`$ 的截断阈值上 $`m(\tau) - E[T]`$ 的最大值。这个最大值在某个样本值处取到：

- 在 $`[a, b)`$ 上，仍在进行的是大于 $`a`$ 的那些运行，所以 $`m(\tau)`$ 等于大于 $`a`$ 的样本的均值减去 $`\tau`$，随 $`\tau`$ 增大而减小；
- 截断阈值小于最小样本时，所有运行都还在进行，$`m(\tau) = E[T] - \tau < E[T]`$，任何开销都不划算。

记 $`\bar{x}_{>x}`$ 为大于 $`x`$ 的样本的均值，于是最大值只需在小于最大样本的样本值 $`x`$ 上取：

$$c^\ast = \max\Bigl(0,\ \max\_{x \< \max_i x_i} \bigl(\bar{x}\_{>x} - x\bigr) - E[T]\Bigr) .$$

`break_even_cost` 在除最大样本外的每个样本值处计算 `Fraction(longer_sum, n_longer) - x - mean`，即 $`\bar{x}_{>x} - x - E[T]`$；最大样本处 `n_longer` 为 0：那里没有运行被杀掉，也就没有剩余寿命。`ans` 从 `Fraction(0)` 开始，这就是外层的 $`\max(0, \cdot)`$，因为开销不可能是负数。在示例上：

```text
x    n_longer  longer_sum  大于 x 的均值  m(x) = 该均值 - x   m(x) - E[T]
2    6         78          13             11                  0.75
3    3         69          23             20                  9.75
4    2         65          32.5           28.5                18.25
25   1         40          40             15                  4.75
40   0         0           （最大样本：跳过）
```

所以 $`c^\ast = 28.5 - 10.25 = 18.25`$：开销为 18 时，截断阈值 4 仍然胜过从不重启；开销为 19 时，没有任何截断阈值胜过它，与 `best_cutoff_with_cost` 的示例一致。

**哪些分布**：指数分布具有无记忆性，对每个 $`\tau`$ 都有 $`m(\tau) = E[T]`$，所以每个截断阈值的期望总时间都是 $`E[T]`$，重启从不划算。这对应[只知道均值时的重启策略（Las Vegas）](../../math/p2-re-restart-strategy-math/README.zh.md)的 Part 5。*风险率*（hazard rate）是一次已经运行了 $`\tau`$ 秒的运行结束的速率。风险率递增时（例如均匀分布的运行时间），$`m`$ 递减，于是 $`m(\tau) \le m(0) = E[T]`$，重启同样从不划算。$`m`$ 递增时重启才划算，例如快慢两类运行的混合，或者重尾分布。对 Pareto 尾部，$`m(\tau)`$ 与 $`\tau`$ 成正比地增长，所以只要截断阈值足够大，无论开销多大，重启都划算。

```python
from fractions import Fraction


def _sample_cuts(runtimes: list[int]):
    """(x, n_done, done_sum, n_longer, longer_sum) for every distinct sample value x, in increasing order."""
    xs = sorted(runtimes)
    n, total, done_sum = len(xs), sum(xs), 0
    for j, x in enumerate(xs, 1):
        done_sum += x
        if j == n or xs[j] != x:  # warning: only at the last copy of x is every run <= x counted
            yield x, j, done_sum, n - j, total - done_sum


def best_cutoff_with_cost(runtimes: list[int], restart_cost: int) -> int:
    """best_cutoff when every restart costs restart_cost seconds, with the same tie rule."""
    if not runtimes or restart_cost < 0:
        raise ValueError("runtimes must not be empty and restart_cost must be >= 0")
    # a killed run is now followed by c seconds of restart, so with M = E[min(T, tau)] and F = P(T <= tau),
    #   E_c = M + (1 - F) * (c + E_c), that is E_c = (M + c * (1 - F)) / F
    # on the samples M = W / n and F = k / n, as in Part 1, and n cancels:
    # E_c = (sum of min(x, tau) + c * #{x > tau}) / #{x <= tau}: a killed run costs tau seconds, then c
    # k is fixed and the numerator grows between sample values, so the candidates are still the sample values
    ans, best_total, best_done = None, 0, 0
    for x, n_done, done_sum, n_longer, _ in _sample_cuts(runtimes):
        total = done_sum + n_longer * (x + restart_cost)
        if ans is None or total * best_done <= best_total * n_done:  # exact, a tie goes to the larger cutoff
            ans, best_total, best_done = x, total, n_done
    return ans


def break_even_cost(runtimes: list[int]) -> Fraction:
    """The c* >= 0 such that some cutoff beats never restarting exactly when the restart cost is below c*."""
    if not runtimes:
        raise ValueError("runtimes must not be empty")
    # with S = P(T > tau) > 0 and the mean residual life m(tau) = E[T - tau | T > tau]:
    #   E[T] = M + S * m(tau)                                (T = min(T, tau) + max(T - tau, 0))
    #   E_c(tau) < E[T] <-> M + c * S < (1 - S) * E[T]       (E_c = (M + c * S) / F, F = 1 - S)
    #     <-> S * (E[T] + c) < S * m(tau)                    (M = E[T] - S * m(tau))
    #     <-> m(tau) > E[T] + c
    # m falls between sample values, so its largest value is at a sample value below the maximum:
    #   on [a, b), m(tau) = (mean of the samples above a) - tau
    #   below the smallest sample, m(tau) = E[T] - tau < E[T], which never pays
    # so restarting pays exactly for c < c* = max(0, max_x (mean of the samples above x) - x - E[T])
    mean = Fraction(sum(runtimes), len(runtimes))
    ans = Fraction(0)  # warning: 0 and not negative, since a cost is never below 0
    for x, _, _, n_longer, longer_sum in _sample_cuts(runtimes):
        if n_longer:  # warning: the largest sample kills no run and has no residual life
            ans = max(ans, Fraction(longer_sum, n_longer) - x - mean)
    return ans
```

<details>
<summary>English Original</summary>

**The cost.** A killed run is now followed by $c$ seconds of restart, so
$E_c(\tau) = M + (1 - F)(c + E_c(\tau))$ and

$$E_c(\tau) = \frac{E[\min(T, \tau)] + c\\,P(T > \tau)}{P(T \le \tau)} = \frac{W(\tau) + c\\,(n - k(\tau))}{k(\tau)} .$$

On $[a, b)$ the denominator is again fixed and the numerator grows, so the candidates are still the sample
values.

**The shared scan.** Both functions need, for every distinct sample value `x`, the count and the sum of the
samples on each side of `x`. The generator `_sample_cuts` yields them in one pass over the sorted samples, at the
last copy of `x` as in Part 1: for the samples at most `x`, their number `n_done`, which is $k(x)$, and their sum
`done_sum`; for the samples above `x`, their number `n_longer`, which is $n - k(x)$, and their sum `longer_sum`.
In `best_cutoff_with_cost` each of the `n_longer` killed runs costs `x` seconds and then `restart_cost`, so the
numerator is `total = done_sum + n_longer * (x + restart_cost)`, compared by cross products with the tie rule of
Part 1.

**When a cutoff pays.** Let $S = P(T > \tau) > 0$, and let $m(\tau) = E[T - \tau \mid T > \tau]$ be the *mean
residual life*, the expected remaining time of a run that has lasted $\tau$ seconds. Split
$T = \min(T, \tau) + \max(T - \tau, 0)$: the second term is $T - \tau$ when $T > \tau$ and 0 otherwise, so its
mean is $`S\,m(\tau)`$ and $`E[T] = M + S\,m(\tau)`$. With $F = 1 - S$, and with $`M = E[T] - S\,m(\tau)`$
substituted in the second step:

$$E_c(\tau) \< E[T] \iff M + cS \< (1 - S)\\,E[T] \iff S\\,(E[T] + c) \< S\\,m(\tau) \iff m(\tau) > E[T] + c .$$

Killing at $\tau$ pays exactly when a run that has lasted $\tau$ seconds still needs more time, on average, than
a fresh start plus the restart.

**The break-even cost.** So restarting pays for the cost $c$ if and only if $c$ is below the largest
$m(\tau) - E[T]$ over the cutoffs with $S > 0$. That largest value is reached at a sample value:

- on $[a, b)$ the runs still going are those above $a$, so $m(\tau)$ is the mean of the samples above $a$ minus
  $\tau$, which falls as $\tau$ grows;
- below the smallest sample every run is still going and $m(\tau) = E[T] - \tau < E[T]$, so no cost pays there.

With $`\bar{x}_{>x}`$ the mean of the samples above $x$, the maximum is therefore taken over the sample values $x$
below the largest:

$$c^\ast = \max\Bigl(0,\ \max\_{x \< \max_i x_i} \bigl(\bar{x}\_{>x} - x\bigr) - E[T]\Bigr) .$$

`break_even_cost` evaluates `Fraction(longer_sum, n_longer) - x - mean`, that is $`\bar{x}_{>x} - x - E[T]`$, at
every sample value except the largest, where `n_longer` is 0: no run is killed there, and there is no residual
life. `ans` starts at `Fraction(0)`, which is the outer $\max(0, \cdot)$, since a cost is never negative. On the
example:

```text
x    n_longer  longer_sum  mean above x  m(x) = mean above x - x  m(x) - E[T]
2    6         78          13            11                       0.75
3    3         69          23            20                       9.75
4    2         65          32.5          28.5                     18.25
25   1         40          40            15                       4.75
40   0         0           (the largest sample: skipped)
```

So $c^\ast = 28.5 - 10.25 = 18.25$: with the cost 18 the cutoff 4 still beats never restarting, and with the cost
19 no cutoff does, as in the examples of `best_cutoff_with_cost`.

**Which distributions.** For the exponential distribution $m(\tau) = E[T]$ for every $\tau$ (it is
memoryless), so every cutoff has the expected total time $E[T]$ and restarting never pays: the counterpart of
Part 5 of [Restart Strategies under a Known Mean](../../math/p2-re-restart-strategy-math/README.md). The
*hazard rate* is the rate at which a run that has lasted $\tau$ seconds finishes. When it grows, as for a uniform
runtime, $m$ falls, so $m(\tau) \le m(0) = E[T]$ and restarting never pays either. It pays when $m$ rises: a
mixture of fast and very slow runs, or a heavy tail. For a Pareto tail $m(\tau)$ grows in proportion to $\tau$,
so restarting pays for any cost, with a large enough cutoff.

</details>

### 追问

- **分布未知**：用 *Luby 通用序列*（universal sequence）$`1, 1, 2, 1, 1, 2, 4, \dots`$（以固定的时间单位计）作为各次运行的截断阈值，对任何分布，期望总时间都是 $`O(E^\ast \log E^\ast)`$，其中 $`E^\ast`$ 是最优固定截断阈值的期望总时间；而分布已知时，任何变化的截断阈值序列都不比最优的固定截断阈值更好（Luby、Sinclair 和 Zuckerman）。在示例中，以秒为单位的这个序列平均需要 10.12 秒，而截断阈值 4 只需要 4.17 秒。
- **光滑分布**：分布有密度 $`f`$ 时，$`M' = S`$，$`F' = f`$，所以由 $`E'(\tau) = 0`$ 得到 $`h(\tau^\ast) = 1/E(\tau^\ast)`$，其中 $`h = f/S`$ 是风险率。也就是说，当一次运行结束的速率降到整个策略结束的速率时，就杀掉它。
- **删失样本**：如果日志来自一个已经会杀掉运行的系统，被杀掉的运行只告诉我们 $`T > \tau`$，这样的样本称为*删失*（censored）样本；丢掉它们会让估计偏向快的运行。Kaplan–Meier 估计保留了这部分信息，公式 $`E(\tau) = \int_0^\tau S(t)\,dt \,/\, (1 - S(\tau))`$ 在最长的观测时间以内都适用。
- **有截止时间**：如果目标是在截止时间内完成而不是期望时间，并且只知道 $`E[T]`$，问题就变成[只知道均值时的重启策略（Las Vegas）](../../math/p2-re-restart-strategy-math/README.zh.md)。

<details>
<summary>English Original</summary>

- Unknown distribution: the cutoffs of Luby's universal sequence $1, 1, 2, 1, 1, 2, 4, \dots$, in a fixed time
  unit, give an expected total time of $O(E^\ast \log E^\ast)$ for every distribution, $E^\ast$ being the best
  fixed-cutoff time, while for a known distribution no sequence of changing cutoffs beats the best fixed one
  (Luby, Sinclair and Zuckerman). On the example the sequence in seconds takes 10.12 seconds on average,
  against 4.17 for the cutoff 4.
- Smooth distributions: with a density $f$, $M' = S$ and $F' = f$, so $E'(\tau) = 0$ gives
  $h(\tau^\ast) = 1/E(\tau^\ast)$, where $h = f/S$ is the hazard rate: kill a run once its rate of finishing
  has fallen to the rate at which the whole strategy finishes.
- Censored samples: in the logs of a system that already kills runs, a killed run only says $T > \tau$, and
  dropping it biases the estimate towards fast runs. The Kaplan–Meier estimate of $S(t)$ keeps that information,
  and $`E(\tau) = \int_0^\tau S(t)\,dt \,/\, (1 - S(\tau))`$ applies up to the longest observed time.
- With a deadline instead of an expected time, and only $E[T]$ known, the question becomes the one of
  [Restart Strategies under a Known Mean](../../math/p2-re-restart-strategy-math/README.md).

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import itertools
import math
import random
from fractions import Fraction

from scipy.integrate import quad
from scipy.optimize import minimize_scalar
from scipy.stats import expon, lognorm, pareto, uniform

RUNTIMES = [3, 2, 40, 4, 3, 25, 2, 3]


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


def chain_times(runtimes, restart_cost=0):
    """Exact expected total time of every cutoff 1 .. max(runtimes), from the statement alone, second by second.
    In state t the current run has lasted t seconds; in the next second it finishes or goes on, and at the
    cutoff it is killed, restart_cost seconds pass and the state is 0 again. V(t) = a + b * V(0), backwards."""
    top = max(runtimes)
    alive = [sum(x > t for x in runtimes) for t in range(top + 1)]
    out = {}
    for cutoff in range(1, top + 1):
        a, b = Fraction(restart_cost), Fraction(1)                  # killed at the cutoff: restart_cost + V(0)
        for t in range(cutoff - 1, -1, -1):
            go_on = Fraction(alive[t + 1], alive[t]) if alive[t] else Fraction(0)
            a, b = 1 + go_on * a, go_on * b
        out[cutoff] = math.inf if b == 1 else a / (1 - b)
    return out


def brute_best(runtimes, restart_cost=0):
    """Every integer cutoff, not only the sample values; the largest of the best ones."""
    times = chain_times(runtimes, restart_cost)
    best = min(times.values())
    return max(t for t, v in times.items() if v == best)


def simulate(runtimes, cutoff, restart_cost, n_jobs, rng):
    total = 0
    for _ in range(n_jobs):
        while (need := rng.choice(runtimes)) > cutoff:
            total += cutoff + restart_cost
        total += need
    return total / n_jobs


# --- Part 1: the examples of the statement and the edge cases ---
want = {1: math.inf, 2: 8.0, 3: 4.4, 4: 25 / 6, 25: 67 / 7, 40: 10.25, 99: 10.25}
assert all(expected_time(RUNTIMES, t) == v for t, v in want.items())
assert best_cutoff(RUNTIMES) == 4 and best_cutoff([1, 3]) == 3
assert expected_time([1, 3], 1) == expected_time([1, 3], 3) == 2.0
assert best_cutoff([5]) == 5 and best_cutoff([4, 4, 4]) == 4 and expected_time([5], 100) == 5.0
assert best_cutoff([3, 6, 9, 15, 30]) == 15                 # the cutoffs 9 and 15 both give 12
assert [expected_time([3, 3, 6, 8, 30], t) for t in (3, 6, 8, 30)] == [7.5, 8.0, 7.0, 10.0]
assert best_cutoff([3, 3, 6, 8, 30]) == 8                   # not 3, after which E first rises
expect(ValueError, expected_time, [], 3)
expect(ValueError, best_cutoff, [])
assert abs(simulate(RUNTIMES, 4, 0, 100_000, random.Random(3)) - 25 / 6) < 0.05

rng = random.Random(7)
for _ in range(300):
    runtimes = [rng.randint(1, 20) for _ in range(rng.randint(1, 8))]
    times = chain_times(runtimes)
    for cutoff in range(0, max(runtimes) + 3):
        ref = times[min(cutoff, max(runtimes))] if cutoff else math.inf
        got = expected_time(runtimes, cutoff)
        assert got == ref == math.inf or math.isclose(got, ref), (runtimes, cutoff)
    assert best_cutoff(runtimes) == brute_best(runtimes), runtimes

# --- Part 2: the examples of the statement and the edge cases ---
assert [best_cutoff_with_cost(RUNTIMES, c) for c in (0, 5, 18, 19)] == [4, 4, 4, 40]
assert chain_times(RUNTIMES, 18)[4] == Fraction(61, 6) and chain_times(RUNTIMES, 19)[4] == Fraction(21, 2)
assert break_even_cost(RUNTIMES) == Fraction(73, 4) and isinstance(break_even_cost(RUNTIMES), Fraction)
assert break_even_cost([6, 7, 9]) == 0 and break_even_cost([1, 3]) == 0 and break_even_cost([7]) == 0
expect(ValueError, best_cutoff_with_cost, [], 0)
expect(ValueError, best_cutoff_with_cost, RUNTIMES, -1)
expect(ValueError, break_even_cost, [])
assert abs(simulate(RUNTIMES, 4, 18, 100_000, random.Random(5)) - 61 / 6) < 0.25

# restarting pays exactly for the costs below c*, against the brute force, with integer and fractional costs
rng = random.Random(11)
n_paying = 0
for _ in range(300):
    runtimes = [rng.randint(1, 20) for _ in range(rng.randint(1, 8))]
    c_star = break_even_cost(runtimes)
    assert best_cutoff_with_cost(runtimes, 0) == best_cutoff(runtimes)
    for cost in sorted({0, math.floor(c_star), math.floor(c_star) + 1}):
        assert best_cutoff_with_cost(runtimes, cost) == brute_best(runtimes, cost)
        assert (brute_best(runtimes, cost) < max(runtimes)) == (cost < c_star), (runtimes, cost)
    assert brute_best(runtimes, c_star) == max(runtimes)       # at c* never restarting is among the best
    if c_star > 0:
        n_paying += 1
        assert brute_best(runtimes, c_star - Fraction(1, 1000)) < max(runtimes)
print("random samples on which restarting pays:", n_paying, "of 300")
assert n_paying > 50


# --- the distributions of Part 2 and the follow-ups ---
def smooth_time(dist, tau):
    return quad(dist.sf, 0, tau)[0] / dist.cdf(tau)


def residual_life(dist, tau):
    return quad(dist.sf, tau, math.inf)[0] / dist.sf(tau)


assert all(math.isclose(smooth_time(expon(), tau), 1.0) for tau in (0.1, 1.0, 5.0))      # memoryless
assert all(smooth_time(uniform(0, 2), tau) > 1.0 for tau in (0.5, 1.0, 1.9))           # mean 1, never pays
assert all(math.isclose(residual_life(pareto(3), tau), tau / 2) for tau in (1.0, 4.0, 30.0))
for sigma in (1.0, 1.5, 2.0):                               # at the best cutoff the hazard rate is 1 / E
    dist = lognorm(sigma)
    res = minimize_scalar(lambda tau: smooth_time(dist, tau), bounds=(0.01, 50), method="bounded",
                          options={"xatol": 1e-10})
    assert math.isclose(dist.pdf(res.x) / dist.sf(res.x) * res.fun, 1.0, rel_tol=1e-5) and res.fun < dist.mean()


def luby(i):
    """i-th term (i >= 1) of Luby's universal sequence."""
    k = i.bit_length()
    return 1 << (k - 1) if i == (1 << k) - 1 else luby(i - (1 << (k - 1)) + 1)


def schedule_time(runtimes, cutoffs):
    """Exact expected total time when run i has the cutoff cutoffs[i]: run i starts with probability
    prod_(j < i) P(T > cutoffs[j]) and then lasts E[min(T, cutoffs[i])] on average."""
    n, ans, reach = len(runtimes), Fraction(0), Fraction(1)
    for cut in cutoffs:
        ans += reach * Fraction(sum(min(x, cut) for x in runtimes), n)
        reach *= Fraction(sum(x > cut for x in runtimes), n)
        if reach == 0:
            return ans


assert [luby(i) for i in range(1, 16)] == [1, 1, 2, 1, 1, 2, 4, 1, 1, 2, 1, 1, 2, 4, 8]
luby_time = schedule_time(RUNTIMES, map(luby, itertools.count(1)))
assert round(float(luby_time), 2) == 10.12 and Fraction(25, 6) < luby_time < Fraction(41, 4)
for prefix in itertools.product(sorted(set(RUNTIMES)), repeat=3):     # changing cutoffs do not beat 4
    assert schedule_time(RUNTIMES, list(prefix) + [4] * 60 + [40]) >= Fraction(25, 6)
```

</details>

</details>
