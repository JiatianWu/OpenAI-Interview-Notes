# Noisy Annotators

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| ML data analysis · pandas | ★★★★☆ | Medium | MLE · RS · RE | label-noise, pandas, groupby, dawid-skene, f1, auroc | 3 parts / 60 min | Phone screen · Onsite |
<!-- meta:end -->

## Problem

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

### Part 1 — Explore the labels and score every annotator without gold labels

**(a)** Summarise every annotator: the number of labels it gave and the fraction of them that are 1.

**(b)** Score every annotator by its agreement with its peers. For a row (item $i$, annotator $j$,
label $l$), the *peers* are the other labels of item $i$, and the *peer majority* is 1 if more than
half of them are 1, 0 if fewer than half are; a row whose peers tie, or that has no peer, is left out.
The *agreement* of $j$ is the fraction of its remaining rows on which $l$ equals the peer majority. The
*balanced agreement* is the mean of two such fractions, one over the rows whose peer majority is 0 and
one over those whose peer majority is 1; it is `nan` when one of the two is empty.

```py
def annotator_summary(labels: pd.DataFrame) -> pd.DataFrame:
    """labels: columns item_id, annotator_id, label. Returns one row per annotator, indexed by
    annotator_id in sorted order, with columns n_labels and pos_rate (the fraction of its labels that are 1)."""

def peer_agreement(labels: pd.DataFrame) -> pd.DataFrame:
    """labels: columns item_id, annotator_id, label. Returns one row per annotator, indexed by
    annotator_id in sorted order, with columns n_compared, agreement and balanced_agreement, nan where
    undefined."""
```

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

### Part 2 — Clean the training set and compare with the baseline

**(a)** Implement the majority vote: one row per item, label 1 if more than half of the item's labels
are 1 and 0 if fewer than half are; an item whose labels tie is dropped.

**(b)** Implement the cleaning: drop every annotator whose balanced agreement is below `min_balanced`
(or `nan`), then take the majority vote of the remaining labels.

**(c)** The *baseline* passes `labels` itself to `train_and_eval`, one training row per label. Compare
it with the majority vote of all annotators and with the cleaned training set on the test set. Choose
the metric to report, say why, and say how many training items each set keeps.

```py
def majority_vote(labels: pd.DataFrame) -> pd.DataFrame:
    """labels: columns item_id, annotator_id, label. Returns one row per item that has a strict
    majority, columns item_id and label, sorted by item_id."""

def clean_labels(labels: pd.DataFrame, min_balanced: float = 0.6) -> pd.DataFrame:
    """Drops every annotator whose balanced_agreement is below min_balanced or nan, then returns the
    majority_vote of the remaining labels."""
```

On the example, `majority_vote` labels items 0 to 5 with `[1, 0, 1, 0, 0, 0]`; item 4 gets 0 from the
labels 1, 0, 0. `clean_labels` drops `d`, whose balanced agreement is 1/2, and returns items 0, 1, 2, 3
and 5 with `[1, 0, 1, 0, 0]`: item 4 is left with `b` (1) and `c` (0), a tie, and is dropped.

### Part 3 — Estimate every annotator's confusion matrix with EM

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

On the example, with $(\alpha, \beta)$ = (0.9, 0.9) for `a` and `b`, (0.6, 0.8) for `c` and
(0.05, 0.95) for `d`, item 4 has the evidence $\log(0.9 / 0.1) + \log(0.4 / 0.8) + \log(0.95 / 0.95)
= \log 9 - \log 2 \approx 1.50$: `b`'s 1 outweighs `c`'s 0, and `d`'s 0 counts for nothing. The six
items get the evidence $2\log 9 + \log 3$, $\log 3 - 2\log 9$, $2\log 9$, $-\log 9 - \log 2$,
$\log 9 - \log 2$ and $-2\log 9$, hence the labels `[1, 0, 1, 0, 1, 0]`.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Two points worth confirming with the interviewer: which metric decides (F1 on class 1 here, see Part 2),
and how much data may be dropped; Part 2 keeps about 91% of the items, Part 3 all of them.

### Part 1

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

At `seed=0`, the 8035 labels split into 3 to 5 per item. The three random annotators have `pos_rate`
≈ 0.5 and the two lazy ones ≈ 0.03, against about 0.2 for the others, so the summary alone already
singles them out. On plain agreement, the lazy annotators `a07` and `a11` score 0.81 and 0.85, inside the
range of the mid annotators (0.78 to 0.85) and close to the good ones (0.83 to 0.88); on balanced
agreement, the five bad annotators lie between 0.49 and 0.54 and all the others above 0.65.

### Part 2

**`majority_vote`** looks at `frac_ones`, the mean of an item's 0/1 labels: above 1/2 is a strict majority of 1s,
below 1/2 one of 0s, and exactly 1/2, an even number of labels split evenly, is a tie, so the item is dropped.

**`clean_labels`** keeps the annotators whose balanced agreement is at least `min_balanced` and takes the majority
vote of their labels. Since `nan >= min_balanced` is False, an annotator that was never compared is dropped too.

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

**Which metric.** About 17% of the test items are 1, so predicting 0 everywhere already has accuracy
0.83: accuracy hides how many 1s are found. F1 on class 1, 2 TP / (2 TP + FP + FN), has no term for the true
negatives, so the many easy negatives do not move it, and precision and recall show which side a change helps.
AUROC does not depend on the cut, and the cut is what this label noise moves, so the AUROC barely changes (see the
table).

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

### Part 3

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

### Follow-ups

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

<details>
<summary>Checks (runnable)</summary>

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
