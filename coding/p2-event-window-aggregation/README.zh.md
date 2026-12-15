# 滑动窗口事件聚合

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE · Infra Eng | sliding-window, streaming, hashmap, heap | 4 个部分 | 电话面 · 现场面 |
<!-- meta:end -->

## 题目

某聊天产品将用户的每个动作记录为一条*事件*（event）。每条事件至少包含三个字段：`user_id`、`chat_id` 和 `timestamp`（非负整数，单位为分钟）。`chat_id` 仅在同一个 `user_id` 内唯一——不同用户可能各自使用相同的 `chat_id`，因此一个会话的真实标识是二元组 `(user_id, chat_id)`，而非单独的 `chat_id`。

<details>
<summary>English Original</summary>

A chat product turns every user action into an *event*. Every event carries at least a `user_id`, a
`chat_id`, and a `timestamp` — a non-negative integer number of minutes. `chat_id` is unique only
*within* a `user_id`: two different users may independently use the same `chat_id`, so a chat's real
identity is the pair `(user_id, chat_id)`, never `chat_id` alone.

</details>

### Part 1 —— 近期事件计数

本部分假设跨所有用户与所有会话的事件均按 `timestamp` 非降序到达（Part 3 将放开此假设）。实现一个追踪器（tracker），构造时接收固定的正整数 `window`（窗口长度，单位为分钟，通常为 `15`），支持以下方法：

```py
class RecentEventCounter:
    def __init__(self, window: int): ...
    def record_event(self, user_id: str, chat_id: str, timestamp: int) -> None: ...
    def recent_count(self, user_id: str, chat_id: str) -> int: ...
```

- `record_event` 为该会话记录一条事件。
- `recent_count` 返回该会话迄今记录的所有事件中，`timestamp` 落在*窗口*（window）内的条数。窗口定义为以 `T` 结尾的连续 `window` 个整分钟，即闭区间 `[T - window + 1, T]`；其中 `T` 是截至目前传给 `record_event` 的全局最大 `timestamp`（跨所有用户与会话取最大值，而非仅限当前会话，也不是挂钟时间）。当 `window = 15` 时，窗口为 `[T - 14, T]`：第 `T - 14` 分钟计入，第 `T - 15` 分钟不计入。

变体（variant）：本题也有 5 分钟窗口的版本，除窗口常数外其余完全相同。

**内存与性能要求**：在调用序列的任意时刻，追踪器仍保存着状态的 `(user_id, chat_id)` 数量不得超过当前窗口内至少有一条事件的 `(user_id, chat_id)` 数量——内存占用只能随窗口内仍有事件的会话数伸缩，绝不能随历史累计出现过的会话总数增长。目标时间复杂度为每次调用均摊 $O(1)$。

示例（`window = 15`）：

```text
record_event('alice', 'a1', 1)
record_event('alice', 'a1', 1)      # 允许重复的 timestamp
recent_count('alice', 'a1')  -> 2   # T = 1，窗口 [-13, 1]
record_event('alice', 'a2', 3)
recent_count('alice', 'a1')  -> 2   # T 变成 3；第 1 分钟的两条事件仍在 [-11, 3] 内
recent_count('alice', 'a2')  -> 1
record_event('alice', 'a1', 17)
recent_count('alice', 'a1')  -> 1   # T = 17，窗口 [3, 17]；a1 第 1 分钟的两条事件已移出窗口，只剩新的这条
recent_count('alice', 'a2')  -> 1   # a2 第 3 分钟的事件正好落在左端点 T - 14 上，仍在窗口内
record_event('alice', 'a1', 18)
recent_count('alice', 'a1')  -> 2   # T = 18，窗口 [4, 18]
recent_count('alice', 'a2')  -> 0   # 第 3 分钟现在是 T - 15，已在窗口外
```

<details>
<summary>English Original</summary>

For this part, events across every user and chat arrive in non-decreasing order of `timestamp`
(Part 3 drops this assumption). Implement a tracker, constructed once with a fixed positive integer
`window` (a length in minutes, typically `15`), that supports the interface above.

`record_event` logs one event for that chat. `recent_count` returns how many events logged so far for
that chat have a `timestamp` inside the *window*: the `window` whole minutes ending at `T`, i.e. the closed
interval `[T - window + 1, T]`, where `T` is the largest `timestamp` passed to `record_event` so far, over
every user and chat — not the caller's own chat, and not a wall clock. With `window = 15` the window is
`[T - 14, T]`: minute `T - 14` counts, minute `T - 15` does not.

Variant: the same task is also posed with a 5-minute window; nothing changes but the constant.

At every point in the call sequence, the number of distinct `(user_id, chat_id)` pairs for which the
tracker still holds any state must not exceed the number of pairs that currently have at least one
event inside that window: it must never grow with how many distinct chats have ever been seen, only
with how many are still inside the window. Aim for amortized O(1) time per call.

Example, with `window = 15`:

```text
record_event('alice', 'a1', 1)
record_event('alice', 'a1', 1)      # duplicate timestamps are allowed
recent_count('alice', 'a1')  -> 2   # T = 1, window [-13, 1]
record_event('alice', 'a2', 3)
recent_count('alice', 'a1')  -> 2   # T is now 3; both events at 1 are still inside [-11, 3]
recent_count('alice', 'a2')  -> 1
record_event('alice', 'a1', 17)
recent_count('alice', 'a1')  -> 1   # T = 17, window [3, 17]; a1's events at 1 are out, only the new one remains
recent_count('alice', 'a2')  -> 1   # a2's event at 3 sits on the left edge T - 14, still inside
record_event('alice', 'a1', 18)
recent_count('alice', 'a1')  -> 2   # T = 18, window [4, 18]
recent_count('alice', 'a2')  -> 0   # 3 is now T - 15, outside
```

</details>

### Part 2 —— 活跃会话数

现在事件增加第四个字段 `event_type`，取值为以下三种之一：

- `"react"`：用户正在该会话中活跃互动。
- `"end_chat"`：用户显式结束了该会话（可能很久之后才发生，也可能永不发生）。
- `"message"`：用户在该会话中发送了一条消息。

一个会话处于*活跃*（active）状态，当且仅当同时满足两个条件：

1. 当前窗口内存在该会话的一条 `"react"` 事件；
2. 在该会话迄今已记录的所有事件中，这条 `"react"` 之后（指调用序列中更晚）没有记录过 `"end_chat"`。

若同一会话的 `"react"` 与 `"end_chat"` 具有相同的 `timestamp`，则以调用序列中更晚记录的那条为准（与 Part 1 相同，调用仍按 `timestamp` 非降序到达）。`"message"` 事件从不改变会话的活跃状态。

```py
class SessionActivityTracker:
    def __init__(self, window: int): ...
    def record(self, user_id: str, chat_id: str, event_type: str, timestamp: int) -> None: ...
    def active_sessions(self, user_id: str) -> int: ...
    def message_count(self, user_id: str) -> int: ...
```

- `active_sessions(user_id)` 返回该用户当前活跃的会话数。
- `message_count(user_id)` 返回该用户跨所有会话的 `"message"` 事件中，`timestamp` 落在 `[T - window + 1, T]` 内的总条数（`T` 的定义与 Part 1 相同）。
- **内存约束**：Part 1 的内存规则继续适用于判定活跃度的会话状态与消息计数；此外，凡是当前 `active_sessions` 与 `message_count` 均为 `0` 的用户，追踪器中任何仅以 `user_id` 为键的状态也不得继续保留该用户的条目。

示例（`window = 15`）：

```text
record('alice', 'a1', 'react', 0)
active_sessions('alice')  -> 1
record('alice', 'a2', 'react', 2)
active_sessions('alice')  -> 2
record('alice', 'a2', 'message', 3)       # 计入消息数，但消息从不改变会话是否活跃
active_sessions('alice')  -> 2
record('alice', 'a1', 'end_chat', 3)
active_sessions('alice')  -> 1
record('alice', 'a1', 'message', 4)       # 同样计入消息数，也不会让已结束的会话 a1 重新活跃
message_count('alice')    -> 2
active_sessions('alice')  -> 1
record('alice', 'a2', 'react', 5)         # 刷新 a2
record('bruno', 'b1', 'react', 17)        # T 变成 17；a2 第 5 分钟的 react 和两条消息都仍在 [3, 17] 内
active_sessions('alice')  -> 1
message_count('alice')    -> 2
record('bruno', 'b2', 'react', 20)        # T 变成 20；alice 的所有事件都已经落在 [6, 20] 之外
active_sessions('alice')  -> 0
message_count('alice')    -> 0
```

<details>
<summary>English Original</summary>

Events now carry a fourth field, `event_type`, one of `"react"` (the user is actively interacting with
the chat), `"end_chat"` (the user explicitly ended the chat — possibly much later, possibly never) or
`"message"` (the user sent a message in the chat). A chat is *active* if the window contains a `"react"`
for it and, among the events recorded so far for that chat, no `"end_chat"` has been recorded after that
`"react"` — "after" meaning later in the call sequence; when a `"react"` and an `"end_chat"` for the same
chat share a `timestamp`, whichever one is recorded later in the call sequence wins (timestamps are still
non-decreasing across calls, as in Part 1). A `"message"` event never changes whether a chat is active.

`active_sessions(user_id)` returns the number of that user's chats that are currently active.
`message_count(user_id)` returns the number of `"message"` events of that user, over every one of the
user's chats, whose `timestamp` is inside `[T - window + 1, T]`, with `T` as in Part 1. Part 1's memory rule
still applies, now to whatever state decides activeness and to the message counts; in addition, no state
the tracker keys by `user_id` alone may survive for a user whose `active_sessions` and `message_count`
are both currently `0`.

Example, with `window = 15`:

```text
record('alice', 'a1', 'react', 0)
active_sessions('alice')  -> 1
record('alice', 'a2', 'react', 2)
active_sessions('alice')  -> 2
record('alice', 'a2', 'message', 3)       # counted, but a message never changes whether a chat is active
active_sessions('alice')  -> 2
record('alice', 'a1', 'end_chat', 3)
active_sessions('alice')  -> 1
record('alice', 'a1', 'message', 4)       # counted too, and it does not reactivate the ended chat a1
message_count('alice')    -> 2
active_sessions('alice')  -> 1
record('alice', 'a2', 'react', 5)         # refreshes a2
record('bruno', 'b1', 'react', 17)        # T becomes 17; a2's react at 5 and both messages are inside [3, 17]
active_sessions('alice')  -> 1
message_count('alice')    -> 2
record('bruno', 'b2', 'react', 20)        # T becomes 20; all of alice's events have fallen out of [6, 20]
active_sessions('alice')  -> 0
message_count('alice')    -> 0
```

</details>

### Part 3 —— 事件乱序到达

去掉非降序假设：现在 `record` 可以按任意顺序调用，与 `timestamp` 无关。相应地，`active_sessions` 和 `message_count` 增加第二个参数 `now`，由调用方显式传入。

```py
class OutOfOrderSessionTracker:
    def __init__(self, window: int): ...
    def record(self, user_id: str, chat_id: str, event_type: str, timestamp: int) -> None: ...
    def active_sessions(self, user_id: str, now: int) -> int: ...
    def message_count(self, user_id: str, now: int) -> int: ...
```

`message_count(user_id, now)` 返回该用户跨所有会话、且 `timestamp` 落在 `[now - window + 1, now]` 内的 `"message"` 事件条数。以下三条规则精确定义本部分的语义：

1. **单调推进的时钟**：`now` 永不小于截至当时已传给 `record` 的任何 `timestamp`；在连续调用 `active_sessions` 与 `message_count` 的过程中，`now` 同样永不减小——它是单调向前推进的挂钟时间（wall clock），而非事后任意回溯的查询时刻。
2. **仅由时间戳决定活跃度**：会话是否活跃完全取决于事件携带的*时间戳*，与事件到达顺序无关。为每个会话分别维护 `last_react` 和 `last_end`——即各自 `event_type` 迄今见过的最大 `timestamp`（尚未出现时为 `-∞`）。该会话在 `now` 时刻活跃，当且仅当 `last_react >= now - window + 1` 且 `last_end <= last_react`（时间戳相等时判给 `react`）。
3. **过期丢弃与内存上界**：记 $C$ 为截至目前传入 `active_sessions`/`message_count` 的所有 `now` 与传入 `record` 的所有 `timestamp` 中的最大值。由规则 1，时钟已推进至 $C$ 且 $C$ 只增不减，因此任何满足 `timestamp <= C - window` 的 `record` 调用都不再可能影响未来任何查询的结果，直接忽略（不改变任何状态）。Part 1–2 的内存约束继续成立，仅由 $C$ 接替 Part 1 中 `T` 的角色：一个会话仅在其已知最新时间戳（`react` 或 `end_chat`）仍位于 `[C - window + 1, C]` 内时保留状态；一条消息仅在其自身时间戳位于该区间内时保留。

示例（`window = 15`）：

```text
record('alice', 'a1', 'react', 20)
active_sessions('alice', 20)  -> 1
record('alice', 'a1', 'end_chat', 18)      # 一条 end_chat，但比那条 react 更早 -> 没有影响
active_sessions('alice', 21)  -> 1
record('alice', 'a1', 'end_chat', 22)      # 一条比 react 更晚的 end_chat
active_sessions('alice', 22)  -> 0
record('alice', 'a1', 'react', 21)         # 一条迟到的 react，但仍早于那条 end_chat -> 依然是结束状态
active_sessions('alice', 23)  -> 0
record('alice', 'a1', 'react', 24)         # 一条比 end_chat 更晚的 react -> 重新活跃
active_sessions('alice', 24)  -> 1
record('alice', 'a2', 'react', 9)          # C = 24，窗口 [10, 24]；9 <= C - window -> 已过期，直接丢弃
active_sessions('alice', 24)  -> 1         # 不变：a2 从未进入状态
record('alice', 'a1', 'message', 10)       # 迟到了，但 10 正好是左端点 C - 14，所以计入
message_count('alice', 24)    -> 1
record('alice', 'a1', 'message', 9)        # 9 < 10 -> 已过期，丢弃
message_count('alice', 24)    -> 1
message_count('alice', 25)    -> 0         # 窗口 [11, 25]：10 那条消息已经过期
```

<details>
<summary>English Original</summary>

Drop the non-decreasing assumption: `record` may now be called in any order, independent of
`timestamp`. To compensate, `active_sessions` and `message_count` take an explicit second argument,
`now`.

`message_count(user_id, now)` returns the number of that user's `"message"` events, over every chat, with
`timestamp` in `[now - window + 1, now]`. Three rules pin down the semantics:

1. `now` is never smaller than any `timestamp` already passed to `record` by that point, and, across
   successive calls to `active_sessions` and `message_count`, `now` never decreases either — it is a
   forward-moving wall clock, not a value chosen after the fact.
2. Activeness is decided by the *timestamps* the events carry, not by the order they arrived in: track,
   per chat, `last_react` and `last_end`, each the largest `timestamp` seen so far for that
   `event_type` (`-∞` if none has arrived yet). The chat is active as of `now` iff
   `last_react >= now - window + 1` and `last_end <= last_react` (a tie again goes to `react`).
3. Write $C$ for the largest value seen so far among every `now` passed to `active_sessions` or
   `message_count` and every `timestamp` passed to `record`; by rule 1 the clock has already reached $C$, and $C$ only ever grows.
   A `record` call with `timestamp <= C - window` can therefore no longer change the answer to any future
   query, and changes nothing. The same memory rule as Parts 1–2 still holds, with $C$ in the role
   Part 1 gave `T`: a chat is remembered only while its most recent known timestamp, react or end_chat, is
   still inside `[C - window + 1, C]`, and a message only while its own timestamp is.

Example, with `window = 15`:

```text
record('alice', 'a1', 'react', 20)
active_sessions('alice', 20)  -> 1
record('alice', 'a1', 'end_chat', 18)      # an end_chat, but earlier than the react -> no effect
active_sessions('alice', 21)  -> 1
record('alice', 'a1', 'end_chat', 22)      # an end_chat later than the react
active_sessions('alice', 22)  -> 0
record('alice', 'a1', 'react', 21)         # a late react, but still earlier than that end_chat -> still ended
active_sessions('alice', 23)  -> 0
record('alice', 'a1', 'react', 24)         # a react later than the end_chat -> active again
active_sessions('alice', 24)  -> 1
record('alice', 'a2', 'react', 9)          # C = 24, window [10, 24]; 9 <= C - window -> already stale, dropped
active_sessions('alice', 24)  -> 1         # unchanged: a2 never entered the state
record('alice', 'a1', 'message', 10)       # arrives late, but 10 is the left edge C - 14, so it counts
message_count('alice', 24)    -> 1
record('alice', 'a1', 'message', 9)        # 9 < 10 -> stale, dropped
message_count('alice', 24)    -> 1
message_count('alice', 25)    -> 0         # window [11, 25]: the message at 10 has aged out
```

</details>

### Part 4 —— 扩大规模（口头讨论）

本部分无需编写代码，每个问题用几句话口头作答即可。假设事件量增长到每秒数百万条、分布在多台机器上，单机已无法容纳全部状态：

1. 如何将事件流分区（partition）到各台机器上，使得每台机器都能原样运行 Part 3 的算法且无需跨机通信？
2. Part 3 假设 `now` 单调前进且事件不会过度迟到。上游投递系统需要提供什么保证才能满足这一前提？对违反该保证的事件应当如何处理？
3. 某个热点 `user_id`（或某个 `chat_id`）产生的流量可能远超其他用户。此时会出现什么瓶颈？你会如何调整分区方案来应对？
4. 若某台机器崩溃并重启，它最少需要重放多少历史事件才能重建正确状态？为什么 Part 1–3 的内存约束能保证这一重放量很小？

<details>
<summary>English Original</summary>

No code is required for this part; answer each question out loud, in a few sentences. The event volume
grows to millions of events per second, spread across many machines, and no single machine can hold the
whole state.

1. How would you partition the stream across machines so each machine keeps running Part 3's algorithm
   unchanged, without talking to any other machine?
2. Part 3 assumed `now` only moves forward and no event is outrageously late. What must the upstream
   delivery system guarantee for that to hold, and what should happen to an event that violates it?
3. One `user_id`, or one `chat_id`, can produce far more traffic than the others. What breaks when that
   happens, and how would you change the partitioning to cope?
4. A machine crashes and restarts. What is the minimum history it must replay to reconstruct correct
   state, and why does the memory bound from Parts 1–3 make that amount small?

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认四点：

- **`chat_id` 的作用域**：是全局唯一，还是仅在同一用户内唯一？本题为后者，因此会话键必须是 `(user_id, chat_id)`。
- **同时间戳 `react`/`end_chat` 的平局规则**：Part 1–2 按调用顺序决胜；到了 Part 3，由于到达顺序不可依赖，便改为固定规则（平局判给 `react`），不再受调用顺序影响。
- **窗口边界的差一（off-by-one）定义**：15 分钟窗口覆盖的是 `[T - 14, T]` 而非 `[T - 15, T]`，这一边界会影响下文中的每一处比较。
- **`message` 是否计为活跃信号**：本题不计入，只有 `react` 能激活或续期会话。

<details>
<summary>English Original</summary>

Worth confirming before coding: whether `chat_id` is globally unique or only within a user (the latter
here, so every key is `(user_id, chat_id)`), how a same-`timestamp` `react`/`end_chat` tie is ordered
(call order in Parts 1–2; Part 3 shows it stops mattering once arrival order does), exactly which minutes a
15-minute window covers (`[T - 14, T]` here, not `[T - 15, T]`, an off-by-one that shows up in every
comparison below), and whether a `message` also counts as activity (no here:
only a `react` does).

</details>

### Part 1

**思路**：窗口的右端是 `T`，即所有会话中记录过的最大时间戳，所以为一个会话记录事件，可能把其他会话的事件挤出窗口。内存规则还要求：一个会话一旦在窗口内没有事件，就要立刻被遗忘，哪怕之后再也没人查询它。每个会话一个时间戳双端队列（deque）可以回答计数，但它只有在自己的会话被用到时才会被清理。所以在这些按会话的队列之外，我们再维护一个存放所有事件的全局 FIFO 队列：不论事件属于哪个会话，它都按事件离开窗口的顺序遇到它们。

**状态**：`_max_ts` 就是 `T`。`_order` 按到达顺序（此处即时间戳顺序）存放窗口内每个事件的 `(timestamp, key)`。`_per_key` 把每个键 `(user_id, chat_id)` 映射到这个会话在窗口内的时间戳队列；窗口内没有事件的会话不占键。键之所以是二元组，是因为 `chat_id` 只在同一用户内唯一。

**`record_event`**：

1. 如果 `timestamp` 更大，就把 `_max_ts` 提高到 `timestamp`，再把事件追加到 `_order` 和所属会话的队列。
2. 淘汰窗口左侧的所有事件：只要 `_order` 队头的时间戳小于 `threshold = T - window + 1`，就弹出它，并同时弹出所属会话队列的队头。左端点本身仍在窗口内，所以 15 分钟的窗口是 `[T - 14, T]`。
3. 队列被弹空的会话从 `_per_key` 中删除。

**为什么 `_order` 的队头也是所属会话队列的队头**：两者按同样的顺序追加，而且只有这个循环会弹出它们。同一会话中更早的事件在 `_order` 里也排在更前面，早已连同它在会话队列中的那一项一起被弹出，所以 `_order` 队头的事件就是它所属会话队列中剩下的最早一项。

**为什么第 3 步的删除就是全部的内存保证**：循环结束后，`_per_key` 里的每个队列都非空，而且只含窗口内的时间戳，所以 `_per_key` 恰好包含窗口内有事件的会话。没有这一步删除，出现过的每个会话都会留下一个空队列。

**`recent_count`** 返回会话队列的长度，没有队列时返回 0。它不做任何淘汰：`T` 只在 `record_event` 中改变，窗口也只在那里移动。用题目的例子走一遍，键用 `chat_id` 表示：

```text
record_event     T    threshold   从 _order 淘汰         调用后的 _per_key
alice, a1, 1     1    -13                               a1: [1]
alice, a1, 1     1    -13                               a1: [1, 1]
alice, a2, 3     3    -11                               a1: [1, 1], a2: [3]
alice, a1, 17    17   3           (1, a1), (1, a1)      a1: [17], a2: [3]
alice, a1, 18    18   4           (3, a2)               a1: [17, 18]
```

在 18 时，时间戳为 3 的事件离开窗口，`a2` 的队列被弹空，`a2` 被删除，所以对它调用 `recent_count` 返回 0。

```python
from collections import deque


class RecentEventCounter:
    # we keep one global FIFO of every event, plus one deque of timestamps per chat
    # both are in timestamp order, so an event evicted from the global front is also at the front of its chat's deque
    def __init__(self, window: int):
        self.window = window
        self._max_ts = float('-inf')  # T: the largest timestamp recorded so far
        self._order = deque()  # (timestamp, key), in arrival order == timestamp order here
        self._per_key = {}  # key -> deque of timestamps, only while one is still in the window

    def record_event(self, user_id: str, chat_id: str, timestamp: int) -> None:
        """Records an event for (user_id, chat_id) at timestamp, evicting expired events and empty chats."""
        key = (user_id, chat_id)  # warning: chat_id is unique only within a user
        self._max_ts = max(self._max_ts, timestamp)
        self._order.append((timestamp, key))
        self._per_key.setdefault(key, deque()).append(timestamp)
        # then we evict every event left of the window [T - window + 1, T]
        threshold = self._max_ts - self.window + 1  # warning: window = 15 is [T - 14, T], 15 minutes, not [T - 15, T]
        while self._order and self._order[0][0] < threshold:  # the left edge itself is still inside
            _, old_key = self._order.popleft()
            timestamps = self._per_key[old_key]
            timestamps.popleft()  # always the front of this key's own deque too, both share one order
            if not timestamps:
                del self._per_key[old_key]  # warning: this delete is the whole memory guarantee, skip it and it leaks

    def recent_count(self, user_id: str, chat_id: str) -> int:
        return len(self._per_key.get((user_id, chat_id), ()))
```

每条事件进入 `_order` 一次、最多离开一次，因此 `record_event` 为均摊 $O(1)$；`recent_count` 只需一次字典查找加上 `len(deque)`（在 Python 中为 $O(1)$，无需线性扫描）。

<details>
<summary>English Original</summary>

**The idea.** The window ends at `T`, the largest timestamp recorded for any chat, so recording an event for one
chat can push the events of other chats out of the window. The memory rule also wants a chat forgotten as soon as
it has no event in the window, even if nobody ever asks about it again. A deque of timestamps per chat answers the
counts, but it would be pruned only when its own chat is used. So next to the per-chat deques we keep one global
FIFO of every event, which meets the events in the order in which they leave the window, whatever their chat.

**State.** `_max_ts` is `T`. `_order` holds `(timestamp, key)` for every event in the window, in arrival order,
which is timestamp order here. `_per_key` maps each key `(user_id, chat_id)` to the deque of that chat's timestamps
in the window, and has no entry for a chat without one. The key is the pair because `chat_id` is unique only within
a user.

**`record_event`.**

1. Raise `_max_ts` to `timestamp` if it is larger, and append the event to `_order` and to its chat's deque.
2. Evict every event left of the window: while the timestamp at the front of `_order` is below
   `threshold = T - window + 1`, pop it, and pop its chat's deque too. The left edge itself is still inside, so a
   15-minute window is `[T - 14, T]`.
3. A chat whose deque becomes empty is deleted from `_per_key`.

**Why the front of `_order` is also the front of its chat's deque.** Both are appended in the same order, and only
this loop pops them. Every earlier event of the same chat came earlier in `_order` and has already been popped,
together with its entry in the chat's deque, so the event at the front of `_order` is the oldest one left in its
chat's deque.

**Why the delete in step 3 is the whole memory guarantee.** After the loop, every deque in `_per_key` is non-empty
and holds only timestamps in the window, so `_per_key` has exactly the chats with an event in the window. Without
the delete, every chat ever seen would keep an empty deque.

**`recent_count`** returns the length of the chat's deque, or 0 if it has none. It evicts nothing: `T` changes only
in `record_event`, so the window moves only there. The example, with keys written by their `chat_id`:

```text
record_event     T    threshold   evicted from _order   _per_key after the call
alice, a1, 1     1    -13                               a1: [1]
alice, a1, 1     1    -13                               a1: [1, 1]
alice, a2, 3     3    -11                               a1: [1, 1], a2: [3]
alice, a1, 17    17   3           (1, a1), (1, a1)      a1: [17], a2: [3]
alice, a1, 18    18   4           (3, a2)               a1: [17, 18]
```

At 18 the event at 3 leaves the window, `a2`'s deque becomes empty and `a2` is deleted, so `recent_count` returns 0
for it.

Every event enters `_order` once and leaves at most once, so `record_event` is amortized O(1);
`recent_count` is a dict lookup plus `len` of a `deque` (O(1) in Python, not a scan).

</details>

### Part 2

**思路**：一个会话处于活跃状态，当且仅当它最近一次 `react` 在窗口内，并且此后没有记录过 `end_chat`。所以我们为每个活跃会话保存它最近一次 `react` 的时间戳，并让这个 `react` 像 Part 1 的事件那样过期。`end_chat` 不需要排队等待：事件按顺序到达，它排在目前记录过的每个 `react` 之后，所以立刻结束会话。查询是按用户的，所以每个用户维护一个活跃会话计数，会话每开始或停止活跃一次，计数就加一或减一。

**状态**：

- `_last_react` 把 `(user_id, chat_id)` 映射到会话最近一次 `react` 的时间戳；一个键存在，当且仅当这个会话处于活跃状态。
- `_react_queue` 是只放 `react` 事件的 Part 1 式 FIFO 队列：按到达顺序存放 `(timestamp, user_id, chat_id)`。
- `_active_count` 把用户映射到他的活跃会话数。`bump` 调整计数，计数归零时删除这一项，所以没有活跃会话的用户不占键。
- `_message_queue` 和 `_message_count` 对消息做同样的事：一个存放 `(timestamp, user_id)` 的 FIFO 队列，以及每个用户一个计数，同样由 `bump` 维护。

**`record`** 先应用事件本身：

- `message` 进入 `_message_queue`，并让所属用户的消息计数加一；它从不触碰会话状态；
- 会话不在 `_last_react` 中时，`react` 激活它，并让所属用户的活跃计数加一；每个 `react` 都把 `_last_react[key]` 设为自己的时间戳，并进入 `_react_queue`；
- `end_chat` 如果发现会话在 `_last_react` 中，就把它删除，并让所属用户的活跃计数减一。

然后像 Part 1 一样，淘汰队列中位于窗口 `[T - window + 1, T]` 左侧的所有事件。弹出一条消息，就让所属用户的消息计数减一。弹出一个 `react` 时，只有 `_last_react` 里这个会话的值仍是这个时间戳，才把会话置为非活跃；否则这一项已经*失效*（stale），直接跳过：要么会话后来又有 `react` 取代了它（新的那项仍在队列中），要么 `end_chat` 已经让会话变为非活跃。例子的最后两次记录正好展示了这两种情况：

```text
record(bruno, b1, react, 17)    T = 17，窗口是 [3, 17]
    弹出 react (0, alice, a1)   失效：a1 在 3 时已结束，不在 _last_react 中
    弹出 react (2, alice, a2)   失效：_last_react[(alice, a2)] 是 5，来自后来的 react
    _active_count：alice 1，bruno 1    _message_count：alice 2（3 和 4 两条消息仍在窗口内）
record(bruno, b2, react, 20)    T = 20，窗口是 [6, 20]
    弹出 react (5, alice, a2)   有效：a2 置为非活跃，alice 的活跃计数降到 0，被删除
    弹出消息 (3, alice)         alice 的消息计数降到 1
    弹出消息 (4, alice)         alice 的消息计数降到 0，被删除
    _active_count：bruno 2       _message_count：空
```

**内存与时间**：队列中的每一项，不论是否失效，时间戳都在窗口内；`bump` 也不会留下计数为 0 的用户项，所以状态符合内存规则。每个事件只进入队列一次、最多离开一次，所以 `record` 为均摊 $O(1)$，两个查询都只是一次字典查找。

```python
def bump(counts: dict, user_id: str, delta: int) -> None:
    """Adds delta to counts[user_id], deleting the key if the count reaches 0."""
    counts[user_id] = counts.get(user_id, 0) + delta
    if counts[user_id] == 0:
        del counts[user_id]  # warning: the invariant Part 2 asks for, no per-user entry at 0


class SessionActivityTracker:
    # we schedule only reacts for eviction, an end_chat takes effect at once
    # a chat is active iff its key is in _last_react, and _active_count moves by one whenever that flips
    # a message only moves _message_count, and leaves _message_queue when its timestamp leaves the window
    def __init__(self, window: int):
        self.window = window
        self._max_ts = float('-inf')
        self._last_react = {}  # (user_id, chat_id) -> timestamp, present iff currently active
        self._react_queue = deque()  # (timestamp, user_id, chat_id), in arrival order
        self._active_count = {}  # user_id -> number of active chats, absent means 0
        self._message_queue = deque()  # (timestamp, user_id), in arrival order
        self._message_count = {}  # user_id -> number of messages in the window, absent means 0

    def record(self, user_id: str, chat_id: str, event_type: str, timestamp: int) -> None:
        """Records an in-order react, end_chat, or message event for (user_id, chat_id) at timestamp,
        updating per-user active and message counts and evicting expired entries."""
        self._max_ts = max(self._max_ts, timestamp)
        key = (user_id, chat_id)
        # first we apply the event itself
        if event_type == 'message':
            self._message_queue.append((timestamp, user_id))
            bump(self._message_count, user_id, 1)
        elif event_type == 'react':
            if key not in self._last_react:  # warning: only a *new* activation bumps the count
                bump(self._active_count, user_id, 1)
            self._last_react[key] = timestamp
            self._react_queue.append((timestamp, user_id, chat_id))
        else:  # 'end_chat'
            # warning: in order, an end_chat always supersedes a react already recorded for this key
            if self._last_react.pop(key, None) is not None:
                bump(self._active_count, user_id, -1)
        # then the events left of the window [T - window + 1, T] expire
        threshold = self._max_ts - self.window + 1
        while self._react_queue and self._react_queue[0][0] < threshold:
            ts, old_user, old_chat = self._react_queue.popleft()
            old_key = (old_user, old_chat)
            if self._last_react.get(old_key) == ts:  # warning: else stale, a later react or end_chat replaced it
                del self._last_react[old_key]
                bump(self._active_count, old_user, -1)
        while self._message_queue and self._message_queue[0][0] < threshold:
            _, old_user = self._message_queue.popleft()
            bump(self._message_count, old_user, -1)

    def active_sessions(self, user_id: str) -> int:
        return self._active_count.get(user_id, 0)

    def message_count(self, user_id: str) -> int:
        return self._message_count.get(user_id, 0)
```

<details>
<summary>English Original</summary>

**The idea.** A chat is active exactly while its latest `react` is in the window and no `end_chat` has been
recorded after it. So for each active chat we keep the timestamp of its latest `react`, and let that `react` expire
the way Part 1's events do. An `end_chat` needs no scheduling: events arrive in order, so it comes after every
`react` recorded so far and ends the chat at once. Queries are per user, so a count of active chats per user moves
by one whenever a chat starts or stops being active.

**State.**

- `_last_react` maps `(user_id, chat_id)` to the timestamp of the chat's latest `react`, and holds a key exactly
  while the chat is active.
- `_react_queue` is Part 1's FIFO, for `react` events only: `(timestamp, user_id, chat_id)` in arrival order.
- `_active_count` maps a user to the number of their active chats. `bump` adds to a count and deletes it when it
  reaches 0, so a user without active chats has no entry.
- `_message_queue` and `_message_count` do the same for messages: a FIFO of `(timestamp, user_id)` and a count per
  user, also kept by `bump`.

**`record`** first applies the event:

- a `message` joins `_message_queue` and bumps its user's message count; it never touches the chat state;
- a `react` of a chat not in `_last_react` activates it and bumps its user's active count, and every `react` sets
  `_last_react[key]` to its timestamp and joins `_react_queue`;
- an `end_chat` removes the chat from `_last_react`, lowering its user's active count, if it was there.

Then it evicts every queued event left of the window `[T - window + 1, T]`, as in Part 1. A popped message lowers
its user's message count. A popped `react` deactivates its chat only if `_last_react` still holds this very
timestamp for it. Otherwise the entry is *stale* and is skipped: a later `react` of the chat has replaced it and is
still queued, or an `end_chat` has deactivated the chat already. The last two records of the example show both
kinds:

```text
record(bruno, b1, react, 17)    T = 17, the window is [3, 17]
    pop react (0, alice, a1)    stale: a1 was ended at 3 and is not in _last_react
    pop react (2, alice, a2)    stale: _last_react[(alice, a2)] is 5, from a later react
    _active_count: alice 1, bruno 1    _message_count: alice 2 (the messages at 3 and 4 are inside)
record(bruno, b2, react, 20)    T = 20, the window is [6, 20]
    pop react (5, alice, a2)    current: a2 is deactivated, alice's active count drops to 0 and is deleted
    pop message (3, alice)      alice's message count drops to 1
    pop message (4, alice)      alice's message count drops to 0 and is deleted
    _active_count: bruno 2      _message_count: empty
```

**Memory and time.** Every queued entry, stale or not, has a timestamp in the window, and `bump` leaves no per-user
entry at 0, so the state meets the memory rule. Every event enters a queue once and leaves it at most once, so
`record` is amortized O(1), and both queries are one dict lookup.

</details>

### Part 3

**思路**：按调用顺序，一条 `end_chat` 之后现在可能到达一条时间戳*更早*的迟到 `react`，所以 Part 2 的规则（最后记录的事件说了算）不再成立。规则 2 改由时间戳决定，所以我们为每个会话维护两个历史最大值（running maximum）`last_react` 和 `last_end`。最大值与各个值的到达顺序无关，所以状态也与到达顺序无关。`last_end <= last_react` 的会话称为 *react 主导*（react-dominant），对应代码中的 `react_dominant`，平局判给 `react`；否则称为 *end 主导*（end-dominant）。会话处于活跃状态，当且仅当它是 react 主导，并且 `last_react` 在窗口内。

**时钟**：`_clock` 保存规则 3 中的上界 $C$，即目前见过的最大 `now` 或 `timestamp`。根据规则 1，每条记录的 `timestamp` 都是真实时钟的下界，所以 `record` 和查询一样会推动 `_clock` 前进；正是这一点保证了即便连续调用大量 `record`、中间没有任何查询，状态大小依然有界。`timestamp <= _clock - window` 的 `record` 按规则 3 直接丢弃。

**会话何时可以遗忘**：记 `M = max(last_react, last_end)`，即会话最近的已知时间戳。一旦 `M + window <= _clock`，`M` 就已离开窗口 `[C - window + 1, C]`，这个会话的记录可以删除：

- 会话不处于活跃状态，因为 `last_react <= M` 也在窗口之外，而 $C$ 不会变小；
- 此后被接受的每个 `record`，`timestamp` 至少是 `_clock - window + 1`，大于两个旧的最大值，所以新事件自己就是同类事件的最大值；另一类事件的旧最大值低于此后到来的所有时间戳，再也不会影响任何比较。

所以删除这条记录不会改变任何答案，而这正是内存规则的要求。

**一个堆承担两种任务**：会话每次 `record` 都向堆中压入 `(forget_at, user_id, chat_id, last_react, last_end)`，其中 `forget_at = M + window`，即可以遗忘这个会话的第一个 $C$ 值。`_advance` 弹出所有 `forget_at <= _clock` 的条目。对 react 主导的会话，`M` 就是 `last_react`，所以 `forget_at` 也正是它的 `react` 离开窗口的时刻：弹出时把会话置为非活跃并删除。对 end 主导的会话，它本来就不活跃，弹出时只删除记录。

**堆中的失效条目**：同一会话后来的 `record` 会压入新条目，旧条目留在堆里。每个条目都带着压入时的 `(last_react, last_end)`，所以弹出时如果发现 `_chat` 中的最大值已经不同，或者会话已不在 `_chat` 中，就把它当作失效条目跳过。`_chat` 还保存 `counted`，表示这个会话是否计入了 `_active_count`：改变 `react_dominant` 的 `record` 会翻转它，并让计数加一或减一；弹出当前有效的条目时，已计入的会话先退出计数，再删除记录。

**消息**完全不需要会话状态：一条消息计入所属用户的 `_message_count`，等它自己的时间戳不超过 `_clock - window` 时被遗忘，这由第二个存放 `(timestamp, user_id)` 的最小堆 `_messages` 负责找出。

用例子中的会话事件走一遍（每次调用都是 alice 的），a1 在 `_chat` 中的记录写成 `(last_react, last_end, counted)`，并列出每次 `record` 压入的 `forget_at`：

```text
record(a1, react, 20)      a1: (20, -inf, True)    压入 35
active_sessions(20) -> 1
record(a1, end_chat, 18)   a1: (20, 18, True)      压入 35    react 仍占主导：没有影响
active_sessions(21) -> 1
record(a1, end_chat, 22)   a1: (20, 22, False)     压入 37    alice 的活跃计数降到 0
active_sessions(22) -> 0
record(a1, react, 21)      a1: (21, 22, False)     压入 37    end_chat 仍占主导
active_sessions(23) -> 0
record(a1, react, 24)      a1: (24, 22, True)      压入 39    alice 的活跃计数又变回 1
active_sessions(24) -> 1
record(a2, react, 9)       9 <= 24 - 15：丢弃
```

例子结束时，堆里有 a1 的五个条目，只有 `forget_at` 为 39 的最后一个与 `_chat` 一致：

```text
active_sessions(35) -> 1   弹出 forget_at 为 35 的两个条目：都已失效
active_sessions(37) -> 1   弹出 forget_at 为 37 的两个条目：都已失效
active_sessions(39) -> 0   弹出 forget_at 为 39 的条目：有效，a1 置为非活跃并被删除
```

```python
import heapq

NEG_INF = float('-inf')


class OutOfOrderSessionTracker:
    # we keep two running maxima per chat, last_react and last_end, so the arrival order does not matter
    # active iff last_react >= now - window + 1 and last_end <= last_react
    # a chat can be forgotten once max(last_react, last_end) + window <= C
    # one min-heap keyed by that forget_at time evicts both: a counted chat is deactivated, any chat is dropped
    # a message is only counted, and a second min-heap forgets it once its timestamp is at most C - window
    def __init__(self, window: int):
        self.window = window
        self._clock = NEG_INF  # C: the largest `now` or `timestamp` seen so far
        self._chat = {}  # (user_id, chat_id) -> (last_react, last_end, counted)
        self._active_count = {}  # user_id -> number of active chats, absent means 0
        self._heap = []  # (forget_at, user_id, chat_id, last_react, last_end), may go stale
        self._messages = []  # min-heap of (timestamp, user_id), one entry per message in the window
        self._message_count = {}  # user_id -> number of messages in the window, absent means 0

    def record(self, user_id: str, chat_id: str, event_type: str, timestamp: int) -> None:
        """Records a possibly out-of-order event at timestamp, ignoring stale ones (<= _clock - window);
        updates chat/message state and counts, schedules eviction, and advances _clock."""
        if timestamp <= self._clock - self.window:
            return  # warning: rule 3, drop it before it costs a heap push
        if event_type == 'message':
            heapq.heappush(self._messages, (timestamp, user_id))
            bump(self._message_count, user_id, 1)
            self._advance(timestamp)
            return
        key = (user_id, chat_id)
        last_react, last_end, counted = self._chat.get(key, (NEG_INF, NEG_INF, False))
        # first we update the running maxima
        if event_type == 'react':
            last_react = max(last_react, timestamp)
        else:  # 'end_chat'
            last_end = max(last_end, timestamp)
        # warning: ties go to react, and unlike Part 2 on the two timestamps alone, never on the order they arrived in
        react_dominant = last_end <= last_react
        if react_dominant != counted:
            counted = react_dominant
            bump(self._active_count, user_id, 1 if counted else -1)
        self._chat[key] = (last_react, last_end, counted)
        # then we schedule when the chat can be forgotten: the first minute its last timestamp is out of the window
        forget_at = (last_react if react_dominant else last_end) + self.window
        heapq.heappush(self._heap, (forget_at, user_id, chat_id, last_react, last_end))
        self._advance(timestamp)  # warning: ingest evicts too, without this a query-free stream leaks

    def _advance(self, t):
        """Advances _clock to at least t, evicting expired chats and messages and updating their counts."""
        self._clock = max(self._clock, t)
        while self._heap and self._heap[0][0] <= self._clock:  # warning: '<=', at now = last + window it is out
            _, user_id, chat_id, last_react, last_end = heapq.heappop(self._heap)
            key = (user_id, chat_id)
            current = self._chat.get(key)
            if current is None or current[:2] != (last_react, last_end):
                continue  # stale: a later record() already replaced this
            if current[2]:  # was still counted, its react just aged out
                bump(self._active_count, user_id, -1)
            del self._chat[key]  # safe either way, per the derivation above
        while self._messages and self._messages[0][0] <= self._clock - self.window:
            _, user_id = heapq.heappop(self._messages)
            bump(self._message_count, user_id, -1)

    def active_sessions(self, user_id: str, now: int) -> int:
        self._advance(now)
        return self._active_count.get(user_id, 0)

    def message_count(self, user_id: str, now: int) -> int:
        self._advance(now)
        return self._message_count.get(user_id, 0)
```

每次 `record` 入堆一次，每个堆条目无论是否过期最多出堆一次，因此 `record` 与淘汰的均摊时间复杂度均为 $O(\log n)$；`active_sessions` 和 `message_count` 则在此基础上增加一次 $O(1)$ 字典查找。

<details>
<summary>English Original</summary>

**The idea.** In call order an `end_chat` can now be followed by a late `react` whose own `timestamp` is *earlier*,
so Part 2's rule, that the event recorded last wins, no longer holds. Rule 2 decides by timestamps instead, so we
keep two running maxima per chat, `last_react` and `last_end`. A maximum does not depend on the order in which its
values arrive, so neither does the state. A chat is *react-dominant* when `last_end <= last_react`
(`react_dominant` in the code; a tie goes to `react`) and *end-dominant* otherwise, and it is active iff it is
react-dominant and `last_react` is inside the window.

**The clock.** `_clock` carries rule 3's bound $C$, the largest `now` or `timestamp` seen so far. Rule 1 makes
every recorded `timestamp` a lower bound on the real clock, so `record` moves `_clock` forward just as the queries
do; that is what bounds the state through a long run of `record` calls with no query in between. A `record` with
`timestamp <= _clock - window` is dropped at once, as rule 3 allows.

**When a chat can be forgotten.** Let `M = max(last_react, last_end)`, the chat's most recent known timestamp. Once
`M + window <= _clock`, `M` has left the window `[C - window + 1, C]`, and the chat's entry can be dropped:

- the chat is not active, since `last_react <= M` is outside the window too, and $C$ never decreases;
- every `record` accepted from then on carries a `timestamp` of at least `_clock - window + 1`, above both old
  maxima, so the new event is the maximum of its type on its own, and the old maximum of the other type, being
  below every timestamp still to come, never decides a comparison again.

So dropping the entry changes no answer, and it is exactly what the memory rule asks for.

**One heap for both jobs.** Every `record` of a chat pushes `(forget_at, user_id, chat_id, last_react, last_end)`
with `forget_at = M + window`, the first value of $C$ at which the chat can be forgotten. `_advance` pops every
entry with `forget_at <= _clock`. For a react-dominant chat `M` is `last_react`, so `forget_at` is also the moment
its `react` leaves the window: the pop deactivates the chat and drops it. For an end-dominant chat, which is not
active anyway, the pop only drops it.

**Stale heap entries.** A later `record` of the chat pushes a new entry and leaves the old one in the heap. Each
entry carries the `(last_react, last_end)` it was pushed with, so a pop that finds other maxima in `_chat`, or no
entry at all, skips it as stale. `_chat` also stores `counted`, whether the chat is in `_active_count`: a `record`
that changes `react_dominant` flips it and moves the count by one, and when the current entry is popped, a counted
chat leaves the count before its entry is deleted.

**Messages** need no chat state at all: a message is counted for its user in `_message_count` and forgotten once
its own timestamp is at most `_clock - window`, which a second min-heap, `_messages`, of `(timestamp, user_id)`
finds.

The chat events of the example (every call is for alice), with a1's entry in `_chat` as
`(last_react, last_end, counted)` and the `forget_at` each `record` pushes:

```text
record(a1, react, 20)      a1: (20, -inf, True)    push 35
active_sessions(20) -> 1
record(a1, end_chat, 18)   a1: (20, 18, True)      push 35    the react still dominates: no effect
active_sessions(21) -> 1
record(a1, end_chat, 22)   a1: (20, 22, False)     push 37    alice's active count drops to 0
active_sessions(22) -> 0
record(a1, react, 21)      a1: (21, 22, False)     push 37    the end_chat still dominates
active_sessions(23) -> 0
record(a1, react, 24)      a1: (24, 22, True)      push 39    alice's active count is 1 again
active_sessions(24) -> 1
record(a2, react, 9)       9 <= 24 - 15: dropped
```

After the example the heap holds five entries for a1, and only the last one, with `forget_at` 39, matches `_chat`:

```text
active_sessions(35) -> 1   pops the two entries with forget_at 35: both stale
active_sessions(37) -> 1   pops the two entries with forget_at 37: both stale
active_sessions(39) -> 0   pops the entry with forget_at 39: current, a1 is deactivated and dropped
```

Every `record` pushes one heap entry and every entry is popped at most once, stale or not, so both
`record` and eviction are amortized $O(\log n)$; `active_sessions` and `message_count` add one dict lookup.

</details>

### Part 4

1. **按 `user_id` 分区**：每台机器原样运行 Part 3 的追踪器，无需任何跨机协调。
2. **水位线（watermark）保证**：上游投递系统需给出*水位线*承诺——即 `now` 越过某时间点后，允许事件迟到的最大容忍窗口；超出水位线的事件恰好落入规则 3 的范围，直接丢弃，无需额外特判。
3. **应对热点用户**：对热点 `user_id` 做二次按 `chat_id` 拆分；查询该用户时向对应分片扇出（fan-out）并汇总各分片的局部计数。
4. **崩溃恢复**：早于 `window` 之前的状态均已被遗忘，因此机器重启后只需重放其分区日志中最近 `window` 长度的事件即可重建完整状态，无需额外的状态快照（snapshot）。

<details>
<summary>English Original</summary>

1. Partition by `user_id`: Part 3's tracker runs unchanged on each machine, with no cross-machine
   coordination.
2. The upstream system must promise a *watermark* — how late an event may still arrive once `now` has
   passed a point; anything later is exactly rule 3's case, dropped, with no special-casing.
3. A hot `user_id` needs a second split by `chat_id`; a query for that user fans out and sums the
   partial counts.
4. State older than `window` is already forgotten, so a crashed machine only replays the last `window`
   of its partition's log — no snapshotting.

</details>

### 追问

- **零值键泄漏陷阱**：若计数归零时忘记删除字典键，所有功能性测试仍会通过，却违反了内存约束；Part 1 跑通后应第一时间检查这一点。
- **环形桶优化至 $O(1)$**：由于时间戳为整分钟且 `window` 固定，Part 3 的最小堆可替换为由 `window` 个按分钟分槽的桶组成的环形缓冲区（第 `t` 分钟落入槽 `t % window`），使每次调用重新回到均摊 $O(1)$。
- **防御回退的 `now`**：水位线属于上游投递承诺，Part 3 实现本身未作强制校验；若调用方传入小于 `_clock` 的 `now`，查询会被静默按 `_clock` 计算并返回，实际工程中值得增加一条断言进行防呆校验。

<details>
<summary>English Original</summary>

- Forgetting to delete a key whose count reaches zero passes every functional test and still breaks the
  memory rule; it is the first thing to check after Part 1 works.
- Since timestamps are whole minutes and `window` is fixed, Part 3's heaps can become a ring of `window`
  per-minute buckets (minute `t` in slot `t % window`), back to O(1) per call.
- The watermark is a promise from delivery, not something Part 3 checks; a caller passing a `now` below
  `_clock` is silently answered as of `_clock` instead — worth one assertion.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random


# --- the statement's own examples ---
c = RecentEventCounter(window=15)
c.record_event('alice', 'a1', 1)
c.record_event('alice', 'a1', 1)
assert c.recent_count('alice', 'a1') == 2
c.record_event('alice', 'a2', 3)
assert (c.recent_count('alice', 'a1'), c.recent_count('alice', 'a2')) == (2, 1)
c.record_event('alice', 'a1', 17)
assert (c.recent_count('alice', 'a1'), c.recent_count('alice', 'a2')) == (1, 1)   # 3 == T - 14 is still inside
c.record_event('alice', 'a1', 18)
assert (c.recent_count('alice', 'a1'), c.recent_count('alice', 'a2')) == (2, 0)

s = SessionActivityTracker(window=15)
s.record('alice', 'a1', 'react', 0); assert s.active_sessions('alice') == 1
s.record('alice', 'a2', 'react', 2); assert s.active_sessions('alice') == 2
s.record('alice', 'a2', 'message', 3); assert s.active_sessions('alice') == 2
s.record('alice', 'a1', 'end_chat', 3); assert s.active_sessions('alice') == 1
s.record('alice', 'a1', 'message', 4); assert (s.message_count('alice'), s.active_sessions('alice')) == (2, 1)
s.record('alice', 'a2', 'react', 5)
s.record('bruno', 'b1', 'react', 17); assert (s.active_sessions('alice'), s.message_count('alice')) == (1, 2)
s.record('bruno', 'b2', 'react', 20)
assert s.active_sessions('alice') == 0 and s.message_count('alice') == 0
assert 'alice' not in s._active_count and 'alice' not in s._message_count

o = OutOfOrderSessionTracker(window=15)
o.record('alice', 'a1', 'react', 20); assert o.active_sessions('alice', 20) == 1
o.record('alice', 'a1', 'end_chat', 18); assert o.active_sessions('alice', 21) == 1
o.record('alice', 'a1', 'end_chat', 22)
assert o.active_sessions('alice', 22) == 0 and 'alice' not in o._active_count
o.record('alice', 'a1', 'react', 21); assert o.active_sessions('alice', 23) == 0
o.record('alice', 'a1', 'react', 24); assert o.active_sessions('alice', 24) == 1
o.record('alice', 'a2', 'react', 9); assert o.active_sessions('alice', 24) == 1
o.record('alice', 'a1', 'message', 10); assert o.message_count('alice', 24) == 1
o.record('alice', 'a1', 'message', 9); assert o.message_count('alice', 24) == 1
assert o.message_count('alice', 25) == 0 and 'alice' not in o._message_count
assert o.active_sessions('alice', 99) == 0 and not o._active_count and not o._chat and not o._messages

# --- the tie rule, both ways, for Part 2 (order-dependent) and Part 3 (order-independent) ---
t = SessionActivityTracker(window=100)
t.record('alice', 'a1', 'react', 5); t.record('alice', 'a1', 'end_chat', 5)
assert t.active_sessions('alice') == 0 and not t._active_count   # later call at the same ts wins
t = SessionActivityTracker(window=100)
t.record('alice', 'a1', 'end_chat', 5); t.record('alice', 'a1', 'react', 5)
assert t.active_sessions('alice') == 1                          # ... either way round

tr_a, tr_b = OutOfOrderSessionTracker(window=100), OutOfOrderSessionTracker(window=100)
tr_a.record('alice', 'a1', 'end_chat', 5); tr_a.record('alice', 'a1', 'react', 5)
tr_b.record('alice', 'a1', 'react', 5); tr_b.record('alice', 'a1', 'end_chat', 5)
assert tr_a.active_sessions('alice', 5) == tr_b.active_sessions('alice', 5) == 1   # order no longer matters


# --- independent references: no deque/heap, no shared helper, a full scan on every query ---
def brute_recent_count(events, user_id, chat_id, window):
    if not events:
        return 0
    T = max(ts for _, _, ts in events)
    return sum(1 for uid, cid, ts in events if uid == user_id and cid == chat_id and T - window < ts <= T)


def brute_active_sessions_inorder(events, user_id, window):
    # events fed in call order == timestamp order (Part 2's assumption); ties broken by call order.
    if not events:
        return 0
    T = max(ts for _, _, _, ts in events)
    threshold = T - window + 1
    last_event = {}                      # chat_id -> (event_type, ts) of THIS user's chronologically last react/end_chat
    for uid, cid, et, ts in events:
        if uid == user_id and et != 'message':
            last_event[cid] = (et, ts)   # overwritten in call order, so it ends up as the true last one
    return sum(1 for et, ts in last_event.values() if et == 'react' and ts >= threshold)


def brute_message_count_inorder(events, user_id, window):
    if not events:
        return 0
    T = max(ts for _, _, _, ts in events)
    return sum(1 for uid, _, et, ts in events if uid == user_id and et == 'message' and T - window < ts <= T)


def brute_active_sessions_asof(events, user_id, window, now):
    # events fed in ANY order; rule 1 makes `now` at least every timestamp fed so far.
    threshold = now - window + 1
    chats = {}
    for uid, cid, et, ts in events:
        if uid != user_id or et == 'message':
            continue
        lp, lc = chats.get(cid, (None, None))
        if et == 'react':
            lp = ts if lp is None else max(lp, ts)
        else:
            lc = ts if lc is None else max(lc, ts)
        chats[cid] = (lp, lc)
    return sum(1 for lp, lc in chats.values() if lp is not None and lp >= threshold and (lc is None or lc <= lp))


def brute_message_count_asof(events, user_id, window, now):
    return sum(1 for uid, _, et, ts in events if uid == user_id and et == 'message' and now - window < ts <= now)


# --- Part 1: random cross-check, in-order arrival ---
nonzero1 = aged_out1 = 0
for seed in range(400):
    rng = random.Random(seed)
    window = rng.choice([1, 2, 5, 10])
    users, chats = [f'k{i}' for i in range(rng.randint(1, 3))], [f's{i}' for i in range(rng.randint(1, 3))]
    counter, fed, ts = RecentEventCounter(window), [], 0
    for _ in range(rng.randint(1, 40)):
        ts += rng.randint(0, 3)
        uid, cid = rng.choice(users), rng.choice(chats)
        counter.record_event(uid, cid, ts)
        fed.append((uid, cid, ts))
        for u in users:
            for c_ in chats:
                got = counter.recent_count(u, c_)
                assert got == brute_recent_count(fed, u, c_, window), (seed, u, c_, fed)
                nonzero1 += got > 0
                aged_out1 += got == 0 and any(x[:2] == (u, c_) for x in fed)
assert nonzero1 > 5000 and aged_out1 > 1000, (nonzero1, aged_out1)   # full and fully-aged windows both seen

# --- Part 2: random cross-check, in-order arrival ---
seen2 = seen2_messages = 0
for seed in range(400):
    rng = random.Random(1000 + seed)
    window = rng.choice([1, 2, 4, 8])
    users, chats = [f'k{i}' for i in range(rng.randint(1, 3))], [f's{i}' for i in range(rng.randint(1, 4))]
    tracker, fed, ts = SessionActivityTracker(window), [], 0
    for _ in range(rng.randint(1, 30)):
        ts += rng.randint(0, 3)
        uid, cid, et = rng.choice(users), rng.choice(chats), rng.choice(['react', 'react', 'end_chat', 'message'])
        tracker.record(uid, cid, et, ts)
        fed.append((uid, cid, et, ts))
        for u in users:
            got, exp = tracker.active_sessions(u), brute_active_sessions_inorder(fed, u, window)
            assert got == exp, (seed, u, got, exp, fed)
            seen2 += got > 0
            got, exp = tracker.message_count(u), brute_message_count_inorder(fed, u, window)
            assert got == exp, (seed, u, got, exp, fed)
            seen2_messages += got > 0
assert seen2 > 500 and seen2_messages > 500, (seen2, seen2_messages)   # coverage: not all zeros

# --- Part 3: random cross-check, arbitrary arrival order, against a query-time full replay ---
late_events, expired_to_zero, message_hits = 0, 0, 0
for seed in range(600):
    rng = random.Random(2000 + seed)
    window = rng.choice([1, 2, 4, 8])
    users, chats = [f'k{i}' for i in range(rng.randint(1, 3))], [f's{i}' for i in range(rng.randint(1, 3))]
    tracker, fed, now_high = OutOfOrderSessionTracker(window), [], 0
    for _ in range(rng.randint(1, 25)):
        if rng.random() < 0.7:
            ts = max(0, now_high - rng.randint(0, window + 3))     # behind now_high: out of order
            if ts <= now_high - window:
                late_events += 1
            uid, cid, et = rng.choice(users), rng.choice(chats), rng.choice(['react', 'end_chat', 'message'])
            tracker.record(uid, cid, et, ts)
            fed.append((uid, cid, et, ts))
        else:
            now_high += rng.randint(0, 3)
            for u in users:
                got = tracker.active_sessions(u, now_high)
                exp = brute_active_sessions_asof(fed, u, window, now_high)
                assert got == exp, (seed, u, now_high, got, exp, fed)
                expired_to_zero += got == 0
                got = tracker.message_count(u, now_high)
                exp = brute_message_count_asof(fed, u, window, now_high)
                assert got == exp, ('messages', seed, u, now_high, got, exp, fed)
                message_hits += got > 0
    now_high += window + 2
    for u in users:
        got = tracker.active_sessions(u, now_high)
        exp = brute_active_sessions_asof(fed, u, window, now_high)
        assert got == exp, ('final', seed, u, now_high, got, exp, fed)
        expired_to_zero += got == 0
        assert tracker.message_count(u, now_high) == brute_message_count_asof(fed, u, window, now_high), ('final', seed, u)
assert late_events > 300 and expired_to_zero > 300 and message_hits > 300, (late_events, expired_to_zero, message_hits)

# Order independence and the arrival-driven clock at once: the same record() calls in five permutations,
# each fed with no query in between, must agree with each other and with the replay.
spans = 0
for seed in range(300):
    rng = random.Random(9000 + seed)
    window = rng.choice([1, 2, 4, 8])
    users = ['kx', 'ky']
    records = [(rng.choice(users), rng.choice(['s0', 's1']), rng.choice(['react', 'end_chat', 'message']), rng.randint(0, 25))
               for _ in range(rng.randint(2, 12))]
    now = max(r[3] for r in records)
    spans += now - min(r[3] for r in records) > window
    expected = tuple((brute_active_sessions_asof(records, u, window, now), brute_message_count_asof(records, u, window, now))
                     for u in users)
    for _ in range(5):
        perm = records[:]
        rng.shuffle(perm)
        tr = OutOfOrderSessionTracker(window)
        for r in perm:
            tr.record(*r)
        assert tuple((tr.active_sessions(u, now), tr.message_count(u, now)) for u in users) == expected, (seed, records, perm)
assert spans > 150, spans   # coverage: the span often exceeds the window, so stale drops happen

# --- memory: 100,000 keys seen once and never again, under four arrival patterns ---
window, n = 100, 100_000
counter = RecentEventCounter(window)
for i in range(n):
    counter.record_event(f'k{i}', 'only', i)
assert len(counter._per_key) == window and len(counter._order) == window, len(counter._per_key)   # [T - 99, T]

tracker = SessionActivityTracker(window)
for i in range(n):
    tracker.record(f'k{i}', 'only', 'react', i)
assert max(len(tracker._last_react), len(tracker._active_count), len(tracker._react_queue)) <= window

# the same for messages, which have queues and counters of their own
tracker = SessionActivityTracker(window)
for i in range(n):
    tracker.record(f'k{i}', 'only', 'message', i)
assert max(len(tracker._message_count), len(tracker._message_queue)) <= window

# shuffled arrival and not one query: ingest alone has to keep the state bounded
tracker = OutOfOrderSessionTracker(window)
order = list(range(n))
random.Random(42).shuffle(order)
for ts in order:
    tracker.record(f'k{ts}', 'only', 'react', ts)
assert len(tracker._chat) <= window and len(tracker._heap) <= window, len(tracker._heap)
tracker = OutOfOrderSessionTracker(window)
for ts in order:
    tracker.record(f'k{ts}', 'only', 'message', ts)
assert max(len(tracker._message_count), len(tracker._messages)) <= window

# one key reacted to 100,000 times: no live heap entry per event either
tracker = OutOfOrderSessionTracker(window)
for ts in range(n):
    tracker.record('hot', 'only', 'react', ts)
assert len(tracker._chat) == 1 and len(tracker._heap) <= window, len(tracker._heap)

# identical timestamps: all 100,000 keys really are inside the window, so holding them is correct,
# and the first minute past the window, 7 + window, has to drop every one
tracker = OutOfOrderSessionTracker(window)
for i in range(n):
    tracker.record(f'k{i}', 'only', 'react', 7)
assert len(tracker._chat) == n and tracker.active_sessions('k0', 7 + window - 1) == 1
assert tracker.active_sessions('k0', 7 + window) == 0 and tracker._chat == {}

print("all checks passed")
```

</details>

</details>
