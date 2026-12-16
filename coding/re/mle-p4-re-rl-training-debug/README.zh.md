# 强化学习训练循环找 bug

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 调试 · PyTorch | ★☆☆☆☆ | 困难 | RS · RE · MLE | reinforcement-learning, policy-gradient, debugging, pytorch | 4 个 bug + 5 个追问 |
<!-- meta:end -->

## 题目

下面的文件 `gridworld_pg.py` 用*策略梯度*（policy gradient）在一个小网格世界里训练策略。训练能一直跑完，不报错，但智能体始终没有变好。

环境是一个 5 × 5 的网格，25 个格子按行优先编号。智能体从 0 号格子出发，每一步从四个动作里选一个；如果某个动作会走出网格，位置就保持不变。走到 24 号格子得到 1 的奖励，并结束这一*回合*（episode）。回合指从起点格子出发、直到走到目标为止的一次运行；回合结束后，环境立刻回到 0 号格子重新开始。其余每一步的代价是 0.02。下一个格子只由当前格子和动作决定。

```text
格子编号              动作
 0  1  2  3  4        0 = 上（row - 1）
 5  6  7  8  9        1 = 下（row + 1）
10 11 12 13 14        2 = 左（col - 1）
15 16 17 18 19        3 = 右（col + 1）
20 21 22 23 24
```

一次*轨迹采集*（rollout）是在 64 份并行的环境副本里各走 20 步，每一步的动作都从当前策略中抽样（sample）得到，因此一份副本在一次 rollout 里可能走完不止一个回合。从 0 号格子到 24 号格子最短要走八步，所以最好的一次 rollout 能到达目标两次，拿到 $2 \cdot 1 - 18 \cdot 0.02 = 1.640$；从不到达目标的策略只能拿到 $20 \cdot (-0.02) = -0.400$。

`PolicyValue` 把一个格子映射成四个动作的 logits 和一个*基线*（baseline）$`V(s)`$。基线是网络学出的一个估计值，表示这个格子能带来多少回报。每一轮训练先执行一次 rollout，再对下面的损失做一步 Adam 更新（学习率 0.02）：

```math
\mathcal{L} = -\overline{\log \pi(a_t \mid s_t) \cdot A_t} \; + \; 0.5 \cdot \overline{(G_t - V(s_t))^2} \; - \; 0.02 \cdot \overline{H_t}
```

其中：

- 横线表示对一次 rollout 的 $20 \times 64$ 步取平均；
- $`G_t`$ 是第 $t$ 步在它所在回合内的折扣*剩余回报*（reward-to-go），折扣因子 $\gamma = 0.97$；
- *优势*（advantage）$`A_t`$ 表示第 $t$ 步的实际结果比基线的预测好多少；
- $`H_t`$ 是 $s_t$ 处动作分布的熵，这一项熵奖励（entropy bonus）防止策略在探索到目标（获得有效奖励信号）之前就过早退化为确定性策略。

训练跑 120 轮，然后 `run_tests` 检查五件事：

1. 同一次 rollout 里的两份环境副本不会走出完全相同的轨迹；
2. 在一个回报高于基线的 batch 上走一步梯度之后，采取过的那个动作的概率变大，而不是变小；
3. 对一段手写的四步数据，`compute_returns` 算出的折扣剩余回报与预期一致；
4. 基线没有偏差：最后十轮的平均优势与 0 相差在 0.1 以内；
5. 最后十轮里，智能体每次 rollout 拿到的平均奖励超过 1.5。

<details>
<summary>English Original</summary>

The file `gridworld_pg.py` below trains a policy on a small grid world with a policy gradient. Training runs to the end without an error, and the agent never gets better.

The environment is a 5 by 5 grid whose 25 squares are numbered row-major. The agent starts on square 0 and picks one of four actions; a move that would leave the grid leaves the position unchanged. Reaching square 24 pays a reward of 1 and ends the *episode*, one run from the start square until the goal is reached; the environment restarts on square 0 at once. Every other step costs 0.02. The next square is a function of the current square and the action alone.

```text
square ids           actions
 0  1  2  3  4       0 = up      (row - 1)
 5  6  7  8  9       1 = down    (row + 1)
10 11 12 13 14       2 = left    (col - 1)
15 16 17 18 19       3 = right   (col + 1)
20 21 22 23 24
```

One *rollout* is 20 steps in each of 64 copies of the environment, run in parallel, with the action at every step drawn from the current policy; a copy can therefore finish more than one episode in a rollout. The shortest path from square 0 to square 24 is eight moves, so the best possible rollout reaches the goal twice and collects $2 \cdot 1 - 18 \cdot 0.02 = 1.640$, while a policy that never reaches the goal collects $20 \cdot (-0.02) = -0.400$.

`PolicyValue` maps a square to the logits of the four actions and to a *baseline* $V(s)$, a learned estimate of the return that square is worth. One training iteration draws a rollout and takes a single Adam step (learning rate 0.02) on

$$\mathcal{L} = -\overline{\log \pi(a_t \mid s_t) \cdot A_t} \\; + \\; 0.5 \cdot \overline{(G_t - V(s_t))^2} \\; - \\; 0.02 \cdot \overline{H_t}$$

where the bar is the mean over the $20 \times 64$ steps of the rollout, $G_t$ is the discounted reward-to-go of step $t$ inside its own episode with $\gamma = 0.97$, the *advantage* $A_t$ is how much better step $t$ turned out than the baseline predicted, and $H_t$ is the entropy of the action distribution at $s_t$, whose bonus keeps the policy from turning deterministic before it has found anything. Training runs for 120 iterations. `run_tests` then checks five things:

1. two copies of the environment in one rollout do not follow the same trajectory;
2. one gradient step on a batch whose return beats the baseline makes the action that was taken more likely, not less;
3. `compute_returns` reproduces the discounted reward-to-go of a hand-written four-step stretch;
4. the baseline is unbiased: the mean advantage over the last ten iterations is within 0.1 of zero;
5. over the last ten iterations the agent collects more than 1.5 per rollout.

</details>

### 找出并修复四个 bug

文件里有四行写错了：`rollout` 里一行，`compute_returns` 里一行，`surrogate` 里两行。把每一行都找出来，说明它对梯度和训练造成了什么影响、为什么会这样，然后改正。四行都改对之后，运行 `python gridworld_pg.py`，120 轮训练（在 CPU 上只要几秒）跑完时所有测试都会通过，并打印出 `all tests passed` 这一行。环境、网络、测试和超参数都没有问题，这四行以外的代码都不需要改。

```py
import torch
import torch.nn as nn
from torch.distributions import Categorical

GRID, START, GOAL = 5, 0, 24                # states 0..24 of a 5x5 grid, row-major; 0 is top-left
HORIZON, STEP_COST, GAMMA = 20, 0.02, 0.97
VALUE_COEF, ENT_COEF = 0.5, 0.02


def env_step(pos, action):                  # pos, action: (B,) long
    """One step in every environment. Returns the next position, the reward and the done flag."""
    row, col = pos // GRID, pos % GRID
    row = (row + (action == 1).long() - (action == 0).long()).clamp(0, GRID - 1)   # 0 = up, 1 = down
    col = (col + (action == 3).long() - (action == 2).long()).clamp(0, GRID - 1)   # 2 = left, 3 = right
    moved = row * GRID + col
    done = moved == GOAL
    reward = torch.where(done, 1.0, -STEP_COST)
    return torch.where(done, torch.full_like(moved, START), moved), reward, done


class PolicyValue(nn.Module):
    def __init__(self, n_states=GRID * GRID, n_actions=4, hidden=64):
        super().__init__()
        self.trunk = nn.Sequential(nn.Embedding(n_states, hidden), nn.Tanh())
        self.policy = nn.Linear(hidden, n_actions)
        self.value = nn.Linear(hidden, 1)

    def forward(self, pos):                 # pos: (...,) long -> logits (..., n_actions), values (...,)
        hidden = self.trunk(pos)
        return self.policy(hidden), self.value(hidden).squeeze(-1)


@torch.no_grad()
def rollout(model, n_envs):
    """HORIZON steps in n_envs environments. Every returned tensor has shape (HORIZON, n_envs)."""
    pos = torch.full((n_envs,), START)
    states, actions, rewards, dones = [], [], [], []
    for _ in range(HORIZON):
        logits, _ = model(pos)
        action = logits.argmax(dim=-1)
        states.append(pos)
        actions.append(action)
        pos, reward, done = env_step(pos, action)
        rewards.append(reward)
        dones.append(done)
    return torch.stack(states), torch.stack(actions), torch.stack(rewards), torch.stack(dones)


def compute_returns(rewards, dones):        # rewards, dones: (T, B) -> (T, B)
    """returns[t] is the discounted reward-to-go of step t inside its own episode."""
    returns = torch.zeros_like(rewards)
    running = torch.zeros(rewards.shape[1])
    for t in range(rewards.shape[0]):
        running = rewards[t] + GAMMA * running * (~dones[t]).float()
        returns[t] = running
    return returns


def surrogate(model, states, actions, returns):
    """The loss whose gradient is the policy gradient, plus the baseline and entropy terms."""
    logits, values = model(states)
    dist = Categorical(logits=logits)
    advantages = values - returns
    policy_loss = -(dist.log_prob(actions) * advantages).mean()
    value_loss = advantages.pow(2).mean()
    entropy = dist.entropy().mean()
    loss = policy_loss + VALUE_COEF * value_loss - ENT_COEF * entropy
    return loss, {"value_loss": value_loss.item(), "entropy": entropy.item(),
                  "advantage": advantages.mean().item()}


def train(iters=120, n_envs=64, lr=0.02, seed=0):
    torch.manual_seed(seed)
    model = PolicyValue()
    opt = torch.optim.Adam(model.parameters(), lr=lr)
    history = []
    for it in range(iters):
        states, actions, rewards, dones = rollout(model, n_envs)
        returns = compute_returns(rewards, dones)
        loss, stats = surrogate(model, states, actions, returns)
        opt.zero_grad()
        loss.backward()
        opt.step()
        history.append({"reward": rewards.sum(0).mean().item(), **stats})
        if it % 20 == 0 or it == iters - 1:
            h = history[-1]
            print(f"iter {it:3d}  reward {h['reward']:+.3f}  entropy {h['entropy']:.3f}  "
                  f"value loss {h['value_loss']:.3f}  mean adv {h['advantage']:+.3f}")
    return model, history


def run_tests(model, history):
    _, actions, _, _ = rollout(model, 64)
    assert not (actions == actions[:, :1]).all(), "test 1: every environment ran the same trajectory"

    torch.manual_seed(7)
    probe = PolicyValue()
    states, taken = torch.full((1, 8), START), torch.zeros(1, 8, dtype=torch.long)
    returns = torch.full((1, 8), 5.0)       # far above anything the untrained value head predicts
    with torch.no_grad():
        before = Categorical(logits=probe(states)[0]).log_prob(taken).mean().item()
    opt = torch.optim.SGD(probe.parameters(), lr=0.1)
    loss, _ = surrogate(probe, states, taken, returns)
    opt.zero_grad()
    loss.backward()
    opt.step()
    with torch.no_grad():
        after = Categorical(logits=probe(states)[0]).log_prob(taken).mean().item()
    assert after > before, f"test 2: log pi of a rewarded action went {before:.3f} -> {after:.3f}"

    rewards = torch.tensor([[-0.02], [-0.02], [1.0], [-0.02]])
    dones = torch.tensor([[False], [False], [True], [False]])
    got = [round(x, 4) for x in compute_returns(rewards, dones).flatten().tolist()]
    assert got == [0.9015, 0.95, 1.0, -0.02], f"test 3: reward-to-go is {got}"

    bias = sum(h["advantage"] for h in history[-10:]) / 10
    assert abs(bias) < 0.1, f"test 4: the baseline is off by {bias:+.3f} on average"

    mean_reward = sum(h["reward"] for h in history[-10:]) / 10
    assert mean_reward > 1.5, f"test 5: the agent collects only {mean_reward:+.3f} per rollout"


if __name__ == "__main__":
    model, history = train()
    run_tests(model, history)
    print("all tests passed")
```

<details>
<summary>English Original</summary>

Four lines of the file are wrong: one in `rollout`, one in `compute_returns`, and two in `surrogate`. Locate each of them, say what it does to the gradient and to training and why, and repair it. Once all four are right, the 120 iterations of `python gridworld_pg.py` (a few seconds on a CPU) end with every test passing and the line `all tests passed`. The environment, the network, the tests and the hyperparameters are all correct; nothing outside those four lines needs changing.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

先把脚本跑起来，把打印出的四列当作四个仪表来读：`reward` 看智能体有没有变好，`entropy` 看策略还在不在探索，`value loss` 和 `mean adv` 看基线靠不靠得住。损失值本身不是仪表：它只是一个代理损失，尺度随优势变化，看到它下降并不能说明策略在变好。每个 bug 都会掩盖下一个 bug，并且各由一个不同的失败测试定位出来。

<details>
<summary>English Original</summary>

Start by running the script and reading its four printed columns as four instruments: `reward` says whether the agent is getting better, `entropy` whether the policy still explores, `value loss` and `mean adv` whether the baseline is any good. The value of the loss is not one of the instruments: it is a surrogate whose scale moves with the advantages, and watching it fall is no evidence that the policy is improving. Each bug hides the next one, and each is pinned down by a different failing test.

</details>

### 四个 bug

| 已修复的 bug | `python gridworld_pg.py` 的输出 | 指向 |
| --- | --- | --- |
| 无 | 打印出的每一轮 `reward` 都是 `-0.400`；`test 1: every environment ran the same trajectory` | bug 1，动作是怎么选的 |
| 1 | `reward` 从没超过第一轮的 -0.272，最后 50 轮里大多数轮次停在下限 -0.400；`test 2: log pi of a rewarded action went -1.671 -> -15.674` | bug 2，优势的符号 |
| 1、2 | 全部 120 轮里，`reward` 始终没有起色，一直在 -0.400 到 -0.2 左右之间；`test 3: reward-to-go is [-0.02, -0.0394, 1.0, 0.95]` | bug 3，循环的方向 |
| 1、2、3 | `reward` 涨到 +1.640，`mean adv` 逐渐稳定在 `entropy` 的相反数附近；`test 4` 失败，基线平均偏了大约 -0.4 到 -0.5 | bug 4，少了 `detach()` |
| 全部 | `reward` +1.640，`value loss` 低于 0.1，`mean adv` 与 0 相差不到 0.02；`all tests passed` | |

这四个 bug 分别位于训练循环的四个环节：数据怎么采集（`rollout`），采到的每一步怎么打分（`compute_returns`），分数怎么变成梯度（`surrogate` 里的符号），梯度又沿哪些路径流回参数（`surrogate` 里的 `detach`）。每个环节都可以单独检查，不需要训练任何东西。

**Bug 1：`rollout` 里的 `action = logits.argmax(dim=-1)`。** 策略梯度是 $`\nabla_\theta J = \mathbb{E}_{a \sim \pi}[\nabla_\theta \log \pi(a \mid s) \, A(s, a)]`$，是对从 $\pi$ 抽样的动作求的期望；这里用的单样本形式只有在动作确实是从 $\pi$ 抽样得到时，才是对它的估计，因为样本均值估计的是它所抽样的那个分布下的期望。`argmax` 让行为变成确定性的：64 份副本的起点格子相同，转移规则也相同，所以走的是同一条轨迹，一次 rollout 的 1280 步只带有一条轨迹的信息量。这 120 轮里 reward 只出现过两个值：119 轮是 -0.400，只有一轮是 +1.640。要么那条唯一的路径碰巧经过目标，要么没有一份副本能到达目标。没有一份副本会尝试贪心动作以外的动作，所以梯度只见过网络本来就偏好的动作，对其他动作一无所知。评估策略时用贪心选择是对的，这样一行代码通常也正是从评估代码里来的；但为策略梯度提供数据的 rollout 必须随机抽样动作。

```py
action = Categorical(logits=logits).sample()        # was logits.argmax(dim=-1)
```

**Bug 2：`surrogate` 里的 `advantages = values - returns`。** 优势是回报减去基线。两者写反之后，`policy_loss` 变成 $+\overline{\log \pi \cdot (G - V)}$，正好是正确的策略损失取反，所以对它做梯度下降，就是在让期望回报下降：比预测做得好的每一步，概率反而*变小*。测试 2 把同一步数据复制八份，在上面走一步 SGD。这一步的回报是 5.0，远高于未训练的基线能给出的任何预测，而所采取动作的对数概率从 -1.671 掉到了 -15.674。训练时，智能体学会了躲开 24 号格子：reward 从没超过第一轮的 -0.272，并降到 -0.400，最后 50 轮里大多数轮次都停在这个值上。这是这个环境的下限：20 步每步 -0.02，目标奖励一次也没拿到。`value_loss` 是同一个差的平方，所以从它身上看不出任何问题。

```py
advantages = returns - values                       # was values - returns
```

**Bug 3：`compute_returns` 里的 `for t in range(rewards.shape[0])`。** 在一个回合内，剩余回报满足 $G_t = r_t + \gamma G_{t+1}$：一步的回报要用到它下一步的回报，所以这个递推必须从最后一步开始倒着展开，处理第 $t$ 步时，`running` 里存的是 $G_{t+1}$。因子 `(~dones[t]).float()` 在到达目标的那一步为 0，所以那一步只保留自己的奖励，任何回报都不会跨过回合的结尾、伸进下一个回合。如果正着跑，`running` 里存的是第 $t$ 步*之前*的东西，循环算出的是 $G_t = r_t + \gamma r_{t-1} + \gamma^2 r_{t-2} + \cdots$，也就是第 $t$ 步之前拿到的奖励的折扣和。测试 3 有四步，奖励是 $(-0.02, -0.02, 1, -0.02)$，第三步到达目标（`dones[2]` 为真）：

```text
倒着算（修复后），running 从 0 开始
t = 3   running = -0.02 + 0.97 * 0      = -0.02
t = 2   running =  1.0                              dones[2]：下一个回合的 -0.02 被截掉
t = 1   running = -0.02 + 0.97 * 1.0    =  0.95
t = 0   running = -0.02 + 0.97 * 0.95   =  0.9015   returns [0.9015, 0.95, 1.0, -0.02]

正着算（bug 3），running 从 0 开始
t = 0   running = -0.02 + 0.97 * 0      = -0.02
t = 1   running = -0.02 + 0.97 * -0.02  = -0.0394
t = 2   running =  1.0                              dones[2]：之前几步的 -0.0394 被截掉
t = 3   running = -0.02 + 0.97 * 1.0    =  0.95     returns [-0.02, -0.0394, 1.0, 0.95]
```

正着算时，目标奖励记到了到达目标*之后*的那一步上，而那一步已经属于下一个回合；通向目标的那几步反而一分没得。一步不可能导致它之前发生的事，所以除了这一步自己的奖励，这样的分数不包含任何关于动作的信号：只有走进目标的那一步会被强化，reward 在全部 120 轮里始终没有起色，一直在 -0.400 到 -0.2 左右之间。

```py
for t in reversed(range(rewards.shape[0])):         # was range(rewards.shape[0])
```

**Bug 4：`policy_loss` 里的 `advantages` 没有 `detach()`。** 在 $\nabla \log \pi \cdot A$ 中，优势只是一个系数，表示对这个动作推多大的力度，而不是要对它求导的量。不做 `detach()` 的话，`policy_loss` 就多出一条通往价值头（value head）的路径，基线于是同时被两项训练，而不是一项。

**基线停在哪里。** 对每一步来说，忽略两个均值带来的因子 $1/N$，损失里含 $V$ 的有两项：`policy_loss` 里的 $-\log \pi(a \mid s) \cdot (G - V)$，以及 `VALUE_COEF * value_loss` 里的 $0.5 \cdot (G - V)^2$。它们对 $V$ 的导数是 $\log \pi(a \mid s) - (G - V)$，在下式成立时为零：

$$G - V = \log \pi(a \mid s)$$

$V(s)$ 对从同一个格子 $s$ 出发的所有步都是同一个数，不可能每一步都满足这个等式：它停在这些步的导数相互抵消的地方，也就是 $G - V$ 的平均值等于从 $s$ 出发时所采取动作的 $\log \pi(a \mid s)$ 的平均值。这些动作是从 $\pi$ 抽样得到的，所以这个平均值估计的是 $`\mathbb{E}_{a \sim \pi}[\log \pi(a \mid s)] = -H(s)`$，基线于是比它本该预测的平均回报高出约 $H(s)$。因此对一次 rollout 取平均，优势均值接近熵的相反数：第 119 轮打印的 `mean adv` 在 -0.6 到 -0.4 之间，和旁边 `entropy` 的相反数相差不到 0.1；`value loss` 在 0.3 到 0.6 之间，而修好后的循环最后低于 0.1。

**训练为什么照样有效。** 基线大约偏离了 $H(s)$，它只依赖状态而不依赖动作；减去一个只与状态有关的函数，不会改变策略梯度的期望，因为 $`\mathbb{E}_{a \sim \pi}[\nabla \log \pi(a \mid s)] = \sum_a \nabla \pi(a \mid s) = \nabla 1 = 0`$（用到了 $\pi \nabla \log \pi = \nabla \pi$）。这次运行确实达到了最优的 +1.640。真正被破坏的是价值估计本身，而自举目标（bootstrapped target），比如最后一条追问里的 $\gamma V(s)$，正是要建立在它之上的。

**不需要训练的检查。** `torch.autograd.grad(policy_loss, model.value.weight, allow_unused=True)[0]` 必须是 `None`；否则就说明策略项正在训练基线。

**`detach()` 放在哪里。** 在 `policy_loss` 里写 `advantages.detach()`，`value_loss = advantages.pow(2).mean()` 仍然和 `values` 连着。如果改写成 `advantages = returns - values.detach()`，`value_loss` 也会被一起切断，价值头（`model.value`）再也收不到任何梯度，而且不会报任何错。

```py
policy_loss = -(dist.log_prob(actions) * advantages.detach()).mean()    # was advantages
```

<details>
<summary>English Original</summary>

| Bugs fixed so far | Output of `python gridworld_pg.py` | Points to |
| --- | --- | --- |
| none | `reward` is `-0.400` at every printed iteration; `test 1: every environment ran the same trajectory` | bug 1, how the action is picked |
| 1 | `reward` never gets above the -0.272 of the first iteration and sits at the floor of -0.400 on most of the last 50; `test 2: log pi of a rewarded action went -1.671 -> -15.674` | bug 2, the sign of the advantage |
| 1, 2 | `reward` stays flat between -0.400 and about -0.2 for all 120 iterations; `test 3: reward-to-go is [-0.02, -0.0394, 1.0, 0.95]` | bug 3, the direction of the loop |
| 1, 2, 3 | `reward` climbs to +1.640 while `mean adv` settles close to minus the `entropy`; `test 4` fails with the baseline off by about -0.4 to -0.5 on average | bug 4, the missing `detach()` |
| all | `reward` +1.640, `value loss` below 0.1, `mean adv` within 0.02 of 0; `all tests passed` | |

The four bugs sit at four joints of the loop: how the data is collected (`rollout`), how each step in it
is scored (`compute_returns`), how a score turns into a gradient (the sign in `surrogate`), and which
paths that gradient takes back into the parameters (the `detach` in `surrogate`). Each joint can be
checked on its own, without training anything.

**Bug 1: `action = logits.argmax(dim=-1)` in `rollout`.** The policy gradient is
$`\nabla_\theta J = \mathbb{E}_{a \sim \pi}[\nabla_\theta \log \pi(a \mid s) \, A(s, a)]`$, an expectation over
actions drawn from $\pi$, and the one-sample form used here estimates it only when the action really was drawn
from $\pi$: a sample mean estimates the expectation of the distribution it was sampled from. `argmax` makes the
behaviour deterministic, so all 64 copies, with the same start square and the same transition rule, run the very
same trajectory, and the 1280 steps of a rollout carry one trajectory's worth of information. Over the 120
iterations the reward takes exactly two values, -0.400 on 119 of them and +1.640 once: either that single path
happens to cross the goal or no copy reaches it at all. No copy ever tries a move other than the greedy one, so
the gradient only sees the actions the network already prefers and learns nothing about the others. Greedy
selection is the right thing when the policy is being evaluated, which is where such a line usually comes from;
the rollout that feeds the gradient has to sample.

**Bug 2: `advantages = values - returns` in `surrogate`.** The advantage is the return minus the baseline.
Swapped, `policy_loss` becomes $+\overline{\log \pi \cdot (G - V)}$, the correct policy loss with its sign flipped,
so descending it descends the expected return: every step that did better than predicted is made *less* likely.
Test 2 takes one SGD step on eight copies of a step whose return, 5.0, is far above anything the untrained
baseline predicts, and the log-probability of the action taken drops from -1.671 to -15.674. In training the
agent learns to stay away from square 24: the reward never gets above the -0.272 of the first iteration and sinks
to -0.400, the floor of this environment, 20 steps at -0.02 with the reward never collected, where it sits on
most of the last 50 iterations. `value_loss` squares the same difference, so it never complains.

**Bug 3: `for t in range(rewards.shape[0])` in `compute_returns`.** Reward-to-go obeys
$G_t = r_t + \gamma G_{t+1}$ inside an episode: the return of a step needs the return of the step after it, so the
recursion has to be unrolled from the last step backwards, with `running` holding $G_{t+1}$ when step $t$ is
processed. The factor `(~dones[t]).float()` is 0 at a step that reaches the goal, so that step keeps only its own
reward and no return reaches across the end of an episode into the next one. Run forwards, `running` holds what
came *before* step $t$, and the loop computes $G_t = r_t + \gamma r_{t-1} + \gamma^2 r_{t-2} + \cdots$ instead,
a discounted sum of the rewards collected before step $t$. Test 3 has four steps with the rewards
$(-0.02, -0.02, 1, -0.02)$, and the third one reaches the goal (`dones[2]` is true):

```text
backwards (fixed), running starts at 0
t = 3   running = -0.02 + 0.97 * 0      = -0.02
t = 2   running =  1.0                              dones[2]: the -0.02 of the next episode is cut off
t = 1   running = -0.02 + 0.97 * 1.0    =  0.95
t = 0   running = -0.02 + 0.97 * 0.95   =  0.9015   returns [0.9015, 0.95, 1.0, -0.02]

forwards (bug 3), running starts at 0
t = 0   running = -0.02 + 0.97 * 0      = -0.02
t = 1   running = -0.02 + 0.97 * -0.02  = -0.0394
t = 2   running =  1.0                              dones[2]: the -0.0394 of the steps before is cut off
t = 3   running = -0.02 + 0.97 * 1.0    =  0.95     returns [-0.02, -0.0394, 1.0, 0.95]
```

Forwards, the goal reward goes to the step *after* the goal, which already belongs to the next episode, and is
withheld from the steps that led to it. A step cannot have caused what happened before it, so apart from the
step's own reward these scores carry no signal about the action: only the move onto the goal is ever credited, and
the reward stays flat between -0.400 and about -0.2 for all 120 iterations.

**Bug 4: `advantages` is not detached inside `policy_loss`.** In $\nabla \log \pi \cdot A$ the advantage is a
coefficient, a number saying how hard to push, not something to differentiate through. Left attached, it opens a
second path from `policy_loss` into the value head, and the baseline is trained by two terms instead of one.

**Where the baseline settles.** Per step, and up to the $1/N$ of the means, $V$ appears in two terms of the loss:
$-\log \pi(a \mid s) \cdot (G - V)$ from `policy_loss` and $0.5 \cdot (G - V)^2$ from `VALUE_COEF * value_loss`.
Their derivative with respect to $V$ is $\log \pi(a \mid s) - (G - V)$, which vanishes at

$$G - V = \log \pi(a \mid s).$$

$V(s)$ is one number for all the steps taken from a square $s$, so it cannot meet this on every step: it comes to
rest where the derivatives cancel over those steps, that is where $G - V$ averages to the mean of
$\log \pi(a \mid s)$ over the actions taken from $s$. These actions were drawn from $\pi$, so that mean estimates
$`\mathbb{E}_{a \sim \pi}[\log \pi(a \mid s)] = -H(s)`$, and the baseline sits about $H(s)$ above the mean return it
is meant to predict. Averaged over a rollout, the advantage therefore comes out close to minus the entropy: at
iteration 119 `mean adv` is between -0.6 and -0.4, less than 0.1 away from minus the `entropy` printed beside it,
and `value loss` is between 0.3 and 0.6 where the fixed loop ends below 0.1.

**Why training still works.** The baseline is off by about $H(s)$, which depends on the state and not on the
action, and subtracting a function of the state alone leaves the expected policy gradient unchanged, since
$`\mathbb{E}_{a \sim \pi}[\nabla \log \pi(a \mid s)] = \sum_a \nabla \pi(a \mid s) = \nabla 1 = 0`$ (as
$\pi \nabla \log \pi = \nabla \pi$); this run does reach the optimal +1.640. What the bug destroys is the value
estimate itself, which a bootstrapped target, such as the $\gamma V(s)$ of the last follow-up, would be built on.

**A check that needs no training.** `torch.autograd.grad(policy_loss, model.value.weight, allow_unused=True)[0]`
has to be `None`; anything else means the policy term is training the baseline.

**Where the `detach()` goes.** Detaching inside `policy_loss` (`advantages.detach()`) leaves
`value_loss = advantages.pow(2).mean()` attached to `values`. Writing `advantages = returns - values.detach()`
instead would detach `value_loss` as well, and the value head (`model.value`) would silently stop receiving any
gradient.

</details>

### 追问

- 用同一次 rollout 的数据连续做多步梯度更新会破坏策略梯度估计量：从第二步起，计算对数概率的新策略已经不再是当初采集这批数据的策略。PPO 和 GRPO 通过重要性采样比值 $\pi_\theta(a \mid s) / \pi_{\mathrm{old}}(a \mid s)$ 对其修正，并将该比值裁剪到 $[1 - \epsilon, 1 + \epsilon]$。这样，当更新已经把某个动作的概率沿优势指向的方向调整到超出裁剪区间时，该动作就不再继续贡献梯度。
- 相对参考策略的 KL 惩罚限制的是整个分布的漂移，这一点裁剪后的比值做不到：裁剪只能约束出现在 batch 里的动作。在 RLHF 里，参考策略是进入 RL 阶段之前的策略；正是这一项惩罚，让模型不会坍缩到奖励模型打分最高的那类输出上。
- 用优势而不用原始回报，是因为对任何不依赖动作的 $b$，都有 $`\mathbb{E}_{a \sim \pi}[\nabla \log \pi(a \mid s) \, b(s)] = 0`$：减去基线不改变任何期望，只改变方差。如果只用回报，好状态下采取的每个动作都会被强化，差的动作也不例外。
- GRPO 直接去掉了价值网络：它对同一个 prompt 抽样生成一组 $K$ 个回答，用这组回答自身的平均回报作为基线。这样不再需要学习价值估计，也就从根源上消除了 bug 4 破坏基线的风险；代价是每个 prompt 都要执行 $K$ 次 rollout，而且基线只能在同一组回答内部做相对比较。
- 一次 rollout 走满 20 步就会停止，无论当前回合是否结束；而 `compute_returns` 把这种时间截断等同于回合正常终止，导致末尾几步丢失了截断之后的未来回报。常规修法是：若某个环境副本在 rollout 结束时并非真正终止，就为它最后停留的状态补上自举项 $\gamma V(s)$。这就要求在 mask 中把“回合正常终止”与“rollout 步数耗尽”区分开。

<details>
<summary>English Original</summary>

- Reusing one rollout for several gradient steps breaks the estimator, because from the second step on the log-probabilities come from a policy that did not collect the data. PPO and GRPO repair it with the importance ratio $\pi_\theta(a \mid s) / \pi_{\mathrm{old}}(a \mid s)$ and clip it to $[1 - \epsilon, 1 + \epsilon]$, so that once an update has pushed an action past the clip in the direction its advantage favours, that action contributes no further gradient.
- A KL penalty against a reference policy bounds the drift of the whole distribution, which the clipped ratio does not: clipping only limits the actions that appear in the batch. In RLHF the reference is the policy before the RL stage, and the penalty is what keeps the model from collapsing onto whatever the reward model scores highest.
- The advantage rather than the raw return, because $`\mathbb{E}_{a \sim \pi}[\nabla \log \pi(a \mid s) \, b(s)] = 0`$ for any $b$ that does not depend on the action: subtracting a baseline changes no expectation, only the variance. With returns alone every action taken in a good state is reinforced, the bad ones included.
- GRPO removes the value network: it samples a group of $K$ answers to the same prompt and uses the group's own mean return as the baseline. There is then no learned estimate for bug 4 to corrupt, at the price of $K$ rollouts per prompt and of a baseline that only compares answers to one another.
- A rollout stops after 20 steps whether or not the episode is over, and `compute_returns` treats that cut like the end of an episode, so the last steps lose whatever came after it. The usual repair is to add $\gamma V(s)$ for the square a copy stopped in unless it had just terminated, which means keeping "the episode ended" and "the rollout ran out of steps" apart in the mask.

</details>

<details>
<summary>修复后的完整文件与验证代码（可运行）</summary>

```python
import torch
import torch.nn as nn
from torch.distributions import Categorical

GRID, START, GOAL = 5, 0, 24                # states 0..24 of a 5x5 grid, row-major; 0 is top-left
HORIZON, STEP_COST, GAMMA = 20, 0.02, 0.97
VALUE_COEF, ENT_COEF = 0.5, 0.02


def env_step(pos, action):                  # pos, action: (B,) long
    """One step in every environment. Returns the next position, the reward and the done flag."""
    row, col = pos // GRID, pos % GRID
    row = (row + (action == 1).long() - (action == 0).long()).clamp(0, GRID - 1)   # 0 = up, 1 = down
    col = (col + (action == 3).long() - (action == 2).long()).clamp(0, GRID - 1)   # 2 = left, 3 = right
    moved = row * GRID + col
    done = moved == GOAL
    reward = torch.where(done, 1.0, -STEP_COST)
    return torch.where(done, torch.full_like(moved, START), moved), reward, done


class PolicyValue(nn.Module):
    def __init__(self, n_states=GRID * GRID, n_actions=4, hidden=64):
        super().__init__()
        self.trunk = nn.Sequential(nn.Embedding(n_states, hidden), nn.Tanh())
        self.policy = nn.Linear(hidden, n_actions)
        self.value = nn.Linear(hidden, 1)

    def forward(self, pos):                 # pos: (...,) long -> logits (..., n_actions), values (...,)
        hidden = self.trunk(pos)
        return self.policy(hidden), self.value(hidden).squeeze(-1)


@torch.no_grad()
def rollout(model, n_envs):
    """HORIZON steps in n_envs environments. Every returned tensor has shape (HORIZON, n_envs)."""
    pos = torch.full((n_envs,), START)
    states, actions, rewards, dones = [], [], [], []
    for _ in range(HORIZON):
        logits, _ = model(pos)
        # grad J = E_{a ~ pi}[grad log pi(a | s) * A(s, a)], and each step estimates it with one sample only if
        # its action is drawn from pi; argmax would send all n_envs copies down one and the same trajectory
        action = Categorical(logits=logits).sample()  # bug 1: was logits.argmax(dim=-1)
        states.append(pos)
        actions.append(action)
        pos, reward, done = env_step(pos, action)
        rewards.append(reward)
        dones.append(done)
    return torch.stack(states), torch.stack(actions), torch.stack(rewards), torch.stack(dones)


def compute_returns(rewards, dones):        # rewards, dones: (T, B) -> (T, B)
    """returns[t] is the discounted reward-to-go of step t inside its own episode."""
    returns = torch.zeros_like(rewards)
    # inside an episode G_t = r_t + GAMMA * G_{t+1}, so we unroll the recursion from the last step backwards
    # (~dones[t]) cuts it where an episode ends: the step that reaches the goal gets G_t = r_t
    # running starts at G = 0 after the last step, so the cut after HORIZON steps counts as an episode end too
    running = torch.zeros(rewards.shape[1])
    for t in reversed(range(rewards.shape[0])):  # bug 3: was range(rewards.shape[0])
        running = rewards[t] + GAMMA * running * (~dones[t]).float()
        returns[t] = running
    return returns


def surrogate(model, states, actions, returns):
    """The loss whose gradient is the policy gradient, plus the baseline and entropy terms."""
    logits, values = model(states)
    dist = Categorical(logits=logits)
    # A_t = G_t - V(s_t), how much better step t turned out than the baseline predicted; a baseline b(s) adds no
    # bias, as E_{a ~ pi}[grad log pi(a | s)] = sum_a grad pi(a | s) = grad 1 = 0   (pi * grad log pi = grad pi)
    advantages = returns - values  # bug 2: was values - returns
    # grad policy_loss = -mean(A_t * grad log pi(a_t | s_t)), minus the sampled policy gradient, so descending
    # it makes every step that did better than predicted (A_t > 0) more likely
    # A_t is a coefficient there, not a path into V: left attached, per step and up to the 1/N of the means,
    #   d loss / dV = log pi(a | s) + 2 * 0.5 * (V - G), which is 0 at G - V = log pi(a | s)
    # so the advantage would average E_{a ~ pi}[log pi(a | s)] = -H(s) instead of 0, ruining the value estimate
    # warning: detach here only; advantages = returns - values.detach() would also cut value_loss off model.value
    policy_loss = -(dist.log_prob(actions) * advantages.detach()).mean()  # bug 4: was advantages
    value_loss = advantages.pow(2).mean()
    entropy = dist.entropy().mean()
    loss = policy_loss + VALUE_COEF * value_loss - ENT_COEF * entropy
    return loss, {"value_loss": value_loss.item(), "entropy": entropy.item(),
                  "advantage": advantages.mean().item()}


def train(iters=120, n_envs=64, lr=0.02, seed=0):
    torch.manual_seed(seed)
    model = PolicyValue()
    opt = torch.optim.Adam(model.parameters(), lr=lr)
    history = []
    for it in range(iters):
        states, actions, rewards, dones = rollout(model, n_envs)
        returns = compute_returns(rewards, dones)
        loss, stats = surrogate(model, states, actions, returns)
        opt.zero_grad()
        loss.backward()
        opt.step()
        history.append({"reward": rewards.sum(0).mean().item(), **stats})
        if it % 20 == 0 or it == iters - 1:
            h = history[-1]
            print(f"iter {it:3d}  reward {h['reward']:+.3f}  entropy {h['entropy']:.3f}  "
                  f"value loss {h['value_loss']:.3f}  mean adv {h['advantage']:+.3f}")
    return model, history


def run_tests(model, history):
    _, actions, _, _ = rollout(model, 64)
    assert not (actions == actions[:, :1]).all(), "test 1: every environment ran the same trajectory"

    torch.manual_seed(7)
    probe = PolicyValue()
    states, taken = torch.full((1, 8), START), torch.zeros(1, 8, dtype=torch.long)
    returns = torch.full((1, 8), 5.0)       # far above anything the untrained value head predicts
    with torch.no_grad():
        before = Categorical(logits=probe(states)[0]).log_prob(taken).mean().item()
    opt = torch.optim.SGD(probe.parameters(), lr=0.1)
    loss, _ = surrogate(probe, states, taken, returns)
    opt.zero_grad()
    loss.backward()
    opt.step()
    with torch.no_grad():
        after = Categorical(logits=probe(states)[0]).log_prob(taken).mean().item()
    assert after > before, f"test 2: log pi of a rewarded action went {before:.3f} -> {after:.3f}"

    rewards = torch.tensor([[-0.02], [-0.02], [1.0], [-0.02]])
    dones = torch.tensor([[False], [False], [True], [False]])
    got = [round(x, 4) for x in compute_returns(rewards, dones).flatten().tolist()]
    assert got == [0.9015, 0.95, 1.0, -0.02], f"test 3: reward-to-go is {got}"

    bias = sum(h["advantage"] for h in history[-10:]) / 10
    assert abs(bias) < 0.1, f"test 4: the baseline is off by {bias:+.3f} on average"

    mean_reward = sum(h["reward"] for h in history[-10:]) / 10
    assert mean_reward > 1.5, f"test 5: the agent collects only {mean_reward:+.3f} per rollout"


if __name__ == "__main__":
    model, history = train()
    run_tests(model, history)
    print("all tests passed")
```

```python
model, history = train()                                    # the fixed file
run_tests(model, history)
fixed_reward = sum(h["reward"] for h in history[-10:]) / 10


@torch.no_grad()
def given_rollout(model, n_envs):                           # bug 1 back in place
    pos = torch.full((n_envs,), START)
    states, actions, rewards, dones = [], [], [], []
    for _ in range(HORIZON):
        logits, _ = model(pos)
        action = logits.argmax(dim=-1)
        states.append(pos)
        actions.append(action)
        pos, reward, done = env_step(pos, action)
        rewards.append(reward)
        dones.append(done)
    return torch.stack(states), torch.stack(actions), torch.stack(rewards), torch.stack(dones)


def given_returns(rewards, dones):                          # bug 3 back in place
    returns = torch.zeros_like(rewards)
    running = torch.zeros(rewards.shape[1])
    for t in range(rewards.shape[0]):
        running = rewards[t] + GAMMA * running * (~dones[t]).float()
        returns[t] = running
    return returns


def make_surrogate(flip_sign):                              # bugs 2 and 4 back in place
    def given_surrogate(model, states, actions, returns):
        logits, values = model(states)
        dist = Categorical(logits=logits)
        advantages = (values - returns) if flip_sign else (returns - values)
        policy_loss = -(dist.log_prob(actions) * advantages).mean()
        value_loss = advantages.pow(2).mean()
        entropy = dist.entropy().mean()
        loss = policy_loss + VALUE_COEF * value_loss - ENT_COEF * entropy
        return loss, {"value_loss": value_loss.item(), "entropy": entropy.item(),
                      "advantage": advantages.mean().item()}
    return given_surrogate


fixed_functions = (rollout, compute_returns, surrogate)     # train() reads the three as globals
rollout, compute_returns, surrogate = given_rollout, given_returns, make_surrogate(True)
_, given_history = train()
given_reward = sum(h["reward"] for h in given_history[-10:]) / 10
assert {round(h["reward"], 3) for h in given_history} == {-0.4, 1.64}    # bug 1: one trajectory per rollout,
assert sum(1 for h in given_history if h["reward"] > 0) == 1            # crossing the goal on 1 of 120
assert abs(given_reward + 0.4) < 1e-6 and fixed_reward > 1.5            # the floor against near-optimal

rollout, compute_returns = fixed_functions[:2]              # only bug 4 left: the baseline drifts up
surrogate = make_surrogate(False)
vloss = lambda hs: sum(h["value_loss"] for h in hs[-10:]) / 10
# one run's baseline still lags the policy, so its mean advantage can miss -H by 0.1:
# we average eight runs with different seeds
bug4_runs = []                                              # per run: reward, value loss, G - V, log pi, H
for seed in range(8):
    model4, history4 = train(seed=seed)
    states, actions, rewards, dones = rollout(model4, 256)  # (20, 256) each
    with torch.no_grad():
        logits, values = model4(states)                     # (20, 256, 4), (20, 256)
        dist = Categorical(logits=logits)
        bug4_runs.append((sum(h["reward"] for h in history4[-10:]) / 10, vloss(history4),
                          (compute_returns(rewards, dones) - values).mean().item(),
                          dist.log_prob(actions).mean().item(), dist.entropy().mean().item()))
reward4, vloss4, mean_adv, mean_logp, mean_ent = (sum(col) / len(bug4_runs) for col in zip(*bug4_runs))
assert reward4 > 1.5 and vloss4 > 2 * vloss(history)        # learns, but the baseline is ruined
assert abs(mean_adv - mean_logp) < 0.05                     # G - V settles at log pi
assert abs(mean_adv + mean_ent) < 0.05                      # so its mean is -H
surrogate = fixed_functions[2]

torch.manual_seed(3)                                        # the gradient path the detach() closes
probe = PolicyValue()
s, a, g = torch.randint(0, 25, (4, 16)), torch.randint(0, 4, (4, 16)), torch.randn(4, 16)
logits, values = probe(s)
logp = Categorical(logits=logits).log_prob(a)
attached = -(logp * (g - values)).mean()
assert torch.autograd.grad(attached, probe.value.weight, retain_graph=True, allow_unused=True)[0] is not None
detached = -(logp * (g - values).detach()).mean()
assert torch.autograd.grad(detached, probe.value.weight, allow_unused=True)[0] is None

# bug 3: forwards, the reward-to-go of a step is a discounted sum of the rewards collected before it
r, d = torch.tensor([[-0.02], [-0.02], [1.0], [-0.02]]), torch.tensor([[False], [False], [True], [False]])
assert [round(x, 4) for x in given_returns(r, d).flatten().tolist()] == [-0.02, -0.0394, 1.0, 0.95]
```

</details>

</details>
