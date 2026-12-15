# 通用编程题破题心法

这份笔记扫了 `coding/` 下 49 道通用编程题（不含机器学习和数学题）的题面和参考解答，总结这类题的套路：题目长什么样、该怎么拆、每个 Part 升级时该换哪一块、哪些坑反复出现。机器学习和概率题见 [ML 编程题破题心法](PLAYBOOK-ML.zh.md)，具体的设计模式和代码摘录见 [跨题目的设计模式](PATTERNS.zh.md)，每道题的复习优先级见 [题目优先级清单](PRIORITY.zh.md)。

- [一页纸版本](#一页纸版本)
- [1. 先认清这类题](#1-先认清这类题)
- [2. 破题六步](#2-破题六步)
- [3. 动手前先问的三类问题](#3-动手前先问的三类问题)
- [4. 题型地图](#4-题型地图)
- [5. 复杂度升级配方](#5-复杂度升级配方)
- [6. 反复出现的坑](#6-反复出现的坑)
- [7. 常用积木](#7-常用积木)
- [8. 追问的五个方向](#8-追问的五个方向)
- [9. 按题型刷题的路线](#9-按题型刷题的路线)

## 一页纸版本

1. **先问清楚三件事再动手**：边界（含不含端点）、平局与顺序（同时发生怎么办）、错误语义（非法输入怎么报、失败后状态变不变）。
2. **Part 1 只写最直接的正确版本**；每个新 Part 先问“哪个约束变了”，只换掉被它卡住的那一块。
3. **写有状态的方法，固定顺序：校验 → 读旧值 → 修改 → 记录**。抛异常或什么都没改的调用，不留任何痕迹。
4. **复杂度卡住时，从五个方向找出路**：存变更而不是存状态、写入时顺手建索引、增量维护结果、惰性清理过期数据、维护有序结构。
5. **交付前三件事**：输出排好序、端点值专门测一次、用暴力解在小规模随机输入上对拍。

## 1. 先认清这类题

对这 49 道题的统计：

- 42 道是常规编程题，4 道是在线测评（OA），2 道找 bug，1 道重构。
- 36 道（约四分之三）要你写一个**有状态的类**：一组方法共享内部状态，而不是写一个函数。
- 平均 3.5 个 Part，多数是 2 到 5 个。每个 Part 在同一个类上加一条新规则或新约束，比如支持撤销、乱序到达、更严格的复杂度、并发。
- 有 3 道题的某个 Part 只口头讨论、不写代码：线程安全、扩容，以及 shell 里的 `cd` 是怎么实现的。

所以难点通常不在算法本身，而在这四件事：

1. **把模糊的规则翻译成精确的代码**：边界、平局、错误处理，以及同一时刻几条规则谁先谁后。
2. **在已有代码上渐进演进**：后面的 Part 不推倒重来，只换掉被新约束卡住的那一块。
3. **知道每一步的复杂度瓶颈在哪**，以及对应的标准升级手法。
4. **工程素养**：测试、并发、持久化，常常出现在最后一个 Part 或追问里。

“题量大”的感觉，很大程度上来自题面细节多。拆开看，绝大多数题都由第 4 节的十来种题型、第 5 节的几种升级配方和第 7 节的一组常用写法组合而成。按题型刷，比按题号刷效率高得多。

## 2. 破题六步

1. **读题，圈出四样东西**：状态（要记住什么）、操作（改状态的方法）、查询（读状态的方法）、约束（复杂度、内存、错误语义）。把题目里的例子手算一遍，算到和给出的答案一致为止。
2. **问清楚规则**（见第 3 节）：只问会改变代码的问题，每个问题都带上你的默认假设。
3. **用一句话说清楚状态设计**：主数据是什么，派生数据（索引、计数、缓存）是什么，谁负责保持它们一致。Part 1 写最直接的正确版本，不要为后面的 Part 预埋抽象。
4. **写代码时固定顺序**：校验 → 读旧值 → 修改 → 记录。每条规则对应一小段代码或一个小函数，后面的 Part 改起来才方便。
5. **每个新 Part，先说瓶颈再改代码**：是要更快、要撤销、要处理乱序，还是要并发？对照第 5 节找到要换的那一块，原地修改，并把理由说出来。
6. **分三层测试**：先跑题目给的例子；再过一遍边界清单（空、一个元素、重复、恰好在端点、非法输入、平局）；时间允许就写一个暴力版，在小规模随机输入上和你的实现对拍。

## 3. 动手前先问的三类问题

49 道题里有 48 道的参考解答，开头都是“动手前值得先确认……”。这些问题高度集中在三类：

| 类别 | 典型问题 | 题目里的例子 |
| --- | --- | --- |
| 边界 | 区间含不含端点？“恰好过去一个窗口”还算不算？下标从 0 还是 1 开始？ | 15 分钟窗口是 `[T - 14, T]` 还是 `[T - 15, T]`（滑动窗口事件聚合）；恰好 `window` 秒前的请求还算不算（全局与单用户限流器）；时间范围含不含结束点（日志流查询） |
| 平局与顺序 | 同一时刻的事件按什么顺序处理？排序打平时选谁？同一步里几条规则谁先？ | 同一时刻的 `react` 和 `end_chat` 谁先生效（滑动窗口事件聚合）；最佳适配遇到大小相同的块选最低地址（内存分配器）；同一天里先恢复还是先传染（感染扩散） |
| 错误语义 | 非法输入抛异常，还是返回 `None` / `False`？失败后状态变不变？什么都没改的调用算不算一次操作？ | 查询时用户在那个快照上还没注册，抛异常还是回答“没有这条边”（关注图）；非法走子返回 `False` 且不改棋盘（国际象棋走子校验）；用相同矩形替换算不算一步撤销（矩形覆盖计数） |

另外三个经常值得问的问题：

- **读写比例**：决定是预先算好还是查询时现算，见矩形覆盖计数。
- **数据规模**：`capacity` 到 `10^9` 时不能按字节开数组，见内存分配器。
- **能不能用第三方库**：比如 `sortedcontainers`，不能用就用 `bisect` 加普通列表，并说明代价。

问的时候带上默认假设，例如："I'll assume an event exactly `window` seconds old still counts — is that right?"。面试官说“你来定”时，就按假设写，并在代码注释里写明。

## 4. 题型地图

| 题型 | 代表题 | 核心状态与数据结构 | 典型升级 | 最容易错的地方 |
| --- | --- | --- | --- | --- |
| 带版本或时间的状态 | [关注图](re/p0-re-social-network/README.zh.md)、[带快照的集合](p4-versioned-snapshot-set/README.zh.md)、[按时间点查询的 KV 存储](p4-time-based-kv-store/README.zh.md)、[日志流查询](p3-log-stream-queries/README.zh.md) | 每个 key 一条只追加的历史，查询时二分 | 快照不准复制；查询不准扫全表；记录迟到 | `bisect_left` 和 `bisect_right` 选错；把还没拍的当前版本当成快照 |
| 滑动窗口与限流 | [滑动窗口事件聚合](p2-event-window-aggregation/README.zh.md)、[通知发送限流器](p2-notification-send-limiter/README.zh.md)、[全局与单用户限流器](p3-global-and-user-rate-limiter/README.zh.md)、[限流器找 bug](p4-rate-limiter-debug/README.zh.md) | 每个 key 一个时间戳队列，访问时从左边淘汰 | 多条限制同时生效；乱序到达；并发 | 窗口端点；被拒绝的请求也被记录；先记录后检查；计数为 0 不删 key 导致内存泄漏 |
| 撤销与历史 | [矩形覆盖计数](re/p1-re-rectangle-coverage-counts/README.zh.md)、[带撤销的矩形画板](p3-rectangle-board/README.zh.md)、[文本编辑器](re/p2-re-text-editor/README.zh.md) | 历史栈 + 统一修改入口 | 撤销；批量操作算一步；重做 | 撤销本身被记成新修改；没有变化的调用占用撤销步数 |
| 任务队列、调度与状态机 | [容错工作队列](p1-fault-tolerant-work-queue/README.zh.md)、[agent 工具调用的并发调度器](re/p3-re-agent-tool-scheduler/README.zh.md)、[任务调度器找 bug](p4-job-scheduler-debug/README.zh.md)、[电梯调度](p2-elevator-scheduling/README.zh.md)、[值班告警路由](p3-on-call-routing/README.zh.md) | 显式的状态字段 + 按 `(时间, 序号)` 排序的堆 | 超时；重试上限；任务依赖；抢占；并发上限 | 堆里的过期条目；重试次数差一；同一时刻的先后 |
| 网格与规则模拟 | [感染扩散](re/p0-re-infection-spread/README.zh.md)、[三张牌扑克](p1-poker-hands/README.zh.md)、[五张牌扑克](p2-five-card-poker/README.zh.md)、[怪兽对战](p2-monster-battle/README.zh.md)、[国际象棋走子校验](p2-chess-move-validation/README.zh.md) | 当前状态 + 每一步的规则函数 | 不断加新规则：免疫、死亡、同花、属性克制、王车易位 | 一步之内边读边写；规则的先后；平局 |
| 图、依赖与拓扑 | [集群节点计数与拓扑](p1-cluster-count-topology/README.zh.md)、[电子表格依赖](p4-spreadsheet-dependencies/README.zh.md)、[朋友圈](p2-friend-circles/README.zh.md)、[外星词典](p4-alien-dictionary/README.zh.md)、[版本依赖](re/p2-re-version-dependency/README.zh.md) | 邻接表、入度表、并查集 | 检测环；增量更新；关系可以删除；消息丢失和重复 | 递归太深；入栈时没标记；重复的边算了两次 |
| 解析、格式与迭代器 | [IPv4 / CIDR 迭代器](p2-ipv4-cidr-iterator/README.zh.md)、[cd 命令](p4-cd-command/README.zh.md)、[可恢复迭代器](p3-resumable-iterator/README.zh.md)、[机器消息路由](p4-machine-message-router/README.zh.md)、[玩具语言的类型推断](re/p2-re-type-inference/README.zh.md) | 先转成规范的内部表示：整数、token 栈、元组 | 反向、步长、批量读取、IPv6；符号链接；任意嵌套深度 | 正则没有锚定首尾；版本号按字符串比较；空字符串的边界 |
| 存储与索引 | [可持久化 KV 存储](p1-durable-kv-store/README.zh.md)、[类 SQL 的内存数据库](p4-in-memory-database/README.zh.md)、[内存分配器](re/p1-re-memory-allocator/README.zh.md)、[带检查点的链表](p4-checkpointed-linked-list/README.zh.md)、[跳表](p4-skip-list/README.zh.md) | 主数据 + 按查询方式建的索引；追加日志 | 文件大小上限与中断的写入；建索引；最佳适配；崩溃恢复 | 先改内存后写日志；校验和没覆盖长度字段；索引和主数据不同步 |
| 并发 | [ModalLock 与 FairModalLock](p3-modal-lock/README.zh.md)，以及上面各题的并发 Part | 锁、条件变量、`Future` | 公平性；全局并发上限 | 等待条件时用 `if` 而不是 `while`；持锁时调用回调；在锁外读时钟 |
| 交互式搜索 | [反馈延迟一轮的二分查找](re/p3-re-guess-number-delayed/README.zh.md)、[预算有限的隐藏状态搜索](p3-budgeted-hidden-state-search/README.zh.md) | 候选区间或候选集合，加上还没回来的请求 | 一次发多个请求；多局并行；超时与迟到的回复 | 迟到的回复把已经缩小的区间又放大 |
| 在线测评（OA） | [OA](p2-new-grad-online-assessment/README.zh.md)、[OA 2](p3-new-grad-online-assessment-2/README.zh.md)、[OA 3](p3-new-grad-online-assessment-3/README.zh.md)、[OA 4](p2-online-assessment-4/README.zh.md) | BFS、动态规划、双指针、前缀和、字符串解析 | 每题独立，没有演进 | 递归太深；负下标；打平时按字典序 |

## 5. 复杂度升级配方

后面的 Part 最常见的要求是“更快”或“更省”。下面这些升级手法覆盖了绝大多数情况：

| 慢的写法 | 题目给的信号 | 换成什么 | 代表题 |
| --- | --- | --- | --- |
| 每次快照复制全部状态 | 快照必须 `O(1)`，不准复制 | 存变更而不是存状态：全局版本号 + 每个 key 的只追加历史 + 二分 | 关注图、带快照的集合 |
| 查询时扫描全部数据 | 不准扫描所有用户、边或行 | 写入时顺手维护索引：反向邻接表、倒排表、有序列表 | 关注图 Part 2、类 SQL 的内存数据库 Part 4、矩形覆盖计数 Part 5 |
| 每次查询都重新计算 | 查询远多于写入 | 写入时增量维护结果（计数加减 `delta`），查询 `O(1)` | 矩形覆盖计数、滑动窗口事件聚合 |
| 每次查询都从头重放 | 查询很多，而且时间大多递增 | 游标 + 缓存，只重放新增的事件；迟到的事件让游标失效 | GPU 额度账本 Part 3 |
| 用定时器或全表扫描清理过期数据 | 过期可能发生在任意时刻 | 惰性清理：每个公开方法开头先淘汰；堆里的过期条目等弹出时再丢弃 | 容错工作队列、滑动窗口事件聚合 |
| 每次查询都排序 | 记录乱序到达 | 一直维护有序：`bisect.insort`、`SortedList`、堆 | GPU 额度账本、日志流查询 |
| 线性查找最合适的元素 | 要找“不小于 x 的最小值”或左右邻居 | 有序索引 + 二分；需要两种查询顺序就维护两个索引 | 内存分配器、值班告警路由 |
| 按单位逐个模拟 | 值域很大，比如 `10^9` | 只存区间或事件，直接跳到下一个事件 | 内存分配器、电梯调度的追问、感染扩散的稀疏版 |
| 在链表上线性定位 | 按下标访问要快 | 检查点或分块，每块大约 `√n` 个元素 | 带检查点的链表、跳表 |
| 递归遍历 | 链很长：朋友圈里 2000 人的链、OA 4 里 `10^5` 个齿轮 | 显式的栈或队列 | 朋友圈、OA 4 |

升级时按“先说瓶颈，再说新结构，最后说代价”的顺序讲，例如："Copying the graph makes each snapshot `O(n + m)`. Since only a few edges change between snapshots, I'll store the changes with a version number instead; `is_following` becomes `O(log h)`."

## 6. 反复出现的坑

参考解答在容易写错的代码旁边都加了 `warning:` 注释。把 49 道题里去重后的 385 条注释按关键词粗分（数字只是大致的），最常见的是这几类：

| 坑 | 条数（涉及题数） | 典型例子 | 怎么防 |
| --- | --- | --- | --- |
| 同一步里几条规则的先后 | 49（31 道，见表下说明） | 先扣伤害再判断存活（怪兽对战）；先下客再算剩余容量（电梯调度）；本轮新感染的格子下一轮才开始传染（感染扩散） | 一步拆成“先算出全部变化，再一起应用”；严格按题目给的顺序逐条写 |
| 平局与顺序，结果不确定 | 46（24 道） | 集合和字典的遍历顺序不可靠，输出前要排序；同一时刻的事件按调用顺序处理；`max` 打平时返回第一个 | 输出一律排序；排序键写成元组，例如 `(-score, name)`；堆里放 `(key, seq, item)` |
| Python 语言细节 | 28（19 道） | 负下标会从末尾读；`bool` 是 `int` 的子类；`[[0] * n] * m` 每行是同一个列表；`re.match` 配 `$` 仍接受末尾的换行；递归深度；`0` 和空容器都是假值 | 下标先检查范围；判断“没有”用 `is None`；正则用 `fullmatch` 或 `\A...\Z` |
| 区间端点与差一 | 26（18 道） | `<` 还是 `<=`；窗口含不含端点；“最多 3 次”是允许 3 次预约还是 3 次重试 | 先问清楚，在比较处写注释；用恰好在端点上的值专门测一次 |
| 先校验，再修改 | 20（15 道） | 非法的替换不能先把旧矩形拿掉；任何一条限制拒绝，就什么都不记录；被拒绝的请求不占名额 | 所有校验都放在第一处修改之前 |
| 并发与回调 | 20（8 道） | 检查和记录在同一把锁里完成；时钟在锁里读；条件变量用 `while` 循环加 `notify_all`；不在持锁时调用回调 | 锁住整个“读、判断、写”，而不是单个字典操作 |
| 没有变化的调用与重复 | 17（10 道） | 重复关注、取关不存在的边是空操作；重复到达的回复只处理一次；空的批量操作不算一次操作 | 修改之前先判断“到底有没有变化” |
| 过期条目与惰性清理 | 17（7 道） | 堆里弹出的条目要核对是否已经过期；计数降到 0 要删掉 key，否则内存一直涨 | 条目里带上版本号或 token，弹出时比较 |
| 别名与拷贝 | 14（11 道） | 快照存的是活对象的引用；把内部列表直接返回给调用方；改了调用方传进来的对象 | 存储和返回时复制；不修改输入 |

说明：第一行来自其他几类都没有覆盖到的那部分注释，单独统计。

## 7. 常用积木

下面这些写法在多道题里反复出现，值得练到不用想就能写出来。代码是示意写法，变量名和比较符号要按具体题意调整。

**在有序历史里找“最后一条不晚于 t 的记录”**（关注图、按时间点查询的 KV 存储、带快照的集合）：

```py
i = bisect.bisect_right(times, t)         # 第一个大于 t 的位置
value = values[i - 1] if i > 0 else None  # 时间恰好等于 t 的记录也算
```

**堆加序号：打平时按到达顺序；过期条目弹出时再丢弃**（容错工作队列、任务调度器找 bug、agent 工具调用的并发调度器）：

```py
heapq.heappush(heap, (deadline, seq, task_id, token))  # seq 唯一，比较到 seq 就能分出先后
while heap and heap[0][0] < now:
    _, _, task_id, token = heapq.heappop(heap)
    if tasks[task_id].token != token:
        continue                                       # 过期条目：这个任务早就换了新的预约
    ...
```

**每个 key 一个滑动窗口**（通知发送限流器、全局与单用户限流器、限流器找 bug）：

```py
times = self._windows.get(key)                 # 用 get：被拒绝的 key 不留下空条目
while times and now - times[0] > window:       # 恰好 window 秒前的还算不算，决定这里用 > 还是 >=
    times.popleft()
if times is not None and not times:
    del self._windows[key]                     # 空了就删，否则内存随 key 的数量一直涨
```

**多关键字排序，把复杂对象映射成可比较的元组**（三张牌扑克、五张牌扑克、日志流查询、关注图、版本依赖）：

```py
ranked = sorted(scores, key=lambda c: (-scores[c], c))   # 分数降序，平局按 id 升序
hand_key = (type_priority, tie_break)                    # 一手牌：先比牌型，再比同牌型内的大小
version_key = tuple(int(x) for x in version.split("."))  # 版本号按数字比，"1.10.0" 才大于 "1.9.0"
```

**一步模拟：先算出全部变化，再一起应用**（感染扩散、OA 里的网格模拟、电梯调度）：

```py
changes = [(r, c, next_state(grid, r, c)) for r in range(rows) for c in range(cols)]  # 只读当前状态
for r, c, state in changes:
    grid[r][c] = state                                                                 # 全部算完再写回
```

**Kahn 拓扑排序，顺便检测环**（电子表格依赖、外星词典、版本依赖）：

```py
indegree = {node: 0 for node in graph}  # graph 要包含所有节点，包括只出现在边终点的
for node in graph:
    for nxt in graph[node]:
        indegree[nxt] += 1
queue = deque(node for node, d in indegree.items() if d == 0)
order = []
while queue:
    node = queue.popleft()
    order.append(node)
    for nxt in graph[node]:
        indegree[nxt] -= 1
        if indegree[nxt] == 0:
            queue.append(nxt)
has_cycle = len(order) < len(graph)
```

**并查集**（朋友圈）：

```py
def find(x):
    while parent[x] != x:
        parent[x] = parent[parent[x]]   # 路径减半，树保持很矮
        x = parent[x]
    return x
```

**锁住整个“读、判断、写”**（全局与单用户限流器、按时间点查询的 KV 存储、限流器找 bug）：

```py
def allow(self, key) -> bool:
    with self._lock:
        now = self._clock()            # 时钟也在锁里读，否则先读到时间的线程可能后记录
        if self._has_room(key, now):
            self._record(key, now)
            return True
        return False
```

**校验、读旧值、修改、记录**：几乎所有有状态的类都是这个顺序，通用骨架见 [跨题目的设计模式](PATTERNS.zh.md)。

## 8. 追问的五个方向

49 道题一共 221 条追问，按关键词粗分：

| 方向 | 条数（涉及题数） | 典型追问 |
| --- | --- | --- |
| 换一种取舍或数据结构 | 63（39 道） | 写多读少时怎么设计（矩形覆盖计数）；为什么不能用堆（内存分配器）；用写时复制代替逐边历史（关注图） |
| 加新规则或扩展功能 | 42（27 道） | 重做与分组撤销（带撤销的矩形画板）；失败后退避一段时间再重试（容错工作队列）；消息过期和有界收件箱（机器消息路由） |
| 持久化与崩溃恢复 | 30（19 道） | 先写日志再改内存，重启时回放（容错工作队列、按时间点查询的 KV 存储）；写临时文件、`fsync` 后再 `rename`（可持久化 KV 存储） |
| 并发 | 29（18 道） | 一把全局锁和每个 key 一把锁怎么选；读写锁；无锁读（关注图） |
| 规模、分布式与内存上限 | 26（17 道） | 状态放进 Redis 并用原子脚本完成检查和记录（全局与单用户限流器）；按分钟分桶近似窗口（滑动窗口事件聚合）；不再使用的 key 怎么回收（通知发送限流器） |

几乎每道题都可能被问到并发和持久化，可以准备两段通用的回答：

- **并发**："The simplest correct version is one lock around every public method. If contention matters, I'd use a lock per key, or a read-write lock when reads dominate. Either way the lock must cover the whole read-check-write, not individual dictionary calls."
- **持久化**："I'd append every change to a log and fsync it before applying it in memory, and replay the log on startup. To keep recovery fast, I'd periodically write a snapshot and truncate the log."

## 9. 按题型刷题的路线

每种题型先刷优先级最高的代表题，把这一类的状态设计和升级手法吃透，再用同类的其他题检验。括号里是 [题目优先级清单](PRIORITY.zh.md) 里的优先级，“—”表示暂时没有频次数据。

1. **带版本的状态**：[关注图](re/p0-re-social-network/README.zh.md)（P1）→ [带快照的集合](p4-versioned-snapshot-set/README.zh.md)（P4）→ [按时间点查询的 KV 存储](p4-time-based-kv-store/README.zh.md)（—）
2. **撤销与历史**：[矩形覆盖计数](re/p1-re-rectangle-coverage-counts/README.zh.md)（P1）→ [带撤销的矩形画板](p3-rectangle-board/README.zh.md)（P3）→ [文本编辑器](re/p2-re-text-editor/README.zh.md)（P4）
3. **滑动窗口与限流**：[滑动窗口事件聚合](p2-event-window-aggregation/README.zh.md)（P1）→ [通知发送限流器](p2-notification-send-limiter/README.zh.md)（P2）→ [全局与单用户限流器](p3-global-and-user-rate-limiter/README.zh.md)（P3）→ [限流器找 bug](p4-rate-limiter-debug/README.zh.md)（—）
4. **队列与调度**：[容错工作队列](p1-fault-tolerant-work-queue/README.zh.md)（P1）→ [agent 工具调用的并发调度器](re/p3-re-agent-tool-scheduler/README.zh.md)（P2）→ [任务调度器找 bug](p4-job-scheduler-debug/README.zh.md)（—）
5. **网格与规则模拟**：[感染扩散](re/p0-re-infection-spread/README.zh.md)（P0）→ [三张牌扑克](p1-poker-hands/README.zh.md)（P1）→ [五张牌扑克](p2-five-card-poker/README.zh.md)、[怪兽对战](p2-monster-battle/README.zh.md)、[国际象棋走子校验](p2-chess-move-validation/README.zh.md)（P2）
6. **解析与迭代器**：[IPv4 / CIDR 迭代器](p2-ipv4-cidr-iterator/README.zh.md)（P1）→ [可恢复迭代器](p3-resumable-iterator/README.zh.md)（P2）→ [cd 命令](p4-cd-command/README.zh.md)（P4）
7. **存储与索引**：[可持久化 KV 存储](p1-durable-kv-store/README.zh.md)（P1）→ [类 SQL 的内存数据库](p4-in-memory-database/README.zh.md)（P2）→ [内存分配器](re/p1-re-memory-allocator/README.zh.md)（P2）
8. **图与依赖**：[集群节点计数与拓扑](p1-cluster-count-topology/README.zh.md)（P1）→ [朋友圈](p2-friend-circles/README.zh.md)（P2）→ [电子表格依赖](p4-spreadsheet-dependencies/README.zh.md)、[外星词典](p4-alien-dictionary/README.zh.md)（P4）→ [版本依赖](re/p2-re-version-dependency/README.zh.md)（—）
9. **并发**：[ModalLock 与 FairModalLock](p3-modal-lock/README.zh.md)（P2），然后回头做上面各题的并发 Part。

四套 OA 是 LeetCode 风格的独立小题，没有 Part 之间的演进，按算法专题（BFS、动态规划、双指针、前缀和）单独练即可。
