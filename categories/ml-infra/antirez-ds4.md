# antirez/ds4

> 仓库：https://github.com/antirez/ds4 · ⭐ 24,860（2026-12-20 API 实测） · C · License: MIT

**一句话：** DeepSeek 4 Flash and PRO local inference engine for Metal, CUDA and ROCm —— Redis 作者 antirez 用 C 手写的 DeepSeek 4 专用本地推理引擎。

## 关键数据（2026-12-20 API 实测）

| 项 | 值 |
|---|---|
| ⭐ Stars | 24,860（今日 +77） |
| 🍴 Forks | 2,446（fork 率 9.8%） |
| Open Issues | 955 |
| Topics | 无 |
| 创建时间 | 2026-05-06 |
| 最后推送 | 2026-12-19 |

## 为什么值得关注

- **「一个模型一个引擎」的专用路线**：不是通用框架，只吃 DeepSeek 4 Flash/PRO，C 手写、Metal/CUDA/ROCm 三后端全覆盖，追求的是单模型跑到底的极致效率——和 llama.cpp 的「通用 GGUF 基线」形成分工。
- **作者背书**：antirez（Salvatore Sanfilippo，Redis 之父）亲自下场写推理引擎，7 个月 2.5 万星，当日仍在推送；9.8% 低 fork 率说明多数人是装来跑，不是拿去改。
- 与已收录的 ggml-org/llama.cpp、lightseekorg/tokenspeed、DeepInfer 并列：本地推理赛道正从「通用引擎一家」走向「按模型家族做专用优化」。
- ⚠️ 955 open issues 对 2.5 万星不算干净；无 topics 维护信息，上生产先锁版本与权重来源。
