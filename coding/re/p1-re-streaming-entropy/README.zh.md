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

### Part 1 —— 直接计算熵

`softmax_entropy(logits)` 按定义直接计算并返回 $H(p)$：取指数、归一化、求和。

```py
def softmax_entropy(logits: np.ndarray) -> float:
    """logits: shape (N,) float array, N >= 1, every entry finite. Returns H(softmax(logits))."""
```

`logits = [0.5, 2.5, -1.0]` 时，函数返回约 `0.4761`。

### Part 2 —— 数值稳定的熵

有些输入会让 Part 1 无法使用：

```py
softmax_entropy(np.array([1000.0, 1002.0, 998.0]))
# nan
```

实现 `softmax_entropy_stable(logits)`。只要 Part 1 不失败，它的结果就要和 Part 1 相同（允许浮点舍入误差）；对任何有限输入，它都要返回有限且正确的值，包括上面这个输入（结果约为 `0.4411`）。实现必须做到两点：(a) 调用 `np.exp` 之前先减去最大的 logit；(b) 用居中形式 $(x_i - m) - \log \sum_k e^{x_k - m}$ 计算 $\log p_i$（其中 $m = \max_k x_k$），而不是用 $\log\bigl(e^{x_i} / \sum_k e^{x_k}\bigr)$ 计算。

```py
def softmax_entropy_stable(logits: np.ndarray) -> float:
    """Same contract as softmax_entropy, correct and finite for every finite input."""
```

### Part 3 —— 固定大小的分块计算熵，额外空间 O(1)

这里的“额外空间 O(1)”是指：代码不能分配任何大小依赖于 $N$ 的数组，尤其不能有长度为 $N$ 的概率向量。把 `logits` 切成连续的块，每块大小固定为 `block_size`（例如 `2`；它不必整除 $N$，所以最后一块可能更短），块与块之间只保留固定数量的累计标量。整个数组随时可用，可以读不止一遍。

`softmax_entropy_blockwise(logits, block_size)` 的要求和 `softmax_entropy_stable` 相同：对任何有限输入，都返回有限且正确的 $H(p)$。不同的是，`block_size` 固定时，它只能使用 O(1) 的额外空间。

```py
def softmax_entropy_blockwise(logits: np.ndarray, block_size: int = 2) -> float:
    """Same contract as softmax_entropy_stable, using O(1) extra space for a fixed block_size."""
```

`logits = [1.5, -2.0, 4.0, -0.5, 3.0]`、`block_size = 2` 时，三个块依次是 `[1.5, -2.0]`、`[4.0, -0.5]`、`[3.0]`，函数返回约 `0.8168`。

### Part 4 —— 单遍在线计算熵

现在 `logits` 不再是一整个数组，而是一个块序列，各块依次到来（例如来自一个生成器）。每块只能读一次：下一块到来之后，就不能再回头读之前的块。实现 `softmax_entropy_online(blocks)`，同样只能使用 O(1) 的额外空间。`blocks` 是一个可迭代对象，按顺序给出 logits 切成的各块，每块都是长度任意的一维浮点数组。函数只遍历 `blocks` 一遍，返回所有块拼接起来之后的熵，结果与对拼接后的数组调用 `softmax_entropy_stable` 相同。

```py
def softmax_entropy_online(blocks) -> float:
    """blocks: an iterable of 1-D float arrays, the logits split into chunks of any length, consumed
    once, in order. Returns the same value as softmax_entropy_stable on their concatenation."""
```

如果 Part 3 例子里的三个块依次到来，函数同样返回约 `0.8168`。

## 参考解答

<details>
<summary>展开参考解答</summary>

值得和面试官确认两点。第一，不论输入本身是什么 dtype，累加是否都必须用 `float64`。下面按这个假设来写。用 `float32` 会改变重缩放的精度，见最后一条追问。第二，`block_size` 在整次调用中固定不变，还是可以每块不同。下面 Part 4 的写法两种情况都能处理。

### Part 1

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

### Part 2

记 $Z = \sum_k e^{x_k}$，则 $p_i = e^{x_i}/Z$，$`\log p_i = x_i - \log Z`$。把最大的指数 $m = \max_k x_k$ 提出来：由 $e^{x_i} = e^m e^{x_i - m}$ 得

$$Z = e^m s, \qquad \log Z = m + \log s, \qquad s = \sum_k e^{x_k - m}.$$

每个指数 $x_k - m$ 都 $\le 0$，取到最大值的那个 $k$ 对应的指数正好是 $0$。所以 $s$ 的每一项都在 $(0, 1]$ 内，并且 $s \ge 1$：不管 $x$ 的值有多大、分布有多散，这个和都不会溢出，也不会变成零。这就是要先减去 $m$ 再取指数的原因。

把 $\log p_i$ 写成 $(x_i - m) - \log s$，就从不需要对概率调用 `log`：它只对 $s$ 取对数，而 $s$ 总是有限的，并且 $\ge 1$。先算出 $p_i$ 再对它调用 `np.log` 就不一样了：如果 $x_i - m$ 很负，那么 $p_i = e^{x_i - m}/s$ 可能恰好下溢成 `0.0`，而 `np.log(0.0)` 是 `-inf`，和 Part 1 的失败方式一样。居中形式避开了这个问题，因为 $p_i$ 本身要到后面才由 `np.exp(log_p_i)` 算出来；即使这一步下溢成 `0.0`，它和 `log_p_i` 的乘积也只是 `0.0` 乘一个有限数，而不是 `0.0` 乘 `-inf`。

```python
def log_softmax_stable(logits: np.ndarray) -> np.ndarray:
    # we subtract m = max(x), so exp(x - m) is in (0, 1] and s = sum(exp(x - m)) is in [1, N]
    # log p = (x - m) - log(s) only takes the log of s, never of a probability
    x = logits.astype(np.float64)  # (N,)
    shifted = x - np.max(x)  # (N,), warning: shifted <= 0 everywhere, so np.exp below never overflows
    return shifted - np.log(np.sum(np.exp(shifted)))  # (N,), warning: never calls log on a value that could be 0


def softmax_entropy_stable(logits: np.ndarray) -> float:
    """Same contract as softmax_entropy, correct and finite for every finite input."""
    log_p = log_softmax_stable(logits)  # (N,)
    # warning: p can still underflow to exactly 0.0 here, but log_p stays finite,
    # so p * log_p below is 0.0 * finite, not nan
    p = np.exp(log_p)  # (N,)
    return -np.sum(p * log_p)
```

### Part 3

分块计算的两个部分共用一个恒等式。把 $\log p_i = x_i - \log Z$ 代入 $H$ 的定义，再利用 $\sum_i p_i = 1$，得到

$$H(p) = -\sum_i p_i(x_i - \log Z) = \log Z - \sum_i p_i x_i.$$

所以 $H$ 只需要 $\log Z$ 和 logits 按概率加权的和，两者都不需要把 $p$ 显式算出来。沿用 Part 2 的 $m$、$`s`$，有 $\log Z = m + \log s$。对第二项，代入 $x_i = m + (x_i - m)$，再除以 $Z = e^m s$：

$$\sum_i p_i x_i = \frac{1}{Z}\sum_i e^{x_i} x_i = \frac{1}{s}\sum_i e^{x_i - m}\bigl(m + (x_i - m)\bigr) = m + \frac{u}{s}, \qquad u = \sum_i e^{x_i - m}(x_i - m).$$

把两项都代入 $H$，$`m`$ 正好抵消：

$$H(p) = \log s - \frac{u}{s}.$$

$s$ 和 $u$ 都是对 $i$ 的求和，知道 $m$ 之后就可以逐块累加。第一遍扫描各块，求出 $m$；第二遍同时累加 $s$、$`u`$。不需要第三遍，因为 $u/s$ 已经给出了居中后的 logits $x_i - m$ 按概率加权的平均值，整个过程从不单独算出任何一个 $p_i$。

```python
def _chunks(x, block_size):
    for start in range(0, x.shape[0], block_size):
        # warning: at most block_size elements live at once, no array of size N is ever built,
        # so we cast each chunk to float64, not the whole of x
        yield x[start:start + block_size].astype(np.float64)  # (<= block_size,)


def softmax_entropy_blockwise(logits: np.ndarray, block_size: int = 2) -> float:
    """Same contract as softmax_entropy_stable, using O(1) extra space for a fixed block_size."""
    # H = log(Z) - sum(p * x), with log(Z) = m + log(s) and sum(p * x) = m + u / s
    # so H = log(s) - u / s, where s = sum(exp(x - m)) and u = sum(exp(x - m) * (x - m))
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
        u += np.sum(exp_shifted * shifted)
    return np.log(s) - u / s
```

### Part 4

每一块都能算出自己局部的 $(m, s, u)$，算法和 Part 3 完全相同，只是相对于这一块自己的最大值。已经处理过的部分有一个三元组 $(m_0, s_0, u_0)$，新的一块有三元组 $(m_1, s_1, u_1)$。要把两者合并成一个相对于 $m = \max(m_0, m_1)$ 的三元组，就要把每个和都重新居中到 $m$ 上。先看 $s$。对已经居中在 $m_0$ 上的那些项，有 $\sum e^{x_k - m} = \sum e^{x_k - m_0} e^{m_0 - m} = s_0 e^{m_0 - m}$；居中在 $m_1$ 上的那些项同理。所以 $s = s_0 e^{m_0 - m} + s_1 e^{m_1 - m}$。

再看 $u$。记 $\delta = m_0 - m \le 0$，代入 $x_k - m = (x_k - m_0) + \delta$：

$$\sum_k e^{x_k - m}(x_k - m) = e^{\delta}\sum_k e^{x_k - m_0}\bigl((x_k - m_0) + \delta\bigr) = e^{\delta}\bigl(u_0 + \delta s_0\bigr),$$

居中在 $m_1$ 上的那些项同理。把新的一块折叠进当前累加的三元组，做的正是这个合并；把最后的三元组代入 Part 3 的公式，就得到 $H$。

```python
def _centered_stats(x):
    """(m, s, u) of one chunk, relative to its own maximum m."""
    m = np.max(x)
    shifted = x - m  # (n,)
    exp_shifted = np.exp(shifted)  # (n,)
    return m, np.sum(exp_shifted), np.sum(exp_shifted * shifted)


def _fold(acc, chunk):
    # we re-center both triples on m = max(m0, m1), with delta = m0 - m <= 0:
    # s = s0 * exp(delta) + ..., u = (u0 + delta * s0) * exp(delta) + ...
    m0, s0, u0 = acc
    m1, s1, u1 = chunk
    # warning: acc is still the empty accumulator (m0 = -inf); without this guard,
    # exp(m0 - m) is 0.0 and s0 * (m0 - m) is 0.0 * -inf = nan below
    if s0 == 0.0:
        return chunk
    m = max(m0, m1)
    scale0, scale1 = np.exp(m0 - m), np.exp(m1 - m)
    s = s0 * scale0 + s1 * scale1
    u = (u0 + s0 * (m0 - m)) * scale0 + (u1 + s1 * (m1 - m)) * scale1
    return m, s, u


def softmax_entropy_online(blocks) -> float:
    """blocks: an iterable of 1-D float arrays, the logits split into chunks of any length, consumed
    once, in order. Returns the same value as softmax_entropy_stable on their concatenation."""
    acc = (-np.inf, 0.0, 0.0)  # (m, s, u) of nothing seen yet
    for block in blocks:
        acc = _fold(acc, _centered_stats(block.astype(np.float64)))
    m, s, u = acc
    return np.log(s) - u / s  # the Part 3 formula
```

### 追问

- 数组整个在内存里时，两遍扫描（Part 3）比单遍在线计算（Part 4）更简单，额外空间同样是 O(1)。只有数据确实无法重读时，才需要 Part 4 的重缩放。
- `_fold` 里的重缩放，和 online softmax / FlashAttention 背后的递推是同一个：只是那里每次折叠进来的是输出向量的一块，配合一个 running max，而不是这里的两个标量 `s` 和 `u`。
- 处理形状为 `(B, N)` 的一批输入时，把标量 `m, s, u` 换成形状为 `(B,)` 的数组，每次归约都加上 `axis=-1, keepdims=True`，每一块的形状相应变成 `(B, block_size)`。
- 用 `float32` 时，折叠进许多量级相差很大的块之后，`s` 和 `u` 会损失精度；即使 `logits` 本身是 `float32`，累加器也要用 `float64`。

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

mild = np.array([0.5, 2.5, -1.0, 1.5])                          # Part 1 only agrees away from over/underflow
assert np.allclose(softmax_entropy(mild), softmax_entropy_stable(mild))
with np.errstate(over="ignore", invalid="ignore", divide="ignore"):
    assert np.isnan(softmax_entropy(np.array([1000.0, 1002.0, 998.0])))    # overflow -> inf / inf
    assert np.isnan(softmax_entropy(np.array([0.0, -800.0, -900.0])))      # underflow -> 0.0 * log(0.0)
```

</details>

</details>
