# 按请求顺序显示流式响应

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | streaming, ordering, buffering, state-machine | 2 个部分 | 电话面 |
<!-- meta:end -->

## 题目

网页通过*请求*（request）和服务器通信。页面随时可以发出新请求，前面的请求还没有响应完时也可以。请求按发出顺序编号为 `0, 1, 2, ...`。服务器对每个请求返回一个*流式响应*（streamed response）：先是若干个文本*块*（chunk），最后是一个*流结束信号*（end-of-stream signal）。服务器同时处理多个请求，所以不同响应的块会交错到达页面，后发出的请求也可能先得到响应。在同一个响应内部，块按服务器生成它们的顺序到达。

页面把所有响应按请求 id 排成一列显示。所以只要还有 id 更小的响应没有*完结*（finished），任何响应的任何部分都不能出现。任一时刻都有一个*当前请求*（current request）：响应还没有完结的最小 id。如果目前发出的请求都已完结，当前请求就是下一次 `send` 将返回的 id。当前请求独占屏幕：它的块一到达就*显示*（display），之后各请求的块则先*暂存*（hold）在内存里。当前响应完结后，就轮到下一个 id。每当一个 id 成为当前请求，为它暂存的块立即按到达顺序全部显示；如果它的响应也已完结，就继续轮到再下一个 id。所以一次调用可能显示多个响应的内容。

页面通过方法调用得知网络上发生的事件，每个事件对应一次调用。每次调用返回因这次调用而显示的块，按显示顺序排列，每个块写成 `(request_id, text)`。

<details>
<summary>English Original</summary>

A web page talks to a server through *requests*. It can send a new request at any time, also while earlier ones
are still being answered, and it numbers them in sending order: 0, 1, 2, ... The server answers each request with
a *streamed response*: a sequence of text *chunks* followed by an end-of-stream signal. The server works on many
requests at once, so the chunks of different responses reach the page interleaved, and a later request can be
answered before an earlier one. Inside one response, chunks arrive in the order the server produced them.

The page shows the responses in one column, sorted by request id, so no part of a response may appear while a
response with a smaller id is unfinished. At any moment one request is *current*: the smallest id whose response
is not finished yet (if every request sent so far is finished, it is the id that the next `send` will return).
The current request owns the screen: its chunks are *displayed* as soon as they arrive, while the chunks of any
later request are *held* in memory. Once the current response finishes, the turn passes to the next id. Whenever
an id becomes current, all chunks held for it are displayed immediately, in arrival order, and if its response
has finished as well, the turn passes on again. One call can therefore display parts of several responses.

The page learns about the traffic through method calls, one per event. Each call returns the chunks that it
causes to be displayed, in display order, as `(request_id, text)` pairs.

</details>

### Part 1 —— 按请求顺序显示

收到流结束信号的响应就算完结。实现 `OrderedDisplay`：

- `send()` 发出下一个请求，返回它的 id。第一次调用返回 0，之后依次返回 1、2、……
- `chunk(request_id, text)` 报告该请求的响应到达了一个块，`end(request_id)` 报告它的流结束信号。两者都返回这次调用显示出来的块，按显示顺序排列。
- 如果 `request_id` 不是 `send` 返回过的 id（包括负数），两者都抛出 `KeyError`；如果该响应已经结束，两者都抛出 `ValueError`。出错时页面状态不变。

```py
class OrderedDisplay:
    def __init__(self) -> None:
        """A page that has sent no request yet."""

    def send(self) -> int:
        """Sends the next request and returns its id: 0 on the first call, then 1, 2, ..."""

    def chunk(self, request_id: int, text: str) -> list[tuple[int, str]]:
        """A chunk of the response to request_id has arrived. Returns the chunks this call puts on
        the page, in display order, as (request_id, text) pairs. Raises KeyError if request_id has
        not been sent and ValueError if its response has ended; the page is unchanged then."""

    def end(self, request_id: int) -> list[tuple[int, str]]:
        """The response to request_id is complete. Returns the chunks this call puts on the page,
        as chunk does, and raises KeyError and ValueError in the same cases."""
```

示例：三个请求，响应分别是 `Seven`、`Teal` 和 `Mars`。

```text
p = OrderedDisplay()
p.send(), p.send(), p.send()   # (0, 1, 2)
p.chunk(1, "Te")               # []：当前请求是 0，所以 "Te" 先暂存
p.chunk(0, "Sev")              # [(0, 'Sev')]
p.chunk(1, "al")               # []
p.end(1)                       # []：1 已完结，但还没轮到它，当前请求仍是 0
p.chunk(2, "Ma")               # []
p.chunk(0, "en")               # [(0, 'en')]
p.end(0)                       # [(1, 'Te'), (1, 'al'), (2, 'Ma')]：1 早已完结，所以当前请求变成 2
p.chunk(2, "rs")               # [(2, 'rs')]
p.end(2)                       # []：轮到 3，而 3 还没有发出
p.send()                       # 3
p.chunk(3, "ok")               # [(3, 'ok')]：3 从发出起就是当前请求
p.chunk(7, "x")                # KeyError：请求 7 从未发出
p.end(1)                       # ValueError：响应 1 已经结束
```

<details>
<summary>English Original</summary>

A response is *finished* once its end-of-stream signal has arrived. Implement `OrderedDisplay`:

- `send()` sends the next request and returns its id.
- `chunk(request_id, text)` reports one chunk of that request's response, and `end(request_id)` reports its
  end-of-stream signal. Both return the chunks displayed by the call.
- Both raise `KeyError` if `request_id` was never returned by `send` (negative ids included) and `ValueError` if
  the response has already ended. The page is unchanged after an error.

Example with three requests, whose responses are `Seven`, `Teal` and `Mars`:

```text
p = OrderedDisplay()
p.send(), p.send(), p.send()   # (0, 1, 2)
p.chunk(1, "Te")               # []             -- 0 is current, so "Te" is held
p.chunk(0, "Sev")              # [(0, 'Sev')]
p.chunk(1, "al")               # []
p.end(1)                       # []             -- 1 is finished, but 0 still has the turn
p.chunk(2, "Ma")               # []
p.chunk(0, "en")               # [(0, 'en')]
p.end(0)                       # [(1, 'Te'), (1, 'al'), (2, 'Ma')]   -- 1 was finished, so 2 is current now
p.chunk(2, "rs")               # [(2, 'rs')]
p.end(2)                       # []             -- the turn goes to 3, which is not sent yet
p.send()                       # 3
p.chunk(3, "ok")               # [(3, 'ok')]    -- 3 has been current since it was sent
p.chunk(7, "x")                # KeyError       -- request 7 was never sent
p.end(1)                       # ValueError     -- response 1 has already ended
```

</details>

### Part 2 —— 失败与取消

响应也可能没有收到流结束信号就停止：服务器可以报告它*失败*（failed），页面也可以*取消*（cancel）这个请求，比如用户关掉了它。实现 `AbortableDisplay`，它有 Part 1 的全部方法，另加 `fail` 和 `cancel`。现在，响应结束、失败或被取消都算完结，当前请求也按这个更宽的含义来确定。响应缺失的剩余部分由一个*标记块*（marker）代替：标记块属于该请求，文本是 `[failed]` 或 `[cancelled]`。

- `fail(request_id)`：响应因错误而停止。失败之前到达的块照常显示，之后显示标记块 `(request_id, "[failed]")`。
- `cancel(request_id)`：该请求已经显示在页面上的块保留不动。它所有还没显示的内容都被丢弃，暂存着的 `[failed]` 标记块也一样。页面改为显示标记块 `(request_id, "[cancelled]")`：如果该请求是当前请求，立即显示，否则等轮到它时再显示。如果该请求已经被取消，或者已经轮过（id 比当前请求的 id 小），`cancel` 不做任何改动，返回 `[]`。
- 服务器要晚一些才知道请求被取消，所以对已取消请求的 `chunk`、`end` 和 `fail` 都不算错误：它们不做任何改动，返回 `[]`。
- 如果响应已经结束或失败，`chunk`、`end` 和 `fail` 抛出 `ValueError`。对从未发出的 id，四个方法都抛出 `KeyError`。出错时页面状态不变。

```py
class AbortableDisplay:
    # __init__, send, chunk and end as in OrderedDisplay, except that chunk and end change
    # nothing and return [] for a cancelled request, and raise ValueError after a fail too

    def fail(self, request_id: int) -> list[tuple[int, str]]:
        """The response to request_id stopped with an error: the chunks that arrived before are
        displayed as usual, then the marker (request_id, "[failed]"). Returns the chunks this call
        puts on the page. Returns [] for a cancelled request. Raises KeyError if request_id has not
        been sent and ValueError if its response has ended or failed; the page is unchanged then."""

    def cancel(self, request_id: int) -> list[tuple[int, str]]:
        """Drops every piece of request_id that is not displayed yet; the marker
        (request_id, "[cancelled]") is displayed in its place when the request is current.
        Returns the chunks this call puts on the page. Changes nothing and returns [] if the
        request is already cancelled or its turn is over. Raises KeyError if request_id has
        not been sent."""
```

示例：四个请求。

```text
p = AbortableDisplay()
p.send(), p.send(), p.send(), p.send()   # (0, 1, 2, 3)
p.chunk(2, "sun")      # []：当前请求是 0
p.chunk(0, "rain")     # [(0, 'rain')]
p.cancel(2)            # []：2 不是当前请求，暂存的 "sun" 被丢弃
p.chunk(1, "snow")     # []
p.fail(1)              # []：它的标记块暂存在 "snow" 后面
p.chunk(2, "ny")       # []：已取消请求迟到的块，忽略
p.end(0)               # [(1, 'snow'), (1, '[failed]'), (2, '[cancelled]')]：当前请求变成 3
p.chunk(3, "fog")      # [(3, 'fog')]
p.cancel(3)            # [(3, '[cancelled]')]："fog" 留在页面上
p.end(3)               # []：忽略，3 已取消
p.cancel(1)            # []：1 已经轮过
p.fail(0)              # ValueError：响应 0 已经结束
```

<details>
<summary>English Original</summary>

A response can also stop without its end-of-stream signal: the server can report that it *failed*, or the page
can *cancel* the request, for example because the user closed it. Implement `AbortableDisplay`, which has the
methods of Part 1 plus `fail` and `cancel`. A response is now finished once it has ended, failed or been
cancelled, and the current request follows this wider meaning. In place of the missing rest of the response, the
page displays one *marker*, a chunk with the text `[failed]` or `[cancelled]` that belongs to that request.

- `fail(request_id)`: the response stops with an error. The chunks that arrived before the failure are displayed
  as usual, followed by the marker `(request_id, "[failed]")`.
- `cancel(request_id)`: the chunks of the request that are on the page already stay there. Everything of it that
  is not displayed yet is dropped, a held `[failed]` marker included, and the marker `(request_id, "[cancelled]")`
  takes its place: it is displayed at once if the request is current, otherwise when its turn comes. If the
  request is already cancelled, or its turn is over (its id is smaller than the current one), `cancel` changes
  nothing and returns `[]`.
- The server learns of a cancellation late, so `chunk`, `end` and `fail` for a cancelled request are not errors:
  they change nothing and return `[]`.
- `chunk`, `end` and `fail` raise `ValueError` if the response has already ended or failed. All four raise
  `KeyError` for an id that was never sent. The page is unchanged after an error.

Example with four requests:

```text
p = AbortableDisplay()
p.send(), p.send(), p.send(), p.send()   # (0, 1, 2, 3)
p.chunk(2, "sun")      # []                 -- 0 is current
p.chunk(0, "rain")     # [(0, 'rain')]
p.cancel(2)            # []                 -- 2 is not current: the held "sun" is dropped
p.chunk(1, "snow")     # []
p.fail(1)              # []                 -- its marker is held behind "snow"
p.chunk(2, "ny")       # []                 -- a late chunk of a cancelled request is ignored
p.end(0)               # [(1, 'snow'), (1, '[failed]'), (2, '[cancelled]')]   -- 3 is current now
p.chunk(3, "fog")      # [(3, 'fog')]
p.cancel(3)            # [(3, '[cancelled]')]   -- "fog" stays on the page
p.end(3)               # []                 -- ignored: 3 is cancelled
p.cancel(1)            # []                 -- the turn of 1 is over
p.fail(0)              # ValueError         -- response 0 has already ended
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点。第一，后面的响应能否在前面的响应完结之前出现：本题不能，响应按 id 顺序逐个出现。第二，同一个响应的块之间会不会乱序：本题不会，一个响应是一条有序的流，所以只有不同响应之间的交错需要缓冲。

<details>
<summary>English Original</summary>

Points to confirm: whether a later response may appear before the earlier ones are finished (here never:
responses appear one at a time, in id order), and whether the chunks of one response can overtake each other
(here not: a response is one ordered stream, so only the interleaving of different responses needs a buffer).

</details>

### Part 1

比当前 id 小的请求都已结束，并且全部显示在页面上。所以状态只有三样：当前 id、不小于当前 id 的已结束 id 集合，以及之后每个请求的暂存块列表。对当前 id 的 `chunk` 立即返回这个块，其他 `chunk` 把块追加到所属请求的暂存列表。`end` 把 id 加入集合，然后把轮次往后传：只要当前 id 在集合里，就把它移出集合，让下一个 id 成为当前请求，并显示这个 id 的暂存块。如果 `end` 针对的是之后的某个请求，循环条件不成立，什么也不做。

每个块最多暂存一次，并且只显示一次。当前 id 只向前移动，每完结一个响应移动一步。一次 `end` 可能显示很多块，但 `m` 次调用总共只需要 $`O(m)`$ 时间。内存是暂存的块，加上已结束但还没轮到的 id。

```python
class OrderedDisplay:
    """Part 1: the current request is the smallest id whose response has not ended; its chunks
    are displayed as they arrive, and the chunks of later responses are held until their turn."""

    def __init__(self) -> None:
        """A page that has sent no request yet."""
        self._n_sent = 0
        self._current = 0  # every id below it has ended and is fully displayed
        self._ended = set()  # ended ids at or above current
        self._held = {}  # id -> chunks of a later response, in arrival order

    def send(self) -> int:
        """Sends the next request and returns its id: 0 on the first call, then 1, 2, ..."""
        self._n_sent += 1
        return self._n_sent - 1

    def _check_open(self, request_id: int) -> None:
        """Raises KeyError if request_id was not sent, or ValueError if its response has already ended."""
        if not 0 <= request_id < self._n_sent:
            raise KeyError(request_id)
        if request_id < self._current or request_id in self._ended:  # every id below current has ended
            raise ValueError(f"response {request_id} has already ended")

    def chunk(self, request_id: int, text: str) -> list[tuple[int, str]]:
        """A chunk of the response to request_id has arrived. Returns the chunks this call puts on
        the page, in display order, as (request_id, text) pairs. Raises KeyError if request_id has
        not been sent and ValueError if its response has ended; the page is unchanged then."""
        self._check_open(request_id)
        if request_id == self._current:
            return [(request_id, text)]
        self._held.setdefault(request_id, []).append(text)
        return []

    def end(self, request_id: int) -> list[tuple[int, str]]:
        """The response to request_id is complete. Returns the chunks this call puts on the page,
        as chunk does, and raises KeyError and ValueError in the same cases."""
        self._check_open(request_id)
        self._ended.add(request_id)
        shown = []
        # the turn passes on as long as the current response has ended
        while self._current in self._ended:
            self._ended.remove(self._current)
            self._current += 1
            # warning: flush before the loop tests the new current, which may have ended already
            shown += [(self._current, text) for text in self._held.pop(self._current, [])]
        return shown
```

<details>
<summary>English Original</summary>

Every id below the current one has ended and is fully on the page, so the state is the current id, the set of
ended ids at or above it, and a list of held chunks for each later request. `chunk` for the current id returns the
chunk at once, and any other `chunk` appends to the held list of its request. `end` adds the id to the set and
then passes the turn: while the current id is in the set, it leaves the set, the next id becomes current, and that
id's held chunks are displayed. An `end` for a later request leaves the loop with nothing to do.

Every chunk is held at most once and displayed exactly once, and the current id only moves forward, one step per
finished response. One `end` can display many chunks, but `m` calls take $O(m)$ time in total. Memory is the held
chunks plus the ended ids that are not yet current.

</details>

### Part 2

**每个请求一个状态**：现在有三种完结方式，所以每个请求都有一个状态：open、ended、failed 或 cancelled。所有 id 的状态都要保留，比当前 id 小的也一样，因为已取消请求迟到的块要忽略，而结束之后再来的块是错误。`_is_open` 把状态变成这些检查：请求是 open 时返回 `True`，已取消时返回 `False`；已经结束或失败时抛出 `ValueError`，id 从未发出时抛出 `KeyError`。

**标记块和普通块一样，作为所属请求的内容传递**：`_put` 立即显示当前请求的内容，或者暂存之后请求的内容，所以标记块不需要额外代码就会出现在正确的位置，也就是排在它之前收到的块后面。`_pass_turn` 把当前 id 移过所有已完结的请求，并显示为其中每个请求暂存的内容。四种事件都由这两个辅助方法搭成：

- `chunk` 在请求是 open 时放入它的文本。
- `end` 和 `fail` 共用 `_close`：它先放入标记块（`end` 没有标记块），然后才把请求标为完结、把轮次往后传。如果顺序反过来，当前请求会先失去轮次，它的 `[failed]` 就会暂存在一个再也不会成为当前请求的 id 下面。
- `cancel` 在请求已经取消、或者已经轮过时返回 `[]`。否则它丢掉该请求暂存的内容，即使它的响应已经结束或失败也一样，所以暂存的 `[failed]` 也会被丢掉；然后把请求标为已取消，放入 `[cancelled]`，再把轮次往后传。

题目的例子，每次调用之后的当前 id 和暂存内容：

```text
调用               当前      调用之后暂存的内容                   显示
chunk(2, "sun")    0         2: sun
chunk(0, "rain")   0         2: sun                               (0, 'rain')
cancel(2)          0         2: [cancelled]
chunk(1, "snow")   0         1: snow; 2: [cancelled]
fail(1)            0         1: snow, [failed]; 2: [cancelled]
chunk(2, "ny")     0         1: snow, [failed]; 2: [cancelled]    无：2 已取消
end(0)             3         -                                    (1, 'snow'), (1, '[failed]'), (2, '[cancelled]')
chunk(3, "fog")    3         -                                    (3, 'fog')
cancel(3)          4         -                                    (3, '[cancelled]')
```

**代价**：和 Part 1 一样，每个块或标记块最多暂存一次，然后被显示或丢弃一次，而当前 id 只向前移动，所以 `m` 次调用总共只需要 $`O(m)`$ 时间。内存是暂存的内容，加上每个发出的请求占的一个状态。

```python
OPEN, ENDED, FAILED, CANCELLED = "open", "ended", "failed", "cancelled"


class AbortableDisplay:
    """Part 2: a response is finished once it has ended, failed or been cancelled; the current
    request is the smallest id whose response is not finished."""

    def __init__(self) -> None:
        """A page that has sent no request yet."""
        self._state = []  # state of every sent request, indexed by id
        self._current = 0  # every id below it is finished and fully displayed
        self._held = {}  # id -> chunks and marker of a later request, in display order

    def send(self) -> int:
        """Sends the next request and returns its id: 0 on the first call, then 1, 2, ..."""
        self._state.append(OPEN)
        return len(self._state) - 1

    def _is_open(self, request_id: int) -> bool:
        """True if the stream of request_id is open, False if the request is cancelled; raises otherwise."""
        if not 0 <= request_id < len(self._state):
            raise KeyError(request_id)
        state = self._state[request_id]
        if state == CANCELLED:
            return False  # warning: traffic the server sent before it saw the cancel, not an error
        if state != OPEN:
            raise ValueError(f"response {request_id} has already {state}")
        return True

    def _put(self, request_id: int, text: str) -> list[tuple[int, str]]:
        """Displays (request_id, text) if request_id is current; otherwise holds text and returns []."""
        # a piece of the current request goes on the page now, a piece of a later one waits
        if request_id == self._current:
            return [(request_id, text)]
        self._held.setdefault(request_id, []).append(text)
        return []

    def _pass_turn(self) -> list[tuple[int, str]]:
        """Advances _current past finished requests, flushing and returning held pieces for each id
        that becomes current."""
        shown = []
        while self._current < len(self._state) and self._state[self._current] != OPEN:
            self._current += 1
            shown += [(self._current, text) for text in self._held.pop(self._current, [])]
        return shown

    def _close(self, request_id: int, state: str, marker: str | None) -> list[tuple[int, str]]:
        """Closes an open request_id as state (putting marker first if given), passes the turn,
        and returns displayed chunks; returns [] if cancelled, or raises KeyError/ValueError."""
        if not self._is_open(request_id):
            return []
        shown = [] if marker is None else self._put(request_id, marker)  # warning: before the turn passes on
        self._state[request_id] = state
        return shown + self._pass_turn()

    def chunk(self, request_id: int, text: str) -> list[tuple[int, str]]:
        """As in Part 1; a chunk for a cancelled request changes nothing and returns []."""
        return self._put(request_id, text) if self._is_open(request_id) else []

    def end(self, request_id: int) -> list[tuple[int, str]]:
        """As in Part 1; ending a cancelled request changes nothing and returns []."""
        return self._close(request_id, ENDED, None)

    def fail(self, request_id: int) -> list[tuple[int, str]]:
        """The response to request_id stopped with an error: the chunks that arrived before are
        displayed as usual, then the marker (request_id, "[failed]"). Returns the chunks this call
        puts on the page. Returns [] for a cancelled request. Raises KeyError if request_id has not
        been sent and ValueError if its response has ended or failed; the page is unchanged then."""
        return self._close(request_id, FAILED, "[failed]")

    def cancel(self, request_id: int) -> list[tuple[int, str]]:
        """Drops every piece of request_id that is not displayed yet; the marker
        (request_id, "[cancelled]") is displayed in its place when the request is current.
        Returns the chunks this call puts on the page. Changes nothing and returns [] if the
        request is already cancelled or its turn is over. Raises KeyError if request_id has
        not been sent."""
        if not 0 <= request_id < len(self._state):
            raise KeyError(request_id)
        if self._state[request_id] == CANCELLED or request_id < self._current:
            return []  # already cancelled, or its turn is over and all of it is on the page
        self._held.pop(request_id, None)  # warning: dropped even if the response has ended or failed
        self._state[request_id] = CANCELLED
        return self._put(request_id, "[cancelled]") + self._pass_turn()
```

<details>
<summary>English Original</summary>

**A state per request.** There are three ways to finish now, so each request gets a state: open, ended, failed or
cancelled. The state is kept for every id, also below the current one, because a late chunk of a cancelled
request is ignored while a chunk after an end is an error. `_is_open` turns the state into these checks: it
returns `True` for an open request and `False` for a cancelled one, and raises `ValueError` for an ended or
failed one and `KeyError` for an id never sent.

**Markers travel as ordinary pieces of their request.** `_put` displays a piece of the current request and holds a
piece of a later one, so a marker comes out in the right place, behind the chunks received before it, with no
extra code. `_pass_turn` moves the current id past every finished request, displaying what was held for each. The
four events are built from these two helpers:

- `chunk` puts its text if the request is open.
- `end` and `fail` share `_close`, which puts the marker (`end` has none) and only then marks the request finished
  and passes the turn. In the other order a current request would lose its turn first, and its `[failed]` would be
  held for an id that never becomes current again.
- `cancel` returns `[]` if the request is already cancelled or its turn is over. Otherwise it drops the held pieces
  of the request, even if its response has ended or failed, so a held `[failed]` goes too; then it marks the
  request cancelled, puts `[cancelled]` and passes the turn.

The statement's example, with the current id and the held pieces after each call:

```text
call               current   held after the call                  displayed
chunk(2, "sun")    0         2: sun
chunk(0, "rain")   0         2: sun                               (0, 'rain')
cancel(2)          0         2: [cancelled]
chunk(1, "snow")   0         1: snow; 2: [cancelled]
fail(1)            0         1: snow, [failed]; 2: [cancelled]
chunk(2, "ny")     0         1: snow, [failed]; 2: [cancelled]    nothing: 2 is cancelled
end(0)             3         -                                    (1, 'snow'), (1, '[failed]'), (2, '[cancelled]')
chunk(3, "fog")    3         -                                    (3, 'fog')
cancel(3)          4         -                                    (3, '[cancelled]')
```

**Cost.** As in Part 1, every piece is held at most once and then displayed or dropped once, and the current id
only moves forward, so `m` calls take $O(m)$ time in total. Memory is the held pieces plus one state per request
sent.

</details>

### 追问

- 当前响应很慢时，它之后的所有内容都会不受限制地暂存在内存里。如果给暂存的字节数设上限，就要规定达到上限时怎么办：可以暂停读取后面的流，让传输层的流量控制对服务器形成反压；也可以取消最后一个暂存的请求，稍后重新发送。
- 在浏览器里，块是字节，一个多字节的 UTF-8 字符可能被拆到两个块里。这时每个响应都需要自己的 `TextDecoder`，并以 `{stream: true}` 调用，不能整个页面共用一个解码器，因为不同响应的块是交错到达的。[AI 聊天机器人前端](../../system-design/ai-chatbot-frontend/README.zh.md)讲了单条流的解码。
- 一条卡住的流会挡住它之后的所有响应。给当前请求设一个定时器，`T` 秒内没有数据就取消它，可以限制等待时间。这里必须用 `cancel` 而不是 `fail`，因为服务器之后可能还会发来数据，只有取消之后，这些迟到的数据才不会引发错误。之后的请求在成为当前请求之前不需要定时器，因为在那之前它们的内容都不会显示。
- Part 2 的状态列表随发出的请求不断增长。对于比当前 id 小的请求，只需要知道它是否被取消。所以保留从当前 id 起的状态，再加一个已取消 id 的集合就够了；服务器关闭某个已取消请求的流之后，这个 id 也可以移出集合。

<details>
<summary>English Original</summary>

- While the current response is slow, everything after it is held in memory without limit. A cap on the held
  bytes needs a policy for when it is reached: pause reading the later streams, so that transport flow control
  pushes back on the server, or cancel the last held request and send it again later.
- In a browser a chunk is bytes, and a multi-byte UTF-8 character can be split between two chunks. Each response
  then needs its own `TextDecoder` called with `{stream: true}`, not one decoder for the whole page, because the
  chunks of different responses interleave; [AI Chatbot Front End](../../system-design/ai-chatbot-frontend/README.md)
  covers the decoding of a single stream.
- A stalled stream blocks every response after it. A timer on the current request that cancels it after `T`
  seconds without traffic bounds the wait. It has to be `cancel` and not `fail`, because the server may still
  send, and only after a cancel is that late traffic harmless. Later requests need no timer until they become
  current, since nothing of theirs can be displayed before that.
- The state list of Part 2 grows with every request sent. Below the current id only "cancelled or not" is still
  needed, so the states from the current id on plus a set of cancelled ids are enough, and a cancelled id can
  leave that set once the server has closed its stream.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random


def attempt(fn, *args):
    try:
        return ("ok", fn(*args))
    except (KeyError, ValueError) as exc:
        return ("err", type(exc))


# every example in the problem statement, run as written
p = OrderedDisplay()
assert (p.send(), p.send(), p.send()) == (0, 1, 2)
assert p.chunk(1, "Te") == [] and p.chunk(0, "Sev") == [(0, "Sev")]
assert p.chunk(1, "al") == [] and p.end(1) == []
assert p.chunk(2, "Ma") == [] and p.chunk(0, "en") == [(0, "en")]
assert p.end(0) == [(1, "Te"), (1, "al"), (2, "Ma")]
assert p.chunk(2, "rs") == [(2, "rs")] and p.end(2) == []
assert p.send() == 3 and p.chunk(3, "ok") == [(3, "ok")]
assert attempt(p.chunk, 7, "x") == ("err", KeyError)
assert attempt(p.end, 1) == ("err", ValueError)

p = AbortableDisplay()
assert (p.send(), p.send(), p.send(), p.send()) == (0, 1, 2, 3)
assert p.chunk(2, "sun") == [] and p.chunk(0, "rain") == [(0, "rain")]
assert p.cancel(2) == [] and p.chunk(1, "snow") == [] and p.fail(1) == []
assert p.chunk(2, "ny") == []
assert p.end(0) == [(1, "snow"), (1, "[failed]"), (2, "[cancelled]")]
assert p.chunk(3, "fog") == [(3, "fog")]
assert p.cancel(3) == [(3, "[cancelled]")]
assert p.end(3) == [] and p.cancel(1) == []
assert attempt(p.fail, 0) == ("err", ValueError)

# edge cases: nothing sent, an empty response, negative ids, errors that leave the page as it was
for make in (OrderedDisplay, AbortableDisplay):
    p = make()
    assert attempt(p.chunk, 0, "x") == ("err", KeyError) and attempt(p.end, 0) == ("err", KeyError)
    assert p.send() == 0 and p.send() == 1
    assert p.chunk(1, "b") == [] and p.end(0) == [(1, "b")]  # response 0 had no chunks at all
    assert attempt(p.chunk, -1, "x") == ("err", KeyError)
    assert attempt(p.chunk, 0, "x") == ("err", ValueError) and attempt(p.end, 0) == ("err", ValueError)
    assert p.chunk(1, "c") == [(1, "c")] and p.end(1) == []

p = AbortableDisplay()
for _ in range(3):
    p.send()
assert attempt(p.cancel, 3) == ("err", KeyError) and attempt(p.fail, -1) == ("err", KeyError)
assert p.chunk(2, "z") == [] and p.end(2) == []
assert p.cancel(2) == []                       # ended but not displayed yet: dropped all the same
assert p.chunk(0, "a") == [(0, "a")] and p.fail(0) == [(0, "[failed]")]
assert attempt(p.end, 0) == ("err", ValueError) and attempt(p.chunk, 0, "x") == ("err", ValueError)
assert p.cancel(1) == [(1, "[cancelled]"), (2, "[cancelled]")]
assert p.send() == 3 and p.chunk(3, "d") == [(3, "d")]
```

```python
class Model:
    """Written from the statement alone: a log of the accepted events, and the whole page recomputed
    from it after every call; a call returns what the page gained."""

    def __init__(self):
        self.n_sent, self.log, self.kept = 0, [], {}  # kept: chunks on the page when a request was cancelled

    def send(self):
        self.n_sent += 1
        return self.n_sent - 1

    def status(self, r):
        kinds = [kind for kind, rid, _ in self.log if rid == r]
        if "cancel" in kinds:
            return "cancel"
        return next((kind for kind in kinds if kind in ("end", "fail")), "open")

    def page(self):
        out = []
        for r in range(self.n_sent):
            chunks = [(r, text) for kind, rid, text in self.log if kind == "chunk" and rid == r]
            status = self.status(r)
            if status == "cancel":
                out += chunks[:self.kept[r]] + [(r, "[cancelled]")]
            elif status == "fail":
                out += chunks + [(r, "[failed]")]
            else:
                out += chunks
                if status == "open":
                    break
        return out

    def call(self, kind, rid, text=None):
        if not 0 <= rid < self.n_sent:
            raise KeyError(rid)
        status = self.status(rid)
        if kind == "cancel":
            if status == "cancel" or all(self.status(s) != "open" for s in range(rid + 1)):
                return []
        elif status == "cancel":
            return []
        elif status != "open":
            raise ValueError(rid)
        before = self.page()
        if kind == "cancel":
            self.kept[rid] = sum(r == rid for r, _ in before)
        self.log.append((kind, rid, text))
        after = self.page()
        assert after[:len(before)] == before  # nothing ever leaves the page
        return after[len(before):]


def server_events(rng, n_requests, aborts):
    """What the server sends for n requests, interleaved at random; each response keeps its own order."""
    streams = []
    for r in range(n_requests):
        stream = [("chunk", r, rng.choice(["a", "bc", "def"])) for _ in range(rng.randint(0, 3))]
        streams.append(stream + [("fail" if aborts and rng.random() < 0.3 else "end", r)])
    merged = []
    while any(streams):
        merged.append(rng.choice([s for s in streams if s]).pop(0))
    return merged


def trial(seed, display, aborts):
    rng = random.Random(seed)
    model, seen = Model(), {"several": 0, "errors": 0, "ignored": 0, "held_fail": 0, "dropped": 0}
    for event in server_events(rng, rng.randint(1, 7), aborts):
        while model.n_sent <= event[1]:  # a request is sent before any of its response arrives
            assert display.send() == model.send()
        calls = [event]
        if rng.random() < 0.15:  # a stray call: -1, the id not sent yet, or a finished response
            calls.append((rng.choice(["chunk", "end", "fail"] if aborts else ["chunk", "end"]),
                          rng.randint(-1, model.n_sent), "x"))
        if aborts and rng.random() < 0.2:  # the user cancels a request
            calls.insert(rng.randint(0, 1), ("cancel", rng.randrange(model.n_sent)))
        for kind, rid, *text in calls:
            args = (rid, *text) if kind == "chunk" else (rid,)
            before = model.status(rid) if 0 <= rid < model.n_sent else None
            r1, r2 = attempt(getattr(display, kind), *args), attempt(model.call, kind, *args)
            assert r1 == r2, (seed, kind, args, r1, r2)
            seen["errors"] += r1[0] == "err"
            if r1[0] == "ok":
                seen["several"] += len({r for r, _ in r1[1]}) > 1           # one call, several responses
                seen["ignored"] += kind != "cancel" and before == "cancel"  # late traffic after a cancel
                seen["held_fail"] += kind == "fail" and before == "open" and r1[1] == []
                seen["dropped"] += kind == "cancel" and before in ("end", "fail") and model.status(rid) == "cancel"
    return seen


for display, aborts, n_trials in ((OrderedDisplay, False, 300), (AbortableDisplay, True, 600)):
    totals = {}
    for seed in range(n_trials):
        for key, val in trial(seed, display(), aborts).items():
            totals[key] = totals.get(key, 0) + val
    print(display.__name__, "agrees with the model on", n_trials, "random runs:", totals)
    assert totals["several"] > 100 and totals["errors"] > 100
assert totals["ignored"] > 100 and totals["held_fail"] > 100 and totals["dropped"] > 50
```

</details>

</details>
