# 可持久化 KV 存储：自定义序列化

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★★☆ | 中等 | SWE · Infra Eng | serialization, persistence, parsing, storage, fault-tolerance, concurrency | 4 个部分 |
<!-- meta:end -->

## 题目

`FileSystem` 在内存中模拟一块磁盘，按名称保存字节串，其生命周期长于建在它之上的任何存储对象；因此“重启后的新进程”就用在同一个 `fs` 上新建存储实例来表示。以下所有部分均原样使用 `FileSystem`，不得修改。

在 `FileSystem` 之上，*键值存储*（key-value store）允许调用方在内存中将字符串键映射到字符串值并将其持久化，使新实例能够恢复出完全相同的映射：

- **任意字符串原样往返（round-trip）**：键和值均为任意 `str`，长度不限（可为空字符串），可包含任意字符——包括 `:`、`,`、`=` 等类分隔符字符、换行符、空字符（null character），以及 emoji 等基本多文种平面（Basic Multilingual Plane）之外的字符。
- **序列化限制**：不得使用 `json`、`pickle` 或任何其他现成序列化模块；允许使用 `str.encode`、`bytes.decode`、`int.to_bytes` 和 `int.from_bytes`。

`FileSystem` 中各个文件相互独立（写 `"b"` 绝不影响 `"a"`），其中 `write` 和 `delete` 是*原子*（atomic）的——进程崩溃时，调用要么完全生效、要么完全未生效；各方法行为如下：

- `write(name, data)`：创建或覆盖文件 `name`，使其内容恰好为 `data`。若设置了 `max_file_size` 且 `len(data)` 超出上限，则抛出 `ValueError`，此时 `name` 保持调用前原样（内容不变或仍不存在）。
- `append(name, data)`：将 `data` 追加到文件 `name` 末尾（不存在时先创建）；若追加后超出 `max_file_size`，则抛出 `ValueError` 且不做任何改动。注意 `append` **不是原子的**：若进程在调用中途崩溃，文件末尾可能残留 `data` 的任意前缀，且该前缀中的字节可能已损坏（例如被清零）。
- `read(name)`：返回文件 `name` 当前的字节内容；若文件不存在则返回 `None`。
- `list()`：以任意顺序返回当前存在的所有文件名。
- `delete(name)`：若 `name` 存在则删除之；不存在则什么也不做。

```python
class FileSystem:
    """An in-memory mock file system that stores named byte blobs. Files are independent: writing
    "b" never touches "a". write and delete are atomic: if the process dies, the call has either
    taken full effect or had no effect at all. append is not atomic."""

    def __init__(self, max_file_size: int | None = None):
        self.max_file_size = max_file_size
        self._files: dict[str, bytes] = {}

    def write(self, name: str, data: bytes) -> None:
        """Creates or overwrites the file called name with exactly data. Raises ValueError if
        max_file_size is set and len(data) exceeds it; name is then left exactly as it was before
        this call (unchanged, or still absent)."""
        if self.max_file_size is not None and len(data) > self.max_file_size:
            raise ValueError(f"{name}: {len(data)} bytes exceeds max_file_size={self.max_file_size}")
        self._files[name] = data

    def append(self, name: str, data: bytes) -> None:
        """Adds data to the end of the file called name, creating it if absent; raises ValueError,
        changing nothing, if the file would then exceed max_file_size. NOT atomic: if the process
        dies during this call, the file may be left ending in any prefix of data, and the bytes of
        that prefix may be damaged (zeroed, for instance)."""
        old = self._files.get(name, b"")
        if self.max_file_size is not None and len(old) + len(data) > self.max_file_size:
            raise ValueError(f"{name}: {len(old) + len(data)} bytes exceeds max_file_size={self.max_file_size}")
        self._files[name] = old + data

    def read(self, name: str) -> bytes | None:
        """Returns the current bytes of name, or None if no such file exists."""
        return self._files.get(name)

    def list(self) -> list[str]:
        """Names of every file that currently exists, in arbitrary order."""
        return list(self._files)

    def delete(self, name: str) -> None:
        """Removes name if present; a no-op if it does not exist."""
        self._files.pop(name, None)
```

<details>
<summary>English Original</summary>

`FileSystem` is an in-memory stand-in for a disk: a store of named byte blobs that outlives every
store object built on it, so a new process is modelled by a new instance constructed on the same `fs`.
Every part uses it as given, unmodified. On top of it, a *key-value store* lets a caller associate
string keys with string values in memory and persist them, so that a new instance can recover exactly
the same mapping. Keys and values are arbitrary `str`: any length, including the empty string, and any
characters — delimiter-like characters such as `:`, `,`, `=`, newlines, the null character, and
characters outside the Basic Multilingual Plane such as emoji must all round-trip unchanged. Neither
`json` nor `pickle`, nor any other ready-made serialization module, may be used; `str.encode`,
`bytes.decode`, `int.to_bytes` and `int.from_bytes` are allowed.

</details>

### Part 1 —— 基本的可持久化存储

实现 `KVStore`：

- `put(key, value)`：在内存中将 `key` 的值设为 `value`，覆盖该键原有的值。
- `get(key)`：返回 `key` 当前的值；若不存在则返回 `None`。
- `save()`：将内存中的整个映射持久化到 `fs`。
- `load()`：用 `fs` 上当前保存的内容替换内存中的存储；若 `fs` 上从未保存过数据，`load()` 后存储为空。

某次 `save()` 之后，在同一个 `fs` 上新建 `KVStore` 并调用 `load()`，新实例通过 `get` 读到的结果必须与该次 `save()` 之前 `put` 的映射完全一致。后一次 `save()` 完全替代前一次：之后的 `load()` 只恢复最近一次保存的映射。

32 位整数与其 4 字节表示之间的双向转换可能会以一对现成辅助函数（helper）的形式提供；这里直接使用 `int.to_bytes` 和 `int.from_bytes` 完成。用 4 字节保存长度足以覆盖任何短于 4 GiB 的字符串。

```py
class KVStore:
    def __init__(self, fs: FileSystem):
        """fs is the FileSystem this store persists to and restores from."""

    def put(self, key: str, value: str) -> None:
        """Sets key -> value in memory, overwriting any previous value for key."""

    def get(self, key: str) -> str | None:
        """Returns the current value of key, or None if key has no value."""

    def save(self) -> None:
        """Persists the entire in-memory store to fs."""

    def load(self) -> None:
        """Replaces the in-memory store with what fs currently holds."""
```

例如，执行

```py
fs = FileSystem()
store = KVStore(fs)
store.put("time:now", "12:00")
store.put("", "empty key")
store.put("emoji", "🙂\n")
store.save()
```

之后，新建一个 `KVStore(fs)` 并调用 `load()`，对 `"time:now"` 必须返回 `"12:00"`，对 `""` 返回 `"empty key"`，对 `"emoji"` 返回 `"🙂\n"`，对其他任何键均返回 `None`。

<details>
<summary>English Original</summary>

Implement `KVStore`. `save()` persists the entire in-memory mapping to `fs`; a fresh `KVStore`
constructed on the same `fs` must, after `load()`, have `get` return exactly what was `put` before
that `save()`. `get` returns `None` for a key that has no value, and `load()` leaves the store empty
if nothing was ever saved to `fs`. A later `save()` fully replaces an earlier one: after it, `load()`
reproduces only the mapping that the later call saved.

Conversion between a 32-bit integer and its four bytes, in both directions, may be supplied as a pair of
ready-made helpers; `int.to_bytes` and `int.from_bytes` do that job here, and a length stored in 4 bytes is
enough for any string shorter than 4 GiB.

For example, after putting `"time:now" -> "12:00"`, `"" -> "empty key"`, `"emoji" -> "🙂\n"` and calling
`save()` (shown above), a new `KVStore(fs)` on which `load()` is called must return `"12:00"` for `"time:now"`,
`"empty key"` for `""`, `"🙂\n"` for `"emoji"`, and `None` for any other key.

</details>

### Part 2 —— 有大小上限的文件与被中断的保存

现在 `fs` 是带有文件大小上限的 `FileSystem(max_file_size=...)`，只要 `data` 超出上限，`fs.write` 就会抛出异常（典型上限为 1 KiB，即 `max_file_size=1024`）。`ChunkedKVStore` 具有与 `KVStore` 相同的接口和语义，并额外要求 `save()` 写入任意单个文件的数据都不超过 `fs.max_file_size` 字节，具体规则如下：

- **分片与元数据文件**：持久化数据拆分为若干*分片*（chunk），每个分片保存为大小不超过上限的独立文件；另有一个*元数据文件*（metadata file）记录 `load()` 需要读取的分片文件及其顺序。`load()` 先读取元数据文件，再按序读取各分片，并在解析*之前*拼接其字节内容——一条记录可能跨分片存储，分片边界可能落在长度字段、键或值的任意中间位置。
- **超大键值**：即使单个键或值本身超过 `max_file_size`，也必须能原样往返。
- **无残留文件**：`save()` 正常返回时，`fs.list()` 中只能保留还原刚保存数据所必需的文件——先前保存（无论成功还是被中断）遗留的文件都必须清除。
- **崩溃原子性**：`save()` 可能在任意两次 `fs` 调用之间被中断（由于 `write` 和 `delete` 是原子的，不会在单次调用中途崩溃）。在同一个 `fs` 上新建实例并调用 `load()`，必须完整恢复两者之一：要么是被中断这次 `save()` 的完整映射，要么是这次 `save()` 开始前 `load()` 本应恢复的内容（若从未保存过则为空存储）——绝不能是两次保存的混合，也绝不能报错。
- **最小上限支持**：必须支持所有不小于 64 字节的 `max_file_size`。若上限更小，`save()` 可以抛出 `ValueError`，这视为一次被中断的保存。

```py
class ChunkedKVStore:
    def __init__(self, fs: FileSystem):
        """fs is the FileSystem this store persists to and restores from; fs.max_file_size may be set."""

    def put(self, key: str, value: str) -> None:
        """Same contract as KVStore.put."""

    def get(self, key: str) -> str | None:
        """Same contract as KVStore.get."""

    def save(self) -> None:
        """Persists the entire in-memory store to fs, never writing more than fs.max_file_size
        bytes to any single file."""

    def load(self) -> None:
        """Replaces the in-memory store with what fs currently holds."""
```

例如，当 `max_file_size=1024` 且键值对总大小达到数千字节时，`save()` 必须写出多个分片文件，每个均不超过 1024 字节；在新的 `ChunkedKVStore(fs)` 上调用 `load()` 后，每个键值对都必须原样恢复，即使分片边界恰好落在某个长度字段或某个值的中间。

<details>
<summary>English Original</summary>

Now `fs` is a `FileSystem(max_file_size=...)`, and `fs.write` raises whenever `data` is longer than
the cap; a typical cap is 1 KiB, `max_file_size=1024`. `ChunkedKVStore` has the same interface and the same
guarantees as `KVStore`, plus:

- The saved data is split into *chunks*, each stored as a file no longer than the cap, and a separate
  *metadata file* tells `load()` which chunk files to read and in what order. `load()` reads the metadata file
  first, then the chunks, and joins their contents *before* parsing: a record may start in one chunk and end in
  the next, so a chunk boundary can fall inside a length field, a key or a value.
- A single key or value that is itself longer than `max_file_size` must still round-trip.
- When `save()` returns, `fs.list()` contains no file that `load()` does not need for the data just
  saved — nothing left over from earlier saves, whether they completed or were interrupted.
- `save()` may be interrupted: the process can die before or after any call it makes on `fs` (never in
  the middle of one, since `write` and `delete` are atomic). A `load()` on a new instance over the same
  `fs` must then reproduce, completely, either the mapping of the interrupted `save()` or whatever
  `load()` would have reproduced just before that `save()` began (an empty store if nothing was ever
  saved) — never a mixture of two saves, and never an error.
- Every `max_file_size` of at least 64 bytes must be supported. With a smaller cap `save()` may raise
  `ValueError` instead, which counts as an interrupted save.

For example, with `max_file_size=1024` and enough key-value pairs that the store takes several kilobytes,
`save()` must produce more than one chunk file, none longer than 1024 bytes, and `load()` on a fresh
`ChunkedKVStore(fs)` must still return every pair unchanged, even when a chunk boundary falls inside a length
field or in the middle of a value.

</details>

### Part 3 —— 线程安全（口头讨论，不写代码）

多个线程共享同一个 `ChunkedKVStore` 实例，在任意时刻、以任意顺序调用 `put`、`get`、`save` 和 `load`。本部分不写代码，口头回答以下四个问题：

1. 基于 Part 1 和 Part 2 的代码，这些调用以哪些方式交错执行时会出错？每一种交错分别会对内存映射、`fs` 上的文件或调用方造成什么后果？
2. 当有 `put` 调用并发执行时，`save()` 应对其持久化的数据提供怎样的语义保证？
3. 比较三种并发控制设计：给每个方法加同一把锁；*读写锁*（readers-writer lock，同一时刻允许任意多个读者，或仅允许一个写者）；先在锁内取一份*快照*（snapshot，即映射拷贝），再在锁外把快照写入磁盘。在每种设计下，哪些调用可以并发执行，哪些需要等待？
4. `save()` 需要获取哪些锁、按什么顺序获取，每把锁各保护什么不变量？

可围绕下述场景进行推演：线程 A 正在执行 `save()`，将映射序列化到一半时，线程 B 用新键调用了 `put`，同时线程 C 也调用了 `save()`。

<details>
<summary>English Original</summary>

Several threads share one `ChunkedKVStore` instance and call `put`, `get`, `save` and `load` at any moment, in
any order. This part has no code: it is answered aloud, and it asks four things.

1. Which interleavings of these calls go wrong with the code of Parts 1 and 2, and what does each do to the
   in-memory map, to the files on `fs`, or to the caller?
2. What should `save()` promise about the data it writes while `put` calls are running?
3. Compare three designs: one lock around every method; a *readers-writer lock* (any number of readers at once,
   or one writer alone); and taking a *snapshot* (a copy of the map) under a lock, then writing the snapshot out
   without holding it. For each, which calls can run at the same time and which wait?
4. Which locks does `save()` take, in what order, and what does each protect?

Scenario to reason about: thread A is inside `save()`, halfway through turning the map into bytes, when thread B
calls `put` with a new key and thread C calls `save()`.

</details>

### Part 4 —— 只追加日志与崩溃恢复

`LogKVStore` 没有 `save()`：`put` 和 `delete` 一旦返回即已完成持久化，且二者都不得重写既有存储内容——每次操作只能通过单次 `fs.append` 追加记录，追加字节数只取决于本次调用的键和值。因此 `put`、`delete`、`get` 的时间复杂度都必须与日志中已有记录数无关。

本部分使用普通的 `FileSystem()`（无文件大小上限）。各行为要求如下：

- **线性恢复**：新实例调用 `load()` 根据 `fs` 上当前内容重建内存存储，重放 $N$ 条记录的日志必须在 $O(N)$ 时间内完成，不能退化为 $O(N^2)$。
- **查询与删除**：`get` 的约定与 `KVStore.get` 相同；`delete(key)` 删除 `key`，此后无论在当前实例还是新实例 `load()` 之后，`get(key)` 均返回 `None`，直到再次 `put` 该键。
- **崩溃与残缺尾部恢复**：进程可能在任意时刻崩溃，包括在 `fs.append` 执行中途，从而在日志文件末尾留下不完整或损坏的尾部片段。`load()` 必须完整恢复该片段之前所有已持久化 `put` 和 `delete` 的效果，不得抛出异常，也不得采纳残缺片段中的任何数据；恢复后继续执行的新操作，也必须在后续 `load()` 中正常保留。
- **日志压缩（compaction）**：`compact()` 用于消除因重复覆盖和删除历史导致的存储膨胀——调用后，`fs` 上全部文件的总大小只取决于当前存活的键值对，且在当前实例或新实例上调用 `load()` 仍能重建出完全相同的存储；`compact()` 被中断时不得丢失任何数据。

```py
class LogKVStore:
    def __init__(self, fs: FileSystem):
        """fs is the FileSystem this store appends to and recovers from."""

    def put(self, key: str, value: str) -> None:
        """Durably records key -> value before returning."""

    def delete(self, key: str) -> None:
        """Durably records the removal of key before returning."""

    def get(self, key: str) -> str | None:
        """Same contract as KVStore.get."""

    def load(self) -> None:
        """Rebuilds the in-memory store from what fs currently holds."""

    def compact(self) -> None:
        """Rewrites what is stored so that its size no longer depends on the history of overwritten
        or deleted keys; a subsequent load() reconstructs the same in-memory store."""
```

<details>
<summary>English Original</summary>

`LogKVStore` has no `save()`: `put` and `delete` are durable as soon as they return. Neither may
rewrite what is already stored — each persists itself with a single `fs.append` whose size depends
only on its own key and value, so `put`, `delete`, and `get` must each take time independent of how
many records the log already holds. A new instance recovers by calling `load()`, which must replay a
log of $N$ records in $O(N)$ time, not $O(N^2)$. Here `fs` is a plain `FileSystem()`, with no size cap.

`delete(key)` removes `key`: from then on `get(key)` returns `None`, also on a new instance after
`load()`, until `key` is `put` again.

The process may die at any moment, including in the middle of an `fs.append`, which leaves the file
ending in an incomplete or damaged fragment of what was being appended. `load()` must restore the
effect of every `put` and `delete` persisted completely before that fragment; it must not raise, and
must take nothing from the fragment. Operations performed after such a recovery must survive the next
`load()` like any others.

`compact()` stops the stored data from growing with the history of overwritten and deleted keys:
after it, the total size of the files on `fs` depends only on the keys and values currently in the
store, and a `load()`, on this instance or a new one, still reconstructs exactly that store. An
interrupted `compact()` must lose nothing.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认两件事：

- `fs` 的哪些调用是原子的（这直接决定崩溃后会留下何种磁盘状态）；
- `get` 查询不存在的键时返回 `None`，而不是抛出异常。

<details>
<summary>English Original</summary>

Worth confirming first: which `fs` calls are atomic, since that decides what a crash can leave
behind, and that `get` on a missing key returns `None` rather than raising.

</details>

### Part 1

像 `key + ":" + value + "\n"` 这样依赖分隔符的格式，只要键或值中出现分隔符就会产生歧义；虽然理论上可以通过转义解决，但前提是转义字符本身在每处出现时也必须转义，极易在细节上出错。

*长度前缀*（length-prefixed）编码彻底消除了这一问题：每个字符串前先写入其占用的字节数，读取时无需扫描分隔符，也不禁止任何字节序列。下面的代码在每个字符串前写入固定的 8 字节大端序（big-endian）长度；若使用 4 字节（即 32 位转换辅助函数的宽度），也足以支持任意短于 4 GiB 的字符串。

```python
INT_SIZE = 8  # every integer we store (string length, record length, manifest field) is 8 bytes, big-endian


def _encode_str(s: str) -> bytes:
    # we put the byte length in front of the string, so reading never searches the data for a separator
    raw = s.encode("utf-8", "surrogatepass")  # warning: a str may hold a lone surrogate such as "\ud800"
    return len(raw).to_bytes(INT_SIZE, "big") + raw  # warning: the length counts bytes, len(s) would count code points


def _read_str(data: bytes, pos: int) -> tuple[str, int]:
    """Decodes the string that starts at pos. Returns it and the position right after it."""
    length = int.from_bytes(data[pos:pos + INT_SIZE], "big")
    start = pos + INT_SIZE
    return data[start:start + length].decode("utf-8", "surrogatepass"), start + length


def _serialize_store(data: dict[str, str]) -> bytes:
    return b"".join(_encode_str(key) + _encode_str(value) for key, value in data.items())


def _deserialize_store(blob: bytes) -> dict[str, str]:
    store, pos = {}, 0
    while pos < len(blob):
        key, pos = _read_str(blob, pos)
        value, pos = _read_str(blob, pos)
        store[key] = value
    return store


class KVStore:
    FILE_NAME = "store"

    def __init__(self, fs: FileSystem):
        """fs is the FileSystem this store persists to and restores from."""
        self.fs = fs
        self._data: dict[str, str] = {}

    def put(self, key: str, value: str) -> None:
        """Sets key -> value in memory, overwriting any previous value for key."""
        self._data[key] = value

    def get(self, key: str) -> str | None:
        """Returns the current value of key, or None if key has no value."""
        return self._data.get(key)

    def save(self) -> None:
        """Persists the entire in-memory store to fs."""
        self.fs.write(self.FILE_NAME, _serialize_store(self._data))  # warning: one write replaces the whole file

    def load(self) -> None:
        """Replaces the in-memory store with what fs currently holds."""
        blob = self.fs.read(self.FILE_NAME)
        if blob is None:  # nothing was ever saved
            self._data = {}
            return
        self._data = _deserialize_store(blob)
```

<details>
<summary>English Original</summary>

A delimiter-based format such as `key + ":" + value + "\n"` is ambiguous the moment a key or value
contains the delimiter. Escaping fixes that in principle, but only if the escape character is itself
escaped everywhere it occurs, which is easy to get subtly wrong. A *length-prefixed* encoding removes
the problem: every string is preceded by the number of bytes it occupies, so reading never searches the
data for a separator and no byte sequence is forbidden. The code puts a fixed 8-byte big-endian length
in front of every string; 4 bytes, the width of a 32-bit conversion helper, would do for strings shorter than 4 GiB.

</details>

### Part 2

**定长切分与整体反序列化。** Part 1 序列化出的字节串完全不感知文件边界，遵守大小上限最简洁的做法正是维持这种解耦：先序列化为完整字节串，再按固定偏移切片。超过 `max_file_size` 的键或值无需特殊处理，因为切片根本不关心记录边界。相应地，一条记录可能横跨多个分片，因此 `load()` 必须先将所有分片拼回完整字节串，再交给 Part 1 的 `_deserialize_store` 解析（逐分片解析会遇到被截断的长度头或多字节 UTF-8 字符）。`save` 和 `load` 只是 `_write_snapshot` 与 `_read_snapshot` 的薄封装，后者负责在普通字典与文件集之间转换。

**用代号（generation）与清单（manifest）保证崩溃原子性。** 若每次保存都原地覆盖 `chunk_0`、`chunk_1`……，写到一半崩溃就会导致新旧分片混杂，`load()` 将拼出从未存在过的状态。因此每个分片文件名都带上所属*代号*（generation），并由一个很小的*清单*（manifest，即元数据文件）记录当前生效的代号及其分片数。`save()` 的执行顺序为：读取当前代号 $g$ → 将全部新分片写入代号 $g + 1$ → 写入清单 → 删除旧文件。由于每次 `fs` 调用都是原子的，崩溃只可能落在两次调用之间，对应两种安全情形：

- **写清单之前崩溃**：清单仍指向第 $g$ 代，而本次保存从未改动第 $g$ 代的任何文件，因此 `load()` 完整恢复上一次保存的内容。
- **写清单之后崩溃**：新清单引用的全部第 $g + 1$ 代分片均已落盘，无论后续清理进行到哪一步，`load()` 都完整恢复本次保存的内容。写清单这一步就是*提交点*（commit point）。

**彻底清理残留分片。** 被中断的保存会遗留未被清单引用的分片，且下一次保存会继续复用代号 $g + 1$。这不会误导 `load()`（新保存提交前会覆写它自己清单所需的所有分片），但如果上次残留的分片下标更大，或者崩溃发生在删除阶段导致部分第 $g$ 代分片残留，它们就会永远占用空间。因此清理阶段应删除除当前新一代分片以外的所有 `chunk_*` 文件，而不仅仅是第 $g$ 代。

**完整性校验与最小上限。** 清单还记录了序列化字节串的总长度与 CRC-32 校验和。正常崩溃不会导致校验失配，它用于防范外部因素删除或篡改某个分片——一旦失配，`load()` 抛出 `CorruptStoreError` 而非静默返回错误数据。清单由 4 个 8 字节整数构成，共 32 字节；当 `max_file_size < 32` 时写清单会抛出 `ValueError`，`save()` 直接向上传播，且因为失败发生在提交点之前，`load()` 仍会恢复上一次保存的内容。

```python
import zlib


class CorruptStoreError(RuntimeError):
    pass


def _encode_manifest(*fields: int) -> bytes:
    """fields: generation, n_chunks, total_length, checksum."""
    return b"".join(field.to_bytes(INT_SIZE, "big") for field in fields)


def _decode_manifest(data: bytes) -> list[int]:
    return [int.from_bytes(data[i:i + INT_SIZE], "big") for i in range(0, 4 * INT_SIZE, INT_SIZE)]


class ChunkedKVStore(KVStore):
    MANIFEST = "manifest"

    def save(self) -> None:
        """Persists the entire in-memory store to fs, never writing more than fs.max_file_size
        bytes to any single file."""
        self._write_snapshot(self._data)

    def load(self) -> None:
        """Replaces the in-memory store with what fs currently holds."""
        self._data = self._read_snapshot()

    def _write_snapshot(self, data: dict[str, str]) -> None:
        # we write the chunks under a new generation, then the manifest, then we delete
        # a crash before the manifest write: the manifest still names the old generation, which we never touched
        # a crash after it: every chunk the new manifest names is already in place
        old_manifest = self.fs.read(self.MANIFEST)
        generation = 0 if old_manifest is None else _decode_manifest(old_manifest)[0] + 1  # warning: never the live one

        # first the chunks, the serialized bytes sliced at fixed offsets
        blob = _serialize_store(data)
        cap = self.fs.max_file_size or len(blob)  # no cap: a single chunk
        chunks = [blob[i:i + cap] for i in range(0, len(blob), cap)] if blob else []
        chunk_names = [f"chunk_{generation}_{i}" for i in range(len(chunks))]
        for name, chunk in zip(chunk_names, chunks):
            # warning: a cut may fall inside a length header or a character; load() re-joins the chunks before parsing
            self.fs.write(name, chunk)

        # then the commit point: one atomic write switches load() to the new generation
        self.fs.write(self.MANIFEST, _encode_manifest(generation, len(chunks), len(blob), zlib.crc32(blob)))

        # then the cleanup
        # warning: not only the previous generation, interrupted saves leave others
        keep = set(chunk_names)
        for name in self.fs.list():
            if name.startswith("chunk_") and name not in keep:
                self.fs.delete(name)

    def _read_snapshot(self) -> dict[str, str]:
        manifest = self.fs.read(self.MANIFEST)
        if manifest is None:  # nothing was ever saved
            return {}
        generation, n_chunks, total_length, checksum = _decode_manifest(manifest)
        blob = b"".join(self.fs.read(f"chunk_{generation}_{i}") or b"" for i in range(n_chunks))
        if len(blob) != total_length or zlib.crc32(blob) != checksum:  # no crash causes this, only outside damage
            raise CorruptStoreError("chunk contents do not match the manifest")
        return _deserialize_store(blob)
```

<details>
<summary>English Original</summary>

The serialized bytes of Part 1 know nothing about files, and the simplest way to respect the cap is to
keep it that way: serialize first, then slice the byte string at fixed offsets. A key or value longer
than `max_file_size` needs no special case, because the slicing never looks at record boundaries. The price is
that a record can straddle two chunks, so `load()` joins all the chunks first and only then hands the whole byte
string to the `_deserialize_store` of Part 1; parsing chunk by chunk would meet half a length field or half a
character. `save` and `load` are thin wrappers around `_write_snapshot` and `_read_snapshot`, which move a plain
dict to and from the files.

What needs care is the interrupted `save()`. If a save overwrote `chunk_0`, `chunk_1`, … in place,
dying halfway would leave new chunks next to old ones, and `load()` would rebuild a store that never
existed. So every chunk name carries a *generation* number, and a small *manifest* (the metadata file) records which
generation is current, together with its chunk count. `save()` reads the current generation $g$ from
the manifest, writes all its chunks under $g + 1$, then writes the manifest, and only then deletes.
Every call `save()` makes on `fs` is atomic, so a crash falls between two calls, and there are two cases.
Before the manifest write, the manifest still names generation $g$, whose files this save has not touched:
`load()` returns the previous save. After it, every chunk the new manifest names is already in place:
`load()` returns the new save, however far the deletions got. The manifest write is the commit point.

An interrupted save leaves chunk files that no manifest names, and the next save uses the same number
$g + 1$ again. That cannot mislead `load()`, because a save rewrites every chunk its manifest will name
before it commits; but leftovers with higher indices would stay forever, and so would chunks of
generation $g$ if the crash came during the deletions. The cleanup therefore deletes every chunk file
outside the new generation, not only those of generation $g$.

The manifest also stores the length and the CRC-32 of the serialized bytes. No crash can make them
disagree with the chunks; they guard against a chunk that something else deleted or altered, for which
`load()` raises `CorruptStoreError` instead of returning a silently wrong store. The manifest is four
8-byte integers, 32 bytes: with a `max_file_size` below 32 its write raises `ValueError`, which `save()`
lets propagate. That happens before the commit point, so `load()` still returns the previous save.

</details>

### Part 3

本部分为口头讨论，无需写代码；文末代码仅用于标明锁的放置位置。回答应按“竞态分析 → `save()` 的一致性保证 → 锁设计对比与实现”的逻辑展开。

**竞态（race condition）。** `put` 与 `get` 访问内存映射，`save` 读映射并写 `fs`，`load` 读 `fs` 并替换映射：

- **`save` 对 `put`**：`_serialize_store` 遍历映射的同时另一线程向映射插入键。CPython 会抛出 `RuntimeError: dictionary changed size during iteration`；在其他运行时中可能读到撕裂数据甚至崩溃。即便不抛异常，写出的字节也不对应映射在任意单一时刻的状态。
- **`save` 对 `save`**：两个线程同时从清单读到第 $g$ 代，并都向第 $g + 1$ 代写分片，导致分片互相覆盖。最后落盘的清单只描述自身那次保存，却覆盖在两次保存混杂的分片上，下一次 `load()` 将抛出 `CorruptStoreError`。
- **`load` 对 `save`**：`load` 刚从清单选定某一代，`save` 的清理步骤就把该代分片删掉，导致 `load` 读到缺失分片。共享同一个 `fs` 的两个实例或两个进程之间同样存在这一竞态。
- **`get` 或 `put` 对 `load`**：`load` 先构建完整的新字典再通过单次赋值替换 `self._data`，因此读者只会看到旧映射或新映射，绝不会看到填了一半的映射。若某个 `put` 恰好在指针切换前写入旧字典，该写入会被覆盖，这对应合法的线性化顺序（`put` 发生在 `load` 之前）。
- **`put` 对 `put` 或 `get`**：在 CPython 中受 GIL 保护，单个字典操作碰巧是原子的；但这只是实现细节而非语言契约，只能作为补充说明，不能成为省略锁的理由。

**一致性保证。** 一次 `save()` 写出的内容必须是映射在其调用开始与返回之间某一瞬间的完整状态：在 `save()` 调用前已返回的 `put` 必须包含在内，与 `save()` 并发重叠的 `put` 可包含也可不包含，但绝不能写出从未存在过的拼凑状态。

| 设计 | 可以同时运行 | 需要等待 |
| --- | --- | --- |
| 每个方法加同一把锁 | 无 | 所有调用都需等待 `save` 完成全部磁盘操作 |
| 读写锁 | `get` 与 `get`；`get` 与 `save`（`save` 只读映射） | 整个 `save` 期间的 `put` 与 `load`；此外还需防止写者饥饿（starving writers） |
| 先快照，再写 | `get` 与 `put` 均可与 `save` 的文件写入并发执行 | 仅拷贝本身，以内存速度完成，耗时 $O(n)$ |

单锁方案是正确的，也应当作为基准方案最先提出。读写锁在此场景收益有限：`get` 只是一次字典查找，真正耗时的是 `save` 的文件写入，而 `save` 作为读者仍会在整个写盘期间阻塞所有 `put`。先快照再写彻底消除了磁盘 I/O 期间对写请求的阻塞：由于值是不可变的 `str`，在锁内做一次浅拷贝就是严格的一致性快照，序列化和所有 `fs` 调用都在释锁后执行，期间新到的 `put` 自然归入下一次 `save`。

**两把锁与加锁顺序。**

- `_lock`：保护内存映射 `self._data`，仅在内存读写与浅拷贝期间持有，绝不跨任何 `fs` 调用持有。
- `_save_lock`：使 `save` 与 `load` 在“读清单 → 写分片 → 写清单 → 清理”全过程中彼此互斥，既避免并发 `save` 抢占同一代号，也防止清理删掉 `load` 正在读取的分片。
- **固定加锁顺序**：始终先获取 `_save_lock`，再获取 `_lock`，因此不存在线程持有 `_lock` 去等待 `_save_lock` 的情况，杜绝死锁。

```python
import threading


class ThreadSafeKVStore(ChunkedKVStore):
    def __init__(self, fs: FileSystem):
        super().__init__(fs)
        self._lock = threading.Lock()  # guards self._data; never held across a call on fs
        self._save_lock = threading.Lock()  # save and load exclude each other; always taken before self._lock

    def put(self, key: str, value: str) -> None:
        with self._lock:
            super().put(key, value)

    def get(self, key: str) -> str | None:
        with self._lock:
            return super().get(key)

    def save(self) -> None:
        with self._save_lock:  # warning: two saves would both pick generation g + 1 and overwrite each other's chunks
            with self._lock:
                snapshot = dict(self._data)  # strs are immutable, so a shallow copy is a snapshot
            self._write_snapshot(snapshot)  # warning: the map is unlocked here, puts go on during the disk work

    def load(self) -> None:
        with self._save_lock:  # warning: a save's cleanup would delete the chunks this load is about to read
            data = self._read_snapshot()
            with self._lock:
                self._data = data  # we build the whole dict first and swap it in with one assignment
```

<details>
<summary>English Original</summary>

This part is spoken, not coded; the code above only shows where the locks go. The answer is an argument: the
races, then what `save()` promises, then which locks deliver it.

**The races.** `put` and `get` touch the map, `save` reads the map and writes `fs`, `load` reads `fs` and
replaces the map.

- `save` against `put`. `_serialize_store` walks the map while another thread inserts into it. CPython raises
  `RuntimeError: dictionary changed size during iteration`; elsewhere the walk is torn or crashes. Even if nothing
  raised, the bytes would not be the map as it was at any one instant.
- `save` against `save`. Both read generation $g$ from the manifest and both write chunks named for $g + 1$, so
  their chunks overwrite each other. The manifest that lands last describes its own save but sits over a mixture
  of chunks, and the next `load()` raises `CorruptStoreError`.
- `load` against `save`. The cleanup of a `save` deletes the generation that a `load` has just chosen from the
  manifest, and the `load` then reads missing chunks. The same race exists between two instances, or two
  processes, sharing one `fs`.
- `get` or `put` against `load`. `load` builds a new dict and replaces `self._data` in one assignment, so a reader
  sees the old map or the new one, never a half-filled one. A `put` that lands on the old dict just before the
  swap is lost, which is a legal order: the `put` came before the `load`.
- `put` against `put` or `get`. A single dict operation is atomic in CPython because of the GIL. That is an
  implementation detail, not a contract, so it is a footnote and not a reason to skip the lock.

**The promise.** A `save()` writes the map as it was at one instant between its call and its return. A `put`
that returned before the call is in the file, one that overlaps may or may not be, and a state that never
existed is never written.

| Design | Runs at the same time | Waits |
| --- | --- | --- |
| One lock around every method | nothing | every call, for the whole disk work of a `save` |
| Readers-writer lock | `get` with `get`, and with `save`, which only reads the map | `put` and `load` during a whole `save`; the lock must also avoid starving writers |
| Snapshot, then write | `get` and `put` with the file work of a `save` | only the copy itself, $O(n)$ at memory speed |

The single lock is correct, and the first thing to say. The readers-writer lock buys little: `get` is a dict
lookup, the time goes into the file writes of `save`, and as a reader it still keeps every `put` waiting through
all of them. Snapshot-then-write removes that wait. The values are immutable `str`, so a shallow copy made under
the lock is a true snapshot, and the serialization and every `fs` call happen after the lock is released; the
`put` calls that arrive meanwhile belong to the next `save`.

**The locks.** Two. `_lock` guards the map, is held only for in-memory work (the copy included) and never across
a call on `fs`. `_save_lock` makes `save` and `load` exclusive with each other for the whole sequence of reading
the manifest, writing the chunks, writing the manifest and cleaning up: the generation number comes from the
manifest, and the cleanup must not delete what a `load` is reading. The order is fixed, `_save_lock` first and
`_lock` second, so no thread holds `_lock` while waiting for `_save_lock` and there is no deadlock.

</details>

### Part 4

每次 `put` 或 `delete` 向单个日志文件追加一条*记录*（record），`load()` 按顺序重放这些记录。删除必须用独立的记录类型——*墓碑*（tombstone）——表示，而不能写成写入空值，因为 `put(key, "")` 是合法且语义不同的操作。

写到一半的追加会在日志末尾残留坏尾部，因此记录格式采用 `长度 + CRC-32 校验和 + payload` 的布局以可靠检测各类损坏：

- **截断或损坏的长度字段**：当剩余字节数不足记录头，或声明的 `length` 超出剩余字节数（包括长度被破坏成极大值）时，直接判定为不完整记录。
- **字节内容损坏**：长度足够但内容被篡改或清零时，由 CRC-32 校验和拦下。
- **校验和必须同时覆盖长度字段与 payload**：否则 12 个全零字节（撕裂追加的常见产物）会被误判为长度 0 的合法记录（因为 `crc32(b"") == 0`），并在解析空 payload 时抛异常。
- **停止重放并截断坏尾部**：重放遇到第一条坏记录即终止（其后已无法可靠定位记录边界），随后 `load()` 必须截掉坏尾部；否则后续新追加的记录会落在坏尾部之后，永远无法被下一次 `load()` 重放。

`compact()` 为每个当前存活的键写出一条 `PUT` 记录；此时不再需要墓碑，因为新日志里已没有需要被抵消的旧记录。由于 `fs.write` 是原子的，`compact()` 被中断时旧日志会原样保留。

```python
PUT, DELETE = 1, 0
CRC_SIZE = 4
HEADER_SIZE = INT_SIZE + CRC_SIZE  # a record is: payload length, CRC-32, payload


def _encode_record(op: int, key: str, value: str = "") -> bytes:
    payload = bytes([op]) + _encode_str(key) + (_encode_str(value) if op == PUT else b"")
    length = len(payload).to_bytes(INT_SIZE, "big")
    # warning: the checksum covers the length too, else 12 zero bytes pass as a record of length 0
    return length + zlib.crc32(length + payload).to_bytes(CRC_SIZE, "big") + payload


def _read_record(data: bytes, pos: int) -> tuple[int, str, str, int] | None:
    """Returns (op, key, value, end), or None if no complete, checksum-valid record starts at pos."""
    if pos + HEADER_SIZE > len(data):
        return None  # warning: not even a full header remains
    length = int.from_bytes(data[pos:pos + INT_SIZE], "big")
    end = pos + HEADER_SIZE + length
    if end > len(data):
        return None  # warning: cut off mid-record, or a damaged (huge) length
    payload = data[pos + HEADER_SIZE:end]
    checksum = int.from_bytes(data[pos + INT_SIZE:pos + HEADER_SIZE], "big")
    if zlib.crc32(data[pos:pos + INT_SIZE] + payload) != checksum:
        return None  # warning: enough bytes, but not the ones that were written
    op = payload[0]
    key, value_pos = _read_str(payload, 1)
    value = _read_str(payload, value_pos)[0] if op == PUT else ""
    return op, key, value, end


class LogKVStore(KVStore):
    LOG = "log"

    def put(self, key: str, value: str) -> None:
        """Durably records key -> value before returning."""
        self.fs.append(self.LOG, _encode_record(PUT, key, value))  # warning: log first, memory second
        self._data[key] = value

    def delete(self, key: str) -> None:
        """Durably records the removal of key before returning."""
        self.fs.append(self.LOG, _encode_record(DELETE, key))  # a tombstone, since put(key, "") is legal
        self._data.pop(key, None)

    def load(self) -> None:
        """Rebuilds the in-memory store from what fs currently holds."""
        data = self.fs.read(self.LOG) or b""
        store, pos = {}, 0
        # we replay the records in order
        # warning: stop at the first bad record, for good; nothing after it can be located reliably
        while (record := _read_record(data, pos)) is not None:
            op, key, value, pos = record
            if op == PUT:
                store[key] = value
            else:
                store.pop(key, None)
        # warning: cut the bad tail off, or later appends land behind it and are never replayed
        if pos < len(data):
            self.fs.write(self.LOG, data[:pos])
        self._data = store

    def compact(self) -> None:
        """Rewrites what is stored so that its size no longer depends on the history of overwritten
        or deleted keys; a subsequent load() reconstructs the same in-memory store."""
        # we write one put per live key; no tombstone is needed, no older record is left for it to cancel
        # warning: fs.write is atomic, so an interrupted compact() leaves the old log in place
        self.fs.write(self.LOG, b"".join(_encode_record(PUT, key, value) for key, value in self._data.items()))
```

<details>
<summary>English Original</summary>

Each `put` or `delete` appends one *record* to a single log file, and `load()` replays the records in
order. A deletion is a record type of its own (a *tombstone*), not a put of an empty value, because
`put(key, "")` is a legal and different operation.

A torn append leaves a bad tail, and the record layout — length, checksum, payload — has to expose it.
A tail that is too short is caught by comparing the announced length with the bytes actually present; a
length field damaged into a huge number fails the same comparison. A tail that is long enough but wrong
is caught by the CRC-32. The checksum covers the length field as well as the payload: otherwise twelve
zero bytes, a typical torn tail, would pass both checks as a record of length 0 (`crc32(b"") == 0`), and
parsing its empty payload would raise. Replay stops at the first bad record, because nothing after it
can be located reliably. `load()` then cuts the bad tail off; if it stayed, later records would be
appended behind it and no `load()` would ever reach them.

`compact()` writes one put record per live key; tombstones are no longer needed, since the new log holds
no older record for them to cancel. `fs.write` is atomic, so an interrupted `compact()` leaves the old
log in place.

</details>

### 追问

- **真实文件系统上的原子写入**：在真实文件系统上，原地覆盖并非原子操作；与本题 `fs.write` 等价的做法是先写入临时文件、调用 `fsync` 刷盘，再通过原子 `rename` 替换目标文件名；而追加操作同样只有在 `fsync` 之后才真正持久化。
- **变长整数（varint）编码**：若用 varint（每字节存 7 位有效数据）编码长度，短字符串的长度开销可从 8 字节降至 1 字节，代价是解码时需要循环逐字节读取，无法一次切片完成。
- **Bitcask 风格索引**：Bitcask 在内存中仅保存从键到日志文件偏移量的索引，读取值时按偏移去磁盘日志中查找，从而避免要求所有值都能装进内存。
- **跨进程并发**：线程锁无法跨进程生效。跨进程场景需在 `save` 和 `load` 外层加操作系统级文件锁（file lock），或者允许 `load` 遇到缺失分片时重新读取清单重试（Part 2 的原子提交点保证重试安全）。
- **写时复制（copy-on-write）持久化映射**：若底层使用持久化数据结构（persistent map），加锁期间取快照的开销可从 $O(n)$ 降至 $O(1)$。
- **多线程下的日志存储**：Part 4 的日志在多线程环境下需用同一把锁包住“追加日志 + 更新内存映射”两步，确保日志中的顺序与内存映射的更新顺序严格一致。

<details>
<summary>English Original</summary>

- On a real file system, overwriting a file in place is not atomic. The equivalent of this `fs.write`
  is to write a temporary file, `fsync` it and `rename` it over the old name; an append is durable only
  after `fsync`.
- A varint length (7 bits per byte) shrinks the overhead of a short string from 8 bytes to 1, at the
  cost of a decode loop instead of one slice.
- Bitcask keeps only an index from key to file offset in memory and reads values from the log on demand,
  so the values need not fit in RAM.
- Across processes neither lock helps. Use an operating-system file lock around `save` and `load`, or let `load`
  re-read the manifest when a chunk is missing; the commit point of Part 2 makes that retry safe.
- A persistent (copy-on-write) map makes the snapshot $O(1)$ instead of $O(n)$ under the lock.
- The log of Part 4 under threads needs one lock around "append, then update the map", so that the order in
  the log and the order in the map agree.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random
import sys

# --- Part 1: round-trip with adversarial strings ---
WEIRD = ["", "a", "a:b", "a,b", "a=b", "key\nwith\nnewlines", "\x00null\x00byte", "\x00" * 12,
         "emoji \U0001F600 \U0001F4A9", "long" * 5000, "mixed 中文 and English", ":,=\n\x00", "\ud800"]

rng = random.Random(0)
for _ in range(300):
    n = rng.randint(0, len(WEIRD))
    pairs = {k: rng.choice(WEIRD) for k in rng.sample(WEIRD, k=n)}
    fs = FileSystem()
    writer = KVStore(fs)
    for k, v in pairs.items():
        writer.put(k, v)
    writer.save()
    reader = KVStore(fs)
    reader.load()
    assert reader._data == pairs
    assert reader.get("definitely-not-a-key") is None

assert _encode_str("\U0001F600")[:8] == (4).to_bytes(8, "big")     # one code point, four bytes

fs_empty = FileSystem()
assert KVStore(fs_empty).get("x") is None      # nothing put yet
fresh = KVStore(fs_empty)
fresh.put("unsaved", "1")
fresh.load()                                    # nothing ever saved: load() leaves the store empty
assert fresh._data == {}
writer = KVStore(fs_empty)
writer.put("a", "1")
writer.put("b", "2")
writer.save()
other = KVStore(fs_empty)
other.put("a", "3")
other.save()                                    # a later save fully replaces the earlier one
reader = KVStore(fs_empty)
reader.load()
assert reader._data == {"a": "3"}

# a naive delimiter scheme really does fail once a key contains the delimiter
naive_serialize = lambda data: "".join(f"{k}:{v}\n" for k, v in data.items())
def naive_deserialize(text):
    return {line.split(":", 1)[0]: line.split(":", 1)[1] for line in text.splitlines()}
original = {"time:now": "value"}
assert naive_deserialize(naive_serialize(original)) != original

# --- Part 2: round-trip across a range of caps, including the smallest that can work and no cap ---
def saved(fs):
    reader = ChunkedKVStore(fs)
    reader.load()                                # must never raise after a crash
    return reader._data


def needed_files(fs):
    generation, num_chunks, _, _ = _decode_manifest(fs.read("manifest"))
    return {"manifest"} | {f"chunk_{generation}_{i}" for i in range(num_chunks)}


MANIFEST_SIZE = len(_encode_manifest(0, 0, 0, 0))
assert MANIFEST_SIZE == 32
for cap in [MANIFEST_SIZE, MANIFEST_SIZE + 5, 40, 64, 100, 1024, 10_000, None]:
    fs = FileSystem(max_file_size=cap)
    writer = ChunkedKVStore(fs)
    pairs = {}
    for i in range(30):
        k = f"key_{i}_" + "x" * rng.randint(0, 200)
        pairs[k] = rng.choice(WEIRD) if i % 3 == 0 else "y" * rng.randint(0, 300)
        writer.put(k, pairs[k])
    writer.save()
    assert cap is None or all(len(fs.read(name)) <= cap for name in fs.list())
    size = len(_serialize_store(pairs))
    assert len(fs.list()) == 1 + (1 if cap is None else -(-size // cap))      # the manifest plus ceil(size / cap) chunks
    assert saved(fs) == pairs and set(fs.list()) == needed_files(fs)

# a chunk boundary (byte 64) inside the value's length header, which occupies bytes [8 + key_len, 16 + key_len),
# or inside one of the 4-byte characters that follow it
assert 8 + 52 < 64 < 16 + 52 and 16 + 42 + 4 < 64 < 16 + 42 + 8
for key_len in range(30, 60):
    fs = FileSystem(max_file_size=64)
    writer = ChunkedKVStore(fs)
    writer.put("k" * key_len, "\U0001F600" * 3)
    writer.save()
    assert saved(fs) == {"k" * key_len: "\U0001F600" * 3}

for cap in range(MANIFEST_SIZE):                 # too small for the manifest: ValueError, nothing committed
    too_small = FileSystem(max_file_size=cap)
    writer = ChunkedKVStore(too_small)
    writer.put("a", "b")
    try:
        writer.save()
        raise AssertionError("expected ValueError")
    except ValueError:
        pass
    assert saved(too_small) == {}


class Crash(Exception):
    pass


class CrashingFileSystem(FileSystem):
    """The process dies (Crash) just before its mutating call number crash_at, counted from 0."""

    def __init__(self, max_file_size=None):
        super().__init__(max_file_size)
        self.calls, self.crash_at = 0, None

    def _tick(self):
        if self.calls == self.crash_at:
            raise Crash
        self.calls += 1

    def write(self, name, data):
        self._tick()
        super().write(name, data)

    def delete(self, name):
        self._tick()
        super().delete(name)


def try_save(fs, state, crash_at):
    """save() of state from a new instance; returns False if the process died before call crash_at."""
    store = ChunkedKVStore(fs)
    for k, v in state.items():
        store.put(k, v)
    fs.calls, fs.crash_at = 0, crash_at
    try:
        store.save()
        return True
    except Crash:
        return False
    finally:
        fs.crash_at = None


# every crash point of one save, followed by every crash point of the next, followed by a clean save
S0 = {f"k{i}": "v" * 30 for i in range(5)}
S1 = {"big": "z" * 300, "\U0001F600": ""}
S2 = {"tiny": "t"}
chunks_of = lambda state: -(-len(_serialize_store(state)) // 48)
scenarios, first, done1 = 0, 0, False
while not done1:
    second, done2 = 0, False
    while not done2:
        fs = CrashingFileSystem(max_file_size=48)
        assert try_save(fs, S0, None)
        done1 = try_save(fs, S1, first)
        after1 = saved(fs)
        assert after1 == (S1 if first > chunks_of(S1) else S0)     # committed iff the manifest write happened
        done2 = try_save(fs, S2, second)
        after2 = saved(fs)
        assert after2 == (S2 if second > chunks_of(S2) else after1)
        assert not done2 or set(fs.list()) == needed_files(fs)
        assert try_save(fs, S0, None) and saved(fs) == S0
        assert set(fs.list()) == needed_files(fs)                  # leftovers of both crashes are gone
        scenarios, second = scenarios + 1, second + 1
    first += 1
assert scenarios > 100

# damage that no crash can cause is reported, not silently returned
for damage in ["flip", "delete"]:
    fs_corrupt = FileSystem(max_file_size=64)
    victim = ChunkedKVStore(fs_corrupt)
    for i in range(10):
        victim.put(f"k{i}", "v" * 40)
    victim.save()
    if damage == "flip":                         # warning: reaches into the mock to simulate bit rot
        fs_corrupt._files["chunk_0_0"] = bytes([fs_corrupt.read("chunk_0_0")[0] ^ 0xFF]) + fs_corrupt.read("chunk_0_0")[1:]
    else:
        fs_corrupt.delete("chunk_0_1")
    try:
        ChunkedKVStore(fs_corrupt).load()
        raise AssertionError("expected CorruptStoreError")
    except CorruptStoreError:
        pass

# --- Part 3: a put in the middle of a save, or a save inside a save, breaks the unguarded store ---
class LatePut(str):
    """A key that lets another thread's put land in the middle of the serialization pass."""
    target = None

    def encode(self, *args, **kwargs):
        if LatePut.target is not None:
            LatePut.target.put("late", "x")
        return super().encode(*args, **kwargs)


for store_cls, guarded in [(ChunkedKVStore, False), (ThreadSafeKVStore, True)]:
    fs = FileSystem(max_file_size=64)
    store = store_cls(fs)
    store.put(LatePut("a"), "1")
    store.put("b", "2")
    LatePut.target = store
    try:
        store.save()
        raised = False
    except RuntimeError:                         # dictionary changed size during iteration
        raised = True
    LatePut.target = None
    assert raised != guarded
    if guarded:                                  # the put missed this save and belongs to the next one
        assert saved(fs) == {"a": "1", "b": "2"} and store.get("late") == "x"


class InterleavingFS(FileSystem):
    """After the first chunk write it runs hook(): as if another thread's whole call landed right there."""

    def __init__(self, max_file_size=None):
        super().__init__(max_file_size)
        self.hook = None

    def write(self, name, data):
        super().write(name, data)
        if self.hook is not None and name.startswith("chunk_"):
            hook, self.hook = self.hook, None
            hook()


fs = InterleavingFS(max_file_size=64)
store_a, store_b = ChunkedKVStore(fs), ChunkedKVStore(fs)
for i in range(20):
    store_a.put(f"a{i}", "x" * 20)
store_b.put("b", "y" * 200)
fs.hook = store_b.save                           # the whole save of b lands inside the save of a
store_a.save()
try:
    saved(fs)
    raise AssertionError("expected CorruptStoreError")
except CorruptStoreError:                        # a's manifest over chunks of both saves
    pass


def run_inside_save(store, call):
    """Starts call() in another thread right after the first chunk write of store.save(); it must wait."""
    worker = threading.Thread(target=call)

    def hook():
        store.put("b", "y" * 200)                # a put may run during the disk work
        worker.start()
        worker.join(timeout=0.2)
        assert worker.is_alive()                 # a second save, or a load, waits for the first save
    store.fs.hook = hook
    store.save()
    worker.join()


for name in ["save", "load"]:
    fs = InterleavingFS(max_file_size=64)
    store = ThreadSafeKVStore(fs)
    for i in range(20):
        store.put(f"a{i}", "x" * 20)
    run_inside_save(store, getattr(store, name))
    assert saved(fs) == store._data and set(fs.list()) == needed_files(fs)


class RecordingStore(ThreadSafeKVStore):
    """Remembers every snapshot that save() writes, in the order the saves commit."""

    def __init__(self, fs):
        super().__init__(fs)
        self.recorded = []

    def _write_snapshot(self, data):
        self.recorded.append(dict(data))
        super()._write_snapshot(data)


N_WRITERS, N_PUTS, N_SAVES = 4, 1000, 8
fs = FileSystem(max_file_size=1024)
shared = RecordingStore(fs)
failures = []


def write_keys(i):
    for j in range(N_PUTS):
        shared.put(f"w{i}_{j}", str(j))


def save_often():
    try:
        for _ in range(N_SAVES):
            shared.save()
    except Exception as e:
        failures.append(e)


switch_interval = sys.getswitchinterval()
sys.setswitchinterval(1e-6)                      # we force a thread switch every few bytecodes
try:
    threads = [threading.Thread(target=write_keys, args=(i,)) for i in range(N_WRITERS)]
    threads += [threading.Thread(target=save_often) for _ in range(2)]
    for thread in threads:
        thread.start()
    for thread in threads:
        thread.join()
finally:
    sys.setswitchinterval(switch_interval)
assert not failures and len(shared.recorded) == 2 * N_SAVES


def is_point_in_time(snapshot):
    """Writer i puts w<i>_0, w<i>_1, ... in order, so a map as of one instant holds a prefix of each run."""
    for i in range(N_WRITERS):
        n_seen = sum(key.startswith(f"w{i}_") for key in snapshot)
        if any(f"w{i}_{j}" not in snapshot for j in range(n_seen)):
            return False
    return True


assert all(is_point_in_time(snapshot) for snapshot in shared.recorded)
assert saved(fs) == shared.recorded[-1] and set(fs.list()) == needed_files(fs)    # the last commit is on disk, nothing is left over
shared.save()
assert saved(fs) == shared._data and len(shared._data) == N_WRITERS * N_PUTS
reloaded = ThreadSafeKVStore(fs)
reloaded.load()
assert reloaded._data == shared._data

# --- Part 4: replay against a plain dict, a cut at every byte, damaged tails, compaction ---
SMALL = [w for w in WEIRD if len(w) < 50]
fs_log = FileSystem()
log_writer = LogKVStore(fs_log)
model, states, ends = {}, [{}], [0]              # states[n] / ends[n]: the store / the log size after n operations
for _ in range(40):
    key = rng.choice(SMALL)
    if rng.random() < 0.3:
        log_writer.delete(key)
        model.pop(key, None)
    else:
        model[key] = rng.choice(SMALL)
        log_writer.put(key, model[key])
    assert log_writer._data == model
    states.append(dict(model))
    ends.append(len(fs_log.read("log")))
full_log = fs_log.read("log")


def recover(log_bytes):
    fs = FileSystem()
    fs._files["log"] = log_bytes                 # warning: reaches into the mock to plant what a crash left
    store = LogKVStore(fs)
    store.load()
    return store, fs


assert recover(b"")[0]._data == {} and LogKVStore(FileSystem()).get("x") is None
for cut in range(len(full_log) + 1):
    n = max(i for i in range(len(ends)) if ends[i] <= cut)         # complete records before the cut
    store, fs = recover(full_log[:cut])
    assert store._data == states[n], cut
    store.put("after", "recovery")                                  # must survive the next load()
    reloaded = LogKVStore(fs)
    reloaded.load()
    assert reloaded._data == {**states[n], "after": "recovery"}, cut

for i in range(ends[-2], len(full_log)):         # the last record, damaged: one byte flipped, or zeroed from byte i on
    flipped = full_log[:i] + bytes([full_log[i] ^ 0xFF]) + full_log[i + 1:]
    assert recover(flipped)[0]._data == states[-2], i
    zeroed = full_log[:i] + bytes(len(full_log) - i)
    assert zeroed == full_log or recover(zeroed)[0]._data == states[-2], i
huge = full_log[:ends[-2]] + b"\xff" * 8 + full_log[ends[-2] + 8:]  # the last length field reads 2**64 - 1
assert recover(huge)[0]._data == states[-2]
assert zlib.crc32(b"") == 0
for n in range(1, 40):                           # zero-filled or random garbage after the last complete record
    for tail in [bytes(n), bytes(rng.randrange(256) for _ in range(n))]:
        store, fs = recover(full_log + tail)
        assert store._data == states[-1] and fs.read("log") == full_log

# compaction: same store, size independent of the history, and an interrupted compact() loses nothing
fs_compact = CrashingFileSystem()
compactor = LogKVStore(fs_compact)
for i in range(50):
    compactor.put("x", str(i))
compactor.put("y", "keep")
compactor.delete("y")
compactor.put("", "")
size_before = len(fs_compact.read("log"))
fs_compact.crash_at = fs_compact.calls
try:
    compactor.compact()
    raise AssertionError("expected Crash")
except Crash:
    pass
assert len(fs_compact.read("log")) == size_before
fs_compact.crash_at = None
compactor.compact()
direct = LogKVStore(FileSystem())
direct.put("x", "49")
direct.put("", "")
assert fs_compact.read("log") == direct.fs.read("log") and fs_compact.list() == ["log"]
verifier = LogKVStore(fs_compact)
verifier.load()
assert verifier._data == {"x": "49", "": ""}
```

</details>

</details>
