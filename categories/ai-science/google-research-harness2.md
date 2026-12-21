# google-research/harness2

> 仓库：https://github.com/google-research/harness2 · ⭐ 30,912（2026-12-21 API 实测） · Python · License: Apache-2.0

**一句话：** Recursive Agent Harnessing for an Open World —— Google Research 把「harness 本身」做成递归优化对象的框架（arXiv 2610.14224）。

## 关键数据（2026-12-21 API 实测）

| 项 | 值 |
|---|---|
| ⭐ Stars | 30,912（今日 +352） |
| 🍴 Forks | 3,077（fork 率 10.0%） |
| Open Issues | 233 |
| Topics | 无 |
| 首页 | https://harness2.github.io |
| 创建时间 | 2026-10-06 |
| 最后推送 | 2026-11-02 |

## 为什么值得关注

- **harness 从「手写配置」变成「可优化系统」**：任务级用 Propose–Probe–Compose 提改动、探测行为差异、合成新 harness，不依赖 ground-truth；harnessing 级把「采纳的 harness + 有证据的教训」写进持久 improvement harness 喂给下一任务，模型权重全程不动。
- 论文 + 官网 + benchmark 指南（JobBench 等三个职业 benchmark）齐备，`uv pip install -e '.[render]'` 后 `harness2 --bench jb --mode parallel` 可复跑，属可复现研究型发布。
- 两个半月 3 万星、10.0% fork 率说明已被拿来实验；与已收录的 google-research/paper-orchestra 同属 Google Research 的 agent 编排研究线。
- ⚠️ 最后推送 2026-11-02（论文型发布仓画像），热度高于活跃度；适合当 harness 评测/自优化管线底座做预研，别当现成生产依赖。
