# cd 命令 / 路径解析

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | string-processing, stack, symlinks | 4 个部分 |
<!-- meta:end -->

## 题目

实现函数 `cd`：给定当前目录和目标，计算在 shell 里执行 `cd destination` 之后，`pwd` 会打印的绝对路径。从 Part 3 起，要算的是物理路径，也就是执行 `cd -P destination` 再执行 `pwd` 打印的路径。前三个部分每次给函数加一个参数：`cd_relative` 接受相对路径的目标，`cd_absolute` 增加对绝对路径和 `~` 的支持，`cd` 再增加对符号链接的支持。最后一个部分不写代码，问的是真实的 shell 命令。

### Part 1 —— 规范化一个相对目标

`cwd` 是已经规范化的绝对路径，例如 `"/srv/www/docs"`：它以 `/` 开头，不含 `.` 或 `..` 分量，不含重复 `/` 产生的空分量，结尾也没有 `/`（`cwd` 本身是 `"/"` 时除外）。`destination` 是相对路径，从不以 `/` 开头，里面可能有 `.`（留在原地）、`..`（回到上一级）、重复的斜杠和结尾的斜杠。函数从 `cwd` 出发，沿着 `destination` 逐个分量地走，返回到达位置的规范化绝对路径。已经在 `/` 还要往上走时，停在 `/`，不报错。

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

### Part 2 —— 绝对路径与 `~`

扩展函数，让 `destination` 还可以是绝对路径（以 `/` 开头），或者以 `~` 开头。`~` 代表调用者的家目录，家目录由参数 `home` 显式给出，它也是规范化的绝对路径。`~` 的处理规则如下：

- `~` 展开为 `home` 本身。
- `~/rest` 展开为 `home` 和 `rest` 拼接成的路径，`rest` 里的 `.`、`..` 和重复斜杠按 Part 1 的规则处理。
- 以 `~` 开头、但既不是 `~` 也不是 `~/...` 的目标（例如 `~bob`，表示另一个用户的家目录）不在本题范围内，抛出 `ValueError`。
- 只有 `destination` 的第一个字符是 `~` 时才特殊处理：`a/~b` 是由两个分量组成的普通相对路径，不展开。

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

### Part 3 —— 符号链接

这一部分还会给出字典 `symlinks`，它把每个符号链接的规范化绝对路径映射到这个链接的目标。链接目标可以是绝对路径，也可以是相对于链接所在目录的相对路径：

```python
symlinks = {
    "/srv/www/current": "/srv/archive/2025-09",
}
```

扩展函数，让它像真实文件系统按*物理*方式跟随路径时那样解析符号链接（`cd -P` 和 `realpath` 都是这样做的），并严格遵守下面的规则：

- 从左到右逐个分量地沿着 `destination` 走。只要已经走到的路径是 `symlinks` 的 key，实际位置就是这个链接的目标，剩下的分量从那里接着走。
- `..` 回到当前物理目录的上一级。刚经过一个符号链接时，`..` 到达的是链接指向的目录的上一级，而不是链接所在的目录。在 `/` 时，`..` 和 Part 1 一样留在 `/`。
- 链接目标是相对路径时，从*链接所在的目录*开始解析，而不是从 `cwd` 开始。
- 链接目标的中间或结尾可以有 `.`、`..` 和其他符号链接；沿着链接目标走时，同样遵守这些规则。
- key 按完整的路径分量匹配，不按子串匹配：`/srv/www/current-backup` 和 key `/srv/www/current` 没有关系。key、`cwd` 和 `home` 都是物理路径：符号链接下面没有条目，所以它们都不会位于某个 key 之下。不是 key 的路径一律当作已经存在的普通目录，函数不检查真实的文件系统。
- 把链接替换成它的目标算一次展开。同一次调用里，已经展开过的链接再展开一次，也要再算一次。一次调用需要超过 `MAX_SYMLINK_HOPS = 20` 次展开时，抛出 `SymlinkLoopError`。

```py
class SymlinkLoopError(Exception): ...

MAX_SYMLINK_HOPS = 20

def cd(cwd: str, destination: str, home: str, symlinks: dict[str, str]) -> str:
    ...
```

例如，`cwd = "/srv/www"`、`symlinks = {"/srv/www/current": "/srv/archive/2025-09"}`、`destination = "current/gallery/../notes"` 时，先进入链接，然后 `gallery/..` 在链接目标内部互相抵消，所以结果是 `"/srv/archive/2025-09/notes"`。

### Part 4 —— shell 到底是怎么执行 `cd` 的？

这一部分不写代码。请解释为什么 `cd` 必须是 shell 的内建命令，而不能是 shell 启动的独立程序；再简要说明 shell 执行一条 `cd` 命令要经过哪些步骤。

## 参考解答

<details>
<summary>展开参考解答</summary>

写代码前值得和面试官确认两件事：一是符号链接要像 `cd -P` 那样按物理路径解析，而不是按文本解析；二是遇到环时应该得到什么结果（本题是展开次数超过固定上限后抛出异常）。Part 2 和 Part 3 都直接复用 Part 1 逐个分量往下走的过程，不重新推导。

### Part 1

当前目录和目标都只是一串分量，整道题就是用一个栈把这些分量依次走一遍。

```python
def _split(path: str) -> list[str]:
    # warning: this drops the "" of //, a leading / or a trailing /
    return [tok for tok in path.split("/") if tok != ""]


def _apply(stack: list[str], token: str) -> None:
    if token in ("", "."):
        return
    if token == "..":
        if stack:  # warning: ".." on an empty stack is the root clamp, not an error
            stack.pop()
        return
    stack.append(token)


def cd_relative(cwd: str, destination: str) -> str:
    # we keep the directories of the path in a stack: a name pushes, ".." pops, "" and "." do nothing
    stack = _split(cwd)
    for token in destination.split("/"):  # warning: split, not _split, the "" tokens must reach _apply
        _apply(stack, token)
    return "/" + "/".join(stack)  # warning: we add the leading "/" here, "/".join([]) is "", not "/"
```

### Part 2

先对 `destination` 分类，拆成起点（`base`）和剩下的相对部分（`rest`），之后就和 Part 1 的走法完全一样。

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

### Part 3

关键是每压入一个分量，就*立刻*检查它是不是符号链接，不能让后面的 `..` 先按文本把它抵消掉。例如 `symlinks = {"/srv/www/current": "/srv/archive/2025-09"}`、`destination = "current/../snapshot"` 时，压入 `current` 马上命中链接，栈换成链接目标的路径；接下来的 `..` 弹出的是 `2025-09`，结果是 `"/srv/archive/snapshot"`。如果先把 `current/..` 当作普通字符串抵消掉，就根本不会去查这个链接，返回的是 `"/srv/www/snapshot"`。这是另一个目录，而且不会有任何报错。

具体做法是用一个队列存放还要走的分量。不是链接的名字直接压入栈。命中链接时，如果链接目标是绝对路径，先清空栈（如果是相对路径，栈里已经是链接所在的目录）；然后把链接目标的各个分量放到队列最前面。这样它们会经过完全相同的“先压栈、再检查”步骤，所以链接目标停在另一个链接上、或者中途经过另一个链接时，都会继续解析下去。

```python
from collections import deque


class SymlinkLoopError(Exception):
    pass


# warning: 20 is a choice of this problem; Linux (kernel lookup and glibc realpath) fails with ELOOP after 40
MAX_SYMLINK_HOPS = 20


def cd(cwd: str, destination: str, home: str, symlinks: dict[str, str]) -> str:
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

在 `a → b → a` 这样的环里，每次展开都会把另一个链接放到队列最前面，循环永远不会结束；展开次数计数器把这种情况变成 `SymlinkLoopError`。这里有意不采用“同一个链接第二次出现就报错”的规则。指向自己所在目录的链接是合法的，可以在 `destination` 里连续出现好几次：在 `{"/srv/shared/self": "."}` 下，`self/self/self/x` 经过 3 次展开解析成 `"/srv/shared/x"`，远低于上限。如果用集合记录见过的链接，就会拒绝这种合法输入。Linux 也用同样的方式限制展开次数：执行 `ln -s . loop` 之后，内核和 glibc 的 `realpath()` 都能解析由 40 个 `loop/` 组成的路径，到第 41 个才以 `ELOOP`（“Too many levels of symbolic links”）失败。

### Part 4

进程的当前工作目录是这个进程自己的状态，内核为每个进程各记一份。`fork()` 会给子进程拷贝一份，但之后两者互不影响：子进程调用 `chdir()` 只会移动它自己，子进程退出后，父进程的工作目录和原来完全一样。所以，如果 `cd` 像普通命令那样执行（shell fork 出一个子进程，子进程 exec `cd` 并调用 `chdir()`），移动的只是这个很快就退出的子进程，交互式 shell 本身永远不会离开原来的目录。`cd` 要移动 shell 自己，唯一的办法是在 shell 自己的进程里运行，不 fork 也不 exec。这就是“shell 内建命令”的含义：shell 展开命令行之后查找命令名，在自己的内建命令里找到 `cd`，就直接运行它，而不是去 `$PATH` 里找一个程序来运行。

内建命令本身大致做这些事。参数里的 `~`、变量和引号已经由 shell 展开过；参数是 `-` 时，`cd` 自己把它当作 `$OLDPWD`。接着计算新目录。普通的 `cd` 按文本计算：对 shell 自己的 `$PWD` 做文本处理，规则和 Part 1、Part 2 相同，算出的路径就是传给 `chdir()` 的参数。`cd -P` 按物理路径计算：像 Part 3 那样跟随符号链接，并把 `..` 作用在真实的目录树上。然后调用系统调用 `chdir()`，成功的话更新 `$PWD` 和 `$OLDPWD`。如果 `chdir()` 失败（目录不存在，或者路径上某个分量不是目录、没有搜索权限），它会返回错误，shell 报告这个错误，工作目录保持不变。

### 追问

- `CDPATH`：如果 `destination` 是相对路径，并且第一个分量不是 `.` 或 `..`，POSIX shell 会先依次把 `$CDPATH` 里列出的每个目录当作父目录来尝试，这些目录下都找不到时，才退回到当前目录（如果新目录来自 `CDPATH`，还会把它打印出来）。这是 shell 提供的查找便利，不属于本题的 `cd()`。
- `cd -` 切换到 `$OLDPWD`，打印新目录，并让 `$PWD` 和 `$OLDPWD` 的值互换。
- 目标不存在时，真实的 `chdir()` 会以 `ENOENT` 失败；本题从不访问文件系统，所以不会出现这种情况。
- Linux 不允许给目录建硬链接（即使是 root，`link()` 也会以 `EPERM` 失败）。否则一个目录会有两个父目录，`..` 就有了歧义；指向自身祖先的硬链接还会在目录树里形成环，而 `du`、`fsck` 这类工具遍历目录树时都假设树里没有环。
- 工作目录属于整个进程，而不是单个线程：同一个进程的两个线程共享工作目录，一个线程调用 `chdir()`，另一个线程也跟着移动。这和父子进程之间的隔离正好相反，而 `cd` 之所以必须是内建命令，正是因为父子进程之间有这种隔离。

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
