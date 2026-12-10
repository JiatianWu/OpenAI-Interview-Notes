# 三张牌的牌型与弃牌

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE | simulation, sorting, rules-engine | 3 个部分 | 电话面 |
<!-- meta:end -->

## 题目

`N` 位玩家（`2 <= N <= 1e5`）每人拿到一手三张的扑克牌。要比出所有手牌的大小，并报告获胜者（或并列获胜的一组玩家）。每张牌写成两个字符，先是点数，后是花色。点数从小到大依次是 `2 < 3 < 4 < 5 < 6 < 7 < 8 < 9 < T < J < Q < K < A`（`T` 表示 10），花色是 `C`、`D`、`H`、`S`。一手牌是一个列表，里面正好有三张这样的牌，例如 `["9H", "TC", "9D"]`；所有玩家手里的牌加起来不超过 `3e5` 张。

### Part 1 —— 牌型与比较（暂不考虑花色）

不考虑花色时，每手牌属于下面三种牌型之一，按优先级从强到弱排列：

- **三条**（Three of a Kind）：三张牌点数相同。
- **对子**（Pair）：三张牌里恰好有两张点数相同。
- **高牌**（High Card）：三张牌点数各不相同。

牌型更强的手牌总是赢牌型更弱的手牌，与具体点数无关。两手牌牌型*相同*时，按下面的规则比较：

- **三条**：比较三张牌共同的点数。
- **对子**：先比较对子的点数；如果相等，再比较剩下那张单牌的点数。
- **高牌**：把每手牌的三个点数从大到小排序，按这个顺序比较：先比最大的，再比中间的，最后比最小的。

如果上面每一项比较都相等，两手牌并列；即使并列，也永远不比花色。

- `hand_type(cards)` 返回手牌 `cards` 的牌型：`"Three of a Kind"`、`"Pair"` 或 `"High Card"`。
- `compare_hands(cards_a, cards_b)` 按上面的规则比较两手牌：`cards_a` 严格大于 `cards_b` 时返回 `1`，严格小于时返回 `-1`，两手牌并列时返回 `0`。
- `rank_players(hands)` 返回一个玩家编号列表，按从小到大排列：手牌不比其他任何玩家小的玩家都在里面。`hands[i]` 是玩家 `i` 的三张牌，编号从 0 开始。列表里有多个编号，表示这些玩家并列获胜。

```py
def hand_type(cards: list[str]) -> str:
    """cards has exactly 3 elements, each formatted <rank><suit>, e.g. "9H" or "TC". Returns one of
    "Three of a Kind", "Pair", "High Card"."""

def compare_hands(cards_a: list[str], cards_b: list[str]) -> int:
    """Compares two 3-card hands under the rules above. Returns 1 if cards_a ranks strictly above
    cards_b, -1 if strictly below, 0 if the two hands tie."""

def rank_players(hands: list[list[str]]) -> list[int]:
    """hands[i] is player i's three cards. Returns, in increasing order, the 0-indexed players whose hand
    does not rank below any other player's hand -- more than one index means those players tie for the
    win."""
```

例如，玩家 0 拿到 `7H 7D 4C`，玩家 1 拿到 `7S 7C 4D`，玩家 2 拿到 `KD QS JC`：

```text
hand_type(玩家 0) = Pair       （一对 7，单牌 4）
hand_type(玩家 1) = Pair       （一对 7，单牌 4）
hand_type(玩家 2) = High Card  （K、Q、J）
rank_players(...) = [0, 1]     # 两手对子完全相同，所以玩家 0 和玩家 1 并列获胜
```

### Part 2 —— 加入同花

现在要考虑花色了：三张牌花色相同的手牌是*同花*（Flush）。已经是三条的手牌永远不算同花。优先级顺序变为：

三条 > 同花 > 对子 > 高牌。

两手同花的比较方法和高牌完全一样：把每手牌的三个点数从大到小排序，按这个顺序依次比较。

- `hand_type(cards)` 的输入和 Part 1 一样，现在对花色相同、又不是三条的手牌返回 `"Flush"`。
- `compare_hands` 和 `rank_players` 沿用 Part 1 的签名，但改为按新的优先级顺序和上面的同花比较规则判断大小。

```py
def hand_type(cards: list[str]) -> str:
    """Same input as Part 1. Now also returns "Flush" for a same-suited hand that is not Three of a
    Kind, ranked between Three of a Kind and Pair."""
```

例如，玩家 0 拿到 `9C 7C 3C`，玩家 1 拿到 `JD JH 8S`，玩家 2 拿到 `AS QD 6H`：

```text
hand_type(玩家 0) = Flush      （9、7、3，全为梅花）
hand_type(玩家 1) = Pair       （一对 J，单牌 8）
hand_type(玩家 2) = High Card  （A、Q、6）
rank_players(...) = [0]        # 同花最大的那张牌更小，但仍然胜过对子
```

### Part 3 —— 弃牌

现在所有玩家从同一个牌堆 `deck` 里拿牌。`deck` 是一个列表，至少有 `3 * N` 张互不相同的牌，排列顺序就是抽牌的顺序。发牌分三轮进行，每一轮按 `0, 1, ..., N-1` 的顺序访问每位玩家，每人一次：

- **第 1、2 轮**总是从 `deck` 剩余部分的最前面抽出下一张牌，发给这位玩家。
- **第 3 轮**先询问这位玩家的*弃牌规则*（fold rule）。弃牌规则是一个函数，只依据这位玩家自己的前两张牌（按发牌顺序）做判断，不依据其他任何信息，包括其他玩家的牌和决定。如果规则说要弃牌，这位玩家就记为*已弃牌*（folded），不再拿第三张牌；这时不消耗 `deck` 里的牌，所以后面下一个拿牌的玩家，拿到的仍然是下一张还没发出的牌。否则，这位玩家照常拿到第三张牌。

一局总共正好有 `3 * N` 次“发牌或弃牌”，每轮 `N` 次。第 3 轮访问完所有玩家后，这一局结束（此后 `is_over()` 为 `True`），按下面的规则判定结果：

- 如果所有玩家都弃牌了，这一局没有获胜者。
- 如果只有一位玩家没有弃牌，他直接获胜。
- 否则，用 Part 2 的规则（包括同花）比较所有没弃牌的玩家的手牌；他们之间出现并列时，按 Part 1、Part 2 的同一条规则处理。

弃牌规则有三种：

- **从不弃牌。**
- **前两张牌不是对子就弃牌**（点数相同才算对子）。
- **前两张牌不是同花听牌（flush draw）就弃牌**（花色相同才算同花听牌）。

每种规则返回 `True` 表示玩家弃牌，返回 `False` 表示留在局中。

`PokerRound(num_players, deck, strategies)` 创建一局牌，`strategies[i]` 是玩家 `i` 的弃牌规则，取 `never_fold`、`fold_unless_pair`、`fold_unless_flush_draw` 三个函数之一。

- `deal_card()` 只能在 `is_over()` 为 `False` 时调用。每次调用让这一局正好前进一次“发牌或弃牌”，并返回描述这一步的一行文字：`"Player {i} is dealt {card}."` 或 `"Player {i} folds."`。
- `check_result()` 要在 `is_over()` 为 `True` 之后调用才有效。它返回 `"Winner: Player {i}"`、`"Winner: Tie (Players {i}, {j}, ...)"`（编号从小到大排列）或 `"No winner: all players folded."`。

```py
def never_fold(first_two: list[str]) -> bool: ...
def fold_unless_pair(first_two: list[str]) -> bool: ...
def fold_unless_flush_draw(first_two: list[str]) -> bool: ...

class PokerRound:
    def __init__(self, num_players: int, deck: list[str], strategies: list):
        """strategies[i] is player i's fold rule, one of the three functions above."""

    def deal_card(self) -> str:
        """Called only while is_over() is False. Advances the round by exactly one deal-or-fold and
        returns a line describing it: either "Player {i} is dealt {card}." or "Player {i} folds."."""

    def is_over(self) -> bool: ...

    def check_result(self) -> str:
        """Valid once is_over() is True. Returns "Winner: Player {i}", or
        "Winner: Tie (Players {i}, {j}, ...)" with the indices in increasing order, or
        "No winner: all players folded."."""
```

例如，3 位玩家共用牌堆 `3S TD 8H QC TS 4H 2D 6H 7C`。玩家 0 拿到两张牌后，如果没有对子就弃牌；玩家 1 从不弃牌；玩家 2 拿到两张牌后，如果没有同花听牌就弃牌。

```text
Player 0 is dealt 3S.
Player 1 is dealt TD.
Player 2 is dealt 8H.
Player 0 is dealt QC.
Player 1 is dealt TS.
Player 2 is dealt 4H.
Player 0 folds.
Player 1 is dealt 2D.
Player 2 is dealt 6H.
Winner: Player 2
```

玩家 0 的前两张牌（`3S`、`QC`）不是对子，所以玩家 0 弃牌，也不为他抽牌。于是玩家 1 的第三张牌是下一张还没发出的 `2D`，`6H` 发给了玩家 2。玩家 2 的前两张牌（`8H`、`4H`）花色相同，所以玩家 2 留在局中，最后凑成同花，赢了玩家 1 的一对 10；`7C` 一直没有发出。

## 参考解答

<details>
<summary>展开参考解答</summary>

先和面试官确认一点：点数全都相同时，确实不再比花色。上面的规则已经这样规定了，但有些纸牌游戏会给花色排大小，在写比较代码之前问一句，成本很低。然后把每手牌映射成一个可以直接比较的元组 `(type_priority, tie_break)`。同一牌型的所有手牌，`tie_break` 的形状都相同：三条是一元组，对子是二元组 `(对子点数, 单牌点数)`，高牌（以及从 Part 2 开始的同花）是三个点数排好序后组成的三元组。每手牌都归结为这样一个元组之后，`compare_hands` 和 `rank_players` 各只需要一行；Part 2 的同花和 Part 3 的摊牌也都复用这个元组，不需要新的比较逻辑。

### Part 1

```python
RANKS = "23456789TJQKA"  # the index of a rank is its value
TYPE_NAMES = ["High Card", "Pair", "Three of a Kind"]  # indexed by the priority inside a hand key


def _rank_value(card: str) -> int:
    return RANKS.index(card[0])


def _hand_key(cards: list[str]) -> tuple[int, tuple[int, ...]]:
    # we map a hand to (type priority, tie-break), the tie-break has one shape per type
    # so comparing two hands is comparing two tuples
    ranks = sorted((_rank_value(card) for card in cards), reverse=True)
    if ranks[0] == ranks[1] == ranks[2]:
        return (2, (ranks[0],))
    # warning: after a descending sort the pair is always adjacent, at [0]/[1] or at [1]/[2], never split
    if ranks[0] == ranks[1]:
        return (1, (ranks[0], ranks[2]))
    if ranks[1] == ranks[2]:
        return (1, (ranks[1], ranks[0]))
    return (0, tuple(ranks))


def hand_type(cards: list[str]) -> str:
    """cards has exactly 3 elements, each formatted <rank><suit>, e.g. "9H" or "TC". Returns one of
    "Three of a Kind", "Pair", "High Card"."""
    return TYPE_NAMES[_hand_key(cards)[0]]


def compare_hands(cards_a: list[str], cards_b: list[str]) -> int:
    """Compares two 3-card hands under the rules above. Returns 1 if cards_a ranks strictly above
    cards_b, -1 if strictly below, 0 if the two hands tie."""
    key_a, key_b = _hand_key(cards_a), _hand_key(cards_b)
    # warning: tuples compare lexicographically, so the priority always dominates the tie-break
    return 0 if key_a == key_b else (1 if key_a > key_b else -1)


def rank_players(hands: list[list[str]]) -> list[int]:
    """hands[i] is player i's three cards. Returns, in increasing order, the 0-indexed players whose hand
    does not rank below any other player's hand -- more than one index means those players tie for the
    win."""
    keys = [_hand_key(hand) for hand in hands]
    best = max(keys)
    return [i for i, key in enumerate(keys) if key == best]
```

在 Part 1 的例子上调用 `rank_players`，得到的正是 `[0, 1]`。

### Part 2

同花插在三条和对子之间，所以唯一要变的优先级是三条的，从 2 变成 3。同花自己的 `tie_break`，就是高牌已经在用的那个排好序的三元组。点数相关的规则都没变，所以新的 `_hand_key` 调用旧的那个，再修补它的结果，而不是把点数规则重写一遍。`hand_type`、`compare_hands` 和 `rank_players` 每次调用时都按名字查找 `TYPE_NAMES` 和 `_hand_key`，所以这三个函数不用改动，就能用上新规则。

```python
_ranks_only_key = _hand_key  # Part 1's key, suits ignored
TYPE_NAMES = ["High Card", "Pair", "Flush", "Three of a Kind"]  # flush slots in above pair


def _hand_key(cards: list[str]) -> tuple[int, tuple[int, ...]]:  # supersedes Part 1's version
    # we keep the rank rules of Part 1 and only patch the priority
    priority, tie_break = _ranks_only_key(cards)
    if priority == 2:  # warning: three of a kind is settled before the suits are looked at, so it is never a flush
        return (3, tie_break)
    if len({card[1] for card in cards}) == 1:
        return (2, tuple(sorted((_rank_value(card) for card in cards), reverse=True)))  # compared like High Card
    return (priority, tie_break)
```

现在在 Part 2 的例子上调用 `rank_players`，返回 `[0]`。

### Part 3

`PokerRound` 只维护一个不断累加的计数器 `calls_made`，用 `divmod` 从它同时算出当前是第几轮、该访问哪位玩家，而不用分别维护两个循环变量。`next_card` 是指向 `deck` 的唯一指针，只有真的发出一张牌时才向前移动。弃牌之所以“不花代价”，正是因为这一点：不管前一位玩家有没有弃牌，下一个拿牌的玩家拿到的总是下一张*还没发出*的牌。

```python
def never_fold(first_two: list[str]) -> bool:
    return False


def fold_unless_pair(first_two: list[str]) -> bool:
    return first_two[0][0] != first_two[1][0]


def fold_unless_flush_draw(first_two: list[str]) -> bool:
    return first_two[0][1] != first_two[1][1]


class PokerRound:
    def __init__(self, num_players: int, deck: list[str], strategies: list):
        """strategies[i] is player i's fold rule, one of the three functions above."""
        assert len(deck) >= 3 * num_players and len(set(deck)) == len(deck)
        self.num_players = num_players
        self.deck = deck
        self.strategies = strategies
        self.hands = [[] for _ in range(num_players)]
        self.folded = [False] * num_players
        self.next_card = 0  # warning: one running pointer into the deck, a fold never advances it
        self.calls_made = 0

    def is_over(self) -> bool:
        return self.calls_made >= 3 * self.num_players

    def deal_card(self) -> str:
        """Called only while is_over() is False. Advances the round by exactly one deal-or-fold and
        returns a line describing it: either "Player {i} is dealt {card}." or "Player {i} folds."."""
        # we read both the pass and the player off one counter
        pass_no, player = divmod(self.calls_made, self.num_players)  # warning: pass_no is 0, 1 or 2
        self.calls_made += 1
        if pass_no == 2 and self.strategies[player](self.hands[player]):
            self.folded[player] = True
            return f"Player {player} folds."
        card = self.deck[self.next_card]
        self.next_card += 1
        self.hands[player].append(card)
        return f"Player {player} is dealt {card}."

    def check_result(self) -> str:
        """Valid once is_over() is True. Returns "Winner: Player {i}", or
        "Winner: Tie (Players {i}, {j}, ...)" with the indices in increasing order, or
        "No winner: all players folded."."""
        active = [i for i in range(self.num_players) if not self.folded[i]]
        if not active:
            return "No winner: all players folded."
        if len(active) == 1:
            return f"Winner: Player {active[0]}"

        # the showdown reuses the hand key of Part 2
        keys = {i: _hand_key(self.hands[i]) for i in active}
        best = max(keys.values())
        winners = [i for i in active if keys[i] == best]
        if len(winners) == 1:
            return f"Winner: Player {winners[0]}"
        return "Winner: Tie (Players " + ", ".join(str(i) for i in winners) + ")"


def play_round(num_players: int, deck: list[str], strategies: list) -> list[str]:
    game = PokerRound(num_players, deck, strategies)
    log = []
    while not game.is_over():
        log.append(game.deal_card())
    log.append(game.check_result())
    return log
```

调用 `play_round(3, ["3S", "TD", "8H", "QC", "TS", "4H", "2D", "6H", "7C"], [fold_unless_pair, never_fold, fold_unless_flush_draw])`，得到的正是 Part 3 的例子。

### 追问

- 弃牌从不消耗 `deck` 里的牌，所以按最坏情况（`3 * num_players`，没有人弃牌）准备的 `deck` 总是够用。更短的牌堆则可能不够：如果最后弃牌的玩家太少，一局进行到中途牌就抽完了。
- 每个 Part 对每张牌只做 O(1) 的工作（一手牌正好三张），所以三个 Part 的总耗时都是 O(发出的总牌数)。
- 一手牌如果有五张，就需要更多种 `tie_break` 形状（两对、顺子、葫芦……），但思路不变：把每手牌映射成一个元组，第一个分量是牌型优先级，其余分量只在同一牌型内部比较。
- 针对一个已知的对手策略来选弃牌规则，是另一个更难的问题：要比较弃牌和继续下去的期望值，并对牌堆里剩下的未知牌取平均。上面的规则和代码都没有涉及这个问题。

<details>
<summary>验证代码（可运行）</summary>

```python
p0, p1, p2 = ["7H", "7D", "4C"], ["7S", "7C", "4D"], ["KD", "QS", "JC"]
assert [hand_type(p) for p in (p0, p1, p2)] == ["Pair", "Pair", "High Card"]
assert rank_players([p0, p1, p2]) == [0, 1]

p0, p1, p2 = ["9C", "7C", "3C"], ["JD", "JH", "8S"], ["AS", "QD", "6H"]
assert [hand_type(p) for p in (p0, p1, p2)] == ["Flush", "Pair", "High Card"]
assert rank_players([p0, p1, p2]) == [0]

deck3 = ["3S", "TD", "8H", "QC", "TS", "4H", "2D", "6H", "7C"]
strategies3 = [fold_unless_pair, never_fold, fold_unless_flush_draw]
expected3 = [
    "Player 0 is dealt 3S.", "Player 1 is dealt TD.", "Player 2 is dealt 8H.",
    "Player 0 is dealt QC.", "Player 1 is dealt TS.", "Player 2 is dealt 4H.",
    "Player 0 folds.", "Player 1 is dealt 2D.", "Player 2 is dealt 6H.",
    "Winner: Player 2",
]
assert play_round(3, deck3, strategies3) == expected3

# --- an independently coded reading of the rules: label by rank counts, tie-break spelled out per type,
#     and compare by walking the tie-break left to right. Shares no code with the solution above. ---
import itertools
import random
from collections import Counter
from functools import cmp_to_key

SUITS = "CDHS"
FULL_DECK = [r + s for r in RANKS for s in SUITS]
PART1_TYPES = ["High Card", "Pair", "Three of a Kind"]          # Part 1 order, weakest first
PART2_TYPES = ["High Card", "Pair", "Flush", "Three of a Kind"]  # Part 2 order, weakest first


def naive_label(cards, types):
    counts = Counter(c[0] for c in cards)
    if len(counts) == 1:
        return "Three of a Kind"
    if "Flush" in types and len({c[1] for c in cards}) == 1:
        return "Flush"
    return "Pair" if len(counts) == 2 else "High Card"


def naive_tie_break(cards, label):
    values = sorted((RANKS.index(c[0]) for c in cards), reverse=True)
    if label == "Three of a Kind":
        return (values[0],)
    if label == "Pair":
        pair_value = next(v for v, c in Counter(values).items() if c == 2)
        return (pair_value, next(v for v in values if v != pair_value))
    return tuple(values)                       # High Card and Flush: all three, high to low


def naive_compare(a, b, types=PART2_TYPES):
    la, lb = naive_label(a, types), naive_label(b, types)
    if la != lb:
        return 1 if types.index(la) > types.index(lb) else -1
    for x, y in zip(naive_tie_break(a, la), naive_tie_break(b, lb)):
        if x != y:
            return 1 if x > y else -1
    return 0


# every one of the C(52, 3) = 22,100 possible 3-card hands, not just a random sample
type_counts = Counter()
class_rep = {}
for combo in itertools.combinations(FULL_DECK, 3):
    cards = list(combo)
    label = naive_label(cards, PART2_TYPES)
    type_counts[label] += 1
    assert hand_type(cards) == label
    p1_label = naive_label(cards, PART1_TYPES)                   # Part 1: the same hand without suits
    assert PART1_TYPES[_ranks_only_key(cards)[0]] == p1_label
    assert _ranks_only_key(cards)[1] == naive_tie_break(cards, p1_label)
    class_rep.setdefault((PART2_TYPES.index(label), naive_tie_break(cards, label)), cards)
assert type_counts == Counter({"High Card": 17160, "Pair": 3744, "Flush": 1144, "Three of a Kind": 52})

# hands with repeated cards are not dealt from a real deck, but the rules still have to place them
assert hand_type(["9H", "9H", "9H"]) == "Three of a Kind"       # three of a kind wins over flush
assert hand_type(["9H", "9H", "4H"]) == "Flush"                 # a same-suited pair is a flush
assert compare_hands(["9H", "9H", "9H"], ["AH", "KH", "QH"]) == 1

# --- the hand order is a total order on the 741 distinct (type, tie-break) classes: sort one
#     representative per class with the naive comparison, then check compare_hands against position ---
reps = sorted(class_rep.values(), key=cmp_to_key(naive_compare))
assert len(reps) == 13 + 286 + 156 + 286                        # 3oak, flush, pair, high card
for i in range(len(reps) - 1):
    assert naive_compare(reps[i], reps[i + 1]) == -1             # no two classes compare equal
for i, a in enumerate(reps):
    assert compare_hands(a, a) == 0                              # reflexive
    for j, b in enumerate(reps):
        assert compare_hands(a, b) == (0 if i == j else (1 if i > j else -1))
# antisymmetry and transitivity follow: compare_hands is the sign of a difference of positions

# every hand ties with its own class representative, so ties are exactly equal (type, tie-break)
for combo in itertools.combinations(FULL_DECK, 3):
    cards = list(combo)
    label = naive_label(cards, PART2_TYPES)
    assert compare_hands(cards, class_rep[(PART2_TYPES.index(label), naive_tie_break(cards, label))]) == 0


def naive_rank_players(hands):
    best = max(range(len(hands)), key=cmp_to_key(lambda i, j: naive_compare(hands[i], hands[j])))
    return [i for i in range(len(hands)) if naive_compare(hands[i], hands[best]) == 0]


NARROW_DECK = [r + s for r in "789" for s in SUITS]    # 12 cards: a narrow pool makes ties common
rng = random.Random(7)
tie_seen = 0
for trial in range(20_000):
    pool = FULL_DECK if trial % 2 else NARROW_DECK
    n = rng.randint(2, len(pool) // 3)
    deck = rng.sample(pool, 3 * n)
    hands = [deck[3 * i:3 * i + 3] for i in range(n)]
    got = rank_players(hands)
    assert got == naive_rank_players(hands)
    if len(got) > 1:
        tie_seen += 1
assert tie_seen > 500

# --- Part 3: an independent re-simulation -- its own pointer walk, its own scoring, and its own
#     re-coding of every fold rule, so a bug inside never_fold / fold_unless_pair /
#     fold_unless_flush_draw would not also be baked into the check ---
def naive_should_fold(strategy_name, first_two):
    if strategy_name == "never":
        return False
    if strategy_name == "pair":
        return len({c[0] for c in first_two}) != 1      # ranks differ iff this set has 2 elements
    return len({c[1] for c in first_two}) != 1          # "flush"; suits differ iff this set has 2 elements


def naive_play_round(num_players, deck, strategy_names):
    hands = [[] for _ in range(num_players)]
    folded = [False] * num_players
    ptr = 0
    log = []
    for pass_no in range(3):
        for player in range(num_players):
            if pass_no == 2 and naive_should_fold(strategy_names[player], hands[player]):
                folded[player] = True
                log.append(f"Player {player} folds.")
                continue
            card = deck[ptr]
            ptr += 1
            hands[player].append(card)
            log.append(f"Player {player} is dealt {card}.")
    active = [i for i in range(num_players) if not folded[i]]
    if not active:
        log.append("No winner: all players folded.")
    elif len(active) == 1:
        log.append(f"Winner: Player {active[0]}")
    else:
        top = max(active, key=cmp_to_key(lambda i, j: naive_compare(hands[i], hands[j])))
        winners = [i for i in active if naive_compare(hands[i], hands[top]) == 0]
        if len(winners) == 1:
            log.append(f"Winner: Player {winners[0]}")
        else:
            log.append("Winner: Tie (Players " + ", ".join(str(i) for i in winners) + ")")
    return log, ptr


strategy_names3 = ["pair", "never", "flush"]
assert naive_play_round(3, deck3, strategy_names3)[0] == play_round(3, deck3, strategies3)

# the same narrow pool makes pairs, flush draws and stalemates common across 20,000 rounds
STRATEGY_BY_NAME = {"never": never_fold, "pair": fold_unless_pair, "flush": fold_unless_flush_draw}
rng = random.Random(11)
branch_counts = Counter()
for _ in range(20_000):
    n = rng.randint(2, 4)
    deck_t = rng.sample(NARROW_DECK, 3 * n)
    names_t = [rng.choice(list(STRATEGY_BY_NAME)) for _ in range(n)]
    strat_t = [STRATEGY_BY_NAME[name] for name in names_t]
    game = PokerRound(n, deck_t, strat_t)
    got = []
    while not game.is_over():
        got.append(game.deal_card())
    assert game.calls_made == 3 * n                     # exactly 3N deals-or-folds, then the round is over
    got.append(game.check_result())
    want, ptr = naive_play_round(n, deck_t, names_t)
    assert got == want
    folded_count = sum(1 for line in got if line.endswith("folds."))
    assert game.next_card == 3 * n - folded_count == ptr   # a fold consumes no card
    result_line = got[-1]
    if result_line.startswith("No winner"):
        branch_counts["stalemate"] += 1
    elif n - folded_count == 1:
        branch_counts["outright"] += 1
    elif "Tie" in result_line:
        branch_counts["tie"] += 1
    else:
        branch_counts["showdown"] += 1
    for pos, line in enumerate(got):
        if line.endswith("folds.") and any(x.startswith("Player") and "dealt" in x for x in got[pos + 1:]):
            branch_counts["deal_after_fold"] += 1
            break
assert all(branch_counts[b] > 0 for b in
           ("stalemate", "outright", "tie", "showdown", "deal_after_fold"))
```

</details>

</details>
