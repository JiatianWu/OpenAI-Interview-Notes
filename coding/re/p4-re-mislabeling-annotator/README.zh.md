# 按标注质量给标注者排名

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| ML 数据分析 · pandas | ★☆☆☆☆ | 中等 | MLE · RE | pandas, data-cleaning, groupby, label-noise, ranking | 2 个部分 | 现场面 |
<!-- meta:end -->

## 题目

标注者给样本打上简短的文本标签，标签取自一组固定的类别，其中有些标注者可能标错很多样本。提交记录放在 pandas DataFrame `submissions` 里，每次提交一行，列为 `item_id`（int）、`annotator_id`（str）、`label`（字符串，或者用 `None`、`NaN` 表示的缺失值）和 `submitted_at`（时间戳）。标签很杂乱：有多余的空白，大小写混用，有空白或缺失的值，同一个标注者还可能对同一个样本提交多次。一个*回答*（answer）是某个标注者对某个样本最终给出的标签。请给标注者排名，让最可能标错的标注者排在最前面：Part 1 对照部分样本已有的可信标签，Part 2 不用任何可信标签。

<details>
<summary>English Original</summary>

Annotators tag items with short text labels from a fixed set of classes, and some of them may get many
items wrong. The submissions come as a pandas DataFrame `submissions`, one row per submission, with the
columns `item_id` (int), `annotator_id` (str), `label` (a string, or missing as `None` or `NaN`) and
`submitted_at` (a timestamp). The labels are messy: stray whitespace, mixed letter case, blank or missing
values, and an annotator may submit several times for the same item. An *answer* is what one annotator
finally says about one item. Rank the annotators so that the one most likely to mislabel comes first:
in Part 1 against trusted labels that some items have, in Part 2 without any.

</details>

### Part 1 —— 清洗标签，再对照可信标签排名

实现 `clean_submissions(submissions)`：

- 每一对 `(item_id, annotator_id)` 只有最新的一次提交算数，也就是 `submitted_at` 最大的那次；`submitted_at` 相同的几次里，取表中最靠后的那一行。后来的提交会替换之前的提交，即使它的标签是空白。
- 这次提交的标签要*规范化*（normalise）：去掉首尾空白，字母转成小写，中间每一段连续空白换成一个空格。
- 规范化后标签缺失或为空的那一对没有回答，丢弃。
- 结果每个回答一行，列为 `item_id`、`annotator_id` 和 `label`，先按 `item_id` 再按 `annotator_id` 排序，索引为 `0, 1, 2, ...`。

然后实现 `rank_against_gold(clean, gold)`。`gold` 是一个以 `item_id` 为索引的 Series，存着部分样本的*可信标签*（gold label），这些标签已经规范化：

- 样本有可信标签时，它上面的回答*参与比较*（compared）；回答的标签和可信标签不同时，这个回答是一次*不一致*（mismatch）。
- 至少有一个回答参与比较的标注者各占一行，列为 `annotator_id`、`n_compared`、`n_mismatch`、不一致率 `mismatch_rate = n_mismatch / n_compared` 和得分 `score = (n_mismatch + 1) / (n_compared + 2)`。参与比较的回答少时，得分会把不一致率往 1/2 拉。
- 各行先按得分从高到低排序，再按 `n_compared` 从高到低排序，最后按 `annotator_id` 排序，索引为 `0, 1, 2, ...`。没有回答参与比较的标注者不出现，所以结果可能为空，但仍保留这五列。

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

示例用的是下面这 25 次提交，来自四个标注者、六个样本，按宽表展示。一个格子里有两次提交时，按时间先后列出，第二次的 `submitted_at` 更晚；空格子表示没有提交。`gold` 给出样本 1 到 4 的可信标签：`pd.Series({1: "cat", 2: "dog", 3: "sea lion", 4: "cat"})`。

```text
item_id   a1            a2                    a3            a4
1         " Cat"        "cat"                 "dog"         "cat", "  "
2         "dog"         "Dog"                 "cat"         None
3         "Sea  Lion"   "sea lion", "dog"     "sea lion"    "CAT"
4         "cat"         "cat "                "dog"
5         "dog"         "dog"                 "cat"         "dog"
6         "sea lion"    "sea lion"            "dog"         "sea lion"
```

`clean_submissions` 返回下面这 21 个回答，每个回答一行：

```text
item_id   a1          a2          a3          a4
1         cat         cat         dog         -           # a4 后来的空白提交撤回了它的 cat
2         dog         dog         cat         -           # a4 的标签缺失
3         sea lion    dog         sea lion    cat         # a2 后来的 dog 替换了它的 sea lion
4         cat         cat         dog         -
5         dog         dog         cat         dog
6         sea lion    sea lion    dog         sea lion
```

`rank_against_gold` 比较样本 1 到 4 上的回答，返回：

| `annotator_id` | `n_compared` | `n_mismatch` | `mismatch_rate` | `score` |
| --- | --- | --- | --- | --- |
| a3 | 4 | 3 | 0.75 | 4/6 ≈ 0.667 |
| a4 | 1 | 1 | 1.0 | 2/3 ≈ 0.667 |
| a2 | 4 | 1 | 0.25 | 2/6 ≈ 0.333 |
| a1 | 4 | 0 | 0.0 | 1/6 ≈ 0.167 |

`a3` 和 `a4` 的得分相同，`a3` 参与比较的回答更多，所以排在前面。如果只按不一致率排序，`a4` 会凭一个标签排到第一。

<details>
<summary>English Original</summary>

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

`rank_against_gold` compares the answers on items 1 to 4 and returns the table above. `a3` and `a4` tie
on the score, and `a3` comes first with more compared answers. Sorted by `mismatch_rate` alone, `a4`
would lead on the strength of a single label.

</details>

### Part 2 —— 没有可信标签时排名

没有可信标签时，每个回答都和同一样本上其他标注者的回答比较，这些回答是它的*同伴*（peer）。实现 `rank_against_peers(clean)`：

- 一个回答的*同伴标签*（peer label）是在它的同伴中出现次数最多的标签，前提是这个回答至少有两个同伴，而且没有别的标签在同伴中出现得一样多。没有同伴标签的回答不参与比较。
- 参与比较的回答，标签和同伴标签不同时，算一次不一致。
- 结果的列、得分和排序规则都和 Part 1 相同，只是统计的是这里参与比较的回答。

```py
def rank_against_peers(clean: pd.DataFrame) -> pd.DataFrame:
    """clean: answers as returned by clean_submissions. Compares every answer with the most common label
    among the other answers on its item, when there are at least two of them and that label is unique.
    Returns the columns and order of rank_against_gold, over the compared answers."""
```

在 Part 1 的 21 个回答上：样本 1、2、4 上，`a1` 的两个同伴彼此不一致（`a2` 也一样），所以那里只有 `a3` 参与比较，它三次都不一致。样本 3 上，`a2` 的同伴给出 sea lion、sea lion 和 cat，所以它的 dog 是一次不一致；`a4` 的同伴给出 sea lion、dog 和 sea lion，所以它的 cat 也是一次不一致；`a1` 的同伴给出 dog、sea lion 和 cat，三者打平，所以 `a1` 在这里不参与比较。样本 5 和 6 各有四个回答，那里每个回答的同伴标签都是另外三个回答中的多数标签，只有 `a3` 不一致。

| `annotator_id` | `n_compared` | `n_mismatch` | `mismatch_rate` | `score` |
| --- | --- | --- | --- | --- |
| a3 | 5 | 5 | 1.0 | 6/7 ≈ 0.857 |
| a2 | 3 | 1 | 0.333 | 2/5 = 0.4 |
| a4 | 3 | 1 | 0.333 | 2/5 = 0.4 |
| a1 | 2 | 0 | 0.0 | 1/4 = 0.25 |

`a2` 和 `a4` 的得分和 `n_compared` 都相同，所以由 `annotator_id` 决定先后。

<details>
<summary>English Original</summary>

With no gold label, every answer is compared with the answers of the other annotators on the same item,
its *peers*. Implement `rank_against_peers(clean)`:

- The *peer label* of an answer is the label that occurs most often among its peers, if the answer has
  at least two peers and no other label occurs as often among them. An answer without a peer label is not
  compared.
- A compared answer is a mismatch when its label differs from its peer label.
- The result has the columns, the score and the order of Part 1, computed over the compared answers.

On the 21 answers of Part 1: on items 1, 2 and 4, the two peers of `a1` (and of `a2`) disagree with each
other, so only `a3` is compared there, and it mismatches three times. On item 3, the peers of `a2` say
sea lion, sea lion and cat, so its dog is a mismatch, and the peers of `a4` say sea lion, dog and sea
lion, so its cat is one too; the peers of `a1` say dog, sea lion and cat, a three-way tie, so `a1` is not
compared there. On items 5 and 6, which have four answers each, every answer has the majority label of
the three others as its peer label, and only `a3` mismatches.

`a2` and `a4` tie on both the score and `n_compared`, so `annotator_id` decides.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点：

- **空白的重新提交是什么意思**：这里最新的提交总是算数，即使它是空白，所以空白提交会撤回回答。如果先丢掉空白行，之前的回答就会回来；在示例里，`a4` 会因此在样本 1 上也参与比较，带着一个正确的 cat。
- **参与比较的回答很少的标注者怎么排**：这里按平滑后的得分排，而不是按原始的不一致率。按原始不一致率排，只答了一个而且答错的标注者都会排到最前面。

<details>
<summary>English Original</summary>

Two points worth confirming before coding. First, what a blank resubmission means: here the latest
submission wins even when it is blank, so it withdraws the answer. Dropping blank rows first would bring
the earlier answer back instead; on the example, `a4` would then also be compared on item 1, with a
correct cat. Second, how to rank an annotator with few compared answers: here by a smoothed score, not by
the raw mismatch rate, which puts anyone with one wrong label out of one at the top.

</details>

### Part 1

**清洗。** 步骤的顺序很重要。按 `submitted_at` 做稳定排序，时间相同的行保持表中原来的顺序，于是 `drop_duplicates(keep="last")` 保留每一对最新的提交；时间相同时，保留表中更靠后的那一行。之后才丢掉缺失和空白的标签；如果先丢，后来的空白提交就撤不回之前的回答。`fillna("")` 把缺失的标签变成空字符串，所以一个条件就能同时去掉两者；即使所有标签都缺失，字符串方法拿到的也是一列字符串。

**得分。** 设标注者的一个回答是不一致的概率为 $p$，给 $p$ 取均匀先验，并且把它参与比较的 $n$ 个回答看作相互独立。观察到 $k$ 次不一致之后，后验密度正比于 $p^k (1 - p)^{n - k}$，也就是参数为 $a = k + 1$ 和 $b = n - k + 1$ 的 Beta 分布。由 $B(a, b) = \Gamma(a) \Gamma(b) / \Gamma(a + b)$ 和 $\Gamma(a + 1) = a \Gamma(a)$，它的均值是 $B(a + 1, b) / B(a, b) = a / (a + b)$，所以得分是 $(k + 1) / (n + 2)$。一个回答里错一个，得分是 2/3 而不是 1；40 个回答里错 30 个，得分是 31/42 ≈ 0.738，接近原始的 0.75。证据越多，得分越接近原始比率。依次按得分、`n_compared`、`annotator_id` 排序能分出所有并列，因为得分和 `n_compared` 一起确定了 `n_mismatch`。清洗只对提交排序一次，对 $m$ 次提交需要 $O(m \log m)$ 的时间；排名只是一次 `groupby`。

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

<details>
<summary>English Original</summary>

**Cleaning.** The order of the steps matters. A stable sort by `submitted_at` keeps rows with equal times
in table order, so `drop_duplicates(keep="last")` keeps the latest submission of every pair and, on a
tie, the row further down. Only then are missing and blank labels dropped; dropping them first would let an
earlier answer survive a later blank one. `fillna("")` turns a missing label into an empty string, so one
test removes both, and it leaves the string methods a column of strings even when every label is missing.

**Score.** Take a uniform prior on the probability $p$ that an answer of the annotator is a mismatch,
and treat its $n$ compared answers as independent. After $k$ mismatches, the posterior density is
proportional to $p^k (1 - p)^{n - k}$, the Beta distribution with parameters $a = k + 1$ and
$b = n - k + 1$. Its mean is $B(a + 1, b) / B(a, b) = a / (a + b)$, from
$B(a, b) = \Gamma(a) \Gamma(b) / \Gamma(a + b)$ and $\Gamma(a + 1) = a \Gamma(a)$, so the score is
$(k + 1) / (n + 2)$. One wrong answer out of one scores 2/3 rather than 1, while 30 out of 40 scores
31/42 ≈ 0.738, close to the raw 0.75: the score approaches the raw rate as the evidence grows. Sorting
by `score`, then `n_compared`, then `annotator_id` settles every tie, since the score and `n_compared`
together fix `n_mismatch`. The cleaning sorts the submissions once, $O(m \log m)$ for $m$ submissions,
and the ranking is one `groupby`.

</details>

### Part 2

按样本计数比按回答计数容易。`pd.crosstab` 给出每个样本上每种标签的回答数；一个回答的同伴是它所在样本上的其他回答，所以同伴的计数就是这个样本的那一行，在回答自己的标签上减 1。这些计数的最大值只由一个标签达到，并且计数之和至少为 2 时，这个回答才有同伴标签。如果把回答自己的一票也算进去，它就会和自己参与形成的每个多数一致：在回答为 dog、dog 和 cat 的样本上，每个 dog 都会算作一致，而它的同伴（一个 dog 和一个 cat）其实打平。这张表每个类别占一列，所以回答有 $N$ 个、类别有 $C$ 个时，时间和内存都是 $O(N \cdot C)$；如果标签是自由文本，可以改为合并每个样本的标签计数，不建这张稠密表。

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

同伴只能衡量一致的程度。在示例里，排名仍然把 `a3` 放在第一；但一个标注者在多数同伴都答错的地方答对了，也会算作一次不一致，一群犯同样错误的标注者还会互相印证。所以只要有少量可信标签，Part 1 就是更好的衡量方式。

<details>
<summary>English Original</summary>

Counting is easier per item than per answer. `pd.crosstab` gives the number of answers with each label
on each item; the peers of an answer are the other answers on its item, so their counts are the item's
row minus one at the answer's own label. The answer has a peer label when the largest of these counts
is reached by exactly one label and they add up to at least 2. Counting the answer's own vote would make
it agree with every plurality it helps to form: on an item with the answers dog, dog and cat, each dog
would score a match, while its peers, one dog and one cat, are tied. The table has one column per class,
so this takes $O(N \cdot C)$ time and memory for $N$ answers and $C$ classes; with free-text labels, a
merge of the per-item label counts avoids the dense table.

Peers can only measure agreement. On the example, the ranking still puts `a3` first, but an annotator
who is right where most of its peers are wrong gets a mismatch, and a group of annotators who make the
same mistakes confirms each other. That is why Part 1, wherever a few gold labels exist, is the better
measure.

</details>

### 追问

- **二元标签和稀有类别。** 总是回答常见类别的标注者，大多数时候都和同伴一致。[含噪标注者](../p1-re-noisy-annotators/README.zh.md)按类别分别计算一致率，并用 Dawid–Skene EM 估计每个标注者的混淆矩阵。
- **从全体标注者估计先验。** 均匀先验把每个得分都往 1/2 拉。如果典型的不一致率在 5% 左右，就用全体标注者拟合一个 $\mathrm{Beta}(\alpha, \beta)$ 先验（经验贝叶斯），得分变成 $(k + \alpha) / (n + \alpha + \beta)$，把数据少的标注者拉向全体的比率。
- **标记，而不只是排名。** 后验的 5% 分位数 `scipy.stats.beta.ppf(0.05, k + 1, n - k + 1)` 是一个不一致率，标注者的真实不一致率以 95% 的概率高于它。一个回答错一个时，它是 0.22；4 个错 3 个时是 0.34；40 个错 30 个时是 0.62。分位数超过阈值时就标记这个标注者。
- **哪些类别出错。** 对照可信标签给每个标注者做一张混淆表，即 `pd.crosstab([compared["annotator_id"], compared["item_id"].map(gold)], compared["label"])`。它能区分混淆两个相似类别的标注者和随机作答的标注者。

<details>
<summary>English Original</summary>

- **Binary labels and a rare class.** An annotator who always answers the common class agrees with its
  peers most of the time. [Noisy Annotators](../p1-re-noisy-annotators/README.md) scores agreement per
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

</details>

<details>
<summary>验证代码（可运行）</summary>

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
