# NVIDIA/warp

> 仓库：https://github.com/NVIDIA/warp · ⭐ 8,078（2026-12-28 API 实测） · Python · License: Apache-2.0

**一句话：** 用 Python 写 GPU 内核的框架 —— 即时把 Python 函数编译成 CUDA kernel，用于可微分物理仿真、机器人学与 ML 前处理。

## 关键数据（2026-12-28 API 实测）

| 项 | 值 |
|---|---|
| ⭐ Stars | 8,078（今日 +230） |
| 🍴 Forks | 834（fork 率 10.3%） |
| Open Issues | 675 |
| Topics | cuda, differentiable-programming, gpu, gpu-acceleration, nvidia, nvidia-warp, python |
| 首页 | https://nvidia.github.io/warp/stable/ |
| 创建时间 | 2022-03-18 |
| 最后推送 | 2026-12-22 |

## 为什么值得关注

- **不是仿真器，是造仿真器的语言层**：已收录的 NVIDIA/physicsnemo 明确以 Warp 为后端，google-deepmind/mujoco 是它的对照面（多关节动力学仿真器）。Warp 站得更底层——Python 函数即时编译成 CUDA kernel，可微分。
- 3 年 8 个月老仓、Apache-2.0、当日仍在推送、10.3% fork 率（真在改），是「物理 AI 底座」这一格里 NVIDIA 开源换生态的关键一手（Warp + PhysicsNeMo + Omni 系列）。
- 适合场景：机器人学仿真、可微分物理、GPU 加速的几何/碰撞/粒子计算；对具身智能团队的「自研仿真器」路线几乎是默认起点。
- ⚠️ 675 open issues / 8,078 星（约 8.3%）—— 编译器类老仓的问题面天然漫长，上生产前锁 CUDA 版本与驱动矩阵；纯 CPU 或非 NVIDIA 硬件上价值大打折扣。
