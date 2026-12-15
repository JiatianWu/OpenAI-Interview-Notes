# 前缀矩阵连乘：Autograd、手写反向、Hillis–Steele 扫描

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程（含数学推导）· PyTorch | ★★★★☆ | 困难 | RS · RE · MLE | autograd, linear-algebra, parallel-scan, pytorch | 4 个部分 / 75 分钟 |
<!-- meta:end -->

## 题目

`W` 是形状为 `(N, D, D)` 的浮点张量，$`N \ge 1`$。它存放 $N$ 个 $D \times D$ 的方阵 $W_0, W_1, \dots, W_{N-1}$，`W[i]` 就是 $W_i$。第 $i$ 个*前缀积*（prefix product）是前 $i + 1$ 个矩阵从左到右依次相乘的结果：

```math
P_i = W_0 W_1 \cdots W_i, \qquad i = 0, 1, \dots, N-1,
```

因此 $P_0 = W_0$，并且 $i \ge 1$ 时 $P_i = P_{i-1} W_i$。输出是形状为 `(N, D, D)` 的张量 `P`，`P[i]` 等于 $P_i$。全部 $N$ 个前缀积都要返回。例如取 $N = 3$、$`D = 2`$：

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

用 PyTorch 完成下面四个部分。

<details>
<summary>English Original</summary>

`W` is a floating-point tensor of shape `(N, D, D)` with $N \ge 1$. It holds $N$ square matrices
$W_0, W_1, \dots, W_{N-1}$ of size $D \times D$, where `W[i]` is $W_i$. The $i$-th *prefix product* is
the product of the first $i + 1$ matrices, taken from left to right:

$$P_i = W_0 W_1 \cdots W_i, \qquad i = 0, 1, \dots, N-1,$$

so $P_0 = W_0$ and $P_i = P_{i-1} W_i$ for $i \ge 1$. The output is a tensor `P` of shape `(N, D, D)`
with `P[i]` equal to $P_i$. All $N$ prefix products are returned. For example, with $N = 3$ and $D = 2$:

$`\displaystyle W_0 = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix},\qquad W_1 = \begin{pmatrix} 2 & 0 \\ 0 & 1 \end{pmatrix},\qquad W_2 = \begin{pmatrix} 1 & 0 \\ 3 & 1 \end{pmatrix}`$

$`\displaystyle P_0 = W_0 = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix},\qquad P_1 = P_0 W_1 = \begin{pmatrix} 2 & 1 \\ 0 & 1 \end{pmatrix},\qquad P_2 = P_1 W_2 = \begin{pmatrix} 5 & 1 \\ 3 & 1 \end{pmatrix}`$

Implement the following four parts in PyTorch.

</details>

### Part 1 —— 用下标赋值实现前向传播

**(a)** 实现 `prefix_products_inplace(W)`，返回上面定义的 `P`。用 `P = torch.empty_like(W)` 分配输出，再在 `for` 循环里用 `P[i] = P[i - 1] @ W[i]` 填充它。下标赋值会直接改写已有张量 `P` 的内存。这类操作称为*原地*（in-place）操作。

```py
def prefix_products_inplace(W: torch.Tensor) -> torch.Tensor:
    """W: float tensor of shape (N, D, D). Returns P of shape (N, D, D) with P[i] = W[0] @ ... @ W[i]."""
```

**(b)** 对于通过 `requires_grad=True` 创建的张量，PyTorch 的自动微分引擎 *autograd* 会记录作用在它上面的运算。对标量 `loss` 调用 `loss.backward()` 时，autograd 沿着记录下来的运算反向应用链式法则，并把 `loss` 对 `W` 的梯度存进 `W.grad`。在 autograd 下，(a) 中的函数会失败：

```py
W = torch.randn(4, 3, 3, requires_grad=True)
P = prefix_products_inplace(W)      # the values in P are correct
loss = P.sum()
loss.backward()
# RuntimeError: one of the variables needed for gradient computation has been modified by an inplace operation
```

解释 PyTorch 为什么报这个错。

<details>
<summary>English Original</summary>

**(a)** Implement `prefix_products_inplace(W)`. Allocate the output with `P = torch.empty_like(W)` and
fill it in a `for` loop with `P[i] = P[i - 1] @ W[i]`. Indexed assignment overwrites the memory of the
existing tensor `P`. Operations of this kind are called *in-place* operations.

**(b)** PyTorch's automatic differentiation engine, *autograd*, records the operations applied to a
tensor created with `requires_grad=True`. When `loss.backward()` is called on a scalar `loss`, it
applies the chain rule backwards through the recorded operations and stores the gradient of `loss`
with respect to `W` in `W.grad`. Under autograd, the function from (a) fails.

Explain why PyTorch raises this error.

</details>

### Part 2 —— autograd 能够求导的前向传播

把函数改写成不含任何原地操作的 `prefix_products(W)`，让 Part 1(b) 的代码能正常运行，并且 `W.grad` 里得到正确的梯度。

<details>
<summary>English Original</summary>

Rewrite the function as `prefix_products(W)` without any in-place operation, so that the code of
Part 1(b) runs and `W.grad` holds the correct gradient.

</details>

### Part 3 —— 手写反向传播

设 $L$ 是依赖于所有 $P_i$ 的标量损失，*上游梯度*（upstream gradient） $G_i = \partial L / \partial P_i$ 已知。它和 $P_i$ 形状相同，位置 $(a, b)$ 上的元素是 $`\partial L / \partial (P_i)_{ab}`$。不使用 autograd，推导 $\partial L / \partial W_i$ 的公式并实现它。

`prefix_products_backward(W, P, G)` 的三个参数形状都是 `(N, D, D)`：`P` 是前向传播的输出，`G[i]` 是上游梯度 $G_i$。它返回形状为 `(N, D, D)` 的 `dW`，`dW[i]` 是 $\partial L / \partial W_i$。除了 `W`、`P`、`G` 和返回的张量，函数在任何时刻只能存放常数个 $D \times D$ 矩阵：无论 $N$ 多大，工作内存都是 $O(D^2)$。

```py
def prefix_products_backward(W: torch.Tensor, P: torch.Tensor, G: torch.Tensor) -> torch.Tensor:
    """W, P, G: shape (N, D, D). P is the forward output and G[i] = dL/dP[i].
    Returns dW of shape (N, D, D) with dW[i] = dL/dW[i]."""
```

验证结果可以用两种方法：一是和 autograd 对 Part 2 的函数算出的 `W.grad` 比较；二是和中心有限差分 $\bigl(L(W + \varepsilon E) - L(W - \varepsilon E)\bigr) / 2\varepsilon$ 比较，其中 $E$ 只在一个位置上为 1，其余位置为 0。

<details>
<summary>English Original</summary>

Let $L$ be a scalar loss that depends on all the $P_i$. The *upstream gradient* $G_i = \partial L / \partial P_i$
is given. It has the same shape as $P_i$, and its entry $(a, b)$ is $`\partial L / \partial (P_i)_{ab}`$.
Without using autograd, derive a formula for $\partial L / \partial W_i$ and implement it.

Besides `W`, `P`, `G` and the returned tensor, the function may hold only a constant number of
$D \times D$ matrices at any time: its working memory is $O(D^2)$ for every $N$.

Verify the result against the `W.grad` that autograd computes for the function of Part 2, or against
central finite differences $\bigl(L(W + \varepsilon E) - L(W - \varepsilon E)\bigr) / 2\varepsilon$, where
$E$ is 1 in a single entry and 0 elsewhere.

</details>

### Part 4 —— Hillis–Steele 并行扫描

Part 1–3 的循环要依次做 $N - 1$ 次乘法，因为第 $i$ 步需要第 $i - 1$ 步的结果。矩阵乘法满足结合律，所以用 Hillis–Steele 扫描可以在 $\lceil \log_2 N \rceil$ 轮内算出同样的前缀积。初始时 $x_i = W_i$。第 $k = 0, 1, 2, \dots$ 轮的步长是 $s = 2^k$，只要 $s < N$ 就执行这一轮。在一轮之内，对所有 $i \ge s$ 同时执行

```math
x_i \leftarrow x_{i-s}\, x_i ,
```

其中右边用的是这一轮开始之前的值，$`i < s`$ 的元素保持不变。最后一轮结束后 $x_i = P_i$。同一轮内的各次乘法互不依赖，可以并行执行。以 $N = 4$ 为例：

| | $x_0$ | $x_1$ | $x_2$ | $x_3$ |
| --- | --- | --- | --- | --- |
| 初始 | $W_0$ | $W_1$ | $W_2$ | $W_3$ |
| $s = 1$ 之后 | $W_0$ | $W_0 W_1$ | $W_1 W_2$ | $W_2 W_3$ |
| $s = 2$ 之后 | $W_0$ | $W_0 W_1$ | $W_0 W_1 W_2$ | $W_0 W_1 W_2 W_3$ |

**(a)** 实现 `scan_forward(W)`，返回与 Part 2 相同的 `P`。每一轮必须是一次批量矩阵乘法，不能对 $i$ 写 Python 循环。

**(b)** 推导并实现这个扫描的反向传播：给定 `G`，在 $\lceil \log_2 N \rceil$ 轮内返回 $\partial L / \partial W$。

<details>
<summary>English Original</summary>

The loop of Parts 1–3 performs $N - 1$ products one after another, because step $i$ needs the result of
step $i - 1$. Matrix multiplication is associative, so the same prefix products can be computed in
$\lceil \log_2 N \rceil$ rounds with the Hillis–Steele scan. Start from $x_i = W_i$. Round
$k = 0, 1, 2, \dots$ uses the stride $s = 2^k$ and is executed while $s < N$. In one round, simultaneously
for every $i \ge s$,

$$x_i \leftarrow x\_{i-s}\\, x_i ,$$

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

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码前，先和面试官确认两件事。第一，“原地”是指填充一个输出张量（下文按这种理解），还是直接覆盖 `W` 本身。第二，乘积是否从左往右算。如果顺序相反，下面所有的转置都要换到另一边。

<details>
<summary>English Original</summary>

Two things to confirm with the interviewer before coding: whether "in place" means filling an output
tensor (assumed here) or overwriting `W` itself, and whether the products run left to right. The
opposite order moves every transpose below to the other side.

</details>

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

**保存的张量**：乘法 `A @ B` 的反向传播需要 `A` 和 `B` 的值（按 Part 3 的规则，`A` 的梯度要用 `B` 来算，`B` 的梯度要用 `A` 来算），所以 autograd 会保留对它们的引用，这些引用称为*保存的张量*（saved tensors）。保存的是引用，不是拷贝，所以 autograd 必须确认 `backward()` 读取它们时，它们的值没有变过。

**视图与版本计数器**：`P[i - 1]` 是一个*视图*（view），也就是与 `P` 共享内存的张量。每个张量都有一个*版本计数器*（version counter），每次原地写入都会让它加一；视图和它所属的张量共用同一个计数器。`backward()` 读取保存的张量时，会把当前的计数器值和保存时的值比较。

**为什么报错**：`P[i - 1]` 保存之后，赋值 `P[i] = ...` 又让 `P` 的计数器加了一，所以比较失败，autograd 抛出这个错误。用题目里形状为 `(4, 3, 3)` 的 `W` 走一遍：

```text
P[0] = W[0]                                            P 的版本是 1
i = 1   P[0] @ W[1] 保存版本 1 的 P[0]；P[1] = ...  →  P 的版本是 2
i = 2   P[1] @ W[2] 保存版本 2 的 P[1]；P[2] = ...  →  P 的版本是 3
i = 3   P[2] @ W[3] 保存版本 3 的 P[2]；P[3] = ...  →  P 的版本是 4
backward()：保存的 P[2] 期望版本 3，实际是 4        →  RuntimeError
```

报错信息说的正是这一点：`is at version 4; expected version 3 instead`。更早保存的那些行也同样过期了。

**检查以张量为单位，而不是以元素为单位**：在这个循环里，保存过的那些行后来从没被覆盖，所以梯度其实本来是对的；但 autograd 无法知道这一点，它宁可报错，也不冒险悄悄返回错误的梯度。如果循环覆盖的是 `W[i]` 本身，反向传播需要的旧 $W_i$ 就真的丢了。

<details>
<summary>English Original</summary>

**Saved tensors.** The backward pass of a product `A @ B` needs the values of `A` and `B` (by the rule of Part 3,
the gradient of `A` is computed from `B` and that of `B` from `A`), so autograd keeps references to them, called
*saved tensors*. They are references, not copies, so autograd has to make sure that their values are still the
same when `backward()` reads them.

**Views and the version counter.** `P[i - 1]` is a *view*: a tensor that shares its memory with `P`. Every tensor
has a *version counter* that is incremented by each in-place write, and a view shares the counter of the tensor it
views. When `backward()` reads a saved tensor, it compares the current counter with the value at the time of
saving.

**Why the error.** The assignment `P[i] = ...` has incremented the counter of `P` after `P[i - 1]` was saved, so
the comparison fails and autograd raises the error. With the `W` of shape `(4, 3, 3)` from the statement:

```text
P[0] = W[0]                                                   P is at version 1
i = 1   P[0] @ W[1] saves P[0] at version 1; P[1] = ...   ->  P is at version 2
i = 2   P[1] @ W[2] saves P[1] at version 2; P[2] = ...   ->  P is at version 3
i = 3   P[2] @ W[3] saves P[2] at version 3; P[3] = ...   ->  P is at version 4
backward(): the saved P[2] expects version 3 and finds 4  ->  RuntimeError
```

The message says exactly this, `is at version 4; expected version 3 instead`, and the rows saved earlier are stale
as well.

**The check is per tensor, not per entry.** In this loop the rows that were saved are never overwritten, so the
gradient would in fact have been correct, but autograd cannot know that and refuses rather than risk returning a
wrong gradient silently. If the loop overwrote `W[i]` itself, the old $W_i$ that the backward pass needs would
really be lost.

</details>

### Part 2

```python
def prefix_products(W: torch.Tensor) -> torch.Tensor:
    """W: float tensor of shape (N, D, D). Returns P with P[i] = W[0] @ ... @ W[i], without any in-place operation."""
    products = [W[0]]
    for i in range(1, W.shape[0]):
        products.append(products[-1] @ W[i])  # (D, D), every product is a new tensor; nothing is overwritten
    return torch.stack(products)  # N x (D, D) => (N, D, D), stack allocates a new tensor and is differentiable
```

**保存之后不再写入**：每个乘积都是一个新张量，追加到 Python 列表里，最后由 `torch.stack` 把列表拷贝进一个新的输出张量。autograd 保存过的张量之后都不会再被写入，所以每次版本检查都能通过。`torch.stack` 和其他运算一样会被记录下来，它的反向传播把 `P[i]` 的梯度交给 `products[i]`。

<details>
<summary>English Original</summary>

**No write after a save.** Every product is a new tensor, appended to a Python list, and `torch.stack` copies the
list into a new output tensor at the end. Nothing that autograd has saved is written to afterwards, so every
version check passes. `torch.stack` is recorded like any other operation, and its backward pass sends the gradient
of `P[i]` to `products[i]`.

</details>

### Part 3

**单次乘法的规则**：对任意矩阵 $X$，记 $\bar{X} = \partial L / \partial X$。对单次乘法 $Y = AB$，有 $Y_{ab} = \sum_c A_{ac} B_{cb}$，由链式法则得 $`\bar{A}_{ac} = \sum_b \bar{Y}_{ab} B_{cb}`$ 和 $`\bar{B}_{cb} = \sum_a A_{ac} \bar{Y}_{ab}`$，也就是

$`\displaystyle \bar{A} = \bar{Y} B^\top, \qquad \bar{B} = A^\top \bar{Y}.`$

**前缀积的梯度**：前向传播中 $P_i$ 用到了两次：一次是被损失直接使用，贡献 $G_i$；另一次是作为 $P_{i+1} = P_i W_{i+1}$ 的左因子，按上面的规则取 $`A = P_i`$、$`B = W_{i+1}`$、$`\bar{Y} = A_{i+1}`$，贡献 $`A_{i+1} W_{i+1}^\top`$。链式法则把一个矩阵在各处被使用时得到的贡献加起来，所以到达 $P_i$ 的总梯度 $A_i$ 是这两项之和；$`P_{N-1}`$ 只被损失使用：

$`\displaystyle A_{N-1} = G_{N-1}, \qquad A_i = G_i + A_{i+1} W_{i+1}^\top .`$

**各矩阵的梯度**：$`W_i`$ 只用到一次，是 $P_i = P_{i-1} W_i$ 的右因子，所以取 $`A = P_{i-1}`$、$`B = W_i`$、$`\bar{Y} = A_i`$ 套用规则即得它的梯度；$`W_0`$ 就是 $`P_0`$ 本身：

$`\displaystyle \frac{\partial L}{\partial W_i} = P_{i-1}^\top A_i \quad (i \ge 1), \qquad \frac{\partial L}{\partial W_0} = A_0 .`$

**循环**：$`A_i`$ 要用到 $`A_{i+1}`$，所以循环让 $i$ 从大往小走，只用一个 $D \times D$ 矩阵 `grad_P` 存放当前的 $A_i$：

1. 开始时 `grad_P = G[-1]`，也就是 $`A_{N-1}`$。
2. 对 $i = N - 1$ 到 $1$，先用 $A_i$ 算出 `dW[i] = P[i - 1].T @ grad_P`，再用 `grad_P = G[i - 1] + grad_P @ W[i].T` 把它换成 $`A_{i-1}`$；之后不再需要 $A_i$。
3. 循环结束时 `grad_P` 存的是 $A_0$，于是 `dW[0] = grad_P`。$`N = 1`$ 时循环一次也不执行，`dW[0] = G[0]`。

用题目的例子走一遍，取 `loss = P.sum()`，这样每个 $G_i$ 都是全 1 矩阵：

```text
开始   grad_P = G[2]                    = A_2   [[1, 1], [1, 1]]
i = 2  dW[2] = P[1].T @ grad_P                  [[2, 2], [2, 2]]
       grad_P = G[1] + grad_P @ W[2].T  = A_1   [[2, 5], [2, 5]]
i = 1  dW[1] = P[0].T @ grad_P                  [[2, 5], [4, 10]]
       grad_P = G[0] + grad_P @ W[1].T  = A_0   [[5, 6], [5, 6]]
结束   dW[0] = grad_P                           [[5, 6], [5, 6]]
```

这些正是 autograd 对同一个损失算出的梯度。

**开销**：循环每一步做两次 $D \times D$ 矩阵乘法，所以整个循环的时间是 $O(N D^3)$，和前向传播相同。除了输出之外，只保留 `grad_P` 和常数个 $D \times D$ 的临时矩阵，满足内存限制。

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

<details>
<summary>English Original</summary>

**The rule for one product.** Write $\bar{X} = \partial L / \partial X$ for any matrix $X$. For a single product
$Y = AB$ we have $Y_{ab} = \sum_c A_{ac} B_{cb}$, so the chain rule gives
$`\bar{A}_{ac} = \sum_b \bar{Y}_{ab} B_{cb}`$ and $`\bar{B}_{cb} = \sum_a A_{ac} \bar{Y}_{ab}`$, that is

$$\bar{A} = \bar{Y} B^\top, \qquad \bar{B} = A^\top \bar{Y}.$$

**Gradients of the prefix products.** In the forward pass $P_i$ is used twice: by the loss, which contributes
$G_i$, and as the left factor of $P_{i+1} = P_i W_{i+1}$, which contributes $A_{i+1} W_{i+1}^\top$ by the rule with
$A = P_i$, $B = W_{i+1}$ and $\bar{Y} = A_{i+1}$. The chain rule adds the contributions of all the places where a
matrix is used, so the total gradient $A_i$ arriving at $P_i$ is their sum; $P_{N-1}$ feeds only the loss:

$$A\_{N-1} = G\_{N-1}, \qquad A_i = G_i + A\_{i+1} W\_{i+1}^\top .$$

**Gradients of the matrices.** $W_i$ is used once, as the right factor of $P_i = P_{i-1} W_i$, so the rule with
$A = P_{i-1}$, $B = W_i$ and $\bar{Y} = A_i$ gives its gradient; $W_0$ is $P_0$ itself:

$$\frac{\partial L}{\partial W_i} = P\_{i-1}^\top A_i \quad (i \ge 1), \qquad \frac{\partial L}{\partial W_0} = A_0 .$$

**The loop.** $A_i$ needs $A_{i+1}$, so the loop runs $i$ downwards, and one $D \times D$ matrix `grad_P` holds the
current $A_i$:

1. Start with `grad_P = G[-1]`, which is $A_{N-1}$.
2. For $i = N - 1$ down to $1$, `dW[i] = P[i - 1].T @ grad_P` uses $A_i$, then
   `grad_P = G[i - 1] + grad_P @ W[i].T` replaces it by $A_{i-1}$; $A_i$ is not needed again.
3. After the loop `grad_P` holds $A_0$, and `dW[0] = grad_P`. For $N = 1$ the loop does not run and
   `dW[0] = G[0]`.

For the example of the statement with `loss = P.sum()`, so that every $G_i$ is the all-ones matrix:

```text
start  grad_P = G[2]                    = A_2   [[1, 1], [1, 1]]
i = 2  dW[2] = P[1].T @ grad_P                  [[2, 2], [2, 2]]
       grad_P = G[1] + grad_P @ W[2].T  = A_1   [[2, 5], [2, 5]]
i = 1  dW[1] = P[0].T @ grad_P                  [[2, 5], [4, 10]]
       grad_P = G[0] + grad_P @ W[1].T  = A_0   [[5, 6], [5, 6]]
end    dW[0] = grad_P                           [[5, 6], [5, 6]]
```

These are the gradients that autograd computes for the same loss.

**Cost.** Each step of the loop does two $D \times D$ products, so the loop takes $O(N D^3)$ time, the cost of the
forward pass. Besides the output it keeps `grad_P` and a constant number of $D \times D$ temporaries, which meets
the memory limit.

</details>

### Part 4

**前向传播中每个元素存的是什么**：步长为 $s$ 的那一轮结束后，第 $i$ 个元素存的是以下标 $i$ 结尾的最后 $\min(i + 1, 2s)$ 个矩阵的乘积。用归纳法证明：这一轮之前，第 $i$ 个元素存的是最后 $\min(i + 1, s)$ 个（开始时 $s = 1$，$`x_i = W_i`$），并且

- $i \ge s$ 时，$`x_i`$ 存的是 $s$ 个矩阵 $`W_{i-s+1} \cdots W_i`$，$`x_{i-s}`$ 存的是紧挨在它们前面、以 $i - s$ 结尾的 $`\min(i - s + 1, s)`$ 个矩阵；乘积 $`x_{i-s} x_i`$ 把两段接起来，得到最后 $`s + \min(i - s + 1, s) = \min(i + 1, 2s)`$ 个矩阵；
- $i < s$ 时，$`x_i`$ 已经存着全部 $`i + 1 = \min(i + 1, 2s)`$ 个矩阵 $`W_0 \cdots W_i`$，保持不变。

循环在第一个不小于 $N$ 的步长处停下，所以最后一轮的步长 $s$ 满足 $`2s \ge N > i`$，第 $i$ 个元素存的是全部 $i + 1$ 个矩阵，也就是 $P_i$（$`N = 1`$ 时一轮也没有，$`x_0 = W_0 = P_0`$）。在题目的表格里，$`s = 1`$ 之后第 3 个元素存的是最后 $`\min(4, 2) = 2`$ 个矩阵 $`W_2 W_3`$，$`s = 2`$ 之后是全部 $`\min(4, 4) = 4`$ 个。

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

每一轮的核心是批量乘法 `X[:-stride] @ X[stride:]`，再用 `torch.cat` 拼在保持不变的前缀 `X[:stride]` 后面（全程非原地操作，即使交给 autograd 也能直接求导）。它是先把题面规则写成循环、再压缩成一行得到的。照着规则逐个位置写，一轮就是下面的第一个循环；第二个循环是对两组堆叠的矩阵做 `@` 时 PyTorch 实际完成的计算：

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

第一个循环里 $i$ 从 $s$ 走到 $N - 1$，用到三段连续的下标：写入的 `Y[i]` 是 `Y[s:]`，右因子 `X[i]` 是 `X[s:]`，左因子 `X[i - s]` 是 $X_0, \dots, X_{N-1-s}$，也就是去掉最后 $s$ 个的 `X[:-s]`。三段的长度都是 $N - s$，并且按位置一一对应：第 $k$ 次循环（$`i = s + k`$）用的是各段的第 $k$ 个。以 $N = 6$、$`s = 2`$ 为例：

```text
第 k 次循环         0     1     2     3
写入 Y[s:][k]       Y2    Y3    Y4    Y5
左因子 X[:-s][k]    X0    X1    X2    X3
右因子 X[s:][k]     X2    X3    X4    X5
```

形状为 `(N - s, D, D)` 的张量是由 $N - s$ 个 $D \times D$ 矩阵组成的矩阵堆叠（stack）。对两组堆叠的矩阵做 `@` 时，PyTorch 把第一维当作批次，让第 $k$ 个矩阵乘第 $k$ 个矩阵，也就是第二个循环。代入 `A = X[:-s]`、`B = X[s:]`，它和第一个循环逐项相同，所以整个循环可以写成一次批量矩阵乘法。两种写法的结果相同，区别在于：循环由 Python 一次算一个乘法，批量矩阵乘法则一次调用就把整轮交给底层，同一轮的乘法可以并行执行。这也是题目要求每一轮只用一次批量矩阵乘法的原因。

**反向传播逐轮回退**：扫描是一串首尾相接的轮次，每一轮把输入 $X$ 映射为输出 $Y$，而 $Y$ 又是下一轮的输入。所以链式法则要从最后一轮往第一轮倒着走：从 $H = G$ 开始，每一轮把 $H = \partial L / \partial Y$ 变成 $\partial L / \partial X$，它就是前一轮的 $H$。第一轮的输入是 `W`，所以最后得到的 $H$ 就是 $\partial L / \partial W$；$`N = 1`$ 时一轮也没有，答案就是 $G$。`tape` 保存了每一轮的输入 $X$，因为下面的乘法要用到它。

**一轮**：这一轮里 $`j < s`$ 时 $Y_j = X_j$，$`j \ge s`$ 时 $Y_j = X_{j-s} X_j$。已知 $H = \partial L / \partial Y$，则 $X_j$ 每用到一次，就按单次乘法的规则得到一项：

$`\displaystyle \bar{X}_j = \underbrace{H_j}_{j < s} + \underbrace{X_{j-s}^\top H_j}_{j \ge s} + \underbrace{H_{j+s} X_{j+s}^\top}_{j + s < N} .`$

- $`j < s`$ 时有 $H_j$，这时 $Y_j = X_j$ 是直接复制；
- $`j \ge s`$ 时有 $`X_{j-s}^\top H_j`$，这时 $X_j$ 是 $`Y_j = X_{j-s} X_j`$ 的右因子；
- $`j + s < N`$ 时有 $`H_{j+s} X_{j+s}^\top`$，这时 $X_j$ 是 $`Y_{j+s} = X_j X_{j+s}`$ 的左因子。

和前向一样，每一项覆盖一段连续的元素，并且是一次批量乘法：`dX[:stride]` 加上 `H[:stride]`，`dX[stride:]` 加上 `X[:-stride]` 的转置乘 `H[stride:]`，`dX[:-stride]` 加上 `H[stride:]` 乘 `X[stride:]` 的转置。每个元素从第一行或第二行得到一项，$`j < N - s`$ 的元素还从第三行再得到一项，所以三行都用 `+=` 累加到一个全零张量上；第三行如果写成赋值，就会覆盖先前得到的那一项。以 $N = 6$、$`s = 2`$ 为例：

```text
dX[:2]  += H[:2]               元素 0、1         Y0 = X0 和 Y1 = X1 是复制
dX[2:]  += X[:-2]^T @ H[2:]    元素 2、3、4、5   X_j 是 Y_j 的右因子
dX[:-2] += H[2:] @ X[2:]^T     元素 0、1、2、3   X_j 是 Y_{j+2} 的左因子
```

所以元素 0 到 3 各收到两项，元素 4 和 5 各收到一项。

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

**开销**：第 $k$ 轮在前向传播中做 $N - 2^k$ 次乘法，在反向传播中做两倍，分别少于 $N$ 和 $2N$ 次，共 $\lceil \log_2 N \rceil$ 轮：总计算量是 $O(N \log N \cdot D^3)$，而顺序循环是 $O(N D^3)$；但扫描只有 $\lceil \log_2 N \rceil$ 个相互依赖的步骤，顺序循环有 $N - 1$ 个。`tape` 每轮保存一个和 `W` 一样大的数组，共 $\lceil \log_2 N \rceil$ 个。只有同一轮内的乘法真正并行执行时，扫描才更快。

<details>
<summary>English Original</summary>

**Forward: what each entry holds.** After the round with stride $s$, entry $i$ holds the product of the last
$\min(i + 1, 2s)$ matrices ending at index $i$. By induction: before the round, entry $i$ holds the last
$\min(i + 1, s)$ of them (at the start $s = 1$ and $x_i = W_i$), and

- for $i \ge s$, $x_i$ holds the $s$ matrices $W_{i-s+1} \cdots W_i$, and $x_{i-s}$ holds the block of
  $\min(i - s + 1, s)$ matrices that ends at $i - s$, right before them; the product $x_{i-s} x_i$ joins the two
  blocks into the last $s + \min(i - s + 1, s) = \min(i + 1, 2s)$ matrices;
- for $i < s$, $x_i$ already holds all $i + 1 = \min(i + 1, 2s)$ matrices $W_0 \cdots W_i$ and stays unchanged.

The loop stops at the first stride $\ge N$, so the last round has a stride $s$ with $2s \ge N > i$, and entry $i$
holds all $i + 1$ matrices, which is $P_i$ (for $N = 1$ there is no round, and $x_0 = W_0 = P_0$). In the table of
the statement, entry 3 holds the last $\min(4, 2) = 2$ matrices $W_2 W_3$ after $s = 1$, and all $\min(4, 4) = 4$
after $s = 2$.

The core of each round is the batched product `X[:-stride] @ X[stride:]`, concatenated after the unchanged
prefix `X[:stride]` with `torch.cat` (purely out-of-place, so even autograd could differentiate through
`scan_forward`). It comes from writing the rule of the
round as a loop and compressing the loop into one line. Written entry by entry, one round is the first loop
below; the second loop is what PyTorch computes when `@` gets two stacks of matrices:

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

**Backward: undo the rounds.** The scan is a chain of rounds, each mapping its input $X$ to its output $Y$, which
is the input of the next round. The chain rule therefore runs through the rounds from last to first: starting
from $H = G$, each round turns $H = \partial L / \partial Y$ into $\partial L / \partial X$, which is the $H$ of
the round before. The input of the first round is `W`, so the final $H$ is $\partial L / \partial W$; for $N = 1$
there is no round and the answer is $G$. The tape keeps the input $X$ of every round because the products below
need it.

**One round.** The round has $Y_j = X_j$ for $j < s$ and $Y_j = X_{j-s} X_j$ for $j \ge s$. Given
$H = \partial L / \partial Y$, entry $X_j$ receives one term for each place where it is used, by the rule for a
single product:

$$\bar{X}\_j = \underbrace{H_j}\_{j \< s} + \underbrace{X\_{j-s}^\top H_j}\_{j \ge s} + \underbrace{H\_{j+s} X\_{j+s}^\top}\_{j + s \< N} .$$

- $H_j$ for $j < s$, where $Y_j = X_j$ is a copy;
- $X_{j-s}^\top H_j$ for $j \ge s$, where $X_j$ is the right factor of $Y_j = X_{j-s} X_j$;
- $H_{j+s} X_{j+s}^\top$ for $j + s < N$, where $X_j$ is the left factor of $Y_{j+s} = X_j X_{j+s}$.

As in the forward pass, each term covers a contiguous run of entries and is one batched product: `dX[:stride]`
receives `H[:stride]`, `dX[stride:]` receives `X[:-stride]` transposed times `H[stride:]`, and `dX[:-stride]`
receives `H[stride:]` times `X[stride:]` transposed. Every entry gets one term from the first or the second line,
and the entries $j < N - s$ get a second one from the third, which is why the lines accumulate with `+=` into a
tensor of zeros; an assignment in the third line would overwrite the first term. For $N = 6$ and $s = 2$:

```text
dX[:2]  += H[:2]               entries 0, 1         Y0 = X0 and Y1 = X1 are copies
dX[2:]  += X[:-2]^T @ H[2:]    entries 2, 3, 4, 5   X_j is the right factor of Y_j
dX[:-2] += H[2:] @ X[2:]^T     entries 0, 1, 2, 3   X_j is the left factor of Y_{j+2}
```

so entries 0 to 3 receive two terms and entries 4 and 5 one.

**Cost.** Round $k$ does $N - 2^k$ products in the forward pass and twice as many in the backward pass, fewer than
$N$ and $2N$, over $\lceil \log_2 N \rceil$ rounds: $O(N \log N \cdot D^3)$ work instead of the loop's $O(N D^3)$,
but in $\lceil \log_2 N \rceil$ dependent steps instead of $N - 1$. The tape stores one array of the size of `W`
per round, $\lceil \log_2 N \rceil$ of them. The scan is faster only when the products of a round really run in
parallel.

</details>

### 追问

- 把 Part 3 封装成 `torch.autograd.Function`，让 autograd 调用你写的 `backward`（代码见下）。`forward` 内部不记录任何运算，所以在那里可以用下标赋值。如果 `forward` 原地修改了某个输入，必须用 `ctx.mark_dirty` 声明。
- 降低 `tape` 的内存开销：在反向传播时重新计算各轮，或者改用 Blelloch 的工作量高效（work-efficient）扫描，它的计算量是 $O(N)$，轮数约为 $2 \log_2 N$。
- 实际用途：线性递推 $h_t = A_t h_{t-1} + b_t$ 就是对二元组 $(A_t, b_t)$ 做前缀扫描，所用的运算满足结合律。线性循环网络和状态空间模型正是这样沿序列维度并行训练的。
- 排序和中位数的反向传播。设 $f(x) = \mathrm{sort}(x) / \mathrm{median}(x)$，其中 $x \in \mathbb{R}^n$，$`n`$ 为奇数，且各分量互不相同。记 $\pi$ 为满足 $`\mathrm{sort}(x)_k = x_{\pi(k)}`$ 的置换，$`m = x_{\pi((n-1)/2)}`$ 为中位数。局部来看 $f$ 是一个置换再除以其中一个分量，所以对上游梯度 $v$，第 $k$ 个输出把 $v_k / m$ 送回 $x_{\pi(k)}$，中位数所在的分量还额外得到 $`-\sum_k v_k \, \mathrm{sort}(x)_k / m^2`$。代价是排序的 $O(n \log n)$；有并列时 $\pi$ 不唯一，$`f`$ 在那里不可导（代码见验证部分）。
- 取 $D = 1$，Part 3–4 就变成一维版本：对标量 $x_1, \dots, x_n$（$`n \le 2 \times 10^5`$）求前缀积，并由上游梯度 $g$ 算出 $dx$。Part 3 的同一个 `grad_P` 递推已经能算出它，而且只用乘法，所以不需要除法；即使某个 $x_i = 0$，$`dx`$ 也依然正确。

<details>
<summary>English Original</summary>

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

</details>

<details>
<summary>验证代码与 torch.autograd.Function 封装（可运行）</summary>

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
