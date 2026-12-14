# 类 SQL 的内存数据库

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | data-structure, oop-design, sql | 4 个部分 |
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

直接在 `Database.select` 中就地演进，新增 `where` 与 `order_by` 参数。`_sort_key` 将任意值映射为编码完整序关系的元组：`None` 最小，其次是所有 `int`，最后是所有 `str`。元组中的 `isinstance` 标志位先将 `int` 与 `str` 区分开，因此底层不会直接比较 `int` 和 `str`，避免了 `TypeError`。`_matches` 在任一侧为 `None` 时直接返回 `False`，否则对两个排序键应用对应运算符，从而使 `5 = "5"` 为假、`5 != "5"` 为真。

多列排序通过 $o$ 轮稳定排序实现：按每个 `order_by` 列从**最不重要**到**最重要**依次调用 `sorted`。由于 Python 的 Timsort 是稳定排序，后一轮不会破坏前一轮已经确定的次级顺序，而在所有排序列上都相同的行也自然保留了原始插入顺序。

```py
import operator

OPERATORS = {
    "=": operator.eq, "!=": operator.ne,
    "<": operator.lt, "<=": operator.le, ">": operator.gt, ">=": operator.ge,
}


def _sort_key(value: int | str | None) -> tuple:
    # we encode the whole order in a tuple: None first, then every int, then every str
    return (0,) if value is None else (1, isinstance(value, str), value)  # warning: never compares int with str


def _matches(actual: int | str | None, op: str, target: int | str | None) -> bool:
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

We evolve `Database.select` in place to accept `where` and `order_by`. `_sort_key` maps a value to a tuple
that encodes the statement's whole order: `None` first, then every `int`, then every `str`. The `isinstance`
flag separates an `int` from a `str`, so the two values themselves are never compared and nothing raises
`TypeError`. `_matches` answers `False` when either side is `None` and otherwise applies the operator to
the two keys, which makes `5 = "5"` false and `5 != "5"` true. Sorting by several columns is $o$ stable
sorts, one per `order_by` column, run from the **least** significant column to the **most** significant
one: `sorted` is stable, so a later pass never disturbs the relative order an earlier pass decided, and
rows that tie on every column keep insertion order.

Without an index, filtering is $O(n \cdot w)$ for $w$ conditions, and each of the $o$ sorting passes is
$O(m \log m)$ on the $m$ surviving rows: $O(n \cdot w + m \log m \cdot o)$ altogether.

</details>

### Part 4

在 `__init__` 中新增 `self._indexes`（由 `create_table` 为每张表初始化空字典），由 `create_index` 构建索引，并在 `insert` 中同步更新该表的所有索引：

- **`"hash"` 索引**：`dict`，将每个值映射到包含该值的行号列表（天然按插入顺序排列）。
- **`"sorted"` 索引**：由 `(_sort_key(value), pos)` 二元组组成的有序列表，通过 `bisect.insort` 维护（Python 标准库无平衡树；`insort` 需要移动后续所有元素，因此单次插入为 $O(n)$）。存入 `_sort_key` 而非原值，使同一索引可以混存 `int` 和 `str`；`None` 永不满足任何范围比较，直接跳过不入索引。

过滤逻辑拆入辅助方法 `_filtered_rows` 供 `select` 调用：若任一条件与 `None` 比较，直接短路返回 `[]`；否则选取 `where` 中第一个能命中索引的条件，从索引取出候选行号并重新排序以恢复插入顺序（有序索引的切片是按值排列的），最后仅在这些候选行上逐行校验剩余条件。下面是合并 Part 1–4 的完整可运行 `Database` 实现。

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
    for col in names:
        if col not in schema:
            raise KeyError(f"no such column in {table!r}: {col!r}")


def _sort_key(value: int | str | None) -> tuple:
    # we encode the whole order in a tuple: None first, then every int, then every str
    return (0,) if value is None else (1, isinstance(value, str), value)  # warning: never compares int with str


def _matches(actual: int | str | None, op: str, target: int | str | None) -> bool:
    if actual is None or target is None:  # warning: None fails every operator, "!=" included
        return False
    return OPERATORS[op](_sort_key(actual), _sort_key(target))


def _add_to_index(index: dict | list, kind: str, value: int | str | None, pos: int) -> None:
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
        # we take the first condition an index can serve, then check the other conditions on its rows only
        if any(value is None for _, _, value in where):
            return []  # that condition is false on every row
        indexes = self._indexes[table]
        candidates, remaining = self._rows[table], where
        for i, (col, op, value) in enumerate(where):
            if op == "=" and (col, "hash") in indexes:
                positions = indexes[(col, "hash")].get(value, [])
            elif op in RANGE_OPS and (col, "sorted") in indexes:
                entries = indexes[(col, "sorted")]
                search = bisect.bisect_right if op in ("<=", ">") else bisect.bisect_left
                cut = search(entries, _sort_key(value), key=lambda entry: entry[0])
                lo, hi = (0, cut) if op in ("<", "<=") else (cut, len(entries))
                positions = sorted(pos for _, pos in entries[lo:hi])  # warning: restores insertion order
            else:
                continue
            candidates = [self._rows[table][pos] for pos in positions]
            remaining = where[:i] + where[i + 1:]
            break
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

We add `self._indexes` to `__init__` (initialized per table in `create_table`), build indexes in
`create_index`, and update every index of the table inside `insert`. A `"hash"` index is a `dict` from
value to the row positions with that value, in insertion order; a `"sorted"` index is a list of
`(_sort_key(value), position)` pairs kept sorted by `bisect.insort` (the standard library has no balanced
tree), which shifts every later element and so costs $O(n)$ per insert. Storing the key instead of the raw
value lets one index hold `int`s and `str`s side by side; `None` never satisfies a range operator and is
left out. Filtering moves into `_filtered_rows`, called by `select`: it returns `[]` at once if any
condition compares against `None`; otherwise it takes the first condition in `where` that an index can
serve, reads the matching positions from the index, sorts them back into insertion order (a slice of the
sorted index is ordered by value), and checks the other conditions on just those rows. Below is the
complete, runnable `Database` combining Parts 1–4.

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
