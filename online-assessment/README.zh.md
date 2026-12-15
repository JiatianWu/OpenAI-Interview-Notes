# 在线测评（OA）

[English](README.md) · [中文](README.zh.md)

在线测评（online assessment）里由系统自动评分的题组，和只收电话面、现场面题目的 [`coding/`](../coding/) 分开存放。测评本身的形式见 [面试流程](../INTERVIEW-PROCESS.zh.md#怎么拿到面试)。

这些题的练法和面试轮次的题不一样：

- 每道题由隐藏测试用例评分，没有人追问你的设计和取舍。
- 每道题按给定签名写一个函数，而不是写一个在多次调用之间保存状态的类。
- 一套题里的几个部分是互不相关的题。只有一道题的页面，Part 2 是同一个函数的加难版，不是在同一份代码上加新需求。
- 复杂度看数据范围：`n <= 10**5` 时，目标是 `O(n log n)` 或更好。

按算法专题（图与 BFS、动态规划、双指针、前缀和、网格模拟）掐着表练即可。

## 优先级

计算方法见 [编程题优先级清单](../coding/PRIORITY.zh.md#怎么算的)。数据快照日期：2026-12-14。

| 优先级 | 题目 | 报告次数 | 近 30 天 | 最近出现 | 首次出现 | 环节 | 目录 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| P1（6 分） | [应届生在线测评（OA）](p2-new-grad-online-assessment/README.zh.md) | 6 | 0 | 2026-10-27 | 2026-09-28 | OA · 电话面 | `p2-new-grad-online-assessment` |
| P2（5 分） | [在线测评（OA）4（新）](p2-online-assessment-4/README.zh.md) | 4 | 0 | 2026-10-27 | 2026-03-09 | OA | `p2-online-assessment-4` |
| P2（5 分） | [应届生在线测评（OA）2](p3-new-grad-online-assessment-2/README.zh.md) | 3 | 0 | 2026-10-12 | 2026-09-28 | OA | `p3-new-grad-online-assessment-2` |
| P2（4 分） | [应届生在线测评（OA）3](p3-new-grad-online-assessment-3/README.zh.md) | 2 | 0 | 2026-09-29 | 2026-09-28 | OA | `p3-new-grad-online-assessment-3` |
| P4（2 分） | [在线测评（OA）5（新）](p4-online-assessment-5/README.zh.md) | 2 | 0 | 2025-01-29 | 2024-10-30 | OA | `p4-online-assessment-5` |
| P4（1 分） | [数轴上的最多撞墙次数（新）](p4-maximize-wall-hits/README.zh.md) | 1 | 0 | 2024-09-28 | 2024-09-28 | OA | `p4-maximize-wall-hits` |
| P4（1 分） | [在线测评（OA）6（新）](p4-online-assessment-6/README.zh.md) | 1 | 0 | 2024-07-19 | 2024-07-19 | OA | `p4-online-assessment-6` |
| P4（1 分） | [任一正方形的和都不超过上限的最大边长（新）](p4-largest-square-under-sum-limit/README.zh.md) | 1 | 0 | 2021-12-11 | 2021-12-11 | OA | `p4-largest-square-under-sum-limit` |
