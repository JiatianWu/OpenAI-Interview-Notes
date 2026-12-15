# 值班告警路由

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★☆☆☆ | 中等 | SWE | intervals, binary-search, heap, simulation | 3 个部分 | 电话面 |
<!-- meta:end -->

## 题目

时间是整数，单位是分钟，所有时间都在同一个时钟上。团队和*响应人*（responder，即可以被呼叫的人）都用字符串命名。团队的*轮转*（rotation）由三样东西确定：列表 `responders`，含 `n >= 1` 个互不相同的名字；*班次长度*（shift length）`shift >= 1`；一个*锚点*（anchor）时刻。

对每个整数 `k`（包括负数），*班次*（shift）`k` 是左闭右开区间 `[anchor + k*shift, anchor + (k+1)*shift)`。在这个班次内，`responders[k mod n]` 为团队*值班*（on call），这里 `k mod n` 取 `0..n-1` 中的值。所以从锚点开始的班次由 `responders[0]` 值班；每到班次边界，值班交给下一个名字，排到最后一个名字之后再回到第一个；锚点之前的时间也按同样的规律往前延伸。

在时刻 `t` 为团队*路由*（route）一条*告警*（alert），就是找出 `t` 时刻为这个团队值班的人。

<details>
<summary>English Original</summary>

Times are integers, minutes on one clock. Teams and *responders* (the people who can be paged) are named by
strings. A team's *rotation* consists of a list `responders` of `n >= 1` distinct names, a *shift length*
`shift >= 1` and an *anchor* time. For every integer `k`, negative ones included, *shift* `k` is the half-open
interval `[anchor + k*shift, anchor + (k+1)*shift)`, and during it `responders[k mod n]` is *on call* for the team,
where `k mod n` lies in `0..n-1`. So `responders[0]` takes the shift that starts at the anchor, the duty passes to
the next name at every shift boundary and wraps around after the last name, and the pattern extends in the same
way to times before the anchor. To *route* an alert for a team at time `t` is to find who is on call for the team
at `t`.

</details>

### Part 1 —— 轮转

- `set_rotation(team, responders, anchor, shift)` 为团队设置轮转；团队已有轮转时，用新的替换旧的。它先检查参数：`responders` 为空、有名字出现两次或 `shift < 1` 时，抛出 `ValueError`，状态不变。
- `route(team, t)` 返回时刻 `t` 为团队值班的响应人，`t` 可以是任意整数。团队没有轮转时抛出 `KeyError`。

```py
class Rotations:
    def __init__(self) -> None: ...

    def set_rotation(self, team: str, responders: list[str], anchor: int, shift: int) -> None:
        """Gives the team this rotation, replacing any earlier one. Raises ValueError if responders is
        empty or names someone twice, or if shift < 1; nothing changes then."""

    def route(self, team: str, t: int) -> str:
        """The responder on call for the team at time t. Raises KeyError if the team has no rotation."""
```

示例：

```text
r = Rotations()
r.set_rotation("search", ["oak", "elm", "fir"], anchor=100, shift=60)
r.route("search", 100)    # "oak"：班次 0 是 [100, 160)
r.route("search", 160)    # "elm"：边界时刻属于从它开始的班次
r.route("search", 279)    # "fir"：班次 2 是 [220, 280)
r.route("search", 280)    # "oak"：班次 3 绕回 responders[0]
r.route("search", 99)     # "fir"：班次 -1 是 [40, 100)，而 -1 mod 3 = 2
r.route("infra", 0)       # KeyError：没有轮转
r.set_rotation("search", ["oak", "oak"], 0, 60)    # ValueError：上面的轮转保持不变
```

<details>
<summary>English Original</summary>

`set_rotation` gives a team a rotation, replacing its earlier one if there is one. It checks the rotation first:
an empty list, a name listed twice or `shift < 1` raises `ValueError` and changes nothing. `route(team, t)` returns
the responder on call for the team at time `t`, for any integer `t`, and raises `KeyError` for a team without a
rotation.

Example:

```text
r = Rotations()
r.set_rotation("search", ["oak", "elm", "fir"], anchor=100, shift=60)
r.route("search", 100)    # "oak"  -- shift 0 is [100, 160)
r.route("search", 160)    # "elm"  -- a boundary belongs to the shift that starts there
r.route("search", 279)    # "fir"  -- shift 2 is [220, 280)
r.route("search", 280)    # "oak"  -- shift 3 wraps around to responders[0]
r.route("search", 99)     # "fir"  -- shift -1 is [40, 100), and -1 mod 3 = 2
r.route("infra", 0)       # KeyError -- no rotation
r.set_rotation("search", ["oak", "oak"], 0, 60)    # ValueError -- the rotation above stays
```

</details>

### Part 2 —— 替班

*替班*（override）`(responder, start, end)` 让 `responder` 在 `[start, end)` 期间为团队值班，顶替轮转排定的人；这个响应人不必在轮转名单里。替班之间可以重叠，被几条替班同时覆盖的时刻，以最后添加的那条为准。`set_rotation` 替换团队的轮转时，团队的替班保留。

团队在 `[start, end)` 上的*时间线*（timeline）按时间顺序列出谁在值班，每一项是一个*值班段*（run）`(run_start, run_end, responder)`。第一段从 `start` 开始，其余每段从上一段的结束处开始，最后一段在 `end` 结束，相邻两段的响应人不同。

- `set_rotation(team, responders, anchor, shift)` 与 Part 1 相同，团队的替班保留。
- `add_override(team, responder, start, end)` 让 `responder` 在 `[start, end)` 期间为团队值班，优先于轮转和此前添加的每条替班。团队没有轮转时抛出 `KeyError`，`start >= end` 时抛出 `ValueError`，出错时状态不变。
- `route(team, t)` 返回覆盖 `t` 的替班中最后添加的那条的响应人；没有替班覆盖 `t` 时，返回轮转排定的响应人。团队没有轮转时抛出 `KeyError`。
- `timeline(team, start, end)` 返回团队在 `[start, end)` 上的值班段；`start >= end` 时返回 `[]`。团队没有轮转时抛出 `KeyError`。

设团队有 `m` 条替班。`route` 的时间是 $`O(\log m)`$。`timeline` 的时间是 $`O(\log m)`$，再加上与 `[start, end)` 相交的班次数和替班数成正比的时间，而不是与 `end - start` 成正比。

```py
class Schedules:
    def __init__(self) -> None: ...

    def set_rotation(self, team: str, responders: list[str], anchor: int, shift: int) -> None:
        """As in Part 1; the team keeps its overrides."""

    def add_override(self, team: str, responder: str, start: int, end: int) -> None:
        """Puts responder on call for the team during [start, end), above the rotation and every earlier
        override. Raises KeyError if the team has no rotation and ValueError if start >= end; nothing
        changes then."""

    def route(self, team: str, t: int) -> str:
        """The responder of the last added override that covers t, else the rotation's responder.
        Raises KeyError if the team has no rotation."""

    def timeline(self, team: str, start: int, end: int) -> list[tuple[int, int, str]]:
        """The runs of the team over [start, end); [] if start >= end. Raises KeyError if the team has
        no rotation."""
```

示例：

```text
s = Schedules()
s.set_rotation("search", ["oak", "elm", "fir"], anchor=0, shift=100)
s.add_override("search", "yew", 50, 120)     # yew 覆盖 [50, 120)
s.add_override("search", "ash", 100, 110)    # 添加得更晚，所以 [100, 110) 上以 ash 为准
s.add_override("search", "elm", 180, 230)    # elm 在自己的班次结束后继续值班
s.route("search", 49)     # "oak"
s.route("search", 105)    # "ash"
s.route("search", 110)    # "yew"
s.route("search", 230)    # "fir"：替班不覆盖它的结束时刻
s.timeline("search", 0, 250)
# [(0, 50, "oak"), (50, 100, "yew"), (100, 110, "ash"), (110, 120, "yew"),
#  (120, 230, "elm"), (230, 250, "fir")]：elm 的班次和 elm 的替班合成一段
```

<details>
<summary>English Original</summary>

An *override* `(responder, start, end)` puts `responder` on call for a team during `[start, end)`, in place of
whoever the rotation names; the responder need not be part of the rotation. Overrides may overlap, and at a time
covered by several of them the one added last applies. A team keeps its overrides when `set_rotation` replaces its
rotation. The *timeline* of a team over `[start, end)` lists who is on call as *runs* `(run_start, run_end,
responder)` in time order: the first run starts at `start`, every other run starts where the previous one ends,
the last one ends at `end`, and two consecutive runs have different responders. With `m` overrides on the team,
`route` takes $O(\log m)$ time, and `timeline` takes $O(\log m)$ time plus time proportional to the number of shifts
and overrides that intersect `[start, end)`, not to `end - start`.

Example:

```text
s = Schedules()
s.set_rotation("search", ["oak", "elm", "fir"], anchor=0, shift=100)
s.add_override("search", "yew", 50, 120)     # yew covers [50, 120)
s.add_override("search", "ash", 100, 110)    # added later, so ash wins on [100, 110)
s.add_override("search", "elm", 180, 230)    # elm stays on past the end of its own shift
s.route("search", 49)     # "oak"
s.route("search", 105)    # "ash"
s.route("search", 110)    # "yew"
s.route("search", 230)    # "fir"  -- an override does not cover its end
s.timeline("search", 0, 250)
# [(0, 50, "oak"), (50, 100, "yew"), (100, 110, "ash"), (110, 120, "yew"),
#  (120, 230, "elm"), (230, 250, "fir")]    -- elm's shift and elm's override form one run
```

</details>

### Part 3 —— 升级

告警针对某个团队触发，在被*确认*（acknowledge）之前一直处于打开状态。团队的*升级策略*（escalation policy）包括一条*升级链*（chain）`[c_0, ..., c_(L-1)]` 和一个*超时时长*（timeout）`T >= 1`，升级链的每一项是一个团队名。没有升级策略的团队使用升级链 `[team]`。

在时刻 `t0` 触发的告警，对每个*级别*（level）`i`（`0..L-1`）各有一次*呼叫*（page）。级别 `i` 的呼叫在 `t0 + i*T` *到期*（due），发给这一时刻为团队 `c_i` 值班的人。只要告警没有在呼叫到期之前被确认，这次呼叫就会发出。这里的“之前”指严格早于：在时刻 `a` 确认，会取消所有在 `a` 之后到期的呼叫，而恰好在 `a` 到期的呼叫仍会发出。告警一直使用它触发时生效的升级策略。

`Pager` 从一个排班对象读取谁在值班。任何带 `route(team, t)` 方法的对象都可以作为排班对象，例如 Part 2 的 `Schedules`。`Pager` 还维护一个*时钟*（clock）：`trigger`、`acknowledge` 和 `advance` 都接收当前时间 `t`，`t` 不能小于此前任何一次成功调用（三者中的任何一个）的 `t`，否则抛出 `ValueError`。抛出异常的调用不改变任何状态，时钟也不变。

- `set_policy(team, chain, timeout)` 设置团队的升级策略，替换此前的策略。`chain` 为空或 `timeout < 1` 时抛出 `ValueError`，状态不变。
- `trigger(team, t)` 在时刻 `t` 为团队触发一条告警，返回它的 id：第一条告警是 1，之后依次是 2、3、……。告警的升级链里有团队在排班对象中没有轮转时，抛出 `KeyError`。
- `acknowledge(alert_id, t)` 在时刻 `t` 确认这条告警并返回 `True`；告警已经确认过时返回 `False`，以第一次确认为准。没有这个 id 的告警时抛出 `KeyError`。
- `advance(t)` 把时钟推进到 `t`，返回到期时刻不晚于 `t`、会发出、并且此前的调用没有返回过的所有呼叫。结果按到期时刻排序，到期时刻相同时按告警 id 排序。每次呼叫用一个 `Page` 表示，字段依次是到期时刻、告警 id、级别和响应人；响应人在返回这次呼叫时才查询。

```py
class Page(NamedTuple):
    time: int          # the due time
    alert_id: int
    level: int
    responder: str


class Pager:
    def __init__(self, schedules) -> None: ...

    def set_policy(self, team: str, chain: list[str], timeout: int) -> None:
        """Sets the team's escalation policy, replacing any earlier one. Raises ValueError if chain is
        empty or timeout < 1; nothing changes then."""

    def trigger(self, team: str, t: int) -> int:
        """Raises an alert for the team at time t and returns its id: 1 for the first alert, then 2, 3, ...
        Raises KeyError if the schedules have no rotation for a team of the alert's chain."""

    def acknowledge(self, alert_id: int, t: int) -> bool:
        """Acknowledges the alert at time t and returns True; returns False if it was already acknowledged
        (the first acknowledgement counts). Raises KeyError if no alert has this id."""

    def advance(self, t: int) -> list[Page]:
        """Moves the clock to t and returns every sent page due at or before t that no earlier call
        returned, ordered by due time, then alert id. A page's responder is looked up when it is returned."""
```

示例：

```text
s = Schedules()
s.set_rotation("db", ["oak", "elm"], anchor=0, shift=60)     # [0, 60) 由 oak 值班，[60, 120) 由 elm 值班，……
s.set_rotation("db-lead", ["fir"], anchor=0, shift=1000)
p = Pager(s)
p.set_policy("db", ["db", "db", "db-lead"], timeout=10)
p.trigger("db", 55)          # 1
p.trigger("db", 58)          # 2
p.advance(60)                # [Page(55, 1, 0, "oak"), Page(58, 2, 0, "oak")]
p.acknowledge(2, 68)         # True
p.advance(80)                # [Page(65, 1, 1, "elm"), Page(68, 2, 1, "elm"), Page(75, 1, 2, "fir")]
                             # elm 从 60 起接班；68 到期的呼叫仍会发出，78 到期的不会
p.acknowledge(2, 81)         # False
p.advance(79)                # ValueError：时钟已经到了 81
p.trigger("web", 90)         # KeyError："web" 没有轮转
```

<details>
<summary>English Original</summary>

An *alert* is raised for a team and stays open until it is *acknowledged*. A team's *escalation policy* is a
*chain* `[c_0, ..., c_(L-1)]` of team names with a *timeout* `T >= 1`; a team without a policy uses the chain
`[team]`. An alert raised at time `t0` has one *page* per *level* `i` in `0..L-1`, *due* at `t0 + i*T`, which goes
to whoever is on call for team `c_i` at that time. A page is sent unless the alert was acknowledged strictly before
it is due: an acknowledgement at time `a` cancels every page due after `a`, while a page due at `a` itself is still
sent. An alert keeps the policy that was in force when it was raised.

`Pager` reads who is on call from a schedules object, any object with a `route(team, t)` method such as
`Schedules` from Part 2, and keeps a *clock*. `trigger`, `acknowledge` and `advance` take the current time `t`,
which must not be smaller than the `t` of an earlier successful call to any of the three; a smaller `t` raises
`ValueError`. A call that raises changes nothing, the clock included.

Example:

```text
s = Schedules()
s.set_rotation("db", ["oak", "elm"], anchor=0, shift=60)     # oak on [0, 60), elm on [60, 120), ...
s.set_rotation("db-lead", ["fir"], anchor=0, shift=1000)
p = Pager(s)
p.set_policy("db", ["db", "db", "db-lead"], timeout=10)
p.trigger("db", 55)          # 1
p.trigger("db", 58)          # 2
p.advance(60)                # [Page(55, 1, 0, "oak"), Page(58, 2, 0, "oak")]
p.acknowledge(2, 68)         # True
p.advance(80)                # [Page(65, 1, 1, "elm"), Page(68, 2, 1, "elm"), Page(75, 1, 2, "fir")]
                             # -- elm took over at 60; the page due at 68 is still sent, the one due at 78 is not
p.acknowledge(2, 81)         # False
p.advance(79)                # ValueError -- the clock is at 81
p.trigger("web", 90)         # KeyError -- "web" has no rotation
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点：一是在呼叫到期的同一分钟里确认告警会怎样（本题中这次呼叫仍会发出）；二是后面的级别呼叫的是该级别到期时的值班人（本题如此），还是告警触发时的值班人。

<details>
<summary>English Original</summary>

Worth confirming up front: what an acknowledgement made in the very minute a page is due does (here the page is
still sent), and whether a later level pages whoever is on call when that level is due, as here, or whoever was on
call when the alert was raised.

</details>

### Part 1

班次 `k` 从 `anchor + k*shift` 开始，持续 `shift` 分钟，所以包含 `t` 的班次是 `k = floor((t - anchor) / shift)`，答案是 `responders[k mod n]`。Python 的 `//` 和 `%` 都按向负无穷取整的规则计算，所以锚点之前的时间不需要特殊处理。`set_rotation` 先校验再保存，被拒绝的调用不会改动原来的轮转。`route` 的时间是 $`O(1)`$。

```python
class Rotations:
    """Part 1: one rotation per team; the shift that contains t is floor((t - anchor) / shift)."""

    def __init__(self) -> None:
        self._rotations: dict[str, tuple[list[str], int, int]] = {}  # team -> (responders, anchor, shift)

    def set_rotation(self, team: str, responders: list[str], anchor: int, shift: int) -> None:
        """Gives the team this rotation, replacing any earlier one. Raises ValueError if responders is
        empty or names someone twice, or if shift < 1; nothing changes then."""
        if not responders or len(set(responders)) != len(responders) or shift < 1:
            raise ValueError("a rotation needs distinct responders and shift >= 1")
        self._rotations[team] = (list(responders), anchor, shift)  # we copy the list, the caller may reuse it

    def route(self, team: str, t: int) -> str:
        """The responder on call for the team at time t. Raises KeyError if the team has no rotation."""
        responders, anchor, shift = self._rotations[team]  # KeyError for a team without a rotation
        k = (t - anchor) // shift  # warning: floor division; C++ and Java truncate toward 0, wrong for t < anchor
        return responders[k % len(responders)]  # with a positive divisor, Python's % is never negative
```

<details>
<summary>English Original</summary>

Shift `k` starts at `anchor + k*shift` and lasts `shift` minutes, so the shift that contains `t` is
`k = floor((t - anchor) / shift)` and the answer is `responders[k mod n]`. Python's `//` and `%` round toward minus
infinity, so a time before the anchor needs no special case. `set_rotation` validates before it stores, so a
rejected call leaves the old rotation in place. `route` takes $O(1)$ time.

</details>

### Part 2

**思路**：替班之间会互相覆盖，但任何时刻真正生效的只有一条：覆盖这个时刻的替班里最后添加的那条。所以我们不存原始的替班，而是存它们叠在一起之后还露在外面的部分。

**片段**：把每条替班想成一张纸条，按添加顺序一张张铺上去，后加的压在上面。从上往下看，每个时刻露出来的是最上面那张，也就是覆盖这个时刻的替班里最后添加的那条。露出来的部分是一些互不相交的区间，称为*片段*（piece），每个片段带着所属替班的响应人。后加的替班可能把先前的一条切成几个片段，也可能把它完全盖住。题目的例子里，每次添加之后的片段是：

```text
添加 yew [50, 120)   →  [50, 120) yew
添加 ash [100, 110)  →  [50, 100) yew、[100, 110) ash、[110, 120) yew
添加 elm [180, 230)  →  [50, 100) yew、[100, 110) ash、[110, 120) yew、[180, 230) elm
```

**终点为什么也有序**：片段按起点排序存进列表。片段互不相交，起点靠前的片段一定在下一个片段开始之前就结束了，所以终点也是升序的，可以在终点上做二分查找。

**`route(t)`**：终点不超过 `t` 的片段整个在 `t` 的左边，不可能覆盖 `t`，所以唯一的候选是第一个终点大于 `t` 的片段，在终点上用一次 `bisect_right` 就能找到，时间是 $`O(\log m)`$。这个片段的起点不超过 `t` 时，`t` 在片段里，返回它的响应人；它的起点大于 `t`，或者根本没有这样的片段时，`t` 落在片段之间的空隙里，没有替班覆盖它，退回到轮转。

**`add_override(s, e)`**：新替班是最后添加的，在 `[s, e)` 上它压过一切，所以只要把它铺在片段的最上面：

1. 找出与 `[s, e)` 重叠的片段。终点不超过 `s` 的片段都在左边，所以重叠从第一个终点大于 `s` 的片段开始（下标 `lo`，二分得到），一直往右，直到片段的起点不小于 `e` 为止（下标 `hi`）。重叠的片段就是连续的一段 `pieces[lo:hi]`。
2. 这一段的两端可能伸出 `[s, e)`：第一个片段可能在 `s` 之前就开始了，保留它在 `s` 之前的部分；最后一个片段可能在 `e` 之后才结束，保留它在 `e` 之后的部分。中间的部分都被新替班盖住，直接丢掉。
3. 用“左边伸出的部分、新片段 `[s, e)`、右边伸出的部分”替换 `pieces[lo:hi]`。例子里添加 ash `[100, 110)` 时，重叠的只有 `[50, 120) yew`，它两头都伸了出去，于是被切成 `[50, 100) yew`、`[100, 110) ash`、`[110, 120) yew` 三段。

**添加的代价**：一次添加最多产生三个片段，被盖住的片段删掉后不会再回来。每个片段只创建一次、最多删除一次，而 `m` 次添加最多创建 `3m` 个片段，所以在所有添加中，遍历重叠片段的循环合计只走 $`O(m)`$ 步，均摊到每次是 $`O(1)`$；每次添加让片段数最多增加两个，所以片段总数少于 `2m`。剩下的开销是切片赋值 `pieces[lo:hi] = new`，它要把列表后面的元素整体挪动，最多移动 $`O(m)`$ 个引用，但只是一次内存移动；换成平衡搜索树可以降到 $`O(\log m)`$。

**`set_rotation`** 只替换轮转，`setdefault` 不会动片段列表，所以换了轮转之后，已有的替班照样生效。

**`timeline(start, end)`**：让时间 `t` 从 `start` 走到 `end`，同时用下标 `j` 指向第一个终点大于 `t` 的片段（开始时二分一次）。每一步：

- 如果 `j` 号片段已经开始（起点不超过 `t`），`t` 就在片段里：输出到片段终点和 `end` 中较早的那个，然后 `j` 前进一位；
- 否则 `t` 在空隙里：向轮转查出 `t` 时刻的值班人和这个班次的结束时刻，输出到班次结束、下一个片段的起点和 `end` 三者中最早的那个；
- 如果新的一段和上一段是同一个响应人，就延长上一段，不另开一段，因为相邻两段的响应人必须不同。

用例子在 `[0, 250)` 上走一遍：

```text
t = 0    空隙：轮转是 oak，班次到 100；下一个片段从 50 开始    →  (0, 50, "oak")
t = 50   片段 [50, 100) yew                                   →  (50, 100, "yew")
t = 100  片段 [100, 110) ash                                  →  (100, 110, "ash")
t = 110  片段 [110, 120) yew                                  →  (110, 120, "yew")
t = 120  空隙：轮转是 elm，班次到 200；下一个片段从 180 开始   →  (120, 180, "elm")
t = 180  片段 [180, 230) elm，和上一段是同一个人，于是合并     →  (120, 230, "elm")
t = 230  空隙：轮转是 fir，班次到 300；后面没有片段了           →  (230, 250, "fir")
```

**时间线的代价**：每一步都停在片段边界、班次边界或 `end` 上，所以步数与和 `[start, end)` 相交的片段数、班次数成正比。片段的边界都是某条替班的端点，所以如果有 `k` 条替班与 `[start, end)` 相交，相交的片段最多 `2k + 1` 个。再加上开始时的一次二分，`timeline` 的时间是 $`O(\log m)`$ 加上与相交的班次数和替班数成正比的时间，与 `end - start` 无关。

```python
import bisect


class Schedules:
    """Part 2: rotations plus overrides; the visible parts of a team's overrides are kept as sorted pieces."""
    # at each time only the last added override that covers it is visible, so the visible parts are disjoint;
    # sorted by start, their ends ascend too, and t lies in the first piece ending after t, if that one starts by t

    def __init__(self) -> None:
        self._rotations: dict[str, tuple[list[str], int, int]] = {}  # team -> (responders, anchor, shift)
        self._pieces: dict[str, list[tuple[int, int, str]]] = {}  # team -> [(start, end, responder)], by start

    def set_rotation(self, team: str, responders: list[str], anchor: int, shift: int) -> None:
        """Sets or replaces the team's rotation while keeping its overrides. Raises ValueError without
        changing state if responders is empty or has duplicates, or if shift < 1."""
        if not responders or len(set(responders)) != len(responders) or shift < 1:
            raise ValueError("a rotation needs distinct responders and shift >= 1")
        self._rotations[team] = (list(responders), anchor, shift)
        self._pieces.setdefault(team, [])  # warning: setdefault, not =: a new rotation keeps the overrides

    def _rotation_at(self, team: str, t: int) -> tuple[str, int]:
        """The responder the rotation puts on call at t, and the end of that shift."""
        responders, anchor, shift = self._rotations[team]
        k = (t - anchor) // shift
        return responders[k % len(responders)], anchor + (k + 1) * shift

    def _first_ending_after(self, team: str, t: int) -> int:
        """Index of the first override piece for team ending strictly after t (or len if none)."""
        return bisect.bisect_right(self._pieces[team], t, key=lambda piece: piece[1])

    def add_override(self, team: str, responder: str, start: int, end: int) -> None:
        """Puts responder on call for team during [start, end), above the rotation and earlier overrides.
        Raises KeyError if team has no rotation or ValueError if start >= end; nothing changes then."""
        if team not in self._rotations:
            raise KeyError(team)
        if start >= end:
            raise ValueError("an override needs start < end")
        pieces = self._pieces[team]
        # the pieces that overlap [start, end) are the run lo..hi-1
        lo = hi = self._first_ending_after(team, start)
        while hi < len(pieces) and pieces[hi][0] < end:
            hi += 1
        new = [(start, end, responder)]
        if lo < hi and pieces[lo][0] < start:  # we keep what sticks out on the left
            new.insert(0, (pieces[lo][0], start, pieces[lo][2]))
        if lo < hi and pieces[hi - 1][1] > end:  # and on the right
            new.append((end, pieces[hi - 1][1], pieces[hi - 1][2]))
        pieces[lo:hi] = new

    def route(self, team: str, t: int) -> str:
        """The responder of the last added override that covers t, else the rotation's responder.
        Raises KeyError if the team has no rotation."""
        if team not in self._rotations:
            raise KeyError(team)
        pieces = self._pieces[team]
        j = self._first_ending_after(team, t)
        if j < len(pieces) and pieces[j][0] <= t:  # warning: the first piece ending after t may start after t
            return pieces[j][2]
        return self._rotation_at(team, t)[0]

    def timeline(self, team: str, start: int, end: int) -> list[tuple[int, int, str]]:
        """Returns maximal (start, end, responder) runs for team over [start, end), or [] if
        start >= end. Raises KeyError if the team has no rotation."""
        if team not in self._rotations:
            raise KeyError(team)
        pieces = self._pieces[team]
        ans = []
        j, t = self._first_ending_after(team, start), start
        while t < end:
            if j < len(pieces) and pieces[j][0] <= t:  # inside a piece: up to its end
                who, run_end = pieces[j][2], min(pieces[j][1], end)
                j += 1
            else:  # in a gap: the rotation, up to the end of the shift or the start of the next piece
                who, shift_end = self._rotation_at(team, t)
                run_end = min(shift_end, end, pieces[j][0] if j < len(pieces) else end)
            if ans and ans[-1][2] == who:  # warning: runs are maximal, so the same responder extends the last run
                ans[-1] = (ans[-1][0], run_end, who)
            else:
                ans.append((t, run_end, who))
            t = run_end
        return ans
```

<details>
<summary>English Original</summary>

**The idea.** Overrides can cover one another, but at any time only one of them counts: the last added override
that covers that time. So instead of the raw overrides we store what is left visible once they are stacked up.

**Pieces.** Think of each override as a strip of paper laid down in the order the overrides were added, later strips
on top. Looking from above, at each time you see the top strip, the last added override that covers that time. The
visible parts are disjoint intervals, the *pieces*, each carrying the responder of its override. A later override
can cut an earlier one into several pieces or hide it completely. In the example, the pieces after each add are:

```text
add yew [50, 120)   ->  [50, 120) yew
add ash [100, 110)  ->  [50, 100) yew, [100, 110) ash, [110, 120) yew
add elm [180, 230)  ->  [50, 100) yew, [100, 110) ash, [110, 120) yew, [180, 230) elm
```

**Why the ends are sorted too.** The pieces are kept in a list sorted by start. Since they are disjoint, a piece
that starts earlier ends before the next one starts, so their ends are in ascending order as well, and we can bisect
on them.

**`route(t)`.** A piece that ends at or before `t` lies entirely to the left of `t` and cannot cover it, so the only
candidate is the first piece that ends after `t`; one `bisect_right` on the ends finds it in $O(\log m)$ time. If
that piece starts at or before `t`, `t` is inside it and we return its responder. If it starts after `t`, or there
is no such piece, `t` falls in a gap between pieces, no override covers it, and we fall back to the rotation.

**`add_override(s, e)`.** The new override is the last added, so on `[s, e)` it beats everything, and we lay it on
top of the pieces:

1. Find the pieces that overlap `[s, e)`. Pieces that end at or before `s` lie to the left, so the overlap starts
   at the first piece that ends after `s` (index `lo`, found by bisection) and goes on while the pieces start before
   `e` (up to index `hi`). The overlapping pieces are the contiguous run `pieces[lo:hi]`.
2. The run may stick out of `[s, e)` at both ends: its first piece may start before `s`, and we keep its part
   before `s`; its last piece may end after `e`, and we keep its part after `e`. Everything in between is covered by
   the new override and dropped.
3. Replace `pieces[lo:hi]` with the left remainder, the new piece `[s, e)` and the right remainder. Adding ash
   `[100, 110)` in the example overlaps only `[50, 120) yew`, which sticks out on both sides, so it becomes
   `[50, 100) yew`, `[100, 110) ash` and `[110, 120) yew`.

**Cost of an add.** An add creates at most three pieces, and the pieces it covers are deleted for good. Each piece
is created once and deleted at most once, and `m` adds create at most `3m` pieces, so the loop over the overlapping
pieces takes $O(m)$ steps over all adds together, amortised $O(1)$ per add; an add also raises the number of pieces
by at most two, so there are fewer than `2m` of them. What remains is the splice `pieces[lo:hi] = new`, which shifts
the rest of the list: up to $O(m)$ references, but in one memory move. A balanced search tree would bring it to
$O(\log m)$.

**`set_rotation`** replaces only the rotation; `setdefault` leaves the list of pieces alone, so the overrides stay in
force under the new rotation.

**`timeline(start, end)`.** Walk a time `t` from `start` to `end`, with an index `j` on the first piece that ends
after `t` (one bisection at the start). At each step:

- if piece `j` has started (it starts at or before `t`), `t` is inside it: emit up to the piece's end or `end`,
  whichever comes first, and move `j` on;
- otherwise `t` is in a gap: ask the rotation who is on call at `t` and when that shift ends, and emit up to the end
  of the shift, the start of the next piece or `end`, whichever comes first;
- if the new run has the same responder as the previous one, extend the previous run instead, since consecutive
  runs must have different responders.

The example over `[0, 250)`:

```text
t = 0    gap: the rotation has oak until 100, the next piece starts at 50    ->  (0, 50, "oak")
t = 50   piece [50, 100) yew                                               ->  (50, 100, "yew")
t = 100  piece [100, 110) ash                                              ->  (100, 110, "ash")
t = 110  piece [110, 120) yew                                              ->  (110, 120, "yew")
t = 120  gap: the rotation has elm until 200, the next piece starts at 180  ->  (120, 180, "elm")
t = 180  piece [180, 230) elm, the same responder, so the last run grows    ->  (120, 230, "elm")
t = 230  gap: the rotation has fir until 300, and no piece is left          ->  (230, 250, "fir")
```

**Cost of a timeline.** Every step ends at a piece boundary, a shift boundary or `end`, so the number of steps is
proportional to the number of pieces and shifts that intersect `[start, end)`. Every piece boundary is an endpoint
of some override, so if `k` overrides intersect `[start, end)`, at most `2k + 1` pieces do. With the bisection at the
start, `timeline` takes $O(\log m)$ time plus time proportional to the shifts and overrides that intersect
`[start, end)`, not to `end - start`.

</details>

### Part 3

**每条告警只有一个待发呼叫**：一条告警只有下一个级别可能到期，所以对每条还有级别没发的告警，堆里只放一项（到期时刻，告警 id，级别）。`advance(t)` 弹出所有到期时刻不晚于 `t` 的项。如果告警在到期时刻之前已被确认，就丢掉这一项；后面的级别也一起消失，因为再也没有操作会压入它们。否则查询响应人，记下这次呼叫，再把下一个级别压入堆，到期时刻晚 `T`。项按（到期时刻，告警 id）的顺序出堆，而新压入的级别比刚弹出的项到期更晚，所以结果自然有序。设有 `P` 条打开的告警，每次呼叫需要 $`O(\log P)`$ 的堆操作时间，外加一次 `route`。

**为什么同一时刻以呼叫为准**：三个方法共用一个时钟。如果在时刻 `a` 的确认也取消在 `a` 到期的呼叫，结果就取决于同一时刻两次调用的先后：先调用的 `advance(a)` 已经返回了这次呼叫。规定为“严格早于”之后，能取消 `d` 时刻到期呼叫的确认，时间都小于 `d`，所以它一定发生在时刻 `d` 及以后的所有调用之前。时钟一到 `d`，这次呼叫发不发就确定了。

```python
import heapq
from typing import NamedTuple


class Page(NamedTuple):
    time: int  # the due time
    alert_id: int
    level: int
    responder: str


class Pager:
    """Part 3: an alert climbs its escalation chain, one level per timeout, until it is acknowledged."""
    # the next page of every open alert waits in a heap ordered by (due time, alert id);
    # a level is pushed only when the level before it is sent, so an acknowledged alert needs no cleanup

    def __init__(self, schedules) -> None:
        self.schedules = schedules
        self._policies: dict[str, tuple[list[str], int]] = {}  # team -> (chain, timeout)
        self._alerts: list[tuple[list[str], int]] = []  # alert id - 1 -> (chain, timeout) when raised
        self._acked_at: dict[int, int] = {}  # alert id -> time of its first acknowledgement
        self._due: list[tuple[int, int, int]] = []  # heap of (due time, alert id, level)
        self._now: int | None = None  # the time of the last successful call

    def _check_clock(self, t: int) -> None:
        """Raises ValueError if t is earlier than the clock; does not advance the clock."""
        if self._now is not None and t < self._now:
            raise ValueError(f"time {t} is before the clock ({self._now})")

    def set_policy(self, team: str, chain: list[str], timeout: int) -> None:
        """Sets the team's escalation policy, replacing any earlier one. Raises ValueError if chain is
        empty or timeout < 1; nothing changes then."""
        if not chain or timeout < 1:
            raise ValueError("a policy needs a non-empty chain and timeout >= 1")
        self._policies[team] = (list(chain), timeout)

    def trigger(self, team: str, t: int) -> int:
        """Raises an alert for team at time t and returns its 1-based id. Raises ValueError if t is
        before the clock or KeyError if any chain team has no rotation; nothing changes then."""
        self._check_clock(t)
        chain, timeout = self._policies.get(team, ([team], 1))  # no policy: the team alone, never escalated
        for name in chain:
            self.schedules.route(name, t)  # warning: an unknown team must fail now, not inside a later advance
        self._now = t
        self._alerts.append((chain, timeout))  # the alert keeps this policy even if it is replaced later
        alert_id = len(self._alerts)
        heapq.heappush(self._due, (t, alert_id, 0))
        return alert_id

    def acknowledge(self, alert_id: int, t: int) -> bool:
        """Records the first acknowledgement of alert_id at time t (True if newly acknowledged, else
        False). Raises ValueError if t is before the clock or KeyError if alert_id is unknown."""
        self._check_clock(t)
        if not 1 <= alert_id <= len(self._alerts):
            raise KeyError(alert_id)
        self._now = t
        if alert_id in self._acked_at:
            return False
        self._acked_at[alert_id] = t
        return True

    def advance(self, t: int) -> list[Page]:
        """Advances the clock to t and returns all unsent, uncancelled pages due <= t in (time, alert_id)
        order, resolving responders now. Raises ValueError if t is before the clock."""
        self._check_clock(t)
        self._now = t
        ans = []
        while self._due and self._due[0][0] <= t:
            due, alert_id, level = heapq.heappop(self._due)
            acked_at = self._acked_at.get(alert_id)
            if acked_at is not None and acked_at < due:  # warning: an acknowledgement at the due time is too late
                continue  # this level and every later one are dropped
            chain, timeout = self._alerts[alert_id - 1]
            ans.append(Page(due, alert_id, level, self.schedules.route(chain[level], due)))
            if level + 1 < len(chain):
                heapq.heappush(self._due, (due + timeout, alert_id, level + 1))
        return ans
```

<details>
<summary>English Original</summary>

**One pending page per alert.** Only the next level of an alert can come due, so a heap holds one entry
`(due time, alert id, level)` per alert that still has levels to send. `advance(t)` pops every entry due at or before
`t`. If the alert was acknowledged before the due time, the entry is dropped, and with it every later level, since
nothing pushes them; otherwise the responder is looked up, the page is recorded and the next level is pushed `T`
later. Entries leave the heap in (due time, alert id) order and a pushed level is due after the popped one, so the
result comes out sorted. Each page costs $O(\log P)$ heap time for `P` open alerts, plus one `route`.

**Why a tie goes to the page.** The three calls share one clock. If an acknowledgement at time `a` also cancelled
the page due at `a`, the outcome would depend on the order of two calls made at the same time, because an
`advance(a)` made first would already have returned that page. With "strictly before", every acknowledgement that
can cancel a page due at `d` has a time below `d`, so it was made before any call at time `d` or later, and the page's
fate is settled once the clock reaches `d`.

</details>

### 追问

- 去重：已有打开告警的团队再次 `trigger` 时，挂到那条告警上，不再重新呼叫；这时要按团队或显式的去重键查找打开的告警。
- 重复升级链：最后一个级别之后，从级别 0 重新开始，最多重复 `R` 次；堆中的项带上轮次。
- 删除替班：“画”的做法已经丢掉了被删替班盖住的内容，所以要保留所有替班，并用区间树找出覆盖 `t` 的替班中 id 最大的那条，每次查询和修改都是 $`O(\log m)`$。
- 按当地时间交接：“当地 09:00”在夏令时切换前后相隔的分钟数不固定，所以班次边界要从日历（`zoneinfo`）算出来，而不是用 `anchor + k*shift`。

<details>
<summary>English Original</summary>

- Deduplication: a `trigger` for a team that already has an open alert attaches to that alert instead of paging
  again; open alerts are then looked up by team, or by an explicit deduplication key.
- Repeating the chain: after the last level, start again at level 0 up to `R` times; the heap entry carries the
  round number.
- Deleting an override: painting has thrown away what the deleted override covered, so keep every override and
  find the last added one that covers `t` with an interval tree that returns the largest id among the covering
  intervals, $O(\log m)$ per query and per change.
- Handoffs at a local hour: "09:00 local time" is not a fixed number of minutes apart across a daylight-saving
  change, so shift boundaries come from the calendar (`zoneinfo`) instead of `anchor + k*shift`.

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


# --- the examples of the statement, and the error cases ---
r = Rotations()
r.set_rotation("search", ["oak", "elm", "fir"], anchor=100, shift=60)
assert [r.route("search", t) for t in (100, 160, 279, 280, 99)] == ["oak", "elm", "fir", "oak", "fir"]
assert attempt(r.route, "infra", 0) == ("err", KeyError)
for args in (([], 0, 60), (["oak", "oak"], 0, 60), (["oak"], 0, 0)):
    assert attempt(r.set_rotation, "search", *args) == ("err", ValueError)
assert r.route("search", 99) == "fir"  # the rejected calls left the rotation alone

s = Schedules()
s.set_rotation("search", ["oak", "elm", "fir"], anchor=0, shift=100)
s.add_override("search", "yew", 50, 120)
s.add_override("search", "ash", 100, 110)
s.add_override("search", "elm", 180, 230)
assert [s.route("search", t) for t in (49, 105, 110, 230)] == ["oak", "ash", "yew", "fir"]
assert s.timeline("search", 0, 250) == [(0, 50, "oak"), (50, 100, "yew"), (100, 110, "ash"),
                                        (110, 120, "yew"), (120, 230, "elm"), (230, 250, "fir")]
assert s.timeline("search", 250, 250) == [] and s.timeline("search", 9, 3) == []
assert attempt(s.add_override, "search", "yew", 5, 5) == ("err", ValueError)
assert attempt(s.add_override, "infra", "yew", 0, 5) == ("err", KeyError)
assert attempt(s.timeline, "infra", 0, 5) == ("err", KeyError)
s.set_rotation("search", ["pine"], anchor=0, shift=7)  # a new rotation under the same overrides
assert s.timeline("search", 0, 250) == [(0, 50, "pine"), (50, 100, "yew"), (100, 110, "ash"), (110, 120, "yew"),
                                        (120, 180, "pine"), (180, 230, "elm"), (230, 250, "pine")]

s = Schedules()
s.set_rotation("db", ["oak", "elm"], anchor=0, shift=60)
s.set_rotation("db-lead", ["fir"], anchor=0, shift=1000)
p = Pager(s)
p.set_policy("db", ["db", "db", "db-lead"], timeout=10)
assert p.trigger("db", 55) == 1 and p.trigger("db", 58) == 2
assert p.advance(60) == [(55, 1, 0, "oak"), (58, 2, 0, "oak")]
assert p.acknowledge(2, 68) is True
assert p.advance(80) == [(65, 1, 1, "elm"), (68, 2, 1, "elm"), (75, 1, 2, "fir")]
assert p.acknowledge(2, 81) is False
assert attempt(p.advance, 79) == ("err", ValueError)
assert attempt(p.trigger, "web", 90) == ("err", KeyError)
assert attempt(p.acknowledge, 3, 90) == ("err", KeyError)
assert attempt(p.set_policy, "db", [], 5) == ("err", ValueError)
assert p.trigger("db-lead", 90) == 3  # the failed trigger used no id; without a policy there is one level
assert p.advance(500) == [(90, 3, 0, "fir")]


# --- models written from the statement alone ---
class ScheduleModel:
    """Shifts walked one at a time from the anchor, overrides scanned from the newest, a timeline minute by minute."""

    def __init__(self):
        self.rotations, self.overrides = {}, {}

    def set_rotation(self, team, responders, anchor, shift):
        if not responders or len(set(responders)) < len(responders) or shift < 1:
            raise ValueError
        self.rotations[team] = (list(responders), anchor, shift)
        self.overrides.setdefault(team, [])

    def add_override(self, team, responder, start, end):
        if team not in self.rotations:
            raise KeyError(team)
        if start >= end:
            raise ValueError
        self.overrides[team].append((responder, start, end))

    def route(self, team, t):
        responders, anchor, shift = self.rotations[team]
        for responder, start, end in reversed(self.overrides[team]):
            if start <= t < end:
                return responder
        k, shift_start = 0, anchor
        while t < shift_start:
            k, shift_start = k - 1, shift_start - shift
        while t >= shift_start + shift:
            k, shift_start = k + 1, shift_start + shift
        return responders[k % len(responders)]

    def timeline(self, team, start, end):
        self.route(team, start)  # KeyError for a team without a rotation
        runs = []
        for t in range(start, end):
            who = self.route(team, t)
            if runs and runs[-1][2] == who:
                runs[-1] = (runs[-1][0], t + 1, who)
            else:
                runs.append((t, t + 1, who))
        return runs


class PagerModel:
    """Every level of every alert checked again at each advance; no heap."""

    def __init__(self, route):
        self.route, self.policies, self.alerts, self.sent, self.now = route, {}, [], set(), None

    def set_policy(self, team, chain, timeout):
        if not chain or timeout < 1:
            raise ValueError
        self.policies[team] = (list(chain), timeout)

    def _check(self, t):
        if self.now is not None and t < self.now:
            raise ValueError

    def trigger(self, team, t):
        self._check(t)
        chain, timeout = self.policies.get(team, ([team], 1))
        for name in chain:
            self.route(name, t)
        self.now = t
        self.alerts.append([t, chain, timeout, None])
        return len(self.alerts)

    def acknowledge(self, alert_id, t):
        self._check(t)
        if not 1 <= alert_id <= len(self.alerts):
            raise KeyError(alert_id)
        self.now, alert = t, self.alerts[alert_id - 1]
        if alert[3] is not None:
            return False
        alert[3] = t
        return True

    def advance(self, t):
        self._check(t)
        self.now, out = t, []
        for alert_id, (t0, chain, timeout, acked_at) in enumerate(self.alerts, 1):
            for level, name in enumerate(chain):
                due = t0 + level * timeout
                if due <= t and (acked_at is None or acked_at >= due) and (alert_id, level) not in self.sent:
                    self.sent.add((alert_id, level))
                    out.append((due, alert_id, level, self.route(name, due)))
        return sorted(out)


NAMES, TEAMS = ["oak", "elm", "fir", "yew", "ash"], ["a", "b", "c"]


def random_rotation(rng):
    return rng.sample(NAMES, rng.randint(1, 4)), rng.randint(-40, 40), rng.randint(1, 25)


# --- Parts 1 and 2 against the model ---
rng = random.Random(5)
for trial in range(300):
    rot, sch, model = Rotations(), Schedules(), ScheduleModel()
    for team in TEAMS[:2]:
        args = random_rotation(rng)
        for obj in (rot, sch, model):
            obj.set_rotation(team, *args)
    for _ in range(30):
        team, op = rng.choice(TEAMS), rng.random()
        if op < 0.1:
            args = random_rotation(rng) if rng.random() < 0.8 else rng.choice([([], 0, 5), (["oak", "oak"], 0, 5)])
            expected = attempt(model.set_rotation, team, *args)
            assert attempt(rot.set_rotation, team, *args) == attempt(sch.set_rotation, team, *args) == expected
        elif op < 0.6:
            start = rng.randint(-60, 120)
            args = (team, rng.choice(NAMES), start, start + rng.randint(-2, 50))
            assert attempt(sch.add_override, *args) == attempt(model.add_override, *args)
        else:
            start = rng.randint(-80, 120)
            end = start + rng.randint(-5, 90)
            assert attempt(sch.timeline, team, start, end) == attempt(model.timeline, team, start, end)
            assert all(attempt(sch.route, team, t) == attempt(model.route, team, t) for t in range(start - 3, end + 3))
    for team, rotation in model.rotations.items():  # Part 1 has no overrides
        bare = ScheduleModel()
        bare.set_rotation(team, *rotation)
        assert all(rot.route(team, t) == bare.route(team, t) for t in range(-90, 150))

# --- Part 3 against the model: clocks that sometimes go back, policies and overrides that change mid-way ---
rng = random.Random(9)
n_pages = 0
for trial in range(400):
    sch, model = Schedules(), ScheduleModel()
    for team in TEAMS[:2]:
        args = random_rotation(rng)
        sch.set_rotation(team, *args)
        model.set_rotation(team, *args)
    pager, pager_model, clock = Pager(sch), PagerModel(model.route), rng.randint(-20, 20)
    for _ in range(40):
        op = rng.random()
        t = clock + rng.choice([0, 0, 1, 2, 3, 5, 8]) if rng.random() < 0.95 else clock - 1
        if op < 0.15:
            args = (rng.choice(TEAMS), [rng.choice(TEAMS) for _ in range(rng.randint(0, 3))], rng.randint(0, 6))
            assert attempt(pager.set_policy, *args) == attempt(pager_model.set_policy, *args)
        elif op < 0.4:
            team = rng.choice(["a", "a", "b", "c"])
            assert attempt(pager.trigger, team, t) == attempt(pager_model.trigger, team, t)
        elif op < 0.6:
            alert_id = rng.randint(0, len(pager_model.alerts) + 1)
            assert attempt(pager.acknowledge, alert_id, t) == attempt(pager_model.acknowledge, alert_id, t)
        elif op < 0.7:
            start = rng.randint(clock - 10, clock + 30)
            args = (rng.choice(TEAMS[:2]), rng.choice(NAMES), start, start + rng.randint(1, 20))
            sch.add_override(*args)
            model.add_override(*args)
        else:
            pages = attempt(pager.advance, t)
            assert pages == attempt(pager_model.advance, t)
            n_pages += len(pages[1]) if pages[0] == "ok" else 0
        clock = clock if pager_model.now is None else pager_model.now
    assert pager.advance(clock + 100) == pager_model.advance(clock + 100)
assert n_pages > 1500, n_pages
print("all checks passed;", n_pages, "pages compared with the model")
```

</details>

</details>
