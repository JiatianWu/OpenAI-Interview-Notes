# 从零实现交叉熵损失

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程（含 ML 概念问答）· NumPy | ★☆☆☆☆ | 中等 | MLE · RE | numpy, numerical-stability, loss-functions, kl-divergence | 4 个部分 |
<!-- meta:end -->

## 题目

`logits` 是形状为 `(B, T, V)` 的浮点数组：对 `B` 个序列中每个序列的 `T` 个位置，它给出语言模型在 `V` 个词表类别上的未归一化得分。`targets` 是形状为 `(B, T)` 的整数数组，`targets[b, t]` 是该位置正确类别的下标，取值是 $[0, V)$ 内的整数。记 $z = \text{logits}[b, t] \in \mathbb{R}^V$，$`\mathrm{softmax}(z)_i = e^{z_i} / \sum_k e^{z_k}`$。一个位置上的*交叉熵损失*（cross-entropy loss）是模型分配给正确类别的负对数概率：

```math
\ell(b, t) = -\log \mathrm{softmax}(z)_{y}, \qquad y = \text{targets}[b, t].
```

用 NumPy 完成下面四个部分。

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

### Part 2 —— 用 mask 排除部分位置

`mask` 是形状为 `(B, T)` 的数组，元素是 `0`/`1` 整数或布尔值。`mask[b, t] == 0` 表示这个位置不能计入损失，例如 batch 里较短序列末尾的 padding。在这样的位置上，`targets[b, t]` 可以是任意整数，包括 $[0, V)$ 之外的值，而且不能读取它。实现 `cross_entropy_masked(logits, targets, mask)`：现在求 $`\ell(b, t)`$ 的均值时，只除以 `mask == 1` 的位置个数，而不是 $B \times T$。如果所有位置都被 mask，返回 `0.0`。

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

### Part 3 —— 标签平滑

使用*标签平滑*（label smoothing）时，未被 mask 的位置所用的目标分布不再是集中在 `targets[b, t]` 上的 one-hot 分布（全部概率质量都在类别 $y$ 上），而是

```math
p = (1 - \varepsilon) \cdot \text{one-hot}(y) + \frac{\varepsilon}{V} \mathbf{1}, \qquad y = \text{targets}[b, t],
```

其中 $\varepsilon \in [0, 1)$ 就是 `label_smoothing`，$`\mathbf{1} \in \mathbb{R}^V`$ 是全 1 向量。这个位置上的损失从 $`-\log \mathrm{softmax}(z)_y`$ 变成 $`-\sum_v p_v \log \mathrm{softmax}(z)_v`$。实现 `cross_entropy_smoothed(logits, targets, mask, label_smoothing)`，mask 的约定与 Part 2 相同；`label_smoothing = 0.0` 时，结果必须与 `cross_entropy_masked` 完全一致。

```py
def cross_entropy_smoothed(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                            label_smoothing: float) -> float:
    """Same contract as cross_entropy_masked, plus label smoothing with parameter label_smoothing = eps:
    the target distribution at an unmasked position is (1 - eps) * one_hot(targets[b, t]) + eps / V."""
```

在 Part 2 的例子上取 `label_smoothing = 0.2`，`cross_entropy_smoothed` 返回约 `0.6452`。

### Part 4 —— 交叉熵、KL 散度与梯度

固定一个位置 $(b, t)$，记 $p$ 为这个位置使用的目标分布（Part 1–2 里是 one-hot，Part 3 里是平滑后的分布），记 $q = \mathrm{softmax}(z)$ 为模型的预测分布，于是 $\ell(b, t) = H(p, q) = -\sum_v p_v \log q_v$。

**(a)** 推导 $H(p, q) = H(p) + \mathrm{KL}(p \Vert q)$，其中 $p$ 的熵是 $H(p) = -\sum_v p_v \log p_v$，KL 散度是 $\mathrm{KL}(p \Vert q) = \sum_v p_v \log(p_v / q_v)$。用这个恒等式解释：为什么目标是 one-hot 时，对 `logits` 最小化损失就是在最小化 $\mathrm{KL}(p \Vert q)$。

**(b)** 加入标签平滑（$`\varepsilon > 0`$）后，给出 $H(p)$ 的闭式表达式，并指出：无论 `logits` 怎么取，Part 3 的损失在这个位置上都不可能低于哪个值。用数值验证这个下界。

**(c)** 对 Part 3 的损失推导 $\partial \ell(b, t) / \partial z$（`label_smoothing = 0` 且所有位置都未被 mask 时，这个损失退化为 Part 1 的损失）。然后实现 `cross_entropy_grad`：返回均值损失对 `logits` 每个元素的梯度，形状为 `(B, T, V)`，要计入 mask 以及除以未被 mask 的位置数带来的影响；被 mask 的位置上，梯度那一行全为 0。

```py
def cross_entropy_grad(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                        label_smoothing: float) -> np.ndarray:
    """Gradient of cross_entropy_smoothed(logits, targets, mask, label_smoothing) with respect to
    logits, shape (B, T, V). The gradient row at a masked position is all zero."""
```

分别用中心有限差分和自动微分验证结果。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认三点。第一，所有位置都被 mask 时返回 `0.0` 是一种选择：同样的情况下，`torch.nn.functional.cross_entropy(..., reduction='mean')` 返回 `nan`（`0 / 0`）。第二，这里的标签平滑把 $\varepsilon$ 均匀分给全部 $V$ 个类别，包括目标类别自己，而不是只分给其余 $V - 1$ 个类别。两种做法都可以，PyTorch 的 `label_smoothing` 参数用的是前一种。第三，输入是 logits（本文的假设），还是已经归一化的概率。

如果输入是形状为 `(B, T, V)` 的概率数组 `probs`，就没有最大值可以减：损失是目标类别那一项的 $-\log$，写成 `-np.log(np.clip(chosen, eps, 1.0))`，其中 `eps` 取 `1e-12` 这样的小数。已经舍入成 `0` 的概率会让 `log` 返回 `-inf`；clip 把损失封顶在有限值 $-\log \varepsilon$，但真实的值已经找不回来了。对 logits 做 log-softmax（Part 1）全程不会构造概率，所以在 `probs` 会下溢的地方，它仍然是精确的（见验证代码）。

### Part 1

记 $z = \text{logits}[b, t]$、$`y = \text{targets}[b, t]`$、$`m = \max_v z_v`$。因为 $e^{z_v} = e^m e^{z_v - m}$，所以

$$\log \sum_v e^{z_v} = m + \log \sum_v e^{z_v - m}.$$

每个指数 $z_v - m$ 都 $\le 0$，并且取最大值的那一项正好是 $0$，所以不论 $z$ 的量级多大，右边的和总在 $[1, V]$ 之内：既不会溢出，也不会下溢成零。损失是 $`\ell = -(z_y - m) + \log \sum_v e^{z_v - m}`$，它从不对概率调用 `log`，只对这个有界的和调用。

```python
import numpy as np


def cross_entropy(logits: np.ndarray, targets: np.ndarray) -> float:
    """logits: shape (B, T, V) float array of per-position class scores. targets: shape (B, T) int
    array, each entry a class id in [0, V). Returns the mean of -log softmax(logits)[b, t, targets[b, t]]
    over all B * T positions. Must stay finite and correct for logits as large as 1000."""
    # we use the log-sum-exp trick: log softmax is logp = log(exp(z) / sum(exp(z))) = z - log(sum(exp(z)))
    # we replace the logits z by z - max(z), which leaves the softmax unchanged
    # therefore exp(z) is in [0, 1] (at least one item is 1)
    # and sum(exp(z)) is in [1, V] (safe for log)
    logits = logits.astype(np.float64)  # (B, T, V), for precision
    logits = logits - logits.max(axis=-1, keepdims=True)  # (B, T, V), warning: keepdims=True, else it broadcasts along the wrong axis when T == V

    log_prob = logits - np.log(np.sum(np.exp(logits), axis=-1, keepdims=True))  # (B, T, V)

    chosen = np.take_along_axis(log_prob, targets[..., None], axis=-1)  # (B, T, 1)

    return -np.mean(chosen)  # warning: never softmax first and log afterwards, log(0) gives -inf
```

### Part 2

在 Part 1 的基础上有两处改动。第一，`mask == 0` 的位置既不计入求和，也不计入求均值时的分母：分母是 `mask == 1` 的位置个数，没有这样的位置时结果为 `0.0`。第二，被 mask 的位置上的 target 从不用于索引：gather 之前先把它换成一个无害的占位类别，之后不管这个位置算出的损失是多少，都乘以 `0`。

```python
def cross_entropy_masked(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray) -> float:
    """Same contract as cross_entropy, except positions with mask == 0 (shape (B, T), 0/1 or bool) are
    excluded from both the sum and the count in the mean. targets at a masked position may be any
    integer, including a value outside [0, V). Returns 0.0 when every position is masked."""
    if not np.any(mask):
        return 0.0
    logits = logits.astype(np.float64)  # (B, T, V), don't need to mask at this step
    logits = logits - logits.max(axis=-1, keepdims=True)  # (B, T, V)

    safe_targets = targets * mask  # (B, T), we set the invalid targets to 0, a meaningful index, to avoid a gathering error

    log_prob = logits - np.log(np.sum(np.exp(logits), axis=-1, keepdims=True))  # (B, T, V)

    chosen = np.take_along_axis(log_prob, safe_targets[..., None], axis=-1).squeeze(-1)  # (B, T), squeeze to make it the same shape as mask
    loss = -chosen  # (B, T), loss for each token

    return np.sum(loss * mask) / np.sum(mask)  # exclude the invalid positions from the denominator, warning: "/" not "//"
```

### Part 3

记 $`q_v = \mathrm{softmax}(z)_v`$，把 $`p = (1 - \varepsilon)\,\text{one-hot}(y) + (\varepsilon / V)\mathbf{1}`$ 代入 $-\sum_v p_v \log q_v$，得到

$$-\sum_v p_v \log q_v = -(1 - \varepsilon) \log q_y - \frac{\varepsilon}{V} \sum_v \log q_v = -(1 - \varepsilon) \log q_y - \varepsilon \cdot \overline{\log q},$$

其中 $\overline{\log q} = \frac{1}{V}\sum_v \log q_v$ 是 $\log q_v$ 在整个词表上的简单平均。两项都来自 Part 1 已经算出的 `log_prob`：$`\log q_y`$ 就是 `chosen`，$`\overline{\log q}`$ 只要沿 `log_prob` 的最后一个轴再求一次均值。全程不会构造 $(B, T, V)$ 的目标张量。

```python
def cross_entropy_smoothed(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                            label_smoothing: float) -> float:
    """Same contract as cross_entropy_masked, plus label smoothing with parameter label_smoothing = eps:
    the target distribution at an unmasked position is (1 - eps) * one_hot(targets[b, t]) + eps / V."""
    # the previous loss: -logp(target), because only the target class is involved for a one-hot target
    # the new loss: -sum(q(class) * logp(class)) over all classes
    # = -sum(((1 - eps) * one_hot(targets[b, t]) + eps / V) * logp(class))
    # = -(1 - eps) * logp(target) - sum(eps / V * logp(class))
    # = (1 - eps) * L_CE - eps * mean_log_prob over all classes (the whole vocabulary)
    if not np.any(mask):
        return 0.0
    logits = logits.astype(np.float64)  # (B, T, V)
    logits = logits - logits.max(axis=-1, keepdims=True)  # (B, T, V)

    safe_targets = targets * mask  # (B, T)

    log_prob = logits - np.log(np.sum(np.exp(logits), axis=-1, keepdims=True))  # (B, T, V)

    chosen = np.take_along_axis(log_prob, safe_targets[..., None], axis=-1).squeeze(-1)  # (B, T)
    mean_log_prob = np.mean(log_prob, axis=-1)  # (B, T, V) => (B, T), no (B, T, V) target tensor is built

    loss = (label_smoothing - 1) * chosen - label_smoothing * mean_log_prob  # (B, T)

    return np.sum(loss * mask) / np.sum(mask)
```

在随机生成的 batch 上，结果与 `torch.nn.functional.cross_entropy(..., ignore_index=-100, label_smoothing=eps, reduction='mean')` 一致，其中被 mask 的位置用 `ignore_index` 标记。所以 PyTorch 的分母同样是未被忽略的位置个数，而不是 $B \times T$。

### Part 4

**(a)** 因为 $-\log q_v = -\log p_v + \log(p_v / q_v)$，两边乘以 $p_v$ 再对 $v$ 求和，得到

$$H(p, q) = -\sum_v p_v \log q_v = -\sum_v p_v \log p_v + \sum_v p_v \log \frac{p_v}{q_v} = H(p) + \mathrm{KL}(p \Vert q).$$

对 one-hot 的 $p$，$`H(p)`$ 恒为 $0$：$`v = y`$ 那一项是 $-1 \cdot \log 1 = 0$，其余每一项都有 $p_v = 0$。$`H(p)`$ 完全不依赖 `logits`，依赖 `logits` 的只有 $q$，所以 $\ell(b, t) = H(p, q)$ 和 $\mathrm{KL}(p \Vert q)$ 其实是 `logits` 的同一个函数，只差常数 $0$。对 `logits` 最小化损失，就是在最小化 $\mathrm{KL}(p \Vert q)$。

**(b)** 加入标签平滑后，Part 3 的目标分布 $p$ 同样不依赖 `logits`，所以 $H(p)$ 仍是一个与 `logits` 无关的常数，只是这次是正数：

$$H(p) = -\Bigl[(1 - \varepsilon) + \tfrac{\varepsilon}{V}\Bigr] \log\Bigl[(1 - \varepsilon) + \tfrac{\varepsilon}{V}\Bigr] - (V - 1) \cdot \frac{\varepsilon}{V} \log \frac{\varepsilon}{V}.$$

$\mathrm{KL}(p \Vert q) \ge 0$，当且仅当 $q = p$ 时取等号。这个等号可以取到，因为 softmax 能等于任何各分量都严格为正的分布（取 `logits = log(p)` 即可；`logits` 加上任意常数都不影响 softmax）。所以 $H(p)$ 正是这个位置上损失的下确界：目标是 one-hot 时，损失可以趋近 `0`，但不会低于 `0`；加了平滑之后，损失不会低于 $H(p) > 0$。以 Part 3 的例子来说（$`V = 3`$、$`\varepsilon = 0.2`$、目标类别 $0$），$`H(p) \approx 0.4851`$，低于 Part 3 的例子在某一组具体 `logits` 下算出的 `0.6452`。

**(c)** 由 $\log q_j = z_j - \log \sum_k e^{z_k}$ 得 $\partial \log q_j / \partial z_i = \delta_{ij} - q_i$，于是

$`\displaystyle \frac{\partial H(p, q)}{\partial z_i} = -\sum_j p_j \frac{\partial \log q_j}{\partial z_i} = -\sum_j p_j(\delta_{ij} - q_i) = -p_i + q_i \sum_j p_j = q_i - p_i,`$

这里用到了 $\sum_j p_j = 1$。对 $N$ 个未被 mask 的位置取平均，会把这些位置的梯度都乘以 $1/N$；被 mask 的位置贡献零向量。下面的代码把两个字母对调了，代码上方的注释也说明了这一点：代码里 `p` 是 softmax，`q` 是目标分布，所以梯度写成 `p - q`。

```python
# p = softmax(z) is the predicted distribution, q is the target distribution
# per-token loss: L = -sum(q(class) * log(p(class))) over all classes
# since log(p) = z - log(sum(exp(z))), where z is a logit:
# L = -sum(q * z) + log(sum(exp(z))), because sum(q) = 1
# per-token gradient: dL/dz = p - q
#
# with masking and the mean over valid tokens:
# L_mean = sum(mask * L) / N, where N = sum(mask)
# gradient: dL_mean/dz = mask * (p - q) / N
# masked positions have zero gradient; if N == 0, return all zeros
def cross_entropy_grad(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                        label_smoothing: float) -> np.ndarray:
    """Gradient of cross_entropy_smoothed(logits, targets, mask, label_smoothing) with respect to
    logits, shape (B, T, V). The gradient row at a masked position is all zero."""
    B, T, V = logits.shape
    if not np.any(mask):
        return np.zeros_like(logits, dtype=np.float64)  # warning: this should be the same shape as the logits

    # get softmax prob
    logits = logits.astype(np.float64)  # (B, T, V)
    logits = logits - logits.max(axis=-1, keepdims=True)  # (B, T, V)
    exp_logits = np.exp(logits)  # (B, T, V)
    p = exp_logits / exp_logits.sum(axis=-1, keepdims=True)  # (B, T, V)

    # get gt prob
    safe_targets = targets * mask  # (B, T)
    q = np.full_like(p, label_smoothing / V)  # (B, T, V)
    np.put_along_axis(q, safe_targets[..., None], 1 - label_smoothing * (1 - 1 / V), axis=-1)

    grad = p - q  # (B, T, V), gradient for each position for the logits, not considering masking

    return grad * mask[..., None] / np.sum(mask)  # (B, T, V), mean over all valid tokens
```

### 追问

- **为什么不是“乘 0 后除以 `B * T`”。** 两种做法只在没有位置被 mask 时结果相同。一旦不同 batch 里被 mask 的位置比例不同（padding 多少不一样），除以 `B * T` 会让 padding 多的 batch 有效梯度变小；而除以未被 mask 的位置数，每个真实 token 的贡献大小都一样，不受旁边有多少 padding 影响。
- **按 token 平均与按序列平均。** 像上面那样对所有未被 mask 的 token 取平均，较长的序列在损失里的总权重更大；先对每个序列分别求平均，再对这 $B$ 个数取平均，则每个序列权重相同，与长度无关。
- **`float16` 下的 log-sum-exp。** 减去最大值就不会溢出（`float16` 的 `exp` 在 $z \approx 11.09$ 以上会溢出），但 $e^{z_v - m} < 6 \times 10^{-8}$ 的项会变成 `0`，而且 12 附近相邻两个可表示的数相差约 `0.008`。所以混合精度训练通常用 `float32` 计算这一步。
- **标签平滑对校准的影响。** 因为损失的下界是 $H(p) > 0$ 而不是 `0`，训练不再把 `logits` 推向 $\pm\infty$ 来让目标类别的预测概率趋近 `1`，这往往会让模型的置信度更贴近它的准确率。
- **与 `log_softmax` + `nll_loss` 的关系。** PyTorch 文档把 `nn.CrossEntropyLoss` 描述为一步完成的 `LogSoftmax` 加 `NLLLoss`；`cross_entropy(logits, y)` 与 `nll_loss(log_softmax(logits, dim=-1), y)` 在浮点精度内一致。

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
