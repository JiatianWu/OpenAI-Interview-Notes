# Restart Cutoff from Runtime Samples

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding with derivation · probability | ★☆☆☆☆ | Medium | RS · RE | probability, sorting, prefix-sum, restart-strategy | 2 parts | Onsite |
<!-- meta:end -->

## Problem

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

### Part 1 — The best fixed cutoff

Derive the expected total time $E(\tau)$ of the cutoff $\tau$, and show that some sample value is a best cutoff.
Then implement the two functions below; both raise `ValueError` if `runtimes` is empty.

- `expected_time(runtimes, cutoff)` returns $E(\tau)$ with $\tau$ equal to `cutoff`, or `math.inf` if no run
  finishes within the cutoff.
- `best_cutoff(runtimes)` returns a cutoff with the smallest expected total time, in $O(n \log n)$ time. Among
  the sample values that reach the smallest time it returns the largest, so never restarting, returned as
  `max(runtimes)`, wins every tie. The comparison must be exact.

```py
def expected_time(runtimes: list[int], cutoff: int) -> float:
    """Expected total time of the restart strategy with this cutoff, when a start needs runtimes[i] seconds
    with probability 1 / len(runtimes); math.inf if no sample is at most cutoff."""

def best_cutoff(runtimes: list[int]) -> int:
    """The largest sample value whose cutoff has the smallest expected total time; O(n log n)."""
```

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

### Part 2 — When restarting pays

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

```py
def best_cutoff_with_cost(runtimes: list[int], restart_cost: int) -> int:
    """best_cutoff when every restart costs restart_cost seconds, with the same tie rule."""

def break_even_cost(runtimes: list[int]) -> Fraction:
    """The c* >= 0 such that some cutoff beats never restarting exactly when the restart cost is below c*."""
```

Example:

```text
best_cutoff_with_cost(runtimes, 0)     # 4, as in Part 1
best_cutoff_with_cost(runtimes, 18)    # 4: its expected total time is 10.1666..., below 10.25
best_cutoff_with_cost(runtimes, 19)    # 40: the cutoff 4 would now take 10.5 seconds
break_even_cost(runtimes)              # Fraction(73, 4): restarting pays for the costs below 18.25
break_even_cost([6, 7, 9])             # Fraction(0, 1): restarting never pays, even for free
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Points to confirm: that the starts are independent, since a run that is slow because of its input or its
machine stays slow after a restart, and then no cutoff helps; and that the goal is the expected total time with
no deadline, not the chance of finishing within a budget (see the follow-ups). Also whether every sample ran to
the end: in the logs of a system that already kills runs, the longest times are cut off.

### Part 1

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

### Part 2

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
Part 5 of [Restart Strategies under a Known Mean](../../math/p4-re-restart-strategy-math/README.md). The
*hazard rate* is the rate at which a run that has lasted $\tau$ seconds finishes. When it grows, as for a uniform
runtime, $m$ falls, so $m(\tau) \le m(0) = E[T]$ and restarting never pays either. It pays when $m$ rises: a
mixture of fast and very slow runs, or a heavy tail. For a Pareto tail $m(\tau)$ grows in proportion to $\tau$,
so restarting pays for any cost, with a large enough cutoff.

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

### Follow-ups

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
  [Restart Strategies under a Known Mean](../../math/p4-re-restart-strategy-math/README.md).

<details>
<summary>Checks (runnable)</summary>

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
