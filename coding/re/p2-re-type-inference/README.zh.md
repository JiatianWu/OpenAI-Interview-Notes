# 玩具语言的类型推断

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 |
| --- | --- | --- | --- | --- | --- |
| 编程 | ★★★☆☆ | 中等 | SWE · RE | recursion, unification, tree | 2 个部分 |
<!-- meta:end -->

## 题目

*类型*（type）要么是原子类型，要么是元组。原子类型用字符串命名，名字可以是五个基本类型（primitive）`int`、`float`、`str`、`bool`、`char` 之一，也可以是泛型（generic），例如 `T1`、`T2`、`T3` 等。元组类型包含零个或多个类型，可以任意深度地嵌套。*函数*（function）有一个参数类型列表和一个返回类型：

```text
Type      ::= Primitive | Generic | Tuple
Primitive ::= "int" | "float" | "str" | "bool" | "char"
Generic   ::= "T" Digit+
Tuple     ::= "[" [Type ("," Type)*] "]"
Function  ::= "(" [Type ("," Type)*] ")" "->" Type
```

类型直接以 Python 对象给出，不需要解析文本。`Node(value)` 的参数 `value`：原子节点传入它的名字；元组节点传入它的元素类型列表，列表可以为空。

```py
class Node:
    def __init__(self, value: Union[str, List["Node"]]) -> None:
        """An atomic node: value is its name. A tuple node: value is the list of its element
        types, possibly empty."""

class Function:
    def __init__(self, parameters: List[Node], return_type: Node) -> None: ...
```

<details>
<summary>English Original</summary>

A *type* is either atomic or a tuple. An atomic type is named by a string: one of the five
primitives `int`, `float`, `str`, `bool`, `char`, or a generic such as `T1`, `T2`, `T3`, .... A tuple
type holds zero or more types, nested to any depth. A *function* has a list of parameter types and one
return type:

```text
Type      ::= Primitive | Generic | Tuple
Primitive ::= "int" | "float" | "str" | "bool" | "char"
Generic   ::= "T" Digit+
Tuple     ::= "[" [Type ("," Type)*] "]"
Function  ::= "(" [Type ("," Type)*] ")" "->" Type
```

A type is given directly as a Python object, never as text to parse.

</details>

### Part 1 —— 字符串表示

实现 `Node.__str__`、`Function.__str__`，以及结构相等 `Node.__eq__`：两个节点相等，当且仅当它们的字符串形式相等。字符串的格式如下：

- 原子节点的字符串就是它的名字。
- 元组节点的字符串是方括号里的各个元素，用逗号隔开，逗号后不加空格：`[t1,t2,...]`；空元组是 `[]`。
- 函数的字符串先是圆括号里的各个参数，隔开方式与元组相同，然后是一个空格、`->`、一个空格，最后是返回类型：`(p1,p2,...) -> returnType`。

```py
def __str__(self) -> str: ...        # Node
def __eq__(self, other) -> bool: ... # Node
def __str__(self) -> str: ...        # Function
```

例如，一个函数的参数依次是元组 `[T1, bool]`、`T2` 和 `char`，返回元组 `[T2, [T1, int]]`，它打印出来是：

```text
([T1,bool],T2,char) -> [T2,[T1,int]]
```

题目示例有时也采用*方括号记法*（bracket notation，Part 2 中有一个例子即采用此写法）：

- **元组写法**：每个逗号后面加一个空格，例如 `[int, T1]`。
- **函数写法**：参数列表像元组一样写在方括号内，参数之间用 `,` 或 `;` 分隔，后接 ` -> ` 与返回类型。例如 `[int; [int, T1]; T2] -> [char, T2]` 表示参数是 `int`、`[int,T1]` 和 `T2`，返回类型是 `[char,T2]`。
- **仅作书写记法**：方括号记法只是同一批对象的另一种写法，实际的打印格式仍由上面的 `__str__` 规则固定。

<details>
<summary>English Original</summary>

Implement `Node.__str__`, `Function.__str__`, and structural equality `Node.__eq__` (two nodes are
equal exactly when their string forms are equal). An atomic node's string is its name. A tuple node's
string lists its elements separated by commas with no space after a comma, inside square brackets:
`[t1,t2,...]`, and `[]` for an empty tuple. A function's string lists its parameters the same way
inside parentheses, then one space, `->`, one space, then the return type: `(p1,p2,...) -> returnType`.

Example: the function taking the tuple `[T1, bool]`, then `T2`, then `char`, and returning the tuple
`[T2, [T1, int]]` prints as:

```text
([T1,bool],T2,char) -> [T2,[T1,int]]
```

Examples are also written in a *bracket notation*, which one of the examples of Part 2 uses. A tuple puts a space
after every comma, as in `[int, T1]`. A function writes its parameter list like a tuple, in square
brackets, with either `,` or `;` between the parameters, and then ` -> ` and the return type:
`[int; [int, T1]; T2] -> [char, T2]` is the function with parameters `int`, `[int,T1]` and `T2` and return
type `[char,T2]`. It is another way of writing the same objects; the printed form is fixed by `__str__`
above.

</details>

### Part 2 —— 返回类型推断

上面五个基本类型是固定的，其余所有原子名字都是*泛型*：判断依据是名字是不是基本类型，而不是它是否写成 `T` 加数字的形式。一次调用为每个声明的参数提供一个具体类型，这些类型放在列表 `parameters` 里；具体类型里不会出现泛型。实现：

```py
def get_return_type(parameters: List[Node], function: Function) -> Node: ...
```

它先把每个 `function.parameters[i]` 与 `parameters[i]` 匹配，这一步叫*合一*（unification）：

- 声明类型里的泛型，绑定到调用中同一位置上的具体类型；
- 在同一次调用里，同一个泛型名每次出现，都必须绑定到同一个（结构相等的）类型；
- 泛型可以绑定到整个元组，不只是基本类型。

然后把 `function.return_type` 里的每个泛型替换成它绑定的类型，返回替换后的结果，这一步叫*代入*（substitution）。可能出现三类错误：

- `ArityError`（参数个数不匹配）：`len(parameters) != len(function.parameters)`。
- `TypeMismatchError`：在某个不涉及泛型的位置上，两个类型不同，也就是基本类型不同，或者元组长度不同。
- `GenericConflictError`：在同一次调用里，同一个泛型名需要绑定到两个结构不同的类型。

下面的例子用 Part 1 的字符串形式简写（`call` 按顺序列出各个实参的具体类型）：

```text
function: (T1,bool,T2) -> [T2,T1]
call: char, bool, float
-> [float,char]

function: (T1,[T1,bool],T2) -> [T2,[T1,T1]]
call: char, [char,bool], int
-> [int,[char,char]]

function: (T1,bool) -> [T1,T1]
call: [int,float], bool
-> [[int,float],[int,float]]

function: [T1; [T1, T2]; T2] -> [T2, [T1, int]]      # 方括号记法
call: [char, [char, bool], bool]
-> [bool, [char, int]]

function: (T1,int,bool) -> T1
call: char, int
-> ArityError: expected 3 arguments, got 2

function: ([T1,int],bool) -> T1
call: [char,int,bool], bool
-> TypeMismatchError: expected [T1,int] but received [char,int,bool]

function: (int,T3,T3) -> T3
call: int, bool, char
-> GenericConflictError: T3 is bound to two different types: bool and char
```

<details>
<summary>English Original</summary>

The five primitives above are fixed, and every other atomic name is a *generic*: what counts is whether
a name is a primitive, not the spelling `T` followed by digits. A call supplies one concrete type per
declared parameter, in a list `parameters`; a concrete type never contains a generic.

`get_return_type` matches each of `function.parameters[i]` against `parameters[i]` (*unification*): a generic in the
declared type is bound to whatever concrete type occupies the same position in the call, every
occurrence of the same generic name within one call must bind to the same (structurally equal) type,
and a generic may bind to an entire tuple, not only to a primitive. It then returns
`function.return_type` with every generic replaced by its binding (*substitution*). Three errors are
possible:

- `ArityError` — `len(parameters) != len(function.parameters)`.
- `TypeMismatchError` — at some position with no generic involved, the two types differ: a different
  primitive, or tuples of different length.
- `GenericConflictError` — the same generic name would have to bind to two structurally different
  types within one call.

Examples, using the Part 1 string form as shorthand (`call` lists the concrete argument types in order):

```text
function: (T1,bool,T2) -> [T2,T1]
call: char, bool, float
-> [float,char]

function: (T1,[T1,bool],T2) -> [T2,[T1,T1]]
call: char, [char,bool], int
-> [int,[char,char]]

function: (T1,bool) -> [T1,T1]
call: [int,float], bool
-> [[int,float],[int,float]]

function: [T1; [T1, T2]; T2] -> [T2, [T1, int]]      # bracket notation
call: [char, [char, bool], bool]
-> [bool, [char, int]]

function: (T1,int,bool) -> T1
call: char, int
-> ArityError: expected 3 arguments, got 2

function: ([T1,int],bool) -> T1
call: [char,int,bool], bool
-> TypeMismatchError: expected [T1,int] but received [char,int,bool]

function: (int,T3,T3) -> T3
call: int, bool, char
-> GenericConflictError: T3 is bound to two different types: bool and char
```

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前先和面试官确认两件事：三类错误是用不同的异常类型区分，还是用同一个异常类型加错误码（本文用三个小异常类，它们共享一个基类）；空元组和零参数函数是否合法（本文都算合法）。匹配和代入要写成两个独立的函数。合在一起容易引入一种 bug：还没绑定的泛型漏进返回类型。

<details>
<summary>English Original</summary>

Confirm with the interviewer whether the three errors need distinct exception types or one type with
an error code (this page uses three small classes with a shared base), and whether an empty tuple and
a zero-parameter function are legal (both are, here). Keep matching and substitution as two separate
functions — merging them invites a bug where a still-unbound generic leaks into the return type.

</details>

### Part 1

`Node` 的两个字段只用其中一个：原子节点存 `name`，元组节点存 `children`，另一个字段为 `None`。所以只要检查一个字段是不是 `None`，就能区分两种情况，空元组也不例外（它的 `children == []`，不是 `None`）。`__str__` 在 `children` 不是 `None` 时对 `children` 递归，否则直接返回 `name`；`Function.__str__` 用同样的方式拼接 `parameters`，再接上返回类型。

**`__eq__`**：比较 `name` 和 `children`；比较两个列表时会对子节点逐对调用 `__eq__`，所以相等是结构上的相等。只要名字里不含方括号和逗号，这就等同于比较字符串，而且不用构造字符串。

```python
from typing import List, Union


PRIMITIVES = {"int", "float", "str", "bool", "char"}


class Node:
    def __init__(self, value: Union[str, List["Node"]]) -> None:
        """An atomic node: value is its name. A tuple node: value is the list of its element
        types, possibly empty."""
        # we store exactly one of name and children, the other one is None
        if isinstance(value, str):
            self.name, self.children = value, None
        else:
            self.name, self.children = None, list(value)  # warning: [] is a legal empty tuple, distinct from None

    @property
    def is_tuple(self) -> bool:
        """Whether this node is a tuple type (including the empty tuple)."""
        return self.children is not None

    @property
    def is_generic(self) -> bool:
        """Whether this node itself is an atomic generic (not a primitive or tuple)."""
        # warning: asks about this node itself, never about a generic nested inside a tuple
        return not self.is_tuple and self.name not in PRIMITIVES

    def __str__(self) -> str:
        if not self.is_tuple:
            return self.name
        return "[" + ",".join(str(child) for child in self.children) + "]"

    def __eq__(self, other) -> bool:
        return isinstance(other, Node) and self.name == other.name and self.children == other.children

    def clone(self) -> "Node":
        """Returns a deep copy of this type node."""
        if not self.is_tuple:
            return Node(self.name)
        return Node([child.clone() for child in self.children])


class Function:
    def __init__(self, parameters: List[Node], return_type: Node) -> None:
        self.parameters, self.return_type = list(parameters), return_type

    def __str__(self) -> str:
        return "(" + ",".join(str(p) for p in self.parameters) + ") -> " + str(self.return_type)
```

<details>
<summary>English Original</summary>

`Node` stores exactly one of two things: `name` for an atomic node, `children` for a tuple, the other
field left `None`. That single check is enough to tell the two cases apart, including the empty tuple
(`children == []`, not `None`). `__str__` recurses over `children` when it is not `None`, otherwise
returns `name`; `Function.__str__` joins `parameters` the same way and appends the return type.

**`__eq__`** compares `name` and `children`, and comparing the two lists calls `__eq__` on the children pair by
pair, so equality is structural. As long as names contain no brackets or commas, that is the same as comparing the
strings, without building them.

</details>

### Part 2

**思路**：`get_return_type` 先检查参数个数（`ArityError`），再在树上走两遍。匹配这一遍由 `bind_generics` 把每个声明的参数和对应的实参一起遍历，每次处理一对节点，把绑定填进字典 `bindings`（泛型名 → 具体的 `Node`）；代入这一遍由 `substitute_generics` 遍历一次 `function.return_type`，把遇到的每个泛型替换成它绑定的类型。

**`bind_generics(expected, actual, bindings)`**：看声明一侧的节点 `expected`：

1. 如果它是泛型：还没有绑定时，把它绑定到 `actual` 的一份拷贝；已有绑定时，把绑定与 `actual` 比较，不同就抛出 `GenericConflictError`。这一判断放在最前面，而且 `is_generic` 只问“这个节点本身是不是泛型”，绝不问“它内部某处有没有泛型”：像 `[T1,int]` 这样的元组本身不是泛型，尽管 `T1` 在它*内部*是泛型，所以它进入元组分支，两个子节点分别匹配。
2. 如果两边都是元组，长度必须相同（否则抛出 `TypeMismatchError`），然后逐对匹配子节点。
3. 如果两边是同名的基本类型，就匹配成功。其余情况，即基本类型不同，或基本类型对元组，都是 `TypeMismatchError`。

题目的第二个例子，`(T1,[T1,bool],T2) -> [T2,[T1,T1]]` 以 `char, [char,bool], int` 调用：

```text
T1 对 char                  T1 尚未绑定：绑定它                {T1: char}
[T1,bool] 对 [char,bool]    两个长度为 2 的元组：递归
  T1 对 char                T1 已绑定为 char：一致
  bool 对 bool              相同的基本类型
T2 对 int                   T2 尚未绑定：绑定它                {T1: char, T2: int}
```

再代入 `[T2,[T1,T1]]`，得到 `[int,[char,char]]`。最后一个例子里，第二个实参把 `T3` 绑定为 `bool`，第三个实参 `char` 与这个绑定冲突。

```python
class TypeInferenceError(Exception):
    pass


class ArityError(TypeInferenceError):
    pass


class TypeMismatchError(TypeInferenceError):
    pass


class GenericConflictError(TypeInferenceError):
    pass


def bind_generics(expected: Node, actual: Node, bindings: dict) -> None:
    """Matches declared expected against concrete actual, storing cloned generic bindings in bindings.
    Raises TypeMismatchError on mismatch or GenericConflictError on a conflicting generic binding."""
    # 1. generic: bind it, or verify consistency with its existing binding
    # warning: check is_generic first -- [T1,int] is a tuple, not a generic, so it falls through to branch 2
    if expected.is_generic:
        if expected.name not in bindings:
            bindings[expected.name] = actual.clone()  # warning: clone so `bindings` never aliases `actual`
        elif bindings[expected.name] != actual:
            raise GenericConflictError(
                f"{expected.name} is bound to two different types: {bindings[expected.name]} and {actual}")
        return
    # 2. tuple vs tuple: check arity and recurse pairwise
    if expected.is_tuple and actual.is_tuple:
        if len(expected.children) != len(actual.children):
            raise TypeMismatchError(f"expected {expected} but received {actual}")
        for expected_child, actual_child in zip(expected.children, actual.children):
            bind_generics(expected_child, actual_child, bindings)
        return
    # 3. primitive vs primitive (anything else is a mismatch)
    if not expected.is_tuple and not actual.is_tuple and expected.name == actual.name:
        return
    raise TypeMismatchError(f"expected {expected} but received {actual}")
```

**`substitute_generics`**：遍历一次返回类型：元组用代入后的子节点重新构造，泛型换成它所绑定类型的一份拷贝（绑定的可能是一整个元组），基本类型则新建一个 `Node`。没有任何参数绑定的泛型，例如 `(int) -> T1` 中的 `T1`，没有可以替换的类型，抛出 `TypeInferenceError`。

**为什么每个分支都返回拷贝**：没有一个分支直接返回取自 `function.return_type` 或 `bindings` 的节点，原因有两个：

- **跨调用隔离**：`function` 会在多次调用之间复用，写进某次调用结果的节点不能属于下一次调用要读取的对象图（object graph）。
- **同次调用内的独立性**：即使在同一次调用里，同一个泛型在返回类型中出现多次，也必须产生各自独立的 `Node` 对象，否则修改其中一份会悄悄改到另一份。

**代价**：结果的每个节点只创建一次，所以对于有 $`S`$ 个节点的结果，代入需要 $`O(S)`$ 时间。匹配时，声明的参数类型的每个节点只访问一次，每个泛型拷贝或比较的是它所在位置上的实参子树；泛型都是叶子，这些子树互不重叠，所以匹配的时间与声明类型和实参类型的总大小成线性关系。

```python
def substitute_generics(node: Node, bindings: dict) -> Node:
    """Returns a fresh copy of node with every generic replaced by a clone of its binding.
    Raises TypeInferenceError if a generic in node is missing from bindings."""
    # warning: every branch returns a clone, never a node of function.return_type or of bindings
    if node.is_tuple:
        return Node([substitute_generics(child, bindings) for child in node.children])
    if node.is_generic:
        if node.name not in bindings:
            raise TypeInferenceError(f"unbound generic: {node.name}")
        return bindings[node.name].clone()  # a binding may itself be a tuple
    return Node(node.name)


def get_return_type(parameters: List[Node], function: Function) -> Node:
    """Infers function's concrete return type by unifying parameters and substituting generic bindings.
    Raises ArityError, TypeMismatchError, GenericConflictError, or TypeInferenceError if unbound."""
    if len(parameters) != len(function.parameters):
        raise ArityError(f"expected {len(function.parameters)} arguments, got {len(parameters)}")
    # first we match the parameters and bind the generics, then we substitute them into the return type
    bindings = {}  # generic name -> concrete Node
    for expected, actual in zip(function.parameters, parameters):
        bind_generics(expected, actual, bindings)
    return substitute_generics(function.return_type, bindings)
```

<details>
<summary>English Original</summary>

**The idea.** `get_return_type` checks the arity first (`ArityError`) and then runs two passes over the trees. In
the matching pass, `bind_generics` walks each declared parameter together with its argument, two nodes at a time,
and fills one dict `bindings` (generic name → concrete `Node`); in the substitution pass, `substitute_generics`
walks `function.return_type` once and replaces every generic it finds with its binding.

**`bind_generics(expected, actual, bindings)`** looks at the declared node `expected`:

1. If it is a generic, bind it to a clone of `actual` when it has no binding yet; otherwise compare its binding with
   `actual`, and raise `GenericConflictError` if they differ. This check comes first, and `is_generic` asks about
   the node itself, never whether a generic appears somewhere inside it: a tuple such as `[T1,int]` is not a
   generic, even though `T1` is generic *inside* it, so it falls through to the tuple branch, and its two children
   are matched separately.
2. If both nodes are tuples, they must have the same length (otherwise `TypeMismatchError`), and their children
   are matched pairwise.
3. If both are primitives with the same name, they match. Anything else, a different primitive or a primitive
   against a tuple, is a `TypeMismatchError`.

The second example of the statement, `(T1,[T1,bool],T2) -> [T2,[T1,T1]]` called with `char, [char,bool], int`:

```text
T1 vs char                  T1 has no binding: bind it         {T1: char}
[T1,bool] vs [char,bool]    two tuples of length 2: recurse
  T1 vs char                T1 is bound to char: consistent
  bool vs bool              the same primitive
T2 vs int                   T2 has no binding: bind it         {T1: char, T2: int}
```

Substituting into `[T2,[T1,T1]]` then gives `[int,[char,char]]`. In the last example, the second argument binds
`T3` to `bool`, and the third, `char`, conflicts with that binding.

**`substitute_generics`** walks the return type once: a tuple is rebuilt from its substituted children, a generic is
replaced by a clone of its binding, which may be a whole tuple, and a primitive is copied as a fresh `Node`. A
generic that no parameter binds, as in `(int) -> T1`, has nothing to be replaced by and raises `TypeInferenceError`.

**Why every branch returns a clone.** No branch returns a node taken from `function.return_type` or from `bindings`
directly: `function` is reused across many calls, so a node written into one call's result must not be part of the
object graph that the next call reads from; and within a single call, a generic that appears twice in the return
type must produce two independent `Node` objects, or mutating one copy would silently mutate the other.

**Cost.** Each node of the result is created once, so substitution takes $O(S)$ time for a result of $S$ nodes.
Matching visits each node of the declared parameter types once, and each generic clones or compares the argument
subtree at its own position; a generic is a leaf, so these subtrees do not overlap, and matching takes time linear
in the total size of the declared and argument types.

</details>

### 追问

- 如果 `parameters` 里也可能有泛型，匹配就必须是双向的，还要加上*出现检查*（occurs check）：拒绝把泛型绑定到含有这个泛型本身的类型上，否则代入会无限递归。
- 如果加入子类型（例如 `int <: float`）或联合类型，每次“相等”判断都要换成“是……的子类型”或“匹配其中一个分支”。这时一个泛型可能有不止一个合法的绑定，所以算法要维护的不再是一个固定的类型，而是一个公共的父类型。

<details>
<summary>English Original</summary>

- If `parameters` may also contain generics, matching needs to run in both directions and add an
  *occurs check* that refuses to bind a generic to a type containing that same generic, or substitution
  would recurse forever.
- Adding subtyping (e.g. `int <: float`) or a union type turns each equality check into "is a subtype
  of" or "matches one branch", and a generic can then have more than one valid binding, so the
  algorithm has to track a common supertype instead of one fixed type.

</details>

<details>
<summary>验证代码（可运行）</summary>

```python
fn1 = Function([Node([Node("T1"), Node("bool")]), Node("T2"), Node("char")],
               Node([Node("T2"), Node([Node("T1"), Node("int")])]))
assert str(fn1) == "([T1,bool],T2,char) -> [T2,[T1,int]]"
assert str(Node([])) == "[]"

examples = [
    (Function([Node("T1"), Node("bool"), Node("T2")], Node([Node("T2"), Node("T1")])),
     [Node("char"), Node("bool"), Node("float")], "[float,char]"),
    (Function([Node("T1"), Node([Node("T1"), Node("bool")]), Node("T2")],
              Node([Node("T2"), Node([Node("T1"), Node("T1")])])),
     [Node("char"), Node([Node("char"), Node("bool")]), Node("int")], "[int,[char,char]]"),
    (Function([Node("T1"), Node("bool")], Node([Node("T1"), Node("T1")])),
     [Node([Node("int"), Node("float")]), Node("bool")], "[[int,float],[int,float]]"),
]
for function, parameters, expected in examples:
    assert str(get_return_type(parameters, function)) == expected

# The bracket notation: a small parser for the text of an example, outside the solution.
import re


def parse_bracket_notation(text):
    """A type as a Node, or, when the text has ' -> ', a Function whose parameters are the outer bracket list."""
    tokens = re.findall(r"->|[\[\],;]|\w+", text)
    pos = 0

    def parse_type():
        nonlocal pos
        token = tokens[pos]
        pos += 1
        if token != "[":
            return Node(token)
        elements = []
        while tokens[pos] != "]":
            elements.append(parse_type())
            if tokens[pos] in (",", ";"):
                pos += 1
        pos += 1
        return Node(elements)

    first = parse_type()
    if pos == len(tokens):
        return first
    assert tokens[pos] == "->"
    pos += 1
    return Function(first.children, parse_type())


assert str(parse_bracket_notation("[int; [int, T1]; T2] -> [char, T2]")) == "(int,[int,T1],T2) -> [char,T2]"
assert str(parse_bracket_notation("[int, [int, T1], T2] -> [char, T2]")) == "(int,[int,T1],T2) -> [char,T2]"
signature = parse_bracket_notation("[T1; [T1, T2]; T2] -> [T2, [T1, int]]")
call = parse_bracket_notation("[char, [char, bool], bool]").children
assert str(signature) == "(T1,[T1,T2],T2) -> [T2,[T1,int]]"
assert str(get_return_type(call, signature)) == "[bool,[char,int]]"

fn_arity = Function([Node("T1"), Node("int"), Node("bool")], Node("T1"))
try:
    get_return_type([Node("char"), Node("int")], fn_arity)
    raise AssertionError
except ArityError as e:
    assert str(e) == "expected 3 arguments, got 2"

fn_mismatch = Function([Node([Node("T1"), Node("int")]), Node("bool")], Node("T1"))
try:
    get_return_type([Node([Node("char"), Node("int"), Node("bool")]), Node("bool")], fn_mismatch)
    raise AssertionError
except TypeMismatchError as e:
    assert str(e) == "expected [T1,int] but received [char,int,bool]"

fn_conflict = Function([Node("int"), Node("T3"), Node("T3")], Node("T3"))
try:
    get_return_type([Node("int"), Node("bool"), Node("char")], fn_conflict)
    raise AssertionError
except GenericConflictError as e:
    assert str(e) == "T3 is bound to two different types: bool and char"

fn_unbound = Function([Node("int")], Node("T1"))
try:
    get_return_type([Node("int")], fn_unbound)
    raise AssertionError
except TypeInferenceError as e:
    assert str(e) == "unbound generic: T1"

# Two occurrences of the same generic in the return type must be independent objects.
result = get_return_type([Node([Node("int"), Node("float")]), Node("bool")],
                          Function([Node("T1"), Node("bool")], Node([Node("T1"), Node("T1")])))
assert result.children[0] is not result.children[1]

# Randomised cross-check: substituting a random binding into a random signature must agree with
# unifying the resulting (generic-free) call against that same signature.
import random


def generic_names_in(node):
    if node.is_tuple:
        return {n for c in node.children for n in generic_names_in(c)}
    return {node.name} if node.is_generic else set()


def random_node(rng, generics, depth):
    if depth == 0 or rng.random() < 0.5:
        return Node(rng.choice(sorted(PRIMITIVES) + sorted(generics)))
    return Node([random_node(rng, generics, depth - 1) for _ in range(rng.randint(1, 2))])


def random_function(rng, generics=("T1", "T2")):
    parameters = [random_node(rng, generics, 2) for _ in range(3)]
    parameters[0] = random_node(rng, (), 2)              # warning: a purely concrete slot, for mismatch tests below
    g = rng.choice(generics)
    parameters[1] = parameters[2] = Node(g)              # warning: one generic reused, for conflict tests below
    used = sorted({name for p in parameters for name in generic_names_in(p)})
    return_type = random_node(rng, used, 2) if used else random_node(rng, (), 2)
    return Function(parameters, return_type)


def corrupt(rng, node):
    if node.is_tuple and node.children:
        i = rng.randrange(len(node.children))
        return Node([corrupt(rng, c) if j == i else c for j, c in enumerate(node.children)])
    return Node(rng.choice(sorted(PRIMITIVES - {node.name})))


rng = random.Random(0)
for _ in range(300):
    function = random_function(rng)
    used = sorted({name for p in function.parameters for name in generic_names_in(p)})
    bindings = {name: random_node(rng, (), 2) for name in used}
    parameters = [substitute_generics(p, bindings) for p in function.parameters]
    expected = substitute_generics(function.return_type, bindings)
    assert get_return_type(parameters, function) == expected

    for i, error in ((None, ArityError), (0, TypeMismatchError), (2, GenericConflictError)):
        bad = parameters[:-1] if i is None else [corrupt(rng, p) if j == i else p for j, p in enumerate(parameters)]
        try:
            get_return_type(bad, function)
            raise AssertionError(f"expected {error.__name__}")
        except error:
            pass
```

</details>

</details>
