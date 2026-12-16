# Multi-Head Self-Attention in NumPy

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding · NumPy | ★☆☆☆☆ | Medium | RE · MLE · RS | attention, transformer, numpy, numerical-stability, masking | 2 parts | Onsite |
<!-- meta:end -->

## Problem

`x` is a float array of shape `(B, T, d_model)`: `B` sequences of `T` tokens, each token a vector of
`d_model` numbers. A *self-attention layer* replaces every token by a weighted mix of the tokens of its
own sequence. For a query matrix $Q$ and a key matrix $K$ of shape `(T, d)` and a value matrix $V$ of
shape `(T, d_v)`, *scaled dot-product attention* is

```math
\mathrm{Attention}(Q, K, V) = \mathrm{softmax}\Bigl(\frac{Q K^\top}{\sqrt{d}}\Bigr) V,
```

where the softmax normalises each row of the `(T, T)` score matrix $S = Q K^\top / \sqrt{d}$. Row $i$
holds the weights that position $i$ gives to the positions $j = 0, \dots, T - 1$; they are positive and
sum to 1. Under a *causal mask*, position $i$ may attend only to the positions $j \le i$: the others get
weight 0, and the softmax normalises over the visible ones. Complete the following two parts in NumPy,
without calling an attention routine of any library, and check both parts against PyTorch
(`torch.nn.functional.scaled_dot_product_attention`, `torch.nn.MultiheadAttention`) or against a loop
written straight from the definitions.

### Part 1 — Scaled dot-product attention

Implement `scaled_dot_product_attention(q, k, v, causal)` for one head. The arrays may carry any number
of leading axes, such as a batch axis and a head axis, matched one to one; attention runs over the last
two axes. The result must be finite and accurate even when the scores are as large as `1e4` in absolute
value.

```py
def scaled_dot_product_attention(q: np.ndarray, k: np.ndarray, v: np.ndarray,
                                 causal: bool = False) -> np.ndarray:
    """q, k: shape (..., T, d), v: shape (..., T, d_v), float arrays with the same leading axes.
    Returns softmax(q @ k^T / sqrt(d)) @ v over the last two axes, shape (..., T, d_v). With
    causal=True, position i attends to positions 0..i only. Finite for scores up to 1e4 in size."""
```

Example, with $T = 3$ and $d = d_v = 2$:

```text
q = [[1, 0], [0, 1], [1, 1]]
k = [[1, 0], [1, 1], [0, 1]]
v = [[1, 2], [3, 0], [0, 4]]

q @ k.T / sqrt(2)     = [[0.7071, 0.7071, 0.    ],
                         [0.    , 0.7071, 0.7071],
                         [0.7071, 1.4142, 0.7071]]
weights, causal=True  = [[1.    , 0.    , 0.    ],      # row 0 sees key 0 only
                         [0.3302, 0.6698, 0.    ],      # row 1 sees keys 0 and 1
                         [0.2483, 0.5035, 0.2483]]      # row 2 sees all three keys
output,  causal=True  = [[1.    , 2.    ],
                         [2.3395, 0.6605],
                         [1.7587, 1.4895]]
```

`scaled_dot_product_attention(q, k, v, causal=True)` returns the output above, whose first row is
exactly `v[0]`. With `causal=False`, row 2 stays the same and row 0 becomes approximately
`[1.6044, 1.5933]`.

### Part 2 — The multi-head layer

The layer has four weight matrices `w_q`, `w_k`, `w_v` and `w_o` of shape `(d_model, d_model)`, applied
on the right: `x @ w_q` has shape `(B, T, d_model)`. The number of heads `n_head` divides `d_model`, and
every head has the width `d_head = d_model // n_head`. Head `h` owns the columns `h * d_head` to
`(h + 1) * d_head - 1` of `x @ w_q`, `x @ w_k` and `x @ w_v`. In every sequence it runs Part 1 on these
column blocks, with the same `causal` flag, and writes its output into the same columns of a
`(B, T, d_model)` array. The layer returns that array times `w_o`, and raises `ValueError` when
`n_head` does not divide `d_model`.

```py
def multi_head_attention(x: np.ndarray, w_q: np.ndarray, w_k: np.ndarray, w_v: np.ndarray,
                         w_o: np.ndarray, n_head: int, causal: bool = False) -> np.ndarray:
    """x: shape (B, T, d_model). w_q, w_k, w_v, w_o: shape (d_model, d_model), applied as x @ w.
    Head h attends with the columns h * d_head to (h + 1) * d_head - 1 of x @ w_q, x @ w_k and
    x @ w_v, where d_head = d_model // n_head, and writes the same columns. Returns the merged heads
    @ w_o, shape (B, T, d_model). Raises ValueError if n_head does not divide d_model."""
```

Example, with all four weight matrices equal to the identity, so that every head attends with its own
columns of `x`:

```text
x = [[[1, 0, 2, 0],
      [0, 1, 0, 2]]]                    # B = 1, T = 2, d_model = 4
w_q = w_k = w_v = w_o = np.eye(4)
n_head = 2                              # so d_head = 2

x[0, :, 0:2] = [[1, 0], [0, 1]]    weights = [[0.6698, 0.3302], [0.3302, 0.6698]]    # head 0
x[0, :, 2:4] = [[2, 0], [0, 2]]    weights = [[0.9442, 0.0558], [0.0558, 0.9442]]    # head 1

output = [[[0.6698, 0.3302, 1.8884, 0.1116],
           [0.3302, 0.6698, 0.1116, 1.8884]]]
```

With `n_head = 1`, the same call returns approximately
`[[[0.9241, 0.0759, 1.8483, 0.1517], [0.0759, 0.9241, 0.1517, 1.8483]]]`: a single head of width 4
divides the scores by 2 instead of $\sqrt{2}$, and all four columns of a row share one set of weights.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Two points worth confirming before coding: the weight layout, here `x @ w`, so that row `r` of `w`
belongs to input feature `r`, while PyTorch's `nn.Linear` and `nn.MultiheadAttention` store the transpose
and compute `x @ W.T`, so weights copied from PyTorch need a `.T`; and whether the projections carry
biases or the layer applies dropout (neither here; a bias adds `+ b` after each product).

### Part 1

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

### Part 2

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

On random inputs this matches `torch.nn.MultiheadAttention(d_model, n_head, bias=False,
batch_first=True)` once its `in_proj_weight` holds `w_q.T`, `w_k.T`, `w_v.T` stacked and its
`out_proj.weight` holds `w_o.T`, with the causal mask passed as `attn_mask`, where `True` marks a hidden key, the
opposite of `visible`. It also matches a loop over sequences, heads and positions written from the definitions
(see the checks).

### Follow-ups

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

<details>
<summary>Checks (runnable)</summary>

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
