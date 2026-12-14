# 反馈延迟一轮的二分查找

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★☆☆☆ | 中等 | SWE · RE | binary-search, interaction, algorithm-design | 3 个部分 | 电话面 |
<!-- meta:end -->

## 题目

### Part 1 —— 一个秘密数字，每次调用猜一个数

有一个秘密数字 `secret`，它是闭区间 `[1, n]` 里的整数。了解它的唯一办法是调用题目提供的 `check(x)`，而 `check` 的回答正好晚一次调用才返回：

- `x` 必须在 `[1, n]` 内，并且不能和本局之前任何一次 `check` 调用传入的值重复。
- 第一次调用 `check` 返回 `None`，因为这时还没有更早的猜测可以比较。
- 之后的每次调用，返回的都是**上一次**调用的参数和 `secret` 的比较结果：上一次的 `x` 小于 `secret` 时返回 `-1`，等于时返回 `0`，大于时返回 `1`。**这一次**传入的 `x` 的比较结果，要等到**下一次**调用才返回。
- 一旦目前已知的比较结果只留下一个可能的 `secret`，就不能再调用 `check`。`n = 1` 时，第一次调用之前就已经是这样。
- 由于有延迟，任何时候最多只有一次调用的比较结果你还没看到。你可以再多花一次调用，专门把这个结果取回来，传入 `[1, n]` 里任意一个还没用过的 `x` 即可。

你要实现 `find_secret(n, check)`：返回 `secret`，并且调用 `check` 不超过 `2 * ceil(log2(n)) + 1` 次。

```py
def check(x: int) -> int | None:
    """Provided. x must lie in [1, n] and must not repeat an earlier call's x in this game.
    Returns None on the very first call. On every later call, returns -1, 0, or 1: the
    comparison of the PREVIOUS call's argument against the hidden secret, never of x itself."""

def find_secret(n: int, check) -> int:
    """Returns secret, calling check at most 2 * ceil(log2(n)) + 1 times."""
```

例如，`n = 7`、`secret = 5` 时：

```text
check(3) -> None    # 还没有更早的猜测可以比较
check(6) -> -1      # 比较的是 3 和 secret：3 < 5
check(4) -> 1       # 比较的是 6 和 secret：6 > 5，所以 secret 在 {4, 5} 里
check(7) -> -1      # 比较的是 4 和 secret：4 < 5，所以 secret = 5
```

到这一步，`secret = 5` 已经是唯一的可能，所以再调用 `check` 会被拒绝，不管传入 `2` 还是别的没用过的数。

<details>
<summary>English Original</summary>

There is a hidden integer `secret` in the closed interval `[1, n]`. The only way to learn anything about it is `check(x)`, whose answer is delayed by exactly one call:

- `x` must lie in `[1, n]` and must never repeat a value passed to an earlier `check` call in this game.
- The very first call to `check` returns `None` — there is no earlier guess yet to compare.
- Every call after that returns the comparison of the **previous** call's argument against `secret`: `-1` if that previous `x` was less than `secret`, `0` if it was equal, `1` if it was greater. The comparison for the `x` you are passing *right now* only comes back on the *next* call.
- As soon as the comparisons revealed so far leave a single possible `secret`, `check` must not be called again; with `n = 1` that is already the case before the first call.
- Because of the delay, there is always at most one call whose comparison you have not yet seen. You may spend one further call — with any `x` in `[1, n]` that has not been used yet — purely to retrieve it.

For example, with `n = 7` and `secret = 5`:

```text
check(3) -> None    # no earlier guess to compare yet
check(6) -> -1      # compares 3 to secret: 3 < 5
check(4) -> 1       # compares 6 to secret: 6 > 5, so secret is in {4, 5}
check(7) -> -1      # compares 4 to secret: 4 < 5, so secret = 5
```

At this point `secret = 5` is already the only possibility, so calling `check` again (with `2`, or any other unused number) would be rejected.

</details>

### Part 2 —— 每次调用猜两个数，同一个秘密数字

这一问用 `check_batch` 代替 `check`。延迟同样是一次调用，只是现在作用在整个列表上：

- 本局所有调用中用过的 `x`，不管在哪一批，都必须互不相同，并且在 `[1, n]` 内；每次调用至少要带一个猜测。
- 第一次调用返回 `None`。
- 之后的每次调用都返回一个列表，长度和**上一次**调用传入的列表相同，按原来的顺序给出那一批里每个 `x` 和 `secret` 的比较结果，`-1`、`0`、`1` 的含义和 `check` 一样。
- 同样可以多花一次调用，取回最后一批的比较结果；`secret` 一旦确定，同样不能再调用。

`check_batch` 也由题目提供。你要实现 `find_secret_batched(n, check_batch)`：返回 `secret`，并且调用 `check_batch` 不超过 `2 * ceil(log(n, 3)) + 1` 次。

```py
def check_batch(xs: list[int]) -> list[int] | None:
    """Provided. Every x used across every call in the game must be distinct and lie in [1, n],
    and xs must be non-empty. Returns None on the first call. On every later call, returns a list
    the same length as the PREVIOUS call's xs, comparing each of those guesses to secret (same
    -1/0/1 sense as check), in the same order."""

def find_secret_batched(n: int, check_batch) -> int:
    """Returns secret, calling check_batch at most 2 * ceil(log(n, 3)) + 1 times."""
```

例如，`n = 13`、`secret = 9` 时：

```text
check_batch([4, 10]) -> None       # 还没有更早的一批可以比较
check_batch([2])     -> [-1, 1]    # 依次比较 4、10 和 secret：4 < 9，10 > 9
```

<details>
<summary>English Original</summary>

`check_batch` replaces `check` with the same one-call delay, now applied to a whole list at once:

- Every `x` used across every call in the game — in any batch — must be distinct and lie in `[1, n]`, and every call must carry at least one guess.
- The first call returns `None`.
- Every later call returns a list the same length as the **previous** call's list, holding the comparison of each of those `x`'s against `secret`, in the same order.
- The same "one more call to retrieve the last batch" allowance and the same "stop once `secret` is determined" rule apply.

For example, with `n = 13` and `secret = 9`:

```text
check_batch([4, 10]) -> None       # no earlier batch to compare yet
check_batch([2])     -> [-1, 1]    # compares 4, then 10, to secret: 4 < 9, 10 > 9
```

</details>

### Part 3 —— 多局互相独立的游戏，让总轮数最少

现在有若干局互相独立的游戏共用**同一条**通道。每局用一个游戏 id 标识，有自己的上界 `n[g]` 和自己的秘密数字 `secret[g]`。每一轮你提交一个字典：从所有 id 里选出一部分（也可以一个都不选），每个 id 映射到这一局的一个猜测。`check_round` 逐个回传**上一轮整个提交**的比较结果，不管这一轮本身包含哪些 id：

- 同一个 id 下提交过的所有猜测必须互不相同，并且在 `[1, n[g]]` 内。
- 第一轮返回 `None`。
- 之后的每一轮都返回一个字典，它的键恰好是**上一轮**提交的那些 id，每个 id 映射到那个猜测和它自己那一局秘密数字的比较结果（`-1`、`0` 或 `1`）。
- 某一局的秘密数字一旦确定，就不能再为这个 id 提交猜测。
- 现在要让总轮数（也就是调用 `check_round` 的次数）最少，而不是让猜测的总个数最少。

`check_round` 也由题目提供。你要实现 `solve_games(bounds, check_round)`：返回每一局的秘密数字；不管有多少局，调用 `check_round` 都不超过 `2 * ceil(log2(max(bounds.values()))) + 1` 次。

```py
def check_round(guesses: dict[str, int]) -> dict[str, int] | None:
    """Provided. guesses maps a subset of game ids to one guess each, guesses[g] in [1, n[g]];
    within one id, guesses must never repeat. Returns None on the first call. On every later
    call, returns a dict with exactly the keys submitted in the PREVIOUS call, each mapped to the
    -1/0/1 comparison of that guess against ITS OWN game's secret -- independent of which ids the
    CURRENT call itself contains."""

def solve_games(bounds: dict[str, int], check_round) -> dict[str, int]:
    """Returns every game's secret. Calls check_round at most
    2 * ceil(log2(max(bounds.values()))) + 1 times, regardless of how many games there are."""
```

例如，有两局游戏 `"A"`（`n = 5`、`secret = 4`）和 `"B"`（`n = 20`、`secret = 15`）时：

```text
check_round({"A": 2, "B": 8}) -> None                 # 还没有更早的一轮可以比较
check_round({})               -> {"A": -1, "B": -1}   # 回传第 1 轮猜测的比较结果，虽然这一轮没有提出新的猜测
```

<details>
<summary>English Original</summary>

There are several independent games running behind the *same* channel, each identified by a game id, each with its own bound `n[g]` and its own hidden `secret[g]`. Each round you submit a dict mapping some subset of the ids — possibly none of them — to one guess for that game; `check_round` answers by echoing back the **previous round's whole submission**, comparison by comparison — regardless of which ids the current round itself contains:

- Within one game id, every guess ever submitted for it must be distinct and lie in `[1, n[g]]`.
- The first round returns `None`.
- Every later round returns a dict with exactly the keys that were submitted in the **previous** round, each mapped to the comparison of that guess against its own game's secret.
- A game id must not be guessed again once its own secret is already determined.
- What is to be minimized now is the total number of rounds (calls to `check_round`), not the total number of individual guesses.

For example, with games `"A"` (`n = 5`, `secret = 4`) and `"B"` (`n = 20`, `secret = 15`):

```text
check_round({"A": 2, "B": 8}) -> None                 # no earlier round to compare yet
check_round({})               -> {"A": -1, "B": -1}   # echoes round 1's guesses, though this round asks nothing new
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认一点：下面的解法假设 `check`（以及它的批量版和多局版）必须严格逐个调用。如果实际系统允许同时发出多个请求，延迟就不存在了，普通的二分查找就够用。

<details>
<summary>English Original</summary>

Worth confirming first: this assumes `check` (and its batched and multi-game variants) must be called strictly one at a time. If the real system instead lets several requests fly concurrently, the delay disappears and plain binary search is enough.

</details>

### Part 1

第 $i$ 次调用的参数在这次调用返回之前就必须确定，因此每次调用时你都还不知道刚刚那次猜测的比较结果，只知道再前一次的。算法的核心不变量如下：

- **已返回的猜测一定落在 `[lo, hi]` 之外**：一次猜测的比较结果一旦返回，该猜测值本身就落到了 `[lo, hi]` 之外——猜小了，`lo` 会越过该值；猜大了，`hi` 会退到该值以下；猜中了，搜索直接结束。
- **区间内唯一可能用过的数是 `prev`**：因此 `[lo, hi]` 中唯一可能已经使用过的值，就是结果仍在路上的上一次猜测 `prev`。
- **无需维护已用集合**：每次调用直接猜当前 `[lo, hi]` 的中点；若中点恰好等于 `prev`，则改猜它右边的数 `mid + 1`。由于循环条件保证 `lo < hi`，该数一定仍在 `[1, n]` 内且从未用过。
- **及时停止，不越界调用**：每个返回结果都用来收窄 `[lo, hi]`，一旦区间缩为单点，循环立即终止，不会在 `secret` 已唯一确定后再发起调用。
- **收窄区间时必须用 `max` / `min`**：提交 `prev` 的那次调用同时带回了再前一次猜测的比较结果，因此 `[lo, hi]` 可能已经被收窄到 `prev` 之外；后续拿到 `prev` 的结果时必须用 `max` 和 `min` 更新边界，防止把区间重新撑大。

```python
def find_secret(n: int, check) -> int:
    """Returns secret, calling check at most 2 * ceil(log2(n)) + 1 times."""
    # we cut every guess out of [lo, hi] as soon as its comparison comes back,
    # so the only guess that can still sit inside [lo, hi] is prev, whose comparison is on its way
    # so we guess the midpoint, or the number right of it when the midpoint is prev
    lo, hi, prev = 1, n, None
    while lo < hi:
        x = (lo + hi) // 2
        if x == prev:
            x += 1  # lo < hi, so the midpoint is below hi and x + 1 is still in range
        r = check(x)  # warning: r compares prev with secret, not x
        if r == 0:
            return prev
        # warning: prev may already lie outside [lo, hi], so its comparison must never widen it again
        if r == -1:
            lo = max(lo, prev + 1)
        elif r == 1:
            hi = min(hi, prev - 1)
        prev = x
    return lo
```

例如 `n = 7`、`secret = 5` 时只用三次调用：

```text
check(4) -> None    # [1, 7] 的中点
check(5) -> -1      # 中点 4 就是 prev，改猜 5；返回的是 4 的比较结果：4 < 5，区间变成 [5, 7]
check(6) -> 0       # [5, 7] 的中点；返回的是 5 的比较结果：5 就是 secret
```

这些调用会自然地两两成对，在**中点探测**与**填充**（filler）两种角色之间交替：区间刚缩小时，本次调用探测新的中点；到下一次调用时，这个中点的比较结果尚未返回，区间未变、中点仍是 `prev`，于是改猜其右边的数。这第二次调用就是一次*填充调用*（filler）——它的主要作用是推进一轮以取回中点的比较结果，而且由于紧挨着中点，它自身的比较结果往往还能顺带多排除一个候选值。

每两次调用就有一个中点的结果将 `[lo, hi]` 折半，因此经过 $\lceil \log_2 n \rceil$ 次折半后最多只剩一个候选，总调用次数不超过 $2\lceil \log_2 n \rceil$。下面的验证代码直接统计了调用次数：对所有小于 400 的 $`n`$ 穷举全部秘密数字，并测试直到 $10^9$ 的 54 个规模，调用次数从未超过 $2\lceil \log_2 n \rceil$——签名中为取回最后一次结果预留的那一次额外调用始终没有用上。

<details>
<summary>English Original</summary>

Because the argument passed to call $i$ is fixed before call $i$'s own return value exists, you never know the comparison for the guess you *just* made — only for the one before it. The key fact is that a guess leaves `[lo, hi]` as soon as its comparison comes back: too small moves `lo` past it, too large moves `hi` below it, and equal ends the search. So the only value inside `[lo, hi]` that may already have been used is the previous guess `prev`, whose comparison is still on its way. Every call therefore guesses the midpoint of the current `[lo, hi]`, or the number just right of it when the midpoint is `prev`; that value always lies in `[1, n]` and has never been used, so nothing needs to remember which values were spent. Every comparison that comes back narrows the range, and the loop stops the moment `[lo, hi]` collapses to one value, so no call is made once the secret is pinned down. The call that sent `prev` also brought back the comparison before it, so `[lo, hi]` may already have moved past `prev`; narrowing uses `max` and `min` so that `prev`'s comparison never widens it again.

For example, `n = 7` and `secret = 5` take only three calls:

```text
check(4) -> None    # the midpoint of [1, 7]
check(5) -> -1      # the midpoint 4 is prev, so guess 5; the reply is about 4: 4 < 5, so [lo, hi] = [5, 7]
check(6) -> 0       # the midpoint of [5, 7]; the reply is about 5: 5 is the secret
```

The calls pair up on their own. Right after `[lo, hi]` shrinks, a call guesses the new midpoint; on the next call that midpoint's comparison has not come back yet, `[lo, hi]` is unchanged and its midpoint is `prev`, so the call guesses the number right of it. That second call is a *filler*: its job is to make the next call happen so the midpoint's comparison comes back, and because it sits right next to the midpoint, its own comparison often rules out one more candidate. Every two calls a midpoint's comparison halves `[lo, hi]`, so $\lceil \log_2 n \rceil$ halvings leave at most one candidate within $2\lceil \log_2 n \rceil$ calls. The checks below measure the count directly — every secret for every $n$ below 400, then 54 sizes up to $10^9$ — and it never exceeds $2\lceil \log_2 n \rceil$: the call the signature allows for retrieving a pending comparison is never spent.

</details>

### Part 2

一批两个猜测时，同样的做法可以直接推广：每次调用提交把 `[lo, hi]` 三等分的两个点 `lo + (hi - lo)//3` 和 `lo + 2*(hi - lo)//3`，碰到还没返回结果的猜测就往右挪开；读回它们的比较结果，就能把范围缩小到包含 `secret` 的那三分之一，而不是那一半。和 Part 1 一样，调用会两两成对：紧跟在一批新三分点后面的那次调用，看到的区间还没变，它的点只能挪到旁边，起的就是填充调用的作用。最多只剩两个候选时，一个点就足以确定答案，所以这时只提交一个点，也就是 Part 1 的二分。

有一种情况是 Part 1 没有的。每次提交两个点，`[lo, hi]` 就可能正好缩成上一批的那两个猜测：比如区间只剩三个数时，一批占掉其中两个，随后返回的结果又排除了第三个。这时区间里已经没有可猜的数，这次调用就提交区间外任意一个没用过的数，只为把那两个比较结果取回来，也就是规则允许的那次额外调用；`used` 集合就是用来找这个数的。

```python
def find_secret_batched(n: int, check_batch) -> int:
    """Returns secret, calling check_batch at most 2 * ceil(log(n, 3)) + 1 times."""
    # as in Part 1, every guess whose comparison has come back is already cut out of [lo, hi],
    # so the only used values that can still sit inside [lo, hi] are the pending guesses
    # so every call sends the two points that cut [lo, hi] into thirds, stepping off any pending guess
    lo, hi, pending, used = 1, n, [], set()

    while lo < hi:
        if hi - lo + 1 > 2:
            targets = [lo + (hi - lo) // 3, lo + 2 * (hi - lo) // 3]
        else:
            targets = [(lo + hi) // 2]  # one point already settles two candidates
        guesses = []
        for x in targets:
            while x in used:  # warning: step past pending guesses and any earlier guess in this same batch
                x += 1
            if x <= hi:
                guesses.append(x)
                used.add(x)  # dual role: blocks stepping onto pending guesses AND stops targets[1] colliding with targets[0]
        if not guesses:
            # warning: every value in [lo, hi] is pending, so any unused value just fetches their comparisons
            x = next(v for v in range(1, n + 1) if v not in used)
            guesses.append(x)
            used.add(x)
        results = check_batch(guesses)  # warning: these compare the pending guesses, not the ones just sent
        # warning: a pending guess may already lie outside [lo, hi], so its comparison must never widen it
        for x, r in zip(pending, results or []):
            if r == 0:
                return x
            if r == -1:
                lo = max(lo, x + 1)
            elif r == 1:
                hi = min(hi, x - 1)
        pending = guesses
    return lo
```

每两次调用，就有一批三分点的结果把 `[lo, hi]` 缩小到三分之一，所以 $`k = \lceil \log_3 n \rceil`$ 次之后最多只剩一个候选，调用次数最多是 $2\lceil \log_3 n \rceil$。挪开的点和只为取回结果的那次调用，都会让实际次数和这个估计有出入，所以下面的验证代码同样直接统计了调用次数，从来没有超过 $2\lceil \log_3 n \rceil$。对任何 $n$ 都有 $\lceil \log_3 n \rceil \le \lceil \log_2 n \rceil$，所以这一问从不输给 Part 1；随着 $n$ 增大，两者的差距会拉开到 $\log_2 3 \approx 1.58$ 倍。$`n = 10^9`$ 时，下面的验证代码测得 38 次调用，而 Part 1 是 58 次。

<details>
<summary>English Original</summary>

With a batch of two the same approach carries over directly: every call submits the two points that cut `[lo, hi]` into thirds, `lo + (hi - lo)//3` and `lo + 2*(hi - lo)//3`, stepping right off any guess still pending, and reading their comparisons back one call later narrows to whichever third contains `secret`, instead of whichever half. As in Part 1 the calls pair up: the call right after a fresh pair of points still sees the same `[lo, hi]`, so its points can only step aside, and it plays the filler. Once at most two candidates are left a single point already settles them, so the call sends one point — exactly Part 1's bisection.

One case has no counterpart in Part 1. With two points per call, `[lo, hi]` can shrink to exactly the two pending guesses: say three values are left, a call takes two of them, and the comparison that comes back rules out the third. Nothing inside `[lo, hi]` is left to guess, so the call sends any unused value outside it, purely to fetch those two comparisons — the extra call the rules allow — and the `used` set exists to find that value.

Every two calls a pair of third points comes back and cuts `[lo, hi]` to a third, so $k = \lceil \log_3 n \rceil$ cuts leave at most one candidate within $2\lceil \log_3 n \rceil$ calls. Points that step aside and the occasional fetch-only call make the real count drift from this estimate, so the checks below again measure it directly, and it never exceeds $2\lceil \log_3 n \rceil$. Since $\lceil \log_3 n \rceil \le \lceil \log_2 n \rceil$ for every $n$, this never loses to Part 1, and the two pull apart by the factor $\log_2 3 \approx 1.58$ as $n$ grows: at $n = 10^9$ the checks below measure 38 calls against Part 1's 58.

</details>

### Part 3

多局游戏共用一条通道时，每一局都直接照搬 Part 1 的规则，而且所有游戏在同一轮里一起走：每一轮给每个还没解出的游戏提交它自己 `[lo, hi]` 的中点，中点恰好是它上一轮的猜测时改猜右边那个数。`check_round` 不管这一轮带了哪些 id，都会把上一轮每个 id 的结果送回来，所以每一局走的每一步都和单独用 Part 1 解它时完全一样；某一局的 `[lo, hi]` 一缩成一个点，它就从字典里退出。这样总轮数正好等于各局单独用 Part 1 解时调用次数的最大值，只取决于最慢的那一局；更小的游戏都在途中顺带解决，不额外花轮数。

```python
def solve_games(bounds: dict[str, int], check_round) -> dict[str, int]:
    """Returns every game's secret. Calls check_round at most
    2 * ceil(log2(max(bounds.values()))) + 1 times, regardless of how many games there are."""
    # every game runs Part 1 in the same rounds: each unsolved game guesses its midpoint,
    # or the number right of it when the midpoint is its own pending guess
    lo = {g: 1 for g in bounds}
    hi = dict(bounds)
    prev = {}  # what each game guessed last round; those comparisons come back this round
    while True:
        guesses = {}
        for g in bounds:
            if lo[g] < hi[g]:  # warning: a solved game must not be asked again
                x = (lo[g] + hi[g]) // 2
                guesses[g] = x + 1 if x == prev.get(g) else x
        if not guesses:
            break
        results = check_round(guesses) or {}
        # warning: prev[g] may already lie outside [lo, hi], so its comparison must never widen it
        for g, r in results.items():
            if lo[g] == hi[g]:
                continue  # late echo for an already-solved game; leave its pinned answer untouched
            x = prev[g]
            if r == 0:
                lo[g] = hi[g] = x
            elif r == -1:
                lo[g] = max(lo[g], x + 1)
            else:
                hi[g] = min(hi[g], x - 1)
        prev = guesses
    return lo
```

记 $k = \lceil \log_2(\max_g n[g]) \rceil$。Part 1 单独解一局最多花 $2k$ 次调用，所以不管同时带上多少局，`solve_games` 最多也只花 $2k$ 轮。对规模为 $n$ 的一局，任何协议都不可能少于 $\lceil \log_2(n + 1) \rceil$ 轮：$`r`$ 轮之后，这一局最多只有 $r - 1$ 个比较结果返回，而 $c$ 次三路比较最多只能区分 $2^{c+1} - 1$ 个值，所以 $n \le 2^r - 1$。下面的验证代码给出了两头的具体数字：30 局游戏（$`n`$ 最大到 $10^9$）一起解只用 58 轮，而这个下界是 30 轮；逐局单独解则要 1648 次调用。

<details>
<summary>English Original</summary>

With several games sharing the channel, every game simply runs Part 1's rule, all of them in the same rounds: each round submits every still-unsolved game's own midpoint, or the number right of it when that midpoint is the game's own guess from the round before. `check_round` returns every id of the previous round whatever the current round contains, so each game takes exactly the steps Part 1 would take on it alone, and it drops out of the dict the moment its own `[lo, hi]` collapses. The number of rounds is therefore exactly the most calls Part 1 needs on any single game: it is fixed only by the slowest game, and every smaller game finishes for free along the way.

Let $k = \lceil \log_2(\max_g n[g]) \rceil$. Part 1 needs at most $2k$ calls on any one game, so `solve_games` needs at most $2k$ rounds however many games ride along. No protocol can beat $\lceil \log_2(n + 1) \rceil$ rounds on a game of size $n$: after $r$ rounds at most $r - 1$ of its comparisons have come back, and $c$ three-way comparisons separate at most $2^{c+1} - 1$ values, so $n \le 2^r - 1$. The checks below put numbers on both ends: 30 games with $n$ up to $10^9$ finish together in 58 rounds against that floor of 30, versus 1648 calls solving them one at a time.

</details>

### 追问

- 如果 `check` 可以并发调用（在收到任何回复之前就能发出多个请求），延迟就不存在了，普通的二分查找用 $\lceil \log_2 n \rceil$ 次调用就够。
- Part 2 的思路可以推广到每轮提交 $b - 1$ 个点：每返回一轮结果，`[lo, hi]` 就缩小为原来的 $1/b$。但 $`b`$ 取得太大时，瓶颈就不再是轮数，而是一批的大小本身。
- Fibonacci / 黄金比例策略原则上能让 Part 1 的调用次数接近 $1.44 \log_2 n$，做法是让每次探测按相邻两个 Fibonacci 数之比分割 `[lo, hi]`，而不是严格取中点。但要在这种延迟下把它构造出来并证明正确，比上面那个界的论证复杂得多。
- Part 3 的每一轮也可以给每一局提交 Part 2 的两个三分点，而不是一个中点。这样两种加速叠加起来，轮数大约是 $2\lceil \log_3(\max_g n[g]) \rceil$。
- 如果网络故障悄悄丢掉了一次调用，这套协议本身没有任何信号能检测到丢包；这种依赖“中点探测调用与占位/取回调用交替”的做法，需要给 `check` 额外加上序列号，或者配合超时重试机制。

<details>
<summary>English Original</summary>

- If `check` can be called concurrently (several requests in flight before any reply), the delay disappears and plain binary search suffices in $\lceil \log_2 n \rceil$ calls.
- Part 2's idea generalizes to $b - 1$ points per round, cutting `[lo, hi]` by a factor of $b$ per revealed round; push $b$ too far and the batch size itself, not the round count, becomes the bottleneck.
- A Fibonacci/golden-ratio strategy can in principle approach $1.44 \log_2 n$ calls for Part 1 by letting a probe cut `[lo, hi]` in a ratio of consecutive Fibonacci numbers instead of at the exact midpoint; constructing and proving it correct under this exact delay is considerably more involved than the bound above.
- Each of Part 3's rounds can also submit Part 2's ternary points per game instead of a single midpoint, combining both speedups into about $2\lceil \log_3(\max_g n[g]) \rceil$ rounds.
- A network failure that silently drops one call has no signal in this protocol; the two-role alternation would need a sequence number or a timeout-and-retry rule bolted onto `check`.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random
import time


def ceil_log(n, base):
    """ceil(log_base(n)) by integer arithmetic -- math.log(n, 3) can round the wrong way."""
    k, v = 0, 1
    while v < n:
        v, k = v * base, k + 1
    return k


def cmp3(x, secret):
    """The judges' three-way comparison: -1 below the secret, 0 on it, 1 above."""
    return -1 if x < secret else (1 if x > secret else 0)


def expect_rejected(call, *args):
    try:
        call(*args)
    except ValueError:
        return
    raise AssertionError("the judge accepted a call it should have rejected")


class Judge:
    """Strictly enforces Part 1's protocol against the real secret."""
    def __init__(self, n, secret):
        self.n, self.secret = n, secret
        self.used, self.pending = set(), None
        self.lo, self.hi, self.calls = 1, n, 0

    def check(self, x):
        if not (1 <= x <= self.n):
            raise ValueError(f"guess {x} out of bounds [1,{self.n}]")
        if x in self.used:
            raise ValueError(f"guess {x} repeats a previous guess")
        if self.lo == self.hi:
            raise ValueError("secret is already determined; no further guesses allowed")
        self.calls += 1
        self.used.add(x)
        result = None if self.pending is None else cmp3(self.pending, self.secret)
        if result == -1: self.lo = max(self.lo, self.pending + 1)
        elif result == 1: self.hi = min(self.hi, self.pending - 1)
        elif result == 0: self.lo = self.hi = self.pending
        self.pending = x
        return result


class BatchJudge:
    """Strictly enforces Part 2's protocol against the real secret, counting the calls that only
    fetch the last batch: every guess lies outside the candidates still left."""
    def __init__(self, n, secret):
        self.n, self.secret = n, secret
        self.used, self.pending, self.fetches = set(), None, 0
        self.lo, self.hi, self.calls = 1, n, 0

    def check_batch(self, xs):
        xs = list(xs)
        if not xs:
            raise ValueError("a batch must contain at least one guess")
        seen = set()
        for x in xs:
            if not (1 <= x <= self.n):
                raise ValueError(f"guess {x} out of bounds [1,{self.n}]")
            if x in self.used or x in seen:
                raise ValueError(f"guess {x} repeats a previous guess")
            seen.add(x)
        if self.lo == self.hi:
            raise ValueError("secret is already determined; no further guesses allowed")
        self.calls += 1
        self.fetches += all(not self.lo <= x <= self.hi for x in xs)
        self.used |= seen
        if self.pending is None:
            result = None
        else:
            result = []
            for x in self.pending:
                r = cmp3(x, self.secret)
                result.append(r)
                if r == -1: self.lo = max(self.lo, x + 1)
                elif r == 1: self.hi = min(self.hi, x - 1)
                else: self.lo = self.hi = x
        self.pending = xs
        return result


class GamesJudge:
    """Strictly enforces Part 3's protocol against the real per-game secrets."""
    def __init__(self, bounds, secrets):
        self.n, self.secret = dict(bounds), dict(secrets)
        self.used = {g: set() for g in bounds}
        self.lo = {g: 1 for g in bounds}
        self.hi = dict(bounds)
        self.pending, self.calls = None, 0

    def check_round(self, guesses):
        for g, x in guesses.items():
            if g not in self.n:
                raise ValueError(f"unknown game {g!r}")
            if not (1 <= x <= self.n[g]):
                raise ValueError(f"guess {x} out of bounds for game {g!r}")
            if x in self.used[g]:
                raise ValueError(f"guess {x} repeats a previous guess in game {g!r}")
            if self.lo[g] == self.hi[g]:
                raise ValueError(f"game {g!r} is already solved")
        self.calls += 1
        for g, x in guesses.items():
            self.used[g].add(x)
        if self.pending is None:
            result = None
        else:
            result = {}
            for g, x in self.pending.items():
                r = cmp3(x, self.secret[g])
                result[g] = r
                if r == -1: self.lo[g] = max(self.lo[g], x + 1)
                elif r == 1: self.hi[g] = min(self.hi[g], x - 1)
                else: self.lo[g] = self.hi[g] = x
        self.pending = guesses
        return result


def find_secret_linear(n, check):
    """Independent O(n) reference for Part 1: tries 1, 2, 3, ... in increasing order, never
    calling find_secret or any of its helpers."""
    if n == 1:
        return 1
    pending = 1
    check(1)
    for x in range(2, n + 1):
        r = check(x)
        if r == 0:
            return pending
        pending = x
    return n   # every one of 1..n-1 compared "less than secret", so secret must be n


t0 = time.time()

# --- the transcripts in the problem statement, replayed against the judges ---
j = Judge(7, 5)
assert [j.check(x) for x in (3, 6, 4, 7)] == [None, -1, 1, -1]
assert (j.lo, j.hi) == (5, 5)
expect_rejected(j.check, 2)          # secret is pinned down: no further call is allowed

jb = BatchJudge(13, 9)
assert jb.check_batch([4, 10]) is None and jb.check_batch([2]) == [-1, 1]

jr = GamesJudge({"A": 5, "B": 20}, {"A": 4, "B": 15})
assert jr.check_round({"A": 2, "B": 8}) is None
assert jr.check_round({}) == {"A": -1, "B": -1}

# --- Part 1: every (n, secret) for small n, then every magnitude up to 1e9 ---
slacks = set()                       # calls - 2*ceil(log2 n); 0 means the bound was reached exactly
for n in range(1, 400):
    for secret in range(1, n + 1):
        j = Judge(n, secret)
        assert find_secret(n, j.check) == secret
        slacks.add(j.calls - 2 * ceil_log(n, 2))

rng = random.Random(0)
sizes = ([10 ** e for e in range(2, 10)] + [2 ** e for e in range(7, 30)]
         + [2 ** e + 1 for e in range(7, 30)])
for n in sizes:
    for secret in [1, 2, n // 2, n // 2 + 1, n - 1, n] + [rng.randint(1, n) for _ in range(40)]:
        j = Judge(n, secret)
        assert find_secret(n, j.check) == secret
        slacks.add(j.calls - 2 * ceil_log(n, 2))
print(f"Part 1: exhaustive for n < 400, then {len(sizes)} sizes up to 1e9 -- worst case exactly "
      f"2*ceil(log2 n) calls and never more (a lucky exact hit can end {-min(slacks)} calls sooner)")
assert max(slacks) == 0          # the bound is reached, so it is tight, and never exceeded

# naive linear-scan cross-check, independent of find_secret
rng = random.Random(1)
for _ in range(400):
    n = rng.randint(1, 500)
    secret = rng.randint(1, n)
    j_fast, j_lin = Judge(n, secret), Judge(n, secret)
    fast, lin = find_secret(n, j_fast.check), find_secret_linear(n, j_lin.check)
    assert fast == secret == lin
print("Part 1: naive linear-scan cross-check agrees on 400 random cases")

# --- Part 2: same structure, base 3; the judge counts the calls that only fetch the last batch ---
n_fetch = 0
for n in range(1, 350):
    for secret in range(1, n + 1):
        j = BatchJudge(n, secret)
        assert find_secret_batched(n, j.check_batch) == secret
        assert j.calls <= 2 * ceil_log(n, 3)
        n_fetch += j.fetches > 0  # [lo, hi] shrank to the pending pair, so one call only fetched it

rng = random.Random(2)
for n in sizes:
    for secret in [1, n // 2, n] + [rng.randint(1, n) for _ in range(20)]:
        j = BatchJudge(n, secret)
        assert find_secret_batched(n, j.check_batch) == secret
        assert j.calls <= 2 * ceil_log(n, 3)
print(f"Part 2: exhaustive for n < 350 ({n_fetch} of them spent a call only fetching the last batch) plus the "
      f"same sizes up to 1e9 -- never above 2*ceil(log3 n) calls")
assert n_fetch > 5000

n, rng = 10 ** 9, random.Random(6)
worst_1, worst_3 = 0, 0
for secret in [rng.randint(1, n) for _ in range(50)]:
    j1, j3 = Judge(n, secret), BatchJudge(n, secret)
    assert find_secret(n, j1.check) == find_secret_batched(n, j3.check_batch) == secret
    worst_1, worst_3 = max(worst_1, j1.calls), max(worst_3, j3.calls)
print(f"Part 2: over 50 secrets at n = 1e9 the worst case is {worst_3} calls, Part 1's is {worst_1}")
assert worst_3 < worst_1

# --- Part 3: small multi-game batches, then many games of wildly different sizes ---
n_mixed = 0                      # batches mixing a one-round game with a thirty-round one
for seed in range(800):
    rng = random.Random(seed)
    small = seed < 500
    count = rng.randint(1, 5 if small else 60)
    bounds = {i: rng.randint(1, 10 if small else 10 ** rng.randint(0, 9)) for i in range(count)}
    secrets = {i: rng.randint(1, bounds[i]) for i in bounds}
    j = GamesJudge(bounds, secrets)
    assert solve_games(bounds, j.check_round) == secrets
    ks = [ceil_log(b, 2) for b in bounds.values()]
    assert j.calls <= 2 * max(ks)
    n_mixed += max(ks) - min(ks) >= 10
print(f"Part 3: 800 batches up to 60 games, n<=1e9 -- rounds never above 2*ceil(log2 max n) "
      f"({n_mixed} batches mixed games differing by 10 or more halvings)")
assert n_mixed > 200

# quantify the pipelining benefit against solving the same games one at a time
rng = random.Random(5)
bounds = {i: rng.randint(500_000_000, 10**9) for i in range(30)}
secrets = {i: rng.randint(1, bounds[i]) for i in range(30)}
jg = GamesJudge(bounds, secrets)
assert solve_games(bounds, jg.check_round) == secrets
separate = 0
for i in bounds:
    ji = Judge(bounds[i], secrets[i])
    assert find_secret(bounds[i], ji.check) == secrets[i]
    separate += ji.calls
print(f"Part 3: 30 games, n up to 1e9 -- together {jg.calls} rounds against a floor of "
      f"{ceil_log(max(bounds.values()) + 1, 2)} for any protocol, one at a time {separate} calls")
assert jg.calls * 10 < separate

# --- negative paths: the judges reject every protocol violation ---
j = Judge(10, 6)
j.check(5)
expect_rejected(j.check, 5)                         # a repeated guess
expect_rejected(Judge(10, 6).check, 11)             # outside [1, n]
expect_rejected(Judge(1, 1).check, 1)               # n == 1: determined before any call

jb = BatchJudge(10, 6)
jb.check_batch([3, 7])
expect_rejected(jb.check_batch, [3])                # a repeat in a later batch
expect_rejected(jb.check_batch, [8, 8])             # a repeat inside one batch
expect_rejected(jb.check_batch, [])                 # every call carries at least one guess

jr = GamesJudge({"A": 10, "B": 20}, {"A": 5, "B": 15})
jr.check_round({"A": 5, "B": 10})
expect_rejected(jr.check_round, {"A": 5})
expect_rejected(jr.check_round, {"B": 25})
print("negative paths: repeat / out-of-bounds / empty batch / already-determined all rejected")

print("total elapsed", round(time.time() - t0, 2), "s")
```

</details>

</details>
