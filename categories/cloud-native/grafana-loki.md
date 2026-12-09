# grafana/loki

- **URL**: https://github.com/grafana/loki
- **语言**: Go
- **协议**: AGPL-3.0
- **星标**: 29,525（今日 +29）
- **Fork**: 4,266（fork 率 14.4%）
- **Issues**: 1,076
- **首次入库**: 2026-12-09
- **首页**: https://grafana.com/oss/loki
- **Topics**: cloudnative, grafana, hacktoberfest, logging, loki, prometheus
- **创建时间**: 2018-04-16 | 最后推送: 2026-12-09

## 一句话描述

**Like Prometheus, but for logs.** —— 只索引标签不索引正文的日志聚合系统，用 PromQL 式的 LogQL 查询，成本比全文索引方案低一个数量级。

## 关键数据

| 指标 | 值 |
|---|---|
| 星标 | 29,525（+29） |
| Fork | 4,266（14.4%） |
| Open Issues | 1,076 |
| 协议 | AGPL-3.0 ⚠️ |
| 最后推送 | 2026-12-09（活跃） |

## 为什么值得关注

- 日志成本是云账单里最容易失控的一项；Loki 的「标签索引 + 对象存储冷数据」架构是主流降本路线，与 Grafana 面板零成本打通。
- ⚠️ AGPL-3.0：自用无碍，做成 SaaS 对外提供则需评估开源义务。
- 和 Prometheus 分工明确，不是替代关系 —— 指标归 Prometheus、日志归 Loki，是 k8s 可观测的事实组合。
