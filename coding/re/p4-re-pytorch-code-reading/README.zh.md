# PyTorch 读代码与扩展

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 读代码 · PyTorch | ★☆☆☆☆ | — | RE · MLE | code-reading, pytorch, complexity | 3 个部分 + 附加题 |
<!-- meta:end -->

## 题目

下面的文件训练一个分类器，其标签来自多个标注者，而不是唯一的真实标签。数据与模型设定如下：

- **样本与真实类别**：共有 $N$ 个样本，每个样本是 $\mathbb{R}^D$ 中的特征向量；真实类别取值范围为 $\lbrace 0, \dots, C-1 \rbrace$，训练过程中始终不可见。
- **多标注者观测标签**：共有 $A$ 位标注者，他们的标签存放在形状为 `(N, A)` 的整数张量 `Y` 中——`Y[i, a]` 表示标注者 `a` 给样本 `i` 标注的类别；若标注者 `a` 未标注过样本 `i`，则 `Y[i, a]` 为 `-1`（每个样本至少有 2 个标签）。
- **混淆矩阵**：每位标注者 `a` 都有一个*混淆矩阵*（confusion matrix）$`M_a \in \mathbb{R}^{C \times C}`$——当真实类别为 $c$ 时，标注者 `a` 上报类别 $o$ 的概率为 $M_a[c, o]$，因此 $M_a$ 的每一行之和都为 1。可靠标注者的 $M_a$ 接近单位矩阵，而不可靠标注者的 $M_a$ 每一行都接近均匀分布。
- **模型与损失**：小型分类器 `Net` 将 `X` 映射为形状 `(N, C)` 的类别概率 `p`；各标注者的混淆矩阵则是另一组可学习参数，保存在 `CrowdLayer` 中。训练全程不接触真实类别：对每个观测到的（样本，标注者）对 `(i, a)`，标注者 `a` 上报各类别的预测分布为 `p[i] @ M[a]`，损失取标注者 `a` 实际上报标签的负对数似然。

```python
import time
import torch
import torch.nn as nn
import torch.nn.functional as F

N, D, C, A, H = 400, 10, 4, 5, 24
N_TEST = 200
K_RANGE = (2, 4)                            # each sample gets labeled by 2 or 3 annotators, chosen at random
RELIABILITY = [0.95, 0.8, 0.6, 0.4, 0.15]   # ground-truth diagonal of each annotator's confusion matrix

CENTERS = torch.randn(C, D, generator=torch.Generator().manual_seed(0)) * 2.0   # shared by every call

M_TRUE = torch.zeros(A, C, C)
for a in range(A):
    r = RELIABILITY[a]
    for c in range(C):
        row = torch.full((C,), (1 - r) / (C - 1))
        row[c] = r
        M_TRUE[a, c] = row


def make_data(seed, n=N):
    g = torch.Generator().manual_seed(seed)
    y = torch.randint(0, C, (n,), generator=g)
    X = CENTERS[y] + torch.randn(n, D, generator=g) * 0.8

    Y = torch.full((n, A), -1, dtype=torch.long)
    for i in range(n):
        k = torch.randint(K_RANGE[0], K_RANGE[1], (1,), generator=g).item()
        for a in torch.randperm(A, generator=g)[:k].tolist():
            Y[i, a] = torch.multinomial(M_TRUE[a, y[i]], 1, generator=g).item()
    return X, y, Y


class Net(nn.Module):
    def __init__(self):
        super().__init__()
        self.l1 = nn.Linear(D, H)
        self.l2 = nn.Linear(H, C)

    def forward(self, x):
        return self.l2(F.relu(self.l1(x)))


class CrowdLayer(nn.Module):
    def __init__(self):
        super().__init__()
        self.logits = nn.Parameter(torch.eye(C).unsqueeze(0).repeat(A, 1, 1) * 2.0)

    def forward(self):
        return F.softmax(self.logits, dim=-1)


def nll_loop(p, M, Y):
    # p: class probabilities from the classifier. M: annotator confusion matrices. Y: observed labels.
    total = torch.zeros(())
    for i in range(Y.shape[0]):
        for a in range(Y.shape[1]):
            lab = Y[i, a].item()
            if lab < 0:
                continue
            q = p[i] @ M[a]
            total = total + -torch.log(q[lab] + 1e-8)
    return total


def raw_annotator_accuracy(Y, y):
    # how often each annotator's own label matches the true class, wherever they voted; only
    # computable offline for evaluation, since y is never seen during training
    acc = torch.zeros(A)
    for a in range(A):
        voted = Y[:, a] >= 0
        acc[a] = (Y[voted, a] == y[voted]).float().mean()
    return acc


def run(seed=0, epochs=25, lr=5e-2):
    torch.manual_seed(seed)                 # reseeds Net's and CrowdLayer's weight init too
    X, y, Y = make_data(seed)
    X_test, y_test, _ = make_data(seed + 1000, n=N_TEST)
    net, crowd = Net(), CrowdLayer()
    opt = torch.optim.Adam(list(net.parameters()) + list(crowd.parameters()), lr=lr)
    n_votes = (Y >= 0).sum().item()

    t_start = time.time()
    for ep in range(epochs):
        opt.zero_grad()
        p = F.softmax(net(X), dim=-1)
        M = crowd()
        loss = nll_loop(p, M, Y) / n_votes
        loss.backward()
        opt.step()
        with torch.no_grad():
            train_probs = F.softmax(net(X), dim=-1)          # recomputed for logging, not reused from p
            train_acc = (train_probs.argmax(-1) == y).float().mean().item()
        if ep % 5 == 0 or ep == epochs - 1:
            print(f"epoch {ep:2d}  loss {loss.item():.4f}  train_acc {train_acc:.3f}")
    train_seconds = time.time() - t_start

    with torch.no_grad():
        test_acc = (net(X_test).argmax(-1) == y_test).float().mean().item()
    print(f"test_acc {test_acc:.3f}  ({epochs} epochs, {train_seconds:.1f}s)")
    raw_acc = [round(v, 2) for v in raw_annotator_accuracy(Y, y).tolist()]
    print("raw annotator accuracy vs ground truth:", raw_acc)
    print("ground-truth annotator reliability:     ", RELIABILITY)
    return net, crowd, X, Y


torch.manual_seed(0)
net, crowd, X, Y = run()
```

Part 1 针对上面的代码提问，Part 2 和 Part 3 在这份代码的基础上做扩展和重构。

<details>
<summary>English Original</summary>

The file below trains a classifier whose labels come from several annotators instead of a single ground truth. There are $N$ samples, each a feature vector in $\mathbb{R}^D$; the true class, in $\lbrace 0, \dots, C-1 \rbrace$, is never seen during training. There are $A$ annotators, and their labels are stored in an integer tensor `Y` of shape `(N, A)`: `Y[i, a]` is the class annotator `a` reported for sample `i`, or `-1` if annotator `a` never labeled sample `i` (every sample has at least 2 labels). Each annotator `a` has a *confusion matrix* $M_a \in \mathbb{R}^{C \times C}$: given that the true class is $c$, annotator `a` reports class $o$ with probability $M_a[c, o]$, so row $c$ of $M_a$ sums to 1. A reliable annotator's $M_a$ is close to the identity matrix; an unreliable one's is close to uniform in every row.

A small classifier, `Net`, maps `X` to class probabilities `p` of shape `(N, C)`. The confusion matrices are a second set of learnable parameters, held by `CrowdLayer`. Training never looks at the true class: for every observed pair `(i, a)`, the predicted distribution over what annotator `a` reports is `p[i] @ M[a]`, and the loss is the negative log-likelihood of the label `a` actually reported.

Part 1 asks about the code above. Parts 2 and 3 extend and refactor it.

</details>

### Part 1 —— 读代码：数据流、形状与复杂度

回答下面的问题。文件里定义的常量用 $N, D, C, A, H$ 表示，并用 $P$ 表示 `(Y >= 0).sum()`，也就是观察到的（样本，标注者）对的个数。

1. 从 `X` 一路追踪到 `opt.step()` 更新参数：数据依次经过哪些函数和张量？`y` 有没有参与？如果参与，是从哪一步进来的？
2. `net(X)`、`p = F.softmax(net(X), dim=-1)`、`crowd()` 这三个张量的形状分别是什么？
3. `nll_loop` 里的 `q = p[i] @ M[a]` 是一次矩阵乘法。它的两个操作数分别是什么形状？用 $C$ 表示，这次乘法的时间复杂度是多少，`q` 占多少内存？
4. `net.l1` 和 `net.l2` 里各有一次矩阵乘法。用 $N, D, H, C$ 表示，它们各自的时间复杂度是多少，前向输出各占多少内存？反向传播还需要额外保留哪些张量？
5. `nll_loop` 的总时间复杂度是多少？先用 $N, A, C$ 给出一个宽松的上界，再用 $P$ 给出一个更紧的界。
6. `nll_loop` 本身从不生成大小为 $O(N \cdot A \cdot C)$ 的张量。如果改用 `einsum` 一次性算出所有（样本，标注者）对 $(i, a)$ 的 `p[i] @ M[a]`，然后再用 mask 去掉没有标签的（样本，标注者）对，这个中间张量要占多少内存？这个开销能避免吗？
7. 在一个训练步里，`net` 的前向传播做多少次乘加？`nll_loop` 做多少次？实际运行时哪一个更慢？为什么这两个答案不一致？

<details>
<summary>English Original</summary>

Answer the following, using $N, D, C, A, H$ for the constants the file defines and $P$ for `(Y >= 0).sum()`, the number of observed (sample, annotator) pairs.

1. Trace the data from `X` to the update applied by `opt.step()`: which functions and tensors does it pass through, and at what point, if any, does `y` enter?
2. What are the shapes of `net(X)`, `p = F.softmax(net(X), dim=-1)`, and `crowd()`?
3. Inside `nll_loop`, `q = p[i] @ M[a]` is one matrix product. What are the shapes of its two operands? What is its time complexity, and how much memory does `q` occupy, in terms of $C$?
4. The matrix products inside `net.l1` and `net.l2` — what is the time complexity and forward-output memory of each, in terms of $N, D, H, C$? What extra tensors does the backward pass need to keep around?
5. What is the overall time complexity of `nll_loop`? Give a loose upper bound in terms of $N, A, C$, and a tighter one in terms of $P$.
6. `nll_loop` itself never materializes a tensor of size $O(N \cdot A \cdot C)$. If instead you computed `p[i] @ M[a]` for every $(i, a)$ pair at once with `einsum`, before masking out the missing ones, how much memory would that intermediate tensor use? Can this be avoided?
7. In one training step, how many multiply-adds does the forward pass of `net` do, compared to `nll_loop`? Which of the two actually takes longer to run, and why don't the two answers agree?

</details>

### Part 2 —— 扩展：从学到的混淆矩阵估计标注者可靠度

给 `CrowdLayer` 加一个方法，直接从学到的混淆矩阵估计每位标注者的可靠度；再写一个函数，找出最不可靠的标注者。每位标注者的可靠度定义为该标注者上报真实类别的概率在 $C$ 个类别上的平均值：$`\frac{1}{C}\sum_c M_a[c, c]`$。把 `reliability` 写成普通函数，再用 `CrowdLayer.reliability = reliability` 把它挂到类上。

- `reliability()` 根据 `self.forward()` 给出的混淆矩阵（也就是学到的混淆矩阵）估计可靠度，返回形状为 `(A,)` 的张量 `r`；`r[a]` 是标注者 `a` 的可靠度估计值，取值在 0 到 1 之间。
- `least_reliable(r)` 的参数 `r` 形状为 `(A,)`，返回可靠度估计值最低的标注者的下标，类型是 `int`。

```py
def reliability(self) -> torch.Tensor:
    """Attached as CrowdLayer.reliability. Returns r of shape (A,), r[a] in [0, 1]: the estimated
    reliability of annotator a, computed from self.forward(), the learned confusion matrices."""


def least_reliable(r: torch.Tensor) -> int:
    """r: (A,). Returns the index of the annotator with the lowest estimated reliability."""
```

生成上面的数据时，每位标注者都有固定的真实可靠度，存放在 `RELIABILITY` 里。用它检验 `least_reliable` 找出的标注者是否正确。

<details>
<summary>English Original</summary>

Add a method to `CrowdLayer` that estimates each annotator's reliability directly from its learned confusion matrix, and a function that picks out the least reliable one. An annotator's reliability is the average, over the $C$ classes, of the probability that it reports the true class: $\frac{1}{C}\sum_c M_a[c, c]$. Implement `reliability` as a free function and attach it with `CrowdLayer.reliability = reliability`.

The data above was generated with a fixed ground-truth reliability for every annotator, in `RELIABILITY`; use it to check that `least_reliable` finds the right one.

</details>

### Part 3 —— 重构：把 `nll_loop` 向量化

`nll_loop` 计算损失时，外层用 Python 循环遍历每个样本，内层再用一层循环遍历每个标注者。把它改写成 `nll_vectorized`：不对样本或标注者写任何 Python 循环，而是用索引、`gather`、`einsum` 或批量矩阵乘法（`torch.bmm`）。对任意形状匹配的 `p`、`M`、`Y`，`nll_vectorized` 都要返回与 `nll_loop` 相同的标量（允许浮点误差）。

`nll_vectorized(p, M, Y)` 的参数：`p` 是形状为 `(N, C)` 的类别概率；`M` 是形状为 `(A, C, C)` 的混淆矩阵；`Y` 是形状为 `(N, A)` 的观察到的标签，缺失的位置为 `-1`。

```py
def nll_vectorized(p: torch.Tensor, M: torch.Tensor, Y: torch.Tensor) -> torch.Tensor:
    """p: (N, C) class probabilities. M: (A, C, C) confusion matrices. Y: (N, A) observed labels,
    -1 for missing. Returns the same scalar as nll_loop(p, M, Y)."""
```

<details>
<summary>English Original</summary>

`nll_loop` computes the loss with a Python loop over every sample and, inside it, another loop over every annotator. Rewrite it as `nll_vectorized`, with no Python loop over samples or annotators — indexing, `gather`, `einsum`, or batched matrix multiplication (`torch.bmm`) — returning the same scalar (up to floating-point error) as `nll_loop`, for any `p`, `M`, `Y` of matching shapes.

</details>

### Bonus —— 三个常见算子的复杂度

回答下面三个问题，不需要参考上面的代码。每一问给出结论，并用一句话说明理由。

1. 自注意力（self-attention）：序列长度为 $L$，隐藏维度为 $d$，分成 $h$ 个头，每个头的维度是 $d / h$。一次前向传播的时间复杂度是多少？反向传播所需的内存主要由哪一项决定？
2. 二维卷积层：输入为 $(B, C_{in}, H_{in}, W_{in})$，卷积核 $k \times k$，输出通道数 $C_{out}$，输出的空间尺寸为 $H_{out} \times W_{out}$。一次前向传播的时间复杂度是多少？
3. 批量矩阵乘法 `(B, n, m) @ (B, m, p)`：时间复杂度是多少？输出占多少内存？

<details>
<summary>English Original</summary>

Answer the following without reference to the code above; give the conclusion and a one-line reason for each.

1. Self-attention over a sequence of length $L$ with hidden dimension $d$, split into $h$ heads of dimension $d / h$ each. What is the time complexity of one forward pass? What term dominates the memory needed to run backward through it?
2. A 2D convolution layer: input $(B, C_{in}, H_{in}, W_{in})$, kernel $k \times k$, $C_{out}$ output channels, output spatial size $H_{out} \times W_{out}$. What is the time complexity of one forward pass?
3. Batched matrix multiplication `(B, n, m) @ (B, m, p)`: what is its time complexity, and how much memory does the output occupy?

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

值得和面试官确认一点：标注者的可靠度是像 Part 2 定义的那样，对各类别取平均得到一个标量，还是要按类别分别给出。回答 Part 1 之前，先把 `run` 从头到尾读一遍，记下哪些张量由优化器更新，哪些是常量。

<details>
<summary>English Original</summary>

Worth confirming with the interviewer: whether an annotator's reliability should be a single scalar averaged over classes, as Part 2 defines it, or a full per-class breakdown. Read `run` once, top to bottom, noting which tensors the optimizer updates and which are constants, before answering Part 1.

</details>

### Part 1

1. 一个训练步依次是：
   - `net(X)` 把 `X`（`(N, D)`）映射为 logits（`(N, C)`），`F.softmax(..., dim=-1)` 再把它变成 `p`（`(N, C)`）；
   - `crowd()` 对参数 `crowd.logits` 的每一行做 softmax，得到 `M`（`(A, C, C)`）；
   - `nll_loop(p, M, Y) / n_votes` 把 `p`、`M`、`Y` 合起来算出标量 `loss`，即每个观察到的标签的平均负对数似然（`n_votes` 就是 $`P`$）；
   - `loss.backward()` 把梯度写进 `net` 和 `crowd` 两者的参数，`opt.step()` 再用这些梯度更新参数。

   真实类别 `y` 不出现在这条链上的任何一步。`make_data` 用它和固定的 `M_TRUE` 生成 `X` 和 `Y`；之后它只在记录日志时被读取，即 `train_acc` 和 `raw_annotator_accuracy`；`test_acc` 用的是 `y_test`，也就是另一个测试集的类别。
2. `net(X)`：`(N, C) = (400, 4)`。`p`：形状相同，`(N, C) = (400, 4)`。`crowd()`：`(A, C, C) = (5, 4, 4)`。
3. `p[i]` 的形状是 `(C,)`，`M[a]` 的形状是 `(C, C)`。这是一次 `(m,) @ (m, k)` 的向量-矩阵乘法，这里 $m = k = C$，时间是 $O(C^2)$；结果 `q` 是长度为 $C$ 的向量，占 $O(C)$ 内存。
4. `net.l1`：`(N, D) @ (D, H)`，时间 $O(NDH)$，前向输出 `(N, H)`，内存 $O(NH)$。`net.l2`：`(N, H) @ (H, C)`，时间 $O(NHC)$，输出 `(N, C)`，内存 $O(NC)$。反向传播要保留三个张量：`l1` 的输入 `X`（$`O(ND)`$）；`ReLU` 的输出（$`O(NH)`$），它既是 `l2` 的输入，也决定梯度能否通过 `ReLU`，所以激活前的值本身不用保留；softmax 的输出 `p`（$`O(NC)`$）。它们都与前向激活同阶。
5. 宽松上界是 $O(NAC^2)$：双重循环执行 $N \cdot A$ 次，每次没有 `continue` 的迭代都做一次 $O(C^2)$ 的向量-矩阵乘法。只有 `lab >= 0` 的 $`P`$ 次迭代会执行到乘法，所以更紧的界是 $`O(PC^2)`$，再加上其余 $`N \cdot A - P`$ 次迭代各 $`O(1)`$ 的开销，它们只读出 `lab` 就 `continue`。这里 $N \cdot A = 2000$，$`P = 998`$，两者相差约 2 倍。
6. 一次性算出所有（样本，标注者）对的 `p[i] @ M[a]`（比如用 `einsum('nc,acd->nad', p, M)`），得到的张量形状是 `(N, A, C)`，占 $O(NAC)$ 内存。在这个规模下只有 $2000 \times 4 = 8000$ 个浮点数，不必担心。但它与真正需要的 $O(PC)$ 之比会随 $N \cdot A / P$ 增大：如果标注者的总数远多于每个样本实际收到的标签数，这张网格的大部分位置对应的（样本，标注者）对根本没有标签。这个开销可以避免：在做任何计算之前先选出 $P$ 个有效（样本，标注者）对，Part 3 就是这样做的。
7. `net` 的前向传播约做 $NDH + NHC = 134{,}400$ 次乘加；`nll_loop` 的紧界是 $PC^2 = 998 \times 16 = 15{,}968$，约为前者的 1/8。但实测一个训练步：`net` 的前向传播约 0.4 毫秒，`nll_loop` 算出损失约 34 毫秒，对它做反向传播约 67 毫秒。`nll_loop` 的计算量更少，耗时却比 `net` 多两个数量级。原因是它的 $P$ 次乘法是 $P$ 次各自独立的 Python 级张量调用，每次调用都要付出固定的解释器开销和 autograd 记录开销；而 `net` 的两个线性层只是两次调用同一个批量矩阵乘法 kernel。乘加次数和实际耗时不是一回事。

<details>
<summary>English Original</summary>

1. The training step, in order:
   - `net(X)` maps `X` (`(N, D)`) to logits (`(N, C)`), and `F.softmax(..., dim=-1)` turns them into `p`
     (`(N, C)`);
   - `crowd()` applies a softmax to each row of its parameter `crowd.logits`, giving `M` (`(A, C, C)`);
   - `nll_loop(p, M, Y) / n_votes` combines `p`, `M` and `Y` into the scalar `loss`, the mean negative
     log-likelihood per observed label (`n_votes` is $P$);
   - `loss.backward()` writes gradients into the parameters of both `net` and `crowd`, and `opt.step()` applies
     them.

   `y`, the true class, enters nowhere in this chain. `make_data` uses it, with the fixed `M_TRUE`, to generate
   `X` and `Y`; afterwards it is only read for logging, in `train_acc` and `raw_annotator_accuracy`, while
   `test_acc` uses `y_test`, the classes of a separate test set.
2. `net(X)`: `(N, C) = (400, 4)`. `p`: the same shape, `(N, C) = (400, 4)`. `crowd()`:
   `(A, C, C) = (5, 4, 4)`.
3. `p[i]` has shape `(C,)`, `M[a]` has shape `(C, C)`: a `(m,) @ (m, k)` vector-matrix product with
   $m = k = C$, costing $O(C^2)$ time; the result `q` is a length-$`C`$ vector, $O(C)$ memory.
4. `net.l1`: `(N, D) @ (D, H)`, time $O(NDH)$, forward output `(N, H)`, memory $O(NH)$. `net.l2`:
   `(N, H) @ (H, C)`, time $O(NHC)$, output `(N, C)`, memory $O(NC)$. Backward keeps `l1`'s input (`X`,
   $`O(ND)`$), the `ReLU` output ($O(NH)$; it is `l2`'s input and also gates the `ReLU` gradient, so the
   pre-activation itself is not kept) and the softmax output `p` ($`O(NC)`$): the same order as the forward
   activations.
5. Loose bound $O(NAC^2)$: the double loop runs $N \cdot A$ times, and every iteration that does not
   `continue` does an $O(C^2)$ vector-matrix product. Only the $P$ iterations with `lab >= 0` reach the product,
   so the tighter bound is $O(PC^2)$, plus $O(1)$ for each of the other $N \cdot A - P$ iterations, which only
   read `lab` and `continue`. Here $N \cdot A = 2000$ and $P = 998$, about a factor of 2 apart.
6. Computing `p[i] @ M[a]` for every pair at once, e.g. with `einsum('nc,acd->nad', p, M)`, produces a
   tensor of shape `(N, A, C)`, $O(NAC)$ memory. At this scale that is $2000 \times 4 = 8000$ floats,
   nothing to worry about, but the ratio to the $O(PC)$ actually needed grows with $N \cdot A / P$: with
   many more annotators than any one item receives, most of that grid holds pairs with no label at all.
   It is avoidable — select the $P$ valid pairs before doing any arithmetic, which is what Part 3 does.
7. `net`'s forward does about $NDH + NHC = 134{,}400$ multiply-adds; `nll_loop`'s tight bound is
   $PC^2 = 998 \times 16 = 15{,}968$, about $8\times$ fewer. Measured on one training step, though,
   `net`'s forward takes about 0.4 ms, while `nll_loop` takes about 34 ms to produce the loss and about
   67 ms to run backward through it — `nll_loop` dominates by two orders of magnitude despite doing less
   arithmetic. The reason: its $P$ products are $P$ separate Python-level tensor calls, each paying a
   fixed interpreter and autograd bookkeeping cost, while `net`'s two linear layers are two calls into a
   single batched matrix-multiply kernel. Multiply-add counts and wall-clock time are not the same
   thing.

</details>

### Part 2

**用对角线估计可靠度。** 每位标注者的混淆矩阵都是一个行随机矩阵（row-stochastic matrix），第 $c$ 行表示真实类别为 $c$ 时该标注者上报各类别的概率分布。对角元 $M_a[c, c]$ 就是该标注者把类别 $c$ 标对的概率，因此对对角线取平均即可得到每位标注者的可靠度估计值，整个过程完全不需要查看 `y`。代码里，`M.diagonal(dim1=-2, dim2=-1)` 取出 $`A`$ 个矩阵各自的对角线，形状为 `(A, C)`，`.mean(-1)` 再对类别取平均。`least_reliable` 最后调用 `.item()`，因为约定的返回类型是 `int`，而单独的 `argmin` 返回的是 0 维张量。

```python
def reliability(self) -> torch.Tensor:
    """Attached as CrowdLayer.reliability. Returns r of shape (A,), r[a] in [0, 1]: the estimated
    reliability of annotator a, computed from self.forward(), the learned confusion matrices."""
    # M[a, c, c] is the probability that annotator a reports the true class c, so we average the diagonal
    M = self.forward()  # (A, C, C)
    return M.diagonal(dim1=-2, dim2=-1).mean(-1)  # (A, C, C) => (A, C) => (A,)


CrowdLayer.reliability = reliability  # attach to the CrowdLayer class given in the problem


def least_reliable(r: torch.Tensor) -> int:
    """r: (A,). Returns the index of the annotator with the lowest estimated reliability."""
    return r.argmin().item()  # warning: the contract asks for an int, not a 0-dim tensor
```

**训练好的模型上的结果。** 在题目训练好的 `crowd` 上，`crowd.reliability()` 约为 `[0.94, 0.82, 0.58, 0.31, 0.26]`，与真实值 `RELIABILITY = [0.95, 0.8, 0.6, 0.4, 0.15]` 排序完全一致，`least_reliable` 正确返回 `4`；再换三个随机种子、少训练几轮，结论依然成立。

**后两个估计值为什么靠得更近。** 后两位标注者的估计值（0.31 与 0.26）比真实值（0.4 与 0.15）靠得更近，但仍保持了 `least_reliable` 所需的相对排序。原因有两点：

- **观测标签本身的采样波动**：一部分偏近已经体现在样本里，`run` 打印出这两位标注者的原始准确率本来就是 0.33 和 0.18。
- **只训练了 25 轮**：`CrowdLayer` 将 logits 初始化为单位矩阵的 `2.0` 倍，因此每个混淆矩阵的对角元都从 $`e^2 / (e^2 + 3) \approx 0.71`$ 起步。标注者 4 的真实可靠度离这个起点最远，到第 25 轮时它的估计值仍在下降（训练 20 轮时为 0.33，25 轮时为 0.26，30 轮时为 0.20），多训练一些轮次后会稳定在 0.17 左右。

<details>
<summary>English Original</summary>

**Reliability from the diagonal.** An annotator's confusion matrix is a stochastic matrix whose row $c$ is its
reporting distribution given that the true class is $c$; the diagonal entry $M_a[c, c]$ is the probability it gets
class $c$ right, so averaging the diagonal gives one reliability number per annotator, without ever looking at
`y`. In the code, `M.diagonal(dim1=-2, dim2=-1)` takes the diagonal of each of the $A$ matrices, `(A, C)`, and
`.mean(-1)` averages it over the classes. `least_reliable` ends with `.item()` because its contract asks for an
`int`, while `argmin` alone returns a 0-dim tensor.

**On the trained model.** On the trained `crowd` of the problem statement, `crowd.reliability()` is about
`[0.94, 0.82, 0.58, 0.31, 0.26]`, against the ground truth `RELIABILITY = [0.95, 0.8, 0.6, 0.4, 0.15]`: the
ranking matches, `least_reliable` returns `4`, and the same holds for three more seeds trained for fewer epochs.

**Why the last two estimates are close.** They (0.31 and 0.26) lie closer together than the true values (0.4 and
0.15), but the ordering `least_reliable` needs is preserved. There are two causes:

- **Sampling noise in the labels.** Part of the narrowing is already in the sample: the raw accuracies `run`
  prints for those two annotators are 0.33 and 0.18.
- **Only 25 epochs.** `CrowdLayer` initializes its logits to `2.0` times the identity, so every learned confusion
  matrix starts with $e^2 / (e^2 + 3) \approx 0.71$ on its diagonal. Annotator 4's true reliability is the
  farthest from that start, and its estimate is still falling at epoch 25 (0.33 after 20 epochs, 0.26 after 25,
  0.20 after 30); trained longer, it settles near 0.17.

</details>

### Part 3

思路：不再对 $(i, a)$ 写 Python 循环，而是用 `torch.where` 一次取出全部 $P$ 个有效（样本，标注者）对，再取出 `p` 里对应的行和 `M` 里对应的矩阵，用一次批量矩阵乘法完成这 $P$ 次向量-矩阵乘法。

```python
def nll_vectorized(p: torch.Tensor, M: torch.Tensor, Y: torch.Tensor) -> torch.Tensor:
    """p: (N, C) class probabilities. M: (A, C, C) confusion matrices. Y: (N, A) observed labels,
    -1 for missing. Returns the same scalar as nll_loop(p, M, Y)."""
    # in the model, annotator a reports o for sample i with prob sum_c P(true class c) * P(o | c)
    #   = sum_c p[i, c] * M[a, c, o] = (p[i] @ M[a])[o], and the loss adds -log of it at o = Y[i, a]
    # we take the P valid (sample, annotator) pairs first, so no (N, A, C) tensor is ever built
    # then all P products p[i] @ M[a] run as one batched matmul: O(P * C^2) time, as in nll_loop, and
    # O(P * C^2) memory for M[annotator_idx], growing with P rather than with N * A
    sample_idx, annotator_idx = torch.where(Y >= 0)  # (P,), (P,), P = (Y >= 0).sum()
    lab = Y[sample_idx, annotator_idx]  # (P,)
    q = torch.bmm(p[sample_idx].unsqueeze(1), M[annotator_idx]).squeeze(1)  # (P, 1, C) @ (P, C, C) => (P, C)
    chosen = q.gather(1, lab.unsqueeze(1)).squeeze(1)  # (P, C) => (P,), prob of the label actually reported
    return -torch.log(chosen + 1e-8).sum()  # warning: the same 1e-8 floor as nll_loop, else the values differ
```

**逐步说明。**

1. `torch.where(Y >= 0)` 按行优先（row-major）顺序返回所有观察到的标签的坐标，即两个长度为 $`P`$ 的下标张量 `sample_idx` 和 `annotator_idx`；`lab` 读出这些坐标上的标签。以一个小的 `Y` 为例：

   ```text
   Y = [[ 2, -1],      sample_idx    = [0, 1, 1, 2]
        [ 0,  1],      annotator_idx = [0, 0, 1, 1]
        [-1,  3]]      lab           = [2, 0, 1, 3]
   ```

2. `p[sample_idx]` 和 `M[annotator_idx]` 是高级索引（advanced indexing），会复制数据，分别生成形状为 `(P, C)` 和 `(P, C, C)` 的新张量：第 $`k`$ 行是第 $`k`$ 个（样本，标注者）对的分类器输出和混淆矩阵。
3. `unsqueeze(1)` 把前者变成一批行向量，形状 `(P, 1, C)`；`torch.bmm` 把第一维视为 batch，一次算出 $`P`$ 个独立的 `(1, C) @ (C, C)` 乘积；`squeeze(1)` 之后得到形状为 `(P, C)` 的 `q`，第 $`k`$ 行就是第 $`k`$ 个对 $`(i, a)`$ 的 `p[i] @ M[a]`。
4. `gather` 从 `q` 的每一行取出该标注者实际上报的标签的概率，损失是 `-torch.log(chosen + 1e-8).sum()`。这里保留了与 `nll_loop` 相同的 `1e-8` 下限，这样即使某个概率接近 0，两者返回的值也相同。

**复杂度。** 渐近时间复杂度与 `nll_loop` 的紧界相同，仍为 $`O(PC^2)`$：乘加次数没有变。中间张量占 $`O(PC^2)`$ 内存，主要来自 `M[annotator_idx]`。由于 `torch.where` 在任何计算之前就选出了 $`P`$ 个有效（样本，标注者）对，内存随 $`P`$ 增长，而不是像 Part 1 第 6 问的 $`O(NAC)`$ 网格那样随 $`N \cdot A`$ 增长。变化的只是：这 $`P`$ 次乘法现在是一次 `torch.bmm` 调用，而不是 $`P`$ 次 Python 级调用。

**验证与计时。** 在题目训练好的 `p`、`M`、`Y` 上与 `nll_loop` 对比，前向损失值与对 `p`、`M` 的梯度都在浮点误差内一致。预热几次后重复 30 次计时取平均，`nll_loop` 约 21 毫秒，而 `nll_vectorized` 远低于 1 毫秒，在当前规模（$`N = 400`$、$`A = 5`$、$`P = 998`$）下快了一百多倍。收益几乎全部来自消除了 Part 1 第 7 问提到的 Python 循环开销，而不是算法上的差别。

<details>
<summary>English Original</summary>

Idea: instead of a Python loop over $(i, a)$, take the $P$ valid pairs at once with `torch.where`, gather the
corresponding rows of `p` and matrices of `M`, and run all $P$ vector-matrix products as one batched
matrix multiply.

**Step by step.**

1. `torch.where(Y >= 0)` returns the coordinates of the observed labels, in row-major order, as two index tensors
   of length $P$, `sample_idx` and `annotator_idx`; `lab` reads the labels at those coordinates. On a small `Y`:

   ```text
   Y = [[ 2, -1],      sample_idx    = [0, 1, 1, 2]
        [ 0,  1],      annotator_idx = [0, 0, 1, 1]
        [-1,  3]]      lab           = [2, 0, 1, 3]
   ```

2. `p[sample_idx]` and `M[annotator_idx]` are advanced indexing, which copies: new tensors of shape `(P, C)` and
   `(P, C, C)` whose row $k$ holds the classifier output and the confusion matrix of the $k$-th pair.
3. `unsqueeze(1)` turns the first into a batch of row vectors, `(P, 1, C)`; `torch.bmm` treats the leading
   dimension as a batch of $P$ independent `(1, C) @ (C, C)` products, and `squeeze(1)` leaves `q` of shape
   `(P, C)`, whose row $k$ is `p[i] @ M[a]` for the $k$-th pair $(i, a)$.
4. `gather` reads off, from each of the $P$ rows of `q`, the probability of the label that annotator actually
   reported, and the loss is `-torch.log(chosen + 1e-8).sum()`. It keeps the same `1e-8` floor as `nll_loop`, so
   that the two return the same value even when a probability is close to 0.

**Cost.** The asymptotic time is the same $O(PC^2)$ as `nll_loop`'s tight bound: the multiply-add count has not
changed. The intermediate tensors are $O(PC^2)$, dominated by `M[annotator_idx]`; they grow with $P$ rather than
with $N \cdot A$ like the $O(NAC)$ grid of Part 1's question 6, because `torch.where` selects the $P$ pairs before
any arithmetic runs. What changes is that those $P$ products are now one call into `torch.bmm` instead of $P$
Python-level calls.

**Check and timing.** Checked against `nll_loop` on the trained `p`, `M`, `Y` of the problem statement, the two
agree to floating-point tolerance, and so do their gradients with respect to `p` and `M`. Timed over 30
repetitions after a few warm-up calls, `nll_loop` takes about 21 ms and `nll_vectorized` well under 1 ms, over a
hundred times faster at this scale ($N = 400$, $A = 5$, $P = 998$). Almost all of the gain is the Python-loop
overhead from Part 1's question 7, not a difference in algorithm.

</details>

### Bonus

1. 时间是 $O(L^2 d + Ld^2)$。拆成 $h$ 个维度为 $d / h$ 的头不会改变第一项：每个头的 $QK^\top$ 和注意力权重 $\times V$ 各花 $O(L^2 \cdot d/h)$，一共有 $h$ 个头。$`Q`$、$`K`$、$`V`$ 和输出这四个投影各花 $O(Ld^2)$，与 $h$ 无关。反向传播所需的内存由 $O(hL^2)$ 主导：每个头 softmax 之后的注意力权重都要保留下来，供 softmax 的反向传播使用。与时间开销不同，这一项随 $h$ 线性增长，不随 $d$ 增长。FlashAttention 这类融合 kernel 要避免生成的正是这个张量：它们在反向传播时重新计算它，把内存降到 $O(Ld)$。
2. 时间是 $O(B \cdot C_{in} \cdot C_{out} \cdot k^2 \cdot H_{out} \cdot W_{out})$：输出共有 $`B \cdot C_{out} \cdot H_{out} \cdot W_{out}`$ 个元素，每个元素都是对 $C_{in} \cdot k^2$ 个输入元素求和。
3. 时间是 $O(Bnmp)$：一共 $`B`$ 个互相独立的 $(n, m) @ (m, p)$ 乘积，每个 $O(nmp)$。输出的形状是 $(B, n, p)$，所以占 $O(Bnp)$ 内存。

<details>
<summary>English Original</summary>

1. Time $O(L^2 d + Ld^2)$: splitting into $h$ heads of dimension $d / h$ does not change the first term, since each head's $QK^\top$ and (weights) $\times V$ cost $O(L^2 \cdot d/h)$ and there are $h$ of them; the four projections ($Q$, $K$, $V$, output) each cost $O(Ld^2)$ regardless of $h$. Memory to run backward is dominated by $O(hL^2)$: the post-softmax attention weights of every head have to be kept for softmax's backward pass, and unlike the time cost, this grows linearly with $h$, not with $d$. This is exactly the tensor that fused kernels such as FlashAttention avoid materializing, recomputing it during backward instead to bring memory down to $O(Ld)$.
2. Time $O(B \cdot C_{in} \cdot C_{out} \cdot k^2 \cdot H_{out} \cdot W_{out})$: every one of the $B \cdot C_{out} \cdot H_{out} \cdot W_{out}$ output entries is a sum over $C_{in} \cdot k^2$ input entries.
3. Time $O(Bnmp)$: $B$ independent $(n, m) @ (m, p)$ products, each $O(nmp)$. The output has shape $(B, n, p)$, so it occupies $O(Bnp)$ memory.

</details>

### 追问

- 先用 `einsum('nc,acd->nad', p, M)` 算出整张网格、再用 mask 筛选，在数学上和 Part 3 的做法是同一个计算，但内存又回到了 $O(NAC)$。两者唯一的区别是在计算之前还是之后筛选有效（样本，标注者）对。
- `q.gather(1, lab.unsqueeze(1))` 也可以写成 `q[torch.arange(len(lab)), lab]`，两者等价；`gather` 更容易推广到更高的维度。
- 每个混淆矩阵 $M_a$ 实际只用到 `lab` 这一列，因此可以直接按列索引（`M_col = M.transpose(1, 2)[annotator_idx, lab]`，`chosen = (p[sample_idx] * M_col).sum(dim=-1)`），无需构造完整的 `(P, C)` 分布 `q` 或 `(P, C, C)` 中间张量 `M[annotator_idx]`，把时间和中间内存复杂度从 $O(PC^2)$ 降到 $O(PC)$。
- 用 mini-batch 而不是整个 `X` 训练，每一步的开销会随 batch 大小成比例下降，但不会改变 Part 1 第 5、6 问的复杂度结论，只是把同样的常数摊到了更多步里。
- $C$ 变大时，`nll_loop` 和 `nll_vectorized` 里 `1e-8` 这个下限可能就不够了。更稳妥的做法是全程在对数概率上计算（log-softmax、`logsumexp`），而不是先取指数、再取一次对数。

<details>
<summary>English Original</summary>

- Computing the full grid with `einsum('nc,acd->nad', p, M)` and masking afterwards is mathematically the same computation as Part 3's version, but back to $O(NAC)$ memory; the only difference is selecting the valid pairs before or after doing the arithmetic.
- `q.gather(1, lab.unsqueeze(1))` could equally be written `q[torch.arange(len(lab)), lab]`; the two are equivalent, and `gather` generalizes more easily to higher dimensions.
- Only column `lab` of each $M_a$ is ever needed, so gathering that column directly (`M_col = M.transpose(1, 2)[annotator_idx, lab]`; `chosen = (p[sample_idx] * M_col).sum(dim=-1)`) avoids forming the full `(P, C)` distribution `q` or the `(P, C, C)` tensor `M[annotator_idx]`, cutting both time and intermediate memory from $O(PC^2)$ to $O(PC)$.
- Training on mini-batches instead of the full `X` scales every step's cost down with the batch size, but it does not change the complexity conclusions of Part 1's questions 5 and 6 — it only spreads the same constants over more steps.
- With larger $C$, the `1e-8` floor inside `nll_loop` and `nll_vectorized` can stop being enough; working in log-probabilities throughout (log-softmax, `logsumexp`) rather than exponentiating and then taking a log again is the more robust choice.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import statistics as st

# Part 2: the learned confusion matrices recover the reliability ranking, without ever seeing y
with torch.no_grad():
    r_hat = crowd.reliability()
print("estimated reliability:", [round(v, 2) for v in r_hat.tolist()])
assert least_reliable(r_hat) == RELIABILITY.index(min(RELIABILITY))

for extra_seed in (1, 2, 3):                    # a few more runs, fewer epochs, same conclusion
    _, crowd_s, _, Y_s = run(seed=extra_seed, epochs=15)
    with torch.no_grad():
        r_s = crowd_s.reliability()
    assert least_reliable(r_s) == RELIABILITY.index(min(RELIABILITY))

# Part 3: same value and same gradient as the loop, on the trained model of the problem statement
with torch.no_grad():
    p, M = F.softmax(net(X), dim=-1), crowd()
    loop_val, vec_val = nll_loop(p, M, Y), nll_vectorized(p, M, Y)
    assert torch.allclose(loop_val, vec_val, atol=1e-4)
    si, ai = torch.where(Y >= 0)
    col_val = -torch.log((p[si] * M.transpose(1, 2)[ai, Y[si, ai]]).sum(dim=-1) + 1e-8).sum()
    assert torch.allclose(loop_val, col_val, atol=1e-4)

p_g = F.softmax(net(X), dim=-1).detach().requires_grad_(True)
M_g = crowd().detach().requires_grad_(True)
g_loop = torch.autograd.grad(nll_loop(p_g, M_g, Y), [p_g, M_g])
p_g2, M_g2 = p_g.detach().requires_grad_(True), M_g.detach().requires_grad_(True)
g_vec = torch.autograd.grad(nll_vectorized(p_g2, M_g2, Y), [p_g2, M_g2])
assert torch.allclose(g_loop[0], g_vec[0], atol=1e-5) and torch.allclose(g_loop[1], g_vec[1], atol=1e-5)

torch.set_num_threads(1)                        # a stable reading: thread-pool scheduling otherwise adds noise
for _ in range(5):                              # warm-up before timing
    nll_loop(p, M, Y)
    nll_vectorized(p, M, Y)
reps = 30
t0 = time.time()
for _ in range(reps):
    nll_loop(p, M, Y)
t_loop = (time.time() - t0) / reps
t0 = time.time()
for _ in range(reps):
    nll_vectorized(p, M, Y)
t_vec = (time.time() - t0) / reps
print(f"nll_loop {t_loop * 1000:.2f} ms   nll_vectorized {t_vec * 1000:.2f} ms   speedup {t_loop / t_vec:.0f}x")
assert t_vec < t_loop / 10                      # vectorized version is at least an order of magnitude faster
```

</details>

</details>
