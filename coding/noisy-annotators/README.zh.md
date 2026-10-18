# 含噪标注者

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| ML 编程 · Python | ★★★★☆ | 中等 | MLE · RS · RE | label-noise, evaluation, f1, auroc, numpy | 4 个部分 |
<!-- meta:end -->

## 题目

这是一个二分类问题，每个样本的真实类别取值于 `{0, 1}`。`X_train` 是形状为 `(2000, 30)` 的浮点数组，
每一行是一个训练样本，它们的真实类别没有给出。取而代之的是 $A = 6$ 个标注者给它们打的分：`scores` 是形状为
`(2000, 6)` 的浮点数组，`scores[i, j]` 是标注者 `j` 认为样本 `i` 属于类别 1 的置信度（confidence），取值于
$[0, 1]$ 并以 0.1 为步长记录；如果标注者 `j` 没有给样本 `i` 打分，则为 `nan`。每个样本至少有一个分数。
训练样本中有一个子集带有可信的标签，称为*金标准样本*（gold items）：形状为 `(300,)` 的 `gold_idx` 是它们的
行下标，`y_gold` 是它们的真实类别，而且每个标注者都给每个金标准样本打了分。`X_test` 和 `y_test`，形状分别为
`(1000, 30)` 和 `(1000,)`，是一个留出的测试集及其真实类别。标注者中有少数不可靠：有的打分接近随机，
有的系统性地偏向某一个类别。

```python
import numpy as np
from sklearn.datasets import make_classification
from sklearn.linear_model import LogisticRegression

N_TRAIN, N_TEST, N_FEATURES, N_ANNOTATORS, N_GOLD = 2000, 1000, 30, 6, 300


def make_dataset(seed):
    """Returns (X_train, scores, gold_idx, y_gold, X_test, y_test, y_train_true), built deterministically
    from seed. scores: (2000, 6) in [0, 1], nan where an annotator did not score an item. gold_idx and
    y_gold: (300,). y_train_true: (2000,), the true class of every training item; use it only to check
    an answer, never to build a label."""
    rng = np.random.default_rng(seed)
    X, y = make_classification(n_samples=N_TRAIN + N_TEST, n_features=N_FEATURES, n_informative=20,
                               n_redundant=5, n_clusters_per_class=2, class_sep=1.6, flip_y=0.01,
                               random_state=seed)
    X_train, X_test = X[:N_TRAIN], X[N_TRAIN:]
    y_train, y_test = y[:N_TRAIN], y[N_TRAIN:]

    # annotator j sees the class through gaussian noise, and its confidence is the sigmoid of what it sees
    strength = np.array([2.0, 1.7, 1.4, 1.2, 1.7, 1.7])  # (A,)
    offset = np.array([0.0, 0.0, 0.0, 0.0, 0.0, -2.5])  # (A,), warning: annotator 5 is shifted towards 0
    latent = (2 * y_train[:, None] - 1) * strength + offset + rng.normal(size=(N_TRAIN, N_ANNOTATORS))  # (n, A)
    scores = np.round(1 / (1 + np.exp(-latent)), 1)  # (n, A), in steps of 0.1
    spam = rng.random(N_TRAIN) < 0.8  # (n,), warning: annotator 4 answers at random on 80% of the items
    scores[spam, 4] = rng.integers(0, 11, size=spam.sum()) / 10

    # every item is scored by 1 to 3 annotators, every gold item by all of them
    gold_idx = rng.choice(N_TRAIN, size=N_GOLD, replace=False)  # (g,)
    scored = np.zeros((N_TRAIN, N_ANNOTATORS), dtype=bool)  # (n, A)
    for i in range(N_TRAIN):
        scored[i, rng.choice(N_ANNOTATORS, size=rng.integers(1, 4), replace=False)] = True
    scored[gold_idx] = True
    scores[~scored] = np.nan
    return X_train, scores, gold_idx, y_train[gold_idx], X_test, y_test, y_train
```

分数 $s$ 在*阈值*（threshold）$`t`$ 下的*硬标签*（hard label）定义为：$`s \ge t`$ 时为 1，否则为 0；
除非某个 Part 另有说明，阈值都取 0.5。把 $n$ 个样本的硬标签与真实类别对比，得到*真正例*（true positive，
TP：类别 1，标签 1）、*假正例*（false positive，FP：类别 0，标签 1）和*假负例*（false negative，FN：
类别 1，标签 0）。*精确率*（precision）是 TP / (TP + FP)，*召回率*（recall）是 TP / (TP + FN)，
*F1 分数*（F1 score）是二者的调和平均：

```math
F_1 = \frac{2 \cdot \mathrm{precision} \cdot \mathrm{recall}}{\mathrm{precision} + \mathrm{recall}} = \frac{2\,\mathrm{TP}}{2\,\mathrm{TP} + \mathrm{FP} + \mathrm{FN}} .
```

使用右边的形式。它只在 TP = FP = FN = 0（没有类别 1 的样本，也没有标签 1）时没有定义，此时返回 `nan`。

*AUROC*（area under the receiver operating characteristic curve，ROC 曲线下面积）的定义如下：给定分数
$s_0, \dots, s_{n-1}$ 和真实类别 $y_0, \dots, y_{n-1}$，其中有 $P$ 个类别 1 的样本（*正例*，positives）和
$N$ 个类别 0 的样本（*负例*，negatives），AUROC 是所有（正例，负例）对中正例分数更高的比例，平局算一半：

```math
\mathrm{AUROC} = \frac{1}{P N} \sum_{i \,:\, y_i = 1} \; \sum_{k \,:\, y_k = 0} \Bigl( \mathbb{1}[s_i > s_k] + \tfrac{1}{2} \, \mathbb{1}[s_i = s_k] \Bigr) .
```

它等于真正例率 TP / $P$ 对假正例率 FP / $N$ 这条曲线下的面积，曲线由阈值从高于最大分数一直降到最小分数的
过程描出。当 $P = 0$ 或 $N = 0$ 时它没有定义，此时返回 `nan`。

下面的例子都用这个 12 个样本、4 个标注者的矩阵，其中 `-` 表示 `nan`；样本 0 到 7 是金标准样本，最后一列是
它们的真实类别。

```text
item   ann0  ann1  ann2  ann3   gold
  0     0.9   0.8   0.9   0.4    1
  1     0.8   0.9   0.6   0.3    1
  2     0.7   0.4   0.2   0.3    1
  3     0.6   0.7   0.0   0.2    1
  4     0.6   0.2   0.8   0.1    0
  5     0.3   0.5   0.4   0.1    0
  6     0.2   0.1   0.3   0.0    0
  7     0.1   0.0   0.1   0.0    0
  8      -     -    0.7    -
  9     0.7    -     -    0.3
 10      -    0.3   0.6    -
 11     0.5    -     -    0.3
```

### Part 1 —— 在金标准样本上评估每个标注者

**(a)** 实现硬标签在给定阈值下的 F1 分数。

**(b)** 按定义实现 AUROC，把每个正例与每个负例比较一次。

**(c)** 用秩（rank）在 $O(n \log n)$ 时间内算出同一个 AUROC。一个分数的*秩*是把 $n$ 个分数按升序排列后
它所在的位置（从 1 到 $n$）；并列的分数都取它们所占位置的平均值。

**(d)** 找出使某个标注者在金标准样本上 F1 分数最大的阈值：把它的每个不同的分数值都当作阈值试一遍，保留最好的
那个，并列时取最小的。

然后说明一个标注者的（0.5 处的 F1，AUROC）这一对数值说明了它的什么情况，以及什么时候应该丢弃它的标签，
而不是给它换一个阈值。

```py
def f1_at_threshold(y_true: np.ndarray, score: np.ndarray, threshold: float = 0.5) -> float:
    """y_true: (n,) int in {0, 1}. score: (n,) float. Returns the F1 score of the hard labels
    score >= threshold, or nan when TP + FP + FN == 0."""

def auroc_pairwise(y_true: np.ndarray, score: np.ndarray) -> float:
    """Returns the AUROC of score against y_true by comparing all P * N (positive, negative) pairs,
    or nan when P == 0 or N == 0."""

def auroc_rank(y_true: np.ndarray, score: np.ndarray) -> float:
    """Same contract as auroc_pairwise, in O(n log n) time."""

def best_threshold(y_true: np.ndarray, score: np.ndarray) -> float:
    """Returns the t among the distinct values of score that maximises f1_at_threshold(y_true, score, t),
    the smallest such t on a tie."""
```

在例子的金标准样本上：

| 标注者 | 0.5 处的 F1 | AUROC | `best_threshold` | 该阈值处的 F1 |
| --- | --- | --- | --- | --- |
| 0 | 8/9 ≈ 0.889 | 15.5/16 ≈ 0.969 | 0.6 | 8/9 ≈ 0.889 |
| 1 | 6/8 = 0.75 | 15/16 ≈ 0.938 | 0.4 | 8/9 ≈ 0.889 |
| 2 | 4/7 ≈ 0.571 | 8/16 = 0.5 | 0.0 | 8/12 ≈ 0.667 |
| 3 | 0 | 16/16 = 1 | 0.2 | 1 |

以标注者 0 为例：0.5 处的硬标签是 `[1, 1, 1, 1, 1, 0, 0, 0]`，所以 TP = 4、FP = 1、FN = 0，F1 = 8/9。
计算 AUROC 时，分数为 0.6 的正例与分数为 0.6 的负例打平，并胜过其余三个负例；另外三个正例胜过全部四个负例：
(4 + 4 + 4 + 3.5) / 16。排序后，八个分数 0.1、0.2、0.3、0.6、0.6、0.7、0.8、0.9 的秩依次是
1、2、3、4.5、4.5、6、7、8，正例占据的秩是 8、7、6 和 4.5。

### Part 2 —— 聚合投票，在没有金标准时给标注者打分

**(a)** 实现加权投票。每个给样本 `i` 打过分的标注者 `j`，按它自己的阈值 `thresholds[j]` 投出它的硬标签，
权重为 `weights[j]`（`weights` 为 `None` 时每个标注者的权重都是 1）。如果投 1 的总权重严格大于投 0 的总权重，
样本得到标签 1，否则得到标签 0，所以平局归 0。投票者总权重为 0 的样本没有标签。

**(b)** 不用金标准给标注者打分。标注者 `j` 的*同伴参照*（peer reference）是其余各列（各自按自己的阈值）
不加权的 `aggregate_labels`。`j` 的*同伴 AUROC*（peer AUROC）是 `j` 的分数相对于它的同伴参照的 AUROC，
只在 `j` 打过分、且有同伴参照的样本上计算。

**(c)** 当 `metric[j]` 比 `metric` 的 `A` 个值的均值低出一个标准差以上时，标记标注者 `j`（标准差取总体
标准差，即 `np.std` 的算法）。

```py
def aggregate_labels(scores: np.ndarray, thresholds: np.ndarray,
                     weights: np.ndarray | None = None) -> tuple[np.ndarray, np.ndarray]:
    """scores: (n, A), nan where missing. thresholds: (A,). weights: (A,) or None (all ones).
    Returns (labels, has_label), both (n,): labels[i] is 1 iff the weight voting 1 is strictly larger
    than the weight voting 0; has_label[i] is False iff the voters of item i have total weight 0."""

def peer_auroc(scores: np.ndarray, thresholds: np.ndarray) -> np.ndarray:
    """scores: (n, A), nan where missing. thresholds: (A,). Returns the peer AUROC of every annotator,
    shape (A,), nan where it is undefined."""

def flag_annotators(metric: np.ndarray) -> np.ndarray:
    """metric: (A,). Returns (A,) bool, True where metric[j] < mean(metric) - std(metric)."""
```

所有阈值都取 0.5 时，`aggregate_labels` 在例子上返回 `[1, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0]`；
样本 3、4、9、10、11 是平局。`peer_auroc` 返回约 `[1.0, 0.70, 0.58, 0.83]`；无论用这些值，还是用 Part 1
的金标准 AUROC，`flag_annotators` 都只标记标注者 2。

### Part 3 —— 过滤、重设阈值、重新训练

实现 `select_annotators`：对各标注者在金标准样本上的 AUROC 应用 `flag_annotators`，以此标记标注者；没有被
标记的标注者取 Part 1(d) 在金标准样本上找到的阈值，被标记的取阈值 0.5。然后丢弃被标记的列，把剩下的列按各自
的阈值聚合，再丢弃没有得到标签的样本。在剩下的 `(X_train, label)` 数据对上训练
`sklearn.linear_model.LogisticRegression(max_iter=2000)`，并在测试集上用三个数评估它：硬标签
`predict_proba(X_test)[:, 1] >= 0.5` 的准确率和 F1 分数，以及 `predict_proba(X_test)[:, 1]` 的 AUROC。
把它与一个基线比较：基线用同样的方式训练，标签是全部六个标注者在阈值 0.5 下由 `aggregate_labels` 得到的。

```py
def select_annotators(scores_gold: np.ndarray, y_gold: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
    """scores_gold: (g, A), no nan. y_gold: (g,). Returns (flagged, thresholds), both (A,): flagged by
    flag_annotators on the gold AUROCs; thresholds[j] is best_threshold on the gold items if j is not
    flagged, 0.5 if it is."""

def fit_and_evaluate(X_train: np.ndarray, labels: np.ndarray, has_label: np.ndarray,
                     X_test: np.ndarray, y_test: np.ndarray) -> tuple[float, float, float]:
    """Fits LogisticRegression(max_iter=2000) on X_train[has_label], labels[has_label]. Returns
    (accuracy, F1, AUROC) on the test set: accuracy and F1 of the hard labels predict_proba[:, 1] >= 0.5,
    AUROC of predict_proba[:, 1]."""
```

在例子上，`select_annotators` 标记 `[False, False, True, False]`，返回阈值 `[0.6, 0.4, 0.5, 0.2]`。
把第 0、1、3 列按各自的阈值聚合后，样本 0 到 3 和样本 9 得到标签 1，样本 4 到 7、10 和 11 得到标签 0：
样本 2、3 现在与金标准标签一致，而只有标注者 2 打过分的样本 8 没有标签。

### Part 4 —— 不丢样本的加权投票

丢弃一列，也会丢掉所有只被被丢弃的标注者打过分的样本。改为保留全部六列，沿用 Part 3 的阈值，并给投票加权。
假设标注者 `j` 的硬标签以概率 $r_j$ 等于真实类别，且与其他标注者相互独立，两个类别的先验概率相等。推导出
权重 $w_j$，使得 `aggregate_labels(scores, thresholds, w)` 对每个样本返回给定其投票后更可能的那个类别，并实现
它；对 $r_j \le 0.5$ 的标注者权重取 0。在金标准样本上用加一平滑（add-one smoothing）估计
$r_j = (c_j + 1) / (g + 2)$，其中 $c_j$ 是标注者 `j` 的硬标签等于金标准标签的金标准样本数，而 $g$ 是金标准
样本总数。按 Part 3 的方式训练、评估，并比较两条流水线：测试指标，以及有标签的训练样本数。

```py
def reliability_weights(r: np.ndarray) -> np.ndarray:
    """r: (A,), each in (0, 1). Returns the weights, shape (A,), each >= 0 and 0 where r <= 0.5."""
```

在例子上 $r = (0.8, 0.8, 0.6, 0.9)$，`reliability_weights` 返回约 `[1.39, 1.39, 0.41, 2.20]`。用这些权重
聚合全部四列得到 `[1, 1, 1, 1, 0, 0, 0, 0, 1, 1, 0, 1]`：样本 8 保住了标签；样本 11 上标注者 0 投 0、
标注者 3 投 1，现在归标注者 3，而不再是平局。

## 参考解答

<details>
<summary>展开参考解答</summary>

有两点值得向面试官确认：F1 和 AUROC 是对每个标注者相对金标准计算，还是对最终的分类器计算，或者两者都要
（本文两者都做，分别在 Part 1 和 Part 3）；以及指标没有定义时返回什么（本文返回 `nan`，而 scikit-learn 的
`f1_score` 会返回 0 并给出警告，`roc_auc_score` 会直接报错）。

### Part 1

**(a)** F1 只需要混淆矩阵中的三个格子。$`2\,\mathrm{TP} / (2\,\mathrm{TP} + \mathrm{FP} + \mathrm{FN})`$
这种写法在没有任何标签 1 时（此时精确率是 0/0）仍有定义，并且对一个在含有正例的金标准样本上从不说 1 的标注者
给出 0。

```python
def f1_at_threshold(y_true: np.ndarray, score: np.ndarray, threshold: float = 0.5) -> float:
    """y_true: (n,) int in {0, 1}. score: (n,) float. Returns the F1 score of the hard labels
    score >= threshold, or nan when TP + FP + FN == 0."""
    # we count three cells of the confusion matrix as sums of products of 0/1 arrays
    # f1 = 2 * precision * recall / (precision + recall) = 2TP / (2TP + FP + FN),
    # and the right-hand side stays defined when nothing is labelled 1 (precision = 0/0)
    pred = (score >= threshold).astype(int)  # (n,), warning: >=, a score equal to the threshold is a 1
    tp = np.sum(pred * y_true)
    fp = np.sum(pred * (1 - y_true))
    fn = np.sum((1 - pred) * y_true)
    if tp + fp + fn == 0:
        return np.nan  # no item of class 1 and no label 1, f1 is 0/0
    return 2 * tp / (2 * tp + fp + fn)
```

**(b)** 把 $P$ 个正例分数排成一列，把 $N$ 个负例分数排成一行，广播（broadcasting）一次就得到整张比较表，
时间和内存都是 $O(PN)$。

```python
def auroc_pairwise(y_true: np.ndarray, score: np.ndarray) -> float:
    """Returns the AUROC of score against y_true by comparing all P * N (positive, negative) pairs,
    or nan when P == 0 or N == 0."""
    pos = score[y_true == 1]  # (P,)
    neg = score[y_true == 0]  # (N,)
    if len(pos) == 0 or len(neg) == 0:
        return np.nan  # warning: sklearn's roc_auc_score raises here
    wins = pos[:, None] > neg[None, :]  # (P, 1) > (1, N) => (P, N)
    ties = pos[:, None] == neg[None, :]  # (P, N)
    return np.mean(wins + 0.5 * ties)  # (P, N) => (), the mean over the P * N pairs
```

**(c)** 排一次序就能代替这张表：正例的秩之和已经替每个正例数出了排在它下面的负例。结果就是 Mann–Whitney
$U$ 统计量除以 $PN$；`np.unique` 一次调用就完成排序，并把并列的分数分成组。

```python
def auroc_rank(y_true: np.ndarray, score: np.ndarray) -> float:
    """Same contract as auroc_pairwise, in O(n log n) time."""
    n_pos = np.sum(y_true)
    n_neg = len(y_true) - n_pos
    if n_pos == 0 or n_neg == 0:
        return np.nan
    # we rank the n scores from 1 (smallest) to n, tied scores sharing the mean of their positions
    # rank of a positive p = (# scores below p) + 1/2 * (# other scores tied with p) + 1
    # its negative part, (# negatives below p) + 1/2 * (# negatives tied with p), is p's term in the pairwise sum U
    # its positive part, summed over all positives, gives 1 per pair of positives (one is below the other,
    # or 1/2 each on a tie), P(P - 1)/2 in total, plus the 1 of every positive itself, P in total
    # so U = (sum of the ranks of the positives) - P(P + 1)/2, and AUROC = U / (P * N)
    _, inverse, counts = np.unique(score, return_inverse=True, return_counts=True)  # (u,) sorted, (n,), (u,)
    n_below = np.cumsum(counts) - counts  # (u,), scores strictly below each distinct value
    mean_rank = n_below + (counts + 1) / 2  # (u,), c tied scores hold positions n_below + 1 .. n_below + c
    rank = mean_rank[inverse]  # (u,) => (n,), warning: argsort of argsort ranks ties apart and breaks the 1/2
    u_stat = np.sum(rank * y_true) - n_pos * (n_pos + 1) / 2
    return u_stat / (n_pos * n_neg)
```

**(d)** 在两个相邻的不同分数之间，硬标签不变，F1 分数也就不变，所以只有这些不同的分数值值得当作阈值去试：
对 $u$ 个不同的值是 $O(un)$，这里最多 11 个。

```python
def best_threshold(y_true: np.ndarray, score: np.ndarray) -> float:
    """Returns the t among the distinct values of score that maximises f1_at_threshold(y_true, score, t),
    the smallest such t on a tie."""
    # we try every distinct score, since between two of them the hard labels do not change
    candidates = np.unique(score)  # (u,), increasing
    f1 = np.array([f1_at_threshold(y_true, score, t) for t in candidates])  # (u,), never nan: each t labels an item 1
    return candidates[np.argmax(f1)]  # argmax keeps the first maximum, the smallest threshold
```

**怎么解读这一对数值。** AUROC 只取决于分数的顺序，F1 只取决于每个分数落在阈值的哪一边。

- *AUROC 接近 0.5*：分数并没有按类别给样本排序，一个随机标注的标注者就会是这样，换什么阈值都救不回来。
  丢弃它的标签，或者给它一个接近 0 的权重（Part 4）。只看 F1 发现不了它：把每个样本都标成 1 就能得到
  F1 = $2P / (2P + N)$，类别平衡时是 2/3，这正是 `best_threshold` 为例子里的标注者 2 找到的结果（阈值 0.0）。
- *AUROC 高、F1 低*：顺序是对的，只是切点错了；这是一个对分数尺度用法不同的标注者，它的阈值没有校准
  （miscalibrated）。例子里的标注者 3 的 AUROC 为 1，0.5 处的 F1 为 0，而 0.2 处的 F1 为 1。应当在金标准
  样本上为它重设阈值，而不是丢弃它：它是排序最好的标注者之一。
- *两者都高*：保持原样。

在 `seed=0` 时，金标准 AUROC 约为 `[1.00, 0.99, 0.97, 0.95, 0.56, 0.99]`，0.5 处的 F1 约为
`[0.96, 0.97, 0.92, 0.90, 0.58, 0.49]`：标注者 4 大部分时候在随机标注，标注者 5 的排序和最好的标注者一样好，
分数却很少达到 0.5。`best_threshold` 把它的阈值移到 0.1。

### Part 2

**(a)** 每一票都是几个掩码（mask）的乘积：这个标注者给该样本打过分，并且它的分数落在自己阈值的相应一侧。

```python
def aggregate_labels(scores: np.ndarray, thresholds: np.ndarray,
                     weights: np.ndarray | None = None) -> tuple[np.ndarray, np.ndarray]:
    """scores: (n, A), nan where missing. thresholds: (A,). weights: (A,) or None (all ones).
    Returns (labels, has_label), both (n,): labels[i] is 1 iff the weight voting 1 is strictly larger
    than the weight voting 0; has_label[i] is False iff the voters of item i have total weight 0."""
    if weights is None:
        weights = np.ones(scores.shape[1])  # (A,)
    # we add the weight of every voter to the side of its hard label, a missing score votes for neither side
    voted = ~np.isnan(scores)  # (n, A)
    vote = scores >= thresholds  # (n, A) >= (A,) => (n, A), each annotator at its own threshold
    w_pos = np.sum(weights * (vote * voted), axis=1)  # (A,) * (n, A) => (n, A) => (n,)
    w_neg = np.sum(weights * (~vote * voted), axis=1)  # (n,), warning: nan >= t is False, a missing score must not vote 0
    labels = (w_pos > w_neg).astype(int)  # (n,), a tie goes to 0
    has_label = w_pos + w_neg > 0  # (n,), nobody scored it, or every voter has weight 0
    return labels, has_label
```

**(b)** 标注者 `j` 的参照不包含 `j` 自己的票。与同伴比较衡量的是一致程度而不是正确程度，但它不需要金标准，
而且用上了全部 2000 个样本，而不只是 300 个。

```python
def peer_auroc(scores: np.ndarray, thresholds: np.ndarray) -> np.ndarray:
    """scores: (n, A), nan where missing. thresholds: (A,). Returns the peer AUROC of every annotator,
    shape (A,), nan where it is undefined."""
    # we use the majority of the other annotators as a stand-in for the true class
    # warning: with two voters on an item, a majority that includes j's own vote lets j agree with itself
    n_annotators = scores.shape[1]
    peer_auc = np.full(n_annotators, np.nan)  # (A,)
    for j in range(n_annotators):
        reference, has_reference = aggregate_labels(np.delete(scores, j, axis=1), np.delete(thresholds, j))  # (n,), (n,)
        rows = ~np.isnan(scores[:, j]) & has_reference  # (n,), scored by j and by at least one peer
        peer_auc[j] = auroc_rank(reference[rows], scores[rows, j])
    return peer_auc
```

在 `seed=0` 时，同伴 AUROC 约为 `[0.84, 0.87, 0.84, 0.84, 0.55, 0.93]`。好的标注者在这里的分数比在金标准上
低，因为参照本身就有噪声；但标注者 4 同样清楚地显露出来，而标注者 5 没有受到惩罚：同伴的投票是拿来与它分数的
顺序比较的，而不是与它的硬标签比较。

**(c)** 切点相对于标注者群体而定，因此不需要任何常数。无论类别是否平衡，AUROC 的随机水平都是 0.5，所以像
0.6 这样的固定下限也说得过去。

```python
def flag_annotators(metric: np.ndarray) -> np.ndarray:
    """metric: (A,). Returns (A,) bool, True where metric[j] < mean(metric) - std(metric)."""
    # we compare with the pool's own mean and spread instead of a fixed cut
    # warning: in a pool that is all good but spread out, this still flags the lowest annotator
    return metric < metric.mean() - metric.std()  # (A,)
```

### Part 3

```python
def select_annotators(scores_gold: np.ndarray, y_gold: np.ndarray) -> tuple[np.ndarray, np.ndarray]:
    """scores_gold: (g, A), no nan. y_gold: (g,). Returns (flagged, thresholds), both (A,): flagged by
    flag_annotators on the gold AUROCs; thresholds[j] is best_threshold on the gold items if j is not
    flagged, 0.5 if it is."""
    # we drop on AUROC, which no threshold can repair, and re-threshold everyone else
    # warning: flagging on f1 would drop an annotator that ranks well but is miscalibrated
    auc = np.array([auroc_rank(y_gold, s) for s in scores_gold.T])  # (A,)
    flagged = flag_annotators(auc)  # (A,)
    best = np.array([best_threshold(y_gold, s) for s in scores_gold.T])  # (A,)
    return flagged, np.where(flagged, 0.5, best)  # (A,), (A,), warning: a random annotator's best threshold means nothing


def fit_and_evaluate(X_train: np.ndarray, labels: np.ndarray, has_label: np.ndarray,
                     X_test: np.ndarray, y_test: np.ndarray) -> tuple[float, float, float]:
    """Fits LogisticRegression(max_iter=2000) on X_train[has_label], labels[has_label]. Returns
    (accuracy, F1, AUROC) on the test set: accuracy and F1 of the hard labels predict_proba[:, 1] >= 0.5,
    AUROC of predict_proba[:, 1]."""
    clf = LogisticRegression(max_iter=2000)
    clf.fit(X_train[has_label], labels[has_label])  # warning: train only on the items that kept a label
    prob = clf.predict_proba(X_test)[:, 1]  # (m, 2) => (m,), column 1 is class 1 since classes_ is [0, 1]
    accuracy = np.mean((prob >= 0.5) == y_test)
    return accuracy, f1_at_threshold(y_test, prob), auroc_rank(y_test, prob)  # warning: AUROC needs prob, not hard labels
```

在 `seed=0` 时，基线在测试集上的准确率为 0.892，F1 为 0.880，AUROC 为 0.966。在金标准样本上做选择后，
标注者 4 被丢弃，标注者 5 的阈值移到 0.1；在保留了标签的 1895 个样本上训练的分类器达到 0.905、0.904 和
0.968。如果改用 F1 来标记，就会丢掉标注者 5。在下面检验的每个种子上，过滤都提高了准确率和 F1，而 AUROC 的
变化都小于 0.01。

AUROC 几乎不变，这正是标注者的错误只取决于真实类别时应有的结果。对聚合后的标签 $\tilde y$，记
$\rho_0 = P(\tilde y = 1 \mid y = 0)$ 和 $\rho_1 = P(\tilde y = 0 \mid y = 1)$，则
$`P(\tilde y = 1 \mid x) = (1 - \rho_1) P(y = 1 \mid x) + \rho_0 P(y = 0 \mid x) = \rho_0 + (1 - \rho_0 - \rho_1) P(y = 1 \mid x)`$，
只要 $\rho_0 + \rho_1 < 1$，它就是 $P(y = 1 \mid x)$ 的增函数。这类噪声标签保留了样本的顺序，移动的是阈值。
这里基线标签偏向 0（在 `seed=0` 时约 43% 是 1，而真实类别中是 50%），原因是标注者 5 和平局；所以基线分类器
对测试样本的排序几乎一样好，损失的是 0.5 切点处的准确率和 F1：这正是 Part 1 的模式，只是换到了分类器身上。

### Part 4

对一个投票者集合为 $V$、硬标签为 $v_j$ 的样本：真实类别为 1 时，投 1 的概率是 $r_j$；真实类别为 0 时，投 1
的概率是 $1 - r_j$；投 0 则正好相反。各票相互独立，所以

$$\log \frac{P(\mathrm{votes} \mid y = 1)}{P(\mathrm{votes} \mid y = 0)} = \sum\_{j \in V,\ v_j = 1} \log \frac{r_j}{1 - r_j} - \sum\_{j \in V,\ v_j = 0} \log \frac{r_j}{1 - r_j} .$$

先验相等时，类别 1 更可能当且仅当上式为正，这正是 `aggregate_labels` 的加权投票，权重
$w_j = \log(r_j / (1 - r_j))$，即标注者 `j` 判断正确的对数几率（log-odds）。这是 Dawid–Skene 思路的一步，
每个标注者只用一个准确率而不是一张混淆矩阵，并用金标准样本来估计它。

```python
def gold_reliability(scores_gold: np.ndarray, y_gold: np.ndarray, thresholds: np.ndarray) -> np.ndarray:
    """scores_gold: (g, A), no nan. y_gold: (g,). thresholds: (A,). Returns r, shape (A,):
    (number of gold items annotator j labels correctly at thresholds[j] + 1) / (g + 2)."""
    n_correct = np.sum((scores_gold >= thresholds) == y_gold[:, None], axis=0)  # (g, A) == (g, 1) => (g, A) => (A,)
    return (n_correct + 1) / (len(y_gold) + 2)  # (A,), add-one smoothing keeps r inside (0, 1)


def reliability_weights(r: np.ndarray) -> np.ndarray:
    """r: (A,), each in (0, 1). Returns the weights, shape (A,), each >= 0 and 0 where r <= 0.5."""
    # we model annotator j as voting for the true class with prob r_j and for the other one with prob 1 - r_j
    # log P(votes | y = 1) - log P(votes | y = 0) = sum over voters of +-(log r_j - log(1 - r_j)), + for a vote for 1
    # with equal priors class 1 is the more likely one iff that sum is > 0,
    # which is the weighted vote with w_j = log(r_j / (1 - r_j)), the log-odds that j is right
    w = np.log(r / (1 - r))  # (A,), warning: r == 1 would give inf, the add-one smoothing of r prevents it
    return np.clip(w, 0.0, None)  # (A,), below chance would be a negative vote, we give weight 0 instead
```

在 `seed=0` 时，权重约为 `[3.10, 3.28, 2.36, 2.13, 0.23, 3.02]`。标注者 4 在 0.5 处只标对了 56% 的金标准
样本，所以它的票几乎不起作用，但它仍然为那 105 个没有别人打分的样本提供了标签。全部 2000 个样本都保有标签，
分类器达到 0.913、0.912 和 0.967。在下面检验的每个种子上，加权与过滤的准确率相差都在 0.01 以内：加权不需要
人为设定的切点，也保住了每个样本，但它救回来的样本带的是一个只比一半略好的标注者给的标签，所以并没有明显更好。

### 追问

- AUROC 远低于 0.5，说明标注者的排序一贯是反的：把它的分数翻转成 $1 - s$（AUROC 变成
  $1 - \mathrm{AUROC}$），而不是丢弃它。如果不在 0 处截断，Part 4 的权重会变成负数，自动完成同样的翻转。
- 在 0.5 处，标注者 5 在类别 0 上几乎从不出错，在类别 1 上却经常出错。用 Dawid–Skene EM、为每个标注者配
  一张 2 × 2 混淆矩阵，并从金标准样本出发，可以刻画这种单侧错误，而不是只用一个 $r_j$。
- 带符号的权重之和就是类别 1 的后验对数几率；若先验 $\pi = P(y = 1)$ 不等于 1/2，还要加上
  $\log(\pi / (1 - \pi))$。它的 sigmoid 可以用作软标签（soft label）或样本权重，让一个弱标注者的单独一票比
  全体一致的票分量更轻。
- 同伴打分假设各标注者的错误相互独立：两个有同样偏差的标注者会互相印证。两两一致率矩阵，或每一对标注者之间的
  Cohen's kappa，可以揭示这种相关的标注者；金标准样本不受这个问题影响。
- 对连续分数，`best_threshold` 可以做到 $O(n \log n)$：把分数按降序排序后扫一遍，同时维护 TP 和 FP 的
  累计计数。

<details>
<summary>验证代码（可运行）</summary>

```python
from sklearn.metrics import f1_score, roc_auc_score

nan = np.nan
toy_scores = np.array([
    [0.9, 0.8, 0.9, 0.4],
    [0.8, 0.9, 0.6, 0.3],
    [0.7, 0.4, 0.2, 0.3],
    [0.6, 0.7, 0.0, 0.2],
    [0.6, 0.2, 0.8, 0.1],
    [0.3, 0.5, 0.4, 0.1],
    [0.2, 0.1, 0.3, 0.0],
    [0.1, 0.0, 0.1, 0.0],
    [nan, nan, 0.7, nan],
    [0.7, nan, nan, 0.3],
    [nan, 0.3, 0.6, nan],
    [0.5, nan, nan, 0.3],
])
toy_y_gold = np.array([1, 1, 1, 1, 0, 0, 0, 0])
toy_gold = toy_scores[:8]  # (8, 4), the gold items are items 0 to 7
half = np.full(4, 0.5)

# part 1, the table of the example
assert np.allclose([f1_at_threshold(toy_y_gold, s) for s in toy_gold.T], [8 / 9, 6 / 8, 4 / 7, 0.0])
for auroc in (auroc_pairwise, auroc_rank):
    assert np.allclose([auroc(toy_y_gold, s) for s in toy_gold.T], [15.5 / 16, 15 / 16, 0.5, 1.0])
assert [best_threshold(toy_y_gold, s) for s in toy_gold.T] == [0.6, 0.4, 0.0, 0.2]
assert np.isnan(f1_at_threshold(np.array([0, 0]), np.array([0.2, 0.4])))   # no positive and no label 1
assert f1_at_threshold(np.array([1, 0]), np.array([0.2, 0.4])) == 0.0       # the positive is missed
assert np.isnan(auroc_pairwise(np.array([1, 1]), np.array([0.3, 0.7])))
assert np.isnan(auroc_rank(np.array([0, 0]), np.array([0.3, 0.7])))

rng = np.random.default_rng(0)
for _ in range(300):                       # the metrics against scikit-learn, on scores with many ties
    n = rng.integers(1, 30)
    y = rng.integers(0, 2, size=n)
    score = rng.integers(0, 6, size=n) / 5
    t = rng.integers(0, 6) / 5
    assert np.allclose(f1_at_threshold(y, score, t), f1_score(y, score >= t, zero_division=np.nan),
                       equal_nan=True)
    if 0 < y.sum() < n:
        assert np.isclose(auroc_pairwise(y, score), roc_auc_score(y, score))
        assert np.isclose(auroc_rank(y, score), roc_auc_score(y, score))


def aggregate_loops(scores, thresholds, weights):   # the definition, one item and one voter at a time
    labels, has_label = [], []
    for row in scores:
        w_one = sum(w for s, t, w in zip(row, thresholds, weights) if not np.isnan(s) and s >= t)
        w_zero = sum(w for s, t, w in zip(row, thresholds, weights) if not np.isnan(s) and s < t)
        labels.append(int(w_one > w_zero))
        has_label.append(bool(w_one + w_zero > 0))
    return labels, has_label


for _ in range(50):
    S = rng.integers(0, 11, size=(20, 5)) / 10
    S[rng.random((20, 5)) < 0.4] = nan
    th = rng.integers(1, 10, size=5) / 10
    w = rng.integers(0, 4, size=5) / 2                 # some weights are 0
    labels, has_label = aggregate_labels(S, th, w)
    assert (labels.tolist(), has_label.tolist()) == aggregate_loops(S, th, w)

# parts 2 to 4 on the example
labels, has_label = aggregate_labels(toy_scores, half)
assert labels.tolist() == [1, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0] and has_label.all()
toy_peer = peer_auroc(toy_scores, half)
assert np.allclose(toy_peer, [1.0, 0.7, 7 / 12, 5 / 6])
toy_auc = np.array([auroc_rank(toy_y_gold, s) for s in toy_gold.T])
assert flag_annotators(toy_peer).tolist() == flag_annotators(toy_auc).tolist() == [False, False, True, False]

toy_flagged, toy_thresholds = select_annotators(toy_gold, toy_y_gold)
assert toy_flagged.tolist() == [False, False, True, False] and toy_thresholds.tolist() == [0.6, 0.4, 0.5, 0.2]
labels, has_label = aggregate_labels(toy_scores[:, ~toy_flagged], toy_thresholds[~toy_flagged])
assert labels.tolist() == [1, 1, 1, 1, 0, 0, 0, 0, 0, 1, 0, 0] and np.where(~has_label)[0].tolist() == [8]

toy_r = gold_reliability(toy_gold, toy_y_gold, toy_thresholds)
assert np.allclose(toy_r, [0.8, 0.8, 0.6, 0.9])
toy_w = reliability_weights(toy_r)
assert np.allclose(toy_w, np.log([4, 4, 1.5, 9]))
labels, has_label = aggregate_labels(toy_scores, toy_thresholds, toy_w)
assert labels.tolist() == [1, 1, 1, 1, 0, 0, 0, 0, 1, 1, 0, 1] and has_label.all()
assert reliability_weights(np.array([0.3, 0.5])).tolist() == [0.0, 0.0]

# the pipelines on generated data
for seed in range(10):
    X_train, scores, gold_idx, y_gold, X_test, y_test, y_train_true = make_dataset(seed)
    scores_gold = scores[gold_idx]  # (300, 6)
    auc = np.array([auroc_rank(y_gold, s) for s in scores_gold.T])
    f1 = np.array([f1_at_threshold(y_gold, s) for s in scores_gold.T])
    peer = peer_auroc(scores, np.full(N_ANNOTATORS, 0.5))
    flagged, thresholds = select_annotators(scores_gold, y_gold)
    assert np.where(flagged)[0].tolist() == [4]                       # only the random annotator is dropped
    assert np.where(flag_annotators(peer))[0].tolist() == [4]         # the peers agree without gold labels
    assert flag_annotators(f1)[5] and thresholds[5] <= 0.2            # f1 would drop annotator 5, re-thresholding keeps it

    base_labels, base_has = aggregate_labels(scores, np.full(N_ANNOTATORS, 0.5))
    filt_labels, filt_has = aggregate_labels(scores[:, ~flagged], thresholds[~flagged])
    w = reliability_weights(gold_reliability(scores_gold, y_gold, thresholds))
    w_labels, w_has = aggregate_labels(scores, thresholds, w)
    base = fit_and_evaluate(X_train, base_labels, base_has, X_test, y_test)
    filt = fit_and_evaluate(X_train, filt_labels, filt_has, X_test, y_test)
    weighted = fit_and_evaluate(X_train, w_labels, w_has, X_test, y_test)

    assert base_labels.mean() < y_train_true.mean() - 0.04            # the baseline labels lean towards 0
    assert filt[0] > base[0] and filt[1] > base[1]                    # filtering raises accuracy and f1
    assert abs(filt[2] - base[2]) < 0.01                              # while the AUROC barely moves
    assert weighted[0] > base[0] and weighted[1] > base[1]
    assert abs(weighted[0] - filt[0]) < 0.01                          # weighting is on par with filtering
    assert filt_has.sum() < N_TRAIN and w_has.all()                   # filtering drops items, weighting keeps all
    if seed == 0:
        assert np.round(auc, 2).tolist() == [1.0, 0.99, 0.97, 0.95, 0.56, 0.99]
        assert np.round(f1, 2).tolist() == [0.96, 0.97, 0.92, 0.9, 0.58, 0.49]
        assert np.round(peer, 2).tolist() == [0.84, 0.87, 0.84, 0.84, 0.55, 0.93]
        assert thresholds.tolist() == [0.6, 0.5, 0.5, 0.5, 0.5, 0.1]
        assert np.round(w, 2).tolist() == [3.1, 3.28, 2.36, 2.13, 0.23, 3.02]
        assert round(np.mean((scores_gold[:, 4] >= 0.5) == y_gold), 2) == 0.56
        assert round(base_labels.mean(), 2) == 0.43 and round(y_train_true.mean(), 2) == 0.5
        assert np.round(base, 3).tolist() == [0.892, 0.88, 0.966]
        assert np.round(filt, 3).tolist() == [0.905, 0.904, 0.968] and filt_has.sum() == 1895
        assert np.round(weighted, 3).tolist() == [0.913, 0.912, 0.967]
        assert N_TRAIN - filt_has.sum() == 105
```

</details>

</details>
