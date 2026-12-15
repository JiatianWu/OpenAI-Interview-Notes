# Machine Message Router

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★☆☆☆☆ | Medium | SWE | hash-table, queue, parsing, design | 2 parts | Phone screen |
<!-- meta:end -->

## Problem

A *message router* keeps an *inbox* for every registered *machine*. A machine is named by its *id*, a non-empty string;
ids are case-sensitive. A *message* is any string, the empty string included. The inbox of a machine holds the messages
sent to it that have not been read yet, in the order they were sent. A new router has no machines.

### Part 1 — Inboxes

Implement `MessageRouter` with the operations below. A machine registered again after `unregister` starts with an
empty inbox: messages sent while it was not registered are lost. `register`, `unregister` and `send` take $O(1)$ time
on average, and `read` takes time proportional to the number of messages it returns. The list `read` returns belongs
to the caller: changing it does not change the router.

```py
class MessageRouter:
    def __init__(self) -> None:
        """A router with no machines."""

    def register(self, machine_id: str) -> bool:
        """Registers the machine with an empty inbox and returns True; returns False and changes
        nothing if the machine is already registered."""

    def unregister(self, machine_id: str) -> bool:
        """Removes the machine and discards its unread messages, returning True; returns False
        if the machine is not registered."""

    def send(self, machine_id: str, message: str) -> bool:
        """Appends the message to the machine's inbox and returns True; returns False and drops
        the message if the machine is not registered."""

    def read(self, machine_id: str) -> list[str]:
        """Returns the machine's unread messages in send order and empties its inbox.
        Raises KeyError if the machine is not registered."""
```

For example:

```text
r = MessageRouter()
r.register("build-01")               # True
r.send("build-01", "job 7 queued")   # True
r.register("build-01")               # False -- already registered; the message stays in the inbox
r.send("Build-01", "lost")           # False -- ids are case-sensitive, and Build-01 is not registered
r.send("build-01", "")               # True  -- the empty string is a message too
r.read("build-01")                   # ["job 7 queued", ""]
r.read("build-01")                   # []    -- the previous read emptied the inbox
r.send("build-01", "job 8 queued")   # True
r.unregister("build-01")             # True  -- the unread "job 8 queued" is discarded
r.send("build-01", "late")           # False
r.read("build-01")                   # KeyError
r.register("build-01")               # True
r.read("build-01")                   # []
```

### Part 2 — One template, several machines

Implement `TemplateRouter`, the router of Part 1 in which every machine also has *fields*: a dict from field names to
string values, given to `register` (no fields when `fields` is `None`). The router keeps its own copy, so later
changes to the caller's dict do not reach it. No field may be named `id`: `register` raises `ValueError` for such
fields, whether or not the machine is registered.

A *template* is a string made of literal text and *placeholders*. Read from left to right:

- `{{` stands for a literal `{`, and `}}` for a literal `}`;
- `{name}` is a placeholder when `name` is a letter or an underscore followed by letters, digits and underscores;
- any other `{` or `}` makes the template *malformed*: for example `{}`, `{0}`, `{a.b}`, `{a!r}`, a `{` that is never
  closed, or a lone `}`.

To *render* a template for a machine, replace every placeholder `{name}` by the machine's field `name`, and `{id}` by
the machine id. `send_template(machine_ids, template)` renders the template for every registered machine in
`machine_ids` and appends the result to its inbox. Ids that are not registered are skipped, and a machine listed more
than once receives one message. It returns the ids that received a message, in the order of their first occurrence.
It raises `ValueError` if the template is malformed, which is checked first, and `KeyError` if a placeholder names a
field that some registered recipient does not have; in both cases no inbox changes. `send` still delivers its message
as it is: braces have no meaning there.

```py
class TemplateRouter:
    def __init__(self) -> None:
        """A router with no machines."""

    def register(self, machine_id: str, fields: dict[str, str] | None = None) -> bool:
        """As in Part 1; the machine also gets a copy of fields (no fields if fields is None).
        Raises ValueError if fields has a field named id, whether or not the machine is registered."""

    # unregister, send and read: as in Part 1

    def send_template(self, machine_ids: list[str], template: str) -> list[str]:
        """Renders the template for every registered machine in machine_ids and appends the result
        to its inbox, once per machine; returns those machines in order of first occurrence.
        Raises ValueError if the template is malformed and KeyError if a recipient lacks a field
        the template names; in both cases no inbox changes."""
```

For example:

```text
r = TemplateRouter()
r.register("gpu-1", {"zone": "us-east", "pool": "train"})   # True
r.register("gpu-2", {"zone": "eu-west", "pool": "serve"})   # True
r.register("cpu-9", {"pool": "batch"})                      # True
r.send_template(["gpu-2", "tpu-0", "gpu-1", "gpu-2"], "{id} in {zone}: drain {pool}")
    # ["gpu-2", "gpu-1"] -- tpu-0 is not registered, and gpu-2 receives one message
r.read("gpu-1")                                             # ["gpu-1 in us-east: drain train"]
r.send_template(["gpu-1", "cpu-9"], "{id}: {zone}")         # KeyError -- cpu-9 has no field zone
r.read("gpu-1")                                             # []       -- so gpu-1 received nothing either
r.send_template(["cpu-9"], "{{pool}} = {pool}")             # ["cpu-9"]
r.read("cpu-9")                                             # ["{pool} = batch"]
r.send_template([], "{pool!r}")                             # ValueError -- malformed, even with no recipient
r.register("x-1", {"id": "x"})                              # ValueError -- no field may be named id
```

## Reference solution

<details>
<summary>Show the reference solution</summary>

Points to confirm: what a send to an unknown machine does (here it returns `False` and the message is dropped) and what
a read of one does (here `KeyError`), and whether a read empties the inbox (it does). In Part 2, the template syntax,
and what happens when one recipient cannot be served: here nothing is delivered at all.

### Part 1

A dict maps each id to its inbox, a Python list in send order. `send` appends to it; `read` hands the whole list to the
caller and puts a new empty list in its place, so the caller's list is no longer the inbox and nothing is copied.
`unregister` drops the entry, which discards the unread messages, and a later `register` creates a new empty list.

**Costs and one pitfall.** Every operation does a constant number of dict operations, so it takes $O(1)$ time on
average; `read` is $O(1)$ too, since it swaps lists instead of copying messages. `send` must test `inbox is None`
rather than `not inbox`: an empty inbox is falsy, so a registered machine with no unread messages would be taken for
an unregistered one.

```python
class MessageRouter:
    """Part 1: a dict from machine id to its inbox, a list in send order."""

    def __init__(self) -> None:
        """A router with no machines."""
        self._inboxes: dict[str, list[str]] = {}

    def register(self, machine_id: str) -> bool:
        """Registers the machine with an empty inbox and returns True; returns False and changes
        nothing if the machine is already registered."""
        if machine_id in self._inboxes:
            return False  # warning: registering again must not empty the inbox
        self._inboxes[machine_id] = []
        return True

    def unregister(self, machine_id: str) -> bool:
        """Removes the machine and discards its unread messages, returning True; returns False
        if the machine is not registered."""
        if machine_id not in self._inboxes:
            return False
        del self._inboxes[machine_id]
        return True

    def send(self, machine_id: str, message: str) -> bool:
        """Appends the message to the machine's inbox and returns True; returns False and drops
        the message if the machine is not registered."""
        inbox = self._inboxes.get(machine_id)
        if inbox is None:  # warning: an empty inbox is falsy, so we test for None
            return False
        inbox.append(message)
        return True

    def read(self, machine_id: str) -> list[str]:
        """Returns the machine's unread messages in send order and empties its inbox.
        Raises KeyError if the machine is not registered."""
        if machine_id not in self._inboxes:
            raise KeyError(machine_id)
        # we hand out the old list and keep a new one, so the caller cannot change the inbox
        messages, self._inboxes[machine_id] = self._inboxes[machine_id], []
        return messages
```

### Part 2

**The idea.** The template is the same for every recipient, so it is parsed once into pieces, each a literal text or
a field name, and every recipient's message is the join of the pieces with its own values.

**`parse_template`** scans the template from left to right and settles each brace on the spot:

- `{{` or `}}` adds one literal brace to the current text and uses up both characters;
- a single `{` must be followed by a field name and then `}`: the text so far becomes a `("text", ...)` piece, the
  name a `("field", name)` piece, and the scan goes on after the `}`. If there is no `}`, or what lies between is not a
  name, the template is malformed;
- a single `}` is malformed;
- any other character is literal text.

Since a doubled brace is consumed before a single one is looked at, `{{pool}} = {pool}` gives the pieces
`("text", "{pool} = ")` and `("field", "pool")`. Python's `str.format_map` is not a shortcut: it renders `{a[0]}`,
`{a!r}` and `{a:>5}` without an error, and it rejects `{0}` only as a positional field and `{a.b}` only when the value
has no attribute `b`; all five are malformed here.

**`send_template`** delivers all or nothing:

1. Parse the template first, so that a malformed one raises `ValueError` even with no recipient.
2. Pick the recipients: `dict.fromkeys(machine_ids)` keeps each id once, at its first occurrence, and the ids that
   are not registered are dropped.
3. Render the message of every recipient, from its fields plus `"id"` mapped to its id, so `{id}` needs no special
   case (no field is named `id`, so none is overwritten). A missing field raises `KeyError` here, before anything is
   delivered.
4. Only then append the messages to the inboxes.

An exception in step 1 or 3 therefore leaves every inbox as it was. In the example, the first `send_template` call
picks `gpu-2` and `gpu-1`, which receive `"gpu-2 in eu-west: drain serve"` and `"gpu-1 in us-east: drain train"`.
In the second, the message of `gpu-1` is rendered, then `cpu-9` raises `KeyError`, and `gpu-1` receives nothing.

**Cost.** A template of length `L` costs $O(L)$ to parse, since each character is scanned a constant number of times.
Then each id costs $O(1)$ on average to deduplicate and look up, and each message costs its length to build.

```python
import re

FIELD_NAME = re.compile(r"[A-Za-z_][A-Za-z0-9_]*")


def parse_template(template: str) -> list[tuple[str, str]]:
    """Splits a template into ("text", literal) and ("field", name) pieces.
    Raises ValueError if the template is malformed."""
    pieces, literal, i = [], [], 0
    while i < len(template):
        if template[i:i + 2] in ("{{", "}}"):
            literal.append(template[i])  # warning: a doubled brace is one literal brace; both characters are used up
            i += 2
        elif template[i] == "{":
            end = template.find("}", i + 1)
            if end == -1 or not FIELD_NAME.fullmatch(template[i + 1:end]):
                raise ValueError(f"malformed placeholder at index {i}")
            if literal:
                pieces.append(("text", "".join(literal)))
                literal = []
            pieces.append(("field", template[i + 1:end]))
            i = end + 1
        elif template[i] == "}":
            raise ValueError(f"lone '}}' at index {i}")
        else:
            literal.append(template[i])
            i += 1
    if literal:
        pieces.append(("text", "".join(literal)))
    return pieces


class TemplateRouter:
    """Part 2: the inboxes of Part 1, plus the fields of every machine."""

    def __init__(self) -> None:
        """A router with no machines."""
        self._inboxes: dict[str, list[str]] = {}
        self._fields: dict[str, dict[str, str]] = {}

    def register(self, machine_id: str, fields: dict[str, str] | None = None) -> bool:
        """As in Part 1; the machine also gets a copy of fields (no fields if fields is None).
        Raises ValueError if fields has a field named id, whether or not the machine is registered."""
        fields = dict(fields or {})  # we copy the fields, so later changes by the caller do not reach the router
        if "id" in fields:
            raise ValueError("no field may be named id")
        if machine_id in self._inboxes:
            return False
        self._inboxes[machine_id], self._fields[machine_id] = [], fields
        return True

    def unregister(self, machine_id: str) -> bool:
        """Removes the machine and discards its unread messages and fields, returning True;
        returns False if the machine is not registered."""
        if machine_id not in self._inboxes:
            return False
        del self._inboxes[machine_id], self._fields[machine_id]
        return True

    def send(self, machine_id: str, message: str) -> bool:
        """Appends message verbatim to the machine's inbox and returns True; returns False and drops
        the message if the machine is not registered."""
        inbox = self._inboxes.get(machine_id)
        if inbox is None:  # warning: an empty inbox is falsy, so we test for None
            return False
        inbox.append(message)
        return True

    def read(self, machine_id: str) -> list[str]:
        """Returns the machine's unread messages in send order and empties its inbox.
        Raises KeyError if the machine is not registered."""
        if machine_id not in self._inboxes:
            raise KeyError(machine_id)
        messages, self._inboxes[machine_id] = self._inboxes[machine_id], []
        return messages

    def send_template(self, machine_ids: list[str], template: str) -> list[str]:
        """Renders the template for every registered machine in machine_ids and appends the result
        to its inbox, once per machine; returns those machines in order of first occurrence.
        Raises ValueError if the template is malformed and KeyError if a recipient lacks a field
        the template names; in both cases no inbox changes."""
        pieces = parse_template(template)  # first the template, so a malformed one fails even with no recipient
        recipients = [m for m in dict.fromkeys(machine_ids) if m in self._inboxes]  # each once, first occurrence first
        # then every message, before anything is delivered, so a missing field leaves every inbox unchanged
        messages = []
        for machine_id in recipients:
            values = {**self._fields[machine_id], "id": machine_id}
            messages.append("".join(values[text] if kind == "field" else text for kind, text in pieces))
        for machine_id, message in zip(recipients, messages):
            self._inboxes[machine_id].append(message)
        return recipients
```

### Follow-ups

- Bounded inboxes: at most `c` unread messages per machine; `send` then refuses, or a `deque(maxlen=c)` drops the oldest.
- Expiry: each message expires `ttl` after it was sent; an inbox is in send order, so `read` pops expired ones in front.
- Named groups: `join(group, machine_id)` and templates sent to a group, kept as insertion-ordered sets of members.
- Acknowledged delivery: `read` moves messages to an in-flight map until `ack(machine_id, seq)`, and requeues them on timeout.

<details>
<summary>Checks (runnable)</summary>

```python
import random
import re


def attempt(fn, *args):
    try:
        return ("ok", fn(*args))
    except (KeyError, ValueError) as exc:
        return ("err", type(exc))


# the examples of the statement
r = MessageRouter()
assert [r.register("build-01"), r.send("build-01", "job 7 queued"), r.register("build-01")] == [True, True, False]
assert [r.send("Build-01", "lost"), r.send("build-01", "")] == [False, True]
assert r.read("build-01") == ["job 7 queued", ""] and r.read("build-01") == []
assert [r.send("build-01", "job 8 queued"), r.unregister("build-01"), r.send("build-01", "late")] == [True, True, False]
assert attempt(r.read, "build-01") == ("err", KeyError)
assert r.register("build-01") is True and r.read("build-01") == []

r = TemplateRouter()
assert r.register("gpu-1", {"zone": "us-east", "pool": "train"}) is True
assert r.register("gpu-2", {"zone": "eu-west", "pool": "serve"}) is True and r.register("cpu-9", {"pool": "batch"})
assert r.send_template(["gpu-2", "tpu-0", "gpu-1", "gpu-2"], "{id} in {zone}: drain {pool}") == ["gpu-2", "gpu-1"]
assert r.read("gpu-1") == ["gpu-1 in us-east: drain train"] and r.read("gpu-2") == ["gpu-2 in eu-west: drain serve"]
assert attempt(r.send_template, ["gpu-1", "cpu-9"], "{id}: {zone}") == ("err", KeyError) and r.read("gpu-1") == []
assert r.send_template(["cpu-9"], "{{pool}} = {pool}") == ["cpu-9"] and r.read("cpu-9") == ["{pool} = batch"]
assert attempt(r.send_template, [], "{pool!r}") == ("err", ValueError)
assert attempt(r.register, "x-1", {"id": "x"}) == ("err", ValueError)

# edge cases
assert attempt(r.register, "gpu-1", {"id": "x"}) == ("err", ValueError)   # also for a registered machine
assert r.send("gpu-1", "{zone}") and r.read("gpu-1") == ["{zone}"]          # send does not render
fields = {"zone": "ap-south"}
r.register("gpu-3", fields)
fields["zone"] = "changed"                                                  # the router keeps its own copy
assert r.send_template(["gpu-3"], "{zone}") == ["gpu-3"] and r.read("gpu-3") == ["ap-south"]
r.send("gpu-3", "a")
mine = r.read("gpu-3")
mine.append("b")                                                            # the list read returns is the caller's
assert r.send("gpu-3", "c") and r.read("gpu-3") == ["c"]
for bad in ["{", "}", "{}", "{0}", "{a.b}", "{a!r}", "{a:>5}", "{a[0]}", "{ a}", "{{a}", "{a}}", "a}b"]:
    assert attempt(parse_template, bad) == ("err", ValueError), bad
assert parse_template("{{{a}}}") == [("text", "{"), ("field", "a"), ("text", "}")]
assert parse_template("") == [] and parse_template("{{}}") == [("text", "{}")]

# a model written from the statement alone: one log of all messages with an unread flag; a template is checked
# with a regular expression, and a well-formed one is filled in by str.format_map, whose syntax includes ours
TOKEN = re.compile(r"\{\{|\}\}|\{[A-Za-z_][A-Za-z0-9_]*\}|[{}]|[^{}]+")


def malformed(template):
    return any(token in ("{", "}") for token in TOKEN.findall(template))


class LogModel:
    def __init__(self):
        self.fields, self.log = {}, []   # log entries: [machine_id, message, unread]

    def register(self, machine_id, fields=None):
        if fields and "id" in fields:
            raise ValueError
        if machine_id in self.fields:
            return False
        self.fields[machine_id] = dict(fields or {})
        return True

    def unregister(self, machine_id):
        if machine_id not in self.fields:
            return False
        self.read(machine_id)
        del self.fields[machine_id]
        return True

    def send(self, machine_id, message):
        if machine_id in self.fields:
            self.log.append([machine_id, message, True])
        return machine_id in self.fields

    def read(self, machine_id):
        if machine_id not in self.fields:
            raise KeyError(machine_id)
        unread = [entry for entry in self.log if entry[0] == machine_id and entry[2]]
        for entry in unread:
            entry[2] = False
        return [entry[1] for entry in unread]

    def send_template(self, machine_ids, template):
        if malformed(template):
            raise ValueError
        recipients = []
        for machine_id in machine_ids:
            if machine_id in self.fields and machine_id not in recipients:
                recipients.append(machine_id)
        messages = [template.format_map({**self.fields[m], "id": m}) for m in recipients]
        for machine_id, message in zip(recipients, messages):
            self.send(machine_id, message)
        return recipients


PIECES = ["{", "}", "{{", "}}", "{id}", "{zone}", "{pool}", "{x}", "{0}", "{zone!r}", " ", "ab", ":"]
rng = random.Random(61)
for _ in range(3000):
    template = "".join(rng.choice(PIECES) for _ in range(rng.randint(0, 6)))
    assert (attempt(parse_template, template)[0] == "err") == malformed(template), template

seen = dict(delivered=0, malformed=0, missing_field=0, skipped_or_repeated=0)
for trial in range(400):
    real, model = (MessageRouter() if trial % 4 == 0 else TemplateRouter()), LogModel()
    ids = ["m1", "m2", "M1", "m3"]
    for _ in range(40):
        op, machine_id = rng.choice(["register", "unregister", "send", "send", "read", "send_template"]), rng.choice(ids)
        if op == "register":
            fields = {k: rng.choice(["a", "b{", ""]) for k in rng.sample(["zone", "pool", "x"], rng.randint(0, 3))}
            if rng.random() < 0.1:
                fields["id"] = "bad"
            args = (machine_id,) if isinstance(real, MessageRouter) else (machine_id, fields)
        elif op == "send":
            args = (machine_id, rng.choice(["", "hi", "{zone}", "a;b|c"]))
        elif op == "send_template" and isinstance(real, TemplateRouter):
            targets = [rng.choice(ids + ["zz"]) for _ in range(rng.randint(0, 4))]
            args = (targets, "".join(rng.choice(PIECES[2:]) for _ in range(rng.randint(0, 3))))
            seen["skipped_or_repeated"] += len(set(targets) & set(model.fields)) < len(targets)
        else:
            op, args = ("read" if op == "send_template" else op), (machine_id,)
        got = attempt(getattr(real, op), *args)
        assert got == attempt(getattr(model, op), *args), (trial, op, args, got)
        if op == "send_template":
            seen["delivered"] += got[0] == "ok" and got[1] != []
            seen["malformed"] += got == ("err", ValueError)
            seen["missing_field"] += got == ("err", KeyError)
    for machine_id in ids:
        assert attempt(real.read, machine_id) == attempt(model.read, machine_id)
print("templates and 400 random runs agree with the model:", seen)
assert min(seen.values()) > 50
```

</details>

</details>
