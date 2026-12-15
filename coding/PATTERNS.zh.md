# 跨题目的设计模式

这里整理在多道题里反复出现的设计思路，每个模式都附上相关题目的实现摘录。代码摘自各题的参考解答，只保留和这个模式有关的部分，`...` 表示省略，注释改写成了中文。破题的整体方法见 [通用编程题破题心法](PLAYBOOK.zh.md)。

- [统一修改入口（single point of mutation）](#统一修改入口single-point-of-mutation)

## 统一修改入口（single point of mutation）

### 一句话

让所有对核心状态的修改都只经过一个私有函数。公开方法只负责校验、决定“改成什么”，需要时再记录历史；派生数据、索引和缓存都在这个函数里一起维护。

### 什么时候该想到它

1. **把操作写成“状态从什么变成什么”，发现形状一样。** 不看方法名，只看每个操作对状态做了什么。比如矩形覆盖计数里，新增、替换、删除、撤销都是“让某个 id 对应 X”，X 是一个矩形或者“无”。用 `None` 表示“无”，它们就是同一个函数的不同参数。可以经常问自己：这几个操作对状态的影响，能不能用同一句话描述？
2. **同一段代码出现第三次。** 比如“拿掉旧矩形、放上新矩形、更新字典”在 `add`、`remove`、`undo` 里各写一遍，这时就该抽出来（rule of three）。
3. **有派生数据要和主数据保持同步。** 覆盖数是从矩形推出来的，两个空闲块索引描述的是同一批空闲块。修改主数据的地方越多，越容易漏改派生数据。只留一个入口，由它维护“派生数据与主数据一致”这个不变式（invariant）。
4. **题目要求撤销、重做、快照、持久化或日志回放。** 这些需求都要逐条记录修改。所有修改只走一个入口时，在入口处记录一次就够了；撤销也只需要一种反操作。

### 通用骨架

```py
class Store:
    def _set(self, key, value):            # 唯一修改入口：之后 key 对应 value（None 表示删除）
        old = self._data.pop(key, None)
        if old is not None:
            self._unindex(key, old)        # 派生数据跟着改
        if value is not None:
            self._data[key] = value
            self._index(key, value)

    def _commit(self, edits):              # 会记录的入口：先记下修改前的值，再修改
        before = [(key, self._data.get(key)) for key, _ in edits]
        for key, value in edits:
            self._set(key, value)
        self._history.append(before)

    def put(self, key, value):             # 公开方法：校验，判断是否真有变化，再提交
        self._validate(key, value)
        if self._data.get(key) == value:
            return                         # 没有变化：不算修改，不占撤销步数
        self._commit([(key, value)])

    def delete(self, key):
        if key not in self._data:
            raise KeyError(key)
        self._commit([(key, None)])

    def undo(self):
        if not self._history:
            return False
        for key, value in self._history.pop():
            self._set(key, value)          # 直接调 _set：撤销本身不会被记录
        return True
```

骨架里有四条规则：

- 校验在记录之前，抛异常的调用不留下记录。
- 没有变化的调用直接返回，不占用撤销步数。
- 先记下修改前的值，再修改。
- 撤销调用不记录的 `_set`，而不是会记录的 `_commit` 或公开方法。

### 五种变体与相关题目

| 变体 | 题目 | 统一入口 | 优先级 |
| --- | --- | --- | --- |
| 一、几个公开操作是同一种状态变化 | [关注图与两跳推荐](re/p0-re-social-network/README.zh.md) | `_update(follower, followee, state)` | P1 |
| | [矩形覆盖计数](re/p1-re-rectangle-coverage-counts/README.zh.md) | `_set(rect_id, rect)` + `_commit(edits)` | P1 |
| | [带快照的集合](p4-versioned-snapshot-set/README.zh.md) | `_flip(x)` | P4 |
| | [带撤销的矩形画板](p3-rectangle-board/README.zh.md) | `Change` + `_apply` / `_commit` | P3 |
| 二、一对互逆的底层操作 | [文本编辑器](re/p2-re-text-editor/README.zh.md) | `_raw_insert` / `_raw_delete` | P4 |
| 三、修改变成事件，由同一个函数处理 | [GPU 额度账本](p1-gpu-credits/README.zh.md) | `_LedgerState.apply(ts, event)` | P1 |
| | [可持久化 KV 存储](p1-durable-kv-store/README.zh.md) | `_encode_record(op, key, value)` + `load` 回放 | P1 |
| 四、唯一入口维护多份索引 | [内存分配器](re/p1-re-memory-allocator/README.zh.md) | `_add` / `_remove` | P2 |
| | [类 SQL 的内存数据库](p4-in-memory-database/README.zh.md) | `_add_to_index(index, kind, value, pos)` | P2 |
| 五、多个触发点共享同一段状态转移 | [容错工作队列](p1-fault-tolerant-work-queue/README.zh.md) | `_release(task_id, task)` + `_reclaim_expired()` | P1 |
| | [滑动窗口事件聚合](p2-event-window-aggregation/README.zh.md) | `bump(counts, user_id, delta)` + `_advance(t)` | P1 |

优先级取自 [题目优先级清单](PRIORITY.zh.md)。

### 变体一：几个公开操作是同一种状态变化

#### 关注图与两跳推荐：`_update`

`follow` 和 `unfollow` 都是“把这条边设成某个状态”，只差一个 `True` / `False`。变更历史、Part 2 的关注索引和 Part 4 的全局日志都只在 `_update` 里维护。见 [关注图与两跳推荐](re/p0-re-social-network/README.zh.md)。

```py
class SocialNetwork:
    def _update(self, follower: str, followee: str, state: bool) -> None:
        if follower not in self._joined or followee not in self._joined:
            raise ValueError("unknown user")
        hist = self._history.get((follower, followee))
        live = hist[-1][1] if hist else False
        if follower == followee or live == state:  # 自关注、重复关注、取关不存在的边：都不是变更
            return
        self._history.setdefault((follower, followee), []).append((self._n_snapshots, state))
        if state:                                   # Part 2：曾经关注过的人，取关后也不删
            self._out[follower].add(followee)
            self._in[followee].add(follower)
        self._log.append((follower, followee))      # Part 4：全局变更日志

    def follow(self, follower: str, followee: str) -> None:
        self._update(follower, followee, True)

    def unfollow(self, follower: str, followee: str) -> None:
        self._update(follower, followee, False)
```

这里的入口是一点一点长出来的：Part 1 只更新 `_history`，Part 2 加上 `_out` / `_in`，Part 4 加上 `_log`。三处都写在同一个函数里，所以每个 Part 只需要改一个地方。

#### 矩形覆盖计数：`_set` + `_commit`

新增、替换、删除、撤销都是“让 `rect_id` 对应 X”，X 是矩形或 `None`。`_set` 是唯一修改入口，同时用 `_paint` 维护每格的覆盖数；`_commit` 先记下修改前的值，再调用 `_set`。见 [矩形覆盖计数](re/p1-re-rectangle-coverage-counts/README.zh.md)。

```py
class CoverageGrid:
    def _paint(self, rect: tuple[int, int, int, int], delta: int) -> None:
        r1, c1, r2, c2 = rect
        for r in range(r1, r2):
            row = self._counts[r]
            for c in range(c1, c2):
                row[c] += delta

    def _set(self, rect_id: str, rect: tuple[int, int, int, int] | None) -> None:
        old = self._rects.pop(rect_id, None)      # 先拿掉它现在的矩形
        if old is not None:
            self._paint(old, -1)
        if rect is not None:                      # 再放上新的；None 表示删除
            self._rects[rect_id] = rect
            self._paint(rect, 1)

    def _commit(self, edits: list[tuple[str, tuple[int, int, int, int] | None]]) -> None:
        before = tuple((rect_id, self._rects.get(rect_id)) for rect_id, _ in edits)  # 修改前的值
        for rect_id, rect in edits:
            self._set(rect_id, rect)
        self._history.append(before)

    def add(self, rect_id: str, r1: int, c1: int, r2: int, c2: int) -> None:
        if not (0 <= r1 < r2 <= self.rows and 0 <= c1 < c2 <= self.cols):
            raise ValueError(f"invalid rectangle {(r1, c1, r2, c2)}")
        if self._rects.get(rect_id) == (r1, c1, r2, c2):
            return                                # 同一个矩形：什么都没变，不算修改
        self._commit([(rect_id, (r1, c1, r2, c2))])

    def remove(self, rect_id: str) -> None:
        if rect_id not in self._rects:
            raise KeyError(rect_id)
        self._commit([(rect_id, None)])

    def undo(self) -> bool:
        if not self._history:
            return False
        for rect_id, rect in self._history.pop():
            self._set(rect_id, rect)              # 用修改前的值再调一次 _set，就是撤销
        return True
```

Part 5 时只改两处：每格从整数覆盖数换成“覆盖它的 id 集合”，只需要改 `_paint` 和 `count`；`remove_all_at` 一次删除 k 个矩形，就是 `self._commit([(rect_id, None) for rect_id in ids])`，一次撤销自然把它们全部恢复。

#### 带快照的集合：`_flip`

`add` 和 `discard` 都是“把 `x` 的成员状态翻转一次”。每个值只记下翻转发生时的版本号，某个快照里有没有 `x`，看在那之前翻转了奇数次还是偶数次。见 [带快照的集合](p4-versioned-snapshot-set/README.zh.md)。

```py
class CompactSnapshotSet:
    def _flip(self, x: int) -> None:
        flips = self._flips.setdefault(x, [])
        if flips and flips[-1] == self._n_snapshots:
            flips.pop()                   # 两次翻转之间没有快照：互相抵消，哪个快照都看不到
            if not flips:
                del self._flips[x]
        else:
            flips.append(self._n_snapshots)

    def add(self, x: int) -> bool:
        if x in self:
            return False                  # 已经在集合里：不是变更
        self._flip(x)
        self._n_items += 1
        return True

    def discard(self, x: int) -> bool:
        if x not in self:
            return False
        self._flip(x)
        self._n_items -= 1
        return True
```

它和关注图是同一个思路的两种写法：关注图记下每次变更后的状态 `(version, state)`，这里只记版本号，状态由奇偶推出来。

#### 带撤销的矩形画板：`Change` + `_apply` / `_commit`

每个操作都表示成一个 `Change`：加了哪些矩形、删了哪些矩形。`_apply` 是唯一修改画板的地方，`_commit` 应用并记录。撤销时把最近一个 `Change` 取反（两组对调）再应用。见 [带撤销的矩形画板](p3-rectangle-board/README.zh.md)。

```py
class Change(NamedTuple):
    added: tuple    # ((id, rect), ...)：这次放上的矩形
    removed: tuple  # ((id, rect), ...)：这次拿掉的矩形

    def inverse(self) -> "Change":
        return Change(added=self.removed, removed=self.added)


class Board:
    def _apply(self, change: Change) -> None:     # 唯一修改画板的地方
        for rect_id, _ in change.removed:
            del self._rects[rect_id]
        for rect_id, rect in change.added:
            self._rects[rect_id] = rect

    def _commit(self, change: Change) -> None:    # 会记录的入口
        self._apply(change)
        self._history.append(change)

    def add(self, x1: int, y1: int, x2: int, y2: int) -> int:
        ...                                       # 校验，分配新 id
        self._commit(Change(added=((rect_id, (x1, y1, x2, y2)),), removed=()))
        return rect_id

    def remove(self, rect_id: int) -> None:
        if rect_id not in self._rects:
            raise KeyError(rect_id)
        self._commit(Change(added=(), removed=((rect_id, self._rects[rect_id]),)))

    def remove_many(self, rect_ids: list[int]) -> None:
        ...                                       # 先校验整张列表，空列表直接返回
        self._commit(Change(added=(), removed=tuple((rect_id, self._rects[rect_id]) for rect_id in rect_ids)))

    def undo(self) -> bool:
        if not self._history:
            return False
        self._apply(self._history.pop().inverse())  # _apply 而不是 _commit：撤销不算一次操作
        return True
```

和覆盖计数对比：覆盖计数记的是“修改前的值”，撤销时写回去；画板记的是“修改本身”，撤销时取反。两者都只有一个修改入口。

### 变体二：一对互逆的底层操作

#### 文本编辑器：`_raw_insert` / `_raw_delete`

插入和删除不是同一种状态变化，而是一对互逆操作。底层操作只改文本、不记录；公开的 `insert` / `delete` 调用底层后，再把操作压进撤销栈；`undo` / `redo` 用反操作回放，所以不会被记录。补全用的 trie 缓存也只在这两个底层操作里失效。见 [文本编辑器](re/p2-re-text-editor/README.zh.md)。

```py
class TextBuffer:
    def _raw_insert(self, pos: int, text: str) -> None:
        ...                                   # 校验位置
        self._chars[pos:pos] = text
        if text:
            self._trie = None                 # 派生数据：文本一变，补全缓存就失效

    def _raw_delete(self, start: int, end: int) -> str:
        ...
        removed = "".join(self._chars[start:end])
        del self._chars[start:end]
        if removed:
            self._trie = None
        return removed

    def insert(self, pos: int, text: str) -> None:
        self._raw_insert(pos, text)
        if text:                              # 空插入什么都没变，不记录
            self._undo.append(("insert", pos, text))
            self._redo.clear()                # 新的修改让待重做的操作作废

    def undo(self) -> bool:
        if not self._undo:
            return False
        kind, pos, payload = self._undo.pop()
        if kind == "insert":
            self._raw_delete(pos, pos + len(payload))   # 插入的反操作是删除
        else:
            self._raw_insert(pos, payload)              # 删除的反操作是插入
        self._redo.append((kind, pos, payload))
        return True
```

`_raw_*`（不记录）和公开方法（记录）的分工，与覆盖计数里 `_set` 和 `_commit` 的分工完全一样。

### 变体三：修改变成事件，由同一个函数处理

#### GPU 额度账本：`_LedgerState.apply`

`add_credit` 和 `subtract` 都变成一个事件元组，交给同一个 `apply` 处理。Part 1 调用按时间顺序到达，来一个事件就 `apply` 一次；Part 2 调用会乱序到达，就先把事件追加进日志，查询时按时间排序、从头重放。这就是事件溯源（event sourcing）。见 [GPU 额度账本](p1-gpu-credits/README.zh.md)。

```py
class _LedgerState:
    def apply(self, ts: int, event: tuple) -> None:   # 唯一处理事件的地方
        if event[0] == "add":
            ...                                       # 先还债，剩下的额度放进按过期时间排序的堆
            return
        ...                                           # "sub"：先丢掉过期额度，再从最早过期的开始扣


class GPUCreditLedger:                                # Part 1：只是一层包装
    def add_credit(self, credit_id: str, amount: int, timestamp: int, expiration: int) -> None:
        self._state.apply(timestamp, ("add", credit_id, amount, timestamp + expiration))

    def subtract(self, amount: int, timestamp: int) -> None:
        self._state.apply(timestamp, ("sub", amount))


class GPUCreditLedgerAnyOrder:                        # Part 2：乱序到达，查询时重放
    def get_balance(self, timestamp: int) -> int | None:
        state = _LedgerState()
        for ts, _, _, event in sorted(e for e in self._events if e[0] <= timestamp):
            state.apply(ts, event)                    # 按时间而不是调用顺序重放
        return state.balance(timestamp)
```

Part 3 的 `GPUCreditLedgerFast` 又加了一个入口 `_insert_event`：`add_credit` 和 `subtract` 都经过它插入日志，它同时负责在迟到事件出现时让游标和缓存失效。

#### 可持久化 KV 存储：`_encode_record` + `load` 回放

Part 4 的日志版存储里，`put` 和 `delete` 都写成同一种格式的记录，删除写成一条墓碑记录（tombstone），因为 `put(key, "")` 是合法的。写入时先追加日志再改内存，恢复时按顺序回放所有记录。这就是预写日志（write-ahead log）。见 [可持久化 KV 存储](p1-durable-kv-store/README.zh.md)。

```py
class LogKVStore(KVStore):
    def put(self, key: str, value: str) -> None:
        self.fs.append(self.LOG, _encode_record(PUT, key, value))  # 先写日志，再改内存
        self._data[key] = value

    def delete(self, key: str) -> None:
        self.fs.append(self.LOG, _encode_record(DELETE, key))      # 墓碑记录
        self._data.pop(key, None)

    def load(self) -> None:
        data = self.fs.read(self.LOG) or b""
        store, pos = {}, 0
        while (record := _read_record(data, pos)) is not None:    # 按顺序回放
            op, key, value, pos = record
            if op == PUT:
                store[key] = value
            else:
                store.pop(key, None)
        ...                                                        # 截掉末尾损坏的部分
        self._data = store
```

### 变体四：唯一入口维护多份索引

#### 内存分配器：`_add` / `_remove`

最佳适配需要两个有序索引：`by_start` 用来找相邻空闲块，`by_size` 用来找最合适的块。它们描述的是同一批空闲块，所以只允许通过 `_add` / `_remove` 修改，两边就不会对不上。见 [内存分配器](re/p1-re-memory-allocator/README.zh.md)。

```py
class BestFitAllocator:
    def _add(self, start: int, size: int) -> None:     # 两个索引只在这两个方法里改
        bisect.insort(self.by_start, (start, size))
        bisect.insort(self.by_size, (size, start))

    def _remove(self, start: int, size: int) -> None:
        del self.by_start[bisect.bisect_left(self.by_start, (start, size))]
        del self.by_size[bisect.bisect_left(self.by_size, (size, start))]

    def allocate(self, size: int) -> int:
        ...
        block_size, start = self.by_size[i]
        self._remove(start, block_size)
        if block_size > size:
            self._add(start + size, block_size - size)  # 剩下的部分仍然空闲
        ...

    def free(self, address: int) -> None:
        ...                                             # 找到左右邻居
        if left is not None and left[0] + left[1] == address:
            start, total = left[0], total + left[1]
            self._remove(*left)
        if right is not None and address + size == right[0]:
            total += right[1]
            self._remove(*right)
        self._add(start, total)
```

#### 类 SQL 的内存数据库：`_add_to_index`

“把一行放进某个索引”只写一份：`insert` 用它维护所有已有索引，`create_index` 用它从已有的行建新索引。见 [类 SQL 的内存数据库](p4-in-memory-database/README.zh.md)。

```py
def _add_to_index(index: dict | list, kind: str, value: int | str | None, pos: int) -> None:
    if kind == "hash":
        index.setdefault(value, []).append(pos)
    elif value is not None:                            # 有序索引不存 None
        bisect.insort(index, (_sort_key(value), pos))


class Database:
    def insert(self, table: str, row: dict[str, int | str | None]) -> None:
        ...                                            # 校验列名
        stored = dict(row)
        pos = len(self._rows[table])
        self._rows[table].append(stored)
        for (col, kind), index in self._indexes[table].items():
            _add_to_index(index, kind, stored[col], pos)   # 维护已有索引

    def create_index(self, table: str, column: str, kind: str) -> None:
        ...
        index: dict | list = {} if kind == "hash" else []
        for pos, row in enumerate(self._rows[table]):
            _add_to_index(index, kind, row[column], pos)   # 新建索引
        self._indexes[table][(column, kind)] = index
```

### 变体五：多个触发点共享同一段状态转移

这一类和前面不完全一样：不是“所有修改只走一个入口”，而是“几种不同的触发方式，最后进入同一个状态转移”。

#### 容错工作队列：`_release` + `_reclaim_expired`

`fail` 和租约到期都属于“预约结束但没完成”，所以共用 `_release`：次数没用完就回到就绪队列，用完就进入死信队列，并级联让所有依赖它的任务一起死亡。租约到期不靠定时器，而是每个公开方法开头先调用 `_reclaim_expired` 做一次惰性回收。见 [容错工作队列](p1-fault-tolerant-work-queue/README.zh.md)。

```py
class WorkQueue:
    def _reclaim_expired(self) -> None:       # 每个公开方法开头都先调用
        now = self._clock.now()
        while self._leases and self._leases[0][0] < now:
            _, task_id, token = heapq.heappop(self._leases)
            task = self._tasks[task_id]
            if task.status == RESERVED and task.token == token:   # 否则是过期的旧条目
                self._release(task_id, task)  # 触发点一：租约到期
        ...                                   # Part 5：冷却结束的任务回到就绪队列

    def fail(self, task_id: str, token: object) -> None:
        task = self._lookup_reserved(task_id, token)
        self._release(task_id, task)          # 触发点二：主动失败

    def _release(self, task_id: str, task: _Task) -> None:
        task.token, task.deadline = None, None
        if task.attempts < self._max_attempts:
            task.status = READY
            heapq.heappush(self._ready, (task.seq, task_id))
            return
        task.status = DEAD
        self._dead.append(task_id)
        ...                                   # 沿反向依赖边做 DFS，级联标记死亡
```

#### 滑动窗口事件聚合：`bump` + `_advance`

`bump` 用一个 `delta` 统一加 1 和减 1，同时保证“计数为 0 就删掉这一项”，和覆盖计数里的 `_paint(rect, delta)` 是同一个想法。`_advance` 在每个公开方法里先把过期事件清掉。见 [滑动窗口事件聚合](p2-event-window-aggregation/README.zh.md)。

```py
def bump(counts: dict, user_id: str, delta: int) -> None:
    counts[user_id] = counts.get(user_id, 0) + delta
    if counts[user_id] == 0:
        del counts[user_id]                   # 不变式：计数为 0 时不留这一项


class OutOfOrderSessionTracker:
    def _advance(self, t):                    # record、active_sessions、message_count 都先调用它
        self._clock = max(self._clock, t)
        while self._heap and self._heap[0][0] <= self._clock:
            ...                               # 弹出到期的会话，必要时 bump(..., -1)
        while self._messages and self._messages[0][0] <= self._clock - self.window:
            _, user_id = heapq.heappop(self._messages)
            bump(self._message_count, user_id, -1)
```

### 撤销和历史：到底记录什么

| 做法 | 历史里存什么 | 撤销或回看怎么做 | 题目 |
| --- | --- | --- | --- |
| 记修改前的值（before image） | `(id, 修改前的矩形或 None)` | 用旧值再调一次 `_set` | 矩形覆盖计数 |
| 记修改本身，撤销时取反 | `Change(added, removed)` | `_apply(change.inverse())` | 带撤销的矩形画板 |
| 记操作，撤销时执行反操作 | `("insert", pos, text)` | 插入的反操作是删除，删除的反操作是插入 | 文本编辑器 |
| 只追加的版本历史，不撤销 | `(版本号, 状态)`，或只记版本号 | 查询时二分找到对应版本 | 关注图、带快照的集合 |
| 操作日志，用于恢复 | `(op, key, value)` 记录 | 启动时从头回放 | 可持久化 KV 存储、GPU 额度账本 |

选哪种主要看状态变化的形状：

- 所有操作都能写成“把 key 设成某个值”，记修改前的值最简单。
- 一个操作会同时加入和删除好几项，记修改本身、撤销时取反更自然。
- 操作天然成对互逆，比如插入和删除，就记操作本身。

### 常见错误

1. **先写新值，再读旧值。** 旧值已经被覆盖：替换时旧矩形的格子没有减 1，撤销时也拿不到修改前的值。顺序必须是先读旧值、记录，再写新值。
2. **在校验之前就记录。** 抛异常的调用也会占用一步撤销。
3. **没有变化的调用也被记录。** 比如用同一个矩形替换自己、重复关注。这时 `undo` 弹出的记录什么也不会改，看起来像没有撤销。
4. **在 `undo` 里调用会记录的方法。** 调了公开的 `add` / `remove` 或 `_commit`，撤销本身被记成一次新修改，步数就乱了。
5. **派生数据只在部分路径上更新。** 只要有一条修改路径漏掉，数据就会悄悄不一致，而且很难查。
6. **一次修改涉及多个 key 时，边改边记。** 修改前的值要在应用任何一项之前一次性记下，`_commit` 先算出 `before` 就是这个原因。

### 面试怎么讲

- "All mutations go through one private method, so the derived counts can never drift from the rectangles."
- "Add, replace and remove all make an id name a rectangle or nothing, so I'll route them through one `_set`."
- "Undo calls `_set` with the old value directly, so the undo itself is never recorded as a change."
- "I validate before recording and skip calls that change nothing, so a failed or no-op call doesn't use up an undo."
- "Every write is appended to the log before it's applied in memory, and `load` replays the log in order."

### 不要过早抽象

面试是一个 Part 接一个 Part 地写，在 Part 1 就预先设计好入口反而显得刻意。比较自然的时机是：

- 同样的修改逻辑出现第二次、第三次时；
- 题目开始要求撤销、快照、持久化这类需要逐条记录修改的功能时；
- 出现第二份需要同步的派生数据或索引时。

重构时把理由说出来，比如 “undo needs the same operation that add and remove already do, so I'll pull it into `_set`”，面试官能看出你在演进代码时的判断。

### 复习建议

可以把相关的题放在一起看：

- **三种撤销写法**：矩形覆盖计数、带撤销的矩形画板、文本编辑器。
- **按版本记录变更**：关注图与两跳推荐、带快照的集合。
- **事件日志与回放**：GPU 额度账本、可持久化 KV 存储。
- **多份索引同步**：内存分配器、类 SQL 的内存数据库。
