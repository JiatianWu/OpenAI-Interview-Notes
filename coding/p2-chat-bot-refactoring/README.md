# Chat Bot Refactoring

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Refactoring | ★★★☆☆ | Medium | SWE | refactoring, oop-design, dependency-injection, testing | 5 parts |
<!-- meta:end -->

## Problem

A chat service delivers every incoming message to a set of bots that react to slash commands. A
message has a sender name and a text. Sending a message first appends `"{sender}: {text}"` to a shared
log, then lets each bot look at the raw text and possibly append more lines to that same log. A command
is recognized only at the very start of the text, as the command word followed by one space (`/away `,
`/givetaco `, `/meet `); whitespace around the rest of the text is ignored. A user is *away* while the
service holds an *away reason* for them, a short text; a new reason replaces the old one, and nothing
else clears it. Three bots are registered.

**AwayBot**

- Recognizes `/away <reason>`, where `<reason>` is the rest of the text, stripped, and must not be
  empty.
- On a valid command, sets the sender's away reason and announces the sender and the reason.

**TacoBot**

- Recognizes `/givetaco @<name>` and `/givetaco @<name> <count>`. The text after `/givetaco ` is split
  at whitespace into one or two words. `<name>` is one or more characters right after the `@`, and
  `<count>` is one or more decimal digits spelling a number `>= 1`; without it the count is 1. Any
  other shape (no `@`, a bare `@`, count 0, a non-numeric count, a third word) is not a valid command.
- Keeps a running taco total per username, starting at 0.
- On a valid command, adds the count to the named user's total and announces the recipient, the count,
  the sender and the new total, with `1 taco` for one and `n tacos` for any other number.

**MeetBot**

- Recognizes `/meet <name>`, where `<name>` is the rest of the text, stripped, made of letters and
  digits only (no `@`), and different from the sender. Any other shape is not a valid command.
- On a valid command, and in this order:
  1. if `<name>` is away, the AwayBot line for `<name>` is added, stating their current reason, exactly
     as AwayBot announces it;
  2. the meeting gets the next room number, counting from 1, and MeetBot announces the sender, `<name>`
     and the room;
  3. the sender becomes away with the reason `in a meeting with <name>`, and `<name>` with the reason
     `in a meeting with <sender>`; this adds no line.

A command that fails its bot's validity rule above gets no response from any bot.

Here is the current implementation:

```python
away_reason = {}
taco_counts = {}
meetings = []
messages = []


def tacos(n):
    return str(n) + (" taco" if n == 1 else " tacos")


def handle_message(name, msg):
    messages.append(name + ": " + msg)

    # AwayBot logic
    if msg[:6] == "/away ":
        reason = msg[6:].strip()
        if reason != "":
            away_reason[name] = reason
            messages.append("AwayBot: " + name + " is away (" + reason + ")")

    # TacoBot logic
    if msg[:10] == "/givetaco ":
        args = msg[10:].split()
        if len(args) in (1, 2) and args[0][:1] == "@" and len(args[0]) > 1:
            if len(args) == 1 or (args[1].isdecimal() and int(args[1]) >= 1):
                if len(args) == 1:
                    count = 1
                else:
                    count = int(args[1])
                who = args[0][1:]
                if who not in taco_counts:
                    taco_counts[who] = 0
                taco_counts[who] += count
                messages.append(
                    "TacoBot: " + who + " received " + tacos(count) + " from " + name
                    + " (" + tacos(taco_counts[who]) + " in total)."
                )

    # MeetBot logic
    if msg[:6] == "/meet ":
        target = msg[6:].strip()
        if target.isalnum() and target != name:
            if target in away_reason:
                messages.append("AwayBot: " + target + " is away (" + away_reason[target] + ")")
            meetings.append((name, target))
            messages.append("MeetBot: " + name + " and " + target + " are meeting in room " + str(len(meetings)) + ".")
            away_reason[name] = "in a meeting with " + target
            away_reason[target] = "in a meeting with " + name
```

Its output on the script below is the reference for "unchanged behavior" in every part:

```python
SCRIPT = [
    ("Maya", "Morning all"),
    ("Theo", "/away dentist until noon"),
    ("Priya", "/givetaco @Noah"),
    ("Sana", "/givetaco @Noah 2"),
    ("Leo", "/givetaco @Priya 1"),
    ("Noah", "/meet Theo"),
    ("Maya", "/meet Priya"),
    ("Sana", "/meet Noah"),
    ("Leo", "/away   "),
    ("Leo", "/givetaco Noah"),
    ("Priya", "/givetaco @Noah 0"),
    ("Maya", "/meet Maya"),
    ("Theo", "/meet @Priya"),
    ("Kofi", "/givetaco @Theo 3 extra"),
    ("Priya", "/givetaco @Theo 1"),
]

for sender, text in SCRIPT:
    handle_message(sender, text)

EXPECTED_LOG = [
    "Maya: Morning all",
    "Theo: /away dentist until noon",
    "AwayBot: Theo is away (dentist until noon)",
    "Priya: /givetaco @Noah",
    "TacoBot: Noah received 1 taco from Priya (1 taco in total).",
    "Sana: /givetaco @Noah 2",
    "TacoBot: Noah received 2 tacos from Sana (3 tacos in total).",
    "Leo: /givetaco @Priya 1",
    "TacoBot: Priya received 1 taco from Leo (1 taco in total).",
    "Noah: /meet Theo",
    "AwayBot: Theo is away (dentist until noon)",
    "MeetBot: Noah and Theo are meeting in room 1.",
    "Maya: /meet Priya",
    "MeetBot: Maya and Priya are meeting in room 2.",
    "Sana: /meet Noah",
    "AwayBot: Noah is away (in a meeting with Theo)",
    "MeetBot: Sana and Noah are meeting in room 3.",
    "Leo: /away   ",
    "Leo: /givetaco Noah",
    "Priya: /givetaco @Noah 0",
    "Maya: /meet Maya",
    "Theo: /meet @Priya",
    "Kofi: /givetaco @Theo 3 extra",
    "Priya: /givetaco @Theo 1",
    "TacoBot: Theo received 1 taco from Priya (1 taco in total).",
]
assert messages == EXPECTED_LOG
```

### Part 1 — Reading the legacy code

Answer the following, each grounded in specific lines of the code above.

1. Trace the call for `("Noah", "/meet Theo")` in the script above. Which blocks of `handle_message`
   run, in what order, which block writes the line that starts with `AwayBot:`, and what is Theo's away
   reason after the call?
2. Give a concrete scenario where calling `handle_message` twice — from two separate test functions, in
   the same process — makes the second test's result depend on what the first one did, and name the
   line(s) responsible.
3. Suppose you add a fourth bot, `PingBot`, triggered by `/ping`. List every place in the file above you
   would have to touch, and explain what (if anything) stops two bots from silently claiming the same
   command prefix.
4. AwayBot is to store, next to each reason, whether the user set it themselves or a meeting did. Which
   lines outside the AwayBot block have to change, and what does that say about how MeetBot and AwayBot
   are coupled?
5. Line 25 tests the count with `str.isdecimal`. Give a `/givetaco` message that gives 3 tacos although
   its text contains no `3`, and say why this behavior must survive the refactoring below.

### Part 2 — A bot interface

Replace the single function with one class per bot behind a shared interface, and a room that
dispatches an incoming message to whichever registered bots want to see it. State that used to live in
a module-level variable — the away reasons, the taco totals, the meetings — must instead be handed to
each bot's constructor. MeetBot may use AwayBot only through methods of AwayBot, never through its
storage, and the AwayBot line that MeetBot adds must come from AwayBot.

```py
class ChatBot(ABC):
    def can_handle(self, sender: str, text: str) -> bool:
        """Whether this bot has anything to say about this message."""

    def handle(self, sender: str, text: str) -> list[str]:
        """The lines this bot appends to the log for this message."""


class ChatRoom:
    def register(self, bot: "ChatBot") -> None: ...
    def send(self, sender: str, text: str) -> list[str]:
        """Appends "sender: text", dispatches to every registered bot, returns the log."""


class AwayBot(ChatBot):
    def __init__(self, away_reason: dict[str, str]): ...
    def status_line(self, user: str) -> str | None:
        """The AwayBot line for user, or None if user is not away."""
    def set_away(self, user: str, reason: str) -> None: ...


class TacoBot(ChatBot):
    def __init__(self, taco_counts: dict[str, int]): ...


class MeetBot(ChatBot):
    def __init__(self, away_bot: AwayBot, meetings: list[tuple[str, str]]): ...
```

Implement these classes so that, for any sequence of `(sender, text)` pairs, a `ChatRoom` with the three
bots registered reproduces `handle_message`'s log line for line. There is no test suite to catch a
mismatch: check this yourself by running `SCRIPT` through both `handle_message` and your `ChatRoom`, and
diffing the two logs line by line, rather than reading the two code paths side by side and trusting they
agree.

### Part 3 — Mention replies

New rule: a *mention* is an `@` followed by one or more letters and digits, taken as far as they go,
and the name is those letters and digits. For every message, AwayBot adds the line it announces for each
away user mentioned in the text, once per user, in the order of their first mention. These lines come
right after the message's own line, before every other bot's line, and are decided before an `/away` or
`/meet` in the same message takes effect. MeetBot and TacoBot do not change, and a `/meet` keeps its
own AwayBot line, since `<name>` there carries no `@`.

On `SCRIPT` the log gains four lines, each right after the message named:

```text
after "Theo: /meet @Priya":             AwayBot: Priya is away (in a meeting with Maya)
after "Priya: /givetaco @Noah 0":       AwayBot: Noah is away (in a meeting with Sana)
after "Kofi: /givetaco @Theo 3 extra":  AwayBot: Theo is away (in a meeting with Noah)
after "Priya: /givetaco @Theo 1":       AwayBot: Theo is away (in a meeting with Noah)
```

*Variant.* In another version AwayBot also answers mentions in the lines other bots add, not only in the
users' messages.

### Part 4 — Multiple channels

The service now hosts several *channels*, each named by a string `channel_id`, and a message is sent to
exactly one of them. A channel exists from the first message sent to it. Each channel has its own log
and its own three bots with the rule of Part 3, and each channel's bots keep state of their own: the
away reasons (so a user is away only in the channel where they set a reason or had a meeting), the taco
totals and the meeting rooms, which are numbered from 1 in every channel. A message is seen only by the
bots of its channel, and nothing a bot does in one channel shows in another. Adding a channel changes no
bot class and no dispatch code, and a new bot type still joins by being added to the list of bots a
channel starts with.

```py
class ChatService:
    def __init__(self, make_bots: Callable[[], list[ChatBot]]):
        """make_bots() returns a new list of bots, with state of their own."""

    def send(self, channel_id: str, sender: str, text: str) -> list[str]:
        """Delivers the message to channel_id only, creating the channel on its first message;
        returns that channel's log."""

    def log(self, channel_id: str) -> list[str]:
        """The log of channel_id; empty for a channel that has not received a message."""
```

Example: the service receives the messages below in this order and ends with these two logs.

```py
CHANNEL_SCRIPT = [
    ("general", "Theo", "/away lunch"),
    ("random", "Noah", "/meet Theo"),
    ("general", "Noah", "/meet Theo"),
    ("random", "Priya", "/givetaco @Theo"),
    ("general", "Priya", "/givetaco @Theo 2"),
]
```

```text
general:
Theo: /away lunch
AwayBot: Theo is away (lunch)
Noah: /meet Theo
AwayBot: Theo is away (lunch)
MeetBot: Noah and Theo are meeting in room 1.
Priya: /givetaco @Theo 2
AwayBot: Theo is away (in a meeting with Noah)
TacoBot: Theo received 2 tacos from Priya (2 tacos in total).

random:
Noah: /meet Theo
MeetBot: Noah and Theo are meeting in room 1.
Priya: /givetaco @Theo
AwayBot: Theo is away (in a meeting with Noah)
TacoBot: Theo received 1 taco from Priya (1 taco in total).
```

### Part 5 — Testing

Using the standard library's `unittest` (plain functions with `assert` work too):

- Write unit tests for at least two of the three bots, each constructing only that bot's own
  dependencies (an explicit `dict`, an explicit `AwayBot`) without going through `ChatRoom`, covering at
  least one core rule and at least one input the bot is specified to ignore.
- Write one end-to-end test that builds a fresh `ChatRoom` with the three bots, replays `SCRIPT`, and
  asserts the resulting log equals `EXPECTED_LOG`.
- Write one test with two channels that fails if any bot state is shared between them.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Confirm three points with the interviewer: that a malformed command is silently ignored rather than
answered with an error; that nothing but a new reason changes a user's away status (no `/back`, no
expiry); and, for Part 4, that all bot state belongs to a single channel. All three are assumed below.
The legacy log is the specification, so the first goal is a refactoring that runs and reproduces it;
anything beyond that comes after.

### Part 1

1. Line 12 appends `"Noah: /meet Theo"`. The tests on lines 15 and 22 fail, line 40 matches, and on
   line 42 `"Theo"` is alphanumeric and is not the sender. Theo has had a reason since his `/away`, so
   line 44 appends `AwayBot: Theo is away (dentist until noon)`: a line signed by AwayBot but written
   by the MeetBot block, which repeats the format of line 19. Lines 45-46 announce room 1, and lines
   47-48 overwrite Theo's reason with `in a meeting with Noah`.
2. `taco_counts` (line 2) lives as long as the process, and lines 31-33 only ever add to it. A test
   that calls `handle_message("A", "/givetaco @X")` and expects the line to end in `(1 taco in total).`
   passes on its own, but fails after any earlier test that gave `X` a taco. The same holds for
   `meetings` (line 3), whose length is the room number, and for `messages` (line 4).
3. One change is always needed: a new `if msg[:6] == "/ping ":` block somewhere in lines 12-48, whose
   position decides where its lines appear; if it keeps state, also a new module-level variable next to
   lines 1-4. Nothing stops a collision: the prefixes on lines 15, 22 and 40 are string literals in
   separate `if` blocks, with no registry of prefixes in use, so a new block that also tested
   `"/meet "` would run alongside MeetBot's block without any error.
4. Lines 43-44 read `away_reason` and rebuild AwayBot's line, and lines 47-48 write `away_reason`.
   All of them change with the storage, although they belong to MeetBot: MeetBot depends on AwayBot's
   data layout and on its output format, not on an interface. The refactoring gives AwayBot two
   methods, `status_line` and `set_away`, and MeetBot calls only those.
5. `/givetaco @Kofi ٣`, with the Arabic-Indic digit three: `"٣".isdecimal()` is true and `int("٣")`
   is 3, so line 25 accepts it, line 29 reads the count 3 and line 33 adds it. The refactored log must equal the
   legacy log line for line, so Parts 2-4 keep `isdecimal`; accepting only ASCII digits would change the log and
   is a separate decision (see the follow-ups).

### Part 2

**The idea.** Each module-level variable becomes a constructor argument, and each `if` block becomes a class: the
block's test becomes the bot's `can_handle`, and its body becomes `handle`, which returns the lines instead of
appending them. AwayBot owns the away reasons and the format of its line; MeetBot receives the AwayBot of its room
in its constructor and calls `status_line` and `set_away`, so it neither reads the dict nor writes a line signed by
AwayBot.

**`ChatRoom.send`** appends `"{sender}: {text}"`, then asks every registered bot in registration order and appends
the lines of each bot whose `can_handle` is true. Registration order does not change the log here: none of
`/away `, `/givetaco ` and `/meet ` is a prefix of another, so a text starts with at most one of them, and at most
one bot answers a message.

**Parsing.** `after(prefix, text)` returns the rest of the text, stripped, when the text starts with the prefix,
and `None` otherwise; `startswith` is the legacy test `msg[:6] == "/away "` without the hand-counted length. Each
bot keeps its legacy validity rule:

- AwayBot's `can_handle` is `bool(after("/away ", text))`, false both for another command (`None`) and for an
  empty reason (`""`), like the legacy `if reason != ""`.
- TacoBot's `_gift(text)` returns `(recipient, count)`, or `None` when the text is not a valid gift, with the
  legacy checks in the legacy order; `can_handle` and `handle` both call it, so the parsing lives in one place.
  `split()` without an argument splits at any whitespace, like the legacy code, and `isdecimal` stays, for the
  reason in Part 1, question 5.
- MeetBot's `_target` returns the name when it is alphanumeric and not the sender, and `None` otherwise.

**`MeetBot.handle`** asks `status_line(target)` before it calls `set_away`. The other way round, the line would
announce the target as already in this meeting, even a target who was not away before. The room number is the
length of `meetings` once the meeting is appended, as in the legacy code.

The message `("Noah", "/meet Theo")` of `SCRIPT`, sent while Theo is away at the dentist:

```text
room.send("Noah", "/meet Theo")
  log gets "Noah: /meet Theo"
  AwayBot.can_handle -> False      the text does not start with "/away "
  TacoBot.can_handle -> False      nor with "/givetaco "
  MeetBot.can_handle -> True       _target gives "Theo"
  MeetBot.handle     -> ["AwayBot: Theo is away (dentist until noon)",
                         "MeetBot: Noah and Theo are meeting in room 1."]
  afterwards: Theo is away "in a meeting with Noah", Noah "in a meeting with Theo"
```

Running `SCRIPT` through a fresh room with the three bots gives `EXPECTED_LOG` line for line, and the checks below
also compare the room with `handle_message` on 30 random sequences of 400 messages each.

```python
from abc import ABC, abstractmethod


def after(prefix: str, text: str) -> str | None:
    """The stripped argument of a command, or None when text does not start with prefix."""
    return text[len(prefix):].strip() if text.startswith(prefix) else None


def n_tacos(n: int) -> str:
    """Formats n with singular 'taco' for 1 and plural 'tacos' otherwise."""
    return f"{n} taco" if n == 1 else f"{n} tacos"


class ChatBot(ABC):
    @abstractmethod
    def can_handle(self, sender: str, text: str) -> bool:
        """Whether this bot has anything to say about this message."""

    @abstractmethod
    def handle(self, sender: str, text: str) -> list[str]:
        """The lines this bot appends to the log for this message."""


class ChatRoom:
    def __init__(self):
        self.bots = []
        self.log = []

    def register(self, bot: "ChatBot") -> None:
        self.bots.append(bot)

    def send(self, sender: str, text: str) -> list[str]:
        """Appends "sender: text", dispatches to every registered bot, returns the log."""
        self.log.append(f"{sender}: {text}")
        for bot in self.bots:  # warning: registration order = order of the bots' lines
            if bot.can_handle(sender, text):
                self.log.extend(bot.handle(sender, text))
        return self.log


class AwayBot(ChatBot):
    def __init__(self, away_reason: dict[str, str]):
        self.away_reason = away_reason

    def status_line(self, user: str) -> str | None:
        """The AwayBot line for user, or None if user is not away."""
        reason = self.away_reason.get(user)
        return None if reason is None else f"AwayBot: {user} is away ({reason})"

    def set_away(self, user: str, reason: str) -> None:
        self.away_reason[user] = reason

    def can_handle(self, sender: str, text: str) -> bool:
        return bool(after("/away ", text))  # warning: an empty reason is no command

    def handle(self, sender: str, text: str) -> list[str]:
        self.set_away(sender, after("/away ", text))
        return [self.status_line(sender)]


class TacoBot(ChatBot):
    def __init__(self, taco_counts: dict[str, int]):
        self.taco_counts = taco_counts

    def _gift(self, text):
        """Parses a /givetaco command into (recipient, count), or returns None if invalid."""
        words = (after("/givetaco ", text) or "").split()  # warning: any whitespace separates the words
        if len(words) not in (1, 2) or not words[0].startswith("@") or len(words[0]) == 1:
            return None
        if len(words) == 1:
            return words[0][1:], 1
        # warning: isdecimal() also accepts non-ASCII digits, as the legacy code does
        return (words[0][1:], int(words[1])) if words[1].isdecimal() and int(words[1]) >= 1 else None

    def can_handle(self, sender: str, text: str) -> bool:
        return self._gift(text) is not None

    def handle(self, sender: str, text: str) -> list[str]:
        """Adds the gifted tacos to the recipient's total and returns TacoBot's announcement line."""
        recipient, count = self._gift(text)
        self.taco_counts[recipient] = self.taco_counts.get(recipient, 0) + count
        total = self.taco_counts[recipient]
        return [f"TacoBot: {recipient} received {n_tacos(count)} from {sender} ({n_tacos(total)} in total)."]


class MeetBot(ChatBot):
    def __init__(self, away_bot: AwayBot, meetings: list[tuple[str, str]]):
        self.away_bot = away_bot  # we use its methods only, never its dict
        self.meetings = meetings

    def _target(self, sender, text):
        """Returns the alphanumeric target username of a /meet command if distinct from sender, else None."""
        target = after("/meet ", text) or ""
        return target if target.isalnum() and target != sender else None

    def can_handle(self, sender: str, text: str) -> bool:
        return self._target(sender, text) is not None

    def handle(self, sender: str, text: str) -> list[str]:
        """Records the meeting in the next room, silently marks both users away, and returns the
        target's prior AwayBot line (if any) followed by MeetBot's room announcement."""
        target = self._target(sender, text)
        # first the target's away status, warning: before the meeting overwrites it
        status = self.away_bot.status_line(target)
        lines = [] if status is None else [status]
        # then the meeting, in the next room
        self.meetings.append((sender, target))
        lines.append(f"MeetBot: {sender} and {target} are meeting in room {len(self.meetings)}.")
        # then both are away, silently
        self.away_bot.set_away(sender, f"in a meeting with {target}")
        self.away_bot.set_away(target, f"in a meeting with {sender}")
        return lines
```

### Part 3

**The idea.** The new replies are AwayBot lines about AwayBot's own state, so `MentionAwayBot` subclasses Part 2's
`AwayBot` and adds code around `super()`; no other class changes.

**`mentions(text)`** finds each `@` with `text.find`, takes the letters and digits after it as far as they go
(`isalnum`), skips a bare `@` with no letter or digit after it, and keeps each name once, in the order of first
mention: `"hi @@Leo, @ @Theo and @Theo"` gives `["Leo", "Theo"]`.

**`can_handle`** is also true when the text mentions a user who is away (`_mentioned_away`). **`handle`** lists the
replies first and only then lets `super().handle` record the message's own `/away`, if it has one, so the replies
use the reasons from before the message.

**AwayBot first.** For the replies to come right after the message's own line, before every other bot's line,
`MentionAwayBot` must be the first bot registered; that is now a rule of the room, so the factory of Part 4 fixes
it in one place. A `/meet` still gets its target's line from `status_line`, on MeetBot's turn: a valid `/meet`
carries no `@`, so it never triggers a mention reply.

On `SCRIPT`, `("Theo", "/meet @Priya")` is ignored by MeetBot, since `@Priya` is not a name, but it mentions
Priya, who has been away since her meeting with Maya, so `MentionAwayBot` answers with
`AwayBot: Priya is away (in a meeting with Maya)`.

```python
def mentions(text: str) -> list[str]:
    """The names after each @, as far as letters and digits go, in order of first mention."""
    names = []
    i = text.find("@")
    while i != -1:
        j = i + 1
        while j < len(text) and text[j].isalnum():
            j += 1
        if j > i + 1 and text[i + 1:j] not in names:  # warning: a bare "@" mentions nobody
            names.append(text[i + 1:j])
        i = text.find("@", i + 1)
    return names


class MentionAwayBot(AwayBot):
    def _mentioned_away(self, text):
        """Returns currently away users mentioned in text, in order of first mention."""
        return [user for user in mentions(text) if user in self.away_reason]

    def can_handle(self, sender: str, text: str) -> bool:
        return super().can_handle(sender, text) or bool(self._mentioned_away(text))

    def handle(self, sender: str, text: str) -> list[str]:
        """Returns AwayBot lines for mentioned away users (using prior state), then handles any
        /away command in text and appends its announcement."""
        # first the replies, warning: before this message's own /away is recorded
        lines = [self.status_line(user) for user in self._mentioned_away(text)]
        # then the command, if there is one
        if super().can_handle(sender, text):
            lines += super().handle(sender, text)
        return lines
```

### Part 4

Part 2 handed every piece of state to the bots through their constructors, so a channel is nothing but
one more `ChatRoom` with a list of bots built for it, and the service is a dictionary from channel id to
room, filled on the first message. The channels stay independent as long as `make_bots` builds
everything it hands out on each call: the dicts, the meeting list and the AwayBot that MeetBot uses. The
AwayBot is the piece that is easy to share by accident: if it is built once outside the factory, a
meeting in one channel makes both users away in every channel.

```python
from collections.abc import Callable


def make_bots() -> list[ChatBot]:
    """Returns a fresh [MentionAwayBot, TacoBot, MeetBot] list with independent per-channel state."""
    # warning: build everything inside this call, anything created outside is shared by all channels
    away_bot = MentionAwayBot({})
    return [away_bot, TacoBot({}), MeetBot(away_bot, [])]  # warning: AwayBot first, for the mention replies


class ChatService:
    def __init__(self, make_bots: Callable[[], list[ChatBot]]):
        """make_bots() returns a new list of bots, with state of their own."""
        self.make_bots = make_bots
        self.rooms = {}  # channel_id -> ChatRoom

    def send(self, channel_id: str, sender: str, text: str) -> list[str]:
        """Delivers the message to channel_id only, creating the channel on its first message;
        returns that channel's log."""
        if channel_id not in self.rooms:
            room = ChatRoom()
            for bot in self.make_bots():
                room.register(bot)
            self.rooms[channel_id] = room
        return self.rooms[channel_id].send(sender, text)

    def log(self, channel_id: str) -> list[str]:
        """The log of channel_id; empty for a channel that has not received a message."""
        return self.rooms[channel_id].log if channel_id in self.rooms else []
```

### Part 5

Dependencies are constructor arguments, so a unit test builds just one bot: `TacoBot({})` checks the
default count of 1, the plural, and that a count of 0 is ignored; `MeetBot(AwayBot({}), [])` checks
that a meeting with an away user starts with that user's AwayBot line, that the user's reason changes
afterwards, and that `/meet @Name` is ignored. The end-to-end test registers the three bots, replays
`SCRIPT`, and compares the log with `EXPECTED_LOG`. The channel test holds a meeting in one channel of a
`ChatService` and mentions one of the two users in another, which fails as soon as an AwayBot or a dict
is shared.

### Follow-ups

- To answer a malformed command with a usage line, let `can_handle` accept the bare prefix and return
  the usage text where the parser gives `None`; `ChatRoom` and the other bots do not change.
- The prefix collision from Part 1, question 3 can be caught at `register`: each bot declares its
  command prefixes, and `register` raises if one is already taken.
- Only ASCII digits as a taco count: test `words[1].isascii()` as well; that changes the log, so it is a
  new rule to agree on, not part of the refactoring.
- The variant of Part 3, mentions in the bots' own lines: the room passes each line a bot returns back
  through `MentionAwayBot`, except AwayBot's own lines, which would otherwise answer themselves.
- Many bots that react to each other: replace the direct `away_bot` reference with a synchronous event
  bus (`publish` calls the subscribed handlers in order and returns their lines). For a single
  dependency, injecting the AwayBot is simpler and enough.
- Messages arriving concurrently: all state is per channel, so one lock per channel around
  `ChatRoom.send` keeps every log in a consistent order without serialising the whole service.
- State that should span channels, such as one taco leaderboard for the whole service, is passed to
  every channel's bots by `make_bots` from the outside; the factory is the one place that decides what is
  shared.

<details>
<summary>Checks (runnable)</summary>

```python
import random
import re


# Part 5: two unit tests, each building one bot without ChatRoom, one end-to-end test and one for the channels
def test_taco_bot():
    bot = TacoBot({})
    assert not bot.can_handle("Iris", "/givetaco @Kofi 0")  # count 0: ignored
    assert bot.handle("Iris", "/givetaco @Kofi") == ["TacoBot: Kofi received 1 taco from Iris (1 taco in total)."]
    assert bot.handle("Iris", "/givetaco @Kofi 4") == ["TacoBot: Kofi received 4 tacos from Iris (5 tacos in total)."]


def test_meet_bot():
    away_bot = AwayBot({"Kofi": "on a call"})
    bot = MeetBot(away_bot, [])
    assert not bot.can_handle("Iris", "/meet @Kofi")  # "@" is not part of a name: ignored
    assert bot.handle("Iris", "/meet Kofi") == ["AwayBot: Kofi is away (on a call)",
                                                "MeetBot: Iris and Kofi are meeting in room 1."]
    assert away_bot.status_line("Kofi") == "AwayBot: Kofi is away (in a meeting with Iris)"


def test_script_end_to_end():
    room = ChatRoom()
    away_bot = AwayBot({})
    for bot in (away_bot, TacoBot({}), MeetBot(away_bot, [])):
        room.register(bot)
    for sender, text in SCRIPT:
        room.send(sender, text)
    assert room.log == EXPECTED_LOG


def test_channels_are_independent():
    service = ChatService(make_bots)
    service.send("general", "Noah", "/meet Theo")
    service.send("random", "Priya", "hi @Theo")
    assert service.log("random") == ["Priya: hi @Theo"]  # Theo is away in general only


for test in (test_taco_bot, test_meet_bot, test_script_end_to_end, test_channels_are_independent):
    test()


# Part 2: the refactored room against the legacy handle_message, on random message sequences.
# The two share no code: the legacy function uses its own tacos() and module-level variables.
NAMES = ["Theo", "TheoB", "Priya", "Pri", "Noah", "Sana", "Leo", "Maya", "Kofi"]
WORDS = ["hello", "quick", "update", "see", "you", "at", "lunch", "call", "dentist"]
JUNK = ["", "/", "/away", "/meet", "/givetaco", "/Away x", "/meet\tTheo", "/givetaco\t@Theo", "hi @Theo"]


def random_message(rng, kinds):
    kind = rng.choice(kinds)
    sender = rng.choice(NAMES)
    pad = rng.choice(["", "", " ", "  "])                       # whitespace around the argument
    if kind == "away":
        arg = rng.choice(["", " ", rng.choice(WORDS), " ".join(rng.choices(WORDS + ["@" + n for n in NAMES], k=3))])
    elif kind == "taco":
        name = rng.choice(["@" + rng.choice(NAMES), "@", "@@x", rng.choice(NAMES)])
        count = rng.choice(["", "", " 1", " 2", " 0", " -3", " abc", " 007", " ²", " ٣", " 2 extra", "\t3"])
        arg = name + count
    elif kind == "meet":
        arg = rng.choice([rng.choice(NAMES), rng.choice(NAMES), sender, "@" + rng.choice(NAMES), "Theo B", "", "T1"])
    elif kind == "plain":
        return sender, " ".join(rng.choice(WORDS + NAMES + ["@" + n for n in NAMES] + ["@", "@@Leo,"])
                                for _ in range(rng.randint(1, 5)))
    else:
        return sender, rng.choice(JUNK)
    prefix = {"away": "/away ", "taco": "/givetaco ", "meet": "/meet "}[kind]
    return sender, f"{prefix}{pad}{arg}{pad}"


def reset_legacy():
    for state in (away_reason, taco_counts, meetings, messages):
        state.clear()


def fuzz(seed, n, legacy, build_bots, kinds):
    rng = random.Random(seed)
    reset_legacy()
    room = ChatRoom()
    for bot in build_bots():
        room.register(bot)
    for _ in range(n):
        sender, text = random_message(rng, kinds)
        legacy(sender, text)
        room.send(sender, text)
    assert messages == room.log, f"mismatch at seed {seed}"
    return len(room.log)


def part2_bots():
    away_bot = AwayBot({})
    return [away_bot, TacoBot({}), MeetBot(away_bot, [])]


ALL_KINDS = ["away", "taco", "meet", "plain", "junk"]
lines2 = sum(fuzz(seed, 400, handle_message, part2_bots, ALL_KINDS) for seed in range(30))
print(f"Part 2: 30 seeds x 400 messages, {lines2} log lines, identical to handle_message")


# Part 3: an independent version of the new rule, written directly on top of the legacy code
def handle_message_part3(name, msg):
    found = []
    for match in re.finditer(r"@([^\W_]+)", msg):  # letters and digits only
        if match.group(1) not in found:
            found.append(match.group(1))
    replies = ["AwayBot: " + user + " is away (" + away_reason[user] + ")" for user in found if user in away_reason]
    start = len(messages)
    handle_message(name, msg)
    messages[start + 1:start + 1] = replies


n_replies = 0
for seed in range(30):
    fuzz(seed, 400, handle_message_part3, make_bots, ALL_KINDS)
    n_replies += sum(line.startswith("AwayBot") for line in messages)
assert n_replies > 1000
print(f"Part 3: 30 seeds x 400 messages, {n_replies} AwayBot lines, identical to the direct version")

# the four lines of the statement
room = ChatRoom()
for bot in make_bots():
    room.register(bot)
for sender, text in SCRIPT:
    room.send(sender, text)
added = {"Theo: /meet @Priya": "AwayBot: Priya is away (in a meeting with Maya)",
         "Priya: /givetaco @Noah 0": "AwayBot: Noah is away (in a meeting with Sana)",
         "Kofi: /givetaco @Theo 3 extra": "AwayBot: Theo is away (in a meeting with Noah)",
         "Priya: /givetaco @Theo 1": "AwayBot: Theo is away (in a meeting with Noah)"}
assert room.log == [line for old in EXPECTED_LOG for line in [old] + ([added[old]] if old in added else [])]

# Part 1, question 5: a non-ASCII decimal digit is a count in both versions
reset_legacy()
handle_message("Iris", "/givetaco @Kofi ٣")
assert messages[-1] == "TacoBot: Kofi received 3 tacos from Iris (3 tacos in total)."
assert TacoBot({}).handle("Iris", "/givetaco @Kofi ٣") == messages[-1:]


# Part 4: the statement's example, one log per channel
CHANNEL_SCRIPT = [
    ("general", "Theo", "/away lunch"),
    ("random", "Noah", "/meet Theo"),
    ("general", "Noah", "/meet Theo"),
    ("random", "Priya", "/givetaco @Theo"),
    ("general", "Priya", "/givetaco @Theo 2"),
]
service = ChatService(make_bots)
for channel_id, sender, text in CHANNEL_SCRIPT:
    service.send(channel_id, sender, text)
assert service.log("general") == [
    "Theo: /away lunch",
    "AwayBot: Theo is away (lunch)",
    "Noah: /meet Theo",
    "AwayBot: Theo is away (lunch)",
    "MeetBot: Noah and Theo are meeting in room 1.",
    "Priya: /givetaco @Theo 2",
    "AwayBot: Theo is away (in a meeting with Noah)",
    "TacoBot: Theo received 2 tacos from Priya (2 tacos in total).",
]
assert service.log("random") == [
    "Noah: /meet Theo",
    "MeetBot: Noah and Theo are meeting in room 1.",
    "Priya: /givetaco @Theo",
    "AwayBot: Theo is away (in a meeting with Noah)",
    "TacoBot: Theo received 1 taco from Priya (1 taco in total).",
]
assert service.log("elsewhere") == []


# Part 4: whatever the interleaving, a channel's log equals what the direct version writes for that
# channel's own messages, replayed from a clean state
CHANNELS = ["general", "random", "dev"]


def fuzz_channels(seed, n):
    rng = random.Random(seed)
    service, sent = ChatService(make_bots), {}
    for _ in range(n):
        channel_id = rng.choice(CHANNELS)
        sender, text = random_message(rng, ALL_KINDS)
        service.send(channel_id, sender, text)
        sent.setdefault(channel_id, []).append((sender, text))
    for channel_id, channel_messages in sent.items():
        reset_legacy()
        for sender, text in channel_messages:
            handle_message_part3(sender, text)
        assert service.log(channel_id) == messages, f"channel {channel_id} differs at seed {seed}"
    return sum(len(service.log(channel_id)) for channel_id in sent)


lines4 = sum(fuzz_channels(seed, 600) for seed in range(30))
print(f"Part 4: 30 seeds x 600 messages over {len(CHANNELS)} channels, {lines4} log lines, "
      "each channel identical to a lone room")

# the trap: one AwayBot for all channels carries a meeting into the other channels
shared_away = MentionAwayBot({})
leaky = ChatService(lambda: [shared_away, TacoBot({}), MeetBot(shared_away, [])])
for service in (leaky, isolated := ChatService(make_bots)):
    service.send("general", "Noah", "/meet Theo")
    service.send("dev", "Priya", "/givetaco @Theo")
assert leaky.log("dev")[1] == "AwayBot: Theo is away (in a meeting with Noah)"
assert isolated.log("dev") == ["Priya: /givetaco @Theo", "TacoBot: Theo received 1 taco from Priya (1 taco in total)."]
```

</details>

</details>
