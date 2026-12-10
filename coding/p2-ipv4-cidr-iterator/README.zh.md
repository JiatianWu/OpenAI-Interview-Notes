# IPv4 / CIDR 迭代器

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE | bit-manipulation, iterator, string | 6 个部分 + 附加题 |
<!-- meta:end -->

## 题目

IPv4 地址写成用点分隔的四个十进制段，形如 `"a.b.c.d"`。每段的值在 `0` 到 `255` 之间，并且不带前导零：值为 `0` 的段只写一个 `0`。所以 `"1.2.3.4"` 和 `"0.0.0.0"` 合法，`"1.2.03.4"` 和 `"1.2.00.4"` 不合法。这样的地址对应 32 位整数 $a \cdot 2^{24} + b \cdot 2^{16} + c \cdot 2^{8} + d$，地址的大小和迭代顺序都由这个整数决定：`0.0.0.0` 是最小的地址，`255.255.255.255` 是最大的地址。

用同一个类 `IPV4Iterator` 实现 Part 1 到 Part 5，每个部分都在前一部分的基础上扩展构造函数和迭代行为。Part 6 要求为 IPv6 地址提供同样的接口，写成第二个类 `IPV6Iterator`。Part 7 是一个独立的函数。遇到以下任一情况，构造函数抛出 `ValueError`：参数 `ip_or_cidr` 不能按点恰好拆成四段；某一段的写法不符合上面的形式；某一段的值超过 `255`。每个部分的非法参数都抛出 `ValueError`，所以一个输入同时违反几条规则时，可以由最先执行的那项检查拒绝。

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

例如，从 `192.0.2.254` 开始：

```text
call 1: 192.0.2.254
call 2: 192.0.2.255
call 3: 192.0.3.0    # 最后一段超过 255，向前一段进位
call 4: 192.0.3.1
```

### Part 2 —— 反向迭代

构造函数新增参数 `reverse: bool = False`。`reverse=False` 时行为和 Part 1 相同。`reverse=True` 时，迭代按数值递减的顺序产生地址：从 `ip_or_cidr` 开始，到 `0.0.0.0` 为止，两端都包含。之后再调用就抛出 `StopIteration`。如果 `ip_or_cidr` 本身就是 `"0.0.0.0"`，就只产生这一个地址。

```py
class IPV4Iterator:
    def __init__(self, ip_or_cidr: str, reverse: bool = False) -> None:
        """reverse=False keeps Part 1's behaviour. reverse=True walks backward from (and
        including) ip_or_cidr, in decreasing numeric order, down to and including 0.0.0.0."""
```

例如，从 `192.0.2.1` 开始，`reverse=True`：

```text
call 1: 192.0.2.1
call 2: 192.0.2.0
call 3: 192.0.1.255   # 向前一段借位
call 4: 192.0.1.254
```

### Part 3 —— 限制在 CIDR 块内

现在 `ip_or_cidr` 也可以写成 `"a.b.c.d/prefix"`，表示一个 *CIDR 块*。`prefix` 是 `0` 到 `32` 之间的整数，和地址段一样不带前导零；写法不符合要求，或者值不在 `0`-`32` 之间时，构造函数抛出 `ValueError`。

把地址看成 32 位整数，它的低 `32 - prefix` 位清零后就是块的*网络地址*（network address）；网络地址的这些低位全部置 1 后，就是*广播地址*（broadcast address）。等价地说，网络地址是地址和*掩码*（mask）按位与的结果，这个掩码的前 `prefix` 位都是 1。块由网络地址到广播地址之间的所有地址组成，两端都包含在内。给定的地址一定在块内，但不一定是网络地址：`203.0.113.100/28` 表示的块是 `203.0.113.96`–`203.0.113.111`。

带前缀时，不管给的是块内哪个地址，迭代都覆盖整个块：正向从网络地址开始，产生广播地址之后停止；反向从广播地址开始，产生网络地址之后停止。像 Part 1、Part 2 那样的裸地址，仍然从地址本身开始。`/32` 块只有一个地址，就是 `ip_or_cidr` 本身。`/0` 块是整个地址空间：正向从 `0.0.0.0` 走到 `255.255.255.255`，反向则反过来。

例如，`203.0.113.100/28` 表示块 `203.0.113.96`–`203.0.113.111`：

```text
forward: 203.0.113.96, 203.0.113.97, ..., 203.0.113.111     （16 个地址，从网络地址到广播地址）
reverse: 203.0.113.111, 203.0.113.110, ..., 203.0.113.96     （16 个地址，从广播地址到网络地址）
```

几个特殊的前缀：`IPV4Iterator("198.51.100.77/32")` 只产生 `"198.51.100.77"`；`IPV4Iterator("198.51.100.17/31")` 依次产生 `"198.51.100.16"` 和 `"198.51.100.17"`；`IPV4Iterator("10.20.30.40/0")` 从 `"0.0.0.0"` 开始，正向要一直走到 `"255.255.255.255"` 才停止。

### Part 4 —— 步长

构造函数新增参数 `step: int = 1`。`step` 必须是正整数，`step <= 0` 时抛出 `ValueError`。每次调用 `__next__`，当前位置都沿 `reverse` 选定的方向移动 `step` 个地址；产生的第一个地址仍然是遍历的起点（见 Part 3），不受 `step` 影响。下一个要产生的地址一旦超出允许范围，迭代就停止。允许范围是 `0.0.0.0`–`255.255.255.255`，或者 Part 3 的 CIDR 块。`step` 大于 `1` 时，一步可能直接跳过边界，而不会正好落在边界上；边界以外的地址一个也不会产生。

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

### Part 5 —— 批量读取

新增方法 `next_batch(size: int) -> list[str]`。它从当前位置开始返回最多 `size` 个地址，相当于连续调用 `size` 次 `__next__`，把结果收集成一个列表。区别是它自己从不抛出 `StopIteration`：剩下的地址不足 `size` 个时，只返回剩下的这些；一个地址都不剩时，返回空列表。`size` 必须是非负整数，`size < 0` 时抛出 `ValueError`。`size == 0` 时总是返回 `[]`，既不抛出异常，也不移动当前位置，不管迭代器是否已经耗尽。

```py
class IPV4Iterator:
    def next_batch(self, size: int) -> list[str]:
        """Returns up to size addresses from the current position, in the same order __next__
        would produce them. Returns fewer than size once fewer remain, [] once none remain.
        Raises ValueError if size < 0."""
```

例如，块 `203.0.113.16/28`（16 个地址，`203.0.113.16`–`203.0.113.31`）：

```text
it = IPV4Iterator("203.0.113.16/28")
it.next_batch(5)    -> ["203.0.113.16", "203.0.113.17", "203.0.113.18", "203.0.113.19", "203.0.113.20"]
it.next_batch(100)  -> 剩下的 11 个地址，最后一个是 "203.0.113.31"
it.next_batch(5)    -> []
```

### Part 6 —— IPv6

IPv6 地址是一个 128 位整数，写成用冒号分隔的八个*组*（group），每组 16 位。每组写成 1 到 4 个十六进制数字（`0`-`9`、`a`-`f`、`A`-`F`；不区分大小写，允许前导零），所以 `2001:0DB8:0:0:0:0:0:1` 是一个地址。最左边的组是最高的 16 位。地址的大小和迭代顺序都由整数值决定：`::`（全零）是最小的地址，`ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff` 是最大的地址。

地址可以写成*压缩*（compressed）形式：符号 `::` 代表一个或多个连续的、值为 `0` 的组，代表的组数正好把总数补足到八组。`::` 最多出现一次，可以在开头、结尾或中间（`::1`、`1::`、`1::2`，以及单独的 `::`）。`::` 至少代替一组，所以它两边加起来最多写出七组。没有 `::` 时必须正好写出八组。其他写法都不合法，包括：点分十进制的 IPv4 写法、`%eth0` 这样的区域标识（zone id）、方括号、正负号、空白、超过四位的组、空组（如 `:1::2`、`1::2:` 或 `:::`）、出现不止一次的 `::`，以及两边已经写满八组的 `::`。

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

例如，从 `2001:DB8:0:0:0:0:0:FFFE` 开始：

```text
call 1: 2001:db8::fffe    # 输入本身，写成规范形式
call 2: 2001:db8::ffff
call 3: 2001:db8::1:0     # 最后一组溢出，向前一组进位；连续零组变短了
call 4: 2001:db8::1:1
```

### Part 7 —— 用 CIDR 块覆盖一段区间（可选）

给定起始地址 `ip` 和个数 `n`，用 CIDR 块恰好覆盖 `ip`、`ip + 1`、……、`ip + n - 1` 这 `n` 个连续地址：所有块的并集正好是这 `n` 个地址，不多也不少。每个块写成 `"网络地址/prefix"`，其中的地址是这个块自己的网络地址（低 `32 - prefix` 位都是 `0`）。返回块数最少的方案，块按地址从小到大排列。`n` 至少为 `1`，并且最后一个地址不能超过 `255.255.255.255`；不满足这两条，或者 `ip` 不是合法地址时，函数抛出 `ValueError`。

```py
def cidr_cover(ip: str, n: int) -> list[str]:
    """Returns the fewest CIDR blocks whose union is exactly the n addresses ip, ip + 1, ...,
    ip + n - 1, in increasing address order, each as "network_address/prefix". Raises ValueError
    if ip is invalid, n < 1, or the last address would exceed 255.255.255.255."""
```

例如，从 `10.0.0.3` 到 `10.0.0.9` 的 7 个地址，以及从 `192.168.0.0` 开始的 1000 个地址：

```text
cidr_cover("10.0.0.3", 7)  -> ["10.0.0.3/32", "10.0.0.4/30", "10.0.0.8/31"]       # 1 + 4 + 2 个地址
cidr_cover("192.168.0.0", 1000) -> ["192.168.0.0/23", "192.168.2.0/24", "192.168.3.0/25",
                                    "192.168.3.128/26", "192.168.3.192/27", "192.168.3.224/29"]   # 512 + 256 + 128 + 64 + 32 + 8
```

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认几点：

- 非法输入是在构造函数里立刻报错（这里的做法），还是等到第一次调用 `__next__` 时才报错。
- 参数是 CIDR 块时，其中的地址是否必须已经是网络地址（`ipaddress.IPv4Network(s)` 就这样要求），还是可以像这里一样是块内任意地址（`strict=False`）。
- 遍历一个块时，是像这里一样从网络地址开始覆盖整个块，还是从给定的地址开始。如果是后者，`_cursor` 保持为 `start` 即可。
- 对 IPv6，是否接受点分的 IPv4 尾部或区域标识（这里一律拒绝）。

### Part 1

把每个地址看成一个 32 位整数，左边的段在高位；格式化时用 24、16、8、0 这四个移位量取出四个字节，把整数转回字符串。地址变成整数之后，“数值递增”就只是 `+= 1`，某一段超过 255 时的进位由加法自动完成，不需要手写逐段进位的逻辑。每次调用用到的状态只有几个整数，所以不管遍历要走多远，`__next__` 每次都只做 $O(1)$ 的工作，对象占用的内存也是 $O(1)$。这一点很重要，因为遍历可能很长：从 `0.0.0.0` 开始，一次完整的正向遍历有 $2^{32} = 4{,}294{,}967{,}296$ 个地址。如果事先把它们全部生成为字符串列表，内存放不下：每个字符串都是一个约 60 字节的独立对象（在 CPython 3.11 上，`sys.getsizeof("255.255.255.255")` 是 64），列表还要为每个字符串存一个 8 字节的指针，整个地址空间需要约 300 GB 量级的内存。

```python
import re

OCTET_RE = re.compile(r"\A(0|[1-9][0-9]{0,2})\Z")  # warning: \A and \Z, since $ also matches before a trailing "\n"
MAX_IP = (1 << 32) - 1  # 255.255.255.255


def ip_to_int(ip: str) -> int:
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

### Part 2

`reverse` 只改变每次移动的方向。`__next__` 把游标同时和范围的两端比较，哪个方向越界都会停下，所以两个方向共用同一个 `__next__`。

```python
def __init__(self, ip_or_cidr: str, reverse: bool = False) -> None:
    """reverse=False keeps Part 1's behaviour. reverse=True walks backward from (and
    including) ip_or_cidr, in decreasing numeric order, down to and including 0.0.0.0."""
    self._cursor = ip_to_int(ip_or_cidr)
    self._reverse = reverse
    self._lo, self._hi = 0, MAX_IP


def __next__(self) -> str:
    # we check both ends, so one __next__ stops either direction
    # warning: self._cursor is a plain Python int, so decrementing past 0 just makes it negative;
    # it does not wrap around the way a fixed-width unsigned counter would, and this comparison
    # alone catches the underflow, no separate "would this go negative" check is needed
    if self._cursor < self._lo or self._cursor > self._hi:
        raise StopIteration
    ans = int_to_ip(self._cursor)
    self._cursor += -1 if self._reverse else 1
    return ans


IPV4Iterator.__init__ = __init__  # attach to the class defined in Part 1
IPV4Iterator.__next__ = __next__
```

### Part 3

掩码的低 `32 - prefix` 位是 `0`，其余位是 `1`。把地址的这些低位清零得到网络地址，置 1 得到广播地址。`prefix == 0` 意味着要移位整整 32 位。这在 Python 里没有问题：`0xFFFFFFFF << 32` 只是一个更宽的整数，低 32 位全是 `0`，所以 `start & mask` 已经是 `0`，而 `& 0xFFFFFFFF` 只是让掩码本身保持 32 位宽。在 C 或 Java 里，把 32 位整数移位 32 位是未定义行为，或者值保持不变，`/0` 块就会算错。Part 2 的 `__next__` 完全不用改：它本来就只看 `self._lo`/`self._hi`，现在这两个值来自块，而不是整个地址空间。要改的只有构造函数：带前缀时，游标从块的一端出发，沿着遍历方向离开这一端，而不是从给定的地址出发。

```python
PREFIX_RE = re.compile(r"\A(0|[1-9][0-9]?)\Z")


def parse_prefix(prefix: str) -> int:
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
    # the mask has 1 in the top prefix bits and 0 in the low 32 - prefix host bits
    # we clear the host bits to get the network address, and set them to get the broadcast address
    n_host_bits = 32 - prefix
    # warning: prefix == 0 shifts by 32; fine for a Python int (its low 32 bits come out 0),
    # but a 32-bit int in C/Java shifted by 32 is undefined or unchanged, and /0 comes out wrong
    mask = (0xFFFFFFFF << n_host_bits) & 0xFFFFFFFF
    network = start & mask
    broadcast = network + (1 << n_host_bits) - 1
    return network, broadcast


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


IPV4Iterator.__init__ = __init__  # attach to the class of Part 1; Part 2's __next__ needs no change
```

### Part 4

`step` 只改变每次跳跃的距离，边界检查仍然是一个简单的比较：一步跳出 `self._lo`/`self._hi` 时，和步长为 `1` 时一样会被拦下，区别只是它可能跳过边界地址，而不是正好落在上面。

```python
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


def __next__(self) -> str:
    # a jump past self._lo or self._hi is caught by the same comparison as a jump of 1
    if self._cursor < self._lo or self._cursor > self._hi:
        raise StopIteration
    ans = int_to_ip(self._cursor)
    self._cursor += -self._step if self._reverse else self._step
    return ans


IPV4Iterator.__init__ = __init__
IPV4Iterator.__next__ = __next__
```

### Part 5

`next_batch` 就是有上限地连续调用 `__next__`，所以自动继承了上面所有的停止规则，不用重新推导。

```python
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


IPV4Iterator.next_batch = next_batch
```

如果调用方在 `len(batch) < size` 时停止读取，就必须用 `size > 0`：`size == 0` 时这个条件是 `0 < 0`，永远不成立，循环一个地址也拿不到，却永远不会结束。

| 方法 | 每次调用的时间 | 额外内存 |
| --- | --- | --- |
| `__init__` | $O(1)$ | $O(1)$ |
| `__next__` | $O(1)$ | $O(1)$ |
| `next_batch(size)` | $O(k)$，$`k`$ 为返回的地址数 | $O(k)$ |

### Part 6

变的只有位宽和文本形式。地址仍然是一个整数，游标仍然是整数，`_lo`/`_hi` 仍然限定遍历的范围，所以 Part 2 到 Part 5 把 `32` 换成 `128` 就能沿用。Python 的 int 是任意精度的，128 位的值不需要任何特殊处理。在使用定长整数的语言里，游标要拆成两个 64 位字：自增是一次带进位的加法，低位字溢出时向高位字进位；边界比较先比较高位字。`next_batch` 只调用 `next(self)`，所以 `IPV6Iterator` 直接借用 Part 5 的函数，不用改。

解析时先按 `::` 切开。没有 `::` 时，文本必须正好是八组；有一个 `::` 时，两侧分别解析（任何一侧都可以为空），中间零组的个数就是八减去已写出的组数，而且必须至少为一。每一组都用 `[0-9A-Fa-f]{1,4}` 检查，单这一条就排除了正负号、空格、`%`、`.`、过长的组，以及冒号之间的空片段。

格式化时扫描八个组，找出所有极大的连续零组，记下长度最大的第一段；这一段长度至少为 2 时，就在它的位置写 `::`。如果把扫描里的 `>` 换成 `>=`，并列时被压缩的就会变成最右边的一段，而这正是 RFC 5952 禁止的。

```python
GROUP_RE = re.compile(r"\A[0-9A-Fa-f]{1,4}\Z")
PREFIX6_RE = re.compile(r"\A(0|[1-9][0-9]{0,2})\Z")
MAX_IP6 = (1 << 128) - 1  # ffff:ffff:ffff:ffff:ffff:ffff:ffff:ffff


def parse_groups(text: str) -> list[int]:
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
    if not PREFIX6_RE.match(prefix):
        raise ValueError(f"bad prefix {prefix!r}: must be digits with no leading zero")
    value = int(prefix)
    if value > 128:
        raise ValueError(f"prefix {value} out of range 0-128")
    return value


def block_bounds6(start: int, prefix: int) -> tuple[int, int]:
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


IPV6Iterator.next_batch = IPV4Iterator.next_batch  # next_batch only calls next(self), so it is shared as is
```

解析和格式化都只看八个组，所以都是 $O(1)$；`__next__` 和 IPv4 一样，时间和内存都是 $O(1)$。完整遍历一个 IPv6 块就是另一回事了：一个 `/64` 块有 $2^{64}$ 个地址，所以调用方必须用 `next_batch` 或 `islice` 给遍历设上限。

### Part 7

从区间的左端开始覆盖。包含 `ip` 的块不可能从 `ip` 之前开始，所以它正好从 `ip` 开始。它的大小 $2^k$ 受两条限制：一是必须对齐，即 $2^k$ 整除这个地址；二是必须放得下，即不超过还没覆盖的地址个数。设 $S$ 是同时满足这两条限制的最大大小。取 $S$ 总是对的。假设某个最优方案的第一块比 $S$ 小，那么凡是起点落在从 `ip` 开始的这 $S$ 个地址里的块，都整个落在这 $S$ 个地址里面：两个对齐的块要么嵌套、要么不相交，而比 $S$ 大的块会违反两条限制之一。于是至少有两个块铺满这 $S$ 个地址，换成一个块就能减少块数。从这个块的末尾开始重复同样的选择，就得到下面的贪心循环。同样的论证还说明，块数最少的方案是唯一的。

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

受对齐限制时，块的大小严格增大（这时块的大小等于当前地址最低位的 1 对应的值，放下这个块之后，下一个地址最低位的 1 更高）；受剩余个数限制时，块的大小严格减小（块比剩余个数的一半还大，放下之后剩下的不到一半）。所以最多有 $2 \cdot 32$ 个块，每块一步，每步 $O(1)$。

### 追问

- 如果要接受内嵌的 IPv4 尾部（如 `::ffff:192.0.2.1`），就用上面的 IPv4 规则解析最后 32 位；这个尾部在八组里算两组。
- 同样的贪心把 32 换成 128，就能覆盖 IPv6 区间（最多 $2 \cdot 127$ 个块）。如果区间由首尾两个地址给出，取 `n = last - first + 1`。
- 如果用一个类同时支持两种地址族，可以根据地址部分是否含有 `:` 来分派，并把位宽和对应的一对解析、格式化函数存在实例上。
- 如果要在遍历 CIDR 块时排除其中某些子块，遇到被排除的子块就直接跳到它的广播地址之后（反向时往回跳到它的网络地址之前），而不是一次前进一个地址。
- 遍历多个 CIDR 块的并集，需要先把这些块合并成互不相交、排好序的区间，这样重叠的部分才不会产生两次。
- 多个调用方同时使用同一个 `IPV4Iterator` 时，会在 `self._cursor` 上产生竞争。给 `__next__` 里的读-改-写加锁，或者给每个线程分配一段预先算好的子区间，都能避免两个调用方拿到同一个地址。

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
