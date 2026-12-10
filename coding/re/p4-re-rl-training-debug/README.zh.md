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

一次*采样*（rollout）是在 64 份并行的环境副本里各走 20 步，每一步的动作都从当前策略中抽样得到，因此一份副本在一次采样里可能走完不止一个回合。从 0 号格子到 24 号格子最短要走八步，所以最好的一次采样能到达目标两次，拿到 $2 \cdot 1 - 18 \cdot 0.02 = 1.640$；从不到达目标的策略只能拿到 $20 \cdot (-0.02) = -0.400$。

`PolicyValue` 把一个格子映射成四个动作的 logits 和一个*基线*（baseline）$`V(s)`$。基线是网络学出的一个估计值，表示这个格子能带来多少回报。每一轮训练先采样一次，再对下面的损失做一步 Adam 更新（学习率 0.02）：

```math
\mathcal{L} = -\overline{\log \pi(a_t \mid s_t) \cdot A_t} \; + \; 0.5 \cdot \overline{(G_t - V(s_t))^2} \; - \; 0.02 \cdot \overline{H_t}
```

其中：

- 横线表示对一次采样的 $20 \times 64$ 步取平均；
- $`G_t`$ 是第 $t$ 步在它所在回合内的折扣*剩余回报*（reward-to-go），折扣因子 $\gamma = 0.97$；
- *优势*（advantage）$`A_t`$ 表示第 $t$ 步的实际结果比基线的预测好多少；
- $`H_t`$ 是 $s_t$ 处动作分布的熵，这一项熵奖励防止策略在找到任何东西之前就变成确定性的。

训练跑 120 轮，然后 `run_tests` 检查五件事：

1. 同一次采样里的两份环境副本不会走出完全相同的轨迹；
2. 在一个回报高于基线的 batch 上走一步梯度之后，采取过的那个动作的概率变大，而不是变小；
3. 对一段手写的四步数据，`compute_returns` 算出的折扣剩余回报与预期一致；
4. 基线没有偏差：最后十轮的平均优势与 0 相差在 0.1 以内；
5. 最后十轮里，智能体每次采样拿到的奖励超过 1.5。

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

## 参考解答

<details>
<summary>展开参考解答</summary>

先把脚本跑起来，把打印出的四列当作四个仪表来读：`reward` 看智能体有没有变好，`entropy` 看策略还在不在探索，`value loss` 和 `mean adv` 看基线靠不靠得住。损失值本身不是仪表：它只是一个代理损失，尺度随优势变化，看到它下降并不能说明策略在变好。每个 bug 都会掩盖下一个 bug，并且各由一个不同的失败测试定位出来。

### 四个 bug

| 已修复的 bug | `python gridworld_pg.py` 的输出 | 指向 |
| --- | --- | --- |
| 无 | 打印出的每一轮 `reward` 都是 `-0.400`；`test 1: every environment ran the same trajectory` | bug 1，动作是怎么选的 |
| 1 | `reward` 从没超过第一轮的 -0.272，最后 50 轮一直停在 -0.400；`test 2: log pi of a rewarded action went -1.671 -> -15.674` | bug 2，优势的符号 |
| 1、2 | 全部 120 轮里，`reward` 都在 -0.400 到 -0.209 之间；`test 3: reward-to-go is [-0.02, -0.0394, 1.0, 0.95]` | bug 3，循环的方向 |
| 1、2、3 | `reward` 涨到 +1.576；`test 4: the baseline is off by -0.545 on average` | bug 4，少了 `detach()` |
| 全部 | `reward` +1.640，`value loss` 0.077，`mean adv` +0.010；`all tests passed` | |

这四个 bug 分别位于训练循环的四个环节：数据怎么采集（`rollout`），采到的每一步怎么打分（`compute_returns`），分数怎么变成梯度（`surrogate` 里的符号），梯度又沿哪些路径流回参数（`surrogate` 里的 `detach`）。每个环节都可以单独检查，不需要训练任何东西。

**Bug 1：`rollout` 里的 `action = logits.argmax(dim=-1)`。** 策略梯度是 $`\nabla_\theta J = \mathbb{E}_{a \sim \pi}[\nabla_\theta \log \pi(a \mid s) \, A(s, a)]`$，这里用的单样本形式只有在动作确实是从 $\pi$ 抽样得到时，才是对它的估计。`argmax` 让行为变成确定性的：64 份副本的起点格子相同，转移规则也相同，所以走的是同一条轨迹，一次采样的 1280 步只带有一条轨迹的信息量。这 120 轮里 reward 只出现过两个值：119 轮是 -0.400，只有一轮是 +1.640。要么那条唯一的路径碰巧经过目标，要么没有一份副本能到达目标。没有任何一步会去尝试别的动作，而 $\nabla \log \pi(\arg\max)$ 只会让网络已有的偏好变得更尖锐。评估策略时用贪心选择是对的，这样一行代码通常也正是从评估代码里来的；但给梯度提供数据的采样必须随机抽取动作。

```py
action = Categorical(logits=logits).sample()        # was logits.argmax(dim=-1)
```

**Bug 2：`surrogate` 里的 `advantages = values - returns`。** 优势是回报减去基线。两者写反之后，`policy_loss` 变成 $+\overline{\log \pi \cdot (G - V)}$，对它做梯度下降，就是在让期望回报下降：比预测做得好的每一步，概率反而*变小*。测试 2 把同一步数据复制八份，在上面走一步 SGD。这一步的回报是 5.0，远高于未训练的基线能给出的任何预测，而所采取动作的对数概率从 -1.671 掉到了 -15.674。训练时，智能体学会了躲开 24 号格子：reward 从没超过第一轮的 -0.272，最后停在 -0.400。这是这个环境的下限：20 步每步 -0.02，目标奖励一次也没拿到。`value_loss` 是同一个差的平方，所以从它身上看不出任何问题。

```py
advantages = returns - values                       # was values - returns
```

**Bug 3：`compute_returns` 里的 `for t in range(rewards.shape[0])`。** 在一个回合内，剩余回报满足 $G_t = r_t + \gamma G_{t+1}$，所以这个递推必须从最后一步开始倒着展开；`dones` 那个因子负责让递推不跨过回合的结尾。如果正着跑，它算出的是 $G_t = r_t + \gamma r_{t-1} + \gamma^2 r_{t-2} + \cdots$，也就是第 $t$ 步*之前*拿到的奖励的折扣和。测试 3 那段四步数据的奖励是 $(-0.02, -0.02, 1, -0.02)$，第三步是终止步。正确答案是 `[0.9015, 0.95, 1.0, -0.02]`，而这个循环给出 `[-0.02, -0.0394, 1.0, 0.95]`：目标奖励记到了到达目标*之后*的那一步上，通向目标的那几步反而一分没得。一步不可能导致它之前发生的事，所以这样的分数不包含任何关于动作的信号，reward 在全部 120 轮里都停留在 -0.400 到 -0.209 之间。

```py
for t in reversed(range(rewards.shape[0])):         # was range(rewards.shape[0])
```

**Bug 4：`policy_loss` 里的 `advantages` 没有 detach。** 在 $\nabla \log \pi \cdot A$ 里，优势是一个系数，也就是一个表示该用多大力推的数，求导时不应该穿过它。不 detach，就多出了一条从 `policy_loss` 通往 `value` 的路径，两项最后会停在互相抵消的地方。对每一步来说，忽略两个均值都会带来的因子 $1/N$，损失对 $V$ 的导数是 $\log \pi(a \mid s) + 2 \cdot 0.5 \cdot (V - G)$，它在下式成立时为零：

$$G - V = \log \pi(a \mid s)$$

所以基线最终停在比它本该预测的回报高一个*意外度*（surprisal）的位置。对一次采样取平均，优势等于熵的相反数：第 119 轮的平均优势是 -0.586，熵是 0.612；`value loss` 是 0.528，而不是 0.077。训练照样有效，因为 $-H(s)$ 只取决于状态，不取决于动作；而把基线平移一个只依赖状态的量，策略梯度仍然是无偏的，只是方差会变大。这次训练也确实达到了最优的 +1.640。被毁掉的是价值估计本身，而自举的目标或 KL 惩罚都要建立在它上面。有一个不用训练就能下结论的检查：`torch.autograd.grad(policy_loss, model.value.weight, allow_unused=True)[0]` 必须是 `None`，否则就说明策略项在训练基线。

```py
policy_loss = -(dist.log_prob(actions) * advantages.detach()).mean()    # was advantages
```

### 追问

- 用同一次采样做多步梯度更新会破坏这个估计量：从第二步起，计算对数概率的策略已经不是采集这批数据的那个策略。PPO 和 GRPO 用重要性比值 $\pi_\theta(a \mid s) / \pi_{\mathrm{old}}(a \mid s)$ 修正这一点，并把比值裁剪到 $[1 - \epsilon, 1 + \epsilon]$。这样，一旦某次更新已经把一个动作沿它的优势所偏好的方向推过了裁剪边界，这个动作就不再贡献梯度。
- 相对参考策略的 KL 惩罚限制的是整个分布的漂移，这一点裁剪后的比值做不到：裁剪只能约束出现在 batch 里的动作。在 RLHF 里，参考策略是进入 RL 阶段之前的策略；正是这一项惩罚，让模型不会坍缩到奖励模型打分最高的那类输出上。
- 用优势而不用原始回报，是因为对任何不依赖动作的 $b$，都有 $`\mathbb{E}_{a \sim \pi}[\nabla \log \pi(a \mid s) \, b(s)] = 0`$：减去基线不改变任何期望，只改变方差。如果只用回报，好状态下采取的每个动作都会被强化，差的动作也不例外。
- GRPO 直接去掉了价值网络：它对同一个 prompt 采样一组 $K$ 个回答，用这组回答自己的平均回报作基线。这样就没有学出来的估计，bug 4 也就无从破坏；代价是每个 prompt 要采样 $K$ 次，而且基线只能让这组回答互相比较。
- 一次采样走满 20 步就停，不管回合有没有结束；而 `compute_returns` 把这个截断当成回合结束来处理，所以最后几步丢掉了截断之后的那一段。通常的修法是：如果一份副本停下时不是刚好终止，就给它停下时所在的格子补上 $\gamma V(s)$。这就要求在 mask 里把“回合结束”和“采样步数用完”区分开。

<details>
<summary>修复后的完整文件与验证代码（可运行）</summary>

```python
import torch
import torch.nn as nn
from torch.distributions import Categorical

GRID, START, GOAL = 5, 0, 24  # states 0..24 of a 5x5 grid, row-major; 0 is top-left
HORIZON, STEP_COST, GAMMA = 20, 0.02, 0.97
VALUE_COEF, ENT_COEF = 0.5, 0.02
UP, DOWN, LEFT, RIGHT = 0, 1, 2, 3


def env_step(pos, action):
    """One step in every environment. Returns the next position, the reward and the done flag."""
    row, col = pos // GRID, pos % GRID  # (B,), (B,)
    row = (row + (action == DOWN).long() - (action == UP).long()).clamp(0, GRID - 1)  # (B,)
    col = (col + (action == RIGHT).long() - (action == LEFT).long()).clamp(0, GRID - 1)  # (B,)
    moved = row * GRID + col  # (B,)
    done = moved == GOAL  # (B,)
    reward = torch.where(done, 1.0, -STEP_COST)  # (B,)
    return torch.where(done, torch.full_like(moved, START), moved), reward, done  # a finished episode restarts


class PolicyValue(nn.Module):
    def __init__(self, n_states=GRID * GRID, n_actions=4, hidden=64):
        super().__init__()
        self.trunk = nn.Sequential(nn.Embedding(n_states, hidden), nn.Tanh())
        self.policy = nn.Linear(hidden, n_actions)
        self.value = nn.Linear(hidden, 1)

    def forward(self, pos):
        hidden = self.trunk(pos)  # (...,) => (..., hidden)
        return self.policy(hidden), self.value(hidden).squeeze(-1)  # (..., n_actions), (...,)


@torch.no_grad()
def rollout(model, n_envs):
    """HORIZON steps in n_envs environments. Every returned tensor has shape (HORIZON, n_envs)."""
    pos = torch.full((n_envs,), START)  # (B,)
    states, actions, rewards, dones = [], [], [], []
    for _ in range(HORIZON):
        logits, _ = model(pos)  # (B, 4)
        action = Categorical(logits=logits).sample()  # (B,), bug 1: was logits.argmax(dim=-1)
        states.append(pos)  # warning: the square the action was chosen in, not the one it leads to
        actions.append(action)
        pos, reward, done = env_step(pos, action)
        rewards.append(reward)
        dones.append(done)
    return torch.stack(states), torch.stack(actions), torch.stack(rewards), torch.stack(dones)  # (T, B) each


def compute_returns(rewards, dones):
    """returns[t] is the discounted reward-to-go of step t inside its own episode."""
    # we go backwards: G[t] = r[t] + GAMMA * G[t+1], and G[t+1] is dropped when step t ends the episode
    returns = torch.zeros_like(rewards)  # (T, B)
    running = torch.zeros(rewards.shape[1])  # (B,)
    for t in reversed(range(rewards.shape[0])):  # bug 3: was range(rewards.shape[0])
        # warning: a terminal step cuts the chain, so no reward of the next episode leaks into this one
        running = rewards[t] + GAMMA * running * (~dones[t]).float()  # (B,)
        returns[t] = running
    return returns


def surrogate(model, states, actions, returns):
    """The loss whose gradient is the policy gradient, plus the baseline and entropy terms."""
    # grad of -mean(log pi(a|s) * A) is the policy gradient, with A = G - V(s) a constant
    logits, values = model(states)  # (T, B, 4), (T, B)
    dist = Categorical(logits=logits)
    advantages = returns - values  # (T, B), bug 2: was values - returns
    # warning: detach, or the policy term trains the baseline to sit one surprisal above the return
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
        # first we collect a rollout with the current policy
        states, actions, rewards, dones = rollout(model, n_envs)
        returns = compute_returns(rewards, dones)
        # then one gradient step on it
        loss, stats = surrogate(model, states, actions, returns)
        opt.zero_grad()
        loss.backward()
        opt.step()
        history.append({"reward": rewards.sum(0).mean().item(), **stats})
        if it % 20 == 0 or it == iters - 1:
            last = history[-1]
            print(f"iter {it:3d}  reward {last['reward']:+.3f}  entropy {last['entropy']:.3f}  "
                  f"value loss {last['value_loss']:.3f}  mean adv {last['advantage']:+.3f}")
    return model, history


def run_tests(model, history):
    _, actions, _, _ = rollout(model, 64)
    assert not (actions == actions[:, :1]).all(), "test 1: every environment ran the same trajectory"

    torch.manual_seed(7)
    probe = PolicyValue()
    states, taken = torch.full((1, 8), START), torch.zeros(1, 8, dtype=torch.long)
    returns = torch.full((1, 8), 5.0)  # far above anything the untrained value head predicts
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
model4, history4 = train()
vloss = lambda hs: sum(h["value_loss"] for h in hs[-10:])     # learns, but the baseline is ruined
assert sum(h["reward"] for h in history4[-10:]) / 10 > 1.5 and vloss(history4) > 2 * vloss(history)
states, actions, rewards, dones = rollout(model4, 256)
with torch.no_grad():
    dist, values = Categorical(logits=model4(states)[0]), model4(states)[1]
    mean_adv = (compute_returns(rewards, dones) - values).mean().item()
    assert abs(mean_adv - dist.log_prob(actions).mean().item()) < 0.05      # G - V settles at log pi
    assert abs(mean_adv + dist.entropy().mean().item()) < 0.05              # so its mean is -H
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
