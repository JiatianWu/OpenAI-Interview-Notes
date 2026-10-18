# Noisy Annotators

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| ML coding · Python | ★★★★☆ | Medium | MLE · RS · RE | label-noise, evaluation, f1, auroc, numpy | 4 parts |
<!-- meta:end -->

## Problem

Every item of this binary classification problem has a true class in `{0, 1}`. `X_train` is a float
array of shape `(2000, 30)` whose rows are the training items; their true classes are not given.
Instead, $A = 6$ annotators scored them: `scores` is a float array of shape `(2000, 6)`, and
`scores[i, j]` is annotator `j`'s confidence that item `i` is in class 1, a number in $[0, 1]$ recorded
in steps of 0.1, or `nan` if annotator `j` did not score item `i`. Every item has at least one score. A
subset of the training items, the *gold items*, has trusted labels: `gold_idx`, of shape `(300,)`, holds
their row indices and `y_gold` their true classes, and every annotator scored every gold item. `X_test`
and `y_test`, of shapes `(1000, 30)` and `(1000,)`, are a held-out test set with its true classes. A
minority of the annotators are unreliable: some score close to randomly, and some lean systematically
towards one class.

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

The *hard label* of a score $s$ at a *threshold* $t$ is 1 if $s \ge t$ and 0 otherwise; the threshold is
0.5 unless a part says otherwise. Compared with the true classes of $n$ items, hard labels give *true
positives* (TP: class 1, label 1), *false positives* (FP: class 0, label 1) and *false negatives* (FN:
class 1, label 0). The *precision* is TP / (TP + FP), the *recall* is TP / (TP + FN), and the *F1 score*
is their harmonic mean:

```math
F_1 = \frac{2 \cdot \mathrm{precision} \cdot \mathrm{recall}}{\mathrm{precision} + \mathrm{recall}} = \frac{2\,\mathrm{TP}}{2\,\mathrm{TP} + \mathrm{FP} + \mathrm{FN}} .
```

Use the right-hand side. It is undefined only when TP = FP = FN = 0 (no item of class 1 and no label 1);
return `nan` then.

The *AUROC* (area under the receiver operating characteristic curve) of scores $s_0, \dots, s_{n-1}$
against true classes $y_0, \dots, y_{n-1}$, with $P$ items of class 1 (the *positives*) and $N$ items of
class 0 (the *negatives*), is the fraction of (positive, negative) pairs in which the positive has the
higher score, a tie counting one half:

```math
\mathrm{AUROC} = \frac{1}{P N} \sum_{i \,:\, y_i = 1} \; \sum_{k \,:\, y_k = 0} \Bigl( \mathbb{1}[s_i > s_k] + \tfrac{1}{2} \, \mathbb{1}[s_i = s_k] \Bigr) .
```

It equals the area under the curve of the true-positive rate TP / $P$ against the false-positive rate
FP / $N$, traced as the threshold falls from above the largest score to the smallest. It is undefined
when $P = 0$ or $N = 0$; return `nan` then.

The examples use this matrix of 12 items and 4 annotators, where `-` is `nan`; items 0 to 7 are the gold
items, with their true classes in the last column.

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

### Part 1 — Evaluating each annotator on the gold items

**(a)** Implement the F1 score of the hard labels at a threshold.

**(b)** Implement the AUROC by its definition, comparing every positive with every negative.

**(c)** Compute the same AUROC in $O(n \log n)$ time from ranks. The *rank* of a score is its position,
from 1 to $n$, when the $n$ scores are sorted in increasing order; tied scores all get the mean of the
positions they occupy.

**(d)** Find the threshold that maximises an annotator's F1 score on the gold items: try every distinct
value of its scores as the threshold and keep the best one, the smallest on a tie.

Then say what an annotator's pair (F1 at 0.5, AUROC) tells about it, and when its labels should be
dropped rather than given another threshold.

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

On the gold items of the example:

| Annotator | F1 at 0.5 | AUROC | `best_threshold` | F1 at that threshold |
| --- | --- | --- | --- | --- |
| 0 | 8/9 ≈ 0.889 | 15.5/16 ≈ 0.969 | 0.6 | 8/9 ≈ 0.889 |
| 1 | 6/8 = 0.75 | 15/16 ≈ 0.938 | 0.4 | 8/9 ≈ 0.889 |
| 2 | 4/7 ≈ 0.571 | 8/16 = 0.5 | 0.0 | 8/12 ≈ 0.667 |
| 3 | 0 | 16/16 = 1 | 0.2 | 1 |

For annotator 0, the hard labels at 0.5 are `[1, 1, 1, 1, 1, 0, 0, 0]`, so TP = 4, FP = 1, FN = 0 and
F1 = 8/9. In the AUROC, the positive scored 0.6 ties with the negative scored 0.6 and beats the other
three negatives, and the other three positives beat all four negatives: (4 + 4 + 4 + 3.5) / 16. Sorted,
the eight scores 0.1, 0.2, 0.3, 0.6, 0.6, 0.7, 0.8, 0.9 have ranks 1, 2, 3, 4.5, 4.5, 6, 7, 8, and the
positives hold ranks 8, 7, 6 and 4.5.

### Part 2 — Aggregating votes and scoring annotators without gold labels

**(a)** Implement weighted voting. Every annotator `j` that scored item `i` votes for its hard label at
its own threshold `thresholds[j]`, with weight `weights[j]` (1 for every annotator when `weights` is
`None`). The item gets label 1 if the total weight voting 1 is strictly larger than the total weight
voting 0, and label 0 otherwise, so a tie goes to 0. An item whose voters have total weight 0 has no
label.

**(b)** Score the annotators without the gold labels. The *peer reference* of annotator `j` is the
unweighted `aggregate_labels` of the other columns, each at its own threshold. The *peer AUROC* of `j`
is the AUROC of `j`'s scores against its peer reference, over the items that `j` scored and that have a
peer reference.

**(c)** Flag annotator `j` when `metric[j]` is more than one standard deviation below the mean of the
`A` values of `metric` (the population standard deviation, as `np.std` computes it).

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

With every threshold at 0.5, `aggregate_labels` on the example returns
`[1, 1, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0]`; items 3, 4, 9, 10 and 11 are ties. `peer_auroc` returns
approximately `[1.0, 0.70, 0.58, 0.83]`, and `flag_annotators` flags only annotator 2, both on these
values and on the gold AUROCs of Part 1.

### Part 3 — Filter, re-threshold and retrain

Implement `select_annotators`: flag annotators with `flag_annotators` applied to their AUROCs on the gold
items; give every annotator that is not flagged the threshold of Part 1(d) on the gold items, and a
flagged one the threshold 0.5. Then drop the flagged columns, aggregate the remaining ones at their
thresholds and discard the items left without a label. Train
`sklearn.linear_model.LogisticRegression(max_iter=2000)` on the remaining `(X_train, label)` pairs and
evaluate it on the test set with three numbers: the accuracy and the F1 score of the hard labels
`predict_proba(X_test)[:, 1] >= 0.5`, and the AUROC of `predict_proba(X_test)[:, 1]`. Compare with a
baseline trained the same way on the labels that `aggregate_labels` gives with all six annotators at
threshold 0.5.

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

On the example, `select_annotators` flags `[False, False, True, False]` and returns the thresholds
`[0.6, 0.4, 0.5, 0.2]`. Aggregating columns 0, 1 and 3 at their thresholds labels items 0 to 3 and 9
with 1 and items 4 to 7, 10 and 11 with 0: items 2 and 3 now agree with their gold labels, and item 8,
scored only by annotator 2, has no label.

### Part 4 — Weighted voting without dropping samples

Dropping a column also drops every item that only the dropped annotators scored. Instead, keep all six
columns at the thresholds of Part 3 and weight the votes. Assume that the hard label of annotator `j`
equals the true class with probability $r_j$, independently of the other annotators, and that both
classes are equally likely. Derive the weights $w_j$ for which `aggregate_labels(scores, thresholds, w)`
returns the more likely class of every item given its votes, and implement them, with weight 0 for an
annotator whose $r_j \le 0.5$. Estimate $r_j$ on the gold items with add-one smoothing,
$r_j = (c_j + 1) / (g + 2)$, where $c_j$ is the number of gold items on which the hard label of `j`
equals the gold label and $g$ is the number of gold items. Train and evaluate as in Part 3, and compare
the two pipelines: the test metrics and the number of labelled training items.

```py
def reliability_weights(r: np.ndarray) -> np.ndarray:
    """r: (A,), each in (0, 1). Returns the weights, shape (A,), each >= 0 and 0 where r <= 0.5."""
```

On the example, $r = (0.8, 0.8, 0.6, 0.9)$ and `reliability_weights` returns approximately
`[1.39, 1.39, 0.41, 2.20]`. Aggregating all four columns with these weights gives
`[1, 1, 1, 1, 0, 0, 0, 0, 1, 1, 0, 1]`: item 8 keeps a label, and item 11, where annotator 0 votes 0
and annotator 3 votes 1, now goes to annotator 3 instead of being a tie.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Two points worth confirming with the interviewer: whether F1 and AUROC are wanted for each annotator
against the gold labels, for the final classifier, or both (both here, in Part 1 and Part 3); and what
to return when a metric is undefined (`nan` here, while scikit-learn's `f1_score` returns 0 with a
warning and `roc_auc_score` raises an error).

### Part 1

**(a)** F1 needs three cells of the confusion matrix. The form $`2\,\mathrm{TP} / (2\,\mathrm{TP} + \mathrm{FP} + \mathrm{FN})`$
stays defined when nothing is labelled 1, where the precision would be 0/0, and gives 0 to an annotator
that never says 1 on gold items that contain positives.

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

**(b)** Broadcasting a column of the $P$ positive scores against a row of the $N$ negative scores builds
the whole table of comparisons at once, in $O(PN)$ time and memory.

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

**(c)** Sorting once replaces the table: the sum of the ranks of the positives already counts, for every
positive, the negatives below it. The result is the Mann–Whitney $U$ statistic divided by $PN$, and
`np.unique` sorts the scores and groups the ties in one call.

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

**(d)** Between two consecutive distinct scores the hard labels, hence the F1 score, do not change, so
the distinct scores are the only thresholds worth trying: $O(un)$ for $u$ distinct values, at most 11
here.

```python
def best_threshold(y_true: np.ndarray, score: np.ndarray) -> float:
    """Returns the t among the distinct values of score that maximises f1_at_threshold(y_true, score, t),
    the smallest such t on a tie."""
    # we try every distinct score, since between two of them the hard labels do not change
    candidates = np.unique(score)  # (u,), increasing
    f1 = np.array([f1_at_threshold(y_true, score, t) for t in candidates])  # (u,), never nan: each t labels an item 1
    return candidates[np.argmax(f1)]  # argmax keeps the first maximum, the smallest threshold
```

**Reading the pair.** AUROC depends only on the order of the scores, F1 only on the side of the
threshold each score falls.

- *AUROC near 0.5*: the scores do not order the items by class, which is what an annotator labelling at
  random produces, and no threshold repairs that. Drop its labels, or give them a weight near 0 (Part 4).
  F1 alone does not reveal it: labelling every item 1 gives F1 = $2P / (2P + N)$, 2/3 on balanced
  classes, which is what `best_threshold` finds for annotator 2 of the example (threshold 0.0).
- *High AUROC, low F1*: the order is right and only the cut is wrong; the threshold is miscalibrated for
  an annotator that uses the scale differently. Annotator 3 of the example has AUROC 1 and F1 0 at 0.5,
  and F1 1 at 0.2. Re-threshold it on the gold items rather than drop it: it is one of the best rankers.
- *Both high*: keep the annotator as it is.

At `seed=0` the gold AUROCs are approximately `[1.00, 0.99, 0.97, 0.95, 0.56, 0.99]` and the F1 scores
at 0.5 `[0.96, 0.97, 0.92, 0.90, 0.58, 0.49]`: annotator 4 labels at random most of the time, and
annotator 5 ranks as well as the best annotators but rarely reaches 0.5. `best_threshold` moves it to
0.1.

### Part 2

**(a)** Each vote is a product of masks: the annotator scored the item, and its score is on the chosen
side of its threshold.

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

**(b)** The reference of annotator `j` leaves out `j`'s own vote. Comparing with the peers measures
agreement rather than correctness, but it needs no gold labels and uses all 2000 items instead of 300.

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

At `seed=0` the peer AUROCs are approximately `[0.84, 0.87, 0.84, 0.84, 0.55, 0.93]`. The good
annotators score lower than on the gold items because the reference itself is noisy, but annotator 4
stands out just as clearly, and annotator 5 is not penalised: its peers' votes are compared with the
order of its scores, not with its hard labels.

**(c)** The cut is relative to the pool, so it needs no constant. AUROC has the chance level 0.5 whatever
the class balance, so a fixed floor such as 0.6 would also be defensible.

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

At `seed=0` the baseline reaches accuracy 0.892, F1 0.880 and AUROC 0.966 on the test set. Selecting on
the gold items drops annotator 4 and moves annotator 5 to the threshold 0.1; the classifier trained on
the 1895 items that keep a label reaches 0.905, 0.904 and 0.968. Flagging on F1 instead would drop
annotator 5. On every seed checked below, filtering raises accuracy and F1, while the AUROC moves by less
than 0.01.

The AUROC barely moves, as expected when the annotators' errors depend only on the true class. With
$\rho_0 = P(\tilde y = 1 \mid y = 0)$ and $\rho_1 = P(\tilde y = 0 \mid y = 1)$ for the aggregated label
$\tilde y$, we get $`P(\tilde y = 1 \mid x) = (1 - \rho_1) P(y = 1 \mid x) + \rho_0 P(y = 0 \mid x) = \rho_0 + (1 - \rho_0 - \rho_1) P(y = 1 \mid x)`$,
an increasing function of $P(y = 1 \mid x)$ whenever $\rho_0 + \rho_1 < 1$. Noisy labels of this kind
keep the order of the items and move the threshold. Here the baseline labels lean towards 0 (about 43%
of them are 1 at `seed=0`, against 50% of the true classes) because of annotator 5 and of the ties, so the
baseline classifier ranks the test items almost as well and loses accuracy and F1 at the cut 0.5: the
pattern of Part 1, now on the classifier.

### Part 4

For an item with voters $V$ and hard votes $v_j$, a vote for 1 has probability $r_j$ under the true class
1 and $1 - r_j$ under the true class 0, and a vote for 0 the reverse. The votes are independent, so

$$\log \frac{P(\mathrm{votes} \mid y = 1)}{P(\mathrm{votes} \mid y = 0)} = \sum\_{j \in V,\ v_j = 1} \log \frac{r_j}{1 - r_j} - \sum\_{j \in V,\ v_j = 0} \log \frac{r_j}{1 - r_j} .$$

With equal priors, class 1 is the more likely one exactly when this is positive, which is the weighted
vote of `aggregate_labels` with $w_j = \log(r_j / (1 - r_j))$, the log-odds that annotator `j` is right.
It is a single step of the Dawid–Skene idea, with one accuracy per annotator instead of a confusion
matrix, and the gold items to estimate it.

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

At `seed=0` the weights are approximately `[3.10, 3.28, 2.36, 2.13, 0.23, 3.02]`. Annotator 4 labels
only 56% of the gold items correctly at 0.5, so its vote barely counts, yet it still labels the 105
items that nobody else scored. All 2000 items keep a label, and the classifier reaches 0.913, 0.912 and
0.967. On every seed checked below, weighting stays within 0.01 of filtering in accuracy: it needs no
hand-set cut and keeps every item, but the items it rescues carry the label of an annotator that is
right only a little more than half the time, so it does not do clearly better.

### Follow-ups

- An AUROC well below 0.5 means an annotator that ranks consistently backwards: flip its scores to
  $1 - s$ (the AUROC becomes $1 - \mathrm{AUROC}$) instead of dropping it. Without the clip at 0, the
  weight of Part 4 turns negative and makes the same flip.
- At 0.5, annotator 5 is almost never wrong on class 0 and often wrong on class 1. Dawid–Skene EM with a
  2 × 2 confusion matrix per annotator, started from the gold items, models such one-sided errors
  instead of a single $r_j$.
- The sum of signed weights is the posterior log-odds of class 1, once $\log(\pi / (1 - \pi))$ is added
  for a prior $\pi = P(y = 1)$ other than 1/2. Its sigmoid can serve as a soft label or a sample weight,
  so that a lone vote from a weak annotator counts less than a unanimous one.
- Peer scores assume independent errors: two annotators who share a bias confirm each other. A matrix of
  pairwise agreement, or Cohen's kappa for each pair, exposes such correlated annotators; the gold items
  are immune to it.
- For continuous scores, `best_threshold` becomes $O(n \log n)$: sort the scores in decreasing order
  and sweep, keeping running counts of TP and FP.

<details>
<summary>Checks (runnable)</summary>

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
