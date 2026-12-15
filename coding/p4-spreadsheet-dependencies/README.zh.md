# 带单元格依赖的电子表格（OpenSheet）

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | graph, dfs, topological-sort, recursion | 3 个部分 |
<!-- meta:end -->

## 题目

*单元格名*（cell name）由一个或多个大写字母 `A`–`Z`（列）后接一个或多个数字 `0`–`9`（行）组成，不含其他字符，例如 `A1`、`AB12`；`a1`、`A`、`A1B` 都不是单元格名。

单元格里存的要么是 Python `int`，要么是*公式*（formula）。公式是满足下面规则的字符串：

- 以 `=` 开头，后面跟一个或多个*项*（term），相邻两项之间恰好有一个 `+` 或 `-`，例如 `=R1 + 20 - S3` 或 `=5`。
- 项是单元格名，或者不超过 18 位的非负整数字面量。
- 项和运算符的前后可以有空格，项的内部不能有。
- 除此之外均不允许：不支持 `*`、`/` 和括号，第一项之前与最后一项之后也不能出现运算符；因此 `=-R1`、`=R1 - -S3`、`=R1 2` 均不合法。

读取从未 `set` 过的单元格名会返回 `0`，无论是直接读取还是经由公式引用均如此。当 `set` 或 `get` 收到非法单元格名时均抛出 `FormulaError`；当 `set` 收到的值既不是 `int` 也不是合法公式时，同样抛出 `FormulaError`。

<details>
<summary>English Original</summary>

A *cell name* is one or more uppercase letters `A`–`Z` (the column) followed by one or more digits
`0`–`9` (the row) and nothing else, such as `A1` or `AB12`; `a1`, `A` and `A1B` are not cell names. A
cell holds either a Python `int` or a *formula*: a string made of `=` followed by one or more *terms*,
with exactly one `+` or `-` between consecutive terms, for example `=R1 + 20 - S3` or `=5`. A term is a
cell name or a non-negative integer literal of at most 18 digits. Spaces may appear before or after any
term or operator, but not inside a term. Nothing else is allowed: no `*`, `/` or parentheses, and no
operator before the first term or after the last, so `=-R1`, `=R1 - -S3` and `=R1 2` are all invalid.
Reading a cell name that was never passed to `set`, directly or through a formula, gives `0`. Both `set`
and `get` raise `FormulaError` when given a name that is not a cell name; `set` also raises it for a
value that is neither an `int` nor a valid formula.

</details>

### Part 1 —— 按需求值

实现 `LazySpreadsheet`。如果某个单元格的公式直接引用自身，或经由其他单元格的公式间接引用自身，这些单元格就构成*循环依赖*（circular dependency）。

- `set(name, value)` 将 `value`（一个 `int` 或一条公式字符串）存为 `name` 的内容，覆盖其原有内容。即使该公式会造成循环依赖，`set` 依然照常存入。
- `get(name)` 返回 `name` 当前的整数值：若内容为字面量则直接返回；若为公式，则将其引用的每个单元格递归替换为该单元格的当前值后求值。若求值过程需要用到处于循环依赖中的某个单元格，`get(name)` 必须抛出 `CycleError`，否则正常返回。

可以假设：从任意单元格出发沿引用链游走（不重复经过同一单元格），路径长度不超过 200 个单元格。

```py
class LazySpreadsheet:
    def set(self, name: str, value: int | str) -> None:
        """Stores value for name. Raises FormulaError if name or value is not of the shape above."""

    def get(self, name: str) -> int:
        """Evaluates name, recursively reading the cells its formula references.
        Raises CycleError if that needs a cell on a circular dependency."""
```

例如，依次设置 `P4 = 6`、`Q2 = 17`、`M3 = "=Q2 - P4"`、`M8 = "=M3 - P4 + 30"` 后，`get("M8")` 为 `35`；接着更新 `P4 = 14`，再次读取 `M8` 得到 `19`（此时 `M3` 为 `3`）。先设置 `U1 = "=U2"`、再设置 `U2 = "=U1"`，两次调用均会成功；随后调用 `get("U1")` 抛出 `CycleError`，对任何公式引用了 `U1` 的单元格调用 `get` 同样抛出 `CycleError`。

<details>
<summary>English Original</summary>

Implement `LazySpreadsheet`. `set(name, value)` stores `value` — an `int`, or a formula string — for
`name`, replacing whatever `name` held before. `get(name)` returns the current integer value of `name`:
the literal itself, or the formula evaluated by substituting, for every cell it references, that cell's
own current value, recursively. Cells form a *circular dependency* when a cell's formula reads that same
cell, directly or through other cells' formulas. `set` stores a formula even if it creates one;
`get(name)` must raise `CycleError` if evaluating `name` needs the value of a cell on a circular
dependency, and return normally otherwise. You may assume that following references from any cell,
without visiting a cell twice, never passes through more than 200 cells.

For example, after setting `P4 = 6`, `Q2 = 17`, `M3 = "=Q2 - P4"` and `M8 = "=M3 - P4 + 30"`,
`get("M8")` is `35`. Setting `P4 = 14` afterwards and reading `M8` again gives `19`, since `M3` is now
`3`. Setting `U1 = "=U2"` and then `U2 = "=U1"` both succeed; `get("U1")` then raises `CycleError`, and
so does `get` on any cell whose formula reads `U1`.

</details>

### Part 2 —— 写入时立即更新

实现 `Spreadsheet`。其 `set`/`get` 契约与 `LazySpreadsheet` 基本一致，区别如下：

- `set(name, value)` 立即重算所有受影响的单元格，使每个单元格的缓存值始终保持最新。与 `LazySpreadsheet.set` 不同，如果新 `value` 会造成循环依赖，`set` 必须拒绝此次写入并抛出 `CycleError`，不修改任何状态——该单元格原有内容、依赖图和所有缓存值均保持原样。
- `get(name)` 仅读取已算好的缓存值，时间复杂度为 $O(1)$。

```py
class Spreadsheet:
    def set(self, name: str, value: int | str) -> None:
        """Same contract as LazySpreadsheet.set, but recomputes every affected cell immediately, and
        raises CycleError (without changing anything) if value would create a circular dependency."""

    def get(self, name: str) -> int:
        """O(1): returns the already-computed value of name."""
```

按 Part 1 示例的顺序做同样的 `set` 调用，`get("M8")` 依然先返回 `35`，`P4` 更新后返回 `19`；不同的是现在每次 `get` 都只是一次缓存查找，因为 `P4` 变更时 `set` 已立即重算了 `M8`（及其与 `P4` 之间的所有中间单元格）。依次调用 `set("U1", "=U2")` 和 `set("U2", "=U1")`，第二次调用直接抛出 `CycleError`，且 `U1`、`U2` 及其他所有单元格状态不受任何影响。

<details>
<summary>English Original</summary>

Implement `Spreadsheet` with the same `set`/`get` contract, except that `set` keeps every cell's value
up to date immediately, so that `get` only ever reads an already-computed value and runs in $O(1)$.
Unlike `LazySpreadsheet.set`, if the new `value` would create a circular dependency, `set` must reject
it and raise `CycleError` instead of storing anything, leaving the cell's previous content, the
dependency graph and every cached value exactly as they were.

With the same sequence of `set` calls as the Part 1 example, `get("M8")` again returns `35`, then `19`
after `P4` is updated — but now every `get` is a plain cache lookup, because `set` already recomputed
`M8` (and everything between it and `P4`) when `P4` changed. Calling `set("U1", "=U2")` and then
`set("U2", "=U1")` raises `CycleError` on the second call, and neither `U1`, `U2`, nor any other cell is
affected by the rejected call.

</details>

### Part 3 —— 边界情形

实现并验证 `Spreadsheet` 的以下行为（注明处同时涵盖 `LazySpreadsheet`）：

- **覆盖公式时清理旧边**：用新公式或字面量覆盖原本存有公式的单元格时，必须删除其旧依赖边——它先前引用的单元格后续变更时不再触发其重算。
- **直接自引用与多节点环**：`Spreadsheet.set` 既要拒绝直接自引用（`set("H2", "=H2")`），也要拒绝跨多个单元格的环；同样两种情形在 `LazySpreadsheet` 中仅在 `get` 时才抛出 `CycleError`。
- **前向引用未设置单元格**：公式可引用尚未 `set` 的单元格（此时读作 `0`）；日后对该单元格调用 `set` 时，所有直接或间接依赖它的单元格均须同步更新。
- **菱形（diamond）依赖去重重算**：若两个单元格同时读取同一公共单元格，而第四个单元格又同时读取这两个单元格，对公共单元格执行一次 `set` 时，第四个单元格应恰好重算一次，而非沿每条路径重复计算。
- **字面量改为公式**：用公式覆盖原本存有字面量的单元格时，须立即建立新依赖边——从本次 `set` 调用起，该单元格自身及所有直接或间接依赖它的单元格都立即反映新公式的结果，而非过时的旧字面量。

<details>
<summary>English Original</summary>

Implement and pass tests for the following behaviors of `Spreadsheet` (and, where noted, of
`LazySpreadsheet`):

- Overwriting a cell that held a formula, with a new formula or a literal, drops its old dependency
  edges: a cell it used to read no longer triggers its recomputation.
- A direct self-reference (`set("H2", "=H2")`) and a cycle that runs through several cells are both
  rejected by `Spreadsheet.set`; the same two cases are only caught by `LazySpreadsheet.get`.
- A formula may reference a cell that has not been `set` yet (it reads as `0`); setting that cell
  afterwards updates every cell that transitively depends on it.
- In a "diamond" — two cells that both read a common cell, and a fourth cell that reads both of them —
  a single `set` on the common cell recomputes the fourth cell exactly once, not once per path to it.
- Overwriting a cell that held a literal with a formula adds its new dependency edges immediately: the
  cell's own cached value and every cell that transitively reads it reflect the formula from that same
  `set` call, not a stale literal.

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认两点：第一，公式是否支持乘除法或区域引用（这里假设不支持，以便将解析器控制在二十行以内）；第二，非法单元格名是立即报错还是等到真正求值时才报错（这里假设 `set` 与 `get` 均立即校验报错）。

<details>
<summary>English Original</summary>

Worth confirming first: whether formulas may use multiplication, division or ranges (assumed not here,
to keep the parser under twenty lines), and whether a malformed cell name should fail immediately or
only once it is actually read (assumed immediately, in both `set` and `get`).

</details>

### Part 1

**公式解析**：`_FORMULA_RE` 用一条正则表达式描述完整语法：一个项，后接任意多个“`[+-]` 加一个项”。公式必须以一个不带符号的项开头，之后的每个项前面恰好有一个运算符，因此单次 `fullmatch` 就能完成语法校验，同时挡掉前置运算符、连续两项以及尾随运算符。随后 `_SIGNED_TERM_RE` 把已通过校验的公式拆成带符号的项。

**Python 细节**：单元格名用 `fullmatch` 检查，因为带 `$` 锚点的 `match` 也会接受 `"A1\n"`。`bool` 值会被拒绝，尽管 Python 把它算作 `int`。代码开头有 `from __future__ import annotations`：没有它，类里的注解 `set[str]` 会指向上面定义的 `set` 方法，定义这个类时就会出错。

**`get` 是一次深度优先搜索**：`set` 只做校验和存储，所以 `get` 必须自己找环。`_eval(name)` 递归地计算 `name` 的公式读取的单元格，`visiting` 存放当前路径上的单元格，也就是已经开始计算、尚未算完的那些。一个单元格在读取它的公式之前加入 `visiting`，值算出来之后离开，所以再次遇到 `visiting` 中的单元格，说明它自己的计算又绕回了它：这是循环依赖，抛出 `CycleError`。一个单元格算完之后经由另一条路径再次遇到，并不是环，直接从 `memo` 取值。

**只在一次调用内有效的 memo**：如果 memo 跨多次 `get` 调用保留，那么它读过的某个单元格一旦被重新 `set`，memo 就过期了，因为 Part 1 不记录谁依赖谁。只在单次调用内有效的局部 `memo` 不需要失效逻辑，并且对 $`N`$ 个单元格仍是 $`O(N)`$ 时间，因为共享的子单元格每次调用只算一次，而不是每条路径算一次。例子里，`get("M8")` 读了两次 `P4`，一次经由 `M3`，一次直接读取：

```text
M8 = M3 - P4 + 30       计算
  M3 = Q2 - P4          计算
    Q2 = 17
    P4 = 6
  M3 = 11
  P4 = 6                取自 memo
M8 = 11 - 6 + 30 = 35
```

至于环，`get("U1")` 把 `U1` 放上路径，再去计算 `U2`，而 `U2` 的公式读取的 `U1` 仍在 `visiting` 中。

**递归深度**：链上每个单元格占三层 Python 栈帧（`_eval`、`_eval_terms` 和 `lookup` 这个 lambda），所以约 330 个单元格的长链就会耗尽默认的 1000 层递归上限。题目保证任何引用链最多经过 200 个单元格，递归深度远在上限之内。

```python
from __future__ import annotations  # warning: keeps set[str] from naming the class's set() method

import re


class FormulaError(ValueError):
    """Bad cell name, or bad formula syntax."""


class CycleError(ValueError):
    """A formula depends on itself, directly or indirectly."""


CELL_RE = re.compile(r'[A-Z]+[0-9]+')
# we write the whole grammar as one regex: a term, then any number of "[+-] term" blocks
_TERM = r'(?:[A-Z]+[0-9]+|[0-9]{1,18})'
_FORMULA_RE = re.compile(rf' *{_TERM}(?: *[+-] *{_TERM})* *')  # spaces only around terms
_SIGNED_TERM_RE = re.compile(rf'[+-]?{_TERM}')


def _check_name(name: str) -> None:
    """Raises FormulaError if name is not a valid cell name."""
    if not CELL_RE.fullmatch(name):  # warning: not match() with '$', which also accepts 'A1\n'
        raise FormulaError(f"not a valid cell name: {name!r}")


def parse_formula(formula: str) -> list[tuple[int, str, int | str]]:
    """Returns the formula's (sign, kind, value) terms, kind in {'NUM', 'CELL'}."""
    if not isinstance(formula, str) or not formula.startswith('='):
        raise FormulaError(f"formula must start with '=': {formula!r}")
    body = formula[1:]
    # warning: a bare term comes first, so there is no unary minus ("=-A1")
    if not _FORMULA_RE.fullmatch(body):
        raise FormulaError(f"not a valid formula: {formula!r}")
    # then we split the valid formula into its signed terms
    terms = []
    for token in _SIGNED_TERM_RE.findall(body.replace(' ', '')):
        sign, token = (-1, token[1:]) if token[0] == '-' else (1, token.lstrip('+'))
        terms.append((sign, 'CELL', token) if CELL_RE.fullmatch(token) else (sign, 'NUM', int(token)))
    return terms


def _referenced_cells(value: int | str) -> set[str]:
    """Validates value; returns the cells its formula references (empty for a literal)."""
    if isinstance(value, int) and not isinstance(value, bool):  # warning: True is an int too
        return set()
    if isinstance(value, str) and value.startswith('='):
        return {item for _, kind, item in parse_formula(value) if kind == 'CELL'}
    raise FormulaError(f"neither an int nor a formula: {value!r}")


def _eval_terms(value: int | str, lookup) -> int:
    """lookup(cell) returns the value of a cell the formula reads."""
    if isinstance(value, int):
        return value
    total = 0
    for sign, kind, item in parse_formula(value):
        total += sign * (item if kind == 'NUM' else lookup(item))
    return total


class LazySpreadsheet:
    def __init__(self):
        self.contents = {}  # cell -> int or formula

    def set(self, name: str, value: int | str) -> None:
        """Stores value for name. Raises FormulaError if name or value is not of the shape above."""
        _check_name(name)
        _referenced_cells(value)  # we validate now; get() parses the formula again
        self.contents[name] = value  # warning: no cycle check here, get() finds cycles

    def get(self, name: str) -> int:
        """Evaluates name, recursively reading the cells its formula references.
        Raises CycleError if that needs a cell on a circular dependency."""
        _check_name(name)
        return self._eval(name, set(), {})

    def _eval(self, name: str, visiting: set[str], memo: dict[str, int]) -> int:
        """Evaluates name via DFS, caching values in memo; raises CycleError on a cycle back into visiting."""
        # we run a DFS: visiting is the current path, a path back into it is a cycle
        # memo lives for one get() only, so it never goes stale, and a shared sub-cell is evaluated once
        if name in memo:
            return memo[name]
        if name in visiting:
            raise CycleError(f"circular reference through {name!r}")
        value = self.contents.get(name)
        if value is None:
            memo[name] = 0  # a cell never set reads as 0
            return 0
        visiting.add(name)  # warning: mark before recursing, so a path back to name is caught
        result = _eval_terms(value, lambda cell: self._eval(cell, visiting, memo))
        visiting.discard(name)  # warning: visiting is only the current path, finished cells answer from memo
        memo[name] = result
        return result
```

<details>
<summary>English Original</summary>

**Parsing.** `_FORMULA_RE` encodes the whole grammar, a term and then any number of `[+-]term` blocks, in one
pattern. A formula must start with a bare term, and every later term needs exactly one operator before it, so a
single `fullmatch` both validates a formula and rejects a leading operator, two terms in a row, and a trailing
operator. `_SIGNED_TERM_RE` then splits an already-valid formula into its signed terms.

**Python details.** Cell names are checked with `fullmatch`, since `match` with a `$` anchor also accepts `"A1\n"`.
A `bool` is rejected as a value, although Python counts it as an `int`. And the code starts with
`from __future__ import annotations`: without it, the annotation `set[str]` inside the class would name the method
`set` defined above it, and defining the class would fail.

**`get` is a depth-first search.** `set` only validates and stores, so `get` must find cycles itself. `_eval(name)`
evaluates the cells that `name`'s formula reads, recursively, and `visiting` holds the cells on the current path,
those whose evaluation has started but not finished. A cell joins `visiting` before its formula is read and leaves
when its value is known, so meeting a cell of `visiting` again means that its own evaluation has led back to it: a
circular dependency, and `CycleError`. A cell met again after it is done, through a second path, is no cycle; it
answers from `memo`.

**A memo for one call only.** A memo persisted across separate `get` calls would go stale the moment a cell it read
is `set` again, since Part 1 keeps no record of who depends on whom. A `memo` local to one call needs no
invalidation and still gives $O(N)$ time for $N$ cells, since a shared sub-cell is evaluated once per call rather
than once per path. In the example, `get("M8")` reads `P4` twice, once through `M3` and once directly:

```text
M8 = M3 - P4 + 30       evaluate
  M3 = Q2 - P4          evaluate
    Q2 = 17
    P4 = 6
  M3 = 11
  P4 = 6                from memo
M8 = 11 - 6 + 30 = 35
```

For the cycle, `get("U1")` puts `U1` on the path and evaluates `U2`, whose formula reads `U1`, still in `visiting`.

**Recursion depth.** Each cell of a chain costs three Python frames (`_eval`, `_eval_terms` and the `lookup`
lambda), so a chain of about 330 cells exhausts the default limit of 1000. The statement's bound of 200 cells along
any chain of references keeps the recursion well inside it.

</details>

### Part 2

**思路**：在两个方向上都保存依赖图，这样 `set` 能找到它影响的每个单元格，并在改动任何东西之前检查是否成环。

**两张表**：`dependencies[name]` 是 `name` 的公式读取的单元格，`dependents[name]` 是读取 `name` 的单元格。

**判环**：表里从来没有环，所以新出现的环一定用到了某条新边：`name` 读取的 `new_refs` 中有某个单元格就是 `name` 本身，或者已经直接或间接地读取 `name`，也就是从 `name` 出发沿 `dependents` 往前走能到达的单元格。从 `name` 出发沿 `dependents` 遍历一次（`_affected`）就能回答这个问题（`new_refs` 与到达的集合是否相交），而且这次遍历在改动任何东西之前进行。

**需要重算的单元格**：同一次遍历还给出 `affected`：`name` 以及直接或间接读取它的每个单元格，正好是值可能改变的那些单元格。这个集合只取决于谁读取 `name`，而本次调用不会改变这一点。

**无需回滚**：因为检查在任何修改之前进行，拒绝写入时直接不往下做就行。如果先写入，发现环再回滚，就得恢复这个单元格之前的公式，而不只是把它清掉；对一个已经存在的单元格，这很容易写错。

**更新**：值被接受之后，`set`：

1. 删除旧边：对旧公式读取的每个单元格 `old`，把 `name` 从 `dependents[old]` 中移除；
2. 加入新边，并存下新值；
3. 按拓扑序重算 `affected` 中的单元格，这个顺序由 `_topological_order` 用 Kahn 算法求出，只计算 `affected` 内部的输入。

一个单元格在 `affected` 内的输入都在它之前重算，在 `affected` 外的输入没有变化，所以 `_recompute_one` 可以直接从 `cache` 读取所有输入，而且每个单元格只重算一次，菱形依赖也不例外。例子里：

```text
set("P4", 14)      affected = {P4, M3, M8}，new_refs 为空：没有环
                   顺序 P4、M3、M8：M8 读取 P4 和 M3，所以排在两者之后
                   cache：P4 = 14，M3 = 17 - 14 = 3，M8 = 3 - 14 + 30 = 19
set("U2", "=U1")   已存有 U1 = "=U2"，所以 affected = {U2, U1}，new_refs = {U1} 与它相交：
                   CycleError，什么都没有改变
```

如果先重算 `M8` 再重算 `M3`，`M8` 会读到旧值 `M3 = 11`，得到 27。

```python
from __future__ import annotations  # warning: keeps set[str] from naming the class's set() method

from collections import deque


class Spreadsheet:
    def __init__(self):
        self.contents = {}       # cell -> int or formula
        self.cache = {}          # cell -> computed value
        self.dependencies = {}   # cell -> set of cells it reads
        self.dependents = {}     # cell -> set of cells that read it

    def set(self, name: str, value: int | str) -> None:
        """Same contract as LazySpreadsheet.set, but recomputes every affected cell immediately, and
        raises CycleError (without changing anything) if value would create a circular dependency."""
        # we check for a cycle before touching anything:
        # value closes a cycle iff one of its references is name or already (transitively) reads name
        # the same traversal gives the cells to recompute
        _check_name(name)
        new_refs = _referenced_cells(value)  # raises FormulaError, touches nothing yet
        affected = self._affected(name)  # everyone that (transitively) reads name, incl. itself
        if new_refs & affected:
            raise CycleError(f"{name} = {value!r} would close a cycle")
        # warning: nothing above was mutated, so a rejected set needs no rollback

        # first we drop the old edges
        # warning: otherwise a formula that no longer reads X would still be recomputed on X
        for old in self.dependencies.get(name, ()):
            self.dependents[old].discard(name)
        # then we add the new ones
        self.dependencies[name] = new_refs
        for ref in new_refs:
            self.dependents.setdefault(ref, set()).add(name)
        self.contents[name] = value
        # then we recompute in topological order, so a diamond is recomputed once
        for cell in self._topological_order(affected):
            self._recompute_one(cell)

    def get(self, name: str) -> int:
        """O(1): returns the already-computed value of name."""
        _check_name(name)
        return self.cache.get(name, 0)

    def _affected(self, name: str) -> set[str]:
        """name plus everything reachable from it by following dependents (who reads whom)."""
        affected, stack = {name}, [name]
        while stack:
            cell = stack.pop()
            for dep in self.dependents.get(cell, ()):
                if dep not in affected:
                    affected.add(dep)
                    stack.append(dep)
        return affected

    def _topological_order(self, affected: set[str]) -> list[str]:
        """Returns affected cells in topological order, with each cell after its inputs inside affected."""
        # Kahn's algorithm restricted to the affected cells
        indegree = {cell: sum(dep in affected for dep in self.dependencies.get(cell, ())) for cell in affected}
        queue = deque(cell for cell in affected if not indegree[cell])
        order = []
        while queue:
            cell = queue.popleft()
            order.append(cell)
            for dep in self.dependents.get(cell, ()):
                if dep in affected:
                    indegree[dep] -= 1
                    if not indegree[dep]:
                        queue.append(dep)
        return order

    def _recompute_one(self, cell: str) -> None:
        """Recomputes self.cache[cell] from self.contents and already-cached input values (0 if unset)."""
        value = self.contents.get(cell)
        if value is None:
            self.cache[cell] = 0  # a cell never set reads as 0
            return
        self.cache[cell] = _eval_terms(value, lambda ref: self.cache.get(ref, 0))  # its inputs are already computed
```

**代价**：`get` 仅执行一次名称校验加一次字典查询，耗时数百纳秒，无论整张表有 2 个还是 20,000 个单元格都保持常数级。`set` 的耗时与受影响单元格数加上其公式长度（以及 `name` 旧公式的长度）成线性关系，因为遍历到的每条依赖边都对应其中的一项；在长链上每个单元格仅需数微秒，且与链外的无关单元格数量完全无关。

<details>
<summary>English Original</summary>

**The idea.** Keep the dependency graph in both directions, so that `set` can find every cell it affects, and check
for a cycle before it changes anything.

**Two maps.** `dependencies[name]` is what `name`'s formula reads, and `dependents[name]` is who reads `name`.

**The cycle test.** The sheet never holds a cycle, so a new one would have to use one of the new edges: `name` reads
some cell of `new_refs` that is `name` itself or already reads `name`, directly or through other cells, that is, a
cell that `name` reaches by walking `dependents` forward. One traversal from `name` over `dependents`, `_affected`,
answers that (does `new_refs` meet the reached set?), and it runs before anything is touched.

**The cells to recompute.** The same traversal gives `affected`: `name` and every cell that reads it, directly or
not, which are exactly the cells whose values can change. That set depends only on who reads `name`, which this
call does not change.

**No rollback.** Because the check runs before any mutation, rejecting means simply not proceeding. Committing first
and rolling back on a detected cycle would have to restore the cell's previous formula, not just erase it, which is
easy to get wrong for a cell that already existed.

**Updating.** Once the value is accepted, `set`:

1. drops the old edges, removing `name` from `dependents[old]` for every cell `old` that the previous formula read;
2. adds the new edges and stores the value;
3. recomputes the cells of `affected` in topological order, which `_topological_order` finds with Kahn's algorithm,
   counting only the inputs inside `affected`.

A cell's inputs inside `affected` are recomputed before it, and its inputs outside `affected` did not change, so
`_recompute_one` can read them all from `cache`, and every cell is recomputed once, even in a diamond. In the
example:

```text
set("P4", 14)      affected = {P4, M3, M8} and new_refs is empty: no cycle
                   order P4, M3, M8: M8 reads P4 and M3, so it comes after both
                   cache: P4 = 14, M3 = 17 - 14 = 3, M8 = 3 - 14 + 30 = 19
set("U2", "=U1")   U1 = "=U2" is stored, so affected = {U2, U1}, and new_refs = {U1} meets it:
                   CycleError, and nothing has changed
```

Recomputing `M8` before `M3` would have read the old value `M3 = 11` and given 27.

**Cost.** `get` is a name check plus one dict lookup: a few hundred nanoseconds, the same on a sheet of two cells
as on one of 20000. `set` takes time linear in the number of affected cells plus the length of their
formulas (and of `name`'s old one), since every dependency edge it follows is a term of one of those
formulas: several microseconds per cell of a long chain, however many cells lie outside it.

</details>

### Part 3

每种边界情形都由上面的实现自然覆盖：

- **清理旧依赖边**：通过判环检查之后，`set` 立刻对 `self.dependencies.get(name, ())` 中的每个单元格 `old`，把 `name` 从 `dependents[old]` 中移除；没有这个循环，`name` 已经不再读取的单元格仍会触发它的重算。
- **环**：`_affected(name)` 包含 `name` 本身，所以像 `set("H2", "=H2")` 这样的自引用，它的引用立刻与之相交；经过多个单元格的环，它的引用会在某个读取 `name` 的单元格处与之相交。`LazySpreadsheet` 不维护依赖图，所以只有当 `get` 递归进入环时才能发现它。
- **从未设置的单元格**：它们通过 `.get(name, 0)` 读作 `0`；读取它们的公式会像其他公式一样把自己加入该单元格的 `dependents`，所以之后设置这个单元格时，会找到并重算它的所有读者。
- **菱形依赖**：这正是拓扑序的用处：`_affected` 把每个单元格只收集一次，`_topological_order` 把每个单元格只输出一次，所以一次 `set` 中没有单元格会被重算两次。
- **字面量改为公式**：`set` 在写入任何东西之前读取 `self.dependencies.get(name, ())`，单元格第一次存入公式时它就是空的，所以“字面量改公式”时加新边与“公式改字面量”时删旧边走的是同一段代码，不必拆成两个需要手工保持同步的分支。新边在重算之前就已加好，所以 `name` 和它的读者会立刻反映新公式。

<details>
<summary>English Original</summary>

Each edge case falls out of the pieces above:

- **Old edges are dropped.** Right after the cycle check, `set` removes `name` from `dependents[old]` for every
  cell `old` in `self.dependencies.get(name, ())`; without that loop, a cell that `name` no longer reads would
  still trigger its recomputation.
- **Cycles.** `_affected(name)` contains `name` itself, so the references of a self-reference such as
  `set("H2", "=H2")` meet it at once, and those of a cycle through several cells meet it at a cell that reads
  `name`. `LazySpreadsheet` keeps no graph, so it finds a cycle only when `get` recurses into one.
- **Cells never set.** They read as `0` through `.get(name, 0)`, and a formula that reads one adds itself to that
  cell's `dependents` like any other, so setting the cell later finds and recomputes all its readers.
- **The diamond.** This is what the topological order is for: `_affected` collects each cell once and
  `_topological_order` emits each once, so no cell is recomputed twice in one `set`.
- **Literal to formula.** `set` reads `self.dependencies.get(name, ())` before writing anything, and that is
  simply empty the first time `name` holds a formula, so adding edges for a literal-to-formula change and dropping
  edges for the reverse are the same lines, not two separate cases to keep in sync. The new edges are in place
  before the recomputation, so `name` and its readers reflect the formula at once.

</details>

### 追问

- **区域引用（如 `SUM(A1:A100)`）**：区域引用会向覆盖的每个单元格建立依赖边；真正的难点不在于求和计算本身，而在于插入或删除行列时如何高效维护这组依赖边。
- **批量写入 `set_many`**：必须在全部新边就位后统一判环，因为多次写入可能合力闭合一个环（例如 `X1 = "=Y1"` 与 `Y1 = "=X1"`）。对所有受影响单元格的并集执行一次 Kahn 拓扑排序，既能判环又能得到重算顺序，使涉及 $K$ 个单元格的 $`B`$ 次写入总代价保持在 $O(K)$，而非 $O(B \cdot K)$。
- **写多读少场景（脏标记）**：急切重算让每次 `set` 都付出传播成本，即便结果之后无人读取；在写入远多于读取的工作负载下，更适合在 `set` 时仅把下游标记为“脏”（dirty flag），延迟到下一次 `get` 时再按需重算。

<details>
<summary>English Original</summary>

- A range such as `SUM(A1:A100)` would add a dependency edge to every cell it covers; the hard part is
  updating that edge set when rows are inserted or deleted, not evaluating the sum itself.
- A batched `set_many` must check for cycles with all of its new edges in place, since two writes can
  close a cycle together (`X1 = "=Y1"`, `Y1 = "=X1"`); one Kahn topological sort over the union of the
  affected cells both detects that and gives the recompute order, so $B$ writes touching $K$ cells cost
  $O(K)$, not $O(B \cdot K)$.
- Eager recomputation pays for every `set`, even one nobody reads again; a sheet written far more often
  than it is read favors marking dependents merely "dirty" and recomputing only on the next `get`.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
import random
import re
import time


def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__} from {fn.__name__}{args!r}")


# ---- the worked example from the statement, both spreadsheets ----
for Sheet in (LazySpreadsheet, Spreadsheet):
    sh = Sheet()
    sh.set('P4', 6)
    sh.set('Q2', 17)
    sh.set('M3', '=Q2 - P4')
    sh.set('M8', '=M3 - P4 + 30')
    assert sh.get('M8') == 35
    sh.set('P4', 14)
    assert sh.get('M8') == 19 and sh.get('M3') == 3

# ---- LazySpreadsheet: set() stores cycles; get() raises on every cell that needs one ----
lz = LazySpreadsheet()
lz.set('U1', '=U2')
lz.set('U2', '=U1')
lz.set('V1', '=U1 + 1')  # not on the cycle, but reads it
lz.set('H2', '=H2 + 1')  # self-reference
lz.set('W1', 5)
for cell in ('U1', 'U2', 'V1', 'H2'):
    expect(CycleError, lz.get, cell)
assert lz.get('W1') == 5
lz.set('U2', 8)  # overwriting breaks both cycles
lz.set('H2', 3)
assert (lz.get('U1'), lz.get('V1'), lz.get('H2')) == (8, 9, 3)
deep = LazySpreadsheet()  # the longest chain Part 1 allows
deep.set('K1', 1)
for i in range(2, 201):
    deep.set(f'K{i}', f'=K{i - 1} + 1')
assert deep.get('K200') == 200
for i in range(201, 400):
    deep.set(f'K{i}', f'=K{i - 1} + 1')
expect(RecursionError, deep.get, 'K399')  # ~3 frames per cell: 399 cells pass the limit of 1000


# ---- Spreadsheet: set() rejects a cycle and changes nothing ----
def state(sh):
    return (dict(sh.contents), dict(sh.cache),
            {k: set(v) for k, v in sh.dependencies.items()}, {k: set(v) for k, v in sh.dependents.items()})


sh = Spreadsheet()
sh.set('U1', '=U2 + 1')  # U2 is not set yet; reads as 0 for now
sh.set('H2', 7)
sh.set('V1', '=H2 + U1')
before = state(sh)
for name, value in (('U2', '=U1'), ('H2', '=H2 + 1'), ('H2', '=V1 - 2'), ('U2', '=V1')):
    expect(CycleError, sh.set, name, value)
    assert state(sh) == before
assert (sh.get('U1'), sh.get('H2'), sh.get('V1')) == (1, 7, 8)
sh.set('U1', 4)  # U1 stops reading U2 ...
sh.set('U2', '=U1')  # ... so this no longer closes a cycle
assert (sh.get('U2'), sh.get('V1')) == (4, 11)

# ---- Part 3 and the statement's syntax rules ----
for bad_name in ('a1', '1A', 'A', 'A1B', 'A 1', 'A1\n'):
    for sheet in (LazySpreadsheet(), Spreadsheet()):
        expect(FormulaError, sheet.set, bad_name, 1)
        expect(FormulaError, sheet.get, bad_name)
for bad in ('=', '=D4*2', '=(D4+2)', '=D4++E4', '=D4--E4', '=D4 - -E4', '=D4+', '=-D4', '=+D4', '=D4 E4',
            '=D 4', '=D4 2', '=d4+2', '=D4\t+ 2', '=' + '9' * 19, '=' + '9' * 5000, '42', ' =D4', 4.0, True):
    for sheet in (LazySpreadsheet(), Spreadsheet()):
        expect(FormulaError, sheet.set, 'D5', bad)
sh = Spreadsheet()
for good, value in (('=5', 5), ('=007', 7), ('=' + '9' * 18, 10 ** 18 - 1), ('=  D4 +E4 -  3 ', -3)):
    sh.set('D5', good)
    assert sh.get('D5') == value

sh = Spreadsheet()  # overwriting drops the old dependency
sh.set('J1', 4)
sh.set('K1', '=J1 + 6')
sh.set('K1', 70)
assert 'K1' not in sh.dependents['J1']
sh.set('J1', 500)
assert sh.get('K1') == 70

sh = Spreadsheet()  # ... and the reverse: a literal overwritten with a formula picks up edges at once
sh.set('J1', 4)
sh.set('K1', 70)
sh.set('K1', '=J1 + 6')
assert 'K1' in sh.dependents['J1'] and sh.get('K1') == 10
sh.set('J1', 500)
assert sh.get('K1') == 506

sh = Spreadsheet()  # a formula may reference a cell that is set only later
sh.set('M1', '=N1 + 5')
sh.set('M2', '=M1 - 1')
assert (sh.get('N1'), sh.get('M2')) == (0, 4)
sh.set('N1', 3)
assert sh.get('M2') == 7

sh = Spreadsheet()  # diamond: recomputed exactly once per set()
calls, recompute = [], sh._recompute_one
sh._recompute_one = lambda cell: (calls.append(cell), recompute(cell))
sh.set('E5', 2)
sh.set('F5', '=E5 + 3')
sh.set('G5', '=E5 - 1')
sh.set('H5', '=F5 + G5')
calls.clear()
sh.set('E5', 40)
assert sorted(calls) == ['E5', 'F5', 'G5', 'H5'] and sh.get('H5') == 43 + 39

# ---- cross-validation against a naive evaluator written from the statement alone ----
# It shares no code with the solution: its own reference regex, its own cycle rule, eval for arithmetic.
CELL_PATTERN = re.compile(r'[A-Z]+[0-9]+')


def naive_values(raw):
    """raw: cell -> int or formula. Values of the cells that need no cycle; the rest of raw is missing."""
    values, progress = {}, True
    while progress:  # keep evaluating cells whose references are all known or never set
        progress = False
        for cell, v in raw.items():
            refs = [] if isinstance(v, int) else CELL_PATTERN.findall(v)
            if cell not in values and all(r in values or r not in raw for r in refs):
                expr = str(v) if isinstance(v, int) else CELL_PATTERN.sub(
                    lambda m: str(values.get(m.group(), 0)), v[1:])
                assert re.fullmatch(r'[0-9+\- ]+', expr)  # eval only ever sees digits, '+', '-', spaces
                values[cell] = eval(expr, {'__builtins__': {}}, {})
                progress = True
    return values


def random_value(rng, pool, readers):
    r = rng.random()
    if readers and r < 0.25:
        return f"={rng.choice(readers)} + 1"  # closes a cycle
    if r < 0.4:
        return rng.randint(-20, 20)
    text = rng.choice(pool)
    for _ in range(rng.randint(0, 2)):
        text += rng.choice([' + ', '-']) + rng.choice(pool + ['0', '7', '42'])
    return '=' + text


def cross_validate(seed, steps=300):
    rng = random.Random(seed)
    pool = [f"{c}{r}" for c in "ABC" for r in range(1, 5)]
    eager, lazy, eager_raw, lazy_raw = Spreadsheet(), LazySpreadsheet(), {}, {}
    rejected = lazy_cycles = 0
    for _ in range(steps):
        name = rng.choice(pool)
        readers = [c for c, v in eager_raw.items() if isinstance(v, str) and name in CELL_PATTERN.findall(v)]
        value = random_value(rng, pool, readers)
        lazy.set(name, value)  # Part 1 stores cycles too
        lazy_raw[name] = value
        trial = {**eager_raw, name: value}
        expected = naive_values(trial)
        if len(expected) < len(trial):  # the new value would close a cycle
            before = [eager.get(c) for c in pool]
            expect(CycleError, eager.set, name, value)
            assert [eager.get(c) for c in pool] == before
            rejected += 1
        else:
            eager.set(name, value)
            eager_raw = trial
            assert all(eager.get(c) == expected.get(c, 0) for c in pool)
        lazy_expected = naive_values(lazy_raw)
        for c in pool:
            if c in lazy_raw and c not in lazy_expected:
                expect(CycleError, lazy.get, c)
                lazy_cycles += 1
            else:
                assert lazy.get(c) == lazy_expected.get(c, 0)
    return rejected, lazy_cycles


results = [cross_validate(seed) for seed in range(20)]
assert all(r >= 20 and c >= 100 for r, c in results)  # both cycle paths exercised in every run


# ---- timing: ratios only, since absolute times depend on the machine ----
def best_per_call(fn, n, repeats=5):
    best = float('inf')
    for _ in range(repeats):  # the minimum over repeats shrugs off background load
        t0 = time.perf_counter()
        for _ in range(n):
            fn()
        best = min(best, (time.perf_counter() - t0) / n)
    return best


def chain_sheet(length, unrelated):
    sh = Spreadsheet()
    sh.set('C0', 0)
    for i in range(1, length):
        sh.set(f'C{i}', f'=C{i - 1} + 1')
    for i in range(unrelated):
        sh.set(f'Y{i}', i)
    return sh


small, big = chain_sheet(2, 0), chain_sheet(2, 20000)
get_small = best_per_call(lambda: small.get('C1'), 20000)
get_big = best_per_call(lambda: big.get('C1'), 20000)
assert get_big < 5 * get_small  # get() does not grow with the sheet

bare, crowded = chain_sheet(2000, 0), chain_sheet(2000, 20000)
set_bare = best_per_call(lambda: bare.set('C0', 1), 3)
set_crowded = best_per_call(lambda: crowded.set('C0', 1), 3)
assert set_crowded < 5 * set_bare  # set() does not grow with cells outside the affected set
assert crowded.get('C1999') == 1 + 1999

print(f"get: {get_small * 1e9:.0f} ns on 2 cells, {get_big * 1e9:.0f} ns on 20002; set through a 2000-cell "
      f"chain: {set_bare / 2000 * 1e6:.1f} us/cell, {set_crowded / 2000 * 1e6:.1f} us/cell with 20000 more")
print("all checks OK; (rejected sets, lazy CycleErrors) for the first seeds:", results[:3])
```

</details>

</details>
