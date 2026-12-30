# shinyobjectz/raea

- **URL**: https://github.com/shinyobjectz/raea
- **语言**: TypeScript
- **星标**: 7,789（今日 +295）
- **Fork**: 595（fork 率 7.6%）
- **协议**: NOASSERTION（README 徽章 FSL-1.1-ALv2，时滞转 Apache + 禁竞品；非 OSI 开源）
- **Issues**: 19
- **首次入库**: 2026-12-30
- **首页**: https://raea.io
- **Topics**: 3d, agent-skills, ai-agents, ai-video, bevy, claude-code, game-engine, gpu
- **创建**: 2026-10-18 | 最后推送: 2026-12-30

## 一句话描述

**Render Anything Engine** —— 让 AI 写 React/TypeScript 直接渲染视频、动效、3D 和游戏，Rust + Bevy 内核跑在自己的 GPU 上（macOS / Linux / Windows）。

## 为什么值得关注

- **Composition 就是一个 React 组件**：`<AbsoluteFill>` + `useCurrentFrame()` + `interpolate()` 画一帧，`raea render hello.tsx -o hello.mp4` 出片；Apple Silicon 上 90 帧约 1 秒。
- **一个 .tsx 三种用法**：`raea render` 出片 / `raea play` 当游戏跑 / `--frame N -o frame.png` 给 agent 看一眼 / `raea check` 自动查截断文字、低对比度、冻结帧、响度 —— **agent 的 render→看→改闭环**。
- **分发形态成熟**：安装器自动把 skill 塞进 `~/.claude/skills`，另有 Claude 插件、`raea skills install --agent NAME`、AppImage/Windows 包、raea-films 六个开源示例。
- **Bevy 0.20 做渲染内核**：three.js / React Three Fiber 场景可 `<R3F>` / `<Three program>` 直接跑，是对 Remotion 纯 Node/Chromium 路线的「换引擎」挑战。
- ⚠️ 作者自述「实验性发布，Linux/Windows 很粗糙」；协议 FSL-1.1-ALv2 商用/托管前必看原文；应基本体免费，Pro/Team 卖云存储/发布。
