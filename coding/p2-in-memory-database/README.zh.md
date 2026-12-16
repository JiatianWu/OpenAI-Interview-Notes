# 类 SQL 的内存数据库

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE | data-structure, oop-design, sql | 4 个部分 |
<!-- meta:end -->

## 题目

实现一个 `Database` 类，将表保存在内存中，所有查询均通过直接调用 Python 方法完成——本题不涉及任何 SQL 文本解析，参数直接传入方法即可。一张*表*（table）拥有一组固定且有序的列名，在调用 `create_table` 时一次性确定；之后插入该表的每一行都是一个 Python `dict`，键恰好与表列名完全一致，每个值为 `int`、`str` 或 `None`（`None` 表示“该行在此列无值”）。

参数校验与异常规则如下：

- 凡接收表名或列名的方法，只要表不存在或表中不存在该列，均抛出 `KeyError`（包括 `select` 的 `columns`、`where`、`order_by` 中出现的列名，即便表为空）。
- `create_table` 遇到同名表已存在时，同样抛出 `KeyError`。
- `insert` 按固定顺序校验 `row`：先检查 `row` 中每个键是否都属于该表的列（存在未知列则抛出 `KeyError`），再检查表的每一列是否都出现在 `row` 中（缺少列则抛出 `ValueError`）。因此，如果一行既缺列又包含未知列，抛出的是 `KeyError` 而非 `ValueError`。

<details>
<summary>English Original</summary>

Implement a `Database` class that keeps its tables in memory and answers every query through a
direct method call: there is no SQL text to parse anywhere in this problem, arguments are passed
straight to Python methods instead. A *table* has a fixed, ordered list of column names, chosen once
when it is created with `create_table`; every row inserted into it afterwards is a Python `dict` with
exactly those keys, and every value in a row is a Python `int`, a `str`, or `None` (meaning "this row
has no value in this column").

Every method below that takes a table name or a column name raises `KeyError` if that table, or that
column of that table, does not exist; this includes a column named in `select`'s `columns`, `where` or
`order_by`, even on an empty table. `create_table` also raises `KeyError` if a table with that name
already exists. `insert` checks its `row` argument in this order: first that every key of `row` is one
of the table's columns (`KeyError` if not), then that every column of the table is a key of `row`
(`ValueError` if not) — so a row that is both missing a column and carries an unknown one raises
`KeyError`, not `ValueError`.

</details>

### Part 1 —— 建表、插入、投影

- `create_table(table, columns)` 新建一张空表，列名与顺序均与 `columns` 一致。
- `insert(table, row)` 将 `row` 的一份副本追加到表中（后续修改调用方的 `row` 字典不影响已存数据）。
- `select(table, columns)` 按插入顺序返回表中的每一行（字典列表）。每行仅投影保留 `columns` 指定的列；若 `columns` 为 `None`，则按建表时的列顺序返回全部列。

```py
class Database:
    def create_table(self, table: str, columns: list[str]) -> None:
        """Creates an empty table with these columns, in this order."""

    def insert(self, table: str, row: dict[str, int | str | None]) -> None:
        """Appends a copy of row to table."""

    def select(self, table: str, columns: list[str] | None = None) -> list[dict[str, int | str | None]]:
        """Returns every row of table, projected to columns (all of the table's columns, in schema
        order, if columns is None), as a list of dicts, in the order the rows were inserted."""
```

例如：

```text
db = Database()
db.create_table("employees", ["id", "name", "dept", "salary"])
for row in [
    {"id": 101, "name": "Ana", "dept": "eng", "salary": 95000},
    {"id": 102, "name": "Bo", "dept": "sales", "salary": 71000},
    {"id": 103, "name": "Cy", "dept": "eng", "salary": 88000},
    {"id": 104, "name": "Dee", "dept": "ops", "salary": 60000},
    {"id": 105, "name": "Eli", "dept": "eng", "salary": 88000},
    {"id": 106, "name": "Fo", "dept": "sales", "salary": 71000},
    {"id": 107, "name": "Gia", "dept": "ops", "salary": None},
    {"id": 108, "name": "Hu", "dept": "ops", "salary": None},
]:
    db.insert("employees", row)

db.select("employees", ["id", "name"])
# [{"id": 101, "name": "Ana"}, {"id": 102, "name": "Bo"}, {"id": 103, "name": "Cy"}, {"id": 104, "name": "Dee"},
#  {"id": 105, "name": "Eli"}, {"id": 106, "name": "Fo"}, {"id": 107, "name": "Gia"}, {"id": 108, "name": "Hu"}]
```

<details>
<summary>English Original</summary>

For example:

```text
db = Database()
db.create_table("employees", ["id", "name", "dept", "salary"])
for row in [
    {"id": 101, "name": "Ana", "dept": "eng", "salary": 95000},
    {"id": 102, "name": "Bo", "dept": "sales", "salary": 71000},
    {"id": 103, "name": "Cy", "dept": "eng", "salary": 88000},
    {"id": 104, "name": "Dee", "dept": "ops", "salary": 60000},
    {"id": 105, "name": "Eli", "dept": "eng", "salary": 88000},
    {"id": 106, "name": "Fo", "dept": "sales", "salary": 71000},
    {"id": 107, "name": "Gia", "dept": "ops", "salary": None},
    {"id": 108, "name": "Hu", "dept": "ops", "salary": None},
]:
    db.insert("employees", row)

db.select("employees", ["id", "name"])
# [{"id": 101, "name": "Ana"}, {"id": 102, "name": "Bo"}, {"id": 103, "name": "Cy"}, {"id": 104, "name": "Dee"},
#  {"id": 105, "name": "Eli"}, {"id": 106, "name": "Fo"}, {"id": 107, "name": "Gia"}, {"id": 108, "name": "Hu"}]
```

</details>

### Part 2 —— 用 WHERE 过滤

`select` 新增 `where` 参数，接收由 `(column, operator, value)` 条件组成的列表，其中 `operator` 为 `"="`、`"!="`、`"<"`、`"<="`、`">"`、`">="` 之一。规则如下：

- 仅保留满足全部条件的行（各条件间为 AND 关系）；`where` 为 `None` 或 `[]` 时不进行过滤。
- 只要行中 `column` 对应的值为 `None`，或比较目标 `value` 为 `None`，该条件一律判定为假（对所有运算符成立，包括 `"="` 与 `"!="`）。因此，某列为 `None` 的行不会匹配该列上的任何条件，连 `("salary", "!=", 60000)` 也不匹配。
- 两边均非 `None` 时，同类型按 Python 规则比较；跨类型比较时，`int` 永不等于 `str`，且任意 `int` 均小于任意 `str`（因此对 `salary` 为 `int` 的每一行，`("salary", "<", "0")` 都成立）。

```py
def select(self, table: str, columns: list[str] | None = None,
           where: list[tuple[str, str, int | str | None]] | None = None) -> list[dict[str, int | str | None]]:
    """Same as Part 1, but keeps only the rows for which every (column, operator, value) condition
    of where holds; where=None (or []) means no filtering."""
```

接着 Part 1 的表：

```text
db.select("employees", ["name"], where=[("dept", "=", "eng"), ("salary", ">=", 90000)])
# [{"name": "Ana"}]

db.select("employees", ["name"], where=[("salary", "<", 70000)])
# [{"name": "Dee"}]：Gia 和 Hu 的 salary 是 None，"<" 对这两行永不匹配
```

<details>
<summary>English Original</summary>

`select` grows a `where` parameter: a list of `(column, operator, value)` conditions, all of which must
hold (combined with AND). `operator` is one of `"="`, `"!="`, `"<"`, `"<="`, `">"`, `">="`. A condition
is false whenever the row's value in `column`, or `value` itself, is `None` — this holds for every
operator, including `"="`, so a row with no value in a column never matches a condition on that
column, not even `("salary", "!=", 60000)`. When neither side is `None`, two values of the same type
compare as Python compares them, while an `int` never equals a `str` and every `int` is smaller than
every `str` (so `("salary", "<", "0")` holds for every row whose salary is an `int`).

Continuing the table of Part 1:

```text
db.select("employees", ["name"], where=[("dept", "=", "eng"), ("salary", ">=", 90000)])
# [{"name": "Ana"}]

db.select("employees", ["name"], where=[("salary", "<", 70000)])
# [{"name": "Dee"}]   -- Gia's and Hu's salary is None, so "<" never matches for them
```

</details>

### Part 3 —— 用 ORDER BY 排序

`select` 新增 `order_by` 参数，接收由 `(column, ascending)` 对组成的列表，优先级最高的列排在最前面。规则如下：

- `ascending` 为 `True` 表示升序，`False` 表示降序；`order_by` 为 `None` 或 `[]` 时保持原插入顺序。
- 在所有 `order_by` 列上均相等的行，保持它们原本的相对插入顺序（稳定排序）。
- 单列内部按 Part 2 的顺序比较，且 `None` 视为小于任意 `int` 与任意 `str`。结合该列的排序方向：升序时 `None` 排在最前，降序时 `None` 排在最后。

```py
def select(self, table, columns=None, where=None,
           order_by: list[tuple[str, bool]] | None = None) -> list[dict[str, int | str | None]]:
    """Same as Part 2, but sorts the returned rows by order_by; order_by=None (or []) keeps
    insertion order."""
```

先按单列排序：

```text
[r["name"] for r in db.select("employees", order_by=[("salary", True)])]
# ["Gia", "Hu", "Dee", "Bo", "Fo", "Cy", "Eli", "Ana"]：None 排在最前，升序
```

再按部门升序，同一部门内再按薪水降序：

```text
[r["name"] for r in db.select("employees", order_by=[("dept", True), ("salary", False)])]
# ["Ana", "Cy", "Eli", "Dee", "Gia", "Hu", "Bo", "Fo"]
# dept "eng"：95000、88000、88000（Cy 排在 Eli 前面：插入顺序）
# dept "ops"：60000，然后是 None、None（Gia 排在 Hu 前面；这一列降序，所以 None 排在最后）
# dept "sales"：71000、71000（Bo 排在 Fo 前面：插入顺序）
```

<details>
<summary>English Original</summary>

`select` grows an `order_by` parameter: a list of `(column, ascending)` pairs, the most significant
column first. `ascending` is `True` for ascending order on that column and `False` for descending order.
Rows that tie on every `order_by` column keep their relative insertion order. Within one
column, values are ordered as in Part 2 and `None` counts as smaller than every `int` and every `str`,
so combined with that column's direction, `None` values come first when it is ascending and last when
it is descending.

Sorting by a single column:

```text
[r["name"] for r in db.select("employees", order_by=[("salary", True)])]
# ["Gia", "Hu", "Dee", "Bo", "Fo", "Cy", "Eli", "Ana"]     -- None first, ascending
```

Sorting by department ascending, and within each department by salary descending:

```text
[r["name"] for r in db.select("employees", order_by=[("dept", True), ("salary", False)])]
# ["Ana", "Cy", "Eli", "Dee", "Gia", "Hu", "Bo", "Fo"]
# dept "eng": 95000, 88000, 88000 (Cy before Eli: insertion order)
# dept "ops": 60000, then None, None (Gia before Hu; None sorts last because the column is descending)
# dept "sales": 71000, 71000 (Bo before Fo: insertion order)
```

</details>

### Part 4 —— 索引

`create_index(table, column, kind)` 基于 `table` 中已有的数据在 `column` 上建立索引，且后续每次 `insert` 都必须同步更新该表的所有索引：

- `kind` 支持两种类型：`"hash"` 用于加速 `"="` 等值查询，`"sorted"` 用于加速 `"<"`、`"<="`、`">"`、`">="` 范围查询。
- 若该表的 `(column, kind)` 上已存在索引，`create_index` 将其重建。
- **行为等价与避免全表扫描**：无论是否存在可用索引，`select` 返回的行集合及顺序必须完全一致，改变的只是查询工作量——只要 `where` 中至少有一个条件能命中匹配索引，即使其余条件无索引可用，`select` 也不能扫描整张表。`"!="` 以及列上无匹配索引的条件始终逐行检查。

```py
def create_index(self, table: str, column: str, kind: str) -> None:
    """kind is "hash" or "sorted". Rebuilds the index if one already exists for this (column, kind)."""
```

```text
db.create_index("employees", "dept", "hash")
db.create_index("employees", "salary", "sorted")

db.select("employees", ["name"], where=[("dept", "=", "eng")])
# [{"name": "Ana"}, {"name": "Cy"}, {"name": "Eli"}]：和 create_index 之前返回的行相同
```

<details>
<summary>English Original</summary>

`create_index(table, column, kind)` builds an index on `column`, from the rows already in `table`;
every `insert` afterwards keeps every index of that table up to date. `kind` is `"hash"`, which serves
`"="` conditions, or `"sorted"`, which serves `"<"`, `"<="`, `">"` and `">="` conditions. `select`
returns the same rows, in the same order, whether or not a matching index exists — only how much work
it does can change: if at least one condition of `where` names an indexed column with a matching
operator, `select` must not scan every row of the table, even when the other conditions of the same
`where` are not backed by an index. `"!="`, and a condition on a column without a matching index, are always checked row by row.

```text
db.create_index("employees", "dept", "hash")
db.create_index("employees", "salary", "sorted")

db.select("employees", ["name"], where=[("dept", "=", "eng")])
# [{"name": "Ana"}, {"name": "Cy"}, {"name": "Eli"}]     -- same rows as before create_index
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得与面试官确认两点：第一，`where` 是结构化条件列表还是任意回调函数（callback）——这里采用前者，因为 Part 4 需要检查每个条件涉及的列与运算符；第二，缺失值（`None`）的处理规则，以及 `int` 与 `str` 跨类型比较的语义。

<details>
<summary>English Original</summary>

Worth confirming up front: whether `where` should be structured conditions (assumed here, since
Part 4 needs to inspect which column and operator a condition uses) or an arbitrary callback; and
how a missing value and an `int` compared with a `str` should behave.

</details>

### Part 1

`create_table` 记录表结构（schema）并初始化空行列表；`insert` 按题面规定的先后顺序依据 schema 校验 `row`，再存入其浅拷贝副本；`select` 对每行执行一次字典推导完成列投影。辅助函数 `_check_names` 在这里写一次，后续 `where`、`order_by` 和 `create_index` 均直接复用。

```py
from typing import Any


class Database:
    def __init__(self) -> None:
        self._schemas: dict[str, list[str]] = {}  # table -> column names, in schema order
        self._rows: dict[str, list[dict[str, Any]]] = {}  # table -> rows, in insertion order

    def create_table(self, table: str, columns: list[str]) -> None:
        """Creates an empty table with these columns, in this order."""
        if table in self._schemas:
            raise KeyError(f"table already exists: {table!r}")
        self._schemas[table] = list(columns)  # we copy the column list
        self._rows[table] = []

    def _schema(self, table: str) -> list[str]:
        """Returns the column list of table, or raises KeyError if table does not exist."""
        if table not in self._schemas:
            raise KeyError(f"no such table: {table!r}")
        return self._schemas[table]

    def insert(self, table: str, row: dict[str, int | str | None]) -> None:
        """Appends a copy of row to table."""
        schema = self._schema(table)
        # warning: unknown columns are checked first, so a row with both problems raises KeyError
        extra = set(row) - set(schema)
        if extra:
            raise KeyError(f"no such column(s) in {table!r}: {sorted(extra)}")
        missing = set(schema) - set(row)
        if missing:
            raise ValueError(f"row is missing column(s) for {table!r}: {sorted(missing)}")
        self._rows[table].append(dict(row))  # warning: a copy, so mutating the caller's dict is safe

    def select(self, table: str, columns: list[str] | None = None) -> list[dict[str, int | str | None]]:
        """Returns every row of table, projected to columns (all of the table's columns, in schema
        order, if columns is None), as a list of dicts, in the order the rows were inserted."""
        schema = self._schema(table)
        columns = list(columns) if columns is not None else list(schema)
        _check_names(schema, table, columns)
        return [{col: row[col] for col in columns} for row in self._rows[table]]


def _check_names(schema: list[str], table: str, names: list[str]) -> None:
    """Raises KeyError if any column in names is not in schema."""
    for col in names:
        if col not in schema:
            raise KeyError(f"no such column in {table!r}: {col!r}")
```

<details>
<summary>English Original</summary>

`create_table` records the schema and an empty row list; `insert` checks `row` against it in the
stated order and stores a copy; `select` is one dict comprehension per row. `_check_names` is written
once here and reused later for `where`, `order_by` and `create_index`.

</details>

### Part 2-3

**统一的值序**：直接在 `Database.select` 中就地演进，新增 `where` 与 `order_by` 参数。`_sort_key` 把一个值映射成编码题目完整序关系的元组：`None` 映射为 `(0,)`，`int` 映射为 `(1, False, value)`，`str` 映射为 `(1, True, value)`。元组逐个元素比较，所以 `None` 最小，其次是所有 `int`，最后是所有 `str`。只有类型相同的两个值才会真正互相比较：`int` 与 `str` 的键在 `isinstance` 标志位上就已分出大小，因此不会抛出 `TypeError`。

**`_matches`** 在任一侧为 `None` 时返回 `False`，对每个运算符都如此，`"!="` 也不例外。否则它对两个键应用运算符，于是 `5 = "5"` 为假，`5 != "5"` 为真，`5 < "5"` 也为真。

**多列排序**：多列排序通过 $o$ 轮稳定排序实现，每个 `order_by` 列一轮，从**最不重要**的列到**最重要**的列依次进行。每一轮按本轮的列给行排序，又因为 `sorted` 是稳定的，在本列上取值相同的行保持前几轮排出的顺序。所以最后一轮之后，行先按最重要的列排序，相同时按次重要的列，依此类推；在所有排序列上都相同的行保持插入顺序。降序列用 `reverse=True` 而不是取负的键，因为 `str` 没有 `-x`；`reverse=True` 仍保持排序稳定，相同的行不会被倒过来。题目的 `order_by=[("dept", True), ("salary", False)]` 分两轮完成：

```text
初始                 Ana  Bo   Cy   Dee  Eli  Fo   Gia  Hu    插入顺序
salary 降序          Ana  Cy   Eli  Bo   Fo   Dee  Gia  Hu    95000、88000、88000、71000、71000、60000、None、None
dept 升序            Ana  Cy   Eli  Dee  Gia  Hu   Bo   Fo    eng、eng、eng、ops、ops、ops、sales、sales
```

**先过滤，再排序，最后投影**：`select` 先过滤、再排序、最后做列投影，因为 `where` 和 `order_by` 可能用到 `columns` 里没有的列。

```py
import operator

OPERATORS = {
    "=": operator.eq, "!=": operator.ne,
    "<": operator.lt, "<=": operator.le, ">": operator.gt, ">=": operator.ge,
}


def _sort_key(value: int | str | None) -> tuple:
    """Returns a comparable tuple ordering None < every int < every str."""
    # we encode the whole order in a tuple: None first, then every int, then every str
    return (0,) if value is None else (1, isinstance(value, str), value)  # warning: never compares int with str


def _matches(actual: int | str | None, op: str, target: int | str | None) -> bool:
    """Evaluates actual op target under the total value order; False whenever either side is None."""
    if actual is None or target is None:  # warning: None fails every operator, "!=" included
        return False
    return OPERATORS[op](_sort_key(actual), _sort_key(target))


class Database:
    # __init__, create_table, _schema, insert unchanged from Part 1

    def select(self, table: str, columns: list[str] | None = None,
               where: list[tuple[str, str, int | str | None]] | None = None,
               order_by: list[tuple[str, bool]] | None = None) -> list[dict[str, int | str | None]]:
        """Same as Part 2, but sorts the returned rows by order_by; order_by=None (or []) keeps
        insertion order."""
        schema = self._schema(table)
        columns = list(columns) if columns is not None else list(schema)
        where, order_by = list(where or []), list(order_by or [])
        _check_names(schema, table, columns + [col for col, _, _ in where] + [col for col, _ in order_by])
        for _, op, _ in where:  # warning: validated up front, even for an empty table
            if op not in OPERATORS:
                raise ValueError(f"unknown operator: {op!r}")

        # first filter
        rows = [row for row in self._rows[table]
                if all(_matches(row[col], op, value) for col, op, value in where)]
        # then one stable sort per column, from the least significant column to the most significant one
        for col, ascending in reversed(order_by):
            # warning: reverse=, not a negated key, since a str has no -x
            rows = sorted(rows, key=lambda row: _sort_key(row[col]), reverse=not ascending)
        return [{col: row[col] for col in columns} for row in rows]  # warning: project after filter and sort
```

不使用索引时，包含 $w$ 个条件的过滤耗时 $O(n \cdot w)$；对存活的 $m$ 行执行 $o$ 轮排序共耗时 $O(m \log m \cdot o)$，总体时间复杂度为 $O(n \cdot w + m \log m \cdot o)$。

<details>
<summary>English Original</summary>

**One order for all values.** We evolve `Database.select` in place to accept `where` and `order_by`. `_sort_key`
maps a value to a tuple that encodes the statement's whole order: `(0,)` for `None`, `(1, False, value)` for an
`int` and `(1, True, value)` for a `str`. Tuples compare element by element, so `None` comes first, then every
`int`, then every `str`. Two values are compared themselves only when they have the same type: the keys of an `int`
and a `str` already differ at the `isinstance` flag, so nothing raises `TypeError`.

**`_matches`** answers `False` when either side is `None`, for every operator, `"!="` included. Otherwise it
applies the operator to the two keys, which makes `5 = "5"` false, `5 != "5"` true and `5 < "5"` true.

**Several sort columns.** Sorting by several columns is $o$ stable sorts, one per `order_by` column, run from the
**least** significant column to the **most** significant one. Each pass orders the rows by its own column, and
because `sorted` is stable, rows that tie on that column keep the order the earlier passes gave them. After the
last pass the rows are therefore ordered by the most significant column, ties by the next one, and so on, and rows
that tie on every column keep insertion order. A descending column uses `reverse=True` rather than a negated key,
since a `str` has no `-x`; `reverse=True` keeps the sort stable, so tied rows are not reversed. The statement's
`order_by=[("dept", True), ("salary", False)]` runs two passes:

```text
start                Ana  Bo   Cy   Dee  Eli  Fo   Gia  Hu    insertion order
salary, descending   Ana  Cy   Eli  Bo   Fo   Dee  Gia  Hu    95000, 88000, 88000, 71000, 71000, 60000, None, None
dept, ascending      Ana  Cy   Eli  Dee  Gia  Hu   Bo   Fo    eng, eng, eng, ops, ops, ops, sales, sales
```

**Filter, sort, project.** `select` filters first, sorts second and projects last, because `where` and `order_by`
may name columns that `columns` leaves out.

Without an index, filtering is $O(n \cdot w)$ for $w$ conditions, and each of the $o$ sorting passes is
$O(m \log m)$ on the $m$ surviving rows: $O(n \cdot w + m \log m \cdot o)$ altogether.

</details>

### Part 4

**两种索引**：在 `__init__` 中新增 `self._indexes`，为每张表保存一个从 `(column, kind)` 到索引的字典，由 `create_table` 初始化。`"hash"` 索引是一个 `dict`，把每个值映射到取该值的行的位置列表，按插入顺序排列。`"sorted"` 索引是由 `(_sort_key(value), position)` 二元组组成的列表，用 `bisect.insort` 保持有序（Python 标准库没有平衡树）；`insort` 要移动其后的所有元素，所以单次插入是 $O(n)$。存入键而不是原值，使同一个索引能同时存放 `int` 和 `str`；`None` 永远不满足范围比较，所以不进入索引。`create_index` 用表中已有的行构建索引，`insert` 则通过 `_add_to_index` 把每个新行加入该表的每个索引。例子中的表：

```text
("dept", "hash")      {"eng": [0, 2, 4], "sales": [1, 5], "ops": [3, 6, 7]}
("salary", "sorted")  [((1, False, 60000), 3), ((1, False, 71000), 1), ((1, False, 71000), 5),
                       ((1, False, 88000), 2), ((1, False, 88000), 4), ((1, False, 95000), 0)]
```

**`_filtered_rows`**：`select` 现在调用它来过滤，分四步：

1. 若任一条件与 `None` 比较，立即返回 `[]`：这个条件对每一行都为假。`"hash"` 索引会把值为 `None` 的行登记在键 `None` 下，没有这一步就会把它们返回。
2. 否则找出 `where` 中第一个能走索引的条件：列上有 `"hash"` 索引的 `"="`，或列上有 `"sorted"` 索引的范围运算符。没有这样的条件时，每一行都是候选，与 Part 2-3 相同。
3. 从这个条件的索引中读出满足它的行的位置，这些行就是候选行。
4. 留下同时满足其余所有条件的候选行。

答案中的每一行都满足走索引的那个条件，所以必定在候选行之中；在候选行上检查其余条件，得到的正是全表扫描会得到的行。

**取切口的哪一侧**：对范围条件，`cut` 是 `_sort_key(value)` 在有序索引的键中所处的位置。用 `bisect_left` 时，`cut` 之前的条目键更小，其余条目的键不小于它；用 `bisect_right` 时，`cut` 之前的条目键不大于它，其余条目的键更大。所以匹配的条目是：

- `"<"`：`bisect_left` 切口之前的条目；
- `"<="`：`bisect_right` 切口之前的条目；
- `">"`：从 `bisect_right` 切口开始的条目；
- `">="`：从 `bisect_left` 切口开始的条目。

索引的切片按值排列，所以要把其中的位置重新排回插入顺序，`select` 对 `order_by` 区分不开的行正是按插入顺序返回的。例子中：

```text
where=[("dept", "=", "eng"), ("salary", ">=", 90000)]
    dept 上的哈希索引：位置 0、2、4（Ana、Cy、Eli）；再检查 salary >= 90000，只留下 Ana
where=[("salary", "<=", 71000)]
    bisect_right：cut = 3，它之前的条目位于位置 3、1、5，排序后为 1、3、5（Bo、Dee、Fo）
where=[("salary", ">=", 88000)]
    bisect_left：cut = 3，从它开始的条目位于位置 2、4、0，排序后为 0、2、4（Ana、Cy、Eli）
```

下面是合并 Part 1–4 的完整可运行 `Database` 实现。

```python
import bisect
import operator
from typing import Any

OPERATORS = {
    "=": operator.eq, "!=": operator.ne,
    "<": operator.lt, "<=": operator.le, ">": operator.gt, ">=": operator.ge,
}
RANGE_OPS = ("<", "<=", ">", ">=")


def _check_names(schema: list[str], table: str, names: list[str]) -> None:
    """Raises KeyError if any column in names is not in schema."""
    for col in names:
        if col not in schema:
            raise KeyError(f"no such column in {table!r}: {col!r}")


def _sort_key(value: int | str | None) -> tuple:
    """Returns a comparable tuple ordering None < every int < every str."""
    # we encode the whole order in a tuple: None first, then every int, then every str
    return (0,) if value is None else (1, isinstance(value, str), value)  # warning: never compares int with str


def _matches(actual: int | str | None, op: str, target: int | str | None) -> bool:
    """Evaluates actual op target under the total value order; False whenever either side is None."""
    if actual is None or target is None:  # warning: None fails every operator, "!=" included
        return False
    return OPERATORS[op](_sort_key(actual), _sort_key(target))


def _add_to_index(index: dict | list, kind: str, value: int | str | None, pos: int) -> None:
    """Inserts row position pos for value into a hash or sorted index (skipping None for sorted)."""
    if kind == "hash":
        index.setdefault(value, []).append(pos)  # value -> row positions, in insertion order
    elif value is not None:  # warning: a sorted index never holds None
        bisect.insort(index, (_sort_key(value), pos))  # warning: O(n) per insert, it shifts every later entry


class Database:
    def __init__(self) -> None:
        self._schemas: dict[str, list[str]] = {}  # table -> column names, in schema order
        self._rows: dict[str, list[dict[str, Any]]] = {}  # table -> rows, in insertion order
        self._indexes: dict[str, dict[tuple[str, str], dict | list]] = {}  # table -> (col, kind) -> index

    def create_table(self, table: str, columns: list[str]) -> None:
        """Creates an empty table with these columns, in this order."""
        if table in self._schemas:
            raise KeyError(f"table already exists: {table!r}")
        self._schemas[table] = list(columns)  # we copy the column list
        self._rows[table] = []
        self._indexes[table] = {}

    def _schema(self, table: str) -> list[str]:
        """Returns the column list of table, or raises KeyError if table does not exist."""
        if table not in self._schemas:
            raise KeyError(f"no such table: {table!r}")
        return self._schemas[table]

    def insert(self, table: str, row: dict[str, int | str | None]) -> None:
        """Appends a copy of row to table."""
        schema = self._schema(table)
        # warning: unknown columns are checked first, so a row with both problems raises KeyError
        extra = set(row) - set(schema)
        if extra:
            raise KeyError(f"no such column(s) in {table!r}: {sorted(extra)}")
        missing = set(schema) - set(row)
        if missing:
            raise ValueError(f"row is missing column(s) for {table!r}: {sorted(missing)}")
        stored = dict(row)  # warning: a copy, so mutating the caller's dict is safe
        pos = len(self._rows[table])
        self._rows[table].append(stored)
        for (col, kind), index in self._indexes[table].items():
            _add_to_index(index, kind, stored[col], pos)

    def create_index(self, table: str, column: str, kind: str) -> None:
        """kind is "hash" or "sorted". Rebuilds the index if one already exists for this (column, kind)."""
        schema = self._schema(table)
        _check_names(schema, table, [column])
        if kind not in ("hash", "sorted"):
            raise ValueError(f"unknown index kind: {kind!r}")
        index: dict | list = {} if kind == "hash" else []
        for pos, row in enumerate(self._rows[table]):
            _add_to_index(index, kind, row[column], pos)
        self._indexes[table][(column, kind)] = index

    def _filtered_rows(self, table: str, where: list[tuple[str, str, Any]]) -> list[dict[str, Any]]:
        """Returns the rows of table satisfying all where conditions, in insertion order,
        narrowing candidates with the first matching index when one exists."""
        # 1) None fails every operator (even "!="), and hash indexes store None keys, so short-circuit first
        if any(value is None for _, _, value in where):
            return []
        indexes = self._indexes[table]
        # 2) Fallback if no condition can use an index: scan all rows against all where conditions
        candidates, remaining = self._rows[table], where
        for i, (col, op, value) in enumerate(where):
            if op == "=" and (col, "hash") in indexes:
                # Hash index already stores row positions in insertion order
                positions = indexes[(col, "hash")].get(value, [])
            elif op in RANGE_OPS and (col, "sorted") in indexes:
                entries = indexes[(col, "sorted")]  # sorted list of (_sort_key(val), pos); None is excluded
                # Place the cut after equal keys for "<=" (keep them left) and ">" (skip them right),
                # and before equal keys for "<" (skip them left) and ">=" (keep them right)
                search = bisect.bisect_right if op in ("<=", ">") else bisect.bisect_left
                cut = search(entries, _sort_key(value), key=lambda entry: entry[0])
                lo, hi = (0, cut) if op in ("<", "<=") else (cut, len(entries))
                # warning: entries[lo:hi] is ordered by column value, not insertion order; sort pos to restore it
                positions = sorted(pos for _, pos in entries[lo:hi])
            else:
                continue
            # Index already satisfied condition i: narrow candidates and drop condition i from remaining checks
            candidates = [self._rows[table][pos] for pos in positions]
            remaining = where[:i] + where[i + 1:]
            break
        # 3) Check every condition not yet satisfied by the index on the candidate rows
        return [row for row in candidates
                if all(_matches(row[col], op, value) for col, op, value in remaining)]

    def select(self, table: str, columns: list[str] | None = None,
               where: list[tuple[str, str, int | str | None]] | None = None,
               order_by: list[tuple[str, bool]] | None = None) -> list[dict[str, int | str | None]]:
        """Returns every matching row of table, sorted by order_by and projected to columns (all
        columns in schema order if columns is None)."""
        schema = self._schema(table)
        columns = list(columns) if columns is not None else list(schema)
        where, order_by = list(where or []), list(order_by or [])
        _check_names(schema, table, columns + [col for col, _, _ in where] + [col for col, _ in order_by])
        for _, op, _ in where:  # warning: validated up front, even for an empty table
            if op not in OPERATORS:
                raise ValueError(f"unknown operator: {op!r}")

        # first filter
        rows = self._filtered_rows(table, where)
        # then one stable sort per column, from the least significant column to the most significant one
        for col, ascending in reversed(order_by):
            # warning: reverse=, not a negated key, since a str has no -x
            rows = sorted(rows, key=lambda row: _sort_key(row[col]), reverse=not ascending)
        return [{col: row[col] for col in columns} for row in rows]  # warning: project after filter and sort
```

用 `"hash"` 索引处理 `"="` 条件，平均代价为 $O(1) + O(k)$（$`k`$ 为匹配行数），而非全表扫描的 $O(n)$；用 `"sorted"` 索引处理范围查询，代价为 $O(\log n) + O(k \log k)$（二分定位加恢复插入顺序）。在 20,000 行的表上实测：带哈希索引的等值查询比全表扫描快三个数量级以上；匹配 100 行的范围查询走有序索引快约两个数量级；同时维护两个索引时，`insert` 比无索引表慢一个数量级左右。

<details>
<summary>English Original</summary>

**Two kinds of index.** We add `self._indexes` to `__init__`, for each table a dict from `(column, kind)` to the
index, initialized in `create_table`. A `"hash"` index is a `dict` from a value to the positions of the rows with
that value, in insertion order. A `"sorted"` index is a list of `(_sort_key(value), position)` pairs kept sorted by
`bisect.insort` (the standard library has no balanced tree), which shifts every later element and so costs $O(n)$
per insert. Storing the key instead of the raw value lets one index hold `int`s and `str`s side by side, and `None`
is left out, since it never satisfies a range operator. `create_index` builds an index from the rows already in the
table, and `insert` adds every new row to each index of its table through `_add_to_index`. On the example table:

```text
("dept", "hash")      {"eng": [0, 2, 4], "sales": [1, 5], "ops": [3, 6, 7]}
("salary", "sorted")  [((1, False, 60000), 3), ((1, False, 71000), 1), ((1, False, 71000), 5),
                       ((1, False, 88000), 2), ((1, False, 88000), 4), ((1, False, 95000), 0)]
```

**`_filtered_rows`**, which `select` now calls to filter, works in four steps:

1. If any condition compares against `None`, return `[]` at once: that condition is false on every row. A
   `"hash"` index files the rows whose value is `None` under `None`, and would otherwise return them.
2. Otherwise find the first condition in `where` that an index can serve: an `"="` on a column with a `"hash"`
   index, or a range operator on a column with a `"sorted"` one. Without such a condition, every row is a
   candidate, as in Part 2-3.
3. Read the positions of the rows that satisfy that condition from its index; these rows are the candidates.
4. Keep the candidates that satisfy all the other conditions.

Every row of the answer satisfies the indexed condition, so it is among the candidates, and checking the other
conditions on them gives exactly the rows a full scan would.

**Which side of the cut.** For a range, `cut` is where `_sort_key(value)` falls among the keys of the sorted index.
After `bisect_left`, the entries before `cut` have smaller keys and the rest have keys at least as large; after
`bisect_right`, the entries before `cut` have keys at most as large and the rest larger keys. So the matching
entries are:

- for `"<"`, those before the `bisect_left` cut;
- for `"<="`, those before the `bisect_right` cut;
- for `">"`, those from the `bisect_right` cut on;
- for `">="`, those from the `bisect_left` cut on.

A slice of the index is ordered by value, so its positions are sorted back into insertion order, the order in which
`select` returns rows that `order_by` does not separate. On the example:

```text
where=[("dept", "=", "eng"), ("salary", ">=", 90000)]
    hash index on dept: positions 0, 2, 4 (Ana, Cy, Eli); salary >= 90000 then keeps Ana
where=[("salary", "<=", 71000)]
    bisect_right: cut = 3, entries before it at positions 3, 1, 5, sorted 1, 3, 5 (Bo, Dee, Fo)
where=[("salary", ">=", 88000)]
    bisect_left: cut = 3, entries from it on at positions 2, 4, 0, sorted 0, 2, 4 (Ana, Cy, Eli)
```

Below is the complete, runnable `Database` combining Parts 1–4.

A `"="` served by a `"hash"` index costs $O(1)$ average plus $O(k)$ for the $k$ matches, instead of
$O(n)$; a range served by a `"sorted"` index costs $O(\log n)$ plus $O(k \log k)$ to gather and re-sort
the matches. On a table of 20,000 rows, an indexed equality lookup measured more than three orders of
magnitude faster than a full scan, and an indexed range lookup that matches 100 rows about two orders
of magnitude faster; an `insert` into the table with both indexes measured roughly an order of magnitude
slower than into the table without them.

</details>

### 追问

- **支持 OR 与括号**：当前 `where` 仅支持 AND 扁平列表；若要支持 OR 与括号嵌套，需改用表达式树（expression tree）。顶层 AND 的任一子条件依然可以走索引；OR 则只有在每个分支都能命中索引时才能利用索引，做法是对各分支返回的行号集合取并集。
- **基于选择性的查询规划**：真实的查询规划器（query planner）会估算每个条件过滤后保留的行数比例，即*选择性*（selectivity），优先选用过滤力度最大的索引；而 `_filtered_rows` 只是简单取 `where` 中找到的第一个可走索引的条件。

<details>
<summary>English Original</summary>

- `where` only combines conditions with AND; OR and parentheses need an expression tree instead of a
  flat list. An index can still serve any top-level AND term, and an OR only when every branch can be
  served, by taking the union of the positions.
- A real query planner estimates how many rows each condition would keep (its *selectivity*) and picks
  the index that removes the most rows first; `_filtered_rows` instead always takes the first indexable
  condition it finds in `where`.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
def expect(exc, fn, *args):
    try:
        fn(*args)
    except exc:
        return
    raise AssertionError(f"expected {exc.__name__} from {fn.__name__}{args!r}")


ROWS = [
    {"id": 101, "name": "Ana", "dept": "eng", "salary": 95000},
    {"id": 102, "name": "Bo", "dept": "sales", "salary": 71000},
    {"id": 103, "name": "Cy", "dept": "eng", "salary": 88000},
    {"id": 104, "name": "Dee", "dept": "ops", "salary": 60000},
    {"id": 105, "name": "Eli", "dept": "eng", "salary": 88000},
    {"id": 106, "name": "Fo", "dept": "sales", "salary": 71000},
    {"id": 107, "name": "Gia", "dept": "ops", "salary": None},
    {"id": 108, "name": "Hu", "dept": "ops", "salary": None},
]


def fresh():
    db = Database()
    db.create_table("employees", ["id", "name", "dept", "salary"])
    for row in ROWS:
        db.insert("employees", row)
    return db


def names(db, **query):
    return [r["name"] for r in db.select("employees", **query)]


# ---- Part 1: the statement's example, plus the insert/select error paths ----
db = fresh()
assert db.select("employees", ["id", "name"]) == [{"id": r["id"], "name": r["name"]} for r in ROWS]
assert db.select("employees") == ROWS
expect(KeyError, db.select, "nope")
expect(KeyError, db.select, "employees", ["nope"])
expect(KeyError, db.create_table, "employees", ["x"])
expect(KeyError, db.insert, "employees", {"id": 1, "name": "X", "dept": "eng", "salary": 1, "extra": "n"})
expect(ValueError, db.insert, "employees", {"id": 1, "name": "X"})
t2 = Database()
t2.create_table("t", ["a", "b"])
expect(KeyError, t2.insert, "nope", {})
expect(KeyError, t2.insert, "t", {"a": 1, "c": 2})   # missing "b" AND has "c": KeyError wins
row = {"a": 1, "b": 2}
t2.insert("t", row)
row["a"] = 99                                        # the stored copy must not change
assert t2.select("t") == [{"a": 1, "b": 2}]

# ---- Part 2 ----
assert names(db, where=[("dept", "=", "eng"), ("salary", ">=", 90000)]) == ["Ana"]
assert names(db, where=[("salary", "<", 70000)]) == ["Dee"]
assert names(db, where=[("salary", "=", None)]) == [] == names(db, where=[("salary", "!=", None)])
assert names(db, where=[("salary", "!=", 60000)]) == ["Ana", "Bo", "Cy", "Eli", "Fo"]
assert names(db, where=[("salary", "<", "0")]) == ["Ana", "Bo", "Cy", "Dee", "Eli", "Fo"]   # int < str
assert names(db, where=[("salary", ">", "0")]) == [] and len(names(db, where=[("id", "!=", "101")])) == 8
expect(ValueError, db.select, "employees", ["name"], [("salary", "~=", 1)])
expect(KeyError, db.select, "employees", None, [("nope", "=", 1)])
expect(KeyError, db.select, "employees", None, None, [("nope", True)])

# ---- Part 3 ----
assert names(db, order_by=[("salary", True)]) == ["Gia", "Hu", "Dee", "Bo", "Fo", "Cy", "Eli", "Ana"]
assert names(db, order_by=[("salary", False)]) == ["Ana", "Cy", "Eli", "Bo", "Fo", "Dee", "Gia", "Hu"]
assert names(db, order_by=[("dept", True), ("salary", False)]) == \
    ["Ana", "Cy", "Eli", "Dee", "Gia", "Hu", "Bo", "Fo"]

# ---- Part 4: index built after some rows, kept current by later inserts, never a full scan ----
db.create_index("employees", "dept", "hash")
db.create_index("employees", "salary", "sorted")
db.insert("employees", {"id": 109, "name": "Ivy", "dept": "eng", "salary": "n/a"})
assert names(db, where=[("dept", "=", "eng")]) == ["Ana", "Cy", "Eli", "Ivy"]
assert names(db, where=[("salary", ">=", 88000)]) == ["Ana", "Cy", "Eli", "Ivy"]   # "n/a" > every int
assert names(db, where=[("salary", "<", "a")]) == ["Ana", "Bo", "Cy", "Dee", "Eli", "Fo"]
expect(KeyError, db.create_index, "employees", "nope", "hash")
expect(ValueError, db.create_index, "employees", "dept", "btree")


class NoScan(list):                 # fails the check if anything iterates over every row
    def __iter__(self):
        raise AssertionError("full scan")


db._rows["employees"] = NoScan(db._rows["employees"])
assert names(db, where=[("name", "!=", "Cy"), ("salary", ">", 80000)]) == ["Ana", "Eli", "Ivy"]
assert names(db, where=[("salary", "!=", 1), ("dept", "=", "ops")]) == ["Dee"]
assert names(db, where=[("id", "=", None)]) == []
print("Part 1-4 checks OK")
```

```python
# ---- independent cross-validation against sqlite3's in-memory engine ----
# to_sql() is written from the problem statement alone and shares no code with the solution. The
# columns are declared without a type, so SQLite applies no type affinity and follows the statement's
# rules: NULL fails every comparison and is the smallest value in ORDER BY, and an INTEGER never equals
# a TEXT and sorts before every TEXT. (A column declared INTEGER would convert '5' to 5 when comparing,
# so v = '5' would match there.)
import random
import sqlite3

OPS = ["=", "!=", "<", "<=", ">", ">="]


def random_value(rng, typ):
    if rng.random() < 0.2:
        return None
    if typ == "mixed":
        typ = rng.choice(["int", "str"])
    return rng.randint(-3, 3) if typ == "int" else rng.choice("abc")


def to_sql(where, order_by, columns):
    sql = f"SELECT {', '.join(columns)} FROM t"
    if where:
        sql += " WHERE " + " AND ".join(f"{col} {op} ?" for col, op, _ in where)
    keys = [f"{col} {'ASC' if asc else 'DESC'}" for col, asc in order_by] + ["rowid"]  # warning: rowid ==
    return sql + " ORDER BY " + ", ".join(keys), [value for _, _, value in where]      # insertion order


def run_trial(seed, nrows=24, nqueries=15):
    rng = random.Random(seed)
    cols = ["c0", "c1", "c2"]
    types = {c: rng.choice(["int", "str", "mixed"]) for c in cols}
    rows = [{c: random_value(rng, types[c]) for c in cols} for _ in range(nrows)]
    con = sqlite3.connect(":memory:")
    con.execute("CREATE TABLE t (c0, c1, c2)")          # warning: no declared types, so no affinity
    con.executemany("INSERT INTO t VALUES (?, ?, ?)", [[r[c] for c in cols] for r in rows])

    db = Database()
    db.create_table("t", cols)
    split = rng.randint(0, nrows)                          # rows after split arrive after create_index
    for row in rows[:split]:
        db.insert("t", row)
    indexes = {(c, kind) for c in cols for kind in ("hash", "sorted") if rng.random() < 0.4}
    for col, kind in indexes:
        db.create_index("t", col, kind)
    for row in rows[split:]:
        db.insert("t", row)
    kinds = {c: {type(r[c]) for r in rows if r[c] is not None} for c in cols}

    ties = hits = cross = 0
    for _ in range(nqueries):
        where = []
        for _ in range(rng.randint(0, 3)):
            col = rng.choice(cols)
            value = rng.choice(rows)[col] if rng.random() < 0.5 else random_value(rng, "mixed")
            where.append((col, rng.choice(OPS), value))
        order_by = [(c, rng.random() < 0.5) for c in rng.sample(cols, rng.randint(0, 3))]
        columns = rng.sample(cols, rng.randint(1, 3))

        sql, params = to_sql(where, order_by, columns)
        expected = [dict(zip(columns, r)) for r in con.execute(sql, params)]
        got = db.select("t", columns, where=where, order_by=order_by)
        assert got == expected, (sql, params, got, expected)

        full = db.select("t", where=where, order_by=order_by)
        keys = [tuple(r[c] for c, _ in order_by) for r in full]
        ties += bool(order_by) and any(a == b for a, b in zip(keys, keys[1:]))
        hits += any(v is not None and ((c, "hash") in indexes and op == "="
                                       or (c, "sorted") in indexes and op in OPS[2:]) for c, op, v in where)
        cross += any(v is not None and kinds[c] - {type(v)} for c, _, v in where)
    return nqueries, ties, hits, cross


totals = [0, 0, 0, 0]
for seed in range(300):
    totals = [t + x for t, x in zip(totals, run_trial(seed))]
n, ties, hits, cross = totals
assert ties > 1000 and hits > 1000 and cross > 1500   # tie-breaks, index paths, int-vs-str comparisons
print(f"cross-validated {n} queries against sqlite3: {ties} had an ORDER BY tie, {hits} could use "
      f"an index, {cross} compared an int with a str; all matched")
```

```python
# ---- timing: index vs full scan, and the cost the indexes add to insert ----
import timeit

N = 20_000


def build(indexed):
    big = Database()
    big.create_table("t", ["k", "v"])
    for i in range(N):
        big.insert("t", {"k": i, "v": i % 1000})
    if indexed:
        big.create_index("t", "k", "hash")
        big.create_index("t", "v", "sorted")
    return big


def per_call(fn, number):
    return min(timeit.repeat(fn, number=number, repeat=5)) / number


plain, indexed = build(indexed=False), build(indexed=True)
t_scan = per_call(lambda: plain.select("t", ["k"], where=[("k", "=", N // 2)]), 5)
t_hash = per_call(lambda: indexed.select("t", ["k"], where=[("k", "=", N // 2)]), 200)
t_range_scan = per_call(lambda: plain.select("t", ["k"], where=[("v", "<", 5)]), 5)   # 100 rows match
t_range_idx = per_call(lambda: indexed.select("t", ["k"], where=[("v", "<", 5)]), 50)
t_ins_plain = per_call(lambda: plain.insert("t", {"k": -1, "v": 1}), 200)
t_ins_indexed = per_call(lambda: indexed.insert("t", {"k": -1, "v": 1}), 200)
# warning: bounds far below the measured ratios, so a slow or busy machine does not fail them
assert t_scan > 10 * t_hash and t_range_scan > 5 * t_range_idx and t_ins_indexed > t_ins_plain
print(f"n={N}: '=' {t_scan / t_hash:.0f}x faster with a hash index, range "
      f"{t_range_scan / t_range_idx:.0f}x faster with a sorted index; insert "
      f"{t_ins_indexed / t_ins_plain:.1f}x slower with both indexes")
```

</details>

</details>
