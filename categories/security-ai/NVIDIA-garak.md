# NVIDIA/garak

> 仓库：https://github.com/NVIDIA/garak · ⭐ 11,891（2026-12-22 API 实测） · Python · License: Apache-2.0

**一句话：** the LLM vulnerability scanner —— NVIDIA 出品的 LLM 漏洞扫描器：把 prompt 注入、越狱、数据泄露、毒性、幻觉等失效模式做成可自动跑的探针集 + 打分器。

## 关键数据（2026-12-22 API 实测）

| 项 | 值 |
|---|---|
| ⭐ Stars | 11,891（今日 +678） |
| 🍴 Forks | 1,823（fork 率 15.3%） |
| Open Issues | 726 |
| Topics | ai, llm-evaluation, llm-security, security-scanners, vulnerability-assessment |
| 首页 | https://discord.gg/uVch4puUCs |
| 创建时间 | 2023-05-10 |
| 最后推送 | 2026-12-17 |

## 为什么值得关注

- **「LLM 安全扫描」已经进入老基建阶段**：2023 年建仓的仓库今天靠 +678 回榜，说明它正在变成「像 trivy 一样默认装进 CI」的那类东西；新玩家拼的是探针覆盖度，不是概念。
- 15.3% fork 率 + 726 issues（6% 对 1.2 万星）说明社区真在往里加 probe，但 PR 合并偏慢；上生产锁版本、只跑自己关心的 probe 子集。
- 与已收录的 SkillSpector、Decepticon、OpenHack、codex-security 拼出「探针库 + harness + 带证据 PoC」完整三段，garak 是探针库那一格的权威实现。
- ⚠️ 仅限合法授权测试场景；扫描结果会有假阳性，别把打分当审计结论。
