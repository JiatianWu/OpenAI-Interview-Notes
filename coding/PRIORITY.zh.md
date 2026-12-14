# 题目优先级清单

[English](PRIORITY.md) · [中文](PRIORITY.zh.md)

按出现的频次和最近一次出现的时间，给 `coding/` 下的每道题定一个复习优先级。数据快照日期：2026-12-14。

## 怎么算的

- 数据：fastprep.io 公开题库里公司为 OpenAI 的 106 道题，包括每道题的报告次数、最近几次报告的日期、首次和最近出现的日期。每道题对应到覆盖它的页面；同一道面试题既有口述推导页又有编码页时，两页共用这道题的数据。
- 报告次数：一页对应多个条目时（站上常把一道题按 Part 拆成几条，同一份报告会同时出现在几条里），把各条目的报告日期取并集，同一天的报告算一次。站上只显示最近 5 次的日期，条目的报告次数比可见的日期多时，再加上多出来的部分（取各条目中最大的差值）。
- 频次分：1 次 1 分，2 次 2 分，3–4 次 3 分，5–9 次 4 分，10–19 次 5 分，20 次及以上 6 分。
- 时效分：最近一次出现在 30 天以内 3 分，31–90 天 2 分，91–180 天 1 分，更早 0 分。
- 优先级：两项相加，8 分及以上为 P0，6–7 分为 P1，4–5 分为 P2，3 分为 P3，2 分及以下为 P4。同一优先级内按总分、最近出现日期、报告次数排序。
- “近 30 天”是最近 30 天内的报告次数。目录名里的 `p0`–`p4` 是各页面原有的档位，和这里的优先级分开计算；两者相差两档及以上的页面在清单后面单独列出。
- 标“（新）”的是这次为补齐题库缺口新增的页面。

## 清单（66 页）

| 优先级 | 题目 | 报告次数 | 近 30 天 | 最近出现 | 首次出现 | 环节 | 目录 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P0（9 分） | [感染扩散（网格元胞自动机）](re/p0-re-infection-spread/README.zh.md) | 28 | 1 | 2026-12-02 | 2026-05-11 | 电话面 · 现场面 | `re/p0-re-infection-spread` |
| P1（7 分） | [矩形覆盖计数（新）](re/p1-re-rectangle-coverage-counts/README.zh.md) | 6 | 3 | 2026-12-13 | 2026-10-26 | 电话面 · 现场面 | `re/p1-re-rectangle-coverage-counts` |
| P1（7 分） | [Transformer 找 bug](re/p1-re-transformer-bug-hunt/README.zh.md) | 6 | 1 | 2026-12-10 | 2026-04-16 | 电话面 · 现场面 | `re/p1-re-transformer-bug-hunt` |
| P1（7 分） | [三张牌的牌型与弃牌](p1-poker-hands/README.zh.md) | 7 | 1 | 2026-12-07 | 2026-09-21 | 电话面 | `p1-poker-hands` |
| P1（7 分） | [含噪标注者](re/p1-re-noisy-annotators/README.zh.md) | 5 | 1 | 2026-12-07 | 2026-09-16 | 电话面 | `re/p1-re-noisy-annotators` |
| P1（7 分） | [前缀矩阵连乘：Autograd、手写反向、Hillis–Steele 扫描](re/p1-re-autograd-hillis-steele/README.zh.md) | 7 | 1 | 2026-11-30 | 2019-02-13 | OA · 电话面 · 现场面 | `re/p1-re-autograd-hillis-steele` |
| P1（7 分） | [流式熵计算](re/p1-re-streaming-entropy/README.zh.md) | 6 | 1 | 2026-11-30 | 2026-04-19 | 电话面 · 现场面 | `re/p1-re-streaming-entropy` |
| P1（7 分） | [关注图与两跳推荐（社交网络）](re/p0-re-social-network/README.zh.md) | 19 | 0 | 2026-10-16 | 2026-05-08 | 电话面 · 现场面 | `re/p0-re-social-network` |
| P1（7 分） | [GPU 额度账本](p1-gpu-credits/README.zh.md) | 18 | 0 | 2026-09-29 | 2024-11-10 | 电话面 · 现场面 | `p1-gpu-credits` |
| P1（6 分） | [应届生在线测评（OA）](p2-new-grad-online-assessment/README.zh.md) | 6 | 0 | 2026-10-27 | 2026-09-28 | OA · 电话面 | `p2-new-grad-online-assessment` |
| P1（6 分） | [滑动窗口事件聚合](p2-event-window-aggregation/README.zh.md) | 6 | 0 | 2026-10-26 | 2026-05-13 | 电话面 · 现场面 | `p2-event-window-aggregation` |
| P1（6 分） | [可持久化 KV 存储：自定义序列化](p1-durable-kv-store/README.zh.md) | 8 | 0 | 2026-10-22 | 2025-11-12 | 电话面 · 现场面 | `p1-durable-kv-store` |
| P1（6 分） | [容错工作队列](p1-fault-tolerant-work-queue/README.zh.md) | 7 | 0 | 2026-10-16 | 2026-08-13 | 电话面 · 现场面 | `p1-fault-tolerant-work-queue` |
| P1（6 分） | [NumPy 1-NN 写成一层 Wx+b](re/p1-re-numpy-1nn-affine/README.zh.md) | 5 | 0 | 2026-09-24 | 2026-07-06 | 电话面 | `re/p1-re-numpy-1nn-affine` |
| P1（6 分） | [IPv4 / CIDR 迭代器](p2-ipv4-cidr-iterator/README.zh.md) | 5 | 0 | 2026-09-22 | 2025-10-31 | 电话面 · 现场面 | `p2-ipv4-cidr-iterator` |
| P1（6 分） | [集群节点计数与拓扑（树上消息传递）](p1-cluster-count-topology/README.zh.md) | 12 | 0 | 2026-09-10 | 2025-11-12 | 电话面 · 现场面 | `p1-cluster-count-topology` |
| P2（5 分） | [反馈延迟一轮的二分查找](re/p3-re-guess-number-delayed/README.zh.md) | 2 | 1 | 2026-11-17 | 2026-09-05 | 电话面 | `re/p3-re-guess-number-delayed` |
| P2（5 分） | [在线测评（OA）4（新）](p2-online-assessment-4/README.zh.md) | 4 | 0 | 2026-10-27 | 2026-03-09 | OA | `p2-online-assessment-4` |
| P2（5 分） | [五张牌扑克：发牌、比牌与日志（新）](p2-five-card-poker/README.zh.md) | 3 | 0 | 2026-10-13 | 2026-08-31 | 电话面 | `p2-five-card-poker` |
| P2（5 分） | [应届生在线测评（OA）2](p3-new-grad-online-assessment-2/README.zh.md) | 3 | 0 | 2026-10-12 | 2026-09-28 | OA | `p3-new-grad-online-assessment-2` |
| P2（5 分） | [内存分配器](re/p1-re-memory-allocator/README.zh.md) | 4 | 0 | 2026-10-08 | 2026-07-07 | 电话面 | `re/p1-re-memory-allocator` |
| P2（5 分） | [聊天机器人重构](p2-chat-bot-refactoring/README.zh.md) | 3 | 0 | 2026-10-07 | 2026-02-16 | 电话面 | `p2-chat-bot-refactoring` |
| P2（5 分） | [类 SQL 的内存数据库](p4-in-memory-database/README.zh.md) | 7 | 0 | 2026-09-09 | 2024-04-20 | 电话面 · 现场面 | `p4-in-memory-database` |
| P2（4 分） | [通知发送限流器（新）](p2-notification-send-limiter/README.zh.md) | 1 | 1 | 2026-12-04 | 2026-12-04 | 电话面 | `p2-notification-send-limiter` |
| P2（4 分） | [电梯调度（新）](p2-elevator-scheduling/README.zh.md) | 2 | 0 | 2026-11-06 | 2026-10-30 | 电话面 | `p2-elevator-scheduling` |
| P2（4 分） | [国际象棋走子校验（新）](p2-chess-move-validation/README.zh.md) | 2 | 0 | 2026-10-08 | 2026-09-09 | 电话面 | `p2-chess-move-validation` |
| P2（4 分） | [朋友圈（新）](p2-friend-circles/README.zh.md) | 2 | 0 | 2026-10-08 | 2026-09-09 | 电话面 · 现场面 | `p2-friend-circles` |
| P2（4 分） | [应届生在线测评（OA）3](p3-new-grad-online-assessment-3/README.zh.md) | 2 | 0 | 2026-09-29 | 2026-09-28 | OA | `p3-new-grad-online-assessment-3` |
| P2（4 分） | [ModalLock 与 FairModalLock](p3-modal-lock/README.zh.md) | 2 | 0 | 2026-09-27 | 2026-08-27 | 电话面 | `p3-modal-lock` |
| P2（4 分） | [agent 工具调用的并发调度器](re/p3-re-agent-tool-scheduler/README.zh.md) | 2 | 0 | 2026-09-15 | 2026-08-27 | 电话面 | `re/p3-re-agent-tool-scheduler` |
| P2（4 分） | [怪兽对战](p2-monster-battle/README.zh.md) | 4 | 0 | 2026-08-18 | 2026-03-17 | 电话面 · 现场面 | `p2-monster-battle` |
| P2（4 分） | [玩具语言的类型推断](re/p2-re-type-inference/README.zh.md) | 3 | 0 | 2026-07-13 | 2025-03-26 | 电话面 · 现场面 | `re/p2-re-type-inference` |
| P2（4 分） | [数据标注任务调度](re/p1-re-labeling-task-scheduler/README.zh.md) | 3 | 0 | 2026-07-10 | 2026-04-19 | 电话面 · 现场面 | `re/p1-re-labeling-task-scheduler` |
| P2（4 分） | [可恢复迭代器（一维、二维到任意深度）](p3-resumable-iterator/README.zh.md) | 4 | 0 | 2026-06-19 | 2024-08-04 | 电话面 | `p3-resumable-iterator` |
| P3（3 分） | [灯塔光束与重尾分布](math/p4-re-cauchy-lighthouse/README.zh.md) | 1 | 0 | 2026-11-10 | 2026-11-10 | 电话面 | `math/p4-re-cauchy-lighthouse` |
| P3（3 分） | [点光源：采样、检验与拟合（新）](re/p3-re-light-source-mle/README.zh.md) | 1 | 0 | 2026-11-10 | 2026-11-10 | 电话面 | `re/p3-re-light-source-mle` |
| P3（3 分） | [自适应校准误差（新）](re/p3-re-adaptive-calibration-error/README.zh.md) | 1 | 0 | 2026-11-06 | 2026-11-06 | 电话面 | `re/p3-re-adaptive-calibration-error` |
| P3（3 分） | [预算有限的隐藏状态搜索（新）](p3-budgeted-hidden-state-search/README.zh.md) | 1 | 0 | 2026-10-09 | 2026-10-09 | 现场面 | `p3-budgeted-hidden-state-search` |
| P3（3 分） | [值班告警路由（新）](p3-on-call-routing/README.zh.md) | 1 | 0 | 2026-10-09 | 2026-10-09 | 电话面 | `p3-on-call-routing` |
| P3（3 分） | [带检查点的链表](p4-checkpointed-linked-list/README.zh.md) | 1 | 0 | 2026-10-06 | 2026-10-06 | 电话面 | `p4-checkpointed-linked-list` |
| P3（3 分） | [带撤销的矩形画板](p3-rectangle-board/README.zh.md) | 1 | 0 | 2026-10-01 | 2026-10-01 | 电话面 | `p3-rectangle-board` |
| P3（3 分） | [全局与单用户限流器（新）](p3-global-and-user-rate-limiter/README.zh.md) | 1 | 0 | 2026-09-26 | 2026-09-26 | 现场面 | `p3-global-and-user-rate-limiter` |
| P3（3 分） | [日志流查询（新）](p3-log-stream-queries/README.zh.md) | 1 | 0 | 2026-09-26 | 2026-09-26 | 电话面 | `p3-log-stream-queries` |
| P3（3 分） | [从零实现交叉熵损失](re/p4-re-cross-entropy-loss/README.zh.md) | 2 | 0 | 2026-09-03 | 2026-07-10 | 电话面 | `re/p4-re-cross-entropy-loss` |
| P3（3 分） | [分片矩阵乘法：前向、反向与找 bug](re/p4-re-sharded-matmul-backprop/README.zh.md) | 2 | 0 | 2026-07-31 | 2026-07-12 | 现场面 | `re/p4-re-sharded-matmul-backprop` |
| P3（3 分） | [并发网页爬虫（新）](p3-concurrent-web-crawler/README.zh.md) | 3 | 0 | 2021-08-10 | 2020-04-10 | 电话面 · 现场面 | `p3-concurrent-web-crawler` |
| P4（2 分） | [机器消息路由（新）](p4-machine-message-router/README.zh.md) | 1 | 0 | 2026-08-12 | 2026-08-12 | 电话面 | `p4-machine-message-router` |
| P4（2 分） | [跳表（新）](p4-skip-list/README.zh.md) | 1 | 0 | 2026-08-12 | 2026-08-12 | 电话面 | `p4-skip-list` |
| P4（2 分） | [带快照的集合（新）](p4-versioned-snapshot-set/README.zh.md) | 1 | 0 | 2026-08-07 | 2026-08-07 | 电话面 | `p4-versioned-snapshot-set` |
| P4（2 分） | [按标注质量给标注者排名（新）](re/p4-re-mislabeling-annotator/README.zh.md) | 1 | 0 | 2026-07-07 | 2026-07-07 | 现场面 | `re/p4-re-mislabeling-annotator` |
| P4（2 分） | [在线测评（OA）5（新）](p4-online-assessment-5/README.zh.md) | 2 | 0 | 2025-01-29 | 2024-10-30 | OA | `p4-online-assessment-5` |
| P4（1 分） | [有序矩阵中第 k 小的元素（新）](p4-kth-smallest-sorted-matrix/README.zh.md) | 1 | 0 | 2026-06-09 | 2026-06-09 | 电话面 | `p4-kth-smallest-sorted-matrix` |
| P4（1 分） | [最多跳过 K 行的网格最优路径](p4-grid-path-limited-jumps/README.zh.md) | 1 | 0 | 2026-05-27 | 2026-05-27 | 现场面 | `p4-grid-path-limited-jumps` |
| P4（1 分） | [用 NumPy 实现多头自注意力（新）](re/p4-re-multi-head-attention/README.zh.md) | 1 | 0 | 2026-04-25 | 2026-04-25 | 现场面 | `re/p4-re-multi-head-attention` |
| P4（1 分） | [只知道均值时的重启策略（Las Vegas）](math/p2-re-restart-strategy-math/README.zh.md) | 1 | 0 | 2026-04-19 | 2026-04-19 | 现场面 | `math/p2-re-restart-strategy-math` |
| P4（1 分） | [从运行时间样本求重启截断阈值（新）](re/p4-re-restart-cutoff-from-samples/README.zh.md) | 1 | 0 | 2026-04-19 | 2026-04-19 | 现场面 | `re/p4-re-restart-cutoff-from-samples` |
| P4（1 分） | [文本编辑器：缓冲区、撤销、补全](re/p2-re-text-editor/README.zh.md) | 1 | 0 | 2026-04-04 | 2026-04-04 | 电话面 | `re/p2-re-text-editor` |
| P4（1 分） | [小批量数据加载器（新）](re/p4-re-mini-batch-data-loader/README.zh.md) | 1 | 0 | 2026-02-04 | 2026-02-04 | 电话面 | `re/p4-re-mini-batch-data-loader` |
| P4（1 分） | [外星词典（新）](p4-alien-dictionary/README.zh.md) | 1 | 0 | 2026-01-24 | 2026-01-24 | 电话面 | `p4-alien-dictionary` |
| P4（1 分） | [按请求顺序显示流式响应（新）](p4-streamed-responses-in-order/README.zh.md) | 1 | 0 | 2025-04-24 | 2025-04-24 | 电话面 | `p4-streamed-responses-in-order` |
| P4（1 分） | [数轴上的最多撞墙次数（新）](p4-maximize-wall-hits/README.zh.md) | 1 | 0 | 2024-09-28 | 2024-09-28 | OA | `p4-maximize-wall-hits` |
| P4（1 分） | [在线测评（OA）6（新）](p4-online-assessment-6/README.zh.md) | 1 | 0 | 2024-07-19 | 2024-07-19 | OA | `p4-online-assessment-6` |
| P4（1 分） | [带单元格依赖的电子表格（OpenSheet）](p4-spreadsheet-dependencies/README.zh.md) | 1 | 0 | 2023-08-14 | 2023-08-14 | 电话面 | `p4-spreadsheet-dependencies` |
| P4（1 分） | [cd 命令 / 路径解析](p4-cd-command/README.zh.md) | 1 | 0 | 2023-02-22 | 2023-02-22 | 电话面 | `p4-cd-command` |
| P4（1 分） | [任一正方形的和都不超过上限的最大边长（新）](p4-largest-square-under-sum-limit/README.zh.md) | 1 | 0 | 2021-12-11 | 2021-12-11 | OA | `p4-largest-square-under-sum-limit` |
| P4（1 分） | [LRU 缓存（新）](p4-lru-cache/README.zh.md) | 1 | 0 | 2021-08-10 | 2021-08-10 | 现场面 | `p4-lru-cache` |

## 目录档位和清单优先级相差两档及以上的页面

- [类 SQL 的内存数据库](p4-in-memory-database/README.zh.md)：目录档位 p4，清单优先级 P2（数据显示更常见）
- [只知道均值时的重启策略（Las Vegas）](math/p2-re-restart-strategy-math/README.zh.md)：目录档位 p2，清单优先级 P4（数据显示更少见）
- [文本编辑器：缓冲区、撤销、补全](re/p2-re-text-editor/README.zh.md)：目录档位 p2，清单优先级 P4（数据显示更少见）

## 没有频次数据的页面

这些页面在 fastprep 上没有对应的题，暂时按目录原有的档位复习。

| 目录档位 | 题目 | 目录 |
| --- | --- | --- |
| p2 | [带重叠上限的分片再平衡](p2-shard-rebalance/README.zh.md) | `p2-shard-rebalance` |
| p2 | [版本依赖](re/p2-re-version-dependency/README.zh.md) | `re/p2-re-version-dependency` |
| p4 | [PyTorch 读代码与扩展](re/p4-re-pytorch-code-reading/README.zh.md) | `re/p4-re-pytorch-code-reading` |
| p4 | [任务调度器找 bug](p4-job-scheduler-debug/README.zh.md) | `p4-job-scheduler-debug` |
| p4 | [强化学习训练循环找 bug](re/p4-re-rl-training-debug/README.zh.md) | `re/p4-re-rl-training-debug` |
| p4 | [按时间点查询的 KV 存储](p4-time-based-kv-store/README.zh.md) | `p4-time-based-kv-store` |
| p4 | [限流器找 bug](p4-rate-limiter-debug/README.zh.md) | `p4-rate-limiter-debug` |
