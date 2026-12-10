# hindsightai/hindsight

| 项 | 值（2026-12-10 GitHub API 实测） |
|---|---|
| 仓库 | https://github.com/hindsightai/hindsight |
| ⭐ | 68,352（forks 8,214，fork 率 12.0%） |
| 语言 / 协议 | Python / MIT |
| Open Issues | 209（对 6.84 万星 = 0.31%，健康） |
| 最近推送 | 2026-12-09（创建 2025-10-30 · 立项约 13 个月） |
| Topics | agentic-ai, agents, ai-memory, memory |
| 官网 | https://hindsight.ai/oss |
| 收录 | GitHub Trending 每日精选 2026-12-10（+1,573/日，当日全场第一） |

## 一句话
给 agent 的「会学习的记忆」——不是一次性写入的向量仓库，而是把记录 → 检索 → 使用结果反馈回排序/权重的闭环。

## 为什么值得关注
- **13 个月 6.84 万星、当日 +1,573 全场第一**，是 agent memory 赛道里罕见的体量与增速组合；fork 率 12% 说明真有人在集成而非纯收藏。
- **赛道痛点抓得准**：记忆的问题从来不是「存不下」，而是「记错了还在用」。Hindsight 主打的是记忆的自我修正（learns），而不是又一个 embedding 检索封装。
- **MIT + 209 open issues / 6.8 万星（0.31%）**，工程卫生在同类项目里属上游水平，可商用、可嵌入。
- 与本库已收录的 `garrytan/gbrain`（agent 大脑）、`block/buzz`（共享上下文）构成同一层竞争：agent 的差异化正从「换模型」转向「记得住什么、记得对什么」。

## ⚠️ 局限
- 描述只有一句话（"Agent Memory That Learns"），具体机制需读源码/官网确认，「learns」是否指训练反馈还是启发式重排，要自己验证。
- 记忆类项目普遍缺**可审计性与遗忘机制**，上线前确认能否解释「为什么这么记」。
