# Problem priority list

[English](PRIORITY.md) · [中文](PRIORITY.zh.md)

Every problem under `coding/` ranked for review by how often it was reported and how recently. Data snapshot:
2026-12-14.

## How the ranking is computed

- Data: the 106 OpenAI problems in the public fastprep.io catalogue, with each problem's report count, the
  dates of its latest reports, and its first and latest sighting. Each problem is matched to the page that
  covers it; when one interview question has both a spoken-derivation page and a coding page, both pages use
  its data.
- Reports: when a page matches several entries (the site often splits one question into parts, and one report
  then appears under several entries), the report dates of the entries are merged and reports on the same day
  count once. The site shows only the latest five dates, so when an entry has more reports than visible dates,
  the excess is added (the largest excess among the entries).
- Frequency points: 1 report 1, 2 reports 2, 3–4 reports 3, 5–9 reports 4, 10–19 reports 5, 20 or more 6.
- Recency points: last seen within 30 days 3, 31–90 days 2, 91–180 days 1, earlier 0.
- Priority: the sum, 8 or more is P0, 6–7 P1, 4–5 P2, 3 P3, 2 or less P4. Within a priority, rows are ordered
  by score, latest sighting and report count.
- "Last 30 days" counts the reports of the last 30 days. The `p0`–`p4` in a folder name is the tier the page
  already had and is computed separately; pages where the two differ by two or more levels are listed after
  the table.
- Pages marked "(new)" were added to close the coverage gaps.

## The list (66 pages)

| Priority | Problem | Reports | Last 30 days | Last seen | First seen | Round | Folder |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P0 (9) | [Infection Spread (Grid Cellular Automaton)](re/p0-re-infection-spread/README.md) | 28 | 1 | 2026-12-02 | 2026-05-11 | phone screen · onsite | `re/p0-re-infection-spread` |
| P1 (7) | [Rectangle Coverage Counts (new)](re/p1-re-rectangle-coverage-counts/README.md) | 6 | 3 | 2026-12-13 | 2026-10-26 | phone screen · onsite | `re/p1-re-rectangle-coverage-counts` |
| P1 (7) | [Transformer Bug Hunt](re/p1-re-transformer-bug-hunt/README.md) | 6 | 1 | 2026-12-10 | 2026-04-16 | phone screen · onsite | `re/p1-re-transformer-bug-hunt` |
| P1 (7) | [Three-Card Hands and Folding](p1-poker-hands/README.md) | 7 | 1 | 2026-12-07 | 2026-09-21 | phone screen | `p1-poker-hands` |
| P1 (7) | [Noisy Annotators](re/p1-re-noisy-annotators/README.md) | 5 | 1 | 2026-12-07 | 2026-09-16 | phone screen | `re/p1-re-noisy-annotators` |
| P1 (7) | [Prefix Matmul: Autograd, Manual Backward, Hillis–Steele Scan](re/p1-re-autograd-hillis-steele/README.md) | 7 | 1 | 2026-11-30 | 2019-02-13 | OA · phone screen · onsite | `re/p1-re-autograd-hillis-steele` |
| P1 (7) | [Streaming Entropy](re/p1-re-streaming-entropy/README.md) | 6 | 1 | 2026-11-30 | 2026-04-19 | phone screen · onsite | `re/p1-re-streaming-entropy` |
| P1 (7) | [Follow Graph & Recommendations (Social Network)](re/p0-re-social-network/README.md) | 19 | 0 | 2026-10-16 | 2026-05-08 | phone screen · onsite | `re/p0-re-social-network` |
| P1 (7) | [GPU Credits](p1-gpu-credits/README.md) | 18 | 0 | 2026-09-29 | 2024-11-10 | phone screen · onsite | `p1-gpu-credits` |
| P1 (6) | [New-Grad Online Assessment](p2-new-grad-online-assessment/README.md) | 6 | 0 | 2026-10-27 | 2026-09-28 | OA · phone screen | `p2-new-grad-online-assessment` |
| P1 (6) | [Sliding-Window Event Aggregation](p2-event-window-aggregation/README.md) | 6 | 0 | 2026-10-26 | 2026-05-13 | phone screen · onsite | `p2-event-window-aggregation` |
| P1 (6) | [Durable KV Store: Custom Serialization](p1-durable-kv-store/README.md) | 8 | 0 | 2026-10-22 | 2025-11-12 | phone screen · onsite | `p1-durable-kv-store` |
| P1 (6) | [Fault-Tolerant Work Queue](p1-fault-tolerant-work-queue/README.md) | 7 | 0 | 2026-10-16 | 2026-08-13 | phone screen · onsite | `p1-fault-tolerant-work-queue` |
| P1 (6) | [NumPy 1-NN as an Affine Layer](re/p1-re-numpy-1nn-affine/README.md) | 5 | 0 | 2026-09-24 | 2026-07-06 | phone screen | `re/p1-re-numpy-1nn-affine` |
| P1 (6) | [IPv4 / CIDR Iterator](p2-ipv4-cidr-iterator/README.md) | 5 | 0 | 2026-09-22 | 2025-10-31 | phone screen · onsite | `p2-ipv4-cidr-iterator` |
| P1 (6) | [Cluster Node Count & Topology (Tree Messaging)](p1-cluster-count-topology/README.md) | 12 | 0 | 2026-09-10 | 2025-11-12 | phone screen · onsite | `p1-cluster-count-topology` |
| P2 (5) | [Binary Search with Delayed Answers](re/p3-re-guess-number-delayed/README.md) | 2 | 1 | 2026-11-17 | 2026-09-05 | phone screen | `re/p3-re-guess-number-delayed` |
| P2 (5) | [Online Assessment 4 (new)](p2-online-assessment-4/README.md) | 4 | 0 | 2026-10-27 | 2026-03-09 | OA | `p2-online-assessment-4` |
| P2 (5) | [Five-Card Poker: Deal, Showdown, Log (new)](p2-five-card-poker/README.md) | 3 | 0 | 2026-10-13 | 2026-08-31 | phone screen | `p2-five-card-poker` |
| P2 (5) | [New-Grad Online Assessment 2](p3-new-grad-online-assessment-2/README.md) | 3 | 0 | 2026-10-12 | 2026-09-28 | OA | `p3-new-grad-online-assessment-2` |
| P2 (5) | [Memory Allocator](re/p1-re-memory-allocator/README.md) | 4 | 0 | 2026-10-08 | 2026-07-07 | phone screen | `re/p1-re-memory-allocator` |
| P2 (5) | [Chat Bot Refactoring](p2-chat-bot-refactoring/README.md) | 3 | 0 | 2026-10-07 | 2026-02-16 | phone screen | `p2-chat-bot-refactoring` |
| P2 (5) | [In-Memory SQL-like Database](p4-in-memory-database/README.md) | 7 | 0 | 2026-09-09 | 2024-04-20 | phone screen · onsite | `p4-in-memory-database` |
| P2 (4) | [Notification Send Limiter (new)](p2-notification-send-limiter/README.md) | 1 | 1 | 2026-12-04 | 2026-12-04 | phone screen | `p2-notification-send-limiter` |
| P2 (4) | [Elevator Scheduling (new)](p2-elevator-scheduling/README.md) | 2 | 0 | 2026-11-06 | 2026-10-30 | phone screen | `p2-elevator-scheduling` |
| P2 (4) | [Chess Move Validation (new)](p2-chess-move-validation/README.md) | 2 | 0 | 2026-10-08 | 2026-09-09 | phone screen | `p2-chess-move-validation` |
| P2 (4) | [Friend Circles (new)](p2-friend-circles/README.md) | 2 | 0 | 2026-10-08 | 2026-09-09 | phone screen · onsite | `p2-friend-circles` |
| P2 (4) | [New-Grad Online Assessment 3](p3-new-grad-online-assessment-3/README.md) | 2 | 0 | 2026-09-29 | 2026-09-28 | OA | `p3-new-grad-online-assessment-3` |
| P2 (4) | [ModalLock and FairModalLock](p3-modal-lock/README.md) | 2 | 0 | 2026-09-27 | 2026-08-27 | phone screen | `p3-modal-lock` |
| P2 (4) | [Concurrent Dispatcher for Agent Tool Calls](re/p3-re-agent-tool-scheduler/README.md) | 2 | 0 | 2026-09-15 | 2026-08-27 | phone screen | `re/p3-re-agent-tool-scheduler` |
| P2 (4) | [Monster Battle](p2-monster-battle/README.md) | 4 | 0 | 2026-08-18 | 2026-03-17 | phone screen · onsite | `p2-monster-battle` |
| P2 (4) | [Type Inference for a Toy Language](re/p2-re-type-inference/README.md) | 3 | 0 | 2026-07-13 | 2025-03-26 | phone screen · onsite | `re/p2-re-type-inference` |
| P2 (4) | [Data Labeling Task Scheduler](re/p1-re-labeling-task-scheduler/README.md) | 3 | 0 | 2026-07-10 | 2026-04-19 | phone screen · onsite | `re/p1-re-labeling-task-scheduler` |
| P2 (4) | [Resumable Iterators (1D, 2D, Arbitrary Depth)](p3-resumable-iterator/README.md) | 4 | 0 | 2026-06-19 | 2024-08-04 | phone screen | `p3-resumable-iterator` |
| P3 (3) | [Lighthouse Beams and Heavy Tails](math/p4-re-cauchy-lighthouse/README.md) | 1 | 0 | 2026-11-10 | 2026-11-10 | phone screen | `math/p4-re-cauchy-lighthouse` |
| P3 (3) | [Point Light Source: Sample, Test, Fit (new)](re/p3-re-light-source-mle/README.md) | 1 | 0 | 2026-11-10 | 2026-11-10 | phone screen | `re/p3-re-light-source-mle` |
| P3 (3) | [Adaptive Calibration Error (new)](re/p3-re-adaptive-calibration-error/README.md) | 1 | 0 | 2026-11-06 | 2026-11-06 | phone screen | `re/p3-re-adaptive-calibration-error` |
| P3 (3) | [Budgeted Hidden-State Search (new)](p3-budgeted-hidden-state-search/README.md) | 1 | 0 | 2026-10-09 | 2026-10-09 | onsite | `p3-budgeted-hidden-state-search` |
| P3 (3) | [On-Call Routing (new)](p3-on-call-routing/README.md) | 1 | 0 | 2026-10-09 | 2026-10-09 | phone screen | `p3-on-call-routing` |
| P3 (3) | [Linked List with Checkpoints](p4-checkpointed-linked-list/README.md) | 1 | 0 | 2026-10-06 | 2026-10-06 | phone screen | `p4-checkpointed-linked-list` |
| P3 (3) | [Rectangle Board with Undo](p3-rectangle-board/README.md) | 1 | 0 | 2026-10-01 | 2026-10-01 | phone screen | `p3-rectangle-board` |
| P3 (3) | [Global and Per-User Rate Limiter (new)](p3-global-and-user-rate-limiter/README.md) | 1 | 0 | 2026-09-26 | 2026-09-26 | onsite | `p3-global-and-user-rate-limiter` |
| P3 (3) | [Log Stream Queries (new)](p3-log-stream-queries/README.md) | 1 | 0 | 2026-09-26 | 2026-09-26 | phone screen | `p3-log-stream-queries` |
| P3 (3) | [Cross-Entropy Loss from Scratch](re/p4-re-cross-entropy-loss/README.md) | 2 | 0 | 2026-09-03 | 2026-07-10 | phone screen | `re/p4-re-cross-entropy-loss` |
| P3 (3) | [Sharded Matmul: Forward, Backward, Bug Hunt](re/p4-re-sharded-matmul-backprop/README.md) | 2 | 0 | 2026-07-31 | 2026-07-12 | onsite | `re/p4-re-sharded-matmul-backprop` |
| P3 (3) | [Concurrent Web Crawler (new)](p3-concurrent-web-crawler/README.md) | 3 | 0 | 2021-08-10 | 2020-04-10 | phone screen · onsite | `p3-concurrent-web-crawler` |
| P4 (2) | [Machine Message Router (new)](p4-machine-message-router/README.md) | 1 | 0 | 2026-08-12 | 2026-08-12 | phone screen | `p4-machine-message-router` |
| P4 (2) | [Skip List (new)](p4-skip-list/README.md) | 1 | 0 | 2026-08-12 | 2026-08-12 | phone screen | `p4-skip-list` |
| P4 (2) | [Set with Snapshots (new)](p4-versioned-snapshot-set/README.md) | 1 | 0 | 2026-08-07 | 2026-08-07 | phone screen | `p4-versioned-snapshot-set` |
| P4 (2) | [Ranking Annotators by Label Quality (new)](re/p4-re-mislabeling-annotator/README.md) | 1 | 0 | 2026-07-07 | 2026-07-07 | onsite | `re/p4-re-mislabeling-annotator` |
| P4 (2) | [Online Assessment 5 (new)](p4-online-assessment-5/README.md) | 2 | 0 | 2025-01-29 | 2024-10-30 | OA | `p4-online-assessment-5` |
| P4 (1) | [K-th Smallest Entry in a Sorted Matrix (new)](p4-kth-smallest-sorted-matrix/README.md) | 1 | 0 | 2026-06-09 | 2026-06-09 | phone screen | `p4-kth-smallest-sorted-matrix` |
| P4 (1) | [Best Grid Path with K Row Skips](p4-grid-path-limited-jumps/README.md) | 1 | 0 | 2026-05-27 | 2026-05-27 | onsite | `p4-grid-path-limited-jumps` |
| P4 (1) | [Multi-Head Self-Attention in NumPy (new)](re/p4-re-multi-head-attention/README.md) | 1 | 0 | 2026-04-25 | 2026-04-25 | onsite | `re/p4-re-multi-head-attention` |
| P4 (1) | [Restart Strategies under a Known Mean (Las Vegas)](math/p2-re-restart-strategy-math/README.md) | 1 | 0 | 2026-04-19 | 2026-04-19 | onsite | `math/p2-re-restart-strategy-math` |
| P4 (1) | [Restart Cutoff from Runtime Samples (new)](re/p4-re-restart-cutoff-from-samples/README.md) | 1 | 0 | 2026-04-19 | 2026-04-19 | onsite | `re/p4-re-restart-cutoff-from-samples` |
| P4 (1) | [Text Editor: Buffer, Undo, Autocomplete](re/p2-re-text-editor/README.md) | 1 | 0 | 2026-04-04 | 2026-04-04 | phone screen | `re/p2-re-text-editor` |
| P4 (1) | [Mini-Batch Data Loader (new)](re/p4-re-mini-batch-data-loader/README.md) | 1 | 0 | 2026-02-04 | 2026-02-04 | phone screen | `re/p4-re-mini-batch-data-loader` |
| P4 (1) | [Alien Dictionary (new)](p4-alien-dictionary/README.md) | 1 | 0 | 2026-01-24 | 2026-01-24 | phone screen | `p4-alien-dictionary` |
| P4 (1) | [In-Order Display of Streamed Responses (new)](p4-streamed-responses-in-order/README.md) | 1 | 0 | 2025-04-24 | 2025-04-24 | phone screen | `p4-streamed-responses-in-order` |
| P4 (1) | [Most Wall Hits on a Number Line (new)](p4-maximize-wall-hits/README.md) | 1 | 0 | 2024-09-28 | 2024-09-28 | OA | `p4-maximize-wall-hits` |
| P4 (1) | [Online Assessment 6 (new)](p4-online-assessment-6/README.md) | 1 | 0 | 2024-07-19 | 2024-07-19 | OA | `p4-online-assessment-6` |
| P4 (1) | [Spreadsheet with Cell Dependencies (OpenSheet)](p4-spreadsheet-dependencies/README.md) | 1 | 0 | 2023-08-14 | 2023-08-14 | phone screen | `p4-spreadsheet-dependencies` |
| P4 (1) | [cd Command / Path Resolution](p4-cd-command/README.md) | 1 | 0 | 2023-02-22 | 2023-02-22 | phone screen | `p4-cd-command` |
| P4 (1) | [Largest Side With No Square Over the Limit (new)](p4-largest-square-under-sum-limit/README.md) | 1 | 0 | 2021-12-11 | 2021-12-11 | OA | `p4-largest-square-under-sum-limit` |
| P4 (1) | [LRU Cache (new)](p4-lru-cache/README.md) | 1 | 0 | 2021-08-10 | 2021-08-10 | onsite | `p4-lru-cache` |

## Pages whose folder tier and priority differ by two or more levels

- [In-Memory SQL-like Database](p4-in-memory-database/README.md): folder tier p4, priority P2 (reported more
  often than its tier suggests)
- [Restart Strategies under a Known Mean (Las Vegas)](math/p2-re-restart-strategy-math/README.md): folder tier
  p2, priority P4 (reported less often than its tier suggests)
- [Text Editor: Buffer, Undo, Autocomplete](re/p2-re-text-editor/README.md): folder tier p2, priority P4
  (reported less often than its tier suggests)

## Pages without frequency data

These pages match no fastprep problem; review them by their folder tier for now.

| Folder tier | Problem | Folder |
| --- | --- | --- |
| p2 | [Shard Rebalancing with an Overlap Limit](p2-shard-rebalance/README.md) | `p2-shard-rebalance` |
| p2 | [Version Dependency](re/p2-re-version-dependency/README.md) | `re/p2-re-version-dependency` |
| p4 | [Job Scheduler Bug Hunt](p4-job-scheduler-debug/README.md) | `p4-job-scheduler-debug` |
| p4 | [PyTorch Code Reading & Extension](re/p4-re-pytorch-code-reading/README.md) | `re/p4-re-pytorch-code-reading` |
| p4 | [RL Training Loop Bug Hunt](re/p4-re-rl-training-debug/README.md) | `re/p4-re-rl-training-debug` |
| p4 | [Rate Limiter Bug Hunt](p4-rate-limiter-debug/README.md) | `p4-rate-limiter-debug` |
| p4 | [Time-Travel Key-Value Store](p4-time-based-kv-store/README.md) | `p4-time-based-kv-store` |
