# 含噪标注者

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| ML 数据分析 · pandas | ★★★★☆ | 中等 | MLE · RS · RE | label-noise, pandas, groupby, dawid-skene, f1, auroc | 3 个部分 / 60 分钟 | 电话面 · 现场面 |
<!-- meta:end -->

## 题目

这是一个二分类任务：共有 $`n = 2000`$ 个训练样本，真实类别取值为 `{0, 1}`，其中约 16% 是 1。训练样本的真实类别没有给出，也没有任何样本带专家标签。这些样本由 $A = 20$ 个众包标注者（crowd annotators）标注，每个样本有 3 到 5 个不同的标注者。数据是三个 pandas DataFrame：

- `features`：每个训练样本一行，列为 `item_id`（0 到 1999）和 `x0` 到 `x9`；
- `labels`：每个标签一行，也就是*长表*（long form），列为 `item_id`、`annotator_id`（例如 `"a07"`）和 `label`，`label` 取值为 `{0, 1}`；共 $L$ 行，约 8000 行，同一个（样本，标注者）对不会出现两次；
- `test`：2000 个留出样本，列为 `x0` 到 `x9` 和样本的真实类别 `label`。

标注者按质量分为不同档次，但档次并未给出：大多数标注者表现良好或尚可，少数人随机乱标，还有少数人几乎总是标 0。

评估模型已经给定，当作黑盒使用：

- `train_and_eval(train, features, test)` 接收训练集 `train`（每个训练样例一行，列为 `item_id`、`label` 及可选的 `weight`，同一样本可出现在多行）。
- 它会拼接对应特征、拟合逻辑回归模型，并返回测试集上以 0.5 为决策阈值（threshold / cut）的准确率（accuracy）、精确率（precision）、召回率（recall）、F1 分数（F1 score），以及 AUROC。
- 本题的目标是**只改动训练集**，提升模型在测试集上的返回指标。

`make_dataset(seed)` 由 `seed` 确定性地生成 `(features, labels, test, truth)`。`truth` 存着每个训练样本隐藏的真实类别和每个标注者隐藏的档次，只能用来检查答案，绝不能用来构造标签。

```python
import numpy as np
import pandas as pd
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, f1_score, precision_score, recall_score, roc_auc_score

N_TRAIN, N_TEST, N_FEATURES, N_ANNOTATORS = 2000, 2000, 10, 20
FEATURE_COLS = [f"x{k}" for k in range(N_FEATURES)]


def make_dataset(seed):
    """Returns (features, labels, test, truth), built deterministically from seed.
    features: one row per training item, columns item_id, x0..x9. labels: one row per (item, annotator)
    label, columns item_id, annotator_id, label. test: columns x0..x9, label. truth: the hidden true
    class of every training item and the hidden tier of every annotator; use it only to check an
    answer, never to build a label."""
    rng = np.random.default_rng(seed)
    X = rng.normal(size=(N_TRAIN + N_TEST, N_FEATURES))
    direction = rng.normal(size=N_FEATURES)
    direction /= np.linalg.norm(direction)
    y = (rng.random(N_TRAIN + N_TEST) < 1 / (1 + np.exp(-6 * (X @ direction - 1.05)))).astype(int)  # (n_total,), about 16% are 1
    features = pd.DataFrame(X[:N_TRAIN], columns=FEATURE_COLS)
    features.insert(0, "item_id", np.arange(N_TRAIN))
    test = pd.DataFrame(X[N_TRAIN:], columns=FEATURE_COLS).assign(label=y[N_TRAIN:])
    y_train = y[:N_TRAIN]

    # four tiers of annotators; the bad ones label twice as many items
    tier = rng.permutation(["good"] * 8 + ["mid"] * 7 + ["random"] * 3 + ["lazy"] * 2)
    annotator_ids = np.array([f"a{j:02d}" for j in range(N_ANNOTATORS)])
    volume = np.where(np.isin(tier, ["random", "lazy"]), 2.0, 1.0)
    item, ann = [], []
    for i in range(N_TRAIN):
        chosen = rng.choice(N_ANNOTATORS, size=rng.integers(3, 6), replace=False, p=volume / volume.sum())
        item += [i] * len(chosen)
        ann += list(chosen)
    item, ann = np.array(item), np.array(ann)
    true_class, t, u = y_train[item], tier[ann], rng.random(len(item))
    flip = np.select([t == "good", t == "mid"], [0.08, np.where(true_class == 1, 0.35, 0.12)], 0.0)
    label = np.where(u < flip, 1 - true_class, true_class)  # good: 8% wrong, mid: 35% of the 1s and 12% of the 0s wrong
    label = np.where(t == "random", (u < 0.5).astype(int), label)  # random: a coin
    label = np.where(t == "lazy", (u < 0.03).astype(int), label)  # lazy: almost always 0
    labels = pd.DataFrame({"item_id": item, "annotator_id": annotator_ids[ann], "label": label})
    truth = {"y_train": pd.Series(y_train, name="label"), "tier": pd.Series(tier, index=annotator_ids)}
    return features, labels, test, truth


def train_and_eval(train: pd.DataFrame, features: pd.DataFrame, test: pd.DataFrame) -> dict[str, float]:
    """Given. train: one row per training example, columns item_id, label and optionally weight
    (an item may appear in several rows). Fits a logistic regression on the features of the items and
    returns its metrics on the test set, at the cut 0.5 except for auroc."""
    data = train.merge(features, on="item_id", how="left", validate="many_to_one")
    weight = data["weight"].to_numpy() if "weight" in data else None
    clf = LogisticRegression(max_iter=1000).fit(data[FEATURE_COLS].to_numpy(), data["label"].to_numpy(),
                                                sample_weight=weight)
    prob = clf.predict_proba(test[FEATURE_COLS].to_numpy())[:, 1]
    pred = (prob >= 0.5).astype(int)
    y = test["label"].to_numpy()
    return {"accuracy": accuracy_score(y, pred), "precision": precision_score(y, pred, zero_division=0.0),
            "recall": recall_score(y, pred), "f1": f1_score(y, pred), "auroc": roc_auc_score(y, prob)}
```

将硬预测（hard predictions）与真实类别对照，可得*真正例*（true positive，TP：真实为 1 且预测为 1）、*假正例*（false positive，FP：真实为 0 但预测为 1）和*假负例*（false negative，FN：真实为 1 但预测为 0）。各评估指标定义如下：

- **精确率（precision）**：$`\mathrm{TP} / (\mathrm{TP} + \mathrm{FP})`$；
- **召回率（recall）**：$`\mathrm{TP} / (\mathrm{TP} + \mathrm{FN})`$；
- **F1 分数（F1 score）**：精确率与召回率的调和平均，即 $`2\,\mathrm{TP} / (2\,\mathrm{TP} + \mathrm{FP} + \mathrm{FN})`$；
- **AUROC（ROC 曲线下面积）**：随机抽取一个类别 1 样本和一个类别 0 样本，前者预测概率高于后者的概率（两者相等时计 0.5）。

示例都用下面这张表，共 6 个样本、4 个标注者。这里按宽表展示，在 `labels` 里它是 20 行。

```text
item    a   b   c   d
  0     1   1   1   0
  1     0   0   1   0
  2     1   1   -   0
  3     0   -   0   0
  4     -   1   0   0
  5     0   0   -   0
```

<details>
<summary>English Original</summary>

The task is binary classification of $n = 2000$ training items with true classes in `{0, 1}`, about 16%
of them 1. The true classes of the training items are not given, and no item has an expert label.
Instead, $A = 20$ crowd annotators labelled them, each item by 3 to 5 distinct annotators. The data
comes as three pandas DataFrames:

- `features`: one row per training item, columns `item_id` (0 to 1999) and `x0` to `x9`;
- `labels`: one row per label, in *long form*, columns `item_id`, `annotator_id` (such as `"a07"`) and
  `label` in `{0, 1}`; it has $L$ rows, about 8000, and no (item, annotator) pair twice;
- `test`: 2000 held-out items, columns `x0` to `x9` and their true class `label`.

The annotators fall into quality tiers that are not given: most label well or fairly well, some label at
random, and some answer 0 almost every time. The model is given and is used as a black box:
`train_and_eval(train, features, test)` takes a training set with one row per training example, columns
`item_id`, `label` and optionally `weight` (the same item may appear in several rows), joins the
features, fits a logistic regression and returns its accuracy, precision, recall and F1 score on the test
set at the cut 0.5, and its AUROC. The task is to improve the returned metrics by changing only the
training set.

Against true classes, hard predictions give *true positives* (TP: class 1, predicted 1), *false
positives* (FP: class 0, predicted 1) and *false negatives* (FN: class 1, predicted 0). The *precision*
is TP / (TP + FP), the *recall* is TP / (TP + FN), and the *F1 score* is their harmonic mean,
2 TP / (2 TP + FP + FN). The *AUROC* is the probability that a random item of class 1 gets a higher
predicted probability than a random item of class 0, ties counting one half.

The examples use this table of 6 items and 4 annotators, shown wide; `labels` holds it as 20 rows.

```text
item    a   b   c   d
  0     1   1   1   0
  1     0   0   1   0
  2     1   1   -   0
  3     0   -   0   0
  4     -   1   0   0
  5     0   0   -   0
```

</details>

### Part 1 —— 探索标签，并在没有金标准标签的情况下给每个标注者打分

**(a)** 汇总每位标注者的情况：该标注者给出的标签数，以及其中 1 所占的比例。

**(b)** 根据每位标注者与其他标注者的一致程度给该标注者打分。对 `labels` 中的任意一行（样本 $i$、标注者 $j$、标签 $l$）：

- **同伴标签（peers）**：指样本 $i$ 上除 $j$ 之外的其他标注者的标签。
- **同伴多数（peer majority）**：若同伴标签中超过一半为 1，则同伴多数为 1；若少于一半为 1，则同伴多数为 0。若同伴标签中 0 与 1 并列，或该样本没有其他标注者，则该行不计入比较。
- **一致率（agreement）**：在标注者 $j$ 计入比较的行中，其标签 $l$ 与同伴多数一致的比例。
- **平衡一致率（balanced agreement）**：分别计算“同伴多数为 0 的行”和“同伴多数为 1 的行”上的一致率，再取两者的算术平均值；若其中任意一组没有任何行，则平衡一致率为 `nan`。

- `annotator_summary(labels)` 返回的 DataFrame 每个标注者一行，以 `annotator_id` 为索引并按它排序，列为 `n_labels`（标签数）和 `pos_rate`（其中 1 的比例）。
- `peer_agreement(labels)` 返回的 DataFrame 同样每个标注者一行、以排好序的 `annotator_id` 为索引，列为 `n_compared`（计入比较的行数）、`agreement` 和 `balanced_agreement`；没有定义的值为 `nan`。

```py
def annotator_summary(labels: pd.DataFrame) -> pd.DataFrame:
    """labels: columns item_id, annotator_id, label. Returns one row per annotator, indexed by
    annotator_id in sorted order, with columns n_labels and pos_rate (the fraction of its labels that are 1)."""

def peer_agreement(labels: pd.DataFrame) -> pd.DataFrame:
    """labels: columns item_id, annotator_id, label. Returns one row per annotator, indexed by
    annotator_id in sorted order, with columns n_compared, agreement and balanced_agreement, nan where
    undefined."""
```

在示例上，`annotator_summary` 对 `a` 到 `d` 给出 `n_labels` = (5, 5, 4, 6) 和 `pos_rate` = (0.4, 0.6, 0.5, 0.0)；`peer_agreement` 给出：

| 标注者 | `n_compared` | `agreement` | `balanced_agreement` |
| --- | --- | --- | --- |
| a | 4 | 1 | 1 |
| b | 4 | 3/4 | (1 + 2/3) / 2 = 5/6 |
| c | 3 | 2/3 | (1/2 + 1) / 2 = 3/4 |
| d | 5 | 3/5 | (1 + 0) / 2 = 1/2 |

在样本 0 上，`d` 的同伴标签来自 `a`、`b`、`c`，全都标 1，所以 `d` 标的 0 与同伴多数不一致。在样本 2 上，`a` 的同伴标签来自 `b`（1）和 `d`（0），0 与 1 并列，所以 `a` 的这一行不计入。在同伴多数为 0 的三行（样本 1、3、5）上，`d` 全部一致；在同伴多数为 1 的两行（样本 0 和 2）上，`d` 全不一致。

<details>
<summary>English Original</summary>

**(a)** Summarise every annotator: the number of labels it gave and the fraction of them that are 1.

**(b)** Score every annotator by its agreement with its peers. For a row (item $i$, annotator $j$,
label $l$), the *peers* are the other labels of item $i$, and the *peer majority* is 1 if more than
half of them are 1, 0 if fewer than half are; a row whose peers tie, or that has no peer, is left out.
The *agreement* of $j$ is the fraction of its remaining rows on which $l$ equals the peer majority. The
*balanced agreement* is the mean of two such fractions, one over the rows whose peer majority is 0 and
one over those whose peer majority is 1; it is `nan` when one of the two is empty.

On the example, `annotator_summary` gives `n_labels` = (5, 5, 4, 6) and `pos_rate` = (0.4, 0.6, 0.5,
0.0) for `a` to `d`, and `peer_agreement` gives:

| Annotator | `n_compared` | `agreement` | `balanced_agreement` |
| --- | --- | --- | --- |
| a | 4 | 1 | 1 |
| b | 4 | 3/4 | (1 + 2/3) / 2 = 5/6 |
| c | 3 | 2/3 | (1/2 + 1) / 2 = 3/4 |
| d | 5 | 3/5 | (1 + 0) / 2 = 1/2 |

For `d` on item 0, the peers `a`, `b`, `c` all say 1, so `d`'s 0 disagrees. On item 2, `a` has the
peers `b` (1) and `d` (0), a tie, so that row of `a` is left out. `d` agrees on all three rows whose
peer majority is 0 (items 1, 3 and 5) and on none of the two whose peer majority is 1 (items 0 and 2).

</details>

### Part 2 —— 清洗训练集，并与基线比较

**(a)** 实现多数投票（majority vote）：每个样本一行，样本的标签中超过一半是 1 时标签为 1，少于一半是 1 时标签为 0；标签并列的样本丢弃。

**(b)** 实现清洗：先丢弃平衡一致率低于 `min_balanced` 或为 `nan` 的所有标注者，再对剩下的标签做多数投票。

**(c)** *基线*（baseline）直接把 `labels` 传给 `train_and_eval`，每个标签就是一行训练数据。在测试集上，把基线和另外两个训练集比较：全体标注者的多数投票，以及清洗后的训练集。选定要报告的指标并说明理由，再说明每个训练集保留了多少个训练样本。

- `majority_vote(labels)` 只为有严格多数的样本输出一行，返回列为 `item_id` 和 `label` 的 DataFrame，按 `item_id` 排序。
- `clean_labels(labels, min_balanced)` 返回 (b) 中多数投票的结果，格式与 `majority_vote` 相同。

```py
def majority_vote(labels: pd.DataFrame) -> pd.DataFrame:
    """labels: columns item_id, annotator_id, label. Returns one row per item that has a strict
    majority, columns item_id and label, sorted by item_id."""

def clean_labels(labels: pd.DataFrame, min_balanced: float = 0.6) -> pd.DataFrame:
    """Drops every annotator whose balanced_agreement is below min_balanced or nan, then returns the
    majority_vote of the remaining labels."""
```

在示例上，`majority_vote` 给样本 0 到 5 标上 `[1, 0, 1, 0, 0, 0]`；样本 4 的标签是 1、0、0，所以得到 0。`clean_labels` 丢弃平衡一致率为 1/2 的 `d`，返回样本 0、1、2、3、5，标签为 `[1, 0, 1, 0, 0]`：样本 4 只剩 `b`（1）和 `c`（0），0 与 1 并列，所以不保留。

<details>
<summary>English Original</summary>

**(a)** Implement the majority vote: one row per item, label 1 if more than half of the item's labels
are 1 and 0 if fewer than half are; an item whose labels tie is dropped.

**(b)** Implement the cleaning: drop every annotator whose balanced agreement is below `min_balanced`
(or `nan`), then take the majority vote of the remaining labels.

**(c)** The *baseline* passes `labels` itself to `train_and_eval`, one training row per label. Compare
it with the majority vote of all annotators and with the cleaned training set on the test set. Choose
the metric to report, say why, and say how many training items each set keeps.

On the example, `majority_vote` labels items 0 to 5 with `[1, 0, 1, 0, 0, 0]`; item 4 gets 0 from the
labels 1, 0, 0. `clean_labels` drops `d`, whose balanced agreement is 1/2, and returns items 0, 1, 2, 3
and 5 with `[1, 0, 1, 0, 0]`: item 4 is left with `b` (1) and `c` (0), a tie, and is dropped.

</details>

### Part 3 —— 用 EM 估计每个标注者的混淆矩阵

标注者 $j$ 用两个参数刻画：*灵敏度*（sensitivity）$`\alpha_j = P(\text{label } 1 \mid y = 1)`$ 和*特异度*（specificity）$`\beta_j = P(\text{label } 0 \mid y = 0)`$。模型假设给定真实类别 $y$ 时各标签相互独立，类别的先验为 $\pi = P(y = 1)$。一个样本的*证据*（evidence）是它的标签的对数似然比，即 $\log P(\text{labels} \mid y = 1) - \log P(\text{labels} \mid y = 0)$。

**(a)** 给定 $\alpha_j$ 和 $\beta_j$，计算每个样本的证据。

**(b)** 实现 Dawid 和 Skene 的期望最大化（expectation–maximisation，EM）估计：

1. **初始化**：令 $p_i$ 等于样本 $i$ 所有标签中 1 所占的比例。
2. **M 步（估计标注者参数与先验）**：对每位标注者 $j$（求和遍历标注者 $j$ 标过的所有行，$`l`$ 为该行标签），计算带加一平滑的灵敏度与特异度，以及全局类别先验 $\pi$：

```math
\alpha_j = \frac{\sum p_i l + 1}{\sum p_i + 2}, \qquad
\beta_j = \frac{\sum (1 - p_i)(1 - l) + 1}{\sum (1 - p_i) + 2}, \qquad
\pi = \frac{1}{n} \sum_{i} p_i
```

3. **E 步（更新样本后验）**：根据最新的 $\alpha_j$、$`\beta_j`$ 和 $\pi$，更新每个样本的后验概率 $p_i = P(y_i = 1 \mid \text{labels of } i)$。
4. **停止条件**：重复步骤 2 和步骤 3，直到所有 $p_i$ 的变化幅度均小于 `tol`，或已迭代满 `n_iter` 轮。

**(c)** 用全部样本构造一个训练集：证据为正的样本标签为 1，否则为 0；证据为 $e$ 的样本，权重为 $\lvert \tanh(e / 2) \rvert$。把它和 Part 2 比较，再和另一种做法比较：改用 $p_i > 0.5$ 给每个样本打标签。

- `item_evidence(labels, annotators)` 返回每个样本的证据，是一个以 `item_id` 为索引的 Series。`annotators` 以 `annotator_id` 为索引，列为 `sensitivity` 和 `specificity`，取值都在 $(0, 1)$ 内。
- `dawid_skene(labels, n_iter, tol)` 返回 `(items, annotators, prior)`：`items` 以 `item_id` 为索引，列为 `evidence` 和 `posterior`；`annotators` 以 `annotator_id` 为索引，列为 `sensitivity` 和 `specificity`；`prior` 是 $P(y = 1)$ 的估计值。
- `ds_training_set(labels)` 返回 (c) 中的训练集：每个样本一行，列为 `item_id`、`label` 和 `weight`，按 `item_id` 排序。

```py
def item_evidence(labels: pd.DataFrame, annotators: pd.DataFrame) -> pd.Series:
    """labels: columns item_id, annotator_id, label. annotators: indexed by annotator_id, columns
    sensitivity and specificity, each in (0, 1). Returns the evidence of every item, indexed by item_id."""

def dawid_skene(labels: pd.DataFrame, n_iter: int = 200, tol: float = 1e-4
                ) -> tuple[pd.DataFrame, pd.DataFrame, float]:
    """labels: columns item_id, annotator_id, label. Returns (items, annotators, prior): items indexed by
    item_id with columns evidence and posterior, annotators indexed by annotator_id with columns
    sensitivity and specificity, prior the estimate of P(y = 1)."""

def ds_training_set(labels: pd.DataFrame) -> pd.DataFrame:
    """Returns one row per item, columns item_id, label = 1 if evidence > 0 else 0, and
    weight = |tanh(evidence / 2)|, sorted by item_id."""
```

在示例上，取 `a` 和 `b` 的 $(\alpha, \beta)$ = (0.9, 0.9)，`c` 的为 (0.6, 0.8)，`d` 的为 (0.05, 0.95)：

- 样本 4 的证据是 $\log(0.9 / 0.1) + \log(0.4 / 0.8) + \log(0.95 / 0.95) = \log 9 - \log 2 \approx 1.50$：`b` 的 1 压过了 `c` 的 0，`d` 的 0 不起任何作用。
- 六个样本的证据依次是 $2\log 9 + \log 3$、$`\log 3 - 2\log 9`$、$`2\log 9`$、$`-\log 9 - \log 2`$、$`\log 9 - \log 2`$ 和 $-2\log 9$，由此得到的标签为 `[1, 0, 1, 0, 1, 0]`。

<details>
<summary>English Original</summary>

Model annotator $j$ by its *sensitivity* $\alpha_j = P(\text{label } 1 \mid y = 1)$ and its
*specificity* $\beta_j = P(\text{label } 0 \mid y = 0)$, the labels as independent given the true
class $y$, and the classes with prior $\pi = P(y = 1)$. The *evidence* of an item is the log likelihood
ratio of its labels, $\log P(\text{labels} \mid y = 1) - \log P(\text{labels} \mid y = 0)$.

**(a)** Compute the evidence of every item for given $\alpha_j$, $\beta_j$.

**(b)** Implement the expectation–maximisation (EM) estimate of Dawid and Skene. Start from
$p_i$ = the fraction of 1s among the labels of item $i$. Then repeat: estimate
$\alpha_j = (\sum p_i l + 1) / (\sum p_i + 2)$ and
$\beta_j = (\sum (1 - p_i)(1 - l) + 1) / (\sum (1 - p_i) + 2)$, the sums over the rows of $j$ with
label $l$, and $\pi$ = the mean of the $p_i$; then set $p_i = P(y_i = 1 \mid \text{labels of } i)$.
Stop when no $p_i$ moves by `tol` or more, or after `n_iter` rounds.

**(c)** Build a training set with every item: label 1 where its evidence is positive, 0 otherwise, and
weight $\lvert \tanh(e / 2) \rvert$ for the evidence $e$. Compare it with Part 2, and with labelling
every item by $p_i > 0.5$ instead.

On the example, with $(\alpha, \beta)$ = (0.9, 0.9) for `a` and `b`, (0.6, 0.8) for `c` and
(0.05, 0.95) for `d`, item 4 has the evidence $\log(0.9 / 0.1) + \log(0.4 / 0.8) + \log(0.95 / 0.95)
= \log 9 - \log 2 \approx 1.50$: `b`'s 1 outweighs `c`'s 0, and `d`'s 0 counts for nothing. The six
items get the evidence $2\log 9 + \log 3$, $\log 3 - 2\log 9$, $2\log 9$, $-\log 9 - \log 2$,
$\log 9 - \log 2$ and $-2\log 9$, hence the labels `[1, 0, 1, 0, 1, 0]`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点：以哪个指标为准（这里是类别 1 的 F1，见 Part 2），以及允许丢掉多少数据。Part 2 保留约 91% 的样本，Part 3 保留全部样本。

<details>
<summary>English Original</summary>

Two points worth confirming with the interviewer: which metric decides (F1 on class 1 here, see Part 2),
and how much data may be dropped; Part 2 keeps about 91% of the items, Part 3 all of them.

</details>

### Part 1

**(a)** 一次 `groupby` 加命名聚合（named aggregation）即可。

**(b) 参照里不能有被评的标注者自己。** 一行的同伴标签是该样本上的其他标签，而不是全部标签。一个样本有三个标签时，$`j`$ 加上一个和它标得一样的同伴，就已经占了三票中的两票，所以把 $`j`$ 算进去的多数，只要有一个同伴同意 $`j`$，就会与 $`j`$ 一致。

**一次算出每一行的同伴计数。** `transform` 按样本求出总计，再把它写回该样本的每一行，所以减去本行自己的标签，剩下的就是本行的同伴：`n_peers` 是样本的标签数减 1，`peer_ones` 是样本中 1 的个数减去本行的标签。这样只需扫一遍所有行，不必对每个标注者各扫一遍。

**`margin` 的符号。** 同伴里有 `peer_ones` 个 1 和 `n_peers - peer_ones` 个 0，所以 `margin = 2 * peer_ones - n_peers` 就是同伴中 1 的个数减去 0 的个数。同伴多数为 1 时它为正，同伴多数为 0 时为负，同伴并列或没有同伴时为 0，这些行由 `valid` 排除。示例中的三个样本：

```text
样本  标签             行       n_peers  peer_ones  margin  同伴多数      一致
0     a=1 b=1 c=1 d=0  a、b、c  3        2           1      1             是
                       d        3        3           3      1             否
2     a=1 b=1 d=0      a、b     2        1           0      并列，不计入
                       d        2        2           2      1             否
4     b=1 c=0 d=0      b        2        0          -2      0             否
                       c、d     2        1           0      并列，不计入
```

**平衡一致率。** 类别不平衡，普通一致率会偏袒标 0 的标注者：总是标 0 的标注者，在同伴多数为 0 的每个样本上都与同伴一致，而这类样本约占 84%，所以按普通一致率，他就能排进好标注者之列。平衡一致率对两部分一致率取平均：在同伴多数为 0 的行上，这位标注者得 1；在同伴多数为 1 的行上，他得 0。所以他的平衡一致率是 (1 + 0) / 2 = 1/2，相当于抛硬币，与类别比例无关。

**没有定义时为 `nan`。** 这两部分一致率就是 `per_class` 的两列，即按标注者和同伴多数分组后 `agree` 的均值。其中一列缺失时，`mean(axis=1, skipna=False)` 给出 `nan`；即使没有任何一行的同伴多数为 1，`reindex(columns=[0, 1])` 也会保留两列，使这时的均值同样为 `nan`；最后的 `reindex` 让没有任何一行计入比较的标注者得到 `nan`。

```python
def annotator_summary(labels: pd.DataFrame) -> pd.DataFrame:
    """labels: columns item_id, annotator_id, label. Returns one row per annotator, indexed by
    annotator_id in sorted order, with columns n_labels and pos_rate (the fraction of its labels that are 1)."""
    return labels.groupby("annotator_id")["label"].agg(n_labels="size", pos_rate="mean")  # (L, 3) => (A, 2)


def peer_agreement(labels: pd.DataFrame) -> pd.DataFrame:
    """labels: columns item_id, annotator_id, label. Returns one row per annotator, indexed by
    annotator_id in sorted order, with columns n_compared, agreement and balanced_agreement, nan where
    undefined."""
    # the peers of a row are the other labels of its item, so we take the item's totals
    # and subtract the row's own label instead of looping over annotators
    per_item = labels.groupby("item_id")["label"]
    n_peers = per_item.transform("size") - 1  # (L,)
    peer_ones = per_item.transform("sum") - labels["label"]  # (L,), warning: without the subtraction j votes with its peers
    # peer_zeros = n_peers - peer_ones, so 2 * peer_ones - n_peers = peer_ones - peer_zeros, and it is
    # > 0 for a peer majority of 1, < 0 for one of 0, and 0 for a tie or no peer
    margin = 2 * peer_ones - n_peers  # (L,)
    valid = margin != 0  # (L,)
    rows = labels[valid].copy()  # (L', 3)
    rows["peer"] = (margin[valid] > 0).astype(int)  # (L',)
    rows["agree"] = rows["label"] == rows["peer"]  # (L',)
    out = rows.groupby("annotator_id")["agree"].agg(n_compared="size", agreement="mean")  # (A, 2)
    # balanced: the agreement on the rows the peers call 0 and on those they call 1, averaged
    # an annotator that always says 0 scores 1 on the first and 0 on the second: (1 + 0) / 2 = 1/2, the level
    # of a coin whatever the class balance, while its plain agreement is the share of its rows the peers call 0
    per_class = rows.groupby(["annotator_id", "peer"])["agree"].mean().unstack().reindex(columns=[0, 1])  # (A, 2)
    out["balanced_agreement"] = per_class.mean(axis=1, skipna=False)  # warning: plain agreement rewards always saying 0
    return out.reindex(sorted(labels["annotator_id"].unique()))  # an annotator never compared gets nan
```

`seed=0` 时共有 8035 个标签，每个样本 3 到 5 个：

- 只看汇总表就能挑出差标注者：三个随机标注者的 `pos_rate` ≈ 0.5，两个偷懒标注者 ≈ 0.03，而其他标注者约为 0.2。
- 按普通一致率，偷懒标注者 `a07` 和 `a11` 分别得到 0.81 和 0.85，混在中等标注者（0.78 到 0.85）之中，甚至接近好标注者（0.83 到 0.88）；而按平衡一致率，五个差标注者均落在 0.49 到 0.54 之间，其他标注者全部高于 0.65。

<details>
<summary>English Original</summary>

**(a)** One `groupby` with named aggregations.

**(b) Leave the annotator out of its own reference.** A row is compared with its peers, the other labels of its
item, and not with all of them: with three labels on an item, $j$ and a single agreeing peer already make two of
the three votes, so a majority that includes $j$ agrees with $j$ whenever one peer does.

**Peer counts for every row at once.** `transform` computes a total per item and writes it back on every row of the
item, so subtracting the row's own label leaves the row's peers: `n_peers` is the item's number of labels minus 1,
and `peer_ones` its number of 1s minus the row's label. This takes one pass over the rows instead of one pass per
annotator.

**The sign of `margin`.** The peers hold `peer_ones` 1s and `n_peers - peer_ones` 0s, so
`margin = 2 * peer_ones - n_peers` is the number of 1s minus the number of 0s among them. It is positive for a peer
majority of 1, negative for one of 0, and 0 for a tie or a row with no peer, which `valid` leaves out. Three
items of the example:

```text
item  labels           rows     n_peers  peer_ones  margin  peer majority  agrees
0     a=1 b=1 c=1 d=0  a, b, c  3        2           1      1              yes
                       d        3        3           3      1              no
2     a=1 b=1 d=0      a, b     2        1           0      tie, left out
                       d        2        2           2      1              no
4     b=1 c=0 d=0      b        2        0          -2      0              no
                       c, d     2        1           0      tie, left out
```

**Balanced agreement.** The classes are imbalanced, and plain agreement rewards saying 0: an annotator that always
says 0 agrees with its peers on every item whose majority is 0, about 84% of them, which puts it among the good
annotators. Balanced agreement averages the agreement on the rows the peers call 0, where this annotator scores 1,
and on those they call 1, where it scores 0, so it gets (1 + 0) / 2 = 1/2, the level of a coin, whatever the class
balance.

**`nan` where undefined.** The two fractions are the columns of `per_class`, the mean of `agree` per annotator and
peer majority. `mean(axis=1, skipna=False)` gives `nan` when one of them is missing; `reindex(columns=[0, 1])`
keeps both columns even when no row has a peer majority of 1, so that the mean is `nan` there too; and the final
`reindex` gives `nan` to an annotator none of whose rows was compared.

At `seed=0`, the 8035 labels split into 3 to 5 per item. The three random annotators have `pos_rate`
≈ 0.5 and the two lazy ones ≈ 0.03, against about 0.2 for the others, so the summary alone already
singles them out. On plain agreement, the lazy annotators `a07` and `a11` score 0.81 and 0.85, inside the
range of the mid annotators (0.78 to 0.85) and close to the good ones (0.83 to 0.88); on balanced
agreement, the five bad annotators lie between 0.49 and 0.54 and all the others above 0.65.

</details>

### Part 2

**`majority_vote`** 看的是 `frac_ones`，即一个样本各个 0/1 标签的均值：大于 1/2 表示 1 占严格多数，小于 1/2 表示 0 占严格多数，恰好等于 1/2（标签数为偶数，0 和 1 各占一半）就是并列，丢弃该样本。

**`clean_labels`** 保留平衡一致率不低于 `min_balanced` 的标注者，再对他们的标签做多数投票。`nan >= min_balanced` 的结果是 False，所以从未计入比较的标注者也会被丢弃。

```python
def majority_vote(labels: pd.DataFrame) -> pd.DataFrame:
    """labels: columns item_id, annotator_id, label. Returns one row per item that has a strict
    majority, columns item_id and label, sorted by item_id."""
    frac_ones = labels.groupby("item_id")["label"].mean()  # (n,)
    frac_ones = frac_ones[frac_ones != 0.5]  # (n',), warning: a tie is not a label, we drop the item
    return (frac_ones > 0.5).astype(int).rename("label").reset_index()  # (n', 2)


def clean_labels(labels: pd.DataFrame, min_balanced: float = 0.6) -> pd.DataFrame:
    """Drops every annotator whose balanced_agreement is below min_balanced or nan, then returns the
    majority_vote of the remaining labels."""
    score = peer_agreement(labels)["balanced_agreement"]  # (A,)
    keep = score.index[score >= min_balanced]  # nan >= x is False, so an annotator never compared is dropped
    return majority_vote(labels[labels["annotator_id"].isin(keep)])
```

**选哪个指标。** 测试集里约 17% 是 1，所以全部预测 0 的准确率就已经有 0.83：准确率反映不出模型找到了多少个 1。类别 1 的 F1 是 $`2\,\mathrm{TP} / (2\,\mathrm{TP} + \mathrm{FP} + \mathrm{FN})`$，其中没有真负例（true negative）这一项，所以大量容易判断的负例不会影响它；精确率和召回率则能看出一个改动帮的是哪一边。AUROC 与决策阈值无关，而这种标签噪声移动的恰恰是决策阈值，所以 AUROC 几乎不变（见下表）。

```python
# the three training sets differ in their flip rates rho_0 = P(label 1 | y = 0) and rho_1 = P(label 0 | y = 1)
# when the label errors depend only on the true class, with eta(x) = P(y = 1 | x):
#   P(label 1 | x) = (1 - rho_1) * eta(x) + rho_0 * (1 - eta(x)) = rho_0 + (1 - rho_0 - rho_1) * eta(x)
# it increases with eta when rho_0 + rho_1 < 1, so it orders the items as eta does, and the auroc stays
# a model of P(label 1 | x) cut at 1/2 predicts 1 where rho_0 + (1 - rho_0 - rho_1) * eta(x) >= 1/2, i.e. where
#   eta(x) >= c = (1/2 - rho_0) / (1 - rho_0 - rho_1)
# c - 1/2 = (rho_1 - rho_0) / (2 * (1 - rho_0 - rho_1)), so c = 1/2 exactly when rho_0 = rho_1; on the raw rows
# the lazy and mid annotators miss many 1s, rho_1 > rho_0, so c > 1/2: few 1s predicted, a low recall
# cleaning works here by bringing rho_0 and rho_1 down and closer together, which moves c back towards 1/2
features, labels, test, truth = make_dataset(0)
results = pd.DataFrame({
    "raw rows": train_and_eval(labels, features, test),
    "majority vote": train_and_eval(majority_vote(labels), features, test),
    "cleaned": train_and_eval(clean_labels(labels), features, test),
}).T  # (3, 5)
```

下表是 `seed=0` 时的结果。最后三列用到了训练样本的真实类别，只有合成数据才有：$`\rho_0`$ 是类别 0 的行里标成 1 的比例，$`\rho_1`$ 是类别 1 的行里标成 0 的比例。

| 训练集 | 行数 | 准确率 | 精确率 | 召回率 | F1 | AUROC | $\rho_0$ | $\rho_1$ | 决策阈值 $c$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 原始行（基线） | 8035 | 0.852 | 1.000 | 0.142 | 0.249 | 0.979 | 0.18 | 0.38 | 0.73 |
| 多数投票 | 1910 | 0.886 | 0.992 | 0.340 | 0.506 | 0.981 | 0.05 | 0.29 | 0.68 |
| 清洗后 | 1822 | 0.932 | 0.948 | 0.642 | 0.766 | 0.981 | 0.03 | 0.10 | 0.54 |

清洗丢掉了五个差标注者，把 F1 从 0.25 提高到 0.77，2000 个样本保留了 1822 个。另外 178 个样本要么只有差标注者的标签，要么剩下的标签并列。AUROC 始终是 0.98。

**噪声模型。** 如果标签错误只取决于真实类别，那么 $`x`$ 处的标签 1 有两个来源：类别 1 的样本被标对，或者类别 0 的样本被标错：

$`\displaystyle P(\tilde y = 1 \mid x) = (1 - \rho_1)\, \eta(x) + \rho_0\, (1 - \eta(x)) = \rho_0 + (1 - \rho_0 - \rho_1)\, \eta(x), \qquad \eta(x) = P(y = 1 \mid x).`$

**AUROC 为什么不变。** 只要 $`\rho_0 + \rho_1 < 1`$，它就是 $`\eta`$ 的递增函数，因为它的斜率是 $`1 - \rho_0 - \rho_1`$。所以学 $`P(\tilde y = 1 \mid x)`$ 的模型给样本的排序与 $`\eta`$ 相同；AUROC 只取决于这个排序，因此不变。

**F1 为什么会变：决策阈值。** 分类器学的是 $`P(\tilde y = 1 \mid x)`$，并在它不低于 1/2 时预测 1，也就是在 $`\rho_0 + (1 - \rho_0 - \rho_1) \eta(x) \ge 1/2`$ 时预测 1，即 $`\eta(x) \ge c = (1/2 - \rho_0) / (1 - \rho_0 - \rho_1)`$。由于 $`c - 1/2 = (\rho_1 - \rho_0) / (2 (1 - \rho_0 - \rho_1))`$，当且仅当 $`\rho_0 = \rho_1`$ 时决策阈值等于 1/2，$`\rho_1 > \rho_0`$ 时则大于 1/2。在原始行上，偷懒和中等标注者漏掉了很多 1，$`\rho_1 = 0.38 > \rho_0 = 0.18`$，于是模型只在 $`\eta \approx 0.73`$ 以上才预测 1：它判为 1 的测试样本全都是 1（精确率 1），但大多数 1 都被漏掉了（召回率 0.14）。清洗之所以有效，是因为它同时压低了两个翻转率，并让它们更接近，把决策阈值拉回到 0.54。

<details>
<summary>English Original</summary>

**`majority_vote`** looks at `frac_ones`, the mean of an item's 0/1 labels: above 1/2 is a strict majority of 1s,
below 1/2 one of 0s, and exactly 1/2, an even number of labels split evenly, is a tie, so the item is dropped.

**`clean_labels`** keeps the annotators whose balanced agreement is at least `min_balanced` and takes the majority
vote of their labels. Since `nan >= min_balanced` is False, an annotator that was never compared is dropped too.

**Which metric.** About 17% of the test items are 1, so predicting 0 everywhere already has accuracy
0.83: accuracy hides how many 1s are found. F1 on class 1, 2 TP / (2 TP + FP + FN), has no term for the true
negatives, so the many easy negatives do not move it, and precision and recall show which side a change helps.
AUROC does not depend on the cut, and the cut is what this label noise moves, so the AUROC barely changes (see the
table).

At `seed=0`; the last three columns use the true training classes, which only a synthetic set has:
$\rho_0$ is the fraction of class-0 rows labelled 1 and $\rho_1$ the fraction of class-1 rows labelled 0.

| Training set | Rows | Accuracy | Precision | Recall | F1 | AUROC | $\rho_0$ | $\rho_1$ | Cut $c$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| raw rows (baseline) | 8035 | 0.852 | 1.000 | 0.142 | 0.249 | 0.979 | 0.18 | 0.38 | 0.73 |
| majority vote | 1910 | 0.886 | 0.992 | 0.340 | 0.506 | 0.981 | 0.05 | 0.29 | 0.68 |
| cleaned | 1822 | 0.932 | 0.948 | 0.642 | 0.766 | 0.981 | 0.03 | 0.10 | 0.54 |

Cleaning drops the five bad annotators and raises F1 from 0.25 to 0.77, keeping 1822 of the 2000 items:
the other 178 had only bad labels or a tie among the labels that remain. The AUROC stays at 0.98 throughout.

**The noise model.** When the label errors depend only on the true class, a label 1 at $x$ comes either from a
class-1 item labelled correctly or from a class-0 item labelled wrongly:

$$P(\tilde y = 1 \mid x) = (1 - \rho_1)\\, \eta(x) + \rho_0\\, (1 - \eta(x)) = \rho_0 + (1 - \rho_0 - \rho_1)\\, \eta(x), \qquad \eta(x) = P(y = 1 \mid x).$$

**Why the AUROC stays.** This is an increasing function of $\eta$ whenever $\rho_0 + \rho_1 < 1$, since its slope
is $1 - \rho_0 - \rho_1$. A model of $P(\tilde y = 1 \mid x)$ therefore orders the items as $\eta$ does, and the
AUROC, which depends only on that order, does not change.

**Why F1 moves: the cut.** A classifier that learns $P(\tilde y = 1 \mid x)$ and predicts 1 above 1/2 predicts 1
where $\rho_0 + (1 - \rho_0 - \rho_1) \eta(x) \ge 1/2$, that is where
$\eta(x) \ge c = (1/2 - \rho_0) / (1 - \rho_0 - \rho_1)$. Since
$c - 1/2 = (\rho_1 - \rho_0) / (2 (1 - \rho_0 - \rho_1))$, the cut is 1/2 exactly when $\rho_0 = \rho_1$ and above
1/2 when $\rho_1 > \rho_0$. On the raw rows the lazy and mid annotators miss many 1s,
$\rho_1 = 0.38 > \rho_0 = 0.18$, so the model predicts 1 only above $\eta \approx 0.73$: every test item it calls 1
is a 1 (precision 1), but it misses most of the 1s (recall 0.14). Cleaning works here by bringing the two flip rates
down and closer together, which brings the cut back to 0.54.

</details>

### Part 3

**(a)** 标签 1 在 $y = 1$ 时的概率是 $\alpha_j$，在 $y = 0$ 时是 $1 - \beta_j$；标签 0 的这两个概率分别是 $1 - \alpha_j$ 和 $\beta_j$。给定 $y$ 时各标签相互独立，所以它们的对数似然比可以在样本的各行上直接相加：

$`\displaystyle e_i = \sum_{j \,:\, l_{ij} = 1} \log \frac{\alpha_j}{1 - \beta_j} + \sum_{j \,:\, l_{ij} = 0} \log \frac{1 - \alpha_j}{\beta_j} .`$

当且仅当 $`\alpha_j + \beta_j = 1`$ 时，两项都为 0，也就是标签 1 在 $`y = 0`$ 时和在 $`y = 1`$ 时一样可能。标签与类别无关的标注者（抛硬币的，或总是标 0 的）正属于这种情况，所以他对任何样本都没有贡献。代码里，`map` 把每位标注者的 `alpha` 和 `beta` 放到他的各行上，`log_lr` 是每一行的那一项，最后按样本求和。

**(b)** EM 把各个 $`p_i`$ 存在 `posterior` 里，初值是每个样本的标签中 1 所占的比例，即软多数投票（soft majority vote），然后反复执行：

1. **M 步**，固定各个 $`p_i`$。样本 $`i`$ 的一行以概率 $`p_i`$ 属于类别 1，所以标注者 $`j`$ 的行里，类别 1 的期望行数是 $`\sum p_i`$（`sums["p"]`），其中他标成 1 的期望行数是 $`\sum p_i l`$（`sums["tp"]`）。作为 $`\alpha_j`$ 的函数，期望对数似然是 $`\sum p_i (l \log \alpha_j + (1 - l) \log(1 - \alpha_j))`$，相当于一枚硬币在 $`\sum p_i`$ 次抛掷中出现 $`\sum p_i l`$ 次正面，在两者之比处取最大值。$`\beta_j`$ 用同样的方法由 `sums["tn"]` 和 `sums["q"]` 得到，$`\pi`$ 是各个 $`p_i`$ 的均值。
2. **E 步**，固定各个参数。由贝叶斯公式，样本 $`i`$ 的后验几率（posterior odds）等于先验几率乘以似然比，因为 $`P(\text{labels of } i)`$ 被约掉了，所以 $`\log(p_i / (1 - p_i)) = \log(\pi / (1 - \pi)) + e_i`$：`logit` 把先验的对数几率加到 (a) 的 `evidence` 上，再经过 sigmoid 得到新的 $`p_i`$。
3. 当没有任何 $`p_i`$ 的变化达到 `tol`（`change`），或者已经迭代满 `n_iter` 轮时，停止。

**平滑与保护。** 加一平滑（add-one smoothing）让 $`\alpha_j`$ 和 $`\beta_j`$ 落在 $`(0, 1)`$ 内，对数始终有限：由于 $`0 \le \sum p_i l \le \sum p_i`$，分子至少是 1，至多是分母减 1。`p_clip` 同样让先验留在 $`(0, 1)`$ 内：所有标签都相同时，先验恰好是 0 或 1；EM 塌缩到单一类别时，先验趋向 0 或 1。把 `logit` 截断到 ±500，可以避免 `np.exp` 溢出。

**(c) 训练标签为什么以 0 为阈值划分证据。** 把样本 $`i`$ 标成 1，出错的概率是 $`1 - p_i`$，错在类别 0 的样本上；标成 0，出错的概率是 $`p_i`$，错在类别 1 的样本上。最小化整体标签错误率时，两种错误同等计数，在 $`p_i > 1/2`$ 时标 1。但 $`\rho_1`$ 用类别 1 的样本数（约 $`n \pi`$）去除类别 1 上的错误，$`\rho_0`$ 用约 $`n (1 - \pi)`$ 去除类别 0 上的错误，所以最小化 $`\rho_0 + \rho_1`$ 时，应在 $`p_i / \pi > (1 - p_i) / (1 - \pi)`$ 时标 1，也就是后验几率超过先验几率时；由 E 步，这等价于 $`e_i > 0`$。这正是等先验下的决策。下表中它给出 $`\rho_0 = \rho_1 = 0.10`$，所以 Part 2 的决策阈值是 1/2；类别的基础比率（base rate）留给分类器自己去学。

**改用后验以 1/2 为阈值。** 后验的 logit 是 $`\log(\pi / (1 - \pi)) + e_i \approx e_i - 1.6`$，所以这相当于在证据约为 1.6 处划分：边界附近的样本被划为 0，$`\rho_1`$ 增大到 0.20，Part 2 中的决策阈值又上移到 0.61。

**样本权重。** 等先验下样本 $`i`$ 的后验是 $`\sigma(e_i)`$，而 $`\lvert \tanh(e_i / 2) \rvert = \lvert 2 \sigma(e_i) - 1 \rvert`$ 是两个类别概率之差：标签让样本停在五五开时为 0，标签明确时接近 1。于是不确定的样本比明确的样本占比更低，又不必直接丢弃。用示例中给定的 $`\alpha`$ 和 $`\beta`$，样本 4（证据 1.50）的权重是 0.64，样本 0（证据 5.49）的权重是 0.99。

```python
def item_evidence(labels: pd.DataFrame, annotators: pd.DataFrame) -> pd.Series:
    """labels: columns item_id, annotator_id, label. annotators: indexed by annotator_id, columns
    sensitivity and specificity, each in (0, 1). Returns the evidence of every item, indexed by item_id."""
    # the labels are independent given y, so the log likelihood ratio of item i adds up over its rows:
    # e_i = log P(labels of i | y = 1) - log P(labels of i | y = 0)
    #   = sum_j (log P(l_ij | y = 1) - log P(l_ij | y = 0)), over the annotators j of item i
    # a label 1 has prob alpha_j under y = 1 and 1 - beta_j under y = 0, a label 0 has 1 - alpha_j and beta_j,
    # so a row adds log(alpha_j / (1 - beta_j)) if l_ij = 1 and log((1 - alpha_j) / beta_j) if l_ij = 0
    # both terms are 0 exactly when alpha_j + beta_j = 1: a coin or an always-0 annotator adds nothing
    alpha = labels["annotator_id"].map(annotators["sensitivity"])  # (A,) => (L,)
    beta = labels["annotator_id"].map(annotators["specificity"])  # (L,)
    log_lr = np.where(labels["label"] == 1, np.log(alpha / (1 - beta)), np.log((1 - alpha) / beta))  # (L,)
    return labels.assign(log_lr=log_lr).groupby("item_id")["log_lr"].sum()  # (L,) => (n,)


def dawid_skene(labels: pd.DataFrame, n_iter: int = 200, tol: float = 1e-4
                ) -> tuple[pd.DataFrame, pd.DataFrame, float]:
    """labels: columns item_id, annotator_id, label. Returns (items, annotators, prior): items indexed by
    item_id with columns evidence and posterior, annotators indexed by annotator_id with columns
    sensitivity and specificity, prior the estimate of P(y = 1)."""
    # p_i = P(y_i = 1 | labels of i), and each sum for annotator j runs over its rows, l the label of the row
    # m-step, the p_i fixed: j has sum p_i class-1 rows in expectation, sum p_i * l of them labelled 1, and the
    # likelihood is largest at their ratio; beta_j and the prior the same way:
    #   alpha_j = sum p_i * l / sum p_i, beta_j = sum (1 - p_i) * (1 - l) / sum (1 - p_i), prior = mean of p_i
    # e-step, by Bayes' rule (P(labels of i) cancels in the odds):
    #   p_i / (1 - p_i) = (prior / (1 - prior)) * P(labels of i | y = 1) / P(labels of i | y = 0)
    #   log(p_i / (1 - p_i)) = log(prior / (1 - prior)) + evidence_i
    posterior = labels.groupby("item_id")["label"].mean()  # (n,), we start from the soft majority vote
    y = labels["label"]  # (L,)
    for _ in range(n_iter):
        # m-step, the expected confusion counts of every annotator
        p = labels["item_id"].map(posterior)  # (n,) => (L,)
        q = 1 - p  # (L,)
        rows = labels.assign(p=p, q=q, tp=p * y, tn=q * (1 - y))  # (L, 7)
        sums = rows.groupby("annotator_id")[["p", "q", "tp", "tn"]].sum()  # (A, 4)
        annotators = pd.DataFrame({"sensitivity": (sums["tp"] + 1) / (sums["p"] + 2),   # warning: add-one, or a lazy
                                   "specificity": (sums["tn"] + 1) / (sums["q"] + 2)})  # annotator gives log(0)
        prior = float(posterior.mean())
        # e-step
        evidence = item_evidence(labels, annotators)  # (n,)
        p_clip = np.clip(prior, 1e-12, 1 - 1e-12)  # warning: guard single-class collapse (prior in {0, 1})
        logit = np.clip(evidence + np.log(p_clip / (1 - p_clip)), -500, 500)  # (n,), avoid exp overflow
        new_posterior = 1 / (1 + np.exp(-logit))  # (n,)
        change = np.max(np.abs(new_posterior - posterior))
        posterior = new_posterior
        if change < tol:
            break
    return pd.DataFrame({"evidence": evidence, "posterior": posterior}), annotators, prior  # (n, 2), (A, 2)


def ds_training_set(labels: pd.DataFrame) -> pd.DataFrame:
    """Returns one row per item, columns item_id, label = 1 if evidence > 0 else 0, and
    weight = |tanh(evidence / 2)|, sorted by item_id."""
    # the posterior logit is log(prior / (1 - prior)) + e, about e - 1.6 for a prior of 0.17, so a cut of the
    # posterior at 0.5 cuts e at about 1.6: the borderline items go to 0, rho_1 grows, and c of part 2 moves up
    # we cut the evidence at 0 instead, the decision with equal priors: it minimises rho_0 + rho_1 rather than
    # the overall label error and keeps the two close together; the classifier learns the base rate itself
    # with equal priors the posterior is sigmoid(e), so |tanh(e / 2)| = |2 * sigmoid(e) - 1| is the gap between
    # the two class probabilities: 0 for an item its labels leave at even odds, near 1 for a clear one
    items, _, _ = dawid_skene(labels)
    evidence = items["evidence"]  # (n,)
    return pd.DataFrame({
        "label": (evidence > 0).astype(int),
        "weight": np.abs(np.tanh(evidence / 2)),
    }).reset_index()  # (n, 3)
```

`seed=0` 时，EM 把先验估计为 0.172（训练集的真实比例是 0.159）。两个偷懒的标注者得到的灵敏度是 0.04，特异度约 0.96；三个随机标注者的两项都约为 0.5。所以这五个标注者的 $\alpha + \beta - 1$ 都接近 0，不需要对任何分数设决策阈值，这五位标注者的贡献就自动趋近于零。在同一个测试集上：

| 训练集 | 行数 | 准确率 | 精确率 | 召回率 | F1 | AUROC | $\rho_0$ | $\rho_1$ | 决策阈值 $c$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 清洗后（Part 2） | 1822 | 0.932 | 0.948 | 0.642 | 0.766 | 0.981 | 0.03 | 0.10 | 0.54 |
| `ds_training_set` | 2000 | 0.942 | 0.907 | 0.735 | 0.812 | 0.981 | 0.10 | 0.10 | 0.50 |
| 后验 > 0.5 | 2000 | 0.920 | 0.969 | 0.552 | 0.704 | 0.981 | 0.03 | 0.20 | 0.61 |

EM 训练集保留了全部 2000 个样本，F1 达到 0.81；去掉权重是 0.78，直接用训练样本的真实类别是 0.82。在下面检查的每个种子上，排序都一样：原始行 < 多数投票 < 清洗后 < EM。

<details>
<summary>English Original</summary>

**(a)** A label 1 has the probability $\alpha_j$ under $y = 1$ and $1 - \beta_j$ under $y = 0$, and a
label 0 has $1 - \alpha_j$ and $\beta_j$. The labels are independent given $y$, so their log
likelihood ratios add up over the rows of the item:

$$e_i = \sum\_{j \\,:\\, l\_{ij} = 1} \log \frac{\alpha_j}{1 - \beta_j} + \sum\_{j \\,:\\, l\_{ij} = 0} \log \frac{1 - \alpha_j}{\beta_j} .$$

Both terms are 0 exactly when $\alpha_j + \beta_j = 1$, that is when a label 1 is as likely under $y = 0$ as under
$y = 1$. An annotator whose label does not depend on the class (a coin, or always 0) is such a case, so it adds
nothing to any item. In the code, `map` puts each annotator's `alpha` and `beta` on its rows, `log_lr` is the term
of every row, and the sum runs per item.

**(b)** EM keeps the $p_i$ in `posterior`, starting from the fraction of 1s among the labels of each item (the
soft majority vote), and repeats:

1. **M-step**, the $p_i$ fixed. A row of item $i$ is of class 1 with probability $p_i$, so annotator $j$ has
   $\sum p_i$ class-1 rows in expectation (`sums["p"]`) and labels $\sum p_i l$ of them 1 (`sums["tp"]`). As a
   function of $\alpha_j$ the expected log likelihood is $\sum p_i (l \log \alpha_j + (1 - l) \log(1 - \alpha_j))$,
   that of a coin with $\sum p_i l$ heads in $\sum p_i$ tosses, which is largest at their ratio. $\beta_j$ comes
   from `sums["tn"]` and `sums["q"]` the same way, and $\pi$ is the mean of the $p_i$.
2. **E-step**, the parameters fixed. By Bayes' rule the posterior odds of item $i$ are its prior odds times its
   likelihood ratio, since $P(\text{labels of } i)$ cancels, so
   $\log(p_i / (1 - p_i)) = \log(\pi / (1 - \pi)) + e_i$: `logit` adds the prior log odds to the `evidence` of
   (a), and the sigmoid gives the new $p_i$.
3. Stop when no $p_i$ moved by `tol` or more (`change`), or after `n_iter` rounds.

**Smoothing and guards.** The add-one smoothing keeps $\alpha_j$ and $\beta_j$ in $(0, 1)$, where the logarithms
are finite: since $0 \le \sum p_i l \le \sum p_i$, the numerator is at least 1 and at most the denominator minus 1.
`p_clip` keeps the prior inside $(0, 1)$ as well: the prior is exactly 0 or 1 when all the labels are equal, and
tends to 0 or 1 when EM collapses to one class. Clipping `logit` to ±500 keeps `np.exp` from overflowing.

**(c) Why the label cuts the evidence at 0.** Labelling item $i$ as 1 is wrong with probability $1 - p_i$, on a
class-0 item; labelling it 0 is wrong with probability $p_i$, on a class-1 item. Minimising the overall label
error counts both mistakes the same and labels 1 when $p_i > 1/2$. But $\rho_1$ divides the mistakes on class 1 by
the number of class-1 items, about $n \pi$, and $\rho_0$ those on class 0 by about $n (1 - \pi)$, so minimising
$\rho_0 + \rho_1$ labels 1 when $p_i / \pi > (1 - p_i) / (1 - \pi)$: when the posterior odds exceed the prior odds,
which by the E-step means $e_i > 0$. This is the decision with equal priors. In the table below it gives
$\rho_0 = \rho_1 = 0.10$, so the cut of Part 2 is 1/2; the classifier learns the base rate by itself.

**Cutting the posterior at 1/2 instead.** The posterior logit is $\log(\pi / (1 - \pi)) + e_i \approx e_i - 1.6$,
so this cuts the evidence at about 1.6: the borderline items go to 0, $\rho_1$ grows to 0.20, and the cut of Part 2
moves up again, to 0.61.

**The weight.** With equal priors the posterior of item $i$ is $\sigma(e_i)$, and
$\lvert \tanh(e_i / 2) \rvert = \lvert 2 \sigma(e_i) - 1 \rvert$ is the gap between the two class probabilities:
0 for an item its labels leave at even odds, near 1 for a clear one. An uncertain item thus counts less than a
clear one, without being dropped. With the example's $\alpha$ and $\beta$, item 4 (evidence 1.50) gets the weight
0.64 and item 0 (evidence 5.49) gets 0.99.

At `seed=0` EM puts the prior at 0.172 (the true training rate is 0.159). The two lazy annotators get
a sensitivity of 0.04 and a specificity of about 0.96, the three random ones about 0.5 and 0.5, so all
five have $\alpha + \beta - 1$ near 0 and drop out by themselves, with no cut on any score. On the
same test set:

| Training set | Rows | Accuracy | Precision | Recall | F1 | AUROC | $\rho_0$ | $\rho_1$ | Cut $c$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| cleaned (Part 2) | 1822 | 0.932 | 0.948 | 0.642 | 0.766 | 0.981 | 0.03 | 0.10 | 0.54 |
| `ds_training_set` | 2000 | 0.942 | 0.907 | 0.735 | 0.812 | 0.981 | 0.10 | 0.10 | 0.50 |
| posterior > 0.5 | 2000 | 0.920 | 0.969 | 0.552 | 0.704 | 0.981 | 0.03 | 0.20 | 0.61 |

The EM training set keeps all 2000 items and reaches F1 0.81; without the weights it reaches 0.78,
and the true training classes themselves give 0.82. On every seed checked below the order is the same:
raw rows < majority vote < cleaned < EM.

</details>

### 追问

- 如果有少量专家标注的样本，就用专家标签代替 Part 1 里的同伴多数；EM 也从这些样本出发，把它们的 $p_i$ 固定为 0 或 1。
- 如果标注者给的是置信分而不是硬标签（hard labels），可以算每个标注者相对同伴多数的 AUROC，用来区分校准有偏差的标注者（排序对、决策阈值错：为该标注者重新设阈值）和随机的标注者（AUROC 接近 1/2：丢弃该标注者）。
- 样本只有寥寥几个时，EM 可能塌缩到一个类别，先验跑到 0 或 1，示例上就是这样。从多数投票出发，并检查先验是否合理。
- 同伴一致率和 EM 都假设错误相互独立。两个互相抄的标注者会互相印证；两两一致率矩阵，或者每对标注者的 Cohen's kappa，可以把他们找出来。
- 模型的单币（one-coin）版本令 $\alpha_j = \beta_j = r_j$，在加权投票里给每个标注者的权重是 $\log(r_j / (1 - r_j))$。这里需要双币（two-coin）版本，因为中等标注者漏掉 1 的频率远高于漏掉 0 的频率。

<details>
<summary>English Original</summary>

- With a few expert-labelled items, replace the peer majority of Part 1 by the expert label, and start
  EM from those items with their $p_i$ held at 0 or 1.
- When the annotators give confidence scores instead of hard labels, the AUROC of each annotator against
  its peer majority separates a miscalibrated annotator (good order, wrong cut: re-threshold it) from a
  random one (AUROC near 1/2: drop it).
- On a handful of items EM can collapse to one class, the prior running to 0 or 1; on the example it does.
  Start from the majority vote and check that the prior is plausible.
- Peer agreement and EM both assume independent errors. Two annotators who copy each other confirm
  each other; a matrix of pairwise agreement, or Cohen's kappa per pair, exposes them.
- The one-coin version of the model, $\alpha_j = \beta_j = r_j$, gives every annotator the weight
  $\log(r_j / (1 - r_j))$ in a weighted vote; the two-coin version is needed here because the mid
  annotators miss 1s far more often than 0s.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import math

toy = pd.DataFrame([
    (0, "a", 1), (0, "b", 1), (0, "c", 1), (0, "d", 0),
    (1, "a", 0), (1, "b", 0), (1, "c", 1), (1, "d", 0),
    (2, "a", 1), (2, "b", 1), (2, "d", 0),
    (3, "a", 0), (3, "c", 0), (3, "d", 0),
    (4, "b", 1), (4, "c", 0), (4, "d", 0),
    (5, "a", 0), (5, "b", 0), (5, "d", 0),
], columns=["item_id", "annotator_id", "label"])

# part 1 on the example
summary = annotator_summary(toy)
assert summary["n_labels"].tolist() == [5, 5, 4, 6] and np.allclose(summary["pos_rate"], [0.4, 0.6, 0.5, 0.0])
agreement = peer_agreement(toy)
assert agreement.index.tolist() == ["a", "b", "c", "d"] and agreement["n_compared"].tolist() == [4, 4, 3, 5]
assert np.allclose(agreement["agreement"], [1, 3 / 4, 2 / 3, 3 / 5])
assert np.allclose(agreement["balanced_agreement"], [1, 5 / 6, 3 / 4, 1 / 2])

# part 2 on the example
assert majority_vote(toy).values.tolist() == [[0, 1], [1, 0], [2, 1], [3, 0], [4, 0], [5, 0]]
assert clean_labels(toy).values.tolist() == [[0, 1], [1, 0], [2, 1], [3, 0], [5, 0]]

# part 3 on the example
toy_annotators = pd.DataFrame({"sensitivity": [0.9, 0.9, 0.6, 0.05], "specificity": [0.9, 0.9, 0.8, 0.95]},
                              index=["a", "b", "c", "d"])
log9, log3, log2 = math.log(9), math.log(3), math.log(2)
assert np.allclose(item_evidence(toy, toy_annotators),
                   [2 * log9 + log3, log3 - 2 * log9, 2 * log9, -log9 - log2, log9 - log2, -2 * log9])
assert ds_training_set(toy)["label"].tolist() == [0] * 6 and dawid_skene(toy)[2] < 0.01   # em collapses on 6 items


def peer_agreement_loops(labels):   # the definition, one row and one peer at a time
    by_item = {}
    for item, ann, lab in labels.itertuples(index=False):
        by_item.setdefault(item, []).append((ann, lab))
    agree = {}
    for item, ann, lab in labels.itertuples(index=False):
        peers = [l for a, l in by_item[item] if a != ann]
        ones = sum(peers)
        if 2 * ones == len(peers):
            continue                                   # a tie, or no peer
        agree.setdefault(ann, []).append((int(2 * ones > len(peers)), lab))
    out = {}
    for ann, pairs in agree.items():
        raw = sum(p == l for p, l in pairs) / len(pairs)
        per_class = [[p == l for p, l in pairs if p == k] for k in (0, 1)]
        bal = sum(sum(c) / len(c) for c in per_class) / 2 if all(per_class) else math.nan
        out[ann] = (len(pairs), raw, bal)
    return out


def majority_loops(labels):
    votes = {}
    for item, _, lab in labels.itertuples(index=False):
        votes.setdefault(item, []).append(lab)
    return [[item, int(2 * sum(v) > len(v))] for item, v in sorted(votes.items()) if 2 * sum(v) != len(v)]


def dawid_skene_loops(labels, n_iter):   # the same em, with python loops and floats
    rows = list(labels.itertuples(index=False))
    items = sorted({r[0] for r in rows})
    anns = sorted({r[1] for r in rows})
    post = {i: np.mean([l for it, _, l in rows if it == i]) for i in items}
    for _ in range(n_iter):
        sens, spec = {}, {}
        for a in anns:
            mine = [(post[i], l) for i, aa, l in rows if aa == a]
            sens[a] = (sum(p * l for p, l in mine) + 1) / (sum(p for p, _ in mine) + 2)
            spec[a] = (sum((1 - p) * (1 - l) for p, l in mine) + 1) / (sum(1 - p for p, _ in mine) + 2)
        prior = sum(post.values()) / len(items)
        ev = {i: 0.0 for i in items}
        for i, a, l in rows:
            ev[i] += math.log(sens[a] / (1 - spec[a])) if l == 1 else math.log((1 - sens[a]) / spec[a])
        post = {i: 1 / (1 + math.exp(-(ev[i] + math.log(prior / (1 - prior))))) for i in items}
    return sens, spec, ev


rng = np.random.default_rng(0)
for _ in range(40):
    n_rows = rng.integers(1, 40)
    small = pd.DataFrame({"item_id": rng.integers(0, 8, size=n_rows),
                          "annotator_id": rng.choice(list("pqrst"), size=n_rows),
                          "label": rng.integers(0, 2, size=n_rows)}).drop_duplicates(["item_id", "annotator_id"])
    got = peer_agreement(small)
    want = peer_agreement_loops(small)
    assert sorted(want) == got.dropna(subset=["n_compared"]).index.tolist()
    for ann, (n, raw, bal) in want.items():
        assert got.loc[ann, "n_compared"] == n and np.isclose(got.loc[ann, "agreement"], raw)
        assert np.isclose(got.loc[ann, "balanced_agreement"], bal, equal_nan=True)
    assert majority_vote(small).values.tolist() == majority_loops(small)
    if small["label"].nunique() == 2:
        items, annotators, _ = dawid_skene(small, n_iter=5, tol=0.0)
        sens, spec, ev = dawid_skene_loops(small, n_iter=5)
        assert np.allclose(annotators["sensitivity"], [sens[a] for a in annotators.index])
        assert np.allclose(annotators["specificity"], [spec[a] for a in annotators.index])
        assert np.allclose(items["evidence"], [ev[i] for i in items.index])
    else:
        items, annotators, prior = dawid_skene(small, n_iter=5, tol=0.0)
        assert np.isfinite(items.to_numpy()).all() and np.isfinite(annotators.to_numpy()).all() and np.isfinite(prior)

# degenerate single-class labels stay finite without NaN or runtime warnings
all_zero = toy.assign(label=0)
items0, anns0, prior0 = dawid_skene(all_zero)
assert np.isfinite(items0.to_numpy()).all() and np.isfinite(anns0.to_numpy()).all() and np.isfinite(prior0)

# the pipelines on generated data
for seed in range(5):
    features, labels, test, truth = make_dataset(seed)
    tier, y_train = truth["tier"], truth["y_train"]
    bad = tier.index[tier.isin(["random", "lazy"])]
    agreement = peer_agreement(labels)
    flagged = agreement.index[agreement["balanced_agreement"] < 0.6]
    assert set(bad) <= set(flagged) and not tier[flagged].eq("good").any()   # all bad dropped, no good one
    lazy = tier.index[tier == "lazy"]
    assert agreement.loc[lazy, "agreement"].min() > agreement.loc[tier.index[tier == "mid"], "agreement"].min()

    cleaned = clean_labels(labels)
    ds = ds_training_set(labels)
    items, annotators, prior = dawid_skene(labels)
    tilted = (items["posterior"] > 0.5).astype(int).rename("label").reset_index()
    assert len(cleaned) > 0.85 * N_TRAIN and len(ds) == N_TRAIN
    youden = annotators["sensitivity"] + annotators["specificity"] - 1
    assert youden[bad].abs().max() < 0.25 and youden[tier == "good"].min() > 0.55
    assert abs(prior - y_train.mean()) < 0.03

    m = {name: train_and_eval(df, features, test) for name, df in
         [("raw", labels), ("majority", majority_vote(labels)), ("cleaned", cleaned), ("ds", ds), ("tilted", tilted)]}
    f1 = {k: v["f1"] for k, v in m.items()}
    auroc = [v["auroc"] for v in m.values()]
    assert f1["raw"] < f1["majority"] < f1["cleaned"] < f1["ds"]
    assert f1["tilted"] < f1["ds"] - 0.05
    assert max(auroc) - min(auroc) < 0.01                                 # the order barely moves
    assert m["raw"]["accuracy"] > 1 - test["label"].mean()                 # even the worst beats all-zero by a little
    if seed == 0:
        assert len(labels) == 8035 and len(cleaned) == 1822 and len(majority_vote(labels)) == 1910
        assert round(y_train.mean(), 3) == 0.159 and round(test["label"].mean(), 3) == 0.172
        assert agreement.loc[bad, "balanced_agreement"].max() < 0.54 < 0.65 < agreement.drop(bad)["balanced_agreement"].min()
        assert np.round(agreement.loc[lazy, "agreement"], 2).tolist() == [0.81, 0.85]
        plain = agreement["agreement"].groupby(tier).agg(["min", "max"]).round(2)  # (4, 2)
        assert plain.loc["mid"].tolist() == [0.78, 0.85] and plain.loc["good"].tolist() == [0.83, 0.88]
        assert agreement.loc[bad, "balanced_agreement"].min() > 0.49
        assert np.round(annotators.loc[lazy, "sensitivity"], 2).tolist() == [0.04, 0.04] and round(prior, 3) == 0.172
        table = pd.DataFrame(m).T[["accuracy", "precision", "recall", "f1", "auroc"]].round(3)
        assert table.values.tolist() == [[0.852, 1.0, 0.142, 0.249, 0.979], [0.886, 0.992, 0.34, 0.506, 0.981],
                                         [0.932, 0.948, 0.642, 0.766, 0.981], [0.942, 0.907, 0.735, 0.812, 0.981],
                                         [0.92, 0.969, 0.552, 0.704, 0.981]]
        assert round(train_and_eval(ds.drop(columns="weight"), features, test)["f1"], 3) == 0.782
        assert round(train_and_eval(y_train.rename_axis("item_id").reset_index(), features, test)["f1"], 3) == 0.82

        def flip_rates(df):   # (rho0, rho1) against the hidden classes
            t = y_train.loc[df["item_id"]].to_numpy()
            return np.mean(df["label"].to_numpy()[t == 0]), np.mean(1 - df["label"].to_numpy()[t == 1])

        rho = np.array([flip_rates(df) for df in (labels, majority_vote(labels), cleaned, ds, tilted)])  # (5, 2)
        cut = (0.5 - rho[:, 0]) / (1 - rho[:, 0] - rho[:, 1])  # (5,)
        assert np.round(rho, 2).tolist() == [[0.18, 0.38], [0.05, 0.29], [0.03, 0.1], [0.1, 0.1], [0.03, 0.2]]
        assert np.round(cut, 2).tolist() == [0.73, 0.68, 0.54, 0.5, 0.61]
```

</details>

</details>
