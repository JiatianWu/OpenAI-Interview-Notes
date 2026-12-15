# Prefix Matmul: Autograd, Manual Backward, Hillis–Steele Scan

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding with derivation · PyTorch | ★★★★☆ | Hard | RS · RE · MLE | autograd, linear-algebra, parallel-scan, pytorch | 4 parts / 75 min |
<!-- meta:end -->

## Problem

`W` is a floating-point tensor of shape `(N, D, D)` with $N \ge 1$. It holds $N$ square matrices
$W_0, W_1, \dots, W_{N-1}$ of size $D \times D$, where `W[i]` is $W_i$. The $i$-th *prefix product* is
the product of the first $i + 1$ matrices, taken from left to right:

```math
P_i = W_0 W_1 \cdots W_i, \qquad i = 0, 1, \dots, N-1,
```

so $P_0 = W_0$ and $P_i = P_{i-1} W_i$ for $i \ge 1$. The output is a tensor `P` of shape `(N, D, D)`
with `P[i]` equal to $P_i$. All $N$ prefix products are returned. For example, with $N = 3$ and $D = 2$:

```math
W_0 = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix},\qquad
W_1 = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix},\qquad
W_2 = \begin{pmatrix} 1 & 0 \\ 3 & 1 \end{pmatrix}
```

```math
P_0 = W_0 = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix},\qquad
P_1 = P_0 W_1 = \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix},\qquad
P_2 = P_1 W_2 = \begin{pmatrix} 5 & 1 \\ 3 & 1 \end{pmatrix}
```

Implement the following four parts in PyTorch.

### Part 1 — Forward pass with indexed assignment

**(a)** Implement `prefix_products_inplace(W)`. Allocate the output with `P = torch.empty_like(W)` and
fill it in a `for` loop with `P[i] = P[i - 1] @ W[i]`. Indexed assignment overwrites the memory of the
existing tensor `P`. Operations of this kind are called *in-place* operations.

```py
def prefix_products_inplace(W: torch.Tensor) -> torch.Tensor:
    """W: float tensor of shape (N, D, D). Returns P of shape (N, D, D) with P[i] = W[0] @ ... @ W[i]."""
```

**(b)** PyTorch's automatic differentiation engine, *autograd*, records the operations applied to a
tensor created with `requires_grad=True`. When `loss.backward()` is called on a scalar `loss`, it
applies the chain rule backwards through the recorded operations and stores the gradient of `loss`
with respect to `W` in `W.grad`. Under autograd, the function from (a) fails:

```py
W = torch.randn(4, 3, 3, requires_grad=True)
P = prefix_products_inplace(W)      # the values in P are correct
loss = P.sum()
loss.backward()
# RuntimeError: one of the variables needed for gradient computation has been modified by an inplace operation
```

Explain why PyTorch raises this error.

### Part 2 — Forward pass that autograd can differentiate

Rewrite the function as `prefix_products(W)` without any in-place operation, so that the code of
Part 1(b) runs and `W.grad` holds the correct gradient.

### Part 3 — Backward pass by hand

Let $L$ be a scalar loss that depends on all the $P_i$. The *upstream gradient* $G_i = \partial L / \partial P_i$
is given. It has the same shape as $P_i$, and its entry $(a, b)$ is $`\partial L / \partial (P_i)_{ab}`$.
Without using autograd, derive a formula for $\partial L / \partial W_i$ and implement it:

```py
def prefix_products_backward(W: torch.Tensor, P: torch.Tensor, G: torch.Tensor) -> torch.Tensor:
    """W, P, G: shape (N, D, D). P is the forward output and G[i] = dL/dP[i].
    Returns dW of shape (N, D, D) with dW[i] = dL/dW[i]."""
```

Besides `W`, `P`, `G` and the returned tensor, the function may hold only a constant number of
$D \times D$ matrices at any time: its working memory is $O(D^2)$ for every $N$.

Verify the result against the `W.grad` that autograd computes for the function of Part 2, or against
central finite differences $\bigl(L(W + \varepsilon E) - L(W - \varepsilon E)\bigr) / 2\varepsilon$, where
$E$ is 1 in a single entry and 0 elsewhere.

### Part 4 — Hillis–Steele parallel scan

The loop of Parts 1–3 performs $N - 1$ products one after another, because step $i$ needs the result of
step $i - 1$. Matrix multiplication is associative, so the same prefix products can be computed in
$\lceil \log_2 N \rceil$ rounds with the Hillis–Steele scan. Start from $x_i = W_i$. Round
$k = 0, 1, 2, \dots$ uses the stride $s = 2^k$ and is executed while $s < N$. In one round, simultaneously
for every $i \ge s$,

```math
x_i \leftarrow x_{i-s}\, x_i ,
```

where the right-hand side uses the values from before the round, and the entries with $i < s$ stay
unchanged. After the last round $x_i = P_i$. The products inside one round do not depend on each other
and can run in parallel. For $N = 4$:

| | $x_0$ | $x_1$ | $x_2$ | $x_3$ |
| --- | --- | --- | --- | --- |
| start | $W_0$ | $W_1$ | $W_2$ | $W_3$ |
| after $s = 1$ | $W_0$ | $W_0 W_1$ | $W_1 W_2$ | $W_2 W_3$ |
| after $s = 2$ | $W_0$ | $W_0 W_1$ | $W_0 W_1 W_2$ | $W_0 W_1 W_2 W_3$ |

**(a)** Implement `scan_forward(W)`, which returns the same `P` as Part 2. Each round must be a single
batched matrix multiplication, with no Python loop over $i$.

**(b)** Derive and implement the backward pass of this scan: given `G`, return $\partial L / \partial W$
in $\lceil \log_2 N \rceil$ rounds.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Two things to confirm with the interviewer before coding: whether "in place" means filling an output
tensor (assumed here) or overwriting `W` itself, and whether the products run left to right. The
opposite order moves every transpose below to the other side.

### Part 1

```python
import torch


def prefix_products_inplace(W: torch.Tensor) -> torch.Tensor:
    """W: float tensor of shape (N, D, D). Returns P of shape (N, D, D) with P[i] = W[0] @ ... @ W[i]."""
    P = torch.empty_like(W)  # (N, D, D)
    P[0] = W[0]
    for i in range(1, W.shape[0]):
        # warning: P[i - 1] is a view of P, and this line writes into P
        P[i] = P[i - 1] @ W[i]  # (D, D) @ (D, D) => (D, D)
    return P
```

The backward pass of a product `A @ B` needs the values of `A` and `B`, so autograd keeps references
to them, called *saved tensors*. They are references, not copies. `P[i - 1]` is a *view*: a tensor that
shares its memory with `P`. Every tensor has a *version counter* that is incremented by each in-place
write, and a view shares the counter of the tensor it views. When `backward()` reads a saved tensor, it
compares the current counter with the value at the time of saving. The assignment `P[i] = ...` has
incremented the counter of `P` after `P[i - 1]` was saved, so the comparison fails and autograd raises
the error.

The check works per tensor, not per entry. In this loop the rows that were saved are never overwritten,
so the gradient would in fact have been correct, but autograd cannot know that and refuses rather than
risk returning a wrong gradient silently. If the loop overwrote `W[i]` itself, the old $W_i$ that the
backward pass needs would really be lost.

### Part 2

```python
def prefix_products(W: torch.Tensor) -> torch.Tensor:
    """W: float tensor of shape (N, D, D). Returns P with P[i] = W[0] @ ... @ W[i], without any in-place operation."""
    products = [W[0]]
    for i in range(1, W.shape[0]):
        products.append(products[-1] @ W[i])  # (D, D), every product is a new tensor; nothing is overwritten
    return torch.stack(products)  # N x (D, D) => (N, D, D), stack allocates a new tensor and is differentiable
```

### Part 3

Write $\bar{X} = \partial L / \partial X$ for any matrix $X$. For a single product $Y = AB$ we have
$Y_{ab} = \sum_c A_{ac} B_{cb}$, so the chain rule gives
$`\bar{A}_{ac} = \sum_b \bar{Y}_{ab} B_{cb}`$ and $`\bar{B}_{cb} = \sum_a A_{ac} \bar{Y}_{ab}`$, that is

$$\bar{A} = \bar{Y} B^\top, \qquad \bar{B} = A^\top \bar{Y}.$$

In the forward pass $P_i$ is used twice: by the loss, which contributes $G_i$, and as the left factor of
$P_{i+1} = P_i W_{i+1}$. The total gradient $A_i$ arriving at $P_i$ is the sum of both contributions:

$$A\_{N-1} = G\_{N-1}, \qquad A_i = G_i + A\_{i+1} W\_{i+1}^\top .$$

$W_i$ is used once, as the right factor of $P_i = P_{i-1} W_i$, hence

$$\frac{\partial L}{\partial W_i} = P\_{i-1}^\top A_i \quad (i \ge 1), \qquad \frac{\partial L}{\partial W_0} = A_0 .$$

One loop from $i = N - 1$ down to $1$ (followed by `dW[0] = grad_P`) computes everything in $O(N D^3)$,
the cost of the forward pass. Each $A_i$ is needed only to form $A_{i-1}$ and $\partial L / \partial W_i$,
so a single $D \times D$ matrix `grad_P` (always holding $A_i$) is kept besides the output, which meets
the memory limit.

```python
def prefix_products_backward(W: torch.Tensor, P: torch.Tensor, G: torch.Tensor) -> torch.Tensor:
    """W, P, G: shape (N, D, D). P is the forward output and G[i] = dL/dP[i].
    Returns dW of shape (N, D, D) with dW[i] = dL/dW[i]."""
    # we write dX = dL/dX for any matrix X
    # for one product Y = A @ B we have Y_ab = sum_c A_ac * B_cb, so by the chain rule
    #   dA_ac = sum_b dY_ab * B_cb, that is dA = dY @ B^T
    #   dB_cb = sum_a A_ac * dY_ab, that is dB = A^T @ dY
    # P_i is used twice: by the loss, which contributes G_i, and as the left factor of P_{i+1} = P_i @ W_{i+1},
    # so the total gradient A_i arriving at P_i is the sum of both contributions:
    #   A_{N-1} = G_{N-1}                           (P_{N-1} feeds only the loss)
    #   A_i = G_i + A_{i+1} @ W_{i+1}^T             (dA = dY @ B^T with A = P_i, B = W_{i+1}, dY = A_{i+1})
    # W_i is used once, as the right factor of P_i = P_{i-1} @ W_i, hence
    #   dW_i = P_{i-1}^T @ A_i for i >= 1           (dB = A^T @ dY with A = P_{i-1}, B = W_i, dY = A_i)
    #   dW_0 = A_0                                  (P_0 = W_0)
    # A_i needs A_{i+1}, so we run i downwards; each A_i is used only for dW_i and A_{i-1}, so one (D, D)
    # matrix, grad_P, holds the current A_i, and the working memory is O(D^2)
    N = W.shape[0]
    dW = torch.empty_like(W)  # (N, D, D)
    grad_P = G[-1]  # (D, D), always holds A_i (total gradient arriving at P[i])
    for i in range(N - 1, 0, -1):
        dW[i] = P[i - 1].T @ grad_P  # (D, D)
        grad_P = G[i - 1] + grad_P @ W[i].T  # (D, D), warning: a sum, because P[i-1] feeds the loss AND P[i]
    dW[0] = grad_P  # (D, D), warning: i == 0 has no left factor; also handles N == 1 cleanly
    return dW
```

### Part 4

Forward. By induction, after the round with stride $s$, entry $i$ holds the product of the last
$\min(i + 1, 2s)$ matrices ending at index $i$: $x_{i-s}$ holds the block ending at $i - s$, $x_i$ holds
the adjacent block of $s$ matrices ending at $i$, and their product joins the two. After the last round
$2s \ge N$, so entry $i$ holds $P_i$.

```python
def scan_forward(W: torch.Tensor) -> tuple[torch.Tensor, list]:
    """Returns (P, tape). tape[k] = (stride, input of round k), kept for the backward pass."""
    # after the round with stride s, entry i holds the product of the last min(i + 1, 2s) matrices ending at i
    # by induction: before it, entry i holds the last min(i + 1, s) (at the start s = 1 and x_i = W_i), so
    #   i >= s: x_i holds the s matrices W_{i-s+1} @ ... @ W_i and x_{i-s} the block ending at i - s,
    #           and x_{i-s} @ x_i joins them into the last s + min(i - s + 1, s) = min(i + 1, 2s)
    #   i < s:  x_i already holds all i + 1 = min(i + 1, 2s) matrices, W_0 @ ... @ W_i, and is kept
    # the loop ends at the first stride >= N, where min(i + 1, stride) = i + 1, so entry i holds P_i
    X, tape, stride = W, [], 1  # (N, D, D)
    while stride < W.shape[0]:
        tape.append((stride, X))
        # new x_i = x_{i-s} @ x_i for i >= s; with i = s + k, x_{i-s} = X[:-stride][k] and x_i = X[stride:][k],
        # so entry k of the batched X[:-stride] @ X[stride:] is the new x_{s+k}, after the kept X[:stride]
        # warning: lower indices on the LEFT, matmul does not commute
        # (diagonal test matrices would hide a swapped order)
        X = torch.cat([X[:stride], X[:-stride] @ X[stride:]], dim=0)  # (N, D, D), pure out-of-place
        stride *= 2
    return X, tape
```

The core of each round is the batched product `X[:-stride] @ X[stride:]`, concatenated after the unchanged
prefix `X[:stride]` with `torch.cat` (purely out-of-place, so even autograd could differentiate through
`scan_forward`). It comes from writing the rule of the
round as a loop and compressing the loop into one line. Written entry by entry, one round is the first loop
below; the second loop is what PyTorch computes when `@` gets two stacks of matrices:

```py
# one round of scan_forward, written as a loop over the entries it updates
Y = X.clone()  # (N, D, D), entries i < stride keep their values
for i in range(stride, W.shape[0]):
    Y[i] = X[i - stride] @ X[i]  # (D, D) @ (D, D) => (D, D), warning: read X, the values from before the round

# what @ does for two stacks of matrices A and B, both of shape (n, D, D)
C = torch.empty_like(A)  # (n, D, D)
for k in range(A.shape[0]):
    C[k] = A[k] @ B[k]  # (D, D) @ (D, D) => (D, D), matrix k times matrix k
```

In the first loop $i$ runs from $s$ to $N - 1$ and touches three contiguous runs of indices: it writes `Y[i]`,
which is `Y[s:]`, reads the right factors `X[i]`, which is `X[s:]`, and the left factors `X[i - s]`, which are
$X_0, \dots, X_{N-1-s}$, that is `X[:-s]`, everything but the last $s$. All three have length $N - s$ and line
up position by position: iteration $k$, with $i = s + k$, uses entry $k$ of each. For $N = 6$ and $s = 2$:

```text
iteration k        0     1     2     3
writes Y[s:][k]    Y2    Y3    Y4    Y5
left X[:-s][k]     X0    X1    X2    X3
right X[s:][k]     X2    X3    X4    X5
```

A tensor of shape `(N - s, D, D)` is a stack of $N - s$ matrices of size $D \times D$. For two such stacks, `@`
treats the first axis as a batch and multiplies matrix $k$ by matrix $k$, which is the second loop. With
`A = X[:-s]` and `B = X[s:]` it is the first loop term by term, so the whole loop is one batched matmul. Both
give the same result. The loop runs one product at a time in Python, while the batched call hands the whole
round to the backend, where the products of one round can run in parallel. That is why each round has to be a
single batched matmul.

Backward. Undo the rounds from last to first. One round maps $X$ to $Y$ with $Y_j = X_j$ for $j < s$ and
$Y_j = X_{j-s} X_j$ for $j \ge s$. Given $H = \partial L / \partial Y$, entry $X_j$ receives one term for
each place where it is used, by the rule for a single product:

$$\bar{X}\_j = \underbrace{H_j}\_{j \< s} + \underbrace{X\_{j-s}^\top H_j}\_{j \ge s} + \underbrace{H\_{j+s} X\_{j+s}^\top}\_{j + s \< N} .$$

```python
def scan_backward(tape: list, G: torch.Tensor) -> torch.Tensor:
    """Given the tape of scan_forward and G = dL/dP of shape (N, D, D), returns dL/dW of shape (N, D, D)."""
    # we undo the rounds from last to first; one round is Y_j = X_j for j < s and Y_j = X_{j-s} @ X_j for j >= s
    # given H = dL/dY, X_j gets one term for each place where it is used, by the rule for one product
    # Y = A @ B, dA = dY @ B^T and dB = A^T @ dY:
    #   H_j                  for j < s              (Y_j = X_j)
    #   X_{j-s}^T @ H_j      for j >= s             (X_j is the right factor of Y_j = X_{j-s} @ X_j)
    #   H_{j+s} @ X_{j+s}^T  for j + s < N          (X_j is the left factor of Y_{j+s} = X_j @ X_{j+s})
    # dL/dX_j is the sum of the terms that apply, and it is the H of the round before
    # the input of the first round is W, so the final H is dL/dW (for N = 1 there is no round, and P = W)
    H = G  # (N, D, D)
    for stride, X in reversed(tape):
        # warning: all three lines are +=, most entries are used twice in one round
        dX = torch.zeros_like(H)  # (N, D, D)
        dX[:stride] += H[:stride]  # (s, D, D), copied entries
        dX[stride:] += X[:-stride].transpose(1, 2) @ H[stride:]  # (N - s, D, D), X_j as the right factor of Y_j
        dX[:-stride] += H[stride:] @ X[stride:].transpose(1, 2)  # (N - s, D, D), X_j as the left factor of Y_{j+s}
        H = dX
    return H
```

The scan does $O(N \log N \cdot D^3)$ work instead of $O(N D^3)$, in $\lceil \log_2 N \rceil$ dependent
steps instead of $N$, and its tape stores $\lceil \log_2 N \rceil$ arrays of the size of `W`. It is
faster only when the products of a round really run in parallel.

### Follow-ups

- Package Part 3 as a `torch.autograd.Function`, so that autograd calls your `backward` (code below).
  Inside `forward` nothing is recorded, so indexed assignment is allowed there. If `forward` modifies
  one of its inputs in place, it must declare this with `ctx.mark_dirty`.
- Reduce the memory of the tape: recompute the rounds during the backward pass, or use the
  work-efficient scan of Blelloch, with $O(N)$ work in about $2 \log_2 N$ rounds.
- Where this is used: a linear recurrence $h_t = A_t h_{t-1} + b_t$ is a prefix scan over an associative
  operation on the pairs $(A_t, b_t)$, which is how linear recurrent networks and state-space models
  are trained in parallel along the sequence.
- Backward through a sort and a median. Let $f(x) = \mathrm{sort}(x) / \mathrm{median}(x)$ for $x \in \mathbb{R}^n$ with
  $n$ odd and distinct entries, let $\pi$ be the permutation with $`\mathrm{sort}(x)_k = x_{\pi(k)}`$, and let
  $m = x_{\pi((n-1)/2)}$ be the median. Locally $f$ is a permutation divided by one of the entries, so for an
  upstream gradient $v$ the output $k$ sends $v_k / m$ back to $x_{\pi(k)}$, and the median entry also receives
  $`-\sum_k v_k \, \mathrm{sort}(x)_k / m^2`$. This costs $O(n \log n)$ for the sort; at ties $\pi$ is not unique and
  $f$ is not differentiable there (code in the checks).
- Setting $D = 1$ turns Parts 3–4 into a 1D variant — prefix products of scalars $x_1, \dots, x_n$ with
  $n \le 2 \times 10^5$, and $dx$ from an upstream gradient $g$ — and the same `grad_P` recurrence of Part 3
  already computes it using only multiplication, so no division is needed and $dx$ stays correct even
  where some $x_i = 0$.

<details>
<summary>Checks and the torch.autograd.Function wrapper (runnable)</summary>

```python
class PrefixProducts(torch.autograd.Function):
    @staticmethod
    def forward(ctx, W):
        P = prefix_products_inplace(W)              # fine here: autograd records nothing inside forward()
        ctx.save_for_backward(W, P)
        return P

    @staticmethod
    def backward(ctx, G):
        W, P = ctx.saved_tensors
        return prefix_products_backward(W, P, G)


def numerical_gradient(f, W, eps=1e-6):
    grad = torch.zeros_like(W)
    for idx in torch.cartesian_prod(*[torch.arange(n) for n in W.shape]):
        E = torch.zeros_like(W)
        E[tuple(idx)] = eps
        grad[tuple(idx)] = (f(W + E) - f(W - E)) / (2 * eps)
    return grad


W_example = torch.tensor([[[1., 1.], [0., 1.]], [[2., 0.], [0., 1.]], [[1., 0.], [3., 1.]]])
assert torch.equal(prefix_products(W_example)[2], torch.tensor([[5., 1.], [3., 1.]]))

torch.manual_seed(0)
for N in (1, 2, 5, 8, 11):                                      # includes lengths that are not powers of two
    W = torch.randn(N, 3, 3, dtype=torch.float64, requires_grad=True)   # warning: float64; float32 is too coarse
    G = torch.randn(N, 3, 3, dtype=torch.float64)                       #       for finite differences / gradcheck
    loss = lambda W: (prefix_products(W) * G).sum()             # a loss whose upstream gradient is exactly G

    # Part 1: same values, but backward() raises
    assert torch.allclose(prefix_products_inplace(W), prefix_products(W))
    if N > 1:
        try:
            prefix_products_inplace(W).sum().backward()
            raise AssertionError("expected a RuntimeError")
        except RuntimeError as err:
            assert "modified by an inplace operation" in str(err)

    # Part 3: by hand == autograd == finite differences == custom Function
    (by_autograd,) = torch.autograd.grad(loss(W), W)
    Wd = W.detach()
    P = prefix_products(Wd)
    by_hand = prefix_products_backward(Wd, P, G)
    assert torch.allclose(by_hand, by_autograd)
    assert torch.allclose(by_hand, numerical_gradient(loss, Wd), atol=1e-6)
    (by_function,) = torch.autograd.grad((PrefixProducts.apply(W) * G).sum(), W)
    assert torch.allclose(by_function, by_autograd)

    # Part 4: the scan agrees with the loop, forward and backward
    P_scan, tape = scan_forward(Wd)
    assert torch.allclose(P_scan, P)
    assert torch.allclose(scan_backward(tape, G), by_hand)
    assert len(tape) == (N - 1).bit_length()                    # ceil(log2 N) rounds
assert torch.autograd.gradcheck(PrefixProducts.apply, (W,))

# Follow-up: D = 1 is the 1D vector variant; the same grad_P recurrence needs no division and stays
# correct where x_i = 0.
x_vec = torch.tensor([[[2.]], [[0.]], [[3.]], [[-1.]]], dtype=torch.float64, requires_grad=True)
g_vec = torch.randn(4, 1, 1, dtype=torch.float64)
p_vec = prefix_products(x_vec)
(dx_autograd,) = torch.autograd.grad((p_vec * g_vec).sum(), x_vec)
dx_hand = prefix_products_backward(x_vec.detach(), p_vec.detach(), g_vec)
assert torch.allclose(dx_hand, dx_autograd)


# Follow-up: f(x) = sort(x) / median(x), by hand
def sort_median_backward(x, v):
    """x: (n,) with n odd and distinct entries, v: (n,) upstream gradient. Returns dL/dx, shape (n,)."""
    order = torch.argsort(x)  # (n,), sort(x)[k] = x[order[k]]
    sorted_x = x[order]  # (n,)
    mid = len(x) // 2
    dx = torch.zeros_like(x)  # (n,)
    dx[order] = v / sorted_x[mid]  # (n,), the permutation sends v_k / m back to the entry that produced output k
    dx[order[mid]] -= (v * sorted_x).sum() / sorted_x[mid] ** 2  # warning: only the middle entry gets the term of m
    return dx


x_med = torch.tensor([3., -1., 2., 5., 4.], dtype=torch.float64, requires_grad=True)  # median 3
v_med = torch.randn(5, dtype=torch.float64)
(dx_autograd,) = torch.autograd.grad(x_med.sort().values / x_med.median(), x_med, v_med)
assert torch.allclose(sort_median_backward(x_med.detach(), v_med), dx_autograd)
```

</details>

</details>
