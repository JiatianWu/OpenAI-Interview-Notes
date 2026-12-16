# Ranking Annotators by Label Quality

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| ML data analysis · pandas | ★☆☆☆☆ | Medium | MLE · RE | pandas, data-cleaning, groupby, label-noise, ranking | 2 parts | Onsite |
<!-- meta:end -->

## Problem

Annotators tag items with short text labels from a fixed set of classes, and some of them may get many
items wrong. The submissions come as a pandas DataFrame `submissions`, one row per submission, with the
columns `item_id` (int), `annotator_id` (str), `label` (a string, or missing as `None` or `NaN`) and
`submitted_at` (a timestamp). The labels are messy: stray whitespace, mixed letter case, blank or missing
values, and an annotator may submit several times for the same item. An *answer* is what one annotator
finally says about one item. Rank the annotators so that the one most likely to mislabel comes first:
in Part 1 against trusted labels that some items have, in Part 2 without any.

### Part 1 — Clean the labels, then rank against trusted labels

Implement `clean_submissions(submissions)`:

- For every pair `(item_id, annotator_id)` only the latest submission counts: the one with the largest
  `submitted_at`, and of several with the same `submitted_at`, the one further down the table. A later
  submission replaces an earlier one even when its label is blank.
- Its label is *normalised*: whitespace at both ends removed, letters lowercased, and every run of
  whitespace inside replaced by one space.
- A pair whose normalised label is missing or empty has no answer and is dropped.
- The result has one row per answer, the columns `item_id`, `annotator_id` and `label`, sorted by
  `item_id`, then `annotator_id`, with the index `0, 1, 2, ...`.

Then implement `rank_against_gold(clean, gold)`, where `gold` is a Series of trusted, already normalised
labels indexed by `item_id`, for some of the items:

- An answer on an item with a gold label is *compared*, and it is a *mismatch* when its label differs
  from the gold label.
- Every annotator with at least one compared answer gets a row with `annotator_id`, `n_compared`,
  `n_mismatch`, `mismatch_rate = n_mismatch / n_compared` and `score = (n_mismatch + 1) / (n_compared + 2)`,
  the mismatch rate pulled towards 1/2 when there are few compared answers.
- Order the rows by `score`, largest first; break ties by the larger `n_compared`, then by `annotator_id` in
  ascending order, and number them `0, 1, 2, ...`. Annotators with no compared answer get no row, which may
  leave an empty result that still has the five columns.

```py
def clean_submissions(submissions: pd.DataFrame) -> pd.DataFrame:
    """submissions: columns item_id, annotator_id, label (a string or missing) and submitted_at. Keeps the
    latest submission of every (item_id, annotator_id) pair, the row further down on equal submitted_at;
    strips, lowercases and collapses the whitespace of its label, and drops the pair if that label is
    missing or empty. Returns columns item_id, annotator_id, label, sorted by item_id, then annotator_id."""

def rank_against_gold(clean: pd.DataFrame, gold: pd.Series) -> pd.DataFrame:
    """clean: answers as returned by clean_submissions. gold: trusted labels indexed by item_id. Returns
    one row per annotator with an answer on a gold item: annotator_id, n_compared, n_mismatch,
    mismatch_rate and score = (n_mismatch + 1) / (n_compared + 2), ordered by score and n_compared, both
    descending, then by annotator_id ascending."""
```

The examples use these 25 submissions of four annotators on six items, shown wide. A cell with two
submissions lists them in time order, so the second one has the later `submitted_at`; an empty cell means
no submission. `gold` labels items 1 to 4: `pd.Series({1: "cat", 2: "dog", 3: "sea lion", 4: "cat"})`.

```text
item_id   a1            a2                    a3            a4
1         " Cat"        "cat"                 "dog"         "cat", "  "
2         "dog"         "Dog"                 "cat"         None
3         "Sea  Lion"   "sea lion", "dog"     "sea lion"    "CAT"
4         "cat"         "cat "                "dog"
5         "dog"         "dog"                 "cat"         "dog"
6         "sea lion"    "sea lion"            "dog"         "sea lion"
```

`clean_submissions` returns these 21 answers, one row each:

```text
item_id   a1          a2          a3          a4
1         cat         cat         dog         -           # a4's later blank submission withdraws its cat
2         dog         dog         cat         -           # a4's label is missing
3         sea lion    dog         sea lion    cat         # a2's later dog replaces its sea lion
4         cat         cat         dog         -
5         dog         dog         cat         dog
6         sea lion    sea lion    dog         sea lion
```

`rank_against_gold` compares the answers on items 1 to 4 and returns:

| `annotator_id` | `n_compared` | `n_mismatch` | `mismatch_rate` | `score` |
| --- | --- | --- | --- | --- |
| a3 | 4 | 3 | 0.75 | 4/6 ≈ 0.667 |
| a4 | 1 | 1 | 1.0 | 2/3 ≈ 0.667 |
| a2 | 4 | 1 | 0.25 | 2/6 ≈ 0.333 |
| a1 | 4 | 0 | 0.0 | 1/6 ≈ 0.167 |

`a3` and `a4` tie on the score, and `a3` comes first with more compared answers. Sorted by
`mismatch_rate` alone, `a4` would lead on the strength of a single label.

### Part 2 — Rank without trusted labels

With no gold label, every answer is compared with the answers of the other annotators on the same item,
its *peers*. Implement `rank_against_peers(clean)`:

- The *peer label* of an answer is the label that occurs most often among its peers, if the answer has
  at least two peers and no other label occurs as often among them. An answer without a peer label is not
  compared.
- A compared answer is a mismatch when its label differs from its peer label.
- The result has the columns, the score and the order of Part 1, computed over the compared answers.

```py
def rank_against_peers(clean: pd.DataFrame) -> pd.DataFrame:
    """clean: answers as returned by clean_submissions. Compares every answer with the most common label
    among the other answers on its item, when there are at least two of them and that label is unique.
    Returns the columns and order of rank_against_gold, over the compared answers."""
```

On the 21 answers of Part 1: on items 1, 2 and 4, the two peers of `a1` (and of `a2`) disagree with each
other, so only `a3` is compared there, and it mismatches three times. On item 3, the peers of `a2` say
sea lion, sea lion and cat, so its dog is a mismatch, and the peers of `a4` say sea lion, dog and sea
lion, so its cat is one too; the peers of `a1` say dog, sea lion and cat, a three-way tie, so `a1` is not
compared there. On items 5 and 6, which have four answers each, every answer has the majority label of
the three others as its peer label, and only `a3` mismatches.

| `annotator_id` | `n_compared` | `n_mismatch` | `mismatch_rate` | `score` |
| --- | --- | --- | --- | --- |
| a3 | 5 | 5 | 1.0 | 6/7 ≈ 0.857 |
| a2 | 3 | 1 | 0.333 | 2/5 = 0.4 |
| a4 | 3 | 1 | 0.333 | 2/5 = 0.4 |
| a1 | 2 | 0 | 0.0 | 1/4 = 0.25 |

`a2` and `a4` tie on both the score and `n_compared`, so `annotator_id` decides.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Two points worth confirming before coding. First, what a blank resubmission means: here the latest
submission wins even when it is blank, so it withdraws the answer. Dropping blank rows first would bring
the earlier answer back instead; on the example, `a4` would then also be compared on item 1, with a
correct cat. Second, how to rank an annotator with few compared answers: here by a smoothed score, not by
the raw mismatch rate, which puts anyone with one wrong label out of one at the top.

### Part 1

**Cleaning**, in this order:

1. Sort by `submitted_at` with a stable sort, which keeps rows with equal times in table order. Then
   `drop_duplicates(keep="last")` keeps, for every pair, the latest submission and, on a tie, the row further down.
2. Normalise the label of that submission: `fillna("")` turns a missing label into an empty string, then `strip`,
   `lower` and `replace(r"\s+", " ")` remove the whitespace at both ends, lowercase the letters and collapse every
   inner run of whitespace.
3. Drop the answers whose label is now `""`, so that a missing label and a blank one fail the same test, and sort
   by `item_id`, then `annotator_id`.

The order matters: dropping blank labels before step 1 would let an earlier answer survive a later blank one, as
`a4`'s cat would on item 1. `fillna("")` also leaves the string methods a column of strings when every label is
missing. With no rows, `fillna` has nothing to turn into a string and the string methods could fail on the column,
so an empty table returns early.

**Score.** Take a uniform prior on the probability $p$ that an answer of the annotator is a mismatch, and treat its
$n$ compared answers as independent. After $k$ mismatches, the posterior density is the likelihood
$p^k (1 - p)^{n - k}$ times the constant prior, normalised: the Beta distribution with parameters $a = k + 1$ and
$b = n - k + 1$, whose density is $p^{a - 1} (1 - p)^{b - 1} / B(a, b)$. Multiplying the density by $p$ raises $a$
by one, so the mean is $B(a + 1, b) / B(a, b)$; with $B(a, b) = \Gamma(a) \Gamma(b) / \Gamma(a + b)$ and
$\Gamma(x + 1) = x \Gamma(x)$ this is

$$\frac{\Gamma(a + 1)\\, \Gamma(a + b)}{\Gamma(a)\\, \Gamma(a + b + 1)} = \frac{a}{a + b} = \frac{k + 1}{n + 2}.$$

One wrong answer out of one scores 2/3 rather than 1, while 30 out of 40 scores 31/42 ≈ 0.738, close to the raw
0.75: the score approaches the raw rate as the evidence grows.

**Counting and ties.** `rank_against_gold` keeps the answers on gold items (`isin(gold.index)`) and flags those
whose label differs from `item_id.map(gold)`. `rank_mismatches`, shared with Part 2, takes the annotator and the
flag of every compared answer, and one `groupby` gives `n_compared` (`size`) and `n_mismatch` (`sum` of the flags).
Sorting by `score`, then `n_compared`, then `annotator_id` settles every tie: since
`n_mismatch = score * (n_compared + 2) - 1`, two rows equal on the first two keys are equal in every number, and
`annotator_id` tells them apart.

**Cost.** The cleaning sorts the submissions once, $O(m \log m)$ for $m$ submissions, and the ranking is one
`groupby`.

```python
import pandas as pd


def clean_submissions(submissions: pd.DataFrame) -> pd.DataFrame:
    """submissions: columns item_id, annotator_id, label (a string or missing) and submitted_at. Keeps the
    latest submission of every (item_id, annotator_id) pair, the row further down on equal submitted_at;
    strips, lowercases and collapses the whitespace of its label, and drops the pair if that label is
    missing or empty. Returns columns item_id, annotator_id, label, sorted by item_id, then annotator_id."""
    if submissions.empty:
        return submissions[["item_id", "annotator_id", "label"]].reset_index(drop=True)
    # the latest submission of every pair wins, even when its label is blank
    latest = (submissions.sort_values("submitted_at", kind="stable")  # warning: stable, equal times keep table order
              .drop_duplicates(["item_id", "annotator_id"], keep="last"))  # (n_pairs, 4)
    # a missing label becomes "", so one test drops missing and blank labels
    label = latest["label"].fillna("").str.strip().str.lower().str.replace(r"\s+", " ", regex=True)  # (n_pairs,)
    answers = latest.assign(label=label)[label != ""]  # (n_answers, 4), warning: only after taking the latest
    return (answers[["item_id", "annotator_id", "label"]].sort_values(["item_id", "annotator_id"])
            .reset_index(drop=True))  # (n_answers, 3)


def rank_mismatches(annotator_id: pd.Series, mismatch: pd.Series) -> pd.DataFrame:
    """One row per annotator of the compared answers, the likeliest mislabeler first."""
    table = (mismatch.groupby(annotator_id).agg(n_compared="size", n_mismatch="sum")
             .rename_axis("annotator_id").reset_index())  # (n_compared_rows,) => (n_annotators, 3)
    table["mismatch_rate"] = table["n_mismatch"] / table["n_compared"]
    # score = the posterior mean of the probability p that an answer of the annotator is a mismatch, for a
    # uniform prior on p and n = n_compared independent answers of which k = n_mismatch are mismatches:
    # the posterior density is prop. to p^k * (1 - p)^(n - k), the Beta(a, b) with a = k + 1, b = n - k + 1
    # with B(a, b) = Gamma(a) * Gamma(b) / Gamma(a + b), its mean is
    #   B(a + 1, b) / B(a, b) = Gamma(a + 1) * Gamma(a + b) / (Gamma(a) * Gamma(a + b + 1))
    #   = a / (a + b)                                    (Gamma(x + 1) = x * Gamma(x))
    #   = (k + 1) / (n + 2): one mismatch out of one scores 2/3, not 1, and the score tends to k / n as n grows
    table["score"] = (table["n_mismatch"] + 1) / (table["n_compared"] + 2)
    # n_mismatch = score * (n_compared + 2) - 1, so score and n_compared fix n_mismatch,
    # and annotator_id settles every remaining tie
    return (table.sort_values(["score", "n_compared", "annotator_id"], ascending=[False, False, True])
            .reset_index(drop=True))  # (n_annotators, 5)


def rank_against_gold(clean: pd.DataFrame, gold: pd.Series) -> pd.DataFrame:
    """clean: answers as returned by clean_submissions. gold: trusted labels indexed by item_id. Returns
    one row per annotator with an answer on a gold item: annotator_id, n_compared, n_mismatch,
    mismatch_rate and score = (n_mismatch + 1) / (n_compared + 2), ordered by score and n_compared, both
    descending, then by annotator_id ascending."""
    compared = clean[clean["item_id"].isin(gold.index)]  # (n_compared_rows, 3)
    mismatch = compared["label"] != compared["item_id"].map(gold)  # (n_compared_rows,)
    return rank_mismatches(compared["annotator_id"], mismatch)
```

### Part 2

**Count per item, not per answer.** `pd.crosstab` gives `counts`, the number of answers with each label on each
item. The peers of an answer are the other answers on its item, so their counts are the item's row minus one at the
answer's own label: `own` marks that label with a single True per row, and `peer_counts` is the item's row, looked
up with `counts.loc`, minus `own`. An empty `clean` returns before this, since `peer_counts.max` fails on an empty
table; `rank_mismatches` still gives the five columns.

**The peer label.** `top` is the largest peer count. The answer is compared when `top` is reached by exactly one
label (`unique_top`) and it has at least 2 peers, the sum of its peer counts; its peer label is then the label at
the `argmax`. On item 3 of the example, whose answers count cat 1, dog 1 and sea lion 2:

```text
answer       peer_counts (cat, dog, sea lion)  top  peer label             mismatch
a1 sea lion  1, 1, 1                           1    none, a three-way tie  not compared
a2 dog       1, 0, 2                           2    sea lion               yes
a3 sea lion  1, 1, 1                           1    none, a three-way tie  not compared
a4 cat       0, 1, 2                           2    sea lion               yes
```

**Why drop the answer's own vote.** Counting it would make the answer agree with every plurality it helps to form:
on an item with the answers dog, dog and cat, each dog would score a match, while its peers, one dog and one cat,
are tied.

**Cost.** The table has one column per class, so this takes $O(N \cdot C)$ time and memory for $N$ answers and $C$
classes; with free-text labels, a merge of the per-item label counts avoids the dense table.

```python
def rank_against_peers(clean: pd.DataFrame) -> pd.DataFrame:
    """clean: answers as returned by clean_submissions. Compares every answer with the most common label
    among the other answers on its item, when there are at least two of them and that label is unique.
    Returns the columns and order of rank_against_gold, over the compared answers."""
    if clean.empty:
        return rank_mismatches(clean["annotator_id"], pd.Series(dtype=bool))
    # the counts of every label on the answer's item, minus its own vote, are the counts among its peers
    counts = pd.crosstab(clean["item_id"], clean["label"])  # (n_items, n_classes)
    classes = counts.columns.to_numpy()  # (n_classes,)
    own = clean["label"].to_numpy()[:, None] == classes  # (n_answers, n_classes), one True per row
    peer_counts = counts.loc[clean["item_id"]].to_numpy() - own  # (n_answers, n_classes), warning: drop the own vote
    top = peer_counts.max(axis=1)  # (n_answers,)
    unique_top = (peer_counts == top[:, None]).sum(axis=1) == 1  # (n_answers,), a tie gives no peer label
    compared = unique_top & (peer_counts.sum(axis=1) >= 2)  # (n_answers,), at least two peers
    peer_label = classes[peer_counts.argmax(axis=1)]  # (n_answers,)
    mismatch = pd.Series(clean["label"].to_numpy() != peer_label, index=clean.index)  # (n_answers,)
    return rank_mismatches(clean["annotator_id"][compared], mismatch[compared])
```

Peers can only measure agreement. On the example, the ranking still puts `a3` first, but an annotator
who is right where most of its peers are wrong gets a mismatch, and a group of annotators who make the
same mistakes confirms each other. That is why Part 1, wherever a few gold labels exist, is the better
measure.

### Follow-ups

- **Binary labels and a rare class.** An annotator who always answers the common class agrees with its
  peers most of the time. [Noisy Annotators](../mle-p1-re-noisy-annotators/README.md) scores agreement per
  class and estimates the confusion matrix of every annotator with Dawid–Skene EM.
- **A prior from the pool.** The uniform prior pulls every score towards 1/2. When typical mismatch rates
  are near 5%, a $\mathrm{Beta}(\alpha, \beta)$ prior fitted to all annotators (empirical Bayes) gives
  $(k + \alpha) / (n + \alpha + \beta)$ and pulls a sparse annotator towards the pool's rate instead.
- **Flag, do not just rank.** The 5% quantile of the posterior,
  `scipy.stats.beta.ppf(0.05, k + 1, n - k + 1)`, is a mismatch rate the annotator exceeds with
  probability 95%. It is 0.22 for one wrong answer out of one, 0.34 for 3 out of 4 and 0.62 for 30 out of
  40; flag an annotator when it passes a threshold.
- **Which classes go wrong.** A confusion table per annotator against the gold labels,
  `pd.crosstab([compared["annotator_id"], compared["item_id"].map(gold)], compared["label"])`, separates
  an annotator who confuses two similar classes from one who answers at random.

<details>
<summary>Checks (runnable)</summary>

```python
from collections import Counter
from fractions import Fraction

import numpy as np
from scipy.stats import beta

# the example: cells in reading order, one second apart, so a later cell is a later submission
grid = {
    1: {"a1": [" Cat"], "a2": ["cat"], "a3": ["dog"], "a4": ["cat", "  "]},
    2: {"a1": ["dog"], "a2": ["Dog"], "a3": ["cat"], "a4": [None]},
    3: {"a1": ["Sea  Lion"], "a2": ["sea lion", "dog"], "a3": ["sea lion"], "a4": ["CAT"]},
    4: {"a1": ["cat"], "a2": ["cat "], "a3": ["dog"]},
    5: {"a1": ["dog"], "a2": ["dog"], "a3": ["cat"], "a4": ["dog"]},
    6: {"a1": ["sea lion"], "a2": ["sea lion"], "a3": ["dog"], "a4": ["sea lion"]},
}
rows = [(item, ann, label) for item, cells in grid.items() for ann, labels in cells.items() for label in labels]
submissions_ex = pd.DataFrame(rows, columns=["item_id", "annotator_id", "label"])
submissions_ex["submitted_at"] = pd.to_datetime(range(len(rows)), unit="s")
gold_ex = pd.Series({1: "cat", 2: "dog", 3: "sea lion", 4: "cat"})

# part 1 on the example
clean_ex = clean_submissions(submissions_ex)
assert len(submissions_ex) == 25 and len(clean_ex) == 21
assert clean_ex.columns.tolist() == ["item_id", "annotator_id", "label"] and clean_ex.index.tolist() == list(range(21))
wide = clean_ex.pivot(index="item_id", columns="annotator_id", values="label").fillna("-")
assert wide.values.tolist() == [["cat", "cat", "dog", "-"], ["dog", "dog", "cat", "-"],
                                ["sea lion", "dog", "sea lion", "cat"], ["cat", "cat", "dog", "-"],
                                ["dog", "dog", "cat", "dog"], ["sea lion", "sea lion", "dog", "sea lion"]]
shuffled = submissions_ex.sample(frac=1, random_state=0)       # distinct times: the table order does not matter
assert clean_submissions(shuffled).equals(clean_ex)
by_gold = rank_against_gold(clean_ex, gold_ex)
assert by_gold.columns.tolist() == ["annotator_id", "n_compared", "n_mismatch", "mismatch_rate", "score"]
assert by_gold[["annotator_id", "n_compared", "n_mismatch"]].values.tolist() == \
       [["a3", 4, 3], ["a4", 1, 1], ["a2", 4, 1], ["a1", 4, 0]]
assert np.allclose(by_gold["mismatch_rate"], [0.75, 1.0, 0.25, 0.0])
assert np.allclose(by_gold["score"], [4 / 6, 2 / 3, 2 / 6, 1 / 6]) and by_gold["score"][0] == by_gold["score"][1]
assert by_gold.sort_values("mismatch_rate", ascending=False)["annotator_id"].iloc[0] == "a4"

# the first point to confirm: dropping blanks before taking the latest brings back a4's cat on item 1
blanks_first = submissions_ex[submissions_ex["label"].fillna("").str.strip() != ""]
with_old_cat = rank_against_gold(clean_submissions(blanks_first), gold_ex).set_index("annotator_id")
assert with_old_cat.loc["a4", "n_compared"] == 2

# part 2 on the example
by_peers = rank_against_peers(clean_ex)
assert by_peers[["annotator_id", "n_compared", "n_mismatch"]].values.tolist() == \
       [["a3", 5, 5], ["a2", 3, 1], ["a4", 3, 1], ["a1", 2, 0]]
assert np.allclose(by_peers["score"], [6 / 7, 2 / 5, 2 / 5, 1 / 4])

# edge cases: equal times keep the lower row, a column of missing labels, empty inputs
same_time = pd.DataFrame({"item_id": [7, 7], "annotator_id": ["a1", "a1"], "label": ["dog", "Cat"],
                          "submitted_at": pd.to_datetime([5, 5], unit="s")})
assert clean_submissions(same_time).values.tolist() == [[7, "a1", "cat"]]
assert clean_submissions(same_time.assign(label=np.nan)).empty
empty = clean_submissions(submissions_ex.iloc[:0])
assert empty.columns.tolist() == ["item_id", "annotator_id", "label"]
for got in (rank_against_gold(empty, gold_ex), rank_against_peers(empty),
            rank_against_gold(clean_ex, gold_ex.iloc[:0])):
    assert got.empty and got.columns.tolist() == by_gold.columns.tolist()

# follow-ups: the 5% posterior quantiles, and the confusion table against the gold labels
assert [round(beta.ppf(0.05, k + 1, n - k + 1), 2) for k, n in [(1, 1), (3, 4), (30, 40)]] == [0.22, 0.34, 0.62]
assert round(31 / 42, 3) == 0.738
compared_ex = clean_ex[clean_ex["item_id"].isin(gold_ex.index)]
confusion = pd.crosstab([compared_ex["annotator_id"], compared_ex["item_id"].map(gold_ex)], compared_ex["label"])
assert confusion.loc[("a3", "cat"), "dog"] == 2 and confusion.loc[("a2", "sea lion"), "dog"] == 1


def clean_loops(submissions):
    # the statement, one submission at a time: the latest by (time, position), then normalise and drop blanks
    latest = {}
    for pos, (item, ann, label, at) in enumerate(submissions[["item_id", "annotator_id", "label", "submitted_at"]]
                                                 .itertuples(index=False)):
        if (item, ann) not in latest or (at, pos) > latest[item, ann][0]:
            latest[item, ann] = ((at, pos), label)
    out = []
    for (item, ann), (_, label) in sorted(latest.items()):
        text = " ".join(label.split()).lower() if isinstance(label, str) else ""
        if text:
            out.append([item, ann, text])
    return out


def rank_loops(pairs):   # pairs: (annotator, is a mismatch) for every compared answer
    tally = {}
    for ann, bad in pairs:
        n, k = tally.get(ann, (0, 0))
        tally[ann] = (n + 1, k + bad)
    order = sorted(tally, key=lambda a: (-Fraction(tally[a][1] + 1, tally[a][0] + 2), -tally[a][0], a))
    return [[a, *tally[a]] for a in order]


def peers_loops(answers):
    pairs = []
    for item, ann, label in answers:
        peers = Counter(l for i, a, l in answers if i == item and a != ann).most_common()
        n_peers = sum(c for _, c in peers)
        if n_peers >= 2 and (len(peers) == 1 or peers[0][1] > peers[1][1]):
            pairs.append((ann, label != peers[0][0]))
    return rank_loops(pairs)


variants = ["cat", " Cat", "CAT ", "dog", "Dog", "dog\t", "sea lion", "Sea  Lion", " sea\tlion", "", "   ", None]
rng = np.random.default_rng(0)
for _ in range(200):
    n_rows = int(rng.integers(0, 30))
    submissions = pd.DataFrame({
        "item_id": rng.integers(0, 6, size=n_rows),
        "annotator_id": rng.choice(["a1", "a2", "a3", "a4", "a5"], size=n_rows),
        "label": [variants[i] for i in rng.integers(0, len(variants), size=n_rows)],
        "submitted_at": pd.to_datetime(rng.integers(0, 8, size=n_rows), unit="s"),   # few times, many ties
    })
    gold = pd.Series({i: str(rng.choice(["cat", "dog", "sea lion"])) for i in range(6) if rng.random() < 0.5},
                     dtype=object)
    answers = clean_loops(submissions)
    clean = clean_submissions(submissions)
    assert clean.values.tolist() == answers
    gold_pairs = [(ann, label != gold[item]) for item, ann, label in answers if item in gold.index]
    for got, want in ((rank_against_gold(clean, gold), rank_loops(gold_pairs)),
                      (rank_against_peers(clean), peers_loops(answers))):
        assert got[["annotator_id", "n_compared", "n_mismatch"]].values.tolist() == want
        assert np.allclose(got["score"], [(k + 1) / (n + 2) for _, n, k in want])
```

</details>

</details>
