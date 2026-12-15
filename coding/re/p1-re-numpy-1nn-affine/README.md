# NumPy 1-NN as an Affine Layer

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding with derivation · NumPy | ★★★★☆ | Medium | MLE · RE | numpy, vectorization, broadcasting, linear-algebra | 2 parts / 60 min |
<!-- meta:end -->

## Problem

`X_train` is a float array of shape `(n, d)` with $n \ge 1$. Its rows $x_0, \dots, x_{n-1} \in \mathbb{R}^d$
are the training points. `y_train` is an integer array of shape `(n,)`, and `y_train[i]` is the class
label of $x_i$, one of the integers $0, 1, \dots, c - 1$. `X_query` is a float array of shape `(m, d)`
whose rows $q_0, \dots, q_{m-1}$ are the points to classify.

*1-nearest-neighbour (1-NN) classification* gives a query $q$ the label of the training point closest
to it. Closeness is measured by the *squared Euclidean distance*

```math
\lVert q - x_i \rVert^2 = \sum_{k=0}^{d-1} (q_k - x_{ik})^2 ,
```

and when several training points are equally close, the one with the smallest index wins:

```math
\mathrm{nn}(q) = \text{the smallest } i \text{ such that } \lVert q - x_i \rVert^2 = \min_k \lVert q - x_k \rVert^2 .
```

The predicted label of $q$ is `y_train[nn(q)]`. Part 1(b) replaces the squared Euclidean distance by
another distance and keeps the rule for ties and the label. Take $1 \le n, m \le 2000$ and
$1 \le d \le 50$ throughout. Implement the following two parts using NumPy only, without calling `scipy.spatial`,
`sklearn`, or any other external distance or machine-learning library.

### Part 1 — 1-NN without Python loops

**(a)** Return the predicted labels of all $m$ queries. The code must not iterate in Python over training
points, queries or coordinates: no `for` or `while`, no comprehension, no `map`, no `np.vectorize`.
Every step is an operation on whole arrays. State the shape of every intermediate array.

```py
def predict_1nn(X_train: np.ndarray, y_train: np.ndarray, X_query: np.ndarray) -> np.ndarray:
    """Shapes: X_train (n, d) float, y_train (n,) int, X_query (m, d) float.
    Returns the predicted labels, shape (m,)."""
```

Example with $n = 4$, $d = 2$, $m = 3$:

```text
X_train = [[0, 0],        y_train = [2, 0, 0, 1]        X_query = [[1, 0],
           [2, 0],                                                 [2, 1],
           [0, 2],                                                 [2, 3]]
           [3, 3]]
```

| query | sq. distance to $x_0$ | to $x_1$ | to $x_2$ | to $x_3$ | $\mathrm{nn}(q)$ | predicted label |
| --- | --- | --- | --- | --- | --- | --- |
| $q_0 = (1, 0)$ | 1 | 1 | 5 | 13 | 0 (tie between 0 and 1) | `y_train[0]` = 2 |
| $q_1 = (2, 1)$ | 5 | 1 | 5 | 5 | 1 | `y_train[1]` = 0 |
| $q_2 = (2, 3)$ | 13 | 9 | 5 | 1 | 3 | `y_train[3]` = 1 |

The function returns `[2, 0, 1]`.

**(b)** Use the *L1 distance* (also called the Manhattan or taxicab distance) in place of the squared
Euclidean distance:

```math
\lVert q - x_i \rVert_1 = \sum_{k=0}^{d-1} \lvert q_k - x_{ik} \rvert .
```

The rule for the loops is that of (a), with one exception: a single `for` over consecutive blocks of
`block` queries is allowed, and no array may have more than `block * n * d` entries. State why the
method of (a) does not apply.

```py
def predict_1nn_l1(X_train: np.ndarray, y_train: np.ndarray, X_query: np.ndarray,
                   block: int = 64) -> np.ndarray:
    """Shapes: X_train (n, d) float, y_train (n,) int, X_query (m, d) float.
    Returns the predicted labels, shape (m,). The queries are processed `block` rows at a time."""
```

Example with `X_train` and `y_train` of (a) and three other queries:

| query | L1 distance to $x_0$ | to $x_1$ | to $x_2$ | to $x_3$ | nearest index | predicted label |
| --- | --- | --- | --- | --- | --- | --- |
| $q_0 = (2, 2)$ | 4 | 2 | 2 | 2 | 1 (tie between 1, 2 and 3) | `y_train[1]` = 0 |
| $q_1 = (0, 1)$ | 1 | 3 | 1 | 5 | 0 (tie between 0 and 2) | `y_train[0]` = 2 |
| $q_2 = (4, 2)$ | 6 | 4 | 4 | 2 | 3 | `y_train[3]` = 1 |

The function returns `[0, 2, 1]`. The squared Euclidean distance would send $q_0$ to the training point
with index 3 and give the label 1.

### Part 2 — The same prediction as an affine layer followed by an activation

An *affine layer* (also called a fully connected or linear layer, `torch.nn.Linear` in PyTorch) maps an
input vector $x \in \mathbb{R}^d$ to $Wx + b$. The *weight matrix* $W$ and the *bias vector* $b$ do not
depend on $x$. An *activation function* is a fixed non-linear function applied to the output of a
layer. Here it is the *softmax*, which maps $z \in \mathbb{R}^n$ to a vector of $n$ probabilities:

```math
\mathrm{softmax}(z)_i = \frac{e^{z_i}}{\sum_{k} e^{z_k}} .
```

The network of this part sends a query through one affine layer with $n$ outputs, applies the softmax,
takes the index of the largest probability (the smallest such index if there are several, which is
what `np.argmax` returns) and looks this index up in `y_train`.

**(a)** For a single query $q \in \mathbb{R}^d$ written as a column vector, find
$W_1 \in \mathbb{R}^{n \times d}$ and $b_1 \in \mathbb{R}^n$, computed from the training set alone, such
that for every $q$

```math
\arg\max_i \mathrm{softmax}(W_1 q + b_1)_i = \mathrm{nn}(q) ,
```

including the rule for ties. Prove the equality.

**(b)** Implement the forward pass for the whole batch `X_query`, whose rows are the queries:
`logits = X_query @ W + b` with `W` of shape `(d, n)` and `b` of shape `(n,)`, followed by the softmax
of each row. `X_query` may be used in this one expression only. Say how `W` and `b` are obtained from
$W_1$ and $b_1$.

```py
def affine_layer(X_train: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
    """Builds the layer from X_train of shape (n, d). Returns W of shape (d, n) and b of shape (n,)."""

def predict_1nn_affine(X_train: np.ndarray, y_train: np.ndarray,
                       X_query: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
    """Forward pass. Returns (probs, labels): probs[j] = softmax(logits[j]), shape (m, n),
    and labels[j] = y_train[argmax(logits[j])], shape (m,): the index of the largest probability."""
```

For the data of Part 1, `probs` has shape `(3, 4)`, each of its rows sums to 1, and `labels` is again
`[2, 0, 1]`. For every input, `labels` must equal the output of `predict_1nn`.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Confirm with the interviewer before coding: whether the queries come one at a time or as an `(m, d)`
batch; whether "no loops" also excludes comprehensions and `np.vectorize` (assumed here); the distance
and the rule for ties; and in Part 2 whether the layer is wanted for a column vector, $W_1 q + b_1$, or
for a batch of rows, `X_query @ W + b`.

### Part 1

**(a) The idea.** The direct loop-free version subtracts with broadcasting,
`X_query[:, None, :] - X_train[None, :, :]`, then squares and sums over the last axis. It is correct but allocates
an `(m, n, d)` array, one difference for every query, training point and coordinate. Expanding the square avoids
it, because the only term of the expansion that involves both points is their inner product:

$$\lVert q - x \rVert^2 = (q - x)^\top (q - x) = \lVert q \rVert^2 - 2 q^\top x + \lVert x \rVert^2 .$$

**One matrix product for all pairs.** With $Q$ = `X_query` and $X$ = `X_train`, the inner products of all pairs
are the entries of $Q X^\top$, so entry $(j, i)$ of the $m \times n$ matrix of squared distances is

$$D\_{ji} = \lVert q_j \rVert^2 + \lVert x_i \rVert^2 - 2 (Q X^\top)\_{ji} .$$

**Shapes.** The squared norms are computed once per point: `query_sq` has shape `(m,)` and `train_sq` shape
`(n,)`. In `dist_sq`, `query_sq[:, None]` has shape `(m, 1)` and adds $\lVert q_j \rVert^2$ to every entry of row
$j$, and `train_sq[None, :]` has shape `(1, n)` and adds $\lVert x_i \rVert^2$ to every entry of column $i$;
broadcasting brings both to `(m, n)`, the shape of `X_query @ X_train.T`. Without `[:, None]` the sum fails when
$m \ne n$, and when $m = n$ it silently adds $\lVert q_j \rVert^2$ to column $j$ instead of row $j$.

**Ties and labels.** In each row, `np.argmin` returns the first index where the minimum occurs, which is the rule
of the statement: the smallest index among the closest points. `y_train[nearest_idx]` then turns the indices into
labels. In the example, the rows of `dist_sq` are the rows of the table in the statement:

```text
train_sq              (4,)    [0, 4, 4, 18]
query_sq              (3,)    [1, 5, 13]
X_query @ X_train.T   (3, 4)  [[0, 2, 0, 3], [0, 4, 2, 9], [0, 4, 6, 15]]
dist_sq               (3, 4)  [[1, 1, 5, 13], [5, 1, 5, 5], [13, 9, 5, 1]]
nearest_idx           (3,)    [0, 1, 3]    row 0 has its minimum at 0 and 1, argmin takes 0
y_train[nearest_idx]  (3,)    [2, 0, 1]
```

**Cost.** The matrix product takes $O(mnd)$ time; the norms, the sums and the argmin add only
$O((m + n) d + mn)$. The extra memory is $O(mn)$ for `dist_sq`. The square root is increasing, so the Euclidean
distance itself has the same argmin and is never needed.

```python
import numpy as np


def predict_1nn(X_train: np.ndarray, y_train: np.ndarray, X_query: np.ndarray) -> np.ndarray:
    """Shapes: X_train (n, d) float, y_train (n,) int, X_query (m, d) float.
    Returns the predicted labels, shape (m,)."""
    # broadcasting q - x over all pairs builds an (m, n, d) array; expanding the square removes the third axis:
    # dist_sq = ||q - x||^2 = (q - x)^T (q - x) = ||q||^2 + ||x||^2 - 2 q^T x
    # so with Q = X_query and X = X_train, D_ji = ||q_j||^2 + ||x_i||^2 - 2 (Q @ X^T)_ji, one matrix product
    # sqrt is increasing, so the Euclidean distance has the same argmin and we never compute it
    train_sq = np.sum(X_train**2, axis=1)  # (n,), warning: sum each matrix first to avoid O(mnd) space in dist_sq
    query_sq = np.sum(X_query**2, axis=1)  # (m,)

    dist_sq = query_sq[:, None] + train_sq[None, :] - 2 * X_query @ X_train.T  # (m, 1) + (1, n) - (m, n) => (m, n)
    # warning: the matrix multiplication is @, not *
    # warning: without [:, None] the sum fails if m != n, and if m == n it adds |q_j|^2 to column j
    # rounding can leave entries such as -7e-15, harmless for argmin; clip at 0 before any sqrt

    nearest_idx = np.argmin(dist_sq, axis=1)  # (m,), argmin returns the first minimum, which is the tie rule

    return y_train[nearest_idx]  # (m,), warning: we need the label, not the index
```

**(b) Why the method of (a) does not apply.** The L1 distance does not expand like the squared one. For the
squared distance each coordinate gives $(q_k - x_k)^2 = q_k^2 - 2 q_k x_k + x_k^2$: a term of $q$ alone, a term of
$x$ alone and a product, and the products add up to the inner product $q^\top x$, one matrix product for all
pairs. $\lvert q_k - x_k \rvert$ has no such split, so there is no matrix product to hand the work to, and the $d$
differences of every pair have to be formed.

**Broadcasting the differences.** `X_query[:, None, :] - X_train[None, :, :]` gives an `(m, n, d)` array, and
`np.abs` followed by a sum over the last axis gives the `(m, n)` distances. The time is still $O(mnd)$, but it is
elementwise work instead of a matrix product, so it runs much slower than (a) at equal size. The memory is the
real constraint: $8mnd$ bytes for float64, 1.6 GB at $m = n = 2000$, $d = 50$.

**Blocks of queries.** The rows of `X_query` are independent, so the loop sends `block` of them at a time: `diff`
has shape `(block, n, d)`, `dist_l1` has shape `(block, n)`, and the `np.argmin` of each row, again the first
minimum, fills `nearest_idx[start:end]`. The peak falls to $8 \cdot \text{block} \cdot nd$ bytes, 51 MB for
`block = 64`, as long as no second array of that size is alive: `np.abs(diff, out=diff)` writes the absolute
values over `diff` instead of into a new array, and `del diff` frees the block at the end of each iteration;
without it, the name `diff` would keep the old block alive while the next difference is computed. With
`block = 2` the example of the statement runs in two blocks, the second one shorter because the slice stops at the
end of `X_query`:

```text
start = 0, end = 2   diff (2, 4, 2)   dist_l1 [[4, 2, 2, 2], [1, 3, 1, 5]]   ->  nearest_idx[0:2] = [1, 0]
start = 2, end = 4   diff (1, 4, 2)   dist_l1 [[6, 4, 4, 2]]                 ->  nearest_idx[2:4] = [3]
y_train[nearest_idx] = y_train[[1, 0, 3]] = [0, 2, 1]
```

**A loop over the coordinates** that adds `np.abs(X_query[:, k, None] - X_train[None, :, k])` to an `(m, n)` array
needs only $O(mn)$ memory, but it is a Python loop over coordinates, which is excluded.

```python
def predict_1nn_l1(X_train: np.ndarray, y_train: np.ndarray, X_query: np.ndarray,
                   block: int = 64) -> np.ndarray:
    """Shapes: X_train (n, d) float, y_train (n,) int, X_query (m, d) float.
    Returns the predicted labels, shape (m,). The queries are processed `block` rows at a time."""
    # the squared distance splits, (q_k - x_k)^2 = q_k^2 - 2 q_k * x_k + x_k^2, and its q_k * x_k terms sum
    # to q^T x, one matrix product for all pairs, as in (a)
    # dist_l1 = sum_k |q_k - x_k|, and |q_k - x_k| has no q_k * x_k term to move into a matrix product
    # so we form the differences themselves, 8 * m * n * d bytes in float64 (1.6 GB at m = n = 2000, d = 50),
    # but only for `block` queries at a time to cap the memory: 8 * block * n * d bytes (51 MB for block = 64)
    nearest_idx = np.empty(len(X_query), dtype=int)  # (m,)
    for start in range(0, len(X_query), block):  # a loop over blocks of queries, not over points
        end = start + block
        diff = X_query[start:end, None, :] - X_train[None, :, :]  # (B, 1, d) - (1, n, d) => (B, n, d)
        np.abs(diff, out=diff)  # in-place abs avoids holding two (B, n, d) arrays at once
        dist_l1 = diff.sum(axis=2)  # (B, n, d) => (B, n), warning: abs before the sum, |sum| is not sum of |.|
        del diff  # warning: free this block now, or the next one is allocated while it is still alive
        nearest_idx[start:end] = np.argmin(dist_l1, axis=1)  # (B,), the first minimum is the tie rule
    return y_train[nearest_idx]  # (m,), warning: we need the label, not the index
```

### Part 2

**(a) Dropping the shift.** Fix a query $q$ and look at its row of $D$. The term $\lVert q \rVert^2$ is the same
for every $i$. It shifts the whole row by a constant, so it changes neither the index of the minimum nor which
entries tie. Drop it and flip the sign:

$$z_i = 2 x_i^\top q - \lVert x_i \rVert^2 = \lVert q \rVert^2 - \lVert q - x_i \rVert^2 .$$

**The layer.** This is affine in $q$, namely $z = W_1 q + b_1$ with

$$W_1 = 2X \in \mathbb{R}^{n \times d} \quad (\text{row } i \text{ is } 2 x_i^\top), \qquad (b_1)\_i = -\lVert x_i \rVert^2 ,$$

and both depend on the training set only. The dropped term is quadratic in $q$, so no affine layer could have
produced it. It is not needed only because the argmax ignores a shift.

**Ties.** Since $z_i$ is the same constant $\lVert q \rVert^2$ minus the squared distance to $x_i$, the indices
where $z$ is largest are exactly the indices where the distance is smallest. The argmax and $\mathrm{nn}$ both take
the smallest index of this set, so $\arg\max_i z_i = \mathrm{nn}(q)$, ties included.

**The softmax keeps the argmax.** All $`p_i = \mathrm{softmax}(z)_i`$ share one positive denominator and
$t \mapsto e^t$ is strictly increasing, so $p_i > p_k$ if and only if $z_i > z_k$, and $p_i = p_k$ if and only if
$z_i = z_k$. Order and ties are preserved, which completes the proof. In floating point the softmax can still
round two distinct logits to the same probability: `softmax([[-1e-17, 0.]])` is `[[0.5, 0.5]]`, whose argmax is
0, while the larger logit is at index 1. So the code takes the argmax of the logits, the same index in exact
arithmetic.

For the data of Part 1 and the query $q_1 = (2, 1)$ with $\lVert q_1 \rVert^2 = 5$:

$`\displaystyle W_1 = \begin{pmatrix} 0 & 0 \\ 4 & 0 \\ 0 & 4 \\ 6 & 6 \end{pmatrix},\quad b_1 = \begin{pmatrix} 0 \\ -4 \\ -4 \\ -18 \end{pmatrix},\quad z = W_1 q_1 + b_1 = \begin{pmatrix} 0 \\ 4 \\ 0 \\ 0 \end{pmatrix},\quad 5 - z = \begin{pmatrix} 5 \\ 1 \\ 5 \\ 5 \end{pmatrix}`$

The last vector is the row of $q_1$ in the table of Part 1.

**Other layers.** The pair $(W_1, b_1)$ is not unique: $(cW_1, cb_1 + t\mathbf{1})$ with any $c > 0$ and any $t$
has the same argmax, since $c z_i + t$ orders the indices as $z_i$ does, and $c$ acts as an inverse temperature.
The softmax ignores a common shift, $e^{z_i + t} / \sum_k e^{z_k + t} = e^{z_i} / \sum_k e^{z_k}$, so with $c = 1$
it cancels the shift by $\lVert q \rVert^2$ as well, and the probabilities are Gaussian kernel weights,
$p_i = e^{-\lVert q - x_i \rVert^2} / \sum_k e^{-\lVert q - x_k \rVert^2}$.

**(b) Rows instead of columns.** Row $j$ of `logits` is the transpose of the single-query formula:
$(W_1 q_j + b_1)^\top = q_j^\top W_1^\top + b_1^\top$. Stacking the $m$ rows gives
$Z = Q W_1^\top + \mathbf{1} b_1^\top$, hence `W = W_1.T = 2 * X_train.T` of shape `(d, n)`, and `b = b_1`,
which broadcasting adds to every row. `torch.nn.Linear(d, n)` uses both conventions at once: it stores
a weight of shape `(n, d)`, which is $W_1$, and computes `x @ weight.T + bias`.

**`softmax`.** The logits grow like the squared norms of the points, and `np.exp` overflows to `inf` from about
710 on, so the direct formula already gives `nan` (`inf / inf`) for logits such as `[1872, 1873]`. Since the
softmax ignores a common shift, the code first subtracts the largest logit of each row: the result is unchanged,
every exponent is at most 0 and the largest is exactly 0, so the denominator is at least 1. The maximum and the sum
are taken over `axis=-1`, one distribution per query, so the same function serves one query of shape `(n,)` and a
batch of shape `(m, n)`.

**The forward pass.** `predict_1nn_affine` uses `X_query` only in `logits = X_query @ W + b`, applies the softmax
and looks up `y_train` at the argmax of each row of `logits`. For the data of Part 1, row $j$ of `logits` is
$\lVert q_j \rVert^2$ minus row $j$ of `dist_sq`, and row 0 keeps the tie of $q_0$ between indices 0 and 1:

```text
logits (3, 4)      probs (3, 4), rounded              argmax   label
[0, 0, -4, -12]    [0.4955, 0.4955, 0.0091, 0.0000]   0        2
[0, 4, 0, 0]       [0.0174, 0.9479, 0.0174, 0.0174]   1        0
[0, 4, 8, 12]      [0.0000, 0.0003, 0.0180, 0.9817]   3        1
```

```python
def affine_layer(X_train: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
    """Builds the layer from X_train of shape (n, d). Returns W of shape (d, n) and b of shape (n,)."""
    # for one query q, ||q - x_i||^2 = ||q||^2 - 2 x_i^T q + ||x_i||^2, and ||q||^2 shifts the whole row of
    # distances by one constant, which moves neither the argmin nor the ties; we drop it and flip the sign:
    # z_i = 2 x_i^T q - ||x_i||^2 = ||q||^2 - ||q - x_i||^2, largest exactly where the distance is smallest
    # z = W_1 q + b_1 is affine in q, with W_1 = 2 X (row i is 2 x_i^T) and (b_1)_i = -||x_i||^2
    # row j of logits is (W_1 q_j + b_1)^T = q_j^T W_1^T + b_1^T, so stacking the m rows gives
    #   logits = X_query @ W_1^T + b_1, hence W = W_1^T = 2 * X_train.T and b = b_1
    return 2 * X_train.T, -np.sum(X_train**2, axis=1)  # (d, n), (n,), warning: W is the transpose of W_1


def softmax(logits: np.ndarray) -> np.ndarray:
    """Softmax over the last axis; works for both 1D (n,) and 2D (m, n)."""
    # softmax(z - t) = softmax(z) for any constant t (exp(-t) cancels), so we take t = max(z): every exp is <= 1
    logits = logits - logits.max(axis=-1, keepdims=True)  # warning: logits grow like |x|^2, exp(1000) is inf
    exp_logits = np.exp(logits)
    return exp_logits / exp_logits.sum(axis=-1, keepdims=True)  # warning: axis=-1, one distribution per query


def predict_1nn_affine(X_train: np.ndarray, y_train: np.ndarray,
                       X_query: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
    """Forward pass. Returns (probs, labels): probs[j] = softmax(logits[j]), shape (m, n),
    and labels[j] = y_train[argmax(logits[j])], shape (m,): the index of the largest probability."""
    W, b = affine_layer(X_train)
    logits = X_query @ W + b  # (m, d) @ (d, n) + (n,) => (m, n)
    # logits[j, i] = ||q_j||^2 - ||q_j - x_i||^2, and the softmax cancels the shift by ||q_j||^2, so
    # probs[j, i] = exp(-||q_j - x_i||^2) / sum_k exp(-||q_j - x_k||^2), Gaussian kernel weights
    probs = softmax(logits)  # (m, n)
    # in a row, p_i = exp(z_i) / S with one S > 0 and exp strictly increasing, so p_i > p_k iff z_i > z_k and
    # p_i = p_k iff z_i = z_k: argmax(probs) = argmax(logits) = nn(q), with the same ties, in exact arithmetic
    # warning: the argmax of the logits, not of probs: softmax keeps their order, but rounding can turn two
    # distinct logits into a tie, softmax([[-1e-17, 0.]]) is [[0.5, 0.5]], and the argmax would move from 1 to 0
    indices = np.argmax(logits, axis=1)  # (m,)

    return probs, y_train[indices]
```

The layer has one output unit per training point and $nd + n$ parameters, none of them trained: the
network stores the training set in its weights.

### Follow-ups

- **A score per class.** With the one-hot label matrix `Y` of shape `(n, c)`,
  `probs @ Y` has shape `(m, c)` and is a second linear layer. It is a vote of all training points with
  the kernel weights above and can disagree with 1-NN (example in the checks); the 1-NN label needs the
  argmax over the training points first and the lookup in `y_train` second.
- **L1 distance as a network.** The method of Part 1(b) has no affine form: one affine layer with an argmax cannot represent it: the set of $q$ where unit $i$ wins
  is an intersection of half-spaces, hence convex, while an L1 nearest-neighbour cell need not be. Two
  layers are enough: $nd$ hidden units $q_k - x_{ik}$ with the activation $\lvert t \rvert$, then minus the
  sum of each group of $d$ units (both in the checks).
- **Cosine similarity.** Divide every training row by its norm and use $W = \hat{X}^\top$, $b = 0$. The
  norm of the query is a positive factor common to its whole row of logits and does not move the argmax.
- **$`m \times n`$ does not fit in memory.** Build `W` and `b` once and send `X_query` through in blocks of
  $B$ rows. The rows are independent, so the result is identical and the extra memory is $O(Bn)$.
- **Complexity.** $O(mnd)$ time, dominated by the matrix product, and $O(mn)$ extra memory, against
  $O(mnd)$ memory for the broadcast difference. For very large $n$, exact search gives way to an
  approximate nearest-neighbour index such as HNSW or IVF.

<details>
<summary>Checks and the code for the follow-ups (runnable)</summary>

```python
import tracemalloc


def nearest_indices_loops(X_train, X_query, p=2):           # the definition, with two explicit loops; p=1 is L1
    nearest = []
    for q in X_query:
        best, best_dist = 0, np.inf
        for i, x in enumerate(X_train):
            dist = np.sum(np.abs(q - x) ** p)
            if dist < best_dist:                            # warning: strict <, so the first minimum is kept
                best, best_dist = i, dist
        nearest.append(best)
    return np.array(nearest)


def nearest_indices_broadcast(X_train, X_query, p=2):       # (m, n, d) differences; p=1 is the L1 distance
    diff = X_query[:, None, :] - X_train[None, :, :]
    return np.argmin(np.sum(np.abs(diff) ** p, axis=2), axis=1)


def predict_1nn_blocks(X_train, y_train, X_query, block=1024):
    W, b = affine_layer(X_train)
    nearest = np.empty(len(X_query), dtype=np.intp)
    for start in range(0, len(X_query), block):             # a loop over blocks of queries, not over points
        nearest[start:start + block] = np.argmax(X_query[start:start + block] @ W + b, axis=1)
    return y_train[nearest]


def predict_1nn_l1_network(X_train, y_train, X_query):
    n, d = X_train.shape
    W1 = np.tile(np.eye(d), (1, n))                         # (d, n*d)  hidden unit i*d + k computes q_k - x_ik
    b1 = -X_train.reshape(-1)                               # (n*d,)
    hidden = np.abs(X_query @ W1 + b1)                      # (m, n*d)  |t| = relu(t) + relu(-t)
    W2 = -np.kron(np.eye(n), np.ones((d, 1)))               # (n*d, n)  minus the sum of each group of d units
    return y_train[np.argmax(hidden @ W2, axis=1)]


# The example of the statement
X_train = np.array([[0., 0.], [2., 0.], [0., 2.], [3., 3.]])
y_train = np.array([2, 0, 0, 1])
X_query = np.array([[1., 0.], [2., 1.], [2., 3.]])
assert predict_1nn(X_train, np.arange(4), X_query).tolist() == [0, 1, 3]  # labels 0..n-1 give the index              # q_0 is a tie between 0 and 1
assert predict_1nn(X_train, y_train, X_query).tolist() == [2, 0, 1]
W, b = affine_layer(X_train)
assert W.T.tolist() == [[0, 0], [4, 0], [0, 4], [6, 6]] and b.tolist() == [0, -4, -4, -18]
z = W.T @ X_query[1] + b                                                    # column form W_1 q + b_1, shape (n,)
assert z.tolist() == [0, 4, 0, 0] and (5 - z).tolist() == [5, 1, 5, 5]
probs, labels = predict_1nn_affine(X_train, y_train, X_query)
assert labels.tolist() == [2, 0, 1] and probs[0, 0] == probs[0, 1] == probs[0].max()

# The example of Part 1(b): the L1 distance, and the answer differs from the squared Euclidean one
X_query_l1 = np.array([[2., 2.], [0., 1.], [4., 2.]])
assert predict_1nn_l1(X_train, np.arange(4), X_query_l1).tolist() == [1, 0, 3]  # ties at q_0 (1, 2, 3) and q_1 (0, 2)
assert predict_1nn_l1(X_train, y_train, X_query_l1).tolist() == [0, 2, 1]
assert predict_1nn(X_train, np.arange(4), X_query_l1).tolist() == [3, 0, 3]

# Random tests against the double loop
rng = np.random.default_rng(0)
ties = ties_l1 = 0
for trial in range(300):
    n, d, m = rng.integers(1, 9), rng.integers(1, 5), rng.integers(1, 8)
    if trial % 2:                   # warning: small integer coordinates produce exact ties and duplicate points
        X_train = rng.integers(0, 3, (n, d)).astype(float)
        X_query = rng.integers(0, 3, (m, d)).astype(float)
    else:
        X_train, X_query = rng.normal(size=(n, d)), rng.normal(size=(m, d))
    y_train = rng.integers(0, 3, n)
    expected = nearest_indices_loops(X_train, X_query)
    dist = np.sum((X_query[:, None, :] - X_train[None, :, :]) ** 2, axis=2)
    ties += np.sum(np.sum(dist == dist.min(axis=1, keepdims=True), axis=1) > 1)

    assert np.array_equal(predict_1nn(X_train, np.arange(n), X_query), expected)
    assert np.array_equal(nearest_indices_broadcast(X_train, X_query), expected)
    W, b = affine_layer(X_train)
    probs, labels = predict_1nn_affine(X_train, y_train, X_query)
    assert W.shape == (d, n) and b.shape == (n,) and probs.shape == (m, n) and labels.shape == (m,)
    assert np.array_equal(np.argmax(probs, axis=1), expected)               # affine layer == distances == loops
    assert np.array_equal(labels, predict_1nn(X_train, y_train, X_query))
    kernel = np.exp(-dist)
    assert np.allclose(probs, kernel / kernel.sum(axis=1, keepdims=True))   # Gaussian kernel weights, rows sum to 1
    assert np.array_equal(predict_1nn_blocks(X_train, y_train, X_query, block=3), labels)
    l1 = nearest_indices_loops(X_train, X_query, p=1)
    assert np.array_equal(nearest_indices_broadcast(X_train, X_query, p=1), l1)
    assert np.array_equal(predict_1nn_l1_network(X_train, y_train, X_query), y_train[l1])
    for block in (1, 3, 64):        # the block size must not change the answer
        assert np.array_equal(predict_1nn_l1(X_train, y_train, X_query, block=block), y_train[l1])
    dist_l1 = np.sum(np.abs(X_query[:, None, :] - X_train[None, :, :]), axis=2)
    ties_l1 += np.sum(np.sum(dist_l1 == dist_l1.min(axis=1, keepdims=True), axis=1) > 1)
assert ties > 100 and ties_l1 > 100  # the tie rule was really exercised

# The block size caps the memory: the full (m, n, d) array would take 40 MB here, the blocks well under 4 MB
tracemalloc.start()
big_train, big_query = rng.normal(size=(500, 20)), rng.normal(size=(500, 20))
predict_1nn_l1(big_train, np.arange(500), big_query, block=8)
assert tracemalloc.get_traced_memory()[1] < 4e6
tracemalloc.stop()

# Softmax: large logits stay finite (1D and 2D); two distinct logits can become a tie, the labels must not
assert np.allclose(softmax(np.array([1872., 1873.])), [0.26894142, 0.73105858])
assert np.allclose(softmax(np.array([[1872., 1873.]])), [[0.26894142, 0.73105858]])
tiny = np.array([[-1e-17, 0.0]])
assert np.argmax(tiny, axis=1)[0] == 1 and softmax(tiny).tolist() == [[0.5, 0.5]]
X_tie, y_tie, origin = np.array([[1e-9, 0.0], [0.0, 0.0]]), np.array([5, 7]), np.array([[0.0, 0.0]])
assert predict_1nn_affine(X_tie, y_tie, origin)[1].tolist() == predict_1nn(X_tie, y_tie, origin).tolist() == [7]

# Follow-up: the soft vote disagrees with 1-NN. The nearest point has class 0, class 1 gets 0.64 of the vote
X1, y1 = np.array([[0.0], [1.1], [1.1]]), np.array([0, 1, 1])
probs, labels = predict_1nn_affine(X1, y1, np.array([[0.5]]))
votes = probs @ np.eye(2)[y1]                                               # (1, 3) @ (3, 2) -> (1, 2)
assert labels[0] == 0 and np.argmax(votes[0]) == 1 and round(votes[0, 1], 2) == 0.64

# Follow-up: an L1 nearest-neighbour cell that is not convex. A and B belong to x_0, their midpoint to x_1
X2 = np.array([[0., 0.], [2., 1.]])
A, B = np.array([0.4, 2.0]), np.array([1.4, 0.0])
assert nearest_indices_broadcast(X2, np.stack([A, B, (A + B) / 2]), p=1).tolist() == [0, 0, 1]
```

</details>

</details>
