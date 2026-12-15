# 版本依赖

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE · RE | binary-search, backtracking, topological-sort | 4 个部分 / 75 分钟 |
<!-- meta:end -->

## 题目

包管理器（package manager）要回答它所管理的软件包的两类问题。Part 1-3 借助一个很慢的探测函数，找出某个包最早支持某项特性的已发布版本；Part 4 为一次安装解析出一整套相互兼容的依赖版本。每个版本号都是形如 `"{major}.{minor}.{patch}"` 的字符串，每一段都是十进制整数，可能带前导零（`"103.003.02"` 表示 major 103、minor 3、patch 2）。比较版本时，要把它们当作 `(major, minor, patch)` 元组按数值比较，绝不能直接比较原始字符串。

`parse_version(version)` 把 `"{major}.{minor}.{patch}"` 解析成 `(major, minor, patch)`。

```py
def parse_version(version: str) -> tuple[int, int, int]:
    """Parses "{major}.{minor}.{patch}" into (major, minor, patch)."""
```

<details>
<summary>English Original</summary>

A package manager needs to answer two kinds of questions about the packages it manages. Parts 1-3 find
the earliest published version of one package that supports a given feature, using a slow probe. Part 4
resolves a full, mutually compatible set of dependency versions for an installation. Every version is a
string `"{major}.{minor}.{patch}"`, each component a base-10 integer that may carry leading zeros
(`"103.003.02"` means major 103, minor 3, patch 2); versions are compared numerically as
`(major, minor, patch)` tuples, never as raw strings.

</details>

### Part 1 —— 单调支持

实现 `find_earliest_supported_monotone(versions, is_supported)`，具体要求如下：

- **输入列表**：`versions` 是同一个包的一组互不相同的版本字符串，顺序任意。
- **慢速探测函数**：`is_supported(version)` 由包注册表（registry）提供，每次调用都是一次真实的网络请求，速度慢且有限速，用于返回该版本本身是否支持给定特性。
- **单调性假设**：将 `versions` 按数值排序后，假设 `is_supported` 在该顺序上是单调的——先是一段 `False`，后面跟着一段 `True`（两段都可能为空）。
- **返回值**：返回 `is_supported` 为 `True` 的版本中按数值排序最早（最小）的版本；如果没有版本支持该特性，返回 `None`。

```py
def is_supported(version: str) -> bool:
    """Provided by the package registry: a real network call, slow and rate-limited."""

def find_earliest_supported_monotone(versions: list[str], is_supported) -> str | None:
    """versions: distinct "{major}.{minor}.{patch}" strings, in arbitrary order. Assumes is_supported is
    monotone once versions are ordered numerically. Returns the earliest supported version, or None."""
```

例如，输入是 `["2.0.0", "1.10.0", "1.9.1", "1.9.0"]`（本身就没有按数值排序），从 `"1.9.1"` 开始支持，答案是 `"1.9.1"`。按数值比较，`(1, 9, 1) < (1, 10, 0) < (2, 0, 0)`；但如果当作普通字符串排序，`"1.10.0"` 会排在 `"1.9.1"` 前面。

<details>
<summary>English Original</summary>

`versions` is a list of distinct version strings of one package, in arbitrary order. `is_supported(version)`
calls a slow endpoint of the registry and returns whether exactly that version supports a given feature.
Once `versions` is ordered numerically, assume `is_supported` is monotone over that order: a (possibly
empty) run of `False` followed by a (possibly empty) run of `True`. Implement
`find_earliest_supported_monotone`, returning the numerically smallest version for which `is_supported`
is `True`, or `None` if no version supports it.

For example, from the input `["2.0.0", "1.10.0", "1.9.1", "1.9.0"]` (already out of numeric order), with
support starting at `"1.9.1"`, the answer is `"1.9.1"`: numerically `(1, 9, 1) < (1, 10, 0) < (2, 0, 0)`,
even though `"1.10.0"` sorts before `"1.9.1"` as a plain string.

</details>

### Part 2 —— 功能退化（Regression）

支持情况可能发生功能退化 / 回归（regression）：更新的版本不一定还支持该特性，所以随着版本增大，`is_supported` 可能先返回 `True`，再返回 `False`，然后又返回 `True`。实现 `find_earliest_supported`：输入和 Part 1 一样，但不再假设 `is_supported` 单调；它仍然返回 `is_supported` 为 `True` 的版本中按数值排序最早（最小）的版本，没有这样的版本时返回 `None`。

```py
def find_earliest_supported(versions: list[str], is_supported) -> str | None:
    """Same contract as find_earliest_supported_monotone, but is_supported need not be monotone."""
```

例如，输入是 `["3.1.4", "3.1.0", "3.1.2", "3.1.1", "3.1.3"]`，`is_supported` 对 patch 0 到 4 依次返回 `False, True, False, True, False`，答案是 `"3.1.1"`，尽管 `"3.1.3"` 也支持该特性。

<details>
<summary>English Original</summary>

Support can regress: a later version does not necessarily still support the feature, so `is_supported`
may return `True`, then `False`, then `True` again as the version increases. Implement
`find_earliest_supported`, which drops Part 1's assumption and still returns the numerically earliest
version for which `is_supported` is `True`, or `None` if none is.

For example, from `["3.1.4", "3.1.0", "3.1.2", "3.1.1", "3.1.3"]`, with `is_supported` returning
`False, True, False, True, False` for patches 0 through 4 respectively, the answer is `"3.1.1"`, even
though `"3.1.3"` supports the feature too.

</details>

### Part 3 —— 分层结构上的限速探测

现在每次调用 `is_supported` 都会消耗配额（quota），所以调用次数要尽量少。支持情况在整个列表上不是单调的，但有下面的结构（“排序”都指按数值排序）：

- **(A1)** 在同一个 `(major, minor)` 分组内，把各个 patch 排序后，支持情况是单调的（也就是 Part 1 的模式，但只在组内成立）。
- **(A2)** 在同一个 major 内，取每个 minor 分组的*代表版本*（representative），也就是这个组里数值最大的版本。把这些代表版本按 minor 排序后，支持情况是单调的。
- **(A3)** 取每个 major 的*代表版本*，也就是这个 major 里数值最大的版本。把这些代表版本按 major 排序后，支持情况是单调的。

这三条性质只约束代表版本和每个分组的内部，并不能保证把所有版本展平、按数值排序后，整个列表也是单调的。例如，major 0 和 1 的情况如下：

```text
0.9.0 -> False
1.0.0 -> False   1.1.0 -> False
1.2.0 -> False   1.2.1 -> True
1.3.0 -> False   1.3.1 -> False   1.3.2 -> False   1.3.3 -> True
```

这组数据满足 A1–A3，但展平后并不单调：

- **满足 A1–A3**：每个 `(major, minor)` 分组内部都是单调的；major 1 中的 minor 代表版本 `1.0.0, 1.1.0, 1.2.1, 1.3.3` 依次为 `False, False, True, True`；major 代表版本 `0.9.0, 1.3.3` 依次为 `False, True`。
- **展平列表非单调**：把全部九个版本展平排序后，结果依次是 `False, False, False, False, True, False, False, False, True`——支持在 `1.2.1` 出现，在 `1.3.0`–`1.3.2` 整段又消失，直到 `1.3.3` 才重新出现。
- **分层二分要求**：因此直接对展平后的列表做二分是不正确的；需要实现 `find_earliest_supported_hierarchical`，改为先对 major 分组二分，再在选中的 major 内对 minor 分组二分，最后在选中的 minor 内对 patch 二分。

`find_earliest_supported_hierarchical` 的约定与 `find_earliest_supported` 相同，可假设 A1–A3 成立，并满足以下探测限制：

- **调用次数上限**：调用 `is_supported` 的次数必须为 $O(\log M + \log N_{\text{minor}} + \log P)$，其中 $`M`$ 为 major 数量，$`N_{\text{minor}}`$ 为单个 major 内 minor 的最大数量，$`P`$ 为单个 `(major, minor)` 分组内 patch 的最大数量。
- **禁止重复探测**：同一个版本字符串绝不能探测两次。
- **调用计数**：传入的 `is_supported` 可能是一个 `CountingProbe` 对象，用于包装底层探测函数并统计实际调用次数。

```python
class CountingProbe:
    """Wraps is_supported and counts how many times it is actually called."""
    def __init__(self, is_supported):
        self._is_supported = is_supported
        self.calls = 0

    def __call__(self, version: str) -> bool:
        self.calls += 1
        return self._is_supported(version)
```

```py
def find_earliest_supported_hierarchical(versions: list[str], is_supported) -> str | None:
    """Same contract as find_earliest_supported, but assumes A1-A3 above and must call is_supported
    (which may be a CountingProbe) O(log M + log N_minor + log P) times, where M is the number of
    majors, N_minor the largest number of minors within one major, and P the largest number of patches
    within one (major, minor) group -- never probing the same version string twice."""
```

<details>
<summary>English Original</summary>

Every call to `is_supported` now counts against a quota, so the number of calls must be as small as
possible. Support is not monotone over the whole list, but it has the following structure ("ordered"
always means ordered numerically):

- **(A1)** Within one `(major, minor)` group, support over its patches, ordered, is monotone (Part 1's
  pattern, applied only inside the group).
- **(A2)** Within one major, take each of its minor groups' *representative* — the numerically latest
  version in that group. Support over these representatives, ordered by minor, is monotone.
- **(A3)** Take each major's *representative* — the numerically latest version in that major. Support
  over these representatives, ordered by major, is monotone.

These three properties constrain only the representatives and the inside of each individual group; they
do not force the full, flat, numerically ordered list of every version to be monotone. For example, majors
0 and 1 with:

```text
0.9.0 -> False
1.0.0 -> False   1.1.0 -> False
1.2.0 -> False   1.2.1 -> True
1.3.0 -> False   1.3.1 -> False   1.3.2 -> False   1.3.3 -> True
```

satisfy A1-A3: every `(major, minor)` group is internally monotone; within major 1 the minor
representatives `1.0.0, 1.1.0, 1.2.1, 1.3.3` read `False, False, True, True`; the major representatives
`0.9.0, 1.3.3` read `False, True`. Yet the flat ordered list of all nine versions reads
`False, False, False, False, True, False, False, False, True` — support appears at `1.2.1`, disappears
again for the whole of `1.3.0`-`1.3.2`, and returns at `1.3.3`. Bisecting that flat list directly is
therefore unsound. Implement `find_earliest_supported_hierarchical`, which must instead bisect major
groups, then minor groups within the chosen major, then patches within the chosen minor.

</details>

### Part 4 —— 依赖解析

安装一个包时，包管理器要为它以及它直接或间接需要的每个包各选一个版本，并让所有声明的约束都成立。每个 `(package, version)` 用一个 `requires` 映射声明自己的直接依赖：键是依赖的包名，值是一条*约束*（constraint）。约束由一个比较运算符（`==`、`>=`、`<=`、`>`、`<`）加一个版本号组成，例如 `">=2.0.0"`。多个包可以约束同一个依赖，这时为它选定的那一个版本必须同时满足所有这些约束。可用的包保存在 `Registry` 里：

- `add_version(name, version, requires)` 登记一个可用的 `(name, version)` 和它的直接依赖。
- `versions(name)` 返回为 `name` 登记的所有版本；包名未知时返回空列表。
- `requires(name, version)` 返回这个 `(name, version)` 本身声明的约束。

```python
class Registry:
    """The available packages: name -> version -> requires."""
    def __init__(self):
        self._versions = {}

    def add_version(self, name: str, version: str, requires: dict[str, str] | None = None) -> None:
        """Registers one available (name, version) and its direct dependencies."""
        self._versions.setdefault(name, {})[version] = dict(requires or {})

    def versions(self, name: str) -> list[str]:
        """All versions registered for name (empty if the name is unknown)."""
        return list(self._versions.get(name, {}))

    def requires(self, name: str, version: str) -> dict[str, str]:
        """The constraints declared by exactly this (name, version)."""
        return self._versions[name][version]
```

`resolve(registry, root)` 按上面的要求，为 `root` 以及所选版本需要的每个包各选一个版本，并按安装顺序返回，每项是一个 `"name@version"` 字符串。安装顺序要求每个包都排在它的所有依赖之后。已选版本用不到的包不出现在结果里。如果一组选择的依赖关系成环，它就没有安装顺序，因此不合法。不存在合法的选择时返回 `None`。

```py
def resolve(registry: Registry, root: str) -> list[str] | None:
    """Chooses one version for root and for every package the chosen versions require, so that every
    declared constraint holds, and returns them as "name@version" strings in an install order: every
    package appears after all of its dependencies. Packages the chosen versions do not need are not
    listed. A choice whose dependencies form a cycle has no install order and is therefore not valid.
    Returns None if no valid choice exists."""
```

例如，注册表的内容如下：

```text
toolkit  1.0.0             requires netlib>=2.0.0, parser>=1.0.0
netlib   1.0.0
netlib   2.0.0             requires coreutil==1.0.0
netlib   2.1.0             requires coreutil>=1.2.0
parser   1.0.0             requires coreutil<1.2.0
parser   1.5.0             requires coreutil<1.0.0
coreutil 1.0.0, 1.2.0, 1.3.0   (no dependencies)
```

以 `root = "toolkit"` 解析，结果是 `["coreutil@1.0.0", "netlib@2.0.0", "parser@1.0.0", "toolkit@1.0.0"]`（`netlib` 和 `parser` 可以交换位置）。`netlib@2.1.0` 不能用：它要求 `coreutil >= 1.2.0`，而 `parser@1.0.0` 要求 `coreutil < 1.2.0`，`parser@1.5.0` 要求 `coreutil < 1.0.0`。

<details>
<summary>English Original</summary>

To install a package, the package manager must choose one version for it and for every package it needs,
directly or transitively, so that every declared constraint holds. Each `(package, version)` declares its
direct dependencies in a `requires` mapping from the dependency's package name to one *constraint*: a
comparison operator (`==`, `>=`, `<=`, `>`, `<`) followed by one version, e.g. `">=2.0.0"`. Several packages
may constrain the same dependency; all of their constraints must hold for the one version chosen for it.
The available packages are held in a `Registry` (defined above).

For example, a registry with:

```text
toolkit  1.0.0             requires netlib>=2.0.0, parser>=1.0.0
netlib   1.0.0
netlib   2.0.0             requires coreutil==1.0.0
netlib   2.1.0             requires coreutil>=1.2.0
parser   1.0.0             requires coreutil<1.2.0
parser   1.5.0             requires coreutil<1.0.0
coreutil 1.0.0, 1.2.0, 1.3.0   (no dependencies)
```

resolving `root = "toolkit"` gives `["coreutil@1.0.0", "netlib@2.0.0", "parser@1.0.0", "toolkit@1.0.0"]`
(`netlib` and `parser` may swap places). `netlib@2.1.0` cannot be used: it needs `coreutil >= 1.2.0`, while
`parser@1.0.0` needs `coreutil < 1.2.0` and `parser@1.5.0` needs `coreutil < 1.0.0`.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手写代码前值得和面试官确认：`is_supported` 是确定性的；Part 4 的约束总是一个运算符加一个版本号。

<details>
<summary>English Original</summary>

Worth confirming before coding: `is_supported` is deterministic, and Part 4's constraints are always one
operator plus one version.

</details>

### Part 1

**思路**：排序之后，`is_supported` 就成了关于下标的单调谓词，所以可以用二分查找代替线性扫描，找到最左边的 `True`。Part 3 在每一层都会复用这个二分查找。

**排序**：`sorted(versions, key=parse_version)` 把版本当作整数元组 `(major, minor, patch)` 排序，所以前导零不影响结果，`"1.10.0"` 排在 `"1.9.0"` 之后，尽管按普通字符串比较时它排在前面。

**`first_true_index(n, predicate)`** 维护仍可能包含第一个 `True` 的区间 `[left, right]`，并把目前找到的最好下标存在 `ans` 中。如果 `predicate(mid)` 为 `True`，第一个 `True` 就在 `mid` 或它的左边，于是令 `ans = mid`，继续在左边找。如果为 `False`，由单调性，`mid` 之前的每个下标也都是 `False`，于是继续在右边找。每次探测都让区间减半，所以只需 $`O(\log n)`$ 次探测，排序本身不做任何探测。例子里排好序的列表是 `1.9.0, 1.9.1, 1.10.0, 2.0.0`；搜索先探测 `1.9.1`（`True`），再探测 `1.9.0`（`False`），返回 `"1.9.1"`。

```python
def parse_version(version: str) -> tuple[int, int, int]:
    """Parses "{major}.{minor}.{patch}" into (major, minor, patch)."""
    major, minor, patch = version.split(".")
    return int(major), int(minor), int(patch)  # warning: int() drops leading zeros; never compare the raw strings


def first_true_index(n: int, predicate) -> int | None:
    """Leftmost index in range(n) with predicate(i) True, assuming predicate is monotone; else None."""
    left, right, ans = 0, n - 1, None
    while left <= right:
        mid = (left + right) // 2
        if predicate(mid):
            ans = mid
            right = mid - 1  # an earlier True may still exist, so we keep searching left
        else:
            left = mid + 1
    return ans


def find_earliest_supported_monotone(versions: list[str], is_supported) -> str | None:
    """versions: distinct "{major}.{minor}.{patch}" strings, in arbitrary order. Assumes is_supported is
    monotone once versions are ordered numerically. Returns the earliest supported version, or None."""
    # we sort, so is_supported(ordered[i]) is monotone in i and we can bisect for the leftmost True
    ordered = sorted(versions, key=parse_version)  # warning: numeric order; "1.10.0" < "1.9.0" as plain strings
    idx = first_true_index(len(ordered), lambda i: is_supported(ordered[i]))
    if idx is None:
        return None
    return ordered[idx]
```

<details>
<summary>English Original</summary>

**The idea.** Sorting turns `is_supported` into a monotone predicate over indices, so the leftmost `True` is found
by binary search instead of a linear scan; Part 3 reuses the same routine at every level.

**Sorting.** `sorted(versions, key=parse_version)` orders the versions as `(major, minor, patch)` tuples of
integers, so leading zeros do not matter, and `"1.10.0"` comes after `"1.9.0"` although it sorts before it as a
plain string.

**`first_true_index(n, predicate)`** keeps the range `[left, right]` that can still hold the first `True`, and the
best index found so far in `ans`. If `predicate(mid)` is `True`, the first `True` is at `mid` or to its left, so
`ans = mid` and the search goes on to the left. If it is `False`, then by monotonicity so is every index before
`mid`, and the search goes on to the right. Each probe halves the range, so the search makes $O(\log n)$ probes,
after a sort that probes nothing. In the example the sorted list is `1.9.0, 1.9.1, 1.10.0, 2.0.0`; the search
probes `1.9.1` (`True`), then `1.9.0` (`False`), and returns `"1.9.1"`.

</details>

### Part 2

一旦允许功能退化（regression），`is_supported(ordered[i])` 关于 `i` 就不再单调。在 Part 2 的模式（`False, True, False, True, False`）上，`first_true_index` 会停在下标 3 的 `True` 上，返回 `"3.1.3"` 而不是 `"3.1.1"`（下面的验证代码检查了这一点）。排序仍然值得保留：排序后，查找就是一次从左到右的扫描，遇到第一个命中就可以返回，因为后面的版本不可能更小。

```python
def find_earliest_supported(versions: list[str], is_supported) -> str | None:
    """Same contract as find_earliest_supported_monotone, but is_supported need not be monotone."""
    for version in sorted(versions, key=parse_version):
        if is_supported(version):  # sorted, so this first True is already the earliest
            return version
    return None
```

<details>
<summary>English Original</summary>

Once regressions are allowed, `is_supported(ordered[i])` is no longer monotone in `i`: on Part 2's pattern
(`False, True, False, True, False`), `first_true_index` lands on the `True` at index 3 and returns
`"3.1.3"` instead of `"3.1.1"` (checked below). Sorting is still worth keeping: it turns the search into a
left-to-right scan that returns on the first hit, since nothing later can be smaller.

</details>

### Part 3

**关键事实**：一个分组的代表版本能说明这个分组里是否存在受支持的版本，所以代表版本为 `False` 意味着整个分组都不受支持：

- 在 `(major, minor)` 分组内，这就是 A1：只要有一个 patch 受支持，最新的那个也受支持；
- 对一个 major，它的代表版本也是其最新 minor 分组的代表版本，因为元组先比较 minor 再比较 patch。如果这个 major 中有某个版本受支持，由 A1，该版本所在 minor 分组的代表版本为 `True`；再由 A2，之后每个 minor 分组的代表版本都为 `True`，其中包括 major 自己的代表版本。

**三次二分**：由 A3，代表版本为 `True` 的 major 构成一个后缀；二分找到其中第一个，记为 $`G`$。比它早的 major 都完全不受支持，比它晚的 major 都排在 $`G`$ 之后，而 $`G`$ 中有受支持的版本，所以答案在 $`G`$ 中。借助 A2 做同样的论证，可以找到 $`G`$ 中第一个代表版本为 `True` 的 minor 分组；由 A1，它的 patch 是单调的，最后在这些 patch 上再做一次二分就得到答案。

**在代码中**：版本只排序一次，然后分组存进 `tree`：先按 major，再按 minor，最后是 patch 的列表；字典保持插入顺序，所以每一层都按数值有序。一个 major 的代表版本是 `major_groups[i][-1][-1]`，即它最后一个 minor 分组的最后一个 patch。同一个版本可能在两层中作为代表版本被探测，又作为 patch 被探测，所以 `probe` 缓存每个结果，`is_supported` 对同一个版本绝不会调用两次。在例子上：

```text
major    0, 1                 探测 0.9.0：False，1.3.3：True      →  major 1
minor    1.0, 1.1, 1.2, 1.3   探测 1.1.0：False，1.2.1：True      →  minor 分组 1.2
patch    1.2.0, 1.2.1         探测 1.2.0：False，1.2.1 已缓存     →  "1.2.1"
```

9 个版本只调用了 5 次，符合 $`O(\log M + \log N_{\text{minor}} + \log P)`$。

**检验论证**：在小的版本集合（最多 12 个版本）上枚举所有满足 A1-A3 的支持模式，结果都和全量扫描一致。如果违反 A1（同一组内出现 `True, False, True`），patch 这一层的二分会返回后面那个 `True`。

```python
def find_earliest_supported_hierarchical(versions: list[str], is_supported) -> str | None:
    """Same contract as find_earliest_supported, but assumes A1-A3 above and must call is_supported
    (which may be a CountingProbe) O(log M + log N_minor + log P) times, where M is the number of
    majors, N_minor the largest number of minors within one major, and P the largest number of patches
    within one (major, minor) group -- never probing the same version string twice."""
    # a group's representative (its latest version) is True iff the group holds any supported version
    # so we bisect the majors by their representatives, then the minors of that major, then its patches
    if not versions:
        return None
    cache = {}

    def probe(version: str) -> bool:
        """Cached wrapper around is_supported so each version is probed at most once."""
        if version not in cache:  # warning: never call is_supported twice for one version
            cache[version] = is_supported(version)
        return cache[version]

    # sort once: Python dicts preserve insertion order, so every level stays numerically sorted
    tree: dict[int, dict[int, list[str]]] = {}
    for version in sorted(versions, key=parse_version):
        major, minor, _ = parse_version(version)
        tree.setdefault(major, {}).setdefault(minor, []).append(version)

    major_groups = [list(minors.values()) for minors in tree.values()]
    # warning: a major's representative is the last patch of its last minor, i.e. major_groups[i][-1][-1]
    major_idx = first_true_index(len(major_groups), lambda i: probe(major_groups[i][-1][-1]))
    if major_idx is None:
        return None
    minor_groups = major_groups[major_idx]
    minor_idx = first_true_index(len(minor_groups), lambda i: probe(minor_groups[i][-1]))
    patches = minor_groups[minor_idx]
    return patches[first_true_index(len(patches), lambda i: probe(patches[i]))]
```

<details>
<summary>English Original</summary>

**The key fact.** A group's representative tells whether the group contains any supported version, so a `False`
representative means that the whole group is unsupported:

- inside a `(major, minor)` group this is A1: if any patch is supported, so is the latest one;
- for a major, its representative is also the representative of its latest minor group, because tuples compare
  minor before patch. If some version of the major is supported, A1 makes the representative of its minor group
  `True`, and A2 then makes every later minor representative `True`, the major's own included.

**Three bisections.** By A3 the majors with a `True` representative form a suffix; bisect for the first of them,
$G$. Every earlier major is entirely unsupported, every later one comes after $G$, and $G$ holds a supported
version, so the answer lies in $G$. The same argument with A2 finds the first minor group of $G$ whose
representative is `True`, and A1 makes its patches monotone, so a final bisection over them finds the answer.

**In the code.** The versions are sorted once and grouped into `tree`, major, then minor, then the list of patches;
dicts keep insertion order, so every level stays numerically sorted. A major's representative is
`major_groups[i][-1][-1]`, the last patch of its last minor group. One version can be probed as a representative at
two levels and again as a patch, so `probe` caches every answer, and `is_supported` is never called twice for one
version. On the example:

```text
majors   0, 1                 probe 0.9.0: False, 1.3.3: True    ->  major 1
minors   1.0, 1.1, 1.2, 1.3   probe 1.1.0: False, 1.2.1: True    ->  minor group 1.2
patches  1.2.0, 1.2.1         probe 1.2.0: False, 1.2.1 cached   ->  "1.2.1"
```

That is 5 calls for 9 versions, matching $O(\log M + \log N_{\text{minor}} + \log P)$.

**Checking the argument.** Enumerating every support pattern that satisfies A1-A3 on small version sets (up to 12
versions), the result always equals that of the full scan. If A1 is violated (`True, False, True` inside one
group), the patch bisection returns the later `True`.

</details>

### Part 4

**思路**：选版本是一个约束满足（constraint satisfaction）搜索：一次确定一个包，某个选择导致矛盾时就撤销它，改试这个包的下一个版本。

**搜索**：`search(chosen, pending)` 保存目前选定的版本，并在 `pending` 中保存已选版本声明过、但尚未落实的 `(name, constraint)` 对。搜索从 `[(root, ">=0.0.0")]` 开始，`root` 的每个版本都满足这条约束。每次调用取出第一对：

1. 如果 `name` 已经选定版本，这条约束只需校验：成立就带着剩余列表继续搜索，不成立这个分支就返回 `None`；
2. 否则从新到旧依次尝试 `name` 满足约束的每个版本，每次都带着剩余列表加上刚选版本的依赖继续搜索；
3. `pending` 为空时，所有声明过的约束都已成立，由 `install_order` 把这组选择变成答案。

**为什么搜索是穷尽的**：每次尝试都拿到自己的一份 `chosen` 和剩余列表的副本，所以失败的尝试不会留下任何痕迹，而之后任意位置的失败都会回到最近一次选择，改试它的下一个版本。一个合法选择给每个包的版本都满足这个包上的所有约束，所以搜索每次走到这个包时都会尝试这个版本；只有在不存在合法选择时，它才返回 `None`。在例子里，最新的版本接连失败，搜索回退了好几次才成功：

```text
toolkit 1.0.0    待处理：netlib>=2.0.0，parser>=1.0.0
netlib 2.1.0     待处理：parser>=1.0.0，coreutil>=1.2.0
parser 1.5.0     待处理：coreutil>=1.2.0，coreutil<1.0.0
coreutil 1.3.0   coreutil<1.0.0 不成立
coreutil 1.2.0   coreutil<1.0.0 不成立；没有别的 coreutil 满足 >=1.2.0，回到 parser
parser 1.0.0     待处理：coreutil>=1.2.0，coreutil<1.2.0
coreutil 1.3.0   coreutil<1.2.0 不成立
coreutil 1.2.0   coreutil<1.2.0 不成立；coreutil 和 parser 都已试完，回到 netlib
netlib 2.0.0     待处理：parser>=1.0.0，coreutil==1.0.0
parser 1.5.0     待处理：coreutil==1.0.0，coreutil<1.0.0
coreutil 1.0.0   coreutil<1.0.0 不成立；回到 parser
parser 1.0.0     待处理：coreutil==1.0.0，coreutil<1.2.0
coreutil 1.0.0   coreutil<1.2.0 成立；没有待处理的约束了
```

**安装顺序**：`install_order` 在选定的版本上运行 Kahn 算法：`indegree[name]` 统计 `name` 尚未输出的依赖个数，降到 0 时输出这个包。如果有包始终没有输出，它们每一个都在等另一个同样剩下的包，所以它们的依赖中有环；函数返回 `None`，这组选择作废，搜索继续。在例子里，它先输出 `coreutil`，然后是 `netlib` 和 `parser`，最后是 `toolkit`。

**约束**：`satisfies` 按 `OPS` 中的顺序尝试运算符，其中 `>=` 和 `<=` 排在 `>` 和 `<` 之前；如果顺序反过来，`">=2.0.0"` 会先匹配 `>`，剩下的 `"=2.0.0"` 不是一个版本号。

在 2000 个随机注册表上，结果均与枚举所有版本组合的暴力解法一致。

```python
import operator
from collections import deque

# warning: two-character operators must come before one-character ones, or ">=" is read as ">"
OPS = {"==": operator.eq, ">=": operator.ge, "<=": operator.le, ">": operator.gt, "<": operator.lt}


def satisfies(version: str, constraint: str) -> bool:
    """Whether version numerically satisfies constraint (e.g. ">=2.0.0").
    Raises ValueError if constraint does not start with a supported operator."""
    for op, fn in OPS.items():
        if constraint.startswith(op):
            return fn(parse_version(version), parse_version(constraint[len(op):]))
    raise ValueError(f"bad constraint: {constraint!r}")


def install_order(registry: Registry, chosen: dict[str, str]) -> list[str] | None:
    """Kahn's algorithm over the chosen versions; None if their dependencies form a cycle."""
    # we emit a package once all its dependencies are emitted
    indegree = {name: 0 for name in chosen}  # number of dependencies not yet emitted
    dependents = {name: [] for name in chosen}
    for name, version in chosen.items():
        for dep in registry.requires(name, version):
            dependents[dep].append(name)
            indegree[name] += 1
    queue = deque(sorted(name for name in chosen if indegree[name] == 0))
    order = []
    while queue:
        name = queue.popleft()
        order.append(f"{name}@{chosen[name]}")
        for dependent in sorted(dependents[name]):
            indegree[dependent] -= 1
            if indegree[dependent] == 0:
                queue.append(dependent)
    if len(order) < len(chosen):  # warning: a shorter order means a cycle
        return None
    return order


def resolve(registry: Registry, root: str) -> list[str] | None:
    """Chooses one version for root and for every package the chosen versions require, so that every
    declared constraint holds, and returns them as "name@version" strings in an install order: every
    package appears after all of its dependencies. Packages the chosen versions do not need are not
    listed. A choice whose dependencies form a cycle has no install order and is therefore not valid.
    Returns None if no valid choice exists."""
    # we backtrack: take the first pending constraint, and try every version that satisfies it, newest first
    # each trial carries the whole remaining list, so a failure later returns to the most recent choice

    def search(chosen: dict[str, str], pending: list[tuple[str, str]]) -> list[str] | None:
        """chosen: name -> version so far; pending: declared (name, constraint) pairs not yet enforced."""
        if not pending:
            return install_order(registry, chosen)  # a cyclic choice fails here and the search goes on
        (name, constraint), rest = pending[0], pending[1:]
        if name in chosen:  # version already fixed: the constraint is only checked
            return search(chosen, rest) if satisfies(chosen[name], constraint) else None
        for version in sorted(registry.versions(name), key=parse_version, reverse=True):  # newest first
            if satisfies(version, constraint):
                # warning: copy chosen instead of mutating it, so a failed trial leaves nothing behind
                next_chosen = {**chosen, name: version}
                next_pending = rest + list(registry.requires(name, version).items())
                found = search(next_chosen, next_pending)
                if found is not None:
                    return found
        return None  # warning: the caller then tries its own next version

    return search({}, [(root, ">=0.0.0")])
```

<details>
<summary>English Original</summary>

**The idea.** Choosing the versions is a constraint-satisfaction search: fix one package at a time, and when a
choice leads to a contradiction, undo it and try that package's next version.

**The search.** `search(chosen, pending)` holds the versions chosen so far and, in `pending`, the
`(name, constraint)` pairs that the chosen versions declare and that have not been enforced yet. It starts from
`[(root, ">=0.0.0")]`, a constraint that every version of `root` meets. Each call takes the first pending pair:

1. if `name` already has a version, the constraint can only be checked: if it holds, the search goes on with the
   rest of the list, and if not, this branch returns `None`;
2. otherwise it tries every version of `name` that satisfies the constraint, newest first, each time going on with
   the rest of the list plus the requirements of the version just chosen;
3. when nothing is pending, every declared constraint holds, and `install_order` turns the choice into the answer.

**Why the search is exhaustive.** Each trial gets its own copy of `chosen` and of the remaining list, so a failed
trial leaves nothing behind, and a failure anywhere later returns to the most recent choice, which tries its next
version. A valid choice gives every package a version that satisfies all the constraints on it, so the search
tries that version whenever it reaches the package; it returns `None` only when no valid choice exists. In the
example the newest versions keep failing, and the search backs up several times before it succeeds:

```text
toolkit 1.0.0    pending: netlib>=2.0.0, parser>=1.0.0
netlib 2.1.0     pending: parser>=1.0.0, coreutil>=1.2.0
parser 1.5.0     pending: coreutil>=1.2.0, coreutil<1.0.0
coreutil 1.3.0   coreutil<1.0.0 fails
coreutil 1.2.0   coreutil<1.0.0 fails; no other coreutil meets >=1.2.0, back to parser
parser 1.0.0     pending: coreutil>=1.2.0, coreutil<1.2.0
coreutil 1.3.0   coreutil<1.2.0 fails
coreutil 1.2.0   coreutil<1.2.0 fails; no coreutil or parser left, back to netlib
netlib 2.0.0     pending: parser>=1.0.0, coreutil==1.0.0
parser 1.5.0     pending: coreutil==1.0.0, coreutil<1.0.0
coreutil 1.0.0   coreutil<1.0.0 fails; back to parser
parser 1.0.0     pending: coreutil==1.0.0, coreutil<1.2.0
coreutil 1.0.0   coreutil<1.2.0 holds; nothing pending
```

**Install order.** `install_order` runs Kahn's algorithm over the chosen versions: `indegree[name]` counts the
dependencies of `name` not yet emitted, and a package is emitted once that count drops to 0. If some packages are
never emitted, each of them waits for another one left over, so their dependencies contain a cycle; the function
returns `None`, that choice is rejected, and the search goes on. In the example it emits `coreutil`, then `netlib`
and `parser`, then `toolkit`.

**Constraints.** `satisfies` tries the operators in the order of `OPS`, where `>=` and `<=` come before `>` and
`<`; the other way round, `">=2.0.0"` would match `>` first and leave `"=2.0.0"`, which is not a version.

On 2000 random registries the result agrees with a brute force over all combinations of versions.

</details>

### 追问

- 如果每个包只能选一个版本，依赖解析是 NP 完全问题（3-SAT 可以归约到它），所以最坏情况是指数时间。实用的解析器为每个包维护一个候选版本集合，每来一条新约束就缩小这个集合，集合一旦变空就立即失败；它们还会记录每次冲突的原因，避免以后再走进同一条死路。
- 某些版本之间有环，并不意味着整个注册表无解：如果 `x@2.0.0` 和 `y@1.0.0` 互相依赖，而 `x@1.0.0` 没有任何依赖，搜索会放弃成环的选择，返回 `x@1.0.0`。
- 如果注册表允许并发调用，可以同时探测同一层的所有代表版本：总共只有三轮延迟，代价是调用次数从对数级变成 $O(M + N_{\text{minor}} + P)$。
- 带预发布后缀的版本（如 `2.1.0-beta`）排在对应的正式版之前，所以解析时要多加两个元组字段：预发布版解析成 `(2, 1, 0, 0, "beta")`，`2.1.0` 解析成 `(2, 1, 0, 1, "")`。
- 如果 `is_supported` 可能超时，就按退避策略（backoff）重试，并且绝不能把失败当成 `False` 缓存起来：代表版本上只要有一个错误的 `False`，二分就会走进错误的分组。

<details>
<summary>English Original</summary>

- Resolution with one version per package is NP-complete (3-SAT reduces to it), so the worst case is
  exponential. Practical resolvers keep a candidate set per package, shrink it on every new constraint so that
  an empty set fails at once, and record the cause of each conflict to skip the same dead end later.
- A cycle between some versions does not make a registry unsolvable: if `x@2.0.0` and `y@1.0.0` require each
  other but `x@1.0.0` requires nothing, the search rejects the cyclic choice and returns `x@1.0.0`.
- If the registry accepts concurrent calls, probe all representatives of one level at once: three rounds of
  latency in total, paid for with $O(M + N_{\text{minor}} + P)$ calls instead of a logarithmic number.
- A pre-release suffix such as `2.1.0-beta` sorts before its release, so parse it into two extra tuple fields:
  `(2, 1, 0, 0, "beta")` for the pre-release and `(2, 1, 0, 1, "")` for `2.1.0`.
- If `is_supported` can time out, retry with backoff and never cache a failure as `False`: one wrong `False`
  on a representative sends the bisection into the wrong group.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
# --- Parts 1-3 ---
versions1 = ["2.0.0", "1.10.0", "1.9.1", "1.9.0"]
support1 = {"1.9.0": False, "1.9.1": True, "1.10.0": True, "2.0.0": True}
assert find_earliest_supported_monotone(versions1, lambda v: support1[v]) == "1.9.1"

versions2 = ["3.1.4", "3.1.0", "3.1.2", "3.1.1", "3.1.3"]
support2 = dict(zip(sorted(versions2, key=parse_version), [False, True, False, True, False]))
assert find_earliest_supported(versions2, lambda v: support2[v]) == "3.1.1"
# the naive bisection of Part 1 is unsound on this same regression pattern:
assert find_earliest_supported_monotone(versions2, lambda v: support2[v]) == "3.1.3"

support3 = {
    "0.9.0": False,
    "1.0.0": False, "1.1.0": False,
    "1.2.0": False, "1.2.1": True,
    "1.3.0": False, "1.3.1": False, "1.3.2": False, "1.3.3": True,
}
probe3 = CountingProbe(lambda v: support3[v])
result3 = find_earliest_supported_hierarchical(list(support3), probe3)
assert result3 == "1.2.1" and find_earliest_supported(list(support3), lambda v: support3[v]) == result3
assert probe3.calls == 5   # against 9 versions total

# violating A1 (True, False, True within one (major, minor) group) breaks the hierarchical search
support_bad = {"1.0.0": True, "1.0.1": False, "1.0.2": True}
assert find_earliest_supported(list(support_bad), lambda v: support_bad[v]) == "1.0.0"
assert find_earliest_supported_hierarchical(list(support_bad), lambda v: support_bad[v]) == "1.0.2"

# exhaustive enumeration: every A1-A3-respecting pattern on small version sets agrees with a full scan
import itertools


def enumerate_a1_a3(majors, minors, patches):
    versions = sorted((f"{M}.{m}.{p}" for M in range(majors) for m in range(minors) for p in range(patches)),
                       key=parse_version)
    checked = 0
    for bits in itertools.product([False, True], repeat=len(versions)):
        support = dict(zip(versions, bits))
        ok = True
        for M in range(majors):
            for m in range(minors):
                seq = [support[f"{M}.{m}.{p}"] for p in range(patches)]
                ok &= not any(seq[i] and not seq[i + 1] for i in range(len(seq) - 1))
            reps = [support[f"{M}.{m}.{patches - 1}"] for m in range(minors)]
            ok &= not any(reps[i] and not reps[i + 1] for i in range(len(reps) - 1))
        major_reps = [support[f"{M}.{minors - 1}.{patches - 1}"] for M in range(majors)]
        ok &= not any(major_reps[i] and not major_reps[i + 1] for i in range(len(major_reps) - 1))
        if not ok:
            continue
        checked += 1
        expected = find_earliest_supported(versions, lambda v: support[v])
        got = find_earliest_supported_hierarchical(versions, lambda v: support[v])
        assert got == expected, (support, expected, got)
    return checked


for shape in [(2, 2, 2), (3, 2, 2), (2, 3, 2), (2, 2, 3)]:
    assert enumerate_a1_a3(*shape) > 0

# --- Part 4 ---
def build_example():
    reg = Registry()
    reg.add_version("toolkit", "1.0.0", {"netlib": ">=2.0.0", "parser": ">=1.0.0"})
    reg.add_version("netlib", "1.0.0", {})
    reg.add_version("netlib", "2.0.0", {"coreutil": "==1.0.0"})
    reg.add_version("netlib", "2.1.0", {"coreutil": ">=1.2.0"})
    reg.add_version("parser", "1.0.0", {"coreutil": "<1.2.0"})
    reg.add_version("parser", "1.5.0", {"coreutil": "<1.0.0"})
    reg.add_version("coreutil", "1.0.0", {})
    reg.add_version("coreutil", "1.2.0", {})
    reg.add_version("coreutil", "1.3.0", {})
    return reg


order = resolve(build_example(), "toolkit")
assert order == ["coreutil@1.0.0", "netlib@2.0.0", "parser@1.0.0", "toolkit@1.0.0"]

reg_cycle = Registry()
reg_cycle.add_version("app", "1.0.0", {"x": ">=1.0.0"})
reg_cycle.add_version("x", "1.0.0", {"y": ">=1.0.0"})
reg_cycle.add_version("y", "1.0.0", {"x": ">=1.0.0"})     # x <-> y: no version of either escapes it
assert resolve(reg_cycle, "app") is None

reg_avoid = Registry()
reg_avoid.add_version("app", "1.0.0", {"x": ">=1.0.0"})
reg_avoid.add_version("x", "1.0.0", {})                   # no dependency at all: breaks the potential cycle
reg_avoid.add_version("x", "2.0.0", {"y": ">=1.0.0"})
reg_avoid.add_version("y", "1.0.0", {"x": ">=1.0.0"})     # only cycles back if x picks 2.0.0
order_avoid = resolve(reg_avoid, "app")
assert order_avoid is not None and dict(e.split("@") for e in order_avoid)["x"] == "1.0.0"


def is_valid_order(registry, root, order):
    """Independently re-derives validity: every listed package's constraints hold, dependencies precede
    dependents, and the closure from root is exactly the set listed."""
    chosen = {}
    for entry in order:
        name, version = entry.rsplit("@", 1)
        if name in chosen:
            return False
        chosen[name] = version
    if root not in chosen:
        return False
    position = {e.rsplit("@", 1)[0]: i for i, e in enumerate(order)}
    reachable, stack = set(), [root]
    while stack:
        name = stack.pop()
        if name in reachable:
            continue
        reachable.add(name)
        for dep_name, constraint in registry.requires(name, chosen[name]).items():
            if dep_name not in chosen or not satisfies(chosen[dep_name], constraint):
                return False
            if position[dep_name] >= position[name]:
                return False
            stack.append(dep_name)
    return reachable == set(chosen)


assert is_valid_order(build_example(), "toolkit", order) is True


def brute_force_satisfiable(registry, root):
    names = list(registry._versions)
    for combo in itertools.product(*[registry.versions(n) for n in names]):
        assignment = dict(zip(names, combo))
        reachable, stack, ok = set(), [root], True
        while stack and ok:
            name = stack.pop()
            if name in reachable:
                continue
            reachable.add(name)
            for dep_name, constraint in registry.requires(name, assignment[name]).items():
                if dep_name not in assignment or not satisfies(assignment[dep_name], constraint):
                    ok = False
                    break
                stack.append(dep_name)
        if not ok:
            continue
        indegree = {n: 0 for n in reachable}
        adj = {n: [] for n in reachable}
        for n in reachable:
            for dep_name in registry.requires(n, assignment[n]):
                adj[dep_name].append(n)
                indegree[n] += 1
        q = deque(n for n in reachable if indegree[n] == 0)
        seen = 0
        while q:
            n = q.popleft()
            seen += 1
            for nxt in adj[n]:
                indegree[nxt] -= 1
                if indegree[nxt] == 0:
                    q.append(nxt)
        if seen == len(reachable):
            return True
    return False


assert brute_force_satisfiable(build_example(), "toolkit") is True
assert brute_force_satisfiable(reg_cycle, "app") is False


def random_registry(rng, names, max_versions=3, max_deps=2):
    reg = Registry()
    for name in names:
        vers = sorted({f"{rng.randint(1, 2)}.{rng.randint(0, 2)}.{rng.randint(0, 2)}"
                       for _ in range(rng.randint(1, max_versions))}) or ["1.0.0"]
        others = [n for n in names if n != name]
        for v in vers:
            requires = {}
            for dep in rng.sample(others, k=min(max_deps, len(others))) if others else []:
                if rng.random() < 0.6:
                    op = rng.choice([">=", "<=", ">", "<", "=="])
                    bound = f"{rng.randint(1, 2)}.{rng.randint(0, 2)}.{rng.randint(0, 2)}"
                    requires[dep] = f"{op}{bound}"
            reg.add_version(name, v, requires)
    return reg


import random

rng = random.Random(0)
mismatches = 0
for _ in range(2000):
    names = list("ABCDE")[:rng.randint(2, 5)]
    registry = random_registry(rng, names)
    root = names[0]
    got = resolve(registry, root)
    expected_sat = brute_force_satisfiable(registry, root)
    if expected_sat:
        mismatches += got is None or is_valid_order(registry, root, got) is not True
    else:
        mismatches += got is not None
assert mismatches == 0
```

</details>

</details>
