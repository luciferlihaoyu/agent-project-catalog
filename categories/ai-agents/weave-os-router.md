# weave-os/router

| 项 | 值（2026-12-13 GitHub API 实测） |
|---|---|
| 仓库 | https://github.com/weave-os/router |
| ⭐ | 6,307 |
| 语言 / 协议 | Go / Apache-2.0 |
| 最近更新 | 2026-12-13（当日） |
| 官网 | https://weaveos.com/products/router |
| 收录 | GitHub Trending 每日精选 2026-12-13（+293/日） |

## 一句话
agentic systems 的模型路由器 —— 每个 prompt <50ms 路由到最合适的模型，仅改一个 endpoint 省 40-70% 成本。

## 关键数据
- fork 508（fork 率 8.1%，典型「当基础设施用不当代码改」）
- open issues 491（偏多，路由质量与模型覆盖是持续战场）
- topics: agentic-coding, ai-gateway, anthropic, claude-code, codex, model-router, openai-compatible
- 创建 2026-04-27，当日仍在推送

## 为什么值得关注
- agent 时代的「成本层」：coding agent 的 token 账单是真金白银，把「哪个 prompt 该用哪个模型」做成 <50ms 的自动决策，直击痛点
- OpenAI 兼容接口，接入成本≈改一个 base URL；topics 明确面向 claude-code/codex 场景
- 与已收录的 LiteLLM 类网关同赛道，差异化在「为 agentic 负载特调」+ 低延迟路由
- ⚠️ 491 open issues 提醒成熟度仍在爬坡：路由决策质量直接决定省不省钱，先小流量灰度再全量
