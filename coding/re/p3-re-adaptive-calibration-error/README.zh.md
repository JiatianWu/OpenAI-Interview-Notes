# 自适应校准误差

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程（含数学推导）· Python | ★★☆☆☆ | 中等 | RS · RE · MLE | calibration, metrics, sorting, temperature-scaling | 3 个部分 | 电话面 |
<!-- meta:end -->

## 题目

一个十类 MNIST 数字分类器已经在 $n$ 张留出图像上跑完。`probs` 是 $n$ 行的列表，每行是 $K$ 个和为 1 的概率，`probs[i][k]` 是模型给出的“图像 $i$ 属于类别 $k$”的概率（这里 $K = 10$；为了简短，例子用 $K = 3$）。`labels[i]` 是图像 $i$ 的真实类别，取值为 $[0, K)$ 中的整数。如果模型以概率 $p$ 做出的那些预测里，成真的比例正好是 $p$，就说模型是*校准的*（calibrated）。*校准误差*（calibration error）衡量模型离这个理想有多远：它把预测分进若干个桶，在每个桶里比较预测事件实际发生的频率和平均预测概率，前者称为*准确率*（accuracy），后者称为*置信度*（confidence）。三个部分都用纯 Python 实现，只用列表，不用 NumPy。

<details>
<summary>English Original</summary>

A classifier for the ten digit classes of MNIST has been run on $n$ held-out images. `probs` is a list of $n$ rows, each a list of $K$ probabilities that sum to 1, and `probs[i][k]` is the predicted probability that image $i$ shows class $k$ ($K = 10$ here; the examples use $K = 3$ to stay short). `labels[i]`, an integer in $[0, K)$, is the true class of image $i$. The classifier is *calibrated* if, among the predictions it makes with probability $p$, a fraction $p$ comes true. A *calibration error* measures the distance from that ideal: it groups predictions into bins and compares, in each bin, how often the predicted event happened (the *accuracy*) with the mean predicted probability (the *confidence*). Write the three parts in plain Python, with lists and no NumPy.

</details>

### Part 1 —— 等宽分桶的期望校准误差

实现 `expected_calibration_error(probs, labels, n_bins)`，规则如下：

- **预测与置信度**：样本 $i$ 的*预测类别*（top-label prediction）是第 $i$ 行里概率最大的类别；几个类别并列最大时，取编号最小的那个。这个最大概率就是样本的置信度 $c_i$。预测类别等于 `labels[i]` 时，这次预测算作*正确*（correct）。
- **分桶**：把 $[0, 1]$ 切成 `n_bins` $= M$ 个等宽的桶，每个桶左开右闭。桶 $m$ 装置信度满足 $`m/M < c_i \le (m+1)/M`$ 的样本，桶 $0$ 另外还装 $c_i = 0$ 的样本。
- **桶内的量**：对非空的桶 $B$，$`\mathrm{acc}(B)`$ 是桶内预测正确的样本所占的比例，$`\mathrm{conf}(B)`$ 是桶内样本置信度的平均值。

*期望校准误差*（expected calibration error，ECE）按每个桶的样本占比，对各桶的差距加权求和：

```math
\mathrm{ECE} = \sum_{m=0}^{M-1} \frac{|B_m|}{n}\,\bigl|\mathrm{acc}(B_m) - \mathrm{conf}(B_m)\bigr|,
```

空桶不贡献任何值。`probs` 为空或 `n_bins < 1` 时，函数抛出 `ValueError`。

```py
def expected_calibration_error(probs: list[list[float]], labels: list[int], n_bins: int = 10) -> float:
    """probs: n rows of K class probabilities, each row summing to 1; labels: n true classes in [0, K).
    The prediction is the class with the largest probability (the smallest such class on a tie) and the
    confidence is that probability. Bin m holds the examples whose confidence lies in
    (m / n_bins, (m + 1) / n_bins], bin 0 also holding confidence 0. Returns the sum over non-empty bins
    of (|bin| / n) * |accuracy(bin) - mean confidence(bin)|. Raises ValueError if probs is empty or
    n_bins < 1."""
```

下面的例子取 `n_bins = 5`，五个桶依次是 $[0, 0.2]$、$`(0.2, 0.4]`$、$`(0.4, 0.6]`$、$`(0.6, 0.8]`$ 和 $`(0.8, 1]`$：

```text
probs  = [[0.10, 0.85, 0.05], [0.50, 0.30, 0.20], [0.25, 0.35, 0.40],
          [0.60, 0.10, 0.30], [0.05, 0.90, 0.05], [0.45, 0.45, 0.10]]
labels = [1, 0, 0, 2, 1, 1]

第 0 行：c = 0.85，预测 1，正确   -> (0.8, 1]
第 1 行：c = 0.50，预测 0，正确   -> (0.4, 0.6]
第 2 行：c = 0.40，预测 2，错误   -> (0.2, 0.4]     # 落在边界上的值归入左边的桶
第 3 行：c = 0.60，预测 0，错误   -> (0.4, 0.6]
第 4 行：c = 0.90，预测 1，正确   -> (0.8, 1]
第 5 行：c = 0.45，预测 0，错误   -> (0.4, 0.6]     # 类别 0 和 1 并列，预测编号小的类别 0

(0.2, 0.4]：1 个样本，acc = 0，   conf = 0.4，     权重 1/6
(0.4, 0.6]：3 个样本，acc = 1/3， conf = 1.55/3，  权重 3/6
(0.8, 1]：  2 个样本，acc = 1，   conf = 0.875，   权重 2/6
ECE = 1/6 * 0.4 + 3/6 * 0.55/3 + 2/6 * 0.125 = 0.2
```

`expected_calibration_error(probs, labels, n_bins=5)` 返回 `0.2`。

<details>
<summary>English Original</summary>

The *top-label* prediction of example $i$ is the class with the largest probability in row $i$, the smallest such class on a tie. Its *confidence* $c_i$ is that largest probability, and the prediction is *correct* if it equals `labels[i]`. Cut $[0, 1]$ into `n_bins` $= M$ bins of equal width, closed on the right: bin $m$ holds the examples with $`m/M < c_i \le (m+1)/M`$, and bin $0$ also holds $c_i = 0$. For a non-empty bin $B$, $\mathrm{acc}(B)$ is the share of correct predictions among its examples and $\mathrm{conf}(B)$ is their mean confidence. The *expected calibration error* (ECE) weights the gap of each bin by its share of the examples:

$$\mathrm{ECE} = \sum\_{m=0}^{M-1} \frac{|B_m|}{n}\\,\bigl|\mathrm{acc}(B_m) - \mathrm{conf}(B_m)\bigr|,$$

where an empty bin contributes nothing. `expected_calibration_error` raises `ValueError` if `probs` is empty or `n_bins < 1`.

Example with `n_bins = 5`, whose bins are $[0, 0.2]$, $(0.2, 0.4]$, $(0.4, 0.6]$, $(0.6, 0.8]$ and $(0.8, 1]$:

```text
probs  = [[0.10, 0.85, 0.05], [0.50, 0.30, 0.20], [0.25, 0.35, 0.40],
          [0.60, 0.10, 0.30], [0.05, 0.90, 0.05], [0.45, 0.45, 0.10]]
labels = [1, 0, 0, 2, 1, 1]

row 0: c = 0.85, predicts 1, correct   -> (0.8, 1]
row 1: c = 0.50, predicts 0, correct   -> (0.4, 0.6]
row 2: c = 0.40, predicts 2, wrong     -> (0.2, 0.4]     # an edge goes to the bin on its left
row 3: c = 0.60, predicts 0, wrong     -> (0.4, 0.6]
row 4: c = 0.90, predicts 1, correct   -> (0.8, 1]
row 5: c = 0.45, predicts 0, wrong     -> (0.4, 0.6]     # classes 0 and 1 tie, so class 0 is predicted

(0.2, 0.4]: 1 example,  acc = 0,    conf = 0.4,     weight 1/6
(0.4, 0.6]: 3 examples, acc = 1/3,  conf = 1.55/3,  weight 3/6
(0.8, 1]:   2 examples, acc = 1,    conf = 0.875,   weight 2/6
ECE = 1/6 * 0.4 + 3/6 * 0.55/3 + 2/6 * 0.125 = 0.2
```

`expected_calibration_error(probs, labels, n_bins=5)` returns `0.2`.

</details>

### Part 2 —— 等数量分桶的自适应校准误差

Nixon 等人（2019）提出的*自适应校准误差*（adaptive calibration error，ACE）改了两处：它看每一个类别，而不只看预测类别；它的桶装同样多的预测，而不是覆盖同样宽的区间。实现 `adaptive_calibration_error(probs, labels, n_bins)`。对每个类别 $k$，取全部 $n$ 个样本，每个样本带上概率 $p_{ik}$ = `probs[i][k]` 和结果 $h_{ik}$：`labels[i] == k` 时 $h_{ik}$ 为 1，否则为 0。把这些样本按 $p_{ik}$ 从小到大排序，然后记 `n_bins` $= R$：

- **分桶**：桶 $r$ 装排序后第 $`\lfloor rn/R \rfloor`$ 到第 $`\lfloor (r+1)n/R \rfloor - 1`$ 个位置的样本。$`R`$ 不能整除 $n$ 时，各桶大小最多相差 1。
- **并列**：$`p_{ik}`$ 相等的样本组成一个*并列块*（tie block）。并列块里的每个样本都不用自己的 $h_{ik}$，而是用整个块上 $h_{ik}$ 的平均值。这样并列样本的先后顺序不会影响结果。
- **差距**：在桶 $B$ 中，$`\mathrm{acc}(B)`$ 是上面这些结果的平均值，$`\mathrm{conf}(B)`$ 是 $p_{ik}$ 的平均值。

ACE 对所有类别的加权差距取平均：

```math
\mathrm{ACE} = \frac{1}{K}\sum_{k=0}^{K-1}\sum_{r=0}^{R-1} \frac{|B_{k,r}|}{n}\,\bigl|\mathrm{acc}(B_{k,r}) - \mathrm{conf}(B_{k,r})\bigr|.
```

$R$ 整除 $n$ 时，每个权重都是 $1/R$，ACE 就是 $KR$ 个差距的简单平均。不满足 $1 \le R \le n$ 时，函数抛出 `ValueError`。

```py
def adaptive_calibration_error(probs: list[list[float]], labels: list[int], n_bins: int) -> float:
    """Same probs and labels as expected_calibration_error. For each class k, the n values probs[i][k] are
    sorted and the sorted positions are cut into n_bins bins: bin r holds positions
    floor(r * n / n_bins) to floor((r + 1) * n / n_bins) - 1. Examples with equal probs[i][k] form a tie
    block, and every example of a block counts with the block's mean of [labels[i] == k]. Returns the
    mean over classes of the sum over bins of (|bin| / n) * |accuracy(bin) - mean confidence(bin)|.
    Raises ValueError unless 1 <= n_bins <= n."""
```

下面的例子取 $n = 5$、`n_bins = 2`，所以桶 0 装排序后的位置 0 和 1，桶 1 装位置 2 到 4：

```text
probs  = [[0.70, 0.20, 0.10], [0.20, 0.50, 0.30], [0.20, 0.30, 0.50], [0.60, 0.30, 0.10], [0.10, 0.10, 0.80]]
labels = [0, 1, 0, 1, 2]

类别 0：  p 排序后   0.1  0.2  0.2  0.6  0.7      # 依次是第 4、1、2、3、0 行
          h          0    0    1    0    1
          h 共享后   0    0.5  0.5  0    1        # 第 1、2 行并列于 0.2，共享 1/2
          桶 0：acc = 0.5/2 = 0.25，conf = 0.3/2 = 0.15，权重 2/5
          桶 1：acc = 1.5/3 = 0.5， conf = 1.5/3 = 0.5， 权重 3/5
          2/5 * 0.10 + 3/5 * 0.0 = 0.04
类别 1：  p 排序后 0.1 0.2 | 0.3 0.3 0.5，h 共享后 0 0 | 0.5 0.5 1，2/5 * 0.15 + 3/5 * 0.3 = 0.24
类别 2：  p 排序后 0.1 0.1 | 0.3 0.5 0.8，h 共享后 0 0 | 0   0   1，2/5 * 0.10 + 3/5 * 0.2 = 0.16
ACE = (0.04 + 0.24 + 0.16) / 3 = 0.14667
```

`adaptive_calibration_error(probs, labels, n_bins=2)` 返回 `2.2 / 15`，约为 `0.14667`。

<details>
<summary>English Original</summary>

The *adaptive calibration error* (ACE) of Nixon et al. (2019) changes two things: it looks at every class, not only the predicted one, and its bins hold equally many predictions instead of covering equal widths. For each class $k$, take all $n$ examples with their probability $p_{ik}$ = `probs[i][k]` and their outcome $h_{ik}$, which is 1 if `labels[i] == k` and 0 otherwise, and sort them by $p_{ik}$ in increasing order. Then, with `n_bins` $= R$:

- **Bins.** Bin $r$ holds the sorted positions $`\lfloor rn/R \rfloor`$ to $`\lfloor (r+1)n/R \rfloor - 1`$, so when $R$ does not divide $n$ the bin sizes differ by at most one.
- **Ties.** Examples with equal $p_{ik}$ form a *tie block*. Every example of a tie block counts with the mean of $h_{ik}$ over its block instead of its own $h_{ik}$, so the order of tied examples cannot change the result.
- **Gaps.** In bin $B$, $\mathrm{acc}(B)$ is the mean of these outcomes and $\mathrm{conf}(B)$ the mean of $p_{ik}$.

ACE averages the weighted gaps of every class:

$$\mathrm{ACE} = \frac{1}{K}\sum\_{k=0}^{K-1}\sum\_{r=0}^{R-1} \frac{|B\_{k,r}|}{n}\\,\bigl|\mathrm{acc}(B\_{k,r}) - \mathrm{conf}(B\_{k,r})\bigr|.$$

When $R$ divides $n$, every weight is $1/R$ and ACE is the plain mean of the $KR$ gaps. `adaptive_calibration_error` raises `ValueError` unless $1 \le R \le n$.

Example with $n = 5$ and `n_bins = 2`, so bin 0 holds the sorted positions 0 and 1 and bin 1 the positions 2 to 4:

```text
probs  = [[0.70, 0.20, 0.10], [0.20, 0.50, 0.30], [0.20, 0.30, 0.50], [0.60, 0.30, 0.10], [0.10, 0.10, 0.80]]
labels = [0, 1, 0, 1, 2]

class 0:  p sorted   0.1  0.2  0.2  0.6  0.7      # rows 4, 1, 2, 3, 0
          h          0    0    1    0    1
          h, shared  0    0.5  0.5  0    1        # rows 1 and 2 tie at 0.2 and share 1/2
          bin 0: acc = 0.5/2 = 0.25, conf = 0.3/2 = 0.15, weight 2/5
          bin 1: acc = 1.5/3 = 0.5,  conf = 1.5/3 = 0.5,  weight 3/5
          2/5 * 0.10 + 3/5 * 0.0 = 0.04
class 1:  p sorted 0.1 0.2 | 0.3 0.3 0.5,  h shared 0 0 | 0.5 0.5 1,  2/5 * 0.15 + 3/5 * 0.3 = 0.24
class 2:  p sorted 0.1 0.1 | 0.3 0.5 0.8,  h shared 0 0 | 0   0   1,  2/5 * 0.10 + 3/5 * 0.2 = 0.16
ACE = (0.04 + 0.24 + 0.16) / 3 = 0.14667
```

`adaptive_calibration_error(probs, labels, n_bins=2)` returns `2.2 / 15`, about `0.14667`.

</details>

### Part 3 —— 温度缩放

*温度缩放*（temperature scaling，Guo 等人，2017）只用一个标量重新校准训练好的网络。记样本 $i$ 的 logits 为 $z_i \in \mathbb{R}^K$，它的概率是 $\mathrm{softmax}(z_i)$。把所有 logits 都除以*温度*（temperature）$`T > 0`$，概率变成 $\mathrm{softmax}(z_i / T)$。$`T > 1`$ 让概率变平，$`T < 1`$ 让概率变尖，预测类别始终不变。$`T`$ 在带标签 $y_i$ 的留出样本上选取，使平均*负对数似然*（negative log-likelihood，NLL）最小：

```math
\mathrm{NLL}(T) = -\frac{1}{n}\sum_{i=1}^{n} \log \mathrm{softmax}(z_i / T)_{y_i}.
```

要实现两个函数：

- `softmax(logits, temperature)`：对 `logits / temperature` 逐行做 softmax，返回同样形状的概率列表。
- `fit_temperature(logits, labels)`：返回使 NLL 最小的 $T$，精确到大约十二位有效数字。列表为空，或者没有有限的 $T > 0$ 能使 NLL 取到最小值时，抛出 `ValueError`。

然后用 Part 1 和 Part 2 比较模型在缩放前后的校准程度。

```py
def softmax(logits: list[list[float]], temperature: float = 1.0) -> list[list[float]]:
    """Row-wise softmax of logits / temperature."""


def fit_temperature(logits: list[list[float]], labels: list[int]) -> float:
    """logits: n rows of K raw class scores of held-out examples; labels: their true classes. Returns the
    T > 0 that minimizes the mean negative log-likelihood of softmax(logits / T) on these examples.
    Raises ValueError if logits is empty or no finite T > 0 minimizes it."""
```

例子：下面每一行都是 $(3, 0, 0)$ 的一个排列，五个预测里有四个正确。

```text
logits = [[3, 0, 0], [0, 3, 0], [0, 0, 3], [3, 0, 0], [0, 3, 0]]
labels = [0, 1, 2, 0, 2]

T = 1：           每个置信度都是 e^3 / (e^3 + 2) = 0.9094，  ECE（10 个桶）= 0.9094 - 0.8 = 0.1094
T = 1 / ln 2：    每个置信度都是 0.8，                       ECE（10 个桶）= 0
```

`fit_temperature(logits, labels)` 返回 $1/\ln 2 \approx 1.4427$。

<details>
<summary>English Original</summary>

*Temperature scaling* (Guo et al., 2017) recalibrates a trained network with one scalar. Let $z_i \in \mathbb{R}^K$ be the logits of example $i$, so that its probabilities are $\mathrm{softmax}(z_i)$. Dividing every logit by a *temperature* $T > 0$ gives $\mathrm{softmax}(z_i / T)$: $T > 1$ softens the probabilities, $T < 1$ sharpens them, and the predicted class never changes. $T$ is chosen on held-out examples with labels $y_i$ by minimizing the mean negative log-likelihood

$$\mathrm{NLL}(T) = -\frac{1}{n}\sum\_{i=1}^{n} \log \mathrm{softmax}(z_i / T)\_{y_i}.$$

Implement `softmax` and `fit_temperature`. `fit_temperature` returns the minimizing $T$ to about twelve significant digits and raises `ValueError` when the list is empty or no finite $T > 0$ minimizes the NLL. Then use Parts 1 and 2 to compare the calibration of a model before and after scaling.

Example: every row below is a permutation of $(3, 0, 0)$ and four of the five predictions are right.

```text
logits = [[3, 0, 0], [0, 3, 0], [0, 0, 3], [3, 0, 0], [0, 3, 0]]
labels = [0, 1, 2, 0, 2]

T = 1:            every confidence is e^3 / (e^3 + 2) = 0.9094,   ECE (10 bins) = 0.9094 - 0.8 = 0.1094
T = 1 / ln 2:     every confidence is 0.8,                        ECE (10 bins) = 0
```

`fit_temperature(logits, labels)` returns $1/\ln 2 \approx 1.4427$.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点：

- **看哪些概率**：Part 1 只看预测类别（top-label）；Nixon 等人的 ACE 按类别计算，要对每个样本的每个类别概率排序。
- **公开定义没有定死的规则**：桶的边界哪一侧闭合，并列值和余数 $n \bmod R$ 怎么分桶，大小不等的桶怎么加权。题目给出的是其中一套自洽的选择。

<details>
<summary>English Original</summary>

Two points worth confirming before coding. First, which probabilities the metric looks at: Part 1 is top-label, while ACE in Nixon et al. is classwise and sorts the probability of every class for every example. Second, the rules that published definitions leave open: which side of a bin edge is closed, how ties and a remainder $n \bmod R$ are binned, and how bins of unequal size are weighted. The statement fixes one consistent choice.

</details>

### Part 1

**每个桶一个累加和**：$`\mathrm{acc}(B)`$ 和 $\mathrm{conf}(B)$ 都是对桶内 $|B|$ 个样本取的平均，所以把权重乘进去，$`|B|`$ 正好约掉，桶内的除法就都消掉了：

$$\frac{|B|}{n}\bigl|\mathrm{acc}(B) - \mathrm{conf}(B)\bigr| = \frac{1}{n}\Bigl|\sum\_{i \in B} \bigl([\hat y_i = y_i] - c_i\bigr)\Bigr|,$$

其中 $\hat y_i$ 是预测类别，$`y_i`$ 是标签。所以每个桶只要维护一个 $[\hat y_i = y_i] - c_i$ 的累加和 `residual[m]`，扫一遍所有行即可；ECE 就是这些累加和的绝对值之和再除以 $n$，空桶的累加和保持为 0，什么也不加。预测类别是 `row.index(conf)`，即第一个最大值，所以并列时取编号最小的类别，符合题目要求。例子里：

```text
桶           行        residual[m]，即 [pred == label] - c 的和
[0, 0.2]     无        0
(0.2, 0.4]   2         (0 - 0.40)                              = -0.4
(0.4, 0.6]   1、3、5   (1 - 0.50) + (0 - 0.60) + (0 - 0.45)    = -0.55
(0.6, 0.8]   无        0
(0.8, 1]     0、4      (1 - 0.85) + (1 - 0.90)                 =  0.25
ECE = (0 + 0.4 + 0.55 + 0 + 0.25) / 6 = 0.2
```

**找出所在的桶**：记 $M$ 为 `n_bins`。置信度 $c$ 属于桶 $m$ 的条件是 $m/M < c \le (m+1)/M$，这等价于内部边界 $1/M, \dots, (M-1)/M$ 中恰好有 $m$ 个严格小于 $c$（$`c = 0`$ 时一个也没有，归入桶 0）。`bisect_left(edges, conf)` 返回的正是这个个数，所以它直接给出桶号。恰好落在边界上的置信度，例如第 2 行的 $c = 0.4$，并不严格大于这条边界，于是留在左边的桶里，符合右端闭合的要求。

**精确的边界**：边界用 `b / n_bins` 计算，每个值都是离 $b/M$ 最近的双精度数，所以写成 `0.8` 的置信度和边界 `8 / 10` 完全相等。如果把 `0.1` 连加八次，只能得到 `0.7999999999999999`，`0.8` 就会被推到上一个桶（见验证代码）。

```python
import bisect


def expected_calibration_error(probs: list[list[float]], labels: list[int], n_bins: int = 10) -> float:
    """probs: n rows of K class probabilities, each row summing to 1; labels: n true classes in [0, K).
    The prediction is the class with the largest probability (the smallest such class on a tie) and the
    confidence is that probability. Bin m holds the examples whose confidence lies in
    (m / n_bins, (m + 1) / n_bins], bin 0 also holding confidence 0. Returns the sum over non-empty bins
    of (|bin| / n) * |accuracy(bin) - mean confidence(bin)|. Raises ValueError if probs is empty or
    n_bins < 1."""
    if not probs or n_bins < 1:
        raise ValueError("need at least one example and at least one bin")
    # acc(B) and conf(B) are the means over B of [pred_i == y_i] and of c_i; multiplying out the weight,
    # |B| / n * |acc(B) - conf(B)| = |B| / n * |sum_{i in B} ([pred_i == y_i] - c_i)| / |B|
    #   = |sum_{i in B} ([pred_i == y_i] - c_i)| / n                 (|B| cancels; an empty bin adds |0| = 0)
    # so ECE = sum_m |residual[m]| / n, one running sum of [pred_i == y_i] - c_i per bin, in a single pass
    # with M = n_bins, m / M < c <= (m + 1) / M means that exactly m of the edges b / M are < c, so the bin
    # of c is the number of edges strictly below it (none for c = 0: bin 0), which bisect_left returns
    edges = [b / n_bins for b in range(1, n_bins)]  # warning: b / n_bins, not a running sum of 1 / n_bins
    residual = [0.0] * n_bins
    for row, label in zip(probs, labels):
        conf = max(row)
        pred = row.index(conf)  # the first maximum, so a tie goes to the smallest class
        m = bisect.bisect_left(edges, conf)  # conf == edges[m] stays in bin m: bins are closed on the right
        residual[m] += (pred == label) - conf
    return sum(abs(r) for r in residual) / len(probs)
```

<details>
<summary>English Original</summary>

**One running sum per bin.** $\mathrm{acc}(B)$ and $\mathrm{conf}(B)$ are means over the $|B|$ examples of the bin, so multiplying out the weight cancels $|B|$ and removes every division inside a bin:

$$\frac{|B|}{n}\bigl|\mathrm{acc}(B) - \mathrm{conf}(B)\bigr| = \frac{1}{n}\Bigl|\sum\_{i \in B} \bigl([\hat y_i = y_i] - c_i\bigr)\Bigr|,$$

where $\hat y_i$ is the prediction and $y_i$ the label. So one running sum of $[\hat y_i = y_i] - c_i$ per bin, `residual[m]`, is enough, in a single pass over the rows, and the ECE is the sum of their absolute values divided by $n$; an empty bin keeps its 0 and adds nothing. The prediction is `row.index(conf)`, the first maximum, so a tie goes to the smallest class, as the statement requires. In the example:

```text
bin          rows      residual[m], the sum of [pred == label] - c
[0, 0.2]     none      0
(0.2, 0.4]   2         (0 - 0.40)                              = -0.4
(0.4, 0.6]   1, 3, 5   (1 - 0.50) + (0 - 0.60) + (0 - 0.45)    = -0.55
(0.6, 0.8]   none      0
(0.8, 1]     0, 4      (1 - 0.85) + (1 - 0.90)                 =  0.25
ECE = (0 + 0.4 + 0.55 + 0 + 0.25) / 6 = 0.2
```

**Finding the bin.** With $M$ = `n_bins`, a confidence $c$ belongs to bin $m$ when $m/M < c \le (m+1)/M$, which says that exactly $m$ of the inner edges $1/M, \dots, (M-1)/M$ lie strictly below $c$ (none for $c = 0$, which goes to bin 0). `bisect_left(edges, conf)` returns that count, so it gives the bin directly. A confidence on an edge, such as $c = 0.4$ in row 2, is not strictly above that edge and stays in the bin on its left, as the closed right ends require.

**Exact edges.** The edges are computed as `b / n_bins`, each the double nearest to $b/M$, so a confidence written as `0.8` meets the edge `8 / 10` exactly; a running sum of `0.1` reaches only `0.7999999999999999` after eight steps and would push `0.8` one bin up (shown in the checks).

</details>

### Part 2

**归结到 Part 1**：把每个并列块的结果共享之后（见下文），$`\mathrm{acc}(B)`$ 就是桶内共享结果 $h_{ik}$ 的平均，所以 Part 1 的恒等式对每个类别 $k$、每个桶 $r$ 都成立。再对 $K$ 个类别取平均，得到

$$\mathrm{ACE} = \frac{1}{Kn}\sum\_{k=0}^{K-1}\sum\_{r=0}^{R-1}\Bigl|\sum\_{i \in B\_{k,r}} (h\_{ik} - p\_{ik})\Bigr|,$$

所以代码把 $KR$ 个桶的绝对值之和累加进 `total`，最后一次性除以 $Kn$。桶 $r$ 就是排序后列表 `conf` 和 `hit` 的切片 `[r * n // R : (r + 1) * n // R]`，含 $\lfloor n/R \rfloor$ 个或多一个位置。例子里六个桶的和分别是：类别 0 为 0.2 和 0，类别 1 为 0.3 和 0.9，类别 2 为 0.2 和 0.6；每个类别的两项之和，都是题目里该类别结果（0.04、0.24、0.16）的 $n = 5$ 倍。`total` 为 2.2，于是 $\mathrm{ACE} = 2.2/15$。

**并列块**：排序之后，并列块就是一段相等的值 `conf[start:end]`。扫描找出每一段，把它的结果 `hit[start:end]` 都改写成平均值 $H/L$，其中 $L$ 即 `end - start`，是这一段的长度，$`H`$ 是其中的命中数。这样一段里的每个位置都带着同样的值，不管排序把并列的行排成了什么顺序；桶的边界从一段中间切过时，一侧的 $j$ 个位置就分到 $jH/L$ 个命中，按比例分开。工作量是每个类别排一次序，总共 $O(Kn \log n)$；扫描和分桶都是线性的。

**并列规则为什么重要**：它确实会改变答案。没有这条规则时，并列样本保持行顺序，例子的得分是 $2.8/15 \approx 0.18667$；如果类别 0 里并列的第 1、2 行交换位置，得分变成 $3.2/15 \approx 0.21333$。用共享的结果，两种情况都是 $2.2/15$。实际数据里并列很常见：概率只保存四位小数时，自信的 MNIST 模型对九个非预测类别给出的概率，大多都并列在 `0.0`。

```python
def adaptive_calibration_error(probs: list[list[float]], labels: list[int], n_bins: int) -> float:
    """Same probs and labels as expected_calibration_error. For each class k, the n values probs[i][k] are
    sorted and the sorted positions are cut into n_bins bins: bin r holds positions
    floor(r * n / n_bins) to floor((r + 1) * n / n_bins) - 1. Examples with equal probs[i][k] form a tie
    block, and every example of a block counts with the block's mean of [labels[i] == k]. Returns the
    mean over classes of the sum over bins of (|bin| / n) * |accuracy(bin) - mean confidence(bin)|.
    Raises ValueError unless 1 <= n_bins <= n."""
    n = len(probs)
    if not 1 <= n_bins <= n:
        raise ValueError("need 1 <= n_bins <= number of examples")
    n_classes = len(probs[0])
    total = 0.0
    for k in range(n_classes):
        order = sorted(range(n), key=lambda i: probs[i][k])
        conf = [probs[i][k] for i in order]
        hit = [float(labels[i] == k) for i in order]
        # a tie block shares its hits, so the order of tied examples cannot change the result:
        # the L equal values of a block sit at positions [start, end), in whatever order the rows came, and
        # every position gets the block's mean hit H / L (H = its number of hits), which ignores that order;
        # a bin edge through the block then splits its hits in proportion: j positions on one side get j * H / L
        start = 0
        while start < n:
            end = start
            while end < n and conf[end] == conf[start]:
                end += 1
            hit[start:end] = [sum(hit[start:end]) / (end - start)] * (end - start)
            start = end
        # the identity of Part 1 holds in every class k and bin r, with the shared outcomes h_ik:
        #   |B_kr| / n * |acc(B_kr) - conf(B_kr)| = |sum_{i in B_kr} (h_ik - p_ik)| / n
        # so ACE = (1 / K) * sum_k sum_r |sum_{i in B_kr} (h_ik - p_ik)| / n
        #   = sum_k sum_r |sum_{i in B_kr} (h_ik - p_ik)| / (K * n): we add up the K * R terms and divide once
        for r in range(n_bins):
            lo, hi = r * n // n_bins, (r + 1) * n // n_bins  # sizes floor(n / n_bins) or one more
            total += abs(sum(hit[lo:hi]) - sum(conf[lo:hi]))
    return total / (n_classes * n)
```

<details>
<summary>English Original</summary>

**Reduction to Part 1.** Once the outcomes of every tie block are shared (below), $\mathrm{acc}(B)$ is the mean of the shared outcomes $h_{ik}$ in the bin, so Part 1's identity holds for every class $k$ and bin $r$. Averaging over the $K$ classes then gives

$$\mathrm{ACE} = \frac{1}{Kn}\sum\_{k=0}^{K-1}\sum\_{r=0}^{R-1}\Bigl|\sum\_{i \in B\_{k,r}} (h\_{ik} - p\_{ik})\Bigr|,$$

so the code adds the $KR$ absolute bin sums into `total` and divides once by $Kn$. Bin $r$ is the slice `[r * n // R : (r + 1) * n // R]` of the sorted lists `conf` and `hit`, which holds $\lfloor n/R \rfloor$ positions or one more. In the example the six bin sums are 0.2 and 0 for class 0, 0.3 and 0.9 for class 1, and 0.2 and 0.6 for class 2; each pair adds up to $n = 5$ times the class's total in the statement (0.04, 0.24 and 0.16), and the `total` of 2.2 gives $\mathrm{ACE} = 2.2/15$.

**Tie blocks.** After the sort, a tie block is a run of equal values `conf[start:end]`. The scan finds each run and overwrites its outcomes `hit[start:end]` with their mean $H/L$, where $L$ = `end - start` is the length of the run and $H$ its number of hits. Every position of the run then carries the same value, whatever order the sort left the tied rows in, so a bin edge that cuts through the run gives the $j$ positions on one side $jH/L$ of its hits, in proportion. The work is one sort per class, $O(Kn \log n)$ in all; the scan and the bins are linear.

**Why the tie rule matters.** It changes real answers. Without it the example scores $2.8/15 \approx 0.18667$ when ties keep row order, and $3.2/15 \approx 0.21333$ when rows 1 and 2, the two tied rows of class 0, trade places; the shared outcomes give $2.2/15$ in both cases. Ties are common in practice: probabilities stored with four decimals tie at `0.0` for most of the nine classes a confident MNIST model does not predict.

</details>

### Part 3

**改用温度的倒数**：记 $\beta = 1/T$。在 $\beta \in (0, \infty)$ 上求最小值，和在 $T$ 上求是一回事，而 NLL 对 $\beta$ 是凸的（对 $T$ 不一定）。代码用的是求和形式的 NLL，它是均值的 $n$ 倍，最小值点相同。在概率 $`p_{ik} = \mathrm{softmax}(\beta z_i)_k`$ 下，把 $z_i$ 的各分量看成一个分布，记它的均值和方差为 $`\mathbb{E}_\beta`$ 和 $`\mathrm{Var}_\beta`$。对 $\log \sum_k e^{\beta z_{ik}}$ 求导，得到 $\sum_k z_{ik} e^{\beta z_{ik}} / \sum_j e^{\beta z_{ij}}$，也就是 $`\mathbb{E}_\beta[z_i]`$；再对这个均值求导，利用 $`dp_{ik}/d\beta = p_{ik}(z_{ik} - \mathbb{E}_\beta[z_i])`$，得到 $`\sum_k p_{ik}(z_{ik} - \mathbb{E}_\beta[z_i]) z_{ik} = \mathrm{Var}_\beta(z_i)`$。于是

$$\mathrm{NLL}(\beta) = \sum\_{i=1}^{n}\Bigl(\log \sum\_{k} e^{\beta z\_{ik}} - \beta z\_{i y_i}\Bigr), \qquad \mathrm{NLL}'(\beta) = \sum\_{i=1}^{n}\bigl(\mathbb{E}\_{\beta}[z_i] - z\_{i y_i}\bigr), \qquad \mathrm{NLL}''(\beta) = \sum\_{i=1}^{n} \mathrm{Var}\_{\beta}(z_i) \ge 0.$$

`_slope_and_curvature` 把这两个导数作为 `slope` 和 `curvature` 返回。它和 `softmax` 一样，取指数之前先减去这一行的最大值 `top`：因子 $e^{-\beta \cdot \mathrm{top}}$ 在概率里约掉，而所有指数都 $\le 0$，所以不会溢出。方差在第二遍里围绕均值计算，因为 logits 很大时，$`E[z^2] - E[z]^2`$ 会严重抵消，甚至变成负数。

**最小值点何时存在**：因为 $\mathrm{NLL}'' \ge 0$，$`\mathrm{NLL}'`$ 单调不减。$`\beta = 0`$ 时 softmax 是均匀分布，所以 $`\mathrm{NLL}'(0) = \sum_i (\bar z_i - z_{i y_i})`$，其中 $\bar z_i$ 是第 $i$ 行的简单平均；$`\beta \to \infty`$ 时 softmax 把全部概率放在最大的 logits 上，所以 $\mathrm{NLL}'$ 增加到 $`\mathrm{NLL}'(\infty) = \sum_i (\max_k z_{ik} - z_{i y_i})`$。当且仅当前者为负、后者为正（`slope_at_zero < 0 < slope_at_inf`）时，$`(0, \infty)`$ 内存在最小值点。前者不成立，说明标签对应的 logits 不比平均水平好，NLL 一路下降到 $T \to \infty$。后者是一些非负项的和，它不成立，说明每个标签已经拥有最大的 logit，NLL 随 $T \to 0$ 一直下降。这两种情况下 `fit_temperature` 都抛出 `ValueError`。

**求根**：`fit_temperature` 维护一个区间 `lo < hi`，把 $\mathrm{NLL}'$ 的根框在里面，$`\mathrm{NLL}'`$ 在 `lo` 处为负、在 `hi` 处非负：

1. 从 `lo = 0`、`hi = 1` 开始；只要 $\mathrm{NLL}'$ 在 `hi` 处仍为负，就把 `lo` 移到 `hi`，再把 `hi` 加倍。因为 $\mathrm{NLL}'(\beta)$ 会增加到 $\mathrm{NLL}'(\infty) > 0$，这一步一定会结束。
2. 在当前的 `beta`（第一次取区间中点）算出 `slope` 和 `curvature`。因为 $\mathrm{NLL}'$ 单调不减，`slope` 的符号说明 `beta` 在根的哪一侧：`slope < 0` 时 `beta` 成为新的 `lo`，否则成为新的 `hi`，所以区间围绕根不断缩小。
3. 如果 Newton 步 `beta - slope / curvature` 严格落在新区间内，就采用它；否则取区间中点（`curvature` 为 0 时也是如此）。
4. 步长不超过 `beta` 的 $10^{-15}$ 倍时停止，返回 `1 / beta`。

**例子**：每一行都是 $(3, 0, 0)$ 的排列。记 $p = e^{3\beta}/(e^{3\beta} + 2)$，每个 $`\mathbb{E}_\beta[z_i]`$ 都等于 $3p$；标签对应的 logit 在前四行是 3，在最后一行是 0，于是 $\mathrm{NLL}'(\beta) = 15p - 12$。它在 $p = 4/5$ 处为零，也就是 $e^{3\beta} = 8$、$`\beta = \ln 2`$。拟合后的置信度等于准确率 $4/5$，所以 ECE 降到 0。`fit_temperature` 只用 Newton 步就到达这里：

```text
NLL'(0) = -7 < 0 < 3 = NLL'(inf)，且 NLL'(1) = 1.64 >= 0：不用加倍，lo = 0，hi = 1，beta = 0.5
beta = 0.5           NLL' = -1.63      →  lo = 0.5          Newton 步到 0.669613
beta = 0.669613      NLL' = -0.173     →  lo = 0.669613     Newton 步到 0.692668
beta = 0.692668      NLL' = -0.00345   →  lo = 0.692668     Newton 步到 0.69314697
beta = 0.69314697    NLL' = -1.5e-6    →  lo = 0.69314697   Newton 步到 0.693147180560
再走两步，beta 分别移动 4e-14 和 2e-16，低于 1e-15 * beta：T = 1 / beta = 1.4426950408889634
```

**缩放对指标的作用**：验证代码里的十类合成数据可以说明这一点。这组数据的 logits 被放大了 2.5 倍。在 2000 行留出数据上拟合得到 $T = 2.571$。在 2000 行测试数据上用 15 个桶计算，ECE 从 0.223 降到 0.023，ACE 从 0.045 降到 0.012，准确率 0.6125 不可能改变。ACE 一开始就更低，因为它的 $KR$ 个桶里，大多数装的是非预测类别的小概率，这些桶的差距在绝对值上本来就小。

```python
import math


def softmax(logits: list[list[float]], temperature: float = 1.0) -> list[list[float]]:
    """Row-wise softmax of logits / temperature."""
    probs = []
    for row in logits:
        top = max(row)
        # softmax(z / T) = softmax((z - top) / T), since the factor exp(-top / T) cancels in the ratio
        exp_row = [math.exp((z - top) / temperature) for z in row]  # we subtract the max, so every exp is <= 1
        total = sum(exp_row)
        probs.append([e / total for e in exp_row])
    return probs


def _slope_and_curvature(logits, labels, beta):
    """Returns (NLL'(beta), NLL''(beta)) for the summed NLL at inverse temperature beta = 1 / T."""
    # with beta = 1 / T, -log softmax(beta * z_i)_y = log sum_k exp(beta * z_ik) - beta * z_iy, and we take
    # the summed NLL, n times the mean, which has the same minimizer:
    # NLL(beta) = sum_i [log sum_k exp(beta * z_ik) - beta * z_iy]
    # with p_ik = softmax(beta * z_i)_k, E[z_i] = sum_k p_ik * z_ik and Var(z_i) = sum_k p_ik * (z_ik - E[z_i])^2:
    # d/dbeta log sum_k exp(beta * z_ik) = sum_k z_ik * exp(beta * z_ik) / sum_j exp(beta * z_ij) = E[z_i]
    # dp_ik/dbeta = p_ik * (z_ik - E[z_i]), so dE[z_i]/dbeta = sum_k p_ik * (z_ik - E[z_i]) * z_ik
    #   = sum_k p_ik * (z_ik - E[z_i])^2 = Var(z_i)                   (since sum_k p_ik * (z_ik - E[z_i]) = 0)
    # so NLL'(beta) = sum_i (E[z_i] - z_iy) and NLL''(beta) = sum_i Var(z_i) >= 0
    slope = curvature = 0.0
    for row, label in zip(logits, labels):
        top = max(row)
        weights = [math.exp(beta * (z - top)) for z in row]  # weights[k] / total = p_ik: exp(-beta * top) cancels
        total = sum(weights)
        mean = sum(w * z for w, z in zip(weights, row)) / total
        # warning: two passes, since E[z^2] - E[z]^2 cancels (and can go negative) for large logits
        var = sum(w * (z - mean) ** 2 for w, z in zip(weights, row)) / total
        slope += mean - row[label]
        curvature += var
    return slope, curvature


def fit_temperature(logits: list[list[float]], labels: list[int]) -> float:
    """logits: n rows of K raw class scores of held-out examples; labels: their true classes. Returns the
    T > 0 that minimizes the mean negative log-likelihood of softmax(logits / T) on these examples.
    Raises ValueError if logits is empty or no finite T > 0 minimizes it."""
    if not logits:
        raise ValueError("need at least one example")
    # in beta = 1 / T the NLL is convex (NLL'' is a sum of variances), so NLL' only goes up:
    # a minimizer beta in (0, inf) exists iff NLL'(0) < 0 < NLL'(inf)
    # at beta = 0 the softmax is uniform, so E[z_i] = mean(z_i) and NLL'(0) = sum_i (mean(z_i) - z_iy)
    # as beta -> inf it puts all its mass on the largest logits, so E[z_i] -> max(z_i) and
    #   NLL'(inf) = sum_i (max(z_i) - z_iy)
    # NLL'(0) >= 0 when the labelled logits are no better than average: the NLL falls all the way to T -> inf
    # NLL'(inf), a sum of terms >= 0, is 0 when every label has the largest logit: the NLL keeps falling as T -> 0
    slope_at_zero = sum(sum(row) / len(row) - row[y] for row, y in zip(logits, labels))
    slope_at_inf = sum(max(row) - row[y] for row, y in zip(logits, labels))
    if not slope_at_zero < 0 < slope_at_inf:
        raise ValueError("no finite T > 0 minimizes the negative log-likelihood")
    # bracket the root of NLL', then Newton steps that fall back to bisection when they leave the bracket:
    # NLL'(0) < 0 and NLL'(beta) -> NLL'(inf) > 0, so doubling hi ends with NLL'(lo) < 0 <= NLL'(hi)
    # a Newton step on NLL' is beta - NLL'(beta) / NLL''(beta); NLL' only goes up, so the sign of NLL'(beta)
    # says on which side of the root beta lies, and moving lo or hi to beta shrinks the bracket around the root
    lo, hi = 0.0, 1.0
    while _slope_and_curvature(logits, labels, hi)[0] < 0:
        lo, hi = hi, 2 * hi
    beta = (lo + hi) / 2
    for _ in range(100):
        slope, curvature = _slope_and_curvature(logits, labels, beta)
        if slope < 0:
            lo = beta
        else:
            hi = beta
        newton = beta - slope / curvature if curvature > 0 else lo
        nxt = newton if lo < newton < hi else (lo + hi) / 2
        done = abs(nxt - beta) <= 1e-15 * beta
        beta = nxt
        if done:
            break
    return 1 / beta
```

<details>
<summary>English Original</summary>

**Working with the inverse temperature.** Write $\beta = 1/T$. Minimizing over $\beta \in (0, \infty)$ is the same as minimizing over $T$, and the NLL is convex in $\beta$, though not in $T$. The code works with the summed NLL, $n$ times the mean, which has the same minimizer. Let $`\mathbb{E}_\beta`$ and $`\mathrm{Var}_\beta`$ be the mean and variance of the entries of $z_i$ under the probabilities $`p_{ik} = \mathrm{softmax}(\beta z_i)_k`$. Differentiating $\log \sum_k e^{\beta z_{ik}}$ gives $\sum_k z_{ik} e^{\beta z_{ik}} / \sum_j e^{\beta z_{ij}}$, which is $`\mathbb{E}_\beta[z_i]`$; differentiating that mean, with $`dp_{ik}/d\beta = p_{ik}(z_{ik} - \mathbb{E}_\beta[z_i])`$, gives $`\sum_k p_{ik}(z_{ik} - \mathbb{E}_\beta[z_i]) z_{ik} = \mathrm{Var}_\beta(z_i)`$. So

$$\mathrm{NLL}(\beta) = \sum\_{i=1}^{n}\Bigl(\log \sum\_{k} e^{\beta z\_{ik}} - \beta z\_{i y_i}\Bigr), \qquad \mathrm{NLL}'(\beta) = \sum\_{i=1}^{n}\bigl(\mathbb{E}\_{\beta}[z_i] - z\_{i y_i}\bigr), \qquad \mathrm{NLL}''(\beta) = \sum\_{i=1}^{n} \mathrm{Var}\_{\beta}(z_i) \ge 0.$$

`_slope_and_curvature` returns these two derivatives as `slope` and `curvature`. Like `softmax`, it subtracts the row maximum `top` before exponentiating: the factor $e^{-\beta \cdot \mathrm{top}}$ cancels in the probabilities, and every exponent is $\le 0$, so nothing overflows. It computes the variance in a second pass around the mean, since $E[z^2] - E[z]^2$ cancels badly, and can even go negative, for large logits.

**When a minimizer exists.** Since $\mathrm{NLL}'' \ge 0$, $\mathrm{NLL}'$ never decreases. At $\beta = 0$ the softmax is uniform, so $`\mathrm{NLL}'(0) = \sum_i (\bar z_i - z_{i y_i})`$, with $\bar z_i$ the plain mean of row $i$; as $\beta \to \infty$ the softmax puts all its mass on the largest logits, so $\mathrm{NLL}'$ rises to $`\mathrm{NLL}'(\infty) = \sum_i (\max_k z_{ik} - z_{i y_i})`$. A minimizer in $(0, \infty)$ exists exactly when the first is negative and the second positive (`slope_at_zero < 0 < slope_at_inf`). The first fails when the labelled logits are no better than average, so the NLL falls all the way to $T \to \infty$. The second, a sum of terms $\ge 0$, fails when every label already has the largest logit, so the NLL keeps falling as $T \to 0$. In both cases `fit_temperature` raises `ValueError`.

**Finding the root.** `fit_temperature` keeps a bracket `lo < hi` around the root of $\mathrm{NLL}'$, with $\mathrm{NLL}'$ negative at `lo` and non-negative at `hi`:

1. Start with `lo = 0` and `hi = 1`; while $\mathrm{NLL}'$ is still negative at `hi`, move `lo` up to `hi` and double `hi`. This ends, since $\mathrm{NLL}'(\beta)$ rises to $\mathrm{NLL}'(\infty) > 0$.
2. At the current `beta`, first the midpoint, compute `slope` and `curvature`. Since $\mathrm{NLL}'$ never decreases, the sign of `slope` says on which side of the root `beta` lies: `beta` becomes the new `lo` if `slope < 0` and the new `hi` otherwise, so the bracket shrinks around the root.
3. Take the Newton step `beta - slope / curvature` if it lands strictly inside the new bracket, and bisect the bracket otherwise (also when `curvature` is 0).
4. Stop when the step is at most $10^{-15}$ times `beta`, and return `1 / beta`.

**The example.** Every row is a permutation of $(3, 0, 0)$, so with $p = e^{3\beta}/(e^{3\beta} + 2)$ every $`\mathbb{E}_\beta[z_i]`$ equals $3p$; the labelled logits are 3 in four rows and 0 in the last, so $\mathrm{NLL}'(\beta) = 15p - 12$. It vanishes at $p = 4/5$, that is $e^{3\beta} = 8$ and $\beta = \ln 2$. The fitted confidence equals the accuracy $4/5$, so the ECE drops to 0. `fit_temperature` gets there by Newton steps alone:

```text
NLL'(0) = -7 < 0 < 3 = NLL'(inf), and NLL'(1) = 1.64 >= 0: no doubling, lo = 0, hi = 1, beta = 0.5
beta = 0.5           NLL' = -1.63      ->  lo = 0.5          Newton step to 0.669613
beta = 0.669613      NLL' = -0.173     ->  lo = 0.669613     Newton step to 0.692668
beta = 0.692668      NLL' = -0.00345   ->  lo = 0.692668     Newton step to 0.69314697
beta = 0.69314697    NLL' = -1.5e-6    ->  lo = 0.69314697   Newton step to 0.693147180560
two more steps move beta by 4e-14 and 2e-16, below 1e-15 * beta: T = 1 / beta = 1.4426950408889634
```

**What scaling does to the metrics.** The synthetic 10-class set of the checks, whose logits are 2.5 times too large, shows it. Fitted on 2000 held-out rows, $T = 2.571$. On 2000 test rows with 15 bins, ECE falls from 0.223 to 0.023 and ACE from 0.045 to 0.012, while the accuracy of 0.6125 cannot change. ACE starts lower because most of its $KR$ bins hold the small probabilities of classes that are not predicted, whose gaps are small in absolute terms.

</details>

### 追问

- **单个十类样本的损失范围。** 预测正确时，$`p_y`$ 是十个和为 1 的概率里最大的，所以 $p_y \ge 1/10$，交叉熵 $-\log p_y$ 落在 $[0, \ln 10]$ 内，约为 $[0, 2.303]$。预测错误时，另有某个类别满足 $p_j \ge p_y$，所以 $2p_y \le 1$，损失至少是 $\ln 2 \approx 0.693$，没有上界。因此损失低于 $\ln 2$ 说明预测一定正确，高于 $\ln 10$ 说明预测一定错误。
- **`n_bins` 变化时 ACE 为什么会漂移、跳动，怎么平滑。** 每个桶的差距是一个噪声项的绝对值。桶里有 $m = n/R$ 个样本时，这个噪声只按 $1/\sqrt{m}$ 的速度变小，所以即使概率完全校准，得分也大于 0，而且大致按 $\sqrt{R}$ 增长：在 2000 行已校准的测试数据上，$`R = 10`$ 时为 0.009，$`R = 100`$ 时为 0.031。桶边界扫过单个样本或并列块时，还会带来跳变。平滑的办法：让每个桶的样本数保持在几百个；对多个 $R$ 或多次 bootstrap 重采样取平均；再和*噪声底*（noise floor）比较，噪声底的求法是从模型自己的概率里重新抽取标签再算 ACE。缩放之后，测得的 0.012 落在噪声底的范围之内；缩放之前的 0.045 则远高于它。
- **准确的模型配等宽桶。** 准确率为 99% 时，几乎所有置信度都落在 $(0.9, 1]$，ECE 基本上就是这一个桶的差距，其他桶各自只有寥寥几个样本。等数量的桶把分辨率用在预测真正集中的地方。
- **一个温度修不好的情况。** $T$ 对所有类别做同样的缩放。如果模型对某些数字过于自信、对另一些数字又不够自信，就需要按类别设参数：*向量缩放*（vector scaling）给每个类别一个温度和一个偏置，*矩阵缩放*（matrix scaling）对 logits 做一个仿射变换，拟合方式相同，都在留出数据上进行。矩阵缩放有 $K^2 + K$ 个参数，留出集很小时容易过拟合。

<details>
<summary>English Original</summary>

- **The loss of one 10-class example.** If the prediction is right, $p_y$ is the largest of ten probabilities that sum to 1, so $p_y \ge 1/10$ and the cross-entropy $-\log p_y$ lies in $[0, \ln 10]$, about $[0, 2.303]$. If it is wrong, another class has $p_j \ge p_y$, so $2p_y \le 1$ and the loss is at least $\ln 2 \approx 0.693$, with no upper bound. A loss below $\ln 2$ certifies a right prediction and one above $\ln 10$ a wrong one.
- **Why ACE drifts and jumps as `n_bins` changes, and how to smooth it.** Each bin's gap is the absolute value of a noise term whose size falls only like $1/\sqrt{m}$ for $m = n/R$ examples per bin, so even calibrated probabilities score above 0, and the score grows roughly like $\sqrt{R}$: 0.009 at $R = 10$ and 0.031 at $R = 100$ on the 2000 calibrated test rows. Moving bin edges across single examples and tie blocks adds jumps. Keep $m$ in the hundreds, average over several $R$ or bootstrap resamples, and compare with the floor obtained by redrawing the labels from the model's own probabilities: after scaling, the measured 0.012 lies inside that floor, while before scaling 0.045 is far above it.
- **Equal-width bins on an accurate model.** At 99% accuracy almost every confidence falls in $(0.9, 1]$, so ECE is essentially the gap of one bin, and the other bins hold a handful of examples each. Equal-count bins spend their resolution where the predictions are.
- **What one temperature cannot fix.** $T$ rescales every class alike, so a model that is overconfident on some digits and underconfident on others needs per-class parameters: *vector scaling* (a temperature and a bias per class) or *matrix scaling* (an affine map of the logits), fitted the same way on held-out data, where the $K^2 + K$ parameters of matrix scaling can overfit a small held-out set.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random

import numpy as np

# ---- the examples of the statement
probs_ex = [[0.10, 0.85, 0.05], [0.50, 0.30, 0.20], [0.25, 0.35, 0.40], [0.60, 0.10, 0.30], [0.05, 0.90, 0.05],
            [0.45, 0.45, 0.10]]
labels_ex = [1, 0, 0, 2, 1, 1]
assert math.isclose(expected_calibration_error(probs_ex, labels_ex, n_bins=5), 0.2)
probs_ace = [[0.70, 0.20, 0.10], [0.20, 0.50, 0.30], [0.20, 0.30, 0.50], [0.60, 0.30, 0.10], [0.10, 0.10, 0.80]]
labels_ace = [0, 1, 0, 1, 2]
assert math.isclose(adaptive_calibration_error(probs_ace, labels_ace, n_bins=2), 2.2 / 15)
logits_ex = [[3.0, 0.0, 0.0], [0.0, 3.0, 0.0], [0.0, 0.0, 3.0], [3.0, 0.0, 0.0], [0.0, 3.0, 0.0]]
labels_t = [0, 1, 2, 0, 2]
T = fit_temperature(logits_ex, labels_t)
assert math.isclose(T, 1 / math.log(2), rel_tol=1e-12)
before = expected_calibration_error(softmax(logits_ex), labels_t)
assert math.isclose(before, math.exp(3) / (math.exp(3) + 2) - 0.8) and round(before, 4) == 0.1094
assert expected_calibration_error(softmax(logits_ex, T), labels_t) < 1e-12

# ---- edge cases and errors
for bad_call in (lambda: expected_calibration_error([], [], 10),
                 lambda: expected_calibration_error(probs_ex, labels_ex, 0),
                 lambda: adaptive_calibration_error(probs_ace, labels_ace, 0),
                 lambda: adaptive_calibration_error(probs_ace, labels_ace, 6),
                 lambda: fit_temperature([], []),
                 lambda: fit_temperature([[2.0, 0.0], [0.0, 2.0]], [0, 1]),        # all right: T -> 0
                 lambda: fit_temperature([[2.0, 0.0], [0.0, 2.0]], [1, 0])):       # worse than uniform: T -> inf
    try:
        bad_call()
        raise AssertionError("expected ValueError")
    except ValueError:
        pass
assert expected_calibration_error([[0.5, 0.5]], [1], 2) == 0.5                      # tie: class 0 is predicted
assert math.isclose(adaptive_calibration_error(probs_ace, labels_ace, 1),             # one bin: |mean h - mean p|
                    sum(abs(sum(y == k for y in labels_ace) / 5 - sum(r[k] for r in probs_ace) / 5)
                        for k in range(3)) / 3)


# ---- brute forces written from the definitions, bin by bin, and a NumPy version of ACE
def ece_brute(probs, labels, n_bins):
    n = len(probs)
    conf = [max(row) for row in probs]
    pred = [min(range(len(row)), key=lambda c: (-row[c], c)) for row in probs]
    ans = 0.0
    for m in range(n_bins):
        members = [i for i in range(n) if (m / n_bins < conf[i] or m == 0) and conf[i] <= (m + 1) / n_bins]
        if members:
            acc = sum(pred[i] == labels[i] for i in members) / len(members)
            avg = sum(conf[i] for i in members) / len(members)
            ans += len(members) / n * abs(acc - avg)
    return ans


def ace_brute(probs, labels, n_bins):
    n, n_classes = len(probs), len(probs[0])
    ans = 0.0
    for k in range(n_classes):
        values = sorted(probs[i][k] for i in range(n))
        rate = {v: sum(labels[i] == k for i in range(n) if probs[i][k] == v)
                / sum(probs[i][k] == v for i in range(n)) for v in values}
        for r in range(n_bins):
            positions = [j for j in range(n) if r * n // n_bins <= j < (r + 1) * n // n_bins]
            acc = sum(rate[values[j]] for j in positions) / len(positions)
            avg = sum(values[j] for j in positions) / len(positions)
            ans += len(positions) / n * abs(acc - avg) / n_classes
    return ans


def ace_numpy(probs, labels, n_bins):
    p = np.array(probs, dtype=np.float64)  # (n, K)
    n, n_classes = p.shape
    hits = (np.array(labels)[:, None] == np.arange(n_classes)).astype(np.float64)  # (n, K)
    starts = np.arange(n_bins) * n // n_bins  # (n_bins,)
    ans = 0.0
    for k in range(n_classes):
        values, block, counts = np.unique(p[:, k], return_inverse=True, return_counts=True)  # (n_blocks,) each
        rate = np.bincount(block, weights=hits[:, k]) / counts  # (n_blocks,)
        gap = np.repeat(rate, counts) - np.repeat(values, counts)  # (n,), in sorted order
        ans += np.abs(np.add.reduceat(gap, starts)).sum()
    return ans / (n_classes * n)


def random_case(rng, n, n_classes, total):
    probs = []
    for _ in range(n):
        cuts = sorted(rng.randint(0, total) for _ in range(n_classes - 1))
        parts = [b - a for a, b in zip([0] + cuts, cuts + [total])]
        probs.append([c / total for c in parts])    # multiples of 1 / total: many ties and many exact edges
    return probs, [rng.randrange(n_classes) for _ in range(n)]


rng = random.Random(0)
for _ in range(400):
    n, n_classes = rng.randint(1, 40), rng.randint(2, 6)
    probs, labels = random_case(rng, n, n_classes, rng.choice([10, 20, 100, 10_000]))
    m_bins, n_bins = rng.randint(1, 20), rng.randint(1, n)
    assert math.isclose(expected_calibration_error(probs, labels, m_bins), ece_brute(probs, labels, m_bins),
                        abs_tol=1e-12)
    a = adaptive_calibration_error(probs, labels, n_bins)
    assert math.isclose(a, ace_brute(probs, labels, n_bins), abs_tol=1e-12)
    assert math.isclose(a, ace_numpy(probs, labels, n_bins), abs_tol=1e-12)
    perm = rng.sample(range(n), n)                   # the tie rule makes ACE independent of the row order
    assert math.isclose(a, adaptive_calibration_error([probs[i] for i in perm], [labels[i] for i in perm], n_bins),
                        abs_tol=1e-12)


# ---- without the tie rule the Part 2 example has two answers, depending on the row order
def ace_row_order(probs, labels, n_bins):
    n, n_classes = len(probs), len(probs[0])
    total = 0.0
    for k in range(n_classes):
        order = sorted(range(n), key=lambda i: (probs[i][k], i))
        for r in range(n_bins):
            members = order[r * n // n_bins:(r + 1) * n // n_bins]
            total += abs(sum(labels[i] == k for i in members) - sum(probs[i][k] for i in members))
    return total / (n_classes * n)


swap = lambda xs: [xs[0], xs[2], xs[1], xs[3], xs[4]]                       # rows 1 and 2 trade places
assert math.isclose(ace_row_order(probs_ace, labels_ace, 2), 2.8 / 15)
assert math.isclose(ace_row_order(swap(probs_ace), swap(labels_ace), 2), 3.2 / 15)
assert math.isclose(adaptive_calibration_error(swap(probs_ace), swap(labels_ace), 2), 2.2 / 15)

# ---- edges built by a running sum misplace a confidence that sits on an edge
running, edge = [], 0.0
for _ in range(9):
    edge += 0.1
    running.append(edge)
assert running[7] == 0.7999999999999999 and bisect.bisect_left(running, 0.8) == 8      # (0.8, 0.9]: wrong bin
assert bisect.bisect_left([b / 10 for b in range(1, 10)], 0.8) == 7                    # (0.7, 0.8]


# ---- Part 3: the fitted T against a bounded scalar search on the NLL itself
from scipy.optimize import minimize_scalar


def nll(logits, labels, temperature):
    total = 0.0
    for row, y in zip(logits, labels):
        top = max(row)
        total += math.log(sum(math.exp((z - top) / temperature) for z in row)) - (row[y] - top) / temperature
    return total / len(logits)


n_fitted = 0
for _ in range(60):
    n, n_classes = rng.randint(2, 40), rng.randint(2, 5)
    logits = [[rng.gauss(0.0, 3.0) for _ in range(n_classes)] for _ in range(n)]
    labels = [max(range(n_classes), key=lambda k: row[k] + rng.gauss(0.0, 2.0)) for row in logits]
    grid = [nll(logits, labels, math.exp(u / 4)) for u in range(-40, 41)]          # T from e^-10 to e^10
    try:
        T = fit_temperature(logits, labels)
    except ValueError:                                 # then the NLL keeps falling towards one end
        assert grid.index(min(grid)) in (0, len(grid) - 1)
        continue
    n_fitted += 1
    search = minimize_scalar(lambda u: nll(logits, labels, math.exp(u)), bounds=(-10.0, 10.0), method="bounded",
                             options={"xatol": 1e-10})
    assert math.isclose(T, math.exp(search.x), rel_tol=1e-6)
    assert nll(logits, labels, T) <= min(grid) + 1e-12
assert n_fitted > 30


# ---- Part 3: an overconfident 10-class model, softmax(z) calibrated by construction but 2.5 * z reported
def mnist_like(rng, n, n_classes=10, overconfidence=2.5):
    logits, labels = [], []
    for _ in range(n):
        z = [rng.gauss(0.0, 2.0) for _ in range(n_classes)]
        z[rng.randrange(n_classes)] += 3.0
        top = max(z)
        labels.append(rng.choices(range(n_classes), weights=[math.exp(v - top) for v in z])[0])
        logits.append([overconfidence * v for v in z])
    return logits, labels


data_rng = random.Random(7)
val_logits, val_labels = mnist_like(data_rng, 2000)
test_logits, test_labels = mnist_like(data_rng, 2000)
T = fit_temperature(val_logits, val_labels)
raw, scaled = softmax(test_logits), softmax(test_logits, T)
assert all(r.index(max(r)) == s.index(max(s)) for r, s in zip(raw, scaled))      # the accuracy cannot change
assert sum(r.index(max(r)) == y for r, y in zip(raw, test_labels)) == 1225       # 0.6125
quoted = (T, expected_calibration_error(raw, test_labels, 15), expected_calibration_error(scaled, test_labels, 15),
          adaptive_calibration_error(raw, test_labels, 15), adaptive_calibration_error(scaled, test_labels, 15))
assert all(abs(a - b) < 5e-4 for a, b in zip(quoted, (2.571, 0.223, 0.023, 0.045, 0.012)))

# ---- follow-up: the loss of one 10-class example, right or wrong
uniform, half = [0.1] * 10, [0.5, 0.5] + [0.0] * 8
assert uniform.index(max(uniform)) == 0 and math.isclose(-math.log(uniform[0]), math.log(10))   # right, at the top
assert half.index(max(half)) == 0 and math.isclose(-math.log(half[1]), math.log(2))             # wrong, at the bottom
for _ in range(5000):
    weights = [rng.gammavariate(rng.choice([0.05, 0.3, 1.0, 5.0]), 1.0) for _ in range(10)]
    p = [w / sum(weights) for w in weights]
    y = rng.randrange(10)
    if p[y] > 0.0 and p.index(max(p)) == y:
        assert -math.log(p[y]) <= math.log(10) + 1e-12
    elif p[y] > 0.0:
        assert -math.log(p[y]) >= math.log(2) - 1e-12

# ---- follow-up: calibrated probabilities still score above 0, more so with more bins
calibrated = softmax(test_logits, 2.5)
curve = [adaptive_calibration_error(calibrated, test_labels, R) for R in (5, 10, 20, 50, 100)]
assert curve == sorted(curve) and 2.5 < curve[4] / curve[1] < 4.0
assert abs(curve[1] - 0.009) < 5e-4 and abs(curve[4] - 0.031) < 5e-4


def ace_floor(probs, n_bins, rng, n_draws=20):
    """Range of ACE when the labels are redrawn from probs itself, so that probs is calibrated by construction."""
    draws = [adaptive_calibration_error(probs, [rng.choices(range(len(row)), weights=row)[0] for row in probs],
                                        n_bins) for _ in range(n_draws)]
    return min(draws), max(draws)


lo, hi = ace_floor(scaled, 15, random.Random(3))
assert lo < adaptive_calibration_error(scaled, test_labels, 15) < hi            # after scaling: inside the floor
lo, hi = ace_floor(raw, 15, random.Random(3))
assert adaptive_calibration_error(raw, test_labels, 15) > 5 * hi                # before scaling: far above it
```

</details>

</details>
