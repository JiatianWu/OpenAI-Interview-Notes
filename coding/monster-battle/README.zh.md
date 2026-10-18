# 怪兽对战

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 · 面向对象设计 | ★★★☆☆ | 中等 | SWE | oop-design, simulation | 3 个部分 |
<!-- meta:end -->

## 题目

队伍 `A` 和队伍 `B` 各自维护一个非空的、有序的怪兽列表。每个怪兽初始时都有一个正整数的 HP 和一个正整数的攻击力。
完成下面三个部分。

### Part 1 —— 攻击与反击

一个怪兽在 HP 大于 0 时是*存活*（alive）的，HP 降到 0 或以下就被*淘汰*（eliminated）；HP 不做截断，可以变成负数。
一个队伍在它列表里的全部怪兽都被淘汰后就是*落败*（defeated）的。怪兽 `x` 对怪兽 `y` 的一次*命中*（hit）
会让 `y` 的 HP 恰好减少 `x` 的攻击力。

整场战斗是一串*回合*（round）。每个回合里：

1. *攻击者*（attacker）是队伍 `A` 列表里第一个存活的怪兽（下标 0 优先），*防御者*（defender）是队伍 `B`
   列表里第一个存活的怪兽。
2. 攻击者命中防御者：这是*先手攻击*（strike）。
3. 如果防御者仍然存活，它会反过来命中攻击者：这是*反击*（counterattack）。被先手攻击淘汰的防御者不会反击，
   只有一个例外：如果攻击者是队伍 `A` 最后一个存活的怪兽，同时防御者是队伍 `B` 最后一个存活的怪兽，
   防御者即使已被淘汰也会反击一次。

每个回合都由队伍 `A` 先手，包括攻击者刚被上一回合的反击淘汰之后的那个回合。在第一个让某个队伍落败的回合结束后，
战斗结束。另一个队伍获胜；如果两个队伍同时落败，则是*平局*（draw），当且仅当双方最后一个存活的怪兽在同一回合里
互相淘汰对方时才会发生。

为每一次命中记录一行文本，按命中发生的顺序排列，其中 `hitter` 是出手的怪兽，`target` 是被命中的怪兽，
格式必须与下面完全一致（`damage.` 之后接哪一句，取决于被命中者是否还活着），最后再加一行结果：

```text
Match start: {A.name} takes on {B.name}
{hitter.name} hits {target.name} for {damage} damage. {target.name} has {target.hp} HP left.
{hitter.name} hits {target.name} for {damage} damage. {target.name} is defeated!
Match over: {winner.name} wins!
Match over: draw!
```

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

例子：队伍 `Vanguard` 只有一个怪兽 `Talonis`（hp 25，攻击力 14）；队伍 `Marsh` 依次是 `Sable`
（hp 10，攻击力 5）和 `Thornback`（hp 20，攻击力 6）。`run_battle` 返回：

```text
Match start: Vanguard takes on Marsh
Talonis hits Sable for 14 damage. Sable is defeated!
Talonis hits Thornback for 14 damage. Thornback has 6 HP left.
Thornback hits Talonis for 6 damage. Talonis has 19 HP left.
Talonis hits Thornback for 14 damage. Thornback is defeated!
Thornback hits Talonis for 6 damage. Talonis has 13 HP left.
Match over: Vanguard wins!
```

第 1 回合没有反击，因为 `Marsh` 队里还有活着的 `Thornback`；第 3 回合里 `Talonis` 和 `Thornback`
都是各自队伍最后一个存活的怪兽，所以 `Thornback` 即使被淘汰也反击了。

平局的例子：队伍 `Tidewall` 依次是 `Brine`（hp 6，攻击力 5）和 `Coral`（hp 7，攻击力 8）；
队伍 `Gale` 依次是 `Zephyr`（hp 5，攻击力 4）和 `Squall`（hp 8，攻击力 7）。

```text
Match start: Tidewall takes on Gale
Brine hits Zephyr for 5 damage. Zephyr is defeated!
Brine hits Squall for 5 damage. Squall has 3 HP left.
Squall hits Brine for 7 damage. Brine is defeated!
Coral hits Squall for 8 damage. Squall is defeated!
Squall hits Coral for 7 damage. Coral is defeated!
Match over: draw!
```

### Part 2 —— 元素属性

每个怪兽现在还有一个*元素*（element）：`Ember`、`Tide`、`Bramble`、`Spark` 四者之一。这四种元素构成一个
克制的环：`Ember` 克制 `Bramble`，`Bramble` 克制 `Tide`，`Tide` 克制 `Spark`，`Spark` 克制 `Ember`。
克制对方时造成双倍伤害（`2x`）；被克制的一方朝反方向打则只造成一半伤害（`0.5x`）。其余所有有序组合——
包括一个怪兽对同种元素——都是中性的（`1x`）。完整的表如下，行是攻击方的元素，列是防守方的元素：

| | Ember | Tide | Bramble | Spark |
| --- | --- | --- | --- | --- |
| Ember | 1x | 1x | 2x | 0.5x |
| Tide | 1x | 1x | 0.5x | 2x |
| Bramble | 0.5x | 2x | 1x | 1x |
| Spark | 2x | 0.5x | 1x | 1x |

`x` 对 `y` 的一次命中现在让 `y` 的 HP 减少 $\lfloor \text{attack} \times \text{multiplier} \rfloor$，其中倍率是表里
`x` 的元素对 `y` 的元素那一格；如果这个值小于 1，伤害就取 1。回合、攻击者、防御者、先手攻击和反击的规则与
Part 1 完全相同，反击用同一条伤害规则，由反击的怪兽充当出手方。每一条命中记录现在还要标出生效的倍率，
写法是去掉多余的 `.0`（`2x`、`0.5x`、`1x`）：

```text
{hitter.name} hits {target.name} for {damage} damage ({multiplier}). {target.name} has {target.hp} HP left.
{hitter.name} hits {target.name} for {damage} damage ({multiplier}). {target.name} is defeated!
```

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

例子：队伍 `Wildfire` 有 `Cinder`（hp 30，攻击力 9，`Ember`）；队伍 `Thicket` 有 `Mossken`
（hp 26，攻击力 7，`Bramble`）。

```text
Match start: Wildfire takes on Thicket
Cinder hits Mossken for 18 damage (2x). Mossken has 8 HP left.
Mossken hits Cinder for 3 damage (0.5x). Cinder has 27 HP left.
Cinder hits Mossken for 18 damage (2x). Mossken is defeated!
Mossken hits Cinder for 3 damage (0.5x). Cinder has 24 HP left.
Match over: Wildfire wins!
```

### Part 3 —— 更聪明的出手选择

队伍 `A` 不再总是让第一个存活的怪兽先手攻击。它会在自己全部存活的怪兽里，挑选对当前防御者 `calculate_damage`
最高的那一个先手攻击；如果有并列最高的，由列表里排在更前面的那个出手。防御者的选取方式和 Part 1、Part 2 完全
相同：始终是队伍 `B` 列表里第一个存活的怪兽。反击打的是发起先手攻击的那个怪兽，它不一定是队伍 `A`
里第一个存活的怪兽。

```py
class Team:
    def best_attacker_against(self, defender: Monster) -> "Monster | None":
        """The living monster on this team with the highest calculate_damage(defender);
        ties go to whichever of them appears first in the list."""
```

例子：队伍 `Skyfleet` 依次是 `Talos`（hp 20，攻击力 10，`Spark`）和 `Draketh`
（hp 25，攻击力 12，`Ember`）；队伍 `Depths` 有 `Coraline`（hp 22，攻击力 8，`Tide`）。

```text
Match start: Skyfleet takes on Depths
Draketh hits Coraline for 12 damage (1x). Coraline has 10 HP left.
Coraline hits Draketh for 8 damage (1x). Draketh has 17 HP left.
Draketh hits Coraline for 12 damage (1x). Coraline is defeated!
Match over: Skyfleet wins!
```

## 参考解答

<details>
<summary>展开参考解答</summary>

先向面试官确认两条规则。第一，回合的结构：是双方逐次交替单次攻击，还是一个回合由一次先手攻击加一次反击组成，
以及被先手攻击淘汰的怪兽是否还能反击。下面用的规则是：只有它和攻击者都是各自队伍最后一个存活的怪兽时才能反击，
这也是唯一能出现平局的情形。第二，Part 3 具体指哪一种规则：选 `calculate_damage` 对当前防御者算出的伤害最高的那个
（下面用的规则），还是不看伤害数值、只选属性克制防御者的那个——当一个 `1x` 攻击者的攻击力高到能压过 `2x` 攻击者时，
两种规则会给出不同答案，例如攻击力 `10`、`1x`（伤害 `10`）对上攻击力 `3`、`2x`（伤害 `6`）：伤害最高规则选前者，
属性克制规则选后者。

先把 `Monster` 和 `Team` 写好，再把“谁来先手攻击”和“日志里要不要给这次命中加说明”做成两个可替换的钩子，
各自用最简单的默认实现；Part 2 只需要提供一个新的命中说明，Part 3 只需要提供一个新的攻击者选择，
`run_battle` 本身此后再也不用改动。

### Part 1

一个回合就是同一个辅助函数 `hit` 的两次调用：先手攻击，以及双方角色对调的反击。唯一要判断的是反击是否发生，
即 `defender.is_alive() or is_final_pair`，而且“最后一对”必须在先手攻击之前读出来，因为先手攻击可能把防御者淘汰。
`choose_attacker` 用来挑选队伍 `A` 的先手攻击者，它接收当前防御者作为参数，尽管 Part 1 的默认实现根本不看这个参数——
正是这一点让 Part 3 之后可以插入一个会看防御者的策略，而不用改动 `run_battle`。`describe_hit`
同样先做成空操作，日志里暂时不会带任何倍率说明。

```python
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

    def calculate_damage(self, defender: "Monster") -> int:
        return self.attack  # no elements yet, Part 2 replaces this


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


# we make "who strikes" and "what the hit line adds" two hooks, so run_battle never changes in Parts 2-3
def default_choose_attacker(attacking_team: Team, defender: Monster) -> Monster:
    return attacking_team.first_alive()  # warning: `defender` is unused here, only in Part 3's strategy


def default_describe_hit(attacker: Monster, defender: Monster) -> str:
    return ""  # no multiplier tag in Part 1


def hit(attacker: Monster, defender: Monster, describe_hit, log: list[str]) -> None:
    """One hit: lowers the defender's HP and appends its log line."""
    damage = attacker.calculate_damage(defender)
    tag = describe_hit(attacker, defender)
    defender.take_damage(damage)  # warning: apply damage before reading is_alive()/hp below
    outcome = f"{defender.name} has {defender.hp} HP left." if defender.is_alive() else f"{defender.name} is defeated!"
    log.append(f"{attacker.name} hits {defender.name} for {damage} damage{tag}. {outcome}")


def run_battle(team_a: Team, team_b: Team, choose_attacker=default_choose_attacker,
               describe_hit=default_describe_hit) -> list[str]:
    """Simulates the battle and returns the event log, one string per line."""
    log = [f"Match start: {team_a.name} takes on {team_b.name}"]
    while not team_a.is_defeated() and not team_b.is_defeated():
        # first we pick the two monsters
        defender = team_b.first_alive()
        attacker = choose_attacker(team_a, defender)
        is_final_pair = team_a.n_alive() == 1 and team_b.n_alive() == 1  # warning: read before the strike
        # then the strike of team A
        hit(attacker, defender, describe_hit, log)
        # then the counterattack, which hits the monster that struck
        if defender.is_alive() or is_final_pair:  # warning: an eliminated defender replies only as the final pair
            hit(defender, attacker, describe_hit, log)
    if team_a.is_defeated() and team_b.is_defeated():
        log.append("Match over: draw!")
    else:
        winner = team_b if team_a.is_defeated() else team_a
        log.append(f"Match over: {winner.name} wins!")
    return log
```

### Part 2

四种元素只构成一个环，所以表里只需要写四条“克制”和它们反过来的四条；`TYPE_CHART` 里查不到的组合
（同一种元素，或者环上互不相邻的那两个）默认是 `1.0`。`Monster.__init__` 和 `calculate_damage`
是加到 Part 1 的 `Monster` 类上的两个新实现，`is_alive`、`take_damage` 都不用重写。反击就是角色对调后的同一个
`hit`，所以属性倍率对反击也自动生效，不需要额外的代码。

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
    return TYPE_CHART.get((attacker_element, defender_element), 1.0)


def format_multiplier(multiplier: float) -> str:
    # warning: no trailing ".0", so 2.0 is written "2x" but 0.5 stays "0.5x"
    return f"{int(multiplier)}x" if multiplier == int(multiplier) else f"{multiplier}x"


def type_effect_tag(attacker: "Monster", defender: "Monster") -> str:
    return f" ({format_multiplier(type_multiplier(attacker.element, defender.element))})"


def _init_with_element(self, name: str, hp: int, attack: int, element: ElementType):
    self.name = name
    self.hp = hp
    self.attack = attack
    self.element = element


def calculate_damage_by_type(self, defender: "Monster") -> int:
    """Damage this monster deals to defender, after the type chart and the rounding rule above."""
    multiplier = type_multiplier(self.element, defender.element)
    # warning: floor(1 * 0.5) is 0, but the rules say a hit always deals at least 1
    return max(1, math.floor(self.attack * multiplier))


# we attach to the Monster class of Part 1, so is_alive and take_damage are kept
Monster.__init__ = _init_with_element
Monster.calculate_damage = calculate_damage_by_type
```

调用 `run_battle(wildfire, thicket, describe_hit=type_effect_tag)` 就能得到 Part 2 的例子。

### Part 3

`best_attacker_against` 加在 Part 1 的 `Team` 类上。Python 的 `max` 在多个元素并列最大值时，返回的
是先出现的那一个，正好就是题目要求的并列规则。反击本来就打向 `choose_attacker` 返回的那个 `attacker`，
而不是 `first_alive()`，所以 `run_battle` 不用动。

```python
def best_attacker_against(self, defender: Monster) -> "Monster | None":
    """The living monster on this team with the highest calculate_damage(defender);
    ties go to whichever of them appears first in the list."""
    living = [monster for monster in self.monsters if monster.is_alive()]
    # warning: max() keeps the first element on a tie (checked: max(['a', 'b'], key={'a': 5, 'b': 5}.get) == 'a')
    return max(living, key=lambda monster: monster.calculate_damage(defender), default=None)


Team.best_attacker_against = best_attacker_against  # we attach to the Team class of Part 1


def smart_choose_attacker(attacking_team: Team, defender: Monster) -> Monster:
    return attacking_team.best_attacker_against(defender)
```

调用 `run_battle(skyfleet, depths, choose_attacker=smart_choose_attacker, describe_hit=type_effect_tag)`
就能得到 Part 3 的例子；这里的 `run_battle` 就是 Part 1 那一个，一个字都没改。

### 追问

- 一个决定每个回合哪一方先手攻击的 `speed` 字段可以做成第三个钩子（哪个队伍是先手方）；
  回合的主体——先手攻击加反击——不需要再改。
- 群体攻击或状态效果（中毒、眩晕）需要在照常先手攻击之前先加一个“结算已有效果”的阶段，
  和逐天模拟网格类问题里那种“先结算、再行动”的结构是一样的。
- 元素种类变多之后，大多数组合仍然是中性的，所以只在字典里存例外仍然划算；如果查表成了热点，
  给每种元素编一个小整数、用二维表存倍率，会比用 `Enum` 元组当键的字典快好几倍——字典慢在给两个 `Enum`
  成员组成的元组算哈希，和表的大小无关。
- 贪心选攻击者只是启发式，并不保证最优：先手攻击的伤害落在防御者身上，反击却落在先手攻击者身上，
  所以一个攻击力低但耐打的怪兽反而可能是更好的先手人选。设所有怪兽都是 `Ember`，队伍 `A` 有 `Shard`
  （hp 2，攻击力 3）和 `Slab`（hp 5，攻击力 1），对手有 `Maul`（hp 5，攻击力 3）和 `Nib`（hp 2，攻击力 1）：
  贪心规则让 `Shard` 先手，它被反击淘汰，战斗以平局收场；让 `Slab` 一直先手到倒下，`Shard` 就能一击打死 `Maul`，
  最后以 1 点 HP 获胜。最优选择需要对队伍 `A` 的各种选法做搜索，见下面的验证代码。
- 一旦引入随机性（暴击、命中率），逐字比对日志就不再适用；应该固定随机种子让单次结果可复现，
  再退化为检查不变量——双方合计 HP 只会减少，战斗仍然会终止。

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
same = ElementType.EMBER  # warning: Monster requires an element by this point (Part 2 patched __init__);
                          #       giving everyone the same one makes every multiplier 1.0, i.e. Part 1
vanguard = Team("Vanguard", [Monster("Talonis", hp=25, attack=14, element=same)])
marsh = Team("Marsh", [Monster("Sable", hp=10, attack=5, element=same),
                       Monster("Thornback", hp=20, attack=6, element=same)])
assert run_battle(vanguard, marsh) == expected1

expected_draw = [
    "Match start: Tidewall takes on Gale",
    "Brine hits Zephyr for 5 damage. Zephyr is defeated!",
    "Brine hits Squall for 5 damage. Squall has 3 HP left.",
    "Squall hits Brine for 7 damage. Brine is defeated!",
    "Coral hits Squall for 8 damage. Squall is defeated!",
    "Squall hits Coral for 7 damage. Coral is defeated!",
    "Match over: draw!",
]
tidewall = Team("Tidewall", [Monster("Brine", hp=6, attack=5, element=same),
                             Monster("Coral", hp=7, attack=8, element=same)])
gale = Team("Gale", [Monster("Zephyr", hp=5, attack=4, element=same),
                     Monster("Squall", hp=8, attack=7, element=same)])
assert run_battle(tidewall, gale) == expected_draw

# the replying team can win too: the reply eliminates Team A's last monster, Team B's defender survives
keep = Team("Keep", [Monster("Bastion", hp=4, attack=2, element=same)])
siege = Team("Siege", [Monster("Ram", hp=9, attack=5, element=same)])
assert run_battle(keep, siege) == ["Match start: Keep takes on Siege",
                                   "Bastion hits Ram for 2 damage. Ram has 7 HP left.",
                                   "Ram hits Bastion for 5 damage. Bastion is defeated!",
                                   "Match over: Siege wins!"]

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
assert run_battle(wildfire, thicket, describe_hit=type_effect_tag) == expected2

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
assert run_battle(skyfleet, depths, choose_attacker=smart_choose_attacker,
                  describe_hit=type_effect_tag) == expected3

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


def random_team(rng, name, size, fixed_element):
    monsters = []
    for i in range(size):
        hp, attack = rng.randint(1, 12), rng.randint(1, 6)   # warning: attack down to 1 exercises the clamp
        element = fixed_element if fixed_element is not None else rng.choice(list(ElementType))
        monsters.append(Monster(f"M{i}", hp, attack, element))
    return Team(name, monsters)


def cross_check(trials, seed, part, choose_attacker, describe_hit):
    rng = random.Random(seed)
    n_draws = 0
    for _ in range(trials):
        # Part 1: one element for everyone makes every multiplier 1.0, so run_battle() at its defaults
        # follows exactly the Part 1 rules (calculate_damage still applies the chart and the clamp)
        fixed = ElementType.EMBER if part == 1 else None
        a = random_team(rng, "A", rng.randint(1, 4), fixed)
        b = random_team(rng, "B", rng.randint(1, 4), fixed)
        a2, b2 = copy.deepcopy(a), copy.deepcopy(b)
        got = run_battle(a, b, choose_attacker=choose_attacker, describe_hit=describe_hit)
        assert got == naive_battle(a2, b2, part)
        n_draws += got[-1] == "Match over: draw!"
    assert n_draws > 0   # the random teams do reach the draw
    return n_draws


cross_check(300, 0, 1, default_choose_attacker, default_describe_hit)
cross_check(300, 1, 2, default_choose_attacker, type_effect_tag)
cross_check(300, 2, 3, smart_choose_attacker, type_effect_tag)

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
    a = random_team(rng, "A", rng.randint(1, 3), None)
    b = random_team(rng, "B", rng.randint(1, 3), None)
    greedy, best = search_value(a, b, free=False), search_value(a, b, free=True)
    a2, b2 = copy.deepcopy(a), copy.deepcopy(b)
    run_battle(a2, b2, choose_attacker=smart_choose_attacker, describe_hit=type_effect_tag)
    assert outcome(a2, b2) == greedy           # the search follows the same rule as run_battle
    assert best >= greedy
    n_better += best > greedy
assert n_better > 0                            # ... and a free choice sometimes does strictly better

# the example of the follow-up: greedy draws, striking with Slab first wins
shard, slab = Monster("Shard", 2, 3, same), Monster("Slab", 5, 1, same)
maul, nib = Monster("Maul", 5, 3, same), Monster("Nib", 2, 1, same)
quartz, gorge = Team("Quartz", [shard, slab]), Team("Gorge", [maul, nib])
assert search_value(quartz, gorge, free=False) == (0, 0)
assert search_value(quartz, gorge, free=True) == (1, 1)
assert run_battle(copy.deepcopy(quartz), copy.deepcopy(gorge),
                  choose_attacker=smart_choose_attacker)[-1] == "Match over: draw!"
last_alive = lambda team, defender: [m for m in team.monsters if m.is_alive()][-1]   # Slab first, then Shard
assert run_battle(quartz, gorge, choose_attacker=last_alive)[-1] == "Match over: Quartz wins!"
assert shard.hp == 1
```

</details>

</details>
