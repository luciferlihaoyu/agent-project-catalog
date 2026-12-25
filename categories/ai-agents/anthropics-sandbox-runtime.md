# anthropics/sandbox-runtime

- **URL**: https://github.com/anthropics/sandbox-runtime
- **语言**: TypeScript
- **协议**: Apache-2.0
- **星标**: 8,363（今日 +435）
- **Fork**: 754（fork 率 9.0%）
- **Issues**: 428
- **首次入库**: 2026-12-25
- **Topics**: 无
- **创建时间**: 2025-10-20 | 最后推送: 2026-12-23

## 一句话描述

**轻量沙箱工具** —— 在 OS 层面对任意进程强制文件系统与网络限制，**不需要容器**。

## 关键数据

| 指标 | 值 |
|---|---|
| 星标 | 8,363（+435） |
| Fork | 754（fork 率 9.0%） |
| Open Issues | 428 |
| 协议 | Apache-2.0 |
| 创建 | 2025-10-20 |

## 为什么值得关注

- **填的是「提示词太软、容器太重」的中间层**：agent 本机随手跑一条命令的场景，容器启动/镜像/挂载成本过高。
- **Anthropic 亲自出层**，等于给 agent 执行边界定了参考实现；与 pydantic/monty（语言层沙箱）、NVIDIA/OpenShell（内核级强制策略）同批上榜，三条路线同日竞速。
- ⚠️ 428 issues 对当前星标量偏高（早期被集中灌反馈）；Linux 走 seccomp、macOS 走 sandbox-exec，落地前确认平台覆盖。
