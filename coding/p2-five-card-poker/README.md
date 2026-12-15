# Five-Card Poker: Deal, Showdown, Log

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★★★☆☆ | Hard | SWE | simulation, sorting, hash-table, logging | 4 parts | Phone screen |
<!-- meta:end -->

## Problem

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

### Part 1 — Evaluate a hand

`hand_key(hand)` returns the pair `(number, deciding ranks)` of the table, with the deciding ranks as a tuple of
values. Python compares tuples position by position, so `hand_key(a) > hand_key(b)` exactly when hand `a` beats hand
`b`, and the two keys are equal exactly when the hands tie. `hand_key` raises `ValueError` if `hand` is not a list of
five distinct valid cards. `CATEGORIES[number]` is the name of a category; Part 3 writes these names into a log.

```py
CATEGORIES = ("high_card", "one_pair", "two_pair", "three_of_a_kind", "straight",
              "flush", "full_house", "four_of_a_kind", "straight_flush")

def hand_key(hand: list[str]) -> tuple[int, tuple[int, ...]]:
    """(number, deciding ranks) of a hand: number indexes CATEGORIES, the ranks are values from 2 to 14
    in the order they are compared. Raises ValueError unless hand is five distinct valid cards."""
```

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

### Part 2 — Deal and find the winners

`deal(players, deck)` gives every player five cards. Cards leave the front of `deck` one at a time: the first to
`players[0]`, the next to `players[1]`, and so on, back to `players[0]` after the last seat, until every player holds
five. So with `n = len(players)`, card `deck[i]` goes to `players[i % n]` for every `i < 5n`, and the cards after
those are not dealt. `deal` returns a dict from each player to their five cards in the order received, with the
players in seat order. It raises `ValueError` if there are fewer than two players, if an id is repeated or is not a
non-empty string of ASCII letters and digits, if `deck` holds an invalid or a repeated card (dealt or not), or if it
has fewer than `5n` cards.

`winners(hands)` returns every player whose hand no other hand in `hands` beats, in the order of `hands` (seat order);
more than one player means a tie. An empty `hands` gives `[]`.

```py
def deal(players: list[str], deck: list[str]) -> dict[str, list[str]]:
    """Deals five cards to each player, one card at a time in seat order, from the front of deck.
    Returns {player: five cards in the order received}, players in seat order. Raises ValueError for
    fewer than two players, a repeated or malformed player id, an invalid or repeated card in deck,
    or fewer than 5 * len(players) cards."""

def winners(hands: dict[str, list[str]]) -> list[str]:
    """The players whose hand no other hand beats, in the order of hands (seat order)."""
```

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

### Part 3 — Event log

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

```py
def play(players: list[str], deck: list[str]) -> list[str]:
    """The event log of one five-card deal: 5 * len(players) deal lines, one show line per player in seat
    order, one result line. Raises ValueError like deal."""
```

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

### Part 4 — Best five of seven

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

```py
def best_key(cards: list[str]) -> tuple[int, tuple[int, ...]]:
    """The largest hand_key over the five-card subsets of cards, which are 5 to 7 distinct valid cards.
    Raises ValueError otherwise."""

def play_holdem(players: list[str], deck: list[str]) -> list[str]:
    """The event log of one game with two hole cards per player and five community cards: 2 * len(players)
    deal lines, five board lines, one show line per player in seat order, one result line.
    Raises ValueError like deal, needing 2 * len(players) + 5 cards."""
```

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

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding: that `A 2 3 4 5` counts as the lowest straight and nothing else wraps around, and that
a tie is shared, so the answer is a list of winners and suits never pick one. The deal order matters as well: one card
per seat per pass, not five consecutive cards per player.

### Part 1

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

### Part 2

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

### Part 3

The log is written while the game runs: each card is logged at the moment it is dealt, and the show lines and the
result follow the rules of Part 2. Sequence numbers are added at the end with `enumerate(events, 1)`. Ranks go back to
characters through the same `RANKS` string, so the top rank 5 of `A 2 3 4 5` prints as `5`. O(n) for `n` players.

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

### Part 4

Seven cards have only `C(7, 5) = 21` five-card subsets, so we evaluate all of them and keep the largest key. This is
the definition itself, it reuses `hand_key` unchanged, and it costs 21 evaluations per player. It also settles the
tie rule: each key is computed from its own five cards, so a sixth or seventh card never enters a comparison.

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

### Follow-ups

- Seven cards without 21 subsets: count ranks and suits once; a suit with five or more cards gives the flush and the
  straight flush candidates, and the rank counts give the rest. Lookup tables over the 7,462 distinct five-card keys
  turn evaluation into a few array reads, which matters when millions of deals estimate a hand's chance to win.
- Replay a log: parse the `key=value` fields, check the sequence numbers and the deal order, recompute every `show`
  line from its cards and the `result` line from the shows, and report the first line that disagrees.
- Chips: a pot shared by tied winners is split evenly, and the chips that do not divide need a rule of their own, for
  example one each to the tied players in seat order.
- The three-card version, with a flush ranked between three of a kind and a pair and a fold rule after two cards, is
  [Three-Card Hands and Folding](../p1-poker-hands/README.md).

<details>
<summary>Checks (runnable)</summary>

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
