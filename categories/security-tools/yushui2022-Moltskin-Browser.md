# yushui2022/Moltskin-Browser

> 仓库：https://github.com/yushui2022/Moltskin-Browser · ⭐ 1,159（2026-12-28 API 实测） · Python · License: MIT

**一句话：** 基于打过补丁的 Chromium 的开源反检测指纹浏览器 —— 隔离 profile + 代理 + 本地运行时，专供 AI agent（Claude / GPT-Codex / Antigravity / MCP）使用。

## 关键数据（2026-12-28 API 实测）

| 项 | 值 |
|---|---|
| ⭐ Stars | 1,159（今日 +227） |
| 🍴 Forks | 226（fork 率 19.5%） |
| Open Issues | 21 |
| Topics | ai-agent, anti-detect-browser, browser-automation, claude-code, fingerprint-browser, mcp, mcp-server, multi-profile |
| 首页 | https://moltskin.org/zh/ |
| 创建时间 | 2026-10-25 |
| 最后推送 | 2026-12-27 |

## 为什么值得关注

- **agent 上网的第三格**：browser-use / chrome-devtools-mcp 走标准自动化、lightpanda 走自研引擎，Moltskin 押的是「**给 agent 一个像真人的浏览器身份**」——隔离 profile、指纹、代理、MCP server 一条链。
- 两个月 1,159 星、今日 +227（本批第二增速）、**fork 率 19.5% 本批最高**（真拿去改）、仅 21 open issues、当日仍在推送 —— 早期但工程收口不差，MIT。
- 场景刚需很明确：agent 要登录自己的账号、多账号并行跑、访问有反爬的站点，标准 headless 会被直接识别。
- ⚠️ **红线**：anti-detect / 指纹浏览器天然贴着「绕过风控与平台条款」的边界，只在自有账号、自有站点、明确授权场景使用；体量 1.1k 星属观察位，不当生产依赖。
