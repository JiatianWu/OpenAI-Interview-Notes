# 五张牌扑克：发牌、比牌与日志

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 困难 | SWE | simulation, sorting, hash-table, logging | 4 个部分 | 电话面 |
<!-- meta:end -->

## 题目

一张*牌*（card）是由两个字符组成的字符串：先是*点数*（rank），后是*花色*（suit）。点数从小到大依次是 `2`、`3`、...、`9`、`T`、`J`、`Q`、`K`、`A`，对应的值是 2 到 14（`T` 为 10，`J` 为 11，`Q` 为 12，`K` 为 13，`A` 为 14）；花色是 `C`、`D`、`H`、`S`。*牌堆*（deck）是由互不相同的牌组成的列表，从前端开始发：`deck[0]` 是发出的第一张牌。*一手牌*（hand）是五张互不相同的牌。每位玩家用一个只含 ASCII 字母和数字的非空字符串标识；列表 `players` 由互不相同的标识组成，它的顺序就是*座位顺序*（seat order）。

每手牌恰好属于一种*牌型*（category）。下表按从强到弱列出所有牌型，以及它们的编号（即 Part 1 中 `CATEGORIES` 的下标）和*决胜点数*（deciding ranks）。决胜点数是比较两手同牌型的牌时要比的那几个点数值，按表中顺序依次比较。

| 编号 | 牌型 | 五张牌的构成 | 决胜点数 |
| --- | --- | --- | --- |
| 8 | 同花顺（straight flush） | 五个连续的点数，花色全部相同 | 最高点数 |
| 7 | 四条（four of a kind） | 四张同一点数，另一张是别的点数 | 四张的点数，然后是第五张 |
| 6 | 葫芦（full house） | 三张同一点数，另两张是另一个点数 | 三张的点数，然后是两张的点数 |
| 5 | 同花（flush） | 花色全部相同，点数不连续 | 五个点数，从大到小 |
| 4 | 顺子（straight） | 五个连续的点数，花色不全相同 | 最高点数 |
| 3 | 三条（three of a kind） | 三张同一点数；另两张的点数与它不同，彼此也不同 | 三张的点数，然后是另两张，从大到小 |
| 2 | 两对（two pair） | 两张同一点数，两张是第二个点数，一张是第三个点数 | 较大的对子，较小的对子，第五张 |
| 1 | 一对（one pair） | 两张同一点数；另三张的点数与它不同，彼此也不同 | 对子的点数，然后是另三张，从大到小 |
| 0 | 高牌（high card） | 五个不同的点数，且不属于以上任何牌型 | 五个点数，从大到小 |

五个点数的值为 `v, v+1, v+2, v+3, v+4` 时，称它们*连续*（consecutive），此时 `v+4` 是*最高点数*（top rank）。另外，把 A 当作 1 时，`A 2 3 4 5` 也算连续：这是最小的顺子，最高点数为 5。除此之外不能首尾相接，`Q K A 2 3` 不算连续。牌型高的一手牌胜过任何牌型低的一手牌。两手牌牌型相同时，逐个位置比较决胜点数，第一个不同的位置决定胜负；所有位置都相同时，两手牌*打平*（tie）。花色永远不用来打破平局。

<details>
<summary>English Original</summary>

A *card* is a string of two characters, a *rank* followed by a *suit*. The ranks from low to high are `2`, `3`, ...,
`9`, `T`, `J`, `Q`, `K`, `A`, with values 2 to 14 (`T` is 10, `J` 11, `Q` 12, `K` 13, `A` 14), and the suits are `C`,
`D`, `H`, `S`. A *deck* is a list of distinct cards, dealt from the front: `deck[0]` is the first card dealt. A *hand*
is five distinct cards. A player is identified by a non-empty string of ASCII letters and digits, and a list `players`
of distinct ids gives the *seat order*.

Every hand belongs to exactly one *category*. The table lists the categories from strongest to weakest, with their
number (the index into `CATEGORIES` of Part 1) and their *deciding ranks*: the rank values that settle a comparison
between two hands of that category, in the order they are compared.

| number | category | the five cards | deciding ranks |
| --- | --- | --- | --- |
| 8 | straight flush | five consecutive ranks, all of one suit | the top rank |
| 7 | four of a kind | four of one rank, one other | the rank of the four, then the fifth card |
| 6 | full house | three of one rank, two of another | the rank of the three, then the rank of the two |
| 5 | flush | all of one suit, ranks not consecutive | the five ranks, high to low |
| 4 | straight | five consecutive ranks, not all of one suit | the top rank |
| 3 | three of a kind | three of one rank; the other two differ from it and from each other | that rank, then the other two high to low |
| 2 | two pair | two of one rank, two of a second, one of a third | the higher pair, the lower pair, the fifth card |
| 1 | one pair | two of one rank; the other three differ from it and from each other | that rank, then the other three high to low |
| 0 | high card | five different ranks, none of the above | the five ranks, high to low |

Five ranks are *consecutive* when their values are `v, v+1, v+2, v+3, v+4`, and then `v+4` is the *top rank*. In
addition, `A 2 3 4 5` is consecutive with the ace counted as 1: it is the lowest straight, and its top rank is 5.
Nothing else wraps around: `Q K A 2 3` is not consecutive. A hand of a higher category beats every hand of a lower
category. Two hands of the same category compare their deciding ranks position by position, and the first position
where they differ decides; if no position differs, the hands *tie*. Suits never break a tie.

</details>

### Part 1 —— 评估一手牌

`hand_key(hand)` 返回表中的二元组 `(number, deciding ranks)`：第一项是牌型编号，第二项是由决胜点数的值组成的元组。Python 按位置逐个比较元组，所以手牌 `a` 胜过手牌 `b` 当且仅当 `hand_key(a) > hand_key(b)`，两手牌打平当且仅当两个键相等。`hand` 不是由五张互不相同的合法牌组成的列表时，抛出 `ValueError`。`CATEGORIES[number]` 是编号为 `number` 的牌型的名称，Part 3 会把这些名称写进日志。

```py
CATEGORIES = ("high_card", "one_pair", "two_pair", "three_of_a_kind", "straight",
              "flush", "full_house", "four_of_a_kind", "straight_flush")

def hand_key(hand: list[str]) -> tuple[int, tuple[int, ...]]:
    """(number, deciding ranks) of a hand: number indexes CATEGORIES, the ranks are values from 2 to 14
    in the order they are compared. Raises ValueError unless hand is five distinct valid cards."""
```

示例：

```text
hand_key(["7H", "KS", "7D", "KC", "7S"])   # (6, (7, 13))             葫芦：三张 7 带一对 K
hand_key(["4C", "QD", "4S", "9H", "QH"])   # (2, (12, 4, 9))          两对：一对 Q 和一对 4，第五张是 9
hand_key(["3D", "AH", "5C", "2S", "4D"])   # (4, (5,))                顺子，A 当作 1
hand_key(["6S", "3S", "5S", "2S", "4S"])   # (8, (6,))                同花顺，最高点数为 6
hand_key(["9C", "KC", "2C", "JC", "5C"])   # (5, (13, 11, 9, 5, 2))   同花
hand_key(["QS", "KH", "AD", "2C", "3S"])   # (0, (14, 13, 12, 3, 2))  高牌，不能首尾相接
hand_key(["7H", "7H", "2C", "3D", "4S"])   # ValueError：同一张牌出现了两次
```

<details>
<summary>English Original</summary>

`hand_key(hand)` returns the pair `(number, deciding ranks)` of the table, with the deciding ranks as a tuple of
values. Python compares tuples position by position, so `hand_key(a) > hand_key(b)` exactly when hand `a` beats hand
`b`, and the two keys are equal exactly when the hands tie. `hand_key` raises `ValueError` if `hand` is not a list of
five distinct valid cards. `CATEGORIES[number]` is the name of a category; Part 3 writes these names into a log.

Example:

```text
hand_key(["7H", "KS", "7D", "KC", "7S"])   # (6, (7, 13))             full house, sevens over kings
hand_key(["4C", "QD", "4S", "9H", "QH"])   # (2, (12, 4, 9))          two pair, queens and fours, then the 9
hand_key(["3D", "AH", "5C", "2S", "4D"])   # (4, (5,))                straight, the ace counts as 1
hand_key(["6S", "3S", "5S", "2S", "4S"])   # (8, (6,))                straight flush, six high
hand_key(["9C", "KC", "2C", "JC", "5C"])   # (5, (13, 11, 9, 5, 2))   flush
hand_key(["QS", "KH", "AD", "2C", "3S"])   # (0, (14, 13, 12, 3, 2))  high card, nothing wraps around
hand_key(["7H", "7H", "2C", "3D", "4S"])   # ValueError: the same card twice
```

</details>

### Part 2 —— 发牌并找出赢家

`deal(players, deck)` 给每位玩家发五张牌。牌从 `deck` 前端一次发出一张：第一张给 `players[0]`，下一张给 `players[1]`，依此类推；发完最后一个座位后回到 `players[0]`，直到每位玩家都有五张牌。也就是说，记 `n = len(players)`，对每个 `i < 5n`，`deck[i]` 发给 `players[i % n]`，其后的牌不发出。`deal` 返回一个字典，把每位玩家映射到他按收到顺序排列的五张牌，字典里的玩家按座位顺序排列。以下情况抛出 `ValueError`：

- 玩家少于两人；
- 某个标识重复，或者不是只含 ASCII 字母和数字的非空字符串；
- `deck` 里有不合法的牌或重复的牌，无论这张牌是否会被发出；
- `deck` 少于 `5n` 张。

`winners(hands)` 返回 `hands` 中手牌不被任何其他手牌胜过的所有玩家，顺序与 `hands` 相同（即座位顺序）。返回多名玩家表示他们打平。`hands` 为空时返回 `[]`。

```py
def deal(players: list[str], deck: list[str]) -> dict[str, list[str]]:
    """Deals five cards to each player, one card at a time in seat order, from the front of deck.
    Returns {player: five cards in the order received}, players in seat order. Raises ValueError for
    fewer than two players, a repeated or malformed player id, an invalid or repeated card in deck,
    or fewer than 5 * len(players) cards."""

def winners(hands: dict[str, list[str]]) -> list[str]:
    """The players whose hand no other hand beats, in the order of hands (seat order)."""
```

示例：

```text
players = ["north", "east", "south"]
deck    = ["9C", "9D", "AS", "TD", "TH", "4H", "JH", "JS", "AD", "QS", "QC", "4C", "KC", "KD", "KS", "2H"]

deal(players, deck)            # north：9C TD JH QS KC   顺子，最高点数为 K       (4, (13,))
                               # east： 9D TH JS QC KD   顺子，最高点数为 K       (4, (13,))
                               # south：AS 4H AD 4C KS   两对，一对 A 和一对 4    (2, (14, 4, 13))
                               # 2H 不发出
winners(deal(players, deck))   # ["north", "east"]：相同的顺子打平；按座位顺序，而不是按字母顺序
```

<details>
<summary>English Original</summary>

`deal(players, deck)` gives every player five cards. Cards leave the front of `deck` one at a time: the first to
`players[0]`, the next to `players[1]`, and so on, back to `players[0]` after the last seat, until every player holds
five. So with `n = len(players)`, card `deck[i]` goes to `players[i % n]` for every `i < 5n`, and the cards after
those are not dealt. `deal` returns a dict from each player to their five cards in the order received, with the
players in seat order. It raises `ValueError` if there are fewer than two players, if an id is repeated or is not a
non-empty string of ASCII letters and digits, if `deck` holds an invalid or a repeated card (dealt or not), or if it
has fewer than `5n` cards.

`winners(hands)` returns every player whose hand no other hand in `hands` beats, in the order of `hands` (seat order);
more than one player means a tie. An empty `hands` gives `[]`.

Example:

```text
players = ["north", "east", "south"]
deck    = ["9C", "9D", "AS", "TD", "TH", "4H", "JH", "JS", "AD", "QS", "QC", "4C", "KC", "KD", "KS", "2H"]

deal(players, deck)            # north: 9C TD JH QS KC   straight, king high        (4, (13,))
                               # east:  9D TH JS QC KD   straight, king high        (4, (13,))
                               # south: AS 4H AD 4C KS   two pair, aces and fours   (2, (14, 4, 13))
                               # 2H is not dealt
winners(deal(players, deck))   # ["north", "east"]: equal straights tie; seat order, not alphabetical
```

</details>

### Part 3 —— 事件日志

`play(players, deck)` 按 Part 2 的方式发牌，并返回这局牌的*事件日志*（event log）：每个事件一行，按事件发生的顺序排列。

- 每发一张牌，记一个 `deal` 事件，顺序与发牌顺序相同。
- 最后一张牌发出后，按座位顺序为每位玩家记一个 `show` 事件。它依次给出这位玩家按收到顺序排列的五张牌、牌型名称（`CATEGORIES[number]`）和决胜点数；决胜点数写成点数字符（`2` 到 `9`、`T`、`J`、`Q`、`K`、`A`）。
- 最后记一个 `result` 事件，按座位顺序列出 Part 2 定义的赢家。

每行以事件的*序号*（sequence number，第一行为 1）和事件类型开头，后面按下面给出的顺序跟着若干 `key=value` 字段。一行中的各部分用单个空格分隔，列表中的各项用逗号分隔：

```text
<seq> deal player=<player> card=<card>
<seq> show player=<player> hand=<card>,<card>,<card>,<card>,<card> category=<name> ranks=<rank>,...
<seq> result winners=<player>,...
```

`play` 抛出 `ValueError` 的条件与 `deal` 相同。

```py
def play(players: list[str], deck: list[str]) -> list[str]:
    """The event log of one five-card deal: 5 * len(players) deal lines, one show line per player in seat
    order, one result line. Raises ValueError like deal."""
```

示例：Part 2 那局牌的日志如下。

```text
1 deal player=north card=9C
2 deal player=east card=9D
3 deal player=south card=AS
4 deal player=north card=TD
5 deal player=east card=TH
6 deal player=south card=4H
7 deal player=north card=JH
8 deal player=east card=JS
9 deal player=south card=AD
10 deal player=north card=QS
11 deal player=east card=QC
12 deal player=south card=4C
13 deal player=north card=KC
14 deal player=east card=KD
15 deal player=south card=KS
16 show player=north hand=9C,TD,JH,QS,KC category=straight ranks=K
17 show player=east hand=9D,TH,JS,QC,KD category=straight ranks=K
18 show player=south hand=AS,4H,AD,4C,KS category=two_pair ranks=A,4,K
19 result winners=north,east
```

<details>
<summary>English Original</summary>

`play(players, deck)` deals as in Part 2 and returns the *event log* of the game: one line per event, in the order the
events happen.

- One `deal` event per card, in the order the cards are dealt.
- After the last card, one `show` event per player in seat order, giving the player's five cards in the order
  received, the name of the category (`CATEGORIES[number]`) and the deciding ranks written as rank characters
  (`2` to `9`, `T`, `J`, `Q`, `K`, `A`).
- Last, one `result` event with the winners of Part 2, in seat order.

A line starts with the event's *sequence number* (1 for the first line) and its type, followed by `key=value` fields
in the order shown below. The parts of a line are separated by single spaces, and the items of a list by commas:

```text
<seq> deal player=<player> card=<card>
<seq> show player=<player> hand=<card>,<card>,<card>,<card>,<card> category=<name> ranks=<rank>,...
<seq> result winners=<player>,...
```

`play` raises `ValueError` under the same conditions as `deal`.

Example, the log of the Part 2 game:

```text
1 deal player=north card=9C
2 deal player=east card=9D
3 deal player=south card=AS
4 deal player=north card=TD
5 deal player=east card=TH
6 deal player=south card=4H
7 deal player=north card=JH
8 deal player=east card=JS
9 deal player=south card=AD
10 deal player=north card=QS
11 deal player=east card=QC
12 deal player=south card=4C
13 deal player=north card=KC
14 deal player=east card=KD
15 deal player=south card=KS
16 show player=north hand=9C,TD,JH,QS,KC category=straight ranks=K
17 show player=east hand=9D,TH,JS,QC,KD category=straight ranks=K
18 show player=south hand=AS,4H,AD,4C,KS category=two_pair ranks=A,4,K
19 result winners=north,east
```

</details>

### Part 4 —— 七选五

现在每位玩家拿到两张只属于自己的*底牌*（hole cards），另有五张所有玩家共用的*公共牌*（community cards）。牌仍然从 `deck` 前端发出：先按座位顺序给每位玩家发一张，再按座位顺序给每位玩家发第二张，接下来的五张是公共牌。记 `n = len(players)`，公共牌就是 `deck[2n:2n+5]`。一位玩家的手牌，是从他的七张牌（两张底牌和五张公共牌）中能组成的最好的五张牌，也就是 `hand_key` 最大的五张牌子集。之后手牌的比较和打平规则与前面相同；没有选进这五张的两张牌不起任何作用。

`best_key(cards)` 返回 `cards` 的所有五张牌子集中最大的 `hand_key`。`cards` 必须是 5 到 7 张互不相同的合法牌，否则抛出 `ValueError`。`play_holdem(players, deck)` 返回这种玩法下一局牌的事件日志，格式与 Part 3 相同，只有两处变化：

- `deal` 事件只记录底牌，之后每张公共牌记一个 `board` 事件；
- `show` 事件给出玩家的两张底牌，然后是他最好那手牌的牌型和决胜点数。

```text
<seq> board card=<card>
<seq> show player=<player> hole=<card>,<card> category=<name> ranks=<rank>,...
```

`play_holdem` 抛出 `ValueError` 的条件与 `deal` 相同，只是需要的牌数从 `5n` 张变成 `2n + 5` 张。

```py
def best_key(cards: list[str]) -> tuple[int, tuple[int, ...]]:
    """The largest hand_key over the five-card subsets of cards, which are 5 to 7 distinct valid cards.
    Raises ValueError otherwise."""

def play_holdem(players: list[str], deck: list[str]) -> list[str]:
    """The event log of one game with two hole cards per player and five community cards: 2 * len(players)
    deal lines, five board lines, one show line per player in seat order, one result line.
    Raises ValueError like deal, needing 2 * len(players) + 5 cards."""
```

示例：`play_holdem(["north", "east", "south"], ["AD", "AC", "QC", "3C", "QD", "JH", "KS", "KH", "7D", "7C", "2S"])` 返回

```text
1 deal player=north card=AD
2 deal player=east card=AC
3 deal player=south card=QC
4 deal player=north card=3C
5 deal player=east card=QD
6 deal player=south card=JH
7 board card=KS
8 board card=KH
9 board card=7D
10 board card=7C
11 board card=2S
12 show player=north hole=AD,3C category=two_pair ranks=K,7,A
13 show player=east hole=AC,QD category=two_pair ranks=K,7,A
14 show player=south hole=QC,JH category=two_pair ranks=K,7,Q
15 result winners=north,east
```

三位玩家都用上公共牌里的一对 K 和一对 7。north 和 east 都把自己的 A 作为第五张牌，因此打平：east 的 Q 只能当第六张牌，不起作用。south 能选的最好的第五张牌是 Q。

<details>
<summary>English Original</summary>

Now each player receives two private *hole cards*, and five *community cards* are shared by all players. Cards leave
the front of `deck` as before: one to each player in seat order, then a second one to each player in seat order, and
the next five are the community cards, so with `n = len(players)` they are `deck[2n:2n+5]`. A player's hand is the best
five-card hand among their seven cards (two hole cards and five community cards): a five-card subset with the largest
`hand_key`. Hands then compare and tie as before; the two cards outside the chosen five never matter.

`best_key(cards)` returns the largest `hand_key` among the five-card subsets of `cards`, which must be 5 to 7 distinct
valid cards (`ValueError` otherwise). `play_holdem(players, deck)` returns the event log of such a game in the Part 3
format, with two changes: the `deal` events cover the hole cards and are followed by one `board` event per community
card, and a `show` event gives the player's two hole cards, then the category and the deciding ranks of the best hand:

```text
<seq> board card=<card>
<seq> show player=<player> hole=<card>,<card> category=<name> ranks=<rank>,...
```

`play_holdem` raises `ValueError` under the conditions of `deal`, with `2n + 5` cards needed instead of `5n`.

Example: `play_holdem(["north", "east", "south"], ["AD", "AC", "QC", "3C", "QD", "JH", "KS", "KH", "7D", "7C", "2S"])`
returns

```text
1 deal player=north card=AD
2 deal player=east card=AC
3 deal player=south card=QC
4 deal player=north card=3C
5 deal player=east card=QD
6 deal player=south card=JH
7 board card=KS
8 board card=KH
9 board card=7D
10 board card=7C
11 board card=2S
12 show player=north hole=AD,3C category=two_pair ranks=K,7,A
13 show player=east hole=AC,QD category=two_pair ranks=K,7,A
14 show player=south hole=QC,JH category=two_pair ranks=K,7,Q
15 result winners=north,east
```

All three players take kings and sevens from the community cards. North and east add their ace as the fifth card and
tie, since east's queen could only be a sixth card; south's best fifth card is the queen.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点。第一，`A 2 3 4 5` 算最小的顺子，除此之外不能首尾相接。第二，打平的玩家共同获胜，所以答案是赢家列表，花色永远不用来选出唯一的赢家。发牌顺序也要确认：每一轮给每个座位发一张，而不是给每位玩家连续发五张。

<details>
<summary>English Original</summary>

Worth confirming before coding: that `A 2 3 4 5` counts as the lowest straight and nothing else wraps around, and that
a tie is shared, so the answer is a list of winners and suits never pick one. The deal order matters as well: one card
per seat per pass, not five consecutive cards per player.

</details>

### Part 1

**一次排序得到键的大部分**：`counts` 把每个点数值映射到这个点数的牌数，`groups` 把这些 `(rank, size)` 二元组先按大小、再按点数排序，都是从大到小。各组的大小构成这手牌的*形状*（shape），它直接给出所有与顺子和同花无关的牌型（`SHAPES`）：`(4, 1)` 是四条，`(3, 2)` 是葫芦，`(3, 1, 1)` 是三条，`(2, 2, 1)` 是两对，`(2, 1, 1, 1)` 是一对，`(1, 1, 1, 1, 1)` 是高牌。按同样顺序排列的点数 `ranks` 正好就是表中的决胜点数，因为表中总是先比大的组、再比小的组，大小相同的组从大到小比：四张排在第五张前面，三张排在两张前面，较大的对子排在较小的对子前面、较小的对子排在第五张前面，单张从大到小。题目中的三个示例：

```text
手牌              groups (rank, size)      shape            ranks                键
7H KS 7D KC 7S    (7, 3) (13, 2)           (3, 2)           (7, 13)              (6, (7, 13))
4C QD 4S 9H QH    (12, 2) (4, 2) (9, 1)    (2, 2, 1)        (12, 4, 9)           (2, (12, 4, 9))
QS KH AD 2C 3S    五组，每组一张           (1, 1, 1, 1, 1)  (14, 13, 12, 3, 2)   (0, (14, 13, 12, 3, 2))
```

**顺子和同花**都有五个不同的点数：顺子按定义如此；同花的五张牌互不相同又花色相同，所以任意两张的点数都不同。因此有重复点数的手牌既不是顺子也不是同花，代码可以先检查这两种牌型，尽管四条和葫芦排在它们前面。对五个不同的点数，`top` 是顺子的最高点数，不是顺子时为 0：

- 这五个点数连续，当且仅当 `ranks[0] - ranks[4] == 4`，因为从 `ranks[4]` 到 `ranks[4] + 4` 只有五个整数，五个不同的整数必须用上全部五个；这时 `top = ranks[0]`；
- 唯一的另一种顺子是 `(14, 5, 4, 3, 2)`，A 当作 1，这时 `top = 5`：示例 `3D AH 5C 2S 4D` 得到 `(4, (5,))`。除此之外不能首尾相接：上面的 `QS KH AD 2C 3S` 有 `ranks[0] - ranks[4] == 12`，又不是 `(14, 5, 4, 3, 2)`，所以是高牌。

**牌型**由下面三种情况决定：

- `top` 非零：`is_flush` 时是同花顺，否则是顺子，决胜点数是 `(top,)`；
- 否则，`is_flush` 时是同花，决胜点数是 `ranks`，即它的五个点数从大到小；
- 否则是 `SHAPES[shape]`，决胜点数是 `ranks`。

在这一切之前，`check_cards`（Part 2 和 Part 4 也会复用）拒绝不是牌的字符串和重复出现的牌，`hand_key` 还拒绝不是五张牌的手牌。每手牌的代价是 O(1)。

```python
from collections import Counter

RANKS = "23456789TJQKA"  # the value of a rank is its index + 2
SUITS = "CDHS"
CATEGORIES = ("high_card", "one_pair", "two_pair", "three_of_a_kind", "straight",
              "flush", "full_house", "four_of_a_kind", "straight_flush")
HIGH_CARD, ONE_PAIR, TWO_PAIR, THREE_OF_A_KIND, STRAIGHT, FLUSH, FULL_HOUSE, FOUR_OF_A_KIND, STRAIGHT_FLUSH = range(9)
SHAPES = {(4, 1): FOUR_OF_A_KIND, (3, 2): FULL_HOUSE, (3, 1, 1): THREE_OF_A_KIND,
          (2, 2, 1): TWO_PAIR, (2, 1, 1, 1): ONE_PAIR, (1, 1, 1, 1, 1): HIGH_CARD}


def check_cards(cards: list[str]) -> None:
    """Raises ValueError if any entry in cards is not a valid card or if any card is repeated."""
    for card in cards:
        if len(card) != 2 or card[0] not in RANKS or card[1] not in SUITS:
            raise ValueError(f"not a card: {card!r}")
    if len(set(cards)) != len(cards):
        raise ValueError("a card appears twice")


def hand_key(hand: list[str]) -> tuple[int, tuple[int, ...]]:
    """(number, deciding ranks) of a hand: number indexes CATEGORIES, the ranks are values from 2 to 14
    in the order they are compared. Raises ValueError unless hand is five distinct valid cards."""
    if len(hand) != 5:
        raise ValueError("a hand has five cards")
    check_cards(hand)
    # we group equal ranks and sort the groups by (size, rank), largest first
    counts = Counter(RANKS.index(card[0]) + 2 for card in hand)
    groups = sorted(counts.items(), key=lambda group: (group[1], group[0]), reverse=True)
    shape = tuple(size for _, size in groups)  # e.g. (2, 2, 1) for two pair
    ranks = tuple(rank for rank, _ in groups)  # e.g. (12, 4, 9): higher pair, lower pair, fifth card
    # so ranks is already the deciding ranks of every category except the two straights
    is_flush = len({card[1] for card in hand}) == 1
    top = 0  # the top rank of a straight, 0 if the hand is none
    if shape == (1, 1, 1, 1, 1):
        if ranks[0] - ranks[4] == 4:  # five different ranks spanning four steps are consecutive
            top = ranks[0]
        elif ranks == (14, 5, 4, 3, 2):
            top = 5  # warning: the ace counts as 1 only in this straight, which is five high
    # a straight or a flush has five different ranks, which no hand with a repeated rank has,
    # so we may test them first although four of a kind and full house rank higher
    if top:
        return (STRAIGHT_FLUSH if is_flush else STRAIGHT, (top,))
    if is_flush:
        return (FLUSH, ranks)
    return (SHAPES[shape], ranks)
```

<details>
<summary>English Original</summary>

**One sort gives most of the key.** `counts` maps each rank value to the number of cards of that rank, and `groups`
sorts these `(rank, size)` pairs by size, then by rank, both descending. The sizes, the *shape* of the hand, name
every category that does not involve a straight or a flush (`SHAPES`): `(4, 1)` four of a kind, `(3, 2)` full house,
`(3, 1, 1)` three of a kind, `(2, 2, 1)` two pair, `(2, 1, 1, 1)` one pair, `(1, 1, 1, 1, 1)` high card. The ranks in
the same order, `ranks`, are already the deciding ranks of the table, since the table compares a larger group before
a smaller one and groups of the same size high to low: the four before the fifth card, the three before the two, the
higher pair before the lower pair before the fifth card, and the single cards high to low. Three of the statement's
examples:

```text
hand              groups (rank, size)      shape            ranks                key
7H KS 7D KC 7S    (7, 3) (13, 2)           (3, 2)           (7, 13)              (6, (7, 13))
4C QD 4S 9H QH    (12, 2) (4, 2) (9, 1)    (2, 2, 1)        (12, 4, 9)           (2, (12, 4, 9))
QS KH AD 2C 3S    five groups of size 1    (1, 1, 1, 1, 1)  (14, 13, 12, 3, 2)   (0, (14, 13, 12, 3, 2))
```

**Straights and flushes** both have five different ranks: a straight by definition, and a flush because its five
cards are distinct and share a suit, so no two of them share a rank. So a hand with a repeated rank is neither, and
the code may test for them first although four of a kind and a full house rank higher. For five different ranks,
`top` is the top rank of a straight, or 0 if the hand is none:

- the ranks are consecutive exactly when `ranks[0] - ranks[4] == 4`, since five different whole numbers from
  `ranks[4]` to `ranks[4] + 4` must be all five of them; then `top = ranks[0]`;
- the only other straight is `(14, 5, 4, 3, 2)`, the ace counted as 1, and then `top = 5`: the example
  `3D AH 5C 2S 4D` gets `(4, (5,))`. Nothing else wraps around: `QS KH AD 2C 3S` above has
  `ranks[0] - ranks[4] == 12` and is not `(14, 5, 4, 3, 2)`, so it is a high card.

**The category** then follows from three cases:

- `top` is set: a straight flush if `is_flush`, else a straight, with `(top,)` as the deciding ranks;
- otherwise, if `is_flush`: a flush, with `ranks`, its five ranks high to low;
- otherwise: `SHAPES[shape]`, with `ranks`.

Before any of this, `check_cards`, which Parts 2 and 4 reuse, rejects a string that is not a card and a card that
appears twice, and `hand_key` rejects a hand that does not have five cards. A hand costs O(1).

</details>

### Part 2

**先校验**：`check_table` 在发出任何一张牌之前运行，所以不合法的调用不会发出任何牌。它检查玩家人数、重复的标识和每个标识的格式：`isascii()` 排除了 `é` 这类单靠 `isalnum()` 会接受的字母；`"".isalnum()` 为 `False`，所以空标识也会被拒绝。`check_cards(deck)` 检查整个牌堆，所以不合法或重复的牌即使永远不会发出，也会被发现；最后才检查牌堆的长度。

**`deal`**：对每个 `i < 5n`，牌 `deck[i]` 发给 `players[i % n]`，每一轮给每个座位发一张。字典按座位顺序创建，而 Python 的字典保持插入顺序，所以输出时也是座位顺序。

**`winners`**：每手牌只评估一次。键的比较与手牌的比较一致，所以键等于最大键 `best` 的玩家不会被任何人胜过，其他玩家都会被拥有 `best` 的玩家胜过。所以赢家就是键等于 `best` 的玩家，顺序与 `hands` 相同。示例中的键是 `(4, (13,))`、`(4, (13,))` 和 `(2, (14, 4, 13))`，所以 north 和 east 获胜。`deal` 要校验整个牌堆，时间是 O(n + len(deck))；`winners` 的时间是 O(n)。

```python
def check_table(players: list[str], deck: list[str], n_cards: int) -> None:
    """Raises ValueError unless players has at least two distinct non-empty ASCII alphanumeric ids
    and deck has at least n_cards distinct valid cards."""
    if len(players) < 2:
        raise ValueError("at least two players")
    if len(set(players)) != len(players):
        raise ValueError("a player id appears twice")
    for player in players:
        if not (player.isascii() and player.isalnum()):  # "".isalnum() is False, so "" is rejected too
            raise ValueError(f"bad player id: {player!r}")
    check_cards(deck)
    if len(deck) < n_cards:
        raise ValueError(f"{n_cards} cards needed, the deck has {len(deck)}")


def deal(players: list[str], deck: list[str]) -> dict[str, list[str]]:
    """Deals five cards to each player, one card at a time in seat order, from the front of deck.
    Returns {player: five cards in the order received}, players in seat order. Raises ValueError for
    fewer than two players, a repeated or malformed player id, an invalid or repeated card in deck,
    or fewer than 5 * len(players) cards."""
    n_players = len(players)
    check_table(players, deck, 5 * n_players)  # we validate first, so a bad call deals nothing
    hands = {player: [] for player in players}  # a dict keeps the seat order
    for i in range(5 * n_players):
        hands[players[i % n_players]].append(deck[i])  # warning: one card per seat per pass, not five at once
    return hands


def winners(hands: dict[str, list[str]]) -> list[str]:
    """The players whose hand no other hand beats, in the order of hands (seat order)."""
    if not hands:
        return []
    keys = {player: hand_key(hand) for player, hand in hands.items()}  # one evaluation per player
    best = max(keys.values())
    return [player for player, key in keys.items() if key == best]  # warning: every player at the top, not one
```

<details>
<summary>English Original</summary>

**Validation first.** `check_table` runs before any card is dealt, so a bad call deals nothing. It checks the number
of players, repeated ids and the form of each id: `isascii()` rules out letters such as `é` that `isalnum()` alone
accepts, and `"".isalnum()` is `False`, so the empty id is rejected too. `check_cards(deck)` runs over the whole deck,
so an invalid or repeated card is caught even if it would never be dealt; the length of the deck comes last.

**`deal`.** Card `deck[i]` goes to `players[i % n]` for `i < 5n`, one card per seat per pass. The dict is created
with the players in seat order, and a Python dict keeps insertion order, so it reports in seat order.

**`winners`.** Each hand is evaluated once. Keys compare as hands do, so a player whose key equals the largest one,
`best`, is beaten by no one, and every other player is beaten by a player who has it. So the winners are the players
whose key equals `best`, in the order of `hands`. In the example the keys are `(4, (13,))`, `(4, (13,))` and
`(2, (14, 4, 13))`, so north and east win. `deal` takes O(n + len(deck)) time, since it validates the whole deck, and
`winners` takes O(n).

</details>

### Part 3

日志在牌局进行时写下：每张牌在发出的那一刻记一行，之后按 Part 2 的规则写 `show` 行和 `result` 行。序号最后用 `enumerate(events, 1)` 加上。点数通过同一个 `RANKS` 字符串转回字符，所以 `A 2 3 4 5` 的最高点数 5 输出为 `5`。对 `n` 位玩家是 O(n)。

```python
def rank_text(ranks: tuple[int, ...]) -> str:
    """Formats rank values (2..14) as comma-separated rank characters (2..A)."""
    return ",".join(RANKS[rank - 2] for rank in ranks)  # 14 -> "A", and the top rank 5 of A-2-3-4-5 -> "5"


def play(players: list[str], deck: list[str]) -> list[str]:
    """The event log of one five-card deal: 5 * len(players) deal lines, one show line per player in seat
    order, one result line. Raises ValueError like deal."""
    n_players = len(players)
    check_table(players, deck, 5 * n_players)
    events = []
    hands = {player: [] for player in players}
    # first each card is logged as it is dealt
    for i in range(5 * n_players):
        player = players[i % n_players]
        hands[player].append(deck[i])
        events.append(f"deal player={player} card={deck[i]}")
    # then every hand is shown in seat order, and the result closes the log
    keys = {}
    for player, hand in hands.items():
        keys[player] = hand_key(hand)
        category, ranks = keys[player]
        events.append(f"show player={player} hand={','.join(hand)} category={CATEGORIES[category]} "
                      f"ranks={rank_text(ranks)}")
    best = max(keys.values())
    events.append("result winners=" + ",".join(player for player in players if keys[player] == best))
    return [f"{seq} {event}" for seq, event in enumerate(events, 1)]  # warning: numbered from 1
```

<details>
<summary>English Original</summary>

The log is written while the game runs: each card is logged at the moment it is dealt, and the show lines and the
result follow the rules of Part 2. Sequence numbers are added at the end with `enumerate(events, 1)`. Ranks go back to
characters through the same `RANKS` string, so the top rank 5 of `A 2 3 4 5` prints as `5`. O(n) for `n` players.

</details>

### Part 4

七张牌只有 `C(7, 5) = 21` 个五张牌子集，所以我们逐个评估，取最大的键。这就是定义本身，`hand_key` 原样复用，每位玩家需要 21 次评估。这样做也保证了打平规则：每个键只由它自己的五张牌算出，第六张和第七张牌永远不会参与比较。

```python
from itertools import combinations


def best_key(cards: list[str]) -> tuple[int, tuple[int, ...]]:
    """The largest hand_key over the five-card subsets of cards, which are 5 to 7 distinct valid cards.
    Raises ValueError otherwise."""
    if not 5 <= len(cards) <= 7:
        raise ValueError("five to seven cards")
    check_cards(cards)
    # at most C(7, 5) = 21 subsets, and each key looks at its own five cards only
    return max(hand_key(list(five)) for five in combinations(cards, 5))


def play_holdem(players: list[str], deck: list[str]) -> list[str]:
    """The event log of one game with two hole cards per player and five community cards: 2 * len(players)
    deal lines, five board lines, one show line per player in seat order, one result line.
    Raises ValueError like deal, needing 2 * len(players) + 5 cards."""
    n_players = len(players)
    check_table(players, deck, 2 * n_players + 5)
    events = []
    hole = {player: [] for player in players}
    # first two passes of hole cards, one card per seat per pass
    for i in range(2 * n_players):
        player = players[i % n_players]
        hole[player].append(deck[i])
        events.append(f"deal player={player} card={deck[i]}")
    # then the five community cards, shared by everyone
    board = deck[2 * n_players:2 * n_players + 5]
    events += [f"board card={card}" for card in board]
    keys = {}
    for player, cards in hole.items():
        keys[player] = best_key(cards + board)  # warning: a card outside the best five never breaks a tie
        category, ranks = keys[player]
        events.append(f"show player={player} hole={','.join(cards)} category={CATEGORIES[category]} "
                      f"ranks={rank_text(ranks)}")
    best = max(keys.values())
    events.append("result winners=" + ",".join(player for player in players if keys[player] == best))
    return [f"{seq} {event}" for seq, event in enumerate(events, 1)]
```

<details>
<summary>English Original</summary>

Seven cards have only `C(7, 5) = 21` five-card subsets, so we evaluate all of them and keep the largest key. This is
the definition itself, it reuses `hand_key` unchanged, and it costs 21 evaluations per player. It also settles the
tie rule: each key is computed from its own five cards, so a sixth or seventh card never enters a comparison.

</details>

### 追问

- **不枚举 21 个子集，直接评估七张牌**：点数和花色各统计一次。某个花色有五张或更多时，从这些牌里找同花和同花顺，其余牌型由点数计数得到。对 7462 种不同的五张牌键建查找表后，评估只需几次数组读取；用几百万局模拟估计一手牌的胜率时，这一点很重要。
- **回放日志**：解析 `key=value` 字段，检查序号和发牌顺序，用每个 `show` 行里的牌重新算出这一行，用所有 `show` 行重新算出 `result` 行，报告第一条不一致的行。
- **筹码**：打平的赢家平分底池，除不尽的筹码需要单独的规则，例如按座位顺序给打平的玩家每人一枚。
- **三张牌的版本**：同花排在三条和对子之间，并且发完两张牌后有弃牌规则，见[三张牌的牌型与弃牌](../p1-poker-hands/README.zh.md)。

<details>
<summary>English Original</summary>

- Seven cards without 21 subsets: count ranks and suits once; a suit with five or more cards gives the flush and the
  straight flush candidates, and the rank counts give the rest. Lookup tables over the 7,462 distinct five-card keys
  turn evaluation into a few array reads, which matters when millions of deals estimate a hand's chance to win.
- Replay a log: parse the `key=value` fields, check the sequence numbers and the deal order, recompute every `show`
  line from its cards and the `result` line from the shows, and report the first line that disagrees.
- Chips: a pot shared by tied winners is split evenly, and the chips that do not divide need a rule of their own, for
  example one each to the tied players in seat order.
- The three-card version, with a flush ranked between three of a kind and a pair and a fold rule after two cards, is
  [Three-Card Hands and Folding](../p1-poker-hands/README.md).

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random
from collections import Counter
from itertools import combinations, combinations_with_replacement
from math import comb

VALUE = {rank: value for value, rank in enumerate("23456789TJQKA", 2)}
CHAR = {value: rank for rank, value in VALUE.items()}
FULL_DECK = [rank + suit for rank in VALUE for suit in "CDHS"]


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


# --- Part 1: the examples of the statement ---
assert hand_key(["7H", "KS", "7D", "KC", "7S"]) == (6, (7, 13))
assert hand_key(["4C", "QD", "4S", "9H", "QH"]) == (2, (12, 4, 9))
assert hand_key(["3D", "AH", "5C", "2S", "4D"]) == (4, (5,))
assert hand_key(["6S", "3S", "5S", "2S", "4S"]) == (8, (6,))
assert hand_key(["9C", "KC", "2C", "JC", "5C"]) == (5, (13, 11, 9, 5, 2))
assert hand_key(["QS", "KH", "AD", "2C", "3S"]) == (0, (14, 13, 12, 3, 2))
expect(ValueError, hand_key, ["7H", "7H", "2C", "3D", "4S"])
for bad in (["7H", "8H", "2C", "3D"], ["7H", "8H", "2C", "3D", "4S", "5S"], ["7H", "8H", "2C", "3D", "1S"],
            ["7H", "8H", "2C", "3D", "4X"], ["7H", "8H", "2C", "3D", "10S"]):
    expect(ValueError, hand_key, bad)
assert hand_key(["3D", "AH", "5C", "2S", "4D"]) < hand_key(["3D", "6H", "5C", "2S", "4D"])   # the lowest straight
assert CATEGORIES[hand_key(["TH", "JH", "QH", "KH", "AH"])[0]] == "straight_flush"


def naive_key(hand):
    """The table of the statement coded directly: rank counts with list.count, the ten straights listed."""
    values = [VALUE[card[0]] for card in hand]
    distinct = sorted(set(values), reverse=True)
    count = {v: values.count(v) for v in distinct}
    suited = len({card[1] for card in hand}) == 1
    straight_top = None
    for top in range(6, 15):                          # 6-5-4-3-2 up to A-K-Q-J-T
        if sorted(values) == list(range(top - 4, top + 1)):
            straight_top = top
    if sorted(values) == [2, 3, 4, 5, 14]:
        straight_top = 5
    singles = [v for v in distinct if count[v] == 1]  # high to low
    pairs = [v for v in distinct if count[v] == 2]
    trips = [v for v in distinct if count[v] == 3]
    quads = [v for v in distinct if count[v] == 4]
    if straight_top and suited:
        return (8, (straight_top,))
    if quads:
        return (7, (quads[0], singles[0]))
    if trips and pairs:
        return (6, (trips[0], pairs[0]))
    if suited:
        return (5, tuple(singles))
    if straight_top:
        return (4, (straight_top,))
    if trips:
        return (3, (trips[0], *singles))
    if len(pairs) == 2:
        return (2, (pairs[0], pairs[1], singles[0]))
    if pairs:
        return (1, (pairs[0], *singles))
    return (0, tuple(singles))


# --- Part 1: all C(52, 5) = 2,598,960 hands, one class at a time. The table only looks at the multiset of
#     ranks and, for five different ranks, at whether the suits are all equal; a class stands for all its hands ---
category_count = [0] * 9
classes = {}
for ranks in combinations_with_replacement(range(2, 15), 5):
    mult = Counter(ranks)
    if max(mult.values()) > 4:
        continue
    n_hands = 1
    for m in mult.values():
        n_hands *= comb(4, m)                         # the suits of the m cards of one rank
    # one representative with mixed suits: the cards of one rank take C, D, H, S in turn
    mixed = [CHAR[r] + "CDHS"[k] for r, m in mult.items() for k in range(m)]
    if len(mult) == 5:
        mixed[0] = mixed[0][0] + "D"                  # all clubs otherwise
        variants = [(mixed, n_hands - 4), ([CHAR[r] + "S" for r in ranks], 4)]   # 4 of the hands are suited
    else:
        variants = [(mixed, n_hands)]
    for hand, weight in variants:
        key = hand_key(hand)
        assert key == naive_key(hand) == hand_key(hand[::-1]), hand
        category_count[key[0]] += weight
        classes[key] = hand
assert sum(category_count) == comb(52, 5) == 2_598_960
assert category_count == [1_302_540, 1_098_240, 123_552, 54_912, 10_200, 5_108, 3_744, 624, 40]
assert len(classes) == 7462                           # distinct keys, so 7462 classes of tied hands
assert [n for _, n in sorted(Counter(key[0] for key in classes).items())] == [
    1277, 2860, 858, 858, 10, 1277, 156, 156, 10]
assert min(classes) == (0, (7, 5, 4, 3, 2)) and max(classes) == (8, (14,))
print("hands per category:", dict(zip(CATEGORIES, category_count)))

# real hands in random order with random suits, against the direct coding of the table
rng = random.Random(5)
for _ in range(20_000):
    hand = rng.sample(FULL_DECK, 5)
    assert hand_key(hand) == naive_key(hand), hand

# --- Part 2: the example of the statement ---
players = ["north", "east", "south"]
deck = ["9C", "9D", "AS", "TD", "TH", "4H", "JH", "JS", "AD", "QS", "QC", "4C", "KC", "KD", "KS", "2H"]
hands = deal(players, deck)
assert hands == {"north": ["9C", "TD", "JH", "QS", "KC"], "east": ["9D", "TH", "JS", "QC", "KD"],
                 "south": ["AS", "4H", "AD", "4C", "KS"]}
assert list(hands) == players and deal(players, deck[:15]) == hands
assert [hand_key(hand) for hand in hands.values()] == [(4, (13,)), (4, (13,)), (2, (14, 4, 13))]
assert winners(hands) == ["north", "east"] and winners({}) == []
for bad_players in (["north"], ["north", "north"], ["north", ""], ["north", "south east"], ["north", "east,south"],
                    ["north", "\u00e9st"], players + ["west"]):    # the last one needs 20 cards
    expect(ValueError, deal, bad_players, deck)
expect(ValueError, deal, players, deck[:-1] + ["9C"])                # repeated, although never dealt
expect(ValueError, deal, players, deck + ["ZZ"])


def naive_deal(players, deck):
    n = len(players)
    return {p: deck[i:5 * n:n] for i, p in enumerate(players)}       # every n-th card from the seat on


def naive_winners(hands):
    return [p for p in hands if not any(naive_key(hands[q]) > naive_key(hands[p]) for q in hands)]


NAMES = ["n%d" % i for i in range(12)] + ["east", "north", "south", "west"]


def random_table(rng):
    """Half the tables give two seats the same ranks in other suits: they tie unless a third seat wins."""
    n = rng.randint(2, 10)
    players = rng.sample(NAMES, n)
    if rng.random() < 0.5:
        return players, rng.sample(FULL_DECK, rng.randint(5 * n, 52))
    ranks = rng.sample(list(VALUE), 5)
    twin_a = [ranks[0] + "D"] + [r + "C" for r in ranks[1:]]           # mixed suits, so no twin is a flush
    twin_b = [ranks[0] + "S"] + [r + "H" for r in ranks[1:]]
    rest = [card for card in FULL_DECK if card not in twin_a + twin_b]
    rng.shuffle(rest)
    seat_hands = [twin_a, twin_b] + [rest[5 * k:5 * k + 5] for k in range(n - 2)]
    rng.shuffle(seat_hands)
    deck = [seat_hands[seat][k] for k in range(5) for seat in range(n)]   # card k of every seat in turn
    return players, deck + rest[5 * (n - 2):5 * (n - 2) + rng.randint(0, 5)]


rng = random.Random(11)
n_ties = 0
for _ in range(2_000):
    players_t, deck_t = random_table(rng)
    hands_t = deal(players_t, deck_t)
    assert hands_t == naive_deal(players_t, deck_t) and list(hands_t) == players_t
    got = winners(hands_t)
    assert got == naive_winners(hands_t)
    n_ties += len(got) > 1
assert n_ties > 100, n_ties

# --- Part 3: the example of the statement ---
assert play(players, deck) == [
    "1 deal player=north card=9C", "2 deal player=east card=9D", "3 deal player=south card=AS",
    "4 deal player=north card=TD", "5 deal player=east card=TH", "6 deal player=south card=4H",
    "7 deal player=north card=JH", "8 deal player=east card=JS", "9 deal player=south card=AD",
    "10 deal player=north card=QS", "11 deal player=east card=QC", "12 deal player=south card=4C",
    "13 deal player=north card=KC", "14 deal player=east card=KD", "15 deal player=south card=KS",
    "16 show player=north hand=9C,TD,JH,QS,KC category=straight ranks=K",
    "17 show player=east hand=9D,TH,JS,QC,KD category=straight ranks=K",
    "18 show player=south hand=AS,4H,AD,4C,KS category=two_pair ranks=A,4,K",
    "19 result winners=north,east",
]
expect(ValueError, play, players + ["west"], deck)
assert play(["b", "a"], ["5D", "AC", "4D", "KC", "3D", "QC", "2D", "JC", "AD", "9C"])[-3:] == [
    "11 show player=b hand=5D,4D,3D,2D,AD category=straight_flush ranks=5",
    "12 show player=a hand=AC,KC,QC,JC,9C category=flush ranks=A,K,Q,J,9",
    "13 result winners=b",
]


def naive_log(players, deck):
    n = len(players)
    hands = naive_deal(players, deck)
    lines = ["deal player=%s card=%s" % (players[i % n], deck[i]) for i in range(5 * n)]
    for p in players:
        number, ranks = naive_key(hands[p])
        lines.append("show player=%s hand=%s category=%s ranks=%s"
                     % (p, ",".join(hands[p]), CATEGORIES[number], ",".join(CHAR[r] for r in ranks)))
    lines.append("result winners=" + ",".join(naive_winners(hands)))
    return ["%d %s" % (k + 1, line) for k, line in enumerate(lines)]


rng = random.Random(13)
for _ in range(1_000):
    players_t, deck_t = random_table(rng)
    assert play(players_t, deck_t) == naive_log(players_t, deck_t)

# --- Part 4: the example of the statement ---
deck4 = ["AD", "AC", "QC", "3C", "QD", "JH", "KS", "KH", "7D", "7C", "2S"]
assert play_holdem(players, deck4) == [
    "1 deal player=north card=AD", "2 deal player=east card=AC", "3 deal player=south card=QC",
    "4 deal player=north card=3C", "5 deal player=east card=QD", "6 deal player=south card=JH",
    "7 board card=KS", "8 board card=KH", "9 board card=7D", "10 board card=7C", "11 board card=2S",
    "12 show player=north hole=AD,3C category=two_pair ranks=K,7,A",
    "13 show player=east hole=AC,QD category=two_pair ranks=K,7,A",
    "14 show player=south hole=QC,JH category=two_pair ranks=K,7,Q",
    "15 result winners=north,east",
]
assert play_holdem(players, deck4 + ["9S"]) == play_holdem(players, deck4)
expect(ValueError, play_holdem, players, deck4[:-1])
assert best_key(["AC", "QD", "KS", "KH", "7D", "7C", "2S"]) == (2, (13, 7, 14))
assert best_key(["9H", "2C", "TH", "JH", "QH", "KH", "AH"]) == (8, (14,))
assert best_key(["AS", "2D", "3C", "4H", "5S", "9D", "KC"]) == (4, (5,))
assert best_key(["4C", "QD", "4S", "9H", "QH"]) == (2, (12, 4, 9))
for bad in (["4C", "QD", "4S", "9H"], ["4C", "QD", "4S", "9H", "2C", "3C", "5C", "6C"], ["4C", "QD", "4S", "9H", "4C"]):
    expect(ValueError, best_key, bad)


def naive_best(cards):
    return max(naive_key(list(five)) for five in combinations(cards, 5))


rng = random.Random(17)
for size in (5, 6, 7):
    for _ in range(300):
        cards = rng.sample(FULL_DECK, size)
        assert best_key(cards) == naive_best(cards)


def naive_holdem(players, deck):
    n = len(players)
    hole = {p: [deck[i], deck[i + n]] for i, p in enumerate(players)}
    board = deck[2 * n:2 * n + 5]
    lines = ["deal player=%s card=%s" % (players[i % n], deck[i]) for i in range(2 * n)]
    lines += ["board card=" + card for card in board]
    best = {p: naive_best(hole[p] + board) for p in players}
    for p in players:
        lines.append("show player=%s hole=%s category=%s ranks=%s"
                     % (p, ",".join(hole[p]), CATEGORIES[best[p][0]], ",".join(CHAR[r] for r in best[p][1])))
    lines.append("result winners=" + ",".join(p for p in players if not any(best[q] > best[p] for q in players)))
    return ["%d %s" % (k + 1, line) for k, line in enumerate(lines)]


n_ties = 0
for _ in range(300):
    n = rng.randint(2, 8)
    players_t = rng.sample(NAMES, n)
    deck_t = rng.sample(FULL_DECK, rng.randint(2 * n + 5, 52))
    log = play_holdem(players_t, deck_t)
    assert log == naive_holdem(players_t, deck_t)
    n_ties += "," in log[-1]
assert n_ties > 10, n_ties
print("all checks passed")
```

</details>

</details>
