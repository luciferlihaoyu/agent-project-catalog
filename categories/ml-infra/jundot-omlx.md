# jundot/omlx

- **URL**: https://github.com/jundot/omlx
- **语言**: Python
- **星标**: 24,482（今日 +81）
- **Fork**: 2,356（fork 率 9.6%）
- **协议**: Apache-2.0
- **Issues**: 519
- **首次入库**: 2026-12-06
- **首页**: https://omlx.ai
- **Topics**: apple-silicon, inference-server, llm, macos, mlx, openai-api
- **创建**: 2026-02-13 | 最后推送: 2026-12-05

## 一句话描述

Apple Silicon 上的 LLM 推理服务端 —— MLX 后端 + 连续批处理 + SSD 页缓存，从 macOS 菜单栏托管，对外暴露 OpenAI 兼容 API。

## 备注

本地推理的「服务化」拼图：把 vLLM 的 continuous batching 与 KV 缓存换页概念搬到 MLX，解决 Mac 上模型只能跑单并发、长上下文不落盘的问题。菜单栏形态说明目标用户就是「Mac mini 当家用推理机」的普通开发者。fork 率 9.6%、519 issues 属正常使用量。与 vllm-project/vllm（数据中心）、llama.cpp（通用 GGUF）卡位不同：它是 Apple 生态专用 serving 层。
