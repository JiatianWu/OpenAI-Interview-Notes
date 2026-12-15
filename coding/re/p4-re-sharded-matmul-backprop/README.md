# Sharded Matmul: Forward, Backward, Bug Hunt

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Derivation, coding and debugging · NumPy / PyTorch | ★☆☆☆☆ | Hard | MLE · RE | linear-algebra, parallelism, autograd, numpy, pytorch, debugging | 3 parts |
<!-- meta:end -->

## Problem

Let $X$ have shape `(B, d_in)`, $W$ have shape `(d_in, d_out)`, and $Y = XW$ have shape `(B, d_out)`. A
*device* is one entry of a Python list holding a NumPy array; the whole computation still runs on a
single machine, and every exchange of data between devices goes through one of two explicit functions
(Part 3 uses only the first):

- `all_gather(shards, axis)`: `shards[k]` is device $k$'s piece of a logically single array, split
  along `axis`. Returns a list of length $n$ in which every entry is the same array, the concatenation
  of all the shards along `axis`.
- `all_reduce(shards)`: `shards[k]` is device $k$'s own array, all of the same shape, each holding a
  partial contribution to a sum. Returns a list of length $n$ in which every entry is the same array,
  the elementwise sum of all the shards.

A *shard* of a matrix is a contiguous slice along one of its axes, assigned to one device. In
*column-parallel* sharding, $W$ is split along its output axis (`axis=1`, size `d_out`) into shards
$W_0, \dots, W_{n-1}$, and every device holds a full copy of $X$. In *row-parallel* sharding, $W$ is
split along its input axis (`axis=0`, size `d_in`) into shards $W_0, \dots, W_{n-1}$, and $X$ is split
along its own feature axis (also size `d_in`) to match, so device $k$ holds only $X_k$, the columns of
$X$ that line up with the rows of $W_k$. When the length of the axis being split is not divisible by
$n$, the remainder is spread one entry at a time over the first shards: with `d_out = 7` and $n = 3$
devices the column widths are $3, 2, 2$, so device 0's shard of $W$ has shape `(d_in, 3)` and devices 1
and 2 have shape `(d_in, 2)`. The sizes here are small — `B`, `d_in` and `d_out` at most 50, entries
within $\pm 100$ — and $n$ never exceeds the length of the axis being split, so no device ends up with
an empty shard.

### Part 1 — Forward and backward by hand

For **column-parallel** sharding, state what device $k$ computes in the forward pass and how the full
$Y$ is assembled. Then, given the upstream gradient $\bar Y = \partial L / \partial Y$ (the full array,
identical on every device), derive $\bar W_k = \partial L / \partial W_k$ and $\bar X = \partial L /
\partial X$ for each device, and say at which step, if any, communication is needed and of which kind.
Do the same for **row-parallel** sharding.

### Part 2 — Implement the sharded layer

Implement `all_gather`, `all_reduce`, and the forward and backward pass of both sharding schemes:

```py
def all_gather(shards: list, axis: int) -> list: ...
def all_reduce(shards: list) -> list: ...

def column_parallel_forward(X, W_shards: list) -> list:
    """X: (B, d_in), a full copy on every device. W_shards[k]: (d_in, d_out_k).
    Returns Y_shards[k]: (B, d_out_k), device k's own shard of Y (not gathered)."""

def column_parallel_backward(X, W_shards: list, dY_shards: list) -> tuple:
    """dY_shards[k]: (B, d_out_k), dL/dY restricted to device k's columns.
    Returns (dW_shards, dX_shards)."""

def row_parallel_forward(X_shards: list, W_shards: list) -> list:
    """X_shards[k]: (B, d_in_k). W_shards[k]: (d_in_k, d_out).
    Returns Y_shards[k]: (B, d_out), the full Y, identical on every device."""

def row_parallel_backward(X_shards: list, W_shards: list, dY) -> tuple:
    """dY: (B, d_out), identical on every device. Returns (dW_shards, dX_shards)."""
```

Shard $W$, and for row-parallel also $X$, with `np.array_split` so that `d_out` or `d_in` need not be
divisible by $n$. Verify both schemes, forward and backward, against an unsharded NumPy reference and
against PyTorch autograd, in `float64`, with `np.allclose`; include at least one case where the split is
uneven.

### Part 3 — Debug a sharded MLP

This part works with a single input vector. A layer computes $y = W v$, with $W$ of shape
`(d_out, d_in)`; sharding $W$ by *output rows* gives device $k$ a block of consecutive rows $W_k$, which is the
column-parallel sharding of Parts 1 and 2 in transposed notation. A two-layer MLP with a *ReLU* (the
elementwise $`\max(z, 0)`$) maps an input $x$ of length `D_IN` to

```math
z_1 = W_1 x, \qquad h = \max(z_1, 0), \qquad y = W_2 h,
```

where $W_1$ has shape `(D_HIDDEN, D_IN)` and $W_2$ has shape `(D_OUT, D_HIDDEN)`. The loss is
$L = \frac{1}{2} \lVert y - t \rVert^2$ for a target $t$. Both weight matrices are sharded by output rows
over $N$ devices, equally (`D_HIDDEN` and `D_OUT` are divisible by $N$), and every device holds $x$ and
$t$. The only communication is the `all_gather` above, a blocking call: it returns once every device
has contributed its piece, and gives every device the concatenation. There is no `all_reduce`, so a sum
over devices has to be built from `all_gather`: gather the partial vectors, then add them up locally.

The forward pass gathers $z_1$ after layer 1 and $y$ after layer 2, so that each next step starts from
the full vector. `backward` takes `dy` $= \partial L / \partial y$ and returns `dW1_shards` and
`dW2_shards` (the gradients of every device's block) and `dx` $= \partial L / \partial x$.
`check_gradients` compares $y$ and these three gradients with an unsharded NumPy reference computed from
the same weights, and returns the maximum absolute error of each.

The file contains 5 bugs, all in `backward`; `forward` and `check_gradients` are correct. The bugs are
independent of one another: fixing one does not require touching the others, and each has its own effect
on `check_gradients`. Find and fix all 5; for each, say where it is and why it produces the effect you
observe. Once all 5 are fixed, `check_gradients()` returns errors below `1e-8` for each of `y`, `dW1`,
`dW2`, `dx`, for any random seed.

```python
import numpy as np

D_IN, D_HIDDEN, D_OUT, N = 5, 6, 4, 2   # D_HIDDEN and D_OUT are divisible by N


def all_gather(shards, axis):
    full = np.concatenate(shards, axis=axis)
    return [full for _ in shards]


def rows(n_rows, k):
    size = n_rows // N
    return slice(k * size, (k + 1) * size)


def forward(x, W1_shards, W2_shards):
    z1 = all_gather([W1_k @ x for W1_k in W1_shards], axis=0)[0]
    h = np.maximum(z1, 0)
    y = all_gather([W2_k @ h for W2_k in W2_shards], axis=0)[0]
    return z1, h, y


def backward(x, W1_shards, W2_shards, z1, h, dy):
    # layer 2
    dy_shards = [dy[rows(D_HIDDEN, k)] for k in range(N)]
    dW2_shards = [np.outer(dy_k, z1) for dy_k in dy_shards]
    dh_partials = [W2_k.T @ dy_k for W2_k, dy_k in zip(W2_shards, dy_shards)]
    dh = all_gather(dh_partials, axis=0)[0].reshape(N, D_HIDDEN).sum(axis=0)
    # layer 1
    dz1 = dh * np.maximum(z1, 0)
    dz1_shards = [dz1[rows(D_HIDDEN, k)] for k in range(N)]
    dW1_shards = [np.outer(x, dz1_k) for dz1_k in dz1_shards]
    dx_partials = [W1_k.T @ dz1_k for W1_k, dz1_k in zip(W1_shards, dz1_shards)]
    dx = all_gather(dx_partials, axis=0)[0].reshape(D_IN, N).sum(axis=1)
    return dW1_shards, dW2_shards, dx


def check_gradients(seed=0):
    rng = np.random.default_rng(seed)
    x = rng.standard_normal(D_IN)
    W1 = rng.standard_normal((D_HIDDEN, D_IN))
    W2 = rng.standard_normal((D_OUT, D_HIDDEN))
    target = rng.standard_normal(D_OUT)
    W1_shards = [W1[rows(D_HIDDEN, k)] for k in range(N)]
    W2_shards = [W2[rows(D_OUT, k)] for k in range(N)]

    z1, h, y = forward(x, W1_shards, W2_shards)
    dW1_shards, dW2_shards, dx = backward(x, W1_shards, W2_shards, z1, h, y - target)

    z1_ref = W1 @ x
    h_ref = np.maximum(z1_ref, 0)
    y_ref = W2 @ h_ref
    dy_ref = y_ref - target
    dW2_ref = np.outer(dy_ref, h_ref)
    dh_ref = W2.T @ dy_ref
    dz1_ref = dh_ref * (z1_ref > 0)
    dW1_ref = np.outer(dz1_ref, x)
    dx_ref = W1.T @ dz1_ref

    return {
        "y": np.abs(y - y_ref).max(),
        "dW1": np.abs(np.concatenate(dW1_shards, axis=0) - dW1_ref).max(),
        "dW2": np.abs(np.concatenate(dW2_shards, axis=0) - dW2_ref).max(),
        "dx": np.abs(dx - dx_ref).max(),
    }


if __name__ == "__main__":
    print(check_gradients())
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming with the interviewer: which axis of $W$ is split first, whether $X$ starts out
replicated or already sharded (the two schemes mirror each other: column-parallel needs the full $X$ on every
device and an all-reduce in the backward pass, row-parallel a sharded $X$ and an all-reduce in the forward pass)
and, for Part 3, which collective operations exist (only `all_gather` here, so a sum over devices has to be built
from it). Writing `all_gather` and `all_reduce` as separate functions, so that every exchange of data goes through
one of them and nowhere else, keeps the traffic visible when tracing shapes in Part 3.

### Part 1

Write $\bar A = \partial L / \partial A$ for any array $A$.

**The rule for one product.** All the gradients below come from one rule. For $Y = AB$, the entry
$Y_{ab} = \sum_c A_{ac} B_{cb}$ changes by $B_{cb}$ per unit change of $A_{ac}$, for every $b$, so the chain rule
gives $\bar A_{ac} = \sum_b \bar Y_{ab} B_{cb}$, and in the same way $\bar B_{cb} = \sum_a A_{ac} \bar Y_{ab}$:

$$\bar A = \bar Y B^\top, \qquad \bar B = A^\top \bar Y .$$

When an array feeds several products, the chain rule adds the gradients that come back from each of them.

**Column-parallel.** Device $k$ holds $W_k$, the $k$-th block of columns of $W$, shape `(d_in, d_out_k)`, and a
full copy of $X$. Column $j$ of $XW$ is $X$ times column $j$ of $W$, so a block of columns of $W$ gives the same
block of columns of $Y$:

$$Y_k = X W_k \quad (B \times d\_{out,k}), \qquad Y = \mathrm{all\\\_gather}\_{\mathrm{axis}=1}(Y_0, \dots, Y\_{n-1}).$$

No communication is needed to produce $Y_k$ itself; the gather is only needed where the full $Y$ must
live on every device.

**Column-parallel backward.** $Y_k$ is a block of columns of $Y$, so its gradient $\bar Y_k$ is the same block of
columns of the given $\bar Y$, sliced locally. The rule with $A = X$ and $B = W_k$ gives

$$\bar W_k = X^\top \bar Y_k \quad \text{(local)}, \qquad \bar X = \sum_k \bar Y_k W_k^\top = \mathrm{all\\\_reduce}\bigl(\bar Y_k W_k^\top\bigr).$$

$W_k$ feeds only device $k$'s product, so $\bar W_k$ needs nothing from the other devices. $X$ feeds every device's
product, so its gradient is the sum of the $n$ terms $\bar Y_k W_k^\top$, one per device, each of the full shape
`(B, d_in)`: an all-reduce. The sum is the unsharded $\bar X = \bar Y W^\top$, split over the blocks of columns of
$\bar Y$.

**Row-parallel.** Device $k$ holds $W_k$, the $k$-th block of rows of $W$, shape `(d_in_k, d_out)`, and $X_k$, the
matching block of columns of $X$, shape `(B, d_in_k)`. The sum in $Y_{ab} = \sum_c X_{ac} W_{cb}$ runs over the
input axis $c$, which is the axis being split, so cutting the sum into the $n$ blocks splits $Y$ into $n$ terms:

$$Y_k = X_k W_k \quad \text{(a partial sum, shape } B \times d\_{out}\text{)}, \qquad Y = \sum_k Y_k = \mathrm{all\\\_reduce}(Y_0, \dots, Y\_{n-1}).$$

Here $Y_k$ already has the right shape but is only part of the answer, so the forward pass itself needs
an all-reduce.

**Row-parallel backward.** $Y$ is the plain sum of the $Y_k$, so a change in $Y_k$ changes $Y$ by the same amount,
and every term receives the whole upstream gradient, $\bar Y_k = \bar Y$, identical on every device once the
forward reduction has run. The rule with $A = X_k$ and $B = W_k$ gives

$$\bar W_k = X_k^\top \bar Y \quad \text{(local)}, \qquad \bar X_k = \bar Y W_k^\top \quad \text{(local; device } k\text{'s own shard of } \bar X\text{)}.$$

Both gradients are local: $X_k$ and $W_k$ are each used by exactly one device, so nothing needs
combining.

### Part 2

```python
import numpy as np


def all_gather(shards: list, axis: int) -> list:
    """shards[k]: device k's piece of the full array along `axis`. Returns, for every device, the
    same fully assembled array."""
    full = np.concatenate(shards, axis=axis)  # n x (..., d_k, ...) => (..., sum(d_k), ...)
    # returning shared references matches the spec; use [full.copy() for _ in shards] if any caller mutates in place
    return [full for _ in shards]


def all_reduce(shards: list) -> list:
    """shards[k]: device k's partial sum, all the same shape. Returns, for every device, the same
    elementwise sum across all the shards."""
    total = np.sum(shards, axis=0)  # n x (...) => (...), given only a gather, this is a gather on a fresh axis plus a local sum
    # returning shared references matches the spec; use [total.copy() for _ in shards] if any caller mutates in place
    return [total for _ in shards]


def column_parallel_forward(X, W_shards: list) -> list:
    """X: (B, d_in), a full copy on every device. W_shards[k]: (d_in, d_out_k).
    Returns Y_shards[k]: (B, d_out_k), device k's own shard of Y (not gathered)."""
    # W = [W_0 | ... | W_{n-1}] in blocks of columns, so Y = X @ W = [X @ W_0 | ... | X @ W_{n-1}]
    # we compute Y_k = X @ W_k on device k, its own block of columns of Y; all_gather(axis=1) joins the Y_k
    # warning: X is replicated, so there is no communication here
    return [X @ W_k for W_k in W_shards]  # (B, d_in) @ (d_in, d_out_k) => (B, d_out_k)


def column_parallel_backward(X, W_shards: list, dY_shards: list) -> tuple:
    """dY_shards[k]: (B, d_out_k), dL/dY restricted to device k's columns.
    Returns (dW_shards, dX_shards)."""
    # for one product Y = A @ B, dA = dY @ B^T and dB = A^T @ dY; each device has Y_k = X @ W_k
    # W_k feeds only Y_k, so dW_k = X^T @ dY_k (local)
    # X feeds every device's product, so its gradient is a sum over devices, an all_reduce:
    #   dX = sum_k dY_k @ W_k^T                     (= dY @ W^T, split over the blocks of columns)
    dW_shards = [X.T @ dY_k for dY_k in dY_shards]  # (d_in, B) @ (B, d_out_k) => (d_in, d_out_k)
    dX_partial = [dY_k @ W_k.T for dY_k, W_k in zip(dY_shards, W_shards)]  # (B, d_out_k) @ (d_out_k, d_in) => (B, d_in)
    return dW_shards, all_reduce(dX_partial)  # warning: sum over devices


def row_parallel_forward(X_shards: list, W_shards: list) -> list:
    """X_shards[k]: (B, d_in_k). W_shards[k]: (d_in_k, d_out).
    Returns Y_shards[k]: (B, d_out), the full Y, identical on every device."""
    # W is split by rows into W_0, ..., W_{n-1}, and X_k holds the matching block of columns of X
    # Y_ab = sum_c X_ac * W_cb, and we split the sum over c into the n blocks:
    # Y = X @ W = sum_k X_k @ W_k, each device holds one term of the sum (full shape, but only partial)
    Y_partial = [X_k @ W_k for X_k, W_k in zip(X_shards, W_shards)]  # (B, d_in_k) @ (d_in_k, d_out) => (B, d_out)
    return all_reduce(Y_partial)  # warning: the forward pass itself needs a reduction


def row_parallel_backward(X_shards: list, W_shards: list, dY) -> tuple:
    """dY: (B, d_out), identical on every device. Returns (dW_shards, dX_shards)."""
    # Y = sum_k Y_k with Y_k = X_k @ W_k, so each term gets the whole upstream gradient: dL/dY_k = dY
    # (dY is identical on every device once the forward all_reduce has run); by the rule for one product:
    #   dW_k = X_k^T @ dY
    #   dX_k = dY @ W_k^T, device k's own block of columns of dX = dY @ W^T
    # X_k and W_k are used by device k only, so both gradients are local
    dW_shards = [X_k.T @ dY for X_k in X_shards]  # (d_in_k, B) @ (B, d_out) => (d_in_k, d_out)
    dX_shards = [dY @ W_k.T for W_k in W_shards]  # (B, d_out) @ (d_out, d_in_k) => (B, d_in_k)
    return dW_shards, dX_shards
```

**Sharding.** Sharding uses `np.array_split(A, n, axis=...)`, which spreads a non-divisible size as evenly as
possible (widths $3, 2, 2$ for `d_out = 7`, $n = 3$). The widths depend only on the length of the axis and on $n$,
so for row-parallel, calling it with the same $n$ on $X$'s feature axis and on $W$'s input axis, both of length
`d_in`, guarantees that $X_k$ and $W_k$ agree on `d_in_k`. The checks at the end confirm both schemes against an
unsharded reference and against `torch.autograd`, in `float64`, for even and uneven splits alike.

**Shapes in an uneven case.** Each function is the formula of Part 1 for its scheme, one list entry per device,
and the only steps that combine devices are the calls to `all_gather` and `all_reduce`. With `B = 5`,
`d_in = 4`, `d_out = 7` and $n = 3$, one of the uneven cases of the checks:

```text
column-parallel   W_shards    (4, 3)  (4, 2)  (4, 2)
                  Y_shards    (5, 3)  (5, 2)  (5, 2)   all_gather(axis=1) -> Y (5, 7)
                  dY_shards   (5, 3)  (5, 2)  (5, 2)   the columns of dY (5, 7)
                  dW_shards   (4, 3)  (4, 2)  (4, 2)   local
                  dX_partial  (5, 4)  (5, 4)  (5, 4)   all_reduce -> dX (5, 4)
row-parallel      X_shards    (5, 2)  (5, 1)  (5, 1)
                  W_shards    (2, 7)  (1, 7)  (1, 7)
                  Y_partial   (5, 7)  (5, 7)  (5, 7)   all_reduce -> Y (5, 7)
                  dW_shards   (2, 7)  (1, 7)  (1, 7)   local
                  dX_shards   (5, 2)  (5, 1)  (5, 1)   local
```

What gets summed, `dX_partial` and `Y_partial`, has the full shape on every device; what stays local has the
width of its shard.

### Part 3

**The scheme.** This is Part 1's column-parallel sharding for a vector input: device $k$ computes $y_k = W_k v$,
and `all_gather` assembles $y$. The forward pass needs one gather per layer, because the next step needs the full
vector: every device's block of layer 2 multiplies all of $h = \max(z_1, 0)$, and the loss compares all of $y$
with $t$.

**The gradients.** Since $y_a = \sum_b W_{ab} v_b$, the chain rule gives $\bar W_{ab} = \bar y_a v_b$, so
$\bar W_k = \bar y_k v^\top$: an outer product with the shape of $W_k$, computed from local data. $v$ feeds every
$y_k$, so $\bar v = \sum_k W_k^\top \bar y_k$ is a sum over devices, which Part 1 did with an `all_reduce`. Layer 2
needs this sum for $\bar h$, layer 1 for $\bar x$.

**A sum from `all_gather`.** The partial vectors $W_k^\top \bar y_k$, each of length $d$, are gathered device
after device into one vector of length $n d$. `.reshape(n, d)` fills its rows in order, so row $k$ is the partial
vector of device $k$, and `.sum(axis=0)` adds them.

The rows follow the order in which the bugs surface: each output is what `check_gradients()` prints once
the bugs of the rows above it are fixed.

| Already fixed | Output of `check_gradients()` | Points to |
| --- | --- | --- |
| nothing | `ValueError: matmul: ... (size 3 is different from 2)`, raised in `backward` at `dh_partials` | `dy` is cut into blocks of the wrong size |
| bug 1 | `ValueError: operands could not be broadcast together with shapes (10,3) (6,5)`, raised where `dW1` is compared | the outer product behind `dW1` has its operands swapped |
| bugs 1–2 | `y` exact; `dW1` 0.50, `dW2` 3.52, `dx` 21.6 | `dW2` is wrong although `dy` is right: its own line |
| bugs 1–3 | `y` and `dW2` exact; `dW1` 0.50, `dx` 21.6 | what feeds both `dW1` and `dx`: the ReLU derivative |
| bugs 1–4 | `y`, `dW1`, `dW2` exact; `dx` 20.6 | only `dx` is wrong: the final sum |
| all five | all four errors below `1e-12` | — |

**The blocks of `dy` have the wrong size.** `rows(n_rows, k)` is device $k$'s block of `n_rows` rows.
Layer 2 has `D_OUT` rows to split, but the slice copies layer 1's `D_HIDDEN`: with $N = 2$, device 0
gets the three entries `dy[0:3]` for a `W2_0` of two rows, and `W2_k.T @ dy_k` fails on the mismatch.

**The outer product is transposed.** For $y = W v$, $\bar W = \bar y v^\top$, and a gradient has the shape
of its parameter: `np.outer(dz1_k, x)` is `(D_HIDDEN // N, D_IN)`, the shape of `W1_k`. The buggy
`np.outer(x, dz1_k)` is its transpose, `(D_IN, D_HIDDEN // N)`; two of those concatenated along axis 0
have shape `(10, 3)` against the reference's `(6, 5)`, so the error appears only where `check_gradients`
subtracts them.

**`dW2` uses the pre-activation.** $W_2$ multiplies $h = \max(z_1, 0)$, so $\bar W_{2,k} = \bar y_k h^\top$.
`z1` is in scope, because the forward pass gathered it, and `np.outer(dy_k, z1)` has the right shape: it
is wrong exactly in the columns where $z_1 < 0$ and $h = 0$. Nothing else reads `dW2_shards`, so
`y`, `dW1` and `dx` stay exact.

**The ReLU derivative is replaced by the ReLU.** $\bar z_1 = \bar h \odot \mathrm{ReLU}'(z_1)$ with
$\mathrm{ReLU}'(z) = 1$ for $z > 0$ and $0$ otherwise. `np.maximum(z1, 0)` is zero where the derivative is
zero, but equals $z_1$ where the derivative is one, so it scales the gradient instead of passing it. Both
`dW1` and `dx` are computed from `dz1`, so both are wrong, while `y` and `dW2` do not depend on it.

**The device axis is not first.** The gathered partials lie device after device, `[partial_0, partial_1]`,
so the right view is `(N, D_IN)` and the sum runs over axis 0. `reshape(D_IN, N)` has the same number of
elements, so nothing raises, but it pairs neighbouring entries of the flat vector, and summing axis 1 adds
those. With the partials `[1, 2, 3, 4, 5]` and `[10, 20, 30, 40, 50]`:

```text
gathered                       [1, 2, 3, 4, 5, 10, 20, 30, 40, 50]
reshape(N, D_IN).sum(axis=0)   [11, 22, 33, 44, 55]   rows [1, 2, 3, 4, 5] and [10, 20, 30, 40, 50]
reshape(D_IN, N).sum(axis=1)   [3, 7, 15, 50, 90]     pairs (1, 2), (3, 4), (5, 10), (20, 30), (40, 50)
```

Layer 2 uses the correct view, which is what makes the copy in layer 1 easy to miss. Nothing
reads `dx`, so it is the only wrong output.

```python
def backward(x, W1_shards, W2_shards, z1, h, dy):
    """Backpropagates dy through the output-row-sharded 2-layer ReLU MLP using all_gather for
    cross-device gradient sums; returns (dW1_shards, dW2_shards, dx)."""
    # each layer is y = W @ v with W sharded by output rows: device k holds the block of rows W_k and
    # computes y_k = W_k @ v; since y_a = sum_b W_ab * v_b, the chain rule gives
    #   dW_k = outer(dy_k, v)                       (dL/dW_ab = dy_a * v_b)
    #   dv = W^T @ dy = sum_k W_k^T @ dy_k          (v feeds every y_k)
    # so dW_k is local, with the shape of W_k, and dv is a sum over devices; with no all_reduce, we gather
    # the N partials W_k^T @ dy_k, each of length d = len(v), device after device into one vector of
    # length N * d, view it as (N, d) with the device axis first, and sum over axis 0
    # layer 2: y_k = W2_k @ h, so dW2_k = outer(dy_k, h) is local and dh = sum_k W2_k^T @ dy_k
    dy_shards = [dy[rows(D_OUT, k)] for k in range(N)]  # bug 1 fix: layer 2 splits D_OUT rows
    dW2_shards = [np.outer(dy_k, h) for dy_k in dy_shards]  # bug 3 fix: h, not z1; (D_OUT // N, D_HIDDEN)
    dh_partials = [W2_k.T @ dy_k for W2_k, dy_k in zip(W2_shards, dy_shards)]  # N x (D_HIDDEN,)
    dh = all_gather(dh_partials, axis=0)[0].reshape(N, D_HIDDEN).sum(axis=0)  # (N * D_HIDDEN,) => (N, D_HIDDEN) => (D_HIDDEN,)
    # layer 1: the same through the ReLU, z1 = W1 @ x
    # h = max(z1, 0) elementwise, so dz1 = dh * ReLU'(z1)
    # then, with y = z1 and v = x: dW1_k = outer(dz1_k, x) is local and dx = sum_k W1_k^T @ dz1_k
    dz1 = dh * (z1 > 0)  # bug 4 fix: ReLU'(z) is 1 for z > 0 and 0 otherwise, not ReLU(z)
    dz1_shards = [dz1[rows(D_HIDDEN, k)] for k in range(N)]  # N x (D_HIDDEN // N,)
    dW1_shards = [np.outer(dz1_k, x) for dz1_k in dz1_shards]  # bug 2 fix: (D_HIDDEN // N, D_IN) like W1_k
    dx_partials = [W1_k.T @ dz1_k for W1_k, dz1_k in zip(W1_shards, dz1_shards)]  # N x (D_IN,)
    dx = all_gather(dx_partials, axis=0)[0].reshape(N, D_IN).sum(axis=0)  # bug 5 fix: device axis first; (N * D_IN,) => (N, D_IN) => (D_IN,)
    return dW1_shards, dW2_shards, dx
```

### Follow-ups

- With layer 1 sharded by output rows and layer 2 by input columns, the pair of Part 1, layer 1's output
  is already cut the way layer 2 needs it: no gather between the layers, one reduction in the forward
  pass instead of two gathers.
- Summing through `all_gather` makes every device receive $(n-1)d$ numbers, where a ring `all_reduce`
  moves about $2(n-1)d/n$, so about $n/2$ times the traffic.
- A bias $b$ is sharded by output rows like $W$, and its gradient $\bar b_k = \bar y_k$ is local.
- This file gathers $z_1$ and applies the ReLU on every device, which works unchanged for a
  non-elementwise activation such as softmax over `D_HIDDEN`; gathering $h$ after a local ReLU would not.

<details>
<summary>Checks (runnable)</summary>

```python
def check(B, d_in, d_out, n, seed):
    rng = np.random.default_rng(seed)
    X = rng.standard_normal((B, d_in))
    W = rng.standard_normal((d_in, d_out))
    G = rng.standard_normal((B, d_out))                          # upstream gradient dL/dY

    Y_ref = X @ W
    dW_ref = X.T @ G
    dX_ref = G @ W.T

    W_shards = np.array_split(W, n, axis=1)
    Y_full = all_gather(column_parallel_forward(X, W_shards), axis=1)[0]
    dW_shards, dX_shards = column_parallel_backward(X, W_shards, np.array_split(G, n, axis=1))
    assert np.allclose(Y_full, Y_ref)
    assert np.allclose(np.concatenate(dW_shards, axis=1), dW_ref)
    assert np.allclose(dX_shards[0], dX_ref)

    X_shards, W_shards = np.array_split(X, n, axis=1), np.array_split(W, n, axis=0)
    Y_full = row_parallel_forward(X_shards, W_shards)[0]
    dW_shards, dX_shards = row_parallel_backward(X_shards, W_shards, G)
    assert np.allclose(Y_full, Y_ref)
    assert np.allclose(np.concatenate(dW_shards, axis=0), dW_ref)
    for dXk, dXk_ref in zip(dX_shards, np.array_split(dX_ref, n, axis=1)):
        assert np.allclose(dXk, dXk_ref)

    import torch
    Xt, Wt = torch.tensor(X, requires_grad=True), torch.tensor(W, requires_grad=True)
    (Xt @ Wt).backward(torch.tensor(G))
    assert np.allclose(Wt.grad.numpy(), dW_ref) and np.allclose(Xt.grad.numpy(), dX_ref)


for (B, d_in, d_out, n) in [(5, 4, 6, 3), (5, 4, 7, 3), (8, 9, 5, 4)]:   # last two are not divisible by n
    check(B, d_in, d_out, n, seed=0)
print("Part 2: column- and row-parallel forward/backward match the reference and torch autograd")
```

```python
def buggy_backward(x, W1_shards, W2_shards, z1, h, dy, bugs):
    """The backward of the Problem's file, with each of the five bugs switched on by its number."""
    dy_shards = [dy[rows(D_HIDDEN if 1 in bugs else D_OUT, k)] for k in range(N)]
    dW2_shards = [np.outer(dy_k, z1 if 3 in bugs else h) for dy_k in dy_shards]
    dh_partials = [W2_k.T @ dy_k for W2_k, dy_k in zip(W2_shards, dy_shards)]
    dh = all_gather(dh_partials, axis=0)[0].reshape(N, D_HIDDEN).sum(axis=0)
    dz1 = dh * (np.maximum(z1, 0) if 4 in bugs else z1 > 0)
    dz1_shards = [dz1[rows(D_HIDDEN, k)] for k in range(N)]
    dW1_shards = [np.outer(x, dz1_k) if 2 in bugs else np.outer(dz1_k, x) for dz1_k in dz1_shards]
    dx_partials = [W1_k.T @ dz1_k for W1_k, dz1_k in zip(W1_shards, dz1_shards)]
    gathered = all_gather(dx_partials, axis=0)[0]
    dx = gathered.reshape(D_IN, N).sum(axis=1) if 5 in bugs else gathered.reshape(N, D_IN).sum(axis=0)
    return dW1_shards, dW2_shards, dx


fixed_backward = backward


def report(bugs, seed=0):
    """What check_gradients() reports when exactly these bugs are present."""
    global backward
    backward = lambda *args: buggy_backward(*args, bugs)
    try:
        return {name: float(err) for name, err in check_gradients(seed).items()}
    except ValueError as err:
        return str(err)
    finally:
        backward = fixed_backward


def exact(errors, *names):
    return all(errors[name] < 1e-12 for name in names)


def wrong(errors, *names):
    return all(errors[name] > 0.1 for name in names)


# the fixed file is clean for every seed
for seed in range(50):
    assert max(check_gradients(seed).values()) < 1e-8, seed
assert max(report(set()).values()) < 1e-12

# the table, row by row
assert "size 3 is different from 2" in report({1, 2, 3, 4, 5})
assert "(10,3) (6,5)" in report({2, 3, 4, 5})
e = report({3, 4, 5})
assert exact(e, "y") and wrong(e, "dW1", "dW2", "dx"), e
e = report({4, 5})
assert exact(e, "y", "dW2") and wrong(e, "dW1", "dx"), e
e = report({5})
assert exact(e, "y", "dW1", "dW2") and wrong(e, "dx"), e
print("table rows:", {"bugs 1-2": report({3, 4, 5}), "bugs 1-3": report({4, 5}), "bugs 1-4": report({5})})

# each bug on its own has its own effect
assert "size 3 is different from 2" in report({1})
assert "(10,3) (6,5)" in report({2})
e = report({3})
assert exact(e, "y", "dW1", "dx") and wrong(e, "dW2"), e                # warning: shapes match, nothing raises
e = report({4})
assert exact(e, "y", "dW2") and wrong(e, "dW1", "dx"), e
e = report({5})
assert exact(e, "y", "dW1", "dW2") and wrong(e, "dx"), e

# the sharded gradients against PyTorch autograd, with the draws of check_gradients(seed=0)
import torch

rng = np.random.default_rng(0)
x = rng.standard_normal(D_IN)
W1 = rng.standard_normal((D_HIDDEN, D_IN))
W2 = rng.standard_normal((D_OUT, D_HIDDEN))
target = rng.standard_normal(D_OUT)
x_t, W1_t, W2_t = (torch.tensor(a, requires_grad=True) for a in (x, W1, W2))
loss = 0.5 * ((W2_t @ torch.relu(W1_t @ x_t) - torch.tensor(target)) ** 2).sum()
loss.backward()

W1_shards = [W1[rows(D_HIDDEN, k)] for k in range(N)]
W2_shards = [W2[rows(D_OUT, k)] for k in range(N)]
z1, h, y = forward(x, W1_shards, W2_shards)
dW1_shards, dW2_shards, dx = backward(x, W1_shards, W2_shards, z1, h, y - target)
assert np.allclose(np.concatenate(dW1_shards, axis=0), W1_t.grad.numpy())
assert np.allclose(np.concatenate(dW2_shards, axis=0), W2_t.grad.numpy())
assert np.allclose(dx, x_t.grad.numpy())
print("Part 3: the fixed sharded backward matches PyTorch autograd, and the table is reproduced")
```

</details>

</details>
