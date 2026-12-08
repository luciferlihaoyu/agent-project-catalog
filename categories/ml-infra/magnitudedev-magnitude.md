# magnitudedev/magnitude

- **URL**: https://github.com/magnitudedev/magnitude
- **语言**: Rust
- **星标**: 11,767（今日 +1,026）
- **Fork**: 938（fork 率 8.0%）
- **协议**: Apache-2.0
- **Issues**: 69
- **首次入库**: 2026-12-08
- **首页**: https://magnitude.dev
- **Topics**: 无
- **创建**: 2026-06-12 | 最后推送: 2026-12-08

## 一句话描述

把模型权重按层摊到 GPU / RAM / SSD 三级存储的开源推理引擎 —— 显存不够时自动把冷层换到内存和磁盘，让普通 Mac 与 PC 也能跑中大模型。

## 为什么值得关注

- 打的是最普遍的痛点而不是最强硬件：Apple Silicon / NVIDIA / AMD / Intel / 纯 CPU 全覆盖，「买不起显存」才是绝大多数人的真实处境。
- 半年 11.7k 星、今日 +1,026，69 个 open issues + 当日推送，属于「爆发期里工程收得住」的那一档；Apache-2.0 可商用。
- 与已收录 colibri（C 实现 MoE 磁盘流式加载）、Strata（消费级一键跑）同赛道，但 magnitude 走的是通用分层而非 MoE 专用：对比选型时先看你的模型是不是 MoE。
- ⚠️ 代价明确：SSD 换页会放大首 token 延迟，适合交互式低频推理与研究，不适合高并发服务；无 topics 也让生态信息偏薄，跟进前先读源码里的 eviction 策略。
