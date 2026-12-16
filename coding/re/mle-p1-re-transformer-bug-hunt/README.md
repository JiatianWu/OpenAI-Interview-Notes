# Transformer Bug Hunt

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Debugging · PyTorch | ★★★★☆ | Medium | MLE · RS · RE | transformer, debugging, kv-cache, pytorch | 4 bugs + 2 follow-ups |
<!-- meta:end -->

## Problem

The file `tiny_gpt.py` below implements a small decoder-only Transformer in PyTorch and trains it to
reverse a string of digits.

A training sequence has 13 tokens: six random digits (tokens `0` to `9`), the separator token `10`, and
the same six digits in reverse order.

```text
position   0  1  2  3  4  5   6   7  8  9 10 11 12
token      7  0  2  2  5  8  10   8  5  2  2  0  7
```

The model receives the first 12 tokens and outputs, at every position $t$, the logits for the token at
position $t + 1$. Self-attention is *causal*: position $t$ may attend to positions $\le t$ only. The loss
is the cross-entropy over the last six targets, which are the reversed digits. `run_tests` checks three
things:

1. changing the last input token leaves the logits at all earlier positions unchanged;
2. the final training loss is below 0.05;
3. given the six digits and the separator, greedy decoding with `generate` completes more than 99% of
   500 new sequences without a single wrong token.

### Part 1 — Find and fix four bugs

The file contains four bugs: one in the set-up of the positional embedding, two in
`SelfAttention.forward`, and one in the training loop. Each is a single wrong line, and one of them is a
one-character typo. For each bug, give its location, explain what it does to training or to the output
and why, and fix it. With all four fixed,
`python tiny_gpt.py` reaches a loss below 0.05 within its 400 steps (a few seconds on a CPU) and prints
`all tests passed`. The data, the tests and the hyperparameters are correct and need no change.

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

### Part 2 — Odd/even classifier

Turn the fixed model into a classifier that labels a number as odd or even. The input `idx` of shape
`(B, T)` holds the decimal digits of each number, most significant digit first, without a
separator; leading zeros are allowed. For example, `7 0 2 2 5 8` is even and `8 5 2 2 0 7` is odd.
Replace the vocabulary head with a two-class head. Before that head, average the final hidden states
(the output of `ln_f`, of shape `(B, T, d_model)`) over the $T$ positions, which is called *mean
pooling*. Change the loss and the prediction to match. Train on random six-digit numbers until the
classifier labels 1000 new numbers without an error.

```py
class ParityClassifier(nn.Module):
    def forward(self, idx: torch.Tensor) -> torch.Tensor:
        """idx: (B, T) digit tokens. Returns logits of shape (B, 2): class 0 = even, class 1 = odd."""
```

### Part 3 — KV cache

`generate` calls the model once per new token, and every call recomputes the keys and values of all
earlier positions. Under causal attention they do not depend on later tokens, so they never change. A
*KV cache* stores, for every layer, the keys and values of the positions processed so far, so that a
call only has to process the new tokens. The class below is given, and its method `update` is missing.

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

Implement `update`, and add an optional argument `cache` to `TinyGPT.forward`, `Block.forward` and
`SelfAttention.forward`. A call `model(idx, cache)` receives only the new tokens `idx` of shape
`(B, T_new)`, appends their keys and values to the cache, and returns the logits of these `T_new`
positions. A sequence is handed over as chunks of arbitrary lengths, in order, one call per chunk, and
a call processes its own `T_new` positions only: the keys and values of the earlier positions are read
from the cache, never recomputed. For any batch `seq` from `make_batch`, the logits of the chunks must
equal the matching slices of a forward pass over the whole sequence:

```py
cache = KVCache(n_layer=len(model.blocks))
chunks = [(0, 3), (3, 4), (4, 9), (9, 11), (11, 13)]        # chunk lengths 3, 1, 5, 2, 2
out = [model(seq[:, a:b], cache) for a, b in chunks]
assert torch.allclose(torch.cat(out, dim=1), model(seq), atol=1e-5)
```

Then give `generate` a flag `use_cache`: the first call processes the prompt, and every later call
processes only the newest token.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Run the script before reading it closely: the four bugs surface one after another, each with its own
symptom.

### Part 1

| Bugs fixed so far | Output of `python tiny_gpt.py` | Points to |
| --- | --- | --- |
| none | `loss nan` from step 0 on; test 1 fails | bug 1, `pos_emb` |
| 1 | the loss reaches 0.0004, faster than the real task allows; tests 1 and 2 pass; test 3: 0.0% right | bug 2, targets not shifted |
| 1, 2 | the loss stays near 2.3 for all 400 steps; test 1 passes; test 2 fails | bug 3, `v` for `y` |
| 1, 2, 3 | the loss falls to about 0.15; test 1 fails | bug 4, mask value |
| all | the loss reaches 0.0004; `all tests passed` | |

Bugs 2 and 3 raise nothing and, while other bugs are present, even make a test pass; bug 3, a single
letter, is the one most easily read past.

**Bug 1: `torch.empty` for `pos_emb` in `TinyGPT.__init__`.** `torch.empty` allocates the tensor without
writing to it, so the parameter starts as whatever bytes the allocator hands back. In one run here its
largest entry was about $3 \cdot 10^{35}$. That value passes through the embedding sum unchanged, and the
first `LayerNorm` squares it to compute a variance: $(3 \cdot 10^{35})^2$ is far above the float32 maximum of
about $3.4 \cdot 10^{38}$, so the variance is `inf`, the normalised activations are `inf / inf = nan`, and
so is the loss. The first `backward()` then gives `nan` gradients, and Adam writes `nan` into every
parameter, so training never recovers. The symptom depends on the machine: memory that happens to be zero is
a valid start and trains normally. Every parameter needs an explicit initialisation.

```py
self.pos_emb = nn.Parameter(torch.randn(1, max_len, d_model) * 0.02)    # was torch.empty(1, max_len, d_model)
```

**Bug 2: the targets are not shifted in `train`.** The comment states the contract, `logits[:, t]` predicts
`seq[:, t + 1]`, but the model is fed the whole sequence, so `logits[:, -6:]` belongs to positions 7 to 12 and is
scored against `seq[:, -6:]`, the tokens at those same positions. Each position is asked for its own input token,
which it always sees, even under a correct causal mask: copying it is trivial and the loss drops to 0.0004 sooner
than the real task could. Test 1 passes, because bug 3, still in place, keeps every position from reading any
other, and test 2 passes too, since only the loss is checked. `generate`, though, needs each position to predict
the next token, which no position was trained to do. It appends each prediction to the sequence and feeds it back,
so a model that copies its input repeats the first token it emits: here the separator position emits a 7, and the
answers read `7 7 7 7 7 7`, not one of them right. A loss far below what the task allows is the symptom. Feeding
all tokens but the last one makes logits position `t` and target position `t + 1` line up.

```py
# logits[:, t] must predict seq[:, t + 1]: we feed positions 0..11, so logits[:, -6:] covers positions 6..11
# and is scored against seq[:, -6:], positions 7..12, one token ahead each
logits = model(seq[:, :-1])                 # (B, 12, VOCAB); was model(seq), which scores every position against itself
```

**Bug 3: `v` instead of `y` in the last line of `SelfAttention.forward`.** One letter: the line projects the values
`v` of shape `(B, n_head, T, d_head)` instead of the attention output `y`, which has the same shape, so nothing
fails. The attention weights are computed and thrown away, and the output at position $t$ is a function of the
token at $t$ alone: no information moves between positions. The digits are drawn independently, so the token at
$t$ says nothing about the token at $t + 1$ that it must predict, and the best such a model can do is to give the
ten digits equal probability, a loss of $\ln 10 \approx 2.30$; it stays there. Test 1 passes for the wrong reason:
no position reads any other, earlier or later.

```py
return self.w_o(y.transpose(1, 2).flatten(-2))    # was v.transpose(1, 2): the values, not the attention output
```

**Bug 4: the fill value `-1e-9` in `SelfAttention.forward`.** Softmax gives a position with score $s$ a
weight proportional to $e^{s}$. `-1e-9` is a tiny number, not a large negative one:
$e^{-10^{-9}} \approx 1$, the weight of a visible position with score 0, and only $-\infty$ gives
$e^{-\infty} = 0$. In the untrained model, where all scores are near 0, the query at position 0 puts 0.92
of its weight, about 11/12, on the 11 positions it must not see. During training the input at position
$t + 1$ is exactly the target of position $t$, so the model reads the answer instead of computing it.
With this bug alone the loss still falls (0.15 after 400 steps), but test 1 fails, and `generate`, where
no later tokens exist, completes 0 of 500 prompts. A fill value of `0` does exactly the same.

```py
# softmax gives score s a weight proportional to exp(s), and only exp(-inf) = 0 gives a hidden key no weight:
# exp(-1e-9) ~ 1 = exp(0), the weight of a visible score 0, so in the untrained model (T = 12, all scores
# near 0) a fill of -1e-9 lets query 0 put about 11/12 of its weight on the 11 keys it must not see
scores = scores.masked_fill(~self.visible[:T, :T], float("-inf"))      # was -1e-9
```

### Part 2

**Three edits.** The classifier keeps the body of `TinyGPT` and changes what comes after it:

1. The head has two outputs, one per class, instead of `VOCAB`.
2. The hidden states, of shape `(B, T, d_model)`, are averaged over the time dimension (`dim=1`) before the head,
   which leaves one vector, and so one row of logits, per sequence.
3. The loss compares that row with one label per sequence, so the reshaping and the slicing of answer positions
   disappear. The label is `digits[:, -1] % 2`: a number is $10q + d$ with $d$ its last digit, and $10q$ is even,
   so the number is odd exactly when $d$ is.

The wrapper below leaves `TinyGPT` untouched: it replaces the vocabulary head with `nn.Identity()`, so that the body
returns the hidden states.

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
        # we pool, then apply the affine head cls(h) = h @ W^T + b, with h_t = hidden[:, t]:
        #   cls(mean_t h_t) = ((1 / T) * sum_t h_t) @ W^T + b
        #   = (1 / T) * sum_t (h_t @ W^T + b)    ((1 / T) * sum_t b = b)
        #   = mean_t cls(h_t): pooling before the head equals averaging the per-position logits
        # warning: we average over time (dim=1), not over features (dim=-1)
        return self.cls(hidden.mean(dim=1))  # (B, T, d_model) => (B, d_model) => (B, 2)
```

```py
clf = ParityClassifier()
labels = digits[:, -1] % 2                          # warning: one label per sequence; the last digit decides
loss = F.cross_entropy(clf(digits), labels)         # logits (B, 2) against labels (B,)
pred = clf(digits).argmax(dim=-1)                   # 0 = even, 1 = odd
```

After 200 steps with the optimiser settings of Part 1 the classifier labels 1000 new numbers without an error.

**Pooling before the head.** The head is affine, $h \mapsto h W^\top + b$, and the weights $1/T$ of a mean sum to 1,
so the head applied to the mean of the hidden states gives the mean of the logits it gives at each position:
pooling before the head equals averaging the per-position logits.

**Why mean pooling works.** Under the causal mask only the last position sees the whole number, which is why causal
models are usually read out at `hidden[:, -1]`. Mean pooling works here as well, because the parity depends only on
the last digit, which is the last position's own input token. In the trained classifier the last position's two
logits differ by more than 20 in favour of the right class on each of the 1000 test numbers, while the five earlier
positions, which cannot see the last digit, are right only about half of the time and their logits differ by less
than 6, so the average follows the last position.

### Part 3

**The idea.** Under the causal mask the keys and values of a position depend only on the tokens up to it, so once
computed they never change. A call with a cache therefore receives only the $T$ new tokens, while the keys and
values of the `past` earlier positions are already stored. Queries are needed for the new positions only, since the
logits of the earlier positions were returned by earlier calls; keys and values are needed for all `past + T`
positions, since every new query attends to all the positions up to its own. So the scores have shape
`(T, past + T)`.

**What changes.**

1. `KVCache.update` appends the new keys and values of its layer along the time axis (`dim=2`) and returns the full
   ones, which the attention then uses.
2. The positional embedding and the mask are indexed by the absolute positions `past .. past + T - 1` of the new
   tokens instead of `0 .. T - 1`: the new query `i` sits at position `past + i`, so the call adds
   `pos_emb[:, past:past + T]` and takes the rows `past .. past + T - 1` of `visible`.
3. `cache`, together with the layer index, is passed from `TinyGPT` through `Block` down to `SelfAttention`.

**Where `past` comes from.** It is the number of positions stored before this call, and the code reads it in two
places. `TinyGPT.forward` reads `past = cache.length` before the blocks run, since layer 0 updates the cache as soon
as it runs. `SelfAttention.forward` takes `past = k.shape[2] - T` from its own layer's keys after the update, and
must not read `cache.length`, which looks at layer 0: by the time layer 1 runs, layer 0 has already added the `T`
new positions, so `cache.length` is `past + T` there, and a one-layer model would hide the mistake. The chunks of
the statement on a two-layer model:

```text
chunk      T   past   new positions   scores    mask                  cache.length when layer 0 runs, layer 1 runs
(0, 3)     3     0    0 .. 2          (3, 3)    visible[0:3, :3]      0, 3
(3, 4)     1     3    3               (1, 4)    visible[3:4, :4]      3, 4
(4, 9)     5     4    4 .. 8          (5, 9)    visible[4:9, :9]      4, 9
(9, 11)    2     9    9 .. 10         (2, 11)   visible[9:11, :11]    9, 11
(11, 13)   2    11    11 .. 12        (2, 13)   visible[11:13, :13]   11, 13
```

```py
class KVCache:
    def update(self, layer: int, k: torch.Tensor, v: torch.Tensor):
        """k, v: (B, n_head, T_new, d_head), the new positions of this layer. Appends them to the cache
        and returns the keys and values of all T_past + T_new positions."""
        if self.k[layer] is not None:
            k = torch.cat([self.k[layer], k], dim=2)        # warning: dim 2 is time in (B, n_head, T, d_head)
            v = torch.cat([self.v[layer], v], dim=2)
        self.k[layer], self.v[layer] = k, v
        return k, v


class SelfAttention(nn.Module):
    def forward(self, x, cache=None, layer: int | None = None):
        """x: (B, T, d_model) new hidden states; returns causal attention output (B, T, d_model),
        updating cache at layer if given (raises ValueError if cache is set without layer)."""
        T = x.shape[1]                                                  # number of new positions
        q, k, v = ...                                                   # as before, from the T new tokens
        if cache is not None:
            if layer is None:
                raise ValueError("layer index is required when cache is provided")
            k, v = cache.update(layer, k, v)                            # k, v now cover positions 0 .. past + T - 1
        # warning: derive past from this layer's k, NOT cache.length -- cache.length reads layer 0, which is
        # already updated to past + T by the time layer >= 1 runs (passes n_layer=1, silently breaks n_layer >= 2)
        past = k.shape[2] - T
        scores = q @ k.transpose(-1, -2) / self.d_head ** 0.5           # (B, n_head, T, past + T)
        # warning: new query i sits at absolute position past + i, so take rows past.. of the mask, not rows 0..
        scores = scores.masked_fill(~self.visible[past:past + T, :past + T], float("-inf"))
        ...                                                             # softmax, merge heads, w_o: unchanged


class Block(nn.Module):
    def forward(self, x, cache=None, layer: int | None = None):
        x = x + self.attn(self.ln1(x), cache, layer)                    # pass-through only
        return x + self.mlp(self.ln2(x))


class TinyGPT(nn.Module):
    def forward(self, idx, cache=None):     # idx: (B, T) token ids -> logits (B, T, vocab)
        """idx: (B, T) token ids. Returns next-token logits (B, T, vocab); when cache is given,
        offsets positions by cache.length and appends each layer's keys and values to cache."""
        T = idx.shape[1]
        past = cache.length if cache is not None else 0                 # warning: read before the blocks update it
        x = self.tok_emb(idx) + self.pos_emb[:, past:past + T]          # warning: positions past.., not 0..
        for layer, block in enumerate(self.blocks):
            x = block(x, cache, layer)
        return self.head(self.ln_f(x))


@torch.no_grad()
def generate(model, prompt, n_new, use_cache=False):
    """Greedily appends n_new tokens to prompt and returns the full sequence; with use_cache=True,
    prefills prompt once into a KVCache and decodes one token per step."""
    cache = KVCache(len(model.blocks)) if use_cache else None
    seq, new = prompt, prompt                                           # the first call processes the whole prompt
    for _ in range(n_new):
        logits = model(new, cache) if use_cache else model(seq)
        new = logits[:, -1].argmax(dim=-1, keepdim=True)                # warning: later calls feed only this one token
        seq = torch.cat([seq, new], dim=1)
    return seq
```

**Checks.** The check of the statement passes on a two-layer model, and `generate`, which feeds the whole prompt in
its first call and only the newest token in every later one, returns the same tokens with and without the cache.
The check also catches a cache that stores the wrong tensor in its value slot, such as the keys or the attention
output `y`: the first chunk can still be right, because the call attends to its own `v`, but from the second chunk
on the cached values are wrong and the logits differ. This is why every chunk is compared, one-token chunks
included.

**Cost.** In one decoding step the attention compares one new query with the `past + 1` keys, $O(T)$ dot products
for a sequence of length $T$, instead of all $T$ queries with all $T$ keys, $O(T^2)$; the projections and the MLP
also run on one position instead of $T$. The cache holds a key and a value of `n_head * d_head = d_model` numbers
for every layer, sequence and position, `2 * n_layer * B * T * d_model` numbers in all.

### Follow-ups

- `float("-inf")` rather than `-1e9`: in float16, `scores.masked_fill(mask, -1e9)` raises
  `RuntimeError: value cannot be converted to type c10::Half without overflow`. In exchange, a fully
  masked row, which padding masks can produce, becomes NaN under softmax.
- Three more planted bugs of the same kind. An output projection built as `nn.Linear(self.d_head, d_model)`
  fails at once with `RuntimeError: mat1 and mat2 shapes cannot be multiplied (768x64 and 16x64)`: after
  the heads are merged it receives `n_head * d_head = d_model` features. A missing `loss.backward()` raises
  nothing: `opt.step()` reads `.grad`, which stays `None`, Adam skips such parameters silently, and the
  loss only fluctuates around its initial 2.6 for all 400 steps. A `pos_emb` of shape `(1, 1, d_model)`
  broadcasts one vector to every position, so the model sees no order and the loss stalls near 1.4.
- Other bugs of the same kind: a reduction over the wrong axis, a missing scale factor `d_head ** 0.5`, a
  hand-written softmax that exponentiates the scores without subtracting each row's maximum first. With
  `softmax(dim=-2)` this file still reaches a loss of 0.0014, yet test 1
  fails and `generate` gets 2% of the prompts right.
- Another loss bug: applying `softmax` before `F.cross_entropy`, which takes logits, leaves the loss
  near 1.5.
- `torch.cat` copies the whole cache at every step. Production code allocates
  `(B, n_head, max_len, d_head)` once and writes into the slice `[:, :, past:past + T]`.
- Numbers of different lengths need padding. Padded positions are then masked as keys and left out of
  the mean of Part 2.

<details>
<summary>The complete file after Parts 1 and 3, and the checks (runnable)</summary>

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

    def forward(self, x, cache=None, layer: int | None = None):
        T = x.shape[1]  # number of new positions
        # (B, T, d_model) => (B, n_head, T, d_head)
        q, k, v = self.split_heads(self.w_q(x)), self.split_heads(self.w_k(x)), self.split_heads(self.w_v(x))
        if cache is not None:
            if layer is None:
                raise ValueError("layer index is required when cache is provided")
            k, v = cache.update(layer, k, v)  # (B, n_head, past + T, d_head), positions 0 .. past + T - 1
        # warning: derive past from this layer's k, NOT cache.length -- cache.length reads layer 0, which is
        # already updated to past + T by the time layer >= 1 runs (passes n_layer=1, silently breaks n_layer >= 2)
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

    def forward(self, x, cache=None, layer: int | None = None):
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


def planted_attention(self, x, cache=None, layer=None):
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
