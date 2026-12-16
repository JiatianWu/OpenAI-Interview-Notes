# 点光源：采样、检验与拟合

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程（含数学推导）· NumPy | ★★☆☆☆ | 困难 | RS · RE · MLE | sampling, goodness-of-fit, maximum-likelihood, newton-method, heavy-tails | 3 个部分 | 电话面 |
<!-- meta:end -->

## 题目

一个点光源位于一条直线上方高 $d > 0$ 处，正下方是直线上的点 $x_0$。在光源和直线所在的平面里讨论问题，把直线取作 $x$ 轴。光源一个接一个地发射光子，每个光子的方向都独立地从圆周上均匀抽取。用方向与竖直向下方向的夹角 $\varphi \in [-\pi, \pi)$ 描述方向，朝 $x$ 增大的一侧为正。$`|\varphi| < \pi/2`$ 的光子会到达直线；$`|\varphi| \ge \pi/2`$ 的光子平行于直线或背离直线飞行，就此丢失。到达直线的光子的*落点*（hit）是它落在直线上的坐标。三个部分都用 NumPy 实现。

<details>
<summary>English Original</summary>

Hang a point light at height $d > 0$ over a straight line, directly above the point $x_0$ of the line. Work in the plane that contains the source and the line, with the line as the $x$-axis. The source emits photons one by one, each in a direction drawn independently and uniformly from the circle. Describe a direction by its angle $\varphi \in [-\pi, \pi)$ from straight down, positive towards larger $x$. A photon with $|\varphi| < \pi/2$ reaches the line; one with $|\varphi| \ge \pi/2$ moves parallel to the line or away from it and is lost. The *hit* of a photon that reaches the line is the coordinate where it lands. Write the three parts in NumPy.

</details>

### Part 1 —— 采样落点

实现 `emit_photons(x0, d, n_photons, rng)`：

- **做什么**：让光源发射 `n_photons` 个光子，按发射顺序返回其中到达直线的光子的落点，形状为 `(n_hits,)`。
- **落点个数**：落点个数是随机的，大约是 `n_photons` 的一半。
- **随机性**：所有随机数都来自 `rng`，所以种子相同时，落点也相同。
- **异常**：`d <= 0` 或 `n_photons < 0` 时抛出 `ValueError`。

```py
def emit_photons(x0: float, d: float, n_photons: int, rng: np.random.Generator) -> np.ndarray:
    """The source at height d > 0 above the point x0 of the line emits n_photons photons, each in an
    independent direction uniform on the circle. Returns the landing positions of the photons that hit
    the line, in emission order, shape (n_hits,), where n_hits is about n_photons / 2.
    Raises ValueError if d <= 0 or n_photons < 0."""
```

单个光子落在哪里，以 $x_0 = 2$、$`d = 0.5`$ 为例：

```text
phi =  0.00     落在 2 + 0.5 * tan( 0.00) =  2.000
phi =  0.70     落在 2 + 0.5 * tan( 0.70) =  2.421
phi = -1.30     落在 2 + 0.5 * tan(-1.30) =  0.199
phi =  1.56     落在 2 + 0.5 * tan( 1.56) = 48.31     # 几乎平行于直线，所以落得很远
phi =  2.10     没有落点                              # 背离直线飞行
phi = -pi/2     没有落点                              # 平行于直线
```

对 `emit_photons(2.0, 0.5, 200_000, np.random.default_rng(0))`：落点个数与 100 000 相差不超过 1%，落在 $[1.5, 2.5]$ 内的落点比例与一半相差不超过 0.01，落点的中位数与 2 相差不超过 0.01。

<details>
<summary>English Original</summary>

Implement `emit_photons`: emit `n_photons` photons from the source and return the hits of those that reach the line, in emission order. The number of hits is random, about half of `n_photons`. All randomness comes from `rng`, so equal seeds give equal hits. `emit_photons` raises `ValueError` if `d <= 0` or `n_photons < 0`.

Where single photons go, for $x_0 = 2$ and $d = 0.5$:

```text
phi =  0.00     lands at 2 + 0.5 * tan( 0.00) =  2.000
phi =  0.70     lands at 2 + 0.5 * tan( 0.70) =  2.421
phi = -1.30     lands at 2 + 0.5 * tan(-1.30) =  0.199
phi =  1.56     lands at 2 + 0.5 * tan( 1.56) = 48.31     # almost parallel to the line, so it lands far out
phi =  2.10     no hit                                    # moving away from the line
phi = -pi/2     no hit                                    # parallel to the line
```

For `emit_photons(2.0, 0.5, 200_000, np.random.default_rng(0))`, the number of hits is within 1% of 100 000, the share of hits in $[1.5, 2.5]$ is within 0.01 of one half, and the median hit is within 0.01 of 2.

</details>

### Part 2 —— 检验落点是否服从理论分布

在这个模型下，落点的密度函数和分布函数是

```math
f(x) = \frac{d}{\pi\left(d^{2} + (x - x_0)^{2}\right)}, \qquad F(x) = \frac{1}{2} + \frac{1}{\pi}\arctan\frac{x - x_0}{d},
```

也就是位置参数为 $x_0$、尺度参数为 $d$ 的*柯西分布*（Cauchy distribution）。对落点 $x_1, \dots, x_n$，它们的*经验分布函数*（empirical distribution function）是 $`F_n(x) = \frac{1}{n}\,\#\{i : x_i \le x\}`$，*柯尔莫哥洛夫-斯米尔诺夫统计量*（Kolmogorov–Smirnov statistic，下称 KS 统计量）是 $`D_n = \sup_x \lvert F_n(x) - F(x) \rvert`$。如果落点是来自 $F$ 的独立样本，$`\sqrt{n}\,D_n`$ 依分布收敛到*柯尔莫哥洛夫分布*（Kolmogorov distribution），即满足下式的随机变量 $K$ 的分布：

```math
P(K > t) = 2\sum_{j=1}^{\infty} (-1)^{j-1} e^{-2 j^{2} t^{2}}, \qquad t > 0.
```

实现 `ks_test(hits, x0, d)`：

- **返回值**：返回 $D_n$ 和渐近 p 值 $`P(K > \sqrt{n}\,D_n)`$。
- **精度**：p 值不借助 SciPy 计算，对 $`\sqrt{n}\,D_n`$ 的任何取值都精确到大约 $10^{-14}$。
- **含义**：p 值很小，说明落点不服从 $F$。
- **异常**：`hits` 为空时抛出 `ValueError`。

```py
def ks_test(hits: np.ndarray, x0: float, d: float) -> tuple[float, float]:
    """hits: shape (n,), n >= 1. Returns (D, p): D is the largest distance between the empirical CDF of the
    hits and the Cauchy CDF with location x0 and scale d, and p = P(K > sqrt(n) * D) for the Kolmogorov
    distribution K, the asymptotic p-value. Raises ValueError if hits is empty."""
```

下面的例子取 $x_0 = -1$、$`d = 2`$：

```text
hits = [7.0, -3.0, -7.0, -1.0, -2.0]

排序后的落点   F(落点)   落点左侧的 F_n   落点处的 F_n
   -7          0.1024    0.0              0.2
   -3          0.25      0.2              0.4
   -2          0.3524    0.4              0.6
   -1          0.5       0.6              0.8         # 最大的差距：0.8 - 0.5 = 0.3
    7          0.9220    0.8              1.0
D = 0.3,  sqrt(5) * D = 0.6708,  p = P(K > 0.6708) = 0.7591
```

`ks_test(np.array([7.0, -3.0, -7.0, -1.0, -2.0]), -1.0, 2.0)` 返回 $D = 0.3$ 和 $p \approx 0.7591$。

<details>
<summary>English Original</summary>

The landing position of a hit therefore has density and distribution function

$$f(x) = \frac{d}{\pi\left(d^{2} + (x - x_0)^{2}\right)}, \qquad F(x) = \frac{1}{2} + \frac{1}{\pi}\arctan\frac{x - x_0}{d},$$

the *Cauchy distribution* with location $x_0$ and scale $d$. For hits $x_1, \dots, x_n$, the *empirical distribution function* is $`F_n(x) = \frac{1}{n}\,\#\{i : x_i \le x\}`$ and the *Kolmogorov–Smirnov statistic* is $`D_n = \sup_x \lvert F_n(x) - F(x) \rvert`$. If the hits are independent draws from $F$, then $`\sqrt{n}\,D_n`$ converges in distribution to the *Kolmogorov distribution*, the law of a random variable $K$ with

$$P(K > t) = 2\sum\_{j=1}^{\infty} (-1)^{j-1} e^{-2 j^{2} t^{2}}, \qquad t > 0.$$

Implement `ks_test`, which returns $D_n$ and the asymptotic p-value $`P(K > \sqrt{n}\,D_n)`$, computed without SciPy and correct to about $10^{-14}$ for every value of $`\sqrt{n}\,D_n`$. A small p-value is evidence that the hits do not follow $F$. `ks_test` raises `ValueError` if `hits` is empty.

Example with $x_0 = -1$ and $d = 2$:

```text
hits = [7.0, -3.0, -7.0, -1.0, -2.0]

sorted hit   F(hit)    F_n just below   F_n at the hit
   -7        0.1024    0.0              0.2
   -3        0.25      0.2              0.4
   -2        0.3524    0.4              0.6
   -1        0.5       0.6              0.8         # the largest gap: 0.8 - 0.5 = 0.3
    7        0.9220    0.8              1.0
D = 0.3,  sqrt(5) * D = 0.6708,  p = P(K > 0.6708) = 0.7591
```

`ks_test(np.array([7.0, -3.0, -7.0, -1.0, -2.0]), -1.0, 2.0)` returns $D = 0.3$ and $p \approx 0.7591$.

</details>

### Part 3 —— 拟合光源

现在光源的位置未知。要从观测到的落点 $x_1, \dots, x_n$ 求出*最大似然估计*（maximum likelihood estimate），也就是使下面的对数似然取最大值、并满足 $d > 0$ 的 $(x_0, d)$：

```math
\ell(x_0, d) = \sum_{i=1}^{n} \log f(x_i) = n \log d - n \log \pi - \sum_{i=1}^{n} \log\left(d^{2} + (x_i - x_0)^{2}\right).
```

实现 `fit_source(hits)`：

- **输入条件**：落点至少 3 个，全部是有限值，并且没有哪个值被 $n/2$ 个或更多落点共用。满足这些条件时，最大值存在且唯一。
- **返回值**：返回 $(x_0, d)$，相对 $d$ 的精度大约为 $10^{-9}$。
- **实现要求**：用自己写的迭代，不用 `scipy.optimize`。
- **异常**：输入条件不满足时抛出 `ValueError`。

```py
def fit_source(hits: np.ndarray) -> tuple[float, float]:
    """hits: shape (n,), n >= 3 finite landing positions, no value shared by n / 2 or more of them.
    Returns (x0, d) with d > 0 maximizing the log-likelihood sum_i log f(hits[i]), where
    f(x) = d / (pi * (d^2 + (x - x0)^2)), to about 1e-9 relative to d. Raises ValueError if the
    condition on hits fails."""
```

例子：

```text
hits = [-7.0, -1.0, 3.0, 9.0]        # 关于 1 对称，距离分别是 8 和 2
fit_source(hits) == (1.0, 4.0)       # 允许舍入误差；4 = sqrt(8 * 2)
```

<details>
<summary>English Original</summary>

Now the source is unknown. From observed hits $x_1, \dots, x_n$, find the *maximum likelihood estimate*: the pair $(x_0, d)$, $d > 0$, with the largest log-likelihood

$$\ell(x_0, d) = \sum\_{i=1}^{n} \log f(x_i) = n \log d - n \log \pi - \sum\_{i=1}^{n} \log\left(d^{2} + (x_i - x_0)^{2}\right).$$

The hits must number at least 3, be finite, and no value may be shared by $n/2$ or more of them; then the maximum exists and is unique. Implement `fit_source` with your own iteration (no `scipy.optimize`), accurate to about $10^{-9}$ relative to $d$. It raises `ValueError` if the condition on the hits fails.

Example:

```text
hits = [-7.0, -1.0, 3.0, 9.0]        # symmetric about 1, at distances 8 and 2
fit_source(hits) == (1.0, 4.0)       # up to rounding; 4 = sqrt(8 * 2)
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点：

- **模型**：方向在整个圆周上按角度均匀分布，所以大约一半光子永远落不到直线上。`emit_photons` 的参数是发射的光子数，不是落点数。
- **拟合哪些参数**：这里同时估计 $x_0$ 和 $d$。如果 $d$ 已知，问题就变成[灯塔光束与重尾分布](../../math/p3-re-cauchy-lighthouse/README.zh.md)里只估计位置的问题，那时的似然函数可能有多个局部最大值。

<details>
<summary>English Original</summary>

Two points worth confirming before coding. First, the model: directions are uniform in angle on the whole circle, so about half the photons never land, and `emit_photons` counts emitted photons, not hits. Second, the fit estimates both $x_0$ and $d$; with $d$ known it becomes the location-only problem of [Lighthouse Beams and Heavy Tails](../../math/p3-re-cauchy-lighthouse/README.md), whose likelihood can have several local maxima.

</details>

### Part 1

**光子落在哪里。** 角度为 $\varphi$ 的光子落地之前，竖直方向走过 $d$，水平方向走过 $d\tan\varphi$，所以只要 $|\varphi| < \pi/2$，它就落在 $x_0 + d\tan\varphi$。

**为什么落点服从柯西分布。** 均匀分布的角度在限定于 $(-\pi/2, \pi/2)$ 的条件下，在这个区间上仍然均匀，所以 $u = \varphi/\pi + \frac12$ 在 $(0, 1)$ 上均匀分布，各个光子之间相互独立。[灯塔光束与重尾分布](../../math/p3-re-cauchy-lighthouse/README.zh.md)的 Part 1 推导出的分布 $F(x) = \frac12 + \frac1\pi \arctan\frac{x - x_0}{d}$ 满足 $F^{-1}(u) = x_0 + d\tan\bigl(\pi(u - \frac12)\bigr)$，代入这个 $u$，正好得到 $x_0 + d\tan\varphi$。所以这个物理模拟其实就是对 $F$ 做*逆变换采样*（inverse-transform sampling），落点是来自 $F$ 的独立样本。

**保留筛选这一步。** 直接在 $(-\pi/2, \pi/2)$ 上抽取 $\varphi$，可以得到同样的分布，也不浪费随机数；但题目按发射的光子计数，所以代码在整个圆周上抽取角度，只保留满足 `np.abs(phi) < math.pi / 2` 的光子。漏掉这一步是一个不显眼的 bug：因为 $\tan$ 的周期是 $\pi$，公式 $x_0 + d\tan\varphi$ 给向上飞的光子算出的位置，就是角度为 $\varphi \mp \pi$ 的向下光子的落点。这样算出的位置恰好服从正确的分布，唯一的症状是落点个数多了一倍。

**尾部很重。** 当 $r$ 远大于 $d$ 时，一个落点离 $x_0$ 超过 $r$ 的概率是 $\frac2\pi\arctan\frac{d}{r} \approx \frac{2d}{\pi r}$，所以 $n$ 个落点全都落在距离 $r$ 以内的概率约为 $e^{-2nd/(\pi r)}$，它在 $r = 2nd/(\pi \ln 2)$ 处等于一半。也就是说，$`n`$ 个落点里最远的那个，有一半的可能落在这个距离之外：例子里 $d = 0.5$，大约有 100 000 个落点，这个距离约为 46 000（用例子里的种子，最远的落点与 $x_0$ 相距 47 256）。

```python
import math

import numpy as np


def emit_photons(x0: float, d: float, n_photons: int, rng: np.random.Generator) -> np.ndarray:
    """The source at height d > 0 above the point x0 of the line emits n_photons photons, each in an
    independent direction uniform on the circle. Returns the landing positions of the photons that hit
    the line, in emission order, shape (n_hits,), where n_hits is about n_photons / 2.
    Raises ValueError if d <= 0 or n_photons < 0."""
    if d <= 0 or n_photons < 0:
        raise ValueError("need d > 0 and n_photons >= 0")
    # a photon at angle phi from straight down covers d vertically and d * tan(phi) horizontally before it lands,
    # so it hits x0 + d * tan(phi) whenever |phi| < pi / 2
    # a uniform phi conditioned on |phi| < pi / 2 is uniform there, so u = phi / pi + 1/2 is uniform on (0, 1)
    # F(x) = 1/2 + arctan((x - x0) / d) / pi has F^-1(u) = x0 + d * tan(pi * (u - 1/2)) = x0 + d * tan(phi),
    # so the hits are inverse-transform samples of F: independent Cauchy draws with location x0 and scale d
    phi = rng.uniform(-math.pi, math.pi, size=n_photons)  # (n_photons,), angle from straight down
    # warning: keep only |phi| < pi / 2; tan has period pi, so the upward photons would give plausible-looking
    # positions with exactly the right law, and the only symptom of the bug would be twice as many hits
    down = phi[np.abs(phi) < math.pi / 2]  # (n_hits,)
    return x0 + d * np.tan(down)  # (n_hits,)
```

<details>
<summary>English Original</summary>

**Where a photon lands.** A photon at angle $\varphi$ from straight down covers $d$ vertically and $d\tan\varphi$ horizontally before it lands, so it hits $x_0 + d\tan\varphi$ whenever $|\varphi| < \pi/2$.

**Why the hits are Cauchy.** A uniform angle conditioned on lying in $(-\pi/2, \pi/2)$ is uniform there, so $u = \varphi/\pi + \frac12$ is uniform on $(0, 1)$, independently for each photon. The distribution derived in [Lighthouse Beams and Heavy Tails, Part 1](../../math/p3-re-cauchy-lighthouse/README.md#part-1--where-one-flash-lands), $F(x) = \frac12 + \frac1\pi \arctan\frac{x - x_0}{d}$, has $F^{-1}(u) = x_0 + d\tan\bigl(\pi(u - \frac12)\bigr)$, and with this $u$ that is exactly $x_0 + d\tan\varphi$. So the physical simulation is inverse-transform sampling of $F$, and the hits are independent draws from $F$.

**Keep the filter.** Drawing $\varphi$ from $(-\pi/2, \pi/2)$ directly would give the same law without wasted draws, but the statement counts emitted photons, so the code draws from the whole circle and keeps only the photons with `np.abs(phi) < math.pi / 2`. Leaving the filter out is a silent bug: since $\tan$ has period $\pi$, the formula $x_0 + d\tan\varphi$ gives an upward photon the position of the downward photon at $\varphi \mp \pi$. The positions then follow exactly the right law, and the only symptom is twice as many hits.

**A heavy tail.** For $r$ much larger than $d$, a hit lands more than $r$ from $x_0$ with probability $\frac2\pi\arctan\frac{d}{r} \approx \frac{2d}{\pi r}$, so all $n$ hits stay within $r$ with probability about $e^{-2nd/(\pi r)}$, which is one half at $r = 2nd/(\pi \ln 2)$. Half the time, then, the farthest of $n$ hits lies beyond that distance: about 46 000 for the roughly 100 000 hits of the example, where $d = 0.5$ (with the seed of the example, the farthest hit is 47 256 from $x_0$).

</details>

### Part 2

**最大差距出现在哪里。** $F_n$ 是阶梯函数，在第 $i$ 小的落点 $x_{(i)}$ 处从 $(i - 1)/n$ 跳到 $i/n$；$`F`$ 连续且单调递增。在相邻两个落点之间，以及第一个落点之前、最后一个落点之后，$`F_n`$ 不变而 $F$ 上升，所以 $F_n - F$ 下降，$`F - F_n`$ 上升。因此 $F_n - F$ 的最大值出现在这样一段的左端，即紧挨在某个落点右侧，此时差距为 $i/n - F(x_{(i)})$；$`F - F_n`$ 的最大值在右端逼近，即紧挨在某个落点左侧，此时差距为 $F(x_{(i)}) - (i - 1)/n$。因此

$$D_n = \max\_{1 \le i \le n} \max\left(\frac{i}{n} - F(x\_{(i)}),\\; F(x\_{(i)}) - \frac{i - 1}{n}\right),$$

只需排序一次、扫描一遍：`cdf` 存的是排序后各落点处的 $F$，`i` 是它们的名次 $1, \dots, n$。这两项就是拿每个落点处的 $F$ 和题目表格的最后两列比较；最大的是落点 $-1$ 处的 $0.8 - 0.5 = 0.3$，所以 $D = 0.3$。

**相等的落点。** 相等的落点不用特殊处理。在一串相等的值里，最后一个下标给出落点处 $F_n$ 的值，第一个下标给出落点左侧的值，这串值里其他下标给出的项都更小，所以公式算出的仍然是 $D_n$。

**为什么不用直方图。** 对柯西分布的落点，直方图不是好办法。大约 6% 的落点离 $x_0$ 超过 $10d$，所以不管窗口取多大都会漏掉一些落点；计数必须除以 $n$ 乘桶宽，而 $n$ 里仍要算上远处的落点。画出来的样子还取决于窗口和桶宽的选择；$`D_n`$ 不需要做这两种选择。

**p 值。** 交错级数对任何 $t > 0$ 都收敛，但要达到双精度大约需要 $4.4/t$ 项；只取五项时，$`t = 0.2`$ 处的结果是 1.08。用泊松求和公式（雅可比 theta 恒等式）可以把它改写成

$$P(K \le t) = \frac{\sqrt{2\pi}}{t}\sum\_{j=1}^{\infty} e^{-(2j-1)^{2}\pi^{2}/(8t^{2})},$$

这个级数的指数按 $1/t^2$ 增长，所以它恰好在前一个级数收敛慢的地方收敛得最快。在 $t = 1$ 处，两个级数各取五项，误差都低于 $10^{-16}$，所以 `kolmogorov_sf` 在这里切换：$`t < 1`$ 时用 theta 形式，$`t \ge 1`$ 时用交错形式。结果与 `scipy.stats.kstwobign.sf` 的差别在 $5 \times 10^{-15}$ 以内。

**采样结果和密度吻合吗？** 在模型成立时，p 值近似服从 $(0, 1)$ 上的均匀分布：验证代码里 2000 次、每次约 1000 个落点的实验中，有 4.1% 的 p 值低于 0.05，p 值的平均值是 0.51。这是因为 $n$ 有限时，渐近检验略偏保守。在 50 个各约 10 000 个落点的样本上，尺度参数大 20% 时，p 值的中位数是 $5 \times 10^{-11}$，最大也不超过 $2 \times 10^{-6}$；位置偏移 $0.15d$ 时，p 值的中位数是 $4 \times 10^{-21}$。

```python
def cauchy_cdf(x: np.ndarray, x0: float, d: float) -> np.ndarray:
    """CDF of the Cauchy distribution with location x0 and scale d, evaluated elementwise at x."""
    return 0.5 + np.arctan((x - x0) / d) / math.pi


def kolmogorov_sf(t: float) -> float:
    """P(K > t) for the Kolmogorov distribution."""
    if t <= 0:
        return 1.0
    # the theta form is the alternating form rewritten by Poisson summation (the Jacobi theta identity);
    # at t = 1 five terms of either series are accurate to below 1e-16, so we switch there
    if t < 1.0:
        # theta form: P(K <= t) = sqrt(2 pi) / t * sum_j exp(-(2j - 1)^2 pi^2 / (8 t^2)), fast for t < 1
        # warning: five terms of the alternating series below give 1.08 at t = 0.2, it needs about 4.4 / t terms
        tail = sum(math.exp(-((2 * j - 1) * math.pi / t) ** 2 / 8) for j in range(1, 6))
        return 1.0 - math.sqrt(2 * math.pi) / t * tail
    # alternating form: P(K > t) = 2 sum_j (-1)^(j - 1) exp(-2 j^2 t^2); at t >= 1 the fifth term is below 1e-21
    return 2 * sum((-1) ** (j - 1) * math.exp(-2 * (j * t) ** 2) for j in range(1, 6))


def ks_test(hits: np.ndarray, x0: float, d: float) -> tuple[float, float]:
    """hits: shape (n,), n >= 1. Returns (D, p): D is the largest distance between the empirical CDF of the
    hits and the Cauchy CDF with location x0 and scale d, and p = P(K > sqrt(n) * D) for the Kolmogorov
    distribution K, the asymptotic p-value. Raises ValueError if hits is empty."""
    n_hits = hits.shape[0]
    if n_hits == 0:
        raise ValueError("need at least one hit")
    cdf = cauchy_cdf(np.sort(hits), x0, d)  # (n,), F at the sorted hits
    i = np.arange(1, n_hits + 1)  # (n,)
    # F_n jumps from (i - 1) / n to i / n at the i-th smallest hit x_(i), and F is continuous and increasing,
    # so between two hits F_n - F falls and F - F_n rises: sup |F_n - F| is reached at a hit,
    # from the right (i / n - F(x_(i))) or from the left (F(x_(i)) - (i - 1) / n)
    # equal hits need no care: in a run of them the last index gives F_n at the hit, the first gives F_n just
    # below it, and the other terms of the run are smaller
    stat = float(max(np.max(i / n_hits - cdf), np.max(cdf - (i - 1) / n_hits)))
    return stat, kolmogorov_sf(math.sqrt(n_hits) * stat)
```

<details>
<summary>English Original</summary>

**Where the largest gap is.** $F_n$ is a step function that jumps from $(i - 1)/n$ to $i/n$ at the $i$-th smallest hit $x_{(i)}$, and $F$ is continuous and increasing. Between two consecutive hits, and before the first or after the last, $F_n$ stays constant while $F$ rises, so $F_n - F$ falls and $F - F_n$ rises. The largest value of $F_n - F$ is therefore at the left end of such a stretch, just after a hit, where it is $i/n - F(x_{(i)})$, and the largest value of $F - F_n$ is approached at the right end, just before a hit, where it is $F(x_{(i)}) - (i - 1)/n$. Hence

$$D_n = \max\_{1 \le i \le n} \max\left(\frac{i}{n} - F(x\_{(i)}),\\; F(x\_{(i)}) - \frac{i - 1}{n}\right),$$

one sort and one pass: `cdf` holds $F$ at the sorted hits and `i` their ranks $1, \dots, n$. The two terms compare $F$ at each hit with the last two columns of the statement's table; the largest is $0.8 - 0.5 = 0.3$ at the hit $-1$, so $D = 0.3$.

**Ties.** Equal hits need no special care. In a run of equal values the last index gives the value of $F_n$ at the hit and the first index the value just below it, and the other indices of the run give smaller terms, so the formula still gives $D_n$.

**Why not a histogram.** A histogram is a poor alternative for Cauchy hits. About 6% of them land more than $10d$ from $x_0$, so any window leaves hits out, and the counts must be divided by $n$ times the bin width with the far hits still counted in $n$. The picture also depends on the window and the bin width; $D_n$ needs neither choice.

**The p-value.** The alternating series converges for every $t > 0$ but needs about $4.4/t$ terms to reach double precision; five terms give 1.08 at $t = 0.2$. Poisson summation (the Jacobi theta identity) rewrites it as

$$P(K \le t) = \frac{\sqrt{2\pi}}{t}\sum\_{j=1}^{\infty} e^{-(2j-1)^{2}\pi^{2}/(8t^{2})},$$

whose exponents grow like $1/t^2$, so its terms shrink fastest exactly where the first series is slow. At $t = 1$ five terms of either series are accurate to below $10^{-16}$, so `kolmogorov_sf` switches there: the theta form below $t = 1$, the alternating form from $t = 1$ on. The result agrees with `scipy.stats.kstwobign.sf` to $5 \times 10^{-15}$.

**Does the sampler match the density?** Under the model the p-value is close to uniform on $(0, 1)$: in the checks, 4.1% of 2000 runs of about 1000 hits fall below 0.05 and the mean p-value is 0.51, since at finite $n$ the asymptotic test is slightly conservative. Over 50 samples of about 10 000 hits, a scale 20% too large gives a median p-value of $5 \times 10^{-11}$ and never more than $2 \times 10^{-6}$, and a location shifted by $0.15d$ a median of $4 \times 10^{-21}$.

</details>

### Part 3

**存在性与唯一性。** 如果每个值都被少于 $n/2$ 个落点共用，$`\ell`$ 在参数空间的边缘趋于 $-\infty$。每一项都有 $D_i = d^2 + (x_i - x_0)^2 \ge d^2$，所以 $-\log D_i \le -2\log d$；而落点与 $x_0$ 始终保持一段距离的项，$`-\log D_i`$ 有上界。于是（$`C`$ 表示常数）：

- $d \to 0$ 且 $x_0$ 趋近某个有 $k < n/2$ 个落点的点（$`k`$ 可以是 0）时，这 $k$ 项合计至多为 $-2k\log d$，其余各项有界，所以 $\ell \le (n - 2k)\log d + C \to -\infty$；
- $d \to \infty$ 时，每一项都至多为 $-2\log d$，所以 $\ell \le n\log d - 2n\log d + C = -n\log d + C \to -\infty$；
- $|x_0| \to \infty$ 时，$`\ell \to -\infty`$。

所以最大值能取到。当 $n \ge 3$ 时，它还是唯一的驻点（Copas，1975），这一点和只估计位置时的似然不同。

**得分函数。** 记 $r_i = x_i - x_0$、$`D_i = d^2 + r_i^2`$、$`s = \log d`$，这样不管迭代怎么走，$`d = e^s`$ 都保持为正。于是 $\ell = ns - n\log\pi - \sum_i \log D_i$，其中 $\partial D_i / \partial x_0 = -2r_i$、$`\partial D_i / \partial s = 2d^2`$，所以得分函数（score，即代码里的 `g_x` 和 `g_s`）是

$$\frac{\partial \ell}{\partial x_0} = \sum\_{i=1}^{n} \frac{2 r_i}{D_i}, \qquad \frac{\partial \ell}{\partial s} = n - \sum\_{i=1}^{n} \frac{2 d^{2}}{D_i} = \sum\_{i=1}^{n} \frac{r_i^{2} - d^{2}}{D_i},$$

令两者为零，最大值点满足下面的不动点方程。因为 $D_i$ 依赖答案本身，这不是闭式解：

$$x_0 = \frac{\sum_i x_i / D_i}{\sum_i 1 / D_i}, \qquad d^{2} = \frac{n}{2 \sum_i 1 / D_i},$$

这是一个加权平均，权重按 $1/r_i^2$ 衰减，也就是《灯塔光束与重尾分布》里讲过的*重下降*（redescending）影响。

**一个从不下坡的步子。** 对数函数是凹的，所以它总在自己的切线下方：$`\log u \le \log u_0 + u/u_0 - 1`$。对 $\ell(x_0', d')$ 里的每一项 $-\log\bigl(d'^2 + (x_i - x_0')^2\bigr)$ 用这个不等式，取 $u_0$ 为当前点的 $D_i$，就得到对任意 $(x_0', d')$ 都成立的

$$\ell(x_0', d') \ge B(x_0', d') = n \log d' - \sum\_{i=1}^{n} \frac{d'^{2} + (x_i - x_0')^{2}}{D_i} + \mathrm{const},$$

在当前的 $(x_0, d)$ 处取等号。$`B`$ 拆成两部分：一个关于 $x_0'$ 开口向下的抛物线，在加权平均 $x_0' = \sum_i (x_i/D_i) / \sum_i (1/D_i)$ 处最高；以及凹函数 $n \log d' - d'^2 \sum_i 1/D_i$，在斜率 $n/d' - 2d' \sum_i 1/D_i$ 为零处最高，即 $d'^2 = n / (2\sum_i 1/D_i)$。这正是上面的不动点公式，只是把 $D_i$ 固定在当前点。所以按这两个公式更新一次，$`\ell`$ 不会下降：

$$\ell(x_0', d') \ge B(x_0', d') \ge B(x_0, d) = \ell(x_0, d),$$

第一个不等号成立是因为 $B$ 是下界，第二个是因为更新让 $B$ 取到最大，最后的等号是因为两者在当前点相等。这叫*MM 步*（minorize-maximize）。它只是线性收敛，在平坦的似然上会走得很慢，例如两团相距很远的落点。

**牛顿法。** 在 $(x_0, s)$ 坐标下，Hessian 矩阵为

$$\frac{\partial^{2} \ell}{\partial x_0^{2}} = \sum\_{i} \frac{2(r_i^{2} - d^{2})}{D_i^{2}}, \qquad \frac{\partial^{2} \ell}{\partial x_0\\, \partial s} = -\sum\_{i} \frac{4 r_i d^{2}}{D_i^{2}}, \qquad \frac{\partial^{2} \ell}{\partial s^{2}} = -\sum\_{i} \frac{4 d^{2} r_i^{2}}{D_i^{2}}.$$

牛顿法在最大值附近二次收敛，但从远处出发可能跳到任何地方。对称的 $2 \times 2$ 矩阵负定，当且仅当 `h_xx < 0` 且 `det > 0`。这时 $H^{-1}$ 也负定，牛顿步 $\delta = -H^{-1}g$ 满足 $g^{\top}\delta = -g^{\top}H^{-1}g > 0$，也就是指向上坡。

**迭代过程。** `fit_source` 从中位数和四分位距的一半出发，因为模型的四分位数是 $x_0 \pm d$：$`F(x_0 \pm d) = \frac12 \pm \frac1\pi \arctan 1 = \frac12 \pm \frac14`$。之后每次迭代：

1. 在当前点算出得分 `g_x`、`g_s` 和 Hessian 的各项 `h_xx`、`h_xs`、`h_ss`；
2. 如果 Hessian 负定，就算出牛顿步 `(dx, ds)`。它的大小 `max(abs(dx) / d, abs(ds))` 不超过 $10^{-10}$ 时，`fit_source` 走完这整步就返回：牛顿法在最大值附近二次收敛，走完这一步剩下的误差远小于步长本身，远在要求的精度（相对 $d$ 为 $10^{-9}$）之内。否则先把这一步截短，让 $x_0$ 最多移动 $d$、$`s`$ 最多移动 1，再不断减半，直到 $\ell$ 的下降不超过舍入误差 $10^{-12} n$，或者实际走的比例 `t` 降到 $10^{-6}$ 以下。这个容差是必要的：在最大值附近，增益小于舍入误差，要求严格上升会让迭代停滞；
3. 如果 Hessian 不负定，或者没有哪个步长通过检验，就改走 MM 步。

对一般的样本，循环只需要几次迭代就结束。

**例子。** 把落点关于 1 做反射，样本不变，所以最大值点的反射也是最大值点；最大值点只有一个，所以它满足 $x_0 = 1$，偏移量是 $\pm 8$ 和 $\pm 2$。第二个得分方程变成

$$\sum\_{i} \frac{r_i^{2} - d^{2}}{r_i^{2} + d^{2}} = 2\\,\frac{64 - d^{2}}{64 + d^{2}} + 2\\,\frac{4 - d^{2}}{4 + d^{2}} = \frac{4\\,(256 - d^{4})}{(64 + d^{2})(4 + d^{2})},$$

它在 $d = 4$ 处为零。`fit_source` 迭代三次到达这里，每次都是完整的牛顿步；由于对称，`g_x` 为 0，所以 $x_0$ 一直停在 1（忽略舍入误差）：

```text
起点     x0 = 1，d = 3.5（四分位数是 -2.5 和 4.5）            l = -13.81208832
第 1 步  牛顿步 ds = 0.1334，整步接受   →  d = 3.999558       l = -13.78925993
第 2 步  牛顿步 ds = 1.1e-4，整步接受   →  d = 4 - 2.9e-13    l = -13.78925992
第 3 步  牛顿步大小 7.2e-14 <= 1e-10    →  返回 (1.0, 4.0)
```

```python
def _log_likelihood(hits, x0, d):
    """Cauchy log-likelihood sum_i log f(hits[i]) for location x0 and scale d > 0."""
    # l(x0, d) = sum_i log f(x_i), with f(x) = d / (pi * (d^2 + (x - x0)^2))
    #   = n log d - n log pi - sum_i log(d^2 + (x_i - x0)^2)
    return hits.shape[0] * math.log(d / math.pi) - float(np.sum(np.log(d * d + (hits - x0) ** 2)))


def fit_source(hits: np.ndarray) -> tuple[float, float]:
    """hits: shape (n,), n >= 3 finite landing positions, no value shared by n / 2 or more of them.
    Returns (x0, d) with d > 0 maximizing the log-likelihood sum_i log f(hits[i]), where
    f(x) = d / (pi * (d^2 + (x - x0)^2)), to about 1e-9 relative to d. Raises ValueError if the
    condition on hits fails."""
    n_hits = hits.shape[0]
    if n_hits < 3 or not np.all(np.isfinite(hits)):
        raise ValueError("need at least three finite hits")
    # if every value is shared by fewer than n / 2 hits, l -> -inf at every edge, so the maximum is attained
    # (D_i = d^2 + (x_i - x0)^2 >= d^2 gives -log(D_i) <= -2 log d, and C is a constant):
    #   d -> 0, x0 -> a point with k < n / 2 hits: l <= n log d - 2k log d + C = (n - 2k) log d + C -> -inf
    #   d -> inf: l <= n log d - 2n log d + C = -n log d + C -> -inf; and |x0| -> inf: l -> -inf
    if 2 * np.unique(hits, return_counts=True)[1].max() >= n_hits:
        raise ValueError("a value shared by half of the hits or more: the maximum may not exist")
    # we start from the sample quartiles, since F(x0) = 1/2 and F(x0 +- d) = 1/2 +- arctan(1) / pi = 1/2 +- 1/4
    q1, x0, q3 = np.percentile(hits, [25, 50, 75])
    d = (q3 - q1) / 2  # the model's quartiles are x0 - d and x0 + d
    ll = _log_likelihood(hits, x0, d)
    for _ in range(200):
        r = hits - x0  # (n,)
        dist_sq = d * d + r * r  # (n,)
        # gradient and Hessian of l in (x0, s) with s = log d, so that d stays positive
        # with r_i = x_i - x0 and D_i = d^2 + r_i^2 (r and dist_sq): l = n * s - n log pi - sum_i log(D_i)
        # dD_i/dx0 = -2 r_i and dD_i/ds = 2 d^2 (d^2 = exp(2 s)), so
        #   g_x = dl/dx0 = sum_i 2 r_i / D_i
        #   g_s = dl/ds = n - sum_i 2 d^2 / D_i
        # once more, by the quotient rule and D_i = d^2 + r_i^2:
        #   h_xx = dg_x/dx0 = sum_i (-2 D_i + 4 r_i^2) / D_i^2 = sum_i 2 (r_i^2 - d^2) / D_i^2
        #   h_xs = dg_x/ds = -sum_i 2 r_i * 2 d^2 / D_i^2 = -sum_i 4 r_i d^2 / D_i^2
        #   h_ss = dg_s/ds = -sum_i (4 d^2 D_i - 2 d^2 * 2 d^2) / D_i^2 = -sum_i 4 d^2 r_i^2 / D_i^2
        g_x, g_s = np.sum(2 * r / dist_sq), n_hits - np.sum(2 * d * d / dist_sq)
        h_xx = np.sum(2 * (r * r - d * d) / dist_sq ** 2)
        h_xs = -np.sum(4 * r * d * d / dist_sq ** 2)
        h_ss = -np.sum(4 * d * d * r * r / dist_sq ** 2)
        det = h_xx * h_ss - h_xs * h_xs
        stepped = False
        if h_xx < 0 and det > 0:  # l is concave here, so the Newton step points uphill
            # Newton: (dx, ds) = -H^-1 @ g, with g = (g_x, g_s) and H^-1 = [[h_ss, -h_xs], [-h_xs, h_xx]] / det
            # h_xx < 0 and det > 0 make H, and so H^-1, negative definite: for g != 0 the step points uphill,
            #   g^T @ (dx, ds) = -g^T @ H^-1 @ g > 0
            dx = -(h_ss * g_x - h_xs * g_s) / det
            ds = -(h_xx * g_s - h_xs * g_x) / det
            size = max(abs(dx) / d, abs(ds))
            if size <= 1e-10:  # quadratic convergence: the error after this step is far smaller
                return float(x0 + dx), float(d * math.exp(ds))
            t = min(1.0, 1.0 / size)  # one step moves x0 by at most d and log d by at most 1
            while t > 1e-6 and not stepped:
                new_x0, new_d = x0 + t * dx, d * math.exp(t * ds)
                new_ll = _log_likelihood(hits, new_x0, new_d)
                # warning: near the maximum the gain is below rounding, so a strict new_ll > ll would stall
                stepped = new_ll >= ll - 1e-12 * n_hits
                t /= 2
        if not stepped:
            # MM step: log u <= log u0 + u / u0 - 1 turns l into a separable minorizer, maximized in closed form
            # we apply it with u = d'^2 + (x_i - x0')^2 and u0 = D_i: for any (x0', d'), with equality at (x0, d),
            #   l(x0', d') >= B(x0', d') = n log d' - sum_i (d'^2 + (x_i - x0')^2) / D_i + const
            # B splits into a downward quadratic in x0' and the concave n log d' - d'^2 * sum_i 1 / D_i, so we
            # zero both slopes (the score equations g_x = 0 and g_s = 0, with D_i frozen at the current point):
            #   sum_i 2 (x_i - x0') / D_i = 0  ->  x0' = (sum_i x_i / D_i) / (sum_i 1 / D_i)
            #   n / d' - 2 d' * sum_i 1 / D_i = 0  ->  d'^2 = n / (2 sum_i 1 / D_i)
            # so l(x0', d') >= B(x0', d') >= B(x0, d) = l(x0, d): the step never decreases l
            inv = 1.0 / dist_sq  # (n,)
            new_x0, new_d = float(np.sum(inv * hits) / np.sum(inv)), math.sqrt(n_hits / (2 * np.sum(inv)))
            new_ll = _log_likelihood(hits, new_x0, new_d)
        x0, d, ll = new_x0, new_d, new_ll
    raise RuntimeError("no convergence in 200 iterations")
```

<details>
<summary>English Original</summary>

**Existence and uniqueness.** If every value is shared by fewer than $n/2$ hits, $\ell$ tends to $-\infty$ at the edges of the parameter space. Every term has $D_i = d^2 + (x_i - x_0)^2 \ge d^2$, so $-\log D_i \le -2\log d$, while a term whose hit stays away from $x_0$ has $-\log D_i$ bounded above. So, with $C$ a constant:

- as $d \to 0$ and $x_0$ approaches a point where $k < n/2$ hits lie (possibly none), those $k$ terms give at most $-2k\log d$ and the others stay bounded, so $\ell \le (n - 2k)\log d + C \to -\infty$;
- as $d \to \infty$, every term gives at most $-2\log d$, so $\ell \le n\log d - 2n\log d + C = -n\log d + C \to -\infty$;
- and $\ell \to -\infty$ as $|x_0| \to \infty$.

So the maximum is attained. For $n \ge 3$ it is also the only stationary point (Copas, 1975), unlike the location-only likelihood.

**Score.** Write $r_i = x_i - x_0$, $D_i = d^2 + r_i^2$ and $s = \log d$, so that $d = e^s$ stays positive whatever the iteration does. Then $\ell = ns - n\log\pi - \sum_i \log D_i$, with $\partial D_i / \partial x_0 = -2r_i$ and $\partial D_i / \partial s = 2d^2$, so the score, `g_x` and `g_s` in the code, is

$$\frac{\partial \ell}{\partial x_0} = \sum\_{i=1}^{n} \frac{2 r_i}{D_i}, \qquad \frac{\partial \ell}{\partial s} = n - \sum\_{i=1}^{n} \frac{2 d^{2}}{D_i} = \sum\_{i=1}^{n} \frac{r_i^{2} - d^{2}}{D_i},$$

and setting both to zero gives the maximum as a fixed point, not a closed form, because $D_i$ depends on the answer:

$$x_0 = \frac{\sum_i x_i / D_i}{\sum_i 1 / D_i}, \qquad d^{2} = \frac{n}{2 \sum_i 1 / D_i},$$

a weighted mean whose weights fall off like $1/r_i^2$, the redescending influence met in Lighthouse Beams and Heavy Tails.

**A step that never goes downhill.** The logarithm is concave, so it lies below its tangents: $\log u \le \log u_0 + u/u_0 - 1$. Apply this to every term $-\log\bigl(d'^2 + (x_i - x_0')^2\bigr)$ of $\ell(x_0', d')$, with $u_0 = D_i$ taken at the current point. For any $(x_0', d')$ it gives

$$\ell(x_0', d') \ge B(x_0', d') = n \log d' - \sum\_{i=1}^{n} \frac{d'^{2} + (x_i - x_0')^{2}}{D_i} + \mathrm{const},$$

with equality at the current $(x_0, d)$. $B$ separates into a downward parabola in $x_0'$, highest at the weighted mean $x_0' = \sum_i (x_i/D_i) / \sum_i (1/D_i)$, and the concave $n \log d' - d'^2 \sum_i 1/D_i$, highest where its slope $n/d' - 2d' \sum_i 1/D_i$ vanishes, at $d'^2 = n / (2\sum_i 1/D_i)$. These are the fixed-point formulas above with $D_i$ frozen at the current point, and an update by them never decreases $\ell$:

$$\ell(x_0', d') \ge B(x_0', d') \ge B(x_0, d) = \ell(x_0, d),$$

the first step because $B$ is a lower bound, the second because the update maximizes $B$, the last by the equality at the current point. This is a minorize-maximize, or MM, step. It converges only linearly and crawls on flat likelihoods, such as two far-apart clusters of hits.

**Newton.** With the Hessian in $(x_0, s)$,

$$\frac{\partial^{2} \ell}{\partial x_0^{2}} = \sum\_{i} \frac{2(r_i^{2} - d^{2})}{D_i^{2}}, \qquad \frac{\partial^{2} \ell}{\partial x_0\\, \partial s} = -\sum\_{i} \frac{4 r_i d^{2}}{D_i^{2}}, \qquad \frac{\partial^{2} \ell}{\partial s^{2}} = -\sum\_{i} \frac{4 d^{2} r_i^{2}}{D_i^{2}}.$$

Newton's method converges quadratically near the maximum but can jump anywhere from far away. A symmetric $2 \times 2$ matrix is negative definite exactly when `h_xx < 0` and `det > 0`. Then $H^{-1}$ is negative definite too, and the Newton step $\delta = -H^{-1}g$ has $g^{\top}\delta = -g^{\top}H^{-1}g > 0$: it points uphill.

**The iteration.** `fit_source` starts from the median and half the interquartile range, since the model's quartiles are $x_0 \pm d$: $F(x_0 \pm d) = \frac12 \pm \frac1\pi \arctan 1 = \frac12 \pm \frac14$. Each iteration then:

1. computes the score `g_x`, `g_s` and the Hessian `h_xx`, `h_xs`, `h_ss` at the current point;
2. if the Hessian is negative definite, computes the Newton step `(dx, ds)`. If its size `max(abs(dx) / d, abs(ds))` is at most $10^{-10}$, `fit_source` returns the point after this full step: near the maximum Newton's method converges quadratically, so the error left after the step is far smaller than the step, well within the required $10^{-9}$ relative to $d$. Otherwise the step is cut to move $x_0$ by at most $d$ and $s$ by at most 1, then halved until $\ell$ drops by no more than rounding, $10^{-12} n$, or until the fraction `t` of the step taken falls below $10^{-6}$. The tolerance matters: near the maximum the gain is below rounding, and a strict increase test would stall;
3. if the Hessian is not negative definite, or no step length passed, takes the MM step instead.

The loop ends after a handful of iterations on typical samples.

**The example.** Reflecting the hits about 1 maps the sample to itself, so the reflection of the maximum is a maximum too; as there is only one, it has $x_0 = 1$, and the offsets are $\pm 8$ and $\pm 2$. The second score equation becomes

$$\sum\_{i} \frac{r_i^{2} - d^{2}}{r_i^{2} + d^{2}} = 2\\,\frac{64 - d^{2}}{64 + d^{2}} + 2\\,\frac{4 - d^{2}}{4 + d^{2}} = \frac{4\\,(256 - d^{4})}{(64 + d^{2})(4 + d^{2})},$$

which vanishes at $d = 4$. `fit_source` gets there in three iterations, all of them full Newton steps; $x_0$ stays at 1 (up to rounding) because `g_x` is 0 by symmetry:

```text
start    x0 = 1, d = 3.5 (the quartiles are -2.5 and 4.5)            l = -13.81208832
step 1   Newton, ds = 0.1334, taken in full   ->  d = 3.999558       l = -13.78925993
step 2   Newton, ds = 1.1e-4, taken in full   ->  d = 4 - 2.9e-13    l = -13.78925992
step 3   Newton, size 7.2e-14 <= 1e-10        ->  return (1.0, 4.0)
```

</details>

### 追问

- **检验拟合出的模型。** 把在同一批落点上拟合出的 $(\hat x_0, \hat d)$ 代入 `ks_test`，p 值会大得离谱，因为拟合把 $F$ 拉向了 $F_n$：300 次、每次 400 个落点的实验里，没有一个 p 值低于 0.05，平均值是 0.82，而不是一半。*参数 bootstrap*（parametric bootstrap）可以解决这个问题：从拟合出的模型模拟数据，在每份模拟样本上重新拟合，再拿 $D_n$ 和模拟出的值比较。
- **标准误。** $(x_0, d)$ 的费雪信息是 $n/(2d^2)$ 乘以单位矩阵，所以每个估计的标准误约为 $\hat d\sqrt{2/n}$，两个估计渐近不相关。$`n = 400`$、$`d = 2`$ 时为 0.141；300 次模拟拟合中，$`x_0`$ 的标准差是 0.127，$`d`$ 的是 0.150。
- **两个落点不够。** $n = 2$ 时，$`\ell`$ 在整个半圆 $(x_0 - c)^2 + d^2 = h^2$ 上都取到最大值，其中 $c$ 是两个落点的中点，$`h`$ 是它们距离的一半，所以估计不唯一。
- **同时拟合 $d$ 反而让搜索更容易。** $d$ 已知时，200 个各含 25 个落点的样本里，有 59 个在 $x_0$ 上有两个或更多局部最大值；$`d`$ 也作为参数时，联合似然只有一个驻点，从任何起点出发都能到达它。

<details>
<summary>English Original</summary>

- **Testing a fitted model.** Plugging $(\hat x_0, \hat d)$ fitted on the same hits into `ks_test` makes the p-value far too large, because the fit pulls $F$ towards $F_n$: in 300 runs of 400 hits none fell below 0.05 and the mean was 0.82 instead of one half. A parametric bootstrap fixes it: simulate from the fitted model, refit on each simulated sample, and compare $D_n$ with the simulated values.
- **Standard errors.** The Fisher information of $(x_0, d)$ is $n/(2d^2)$ times the identity, so each estimate has standard error about $\hat d\sqrt{2/n}$, and the two are asymptotically uncorrelated. For $n = 400$ and $d = 2$ that is 0.141; 300 simulated fits spread by 0.127 in $x_0$ and 0.150 in $d$.
- **Two hits are not enough.** With $n = 2$, $\ell$ takes its largest value on the whole semicircle $(x_0 - c)^2 + d^2 = h^2$, where $c$ is the midpoint of the hits and $h$ half their distance, so the estimate is not unique.
- **Fitting $d$ as well makes the search easier.** With $d$ known, 59 of 200 samples of 25 hits have two or more local maxima in $x_0$; with $d$ free, the joint likelihood has a single stationary point and every start reaches it.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
from scipy import optimize, stats

# ---- the examples of the statement
for phi, landing in ((0.0, 2.0), (0.7, 2.421), (-1.3, 0.199), (1.56, 48.31)):
    assert abs(2.0 + 0.5 * math.tan(phi) - landing) < 5e-3
hits = emit_photons(2.0, 0.5, 200_000, np.random.default_rng(0))
assert abs(hits.shape[0] / 200_000 - 0.5) < 0.01
assert abs(np.mean((1.5 <= hits) & (hits <= 2.5)) - 0.5) < 0.01 and abs(np.median(hits) - 2.0) < 0.01
assert abs(2 * hits.shape[0] * 0.5 / (math.pi * math.log(2)) - 46_000) < 1_000         # the farthest hit's scale
assert 10_000 < np.abs(hits - 2.0).max() < 200_000
D, p = ks_test(np.array([7.0, -3.0, -7.0, -1.0, -2.0]), -1.0, 2.0)
assert math.isclose(D, 0.3) and round(p, 4) == 0.7591
x0_hat, d_hat = fit_source(np.array([-7.0, -1.0, 3.0, 9.0]))
assert math.isclose(x0_hat, 1.0, abs_tol=1e-9) and math.isclose(d_hat, 4.0, rel_tol=1e-9)


# ---- Part 1: an independent sampler written from the geometry, without angles or tan
def emit_by_rays(x0, d, n_photons, rng):
    u, v = rng.standard_normal((2, n_photons))  # a Gaussian vector points in a uniform direction
    down = v < 0                                # moving towards the line y = 0 from (x0, d)
    return x0 + d * u[down] / -v[down]          # the ray (x0, d) + t (u, v) reaches y = 0 at t = d / -v


rng = np.random.default_rng(1)
a, b = emit_photons(-3.0, 1.5, 40_000, rng), emit_by_rays(-3.0, 1.5, 40_000, rng)
assert stats.ks_2samp(a, b).pvalue > 1e-3 and abs(a.shape[0] - b.shape[0]) < 600
assert ks_test(a, -3.0, 1.5)[1] > 1e-3
wrong = -3.0 + 1.5 * np.tan(rng.uniform(-math.pi, math.pi, 40_000))           # the bug of the warning
assert ks_test(wrong, -3.0, 1.5)[1] > 1e-3 and wrong.shape[0] == 40_000        # right law, twice the hits
assert np.array_equal(emit_photons(0.0, 1.0, 50, np.random.default_rng(5)),
                      emit_photons(0.0, 1.0, 50, np.random.default_rng(5)))
assert emit_photons(0.0, 1.0, 0, rng).shape == (0,)
for bad in ((0.0, 0.0, 10), (0.0, 1.0, -1)):
    try:
        emit_photons(*bad, rng)
        raise AssertionError("expected ValueError")
    except ValueError:
        pass


# ---- Part 2: the statistic from the definition, F_n against F on both sides of every hit
def ks_brute(hits, x0, d):
    n = len(hits)
    ans = 0.0
    for x in hits:
        right = sum(h <= x for h in hits) / n          # F_n(x)
        left = sum(h < x for h in hits) / n            # F_n just below x
        fx = 0.5 + math.atan((x - x0) / d) / math.pi
        ans = max(ans, abs(right - fx), abs(left - fx))
    return ans


cdf = lambda loc, scale: (lambda x: 0.5 + np.arctan((x - loc) / scale) / np.pi)
for _ in range(200):
    n = int(rng.integers(1, 40))
    sample = np.round(rng.standard_cauchy(n) * 2 + 1, int(rng.integers(0, 3)))   # rounding makes ties
    loc, scale = rng.uniform(-2, 3), rng.uniform(0.3, 4)
    D, p = ks_test(sample, loc, scale)
    assert math.isclose(D, ks_brute(sample, loc, scale), abs_tol=1e-12)
    ref = stats.kstest(sample, cdf(loc, scale), method="asymp")
    assert math.isclose(D, ref.statistic, abs_tol=1e-12) and math.isclose(p, ref.pvalue, abs_tol=1e-12)
grid = np.concatenate([np.linspace(1e-3, 4.0, 2000), [0.999999, 1.0, 1.000001]])
assert max(abs(kolmogorov_sf(t) - stats.kstwobign.sf(t)) for t in grid) < 1e-14
assert kolmogorov_sf(0.0) == 1.0 and 0.0 < kolmogorov_sf(10.0) < 1e-80
assert 2 * sum((-1) ** (j - 1) * math.exp(-2 * (j * 0.2) ** 2) for j in range(1, 6)) > 1.08   # the warning
try:
    ks_test(np.array([]), 0.0, 1.0)
    raise AssertionError("expected ValueError")
except ValueError:
    pass

null_rng = np.random.default_rng(2026)                 # under the model: p close to uniform on (0, 1)
p_values = np.array([ks_test(emit_photons(1.0, 2.0, 2_000, null_rng), 1.0, 2.0)[1] for _ in range(2000)])
assert abs(np.mean(p_values < 0.05) - 0.041) < 0.002 and abs(np.mean(p_values) - 0.513) < 0.002
p_scale, p_shift = [], []                              # wrong models on 50 samples of about 10 000 hits
for seed in range(1000, 1050):
    big = emit_photons(1.0, 2.0, 20_000, np.random.default_rng(seed))
    p_scale.append(ks_test(big, 1.0, 2.0 * 1.2)[1])
    p_shift.append(ks_test(big, 1.0 + 0.3, 2.0)[1])
assert 5e-11 < np.median(p_scale) < 6e-11 and max(p_scale) < 2e-6 and 4e-21 < np.median(p_shift) < 5e-21
assert abs(1 - 2 * math.atan(10) / math.pi - 0.063) < 1e-3                     # 6% land beyond 10 d


# ---- Part 3: closed form for three hits, by the Moebius equivariance of the Cauchy family
def mle_three(hits):
    """The map g(z) = (a z + b) / (c z + 1) sends (-1, 0, 1) to the sorted hits, and the fit of
    (-1, 0, 1) is x0 + i d = i / sqrt(3), so the fit of the hits is g(i / sqrt(3))."""
    x1, x2, x3 = np.sort(hits)
    c = (x1 + x3 - 2 * x2) / (x1 - x3)
    a, b = x3 * (c + 1) - x2, x2
    z = (a * 1j / math.sqrt(3) + b) / (c * 1j / math.sqrt(3) + 1)
    return z.real, z.imag


assert np.allclose(fit_source(np.array([-2.0, 1.0, 4.0])), (1.0, math.sqrt(3)))       # symmetric: d = 3 / sqrt(3)
for _ in range(300):
    three = rng.standard_cauchy(3) * 3 + 1
    x0_hat, d_hat = fit_source(three)
    x0_ref, d_ref = mle_three(three)
    assert abs(x0_hat - x0_ref) < 1e-9 * d_ref and abs(d_hat - d_ref) < 1e-9 * d_ref


# ---- Part 3: against a profile-likelihood grid search and Nelder-Mead from several starts
def neg_log_likelihood(params, sample):
    loc, log_scale = params
    scale = math.exp(log_scale)
    return -(len(sample) * math.log(scale / math.pi) - sum(math.log(scale ** 2 + (x - loc) ** 2) for x in sample))


def profile_fit(sample, rounds=8, points=401):
    """Grid search on the profile max over d of l(x0, d), for x0 between the smallest and the largest hit
    (outside, dl/dx0 has one sign). For fixed x0, dl/d(log d) = sum (r^2 - d^2) / (r^2 + d^2) falls as d
    grows, so bisection finds the best d; the profile has one maximum, so it stays inside the window."""
    def best_d(xs):
        r_sq = (sample[None, :] - xs[:, None]) ** 2  # (P, n)
        lo = np.full(xs.shape, math.log(np.ptp(sample)) - 40.0)  # (P,), bounds on log d
        hi = np.full(xs.shape, math.log(np.ptp(sample)))  # (P,)
        for _ in range(100):
            mid = (lo + hi) / 2  # (P,)
            d_sq = np.exp(2 * mid)[:, None]  # (P, 1)
            too_big = np.sum((r_sq - d_sq) / (r_sq + d_sq), axis=1) < 0  # (P,)
            lo, hi = np.where(too_big, lo, mid), np.where(too_big, mid, hi)
        return np.exp((lo + hi) / 2)  # (P,)

    lo_x, hi_x = sample.min(), sample.max()
    for _ in range(rounds):
        xs = np.linspace(lo_x, hi_x, points)  # (P,)
        ds = best_d(xs)  # (P,)
        ll = len(sample) * np.log(ds) - np.log(ds[:, None] ** 2 + (sample[None, :] - xs[:, None]) ** 2).sum(axis=1)
        i = int(np.argmax(ll))
        lo_x, hi_x = xs[max(i - 1, 0)], xs[min(i + 1, points - 1)]
    return xs[i], ds[i]


for _ in range(15):
    sample = rng.standard_cauchy(int(rng.integers(3, 12))) * rng.uniform(0.2, 5) + rng.uniform(-5, 5)
    x0_hat, d_hat = fit_source(sample)
    x0_grid, d_grid = profile_fit(sample)
    assert neg_log_likelihood((x0_hat, math.log(d_hat)), sample) <= neg_log_likelihood((x0_grid, math.log(d_grid)),
                                                                                       sample) + 1e-12
    assert abs(x0_grid - x0_hat) < 1e-5 * d_hat and abs(d_grid - d_hat) < 1e-5 * d_hat
    for _ in range(3):
        start = (rng.uniform(sample.min(), sample.max()), rng.uniform(-3, 3))
        res = optimize.minimize(neg_log_likelihood, start, args=(sample,), method="Nelder-Mead",
                                options={"xatol": 1e-10, "fatol": 1e-13, "maxiter": 20_000})
        assert abs(res.x[0] - x0_hat) < 1e-6 * d_hat and abs(math.exp(res.x[1]) - d_hat) < 1e-6 * d_hat

# ---- Part 3: equivariance, stationarity, hard samples and the errors
sample = rng.standard_cauchy(30) * 2 - 1
x0_hat, d_hat = fit_source(sample)
for shift, scale in ((5.0, 3.0), (-2.0, -0.5)):
    x0_t, d_t = fit_source(shift + scale * sample)
    assert math.isclose(x0_t, shift + scale * x0_hat, abs_tol=1e-9 * abs(scale) * d_hat)
    assert math.isclose(d_t, abs(scale) * d_hat, rel_tol=1e-9)
r = sample - x0_hat                                                             # both scores vanish at the fit
assert abs(np.sum(2 * r / (d_hat ** 2 + r ** 2))) < 1e-9
assert abs(30 - np.sum(2 * d_hat ** 2 / (d_hat ** 2 + r ** 2))) < 1e-9
hard = [np.array([-74.2, -41.9, 1.238, 1.339]),                     # two far clusters: a very flat likelihood
        np.array([0.0, 1e-9, 1.0, 1.0 + 2e-9, 5.0]),               # near-ties
        np.array([-1e6, 0.0, 1.0, 2.0, 1e6]),                      # huge outliers
        np.array([0.0, 0.0, 1.0, 2.0, 3.0])]                       # one value twice, below n / 2
for sample in hard:
    x0_hat, d_hat = fit_source(sample)
    res = optimize.minimize(neg_log_likelihood, (np.median(sample), 0.0), args=(sample,), method="Nelder-Mead",
                            options={"xatol": 1e-12, "fatol": 1e-14, "maxiter": 50_000})
    assert neg_log_likelihood((x0_hat, math.log(d_hat)), sample) <= res.fun + 1e-9
for bad in ([1.0, 2.0], [1.0, 1.0, 2.0], [0.0, 0.0, 1.0, 2.0], [0.0, np.inf, 1.0]):
    try:
        fit_source(np.array(bad))
        raise AssertionError("expected ValueError")
    except ValueError:
        pass
for _ in range(2000):                                  # converges on every random sample, never the RuntimeError
    fit_source(rng.standard_cauchy(int(rng.integers(3, 60))) * 3 + 1)

# ---- follow-ups
fu_rng = np.random.default_rng(11)
fitted_p, x0_hats, d_hats = [], [], []
for _ in range(300):
    sample = emit_photons(1.0, 2.0, 1_000, fu_rng)[:400]    # about 500 hits, the first 400 kept
    x0_hat, d_hat = fit_source(sample)
    x0_hats.append(x0_hat)
    d_hats.append(d_hat)
    fitted_p.append(ks_test(sample, x0_hat, d_hat)[1])
assert np.mean(np.array(fitted_p) < 0.05) == 0.0 and abs(np.mean(fitted_p) - 0.82) < 0.005  # passes far too easily
assert abs(np.std(x0_hats) - 0.127) < 0.002 and abs(np.std(d_hats) - 0.150) < 0.002     # against d sqrt(2 / n)
assert all(abs(s / (2.0 * math.sqrt(2 / 400)) - 1) < 0.15 for s in (np.std(x0_hats), np.std(d_hats)))

two = np.array([1.0, 5.0])                              # n = 2: l is constant on a semicircle
for angle in (0.3, 1.0, 1.4, 2.5):
    assert math.isclose(neg_log_likelihood((3.0 + 2.0 * math.cos(angle), math.log(2.0 * math.sin(angle))), two),
                        neg_log_likelihood((3.0, math.log(2.0)), two))
xs, ss = np.meshgrid(np.linspace(-20, 26, 601), np.linspace(-8, 5, 601), indexing="ij")    # (601, 601) each
grid_ll = 2 * ss - np.log(np.exp(2 * ss) + (1 - xs) ** 2) - np.log(np.exp(2 * ss) + (5 - xs) ** 2)  # l + 2 log pi
assert grid_ll.max() <= -math.log(4 * 2.0 ** 2) + 1e-12                   # and that constant is the maximum

multi_rng, n_multi = np.random.default_rng(12), 0
for _ in range(200):                                    # several local maxima in x0 for known d, one jointly
    sample = multi_rng.standard_cauchy(25) * 2.0
    xs = np.linspace(sample.min(), sample.max(), 4000)
    score = np.sum(2 * (sample[None, :] - xs[:, None]) / (4.0 + (sample[None, :] - xs[:, None]) ** 2), axis=1)
    if np.sum((score[:-1] > 0) & (score[1:] <= 0)) < 2:
        continue
    n_multi += 1
    x0_hat, d_hat = fit_source(sample)
    for _ in range(3):
        start = (multi_rng.uniform(sample.min(), sample.max()), multi_rng.uniform(-2, 3))
        res = optimize.minimize(neg_log_likelihood, start, args=(sample,), method="Nelder-Mead",
                                options={"xatol": 1e-10, "fatol": 1e-13, "maxiter": 20_000})
        assert abs(res.x[0] - x0_hat) < 1e-6 * d_hat
assert n_multi == 59
```

</details>

</details>
