# ML 编程题破题心法

这份笔记扫了 `coding/` 下 17 道机器学习与概率题的题面和参考解答：15 道 ML 编程题，加上 2 道概率口述推导题。它总结这类题考什么、怎么拆、哪些写法和坑反复出现。通用编程题见 [通用编程题破题心法](PLAYBOOK.zh.md)，每道题的复习优先级见 [题目优先级清单](PRIORITY.zh.md)。

- [一页纸版本](#一页纸版本)
- [1. 先认清这类题](#1-先认清这类题)
- [2. 破题六步](#2-破题六步)
- [3. 动手前先问的问题](#3-动手前先问的问题)
- [4. 题型地图](#4-题型地图)
- [5. 核心技能与常用写法](#5-核心技能与常用写法)
- [6. 找 bug：从症状到原因](#6-找-bug从症状到原因)
- [7. 反复出现的坑](#7-反复出现的坑)
- [8. 追问的方向](#8-追问的方向)
- [9. 按题型刷题的路线](#9-按题型刷题的路线)

## 一页纸版本

1. **先把形状写出来**：每个张量在每一步的形状都写在注释里，先用两三个元素的小例子手算对上。
2. **数值稳定三件事**：指数之前减去最大值；损失在对数域里算，不要先 softmax 再取 log；掩码填 `-inf`，并想好整行都被遮住时怎么办。
3. **先写朴素正确版，再向量化**：按定义写循环，向量化之后和它对拍；手写的梯度和有限差分或 `torch.autograd` 对拍。
4. **找 bug 先看症状**：loss 一开始就是 `nan`、低得不合理、卡在 `ln(V)`、所有样本行为一样，各自指向一类 bug。修好一个，症状会变，再看下一个。
5. **说清楚复杂度、内存和精度**：哪个中间张量最大，能不能分块或流式计算，累加用什么精度。

## 1. 先认清这类题

对这 17 道题的统计：

- 题型分布：从零实现基础算子 5 道，推导加手写反向 2 道，训练代码找 bug 2 道（另有 1 道的最后一个 Part 也是找 bug），读代码与扩展 1 道，pandas 数据分析 2 道，统计指标与参数估计 3 道，概率口述推导 2 道。
- 面向的岗位主要是 RE、MLE、RS；平均 3 个 Part 左右。
- 和通用编程题不同，这类题很少考“有状态的类如何演进”，而是考五件事：
  1. **数学对不对**：损失、梯度、估计量要能推导出来。
  2. **数值稳不稳**：输入很大（比如 logits 到 1000）、全遮住、低精度时不出 `inf` 和 `nan`。
  3. **形状和广播对不对**：很多 bug 形状完全正确、不报错，只是结果错了。
  4. **熟不熟悉框架约定**：`nn.Linear` 存的是 `(out, in)` 的权重；`F.cross_entropy` 接收 logits；`zero_grad` 和 `detach` 放在哪里。
  5. **统计判断**：小样本怎么平滑、不平衡数据用什么指标、重尾分布为什么不能用均值。

## 2. 破题六步

1. **写出数学定义，标出每个量的形状**，确认约定（见第 3 节）。
2. **先写朴素版**：按定义写循环，哪怕很慢；在小例子上手算对上。
3. **再写向量化、稳定化的版本**：减最大值、对数域、广播、`einsum` 或 `take_along_axis`；每一行都写形状注释。
4. **对拍**：随机输入下和朴素版、PyTorch 的参考实现或有限差分梯度比较，精度用 `float64`；专门测极端情况：logits 为 1000、全部被遮住、长度为 1、`T == V` 这种方阵。
5. **讲复杂度、内存和精度**：最大的中间张量是什么；内存放不下时怎么分块或流式计算；`float16` 和 `float32` 下会出什么问题。
6. **找 bug 的题**：先跑起来看症状，按数据、前向、损失、反向、优化器逐段定位；每修一个 bug，写一个不训练也能失败的测试。

## 3. 动手前先问的问题

除了两道找 bug 题是先跑脚本看症状，其余题目的参考解答开头都在确认约定，问题集中在这几类：

| 类别 | 典型问题 | 题目里的例子 |
| --- | --- | --- |
| 输入约定 | 输入是 logits 还是概率？权重按 `x @ w` 还是 `x @ W.T` 用？一次一个样本还是一个批量？ | 交叉熵（假定输入是 logits）；多头注意力（`x @ w`，而 PyTorch 的 `nn.Linear` 存的是转置）；1-NN（一个查询还是 `(m, d)` 的批量） |
| 归约与分母 | 平均时分母是全部位置还是未被遮住的位置？全部被遮住时返回 0 还是 `nan`？按 token 平均还是按序列平均？ | 交叉熵（全遮住返回 `0.0`，PyTorch 在同样情况下返回 `nan`） |
| 定义里没说死的细节 | 平局怎么处理？分箱边界哪边闭合？余数怎么分？标签平滑分给全部 V 类还是其余 V − 1 类？ | 自适应校准误差；交叉熵的标签平滑；1-NN 的平局规则 |
| 精度与资源限制 | 累加必须用 `float64` 吗？“不用循环”是否也不允许列表推导和 `np.vectorize`？数据放得进内存吗？ | 流式熵；1-NN |
| 模型与统计假设 | 样本相互独立吗？哪些参数未知？分布的形状已知吗？ | 重启截断阈值（各次运行独立）；灯塔（只有 `x0` 未知）；点光源（方向在整个圆上均匀，约一半光子不落地） |
| 评估目标 | 用哪个指标决定好坏？最多能丢掉多少数据？ | 含噪标注者（用类别 1 的 F1；清洗后保留多少数据） |
| 随机性 | “可复现”指什么？每个 epoch 的顺序要不要不同？ | 小批量数据加载器（同一个种子得到同一串批次，但相邻 epoch 的顺序必须不同） |

概率推导题还有一个固定要求：给出的每个数，都要说明它是精确值、渐近极限还是模拟估计；如果是一个界，还要说清楚它对所有分布都成立、是最坏情况下的精确值，还是只对某个已知分布成立。

## 4. 题型地图

| 题型 | 代表题 | 核心技能 | 典型升级 | 最容易错的地方 |
| --- | --- | --- | --- | --- |
| 从零实现基础算子 | [交叉熵](re/mle-p3-re-cross-entropy-loss/README.zh.md)、[多头自注意力](re/mle-p4-re-multi-head-attention/README.zh.md)、[流式熵](re/mle-p1-re-streaming-entropy/README.zh.md)、[1-NN 写成 Wx+b](re/mle-p1-re-numpy-1nn-affine/README.zh.md)、[小批量数据加载器](re/mle-p4-re-mini-batch-data-loader/README.zh.md) | 稳定的 softmax 和 log-softmax、广播、掩码 | 加掩码、标签平滑、手写梯度；单头变多头；分块和在线计算 | `keepdims`；归一化的轴；掩码填 `-1e-9`；`log(0)` |
| 推导加手写反向 | [前缀矩阵连乘](re/mle-p1-re-autograd-hillis-steele/README.zh.md)、[分片矩阵乘法](re/mle-p3-re-sharded-matmul-backprop/README.zh.md) | 链式法则；梯度形状与参数一致；梯度累加 | 不用 autograd 手写反向；并行扫描；按设备切分并通信 | 原地写入破坏计算图；矩阵乘法不交换；漏了累加；对设备求和时轴顺序错 |
| 训练代码找 bug | [Transformer 找 bug](re/mle-p1-re-transformer-bug-hunt/README.zh.md)、[强化学习训练循环找 bug](re/mle-p4-re-rl-training-debug/README.zh.md)、分片矩阵乘法 Part 3 | 读症状、逐个修、每个 bug 写一个测试 | 修完再加功能：分类头、KV cache | 只盯着 loss；一个 bug 掩盖另一个 |
| 读代码与向量化 | [PyTorch 读代码与扩展](re/mle-p4-re-pytorch-code-reading/README.zh.md) | 追踪数据流与形状；分析复杂度；去掉 Python 循环 | 加新方法；把循环改成索引运算 | 先算全部组合再遮住，中间张量占 `O(N·A·C)` 内存；返回类型不对 |
| pandas 数据分析 | [含噪标注者](re/mle-p1-re-noisy-annotators/README.zh.md)、[按标注质量给标注者排名](re/mle-p4-re-mislabeling-annotator/README.zh.md) | `groupby`；去重时取最新一条；同伴一致性；平滑 | 没有金标准时怎么评估；用 EM 估计混淆矩阵 | 没去掉自己那一票；只看准确率；小样本不平滑 |
| 统计指标与参数估计 | [自适应校准误差](re/mle-p3-re-adaptive-calibration-error/README.zh.md)、[点光源](re/mle-p3-re-light-source-mle/README.zh.md)、[重启截断阈值](re/p4-re-restart-cutoff-from-samples/README.zh.md) | 分箱；温度缩放；最大似然加牛顿法；KS 检验；排序加前缀和 | 等宽分箱改等频分箱；拟合参数；从样本里选最优阈值 | 分箱边界；方差用一遍公式；牛顿法停在原地；浮点数打平 |
| 概率口述推导 | [灯塔光束与重尾分布](math/p3-re-cauchy-lighthouse/README.zh.md)、[只知道均值时的重启策略](math/p4-re-restart-strategy-math/README.zh.md) | 推导分布；不等式；构造最坏情况 | 估计量是否收敛；预算怎么分配 | 重尾分布的样本均值不收敛；把“对所有分布成立的界”说成“精确值” |

## 5. 核心技能与常用写法

下面的代码是示意写法，变量名和形状要按具体题意调整。

**稳定的 log-softmax**（交叉熵、多头自注意力、流式熵、1-NN）：减去每行的最大值，`exp` 就不会溢出；损失直接用 log-softmax 算，永远不对已经下溢成 0 的概率取 log。

```py
def log_softmax(z):
    z = z - z.max(axis=-1, keepdims=True)   # keepdims：T == V 的方阵也按行广播
    return z - np.log(np.exp(z).sum(axis=-1, keepdims=True))
```

另外两条：求 argmax 时直接对 logits 求，不要对 softmax 之后的概率求，因为 softmax 可能把两个不同的 logits 变成一样的概率（1-NN）；`float16` 下 `exp` 超过约 11 就溢出，这一步通常用 `float32` 算（交叉熵的追问）。

**按掩码取出有效位置再平均**（交叉熵）：分母是有效位置的个数，被遮住的位置既不进分子，也不进分母。

```py
valid = mask.astype(bool)
log_probs = log_softmax(logits[valid])                              # (N, V)，只算有效位置
nll = -log_probs[np.arange(len(log_probs)), targets[valid]]        # (N,)
loss = float(nll.mean()) if len(nll) else 0.0                       # 全部被遮住时返回什么，要先和面试官确认
```

**因果掩码填 `-inf`**（多头自注意力、Transformer 找 bug）：`exp(-1e-9)` 约等于 1，和没遮一样。代价是整行都被遮住时 softmax 会得到 `nan`，要保证每行至少有一个可见位置，或者事后把这些行置零。

```py
visible = np.tril(np.ones((T, T), dtype=bool))       # visible[i, j]：j <= i 时可见
scores = np.where(visible, scores, -np.inf)          # 对角线总是可见，所以每行的最大值有限
```

**两两距离不展开成三维**（1-NN）：用 `|q − x|² = |q|² + |x|² − 2q·x`，只需要 `(m, n)` 的内存，而不是 `(m, n, d)`。

```py
dist_sq = (Q ** 2).sum(1)[:, None] + (X ** 2).sum(1)[None, :] - 2 * Q @ X.T   # (m, n)
```

**多头的拆分与合并**（多头自注意力）：先拆出头的维度，再把头的轴换到时间轴前面。直接 reshape 成 `(B, H, T, d)` 形状也对，但会把不同位置的数混进同一个头。批量矩阵转置用 `swapaxes`，`k.T` 会把所有轴都倒过来。

```py
def split_heads(t):                                    # (B, T, H·d) => (B, H, T, d)
    return t.reshape(B, T, H, d).transpose(0, 2, 1, 3)

scores = q @ np.swapaxes(k, -1, -2) / np.sqrt(d)       # (B, H, T, T)
merged = y.transpose(0, 2, 1, 3).reshape(B, T, H * d)  # 合并是拆分的逆过程
```

**按下标取值**（交叉熵、PyTorch 读代码与扩展）：

```py
chosen = np.take_along_axis(log_probs, targets[..., None], axis=-1)   # (..., 1)
```

**推导梯度的四条规则**（交叉熵、前缀矩阵连乘、分片矩阵乘法）：

- 梯度的形状和参数相同：`y = W @ v` 时，`dW = np.outer(dy, v)`，`dv = W.T @ dy`。
- 一个量被用了几次，梯度就要加几次：前缀矩阵连乘里 `P[i-1]` 既进了损失又参与算 `P[i]`，梯度要用 `+=`。
- softmax 加交叉熵对 logits 的梯度是 `q − p`，取平均时再除以有效位置的个数。
- ReLU 的导数是 `(z > 0)`，不是 `max(z, 0)`；`dW2` 要用激活后的 `h`，不是激活前的 `z1`。

**用有限差分检查梯度**：在 `float64` 下和手写梯度比较。

```py
def numeric_grad(f, x, eps=1e-6):
    grad = np.zeros_like(x)
    for i in np.ndindex(x.shape):
        old = x[i]
        x[i] = old + eps
        plus = f(x)
        x[i] = old - eps
        minus = f(x)
        x[i] = old
        grad[i] = (plus - minus) / (2 * eps)
    return grad
```

**PyTorch 的几条规则**（前缀矩阵连乘、Transformer 找 bug、强化学习训练循环找 bug）：

- 不要原地写入参与计算图的张量：前缀矩阵连乘 Part 1 用下标赋值写入同一个张量，反向传播时 autograd 会报错；Part 2 改成先收集到列表再 `torch.stack`。
- 只当系数用的量要 `detach`：策略梯度里的优势只告诉你“推多大力”，不该把梯度传进价值网络。`detach` 放的位置决定断开哪一条路径。
- `optimizer.zero_grad()` 要在 `backward()` 之前；参数必须显式初始化，`torch.empty` 只是分配内存，里面可能是任意值。

```py
optimizer.zero_grad()                                    # 在 backward 之前，否则会清掉刚算出的梯度
policy_loss = -(log_probs * advantages.detach()).mean()  # 优势只是系数，不往价值网络传梯度
value_loss = (returns - values).pow(2).mean()
(policy_loss + value_loss).backward()
optimizer.step()
```

**在线合并：流式 softmax 的核心递推**（流式熵，也是 FlashAttention 的核心）：每块记下自己的最大值 `m` 和以 `m` 为基准的和 `s`，合并时换到共同的最大值上。累加器用 `float64`；初始值用 `None`，不要用 `(-inf, 0)`，避免 `0 · (-inf) = nan`。

```py
def merge(a, b):
    if a is None:
        return b
    (m0, s0), (m1, s1) = a, b
    m = max(m0, m1)
    return m, s0 * np.exp(m0 - m) + s1 * np.exp(m1 - m)
```

**随机性与可复现**（小批量数据加载器）：所有 epoch 共用一个随机数生成器，每个 epoch 都重新 `default_rng(seed)` 会让每轮顺序一样；`x` 和 `y` 用同一个排列取下标，否则样本和标签会错开。

```py
self.rng = np.random.default_rng(seed)        # 构造时建一次，所有 epoch 共用
order = self.rng.permutation(len(self.x))     # 每个 epoch 一个新排列
x_batch, y_batch = self.x[chunk], self.y[chunk]   # chunk 来自同一个 order
```

**小样本与统计判断**（含噪标注者、按标注质量给标注者排名、自适应校准误差、灯塔光束与重尾分布）：

- 比率要平滑：错 1 题共 1 题的标注者，原始错误率 100%，会被排到最前面。用 `(k + 1) / (n + 2)` 这类加一平滑，也就是均匀 Beta 先验。
- 算同伴一致性时去掉自己那一票，否则每个人都在和自己投票。
- 类别不平衡时不看准确率：一直回答多数类的标注者一致率很高，要看少数类的 F1。
- 方差用两遍法：先求均值，再求离差平方的均值。`E[z²] − E[z]²` 在数值很大时会相互抵消，甚至变成负数。
- 重尾分布（柯西分布）的样本均值不收敛，用中位数或最大似然估计；用同一批数据拟合出的参数做 KS 检验，p 值会偏大。

## 6. 找 bug：从症状到原因

三道找 bug 题一共预埋了 13 个 bug，参考解答都按“修到第几个时输出什么”列了症状。它们背后的规律：

| 症状 | 最可能的原因 | 题目里的例子 |
| --- | --- | --- |
| 第一步 loss 就是 `nan` | 参数没初始化、`exp` 溢出、`log(0)` | Transformer：`torch.empty` 初始化位置编码，LayerNorm 求方差时溢出 |
| loss 低得不合理，比任务允许的还快 | 标签泄漏：目标没有错开一位，或掩码让模型看到了答案 | Transformer：目标没 shift，loss 很快降到 0.0004；掩码填 `-1e-9` |
| loss 卡在 `ln(V)` 附近，等于均匀乱猜 | 信息没有流动：用错了变量，或者梯度断了 | Transformer：用 `v` 代替注意力输出 `y`，loss 停在 `ln 10 ≈ 2.30` |
| 训练能跑，但指标不随训练变好，或所有样本行为一样 | 采样写成了 argmax；优势的符号反了；回报计算方向反了 | 强化学习：64 个环境走出同一条轨迹；奖励一直停在 -0.400 |
| 主要指标正常，某个辅助量错了 | 梯度流进了不该流的分支 | 强化学习：优势没 `detach`，价值估计平均偏了 -0.545 |
| 形状报错 | 切块大小用错；外积两个参数顺序反了 | 分片矩阵乘法：`dy` 按隐藏层大小切；`dW1` 的外积转置了 |
| 形状对、数值错，不报任何错 | reshape 的轴顺序；用错了形状相同的变量；把导数写成函数本身 | 分片矩阵乘法：设备轴不在最前；`dW2` 用了激活前的 `z1`；ReLU 的导数写成了 ReLU |

找 bug 的方法：

1. **先跑起来，按症状排查。** 一个 bug 常常掩盖另一个：修好第一个之后症状会变，甚至某个测试之前是“碰巧通过”的。
2. **把流程拆成几个关节，逐个单独验证**：数据（采样、目标错位）、前向（掩码、形状）、损失（符号、归约）、反向（`detach`、梯度路径）、优化器（`zero_grad`、学习率）。
3. **每个 bug 写一个不需要训练就能失败的测试**：比如修改未来的 token 不能影响过去位置的输出（因果性）；手算一小段的回报再和代码对比；`torch.autograd.grad(policy_loss, model.value.weight, allow_unused=True)[0]` 应该是 `None`；和不分片的参考实现在 `float64` 下比较梯度，误差小于 `1e-12`。
4. **loss 的数值本身不是证据。** 强化学习里的 surrogate loss 尺度随优势变化，它下降不代表策略在变好，要看奖励、熵、价值损失这些“仪表”。

## 7. 反复出现的坑

参考解答在容易错的代码旁都写了 `warning:` 注释。17 道题去重后共 74 条，再加上三道找 bug 题预埋的 13 个 bug，按关键词粗分（数字只是大致的）：

| 坑 | warning 条数（涉及题数） | 预埋 bug | 典型例子 | 怎么防 |
| --- | --- | --- | --- | --- |
| 数值稳定 | 15（8 道） | 1 | `exp(1000)` 溢出；先 softmax 再取 log 得到 `-inf`；`inf / inf = nan`；`float32` 累加丢精度 | 减最大值；在对数域算；累加用 `float64` |
| 形状、轴与广播 | 14（6 道） | 2 | 漏了 `keepdims`；对错误的轴归一化；`k.T` 反转所有轴；直接 reshape 把位置混进头里 | 每行写形状注释；用 `T == V`、`m == n` 这种方阵专门测一次 |
| 数据与训练流程的语义 | 14（4 道） | 4 | 目标没错开一位；rollout 用 argmax 而不是采样；回报正着算；每个 epoch 重建随机数生成器 | 对照数学定义逐行核对；写不需要训练的单元测试 |
| 统计、评估与小样本 | 14（4 道） | — | 没去掉自己那一票；一直答多数类也能拿高一致率；1/1 的错误率排第一；分箱边界与余数 | 平滑；去掉自己；选对指标；先把边界规则讲清楚 |
| 掩码与可见性 | 8（4 道） | 1 | 填 `-1e-9`；整行被遮住得到 `nan`；KV cache 里取掩码的行时没有偏移 | 填 `-inf`；保证每行至少一个可见位置；增量解码时按绝对位置取掩码 |
| 自动求导与梯度 | 4（2 道） | 4 | 原地写入视图；漏了梯度累加；优势没 `detach`；ReLU 的导数写错；外积转置 | 梯度形状等于参数形状；用有限差分或 autograd 对拍 |

## 8. 追问的方向

17 道题共 76 条追问，按关键词粗分：

| 方向 | 条数（涉及题数） | 典型追问 |
| --- | --- | --- |
| 规模与内存 | 16（9 道） | 查询太多放不下时分块（1-NN）；不存 `T × T` 的注意力矩阵（FlashAttention）；KV cache 让每步解码从 `O(T²)` 降到 `O(T)`；数据放不进内存时用缓冲区近似打乱 |
| 统计严谨性 | 16（10 道） | 估计量的标准误差与 Fisher 信息；用 Beta 分位数标出“大概率很差”的标注者；截尾数据用 Kaplan–Meier；似然有多个局部极大 |
| 模型与训练算法 | 12（6 道） | PPO 和 GRPO 为什么需要重要性比率；KL 惩罚；分组查询注意力（GQA）；一个温度修不好的校准问题 |
| 分布式与并行 | 8（4 道） | 数据并行时每个 rank 分到不重叠的样本；用 `all_gather` 求和比 ring all-reduce 多多少通信；张量并行按行切还是按列切 |
| 数值精度 | 7（5 道） | `float16` 下 `-1e9` 会溢出，`exp` 超过约 11 也会溢出；混合精度训练里哪些步骤保持 `float32` |
| 工程 | 5（2 道） | 断点续训时保存随机数生成器的状态；多进程 worker 各用一条独立的随机流；把手写反向封装成 `torch.autograd.Function` |

可以准备几句通用的英文表达：

- "I'll subtract the row max before exponentiating so `exp` never overflows, and compute the loss from log-softmax so I never take the log of zero."
- "Let me write the shapes down: `q` is `(B, H, T, d)`, so the scores are `(B, H, T, T)` and the weights are normalised over the last axis."
- "I'll check the hand-written gradient against finite differences in float64 before trusting it."
- "A loss that drops this fast is suspicious; I'd check for label leakage first, for example targets that aren't shifted."

## 9. 按题型刷题的路线

每种题型先刷代表题，括号里是 [题目优先级清单](PRIORITY.zh.md) 里的优先级，“—”表示暂时没有频次数据。几组题可以连着做：交叉熵和 Transformer 找 bug 都考损失；多头自注意力和 Transformer 找 bug 的 KV cache 是同一个结构；流式熵的在线合并就是 FlashAttention 的递推；点光源和灯塔是同一个柯西分布；重启截断阈值和重启策略是同一个问题的数据版和理论版。

1. **基础算子**：[交叉熵](re/mle-p3-re-cross-entropy-loss/README.zh.md)（P3）→ [多头自注意力](re/mle-p4-re-multi-head-attention/README.zh.md)（P4）→ [流式熵](re/mle-p1-re-streaming-entropy/README.zh.md)（P1）→ [1-NN 写成 Wx+b](re/mle-p1-re-numpy-1nn-affine/README.zh.md)（P1）→ [小批量数据加载器](re/mle-p4-re-mini-batch-data-loader/README.zh.md)（P4）
2. **推导加手写反向**：[前缀矩阵连乘](re/mle-p1-re-autograd-hillis-steele/README.zh.md)（P1）→ [分片矩阵乘法](re/mle-p3-re-sharded-matmul-backprop/README.zh.md)（P3）
3. **训练代码找 bug**：[Transformer 找 bug](re/mle-p1-re-transformer-bug-hunt/README.zh.md)（P1）→ [强化学习训练循环找 bug](re/mle-p4-re-rl-training-debug/README.zh.md)（—）
4. **读代码**：[PyTorch 读代码与扩展](re/mle-p4-re-pytorch-code-reading/README.zh.md)（—）
5. **pandas 数据分析**：[含噪标注者](re/mle-p1-re-noisy-annotators/README.zh.md)（P1）→ [按标注质量给标注者排名](re/mle-p4-re-mislabeling-annotator/README.zh.md)（P4）
6. **统计指标与参数估计**：[自适应校准误差](re/mle-p3-re-adaptive-calibration-error/README.zh.md)（P3）→ [点光源](re/mle-p3-re-light-source-mle/README.zh.md)（P3）→ [重启截断阈值](re/p4-re-restart-cutoff-from-samples/README.zh.md)（P4）
7. **概率口述推导**：[灯塔光束与重尾分布](math/p3-re-cauchy-lighthouse/README.zh.md)（P3）→ [只知道均值时的重启策略](math/p4-re-restart-strategy-math/README.zh.md)（P4）

基础算子虽然优先级不全是最高，但交叉熵、softmax 和注意力是后面所有题的地基，建议最先刷。
