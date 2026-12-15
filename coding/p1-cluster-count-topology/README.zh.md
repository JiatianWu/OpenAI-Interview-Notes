# 集群节点计数与拓扑（树上消息传递）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE | tree, message-passing, distributed-systems, idempotency | 3 个部分 |
<!-- meta:end -->

## 题目

一个集群的机器组成一棵有根树。每台机器只能给自己的*父节点*（parent）或某个*子节点*（child）发消息，机器之间没有其他通信渠道，特别是两个兄弟节点（sibling）之间不能直接通信。通信是异步的：发送消息只是将其放入队列，接收方的 `receive_message` 会在之后某个无法预知的时刻运行。本题在下面这个模拟网络上进行，代码完整给出，后面每个 Part 都会用到。

- `run(max_rounds)` 按轮投递消息。每一轮取出队列里当前的全部消息，用网络自带的随机数生成器打乱，再按打乱后的顺序逐条调用目标机器的 `receive_message`，因此投递顺序与发送顺序无关。投递期间，处理函数 `receive_message` 自己也可以调用 `send_async_message`；这些新消息排进下一轮，绝不会加入正在投递的这一轮，从而保证消息不可能在发送之前被处理。队列为空时 `run()` 停止；为了防止某个处理函数无限发消息，`run()` 最多运行 `max_rounds` 轮。
- `Node(node_id, parent_id, children_ids, network)` 是给定的节点骨架，每个 Part 均需继承它。`node_id` 是本机 id，`parent_id` 是父节点 id（仅根节点为 `None`），`children_ids` 是各子节点 id 列表，`network` 是发送消息所用的 `Network` 实例。
- `on_tick()` 仅在 Part 3 使用：`UnreliableNetwork.run()` 每轮会调用它一次；在此之前用不到它，基础 `Network` 也从不调用它。

```python
import random


class Network:
    """A minimal asynchronous network. send_async_message only enqueues a message; nothing is
    delivered synchronously. run() repeatedly takes every message currently queued, shuffles it
    with the network's own random generator (delivery order has nothing to do with send order),
    and calls receive_message on each target in that shuffled order. A handler invoked while a
    round is being delivered may itself call send_async_message; those new messages join the queue
    for the NEXT round, never the one being delivered, so a message can never be processed before
    it is sent. run() stops once the queue is empty, or after max_rounds as a safety net against a
    handler that keeps sending forever."""

    def __init__(self, seed=0):
        self.nodes = {}
        self._queue = []                 # list of (to_id, from_id, message), not yet delivered
        self._rng = random.Random(seed)  # warning: seeded, so a run is reproducible for a fixed seed

    def register(self, node):
        self.nodes[node.node_id] = node

    def send_async_message(self, from_id, to_id, message):
        self._queue.append((to_id, from_id, message))

    def run(self, max_rounds=10_000):
        rounds = 0
        while self._queue and rounds < max_rounds:
            batch, self._queue = self._queue, []       # warning: freeze this round's batch first, so
            self._rng.shuffle(batch)                    #       sends made while delivering it land
            for to_id, from_id, message in batch:       #       in self._queue for the NEXT round
                self.nodes[to_id].receive_message(from_id, message)
            rounds += 1
        return rounds


class Node:
    """Given skeleton, subclassed for every part. node_id is this machine's id, parent_id its
    parent's id (None only for the root), children_ids the ids of its children, and network the
    Network instance to send through."""

    def __init__(self, node_id, parent_id, children_ids, network):
        self.node_id = node_id
        self.parent_id = parent_id
        self.children_ids = list(children_ids)
        self.network = network
        network.register(self)

    def send(self, to_id, message):
        self.network.send_async_message(self.node_id, to_id, message)

    def receive_message(self, from_id, message):
        raise NotImplementedError

    def on_tick(self):
        """Called once per round by UnreliableNetwork.run() (Part 3); unused before that, and the
        base Network above never calls it."""
```

`message` 可以是你选择的任意 Python 对象（例如字符串、元组或小型字典）。这个模拟环境从不检查也不序列化消息，因此消息格式完全由你决定。发起查询的一方直接在根节点上调用 `receive_message(None, ...)`，就像这是一条“来自集群外部”的消息；只有这一次调用的 `from_id` 为 `None`，其他机器发来的消息 `from_id` 永远不为 `None`。

下面例子里用到的树包含 8 台机器：

```text
        A
     /  |  \
    B   C   D
   / \      |
  E   F     G
            |
            H
```

<details>
<summary>English Original</summary>

A cluster's machines form a rooted tree. Each machine can send a message only to its *parent* or to
one of its *children*; there is no other channel between machines, and in particular two siblings
cannot talk directly. Communication is asynchronous: sending a message only queues it, and the
receiving machine's `receive_message` runs at some later, unpredictable time. The exercise runs on
the simulated network above (`Network` and `Node`), given in full and used by every part below.

A `message` can be any Python object you choose — a string, a tuple, a small dict; this simulation
never inspects or serialises it, so its shape is entirely up to you. The process that starts a query
calls `receive_message(None, ...)` directly on the root, exactly as if it were a message "from
outside the cluster"; `from_id` is `None` only for that one call, never for a message from another
machine.

The tree used in the examples below has 8 machines:

```text
        A
     /  |  \
    B   C   D
   / \      |
  E   F     G
            |
            H
```

</details>

### Part 1 —— 统计集群机器数

实现一个 `Node` 子类及其 `receive_message` 方法，使 `Network.run()` 返回后，根节点的 `result` 属性保存整个集群的机器总数（包含根节点本身）：

- 计数从根节点收到最初的 `receive_message(None, ...)` 调用时启动。
- 没有子节点的机器立即响应，不联系其他任何机器。
- 有子节点的机器将请求转发给所有子节点，并等待全部子节点都响应后再加 1（计入自身），将总数汇报给父节点；若当前机器是根节点，则把总数存入 `self.result`，不向任何节点发送响应。
- 子节点可能以任意顺序响应，代码不能假设任何特定到达顺序。
- 若根节点本身没有子节点，计数结果为 1。

```py
class CountingNode(Node):
    def receive_message(self, from_id: str | None, message) -> None:
        """After Network.run() returns, self.result on the ROOT holds the number of machines in
        the whole cluster."""
```

以上面这棵树为例：

- `A` 将请求转发给 `B`、`C`、`D`；
- `C` 是叶子，立刻发回 `1`；
- `B` 转发给叶子 `E` 和 `F`，待两者均响应后（不论先后）向 `A` 汇报 `1 + 1 + 1 = 3`；
- `D` 转发给 `G`，`G` 再转发给 `H`；`H` 发回 `1`，`G` 汇报 `1 + 1 = 2`，`D` 汇报 `1 + 2 = 3`；
- `A` 收齐 `B`、`C`、`D` 的响应后（不论先后），计算 `1 + 3 + 1 + 3 = 8` 并写入 `A.result`。

<details>
<summary>English Original</summary>

Implement `receive_message` on a `Node` subclass so that, once `Network.run()` returns, the root's
own `result` attribute holds the number of machines in the cluster, including the root itself.

- The count starts when the root receives the initial `receive_message(None, ...)` call.
- A machine with no children answers immediately, without contacting anyone.
- A machine with children forwards the request to all of them and waits until every one of them has
  answered before adding 1 for itself and reporting the total to its own parent — or, if it is the
  root, storing it in `result` instead of sending it anywhere.
- Children may answer in any order, and the code must not assume a particular one.
- If the root itself has no children, the count is 1.

On the tree above: `A` forwards to `B`, `C`, `D`. `C` is a leaf and answers `1` right away. `B`
forwards to `E` and `F`, both leaves, and once both have answered — in whichever order they arrive —
reports `1 + 1 + 1 = 3` to `A`. `D` forwards to `G`, which forwards to `H`; `H` answers `1`, `G`
reports `1 + 1 = 2`, and `D` reports `1 + 2 = 3`. Once `A` has heard from `B`, `C` and `D`, in
whatever order, it computes `1 + 3 + 1 + 3 = 8`, which is `A.result`.

</details>

### Part 2 —— 汇总拓扑结构

沿用 Part 1 的“向下请求、向上汇聚”流程，但这次收集的不是机器数，而是整棵树的形状，表示为*拓扑字符串*（topology string）。机器 id 是不包含 `(`、`)` 和 `,` 的字符串。以机器 `x` 为根的子树，其拓扑字符串定义如下：

- 若 `x` 没有子节点，则为 `x` 本身；
- 否则依次拼接 `x`、`(`、各子节点的子树拓扑字符串（用 `,` 分隔，不含空格）、`)`；
- 子节点按 id 从小到大排列（按字符串字典序比较），与它们在 `children_ids` 中的顺序及响应到达的先后均无关。

例如，机器 `1` 有子节点 `2` 和 `3`，`2` 有子节点 `4` 和 `5`，`3` 只有单个子节点 `6`，则其拓扑字符串为 `1(2(4,5),3(6))`。`Network.run()` 返回后，根节点的 `result` 属性必须保存整个集群的拓扑字符串。

```py
class TopologyNode(Node):
    def receive_message(self, from_id: str | None, message) -> None:
        """After Network.run() returns, self.result on the ROOT holds the topology string of the
        whole cluster, children in increasing order of id."""
```

在上面这棵树上，结果是 `"A(B(E,F),C,D(G(H)))"`。

<details>
<summary>English Original</summary>

Do the same downward-request, upward-aggregation as Part 1, but gather the shape of the whole tree
instead of a count, as a *topology string*. Machine ids are strings that contain none of the characters
`(`, `)` and `,`. The topology string of the subtree rooted at machine `x` is `x` itself if `x` has no
children. Otherwise it is `x`, then `(`, then the topology strings of its children's subtrees separated
by `,` with no spaces, then `)`. The children appear in increasing order of id (ids compared as strings),
whatever order they are listed in `children_ids` or answer in. For instance, machine `1` with children `2`
and `3`, where `2` has children `4` and `5` and `3` has the single child `6`, is `1(2(4,5),3(6))`. Once
`Network.run()` returns, the root's `result` attribute must hold the topology string of the whole
cluster.

On the tree above, the result is `"A(B(E,F),C,D(G(H)))"`.

</details>

### Part 3 —— 消息重复与丢失

现在请求和响应都可能被投递多次，也可能完全丢失。`Network` 扩展为 `UnreliableNetwork`，增加了两个彼此独立、对每条消息分别生效的概率参数以及一个逻辑时钟（logical clock），完整代码见下：

- `send_async_message(from_id, to_id, message)` 以概率 `drop_prob` 丢弃消息（不入队，永远不会被投递）；未被丢弃的消息再以概率 `duplicate_prob` 产生一份独立副本一并入队，使这一次发送触发目标的 `receive_message` 运行两次。
- `run(max_rounds, idle_rounds_to_stop)` 每轮结束后对每个已注册节点调用一次 `on_tick()`（即使该轮队列为空也照常调用）。这是模型中唯一的时间概念，节点靠它检测某个子节点沉默过久并触发重发。当队列连续 `idle_rounds_to_stop` 轮为空，或累计运行满 `max_rounds` 轮时，`run()` 停止（以先满足者为准）。

```python
class UnreliableNetwork(Network):
    """A message is independently dropped with probability drop_prob (never delivered at all) and,
    if not dropped, duplicated with probability duplicate_prob (a second, unrelated copy is queued,
    so receive_message runs twice for that one send). After every round -- including one where the
    queue happened to be empty -- on_tick() is called once on every registered node; this is the
    model's only notion of time, and it is what a node uses to notice that a child has been silent
    for too long and resend to it. run() stops once the queue has been empty for
    idle_rounds_to_stop consecutive rounds, or after max_rounds, whichever comes first."""

    def __init__(self, drop_prob=0.0, duplicate_prob=0.0, seed=0):
        super().__init__(seed=seed)
        self.drop_prob = drop_prob
        self.duplicate_prob = duplicate_prob

    def send_async_message(self, from_id, to_id, message):
        if self._rng.random() < self.drop_prob:
            return                                        # warning: silently discarded, never queued
        super().send_async_message(from_id, to_id, message)
        if self._rng.random() < self.duplicate_prob:
            super().send_async_message(from_id, to_id, message)   # a second, independent delivery

    def run(self, max_rounds=10_000, idle_rounds_to_stop=30):
        idle, rounds = 0, 0
        while rounds < max_rounds:
            if self._queue:
                batch, self._queue = self._queue, []
                self._rng.shuffle(batch)
                for to_id, from_id, message in batch:
                    self.nodes[to_id].receive_message(from_id, message)
                idle = 0
            else:
                idle += 1
            for node in self.nodes.values():
                node.on_tick()                            # warning: ticks even on an idle round, so a
            rounds += 1                                    #       pending timeout still fires
            if idle >= idle_rounds_to_stop and not self._queue:
                break
        return rounds
```

`run()` 无法直接判断一次查询是否已经完成，只能把队列连续 `idle_rounds_to_stop` 轮为空视为结束。被丢弃的消息不会在队列里留下任何痕迹，因此仍在等待响应的机器必须在远小于 `idle_rounds_to_stop` 的 tick 间隔内重发，否则 `run()` 会在结果产生之前就提前返回。

请重新实现 Part 1 和 Part 2，使它们在 `UnreliableNetwork` 上运行时仍能得到正确结果。现在每次查询都会携带一个唯一的 `request_id`，由发起查询的调用方（即在根节点上调用 `receive_message(None, ...)` 的一方）指定。实现需满足以下四条规则：

- **已完成请求的缓存重放**：机器收到请求时，若该 `request_id` 已处理完毕，必须直接重发缓存的答案，而不能重新计算。
- **进行中请求的去重**：机器收到请求时，若该 `request_id` 仍在处理中，必须忽略此重复请求，而不能重新启动一轮汇聚。
- **子节点响应幂等性**：同一个子节点的答案不能被计入两次——针对同一 `request_id`，来自同一子节点的多条响应不得重复并入汇总结果。
- **按子节点粒度的超时重发**：针对某个 `request_id`，若机器在若干 tick 内未收到某个子节点的响应，则只向该子节点重发请求，而不能向所有子节点广播重发。

某个 `request_id` 的查询完成后，最终结果存入根节点的 `self.results[request_id]`。`on_tick()` 由 `UnreliableNetwork.run()` 每轮调用一次：当某个子节点针对某 `request_id` 等待超时时，在其中向该子节点重发请求。

```py
class RobustNode(Node):
    def receive_message(self, from_id: str | None, message) -> None:
        """Same task as Parts 1-2, run over an UnreliableNetwork. Once the query for a given
        request_id has finished, its value is stored in self.results[request_id] on the ROOT;
        correct even when requests or responses are duplicated or dropped."""

    def on_tick(self) -> None:
        """Called once per round by UnreliableNetwork.run(). Resend a request to any child that has
        been pending too long for some request_id."""
```

以上面这棵树为例，取 `drop_prob = duplicate_prob = 0.2`，先发起查询（例如调用 `root.receive_message(None, ("request", "count", "q1"))`），再运行 `network.run()`。对于 0 到 999 中的任意随机种子，`root.results["q1"]` 都必须等于 `8`，与 Part 1 的结果一致。

<details>
<summary>English Original</summary>

Requests and responses can now be delivered more than once, or not at all. `Network` gains two
independent per-message probabilities and a logical clock (`UnreliableNetwork` above).

`run()` cannot tell whether a query has finished: it treats `idle_rounds_to_stop` consecutive rounds
with an empty queue as the end. A dropped message leaves nothing in the queue, so a machine that is
still waiting for an answer has to resend well within that many ticks, or `run()` returns before the
result exists.

Redo Part 1 and Part 2 so the final result is still correct when running on an `UnreliableNetwork`.
Every query now carries a `request_id`, unique to that one invocation, chosen by whoever starts it
(the caller that invokes `receive_message(None, ...)` on the root).

- A machine that receives a request whose `request_id` it has already finished must resend its
  cached answer for that request, not recompute it.
- A machine that receives a request whose `request_id` it is still working on must ignore the
  duplicate rather than starting a second aggregation.
- A machine must not count the same child's answer twice: two responses from the same child for the
  same `request_id` must not both be folded into the total.
- If a machine has not heard back from one of its children for a given `request_id` within some
  number of ticks, it must resend the request to that child alone, not to every child again.

On the tree above, with `drop_prob = duplicate_prob = 0.2`, after a start call such as
`root.receive_message(None, ("request", "count", "q1"))` followed by `network.run()`,
`root.results["q1"]` must equal `8`, exactly as in Part 1, for every network seed from 0 to 999.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前先与面试官确认两件事：

- **并发查询**：同一台机器是否需要同时处理两个不同的查询？下文假设需要，因为支持它没有额外复杂度成本。
- **状态保留期**：每个请求的状态能否永久保留在内存中？下文假设可以，因为这是算法逻辑题而非长期运行的线上服务。

<details>
<summary>English Original</summary>

Confirm with the interviewer whether the same machine ever needs to answer two different queries at
once (assumed yes below, since it costs nothing extra) and whether keeping per-request state forever
is acceptable (assumed yes, this is a logic exercise, not a long-running service).

</details>

### Part 1

**思路**：Part 1 和 Part 2 的形状相同，都是向下广播请求、向上汇聚答案，区别只在于机器如何合并子节点的答案。所以这套骨架只在 `QueryNode` 里写一次，每种查询在 `QUERIES` 中配置一对函数：`leaf_value(node)` 是没有子节点的机器贡献的值；`combine(node, child_values)` 是有子节点的机器在所有子节点都答复后算出的值，其中 `child_values` 按子节点 id 升序排列。

**请求**（来自父节点；对根节点来说来自集群外部）：叶子立即用 `leaf_value(self)` 答复。其他机器记下要等待的子节点 `_pending[query_type] = set(children_ids)`，新建一个空的 `_answers[query_type]`，再把请求转发给每个子节点。

**响应**：来自子节点 `from_id` 的响应存为 `_answers[query_type][from_id]`，`from_id` 从 `_pending` 中移除。子节点的答复顺序任意，所以在 `_pending` 变空之前不做别的事；变空后，把答案按子节点 id 升序排好、合并，再交给 `_respond`。

**`_respond`**：根节点（`parent_id` 为 `None`）把值存进 `result`，其他机器把 `("response", query_type, value)` 发给父节点。

在示例树上计数，逐轮展示。无论网络的随机种子是多少，每条消息都在发出它的那一轮的下一轮送达，变化的只是同一轮内的顺序：

```text
轮次   送达的消息                                    本轮之后的 A._pending["count"]
1      请求 A->B、A->C、A->D                         {B, C, D}
2      请求 B->E、B->F、D->G；响应 C->A 1            {B, D}
3      请求 G->H；响应 E->B 1、F->B 1                {B, D}
4      响应 B->A 3、H->G 1                           {D}
5      响应 G->D 2                                   {D}
6      响应 D->A 3                                   {}，于是 A.result = 1 + 3 + 1 + 3 = 8
```

```python
# we write the shape once: broadcast a request down, aggregate the answers back up
# only the combining rule differs between parts, so each query_type maps to a pair of functions
QUERIES = {}  # query_type -> (leaf_value(node), combine(node, child_values in increasing child id order))


class QueryNode(Node):
    """Broadcasts a request down the tree and aggregates the answers back up."""

    def __init__(self, node_id, parent_id, children_ids, network):
        super().__init__(node_id, parent_id, children_ids, network)
        self.result = None  # set on the ROOT only, once the query has completed
        self._pending = {}  # query_type -> set of children that have not answered yet
        self._answers = {}  # query_type -> {child_id: value}, warning: per child, not a running total

    def _respond(self, query_type, value):
        """Stores value in self.result on the root, or sends a response to the parent."""
        if self.parent_id is None:  # the root keeps the value instead of sending it
            self.result = value
        else:
            self.send(self.parent_id, ("response", query_type, value))

    def receive_message(self, from_id: str | None, message) -> None:
        """After Network.run() returns, self.result on the ROOT holds the value of the query."""
        kind = message[0]
        if kind == "request":  # from the parent, or from outside for the root
            _, query_type = message
            leaf_value, _ = QUERIES[query_type]
            if not self.children_ids:
                self._respond(query_type, leaf_value(self))  # a leaf answers immediately
                return
            # first we remember who has to answer, then we forward the request
            self._pending[query_type] = set(self.children_ids)
            self._answers[query_type] = {}
            for child in self.children_ids:
                self.send(child, ("request", query_type))
        elif kind == "response":  # from one child
            _, query_type, value = message
            pending = self._pending.get(query_type, ())
            if from_id not in pending:
                return  # warning: not a child we are still waiting on
            self._answers[query_type][from_id] = value
            pending.discard(from_id)
            if not pending:  # every child has now answered
                _, combine = QUERIES[query_type]
                # warning: children answer in any order, so we put the values back in increasing id order
                child_values = [self._answers[query_type][c] for c in sorted(self.children_ids)]
                self._respond(query_type, combine(self, child_values))


QUERIES["count"] = (
    lambda node: 1,
    lambda node, child_counts: 1 + sum(child_counts),  # 1 for the node itself
)
CountingNode = QueryNode  # Part 1: start it with ("request", "count")
```

这里专门记录每个答案来自哪个子节点，而不是直接累加到运行总数中。在可靠网络上做计数时，两种做法并无差别；但按子节点记录既能让 Part 2 把答案按 id 升序整理，也能让 Part 3 识别重复响应。

<details>
<summary>English Original</summary>

**The idea.** Parts 1 and 2 have the same shape, a request broadcast down the tree and the answers aggregated back
up, and differ only in how a machine combines its children's answers. So the shape is written once, in `QueryNode`,
and each query type is configured in `QUERIES` with a pair of functions: `leaf_value(node)` for what a childless
machine contributes, and `combine(node, child_values)` for what a machine with children computes once every child
has answered, with the values listed in increasing order of child id.

**A request** (from the parent, or from outside for the root): a leaf answers at once with `leaf_value(self)`. Any
other machine records the children it waits for, `_pending[query_type] = set(children_ids)`, starts an empty
`_answers[query_type]` and forwards the request to every child.

**A response** from child `from_id` is stored as `_answers[query_type][from_id]`, and `from_id` leaves `_pending`.
Children answer in any order, so nothing else happens until `_pending` is empty; then the values are put back in
increasing order of child id, combined, and passed to `_respond`.

**`_respond`** stores the value in `result` on the root, whose `parent_id` is `None`, and sends
`("response", query_type, value)` to the parent on any other machine.

The count on the example tree, round by round. Whatever the network's seed, each message arrives in the round after
the one in which it was sent, so only the order within a round changes:

```text
round  messages delivered                            A._pending["count"] after the round
1      requests A->B, A->C, A->D                     {B, C, D}
2      requests B->E, B->F, D->G; response C->A 1    {B, D}
3      request G->H; responses E->B 1, F->B 1        {B, D}
4      responses B->A 3, H->G 1                      {D}
5      response G->D 2                               {D}
6      response D->A 3                               {}, so A.result = 1 + 3 + 1 + 3 = 8
```

Recording which child each answer came from, instead of just adding to a running total, makes no
difference to a count on a reliable network. Part 2 needs it to put the answers back into
increasing id order, and Part 3 needs it to recognise a repeated answer.

</details>

### Part 2

拓扑查询只需要更换一对函数：叶子节点贡献自身 id；合并时将各子节点的拓扑字符串用逗号连接，外层套上当前节点的 id 与括号。前面的 `child_values` 已经按子节点 id 升序排好。

```python
QUERIES["topology"] = (
    lambda node: node.node_id,
    lambda node, child_topologies: f"{node.node_id}({','.join(child_topologies)})",
)
TopologyNode = QueryNode      # Part 2: the same class, started with ("request", "topology")
```

<details>
<summary>English Original</summary>

The topology query needs only a different pair of functions: a leaf contributes its own id, and combining
wraps a node's id around its children's topology strings, joined by commas, which `child_values` above
already produces in increasing id order.

</details>

### Part 3

**思路**：有了重试和重复，同一条消息可能在任何时刻到达多次，所以每个处理函数都必须是*幂等*（idempotent）的：重复的请求或响应不能改变机器已经记录的内容。`RobustNode` 沿用 Part 1、2 在 `QUERIES` 中的 `leaf_value` 和 `combine`，只换掉包在外面的状态机，而且所有状态都按 `request_id` 分开保存。

**每个请求的状态**：`_new_state` 为一个 `request_id` 保存：`query_type`；仍在等待的子节点 `pending`，以及目前收到的答案 `answers`，和 `QueryNode` 一样按子节点 id 索引；汇聚是否已经 `done`，以及算出的 `value`；`last_sent[child]`，即上一次向每个子节点发送请求时的 tick。已完成的状态永久保留，同时充当答案的缓存。

**收到某个 `request_id` 的请求**：

- 从未见过：新建状态；叶子立即用 `leaf_value(self)` 完成，其他机器把请求发给每个子节点；
- 已经 `done`：`_reply` 把缓存的 `value` 再发一次，不重新计算任何东西；
- 仍在进行中：忽略它，所以重复的请求永远不会触发第二次广播。

**收到来自 `from_id` 的响应**：只有在请求已知、尚未 `done`，并且 `from_id` 仍在 `pending` 中时才接受。接受时把值记入 `answers`，并把 `from_id` 移出 `pending`，所以这个子节点之后发来的任何副本（网络复制的，或是对重试的答复）都会被丢弃，每个子节点恰好参与一次 `combine`。`pending` 变空时，按子节点 id 升序合并答案，再由 `_finish` 把状态标为 `done`、存下 `value` 并答复。

**`_reply`**：在根节点上把值存进 `results[request_id]`，在其他机器上把值发给父节点。

**`on_tick`**：先推进 `_tick`；对每个尚未完成的请求，凡是仍在 `pending` 中、且 `last_sent` 已过去至少 `TIMEOUT = 3` 个 tick 的子节点，就只向这个子节点重发请求，并把这次的 tick 记入 `last_sent`。它遍历的是列表 `children_ids`，而不是集合 `pending`：发送顺序决定了带种子的网络丢掉哪些消息，而字符串集合的遍历顺序会随哈希种子（`PYTHONHASHSEED`）变化。

在示例树上走一遍：只有一个查询 `q1`，消息的送达、重复和丢失都由手工安排，并且只推进相关机器的计时：

1. A 发起 `q1`。C 和 D 分别答复 1 和 3，于是 A 只在等 B：`pending {B}`，`answers {C: 1, D: 3}`。
2. A 发给 B 的请求到达两次。第一份副本为 B 新建状态，B 向 E 和 F 各发一个请求；第二份副本发现 `q1` 仍在进行中，被忽略。
3. B 发给 F 的请求丢失。E 答复 1，这个答复到达两次：第一份被记录（`pending {F}`，`answers {E: 1}`），第二份被丢弃，因为 E 已不在 `pending` 中。
4. 三个 tick 之后，B 只向 F 重发请求。
5. F 答复 1。B 完成，值为 1 + 1 + 1 = 3，并把它发给 A，但这个响应丢失了。
6. 三个 tick 之后，A 向它唯一仍在等待的子节点 B 重发请求。B 已经完成，于是从缓存重放 3，不再询问 E 或 F。
7. 重放的响应到达，A 完成，值为 1 + 3 + 1 + 3 = 8：`results["q1"] == 8`。

```python
class RobustNode(Node):
    """QueryNode's protocol over the same QUERIES table, with all state kept per request_id."""

    TIMEOUT = 3  # ticks to wait for a child's answer before asking that child again

    def __init__(self, node_id, parent_id, children_ids, network):
        super().__init__(node_id, parent_id, children_ids, network)
        self.results = {}  # request_id -> final value, on the ROOT only
        self._state = {}  # request_id -> see _new_state; kept forever, it is also the cache
        self._tick = 0

    def _new_state(self, query_type):
        """Returns a fresh per-request state dict for query_type, waiting on every child at self._tick."""
        return {
            "query_type": query_type,
            "pending": set(self.children_ids),
            "answers": {},  # warning: keyed by child_id, never `+=`
            "done": False,
            "value": None,
            "last_sent": {c: self._tick for c in self.children_ids},
        }

    def receive_message(self, from_id: str | None, message) -> None:
        """Same task as Parts 1-2, run over an UnreliableNetwork. Once the query for a given
        request_id has finished, its value is stored in self.results[request_id] on the ROOT;
        correct even when requests or responses are duplicated or dropped."""
        kind = message[0]
        if kind == "request":
            _, query_type, request_id = message
            state = self._state.get(request_id)
            if state is not None:
                if state["done"]:
                    self._reply(request_id)  # warning: cached replay, nothing is recomputed
                return  # warning: still in progress, so we ignore it and do not restart
            leaf_value, _ = QUERIES[query_type]
            self._state[request_id] = self._new_state(query_type)
            if not self.children_ids:
                self._finish(request_id, leaf_value(self))
                return
            for child in self.children_ids:
                self.send(child, ("request", query_type, request_id))
        elif kind == "response":
            _, request_id, value = message
            state = self._state.get(request_id)
            if state is None or state["done"] or from_id not in state["pending"]:
                return  # warning: a repeated or late answer, this child is already recorded
            state["answers"][from_id] = value
            state["pending"].discard(from_id)
            if not state["pending"]:  # every child has now answered
                _, combine = QUERIES[state["query_type"]]
                child_values = [state["answers"][c] for c in sorted(self.children_ids)]  # increasing id order
                self._finish(request_id, combine(self, child_values))

    def _finish(self, request_id, value):
        """Marks request_id done with value in the cache and delivers it via _reply."""
        state = self._state[request_id]
        state["done"], state["value"] = True, value
        self._reply(request_id)

    def _reply(self, request_id):
        """Stores request_id's cached value in self.results on the root, or sends it to the parent."""
        state = self._state[request_id]
        if self.parent_id is None:
            self.results[request_id] = state["value"]
        else:
            self.send(self.parent_id, ("response", request_id, state["value"]))

    def on_tick(self) -> None:
        """Called once per round by UnreliableNetwork.run(). Resend a request to any child that has
        been pending too long for some request_id."""
        self._tick += 1
        for request_id, state in self._state.items():
            if state["done"]:
                continue
            for child in self.children_ids:  # warning: not the set, its order changes from run to run
                if child in state["pending"] and self._tick - state["last_sent"][child] >= self.TIMEOUT:
                    # we resend to this child alone, not to every child again
                    self.send(child, ("request", state["query_type"], request_id))
                    state["last_sent"][child] = self._tick
```

**为什么结果正确**：已完成的机器不会再改变自己的 `value`，只会重放它；每个子节点恰好以这个值参与一次 `combine`。所以从叶子往上，每台机器算出的都是可靠网络下它应得的值，根节点也不例外：任何重放的消息都改变不了结果。

**终止**：查询以极高的概率终止，但不能保证一定终止。只要根节点尚未完成，它就有仍在等待的子节点，并每隔 `TIMEOUT` 个 tick 向它重发一次；如果网络一直运行下去，查询会以概率 1 完成。然而 `run()` 在连续 `idle_rounds_to_stop = 30` 轮静默后就会放弃，这需要至少连续丢掉 10 次重发，概率量级为 `drop_prob ** 10`：在 0.2 时可以忽略（约 $10^{-7}$），在 0.5 时则不可忽略（约 $10^{-3}$）。在那棵 8 台机器的树上取 `drop_prob = duplicate_prob = 0.5` 时，10,000 个种子中有 6 个返回时 `results` 里还没有结果（但绝不会是错误的结果）；取 `idle_rounds_to_stop=100` 后，全部种子都能完成。

<details>
<summary>English Original</summary>

**The idea.** With retries and duplicates, the same message can arrive several times and at any moment, so every
handler must be idempotent: a repeated request or response must leave what a machine has recorded unchanged.
`RobustNode` looks up the same `leaf_value` and `combine` functions in `QUERIES` as Parts 1 and 2; only the state
machine wrapped around them changes, and all of its state is kept per `request_id`.

**State per request.** `_new_state` holds, for one `request_id`: the `query_type`; the children still `pending`
and the `answers` received so far, keyed by child id as in `QueryNode`; whether the aggregation is `done`, and
with what `value`; and `last_sent[child]`, the tick at which each child was last asked. Finished states are kept
forever, so they double as the cache of answers.

**A request** for `request_id`:

- unknown: create the state; a leaf finishes at once with `leaf_value(self)`, and any other machine sends the
  request to every child;
- already `done`: `_reply` sends the cached `value` again, and nothing is recomputed;
- still in progress: ignore it, so a duplicate never starts a second broadcast.

**A response** from `from_id` is accepted only if the request is known, not yet `done`, and `from_id` is still in
`pending`. Accepting it records the value in `answers` and removes `from_id` from `pending`, so every later copy
from that child, a network duplicate or the reply to a retry, is dropped, and each child enters `combine` exactly
once. When `pending` is empty, the answers are combined in increasing order of child id, and `_finish` marks the
state `done`, stores the `value` and replies.

**`_reply`** stores the value in `results[request_id]` on the root, and sends it to the parent on any other
machine.

**`on_tick`** advances `_tick` and, for every unfinished request, resends the request to each child still in
`pending` whose `last_sent` is at least `TIMEOUT = 3` ticks old, to that child alone, and records the tick in
`last_sent`. It walks `children_ids`, a list, rather than the `pending` set: the order of the sends decides which
ones the seeded network drops, and the iteration order of a set of strings changes with the hash seed
(`PYTHONHASHSEED`).

A walkthrough on the example tree, with one query `q1` whose messages are delivered, duplicated or lost by hand,
and only the timers that matter ticked:

1. A starts `q1`. C and D answer 1 and 3, so A waits only for B: `pending {B}`, `answers {C: 1, D: 3}`.
2. The request from A to B arrives twice. The first copy creates B's state, and B sends one request each to E and
   F; the second copy finds `q1` in progress and is ignored.
3. The request from B to F is lost. E answers 1, and its answer arrives twice: the first copy is recorded
   (`pending {F}`, `answers {E: 1}`), the second is dropped, since E is no longer pending.
4. Three ticks later, B resends the request to F alone.
5. F answers 1. B is done with the value 1 + 1 + 1 = 3 and sends it to A, but the response is lost.
6. Three ticks later, A resends the request to B, its only pending child. B is done, so it replays 3 from its cache
   without asking E or F again.
7. The replay arrives, and A is done with the value 1 + 3 + 1 + 3 = 8: `results["q1"] == 8`.

**Why the value is right.** A finished machine never changes its `value` and only replays it, and each child enters
`combine` exactly once, with that value. Going up from the leaves, every machine therefore computes the value a
reliable network would give it, and so does the root: no replayed message can change the result.

**Termination** holds with high probability, not with certainty. While the root is unfinished, it has a pending
child and resends to it every `TIMEOUT` ticks, so on a network that kept running the query would finish with
probability 1. `run()`, however, gives up after `idle_rounds_to_stop = 30` silent rounds, which takes at least ten
lost resends in a row: on the order of `drop_prob ** 10`, negligible at 0.2 (about $10^{-7}$) but not at 0.5 (about
$10^{-3}$). On the 8-machine tree with `drop_prob = duplicate_prob = 0.5`, 6 of 10,000 seeds return with no entry
in `results`, never with a wrong one, and with `idle_rounds_to_stop=100` all of them finish.

</details>

### 追问

- **区分节点宕机与网络慢/丢包**：宕机的机器无论父节点重试多少次都不会响应，这与仅仅变慢或丢消息不同；要区分两者需要额外机制，例如*心跳*（heartbeat）或*租约*（lease），超出本题范围。
- **轮数复杂度与过早重试开销**：在深度为 $d$ 的树上，无故障时一次查询需要 $2d$ 轮；最慢路径上每丢一条消息最多额外增加 `TIMEOUT` 轮。固定的 `TIMEOUT = 3` 短于深子树的往返时间，因此父节点会向仍在正常计算的子节点过早重发请求（虽会被忽略且不影响正确性，但浪费带宽）：一条深度 100 的链在完全不丢包时共发出 3,586 条消息，而理论上只需 200 条。
- **并发多查询**：现有代码无需修改即可同时处理多个进行中的查询，因为 `_state` 和 `results` 均按 `request_id` 隔离，调用方只需传入不同的 id。若使用跨查询共享的状态（例如整台机器共用单个 `visited` 标志），第二个查询就会被误判为重复请求而丢弃。
- **多线程并发安全**：若同一台机器的 `receive_message` 和 `on_tick` 可能在多个真实线程上并发执行，“先检查、后操作”（check-then-act）步骤会产生*竞态条件*（race condition）——同一请求的两份副本可能同时发现无状态而各自广播一次，同一子节点的两条响应也可能同时通过 `pending` 检查而被重复计入。解法是为每台机器的 `_state` 配一把互斥锁，在整个处理函数执行期间持锁；由于 `send` 只是将消息入队，只要底层网络队列本身线程安全（如 `queue.Queue`），持锁调用 `send` 不会引发*死锁*（deadlock）。

<details>
<summary>English Original</summary>

- A crashed machine, as opposed to a merely slow or lossy one, never answers no matter how many times
  its parent retries; telling the two apart needs a separate mechanism such as heartbeats or a lease,
  which is out of scope here.
- On a tree of depth $d$ a fault-free query takes $2d$ rounds, and each lost message on the slowest path
  adds at most `TIMEOUT` more. The fixed `TIMEOUT = 3` is shorter than a deep subtree's round trip, so
  parents also re-ask children that are merely still working (ignored, harmless, but wasteful): a chain
  of depth 100 sends 3,586 messages without any loss, where 200 would do.
- Two queries in flight at once already work unmodified, since `_state` and `results` are both keyed
  by `request_id`; the caller only has to pick two different ids. State shared by all queries would break
  this: a machine-wide `visited` flag makes the second query's request look like a duplicate and be dropped.
- Concurrent requests with real threads: if a machine's `receive_message` and `on_tick` can run on several
  threads at once, the check-then-act steps race. Two copies of one request can both find no state and both
  broadcast, and two responses from one child can both pass the `pending` test and both be counted. Guard a
  machine's `_state` with one lock held for the whole handler. Since `send` only enqueues, holding the lock
  during a send cannot deadlock, provided the network's queue is itself thread-safe (`queue.Queue`).

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
def random_tree(rng, n):
    """children[i]: ids of the children of node i, numbered 0..n-1 with node 0 as the root."""
    children = {i: [] for i in range(n)}
    for i in range(1, n):
        parent = rng.randrange(i)
        children[parent].append(i)
    return children


def chain_tree(n):
    return {i: ([i + 1] if i + 1 < n else []) for i in range(n)}


def star_tree(n):
    return {0: list(range(1, n))} | {i: [] for i in range(1, n)}


def true_count(children, node=0):
    return 1 + sum(true_count(children, c) for c in children[node])


def true_topology(children, node=0):
    kids = sorted(children[node], key=str)         # increasing id, ids compared as strings
    if not kids:
        return str(node)
    return f"{node}({','.join(true_topology(children, c) for c in kids)})"


def build_nodes(children, network, cls):
    parent = {}
    for p, kids in children.items():
        for k in kids:
            parent[k] = p
    # children_ids in decreasing order, so nothing can rely on it being the output order
    return {i: cls(str(i), (str(parent[i]) if i in parent else None), sorted((str(c) for c in children[i]), reverse=True),
                   network)
            for i in children}


import random as _random

# Parts 1-2: random trees, a lone node, a chain and a star, against a direct traversal of the same tree.
rng = _random.Random(0)
shapes = [random_tree(rng, n) for n in [1, 2, 3, 5, 8, 12]] + [chain_tree(6), star_tree(7), {0: []}]
for children in shapes:
    for seed in range(8):
        network = Network(seed=seed)
        nodes = build_nodes(children, network, QueryNode)
        nodes[0].receive_message(None, ("request", "count"))
        network.run()
        assert nodes[0].result == true_count(children)

        network2 = Network(seed=seed + 100)
        nodes2 = build_nodes(children, network2, QueryNode)
        nodes2[0].receive_message(None, ("request", "topology"))
        network2.run()
        assert nodes2[0].result == true_topology(children)

# Part 3: the same kinds of tree over UnreliableNetwork, several (drop_prob, duplicate_prob) pairs and seeds.
rng = _random.Random(1)
shapes3 = [random_tree(rng, n) for n in [1, 2, 3, 5, 9, 14]] + [chain_tree(7), star_tree(6)]
for children in shapes3:
    for drop, dup in [(0.1, 0.1), (0.2, 0.3), (0.3, 0.2)]:
        for seed in range(6):
            network = UnreliableNetwork(drop_prob=drop, duplicate_prob=dup, seed=seed)
            nodes = build_nodes(children, network, RobustNode)
            rid = f"count-{seed}"
            nodes[0].receive_message(None, ("request", "count", rid))
            assert network.run(max_rounds=5000) < 5000   # did not hit the safety net
            assert nodes[0].results[rid] == true_count(children)

            network2 = UnreliableNetwork(drop_prob=drop, duplicate_prob=dup, seed=seed + 1000)
            nodes2 = build_nodes(children, network2, RobustNode)
            rid2 = f"topo-{seed}"
            nodes2[0].receive_message(None, ("request", "topology", rid2))
            network2.run(max_rounds=5000)
            assert nodes2[0].results[rid2] == true_topology(children)

# The examples of the problem statement, on the 8-machine tree.
EXAMPLE = {"A": ["B", "C", "D"], "B": ["E", "F"], "C": [], "D": ["G"], "E": [], "F": [], "G": ["H"], "H": []}
EXAMPLE_TOPOLOGY = "A(B(E,F),C,D(G(H)))"


def build_example(network, cls):
    parent = {c: p for p, kids in EXAMPLE.items() for c in kids}
    return {x: cls(x, parent.get(x), EXAMPLE[x], network) for x in EXAMPLE}["A"]


for seed in range(20):
    network = Network(seed=seed)
    root = build_example(network, CountingNode)
    root.receive_message(None, ("request", "count"))
    assert network.run() == 6 and root.result == 8   # depth 3 -> 2 * 3 rounds
    network = Network(seed=seed)
    root = build_example(network, TopologyNode)
    root.receive_message(None, ("request", "topology"))
    network.run()
    assert root.result == EXAMPLE_TOPOLOGY

# children_ids in any order, over a lossy network too: the output order is by id alone
for seed in range(20):
    network = UnreliableNetwork(drop_prob=0.2, duplicate_prob=0.2, seed=seed)
    root = build_example(network, RobustNode)
    root.children_ids.reverse()
    root.receive_message(None, ("request", "topology", "q"))
    network.run()
    assert root.results["q"] == EXAMPLE_TOPOLOGY

# the format of the statement: 1(2(4,5),3(6)); ids compare as strings, so "10" sorts before "9"
network = Network(seed=3)
nodes = build_nodes({1: [3, 2], 2: [5, 4], 3: [6], 4: [], 5: [], 6: []}, network, QueryNode)
nodes[1].receive_message(None, ("request", "topology"))
network.run()
assert nodes[1].result == "1(2(4,5),3(6))"
network = Network(seed=4)
nodes = build_nodes({0: [9, 10], 9: [], 10: []}, network, QueryNode)
nodes[0].receive_message(None, ("request", "topology"))
network.run()
assert nodes[0].result == "0(10,9)"


def early_stops(drop, dup, seeds, timeout=RobustNode.TIMEOUT, **run_kwargs):
    """Number of seeded count queries on the example tree for which run() returns before the root has a
    result. A wrong result fails the assert instead."""
    node_class = type("RobustNodeWithTimeout", (RobustNode,), {"TIMEOUT": timeout})
    missing = 0
    for seed in seeds:
        network = UnreliableNetwork(drop_prob=drop, duplicate_prob=dup, seed=seed)
        root = build_example(network, node_class)
        root.receive_message(None, ("request", "count", "q1"))
        network.run(**run_kwargs)
        assert root.results.get("q1", 8) == 8
        missing += "q1" not in root.results
    return missing


assert early_stops(0.2, 0.2, range(1000)) == 0   # the Part 3 example
assert early_stops(0.5, 0.5, range(10_000)) == 6   # 30 silent rounds in a row do happen at 0.5
assert early_stops(0.5, 0.5, range(10_000), idle_rounds_to_stop=100) == 0
assert early_stops(0.2, 0.2, range(2000), timeout=10) == 6   # a retry interval too close to 30

big_tree = random_tree(_random.Random(2), 300)   # heavy loss on a large tree, with a stop rule to match
for seed in range(5):
    network = UnreliableNetwork(drop_prob=0.5, duplicate_prob=0.5, seed=seed)
    nodes = build_nodes(big_tree, network, RobustNode)
    nodes[0].receive_message(None, ("request", "topology", "big"))
    network.run(idle_rounds_to_stop=200)
    assert nodes[0].results["big"] == true_topology(big_tree)

for seed in range(50):   # two queries in flight at once
    network = UnreliableNetwork(drop_prob=0.3, duplicate_prob=0.3, seed=seed)
    root = build_example(network, RobustNode)
    root.receive_message(None, ("request", "count", "c"))
    root.receive_message(None, ("request", "topology", "t"))
    network.run()
    assert root.results == {"c": 8, "t": EXAMPLE_TOPOLOGY}


class ManualNetwork(Network):
    """Delivers nothing on its own: the test picks which queued message arrives, or loses it."""

    def take(self, to_id):
        index = next(i for i, m in enumerate(self._queue) if m[0] == to_id)
        return self._queue.pop(index)

    def deliver(self, to_id, copies=1):
        to_id, from_id, message = self.take(to_id)
        for _ in range(copies):
            self.nodes[to_id].receive_message(from_id, message)


# The four rules of Part 3, one at a time, on the tree 0 -> 1 -> {2, 3}.
network = ManualNetwork()
nodes = build_nodes({0: [1], 1: [2, 3], 2: [], 3: []}, network, RobustNode)
REQUEST = ("request", "count", "r1")
nodes[0].receive_message(None, REQUEST)
nodes[0].receive_message(None, REQUEST)   # repeated start while in progress
assert network._queue == [("1", "0", REQUEST)]
network.deliver("1", copies=2)   # duplicated request at node 1: one broadcast
assert sorted(network._queue) == [("2", "1", REQUEST), ("3", "1", REQUEST)]
network.deliver("2", copies=2)   # leaf 2 answers, then replays its cached answer
assert network._queue.count(("1", "2", ("response", "r1", 1))) == 2
network.deliver("1"), network.deliver("1")   # both copies reach node 1: counted once
assert nodes[1]._state["r1"]["answers"] == {"2": 1} and nodes[1]._state["r1"]["pending"] == {"3"}
network.take("3")   # the request to leaf 3 is lost ...
for _ in range(RobustNode.TIMEOUT):
    nodes[1].on_tick()
assert network._queue == [("3", "1", REQUEST)]   # ... and resent to leaf 3 alone
network.deliver("3"), network.deliver("1")
assert network.take("0") == ("0", "1", ("response", "r1", 3))   # node 1 is done; its response is lost
for _ in range(RobustNode.TIMEOUT):
    nodes[0].on_tick()
network.deliver("1")   # the root's retry reaches a finished node 1,
assert network._queue == [("0", "1", ("response", "r1", 3))]   # which replays without asking 2 and 3 again
network.deliver("0", copies=2)   # a late second copy changes nothing
nodes[0].receive_message("1", ("response", "r1", 99))
assert nodes[0].results == {"r1": 4}
for _ in range(50):
    for node in nodes.values():
        node.on_tick()
assert network._queue == []   # nobody retries once everything is done


class CountingNetwork(UnreliableNetwork):
    sent = 0

    def send_async_message(self, from_id, to_id, message):
        self.sent += 1
        super().send_async_message(from_id, to_id, message)


network = CountingNetwork()   # no loss, no duplication
nodes = build_nodes(chain_tree(101), network, RobustNode)
nodes[0].receive_message(None, ("request", "count", "deep"))
network.run()
assert nodes[0].results["deep"] == 101
assert network.sent == 3586   # 200 would do: the rest are premature retries


class NaiveCountNode(Node):
    """None of RobustNode's bookkeeping: every request is forwarded again and every response is added
    to a running total, with no memory of which child has already answered."""

    def __init__(self, node_id, parent_id, children_ids, network):
        super().__init__(node_id, parent_id, children_ids, network)
        self.result = None
        self._total = 1
        self._remaining = len(children_ids)

    def receive_message(self, from_id, message):
        if message == "request":
            if not self.children_ids:
                self.send(self.parent_id, "response:1")
            else:
                for child in self.children_ids:
                    self.send(child, "request")
        else:
            self._total += int(message.split(":")[1])
            self._remaining -= 1
            if self._remaining <= 0:
                if self.parent_id is None:
                    self.result = self._total
                else:
                    self.send(self.parent_id, f"response:{self._total}")


naive_children = {0: [1, 2, 3], 1: [], 2: [4], 3: [], 4: []}   # 5 machines
network = UnreliableNetwork(drop_prob=0.0, duplicate_prob=0.1, seed=0)
nodes = build_nodes(naive_children, network, NaiveCountNode)
nodes[0].receive_message(None, "request")
network.run()
assert true_count(naive_children) == 5
# In this seeded run a single message is duplicated, the request 2 -> 4. Leaf 4 answers twice; node 2 adds
# both and reports twice (2, then 3); the root adds both reports: 1 + 1 + 1 + 2 + 3.
assert nodes[0].result == 8
```

</details>

</details>
