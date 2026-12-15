# NumPy 1-NN 写成一层 Wx+b

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程（含数学推导）· NumPy | ★★★★☆ | 中等 | MLE · RE | numpy, vectorization, broadcasting, linear-algebra | 2 个部分 / 60 分钟 |
<!-- meta:end -->

## 题目

`X_train` 是形状为 `(n, d)` 的浮点数组，$`n \ge 1`$。它的各行 $x_0, \dots, x_{n-1} \in \mathbb{R}^d$ 是训练点。`y_train` 是形状为 `(n,)` 的整数数组，`y_train[i]` 是 $x_i$ 的类别标签，取值是整数 $0, 1, \dots, c - 1$ 中的一个。`X_query` 是形状为 `(m, d)` 的浮点数组，它的各行 $q_0, \dots, q_{m-1}$ 是待分类的查询点。

*1-最近邻分类*（1-nearest-neighbour classification，1-NN）给查询点 $q$ 赋予离它最近的训练点的标签。远近用*平方欧氏距离*（squared Euclidean distance）衡量：

```math
\lVert q - x_i \rVert^2 = \sum_{k=0}^{d-1} (q_k - x_{ik})^2 ,
```

有多个训练点同样近时，取下标最小的那个：

```math
\mathrm{nn}(q) = \text{满足 } \lVert q - x_i \rVert^2 = \min_k \lVert q - x_k \rVert^2 \text{ 的最小下标 } i .
```

$q$ 的预测标签是 `y_train[nn(q)]`。Part 1(b) 会把平方欧氏距离换成另一种距离，并列处理规则（tie-breaking）与预测标签的定义保持不变。全题均取 $1 \le n, m \le 2000$、$`1 \le d \le 50`$。下面两个部分只能用 NumPy 实现，不能调用 `scipy.spatial`、`sklearn` 或其他外部的距离计算或机器学习库。

<details>
<summary>English Original</summary>

`X_train` is a float array of shape `(n, d)` with $n \ge 1$. Its rows $x_0, \dots, x_{n-1} \in \mathbb{R}^d$
are the training points. `y_train` is an integer array of shape `(n,)`, and `y_train[i]` is the class
label of $x_i$, one of the integers $0, 1, \dots, c - 1$. `X_query` is a float array of shape `(m, d)`
whose rows $q_0, \dots, q_{m-1}$ are the points to classify.

*1-nearest-neighbour (1-NN) classification* gives a query $q$ the label of the training point closest
to it. Closeness is measured by the *squared Euclidean distance*

$$\lVert q - x_i \rVert^2 = \sum\_{k=0}^{d-1} (q_k - x\_{ik})^2 ,$$

and when several training points are equally close, the one with the smallest index wins:

$$\mathrm{nn}(q) = \text{the smallest } i \text{ such that } \lVert q - x_i \rVert^2 = \min_k \lVert q - x_k \rVert^2 .$$

The predicted label of $q$ is `y_train[nn(q)]`. Part 1(b) replaces the squared Euclidean distance by
another distance and keeps the rule for ties and the label. Take $1 \le n, m \le 2000$ and
$1 \le d \le 50$ throughout. Implement the following two parts using NumPy only, without calling `scipy.spatial`,
`sklearn`, or any other external distance or machine-learning library.

</details>

### Part 1 —— 不用 Python 循环的 1-NN

**(a)** 返回全部 $m$ 个查询点的预测标签，形状为 `(m,)`。代码不能在 Python 层面遍历训练点、查询点或坐标：禁止使用 `for`、`while`、推导式、`map` 或 `np.vectorize`。每一步都必须是对整个数组的向量化运算，并说明每个中间数组的形状。

```py
def predict_1nn(X_train: np.ndarray, y_train: np.ndarray, X_query: np.ndarray) -> np.ndarray:
    """Shapes: X_train (n, d) float, y_train (n,) int, X_query (m, d) float.
    Returns the predicted labels, shape (m,)."""
```

例如 $`n = 4`$、$`d = 2`$、$`m = 3`$ 时：

```text
X_train = [[0, 0],        y_train = [2, 0, 0, 1]        X_query = [[1, 0],
           [2, 0],                                                 [2, 1],
           [0, 2],                                                 [2, 3]]
           [3, 3]]
```

| 查询点 | 到 $x_0$ 的平方距离 | 到 $x_1$ | 到 $x_2$ | 到 $x_3$ | $\mathrm{nn}(q)$ | 预测标签 |
| --- | --- | --- | --- | --- | --- | --- |
| $q_0 = (1, 0)$ | 1 | 1 | 5 | 13 | 0（下标 0 与 1 并列） | `y_train[0]` = 2 |
| $q_1 = (2, 1)$ | 5 | 1 | 5 | 5 | 1 | `y_train[1]` = 0 |
| $q_2 = (2, 3)$ | 13 | 9 | 5 | 1 | 3 | `y_train[3]` = 1 |

函数返回 `[2, 0, 1]`。

**(b)** 用 *L1 距离*（L1 distance）代替平方欧氏距离。L1 距离也叫曼哈顿距离（Manhattan distance）或出租车距离（taxicab distance）：

```math
\lVert q - x_i \rVert_1 = \sum_{k=0}^{d-1} \lvert q_k - x_{ik} \rvert .
```

循环限制与 (a) 相同，只有一处例外：允许用一个 `for` 循环依次遍历查询点的连续分块（每块 `block` 行），且任何中间数组的元素总数都不能超过 `block * n * d`。函数返回形状为 `(m,)` 的预测标签，并说明为什么 (a) 的方法在这里不适用。

```py
def predict_1nn_l1(X_train: np.ndarray, y_train: np.ndarray, X_query: np.ndarray,
                   block: int = 64) -> np.ndarray:
    """Shapes: X_train (n, d) float, y_train (n,) int, X_query (m, d) float.
    Returns the predicted labels, shape (m,). The queries are processed `block` rows at a time."""
```

例如，`X_train` 和 `y_train` 与 (a) 相同，换成另外三个查询点：

| 查询点 | 到 $x_0$ 的 L1 距离 | 到 $x_1$ | 到 $x_2$ | 到 $x_3$ | 最近的下标 | 预测标签 |
| --- | --- | --- | --- | --- | --- | --- |
| $q_0 = (2, 2)$ | 4 | 2 | 2 | 2 | 1（下标 1、2、3 并列） | `y_train[1]` = 0 |
| $q_1 = (0, 1)$ | 1 | 3 | 1 | 5 | 0（下标 0 与 2 并列） | `y_train[0]` = 2 |
| $q_2 = (4, 2)$ | 6 | 4 | 4 | 2 | 3 | `y_train[3]` = 1 |

函数返回 `[0, 2, 1]`。如果用平方欧氏距离，$`q_0`$ 会选到下标为 3 的训练点，得到标签 1。

<details>
<summary>English Original</summary>

**(a)** Return the predicted labels of all $m$ queries. The code must not iterate in Python over training
points, queries or coordinates: no `for` or `while`, no comprehension, no `map`, no `np.vectorize`.
Every step is an operation on whole arrays. State the shape of every intermediate array.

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

$$\lVert q - x_i \rVert_1 = \sum\_{k=0}^{d-1} \lvert q_k - x\_{ik} \rvert .$$

The rule for the loops is that of (a), with one exception: a single `for` over consecutive blocks of
`block` queries is allowed, and no array may have more than `block * n * d` entries. State why the
method of (a) does not apply.

Example with `X_train` and `y_train` of (a) and three other queries:

| query | L1 distance to $x_0$ | to $x_1$ | to $x_2$ | to $x_3$ | nearest index | predicted label |
| --- | --- | --- | --- | --- | --- | --- |
| $q_0 = (2, 2)$ | 4 | 2 | 2 | 2 | 1 (tie between 1, 2 and 3) | `y_train[1]` = 0 |
| $q_1 = (0, 1)$ | 1 | 3 | 1 | 5 | 0 (tie between 0 and 2) | `y_train[0]` = 2 |
| $q_2 = (4, 2)$ | 6 | 4 | 4 | 2 | 3 | `y_train[3]` = 1 |

The function returns `[0, 2, 1]`. The squared Euclidean distance would send $q_0$ to the training point
with index 3 and give the label 1.

</details>

### Part 2 —— 同样的预测写成一层仿射变换加激活函数

*仿射层*（affine layer）也叫全连接层或线性层，在 PyTorch 里是 `torch.nn.Linear`。它把输入向量 $x \in \mathbb{R}^d$ 映射为 $Wx + b$。*权重矩阵*（weight matrix） $W$ 和*偏置向量*（bias vector） $b$ 都与 $x$ 无关。*激活函数*（activation function）是作用在一层输出上的固定非线性函数。这里用的是 *softmax*，它把 $z \in \mathbb{R}^n$ 映射为由 $n$ 个概率组成的向量：

```math
\mathrm{softmax}(z)_i = \frac{e^{z_i}}{\sum_{k} e^{z_k}} .
```

这一部分的网络让查询点先经过一个有 $n$ 个输出的仿射层，再经过 softmax，然后取概率最大的下标，最后用这个下标到 `y_train` 里取标签。概率最大的下标不止一个时取最小的那个，这也正是 `np.argmax` 的返回值。

**(a)** 把单个查询点 $q \in \mathbb{R}^d$ 写成列向量。找出 $W_1 \in \mathbb{R}^{n \times d}$ 和 $b_1 \in \mathbb{R}^n$，它们只由训练集算出，并且对任意 $q$ 都有

```math
\arg\max_i \mathrm{softmax}(W_1 q + b_1)_i = \mathrm{nn}(q) ,
```

并列处理规则（tie-breaking）也要一致。证明这个等式。

**(b)** 对整批查询点 `X_query`（每行是一个查询点）实现前向传播：先算 `logits = X_query @ W + b`，其中 `W` 的形状是 `(d, n)`，`b` 的形状是 `(n,)`；再对每一行做 softmax。`X_query` 只能出现在这一个表达式里。说明 `W` 和 `b` 怎样由 $W_1$ 和 $`b_1`$ 得到。

- `affine_layer(X_train)` 由形状为 `(n, d)` 的 `X_train` 构造这一层，返回形状为 `(d, n)` 的 `W` 和形状为 `(n,)` 的 `b`。
- `predict_1nn_affine(X_train, y_train, X_query)` 做前向传播，返回 `(probs, labels)`：`probs[j] = softmax(logits[j])`，形状为 `(m, n)`；`labels[j] = y_train[argmax(logits[j])]`，形状为 `(m,)`，也就是概率最大的下标。对任何输入，`labels` 都必须与 `predict_1nn` 的输出相同。

```py
def affine_layer(X_train: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
    """Builds the layer from X_train of shape (n, d). Returns W of shape (d, n) and b of shape (n,)."""

def predict_1nn_affine(X_train: np.ndarray, y_train: np.ndarray,
                       X_query: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
    """Forward pass. Returns (probs, labels): probs[j] = softmax(logits[j]), shape (m, n),
    and labels[j] = y_train[argmax(logits[j])], shape (m,): the index of the largest probability."""
```

对 Part 1 的数据，`probs` 的形状是 `(3, 4)`，每一行之和为 1，`labels` 仍然是 `[2, 0, 1]`。

<details>
<summary>English Original</summary>

An *affine layer* (also called a fully connected or linear layer, `torch.nn.Linear` in PyTorch) maps an
input vector $x \in \mathbb{R}^d$ to $Wx + b$. The *weight matrix* $W$ and the *bias vector* $b$ do not
depend on $x$. An *activation function* is a fixed non-linear function applied to the output of a
layer. Here it is the *softmax*, which maps $z \in \mathbb{R}^n$ to a vector of $n$ probabilities:

$$\mathrm{softmax}(z)\_i = \frac{e^{z_i}}{\sum_k e^{z_k}} .$$

The network of this part sends a query through one affine layer with $n$ outputs, applies the softmax,
takes the index of the largest probability (the smallest such index if there are several, which is
what `np.argmax` returns) and looks this index up in `y_train`.

**(a)** For a single query $q \in \mathbb{R}^d$ written as a column vector, find
$W_1 \in \mathbb{R}^{n \times d}$ and $b_1 \in \mathbb{R}^n$, computed from the training set alone, such
that for every $q$

$$\arg\max_i \mathrm{softmax}(W_1 q + b_1)\_i = \mathrm{nn}(q) ,$$

including the rule for ties. Prove the equality.

**(b)** Implement the forward pass for the whole batch `X_query`, whose rows are the queries:
`logits = X_query @ W + b` with `W` of shape `(d, n)` and `b` of shape `(n,)`, followed by the softmax
of each row. `X_query` may be used in this one expression only. Say how `W` and `b` are obtained from
$W_1$ and $b_1$.

For the data of Part 1, `probs` has shape `(3, 4)`, each of its rows sums to 1, and `labels` is again
`[2, 0, 1]`. For every input, `labels` must equal the output of `predict_1nn`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前先和面试官确认几件事：

- 查询点是一个一个给，还是作为一批 `(m, d)` 一次给出。
- “不用循环”是否也排除推导式和 `np.vectorize`（这里按排除处理）。
- 使用哪种距离度量，以及并列处理规则（tie-breaking）。
- Part 2 的层是要写成作用于列向量的 $W_1 q + b_1$，还是作用于一批行向量的 `X_query @ W + b`。

<details>
<summary>English Original</summary>

Confirm with the interviewer before coding: whether the queries come one at a time or as an `(m, d)`
batch; whether "no loops" also excludes comprehensions and `np.vectorize` (assumed here); the distance
and the rule for ties; and in Part 2 whether the layer is wanted for a column vector, $W_1 q + b_1$, or
for a batch of rows, `X_query @ W + b`.

</details>

### Part 1

**(a) 思路**：最直接的无循环写法是用广播（broadcasting）相减：`X_query[:, None, :] - X_train[None, :, :]`，然后平方，再沿最后一个轴求和。这样做结果正确，但要分配一个 `(m, n, d)` 的数组，每个查询点、每个训练点、每个坐标各占一个差值。把平方展开就能避免它，因为展开式里同时涉及两个点的只有它们的内积这一项：

$$\lVert q - x \rVert^2 = (q - x)^\top (q - x) = \lVert q \rVert^2 - 2 q^\top x + \lVert x \rVert^2 .$$

**所有点对只需一次矩阵乘法**：记 $Q$ = `X_query`、$`X`$ = `X_train`，所有点对的内积正是 $`Q X^\top`$ 的各个元素，所以 $`m \times n`$ 的平方距离矩阵在 $(j, i)$ 处的元素是

$`\displaystyle D_{ji} = \lVert q_j \rVert^2 + \lVert x_i \rVert^2 - 2 (Q X^\top)_{ji} .`$

**形状**：平方范数每个点只算一次：`query_sq` 的形状是 `(m,)`，`train_sq` 的形状是 `(n,)`。在 `dist_sq` 里，`query_sq[:, None]` 的形状是 `(m, 1)`，把 $`\lVert q_j \rVert^2`$ 加到第 $`j`$ 行的每个元素上；`train_sq[None, :]` 的形状是 `(1, n)`，把 $`\lVert x_i \rVert^2`$ 加到第 $`i`$ 列的每个元素上；广播之后两者都变成 `(m, n)`，与 `X_query @ X_train.T` 的形状相同。如果漏掉 `[:, None]`，$`m \ne n`$ 时相加直接报错；$`m = n`$ 时则不会报错，却把 $`\lVert q_j \rVert^2`$ 加到了第 $`j`$ 列而不是第 $`j`$ 行。

**并列与标签**：`np.argmin` 在每一行返回最小值第一次出现的下标，这正是题目的并列处理规则：同样近的点里取下标最小的。然后 `y_train[nearest_idx]` 把下标换成标签。题目的例子里，`dist_sq` 的各行就是题目表格中的各行：

```text
train_sq              (4,)    [0, 4, 4, 18]
query_sq              (3,)    [1, 5, 13]
X_query @ X_train.T   (3, 4)  [[0, 2, 0, 3], [0, 4, 2, 9], [0, 4, 6, 15]]
dist_sq               (3, 4)  [[1, 1, 5, 13], [5, 1, 5, 5], [13, 9, 5, 1]]
nearest_idx           (3,)    [0, 1, 3]    第 0 行的最小值出现在下标 0 和 1，argmin 取 0
y_train[nearest_idx]  (3,)    [2, 0, 1]
```

**开销**：矩阵乘法需要 $O(mnd)$ 时间；范数、广播相加和 argmin 只多出 $`O((m + n) d + mn)`$。额外内存是 `dist_sq` 占用的 $O(mn)$。平方根是增函数，所以欧氏距离和平方距离的 argmin 相同，根本不需要算出欧氏距离本身。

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

**(b) 为什么 (a) 的方法不适用**：L1 距离无法像平方欧氏距离那样展开。平方欧氏距离按坐标展开得到 $(q_k - x_k)^2 = q_k^2 - 2 q_k x_k + x_k^2$，可拆为只含 $q$ 的项、只含 $x$ 的项和乘积项；各坐标的乘积项加起来就是内积 $q^\top x$，所有点对只需一次矩阵乘法。而 $`\lvert q_k - x_k \rvert`$ 没有这样的拆分，没有矩阵乘法可以代劳，每对点的 $d$ 个坐标差值都必须显式算出来。

**直接广播**：用广播 `X_query[:, None, :] - X_train[None, :, :]` 得到形状为 `(m, n, d)` 的数组，再取 `np.abs` 并沿最后一个轴求和，就得到 `(m, n)` 的距离矩阵。时间仍是 $O(mnd)$，但做的是逐元素运算而不是矩阵乘法，同等规模下比 (a) 慢得多。真正的限制在于内存：`float64` 需要 $8mnd$ 字节，在 $`m = n = 2000`$、$`d = 50`$ 时高达 1.6 GB。

**按查询分块**：`X_query` 的各行互不相关，所以循环每次只送入 `block` 行：`diff` 的形状是 `(block, n, d)`，`dist_l1` 的形状是 `(block, n)`，每一行的 `np.argmin` 同样取第一个最小值，填进 `nearest_idx[start:end]`。峰值内存降到 $8 \cdot \text{block} \cdot nd$ 字节，`block = 64` 时约 51 MB，前提是同一时刻不会有第二个这么大的数组：`np.abs(diff, out=diff)` 把绝对值直接写回 `diff`，不另开新数组；`del diff` 在每轮结束时释放这一块，否则下一轮计算新的差值时，名字 `diff` 仍然占着上一块。取 `block = 2` 时，题目的例子分两块运行，第二块更短，因为切片到 `X_query` 的末尾就停了：

```text
start = 0, end = 2   diff (2, 4, 2)   dist_l1 [[4, 2, 2, 2], [1, 3, 1, 5]]   →  nearest_idx[0:2] = [1, 0]
start = 2, end = 4   diff (1, 4, 2)   dist_l1 [[6, 4, 4, 2]]                 →  nearest_idx[2:4] = [3]
y_train[nearest_idx] = y_train[[1, 0, 3]] = [0, 2, 1]
```

**对坐标循环**：如果改为对 $d$ 个坐标循环，每次把 `np.abs(X_query[:, k, None] - X_train[None, :, k])` 累加到 `(m, n)` 数组上，只需 $O(mn)$ 内存，但这是对坐标的 Python 循环，题目不允许。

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

<details>
<summary>English Original</summary>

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

</details>

### Part 2

**(a) 去掉平移项**：固定一个查询点 $q$，看 $D$ 中它对应的那一行。$`\lVert q \rVert^2`$ 这一项对所有 $i$ 都相同。它只是把整行平移一个常数，所以既不改变最小值的下标，也不改变哪些元素并列。去掉这一项，再取相反数：

$$z_i = 2 x_i^\top q - \lVert x_i \rVert^2 = \lVert q \rVert^2 - \lVert q - x_i \rVert^2 .$$

**这一层**：它是 $q$ 的仿射函数，也就是 $z = W_1 q + b_1$，其中

$`\displaystyle W_1 = 2X \in \mathbb{R}^{n \times d} \quad (\text{第 } i \text{ 行是 } 2 x_i^\top), \qquad (b_1)_i = -\lVert x_i \rVert^2 ,`$

两者都只依赖训练集。被去掉的那一项是 $q$ 的二次函数，任何仿射层都算不出它。之所以用不着它，只是因为 argmax 不受平移的影响。

**并列**：$`z_i`$ 等于同一个常数 $`\lVert q \rVert^2`$ 减去到 $`x_i`$ 的平方距离，所以 $z$ 取最大值的下标恰好就是距离取最小值的下标。argmax 和 $\mathrm{nn}$ 都在这些下标里取最小的那个，所以 $`\arg\max_i z_i = \mathrm{nn}(q)`$，并列时也是如此。

**softmax 不改变 argmax**：所有 $`p_i = \mathrm{softmax}(z)_i`$ 共用同一个正的分母，而 $t \mapsto e^t$ 严格递增，所以 $p_i > p_k$ 当且仅当 $z_i > z_k$，$`p_i = p_k`$ 当且仅当 $z_i = z_k$。大小顺序和并列关系都保持不变，证明完毕。不过在浮点运算里，softmax 仍可能把两个不同的 logits 舍入成同一个概率：`softmax([[-1e-17, 0.]])` 是 `[[0.5, 0.5]]`，它的 argmax 是 0，而较大的 logit 在下标 1。所以代码对 logits 取 argmax，它和精确运算下概率最大的下标是同一个。

对 Part 1 的数据和查询点 $q_1 = (2, 1)$，有 $\lVert q_1 \rVert^2 = 5$，并且

$`\displaystyle W_1 = \begin{pmatrix} 0 & 0 \\ 4 & 0 \\ 0 & 4 \\ 6 & 6 \end{pmatrix},\quad b_1 = \begin{pmatrix} 0 \\ -4 \\ -4 \\ -18 \end{pmatrix},\quad z = W_1 q_1 + b_1 = \begin{pmatrix} 0 \\ 4 \\ 0 \\ 0 \end{pmatrix},\quad 5 - z = \begin{pmatrix} 5 \\ 1 \\ 5 \\ 5 \end{pmatrix}`$

最后一个向量就是 Part 1 表格里 $q_1$ 的那一行。

**其他选法**：$`(W_1, b_1)`$ 并不唯一：对任意 $c > 0$ 和任意 $t$，用 $(cW_1, cb_1 + t\mathbf{1})$ 得到的 argmax 都相同，因为 $`c z_i + t`$ 与 $`z_i`$ 给出的下标顺序一样；$`c`$ 的作用相当于温度的倒数。softmax 不受公共平移的影响，$`e^{z_i + t} / \sum_k e^{z_k + t} = e^{z_i} / \sum_k e^{z_k}`$，所以取 $c = 1$ 时，它同样会消去 $\lVert q \rVert^2$ 这个平移量，这些概率就是高斯核权重：$`p_i = e^{-\lVert q - x_i \rVert^2} / \sum_k e^{-\lVert q - x_k \rVert^2}`$。

**(b) 从列向量到行**：`logits` 的第 $j$ 行是单个查询点公式的转置：$`(W_1 q_j + b_1)^\top = q_j^\top W_1^\top + b_1^\top`$。把 $m$ 行叠起来得到 $Z = Q W_1^\top + \mathbf{1} b_1^\top$，因此 `W = W_1.T = 2 * X_train.T`，形状为 `(d, n)`；`b = b_1`，由广播加到每一行上。`torch.nn.Linear(d, n)` 同时用到了这两种约定：它保存的权重形状是 `(n, d)`，也就是 $W_1$；计算时用的是 `x @ weight.T + bias`。

**`softmax`**：logits 随点的平方范数增长，而 `np.exp` 的自变量到 710 左右就溢出成 `inf`，所以直接套公式时，像 `[1872, 1873]` 这样的 logits 就已经得到 `nan`（`inf / inf`）。softmax 不受公共平移的影响，所以代码先减去每一行最大的 logit：结果不变，每个指数都不超过 0，最大的恰好是 0，所以分母至少是 1。最大值和求和都沿 `axis=-1` 进行，每个查询点各得一个分布，所以同一个函数既能处理形状为 `(n,)` 的单个查询点，也能处理形状为 `(m, n)` 的一批查询点。

**前向传播**：`predict_1nn_affine` 只在 `logits = X_query @ W + b` 里用到 `X_query`，然后做 softmax，再按 `logits` 每一行的 argmax 到 `y_train` 里取标签。对 Part 1 的数据，`logits` 的第 $`j`$ 行等于 $`\lVert q_j \rVert^2`$ 减去 `dist_sq` 的第 $`j`$ 行，第 0 行保留了 $`q_0`$ 在下标 0 和 1 之间的并列：

```text
logits (3, 4)      probs (3, 4)，四舍五入             argmax   标签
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

这一层给每个训练点配一个输出单元，共 $nd + n$ 个参数，没有一个需要训练：网络把训练集存进了权重。

<details>
<summary>English Original</summary>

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

The layer has one output unit per training point and $nd + n$ parameters, none of them trained: the
network stores the training set in its weights.

</details>

### 追问

- **输出每个类别的得分。** 设 `Y` 是形状为 `(n, c)` 的 one-hot 标签矩阵，那么 `probs @ Y` 的形状是 `(m, c)`，相当于第二个线性层。它是全体训练点按上面的核权重做的投票，结果可能与 1-NN 不同（例子见验证代码）。要得到 1-NN 的标签，必须先对训练点取 argmax，再到 `y_train` 里取标签。
- **把 L1 距离写成网络。** Part 1(b) 的方法没有仿射形式，一层仿射加 argmax 表示不了它：让单元 $i$ 胜出的 $q$ 组成的集合是若干半空间的交集，因此是凸集；而 L1 距离下的最近邻区域不一定是凸的。两层就够了：第一层有 $`nd`$ 个隐藏单元，计算 $q_k - x_{ik}$，激活函数取 $\lvert t \rvert$；第二层把每组 $d$ 个单元求和再取负（反例和实现都在验证代码里）。
- **余弦相似度。** 把每个训练点除以它自己的范数，取 $W = \hat{X}^\top$、$`b = 0`$。查询点的范数是它那一行 logits 共有的正因子，不影响 argmax。
- **$`m \times n`$ 放不进内存。** `W` 和 `b` 只算一次，把 `X_query` 按每块 $B$ 行分块送入。各行互不相关，所以结果完全相同，额外内存是 $O(Bn)$。
- **复杂度。** 时间 $O(mnd)$，主要花在矩阵乘法上；额外内存 $O(mn)$，而广播相减的写法需要 $O(mnd)$ 内存。如果 $n$ 非常大，就不再做精确搜索，改用近似最近邻索引，例如 HNSW 或 IVF。

<details>
<summary>English Original</summary>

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

</details>

<details>
<summary>验证代码与追问的代码（可运行）</summary>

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
