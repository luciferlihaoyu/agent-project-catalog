# deepseek-ai/3FS

> 仓库：https://github.com/deepseek-ai/3FS · ⭐ 11,599（2026-12-22 API 实测） · C++ · License: MIT

**一句话：** DeepSeek 自研的高性能分布式文件系统 —— 专门打 AI 训练与推理的 IO 痛点：RDMA + 链式复制 + 纠删码，KV Cache 可直接落盘复用。

## 关键数据（2026-12-22 API 实测）

| 项 | 值 |
|---|---|
| ⭐ Stars | 11,599（今日 +396） |
| 🍴 Forks | 1,265（fork 率 10.9%） |
| Open Issues | 225 |
| Topics | ai-infra, distributed-file-system, erasure-coding, kvcache, rdma |
| 创建时间 | 2025-02-27 |
| 最后推送 | 2026-12-21 |

## 为什么值得关注

- 卖点不是「又一个分布式 FS」，而是它直指 AI 负载的形态：训练 checkpoint 狂写 + 推理 KVCache 跨机复用，通用 FS（Ceph/Lustre 类）在这两个场景一直在交学费。
- 10.9% fork 率对基础设施仓是「当二进制跑、少改源码」的健康画像；MIT 协议商用无阻，昨日仍在推送。
- 与已收录的 DeepInfer、DeepGEMM 组成 DeepSeek 的「AI infra 全家桶」，国产大厂开源正从模型权重下沉到训练/推理底座。
- ⚠️ 部署门槛高：要 RDMA、多机、裸机调优，个人玩家别硬上；读它的设计文档比读代码收益大。
