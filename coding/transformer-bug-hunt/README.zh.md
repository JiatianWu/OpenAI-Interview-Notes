# Transformer 找 bug

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 调试 · PyTorch | ★★★★☆ | 中等 | MLE · RS · RE | transformer, debugging, kv-cache, pytorch | 4 个 bug + 2 个追问 |
<!-- meta:end -->

## 题目

下面的文件 `tiny_gpt.py` 用 PyTorch 实现了一个小型的仅解码器（decoder-only）Transformer，并训练它把一串数字倒过来。

一条训练序列有 13 个 token：六个随机数字（token `0` 到 `9`）、分隔符 token `10`，以及同样六个数字的逆序。

```text
位置       0  1  2  3  4  5   6   7  8  9 10 11 12
token      7  0  2  2  5  8  10   8  5  2  2  0  7
```

模型读入前 12 个 token，在每个位置 $t$ 输出位置 $t + 1$ 上那个 token 的 logits。自注意力是*因果的*（causal）：
位置 $t$ 只能关注 $\le t$ 的位置。损失是最后六个目标（即逆序的那六个数字）上的交叉熵。`run_tests` 检查三件事：

1. 改动输入的最后一个 token，此前所有位置的 logits 都不变；
2. 训练结束时的损失低于 0.05；
3. 给定六个数字和分隔符，用 `generate` 做贪心解码（greedy decoding），500 条新序列里有 99% 以上补全得一个 token 都不错。

### Part 1 —— 找出并修复四个 bug

文件里有四个 bug：一个在位置嵌入（positional embedding）的创建处，两个在 `SelfAttention.forward` 里，一个在训练循环里。
每个都是某一行写错了，其中一个只是一个字符的笔误。对每个 bug，指出位置，解释它对训练或输出造成了什么影响、原因是什么，然后修复。
四个都修好之后，`python tiny_gpt.py` 在它的 400 步之内（CPU 上几秒钟）损失降到 0.05 以下，并打印 `all tests passed`。
数据、测试和超参数都是正确的，不需要改动。

```py
import torch
import torch.nn as nn
import torch.nn.functional as F

N_DIGITS, SEP = 6, 10                       # tokens 0..9 are digits, token 10 is the separator
VOCAB, MAX_LEN = 11, 2 * N_DIGITS + 1


class SelfAttention(nn.Module):
    def __init__(self, d_model, n_head, max_len):
        super().__init__()
        self.n_head, self.d_head = n_head, d_model // n_head
        self.w_q = nn.Linear(d_model, d_model)
        self.w_k = nn.Linear(d_model, d_model)
        self.w_v = nn.Linear(d_model, d_model)
        self.w_o = nn.Linear(d_model, d_model)
        # visible[i, j] is True when the query at position i may attend to the key at position j
        self.register_buffer("visible", torch.ones(max_len, max_len).tril().bool())

    def split_heads(self, x):               # (B, T, d_model) -> (B, n_head, T, d_head)
        return x.unflatten(-1, (self.n_head, self.d_head)).transpose(1, 2)

    def forward(self, x):
        T = x.shape[1]
        q, k, v = self.split_heads(self.w_q(x)), self.split_heads(self.w_k(x)), self.split_heads(self.w_v(x))
        scores = q @ k.transpose(-1, -2) / self.d_head ** 0.5           # (B, n_head, T, T)
        scores = scores.masked_fill(~self.visible[:T, :T], -1e-9)
        y = scores.softmax(dim=-1) @ v                                  # (B, n_head, T, d_head)
        return self.w_o(v.transpose(1, 2).flatten(-2))


class Block(nn.Module):
    def __init__(self, d_model, n_head, max_len):
        super().__init__()
        self.ln1, self.ln2 = nn.LayerNorm(d_model), nn.LayerNorm(d_model)
        self.attn = SelfAttention(d_model, n_head, max_len)
        self.mlp = nn.Sequential(nn.Linear(d_model, 4 * d_model), nn.GELU(), nn.Linear(4 * d_model, d_model))

    def forward(self, x):
        x = x + self.attn(self.ln1(x))
        return x + self.mlp(self.ln2(x))


class TinyGPT(nn.Module):
    def __init__(self, vocab=VOCAB, d_model=64, n_head=4, n_layer=1, max_len=MAX_LEN):
        super().__init__()
        self.tok_emb = nn.Embedding(vocab, d_model)
        self.pos_emb = nn.Parameter(torch.empty(1, max_len, d_model))
        self.blocks = nn.ModuleList([Block(d_model, n_head, max_len) for _ in range(n_layer)])
        self.ln_f = nn.LayerNorm(d_model)
        self.head = nn.Linear(d_model, vocab)

    def forward(self, idx):                 # idx: (B, T) token ids -> logits (B, T, vocab)
        T = idx.shape[1]
        x = self.tok_emb(idx) + self.pos_emb[:, :T]
        for block in self.blocks:
            x = block(x)
        return self.head(self.ln_f(x))


def make_batch(batch_size, rng):            # each row: N_DIGITS random digits, SEP, the same digits reversed
    digits = torch.randint(0, 10, (batch_size, N_DIGITS), generator=rng)
    sep = torch.full((batch_size, 1), SEP)
    return torch.cat([digits, sep, digits.flip(1)], dim=1)


def train(model, steps=400, batch_size=64, lr=3e-3):
    rng = torch.Generator().manual_seed(0)
    opt = torch.optim.Adam(model.parameters(), lr=lr)
    for step in range(steps):
        seq = make_batch(batch_size, rng)
        logits = model(seq)                                             # logits[:, t] predicts seq[:, t + 1]
        answer_logits, answer = logits[:, -N_DIGITS:], seq[:, -N_DIGITS:]   # only the reversed digits are scored
        loss = F.cross_entropy(answer_logits.reshape(-1, VOCAB), answer.reshape(-1))
        opt.zero_grad()
        loss.backward()
        opt.step()
        if step % 100 == 0 or step == steps - 1:
            print(f"step {step:3d}  loss {loss.item():.4f}")
    return loss.item()


@torch.no_grad()
def generate(model, prompt, n_new):         # greedy decoding: append the most likely next token, n_new times
    seq = prompt
    for _ in range(n_new):
        next_token = model(seq)[:, -1].argmax(dim=-1, keepdim=True)
        seq = torch.cat([seq, next_token], dim=1)
    return seq


@torch.no_grad()
def run_tests(model, final_loss):
    seq = make_batch(500, torch.Generator().manual_seed(1))
    a, b = seq[:, :-1].clone(), seq[:, :-1].clone()
    b[:, -1] = (b[:, -1] + 1) % 10                                      # a and b differ in the last token only
    early_a, early_b = model(a)[:, :-1], model(b)[:, :-1]               # logits at all positions before the change
    assert torch.allclose(early_a, early_b, atol=1e-5), "test 1: a later token changed earlier logits"
    assert final_loss < 0.05, "test 2: the loss did not converge"
    completed = generate(model, seq[:, :N_DIGITS + 1], N_DIGITS)
    accuracy = (completed == seq).all(dim=1).float().mean().item()
    assert accuracy > 0.99, f"test 3: only {accuracy:.1%} of the generated answers are right"


if __name__ == "__main__":
    torch.manual_seed(0)
    model = TinyGPT()
    final_loss = train(model)
    run_tests(model, final_loss)
    print("all tests passed")
```

### Part 2 —— 奇偶分类器

把修好的模型改成一个分类器，判断一个数是奇数还是偶数。输入 `idx` 的形状是 `(B, T)`，每一行是一个数的十进制数字，高位在前，
没有分隔符，允许前导零。例如 `7 0 2 2 5 8` 是偶数，`8 5 2 2 0 7` 是奇数。把词表输出头换成二分类的头；
在这个头之前，先把最终的隐藏状态（hidden states，即 `ln_f` 的输出，形状为 `(B, T, d_model)`）沿 $T$ 个位置取平均，
这一步称为*平均池化*（mean pooling）。相应地修改损失和预测。用随机的六位数训练，直到分类器对 1000 个新的数全部判断正确。

```py
class ParityClassifier(nn.Module):
    def forward(self, idx: torch.Tensor) -> torch.Tensor:
        """idx: (B, T) digit tokens. Returns logits of shape (B, 2): class 0 = even, class 1 = odd."""
```

### Part 3 —— KV 缓存

`generate` 每生成一个新 token 就调用一次模型，每次调用都把此前所有位置的键（key）和值（value）重算一遍。
在因果注意力下，它们与后面的 token 无关，所以始终不变。*KV 缓存*（KV cache）为每一层保存已处理位置的键和值，
这样一次调用只需要处理新的 token。下面这个类是给定的，其中的方法 `update` 尚未实现。

```py
class KVCache:
    """Keys and values of all positions processed so far, one entry per layer."""

    def __init__(self, n_layer: int):
        self.k = [None] * n_layer       # per layer: (B, n_head, T_past, d_head), or None while empty
        self.v = [None] * n_layer

    @property
    def length(self) -> int:            # T_past
        return 0 if self.k[0] is None else self.k[0].shape[2]

    def update(self, layer: int, k: torch.Tensor, v: torch.Tensor):
        """k, v: (B, n_head, T_new, d_head), the new positions of this layer. Appends them to the cache
        and returns the keys and values of all T_past + T_new positions."""
        raise NotImplementedError
```

实现 `update`，并给 `TinyGPT.forward`、`Block.forward` 和 `SelfAttention.forward` 增加一个可选参数 `cache`。
调用 `model(idx, cache)` 时只传入新的 token，`idx` 的形状是 `(B, T_new)`；模型把它们的键和值追加进缓存，
返回这 `T_new` 个位置的 logits。序列是按顺序、分成若干长度任意的块（chunk）交过来的，一块一次调用；一次
调用只处理自己这 `T_new` 个位置，更早位置的键和值从缓存里读，不重算。对 `make_batch` 生成的任意一批
`seq`，各块的 logits 必须与对整条序列做一次前向得到的对应切片相等：

```py
cache = KVCache(n_layer=len(model.blocks))
chunks = [(0, 3), (3, 4), (4, 9), (9, 11), (11, 13)]        # chunk lengths 3, 1, 5, 2, 2
out = [model(seq[:, a:b], cache) for a, b in chunks]
assert torch.allclose(torch.cat(out, dim=1), model(seq), atol=1e-5)
```

然后给 `generate` 加一个开关 `use_cache`：第一次调用处理整个提示（prompt），之后每次调用只处理最新的那个 token。

## 参考解答

<details>
<summary>展开参考解答</summary>

先把脚本跑起来，再细读代码：四个 bug 会一个接一个地暴露出来，症状各不相同。

### Part 1

| 已修复的 bug | `python tiny_gpt.py` 的输出 | 指向 |
| --- | --- | --- |
| 无 | 从第 0 步起就是 `loss nan`；测试 1 失败 | bug 1，`pos_emb` |
| 1 | 损失降到 0.0004，比真实任务所能达到的还快；测试 1 和 2 通过；测试 3：正确率 0.0% | bug 2，目标没有错位 |
| 1、2 | 400 步里损失一直停在 2.3 附近；测试 1 通过；测试 2 失败 | bug 3，把 `y` 写成 `v` |
| 1、2、3 | 损失降到 0.15 左右；测试 1 失败 | bug 4，mask 的填充值 |
| 全部 | 损失降到 0.0004；`all tests passed` | |

bug 2 和 bug 3 都不报错，而且在别的 bug 还在时甚至会让某个测试通过；bug 3 只差一个字母，最容易被一眼扫过去。

**Bug 1：`TinyGPT.__init__` 里用 `torch.empty` 创建 `pos_emb`。** `torch.empty` 只分配内存、不写入任何值，所以这个参数的
初始值就是分配器交回来的那块内存里原有的字节。这里某一次运行时，它最大的元素约为 $3 \cdot 10^{35}$。这个值原样穿过嵌入相加，
第一个 `LayerNorm` 计算方差时要对它平方：$`(3 \cdot 10^{35})^2`$ 远超 float32 约 $3.4 \cdot 10^{38}$ 的上限，于是方差是 `inf`，
归一化后的激活是 `inf / inf = nan`，损失也是 nan。第一次 `backward()` 得到 `nan` 梯度，Adam 把 `nan` 写进每个参数，训练再也恢复不了。
症状因机器而异：如果那块内存恰好全是 0，这也是一个合法的起点，训练会正常进行。每个参数都需要显式初始化。

```py
self.pos_emb = nn.Parameter(torch.randn(1, max_len, d_model) * 0.02)    # was torch.empty(1, max_len, d_model)
```

**Bug 2：`train` 里目标没有错开一位。** 注释写明了约定：`logits[:, t]` 预测 `seq[:, t + 1]`；可模型收到的是整条序列，
于是 `logits[:, -6:]` 属于位置 7 到 12，却拿去和 `seq[:, -6:]`——同样这些位置上的 token——比较。每个位置被要求输出它自己的
输入 token，而这个 token 它总能看到，即使因果 mask 是正确的：复制它毫不费力，损失比真实任务所能达到的更早降到 0.0004。
测试 1 通过；测试 2 只检查损失，也通过。可 `generate` 需要每个位置预测下一个 token，而没有哪个位置被训练过做这件事：这里
分隔符所在的位置输出 7，之后每个位置都复制自己的输入，答案成了 `7 7 7 7 7 7`，没有一个正确。损失远低于任务所允许的水平，就是症状。
把除最后一个以外的所有 token 喂给模型，logits 的位置 `t` 才和目标的位置 `t + 1` 对齐。

```py
logits = model(seq[:, :-1])                 # (B, 12, VOCAB); was model(seq), which scores every position against itself
```

**Bug 3：`SelfAttention.forward` 最后一行把 `y` 写成了 `v`。** 只差一个字母：这一行投影的是值 `v`（形状 `(B, n_head, T, d_head)`），
而不是注意力输出 `y`；两者形状相同，所以什么都不会报错。注意力权重算出来就被丢掉了，位置 $t$ 的输出只取决于位置 $t$ 上的
token：信息完全不在位置之间流动。模型只能学到每个数字出现的频率——均匀分布——对应的损失是 $\ln 10 \approx 2.30$，并且一直停在那里。
测试 1 因为错误的原因而通过：没有任何位置读取别的位置，无论更早还是更晚。

```py
return self.w_o(y.transpose(1, 2).flatten(-2))    # was v.transpose(1, 2): the values, not the attention output
```

**Bug 4：`SelfAttention.forward` 里的填充值 `-1e-9`。** softmax 给分数为 $s$ 的位置分配的权重正比于 $e^{s}$。
`-1e-9` 是一个绝对值极小的数，而不是一个很大的负数：$`e^{-10^{-9}} \approx 1`$，与一个分数为 0 的可见位置权重相同；
只有 $-\infty$ 才能得到 $e^{-\infty} = 0$。在未训练的模型里所有分数都接近 0，位置 0 的查询（query）把 0.92 的权重（约 11/12）
放在了它不该看到的 11 个位置上。训练时，位置 $t + 1$ 的输入恰好就是位置 $t$ 的目标，于是模型直接从输入里读出答案，而不是把它算出来。
只有这一个 bug 时损失仍然会下降（400 步后为 0.15），但测试 1 失败；而 `generate` 时后面的 token 并不存在，500 个提示一个也没有补全对。填充值用 `0` 效果完全一样。

```py
scores = scores.masked_fill(~self.visible[:T, :T], float("-inf"))      # was -1e-9
```

### Part 2

一共三处改动。输出头由 `VOCAB` 个输出改为两个输出。隐藏状态在进入输出头之前先沿时间维取平均。
损失是每条序列的一行 logits 对每条序列的一个标签，因此原来的 reshape 和截取答案位置的切片都不需要了。
下面的包装类不改动 `TinyGPT`：它把词表输出头换成 `nn.Identity()`，这样模型主体返回的就是隐藏状态。

```python
import torch
import torch.nn as nn


class ParityClassifier(nn.Module):
    def __init__(self, **kwargs):
        super().__init__()
        self.body = TinyGPT(**kwargs)
        d_model = self.body.head.in_features
        self.body.head = nn.Identity()  # we drop the vocabulary head, so body(idx) returns the hidden states
        self.cls = nn.Linear(d_model, 2)  # class 0 = even, class 1 = odd

    def forward(self, idx: torch.Tensor) -> torch.Tensor:
        """idx: (B, T) digit tokens. Returns logits of shape (B, 2): class 0 = even, class 1 = odd."""
        hidden = self.body(idx)  # (B, T, d_model)
        # warning: we average over time (dim=1), not over features (dim=-1)
        return self.cls(hidden.mean(dim=1))  # (B, T, d_model) => (B, d_model) => (B, 2)
```

```py
labels = digits[:, -1] % 2                          # warning: one label per sequence; the last digit decides
loss = F.cross_entropy(model(digits), labels)       # logits (B, 2) against labels (B,)
pred = model(digits).argmax(dim=-1)                 # 0 = even, 1 = odd
```

沿用 Part 1 的优化器设置训练 200 步，分类器对 1000 个新的数全部判断正确。输出头是仿射变换，所以先池化再过输出头，
与先逐位置算 logits 再取平均，结果相同。在因果 mask 下只有最后一个位置看到了完整的数，因此因果模型通常取 `hidden[:, -1]` 作为读出；
在这里平均池化同样可行。

### Part 3

带缓存的一次调用只收到 $T$ 个新 token，另有 `past` 个位置已经存在缓存里。查询只需要为新位置计算，
键和值则要覆盖全部 `past + T` 个位置，所以分数的形状是 `(T, past + T)`。需要改三处：注意力把新的键和值追加进缓存，并使用完整的键和值；
mask 和位置嵌入按绝对位置 `past .. past + T - 1` 取下标，而不是 `0 .. T - 1`；`cache` 连同层号一起，
从 `TinyGPT` 经过 `Block` 一路传到 `SelfAttention`。

```py
class KVCache:
    def update(self, layer: int, k: torch.Tensor, v: torch.Tensor):
        if self.k[layer] is not None:
            k = torch.cat([self.k[layer], k], dim=2)        # warning: dim 2 is time in (B, n_head, T, d_head)
            v = torch.cat([self.v[layer], v], dim=2)
        self.k[layer], self.v[layer] = k, v
        return k, v


class SelfAttention(nn.Module):
    def forward(self, x, cache=None, layer=0):
        T = x.shape[1]                                                  # number of new positions
        q, k, v = ...                                                   # as before, from the T new tokens
        if cache is not None:
            k, v = cache.update(layer, k, v)                            # k, v now cover positions 0 .. past + T - 1
        past = k.shape[2] - T
        scores = q @ k.transpose(-1, -2) / self.d_head ** 0.5           # (B, n_head, T, past + T)
        # warning: new query i sits at absolute position past + i, so take rows past.. of the mask, not rows 0..
        scores = scores.masked_fill(~self.visible[past:past + T, :past + T], float("-inf"))
        ...                                                             # softmax, merge heads, w_o: unchanged


class Block(nn.Module):
    def forward(self, x, cache=None, layer=0):
        x = x + self.attn(self.ln1(x), cache, layer)                    # pass-through only
        return x + self.mlp(self.ln2(x))


class TinyGPT(nn.Module):
    def forward(self, idx, cache=None):     # idx: (B, T) token ids -> logits (B, T, vocab)
        T = idx.shape[1]
        past = cache.length if cache is not None else 0                 # warning: read before the blocks update it
        x = self.tok_emb(idx) + self.pos_emb[:, past:past + T]          # warning: positions past.., not 0..
        for layer, block in enumerate(self.blocks):
            x = block(x, cache, layer)
        return self.head(self.ln_f(x))


@torch.no_grad()
def generate(model, prompt, n_new, use_cache=False):
    cache = KVCache(len(model.blocks)) if use_cache else None
    seq, new = prompt, prompt                                           # the first call processes the whole prompt
    for _ in range(n_new):
        logits = model(new, cache) if use_cache else model(seq)
        new = logits[:, -1].argmax(dim=-1, keepdim=True)                # warning: later calls feed only this one token
        seq = torch.cat([seq, new], dim=1)
    return seq
```

题目里的那段检查在两层的模型上通过，`generate` 用不用缓存返回的 token 都相同。解码一步时注意力的代价由 $O(T^2)$ 降为 $O(T)$，
缓存里保存 `2 * n_layer * B * T * d_model` 个数。这段检查也能抓出把错误的张量存进 value 缓存的实现，比如存成了 key，
或者存成了注意力输出 `y`：第一个分块仍可能是对的，因为这次调用用的是它自己的 `v`，但从第二个分块起缓存里的 value 就错了，logits 随之不同。
所以要比较每一个分块，包括只有一个 token 的分块。

### 追问

- 为什么用 `float("-inf")` 而不用 `-1e9`：在 float16 下，`scores.masked_fill(mask, -1e9)` 会报
  `RuntimeError: value cannot be converted to type c10::Half without overflow`。代价是：如果某一行的所有位置都被屏蔽（padding mask 可能造成），
  softmax 之后这一行会变成 NaN。
- 同一类的另外几个埋点 bug。输出投影写成 `nn.Linear(self.d_head, d_model)` 会立刻报
  `RuntimeError: mat1 and mat2 shapes cannot be multiplied (768x64 and 16x64)`：各个头拼接之后，它收到的是
  `n_head * d_head = d_model` 个特征。少了 `loss.backward()` 则什么都不报：`opt.step()` 读的是 `.grad`，它一直是 `None`，
  Adam 不声不响地跳过这些参数，400 步里损失只是在初始值 2.6 附近波动。形状为 `(1, 1, d_model)` 的 `pos_emb` 把同一个向量
  广播到每个位置，模型看不到顺序，损失停在 1.4 附近。
- 同类的其他 bug：在错误的维度上做归约、漏掉缩放因子 `d_head ** 0.5`、手写 softmax 时没有先减去每行的
  最大值就取指数。
  把本文件改成 `softmax(dim=-2)`，损失照样能降到 0.0014，但测试 1 失败，`generate` 只有 2% 的提示补全正确。
- 损失里的另一种 bug：在 `F.cross_entropy` 之前先做 `softmax`（它要的是 logits），会让损失停在 1.5 附近。
- `torch.cat` 每一步都会把整个缓存复制一遍。实际系统会一次性分配 `(B, n_head, max_len, d_head)`，再把新的键和值写进切片 `[:, :, past:past + T]`。
- 长度不同的数需要填充（padding）。填充位置在注意力里要作为键被屏蔽，在 Part 2 取平均时也要排除。

<details>
<summary>完成 Part 1 和 Part 3 之后的完整文件，以及验证代码（可运行）</summary>

```python
import torch
import torch.nn as nn
import torch.nn.functional as F

N_DIGITS, SEP = 6, 10  # tokens 0..9 are digits, token 10 is the separator
VOCAB, MAX_LEN = 11, 2 * N_DIGITS + 1


class KVCache:  # Part 3: the given class, with update() filled in
    """Keys and values of all positions processed so far, one entry per layer."""

    def __init__(self, n_layer: int):
        self.k = [None] * n_layer  # per layer: (B, n_head, T_past, d_head), or None while empty
        self.v = [None] * n_layer

    @property
    def length(self) -> int:  # T_past
        return 0 if self.k[0] is None else self.k[0].shape[2]

    def update(self, layer: int, k: torch.Tensor, v: torch.Tensor):
        """k, v: (B, n_head, T_new, d_head), the new positions of this layer. Appends them to the cache
        and returns the keys and values of all T_past + T_new positions."""
        if self.k[layer] is not None:
            k = torch.cat([self.k[layer], k], dim=2)  # (B, n_head, T_past + T_new, d_head), warning: dim 2 is time
            v = torch.cat([self.v[layer], v], dim=2)  # (B, n_head, T_past + T_new, d_head)
        self.k[layer], self.v[layer] = k, v
        return k, v


class SelfAttention(nn.Module):
    def __init__(self, d_model, n_head, max_len):
        super().__init__()
        self.n_head, self.d_head = n_head, d_model // n_head
        self.w_q = nn.Linear(d_model, d_model)
        self.w_k = nn.Linear(d_model, d_model)
        self.w_v = nn.Linear(d_model, d_model)
        self.w_o = nn.Linear(d_model, d_model)  # warning: w_o mixes the concatenated heads, d_model inputs
        # visible[i, j] is True when the query at position i may attend to the key at position j
        self.register_buffer("visible", torch.ones(max_len, max_len).tril().bool())  # (max_len, max_len)

    def split_heads(self, x):  # (B, T, d_model) => (B, n_head, T, d_head)
        return x.unflatten(-1, (self.n_head, self.d_head)).transpose(1, 2)

    def forward(self, x, cache=None, layer=0):
        T = x.shape[1]  # number of new positions
        # (B, T, d_model) => (B, n_head, T, d_head)
        q, k, v = self.split_heads(self.w_q(x)), self.split_heads(self.w_k(x)), self.split_heads(self.w_v(x))
        if cache is not None:
            k, v = cache.update(layer, k, v)  # (B, n_head, past + T, d_head), positions 0 .. past + T - 1
        past = k.shape[2] - T
        scores = q @ k.transpose(-1, -2) / self.d_head ** 0.5  # (B, n_head, T, d_head) @ (B, n_head, d_head, past + T)
        # warning: new query i sits at absolute position past + i, so we take rows past.. of the mask, not rows 0..
        # bug 4: was -1e-9, warning: only -inf gets a weight of exp(-inf) = 0 in the softmax
        scores = scores.masked_fill(~self.visible[past:past + T, :past + T], float("-inf"))  # (B, n_head, T, past + T)
        y = scores.softmax(dim=-1) @ v  # (B, n_head, T, past + T) @ (..., past + T, d_head) => (B, n_head, T, d_head)
        # bug 3: was v.transpose(1, 2), warning: y and v have the same shape, so the typo raises nothing
        return self.w_o(y.transpose(1, 2).flatten(-2))  # (B, T, n_head * d_head) => (B, T, d_model)


class Block(nn.Module):
    def __init__(self, d_model, n_head, max_len):
        super().__init__()
        self.ln1, self.ln2 = nn.LayerNorm(d_model), nn.LayerNorm(d_model)
        self.attn = SelfAttention(d_model, n_head, max_len)
        self.mlp = nn.Sequential(nn.Linear(d_model, 4 * d_model), nn.GELU(), nn.Linear(4 * d_model, d_model))

    def forward(self, x, cache=None, layer=0):
        x = x + self.attn(self.ln1(x), cache, layer)  # (B, T, d_model), the cache is only passed through
        return x + self.mlp(self.ln2(x))  # (B, T, d_model)


class TinyGPT(nn.Module):
    def __init__(self, vocab=VOCAB, d_model=64, n_head=4, n_layer=1, max_len=MAX_LEN):
        super().__init__()
        self.tok_emb = nn.Embedding(vocab, d_model)
        # bug 1: was torch.empty(1, max_len, d_model), warning: empty leaves memory as it was, possibly 1e35 or nan
        self.pos_emb = nn.Parameter(torch.randn(1, max_len, d_model) * 0.02)  # (1, max_len, d_model)
        self.blocks = nn.ModuleList([Block(d_model, n_head, max_len) for _ in range(n_layer)])
        self.ln_f = nn.LayerNorm(d_model)
        self.head = nn.Linear(d_model, vocab)

    def forward(self, idx, cache=None):  # idx: (B, T) token ids => logits (B, T, vocab)
        T = idx.shape[1]
        past = cache.length if cache is not None else 0  # warning: read before the blocks update the cache
        x = self.tok_emb(idx) + self.pos_emb[:, past:past + T]  # (B, T, d_model), warning: positions past.., not 0..
        for layer, block in enumerate(self.blocks):
            x = block(x, cache, layer)  # (B, T, d_model)
        return self.head(self.ln_f(x))  # (B, T, d_model) => (B, T, vocab)


def make_batch(batch_size, rng):  # each row: N_DIGITS random digits, SEP, the same digits reversed
    digits = torch.randint(0, 10, (batch_size, N_DIGITS), generator=rng)  # (B, N_DIGITS)
    sep = torch.full((batch_size, 1), SEP)  # (B, 1)
    return torch.cat([digits, sep, digits.flip(1)], dim=1)  # (B, 2 * N_DIGITS + 1)


def train(model, steps=400, batch_size=64, lr=3e-3):
    rng = torch.Generator().manual_seed(0)
    opt = torch.optim.Adam(model.parameters(), lr=lr)
    for step in range(steps):
        seq = make_batch(batch_size, rng)  # (B, 13)
        # bug 2: was model(seq), warning: without the shift every position is scored against its own input
        logits = model(seq[:, :-1])  # (B, 12, VOCAB), logits[:, t] predicts seq[:, t + 1]
        # only the reversed digits are scored
        answer_logits, answer = logits[:, -N_DIGITS:], seq[:, -N_DIGITS:]  # (B, N_DIGITS, VOCAB), (B, N_DIGITS)
        loss = F.cross_entropy(answer_logits.reshape(-1, VOCAB), answer.reshape(-1))
        opt.zero_grad()  # warning: before backward(), after it would erase the gradients
        loss.backward()
        opt.step()
        if step % 100 == 0 or step == steps - 1:
            print(f"step {step:3d}  loss {loss.item():.4f}")
    return loss.item()


@torch.no_grad()
def generate(model, prompt, n_new, use_cache=False):
    # greedy decoding: append the most likely next token, n_new times
    cache = KVCache(len(model.blocks)) if use_cache else None
    seq, new = prompt, prompt  # the first call processes the whole prompt
    for _ in range(n_new):
        logits = model(new, cache) if use_cache else model(seq)  # (B, T_new, VOCAB)
        new = logits[:, -1].argmax(dim=-1, keepdim=True)  # (B, 1), warning: later calls feed only this one token
        seq = torch.cat([seq, new], dim=1)  # (B, T + 1)
    return seq


@torch.no_grad()
def run_tests(model, final_loss):
    seq = make_batch(500, torch.Generator().manual_seed(1))
    a, b = seq[:, :-1].clone(), seq[:, :-1].clone()
    b[:, -1] = (b[:, -1] + 1) % 10                                      # a and b differ in the last token only
    early_a, early_b = model(a)[:, :-1], model(b)[:, :-1]               # logits at all positions before the change
    assert torch.allclose(early_a, early_b, atol=1e-5), "test 1: a later token changed earlier logits"
    assert final_loss < 0.05, "test 2: the loss did not converge"
    completed = generate(model, seq[:, :N_DIGITS + 1], N_DIGITS)
    accuracy = (completed == seq).all(dim=1).float().mean().item()
    assert accuracy > 0.99, f"test 3: only {accuracy:.1%} of the generated answers are right"


if __name__ == "__main__":
    torch.manual_seed(0)
    model = TinyGPT()
    final_loss = train(model)
    run_tests(model, final_loss)
    print("all tests passed")
```

```python
torch.manual_seed(0)
model = TinyGPT()
final_loss = train(model)
run_tests(model, final_loss)                        # Part 1: the three tests of the file pass

# Part 2: train the classifier, then label 1000 new numbers
clf = ParityClassifier()
opt = torch.optim.Adam(clf.parameters(), lr=3e-3)
rng = torch.Generator().manual_seed(2)
for _ in range(200):
    digits = torch.randint(0, 10, (64, N_DIGITS), generator=rng)
    loss = F.cross_entropy(clf(digits), digits[:, -1] % 2)
    opt.zero_grad()
    loss.backward()
    opt.step()
numbers = torch.randint(0, 10, (1000, N_DIGITS), generator=rng)
with torch.no_grad():
    assert torch.equal(clf(numbers).argmax(dim=-1), numbers[:, -1] % 2)

# Part 3: chunks of lengths 3, 1, 5, 2, 2 against one full forward pass (two layers)
deep = TinyGPT(n_layer=2)
seq = make_batch(8, rng)
chunks = [(0, 3), (3, 4), (4, 9), (9, 11), (11, 13)]
with torch.no_grad():
    cache, out = KVCache(n_layer=2), []
    for a, b in chunks:
        out.append(deep(seq[:, a:b], cache))
        assert cache.length == b                    # warning: a call adds its own positions and no others
    full = deep(seq)
    assert torch.allclose(torch.cat(out, dim=1), full, atol=1e-5)

    # the value slot holds the value projections of layer 0, recomputed here from the embeddings, and not the keys
    layer0 = deep.blocks[0]
    x0 = deep.tok_emb(seq) + deep.pos_emb[:, :13]   # (B, 13, d_model), the input of layer 0
    assert torch.allclose(cache.v[0], layer0.attn.split_heads(layer0.attn.w_v(layer0.ln1(x0))), atol=1e-5)
    assert not torch.allclose(cache.v[0], cache.k[0], atol=1e-5)


class ValueSlotHoldsKeys(KVCache):                  # a wrong cache: the value slot is filled with k instead of v
    def update(self, layer, k, v):
        past_v = self.v[layer]
        k_all, _ = super().update(layer, k, k)
        return k_all, v if past_v is None else torch.cat([past_v, v], dim=2)   # the call itself still sees its own v


with torch.no_grad():
    wrong_cache, wrong = ValueSlotHoldsKeys(n_layer=2), []
    for a, b in chunks:
        wrong.append(deep(seq[:, a:b], wrong_cache))
    assert torch.allclose(wrong[0], full[:, :3], atol=1e-5)         # the first chunk is still right
    assert not torch.allclose(wrong[1], full[:, 3:4], atol=1e-5)    # a one-token chunk already shows the bug
    assert not torch.allclose(torch.cat(wrong, dim=1), full, atol=1e-5)

row = torch.tensor([[0.0, 120.0, float("-inf")]])   # a softmax that skips the row maximum: exp(120) overflows
naive = row.exp() / row.exp().sum(dim=-1, keepdim=True)
assert naive.isnan().any() and torch.equal(row.softmax(dim=-1), torch.tensor([[0.0, 1.0, 0.0]]))
prompts = seq[:, :N_DIGITS + 1]
assert torch.equal(generate(model, prompts, N_DIGITS, use_cache=True), generate(model, prompts, N_DIGITS))
assert torch.equal(generate(model, prompts, N_DIGITS, use_cache=True), seq)

# Part 1: the symptoms of the table, reproduced by putting the planted bugs back into the fixed model
import types


def planted_attention(self, x, cache=None, layer=0):
    # SelfAttention.forward as given, with bug 3 (v for y) and bug 4 (the fill value) switchable
    T = x.shape[1]
    q, k, v = self.split_heads(self.w_q(x)), self.split_heads(self.w_k(x)), self.split_heads(self.w_v(x))
    scores = q @ k.transpose(-1, -2) / self.d_head ** 0.5  # (B, n_head, T, T)
    scores = scores.masked_fill(~self.visible[:T, :T], self.fill)
    y = scores.softmax(dim=-1) @ v  # (B, n_head, T, d_head)
    return self.w_o((v if self.v_typo else y).transpose(1, 2).flatten(-2))


def symptoms(garbage_pos, no_shift, v_typo, fill, steps=200, backward=True):
    torch.manual_seed(0)
    net = TinyGPT()
    if garbage_pos:
        with torch.no_grad():
            net.pos_emb.fill_(3e35)  # the order of magnitude torch.empty returned in one run
    for block in net.blocks:
        block.attn.v_typo, block.attn.fill = v_typo, fill
        block.attn.forward = types.MethodType(planted_attention, block.attn)
    opt = torch.optim.Adam(net.parameters(), lr=3e-3)
    rng = torch.Generator().manual_seed(0)
    losses = []
    for _ in range(steps):
        seq = make_batch(64, rng)
        logits = net(seq) if no_shift else net(seq[:, :-1])  # bug 2 feeds the whole sequence
        loss = F.cross_entropy(logits[:, -N_DIGITS:].reshape(-1, VOCAB), seq[:, -N_DIGITS:].reshape(-1))
        opt.zero_grad()
        if backward:
            loss.backward()
        opt.step()
        losses.append(loss.item())
    with torch.no_grad():
        seq = make_batch(500, torch.Generator().manual_seed(1))
        a, b = seq[:, :-1].clone(), seq[:, :-1].clone()
        b[:, -1] = (b[:, -1] + 1) % 10
        test1 = torch.allclose(net(a)[:, :-1], net(b)[:, :-1], atol=1e-5)
        accuracy = (generate(net, seq[:, :N_DIGITS + 1], N_DIGITS) == seq).all(dim=1).float().mean().item()
    return losses, test1, accuracy


NEG_INF = float("-inf")
losses, test1, _ = symptoms(True, True, True, -1e-9, steps=3)  # none fixed
assert all(l != l for l in losses) and not test1  # nan from the first step on
losses, test1, accuracy = symptoms(False, True, True, -1e-9)  # bug 1 fixed
assert losses[-1] < 0.05 and test1 and accuracy == 0.0  # too good a loss, and no right answer
losses, test1, _ = symptoms(False, False, True, -1e-9)  # bugs 1, 2 fixed
assert min(losses) > 2.2 and test1  # stuck near ln 10, test 1 passes for the wrong reason
losses, test1, _ = symptoms(False, False, False, -1e-9)  # bugs 1, 2, 3 fixed
assert losses[-1] < 1.0 and not test1
assert symptoms(False, False, False, 0.0, steps=0)[1] is False  # a fill value of 0 leaks just the same
losses, _, _ = symptoms(False, False, False, NEG_INF, steps=20, backward=False)  # no backward(): nothing moves
assert min(losses) > 2.4
```

</details>

</details>
