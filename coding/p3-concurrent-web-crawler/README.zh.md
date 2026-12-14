# 并发网页爬虫

[English](README.md) · [中文](README.zh.md)

<!-- meta:begin -->
| 题型 | 优先级 | 难度 | 岗位 | 考点 | 形式 | 轮次 |
| --- | --- | --- | --- | --- | --- | --- |
| 编程 | ★★☆☆☆ | 困难 | SWE | bfs, simulation, heap, concurrency, threading | 3 个部分 | 电话面 · 现场面 |
<!-- meta:end -->

## 题目

*网页爬虫*（web crawler）从一个页面出发：下载它，读出上面的链接，再去下载这些链接指向的页面，直到不再出现新页面为止。下载一个页面叫作一次*抓取*（fetch）。本题不涉及网络：字典 `web` 把每个页面的 URL 映射到一个 `Page`，抓取 URL 为 `u` 的页面，得到的就是 `web[u].links`。从 Part 2 起，抓取要在一个模拟的整数时钟上花费时间，爬虫以 `Fetch` 记录的形式返回抓取的时间表。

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

- *URL* 是形如 `https://kb.test/api/auth` 的字符串。如果其中含有 `#`，从第一个 `#` 到末尾的部分叫作它的*片段*（fragment），指向页面内部的某个位置。爬虫读到的每个 URL 都先去掉片段，起始 URL 也不例外，所以 `https://kb.test/faq#top` 和 `https://kb.test/faq` 是同一个页面。下文说到 URL，都指去掉片段之后的 URL。
- 每次爬取有一个*范围*（scope），它是一个字符串。以 `scope` 开头的 URL 称为*在范围内*（in scope），爬虫从不抓取不在范围内的页面。每个 Part 中，起始 URL 不在范围内时都抛出 `ValueError`。
- 链接可以带片段，可以在同一页面上出现多次，可以指向范围外，也可以指回之前见过的页面。起始 URL 和每个在范围内的链接都是 `web` 的键。
- 爬虫第一次遇到某个页面的 URL 时，这个页面就变为*已发现*（discovered）；遇到的方式可以是起始 URL，也可以是在范围内的链接。指向已发现页面的链接一律忽略。

示例使用下面的 `site`。在示例的轨迹里，`/faq` 这样的路径代表 `https://kb.test/faq`。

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

<details>
<summary>English Original</summary>

A *web crawler* starts at one page, downloads it, reads the links on it and goes on downloading the pages they
lead to until no new page turns up. Downloading one page is a *fetch*. No network is involved: a dictionary `web`
maps the URL of every page to a `Page`, and a fetch of the page at URL `u` returns `web[u].links`. From Part 2 on,
fetches take time on a simulated integer clock, and the crawl returns its schedule as `Fetch` records.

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

</details>

### Part 1 —— 一次抓一个页面

爬虫维护一个先进先出的*队列*（queue），里面是已发现但还没有抓取的页面。开始时，队列里只有起始页面，它也是目前唯一已发现的页面。只要队列不空，爬虫就取出队首的页面，抓取它，并按顺序读它的链接：每个在范围内、并且指向尚未发现页面的链接，都让这个页面变为已发现，并把它追加到队尾。这就是*广度优先搜索*（breadth-first search，BFS）。从起始页面出发、经由在范围内的链接能到达的每个页面，都恰好抓取一次。`crawl` 按抓取顺序返回这些页面的 URL；起始 URL 不在范围内时抛出 `ValueError`。

```py
def crawl(start_url: str, web: dict[str, Page], scope: str) -> list[str]:
    """Fetches, one at a time, every page reachable from start_url through in-scope links.
    Returns their URLs in fetch order. Raises ValueError if start_url is not in scope."""
```

示例：

```text
crawl("https://kb.test/", site, "https://kb.test/")
# ["https://kb.test/", "https://kb.test/guide", "https://kb.test/api", "https://kb.test/guide/install",
#  "https://kb.test/faq", "https://kb.test/api/auth", "https://kb.test/guide/upgrade",
#  "https://kb.test/api/tokens"]
# /guide#setup 还是 /guide；https://status.test/ 不在范围内，所以爬虫始终发现不了 /admin
crawl("https://kb.test/api", site, "https://kb.test/api")
# ["https://kb.test/api", "https://kb.test/api/auth", "https://kb.test/api/tokens"]
crawl("https://kb.test/api", site, "https://kb.test/api/")    # ValueError：起始 URL 不在范围内
```

起始 URL 换成 `https://kb.test/#top` 时，第一次调用返回同样的列表。

<details>
<summary>English Original</summary>

The crawler keeps a *queue*, first in first out, of the pages it has discovered but not fetched. At the start
the queue holds the start page, the only page discovered so far. While the queue is not empty, the crawler takes
the page at its front, fetches it and reads its links in order: every in-scope link to a page not yet discovered
discovers that page and appends it to the back of the queue. This is a *breadth-first search* (BFS), and it
fetches every page reachable from the start page through in-scope links exactly once. `crawl` returns the URLs of
the pages in fetch order.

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

</details>

### Part 2 —— 模拟时钟上的多个 worker

现在有 `n_workers` 个 *worker* 同时抓取页面，编号从 `0` 到 `n_workers - 1`。时钟显示整数时刻，从 `0` 开始。规则如下：

- 一个 worker 同一时间只运行一次抓取。抓取页面 `p` 会占用 worker `p.latency` 个时间单位，从这次抓取的*开始*（start）到它的*结束*（end）；`p` 的链接在结束时读取。
- 没有在运行抓取的 worker 是*空闲*（free）的。
- 队列和 Part 1 相同。页面在它的抓取开始时离开队列。
- 爬虫在*事件时刻*（event time）行动。事件时刻是时刻 0，以及有抓取结束的每个时刻。

在每个事件时刻，爬虫依次执行两步：

1. 在这个时刻结束的抓取按 worker id 从小到大逐个完成。每完成一个，就按顺序读取页面的链接：每个在范围内、并且指向尚未发现页面的链接，都让该页面变为已发现，并把它追加到队列末尾。
2. 只要队列不空并且有空闲的 worker，就由 id 最小的空闲 worker 取走队首页面，并在这个时刻开始抓取它。

没有抓取在运行、并且队列为空时，爬取结束。`crawl_concurrent` 以 `Fetch(start, end, worker, url)` 的形式返回所有抓取，按开始时刻排序；开始时刻相同的，按 worker id 排序。`n_workers < 1` 或起始 URL 不在范围内时，抛出 `ValueError`。

```py
def crawl_concurrent(start_url: str, web: dict[str, Page], scope: str, n_workers: int) -> list[Fetch]:
    """Crawls with n_workers workers on a simulated clock. Returns every fetch, ordered by start time,
    then worker id. Raises ValueError if n_workers < 1 or start_url is not in scope."""
```

示例使用三个 worker。轨迹中，`w1 /api` 表示 worker 1 和页面 `/api`，`q:` 列出这一行之后的队列。

```text
crawl_concurrent("https://kb.test/", site, "https://kb.test/", 3)
t=0  start w0 /                                       q: -     # worker 1 和 2 保持空闲
t=1  end   w0 /                                       q: /guide /api
     start w0 /guide, w1 /api                         q: -
t=3  end   w0 /guide                                  q: /guide/install /faq    # 两次抓取同时结束，worker 0 先完成
     end   w1 /api                                    q: /guide/install /faq /api/auth
     start w0 /guide/install, w1 /faq, w2 /api/auth   q: -     # worker 1 刚刚空闲，仍然排在 worker 2 前面
t=4  end   w1 /faq, w2 /api/auth                      q: /api/tokens
     start w1 /api/tokens                             q: -     # 它在 /guide/upgrade 之前发现，这和 Part 1 不同
t=5  end   w0 /guide/install, w1 /api/tokens          q: /guide/upgrade
     start w0 /guide/upgrade                          q: -
t=6  end   w0 /guide/upgrade                          q: -     # 没有抓取在运行，队列也空了
```

返回结果按下面的顺序列出这八次抓取：

```text
[Fetch(0, 1, 0, "https://kb.test/"),            Fetch(1, 3, 0, "https://kb.test/guide"),
 Fetch(1, 3, 1, "https://kb.test/api"),         Fetch(3, 5, 0, "https://kb.test/guide/install"),
 Fetch(3, 4, 1, "https://kb.test/faq"),         Fetch(3, 4, 2, "https://kb.test/api/auth"),
 Fetch(4, 5, 1, "https://kb.test/api/tokens"),  Fetch(5, 6, 0, "https://kb.test/guide/upgrade")]
```

<details>
<summary>English Original</summary>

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

</details>

### Part 3 —— 抓取失败与重试

现在抓取可能失败。页面的前 `failures` 次抓取失败，之后的抓取都成功。失败的抓取和其他抓取一样，占用 worker 的时长等于页面的 latency，只是不产生链接。每个页面最多抓取 `max_attempts` 次。页面的第 `k` 次抓取失败、并在时刻 `t` 结束时：

- 如果 `k < max_attempts`，页面进入*等待*（wait），在时刻 `t + backoff * 2**(k - 1)` 回到队列。所以各次等待的时长依次是 `backoff`、`2 * backoff`、`4 * backoff`，依此类推，这叫作*指数退避*（exponential backoff）。
- 否则爬虫*放弃*（give up）这个页面，以后不再抓取它。

正在等待的页面和爬虫已经放弃的页面都仍然算已发现，指向它们的链接照样忽略。事件时刻现在是时刻 0，以及有抓取结束或有等待结束的每个时刻。第 1 步中，先完成在这个时刻结束的抓取；然后把等待在这个时刻结束的页面追加到队列。排列顺序是：先比较各页面失败那次抓取的结束时刻，时刻相同再比较运行那次抓取的 worker id。第 2 步不变。没有抓取在运行、队列为空、也没有页面在等待时，爬取结束。`crawl_with_retries` 按 Part 2 的顺序返回所有抓取，失败的抓取 `ok=False`。`n_workers`、`max_attempts` 或 `backoff` 小于 1，或者起始 URL 不在范围内时，抛出 `ValueError`。

```py
def crawl_with_retries(start_url: str, web: dict[str, Page], scope: str, n_workers: int,
                       max_attempts: int, backoff: int) -> list[Fetch]:
    """Crawls as in Part 2, but the first page.failures fetches of a page fail. A page is fetched at most
    max_attempts times; after its k-th failed fetch it rejoins the queue backoff * 2**(k - 1) time units
    later. Returns every fetch, a failed one with ok=False, ordered by start time, then worker id.
    Raises ValueError if n_workers, max_attempts or backoff is below 1, or if start_url is not in scope."""
```

示例使用两个 worker，其中 `/api` 失败一次，`/faq` 失败五次：

```text
flaky = site | {"https://kb.test/api": site["https://kb.test/api"]._replace(failures=1),
                "https://kb.test/faq": site["https://kb.test/faq"]._replace(failures=5)}
crawl_with_retries("https://kb.test/", flaky, "https://kb.test/", 2, max_attempts=3, backoff=2)
t=0   start w0 /                          q: -
t=1   end   w0 /                          q: /guide /api
      start w0 /guide, w1 /api            q: -
t=3   end   w0 /guide                     q: /guide/install /faq
      fail  w1 /api                       q: /guide/install /faq    # 第 1 次失败：在 3 + 2 = 5 时回到队列
      start w0 /guide/install, w1 /faq    q: -
t=4   fail  w1 /faq                       q: -                      # 第 1 次失败：在 4 + 2 = 6 时回到队列
t=5   end   w0 /guide/install             q: /guide/upgrade
      back  /api                          q: /guide/upgrade /api    # 排在 5 时结束的那次抓取之后
      start w0 /guide/upgrade, w1 /api    q: -                      # 这一次 /api 抓取成功
t=6   end   w0 /guide/upgrade             q: -
      back  /faq                          q: /faq
      start w0 /faq                       q: -
t=7   fail  w0 /faq                       q: -                      # 第 2 次失败：在 7 + 4 = 11 时回到队列
      end   w1 /api                       q: /api/auth              # /faq 已发现，所以忽略指向它的链接
      start w0 /api/auth                  q: -
t=8   end   w0 /api/auth                  q: /api/tokens
      start w0 /api/tokens                q: -
t=9   end   w0 /api/tokens                q: -                      # /faq 回到队列之前，没有抓取在运行
t=11  back  /faq                          q: /faq
      start w0 /faq                       q: -
t=12  fail  w0 /faq                       q: -                      # 第 3 次失败：放弃 /faq
```

返回结果包含轨迹里的十一次抓取，按各条 start 行的顺序排列，从 `Fetch(0, 1, 0, "https://kb.test/")` 到 `Fetch(11, 12, 0, "https://kb.test/faq", ok=False)`；其中四次失败的抓取 `ok=False`。

<details>
<summary>English Original</summary>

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

</details>

## 参考解答

<details>
<summary>展开参考解答</summary>

动手前值得和面试官确认两件事：

- 跟随哪些链接：像本题这样按 URL 前缀，还是限定同一个主机（这相当于前缀 `scheme://host/`）；另外，`page#a` 和 `page#b` 算不算同一个页面。
- 并发爬取返回什么：使用真实线程时，只有页面的集合是确定的。如果要求固定的顺序或时间表（如 Part 2 和 Part 3），就必须模拟时间，而模拟时间又需要规定同一时刻发生的多个事件按什么顺序处理。

<details>
<summary>English Original</summary>

Worth confirming before coding: which links to follow (a URL prefix as here, or the same host, which is the
prefix `scheme://host/`) and whether `page#a` and `page#b` are one page; and what the concurrent crawl returns.
With real threads only the set of pages is determined, so a fixed order or schedule, as in Parts 2 and 3, means
simulating time, which in turn needs a rule for events that happen at the same moment.

</details>

### Part 1

先进先出的队列按发现顺序交出页面，这就是广度优先的顺序。唯一的陷阱是何时把页面标记为已发现：要在页面进入队列时标记，而不是在抓取时标记。否则，如果两个已抓取的页面都链接到同一个页面，这个页面会进入队列两次。每个页面抓取一次，每个链接读取一次，所以对 $`P`$ 个页面和 $`L`$ 个链接，爬取共需 $`O(P + L)`$ 次集合和字典操作，每次操作的对象是一个 URL。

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

<details>
<summary>English Original</summary>

A FIFO queue hands out the pages in discovery order, which is breadth-first order. The one trap is when to mark
a page as discovered: on entering the queue, not on being fetched, or a page that two fetched pages link to
enters the queue twice. Every page is fetched once and every link is read once, so the crawl takes $O(P + L)$ set
and dictionary operations for $P$ pages and $L$ links, each on one URL.

</details>

### Part 2

这是一个*离散事件模拟*（discrete-event simulation）。worker 只在时刻 0 和有抓取刚结束时开始新的抓取，所以在两个相邻的结束时刻之间什么都不会变，时钟可以直接从一个结束时刻跳到下一个。状态由两个堆保存：

- 正在运行的抓取以 `(end, worker)` 为键：堆顶是下一个结束的抓取，同时结束的抓取按 worker id 从小到大出堆。
- 空闲的 worker 放在一个 id 的堆里，堆顶是最小的空闲 id。

循环每转一圈处理一个时刻：先是第 1 步的完成，再是第 2 步的分配。

分配必须等到这一时刻结束的所有抓取都完成之后才进行。如果每完成一次抓取就分配一次，得到的时间表会不同：由稍后完成的抓取释放出来的 worker，id 可能比早已空闲的 worker 更小，它应当排在前面（例如示例中时刻 3 的 worker 1）。每次抓取开始时就把它追加到结果里，结果自然满足要求的顺序，因为时钟只会向前走，而空闲 worker 总是按 id 从小到大出堆。只有一个 worker 时，这个循环就是 Part 1 的 BFS。每次抓取需要 $`O(\log W)`$ 的堆操作（$`W`$ 是 worker 数），所以爬取共需 $`O(P \log W + L)`$ 的时间。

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

<details>
<summary>English Original</summary>

This is a *discrete-event simulation*. Between two times at which fetches end nothing changes, since workers start
fetches only at time 0 and right after fetches end, so the clock jumps from one end time to the next. Two heaps
hold the state. The running fetches are keyed by `(end, worker)`: the top is the next fetch to end, and fetches
that end together come off in increasing worker id. The free workers are a heap of ids, whose top is the
smallest free id. One round of the loop is one time: the finishes of step 1, then the hand-out of step 2.

The hand-out has to wait until every fetch that ends at that time has finished. Handing out pages after each
finish gives another schedule: a worker freed by a later finish can have a smaller id than a worker that was
already free, and it must come first (worker 1 at time 3 in the example). Appending each fetch when it starts
gives the result in the required order, since the clock only moves forward and free workers leave their heap
smallest first. With one worker the loop is the BFS of Part 1. A fetch costs $O(\log W)$ heap work for $W$
workers, so the crawl takes $O(P \log W + L)$ time.

</details>

### Part 3

抓取失败带来了第二种事件：等待结束。等待可能在没有任何抓取结束的时刻结束，甚至可能发生在所有 worker 都空闲的时候（示例中从时刻 9 到 11），所以时钟现在跳到两个堆顶中较早的那个时刻；只有两个堆和队列都为空时，爬取才结束。等待堆的键依次是等待的结束时刻、失败那次抓取的结束时刻和 worker；题目正是按这个顺序，把等待同时结束的页面放进队列。页面的第 `k` 次抓取之前已经失败了 `k - 1` 次，所以它失败当且仅当 `k <= failures`；抓取的成败在开始时就已确定，结束时的失败就是该页面的第 `k` 次失败。正在等待或已经放弃的页面留在 `discovered` 里，正因为这样，爬虫才会忽略之后指向它的链接。设总共有 $`A`$ 次抓取，每个页面最多 `max_attempts` 次，爬取共需 $`O(A \log(W + P) + L)`$ 的时间。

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

<details>
<summary>English Original</summary>

A failed fetch brings a second kind of event, the end of a wait. It can fall at a time at which no fetch ends,
even while every worker is free (from time 9 to 11 in the example), so the clock now jumps to the earlier of two
heap tops, and the crawl ends only when both heaps and the queue are empty. The waiting heap is keyed by
`(end of the wait, end of the failed fetch, worker)`, which is the order in which the statement appends pages
whose waits end at the same time. A page's `k`-th fetch comes after `k - 1` failures, so it fails exactly when
`k <= failures`; the outcome is fixed when the fetch starts, and a failure that ends is the page's `k`-th. A
waiting or given-up page stays in `discovered`, which is what makes later links to it ignored. With $A$ fetches
in all, at most `max_attempts` per page, the crawl takes $O(A \log(W + P) + L)$ time.

</details>

### 真实线程

使用真实线程时，时钟就是真实的时钟，只有页面的集合是确定的。下面的代码保留了 Part 2 的结构：

- 调用 `crawl_threaded` 的线程是*协调线程*（coordinator），只有它读写 `discovered`、队列和结果；一个有 `n_workers` 个线程的 `ThreadPoolExecutor` 只负责运行 `fetch`。共享状态只由一个线程访问，所以不需要锁。
- `concurrent.futures.wait(..., return_when=FIRST_COMPLETED)` 取代了堆：它一直阻塞到至少有一次抓取完成；随后协调线程读取链接、提交新的抓取，同时运行的抓取永远不超过 `n_workers` 个。
- 队列为空、而且没有抓取在运行时，爬取才结束；接着离开 `with` 块，线程池关闭，并等待其中的线程退出。
- `fetch` 抛出的异常会从 `future.result()` 中重新抛出。`with` 块会先等仍在运行的抓取结束，再把异常继续向外传播。Part 3 的重试可以在这里捕获异常，等待结束后重新提交这个页面。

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

另一种常见设计是让 `n_workers` 个长期运行的线程各自执行完整的循环：从共享的 `queue.Queue` 中取出 URL，抓取页面，再加入新链接。这时，判断 `link not in discovered` 和执行 `add` 必须放在同一把 `threading.Lock` 之下，否则两个线程可能都认为某个页面是新的，于是把它抓取两次。难点在于何时停止：一个线程看到队列为空时还不能退出，因为其他线程上正在运行的抓取可能还会加入新页面。常见做法是统计还没处理完的页面，而不是看队列空不空：

- 每个线程把一个页面的新链接放进队列之后，调用 `task_done()`。
- 主线程阻塞在 `queue.join()` 上。放进过队列的每个页面都处理完之后，`join()` 才返回。
- 然后主线程为每个线程放入一个*哨兵值*（sentinel）`None`，再等待这些线程结束；线程取到哨兵值时退出。
- `task_done()` 要放在 `finally` 块里，否则一次抛出异常的抓取会让 `join()` 永远等下去。

<details>
<summary>English Original</summary>

With real threads the clock is real, and only the set of pages is fixed. The code below keeps the shape of Part 2.
The calling thread is a *coordinator* that alone owns `discovered`, the queue and the result, and a
`ThreadPoolExecutor` with `n_workers` threads runs nothing but `fetch`; since one thread touches the shared state,
no lock is needed. `concurrent.futures.wait(..., return_when=FIRST_COMPLETED)` takes the place of the heap: it
blocks until at least one fetch is done, and the coordinator reads the links and submits more fetches, never more
than `n_workers` at once. The crawl is over when the queue is empty *and* no fetch is running; leaving the `with`
block then shuts the pool down and joins its threads. An exception raised by `fetch` comes out of
`future.result()`, and the `with` block waits for the fetches still running before it passes the exception on;
the retries of Part 3 would catch it there and submit the page again after its wait.

The other common design gives each of `n_workers` long-lived threads the whole loop over a shared `queue.Queue`:
take a URL, fetch it, add its new links. The test `link not in discovered` and the `add` must then sit under one
`threading.Lock`, or two threads can both find a page new and fetch it twice. Stopping is the subtle part: a
thread that finds the queue empty cannot stop, because a fetch running on another thread may still add pages.
The usual answer counts unfinished pages instead of looking at the queue. Each thread calls `task_done()` once it
has put a page's new links in the queue; the main thread blocks in `queue.join()`, which returns when every page
ever put in the queue is done, then puts one sentinel `None` per thread and joins them, and a thread exits when
it takes a sentinel. `task_done()` belongs in a `finally` block, or a fetch that raises leaves `join()` waiting
forever.

</details>

### 追问

- 最大深度：只有一个 worker 时，每个页面都是沿最短路径发现的；有多个 worker 时则不一定。所以精确的深度限制要在出现更短路径时调低页面的深度，并把这个变化传给该页面已经给出的链接。
- 片段之外的 URL 规范化：用 `urllib.parse.urljoin` 解析相对链接，把 scheme 和主机名转成小写，去掉默认端口，化简 `/a/../b`。这些都要在检查 `discovered` 之前完成。
- 上百万个页面：`discovered` 换成*布隆过滤器*（Bloom filter，误判会跳过个别页面）或键值存储，队列放到磁盘上，并按主机名的哈希把 URL 分给多台机器。
- 用 `asyncio` 代替线程：`n_workers` 个任务从同一个 `asyncio.Queue` 中取 URL，结束时同样先 `join()`，再取消这些任务。
- 生产环境里的重试会给每次等待加上*随机抖动*（jitter），让同时失败的页面不会又同时重试；永久性错误（比如 HTTP 404）则永远不重试。

<details>
<summary>English Original</summary>

- A maximum depth: one worker discovers every page along a shortest path, several need not, so an exact limit lowers a page's depth when a shorter path turns up and passes the change on to the links the page has already given.
- URL normalisation beyond fragments: resolve relative links with `urllib.parse.urljoin`, lower-case the scheme and host, drop default ports and collapse `/a/../b`, all before the `discovered` check.
- Millions of pages: `discovered` becomes a Bloom filter (a false positive skips a page) or a key-value store, the queue moves to disk, and several machines split the URLs by a hash of the host.
- `asyncio` instead of threads: `n_workers` tasks consume an `asyncio.Queue`, with the same `join()` before cancelling the tasks.
- Retries in production add random jitter to each wait, so that pages that failed together do not retry together, and never retry a permanent error such as HTTP 404.

</details>

<details>
<summary>验证代码（可运行）</summary>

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
