# 流式熵计算

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程（含数学推导）· NumPy | ★★★★☆ | 中等 | RS · RE · MLE | numerical-stability, softmax, streaming | 4 个部分 / 60 分钟 |
<!-- meta:end -->

## 题目

`logits` 是形状为 `(N,)` 的一维浮点数组，每个元素都是有限值，$`N \ge 1`$。用 $x$ 表示 `logits`，并记 $p = \mathrm{softmax}(x)$：

```math
p_i = \frac{e^{x_i}}{\sum_{k=0}^{N-1} e^{x_k}}, \qquad i = 0, \dots, N-1,
```

$p$ 的*香农熵*（Shannon entropy）定义为 $H(p) = -\sum_i p_i \log p_i$，全文的 $\log$ 都是自然对数。每个 $p_i \in (0, 1]$，所以 $H(p) \ge 0$。下面每个部分都返回这个非负值，而不是原始的和 $\sum_i p_i \log p_i$（这个和 $\le 0$）。用 NumPy 完成下面四个部分。

<details>
<summary>English Original</summary>

`logits` is a one-dimensional float array of shape `(N,)`, and every entry is finite; $N \ge 1$. Let
$x$ denote `logits` and $p = \mathrm{softmax}(x)$,

$$p_i = \frac{e^{x_i}}{\sum\_{k=0}^{N-1} e^{x_k}}, \qquad i = 0, \dots, N-1,$$

and let $H(p) = -\sum_i p_i \log p_i$ be the *Shannon entropy* of $p$, with $\log$ the natural
logarithm throughout.
Every $p_i \in (0, 1]$, so $H(p) \ge 0$, and every part below returns this non-negative value (not the
raw sum $\sum_i p_i \log p_i$, which is $\le 0$). Implement the following four parts in NumPy.

</details>

### Part 1 —— 直接计算熵

`softmax_entropy(logits)` 按定义直接计算并返回 $H(p)$：取指数、归一化、求和。

```py
def softmax_entropy(logits: np.ndarray) -> float:
    """logits: shape (N,) float array, N >= 1, every entry finite. Returns H(softmax(logits))."""
```

`logits = [0.5, 2.5, -1.0]` 时，函数返回约 `0.4761`。

<details>
<summary>English Original</summary>

Compute $H(p)$ straight from the definition: exponentiate, normalize, sum.

For `logits = [0.5, 2.5, -1.0]` the function returns approximately `0.4761`.

</details>

### Part 2 —— 数值稳定的熵

有些输入会让 Part 1 无法使用：

```py
softmax_entropy(np.array([1000.0, 1002.0, 998.0]))
# nan
```

实现 `softmax_entropy_stable(logits)`，需满足以下要求：

- **一致性与数值稳定性**：只要 Part 1 不失败，结果就要与 Part 1 一致（允许浮点舍入误差）；对任意有限输入均需返回有限且正确的值，包括上面这个输入（结果约为 `0.4411`）。
- **(a) 取指数前先平移**：调用 `np.exp` 之前先减去最大的 logit $m = \max_k x_k$。
- **(b) 使用平移/中心化形式（centered form）**：按 $(x_i - m) - \log \sum_k e^{x_k - m}$ 计算 $\log p_i$，而不是按 $\log\bigl(e^{x_i} / \sum_k e^{x_k}\bigr)$ 计算。

```py
def softmax_entropy_stable(logits: np.ndarray) -> float:
    """Same contract as softmax_entropy, correct and finite for every finite input."""
```

<details>
<summary>English Original</summary>

On some inputs Part 1 is unusable: `softmax_entropy(np.array([1000.0, 1002.0, 998.0]))` returns `nan`.

Implement `softmax_entropy_stable(logits)`, which must return the same value as Part 1 up to
floating-point rounding whenever Part 1 does not fail, and a finite, correct value on every finite
input, including the one above (approximately `0.4411`). The implementation must (a) subtract the
maximum logit before calling `np.exp`, and (b) compute $\log p_i$ in the centered form
$(x_i - m) - \log \sum_k e^{x_k - m}$, where $m = \max_k x_k$, rather than as
$\log\bigl(e^{x_i} / \sum_k e^{x_k}\bigr)$.

</details>

### Part 3 —— 固定大小的分块计算熵，额外空间 O(1)

这里的“额外空间 O(1)”是指：代码不能分配任何大小依赖于 $N$ 的数组，尤其不能有长度为 $N$ 的概率向量。把 `logits` 切成连续的块，每块大小固定为 `block_size`（例如 `2`；它不必整除 $N$，所以最后一块可能更短），块与块之间只保留固定数量的累计标量。整个数组随时可用，可以读不止一遍。

`softmax_entropy_blockwise(logits, block_size)` 的要求和 `softmax_entropy_stable` 相同：对任何有限输入，都返回有限且正确的 $H(p)$。不同的是，`block_size` 固定时，它只能使用 O(1) 的额外空间。

```py
def softmax_entropy_blockwise(logits: np.ndarray, block_size: int = 2) -> float:
    """Same contract as softmax_entropy_stable, using O(1) extra space for a fixed block_size."""
```

`logits = [1.5, -2.0, 4.0, -0.5, 3.0]`、`block_size = 2` 时，三个块依次是 `[1.5, -2.0]`、`[4.0, -0.5]`、`[3.0]`，函数返回约 `0.8168`。

<details>
<summary>English Original</summary>

*O(1) extra space* here means the code must not allocate any array whose size depends on $N$ — in
particular, no length-$`N`$ vector of probabilities. Split `logits` into consecutive slices of a fixed
`block_size` (e.g. `2`, which need not divide $N$, so the last slice may be shorter), and keep only a
fixed number of running scalars between slices. The whole array is available and may be read more than
once.

For `logits = [1.5, -2.0, 4.0, -0.5, 3.0]` and `block_size = 2`, the three slices are `[1.5, -2.0]`,
`[4.0, -0.5]`, `[3.0]`, and the function returns approximately `0.8168`.

</details>

### Part 4 —— 单遍在线计算熵

现在 `logits` 不再是一整个数组，而是按顺序逐块到达的数据流（例如来自一个生成器）。请实现 `softmax_entropy_online(blocks)`，满足以下要求：

- **单遍读取**：每块只能读一次——下一块到来之后，无法再回头读取之前的块。
- **输入形式**：`blocks` 是一个可迭代对象，按顺序给出 logits 切成的各块，每块都是长度任意的一维浮点数组。
- **空间与结果**：同样只能使用 $O(1)$ 额外空间，只遍历 `blocks` 一遍，返回所有块拼接后的熵（与对拼接数组调用 `softmax_entropy_stable` 相同）。

```py
def softmax_entropy_online(blocks) -> float:
    """blocks: an iterable of 1-D float arrays, the logits split into chunks of any length, consumed
    once, in order. Returns the same value as softmax_entropy_stable on their concatenation."""
```

如果 Part 3 例子里的三个块依次到来，函数同样返回约 `0.8168`。

<details>
<summary>English Original</summary>

Now `logits` is not one array but a sequence of chunks that arrive one at a time, for example from a
generator, and each chunk can be read once only: an earlier chunk cannot be revisited once the next one
has arrived. Implement `softmax_entropy_online(blocks)`, again with O(1) extra space, that consumes
`blocks` once and returns the entropy of the concatenation of all chunks.

With the same three slices as the Part 3 example, arriving one at a time, the function again returns
approximately `0.8168`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

值得和面试官确认两点：

- **累加精度**：不论输入本身是什么 dtype，累加是否都必须使用 `float64`（下文按此假设实现；使用 `float32` 会影响重缩放的精度，见最后一条追问）。
- **分块长度**：`block_size` 在整次调用中是否固定不变，还是可以每块不同（下文 Part 4 的写法对两种情况均适用）。

<details>
<summary>English Original</summary>

Worth confirming with the interviewer: whether accumulation must stay in `float64` regardless of the
input's own dtype (assumed below — `float32` changes the rescale precision, see the last follow-up),
and whether `block_size` is fixed for a whole call or may change from chunk to chunk (Part 4 below
handles both).

</details>

### Part 1

直接按定义计算：取指数、归一化，再返回 $-\sum_i p_i \log p_i$。logits 不大时结果正确（例子得到 0.4761），但有两种情况会出错，代码里的警告注释也指出了：

- **上溢**：`np.exp(1000.0)` 是 `inf`（指数超过约 709.8 都会上溢），所以对 `[1000.0, 1002.0, 998.0]`，`exp_x` 的每一项都是 `inf`，`p = inf / inf` 得到 `nan`。
- **下溢**：对 `[0.0, -800.0, -900.0]`，不会上溢，但 $e^{-800}$ 下溢成恰好 `0.0`（指数低于约 $-745$ 都会这样），于是 $p = (1, 0, 0)$，`np.log(0.0)` 是 `-inf`，`0.0 * -inf` 这一项是 `nan`，而不是它的极限 0。

```python
import numpy as np


def softmax_entropy(logits: np.ndarray) -> float:
    """logits: shape (N,) float array, N >= 1, every entry finite. Returns H(softmax(logits))."""
    # H = -sum(p * log(p)), with p = exp(x) / sum(exp(x))
    x = logits.astype(np.float64)  # (N,), for precision
    # warning: np.exp(1000.0) is inf, with a RuntimeWarning "overflow encountered in exp"
    exp_x = np.exp(x)  # (N,)
    # warning: once exp_x holds an inf, p is inf / inf = nan ("invalid value encountered in divide")
    p = exp_x / np.sum(exp_x)  # (N,)
    # warning: even without overflow, a p_i that underflows to exactly 0.0 makes log(p_i) = -inf
    # ("divide by zero encountered in log"), and 0.0 * -inf is nan too ("invalid value encountered in multiply")
    return -np.sum(p * np.log(p))
```

<details>
<summary>English Original</summary>

Straight from the definition: exponentiate, normalize, and return $-\sum_i p_i \log p_i$. This is correct for
moderate logits (the example gives 0.4761) but breaks in two ways, as the warnings in the code say:

- **Overflow.** `np.exp(1000.0)` is `inf` (every exponent above about 709.8 overflows), so for
  `[1000.0, 1002.0, 998.0]` every entry of `exp_x` is `inf` and `p = inf / inf` is `nan`.
- **Underflow.** For `[0.0, -800.0, -900.0]` nothing overflows, but $e^{-800}$ underflows to exactly `0.0`
  (every exponent below about $-745$ does), so $p = (1, 0, 0)$, `np.log(0.0)` is `-inf`, and the term
  `0.0 * -inf` is `nan` instead of its limit 0.

</details>

### Part 2

**把最大值提出来**：记 $Z = \sum_k e^{x_k}$，则 $p_i = e^{x_i}/Z$，$`\log p_i = x_i - \log Z`$。把最大的指数 $m = \max_k x_k$ 提出来：由 $e^{x_i} = e^m e^{x_i - m}$ 得

$$Z = e^m s, \qquad \log Z = m + \log s, \qquad s = \sum_k e^{x_k - m}.$$

每个指数 $x_k - m$ 都 $\le 0$，取到最大值的那个 $k$ 对应的指数正好是 $0$。所以 $s$ 的每一项都在 $(0, 1]$ 内，并且 $1 \le s \le N$：不管 $x$ 的值有多大、分布有多散，这个和都不会溢出，也不会变成零。这就是要先减去 $m$ 再取指数的原因。

**从不对概率取对数**：把 $\log p_i$ 写成 $(x_i - m) - \log s$，就从不需要对概率调用 `log`：它只对 $s$ 取对数，而 $s$ 总是有限且 $\ge 1$。先算出 $p_i$ 再对它调用 `np.log` 则不然：如果 $x_i - m$ 是绝对值很大的负数，那么 $p_i = e^{x_i - m}/s$ 可能恰好下溢成 `0.0`，而 `np.log(0.0)` 是 `-inf`，与 Part 1 的失败相同。代码仍然只调用一次 `exp_shifted = np.exp(shifted)`，并把结果同时用于 `s` 和 `p`。`p` 里下溢成 `0.0` 的项乘上的是 `log_p` 里的有限值，而 `0.0` 乘有限数等于 `0.0`；这也正是正确的贡献，因为 $p \to 0$ 时 $p \log p \to 0$。用题目的输入走一遍：

```text
x             [1000, 1002, 998]                   m = 1002
shifted       [-2, 0, -4]
exp_shifted   [0.135335, 1, 0.018316]             s = 1.153651，log s = 0.142932
log_p         [-2.142932, -0.142932, -4.142932]   shifted - log s
p             [0.117310, 0.866813, 0.015876]      exp_shifted / s
H = -sum(p * log_p) = 0.251388 + 0.123895 + 0.065774 = 0.4411
```

```python
def softmax_entropy_stable(logits: np.ndarray) -> float:
    """Same contract as softmax_entropy, correct and finite for every finite input."""
    # with Z = sum_k exp(x_k): p_i = exp(x_i) / Z and log(p_i) = x_i - log(Z)
    # we factor out m = max(x), since exp(x_k) = exp(m) * exp(x_k - m):
    #   Z = exp(m) * s, with s = sum_k exp(x_k - m)
    #   log(Z) = m + log(s)                         (the log-sum-exp trick)
    # every x_k - m <= 0, and it is 0 at the max, so each exp(x_k - m) is in (0, 1] and s is in [1, N]:
    # s can neither overflow nor reach 0, so log(s) is always finite
    # p_i = exp(x_i - m) / s                        (exp(m) cancels)
    # log(p_i) = x_i - log(Z) = (x_i - m) - log(s), a log of s and never a log of a probability
    # a p_i that underflows to 0.0 then adds 0.0 * finite = 0.0, the limit of p * log(p) as p -> 0
    x = logits.astype(np.float64)  # (N,)
    shifted = x - np.max(x)  # (N,), warning: shifted <= 0 everywhere, so np.exp below never overflows
    exp_shifted = np.exp(shifted)  # (N,), compute exp once and reuse for both s and p
    s = np.sum(exp_shifted)
    p = exp_shifted / s  # (N,), may underflow to 0.0 for very negative shifted, which is safe below
    log_p = shifted - np.log(s)  # (N,), warning: never calls log on p, so log_p stays finite
    return float(-np.sum(p * log_p))  # 0.0 * finite = 0.0, never 0.0 * -inf = nan
```

<details>
<summary>English Original</summary>

**Factoring out the maximum.** Write $Z = \sum_k e^{x_k}$, so $p_i = e^{x_i}/Z$ and $\log p_i = x_i - \log Z$.
Factor out the largest exponent $m = \max_k x_k$: since $e^{x_i} = e^m e^{x_i - m}$,

$$Z = e^m s, \qquad \log Z = m + \log s, \qquad s = \sum_k e^{x_k - m}.$$

Every exponent $x_k - m$ is $\le 0$, and the one at the maximizing $k$ is exactly $0$, so every term of $s$
lies in $(0, 1]$ and $1 \le s \le N$: the sum can never overflow and never vanish, no matter how large or
spread out $x$ is. That is the reason for subtracting $m$ before exponentiating.

**Never the log of a probability.** Writing $\log p_i$ as $(x_i - m) - \log s$ never calls `log` on a
probability; it only takes the log of $s$, which is always finite and $\ge 1$. Computing $p_i$ first and
calling `np.log` on it is different: $p_i = e^{x_i - m}/s$ can underflow to exactly `0.0` when $x_i - m$ is
very negative, and `np.log(0.0)` is `-inf`, the same failure as in Part 1. The code still computes
`exp_shifted = np.exp(shifted)` once and reuses it for both `s` and `p`. An entry of `p` that underflows to
`0.0` then meets a finite entry of `log_p`, and `0.0` times a finite number is `0.0`, which is also the right
contribution, since $p \log p \to 0$ as $p \to 0$. On the statement's input:

```text
x             [1000, 1002, 998]                   m = 1002
shifted       [-2, 0, -4]
exp_shifted   [0.135335, 1, 0.018316]             s = 1.153651, log s = 0.142932
log_p         [-2.142932, -0.142932, -4.142932]   shifted - log s
p             [0.117310, 0.866813, 0.015876]      exp_shifted / s
H = -sum(p * log_p) = 0.251388 + 0.123895 + 0.065774 = 0.4411
```

</details>

### Part 3

**不需要概率的恒等式**：分块计算的两个部分共用一个恒等式。把 $\log p_i = x_i - \log Z$ 代入 $H$ 的定义，再利用 $\sum_i p_i = 1$，得到

$$H(p) = -\sum_i p_i(x_i - \log Z) = \log Z - \sum_i p_i x_i.$$

所以 $H$ 只需要 $\log Z$ 和 logits 按概率加权的和，两者都不需要把 $p$ 显式算出来。沿用 Part 2 的 $m$、$`s`$，有 $\log Z = m + \log s$。对第二项，代入 $x_i = m + (x_i - m)$，再除以 $Z = e^m s$：

$$\sum_i p_i x_i = \frac{1}{Z}\sum_i e^{x_i} x_i = \frac{1}{s}\sum_i e^{x_i - m}\bigl(m + (x_i - m)\bigr) = m + \frac{u}{s}, \qquad u = \sum_i e^{x_i - m}(x_i - m).$$

把两项都代入 $H$，$`m`$ 正好抵消：

$$H(p) = \log s - \frac{u}{s}.$$

**两遍扫描**：$`s`$ 和 $u$ 都是对 $i$ 的求和，知道 $m$ 之后就可以逐块累加，所以第一遍扫描各块求出 $m$，第二遍同时累加 $s$ 和 $u$。不需要第三遍，因为 $u/s$ 已经给出了中心化后的 logits $x_i - m$ 按概率加权的平均值，整个过程从不单独算出任何一个 $p_i$。块与块之间只保留标量 `m`、`s`、`u`，而 `_chunks` 每次只把一块转换成 `float64`，所以不会构造任何大小为 $N$ 的数组。$`u`$ 的每一项都是 $t e^t$，其中 $t = x_i - m \le 0$，它落在 $[-1/e, 0]$ 内，所以 $u$ 也不会溢出。用例子走一遍，`block_size = 2`：

```text
第一遍：[1.5, -2.0]、[4.0, -0.5]、[3.0] 的最大值        →  m = 4.0
第二遍：块 [1.5, -2.0]   shifted [-2.5, -6.0]     s += 0.084564   u += -0.220085
        块 [4.0, -0.5]   shifted [0.0, -4.5]      s += 1.011109   u += -0.049990
        块 [3.0]         shifted [-1.0]           s += 0.367879   u += -0.367879
s = 1.463552，u = -0.637955，H = log s - u / s = 0.380866 + 0.435895 = 0.8168
```

```python
def _chunks(x, block_size):
    """Yields consecutive slices of x of length <= block_size, each cast to float64."""
    for start in range(0, x.shape[0], block_size):
        # warning: at most block_size elements live at once, no array of size N is ever built,
        # so we cast each chunk to float64, not the whole of x
        yield x[start:start + block_size].astype(np.float64)  # (<= block_size,)


def softmax_entropy_blockwise(logits: np.ndarray, block_size: int = 2) -> float:
    """Same contract as softmax_entropy_stable, using O(1) extra space for a fixed block_size."""
    # we may not build p, so we rewrite H in sums that every block can add to
    # H = -sum_i p_i * log(p_i)
    #   = -sum_i p_i * (x_i - log(Z))               (log(p_i) = x_i - log(Z))
    #   = log(Z) - sum_i p_i * x_i                  (sum_i p_i = 1)
    # log(Z) = m + log(s), as in Part 2, with m = max(x) and s = sum_i exp(x_i - m)
    # sum_i p_i * x_i = sum_i exp(x_i - m) * x_i / s                (p_i = exp(x_i - m) / s)
    #   = sum_i exp(x_i - m) * (m + (x_i - m)) / s                  (x_i = m + (x_i - m))
    #   = (m * s + u) / s = m + u / s, with u = sum_i exp(x_i - m) * (x_i - m)
    # so H = (m + log(s)) - (m + u / s) = log(s) - u / s, and m cancels
    # first pass: the global maximum
    m = -np.inf
    for chunk in _chunks(logits, block_size):
        m = max(m, np.max(chunk))
    # second pass: s and u together, given m
    s = u = 0.0
    for chunk in _chunks(logits, block_size):
        shifted = chunk - m  # (block_size,)
        exp_shifted = np.exp(shifted)  # (block_size,)
        s += np.sum(exp_shifted)
        u += np.sum(exp_shifted * shifted)  # each t * exp(t) with t <= 0 is in [-1/e, 0], so u cannot overflow
    return np.log(s) - u / s
```

<details>
<summary>English Original</summary>

**An identity without the probabilities.** The block-wise parts reuse one identity. Substituting
$\log p_i = x_i - \log Z$ into the definition of $H$ and using $\sum_i p_i = 1$,

$$H(p) = -\sum_i p_i(x_i - \log Z) = \log Z - \sum_i p_i x_i.$$

So $H$ only needs $\log Z$ and the probability-weighted sum of the logits, neither of which requires
materializing $p$. With $m$ and $s$ as in Part 2, $\log Z = m + \log s$. For the second term substitute
$x_i = m + (x_i - m)$ and divide by $Z = e^m s$:

$$\sum_i p_i x_i = \frac{1}{Z}\sum_i e^{x_i} x_i = \frac{1}{s}\sum_i e^{x_i - m}\bigl(m + (x_i - m)\bigr) = m + \frac{u}{s}, \qquad u = \sum_i e^{x_i - m}(x_i - m).$$

Substituting both into $H$ cancels $m$:

$$H(p) = \log s - \frac{u}{s}.$$

**Two passes.** $s$ and $u$ are both sums over $i$ and can be accumulated block by block once $m$ is known,
so a first pass over the blocks finds $m$ and a second accumulates $s$ and $u$ together. No third pass is
needed, since $u/s$ already gives the probability-weighted average of the centered logits $x_i - m$ without
ever forming an individual $p_i$. Only the scalars `m`, `s` and `u` live from one block to the next, and
`_chunks` casts each block to `float64` on its own, so no array of size $N$ is built. Every term of $u$ is
$t e^t$ with $t = x_i - m \le 0$, which lies in $[-1/e, 0]$, so $u$ cannot overflow either. On the example,
with `block_size = 2`:

```text
pass 1: maxima of [1.5, -2.0], [4.0, -0.5], [3.0]    ->  m = 4.0
pass 2: block [1.5, -2.0]   shifted [-2.5, -6.0]     s += 0.084564   u += -0.220085
        block [4.0, -0.5]   shifted [0.0, -4.5]      s += 1.011109   u += -0.049990
        block [3.0]         shifted [-1.0]           s += 0.367879   u += -0.367879
s = 1.463552, u = -0.637955, H = log s - u / s = 0.380866 + 0.435895 = 0.8168
```

</details>

### Part 4

**每块一个三元组**：每一块只能读一次，所以事先不知道全局最大值。于是每一块按与 Part 3 相同的方法，相对于自己的最大值算出自己的三元组 $(m, s, u)$（`_centered_stats`），再由 `_fold` 把它合并进一个累加的三元组，块与块之间只保留三个标量。

**重新中心化**：把累加的三元组 $(m_0, s_0, u_0)$ 与新块的三元组 $(m_1, s_1, u_1)$ 合并，就要把每个求和项*重新中心化*（re-center），改为以 $m = \max(m_0, m_1)$ 为基准。记 $d_0 = m_0 - m$、$`d_1 = m_1 - m`$（代码里的 `d0` 和 `d1`），两者都 $\le 0$。对累加三元组里的项，$`x_k - m = (x_k - m_0) + d_0`$，所以

$$\sum_k e^{x_k - m} = e^{d_0} s_0, \qquad \sum_k e^{x_k - m}(x_k - m) = e^{d_0}\sum_k e^{x_k - m_0}\bigl((x_k - m_0) + d_0\bigr) = e^{d_0}\bigl(u_0 + d_0 s_0\bigr),$$

新块的项用 $d_1$ 同理。两部分相加，得到 $s = s_0 e^{d_0} + s_1 e^{d_1}$ 和 $u = (u_0 + d_0 s_0) e^{d_0} + (u_1 + d_1 s_1) e^{d_1}$，其中 `scale0` 和 `scale1` 就是 $e^{d_0}$ 和 $e^{d_1}$。两个缩放因子都在 $(0, 1]$ 内，所以重新中心化只会把求和项缩小，不会溢出。全部处理完后，把最终的三元组代入 Part 3 的公式即可得到 $H$。

**边界情况**：累加的三元组从 `None` 开始，而不是从 $(-\infty, 0, 0)$ 这样的哨兵值开始：把一块合并进这个哨兵值，会得到 $d_0 = -\infty$ 和 $d_0 s_0 = -\infty \cdot 0$，结果是 `nan`。空块直接跳过，因为对空数组调用 `np.max` 会报错；整个流里一个元素都没有时，抛出 `ValueError`。例子的三个切片逐个到达：

```text
块 [1.5, -2.0]：自身 (1.5, 1.030197, -0.105691)    累加 (1.5, 1.030197, -0.105691)
块 [4.0, -0.5]：自身 (4.0, 1.011109, -0.049990)    d0 = -2.5，d1 = 0     累加 (4.0, 1.095673, -0.270075)
块 [3.0]：      自身 (3.0, 1.0, 0.0)               d0 = 0，d1 = -1       累加 (4.0, 1.463552, -0.637955)
```

最终的三元组就是 Part 3 的 $(m, s, u)$，所以同样得到 $H = 0.8168$。

```python
def _centered_stats(x):
    """(m, s, u) of one non-empty chunk, relative to its own maximum m."""
    m = np.max(x)
    shifted = x - m  # (n,)
    exp_shifted = np.exp(shifted)  # (n,)
    return m, np.sum(exp_shifted), np.sum(exp_shifted * shifted)


def _fold(acc, chunk):
    """Merges two (m, s, u) triples re-centered on their combined max; returns chunk if acc is None."""
    # each triple (m_j, s_j, u_j) holds sums centered on its own max m_j, and we re-center both on
    # m = max(m0, m1): with d_j = m_j - m <= 0, every x_k - m = (x_k - m_j) + d_j, so over triple j's terms
    #   sum exp(x_k - m)             = exp(d_j) * sum exp(x_k - m_j) = exp(d_j) * s_j
    #   sum exp(x_k - m) * (x_k - m) = exp(d_j) * sum exp(x_k - m_j) * ((x_k - m_j) + d_j)
    #                                = exp(d_j) * (u_j + d_j * s_j)
    # intuition: moving the center from m_j to m shifts every offset (x_k - m) by the same constant d_j:
    #   - each weight exp(x_k - m) scales by the common factor exp(d_j)
    #   - each distance (x_k - m) shifts by +d_j, so the sum of (weight * distance) grows from u_j by
    #     d_j * (total weight s_j), and then scales by exp(d_j)
    # adding the terms of both triples:
    #   s = s0 * exp(d0) + s1 * exp(d1)
    #   u = (u0 + d0 * s0) * exp(d0) + (u1 + d1 * s1) * exp(d1)
    # d_j <= 0, so exp(d_j) is in (0, 1]: re-centering only scales sums down and cannot overflow
    if acc is None:
        return chunk
    m0, s0, u0 = acc
    m1, s1, u1 = chunk
    m = max(m0, m1)
    d0, d1 = m0 - m, m1 - m
    scale0, scale1 = np.exp(d0), np.exp(d1)
    s = s0 * scale0 + s1 * scale1
    u = (u0 + s0 * d0) * scale0 + (u1 + s1 * d1) * scale1
    return m, s, u


def softmax_entropy_online(blocks) -> float:
    """blocks: an iterable of 1-D float arrays, the logits split into chunks of any length, consumed
    once, in order. Returns the same value as softmax_entropy_stable on their concatenation."""
    # we fold each chunk's (m, s, u) into one running triple, so only three scalars survive between chunks
    acc = None  # warning: None instead of (-np.inf, 0.0, 0.0) avoids any 0.0 * -inf = nan sentinel trap
    for block in blocks:
        arr = np.asarray(block, dtype=np.float64)
        if arr.size == 0:  # skip empty chunks so np.max never raises ValueError
            continue
        acc = _fold(acc, _centered_stats(arr))
    if acc is None:
        raise ValueError("blocks must contain at least one element")
    _, s, u = acc
    return float(np.log(s) - u / s)  # the Part 3 formula
```

<details>
<summary>English Original</summary>

**One triple per chunk.** A chunk can be read only once, so the global maximum is not known in advance.
Instead each chunk supplies its own triple $(m, s, u)$, computed exactly as in Part 3 but relative to its own
maximum (`_centered_stats`), and `_fold` merges it into one running triple, so only three scalars survive
between chunks.

**Re-centering.** Merging the running triple $(m_0, s_0, u_0)$ with a new chunk's triple $(m_1, s_1, u_1)$
means re-centering every sum on $m = \max(m_0, m_1)$. Write $d_0 = m_0 - m$ and $d_1 = m_1 - m$ (`d0` and `d1`
in the code), both $\le 0$. For a term of the running triple, $x_k - m = (x_k - m_0) + d_0$, so

$$\sum_k e^{x_k - m} = e^{d_0} s_0, \qquad \sum_k e^{x_k - m}(x_k - m) = e^{d_0}\sum_k e^{x_k - m_0}\bigl((x_k - m_0) + d_0\bigr) = e^{d_0}\bigl(u_0 + d_0 s_0\bigr),$$

and the same holds for the chunk's terms with $d_1$. Adding both gives $s = s_0 e^{d_0} + s_1 e^{d_1}$ and
$u = (u_0 + d_0 s_0) e^{d_0} + (u_1 + d_1 s_1) e^{d_1}$, where `scale0` and `scale1` are $e^{d_0}$ and
$e^{d_1}$. Both scales lie in $(0, 1]$, so re-centering only scales sums down and cannot overflow. The final
triple gives $H$ by the Part 3 formula.

**Edge cases.** The running triple starts as `None` rather than a sentinel such as $(-\infty, 0, 0)$: folding
a chunk into that sentinel would give $d_0 = -\infty$ and $d_0 s_0 = -\infty \cdot 0$, which is `nan`. Empty
chunks are skipped, since `np.max` of an empty array raises, and a stream without a single element raises
`ValueError`. The three slices of the example, arriving one at a time:

```text
chunk [1.5, -2.0]: own (1.5, 1.030197, -0.105691)    running (1.5, 1.030197, -0.105691)
chunk [4.0, -0.5]: own (4.0, 1.011109, -0.049990)    d0 = -2.5, d1 = 0     running (4.0, 1.095673, -0.270075)
chunk [3.0]:       own (3.0, 1.0, 0.0)               d0 = 0, d1 = -1       running (4.0, 1.463552, -0.637955)
```

The final triple is the $(m, s, u)$ of Part 3, so $H = 0.8168$ again.

</details>

### 追问

- 数组整个在内存里时，两遍扫描（Part 3）比单遍在线计算（Part 4）更简单，额外空间同样是 O(1)。只有数据确实无法重读时，才需要 Part 4 的重缩放。
- `_fold` 里的重缩放，和 online softmax / FlashAttention 背后的递推是同一个：只是那里每次归约进（fold into）累加器的是输出向量的一块，配合一个 running max，而不是这里的两个标量 `s` 和 `u`。
- 处理形状为 `(B, N)` 的一批输入时，把标量 `m, s, u` 换成形状为 `(B,)` 的数组，每次归约都加上 `axis=-1, keepdims=True`，每一块的形状相应变成 `(B, block_size)`。
- 用 `float32` 时，合并进（fold into）许多量级相差很大的块之后，`s` 和 `u` 会损失精度；即使 `logits` 本身是 `float32`，累加器也要用 `float64`。

<details>
<summary>English Original</summary>

- Two passes over an in-memory array (Part 3) is simpler than one online pass (Part 4) and uses the same
  O(1) space; reach for Part 4's rescale only when the data genuinely cannot be revisited.
- The rescale inside `_fold` is the same recurrence behind online softmax / FlashAttention: there it
  folds in an output-vector chunk with a running max, instead of the two scalars `s` and `u` here.
- For a batch of shape `(B, N)`, replace the scalars `m, s, u` with arrays of shape `(B,)`, add
  `axis=-1, keepdims=True` to every reduction, and let each chunk have shape `(B, block_size)`.
- In `float32`, `s` and `u` lose precision once many chunks of very different scale have been folded in;
  keep the accumulators in `float64` even when `logits` itself is `float32`.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
from scipy.special import softmax as reference_softmax
from scipy.stats import entropy as reference_entropy


def iter_blocks(x, block_size):
    for start in range(0, len(x), block_size):
        yield x[start:start + block_size]


assert round(softmax_entropy(np.array([0.5, 2.5, -1.0])), 4) == 0.4761
assert round(softmax_entropy_stable(np.array([1000.0, 1002.0, 998.0])), 4) == 0.4411
example = np.array([1.5, -2.0, 4.0, -0.5, 3.0])
assert round(softmax_entropy_blockwise(example, block_size=2), 4) == 0.8168
assert round(softmax_entropy_online(iter_blocks(example, block_size=2)), 4) == 0.8168

rng = np.random.default_rng(0)
cases = [
    np.array([0.5, 2.5, -1.0]),
    np.array([1000.0, 1002.0, 998.0]),
    np.array([0.0, -800.0, -900.0]),
    np.array([3.0]),
    example,
    np.array([1e6, 1e6, 1e6]),
    rng.normal(size=7),
    rng.normal(scale=500.0, size=9),
    rng.normal(scale=1e4, size=11),
]
for x in cases:
    reference = reference_entropy(reference_softmax(x))
    assert np.allclose(softmax_entropy_stable(x), reference, atol=1e-9)
    for block_size in (1, 2, 3, 4, len(x) + 5):               # block_size need not divide len(x)
        assert np.allclose(softmax_entropy_blockwise(x, block_size), reference, atol=1e-9)
        assert np.allclose(softmax_entropy_online(iter_blocks(x, block_size)), reference, atol=1e-9)
    assert np.allclose(softmax_entropy_online([x]), softmax_entropy_stable(x), atol=1e-12)  # one big chunk
    mid = len(x) // 2                                          # chunks of different lengths in one stream
    chunks = [c for c in (x[:mid], x[mid:mid + 1], x[mid + 1:]) if len(c)]
    assert np.allclose(softmax_entropy_online(chunks), reference, atol=1e-9)

# empty chunks in the stream are skipped safely (leading, middle, trailing)
empty = np.array([], dtype=np.float64)
assert np.allclose(
    softmax_entropy_online([empty, example[:2], empty, example[2:], empty]),
    softmax_entropy_stable(example),
    atol=1e-12,
)

mild = np.array([0.5, 2.5, -1.0, 1.5])                          # Part 1 only agrees away from over/underflow
assert np.allclose(softmax_entropy(mild), softmax_entropy_stable(mild))
with np.errstate(over="ignore", invalid="ignore", divide="ignore"):
    assert np.isnan(softmax_entropy(np.array([1000.0, 1002.0, 998.0])))    # overflow -> inf / inf
    assert np.isnan(softmax_entropy(np.array([0.0, -800.0, -900.0])))      # underflow -> 0.0 * log(0.0)
```

</details>

</details>
