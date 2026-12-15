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

**难点**：一次调用的参数在这次调用的返回值出现之前就已经定下，所以返回值 `r` 说的总是上一次的猜测 `prev`：你永远不知道刚刚那次猜测的比较结果，只知道再前一次的。

**哪些值还没用过**：一次猜测的比较结果一旦返回，它就离开了 `[lo, hi]`：猜小了，`lo` 移到它右边；猜大了，`hi` 移到它左边；猜中了，搜索直接结束。`[lo, hi]` 只会缩小，所以这个猜测再也回不到区间里。因此 `[lo, hi]` 里唯一可能已经用过的值就是比较结果还在路上的 `prev`，不需要记录哪些值已经用过。

**选 `x`**：每次调用猜中点 `(lo + hi) // 2`；中点恰好是 `prev` 时，改猜它右边的数。这个数同样没用过：循环只在 `lo < hi` 时继续，所以中点小于 `hi`，它右边的数仍在 `[lo, hi]` 里；而且它不是 `prev`，因为 `prev` 就是中点。

**读返回值**：`r == 0` 说明 `prev` 就是秘密数字。否则 `r` 把 `lo` 或 `hi` 移过 `prev`，但要通过 `max` 和 `min`：发出 `prev` 的那次调用同时带回了再前一次猜测的比较结果，`[lo, hi]` 可能已经越过了 `prev`，这时 `prev` 的比较结果不能把区间重新撑大。以 `n = 7`、`secret = 2` 为例，第二次调用的返回值说中点 4 太大，于是 `hi = 3`；这次调用发出的 5 还在路上，它的返回值 `1` 会把 `hi` 设成 4，`min` 让 `hi` 保持 3。

**停止**：`[lo, hi]` 只剩一个值时循环立即结束，这个值一定就是秘密数字，所以秘密数字确定之后不会再发起调用。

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

**中点与填充**：调用会自然地两两成对：每个奇数次调用猜 `[lo, hi]` 的中点，每个偶数次调用猜刚发出的那个中点右边的数，称为*填充*（filler）。填充的作用是推动下一次调用发生，好让中点的比较结果返回；它紧挨着中点，所以它自己的比较结果往往还能顺带多排除一个候选值。

**为什么会成对**：偶数次调用时，中点的比较结果还没有返回。奇数次调用自己的返回值说的是上一个填充，它等于上一个中点加一：上一个中点的比较结果回来之后，这个填充要么就是 `lo`，要么在 `hi` 之上，所以它的返回值最多去掉 `lo` 这一个值。于是 `[lo, hi]` 的中点仍是 `prev` 或它右边的数，无论哪种情况，偶数次调用猜的都是这个数。只有最后一次调用可能打破这个规律：中点恰好是 `prev` 的奇数次调用会往右挪一位，而它带回的结果就结束了搜索。

**调用次数**：中点的比较结果在填充那次调用时返回，把 `[lo, hi]` 折半：如果发出中点时 `[lo, hi]` 有 `s` 个值，留下的那一侧最多有 $`\lfloor s/2 \rfloor`$ 个值。所以 $`2j`$ 次调用之后最多剩 $`\lfloor n/2^j \rfloor`$ 个值；取 $`k = \lceil \log_2 n \rceil`$，使 $`2^k \ge n`$，那么 $`2k`$ 次调用之后最多只剩一个。下面的验证代码直接统计了调用次数：对所有小于 400 的 $`n`$ 穷举全部秘密数字，再测试直到 $`10^9`$ 的 54 个规模。调用次数能达到 $`2\lceil \log_2 n \rceil`$，但从不超过它，签名里为取回最后一次比较结果预留的那次额外调用始终用不上。

<details>
<summary>English Original</summary>

**The difficulty.** The argument of a call is fixed before that call's reply exists, so the reply `r` is always
about the previous guess `prev`: you never know the comparison for the guess you *just* made, only for the one
before it.

**Which values are still free.** A guess leaves `[lo, hi]` as soon as its comparison comes back: too small moves
`lo` past it, too large moves `hi` below it, and equal ends the search. Since `[lo, hi]` only shrinks, the guess
never gets back in. So the only value inside `[lo, hi]` that may already have been used is `prev`, whose comparison
is still on its way, and nothing needs to remember which values were spent.

**Choosing `x`.** Every call guesses the midpoint `(lo + hi) // 2`, or the number right of it when the midpoint is
`prev`. That number is free too: the loop runs only while `lo < hi`, so the midpoint is below `hi` and the number
right of it still lies in `[lo, hi]`, and it is not `prev`, which is the midpoint.

**Reading the reply.** If `r == 0`, `prev` is the secret. Otherwise `r` moves `lo` or `hi` past `prev`, through
`max` and `min`: the call that sent `prev` also brought back the comparison of the guess before it, so `[lo, hi]`
may already have moved past `prev`, and `prev`'s comparison must not widen it again. With `n = 7` and `secret = 2`,
the reply to the second call says that the midpoint 4 is too large and sets `hi = 3`, while the 5 sent on that call
is still pending; its reply `1` would set `hi = 4`, and `min` keeps 3.

**Stopping.** The loop stops as soon as `[lo, hi]` holds a single value, which must be the secret, so no call is
made once the secret is pinned down.

For example, `n = 7` and `secret = 5` take only three calls:

```text
check(4) -> None    # the midpoint of [1, 7]
check(5) -> -1      # the midpoint 4 is prev, so guess 5; the reply is about 4: 4 < 5, so [lo, hi] = [5, 7]
check(6) -> 0       # the midpoint of [5, 7]; the reply is about 5: 5 is the secret
```

**Midpoints and fillers.** The calls pair up on their own: every odd call guesses the midpoint of `[lo, hi]`, and
every even call guesses the number right of the midpoint just sent, a *filler*. The filler's job is to make the
next call happen, so that the midpoint's comparison comes back; because it sits right next to the midpoint, its
own comparison often rules out one more candidate.

**Why they pair up.** On an even call the midpoint's comparison has not come back yet. The odd call's own reply
was about the previous filler, which is the previous midpoint plus one: once the previous midpoint's comparison is
in, that filler is `lo` or lies above `hi`, so its reply can at most remove `lo`. The midpoint of `[lo, hi]` is
then still `prev` or the number right of it, and either way the even call guesses that number. Only the very last
call can break the pattern: an odd call whose midpoint is `prev` steps right, and the reply it brings back ends
the search.

**Counting the calls.** The midpoint's comparison comes back on the filler call and halves `[lo, hi]`: if
`[lo, hi]` held `s` values when the midpoint went out, the side that survives holds at most $\lfloor s/2 \rfloor$.
So after $2j$ calls at most $\lfloor n/2^j \rfloor$ values are left, and with $k = \lceil \log_2 n \rceil$, so
that $2^k \ge n$, at most one is left after $2k$ calls. The checks below measure the count directly — every secret
for every $n$ below 400, then 54 sizes up to $10^9$ — and it reaches $2\lceil \log_2 n \rceil$ but never exceeds
it: the call the signature allows for retrieving a pending comparison is never spent.

</details>

### Part 2

**用三等分代替二分**：一批可以放两个猜测，所以每次调用瞄准把 `[lo, hi]` 三等分的两个点 `lo + (hi - lo) // 3` 和 `lo + 2 * (hi - lo) // 3`。它们的比较结果在下一次调用时返回，读法和 Part 1 一样：每个结果通过 `max` 和 `min` 把 `lo` 或 `hi` 移过对应的猜测，结果为 `0` 时直接返回那个猜测。两个结果合起来只留下包含 `secret` 的那三分之一，而不是一半。最多只剩两个候选时，一个点就足以确定答案，所以这时只瞄准中点，也就是 Part 1 的二分。

**挪开**：和 Part 1 一样，比较结果已经返回的猜测都已离开 `[lo, hi]`，所以在 `[lo, hi]` 里，目标点只可能碰上还在路上的猜测，或者同一批里的第一个点。代码让目标点往右挪，跳过 `used` 里的所有值，并且每选定一个点就立刻把它加进 `used`，这样第二个点不会和第一个点重复；挪过 `hi` 的点直接丢弃。和 Part 1 一样，调用大多两两成对：紧跟在一批新三分点后面的那次调用，看到的 `[lo, hi]` 几乎没变，它的目标点落在还在路上的点上或紧挨着它们，于是这次调用起的是填充的作用。

**只取结果的调用**：有一种情况是 Part 1 没有的：`[lo, hi]` 可能正好缩成还在路上的那两个猜测。这时每个目标点都会挪过 `hi`，区间里已经没有可猜的数，于是这次调用提交不在 `used` 里的最小值（它在 `[lo, hi]` 之外），只为取回那两个比较结果，也就是规则允许的那次额外调用。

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

题目的例子 `n = 13`、`secret = 9` 两次调用就结束；`n = 5`、`secret = 4` 则需要一次只取结果的调用：

```text
n = 13，secret = 9：
check_batch([5, 9])   -> None       # [1, 13] 的两个三分点
check_batch([6, 10])  -> [-1, 0]    # 5 和 9 还在路上，往右挪；返回值说 5 < 9，9 就是秘密数字

n = 5，secret = 4：
check_batch([2, 3])   -> None       # [1, 5] 的两个三分点
check_batch([4, 5])   -> [-1, -1]   # 2 跳过 3 挪到 4，3 跳过 4 挪到 5；2 < 4、3 < 4，区间变成 [4, 5]
check_batch([1])      -> [0, 1]     # 4 和 5 都还在路上，1 只为取回它们的结果：4 就是秘密数字
```

**调用次数**：每两次调用就有一对三分点的结果返回，把 `[lo, hi]` 缩到大约三分之一，所以 $`k = \lceil \log_3 n \rceil`$ 次之后最多只剩一个候选，调用次数最多是 $`2\lceil \log_3 n \rceil`$。挪开的点和偶尔出现的只取结果的调用，都会让实际次数和这个估计有出入，所以下面的验证代码同样直接统计了调用次数，从来没有超过 $`2\lceil \log_3 n \rceil`$。对任何 $`n`$ 都有 $`\lceil \log_3 n \rceil \le \lceil \log_2 n \rceil`$，所以这个上界从不比 Part 1 的差；随着 $`n`$ 增大，两者的差距会拉开到 $`\log_2 3 \approx 1.58`$ 倍。$`n = 10^9`$ 时，下面的验证代码测得最坏 38 次调用，而 Part 1 是 58 次。

<details>
<summary>English Original</summary>

**Thirds instead of halves.** With two guesses per call, each call targets the two points that cut `[lo, hi]` into
thirds, `lo + (hi - lo) // 3` and `lo + 2 * (hi - lo) // 3`. Their comparisons come back one call later and are
read as in Part 1: each moves `lo` or `hi` past its guess through `max` and `min`, and a `0` returns that guess.
Together they leave only the third that contains `secret`, instead of a half. Once at most two candidates are
left, a single point already settles them, so the call targets only the midpoint: exactly Part 1's bisection.

**Stepping aside.** As in Part 1, every guess whose comparison has come back has left `[lo, hi]`, so inside
`[lo, hi]` a target can only meet a pending guess or the first point of its own batch. The code steps it right past
every value in `used`, and adds each point to `used` as soon as it is chosen, so that the second point cannot
repeat the first; a point that steps past `hi` is dropped. As in Part 1 the calls mostly pair up: the call right
after a fresh pair still sees nearly the same `[lo, hi]`, so its targets fall on the pending points or right next
to them, and it plays the filler.

**A call that only fetches.** One case has no counterpart in Part 1: `[lo, hi]` can shrink to exactly the two
pending guesses. Then every target steps past `hi` and nothing is left to guess, so the call sends the smallest
value not in `used`, which lies outside `[lo, hi]`, purely to fetch the two pending comparisons: the extra call
the rules allow.

The statement's example, `n = 13` and `secret = 9`, ends after two calls; `n = 5` and `secret = 4` needs the
fetch-only call:

```text
n = 13, secret = 9:
check_batch([5, 9])   -> None       # the thirds of [1, 13]
check_batch([6, 10])  -> [-1, 0]    # 5 and 9 are pending: step right; the reply says 5 < 9 and 9 is the secret

n = 5, secret = 4:
check_batch([2, 3])   -> None       # the thirds of [1, 5]
check_batch([4, 5])   -> [-1, -1]   # 2 steps past 3 to 4, 3 steps past 4 to 5; 2 < 4 and 3 < 4 leave [4, 5]
check_batch([1])      -> [0, 1]     # 4 and 5 are pending, so 1 only fetches their comparisons: 4 is the secret
```

**Counting the calls.** Every two calls a pair of third points comes back and cuts `[lo, hi]` to about a third,
so $k = \lceil \log_3 n \rceil$ cuts leave at most one candidate within $2\lceil \log_3 n \rceil$ calls. Points
that step aside and the occasional fetch-only call make the real count drift from this estimate, so the checks
below again measure it directly, and it never exceeds $2\lceil \log_3 n \rceil$. Since
$\lceil \log_3 n \rceil \le \lceil \log_2 n \rceil$ for every $n$, this bound is never worse than Part 1's, and
the two pull apart by the factor $\log_2 3 \approx 1.58$ as $n$ grows: at $n = 10^9$ the checks below measure a
worst case of 38 calls against Part 1's 58.

</details>

### Part 3

**所有游戏在同一轮里一起走**：每一局都照搬 Part 1 的规则：每一轮给每个还没解出的游戏提交它自己的中点；中点恰好是它上一轮的猜测 `prev[g]` 时，改猜右边那个数。`check_round` 不管这一轮带了哪些 id，都会把上一轮每个 id 的结果送回来，所以每一局走的每一步都和单独用 Part 1 解它时完全一样；某一局的 `[lo, hi]` 一缩成一个点，它就从字典里退出。这样总轮数正好等于各局单独用 Part 1 解时调用次数的最大值，只取决于最慢的那一局；更小的游戏都在途中顺带解决，不额外花轮数。

**迟到的回声**：某一局在某一轮的返回值里被解出时，这一轮本身也带着它的一个猜测；只要还有别的游戏让轮次继续，这个猜测的比较结果会在下一轮返回，称为*迟到的回声*（late echo）。代码直接跳过它，因为这一局的 `lo` 和 `hi` 已经是答案了。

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

题目的例子，游戏 `"A"`（`n = 5`、`secret = 4`）和 `"B"`（`n = 20`、`secret = 15`）：

```text
check_round({"A": 3, "B": 10}) -> None                 # [1, 5] 和 [1, 20] 的中点
check_round({"A": 4, "B": 11}) -> {"A": -1, "B": -1}   # 中点都是 prev，往右挪；现在 A 在 [4, 5]，B 在 [11, 20]
check_round({"A": 5, "B": 15}) -> {"A": 0, "B": -1}    # A 的中点 4 是 prev，改猜 5；A = 4，B 在 [12, 20]
check_round({"B": 16})         -> {"A": 1, "B": 0}     # A 已退出；"A": 1 是 5 的迟到回声；B = 15
```

**轮数**：记 $`k = \lceil \log_2(\max_g n[g]) \rceil`$。Part 1 单独解一局最多花 $`2k`$ 次调用，所以不管同时带上多少局，`solve_games` 最多也只花 $`2k`$ 轮。对规模为 $`n`$ 的一局，任何协议都不可能少于 $`\lceil \log_2(n + 1) \rceil`$ 轮：第一轮什么也不返回，所以 $`r`$ 轮之后这一局最多只有 $`r - 1`$ 个比较结果返回。一次比较把候选分成被比较的那个值和它的两侧，所以 $`c`$ 次比较最多区分 $`f(c) = 2f(c - 1) + 1 = 2^{c+1} - 1`$ 个值，其中 $`f(0) = 1`$；于是 $`n \le 2^r - 1`$。下面的验证代码给出了两头的具体数字：30 局游戏（$`n`$ 最大到 $`10^9`$）一起解只用 58 轮，而这个下界是 30 轮；逐局单独解则要 1648 次调用。

<details>
<summary>English Original</summary>

**All games in the same rounds.** Every game runs Part 1's rule: each round submits, for every still-unsolved
game, its own midpoint, or the number right of it when that midpoint is the game's own guess from the round
before, `prev[g]`. `check_round` returns every id of the previous round whatever the current round contains, so
each game takes exactly the steps Part 1 would take on it alone, and it drops out of the dict the moment its own
`[lo, hi]` collapses. The number of rounds is therefore exactly the most calls Part 1 needs on any single game: it
is fixed only by the slowest game, and every smaller game finishes for free along the way.

**Late echoes.** The round whose reply solves a game also carried a guess for that game, so if other games keep
the rounds going, that guess's comparison still comes back one round later, a *late echo*. The code skips it,
since the game's `lo` and `hi` already hold the answer.

The statement's example, games `"A"` (`n = 5`, `secret = 4`) and `"B"` (`n = 20`, `secret = 15`):

```text
check_round({"A": 3, "B": 10}) -> None                 # the midpoints of [1, 5] and [1, 20]
check_round({"A": 4, "B": 11}) -> {"A": -1, "B": -1}   # step right off prev; now A in [4, 5], B in [11, 20]
check_round({"A": 5, "B": 15}) -> {"A": 0, "B": -1}    # A's midpoint 4 is prev, so 5; A = 4, B in [12, 20]
check_round({"B": 16})         -> {"A": 1, "B": 0}     # A has dropped out; "A": 1 is the late echo of 5; B = 15
```

**Counting the rounds.** Let $k = \lceil \log_2(\max_g n[g]) \rceil$. Part 1 needs at most $2k$ calls on any one
game, so `solve_games` needs at most $2k$ rounds however many games ride along. No protocol can beat
$\lceil \log_2(n + 1) \rceil$ rounds on a game of size $n$: the first round returns nothing, so after $r$ rounds at
most $r - 1$ of its comparisons have come back. A comparison splits the candidates into the value compared and
the two sides of it, so $c$ comparisons separate at most $f(c) = 2f(c - 1) + 1 = 2^{c+1} - 1$ values, with
$f(0) = 1$; hence $n \le 2^r - 1$. The checks below put numbers on both ends: 30 games with $n$ up to $10^9$
finish together in 58 rounds against that floor of 30, versus 1648 calls solving them one at a time.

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
