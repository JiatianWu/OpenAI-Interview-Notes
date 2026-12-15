# 怪兽对战

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 · 面向对象设计 | ★★★☆☆ | 中等 | SWE | oop-design, simulation | 3 个部分 |
<!-- meta:end -->

## 题目

队伍 `A` 和队伍 `B` 各有一个非空、有序的怪兽列表。每只怪兽初始的生命值（HP）和攻击力（attack power）均为正整数。请完成下面三个部分。

<details>
<summary>English Original</summary>

Team `A` and Team `B` each have a non-empty, ordered list of monsters. Every monster starts with a
positive integer HP and a positive integer attack power. Complete the following three parts.

</details>

### Part 1 —— 攻击与反击

基本状态与动作定义如下：

- **存活（alive）与淘汰（eliminated）**：怪兽的 HP 大于 0 时处于*存活*状态；HP 降至 0 或以下即被*淘汰*。HP 不设下限，可以为负数。
- **队伍落败（defeated）**：当一支队伍列表中的所有怪兽都被淘汰时，该队伍*落败*。
- **命中（hit）**：怪兽 `x` 对怪兽 `y` 的一次*命中*，会使 `y` 的 HP 恰好减少 `x` 的攻击力。

战斗由一系列*回合*（round）组成。每个回合依次执行以下步骤：

1. **选定双方**：*攻击者*（attacker）是队伍 `A` 列表中第一只存活的怪兽（从下标 0 开始查找），*防御者*（defender）是队伍 `B` 列表中第一只存活的怪兽。
2. **先手攻击（strike）**：攻击者命中防御者。
3. **反击（counterattack）**：如果防御者仍存活，防御者反过来命中攻击者。若先手攻击直接淘汰了防御者，防御者不反击；**唯一例外**：当攻击者是队伍 `A` 最后一只存活的怪兽，且防御者也是队伍 `B` 最后一只存活的怪兽时，即使防御者已被先手攻击淘汰，仍会反击一次。

每个回合都由队伍 `A` 先手攻击，即使上一回合队伍 `A` 的攻击者被反击淘汰也不例外。战斗在首次出现队伍落败的那个回合结束后终止：若仅有一支队伍落败，则另一支队伍获胜；若两支队伍同时落败，则判定为*平局*（draw）——这当且仅当双方各自最后一只存活的怪兽在同一回合内互相淘汰时发生。

按命中发生的顺序为每次命中记录一行日志，最后追加一行赛果日志。其中 `hitter` 是出手的怪兽，`target` 是受击的怪兽；`damage.` 后面接哪一句取决于受击怪兽是否仍存活。格式必须与下面完全一致：

```text
Match start: {A.name} takes on {B.name}
{hitter.name} hits {target.name} for {damage} damage. {target.name} has {target.hp} HP left.
{hitter.name} hits {target.name} for {damage} damage. {target.name} is defeated!
Match over: {winner.name} wins!
Match over: draw!
```

`run_battle(team_a, team_b)` 模拟整场战斗，返回事件日志，每行一个字符串。

```py
class Monster:
    def __init__(self, name: str, hp: int, attack: int):
        """hp and attack are positive integers."""

    def is_alive(self) -> bool: ...
    def take_damage(self, damage: int) -> None: ...


class Team:
    def __init__(self, name: str, monsters: list[Monster]):
        """monsters is the attack/defense order; it is non-empty."""

    def first_alive(self) -> "Monster | None": ...
    def n_alive(self) -> int: ...
    def is_defeated(self) -> bool: ...


def run_battle(team_a: Team, team_b: Team) -> list[str]:
    """Simulates the battle and returns the event log, one string per line."""
```

例如，队伍 `Vanguard` 只有一只怪兽 `Talonis`（HP 25，攻击力 14），队伍 `Marsh` 依次有 `Sable`（HP 10，攻击力 5）和 `Thornback`（HP 20，攻击力 6）。`run_battle` 返回：

```text
Match start: Vanguard takes on Marsh
Talonis hits Sable for 14 damage. Sable is defeated!
Talonis hits Thornback for 14 damage. Thornback has 6 HP left.
Thornback hits Talonis for 6 damage. Talonis has 19 HP left.
Talonis hits Thornback for 14 damage. Thornback is defeated!
Thornback hits Talonis for 6 damage. Talonis has 13 HP left.
Match over: Vanguard wins!
```

第 1 回合没有反击，因为 `Marsh` 队里还有存活的 `Thornback`；第 3 回合中，`Talonis` 和 `Thornback` 分别是各自队伍最后一只存活的怪兽，因此 `Thornback` 虽已被淘汰，仍会反击一次。

平局示例：队伍 `Tidewall` 依次有 `Brine`（HP 6，攻击力 5）和 `Coral`（HP 7，攻击力 8），队伍 `Gale` 依次有 `Zephyr`（HP 5，攻击力 4）和 `Squall`（HP 8，攻击力 7）。

```text
Match start: Tidewall takes on Gale
Brine hits Zephyr for 5 damage. Zephyr is defeated!
Brine hits Squall for 5 damage. Squall has 3 HP left.
Squall hits Brine for 7 damage. Brine is defeated!
Coral hits Squall for 8 damage. Squall is defeated!
Squall hits Coral for 7 damage. Coral is defeated!
Match over: draw!
```

<details>
<summary>English Original</summary>

A monster is *alive* while its HP is above 0, and *eliminated* once its HP drops to 0 or below; HP is
never clamped, so it can go negative. A team is *defeated* once every monster in its list is
eliminated. A *hit* of monster `x` on monster `y` decreases the HP of `y` by exactly the attack power
of `x`.

The battle is a sequence of *rounds*. In every round:

1. The *attacker* is the first alive monster in Team `A`'s list (index 0 first), and the *defender* is
   the first alive monster in Team `B`'s list.
2. The attacker hits the defender: the *strike*.
3. If the defender is still alive, it hits the attacker back: the *counterattack*. A defender that
   the strike eliminated does not reply, with one exception: if the attacker is the last alive
   monster of Team `A` and the defender is the last alive monster of Team `B`, the defender replies
   once even though it is eliminated.

Team `A` strikes first in every round, including the round after its attacker was eliminated by a
counterattack. The battle ends after the first round that leaves a team defeated. The other team
wins; if both teams are defeated, the battle is a *draw*, which happens exactly when the last alive
monsters of the two teams eliminate each other in the same round.

Record one line for every hit, in the order the hits happen, where `hitter` is the monster that makes
the hit and `target` the monster it hits, in exactly this format (the line after `damage.` depends on
whether the target is still alive), followed by one final line:

```text
Match start: {A.name} takes on {B.name}
{hitter.name} hits {target.name} for {damage} damage. {target.name} has {target.hp} HP left.
{hitter.name} hits {target.name} for {damage} damage. {target.name} is defeated!
Match over: {winner.name} wins!
Match over: draw!
```

Example: team `Vanguard` has a single monster `Talonis` (hp 25, attack 14); team `Marsh` has `Sable`
(hp 10, attack 5) followed by `Thornback` (hp 20, attack 6). `run_battle` returns:

```text
Match start: Vanguard takes on Marsh
Talonis hits Sable for 14 damage. Sable is defeated!
Talonis hits Thornback for 14 damage. Thornback has 6 HP left.
Thornback hits Talonis for 6 damage. Talonis has 19 HP left.
Talonis hits Thornback for 14 damage. Thornback is defeated!
Thornback hits Talonis for 6 damage. Talonis has 13 HP left.
Match over: Vanguard wins!
```

Round 1 ends without a reply, since `Thornback` is still alive on Team `Marsh`; in round 3 `Talonis` and
`Thornback` are the last alive monsters, so `Thornback` replies although it is eliminated.

Example ending in a draw: team `Tidewall` has `Brine` (hp 6, attack 5) followed by `Coral` (hp 7,
attack 8); team `Gale` has `Zephyr` (hp 5, attack 4) followed by `Squall` (hp 8, attack 7).

```text
Match start: Tidewall takes on Gale
Brine hits Zephyr for 5 damage. Zephyr is defeated!
Brine hits Squall for 5 damage. Squall has 3 HP left.
Squall hits Brine for 7 damage. Brine is defeated!
Coral hits Squall for 8 damage. Squall is defeated!
Squall hits Coral for 7 damage. Coral is defeated!
Match over: draw!
```

</details>

### Part 2 —— 元素属性

现在每只怪兽还拥有一种*元素*（element），取值为 `Ember`、`Tide`、`Bramble` 或 `Spark` 之一。四种元素构成一个克制环：

- `Ember` 克制 `Bramble`，`Bramble` 克制 `Tide`，`Tide` 克制 `Spark`，`Spark` 克制 `Ember`。
- 克制方命中被克制方造成双倍伤害（`2x`），反向造成半倍伤害（`0.5x`）；其余所有有序组合（包括同元素之间）均为中性倍率（`1x`）。

完整倍率表如下（行为攻击方元素，列为防御方元素）：

| | Ember | Tide | Bramble | Spark |
| --- | --- | --- | --- | --- |
| Ember | 1x | 1x | 2x | 0.5x |
| Tide | 1x | 1x | 0.5x | 2x |
| Bramble | 0.5x | 2x | 1x | 1x |
| Spark | 2x | 0.5x | 1x | 1x |

现在 `x` 对 `y` 的一次命中会使 `y` 的 HP 减少 $\lfloor \text{attack} \times \text{multiplier} \rfloor$，其中倍率为表中 `x` 的元素对 `y` 的元素对应的数值；若计算结果小于 1，则实际伤害取 1。

回合流程、攻击者与防御者选法、先手攻击及反击规则均与 Part 1 完全一致；反击同样适用这套伤害规则（以反击的怪兽作为出手方）。每条命中日志还需注明本次生效的倍率，且省略末尾多余的 `.0`（写作 `2x`、`0.5x`、`1x`）：

```text
{hitter.name} hits {target.name} for {damage} damage ({multiplier}). {target.name} has {target.hp} HP left.
{hitter.name} hits {target.name} for {damage} damage ({multiplier}). {target.name} is defeated!
```

`calculate_damage(defender)` 返回当前怪兽对 `defender` 造成的伤害（按上述倍率表与取整规则计算）。

```py
class ElementType(Enum):
    EMBER = "Ember"
    TIDE = "Tide"
    BRAMBLE = "Bramble"
    SPARK = "Spark"


class Monster:
    def __init__(self, name: str, hp: int, attack: int, element: ElementType): ...
    def calculate_damage(self, defender: "Monster") -> int:
        """Damage this monster deals to defender, after the type chart and the rounding rule above."""
```

例如，队伍 `Wildfire` 有 `Cinder`（HP 30，攻击力 9，`Ember`），队伍 `Thicket` 有 `Mossken`（HP 26，攻击力 7，`Bramble`）。

```text
Match start: Wildfire takes on Thicket
Cinder hits Mossken for 18 damage (2x). Mossken has 8 HP left.
Mossken hits Cinder for 3 damage (0.5x). Cinder has 27 HP left.
Cinder hits Mossken for 18 damage (2x). Mossken is defeated!
Mossken hits Cinder for 3 damage (0.5x). Cinder has 24 HP left.
Match over: Wildfire wins!
```

<details>
<summary>English Original</summary>

Every monster also has an *element*: one of `Ember`, `Tide`, `Bramble` or `Spark`. The elements form a
cycle of advantage — `Ember` is strong against `Bramble`, `Bramble` is strong against `Tide`, `Tide` is
strong against `Spark`, and `Spark` is strong against `Ember`. Being strong against an element deals
double damage to it (`2x`); the reverse direction deals half damage (`0.5x`). Every other ordered pair,
including a monster's element against itself, is neutral (`1x`). The full table, attacker's element in
the row, defender's element in the column:

| | Ember | Tide | Bramble | Spark |
| --- | --- | --- | --- | --- |
| Ember | 1x | 1x | 2x | 0.5x |
| Tide | 1x | 1x | 0.5x | 2x |
| Bramble | 0.5x | 2x | 1x | 1x |
| Spark | 2x | 0.5x | 1x | 1x |

A hit of `x` on `y` now decreases the HP of `y` by $\lfloor \text{attack} \times \text{multiplier} \rfloor$,
where the multiplier is the table entry for the element of `x` against the element of `y`; if that
value is below 1, the damage is 1 instead. Rounds, attackers, defenders, strikes and counterattacks
are exactly as in Part 1, and a counterattack uses the same damage rule with the replying monster as
the hitter. Each hit line now also names the multiplier that applied, written with no trailing `.0`
(`2x`, `0.5x`, `1x`):

```text
{hitter.name} hits {target.name} for {damage} damage ({multiplier}). {target.name} has {target.hp} HP left.
{hitter.name} hits {target.name} for {damage} damage ({multiplier}). {target.name} is defeated!
```

Example: team `Wildfire` has `Cinder` (hp 30, attack 9, `Ember`); team `Thicket` has `Mossken`
(hp 26, attack 7, `Bramble`).

```text
Match start: Wildfire takes on Thicket
Cinder hits Mossken for 18 damage (2x). Mossken has 8 HP left.
Mossken hits Cinder for 3 damage (0.5x). Cinder has 27 HP left.
Cinder hits Mossken for 18 damage (2x). Mossken is defeated!
Mossken hits Cinder for 3 damage (0.5x). Cinder has 24 HP left.
Match over: Wildfire wins!
```

</details>

### Part 3 —— 智能选择攻击者

队伍 `A` 不再总是派出第一只存活的怪兽先手攻击，而是从所有存活怪兽中，选出对当前防御者 `calculate_damage` 最高的那只；若有多只并列最高，则选列表中排在最前面的那只。

防御者的选法与 Part 1、Part 2 相同，仍是队伍 `B` 列表中第一只存活的怪兽。反击的目标是本回合实际先手攻击的怪兽，它不一定是队伍 `A` 第一只存活的怪兽。

`best_attacker_against(defender)` 按这条规则从本队选出攻击 `defender` 的怪兽并返回。

```py
class Team:
    def best_attacker_against(self, defender: Monster) -> "Monster | None":
        """The living monster on this team with the highest calculate_damage(defender);
        ties go to whichever of them appears first in the list."""
```

例如，队伍 `Skyfleet` 依次有 `Talos`（HP 20，攻击力 10，`Spark`）和 `Draketh`（HP 25，攻击力 12，`Ember`），队伍 `Depths` 有 `Coraline`（HP 22，攻击力 8，`Tide`）。

```text
Match start: Skyfleet takes on Depths
Draketh hits Coraline for 12 damage (1x). Coraline has 10 HP left.
Coraline hits Draketh for 8 damage (1x). Draketh has 17 HP left.
Draketh hits Coraline for 12 damage (1x). Coraline is defeated!
Match over: Skyfleet wins!
```

<details>
<summary>English Original</summary>

Team `A` no longer always strikes with its first alive monster. Instead, among all of its alive
monsters, it picks the one whose `calculate_damage` against the current defender is highest; if several
tie for the highest, the one that appears earliest in the list strikes. The defender is unchanged from
Parts 1 and 2: whichever monster is alive and comes first in Team `B`'s list. The counterattack hits
the monster that struck, which need not be the first alive monster of Team `A`.

Example: team `Skyfleet` has `Talos` (hp 20, attack 10, `Spark`) followed by `Draketh`
(hp 25, attack 12, `Ember`); team `Depths` has `Coraline` (hp 22, attack 8, `Tide`).

```text
Match start: Skyfleet takes on Depths
Draketh hits Coraline for 12 damage (1x). Coraline has 10 HP left.
Coraline hits Draketh for 8 damage (1x). Draketh has 17 HP left.
Draketh hits Coraline for 12 damage (1x). Coraline is defeated!
Match over: Skyfleet wins!
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前先与面试官确认两条规则：

1. **回合结构与濒死反击**：双方是轮流单次攻击，还是每回合由一次先手攻击加一次反击组成？先手攻击淘汰的防御者能否反击？下面的实现采用“先手加反击”，且被淘汰的防御者仅在与攻击者同为各自队伍最后一只存活怪兽时才能反击——这也是出现平局的唯一途径。
2. **Part 3 的选人标准**：是按对当前防御者的 `calculate_damage` 最高来选（下文采用该规则），还是不看具体伤害值、优先选属性克制防御者的怪兽？只要某只 `1x` 怪兽的攻击力高到足以超过 `2x` 怪兽的实际伤害，两条规则就会分歧——例如攻击力 `10`、倍率 `1x`（伤害 `10`）对比攻击力 `3`、倍率 `2x`（伤害 `6`），伤害最高规则选前者，属性克制规则选后者。

先按 Part 1 的规则直接实现 `Monster`、`Team`、`hit` 和 `run_battle`，不提前引入多余的回调。等 Part 2 引入元素属性时，再在原位给 `Monster` 加上 `element` 和 `calculate_damage`，并在 `hit` 里补上倍率标签——`Team` 和 `run_battle` 都无需改动。等 Part 3 引入智能选人时，再给 `Team` 增加 `best_attacker_against`，并把攻击者选择策略 `choose_attacker` 参数化传入 `run_battle`（默认采用智能选人，同时保留按顺序选第一只存活怪兽的策略）。

<details>
<summary>English Original</summary>

Confirm two rules with the interviewer. First, the shape of a round: whether the teams alternate
single attacks or a round is a strike followed by a counterattack, and whether a monster that the
strike eliminated may still reply. The rule used below lets it reply only when it and the attacker are
the last alive monsters of their teams, which is the only way to a draw. Second, which rule Part 3
means: attack with whoever's `calculate_damage` against the current defender is highest (the rule used
below), or attack with whoever is type-advantaged against the defender regardless of the raw number —
the two disagree whenever a `1x` attacker's attack stat is high enough to out-damage a `2x` one, e.g.
attack `10` at `1x` (damage `10`) against attack `3` at `2x` (damage `6`): the highest-damage rule
below picks the first, the type-advantage rule the second.

Implement `Monster`, `Team`, `hit` and `run_battle` directly for Part 1's rules first — no premature
callbacks. When Part 2 introduces elements, extend `Monster` with `element` and `calculate_damage` and
update `hit` to include the multiplier tag; `Team` and `run_battle` stay unchanged. When Part 3 introduces
smart targeting, add `Team.best_attacker_against` and pass a `choose_attacker` strategy into `run_battle`
(defaulting to smart targeting, while keeping first-alive available).

</details>

### Part 1

**一个回合**等价于调用两次同一个辅助函数 `hit`：先手攻击一次，角色对调后反击一次。`while` 循环一直进行回合，直到有一支队伍落败；每个回合：

1. 防御者是 `team_b.first_alive()`，攻击者是 `team_a.first_alive()`，每回合重新选取，所以即使队伍 `A` 的攻击者在上一回合被反击淘汰，这一回合仍由队伍 `A` 先手。
2. 读取 `is_final_pair`：两支队伍都恰好只剩一只存活的怪兽。
3. 先手攻击：`hit(attacker, defender, log)`。
4. 如果 `defender.is_alive() or is_final_pair` 成立，就反击：`hit(defender, attacker, log)`。

**为什么 `is_final_pair` 要在先手攻击之前读取**：先手攻击可能淘汰防御者，这时 `team_b.n_alive()` 变成 0；如果在攻击之后才判断，就永远看不到“最后一对”，规则唯一一次允许被淘汰的防御者反击的机会也就丢了。

**`hit`** 先扣减伤害，再读取防御者的 HP，所以日志行里是挨打之后剩下的 HP。HP 从不截断，可以变成负数；`is_alive` 判断的是 `hp > 0`。

**例子**：逐回合来看：

```text
回合   攻击者    防御者     is_final_pair  先手攻击之后的防御者       反击
1      Talonis   Sable      False          -4 HP，被淘汰              否
2      Talonis   Thornback  True           6 HP                       是
3      Talonis   Thornback  True           -8 HP，被淘汰              是，作为最后一对
```

第 3 回合的先手攻击让队伍 `Marsh` 一只存活的怪兽都不剩，所以如果在攻击之后才判断，条件就不成立了。

```py
class Monster:
    def __init__(self, name: str, hp: int, attack: int):
        """hp and attack are positive integers."""
        self.name = name
        self.hp = hp
        self.attack = attack

    def is_alive(self) -> bool:
        return self.hp > 0

    def take_damage(self, damage: int) -> None:
        self.hp -= damage


class Team:
    def __init__(self, name: str, monsters: list[Monster]):
        """monsters is the attack/defense order; it is non-empty."""
        self.name = name
        self.monsters = monsters

    def first_alive(self) -> "Monster | None":
        return next((monster for monster in self.monsters if monster.is_alive()), None)

    def n_alive(self) -> int:
        return sum(monster.is_alive() for monster in self.monsters)

    def is_defeated(self) -> bool:
        return self.first_alive() is None


def hit(attacker: Monster, defender: Monster, log: list[str]) -> None:
    """One hit: lowers the defender's HP and appends its log line."""
    damage = attacker.attack
    defender.take_damage(damage)  # warning: apply damage before reading is_alive()/hp below
    outcome = f"{defender.name} has {defender.hp} HP left." if defender.is_alive() else f"{defender.name} is defeated!"
    log.append(f"{attacker.name} hits {defender.name} for {damage} damage. {outcome}")


def run_battle(team_a: Team, team_b: Team) -> list[str]:
    """Simulates the battle and returns the event log, one string per line."""
    log = [f"Match start: {team_a.name} takes on {team_b.name}"]
    while not team_a.is_defeated() and not team_b.is_defeated():
        # first we pick the two monsters
        defender = team_b.first_alive()
        attacker = team_a.first_alive()
        is_final_pair = team_a.n_alive() == 1 and team_b.n_alive() == 1  # warning: read before the strike
        # then the strike of team A
        hit(attacker, defender, log)
        # then the counterattack, which hits the monster that struck
        if defender.is_alive() or is_final_pair:  # warning: an eliminated defender replies only as the final pair
            hit(defender, attacker, log)
    if team_a.is_defeated() and team_b.is_defeated():
        log.append("Match over: draw!")
    else:
        winner = team_b if team_a.is_defeated() else team_a
        log.append(f"Match over: {winner.name} wins!")
    return log
```

<details>
<summary>English Original</summary>

**A round** is two calls of one helper, `hit`: the strike, and the counterattack with the two roles swapped. The
`while` loop runs rounds until a team is defeated, and each round goes:

1. The defender is `team_b.first_alive()` and the attacker `team_a.first_alive()`, picked afresh every round, so
   Team `A` strikes first also after its attacker fell to a counterattack.
2. Read `is_final_pair`: each team has exactly one alive monster.
3. The strike, `hit(attacker, defender, log)`.
4. The counterattack, `hit(defender, attacker, log)`, if `defender.is_alive() or is_final_pair`.

**Why `is_final_pair` is read before the strike.** The strike can eliminate the defender, and then
`team_b.n_alive()` is 0, so the same test after the strike would never see the final pair, and the one reply the
rules grant an eliminated defender would be lost.

**`hit`** subtracts the damage first and only then reads the defender's HP, so the line shows the HP left after the
hit. HP is never clamped and can go negative; `is_alive` tests `hp > 0`.

**The example**, round by round:

```text
round  attacker  defender   is_final_pair  defender after the strike  reply
1      Talonis   Sable      False          -4 HP, eliminated          no
2      Talonis   Thornback  True           6 HP                       yes
3      Talonis   Thornback  True           -8 HP, eliminated          yes, as the final pair
```

In round 3 the strike leaves Team `Marsh` with no alive monster, so the test would fail if it were read after the
strike.

</details>

### Part 2

**倍率表**：四种元素构成单一克制环，因此 `TYPE_CHART` 只需保存四条“克制”关系及其反向的四条关系；表中未列出的组合（同种元素，或互不克制的两种元素）在 `type_multiplier` 里均默认返回 `1.0`。

**伤害**：`calculate_damage` 对 `attack * multiplier` 向下取整，再把结果抬到至少 1，因为弱小的攻击在 `0.5x` 下会取整成 0：攻击力 1 得到 $`\lfloor 0.5 \rfloor = 0`$。在例子里，Cinder 对 Mossken 造成 $`9 \times 2 = 18`$ 点伤害，Mossken 对 Cinder 造成 $`\lfloor 7 \times 0.5 \rfloor = \lfloor 3.5 \rfloor = 3`$ 点。

**倍率标签**：`type_effect_tag` 用 `format_multiplier` 写出倍率，它会去掉末尾的 `.0`：`2.0` 写成 `2x`，`1.0` 写成 `1x`，而 `0.5` 仍是 `0.5x`。

**不变的部分**：我们在原位扩展 `Monster`，为其加上 `element` 和 `calculate_damage`；`hit` 现在从 `calculate_damage` 取得伤害，并拼上倍率标签。`Team` 和 `run_battle` 与 Part 1 相比完全不变：反击本质上是角色对调后再次调用 `hit`，因此倍率表和倍率标签无需任何额外代码即可自动作用于反击。

```py
from enum import Enum
import math


class ElementType(Enum):
    EMBER = "Ember"
    TIDE = "Tide"
    BRAMBLE = "Bramble"
    SPARK = "Spark"


# we store only the four "strong against" pairs and their reverses, every other pair is 1x
TYPE_CHART = {
    (ElementType.EMBER, ElementType.BRAMBLE): 2.0,
    (ElementType.BRAMBLE, ElementType.EMBER): 0.5,
    (ElementType.BRAMBLE, ElementType.TIDE): 2.0,
    (ElementType.TIDE, ElementType.BRAMBLE): 0.5,
    (ElementType.TIDE, ElementType.SPARK): 2.0,
    (ElementType.SPARK, ElementType.TIDE): 0.5,
    (ElementType.SPARK, ElementType.EMBER): 2.0,
    (ElementType.EMBER, ElementType.SPARK): 0.5,
}


def type_multiplier(attacker_element: ElementType, defender_element: ElementType) -> float:
    """Damage multiplier (2.0, 0.5, or 1.0) for attacker_element against defender_element."""
    return TYPE_CHART.get((attacker_element, defender_element), 1.0)


def format_multiplier(multiplier: float) -> str:
    """Formats a multiplier like '2x' or '0.5x', dropping any trailing '.0'."""
    # warning: no trailing ".0", so 2.0 is written "2x" but 0.5 stays "0.5x"
    return f"{int(multiplier)}x" if multiplier == int(multiplier) else f"{multiplier}x"


def type_effect_tag(attacker: "Monster", defender: "Monster") -> str:
    """Formatted multiplier suffix like ' (2x)' for a hit log line."""
    return f" ({format_multiplier(type_multiplier(attacker.element, defender.element))})"


class Monster:
    def __init__(self, name: str, hp: int, attack: int, element: ElementType):
        self.name = name
        self.hp = hp
        self.attack = attack
        self.element = element

    # is_alive, take_damage unchanged from Part 1

    def calculate_damage(self, defender: "Monster") -> int:
        """Damage this monster deals to defender, after the type chart and the rounding rule above."""
        multiplier = type_multiplier(self.element, defender.element)
        # warning: floor(1 * 0.5) is 0, but the rules say a hit always deals at least 1
        return max(1, math.floor(self.attack * multiplier))


def hit(attacker: Monster, defender: Monster, log: list[str]) -> None:
    """One hit: lowers the defender's HP and appends its log line."""
    damage = attacker.calculate_damage(defender)
    tag = type_effect_tag(attacker, defender)
    defender.take_damage(damage)  # warning: apply damage before reading is_alive()/hp below
    outcome = f"{defender.name} has {defender.hp} HP left." if defender.is_alive() else f"{defender.name} is defeated!"
    log.append(f"{attacker.name} hits {defender.name} for {damage} damage{tag}. {outcome}")


# Team and run_battle unchanged from Part 1
```

调用 `run_battle(wildfire, thicket)` 即可复现 Part 2 的示例。

<details>
<summary>English Original</summary>

**The type chart.** The four elements form a single cycle of advantage, so `TYPE_CHART` only needs the four "strong
against" entries plus their four reverses; a pair that is not in it (same element, or the two elements that are
neither strong nor weak against each other) defaults to `1.0` in `type_multiplier`.

**Damage.** `calculate_damage` floors `attack * multiplier` and raises the result to at least 1, since a weak
attack at `0.5x` would otherwise floor to 0: attack 1 gives $\lfloor 0.5 \rfloor = 0$. In the example, Cinder
deals $9 \times 2 = 18$ to Mossken, and Mossken deals $\lfloor 7 \times 0.5 \rfloor = \lfloor 3.5 \rfloor = 3$ to
Cinder.

**The tag.** `type_effect_tag` writes the multiplier with `format_multiplier`, which drops a trailing `.0`: `2.0`
becomes `2x` and `1.0` becomes `1x`, while `0.5` stays `0.5x`.

**What stays.** We extend `Monster` in place with `element` and `calculate_damage`, and `hit` now takes the damage
from `calculate_damage` and appends the tag. `Team` and `run_battle` stay unchanged from Part 1: the counterattack
calls the same `hit` with the roles swapped, so the type chart and the tag apply to the reply with no extra code.

Calling `run_battle(wildfire, thicket)` reproduces the Part 2 example.

</details>

### Part 3

**`best_attacker_against`** 对存活的怪兽按列表顺序调用 `max`，排序键是 `calculate_damage(defender)`。当多个元素的排序键并列最大时，Python 内置的 `max` 会返回最先出现的元素，恰好符合题目的并列打破规则（tie-break）。

**`choose_attacker`**：此时我们真正有了两种攻击者选择策略（Part 1–2 的首位存活怪兽与 Part 3 的最高伤害怪兽，以及后续可能扩展的自定义策略），因此顺理成章地为 `run_battle` 增加可选参数 `choose_attacker`（默认使用 `smart_choose_attacker`）。反击的目标本来就是本回合出手的 `attacker` 而非 `team_a.first_alive()`，因此反击逻辑无需改动。

**例子**：对上 Coraline（`Tide`），Talos（`Spark`）只能造成 $`\lfloor 10 \times 0.5 \rfloor = 5`$ 点伤害，Draketh（`Ember`）能造成 $`12 \times 1 = 12`$ 点，所以虽然 Talos 排在前面，出手的仍是 Draketh。Coraline 的反击打在 Draketh 身上，造成 8 点伤害；如果打向第一只存活的怪兽 Talos，就会造成 16 点。

下面是合并了 Parts 1–3 的完整可运行实现。将 `element` 设为可选参数（`ElementType | None = None`），既可以让 Part 1 的三参数 `Monster(name, hp, attack)` 直接按无倍率标签规则运行，又可以让 Part 2–3 的四参数 `Monster` 自动套用属性倍率表并输出 `({multiplier})`。

```python
from enum import Enum
import math


class ElementType(Enum):
    EMBER = "Ember"
    TIDE = "Tide"
    BRAMBLE = "Bramble"
    SPARK = "Spark"


# we store only the four "strong against" pairs and their reverses, every other pair is 1x
TYPE_CHART = {
    (ElementType.EMBER, ElementType.BRAMBLE): 2.0,
    (ElementType.BRAMBLE, ElementType.EMBER): 0.5,
    (ElementType.BRAMBLE, ElementType.TIDE): 2.0,
    (ElementType.TIDE, ElementType.BRAMBLE): 0.5,
    (ElementType.TIDE, ElementType.SPARK): 2.0,
    (ElementType.SPARK, ElementType.TIDE): 0.5,
    (ElementType.SPARK, ElementType.EMBER): 2.0,
    (ElementType.EMBER, ElementType.SPARK): 0.5,
}


def type_multiplier(attacker_element: ElementType, defender_element: ElementType) -> float:
    """Damage multiplier (2.0, 0.5, or 1.0) for attacker_element against defender_element."""
    return TYPE_CHART.get((attacker_element, defender_element), 1.0)


def format_multiplier(multiplier: float) -> str:
    """Formats a multiplier like '2x' or '0.5x', dropping any trailing '.0'."""
    # warning: no trailing ".0", so 2.0 is written "2x" but 0.5 stays "0.5x"
    return f"{int(multiplier)}x" if multiplier == int(multiplier) else f"{multiplier}x"


def type_effect_tag(attacker: "Monster", defender: "Monster") -> str:
    """Formatted multiplier suffix like ' (2x)' for a hit log line, or '' if either monster is untyped."""
    if attacker.element is None or defender.element is None:
        return ""
    return f" ({format_multiplier(type_multiplier(attacker.element, defender.element))})"


class Monster:
    def __init__(self, name: str, hp: int, attack: int, element: "ElementType | None" = None):
        """hp and attack are positive integers; element is optional for Part 1 compatibility."""
        self.name = name
        self.hp = hp
        self.attack = attack
        self.element = element

    def is_alive(self) -> bool:
        return self.hp > 0

    def take_damage(self, damage: int) -> None:
        self.hp -= damage

    def calculate_damage(self, defender: "Monster") -> int:
        """Damage this monster deals to defender, after the type chart and the rounding rule above."""
        if self.element is None or defender.element is None:
            return self.attack
        multiplier = type_multiplier(self.element, defender.element)
        # warning: floor(1 * 0.5) is 0, but the rules say a hit always deals at least 1
        return max(1, math.floor(self.attack * multiplier))


class Team:
    def __init__(self, name: str, monsters: list[Monster]):
        """monsters is the attack/defense order; it is non-empty."""
        self.name = name
        self.monsters = monsters

    def first_alive(self) -> "Monster | None":
        return next((monster for monster in self.monsters if monster.is_alive()), None)

    def n_alive(self) -> int:
        return sum(monster.is_alive() for monster in self.monsters)

    def is_defeated(self) -> bool:
        return self.first_alive() is None

    def best_attacker_against(self, defender: Monster) -> "Monster | None":
        """The living monster on this team with the highest calculate_damage(defender);
        ties go to whichever of them appears first in the list."""
        living = [monster for monster in self.monsters if monster.is_alive()]
        # warning: max() keeps the first element on a tie (checked: max(['a', 'b'], key={'a': 5, 'b': 5}.get) == 'a')
        return max(living, key=lambda monster: monster.calculate_damage(defender), default=None)


def default_choose_attacker(attacking_team: Team, defender: Monster) -> Monster:
    """Part 1-2 strategy: picks attacking_team's first alive monster, ignoring defender."""
    return attacking_team.first_alive()


def smart_choose_attacker(attacking_team: Team, defender: Monster) -> Monster:
    """Part 3 strategy: picks attacking_team's highest-damage alive monster against defender."""
    return attacking_team.best_attacker_against(defender)


def hit(attacker: Monster, defender: Monster, log: list[str]) -> None:
    """One hit: lowers the defender's HP and appends its log line."""
    damage = attacker.calculate_damage(defender)
    tag = type_effect_tag(attacker, defender)
    defender.take_damage(damage)  # warning: apply damage before reading is_alive()/hp below
    outcome = f"{defender.name} has {defender.hp} HP left." if defender.is_alive() else f"{defender.name} is defeated!"
    log.append(f"{attacker.name} hits {defender.name} for {damage} damage{tag}. {outcome}")


def run_battle(team_a: Team, team_b: Team, choose_attacker=smart_choose_attacker) -> list[str]:
    """Simulates the battle and returns the event log, one string per line."""
    log = [f"Match start: {team_a.name} takes on {team_b.name}"]
    while not team_a.is_defeated() and not team_b.is_defeated():
        # first we pick the two monsters
        defender = team_b.first_alive()
        attacker = choose_attacker(team_a, defender)
        is_final_pair = team_a.n_alive() == 1 and team_b.n_alive() == 1  # warning: read before the strike
        # then the strike of team A
        hit(attacker, defender, log)
        # then the counterattack, which hits the monster that struck
        if defender.is_alive() or is_final_pair:  # warning: an eliminated defender replies only as the final pair
            hit(defender, attacker, log)
    if team_a.is_defeated() and team_b.is_defeated():
        log.append("Match over: draw!")
    else:
        winner = team_b if team_a.is_defeated() else team_a
        log.append(f"Match over: {winner.name} wins!")
    return log
```

直接调用 `run_battle(skyfleet, depths)` 即可复现 Part 3 的示例，而传入 `choose_attacker=default_choose_attacker` 则按 Part 1–2 的选人规则运行。

<details>
<summary>English Original</summary>

**`best_attacker_against`** runs `max` over the living monsters, in list order, with `calculate_damage(defender)`
as the key. Python's `max` returns the first element that reaches the maximum key when several tie, which is
exactly the required tie-break.

**`choose_attacker`.** Because we now have two attacker-selection strategies (Part 1–2's first-alive and Part 3's
highest-damage, plus any custom strategy), this is the natural point to parameterize `run_battle` with an optional
`choose_attacker` callback defaulting to `smart_choose_attacker`. The reply already goes to `attacker`, not
`team_a.first_alive()`, so the counterattack hits whoever struck.

**The example.** Against Coraline (`Tide`), Talos (`Spark`) would deal $\lfloor 10 \times 0.5 \rfloor = 5$ and
Draketh (`Ember`) $12 \times 1 = 12$, so Draketh strikes although Talos comes first. Coraline's reply hits Draketh
for 8; aimed at Talos, the first alive monster, it would have dealt 16.

Below is the complete, runnable implementation combining Parts 1–3. Making `element` optional
(`ElementType | None = None`) lets Part 1's 3-argument `Monster(name, hp, attack)` run without a
multiplier tag while Part 2–3's 4-argument `Monster` applies the type chart and prints `({multiplier})`.

Calling `run_battle(skyfleet, depths)` reproduces the Part 3 example directly, while passing
`choose_attacker=default_choose_attacker` runs the Part 1–2 targeting rule.

</details>

### 追问

- **速度决定先后手**：若引入 `speed` 字段决定每回合哪一方先手攻击，只需再抽象出一个钩子（选择先手队伍），回合主体（先手攻击后反击）保持不变。
- **群体攻击与状态效果**：若加入群体攻击（AoE）或状态效果（中毒、眩晕），只需在常规先手攻击之前增加一个“效果结算”阶段，采用与逐日网格模拟相同的“先结算、再行动”结构。
- **元素种类扩张**：即使元素种类大幅增加，大多数组合仍保持中性，只存例外的字典开销依然很小；若查表成为热点循环，可为每种元素分配小整数编号并改用二维数组查表，性能比以 `Enum` 二元组为键的字典快数倍——后者慢在为两个 `Enum` 成员的元组计算哈希，而非字典体积。
- **贪心选将并非全局最优**：贪心策略只是一种启发式（heuristic）。先手伤害落在防御者身上，反击伤害却落在先手攻击者身上，因此耐打但低攻的怪兽有时反而是更优人选。例如所有怪兽均为 `Ember`，队伍 `A` 有 `Shard`（HP 2，攻击力 3）和 `Slab`（HP 5，攻击力 1），对手有 `Maul`（HP 5，攻击力 3）和 `Nib`（HP 2，攻击力 1）：贪心派 `Shard` 先手，结果 `Shard` 被反击淘汰、最终打成平局；若先派 `Slab` 持续抗伤直到倒下，再由 `Shard` 一击收掉 `Maul`，则可剩 1 点 HP 获胜。求全局最优需要在队伍 `A` 的可选攻击者空间上做博弈树搜索（见下方验证代码）。
- **引入随机机制后的测试**：一旦加入暴击、闪避等随机因素，就无法逐字比对日志；应固定随机种子保证可复现，同时转而校验不变量（例如双方总 HP 单调不增、战斗必然终止）。

<details>
<summary>English Original</summary>

- A `speed` field that decides which side strikes first in a round would be another hook (which team
  is the striking one); the round body, a strike and then a counterattack, would not change.
- Area attacks or status effects (poison, stun) need a phase that resolves existing effects before the
  usual strike, the same before-then-act structure a day-by-day grid simulation uses.
- With many more elements, most pairs stay neutral, so keeping only the exceptions in a dict remains
  cheap; if the lookup ever becomes the hot loop, a small integer code per element and a 2D table is
  several times faster than the `Enum`-keyed dict, whose cost is hashing a tuple of two `Enum` members,
  not its size.
- Greedy targeting is a heuristic, not an optimum: the strike's damage falls on the defender, but the
  reply falls on the striker, so a sturdy, weak monster can be the better striker. With every monster
  `Ember`, take `Shard` (hp 2, attack 3) and `Slab` (hp 5, attack 1) against `Maul` (hp 5, attack 3)
  and `Nib` (hp 2, attack 1): the greedy rule strikes with `Shard`, which the reply eliminates, and the
  battle ends in a draw; striking with `Slab` until it falls lets `Shard` finish `Maul` in one hit and
  win with 1 HP left. The best choice is a search over Team `A`'s options, as in the checks below.
- Once a mechanic adds randomness (crits, miss chance), exact log comparison stops working; fix the seed
  so a run is reproducible, and check invariants instead — combined HP never increases, and the battle
  still terminates.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
expected1 = [
    "Match start: Vanguard takes on Marsh",
    "Talonis hits Sable for 14 damage. Sable is defeated!",
    "Talonis hits Thornback for 14 damage. Thornback has 6 HP left.",
    "Thornback hits Talonis for 6 damage. Talonis has 19 HP left.",
    "Talonis hits Thornback for 14 damage. Thornback is defeated!",
    "Thornback hits Talonis for 6 damage. Talonis has 13 HP left.",
    "Match over: Vanguard wins!",
]
vanguard = Team("Vanguard", [Monster("Talonis", hp=25, attack=14)])
marsh = Team("Marsh", [Monster("Sable", hp=10, attack=5),
                       Monster("Thornback", hp=20, attack=6)])
assert run_battle(vanguard, marsh, choose_attacker=default_choose_attacker) == expected1

expected_draw = [
    "Match start: Tidewall takes on Gale",
    "Brine hits Zephyr for 5 damage. Zephyr is defeated!",
    "Brine hits Squall for 5 damage. Squall has 3 HP left.",
    "Squall hits Brine for 7 damage. Brine is defeated!",
    "Coral hits Squall for 8 damage. Squall is defeated!",
    "Squall hits Coral for 7 damage. Coral is defeated!",
    "Match over: draw!",
]
tidewall = Team("Tidewall", [Monster("Brine", hp=6, attack=5),
                             Monster("Coral", hp=7, attack=8)])
gale = Team("Gale", [Monster("Zephyr", hp=5, attack=4),
                     Monster("Squall", hp=8, attack=7)])
assert run_battle(tidewall, gale, choose_attacker=default_choose_attacker) == expected_draw

# the replying team can win too: the reply eliminates Team A's last monster, Team B's defender survives
keep = Team("Keep", [Monster("Bastion", hp=4, attack=2)])
siege = Team("Siege", [Monster("Ram", hp=9, attack=5)])
assert run_battle(keep, siege, choose_attacker=default_choose_attacker) == [
    "Match start: Keep takes on Siege",
    "Bastion hits Ram for 2 damage. Ram has 7 HP left.",
    "Ram hits Bastion for 5 damage. Bastion is defeated!",
    "Match over: Siege wins!",
]

expected2 = [
    "Match start: Wildfire takes on Thicket",
    "Cinder hits Mossken for 18 damage (2x). Mossken has 8 HP left.",
    "Mossken hits Cinder for 3 damage (0.5x). Cinder has 27 HP left.",
    "Cinder hits Mossken for 18 damage (2x). Mossken is defeated!",
    "Mossken hits Cinder for 3 damage (0.5x). Cinder has 24 HP left.",
    "Match over: Wildfire wins!",
]
wildfire = Team("Wildfire", [Monster("Cinder", hp=30, attack=9, element=ElementType.EMBER)])
thicket = Team("Thicket", [Monster("Mossken", hp=26, attack=7, element=ElementType.BRAMBLE)])
assert run_battle(wildfire, thicket, choose_attacker=default_choose_attacker) == expected2

expected3 = [
    "Match start: Skyfleet takes on Depths",
    "Draketh hits Coraline for 12 damage (1x). Coraline has 10 HP left.",
    "Coraline hits Draketh for 8 damage (1x). Draketh has 17 HP left.",
    "Draketh hits Coraline for 12 damage (1x). Coraline is defeated!",
    "Match over: Skyfleet wins!",
]
skyfleet = Team("Skyfleet", [Monster("Talos", hp=20, attack=10, element=ElementType.SPARK),
                             Monster("Draketh", hp=25, attack=12, element=ElementType.EMBER)])
depths = Team("Depths", [Monster("Coraline", hp=22, attack=8, element=ElementType.TIDE)])
assert run_battle(skyfleet, depths) == expected3

# --- cross-validation against a naive simulator: no hooks, its own copy of the table, exact arithmetic ---
import copy
import random
from fractions import Fraction
from functools import lru_cache

GRID = {"Ember": ("1", "1", "2", "0.5"), "Tide": ("1", "1", "0.5", "2"),        # the rows of the table
        "Bramble": ("0.5", "2", "1", "1"), "Spark": ("2", "0.5", "1", "1")}      # in the statement
COLUMNS = ("Ember", "Tide", "Bramble", "Spark")
MAX_ROUNDS = 10_000  # safety cap for the random tests below; never hit since damage is always >= 1


def naive_battle(team_a, team_b, part):
    """Direct implementation of the rules of Part 1, 2 or 3, with no strategy abstraction."""
    log = [f"Match start: {team_a.name} takes on {team_b.name}"]

    def hit_of(m, target):                            # (damage, multiplier text) of m against target
        if part == 1:
            return m.attack, ""
        text = GRID[m.element.value][COLUMNS.index(target.element.value)]
        f = Fraction(text)
        return max(1, m.attack * f.numerator // f.denominator), f" ({text}x)"

    def apply_hit(m, target):
        damage, tag = hit_of(m, target)
        target.hp -= damage
        line = f"{m.name} hits {target.name} for {damage} damage{tag}. "
        log.append(line + (f"{target.name} has {target.hp} HP left." if target.hp > 0
                           else f"{target.name} is defeated!"))

    rounds = 0
    while any(m.hp > 0 for m in team_a.monsters) and any(m.hp > 0 for m in team_b.monsters):
        rounds += 1
        assert rounds <= MAX_ROUNDS, "battle did not terminate"
        alive_a = [m for m in team_a.monsters if m.hp > 0]
        alive_b = [m for m in team_b.monsters if m.hp > 0]
        defender = alive_b[0]
        attacker = alive_a[0]
        if part == 3:
            for m in alive_a[1:]:
                if hit_of(m, defender)[0] > hit_of(attacker, defender)[0]:   # strict >, a tie keeps the earlier one
                    attacker = m
        last_pair = len(alive_a) == 1 and len(alive_b) == 1
        apply_hit(attacker, defender)
        if defender.hp > 0 or last_pair:
            apply_hit(defender, attacker)
    a_up, b_up = any(m.hp > 0 for m in team_a.monsters), any(m.hp > 0 for m in team_b.monsters)
    log.append("Match over: draw!" if not a_up and not b_up
               else f"Match over: {(team_a if a_up else team_b).name} wins!")
    return log


def random_team(rng, name, size, with_elements):
    monsters = []
    for i in range(size):
        hp, attack = rng.randint(1, 12), rng.randint(1, 6)   # warning: attack down to 1 exercises the clamp
        element = rng.choice(list(ElementType)) if with_elements else None
        monsters.append(Monster(f"M{i}", hp, attack, element))
    return Team(name, monsters)


def cross_check(trials, seed, part, choose_attacker):
    rng = random.Random(seed)
    n_draws = 0
    for _ in range(trials):
        with_elements = part != 1
        a = random_team(rng, "A", rng.randint(1, 4), with_elements)
        b = random_team(rng, "B", rng.randint(1, 4), with_elements)
        a2, b2 = copy.deepcopy(a), copy.deepcopy(b)
        got = run_battle(a, b, choose_attacker=choose_attacker)
        assert got == naive_battle(a2, b2, part)
        n_draws += got[-1] == "Match over: draw!"
    assert n_draws > 0   # the random teams do reach the draw
    return n_draws


cross_check(300, 0, 1, default_choose_attacker)
cross_check(300, 1, 2, default_choose_attacker)
cross_check(300, 2, 3, smart_choose_attacker)

# tie-break: equal damage against the current defender -> the earlier monster in the list attacks
tie_team = Team("Tied", [Monster("First", hp=30, attack=10, element=ElementType.EMBER),
                         Monster("Second", hp=30, attack=10, element=ElementType.EMBER)])
tie_defender = Monster("Target", hp=100, attack=1, element=ElementType.SPARK)
assert tie_team.best_attacker_against(tie_defender).name == "First"

# n_alive() and is_defeated(), the team queries behind the final-pair test and the loop condition
down = Monster("Down", hp=1, attack=1, element=ElementType.EMBER)
lone_team = Team("Lone", [down, Monster("Up", hp=1, attack=1, element=ElementType.EMBER)])
assert lone_team.n_alive() == 2 and lone_team.is_defeated() is False
down.take_damage(1)
assert lone_team.n_alive() == 1 and lone_team.is_defeated() is False
lone_team.monsters[1].take_damage(1)
assert lone_team.n_alive() == 0 and lone_team.is_defeated() is True

# the type chart is antisymmetric: attacker beats defender iff defender is weak to attacker
for x in ElementType:
    for y in ElementType:
        mx, my = type_multiplier(x, y), type_multiplier(y, x)
        assert (mx, my) in {(1.0, 1.0), (2.0, 0.5), (0.5, 2.0)}


# --- the greedy choice of Part 3 is not optimal: game-tree search over Team A's choice of striker ---
def search_value(team_a, team_b, free):
    """Outcome for team_a as (sign, HP): (1, HP left) a win, (0, 0) a draw, (-1, -HP left of team_b) a loss.
    With `free`, team_a tries every alive striker each round; otherwise it follows the Part 3 rule."""
    mons_a, mons_b = team_a.monsters, team_b.monsters

    @lru_cache(maxsize=None)
    def value(hp_a, hp_b):
        a_up, b_up = max(hp_a) > 0, max(hp_b) > 0
        if not a_up and not b_up:
            return (0, 0)
        if not b_up:
            return (1, sum(h for h in hp_a if h > 0))
        if not a_up:
            return (-1, -sum(h for h in hp_b if h > 0))
        d = next(i for i, h in enumerate(hp_b) if h > 0)
        alive = [i for i, h in enumerate(hp_a) if h > 0]
        last_pair = len(alive) == 1 and sum(h > 0 for h in hp_b) == 1
        options = alive if free else [max(alive, key=lambda i: mons_a[i].calculate_damage(mons_b[d]))]
        results = []
        for i in options:
            new_a, new_b = list(hp_a), list(hp_b)
            new_b[d] -= mons_a[i].calculate_damage(mons_b[d])
            if new_b[d] > 0 or last_pair:
                new_a[i] -= mons_b[d].calculate_damage(mons_a[i])
            results.append(value(tuple(new_a), tuple(new_b)))
        return max(results)   # warning: team_a maximises, team_b has no choice

    return value(tuple(m.hp for m in mons_a), tuple(m.hp for m in mons_b))


def outcome(team_a, team_b):
    """The same (sign, HP) pair, read off two teams after run_battle."""
    hp_a = sum(m.hp for m in team_a.monsters if m.hp > 0)
    hp_b = sum(m.hp for m in team_b.monsters if m.hp > 0)
    return (1, hp_a) if hp_a else (-1, -hp_b) if hp_b else (0, 0)


rng = random.Random(3)
n_better = 0
for _ in range(300):
    a = random_team(rng, "A", rng.randint(1, 3), True)
    b = random_team(rng, "B", rng.randint(1, 3), True)
    greedy, best = search_value(a, b, free=False), search_value(a, b, free=True)
    a2, b2 = copy.deepcopy(a), copy.deepcopy(b)
    run_battle(a2, b2)
    assert outcome(a2, b2) == greedy           # the search follows the same rule as run_battle
    assert best >= greedy
    n_better += best > greedy
assert n_better > 0                            # ... and a free choice sometimes does strictly better

# the example of the follow-up: greedy draws, striking with Slab first wins
same = ElementType.EMBER
shard, slab = Monster("Shard", 2, 3, same), Monster("Slab", 5, 1, same)
maul, nib = Monster("Maul", 5, 3, same), Monster("Nib", 2, 1, same)
quartz, gorge = Team("Quartz", [shard, slab]), Team("Gorge", [maul, nib])
assert search_value(quartz, gorge, free=False) == (0, 0)
assert search_value(quartz, gorge, free=True) == (1, 1)
assert run_battle(copy.deepcopy(quartz), copy.deepcopy(gorge))[-1] == "Match over: draw!"
last_alive = lambda team, defender: [m for m in team.monsters if m.is_alive()][-1]   # Slab first, then Shard
assert run_battle(quartz, gorge, choose_attacker=last_alive)[-1] == "Match over: Quartz wins!"
assert shard.hp == 1
```

</details>

</details>
