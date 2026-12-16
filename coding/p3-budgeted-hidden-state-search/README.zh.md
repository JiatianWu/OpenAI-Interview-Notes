# 预算有限的隐藏状态搜索

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★☆☆☆ | 困难 | SWE | hash-table, minimax, async-events, simulation | 2 个部分 | 现场面 |
<!-- meta:end -->

## 题目

服务处在某个*隐藏状态*（hidden state）中。隐藏状态是已知列表 `states` 中的一个元素，`states` 由互不相同的字符串组成；在我们操作期间，服务一直停留在这个状态。隐藏状态无法直接读取，我们只能*调用*（call）某个*探测*（probe），并收到服务的*响应*（response）。探测是字符串列表 `probes` 中的元素，响应是一个整数。响应只取决于探测和隐藏状态，而且每一对的响应都事先已知：隐藏状态为 `s` 时，探测 `p` 的响应是 `table[p][s]`。一个状态只要与目前收到的所有响应都一致，就是*候选*（candidate）。一开始所有状态都是候选，隐藏状态始终是候选之一。

探测 `p` 把候选分成若干*响应类*（response class）：`table[p][s]` 相同的候选 `s` 组成一类。`p` 的响应到达后，候选就只剩响应等于该值的那一类。如果探测至少有两个响应类，就说它能*区分*（split）这些候选。探测的*最坏情况*（worst case）是它最大的响应类的大小，也就是它的响应最多可能留下的候选个数。示例统一使用 `states = ["A", "B", "C", "D", "E", "F"]`、`probes = ["w", "x", "y", "z"]`，隐藏状态为 `D`，响应表如下：

```text
probe   A  B  C  D  E  F    response classes
w       0  0  0  0  1  1    {A B C D} {E F}
x       0  1  2  2  3  3    {A} {B} {C D} {E F}
y       0  0  1  1  2  2    {A B} {C D} {E F}
z       0  1  0  1  0  1    {A C E} {B D F}
```

<details>
<summary>English Original</summary>

A service is in one *hidden state*, an element of a known list `states` of distinct strings, and it stays in that
state while we work. The state cannot be read. We can only *call* a *probe*, an element of a list `probes` of
strings, and receive the service's *response*, an integer. The response depends only on the probe and the hidden
state, and it is known in advance for every pair: `table[p][s]` is the response to probe `p` when the hidden state
is `s`. A state is a *candidate* while it agrees with every response received so far. At the start every state is
a candidate, and the hidden state always is one.

A probe `p` sorts the candidates into *response classes*: the candidates `s` with the same `table[p][s]` form one
class, and once the response to `p` arrives, the candidates are the class with that response. The probe *splits*
the candidates if it has at least two classes. Its *worst case* is the size of its largest class, the most
candidates its response can leave. The examples use `states = ["A", "B", "C", "D", "E", "F"]`,
`probes = ["w", "x", "y", "z"]`, the hidden state `D` and this table:

```text
probe   A  B  C  D  E  F    response classes
w       0  0  0  0  1  1    {A B C D} {E F}
x       0  1  2  2  3  3    {A} {B} {C D} {E F}
y       0  0  1  1  2  2    {A B} {C D} {E F}
z       0  1  0  1  0  1    {A C E} {B D F}
```

</details>

### Part 1 —— 一次一个调用

`ask(p)` 调用探测 `p`，并立即返回它的响应。*选择规则*（choice rule）从能区分候选的探测中选出最坏情况最小的一个；最坏情况相同时，选各响应类大小的平方和较小的；仍然相同时，选在 `probes` 中排在前面的。

- `choose_probe(candidates, probes, table)` 返回选择规则对这些候选选出的探测。没有探测能区分它们时返回 `None`，候选少于两个时就是这样。
- `identify(states, probes, table, ask, budget)` 从所有状态都是候选开始，重复三步：选一个探测，用 `ask` 调用它，保留它的响应对应的类。候选少于两个、没有探测能区分候选、或者已经调用了 `budget` 次时停止，并按 `states` 中的顺序返回剩下的候选。某个响应与所有候选都不一致时，抛出 `ValueError`。

```py
def choose_probe(candidates: list[str], probes: list[str], table: dict[str, dict[str, int]]) -> str | None:
    """Among the probes that split the candidates: the smallest worst case, then the smallest sum of squared
    class sizes, then the earliest in probes. None if no probe splits them."""

def identify(states: list[str], probes: list[str], table: dict[str, dict[str, int]],
             ask: Callable[[str], int], budget: int) -> list[str]:
    """Calls ask(choose_probe(candidates, probes, table)) at most budget times and returns the candidates left,
    in the order of states. Raises ValueError if a response matches no candidate."""
```

示例（使用上面的响应表）：

```text
choose_probe(states, probes, table)             # "x"：最坏情况和 y 一样是 2，但平方和 1+1+4+4 = 10 < 12
identify(states, probes, table, ask, budget=5)
    ask("x") -> 2                               # 候选 C D
    ask("z") -> 1                               # w、x、y 对 C 和 D 的响应相同；候选 D
    returns ["D"]
identify(states, probes, table, ask, budget=1)  # ["C", "D"]：ask("x") 之后预算用完
```

<details>
<summary>English Original</summary>

`ask(p)` calls probe `p` and returns its response at once. The *choice rule* picks, among the probes that split the
candidates, the one with the smallest worst case; ties go to the smaller sum of squared class sizes, then to the
probe that comes first in `probes`.

- `choose_probe(candidates, probes, table)` returns the probe the choice rule picks for these candidates, or `None`
  if no probe splits them, as with fewer than two candidates.
- `identify(states, probes, table, ask, budget)` starts with every state as a candidate and repeats three steps:
  choose a probe, ask it, keep the class of its response. It stops when fewer than two candidates are left, when
  no probe splits them or after `budget` calls, and returns the candidates left, in the order of `states`. A
  response that matches no candidate raises `ValueError`.

Example, with the table above:

```text
choose_probe(states, probes, table)             # "x": worst case 2 like y, but squares 1+1+4+4 = 10 < 12
identify(states, probes, table, ask, budget=5)
    ask("x") -> 2                               # candidates C D
    ask("z") -> 1                               # w, x and y give C and D the same response; candidates D
    returns ["D"]
identify(states, probes, table, ask, budget=1)  # ["C", "D"]: the budget ends after ask("x")
```

</details>

### Part 2 —— 预算、迟到的响应和超时

现在一次调用只立即返回一个*调用 id*（call id），按调用的先后依次为 1、2、3、……。响应稍后作为事件到达，到达顺序任意。实现类 `Prober`，调用方用事件驱动它；`budget` 是它总共可以发起的调用次数。一次调用从发起时起处于*在途*（in flight）状态，直到它的响应到达或者它*超时*（time out）为止。在途调用的探测称为*待定探测*（pending probe）。

- `Prober(states, probes, table, budget)` 创建时，所有状态都是候选，没有在途调用。`states` 为空或含有重复的状态、`budget < 0`、或者 `table` 缺少某个探测在某个状态下的响应时，抛出 `ValueError`。
- `next_call()` 发起一次调用，花掉一个预算单位，返回 `(call_id, probe)`。如果预算已经用完，或者没有探测值得调用（规则见下），就返回 `None`，不花预算。
- `on_response(call_id, response)` 应用这个响应并返回 `True`：设 `p` 是这次调用的探测，候选变为满足 `table[p][s] == response` 的那些 `s`。即使这次调用已经超时，它的响应也照样有效，因为隐藏状态没有变化。一次调用只接受一个响应：同一调用的后续响应被忽略，返回 `False`。
- `on_timeout(call_id)` 停止等待一个在途调用，返回 `True`。这次调用不再在途，它的探测也就不再待定，`next_call` 可以再次选择这个探测。再次选择时是一次新的调用，有新的 id，也要花一个新的预算单位，称为*重试*（retry）；已经花掉的预算单位不退还。对已经收到响应的调用，或者之前已经超时的调用，`on_timeout` 什么也不做，返回 `False`。
- 传入 `next_call` 没有返回过的 id 时，抛出 `KeyError`。响应与所有候选都不一致时，抛出 `ValueError`，状态不变。
- `candidates()` 按 `states` 中的顺序返回候选；`in_flight()` 按从小到大的顺序返回在途调用的 id；属性 `budget` 是剩下的预算单位数。

*有在途调用时的选择*：在途调用迟早会收到响应，所以评价一个探测时，要看它在这些调用之外还能多带来什么。对一组探测，如果组内每个探测对两个候选给出的响应都相同，这两个候选就属于这组探测的同一个*联合类*（joint class）。如果探测 `q` 至少能把待定探测的一个联合类分开，就说 `q` *值得调用*（worth calling）。换句话说，待定探测加上 `q` 之后的联合类，比只有待定探测时更多。在值得调用的探测中，`next_call` 先看待定探测加上 `q` 之后最大联合类的大小，取最小的；再看这些联合类大小的平方和，取最小的；最后取在 `probes` 中最靠前的。没有在途调用时，这就是 Part 1 的选择规则。

```py
class Prober:
    def __init__(self, states: list[str], probes: list[str], table: dict[str, dict[str, int]],
                 budget: int) -> None:
        """Every state is a candidate and no call is in flight. Raises ValueError if states is empty or
        repeats a state, if budget < 0, or if table lacks the response to some probe in some state."""
    budget: int                                         # units left
    def next_call(self) -> tuple[int, str] | None: ...
    def on_response(self, call_id: int, response: int) -> bool: ...
    def on_timeout(self, call_id: int) -> bool: ...
    def candidates(self) -> list[str]: ...
    def in_flight(self) -> list[int]: ...
```

示例（使用上面的响应表）：

```text
pr = Prober(states, probes, table, budget=3)
pr.next_call()          # (1, "x")  没有在途调用：就是 Part 1 的选择
pr.next_call()          # (2, "z")  x 会留下 {A} {B} {C D} {E F}；只有 z 能分开 C D 和 E F
pr.next_call()          # None      无论 x 和 z 返回什么，都只剩一个候选；还剩一个预算单位
pr.on_response(2, 1)    # True      候选 B D F
pr.on_timeout(1)        # True      x 不再待定
pr.next_call()          # (3, "x")  重试：y 也能分开 B D F，但 x 在 probes 中排在前面
pr.on_response(1, 2)    # True      调用 1 迟到的响应仍然有效：候选 D
pr.on_response(3, 2)    # True      与 D 一致，没有变化
pr.on_response(3, 0)    # False     调用 3 已经收到响应
pr.on_timeout(3)        # False     调用 3 不在途
pr.next_call()          # None      预算已用完，而且只剩一个候选
pr.candidates()         # ["D"]
```

<details>
<summary>English Original</summary>

A call now returns at once only a *call id*, 1, 2, 3, … in the order the calls are made. Its response arrives
later as an event, and responses arrive in any order. Implement the class `Prober`, which the caller drives with
events; `budget` is the number of calls it may make in total. A call is *in flight* from the moment it is made
until its response arrives or it *times out*, and the probes of the calls in flight are *pending*.

- `next_call()` makes a call, spends one unit of budget and returns `(call_id, probe)`. If the budget is used up
  or no probe is worth calling (rule below), it returns `None` and spends nothing.
- `on_response(call_id, response)` applies the response and returns `True`: the candidates become those `s` with
  `table[p][s] == response`, where `p` is the probe of that call. A response counts even if its call has timed
  out, since the hidden state has not changed. A call takes one response: another response for the same call is
  ignored and returns `False`.
- `on_timeout(call_id)` stops waiting for a call in flight and returns `True`. The call is no longer in flight, so
  its probe is no longer pending and `next_call` may choose it again, as a new call with a new id and a new unit
  of budget (a *retry*); the unit already spent is not refunded. For a call that has its response, or has timed
  out before, it does nothing and returns `False`.
- An id that `next_call` has not returned raises `KeyError`. A response that matches no candidate raises
  `ValueError` and changes nothing.
- `candidates()` returns the candidates in the order of `states`, `in_flight()` the ids of the calls in flight in
  increasing order, and the attribute `budget` the units left.

*Choice with calls in flight.* The calls in flight will be answered anyway, so a probe is judged by what it adds
to them. Two candidates are in the same *joint class* of a set of probes if every probe of the set gives them the
same response. A probe `q` is *worth calling* if it splits at least one joint class of the pending probes, that
is, if the pending probes together with `q` have more joint classes than the pending probes alone. Among the
probes worth calling, `next_call` takes the one whose joint classes (pending probes and `q`) have the smallest
largest size, then the smallest sum of squared sizes, then the earliest position in `probes`. With no call in
flight this is the choice rule of Part 1.

Example, with the table above:

```text
pr = Prober(states, probes, table, budget=3)
pr.next_call()          # (1, "x")  nothing in flight: Part 1's choice
pr.next_call()          # (2, "z")  x will leave {A} {B} {C D} {E F}; only z splits C D and E F
pr.next_call()          # None      x and z leave one candidate whatever they answer; one unit is left
pr.on_response(2, 1)    # True      candidates B D F
pr.on_timeout(1)        # True      x is no longer pending
pr.next_call()          # (3, "x")  a retry: y also separates B D F, but x comes first in probes
pr.on_response(1, 2)    # True      the late response to call 1 still counts: candidates D
pr.on_response(3, 2)    # True      it agrees with D, nothing changes
pr.on_response(3, 0)    # False     call 3 already has its response
pr.on_timeout(3)        # False     call 3 is not in flight
pr.next_call()          # None      the budget is used up, and one candidate is left
pr.candidates()         # ["D"]
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两点。第一，搜索期间隐藏状态会不会变化：这里不会。正因为不会变化，迟到的响应仍然正确，响应到达的顺序也无关紧要。第二，选择探测时要优化什么：这里的规则只向前看一次调用，而让整个搜索的调用次数最少是更难的问题（见追问）。

<details>
<summary>English Original</summary>

Points to confirm: whether the hidden state can change during the search (here it cannot, which is what keeps a
late response true and makes the order of arrival irrelevant), and what the choice should optimise. The rule here
looks one call ahead; the fewest calls over the whole search is a harder problem (see the follow-ups).

</details>

### Part 1

`p` 的响应恰好留下它的一个响应类，所以 `p` 的最坏情况就是它最大的类；用 `Counter` 对候选扫一遍，就得到所有类的大小。第二个比较键也有含义：如果隐藏状态等可能地是 $`n`$ 个候选中的任意一个，大小为 $`c`$ 的类以概率 $`c / n`$ 被留下，所以留下的候选个数的期望是平方和除以 $`n`$。不能区分候选的探测直接跳过，因为调用它会白花一次调用，什么也学不到。已经收到响应的探测不能区分候选，因为剩下的每个候选都与它的响应一致，所以不需要记录问过哪些探测。对 $`|P|`$ 个探测和 $`|C|`$ 个候选，一次选择的时间是 $`O(|P| \cdot |C|)`$。

```python
from collections import Counter
from typing import Callable


def choose_probe(candidates: list[str], probes: list[str], table: dict[str, dict[str, int]]) -> str | None:
    """Among the probes that split the candidates: the smallest worst case, then the smallest sum of squared
    class sizes, then the earliest in probes. None if no probe splits them."""
    # the response leaves one class, so the worst case of p is its largest class
    # with the hidden state uniform over n candidates, a class of size c is left with probability c / n,
    # so the expected number left is sum(c * c) / n: that is the second key
    ans, best_key = None, None
    for idx, p in enumerate(probes):
        sizes = Counter(table[p][s] for s in candidates).values()
        if len(sizes) < 2:
            continue  # warning: a probe that splits nothing spends a call for no information
        key = (max(sizes), sum(c * c for c in sizes), idx)
        if best_key is None or key < best_key:
            ans, best_key = p, key
    return ans


def identify(states: list[str], probes: list[str], table: dict[str, dict[str, int]],
             ask: Callable[[str], int], budget: int) -> list[str]:
    """Calls ask(choose_probe(candidates, probes, table)) at most budget times and returns the candidates left,
    in the order of states. Raises ValueError if a response matches no candidate."""
    candidates = list(states)
    while budget > 0 and len(candidates) > 1:
        probe = choose_probe(candidates, probes, table)
        if probe is None:
            break  # the candidates left give the same response to every probe
        response = ask(probe)
        budget -= 1
        kept = [s for s in candidates if table[probe][s] == response]  # still in the order of states
        if not kept:
            raise ValueError(f"no candidate gives {response!r} to {probe!r}")
        candidates = kept
    return candidates
```

<details>
<summary>English Original</summary>

The response to `p` leaves exactly one of its classes, so the worst case of `p` is its largest class, and one pass
with a `Counter` over the candidates gives all class sizes. The second key has a meaning too: if the hidden state
is equally likely to be any of the $n$ candidates, a class of size $c$ is left with probability $c / n$, so the
expected number of candidates left is the sum of squared sizes divided by $n$. A probe that splits nothing is
skipped, since it would spend a call and learn nothing. A probe that has been answered splits nothing, because
every candidate left agrees with its response, so no record of asked probes is needed. One choice takes
$O(|P| \cdot |C|)$ time for $|P|$ probes and $|C|$ candidates.

</details>

### Part 2

设计建立在三个观察上。

1. **响应是一个过滤器**：它保留满足 `table[p][s] == response` 的候选 `s`。过滤器之间可以交换次序，同一个过滤器用两次也不改变结果，所以收到一组响应之后的候选与响应到达的顺序无关。隐藏状态不会变化，所以在调用超时之后才到达的响应，和其他响应一样正确；`on_response` 在每个响应到达时立即应用它。
2. **在途调用决定了类**：所有在途调用都收到响应之后，无论到达顺序如何，候选都是待定探测的联合类中包含隐藏状态的那一个。如果再调用 `q`，候选就是待定探测加上 `q` 的联合类中包含隐藏状态的那一个，所以 `q` 的最坏情况是这些联合类中最大的一个。如果 `q` 不能分开待定探测的任何一个联合类，它的响应可以由待定探测的响应推出，花这个预算单位什么也得不到。这一个判断同时排除了待定探测本身，以及响应已经知道的探测。
3. **只排除待定探测是不够的**：如果对不待定的探测使用 Part 1 的规则，示例中的第二次调用会选 `y`：在当前候选上，它的最坏情况是 2，而 `z` 是 3。但 `y` 能分开的每一对候选，`x` 都已经能分开，所以这次调用会白白浪费。

**调用记录**：每次调用以 id 为键，存成 `[probe, status]`，所以查找一个从未分配过的 id 时，字典本身就会抛出 `KeyError`。状态只会往前走：

- `next_call` 把新调用存为 `IN_FLIGHT`。处于这个状态的调用就是在途调用，它们的探测就是待定探测。
- `on_timeout` 把 `IN_FLIGHT` 变成 `TIMED_OUT`，对其他状态一律返回 `False`。这之后它的探测不再待定，`next_call` 可以再次选择它，作为一次有新 id 的重试。
- `on_response` 把 `IN_FLIGHT` 或 `TIMED_OUT` 变成 `ANSWERED`，因为迟到的响应仍然正确；对已经是 `ANSWERED` 的调用返回 `False`。它先算出保留下来的候选集合，再改动任何东西，所以与所有候选都不一致的响应会抛出 `ValueError`，什么也不改变。

**`next_call`**：预算用完时返回 `None`。否则：

1. 给待定探测的联合类编号：`class_ids` 给每个不同的待定响应元组分配一个编号，`joint[s]` 是候选 `s` 所在联合类的编号。
2. 对每个探测 `q`，统计二元组 `(joint[s], table[q][s])` 的个数。两个候选的二元组相同，当且仅当它们在待定探测加上 `q` 的同一个联合类里，所以这些计数就是那些联合类的大小。
3. 如果二元组的种数只和待定探测的联合类一样多，`q` 一个联合类也分不开，跳过它。否则它的比较键依次是最大的计数、计数的平方和、它在 `probes` 中的下标，比较键最小的胜出。
4. 如果所有探测都被跳过，返回 `None`，不花预算；否则花掉一个预算单位，用下一个 id 存下这次调用。

示例中的第二次调用，此时调用 1（探测 `x`）在途：

```text
待定 x：联合类 {A} {B} {C D} {E F}，编号 0 1 2 3
q = w   二元组 (0,0) (1,0) (2,0) (2,0) (3,1) (3,1)   →  4 个类，和待定的一样多：跳过
q = x   二元组 (0,0) (1,1) (2,2) (2,2) (3,3) (3,3)   →  4 个类：跳过
q = y   二元组 (0,0) (1,0) (2,1) (2,1) (3,2) (3,2)   →  4 个类：跳过
q = z   二元组 (0,0) (1,1) (2,0) (2,1) (3,0) (3,1)   →  6 个单元素类：比较键 (1, 6, 3)，调用 2 选 z
```

`x` 和 `z` 都待定时，每个联合类只有一个候选，没有探测能再分开它，所以第三次 `next_call` 返回 `None`，留下最后一个预算单位。

**代价**：编号时要读每个候选的 `k` 个待定响应，有 $`k`$ 个在途调用时是 $`O(k \cdot |C|)`$；计数时每个探测和候选各读一个响应，是 $`O(|P| \cdot |C|)`$。二元组里放的是类编号而不是元组本身：对 `k` 个响应组成的元组求一次哈希要 $`O(k)`$，那样计数就会变成 $`O(k \cdot |P| \cdot |C|)`$。

```python
from collections import Counter

IN_FLIGHT, TIMED_OUT, ANSWERED = 0, 1, 2


class Prober:
    """Part 2: responses arrive later and in any order; a probe is judged together with the calls in flight."""
    # a response is a filter on the candidates; filters commute and repeat harmlessly, and the hidden state
    # does not change, so we apply each response when it arrives, late or not
    # the calls in flight will be answered anyway, so q is judged by the joint classes of the pending probes and q

    def __init__(self, states: list[str], probes: list[str], table: dict[str, dict[str, int]],
                 budget: int) -> None:
        """Every state is a candidate and no call is in flight. Raises ValueError if states is empty or
        repeats a state, if budget < 0, or if table lacks the response to some probe in some state."""
        if not states or len(set(states)) != len(states) or budget < 0:
            raise ValueError("states must be non-empty and distinct, and budget >= 0")
        if any(s not in table.get(p, {}) for p in probes for s in states):
            raise ValueError("table needs the response to every probe in every state")
        self.states, self.probes, self.table = states, probes, table
        self.budget = budget
        self._alive = set(states)
        self._calls = {}  # call id -> [probe, status]

    def next_call(self) -> tuple[int, str] | None:
        """Issues the best probe splitting pending joint classes, spending 1 budget, as (call_id, probe);
        returns None without spending budget if budget is 0 or no probe splits a joint class."""
        if self.budget == 0:
            return None
        candidates = self.candidates()
        pending = [self._calls[call_id][0] for call_id in self.in_flight()]
        class_ids = {}  # tuple of pending responses -> number of its joint class
        # warning: we count class numbers below, not the tuples, whose every hash costs O(k)
        joint = {s: class_ids.setdefault(tuple(self.table[p][s] for p in pending), len(class_ids))
                 for s in candidates}
        n_pending_classes = len(class_ids)
        ans, best_key = None, None
        for idx, q in enumerate(self.probes):
            sizes = Counter((joint[s], self.table[q][s]) for s in candidates).values()
            if len(sizes) == n_pending_classes:
                continue  # warning: q splits no joint class, which covers a pending or answered q too
            key = (max(sizes), sum(c * c for c in sizes), idx)
            if best_key is None or key < best_key:
                ans, best_key = q, key
        if ans is None:
            return None  # warning: no unit is spent on a call that cannot tell anything new
        self.budget -= 1
        call_id = len(self._calls) + 1
        self._calls[call_id] = [ans, IN_FLIGHT]
        return call_id, ans

    def on_response(self, call_id: int, response: int) -> bool:
        """Filters candidates by response (even after timeout) and returns True, or False if already answered.
        Raises KeyError for an unknown call_id, or ValueError (leaving state unchanged) if none match."""
        probe, status = self._calls[call_id]  # KeyError for an id never issued
        if status == ANSWERED:
            return False
        kept = {s for s in self._alive if self.table[probe][s] == response}
        if not kept:
            raise ValueError(f"no candidate gives {response!r} to {probe!r}")  # nothing is changed yet
        self._alive = kept
        self._calls[call_id][1] = ANSWERED  # warning: also from TIMED_OUT, a late response is still true
        return True

    def on_timeout(self, call_id: int) -> bool:
        """Marks an in-flight call timed out (without refunding budget) and returns True, or False if not
        in flight. Raises KeyError for an unknown call_id."""
        _, status = self._calls[call_id]
        if status != IN_FLIGHT:
            return False
        self._calls[call_id][1] = TIMED_OUT  # its probe is no longer pending, so next_call may retry it
        return True

    def candidates(self) -> list[str]:
        return [s for s in self.states if s in self._alive]

    def in_flight(self) -> list[int]:
        return [call_id for call_id, (_, status) in self._calls.items() if status == IN_FLIGHT]  # ids grow
```

<details>
<summary>English Original</summary>

Three observations carry the design.

1. **A response is a filter.** It keeps the candidates `s` with `table[p][s] == response`. Filters commute, and
   applying one twice changes nothing, so the candidates after a set of responses do not depend on the order in
   which they arrived. The hidden state does not change, so a response that arrives after its call timed out is
   as true as any other, and `on_response` applies every response the moment it arrives.
2. **The calls in flight decide the classes.** Once every call in flight has been answered, the candidates are the
   joint class of the pending probes that holds the hidden state, whatever the order of arrival. Calling `q` as
   well makes it the joint class of the pending probes and `q`, so the worst case of `q` is the largest such
   class. If `q` splits no joint class of the pending probes, its response follows from theirs and the unit would
   buy nothing. This one test also rules out a pending probe and a probe whose response is already known.
3. **Leaving out the pending probes is not enough.** Part 1's rule over the probes that are not pending would make
   `y` the second call of the example: on the candidates its worst case is 2, against 3 for `z`. But `y` separates
   only pairs that `x` separates already, so that call would be wasted.

**Call records.** Each call is stored under its id as `[probe, status]`, so looking up an id that was never issued
raises `KeyError` by itself. The status only moves forward:

- `next_call` stores a new call as `IN_FLIGHT`. The calls with this status are the calls in flight, and their
  probes are the pending ones.
- `on_timeout` turns `IN_FLIGHT` into `TIMED_OUT`, and returns `False` for any other status. The probe is then no
  longer pending, so `next_call` may choose it again, as a retry with a new id.
- `on_response` turns `IN_FLIGHT` or `TIMED_OUT` into `ANSWERED`, since a late response is still true, and returns
  `False` for a call that is already `ANSWERED`. It builds the set of kept candidates before changing anything, so
  a response that matches no candidate raises `ValueError` and changes nothing.

**`next_call`.** If the budget is used up it returns `None`. Otherwise:

1. It numbers the joint classes of the pending probes: `class_ids` gives each distinct tuple of pending responses
   a number, and `joint[s]` is the number of the class of candidate `s`.
2. For each probe `q` it counts the pairs `(joint[s], table[q][s])`. Two candidates have the same pair exactly
   when they are in the same joint class of the pending probes and `q`, so the counts are the sizes of those
   classes.
3. If there are only as many distinct pairs as pending classes, `q` splits none of them and is skipped. Otherwise
   its key is the largest count, then the sum of squared counts, then its index in `probes`, and the smallest key
   wins.
4. If every probe was skipped, it returns `None` without spending budget; otherwise it spends one unit and stores
   the call under the next id.

The second call of the example, with call 1 (probe `x`) in flight:

```text
pending x: joint classes {A} {B} {C D} {E F}, numbered 0 1 2 3
q = w   pairs (0,0) (1,0) (2,0) (2,0) (3,1) (3,1)   ->  4 classes, as many as pending: skipped
q = x   pairs (0,0) (1,1) (2,2) (2,2) (3,3) (3,3)   ->  4 classes: skipped
q = y   pairs (0,0) (1,0) (2,1) (2,1) (3,2) (3,2)   ->  4 classes: skipped
q = z   pairs (0,0) (1,1) (2,0) (2,1) (3,0) (3,1)   ->  6 classes of one: key (1, 6, 3), call 2 is z
```

With `x` and `z` both pending, every joint class holds a single candidate, which no probe can split, so the third
`next_call` returns `None` and keeps the last unit.

**Cost.** Numbering the classes reads the `k` pending responses of every candidate, $O(k \cdot |C|)$ time with $k$
calls in flight, and counting reads one response per probe and candidate, $O(|P| \cdot |C|)$. The pairs hold a
class number rather than the tuple itself: hashing a tuple of `k` responses costs $O(k)$, which would make the
counting $O(k \cdot |P| \cdot |C|)$.

</details>

### 追问

- **用期望信息增益代替最坏情况**：给状态一个先验分布 $`\pi`$，记 $`\pi(c)`$ 为类 $`c`$ 的先验概率质量，那么一个探测的响应平均带来 $`-\sum_c \pi(c) \log_2 \pi(c)`$ 比特信息，比特数最多的探测使*期望信息增益*（expected information gain）最大。两条规则可能选得不同：在 8 个等可能的候选上，大小为 4、1、1、1、1 的划分带来 2 比特，但可能留下 4 个候选；大小为 3、3、2 的划分只带来 1.56 比特，但最多留下 3 个候选。
- **贪心与最优**：选择规则是贪心的。不管隐藏状态是哪一个都能把它确定下来，所需的最少调用次数就是最优*决策树*（decision tree）的深度，一般情况下求它是 NP 困难的。对小规模的表，以 `frozenset` 为键、对候选集合做记忆化搜索就能求出它；验证代码能找到选择规则比最优多用一次调用的表。
- **有噪声的响应**：如果探测以概率 $`\varepsilon`$ 返回错误的响应，排除法可能把隐藏状态也排除掉。改为给每个状态保存一个权重：每收到一个响应，就把权重乘以该状态给出这个响应的概率；某个状态占了几乎全部权重时停止。
- **限制在途调用数**：在途调用最多 $`w`$ 个时，`next_call` 只需多做一个判断。当 $`w = 1`$，并且调用方每次都等响应到达后再调用时，发起的调用与 Part 1 相同。
- **响应随下一次调用返回**：如果响应不是单独的事件，而是随下一次调用一起返回，问题就变成[反馈延迟一轮的二分查找](../re/p2-re-guess-number-delayed/README.zh.md)。在那道题里，状态是一个区间内的整数，每个探测都是一次比较。

<details>
<summary>English Original</summary>

- Expected information gain instead of the worst case: with a prior $\pi$ over the states, the response to a probe
  carries $-\sum_c \pi(c) \log_2 \pi(c)$ bits on average, $\pi(c)$ being the prior mass of class $c$, and the probe
  with the most bits maximises the expected information gain. The two rules can disagree: on 8 equally likely
  candidates, classes of sizes 4, 1, 1, 1, 1 carry 2 bits but may leave 4, while 3, 3, 2 carry 1.56 bits and leave
  at most 3.
- The choice rule is greedy. The fewest calls that identify every hidden state is the depth of an optimal decision
  tree, which is NP-hard to find in general; a search over candidate sets memoised on `frozenset`s finds it for
  small tables, and the checks find tables on which the choice rule needs one call more.
- Noisy responses: if a probe returns a wrong response with probability $\varepsilon$, elimination can drop the
  hidden state. Keep a weight per state instead, multiply it by the probability that the state gives the response
  received, and stop when one state holds almost all the weight.
- A cap of $w$ calls in flight adds one test to `next_call`; with $w = 1$, and a caller that waits for every
  response, the calls are those of Part 1.
- If a response is not a separate event but comes back with the next call, the problem becomes
  [Binary Search with Delayed Answers](../re/p2-re-guess-number-delayed/README.md), where the states are the
  integers of an interval and every probe is a comparison.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import math
import random

STATES = ["A", "B", "C", "D", "E", "F"]
PROBES = ["w", "x", "y", "z"]
ROWS = {"w": [0, 0, 0, 0, 1, 1], "x": [0, 1, 2, 2, 3, 3], "y": [0, 0, 1, 1, 2, 2], "z": [0, 1, 0, 1, 0, 1]}
TABLE = {p: dict(zip(STATES, row)) for p, row in ROWS.items()}


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__}")


def oracle(table, hidden, log):
    def ask(probe):
        log.append(probe)
        return table[probe][hidden]
    return ask


# --- Part 1: the examples of the statement and the edge cases ---
assert choose_probe(STATES, PROBES, TABLE) == "x"
log = []
assert identify(STATES, PROBES, TABLE, oracle(TABLE, "D", log), 5) == ["D"] and log == ["x", "z"]
log = []
assert identify(STATES, PROBES, TABLE, oracle(TABLE, "D", log), 1) == ["C", "D"] and log == ["x"]
assert choose_probe(["C", "D"], PROBES, TABLE) == "z"
assert choose_probe(["C"], PROBES, TABLE) is None and choose_probe([], PROBES, TABLE) is None
assert identify(STATES, PROBES, TABLE, oracle(TABLE, "D", []), 0) == STATES
assert identify(["E"], PROBES, TABLE, oracle(TABLE, "E", []), 3) == ["E"]
expect(ValueError, identify, STATES, PROBES, TABLE, lambda probe: 9, 3)
twins = {p: {**TABLE[p], "G": TABLE[p]["A"]} for p in PROBES}          # G answers every probe like A
assert identify(STATES + ["G"], PROBES, twins, oracle(twins, "G", []), 10) == ["A", "G"]


def brute_choice(candidates, probes, table):
    """From the statement, counting pairs instead of classes: the class of s has as many members as there are
    candidates with the response of s, and the squared class sizes add up to the number of such ordered pairs."""
    keys = []
    for idx, p in enumerate(probes):
        same = [sum(table[p][t] == table[p][s] for t in candidates) for s in candidates]
        if same and max(same) < len(candidates):                        # at least two classes
            keys.append((max(same), sum(same), idx))
    return probes[min(keys)[2]] if keys else None


def brute_identify(states, probes, table, hidden, budget):
    """The loop of the statement, recomputing the candidates from all responses so far."""
    answers, asked = [], []
    while True:
        cands = [s for s in states if all(table[p][s] == r for p, r in answers)]
        probe = brute_choice(cands, probes, table)
        if len(asked) == budget or len(cands) < 2 or probe is None:
            return cands, asked
        asked.append(probe)
        answers.append((probe, table[probe][hidden]))


def random_table(rng, max_states=7, max_probes=5):
    states = [chr(65 + i) for i in range(rng.randint(1, max_states))]
    probes = [f"p{j}" for j in range(rng.randint(1, max_probes))]
    n_codes = rng.randint(2, 3)
    return states, probes, {p: {s: rng.randrange(n_codes) for s in states} for p in probes}, n_codes


rng = random.Random(7)
for _ in range(1500):
    states, probes, table, _ = random_table(rng)
    cands = [s for s in states if rng.random() < 0.7]
    assert choose_probe(cands, probes, table) == brute_choice(cands, probes, table)
    hidden, budget, log = rng.choice(states), rng.randint(0, 5), []
    got = identify(states, probes, table, oracle(table, hidden, log), budget)
    assert (got, log) == brute_identify(states, probes, table, hidden, budget) and hidden in got

# --- Part 2: the example of the statement and the errors ---
pr = Prober(STATES, PROBES, TABLE, budget=3)
assert pr.next_call() == (1, "x") and pr.next_call() == (2, "z")
assert pr.next_call() is None and pr.budget == 1 and pr.in_flight() == [1, 2]
assert pr.on_response(2, 1) is True and pr.candidates() == ["B", "D", "F"]
assert pr.on_timeout(1) is True and pr.in_flight() == []
assert pr.next_call() == (3, "x") and pr.budget == 0
assert pr.on_response(1, 2) is True and pr.candidates() == ["D"]
assert pr.on_response(3, 2) is True and pr.on_response(3, 0) is False and pr.on_timeout(3) is False
assert pr.next_call() is None and pr.candidates() == ["D"]
expect(KeyError, pr.on_response, 4, 0)
expect(KeyError, pr.on_timeout, 0)
pr = Prober(STATES, PROBES, TABLE, budget=2)
assert pr.next_call() == (1, "x")
expect(ValueError, pr.on_response, 1, 7)
assert pr.in_flight() == [1] and pr.candidates() == STATES and pr.budget == 1      # nothing changed
expect(ValueError, Prober, [], PROBES, TABLE, 1)
expect(ValueError, Prober, ["A", "A"], PROBES, TABLE, 1)
expect(ValueError, Prober, STATES, PROBES, TABLE, -1)
expect(ValueError, Prober, STATES + ["G"], PROBES, TABLE, 1)
assert Prober(["E"], PROBES, TABLE, 5).next_call() is None
assert choose_probe(STATES, ["w", "y", "z"], TABLE) == "y"     # the rule without joint classes would waste call 2


class ModelProber:
    """Written from the statement: the candidates are recomputed from the list of applied responses, and joint
    classes are compared pair by pair."""

    def __init__(self, states, probes, table, budget):
        if not states or len(set(states)) != len(states) or budget < 0:
            raise ValueError
        if not all(s in table.get(p, {}) for p in probes for s in states):
            raise ValueError
        self.states, self.probes, self.table, self.budget = states, probes, table, budget
        self.calls, self.applied = [], []          # calls[i] = [probe, "flight" | "timeout" | "answered"]

    def candidates(self):
        return [s for s in self.states if all(self.table[p][s] == r for p, r in self.applied)]

    def in_flight(self):
        return [i + 1 for i, (_, st) in enumerate(self.calls) if st == "flight"]

    def same(self, group, s, t):
        return all(self.table[p][s] == self.table[p][t] for p in group)

    def next_call(self):
        if self.budget == 0:
            return None
        cands, pending = self.candidates(), [self.calls[i - 1][0] for i in self.in_flight()]
        keys = []
        for idx, q in enumerate(self.probes):
            if any(self.same(pending, s, t) and not self.same([q], s, t) for s in cands for t in cands):
                same = [sum(self.same(pending + [q], s, t) for t in cands) for s in cands]
                keys.append((max(same), sum(same), idx))
        if not keys:
            return None
        self.budget -= 1
        self.calls.append([self.probes[min(keys)[2]], "flight"])
        return len(self.calls), self.calls[-1][0]

    def on_response(self, call_id, response):
        if not 1 <= call_id <= len(self.calls):
            raise KeyError(call_id)
        probe, st = self.calls[call_id - 1]
        if st == "answered":
            return False
        if not any(self.table[probe][s] == response for s in self.candidates()):
            raise ValueError
        self.applied.append((probe, response))
        self.calls[call_id - 1][1] = "answered"
        return True

    def on_timeout(self, call_id):
        if not 1 <= call_id <= len(self.calls):
            raise KeyError(call_id)
        if self.calls[call_id - 1][1] != "flight":
            return False
        self.calls[call_id - 1][1] = "timeout"
        return True


def attempt(obj, op, *args):
    try:
        return "ok", getattr(obj, op)(*args)
    except (KeyError, ValueError) as exc:
        return "err", type(exc)


rng = random.Random(11)
seen = dict(retry=0, late=0, joint=0, idle=0, errors=0)
for _ in range(800):
    states, probes, table, n_codes = random_table(rng)
    hidden, budget = rng.choice(states), rng.randint(0, 6)
    real, model = Prober(states, probes, table, budget), ModelProber(states, probes, table, budget)
    truthful = True                                         # every response applied so far is the true one
    for _ in range(30):
        n_calls, r = len(model.calls), rng.random()
        if r < 0.4 or not n_calls:
            op, args = "next_call", ()
        elif r < 0.75:
            call_id = rng.randint(1, n_calls + 1)                       # id n_calls + 1 was never issued
            probe = model.calls[min(call_id, n_calls) - 1][0]
            response = table[probe][hidden] if rng.random() < 0.85 else rng.randrange(n_codes + 1)
            op, args = "on_response", (call_id, response)
        else:
            op, args = "on_timeout", (rng.randint(0, n_calls),)           # id 0 was never issued
        flight_before, status_before = model.in_flight(), [c[1] for c in model.calls]
        got, want = attempt(real, op, *args), attempt(model, op, *args)
        assert got == want, (op, args, got, want)
        assert real.candidates() == model.candidates() and real.in_flight() == model.in_flight()
        assert real.budget == model.budget
        seen["errors"] += got[0] == "err"
        if op == "next_call" and got[1] is not None:
            seen["retry"] += [probe for probe, _ in model.calls].count(got[1][1]) > 1
            seen["joint"] += bool(flight_before)
        elif op == "next_call":
            seen["idle"] += model.budget > 0 and bool(flight_before)   # the calls in flight settle everything
        elif op == "on_response" and got == ("ok", True):
            seen["late"] += status_before[args[0] - 1] == "timeout"
            truthful = truthful and args[1] == table[model.calls[args[0] - 1][0]][hidden]
        assert not truthful or hidden in real.candidates()
print("Part 2 agrees with the model on 800 random runs:", seen)
assert min(seen.values()) > 50

# with nothing in flight, the first choice of Prober is Part 1's choice
for _ in range(500):
    states, probes, table, _ = random_table(rng)
    first = Prober(states, probes, table, 1).next_call()
    assert (first and first[1]) == choose_probe(states, probes, table)


# --- follow-ups: the greedy rule against the fewest calls, and information gain against the worst case ---
def fewest_calls(cands, probes, table, memo):
    """The fewest calls that, whatever the hidden state, leave candidates that no probe splits."""
    key = frozenset(cands)
    if key not in memo:
        options = []
        for p in probes:
            groups = {}
            for s in cands:
                groups.setdefault(table[p][s], []).append(s)
            if len(groups) > 1:
                options.append(1 + max(fewest_calls(g, probes, table, memo) for g in groups.values()))
        memo[key] = min(options, default=0)
    return memo[key]


n_worse = 0
for _ in range(600):
    states, probes, table, _ = random_table(rng, max_states=8, max_probes=6)
    greedy = 0
    for hidden in states:
        log = []
        identify(states, probes, table, oracle(table, hidden, log), len(probes))
        greedy = max(greedy, len(log))
    best = fewest_calls(states, probes, table, {})
    assert greedy >= best
    n_worse += greedy > best
print("tables on which the greedy rule needs more calls than the best strategy:", n_worse, "of 600")
assert n_worse > 0


def bits(sizes):
    n = sum(sizes)
    return -sum(c / n * math.log2(c / n) for c in sizes)


assert bits([4, 1, 1, 1, 1]) == 2.0 and round(bits([3, 3, 2]), 2) == 1.56
eight = [chr(65 + i) for i in range(8)]
split_table = {"a": dict(zip(eight, [0, 0, 0, 0, 1, 2, 3, 4])), "b": dict(zip(eight, [0, 0, 0, 1, 1, 1, 2, 2]))}
assert choose_probe(eight, ["a", "b"], split_table) == "b"           # the worst case prefers 3, 3, 2
assert max("ab", key=lambda p: bits(list(Counter(split_table[p].values()).values()))) == "a"   # 2 bits > 1.56
```

</details>

</details>
