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

标注者分成几个质量档次，档次没有给出：大多数标注者标得好或比较好，有的随机乱标，有的几乎总是回答 0。模型是给定的，当作黑盒使用。`train_and_eval(train, features, test)` 接收一个训练集，每个训练样例一行，列为 `item_id`、`label` 和可选的 `weight`（同一个样本可以出现在多行）。它拼接特征，拟合逻辑回归，然后返回模型在测试集上以 0.5 为切点的准确率（accuracy）、精确率（precision）、召回率（recall）和 F1 分数（F1 score），以及 AUROC。任务是只改动训练集，来提升这些返回的指标。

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

把硬预测和真实类别对照，可以得到*真正例*（true positive，TP：类别 1，预测为 1）、*假正例*（false positive，FP：类别 0，预测为 1）和*假负例*（false negative，FN：类别 1，预测为 0）。*精确率*是 TP / (TP + FP)，*召回率*是 TP / (TP + FN)，*F1 分数*是两者的调和平均，即 2 TP / (2 TP + FP + FN)。*AUROC*（ROC 曲线下面积）是这样一个概率：随机抽一个类别 1 的样本和一个类别 0 的样本，前者的预测概率比后者高；两者相等时算一半。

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

### Part 1 — 探索标签，并在没有金标准标签的情况下给每个标注者打分

**(a)** 汇总每个标注者的情况：它给出的标签数，以及其中 1 所占的比例。

**(b)** 根据每个标注者与同伴（peers）的一致程度，给它打分。对一行（样本 $i$，标注者 $j$，标签 $l$），*同伴*是样本 $i$ 的其他标签。同伴中超过一半是 1 时，*同伴多数*（peer majority）是 1；少于一半是 1 时，同伴多数是 0。同伴打平或没有同伴的行不计入。$`j`$ 的*一致率*（agreement）是它剩下的行里 $l$ 等于同伴多数的比例。*平衡一致率*（balanced agreement）是两个这样的比例的平均值，一个只算同伴多数为 0 的行，一个只算同伴多数为 1 的行；如果其中一组没有任何行，平衡一致率就是 `nan`。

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

在样本 0 上，`d` 的同伴 `a`、`b`、`c` 都标 1，所以 `d` 标的 0 与同伴多数不一致。在样本 2 上，`a` 的同伴是 `b`（1）和 `d`（0），两边打平，所以 `a` 的这一行不计入。在同伴多数为 0 的三行（样本 1、3、5）上，`d` 全部一致；在同伴多数为 1 的两行（样本 0 和 2）上，`d` 全不一致。

### Part 2 — 清洗训练集，并与基线比较

**(a)** 实现多数投票（majority vote）：每个样本一行，样本的标签中超过一半是 1 时标签为 1，少于一半是 1 时标签为 0；标签打平的样本丢弃。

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

在示例上，`majority_vote` 给样本 0 到 5 标上 `[1, 0, 1, 0, 0, 0]`；样本 4 的标签是 1、0、0，所以得到 0。`clean_labels` 丢弃平衡一致率为 1/2 的 `d`，返回样本 0、1、2、3、5，标签为 `[1, 0, 1, 0, 0]`：样本 4 只剩 `b`（1）和 `c`（0），两边打平，所以不保留。

### Part 3 — 用 EM 估计每个标注者的混淆矩阵

标注者 $j$ 用两个参数刻画：*灵敏度*（sensitivity）$`\alpha_j = P(\text{label } 1 \mid y = 1)`$ 和*特异度*（specificity）$`\beta_j = P(\text{label } 0 \mid y = 0)`$。模型假设给定真实类别 $y$ 时各标签相互独立，类别的先验为 $\pi = P(y = 1)$。一个样本的*证据*（evidence）是它的标签的对数似然比，即 $\log P(\text{labels} \mid y = 1) - \log P(\text{labels} \mid y = 0)$。

**(a)** 给定 $\alpha_j$ 和 $\beta_j$，计算每个样本的证据。

**(b)** 实现 Dawid 和 Skene 的期望最大化（expectation–maximisation，EM）估计。初始时令 $p_i$ 等于样本 $i$ 的标签中 1 的比例，然后反复做两步。第一步，估计 $\alpha_j = (\sum p_i l + 1) / (\sum p_i + 2)$ 和 $\beta_j = (\sum (1 - p_i)(1 - l) + 1) / (\sum (1 - p_i) + 2)$，求和遍历 $j$ 的所有行，$`l`$ 是该行的标签；再令 $\pi$ 等于所有 $p_i$ 的平均值。第二步，令 $p_i = P(y_i = 1 \mid \text{labels of } i)$。当所有 $p_i$ 的变化都小于 `tol`，或者已经迭代了 `n_iter` 轮时，停止。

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

在示例上，取 `a` 和 `b` 的 $(\alpha, \beta)$ = (0.9, 0.9)，`c` 的为 (0.6, 0.8)，`d` 的为 (0.05, 0.95)。这时样本 4 的证据是 $\log(0.9 / 0.1) + \log(0.4 / 0.8) + \log(0.95 / 0.95) = \log 9 - \log 2 \approx 1.50$：`b` 的 1 压过了 `c` 的 0，`d` 的 0 不起任何作用。六个样本的证据依次是 $2\log 9 + \log 3$、$`\log 3 - 2\log 9`$、$`2\log 9`$、$`-\log 9 - \log 2`$、$`\log 9 - \log 2`$ 和 $-2\log 9$，所以标签为 `[1, 0, 1, 0, 1, 0]`。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点：以哪个指标为准（这里是类别 1 的 F1，见 Part 2），以及允许丢掉多少数据。Part 2 保留约 91% 的样本，Part 3 保留全部样本。

### Part 1

**(a)** 一次 `groupby` 加命名聚合（named aggregation）即可。

**(b)** 计算参照时要把标注者 $j$ 自己排除在外，这一点很重要：一个样本有三个标签时，如果多数把 $j$ 也算进去，那么只要有一个同伴和 $j$ 标得一样，多数就会和 $j$ 一致。用 `transform` 取每个样本的总计，减去本行自己的标签，就一次得到所有行的同伴计数，不必对每个标注者各扫一遍。

之所以需要平衡版本，是因为类别不平衡。总是标 0 的标注者，在同伴多数为 0 的每个样本上都和同伴一致，而这类样本约占 84%，所以按普通一致率，它能排进好标注者之列。它的平衡一致率却是 1/2，相当于抛硬币，与类别比例无关。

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
    # 2 * ones - n_peers is > 0 for a peer majority of 1, < 0 for one of 0, and 0 for a tie or no peer
    margin = 2 * peer_ones - n_peers  # (L,)
    rows = labels[margin != 0].assign(peer=(margin[margin != 0] > 0).astype(int))  # (L', 4)
    rows["agree"] = rows["label"] == rows["peer"]  # (L',)
    out = rows.groupby("annotator_id")["agree"].agg(n_compared="size", agreement="mean")  # (A, 2)
    # balanced: the agreement on the rows the peers call 0 and on those they call 1, averaged
    per_class = rows.groupby(["annotator_id", "peer"])["agree"].mean().unstack().reindex(columns=[0, 1])  # (A, 2)
    out["balanced_agreement"] = per_class.mean(axis=1, skipna=False)  # warning: plain agreement rewards always saying 0
    return out.reindex(sorted(labels["annotator_id"].unique()))  # an annotator never compared gets nan
```

`seed=0` 时共有 8035 个标签，每个样本 3 到 5 个。三个随机标注者的 `pos_rate` ≈ 0.5，两个偷懒的标注者 ≈ 0.03，其他标注者约为 0.2，所以只看汇总表就能把这五个标注者挑出来。按普通一致率，偷懒的标注者 `a07` 和 `a11` 分别得到 0.81 和 0.85，落在中等标注者的区间（0.78 到 0.85）内，也接近好标注者（0.83 到 0.88）。按平衡一致率，五个差标注者都在 0.49 到 0.54 之间，其他标注者全部高于 0.65。

### Part 2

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

**选哪个指标。** 测试集里约 17% 是 1，所以全部预测 0 的准确率就已经有 0.83：准确率反映不出模型找到了多少个 1。类别 1 的 F1 不受大量容易判断的负例影响，精确率和召回率则能看出一个改动帮的是哪一边。AUROC 与切点无关，而这种标签噪声移动的恰恰是切点，所以 AUROC 几乎不变（见下表）。

```python
features, labels, test, truth = make_dataset(0)
results = pd.DataFrame({
    "raw rows": train_and_eval(labels, features, test),
    "majority vote": train_and_eval(majority_vote(labels), features, test),
    "cleaned": train_and_eval(clean_labels(labels), features, test),
}).T  # (3, 5)
```

下表是 `seed=0` 时的结果。最后三列用到了训练样本的真实类别，只有合成数据才有：$`\rho_0`$ 是类别 0 的行里标成 1 的比例，$`\rho_1`$ 是类别 1 的行里标成 0 的比例。

| 训练集 | 行数 | 准确率 | 精确率 | 召回率 | F1 | AUROC | $\rho_0$ | $\rho_1$ | 切点 $c$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 原始行（基线） | 8035 | 0.852 | 1.000 | 0.142 | 0.249 | 0.979 | 0.18 | 0.38 | 0.73 |
| 多数投票 | 1910 | 0.886 | 0.992 | 0.340 | 0.506 | 0.981 | 0.05 | 0.29 | 0.68 |
| 清洗后 | 1822 | 0.932 | 0.948 | 0.642 | 0.766 | 0.981 | 0.03 | 0.10 | 0.54 |

清洗丢掉了五个差标注者，把 F1 从 0.25 提高到 0.77，2000 个样本保留了 1822 个。另外 178 个样本要么只有差标注者的标签，要么剩下的标签打平。AUROC 始终是 0.98。

原因在于噪声的形式。如果标签错误只取决于真实类别，那么在 $x$ 处得到标签 1 的概率是

$`\displaystyle P(\tilde y = 1 \mid x) = (1 - \rho_1)\, \eta(x) + \rho_0\, (1 - \eta(x)) = \rho_0 + (1 - \rho_0 - \rho_1)\, \eta(x), \qquad \eta(x) = P(y = 1 \mid x).`$

只要 $\rho_0 + \rho_1 < 1$，它就是 $\eta$ 的增函数，所以样本的排序不变，AUROC 也就不变。变的是切点。设分类器学到的是 $P(\tilde y = 1 \mid x)$，并在它超过 1/2 时预测 1，那么它实际上是在 $\eta(x) \ge c = (1/2 - \rho_0) / (1 - \rho_0 - \rho_1)$ 时预测 1；当且仅当 $\rho_0 = \rho_1$ 时，$`c`$ 等于 1/2。在原始行上，偷懒和中等标注者漏掉了很多 1，$`\rho_1 = 0.38 > \rho_0 = 0.18`$，所以模型只在 $\eta \approx 0.73$ 以上才预测 1：精确率为 1，召回率为 0.14。清洗在这里有效，是因为它让两个翻转率都降了下来，并且彼此接近。

### Part 3

**(a)** 标签 1 在 $y = 1$ 时的概率是 $\alpha_j$，在 $y = 0$ 时是 $1 - \beta_j$；标签 0 的这两个概率分别是 $1 - \alpha_j$ 和 $\beta_j$。给定 $y$ 时各标签相互独立，所以它们的对数似然比可以在样本的各行上直接相加：

$`\displaystyle e_i = \sum_{j \,:\, l_{ij} = 1} \log \frac{\alpha_j}{1 - \beta_j} + \sum_{j \,:\, l_{ij} = 0} \log \frac{1 - \alpha_j}{\beta_j} .`$

当且仅当 $\alpha_j + \beta_j = 1$ 时，两项都为 0。所以标签与类别无关的标注者（抛硬币的，或总是标 0 的）对任何样本都没有贡献。

**(b)** 由贝叶斯公式，$`\log(p_i / (1 - p_i)) = \log(\pi / (1 - \pi)) + e_i`$，这就是 E 步。给定各个 $p_i$，$`j`$ 的行里类别 1 的期望行数是 $\sum p_i$，这些行里它标成 1 的期望行数是 $\sum p_i l$，所以 $\alpha_j$ 取两者之比时似然最大。用同样的方法求 $\beta_j$ 和 $\pi$，合起来就是 M 步。加一平滑（add-one smoothing）让 $\alpha_j$ 和 $\beta_j$ 都留在 $(0, 1)$ 内，这样对数是有限的。

**(c)** 训练标签是把证据切在 0，而不是把后验切在 1/2。切在 0 是等先验下的决策：它最小化的是 $\rho_0 + \rho_1$，而不是整体的标签错误率，并且让 $\rho_0$ 和 $\rho_1$ 保持接近；基础比率（base rate）由分类器自己去学。后验在每个样本的证据上都加了 $\log(\pi / (1 - \pi)) \approx -1.6$，于是边界附近的样本都归到 0，$`\rho_1`$ 变大，Part 2 里的切点又会往上移。权重让标签接近五五开的样本比标签明确的样本分量更小，又不必把它丢掉。

```python
def item_evidence(labels: pd.DataFrame, annotators: pd.DataFrame) -> pd.Series:
    """labels: columns item_id, annotator_id, label. annotators: indexed by annotator_id, columns
    sensitivity and specificity, each in (0, 1). Returns the evidence of every item, indexed by item_id."""
    # a label 1 has prob alpha under y = 1 and 1 - beta under y = 0, a label 0 has 1 - alpha and beta,
    # so its log likelihood ratio is log(alpha / (1 - beta)) or log((1 - alpha) / beta), and the labels add up
    alpha = labels["annotator_id"].map(annotators["sensitivity"])  # (A,) => (L,)
    beta = labels["annotator_id"].map(annotators["specificity"])  # (L,)
    log_lr = np.where(labels["label"] == 1, np.log(alpha / (1 - beta)), np.log((1 - alpha) / beta))  # (L,)
    return pd.Series(log_lr, index=labels.index).groupby(labels["item_id"]).sum()  # (L,) => (n,)


def dawid_skene(labels: pd.DataFrame, n_iter: int = 200, tol: float = 1e-4
                ) -> tuple[pd.DataFrame, pd.DataFrame, float]:
    """labels: columns item_id, annotator_id, label. Returns (items, annotators, prior): items indexed by
    item_id with columns evidence and posterior, annotators indexed by annotator_id with columns
    sensitivity and specificity, prior the estimate of P(y = 1)."""
    # m-step: alpha_j = sum p_i * label / sum p_i and beta_j = sum (1 - p_i) * (1 - label) / sum (1 - p_i)
    # over the rows of j, with p_i = P(y_i = 1 | labels of i), and prior = mean of p_i
    # e-step: log(p_i / (1 - p_i)) = log(prior / (1 - prior)) + evidence_i
    posterior = labels.groupby("item_id")["label"].mean()  # (n,), we start from the soft majority vote
    for _ in range(n_iter):
        # m-step, the expected confusion counts of every annotator
        p = labels["item_id"].map(posterior)  # (n,) => (L,)
        rows = labels.assign(p=p, q=1 - p, tp=p * labels["label"], tn=(1 - p) * (1 - labels["label"]))  # (L, 7)
        sums = rows.groupby("annotator_id")[["p", "q", "tp", "tn"]].sum()  # (A, 4)
        annotators = pd.DataFrame({"sensitivity": (sums["tp"] + 1) / (sums["p"] + 2),   # warning: add-one, or a lazy
                                   "specificity": (sums["tn"] + 1) / (sums["q"] + 2)})  # annotator gives log(0)
        prior = posterior.mean()
        # e-step
        evidence = item_evidence(labels, annotators)  # (n,)
        new_posterior = 1 / (1 + np.exp(-(evidence + np.log(prior / (1 - prior)))))  # (n,)
        change = np.max(np.abs(new_posterior - posterior))
        posterior = new_posterior
        if change < tol:
            break
    return pd.DataFrame({"evidence": evidence, "posterior": posterior}), annotators, prior  # (n, 2), (A, 2)


def ds_training_set(labels: pd.DataFrame) -> pd.DataFrame:
    """Returns one row per item, columns item_id, label = 1 if evidence > 0 else 0, and
    weight = |tanh(evidence / 2)|, sorted by item_id."""
    # we cut the evidence at 0, not the posterior at 0.5: the classifier learns the base rate itself,
    # and the cut at 0 keeps the two flip rates small together rather than the overall label error
    # |tanh(e / 2)| = |2 * sigmoid(e) - 1| is 0 for an item its labels leave at even odds, near 1 for a clear one
    items, _, _ = dawid_skene(labels)
    evidence = items["evidence"]  # (n,)
    return pd.DataFrame({"item_id": evidence.index, "label": (evidence > 0).astype(int).to_numpy(),
                         "weight": np.abs(np.tanh(evidence / 2)).to_numpy()})  # (n, 3)
```

`seed=0` 时，EM 把先验估计为 0.172（训练集的真实比例是 0.159）。两个偷懒的标注者得到的灵敏度是 0.04，特异度约 0.96；三个随机标注者的两项都约为 0.5。所以这五个标注者的 $\alpha + \beta - 1$ 都接近 0，不需要对任何分数设切点，它们就自动失去了作用。在同一个测试集上：

| 训练集 | 行数 | 准确率 | 精确率 | 召回率 | F1 | AUROC | $\rho_0$ | $\rho_1$ | 切点 $c$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 清洗后（Part 2） | 1822 | 0.932 | 0.948 | 0.642 | 0.766 | 0.981 | 0.03 | 0.10 | 0.54 |
| `ds_training_set` | 2000 | 0.942 | 0.907 | 0.735 | 0.812 | 0.981 | 0.10 | 0.10 | 0.50 |
| 后验 > 0.5 | 2000 | 0.920 | 0.969 | 0.552 | 0.704 | 0.981 | 0.03 | 0.20 | 0.61 |

EM 训练集保留了全部 2000 个样本，F1 达到 0.81；去掉权重是 0.78，直接用训练样本的真实类别是 0.82。在下面检查的每个种子上，排序都一样：原始行 < 多数投票 < 清洗后 < EM。

### 追问

- 如果有少量专家标注的样本，就用专家标签代替 Part 1 里的同伴多数；EM 也从这些样本出发，把它们的 $p_i$ 固定为 0 或 1。
- 如果标注者给的是置信分而不是硬标签，可以算每个标注者相对同伴多数的 AUROC，用来区分校准有偏差的标注者（排序对、切点错：给它重新设阈值）和随机的标注者（AUROC 接近 1/2：丢掉它）。
- 样本只有寥寥几个时，EM 可能塌缩到一个类别，先验跑到 0 或 1，示例上就是这样。从多数投票出发，并检查先验是否合理。
- 同伴一致率和 EM 都假设错误相互独立。两个互相抄的标注者会互相印证；两两一致率矩阵，或者每对标注者的 Cohen's kappa，可以把它们找出来。
- 模型的单币（one-coin）版本令 $\alpha_j = \beta_j = r_j$，在加权投票里给每个标注者的权重是 $\log(r_j / (1 - r_j))$。这里需要双币（two-coin）版本，因为中等标注者漏掉 1 的频率远高于漏掉 0 的频率。

<details>
<summary>检查（可运行）</summary>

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
