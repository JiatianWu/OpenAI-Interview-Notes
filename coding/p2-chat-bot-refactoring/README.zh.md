# 聊天机器人重构

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 重构 | ★★★☆☆ | 中等 | SWE | refactoring, oop-design, dependency-injection, testing | 5 个部分 |
<!-- meta:end -->

## 题目

聊天服务把收到的每条消息都交给一组机器人（bot），这些机器人会响应斜杠命令（slash command）。每条消息包含发送者的名字和正文。发送消息时，服务先把 `"{sender}: {text}"` 追加到一份共享的日志（log）里，再让每个机器人查看原始正文；机器人可能再往这份日志里追加几行。命令只有出现在正文最开头才会被识别，写法是命令词后面跟一个空格（`/away `、`/givetaco `、`/meet `）；命令后面剩下的正文，首尾的空白一律忽略。服务为某个用户存着一条*离开原因*（away reason，一段简短的文字）时，这个用户就处于*离开*（away）状态。新的原因会替换旧的原因，除此之外，没有任何操作能清除离开原因。服务里注册了三个机器人。

**AwayBot**

- 识别 `/away <reason>`：`<reason>` 取正文剩下的部分并去掉首尾空白，不能为空。
- 收到合法的命令时，设置发送者的离开原因，并宣布发送者和这条原因。

**TacoBot**

- 识别 `/givetaco @<name>` 和 `/givetaco @<name> <count>`。`/givetaco ` 后面的文本按空白切分成一个或两个词。`<name>` 是紧跟在 `@` 后面的一个或多个字符。`<count>` 是一个或多个十进制数字，表示一个 `>= 1` 的数；没有 `<count>` 时数量为 1。其他形式（没有 `@`、`@` 后面没有名字、数量为 0、数量不是数字、多出第三个词）都不是合法命令。
- 为每个用户名维护一个 taco 累计总数，初始为 0。
- 收到合法的命令时，把数量加到 `<name>` 的总数上，并宣布接收者、数量、发送者和新的总数。数字是 1 时写成 `1 taco`，其他数字写成 `n tacos`。

**MeetBot**

- 识别 `/meet <name>`：`<name>` 取正文剩下的部分并去掉首尾空白，只能由字母和数字组成（不含 `@`），并且不能是发送者本人。其他形式都不是合法命令。
- 收到合法的命令时，按下面的顺序处理：
  1. 如果 `<name>` 处于离开状态，先加上 `<name>` 的 AwayBot 行，写明当前的离开原因，和 AwayBot 自己宣布时一字不差；
  2. 这次会议分到下一个房间号（从 1 开始计数），MeetBot 宣布发送者、`<name>` 和房间号；
  3. 发送者进入离开状态，原因是 `in a meeting with <name>`；`<name>` 也进入离开状态，原因是 `in a meeting with <sender>`。这一步不加任何行。

如果命令不满足上面为对应机器人规定的合法性规则，任何机器人都不会响应它。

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

### Part 1 —— 读遗留代码

回答下面的问题，每个回答都要结合上面代码的具体行来说明。

1. 跟踪上面脚本里 `("Noah", "/meet Theo")` 这次调用：`handle_message` 的哪些代码块会执行，按什么顺序执行？以 `AwayBot:` 开头的那一行是哪个代码块写的？调用结束后，Theo 的离开原因是什么？
2. 给出一个具体场景：在同一个进程里，两个不同的测试函数各调用一次 `handle_message`，导致第二个测试的结果取决于第一个测试做了什么。指出造成这种情况的是哪一行（或哪几行）。
3. 假设要加第四个机器人 `PingBot`，由 `/ping` 触发。列出上面文件里所有必须改动的地方；再说明有没有什么机制能阻止两个机器人悄悄占用同一个命令前缀，如果有，是什么。
4. AwayBot 要在每条原因旁边多记一项：这条原因是用户自己设置的，还是会议设置的。AwayBot 代码块之外有哪些行必须改？这说明 MeetBot 和 AwayBot 是怎样耦合的？
5. 第 25 行用 `str.isdecimal` 检查数量。给出一条 `/givetaco` 消息：正文里没有 `3`，却送出 3 个 taco。再说明为什么下面的重构必须保留这个行为。

### Part 2 —— 机器人接口

把这一个函数拆开：每个机器人写成一个类，这些类实现同一个接口；再写一个房间（room），把收到的消息分发给想看这条消息的已注册机器人。原来放在模块级变量里的状态（离开原因、taco 总数、会议列表）必须改成通过各个机器人的构造函数传入。MeetBot 只能通过 AwayBot 的方法使用 AwayBot，不能直接访问它的存储；MeetBot 加的那行 AwayBot 行必须由 AwayBot 生成。

- `ChatBot.can_handle(sender, text)` 返回这个机器人对这条消息有没有话要说。
- `ChatBot.handle(sender, text)` 返回这个机器人要为这条消息追加到日志里的行。
- `ChatRoom.send(sender, text)` 先把 `"sender: text"` 追加到日志，再把消息分发给每个已注册的机器人，最后返回日志。
- `AwayBot.status_line(user)` 返回 `user` 的 AwayBot 行；`user` 不处于离开状态时返回 `None`。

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

实现这些类，要求是：对任意 `(sender, text)` 序列，注册了三个机器人的 `ChatRoom` 都能逐行复现 `handle_message` 的日志。没有现成的测试集帮你发现不一致，所以要自己检查：把 `SCRIPT` 分别交给 `handle_message` 和你的 `ChatRoom` 运行，再逐行比对两份日志。不要只把两条代码路径并排读一遍，就相信它们一致。

### Part 3 —— 提及回复

新规则：一个 `@` 后面紧跟一个或多个字母和数字，就构成一次*提及*（mention）；字母和数字尽量往后取，取到的这些字母和数字就是名字。对每条消息，正文里每提及一个处于离开状态的用户，AwayBot 就加上它为这个用户宣布的那一行。每个用户只加一次，按第一次被提及的顺序排列。这些行紧跟在这条消息自己那一行之后，排在其他所有机器人的行之前；它们在同一条消息里的 `/away` 或 `/meet` 生效之前就已经确定。MeetBot 和 TacoBot 不变。`/meet` 仍然保留它自己的那行 AwayBot 行，因为 `/meet` 里的 `<name>` 不带 `@`。

在 `SCRIPT` 上，日志会多出下面四行，每行都紧跟在标出的那条消息之后：

```text
after "Theo: /meet @Priya":             AwayBot: Priya is away (in a meeting with Maya)
after "Priya: /givetaco @Noah 0":       AwayBot: Noah is away (in a meeting with Sana)
after "Kofi: /givetaco @Theo 3 extra":  AwayBot: Theo is away (in a meeting with Noah)
after "Priya: /givetaco @Theo 1":       AwayBot: Theo is away (in a meeting with Noah)
```

*变体*（variant）：另一个版本里，AwayBot 不只回复用户消息里的提及，也回复其他机器人追加的行里的提及。

### Part 4 —— 多个频道

现在服务里有多个*频道*（channel），每个频道用一个字符串 `channel_id` 命名，每条消息只发往其中一个频道。频道从收到第一条消息起存在。每个频道有自己的日志，也有自己的一套三个机器人，这些机器人采用 Part 3 的规则。每个频道的机器人各自保存状态，包括离开原因、taco 总数和会议房间。因此，用户只在自己设置过原因或开过会的那个频道里处于离开状态，每个频道的房间号也都从 1 开始。一条消息只有它所在频道的机器人能看到；机器人在一个频道里做的任何事，在别的频道里都看不出来。增加频道不需要改动任何机器人类或分发代码；要加入新的机器人类型，仍然是把它加进频道初始的机器人列表。

- `ChatService(make_bots)` 接收一个函数 `make_bots`：每次调用 `make_bots()` 都返回一个新的机器人列表，这些机器人有自己的一份状态。
- `send(channel_id, sender, text)` 只把消息投递给 `channel_id` 这个频道，返回这个频道的日志。
- `log(channel_id)` 返回 `channel_id` 的日志；还没收到过消息的频道返回空列表。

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

### Part 5 —— 测试

用标准库的 `unittest` 完成下面几项（直接写带 `assert` 的普通函数也可以）：

- 为三个机器人中的至少两个写单元测试。每个测试不经过 `ChatRoom`，只构造这个机器人自己的依赖（显式构造的 `dict`、显式构造的 `AwayBot`）；至少覆盖一条核心规则，以及至少一个题目规定这个机器人应该忽略的输入。
- 写一个端到端测试：新建一个注册了三个机器人的 `ChatRoom`，重放 `SCRIPT`，断言得到的日志等于 `EXPECTED_LOG`。
- 写一个包含两个频道的测试：只要两个频道之间共享了任何机器人状态，这个测试就会失败。

## 参考解答

<details>
<summary>展开参考解答</summary>

和面试官确认三点。第一，格式不对的命令直接忽略，不回复错误。第二，只有新的原因会改变用户的离开状态（没有 `/back`，也不会过期）。第三，在 Part 4 里，所有机器人状态都只属于一个频道。下面的解答都以这三点为前提。遗留代码的日志就是规格说明，所以首要目标是写出一个能运行、并且能复现这份日志的重构；其他改进都放在这之后。

### Part 1

1. 第 12 行追加 `"Noah: /meet Theo"`。第 15 行和第 22 行的判断不成立，第 40 行匹配；在第 42 行，`"Theo"` 由字母和数字组成，也不是发送者。Theo 自从发了 `/away` 就一直有离开原因，所以第 44 行追加 `AwayBot: Theo is away (dentist until noon)`。这一行署名 AwayBot，却是 MeetBot 代码块写的，照搬了第 19 行的格式。第 45-46 行宣布 1 号房间，第 47-48 行把 Theo 的原因覆盖为 `in a meeting with Noah`。
2. `taco_counts`（第 2 行）在整个进程运行期间一直存在，第 31-33 行只会往里加。假设一个测试调用 `handle_message("A", "/givetaco @X")`，并期望写出的那一行以 `(1 taco in total).` 结尾。它单独运行能通过，但只要之前有测试给过 `X` taco，它就会失败。`meetings`（第 3 行，它的长度就是房间号）和 `messages`（第 4 行）也是一样。
3. 有一处改动总是少不了：在第 12-48 行的某个位置加一个新的 `if msg[:6] == "/ping ":` 代码块，它放在哪里，决定了它写的行出现在哪里。如果它要保存状态，还要在第 1-4 行旁边加一个新的模块级变量。没有任何机制能阻止冲突：第 15、22、40 行的前缀都是写在各自 `if` 块里的字符串字面量，也没有地方登记哪些前缀已被占用。所以，如果新代码块也判断 `"/meet "`，它会和 MeetBot 的代码块一起运行，不报任何错误。
4. 第 43-44 行读取 `away_reason`，重新拼出 AwayBot 的那一行；第 47-48 行写入 `away_reason`。这些行属于 MeetBot，但存储一变，它们全都得跟着改：MeetBot 依赖的是 AwayBot 的数据布局和输出格式，而不是一个接口。重构给 AwayBot 加了两个方法 `status_line` 和 `set_away`，MeetBot 只调用这两个方法。
5. `/givetaco @Kofi ٣`，这里用的是阿拉伯-印度数字三。`"٣".isdecimal()` 为真，`int("٣")` 等于 3，所以第 25 行接受它，第 29 行加上 3 个 taco。重构后的日志必须和遗留代码的日志逐行相同，所以 Part 2-4 保留 `isdecimal`。只接受 ASCII 数字会改变日志，要不要这样改需要另外决定（见追问）。

### Part 2

每个模块级变量变成一个构造函数参数，每个 `if` 代码块变成一个类。离开原因和 AwayBot 那一行的格式都归 AwayBot 管。MeetBot 通过构造函数拿到所在房间的 AwayBot，调用它的 `status_line` 和 `set_away`；MeetBot 既不读那个字典，也不写署名 AwayBot 的行。一条消息最多匹配一个命令，所以在这里，三个机器人的注册顺序不影响日志。

```python
from abc import ABC, abstractmethod


def after(prefix: str, text: str) -> str | None:
    """The stripped argument of a command, or None when text does not start with prefix."""
    return text[len(prefix):].strip() if text.startswith(prefix) else None


def n_tacos(n: int) -> str:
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
        recipient, count = self._gift(text)
        self.taco_counts[recipient] = self.taco_counts.get(recipient, 0) + count
        total = self.taco_counts[recipient]
        return [f"TacoBot: {recipient} received {n_tacos(count)} from {sender} ({n_tacos(total)} in total)."]


class MeetBot(ChatBot):
    def __init__(self, away_bot: AwayBot, meetings: list[tuple[str, str]]):
        self.away_bot = away_bot  # we use its methods only, never its dict
        self.meetings = meetings

    def _target(self, sender, text):
        target = after("/meet ", text) or ""
        return target if target.isalnum() and target != sender else None

    def can_handle(self, sender: str, text: str) -> bool:
        return self._target(sender, text) is not None

    def handle(self, sender: str, text: str) -> list[str]:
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

`MentionAwayBot` 继承 Part 2 的 `AwayBot`，在调用 `super()` 的前后加代码，所以其他类都不用改。正文提及了离开的用户时，它的 `can_handle` 也为真；它的 `handle` 先列出回复，再记录这条消息自己的 `/away`。要让这些回复排在其他所有机器人的行之前，它必须第一个注册。这现在成了房间的一条规则，所以由 Part 4 的工厂函数在一个地方把它固定下来。`/meet` 仍然是在轮到 MeetBot 时，通过 `status_line` 拿到目标用户的那一行。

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
        return [user for user in mentions(text) if user in self.away_reason]

    def can_handle(self, sender: str, text: str) -> bool:
        return super().can_handle(sender, text) or bool(self._mentioned_away(text))

    def handle(self, sender: str, text: str) -> list[str]:
        # first the replies, warning: before this message's own /away is recorded
        lines = [self.status_line(user) for user in self._mentioned_away(text)]
        # then the command, if there is one
        if super().can_handle(sender, text):
            lines += super().handle(sender, text)
        return lines
```

### Part 4

Part 2 已经通过构造函数把所有状态都交给了机器人，所以一个频道不过是再多一个 `ChatRoom`，加上专门为它构造的一组机器人。服务就是一个从频道 id 到房间的字典，频道收到第一条消息时填入。只要 `make_bots` 每次调用时都新建它交出去的所有东西（几个字典、会议列表，以及 MeetBot 用的那个 AwayBot），各个频道就互相独立。最容易不小心共享的是 AwayBot：如果在工厂函数外面只构造一次 AwayBot，一个频道里的会议就会让两个人在所有频道里都处于离开状态。

```python
from collections.abc import Callable


def make_bots() -> list[ChatBot]:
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

依赖都是构造函数参数，所以单元测试只需构造一个机器人。`TacoBot({})` 检查默认数量 1、复数形式，以及数量为 0 的命令会被忽略。`MeetBot(AwayBot({}), [])` 检查三件事：和离开的用户开会时，输出先是这个用户的 AwayBot 行；开会之后，这个用户的原因会改变；`/meet @Name` 会被忽略。端到端测试注册三个机器人，重放 `SCRIPT`，再把日志和 `EXPECTED_LOG` 比较。频道测试在 `ChatService` 的一个频道里开会，再在另一个频道里提及开会的两人之一；只要共享了某个 AwayBot 或字典，这个测试就会失败。

### 追问

- 要用一行用法说明回复格式不对的命令：让 `can_handle` 只要看到前缀就接受，解析结果为 `None` 时返回用法说明；`ChatRoom` 和其他机器人都不用改。
- Part 1 第 3 题里的前缀冲突可以在 `register` 时发现：每个机器人声明自己的命令前缀，如果某个前缀已被占用，`register` 就抛出异常。
- taco 数量只接受 ASCII 数字：再加一个 `words[1].isascii()` 检查。这会改变日志，所以它是一条需要另行商定的新规则，不属于重构。
- Part 3 的变体，也就是回复机器人自己写的行里的提及：房间把每个机器人返回的行再交给 `MentionAwayBot` 处理一遍，但 AwayBot 自己的行除外，否则 AwayBot 会回复自己。
- 很多机器人互相响应时：把对 `away_bot` 的直接引用换成同步的事件总线（event bus）。`publish` 按顺序调用已订阅的处理函数，并返回它们的行。只有一个依赖时，注入 AwayBot 更简单，也够用。
- 消息并发到达时：所有状态都按频道划分，所以每个频道用一把锁包住 `ChatRoom.send`，就能保证每份日志的顺序一致，不必把整个服务串行化。
- 有些状态应该跨频道，比如全服务共用一个 taco 排行榜。这类状态由 `make_bots` 从外部传给每个频道的机器人；哪些东西共享，只由工厂函数这一个地方决定。

<details>
<summary>检查（可运行）</summary>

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
