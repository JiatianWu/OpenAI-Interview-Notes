# 集群节点计数与拓扑（树上消息传递）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE | tree, message-passing, distributed-systems, idempotency | 3 个部分 |
<!-- meta:end -->

## 题目

一个集群的机器组成一棵有根树。每台机器只能给自己的*父节点*（parent）或某个*子节点*（child）发消息，机器之间没有别的通信渠道，特别是两个兄弟节点之间不能直接通信。通信是异步的：发送消息只是把它放进队列，接收方的 `receive_message` 会在之后某个无法预知的时刻才运行。本题在下面这个模拟网络上进行，代码完整给出，后面每个 Part 都会用到。

- `run(max_rounds)` 按轮投递消息。每一轮取出队列里当前的全部消息，用网络自己的随机数生成器打乱，再按打乱后的顺序逐条调用目标机器的 `receive_message`，所以投递顺序和发送顺序无关。投递期间，处理函数 `receive_message` 自己也可以调用 `send_async_message`；这些新消息排进下一轮，不会加入正在投递的这一轮，所以消息不可能在发送之前就被处理。队列为空时 `run()` 停止；为了防止某个处理函数无休止地发消息，`run()` 最多运行 `max_rounds` 轮。
- `Node(node_id, parent_id, children_ids, network)` 是给定的骨架，每个 Part 都写它的子类。`node_id` 是这台机器的 id，`parent_id` 是父节点的 id（只有根节点的是 `None`），`children_ids` 是各个子节点的 id，`network` 是发消息用的 `Network` 实例。
- `on_tick()` 只在 Part 3 用到：`UnreliableNetwork.run()` 每轮调用它一次。在那之前用不到它，上面的基础 `Network` 也从不调用它。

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

`message` 可以是你选的任意 Python 对象，比如字符串、元组或小 dict。这个模拟环境从不检查、也不序列化消息，所以消息的格式完全由你决定。发起查询的一方直接在根节点上调用 `receive_message(None, ...)`，就好像这是一条“从集群外部”发来的消息。只有这一次调用的 `from_id` 是 `None`；其他机器发来的消息，`from_id` 永远不是 `None`。

下面例子里用到的树有 8 台机器：

```text
        A
     /  |  \
    B   C   D
   / \      |
  E   F     G
            |
            H
```

### Part 1 —— 统计集群机器数

写一个 `Node` 的子类，实现 `receive_message`：`Network.run()` 返回之后，根节点自己的 `result` 属性保存着集群里的机器总数，包括根节点本身。

- 计数从根节点收到最初的 `receive_message(None, ...)` 调用时开始。
- 没有子节点的机器立即响应，不联系任何机器。
- 有子节点的机器把请求转发给所有子节点，等它们全部响应之后，加上自己的 1，再把总数汇报给自己的父节点。如果这台机器就是根节点，就把总数存进 `result`，不发给任何机器。
- 子节点可能以任意顺序响应，代码不能假设某种特定顺序。
- 如果根节点自己没有子节点，计数结果就是 1。

```py
class CountingNode(Node):
    def receive_message(self, from_id: str | None, message) -> None:
        """After Network.run() returns, self.result on the ROOT holds the number of machines in
        the whole cluster."""
```

以上面这棵树为例：`A` 把请求转发给 `B`、`C`、`D`。`C` 是叶子，立刻发回 `1`。`B` 把请求转发给叶子 `E` 和 `F`，等两者都响应之后（不论谁先到），向 `A` 汇报 `1 + 1 + 1 = 3`。`D` 把请求转发给 `G`，`G` 再转发给 `H`；`H` 发回 `1`，`G` 汇报 `1 + 1 = 2`，`D` 汇报 `1 + 2 = 3`。`A` 收齐 `B`、`C`、`D` 的响应之后（不论先后），算出 `1 + 3 + 1 + 3 = 8`，这就是 `A.result`。

### Part 2 —— 汇总拓扑结构

沿用 Part 1 的“向下请求、向上汇聚”流程，但这次收集的不是机器数，而是整棵树的形状，结果写成*拓扑字符串*（topology string）。机器 id 是字符串，不含 `(`、`)` 和 `,` 这三个字符。以机器 `x` 为根的子树，拓扑字符串这样构成：

- `x` 没有子节点时，就是 `x` 本身；
- 否则依次是 `x`、`(`、以各个子节点为根的子树的拓扑字符串（用 `,` 分隔，不加空格）、`)`；
- 子节点按 id 从小到大排列（id 按字符串比较），与它们在 `children_ids` 里的顺序无关，也与响应到达的先后无关。

例如，机器 `1` 有子节点 `2` 和 `3`，`2` 有子节点 `4` 和 `5`，`3` 只有一个子节点 `6`，那么这棵子树的拓扑字符串就是 `1(2(4,5),3(6))`。`Network.run()` 返回之后，根节点的 `result` 属性必须保存整个集群的拓扑字符串。

```py
class TopologyNode(Node):
    def receive_message(self, from_id: str | None, message) -> None:
        """After Network.run() returns, self.result on the ROOT holds the topology string of the
        whole cluster, children in increasing order of id."""
```

在上面这棵树上，结果是 `"A(B(E,F),C,D(G(H)))"`。

### Part 3 —— 消息重复与丢失

现在请求和响应都可能被投递多次，也可能根本没有送达。`Network` 增加了两个彼此独立、对每条消息分别生效的概率，以及一个逻辑时钟，完整代码见下。

- `send_async_message(from_id, to_id, message)` 以概率 `drop_prob` 丢弃消息：丢弃的消息不进队列，永远不会投递。没被丢弃的消息，再以概率 `duplicate_prob` 复制一份：队列里多出一份互不相干的副本，这一次发送就会让 `receive_message` 运行两次。
- `run(max_rounds, idle_rounds_to_stop)` 每轮结束后对每个已注册的节点调用一次 `on_tick()`，队列恰好为空的轮也照样调用。这是模型里唯一的时间概念，节点靠它发现某个子节点沉默太久，并向它重发。队列连续 `idle_rounds_to_stop` 轮为空，或者已经运行满 `max_rounds` 轮，`run()` 就停止，以先满足的条件为准。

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

`run()` 无法判断一次查询是否已经完成，只能把队列连续 `idle_rounds_to_stop` 轮为空当作结束。被丢弃的消息不会在队列里留下任何东西，所以还在等响应的机器必须在远少于这么多个 tick 的时间内重发，否则 `run()` 会在结果产生之前就返回。

重新实现 Part 1 和 Part 2，让它们在 `UnreliableNetwork` 上运行时最终结果仍然正确。现在每次查询都带一个 `request_id`，它只属于这一次调用，由发起查询的一方选定，也就是在根节点上调用 `receive_message(None, ...)` 的调用方。

- 机器收到请求时，如果这个 `request_id` 已经处理完，必须重发为它缓存的答案，而不是重新计算。
- 机器收到请求时，如果这个 `request_id` 还在处理中，必须忽略这个重复请求，而不是再开始一次汇聚。
- 同一个子节点的答案不能计入两次：对同一个 `request_id`，同一个子节点发来的两条响应不能都并入总数。
- 对某个 `request_id`，如果机器在若干个 tick 内都没有收到某个子节点的响应，就必须只向这个子节点重发请求，而不是再向所有子节点重发。

某个 `request_id` 的查询完成后，结果存进根节点的 `self.results[request_id]`。`on_tick()` 由 `UnreliableNetwork.run()` 每轮调用一次：某个子节点对某个 `request_id` 太久没有响应时，就在这里向它重发请求。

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

以上面这棵树为例，取 `drop_prob = duplicate_prob = 0.2`，先发起查询（例如调用 `root.receive_message(None, ("request", "count", "q1"))`），再运行 `network.run()`。网络的随机种子取 0 到 999 中的任何一个，`root.results["q1"]` 都必须等于 `8`，和 Part 1 的结果一样。

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前先和面试官确认两件事。第一，同一台机器是否需要同时处理两个不同的查询；下面假设需要，因为支持它没有额外成本。第二，每个请求的状态能否永久保留；下面假设可以，因为这是逻辑练习，不是长期运行的服务。

### Part 1

Part 1 和 Part 2 的流程相同：向下广播请求，再向上汇聚答案，只有合并规则不同。所以这个流程只写一次，以 `query_type` 为键，每种查询配一对函数：`leaf_value(node)` 给出没有子节点的机器贡献的值；`combine(node, child_values)` 给出有子节点的机器在所有子节点都响应之后算出的值，`child_values` 按子节点 id 从小到大排列。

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

这里记下每个答案来自哪个子节点，而不是只往累计总数上加。在可靠网络上计数，这两种做法没有区别；但 Part 2 要靠它把答案按 id 从小到大排好，Part 3 要靠它认出重复的答案。

### Part 2

拓扑查询只需要换一对函数：叶子贡献它自己的 id；合并时把子节点的拓扑字符串用逗号连起来，外面再包上节点 id。上面的 `child_values` 已经按 id 从小到大排好了。

```python
QUERIES["topology"] = (
    lambda node: node.node_id,
    lambda node, child_topologies: f"{node.node_id}({','.join(child_topologies)})",
)
TopologyNode = QueryNode      # Part 2: the same class, started with ("request", "topology")
```

### Part 3

每个 `request_id` 各保存三份状态：

- 汇聚是否已经 `done`，以及算出的 `value`；
- 还没响应的子节点集合 `pending`，以及目前收到的答案，答案和 `QueryNode` 里一样按子节点 id 存放；
- 每个还没响应的子节点，上一次向它发请求时的 tick。

`RobustNode` 和 Part 1、2 一样，从 `QUERIES` 里查 `leaf_value` 和 `combine` 这两个函数，变的只是包在它们外面的状态机。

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
        state = self._state[request_id]
        state["done"], state["value"] = True, value
        self._reply(request_id)

    def _reply(self, request_id):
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

重放的消息不会改变已经记录的内容。重复的请求永远不会引发第二次广播：汇聚还在进行时，它被忽略；汇聚 `done` 之后，直接用缓存作答。接受一条响应时，发送它的子节点就从 `pending` 里移除，所以这个子节点之后发来的每一份副本都会被丢弃，不管是网络造成的重复，还是重试引出的重放。这样，每个子节点恰好进入 `combine` 一次。超时只向仍在 `pending` 里的子节点重发。如果丢失的是某台机器自己发出的响应，重试到达时这台机器已经 `done`，它直接重放 `state["value"]`，不再询问自己的子节点。因此，一次运行最终只可能得到可靠网络上会得到的那个值。

查询能以很高的概率终止，但不能保证一定终止。只要根节点还没完成，就一定有某台机器还有未响应的子节点，它每隔 `TIMEOUT` 个 tick 重发一次；所以如果网络一直运行下去，查询以概率 1 完成。但 `run()` 在连续 `idle_rounds_to_stop = 30` 轮没有消息之后就会放弃，而要出现这种情况，至少要连续丢失十次重发，概率在 `drop_prob ** 10` 这个量级：0.2 时可以忽略（约 $10^{-7}$），0.5 时就不能忽略了（约 $10^{-3}$）。在那棵 8 台机器的树上取 `drop_prob = duplicate_prob = 0.5`，10000 个种子里有 6 个在返回时 `results` 里还没有结果（但从来不会有错误的结果）；改用 `idle_rounds_to_stop=100` 后，它们全部能完成。

### 追问

- 宕机的机器和只是变慢或丢消息的机器不同：无论父节点重试多少次，它都不会响应。要区分这两种情况，需要另一套机制，比如心跳或租约，这超出了本题范围。
- 在深度为 $d$ 的树上，没有故障时一次查询需要 $2d$ 轮；最慢路径上每丢一条消息，最多再多花 `TIMEOUT` 轮。固定的 `TIMEOUT = 3` 比深子树的往返时间短，所以父节点也会向只是还在计算的子节点重发请求（这些请求会被忽略，无害但浪费）：一条深度 100 的链在完全不丢消息时会发出 3586 条消息，而 200 条就够了。
- 同时进行两个查询，现有代码不用修改就能支持，因为 `_state` 和 `results` 都以 `request_id` 为键；调用方只需要选两个不同的 id。如果状态由所有查询共用，就会出问题：例如整台机器共用一个 `visited` 标志，第二个查询的请求就会被当成重复请求丢掉。
- 用真正的线程并发处理请求：如果一台机器的 `receive_message` 和 `on_tick` 可能同时在多个线程上运行，“先检查、后操作”的步骤就会出现竞态。同一个请求的两份副本可能都发现没有状态，于是各广播一次；同一个子节点的两条响应也可能都通过 `pending` 检查，于是都被计入。给每台机器的 `_state` 配一把锁，处理一条消息的全过程都持有它。`send` 只是入队，所以持锁发送不会死锁，前提是网络的队列本身是线程安全的（例如 `queue.Queue`）。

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
