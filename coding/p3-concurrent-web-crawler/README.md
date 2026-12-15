# Concurrent Web Crawler

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| Type | Priority | Difficulty | Roles | Topics | Format | Round |
| --- | --- | --- | --- | --- | --- | --- |
| Coding | ★★☆☆☆ | Hard | SWE | bfs, simulation, heap, concurrency, threading | 3 parts | Phone screen · Onsite |
<!-- meta:end -->

## Problem

A *web crawler* starts at one page, downloads it, reads the links on it and goes on downloading the pages they
lead to until no new page turns up. Downloading one page is a *fetch*. No network is involved: a dictionary `web`
maps the URL of every page to a `Page`, and a fetch of the page at URL `u` returns `web[u].links`. From Part 2 on,
fetches take time on a simulated integer clock, and the crawl returns its schedule as `Fetch` records.

```python
from typing import NamedTuple


class Page(NamedTuple):
    links: list[str]   # the URLs on the page, in the order they appear
    latency: int = 1   # time units one fetch of the page takes, at least 1 (Parts 2 and 3)
    failures: int = 0  # how many fetches of the page fail before one succeeds (Part 3 only)


class Fetch(NamedTuple):
    start: int         # the time the fetch starts
    end: int           # start + latency of the page
    worker: int        # the worker that runs it, 0 <= worker < n_workers
    url: str           # the page fetched
    ok: bool = True    # False for a fetch that fails (Part 3)
```

- A *URL* is a string such as `https://kb.test/api/auth`. If it contains `#`, the part from the first `#` to the
  end is its *fragment*, which names a place inside a page. The crawler drops the fragment of every URL it reads,
  the start URL included, so `https://kb.test/faq#top` and `https://kb.test/faq` are the same page. Below, a URL
  always means a URL without its fragment.
- The crawl has a *scope*, a string. A URL is *in scope* if it starts with `scope`, and the crawler never fetches
  a page that is not. In every part, a start URL that is not in scope raises `ValueError`.
- A link can carry a fragment, occur more than once on a page, lead out of scope, or lead back to a page seen
  before. The start URL and every in-scope link are keys of `web`.
- A page is *discovered* the first time the crawler meets its URL, as the start URL or as an in-scope link. A
  link to a page already discovered is ignored.

The examples use the web `site` below. In the traces, a path such as `/faq` stands for `https://kb.test/faq`.

```python
site = {
    "https://kb.test/": Page(["https://kb.test/guide", "https://kb.test/api", "https://status.test/",
                              "https://kb.test/guide#setup"]),
    "https://kb.test/guide": Page(["https://kb.test/guide/install", "https://kb.test/faq"], latency=2),
    "https://kb.test/api": Page(["https://kb.test/api/auth", "https://kb.test/faq", "https://kb.test/"],
                                latency=2),
    "https://kb.test/api/auth": Page(["https://kb.test/api/tokens"]),
    "https://kb.test/api/tokens": Page(["https://kb.test/api/auth"]),
    "https://kb.test/faq": Page(["https://kb.test/api#errors"]),
    "https://kb.test/guide/install": Page(["https://kb.test/guide/upgrade"], latency=2),
    "https://kb.test/guide/upgrade": Page(["https://kb.test/guide"]),
    "https://kb.test/admin": Page([]),
    "https://status.test/": Page(["https://kb.test/admin"]),
}
```

### Part 1 — One fetch at a time

The crawler keeps a *queue*, first in first out, of the pages it has discovered but not fetched. At the start
the queue holds the start page, the only page discovered so far. While the queue is not empty, the crawler takes
the page at its front, fetches it and reads its links in order: every in-scope link to a page not yet discovered
discovers that page and appends it to the back of the queue. This is a *breadth-first search* (BFS), and it
fetches every page reachable from the start page through in-scope links exactly once. `crawl` returns the URLs of
the pages in fetch order.

```py
def crawl(start_url: str, web: dict[str, Page], scope: str) -> list[str]:
    """Fetches, one at a time, every page reachable from start_url through in-scope links.
    Returns their URLs in fetch order. Raises ValueError if start_url is not in scope."""
```

Example:

```text
crawl("https://kb.test/", site, "https://kb.test/")
# ["https://kb.test/", "https://kb.test/guide", "https://kb.test/api", "https://kb.test/guide/install",
#  "https://kb.test/faq", "https://kb.test/api/auth", "https://kb.test/guide/upgrade",
#  "https://kb.test/api/tokens"]
# -- /guide#setup is /guide again; https://status.test/ is out of scope, so /admin is never discovered
crawl("https://kb.test/api", site, "https://kb.test/api")
# ["https://kb.test/api", "https://kb.test/api/auth", "https://kb.test/api/tokens"]
crawl("https://kb.test/api", site, "https://kb.test/api/")    # ValueError -- the start URL is out of scope
```

With the start URL `https://kb.test/#top` the first call returns the same list.

### Part 2 — Workers on a simulated clock

Now `n_workers` *workers*, numbered `0` to `n_workers - 1`, fetch pages at the same time, on a clock that shows
integer times and starts at `0`. A worker runs one fetch at a time. Fetching page `p` occupies its worker for
`p.latency` time units, from the *start* of the fetch to its *end*, and the links of `p` are read at the end. A
worker is *free* when it runs no fetch. The queue is the one of Part 1, and a page leaves it when its fetch
starts. The crawler acts at the *event times*, which are time 0 and every time at which some fetch ends. At each
event time it takes two steps:

1. The fetches that end at this time finish one after another, in increasing worker id. For each, the page's
   links are read in order, and every in-scope link to a page not yet discovered discovers it and appends it to
   the queue.
2. As long as the queue is not empty and a worker is free, the free worker with the smallest id takes the page at
   the front of the queue and starts fetching it at this time.

The crawl ends when no fetch runs and the queue is empty. `crawl_concurrent` returns every fetch as
`Fetch(start, end, worker, url)`, ordered by start time and, for equal start times, by worker id.

```py
def crawl_concurrent(start_url: str, web: dict[str, Page], scope: str, n_workers: int) -> list[Fetch]:
    """Crawls with n_workers workers on a simulated clock. Returns every fetch, ordered by start time,
    then worker id. Raises ValueError if n_workers < 1 or start_url is not in scope."""
```

Example with three workers. In the trace, `w1 /api` means worker 1 and the page `/api`, and `q:` shows the queue
after the line.

```text
crawl_concurrent("https://kb.test/", site, "https://kb.test/", 3)
t=0  start w0 /                                       q: -     # workers 1 and 2 stay free
t=1  end   w0 /                                       q: /guide /api
     start w0 /guide, w1 /api                         q: -
t=3  end   w0 /guide                                  q: /guide/install /faq    # two fetches end: worker 0 first
     end   w1 /api                                    q: /guide/install /faq /api/auth
     start w0 /guide/install, w1 /faq, w2 /api/auth   q: -     # worker 1, freed just now, comes before worker 2
t=4  end   w1 /faq, w2 /api/auth                      q: /api/tokens
     start w1 /api/tokens                             q: -     # found before /guide/upgrade, unlike in Part 1
t=5  end   w0 /guide/install, w1 /api/tokens          q: /guide/upgrade
     start w0 /guide/upgrade                          q: -
t=6  end   w0 /guide/upgrade                          q: -     # nothing runs and the queue is empty
```

The result lists the eight fetches in this order:

```text
[Fetch(0, 1, 0, "https://kb.test/"),            Fetch(1, 3, 0, "https://kb.test/guide"),
 Fetch(1, 3, 1, "https://kb.test/api"),         Fetch(3, 5, 0, "https://kb.test/guide/install"),
 Fetch(3, 4, 1, "https://kb.test/faq"),         Fetch(3, 4, 2, "https://kb.test/api/auth"),
 Fetch(4, 5, 1, "https://kb.test/api/tokens"),  Fetch(5, 6, 0, "https://kb.test/guide/upgrade")]
```

### Part 3 — Failed fetches and retries

A fetch can now fail. The first `failures` fetches of a page fail and the later ones succeed. A failed fetch keeps
its worker busy for the page's latency like any other and gives no links. A page is fetched at most
`max_attempts` times. When its `k`-th fetch fails, ending at time `t`:

- if `k < max_attempts`, the page *waits* and goes back to the queue at time `t + backoff * 2**(k - 1)`, so the
  waits are `backoff`, `2 * backoff`, `4 * backoff` and so on (*exponential backoff*);
- otherwise the crawler *gives up* the page and never fetches it again.

A waiting or given-up page stays discovered, so links to it are still ignored. The event times are now time 0 and
every time at which a fetch or a wait ends. In step 1, after the fetches that end at this time have finished, the
pages whose wait ends at this time are appended to the queue, ordered by the time at which their failed fetch
ended and then by the id of the worker that ran it. Step 2 is unchanged. The crawl ends when no fetch runs, the
queue is empty and no page waits. `crawl_with_retries` returns every fetch in the order of Part 2, a failed one
with `ok=False`.

```py
def crawl_with_retries(start_url: str, web: dict[str, Page], scope: str, n_workers: int,
                       max_attempts: int, backoff: int) -> list[Fetch]:
    """Crawls as in Part 2, but the first page.failures fetches of a page fail. A page is fetched at most
    max_attempts times; after its k-th failed fetch it rejoins the queue backoff * 2**(k - 1) time units
    later. Returns every fetch, a failed one with ok=False, ordered by start time, then worker id.
    Raises ValueError if n_workers, max_attempts or backoff is below 1, or if start_url is not in scope."""
```

Example with two workers, where `/api` fails once and `/faq` five times:

```text
flaky = site | {"https://kb.test/api": site["https://kb.test/api"]._replace(failures=1),
                "https://kb.test/faq": site["https://kb.test/faq"]._replace(failures=5)}
crawl_with_retries("https://kb.test/", flaky, "https://kb.test/", 2, max_attempts=3, backoff=2)
t=0   start w0 /                          q: -
t=1   end   w0 /                          q: /guide /api
      start w0 /guide, w1 /api            q: -
t=3   end   w0 /guide                     q: /guide/install /faq
      fail  w1 /api                       q: /guide/install /faq    # 1st failure: back at 3 + 2 = 5
      start w0 /guide/install, w1 /faq    q: -
t=4   fail  w1 /faq                       q: -                      # 1st failure: back at 4 + 2 = 6
t=5   end   w0 /guide/install             q: /guide/upgrade
      back  /api                          q: /guide/upgrade /api    # after the fetch that ends at 5
      start w0 /guide/upgrade, w1 /api    q: -                      # this time /api succeeds
t=6   end   w0 /guide/upgrade             q: -
      back  /faq                          q: /faq
      start w0 /faq                       q: -
t=7   fail  w0 /faq                       q: -                      # 2nd failure: back at 7 + 4 = 11
      end   w1 /api                       q: /api/auth              # /faq is discovered: its link is ignored
      start w0 /api/auth                  q: -
t=8   end   w0 /api/auth                  q: /api/tokens
      start w0 /api/tokens                q: -
t=9   end   w0 /api/tokens                q: -                      # nothing runs until /faq is back
t=11  back  /faq                          q: /faq
      start w0 /faq                       q: -
t=12  fail  w0 /faq                       q: -                      # 3rd failure: /faq is given up
```

The result holds the eleven fetches of the trace in the order of their start lines, from
`Fetch(0, 1, 0, "https://kb.test/")` to `Fetch(11, 12, 0, "https://kb.test/faq", ok=False)`, with `ok=False` for
the four failed ones.

## Reference solution

<details>
<summary>Show the reference solution</summary>

Worth confirming before coding: which links to follow (a URL prefix as here, or the same host, which is the
prefix `scheme://host/`) and whether `page#a` and `page#b` are one page; and what the concurrent crawl returns.
With real threads only the set of pages is determined, so a fixed order or schedule, as in Parts 2 and 3, means
simulating time, which in turn needs a rule for events that happen at the same moment.

### Part 1

A FIFO queue hands out the pages in discovery order, which is breadth-first order. The one trap is when to mark
a page as discovered: on entering the queue, not on being fetched, or a page that two fetched pages link to
enters the queue twice. Every page is fetched once and every link is read once, so the crawl takes $O(P + L)$ set
and dictionary operations for $P$ pages and $L$ links, each on one URL.

```python
from collections import deque


def crawl(start_url: str, web: dict[str, Page], scope: str) -> list[str]:
    """Fetches, one at a time, every page reachable from start_url through in-scope links.
    Returns their URLs in fetch order. Raises ValueError if start_url is not in scope."""
    # a FIFO queue hands out the pages in discovery order: a breadth-first search
    # a page is marked when it enters the queue, so it enters once and is fetched once
    start = start_url.partition("#")[0]  # warning: the start URL can carry a fragment too
    if not start.startswith(scope):
        raise ValueError(f"start URL {start_url!r} is not in scope {scope!r}")
    discovered = {start}
    queue = deque([start])
    ans = []
    while queue:
        url = queue.popleft()
        ans.append(url)
        for link in web[url].links:
            link = link.partition("#")[0]  # we drop the fragment before comparing
            if link.startswith(scope) and link not in discovered:
                discovered.add(link)  # warning: mark on entering the queue, not on fetching, or a page is queued twice
                queue.append(link)
    return ans
```

### Part 2

**Discrete-event simulation.** Workers start fetches only at time 0 and right after fetches end, so between two
times at which fetches end nothing changes, and the clock `now` jumps from one end time to the next.

**Two heaps** hold the state:

- `running` holds the running fetches as `(end, worker, url)`: its top is the next fetch to end, and fetches that
  end together come off in increasing worker id, the order step 1 needs;
- `free` holds the ids of the free workers: its top is the smallest free id, the worker step 2 serves first.

**The loop.** Each pass does three things:

1. Step 2 at `now`: while the queue is not empty and a worker is free, the smallest free id takes the page at the
   front of the queue, and the fetch goes into the result and onto `running`.
2. If no fetch runs, the crawl is over. The queue is then empty too, since a page left in it would have found a
   free worker; an empty queue alone is not the end, because a running fetch can still add pages.
3. The clock moves to the top of `running`, and step 1 finishes every fetch that ends at that time: it frees the
   worker and reads the links.

Time 0 has nothing to finish, so every time gets step 1 before step 2.

**Why the hand-out waits.** Step 2 must wait until every fetch that ends at this time has finished, because a
worker freed by a later finish can have a smaller id than a worker that was already free, and it must come first.
At time 3 in the example, handing out right after worker 0's finish would give `/faq` to worker 2; waiting for
worker 1's finish gives it to worker 1, as required.

**Order and cost.** Appending each fetch when it starts gives the result in the required order, since the clock
only moves forward and free workers leave their heap smallest first. With one worker the loop is the BFS of
Part 1. A fetch costs $O(\log W)$ heap work for $W$ workers, so the crawl takes $O(P \log W + L)$ time.

```python
import heapq
from collections import deque


def crawl_concurrent(start_url: str, web: dict[str, Page], scope: str, n_workers: int) -> list[Fetch]:
    """Crawls with n_workers workers on a simulated clock. Returns every fetch, ordered by start time,
    then worker id. Raises ValueError if n_workers < 1 or start_url is not in scope."""
    # nothing changes between two times at which fetches end, so the clock jumps from one end time to the next
    # running fetches wait in a heap keyed by (end, worker): the next to end on top, ties in worker order
    # free workers wait in a heap of ids: the smallest free id on top
    start = start_url.partition("#")[0]
    if n_workers < 1:
        raise ValueError("n_workers must be at least 1")
    if not start.startswith(scope):
        raise ValueError(f"start URL {start_url!r} is not in scope {scope!r}")
    discovered = {start}
    queue = deque([start])
    free = list(range(n_workers))  # sorted, so already a heap
    running = []  # heap of (end, worker, url)
    ans = []
    now = 0
    while True:
        # step 2: free workers, smallest id first, take pages from the front of the queue
        while queue and free:
            worker, url = heapq.heappop(free), queue.popleft()
            ans.append(Fetch(now, now + web[url].latency, worker, url))  # starts come in (time, worker) order
            heapq.heappush(running, (now + web[url].latency, worker, url))
        if not running:
            return ans  # warning: only now; an empty queue is not the end while a fetch can still add pages
        # step 1 at the next end time: the fetches that end then finish in increasing worker id
        now = running[0][0]
        while running and running[0][0] == now:  # warning: all before step 2, a worker freed now may have the smallest id
            _, worker, url = heapq.heappop(running)
            heapq.heappush(free, worker)
            for link in web[url].links:
                link = link.partition("#")[0]
                if link.startswith(scope) and link not in discovered:
                    discovered.add(link)
                    queue.append(link)
```

### Part 3

**A second kind of event.** A failed fetch makes its page wait, and the end of a wait is a new kind of event. It
can fall at a time at which no fetch ends, even while every worker is free (from time 9 to 11 in the example), so
a third heap, `waiting`, holds the waiting pages, and the clock now jumps to the earlier of the tops of `running`
and `waiting`. The crawl ends only when no fetch runs and no page waits; the queue is then empty, as in Part 2.

**The order within a time.** Step 1 first finishes the fetches that end at this time, and only then moves the
pages whose wait ends at this time to the queue. They come off `waiting` in the order of its key,
`(end of the wait, end of the failed fetch, worker)`, which for equal wait ends is the order in which the
statement appends them. Step 2 is the one of Part 2.

**Which fetches fail.** `n_attempts[url]` counts the fetches of a page started so far. A page is fetched again only
after its previous fetch failed, so the `k`-th fetch comes after `k - 1` failures, and it fails exactly when
`k <= failures`: the outcome is fixed when the fetch starts. While a fetch runs, its page is neither in the queue
nor waiting, so `n_attempts[url]` is still `k` when the fetch ends; a failure then waits `backoff * 2**(k - 1)`
if `k < max_attempts`, and otherwise the page is given up.

**Discovered stays discovered.** A waiting or given-up page stays in `discovered`, which is what makes later links
to it ignored, such as the link from `/api` to the waiting `/faq` at time 7 in the example.

**Cost.** Every fetch costs a constant number of pushes and pops, on heaps that hold at most $W$ workers or $P$
pages, and the links of a page are read only once, after its successful fetch. With $A$ fetches in all, at most
`max_attempts` per page, the crawl takes $O(A \log(W + P) + L)$ time.

```python
import heapq
from collections import deque


def crawl_with_retries(start_url: str, web: dict[str, Page], scope: str, n_workers: int,
                       max_attempts: int, backoff: int) -> list[Fetch]:
    """Crawls as in Part 2, but the first page.failures fetches of a page fail. A page is fetched at most
    max_attempts times; after its k-th failed fetch it rejoins the queue backoff * 2**(k - 1) time units
    later. Returns every fetch, a failed one with ok=False, ordered by start time, then worker id.
    Raises ValueError if n_workers, max_attempts or backoff is below 1, or if start_url is not in scope."""
    # a retry is a second kind of event: the page rejoins the queue when its wait ends,
    # possibly while no fetch runs at all, so the clock jumps to the earlier top of two heaps
    start = start_url.partition("#")[0]
    if min(n_workers, max_attempts, backoff) < 1:
        raise ValueError("n_workers, max_attempts and backoff must be at least 1")
    if not start.startswith(scope):
        raise ValueError(f"start URL {start_url!r} is not in scope {scope!r}")
    discovered = {start}
    queue = deque([start])
    free = list(range(n_workers))
    running = []  # heap of (end, worker, fetch)
    waiting = []  # heap of (end of the wait, end of the failed fetch, worker, url)
    n_attempts = {}  # url -> fetches started so far
    ans = []
    now = 0
    while True:
        # step 2 as in Part 2; a fetch fails while the page has failed fewer than page.failures times
        while queue and free:
            worker, url = heapq.heappop(free), queue.popleft()
            n_attempts[url] = n_attempts.get(url, 0) + 1
            fetch = Fetch(now, now + web[url].latency, worker, url, ok=n_attempts[url] > web[url].failures)
            ans.append(fetch)
            heapq.heappush(running, (fetch.end, worker, fetch))
        if not running and not waiting:
            return ans  # warning: a waiting page keeps the crawl alive even when every worker is free
        now = min(heap[0][0] for heap in (running, waiting) if heap)
        # step 1: first the fetches that end now, in increasing worker id
        while running and running[0][0] == now:
            _, worker, fetch = heapq.heappop(running)
            heapq.heappush(free, worker)
            k = n_attempts[fetch.url]  # every earlier fetch of the page failed, so a failure now is the k-th
            if fetch.ok:
                for link in web[fetch.url].links:
                    link = link.partition("#")[0]
                    if link.startswith(scope) and link not in discovered:  # a waiting or given-up page stays discovered
                        discovered.add(link)
                        queue.append(link)
            elif k < max_attempts:
                # the key orders equal wake times by the end of the failed fetch, then by worker
                heapq.heappush(waiting, (now + backoff * 2 ** (k - 1), now, worker, fetch.url))
            # otherwise the page is given up: discovered forever, never queued again
        # then the pages whose wait ends now rejoin the queue
        while waiting and waiting[0][0] == now:  # warning: after the fetches that end now, not before
            queue.append(heapq.heappop(waiting)[3])
```

### Real threads

**The coordinator.** With real threads the clock is real, and only the set of pages is fixed. The code below keeps
the shape of Part 2. The calling thread is a *coordinator* that alone owns `discovered`, the queue and the result,
and a `ThreadPoolExecutor` with `n_workers` threads runs nothing but `fetch`; since one thread touches the shared
state, no lock is needed.

**Waiting for fetches.** `concurrent.futures.wait(..., return_when=FIRST_COMPLETED)` takes the place of the heap:
it blocks until at least one fetch is done. The coordinator then reads the links of every finished fetch and
submits more fetches, never more than `n_workers` at once; `running` maps each submitted future to its URL.

**Ending and errors.** The crawl is over when the queue is empty *and* no fetch is running, since a running fetch
can still add pages; leaving the `with` block then shuts the pool down and joins its threads. An exception raised
by `fetch` comes out of `future.result()`, and the `with` block waits for the fetches still running before it
passes the exception on; the retries of Part 3 would catch it there and submit the page again after its wait.

```python
from collections import deque
from concurrent.futures import FIRST_COMPLETED, ThreadPoolExecutor, wait
from typing import Callable


def crawl_threaded(start_url: str, fetch: Callable[[str], list[str]], scope: str, n_workers: int) -> list[str]:
    """Part 1's crawl with n_workers threads; fetch(url) blocks and returns the links of the page.
    Returns the URLs of the fetched pages, in an order that varies from run to run."""
    # this thread alone touches discovered, queue and ans; pool threads only run fetch(), so no lock
    # wait(FIRST_COMPLETED) plays the part of Part 2's heap: the real clock decides which fetch ends first
    start = start_url.partition("#")[0]
    if n_workers < 1:
        raise ValueError("n_workers must be at least 1")
    if not start.startswith(scope):
        raise ValueError(f"start URL {start_url!r} is not in scope {scope!r}")
    discovered = {start}
    queue = deque([start])
    running = {}  # future -> url, at most n_workers of them
    ans = []
    with ThreadPoolExecutor(max_workers=n_workers) as pool:  # leaving the block joins the threads
        while queue or running:  # warning: not "while queue", a running fetch can still add pages
            while queue and len(running) < n_workers:
                url = queue.popleft()
                running[pool.submit(fetch, url)] = url
            done, _ = wait(running, return_when=FIRST_COMPLETED)
            for future in done:
                url = running.pop(future)
                ans.append(url)
                for link in future.result():  # warning: re-raises an exception of fetch in this thread
                    link = link.partition("#")[0]
                    if link.startswith(scope) and link not in discovered:
                        discovered.add(link)
                        queue.append(link)
    return ans
```

**The other common design** gives each of `n_workers` long-lived threads the whole loop over a shared
`queue.Queue`: take a URL, fetch it, add its new links. The test `link not in discovered` and the `add` must then
sit under one `threading.Lock`, or two threads can both find a page new and fetch it twice.

**Stopping** is the subtle part of that design: a thread that finds the queue empty cannot stop, because a fetch
running on another thread may still add pages. The usual answer counts unfinished pages instead of looking at the
queue:

- each thread calls `task_done()` once it has put a page's new links in the queue, so the count of unfinished
  pages cannot reach zero while a page may still add links;
- the main thread blocks in `queue.join()`, which returns when every page ever put in the queue is done, then puts
  one sentinel `None` per thread and joins them, and a thread exits when it takes a sentinel;
- `task_done()` belongs in a `finally` block, or a fetch that raises leaves `join()` waiting forever.

### Follow-ups

- A maximum depth: one worker discovers every page along a shortest path, several need not, so an exact limit lowers a page's depth when a shorter path turns up and passes the change on to the links the page has already given.
- URL normalisation beyond fragments: resolve relative links with `urllib.parse.urljoin`, lower-case the scheme and host, drop default ports and collapse `/a/../b`, all before the `discovered` check.
- Millions of pages: `discovered` becomes a Bloom filter (a false positive skips a page) or a key-value store, the queue moves to disk, and several machines split the URLs by a hash of the host.
- `asyncio` instead of threads: `n_workers` tasks consume an `asyncio.Queue`, with the same `join()` before cancelling the tasks.
- Retries in production add random jitter to each wait, so that pages that failed together do not retry together, and never retry a permanent error such as HTTP 404.

<details>
<summary>Checks (runnable)</summary>

```python
import random
import threading
from concurrent.futures import Future


def expect_value_error(fn, *args):
    try:
        fn(*args)
    except ValueError:
        return
    raise AssertionError("expected ValueError")


def urls(paths):
    return ["https://kb.test" + path for path in paths]


# --- the examples of the statement ---
assert crawl("https://kb.test/", site, "https://kb.test/") == urls(
    ["/", "/guide", "/api", "/guide/install", "/faq", "/api/auth", "/guide/upgrade", "/api/tokens"])
assert crawl("https://kb.test/#top", site, "https://kb.test/") == crawl("https://kb.test/", site, "https://kb.test/")
assert crawl("https://kb.test/api", site, "https://kb.test/api") == urls(["/api", "/api/auth", "/api/tokens"])
expect_value_error(crawl, "https://kb.test/api", site, "https://kb.test/api/")

assert crawl_concurrent("https://kb.test/", site, "https://kb.test/", 3) == [
    Fetch(0, 1, 0, "https://kb.test/"), Fetch(1, 3, 0, "https://kb.test/guide"),
    Fetch(1, 3, 1, "https://kb.test/api"), Fetch(3, 5, 0, "https://kb.test/guide/install"),
    Fetch(3, 4, 1, "https://kb.test/faq"), Fetch(3, 4, 2, "https://kb.test/api/auth"),
    Fetch(4, 5, 1, "https://kb.test/api/tokens"), Fetch(5, 6, 0, "https://kb.test/guide/upgrade")]

flaky = site | {"https://kb.test/api": site["https://kb.test/api"]._replace(failures=1),
                "https://kb.test/faq": site["https://kb.test/faq"]._replace(failures=5)}
assert crawl_with_retries("https://kb.test/", flaky, "https://kb.test/", 2, 3, 2) == [
    Fetch(0, 1, 0, "https://kb.test/"), Fetch(1, 3, 0, "https://kb.test/guide"),
    Fetch(1, 3, 1, "https://kb.test/api", ok=False), Fetch(3, 5, 0, "https://kb.test/guide/install"),
    Fetch(3, 4, 1, "https://kb.test/faq", ok=False), Fetch(5, 6, 0, "https://kb.test/guide/upgrade"),
    Fetch(5, 7, 1, "https://kb.test/api"), Fetch(6, 7, 0, "https://kb.test/faq", ok=False),
    Fetch(7, 8, 0, "https://kb.test/api/auth"), Fetch(8, 9, 0, "https://kb.test/api/tokens"),
    Fetch(11, 12, 0, "https://kb.test/faq", ok=False)]

# --- edge cases ---
lonely = {"https://kb.test/": Page(["https://kb.test/#top", "https://kb.test/"], latency=5)}
assert crawl("https://kb.test/", lonely, "https://kb.test/") == ["https://kb.test/"]
assert crawl_concurrent("https://kb.test/", lonely, "https://kb.test/", 4) == [Fetch(0, 5, 0, "https://kb.test/")]
assert crawl("https://status.test/", site, "") == ["https://status.test/", "https://kb.test/admin"]
for bad in (0, -1):
    expect_value_error(crawl_concurrent, "https://kb.test/", site, "https://kb.test/", bad)
    expect_value_error(crawl_with_retries, "https://kb.test/", site, "https://kb.test/", bad, 3, 2)
    expect_value_error(crawl_with_retries, "https://kb.test/", site, "https://kb.test/", 2, bad, 2)
    expect_value_error(crawl_with_retries, "https://kb.test/", site, "https://kb.test/", 2, 3, bad)
    expect_value_error(crawl_threaded, "https://kb.test/", lambda url: site[url].links, "https://kb.test/", bad)
expect_value_error(crawl_concurrent, "https://status.test/", site, "https://kb.test/", 2)
expect_value_error(crawl_with_retries, "https://status.test/", site, "https://kb.test/", 2, 3, 2)
broken = {"https://kb.test/": Page(["https://kb.test/a"], failures=1), "https://kb.test/a": Page([])}
assert crawl_with_retries("https://kb.test/", broken, "https://kb.test/", 3, 1, 9) == [
    Fetch(0, 1, 0, "https://kb.test/", ok=False)]  # one attempt only: the start page is given up at once


# --- models written from the statement alone ---
def crawl_by_levels(start_url, web, scope):
    """Part 1: the pages discovered from one level of the search form the next level."""
    order = level = [start_url.split("#")[0]]
    while level:
        new = []
        for url in level:
            for link in web[url].links:
                u = link.split("#")[0]
                if u.startswith(scope) and u not in order + new:
                    new.append(u)
        order, level = order + new, new
    return order


def crawl_by_ticks(start_url, web, scope, n_workers, max_attempts, backoff):
    """Parts 2 and 3: the clock moves one unit at a time, and every list is scanned at every tick."""
    start = start_url.split("#")[0]
    discovered, queue, waits, tries, log = [start], [start], [], {}, []
    busy = [None] * n_workers  # the fetch each worker runs, or None
    t = 0
    while True:
        for w in range(n_workers):  # the fetches that end at t, in worker order
            f = busy[w]
            if f is not None and f.end == t:
                busy[w] = None
                if f.ok:
                    for link in web[f.url].links:
                        u = link.split("#")[0]
                        if u.startswith(scope) and u not in discovered:
                            discovered.append(u)
                            queue.append(u)
                elif tries[f.url] < max_attempts:
                    waits.append((t + backoff * 2 ** (tries[f.url] - 1), t, w, f.url))
        for wake in sorted(x for x in waits if x[0] == t):  # then the waits that end at t
            queue.append(wake[3])
        waits = [x for x in waits if x[0] != t]
        for w in range(n_workers):  # then the free workers, by id
            if busy[w] is None and queue:
                u = queue.pop(0)
                tries[u] = tries.get(u, 0) + 1
                busy[w] = Fetch(t, t + web[u].latency, w, u, tries[u] > web[u].failures)
                log.append(busy[w])
        if not queue and not waits and all(f is None for f in busy):
            return log
        t += 1


def random_case(rng):
    """A small random web: links with and without fragments, repeated links, cycles, two sites."""
    pages = [rng.choice(["https://r.test/"] * 4 + ["https://r.test/a/", "https://s.test/"]) + "p%d" % i
             for i in range(rng.randint(1, 12))]
    web = {url: Page([rng.choice(pages) + rng.choice(["", "", "#x"]) for _ in range(rng.randint(0, 4))],
                     rng.randint(1, 4), rng.choice([0, 0, 1, 2, 5])) for url in pages}
    scope = rng.choice(["https://r.test/", "https://r.test/a", "", "https://s.test/"])
    in_scope = [url for url in pages if url.startswith(scope)] or [pages[0]]
    scope = scope if in_scope[0].startswith(scope) else ""
    return web, rng.choice(in_scope) + rng.choice(["", "#top"]), scope


rng = random.Random(2026)
seen = dict(order_differs=0, retried=0, given_up=0, same_wake=0)
for trial in range(600):
    web, start, scope = random_case(rng)
    reliable = {url: page._replace(failures=0) for url, page in web.items()}
    order = crawl(start, web, scope)
    assert order == crawl_by_levels(start, web, scope)
    assert all(url.startswith(scope) for url in order) and len(set(order)) == len(order)
    for n_workers in (1, 2, 3, 5):
        log = crawl_concurrent(start, web, scope, n_workers)
        assert log == crawl_by_ticks(start, reliable, scope, n_workers, 1, 1), (trial, n_workers)
        assert sorted(f.url for f in log) == sorted(order)  # the same pages, each fetched once
        assert all(sum(f.start <= t < f.end for f in log) <= n_workers for t in range(log[-1].end + 1))
        if n_workers == 1:
            assert [f.url for f in log] == order
        seen["order_differs"] += [f.url for f in log] != order
        for max_attempts, backoff in ((1, 1), (2, 1), (3, 2), (4, 1)):
            log3 = crawl_with_retries(start, web, scope, n_workers, max_attempts, backoff)
            assert log3 == crawl_by_ticks(start, web, scope, n_workers, max_attempts, backoff)
            assert crawl_with_retries(start, reliable, scope, n_workers, max_attempts, backoff) == log
            for url in {f.url for f in log3}:
                mine = [f for f in log3 if f.url == url]
                assert len(mine) == min(web[url].failures + 1, max_attempts)
                assert [f.ok for f in mine] == [i >= web[url].failures for i in range(len(mine))]
                seen["retried"] += len(mine) > 1
                seen["given_up"] += not mine[-1].ok
            wakes = [f.end + backoff * 2 ** (i - 1) for url in {f.url for f in log3}
                     for i, f in enumerate([g for g in log3 if g.url == url], 1) if not f.ok and i < max_attempts]
            seen["same_wake"] += len(wakes) != len(set(wakes))
print("random webs agree with the models:", seen)
assert min(seen.values()) > 50


# --- real threads: only the set of pages is fixed, so the checks compare sorted lists and count the calls ---
class ReplayPool:
    """Stands in for ThreadPoolExecutor: submit only records the fetch, and replay_wait runs one of them."""

    def __init__(self, max_workers):
        self.max_workers = max_workers

    def __enter__(self):
        return self

    def __exit__(self, *exc):
        return False

    def submit(self, fn, url):
        future = Future()
        future.url, future.cap, future.run = url, self.max_workers, lambda: future.set_result(fn(url))
        return future


def replay_wait(futures, return_when):
    # one fetch completes per call, picked by a seeded generator, so any completion order can come up
    pending = sorted(futures, key=lambda future: future.url)  # each page is fetched once, so urls differ
    assert return_when == FIRST_COMPLETED and len(pending) <= pending[0].cap
    chosen = order_rng.choice(pending)
    chosen.run()
    return {chosen}, set(pending) - {chosen}


for trial in range(60):
    web, start, scope = random_case(rng)
    expected = sorted(crawl(start, web, scope))
    calls, lock = [], threading.Lock()

    def counting_fetch(url):
        with lock:
            calls.append(url)
        return web[url].links

    for n_workers in (1, 3, 8):
        calls.clear()
        assert sorted(crawl_threaded(start, counting_fetch, scope, n_workers)) == sorted(calls) == expected
    real_pool, real_wait = ThreadPoolExecutor, wait
    ThreadPoolExecutor, wait = ReplayPool, replay_wait  # crawl_threaded reads both names at call time
    try:
        for n_workers in (2, 4):
            order_rng = random.Random(trial * 10 + n_workers)
            calls.clear()
            assert sorted(crawl_threaded(start, counting_fetch, scope, n_workers)) == sorted(calls) == expected
    finally:
        ThreadPoolExecutor, wait = real_pool, real_wait
print("all checks passed")
```

</details>

</details>
