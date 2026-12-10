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

### Part 1 —— 用下标赋值实现前向传播

**(a)** 实现 `prefix_products_inplace(W)`，返回上面定义的 `P`。用 `P = torch.empty_like(W)` 分配输出，再在 `for` 循环里用 `P[i] = P[i - 1] @ W[i]` 填充它。下标赋值会直接改写已有张量 `P` 的内存。这类操作称为*原地*（in-place）操作。

```py
def prefix_products_inplace(W: torch.Tensor) -> torch.Tensor:
    """W: float tensor of shape (N, D, D). Returns P of shape (N, D, D) with P[i] = W[0] @ ... @ W[i]."""
```

**(b)** 对用 `requires_grad=True` 创建的张量，PyTorch 的自动微分引擎 *autograd* 会记录作用在它上面的运算。对标量 `loss` 调用 `loss.backward()` 时，autograd 沿着记录下来的运算反向应用链式法则，并把 `loss` 对 `W` 的梯度存进 `W.grad`。在 autograd 下，(a) 中的函数会失败：

```py
W = torch.randn(4, 3, 3, requires_grad=True)
P = prefix_products_inplace(W)      # the values in P are correct
loss = P.sum()
loss.backward()
# RuntimeError: one of the variables needed for gradient computation has been modified by an inplace operation
```

解释 PyTorch 为什么报这个错。

### Part 2 —— autograd 能够求导的前向传播

把函数改写成不含任何原地操作的 `prefix_products(W)`，让 Part 1(b) 的代码能正常运行，并且 `W.grad` 里得到正确的梯度。

### Part 3 —— 手写反向传播

设 $L$ 是依赖于所有 $P_i$ 的标量损失，*上游梯度*（upstream gradient） $G_i = \partial L / \partial P_i$ 已知。它和 $P_i$ 形状相同，位置 $(a, b)$ 上的元素是 $`\partial L / \partial (P_i)_{ab}`$。不使用 autograd，推导 $\partial L / \partial W_i$ 的公式并实现它。

`prefix_products_backward(W, P, G)` 的三个参数形状都是 `(N, D, D)`：`P` 是前向传播的输出，`G[i]` 是上游梯度 $G_i$。它返回形状为 `(N, D, D)` 的 `dW`，`dW[i]` 是 $\partial L / \partial W_i$。除了 `W`、`P`、`G` 和返回的张量，函数在任何时刻只能存放常数个 $D \times D$ 矩阵：无论 $N$ 多大，工作内存都是 $O(D^2)$。

```py
def prefix_products_backward(W: torch.Tensor, P: torch.Tensor, G: torch.Tensor) -> torch.Tensor:
    """W, P, G: shape (N, D, D). P is the forward output and G[i] = dL/dP[i].
    Returns dW of shape (N, D, D) with dW[i] = dL/dW[i]."""
```

验证结果可以用两种方法：一是和 autograd 对 Part 2 的函数算出的 `W.grad` 比较；二是和中心有限差分 $\bigl(L(W + \varepsilon E) - L(W - \varepsilon E)\bigr) / 2\varepsilon$ 比较，其中 $E$ 只在一个位置上为 1，其余位置为 0。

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

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码前，先和面试官确认两件事。第一，“原地”是指填充一个输出张量（下文按这种理解），还是直接覆盖 `W` 本身。第二，乘积是否从左往右算。如果顺序相反，下面所有的转置都要换到另一边。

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

乘法 `A @ B` 的反向传播需要 `A` 和 `B` 的值，所以 autograd 会保留对它们的引用，这些引用称为*保存的张量*（saved tensors）。保存的是引用，不是拷贝。`P[i - 1]` 是一个*视图*（view），也就是与 `P` 共享内存的张量。每个张量都有一个*版本计数器*（version counter），每次原地写入都会让它加一；视图和它所属的张量共用同一个计数器。`backward()` 读取保存的张量时，会把当前的计数器值和保存时的值比较。`P[i - 1]` 保存之后，赋值 `P[i] = ...` 又让 `P` 的计数器加了一，所以比较失败，autograd 抛出这个错误。

这个检查以张量为单位，而不是以元素为单位。在这个循环里，保存过的那些行后来从没被覆盖，所以梯度其实本来是对的；但 autograd 无法知道这一点，它宁可报错，也不冒险悄悄返回错误的梯度。如果循环覆盖的是 `W[i]` 本身，反向传播需要的旧 $W_i$ 就真的丢了。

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

对任意矩阵 $X$，记 $\bar{X} = \partial L / \partial X$。对单次乘法 $Y = AB$，有 $Y_{ab} = \sum_c A_{ac} B_{cb}$，由链式法则得 $`\bar{A}_{ac} = \sum_b \bar{Y}_{ab} B_{cb}`$ 和 $`\bar{B}_{cb} = \sum_a A_{ac} \bar{Y}_{ab}`$，也就是

$`\displaystyle \bar{A} = \bar{Y} B^\top, \qquad \bar{B} = A^\top \bar{Y}.`$

前向传播中 $P_i$ 用到了两次：一次是被损失直接使用，贡献 $G_i$；另一次是作为 $P_{i+1} = P_i W_{i+1}$ 的左因子。到达 $P_i$ 的总梯度 $A_i$ 是这两项贡献之和：

$`\displaystyle A_{N-1} = G_{N-1}, \qquad A_i = G_i + A_{i+1} W_{i+1}^\top .`$

$W_i$ 只用到一次，是 $P_i = P_{i-1} W_i$ 的右因子，因此

$`\displaystyle \frac{\partial L}{\partial W_i} = P_{i-1}^\top A_i \quad (i \ge 1), \qquad \frac{\partial L}{\partial W_0} = A_0 .`$

一个从 $i = N - 1$ 倒序到 $0$ 的循环就能算出全部结果，代价是 $O(N D^3)$，和前向传播相同。每个 $A_i$ 只用来算 $A_{i-1}$ 和 $\partial L / \partial W_i$，所以除了输出之外，只需要保留一个 $D \times D$ 矩阵 `carry`，满足内存限制。

```python
def prefix_products_backward(W: torch.Tensor, P: torch.Tensor, G: torch.Tensor) -> torch.Tensor:
    """W, P, G: shape (N, D, D). P is the forward output and G[i] = dL/dP[i].
    Returns dW of shape (N, D, D) with dW[i] = dL/dW[i]."""
    # for Y = A @ B we have dA = dY @ B.T and dB = A.T @ dY
    # P[i] feeds the loss and P[i+1] = P[i] @ W[i+1], so A_i = G[i] + A_{i+1} @ W[i+1].T
    # W[i] is the right factor of P[i] = P[i-1] @ W[i], so dW[i] = P[i-1].T @ A_i, and dW[0] = A_0
    dW = torch.empty_like(W)  # (N, D, D)
    carry = torch.zeros_like(W[0])  # (D, D), holds A_i
    for i in reversed(range(W.shape[0])):
        carry = carry + G[i]  # (D, D), warning: a sum, because P[i] feeds the loss AND P[i+1]
        dW[i] = carry if i == 0 else P[i - 1].T @ carry  # (D, D), warning: i == 0 has no left factor
        carry = carry @ W[i].T  # (D, D), the part of A_i that flows on to P[i-1]
    return dW
```

### Part 4

前向。由归纳法可知，步长为 $s$ 的那一轮结束后，第 $i$ 个元素存的是以下标 $i$ 结尾的最后 $\min(i + 1, 2s)$ 个矩阵的乘积。这是因为 $x_{i-s}$ 存的是以 $i - s$ 结尾的那一段，$`x_i`$ 存的是紧接其后、以 $i$ 结尾的 $s$ 个矩阵，两者相乘正好把两段接起来。最后一轮之后 $2s \ge N$，所以第 $i$ 个元素就是 $P_i$。

```python
def scan_forward(W: torch.Tensor) -> tuple[torch.Tensor, list]:
    """Returns (P, tape). tape[k] = (stride, input of round k), kept for the backward pass."""
    # after the round with stride s, entry i holds the product of the last min(i + 1, 2s) matrices ending at i
    X, tape, stride = W, [], 1  # (N, D, D)
    while stride < W.shape[0]:
        Y = X.clone()  # (N, D, D), warning: read from X, write to Y; never update X in place
        # warning: lower indices on the LEFT, matmul does not commute
        # (diagonal test matrices would hide a swapped order)
        Y[stride:] = X[:-stride] @ X[stride:]  # (N - s, D, D) @ (N - s, D, D) => (N - s, D, D)
        tape.append((stride, X))
        X, stride = Y, 2 * stride
    return X, tape
```

每一轮的核心是 `Y[stride:] = X[:-stride] @ X[stride:]` 这一行，它是先把题面规则写成循环、再压缩成一行得到的。照着规则逐个位置写，一轮就是下面的第一个循环；第二个循环是两摞矩阵做 `@` 时 PyTorch 实际完成的计算：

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

形状为 `(N - s, D, D)` 的张量是 $N - s$ 个 $D \times D$ 矩阵叠成的一摞。两摞矩阵做 `@` 时，PyTorch 把第一维当作批次，让第 $k$ 个矩阵乘第 $k$ 个矩阵，也就是第二个循环。代入 `A = X[:-s]`、`B = X[s:]`，它和第一个循环逐项相同，所以整个循环可以写成一次批量矩阵乘法。两种写法的结果相同，区别在于：循环由 Python 一次算一个乘法，批量矩阵乘法则一次调用就把整轮交给底层，同一轮的乘法可以并行执行。这也是题目要求每一轮只用一次批量矩阵乘法的原因。

反向。从最后一轮到第一轮逐轮回退。一轮运算把 $X$ 映射为 $Y$：$`j < s`$ 时 $Y_j = X_j$，$`j \ge s`$ 时 $Y_j = X_{j-s} X_j$。已知 $H = \partial L / \partial Y$，则 $X_j$ 每用到一次，就按单次乘法的规则得到一项：

$`\displaystyle \bar{X}_j = \underbrace{H_j}_{j < s} + \underbrace{X_{j-s}^\top H_j}_{j \ge s} + \underbrace{H_{j+s} X_{j+s}^\top}_{j + s < N} .`$

```python
def scan_backward(tape: list, G: torch.Tensor) -> torch.Tensor:
    """Given the tape of scan_forward and G = dL/dP of shape (N, D, D), returns dL/dW of shape (N, D, D)."""
    # we undo the rounds from last to first; one round is Y_j = X_j for j < s and Y_j = X_{j-s} @ X_j for j >= s
    # so X_j gets H_j (j < s), X_{j-s}.T @ H_j (j >= s) and H_{j+s} @ X_{j+s}.T (j + s < N)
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

扫描的计算量是 $O(N \log N \cdot D^3)$，而顺序循环是 $O(N D^3)$；扫描只有 $\lceil \log_2 N \rceil$ 个相互依赖的步骤，顺序循环有 $N$ 个；扫描的 tape 要保存 $\lceil \log_2 N \rceil$ 个和 `W` 一样大的数组。只有同一轮内的乘法真正并行执行时，扫描才更快。

### 追问

- 把 Part 3 封装成 `torch.autograd.Function`，让 autograd 调用你写的 `backward`（代码见下）。`forward` 内部不记录任何运算，所以在那里可以用下标赋值。如果 `forward` 原地修改了某个输入，必须用 `ctx.mark_dirty` 声明。
- 降低 tape 的内存：在反向传播时重新计算各轮，或者改用 Blelloch 的 work-efficient 扫描，它的计算量是 $O(N)$，轮数约为 $2 \log_2 N$。
- 实际用途：线性递推 $h_t = A_t h_{t-1} + b_t$ 就是对二元组 $(A_t, b_t)$ 做前缀扫描，所用的运算满足结合律。线性循环网络和状态空间模型正是这样沿序列维度并行训练的。
- 排序和中位数的反向传播。设 $f(x) = \mathrm{sort}(x) / \mathrm{median}(x)$，其中 $x \in \mathbb{R}^n$，$`n`$ 为奇数，且各分量互不相同。记 $\pi$ 为满足 $`\mathrm{sort}(x)_k = x_{\pi(k)}`$ 的置换，$`m = x_{\pi((n-1)/2)}`$ 为中位数。局部来看 $f$ 是一个置换再除以其中一个分量，所以对上游梯度 $v$，第 $k$ 个输出把 $v_k / m$ 送回 $x_{\pi(k)}$，中位数所在的分量还额外得到 $`-\sum_k v_k \, \mathrm{sort}(x)_k / m^2`$。代价是排序的 $O(n \log n)$；有并列时 $\pi$ 不唯一，$`f`$ 在那里不可导（代码见验证部分）。
- 取 $D = 1$，Part 3–4 就变成一维版本：对标量 $x_1, \dots, x_n$（$`n \le 2 \times 10^5`$）求前缀积，并由上游梯度 $g$ 算出 $dx$。Part 3 的同一个 carry 递推已经能算出它，而且只用乘法，所以不需要除法；即使某个 $x_i = 0$，$`dx`$ 也依然正确。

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

# Follow-up: D = 1 is the 1D vector variant; the same carry recurrence needs no division and stays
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
