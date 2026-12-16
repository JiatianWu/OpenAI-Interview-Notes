# 用 NumPy 实现多头自注意力

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 · NumPy | ★☆☆☆☆ | 中等 | RE · MLE · RS | attention, transformer, numpy, numerical-stability, masking | 2 个部分 | 现场面 |
<!-- meta:end -->

## 题目

`x` 是形状为 `(B, T, d_model)` 的浮点数组：`B` 个序列，每个序列 `T` 个 token，每个 token 是长度为 `d_model` 的向量。*自注意力层*（self-attention layer）把每个 token 换成同一序列中各个 token 的加权组合。设查询矩阵 $Q$（query）和键矩阵 $K$（key）的形状为 `(T, d)`，值矩阵 $V$（value）的形状为 `(T, d_v)`，*缩放点积注意力*（scaled dot-product attention）定义为

```math
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\Bigl(\frac{Q K^\top}{\sqrt{d}}\Bigr) V,
```

其中 softmax 对形状为 `(T, T)` 的分数矩阵 $S = Q K^\top / \sqrt{d}$ 逐行归一化。第 $i$ 行是位置 $i$ 分给位置 $j = 0, \dots, T-1$ 的权重，这些权重都是正数，和为 1。加上*因果 mask*（causal mask）后，位置 $i$ 只能关注位置 $j \le i$：其余位置的权重为 0，softmax 只在可见的位置上归一化。用 NumPy 完成下面两个部分，不能调用任何库里现成的注意力函数。两个部分都要和 PyTorch（`torch.nn.functional.scaled_dot_product_attention`、`torch.nn.MultiheadAttention`）对拍，或者和一个按定义直接写出的循环版本对拍。

<details>
<summary>English Original</summary>

`x` is a float array of shape `(B, T, d_model)`: `B` sequences of `T` tokens, each token a vector of
`d_model` numbers. A *self-attention layer* replaces every token by a weighted mix of the tokens of its
own sequence. For a query matrix $Q$ and a key matrix $K$ of shape `(T, d)` and a value matrix $V$ of
shape `(T, d_v)`, *scaled dot-product attention* is

$$\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\Bigl(\frac{Q K^\top}{\sqrt{d}}\Bigr) V,$$

where the softmax normalises each row of the `(T, T)` score matrix $S = Q K^\top / \sqrt{d}$. Row $i$
holds the weights that position $i$ gives to the positions $j = 0, \dots, T - 1$; they are positive and
sum to 1. Under a *causal mask*, position $i$ may attend only to the positions $j \le i$: the others get
weight 0, and the softmax normalises over the visible ones. Complete the following two parts in NumPy,
without calling an attention routine of any library, and check both parts against PyTorch
(`torch.nn.functional.scaled_dot_product_attention`, `torch.nn.MultiheadAttention`) or against a loop
written straight from the definitions.

</details>

### Part 1 —— 缩放点积注意力

为单个头实现 `scaled_dot_product_attention(q, k, v, causal)`。约定如下：

- `q`、`k` 的形状为 `(..., T, d)`，`v` 的形状为 `(..., T, d_v)`，都是浮点数组。前导轴可以有任意多个（例如 batch 轴和头轴），三个数组的前导轴一一对应；注意力只在最后两个轴上计算。
- 返回 `softmax(q @ k^T / sqrt(d)) @ v`，形状为 `(..., T, d_v)`。
- `causal=True` 时，位置 `i` 只关注位置 `0..i`。
- 分数的绝对值大到 `1e4` 时，结果也必须有限且准确。

```py
def scaled_dot_product_attention(q: np.ndarray, k: np.ndarray, v: np.ndarray,
                                 causal: bool = False) -> np.ndarray:
    """q, k: shape (..., T, d), v: shape (..., T, d_v), float arrays with the same leading axes.
    Returns softmax(q @ k^T / sqrt(d)) @ v over the last two axes, shape (..., T, d_v). With
    causal=True, position i attends to positions 0..i only. Finite for scores up to 1e4 in size."""
```

例如，取 $T = 3$ 和 $d = d_v = 2$：

```text
q = [[1, 0], [0, 1], [1, 1]]
k = [[1, 0], [1, 1], [0, 1]]
v = [[1, 2], [3, 0], [0, 4]]

q @ k.T / sqrt(2)     = [[0.7071, 0.7071, 0.    ],
                         [0.    , 0.7071, 0.7071],
                         [0.7071, 1.4142, 0.7071]]
weights, causal=True  = [[1.    , 0.    , 0.    ],      # 第 0 行只看得见键 0
                         [0.3302, 0.6698, 0.    ],      # 第 1 行看得见键 0 和键 1
                         [0.2483, 0.5035, 0.2483]]      # 第 2 行看得见全部三个键
output,  causal=True  = [[1.    , 2.    ],
                         [2.3395, 0.6605],
                         [1.7587, 1.4895]]
```

`scaled_dot_product_attention(q, k, v, causal=True)` 返回上面的输出，它的第一行正好是 `v[0]`。`causal=False` 时，第 2 行不变，第 0 行变成约 `[1.6044, 1.5933]`。

<details>
<summary>English Original</summary>

Implement `scaled_dot_product_attention(q, k, v, causal)` for one head. The arrays may carry any number
of leading axes, such as a batch axis and a head axis, matched one to one; attention runs over the last
two axes. The result must be finite and accurate even when the scores are as large as `1e4` in absolute
value.

Example, with $T = 3$ and $d = d_v = 2$: `scaled_dot_product_attention(q, k, v, causal=True)` returns the
output above, whose first row is exactly `v[0]`. With `causal=False`, row 2 stays the same and row 0
becomes approximately `[1.6044, 1.5933]`.

</details>

### Part 2 —— 多头层

这一层有四个权重矩阵 `w_q`、`w_k`、`w_v` 和 `w_o`，形状都是 `(d_model, d_model)`，从右边乘：`x @ w_q` 的形状为 `(B, T, d_model)`。约定如下：

- 头数 `n_head` 整除 `d_model`，每个头的宽度为 `d_head = d_model // n_head`。`n_head` 不整除 `d_model` 时抛出 `ValueError`。
- 第 `h` 个头拥有 `x @ w_q`、`x @ w_k`、`x @ w_v` 中从第 `h * d_head` 列开始的连续 `d_head` 列。
- 在每个序列里，第 `h` 个头用自己的这几列运行 Part 1（`causal` 参数相同），再把输出写进一个 `(B, T, d_model)` 数组的同样几列。
- 这一层返回该数组乘以 `w_o` 的结果，形状为 `(B, T, d_model)`。

```py
def multi_head_attention(x: np.ndarray, w_q: np.ndarray, w_k: np.ndarray, w_v: np.ndarray,
                         w_o: np.ndarray, n_head: int, causal: bool = False) -> np.ndarray:
    """x: shape (B, T, d_model). w_q, w_k, w_v, w_o: shape (d_model, d_model), applied as x @ w.
    Head h attends with the columns h * d_head to (h + 1) * d_head - 1 of x @ w_q, x @ w_k and
    x @ w_v, where d_head = d_model // n_head, and writes the same columns. Returns the merged heads
    @ w_o, shape (B, T, d_model). Raises ValueError if n_head does not divide d_model."""
```

例如，四个权重矩阵都取单位矩阵，于是每个头直接用 `x` 自己的那几列做注意力：

```text
x = [[[1, 0, 2, 0],
      [0, 1, 0, 2]]]                    # 即 B = 1、T = 2、d_model = 4
w_q = w_k = w_v = w_o = np.eye(4)
n_head = 2                              # 所以 d_head = 2

x[0, :, 0:2] = [[1, 0], [0, 1]]    weights = [[0.6698, 0.3302], [0.3302, 0.6698]]    # 第 0 个头
x[0, :, 2:4] = [[2, 0], [0, 2]]    weights = [[0.9442, 0.0558], [0.0558, 0.9442]]    # 第 1 个头

output = [[[0.6698, 0.3302, 1.8884, 0.1116],
           [0.3302, 0.6698, 0.1116, 1.8884]]]
```

`n_head = 1` 时，同样的调用返回约 `[[[0.9241, 0.0759, 1.8483, 0.1517], [0.0759, 0.9241, 0.1517, 1.8483]]]`：只有一个宽度为 4 的头，分数除以 2 而不是 $\sqrt{2}$，而且一行的四列共用同一组权重。

<details>
<summary>English Original</summary>

The layer has four weight matrices `w_q`, `w_k`, `w_v` and `w_o` of shape `(d_model, d_model)`, applied
on the right: `x @ w_q` has shape `(B, T, d_model)`. The number of heads `n_head` divides `d_model`, and
every head has the width `d_head = d_model // n_head`. Head `h` owns the columns `h * d_head` to
`(h + 1) * d_head - 1` of `x @ w_q`, `x @ w_k` and `x @ w_v`. In every sequence it runs Part 1 on these
column blocks, with the same `causal` flag, and writes its output into the same columns of a
`(B, T, d_model)` array. The layer returns that array times `w_o`, and raises `ValueError` when
`n_head` does not divide `d_model`.

Example, with all four weight matrices equal to the identity, so that every head attends with its own
columns of `x`. With `n_head = 1`, the same call returns approximately
`[[[0.9241, 0.0759, 1.8483, 0.1517], [0.0759, 0.9241, 0.1517, 1.8483]]]`: a single head of width 4
divides the scores by 2 instead of $\sqrt{2}$, and all four columns of a row share one set of weights.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点：

- **权重布局**：这里是 `x @ w`，`w` 的第 `r` 行对应输入特征 `r`。PyTorch 的 `nn.Linear` 和 `nn.MultiheadAttention` 存的是转置，算的是 `x @ W.T`，所以从 PyTorch 拷贝过来的权重要先转置（`.T`）。
- **偏置和 dropout**：投影是否带偏置（bias），这一层是否做 dropout。这里都没有；有偏置时，在每次矩阵乘之后加上 `+ b` 即可。

<details>
<summary>English Original</summary>

Two points worth confirming before coding: the weight layout, here `x @ w`, so that row `r` of `w`
belongs to input feature `r`, while PyTorch's `nn.Linear` and `nn.MultiheadAttention` store the transpose
and compute `x @ W.T`, so weights copied from PyTorch need a `.T`; and whether the projections carry
biases or the layer applies dropout (neither here; a bias adds `+ b` after each product).

</details>

### Part 1

**为什么除以 $\sqrt{d}$。** 如果查询 $q$ 和键 $k$ 的各个分量相互独立，均值为 0，方差为 1，那么 $q \cdot k = \sum_c q_c k_c$ 是 $d$ 个均值为 0、方差为 1 的项之和。它的方差是 $d$，典型大小是 $\sqrt{d}$。除以 $\sqrt{d}$ 之后，不管头有多宽，分数的方差都回到 1。如果不除，宽的头给出的分数非常分散，softmax 几乎是 one-hot，梯度几乎为零。

**数值稳定的 softmax。** 设某一行 $s$ 的最大值为 $m$。分子和分母同时乘以 $e^{-m}$，比值不变：$`e^{s_j} / \sum_k e^{s_k} = e^{s_j-m} / \sum_k e^{s_k-m}`$。每个指数 $s_j-m$ 都不超过 0，所以不会溢出；最大的一项是 $e^0 = 1$，所以分母至少为 1。如果不做平移，分数为 `1e4` 时 `np.exp` 返回 `inf`，这一行就变成 `inf / inf = nan`。

**因果 mask。** 在 softmax 之前把某个分数设为 $-\infty$，它的权重就是 $e^{-\infty} = 0$。每一行都保留对角线上的那一项，所以每行的最大值都是有限的：平移时算的是 $-\infty-m = -\infty$，不会出现 $-\infty-(-\infty)$。代码先构造 `visible = np.tril(...)`，它在 $j \le i$ 处为真，再用 `np.where` 把其余位置填成 $-\infty$。例子的第 1 行：

```text
例子的第 1 行，causal=True
scores   [ 0.    , 0.7071, -inf ]    第 2 个键被屏蔽
shifted  [-0.7071, 0.    , -inf ]    减去这一行的最大值 0.7071；-inf - 0.7071 = -inf
exp      [ 0.4931, 1.    ,  0.  ]    它们的和是 1.4931
weights  [ 0.3302, 0.6698,  0.  ]    exp / 和：第 2 个键的权重恰好是 0
```

第 0 行只保留对角线上的那一项，平移后是 `[0, -inf, -inf]`，权重是 `[1, 0, 0]`，所以输出恰好是 `v[0]`。

**前导轴。** `@` 把除最后两个轴以外的所有轴都当作批量轴，所以一次乘法就算出所有前导下标的分数。`np.swapaxes(k, -1, -2)` 只交换最后两个轴；`k.T` 会把所有轴的顺序倒过来，把形状为 `(B, n_head, T, d)` 的数组变成 `(d, T, n_head, B)`。`softmax` 里的最大值和求和都沿最后一个轴进行，并且带 `keepdims=True`，这样那个轴以长度 1 保留下来，每一行减去、除以的都是它自己的最大值和总和。如果没有 `keepdims`，方阵 `(T, T)` 的最大值形状是 `(T,)`，会沿最后一个轴广播：元素 `(i, j)` 减去的是第 `j` 行的最大值，同一行里每个元素减去的常数各不相同，权重因此改变，却不会报任何错。

```python
import numpy as np


def softmax(scores: np.ndarray) -> np.ndarray:
    """Numerically stable softmax along the last axis."""
    # for a row s with a finite max m, the factor exp(-m) cancels between the numerator and the sum:
    #   softmax(s)_j = exp(s_j) / sum_k exp(s_k) = exp(s_j - m) / sum_k exp(s_k - m)
    # so we subtract m: every s_k - m <= 0, each exp(s_k - m) is in [0, 1], and nothing overflows (unshifted, a
    # score of 1e4 gives exp(1e4) = inf and inf / inf = nan); the max gives exp(0) = 1, so the sum is in [1, n]
    # warning: keepdims=True, or the max of a square (T, T) array broadcasts along the wrong axis silently
    shifted = scores - scores.max(axis=-1, keepdims=True)  # (..., n)
    exp_scores = np.exp(shifted)  # (..., n)
    return exp_scores / exp_scores.sum(axis=-1, keepdims=True)  # (..., n), every row sums to 1


def scaled_dot_product_attention(q: np.ndarray, k: np.ndarray, v: np.ndarray,
                                 causal: bool = False) -> np.ndarray:
    """q, k: shape (..., T, d), v: shape (..., T, d_v), float arrays with the same leading axes.
    Returns softmax(q @ k^T / sqrt(d)) @ v over the last two axes, shape (..., T, d_v). With
    causal=True, position i attends to positions 0..i only. Finite for scores up to 1e4 in size."""
    # for q_c, k_c independent with mean 0 and variance 1, each q_c * k_c has mean 0 and variance 1, so
    #   Var(q . k) = Var(sum_c q_c * k_c) = d        (d independent terms of variance 1)
    #   Var(q . k / sqrt(d)) = Var(q . k) / d = 1    (Var(a * x) = a^2 * Var(x))
    # so we divide by sqrt(d), and the scores have variance 1 for any head width d; unscaled, wide heads
    # spread the scores so far that the softmax is almost one-hot and its gradient almost zero
    T, d = q.shape[-2:]
    # warning: swapaxes, not k.T, which reverses every axis of a batched array
    scores = q @ np.swapaxes(k, -1, -2) / np.sqrt(d)  # (..., T, d) @ (..., d, T) => (..., T, T)
    if causal:
        visible = np.tril(np.ones((T, T), dtype=bool))  # (T, T), visible[i, j] is True for j <= i
        # a hidden score -inf gets the weight exp(-inf - m) = 0 and drops out of the sum: row i is a softmax over
        # the keys j <= i only (m is finite, so the shift is -inf - m = -inf and never -inf - (-inf) = nan)
        # warning: -inf, not a small number such as -1e-9, whose exp is about 1
        scores = np.where(visible, scores, -np.inf)  # (..., T, T), the diagonal keeps every row max finite
    weights = softmax(scores)  # (..., T, T), warning: normalised over the keys (last axis), not the queries
    return weights @ v  # (..., T, T) @ (..., T, d_v) => (..., T, d_v)
```

<details>
<summary>English Original</summary>

**Why $\sqrt{d}$.** If the entries of a query $q$ and a key $k$ are independent with mean 0 and
variance 1, then $q \cdot k = \sum_c q_c k_c$ is a sum of $d$ terms with mean 0 and variance 1, so it
has variance $d$ and a typical size of $\sqrt{d}$. Dividing by $\sqrt{d}$ brings the scores back to
variance 1 for any head width. Without it, wide heads give scores so spread out that the softmax is
almost one-hot and its gradient almost zero.

**Stable softmax.** For a row $s$ with maximum $m$, the factor $e^{-m}$ cancels in
$e^{s_j} / \sum_k e^{s_k} = e^{s_j - m} / \sum_k e^{s_k - m}$. Every exponent $s_j - m$ is at most 0, so
nothing overflows, and the largest term is $e^0 = 1$, so the sum is at least 1. Without the shift, a
score of `1e4` makes `np.exp` return `inf`, and the row becomes `inf / inf = nan`.

**Causal mask.** A score set to $-\infty$ before the softmax gets the weight $e^{-\infty} = 0$. Every
row keeps its diagonal entry, so its maximum is finite: the shift computes $-\infty - m = -\infty$ and
never $-\infty - (-\infty)$. The code builds `visible = np.tril(...)`, true for $j \le i$, and `np.where` puts
$-\infty$ everywhere else. Row 1 of the example:

```text
row 1 of the example, causal=True
scores   [ 0.    , 0.7071, -inf ]    key 2 is hidden
shifted  [-0.7071, 0.    , -inf ]    minus the row max 0.7071; -inf - 0.7071 = -inf
exp      [ 0.4931, 1.    ,  0.  ]    their sum is 1.4931
weights  [ 0.3302, 0.6698,  0.  ]    exp / sum: key 2 gets exactly 0
```

Row 0 keeps only its diagonal entry, so it shifts to `[0, -inf, -inf]`, gets the weights `[1, 0, 0]` and returns
exactly `v[0]`.

**Leading axes.** `@` treats every axis but the last two as a batch axis, so one product computes the scores for all
the leading indices at once. `np.swapaxes(k, -1, -2)` transposes only the last two axes; `k.T` would reverse all of
them and turn a `(B, n_head, T, d)` array into `(d, T, n_head, B)`. In `softmax`, the max and the sum run over the
last axis with `keepdims=True`, so they keep that axis with length 1, and every row is shifted and divided by its
own max and sum. Without `keepdims`, the max of a square `(T, T)` array has shape `(T,)` and broadcasts along the
last axis: entry `(i, j)` would be shifted by the max of row `j`, a different constant for each entry of a row,
which changes the weights without raising anything.

</details>

### Part 2

**思路。** 一个头就是在它自己的 `d_head` 列上运行 Part 1。我们不逐个头循环，而是把投影重新排列，让头成为又一个前导轴，在所有 `(b, h)` 对上一次运行 Part 1，最后再把排列还原。

**拆分各个头。** `x @ w_q` 把第 `h` 个头放在第 `h * d_head` 列到第 `(h + 1) * d_head - 1` 列。NumPy 按行优先（row-major）的顺序读数组，最后一个轴变化最快，所以把 `(B, T, d_model)` reshape 成 `(B, T, n_head, d_head)`，就是把每一行的 `d_model` 个数切成 `n_head` 个连续的块，每块 `d_head` 个：元素 `[b, t, h, c]` 正是第 `h * d_head + c` 列。再用 `transpose(0, 2, 1, 3)` 把头轴移到时间轴前面，得到 `(B, n_head, T, d_head)`，其中 `[b, h]` 就是序列 `b` 里第 `h` 个头的 `(T, d_head)` 矩阵；Part 1 以 `(B, n_head)` 作为前导轴，一次算完所有 `(b, h)` 对。

**为什么不能直接 reshape 成 `(B, n_head, T, d_head)`。** 这样 reshape 形状是对的，但它按内存顺序一行接一行地读一个序列的数，再切成 `n_head` 块，每块 `T * d_head` 个数。这些块是顺着行切的，每一块装的是某几个位置的片段，而不是每个位置的同一个列块：位置就混进了头里。用题目的例子（权重都是单位矩阵，所以 `x @ w_q` 就是 `x`）：

```text
x[0]                                 [[1, 0, 2, 0], [0, 1, 0, 2]]   token 0、token 1
reshape(1, 2, 2, 2)，[0, t]          token 0: [[1, 0], [2, 0]]      token 1: [[0, 1], [0, 2]]
transpose(0, 2, 1, 3)，[0, h]        头 0：[[1, 0], [0, 1]]         头 1：[[2, 0], [0, 2]]
错误的 reshape(1, 2, 2, 2)，[0, h]   头 0：[[1, 0], [2, 0]]         头 1：[[0, 1], [0, 2]]
```

正确的拆分让头 0 拿到两个 token 的第 0、1 列，正如题目要求；错误的拆分让头 0 拿到 token 0 的前后两半，把它们当成了两个位置。

**合并。** `y` 的形状和拆分后一样，是 `(B, n_head, T, d_head)`。合并是拆分的逆过程：先用 `transpose(0, 2, 1, 3)` 换回 `(B, T, n_head, d_head)`，再 reshape 成 `(B, T, d_model)`，元素 `[b, t, h, c]` 就回到第 `h * d_head + c` 列，第 `h` 个头的输出落在它自己的那几列上。最后由 `w_o` 把各个头混合起来。

**代价。** 四个投影都是把 `B * T` 行、每行 `d_model` 个数，乘以一个 `(d_model, d_model)` 矩阵，时间是 $O(B T d_{model}^2)$。`B * n_head` 个 `(b, h)` 对中，每一对都要用 `d_head` 列算出 `(T, T)` 的分数矩阵，再把权重乘以它的 `v`，时间是 $O(T^2 d_{head})$，所以注意力的时间是 $O(B \cdot n_{head} \cdot T^2 d_{head}) = O(B T^2 d_{model})$；权重占 $O(B \cdot n_{head} \cdot T^2)$ 的内存。

```python
def multi_head_attention(x: np.ndarray, w_q: np.ndarray, w_k: np.ndarray, w_v: np.ndarray,
                         w_o: np.ndarray, n_head: int, causal: bool = False) -> np.ndarray:
    """x: shape (B, T, d_model). w_q, w_k, w_v, w_o: shape (d_model, d_model), applied as x @ w.
    Head h attends with the columns h * d_head to (h + 1) * d_head - 1 of x @ w_q, x @ w_k and
    x @ w_v, where d_head = d_model // n_head, and writes the same columns. Returns the merged heads
    @ w_o, shape (B, T, d_model). Raises ValueError if n_head does not divide d_model."""
    B, T, d_model = x.shape
    if d_model % n_head:
        raise ValueError("n_head must divide d_model")
    d_head = d_model // n_head

    def split_heads(t):  # (B, T, d_model) => (B, n_head, T, d_head)
        # the reshape cuts each row into n_head consecutive blocks: [b, t, h, c] is column h * d_head + c, one of
        # head h's columns; moving the head axis before time lets Part 1 run on every (b, h) pair at once
        # warning: a reshape straight to (B, n_head, T, d_head) has the right shape and mixes positions into heads
        return t.reshape(B, T, n_head, d_head).transpose(0, 2, 1, 3)

    q, k, v = split_heads(x @ w_q), split_heads(x @ w_k), split_heads(x @ w_v)  # (B, n_head, T, d_head) each
    y = scaled_dot_product_attention(q, k, v, causal)  # (B, n_head, T, d_head)
    # merging inverts split_heads: back to (B, T, n_head, d_head), where one reshape puts [b, t, h, c] into
    # column h * d_head + c, so the output of head h lands in its own columns, and w_o mixes the heads
    merged = y.transpose(0, 2, 1, 3).reshape(B, T, d_model)  # (B, n_head, T, d_head) => (B, T, d_model)
    return merged @ w_o  # (B, T, d_model) @ (d_model, d_model) => (B, T, d_model)
```

在随机输入上，这个实现和 `torch.nn.MultiheadAttention(d_model, n_head, bias=False, batch_first=True)` 的结果一致。对拍时，把 `w_q.T`、`w_k.T`、`w_v.T` 按行堆叠后放进它的 `in_proj_weight`，把 `w_o.T` 放进 `out_proj.weight`，因果 mask 通过 `attn_mask` 传入，其中 `True` 表示屏蔽这个键，和 `visible` 正好相反。这个实现也和按定义逐个序列、逐个头、逐个位置计算的循环版本一致（见验证代码）。

<details>
<summary>English Original</summary>

**The idea.** A head is Part 1 run on its own block of `d_head` columns. Instead of looping over the heads, we
rearrange the projections so that the heads become one more leading axis, run Part 1 once for all the `(b, h)`
pairs, and undo the rearrangement.

**Splitting the heads.** `x @ w_q` puts head `h` in the columns `h * d_head` to `(h + 1) * d_head - 1`. NumPy reads
an array in row-major order, last axis fastest, so reshaping `(B, T, d_model)` to `(B, T, n_head, d_head)` cuts
every row of `d_model` numbers into `n_head` consecutive blocks of `d_head`: the entry `[b, t, h, c]` is column
`h * d_head + c`. Moving the head axis in front of the time axis with `transpose(0, 2, 1, 3)` gives
`(B, n_head, T, d_head)`, where `[b, h]` is the `(T, d_head)` matrix of head `h` in sequence `b`, and Part 1 runs
on every `(b, h)` pair at once, with `(B, n_head)` as its leading axes.

**Why not reshape straight to `(B, n_head, T, d_head)`.** That reshape has the right shape, but it reads the numbers
of a sequence in memory order, one row after another, and cuts them into `n_head` blocks of `T * d_head` numbers.
These blocks run along the rows, so each holds parts of a few positions instead of one column block of every
position: positions are mixed into heads. In the example of the statement, whose weights are the identity, so that
`x @ w_q` is `x`:

```text
x[0]                                [[1, 0, 2, 0], [0, 1, 0, 2]]   token 0, token 1
reshape(1, 2, 2, 2), [0, t]         token 0: [[1, 0], [2, 0]]      token 1: [[0, 1], [0, 2]]
transpose(0, 2, 1, 3), [0, h]       head 0: [[1, 0], [0, 1]]       head 1: [[2, 0], [0, 2]]
wrong reshape(1, 2, 2, 2), [0, h]   head 0: [[1, 0], [2, 0]]       head 1: [[0, 1], [0, 2]]
```

The right split gives head 0 the columns 0 and 1 of both tokens, as the statement asks; the wrong one gives head 0
the two halves of token 0, as if they were two positions.

**Merging.** `y` has the shape `(B, n_head, T, d_head)` of the split. Merging inverts the split:
`transpose(0, 2, 1, 3)` goes back to `(B, T, n_head, d_head)`, and one reshape to `(B, T, d_model)` puts the entry
`[b, t, h, c]` into column `h * d_head + c`, so the output of head `h` lands in its own columns. `w_o` then mixes
the heads.

**Cost.** Each of the four projections multiplies `B * T` rows of `d_model` numbers by a `(d_model, d_model)` matrix,
$O(B T d_{model}^2)$ time. Each of the `B * n_head` pairs computes a `(T, T)` score matrix from `d_head` columns
and multiplies its weights by its `v`, $O(T^2 d_{head})$ time, so the attention takes
$O(B \cdot n_{head} \cdot T^2 d_{head}) = O(B T^2 d_{model})$ time; the weights take $O(B \cdot n_{head} \cdot T^2)$
memory.

On random inputs this matches `torch.nn.MultiheadAttention(d_model, n_head, bias=False,
batch_first=True)` once its `in_proj_weight` holds `w_q.T`, `w_k.T`, `w_v.T` stacked and its
`out_proj.weight` holds `w_o.T`, with the causal mask passed as `attn_mask`, where `True` marks a hidden key, the
opposite of `visible`. It also matches a loop over sequences, heads and positions written from the definitions
(see the checks).

</details>

### 追问

- **用 KV 缓存解码。** 在因果 mask 下，前面位置的键和值不会再变，所以解码器把它们缓存起来，每一步的代价从 $O(T^2)$ 降到 $O(T)$。[Transformer 找 bug](../mle-p1-re-transformer-bug-hunt/README.zh.md) 的 Part 3 用 PyTorch 实现了这个缓存，那一页的 bug 4 展示了把填充值写成 `-1e-9` 的后果。
- **padding mask。** 键的 padding mask 可能让某一行没有任何可见的键。用 $-\infty$ 填充时，这一行的每一项都是 $e^{-\infty} = 0$，softmax 的结果是 `nan`。要么保证每行至少有一个可见的键，要么在 softmax 之后把这样的行置零，并忽略它们的输出。
- **长序列的内存。** 形状为 `(B, n_head, T, T)` 的权重占了大部分内存。FlashAttention 从不存储这些权重：它逐块处理键，维护一个 running max 和重新缩放的累加和，用的正是[流式熵计算](../mle-p1-re-streaming-entropy/README.zh.md) Part 4 里的递推。
- **分组查询注意力**（grouped-query attention）。键和值只有 `n_kv_head < n_head` 个头时，每 `n_head // n_kv_head` 个查询头共用其中一个：在调用 Part 1 之前，用 `np.repeat(k, n_head // n_kv_head, axis=1)` 沿头轴重复 `k` 和 `v`。KV 缓存也按同样的倍数缩小。

<details>
<summary>English Original</summary>

- **Decoding with a KV cache.** Under the causal mask the keys and values of earlier positions never
  change, so a decoder caches them and one step costs $O(T)$ instead of $O(T^2)$.
  [Transformer Bug Hunt](../mle-p1-re-transformer-bug-hunt/README.md#part-3--kv-cache) builds the cache in
  PyTorch, and its bug 4 shows what a fill value of `-1e-9` does.
- **Padding masks.** A key-padding mask can leave a row without any visible key; filled with $-\infty$,
  every term of that row is $e^{-\infty} = 0$ and its softmax is `nan`. Keep one visible key in every
  row, or zero such rows after the softmax and ignore their outputs.
- **Memory for long sequences.** The `(B, n_head, T, T)` weights dominate the memory. FlashAttention
  never stores them: it processes the keys block by block with a running maximum and rescaled sums, the
  recurrence of [Streaming Entropy](../mle-p1-re-streaming-entropy/README.md#part-4--single-pass-online-entropy).
- **Grouped-query attention.** With `n_kv_head < n_head` key and value heads, every group of
  `n_head // n_kv_head` query heads shares one of them: repeat `k` and `v` along the head axis with
  `np.repeat(k, n_head // n_kv_head, axis=1)` before Part 1. The KV cache shrinks by the same factor.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import math

import torch
import torch.nn.functional as F

# part 1 on the example
q_ex = np.array([[1.0, 0.0], [0.0, 1.0], [1.0, 1.0]])
k_ex = np.array([[1.0, 0.0], [1.0, 1.0], [0.0, 1.0]])
v_ex = np.array([[1.0, 2.0], [3.0, 0.0], [0.0, 4.0]])
causal_out = scaled_dot_product_attention(q_ex, k_ex, v_ex, causal=True)
assert np.round(causal_out, 4).tolist() == [[1.0, 2.0], [2.3395, 0.6605], [1.7587, 1.4895]]
assert np.array_equal(causal_out[0], v_ex[0])                   # exactly v[0]: the other weights are 0
full_out = scaled_dot_product_attention(q_ex, k_ex, v_ex)
assert np.round(full_out[0], 4).tolist() == [1.6044, 1.5933] and np.allclose(full_out[2], causal_out[2])
assert np.round(softmax(np.where(np.tril(np.ones((3, 3), dtype=bool)), q_ex @ k_ex.T / math.sqrt(2), -np.inf)),
                4).tolist() == [[1.0, 0.0, 0.0], [0.3302, 0.6698, 0.0], [0.2483, 0.5035, 0.2483]]

# part 2 on the example
x_ex, eye = np.array([[[1.0, 0.0, 2.0, 0.0], [0.0, 1.0, 0.0, 2.0]]]), np.eye(4)
assert np.round(multi_head_attention(x_ex, eye, eye, eye, eye, n_head=2), 4).tolist() == \
       [[[0.6698, 0.3302, 1.8884, 0.1116], [0.3302, 0.6698, 0.1116, 1.8884]]]
assert np.round(multi_head_attention(x_ex, eye, eye, eye, eye, n_head=1), 4).tolist() == \
       [[[0.9241, 0.0759, 1.8483, 0.1517], [0.0759, 0.9241, 0.1517, 1.8483]]]
try:
    multi_head_attention(x_ex, eye, eye, eye, eye, n_head=3)
    raise AssertionError("n_head = 3 does not divide d_model = 4")
except ValueError:
    pass

# scores of size 1e4: the naive softmax is nan, ours gives the one-hot weights
q_big = np.array([[100.0], [-100.0]])                           # d = 1, scores = [[1e4, -1e4], [-1e4, 1e4]]
v_big = np.array([[1.0, 2.0], [3.0, 4.0]])
assert np.array_equal(scaled_dot_product_attention(q_big, q_big, v_big), v_big)
with np.errstate(over="ignore", invalid="ignore"):
    naive = np.exp(q_big @ q_big.T) / np.exp(q_big @ q_big.T).sum(axis=-1, keepdims=True)
    assert np.isnan(naive).any()
    assert np.isnan(softmax(np.full((1, 3), -np.inf))).all()      # a row with no visible key is nan


def attention_loops(x, w_q, w_k, w_v, w_o, n_head, causal):
    # the layer straight from the definitions, with python floats, one sequence, head and position at a time
    B, T, d_model = x.shape
    d_head = d_model // n_head
    out = np.zeros((B, T, d_model))
    for b in range(B):
        Q, K, V = ([[sum(x[b, t, r] * w[r, c] for r in range(d_model)) for c in range(d_model)] for t in range(T)]
                   for w in (w_q, w_k, w_v))
        mixed = [[0.0] * d_model for _ in range(T)]
        for h in range(n_head):
            cols = range(h * d_head, (h + 1) * d_head)
            for i in range(T):
                seen = range(i + 1) if causal else range(T)
                scores = [sum(Q[i][c] * K[j][c] for c in cols) / math.sqrt(d_head) for j in seen]
                exp_scores = [math.exp(s - max(scores)) for s in scores]
                for c in cols:
                    mixed[i][c] = sum(e * V[j][c] for e, j in zip(exp_scores, seen)) / sum(exp_scores)
        for t in range(T):
            for c in range(d_model):
                out[b, t, c] = sum(mixed[t][r] * w_o[r, c] for r in range(d_model))
    return out


def split_heads_wrong(t, n_head):   # the reshape without the transpose: right shape, wrong blocks
    B, T, d_model = t.shape
    return t.reshape(B, n_head, T, d_model // n_head)


rng = np.random.default_rng(0)
for trial in range(60):
    B, T, n_head, d_head = rng.integers(1, 3), rng.integers(1, 6), rng.choice([1, 2, 4]), rng.integers(1, 4)
    d_model, causal = n_head * d_head, bool(trial % 2)
    x = rng.normal(size=(B, T, d_model))
    w_q, w_k, w_v, w_o = (rng.normal(size=(d_model, d_model)) for _ in range(4))
    got = multi_head_attention(x, w_q, w_k, w_v, w_o, n_head, causal)
    assert np.allclose(got, attention_loops(x, w_q, w_k, w_v, w_o, n_head, causal), atol=1e-9)

    # part 1 against torch, with (B, n_head) as leading axes
    q, k, v = (rng.normal(size=(B, n_head, T, d_head)) for _ in range(3))
    want = F.scaled_dot_product_attention(*(torch.tensor(a) for a in (q, k, v)), is_causal=causal).numpy()
    assert np.allclose(scaled_dot_product_attention(q, k, v, causal), want, atol=1e-12)

    # part 2 against torch: in_proj_weight stacks the transposed projections
    layer = torch.nn.MultiheadAttention(d_model, n_head, bias=False, batch_first=True, dtype=torch.float64)
    with torch.no_grad():
        layer.in_proj_weight.copy_(torch.tensor(np.concatenate([w_q.T, w_k.T, w_v.T])))
        layer.out_proj.weight.copy_(torch.tensor(w_o.T))
    mask = torch.triu(torch.ones(T, T, dtype=torch.bool), diagonal=1) if causal else None   # True = hidden
    xt = torch.tensor(x)
    want = layer(xt, xt, xt, attn_mask=mask, need_weights=False)[0].detach().numpy()
    assert np.allclose(got, want, atol=1e-9)

    # one head is part 1 on the projections; a causal layer ignores later tokens
    assert np.allclose(multi_head_attention(x, w_q, w_k, w_v, w_o, 1, causal),
                       scaled_dot_product_attention(x @ w_q, x @ w_k, x @ w_v, causal) @ w_o)
    if causal and T > 1:
        changed = x.copy()
        changed[:, -1] += 1.0
        assert np.allclose(multi_head_attention(changed, w_q, w_k, w_v, w_o, n_head, True)[:, :-1], got[:, :-1])

# the wrong split raises nothing and changes the example's output
y_wrong = scaled_dot_product_attention(*(split_heads_wrong(x_ex, 2) for _ in range(3)))
assert y_wrong.shape == (1, 2, 2, 2)
assert not np.allclose(y_wrong.reshape(1, 2, 4), multi_head_attention(x_ex, eye, eye, eye, eye, n_head=2))
```

</details>

</details>
