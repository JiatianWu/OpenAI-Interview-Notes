# Durable KV Store: Custom Serialization

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding | ★★★★☆ | Medium | SWE · Infra Eng | serialization, persistence, parsing, storage, fault-tolerance, concurrency | 4 parts |
<!-- meta:end -->

## Problem

`FileSystem` is an in-memory stand-in for a disk: a store of named byte blobs that outlives every
store object built on it, so a new process is modelled by a new instance constructed on the same `fs`.
Every part uses it as given, unmodified. On top of it, a *key-value store* lets a caller associate
string keys with string values in memory and persist them, so that a new instance can recover exactly
the same mapping. Keys and values are arbitrary `str`: any length, including the empty string, and any
characters — delimiter-like characters such as `:`, `,`, `=`, newlines, the null character, and
characters outside the Basic Multilingual Plane such as emoji must all round-trip unchanged. Neither
`json` nor `pickle`, nor any other ready-made serialization module, may be used; `str.encode`,
`bytes.decode`, `int.to_bytes` and `int.from_bytes` are allowed.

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

### Part 1 — Basic durable store

Implement `KVStore`. `save()` persists the entire in-memory mapping to `fs`; a fresh `KVStore`
constructed on the same `fs` must, after `load()`, have `get` return exactly what was `put` before
that `save()`. `get` returns `None` for a key that has no value, and `load()` leaves the store empty
if nothing was ever saved to `fs`. A later `save()` fully replaces an earlier one: after it, `load()`
reproduces only the mapping that the later call saved.

Conversion between a 32-bit integer and its four bytes, in both directions, may be supplied as a pair of
ready-made helpers; `int.to_bytes` and `int.from_bytes` do that job here, and a length stored in 4 bytes is
enough for any string shorter than 4 GiB.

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

For example, after

```py
fs = FileSystem()
store = KVStore(fs)
store.put("time:now", "12:00")
store.put("", "empty key")
store.put("emoji", "🙂\n")
store.save()
```

a new `KVStore(fs)` on which `load()` is called must return `"12:00"` for `"time:now"`, `"empty key"`
for `""`, `"🙂\n"` for `"emoji"`, and `None` for any other key.

### Part 2 — Size-capped files and interrupted saves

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

For example, with `max_file_size=1024` and enough key-value pairs that the store takes several kilobytes,
`save()` must produce more than one chunk file, none longer than 1024 bytes, and `load()` on a fresh
`ChunkedKVStore(fs)` must still return every pair unchanged, even when a chunk boundary falls inside a length
field or in the middle of a value.

### Part 3 — Thread safety (discussed, not coded)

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

### Part 4 — Append-only log with crash recovery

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

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming first: which `fs` calls are atomic, since that decides what a crash can leave
behind, and that `get` on a missing key returns `None` rather than raising.

### Part 1

**Why not a delimiter.** A format such as `key + ":" + value + "\n"` is ambiguous as soon as a key or value
contains the delimiter, and the example already does: the key `"time:now"` with the value `"12:00"` is written as
`time:now:12:00` and reads back as the key `"time"` with the value `"now:12:00"`, and the newline at the end of
`"🙂\n"` would end its record early. Escaping fixes that in principle, but only if the escape character is itself
escaped everywhere it occurs, which is easy to get subtly wrong.

**Length-prefixed strings.** A *length-prefixed* encoding removes the problem. `_encode_str` writes the number of
bytes of the string as a fixed 8-byte (`INT_SIZE`) big-endian integer, then the bytes themselves; `_read_str` reads
that length at `pos` and takes exactly that many bytes after it. Reading never searches the data for a separator,
so no byte sequence is forbidden inside a string. The length counts the bytes of the UTF-8 encoding, not the
characters: `"🙂\n"` is two characters but five bytes. The `surrogatepass` error handler lets through a lone
surrogate such as `"\ud800"`, which a Python `str` may hold and strict UTF-8 refuses to encode. 4 bytes, the width
of a 32-bit conversion helper, would do for strings shorter than 4 GiB.

**The store.** `_serialize_store` writes each pair as its key followed by its value, and `_deserialize_store`
reads two strings at a time until `pos` reaches the end. The example store takes 80 bytes, where `[n]` stands for
the length `n` in 8 bytes:

```text
bytes  0-15   key    [8] time:now
bytes 16-28   value  [5] 12:00
bytes 29-36   key    [0]
bytes 37-53   value  [9] empty key
bytes 54-66   key    [5] emoji
bytes 67-79   value  [5] 🙂\n
```

**`save` and `load`.** `save` writes these bytes to the file `store` with one `fs.write`, which replaces the whole
file, so a later save fully replaces an earlier one. If nothing was ever saved, `load` finds no file and leaves
the store empty.

```python
INT_SIZE = 8  # every integer we store (string length, record length, manifest field) is 8 bytes, big-endian


def _encode_str(s: str) -> bytes:
    """Encodes s as an INT_SIZE-byte big-endian UTF-8 byte length followed by its bytes."""
    # we put the byte length in front of the string, so reading never searches the data for a separator
    raw = s.encode("utf-8", "surrogatepass")  # warning: a str may hold a lone surrogate such as "\ud800"
    return len(raw).to_bytes(INT_SIZE, "big") + raw  # warning: the length counts bytes, len(s) would count code points


def _read_str(data: bytes, pos: int) -> tuple[str, int]:
    """Decodes the string that starts at pos. Returns it and the position right after it."""
    length = int.from_bytes(data[pos:pos + INT_SIZE], "big")
    start = pos + INT_SIZE
    return data[start:start + length].decode("utf-8", "surrogatepass"), start + length


def _serialize_store(data: dict[str, str]) -> bytes:
    """Encodes every (key, value) pair in data back-to-back as length-prefixed strings."""
    return b"".join(_encode_str(key) + _encode_str(value) for key, value in data.items())


def _deserialize_store(blob: bytes) -> dict[str, str]:
    """Decodes a blob produced by _serialize_store back into a dict of key-value pairs."""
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

### Part 2

**Slicing the bytes.** The serialized bytes of Part 1 know nothing about files, and the simplest way to respect
the cap is to keep it that way: serialize first, then slice the byte string at fixed offsets. A key or value
longer than `max_file_size` needs no special case, because the slicing never looks at record boundaries. The
price is that a record can straddle two chunks, so `load()` joins all the chunks first and only then hands the
whole byte string to the `_deserialize_store` of Part 1; parsing chunk by chunk would meet half a length field or
half a character. With `max_file_size=64`, the 80 bytes of the example become two chunks, bytes 0–63 and bytes
64–79, and the cut falls inside the key `"emoji"` (bytes 62–66). `save` and `load` are thin wrappers around
`_write_snapshot` and `_read_snapshot`, which move a plain dict to and from the files.

**Generations and the manifest.** What needs care is the interrupted `save()`. If a save overwrote `chunk_0`,
`chunk_1`, … in place, dying halfway would leave new chunks next to old ones, and `load()` would rebuild a store
that never existed. So every chunk name carries a *generation* number, `chunk_<generation>_<index>`, and a small
*manifest* (the metadata file) records which generation is current, together with its chunk count.
`_write_snapshot` works in three steps:

1. Read the current generation $g$ from the manifest and write all the chunks under generation $g + 1$ (under
   generation 0 if there is no manifest yet).
2. Write the manifest, which from then on names generation $g + 1$.
3. Delete every chunk file that the new manifest does not name.

**The commit point.** Every call `save()` makes on `fs` is atomic, so a crash falls between two calls, and there
are two cases:

- before the manifest write, the manifest still names generation $g$, whose files this save has not touched, so
  `load()` returns the previous save;
- after it, every chunk the new manifest names is already in place, so `load()` returns the new save, however
  far the deletions got.

The manifest write is the *commit point*. Continuing the example, a second save after `put("time:now", "12:30")`
makes the calls below; the last column is what `load()` on a new instance returns if the process dies right after
the call.

```text
fs call            files afterwards                                         load() after a crash
(before the save)  manifest(gen 0) chunk_0_0 chunk_0_1                      first save
write chunk_1_0    manifest(gen 0) chunk_0_0 chunk_0_1 chunk_1_0            first save
write chunk_1_1    manifest(gen 0) chunk_0_0 chunk_0_1 chunk_1_0 chunk_1_1  first save
write manifest     manifest(gen 1) chunk_0_0 chunk_0_1 chunk_1_0 chunk_1_1  second save
delete chunk_0_0   manifest(gen 1) chunk_0_1 chunk_1_0 chunk_1_1            second save
delete chunk_0_1   manifest(gen 1) chunk_1_0 chunk_1_1                      second save
```

**Leftovers.** An interrupted save leaves chunk files that no manifest names, and the next save uses the same
number $g + 1$ again. That cannot mislead `load()`, because a save rewrites every chunk its manifest will name
before it commits. But if the interrupted save wrote more chunks than the next one, its chunks with the higher
indices are never overwritten, and chunks of generation $g$ stay behind if the crash came during the deletions.
This is why step 3 deletes every chunk file that the new manifest does not name, not only those of generation $g$.

**Checksum and the smallest cap.** The manifest also stores the length and the CRC-32 of the serialized bytes. No
crash can make them disagree with the chunks; they guard against a chunk that something else deleted or altered,
for which `load()` raises `CorruptStoreError` instead of returning a silently wrong store. The manifest is four
8-byte integers, 32 bytes: with a `max_file_size` below 32 its write raises `ValueError`, which `save()` lets
propagate. That happens before the commit point, so `load()` still returns the previous save.

```python
import zlib


class CorruptStoreError(RuntimeError):
    pass


def _encode_manifest(*fields: int) -> bytes:
    """fields: generation, n_chunks, total_length, checksum."""
    return b"".join(field.to_bytes(INT_SIZE, "big") for field in fields)


def _decode_manifest(data: bytes) -> list[int]:
    """Unpacks a manifest into [generation, n_chunks, total_length, checksum]."""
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
        """Writes data as new-generation chunks, commits the manifest atomically, and deletes old chunks."""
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
        """Reassembles and decodes the current manifest's chunks, or {} if nothing was saved;
        raises CorruptStoreError if length or checksum mismatches."""
        manifest = self.fs.read(self.MANIFEST)
        if manifest is None:  # nothing was ever saved
            return {}
        generation, n_chunks, total_length, checksum = _decode_manifest(manifest)
        blob = b"".join(self.fs.read(f"chunk_{generation}_{i}") or b"" for i in range(n_chunks))
        if len(blob) != total_length or zlib.crc32(blob) != checksum:  # no crash causes this, only outside damage
            raise CorruptStoreError("chunk contents do not match the manifest")
        return _deserialize_store(blob)
```

### Part 3

This part is spoken, not coded; the code at the end only shows where the locks go. The answer is an argument: the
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
        """Snapshots self._data under _lock and persists it to fs under _save_lock without blocking put/get."""
        with self._save_lock:  # warning: two saves would both pick generation g + 1 and overwrite each other's chunks
            with self._lock:
                snapshot = dict(self._data)  # strs are immutable, so a shallow copy is a snapshot
            self._write_snapshot(snapshot)  # warning: the map is unlocked here, puts go on during the disk work

    def load(self) -> None:
        """Reads the snapshot from fs under _save_lock and swaps it into self._data under _lock."""
        with self._save_lock:  # warning: a save's cleanup would delete the chunks this load is about to read
            data = self._read_snapshot()
            with self._lock:
                self._data = data  # we build the whole dict first and swap it in with one assignment
```

### Part 4

**Records.** Each `put` or `delete` appends one *record* to a single log file, and `load()` replays the records
in order. `_encode_record` lays a record out as the length of its payload (8 bytes), a CRC-32 checksum (4 bytes)
and the payload: one byte for the operation, `PUT` or `DELETE`, then the key and, for a put, the value, each
encoded as in Part 1. A record's size depends only on its key and value, so the cost of `put` and `delete` does
not grow with the log; both append first and change the map second, so the map never shows an operation that the
log does not hold. A deletion is a record type of its own (a *tombstone*), not a put of an empty value, because
`put(key, "")` is a legal and different operation.

**Detecting a torn tail.** A crash in the middle of `fs.append` leaves the log ending in a fragment of the record
being appended, possibly damaged. `_read_record` returns `None` instead of a record when:

- fewer than `HEADER_SIZE` = 12 bytes are left, so not even the length and the checksum are complete;
- the length in the header reaches past the end of the data, because the record was cut off or its length field
  was damaged into a huge number;
- all the bytes are there, but the CRC-32 does not match them, because the fragment is long enough but damaged.

The checksum covers the length field as well as the payload: otherwise twelve zero bytes, a typical torn tail,
would pass all three checks as a record of length 0 (`crc32(b"") == 0`), and parsing its empty payload would
raise.

**Replay.** `load()` reads records from `pos = 0`, applies each one to a new dict and moves `pos` to the record's
end. It stops for good at the first `None`, because nothing after a bad record can be located reliably. Then it
cuts the bad tail off by rewriting the log as `data[:pos]`: if the tail stayed, later records would be appended
behind it and no `load()` would ever reach them. Say the log holds three records and the process died 20 bytes
into appending a fourth, the 38-byte record of `put("", "empty key")`:

```text
pos = 0    a record of 42 bytes: PUT "time:now" "12:00"
pos = 42   a record of 39 bytes: PUT "emoji" "🙂\n"
pos = 81   a record of 29 bytes: DELETE "time:now"
pos = 110  20 bytes left, but the header announces 12 + 26 = 38: None, the replay stops
```

`load()` rewrites the log as its first 110 bytes, and the store is `{"emoji": "🙂\n"}`.

**Cost of a replay.** Each record is parsed once, and only its own bytes are sliced out of `data`, so the replay
takes time linear in the size of the log, $O(N)$ for $N$ records. Cutting each record off the front of `data`
instead would copy the rest of the log every time, $O(N^2)$ in total.

**`compact()`** writes one put record per live key; tombstones are no longer needed, since the new log holds no
older record for them to cancel. `fs.write` is atomic, so an interrupted `compact()` leaves the old log in place.

```python
PUT, DELETE = 1, 0
CRC_SIZE = 4
HEADER_SIZE = INT_SIZE + CRC_SIZE  # a record is: payload length, CRC-32, payload


def _encode_record(op: int, key: str, value: str = "") -> bytes:
    """Encodes a PUT or DELETE log record as payload length, CRC-32 checksum, and payload bytes."""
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

### Follow-ups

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

<details>
<summary>Checks (runnable)</summary>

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
