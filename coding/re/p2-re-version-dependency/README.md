# Version Dependency

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format |
| --- | --- | --- | --- | --- | --- |
| Coding | ★★★☆☆ | Medium | SWE · RE | binary-search, backtracking, topological-sort | 4 parts / 75 min |
<!-- meta:end -->

## Problem

A package manager needs to answer two kinds of questions about the packages it manages. Parts 1-3 find
the earliest published version of one package that supports a given feature, using a slow probe. Part 4
resolves a full, mutually compatible set of dependency versions for an installation. Every version is a
string `"{major}.{minor}.{patch}"`, each component a base-10 integer that may carry leading zeros
(`"103.003.02"` means major 103, minor 3, patch 2); versions are compared numerically as
`(major, minor, patch)` tuples, never as raw strings.

```py
def parse_version(version: str) -> tuple[int, int, int]:
    """Parses "{major}.{minor}.{patch}" into (major, minor, patch)."""
```

### Part 1 — Monotone support

`versions` is a list of distinct version strings of one package, in arbitrary order. `is_supported(version)`
calls a slow endpoint of the registry and returns whether exactly that version supports a given feature.
Once `versions` is ordered numerically, assume `is_supported` is monotone over that order: a (possibly
empty) run of `False` followed by a (possibly empty) run of `True`. Implement
`find_earliest_supported_monotone`, returning the numerically smallest version for which `is_supported`
is `True`, or `None` if no version supports it.

```py
def is_supported(version: str) -> bool:
    """Provided by the package registry: a real network call, slow and rate-limited."""

def find_earliest_supported_monotone(versions: list[str], is_supported) -> str | None:
    """versions: distinct "{major}.{minor}.{patch}" strings, in arbitrary order. Assumes is_supported is
    monotone once versions are ordered numerically. Returns the earliest supported version, or None."""
```

For example, from the input `["2.0.0", "1.10.0", "1.9.1", "1.9.0"]` (already out of numeric order), with
support starting at `"1.9.1"`, the answer is `"1.9.1"`: numerically `(1, 9, 1) < (1, 10, 0) < (2, 0, 0)`,
even though `"1.10.0"` sorts before `"1.9.1"` as a plain string.

### Part 2 — Regressions

Support can regress: a later version does not necessarily still support the feature, so `is_supported`
may return `True`, then `False`, then `True` again as the version increases. Implement
`find_earliest_supported`, which drops Part 1's assumption and still returns the numerically earliest
version for which `is_supported` is `True`, or `None` if none is.

```py
def find_earliest_supported(versions: list[str], is_supported) -> str | None:
    """Same contract as find_earliest_supported_monotone, but is_supported need not be monotone."""
```

For example, from `["3.1.4", "3.1.0", "3.1.2", "3.1.1", "3.1.3"]`, with `is_supported` returning
`False, True, False, True, False` for patches 0 through 4 respectively, the answer is `"3.1.1"`, even
though `"3.1.3"` supports the feature too.

### Part 3 — Rate-limited probes over a hierarchy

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

### Part 4 — Dependency resolution

To install a package, the package manager must choose one version for it and for every package it needs,
directly or transitively, so that every declared constraint holds. Each `(package, version)` declares its
direct dependencies in a `requires` mapping from the dependency's package name to one *constraint*: a
comparison operator (`==`, `>=`, `<=`, `>`, `<`) followed by one version, e.g. `">=2.0.0"`. Several packages
may constrain the same dependency; all of their constraints must hold for the one version chosen for it.
The available packages are held in a `Registry`:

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

```py
def resolve(registry: Registry, root: str) -> list[str] | None:
    """Chooses one version for root and for every package the chosen versions require, so that every
    declared constraint holds, and returns them as "name@version" strings in an install order: every
    package appears after all of its dependencies. Packages the chosen versions do not need are not
    listed. A choice whose dependencies form a cycle has no install order and is therefore not valid.
    Returns None if no valid choice exists."""
```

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

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding: `is_supported` is deterministic, and Part 4's constraints are always one
operator plus one version.

### Part 1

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

### Part 2

Once regressions are allowed, `is_supported(ordered[i])` is no longer monotone in `i`: on Part 2's pattern
(`False, True, False, True, False`), `first_true_index` lands on the `True` at index 3 and returns
`"3.1.3"` instead of `"3.1.1"` (checked below). Sorting is still worth keeping: it turns the search into a
left-to-right scan that returns on the first hit, since nothing later can be smaller.

```python
def find_earliest_supported(versions: list[str], is_supported) -> str | None:
    """Same contract as find_earliest_supported_monotone, but is_supported need not be monotone."""
    for version in sorted(versions, key=parse_version):
        if is_supported(version):  # sorted, so this first True is already the earliest
            return version
    return None
```

### Part 3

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

### Part 4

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

### Follow-ups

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

<details>
<summary>Checks (runnable)</summary>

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
