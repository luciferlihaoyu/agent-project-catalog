# jackwener/OpenCLI

- **URL**: https://github.com/jackwener/OpenCLI
- **语言**: JavaScript
- **星标**: 32,192（今日 +124）
- **Fork**: 3,196（fork 率 9.9%）
- **协议**: Apache-2.0
- **Issues**: 362
- **首次入库**: 2026-12-08
- **首页**: https://opencli.info/
- **Topics**: ai-agent, ai-agents, ai-tools, browser-automation, browser-use, cli, playwright
- **创建**: 2026-03-14 | 最后推送: 2026-12-07

## 一句话描述

把任意网站变成 CLI，并让 AI agent 复用你已登录的浏览器会话 —— 用命令替代不确定性极高的「点页面」。

## 为什么值得关注

- 路线选择值得学：不让 agent 在 DOM 里猜，而是先行生成参数化 CLI，agent 只需拼参数、读结构化输出 —— 可 diff、可缓存、可重试，比纯 browser-use 稳一个量级。
- 浏览器会话复用直接绕开登录态与风控难题，这是自动化里最贵的一公里；Playwright 底座 + Apache-2.0。
- 与已收录的 vercel-labs/agent-browser（Rust CLI 直控）、ChromeDevTools/chrome-devtools-mcp（拿 DevTools 真相）构成「agent 上网」三条路，可按站点类型混用：内网后台走 MCP、外站走 CLI 化。
- ⚠️ 362 open issues 反映站点适配是长尾体力活，冷门站点别指望开箱即用；页面改版需重新生成，适合稳定目标站点。
