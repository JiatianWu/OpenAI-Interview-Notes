# Cross-Entropy Loss from Scratch

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding with ML concepts · NumPy | ★☆☆☆☆ | Medium | MLE · RE | numpy, numerical-stability, loss-functions, kl-divergence | 4 parts |
<!-- meta:end -->

## Problem

`logits` is a float array of shape `(B, T, V)`: the unnormalized scores a language model assigns to
`V` vocabulary classes, for each of `T` positions in each of `B` sequences. `targets` is an integer
array of shape `(B, T)`; `targets[b, t]` is the id of the correct class at that position, an integer in
`[0, V)`. Write $z = \text{logits}[b, t] \in \mathbb{R}^V$
and $`\mathrm{softmax}(z)_i = e^{z_i} / \sum_k e^{z_k}`$. The *cross-entropy loss* at one position
is the negative log-probability the model assigns to the correct class:

```math
\ell(b, t) = -\log \mathrm{softmax}(z)_{y}, \qquad y = \text{targets}[b, t].
```

Complete the following four parts in NumPy.

### Part 1 — Numerically stable cross-entropy

Implement `cross_entropy(logits, targets)`, returning the mean of $\ell(b, t)$ over all $B \times T$
positions. The function must stay finite and correct for logits as large as `1000.0`. Start from this
skeleton:

```python
import numpy as np


def cross_entropy(logits: np.ndarray, targets: np.ndarray) -> float:
    """logits: shape (B, T, V) float array of per-position class scores. targets: shape (B, T) int
    array, each entry a class id in [0, V). Returns the mean of -log softmax(logits)[b, t, targets[b, t]]
    over all B * T positions. Must stay finite and correct for logits as large as 1000."""
    raise NotImplementedError
```

Example, with $B = 1$, $T = 2$, $V = 3$:

```text
logits  = [[[2.0, 1.0, 0.1],
            [0.0, 0.0, 5.0]]]
targets = [[0, 2]]
```

`cross_entropy(logits, targets)` returns approximately `0.2152`.

### Part 2 — Excluding positions with a mask

`mask` is an array of shape `(B, T)`, holding either `0`/`1` integers or booleans; `mask[b, t] == 0`
marks a position — for example padding at the end of a shorter sequence in the batch — that must not
contribute to the loss. At such a position `targets[b, t]` may hold any integer, including a value
outside `[0, V)`, and it must not be read. Implement `cross_entropy_masked(logits, targets, mask)`: the
mean of $\ell(b, t)$ now divides only by the number of positions with `mask == 1`, not by $B \times T$.
If every position is masked, return `0.0`.

```py
def cross_entropy_masked(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray) -> float:
    """Same contract as cross_entropy, except positions with mask == 0 (shape (B, T), 0/1 or bool) are
    excluded from both the sum and the count in the mean. targets at a masked position may be any
    integer, including a value outside [0, V). Returns 0.0 when every position is masked."""
```

Example, extending Part 1's example with a third, masked position whose target is deliberately out of
range:

```text
logits  = [[[2.0, 1.0, 0.1],
            [0.0, 0.0, 5.0],
            [1.0, 1.0, 1.0]]]
targets = [[0, 2, 7]]
mask    = [[1, 1, 0]]
```

`cross_entropy_masked(logits, targets, mask)` returns the same `0.2152` as Part 1, since the third
position does not count.

### Part 3 — Label smoothing

With *label smoothing*, the target distribution used at an unmasked position is no longer the one-hot
distribution on `targets[b, t]` (the distribution with all its mass on class $y$), but

```math
p = (1 - \varepsilon) \cdot \text{one-hot}(y) + \frac{\varepsilon}{V} \mathbf{1}, \qquad y = \text{targets}[b, t],
```

where $\varepsilon \in [0, 1)$ is `label_smoothing` and $\mathbf{1} \in \mathbb{R}^V$ is the all-ones
vector. The loss at that position becomes $`-\sum_v p_v \log \mathrm{softmax}(z)_v`$ instead of
$`-\log \mathrm{softmax}(z)_y`$. Implement `cross_entropy_smoothed(logits, targets, mask,
label_smoothing)` with the same masking contract as Part 2; `label_smoothing = 0.0` must reproduce
`cross_entropy_masked` exactly.

```py
def cross_entropy_smoothed(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                            label_smoothing: float) -> float:
    """Same contract as cross_entropy_masked, plus label smoothing with parameter label_smoothing = eps:
    the target distribution at an unmasked position is (1 - eps) * one_hot(targets[b, t]) + eps / V."""
```

On the example of Part 2 with `label_smoothing = 0.2`, `cross_entropy_smoothed` returns approximately
`0.6452`.

### Part 4 — Cross-entropy, KL divergence, and the gradient

Fix a position $(b, t)$ and write $p$ for the target distribution used there (one-hot in Parts 1–2, the
smoothed distribution of Part 3) and $q = \mathrm{softmax}(z)$ for the model's predicted
distribution, so that $\ell(b, t) = H(p, q) = -\sum_v p_v \log q_v$.

**(a)** Derive $H(p, q) = H(p) + \mathrm{KL}(p \Vert q)$, where $H(p) = -\sum_v p_v \log p_v$ is the
entropy of $p$ and $\mathrm{KL}(p \Vert q) = \sum_v p_v \log(p_v / q_v)$ is the KL divergence. Use the
identity to explain why, with one-hot targets, minimizing the loss over `logits` is exactly minimizing
$\mathrm{KL}(p \Vert q)$.

**(b)** With label smoothing ($\varepsilon > 0$), give a closed-form expression for $H(p)$ and state the
value the loss of Part 3 can no longer go below at that position, no matter how `logits` is chosen.
Check the bound numerically.

**(c)** Derive $\partial \ell(b, t) / \partial z$ for the loss of Part 3 (which reduces to Part 1's when
`label_smoothing = 0` and every position is unmasked), and implement `cross_entropy_grad`, returning the
gradient of the mean loss with respect to every entry of `logits`, including the effect of masking and
of dividing by the count of unmasked positions.

```py
def cross_entropy_grad(logits: np.ndarray, targets: np.ndarray, mask: np.ndarray,
                        label_smoothing: float) -> np.ndarray:
    """Gradient of cross_entropy_smoothed(logits, targets, mask, label_smoothing) with respect to
    logits, shape (B, T, V). The gradient row at a masked position is all zero."""
```

Verify the result against central finite differences and against automatic differentiation.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Three points worth confirming before coding:

- **The value when every position is masked.** Returning `0.0` then is a choice:
  `torch.nn.functional.cross_entropy(..., reduction='mean')` returns `nan` (`0 / 0`) in that same situation.
- **How label smoothing is spread.** Here it spreads $\varepsilon$ over all $V$ classes, including the target
  class itself, rather than only over the other $V - 1$ classes. Both are choices, and PyTorch's
  `label_smoothing` argument follows the first one.
- **The form of the input.** Whether the input is logits, as assumed, or already probabilities.

If it is a probability array `probs` of shape `(B, T, V)`, there is no maximum to shift: the loss is
$-\log$ of the entry at the target class, computed as `-np.log(np.clip(chosen, eps, 1.0))` with a small
`eps` such as `1e-12`. A probability that already rounded to `0` makes `log` return `-inf`, and the clip
caps the loss at the finite value `-log(eps)` instead of recovering the true value. Log-softmax of logits
(Part 1) never forms a probability, so it stays exact where `probs` would underflow: for the logits
`[0, -800]` with target 1, `cross_entropy` returns the true loss 800, while the clipped probability gives
$-\log 10^{-12} \approx 27.6$ (see the checks).

### Part 1

Write $z = \text{logits}[b, t]$, $y = \text{targets}[b, t]$, and $m = \max_v z_v$. Since
$e^{z_v} = e^m e^{z_v - m}$,

$$\log \sum_v e^{z_v} = m + \log \sum_v e^{z_v - m}.$$

Every exponent $z_v - m$ is $\le 0$ and the one at $v = \arg\max$ is exactly $0$, so the sum on the right
always lies in $[1, V]$, whatever the scale of $z$: it can neither overflow nor underflow to zero. The
loss is $\ell = -(z_y - m) + \log \sum_v e^{z_v - m}$, which never calls `log` on a probability — only on
this bounded sum. In the example the two positions give $\ell = 0.4170$ and $0.0134$, whose mean is 0.2152.

`_log_softmax` takes the maximum with `keepdims=True`, so the maxima keep the shape `(B, T, 1)` and every
row subtracts its own maximum. Without it they have shape `(B, T)`, and broadcasting lines them up with the
last two axes instead; when `T == V` this can run without an error and silently subtract the wrong maxima.
`np.take_along_axis` then picks the entry of the target class at every position.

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

### Part 2

Converting `mask` to a boolean array (`valid = mask.astype(bool)`) and indexing `logits[valid]` and
`targets[valid]` handles both requirements in one step: masked positions are dropped from both the sum
and the count, their targets are never read, and their logits are never evaluated (avoiding
`nan * 0 = nan` if padded logits contain `NaN` or `Inf`). When `valid` is all `False`, return `0.0`;
otherwise Part 1's `cross_entropy` applies directly to the `(N, V)` and `(N,)` slices. The conversion
matters: indexing with an integer array of 0s and 1s would be fancy indexing, which reads each entry as an
index along the batch axis instead of a keep flag (the checks compare an int mask with a bool mask).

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

### Part 3

Write $`q_v = \mathrm{softmax}(z)_v`$ and substitute
$`p = (1 - \varepsilon)\,\text{one-hot}(y) + (\varepsilon / V)\mathbf{1}`$ into $-\sum_v p_v \log q_v$:

$$-\sum_v p_v \log q_v = -(1 - \varepsilon) \log q_y - \frac{\varepsilon}{V} \sum_v \log q_v = -(1 - \varepsilon) \log q_y - \varepsilon \cdot \overline{\log q},$$

where $\overline{\log q} = \frac{1}{V}\sum_v \log q_v$ is the plain mean of $\log q_v$ over the
vocabulary. Both terms come from `log_probs = _log_softmax(logits[valid])`: $-\log q_y$ is `nll` and
$-\overline{\log q}$ is `smooth_loss`, combined as
`(1.0 - label_smoothing) * nll + label_smoothing * smooth_loss` without ever building a $(B, T, V)$
target tensor. In the example the two valid positions have `nll` 0.4170 and 0.0134 and `smooth_loss`
1.3837 and 3.3467, so with $\varepsilon = 0.2$ their losses are 0.6104 and 0.6801, whose mean is 0.6452.
Smoothing costs the confident second position the most: it puts log-probability $-5.01$ on each of the two
other classes.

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

On random batches this matches `torch.nn.functional.cross_entropy(..., ignore_index=-100,
label_smoothing=eps, reduction='mean')` with the masked positions marked by `ignore_index`. PyTorch's
divisor is therefore also the count of non-ignored positions, not $B \times T$.

### Part 4

**(a)** Since $-\log q_v = -\log p_v + \log(p_v / q_v)$, multiplying by $p_v$ and summing over $v$ gives

$$H(p, q) = -\sum_v p_v \log q_v = -\sum_v p_v \log p_v + \sum_v p_v \log \frac{p_v}{q_v} = H(p) + \mathrm{KL}(p \Vert q).$$

For a one-hot $p$, $H(p) = 0$ identically: the term at $v = y$ is $-1 \cdot \log 1 = 0$, and every other
term has $p_v = 0$. $H(p)$ does not depend on `logits` at all — only $q$ does — so $\ell(b, t) = H(p, q)$
and $\mathrm{KL}(p \Vert q)$ are literally the same function of `logits`, off by the constant $0$.
Minimizing the loss over `logits` is minimizing $\mathrm{KL}(p \Vert q)$.

**(b)** With label smoothing, the target $p$ of Part 3 still does not depend on `logits`, so
$H(p)$ is again a `logits`-independent constant, but now a positive one. The target class has
$p_y = (1 - \varepsilon) + \varepsilon/V$ and each of the other $V - 1$ classes $\varepsilon/V$, so

$$H(p) = -\Bigl[(1 - \varepsilon) + \tfrac{\varepsilon}{V}\Bigr] \log\Bigl[(1 - \varepsilon) + \tfrac{\varepsilon}{V}\Bigr] - (V - 1) \cdot \frac{\varepsilon}{V} \log \frac{\varepsilon}{V}.$$

$\mathrm{KL}(p \Vert q) \ge 0$, with equality iff $q = p$, which is reachable because softmax can equal
any distribution with strictly positive entries (take `logits = log(p)`, up to an additive constant that
softmax cancels). So $H(p)$ is exactly the infimum of the loss at that position: with a one-hot target it
can approach but never go below `0`, and with smoothing it can never go below $H(p) > 0$. $H(p)$ depends
only on $V$ and $\varepsilon$, not on which class is the target, so in the example of Part 3 ($V = 3$,
$\varepsilon = 0.2$) both positions have $H(p) \approx 0.4851$, and so does their mean: below the `0.6452`
that Part 3's example computed for one particular choice of `logits`.

**(c)** Since $\log q_j = z_j - \log \sum_k e^{z_k}$, and the derivative of $\log \sum_k e^{z_k}$ with
respect to $z_i$ is $e^{z_i} / \sum_k e^{z_k} = q_i$, we get
$\partial \log q_j / \partial z_i = \delta_{ij} - q_i$. Then

$$\frac{\partial H(p, q)}{\partial z_i} = -\sum_j p_j \frac{\partial \log q_j}{\partial z_i} = -\sum_j p_j(\delta\_{ij} - q_i) = -p_i + q_i \sum_j p_j = q_i - p_i,$$

using $\sum_j p_j = 1$ and that $p$ does not depend on $z$. Averaging over $N$ unmasked positions scales
every one of their gradients by $1/N$, and a masked position, which is not in the loss, contributes the
zero vector. `cross_entropy_grad` builds this without allocating a $(B, T, V)$ target tensor:

1. `probs = np.exp(_log_softmax(logits[valid]))` is $q$ at the $N$ valid positions only;
2. `g = probs - label_smoothing / V` subtracts the uniform part $\varepsilon / V$ of $p$ everywhere, and the
   indexed `-=` subtracts the one-hot part $1 - \varepsilon$ at each target class, so `g` is $q - p$;
3. `grad[valid] = g / n_valid` scatters the rows back into a zero-initialized `grad`, so masked rows stay
   zero, even when their logits are `NaN` or `Inf`.

At the second position of the example, with $\varepsilon = 0.2$: $q = (0.0066, 0.0066, 0.9867)$ and
$p = (0.0667, 0.0667, 0.8667)$, so $q - p = (-0.0600, -0.0600, 0.1200)$, and dividing by $N = 2$ gives the
gradient row $(-0.0300, -0.0300, 0.0600)$. The positive entry at the target class means that a gradient
step lowers that logit: smoothing pushes back on a prediction more confident than
$p_y = 1 - \varepsilon + \varepsilon / V$.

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

### Follow-ups

- **Why not scale by `0` and divide by `B * T` instead.** The two only agree when nothing is masked; once
  the fraction of masked positions varies across batches (different amounts of padding), dividing by
  `B * T` shrinks the effective gradient for batches with more padding, while dividing by the unmasked
  count keeps every real token's contribution the same size regardless of how much padding sits next to it.
- **Per-token vs. per-sequence averaging.** Averaging over every unmasked token, as above, gives longer
  sequences more total weight in the loss; averaging each sequence first and then averaging those $B$
  numbers gives every sequence equal weight regardless of its length.
- **`float16` and log-sum-exp.** Subtracting the maximum removes the overflow (`exp` in `float16` overflows
  above $z \approx 11.09$), but terms with $e^{z_v - m} < 6 \times 10^{-8}$ become `0` and values near 12 are
  spaced about `0.008` apart. Mixed-precision training therefore usually computes this step in `float32`.
- **Label smoothing and calibration.** Because the loss floor is $H(p) > 0$ rather than $0$, training no
  longer pushes `logits` towards $\pm\infty$ to drive the predicted probability of the target to `1`,
  which tends to make the model's confidence track its accuracy more closely.
- **Relation to `log_softmax` + `nll_loss`.** PyTorch documents `nn.CrossEntropyLoss` as `LogSoftmax`
  followed by `NLLLoss` in one step, and `cross_entropy(logits, y)` agrees with
  `nll_loss(log_softmax(logits, dim=-1), y)` to floating-point precision.

<details>
<summary>Checks (runnable)</summary>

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
