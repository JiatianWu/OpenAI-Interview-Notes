# 类 SQL 的内存数据库

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★☆☆☆☆ | 中等 | SWE | data-structure, oop-design, sql | 4 个部分 |
<!-- meta:end -->

## 题目

实现一个 `Database` 类，它把表保存在内存里，每个查询都通过直接调用方法来完成。这道题里没有任何需要解析的 SQL 文本，参数直接传给 Python 方法。一张*表*（table）有一组固定的、有顺序的列名，在用 `create_table` 建表时一次定好。之后插入这张表的每一行都是一个 Python `dict`，键恰好是这些列名；行里的每个值是 Python 的 `int`、`str` 或 `None`（`None` 表示“这一行在这一列没有值”）。

下面凡是接收表名或列名的方法，只要这张表不存在，或者这张表没有这一列，都抛出 `KeyError`。这也适用于 `select` 的 `columns`、`where`、`order_by` 里出现的列名，即使表是空的也一样。`create_table` 遇到同名的表已经存在时，也抛出 `KeyError`。`insert` 按下面的顺序检查参数 `row`：先检查 `row` 的每个键是不是表里的列，不是就抛出 `KeyError`；再检查表的每一列是不是都是 `row` 的键，不是就抛出 `ValueError`。所以，如果一行既缺了一列，又带了一个不认识的列，抛出的是 `KeyError`，而不是 `ValueError`。

### Part 1 —— 建表、插入、投影

- `create_table(table, columns)` 新建一张空表，列名和列的顺序都与 `columns` 一致。
- `insert(table, row)` 把 `row` 的一份拷贝追加到表里。
- `select(table, columns)` 返回表里的每一行，结果是 dict 的列表，按行的插入顺序排列。每行只保留 `columns` 里的列；`columns` 为 `None` 时保留表的所有列，按建表时定下的列顺序排列。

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

### Part 2 —— 用 WHERE 过滤

`select` 增加一个 `where` 参数，它是由 `(column, operator, value)` 条件组成的列表，`operator` 是 `"="`、`"!="`、`"<"`、`"<="`、`">"`、`">="` 之一。规则如下：

- 只保留所有条件都成立的行（条件之间是 AND 关系）；`where` 为 `None` 或 `[]` 时不过滤。
- 只要这一行在 `column` 上的值是 `None`，或者 `value` 本身是 `None`，这个条件就为假。这对每种运算符都成立，包括 `"="`；所以一行在某一列上没有值时，关于这一列的任何条件都不会匹配，连 `("salary", "!=", 60000)` 也不匹配。
- 两边都不是 `None` 时，同类型的两个值按 Python 的规则比较；不同类型时，`int` 永远不等于 `str`，并且任何 `int` 都小于任何 `str`。所以对 salary 是 `int` 的每一行，`("salary", "<", "0")` 都成立。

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
# [{"name": "Dee"}]：Gia 和 Hu 的 salary 是 None，"<" 对他们永远不会匹配
```

### Part 3 —— 用 ORDER BY 排序

`select` 增加一个 `order_by` 参数，它是由 `(column, ascending)` 对组成的列表，最重要的列排在最前面。规则如下：

- `ascending` 为 `True` 表示这一列升序，为 `False` 表示降序；`order_by` 为 `None` 或 `[]` 时保持插入顺序。
- 在 `order_by` 的每一列上都打平的行，保持它们之间原来的插入顺序。
- 在同一列内，值按 Part 2 的比较规则排序，`None` 算作比任何 `int` 和任何 `str` 都小。结合这一列的方向，就是：这一列升序时 `None` 排在最前面，降序时排在最后面。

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

### Part 4 —— 索引

`create_index(table, column, kind)` 用 `table` 里已有的行，在 `column` 上建一个索引；之后每次 `insert` 都要让这张表的所有索引保持最新。`kind` 有两种：`"hash"` 用于 `"="` 条件，`"sorted"` 用于 `"<"`、`"<="`、`">"` 和 `">="` 条件。如果这张表在这一列上已经有同一 `kind` 的索引，`create_index` 就重建它。

不管有没有匹配的索引，`select` 返回的行都一样，顺序也一样，变化的只是工作量。只要 `where` 里有一个条件能用上索引（它的列上有与它的运算符匹配的索引），`select` 就不能扫描表里的每一行，即使同一个 `where` 里的其他条件都没有索引可用。`"!="` 条件，以及列上没有匹配索引的条件，总是逐行检查。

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

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事。第一，`where` 是结构化的条件，还是任意的回调函数：这里假设是前者，因为 Part 4 需要查看一个条件用的是哪一列、哪个运算符。第二，缺失值应该怎样处理，`int` 和 `str` 比较时又该怎样处理。

### Part 1

`create_table` 记下 schema 和一个空的行列表；`insert` 按题面规定的顺序用 schema 校验 `row`，然后存入它的一份拷贝；`select` 对每一行做一次字典推导。`_check_names` 在这里写一次，后面 `where`、`order_by` 和 `create_index` 都复用它。

```python
from typing import Any


class Database:
    def __init__(self):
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

### Part 2-3

`_sort_key` 把一个值映射成元组，这个元组编码了题面规定的整个顺序：`None` 最小，其次是所有 `int`，最后是所有 `str`。元组里的 `isinstance` 标志先把 `int` 和 `str` 分开，所以这两个值本身永远不会直接比较，也就不会抛出 `TypeError`。`_matches` 在任一边是 `None` 时返回 `False`，否则对两个键应用运算符，所以 `5 = "5"` 为假，`5 != "5"` 为真。多列排序就是做 $o$ 次稳定排序，每个 `order_by` 列一次，从**最不重要**的列排到**最重要**的列。`sorted` 是稳定的，所以后一轮不会打乱前一轮定下的相对顺序，在所有列上都打平的行保持插入顺序。

```python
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


def _filtered_rows(self, table: str, where: list[tuple[str, str, Any]]) -> list[dict[str, Any]]:
    # warning: overridden by Part 4
    return [row for row in self._rows[table]
            if all(_matches(row[col], op, value) for col, op, value in where)]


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
    rows = self._filtered_rows(table, where)
    # then one stable sort per column, from the least significant column to the most significant one
    for col, ascending in reversed(order_by):
        # warning: reverse=, not a negated key, since a str has no -x
        rows = sorted(rows, key=lambda row: _sort_key(row[col]), reverse=not ascending)
    return [{col: row[col] for col in columns} for row in rows]  # warning: project after filter and sort


Database._filtered_rows = _filtered_rows
Database.select = select
```

不用索引时，有 $w$ 个条件的过滤是 $O(n \cdot w)$；排序共 $o$ 轮，每轮对剩下的 $m$ 行排序，是 $O(m \log m)$。合起来是 $O(n \cdot w + m \log m \cdot o)$。

### Part 4

索引和 `_rows` 放在一起，由 `create_index` 建立，由 `insert` 保持最新。`"hash"` 索引是一个 `dict`，把每个值映射到具有这个值的行位置，行位置按插入顺序排列。`"sorted"` 索引是由 `(_sort_key(value), position)` 对组成的列表，用 `bisect.insort` 保持有序（标准库没有平衡树）；`insort` 要把后面的每个元素都后移一位，所以每次插入是 $O(n)$。这个索引存的是键而不是原值，所以同一个索引里可以同时放 `int` 和 `str`；`None` 不满足任何范围运算符，不放进这个索引。改写后的 `_filtered_rows` 只要发现有条件拿 `None` 作比较，就直接返回 `[]`。否则，它取 `where` 里第一个能用索引的条件，从索引里读出匹配的行位置，把它们排序，恢复插入顺序（`"sorted"` 索引的一段是按值排序的），然后只在这些行上检查其他条件。`select` 本来就调用 `self._filtered_rows`，所以不用改。

```python
import bisect

RANGE_OPS = ("<", "<=", ">", ">=")
_insert_without_indexes = Database.insert  # Part 1's insert, unchanged


def _add_to_index(index: dict | list, kind: str, value: int | str | None, pos: int) -> None:
    if kind == "hash":
        index.setdefault(value, []).append(pos)  # value -> row positions, in insertion order
    elif value is not None:  # warning: a sorted index never holds None
        bisect.insort(index, (_sort_key(value), pos))  # warning: O(n) per insert, it shifts every later entry


def insert(self, table: str, row: dict[str, int | str | None]) -> None:
    _insert_without_indexes(self, table, row)
    pos = len(self._rows[table]) - 1
    for (col, kind), index in getattr(self, "_indexes", {}).get(table, {}).items():
        _add_to_index(index, kind, self._rows[table][pos][col], pos)


def create_index(self, table: str, column: str, kind: str) -> None:
    """kind is "hash" or "sorted". Rebuilds the index if one already exists for this (column, kind)."""
    schema = self._schema(table)
    _check_names(schema, table, [column])
    if kind not in ("hash", "sorted"):
        raise ValueError(f"unknown index kind: {kind!r}")
    if not hasattr(self, "_indexes"):  # warning: lazy init, Database.__init__ predates indexes
        self._indexes = {}
    index = {} if kind == "hash" else []
    for pos, row in enumerate(self._rows[table]):
        _add_to_index(index, kind, row[column], pos)
    self._indexes.setdefault(table, {})[(column, kind)] = index


def _filtered_rows(self, table: str, where: list[tuple[str, str, Any]]) -> list[dict[str, Any]]:
    # we take the first condition an index can serve, then check the other conditions on its rows only
    if any(value is None for _, _, value in where):
        return []  # that condition is false on every row
    indexes = getattr(self, "_indexes", {}).get(table, {})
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
        remaining = where[:i] + where[i+1:]
        break
    return [row for row in candidates
            if all(_matches(row[col], op, value) for col, op, value in remaining)]


Database.insert = insert
Database.create_index = create_index
Database._filtered_rows = _filtered_rows
```

用 `"hash"` 索引处理 `"="` 条件，平均代价是 $O(1)$，再加上 $k$ 个匹配行的 $O(k)$，而不是 $O(n)$。用 `"sorted"` 索引处理范围条件，代价是 $O(\log n)$，再加上收集并重新排序匹配行的 $O(k \log k)$。在两万行的表上实测：走索引的等值查询比全表扫描快三个数量级以上；匹配 100 行的范围查询走索引，快约两个数量级；往带两个索引的表里 `insert`，比往不带索引的表里插入慢几倍。

### 追问

- `where` 只能用 AND 组合条件；要支持 OR 和括号，就要把扁平的条件列表换成表达式树。顶层 AND 里的任何一项仍然可以走索引；OR 只有在每个分支都能走索引时才能用索引，做法是取各分支行位置的并集。
- 真正的查询规划器会估计每个条件会保留多少行，也就是条件的*选择率*（selectivity），并优先使用能排除最多行的索引；而 `_filtered_rows` 总是取它在 `where` 里找到的第一个能用索引的条件。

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
