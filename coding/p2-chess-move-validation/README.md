# Chess Move Validation

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★★★☆☆ | Hard | SWE | simulation, grid, game-rules, move-generation | 3 parts | Phone screen |
<!-- meta:end -->

## Problem

A chess *board* has 64 *squares*, arranged in eight *files* `a` to `h`, from left to right as White sees the
board, and eight *ranks* `1` to `8`, from White's side to Black's. A square is named by its file and its rank, such
as `e4`. Each square is empty or holds one piece. A piece is written as a letter, `K` king, `Q` queen, `R` rook,
`B` bishop, `N` knight and `P` pawn, in upper case for White and in lower case for Black.

A game starts from the *initial position*: White has `R N B Q K B N R` on `a1` to `h1` and a pawn on every square
of rank 2, and Black has `r n b q k b n r` on `a8` to `h8` and a pawn on every square of rank 7. White moves first,
and then the two sides take turns. *Forward* means toward rank 8 for White and toward rank 1 for Black.

A *move attempt* gives a start square and a destination square as two strings. It is *legal* if the start square
holds a piece of the *side to move* and the rules of the current part let that piece go to the destination. A legal
attempt is played: the piece moves, an enemy piece on the destination is *captured* (taken off the board), and the
turn passes to the other side. An illegal attempt changes neither the board nor the side to move. This includes an
attempt with a string that is not a square name, such as `"e9"`, `"E2"` or `""`.

The *placement* of a position is the first field of FEN (Forsyth–Edwards Notation). It lists the ranks from 8 down
to 1, separated by `/`, and each rank from file `a` to file `h`, writing a piece as its letter and a run of empty
squares as its length. The initial placement is `rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR`.

Each part asks for a class whose object plays one game. In the examples, `play(g, "e2-e4 e7-e5")` makes the
attempts one after another with `g.move` and returns the list of results.

### Part 1 — Moving the pieces

Implement `BasicChess`. A piece moves onto a square that is empty or holds an enemy piece, which it captures. It
never moves onto a piece of its own side, and never onto a king: a king is never captured. Beyond that, each kind
of piece has its own moves:

- The king moves one square in any of the eight directions.
- The rook moves any number of squares along its rank or its file, the bishop any number of squares along a
  diagonal, and the queen either way. These *sliding pieces* cannot pass over another piece.
- The knight moves two squares along a rank or a file and then one square at a right angle to that. It jumps over
  any pieces in between.
- The pawn moves one square forward onto an empty square, or two squares forward from its starting rank (rank 2
  for White, rank 7 for Black) when both squares in front of it are empty. It captures by moving one square
  diagonally forward, and it moves diagonally only to capture. A pawn that reaches the last rank is replaced by a
  queen of its side (*promotion*).

Check plays no role in this part: a side may leave its own king attacked.

```py
class BasicChess:
    def __init__(self) -> None:
        """A game in the initial position, White to move."""

    def turn(self) -> str:
        """The side to move, "white" or "black"."""

    def placement(self) -> str:
        """The FEN placement of the current position."""

    def legal_moves(self) -> list[tuple[str, str]]:
        """Every legal move of the side to move as a (start, destination) pair, sorted."""

    def move(self, src: str, dst: str) -> bool:
        """Plays the move from src to dst and returns True if it is legal;
        otherwise returns False and changes neither the board nor the turn."""
```

Example:

```text
g = BasicChess()
g.move("e2", "e4")    -> True
g.move("e4", "e5")    -> False    # Black is to move
g.move("e7", "e5")    -> True
g.move("d1", "h5")    -> True
g.move("b8", "c6")    -> True
g.move("c1", "g5")    -> False    # the pawn on d2 blocks the bishop
g.move("f1", "c4")    -> True
g.move("g8", "f6")    -> True
g.move("h5", "f7")    -> True     # the queen captures the pawn on f7
g.move("a7", "a6")    -> True     # Black may leave its king attacked
g.move("f7", "e8")    -> False    # a king is never captured
g.turn()              -> "white"
g.placement()         -> "r1bqkb1r/1ppp1Qpp/p1n2n2/4p3/2B1P3/8/PPPP1PPP/RNB1K1NR"
```

### Part 2 — Check, checkmate and stalemate

A piece *attacks* a square if, by the movement rules of Part 1, it could capture a piece standing there: a pawn
attacks the two squares diagonally in front of it, and any other piece attacks the squares it could move to if they
held an enemy piece. A side is *in check* when an enemy piece attacks its king.

Implement `LegalChess`, which adds one rule to Part 1: a move is legal only if the mover's own king is not in check
after it. A side in check must therefore end the check, and a piece that shields its own king from an enemy rook,
bishop or queen may not step off that line. `status` describes the position for the side to move:

- `"checkmate"`: it is in check and has no legal move. It has lost (*checkmate*).
- `"stalemate"`: it is not in check and has no legal move. The game is drawn (*stalemate*).
- `"check"`: it is in check and has a legal move.
- `"ongoing"`: it is not in check and has a legal move.

After a checkmate or a stalemate every attempt is illegal.

```py
class LegalChess:
    # __init__, turn, placement, legal_moves and move as in BasicChess

    def status(self) -> str:
        """The state of the game for the side to move: "checkmate", "stalemate", "check" or "ongoing"."""
```

Example:

```text
g = LegalChess()
play(g, "e2-e4 e7-e5 g1-f3 d7-d6 f1-b5")    -> [True, True, True, True, True]
g.status()                                  -> "check"    # the bishop on b5 attacks the king on e8
g.legal_moves()                             -> [("b8", "c6"), ("b8", "d7"), ("c7", "c6"),
                                                ("c8", "d7"), ("d8", "d7"), ("e8", "e7")]
play(g, "a7-a6 b8-c6 b1-c3 c6-d4")          -> [False, True, True, False]
```

`a7-a6` leaves the king in check, `b8-c6` blocks the line, and `c6-d4` is refused because the knight would uncover
the king again. Four moves can end a game:

```text
h = LegalChess()
play(h, "f2-f3 e7-e5 g2-g4 d8-h4")          -> [True, True, True, True]
h.status()                                  -> "checkmate"    # the queen on h4 attacks the king on e1
h.legal_moves()                             -> []
```

### Part 3 — Castling and en passant

Implement `Chess`, which adds two kinds of moves to Part 2. The check rule applies to them as well.

*Castling* moves the king two squares along its rank toward one of its own rooks, and puts that rook on the square
the king crossed. It is given as the king's move: `e1-g1` (the rook goes from `h1` to `f1`), `e1-c1` (from `a1` to
`d1`), and for Black `e8-g8` and `e8-c8`. Castling is legal when all of the following hold:

1. Neither the king nor that rook has moved earlier in the game, and that rook has not been captured.
2. Every square between the king and the rook is empty.
3. The king is not in check, and neither the square it crosses nor the square it lands on is attacked. On the
   queen side, `b1` (`b8` for Black) must be empty but may be attacked.

*En passant*: if a pawn has just moved two squares forward and now stands beside an enemy pawn on the same rank,
that enemy pawn may capture it on the very next move, and only then, by moving diagonally forward onto the square
the first pawn crossed. The captured pawn is removed from the square it stands on.

```py
class Chess:
    ...  # __init__, turn, placement, legal_moves, move and status as in LegalChess
```

Example:

```text
g = Chess()
play(g, "e2-e4 g8-f6 e4-e5 d7-d5")    -> [True, True, True, True]    # the pawn crossed d6 and stands beside e5
play(g, "e5-d6")                      -> [True]                      # en passant: the pawn on d5 is captured
play(g, "c7-d6 g1-f3 c8-g4 e1-g1")    -> [True, True, True, False]   # the bishop on f1 is in the way
play(g, "f1-e2 b8-c6 e1-g1")          -> [True, True, True]          # castling: the rook goes to f1
g.placement()                         -> "r2qkb1r/pp2pppp/2np1n2/8/6b1/5N2/PPPPBPPP/RNBQ1RK1"
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Points to confirm: what an illegal attempt does (here it returns `False` and changes nothing, also for a string that
names no square), and what a pawn promotes to (here always a queen, so that two squares give the whole move).

### Part 1

**The board** is a list of eight lists, `board[r][c]` with `r` the rank minus 1 and `c` the file index, so `e2` is
`(1, 4)`; a cell holds a piece letter, or `.` (`EMPTY`) when it is empty. `to_cell` turns a square name into a cell
and returns `None` for any string that is not a square name. `fen_placement` writes the ranks from 8 down to 1 and
replaces each run of `.` by its length.

**`piece_targets(board, r, c)`** lists the cells the piece on `(r, c)` may move to. A target is an empty cell or one
that `capturable` accepts: a cell holding an enemy piece other than a king. Every kind of piece goes through this
test, which is why a king is never captured. The king, the knight and the three sliding pieces differ only in their
steps and in whether a step repeats, so the table `piece_steps` maps each letter to its steps and a flag `slides`.
The function has three cases:

- The king and the knight take each of their steps once.
- A sliding piece repeats its step until it leaves the board or reaches an occupied cell. It takes that cell if
  `capturable` accepts it, and stops there either way, so it never passes over a piece.
- The pawn has rules of its own: a step forward onto an empty cell, a double step from its starting rank when both
  cells in front of it are empty, and diagonal steps only onto cells that `capturable` accepts. The forward step
  needs no bounds check: a pawn never stands on the last rank, because `place` turns it into a queen there.

**`place`** moves the piece onto the destination, overwriting, and so capturing, whatever stood there, and turns a
pawn that reaches rank 1 or 8 into a queen of its side.

**`move` and `legal_moves`** both take the targets of the pieces of the side to move (`_own`). `legal_moves` lists
all of them, and `move` plays an attempt exactly when its destination is among the targets of its start, so the two
cannot disagree. Every refusal (a bad square name, a start that is empty or holds an enemy piece, a destination that
is not a target) returns `False` before `place` runs and before the turn changes, so a refused attempt changes
nothing. In the example, `c1-g5` is refused because both diagonals of the bishop on c1 begin with a white pawn, on
b2 and d2, so the bishop has no targets; `f7-e8` is refused because `capturable` rejects the king on e8.

**Cost.** A move list looks at the 64 cells and at most 27 targets per piece: no piece reaches more cells than a
queen on one of the four centre cells of an empty board, which reaches 27.

```python
import re

FILES = "abcdefgh"
EMPTY = "."
INITIAL = ["RNBQKBNR", "PPPPPPPP"] + [EMPTY * 8] * 4 + ["pppppppp", "rnbqkbnr"]  # ranks 1 to 8
rook_directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]
bishop_directions = [(1, 1), (1, -1), (-1, 1), (-1, -1)]
knight_jumps = [(1, 2), (2, 1), (2, -1), (1, -2), (-1, -2), (-2, -1), (-2, 1), (-1, 2)]
# piece letter -> (its steps, whether it slides along them)
piece_steps = {"N": (knight_jumps, False), "B": (bishop_directions, True), "R": (rook_directions, True),
               "Q": (rook_directions + bishop_directions, True), "K": (rook_directions + bishop_directions, False)}


def to_cell(square: str) -> tuple[int, int] | None:
    """The cell (r, c) of a square, r = rank - 1 and c = file index, e.g. (1, 4) for e2; None for a bad name."""
    if len(square) != 2 or square[0] not in FILES or square[1] not in "12345678":
        return None
    return int(square[1]) - 1, FILES.index(square[0])


def to_square(r: int, c: int) -> str:
    """The square name of cell (r, c), e.g. "e2" for (1, 4)."""
    return FILES[c] + str(r + 1)


def on_board(r: int, c: int) -> bool:
    """True if cell (r, c) lies on the 8x8 board."""
    return 0 <= r < 8 and 0 <= c < 8


def fen_placement(board: list[list[str]]) -> str:
    """The FEN placement string of board, from rank 8 down to rank 1."""
    ranks = ("".join(board[r]) for r in range(7, -1, -1))  # FEN starts with rank 8
    return "/".join(re.sub(r"\.+", lambda m: str(len(m.group())), rank) for rank in ranks)


def piece_targets(board: list[list[str]], r: int, c: int) -> list[tuple[int, int]]:
    """The cells the piece on (r, c) may move to by the rules of Part 1."""
    piece = board[r][c]
    white = piece.isupper()

    def capturable(target: str) -> bool:
        """True if target holds an enemy piece other than a king."""
        return target != EMPTY and target.isupper() != white and target not in "Kk"  # warning: never a king

    targets = []
    if piece in "Pp":
        dr = 1 if white else -1  # forward is up the ranks for White
        if board[r + dr][c] == EMPTY:  # a pawn never stands on the last rank, so r + dr is on the board
            targets.append((r + dr, c))
            if r == (1 if white else 6) and board[r + 2 * dr][c] == EMPTY:
                targets.append((r + 2 * dr, c))  # warning: both cells in front must be empty
        for dc in (-1, 1):
            if on_board(r + dr, c + dc) and capturable(board[r + dr][c + dc]):
                targets.append((r + dr, c + dc))  # a pawn moves diagonally only to capture
        return targets
    steps, slides = piece_steps[piece.upper()]
    for dr, dc in steps:
        nr, nc = r + dr, c + dc
        while on_board(nr, nc):
            if board[nr][nc] == EMPTY or capturable(board[nr][nc]):
                targets.append((nr, nc))
            if board[nr][nc] != EMPTY or not slides:
                break  # warning: a sliding piece stops at the first occupied cell
            nr, nc = nr + dr, nc + dc
    return targets


def place(board: list[list[str]], src: tuple[int, int], dst: tuple[int, int]) -> None:
    """Moves the piece on src to dst, removing what stood there; a pawn on the last rank becomes a queen."""
    (r, c), (nr, nc) = src, dst
    piece = board[r][c]
    if piece in "Pp" and nr in (0, 7):
        piece = "Q" if piece == "P" else "q"
    board[nr][nc], board[r][c] = piece, EMPTY


class BasicChess:
    """Part 1: the movement and capture rules; check plays no role."""

    def __init__(self) -> None:
        """A game in the initial position, White to move."""
        self.board = [list(rank) for rank in INITIAL]  # board[r][c]: r = rank - 1, c = file index
        self.white_to_move = True

    def turn(self) -> str:
        """The side to move, "white" or "black"."""
        return "white" if self.white_to_move else "black"

    def placement(self) -> str:
        """The FEN placement of the current position."""
        return fen_placement(self.board)

    def _own(self, cell: tuple[int, int]) -> bool:
        """True if cell holds a piece of the side to move."""
        piece = self.board[cell[0]][cell[1]]
        return piece != EMPTY and piece.isupper() == self.white_to_move

    def legal_moves(self) -> list[tuple[str, str]]:
        """Every legal move of the side to move as a (start, destination) pair, sorted."""
        return sorted((to_square(r, c), to_square(*dst)) for r in range(8) for c in range(8)
                      if self._own((r, c)) for dst in piece_targets(self.board, r, c))

    def move(self, src: str, dst: str) -> bool:
        """Plays the move from src to dst and returns True if it is legal;
        otherwise returns False and changes neither the board nor the turn."""
        src_cell, dst_cell = to_cell(src), to_cell(dst)
        if src_cell is None or dst_cell is None or not self._own(src_cell):
            return False  # warning: an illegal attempt changes neither the board nor the turn
        if dst_cell not in piece_targets(self.board, *src_cell):
            return False
        place(self.board, src_cell, dst_cell)
        self.white_to_move = not self.white_to_move
        return True
```

### Part 2

**The idea.** A move is legal when it is legal in Part 1 and the mover's king is not in check after it. So `_safe`
plays the move on a copy of the board (`[row[:] for row in self.board]`) with `place` and asks `in_check` about the
mover. `in_check` finds the king by scanning the board, where it always is, since a king is never captured, and asks
`attacked` whether an enemy piece attacks its cell. Most of the work is in answering that question quickly.

**Looking outward from the cell.** To learn whether Black attacks a cell `y`, we could generate the moves of every
black piece. We do not need to, because attacks are symmetric: every step set (`knight_jumps`, the king's steps,
`rook_directions`, `bishop_directions`) contains the reverse `(-dr, -dc)` of each of its steps, so a knight on `x`
attacks `y` exactly when a knight on `y` would attack `x`. The same holds for the king, and for the rook, the bishop
and the queen along a line, since the cells between `x` and `y` are the same seen from either end. Only the pawn
breaks the symmetry, because it attacks forward only: a white pawn that attacks `(r, c)` stands one rank lower, on
`(r - 1, c - 1)` or `(r - 1, c + 1)`, and a black pawn one rank higher. So `attacked(board, r, c, by_white)` looks
outward from `(r, c)` once:

1. at the two cells from which a pawn of the attacking side would attack `(r, c)`;
2. at the eight cells a knight's jump away;
3. along the eight lines (ranks, files and diagonals). The enemy king attacks if it stands on the first cell of a
   line. Otherwise the empty cells are skipped and the first piece decides: a rook or a queen on a rank or a file,
   or a bishop or a queen on a diagonal, attacks; any other piece blocks the line.

**The example.** After `e2-e4 e7-e5 g1-f3 d7-d6 f1-b5`, `attacked` looks from e8 along the diagonal toward a4: d7
and c6 are empty, since the pawn went to d6, and the first piece is the bishop on b5, so Black is in check. Of
Black's 31 moves by the rules of Part 1, `_safe` keeps the six of the statement: five put a piece on c6 or d7,
between the bishop and the king, and `e8-e7` steps off the diagonal. Once the knight stands on c6, `c6-d4` is
refused, because on the copy the diagonal is open again.

**`status`** combines `in_check` with whether `_moves()` is empty, as in the four cases of the statement. In the
second example the queen on h4 attacks e1 across g3 and f2, and none of White's 19 moves by the rules of Part 1
passes `_safe`, so it is checkmate. Nothing special is needed once the game is over: `move` accepts exactly the
moves that `_moves` lists, the targets of Part 1 that pass `_safe`, so when there are none, every attempt is
refused.

**Cost.** A move list tries every move of Part 1 on a copy. Each try copies 64 cells, scans at most 64 to find the
king, and reads 2 + 8 cells in `attacked` plus at most 27 on the lines, since the eight lines from a cell hold at
most 27 cells (the queen's maximum of Part 1). That is a constant per candidate move, and a position has a few dozen
of them.

```python
def attacked(board: list[list[str]], r: int, c: int, by_white: bool) -> bool:
    """True if a piece of the side by_white attacks the cell (r, c)."""
    # pawns aside, a piece attacks (r, c) from exactly the cells that a piece of its kind on (r, c) would attack,
    # so we look outward from (r, c) once instead of generating the moves of every enemy piece
    pawn, knight, bishop, rook, queen, king = "PNBRQK" if by_white else "pnbrqk"
    pr = r - 1 if by_white else r + 1  # warning: a white pawn attacks upwards, so it stands one rank lower
    if any(on_board(pr, c + dc) and board[pr][c + dc] == pawn for dc in (-1, 1)):
        return True
    if any(on_board(r + dr, c + dc) and board[r + dr][c + dc] == knight for dr, dc in knight_jumps):
        return True
    for dr, dc in rook_directions + bishop_directions:
        sliders = (rook, queen) if dr == 0 or dc == 0 else (bishop, queen)
        nr, nc = r + dr, c + dc
        if on_board(nr, nc) and board[nr][nc] == king:
            return True
        while on_board(nr, nc) and board[nr][nc] == EMPTY:
            nr, nc = nr + dr, nc + dc
        if on_board(nr, nc) and board[nr][nc] in sliders:  # the first piece on the line decides
            return True
    return False


def in_check(board: list[list[str]], white: bool) -> bool:
    """True if the king of side white is attacked by an enemy piece."""
    king = "K" if white else "k"
    r, c = next((r, c) for r in range(8) for c in range(8) if board[r][c] == king)
    return attacked(board, r, c, not white)


class LegalChess:
    """Part 2: Part 1 plus the check rule, checkmate and stalemate."""

    def __init__(self) -> None:
        self.board = [list(rank) for rank in INITIAL]
        self.white_to_move = True

    def turn(self) -> str:
        return "white" if self.white_to_move else "black"

    def placement(self) -> str:
        return fen_placement(self.board)

    def _own(self, cell: tuple[int, int]) -> bool:
        """True if cell holds a piece of the side to move."""
        piece = self.board[cell[0]][cell[1]]
        return piece != EMPTY and piece.isupper() == self.white_to_move

    def _safe(self, src: tuple[int, int], dst: tuple[int, int]) -> bool:
        """True if the mover's king is not in check after the move."""
        after = [row[:] for row in self.board]  # we play the move on a copy of the board
        place(after, src, dst)
        return not in_check(after, self.white_to_move)

    def _moves(self) -> list[tuple[tuple[int, int], tuple[int, int]]]:
        """All legal (src, dst) cell pairs for the side to move."""
        return [((r, c), dst) for r in range(8) for c in range(8) if self._own((r, c))
                for dst in piece_targets(self.board, r, c) if self._safe((r, c), dst)]

    def legal_moves(self) -> list[tuple[str, str]]:
        return sorted((to_square(*src), to_square(*dst)) for src, dst in self._moves())

    def move(self, src: str, dst: str) -> bool:
        """Plays the move from src to dst and returns True if legal and own king stays out of check;
        otherwise returns False and changes neither the board nor the turn."""
        src_cell, dst_cell = to_cell(src), to_cell(dst)
        if src_cell is None or dst_cell is None or not self._own(src_cell):
            return False
        if dst_cell not in piece_targets(self.board, *src_cell) or not self._safe(src_cell, dst_cell):
            return False
        place(self.board, src_cell, dst_cell)
        self.white_to_move = not self.white_to_move
        return True

    def status(self) -> str:
        """The state of the game for the side to move: "checkmate", "stalemate", "check" or "ongoing"."""
        check = in_check(self.board, self.white_to_move)
        if self._moves():
            return "check" if check else "ongoing"
        return "checkmate" if check else "stalemate"  # warning: no legal move without check is a draw
```

### Part 3

**The idea.** Castling and en passant depend on the history of the game, not only on the board, so `Chess` keeps
two more pieces of state, which every move updates and the move generator reads.

**Castling rights.** `rights` holds the letters of `KQkq` whose castling the history still allows. A right ends as
soon as a move starts or ends on the king's home cell or on that rook's home cell (`rights_lost`). This one rule
covers the three ways to lose a right: the king's first move starts on its home cell, so does the rook's first move,
and a capture of the rook on its home cell ends there. So while a right is alive, the king and that rook still stand
on their home cells, and `_targets` need not look for them.

**En passant cell.** `en_passant` is the cell a pawn crossed with a double step on the last move, or `None`. `move`
sets it after a double step and clears it after every other move, so the capture is possible on the very next move
only. The cell is one diagonal step ahead of exactly the enemy pawns that stand beside the pawn that moved, the
pawns allowed to capture it, so `_targets` can offer it to every pawn.

**`_targets(r, c)`** adds to the targets of Part 1:

- for a pawn, the diagonal step onto the en passant cell;
- for a king, each castling of `castle_rules` whose right is alive, whose `between` files are empty and whose
  `crossed` files (the cell the king stands on, the cell it crosses and the cell it lands on) are not attacked. On
  the queen side, `between` holds the files b, c and d but `crossed` only e, d and c, so b1 must be empty but may be
  attacked.

**`_place`** adds the side effects to `place`. An en passant capture also removes the captured pawn, which stands on
the target's file but on the capturing pawn's rank (`board[r][nc]`), not on the target cell. Castling, the only king
move of two files, puts the rook on the cell the king crossed.

**`move`** checks the attempt as in Part 2 with `_targets`, notes whether it is a double step before the board
changes, plays it with `_place`, and then updates `rights` and `en_passant`.

**Check.** `_safe` plays the whole move with `_place` on the copy. This matters for en passant, the only capture
that takes a piece from a cell other than the destination: if the two pawns are the only pieces on their rank
between the king and an enemy rook or queen, the capture takes both off the rank, the copy shows the king attacked,
and the capture is refused.

The example of the statement, with the state after each attempt:

```text
move     result   en passant cell   rights
e2-e4    played   e3                KQkq
g8-f6    played   -                 KQkq
e4-e5    played   -                 KQkq
d7-d5    played   d6                KQkq
e5-d6    played   -                 KQkq    en passant: the pawn on d5 is removed
c7-d6    played   -                 KQkq
g1-f3    played   -                 KQkq
c8-g4    played   -                 KQkq
e1-g1    refused  -                 KQkq    f1, between the king and the rook, holds the bishop
f1-e2    played   -                 KQkq
b8-c6    played   -                 KQkq
e1-g1    played   -                 kq      castling: the rook jumps from h1 to f1; the move starts on e1
```

```python
# castling right -> (the file the king goes to, the files between king and rook,
# the files the king stands on, crosses and reaches, none of which may be attacked)
castle_rules = {"K": (6, (5, 6), (4, 5, 6)), "Q": (2, (1, 2, 3), (4, 3, 2))}
# a move that starts or ends on one of these cells ends the castling rights listed for it
rights_lost = {(0, 4): "KQ", (0, 7): "K", (0, 0): "Q", (7, 4): "kq", (7, 7): "k", (7, 0): "q"}


class Chess:
    """Part 3: Part 2 plus castling and en passant."""

    def __init__(self) -> None:
        self.board = [list(rank) for rank in INITIAL]
        self.white_to_move = True
        self.rights = set("KQkq")  # the castling rights still alive
        self.en_passant = None  # the cell a pawn crossed with a double step on the last move, if any

    def turn(self) -> str:
        return "white" if self.white_to_move else "black"

    def placement(self) -> str:
        return fen_placement(self.board)

    def _own(self, cell: tuple[int, int]) -> bool:
        """True if cell holds a piece of the side to move."""
        piece = self.board[cell[0]][cell[1]]
        return piece != EMPTY and piece.isupper() == self.white_to_move

    def _targets(self, r: int, c: int) -> list[tuple[int, int]]:
        """The cells the piece on (r, c) may move to, including en passant and castling."""
        targets = piece_targets(self.board, r, c)
        piece = self.board[r][c]
        white = piece.isupper()
        if piece in "Pp":
            dr = 1 if white else -1
            targets += [(r + dr, c + dc) for dc in (-1, 1) if (r + dr, c + dc) == self.en_passant]
        if piece in "Kk":
            # a live right means that the king and that rook still stand on their home cells
            for right, (to_c, between, crossed) in castle_rules.items():
                if (right if white else right.lower()) in self.rights \
                        and all(self.board[r][x] == EMPTY for x in between) \
                        and not any(attacked(self.board, r, x, not white) for x in crossed):
                    targets.append((r, to_c))  # warning: b1 must be empty for c1, but it may be attacked
        return targets

    def _place(self, board: list[list[str]], src: tuple[int, int], dst: tuple[int, int]) -> None:
        """Moves the piece on src to dst on board, handling promotion, en passant capture and castling."""
        (r, c), (nr, nc) = src, dst
        if board[r][c] in "Pp" and dst == self.en_passant:
            board[r][nc] = EMPTY  # warning: the captured pawn stands beside the target cell, not on it
        if board[r][c] in "Kk" and abs(nc - c) == 2:  # castling: the rook jumps to the cell the king crossed
            rook_c = 7 if nc == 6 else 0
            board[r][(c + nc) // 2], board[r][rook_c] = board[r][rook_c], EMPTY
        place(board, src, dst)

    def _safe(self, src: tuple[int, int], dst: tuple[int, int]) -> bool:
        """True if the mover's king is not in check after the move."""
        after = [row[:] for row in self.board]
        self._place(after, src, dst)  # the whole move, so an en passant capture that opens a rank is caught
        return not in_check(after, self.white_to_move)

    def _moves(self) -> list[tuple[tuple[int, int], tuple[int, int]]]:
        """All legal (src, dst) cell pairs for the side to move."""
        return [((r, c), dst) for r in range(8) for c in range(8) if self._own((r, c))
                for dst in self._targets(r, c) if self._safe((r, c), dst)]

    def legal_moves(self) -> list[tuple[str, str]]:
        return sorted((to_square(*src), to_square(*dst)) for src, dst in self._moves())

    def move(self, src: str, dst: str) -> bool:
        """Plays src to dst (updating castling rights and en passant) and returns True if legal;
        otherwise returns False and leaves all game state unchanged."""
        src_cell, dst_cell = to_cell(src), to_cell(dst)
        if src_cell is None or dst_cell is None or not self._own(src_cell):
            return False
        if dst_cell not in self._targets(*src_cell) or not self._safe(src_cell, dst_cell):
            return False
        double_step = self.board[src_cell[0]][src_cell[1]] in "Pp" and abs(dst_cell[0] - src_cell[0]) == 2
        self._place(self.board, src_cell, dst_cell)
        self.rights -= set(rights_lost.get(src_cell, "") + rights_lost.get(dst_cell, ""))
        self.en_passant = ((src_cell[0] + dst_cell[0]) // 2, src_cell[1]) if double_step else None
        self.white_to_move = not self.white_to_move
        return True

    def status(self) -> str:
        """The state of the game for the side to move: "checkmate", "stalemate", "check" or "ongoing"."""
        check = in_check(self.board, self.white_to_move)
        if self._moves():
            return "check" if check else "ongoing"
        return "checkmate" if check else "stalemate"
```

### Follow-ups

- Promotion to a chosen piece: `move(src, dst, promotion="q")`, and `legal_moves` lists the four choices.
- Draws by rule: threefold repetition (count positions keyed by placement, side to move, castling rights and en
  passant cell), the fifty-move rule (a counter that pawn moves and captures reset), and insufficient material.
- `undo()`: keep a stack of the move, the captured piece, and the previous rights and en passant cell; a search can
  then make and unmake moves instead of copying the board.
- Standard notation in and out: a whole position as FEN, or moves in algebraic notation such as `Nbd7` and `exd6`,
  which uses `legal_moves` to find the one piece that can make the move.
- Speed: keep track of the two kings, find the pinned pieces once per position instead of trying every move on a
  copy, or store the board as *bitboards*, one 64-bit integer per kind of piece.

<details>
<summary>Checks (runnable)</summary>

```python
import copy
import random
from collections import Counter


def play(game, moves: str) -> list[bool]:
    """Attempts the moves "e2-e4 e7-e5 ..." in order and returns what move() returned for each."""
    return [game.move(*m.split("-")) for m in moves.split()]


START = "rnbqkbnr/pppppppp/8/8/8/8/PPPPPPPP/RNBQKBNR"

# --- Part 1: the example of the statement, illegal attempts that change nothing, promotion ---
g = BasicChess()
assert g.placement() == START and g.turn() == "white" and len(g.legal_moves()) == 20
assert play(g, "e2-e4 e4-e5 e7-e5 d1-h5 b8-c6 c1-g5 f1-c4 g8-f6 h5-f7 a7-a6 f7-e8") == \
    [True, False, True, True, True, False, True, True, True, True, False]
assert g.turn() == "white" and g.placement() == "r1bqkb1r/1ppp1Qpp/p1n2n2/4p3/2B1P3/8/PPPP1PPP/RNB1K1NR"
g = BasicChess()
for src, dst in [("e2", "e2"), ("e3", "e4"), ("e7", "e5"), ("e2", "e5"), ("e2", "d3"), ("a1", "a2"),
                 ("b1", "d2"), ("e2", "E4"), ("i2", "i4"), ("e2", ""), ("e2", "e4 "), ("e2e4", "")]:
    assert g.move(src, dst) is False                       # the attempt is illegal ...
assert g.placement() == START and g.turn() == "white"     # ... and changes nothing
assert play(g, "b1-c3 e7-e5 c2-c4 c2-c3 e2-e4 e5-e4 e5-e6") == [True, True, False, False, True, False, False]
g = BasicChess()                                           # a promotion that captures a rook
assert all(play(g, "h2-h4 g7-g5 h4-g5 h7-h6 g5-h6 f8-g7 h6-g7 g8-f6 g7-h8"))
assert g.placement() == "rnbqk2Q/pppppp2/5n2/8/8/8/PPPPPPP1/RNBQKBNR"

# --- Part 2: the examples, the mate of Part 1, a mate by Black, the shortest known stalemate (19 plies) ---
g = LegalChess()
assert all(play(g, "e2-e4 e7-e5 g1-f3 d7-d6 f1-b5")) and g.status() == "check"
assert g.legal_moves() == [("b8", "c6"), ("b8", "d7"), ("c7", "c6"), ("c8", "d7"), ("d8", "d7"), ("e8", "e7")]
assert play(g, "a7-a6 b8-c6 b1-c3 c6-d4") == [False, True, True, False] and g.status() == "ongoing"
g = LegalChess()
assert all(play(g, "e2-e4 e7-e5 d1-h5 b8-c6 f1-c4 g8-f6 h5-f7"))
assert g.status() == "checkmate" and g.legal_moves() == [] and g.move("a7", "a6") is False
g = LegalChess()
assert all(play(g, "f2-f3 e7-e5 g2-g4 d8-h4")) and g.status() == "checkmate" and g.legal_moves() == []
assert g.turn() == "white" and g.move("e1", "f2") is False
STALEMATE = ("e2-e3 a7-a5 d1-h5 a8-a6 h5-a5 h7-h5 h2-h4 a6-h6 a5-c7 f7-f6 "
             "c7-d7 e8-f7 d7-b7 d8-d3 b7-b8 d3-h7 b8-c8 f7-g6 c8-e6")
for cls in (LegalChess, Chess):
    g = cls()
    assert all(play(g, STALEMATE)) and g.status() == "stalemate" and g.legal_moves() == []

# --- Part 3: the example, a crossed square under attack, an expired en passant, a pinned en passant,
# queen-side castling with b1 attacked, a king that went away and came back, a rook captured at home ---
g = Chess()
assert play(g, "e2-e4 g8-f6 e4-e5 d7-d5 e5-d6 c7-d6 g1-f3 c8-g4 e1-g1 f1-e2 b8-c6 e1-g1") == \
    [True] * 8 + [False] + [True] * 3
assert g.placement() == "r2qkb1r/pp2pppp/2np1n2/8/6b1/5N2/PPPPBPPP/RNBQ1RK1"
g = Chess()   # the bishop on a6 attacks f1 until d2-d3 closes the diagonal; e5-d6 comes one move too late
assert play(g, "e2-e4 b7-b6 e4-e5 d7-d5 g2-g3 c8-a6 e5-d6 f1-g2 b8-c6 g1-f3 g8-h6 e1-g1 d2-d3 e7-e6 e1-g1") == \
    [True] * 6 + [False] + [True] * 4 + [False] + [True] * 3
g = Chess()   # the queen on a5 and the king on h5 share rank 5: en passant would take both pawns off it
assert all(play(g, "e2-e4 c7-c6 e1-e2 d8-a5 e2-f3 a7-a6 f3-g4 b7-b6 e4-e5 h7-h6 g4-h5 d7-d5"))
assert ("e5", "d6") not in g.legal_moves() and g.move("e5", "d6") is False
g = Chess()   # the bishop on f5 attacks b1, which the king does not cross
assert all(play(g, "d2-d4 d7-d5 c1-f4 c8-f5 b1-a3 e7-e6 d1-d2 g8-f6 c2-c4 f8-e7 e1-c1"))
assert g.placement() == "rn1qk2r/ppp1bppp/4pn2/3p1b2/2PP1B2/N7/PP1QPPPP/2KR1BNR"
g = Chess()
assert play(g, "e2-e4 e7-e5 g1-f3 b8-c6 f1-c4 g8-f6 e1-e2 f8-c5 e2-e1 d7-d6 e1-g1") == [True] * 10 + [False]
g = Chess()   # the bishop takes the rook on h1: f1 and g1 are empty and safe, but that right is gone
assert all(play(g, "g2-g4 b7-b6 g1-h3 c8-b7 e2-e3 b7-h1 f1-c4 a7-a6"))
assert ("e1", "f1") in g.legal_moves() and ("e1", "g1") not in g.legal_moves()


# --- perft: the number of move sequences of a given length from the initial position, published as
# 20, 400, 8902, 197281; Part 1 agrees only up to depth 3, since the earliest check comes on the third move ---
def perft(game, depth: int) -> int:
    moves = game.legal_moves()
    if depth == 1:
        return len(moves)
    total = 0
    for src, dst in moves:
        child = copy.deepcopy(game)
        child.move(src, dst)
        total += perft(child, depth - 1)
    return total


assert [perft(BasicChess(), depth) for depth in (1, 2, 3)] == [20, 400, 8902]
for cls in (LegalChess, Chess):
    assert [perft(cls(), depth) for depth in (1, 2, 3, 4)] == [20, 400, 8902, 197281]

# --- an independent model written from the statement: a dict from square names to pieces,
# and a direct test, for one pair of squares at a time, of whether a piece may go from one to the other ---
SQUARES = [f + r for f in "abcdefgh" for r in "12345678"]


def coords(s: str) -> tuple[int, int]:
    return "abcdefgh".index(s[0]), int(s[1])


def clear_between(board: dict, s: str, t: str) -> bool:
    """True if every square strictly between s and t, which share a line, is empty."""
    (f1, r1), (f2, r2) = coords(s), coords(t)
    n = max(abs(f2 - f1), abs(r2 - r1))
    return all("abcdefgh"[f1 + (f2 - f1) // n * k] + str(r1 + (r2 - r1) // n * k) not in board for k in range(1, n))


def hits(board: dict, s: str, t: str) -> bool:
    """True if the piece on s attacks t, i.e. could capture a piece standing there."""
    (f1, r1), (f2, r2) = coords(s), coords(t)
    df, dr, kind = f2 - f1, r2 - r1, board[s].upper()
    if kind == "P":
        return abs(df) == 1 and dr == (1 if board[s].isupper() else -1)
    if kind == "N":
        return sorted([abs(df), abs(dr)]) == [1, 2]
    if kind == "K":
        return max(abs(df), abs(dr)) == 1
    straight, diagonal = (df == 0) != (dr == 0), abs(df) == abs(dr) > 0
    return (straight and kind in "RQ" or diagonal and kind in "BQ") and clear_between(board, s, t)


def model_in_check(board: dict, white: bool) -> bool:
    king = next(s for s, p in board.items() if p == ("K" if white else "k"))
    return any(hits(board, s, king) for s, p in board.items() if p.isupper() != white)


def model_start() -> tuple:
    board = {}
    for i, f in enumerate("abcdefgh"):
        board[f + "1"], board[f + "2"], board[f + "7"], board[f + "8"] = "RNBQKBNR"[i], "P", "p", "rnbqkbnr"[i]
    return board, True, frozenset(), None  # board, White to move, squares ever moved from or to, en passant square


def model_play(pos: tuple, s: str, t: str) -> tuple:
    board, white, touched, ep = dict(pos[0]), pos[1], pos[2], pos[3]
    p = board.pop(s)
    if p in "Pp" and t == ep:
        del board[t[0] + s[1]]
    if p in "Kk" and s[0] == "e" and t[0] in "cg":
        rook_from, rook_to = ("h", "f") if t[0] == "g" else ("a", "d")
        board[rook_to + s[1]] = board.pop(rook_from + s[1])
    board[t] = ("Q" if white else "q") if p in "Pp" and t[1] in "18" else p
    double_step = p in "Pp" and abs(int(t[1]) - int(s[1])) == 2
    return board, not white, touched | {s, t}, s[0] + str((int(s[1]) + int(t[1])) // 2) if double_step else None


def model_moves(pos: tuple, part: int) -> list[tuple[str, str]]:
    board, white, touched, ep = pos
    out = []
    for s in [s for s, p in board.items() if p.isupper() == white]:
        (f1, r1), d = coords(s), 1 if white else -1
        for t in SQUARES:
            if t in board and (board[t].isupper() == white or board[t] in "Kk"):
                continue
            if board[s] not in "Pp":
                ok = hits(board, s, t)
            else:
                f2, r2 = coords(t)
                ok = f1 == f2 and t not in board and (r2 - r1 == d or r2 - r1 == 2 * d and r1 == (2 if white else 7)
                                                      and clear_between(board, s, t)) \
                    or hits(board, s, t) and (t in board or part == 3 and t == ep)
            if ok:
                out.append((s, t))
    if part == 3:
        rank = "1" if white else "8"
        for rook, empty, safe, to in (("h", "fg", "efg", "g"), ("a", "bcd", "edc", "c")):
            if not touched & {"e" + rank, rook + rank} and all(x + rank not in board for x in empty) and not any(
                    hits(board, s, x + rank) for s, p in board.items() if p.isupper() != white for x in safe):
                out.append(("e" + rank, to + rank))
    if part >= 2:
        out = [(s, t) for s, t in out if not model_in_check(model_play(pos, s, t)[0], white)]
    return sorted(out)


def model_placement(board: dict) -> str:
    rows = []
    for r in "87654321":
        row, run = "", 0
        for f in "abcdefgh":
            if f + r in board:
                row, run = row + (str(run) if run else "") + board[f + r], 0
            else:
                run += 1
        rows.append(row + (str(run) if run else ""))
    return "/".join(rows)


# --- random games: after every ply the moves, the status and the placement agree with the model,
# and random attempts that the model rejects change nothing ---
OPENING = "e2-e4 e7-e5 g1-f3 g8-f6 f1-c4 f8-c5 b1-c3 b8-c6 d2-d3 d7-d6 c1-g5 c8-g4 d1-d2 d8-d7".split()


def cross_check(cls, part: int, n_games: int, max_plies: int, seed: int) -> Counter:
    rng = random.Random(seed)
    seen = Counter()
    for game_index in range(n_games):
        game, pos = cls(), model_start()
        opening = OPENING if game_index % 2 else []        # every other game first clears both back ranks
        for ply in range(max_plies):
            board, white, touched, ep = pos
            moves = model_moves(pos, part)
            assert game.legal_moves() == moves, (cls.__name__, model_placement(board))
            if part >= 2:
                check = model_in_check(board, white)
                status = ("check" if check else "ongoing") if moves else ("checkmate" if check else "stalemate")
                assert game.status() == status
                seen[status] += 1
            for _ in range(2):
                src, dst = rng.choice(SQUARES), rng.choice(SQUARES + ["e9", "i1", "E2", ""])
                if (src, dst) not in moves:
                    before = (game.placement(), game.turn())
                    assert game.move(src, dst) is False and (game.placement(), game.turn()) == before
            rank = "1" if white else "8"
            seen["castle refused"] += part == 3 and sum(
                not touched & {"e" + rank, rook + rank} and all(x + rank not in board for x in empty)
                and ("e" + rank, to + rank) not in moves for rook, empty, to in (("h", "fg", "g"), ("a", "bcd", "c")))
            if not moves:
                break
            castles = [m for m in moves if board[m[0]] in "Kk" and m[0][0] == "e" and m[1][0] in "cg"]
            en_passants = [m for m in moves if board[m[0]] in "Pp" and m[1] == ep]
            promotions = [m for m in moves if board[m[0]] in "Pp" and m[1][1] in "18"]
            # a double step that lands beside an enemy pawn gives the other side an en passant capture
            beside = [m for m in moves if board[m[0]] in "Pp" and abs(int(m[1][1]) - int(m[0][1])) == 2
                      and any(board.get(f + m[1][1]) == ("p" if white else "P") for f in "abcdefgh"
                              if abs(ord(f) - ord(m[1][0])) == 1)]
            special = en_passants + promotions + beside
            if ply < len(opening):
                src, dst = opening[ply].split("-")
            elif castles and rng.random() < 0.2:            # castling waits, so that attacks on its path build up
                src, dst = rng.choice(castles)
            else:
                src, dst = rng.choice(special) if special and rng.random() < 0.8 else rng.choice(moves)
            seen["castle"] += (src, dst) in castles
            seen["en passant"] += (src, dst) in en_passants and part == 3
            seen["promotion"] += (src, dst) in promotions
            assert game.move(src, dst) is True
            pos = model_play(pos, src, dst)
            assert game.placement() == model_placement(pos[0]) and game.turn() == ("white" if pos[1] else "black")
            seen["plies"] += 1
    return seen


for cls, part, n_games in ((BasicChess, 1, 10), (LegalChess, 2, 12), (Chess, 3, 24)):
    seen = cross_check(cls, part, n_games, 120, seed=part)
    print(f"part {part}:", {key: n for key, n in sorted(seen.items()) if n})
assert seen["castle"] > 5 and seen["castle refused"] > 5 and seen["en passant"] > 5 and seen["promotion"] > 5
```

</details>

</details>
