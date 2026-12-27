# google/or-tools

> 仓库：https://github.com/google/or-tools · ⭐ 15,315（2026-12-27 API 实测） · C++ · License: Apache-2.0

**一句话：** Google 的运筹优化工具箱 —— 线性/混合整数规划、约束规划（CP-SAT）、路径规划（VRP）与调度算法一仓齐全，11 年老仓、今天还在推送。

## 关键数据（2026-12-27 API 实测）

| 项 | 值 |
|---|---|
| ⭐ Stars | 15,315（今日 +207） |
| 🍴 Forks | 2,677（fork 率 17.5%） |
| Open Issues | 137 |
| Topics | combinatorial-optimization, linear-programming, operations-research, optimization, or-tools |
| 首页 | https://developers.google.com/optimization/ |
| 创建时间 | 2015-02-21 |
| 最后推送 | 2026-12-24 |

## 为什么值得关注

- agent 开始做「带硬约束的决策」：排班、路径、预算分配、资源调度 —— LLM 给方案、solver 做可行性验证，CP-SAT 的 Python/C++/Java/C# 建模接口配 LLM 生成模型代码几乎零门槛。
- 后端齐全（SCIP / HiGHS / CBC / GLOP / CP-SAT），11 年长期维护、Apache-2.0、fork 率 17.5% 说明真在改代码而非纯收藏。
- ⚠️ 求解时长与问题规模强相关，NP-hard 问题别指望 LLM 凭感觉解；生产前先做规模压测。
