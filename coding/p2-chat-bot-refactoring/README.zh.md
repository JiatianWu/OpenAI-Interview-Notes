# 聊天机器人重构

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 重构 | ★★★☆☆ | 中等 | SWE | refactoring, oop-design, dependency-injection, testing | 5 个部分 |
<!-- meta:end -->

## 题目

聊天服务会把收到的每条消息交给一组响应斜杠命令（slash command）的机器人（bot）。每条消息包含发送者名称和正文：发送消息时，服务先将 `"{sender}: {text}"` 追加到共享日志（log）中，再让每个机器人检查原始正文并按需向该日志追加若干行。命令仅在正文最开头被识别，格式为命令词后紧跟一个空格（`/away `、`/givetaco `、`/meet `），命令后剩余正文的首尾空白一律忽略。

当服务为某用户保存了一条*离开原因*（away reason，一段简短文本）时，该用户即处于*离开*（away）状态；新原因会覆盖旧原因，除此之外没有任何操作能清除该状态。服务中共注册了三个机器人：

**AwayBot**

- 识别 `/away <reason>`：`<reason>` 为剩余正文去掉首尾空白后的内容，不能为空。
- 收到合法命令时，设置发送者的离开原因，并宣布发送者及其离开原因。

**TacoBot**

- 识别 `/givetaco @<name>` 和 `/givetaco @<name> <count>`。`/givetaco ` 之后的文本按空白切分为一个或两个词：`<name>` 是紧跟在 `@` 后的一个或多个字符；`<count>` 是表示 `>= 1` 的一个或多个十进制数字，省略时默认为 1。其余形式（缺少 `@`、单独的 `@`、数量为 0、数量非数字、出现第三个词等）均视为非法命令。
- 为每个用户名维护从 0 开始的 taco 累计总数。
- 收到合法命令时，将数量累加至 `<name>` 的总数，并宣布接收者、本次数量、发送者和最新总数（数量为 1 时写作 `1 taco`，其余写作 `n tacos`）。

**MeetBot**

- 识别 `/meet <name>`：`<name>` 为剩余正文去掉首尾空白后的内容，只能由字母和数字组成（不含 `@`），且不能与发送者相同；其余形式均视为非法命令。
- 收到合法命令时，严格按以下顺序执行：
  1. 如果 `<name>` 当前处于离开状态，先追加一条 `<name>` 的 AwayBot 行，写明其当前离开原因，格式与 AwayBot 自己宣布时一字不差；
  2. 为本次会议分配下一个房间号（从 1 开始递增），由 MeetBot 宣布发送者、`<name>` 及房间号；
  3. 将发送者的离开原因设为 `in a meeting with <name>`，将 `<name>` 的离开原因设为 `in a meeting with <sender>`；这一步不向日志追加任何行。

若命令不符合对应机器人的上述合法性规则，所有机器人都不会作出任何响应。

下面是现有的实现：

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

每个 Part 所说的“行为不变”，都以它在下面这段脚本上的输出为准：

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

<details>
<summary>English Original</summary>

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

Its output on the script above is the reference for "unchanged behavior" in every part.

</details>

### Part 1 —— 阅读遗留代码

请回答以下问题，每个回答都必须结合上方遗留代码中的具体行号加以说明：

1. 跟踪上方脚本中 `("Noah", "/meet Theo")` 这次调用：`handle_message` 的哪些代码块会执行，按什么顺序执行？以 `AwayBot:` 开头的那一行由哪个代码块写入？调用结束后，Theo 的离开原因是什么？
2. 给出一个具体场景：在同一个进程中，两个独立的测试函数各自调用 `handle_message`，导致第二个测试的结果受第一个测试的影响。请指出造成该问题的具体行号。
3. 假设需要新增第四个机器人 `PingBot`，由 `/ping` 触发。列出上述文件中所有必须改动的位置，并说明是否有机制可以阻止两个机器人无声地抢占同一个命令前缀（如有，请指出是什么）。
4. 现要求 AwayBot 在每条离开原因旁额外记录该原因是“用户自己设置的”还是“由会议设置的”。AwayBot 代码块之外有哪些行必须随之修改？这说明 MeetBot 和 AwayBot 之间存在怎样的耦合？
5. 第 25 行使用 `str.isdecimal` 校验数量。请构造一条 `/givetaco` 消息：正文里不含字符 `3`，却会送出 3 个 taco；并解释为什么后续重构必须保留这一行为。

<details>
<summary>English Original</summary>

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

</details>

### Part 2 —— 机器人接口

将单个大函数拆分为“一类一机器人”并统一到同一个抽象接口下，同时引入房间（`ChatRoom`）将收到的消息分发给所有愿意处理的已注册机器人。原先保存在模块级变量中的状态（离开原因、taco 总数、会议列表）必须改为通过各机器人的构造函数注入。MeetBot 只能通过 AwayBot 的公开方法与之交互，严禁直接读写其底层存储；MeetBot 需要输出的 AwayBot 行也必须由 AwayBot 生成。

- `ChatBot.can_handle(sender, text)`：判断该机器人是否需要响应这条消息。
- `ChatBot.handle(sender, text)`：返回该机器人为此消息追加到日志中的所有行。
- `ChatRoom.send(sender, text)`：先将 `"sender: text"` 追加到日志，再将消息分发给每个已注册的机器人，最后返回日志。
- `AwayBot.status_line(user)`：返回 `user` 的 AwayBot 状态行；若 `user` 未处于离开状态则返回 `None`。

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

实现上述类，要求对任意 `(sender, text)` 消息序列，注册了三个机器人的 `ChatRoom` 都能逐行复现 `handle_message` 的日志。本题不提供现成测试集来捕捉偏差，你需要自行验证：把 `SCRIPT` 分别输入 `handle_message` 与你的 `ChatRoom`，逐行比对两份日志，切勿仅靠肉眼并排阅读代码来判断两者一致。

<details>
<summary>English Original</summary>

Replace the single function with one class per bot behind a shared interface, and a room that
dispatches an incoming message to whichever registered bots want to see it. State that used to live in
a module-level variable — the away reasons, the taco totals, the meetings — must instead be handed to
each bot's constructor. MeetBot may use AwayBot only through methods of AwayBot, never through its
storage, and the AwayBot line that MeetBot adds must come from AwayBot.

Implement these classes so that, for any sequence of `(sender, text)` pairs, a `ChatRoom` with the three
bots registered reproduces `handle_message`'s log line for line. There is no test suite to catch a
mismatch: check this yourself by running `SCRIPT` through both `handle_message` and your `ChatRoom`, and
diffing the two logs line by line, rather than reading the two code paths side by side and trusting they
agree.

</details>

### Part 3 —— 提及回复

新增规则如下：

- **提及定义**：正文中出现 `@` 且紧跟一个或多个字母/数字（尽可能向后延伸）即构成一次*提及*（mention），紧随 `@` 的字母数字串即为被提及用户名。
- **回复规则**：对每条消息，正文中每提及一名当前处于离开状态的用户，AwayBot 都需追加该用户的离开状态行；同一用户在单条消息中最多回复一次，按首次被提及的顺序排列。
- **输出位置与生效时机**：这些提及回复紧跟在消息自身那一行之后、排在其他所有机器人的输出行之前，且所依据的是本条消息里的 `/away` 或 `/meet` 生效*之前*的离开状态。
- **其余机器人保持不变**：MeetBot 和 TacoBot 无需修改；`/meet` 仍保留其自身触发的 AwayBot 行（因为 `/meet <name>` 中的 `<name>` 不带 `@`）。

在 `SCRIPT` 上，日志会新增下面四行，每行均紧跟在对应消息之后：

```text
after "Theo: /meet @Priya":             AwayBot: Priya is away (in a meeting with Maya)
after "Priya: /givetaco @Noah 0":       AwayBot: Noah is away (in a meeting with Sana)
after "Kofi: /givetaco @Theo 3 extra":  AwayBot: Theo is away (in a meeting with Noah)
after "Priya: /givetaco @Theo 1":       AwayBot: Theo is away (in a meeting with Noah)
```

*变体*（variant）：在另一个版本中，AwayBot 不仅回复用户消息中的提及，也会回复其他机器人追加的日志行中的提及。

<details>
<summary>English Original</summary>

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

</details>

### Part 4 —— 多个频道

服务现在托管多个*频道*（channel），每个频道由字符串 `channel_id` 标识，每条消息只发往其中一个频道；频道在收到第一条消息时自动创建：

- **频道间隔离**：每个频道拥有独立的日志和采用 Part 3 规则的一套三个机器人，状态（离开原因、taco 总数以及从 1 开始独立编号的会议房间）完全按频道隔离——用户仅在自己设置过离开原因或开过会的频道内处于离开状态。一条消息只能被所属频道的机器人看到，某频道内机器人的任何操作都不会出现在其他频道。
- **开放扩展**：新增频道不得修改任何机器人类或分发逻辑；引入新机器人类型时，仍只需将其加入频道初始化的机器人列表即可。

- `ChatService(make_bots)`：接收工厂函数 `make_bots`，每次调用 `make_bots()` 返回一组携带全新独立状态的机器人列表。
- `send(channel_id, sender, text)`：仅将消息投递到 `channel_id`（首次收到消息时创建频道），并返回该频道的日志。
- `log(channel_id)`：返回 `channel_id` 的日志；若该频道尚未收到过消息，返回空列表。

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

例如，服务按顺序收到下面这些消息，最后得到下面两份日志：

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

<details>
<summary>English Original</summary>

The service now hosts several *channels*, each named by a string `channel_id`, and a message is sent to
exactly one of them. A channel exists from the first message sent to it. Each channel has its own log
and its own three bots with the rule of Part 3, and each channel's bots keep state of their own: the
away reasons (so a user is away only in the channel where they set a reason or had a meeting), the taco
totals and the meeting rooms, which are numbered from 1 in every channel. A message is seen only by the
bots of its channel, and nothing a bot does in one channel shows in another. Adding a channel changes no
bot class and no dispatch code, and a new bot type still joins by being added to the list of bots a
channel starts with.

Example: the service receives `CHANNEL_SCRIPT` above in order and ends with these two logs.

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

</details>

### Part 5 —— 测试

使用标准库的 `unittest` 完成以下测试（编写带 `assert` 的普通测试函数同样可以）：

- **单元测试**：为三个机器人中的至少两个编写单元测试。每个测试不经过 `ChatRoom`，仅显式构造该机器人自身的依赖（例如显式传入 `dict` 或 `AwayBot`），且至少覆盖一条核心规则以及至少一个按规格应被忽略的输入。
- **端到端测试**：新建一个注册了三个机器人的 `ChatRoom`，重放 `SCRIPT`，断言产出的日志与 `EXPECTED_LOG` 完全一致。
- **多频道隔离测试**：编写一个包含两个频道的测试，只要两个频道之间共享了任何机器人状态，该测试即应失败。

<details>
<summary>English Original</summary>

Using the standard library's `unittest` (plain functions with `assert` work too):

- Write unit tests for at least two of the three bots, each constructing only that bot's own
  dependencies (an explicit `dict`, an explicit `AwayBot`) without going through `ChatRoom`, covering at
  least one core rule and at least one input the bot is specified to ignore.
- Write one end-to-end test that builds a fresh `ChatRoom` with the three bots, replays `SCRIPT`, and
  asserts the resulting log equals `EXPECTED_LOG`.
- Write one test with two channels that fails if any bot state is shared between them.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认三点：

- 格式不合法的命令直接静默忽略，不回复错误提示；
- 只有新设置的离开原因会覆盖用户的离开状态（不支持 `/back`，也没有过期时间）；
- 在 Part 4 中，所有机器人状态都归属于单个频道。

下文解答均基于以上三点。遗留代码的日志输出就是规格说明，因此首要目标是完成一版可运行、且能逐行复现该日志的重构，其余增强都留待其后。

<details>
<summary>English Original</summary>

Confirm three points with the interviewer: that a malformed command is silently ignored rather than
answered with an error; that nothing but a new reason changes a user's away status (no `/back`, no
expiry); and, for Part 4, that all bot state belongs to a single channel. All three are assumed below.
The legacy log is the specification, so the first goal is a refactoring that runs and reproduces it;
anything beyond that comes after.

</details>

### Part 1

1. 第 12 行先追加 `"Noah: /meet Theo"`。第 15 行和第 22 行的前缀检查不匹配，第 40 行匹配成功；第 42 行验证 `"Theo"` 仅含字母数字且不是发送者本人。由于 Theo 此前发过 `/away` 而处于离开状态，第 44 行追加 `AwayBot: Theo is away (dentist until noon)`：这一行虽然署名 `AwayBot`，却是由 MeetBot 代码块写入的，硬编码复制了第 19 行的输出格式。随后第 45–46 行宣布 1 号房间，第 47–48 行把 Theo 的离开原因覆盖为 `in a meeting with Noah`。
2. `taco_counts`（第 2 行）的生命周期与整个进程相同，而第 31–33 行只会不断往里累加。如果某个测试调用 `handle_message("A", "/givetaco @X")` 并断言输出行以 `(1 taco in total).` 结尾，该测试单独运行时能通过，但只要前面任意测试给过 `X` taco，就会失败。`meetings`（第 3 行，长度直接决定房间号）与 `messages`（第 4 行）存在同样的问题。
3. 新增 `PingBot` 至少必须在第 12–48 行之间插入一个新的 `if msg[:6] == "/ping ":` 分支，且插入位置决定了其输出在日志中的顺序；若它需要维护状态，还得在第 1–4 行附近新增模块级全局变量。目前没有任何机制阻止前缀冲突：第 15、22、40 行的命令前缀都是散落在各自 `if` 分支里的字符串字面量，没有统一的注册表；如果新分支同样检测 `"/meet "`，它会与 MeetBot 的分支静默并发执行而不报任何错误。
4. 第 43–44 行直接读取 `away_reason` 并手工拼接 AwayBot 状态行，第 47–48 行直接写入 `away_reason`。这些代码属于 MeetBot，却必须随 AwayBot 存储结构的改动而全部修改，说明 MeetBot 紧耦合于 AwayBot 的内部数据结构和输出格式，而非抽象接口。重构后 AwayBot 提供 `status_line` 和 `set_away` 两个方法，MeetBot 只能调用它们。
5. 例如 `/givetaco @Kofi ٣`（使用阿拉伯-印度数字 3）。`"٣".isdecimal()` 返回 `True` 且 `int("٣") == 3`，因此第 25 行放行，第 29 行得到数量 3，第 33 行把它累加上去。因为重构要求与遗留代码逐行一致，Part 2–4 必须保留 `isdecimal`；若改为仅接受 ASCII 数字，会改变既有日志行为，属于需另行决策的规格变更（见追问）。

<details>
<summary>English Original</summary>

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

</details>

### Part 2

**思路**：每个模块级变量变成构造函数参数，每个 `if` 代码块变成一个类：代码块的判断条件变成机器人的 `can_handle`，代码块的主体变成 `handle`，后者返回要追加的行，而不是自己追加。AwayBot 独占离开原因及其输出行的格式；MeetBot 通过构造函数拿到所在房间的 AwayBot，只调用 `status_line` 和 `set_away`，既不读取字典，也不自己拼写署名 AwayBot 的行。

**`ChatRoom.send`**：先追加 `"{sender}: {text}"`，再按注册顺序询问每个机器人，把 `can_handle` 为真的机器人返回的行依次追加。在这里注册顺序不影响日志：`/away `、`/givetaco `、`/meet ` 互不为前缀，一条消息至多以其中一个开头，所以至多一个机器人响应。

**解析**：`after(prefix, text)` 在文本以 `prefix` 开头时返回去掉首尾空白的剩余部分，否则返回 `None`；`startswith` 就是遗留代码的 `msg[:6] == "/away "`，只是不用手数长度。每个机器人都保留遗留代码的合法性规则：

- AwayBot 的 `can_handle` 是 `bool(after("/away ", text))`：不是这条命令（`None`）和原因为空（`""`）时都为假，对应遗留代码的 `if reason != ""`。
- TacoBot 的 `_gift(text)` 返回 `(recipient, count)`，不是合法赠送时返回 `None`，检查项和顺序都与遗留代码相同；`can_handle` 和 `handle` 都调用它，解析逻辑只在一处。不带参数的 `split()` 按任意空白切分，与遗留代码一致；`isdecimal` 也保留下来，原因见 Part 1 第 5 题。
- MeetBot 的 `_target` 在名字仅含字母数字且不是发送者时返回该名字，否则返回 `None`。

**`MeetBot.handle`**：先调用 `status_line(target)`，再调用 `set_away`。顺序反过来的话，这一行会把目标用户说成已经在这场会议中，连之前并未离开的目标用户也会如此。房间号是追加这场会议之后 `meetings` 的长度，与遗留代码相同。

`SCRIPT` 中的消息 `("Noah", "/meet Theo")`，发送时 Theo 正因看牙医而离开：

```text
room.send("Noah", "/meet Theo")
  日志追加 "Noah: /meet Theo"
  AwayBot.can_handle -> False      文本不以 "/away " 开头
  TacoBot.can_handle -> False      也不以 "/givetaco " 开头
  MeetBot.can_handle -> True       _target 得到 "Theo"
  MeetBot.handle     -> ["AwayBot: Theo is away (dentist until noon)",
                         "MeetBot: Noah and Theo are meeting in room 1."]
  之后：Theo 的离开原因是 "in a meeting with Noah"，Noah 的是 "in a meeting with Theo"
```

把 `SCRIPT` 送进一个注册了三个机器人的新房间，得到的日志与 `EXPECTED_LOG` 逐行相同；下面的验证代码还在 30 组、每组 400 条的随机消息上把房间与 `handle_message` 逐行比较。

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

<details>
<summary>English Original</summary>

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

</details>

### Part 3

**思路**：新的回复是关于 AwayBot 自身状态的 AwayBot 行，所以 `MentionAwayBot` 继承 Part 2 的 `AwayBot`，在 `super()` 调用前后添加代码，其余类都不用改。

**`mentions(text)`**：用 `text.find` 找到每个 `@`，取它后面尽可能长的一串字母和数字（`isalnum`），跳过后面没有字母数字的单独 `@`，每个名字只保留一次，按首次提及的顺序排列：`"hi @@Leo, @ @Theo and @Theo"` 得到 `["Leo", "Theo"]`。

**`can_handle`** 在文本提及了处于离开状态的用户时（`_mentioned_away`）也为真。**`handle`** 先列出这些回复，然后才让 `super().handle` 记录本条消息自己的 `/away`（如果有），所以回复用的是本条消息之前的离开原因。

**AwayBot 最先注册**：要让回复紧跟在消息自身那一行之后、排在其他机器人的输出之前，`MentionAwayBot` 必须最先注册；这成了房间的规则，所以由 Part 4 的工厂函数在一处固定下来。`/meet` 仍在轮到 MeetBot 时通过 `status_line` 得到目标用户那一行：合法的 `/meet` 不含 `@`，所以不会触发提及回复。

在 `SCRIPT` 中，`("Theo", "/meet @Priya")` 被 MeetBot 忽略，因为 `@Priya` 不是合法的名字；但它提及了 Priya，而 Priya 自从和 Maya 开会起就处于离开状态，所以 `MentionAwayBot` 回复 `AwayBot: Priya is away (in a meeting with Maya)`。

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

<details>
<summary>English Original</summary>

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

</details>

### Part 4

由于 Part 2 已将所有状态转为构造函数依赖，一个频道不过就是一个新的 `ChatRoom` 搭配专属的机器人列表，`ChatService` 则是从频道 ID（`channel_id`）到 `ChatRoom` 的映射字典，在频道首次收到消息时按需初始化。只要 `make_bots` 每次调用都重新构造所有依赖对象（状态字典、会议列表以及注入给 MeetBot 的 AwayBot），各频道即可完全隔离。最常见的踩坑点是无意间复用了同一个 AwayBot 实例：若在工厂函数外部只创建一次 AwayBot，一个频道内的会议就会让两名用户在所有频道中都变为离开状态。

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

<details>
<summary>English Original</summary>

Part 2 handed every piece of state to the bots through their constructors, so a channel is nothing but
one more `ChatRoom` with a list of bots built for it, and the service is a dictionary from channel id to
room, filled on the first message. The channels stay independent as long as `make_bots` builds
everything it hands out on each call: the dicts, the meeting list and the AwayBot that MeetBot uses. The
AwayBot is the piece that is easy to share by accident: if it is built once outside the factory, a
meeting in one channel makes both users away in every channel.

</details>

### Part 5

由于所有依赖均通过构造函数注入，编写单元测试时只需构造单个机器人实例：

- **`TacoBot({})`**：验证默认数量为 1、单复数文案，以及数量为 0 时命令被忽略。
- **`MeetBot(AwayBot({}), [])`**：验证与已离开用户开会时先输出其 AwayBot 状态行、会后该用户的离开原因被更新，以及 `/meet @Name` 被忽略。
- **端到端与多频道测试**：端到端测试注册三个机器人后重放 `SCRIPT` 并断言等于 `EXPECTED_LOG`；多频道测试在 `ChatService` 的一个频道里安排会议，再在另一频道提及参会者之一，一旦存在共享的 AwayBot 或状态字典即会暴露失败。

<details>
<summary>English Original</summary>

Dependencies are constructor arguments, so a unit test builds just one bot: `TacoBot({})` checks the
default count of 1, the plural, and that a count of 0 is ignored; `MeetBot(AwayBot({}), [])` checks
that a meeting with an away user starts with that user's AwayBot line, that the user's reason changes
afterwards, and that `/meet @Name` is ignored. The end-to-end test registers the three bots, replays
`SCRIPT`, and compares the log with `EXPECTED_LOG`. The channel test holds a meeting in one channel of a
`ChatService` and mentions one of the two users in another, which fails as soon as an AwayBot or a dict
is shared.

</details>

### 追问

- **为畸形命令返回用法提示**：让 `can_handle` 仅匹配命令前缀，在解析返回 `None` 时输出用法说明；`ChatRoom` 与其余机器人均无需改动。
- **检测命令前缀冲突**：针对 Part 1 第 3 题，可让每个机器人声明自己负责的命令前缀，并在 `ChatRoom.register` 阶段校验——若前缀已被占用则立即抛出异常。
- **仅允许 ASCII 数字作为 taco 数量**：额外增加 `words[1].isascii()` 判断。由于这会改变既有日志行为，属于需另行约定的需求变更，而不属于纯重构。
- **Part 3 变体（响应机器人输出中的提及）**：让 `ChatRoom` 把每个机器人返回的日志行再交由 `MentionAwayBot` 检查一遍，但必须跳过 AwayBot 自身产出的行，以免触发自我回复循环。
- **多机器人复杂联动**：当机器人间交互增多时，可将对 `away_bot` 的直接引用替换为同步事件总线（event bus），由 `publish` 按序调用订阅处理器并汇总输出行；而仅存在单一依赖时，直接构造函数注入 AwayBot 更简洁够用。
- **消息并发到达**：所有状态均按频道隔离，只需为每个频道配置一把独立锁包住 `ChatRoom.send`，即可保证单频道日志顺序一致，同时避免全局串行化整个服务。
- **跨频道共享状态**：若存在需要全局共享的状态（例如全服务统一的 taco 排行榜），可将其在外部创建后通过 `make_bots` 传入各频道机器人——工厂函数是决定“哪些状态隔离、哪些状态共享”的唯一入口。

<details>
<summary>English Original</summary>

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

</details>

<details>
<summary>验证代码（可运行）</summary>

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
