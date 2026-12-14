# 三张牌的牌型与弃牌

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE | simulation, sorting, rules-engine | 3 个部分 | 电话面 |
<!-- meta:end -->

## 题目

`N` 位玩家（`2 <= N <= 1e5`）每人各发到一手三张扑克牌，需要判定每手牌的牌型与大小，并报告获胜者（或并列获胜的一组玩家）。每张牌写成两个字符，先点数、后花色：点数从小到大依次为 `2 < 3 < 4 < 5 < 6 < 7 < 8 < 9 < T < J < Q < K < A`（`T` 表示 10），花色为 `C`、`D`、`H`、`S`。一手牌是恰好包含三张牌的列表，例如 `["9H", "TC", "9D"]`；全场总牌数不超过 `3e5` 张。

<details>
<summary>English Original</summary>

`N` players (`2 <= N <= 1e5`) are each dealt a three-card poker hand, and every hand must be ranked and
a winner (or a tied set of winners) reported. A card is written as two characters, a rank followed by a
suit: ranks are ordered `2 < 3 < 4 < 5 < 6 < 7 < 8 < 9 < T < J < Q < K < A` (`T` is ten) and suits are
`C`, `D`, `H`, `S`. A hand is a list of exactly three such cards, e.g. `["9H", "TC", "9D"]`; at most
`3e5` cards are in play in total.

</details>

### Part 1 —— 牌型与比较（暂不考虑花色）

不考虑花色时，每手牌属于下面三种牌型之一，按优先级从强到弱排列：

- **三条**（Three of a Kind）：三张牌点数相同。
- **对子**（Pair）：三张牌中恰好有两张点数相同。
- **高牌**（High Card）：三张牌点数各不相同。

牌型更强的手牌总是胜过牌型更弱的手牌，与具体点数无关。两手牌牌型*相同*时，按以下规则比较：

- **三条**：比较三张牌共同的点数。
- **对子**：先比较对子的点数；若相等，再比较剩余那张单牌（kicker）的点数。
- **高牌**：将每手牌的三个点数从大到小排序，依次比较——先比最大，再比次大，最后比最小。

如果上述所有比较项都相等，两手牌并列；花色永远不用于打破平局。

- `hand_type(cards)` 返回手牌 `cards` 的牌型：`"Three of a Kind"`、`"Pair"` 或 `"High Card"`。
- `compare_hands(cards_a, cards_b)` 按上述规则比较两手牌：`cards_a` 严格大于 `cards_b` 时返回 `1`，严格小于时返回 `-1`，并列时返回 `0`。
- `rank_players(hands)` 按从小到大返回所有获胜玩家的 0-indexed 编号（即手牌不小于任何其他玩家的玩家）；`hands[i]` 是玩家 `i` 的三张牌；返回多个编号表示并列获胜。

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

<details>
<summary>English Original</summary>

Ignoring suits, every hand is one of three types, in priority order from strongest to weakest:

- **Three of a Kind**: all three cards share the same rank.
- **Pair**: exactly two of the three cards share a rank.
- **High Card**: the three ranks are all different.

A hand of a stronger type always beats a hand of a weaker type, regardless of the actual ranks involved.
Between two hands of the *same* type, compare as follows:

- **Three of a Kind**: compare the shared rank.
- **Pair**: compare the pair's rank first; if that is equal, compare the remaining (unpaired) card's
  rank.
- **High Card**: sort each hand's three ranks from high to low and compare them in that order — highest
  first, then middle, then lowest.

If every comparison point above comes out equal, the two hands tie. Suit never breaks a tie.

Example: player 0 has `7H 7D 4C`, player 1 has `7S 7C 4D`, player 2 has `KD QS JC`.

```text
hand_type(player 0) = Pair       (a pair of 7s, kicker 4)
hand_type(player 1) = Pair       (a pair of 7s, kicker 4)
hand_type(player 2) = High Card  (K, Q, J)
rank_players(...)   = [0, 1]     # identical pairs, so players 0 and 1 tie for the win
```

</details>

### Part 2 —— 加入同花

现在需要考虑花色：三张牌花色相同的手牌是**同花**（Flush）。已经是三条的手牌永远不再算作同花。优先级顺序更新为：

三条 > 同花 > 对子 > 高牌。

两手同花的比较规则与高牌完全相同：将每手牌的三个点数从大到小排序后依次比较。

- `hand_type(cards)` 的输入与 Part 1 相同，现在对花色相同且不是三条的手牌返回 `"Flush"`。
- `compare_hands` 和 `rank_players` 沿用 Part 1 的签名，但按更新后的优先级顺序和上述同花比较规则判定大小。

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

<details>
<summary>English Original</summary>

Suits now matter: a **Flush** is a hand whose three cards all share the same suit. A hand that is
already Three of a Kind is never also called a Flush. The priority order becomes:

Three of a Kind > Flush > Pair > High Card.

Two flushes are compared exactly like High Card: sort each hand's three ranks high to low and compare in
that order.

`compare_hands` and `rank_players` keep the signatures from Part 1; they now follow the updated priority
order and the flush tie-break rule above.

Example: player 0 has `9C 7C 3C`, player 1 has `JD JH 8S`, player 2 has `AS QD 6H`.

```text
hand_type(player 0) = Flush      (9, 7, 3, all clubs)
hand_type(player 1) = Pair       (a pair of Js, kicker 8)
hand_type(player 2) = High Card  (A, Q, 6)
rank_players(...)   = [0]        # the flush beats the pair despite its lower top card
```

</details>

### Part 3 —— 弃牌

现在所有玩家从同一个牌堆 `deck` 中领牌。`deck` 是一个至少包含 `3 * N` 张互不相同牌的列表，元素排列顺序就是抽牌顺序。发牌分三轮进行，每轮按 `0, 1, ..., N-1` 的顺序依次访问每位玩家一次：

- **第 1、2 轮**：始终从 `deck` 剩余部分的最前端抽出一张牌发给该玩家。
- **第 3 轮**：先调用该玩家的*弃牌规则*（fold rule）。弃牌规则是一个函数，仅依据该玩家自己前两张牌（按发牌顺序）作出判断，不依赖其他任何信息（包括其他玩家的牌或决定）。若规则判定弃牌，则将该玩家标记为*已弃牌*（folded）且不再发第三张牌；此时不消耗 `deck` 中的牌，因此后续下一位领牌的玩家拿到的仍然是下一张尚未发出的牌。否则，照常为该玩家发出第三张牌。

一局总共恰好有 `3 * N` 次“发牌或弃牌”操作，每轮 `N` 次。第 3 轮访问完所有玩家后，本局结束（此后 `is_over()` 返回 `True`），按以下规则结算结果：

- 如果所有玩家都已弃牌，则本局没有获胜者。
- 如果恰好只有一位玩家未弃牌，则该玩家直接获胜。
- 否则，使用 Part 2 的规则（含同花）比较所有未弃牌玩家的手牌；若出现平局，处理规则与 Part 1、Part 2 相同。

三种弃牌规则如下：

- **从不弃牌**（`never_fold`）。
- **前两张牌不是对子就弃牌**（`fold_unless_pair`，点数相同才算对子）。
- **前两张牌不是同花听牌（flush draw）就弃牌**（`fold_unless_flush_draw`，花色相同才算同花听牌）。

每种规则返回 `True` 表示玩家弃牌，返回 `False` 表示继续留在局中。

`PokerRound(num_players, deck, strategies)` 创建一局牌，`strategies[i]` 为玩家 `i` 的弃牌规则（上述三个函数之一）。

- `deal_card()` 仅在 `is_over()` 为 `False` 时调用。每次调用使牌局精确前进一步（一次发牌或弃牌），并返回描述该步的一行文本：`"Player {i} is dealt {card}."` 或 `"Player {i} folds."`。
- `check_result()` 在 `is_over()` 为 `True` 后有效，返回 `"Winner: Player {i}"`、`"Winner: Tie (Players {i}, {j}, ...)"`（编号从小到大排列）或 `"No winner: all players folded."`。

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

玩家 0 的前两张牌（`3S`、`QC`）不是对子，因此玩家 0 弃牌且不消耗牌堆。于是玩家 1 的第三张牌拿到了下一张未发出的 `2D`，`6H` 则发给了玩家 2。玩家 2 的前两张牌（`8H`、`4H`）花色相同，因此留在局中并最终凑成同花，击败了玩家 1 的一对 10；`7C` 自始至终未被发出。

<details>
<summary>English Original</summary>

Now the players are dealt from a shared `deck`: a list of at least `3 * N` distinct cards, in the exact
order they will be drawn. Dealing proceeds in three passes; each pass visits players
`0, 1, ..., N-1` in that order, once each:

- **Passes 1 and 2** always deal that player their next card, drawn from the front of the remaining
  `deck`.
- **Pass 3** first asks that player's *fold rule* — a function of that player's own first two cards, in
  the order they were dealt, and nothing else (not any other player's cards or decisions). If the rule
  says fold, the player is marked *folded* and receives no third card; no `deck` card is consumed for
  them, so whichever later player draws next still gets the next undrawn card. Otherwise, the player is
  dealt a third card as usual.

There are exactly `3 * N` deals-or-folds in total, `N` per pass. Once pass 3 has visited every player
the round is over (from then on `is_over()` is `True`), and the result is decided:

- If every player folded, there is no winner.
- If exactly one player never folded, that player wins outright.
- Otherwise, compare the hands of every player who never folded using the Part 2 rules (Flush included);
  ties among them follow the same rule as in Parts 1 and 2.

Three fold rules:

- **Never fold.**
- **Fold unless the first two cards are a pair** (same rank).
- **Fold unless the first two cards are a flush draw** (same suit).

Each rule returns `True` if the player should fold and `False` if they should stay in.

Example: 3 players share the deck `3S TD 8H QC TS 4H 2D 6H 7C`; player 0 folds unless holding a pair
after two cards, player 1 never folds, player 2 folds unless holding a flush draw after two cards.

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

Player 0's first two cards (`3S`, `QC`) are not a pair, so player 0 folds and no card is drawn for them:
player 1's third card is `2D`, the next undrawn card, and `6H` goes to player 2. Player 2's first two
(`8H`, `4H`) share a suit, so player 2 stays in and ends with a flush, which beats player 1's pair of
tens; `7C` is never dealt.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

写比较代码之前，值得先向面试官确认一点：点数完全相同时确实不比花色。虽然题目规则已经明确这一点，但部分纸牌游戏会给花色排大小，提前确认的成本很低。

核心思路是将每手牌映射为一个可直接按字典序比较的元组 `(type_priority, tie_break)`，其中同一牌型的 `tie_break` 具有统一形状：

- **三条**：一元组 `(共享点数,)`；
- **对子**：二元组 `(对子点数, 单牌点数)`；
- **高牌**（以及从 Part 2 开始的**同花**）：三个点数降序排列组成的三元组。

一旦每手牌都规约成这样的元组，`compare_hands` 和 `rank_players` 都只需一两行代码；Part 2 加入同花与 Part 3 摊牌结算也都可以直接复用该元组，无需新增比较逻辑。

<details>
<summary>English Original</summary>

Confirm with the interviewer that suit never breaks a tie once ranks match — the rules above already say
so, but some card games do rank suits, and it is cheap to ask before writing any comparison code. Then
map every hand to a single comparable tuple `(type_priority, tie_break)`, where `tie_break` has the same
shape for every hand of a given type: a 1-tuple for Three of a Kind, a 2-tuple `(pair_rank, kicker)` for
Pair, a 3-tuple of sorted ranks for High Card (and, from Part 2 on, for Flush). Once every hand reduces to
one such tuple, `compare_hands` and `rank_players` are one line each, and Part 2's flush and Part 3's
showdown reuse that same tuple with no new comparison logic.

</details>

### Part 1

```py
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

在 Part 1 的示例上调用 `rank_players`，得到的正是 `[0, 1]`。

<details>
<summary>English Original</summary>

Calling `rank_players` on the Part 1 example reproduces `[0, 1]`.

</details>

### Part 2

同花插入三条与对子之间，因此三条的优先级从 2 升至 3，同花占优先级 2 并沿用高牌的降序三元组作为 `tie_break`。我们直接就地更新 `TYPE_NAMES` 与 `_hand_key`——先判三条再判同花，确保花色相同的三条永远不会被判成同花——而 `hand_type`、`compare_hands` 与 `rank_players` 保持不变。下面是完整可运行的 Part 2 实现。

```python
RANKS = "23456789TJQKA"  # the index of a rank is its value
TYPE_NAMES = ["High Card", "Pair", "Flush", "Three of a Kind"]  # flush slots in above pair


def _rank_value(card: str) -> int:
    return RANKS.index(card[0])


def _hand_key(cards: list[str]) -> tuple[int, tuple[int, ...]]:
    # we map a hand to (type priority, tie-break), the tie-break has one shape per type
    # so comparing two hands is comparing two tuples
    ranks = sorted((_rank_value(card) for card in cards), reverse=True)
    if ranks[0] == ranks[1] == ranks[2]:
        # warning: three of a kind is settled before suits are checked, so it is never a flush
        return (3, (ranks[0],))
    if len({card[1] for card in cards}) == 1:
        return (2, tuple(ranks))  # compared like High Card
    # warning: after a descending sort the pair is always adjacent, at [0]/[1] or at [1]/[2], never split
    if ranks[0] == ranks[1]:
        return (1, (ranks[0], ranks[2]))
    if ranks[1] == ranks[2]:
        return (1, (ranks[1], ranks[0]))
    return (0, tuple(ranks))


def hand_type(cards: list[str]) -> str:
    """cards has exactly 3 elements, each formatted <rank><suit>, e.g. "9H" or "TC". Returns one of
    "Three of a Kind", "Flush", "Pair", "High Card"."""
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

现在在 Part 2 的示例上调用 `rank_players`，返回 `[0]`。

<details>
<summary>English Original</summary>

Flush slots between Three of a Kind and Pair, so Three of a Kind moves from priority 2 to 3 and Flush
takes priority 2 with the same 3-tuple of descending ranks used for High Card. We evolve `TYPE_NAMES` and
`_hand_key` in place — checking Three of a Kind before Flush so a same-suited Three of a Kind is never
called a Flush — while `hand_type`, `compare_hands`, and `rank_players` stay unchanged. Below is the
complete, runnable Part 2 implementation.

Calling `rank_players` on the Part 2 example now returns `[0]`.

</details>

### Part 3

`PokerRound` 只维护一个递增计数器 `calls_made`，通过 `divmod` 同时算出当前轮次与待访问的玩家编号，而不必分别维护两层循环变量。指向 `deck` 的单一指针 `next_card` 仅在实际发牌时递增，这正是弃牌不消耗牌堆的关键——无论前一位玩家是否弃牌，下一位领牌的玩家拿到的始终是下一张*尚未发出*的牌。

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

调用 `play_round(3, ["3S", "TD", "8H", "QC", "TS", "4H", "2D", "6H", "7C"], [fold_unless_pair, never_fold, fold_unless_flush_draw])`，即可复现 Part 3 的示例输出。

<details>
<summary>English Original</summary>

`PokerRound` keeps one running counter, `calls_made`, and reads off both the pass number and the player
to visit from it with `divmod`, instead of tracking two separate loop variables. A single `next_card`
pointer into `deck` is advanced only when a card is actually dealt, which is exactly what makes a fold
"free" — the next player to draw always gets the next *undrawn* card, whether or not the player before
them folded.

Calling `play_round(3, ["3S", "TD", "8H", "QC", "TS", "4H", "2D", "6H", "7C"], [fold_unless_pair, never_fold, fold_unless_flush_draw])` reproduces the Part 3 example.

</details>

### 追问

- **牌堆容量下界**：弃牌从不消耗 `deck` 中的牌，因此按最坏情况（`3 * num_players`，即无人弃牌）准备的 `deck` 始终够用；若牌堆更短，当弃牌人数过少时，发牌到中途就会耗尽牌堆。
- **时间复杂度**：每个 Part 对每张牌仅执行 $O(1)$ 工作（每手牌固定三张），因此三个 Part 的总时间复杂度均为 $O(\text{发出的总牌数})$。
- **扩展到五张牌**：五张手牌需要更多种 `tie_break` 形状（两对、顺子、葫芦等），但核心架构不变——把每手牌映射为 `(type_priority, tie_break)` 元组，让第一维决定牌型优先级，其余维仅在同一牌型内部比较。
- **最优弃牌策略（博弈论）**：针对已知对手策略选择最优弃牌规则属于另一类更难的问题，需要基于牌堆剩余未知牌的分布，比较弃牌与继续跟进的期望收益；上述规则与代码并未涵盖这一方向。

<details>
<summary>English Original</summary>

- Folding never consumes a `deck` card, so a `deck` sized for the worst case (`3 * num_players`, nobody
  folds) is always enough; a shorter one could run out mid-round if too few players end up folding.
- Every part does O(1) work per card (a hand has exactly three of them), so all three parts run in
  O(total cards dealt).
- A five-card hand needs more tie-break shapes (two pair, straight, full house, ...), but the same idea
  carries over: map every hand to a tuple whose first coordinate is the type priority and whose
  remainder is only ever compared within that type.
- Choosing a fold rule to beat a known opponent strategy is a different, harder question — the expected
  value of folding versus continuing, averaged over the unseen cards left in the deck — and is not
  covered by the rules or the code above.

</details>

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
    assert _hand_key(cards) == (PART2_TYPES.index(label), naive_tie_break(cards, label))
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
