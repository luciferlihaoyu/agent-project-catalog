# langbot-app/LangBot

| 项 | 值（2026-12-10 GitHub API 实测） |
|---|---|
| 仓库 | https://github.com/langbot-app/LangBot |
| ⭐ | 20,611（forks 1,942，fork 率 9.4%） |
| 语言 / 协议 | Python / Apache-2.0 |
| Open Issues | 74（对 2.06 万星 = 0.36%，极干净） |
| 最近推送 | 2026-12-09（创建 2022-12-07 · 老项目持续活跃） |
| Topics | agent, coze, deepseek, dify, dingtalk, discord, feishu, kook |
| 官网 | https://space.langbot.app/cloud |
| 收录 | GitHub Trending 每日精选 2026-12-10（+265/日） |

## 一句话
生产级多平台智能机器人开发平台——把「哪个 IM + 哪个模型 + 哪个编排框架」做成可插拔矩阵，一套 agent 同时上 Discord / Slack / LINE / Telegram / 微信（企微、公众号）/ 飞书 / 钉钉 / QQ / Matrix。

## 为什么值得关注
- **覆盖面是它最硬的护城河**：9 类 IM 平台 + 十余种模型/编排上游（ChatGPT、DeepSeek、Dify、n8n、Langflow、Coze、Claude、Gemini、GLM、Ollama、SiliconFlow、Kimi，README 甚至直接列了 openclaw / hermes agent / deerflow）。
- **不是「接个 LLM 的机器人」，是矩阵**：Agent 编排、知识库、插件系统三层齐备，2 万星 + 74 open issues（0.36%）说明它在被真跑，而不是被收藏。
- **2022 年立项、至今每日推送**——跨过 LLM 三代模型换代还活着，是这类胶水层里少见的长期项目；Apache-2.0 商用友好。
- 对本库的意义：想做社群/客服 agent，这是目前最省事的一层；相比 `n8n-io/n8n`（通用工作流）它更专注 IM 场景，相比 `CopilotKit/OpenBot`（agent 治理）它更靠前端交付。

## ⚠️ 局限
- 平台接入越多，**各平台 API 变更的维护负担越重**，选它等于把 IM 兼容性外包给这个项目。
- 企微/公众号/钉钉接入涉及企业资质与合规，落地前确认账号权限。
