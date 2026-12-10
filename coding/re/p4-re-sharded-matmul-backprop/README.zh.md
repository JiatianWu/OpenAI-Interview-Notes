# 分片矩阵乘法：前向、反向与找 bug

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 推导 + 编程 + 调试 · NumPy / PyTorch | ★☆☆☆☆ | 困难 | MLE · RE | linear-algebra, parallelism, autograd, numpy, pytorch, debugging | 3 个部分 |
<!-- meta:end -->

## 题目

设 $X$ 的形状是 `(B, d_in)`，$`W`$ 的形状是 `(d_in, d_out)`，$`Y = XW`$ 的形状是 `(B, d_out)`。*设备*（device）就是 Python 列表中的一项，这一项存着一个 NumPy 数组。整个计算仍然在一台机器上运行，设备之间的每次数据交换都通过下面两个显式函数之一完成（Part 3 只用第一个）：

- `all_gather(shards, axis)`：`shards[k]` 是设备 $k$ 上的那一片；这些分片在逻辑上属于同一个数组，是沿 `axis` 切开的。返回一个长度为 $n$ 的列表，每一项都是同一个数组，也就是所有分片沿 `axis` 拼接起来的结果。
- `all_reduce(shards)`：`shards[k]` 是设备 $k$ 自己的数组。这些数组形状相同，每个都只是某个总和的一部分。返回一个长度为 $n$ 的列表，每一项都是同一个数组，也就是所有分片逐元素相加的结果。

矩阵的*分片*（shard）是沿某个轴切下的一段连续切片，分配给一个设备。*按列切*（column-parallel）是把 $W$ 沿输出轴（`axis=1`，大小为 `d_out`）切成分片 $W_0, \dots, W_{n-1}$，每个设备上都有一份完整的 $X$。*按行切*（row-parallel）是把 $W$ 沿输入轴（`axis=0`，大小为 `d_in`）切成分片 $W_0, \dots, W_{n-1}$，$`X`$ 也沿自己的特征轴（大小同样是 `d_in`）相应地切开。这样设备 $k$ 只有 $X_k$，也就是 $X$ 中与 $W_k$ 的行对应的那些列。被切的轴的长度不能被 $n$ 整除时，余数一个一个地分给排在前面的分片。例如 `d_out = 7`、$`n = 3`$ 个设备时，列宽依次是 $3, 2, 2$：设备 0 的 $W$ 分片形状是 `(d_in, 3)`，设备 1 和设备 2 的是 `(d_in, 2)`。这里的规模都很小：`B`、`d_in`、`d_out` 最大 50，元素的绝对值不超过 100。而且 $n$ 不超过被切的轴的长度，所以不会有设备分到空的分片。

### Part 1 —— 手推前向和反向

先看**按列切**：写出设备 $k$ 在前向传播中计算什么，以及完整的 $Y$ 怎样拼出来。然后给定上游梯度（upstream gradient）$`\bar Y = \partial L / \partial Y`$（完整的数组，每个设备上都相同），为每个设备推导 $\bar W_k = \partial L / \partial W_k$ 和 $\bar X = \partial L / \partial X$。再说明是否需要通信：如果需要，是在哪一步、需要哪种通信。最后对**按行切**做同样的分析。

### Part 2 —— 实现分片线性层

实现 `all_gather`、`all_reduce`，以及两种切分方式的前向和反向传播：

- `column_parallel_forward(X, W_shards)`：`X` 的形状是 `(B, d_in)`，每个设备上都有一份完整的副本；`W_shards[k]` 的形状是 `(d_in, d_out_k)`。返回列表 `Y_shards`，其中 `Y_shards[k]` 是设备 $k$ 自己的那片 $Y$，形状为 `(B, d_out_k)`，不做拼接。
- `column_parallel_backward(X, W_shards, dY_shards)`：`dY_shards[k]` 的形状是 `(B, d_out_k)`，是 $\partial L / \partial Y$ 中属于设备 $k$ 的那些列。返回 `(dW_shards, dX_shards)`。
- `row_parallel_forward(X_shards, W_shards)`：`X_shards[k]` 的形状是 `(B, d_in_k)`，`W_shards[k]` 的形状是 `(d_in_k, d_out)`。返回列表 `Y_shards`，其中 `Y_shards[k]` 的形状是 `(B, d_out)`，是完整的 $Y$，每个设备上都相同。
- `row_parallel_backward(X_shards, W_shards, dY)`：`dY` 的形状是 `(B, d_out)`，每个设备上都相同。返回 `(dW_shards, dX_shards)`。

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

用 `np.array_split` 切分 $W$（按行切时 $X$ 也这样切），这样 `d_out` 或 `d_in` 不必能被 $n$ 整除。在 `float64` 下用 `np.allclose` 验证两种切分方式的前向和反向，既要对照不分片的 NumPy 参考实现，也要对照 PyTorch autograd。测试用例里至少要有一个切分不均匀的情形。

### Part 3 —— 调试一个分片 MLP

这一部分处理单个输入向量。一层计算 $y = W v$，其中 $W$ 的形状是 `(d_out, d_in)`。按*输出行*（output rows）切分 $W$ 时，设备 $k$ 分到由连续若干行组成的一块 $W_k$。这就是 Part 1 和 Part 2 里的按列切，只是写成了转置的形式。带 *ReLU*（逐元素的 $`\max(z, 0)`$）的两层 MLP 把长度为 `D_IN` 的输入 $x$ 映射为

```math
z_1 = W_1 x, \qquad h = \max(z_1, 0), \qquad y = W_2 h,
```

其中 $W_1$ 的形状是 `(D_HIDDEN, D_IN)`，$`W_2`$ 的形状是 `(D_OUT, D_HIDDEN)`。损失是 $L = \frac{1}{2} \lVert y - t \rVert^2$，$`t`$ 是目标。两个权重矩阵都按输出行平均切到 $N$ 个设备上（`D_HIDDEN` 和 `D_OUT` 都能被 $N$ 整除），每个设备上都有 $x$ 和 $t$。设备之间只通过上面的 `all_gather` 通信。它是阻塞调用：每个设备都交出自己的那一片之后才返回，并把拼接结果交给每个设备。这里没有 `all_reduce`，所以跨设备的求和只能用 `all_gather` 来实现：先把各设备的部分向量拼在一起，再在本地相加。

前向传播在第一层之后拼出 $z_1$，在第二层之后拼出 $y$，这样下一步总是从完整的向量开始。`backward` 接收 `dy` $= \partial L / \partial y$，返回 `dW1_shards`、`dW2_shards`（每个设备那一块的梯度）和 `dx` $= \partial L / \partial x$。`check_gradients` 用同一组权重算出不分片的 NumPy 参考结果，把 $y$ 和这三个梯度分别与参考结果比较，返回每一项的最大绝对误差。

文件里有 5 个 bug，都在 `backward` 里；`forward` 和 `check_gradients` 是对的。这些 bug 互相独立：修好一个不需要改动其他几个，而且每个 bug 对 `check_gradients` 的结果都有各自的影响。找出并修好全部 5 个 bug，对每个 bug 说明它在哪里，以及它为什么会导致你观察到的现象。5 个都修好之后，不管随机种子是多少，`check_gradients()` 返回的 `y`、`dW1`、`dW2`、`dx` 的误差都低于 `1e-8`。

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

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认三件事。第一，先切分 $W$ 的哪个轴。第二，$`X`$ 一开始是完整的副本，还是已经分好片；无论哪种情况，下面的推导都是对称的，只是转置换到另一边。第三，Part 3 里有哪些集合通信操作；这里只有 `all_gather`，所以跨设备的求和只能用它来实现。把 `all_gather` 和 `all_reduce` 写成单独的函数，让每次数据交换都经过其中之一、不经过别处，这样在 Part 3 里追踪形状时，所有通信都一目了然。

### Part 1

对任意数组 $A$，记 $\bar A = \partial L / \partial A$。

**按列切。** 设备 $k$ 上有 $W$ 的第 $k$ 块列 $W_k$（形状为 `(d_in, d_out_k)`），以及一份完整的 $X$。

$`\displaystyle Y_k = X W_k \quad (B \times d_{out,k}), \qquad Y = \mathrm{all\_gather}_{\mathrm{axis}=1}(Y_0, \dots, Y_{n-1}).`$

算出 $Y_k$ 本身不需要通信。只有需要每个设备上都有完整的 $Y$ 时，才要做这次拼接。在本地把给定的 $\bar Y$ 切出 $\bar Y_k$（设备 $k$ 的那些列），再对 $Y_k = X W_k$ 用乘积法则：

$`\displaystyle \bar W_k = X^\top \bar Y_k \quad \text{（本地）}, \qquad \bar X = \sum_k \bar Y_k W_k^\top = \mathrm{all\_reduce}\bigl(\bar Y_k W_k^\top\bigr).`$

每个设备的本地乘积都用到了 $X$，所以 $X$ 的梯度是跨设备的求和，也就是一次 all-reduce。

**按行切。** 设备 $k$ 上有 $W$ 的第 $k$ 块行 $W_k$（形状为 `(d_in_k, d_out)`），以及 $X$ 中对应的那块列 $X_k$（形状为 `(B, d_in_k)`）。

$`\displaystyle Y_k = X_k W_k \quad \text{（部分和，形状 } B \times d_{out}\text{）}, \qquad Y = \sum_k Y_k = \mathrm{all\_reduce}(Y_0, \dots, Y_{n-1}).`$

这里 $Y_k$ 的形状已经对了，但它只是结果的一部分，所以前向传播本身就需要一次 all-reduce。给定完整的 $\bar Y$（做完这次归约之后，它在每个设备上都相同）：

$$\bar W_k = X_k^\top \bar Y \quad \text{（本地）}, \qquad \bar X_k = \bar Y W_k^\top \quad \text{（本地；设备 } k\text{ 自己那块 } \bar X\text{）}.$$

两个梯度都是本地的：$`X_k`$ 和 $W_k$ 都只有一个设备用到，所以不需要合并。

### Part 2

```python
import numpy as np


def all_gather(shards: list, axis: int) -> list:
    """shards[k]: device k's piece of the full array along `axis`. Returns, for every device, the
    same fully assembled array."""
    full = np.concatenate(shards, axis=axis)  # n x (..., d_k, ...) => (..., sum(d_k), ...)
    return [full for _ in shards]


def all_reduce(shards: list) -> list:
    """shards[k]: device k's partial sum, all the same shape. Returns, for every device, the same
    elementwise sum across all the shards."""
    total = sum(shards)  # n x (...) => (...), given only a gather, this is a gather on a fresh axis plus a local sum
    return [total for _ in shards]


def column_parallel_forward(X, W_shards: list) -> list:
    """X: (B, d_in), a full copy on every device. W_shards[k]: (d_in, d_out_k).
    Returns Y_shards[k]: (B, d_out_k), device k's own shard of Y (not gathered)."""
    # we compute Y_k = X @ W_k on each device
    # warning: X is replicated, so there is no communication here
    return [X @ W_k for W_k in W_shards]  # (B, d_in) @ (d_in, d_out_k) => (B, d_out_k)


def column_parallel_backward(X, W_shards: list, dY_shards: list) -> tuple:
    """dY_shards[k]: (B, d_out_k), dL/dY restricted to device k's columns.
    Returns (dW_shards, dX_shards)."""
    # Y_k = X @ W_k, so dW_k = X^T @ dY_k (local)
    # and dX = sum_k dY_k @ W_k^T, because X feeds every device's product
    dW_shards = [X.T @ dY_k for dY_k in dY_shards]  # (d_in, B) @ (B, d_out_k) => (d_in, d_out_k)
    dX_partial = [dY_k @ W_k.T for dY_k, W_k in zip(dY_shards, W_shards)]  # (B, d_out_k) @ (d_out_k, d_in) => (B, d_in)
    return dW_shards, all_reduce(dX_partial)  # warning: sum over devices


def row_parallel_forward(X_shards: list, W_shards: list) -> list:
    """X_shards[k]: (B, d_in_k). W_shards[k]: (d_in_k, d_out).
    Returns Y_shards[k]: (B, d_out), the full Y, identical on every device."""
    # Y = X @ W = sum_k X_k @ W_k, each device holds one term of the sum
    Y_partial = [X_k @ W_k for X_k, W_k in zip(X_shards, W_shards)]  # (B, d_in_k) @ (d_in_k, d_out) => (B, d_out)
    return all_reduce(Y_partial)  # warning: the forward pass itself needs a reduction


def row_parallel_backward(X_shards: list, W_shards: list, dY) -> tuple:
    """dY: (B, d_out), identical on every device. Returns (dW_shards, dX_shards)."""
    # X_k and W_k are used by device k only, so both gradients are local
    dW_shards = [X_k.T @ dY for X_k in X_shards]  # (d_in_k, B) @ (B, d_out) => (d_in_k, d_out)
    dX_shards = [dY @ W_k.T for W_k in W_shards]  # (B, d_out) @ (d_out, d_in_k) => (B, d_in_k)
    return dW_shards, dX_shards
```

切分用的是 `np.array_split(A, n, axis=...)`，遇到不能被 $n$ 整除的大小，它会分得尽量均匀（`d_out = 7`、$`n = 3`$ 时宽度是 $3, 2, 2$）。按行切时，用同样的 $n$ 沿 $X$ 的特征轴调用它，就能保证 $X_k$ 和 $W_k$ 的 `d_in_k` 一致。末尾的验证代码在 `float64` 下，把两种切分方式都与不分片的参考实现、`torch.autograd` 做了对照，切分均匀和不均匀的情形都包括在内。

### Part 3

这就是 Part 1 的按列切，只是输入换成了向量：设备 $k$ 计算 $y_k = W_k v$，再用 `all_gather` 拼出 $y$。反向传播里 $\bar W_k = \bar y_k v^\top$ 是本地的，而 $\bar v = \sum_k W_k^\top \bar y_k$ 是跨设备的求和，Part 1 用 `all_reduce` 算这个和。只有 `all_gather` 时，先把各设备的部分向量 $W_k^\top \bar y_k$（长度都是 $d$）按设备顺序拼成一个长度为 $n d$ 的向量，再用 `.reshape(n, d).sum(axis=0)` 把它们加起来。第二层用这个求和算出 $\bar h$，第一层用它算出 $\bar x$；前向传播每层需要一次拼接。

下表各行按 bug 暴露的先后排列：修好上面各行指出的 bug 之后，`check_gradients()` 打印的就是这一行的输出。

| 已修好 | `check_gradients()` 的输出 | 指向 |
| --- | --- | --- |
| 无 | `ValueError: matmul: ... (size 3 is different from 2)`，在 `backward` 里的 `dh_partials` 处抛出 | `dy` 切出的块大小不对 |
| bug 1 | `ValueError: operands could not be broadcast together with shapes (10,3) (6,5)`，在比较 `dW1` 的地方抛出 | 计算 `dW1` 的外积把两个操作数写反了 |
| bug 1–2 | `y` 精确；`dW1` 0.50，`dW2` 3.52，`dx` 21.6 | `dy` 是对的，`dW2` 却错了：问题在 `dW2` 自己那一行 |
| bug 1–3 | `y`、`dW2` 精确；`dW1` 0.50，`dx` 21.6 | `dW1` 和 `dx` 共同依赖的量：ReLU 的导数 |
| bug 1–4 | `y`、`dW1`、`dW2` 精确；`dx` 20.6 | 只有 `dx` 错了：最后那次求和 |
| 全部 5 个 | 四项误差都低于 `1e-12` | — |

**`dy` 的分块大小不对。** `rows(n_rows, k)` 是设备 $k$ 在 `n_rows` 行里分到的那一块。第二层要切的是 `D_OUT` 行，这里的切片却照搬了第一层的 `D_HIDDEN`：$`N = 2`$ 时，设备 0 拿到 `dy[0:3]` 这三个元素，而 `W2_0` 只有两行，所以 `W2_k.T @ dy_k` 因维度不匹配而报错。

**外积转置了。** 对 $y = W v$ 有 $\bar W = \bar y v^\top$，并且梯度的形状和对应参数的形状相同：`np.outer(dz1_k, x)` 的形状是 `(D_HIDDEN // N, D_IN)`，正是 `W1_k` 的形状。有 bug 的 `np.outer(x, dz1_k)` 是它的转置，形状为 `(D_IN, D_HIDDEN // N)`。两块这样的结果沿 axis 0 拼接后形状是 `(10, 3)`，而参考结果是 `(6, 5)`，所以直到 `check_gradients` 把两者相减时才报错。

**`dW2` 用了预激活值。** $W_2$ 乘的是 $h = \max(z_1, 0)$，所以 $\bar W_{2,k} = \bar y_k h^\top$。前向传播拼出了 `z1`，所以它就在作用域里，而且 `np.outer(dy_k, z1)` 的形状也是对的：错的恰好是 $z_1 < 0$、$`h = 0`$ 的那些列。没有别的地方读 `dW2_shards`，所以 `y`、`dW1` 和 `dx` 仍然精确。

**ReLU 的导数写成了 ReLU 本身。** $\bar z_1 = \bar h \odot \mathrm{ReLU}'(z_1)$，其中 $z > 0$ 时 $\mathrm{ReLU}'(z) = 1$，否则为 $0$。`np.maximum(z1, 0)` 在导数为零的地方也是零，但在导数为一的地方等于 $z_1$，所以它会缩放梯度，而不是让梯度原样通过。`dW1` 和 `dx` 都由 `dz1` 算出，所以两者都错，而 `y` 和 `dW2` 不依赖 `dz1`。

**设备轴不在最前面。** 拼接后的部分向量按设备依次排列：`[partial_0, partial_1]`，所以正确的视图是 `(N, D_IN)`，并对 axis 0 求和。`reshape(D_IN, N)` 的元素个数相同，所以不会报错，但它把扁平向量里相邻的元素配成一对，对 axis 1 求和加起来的正是这些相邻元素。第二层用的是正确的视图，所以第一层里照着它写的那一行很容易被看漏。没有别的地方读 `dx`，所以 `dx` 是唯一出错的输出。

```python
def backward(x, W1_shards, W2_shards, z1, h, dy):
    # layer 2: y_k = W2_k @ h, so dW2_k = outer(dy_k, h) is local and dh = sum_k W2_k^T @ dy_k
    dy_shards = [dy[rows(D_OUT, k)] for k in range(N)]  # bug 1 fix: layer 2 splits D_OUT rows
    dW2_shards = [np.outer(dy_k, h) for dy_k in dy_shards]  # bug 3 fix: h, not z1; (D_OUT // N, D_HIDDEN)
    dh_partials = [W2_k.T @ dy_k for W2_k, dy_k in zip(W2_shards, dy_shards)]  # N x (D_HIDDEN,)
    dh = all_gather(dh_partials, axis=0)[0].reshape(N, D_HIDDEN).sum(axis=0)  # (N * D_HIDDEN,) => (N, D_HIDDEN) => (D_HIDDEN,)
    # layer 1: the same through the ReLU, z1 = W1 @ x
    dz1 = dh * (z1 > 0)  # bug 4 fix: ReLU'(z) is 1 for z > 0 and 0 otherwise, not ReLU(z)
    dz1_shards = [dz1[rows(D_HIDDEN, k)] for k in range(N)]  # N x (D_HIDDEN // N,)
    dW1_shards = [np.outer(dz1_k, x) for dz1_k in dz1_shards]  # bug 2 fix: (D_HIDDEN // N, D_IN) like W1_k
    dx_partials = [W1_k.T @ dz1_k for W1_k, dz1_k in zip(W1_shards, dz1_shards)]  # N x (D_IN,)
    dx = all_gather(dx_partials, axis=0)[0].reshape(N, D_IN).sum(axis=0)  # bug 5 fix: device axis first; (N * D_IN,) => (N, D_IN) => (D_IN,)
    return dW1_shards, dW2_shards, dx
```

### 追问

- 如果第一层按输出行切、第二层按输入列切（正是 Part 1 的那两种切法），第一层的输出本来就是第二层需要的切法：两层之间不需要拼接，前向传播只要一次归约，而不是两次拼接。
- 用 `all_gather` 求和时，每个设备要接收 $(n-1)d$ 个数，而环形 `all_reduce` 大约只传 $2(n-1)d/n$ 个，所以通信量大约是后者的 $n/2$ 倍。
- 偏置 $b$ 和 $W$ 一样按输出行切分，它的梯度 $\bar b_k = \bar y_k$ 是本地的。
- 这份代码先拼出 $z_1$，再在每个设备上做 ReLU，所以换成非逐元素的激活函数（比如沿 `D_HIDDEN` 做 softmax）也不用改；如果先在本地做 ReLU 再拼出 $h$，就不行了。

<details>
<summary>验证代码（可运行）</summary>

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
