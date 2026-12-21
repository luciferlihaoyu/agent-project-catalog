# ZigZagBoi1/V14.00-v14.23-Research

> 仓库：https://github.com/ZigZagBoi1/V14.00-v14.23-Research · ⭐ 935（2026-12-21 API 实测） · Assembly · License: Other (NOASSERTION)

**一句话：** 开源的 PS5 14.00–14.23 固件越狱研究 —— WebKit 用户态利用 + 内核攻击面分析 + 可复现的探针/证据工作流，作者称 14.00 内核 R/W 已打通。

## 关键数据（2026-12-21 API 实测）

| 项 | 值 |
|---|---|
| ⭐ Stars | 935（今日 +42） |
| 🍴 Forks | 177（fork 率 18.9%） |
| Open Issues | 5 |
| Topics | ps5, ps5-homebrew, ps5-jailbreak, ps5-tools |
| 首页 | http://paypal.me/salwanstudios |
| 创建时间 | 2026-10-16 |
| 最后推送 | 2026-12-20 |

## 为什么值得关注

- **面向主机的逆向工程样本**：WebKit 用户态代码执行（retail 14.00 多次实测 getpid verdict）、内核读写、ELF 执行，配套 `POCs/` 写作文档与 `findings/` 证据分级（PROVEN / ANALYSIS / REPORTED / CLOSED）——研究方法论比多数同类披露更工程化。
- 支持 Fat PS5（CFI-1000，含两项校准修正），约 3 次尝试即可触发；两个月 935 星、仅 5 open issues、当日仍在推送。
- 与已收录的 pookjw/HermesEnabler（Apple Watch 表盘解锁）同属「消费设备解锁/研究」一类，可作硬件/固件安全研究的开源披露范式参考。
- ⚠️ 协议 Other（NOASSERTION）二次分发前先看清条款；仅限自有设备研究，随 PS5 固件更新随时失效；首页为作者打赏链接。
