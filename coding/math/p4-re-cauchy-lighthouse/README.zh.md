# 灯塔光束与重尾分布

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 口述数学题 · 概率 | ★☆☆☆☆ | 困难 | RS · RE | probability, heavy-tails, simulation, estimation | 4 个部分 |
<!-- meta:end -->

## 题目

一座灯塔矗立在海中，到一条笔直长海岸线的垂直距离为 $d > 0$。沿海岸线建立一维坐标，记 $x_0$ 为岸上离灯塔最近那一点的坐标。

- **光束方向**：灯塔射出一束细光；从灯塔向海岸线作垂线，光束方向由它与这条垂线的夹角 $\Theta$ 描述。$`\Theta`$ 在 $`(-\pi/2,\; \pi/2)`$ 上均匀分布，因此光束总会照到海岸线上。
- **落点观测**：海岸线上的探测器记录光束落点的坐标 $X$。各次闪光相互独立，且每次的 $d$ 与 $x_0$ 保持不变。

下面是 $d = 2$、$`x_0 = -3`$ 的例子（单位为公里）：

```text
theta =  0       光束垂直射向海岸线    x = -3 + 2 *  0.00  =  -3.00
theta =  pi/4    tan(theta) =  1.00   x = -3 + 2 *  1.00  =  -1.00
theta = -1.45    tan(theta) = -8.24   x = -3 + 2 * -8.24  = -19.48
theta =  1.52    tan(theta) = 19.67   x = -3 + 2 * 19.67  =  36.34
```

以下四个部分均只要求给出推导，不需要写代码。

<details>
<summary>English Original</summary>

A lighthouse stands in the sea at perpendicular distance $d > 0$ from a long straight shore. Put a
coordinate on the shore and let $x_0$ be the coordinate of the shore point nearest the lighthouse. The
lamp sends out a narrow beam; its direction is described by the angle $\Theta$ between the beam and the
perpendicular from the lighthouse to the shore, and $\Theta$ is uniform on $`(-\pi/2,\; \pi/2)`$, so the beam
always reaches the shore. Detectors along the shore record the coordinate $X$ of the point where it lands.
Successive flashes are independent, with the same $d$ and $x_0$ every time.

Example with $d = 2$ and $x_0 = -3$, in kilometres:

```text
theta =  0       beam perpendicular to the shore   x = -3 + 2 *  0.00  =  -3.00
theta =  pi/4    tan(theta) =  1.00                x = -3 + 2 *  1.00  =  -1.00
theta = -1.45    tan(theta) = -8.24                x = -3 + 2 * -8.24  = -19.48
theta =  1.52    tan(theta) = 19.67                x = -3 + 2 * 19.67  =  36.34
```

Each of the four parts asks for a derivation. There is nothing to implement.

</details>

### Part 1 —— 一次闪光落在哪里

推导 $X$ 的累积分布函数（CDF）$`F(x) = P(X \le x)`$ 与概率密度函数（PDF）$`f(x)`$。将 $X$ 写成 $x_0 + dZ$，其中随机变量 $Z$ 的分布既不依赖 $x_0$，也不依赖 $d$；给出 $Z$ 的概率密度函数，并说出这一分布族的名称。$`X`$ 的中位数和四分位数分别在哪里？$`F`$ 的尾部衰减得有多快？

<details>
<summary>English Original</summary>

Derive the distribution function $F(x) = P(X \le x)$ and the density $f$ of $X$. Write $X$ as $x_0 + dZ$
for a random variable $Z$ whose law depends on neither $x_0$ nor $d$, give the density of $Z$, and name
the family. Where are the median and the quartiles of $X$, and how fast does the tail of $F$ decay?

</details>

### Part 2 —— 对多次闪光取平均

$E[X]$ 存在吗？再设 $X_1, \dots, X_n$ 是 $n$ 次闪光的落点，对任意 $n$ 求样本均值 $\bar X_n = \frac1n \sum_{i=1}^{n} X_i$ 的精确分布。用 $\bar X_n$ 来定位灯塔，这一结论说明了什么？常见的“取平均能把误差缩小到原来的 $1/\sqrt n$”这一论证，究竟在哪一步失效了？

<details>
<summary>English Original</summary>

Does $E[X]$ exist? Then let $X_1, \dots, X_n$ be the positions of $n$ flashes and find the exact
distribution of the sample mean $\bar X_n = \frac1n \sum_{i=1}^{n} X_i$ for every $n$. What does the answer
say about using $\bar X_n$ to locate the lighthouse, and which step of the usual "averaging shrinks the
error by $\sqrt n$" argument fails?

</details>

### Part 3 —— 真正会收敛的估计量

本部分中 $d$ 已知、$`x_0`$ 未知，唯一观测数据是记录到的 $n$ 个落点，角度不可观测。相关定义如下：

- **相合（consistent）**：若一列估计量 $T_n = T_n(X_1, \dots, X_n)$ 依概率收敛到 $x_0$，则称其为*相合*的。
- **渐近方差（asymptotic variance）**：若 $`\sqrt n\;(T_n - x_0)`$ 依分布收敛到 $`N(0,\; v)`$，则称该估计量的*渐近方差*为 $v$；在所有相合估计量中，$`v`$ 越小越好。
- **费雪信息（Fisher information）**：作为比较基准，定义 $\theta = x_0$ 处的费雪信息为 $`I = E\bigl[(\partial_\theta \ln f(X; \theta))^{2}\bigr]`$，其中 $`f(\cdot\;; \theta)`$ 是将 Part 1 密度中的 $x_0$ 替换为 $\theta$ 得到的概率密度函数。
- **有效（efficient）**：渐近方差达到 $v = 1/I$ 的估计量称为*有效*的。

请给出 $x_0$ 的两个相合估计量，分别证明其相合性，计算 $I$ 及两个估计量各自的渐近方差，并说明哪一个是有效的、另一个相差多少。

<details>
<summary>English Original</summary>

For this part $d$ is known, $x_0$ is not, and the $n$ recorded positions are the only data; the angles are
not observed. Call a sequence of estimators $T_n = T_n(X_1, \dots, X_n)$ *consistent* if
$T_n \to x_0$ in probability, and say it has *asymptotic variance* $v$ if
$`\sqrt n\;(T_n - x_0)`$ converges in distribution to $`N(0,\; v)`$; among consistent estimators,
smaller $v$ is better. The benchmark is the *Fisher information*
$I = E\bigl[(\partial_\theta \ln f(X; \theta))^{2}\bigr]$ at $\theta = x_0$, where $`f(\cdot\;; \theta)`$ is
the density of Part 1 with $x_0$ replaced by $\theta$; an estimator with $v = 1/I$ is called *efficient*.

Give two consistent estimators of $x_0$, prove that each one is consistent, compute $I$ and the asymptotic
variance of each estimator, and say which one is efficient and by how much the other misses.

</details>

### Part 4 —— 模拟要验证出什么

假设现在用数值模拟检验上述三个结论（随机抽取角度并计算落点）：

1. $X$ 的分布；
2. $\bar X_n$ 的分布；
3. Part 3 中各估计量的收敛速度。

对以上每项，请说明你要测量的统计量以及理论推导预测该统计量的数值。此外，在 $R$ 次重复实验上计算均方误差（MSE）$`\frac1R \sum_{r=1}^{R} (T^{(r)} - x_0)^{2}`$ 在此处并不合适：请说明原因，并给出一个表现稳定的替代误差度量。

<details>
<summary>English Original</summary>

Suppose the three conclusions above are now checked numerically, by drawing angles and forming the landing
positions. For each of them — the law of $X$, the law of $\bar X_n$, the rate at which the estimators of
Part 3 converge — name the quantity you would measure and the number your derivation predicts for it. The
mean-squared error $\frac1R \sum_{r=1}^{R} (T^{(r)} - x_0)^{2}$ over $R$ repetitions is a poor
instrument here; say why, and give a measure of error that behaves.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

推导前先与面试官确认两点：

- 光束是在*角度*上均匀分布，而不是落点位置均匀分布；
- Part 3 中未知参数只有 $x_0$（$`d`$ 已知）。

此外，给出每个数值时都要说明它是精确值、渐近极限，还是模拟估计值。

<details>
<summary>English Original</summary>

Settle two things with the interviewer first: the beam is uniform in *angle*, not in landing position, and
in Part 3 only $x_0$ is unknown. Say of every number whether it is exact, an asymptotic limit or a
simulation estimate.

</details>

### Part 1

把海岸线置于横轴上，灯塔位于点 $x_0$ 正上方高度为 $d$ 处。以角度 $\Theta$ 射出的光束在竖直方向行进 $d$、水平方向行进 $d \tan\Theta$ 后落到岸上，因此 $X = x_0 + d \tan\Theta$。正切函数在 $`(-\pi/2,\; \pi/2)`$ 上是严格递增的双射，映射到整条实轴；又因为 $\Theta$ 均匀分布，满足 $P(\Theta \le a) = (a + \pi/2)/\pi$，所以：

$$F(x) = P\left(\Theta \le \arctan\frac{x - x_0}{d}\right) = \frac{1}{2} + \frac{1}{\pi}\arctan\frac{x - x_0}{d}, \qquad f(x) = F'(x) = \frac{d}{\pi\left(d^{2} + (x - x_0)^{2}\right)} .$$

由上式可得该分布的核心性质：

- **标准化与分布族**：记 $Z = \tan\Theta$，则 $X = x_0 + dZ$，其中 $Z$ 的密度为 $1/(\pi(1 + z^{2}))$，即*标准柯西分布*（standard Cauchy distribution），因此 $`X \sim \mathrm{Cauchy}(x_0,\; d)`$。
- **中位数与四分位数**：$`F`$ 关于 $x_0$ 对称且 $F(x_0) = 1/2$，故中位数为 $x_0$；又因为 $F(x_0 \pm d) = \frac12 \pm \frac{\arctan 1}{\pi} = \frac12 \pm \frac14$，故下四分位数和上四分位数分别为 $x_0 - d$ 与 $x_0 + d$。
- **重尾衰减**：当 $x \to \infty$ 时，$`1 - F(x) = \frac{1}{\pi}\arctan\frac{d}{x - x_0} \sim \frac{d}{\pi (x - x_0)}`$，按 $1/x$ 阶衰减，远慢于正态分布的 $e^{-x^{2}/2}$。从几何上看，几乎擦着海岸线、与海岸线夹角不到 $\varepsilon$ 的光束虽然概率只有 $2\varepsilon/\pi$，但落点却在 $d \cot\varepsilon \approx d/\varepsilon$ 以外。

<details>
<summary>English Original</summary>

Put the shore on the horizontal axis and the lighthouse at height $d$ above the point $x_0$. A beam at
angle $\Theta$ covers $d$ vertically and $d \tan\Theta$ horizontally before it lands, so
$X = x_0 + d \tan\Theta$. On $`(-\pi/2,\; \pi/2)`$ the tangent is a strictly increasing bijection onto the
whole line, and $P(\Theta \le a) = (a + \pi/2)/\pi$, so

$$F(x) = P\left(\Theta \le \arctan\frac{x - x_0}{d}\right) = \frac{1}{2} + \frac{1}{\pi}\arctan\frac{x - x_0}{d}, \qquad f(x) = F'(x) = \frac{d}{\pi\left(d^{2} + (x - x_0)^{2}\right)} .$$

With $Z = \tan\Theta$ this reads $X = x_0 + dZ$, where $Z$ has density $1/(\pi(1 + z^{2}))$: the
*standard Cauchy* distribution, so $`X \sim \mathrm{Cauchy}(x_0,\; d)`$. As $F$ is symmetric about $x_0$ with
$F(x_0) = 1/2$, the median is $x_0$; and
$F(x_0 \pm d) = \frac12 \pm \frac{\arctan 1}{\pi} = \frac12 \pm \frac14$, so the lower and upper quartiles
are $x_0 - d$ and $x_0 + d$. The tail, though, is heavy:
$1 - F(x) = \frac{1}{\pi}\arctan\frac{d}{x - x_0} \sim \frac{d}{\pi (x - x_0)}$ as $x \to \infty$, of order
$1/x$ rather than the $e^{-x^{2}/2}$ of a normal law: beams within $\varepsilon$ of grazing the shore
have probability only $2\varepsilon/\pi$, but land beyond $d \cot\varepsilon \approx d/\varepsilon$.

</details>

### Part 2

**期望不存在。** 令 $z = x - x_0$，有：

$`\displaystyle E\bigl\lvert X - x_0 \bigr\rvert = \frac{d}{\pi}\int_{-\infty}^{\infty} \frac{\lvert z \rvert}{d^{2} + z^{2}}\;dz = \frac{2d}{\pi}\int_{0}^{\infty} \frac{z}{d^{2} + z^{2}}\;dz = \frac{d}{\pi}\Bigl[\ln (d^{2} + z^{2})\Bigr]_{0}^{\infty} = \infty .`$

正部和负部同时发散，因此 $E[X]$ 没有定义，而非等于 $\pm\infty$。对称性也无法挽救这一点：若在 $x_0 - M$ 和 $x_0 + cM$ 处截断，极限会变为 $x_0 + \frac{d}{\pi}\ln c$，取决于两侧尾部截断的相对比例。

**样本均值的分布。** 标准柯西随机变量 $Z$ 的*特征函数*（characteristic function）为 $\varphi_Z(t) = E\bigl[e^{itZ}\bigr] = e^{-\lvert t \rvert}$。可从拉普拉斯密度 $g(x) = \frac12 e^{-\lvert x \rvert}$ 出发：其傅里叶变换可直接初等求得，为 $`\int e^{isx} g(x)\;dx = \frac{1}{2}\bigl(\frac{1}{1 - is} + \frac{1}{1 + is}\bigr) = \frac{1}{1 + s^{2}}`$。该函数关于 $s$ 可积，由傅里叶反演公式得 $`\frac12 e^{-\lvert x \rvert} = \frac{1}{2\pi}\int e^{-isx}(1 + s^{2})^{-1}\;ds`$；令 $x = -t$ 并乘以 2，即得所需积分：

$`\displaystyle e^{-\lvert t \rvert} = \int_{-\infty}^{\infty} e^{ist}\;\frac{ds}{\pi (1 + s^{2})} = \varphi_Z(t).`$

由此可得 $\varphi_X(t) = e^{itx_0}\varphi_Z(dt) = \exp\bigl(itx_0 - d\lvert t \rvert\bigr)$。各次闪光相互独立，因此 $\varphi_{\bar X_n}(t) = \varphi_X(t/n)^{n} = \exp\bigl(itx_0 - d\lvert t \rvert\bigr) = \varphi_X(t)$。特征函数唯一确定分布，故对任意 $n$ 均有：

$`\displaystyle \bar X_n \sim \mathrm{Cauchy}(x_0,\; d), \qquad P\bigl(\lvert \bar X_n - x_0 \rvert > 10 d\bigr) = 1 - \frac{2}{\pi}\arctan 10 \approx 6.3\% .`$

也就是说，一百万次闪光的样本均值与单次闪光服从完全相同的分布。$`\bar X_n`$ 不是相合估计量，为它附上 $\sigma/\sqrt n$ 的误差棒毫无意义。

**失效的步骤。** 常规论证在第一步就失效了：$`\mathrm{Var}(\bar X_n) = \sigma^{2}/n`$ 和大数定律都要求 $E\lvert X \rvert < \infty$。实际上，$`P(\lvert X - x_0 \rvert > nd) \approx \frac{2}{\pi n}`$——无论 $n$ 取多大，落在距 $x_0$ 超过 $nd$ 之外的闪光期望个数始终约为 $2/\pi$，而单是其中一次极端闪光，就能把 $\bar X_n$ 拉偏 $d$ 的量级。柯西分布是指标为 1 的对称*稳定分布*（symmetric stable law），恰好处于临界点：取平均既不会让分布收紧，也不会让它扩散。

<details>
<summary>English Original</summary>

**The expectation does not exist.** With $z = x - x_0$,

$$E\bigl\lvert X - x_0 \bigr\rvert = \frac{d}{\pi}\int\_{-\infty}^{\infty} \frac{\lvert z \rvert}{d^{2} + z^{2}}\\;dz = \frac{2d}{\pi}\int\_{0}^{\infty} \frac{z}{d^{2} + z^{2}}\\;dz = \frac{d}{\pi}\Bigl[\ln (d^{2} + z^{2})\Bigr]\_{0}^{\infty} = \infty .$$

The positive and the negative part both diverge, so $E[X]$ is undefined rather than $\pm\infty$, and
symmetry does not rescue it: truncating at $x_0 - M$ and $x_0 + cM$ leaves $x_0 + \frac{d}{\pi}\ln c$ in the
limit, so the value depends on how the two tails are trimmed.

**The law of the sample mean.** For standard Cauchy $Z$ the *characteristic function* is
$\varphi_Z(t) = E\bigl[e^{itZ}\bigr] = e^{-\lvert t \rvert}$. Start from the Laplace density
$g(x) = \frac12 e^{-\lvert x \rvert}$, whose transform is elementary:
$`\int e^{isx} g(x)\;dx = \frac{1}{2}\bigl(\frac{1}{1 - is} + \frac{1}{1 + is}\bigr) = \frac{1}{1 + s^{2}}`$.
That is integrable in $s$, so Fourier inversion gives
$`\frac12 e^{-\lvert x \rvert} = \frac{1}{2\pi}\int e^{-isx}(1 + s^{2})^{-1}\;ds`$; read at $x = -t$ and
doubled, it is exactly the integral wanted:

$$e^{-\lvert t \rvert} = \int\_{-\infty}^{\infty} e^{ist}\\;\frac{ds}{\pi (1 + s^{2})} = \varphi_Z(t).$$

Hence $\varphi_X(t) = e^{itx_0}\varphi_Z(dt) = \exp\bigl(itx_0 - d\lvert t \rvert\bigr)$, and for independent
flashes $\varphi_{\bar X_n}(t) = \varphi_X(t/n)^{n} = \exp\bigl(itx_0 - d\lvert t \rvert\bigr) = \varphi_X(t)$.
A characteristic function determines the law, so for every $n$

$$\bar X_n \sim \mathrm{Cauchy}(x_0,\\; d), \qquad P\bigl(\lvert \bar X_n - x_0 \rvert > 10 d\bigr) = 1 - \frac{2}{\pi}\arctan 10 \approx 6.3\\% .$$

The average of a million flashes has exactly the law of one flash; $\bar X_n$ is not consistent, and an
error bar $\sigma/\sqrt n$ would be meaningless.

The step that fails is the first one: $\mathrm{Var}(\bar X_n) = \sigma^{2}/n$ and the law of large numbers
both need a finite $E\lvert X \rvert$. What happens instead is that
$P(\lvert X - x_0 \rvert > nd) \approx \frac{2}{\pi n}$: whatever $n$ is, about $2/\pi$ flashes are expected
further than $nd$ from $x_0$, and one of those alone moves $\bar X_n$ by order $d$. Cauchy is the symmetric
stable law of index 1, the one index at which averaging neither concentrates nor spreads.

</details>

### Part 3

下面两个估计量都通过求解方程 $\sum_i \psi\bigl((X_i - \theta)/d\bigr) = 0$ 得到，区别仅在于 $\psi$ 的选择，而关键全在于 $\psi$ 的增长速度。样本均值对应 $\psi(r) = r$：落在 $`1000\;d`$ 处的闪光权重是落在 $d$ 处的闪光的一千倍，这正是 Part 2 失效的根源。

**样本中位数** $\hat m_n = X_{(\lceil n/2 \rceil)}$ 对应 $\psi(r) = \mathrm{sign}(r)$。

- *相合性*：固定 $\varepsilon > 0$，令 $\delta = \frac{1}{\pi}\arctan\frac{\varepsilon}{d} > 0$，则 $p = 1 - F(x_0 + \varepsilon) = \frac12 - \delta$。若 $\hat m_n \ge x_0 + \varepsilon$，则至少有一半闪光落在 $x_0 + \varepsilon$ 或更远处，由*霍夫丁不等式*（Hoeffding's inequality）得 $`P(\hat m_n \ge x_0 + \varepsilon) \le P\bigl(\mathrm{Bin}(n,\; p) \ge n/2\bigr) \le e^{-2n\delta^{2}}`$；下侧对称。该上界关于 $n$ 可求和，由 Borel–Cantelli 引理可得 $\hat m_n \to x_0$ 几乎必然成立。整个证明只用到 $F$，不需要任何矩。
- *渐近方差*：记 $B_n$ 为满足 $X_i \le x_0 + u/\sqrt n$ 的闪光数，则 $`B_n \sim \mathrm{Bin}(n,\; q_n)`$，其中 $q_n = F(x_0 + u/\sqrt n) = \frac12 + \frac{f(x_0) u}{\sqrt n} + o(n^{-1/2})$。事件 $\sqrt n (\hat m_n - x_0) > u$ 等价于 $B_n < \lceil n/2 \rceil$；又因 $q_n(1 - q_n) \to \frac14$，由二项分布的中心极限定理（CLT）得：

$`\displaystyle P\bigl(\sqrt n (\hat m_n - x_0) > u\bigr) = P\left(\frac{B_n - n q_n}{\sqrt{n q_n (1 - q_n)}} < -2 f(x_0) u + o(1)\right) \longrightarrow \Phi\bigl(-2 f(x_0) u\bigr),`$

即 $`\sqrt n (\hat m_n - x_0) \Rightarrow N\bigl(0,\; 1/(4 f(x_0)^{2})\bigr)`$。代入 $f(x_0) = 1/(\pi d)$，得到 $v_{\mathrm{med}} = \pi^{2} d^{2}/4$，渐近标准差为 $`\sqrt{v_{\mathrm{med}}/n} = \pi d/(2\sqrt n) \approx 1.57\;d/\sqrt n`$。

**最大似然估计（MLE）** $\hat\theta_n$ 最大化对数似然函数：

$`\displaystyle \ell(\theta) = -\sum_{i=1}^{n} \ln\left(d^{2} + (X_i - \theta)^{2}\right) + \text{常数}, \qquad \ell'(\theta) = \frac{1}{d}\sum_{i=1}^{n} \psi\left(\frac{X_i - \theta}{d}\right), \quad \psi(r) = \frac{2r}{1 + r^{2}} .`$

这里的 $\psi$ 不仅有界，而且是*重下降*（redescending）的：当 $\lvert r \rvert \to \infty$ 时 $\psi(r) \to 0$，因此 100 公里外的闪光对估计值的拉动作用甚至小于 2 公里外的闪光。这不是人为添加的稳健化技巧，而是柯西分布重尾结构自然导出的最优权重。

- *相合性*：对固定 $\theta$，对数似然比 $\ln\frac{d^{2} + (X - \theta)^{2}}{d^{2} + (X - x_0)^{2}}$ 是关于 $X$ 的有界函数；对任意样本，它关于 $\theta$ 是 $1/d$-Lipschitz 连续的。因此大数定律无需任何矩，且在任意紧集上一致收敛：

$$\frac{1}{n}\bigl[\ell(\theta) - \ell(x_0)\bigr] \longrightarrow -K(\theta) = -\ln\left(1 + \frac{(\theta - x_0)^{2}}{4 d^{2}}\right) \quad \text{几乎必然},$$

其中 $K(\theta)$ 是两个分布之间的 KL 散度（Kullback–Leibler divergence），仅在 $\theta = x_0$ 处为零，其余处处为正。对于远离 $x_0$ 的 $\theta$，无需一致收敛性：若 $\theta > \hat m_n$，则至少一半闪光距 $\theta$ 至少为 $\theta - \hat m_n$，于是 $\frac1n \ell(\theta) \le -\frac12 \ln\bigl(d^{2} + (\theta - \hat m_n)^{2}\bigr) - \ln d$；而由 $E \ln(1 + Z^{2}) = 2 \ln 2 < \infty$ 可知 $\frac1n \ell(x_0) \to -\ln (4d^{2})$，因此 $x_0 \pm 8d$ 之外的所有 $\theta$ 最终都不如 $x_0$。由此得 $\hat\theta_n \to x_0$ 几乎必然成立。

- *渐近方差*：在 $x_0$ 处展开得分函数（score function）得 $`0 = \ell'(\hat\theta_n) = \ell'(x_0) + \ell''(x_0)(\hat\theta_n - x_0) + \dots`$。虽然 $X$ 没有任何矩，但 $\ell'(x_0)$ 的每一项均有界，普通中心极限定理照常适用；由对称性其均值为零，方差即费雪信息：

$`\displaystyle I = \mathrm{Var}\left(\frac{\psi(Z)}{d}\right) = \frac{4}{\pi d^{2}}\int_{-\infty}^{\infty} \frac{z^{2}}{(1 + z^{2})^{3}}\;dz = \frac{4}{\pi d^{2}} \cdot \frac{\pi}{8} = \frac{1}{2 d^{2}} ,`$

同时 $-\frac1n \ell''(x_0) \to I$。因此 $`\sqrt n (\hat\theta_n - x_0) \Rightarrow N(0,\; 1/I)`$，即 $v_{\mathrm{mle}} = 2 d^{2}$、$`\sqrt{v_{\mathrm{mle}}/n} = \sqrt 2\;d/\sqrt n`$。最大似然估计达到了克拉美-罗下界 $1/I$，是*有效*估计量；而样本中位数的渐近相对效率为 $v_{\mathrm{mle}} / v_{\mathrm{med}} = 8/\pi^{2} \approx 0.81$，即要达到相同精度，中位数需要多约 23% 的闪光次数。

- *数值计算*：去分母后 $\ell'(\theta) = 0$ 是 $2n - 1$ 次多项式方程，实根并不唯一——在 $n = 25$ 时，约四分之一的样本会让 $\ell(\theta)$ 出现两个及以上局部极大值。因此 MLE 应取全局最大值点，而非方程的“唯一”根；工程上通常以样本中位数 $\hat m_n$ 为初值运行牛顿法。

<details>
<summary>English Original</summary>

Both estimators below solve $\sum_i \psi\bigl((X_i - \theta)/d\bigr) = 0$ for some $\psi$, and everything
turns on how fast $\psi$ grows. The sample mean is the case $\psi(r) = r$, where a flash at $`1000\;d`$
carries a thousand times the weight of one at $d$: that is Part 2.

**The sample median** $\hat m_n = X_{(\lceil n/2 \rceil)}$ is the case $\psi(r) = \mathrm{sign}(r)$.

*Consistency.* Fix $\varepsilon > 0$ and put $\delta = \frac{1}{\pi}\arctan\frac{\varepsilon}{d} > 0$, so
that $p = 1 - F(x_0 + \varepsilon) = \frac12 - \delta$. If $\hat m_n \ge x_0 + \varepsilon$ then at least
half the flashes landed at $x_0 + \varepsilon$ or beyond, so Hoeffding's inequality gives
$`P(\hat m_n \ge x_0 + \varepsilon) \le P\bigl(\mathrm{Bin}(n,\; p) \ge n/2\bigr) \le e^{-2n\delta^{2}}`$, and
symmetrically below. That is summable in $n$, so Borel–Cantelli gives $\hat m_n \to x_0$ almost surely;
only $F$ entered, no moment.

*Asymptotic variance.* Let $B_n$ count the flashes with $X_i \le x_0 + u/\sqrt n$, so that
$`B_n \sim \mathrm{Bin}(n,\; q_n)`$ and
$q_n = F(x_0 + u/\sqrt n) = \frac12 + \frac{f(x_0) u}{\sqrt n} + o(n^{-1/2})$. Now
$\sqrt n (\hat m_n - x_0) > u$ holds exactly when $B_n < \lceil n/2 \rceil$, and $q_n(1 - q_n) \to \frac14$,
so the central limit theorem for the binomial gives

$$P\bigl(\sqrt n (\hat m_n - x_0) > u\bigr) = P\left(\frac{B_n - n q_n}{\sqrt{n q_n (1 - q_n)}} \< -2 f(x_0) u + o(1)\right) \longrightarrow \Phi\bigl(-2 f(x_0) u\bigr),$$

that is $`\sqrt n (\hat m_n - x_0) \Rightarrow N\bigl(0,\; 1/(4 f(x_0)^{2})\bigr)`$. With $f(x_0) = 1/(\pi d)$,
$v_{\mathrm{med}} = \pi^{2} d^{2}/4$ and $`\sqrt{v_{\mathrm{med}}/n} = \pi d/(2\sqrt n) \approx 1.57\;d/\sqrt n`$.

**The maximum likelihood estimator** $\hat\theta_n$ maximises

$$\ell(\theta) = -\sum\_{i=1}^{n} \ln\left(d^{2} + (X_i - \theta)^{2}\right) + \text{const}, \qquad \ell'(\theta) = \frac{1}{d}\sum\_{i=1}^{n} \psi\left(\frac{X_i - \theta}{d}\right), \quad \psi(r) = \frac{2r}{1 + r^{2}} .$$

This $\psi$ is not merely bounded but *redescending*: $\psi(r) \to 0$ as $\lvert r \rvert \to \infty$, so a
flash 100 km out pulls less than one 2 km out — not an ad-hoc robustification, but what the Cauchy tail
makes optimal.

*Consistency.* The log-likelihood ratio $\ln\frac{d^{2} + (X - \theta)^{2}}{d^{2} + (X - x_0)^{2}}$ is a
bounded function of $X$ for fixed $\theta$, and $1/d$-Lipschitz in $\theta$ for any sample, so the law of
large numbers needs no moment and its convergence is uniform on compact sets:

$$\frac{1}{n}\bigl[\ell(\theta) - \ell(x_0)\bigr] \longrightarrow -K(\theta) = -\ln\left(1 + \frac{(\theta - x_0)^{2}}{4 d^{2}}\right) \quad \text{almost surely},$$

where $K$ is the Kullback–Leibler divergence between the two laws, positive except at $\theta = x_0$. Far
out no uniformity is needed: if $\theta > \hat m_n$ then half the flashes are at distance
$\theta - \hat m_n$ or more from $\theta$, so
$\frac1n \ell(\theta) \le -\frac12 \ln\bigl(d^{2} + (\theta - \hat m_n)^{2}\bigr) - \ln d$, while
$\frac1n \ell(x_0) \to -\ln (4d^{2})$ since $E \ln(1 + Z^{2}) = 2 \ln 2$ is finite, so every $\theta$ beyond
$x_0 \pm 8d$ is eventually beaten by $x_0$. Hence $\hat\theta_n \to x_0$ almost surely.

*Asymptotic variance.* Expand the score at $x_0$:
$0 = \ell'(\hat\theta_n) = \ell'(x_0) + \ell''(x_0)(\hat\theta_n - x_0) + \dots$. The summands of
$\ell'(x_0)$ are bounded, so the ordinary central limit theorem applies although $X$ has no moments at all;
they are centred by symmetry, and their variance is the Fisher information

$$I = \mathrm{Var}\left(\frac{\psi(Z)}{d}\right) = \frac{4}{\pi d^{2}}\int\_{-\infty}^{\infty} \frac{z^{2}}{(1 + z^{2})^{3}}\\;dz = \frac{4}{\pi d^{2}} \cdot \frac{\pi}{8} = \frac{1}{2 d^{2}} ,$$

while $-\frac1n \ell''(x_0) \to I$ as well. So $`\sqrt n (\hat\theta_n - x_0) \Rightarrow N(0,\; 1/I)`$ with
$v_{\mathrm{mle}} = 2 d^{2}$ and $`\sqrt{v_{\mathrm{mle}}/n} = \sqrt 2\;d/\sqrt n`$: the estimator
attains $1/I$ and is efficient. The median's efficiency is
$v_{\mathrm{mle}} / v_{\mathrm{med}} = 8/\pi^{2} \approx 0.81$: 23% more flashes for the same precision.

*Computing it.* Cleared of denominators, $\ell'(\theta) = 0$ is a polynomial equation of degree $2n - 1$
whose roots need not be unique: at $n = 25$, about a quarter of the samples give $\ell$ two or more
local maxima, so the estimator is the global maximiser and not "the" root; Newton's method started at
$\hat m_n$ is the usual recipe.

</details>

### Part 4

**$`X`$ 的分布。** 抽取均匀角度并计算 $X_i = x_0 + d \tan\Theta_i$，然后测量经验分布函数 $F_n$ 与推导出的 $F$ 之间的*柯尔莫哥洛夫-斯米尔诺夫距离*（Kolmogorov–Smirnov distance）$`D_n = \sup_x \lvert F_n(x) - F(x) \rvert`$。理论预测值与具体的 $F$ 无关：只要 $F$ 正确，$`\sqrt n D_n`$ 就收敛到 Kolmogorov 极限分布，其均值为 $`\sqrt{\pi/2}\;\ln 2 \approx 0.869`$，95% 分位点为 $1.358$。若将尺度参数 $d$ 搞错 30%，$`D_n`$ 会稳定在某个正常数上，导致 $\sqrt n D_n$ 随 $\sqrt n$ 发散。

**$`\bar X_n`$ 的分布。** 这里绝不能用均方误差（MSE）：由于 $E[(X - x_0)^{2}] = \infty$，$`\frac1R \sum_r (\bar X_n^{(r)} - x_0)^{2}`$ 随 $R$ 增大根本没有极限——它完全由 $R$ 次重复中最极端的那一次主导，重复次数越多反而越往上漂。应当改用*中位绝对误差*（median absolute error）$`\mathrm{med}_r \lvert \bar X_n^{(r)} - x_0 \rvert`$，它只依赖分位数。因为 $P(\lvert X - x_0 \rvert \le d) = \frac{2}{\pi}\arctan 1 = \frac12$，对任意 $n$，样本均值对应的中位绝对误差都精确等于 $d$。

**Part 3 估计量的收敛速度。** 用同样的中位绝对误差，在多个不同的样本量 $n$ 上测试。由 $`\sqrt n (T_n - x_0) \Rightarrow N(0,\; v)`$ 与 $\Phi^{-1}(3/4) \approx 0.6745$ 可得，该误差渐近为 $0.6745 \sqrt{v/n}$：

- **样本中位数**：约 $`1.06\;d/\sqrt n`$；
- **最大似然估计**：约 $`0.954\;d/\sqrt n`$；
- **样本均值**：恒为 $d$，不随 $n$ 衰减。

把样本量 $n$ 扩大为 16 倍时，前两个估计量的中位绝对误差必须缩小到四分之一，而样本均值保持不变——这一组对照即可同时验证全部三个结论。

<details>
<summary>English Original</summary>

**The law of $X$.** Draw angles, form $X_i = x_0 + d \tan\Theta_i$, and measure the Kolmogorov–Smirnov
distance $D_n = \sup_x \lvert F_n(x) - F(x) \rvert$ between the empirical distribution function and the
derived $F$. The prediction does not depend on $F$: if $F$ is right, $\sqrt n D_n$ converges to the
Kolmogorov law, whose mean is $`\sqrt{\pi/2}\;\ln 2 \approx 0.869`$ and whose 95th percentile is $1.358$. Get
the scale wrong by 30% and $D_n$ instead settles at a positive constant, so $\sqrt n D_n$ grows like
$\sqrt n$.

**The law of $\bar X_n$.** Mean-squared error is the wrong instrument: $E[(X - x_0)^{2}] = \infty$, so
$\frac1R \sum_r (\bar X_n^{(r)} - x_0)^{2}$ has no limit in $R$ — it is set by the largest of the $R$
repetitions and drifts up as more arrive. Use the *median absolute error*
$`\mathrm{med}_r \lvert \bar X_n^{(r)} - x_0 \rvert`$, which needs only a quantile; since
$P(\lvert X - x_0 \rvert \le d) = \frac{2}{\pi}\arctan 1 = \frac12$, it is exactly $d$, for every $n$.

**The rate of Part 3.** The same measure, at several $n$. From
$`\sqrt n (T_n - x_0) \Rightarrow N(0,\; v)`$ and $\Phi^{-1}(3/4) \approx 0.6745$ it is about
$0.6745 \sqrt{v/n}$, that is $`1.06\;d/\sqrt n`$ for the median and $`0.954\;d/\sqrt n`$ for the maximum
likelihood estimator, against a flat $d$ for the sample mean. Multiplying $n$ by 16 must divide the first
two by 4 and leave the third alone: that one comparison separates all three conclusions.

</details>

### 追问

- **同时估计未知的 $x_0$ 与 $d$**：由四分位数 $Q_1 = x_0 - d$ 和 $Q_3 = x_0 + d$ 可直接构造 $\hat x_0 = (\hat Q_1 + \hat Q_3)/2$ 与 $\hat d = (\hat Q_3 - \hat Q_1)/2$，仅需排序一次。两参数的费雪信息矩阵（Fisher information matrix）为 $\frac{1}{2 d^{2}}$ 倍单位阵，说明渐近意义下两个参数的估计互不干扰。
- **基于经验特征函数的一趟估计**：记 $\hat\varphi_n(t) = \frac1n \sum_j e^{itX_j}$。由 $\varphi_X(t) = \exp(itx_0 - d\lvert t \rvert)$ 可知，对任意固定的 $t \neq 0$，$`-\ln\lvert \hat\varphi_n(t) \rvert / \lvert t \rvert`$ 都是 $d$ 的相合估计量；由于复数辐角取值于 $`(-\pi,\; \pi]`$，$`\arg \hat\varphi_n(t) / t`$ 仅在 $\lvert t x_0 \rvert < \pi$ 时为 $x_0$ 的相合估计量。该方法只需单遍扫描数据，无需排序。
- **比值统计量的重尾陷阱**：两个独立标准正态随机变量之比 $N_1/N_2$ 服从标准柯西分布。只要某个统计量写成比值形式且分母可能逼近零，就会出现同样的 $1/x$ 重尾，单纯多次运行取平均也无法消除波动。

<details>
<summary>English Original</summary>

- If $d$ is unknown as well, $Q_1 = x_0 - d$ and $Q_3 = x_0 + d$ give $\hat x_0 = (\hat Q_1 + \hat Q_3)/2$ and
  $\hat d = (\hat Q_3 - \hat Q_1)/2$ for one sort; the two-parameter information matrix is
  $\frac{1}{2 d^{2}}$ times the identity, so the two parameters do not interfere asymptotically.
- With $\hat\varphi_n(t) = \frac1n \sum_j e^{itX_j}$ and $\varphi_X(t) = \exp(itx_0 - d\lvert t \rvert)$,
  $-\ln\lvert \hat\varphi_n(t) \rvert / \lvert t \rvert$ is consistent for $d$ at every fixed $t \neq 0$;
  the argument is read in $`(-\pi,\; \pi]`$, so $\arg \hat\varphi_n(t) / t$ needs
  $\lvert t x_0 \rvert < \pi$ to be consistent for $x_0$. One pass over the data, no sort.
- The ratio $N_1/N_2$ of two independent standard normals is standard Cauchy: whenever a statistic is a
  ratio, a denominator that can come close to zero gives the same $1/x$ tail, and averaging runs will not
  tame it.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import math

import numpy as np
from scipy import integrate, stats

X0, D = -3.0, 2.0                    # the example: x0 = -3 km along the shore, d = 2 km out to sea
rng = np.random.default_rng(2026)


def cdf(x, loc=X0, scale=D):
    return 0.5 + np.arctan((np.asarray(x, dtype=float) - loc) / scale) / math.pi


def pdf(x, loc=X0, scale=D):
    return scale / (math.pi * (scale ** 2 + (np.asarray(x, dtype=float) - loc) ** 2))


def flashes(shape):
    """The physical model only: uniform angles through tan, with no Cauchy sampler involved."""
    return X0 + D * np.tan(rng.uniform(-math.pi / 2, math.pi / 2, shape))


# ---- Part 1: the derived F and f, against quadrature, against the library, and against the simulation
probe = np.array([-60.0, -9.0, X0 - D, X0, X0 + D, 4.0, 31.0])
assert np.allclose([integrate.quad(pdf, -np.inf, x)[0] for x in probe], cdf(probe), atol=1e-10)
assert np.allclose(cdf(probe), stats.cauchy(loc=X0, scale=D).cdf(probe))
assert np.allclose(pdf(probe), stats.cauchy(loc=X0, scale=D).pdf(probe))
assert cdf(X0) == 0.5 and math.isclose(cdf(X0 - D), 0.25) and math.isclose(cdf(X0 + D), 0.75)

n, reps = 2_000, 400
scaled_ks = np.array([math.sqrt(n) * stats.kstest(flashes(n), cdf).statistic for _ in range(reps)])
assert abs(scaled_ks.mean() - math.sqrt(math.pi / 2) * math.log(2)) < 0.05     # the Kolmogorov limit law
assert abs(np.mean(scaled_ks > stats.kstwobign.ppf(0.95)) - 0.05) < 0.03
big = 50_000                                                                   # warning: negative control
wrong = math.sqrt(big) * stats.kstest(flashes(big), lambda x: cdf(x, scale=1.3 * D)).statistic
assert math.isclose(wrong / math.sqrt(big), 2 * math.atan(math.sqrt(1.3)) / math.pi - 0.5, rel_tol=0.2)
assert wrong > 3 * scaled_ks.max()

# ---- Part 2: no expectation, the characteristic function, and the law of the sample mean
for cut in (1e3, 1e6, 1e9):                    # E|X - x0| diverges logarithmically
    tail = integrate.quad(lambda z: z * pdf(z, loc=0.0), 0.0, cut, points=[D])[0]
    assert math.isclose(tail, (D / (2 * math.pi)) * math.log1p(cut ** 2 / D ** 2), rel_tol=1e-9)
    assert abs(tail - (D / math.pi) * math.log(cut / D)) < 1e-5
for c in (1.0, 2.0, 9.0):                      # cutting at x0 - M and x0 + c M leaves x0 + (d / pi) ln c
    off = integrate.quad(lambda z: z * pdf(z, loc=0.0), -1e5, c * 1e5, points=[-D, D])[0]
    assert math.isclose(off, (D / math.pi) * math.log(c), abs_tol=1e-6)

for t in (0.35, 1.0, 4.0):                     # phi(t) = exp(i x0 t - d |t|), by oscillatory quadrature
    even = integrate.quad(lambda z: 2 * pdf(z, loc=0.0), 0, np.inf, weight="cos", wvar=t)[0]
    assert math.isclose(even, math.exp(-D * t), rel_tol=1e-6)
for y in (-14.0, 2 * X0, 5.0):                 # X1 + X2 is Cauchy(2 x0, 2 d), by convolution
    conv = integrate.quad(lambda u: pdf(u) * pdf(y - u), -np.inf, np.inf, limit=300)[0]
    assert math.isclose(conv, float(pdf(y, loc=2 * X0, scale=2 * D)), rel_tol=1e-8)
for size in (2, 32, 512):                      # so the sample mean has exactly the law of one flash
    assert stats.kstest(flashes((20_000, size)).mean(axis=1), cdf).pvalue > 1e-3
assert math.isclose(1 - 2 * math.atan(10.0) / math.pi, 0.0635, abs_tol=5e-5)   # P(|mean - x0| > 10 d)

# ---- Part 3: Fisher information, Kullback-Leibler divergence, and the two estimators
def derivative(x):                   # f'(x)
    return -2 * D * (x - X0) / (math.pi * (D ** 2 + (x - X0) ** 2) ** 2)


assert math.isclose(integrate.quad(lambda x: derivative(x) ** 2 / pdf(x), -np.inf, np.inf)[0],
                    1 / (2 * D ** 2), rel_tol=1e-6)
assert math.isclose(integrate.quad(lambda z: math.log1p(z * z) * pdf(z, loc=0.0, scale=1.0),
                                   -np.inf, np.inf)[0], 2 * math.log(2), rel_tol=1e-9)
for delta in (0.4, 3.0, 11.0):
    kl = integrate.quad(lambda x: pdf(x) * math.log(pdf(x) / pdf(x, loc=X0 + delta)), -np.inf, np.inf, limit=300)[0]
    assert math.isclose(kl, math.log1p(delta ** 2 / (4 * D ** 2)), rel_tol=1e-7)


def neg_log_likelihood(sample, theta):
    """-l(theta) up to a constant, straight from the density; one row of theta values per row of sample."""
    return np.log(D ** 2 + (sample[:, :, None] - theta[:, None, :]) ** 2).sum(axis=1)


def newton_mle(sample, theta, steps=12):
    """Newton on the score, started at theta (the sample median); one estimate per row."""
    for _ in range(steps):
        r = (sample - theta[:, None]) / D
        u = 1.0 + r * r
        score = (2 * r / u).sum(axis=1) / D                                   # l'(theta)
        curvature = (2 * (1 - r * r) / (u * u)).sum(axis=1) / D ** 2          # -l''(theta)
        step = np.where(curvature > 0, score / np.maximum(curvature, 1e-12), np.sign(score) * D)
        theta = theta + np.clip(step, -4 * D, 4 * D)       # warning: -l'' turns negative far from the root
    return theta


def brute_mle(sample, rounds=4, points=400):
    """The global maximiser by nested grid search on -l itself: no score, no Hessian, no Newton."""
    lo, hi = sample.min(axis=1), sample.max(axis=1)        # l' > 0 below the smallest flash, < 0 above the largest
    for _ in range(rounds):
        grid = lo[:, None] + (hi - lo)[:, None] * np.linspace(0.0, 1.0, points)
        best = grid[np.arange(len(sample)), neg_log_likelihood(sample, grid).argmin(axis=1)]
        width = (hi - lo) / (points - 1)
        lo, hi = best - width, best + width
    return (lo + hi) / 2


one_run, h = flashes(40)[None, :], 1e-3                    # score and curvature against finite differences
for theta in X0 + np.array([-1.7, -0.3, 0.0, 0.6, 2.2]):
    r = (one_run[0] - theta) / D
    left, here, right = neg_log_likelihood(one_run, np.array([[theta - h, theta, theta + h]]))[0]
    assert np.isclose((2 * r / (1 + r * r)).sum() / D, -(right - left) / (2 * h), rtol=1e-5, atol=1e-4)
    assert np.isclose((2 * (1 - r * r) / (1 + r * r) ** 2).sum() / D ** 2,
                      (right - 2 * here + left) / h ** 2, rtol=1e-4, atol=1e-3)

small = flashes((400, 25))                                 # Newton from the median against the grid search
middle = np.median(small, axis=1)
newton, brute = newton_mle(small, middle.copy()), brute_mle(small)
column = lambda v: neg_log_likelihood(small, v[:, None])[:, 0]
assert np.all(column(brute) <= column(newton) + 1e-6)
assert np.mean(np.abs(newton - brute) < 1e-3) > 0.97       # Newton lands on the global maximum
assert np.allclose(newton, newton_mle(small, middle.copy(), steps=30))          # 12 steps are enough

few = small[:200]                                                              # several roots of l' = 0
grid = np.linspace(few.min(axis=1), few.max(axis=1), 3000).T
r = (few[:, :, None] - grid[:, None, :]) / D
signs = np.sign((2 * r / (1 + r * r)).sum(axis=1))
maxima = ((signs[:, :-1] > 0) & (signs[:, 1:] < 0)).sum(axis=1)
assert 0.15 < np.mean(maxima > 1) < 0.42 and maxima.max() >= 3

# ---- Parts 3 and 4: how the error of the three estimators moves with n
COEF = stats.norm.ppf(0.75)                                # median of |N(0, v)| is 0.6745 sqrt(v)
table = {}
for size, reps in ((15, 20_000), (255, 8_000), (4095, 4_000)):
    draws = flashes((reps, size))
    centre = np.median(draws, axis=1)
    guesses = {"mean": draws.mean(axis=1), "median": centre, "mle": newton_mle(draws, centre.copy())}
    table[size] = {name: float(np.median(np.abs(g - X0))) for name, g in guesses.items()}

for size in table:                                         # the sample mean: median absolute error d, at every n
    assert math.isclose(table[size]["mean"], D, rel_tol=0.1)
    assert math.isclose(table[size]["median"], COEF * math.pi * D / 2 / math.sqrt(size), rel_tol=0.08)
    assert math.isclose(table[size]["mle"], COEF * math.sqrt(2) * D / math.sqrt(size), rel_tol=0.08)
    assert table[size]["mle"] < table[size]["median"] < table[size]["mean"]
assert 0.9 < table[4095]["mean"] / table[15]["mean"] < 1.1                      # flat in n
for name in ("median", "mle"):                                                 # and falling like 1 / sqrt(n)
    assert math.isclose(table[4095][name] / table[15][name], math.sqrt(15 / 4095), rel_tol=0.1)
assert math.isclose(table[4095]["mle"] / table[4095]["median"], 2 * math.sqrt(2) / math.pi, rel_tol=0.07)

# ---- Follow-ups
quartiles = np.percentile(flashes((2_000, 4095)), [25, 75], axis=1)
assert abs(np.median(quartiles.mean(axis=0)) - X0) < 0.05
assert abs(np.median((quartiles[1] - quartiles[0]) / 2) - D) < 0.05
phi = np.exp(0.5j * flashes((2_000, 4095))).mean(axis=1)   # empirical characteristic function at t = 1/2
assert abs(np.median(2 * np.angle(phi)) - X0) < 0.05 and abs(np.median(-2 * np.log(np.abs(phi))) - D) < 0.05
ratio = rng.standard_normal(200_000) / rng.standard_normal(200_000)            # N(0,1) / N(0,1) is standard Cauchy
assert stats.kstest(ratio, lambda x: cdf(x, loc=0.0, scale=1.0)).pvalue > 1e-3

step = 1e-5                                                # the two-parameter information matrix is diag(1, 1) / (2 d^2)
gradient = [lambda x: (np.log(pdf(x, loc=X0 + step)) - np.log(pdf(x, loc=X0 - step))) / (2 * step),
            lambda x: (np.log(pdf(x, scale=D + step)) - np.log(pdf(x, scale=D - step))) / (2 * step)]
for a, first in enumerate(gradient):
    for b, second in enumerate(gradient):
        entry = integrate.quad(lambda x: first(x) * second(x) * pdf(x), -np.inf, np.inf, limit=400)[0]
        assert abs(entry - (1 / (2 * D ** 2) if a == b else 0.0)) < 1e-8
```

</details>

</details>
