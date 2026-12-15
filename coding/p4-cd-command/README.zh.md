# cd 命令 / 路径解析

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | string-processing, stack, symlinks | 4 个部分 |
<!-- meta:end -->

## 题目

实现函数 `cd`，用于计算在 shell 中执行 `cd destination` 之后 `pwd` 会输出的绝对路径（从 Part 3 起，改为计算 `cd -P destination` 后 `pwd` 输出的物理路径）。前三个部分依次为函数增加一个参数：`cd_relative` 处理相对路径目标，`cd_absolute` 增加对绝对路径和 `~` 的支持，`cd` 进一步支持符号链接（symbolic link）。最后一个部分不写代码，而是探讨真实 shell 的执行机制。

<details>
<summary>English Original</summary>

Implement `cd`, a function that computes the absolute path `pwd` would print after running `cd destination`
in a shell (from Part 3 on, the physical path that `cd -P destination` followed by `pwd` prints). The
function grows a parameter at a time across three parts: `cd_relative` takes a relative destination,
`cd_absolute` adds absolute destinations and `~`, and `cd` adds symbolic links. A final part asks about the
real shell command instead of code.

</details>

### Part 1 —— 规范化相对路径

- `cwd` 是已规范化的绝对路径（例如 `"/srv/www/docs"`）：以 `/` 开头，不含 `.` 或 `..` 分量，不含连续 `/` 产生的空分量，且末尾不带 `/`（`cwd == "/"` 除外）。
- `destination` 是相对路径（从不以 `/` 开头），可能包含 `.`（留在原地）、`..`（返回上一级）、连续斜杠以及末尾斜杠。

从 `cwd` 出发，沿 `destination` 逐个分量解析，返回最终位置的规范化绝对路径。若已在根目录 `/` 时继续向上，仍停留在 `/`，不报错。

```py
def cd_relative(cwd: str, destination: str) -> str:
    ...
```

```text
cd_relative("/srv/www/docs", "guides")               -> "/srv/www/docs/guides"
cd_relative("/srv/www/docs", "../assets")             -> "/srv/www/assets"
cd_relative("/srv/www/docs", "../guides/v2/")         -> "/srv/www/guides/v2"
cd_relative("/srv/www/docs", "./guides/")             -> "/srv/www/docs/guides"
cd_relative("/srv/www/docs", "../guides/v2/../")      -> "/srv/www/guides"
cd_relative("/srv/www", "../../../static")            -> "/static"        （先被限制在根目录，再向下）
cd_relative("/", "../..")                             -> "/"
cd_relative("/srv/www/docs", "../../logs/./today//")  -> "/srv/logs/today"
```

<details>
<summary>English Original</summary>

`cwd` is given as an absolute, already-normalized path such as `"/srv/www/docs"`: it starts with `/`,
contains no `.` or `..` segment, no empty segment from a repeated `/`, and no trailing `/` (except `cwd
== "/"` itself). `destination` is relative (it never starts with `/`) and may contain `.` (stay), `..`
(go up one level), repeated slashes, and a trailing slash. Compute the absolute, normalized result of
starting at `cwd` and following `destination` component by component. Going above `/` leaves you at `/`
instead of erroring.

```text
cd_relative("/srv/www/docs", "guides")               -> "/srv/www/docs/guides"
cd_relative("/srv/www/docs", "../assets")             -> "/srv/www/assets"
cd_relative("/srv/www/docs", "../guides/v2/")         -> "/srv/www/guides/v2"
cd_relative("/srv/www/docs", "./guides/")             -> "/srv/www/docs/guides"
cd_relative("/srv/www/docs", "../guides/v2/../")      -> "/srv/www/guides"
cd_relative("/srv/www", "../../../static")            -> "/static"        (clamped at root, then descends)
cd_relative("/", "../..")                             -> "/"
cd_relative("/srv/www/docs", "../../logs/./today//")  -> "/srv/logs/today"
```

</details>

### Part 2 —— 绝对路径与 `~`

扩展函数，使 `destination` 还可以是绝对路径（以 `/` 开头）或以 `~` 开头。`~` 表示调用者的主目录（home directory），由参数 `home` 显式给出（同样是规范化的绝对路径）。`~` 的处理规则如下：

- `~` 展开为 `home` 本身。
- `~/rest` 展开为 `home` 与 `rest` 拼接后的路径，`rest` 中的 `.`、`..` 和连续斜杠按 Part 1 的规则处理。
- 以 `~` 开头、但既非 `~` 又非 `~/...` 的目标（例如 `~bob`，表示其他用户的主目录）不在本题范围内，抛出 `ValueError`。
- 仅当 `~` 作为 `destination` 的首字符时才具有特殊含义：`a/~b` 是普通的双分量相对路径，不予展开。

```py
def cd_absolute(cwd: str, destination: str, home: str) -> str:
    ...
```

```text
cd_absolute("/srv/www/docs", "/opt/tools/bin", "/home/priya")  -> "/opt/tools/bin"
cd_absolute("/srv/www/docs", "~", "/home/priya")               -> "/home/priya"
cd_absolute("/srv/www/docs", "~/scripts", "/home/priya")       -> "/home/priya/scripts"
cd_absolute("/tmp/scratch", "../backups", "/home/priya")       -> "/tmp/backups"
cd_absolute("/home/priya", "a/~b", "/home/priya")              -> "/home/priya/a/~b"
cd_absolute("/home/priya", "~bob", "/home/priya")              -> 抛出 ValueError
```

<details>
<summary>English Original</summary>

Extend the function so `destination` may also be an absolute path (starts with `/`) or start with `~`,
which stands for the caller's home directory, given explicitly as `home` (also an absolute, normalized
path). `~` expands to exactly `home`; `~/rest` expands to `home` joined with `rest`, and `rest` is then
subject to the same `.`/`..`/repeated-slash handling as Part 1. A destination that starts with `~` but is
neither `~` nor `~/...` (for example `~bob`, another user's home directory) is out of scope: raise
`ValueError`. `~` is only special as the very first character of `destination` — `a/~b` is an ordinary
two-component relative path, not an expansion.

```text
cd_absolute("/srv/www/docs", "/opt/tools/bin", "/home/priya")  -> "/opt/tools/bin"
cd_absolute("/srv/www/docs", "~", "/home/priya")               -> "/home/priya"
cd_absolute("/srv/www/docs", "~/scripts", "/home/priya")       -> "/home/priya/scripts"
cd_absolute("/tmp/scratch", "../backups", "/home/priya")       -> "/tmp/backups"
cd_absolute("/home/priya", "a/~b", "/home/priya")              -> "/home/priya/a/~b"
cd_absolute("/home/priya", "~bob", "/home/priya")              -> raises ValueError
```

</details>

### Part 3 —— 符号链接

这一部分额外传入字典 `symlinks`，将每个符号链接的规范化绝对路径映射到其目标路径；目标可以是绝对路径，也可以是相对于该链接所在目录的相对路径：

```python
symlinks = {
    "/srv/www/current": "/srv/archive/2025-09",
}
```

扩展函数，使其像真实文件系统按*物理*方式跟随路径那样解析符号链接（即 `cd -P` 或 `realpath` 的语义），并严格遵循以下规则：

- 从左到右逐个分量地跟随 `destination`。每当当前到达的路径命中 `symlinks` 中的某个键（key）时，当前实际位置即跳转到该链接指向的目标，剩余分量从目标位置继续解析。
- `..` 回到当前物理目录的上一级：紧跟在符号链接之后的 `..` 到达的是链接目标目录的上一级，而非链接所在目录。在 `/` 时，`..` 与 Part 1 一样停留在 `/`。
- 相对目标路径相对于*该链接所在的目录*解析，而非相对于 `cwd`。
- 链接目标的中间或末尾均可包含 `.`、`..` 及其他符号链接，遵循完全相同的解析规则。
- 键按完整的路径分量匹配，不按子串匹配：例如 `/srv/www/current-backup` 与键 `/srv/www/current` 无关。所有键、`cwd` 和 `home` 均为物理路径——符号链接本身下方没有子条目，因此它们都不会位于某个键之下。凡不是键的路径均视为已存在的普通目录，函数不访问真实文件系统。
- 每次将符号链接替换为其目标均计为一次展开（即使同一次调用中再次展开已展开过的链接也重复计次）。若单次调用需要超过 `MAX_SYMLINK_HOPS = 20` 次展开，抛出 `SymlinkLoopError`。

```py
class SymlinkLoopError(Exception): ...

MAX_SYMLINK_HOPS = 20

def cd(cwd: str, destination: str, home: str, symlinks: dict[str, str]) -> str:
    ...
```

例如，`cwd = "/srv/www"`、`symlinks = {"/srv/www/current": "/srv/archive/2025-09"}`、`destination = "current/gallery/../notes"` 时，先进入符号链接，随后 `gallery/..` 在目标目录内部抵消，最终结果为 `"/srv/archive/2025-09/notes"`。

<details>
<summary>English Original</summary>

You are additionally given `symlinks`, a mapping from the absolute, normalized path of a symbolic link to
its target, which may itself be an absolute path or a path relative to the directory that contains the
link.

Extend the function to resolve symbolic links the way a real filesystem does when it follows a path
*physically* (as `cd -P` or `realpath` would), matching these rules exactly:

- `destination` is followed one component at a time, left to right. Whenever the path reached so far is a
  key of `symlinks`, you are in fact at that link's target, and the remaining components continue from
  there.
- `..` goes to the parent of the physical directory reached so far: right after a symbolic link, that is
  the parent of the directory the link leads to, not the directory that contains the link. At `/`, `..`
  stays at `/` as in Part 1.
- A relative target is resolved against the directory that *contains the link*, not against `cwd`.
- A target may contain `.`, `..` and other symbolic links, at its end or in its middle; it is followed by
  these same rules.
- Keys match whole path components, not substrings: `/srv/www/current-backup` is unrelated to a key
  `/srv/www/current`. Keys, `cwd` and `home` are physical paths: none of them lies under a key, since a
  symbolic link has no entries. Every path that is not a key is an ordinary, existing directory — the
  function does not check the real filesystem.
- Each replacement of a link by its target counts as one expansion, including another expansion of a link
  already expanded in the same call. If one call needs more than `MAX_SYMLINK_HOPS = 20` expansions, raise
  `SymlinkLoopError`.

With `cwd = "/srv/www"`, `symlinks = {"/srv/www/current": "/srv/archive/2025-09"}`, and `destination =
"current/gallery/../notes"`, the link is entered first, then `gallery/..` cancels inside the target, so
the result is `"/srv/archive/2025-09/notes"`.

</details>

### Part 4 —— Shell 如何实际执行 `cd`？

本部分无需编写代码。请解释为什么 `cd` 必须是 shell 的内建命令（built-in command），而不能是 shell 启动的独立外部程序；再简要描述 shell 执行一条 `cd` 命令所经历的步骤。

<details>
<summary>English Original</summary>

No code for this part. Explain why `cd` has to be a built-in command of the shell rather than a separate
program the shell launches, and describe, briefly, the steps a shell goes through to execute a `cd`
command.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

写代码前值得与面试官确认两件事：一是符号链接按物理路径解析（即 `cd -P`），而非按词法解析（lexically）；二是遇到循环链接时的处理方式（本题约定超过固定展开次数上限后抛出异常）。Part 2 与 Part 3 都直接复用 Part 1 逐分量遍历的逻辑，无需重复推导。

<details>
<summary>English Original</summary>

Worth confirming with the interviewer before coding: that symbolic links are resolved physically, as
`cd -P` does, rather than lexically, and what a cycle should produce (here, an exception once a fixed number
of expansions is exceeded). Parts 2 and 3 both reuse the token-by-token walk of Part 1 instead of re-deriving
it.

</details>

### Part 1

**思路**：当前目录和目标路径本质上都是一串路径分量（component），整个问题就是用一个栈把它们走一遍。栈里存的是从 `/` 往下、一直到当前位置的各级目录。

**逐个处理**：`cd_relative` 先把 `cwd` 的各分量放进栈（`_split` 会丢掉斜杠两侧的空串），然后把 `destination.split("/")` 得到的每个分量交给 `_apply`：

- 名字入栈：往下走进这个目录；
- `..` 出栈：往上走一层。栈为空时就在 `/`，`..` 什么也不做，这就是在根目录处截住（clamp）：从 `/srv/www` 出发，`../../../static` 先弹出 `www` 和 `srv`，第三个 `..` 被忽略，结果是 `/static`；
- `.` 和空分量直接忽略。连续的斜杠和末尾的斜杠都会切出空分量，所以 `//` 和末尾的 `/` 不起作用。

最后把开头的 `/` 补回去：栈为空时 `"/" + "/".join(stack)` 正好是 `/`，因为 `"/".join([])` 是 `""`。题目的最后一个例子：

```text
起点    [srv, www, docs]
..      [srv, www]
..      [srv]
logs    [srv, logs]
.       [srv, logs]
today   [srv, logs, today]
""      [srv, logs, today]      末尾的 "//" 切出两个空分量
""      [srv, logs, today]
结果    /srv/logs/today
```

```python
def _split(path: str) -> list[str]:
    """Splits path on "/" and drops empty components."""
    # warning: this drops the "" of //, a leading / or a trailing /
    return [tok for tok in path.split("/") if tok != ""]


def _apply(stack: list[str], token: str) -> None:
    """Applies one path token to stack in place: ignores "" and ".", pops on ".." if non-empty,
    and pushes any other name."""
    if token in ("", "."):
        return
    if token == "..":
        if stack:  # warning: ".." on an empty stack is the root clamp, not an error
            stack.pop()
        return
    stack.append(token)


def cd_relative(cwd: str, destination: str) -> str:
    """Resolves relative destination from normalized absolute cwd, clamping ".." at root."""
    # we keep the directories of the path in a stack: a name pushes, ".." pops, "" and "." do nothing
    stack = _split(cwd)
    for token in destination.split("/"):  # warning: split, not _split, the "" tokens must reach _apply
        _apply(stack, token)
    return "/" + "/".join(stack)  # warning: we add the leading "/" here, "/".join([]) is "", not "/"
```

<details>
<summary>English Original</summary>

**The idea.** The current directory and the destination are both just sequences of components; the whole problem is
walking them with a stack that holds the directories from `/` down to where the walk has got to.

**One token at a time.** `cd_relative` starts with the components of `cwd` on the stack (`_split` drops the empty
strings around the slashes) and hands each token of `destination.split("/")` to `_apply`:

- a name is pushed: the walk goes down into it;
- `..` pops: the walk goes up one level. On an empty stack the walk is at `/`, and `..` does nothing, which is the
  clamp at the root: from `/srv/www`, `../../../static` pops `www` and `srv`, ignores the third `..` and gives
  `/static`;
- `.` and the empty token are ignored. The split yields an empty token for each repeated slash and for a trailing
  slash, so `//` and a final `/` change nothing.

At the end the leading `/` is put back: `"/" + "/".join(stack)` is `/` itself for an empty stack, since
`"/".join([])` is `""`. The last example of the statement:

```text
start   [srv, www, docs]
..      [srv, www]
..      [srv]
logs    [srv, logs]
.       [srv, logs]
today   [srv, logs, today]
""      [srv, logs, today]      the trailing "//" gives two empty tokens
""      [srv, logs, today]
result  /srv/logs/today
```

</details>

### Part 2

**`_start`**：先把 `destination` 拆成起始目录（`base`）和剩余的相对路径（`rest`），之后就是 Part 1 的遍历 `cd_relative(base, rest)`。几个判断按下面的顺序进行，这样 `~` 和 `~/...` 会先于其他以 `~` 开头的字符串被处理：

- `~` 或 `~/...`：`base` 是 `home`，`rest` 是 `destination[2:]`；单独一个 `~` 时它是 `""`，遍历正好停在 `home`；
- 其他以 `~` 开头的字符串，如 `~bob`，抛出 `ValueError`；
- 绝对路径：`base` 是 `/`，`rest` 是整个 `destination`；它开头的 `/` 会切出一个空分量，`_apply` 会忽略它；
- 其余都是相对路径，包括 `a/~b`，因为只有开头的 `~` 才特殊：`base` 是 `cwd`。

```python
def _start(cwd: str, destination: str, home: str) -> tuple[str, str]:
    """Splits destination into the directory we start from and the relative tail we still follow."""
    if destination == "~" or destination.startswith("~/"):
        return home, destination[2:]  # warning: "~"[2:] is "", so a bare "~" lands exactly on home
    if destination.startswith("~"):
        raise ValueError(f"unsupported destination: {destination!r} (~user is out of scope)")
    if destination.startswith("/"):
        return "/", destination  # the leading "/" of destination becomes a "" token, which _apply drops
    return cwd, destination  # warning: only a leading "~" is special, "a/~b" falls through to here


def cd_absolute(cwd: str, destination: str, home: str) -> str:
    return cd_relative(*_start(cwd, destination, home))  # Part 2 is the walk of Part 1 from a new start
```

<details>
<summary>English Original</summary>

**`_start`** classifies `destination` into a starting point (`base`) and a remaining relative tail (`rest`); from
there it is exactly the walk of Part 1, `cd_relative(base, rest)`. The tests run in this order, so that `~` and
`~/...` are taken before the other strings that start with `~`:

- `~` or `~/...`: `base` is `home` and `rest` is `destination[2:]`, which is `""` for a bare `~`, so the walk stays
  exactly at `home`;
- any other string that starts with `~`, such as `~bob`, raises `ValueError`;
- an absolute path: `base` is `/` and `rest` is all of `destination`; its leading `/` becomes an empty token, which
  `_apply` ignores;
- anything else is relative, `a/~b` included, since only a leading `~` is special: `base` is `cwd`.

</details>

### Part 3

**思路**：关键在于*每走过一个分量就立刻*检查它是不是符号链接，不能让后面的 `..` 先按词法把它抵消。例如 `symlinks = {"/srv/www/current": "/srv/archive/2025-09"}` 且 `destination = "current/../snapshot"` 时，走到 `current` 立刻命中链接，栈换成目标路径；随后的 `..` 弹出 `2025-09`，得到 `"/srv/archive/snapshot"`。如果先把 `current/..` 当作普通字符串抵消，根本不会查表，返回的是 `"/srv/www/snapshot"`，悄无声息地进了另一个目录。

**遍历**：`cd` 把还要走的分量放在队列 `pending` 里，每次从队首取一个：

1. `""`、`.` 和 `..` 照 Part 1 交给 `_apply`。栈里是物理路径，已经越过了之前进入的链接，所以 `..` 去的是物理目录的父目录。
2. 遇到名字时，到 `symlinks` 里查它将要形成的路径 `"/" + "/".join(stack + [token])`。不是链接就把名字压栈。
3. 是链接就在 `n_hops` 里记一次展开，名字本身不压栈。目标是绝对路径时先清空栈；是相对路径时栈保持不变，里面正好是链接所在的目录，也就是相对目标的基准。然后把目标的各分量插到 `pending` 的最前面。

这样目标的分量和 `destination` 的分量走的是同样的步骤，所以目标里含有 `..`，或者目标落在另一个链接上、中途经过另一个链接，都能继续解析下去。题目的例子，从 `/srv/www` 出发：

```text
分量       之后的栈                            之后的 pending
（起点）   [srv, www]                          current gallery .. notes
current    []  （链接，目标是绝对路径）        "" srv archive 2025-09 gallery .. notes
""         []                                  srv archive 2025-09 gallery .. notes
srv        [srv]                               archive 2025-09 gallery .. notes
archive    [srv, archive]                      2025-09 gallery .. notes
2025-09    [srv, archive, 2025-09]             gallery .. notes
gallery    [srv, archive, 2025-09, gallery]    .. notes
..         [srv, archive, 2025-09]             notes
notes      [srv, archive, 2025-09, notes]
```

结果是 `"/srv/archive/2025-09/notes"`。

```python
from collections import deque


class SymlinkLoopError(Exception):
    pass


# warning: 20 is a choice of this problem; Linux (kernel lookup and glibc realpath) fails with ELOOP after 40
MAX_SYMLINK_HOPS = 20


def cd(cwd: str, destination: str, home: str, symlinks: dict[str, str]) -> str:
    """Resolves destination physically from cwd (expanding ~ via home and symlinks per component).
    Raises ValueError for unsupported ~user syntax or SymlinkLoopError past MAX_SYMLINK_HOPS."""
    # we check for a link right after each name is pushed, before a later ".." can remove it lexically
    # a link puts the components of its target at the front of the queue, so they get the same check
    base, rest = _start(cwd, destination, home)
    stack = _split(base)  # physical already: cwd and home never lie under a link
    pending = deque(rest.split("/"))
    n_hops = 0
    while pending:
        token = pending.popleft()
        if token in ("", ".", ".."):
            _apply(stack, token)  # warning: ".." pops the physical stack, which is already past any earlier link
            continue
        target = symlinks.get("/" + "/".join(stack + [token]))  # the path this token would create
        if target is None:
            stack.append(token)
            continue

        n_hops += 1
        if n_hops > MAX_SYMLINK_HOPS:
            raise SymlinkLoopError(f"more than {MAX_SYMLINK_HOPS} symlink expansions resolving {destination!r}")
        if target.startswith("/"):
            stack = []
        # warning: otherwise the stack is still the directory that contains the link, the base of a relative target
        pending.extendleft(reversed(target.split("/")))
    return "/" + "/".join(stack)
```

**环**：在 `a → b → a` 这样的环里，每次展开都会把另一个链接放回队首，遍历永远不会结束；`n_hops` 在第 21 次展开时，也就是比 `MAX_SYMLINK_HOPS` 多一次时，把它变成 `SymlinkLoopError`。这里刻意没有采用“同一个链接第二次出现就报错”的做法：指向自身所在目录的链接是合法的，可以在 `destination` 里连续出现多次（在 `{"/srv/shared/self": "."}` 下，`self/self/self/x` 三次展开就解析为 `"/srv/shared/x"`，远低于上限），用“见过就拒绝”的集合会误拒合法输入。Linux 也是这样限制次数的：执行 `ln -s . loop` 之后，内核和 glibc 的 `realpath()` 都能解析由 40 个 `loop/` 组成的路径，到第 41 个才以 `ELOOP`（“Too many levels of symbolic links”）失败。

<details>
<summary>English Original</summary>

**The idea.** The key is to check for a symbolic link *as soon as each component is followed*, before any later `..`
has a chance to remove it lexically. With `symlinks = {"/srv/www/current": "/srv/archive/2025-09"}` and
`destination = "current/../snapshot"`, following `current` matches the link right away and swaps the stack for the
target; the `..` that follows then pops `2025-09`, giving `"/srv/archive/snapshot"`. A version that first cancels
`current/..` as plain strings never even looks the link up and returns `"/srv/www/snapshot"` instead — a different
directory, silently.

**The walk.** `cd` keeps the components still to be followed in a queue, `pending`, and takes them from the front:

1. `""`, `.` and `..` go to `_apply` as in Part 1. The stack holds the physical path, already past any link entered
   earlier, so `..` goes to the parent of the physical directory.
2. For a name, look up the path it would create, `"/" + "/".join(stack + [token])`, in `symlinks`. If it is not a
   link, push the name.
3. If it is a link, count one expansion in `n_hops` and do not push the name. An absolute target empties the stack;
   for a relative target the stack stays as it is, holding the directory that contains the link, which is what a
   relative target is resolved against. Then the components of the target go to the front of `pending`.

The components of a target thus go through the same steps as those of `destination`, which is what makes a target
that contains `..`, or lands on or passes through another link, keep resolving. The example of the statement, from
`/srv/www`:

```text
token      stack after it                      pending after it
(start)    [srv, www]                          current gallery .. notes
current    []  (link to an absolute target)    "" srv archive 2025-09 gallery .. notes
""         []                                  srv archive 2025-09 gallery .. notes
srv        [srv]                               archive 2025-09 gallery .. notes
archive    [srv, archive]                      2025-09 gallery .. notes
2025-09    [srv, archive, 2025-09]             gallery .. notes
gallery    [srv, archive, 2025-09, gallery]    .. notes
..         [srv, archive, 2025-09]             notes
notes      [srv, archive, 2025-09, notes]
```

The result is `"/srv/archive/2025-09/notes"`.

**Cycles.** In a cycle such as `a → b → a`, every expansion puts another link at the front of the queue, so the walk
would never end; `n_hops` turns that into a `SymlinkLoopError` at the 21st expansion, one more than
`MAX_SYMLINK_HOPS`. This is deliberately not "raise the first time a link is seen twice": a link that points at its
own containing directory is legitimate and can appear in `destination` several times in a row
(`self/self/self/x` behind `{"/srv/shared/self": "."}` resolves to `"/srv/shared/x"` in three hops, well under the
cap), so a seen-before set would reject valid input. Linux bounds the count the same way: after `ln -s . loop`, both
the kernel and glibc's `realpath()` resolve a path made of 40 `loop/` components and fail with `ELOOP` ("Too many
levels of symbolic links") only at the 41st.

</details>

### Part 4

**为什么 `cd` 必须是内建命令**：

- 当前工作目录属于进程级状态，由内核为每个进程各自维护一份。
- `fork()` 会将父进程的工作目录复制给子进程，但此后两者相互独立：子进程调用 `chdir()` 只会改变自身的工作目录，子进程退出后父进程的工作目录毫无变化。
- 若 `cd` 像普通外部命令一样执行（shell `fork` 出子进程，再 `exec` `cd` 并调用 `chdir()`），移动的只是短暂存在的子进程，交互式 shell 本身永远不会离开原目录。
- 因此 `cd` 必须在 shell 自身进程内直接运行（不 `fork`、不 `exec`），这正是“shell 内建命令”的含义：shell 展开命令行后查找命令名，发现 `cd` 属于内建命令便直接执行，而不会去 `$PATH` 中搜索外部程序。

**shell 执行 `cd` 的大致步骤**：

1. shell 先完成参数中的 `~`、变量和引号展开；若参数为 `-`，`cd` 将其视为 `$OLDPWD`。
2. 计算目标路径：普通 `cd` 按词法处理 shell 自身的 `$PWD`（同 Part 1–2 规则），将结果传给 `chdir()`；`cd -P` 则按物理路径跟随符号链接并将 `..` 作用在真实目录树上（同 Part 3 规则）。
3. 调用系统调用 `chdir()`：若成功，更新 `$PWD` 和 `$OLDPWD`；若失败（如目录不存在、中间分量非目录或缺少搜索权限），`chdir()` 返回错误，shell 报告错误且当前工作目录保持不变。

<details>
<summary>English Original</summary>

**Why `cd` must be a built-in.** A process's current working directory is state that belongs to that process — the
kernel keeps one for each process. `fork()` gives a child a copy of it, but afterwards the two are independent: a
child that calls `chdir()` only moves itself, and once it exits, the parent's own working directory is exactly as it
was. So if `cd` ran the way an ordinary command does — the shell forking a child process that execs `cd` and calls
`chdir()` — only that short-lived child would move, and the interactive shell itself would never leave its old
directory. The only way `cd` can move the shell itself is to run inside the shell's own process, with no fork or
exec, which is what "shell built-in" means: when the shell looks up the command name (after expanding the command
line), it finds `cd` among its built-ins and runs it directly instead of searching `$PATH` for a program to run.

**How the shell runs `cd`, roughly.**

1. The shell has already expanded `~`, variables and quotes in the argument; `cd` itself treats an argument of `-`
   as `$OLDPWD`.
2. It computes the new directory: lexically for a plain `cd`, by text manipulation of the shell's own `$PWD` with
   the same rules as Parts 1–2, and this computed path is what it passes to `chdir()`; physically for `cd -P`,
   following symbolic links and applying `..` to the real directory tree, as in Part 3.
3. It calls the `chdir()` system call and, if that succeeds, updates `$PWD` and `$OLDPWD`. If it fails (the
   directory does not exist, or a component along the way is not a directory or is not searchable), `chdir()`
   returns an error and the shell reports it without changing its working directory.

</details>

### 追问

- **`CDPATH`**：当 `destination` 是相对路径且首分量不是 `.` 或 `..` 时，POSIX shell 会先依次以 `$CDPATH` 中列出的目录为父目录查找目标，全部未命中才回退到当前目录（若命中 `CDPATH` 还会打印新目录）。这属于 shell 的查找便利特性，不在本题 `cd()` 范围内。
- **`cd -`**：切换到 `$OLDPWD`，打印新目录，并交换 `$PWD` 与 `$OLDPWD`。
- **目标不存在**：真实环境下 `chdir()` 会以 `ENOENT` 失败；本题不访问真实文件系统，因此不涉及此情况。
- **目录不允许硬链接（hard link）**：Linux 禁止对目录创建硬链接（即使是 root 调用 `link()` 也会返回 `EPERM`），否则目录会拥有多个父目录导致 `..` 产生歧义，且指向祖先目录的硬链接会在目录树中引入环，破坏 `du`、`fsck` 等基于无环树假设的工具。
- **线程共享工作目录**：工作目录是进程级而非线程级状态——同一进程内的多个线程共享当前工作目录，一个线程调用 `chdir()` 会同步改变其他线程的工作目录。这恰与父子进程间的隔离相反，而后者正是 `cd` 必须作为内建命令的原因。

<details>
<summary>English Original</summary>

- `CDPATH`: for a relative `destination` whose first component is not `.` or `..`, a POSIX shell first
  tries each directory listed in `$CDPATH` as the parent and falls back to the current directory only if
  none of them has it (printing the new directory when it came from `CDPATH`). It is a shell search
  convenience, not part of this problem's `cd()`.
- `cd -` changes to `$OLDPWD`, prints the new directory, and leaves `$PWD` and `$OLDPWD` swapped.
- A destination that does not exist makes the real `chdir()` fail with `ENOENT`; this problem never
  touches the filesystem, so that case does not arise here.
- Linux refuses to create a hard link to a directory (`link()` fails with `EPERM`, even for root): the
  directory would get two parents, making `..` ambiguous, and a link to one of its own ancestors would put a
  cycle into a tree that tools such as `du` and `fsck` walk on the assumption that it has none.
- The working directory is process-wide, not per-thread: two threads of one process share it, so one
  thread's `chdir()` moves the other too — the opposite of the parent/child isolation that makes `cd` need
  to be a built-in in the first place.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import itertools
import os
import posixpath
import random
import tempfile

# --- Part 1 ---
assert cd_relative("/srv/www/docs", "guides") == "/srv/www/docs/guides"
assert cd_relative("/srv/www/docs", "../assets") == "/srv/www/assets"
assert cd_relative("/srv/www/docs", "../guides/v2/") == "/srv/www/guides/v2"
assert cd_relative("/srv/www/docs", "./guides/") == "/srv/www/docs/guides"
assert cd_relative("/srv/www/docs", "../guides/v2/../") == "/srv/www/guides"
assert cd_relative("/srv/www", "../../../static") == "/static"
assert cd_relative("/", "../..") == "/"
assert cd_relative("/srv/www/docs", "../../logs/./today//") == "/srv/logs/today"

# --- Part 2 ---
home = "/home/priya"
assert cd_absolute("/srv/www/docs", "/opt/tools/bin", home) == "/opt/tools/bin"
assert cd_absolute("/srv/www/docs", "~", home) == "/home/priya"
assert cd_absolute("/srv/www/docs", "~/scripts", home) == "/home/priya/scripts"
assert cd_absolute("/tmp/scratch", "../backups", home) == "/tmp/backups"
assert cd_absolute("/home/priya", "a/~b", home) == "/home/priya/a/~b"
try:
    cd_absolute("/home/priya", "~bob", home)
    raise AssertionError("expected ValueError")
except ValueError:
    pass

# --- Part 3: worked examples, including the physical-vs-lexical contrast ---
symlinks_ex = {"/srv/www/current": "/srv/archive/2025-09"}
assert cd("/srv/www", "current/gallery/../notes", home, symlinks_ex) == "/srv/archive/2025-09/notes"

physical = cd("/srv/www", "current/../snapshot", home, symlinks_ex)
lexical_first = cd_relative("/srv/www", "current/../snapshot")     # warning: wrong on purpose, for contrast
assert physical == "/srv/archive/snapshot"
assert lexical_first == "/srv/www/snapshot"

symlinks_rel = {"/srv/www/current": "../archive/vault"}            # relative target
assert cd("/srv/www", "current/notes", home, symlinks_rel) == "/srv/archive/vault/notes"

symlinks_chain = {                                                  # target is itself a symlink
    "/srv/www/current": "/srv/archive/latest",
    "/srv/archive/latest": "/srv/archive/2025-09",
}
assert cd("/srv/www", "current/notes", home, symlinks_chain) == "/srv/archive/2025-09/notes"

cycle_symlinks = {"/opt/cycle/a": "/opt/cycle/b", "/opt/cycle/b": "/opt/cycle/a"}
repeat_symlinks = {"/srv/shared/self": "."}   # visited several times, but not a cycle
assert cd("/srv/shared", "self/self/self/notes", home, repeat_symlinks) == "/srv/shared/notes"


def chain(n):   # /c/l1 -> l2 -> ... -> ln -> real: n expansions
    links = {f"/c/l{k}": f"l{k + 1}" for k in range(1, n)}
    links[f"/c/l{n}"] = "real"
    return links


# the cap counts expansions, not distinct links: 20 are allowed, the 21st raises
assert cd("/c", "l1", home, chain(20)) == "/c/real"
assert cd("/srv/shared", "/".join(["self"] * 20), home, repeat_symlinks) == "/srv/shared"
for cwd, destination, links in [("/c", "l1", chain(21)), ("/srv/shared", "/".join(["self"] * 21), repeat_symlinks),
                                ("/opt/cycle", "a", cycle_symlinks)]:
    try:
        cd(cwd, destination, home, links)
        raise AssertionError("expected SymlinkLoopError")
    except SymlinkLoopError:
        pass

# --- independent check 1: Parts 1-2 against posixpath.normpath. normpath also stops ".." at "/" for an
# absolute path, but keeps exactly two leading slashes, so every combined path starts with a single "/" ---
assert posixpath.normpath("/../a/../../b") == "/b"
assert posixpath.normpath("//x/y") == "//x/y" and posixpath.normpath("///x/y") == "/x/y"

names = ["alpha", "beta", "gamma"]
rng = random.Random(0)
for _ in range(3000):
    cwd = "/" + "/".join(rng.choice(names) for _ in range(rng.randint(0, 3)))     # includes cwd == "/"
    tokens = [rng.choice(names + [".", ".."])]                                    # never "" first
    tokens += [rng.choice(names + [".", "..", ""]) for _ in range(rng.randint(0, 6))]
    rest = "/".join(tokens)
    kind = rng.choice(["relative", "absolute", "home"])
    if kind == "relative":
        got, combined = cd_relative(cwd, rest), cwd.rstrip("/") + "/" + rest
    elif kind == "absolute":
        got, combined = cd_absolute(cwd, "/" + rest, home), "/" + rest
    else:
        got, combined = cd_absolute(cwd, "~/" + rest, home), home + "/" + rest
    assert not combined.startswith("//")
    assert got == posixpath.normpath(combined), (cwd, kind, rest)


# --- independent check 2: Part 3 against a direct, recursive reading of the rules (on every input, including
# ".." at "/", cycles and the cap), and against os.path.realpath on a real directory tree with real links ---
class TooManyExpansions(Exception):
    pass


def spec_cd(cwd, destination, home, symlinks):
    """Returns (path, or None past 20 expansions; number of expansions; whether a ".." was applied at "/")."""
    if destination == "~" or destination.startswith("~/"):
        start, rest = home, destination[2:]
    elif destination.startswith("/"):
        start, rest = "/", destination
    else:
        start, rest = cwd, destination
    hops, hit_root = 0, False

    def follow(parts, path):          # from directory `parts`, follow every component of `path`
        nonlocal hops, hit_root
        for comp in path.split("/"):
            if comp == "..":
                hit_root = hit_root or not parts
                parts = parts[:-1]
            elif comp not in ("", "."):
                here = "/" + "/".join(parts + [comp])
                if here not in symlinks:
                    parts = parts + [comp]
                    continue
                hops += 1
                if hops > 20:
                    raise TooManyExpansions
                target = symlinks[here]
                parts = follow([] if target.startswith("/") else parts, target)
        return parts

    try:
        path = "/" + "/".join(follow([c for c in start.split("/") if c], rest))
    except TooManyExpansions:
        path = None
    return path, hops, hit_root


with tempfile.TemporaryDirectory() as tmp:
    root = os.path.realpath(tmp)       # warning: the temp directory itself may sit behind a link (macOS: /tmp)
    dirs = ["/"] + ["/" + "/".join(p) for n in (1, 2, 3) for p in itertools.product("pq", repeat=n)]
    for d in dirs:
        os.makedirs(root + d, exist_ok=True)
    # links named x / y in random directories: absolute and relative targets, targets that climb (even past
    # "/"), point at their own directory, end at or pass through another link, and genuine cycles
    targets = ["/q/p", "/p/q/x", "/q/x/p", "..", "../..", "../../../../q", ".", "y", "../x/q", "x/..", "./y/p"]
    rng = random.Random(1)
    real_symlinks = {}
    for d in dirs:
        for name in ("x", "y"):
            if rng.random() < 0.6:
                real_symlinks[d.rstrip("/") + "/" + name] = rng.choice(targets)
    for link, target in real_symlinks.items():
        os.symlink(root + target if target.startswith("/") else target, root + link)
    words = ["p", "q", "x", "y", "x", "y", ".", "..", ""]

    compared_with_realpath = with_links = loops = 0
    for _ in range(8000):
        cwd, home_dir = rng.choice(dirs), rng.choice(dirs)
        rest = "/".join(rng.choice(words) for _ in range(rng.randint(1, 7)))
        kind = rng.choice(["relative", "relative", "absolute", "home"])
        if kind == "home":
            destination, full = "~/" + rest, home_dir.rstrip("/") + "/" + rest
        elif kind == "absolute" or rest.startswith("/"):
            destination, full = "/" + rest, "/" + rest
        else:
            destination, full = rest, cwd.rstrip("/") + "/" + rest
        try:
            got = cd(cwd, destination, home_dir, real_symlinks)
        except SymlinkLoopError:
            got = None
        expected, hops, hit_root = spec_cd(cwd, destination, home_dir, real_symlinks)
        assert got == expected, (cwd, destination, home_dir, got, expected)
        loops += expected is None
        if expected is None or hit_root:   # the real tree has a parent above `root`; realpath() does not stop there
            continue
        real = os.path.realpath(root + full)
        assert (real[len(root):] or "/") == expected, (cwd, destination, home_dir, expected, real)
        compared_with_realpath += 1
        with_links += hops > 0
    assert compared_with_realpath > 4000 and with_links > 1500 and loops > 500

    # a genuine cycle: os.path.realpath(strict=True) refuses it as well
    os.symlink(root + "/p/p/p/b", root + "/p/p/p/a")
    os.symlink("a", root + "/p/p/p/b")
    assert spec_cd("/p/p/p", "a", home, {"/p/p/p/a": "/p/p/p/b", "/p/p/p/b": "a"})[0] is None
    try:
        os.path.realpath(root + "/p/p/p/a", strict=True)
        raise AssertionError("expected OSError")
    except OSError as e:
        import errno
        assert e.errno == errno.ELOOP
```

</details>

</details>
