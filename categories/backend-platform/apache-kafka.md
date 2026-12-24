# apache/kafka

- **URL**: https://github.com/apache/kafka
- **语言**: Java
- **协议**: Apache-2.0
- **星标**: 34,446（今日 +17）
- **Fork**: 15,790（fork 率 45.8%）
- **Issues**: 794
- **首次入库**: 2026-12-24
- **首页**: https://kafka.apache.org/
- **Topics**: java, kafka, scala, streaming
- **创建时间**: 2011-08-15 | 最后推送: 2026-12-24

## 一句话描述

**Apache Kafka - A distributed event streaming platform** —— 分布式事件流的事实标准，日志总线、CDC、流处理（Kafka Streams / Connect）一条链。

## 关键数据

| 指标 | 值 |
|---|---|
| 星标 | 34,446（+17） |
| Fork | 15,790（45.8% —— 全榜最高档，发行打包与私有化修改） |
| Open Issues | 794 |
| 协议 | Apache-2.0 |
| 立项 | 2011-08-15（15 年，当日仍在推送） |

## 为什么值得关注

- **事件驱动架构的地基**：从业务事件总线到「agent 事件流」（AG-UI 那类协议的下游承载）都要过 Kafka 这一层。
- **45.8% fork 率不是参与度，是部署画像**：各发行版/云厂商/企业内部 fork 打补丁、做连接器。
- **每日推送＝仍在快速演进**：KRaft 元数据去 ZooKeeper 已完成，新版本重点在弹性扩缩与分层存储；上线前务必锁定版本并压测分区/副本策略。⚠️ 重运维组件，「小团队别为了 Kafka 而 Kafka」。
