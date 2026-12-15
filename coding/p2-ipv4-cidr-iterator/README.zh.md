# IPv4 / CIDR 迭代器

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE | bit-manipulation, iterator, string | 6 个部分 + 附加题 |
<!-- meta:end -->

## 题目

IPv4 地址写作由点分隔的四个十进制段 `"a.b.c.d"`。每段取值在 `0` 到 `255` 之间，且不能带前导零（值为 `0` 时仅写作单个 `0`）——因此 `"1.2.3.4"` 和 `"0.0.0.0"` 合法，而 `"1.2.03.4"` 和 `"1.2.00.4"` 不合法。每个地址对应一个 32 位整数 $a \cdot 2^{24} + b \cdot 2^{16} + c \cdot 2^{8} + d$，地址的大小关系与迭代顺序均由此整数决定：`0.0.0.0` 最小，`255.255.255.255` 最大。

本题各部分的组织与异常处理约定如下：

- **类与函数**：Part 1 到 Part 5 围绕同一个类 `IPV4Iterator` 逐步扩展构造函数与迭代行为；Part 6 实现支持 IPv6 的同名接口类 `IPV6Iterator`；Part 7 为独立函数 `cidr_cover`。
- **非法参数校验**：若构造函数收到的 `ip_or_cidr` 不能按点恰好分成四段、某段格式不符合上述要求、或某段数值大于 `255`，均抛出 `ValueError`。本题所有部分的非法参数一律抛出 `ValueError`，因此同时违反多条规则的输入可由最先执行的检查项直接拒绝。

<details>
<summary>English Original</summary>

An IPv4 address is written as four decimal segments separated by dots, `"a.b.c.d"`. Each segment is
between `0` and `255`, and is written without a leading zero unless the segment is exactly `0` — so
`"1.2.3.4"` and `"0.0.0.0"` are valid, `"1.2.03.4"` and `"1.2.00.4"` are not. Such an address
corresponds to the 32-bit integer $a \cdot 2^{24} + b \cdot 2^{16} + c \cdot 2^{8} + d$, and addresses
are ordered, and iterated, by this integer: `0.0.0.0` is the smallest possible address and
`255.255.255.255` is the largest. Implement Parts 1 to 5 as one class, `IPV4Iterator`, where
each part extends the constructor and the iteration behaviour of the one before it; Part 6 asks for the
same interface over IPv6 addresses, as a second class, `IPV6Iterator`; Part 7 is a separate function.
If the constructor's argument `ip_or_cidr` does not split into exactly four such segments, or a segment is
not written in the form above, or a segment's value exceeds `255`, the constructor raises `ValueError`.
Every invalid argument in every part raises `ValueError`, so an input that breaks several rules at once
may be rejected by whichever check runs first.

</details>

### Part 1 —— 正向迭代

`ip_or_cidr` 是不带 `/` 的裸地址（带 `/` 的写法到 Part 3 才加入）。迭代按数值递增的顺序产生地址，每次调用产生一个：从 `ip_or_cidr` 开始，到 `255.255.255.255` 为止，两端都包含。之后再调用就抛出 `StopIteration`。如果 `ip_or_cidr` 本身就是 `"255.255.255.255"`，就只产生这一个地址。

```py
class IPV4Iterator:
    def __init__(self, ip_or_cidr: str) -> None:
        """ip_or_cidr must be a bare address "a.b.c.d". Raises ValueError if it is not a valid
        address."""

    def __iter__(self) -> "IPV4Iterator": ...

    def __next__(self) -> str:
        """Returns the next address, starting from (and including) ip_or_cidr, in increasing
        numeric order, up to and including 255.255.255.255. Raises StopIteration afterwards."""
```

示例（从 `192.0.2.254` 开始）：

```text
call 1: 192.0.2.254
call 2: 192.0.2.255
call 3: 192.0.3.0    # 最后一段超过 255，向前一段进位
call 4: 192.0.3.1
```

<details>
<summary>English Original</summary>

`ip_or_cidr` is a bare address (no `/`, that is Part 3's addition). Iterating produces addresses in
increasing numeric order, one per call, starting from (and including) `ip_or_cidr`, up to and including
`255.255.255.255`; after that, further calls raise `StopIteration`. If `ip_or_cidr` is already
`"255.255.255.255"`, exactly that one address is produced.

Example, starting from `192.0.2.254`:

```text
call 1: 192.0.2.254
call 2: 192.0.2.255
call 3: 192.0.3.0    # the last segment overflowed 255, carrying into the segment before it
call 4: 192.0.3.1
```

</details>

### Part 2 —— 反向迭代

构造函数新增参数 `reverse: bool = False`。`reverse=False` 时行为和 Part 1 相同。`reverse=True` 时，迭代按数值递减的顺序产生地址：从 `ip_or_cidr` 开始，到 `0.0.0.0` 为止，两端都包含。之后再调用就抛出 `StopIteration`。如果 `ip_or_cidr` 本身就是 `"0.0.0.0"`，就只产生这一个地址。

```py
class IPV4Iterator:
    def __init__(self, ip_or_cidr: str, reverse: bool = False) -> None:
        """reverse=False keeps Part 1's behaviour. reverse=True walks backward from (and
        including) ip_or_cidr, in decreasing numeric order, down to and including 0.0.0.0."""
```

示例（从 `192.0.2.1` 开始，`reverse=True`）：

```text
call 1: 192.0.2.1
call 2: 192.0.2.0
call 3: 192.0.1.255   # 向前一段借位
call 4: 192.0.1.254
```

<details>
<summary>English Original</summary>

Add `reverse: bool = False`. With `reverse=True`, iterating produces addresses in decreasing numeric
order, starting from (and including) `ip_or_cidr`, down to and including `0.0.0.0`; after that, further
calls raise `StopIteration`. If `ip_or_cidr` is already `"0.0.0.0"`, exactly that one address is
produced.

Example, starting from `192.0.2.1` with `reverse=True`:

```text
call 1: 192.0.2.1
call 2: 192.0.2.0
call 3: 192.0.1.255   # borrowed from the segment before it
call 4: 192.0.1.254
```

</details>

### Part 3 —— 限制在 CIDR 块内

现在 `ip_or_cidr` 也可以写作 `"a.b.c.d/prefix"`，表示一个 *CIDR 块*。`prefix` 是 `0` 到 `32` 之间的整数，同样不能带前导零；格式不合法或超出 `0` 到 `32` 范围时，构造函数抛出 `ValueError`。

将地址视作 32 位整数，将其低 `32 - prefix` 位清零即得到该块的*网络地址*（network address），将网络地址的这些低位全部置 1 即得到*广播地址*（broadcast address）；等价地说，网络地址就是地址与前 `prefix` 位全为 1 的*子网掩码*（mask）按位与的结果。CIDR 块包含从网络地址到广播地址之间的全部地址（含两端）。输入地址必位于块内，但不必是网络地址：例如 `203.0.113.100/28` 表示地址块 `203.0.113.96`–`203.0.113.111`。

带前缀时，无论输入的是块内哪个地址，迭代都覆盖整个块：正向从网络地址开始、产出广播地址后停止；反向从广播地址开始、产出网络地址后停止。裸地址（Part 1、Part 2）仍从其自身开始。

示例（`203.0.113.100/28`，对应块 `203.0.113.96`–`203.0.113.111`）：

```text
forward: 203.0.113.96, 203.0.113.97, ..., 203.0.113.111     （16 个地址，从网络地址到广播地址）
reverse: 203.0.113.111, 203.0.113.110, ..., 203.0.113.96     （16 个地址，从广播地址到网络地址）
```

特殊前缀示例：

- `/32` 块只含单个地址：`IPV4Iterator("198.51.100.77/32")` 只产出 `"198.51.100.77"`；
- `/31` 块含两个地址：`IPV4Iterator("198.51.100.17/31")` 依次产出 `"198.51.100.16"`、`"198.51.100.17"`；
- `/0` 块覆盖整个地址空间：`IPV4Iterator("10.20.30.40/0")` 正向从 `"0.0.0.0"` 走到 `"255.255.255.255"`，反向则相反。

<details>
<summary>English Original</summary>

`ip_or_cidr` may now be `"a.b.c.d/prefix"`, a *CIDR block*: `prefix` is an integer from `0` to `32`,
written with the same no-leading-zero rule as a segment; if it is not written in this form, or its
value is outside `0`-`32`, the constructor raises `ValueError`. Given the address's 32-bit integer and
`prefix`, the block's *network address* is that integer with its low `32 - prefix` bits cleared, and its
*broadcast address* is the network address with those same low bits set (equivalently, the network
address is the bitwise AND of the address with the *mask* that has `prefix` leading one bits); the block
is every address from the network address to the broadcast address, inclusive of both. The given address
always lies inside the block but need not be its network address: `203.0.113.100/28` is the block
`203.0.113.96`–`203.0.113.111`. With a prefix, iteration covers the whole block, whatever address was
given: forward starts at the network address and stops after the broadcast address (inclusive); reverse
starts at the broadcast address and stops after the network address (inclusive). A bare address, as in
Parts 1 and 2, still starts at itself. A `/32` block holds exactly one address, `ip_or_cidr` itself. A `/0`
block is the entire address space: forward runs from `0.0.0.0` to `255.255.255.255`, reverse the other way.

Example, `203.0.113.100/28`, the block `203.0.113.96`–`203.0.113.111`:

```text
forward: 203.0.113.96, 203.0.113.97, ..., 203.0.113.111     (16 addresses, network address to broadcast address)
reverse: 203.0.113.111, 203.0.113.110, ..., 203.0.113.96     (16 addresses, broadcast address to network address)
```

Special prefixes: `IPV4Iterator("198.51.100.77/32")` produces only `"198.51.100.77"`.
`IPV4Iterator("198.51.100.17/31")` produces `"198.51.100.16"` then `"198.51.100.17"`.
`IPV4Iterator("10.20.30.40/0")` starts at `"0.0.0.0"` and, forward, does not stop until
`"255.255.255.255"`.

</details>

### Part 4 —— 步长

构造函数新增参数 `step: int = 1`，要求为正整数（`step <= 0` 时抛出 `ValueError`）。

每次调用 `__next__` 使当前位置沿 `reverse` 指定的方向移动 `step` 个地址；产出的第一个地址仍由遍历起点决定（见 Part 3），不受 `step` 影响。一旦*下一个*待产出地址超出允许范围（整个地址空间 `0.0.0.0`–`255.255.255.255`，或 Part 3 的 CIDR 块），迭代即刻停止——当 `step > 1` 时，单步可能直接跨过边界而不落在边界上，但绝不产出越界地址。

```py
class IPV4Iterator:
    def __init__(self, ip_or_cidr: str, reverse: bool = False, step: int = 1) -> None:
        """step is the number of addresses __next__ advances by on each call, in the direction
        reverse selects. Raises ValueError if step <= 0."""
```

例如，块 `203.0.113.16/28`（网络地址 `203.0.113.16`，广播地址 `203.0.113.31`），`step=3`：

```text
203.0.113.16, 203.0.113.19, 203.0.113.22, 203.0.113.25, 203.0.113.28, 203.0.113.31
# 下一个候选地址会是 203.0.113.34，已经超过广播地址 -> StopIteration
```

同一个块写成 `203.0.113.30/28`，参数为 `reverse=True, step=4`：

```text
203.0.113.31, 203.0.113.27, 203.0.113.23, 203.0.113.19
# 下一个候选地址会是 203.0.113.15，已经低于网络地址 203.0.113.16 -> StopIteration
```

`IPV4Iterator("203.0.113.16/28", step=0)` 抛出 `ValueError`。

<details>
<summary>English Original</summary>

Add `step: int = 1`. `step` must be a positive integer; `step <= 0` raises `ValueError`. Each call to
`__next__` moves the current position `step` addresses in the direction `reverse` selects; the first
address produced is still the one the walk starts at (Part 3), unaffected by `step`. Iteration stops as soon as the
*next* address to produce would fall outside the allowed range (`0.0.0.0`–`255.255.255.255`, or the CIDR
block from Part 3) — a `step` greater than `1` can jump past that boundary without ever landing on it
exactly, and no address beyond it is ever produced.

Example, block `203.0.113.16/28` (network `203.0.113.16`, broadcast `203.0.113.31`), `step=3`:

```text
203.0.113.16, 203.0.113.19, 203.0.113.22, 203.0.113.25, 203.0.113.28, 203.0.113.31
# the next candidate would be 203.0.113.34, past the broadcast address -> StopIteration
```

Same block, given as `203.0.113.30/28`, with `reverse=True, step=4`:

```text
203.0.113.31, 203.0.113.27, 203.0.113.23, 203.0.113.19
# the next candidate would be 203.0.113.15, below the network address 203.0.113.16 -> StopIteration
```

`IPV4Iterator("203.0.113.16/28", step=0)` raises `ValueError`.

</details>

### Part 5 —— 批量读取

新增方法 `next_batch(size: int) -> list[str]`。它从当前位置起返回至多 `size` 个地址，等价于连续调用 `size` 次 `__next__` 并收集为列表，但永远不抛出 `StopIteration`：剩余不足 `size` 个时只返回剩余地址，已耗尽时返回空列表 `[]`。

`size` 必须是非负整数，`size < 0` 时抛出 `ValueError`。当 `size == 0` 时，无论迭代器是否已耗尽，均直接返回 `[]`，既不抛异常也不移动当前位置。

```py
class IPV4Iterator:
    def next_batch(self, size: int) -> list[str]:
        """Returns up to size addresses from the current position, in the same order __next__
        would produce them. Returns fewer than size once fewer remain, [] once none remain.
        Raises ValueError if size < 0."""
```

示例（块 `203.0.113.16/28`，共 16 个地址 `203.0.113.16`–`203.0.113.31`）：

```text
it = IPV4Iterator("203.0.113.16/28")
it.next_batch(5)    -> ["203.0.113.16", "203.0.113.17", "203.0.113.18", "203.0.113.19", "203.0.113.20"]
it.next_batch(100)  -> 剩下的 11 个地址，最后一个是 "203.0.113.31"
it.next_batch(5)    -> []
```

<details>
<summary>English Original</summary>

Add `next_batch(size: int) -> list[str]`. It returns up to `size` addresses starting at the current
position, equivalent to `size` consecutive `__next__` calls collected into a list, except that it never
raises `StopIteration` itself: once the iterator would be exhausted it simply returns fewer than `size`
addresses, and an empty list once no addresses remain at all. `size` must be a non-negative integer;
`size < 0` raises `ValueError`. `size == 0` always returns `[]` without raising and without moving the
current position, regardless of whether the iterator is exhausted.

Example, block `203.0.113.16/28` (16 addresses, `203.0.113.16`–`203.0.113.31`):

```text
it = IPV4Iterator("203.0.113.16/28")
it.next_batch(5)    -> ["203.0.113.16", "203.0.113.17", "203.0.113.18", "203.0.113.19", "203.0.113.20"]
it.next_batch(100)  -> the remaining 11 addresses, ending with "203.0.113.31"
it.next_batch(5)    -> []
```

</details>

### Part 6 —— IPv6

IPv6 地址是一个 128 位整数，写作由冒号分隔的八个 16 位*组*（group）。每组由 1 到 4 个十六进制数字构成（`0`–`9`、`a`–`f`、`A`–`F`，不区分大小写且允许前导零），例如 `2001:0DB8:0:0:0:0:0:1`。最左边的组占据最高 16 位；地址大小与迭代顺序均由 128 位整数值决定，`::`（全零）最小，`ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff` 最大。

地址允许采用*压缩*（compressed）写法：符号 `::` 代表一个或多个连续全零组，补足总计八组。`::` 最多出现一次，可位于开头、结尾或中间（`::1`、`1::`、`1::2` 及单独的 `::`）。由于 `::` 至少省略一组，其两侧合计至多写出七组；不含 `::` 时必须恰好写出八组。以下写法均属非法：

- 点分十进制 IPv4 形式或内嵌 IPv4 尾部；
- 区域标识（zone id，如 `%eth0`）、方括号、正负号、空白字符；
- 超过四位的组，或空组（如 `:1::2`、`1::2:`、`:::`）；
- 出现不止一次 `::`，或已有八个显式组时仍携带 `::`。

迭代器产生的每个地址都写成*规范*（canonical）形式（RFC 5952）：

- 十六进制数字用小写；
- 每组不带前导零，零组写成 `0`；
- 两个或更多零组连在一起构成一段，只把最长的一段换成 `::`；有几段同样最长时，换最左边的一段；
- 单独一个零组永远不换成 `::`。

```text
2001:0db8:0000:0000:0001:0000:0000:0001  ->  2001:db8::1:0:0:1    # 两段连续零组长度都是 2：换最左边的一段
2001:db8:0:0:1:0:0:0                     ->  2001:db8:0:0:1::     # 长度为 3 的一段更长
2001:db8:0:1:0:1:1:1                     ->  2001:db8:0:1:0:1:1:1 # 单独一个零组仍写成 0
0:0:0:0:0:0:0:0 -> ::      0:0:0:0:0:0:0:1 -> ::1      1:0:0:0:0:0:0:0 -> 1::
```

`IPV6Iterator` 的接口和行为与 Part 1 到 Part 5 相同，只是把 32 换成 128：

- `ip_or_cidr` 是一个地址或 `"地址/prefix"`，地址可以用上面允许的任何写法；`prefix` 是 `0` 到 `128` 之间的整数，不带前导零。
- 把低 `128 - prefix` 位清零得到网络地址，置 1 得到广播地址。
- `reverse`、`step` 和 `next_batch(size)` 都和前面一样。没有给出块时，遍历的终点是 `ffff:...:ffff` 或 `::`；离开块（或整个地址空间）之后，`__next__` 抛出 `StopIteration`。
- 第一个产生的地址是遍历的起点，规则和 Part 3 相同（裸地址就是 `ip_or_cidr` 本身）。不管参数怎么写，这个地址都写成规范形式。
- 参数不符合上述形式时抛出 `ValueError`；`step <= 0` 或 `size < 0` 时也抛出 `ValueError`。

```py
class IPV6Iterator:
    def __init__(self, ip_or_cidr: str, reverse: bool = False, step: int = 1) -> None:
        """ip_or_cidr is an IPv6 address or "address/prefix", in any spelling allowed above.
        Raises ValueError if it is invalid or if step <= 0."""

    def __iter__(self) -> "IPV6Iterator": ...

    def __next__(self) -> str:
        """Returns the next address in canonical form; StopIteration once the block (or the address
        space) is left."""

    def next_batch(self, size: int) -> list[str]:
        """As in Part 5."""
```

示例（从 `2001:DB8:0:0:0:0:0:FFFE` 开始）：

```text
call 1: 2001:db8::fffe    # 输入本身，写成规范形式
call 2: 2001:db8::ffff
call 3: 2001:db8::1:0     # 最后一组溢出，向前一组进位；连续零组变短了
call 4: 2001:db8::1:1
```

<details>
<summary>English Original</summary>

An IPv6 address is a 128-bit integer, written as eight *groups* of 16 bits separated by colons. A group is
written as 1 to 4 hexadecimal digits (`0`-`9`, `a`-`f`, `A`-`F`; the case is not significant and leading
zeros are allowed), so `2001:0DB8:0:0:0:0:0:1` is an address. The leftmost group holds the most significant
16 bits, addresses are ordered, and iterated, by their integer value, `::` (all zero) is the smallest address
and `ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff` is the largest.

An address may be written in *compressed* form: the sign `::` stands for one or more consecutive groups that
are all `0`, as many as are needed to make eight groups in total. `::` may appear at most once, and at either
end or in the middle (`::1`, `1::`, `1::2`, and `::` alone). Because it replaces at least one group, at most
seven groups are written around it. Without `::` exactly eight groups are written. Anything else is invalid:
dotted IPv4 notation, a zone id such as `%eth0`, square brackets, a sign, whitespace, a group of more than
four digits, an empty group (as in `:1::2`, `1::2:` or `:::`), more than one `::`, and a `::` next to eight
written groups.

Every address the iterator produces is written in *canonical* form (RFC 5952): lowercase hexadecimal, no leading
zeros in a group (a zero group is `0`), and the single longest run of two or more consecutive zero groups
replaced by `::`; if several runs have the same longest length, the leftmost is replaced. A single zero group
is never replaced.

```text
2001:0db8:0000:0000:0001:0000:0000:0001  ->  2001:db8::1:0:0:1    # two runs of length 2: the leftmost
2001:db8:0:0:1:0:0:0                     ->  2001:db8:0:0:1::     # the run of length 3 is longer
2001:db8:0:1:0:1:1:1                     ->  2001:db8:0:1:0:1:1:1 # a lone zero group is kept as 0
0:0:0:0:0:0:0:0 -> ::      0:0:0:0:0:0:0:1 -> ::1      1:0:0:0:0:0:0:0 -> 1::
```

`IPV6Iterator` has the interface and behaviour of Parts 1 to 5 with 128 in place of 32: `ip_or_cidr` is an
address or `"address/prefix"` with `prefix` an integer from `0` to `128` written without a leading zero; the
network address and broadcast address are obtained by clearing, respectively setting, the low `128 - prefix`
bits; `reverse`, `step` and `next_batch(size)` are as before, ending at `ffff:...:ffff` or `::` when no
block is given. The first address produced is the one the walk starts at, as in Part 3 — for a bare
address `ip_or_cidr` itself — in canonical form whatever way the argument was written. An argument that is
not of this form raises `ValueError`, as does `step <= 0` or `size < 0`.

Example, starting from `2001:DB8:0:0:0:0:0:FFFE`:

```text
call 1: 2001:db8::fffe    # the input, in canonical form
call 2: 2001:db8::ffff
call 3: 2001:db8::1:0     # the last group overflowed, carrying into the group before it; the zero run is now shorter
call 4: 2001:db8::1:1
```

</details>

### Part 7 —— 用 CIDR 块覆盖一段区间（可选）

给定起始地址 `ip` 与数量 `n`，用若干 CIDR 块精确覆盖 `ip`、`ip + 1`、……、`ip + n - 1` 这 `n` 个连续地址：所有块的并集必须恰好等于这 `n` 个地址，不多也不少。每个块写作 `"网络地址/prefix"`（地址为其自身的网络地址，低 `32 - prefix` 位全为 `0`），按地址从小到大返回块数最少的覆盖方案。

要求 `n >= 1` 且最后一个地址不超过 `255.255.255.255`；若不满足这两个条件，或 `ip` 不是合法 IPv4 地址，均抛出 `ValueError`。

```py
def cidr_cover(ip: str, n: int) -> list[str]:
    """Returns the fewest CIDR blocks whose union is exactly the n addresses ip, ip + 1, ...,
    ip + n - 1, in increasing address order, each as "network_address/prefix". Raises ValueError
    if ip is invalid, n < 1, or the last address would exceed 255.255.255.255."""
```

示例（从 `10.0.0.3` 到 `10.0.0.9` 的 7 个地址，以及从 `192.168.0.0` 开始的 1000 个地址）：

```text
cidr_cover("10.0.0.3", 7)  -> ["10.0.0.3/32", "10.0.0.4/30", "10.0.0.8/31"]       # 1 + 4 + 2 个地址
cidr_cover("192.168.0.0", 1000) -> ["192.168.0.0/23", "192.168.2.0/24", "192.168.3.0/25",
                                    "192.168.3.128/26", "192.168.3.192/27", "192.168.3.224/29"]   # 512 + 256 + 128 + 64 + 32 + 8
```

<details>
<summary>English Original</summary>

Given a start address `ip` and a count `n`, cover the `n` consecutive addresses `ip`, `ip + 1`, ...,
`ip + n - 1` exactly by CIDR blocks: the union of the blocks is those `n` addresses and no others.
Each block is written `"network_address/prefix"`, where the address is the block's own network address
(its low `32 - prefix` bits are `0`). Return the fewest blocks that do it, in increasing order of address.
`n` must be at least `1` and the last address must not exceed `255.255.255.255`; otherwise, or if `ip` is
not a valid address, the function raises `ValueError`.

Example, 7 addresses from `10.0.0.3` to `10.0.0.9`, and 1000 addresses from `192.168.0.0`:

```text
cidr_cover("10.0.0.3", 7)  -> ["10.0.0.3/32", "10.0.0.4/30", "10.0.0.8/31"]       # 1 + 4 + 2 addresses
cidr_cover("192.168.0.0", 1000) -> ["192.168.0.0/23", "192.168.2.0/24", "192.168.3.0/25",
                                    "192.168.3.128/26", "192.168.3.192/27", "192.168.3.224/29"]   # 512 + 256 + 128 + 64 + 32 + 8
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认以下几点：

- **校验时机**：非法输入是在构造函数中立即抛出异常（本题做法），还是延迟到第一次调用 `__next__` 时才报错？
- **CIDR 严格性**：传入 CIDR 块时，地址部分是否必须是网络地址（`ipaddress.IPv4Network(s)` 默认要求），还是允许块内任意地址（如本题的 `strict=False`）？
- **CIDR 遍历起点**：迭代 CIDR 块时是从网络地址开始覆盖整个块（本题做法），还是从输入地址本身开始（该变体下只需让 `_cursor` 保持为 `start`）？
- **IPv6 语法边界**：是否接受内嵌点分 IPv4 尾部或区域标识（本题一律拒绝）？

<details>
<summary>English Original</summary>

Points worth confirming with the interviewer: whether malformed input should raise in the constructor
right away (assumed here) rather than lazily on the first `__next__`; whether the address of a CIDR seed
must already be the network address (`ipaddress.IPv4Network(s)` insists on it) or may be any address inside
the block as here (`strict=False`); and whether the walk over a block covers the whole block, from the
network address, as here, or starts at the given address — in that variant `_cursor` simply stays at `start`.
For IPv6, whether a dotted IPv4 tail or a zone id should be accepted (rejected here).

</details>

### Part 1

**思路**：把每个地址看成一个 32 位整数，最左边的段是最高位。地址按这个整数排序，所以“数值递增”就是 `+= 1`。

**解析与格式化**：`ip_to_int` 按点切分，要求恰好四段；每段先用 `OCTET_RE` 匹配（`0`，或者 `1` 到 `9` 中的一个数字后面跟至多两个数字），再检查不超过 255，然后用 `value = (value << 8) | octet` 移入。这个正则排除了前导零、正负号和空白，单靠 `int` 是会接受它们的。正则用 `\A` 和 `\Z` 锚定，而不是 `^` 和 `$`，因为 `$` 在末尾的换行符之前也能匹配：`"1.2.3.4\n"` 会被放过，`int("4\n")` 会悄悄得到 4。`int_to_ip` 反过来，用右移 24、16、8、0 位取出四个字节。

**`__next__`**：先拿游标和 `_hi` 比较，再输出地址，最后加 1。比较用的是 `>` 而不是 `>=`，所以 `255.255.255.255` 本身仍会输出。某一段超过 255 时的进位由加法自动完成，不需要逐段的进位逻辑：例子里 `192.0.2.255` 是 `0xC00002FF`，加 1 得到 `0xC0000300`，也就是 `192.0.3.0`。

**内存**：每次调用只用到几个整数，所以无论要走多远，`__next__` 都只做 $`O(1)`$ 的工作，对象也只占 $`O(1)`$ 内存。这一点很重要，因为遍历可能很长：从 `0.0.0.0` 开始的完整正向遍历有 $`2^{32} = 4{,}294{,}967{,}296`$ 个地址，预先把它们全部生成字符串放进列表是放不下的。每个字符串是一个约 60 字节的独立对象（CPython 3.11 下 `sys.getsizeof("255.255.255.255")` 是 64），列表还要为每个元素存一个 8 字节指针，整个地址空间需要约 300 GB。

```py
import re

OCTET_RE = re.compile(r"\A(0|[1-9][0-9]{0,2})\Z")  # warning: \A and \Z, since $ also matches before a trailing "\n"
MAX_IP = (1 << 32) - 1  # 255.255.255.255


def ip_to_int(ip: str) -> int:
    """Parses a dotted-decimal IPv4 address into a 32-bit int. Raises ValueError if invalid."""
    # we read the address as one 32-bit integer, a * 2^24 + b * 2^16 + c * 2^8 + d
    parts = ip.split(".")
    if len(parts) != 4:
        raise ValueError(f"expected 4 dot-separated octets, got {ip!r}")
    value = 0
    for part in parts:
        if not OCTET_RE.match(part):
            raise ValueError(f"bad octet {part!r} in {ip!r}: must be digits with no leading zero")
        octet = int(part)
        if octet > 255:
            raise ValueError(f"octet {octet} out of range 0-255 in {ip!r}")
        value = (value << 8) | octet  # warning: big-endian, the leftmost octet is the most significant byte
    return value


def int_to_ip(value: int) -> str:
    """Formats a 32-bit int as a dotted-decimal IPv4 address."""
    # warning: the shifts 24, 16, 8, 0 mirror the order of ip_to_int, swap either one and addresses compare backwards
    return ".".join(str((value >> shift) & 0xFF) for shift in (24, 16, 8, 0))


class IPV4Iterator:
    def __init__(self, ip_or_cidr: str) -> None:
        """ip_or_cidr must be a bare address "a.b.c.d". Raises ValueError if it is not a valid
        address."""
        # we keep only two integers, so the walk costs O(1) memory however long it is
        self._cursor = ip_to_int(ip_or_cidr)
        self._hi = MAX_IP

    def __iter__(self) -> "IPV4Iterator":
        return self

    def __next__(self) -> str:
        """Returns the next address, starting from (and including) ip_or_cidr, in increasing
        numeric order, up to and including 255.255.255.255. Raises StopIteration afterwards."""
        if self._cursor > self._hi:  # warning: > not >=, so MAX_IP itself is still produced
            raise StopIteration
        ans = int_to_ip(self._cursor)
        self._cursor += 1  # a segment carrying past 255 falls out of the addition
        return ans
```

<details>
<summary>English Original</summary>

**The idea.** Treat every address as one 32-bit integer, most significant segment first. Addresses are ordered by
this integer, so "increasing numeric order" is just `+= 1`.

**Parsing and formatting.** `ip_to_int` splits on dots, requires exactly four segments, matches each one against
`OCTET_RE` (`0`, or a digit from `1` to `9` followed by at most two digits), checks that it is at most 255 and
shifts it in with `value = (value << 8) | octet`. The regex rules out the leading zeros, signs and spaces that `int`
alone would accept. It is anchored with `\A` and `\Z` rather than `^` and `$`, because `$` also matches before a
trailing newline: `"1.2.3.4\n"` would pass, and `int("4\n")` would quietly give 4. `int_to_ip` goes back by pulling
out the four bytes with shifts of 24, 16, 8 and 0.

**`__next__`** checks the cursor against `_hi`, produces the address and then adds 1. The check is `>`, not `>=`, so
`255.255.255.255` itself is still produced. A segment carrying past 255 falls out of the addition for free, with no
per-segment carry logic: in the example, `192.0.2.255` is `0xC00002FF`, and adding 1 gives `0xC0000300`, which is
`192.0.3.0`.

**Memory.** Per-call state is a couple of integers, so `__next__` does $O(1)$ work and the object uses $O(1)$ memory
regardless of how far the walk has to go; that matters because the walk can be long. Starting from `0.0.0.0`, a full
forward walk covers $2^{32} = 4{,}294{,}967{,}296$ addresses, and building them all as a list of strings up front
does not fit in memory: each string is a separate object of about 60 bytes (`sys.getsizeof("255.255.255.255")` is 64
on CPython 3.11), and the list holds an 8-byte pointer to each, so the whole space needs on the order of 300 GB.

</details>

### Part 2

**两个方向**：`reverse` 只改变每步增量的符号。`__next__` 同时拿游标和区间的两端比较，哪个方向越界都会停下，所以两个方向共用同一个 `__next__`。

**越过两端**：从 `0.0.0.0` 往下走，游标会变成 `-1`。它是普通的 Python 整数，不会像定长的无符号计数器那样回绕，所以 `self._cursor < self._lo` 就能拦住下溢，不需要另加检查。`__next__` 在移动游标之前就抛出异常，所以游标一旦离开区间就会一直留在外面，之后的每次调用都会再次抛出 `StopIteration`。

```py
class IPV4Iterator:
    def __init__(self, ip_or_cidr: str, reverse: bool = False) -> None:
        """reverse=False keeps Part 1's behaviour. reverse=True walks backward from (and
        including) ip_or_cidr, in decreasing numeric order, down to and including 0.0.0.0."""
        self._cursor = ip_to_int(ip_or_cidr)
        self._reverse = reverse
        self._lo, self._hi = 0, MAX_IP

    def __iter__(self) -> "IPV4Iterator":
        return self

    def __next__(self) -> str:
        """Returns the next address in the chosen direction within 0.0.0.0-255.255.255.255.
        Raises StopIteration once the address space is left."""
        # we check both ends, so one __next__ stops either direction
        # warning: self._cursor is a plain Python int, so decrementing past 0 just makes it negative;
        # it does not wrap around the way a fixed-width unsigned counter would, and this comparison
        # alone catches the underflow, no separate "would this go negative" check is needed
        if self._cursor < self._lo or self._cursor > self._hi:
            raise StopIteration
        ans = int_to_ip(self._cursor)
        self._cursor += -1 if self._reverse else 1
        return ans
```

<details>
<summary>English Original</summary>

**Both directions.** `reverse` only changes the sign of the per-call step; `__next__` compares the cursor against
both ends of the range, which stops either direction, so both directions share one `__next__`.

**Past the ends.** Walking down from `0.0.0.0` leaves the cursor at `-1`. It is a plain Python int, which does not
wrap around the way a fixed-width unsigned counter would, so `self._cursor < self._lo` catches the underflow with no
separate check. Since `__next__` raises before it moves the cursor, a cursor that has left the range stays outside,
and every later call raises `StopIteration` again.

</details>

### Part 3

**网络地址与广播地址**：块的主机位（host bits）是低 `n_host_bits = 32 - prefix` 位。掩码在这些位上是 `0`，在上面的 `prefix` 位上是 `1`，所以 `start & mask` 把主机位清零，得到网络地址；再加上 `(1 << n_host_bits) - 1` 把它们全部置 1，得到广播地址。例子 `203.0.113.100/28` 有 4 个主机位，全在最后一段：

```text
地址      203.0.113.100    最后一段 0110 0100
掩码      255.255.255.240           1111 0000
网络地址  203.0.113.96              0110 0000   主机位清零
广播地址  203.0.113.111             0110 1111   主机位置 1
```

**`/0`**：`prefix == 0` 意味着整整移位 32 位。在 Python 里这没有问题：`0xFFFFFFFF << 32` 只是一个更宽的整数，低 32 位全是 `0`，所以 `start & mask` 本来就是 `0`，`& 0xFFFFFFFF` 只是让掩码本身保持 32 位宽。在 C 或 Java 里，把 32 位整数移位 32 位是未定义行为，或者结果不变，`/0` 块就会算错。

**构造函数**：`parse_ip_or_cidr` 把前缀切出来（出现不止一个 `/` 就拒绝），`parse_prefix` 像检查段一样检查前缀：先匹配 `PREFIX_RE`，再检查范围 0 到 32。带前缀时，游标从遍历方向背离的那一端出发，正向是 `_lo`，反向是 `_hi`，而不是从输入地址出发。Part 2 的 `__next__` 完全不用改：它只看 `self._lo`/`self._hi`，而它们现在来自块，不再是整个地址空间。

```py
PREFIX_RE = re.compile(r"\A(0|[1-9][0-9]?)\Z")


def parse_prefix(prefix: str) -> int:
    """Parses an IPv4 CIDR prefix length (0-32, no leading zeros). Raises ValueError if invalid."""
    if not PREFIX_RE.match(prefix):
        raise ValueError(f"bad prefix {prefix!r}: must be digits with no leading zero")
    value = int(prefix)
    if value > 32:
        raise ValueError(f"prefix {value} out of range 0-32")
    return value


def parse_ip_or_cidr(ip_or_cidr: str) -> tuple[int, int | None]:
    """Returns (address, prefix), with prefix None for a bare address."""
    if ip_or_cidr.count("/") > 1:
        raise ValueError(f"bad CIDR notation: {ip_or_cidr!r}")
    if "/" in ip_or_cidr:
        ip, prefix = ip_or_cidr.split("/")
        return ip_to_int(ip), parse_prefix(prefix)
    return ip_to_int(ip_or_cidr), None


def network_and_broadcast(start: int, prefix: int) -> tuple[int, int]:
    """Returns (network, broadcast) 32-bit ints for the IPv4 CIDR block containing start."""
    # the mask has 1 in the top prefix bits and 0 in the low 32 - prefix host bits
    # we clear the host bits to get the network address, and set them to get the broadcast address
    n_host_bits = 32 - prefix
    # warning: prefix == 0 shifts by 32; fine for a Python int (its low 32 bits come out 0),
    # but a 32-bit int in C/Java shifted by 32 is undefined or unchanged, and /0 comes out wrong
    mask = (0xFFFFFFFF << n_host_bits) & 0xFFFFFFFF
    network = start & mask
    broadcast = network + (1 << n_host_bits) - 1
    return network, broadcast


class IPV4Iterator:
    def __init__(self, ip_or_cidr: str, reverse: bool = False) -> None:
        start, prefix = parse_ip_or_cidr(ip_or_cidr)
        self._reverse = reverse
        if prefix is None:
            self._lo, self._hi = 0, MAX_IP
            self._cursor = start  # a bare address walks from itself
        else:
            self._lo, self._hi = network_and_broadcast(start, prefix)
            # warning: a block is walked whole, so the cursor starts at the block's own end, not at start
            self._cursor = self._hi if reverse else self._lo

    # __iter__ and __next__ unchanged from Part 2
```

<details>
<summary>English Original</summary>

**Network and broadcast addresses.** The host bits of a block are its low `n_host_bits = 32 - prefix` bits. The mask
has `0` in them and `1` in the `prefix` bits above, so `start & mask` clears the host bits and gives the network
address, and adding `(1 << n_host_bits) - 1` sets them and gives the broadcast address. The example
`203.0.113.100/28` has 4 host bits, all in the last segment:

```text
address    203.0.113.100    last segment 0110 0100
mask       255.255.255.240               1111 0000
network    203.0.113.96                  0110 0000   host bits cleared
broadcast  203.0.113.111                 0110 1111   host bits set
```

**`/0`.** `prefix == 0` means shifting by the full 32 bits. In Python that is harmless: `0xFFFFFFFF << 32` is just a
wider integer whose low 32 bits are all `0`, so `start & mask` is already `0`, and the `& 0xFFFFFFFF` only keeps the
mask itself 32 bits wide. In C or Java, shifting a 32-bit integer by 32 is undefined or leaves it unchanged, and the
`/0` block would come out wrong.

**The constructor.** `parse_ip_or_cidr` splits off the prefix (more than one `/` is rejected), and `parse_prefix`
checks it the way a segment is checked, against `PREFIX_RE` and then the range 0 to 32. With a prefix, the cursor
starts at the end of the block that the direction walks away from, `_lo` forward and `_hi` in reverse, not at the
given address. `__next__` from Part 2 does not change at all: it only ever looks at `self._lo`/`self._hi`, and those
now come from the block instead of the whole address space.

</details>

### Part 4

`step` 仅改变每次推进的跨度，边界检查依然是简单的区间比较：单步跨过 `self._lo`/`self._hi` 时，与步长为 `1` 一样会被拦截，差别仅在于它可能直接跳过端点而非恰好停在端点上。

```py
class IPV4Iterator:
    def __init__(self, ip_or_cidr: str, reverse: bool = False, step: int = 1) -> None:
        """step is the number of addresses __next__ advances by on each call, in the direction
        reverse selects. Raises ValueError if step <= 0."""
        if step <= 0:
            raise ValueError(f"step must be a positive integer, got {step}")
        start, prefix = parse_ip_or_cidr(ip_or_cidr)
        self._reverse = reverse
        self._step = step
        if prefix is None:
            self._lo, self._hi = 0, MAX_IP
            self._cursor = start
        else:
            self._lo, self._hi = network_and_broadcast(start, prefix)
            self._cursor = self._hi if reverse else self._lo

    def __iter__(self) -> "IPV4Iterator":
        return self

    def __next__(self) -> str:
        """Returns the next address and advances by step in the chosen direction.
        Raises StopIteration once the block (or the address space) is left."""
        # a jump past self._lo or self._hi is caught by the same comparison as a jump of 1
        if self._cursor < self._lo or self._cursor > self._hi:
            raise StopIteration
        ans = int_to_ip(self._cursor)
        self._cursor += -self._step if self._reverse else self._step
        return ans
```

<details>
<summary>English Original</summary>

`step` only changes the size of the per-call jump; the bound check stays a plain comparison, since a
jump that lands past `self._lo`/`self._hi` is caught the same way a jump of `1` would be, just possibly
skipping over the exact boundary address instead of landing on it.

</details>

### Part 5

`next_batch` 只是带数量上限地连续调用 `__next__`，从而直接复用上述所有停止条件，无需重复实现边界逻辑。下面是合并 Part 1–5 的完整可运行 `IPV4Iterator` 实现。

```python
import re

OCTET_RE = re.compile(r"\A(0|[1-9][0-9]{0,2})\Z")  # warning: \A and \Z, since $ also matches before a trailing "\n"
PREFIX_RE = re.compile(r"\A(0|[1-9][0-9]?)\Z")
MAX_IP = (1 << 32) - 1  # 255.255.255.255


def ip_to_int(ip: str) -> int:
    """Parses a dotted-decimal IPv4 address into a 32-bit int. Raises ValueError if invalid."""
    # we read the address as one 32-bit integer, a * 2^24 + b * 2^16 + c * 2^8 + d
    parts = ip.split(".")
    if len(parts) != 4:
        raise ValueError(f"expected 4 dot-separated octets, got {ip!r}")
    value = 0
    for part in parts:
        if not OCTET_RE.match(part):
            raise ValueError(f"bad octet {part!r} in {ip!r}: must be digits with no leading zero")
        octet = int(part)
        if octet > 255:
            raise ValueError(f"octet {octet} out of range 0-255 in {ip!r}")
        value = (value << 8) | octet  # warning: big-endian, the leftmost octet is the most significant byte
    return value


def int_to_ip(value: int) -> str:
    """Formats a 32-bit int as a dotted-decimal IPv4 address."""
    # warning: the shifts 24, 16, 8, 0 mirror the order of ip_to_int, swap either one and addresses compare backwards
    return ".".join(str((value >> shift) & 0xFF) for shift in (24, 16, 8, 0))


def parse_prefix(prefix: str) -> int:
    """Parses an IPv4 CIDR prefix length (0-32, no leading zeros). Raises ValueError if invalid."""
    if not PREFIX_RE.match(prefix):
        raise ValueError(f"bad prefix {prefix!r}: must be digits with no leading zero")
    value = int(prefix)
    if value > 32:
        raise ValueError(f"prefix {value} out of range 0-32")
    return value


def parse_ip_or_cidr(ip_or_cidr: str) -> tuple[int, int | None]:
    """Returns (address, prefix), with prefix None for a bare address."""
    if ip_or_cidr.count("/") > 1:
        raise ValueError(f"bad CIDR notation: {ip_or_cidr!r}")
    if "/" in ip_or_cidr:
        ip, prefix = ip_or_cidr.split("/")
        return ip_to_int(ip), parse_prefix(prefix)
    return ip_to_int(ip_or_cidr), None


def network_and_broadcast(start: int, prefix: int) -> tuple[int, int]:
    """Returns (network, broadcast) 32-bit ints for the IPv4 CIDR block containing start."""
    # the mask has 1 in the top prefix bits and 0 in the low 32 - prefix host bits
    # we clear the host bits to get the network address, and set them to get the broadcast address
    n_host_bits = 32 - prefix
    # warning: prefix == 0 shifts by 32; fine for a Python int (its low 32 bits come out 0),
    # but a 32-bit int in C/Java shifted by 32 is undefined or unchanged, and /0 comes out wrong
    mask = (0xFFFFFFFF << n_host_bits) & 0xFFFFFFFF
    network = start & mask
    broadcast = network + (1 << n_host_bits) - 1
    return network, broadcast


class IPV4Iterator:
    def __init__(self, ip_or_cidr: str, reverse: bool = False, step: int = 1) -> None:
        """ip_or_cidr is an IPv4 address or "a.b.c.d/prefix". Raises ValueError if it is invalid
        or if step <= 0."""
        if step <= 0:
            raise ValueError(f"step must be a positive integer, got {step}")
        start, prefix = parse_ip_or_cidr(ip_or_cidr)
        self._reverse = reverse
        self._step = step
        if prefix is None:
            self._lo, self._hi = 0, MAX_IP
            self._cursor = start  # a bare address walks from itself
        else:
            self._lo, self._hi = network_and_broadcast(start, prefix)
            # warning: a block is walked whole, so the cursor starts at the block's own end, not at start
            self._cursor = self._hi if reverse else self._lo

    def __iter__(self) -> "IPV4Iterator":
        return self

    def __next__(self) -> str:
        """Returns the next address and advances by step in the chosen direction.
        Raises StopIteration once the block (or the address space) is left."""
        # warning: self._cursor is a plain Python int, so stepping past MAX_IP or below 0 does not wrap
        if self._cursor < self._lo or self._cursor > self._hi:
            raise StopIteration
        ans = int_to_ip(self._cursor)
        self._cursor += -self._step if self._reverse else self._step
        return ans

    def next_batch(self, size: int) -> list[str]:
        """Returns up to size addresses from the current position, in the same order __next__
        would produce them. Returns fewer than size once fewer remain, [] once none remain.
        Raises ValueError if size < 0."""
        if size < 0:
            raise ValueError(f"size must be non-negative, got {size}")
        # we drain __next__, so every stopping rule above carries over
        batch = []
        for _ in range(size):
            try:
                batch.append(next(self))
            except StopIteration:
                break
        return batch
```

如果调用方在 `len(batch) < size` 时停止读取，就必须用 `size > 0`：`size == 0` 时这个条件是 `0 < 0`，永远不成立，循环一个地址也拿不到，却永远不会结束。

| 方法 | 每次调用的时间 | 额外内存 |
| --- | --- | --- |
| `__init__` | $O(1)$ | $O(1)$ |
| `__next__` | $O(1)$ | $O(1)$ |
| `next_batch(size)` | $O(k)$，$`k`$ 为返回的地址数 | $O(k)$ |

<details>
<summary>English Original</summary>

`next_batch` is a bounded drain of `__next__`, so it inherits every stopping rule above for free instead
of re-deriving them. Below is the complete, runnable `IPV4Iterator` combining Parts 1–5.

A caller that stops draining once `len(batch) < size` must use `size > 0`: with `size == 0` the test is
`0 < 0`, never true, and the loop never ends even though nothing is produced.

| Method | Time per call | Extra memory |
| --- | --- | --- |
| `__init__` | $O(1)$ | $O(1)$ |
| `__next__` | $O(1)$ | $O(1)$ |
| `next_batch(size)` | $O(k)$, $k$ = addresses returned | $O(k)$ |

</details>

### Part 6

**同样的遍历，更宽的整数**：变化的只有位宽和文本形式。地址仍是一个整数，游标仍是一个整数，`_lo`/`_hi` 仍然界定遍历范围，所以 Part 2 到 Part 5 把 `32` 换成 `128` 就能沿用；`block_bounds6` 把 `host_mask` 的各位（低 `128 - prefix` 位）清零或置 1，得到网络地址和广播地址。Python 的整数是任意精度的，128 位的值无需特殊处理；在定长整数的语言里，游标要拆成两个 64 位字，自增是带进位的低位字加法，边界比较先比高位字。`next_batch` 只调用 `next(self)`，所以实现与 `IPV4Iterator` 相同。

**解析**：`parse_ip6` 先按 `::` 切分。没有 `::` 时，文本必须恰好有八组；有一个 `::` 时，`parse_groups` 分别解析两侧（任一侧都可以为空，空的一侧得到 `[]`），中间的零组就是离八组还差的那些，至少要有一组：`1::2` 变成 `1`、六个零组和 `2`。每组都用 `[0-9A-Fa-f]{1,4}` 校验，单靠这个正则就排除了正负号、空白、`%`、`.`、超长的组，以及冒号之间的空段，如 `:::`、`:1::2` 或 `1::2:`。

**格式化**：`int_to_ip6` 扫描八个组，找出极长的连续零组（maximal run），用 `best_start` 和 `best_len` 记下最长的段中最靠左的那段；长度至少为 2 时，把它写成 `::`。若把扫描中的 `>` 换成 `>=`，长度相同时就会压缩最右边的段，这正是 RFC 5952 禁止的。例子里 `2001:db8::ffff` 加 1 后各组是 `2001 db8 0 0 0 0 1 0`：四个零组的段变成 `::`，末尾单独的零组保持 `0`，所以第 3 次调用得到 `2001:db8::1:0`。

```python
GROUP_RE = re.compile(r"\A[0-9A-Fa-f]{1,4}\Z")
PREFIX6_RE = re.compile(r"\A(0|[1-9][0-9]{0,2})\Z")
MAX_IP6 = (1 << 128) - 1  # ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff


def parse_groups(text: str) -> list[int]:
    """Parses colon-separated 1-4 hex-digit IPv6 groups into ints ([] for ""). Raises ValueError if invalid."""
    # warning: "" gives [], that is how "::" at either end, or "::" alone, has an empty side;
    # an empty piece after a split, from ":::" or a lone leading/trailing colon, fails the group regex instead
    if text == "":
        return []
    groups = []
    for piece in text.split(":"):
        if not GROUP_RE.match(piece):
            raise ValueError(f"bad group {piece!r} in {text!r}: 1-4 hex digits expected")
        groups.append(int(piece, 16))
    return groups


def parse_ip6(ip: str) -> int:
    """Parses an IPv6 address (full or :: compressed) into a 128-bit int. Raises ValueError if invalid."""
    # we split on "::" first; the zero groups it stands for are whatever is missing from eight
    if ip.count("::") > 1:
        raise ValueError(f"'::' may appear at most once: {ip!r}")
    if "::" in ip:
        head, tail = ip.split("::")  # warning: exactly two parts here, either of which may be empty
        left, right = parse_groups(head), parse_groups(tail)
        # warning: '::' must stand for at least one zero group, so at most 7 groups are written around it;
        # "1:2:3:4:5:6:7:8::" is rejected even though its value would be well defined
        if len(left) + len(right) > 7:
            raise ValueError(f"'::' must replace at least one group: {ip!r}")
        groups = left + [0] * (8 - len(left) - len(right)) + right
    else:
        groups = parse_groups(ip)
        if len(groups) != 8:
            raise ValueError(f"expected 8 groups without '::', got {len(groups)}: {ip!r}")
    value = 0
    for group in groups:
        value = (value << 16) | group  # warning: big-endian, the leftmost group is the most significant 16 bits
    return value


def int_to_ip6(value: int) -> str:
    """Formats a 128-bit int as a canonical RFC 5952 IPv6 address."""
    groups = [(value >> shift) & 0xFFFF for shift in range(112, -1, -16)]
    # first we find the longest run of zero groups
    best_start, best_len, i = 0, 0, 0
    while i < 8:
        if groups[i] != 0:
            i += 1
            continue
        j = i
        while j < 8 and groups[j] == 0:
            j += 1
        if j - i > best_len:  # warning: strict '>' keeps the leftmost run on a tie, as RFC 5952 requires
            best_start, best_len = i, j - i
        i = j
    # then we write it as "::"
    # warning: a lone zero group is written "0", never "::"; only runs of 2 or more are compressed
    if best_len < 2:
        return ":".join(f"{g:x}" for g in groups)
    left = ":".join(f"{g:x}" for g in groups[:best_start])
    right = ":".join(f"{g:x}" for g in groups[best_start + best_len:])
    return left + "::" + right  # warning: an empty side gives "::1", "1::" and "::" with no stray colon


def parse_prefix6(prefix: str) -> int:
    """Parses an IPv6 CIDR prefix length (0-128, no leading zeros). Raises ValueError if invalid."""
    if not PREFIX6_RE.match(prefix):
        raise ValueError(f"bad prefix {prefix!r}: must be digits with no leading zero")
    value = int(prefix)
    if value > 128:
        raise ValueError(f"prefix {value} out of range 0-128")
    return value


def block_bounds6(start: int, prefix: int) -> tuple[int, int]:
    """Returns (network, broadcast) 128-bit ints for the IPv6 CIDR block containing start."""
    host_mask = (1 << (128 - prefix)) - 1  # the host bits; prefix 0 gives all 128 bits, prefix 128 gives none
    network = start & (MAX_IP6 ^ host_mask)
    return network, network | host_mask


class IPV6Iterator:
    def __init__(self, ip_or_cidr: str, reverse: bool = False, step: int = 1) -> None:
        """ip_or_cidr is an IPv6 address or "address/prefix", in any spelling allowed above.
        Raises ValueError if it is invalid or if step <= 0."""
        # the same walk as IPv4: only the width (128) and the text form change
        if step <= 0:
            raise ValueError(f"step must be a positive integer, got {step}")
        if ip_or_cidr.count("/") > 1:
            raise ValueError(f"bad CIDR notation: {ip_or_cidr!r}")
        ip, slash, prefix = ip_or_cidr.partition("/")
        start = parse_ip6(ip)
        if slash:
            self._lo, self._hi = block_bounds6(start, parse_prefix6(prefix))
            self._cursor = self._hi if reverse else self._lo  # the whole block, as for IPv4
        else:
            self._lo, self._hi = 0, MAX_IP6
            self._cursor = start
        self._reverse = reverse
        self._step = step

    def __iter__(self) -> "IPV6Iterator":
        return self

    def __next__(self) -> str:
        """Returns the next address in canonical form; StopIteration once the block (or the address
        space) is left."""
        # warning: the cursor is a Python int, so a jump past ffff:...:ffff (or below ::) does not wrap around;
        # a pair of uint64 words would wrap to a small value here and the walk would never stop
        if self._cursor < self._lo or self._cursor > self._hi:
            raise StopIteration
        ans = int_to_ip6(self._cursor)
        self._cursor += -self._step if self._reverse else self._step
        return ans

    def next_batch(self, size: int) -> list[str]:
        """Returns up to size addresses from the current position, in the same order __next__
        would produce them. Returns fewer than size once fewer remain, [] once none remain.
        Raises ValueError if size < 0."""
        if size < 0:
            raise ValueError(f"size must be non-negative, got {size}")
        batch = []
        for _ in range(size):
            try:
                batch.append(next(self))
            except StopIteration:
                break
        return batch
```

解析和格式化均只需处理固定八个组，因此耗时都是 $O(1)$；`__next__` 与 IPv4 一样，时间与空间复杂度均为 $O(1)$。不过完整遍历整个 IPv6 块则截然不同：单个 `/64` 块就包含 $2^{64}$ 个地址，因此调用方必须使用 `next_batch` 或 `itertools.islice` 限定读取上限。

<details>
<summary>English Original</summary>

**Same walk, wider integers.** Only the width and the text form change. An address is still one integer, the cursor
is still an integer, and `_lo`/`_hi` still bound the walk, so Parts 2 to 5 carry over with `32` replaced by `128`;
`block_bounds6` gets the network and broadcast addresses by clearing and setting the bits of `host_mask`, the low
`128 - prefix` bits. A 128-bit value needs no special treatment in Python, whose ints have arbitrary precision; in a
language with fixed-width integers the cursor becomes two 64-bit words, an increment is an add with carry out of the
low word, and the bound check compares the high words first. `next_batch` only calls `next(self)`, so it has the
same implementation as in `IPV4Iterator`.

**Parsing.** `parse_ip6` splits on `::` first. With no `::` the text must have exactly eight groups; with one,
`parse_groups` parses the two sides on their own (either may be empty, and an empty side gives `[]`), and the zero
groups between them are whatever is missing from eight, which must be at least one: `1::2` becomes `1`, six zero
groups and `2`. Each group is checked against `[0-9A-Fa-f]{1,4}`, which on its own rules out signs, spaces, `%`, `.`
and over-long groups, and an empty piece between colons, as in `:::`, `:1::2` or `1::2:`.

**Formatting.** `int_to_ip6` scans the eight groups for maximal runs of zeros, remembers in `best_start` and
`best_len` the first run of the greatest length, and writes `::` in its place when that length is at least 2.
Replacing `>` by `>=` in the scan would move the compression to the rightmost run on a tie, which is what RFC 5952
forbids. In the example, `2001:db8::ffff` plus 1 has the groups `2001 db8 0 0 0 0 1 0`: the run of four zeros
becomes `::` and the lone zero at the end stays `0`, so call 3 gives `2001:db8::1:0`.

Parsing and formatting look at eight groups, so both are $O(1)$, and `__next__` is $O(1)$ time and memory as
for IPv4. Walking a whole IPv6 block is a different matter: a `/64` holds $2^{64}$ addresses, so a caller
must bound the walk with `next_batch` or `islice`.

</details>

### Part 7

**思路**：从区间左端开始，一块一块地往右覆盖，每次都取那里允许的最大块。

**第一块的两条限制**：任何块都不能从 `ip` 之前开始，所以包含 `ip` 的那一块恰好从 `ip` 开始。它的大小 $`2^k`$ 受两条限制：

- 必须*对齐*（aligned）：`ip` 是它的网络地址，所以 `ip` 的低 `k` 位都是 `0`，也就是 $`2^k`$ 整除 `ip`。满足这一条的最大大小是 `ip` 的最低置位（lowest set bit）；`0.0.0.0` 没有置位，对任何大小都是对齐的；
- 必须*放得下*（fit）：$`2^k`$ 不超过 `n`，所以满足这一条的最大大小是不超过 `n` 的最大的 2 的幂。

**为什么取最大块是对的**：设 $`S`$ 为两条限制之内的最大大小，假设某个块数最少的覆盖以更小的块开头。

1. 从 `ip` 起的 $`S`$ 个地址本身构成一个对齐的块，因为 $`S`$ 整除 `ip`；它们都在区间里，因为 $`S`$ 不超过 `n`。
2. 覆盖中起点落在这 $`S`$ 个地址里的块，都完整地落在它们里面：两个对齐的块要么嵌套，要么不相交；而包含全部 $`S`$ 个地址且还多出一些的块必然包含 `ip`，它就是第一块，可第一块比 $`S`$ 小。
3. 没有块从 `ip` 之前开始，所以这些块恰好铺满这 $`S`$ 个地址。第一块比 $`S`$ 小，所以它们至少有两块，换成大小为 $`S`$ 的一整块，就得到块数更少的覆盖。

所以块数最少的覆盖一定以大小为 $`S`$ 的块开头，剩下的部分是同一个问题，只是区间变短了。同一论证也说明块数最少的覆盖是唯一的。

**循环**：`cur` 是剩余部分的起点，`n_left` 是剩余的地址数。`lowest_bit = cur & -cur` 是对齐限制（`or 1 << 32` 处理 `cur == 0`），`fit` 是另一条限制，`size` 取两者中较小的；大小为 $`2^k`$ 的块前缀是 $`32 - k`$，也就是 `33 - size.bit_length()`。第一个例子：

```text
cur = 10.0.0.3   n_left = 7   lowest_bit = 1   fit = 4   →  size 1   10.0.0.3/32
cur = 10.0.0.4   n_left = 6   lowest_bit = 4   fit = 4   →  size 4   10.0.0.4/30
cur = 10.0.0.8   n_left = 2   lowest_bit = 8   fit = 2   →  size 2   10.0.0.8/31
```

第二个例子里，`192.168.0.0` 对不超过 $`2^{19}`$ 个地址的块都是对齐的，所以只有 `fit` 在起作用，各块的大小正是 1000 的二进制表示中的各个 2 的幂：512、256、128、64、32 和 8。

```python
def cidr_cover(ip: str, n: int) -> list[str]:
    """Returns the fewest CIDR blocks whose union is exactly the n addresses ip, ip + 1, ...,
    ip + n - 1, in increasing address order, each as "network_address/prefix". Raises ValueError
    if ip is invalid, n < 1, or the last address would exceed 255.255.255.255."""
    cur = ip_to_int(ip)
    if n < 1 or cur + n - 1 > MAX_IP:
        raise ValueError(f"cannot cover {n} addresses starting at {ip!r}")
    # we cover the range from its left end, so the next block starts exactly at cur
    # it is aligned when its size divides cur, so its size is at most the lowest set bit of cur
    # it fits when its size is at most n_left, the number of addresses still uncovered
    # and the largest block that is aligned and fits is always the right choice
    ans, n_left = [], n
    while n_left > 0:
        lowest_bit = cur & -cur or 1 << 32  # warning: cur == 0 has no set bit, and 0.0.0.0 is aligned for every size
        fit = 1 << (n_left.bit_length() - 1)  # the largest power of two not above n_left
        size = min(lowest_bit, fit)
        ans.append(f"{int_to_ip(cur)}/{33 - size.bit_length()}")  # size = 2^k gives prefix 32 - k
        cur += size
        n_left -= size
    return ans
```

**块数**：循环分两个阶段。

- 对齐限制较小时，`size` 是 `cur` 的最低置位，加上它会向更高位进位，所以下一个最低置位更大：块严格变大。
- 一旦 `fit` 较小（或两者相等），之后就一直如此。这一块占了 `n_left` 的一半以上，所以下一个 `fit` 比 `size` 小；又因为 `size` 不超过 `cur` 的最低置位，`cur + size` 仍是 `size` 的倍数，所以下一个最低置位至少是 `size`。块严格变小。

除了覆盖整个地址空间的单块 `0.0.0.0/0`，每个大小都是不超过 $`2^{31}`$ 的 2 的幂，所以每个阶段最多 32 块，总共最多 $`2 \cdot 32`$ 块，每块一步 $`O(1)`$。

<details>
<summary>English Original</summary>

**The idea.** Cover the range from its left end, one block at a time, always taking the largest block allowed there.

**Two limits on the first block.** No block may begin before `ip`, so the block that contains `ip` begins exactly at
`ip`. Its size $2^k$ is limited twice:

- it must be *aligned*: `ip` is its network address, so the low `k` bits of `ip` are `0`, that is, $2^k$ divides
  `ip`. The largest such size is the lowest set bit of `ip`; `0.0.0.0` has no set bit and is aligned for every size;
- it must *fit*: $2^k$ is at most `n`, so the largest such size is the largest power of two not above `n`.

**Why the largest block is right.** Let $S$ be the largest size within both limits, and suppose a cover with the
fewest blocks began with a smaller block.

1. The $S$ addresses from `ip` form an aligned block, since $S$ divides `ip`, and they lie in the range, since $S$
   is at most `n`.
2. Every block of the cover that starts among them lies inside them: two aligned blocks are either nested or
   disjoint, and a block that contained all $S$ addresses and more would contain `ip`, so it would be the first
   block, which is smaller than $S$.
3. No block starts before `ip`, so these blocks tile the $S$ addresses. There are at least two of them, since the
   first is smaller than $S$, and the single block of size $S$ can replace them: a cover with fewer blocks.

So a cover with the fewest blocks begins with the block of size $S$, and what is left is the same problem on the
rest of the range. The same argument shows that the cover with the fewest blocks is unique.

**The loop.** `cur` is the start of what is left and `n_left` its length. `lowest_bit = cur & -cur` is the alignment
limit (the `or 1 << 32` handles `cur == 0`), `fit` the other limit, and `size` the smaller of the two; a block of
$2^k$ addresses has prefix $32 - k$, which is `33 - size.bit_length()`. The first example:

```text
cur = 10.0.0.3   n_left = 7   lowest_bit = 1   fit = 4   ->  size 1   10.0.0.3/32
cur = 10.0.0.4   n_left = 6   lowest_bit = 4   fit = 4   ->  size 4   10.0.0.4/30
cur = 10.0.0.8   n_left = 2   lowest_bit = 8   fit = 2   ->  size 2   10.0.0.8/31
```

In the second, `192.168.0.0` is aligned for blocks of up to $2^{19}$ addresses, so only `fit` limits the sizes, and
they are the powers of two that make up 1000 in binary: 512, 256, 128, 64, 32 and 8.

**Number of blocks.** The loop goes through two phases.

- While alignment is the smaller limit, `size` is the lowest set bit of `cur`, and adding it carries into a higher
  bit, so the next lowest set bit is larger: the sizes strictly grow.
- Once `fit` is the smaller limit (or the two are equal), it stays so. The block takes more than half of `n_left`,
  so the next `fit` is smaller than `size`; and since `size` is at most the lowest set bit of `cur`, `cur + size` is
  still a multiple of `size`, so the next lowest set bit is at least `size`. The sizes strictly shrink.

Apart from the single block `0.0.0.0/0` that covers everything, every size is a power of two not above $2^{31}$, so
each phase has at most 32 blocks: at most $2 \cdot 32$ in all, one $O(1)$ step each.

</details>

### 追问

- **支持内嵌 IPv4 尾部**：若要接受如 `::ffff:192.0.2.1` 这类写法，只需沿用 IPv4 规则解析末尾 32 位，并在八组计数中将其折算为两组。
- **扩展到 IPv6 区间覆盖**：同一贪心算法把 32 换成 128 即可覆盖任意 IPv6 区间（至多 $2 \cdot 127$ 个块）；若区间由首尾地址给出，则令 `n = last - first + 1`。
- **双协议族统一类**：若合并为单个类同时支持 IPv4 与 IPv6，可依据地址部分是否含 `:` 进行分派，并在实例中保存对应位宽与解析/格式化函数对。
- **排除子块遍历**：若遍历 CIDR 块时需要跳过若干排除子块，命中排除子块时可直接将游标跳至该子块广播地址之后（反向时跳至其网络地址之前），避免逐地址空转。
- **多块并集遍历**：遍历多个 CIDR 块的并集时，应先将各块对应的闭区间排序并合并为互不相交的区间列表，避免重叠地址被重复产出。
- **并发安全**：多个线程共享同一个 `IPV4Iterator` 时会在 `self._cursor` 上产生竞态；可以对 `__next__` 中的读-改-写操作加锁，或预先把地址区间切分为互不重叠的子区间分配给各线程。

<details>
<summary>English Original</summary>

- Accepting an embedded IPv4 tail, as in `::ffff:192.0.2.1`, means parsing the last 32 bits with the IPv4
  rules above; the tail counts as two groups toward the eight.
- The same greedy covers an IPv6 range with 128 in place of 32 (at most $2 \cdot 127$ blocks). For a range
  given by its first and last address, take `n = last - first + 1`.
- One class for both families can dispatch on whether the address part contains `:`, with the width and the
  parser/formatter pair stored on the instance.
- To walk a CIDR block while excluding some sub-blocks, skip forward past an excluded sub-block's
  broadcast (or back past its network address) instead of advancing by one address at a time.
- Iterating the union of several CIDR blocks needs the blocks merged into disjoint, sorted ranges first,
  so that overlaps are not produced twice.
- Concurrent callers of one `IPV4Iterator` race on `self._cursor`; a lock around the read-modify-write in
  `__next__`, or handing each thread its own pre-computed sub-range, avoids two callers getting the same
  address.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import itertools
import random
import sys
import ipaddress

# --- Part 1-2: basic behaviour, boundaries, carry/borrow ---
assert list(itertools.islice(IPV4Iterator("192.0.2.254"), 4)) == \
    ["192.0.2.254", "192.0.2.255", "192.0.3.0", "192.0.3.1"]
assert list(IPV4Iterator("255.255.255.255")) == ["255.255.255.255"]
assert list(IPV4Iterator("0.0.0.0", reverse=True)) == ["0.0.0.0"]
rev_it = IPV4Iterator("192.0.2.1", reverse=True)
assert [next(rev_it) for _ in range(4)] == ["192.0.2.1", "192.0.2.0", "192.0.1.255", "192.0.1.254"]
exhausted = IPV4Iterator("255.255.255.255")
next(exhausted)
for _ in range(3):                                    # StopIteration stays raised, it does not un-exhaust
    try:
        next(exhausted)
        raise AssertionError("expected StopIteration")
    except StopIteration:
        pass

# --- Part 3: CIDR block, special prefixes ---
assert network_and_broadcast(ip_to_int("203.0.113.100"), 28) == \
    (ip_to_int("203.0.113.96"), ip_to_int("203.0.113.111"))
fwd = list(IPV4Iterator("203.0.113.100/28"))
assert fwd[0] == "203.0.113.96" and fwd[-1] == "203.0.113.111" and len(fwd) == 16     # from the network address
rev = list(IPV4Iterator("203.0.113.100/28", reverse=True))
assert rev[0] == "203.0.113.111" and rev[-1] == "203.0.113.96" and len(rev) == 16     # from the broadcast address
assert fwd == list(IPV4Iterator("203.0.113.96/28")) == list(IPV4Iterator("203.0.113.111/28"))   # any address of the block
assert next(IPV4Iterator("203.0.113.100")) == "203.0.113.100"                        # a bare address starts at itself
assert list(IPV4Iterator("198.51.100.77/32")) == ["198.51.100.77"]
assert list(IPV4Iterator("198.51.100.17/31")) == ["198.51.100.16", "198.51.100.17"]
zero_it = IPV4Iterator("10.20.30.40/0")
assert [next(zero_it) for _ in range(3)] == ["0.0.0.0", "0.0.0.1", "0.0.0.2"]
zero_rev = IPV4Iterator("10.20.30.40/0", reverse=True)
assert [next(zero_rev) for _ in range(2)] == ["255.255.255.255", "255.255.255.254"]

# --- Part 4: step, both examples, and an invalid step ---
assert list(IPV4Iterator("203.0.113.16/28", step=3)) == \
    ["203.0.113.16", "203.0.113.19", "203.0.113.22", "203.0.113.25", "203.0.113.28", "203.0.113.31"]
assert list(IPV4Iterator("203.0.113.30/28", reverse=True, step=4)) == \
    ["203.0.113.31", "203.0.113.27", "203.0.113.23", "203.0.113.19"]
for bad_step in (0, -1, -100):
    try:
        IPV4Iterator("1.2.3.4", step=bad_step)
        raise AssertionError("expected ValueError")
    except ValueError:
        pass

# --- Part 5: next_batch, including size 0 and negative size ---
batch_it = IPV4Iterator("203.0.113.16/28")
assert batch_it.next_batch(5) == \
    ["203.0.113.16", "203.0.113.17", "203.0.113.18", "203.0.113.19", "203.0.113.20"]
rest = batch_it.next_batch(100)
assert len(rest) == 11 and rest[-1] == "203.0.113.31"
assert batch_it.next_batch(5) == [] and batch_it.next_batch(0) == []
assert IPV4Iterator("1.2.3.4").next_batch(0) == []
try:
    IPV4Iterator("1.2.3.4").next_batch(-1)
    raise AssertionError("expected ValueError")
except ValueError:
    pass

# --- illegal input, format / range / leading zero ---
bad_inputs = ["1.2.3", "1.2.3.4.5", "1.2.3.256", "01.2.3.4", "1.2.3.04", "1.2.3.-4", "1.2.3.a", "1..3.4",
              " 1.2.3.4", "1.2.3.4\n", "1.2.3.4/", "1.2.3.4/33", "1.2.3.4/-1", "1.2.3.4/1/2", "1.2.3.4/8\n",
              "198.51.100.0/08", "198.51.100.0/00", "198.51.100.0/255.0.0.0"]
for s in bad_inputs:
    try:
        IPV4Iterator(s)
        raise AssertionError(f"expected ValueError for {s!r}")
    except ValueError:
        pass

# --- stdlib behaviour the oracle below relies on ---
for s in ["01.2.3.4", "1.2.3.04", "1.2.3.00", "1.2.3.4\n"]:   # leading zeros rejected since Python 3.9.5
    try:
        ipaddress.IPv4Address(s)
        raise AssertionError(f"expected ipaddress to reject {s!r}")
    except ValueError:
        pass
# ipaddress takes a leading-zero or netmask-style prefix; IPV4Iterator deliberately does not
assert ipaddress.IPv4Network("198.51.100.0/08", strict=False).prefixlen == 8
assert ipaddress.IPv4Network("198.51.100.0/255.0.0.0", strict=False).prefixlen == 8

# --- memory for a full list of address strings: estimate only, never a real 2**32 loop ---
per_addr = sys.getsizeof("255.255.255.255") + 8          # the string object + the list's pointer to it
assert 2 * 10 ** 11 < (2 ** 32) * per_addr < 10 ** 12     # hundreds of GB

# --- independent oracle: ipaddress parses, masks and formats; nothing from the solution is called ---
MAX_ADDR = 2 ** 32 - 1


def oracle_bounds(s):
    """(start, lo, hi) for a valid input, ValueError otherwise; start is the given address."""
    ip_part, slash, prefix_part = s.partition("/")
    start = int(ipaddress.IPv4Address(ip_part))
    if not slash:
        return start, 0, MAX_ADDR
    if not (prefix_part.isascii() and prefix_part.isdigit()) or prefix_part != str(int(prefix_part)):
        raise ValueError(f"bad prefix {prefix_part!r}")
    net = ipaddress.IPv4Network(f"{ip_part}/{prefix_part}", strict=False)   # rejects a prefix > 32
    return start, int(net.network_address), int(net.broadcast_address)


def oracle_sequence(s, reverse, step, count):
    start, lo, hi = oracle_bounds(s)
    out, cur = [], start
    if "/" in s:                                      # a block is walked whole, from its own end
        cur = hi if reverse else lo
    while len(out) < count and lo <= cur <= hi:
        out.append(str(ipaddress.IPv4Address(cur)))
        cur += -step if reverse else step
    return out


def rejects(make):
    try:
        make()
    except ValueError:
        return True
    return False


rng = random.Random(0)


def rand_addr():
    return str(ipaddress.IPv4Address(rng.getrandbits(32)))


# small blocks (/24 to /32): drain fully and compare address by address
for _ in range(1500):
    seed = f"{rand_addr()}/{rng.randint(24, 32)}"
    reverse, step = rng.random() < 0.5, rng.randint(1, 5)
    assert list(IPV4Iterator(seed, reverse=reverse, step=step)) == \
        oracle_sequence(seed, reverse, step, 10 ** 6), (seed, reverse, step)

# any prefix: a step that is a fraction of the block drains it in at most ~40 calls, so the start at the
# block's own end and the stop past the other end are checked even for /0
for _ in range(1500):
    seed = f"{rand_addr()}/{rng.randint(0, 32)}"
    reverse, size = rng.random() < 0.5, 2 ** (32 - int(seed.partition("/")[2]))
    step = rng.randint(max(1, size // 40), size)
    assert list(IPV4Iterator(seed, reverse=reverse, step=step)) == \
        oracle_sequence(seed, reverse, step, 10 ** 6), (seed, reverse, step)

# a bare address: a seed within a few steps of the end it walks toward is drained fully, so the last
# address and the stop are checked; a random seed checks the start
for _ in range(1500):
    reverse, step = rng.random() < 0.5, rng.choice([1, 1, 2, 3, 7, 256])
    gap = rng.randint(0, 20 * step)
    seed = str(ipaddress.IPv4Address(gap if reverse else MAX_ADDR - gap))
    assert list(IPV4Iterator(seed, reverse=reverse, step=step)) == \
        oracle_sequence(seed, reverse, step, 10 ** 6), (seed, reverse, step)
    seed = rand_addr() + rng.choice(["", f"/{rng.randint(0, 32)}"])
    assert list(itertools.islice(IPV4Iterator(seed, reverse=reverse, step=step), 5)) == \
        oracle_sequence(seed, reverse, step, 5), (seed, reverse, step)

# random corruptions of valid inputs: rejected exactly when the oracle rejects them
ALPHABET = "0123456789./ -+x٣\n"
n_rejected = 0
for _ in range(20000):
    chars = list(rand_addr() + rng.choice(["", f"/{rng.randint(0, 32)}"]))
    for _ in range(rng.randint(1, 3)):
        i, op = rng.randrange(len(chars) + 1), rng.randrange(3)
        if op == 0:
            chars.insert(i, rng.choice(ALPHABET))
        elif i < len(chars):
            chars[i:i + 1] = [] if op == 1 else [rng.choice(ALPHABET)]
    s = "".join(chars)
    oracle_rejects = rejects(lambda: oracle_bounds(s))
    assert rejects(lambda: IPV4Iterator(s)) == oracle_rejects, repr(s)
    if oracle_rejects:
        n_rejected += 1
    else:
        assert list(itertools.islice(IPV4Iterator(s), 3)) == oracle_sequence(s, False, 1, 3), repr(s)
assert min(n_rejected, 20000 - n_rejected) > 2000         # both outcomes are well represented
assert rejects(lambda: IPV4Iterator(rand_addr(), step=rng.choice([0, -1, -9])))

# next_batch interleaved with next(), sizes including 0: the combined output equals the oracle's
# sequence, and an exhausted iterator stays exhausted
for _ in range(1000):
    seed = f"{rand_addr()}/{rng.randint(26, 32)}"
    reverse, step = rng.random() < 0.5, rng.randint(1, 4)
    it, got = IPV4Iterator(seed, reverse=reverse, step=step), []
    while True:
        if rng.random() < 0.3:
            try:
                got.append(next(it))
            except StopIteration:
                break
        else:
            size = rng.randint(0, 10)
            batch = it.next_batch(size)
            got += batch
            if len(batch) < size:
                break
    assert got == oracle_sequence(seed, reverse, step, 10 ** 6), (seed, reverse, step)
    assert it.next_batch(0) == [] and it.next_batch(3) == []
    assert rejects(lambda: it.next_batch(-1))

# --- Part 6: IPv6, the worked example and the canonical-form rules ---
assert list(itertools.islice(IPV6Iterator("2001:DB8:0:0:0:0:0:FFFE"), 4)) == \
    ["2001:db8::fffe", "2001:db8::ffff", "2001:db8::1:0", "2001:db8::1:1"]
CANON = {
    "2001:0db8:0000:0000:0001:0000:0000:0001": "2001:db8::1:0:0:1",    # tie between two runs: leftmost
    "2001:db8:0:1:1:1:1:1": "2001:db8:0:1:1:1:1:1",
    "2001:db8:0:1:0:1:1:1": "2001:db8:0:1:0:1:1:1",                    # a single zero group stays "0"
    "2001:db8:0:0:1:0:0:0": "2001:db8:0:0:1::",                        # the longer, trailing run wins
    "0:0:0:0:0:0:0:0": "::", "0:0:0:0:0:0:0:1": "::1", "1:0:0:0:0:0:0:0": "1::",
    "ABCD:EF01:0:0:0:0:0:2": "abcd:ef01::2", "1:2:3:4:5:6:7:8": "1:2:3:4:5:6:7:8",
    "0:1:0:0:2:0:0:0": "0:1:0:0:2::", "1:0:0:2:0:0:3:4": "1::2:0:0:3:4",
}
for text, want in CANON.items():
    assert int_to_ip6(parse_ip6(text)) == want, text
    assert next(IPV6Iterator(text)) == want, text
assert parse_ip6("::") == 0 and parse_ip6("::1") == 1 and parse_ip6("1::") == 1 << 112
assert parse_ip6("1:2:3:4:5:6:7::") == 0x0001000200030004000500060007 << 16
assert parse_ip6("::2:3:4:5:6:7:8") == 0x0002000300040005000600070008
assert parse_ip6("a::B") == parse_ip6("A::b") == parse_ip6("000A:0:0:0:0:0:0:000b")
assert list(IPV6Iterator("ffff:ffff:ffff:ffff:ffff:ffff:ffff:fffe")) == \
    ["ffff:ffff:ffff:ffff:ffff:ffff:ffff:fffe", "ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff"]
assert list(IPV6Iterator("::1", reverse=True)) == ["::1", "::"]
assert list(IPV6Iterator("2001:db8::7/128")) == ["2001:db8::7"]
assert list(IPV6Iterator("2001:db8::5/126")) == ["2001:db8::4", "2001:db8::5", "2001:db8::6", "2001:db8::7"]
assert list(IPV6Iterator("2001:db8::5/126", reverse=True)) == \
    ["2001:db8::7", "2001:db8::6", "2001:db8::5", "2001:db8::4"]
assert next(IPV6Iterator("2001:db8::5/0")) == "::"
assert next(IPV6Iterator("2001:db8::5/0", reverse=True)) == "ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff"
assert next(IPV6Iterator("2001:db8::5")) == "2001:db8::5"                             # a bare address starts at itself
assert list(IPV6Iterator("2001:db8::ffff:fff0/124", step=5)) == \
    ["2001:db8::ffff:fff0", "2001:db8::ffff:fff5", "2001:db8::ffff:fffa", "2001:db8::ffff:ffff"]
assert list(IPV6Iterator("2001:db8::ffff:fff0/124", step=6)) == \
    ["2001:db8::ffff:fff0", "2001:db8::ffff:fff6", "2001:db8::ffff:fffc"]
assert block_bounds6(parse_ip6("2001:db8::5"), 0) == (0, MAX_IP6)
assert IPV6Iterator("2001:db8::fff0/124").next_batch(100)[-1] == "2001:db8::ffff"
assert IPV6Iterator("::").next_batch(0) == [] and rejects(lambda: IPV6Iterator("::").next_batch(-1))
assert rejects(lambda: IPV6Iterator("::", step=0))

BAD6 = ["", ":", ":::", "::::", "1::2::3", "1:2:3:4:5:6:7", "1:2:3:4:5:6:7:8:9", "1:2:3:4:5:6:7:8::",
        "::1:2:3:4:5:6:7:8", ":1:2:3:4:5:6:7", "1:2:3:4:5:6:7:", "1::2:", ":1::2", "1:::2", "12345::", "g::",
        "::1.2.3.4", "::ffff:1.2.3.4", "fe80::1%eth0", "[::1]", " ::1", "::1\n", "::1 ", "+1::", "-1::",
        "::/", "::/-1", "::/129", "::/08", "::/00", "::/1/2", "::/8\n", "::/ 8", "::/٣"]
for s in BAD6:
    assert rejects(lambda: IPV6Iterator(s)), repr(s)

# --- Part 6: independent oracle, ipaddress parses, masks and formats; nothing from the solution is called ---
MAX6 = 2 ** 128 - 1


def oracle6_bounds(s):
    ip_part, slash, prefix_part = s.partition("/")
    if "%" in ip_part or "." in ip_part:                # zone ids and embedded IPv4 are out of scope
        raise ValueError(ip_part)
    start = int(ipaddress.IPv6Address(ip_part))
    if not slash:
        return start, 0, MAX6
    if not (prefix_part.isascii() and prefix_part.isdigit()) or prefix_part != str(int(prefix_part)):
        raise ValueError(f"bad prefix {prefix_part!r}")
    net = ipaddress.IPv6Network(f"{ip_part}/{prefix_part}", strict=False)
    return start, int(net.network_address), int(net.broadcast_address)


def oracle6_sequence(s, reverse, step, count):
    start, lo, hi = oracle6_bounds(s)
    out, cur = [], start
    if "/" in s:                                      # a block is walked whole, from its own end
        cur = hi if reverse else lo
    while len(out) < count and lo <= cur <= hi:
        out.append(oracle6_text(cur))
        cur += -step if reverse else step
    return out


def oracle6_text(value):
    addr = ipaddress.IPv6Address(value)
    if addr.ipv4_mapped is None:
        return addr.compressed
    # newer Pythons print ::ffff:0:0/96 with a dotted tail; the canonical form here is all hexadecimal
    return "::ffff:%x:%x" % ((value >> 16) & 0xFFFF, value & 0xFFFF)


def exploded6(value):
    return ":".join(format((value >> shift) & 0xFFFF, "04x") for shift in range(112, -1, -16))


def rand6_value():
    # many zero groups, so that runs, ties and lone zeros all occur often
    groups = [rng.choice([0, 0, 0, 0xFFFF, rng.getrandbits(rng.randint(1, 16))]) for _ in range(8)]
    return int("".join(f"{g:04x}" for g in groups), 16)


def rand6():
    return oracle6_text(rand6_value())


for s in BAD6:                                          # the oracle agrees on every rejected string
    assert rejects(lambda: oracle6_bounds(s)), repr(s)

def padded(g):
    return format(g, "x").zfill(rng.randint(1, 4))      # leading zeros up to four digits, never fewer than needed


# round trip against ipaddress: format, and parse every spelling of the same address
for _ in range(5000):
    value = rand6_value()
    addr = ipaddress.IPv6Address(value)
    assert int_to_ip6(value) == oracle6_text(value), hex(value)
    groups = [(value >> sh) & 0xFFFF for sh in range(112, -1, -16)]
    spellings = [oracle6_text(value), oracle6_text(value).upper(), exploded6(value), exploded6(value).upper(),
                 ":".join(f"{g:x}" for g in groups), ":".join(padded(g) for g in groups)]
    # every '::' placement over a run of zero groups, maximal or not, at either end or in the middle
    for i in range(8):
        for j in range(i + 1, 9):
            if all(g == 0 for g in groups[i:j]):
                spellings.append(":".join(f"{g:x}" for g in groups[:i]) + "::" + ":".join(f"{g:x}" for g in groups[j:]))
    for text in spellings:
        assert parse_ip6(text) == value, (text, hex(value))
        assert next(IPV6Iterator(text)) == oracle6_text(value), text
assert int_to_ip6(0) == "::" and int_to_ip6(MAX6) == "ffff:" * 7 + "ffff"

# small blocks (/120 to /128): drain fully and compare address by address
for _ in range(1500):
    seed = f"{rand6()}/{rng.randint(120, 128)}"
    reverse, step = rng.random() < 0.5, rng.randint(1, 5)
    assert list(IPV6Iterator(seed, reverse=reverse, step=step)) == \
        oracle6_sequence(seed, reverse, step, 10 ** 6), (seed, reverse, step)

# any prefix: a step that is a fraction of the block drains it in at most ~40 calls (so the start at the
# block's own end and the stop past the other end are checked, with steps beyond 64 bits too)
for _ in range(1500):
    seed = f"{rand6()}/{rng.randint(0, 128)}"
    reverse, size = rng.random() < 0.5, 2 ** (128 - int(seed.partition("/")[2]))
    step = rng.randint(max(1, size // 40), size)
    assert list(IPV6Iterator(seed, reverse=reverse, step=step)) == \
        oracle6_sequence(seed, reverse, step, 10 ** 6), (seed, reverse, step)

# a bare address: a seed within a few steps of the end it walks toward is drained fully; a random seed
# checks the start
for _ in range(1500):
    reverse, step = rng.random() < 0.5, rng.choice([1, 1, 2, 3, 7, 2 ** 16, 2 ** 64 + 1])
    gap = rng.randint(0, 20 * step)
    seed = oracle6_text(gap if reverse else MAX6 - gap)
    assert list(IPV6Iterator(seed, reverse=reverse, step=step)) == \
        oracle6_sequence(seed, reverse, step, 10 ** 6), (seed, reverse, step)
    seed = rand6() + rng.choice(["", f"/{rng.randint(0, 128)}"])
    assert list(itertools.islice(IPV6Iterator(seed, reverse=reverse, step=step), 5)) == \
        oracle6_sequence(seed, reverse, step, 5), (seed, reverse, step)

# random corruptions of valid inputs: rejected exactly when the oracle rejects them
ALPHABET6 = "0123456789abcdefABCDEFgx:::./ -+%\n٣"
n_rejected6 = 0
for _ in range(20000):
    base = rng.choice([oracle6_text(rand6_value()), exploded6(rand6_value())])
    chars = list(base + rng.choice(["", f"/{rng.randint(0, 128)}"]))
    for _ in range(rng.randint(1, 3)):
        i, op = rng.randrange(len(chars) + 1), rng.randrange(3)
        if op == 0:
            chars.insert(i, rng.choice(ALPHABET6))
        elif i < len(chars):
            chars[i:i + 1] = [] if op == 1 else [rng.choice(ALPHABET6)]
    s = "".join(chars)
    oracle_rejects = rejects(lambda: oracle6_bounds(s))
    assert rejects(lambda: IPV6Iterator(s)) == oracle_rejects, repr(s)
    if oracle_rejects:
        n_rejected6 += 1
    else:
        assert list(itertools.islice(IPV6Iterator(s), 3)) == oracle6_sequence(s, False, 1, 3), repr(s)
assert min(n_rejected6, 20000 - n_rejected6) > 2000

# next_batch interleaved with next() on IPv6 blocks
for _ in range(500):
    seed = f"{rand6()}/{rng.randint(122, 128)}"
    reverse, step = rng.random() < 0.5, rng.randint(1, 4)
    it, got = IPV6Iterator(seed, reverse=reverse, step=step), []
    while True:
        if rng.random() < 0.3:
            try:
                got.append(next(it))
            except StopIteration:
                break
        else:
            size = rng.randint(0, 10)
            batch = it.next_batch(size)
            got += batch
            if len(batch) < size:
                break
    assert got == oracle6_sequence(seed, reverse, step, 10 ** 6), (seed, reverse, step)
    assert it.next_batch(0) == [] and it.next_batch(3) == []

# --- Part 7: the examples, the limits, a dynamic-programming minimum, and ipaddress ---
assert cidr_cover("10.0.0.3", 7) == ["10.0.0.3/32", "10.0.0.4/30", "10.0.0.8/31"]
assert cidr_cover("192.168.0.0", 1000) == ["192.168.0.0/23", "192.168.2.0/24", "192.168.3.0/25",
                                           "192.168.3.128/26", "192.168.3.192/27", "192.168.3.224/29"]
assert cidr_cover("0.0.0.0", 2 ** 32) == ["0.0.0.0/0"]
assert cidr_cover("255.255.255.255", 1) == ["255.255.255.255/32"]
assert cidr_cover("128.0.0.0", 2 ** 31) == ["128.0.0.0/1"]
assert len(cidr_cover("0.0.0.1", 2 ** 32 - 2)) == 62                  # sizes 1 .. 2^30 growing, then 2^30 .. 1 shrinking
for bad_ip, bad_n in [("1.2.3", 5), ("1.2.3.4", 0), ("1.2.3.4", -3), ("255.255.255.255", 2), ("0.0.0.1", 2 ** 32)]:
    assert rejects(lambda: cidr_cover(bad_ip, bad_n)), (bad_ip, bad_n)


def cover_by_search(first, n):
    """Fewest aligned blocks that tile first .. first + n - 1, and how many tilings use that many."""
    best = [(0, 1)] + [None] * n                      # best[i] = (fewest blocks, ways) to tile the first i addresses
    for i in range(1, n + 1):
        options = []
        for k in range(33):                           # the block that ends the tiling of i addresses has size 2^k
            begin = first + i - 2 ** k                # its first address
            if i >= 2 ** k and begin % 2 ** k == 0:
                options.append((best[i - 2 ** k][0] + 1, best[i - 2 ** k][1]))
        fewest = min(count for count, _ in options)
        best[i] = (fewest, sum(ways for count, ways in options if count == fewest))
    return best[n]


for _ in range(1500):
    shift = rng.randint(0, 8)                         # starts near multiples of 2^shift, where block sizes change
    first = min(MAX_ADDR - 300, max(0, (rng.getrandbits(32 - shift) << shift) + rng.randint(-5, 5)))
    n = rng.randint(1, 300)
    blocks = cidr_cover(str(ipaddress.IPv4Address(first)), n)
    covered = []
    for text in blocks:
        net = ipaddress.IPv4Network(text)             # strict: raises if the address has host bits set
        covered += range(int(net.network_address), int(net.broadcast_address) + 1)
    assert covered == list(range(first, first + n)), (first, n, blocks)        # exactly the range, in order, no overlap
    assert (len(blocks), 1) == cover_by_search(first, n), (first, n, blocks)   # fewest blocks, and the only cover that few

for _ in range(1500):
    first = rng.getrandbits(rng.randint(1, 32))
    n = rng.randint(1, MAX_ADDR + 1 - first)
    first_addr, last_addr = ipaddress.IPv4Address(first), ipaddress.IPv4Address(first + n - 1)
    expected = [str(net) for net in ipaddress.summarize_address_range(first_addr, last_addr)]
    assert cidr_cover(str(first_addr), n) == expected, (first, n)

print("all checks passed")
```

</details>

</details>
