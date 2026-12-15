# 小批量数据加载器

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 · Python | ★☆☆☆☆ | 简单 | RE · MLE | data-loading, shuffling, reproducibility, testing, numpy | 2 个部分 | 电话面 |
<!-- meta:end -->

## 题目

训练集有 `n` 个样本，存放在两个行数相同的 NumPy 数组里：形状为 `(n, ...)` 的 `x` 存输入，形状为 `(n, ...)` 的 `y` 存目标，样本 `i` 就是 `(x[i], y[i])` 这一对。训练时按*小批量*（mini-batch，下文称 batch）读取训练集，每个 batch 有 `batch_size` 个样本；把整个训练集完整过一遍叫作一个 *epoch*。*数据加载器*（data loader）把这两个数组变成每个 epoch 的各个 batch，通常每个 epoch 都换一个新的随机顺序。在 Part 1 实现一个加载器，在 Part 2 为它写一个*测试套件*（test suite）。

<details>
<summary>English Original</summary>

A training set of `n` examples is stored as two NumPy arrays with the same number of rows: `x` of shape
`(n, ...)` holds the inputs and `y` of shape `(n, ...)` the targets, and example `i` is the pair
`(x[i], y[i])`. Training reads the set in *mini-batches* of `batch_size` examples, and one *epoch* is one
pass over the whole set. A *data loader* turns the two arrays into the batches of every epoch, usually in
a new random order each time. Implement a loader in Part 1 and a test suite for it in Part 2.

</details>

### Part 1 —— 加载器

实现 `MiniBatchLoader`，约定如下：

- 构造函数接收 `x`、`y`、`batch_size`、`shuffle`（默认 `False`）、`drop_last`（默认 `False`）和 `rng`（默认 `None`）。`batch_size < 1` 或 `len(x) != len(y)` 时抛出 `ValueError`。
- 每调用一次 `iter(loader)`，就开始一个新的 epoch，并立即抽取这个 epoch 的*顺序*（order）。顺序是位置 `0, ..., n - 1` 的一种排列：`shuffle` 为假时是 `0, 1, ..., n - 1`，为真时是 `rng.permutation(n)`。
- 所有 epoch 都从构造函数收到的同一个*随机数生成器*（random generator）`rng` 中抽取。加载器从不给它重新设种子，也不复制它；`rng=None` 时，加载器用 `np.random.default_rng()` 自己建一个生成器。因此相邻两个 epoch 的顺序不同；用相同种子的生成器构造的另一个加载器，会逐个 epoch 产出完全相同的 batch。
- 每个 epoch 把自己的顺序依次切成长度为 `batch_size` 的连续*块*（chunk）。`batch_size` 不整除 `n` 时，最后一块较短；`drop_last=True` 时丢掉这一块。迭代器按次序为每一块产出 batch `(x[chunk], y[chunk])`。
- 产出新的 batch 不会改变之前产出的 batch，加载器也从不修改 `x` 和 `y`。
- `len(loader)` 是一个 epoch 里的 batch 数。

```py
class MiniBatchLoader:
    def __init__(self, x: np.ndarray, y: np.ndarray, batch_size: int, shuffle: bool = False,
                 drop_last: bool = False, rng: np.random.Generator | None = None) -> None:
        """x: shape (n, ...), y: shape (n, ...); example i is the pair (x[i], y[i]). Raises ValueError if
        batch_size < 1 or len(x) != len(y). With shuffle=True every epoch draws its order with
        rng.permutation(n) from this one generator, np.random.default_rng() when rng is None."""

    def __len__(self) -> int:
        """The number of batches in one epoch."""

    def __iter__(self) -> Iterator[tuple[np.ndarray, np.ndarray]]:
        """Starts a new epoch: draws its order now and returns an iterator over its batches
        (x[chunk], y[chunk]), each chunk the next batch_size positions of the order. A shorter last
        chunk gives a batch too, unless drop_last is True."""
```

例如，取 `n = 7`、`batch_size = 3`：

```text
x = np.arange(7) * 10                        # [0, 10, 20, 30, 40, 50, 60]
y = np.arange(7)                             # [0, 1, 2, 3, 4, 5, 6]

MiniBatchLoader(x, y, 3)                     # len 为 3，y 的各个 batch：[0 1 2] [3 4 5] [6]
MiniBatchLoader(x, y, 3, drop_last=True)     # len 为 2，y 的各个 batch：[0 1 2] [3 4 5]

loader = MiniBatchLoader(x, y, 3, shuffle=True, rng=np.random.default_rng(0))
list(loader)        # 第 1 个 epoch：顺序 [2 4 3 6 5 0 1]，y 的各个 batch：[2 4 3] [6 5 0] [1]
list(loader)        # 第 2 个 epoch：顺序 [5 2 4 6 1 0 3]，y 的各个 batch：[5 2 4] [6 1 0] [3]
```

每个 `x` batch 都是对应 `y` batch 的十倍：第 1 个 epoch 的第一个 batch 是 `([20, 40, 30], [2, 4, 3])`。用 `np.random.default_rng(0)` 新建一个加载器，会再次产出同样的两个 epoch。

<details>
<summary>English Original</summary>

Implement `MiniBatchLoader` with this contract:

- The constructor takes `x`, `y`, `batch_size`, `shuffle` (default `False`), `drop_last` (default
  `False`) and `rng` (default `None`). It raises `ValueError` if `batch_size < 1` or `len(x) != len(y)`.
- Every call of `iter(loader)` starts a new epoch and at once draws its *order*, an arrangement of the
  positions `0, ..., n - 1`: `0, 1, ..., n - 1` when `shuffle` is false, `rng.permutation(n)` when it is
  true. All epochs draw from the one generator `rng` given to the constructor, which the loader never
  re-seeds or copies; with `rng=None` it creates its own with `np.random.default_rng()`. So consecutive
  epochs come in different orders, and a loader built with an identically seeded generator yields the
  same batches, epoch after epoch.
- An epoch cuts its order into consecutive *chunks* of `batch_size` positions. When `batch_size` does not
  divide `n`, the last chunk is shorter, and `drop_last=True` leaves it out. For each chunk in turn, the
  iterator yields the batch `(x[chunk], y[chunk])`.
- Producing a batch never changes an earlier batch, and the loader never modifies `x` or `y`.
- `len(loader)` is the number of batches in one epoch.

Example, with `n = 7` and `batch_size = 3`:

```text
x = np.arange(7) * 10                        # [0, 10, 20, 30, 40, 50, 60]
y = np.arange(7)                             # [0, 1, 2, 3, 4, 5, 6]

MiniBatchLoader(x, y, 3)                     # len 3, y batches [0 1 2] [3 4 5] [6]
MiniBatchLoader(x, y, 3, drop_last=True)     # len 2, y batches [0 1 2] [3 4 5]

loader = MiniBatchLoader(x, y, 3, shuffle=True, rng=np.random.default_rng(0))
list(loader)        # epoch 1: order [2 4 3 6 5 0 1], y batches [2 4 3] [6 5 0] [1]
list(loader)        # epoch 2: order [5 2 4 6 1 0 3], y batches [5 2 4] [6 1 0] [3]
```

Every `x` batch is ten times its `y` batch: the first batch of epoch 1 is `([20, 40, 30], [2, 4, 3])`. A
new loader built with `np.random.default_rng(0)` yields the same two epochs again.

</details>

### Part 2 —— 能抓住错误加载器的测试

写一个测试套件 `check_loader(loader_cls)`，检验 Part 1 的约定。`loader_cls` 可以是任何人写的类，只要具有 `MiniBatchLoader` 的构造函数、`__len__` 和 `__iter__`。要求如下：

- `loader_cls` 满足约定时返回 `None`；有测试失败时抛出 `AssertionError`。
- 测试的是约定，而不是某一种实现：每个正确的加载器都要通过。
- 结果是确定的：测试套件自己构造数据，用固定种子构造生成器，从不从 `np.random` 或 `random` 的全局随机状态中抽取，每次运行都给出同样的结论。
- 至少要拒绝下面每一个错误的加载器：
  1. 不设 `drop_last` 时，漏掉较短的最后一个 batch；
  2. 设了 `drop_last` 时，仍然产出较短的最后一个 batch；
  3. 产出的 batch 都对，但 `len` 忽略了 `drop_last`；
  4. 每个 epoch 都新建一个种子为 `0` 的生成器，所以所有 epoch 的顺序都一样；
  5. 用两个不同的排列分别给 `x` 和 `y` 洗牌；
  6. 有放回地抽取一个 epoch 的位置，即 `rng.integers(0, n, size=n)`；
  7. 把每个 batch 都写进同一对数组，于是已经产出的 batch 会跟着变；
  8. 原地给调用方的 `x` 和 `y` 洗牌，再按次序读取。

```py
def check_loader(loader_cls: type) -> None:
    """Runs deterministic tests of the Part 1 contract against loader_cls, a class with the constructor,
    __len__ and __iter__ of MiniBatchLoader. Returns None if every test passes and raises
    AssertionError at the first test that fails."""
```

例如，取第 4 个错误的加载器：

```py
class FreshGeneratorEachEpoch(MiniBatchLoader):
    def __iter__(self):
        self.rng = np.random.default_rng(0)  # a new generator for every epoch
        return super().__iter__()
```

`check_loader(MiniBatchLoader)` 返回 `None`，`check_loader(FreshGeneratorEachEpoch)` 抛出 `AssertionError`：打开洗牌后，它的所有 epoch 顺序都一样。

<details>
<summary>English Original</summary>

Write `check_loader(loader_cls)`, a test suite for the contract of Part 1. `loader_cls` is a class with
the constructor, `__len__` and `__iter__` of `MiniBatchLoader`, written by anyone:

- It returns `None` when `loader_cls` meets the contract and raises `AssertionError` when a test fails.
- It tests the contract, not one implementation: every correct loader passes.
- It is deterministic: it builds its own data and generators with fixed seeds, never draws from the
  global random state of `np.random` or `random`, and gives the same verdict on every run.
- It rejects at least each of these broken loaders:
  1. without `drop_last`, it leaves out a short last batch;
  2. with `drop_last`, it still yields a short last batch;
  3. it yields the right batches, but its `len` ignores `drop_last`;
  4. it starts every epoch from a new generator seeded with `0`, so all epochs come in the same order;
  5. it shuffles `x` and `y` with two different permutations;
  6. it draws the positions of an epoch with replacement, `rng.integers(0, n, size=n)`;
  7. it writes every batch into the same pair of arrays, so the batches it already yielded change;
  8. it shuffles the caller's `x` and `y` in place and then reads them in order.

Example, with broken loader 4 above: `check_loader(MiniBatchLoader)` returns `None`, and
`check_loader(FreshGeneratorEachEpoch)` raises `AssertionError`: with shuffling on, its epochs all come in
the same order.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点：

- **epoch 的边界**：一个 epoch 是一次 `iter()` 调用（和 PyTorch 的 `DataLoader` 一样），还是由加载器自己跑固定数量的 epoch。这里是前者；除非设了 `drop_last`，较短的最后一个 batch 会保留。
- **可复现的含义**：这里指同一个种子在每次运行中都产出同样的 batch 序列，而相邻的 epoch 仍然各不相同。每个 epoch 重复同一个顺序是 bug，不是可复现。

<details>
<summary>English Original</summary>

Two points worth confirming before coding: whether one epoch is one `iter()` call, as with PyTorch's
`DataLoader`, or the loader runs a fixed number of epochs itself (here the former, and a short last batch
is kept unless `drop_last` is set); and what reproducible means. Here the same seed gives the same
sequence of batches in every run, while consecutive epochs still differ: one order repeated in every
epoch is a bug, not reproducibility.

</details>

### Part 1

**思路。** 一个 epoch 就是一个顺序，加上沿这个顺序走一遍：抽出顺序，把它切成每块 `batch_size` 个位置的块，再用每一块同时索引两个数组。

**`__iter__`** 分四步完成一个 epoch 的工作：

1. 抽出 `order`：洗牌时是 `self.rng.permutation(n)`，不洗牌时是 `np.arange(n)`。
2. 算出各块在哪里结束，即 `stop`：一般是 `n`；设了 `drop_last` 时，是不超过 `n` 的最大的 `batch_size` 的倍数 `n - n % batch_size`，这样就不会切出较短的块。
3. 对 `range(0, stop, batch_size)` 里的每个 `start`，切出 `order[start:start + batch_size]`。切片越过 `order` 的末尾时会停在末尾，所以不设 `drop_last` 时，最后一块就是较短的那块。
4. 返回一个生成器表达式，按次序为每一块产出 `(self.x[chunk], self.y[chunk])`。

`__iter__` 是普通方法，而不是生成器函数，所以第 1 到 3 步在调用 `iter(loader)` 时就执行了，这个 epoch 的顺序在那时就已确定，正如约定所要求的；只有各个 batch 是在被读取时才构造出来。

**输入和目标始终成对。** 同一个 `chunk` 同时索引两个数组，所以 `x[i]` 总是和 `y[i]` 在一起；如果两个数组各用一个排列，输入就会配上别的样本的目标。

**调用方手里的东西不会变。** 用整数数组做索引和切片不同，会返回新数组，所以一个 batch 不和 `x`、`y` 或别的 batch 共享内存：加载器改不了输入，产出新的 batch 也改不了之前的 batch。

**所有 epoch 共用一个生成器。** 构造函数只保存一次 `rng`，每个 epoch 从中抽一个排列。每抽一次，生成器的状态就往前推进一步，所以相邻的 epoch 得到不同的顺序，而用相同种子的生成器会重放同样的 epoch 序列：用 `default_rng(0)` 时，例子里两个 epoch 的顺序是 `[2 4 3 6 5 0 1]` 和 `[5 2 4 6 1 0 3]`。如果每个 epoch 都新建一个 `default_rng(0)`，随机数流就会从头开始，每次都抽出 `[2 4 3 6 5 0 1]`。

**`__len__`。** `divmod(n, batch_size)` 给出完整 batch 的个数和剩下的样本数；除非设了 `drop_last`，剩下的样本再组成一个 batch。`stop` 遵循的也是这条规则，所以 `len(loader)` 正是一个 epoch 产出的 batch 数。题目里的例子：

```text
n = 7，batch_size = 3：divmod(7, 3) = (2, 1)，两个完整的 batch，剩下一个样本
drop_last=False   stop = 7   start 为 0、3、6   各块 order[0:3]、order[3:6]、order[6:9]   len 为 3
drop_last=True    stop = 6   start 为 0、3      各块 order[0:3]、order[3:6]               len 为 2
```

`order[6:9]` 只有一个位置，因为切片停在了 `order` 的末尾。

**代价。** 抽顺序要 $O(n)$ 的时间。各块都是 `order` 的切片，是不复制任何数据的视图（view）；每个样本最多被复制进一个 batch，所以一个 epoch 还要花与 `x`、`y` 的大小成正比的时间。额外内存是顺序及其各块的 $O(n)$，再加上正在构造的那个 batch。

```python
from collections.abc import Iterator

import numpy as np


class MiniBatchLoader:
    def __init__(self, x: np.ndarray, y: np.ndarray, batch_size: int, shuffle: bool = False,
                 drop_last: bool = False, rng: np.random.Generator | None = None) -> None:
        """x: shape (n, ...), y: shape (n, ...); example i is the pair (x[i], y[i]). Raises ValueError if
        batch_size < 1 or len(x) != len(y). With shuffle=True every epoch draws its order with
        rng.permutation(n) from this one generator, np.random.default_rng() when rng is None."""
        if batch_size < 1:
            raise ValueError("batch_size must be at least 1")
        if len(x) != len(y):
            raise ValueError("x and y must have the same number of rows")
        self.x, self.y = x, y
        self.batch_size, self.shuffle, self.drop_last = batch_size, shuffle, drop_last
        # warning: one generator for all epochs, a new default_rng(seed) in every epoch repeats the order
        self.rng = np.random.default_rng() if rng is None else rng

    def __len__(self) -> int:
        """The number of batches in one epoch."""
        n_full, n_rest = divmod(len(self.x), self.batch_size)  # full batches, examples left over
        return n_full + int(n_rest > 0 and not self.drop_last)

    def __iter__(self) -> Iterator[tuple[np.ndarray, np.ndarray]]:
        """Starts a new epoch: draws its order now and returns an iterator over its batches
        (x[chunk], y[chunk]), each chunk the next batch_size positions of the order. A shorter last
        chunk gives a batch too, unless drop_last is True."""
        n_examples = len(self.x)
        # warning: one order indexes both arrays, two permutations would pair x[i] with another label
        order = self.rng.permutation(n_examples) if self.shuffle else np.arange(n_examples)  # (n,)
        stop = n_examples - n_examples % self.batch_size if self.drop_last else n_examples
        chunks = [order[start:start + self.batch_size] for start in range(0, stop, self.batch_size)]
        # indexing with an integer array copies, so a batch never changes when the next one is made
        return ((self.x[chunk], self.y[chunk]) for chunk in chunks)  # (b, ...) and (b, ...), b <= batch_size
```

<details>
<summary>English Original</summary>

**The idea.** An epoch is one order and one pass over it: draw the order, cut it into chunks of `batch_size`
positions, and index both arrays with each chunk.

**`__iter__`** does the work of an epoch in four steps:

1. Draw `order`: `self.rng.permutation(n)` with shuffling, `np.arange(n)` without.
2. Compute `stop`, where the chunks end: `n`, or with `drop_last` the largest multiple of `batch_size` that is at
   most `n`, `n - n % batch_size`, so that no short chunk is cut.
3. Cut `order[start:start + batch_size]` for every `start` in `range(0, stop, batch_size)`. A slice that runs past
   the end of `order` stops at the end, which is what makes the last chunk short when `drop_last` is off.
4. Return a generator expression that yields `(self.x[chunk], self.y[chunk])` for one chunk after another.

`__iter__` is a plain method, not a generator function, so steps 1 to 3 run at the call `iter(loader)` and fix the
order of the epoch then, as the contract asks; only the batches are built as they are read.

**Pairs stay together.** One `chunk` indexes both arrays, so `x[i]` always travels with `y[i]`; two permutations,
one for each array, would pair inputs with the targets of other examples.

**Nothing the caller holds changes.** Indexing with an integer array, unlike slicing, returns a new array, so a
batch shares no memory with `x`, `y` or another batch: the loader cannot change the inputs, and making a batch
cannot change an earlier one.

**One generator for all epochs.** The constructor stores `rng` once, and every epoch draws one permutation from it.
Each draw advances the state of the generator, so consecutive epochs get different orders, and a generator seeded
the same way replays the same sequence of epochs: with `default_rng(0)`, the epochs of the example come in the
orders `[2 4 3 6 5 0 1]` and `[5 2 4 6 1 0 3]`. A new `default_rng(0)` in every epoch would restart the stream and
draw `[2 4 3 6 5 0 1]` every time.

**`__len__`.** `divmod(n, batch_size)` gives the number of full batches and the number of examples left over, which
form one more batch unless `drop_last` is set. This is the rule `stop` follows, so `len(loader)` is the number of
batches an epoch yields. The example of the statement:

```text
n = 7, batch_size = 3: divmod(7, 3) = (2, 1), two full batches and one example left over
drop_last=False   stop = 7   starts 0, 3, 6   chunks order[0:3], order[3:6], order[6:9]   len 3
drop_last=True    stop = 6   starts 0, 3      chunks order[0:3], order[3:6]               len 2
```

`order[6:9]` holds a single position, since the slice stops at the end of `order`.

**Cost.** Drawing the order takes $O(n)$ time. The chunks are slices of `order`, views that copy nothing, and every
example is copied into at most one batch, so an epoch also spends time proportional to the size of `x` and `y`. The
extra memory is $O(n)$ for the order and its chunks, plus the batch being built.

</details>

### Part 2

测试套件有用，是指约定的每一条都有一个测试，只要这一条单独出错，这个测试就失败。下面三个做法让测试既精确又确定：

- **让数据自己说明自己。** `y[i] = i`，所以 `y` 的各个 batch 直接写出了一个 epoch 的顺序；`x` 的各行互不相同，所以 `x_copy[y_batch]` 正是 `x` batch 应有的内容。一个 batch 的两半来自不同的样本，或者加载器修改了输入，和副本一比就能发现。
- **期望值来自约定。** 不洗牌时，各个 batch 只由 `n`、`batch_size` 和 `drop_last` 决定。洗牌时，用和加载器相同的种子再建一个生成器，它能预测每个 epoch 的排列，一次就同时检查了可复现和跨 epoch 的延续。只有 `rng=None` 时顺序才真正未知，所以那个测试只检查每种顺序都满足的性质：每个样本恰好出现一次。
- **先快照，再比较。** 每个 batch 在产出时复制一份，等这个 epoch 结束后再和副本比较。把所有 batch 都写进同一个缓冲区的加载器，能通过每个 batch 产出后立即做的任何检查，但过不了这一项。

测试用例覆盖整除 `n` 和不整除 `n` 的 batch 大小，以及 `1`、`n` 和大于 `n` 的大小；`drop_last` 的两种取值；多个 epoch；空训练集；两种错误参数。每条报错信息都写明出错的条款，失败时就知道该修什么。

```python
def check_loader(loader_cls: type) -> None:
    """Runs deterministic tests of the Part 1 contract against loader_cls, a class with the constructor,
    __len__ and __iter__ of MiniBatchLoader. Returns None if every test passes and raises
    AssertionError at the first test that fails."""
    n_examples = 10
    # the data describe themselves: y[i] = i spells the order, and row x[i] belongs to example i only
    x = np.arange(3 * n_examples, dtype=float).reshape(n_examples, 3)  # (n, 3)
    y = np.arange(n_examples)  # (n,)
    x_copy, y_copy = x.copy(), y.copy()  # the loader gets x and y, we compare against the copies

    def run_epoch(loader) -> list[list[int]]:
        """Runs one epoch, asserting earlier batches and inputs stay unchanged and x matches y.
        Returns each yielded y_batch as a Python list."""
        batches, snapshots = [], []
        for x_batch, y_batch in loader:
            batches.append((x_batch, y_batch))
            snapshots.append((x_batch.copy(), y_batch.copy()))  # each batch as it was when yielded
        # warning: compare after the epoch, a reused buffer passes any check made right after each batch
        for (x_batch, y_batch), (x_then, y_then) in zip(batches, snapshots):
            assert np.array_equal(x_batch, x_then) and np.array_equal(y_batch, y_then), \
                "a batch changed after it was yielded"
        assert np.array_equal(x, x_copy) and np.array_equal(y, y_copy), "the loader modified x or y"
        for x_batch, y_batch in batches:
            assert np.array_equal(x_batch, x_copy[y_batch]), "x and y batches are out of step"
        return [y_batch.tolist() for _, y_batch in batches]

    def cut(order, batch_size, drop_last) -> list[list[int]]:  # the batches the contract asks for
        """Splits order into consecutive chunks of batch_size, dropping a shorter tail if drop_last."""
        chunks = [order[start:start + batch_size] for start in range(0, len(order), batch_size)]
        if drop_last and chunks and len(chunks[-1]) < batch_size:
            chunks.pop()
        return chunks

    # bad arguments
    for bad_y, batch_size in ((y, 0), (y[:-1], 2)):
        try:
            loader_cls(x, bad_y, batch_size)
        except ValueError:
            continue
        raise AssertionError("batch_size < 1 or len(x) != len(y) must raise ValueError")

    # no shuffling: batch sizes that divide n or not, 1, n and more than n, and a second epoch
    for batch_size in (1, 3, 5, 10, 12):
        for drop_last in (False, True):
            loader = loader_cls(x, y, batch_size, drop_last=drop_last)
            want = cut(list(range(n_examples)), batch_size, drop_last)
            for _ in range(2):
                assert run_epoch(loader) == want, f"wrong batches, batch_size={batch_size}, drop_last={drop_last}"
            assert len(loader) == len(want), f"wrong len, batch_size={batch_size}, drop_last={drop_last}"

    # shuffling: no example twice, epochs differ, and a twin generator predicts every permutation
    for batch_size, drop_last in ((4, False), (4, True), (10, False)):
        loader = loader_cls(x, y, batch_size, shuffle=True, drop_last=drop_last, rng=np.random.default_rng(7))
        epochs = [run_epoch(loader) for _ in range(3)]
        for batches in epochs:
            used = sum(batches, [])
            assert len(set(used)) == len(used), "an example comes twice in one epoch"
        assert epochs[0] != epochs[1], "two epochs have the same order"
        twin = np.random.default_rng(7)
        for got in epochs:
            want = cut(twin.permutation(n_examples).tolist(), batch_size, drop_last)
            assert got == want, "an epoch is not the next rng.permutation(n) of the generator"
        assert len(loader) == len(epochs[0]), "wrong len with shuffling"

    # without a generator the order is unknown, but every example still comes exactly once
    batches = run_epoch(loader_cls(x, y, 4, shuffle=True))
    assert sorted(sum(batches, [])) == list(range(n_examples)), "an epoch must use every example once"

    # an empty training set has no batches
    empty = loader_cls(x[:0], y[:0], 3, shuffle=True, rng=np.random.default_rng(0))
    assert len(empty) == 0 and list(empty) == [], "an empty training set has no batches"
```

这个测试套件能通过 Part 1 的加载器，也能通过另一个用普通列表写的加载器，整个测试套件大约用时一毫秒。它拒绝题目里的八个错误的加载器时，给出的信息各不相同（见验证代码）：

```text
1  漏掉较短的最后一个 batch          wrong batches, batch_size=3, drop_last=False
2  保留较短的最后一个 batch          wrong batches, batch_size=3, drop_last=True
3  len 忽略了 drop_last              wrong len, batch_size=3, drop_last=True
4  每个 epoch 新建种子为 0 的生成器  two epochs have the same order
5  x 和 y 用两个不同的排列           x and y batches are out of step
6  有放回地抽取                      an example comes twice in one epoch
7  所有 batch 共用一个缓冲区         a batch changed after it was yielded
8  原地给 x 和 y 洗牌                the loader modified x or y
```

第 1 到 3 个加载器能通过 `batch_size = 1`（它整除 `n = 10`），到 `batch_size = 3` 才失败，这是第一个会剩下样本的大小。第 7 个加载器在第一个 epoch（`batch_size = 1`）就失败了：到这个 epoch 结束时，它产出的每个 `y` batch 都变成了最后一个，即 `[9]`。第 4、5、6、8 个加载器不洗牌时都是对的，只在洗牌的测试里失败。

<details>
<summary>English Original</summary>

A suite is useful when each clause of the contract has a test that fails as soon as that clause alone
breaks. Three choices make the tests exact and deterministic:

- **Self-describing data.** `y[i] = i`, so the `y` batches spell out the order of an epoch, and the rows
  of `x` are all different, so `x_copy[y_batch]` is exactly what the `x` batch must hold. A batch whose
  two halves come from different examples, and a loader that modifies its input, both show up against
  the copies.
- **Expected values from the contract.** Without shuffling, the batches follow from `n`, `batch_size`
  and `drop_last` alone. With shuffling, a twin generator seeded like the loader's predicts the
  permutation of every epoch, which checks reproducibility and the continuation across epochs at once.
  Only under `rng=None` is the order truly unknown, so that test checks a property every order has:
  each example comes exactly once.
- **Snapshot, then compare.** Every batch is copied when it is yielded and compared with its copy after
  the epoch. A loader that writes every batch into one buffer passes any check made right after each
  batch; it fails this one.

The cases cover batch sizes that divide `n` and that do not, `1`, `n` and more than `n`, both values of
`drop_last`, several epochs, an empty training set and both bad arguments. Every message names the
clause that broke, so a failure says what to fix.

The suite passes the loader of Part 1 and a second one written with plain lists, and it takes about a millisecond.
It rejects each of the eight broken loaders of the statement with a different message (see the checks):

```text
1  leaves out a short last batch       wrong batches, batch_size=3, drop_last=False
2  keeps a short last batch            wrong batches, batch_size=3, drop_last=True
3  len ignores drop_last               wrong len, batch_size=3, drop_last=True
4  a generator seeded 0 every epoch    two epochs have the same order
5  two permutations for x and y        x and y batches are out of step
6  draws with replacement              an example comes twice in one epoch
7  one buffer for every batch          a batch changed after it was yielded
8  shuffles x and y in place           the loader modified x or y
```

Loaders 1 to 3 survive `batch_size = 1`, which divides `n = 10`, and fail at 3, the first size that leaves an
example over. Loader 7 already fails in the first epoch, with `batch_size = 1`: by its end, every `y` batch it
yielded reads `[9]`, the last one. Loaders 4, 5, 6 and 8 are correct without shuffling and fail only in the
shuffled tests.

</details>

### 追问

- **数据并行训练。** 每个 rank 必须拿到同一个 epoch 里互不重叠的一份：所有 rank 用相同的种子初始化生成器，抽出同一个排列，`W` 个 rank 中的第 `r` 个取位置 `r, r + W, r + 2W, ...`，再补齐或截断，让每个 rank 跑相同的步数。PyTorch 的 `DistributedSampler` 就是这样做的，它的 `set_epoch` 把 epoch 编号加到种子上。
- **崩溃后恢复。** 在每个 epoch 开始时保存 `rng.bit_generator.state`，同时记下已经用掉的 batch 数。恢复这个状态会重新抽出同一个排列；跳过用掉的那些 batch，就能接着产出和不中断时完全相同的序列。
- **worker 进程。** 在 fork 出来的 worker 进程里构造 batch 时，每个 worker 都从同一份生成器状态的副本开始，所以随机数据增强会在 worker 之间重复。每个 worker 需要自己的随机数流，例如用 `np.random.SeedSequence(seed).spawn(n_workers)` 生成。
- **数据放不进内存。** 排列需要随机访问整个训练集。流式加载器用一个能放 `k` 个样本的缓冲区做近似洗牌：从缓冲区里随机取一个样本产出，再从数据流读入一个补上。所以一个样本最多比它进入时提前 `k - 1` 个位置产出。
- **什么时候抽顺序。** 把 `__iter__` 写成生成器函数（函数体里有 `yield`）时，调用 `iter(loader)` 什么都不执行，顺序要等第一次 `next` 才抽。上面的测试套件看不出这个差别，因为它每开始一个 epoch 就立刻读。能看出来的测试：先用 `first, second = iter(loader), iter(loader)` 开始两个 epoch，先读 `second`，检查它用的是生成器的第二个排列。

<details>
<summary>English Original</summary>

- **Data-parallel training.** Every rank must see a disjoint share of the same epoch: all ranks seed
  their generators identically, draw the same permutation, and rank `r` of `W` takes the positions
  `r, r + W, r + 2W, ...`, padded or trimmed so that every rank runs the same number of steps. PyTorch's
  `DistributedSampler` works this way, with `set_epoch` adding the epoch number to the seed.
- **Resuming after a crash.** Save `rng.bit_generator.state` at the start of every epoch with the
  number of batches already used. Restoring the state redraws the same permutation, and skipping those
  batches continues the exact sequence an uninterrupted run would have produced.
- **Worker processes.** When batches are built in forked worker processes, every worker starts from a
  copy of the same generator state, so random augmentations repeat across workers. Each worker needs its
  own stream, for example from `np.random.SeedSequence(seed).spawn(n_workers)`.
- **Data larger than memory.** A permutation needs random access to the whole set. A streaming loader
  shuffles approximately with a buffer of `k` examples: it yields a random example of the buffer and
  refills it from the stream, so an example comes out at most `k - 1` places earlier than it went in.
- **When the order is drawn.** An `__iter__` written as a generator function, with `yield` in its body,
  runs nothing until the first `next`, so its epoch draws the order then rather than at `iter(loader)`.
  The suite above cannot tell, because it reads every epoch right after starting it. A test that can:
  start two epochs with `first, second = iter(loader), iter(loader)`, read `second` first, and check that
  it follows the generator's second permutation.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random

# part 1 on the example
x_ex, y_ex = np.arange(7) * 10, np.arange(7)
plain = MiniBatchLoader(x_ex, y_ex, 3)
assert len(plain) == 3 and [y_batch.tolist() for _, y_batch in plain] == [[0, 1, 2], [3, 4, 5], [6]]
dropped = MiniBatchLoader(x_ex, y_ex, 3, drop_last=True)
assert len(dropped) == 2 and [y_batch.tolist() for _, y_batch in dropped] == [[0, 1, 2], [3, 4, 5]]
shuffled = MiniBatchLoader(x_ex, y_ex, 3, shuffle=True, rng=np.random.default_rng(0))
epoch_1, epoch_2 = list(shuffled), list(shuffled)
assert [y_batch.tolist() for _, y_batch in epoch_1] == [[2, 4, 3], [6, 5, 0], [1]]
assert [y_batch.tolist() for _, y_batch in epoch_2] == [[5, 2, 4], [6, 1, 0], [3]]
assert all(np.array_equal(x_batch, 10 * y_batch) for x_batch, y_batch in epoch_1 + epoch_2)
assert epoch_1[0][0].tolist() == [20, 40, 30]
replay = MiniBatchLoader(x_ex, y_ex, 3, shuffle=True, rng=np.random.default_rng(0))
assert [[y_batch.tolist() for _, y_batch in replay] for _ in range(2)] == \
       [[y_batch.tolist() for _, y_batch in epoch] for epoch in (epoch_1, epoch_2)]
for bad in (lambda: MiniBatchLoader(x_ex, y_ex, 0), lambda: MiniBatchLoader(x_ex, y_ex[:-1], 2)):
    try:
        bad()
        raise AssertionError("expected ValueError")
    except ValueError:
        pass
cover = MiniBatchLoader(x_ex, y_ex, 2, shuffle=True)          # rng=None: some order, every example once
assert sorted(np.concatenate([y_batch for _, y_batch in cover]).tolist()) == list(range(7))

# follow-up: restoring the generator state of an epoch start and skipping the used batches resumes exactly
resumed = MiniBatchLoader(x_ex, y_ex, 3, shuffle=True, rng=np.random.default_rng(0))
saved = resumed.rng.bit_generator.state
next(iter(resumed))                                           # one batch of epoch 1, then a crash
resumed.rng.bit_generator.state = saved
assert [y_batch.tolist() for _, y_batch in list(resumed)[1:]] == [[6, 5, 0], [1]]


def epochs_loop(x, y, batch_size, shuffle, drop_last, rng, n_epochs):
    # the statement with lists, one position at a time
    out = []
    for _ in range(n_epochs):
        order = rng.permutation(len(x)).tolist() if shuffle else list(range(len(x)))
        chunks, chunk = [], []
        for pos in order:
            chunk.append(pos)
            if len(chunk) == batch_size:
                chunks.append(chunk)
                chunk = []
        if chunk and not drop_last:
            chunks.append(chunk)
        out.append([([x[p].tolist() for p in c], [y[p].tolist() for p in c]) for c in chunks])
    return out


rng = np.random.default_rng(0)
for _ in range(300):
    n, batch_size, n_epochs = int(rng.integers(0, 13)), int(rng.integers(1, 15)), int(rng.integers(1, 4))
    shuffle, drop_last, seed = bool(rng.integers(2)), bool(rng.integers(2)), int(rng.integers(1000))
    x, y = rng.normal(size=(n, 2)), rng.integers(0, 5, size=n)
    loader = MiniBatchLoader(x, y, batch_size, shuffle, drop_last, np.random.default_rng(seed))
    for want in epochs_loop(x, y, batch_size, shuffle, drop_last, np.random.default_rng(seed), n_epochs):
        assert len(loader) == len(want)
        assert [(x_batch.tolist(), y_batch.tolist()) for x_batch, y_batch in loader] == want


class LoopLoader:   # a second correct loader, written from the statement with lists
    def __init__(self, x, y, batch_size, shuffle=False, drop_last=False, rng=None):
        if batch_size < 1 or len(x) != len(y):
            raise ValueError("bad arguments")
        self.x, self.y, self.batch_size, self.shuffle, self.drop_last = x, y, batch_size, shuffle, drop_last
        self.rng = np.random.default_rng() if rng is None else rng

    def __len__(self):
        return len(self.x) // self.batch_size if self.drop_last else -(-len(self.x) // self.batch_size)

    def __iter__(self):
        (epoch,) = epochs_loop(self.x, self.y, self.batch_size, self.shuffle, self.drop_last, self.rng, 1)
        return iter([(np.array(xs), np.array(ys)) for xs, ys in epoch])


class DropsShortLastBatch(MiniBatchLoader):        # 1: as if it looped over range(0, n - batch_size + 1, batch_size)
    def __iter__(self):
        return (batch for batch in super().__iter__() if len(batch[1]) == self.batch_size)


class KeepsShortLastBatch(MiniBatchLoader):        # 2: drop_last is never read
    def __init__(self, *args, **kwargs):
        super().__init__(*args, **kwargs)
        self.drop_last = False


class LenIgnoresDropLast(MiniBatchLoader):         # 3: the batches are right, the count is not
    def __len__(self):
        return -(-len(self.x) // self.batch_size)


class FreshGeneratorEachEpoch(MiniBatchLoader):    # 4: the example of part 2
    def __iter__(self):
        self.rng = np.random.default_rng(0)
        return super().__iter__()


class TwoPermutations(MiniBatchLoader):            # 5: y from one permutation, x from the next
    def __iter__(self):
        y_batches = [y_batch for _, y_batch in super().__iter__()]
        return zip([x_batch for x_batch, _ in super().__iter__()], y_batches)


class WithReplacement(MiniBatchLoader):            # 6: rng.integers(0, n, size=n) instead of rng.permutation(n)
    def __iter__(self):
        order = self.rng.integers(0, len(self.x), size=len(self.x)) if self.shuffle else np.arange(len(self.x))
        starts = range(0, len(self) * self.batch_size, self.batch_size)
        return iter([(self.x[order[s:s + self.batch_size]], self.y[order[s:s + self.batch_size]]) for s in starts])


class ReusedBuffer(MiniBatchLoader):               # 7: every batch is written into the same two arrays
    def __iter__(self):
        x_buf, y_buf = np.empty_like(self.x[:self.batch_size]), np.empty_like(self.y[:self.batch_size])
        for x_batch, y_batch in super().__iter__():
            x_buf[:len(x_batch)], y_buf[:len(y_batch)] = x_batch, y_batch
            yield x_buf[:len(x_batch)], y_buf[:len(y_batch)]


class ShufflesInPlace(MiniBatchLoader):            # 8: permutes the caller's arrays, then reads them in order
    def __iter__(self):
        if self.shuffle:
            order = self.rng.permutation(len(self.x))
            self.x[:], self.y[:] = self.x[order], self.y[order]
        starts = range(0, len(self) * self.batch_size, self.batch_size)
        return iter([(self.x[s:s + self.batch_size], self.y[s:s + self.batch_size]) for s in starts])


# part 2: both correct loaders pass without touching the global random state, each broken one fails
np.random.seed(123)
random.seed(123)
assert check_loader(MiniBatchLoader) is None and check_loader(LoopLoader) is None
assert np.random.random() == np.random.RandomState(123).random_sample()
assert random.random() == random.Random(123).random()
messages = []
for loader_cls in (DropsShortLastBatch, KeepsShortLastBatch, LenIgnoresDropLast, FreshGeneratorEachEpoch,
                   TwoPermutations, WithReplacement, ReusedBuffer, ShufflesInPlace):
    try:
        check_loader(loader_cls)
        raise RuntimeError(f"{loader_cls.__name__} passed the suite")
    except AssertionError as e:
        messages.append(str(e))
assert len(set(messages)) == 8, messages                      # a different message for every bug
assert messages[3:] == ["two epochs have the same order", "x and y batches are out of step",
                        "an example comes twice in one epoch", "a batch changed after it was yielded",
                        "the loader modified x or y"]
```

</details>

</details>
