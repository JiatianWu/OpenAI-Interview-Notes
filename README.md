<div align="center">

# OpenAI Interview Notes

**Practice problems modelled on OpenAI's coding, ML, system design and behavioral interviews.<br>
Full problem statements, worked solutions, and code that CI runs on every push.**

English · [中文](README.zh.md)

[![Check](https://github.com/Schuture/OpenAI-Interview-Notes/actions/workflows/check.yml/badge.svg)](https://github.com/Schuture/OpenAI-Interview-Notes/actions/workflows/check.yml)
![Problems](https://img.shields.io/badge/problems-100-blue)
![Languages](https://img.shields.io/badge/languages-English%20%7C%20%E4%B8%AD%E6%96%87-blue)
[![Text: CC BY-NC 4.0](https://img.shields.io/badge/text-CC%20BY--NC%204.0-lightgrey)](LICENSE)
[![Code: MIT](https://img.shields.io/badge/code-MIT-green)](LICENSE-CODE)
[![GitHub stars](https://img.shields.io/github/stars/Schuture/OpenAI-Interview-Notes?style=social)](https://github.com/Schuture/OpenAI-Interview-Notes/stargazers)

</div>

> [!NOTE]
> **Unofficial.** This project is not affiliated with, endorsed by or sponsored by OpenAI. The problems are
> reconstructed from second-hand accounts of past interviews and written up from scratch: statements, examples,
> solutions and code are all original. Interviews differ between teams and change over time, so treat each page
> as practice on the kind of problem you may meet, not as the exact question. If you believe something here
> should not be public, [open an issue](https://github.com/Schuture/OpenAI-Interview-Notes/issues) and it will be taken down.

## What is in it

| Section | Problems | What they cover |
| --- | ---: | --- |
| [Coding](#problems) | 65 | Data structures, simulation, concurrency, parsing, object-oriented design and refactoring from the phone screens and onsites, plus seventeen ML and maths problems: NumPy and PyTorch from scratch, derivations, debugging, reinforcement learning and probability |
| [System design](#problems) | 23 | Product and infrastructure systems (payments, chat, CI/CD, webhooks, device fleets) and four AI systems: inference serving, video generation, retrieval and agent evaluation |
| [Behavioral & other](#problems) | 4 | Recruiter screen, hiring-manager round, technical deep dive with slides, engineering management |
| [Online assessment](online-assessment/README.md) | 8 | Automatically graded problem sets, mostly for new-grad roles: graphs and BFS, dynamic programming, two pointers, prefix sums, grid simulation |

Alongside the problems, [How the loop runs](INTERVIEW-PROCESS.md) collects what community reports agree on
about the process itself: how people get an interview, the shape of the loop, how problems are handed out in a
round, and what decides the outcome.

What sets the pages apart:

- **Complete statements.** Each problem is written out in full, with definitions, function signatures and worked
  examples, so you can attempt it without guessing what was meant. Most coding problems come in two to five parts
  that build on each other.
- **Solutions you can check.** Every coding and system-design solution ends with a collapsed block of runnable
  checks. For coding, these are asserts on the examples and, wherever one can be written, a brute force built
  independently from the statement; for system design, the back-of-the-envelope estimates recomputed in code.
  CI runs the code of all pages on every push.
- **Pitfalls where they happen.** Instead of a separate list of mistakes, `# warning:` comments sit on the line the
  mistake would be made.
- **Study tracks.** The [roadmap](ROADMAP.md) orders the problems for Research (RS / RE), MLE and SWE / Infra roles.
- **English and Chinese.** Every page exists in both languages with identical code.

## How to use it

### 1. Pick a track and a pace

Read [how the loop runs](INTERVIEW-PROCESS.md) once, then start from the track for your role in the [roadmap](ROADMAP.md). ★ shows how often a question comes up, from
★★★★★ (again and again) to ★☆☆☆☆ (rarely), and each track is sorted so that the top of the list pays off first.

| Time you have | [Research (RS / RE)](ROADMAP.md#research-track-rs--re) | [MLE](ROADMAP.md#mle-track) | [SWE / Infra](ROADMAP.md#swe--infra-track) |
| --- | --- | --- | --- |
| About a week | stages 1–3, and start the deep-dive and hiring-manager stories | everything rated ★★★★☆ or higher | everything rated ★★★★☆ or higher |
| Two to four weeks | all seven stages | the whole track | the whole track |
| More than that | add the ★★★★☆ problems of the other tracks | add the Research stages you skipped | add the ML coding core if the team works close to models |

For the coding problems alone, [the priority list](coding/PRIORITY.md) ranks every page by how often and how recently
its question was reported.

### 2. Practise one problem

**Coding.** Read only the **Problem** section. Before writing code, note what you would ask the interviewer
(edge cases, tie-breaking, input sizes), then compare with the first lines of the reference solution, which list
the points worth confirming. Give yourself a time limit for the whole problem and take the parts in order,
treating each new part as a change of requirements: extend your code instead of starting over. Run it on the
examples, then open the reference solution and compare approach, complexity and the `# warning:` comments. The
checks call the functions named in the statement, so if you keep the same names and signatures you can usually
run them against your own code.

**System design.** Give yourself about an hour (the page header shows the length of the round where it is known)
and work through the prompt out loud or on paper: requirements, estimates, API and data model, architecture, then
two or three deep dives. Then compare with the reference solution: which requirement you missed, where your
numbers differ, which failure you did not handle. The estimates are computed in the checks block, so you can
change an input and rerun them.

**Behavioral.** Each page lists what the round probes and how a strong answer is structured, and ends with an
outline to fill in with your own stories. Rehearse them aloud, and keep your filled-in version private.

### 3. Read a page

Every page starts with a table (type, priority, difficulty, roles, topics and, where known, format and round)
and has exactly two sections:

| Section | Coding | System design | Behavioral |
| --- | --- | --- | --- |
| **Problem** | definitions, then one block per part: task, signature, example | the system, its users, the numbers given, the scope | the round and its questions |
| **Reference solution** (collapsed) | per part: idea, derivation, code, with pitfalls as `# warning:` comments; then follow-ups and the checks | requirements, data model and API, architecture, deep dives, follow-ups | what is probed, how to structure the answer, an outline to fill in |

Roles: **RS** research scientist · **RE** research engineer · **MLE** machine-learning engineer ·
**SWE** software engineer · **Infra Eng** infrastructure engineer · **EM** engineering manager.

### 4. Run the code

```bash
git clone https://github.com/Schuture/OpenAI-Interview-Notes.git
cd OpenAI-Interview-Notes
pip install -r requirements.txt                    # NumPy, SciPy, scikit-learn, PyTorch, Pillow
python scripts/run_snippets.py coding/p1-gpu-credits   # one page
python scripts/run_snippets.py --all                # every page
```

A page's ```` ```python ```` blocks run top to bottom as one script; ```` ```py ```` blocks are illustrative
(bare signatures, code that fails on purpose) and are not executed. CI uses Python 3.11.

## Problems

Sorted by priority within each section. A dash under Difficulty means it has not been rated.

<!-- index:begin -->
### Coding (65)

| # | Problem | Priority | Difficulty | Roles | Topics |
| ---: | --- | --- | --- | --- | --- |
| 1 | [Infection Spread (Grid Cellular Automaton)](coding/re/p0-re-infection-spread/README.md) | ★★★★★ | Medium | SWE · MLE · RE · RS · EM | bfs, simulation, grid, brute-force, heap |
| 2 | [Follow Graph & Recommendations (Social Network)](coding/re/p1-re-social-network/README.md) | ★★★★☆ | Medium | SWE · RE | graph, hashmap, snapshot, binary-search |
| 3 | [Cluster Node Count & Topology (Tree Messaging)](coding/p1-cluster-count-topology/README.md) | ★★★★☆ | Medium | SWE | tree, message-passing, distributed-systems, idempotency |
| 4 | [GPU Credits](coding/p1-gpu-credits/README.md) | ★★★★☆ | Medium | SWE | data-structure, simulation, heap |
| 5 | [Prefix Matmul: Autograd, Manual Backward, Hillis–Steele Scan](coding/re/mle-p1-re-autograd-hillis-steele/README.md) | ★★★★☆ | Hard | RS · RE · MLE | autograd, linear-algebra, parallel-scan, pytorch |
| 6 | [NumPy 1-NN as an Affine Layer](coding/re/mle-p1-re-numpy-1nn-affine/README.md) | ★★★★☆ | Medium | MLE · RE | numpy, vectorization, broadcasting, linear-algebra |
| 7 | [Transformer Bug Hunt](coding/re/mle-p1-re-transformer-bug-hunt/README.md) | ★★★★☆ | Medium | MLE · RS · RE | transformer, debugging, kv-cache, pytorch |
| 8 | [Noisy Annotators](coding/re/mle-p1-re-noisy-annotators/README.md) | ★★★★☆ | Medium | MLE · RS · RE | label-noise, pandas, groupby, dawid-skene, f1, auroc |
| 9 | [Durable KV Store: Custom Serialization](coding/p1-durable-kv-store/README.md) | ★★★★☆ | Medium | SWE · Infra Eng | serialization, persistence, parsing, storage, fault-tolerance, concurrency |
| 10 | [Streaming Entropy](coding/re/mle-p1-re-streaming-entropy/README.md) | ★★★★☆ | Medium | RS · RE · MLE | numerical-stability, softmax, streaming |
| 11 | [IPv4 / CIDR Iterator](coding/p1-ipv4-cidr-iterator/README.md) | ★★★★☆ | Medium | SWE | bit-manipulation, iterator, string |
| 12 | [Fault-Tolerant Work Queue](coding/p1-fault-tolerant-work-queue/README.md) | ★★★★☆ | Medium | SWE · Infra Eng | queue, state-machine, retry |
| 13 | [Sliding-Window Event Aggregation](coding/p1-event-window-aggregation/README.md) | ★★★★☆ | Medium | SWE · Infra Eng | sliding-window, streaming, hashmap, heap |
| 14 | [Three-Card Hands and Folding](coding/p1-poker-hands/README.md) | ★★★★☆ | Medium | SWE | simulation, sorting, rules-engine |
| 15 | [Rectangle Coverage Counts](coding/re/p1-re-rectangle-coverage-counts/README.md) | ★★★★☆ | Medium | SWE · RE | data-structure, hash-map, grid, undo |
| 16 | [Monster Battle](coding/p2-monster-battle/README.md) | ★★★☆☆ | Medium | SWE | oop-design, simulation |
| 17 | [Memory Allocator](coding/re/p2-re-memory-allocator/README.md) | ★★★☆☆ | Medium | SWE · MLE · RE | data-structure, intervals, best-fit, sorted-index |
| 18 | [Type Inference for a Toy Language](coding/re/p2-re-type-inference/README.md) | ★★★☆☆ | Medium | SWE · RE | recursion, unification, tree |
| 19 | [Data Labeling Task Scheduler](coding/re/p2-re-labeling-task-scheduler/README.md) | ★★★☆☆ | Medium | SWE · RE · MLE | scheduling, greedy, fairness |
| 20 | [Chat Bot Refactoring](coding/p2-chat-bot-refactoring/README.md) | ★★★☆☆ | Medium | SWE | refactoring, oop-design, dependency-injection, testing |
| 21 | [Shard Rebalancing with an Overlap Limit](coding/p2-shard-rebalance/README.md) | ★★★☆☆ | Medium | SWE | intervals, greedy, heap, consistent-hashing |
| 22 | [Version Dependency](coding/re/p2-re-version-dependency/README.md) | ★★★☆☆ | Medium | SWE · RE | binary-search, backtracking, topological-sort |
| 23 | [ModalLock and FairModalLock](coding/p2-modal-lock/README.md) | ★★★☆☆ | Hard | SWE · MLE | concurrency, threading, fairness |
| 24 | [Resumable Iterators (1D, 2D, Arbitrary Depth)](coding/p2-resumable-iterator/README.md) | ★★★☆☆ | Medium | SWE | iterator, oop-design, state |
| 25 | [In-Memory SQL-like Database](coding/p2-in-memory-database/README.md) | ★★★☆☆ | Medium | SWE | data-structure, oop-design, sql |
| 26 | [Concurrent Dispatcher for Agent Tool Calls](coding/re/p2-re-agent-tool-scheduler/README.md) | ★★★☆☆ | Medium | SWE · RE · Infra Eng | concurrency, threading, futures, dag |
| 27 | [Binary Search with Delayed Answers](coding/re/p2-re-guess-number-delayed/README.md) | ★★★☆☆ | Medium | SWE · RE | binary-search, interaction, algorithm-design |
| 28 | [Five-Card Poker: Deal, Showdown, Log](coding/p2-five-card-poker/README.md) | ★★★☆☆ | Hard | SWE | simulation, sorting, hash-table, logging |
| 29 | [Chess Move Validation](coding/p2-chess-move-validation/README.md) | ★★★☆☆ | Hard | SWE | simulation, grid, game-rules, move-generation |
| 30 | [Elevator Scheduling](coding/p2-elevator-scheduling/README.md) | ★★★☆☆ | Medium | SWE | simulation, scheduling, queue |
| 31 | [Friend Circles](coding/p2-friend-circles/README.md) | ★★★☆☆ | Medium | SWE | graph, union-find, dfs, connected-components |
| 32 | [Notification Send Limiter](coding/p2-notification-send-limiter/README.md) | ★★★☆☆ | Medium | SWE | sliding-window, rate-limiting, hash-table, data-structure |
| 33 | [Cross-Entropy Loss from Scratch](coding/re/mle-p3-re-cross-entropy-loss/README.md) | ★★☆☆☆ | Medium | MLE · RE | numpy, numerical-stability, loss-functions, kl-divergence |
| 34 | [Sharded Matmul: Forward, Backward, Bug Hunt](coding/re/mle-p3-re-sharded-matmul-backprop/README.md) | ★★☆☆☆ | Hard | MLE · RE | linear-algebra, parallelism, autograd, numpy, pytorch, debugging |
| 35 | [Lighthouse Beams and Heavy Tails](coding/math/p3-re-cauchy-lighthouse/README.md) | ★★☆☆☆ | Hard | RS · RE | probability, heavy-tails, simulation, estimation |
| 36 | [Rectangle Board with Undo](coding/p3-rectangle-board/README.md) | ★★☆☆☆ | Medium | SWE | data-structure, state-management, undo, spatial-index |
| 37 | [Linked List with Checkpoints](coding/p3-checkpointed-linked-list/README.md) | ★★☆☆☆ | Medium | SWE | linked-list, data-structure, indexing |
| 38 | [Adaptive Calibration Error](coding/re/mle-p3-re-adaptive-calibration-error/README.md) | ★★☆☆☆ | Medium | RS · RE · MLE | calibration, metrics, sorting, temperature-scaling |
| 39 | [Budgeted Hidden-State Search](coding/p3-budgeted-hidden-state-search/README.md) | ★★☆☆☆ | Hard | SWE | hash-table, minimax, async-events, simulation |
| 40 | [Global and Per-User Rate Limiter](coding/p3-global-and-user-rate-limiter/README.md) | ★★☆☆☆ | Medium | SWE | sliding-window, rate-limiting, concurrency, queue |
| 41 | [Point Light Source: Sample, Test, Fit](coding/re/mle-p3-re-light-source-mle/README.md) | ★★☆☆☆ | Hard | RS · RE · MLE | sampling, goodness-of-fit, maximum-likelihood, newton-method, heavy-tails |
| 42 | [Log Stream Queries](coding/p3-log-stream-queries/README.md) | ★★☆☆☆ | Medium | SWE | binary-search, hashmap, indexing, streaming |
| 43 | [On-Call Routing](coding/p3-on-call-routing/README.md) | ★★☆☆☆ | Medium | SWE | intervals, binary-search, heap, simulation |
| 44 | [Concurrent Web Crawler](coding/p3-concurrent-web-crawler/README.md) | ★★☆☆☆ | Hard | SWE | bfs, simulation, heap, concurrency, threading |
| 45 | [Restart Strategies under a Known Mean (Las Vegas)](coding/math/p4-re-restart-strategy-math/README.md) | ★☆☆☆☆ | Hard | RS · RE | probability, inequalities, algorithm-design |
| 46 | [Best Grid Path with K Row Skips](coding/p4-grid-path-limited-jumps/README.md) | ★☆☆☆☆ | Hard | SWE | dp, grid, counting |
| 47 | [cd Command / Path Resolution](coding/p4-cd-command/README.md) | ★☆☆☆☆ | Medium | SWE | string-processing, stack, symlinks |
| 48 | [Spreadsheet with Cell Dependencies (OpenSheet)](coding/p4-spreadsheet-dependencies/README.md) | ★☆☆☆☆ | Medium | SWE | graph, dfs, topological-sort, recursion |
| 49 | [PyTorch Code Reading & Extension](coding/re/mle-p4-re-pytorch-code-reading/README.md) | ★☆☆☆☆ | — | RE · MLE | code-reading, pytorch, complexity |
| 50 | [Time-Travel Key-Value Store](coding/p4-time-based-kv-store/README.md) | ★☆☆☆☆ | Medium | SWE | binary-search, testing, concurrency |
| 51 | [RL Training Loop Bug Hunt](coding/re/mle-p4-re-rl-training-debug/README.md) | ★☆☆☆☆ | Hard | RS · RE · MLE | reinforcement-learning, policy-gradient, debugging, pytorch |
| 52 | [Rate Limiter Bug Hunt](coding/p4-rate-limiter-debug/README.md) | ★☆☆☆☆ | Medium | SWE · Infra Eng | debugging, concurrency, sliding-window, testing |
| 53 | [Text Editor: Buffer, Undo, Autocomplete](coding/re/p4-re-text-editor/README.md) | ★☆☆☆☆ | Medium | SWE · RE | data-structure, stack, trie, collaboration |
| 54 | [Job Scheduler Bug Hunt](coding/p4-job-scheduler-debug/README.md) | ★☆☆☆☆ | Medium | SWE · Infra Eng | debugging, concurrency, asyncio, heap, testing |
| 55 | [Machine Message Router](coding/p4-machine-message-router/README.md) | ★☆☆☆☆ | Medium | SWE | hash-table, queue, parsing, design |
| 56 | [Ranking Annotators by Label Quality](coding/re/mle-p4-re-mislabeling-annotator/README.md) | ★☆☆☆☆ | Medium | MLE · RE | pandas, data-cleaning, groupby, label-noise, ranking |
| 57 | [Skip List](coding/p4-skip-list/README.md) | ★☆☆☆☆ | Hard | SWE | skip-list, linked-list, randomized, data-structure |
| 58 | [Set with Snapshots](coding/p4-versioned-snapshot-set/README.md) | ★☆☆☆☆ | Medium | SWE | data-structure, hashmap, snapshot, binary-search |
| 59 | [Alien Dictionary](coding/p4-alien-dictionary/README.md) | ★☆☆☆☆ | Hard | SWE | graph, topological-sort, string |
| 60 | [K-th Smallest Entry in a Sorted Matrix](coding/p4-kth-smallest-sorted-matrix/README.md) | ★☆☆☆☆ | Medium | SWE | heap, binary-search, matrix |
| 61 | [Mini-Batch Data Loader](coding/re/mle-p4-re-mini-batch-data-loader/README.md) | ★☆☆☆☆ | Easy | RE · MLE | data-loading, shuffling, reproducibility, testing, numpy |
| 62 | [Multi-Head Self-Attention in NumPy](coding/re/mle-p4-re-multi-head-attention/README.md) | ★☆☆☆☆ | Medium | RE · MLE · RS | attention, transformer, numpy, numerical-stability, masking |
| 63 | [Restart Cutoff from Runtime Samples](coding/re/p4-re-restart-cutoff-from-samples/README.md) | ★☆☆☆☆ | Medium | RS · RE | probability, sorting, prefix-sum, restart-strategy |
| 64 | [In-Order Display of Streamed Responses](coding/p4-streamed-responses-in-order/README.md) | ★☆☆☆☆ | Medium | SWE | streaming, ordering, buffering, state-machine |
| 65 | [LRU Cache](coding/p4-lru-cache/README.md) | ★☆☆☆☆ | Medium | SWE | hash-table, linked-list, cache, design |

### System design (23)

| # | Problem | Priority | Difficulty | Roles | Topics |
| ---: | --- | --- | --- | --- | --- |
| 1 | [Payment System / Coffee-Shop Ordering](system-design/payment-coffee-shop/README.md) | ★★★★★ | Medium | SWE | payment, idempotency, ledger |
| 2 | [Online Chess Platform (Chess.com-style)](system-design/chess-platform/README.md) | ★★★★★ | — | SWE · Infra Eng | websocket, matchmaking, game-state, idempotency, consistent-hashing |
| 3 | [Video Generation Pipeline (Sora-style)](system-design/video-generation-pipeline/README.md) | ★★★★★ | Medium | SWE · Infra Eng · EM | gpu-scheduling, queueing, fault-tolerance |
| 4 | [Cloud IDE](system-design/cloud-ide/README.md) | ★★★★☆ | Hard | SWE · Infra Eng · EM | sandbox, vm-lifecycle, websocket, streaming |
| 5 | [LLM Inference Serving](system-design/llm-inference-serving/README.md) | ★★★★☆ | — | SWE · Infra Eng · MLE | gpu-scheduling, batching, streaming, rate-limiting, cost |
| 6 | [Device Fleet Monitoring and Command Dispatch](system-design/device-fleet-monitoring/README.md) | ★★★★☆ | — | SWE · Infra Eng | iot, messaging, idempotency, reconciliation, telemetry |
| 7 | [AI Chatbot Front End](system-design/ai-chatbot-frontend/README.md) | ★★★☆☆ | — | SWE | frontend, streaming, client-state, auth |
| 8 | [Image Sharing with Deduplication](system-design/image-dedup-sharing/README.md) | ★★☆☆☆ | Medium | SWE | storage, deduplication, consistency |
| 9 | [Distributed Crossword Solver](system-design/crossword-solver/README.md) | ★★☆☆☆ | — | SWE · Infra Eng | distributed-search, backtracking, job-system |
| 10 | [Multi-Tenant CI/CD](system-design/multi-tenant-ci-cd/README.md) | ★★☆☆☆ | — | SWE · Infra Eng | scheduling, exactly-once, multi-tenancy |
| 11 | [Slack-style Messaging](system-design/slack/README.md) | ★★☆☆☆ | — | SWE · EM | messaging, pubsub, multi-device, multi-tenancy |
| 12 | [Search & RAG ML Design (spoken)](system-design/rag-search-ml-design/README.md) | ★★☆☆☆ | — | RE · MLE | retrieval, contrastive-learning, ranking, evaluation |
| 13 | [Calendar (Google Calendar-style)](system-design/google-calendar/README.md) | ★★☆☆☆ | — | SWE | schema-design, caching, sync |
| 14 | [URL Shortener](system-design/url-shortener/README.md) | ★★☆☆☆ | — | SWE | hashing, caching, scaling, database |
| 15 | [Webhook Delivery](system-design/webhook-delivery/README.md) | ★★☆☆☆ | — | SWE · Infra Eng | queueing, retry, idempotency, security |
| 16 | [Nearby Places (POI / Yelp-style)](system-design/nearby-poi/README.md) | ★★☆☆☆ | — | SWE | geospatial-index, sharding, caching |
| 17 | [Streaming AI Product Feature](system-design/realtime-ai-feature/README.md) | ★☆☆☆☆ | — | SWE | streaming, api-design, rate-limiting, fullstack |
| 18 | [Novel-Data Mining from an Unlabeled Corpus](system-design/mining-novel-data/README.md) | ★☆☆☆☆ | — | MLE | ml-system-design, data-mining, retrieval |
| 19 | [ChatGPT Enterprise: RAG over Company Data](system-design/chatgpt-enterprise-rag/README.md) | ★☆☆☆☆ | — | MLE · RE | rag, retrieval, access-control |
| 20 | [GPT-3 Playground (Full-Stack)](system-design/gpt3-playground/README.md) | ★☆☆☆☆ | — | SWE | fullstack, frontend, streaming, schema-design |
| 21 | [Agent Harness and Evaluation Framework](system-design/agent-harness-eval/README.md) | ★☆☆☆☆ | — | RE · MLE · RS | agent, evaluation, tooling, observability |
| 22 | [Digital Game Store and Distribution (Steam-style)](system-design/game-distribution-platform/README.md) | ★☆☆☆☆ | Hard | SWE · Infra Eng | cdn, object-storage, licensing, delta-updates |
| 23 | [Typing Race Game](system-design/typing-race-game/README.md) | ★☆☆☆☆ | Medium | SWE | real-time, websocket, matchmaking, leaderboard, latency |

### Behavioral & other (4)

| # | Problem | Priority | Difficulty | Roles | Topics |
| ---: | --- | --- | --- | --- | --- |
| 1 | [Hiring Manager Round: Why OpenAI, Safety, AGI](behavioral/hiring-manager-why-openai/README.md) | ★★★★★ | — | All | behavioral, why-company, ai-safety, cross-functional |
| 2 | [Technical Deep Dive (with slides)](behavioral/technical-deep-dive/README.md) | ★★★★★ | — | SWE · MLE · RE · Infra Eng | presentation, project-deep-dive |
| 3 | [Recruiter / HR Screen](behavioral/recruiter-screen/README.md) | ★★★★☆ | — | All | behavioral, process, compensation, ai-safety |
| 4 | [Engineering Management Round](behavioral/engineering-management/README.md) | ★☆☆☆☆ | — | EM | leadership, hiring, mentorship, performance-management, team-composition |

### Online assessment (8)

| # | Problem | Priority | Difficulty | Roles | Topics |
| ---: | --- | --- | --- | --- | --- |
| 1 | [New-Grad Online Assessment](online-assessment/p2-new-grad-online-assessment/README.md) | ★★★☆☆ | Easy | SWE | graph, counting, simulation, dp |
| 2 | [Online Assessment 4](online-assessment/p2-online-assessment-4/README.md) | ★★★☆☆ | Medium | SWE | bfs, two-pointers, dp, grid, parsing |
| 3 | [New-Grad Online Assessment 2](online-assessment/p3-new-grad-online-assessment-2/README.md) | ★★☆☆☆ | Medium | SWE | counting, parsing, bfs, dp |
| 4 | [New-Grad Online Assessment 3](online-assessment/p3-new-grad-online-assessment-3/README.md) | ★★☆☆☆ | Medium | SWE | matrix, simulation, dp, game |
| 5 | [Online Assessment 5](online-assessment/p4-online-assessment-5/README.md) | ★☆☆☆☆ | Medium | SWE | bfs, grid, connected-components, sliding-window |
| 6 | [Online Assessment 6](online-assessment/p4-online-assessment-6/README.md) | ★☆☆☆☆ | Medium | SWE | simulation, geometry, prefix-sum |
| 7 | [Most Wall Hits on a Number Line](online-assessment/p4-maximize-wall-hits/README.md) | ★☆☆☆☆ | Hard | SWE | greedy, sorting, two-pointers |
| 8 | [Largest Side With No Square Over the Limit](online-assessment/p4-largest-square-under-sum-limit/README.md) | ★☆☆☆☆ | Medium | SWE | matrix, prefix-sum, binary-search |
<!-- index:end -->

## Contributing

Corrections, new variants and translations are welcome. Found a wrong answer, a missing edge case or a sentence
that does not make sense? [Open an issue](https://github.com/Schuture/OpenAI-Interview-Notes/issues). For pull requests, see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The text (prose, tables and diagrams) is licensed under [CC BY-NC 4.0](LICENSE); the code, both in the pages and
under `scripts/`, under the [MIT License](LICENSE-CODE).
