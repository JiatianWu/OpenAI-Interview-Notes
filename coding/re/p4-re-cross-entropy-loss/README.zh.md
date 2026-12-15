# 从零实现交叉熵损失

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程（含 ML 概念问答）· NumPy | ★☆☆☆☆ | 中等 | MLE · RE | numpy, numerical-stability, loss-functions, kl-divergence | 4 个部分 |
<!-- meta:end -->

## 题目

输入与记号约定如下：

- `logits`：形状为 `(B, T, V)` 的浮点数组，给出语言模型在 `B` 个序列、每个序列 `T` 个位置上，对 `V` 个词表类别的未归一化得分。
- `targets`：形状为 `(B, T)` 的整数数组，其中 `targets[b, t]` 是该位置正确类别的下标，取值范围为 $[0, V)$。
- 记 $z = \text{logits}[b, t] \in \mathbb{R}^V$，且 $`\mathrm{softmax}(z)_i = e^{z_i} / \sum_k e^{z_k}`$。

单个位置上的*交叉熵损失*（cross-entropy loss）是模型分配给正确类别的负对数概率：

```math
\ell(b, t) = -\log \mathrm{softmax}(z)_{y}, \qquad y = \text{targets}[b, t].
```

用 NumPy 完成下面四个部分。

<details>
<summary>English Original</summary>

`logits` is a float array of shape `(B, T, V)`: the unnormalized scores a language model assigns to `V` vocabulary classes, for each of `T` positions in each of `B` sequences. `targets` is an integer array of shape `(B, T)`; `targets[b, t]` is the id of the correct class at that position, an integer in `[0, V)`. Write $z = \text{logits}[b, t] \in \mathbb{R}^V$ and $`\mathrm{softmax}(z)_i = e^{z_i} / \sum_k e^{z_k}`$. The *cross-entropy loss* at one position is the negative log-probability the model assigns to the correct class:

$$\ell(b, t) = -\log \mathrm{softmax}(z)\_{y}, \qquad y = \text{targets}[b, t].$$

Complete the following four parts in NumPy.

</details>

### Part 1 —— 数值稳定的交叉熵

实现 `cross_entropy(logits, targets)`，返回 $\ell(b, t)$ 在全部 $B \times T$ 个位置上的均值。logits 大到 `1000.0` 时，函数也必须返回有限且正确的值。从下面的骨架开始写：

```python
import numpy as np


def cross_entropy(logits: np.ndarray, targets: np.ndarray) -> float:
    """logits: shape (B, T, V) float array of per-position class scores. targets: shape (B, T) int
    array, each entry a class id in [0, V). Returns the mean of -log softmax(logits)[b, t, targets[b, t]]
    over all B * T positions. Must stay finite and correct for logits as large as 1000."""
    raise NotImplementedError
```

例如，取 $B = 1$、$`T = 2`$、$`V = 3`$：

```text
logits  = [[[2.0, 1.0, 0.1],
            [0.0, 0.0, 5.0]]]
targets = [[0, 2]]
```

`cross_entropy(logits, targets)` 返回约 `0.2152`。

<details>
<summary>English Original</summary>

Implement `cross_entropy(logits, targets)`, returning the mean of $\ell(b, t)$ over all $B \times T$ positions. The function must stay finite and correct for logits as large as `1000.0`.

Example, with $B = 1$, $T = 2$, $V = 3$:

```text
logits  = [[[2.0, 1.0, 0.1],
            [0.0, 0.0, 5.0]]]
targets = [[0, 2]]
```

`cross_entropy(logits, targets)` returns approximately `0.2152`.

</details>

### Part 2 —— 用 mask 排除部分位置

实现 `cross_entropy_masked(logits, targets, mask)`，在 Part 1 的基础上引入掩码数组 `mask`：

- `mask` 形状为 `(B, T)`，元素为 `0`/`1` 整数或布尔值。
- 若某位置**被 mask（即 `mask[b, t] == 0`）**——例如 batch 中较短序列末尾的 padding——则该位置不计入损失。
- 在被 mask（即 `mask == 0`）的位置上，`targets[b, t]` 可能是任意整数（包括落在 $[0, V)$ 之外的越界值），实现时绝不能将其作为有效下标读取。
- 计算 $\ell(b, t)$ 的均值时，分母只取未被 mask（即 `mask == 1`）的位置个数，而不是 $B \times T$。
- 如果所有位置都被 mask（即全部 `mask == 0`），直接返回 `0.0`。

```py
def cross_entropy_masked(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray) -> float:
    """Same contract as cross_entropy, except positions with mask == 0 (shape (B, T), 0/1 or bool) are
    excluded from both the sum and the count in the mean. targets at a masked position may be any
    integer, including a value outside [0, V). Returns 0.0 when every position is masked."""
```

例如，在 Part 1 的例子后面加上第三个位置，它被 mask 掉，target 故意越界：

```text
logits  = [[[2.0, 1.0, 0.1],
            [0.0, 0.0, 5.0],
            [1.0, 1.0, 1.0]]]
targets = [[0, 2, 7]]
mask    = [[1, 1, 0]]
```

`cross_entropy_masked(logits, targets, mask)` 返回与 Part 1 相同的 `0.2152`，因为第三个位置不计入。

<details>
<summary>English Original</summary>

`mask` is an array of shape `(B, T)`, holding either `0`/`1` integers or booleans; `mask[b, t] == 0` marks a position — for example padding at the end of a shorter sequence in the batch — that must not contribute to the loss. At such a position `targets[b, t]` may hold any integer, including a value outside `[0, V)`, and it must not be read. Implement `cross_entropy_masked(logits, targets, mask)`: the mean of $\ell(b, t)$ now divides only by the number of positions with `mask == 1`, not by $B \times T$. If every position is masked, return `0.0`.

Example, extending Part 1's example with a third, masked position whose target is deliberately out of range:

```text
logits  = [[[2.0, 1.0, 0.1],
            [0.0, 0.0, 5.0],
            [1.0, 1.0, 1.0]]]
targets = [[0, 2, 7]]
mask    = [[1, 1, 0]]
```

`cross_entropy_masked(logits, targets, mask)` returns the same `0.2152` as Part 1, since the third position does not count.

</details>

### Part 3 —— 标签平滑

使用*标签平滑*（label smoothing）时，未被 mask（即 `mask == 1`）的位置所用的目标分布不再是把全部概率质量集中在类别 $y$ 上的 one-hot 分布，而是：

```math
p = (1 - \varepsilon) \cdot \text{one-hot}(y) + \frac{\varepsilon}{V} \mathbf{1}, \qquad y = \text{targets}[b, t],
```

实现 `cross_entropy_smoothed(logits, targets, mask, label_smoothing)`，具体约定如下：

- $\varepsilon \in [0, 1)$ 对应参数 `label_smoothing`，$`\mathbf{1} \in \mathbb{R}^V`$ 是全 1 向量。
- 单个位置上的损失从 $`-\log \mathrm{softmax}(z)_y`$ 变为 $`-\sum_v p_v \log \mathrm{softmax}(z)_v`$。
- mask 的约定与 Part 2 完全相同：被 mask（即 `mask == 0`）的位置不计入求和与分母，且不读取其 target。
- 当 `label_smoothing = 0.0` 时，结果必须与 `cross_entropy_masked` 完全一致。

```py
def cross_entropy_smoothed(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                            label_smoothing: float) -> float:
    """Same contract as cross_entropy_masked, plus label smoothing with parameter label_smoothing = eps:
    the target distribution at an unmasked position is (1 - eps) * one_hot(targets[b, t]) + eps / V."""
```

在 Part 2 的例子上取 `label_smoothing = 0.2`，`cross_entropy_smoothed` 返回约 `0.6452`。

<details>
<summary>English Original</summary>

With *label smoothing*, the target distribution used at an unmasked position is no longer the one-hot distribution on `targets[b, t]` (the distribution with all its mass on class $y$), but

$$p = (1 - \varepsilon) \cdot \text{one-hot}(y) + \frac{\varepsilon}{V} \mathbf{1}, \qquad y = \text{targets}[b, t],$$

where $\varepsilon \in [0, 1)$ is `label_smoothing` and $\mathbf{1} \in \mathbb{R}^V$ is the all-ones vector. The loss at that position becomes $`-\sum_v p_v \log \mathrm{softmax}(z)_v`$ instead of $`-\log \mathrm{softmax}(z)_y`$. Implement `cross_entropy_smoothed(logits, targets, mask, label_smoothing)` with the same masking contract as Part 2; `label_smoothing = 0.0` must reproduce `cross_entropy_masked` exactly.

On the example of Part 2 with `label_smoothing = 0.2`, `cross_entropy_smoothed` returns approximately `0.6452`.

</details>

### Part 4 —— 交叉熵、KL 散度与梯度

固定一个位置 $(b, t)$，记 $p$ 为这个位置使用的目标分布（Part 1–2 里是 one-hot，Part 3 里是平滑后的分布），记 $q = \mathrm{softmax}(z)$ 为模型的预测分布，于是 $\ell(b, t) = H(p, q) = -\sum_v p_v \log q_v$。

**(a)** 推导 $H(p, q) = H(p) + \mathrm{KL}(p \Vert q)$，其中 $p$ 的熵是 $H(p) = -\sum_v p_v \log p_v$，KL 散度是 $\mathrm{KL}(p \Vert q) = \sum_v p_v \log(p_v / q_v)$。用这个恒等式解释：为什么目标是 one-hot 时，关于 `logits` 最小化损失（优化 `logits`）就是在最小化 $\mathrm{KL}(p \Vert q)$。

**(b)** 加入标签平滑（$`\varepsilon > 0`$）后，给出 $H(p)$ 的闭式表达式，并指出：无论 `logits` 怎么取，Part 3 的损失在这个位置上都不可能低于哪个值。用数值验证这个下界。

**(c)** 对 Part 3 的损失推导 $\partial \ell(b, t) / \partial z$（`label_smoothing = 0` 且所有位置都未被 mask 时，这个损失退化为 Part 1 的损失）。然后实现 `cross_entropy_grad`：返回均值损失对 `logits` 每个元素的梯度，形状为 `(B, T, V)`，需计入 mask 以及除以未被 mask 的位置数带来的影响；被 mask（即 `mask == 0`）的位置上，梯度那一行全为 0。

```py
def cross_entropy_grad(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                        label_smoothing: float) -> np.ndarray:
    """Gradient of cross_entropy_smoothed(logits, targets, mask, label_smoothing) with respect to
    logits, shape (B, T, V). The gradient row at a masked position is all zero."""
```

分别用中心有限差分和自动微分验证结果。

<details>
<summary>English Original</summary>

Fix a position $(b, t)$ and write $p$ for the target distribution used there (one-hot in Parts 1–2, the smoothed distribution of Part 3) and $q = \mathrm{softmax}(z)$ for the model's predicted distribution, so that $\ell(b, t) = H(p, q) = -\sum_v p_v \log q_v$.

**(a)** Derive $H(p, q) = H(p) + \mathrm{KL}(p \Vert q)$, where $H(p) = -\sum_v p_v \log p_v$ is the entropy of $p$ and $\mathrm{KL}(p \Vert q) = \sum_v p_v \log(p_v / q_v)$ is the KL divergence. Use the identity to explain why, with one-hot targets, minimizing the loss over `logits` is exactly minimizing $\mathrm{KL}(p \Vert q)$.

**(b)** With label smoothing ($\varepsilon > 0$), give a closed-form expression for $H(p)$ and state the value the loss of Part 3 can no longer go below at that position, no matter how `logits` is chosen. Check the bound numerically.

**(c)** Derive $\partial \ell(b, t) / \partial z$ for the loss of Part 3 (which reduces to Part 1's when `label_smoothing = 0` and every position is unmasked), and implement `cross_entropy_grad`, returning the gradient of the mean loss with respect to every entry of `logits`, including the effect of masking and of dividing by the count of unmasked positions.

Verify the result against central finite differences and against automatic differentiation.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认三点：

- **全 mask 时的返回值**：所有位置都被 mask（即全部 `mask == 0`）时返回 `0.0` 是一种设计选择；同样的情况下，`torch.nn.functional.cross_entropy(..., reduction='mean')` 返回 `nan`（`0 / 0`）。
- **标签平滑的分配方式**：这里的标签平滑把 $\varepsilon$ 均匀分给全部 $V$ 个类别（包括目标类别自己），而不是只分给其余 $V - 1$ 个类别；两种定义都有人用，PyTorch 的 `label_smoothing` 参数采用的是前者。
- **输入形式**：确认输入是未归一化的 `logits`（本题的设定），还是已经归一化的概率。

如果输入是形状为 `(B, T, V)` 的概率数组 `probs`，就没有最大值可以平移：损失是目标类别那一项的 $-\log$，通常写成 `-np.log(np.clip(chosen, eps, 1.0))`（`eps` 如 `1e-12`）。已经舍入成 `0` 的概率会让 `log` 返回 `-inf`；clip 虽把损失封顶在有限值 `-log(eps)`，但真实的损失值已经无法恢复。对 logits 做 log-softmax（Part 1）全程不显式构造概率，因此在 `probs` 会下溢的地方依然保持精确：logits 为 `[0, -800]`、目标为 1 时，`cross_entropy` 返回真实的损失 800，而 clip 后的概率只给出 $-\log 10^{-12} \approx 27.6$（见验证代码）。

<details>
<summary>English Original</summary>

Three points worth confirming before coding:

- **The value when every position is masked.** Returning `0.0` then is a choice: `torch.nn.functional.cross_entropy(..., reduction='mean')` returns `nan` (`0 / 0`) in that same situation.
- **How label smoothing is spread.** Here it spreads $\varepsilon$ over all $V$ classes, including the target class itself, rather than only over the other $V - 1$ classes. Both are choices, and PyTorch's `label_smoothing` argument follows the first one.
- **The form of the input.** Whether the input is logits, as assumed, or already probabilities.

If it is a probability array `probs` of shape `(B, T, V)`, there is no maximum to shift: the loss is $-\log$ of the entry at the target class, computed as `-np.log(np.clip(chosen, eps, 1.0))` with a small `eps` such as `1e-12`. A probability that already rounded to `0` makes `log` return `-inf`, and the clip caps the loss at the finite value `-log(eps)` instead of recovering the true value. Log-softmax of logits (Part 1) never forms a probability, so it stays exact where `probs` would underflow: for the logits `[0, -800]` with target 1, `cross_entropy` returns the true loss 800, while the clipped probability gives $-\log 10^{-12} \approx 27.6$ (see the checks).

</details>

### Part 1

记 $z = \text{logits}[b, t]$、$`y = \text{targets}[b, t]`$、$`m = \max_v z_v`$。因为 $e^{z_v} = e^m e^{z_v - m}$，所以

$$\log \sum_v e^{z_v} = m + \log \sum_v e^{z_v - m}.$$

每个指数 $z_v - m$ 都 $\le 0$，并且取最大值的那一项正好是 $0$，所以不论 $z$ 的量级多大，右边的和总在 $[1, V]$ 之内：既不会溢出，也不会下溢成零。损失是 $`\ell = -(z_y - m) + \log \sum_v e^{z_v - m}`$，它从不对概率调用 `log`，只对这个有界的和调用。例子里两个位置的损失分别是 $\ell = 0.4170$ 和 $0.0134$，平均为 0.2152。

`_log_softmax` 取最大值时用了 `keepdims=True`，所以最大值保持形状 `(B, T, 1)`，每一行减去的都是自己的最大值。去掉它，最大值的形状变成 `(B, T)`，广播时会和最后两个轴对齐；当 `T == V` 时，这样可能不报错，却悄悄减去了错误的最大值。然后 `np.take_along_axis` 在每个位置取出目标类别那一项。

```python
import numpy as np


def _log_softmax(logits: np.ndarray) -> np.ndarray:
    """Numerically stable log-softmax along the last axis."""
    # log softmax(z)_v = log(exp(z_v) / sum_k exp(z_k)) = z_v - log(sum_k exp(z_k))
    # we factor out m = max(z), since exp(z_k) = exp(m) * exp(z_k - m):
    #   log(sum_k exp(z_k)) = m + log(sum_k exp(z_k - m))    (the log-sum-exp trick)
    # so log softmax(z)_v = (z_v - m) - log(sum_k exp(z_k - m))
    # every z_k - m <= 0, and it is 0 at the max, so each exp(z_k - m) is in [0, 1] and at least one is 1:
    # the sum is in [1, V], it can neither overflow nor reach 0, and log is only ever taken of this sum
    z = logits.astype(np.float64)
    z = z - z.max(axis=-1, keepdims=True)  # warning: keepdims=True, else it broadcasts along the wrong axis when T == V
    return z - np.log(np.sum(np.exp(z), axis=-1, keepdims=True))


def cross_entropy(logits: np.ndarray, targets: np.ndarray) -> float:
    """logits: shape (B, T, V) float array of per-position class scores. targets: shape (B, T) int
    array, each entry a class id in [0, V). Returns the mean of -log softmax(logits)[b, t, targets[b, t]]
    over all B * T positions. Must stay finite and correct for logits as large as 1000."""
    # with z = logits[b, t], y = targets[b, t] and m = max(z), as in _log_softmax:
    #   l(b, t) = -log softmax(z)_y = -(z_y - m) + log(sum_v exp(z_v - m)), and log never sees a probability
    log_probs = _log_softmax(logits)                                      # (..., V)
    chosen = np.take_along_axis(log_probs, targets[..., None], axis=-1)   # (..., 1)
    return float(-np.mean(chosen))  # warning: never softmax first and log afterwards, log(0) gives -inf
```

<details>
<summary>English Original</summary>

Write $z = \text{logits}[b, t]$, $y = \text{targets}[b, t]$, and $m = \max_v z_v$. Since $e^{z_v} = e^m e^{z_v - m}$,

$$\log \sum_v e^{z_v} = m + \log \sum_v e^{z_v - m}.$$

Every exponent $z_v - m$ is $\le 0$ and the one at $v = \arg\max$ is exactly $0$, so the sum on the right always lies in $[1, V]$, whatever the scale of $z$: it can neither overflow nor underflow to zero. The loss is $\ell = -(z_y - m) + \log \sum_v e^{z_v - m}$, which never calls `log` on a probability — only on this bounded sum. In the example the two positions give $\ell = 0.4170$ and $0.0134$, whose mean is 0.2152.

`_log_softmax` takes the maximum with `keepdims=True`, so the maxima keep the shape `(B, T, 1)` and every row subtracts its own maximum. Without it they have shape `(B, T)`, and broadcasting lines them up with the last two axes instead; when `T == V` this can run without an error and silently subtract the wrong maxima. `np.take_along_axis` then picks the entry of the target class at every position.

</details>

### Part 2

把 `mask` 转为布尔数组（`valid = mask.astype(bool)`）并直接取出 `logits[valid]` 和 `targets[valid]`，一步即可满足全部要求：

- **只对有效位置求平均**：被 mask（`mask == 0`）的位置自动从求和与计数中排除；若全部为 `False` 则直接返回 `0.0`。
- **完全不触碰无效位置的 target 与 logit**：既不会读取越界 target，也不会对被 mask 位置的 logit 做运算（避免 padded logit 含 `NaN` 或 `Inf` 时触发 `nan * 0 = nan`）。
- **直接复用 Part 1**：布尔索引筛出形状为 `(N, V)` 与 `(N,)` 的切片后，直接调用 Part 1 的 `cross_entropy` 即可。

转换成布尔数组这一步不能省：用元素为 0 和 1 的整数数组做索引是*花式索引*（fancy indexing），每个元素会被当作批次轴上的下标，而不是“保留”标记（验证代码比较了整数 mask 和布尔 mask 的结果）。

```python
def cross_entropy_masked(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray) -> float:
    """Same contract as cross_entropy, except positions with mask == 0 (shape (B, T), 0/1 or bool) are
    excluded from both the sum and the count in the mean. targets at a masked position may be any
    integer, including a value outside [0, V). Returns 0.0 when every position is masked."""
    # we need (sum of l(b, t) over the N positions with mask == 1) / N, which is Part 1's mean over those N rows
    valid = mask.astype(bool)
    if not np.any(valid):
        return 0.0
    # boolean indexing selects only valid positions (N, V) and (N,), never touching masked targets or logits
    return cross_entropy(logits[valid], targets[valid])
```

<details>
<summary>English Original</summary>

Converting `mask` to a boolean array (`valid = mask.astype(bool)`) and indexing `logits[valid]` and `targets[valid]` handles both requirements in one step: masked positions are dropped from both the sum and the count, their targets are never read, and their logits are never evaluated (avoiding `nan * 0 = nan` if padded logits contain `NaN` or `Inf`). When `valid` is all `False`, return `0.0`; otherwise Part 1's `cross_entropy` applies directly to the `(N, V)` and `(N,)` slices. The conversion matters: indexing with an integer array of 0s and 1s would be fancy indexing, which reads each entry as an index along the batch axis instead of a keep flag (the checks compare an int mask with a bool mask).

</details>

### Part 3

记 $`q_v = \mathrm{softmax}(z)_v`$，把 $`p = (1 - \varepsilon)\,\text{one-hot}(y) + (\varepsilon / V)\mathbf{1}`$ 代入 $-\sum_v p_v \log q_v$，得到

$$-\sum_v p_v \log q_v = -(1 - \varepsilon) \log q_y - \frac{\varepsilon}{V} \sum_v \log q_v = -(1 - \varepsilon) \log q_y - \varepsilon \cdot \overline{\log q},$$

其中 $\overline{\log q} = \frac{1}{V}\sum_v \log q_v$ 是 $\log q_v$ 在整个词表上的简单平均。两项都直接来自 `log_probs = _log_softmax(logits[valid])`：$`-\log q_y`$ 是 `nll`，$`-\overline{\log q}`$ 是 `smooth_loss`，两者按 `(1.0 - label_smoothing) * nll + label_smoothing * smooth_loss` 组合，全程不会构造 $(B, T, V)$ 的目标张量。例子里两个有效位置的 `nll` 分别是 0.4170 和 0.0134，`smooth_loss` 分别是 1.3837 和 3.3467，所以 $\varepsilon = 0.2$ 时两者的损失是 0.6104 和 0.6801，平均为 0.6452。平滑对自信的第二个位置影响最大：它给另外两个类别的对数概率都是 $-5.01$。

```python
def cross_entropy_smoothed(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                            label_smoothing: float) -> float:
    """Same contract as cross_entropy_masked, plus label smoothing with parameter label_smoothing = eps:
    the target distribution at an unmasked position is (1 - eps) * one_hot(targets[b, t]) + eps / V."""
    # at one position, with q = softmax(z), eps = label_smoothing and p = (1 - eps) * one_hot(y) + eps / V:
    # -sum_v p_v * log(q_v) = -(1 - eps) * log(q_y) - (eps / V) * sum_v log(q_v)    (one_hot(y) is 0 except at y)
    #   = (1 - eps) * (-log(q_y)) + eps * (-mean_v log(q_v))                        (sum_v / V = mean_v)
    #   = (1 - eps) * nll + eps * smooth_loss, averaged over the N valid positions as in Part 2
    valid = mask.astype(bool)
    if not np.any(valid):
        return 0.0
    log_probs = _log_softmax(logits[valid])                               # (N, V)
    nll = -log_probs[np.arange(len(log_probs)), targets[valid]]           # (N,)
    smooth_loss = -np.mean(log_probs, axis=-1)                            # (N,), no (B, T, V) target tensor is built
    return float(np.mean((1.0 - label_smoothing) * nll + label_smoothing * smooth_loss))
```

在随机生成的 batch 上，结果与 `torch.nn.functional.cross_entropy(..., ignore_index=-100, label_smoothing=eps, reduction='mean')` 一致，其中被 mask（即 `mask == 0`）的位置用 `ignore_index` 标记。所以 PyTorch 的分母同样是未被忽略的位置个数，而不是 $B \times T$。

<details>
<summary>English Original</summary>

Write $`q_v = \mathrm{softmax}(z)_v`$ and substitute $`p = (1 - \varepsilon)\,\text{one-hot}(y) + (\varepsilon / V)\mathbf{1}`$ into $-\sum_v p_v \log q_v$:

$$-\sum_v p_v \log q_v = -(1 - \varepsilon) \log q_y - \frac{\varepsilon}{V} \sum_v \log q_v = -(1 - \varepsilon) \log q_y - \varepsilon \cdot \overline{\log q},$$

where $\overline{\log q} = \frac{1}{V}\sum_v \log q_v$ is the plain mean of $\log q_v$ over the vocabulary. Both terms come from `log_probs = _log_softmax(logits[valid])`: $-\log q_y$ is `nll` and $-\overline{\log q}$ is `smooth_loss`, combined as `(1.0 - label_smoothing) * nll + label_smoothing * smooth_loss` without ever building a $(B, T, V)$ target tensor. In the example the two valid positions have `nll` 0.4170 and 0.0134 and `smooth_loss` 1.3837 and 3.3467, so with $\varepsilon = 0.2$ their losses are 0.6104 and 0.6801, whose mean is 0.6452. Smoothing costs the confident second position the most: it puts log-probability $-5.01$ on each of the two other classes.

On random batches this matches `torch.nn.functional.cross_entropy(..., ignore_index=-100, label_smoothing=eps, reduction='mean')` with the masked positions marked by `ignore_index`. PyTorch's divisor is therefore also the count of non-ignored positions, not $B \times T$.

</details>

### Part 4

**(a)** 因为 $-\log q_v = -\log p_v + \log(p_v / q_v)$，两边乘以 $p_v$ 再对 $v$ 求和，得到

$$H(p, q) = -\sum_v p_v \log q_v = -\sum_v p_v \log p_v + \sum_v p_v \log \frac{p_v}{q_v} = H(p) + \mathrm{KL}(p \Vert q).$$

对 one-hot 的 $p$，$`H(p)`$ 恒为 $0$：$`v = y`$ 那一项是 $-1 \cdot \log 1 = 0$，其余每一项都有 $p_v = 0$。$`H(p)`$ 完全不依赖 `logits`，依赖 `logits` 的只有 $q$，所以 $\ell(b, t) = H(p, q)$ 和 $\mathrm{KL}(p \Vert q)$ 其实是 `logits` 的同一个函数，只差常数 $0$。关于 `logits` 最小化损失（优化 `logits`），就是在最小化 $\mathrm{KL}(p \Vert q)$。

**(b)** 加入标签平滑后，Part 3 的目标分布 $p$ 同样不依赖 `logits`，所以 $H(p)$ 仍是一个与 `logits` 无关的常数，只是这次是正数。目标类别的概率是 $p_y = (1 - \varepsilon) + \varepsilon/V$，其余 $V - 1$ 个类别各是 $\varepsilon/V$，所以

$$H(p) = -\Bigl[(1 - \varepsilon) + \tfrac{\varepsilon}{V}\Bigr] \log\Bigl[(1 - \varepsilon) + \tfrac{\varepsilon}{V}\Bigr] - (V - 1) \cdot \frac{\varepsilon}{V} \log \frac{\varepsilon}{V}.$$

$\mathrm{KL}(p \Vert q) \ge 0$，当且仅当 $q = p$ 时取等号。这个等号可以取到，因为 softmax 能等于任何各分量都严格为正的分布（取 `logits = log(p)` 即可；`logits` 加上任意常数都不影响 softmax）。所以 $H(p)$ 正是这个位置上损失的下确界：目标是 one-hot 时，损失可以趋近 `0`，但不会低于 `0`；加了平滑之后，损失不会低于 $H(p) > 0$。$`H(p)`$ 只取决于 $V$ 和 $\varepsilon$，与哪个类别是目标无关，所以在 Part 3 的例子里（$`V = 3`$、$`\varepsilon = 0.2`$），两个位置的 $H(p)$ 都约为 0.4851，它们的平均也是：低于 Part 3 的例子在某一组具体 `logits` 下算出的 `0.6452`。

**(c)** 由 $\log q_j = z_j - \log \sum_k e^{z_k}$，再加上 $\log \sum_k e^{z_k}$ 对 $z_i$ 的导数是 $e^{z_i} / \sum_k e^{z_k} = q_i$，得到 $\partial \log q_j / \partial z_i = \delta_{ij} - q_i$，于是

$`\displaystyle \frac{\partial H(p, q)}{\partial z_i} = -\sum_j p_j \frac{\partial \log q_j}{\partial z_i} = -\sum_j p_j(\delta_{ij} - q_i) = -p_i + q_i \sum_j p_j = q_i - p_i,`$

这里用到了 $\sum_j p_j = 1$，以及 $p$ 不依赖 $z$。对 $N$ 个未被 mask 的位置取平均，会把这些位置的梯度都乘以 $1/N$；被 mask 的位置不在损失里，贡献零向量。`cross_entropy_grad` 不需要额外分配 $(B, T, V)$ 的目标张量：

1. `probs = np.exp(_log_softmax(logits[valid]))` 只在 $N$ 个有效位置上算出 $q$；
2. `g = probs - label_smoothing / V` 在所有位置减去 $p$ 的均匀部分 $\varepsilon / V$，带下标的 `-=` 再在每个目标类别处减去 one-hot 部分 $1 - \varepsilon$，于是 `g` 就是 $q - p$；
3. `grad[valid] = g / n_valid` 把这些行写回零初始化的 `grad`，所以被 mask 的行保持为零，即使它们的 logits 是 `NaN` 或 `Inf`。

以例子的第二个位置为例，$`\varepsilon = 0.2`$：$`q = (0.0066, 0.0066, 0.9867)`$，$`p = (0.0667, 0.0667, 0.8667)`$，所以 $q - p = (-0.0600, -0.0600, 0.1200)$，再除以 $N = 2$，得到梯度的这一行 $(-0.0300, -0.0300, 0.0600)$。目标类别上的分量为正，说明梯度下降会把这个 logit 调低：比 $p_y = 1 - \varepsilon + \varepsilon / V$ 更自信的预测，会被平滑往回拉。

```python
def cross_entropy_grad(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                        label_smoothing: float) -> np.ndarray:
    """Gradient of cross_entropy_smoothed(logits, targets, mask, label_smoothing) with respect to
    logits, shape (B, T, V). The gradient row at a masked position is all zero."""
    # per token: H(p, q) = -sum_j p_j * log(q_j), where q = softmax(z) and p = (1 - eps) * one_hot(y) + eps / V
    # log(q_j) = z_j - log(sum_k exp(z_k)), and d log(sum_k exp(z_k))/dz_i = exp(z_i) / sum_k exp(z_k) = q_i, so
    #   d log(q_j)/dz_i = delta_ij - q_i              (delta_ij = 1 if i == j, else 0)
    # dH(p, q)/dz_i = -sum_j p_j * d log(q_j)/dz_i    (p does not depend on z)
    #   = -sum_j p_j * (delta_ij - q_i)
    #   = -p_i + q_i * sum_j p_j
    #   = q_i - p_i                                   (sum_j p_j = 1)
    # the mean over N valid tokens scales valid rows by 1 / N; masked rows are not in the loss, so they stay zero
    grad = np.zeros_like(logits, dtype=np.float64)
    valid = mask.astype(bool)
    n_valid = int(valid.sum())
    if n_valid == 0:
        return grad
    V = logits.shape[-1]
    probs = np.exp(_log_softmax(logits[valid]))                           # predicted softmax q, shape (N, V)
    g = probs - label_smoothing / V                                       # subtract uniform smoothing term eps / V
    g[np.arange(n_valid), targets[valid]] -= (1.0 - label_smoothing)      # subtract one-hot term (1 - eps)
    grad[valid] = g / n_valid
    return grad
```

<details>
<summary>English Original</summary>

**(a)** Since $-\log q_v = -\log p_v + \log(p_v / q_v)$, multiplying by $p_v$ and summing over $v$ gives

$$H(p, q) = -\sum_v p_v \log q_v = -\sum_v p_v \log p_v + \sum_v p_v \log \frac{p_v}{q_v} = H(p) + \mathrm{KL}(p \Vert q).$$

For a one-hot $p$, $H(p) = 0$ identically: the term at $v = y$ is $-1 \cdot \log 1 = 0$, and every other term has $p_v = 0$. $H(p)$ does not depend on `logits` at all — only $q$ does — so $\ell(b, t) = H(p, q)$ and $\mathrm{KL}(p \Vert q)$ are literally the same function of `logits`, off by the constant $0$. Minimizing the loss over `logits` is minimizing $\mathrm{KL}(p \Vert q)$.

**(b)** With label smoothing, the target $p$ of Part 3 still does not depend on `logits`, so $H(p)$ is again a `logits`-independent constant, but now a positive one. The target class has $p_y = (1 - \varepsilon) + \varepsilon/V$ and each of the other $V - 1$ classes $\varepsilon/V$, so

$$H(p) = -\Bigl[(1 - \varepsilon) + \tfrac{\varepsilon}{V}\Bigr] \log\Bigl[(1 - \varepsilon) + \tfrac{\varepsilon}{V}\Bigr] - (V - 1) \cdot \frac{\varepsilon}{V} \log \frac{\varepsilon}{V}.$$

$\mathrm{KL}(p \Vert q) \ge 0$, with equality iff $q = p$, which is reachable because softmax can equal any distribution with strictly positive entries (take `logits = log(p)`, up to an additive constant that softmax cancels). So $H(p)$ is exactly the infimum of the loss at that position: with a one-hot target it can approach but never go below `0`, and with smoothing it can never go below $H(p) > 0$. $H(p)$ depends only on $V$ and $\varepsilon$, not on which class is the target, so in the example of Part 3 ($V = 3$, $\varepsilon = 0.2$) both positions have $H(p) \approx 0.4851$, and so does their mean: below the `0.6452` that Part 3's example computed for one particular choice of `logits`.

**(c)** Since $\log q_j = z_j - \log \sum_k e^{z_k}$, and the derivative of $\log \sum_k e^{z_k}$ with respect to $z_i$ is $e^{z_i} / \sum_k e^{z_k} = q_i$, we get $\partial \log q_j / \partial z_i = \delta_{ij} - q_i$. Then

$$\frac{\partial H(p, q)}{\partial z_i} = -\sum_j p_j \frac{\partial \log q_j}{\partial z_i} = -\sum_j p_j(\delta\_{ij} - q_i) = -p_i + q_i \sum_j p_j = q_i - p_i,$$

using $\sum_j p_j = 1$ and that $p$ does not depend on $z$. Averaging over $N$ unmasked positions scales every one of their gradients by $1/N$, and a masked position, which is not in the loss, contributes the zero vector. `cross_entropy_grad` builds this without allocating a $(B, T, V)$ target tensor:

1. `probs = np.exp(_log_softmax(logits[valid]))` is $q$ at the $N$ valid positions only;
2. `g = probs - label_smoothing / V` subtracts the uniform part $\varepsilon / V$ of $p$ everywhere, and the indexed `-=` subtracts the one-hot part $1 - \varepsilon$ at each target class, so `g` is $q - p$;
3. `grad[valid] = g / n_valid` scatters the rows back into a zero-initialized `grad`, so masked rows stay zero, even when their logits are `NaN` or `Inf`.

At the second position of the example, with $\varepsilon = 0.2$: $q = (0.0066, 0.0066, 0.9867)$ and $p = (0.0667, 0.0667, 0.8667)$, so $q - p = (-0.0600, -0.0600, 0.1200)$, and dividing by $N = 2$ gives the gradient row $(-0.0300, -0.0300, 0.0600)$. The positive entry at the target class means that a gradient step lowers that logit: smoothing pushes back on a prediction more confident than $p_y = 1 - \varepsilon + \varepsilon / V$.

</details>

### 追问

- **为什么不是“乘 0 后除以 `B * T`”。** 两种做法只在没有位置被 mask 时结果相同。一旦不同 batch 里被 mask（`mask == 0`）的位置比例不同（padding 多少不一样），除以 `B * T` 会让 padding 多的 batch 有效梯度变小；而除以未被 mask 的位置数，每个真实 token 的贡献大小都一样，不受旁边有多少 padding 影响。
- **按 token 平均与按序列平均。** 像上面那样对所有未被 mask 的 token 取平均，较长的序列在损失里的总权重更大；先对每个序列分别求平均，再对这 $B$ 个数取平均，则每个序列权重相同，与长度无关。
- **`float16` 下的 log-sum-exp。** 减去最大值就不会溢出（`float16` 的 `exp` 在 $z \approx 11.09$ 以上会溢出），但 $e^{z_v - m} < 6 \times 10^{-8}$ 的项会变成 `0`，而且 12 附近相邻两个可表示的数相差约 `0.008`。所以混合精度训练通常用 `float32` 计算这一步。
- **标签平滑对校准的影响。** 因为损失的下界是 $H(p) > 0$ 而不是 `0`，训练不再把 `logits` 推向 $\pm\infty$ 来让目标类别的预测概率趋近 `1`，这往往会让模型的置信度更贴近它的准确率。
- **与 `log_softmax` + `nll_loss` 的关系。** PyTorch 文档把 `nn.CrossEntropyLoss` 描述为一步完成的 `LogSoftmax` 加 `NLLLoss`；`cross_entropy(logits, y)` 与 `nll_loss(log_softmax(logits, dim=-1), y)` 在浮点精度内一致。

<details>
<summary>English Original</summary>

- **Why not scale by `0` and divide by `B * T` instead.** The two only agree when nothing is masked; once the fraction of masked positions varies across batches (different amounts of padding), dividing by `B * T` shrinks the effective gradient for batches with more padding, while dividing by the unmasked count keeps every real token's contribution the same size regardless of how much padding sits next to it.
- **Per-token vs. per-sequence averaging.** Averaging over every unmasked token, as above, gives longer sequences more total weight in the loss; averaging each sequence first and then averaging those $B$ numbers gives every sequence equal weight regardless of its length.
- **`float16` and log-sum-exp.** Subtracting the maximum removes the overflow (`exp` in `float16` overflows above $z \approx 11.09$), but terms with $e^{z_v - m} < 6 \times 10^{-8}$ become `0` and values near 12 are spaced about `0.008` apart. Mixed-precision training therefore usually computes this step in `float32`.
- **Label smoothing and calibration.** Because the loss floor is $H(p) > 0$ rather than $0$, training no longer pushes `logits` towards $\pm\infty$ to drive the predicted probability of the target to `1`, which tends to make the model's confidence track its accuracy more closely.
- **Relation to `log_softmax` + `nll_loss`.** PyTorch documents `nn.CrossEntropyLoss` as `LogSoftmax` followed by `NLLLoss` in one step, and `cross_entropy(logits, y)` agrees with `nll_loss(log_softmax(logits, dim=-1), y)` to floating-point precision.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import torch
import torch.nn.functional as F

logits_ex = np.array([[[2.0, 1.0, 0.1], [0.0, 0.0, 5.0], [1.0, 1.0, 1.0]]])
targets_ex = np.array([[0, 2, 7]])            # position 2's target is deliberately out of range
mask_ex = np.array([[1, 1, 0]])
assert round(cross_entropy(logits_ex[:, :2], np.array([[0, 2]])), 4) == 0.2152
assert round(cross_entropy_masked(logits_ex, targets_ex, mask_ex), 4) == 0.2152
assert round(cross_entropy_smoothed(logits_ex, targets_ex, mask_ex, 0.2), 4) == 0.6452
assert cross_entropy_smoothed(logits_ex, targets_ex, mask_ex, 0.0) == \
       cross_entropy_masked(logits_ex, targets_ex, mask_ex)


def torch_cross_entropy(logits, targets, mask=None, label_smoothing=0.0):
    B, T, V = logits.shape
    x = torch.tensor(logits.reshape(-1, V), dtype=torch.float64)
    y = targets.reshape(-1).copy()
    if mask is not None:
        y[mask.reshape(-1) == 0] = -100                 # PyTorch's convention for "skip this position"
    y = torch.tensor(y, dtype=torch.long)
    return F.cross_entropy(x, y, ignore_index=-100, label_smoothing=label_smoothing, reduction='mean').item()


rng = np.random.default_rng(0)
for _ in range(200):
    B, T, V = rng.integers(1, 4), rng.integers(1, 5), rng.integers(2, 6)
    logits = rng.normal(scale=4.0, size=(B, T, V))
    targets = rng.integers(0, V, size=(B, T))
    mask = rng.integers(0, 2, size=(B, T))
    eps = rng.uniform(0.0, 0.4)
    dirty_targets = np.where(mask == 0, -999, targets)   # exercise the "never read a masked target" contract
    assert np.allclose(cross_entropy(logits, targets), torch_cross_entropy(logits, targets), atol=1e-8)
    if mask.sum() > 0:
        assert np.allclose(cross_entropy_masked(logits, dirty_targets, mask),
                            torch_cross_entropy(logits, targets, mask), atol=1e-8)
        assert np.allclose(cross_entropy_smoothed(logits, dirty_targets, mask, eps),
                            torch_cross_entropy(logits, targets, mask, eps), atol=1e-7)

# overflow: a naive softmax-then-log implementation is nan here; cross_entropy stays finite and correct
big = np.array([[[1000.0, 0.0, -1000.0]]])
assert cross_entropy(big, np.array([[0]])) == 0.0
with np.errstate(over="ignore", invalid="ignore"):
    bad = np.exp(big[0, 0]) / np.exp(big[0, 0]).sum()
    assert np.isnan(-np.log(bad[0]))

# probabilities instead of logits: clipping caps the loss at -log(eps), log-softmax of the logits stays exact
def cross_entropy_from_probs(probs, targets, eps=1e-12):
    chosen = np.take_along_axis(probs, targets[..., None], axis=-1)  # (B, T, 1)
    return -np.mean(np.log(np.clip(chosen, eps, 1.0)))


def softmax_probs(logits):
    exp_logits = np.exp(logits - logits.max(axis=-1, keepdims=True))  # (B, T, V)
    return exp_logits / exp_logits.sum(axis=-1, keepdims=True)


mild, mild_targets = rng.normal(size=(2, 3, 4)), rng.integers(0, 4, (2, 3))
assert np.allclose(cross_entropy_from_probs(softmax_probs(mild), mild_targets), cross_entropy(mild, mild_targets))
far = np.array([[[0.0, -800.0]]])                   # the target has probability e^-800, below the smallest float64
far_targets = np.array([[1]])
assert softmax_probs(far)[0, 0, 1] == 0.0
assert cross_entropy(far, far_targets) == 800.0
assert np.isclose(cross_entropy_from_probs(softmax_probs(far), far_targets), -np.log(1e-12))
with np.errstate(divide="ignore"):
    assert np.isinf(-np.log(softmax_probs(far)[0, 0, 1]))     # without the clip: log(0)

# all-masked returns 0.0; torch returns nan for the same situation
zeros_mask = np.zeros((2, 3), dtype=int)
assert cross_entropy_masked(rng.normal(size=(2, 3, 4)), rng.integers(-9, 9, (2, 3)), zeros_mask) == 0.0
assert torch.isnan(F.cross_entropy(torch.randn(6, 4, dtype=torch.float64),
                                    torch.full((6,), -100, dtype=torch.long),
                                    ignore_index=-100, reduction='mean'))

# an int mask of 0/1 and a bool mask must agree: 0/1 ints must not be read as fancy indices
li = np.array([[[1.0, 2.0, 0.5]], [[0.2, -1.0, 3.0]]])
ti = np.array([[0], [2]])
assert cross_entropy_masked(li, ti, np.array([[1], [0]])) == \
       cross_entropy_masked(li, ti, np.array([[True], [False]]))

# masked logits containing NaN/Inf must never leak into Parts 2-4 (avoids nan * 0 = nan)
nan_logits = logits_ex.copy()
nan_logits[0, 2] = [np.nan, np.inf, -np.inf]
assert cross_entropy_masked(nan_logits, targets_ex, mask_ex) == \
       cross_entropy_masked(logits_ex, targets_ex, mask_ex)
assert cross_entropy_smoothed(nan_logits, targets_ex, mask_ex, 0.2) == \
       cross_entropy_smoothed(logits_ex, targets_ex, mask_ex, 0.2)
grad_nan = cross_entropy_grad(nan_logits, targets_ex, mask_ex, 0.2)
grad_clean = cross_entropy_grad(logits_ex, targets_ex, mask_ex, 0.2)
assert np.all(np.isfinite(grad_nan)) and np.allclose(grad_nan, grad_clean)
assert np.all(grad_nan[0, 2] == 0.0)

# Part 4(b): the label-smoothing lower bound, reached exactly at logits = log(target distribution)
V4, eps4, y4 = 3, 0.2, 0
q = np.full(V4, eps4 / V4)
q[y4] = (1 - eps4) + eps4 / V4
H_p = float(-(q * np.log(q)).sum())
assert round(H_p, 4) == 0.4851
achieved = cross_entropy_smoothed(np.log(q)[None, None, :], np.array([[y4]]), np.array([[1]]), eps4)
assert np.allclose(achieved, H_p, atol=1e-10)
assert cross_entropy_smoothed(logits_ex, targets_ex, mask_ex, eps4) > H_p     # a generic prediction sits above it


def numerical_grad(f, x, eps_fd=1e-6):
    # warning: eps_fd is tuned for float64; the same eps_fd in float32 loses ~4 orders of magnitude to
    # cancellation (checked below), so finite differences must run in float64 even if logits are float32
    g = np.zeros_like(x)
    it = np.nditer(x, flags=['multi_index'])
    for _ in it:
        idx = it.multi_index
        old = x[idx]
        x[idx] = old + eps_fd
        f_plus = f(x)
        x[idx] = old - eps_fd
        f_minus = f(x)
        x[idx] = old
        g[idx] = (f_plus - f_minus) / (2 * eps_fd)
    return g


for _ in range(5):
    B, T, V = 2, 2, 3
    logits = rng.normal(scale=1.5, size=(B, T, V))
    targets = rng.integers(0, V, size=(B, T))
    mask = rng.integers(0, 2, size=(B, T))
    if mask.sum() == 0:
        mask[0, 0] = 1
    eps = 0.15
    dirty_targets = np.where(mask == 0, -777, targets)

    grad_analytic = cross_entropy_grad(logits, dirty_targets, mask, eps)
    grad_fd = numerical_grad(lambda x: cross_entropy_smoothed(x, dirty_targets, mask, eps),
                              logits.astype(np.float64).copy())
    assert np.allclose(grad_analytic, grad_fd, atol=1e-6)

    xt = torch.tensor(logits.reshape(-1, V), dtype=torch.float64, requires_grad=True)
    yt = targets.reshape(-1).copy()
    yt[mask.reshape(-1) == 0] = -100
    loss = F.cross_entropy(xt, torch.tensor(yt, dtype=torch.long), ignore_index=-100,
                            label_smoothing=eps, reduction='mean')
    loss.backward()
    grad_torch = xt.grad.numpy().reshape(B, T, V)
    assert np.allclose(grad_analytic, grad_torch, atol=1e-8)

# float32 finite differences at the same eps_fd really do become unreliable
logits32 = rng.normal(scale=3.0, size=(1, 1, 6)).astype(np.float32)
g64 = numerical_grad(lambda x: cross_entropy_smoothed(x, np.array([[2]]), np.array([[1]]), 0.1),
                      logits32.astype(np.float64).copy(), eps_fd=1e-6)
g32 = numerical_grad(lambda x: cross_entropy_smoothed(x.astype(np.float64), np.array([[2]]), np.array([[1]]), 0.1),
                      logits32.astype(np.float32).copy(), eps_fd=1e-6)
assert np.abs(g32 - g64).max() > 1e-3          # float32 cancellation, not a tight match like the float64 check above
```

</details>

</details>
