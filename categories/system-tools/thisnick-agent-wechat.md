# thisnick/agent-wechat

- **URL**: https://github.com/thisnick/agent-wechat
- **语言**: Rust（语言构成 Rust 25.1MB ≈ 78%，次为 TypeScript 5.5MB）
- **协议**: MIT
- **星标**: 3,534（2026-12-29 GitHub API 实测 3,537，今日 +841）
- **Fork**: 1,580（fork 率 44.7%）
- **Open Issues**: 67
- **首次入库**: 2026-12-29
- **首页**: https://thisnick.github.io/agent-wechat/
- **Topics**: 无（README 标注 OpenClaw 插件 / Trendshift 收录）
- **创建**: 2026-02-01 | **最后推送**: 2026-12-28（当日活跃）

## 一句话描述

**不装官方微信，用 Rust 直连微信协议**的开源微信客户端替代品 —— 同一套后端同时开桌面客户端、`wx` CLI、HTTP/WebSocket API 与 OpenClaw AI agent 插件。

## 关键数据

| 项 | 值 |
|---|---|
| 星标 / Fork | 3,534 / 1,580（fork 率 44.7%，全场最高档） |
| 语言 / 协议 | Rust（+ TypeScript/TS） / MIT |
| Open Issues | 67 |
| 今日增速 | +841（2026-12-29 新收录里唯一一条） |
| 建仓 / 最后推送 | 2026-02-01 / 2026-12-28 |

## 为什么值得关注

- **路线换代：不走 RPA、不 hook GUI。** 作者明说「no GUI clicking, accessibility scraping, VNC containers, or Windows DLL/memory hooks」—— 纯 Rust 直接与微信服务器对话，客户端更新不容易一改就崩。这条路线在浏览器侧（lightpanda / Moltskin）已经出现过一次，现在轮到 IM。
- **一套后端，四个出口**：桌面 app + `wx` CLI + HTTP/WS API + **OpenClaw 插件**（`openclaw plugins install @agent-wechat/agent-wechat`，21 个结构化工具：history / search / media / forward / contacts / stickers / call / 公众号…，DM/群白名单默认关闭）。这是目前「让 agent 有真微信身份」最完整的开源方案。
- **兼容官方 WeChat for Linux profile**：官方客户端关闭时可原地读写账号数据，也能独立跑；`wx profiles` 支持离线只读检查。
- **功能面按日常清单打勾**：DM/群聊、原图原视频、SILK 语音、视频号、朋友圈、收藏、转账红包状态、公众号文章转 Markdown、小程序查包下载、语音视频通话、群接龙/拍一拍、WeCom 媒体；含免登录本地模拟器可先试。
- **可嵌入**：`wechat-protocol`（纯 Rust，可编 wasm32，无需 daemon）、`wechat-profile` / `wechat-calls` / `wechat-media` / `wechat-platform`、`wechat-hub`（把 `wx serve` 后端嵌进自己的 Rust 二进制）。
- **fork 率 44.7% = 二次开发密度高**（已有 LiteTalk、whochats 两个下游），同时也是「协议层尚未稳定」的信号。
- 次数对照：与已收录 `langbot-app/LangBot`（多平台机器人矩阵，上层应用）互补 —— agent-wechat 是**更底层的账号与协议接入层**；与 `Genymobile/scrcpy`（ADB 设备控制）不同，它完全不碰 GUI。

## ⚠️ 局限与红线

- **第三方客户端，非腾讯出品**：README 明写微信条款依然适用于你的账号、**微信可能限制使用非官方客户端的账号**。MIT 只覆盖它自己的代码，不覆盖微信 —— **只用小号/自有账号试，别把主号工作号接进去**。
- **`wx serve` + API token + 聊天历史 = 极高敏感面**：要接 agent 必须开白名单、token 最小权限、daemon 别暴露公网。这是既能发消息也能读全部历史的权限。
- 3.5k 星的早期项目，协议型仓库随微信更新易集体翻车；topics 为空、未声明 telemetry，用前自审网络行为与凭据落盘。
