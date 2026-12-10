# PyTorch 读代码与扩展

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 读代码 · PyTorch | ★☆☆☆☆ | — | RE · MLE | code-reading, pytorch, complexity | 3 个部分 + 附加题 |
<!-- meta:end -->

## 题目

下面的文件训练一个分类器，它的标签来自多个标注者，而不是唯一的真实标签。共有 $N$ 个样本，每个样本是 $\mathbb{R}^D$ 中的一个特征向量；真实类别的取值范围是 $\lbrace 0, \dots, C-1 \rbrace$，训练时始终看不到。共有 $A$ 个标注者，他们的标签存放在形状为 `(N, A)` 的整数张量 `Y` 里：`Y[i, a]` 是标注者 `a` 给样本 `i` 标的类别；如果标注者 `a` 没有标过样本 `i`，`Y[i, a]` 为 `-1`（每个样本至少有 2 个标签）。每个标注者 `a` 有一个*混淆矩阵*（confusion matrix），记作 $M_a \in \mathbb{R}^{C \times C}$：真实类别是 $c$ 时，标注者 `a` 上报类别 $o$ 的概率是 $M_a[c, o]$，所以 $M_a$ 的第 $c$ 行之和为 1。可靠的标注者的 $M_a$ 接近单位矩阵；不可靠的标注者的 $M_a$ 每一行都接近均匀分布。

小分类器 `Net` 把 `X` 映射为类别概率 `p`，形状是 `(N, C)`。混淆矩阵是另一组可学习参数，存放在 `CrowdLayer` 里。训练从不使用真实类别：对每个观察到的组合 `(i, a)`，标注者 `a` 上报各个类别的预测分布是 `p[i] @ M[a]`，损失是 `a` 实际上报的那个标签的负对数似然。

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

### Part 1 —— 读代码：数据流、形状与复杂度

回答下面的问题。文件里定义的常量用 $N, D, C, A, H$ 表示，并用 $P$ 表示 `(Y >= 0).sum()`，也就是观察到的（样本，标注者）组合的个数。

1. 从 `X` 一路追踪到 `opt.step()` 更新参数：数据依次经过哪些函数和张量？`y` 有没有参与？如果参与，是从哪一步进来的？
2. `net(X)`、`p = F.softmax(net(X), dim=-1)`、`crowd()` 这三个张量的形状分别是什么？
3. `nll_loop` 里的 `q = p[i] @ M[a]` 是一次矩阵乘法。它的两个操作数分别是什么形状？用 $C$ 表示，这次乘法的时间复杂度是多少，`q` 占多少内存？
4. `net.l1` 和 `net.l2` 里各有一次矩阵乘法。用 $N, D, H, C$ 表示，它们各自的时间复杂度是多少，前向输出各占多少内存？反向传播还需要额外保留哪些张量？
5. `nll_loop` 的总时间复杂度是多少？先用 $N, A, C$ 给出一个宽松的上界，再用 $P$ 给出一个更紧的界。
6. `nll_loop` 本身从不生成大小为 $O(N \cdot A \cdot C)$ 的张量。如果改用 `einsum` 一次性算出所有 $(i, a)$ 组合的 `p[i] @ M[a]`，然后再用 mask 去掉没有标签的组合，这个中间张量要占多少内存？这个开销能避免吗？
7. 在一个训练步里，`net` 的前向传播做多少次乘加？`nll_loop` 做多少次？实际运行时哪一个更慢？为什么这两个答案不一致？

### Part 2 —— 扩展：从学到的混淆矩阵估计标注者可靠度

给 `CrowdLayer` 加一个方法，直接从学到的混淆矩阵估计每个标注者的可靠度；再写一个函数，找出最不可靠的标注者。标注者的可靠度是它上报真实类别的概率在 $C$ 个类别上的平均值：$`\frac{1}{C}\sum_c M_a[c, c]`$。把 `reliability` 写成普通函数，再用 `CrowdLayer.reliability = reliability` 把它挂到类上。

- `reliability()` 根据 `self.forward()` 给出的混淆矩阵（也就是学到的混淆矩阵）估计可靠度，返回形状为 `(A,)` 的张量 `r`；`r[a]` 是标注者 `a` 的可靠度估计值，取值在 0 到 1 之间。
- `least_reliable(r)` 的参数 `r` 形状为 `(A,)`，返回可靠度估计值最低的标注者的下标，类型是 `int`。

```py
def reliability(self) -> torch.Tensor:
    """Attached as CrowdLayer.reliability. Returns r of shape (A,), r[a] in [0, 1]: the estimated
    reliability of annotator a, computed from self.forward(), the learned confusion matrices."""


def least_reliable(r: torch.Tensor) -> int:
    """r: (A,). Returns the index of the annotator with the lowest estimated reliability."""
```

生成上面的数据时，每个标注者都有固定的真实可靠度，存放在 `RELIABILITY` 里。用它检验 `least_reliable` 找出的标注者是否正确。

### Part 3 —— 重构：把 `nll_loop` 向量化

`nll_loop` 计算损失时，外层用 Python 循环遍历每个样本，内层再用一层循环遍历每个标注者。把它改写成 `nll_vectorized`：不对样本或标注者写任何 Python 循环，而是用索引、`gather`、`einsum` 或批量矩阵乘法（`torch.bmm`）。对任意形状匹配的 `p`、`M`、`Y`，`nll_vectorized` 都要返回与 `nll_loop` 相同的标量（允许浮点误差）。

`nll_vectorized(p, M, Y)` 的参数：`p` 是形状为 `(N, C)` 的类别概率；`M` 是形状为 `(A, C, C)` 的混淆矩阵；`Y` 是形状为 `(N, A)` 的观察到的标签，缺失的位置为 `-1`。

```py
def nll_vectorized(p: torch.Tensor, M: torch.Tensor, Y: torch.Tensor) -> torch.Tensor:
    """p: (N, C) class probabilities. M: (A, C, C) confusion matrices. Y: (N, A) observed labels,
    -1 for missing. Returns the same scalar as nll_loop(p, M, Y)."""
```

### Bonus —— 三个常见算子的复杂度

回答下面三个问题，不需要参考上面的代码。每一问给出结论，并用一句话说明理由。

1. 自注意力（self-attention）：序列长度为 $L$，隐藏维度为 $d$，分成 $h$ 个头，每个头的维度是 $d / h$。一次前向传播的时间复杂度是多少？反向传播所需的内存主要由哪一项决定？
2. 二维卷积层：输入为 $(B, C_{in}, H_{in}, W_{in})$，卷积核 $k \times k$，输出通道数 $C_{out}$，输出的空间尺寸为 $H_{out} \times W_{out}$。一次前向传播的时间复杂度是多少？
3. 批量矩阵乘法 `(B, n, m) @ (B, m, p)`：时间复杂度是多少？输出占多少内存？

## 参考解答

<details>
<summary>展开参考解答</summary>

值得和面试官确认一点：标注者的可靠度是像 Part 2 定义的那样，对各类别取平均得到一个标量，还是要按类别分别给出。回答 Part 1 之前，先把 `run` 从头到尾读一遍，记下哪些张量由优化器更新，哪些是常量。

### Part 1

1. `make_data` 构造出 `X`（`(N, D)`）和观察到的标签 `Y`（`(N, A)`），过程中用到固定的 `M_TRUE`。真实类别 `y` 之后只在 `train_acc` 和 `test_acc` 里再次出现，从不参与损失的计算。在 `run` 里，`X` 经过 `net` 得到 logits，再经过 `softmax` 得到 `p`（`(N, C)`）；`crowd()` 给出 `M`（`(A, C, C)`）；`nll_loop(p, M, Y)` 把 `p`、`M`、`Y` 合起来算出标量 `loss`；`loss.backward()` 把梯度写进 `net` 和 `crowd` 的参数，`opt.step()` 再用这些梯度更新参数。
2. `net(X)`：`(N, C) = (400, 4)`。`p`：形状相同，`(N, C) = (400, 4)`。`crowd()`：`(A, C, C) = (5, 4, 4)`。
3. `p[i]` 的形状是 `(C,)`，`M[a]` 的形状是 `(C, C)`。这是一次 `(m,) @ (m, k)` 的向量-矩阵乘法，这里 $m = k = C$，时间是 $O(C^2)$；结果 `q` 是长度为 $C$ 的向量，占 $O(C)$ 内存。
4. `net.l1`：`(N, D) @ (D, H)`，时间 $O(NDH)$，前向输出 `(N, H)`，内存 $O(NH)$。`net.l2`：`(N, H) @ (H, C)`，时间 $O(NHC)$，输出 `(N, C)`，内存 $O(NC)$。反向传播要保留三个张量：`l1` 的输入 `X`（$`O(ND)`$）；`ReLU` 的输出（$`O(NH)`$），它既是 `l2` 的输入，也决定梯度能否通过 `ReLU`，所以激活前的值本身不用保留；softmax 的输出 `p`（$`O(NC)`$）。它们都与前向激活同阶。
5. 宽松上界是 $O(NAC^2)$：双重循环最多执行 $N \cdot A$ 次，每次没有 `continue` 的迭代都做一次 $O(C^2)$ 的向量-矩阵乘法。`lab < 0` 时循环直接 `continue`，所以紧界是 $O(PC^2)$，$`P`$ 是真正执行到乘法的迭代次数。这里 $N \cdot A = 2000$，$`P = 998`$，两者相差约 2 倍。
6. 一次性算出所有组合的 `p[i] @ M[a]`（比如用 `einsum('nc,acd->nad', p, M)`），得到的张量形状是 `(N, A, C)`，占 $O(NAC)$ 内存。在这个规模下只有 $2000 \times 4 = 8000$ 个浮点数，不必担心。但它与真正需要的 $O(PC)$ 之比会随 $N \cdot A / P$ 增大：如果标注者的总数远多于每个样本实际收到的标签数，这张网格的大部分位置对应的组合根本没有标签。这个开销可以避免：在做任何计算之前先选出 $P$ 个有效组合，Part 3 就是这样做的。
7. `net` 的前向传播约做 $NDH + NHC = 134{,}400$ 次乘加；`nll_loop` 的紧界是 $PC^2 = 998 \times 16 = 15{,}968$，约为前者的 1/8。但实测一个训练步：`net` 的前向传播约 0.4 毫秒，`nll_loop` 算出损失约 34 毫秒，对它做反向传播约 67 毫秒。`nll_loop` 的计算量更少，耗时却比 `net` 多两个数量级。原因是它的 $P$ 次乘法是 $P$ 次各自独立的 Python 级张量调用，每次调用都要付出固定的解释器开销和 autograd 记录开销；而 `net` 的两个线性层只是两次调用同一个批量矩阵乘法 kernel。乘加次数和实际耗时不是一回事。

### Part 2

标注者的混淆矩阵是随机矩阵（stochastic matrix），第 $c$ 行是真实类别为 $c$ 时这个标注者上报类别的分布。对角元 $M_a[c, c]$ 是它把类别 $c$ 标对的概率，所以对对角线取平均，就给每个标注者算出一个可靠度数值，整个过程完全不看 `y`。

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
    return int(r.argmin().item())  # warning: the contract asks for an int, not a 0-dim tensor
```

在题目里训练好的 `crowd` 上，`crowd.reliability()` 约为 `[0.94, 0.82, 0.58, 0.31, 0.26]`，真实值是 `RELIABILITY = [0.95, 0.8, 0.6, 0.4, 0.15]`。两者排序一致，`least_reliable` 返回 `4`；再换三个种子、少训练几轮，结论也一样。最后两个估计值（0.31 和 0.26）比真实值（0.4 和 0.15）靠得更近，不过 `least_reliable` 需要的排序保持不变。两者靠近，一部分原因在标签本身：`run` 打印的这两个标注者的原始准确率是 0.33 和 0.18。其余原因是只训练了 25 轮。每个学到的混淆矩阵，对角元都从 0.71 起步（`CrowdLayer` 把 logits 初始化为单位矩阵的 `2.0` 倍）。标注者 4 的真实可靠度离这个起点最远，到第 25 轮它的估计值还在下降；训练更多轮后，它稳定在 0.17 左右。

### Part 3

思路：不再对 $(i, a)$ 写 Python 循环，而是用 `nonzero` 一次取出全部 $P$ 个有效组合，再取出 `p` 里对应的行和 `M` 里对应的矩阵，用一次批量矩阵乘法完成这 $P$ 次向量-矩阵乘法。

```python
def nll_vectorized(p: torch.Tensor, M: torch.Tensor, Y: torch.Tensor) -> torch.Tensor:
    """p: (N, C) class probabilities. M: (A, C, C) confusion matrices. Y: (N, A) observed labels,
    -1 for missing. Returns the same scalar as nll_loop(p, M, Y)."""
    # we take the P valid (sample, annotator) pairs first, so no (N, A, C) tensor is ever built
    # then all P products p[i] @ M[a] run as one batched matmul
    sample_idx, annotator_idx = (Y >= 0).nonzero(as_tuple=True)  # (P,), (P,), P = (Y >= 0).sum()
    lab = Y[sample_idx, annotator_idx]  # (P,)
    q = torch.bmm(p[sample_idx].unsqueeze(1), M[annotator_idx]).squeeze(1)  # (P, 1, C) @ (P, C, C) => (P, C)
    chosen = q.gather(1, lab.unsqueeze(1)).squeeze(1)  # (P, C) => (P,), prob of the label actually reported
    return -torch.log(chosen + 1e-8).sum()  # warning: the same 1e-8 floor as nll_loop, else the values differ
```

`p[sample_idx]` 和 `M[annotator_idx]` 是高级索引，分别产生形状为 `(P, C)` 和 `(P, C, C)` 的新张量。`torch.bmm` 把第一维当作 batch，一次算出 $P$ 个互相独立的 `(1, C) @ (C, C)` 乘积。`gather` 从 `q` 的 $P$ 行里各取出一个值，也就是对应标注者实际上报的标签的概率。渐近时间和 `nll_loop` 的紧界一样，都是 $O(PC^2)$，乘加次数没有变。中间张量占 $O(PC^2)$，主要来自 `M[annotator_idx]`。它们随 $P$ 增长，而不像 Part 1 第 6 问里 $O(NAC)$ 的网格那样随 $N \cdot A$ 增长，因为 `nonzero` 在任何计算之前就选出了这 $P$ 个组合。改变的是：这 $P$ 次乘法现在是一次 `torch.bmm` 调用，而不是 $P$ 次 Python 级调用。在题目里训练好的 `p`、`M`、`Y` 上与 `nll_loop` 对比，两者的值在浮点误差内一致，对 `p` 和 `M` 的梯度也一致。先预热几次，再重复 30 次计时取平均：`nll_loop` 约 21 毫秒，`nll_vectorized` 远低于 1 毫秒。在这个规模下（$`N = 400`$、$`A = 5`$、$`P = 998`$）快了一百倍以上，几乎全部来自 Part 1 第 7 问说的 Python 循环开销，而不是算法上的差别。

### Bonus

1. 时间是 $O(L^2 d + Ld^2)$。拆成 $h$ 个维度为 $d / h$ 的头不会改变第一项：每个头的 $QK^\top$ 和注意力权重 $\times V$ 各花 $O(L^2 \cdot d/h)$，一共有 $h$ 个头。$`Q`$、$`K`$、$`V`$ 和输出这四个投影各花 $O(Ld^2)$，与 $h$ 无关。反向传播所需的内存由 $O(hL^2)$ 主导：每个头 softmax 之后的注意力权重都要保留下来，供 softmax 的反向传播使用。与时间开销不同，这一项随 $h$ 线性增长，不随 $d$ 增长。FlashAttention 这类融合 kernel 要避免生成的正是这个张量：它们在反向传播时重新计算它，把内存降到 $O(Ld)$。
2. 时间是 $O(B \cdot C_{in} \cdot C_{out} \cdot k^2 \cdot H_{out} \cdot W_{out})$：输出共有 $`B \cdot C_{out} \cdot H_{out} \cdot W_{out}`$ 个元素，每个元素都是对 $C_{in} \cdot k^2$ 个输入元素求和。
3. 时间是 $O(Bnmp)$：一共 $`B`$ 个互相独立的 $(n, m) @ (m, p)$ 乘积，每个 $O(nmp)$。输出的形状是 $(B, n, p)$，所以占 $O(Bnp)$ 内存。

### 追问

- 先用 `einsum('nc,acd->nad', p, M)` 算出整张网格、再用 mask 筛选，在数学上和 Part 3 的做法是同一个计算，但内存又回到了 $O(NAC)$。两者唯一的区别是在计算之前还是之后筛选有效组合。
- `q.gather(1, lab.unsqueeze(1))` 也可以写成 `q[torch.arange(len(lab)), lab]`，两者等价；`gather` 更容易推广到更高的维度。
- 用 mini-batch 而不是整个 `X` 训练，每一步的开销会随 batch 大小成比例下降，但不会改变 Part 1 第 5、6 问的复杂度结论，只是把同样的常数摊到了更多步里。
- $C$ 变大时，`nll_loop` 和 `nll_vectorized` 里 `1e-8` 这个下限可能就不够了。更稳妥的做法是全程在对数概率上计算（log-softmax、`logsumexp`），而不是先取指数、再取一次对数。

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
