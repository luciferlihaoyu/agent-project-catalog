# hatchet-dev/hatchet

- **URL**: https://github.com/hatchet-dev/hatchet
- **语言**: Go
- **协议**: MIT
- **星标**: 8,763（今日 +35）
- **Fork**: 597（fork 率 6.8%）
- **Issues**: 62
- **首次入库**: 2027-01-01
- **创建**: 2023-12-15 | 最后推送: 2026-12-31
- **首页**: https://hatchet.run
- **Topics**: concurrency / dag / distributed / distributed-systems / durable-execution / event-driven / fastapi / golang

## 一句话描述

Go 写的后台任务 / AI agent / 持久工作流编排引擎 —— DAG + 并发 + 事件驱动 + durable execution，MIT。

## 关键数据

| 项 | 值 |
|---|---|
| ⭐ Stars | 8,763（今日 +35） |
| 🍴 Forks | 597（fork 率 6.8%） |
| Open Issues | 62 |
| Topics | concurrency, dag, distributed, distributed-systems, durable-execution, event-driven, fastapi, golang |
| 首页 | https://hatchet.run |
| 创建 | 2023-12-15 |
| 最后推送 | 2026-12-31 |

## 为什么值得关注

- 「durable execution」在 agent 时代的价值：一次跑几小时的 agent 任务，中途进程挂了要能从断点续跑 —— hatchet 就是这一格的 Go 实现，对标 Temporal 但更轻、有 FastAPI 集成。
- 8,763 星、仅 62 issues、fork 率 6.8%（当基建用不改源码的画像）、3 年老仓当日仍在推送，维护状态健康。
- 与库内 deer-flow（agent harness）、LoopForge（交付编排）互补：一个管「骨架」，一个管「执行持久化与调度」。
- MIT，可自托管，适合给自家 agent 流水线做任务队列 + 重试 + 并发控制。
